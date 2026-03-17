# Terminal I/O

## Reading Terminal Output

| Command | Flags | Description |
|---------|-------|-------------|
| `read-screen` | `[--workspace <id>] [--surface <id>] [--scrollback] [--lines <n>]` | Read visible screen content. `--scrollback` includes scroll history, `--lines` limits output |
| `capture-pane` | `[--workspace <id>] [--surface <id>] [--scrollback] [--lines <n>]` | tmux-compatible alias for `read-screen` |

## Sending Input

| Command | Flags | Description |
|---------|-------|-------------|
| `send` | `[--workspace <id>] [--surface <id>] <text>` | Send text to terminal (as if typed) |
| `send-key` | `[--workspace <id>] [--surface <id>] <key>` | Send a keypress (e.g., `Enter`, `ctrl-c`, `escape`) |
| `send-panel` | `--panel <id> [--workspace <id>] <text>` | Send text to a specific panel |
| `send-key-panel` | `--panel <id> [--workspace <id>] <key>` | Send keypress to a specific panel |

## Clipboard / Buffers

| Command | Flags | Description |
|---------|-------|-------------|
| `set-buffer` | `[--name <name>] <text>` | Set named buffer content |
| `list-buffers` | — | List all buffers |
| `paste-buffer` | `[--name <name>] [--workspace <id>] [--surface <id>]` | Paste buffer into surface |
| `copy-mode` | — | Enter copy mode |

## History

| Command | Flags | Description |
|---------|-------|-------------|
| `clear-history` | `[--workspace <id>] [--surface <id>]` | Clear scrollback history |
| `respawn-pane` | `[--workspace <id>] [--surface <id>] [--command <cmd>]` | Restart pane process |

## Piping

| Command | Flags | Description |
|---------|-------|-------------|
| `pipe-pane` | `--command <shell-command> [--workspace <id>] [--surface <id>]` | Pipe terminal output to a shell command |

## Examples

```bash
# Read current terminal screen
cmux read-screen

# Read last 100 lines including scrollback
cmux read-screen --scrollback --lines 100

# Send a command to a specific surface
cmux send --surface surface:2 "npm test"
cmux send-key --surface surface:2 Enter

# Pipe terminal output to a file
cmux pipe-pane --command "cat >> /tmp/terminal.log"
```
