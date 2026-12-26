# Vulpi Ecosystem Ownership & Non-Interference Matrix (`OWNERSHIP_MATRIX.md`)

**Status:** Active Governance Policy (Post-M1–M3 Integration Sync)  
**Authority:** `vulpi-apps` Organization Governance + Milestone R3 Ownership Rules

---

## 1. `@medvednikov` Native Capabilities: Integrated Status & Non-Interference Mandate

`@medvednikov` (Alexander Medvednikov) holds capability ownership over the **14 native desktop capabilities** across `vulpi-apps/vulpi`.

All **14 `@medvednikov` pull requests (`#6`, `#8`, `#12`–`#15`, `#17`–`#24`)** have been **cleanly integrated into `vulpi-apps/vulpi` `main`** while strictly preserving `@medvednikov`'s commit authorship (`git log --author=medvednikov`).

### Ongoing Governance & Non-Interference Rules
1. **Respect capability ownership on `main`:** Do not rewrite, remove, or introduce competing duplicate implementations of the 14 `@medvednikov`-authored native capability surfaces (`webview` native desktop modules, `plugins/sidecar`, `plugins/sql`) without explicit coordination with `@medvednikov`.
2. **Preserve authorship & active branch hygiene:** Preserve contributor/maintainer commit authorship across rebases or cherry-picks, and never auto-close or disrupt `@medvednikov` PRs/branches.
3. **Test doubles strictly test-only:** Interface test doubles (`runtime.MockBackend`, `webview.MockWebView` inside `*_test.v`, `@vulpi-apps/test` `createMockBridge()`) exist exclusively for unit/contract tests and headless examples. Never export test doubles as production implementations.

---

## 2. Complete 14 Native Capabilities (Integrated PRs) vs Core Team Shared Seams

| # | Capability ID | Native Capability | Integrated PR (`vulpi-apps/vulpi`) | Shared Core Contract / Seam (Core Team Owns) | Coordination & Boundary Rule |
|---:|---|---|---|---|---|
| 1 | `native-system-tray` | System tray | **`vulpi#6`** (`feat/linux-system-tray`, merged `fef283a`) | `platform.Capability.tray`, `webview.Config` (`@[params]` compatible), `runtime.LifecycleState` | Preserve `TrayConfig` / `run_with_tray` contracts; no duplicate tray FFI. |
| 2 | `native-menus` | Native menus (app bar & context popups) | **`vulpi#8`** (`feat/native-menus-desktop`, merged `4d3eaf4`) | `webview.WebView` interface seam, `window.__vulpi__.emit` (`menu:action`) | Keep `MockWebView` inside `*_test.v`; avoid breaking `MenuItem` / `set_menu` / `show_context_menu`. |
| 3 | `native-dialogs` | Native OS file/folder/message dialogs | **`vulpi#12`** (`feat/native-dialogs-desktop`, merged `7d22322`) | `capabilities.PermissionSet` (`dialog.*`), `ipc.Router`, `@vulpi-apps/api` generic `invoke` | Keep `createMockBridge()` test-only; preserve native dialog bindings. |
| 4 | `native-clipboard` | Native clipboard read/write | **`vulpi#13`** (`feat/native-clipboard-desktop`, merged `5fe4023`) | `platform.Capability.clipboard`, `capabilities.PermissionSet` (`clipboard.*`), `ipc.Router` | Preserve native GTK/Cocoa/Win32 clipboard implementation; no competing FFI. |
| 5 | `native-notifications` | Native desktop notifications | **`vulpi#14`** (`feat/native-notifications-desktop`, merged `f296d01`) | `platform.Capability.notifications`, `capabilities.PermissionSet` (`notifications.*`), `ipc.Router` | Preserve native notification bindings; no competing notification FFI. |
| 6 | `native-global-shortcuts` | System-wide global shortcuts | **`vulpi#15`** (`feat/native-global-shortcuts-desktop`, merged `8ea86c8`) | `capabilities.PermissionSet` (`shortcut.*`), `window.__vulpi__.emit` event seam | Preserve X11/Wayland/Cocoa/Win32 shortcut bindings without duplicate hooks. |
| 7 | `native-shell-sidecars` | Shell execution, URL/file opener, sidecar binaries | **`vulpi#17`** (`feat/native-sidecars`, merged `e0b5a57`) | `platform.Capability.shell`, `capabilities.PermissionSet` (`shell.*`), `bundler` main binary staging | `plugins/sidecar` owns allowlisted sidecar execution; `plugins/process_info` remains read-only self-process metrics only. |
| 8 | `native-sql-sqlite` | SQL / SQLite database plugin | **`vulpi#18`** (`feat/sqlite-plugin`, merged `fdb3ce0`) | `plugins.Manifest`, `plugins.Registry`, `capabilities.PermissionSet` (`sql.*`) | `plugins/sql` owns SQLite support; core `plugins/storage` stays plain KV only. |
| 9 | `native-secure-storage` | OS keychain / encrypted secret storage | **`vulpi#19`** (`feat/native-secure-storage`, merged `9962d74`) | `plugins.Manifest`, `capabilities.PermissionSet` (`secure_storage.*`) | Preserve OS Keychain/SecretService/DPAPI backend; `plugins/storage` stays unencrypted plain file KV. |
| 10 | `native-deep-links` | Custom URL scheme deep links | **`vulpi#20`** (`feat/native-deep-links`, merged `ff973b7`) | `bundler.PackageConfig` metadata (`Info.plist`/`.desktop` optional fields), `window.__vulpi__.emit` | Coordinate bundler URI-scheme metadata with `@medvednikov`'s deep-link handler. |
| 11 | `native-autostart` | Login/boot autostart | **`vulpi#21`** (`feat/native-autostart`, merged `8fd7cf7`) | `capabilities.PermissionSet` (`autostart.*`), `plugins.Registry` | Preserve user-controlled XDG/`SMAppService`/Win32 Run key implementation. |
| 12 | `native-single-instance` | Single-instance lock & argument forwarding | **`vulpi#22`** (`feat/native-single-instance`, merged `9fa2099`) | `runtime.App`, `window.__vulpi__.emit` | Preserve single-instance lock & argument forwarding contracts. |
| 13 | `native-window-state` | Persistent native window bounds & monitor restore | **`vulpi#23`** (`feat/native-window-state`, merged `5b649e2`) | `vulpi.window` pure in-memory `Window` / `WindowConfig` state machine | Keep `vulpi.window` pure state logic; native bounds persistence lives in `webview`. |
| 14 | `native-drag-and-drop` | OS file drag-and-drop & native drag regions | **`vulpi#24`** (`feat/native-file-drop`, merged `a915058`) | `capabilities.PermissionSet`, `window.__vulpi__.emit` | Preserve native drop-target inbox & FFI handlers. |

---

## 3. Core Team Ownership Scope & Expanded Repository Inventory

The core team (`@ulises-jeremias` & contributors) owns and maintains:
- **Core V framework & runtime (`vulpi`):** `platform`, `capabilities`, `ipc`, `window`, `runtime`, `webview` (Linux WebKitGTK, macOS WKWebView, Windows WebView2, Android `android.webkit.WebView` JNI, iOS `UIKit` + `WKWebView`, `vulpi://` custom protocol, origin verification, CSP/navigation guard, `dispatch_main`, refcounted multi-window lifecycle, optional CEF Level 2 scaffolding), `bundler` (Linux `.desktop`/`.deb`/AppImage/RPM/`.tar.gz`, macOS `.app`/`.dmg`/`.pkg`, Windows NSIS/MSI, Android `.apk`/`.aab`, iOS Simulator `.app` & `.ipa`, `SHA256SUMS`, CycloneDX/SPDX SBOMs), `updater` (Ed25519 RFC 8032 verification, SemVer 2.0.0, streaming download, crash-recovery rollback), full `cmd/vulpi` CLI (incl. pure-V QR code encoder and `vulpi dev --target` LAN install server), `tools/`, CI/CD, and `docs/adr/`.
- **Core & official plugins (`vulpi/plugins/`):** `fs`, `storage` (plain KV), `http`, `log`, `osinfo`, `i18n`, `localhost`, `oauth`, `power`, `connectivity`, `printing`, `process_info` (self-process metrics only), and `terminal` (`libwitty-vt` + built-in V VT engine), plus `plugins/adapters` and the `PluginHost` / `PluginTestHarness` SDK (`ADR-0010`), with fail-closed mobile fallbacks for desktop-only confinement/idle surfaces.
- **npm Ecosystem (`vulpi-apps/js`):** `@vulpi-apps/cli`, `@vulpi-apps/cli-{linux,darwin,win32}-{x64,arm64}` (+ musl), `@vulpi-apps/api`, `@vulpi-apps/sdk`, `@vulpi-apps/vite-plugin`, `@vulpi-apps/test`, `@vulpi-apps/plugin-sdk`, `@vulpi-apps/automation`, `@vulpi-apps/plugin-terminal`, and official non-reserved `@vulpi-apps/plugin-*` packages.

### Expanded Organization & Integration Repository Inventory

| Repository | Role & Ownership Scope | Current Status |
|---|---|---|
| [`vulpi-apps/vulpi`](https://github.com/vulpi-apps/vulpi) | Core V framework, native desktop & mobile webview backends (Linux, macOS, Windows, Android, iOS), 14 integrated `@medvednikov` native desktop capabilities, 12 non-reserved plugins + Plugin SDK, full CLI + QR mobile dev server, cross-OS/mobile bundler, signed updater | Active (versioned via `v.mod` / `cmd/vulpi/version.v` on `main`) |
| [`vulpi-apps/js`](https://github.com/vulpi-apps/js) | npm workspaces monorepo (`@vulpi-apps/api`, `@vulpi-apps/sdk`, zero-postinstall `@vulpi-apps/cli` + platform packages, `vite-plugin`, `test`, `plugin-sdk`, `automation`, `plugin-*`) | Live on npm (`@vulpi-apps/*`, CI green) |
| [`vulpi-apps/action`](https://github.com/vulpi-apps/action) | Official composite GitHub Action to install/verify `vulpi` CLI, run frontend builds, `check`/`build`/`bundle`, emit `SHA256SUMS` & Ed25519 updater manifests | Active (multi-OS CI + MegaLinter green) |
| [`vulpi-apps/homebrew-tap`](https://github.com/vulpi-apps/homebrew-tap) | Official Homebrew tap (`brew tap vulpi-apps/tap && brew install vulpi`) with automated release-dispatch formula updates | Active (CI green) |
| [`vulpi-apps/aur-package`](https://github.com/vulpi-apps/aur-package) | Official Arch Linux AUR definitions (`vulpi` source & `vulpi-bin` binary) with `makepkg` CI and release sync automation | Active (CI green) |
| [`vulpi-apps/examples`](https://github.com/vulpi-apps/examples) | Headless and mobile reference applications (`multimedia-studio`, `ai-app-playground`, `streaming-workbench`, `desktop-notes-studio`, `minimal`, `multi-window`, `markdown-editor`, `ipc-echo`, `plugin-bridge`, `notes`, `mobile-probe`) | Active (level 4 headless CI green) |
| [`vulpi-apps/benchmarks`](https://github.com/vulpi-apps/benchmarks) | Reproducible startup, binary size, RSS, and in-process IPC dispatch benchmarks | Active (level 4 headless CI green) |
| [`vulpi-apps/conformance`](https://github.com/vulpi-apps/conformance) | Cross-repo standards checker, single-source version gates, and `competitive-matrix.json` validation | Active (CI green) |
| [`vulpi-apps/website`](https://github.com/vulpi-apps/website) | Accessible EN/ES documentation and website source | Live (`Pages` CI green) |
| [`vulpi-apps/vulpi-apps.github.io`](https://github.com/vulpi-apps/vulpi-apps.github.io) | GitHub Pages apex deployment host serving `https://vulpi-apps.github.io/` | Live (`HTTP 200`, `Pages` CI green) |
| [`vulpi-apps/.github`](https://github.com/vulpi-apps/.github) | Org profile, Veasel-in-fox-costume brand suite, `ENGINEERING_STANDARDS.md`, `OWNERSHIP_MATRIX.md`, DangerJS policy, MegaLinter defaults | Active (`Standards CI` + `MegaLinter` green) |
| [`Create-Vlang-App/cva-templates`](https://github.com/Create-Vlang-App/cva-templates) | Official `templates/vulpi` V starter (`vulpi.runtime`, native `webview`, `MockBackend` tests) | Active (`templates/vulpi` live) |
| [`Create-Node-App/cna-templates`](https://github.com/Create-Node-App/cna-templates) | Official Node/frontend `vulpi-desktop` starter template & extension (`@vulpi-apps/api`, `@vulpi-apps/cli`, `@vulpi-apps/vite-plugin`) | Merged & live (`cna-templates#497`) |

---

## 4. Interface Coordination Rules & Automated Enforcement

1. **`webview.Config`:** Preserve field order of `title`, `width`, `height`, `url`, `debug`; keep `@[params]` trailing-struct compatibility and sensible zero-value defaults on all new fields.
2. **`webview.WebView`:** Keep optional sub-interfaces (`BridgeHost`, `MultiWindowHost`, `MainThreadDispatcher`, `HtmlLoader`, `EvalResultHost`) and runtime adapters (`runtime.WebviewBackend`) decoupled so concrete native backend extensions never conflict.
3. **`window.__vulpi__.emit`:** Use `window.__vulpi__.emit(JSON.stringify(event), JSON.stringify(payload))` consistently across native-to-JS events (`menu:action`, deep links, drag-and-drop, power/connectivity events).
4. **Automated Enforcement:** `.github/danger/danger-core.mjs` exempts `@medvednikov`, `@ulises-jeremias`, and protected reserved-capability branches/PRs from auto-close or blocking checks, and `vulpi-apps/conformance/check.py` verifies `competitive-matrix.json` preserves `@medvednikov` attribution (`medvednikov_reserved`) across all 14 reserved native capabilities.
