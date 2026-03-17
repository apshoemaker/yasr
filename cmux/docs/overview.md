# cmux Overview & System Commands

## Architecture

- **Binary:** `/Applications/cmux.app/Contents/Resources/bin/cmux`
- **Socket:** `~/Library/Application Support/cmux/cmux.sock` (Unix socket IPC)
- **Config:** `~/Library/Application Support/com.cmuxterm.app/config.ghostty` (Ghostty-compatible)
- **Protocol:** 140+ socket API methods exposed via CLI

## Hierarchy

```
Window (OS window)
└── Workspace (tab-like, each has its own cwd)
    └── Pane (split region)
        └── Surface (terminal or browser instance within a pane)
            └── Panel (sub-region within a surface)
```

## Global Options

| Flag | Description |
|------|-------------|
| `--password <password>` | Socket auth (overrides `CMUX_SOCKET_PASSWORD` env var) |
| `--id-format <refs\|uuids\|both>` | Output format for IDs (default: `refs`) |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `CMUX_WORKSPACE_ID` | Auto-set in cmux terminals; default `--workspace` for all commands |
| `CMUX_TAB_ID` | Optional alias for `tab-action`/`rename-tab` default `--tab` |
| `CMUX_SURFACE_ID` | Auto-set in cmux terminals; default `--surface` |
| `CMUX_SOCKET_PATH` | Override Unix socket path |
| `CMUX_SOCKET_PASSWORD` | Socket auth password |

## Addressing System

All commands accepting window/workspace/pane/surface arguments support:
- **UUIDs:** Full unique identifiers
- **Short refs:** `window:1`, `workspace:2`, `pane:3`, `surface:4`
- **Indexes:** Numeric index

## System Commands

| Command | Description |
|---------|-------------|
| `version` | Show version info |
| `welcome` | Show welcome screen |
| `shortcuts` | List keyboard shortcuts |
| `ping` | Test socket connectivity |
| `capabilities` | Returns JSON: protocol version, all methods, socket path, access mode |
| `identify` | Identify current context. Flags: `[--workspace <id>] [--surface <id>] [--no-caller]` |
| `feedback` | Submit feedback. Flags: `[--email <email> --body <text> [--image <path> ...]]` |
| `display-message` | Display a message. Flags: `[-p\|--print] <text>` |
| `markdown [open] <path>` | Open markdown file in formatted viewer panel with live reload |
| `set-app-focus` | Set app focus state: `<active\|inactive\|clear>` |
| `simulate-app-active` | Simulate app becoming active |
