# Getting Started

> Sift currently runs as a Checkpoint 0 reader spike window (`sift`) and a Checkpoint 1 headless IMAP sync CLI (`sift-cli`). The full three-pane mail UI is **Next** in Checkpoint 2; see [[Roadmap]].

## Requirements

- **OS:** Windows 10 or Windows 11 (primary platform; macOS and Linux are secondary/best-effort).
- **Rust:** stable toolchain targeting MSVC:
  ```powershell
  rustup default stable-x86_64-pc-windows-msvc
  ```
- **Visual Studio Build Tools:** Visual Studio 2022 (or Build Tools) with **Desktop development with C++** and the **Windows 10/11 SDK**.
  - Cargo's build tooling locates MSVC and the Windows SDK automatically; no `vcvars64.bat` shell setup is required, and `rustls` uses `ring` (no CMake/NASM needed).
- **Gmail account:** 2-Step Verification enabled and a 16-character **App Password** (see below).

## Build, Run, and Test

Clone the main repository and run standard Cargo workspace commands:

```powershell
git clone https://github.com/ZeroiJ/sift.git
cd sift

# Build all workspace crates
cargo build

# Run the desktop binary (currently the Checkpoint 0 Slate reader spike)
cargo run -p sift

# Run all workspace tests
cargo test --workspace

# Run headless mail-core tests only
cargo test -p mail-core
```

## Gmail App Password Setup

Sift v1 connects to Gmail over IMAP/SMTP using an App Password rather than OAuth (see [[FAQ]]):

1. Open your **Google Account** settings → **Security**.
2. Enable **2-Step Verification** if it is not already on.
3. Open **App passwords** and generate a password for **Mail**.
4. Save the 16-character password securely. **Never commit credentials to git.**

> If your Google account uses **Advanced Protection**, App Passwords are unavailable. Sift detects this condition and reports `AdvancedProtection` rather than a generic auth error.

## Headless Gmail Sync CLI (Checkpoint 1)

You can test Gmail IMAP sync, folder discovery, `X-GM-THRID` threading, and SQLite + FTS5 storage today with `sift-cli`.

Set `GMAIL_USER` and `GMAIL_APP_PASSWORD` in your environment, then run:

```powershell
$env:GMAIL_USER = "you@gmail.com"
$env:GMAIL_APP_PASSWORD = "xxxx xxxx xxxx xxxx"
cargo run -p mail-core --bin sift-cli
```

Optional sync window (default is `90` days):

```powershell
# Via environment variable
$env:SIFT_SYNC_DAYS = "30"
cargo run -p mail-core --bin sift-cli

# Or positional argument
cargo run -p mail-core --bin sift-cli -- 30
```

### What `sift-cli` Does

- Resets and opens a fresh SQLite database at `%LOCALAPPDATA%\sift\SiftMail\data\sift.db`.
- Connects to `imap.gmail.com:993` over TLS, sends RFC 2971 `ID`, and checks `CAPABILITY` for `X-GM-EXT-1`.
- Discovers Gmail folders/labels and syncs **envelope metadata only** (no message bodies) from `[Gmail]/All Mail` for the configured window.
- Prints up to 50 recent threads (message count, unread count, subject, sender, and timestamp).

See [docs/c1-sync.md](https://github.com/ZeroiJ/sift/blob/main/docs/c1-sync.md) for the full Checkpoint 1 report.
