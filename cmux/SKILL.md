---
name: cmux
description: Use when working with cmux terminal multiplexer - managing windows, workspaces, panes, surfaces, browser automation, sidebar metadata, notifications, themes, or terminal I/O. Also use when the user mentions cmux, terminal layout, or multiplexer commands.
---

# cmux - Terminal Multiplexer CLI

cmux is a native macOS terminal multiplexer (v0.62.2) built on the Ghostty engine. It provides a rich GUI with window/workspace/pane/surface hierarchy, built-in Chromium browser, sidebar metadata, and Claude AI integration. It communicates via Unix socket IPC at `~/Library/Application Support/cmux/cmux.sock`.

## Quick Reference

**Global flags:** `--password <pw>` (auth), `--id-format <refs|uuids|both>`

**Addressing:** All commands accept UUIDs, short refs (`window:1`, `workspace:2`, `pane:3`, `surface:4`), or numeric indexes.

**Environment variables:** `CMUX_WORKSPACE_ID`, `CMUX_TAB_ID`, `CMUX_SURFACE_ID`, `CMUX_SOCKET_PATH`, `CMUX_SOCKET_PASSWORD` - auto-set in cmux terminals.

## Command Categories

| Category | Key Commands | Details |
|----------|-------------|---------|
| **Windows** | `list-windows`, `new-window`, `focus-window`, `close-window` | [docs/windows-workspaces.md](docs/windows-workspaces.md) |
| **Workspaces** | `list-workspaces`, `new-workspace`, `select-workspace`, `rename-workspace` | [docs/windows-workspaces.md](docs/windows-workspaces.md) |
| **Panes & Surfaces** | `new-pane`, `new-split`, `new-surface`, `move-surface`, `tree` | [docs/panes-surfaces.md](docs/panes-surfaces.md) |
| **Terminal I/O** | `read-screen`, `send`, `send-key`, `capture-pane` | [docs/terminal-io.md](docs/terminal-io.md) |
| **Browser** | `browser open`, `browser goto`, `browser snapshot`, `browser click` | [docs/browser.md](docs/browser.md) |
| **Sidebar** | `set-status`, `set-progress`, `log`, `sidebar-state` | [docs/sidebar.md](docs/sidebar.md) |
| **Notifications** | `notify`, `list-notifications`, `clear-notifications` | [docs/notifications.md](docs/notifications.md) |
| **Themes** | `themes list`, `themes set`, `themes clear` | [docs/themes.md](docs/themes.md) |
| **tmux Compat** | `resize-pane`, `swap-pane`, `pipe-pane`, `wait-for` | [docs/tmux-compat.md](docs/tmux-compat.md) |
| **Claude Integration** | `claude-teams`, `claude-hook` | [docs/claude-integration.md](docs/claude-integration.md) |
| **System** | `version`, `ping`, `capabilities`, `identify`, `shortcuts` | [docs/overview.md](docs/overview.md) |

## Common Patterns

```bash
# Open a project in new workspace
cmux ~/proj/my-project

# Split terminal and read output
cmux new-split right
cmux read-screen --surface surface:2

# Show progress in sidebar
cmux set-status "build" "running" --icon "hammer" --color "#ff0"
cmux set-progress 0.5 --label "Building..."

# Open browser and interact
cmux browser open https://example.com
cmux browser snapshot --interactive
cmux browser click "#submit-btn"
```

When you need detailed flags and arguments for a category, read the corresponding file from the docs/ directory listed above.
