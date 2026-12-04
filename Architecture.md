# Architecture

Sift separates all mail, storage, sync, and security logic from the UI so correctness-critical code stays headless and unit-tested.

## Workspace Crates

```text
crates/
├─ mail-core/     # Headless core: domain types, SQLite + FTS5, IMAP, sync, sanitization, sift-cli
├─ mail-render/   # Headless HTML -> neutral Block AST parser
└─ app/           # GPUI desktop binary (`sift`): UI views, Slate theme, keybindings
```

**Dependency boundary:** `mail-core` and `mail-render` must never depend on `app` or GPUI. Both build and test headlessly.

| Crate | Current (C0–C1) | Planned (C2–C7) |
|---|---|---|
| `mail-core` | `model`, `error`, `store` (SQLite + FTS5), `imap`, `mime`, `thread`, `sync`, `sanitize`, `bin/sift_cli` | Lazy `BODY.PEEK[]` fetch (C3), `IDLE` + `STORE` flag/label updates (C4), `smtp.rs` via `lettre` + `APPEND` to Sent (C5), OS keychain via `keyring` (C7) |
| `mail-render` | `blocks` AST + `html_to_blocks` (`scraper`) | Improved newsletter fidelity + optional Blitz rich-view integration (C6) |
| `app` (`sift`) | C0 reader spike (`main.rs`, `block_view.rs`), Windows `.ico` embedding (`winres`) | Three-pane shell, `AppState`, `theme.rs`, `keymap.rs`, `async_bridge.rs`, composer, command palette, setup/settings (C2–C7) |

## Data Flow

### Current Sync Pipeline (C1 — Done)

1. `GmailImapClient` connects to `imap.gmail.com:993` over `rustls` (`ring` + `webpki-roots`).
2. Sends RFC 2971 `ID` and inspects `CAPABILITY` for `X-GM-EXT-1`.
3. Discovers folders/labels via `LIST` and decodes Modified UTF-7 names.
4. Fetches envelope metadata in batches with raw `UID FETCH` and stores messages and threads in SQLite.

### Planned Desktop UI Bridge (C2–C5 — Planned)

- Network and SQLite work run off the UI thread on `tokio` tasks.
- Results cross back to GPUI via channels / `cx.spawn(...)` and trigger entity re-renders via `cx.notify()`.
- Message bodies are fetched lazily on open (`BODY.PEEK[]`) in C3 rather than during initial sync.

## SQLite + FTS5 Storage

Sift uses `rusqlite 0.43.0` with `bundled` SQLite and FTS5 enabled (`crates/mail-core/src/store.rs`). Migrations run automatically on open.

- **`accounts`**: account email, display name, creation timestamp.
- **`mailboxes`**: Gmail folders/labels, delimiter, normalized role (`inbox`, `sent`, `drafts`, `trash`, `spam`, `archive`, `all`, `label`), `uidvalidity`, `uidnext`, `last_synced_at`.
- **`threads`**: one thread per `(account_id, gmail_thread_id)` with `subject`, `last_message_at`, `unread_count`, and `starred` rollup.
- **`messages`**: UID, `gmail_msg_id`, `gmail_thread_id`, `Message-ID` / `In-Reply-To` / `References`, sender/recipients, snippet, JSON `flags` & `labels`, `body_fetched`, `body_text`, and sanitized `body_html`.
- **`messages_fts`**: FTS5 virtual table indexing `subject`, `from_addr`, `to_addrs`, and `body_text` for offline search.
- **`sync_state`**: per-account/mailbox `uidvalidity` and `last_uid` tracking.

When a mailbox's `UIDVALIDITY` changes, its cached mailbox state is invalidated and resynced. Passwords are **never** stored in SQLite.

## IMAP Sync & Gmail `X-GM-THRID` Threading

- **Why raw `UID FETCH`:** `async-imap`'s high-level `Fetch` response type exposes `X-GM-MSGID` and `X-GM-LABELS` but omits `X-GM-THRID`. Sift executes a raw `UID FETCH` via `Session::run_command` and parses the response attributes directly (`UID`, `FLAGS`, `INTERNALDATE`, `RFC822.SIZE`, `ENVELOPE`, `BODY.PEEK[HEADER.FIELDS ...]`, `X-GM-MSGID`, `X-GM-THRID`, `X-GM-LABELS`).
- **Read safety:** `BODY.PEEK` ensures syncing envelopes does not mark unread messages as `\Seen`.
- **Connection discipline:** Gmail caps concurrent IMAP connections (~15). Sift uses a single sequential connection per sync with bounded exponential backoff on transient errors.
- **Threading (`thread.rs`):** Groups primarily by Gmail's `X-GM-THRID`. When absent, falls back to `In-Reply-To` / `References` chains and normalized subjects.

## Safe HTML Pipeline

```text
Untrusted HTML (<= 2 MiB)
  -> mail_core::sanitize::sanitize_html (ammonia 4.2.5)
  -> mail_render::html_to_blocks (scraper 0.29.0, max depth 128)
  -> Neutral Block AST (Heading, Paragraph, Quote, List, Code, Rule, Image, Table, Link)
  -> crates/app/src/block_view.rs (GPUI text/layout + cx.open_url)
```

Key pipeline rules:

- **No scripts or active content:** `<script>`, `<style>`, `<iframe>`, `<object>`, `<embed>`, `<svg>`, `<math>`, event handlers, and unsafe URL schemes are stripped before rendering.
- **Remote images blocked by default:** `http(s)` and `//` `<img src>` attributes are stripped unless explicitly toggled per message; validated `cid:` inline references are retained.
- **Newsletter cleanup:** Layout tables (`role="presentation"|"none"`, single-column, or inconsistent column counts) are unwrapped; hidden preheaders (`display:none`, `visibility:hidden`, `mso-hide:all`, `[hidden]`) and zero-width padding characters (`U+034F`, `U+200B..U+200D`, `U+2060`, `U+FEFF`, `U+00AD`) are dropped.
- **Optional Rich View (Planned, C6):** The C0 spike verified `blitz-* 0.3.0-beta.6` + `anyrender_vello_cpu 0.19.0` can rasterize HTML offscreen into RGBA8 buffers on Windows. It remains excluded from C1–C5 dependencies and is planned as an opt-in C6 reader mode alongside the Block baseline.
