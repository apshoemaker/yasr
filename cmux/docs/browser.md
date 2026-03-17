# Built-in Browser (Playwright-style API)

cmux includes a full Chromium browser with Playwright-style automation.

## Navigation

| Command | Flags | Description |
|---------|-------|-------------|
| `browser open [url]` | — | Open browser in current workspace |
| `browser open-split [url]` | — | Open browser as split |
| `browser goto <url>` | `[--snapshot-after]` | Navigate to URL |
| `browser navigate <url>` | `[--snapshot-after]` | Alias for goto |
| `browser back` | `[--snapshot-after]` | Go back |
| `browser forward` | `[--snapshot-after]` | Go forward |
| `browser reload` | `[--snapshot-after]` | Reload page |
| `browser url` / `browser get-url` | — | Get current URL |

## Page Inspection

| Command | Flags | Description |
|---------|-------|-------------|
| `browser snapshot` | `[--interactive\|-i] [--cursor] [--compact] [--max-depth <n>] [--selector <css>]` | Get accessibility tree snapshot. `--interactive` shows only interactive elements |
| `browser screenshot` | `[--out <path>] [--json]` | Take screenshot |
| `browser get url` | — | Get current URL |
| `browser get title` | — | Get page title |
| `browser get text [selector]` | — | Get text content |
| `browser get html [selector]` | — | Get HTML content |
| `browser get value <selector>` | — | Get input value |
| `browser get attr <selector> <attr>` | — | Get element attribute |
| `browser get count <selector>` | — | Count matching elements |
| `browser get box <selector>` | — | Get bounding box |
| `browser get styles <selector>` | — | Get computed styles |

## Interaction

| Command | Flags | Description |
|---------|-------|-------------|
| `browser click <selector>` | `[--snapshot-after]` | Click element |
| `browser dblclick <selector>` | `[--snapshot-after]` | Double-click element |
| `browser hover <selector>` | `[--snapshot-after]` | Hover over element |
| `browser focus <selector>` | `[--snapshot-after]` | Focus element |
| `browser type <selector> <text>` | `[--snapshot-after]` | Type text into element |
| `browser fill <selector> [text]` | `[--snapshot-after]` | Fill input (empty text clears) |
| `browser press <key>` | `[--snapshot-after]` | Press key |
| `browser keydown <key>` | `[--snapshot-after]` | Key down |
| `browser keyup <key>` | `[--snapshot-after]` | Key up |
| `browser select <selector> <value>` | `[--snapshot-after]` | Select dropdown option |
| `browser check <selector>` | `[--snapshot-after]` | Check checkbox |
| `browser uncheck <selector>` | `[--snapshot-after]` | Uncheck checkbox |
| `browser scroll` | `[--selector <css>] [--dx <n>] [--dy <n>] [--snapshot-after]` | Scroll page or element |
| `browser scroll-into-view <selector>` | `[--snapshot-after]` | Scroll element into view |
| `browser highlight <selector>` | — | Highlight element visually |

## JavaScript Execution

| Command | Flags | Description |
|---------|-------|-------------|
| `browser eval <script>` | — | Execute JavaScript in page context |
| `browser addinitscript <script>` | — | Add script to run on every page load |
| `browser addscript <script>` | — | Add script to current page |
| `browser addstyle <css>` | — | Inject CSS |

## Waiting

| Command | Flags | Description |
|---------|-------|-------------|
| `browser wait` | `[--selector <css>] [--text <text>] [--url-contains <text>] [--load-state <interactive\|complete>] [--function <js>] [--timeout-ms <ms>]` | Wait for condition |

## Element Queries

| Command | Flags | Description |
|---------|-------|-------------|
| `browser is visible <selector>` | — | Check visibility |
| `browser is enabled <selector>` | — | Check enabled state |
| `browser is checked <selector>` | — | Check checked state |
| `browser find role <role>` | — | Find by ARIA role |
| `browser find text <text>` | — | Find by text content |
| `browser find label <text>` | — | Find by label |
| `browser find placeholder <text>` | — | Find by placeholder |
| `browser find alt <text>` | — | Find by alt text |
| `browser find title <text>` | — | Find by title |
| `browser find testid <id>` | — | Find by test ID |
| `browser find first` | — | First element |
| `browser find last` | — | Last element |
| `browser find nth <n>` | — | Nth element |

## Tabs & Frames

| Command | Flags | Description |
|---------|-------|-------------|
| `browser tab new [url]` | — | New browser tab |
| `browser tab list` | — | List tabs |
| `browser tab switch <index>` | — | Switch tab |
| `browser tab close [index]` | — | Close tab |
| `browser frame <selector>` | — | Switch to iframe |
| `browser frame main` | — | Switch to main frame |

## State & Storage

| Command | Flags | Description |
|---------|-------|-------------|
| `browser cookies get [url]` | — | Get cookies |
| `browser cookies set <json>` | — | Set cookies |
| `browser cookies clear` | — | Clear cookies |
| `browser storage local get <key>` | — | Get localStorage |
| `browser storage local set <key> <value>` | — | Set localStorage |
| `browser storage local clear` | — | Clear localStorage |
| `browser storage session get <key>` | — | Get sessionStorage |
| `browser storage session set <key> <value>` | — | Set sessionStorage |
| `browser storage session clear` | — | Clear sessionStorage |
| `browser state save <path>` | — | Save browser state |
| `browser state load <path>` | — | Load browser state |

## Debugging

| Command | Flags | Description |
|---------|-------|-------------|
| `browser console list` | — | List console messages |
| `browser console clear` | — | Clear console |
| `browser errors list` | — | List page errors |
| `browser errors clear` | — | Clear errors |
| `browser dialog accept [text]` | — | Accept dialog |
| `browser dialog dismiss [text]` | — | Dismiss dialog |
| `browser download wait` | `[--path <path>] [--timeout-ms <ms>]` | Wait for download |
| `browser identify` | `[--surface <id>]` | Identify browser surface |

## Undocumented Socket API Methods

These are available via the socket but may not have full CLI wrappers:
- `browser.geolocation.set` - Set geolocation
- `browser.input_keyboard` / `browser.input_mouse` / `browser.input_touch` - Raw input
- `browser.is_webview_focused` / `browser.focus_webview` - Focus management
- `browser.network.requests` / `browser.network.route` / `browser.network.unroute` - Network interception
- `browser.offline.set` - Simulate offline
- `browser.screencast.start` / `browser.screencast.stop` - Screen recording
- `browser.trace.start` / `browser.trace.stop` - Performance tracing
- `browser.viewport.set` - Set viewport size
