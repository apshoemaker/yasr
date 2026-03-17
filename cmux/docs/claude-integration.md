# Claude AI Integration

cmux has built-in Claude Code integration.

## Commands

| Command | Flags | Description |
|---------|-------|-------------|
| `claude-teams [claude-args...]` | — | Launch Claude with team arguments. Passes all args through to Claude |
| `claude-hook` | `<session-start\|stop\|notification> [--workspace <id>] [--surface <id>]` | Trigger Claude lifecycle hooks |

## Hook Events

| Event | When |
|-------|------|
| `session-start` | Claude session begins |
| `stop` | Claude session ends |
| `notification` | Claude sends a notification |

## Examples

```bash
# Launch Claude with team context
cmux claude-teams

# Trigger session hooks manually
cmux claude-hook session-start
cmux claude-hook notification --workspace workspace:1
```
