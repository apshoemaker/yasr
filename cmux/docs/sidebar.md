# Sidebar Metadata

cmux provides a sidebar with status indicators, progress bars, and logs.

## Status

| Command | Flags | Description |
|---------|-------|-------------|
| `set-status` | `<key> <value> [--icon <name>] [--color <#hex>] [--workspace <id>]` | Set a status key/value pair with optional icon and color |
| `clear-status` | `<key> [--workspace <id>]` | Remove a status entry |
| `list-status` | `[--workspace <id>]` | List all status entries |

## Progress

| Command | Flags | Description |
|---------|-------|-------------|
| `set-progress` | `<0.0-1.0> [--label <text>] [--workspace <id>]` | Show progress bar (0.0 to 1.0) with optional label |
| `clear-progress` | `[--workspace <id>]` | Remove progress bar |

## Logs

| Command | Flags | Description |
|---------|-------|-------------|
| `log` | `[--level <level>] [--source <name>] [--workspace <id>] [--] <message>` | Add log entry |
| `clear-log` | `[--workspace <id>]` | Clear all logs |
| `list-log` | `[--limit <n>] [--workspace <id>]` | List log entries |

## Sidebar State

| Command | Flags | Description |
|---------|-------|-------------|
| `sidebar-state` | `[--workspace <id>]` | Get current sidebar state (all status, progress, logs) |

## Examples

```bash
# Show build status with icon
cmux set-status "build" "passing" --icon "checkmark" --color "#0f0"
cmux set-status "branch" "feature/auth" --icon "git-branch"

# Progress bar during long operation
cmux set-progress 0.0 --label "Deploying..."
cmux set-progress 0.5 --label "Running migrations..."
cmux set-progress 1.0 --label "Complete"
cmux clear-progress

# Structured logging
cmux log --level info --source "deploy" "Starting deployment"
cmux log --level error --source "test" "3 tests failed"

# Get full sidebar state
cmux sidebar-state
```
