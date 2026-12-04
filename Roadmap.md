# Roadmap

Sift is built in sequential, verifiable checkpoints defined in [BUILD_PLAN.md §15](https://github.com/ZeroiJ/sift/blob/main/BUILD_PLAN.md#15-build-checkpoints-one-continuous-build-verifiable-gates). Each checkpoint must pass before moving to the next.

## Checkpoints

| Checkpoint | Scope | Acceptance Gate | Status |
|---|---|---|---|
| **C0** — Spike | Windows toolchain + GPUI window (`gpui-kit 0.12.0`), `rusqlite` + FTS5, `ammonia` + `mail-render` Block pipeline, Slate reader spike, Blitz evaluation | [docs/spike.md](https://github.com/ZeroiJ/sift/blob/main/docs/spike.md) written; pinned dependencies in `Cargo.toml` / `Cargo.lock` | **Done** |
| **C1** — `mail-core` sync | Gmail TLS IMAP client (`X-GM-EXT-1`, raw `UID FETCH`), folder discovery, 90-day envelope sync, `X-GM-THRID` threading, FTS5 indexing, `sift-cli` | `cargo test -p mail-core` green; `sift-cli` prints threaded recent mail ([docs/c1-sync.md](https://github.com/ZeroiJ/sift/blob/main/docs/c1-sync.md)) | **Done** |
| **C2** — GPUI shell | Three-pane Slate layout (rail, virtualized thread list, reader), bundled theme/tokens, keyboard nav (`j`/`k`/`Enter`), command palette skeleton on mock data | App runs on Windows; keyboard nav works; matches Slate spec | **Next** |
| **C3** — Real read + search | Wire `mail-core` to UI; real thread list + Block reader; lazy `BODY.PEEK[]` fetch; FTS5 search; offline reading of cached mail | Open real threads, read text + sanitized HTML, search synced mail offline | **Planned** |
| **C4** — Actions & sync | Mark read/unread, star, archive, apply labels (`STORE`), `IDLE` / incremental sync, optimistic updates with 5-second Undo toast | Actions persist to Gmail and survive app restart | **Planned** |
| **C5** — Compose & send | Floating plain-text composer (auto-linked URLs), SMTP via `lettre` (`smtp.gmail.com:465`), IMAP `APPEND` to `[Gmail]/Sent Mail`, `In-Reply-To`/`References` headers | Replies appear in the right thread in Gmail and in-app | **Planned** |
| **C6** — HTML fidelity | Block renderer refinements, per-message remote-image consent flow, optional Blitz "Rich view" reader mode | Newsletters render legibly; remote images stay blocked until clicked | **Planned** |
| **C7** — Hardening & polish | OS keychain (`keyring`) credential storage, settings & first-run flow, precise error states, focus handling, secret redaction, scale testing at 5k+ threads | Security checklist complete; no secrets logged; smooth at scale | **Planned** |

## v1 Scope Boundaries

Per [BUILD_PLAN.md §18](https://github.com/ZeroiJ/sift/blob/main/BUILD_PLAN.md#18-assumptions--open-items), v1 intentionally narrows scope:

- **Single Gmail account** (no multi-account switching in v1).
- **Windows-first** (macOS and Linux best-effort).
- **Plain-text compose** in v1 (rich-text compose deferred).
- **Light theme** in v1 (Slate tokens structured so dark mode can be added later).
- **No AI features, calendar, snooze, or push notifications** in v1.
- **Attachments** (view + send) are treated as a fast-follow after v1.
