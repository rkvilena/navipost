Navipost is a Chrome MV3 extension that gives X/Twitter bookmarks a folder
structure. It doesn't replace X's bookmarking — it watches the native bookmark
button, scrapes the post from the page, and manages a local copy through a side
panel. Everything runs in the browser: no backend, no account, no sync.

## The problem
X/Twitter's own bookmark folders are a paid-account feature. Navipost is an
open-source take on the same idea — folder-structured bookmarks — for anyone.
The hard part isn't the UI; it's capturing posts reliably from a page the
extension doesn't control, and keeping that captured data separated per account
without a server.

## Shape of the system
- A content script on X/Twitter observes native bookmark clicks and scrapes tweet data from the DOM — it holds no state and never writes.
- A background service worker is the single hub and the only writer to storage; it routes every message and controls the side panel.
- A popup (status + open-panel) and a side panel (folders, search, moving posts) are read-mostly clients.
- Storage is `chrome.storage.local`, one root object per account handle.
- Flow: native bookmark click → content-script scrape → message to background → mutate storage → `STORAGE_UPDATED` broadcast → UIs refresh.

## Key decisions
- No backend; local-only storage — privacy and zero setup, at the cost of no sync or export and losing everything if browser data is cleared.
- React to X's own bookmark buttons instead of adding one — Navipost organizes a local copy and never touches native bookmarks; the cost is dependence on X's DOM.
- The background worker is the only writer; the content script and UIs send messages and react to broadcasts — one place owns consistency, at the price of an extra message hop.
- Storage is namespaced per detected account handle with a shared fallback key — per-account isolation when detection works, and a safe shared bucket when it doesn't.

## Boundaries
- Pre-release: the system works end to end, but no complete or stable release has shipped yet.
- Local-only and single-browser: Chrome/Chromium 114+ with the Side Panel API; not Firefox or Safari.
- Capture depends on X/Twitter `data-testid` markup; if X changes it, capture and account detection silently stop.
- No automated tests; verification is a manual checklist.

## Stack
Plasmo 0.90.5 · React 18 · TypeScript · Tailwind CSS · `chrome.storage` / `chrome.sidePanel` / `chrome.tabs`

## Going deeper
Architecture and internals: [overview.md](https://github.com/rkvilena/navipost/blob/main/overview.md), [storage.md](https://github.com/rkvilena/navipost/blob/main/overview/storage.md), [messaging.md](https://github.com/rkvilena/navipost/blob/main/overview/messaging.md). Setup, commands, and publishing: [README](https://github.com/rkvilena/navipost/blob/main/README.md).
