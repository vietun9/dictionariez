# Dictionariez Copilot Instructions

## Project Overview
Dictionariez is a cross-browser extension (Chrome, Firefox, Edge) for language learning that enables double-click word lookups across 1000+ dictionaries, pronunciation playback, and Anki flashcard export. It ships in three product variants: **Dictionariez** (full), **Ordböcker** (Swedish-focused), and **SidePal** (side panel).

## Architecture Essentials

### Multi-Product Build System
- **PRODUCT environment variable**: Controls which product to build
  - `Dictionariez` (default): Full extension
  - `Ordböcker`: Swedish-focused variant with different defaults
  - `SidePal`: Side panel version for lighter resource usage
- **BROWSER environment variable**: Targets specific browser (`Chrome`, `Firefox`, `Edge`)
- Products have separate manifests (`manifest.json`, `manifest.ordböcker.json`, `manifest.sidepal.json`) and default dictionary configurations
- Example: `PRODUCT=Ordböcker BROWSER=Firefox npm start` builds Ordböcker for Firefox

### Component Architecture

**Background Service Worker** ([src/background/main.js](src/background/main.js)):
- Initialization orchestrator that awaits all subsystem promises
- Loads product-conditional features (`pnlpal.js` for Dictionariez/Ordböcker, `setupSidePanel.js` for SidePal)
- Message router via [src/background/message.js](src/background/message.js): Listens for `request.type` and dispatches to registered handlers

**Content Scripts**:
- [src/content/preinject.js](src/content/preinject.js): Runs earliest (`document_start`), captures selection/clipboard before page JS interferes
- [src/content/inject.js](src/content/inject.js): Main content script that injects dictionary iframe, handles double-click lookup, integrates with YouTube, Captionz, Anki
- [src/content/dictheader.js](src/content/dictheader.js): Renders dictionary UI inside the injected iframe

**Core Services**:
- **Storage** ([src/background/storage.js](src/background/storage.js)): Chrome sync storage API wrapper, Item class for word entries (`w`, `s` (source), `sc` (sentence context), `r` (rating), `t` (timestamp), `ankiSaved`)
- **Dict** ([src/background/dict.js](src/background/dict.js)): Dictionary management, syncs with cloud, loads product-specific defaults
- **Setting** ([src/background/setting.js](src/background/setting.js)): Configuration storage and defaults
- **Lookup** ([src/background/plain-lookup.js](src/background/plain-lookup.js)): Word definition aggregation from multiple sources

### Message Protocol
Content scripts ↔ Background: `chrome.runtime.sendMessage({type, ...payload})` → message handlers respond via `sendResponse()`. Handlers can be async; return Promises which resolve to response.
Example in [src/background/message.js](src/background/message.js): Register with `message.on("type", callback)`, callback receives `(request, sender)`.

## Build & Development

### Key Commands
- **`npm start`**: Dev server on port 3355; webpack rebuilds on file change; auto-hot-reload for background + content scripts
- **`npm run build`**: Production build to `build/` with minification
- **`npm test`**: Mocha unit tests in browser (sets `UNIT_TEST=true`, opens [test.html](src/test.html))
- **`./pack.sh`**: Packs `build/` into distributable zip for store submission

### Webpack Configuration ([webpack.config.js](webpack.config.js))
- Multiple entry points: `inject`, `preinject`, `dictheader`, `card`, `options`, `background`, `examples`, `share`, `speak`
- LESS → CSS pipeline, file asset handling
- Auto-reload middleware via [utils/webserver.js](utils/webserver.js): Server-sent events detect background/content module changes, triggers reload

### Testing
- **Framework**: Mocha + Chai + Sinon, runs in browser UI
- **Test files**: `*.test.js` in background and content folders
- **Entry point**: [src/other/test.js](src/other/test.js) bundles all tests
- **Patterns**: Use `utils.send("message-type", payload)` to test message handlers; async/await test functions

## Project-Specific Conventions

### Conditional Code
Use `process.env.PRODUCT` and `process.env.BROWSER` for branching:
```javascript
if (process.env.PRODUCT !== "SidePal") {
  // Load full features (Dictionariez/Ordböcker)
}
if (process.env.PRODUCT === "Ordböcker") {
  // Swedish-specific UI
}
```
This compiles away at build time via webpack DefinePlugin.

### File Organization by Function
- `background/`: Service worker, message handlers, state management
- `content/`: Injection, DOM manipulation, user interactions
- `option/`: Options page UI (AngularJS-based)
- `other/`: Utility pages (examples, share, test)
- `shared-readonly/`: Aliased to `utils` in webpack; shared utilities

### State & Storage Pattern
- Chrome sync storage key format: `w-{word}` for word history, other keys unprefixed
- `Item` class in storage.js encapsulates word metadata; methods: `save()`, `update()`, `remove()`, static `getAll()`

### Key Dependencies
- **AngularJS 1.8**: Options page framework
- **jQuery**: DOM manipulation
- **RequireJS/Webpack**: Module loading (mixed legacy + ES6 modules)
- **Less**: CSS preprocessing
- **Mocha/Chai/Sinon**: Testing

## Critical Integration Points
- **Chrome Extension APIs**: `chrome.runtime.sendMessage()`, `chrome.storage.sync`, `chrome.tabs.create()`, `chrome.contextMenus`
- **Content script injection**: All `<all_urls>` matching; preinject runs first to beat page JS
- **Dictionary data**: Loaded from external APIs; aggregation logic in plain-lookup.js prioritizes by language/source
- **Anki export**: Via separate window ([src/background/ankiwindow.js](src/background/ankiwindow.js)), communicates with Anki desktop via HTTP

## Common Tasks

**Adding a new message handler**: 
1. Register in background service: `message.on("your-type", async (req, sender) => {...})`
2. Call from content script: `chrome.runtime.sendMessage({type: "your-type", data: ...})`

**Adding product variant logic**: 
1. Check `process.env.PRODUCT` in affected modules
2. Create variant manifest/defaults if needed
3. Test with `PRODUCT=YourProduct npm start`

**Debugging**: 
1. Background: `chrome://extensions` → Details → "Inspect views: service worker"
2. Content script: Right-click page → Inspect → Console in iframe for injected content
3. Webpack: Check build logs in terminal for errors

## Work Style for Agents
- Prefer clear, minimal code with brief comments only where logic is non-obvious; keep to ASCII unless existing files require otherwise.
- Avoid removing user changes; avoid destructive git commands.
- When unsure about requirements, consult docs and ask the user before deviating.