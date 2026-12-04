# Design — "Slate"

Sift uses the **Slate** design language: calm, minimal, warm-neutral surfaces, one accent color, hairline dividers instead of heavy cards, and shadows reserved strictly for floating popovers and menus.

> **Status:** Slate color tokens are active in the Checkpoint 0 reader spike (`crates/app/src/block_view.rs`). The full three-pane shell, bundled Inter font, thread list, and keyboard bindings are **Next (C2)** and **Planned (C3–C7)**.

## Tokens

| Role | Value | Notes |
|---|---|---|
| App canvas | `#FAFAF9` | Warm-neutral background |
| Panes | `#FFFFFF` | Thread list + reader surfaces |
| Hairline | `#EDEDEB` | 1px dividers only |
| Text primary | `#1F1F1E` | Body and headings |
| Text secondary | `#6B6B69` | Snippets, timestamps |
| Text tertiary | `#9A9A97` | Counts, placeholders |
| Hover | `#F3F3F1` | Row hover state |
| Selected | `#ECECEA` | Active thread row |
| Accent | `#2F6FEB` | Unread dot, links, focus ring |
| Accent tint | `#EAF1FD` | Selection highlight / subtle tint |
| Radius | `6px` controls, `8px` panes | |
| Shadow | `0 4px 16px rgba(0,0,0,.08)` | Popovers / command palette only |
| Typography | Inter — UI `13px`, body `15px / 1.6`, reader subject `20px` semibold | Font bundling planned |
| Motion | `120–160ms` ease-out | Subtle transitions only |

Light mode is the v1 target; theme tokens are structured so a dark palette can be added later without rewriting views.

## Three-Pane Layout *(Next — C2)*

```text
┌────┬──────────────┬───────────────────────────┐
│rail│  list (360)  │  reader (fills)           │
│ 56 │  view title  │  subject · participants   │
│    │  ──────────  │  body (safe render)       │
│    │  rows…       │  ──────────               │
│    │              │  reply box                │
└────┴──────────────┴───────────────────────────┘
```

- **Rail (`56px`):** account avatar, Inbox, Search, Settings (bottom).
- **Thread List (`360px`, resizable `320–420px`):** view title + count, view tabs, virtualized rows (`2px` unread accent dot, sender, subject, muted snippet, right-aligned timestamp, hover star/archive actions).
- **Reader (fills remaining space):** subject, participant line, sanitized Block body, inline reply.
- **Narrow windows (`<900px`):** collapses to list-only and pushes to the reader view.
- **Sidebar views:** fixed minimal set (**Inbox, Unread, Starred, Sent, Drafts, All Mail**) plus a **Labels** section for Gmail user labels.

## Keyboard Map *(Next/Planned — C2–C5)*

Single-key bindings are active only when the thread list or reader has focus (never inside text inputs). Mutating actions in C4 are optimistic with a 5-second **Undo** toast.

| Key | Action | Checkpoint |
|---|---|---|
| `j` / `k` | Next / previous thread | C2 |
| `Enter` or `o` | Open selected thread | C2 |
| `e` | Archive | C4 |
| `s` | Star / unstar | C4 |
| `u` | Toggle unread | C4 |
| `r` | Reply | C5 |
| `a` | Reply all | C5 |
| `f` | Forward | C5 |
| `c` | Compose | C5 |
| `/` | Search | C3 |
| `Cmd/Ctrl+K` | Command palette | C2 |
| `Esc` | Close / back | C2 |
