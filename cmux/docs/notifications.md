# Notifications

## Commands

| Command | Flags | Description |
|---------|-------|-------------|
| `notify` | `--title <text> [--subtitle <text>] [--body <text>] [--workspace <id>] [--surface <id>]` | Send a notification |
| `list-notifications` | — | List all notifications |
| `clear-notifications` | — | Clear all notifications |

## Examples

```bash
# Simple notification
cmux notify --title "Build Complete" --body "All tests passed"

# Notification with subtitle
cmux notify --title "Deploy" --subtitle "production" --body "v2.1.0 deployed successfully"

# Scoped to workspace
cmux notify --title "Tests Done" --workspace workspace:1
```
