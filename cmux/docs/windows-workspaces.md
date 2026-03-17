# Windows & Workspaces

## Window Commands

| Command | Flags | Description |
|---------|-------|-------------|
| `list-windows` | — | List all windows |
| `current-window` | — | Get current window |
| `new-window` | — | Create new window |
| `focus-window` | `--window <id>` | Focus a window |
| `close-window` | `--window <id>` | Close a window |
| `rename-window` | `[--workspace <id>] <title>` | Rename window |
| `next-window` | — | Focus next window |
| `previous-window` | — | Focus previous window |
| `last-window` | — | Focus last-used window |
| `find-window` | `[--content] [--select] <query>` | Search windows. `--content` searches terminal content, `--select` auto-focuses match |

## Workspace Commands

| Command | Flags | Description |
|---------|-------|-------------|
| `list-workspaces` | — | List all workspaces |
| `current-workspace` | — | Get current workspace |
| `new-workspace` | `[--cwd <path>] [--command <text>]` | Create workspace with optional cwd and startup command |
| `close-workspace` | `--workspace <id>` | Close a workspace |
| `select-workspace` | `--workspace <id>` | Focus/select a workspace |
| `rename-workspace` | `[--workspace <id>] <title>` | Rename workspace |
| `workspace-action` | `--action <name> [--workspace <id>] [--title <text>]` | Run a workspace action |
| `move-workspace-to-window` | `--workspace <id> --window <id>` | Move workspace to different window |
| `reorder-workspace` | `--workspace <id> (--index <n> \| --before <id> \| --after <id>) [--window <id>]` | Reorder workspace position |
| `cmux <path>` | — | Open directory in new workspace (launches cmux if needed) |

## Examples

```bash
# Create workspace for a project
cmux new-workspace --cwd ~/proj/my-app --command "npm run dev"

# Find and jump to a window by content
cmux find-window --content --select "error"

# Move workspace to another window
cmux move-workspace-to-window --workspace workspace:1 --window window:2

# Reorder workspace tabs
cmux reorder-workspace --workspace workspace:3 --index 0
```
