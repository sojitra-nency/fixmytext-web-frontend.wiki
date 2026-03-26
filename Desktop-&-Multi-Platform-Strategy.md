# Desktop & Multi-Platform Strategy

Reference wiki for future implementation. Electron desktop app, VS Code extension, and browser extension roadmap.

All targets wrap the same React + Vite frontend and connect to the same remote FastAPI backend. No local backend is needed.

---

## Technology Choice: Electron

Electron wraps the existing React+Vite frontend in a native desktop window with bundled Chromium. No rewrite needed.

### Why Electron over Tauri

| Factor | Electron | Tauri |
|--------|----------|-------|
| Code reuse with VS Code extension | Excellent (same Chromium engine) | Different engine (OS webview) |
| Build toolchain | JS/TS only (npm) | Requires Rust + Cargo + platform SDKs |
| Cross-platform packaging | Mature (electron-builder, 10+ years) | Newer, occasional platform issues |
| Bundle size | ~80-120 MB | ~10-20 MB |
| Community | VS Code, Slack, Discord, Figma | Growing but smaller |
| Native features needed | None (remote API) -- overhead is negligible | Rust backend power is unused |

**Bundle size tradeoff is acceptable** because the app connects to a remote API (no local backend to keep small), and the code-sharing benefits across web/desktop/VS Code/browser extension are significant.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                    React + Vite Frontend                  │
│                    (shared codebase)                      │
└──────────┬──────────┬──────────┬──────────┬──────────────┘
           │          │          │          │
     ┌─────▼────┐ ┌───▼───┐ ┌───▼───┐ ┌───▼──────┐
     │ Browser  │ │Electron│ │VS Code│ │ Browser  │
     │ (Web)    │ │Desktop │ │Ext.   │ │ Extension│
     └──────────┘ └────────┘ └───────┘ └──────────┘
           │          │          │          │
           └──────────┴──────────┴──────────┘
                          │
                    ┌─────▼──────┐
                    │  FastAPI   │
                    │  Backend   │
                    └────────────┘
```

| Target | How it loads the UI | Runtime |
|--------|-------------------|---------|
| Web app | Browser navigates to hosted site | Chrome/Firefox/Edge |
| Desktop app | Electron window loads `frontend/dist/` | Bundled Chromium |
| VS Code extension | WebviewPanel loads `frontend/dist/` | VS Code's Chromium |
| Browser extension | Popup/sidepanel loads subset of React components | Browser engine |

Accounts are shared -- web and desktop users authenticate with the same JWT system. The backend cannot distinguish between web and desktop requests.

---

## Project Structure (Planned)

```
FixMyText/
  fixmytext-web-frontend/       # SHARED -- React+Vite app (unchanged)
  backend/                       # UNCHANGED -- remote FastAPI + PostgreSQL
  desktop/                       # NEW -- Electron shell
    package.json                 # Electron + electron-builder deps
    electron-builder.yml         # Packaging config (exe/deb/dmg)
    src/
      main.js                    # Electron main process
      preload.js                 # Context bridge (isDesktop flag, native APIs)
    resources/
      icon.ico                   # Windows icon
      icon.png                   # Linux icon (512x512)
      icon.icns                  # macOS icon
  extensions/                    # FUTURE
    vscode/                      # VS Code extension (webview loads same React app)
    browser/                     # Browser extension (MV3, shared React components)
  .github/workflows/
    desktop-release.yml          # CI: matrix build for 3 platforms
```

---

## Changes to Existing Frontend Codebase

Only 3 minor changes needed in the existing frontend:

### 1. Relative Asset Paths in Vite Config

**File:** `vite.config.js`

Add `base: './'` so built assets use relative paths (required for `file://` protocol in Electron production mode). Does not affect the web version.

```js
export default defineConfig({
  base: './',
  plugins: [react()],
  // ... rest unchanged
})
```

### 2. Conditional Router for Electron

**File:** `src/App.jsx`

`BrowserRouter` doesn't work with `file://` protocol. Use `HashRouter` when inside Electron.

```jsx
import { BrowserRouter, HashRouter, Routes, Route } from 'react-router-dom';
const Router = window.desktopAPI?.isDesktop ? HashRouter : BrowserRouter;
```

### 3. Share Link URLs (Minor)

When `window.desktopAPI?.isDesktop`, use the web app URL (e.g., `https://fixmytext.com`) instead of `window.location.origin` for shareable links.

---

## Desktop-Specific Features (via Electron)

These features are unavailable in the web version but possible in the desktop app:

- **File > Open** -- `dialog.showOpenDialog()` opens native OS file picker
- **File > Save / Save As** -- `dialog.showSaveDialog()` writes to disk
- **Native menu bar** -- File, Edit, View, Help with keyboard shortcuts (Ctrl+S, Ctrl+O)
- **Drag & drop** files into the window
- **System tray** integration
- **Native OS notifications**
- **Auto-updates** via electron-updater

---

## New Files to Create

### `desktop/package.json`

```json
{
  "name": "fixmytext-desktop",
  "version": "0.1.0",
  "private": true,
  "main": "src/main.js",
  "scripts": {
    "dev": "concurrently \"npm run dev --prefix ../fixmytext-web-frontend\" \"wait-on http://localhost:3000 && electron .\"",
    "build": "npm run build --prefix ../fixmytext-web-frontend && electron-builder",
    "build:win": "npm run build --prefix ../fixmytext-web-frontend && electron-builder --win",
    "build:linux": "npm run build --prefix ../fixmytext-web-frontend && electron-builder --linux",
    "build:mac": "npm run build --prefix ../fixmytext-web-frontend && electron-builder --mac"
  },
  "devDependencies": {
    "electron": "^33.0.0",
    "electron-builder": "^25.0.0",
    "concurrently": "^9.0.0",
    "wait-on": "^8.0.0"
  }
}
```

### `desktop/src/main.js`

```js
const { app, BrowserWindow } = require('electron');
const path = require('path');

const isDev = !app.isPackaged;

function createWindow() {
  const win = new BrowserWindow({
    width: 1280,
    height: 800,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false,
    },
  });

  if (isDev) {
    win.loadURL('http://localhost:3000');
    win.webContents.openDevTools();
  } else {
    win.loadFile(path.join(__dirname, '../../fixmytext-web-frontend/dist/index.html'));
  }
}

app.whenReady().then(createWindow);
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});
```

### `desktop/src/preload.js`

```js
const { contextBridge } = require('electron');

contextBridge.exposeInMainWorld('desktopAPI', {
  isDesktop: true,
  platform: process.platform,
});
```

### `desktop/electron-builder.yml`

```yaml
appId: com.fixmytext.desktop
productName: FixMyText
directories:
  output: dist-installers
files:
  - src/**/*
extraResources:
  - from: "../fixmytext-web-frontend/dist"
    to: "frontend"
    filter: ["**/*"]
win:
  target:
    - nsis
  icon: resources/icon.ico
linux:
  target:
    - deb
    - AppImage
  icon: resources/icon.png
  category: Utility
mac:
  target:
    - dmg
  icon: resources/icon.icns
  category: public.app-category.utilities
nsis:
  oneClick: false
  allowToChangeInstallationDirectory: true
```

---

## Implementation Phases

### Phase 1: Desktop App (Electron)

1. Create `desktop/` directory with package.json, main.js, preload.js
2. Create app icons (ico, icns, png from single source)
3. Write electron-builder.yml
4. Apply 3 frontend changes (vite base path + conditional router + share links)
5. Test dev mode: Vite + Electron together
6. Test production build: build frontend, then electron-builder
7. Verify .exe installer works on Windows

### Phase 2: Cross-Platform CI

8. GitHub Actions matrix workflow (windows/ubuntu/macos runners)

```yaml
strategy:
  matrix:
    os: [windows-latest, ubuntu-latest, macos-latest]
```

9. Test .deb and AppImage on Linux
10. Test .dmg on macOS (requires Apple Developer account for signing)
11. Configure electron-updater for auto-updates via GitHub Releases

### Phase 3: VS Code Extension (Future)

12. Scaffold extension with `yo code`
13. Register WebviewPanel that loads `frontend/dist/`
14. Add message passing for editor integration:
    - Insert transformed text into editor
    - Command palette: `FixMyText: Uppercase`, `FixMyText: Summarize`, etc.
    - Context menu: right-click selected text for FixMyText submenu
    - Configurable keyboard shortcuts
15. Publish to VS Code Marketplace

### Phase 4: Browser Extension (Future)

16. Create Manifest V3 manifest (compatible with Chrome, Firefox, Edge)
17. Separate Vite entry point for extension popup/sidepanel
18. Import shared components from `frontend/src/`
19. UI surfaces:
    - **Popup** -- Click extension icon for mini tool panel
    - **Sidepanel** -- Full sidebar with complete tool set
    - **Context menu** -- Right-click selected text to transform
20. Permissions: `activeTab`, `contextMenus`, `storage` (no broad host permissions needed)
21. Publish to Chrome Web Store, Firefox Add-ons, Edge Add-ons

---

## Implementation Priority

| Phase | Effort | Value | Status |
|-------|--------|-------|--------|
| Phase 1: Electron | Medium | Desktop presence, offline-capable UI | Planned |
| Phase 2: CI/CD | Low | Automated releases for all platforms | Planned |
| Phase 3: VS Code | Medium | Developer audience, editor integration | Planned |
| Phase 4: Browser Ext. | Medium | Broadest reach, context menu UX | Planned |

---

## FAQ

### Performance

The app runs identically to Chrome -- Electron bundles the same Chromium engine. Memory usage is ~100-150MB (one Chrome tab). For a text tool, this is excellent.

### Offline Capabilities

Core text operations (case conversion, whitespace, word count) work offline since they run client-side. AI features, auth, gamification, history, and payments require the backend (internet connection). The desktop app shows a "no connection" message for backend-dependent features when offline.

### Billing and User Accounts

Desktop users use the **same accounts and subscriptions** as web users. The desktop app connects to the same backend API with the same JWT auth. A premium web user is premium on desktop (and vice versa). No separate billing system needed.

### Security

- Frontend code is bundled/minified but still JavaScript (visible to determined users, same as any web app via browser DevTools)
- All business logic, API keys, payment processing, and secrets live on the backend (not exposed)
- Electron runs with `contextIsolation: true` and `nodeIntegration: false` for security
- The preload script acts as a controlled bridge between Node.js and the renderer

### Auto-Updates and Distribution

- **Distribution:** Website downloads, GitHub Releases (free), or app stores
- **Auto-updates:** `electron-updater` checks GitHub Releases for new versions
- **Signing:** macOS requires Apple Developer account ($99/year) for notarization. Windows Authenticode signing is optional but recommended. Linux needs no signing.

### Packaging Formats

| Platform | Format |
|----------|--------|
| Windows | `.exe` (NSIS installer) |
| macOS | `.dmg` |
| Linux | `.deb`, `.AppImage` |
