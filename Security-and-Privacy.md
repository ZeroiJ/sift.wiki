# Security and Privacy

Email HTML is treated as untrusted, hostile input. Sift isolates sanitization and rendering rules in `mail-core` and `mail-render` so security boundaries are unit-tested independently of the UI.

## HTML Sanitization & Script Stripping *(Implemented — C0)*

Before any HTML reaches the renderer, `mail_core::sanitize::sanitize_html` cleans it with `ammonia 4.2.5`:

- **Size cap:** Rejects HTML inputs exceeding `2 MiB` (`MAX_HTML_BYTES`) to bound memory and parser work.
- **Dangerous elements removed:** Strips `<script>`, `<style>`, `<iframe>`, `<object>`, `<embed>`, `<applet>`, `<noscript>`, `<template>`, `<svg>`, `<math>`, and their subtrees.
- **No JS execution:** There is no JavaScript engine in the reader. All `on*` event handler attributes and `javascript:` / `vbscript:` / `data:` / `file:` / relative URLs are stripped.
- **CSS stripping:** Arbitrary CSS is dropped; `style` is collapsed strictly to `display:none` only when hidden-element markers (`display:none`, `visibility:hidden`, `mso-hide:all`) appear so preheader subtrees can be skipped cleanly.
- **Depth guard:** `mail_render::html_to_blocks` enforces `MAX_DOM_DEPTH = 128` against deeply nested markup.

## Remote-Image Blocking *(Implemented in sanitizer & C0 spike; full UI consent Planned — C6)*

- Remote `http(s)` and protocol-relative (`//`) `<img src>` attributes are stripped by default (`blocked_remote_images` is reported to the UI) to prevent tracking pixels and unsolicited network calls during render.
- Validated inline `cid:` image references are kept for local attachment resolution.
- Loading remote images requires an explicit per-message user action (available as a toggle in the C0 spike and Planned for the full thread reader in C3/C6).

## External Links *(Implemented — C0)*

- Links are sanitized with `rel="noopener noreferrer"` and open strictly in the user's system browser (`cx.open_url`).
- Sift never navigates inside the app and explicitly avoids GPUI's experimental Windows WebView2 path.

## Credentials & Local Data *(Env vars now in C1; OS Keychain Planned — C7)*

- **Never in SQLite or logs:** App passwords are never stored in `sift.db`, config files, or logs, and are wrapped in `SecretString` inside `mail-core`.
- **Current (Checkpoint 1):** `sift-cli` reads `GMAIL_USER` and `GMAIL_APP_PASSWORD` from process environment variables.
- **Planned (Checkpoint 7):** Credentials move to the OS keychain (`keyring` / Windows Credential Manager) with full secret redaction across UI error surfaces and logs.
- **Local-first, zero telemetry:** Synced mail lives locally in `%LOCALAPPDATA%\sift\SiftMail\data\sift.db`. Sift sends no telemetry.

## Transport Security *(IMAP Implemented — C1; SMTP Planned — C5)*

- **IMAP:** Requires TLS on `imap.gmail.com:993` via `rustls` (`ring` crypto provider + `webpki-roots` Mozilla CAs). Certificate validation is never disabled.
- **SMTP (Planned — C5):** Implicit TLS on `smtp.gmail.com:465` via `lettre` + `rustls`.

See [BUILD_PLAN.md §13](https://github.com/ZeroiJ/sift/blob/main/BUILD_PLAN.md#13-security-checklist) for the full v1 security checklist.
