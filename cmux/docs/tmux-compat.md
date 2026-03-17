# tmux Compatibility Layer

cmux provides tmux-compatible commands for scripting migration.

## Pane Operations

| Command | Flags | Description |
|---------|-------|-------------|
| `resize-pane` | `--pane <id> [--workspace <id>] (-L\|-R\|-U\|-D) [--amount <n>]` | Resize pane. `-L`=left, `-R`=right, `-U`=up, `-D`=down |
| `swap-pane` | `--pane <id> --target-pane <id> [--workspace <id>]` | Swap two panes |
| `break-pane` | `[--workspace <id>] [--pane <id>] [--surface <id>] [--no-focus]` | Break pane out to its own workspace |
| `join-pane` | `--target-pane <id> [--workspace <id>] [--pane <id>] [--surface <id>] [--no-focus]` | Join pane into another |

## Synchronization

| Command | Flags | Description |
|---------|-------|-------------|
| `wait-for` | `[-S\|--signal] <name> [--timeout <seconds>]` | Wait for or signal a named event. Use `-S` to signal |

## Hooks

| Command | Flags | Description |
|---------|-------|-------------|
| `set-hook` | `[--list] [--unset <event>] \| <event> <command>` | Set/unset/list lifecycle hooks |

## Key Bindings

| Command | Description |
|---------|-------------|
| `bind-key` | Bind a key to a command |
| `unbind-key` | Remove a key binding |

## Other

| Command | Flags | Description |
|---------|-------|-------------|
| `capture-pane` | `[--workspace <id>] [--surface <id>] [--scrollback] [--lines <n>]` | Alias for `read-screen` |
| `clear-history` | `[--workspace <id>] [--surface <id>]` | Clear scrollback |
| `respawn-pane` | `[--workspace <id>] [--surface <id>] [--command <cmd>]` | Restart pane process |
| `popup` | — | Show popup |

## Examples

```bash
# Resize pane left by 10 columns
cmux resize-pane --pane pane:1 -L --amount 10

# Swap two panes
cmux swap-pane --pane pane:1 --target-pane pane:2

# Signal/wait pattern for coordination
cmux wait-for "build-done" &
# ... in another pane ...
cmux wait-for -S "build-done"

# Set a hook on workspace creation
cmux set-hook workspace-created "cmux set-status env dev"
```
