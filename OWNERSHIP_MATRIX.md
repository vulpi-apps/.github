# Vulpi Ecosystem Ownership & Non-Interference Matrix (`OWNERSHIP_MATRIX.md`)

**Status:** Active Governance Policy  
**Authority:** `vulpi-apps` Organization Governance + Milestone R3 Ownership Rules

---

## 1. Non-Interference Mandate (`@medvednikov` Reserved Capabilities)

`@medvednikov` (Alexander Medvednikov) holds exclusive ownership over extending the native API for **14 reserved native capabilities** and two active draft pull requests in `vulpi-apps/vulpi`:

- **Draft PR `vulpi-apps/vulpi#6`** (`feat/linux-system-tray`, commit `1becdbe`) — cross-platform system tray (`webview.TrayConfig`, `webview.run_with_tray`, X11/Wayland SNI/Cocoa/Win32).
- **Draft PR `vulpi-apps/vulpi#8`** (`feat/native-menus-desktop`, commit `8e074f5`) — native application bar and context menus (`MenuItem`, `set_menu`, `show_context_menu`, `menu:action`).

### Hard Rules
1. **Zero interference with `#6` and `#8`:** Never push commits, edit, rebase, merge without explicit request, close, or trigger auto-close bots on `vulpi#6` (`feat/linux-system-tray`) or `vulpi#8` (`feat/native-menus-desktop`).
2. **Zero competing production implementations:** Do not add production V modules (`vulpi/plugins/*`, `vulpi/webview/*`, `vulpi/plugins/adapters/*`) or production npm packages (`@vulpi-apps/plugin-{tray,menu,dialog,clipboard,notification,shortcut,shell,sql,secure-storage,deep-link,autostart,single-instance,window-state,dnd}`) for any of the 14 reserved capabilities.
3. **Test doubles strictly test-only:** Interface test doubles (`runtime.MockBackend`, `webview.MockWebView` inside `*_test.v`, `@vulpi-apps/test` `createMockBridge()`) exist exclusively for unit/contract tests and headless examples. Never export test doubles as production implementations of the 14 reserved capabilities.

---

## 2. Complete 14 Reserved Native Capabilities vs Core Team Shared Seams

| # | Capability ID | Reserved Native Capability | Active PR / Current Artifact | Shared Core Contract / Seam (Core Team Owns) | Test-Double & Non-Interference Boundary |
|---:|---|---|---|---|---|
| 1 | `native-system-tray` | System tray | **`vulpi#6`** (Draft, green CI) | `platform.Capability.tray`, `webview.Config` (`@[params]` compatible), `runtime.LifecycleState` | Never modify PR `#6` or add competing tray FFI. |
| 2 | `native-menus` | Native menus (app bar & context popups) | **`vulpi#8`** (Draft, macOS/Win green, Linux `test` failing) | `webview.WebView` interface seam, `window.__vulpi__.emit` (`menu:action`) | Never add `set_menu`/`show_context_menu` to `main` ahead of `#8` or add unrelated mandatory methods onto `WebView` that break `#8`. Keep `MockWebView` inside `*_test.v`. |
| 3 | `native-dialogs` | Native OS file/message/confirm dialogs | Reserved (`medvednikov_reserved`) | `capabilities.PermissionSet` (`dialog.*`), `ipc.Router`, `@vulpi-apps/api` generic `invoke` | Only `createMockBridge()` may stub `dialog.*` in JS unit tests. Never create V `plugins/dialog`. |
| 4 | `native-clipboard` | Native clipboard read/write | `platform.Capability.clipboard` enum key | `platform.Capability.clipboard`, `capabilities.PermissionSet` (`clipboard.*`), `ipc.Router` | Never implement GTK/Cocoa/Win32 clipboard FFI. |
| 5 | `native-notifications` | Native desktop notifications | `platform.Capability.notifications` enum key | `platform.Capability.notifications`, `capabilities.PermissionSet` (`notifications.*`), `ipc.Router` | Never implement `libnotify`/`UNUserNotificationCenter`/Toast FFI. |
| 6 | `native-global-shortcuts` | System-wide global shortcuts | Reserved (`medvednikov_reserved`) | `capabilities.PermissionSet` (`shortcut.*`), `window.__vulpi__.emit` event seam | Never touch X11/Wayland Portal/Carbon/Win32 `RegisterHotKey` hooks. |
| 7 | `native-shell-sidecars` | Shell execution, URL/file opener, sidecar binaries | `platform.Capability.shell` enum key | `platform.Capability.shell`, `capabilities.PermissionSet` (`shell.*`), `bundler` main binary staging | Never add `os.execute` / child-process spawning adapters (`plugins/shell` or `process_info` spawn). `plugins/process_info` only inspects current app PID/RSS/uptime. |
| 8 | `native-sql-sqlite` | SQL / SQLite database plugin | Reserved (`medvednikov_reserved`) | `plugins.Manifest`, `plugins.Registry`, `capabilities.PermissionSet` (`sql.*`) | Never create `plugins/sql` or `plugins/sqlite`. Core `examples/notes` uses plain KV `plugins/storage`. |
| 9 | `native-secure-storage` | OS keychain / encrypted secret storage | Reserved (`medvednikov_reserved`) | `plugins.Manifest`, `capabilities.PermissionSet` (`secure_storage.*`) | Core `plugins/storage` stays unencrypted plain file KV only; never add Keychain/SecretService/DPAPI encryption or `plugins/keychain`. |
| 10 | `native-deep-links` | Custom URL scheme deep links | Reserved (`medvednikov_reserved`) | Extensible `bundler.PackageConfig` metadata (`Info.plist`/`.desktop` optional fields), `window.__vulpi__.emit` | Never register OS URI schemes or `open-url` handlers. |
| 11 | `native-autostart` | Login/boot autostart | Reserved (`medvednikov_reserved`) | `capabilities.PermissionSet` (`autostart.*`), `plugins.Registry` | Never implement XDG autostart / `SMAppService` / Win32 Run keys. |
| 12 | `native-single-instance` | Single-instance lock & argument forwarding | Reserved (`medvednikov_reserved`) | `runtime.App`, `window.__vulpi__.emit` | Never implement Unix socket / `GtkApplication` / named mutex single-instance locks. |
| 13 | `native-window-state` | Persistent native window bounds & monitor restore | Reserved (`medvednikov_reserved`) | `vulpi.window` pure in-memory `Window` / `WindowConfig` state machine | Keep `vulpi.window` pure logic with no disk persistence or OS geometry polling. |
| 14 | `native-drag-and-drop` | OS file drag-and-drop & native drag regions | Reserved (`medvednikov_reserved`) | `capabilities.PermissionSet`, `window.__vulpi__.emit` | Never implement GTK/Cocoa/WebView2 drop-target FFI or drag-region handlers. |

---

## 3. Core Takeover Team Ownership Scope

The core team (`@ulises-jeremias` & contributors) owns and maintains:
- **Core V framework & runtime (`vulpi`):** `platform`, `capabilities`, `ipc`, `window`, `runtime`, `webview` (Linux WebKitGTK, macOS WKWebView, Windows WebView2, `vulpi://` custom protocol, origin verification, CSP/navigation guard, `dispatch_main`, refcounted multi-window lifecycle, coordinating seamlessly around `#6`/`#8`), `bundler`, `updater`, `cmd/vulpi`, `tools/`, CI/CD, and `docs/adr/`.
- **Non-reserved core plugins (`vulpi/plugins/`):** `fs`, `storage` (plain KV), `http`, `log`, `osinfo`, `i18n`, `adapters`, `localhost`, `oauth`, `power`, `connectivity`, `printing`, `process_info` (self-process metrics only).
- **npm Ecosystem (`vulpi-apps/js`):** `@vulpi-apps/cli`, `@vulpi-apps/cli-{linux,darwin,win32}-{x64,arm64}` (+ validated musl), `@vulpi-apps/api`, `@vulpi-apps/sdk`, `@vulpi-apps/vite-plugin`, `@vulpi-apps/test`, `@vulpi-apps/plugin-sdk`, `@vulpi-apps/automation`, and non-reserved `@vulpi-apps/plugin-*` packages.
- **Ecosystem Repos & Scaffolding:** `conformance`, `examples`, `benchmarks`, `website`, `vulpi-apps.github.io`, `.github`, and official integrations in `Create-Vlang-App` and `Create-Node-App`.

---

## 4. Interface Coordination Rules Around `vulpi#6` & `vulpi#8`

1. **`webview.Config`:** Preserve field order of `title`, `width`, `height`, `url`, `debug`; keep `@[params]` trailing-struct compatibility and sensible zero-value defaults on all new fields.
2. **`webview.WebView`:** Do not add unrelated mandatory methods directly onto `webview.WebView` that would conflict with concrete backend implementations in `#6` or `#8`. Introduce optional sub-interfaces (e.g., `BridgeHost`, `MultiWindowHost`, `MainThreadDispatcher`, `HtmlLoader`, `EvalResultHost`) or runtime adapters (`runtime.WebviewBackend`).
3. **`window.__vulpi__.emit`:** Use `window.__vulpi__.emit(JSON.stringify(event), JSON.stringify(payload))` consistently so `#8`'s `menu:action` events and core native-to-JS events share one contract.
4. **Automated Enforcement:** `.github/danger/danger-core.mjs` exempts `@medvednikov`, `@ulises-jeremias`, `#6`, and `#8` from auto-close/blocking checks, and `vulpi-apps/conformance/check.py` verifies `competitive-matrix.json` keeps all 14 reserved capabilities assigned to `medvednikov_reserved`.
