# Panes, Surfaces & Panels

## Pane Commands

Panes are split regions within a workspace.

| Command | Flags | Description |
|---------|-------|-------------|
| `list-panes` | `[--workspace <id>]` | List panes in workspace |
| `list-pane-surfaces` | `[--workspace <id>] [--pane <id>]` | List surfaces within a pane |
| `focus-pane` | `--pane <id> [--workspace <id>]` | Focus a pane |
| `new-pane` | `[--type <terminal\|browser>] [--direction <left\|right\|up\|down>] [--workspace <id>] [--url <url>]` | Create new pane |
| `new-split` | `<left\|right\|up\|down> [--workspace <id>] [--surface <id>] [--panel <id>]` | Split current pane in direction |
| `last-pane` | `[--workspace <id>]` | Focus last-used pane |

## Panel Commands

Panels are sub-regions within a surface.

| Command | Flags | Description |
|---------|-------|-------------|
| `list-panels` | `[--workspace <id>]` | List panels |
| `focus-panel` | `--panel <id> [--workspace <id>]` | Focus a panel |

## Surface Commands

Surfaces are terminal or browser instances within panes (similar to tabs within a pane).

| Command | Flags | Description |
|---------|-------|-------------|
| `new-surface` | `[--type <terminal\|browser>] [--pane <id>] [--workspace <id>] [--url <url>]` | Create new surface |
| `close-surface` | `[--surface <id>] [--workspace <id>]` | Close a surface |
| `move-surface` | `--surface <id> [--pane <id>] [--workspace <id>] [--window <id>] [--before <id>] [--after <id>] [--index <n>] [--focus <true\|false>]` | Move surface between panes/workspaces/windows |
| `reorder-surface` | `--surface <id> (--index <n> \| --before <id> \| --after <id>)` | Reorder surface position |
| `drag-surface-to-split` | `--surface <id> <left\|right\|up\|down>` | Drag surface into a new split |
| `refresh-surfaces` | — | Refresh all surfaces |
| `surface-health` | `[--workspace <id>]` | Check surface health status |
| `trigger-flash` | `[--workspace <id>] [--surface <id>]` | Trigger visual flash on surface |
| `tab-action` | `--action <name> [--tab <id>] [--surface <id>] [--workspace <id>] [--title <text>] [--url <url>]` | Run a tab action |
| `rename-tab` | `[--workspace <id>] [--tab <id>] [--surface <id>] <title>` | Rename tab |
| `tree` | `[--all] [--workspace <id>]` | Show hierarchy tree of windows/workspaces/panes/surfaces |

## Examples

```bash
# Split right and open browser
cmux new-pane --type browser --direction right --url https://docs.example.com

# Create terminal split below current
cmux new-split down

# Move surface to different pane
cmux move-surface --surface surface:3 --pane pane:2

# View full hierarchy
cmux tree --all
```
