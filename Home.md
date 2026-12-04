# Sift

**A quiet, native Gmail client — written in Rust with GPUI.**

Sift is a personal, single-user desktop email client for Gmail. It syncs over IMAP, caches mail locally in SQLite with FTS5 full-text search, and renders HTML safely using native GPU rendering via [GPUI](https://gpui.rs) and [gpui-kit](https://gpui-kit.com) — **no Electron and no bundled Chromium**.

## Current Status

Sift is in early development:

- **Checkpoint 0 (Spike) — Done:** Windows toolchain verified, hostile-HTML sanitizer and block HTML renderer built, Slate reader spike running, optional Blitz compositing evaluated.
- **Checkpoint 1 (`mail-core` sync + CLI) — Done:** SQLite + FTS5 store, Gmail TLS IMAP sync (`X-GM-THRID` threading), and headless sync CLI (`sift-cli`).
- **Checkpoint 2 (GPUI shell) — Next:** Three-pane Slate shell, virtualized thread list, keyboard navigation, and command palette on mock data.
- **Checkpoints 3–7 — Planned:** Real list + reader wiring, optimistic actions/undo, SMTP compose/send, HTML fidelity / optional Blitz rich view, and OS keychain + hardening.

> Today, `cargo run -p sift` opens the Checkpoint 0 reader spike window, and `cargo run -p mail-core --bin sift-cli` runs headless Gmail IMAP sync into a local SQLite database. Full GUI mail reading and sending are **Next / Planned** (see [[Roadmap]]).

## Quick Links

- [[Getting-Started]] — prerequisites, build/test commands, Gmail App Password setup, and headless sync CLI
- [[Architecture]] — workspace crates, data flow, SQLite + FTS5 schema, IMAP + `X-GM-THRID` threading, and safe HTML pipeline
- [[Roadmap]] — checkpoints C0–C7 with Done / Next / Planned status
- [[Design-Slate]] — Slate color/type tokens, three-pane layout, and keyboard map
- [[Security-and-Privacy]] — HTML sanitization, remote-image blocking, external links, TLS, and credential handling
- [[FAQ]] — answers on App Passwords, Advanced Protection, OAuth, Electron/WebView2, and current scope

## Repository & Specs

- [Main repository](https://github.com/ZeroiJ/sift)
- [BUILD_PLAN.md](https://github.com/ZeroiJ/sift/blob/main/BUILD_PLAN.md) — authoritative specification
- [CHANGELOG.md](https://github.com/ZeroiJ/sift/blob/main/CHANGELOG.md) — checkpoint progress
- [THIRD_PARTY_LICENSES.md](https://github.com/ZeroiJ/sift/blob/main/THIRD_PARTY_LICENSES.md) — dependency and asset licensing
