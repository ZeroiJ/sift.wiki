# FAQ

## Account & Authentication

### How do I create a Gmail App Password?
1. Open your Google Account → **Security**.
2. Enable **2-Step Verification**.
3. Open **App passwords**, choose **Mail** (or a custom name like `Sift`), and generate a 16-character password.
4. See [[Getting-Started]] for running `sift-cli` with `GMAIL_USER` and `GMAIL_APP_PASSWORD`.

### Why does login fail with Advanced Protection?
Google's **Advanced Protection Program** disables App Passwords. Because Sift v1 authenticates over IMAP/SMTP using an App Password, accounts enrolled in Advanced Protection cannot sign in this way (`MailCoreError::AdvancedProtection`).

### Why doesn't Sift use OAuth in v1?
Sift is designed as a private, single-user personal Gmail client. Using IMAP + SMTP with an App Password avoids Google OAuth app verification, client-secret distribution, and token-refresh infrastructure for v1. OAuth is noted in [BUILD_PLAN.md](https://github.com/ZeroiJ/sift/blob/main/BUILD_PLAN.md) as a possible later path.

## Technology & Architecture

### Why no Electron, Chromium, or WebView2?
Sift's goal is a fast, low-memory native desktop client built in Rust + GPUI (Win32 + Direct3D 11 + DirectWrite on Windows). Bundling Chromium defeats the footprint and startup goals, and GPUI's experimental Windows WebView2 integration composites above the GPU surface—breaking overlays, popovers, and clipping. See [[Architecture]].

### Why isn't Blitz used for HTML rendering yet?
The Checkpoint 0 spike ([docs/spike.md](https://github.com/ZeroiJ/sift/blob/main/docs/spike.md)) confirmed `blitz-*` + `anyrender_vello_cpu` compiles on Windows and can rasterize offscreen buffers cleanly, but integrating full pointer/scroll/selection events and tall-email tiling adds scope. The neutral Block renderer (`ammonia` + `mail-render`) is the safe v1 baseline; Blitz is planned as an optional "Rich view" in **Checkpoint 6**.

## Current Capabilities & Scope

### Can I read my real inbox and send email from the GUI right now?
Not yet. Checkpoints **C0** and **C1** are complete:
- `cargo run -p sift` currently displays the Checkpoint 0 Slate HTML reader spike.
- `cargo run -p mail-core --bin sift-cli` runs headless IMAP sync and prints recent threads from SQLite.

The three-pane GPUI shell (**C2**), real list + reader wiring (**C3**), actions (**C4**), and SMTP sending (**C5**) are Next / Planned. See [[Roadmap]].

### Does Sift support multiple accounts, attachments, or dark mode?
For v1:
- **Single account:** one Gmail account only.
- **Plain-text compose (C5):** rich-text compose is deferred.
- **Light theme ("Slate"):** dark-mode tokens are structured for later, not active in v1.
- **Attachments:** viewing/sending attachments is planned as a fast-follow after v1 (inline `cid:` resolution is scoped for fetched bodies).
- **Platforms:** Windows 10/11 is primary; macOS/Linux are secondary/best-effort.

### Why is the app icon marked as a placeholder?
The icon files in `assets/icons/` (`sift.png`, `sift.ico`) use placeholder artwork referenced in [THIRD_PARTY_LICENSES.md](https://github.com/ZeroiJ/sift/blob/main/THIRD_PARTY_LICENSES.md) and are **not** covered by Sift's `MIT OR Apache-2.0` code license. Replace them with original artwork before any public, commercial, or redistributable release.
