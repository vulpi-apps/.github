<div align="center">
  <p>
    <img
      src="../assets/vulpi-logo.png"
      width="176"
      height="176"
      alt="Vulpi — Veasel in a fox costume"
    >
  </p>
  <h1>Vulpi</h1>
  <p>
    <strong>Web technologies. Native power. Built with V.</strong>
  </p>
  <p>
    Cross-platform desktop application ecosystem in <a href="https://vlang.io"><strong>V</strong></a> (<code>0.5.3+</code>) powered by native OS webviews (<strong>Linux WebKitGTK 4.1</strong>, <strong>macOS WKWebView</strong>, and <strong>Windows WebView2</strong>), typed IPC, deny-by-default capabilities, Ed25519 updater verification, and native app bundling.
  </p>
  <p>
    <a href="https://github.com/vulpi-apps/vulpi/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/vulpi/actions/workflows/ci.yml/badge.svg?branch=main" alt="vulpi CI">
    </a>
    <a href="https://github.com/vulpi-apps/js/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/js/actions/workflows/ci.yml/badge.svg?branch=main" alt="js CI">
    </a>
    <a href="https://github.com/vulpi-apps/action/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/action/actions/workflows/ci.yml/badge.svg?branch=main" alt="action CI">
    </a>
    <a href="https://github.com/vulpi-apps/homebrew-tap/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/homebrew-tap/actions/workflows/ci.yml/badge.svg?branch=main" alt="homebrew-tap CI">
    </a>
    <a href="https://github.com/vulpi-apps/aur-package/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/aur-package/actions/workflows/ci.yml/badge.svg?branch=main" alt="aur-package CI">
    </a>
    <br>
    <a href="https://github.com/vulpi-apps/examples/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/examples/actions/workflows/ci.yml/badge.svg?branch=main" alt="examples CI">
    </a>
    <a href="https://github.com/vulpi-apps/benchmarks/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/benchmarks/actions/workflows/ci.yml/badge.svg?branch=main" alt="benchmarks CI">
    </a>
    <a href="https://github.com/vulpi-apps/conformance/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/conformance/actions/workflows/ci.yml/badge.svg?branch=main" alt="conformance CI">
    </a>
    <a href="https://github.com/vulpi-apps/website/actions/workflows/pages.yml">
      <img src="https://github.com/vulpi-apps/website/actions/workflows/pages.yml/badge.svg?branch=main" alt="website Pages">
    </a>
    <a href="https://github.com/vulpi-apps/vulpi-apps.github.io/actions/workflows/pages.yml">
      <img src="https://github.com/vulpi-apps/vulpi-apps.github.io/actions/workflows/pages.yml/badge.svg?branch=main" alt="vulpi-apps.github.io Pages">
    </a>
    <a href="https://github.com/vulpi-apps/.github/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/.github/actions/workflows/ci.yml/badge.svg?branch=main" alt=".github Standards CI">
    </a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/V-0.5.3%2B-4A79B8?style=flat" alt="V 0.5.3+">
    <img src="https://img.shields.io/badge/Linux-WebKitGTK%204.1-F97316?style=flat" alt="Linux WebKitGTK 4.1">
    <img src="https://img.shields.io/badge/macOS-WKWebView-3B5373?style=flat" alt="macOS WKWebView">
    <img src="https://img.shields.io/badge/Windows-WebView2-0EA5E9?style=flat" alt="Windows WebView2">
    <a href="https://github.com/vulpi-apps/vulpi/releases/tag/v0.13.0">
      <img src="https://img.shields.io/badge/Release-v0.13.0%20(Pre--Release)-EA580C?style=flat" alt="Release v0.13.0">
    </a>
    <img src="https://img.shields.io/badge/License-MIT-34D399?style=flat" alt="MIT License">
  </p>
  <p>
    <a href="https://vulpi-apps.github.io/"><strong>Website</strong></a> ·
    <a href="https://github.com/vulpi-apps/vulpi/blob/main/STATUS.md"><strong>Docs &amp; Status</strong></a> ·
    <a href="https://github.com/vulpi-apps/vulpi"><strong>vulpi</strong></a> ·
    <a href="https://github.com/vulpi-apps/js"><strong>js</strong></a> ·
    <a href="https://github.com/vulpi-apps/action"><strong>action</strong></a> ·
    <a href="https://github.com/vulpi-apps/homebrew-tap"><strong>homebrew-tap</strong></a> ·
    <a href="https://github.com/vulpi-apps/aur-package"><strong>aur-package</strong></a> ·
    <a href="https://github.com/vulpi-apps/examples"><strong>examples</strong></a> ·
    <a href="https://github.com/vulpi-apps/benchmarks"><strong>benchmarks</strong></a> ·
    <a href="https://github.com/vulpi-apps/conformance"><strong>conformance</strong></a> ·
    <a href="https://github.com/vulpi-apps/vulpi/tree/main/docs/adr"><strong>Architecture</strong></a> ·
    <a href="../ENGINEERING_STANDARDS.md"><strong>Standards</strong></a> ·
    <a href="../CONTRIBUTING.md"><strong>Contributing</strong></a>
  </p>
</div>

---

## Core Capabilities

**Vulpi** (`vulpi-apps`) is a pre-release cross-platform desktop application framework written in [V](https://vlang.io) (`0.5.3+`). Instead of bundling a heavyweight Chromium runtime, Vulpi pairs a native V host, deny-by-default capability gating, and typed IPC with each operating system's built-in webview:

- **Native Desktop Capabilities:** Cross-platform system tray, native application & context menus, file/folder/message dialogs, clipboard, desktop notifications, global shortcuts, allowlisted shell & sidecar execution, SQLite database plugin, OS keychain secure storage, custom URL scheme deep links, user-controlled autostart, single-instance guard, persistent window state, and native file drag-and-drop.
- **12 Official Plugins + Plugin SDK:** Dependency-ordered `PluginHost`, capability-scoped `PluginContext`, and `PluginTestHarness` powering `fs`, `storage`, `http`, `log`, `osinfo`, `i18n`, `localhost`, `oauth`, `power`, `connectivity`, `printing`, and `process_info`.
- **Full `vulpi` CLI:** `doctor`, `info`, `capabilities`, `version`, `init`, `build`, `dev` (HMR + `--devtools`), `run`, `test`, `check`, `lint`, `bundle`, `package`, `inspect`, `plugin`, `permissions`, `update`, `migrate`, `benchmark`, `clean`, `codegen`, and shell `completion` (`bash`, `zsh`, `fish`, `pwsh`).
- **Cross-OS Bundler & Ed25519 Signed Updater:** Builds Linux (`.desktop`, `.deb`, AppImage, RPM, `.tar.gz`), macOS (`.app`, `.dmg`, `.pkg` with codesign/notarytool hooks), and Windows (flat bundle, NSIS, WiX MSI with `PerMonitorV2` DPI & `signtool` hooks) artifacts with `SHA256SUMS` and CycloneDX/SPDX SBOMs, paired with RFC 8032 Ed25519 update verification, SemVer 2.0.0 ordering, streaming SHA-256 downloads, atomic swaps, and crash-recovery rollback.
- **TypeScript & Frontend Tooling (`@vulpi-apps/*`):** Zero-postinstall npm CLI launcher (`@vulpi-apps/cli`), `@vulpi-apps/api`, `@vulpi-apps/sdk`, `@vulpi-apps/vite-plugin`, `@vulpi-apps/test`, `@vulpi-apps/plugin-sdk`, `@vulpi-apps/automation`, and official `@vulpi-apps/plugin-*` packages.

---

## Ecosystem Repositories

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <p>
        <a href="https://github.com/vulpi-apps/vulpi">
          <img src="../assets/vulpi-logo.png" width="96" height="96" alt="Vulpi logo">
        </a>
      </p>
      <h3><a href="https://github.com/vulpi-apps/vulpi">vulpi-apps/vulpi</a></h3>
      <p><strong>Core V Framework &amp; Native CLI</strong> (<code>v0.13.0</code>)</p>
      <p align="left">
        Root installable V module (<code>vulpi.*</code>) with <code>capabilities</code>, <code>ipc</code>, <code>platform</code>, <code>window</code>, <code>runtime</code>, native <code>webview</code> backends (WebKitGTK 4.1, WKWebView, WebView2), native desktop integrations, 12 non-reserved plugins + Plugin SDK, Ed25519 <code>updater</code>, cross-OS <code>bundler</code>, and the full <code>vulpi</code> CLI.
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/vulpi/blob/main/STATUS.md">Status</a> ·
        <a href="https://github.com/vulpi-apps/vulpi/tree/main/docs/adr">ADRs</a> ·
        <a href="https://github.com/vulpi-apps/vulpi/releases/tag/v0.13.0">Release v0.13.0</a>
      </p>
    </td>
    <td align="center" width="50%" valign="top">
      <p>
        <a href="https://github.com/vulpi-apps/js">
          <img src="../assets/vulpi-icon.png" width="96" height="96" alt="Vulpi JS SDK icon">
        </a>
      </p>
      <h3><a href="https://github.com/vulpi-apps/js">vulpi-apps/js</a></h3>
      <p><strong>TypeScript SDK, CLI Wrapper &amp; Tooling</strong> (<code>npm workspaces</code>)</p>
      <p align="left">
        Monorepo for <code>@vulpi-apps/api</code>, <code>@vulpi-apps/sdk</code>, zero-postinstall <code>@vulpi-apps/cli</code> (+ platform packages), <code>@vulpi-apps/vite-plugin</code>, <code>@vulpi-apps/test</code>, <code>@vulpi-apps/plugin-sdk</code>, <code>@vulpi-apps/automation</code>, and official <code>@vulpi-apps/plugin-*</code> clients. Verified across <code>npm</code>/<code>pnpm</code>/<code>yarn</code>/<code>bun</code>; not yet published to npm.
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/js/blob/main/README.md">README</a> ·
        <a href="https://github.com/vulpi-apps/js/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/action">vulpi-apps/action</a></h3>
      <p><strong>Official GitHub Action</strong> (<code>active</code>)</p>
      <p align="left">
        Composite GitHub Action to install and SHA-256-verify the <code>vulpi</code> CLI (with automatic source build fallback), run frontend builds, execute <code>vulpi check</code> / <code>build</code> / <code>bundle</code> across Linux, macOS, and Windows, generate <code>SHA256SUMS</code>, and emit Ed25519-signed updater manifests.
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/action/blob/main/README.md">README</a> ·
        <a href="https://github.com/vulpi-apps/action/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/homebrew-tap">vulpi-apps/homebrew-tap</a></h3>
      <p><strong>Official Homebrew Tap</strong> (<code>active</code>)</p>
      <p align="left">
        Official Homebrew formula tap (<code>brew tap vulpi-apps/tap &amp;&amp; brew install vulpi</code>) with automated release-dispatch formula updates and Linux/macOS CI bottle verification.
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/homebrew-tap/blob/main/README.md">README</a> ·
        <a href="https://github.com/vulpi-apps/homebrew-tap/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/aur-package">vulpi-apps/aur-package</a></h3>
      <p><strong>Arch Linux AUR Packages</strong> (<code>active</code>)</p>
      <p align="left">
        Official Arch Linux AUR <code>PKGBUILD</code> definitions and CI mirror for <code>vulpi</code> (source build) and <code>vulpi-bin</code> (prebuilt release tarball) with container-tested <code>makepkg</code> verification and release sync automation.
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/aur-package/blob/main/README.md">README</a> ·
        <a href="https://github.com/vulpi-apps/aur-package/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/examples">vulpi-apps/examples</a></h3>
      <p><strong>Reference Applications</strong> (<code>level 4 · headless</code>)</p>
      <p align="left">
        Runnable headless test suites covering lifecycle (<code>minimal</code>), multi-window runtime (<code>multi-window</code>), pure markdown preview (<code>markdown-editor</code>), deny-by-default router echo (<code>ipc-echo</code>), capability-gated <code>plugin-bridge</code>, and simulated-restart persistence in <code>notes</code> (<code>v0.13.0</code>).
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/examples/blob/main/README.md">README</a> ·
        <a href="https://github.com/vulpi-apps/examples/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/benchmarks">vulpi-apps/benchmarks</a></h3>
      <p><strong>Reproducible Benchmarks</strong> (<code>level 4 · headless</code>)</p>
      <p align="left">
        Python 3 stdlib startup/size/RSS harness (<code>bench.py</code>) and V in-process IPC dispatch benchmark (<code>ipc-bench/</code>). Publishes raw samples and host metadata with strict non-fabrication rules (no live webview RTT or external competitor figures claimed before local measurement).
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/benchmarks/blob/main/README.md">Methodology</a> ·
        <a href="https://github.com/vulpi-apps/benchmarks/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/conformance">vulpi-apps/conformance</a></h3>
      <p><strong>Cross-Repo Gates &amp; Competitive Matrix</strong> (<code>active</code>)</p>
      <p align="left">
        Machine-readable competitive feature matrix (<code>competitive-matrix.json</code> + JSON Schema), automated standards checker (<code>check_repo_standards.py</code>), single-source version alignment checks, and cross-repository architectural gates.
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/conformance/blob/main/README.md">README</a> ·
        <a href="https://github.com/vulpi-apps/conformance/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/website">vulpi-apps/website</a></h3>
      <p><strong>Website &amp; Bilingual Documentation Source</strong> (<code>live</code>)</p>
      <p align="left">
        Accessible EN/ES documentation and website source deployed to GitHub Pages, reflecting verified pre-release status, architecture, quickstart guides, and native webview targets without overstated maturity claims.
      </p>
      <p>
        <a href="https://vulpi-apps.github.io/website/">Live Mirror</a> ·
        <a href="https://github.com/vulpi-apps/website/actions/workflows/pages.yml">Pages CI</a>
      </p>
    </td>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/vulpi-apps.github.io">vulpi-apps/vulpi-apps.github.io</a></h3>
      <p><strong>GitHub Pages Apex Portal</strong> (<code>live</code>)</p>
      <p align="left">
        Token-free GitHub Pages deployment host serving <a href="https://vulpi-apps.github.io/"><code>vulpi-apps.github.io</code></a> directly from validated <code>vulpi-apps/website</code> builds.
      </p>
      <p>
        <a href="https://vulpi-apps.github.io/">Portal</a> ·
        <a href="https://github.com/vulpi-apps/vulpi-apps.github.io/actions/workflows/pages.yml">Pages CI</a>
      </p>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2" valign="top">
      <h3><a href="https://github.com/vulpi-apps/.github">vulpi-apps/.github</a></h3>
      <p><strong>Governance, Standards &amp; Brand</strong> (<code>active</code>)</p>
      <p align="left">
        Organization profile, Veasel-in-fox-costume vector brand suite, engineering standards (<code>ENGINEERING_STANDARDS.md</code>), contributing guidelines, DangerJS policy, and MegaLinter defaults.
      </p>
      <p>
        <a href="../ENGINEERING_STANDARDS.md">Standards</a> ·
        <a href="../GOVERNANCE.md">Governance</a> ·
        <a href="../CONTRIBUTING.md">Contributing</a>
      </p>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2" valign="top">
      <h3>Official Project Scaffolding Integrations</h3>
      <p align="left">
        <strong><a href="https://github.com/Create-Vlang-App/cva-templates">Create-Vlang-App (<code>cva-templates</code>)</a></strong> — Ships the official <code>templates/vulpi</code> desktop starter (wired to <code>vulpi.runtime</code>, native <code>vulpi.webview</code>, typed IPC, and headless <code>MockBackend</code> tests, with composable addons and multi-OS CI upgrade in progress).<br>
        <strong><a href="https://github.com/Create-Node-App/cna-templates">Create-Node-App (<code>cna-templates</code>)</a></strong> — Official Node/frontend <code>vulpi-desktop</code> starter template and composable extension powered by <code>@vulpi-apps/api</code>, <code>@vulpi-apps/cli</code>, and <code>@vulpi-apps/vite-plugin</code> (upstream integration in review).
      </p>
    </td>
  </tr>
</table>

### Ecosystem Dependency DAG

```text
vulpi-apps/.github (governance, standards, Danger, brand assets)
   └──► vulpi-apps/vulpi (core V framework + native vulpi CLI)
           ├──► vulpi-apps/js (@vulpi-apps/* TypeScript SDK, CLI wrapper & plugins)
           ├──► vulpi-apps/action (official GitHub Action)
           ├──► vulpi-apps/homebrew-tap (Homebrew formula distribution)
           ├──► vulpi-apps/aur-package (Arch Linux AUR packages)
           ├──► vulpi-apps/conformance (matrix, standards, cross-repo gates)
           ├──► vulpi-apps/examples (headless reference apps)
           ├──► vulpi-apps/benchmarks (reproducible startup/RSS/IPC harnesses)
           ├──► Create-Vlang-App/cva-templates (templates/vulpi)
           └──► Create-Node-App/cna-templates (vulpi-desktop template & extension)
vulpi-apps/website ──► vulpi-apps/vulpi-apps.github.io (https://vulpi-apps.github.io/)
```

---

## Honest Pre-Release Maturity Summary

Vulpi is **pre-release (`v0.13.0`)** and **not yet production-validated**. Verified status from [`vulpi/STATUS.md`](https://github.com/vulpi-apps/vulpi/blob/main/STATUS.md):

| Area | Maturity Level | Verified Evidence |
|---|---:|---|
| Core `capabilities`, `ipc`, `platform`, `window`, `runtime` | **4** (Unit tested) | `v test` per module via `bin/test` |
| Linux WebKitGTK 4.1 / macOS WKWebView / Windows WebView2 | **6** (Platform verified) | CI build + unit tests + live bridge dispatch probes (`os.info` allowed, `fs.read` denied) |
| Native Desktop Capabilities (tray, menus, dialogs, clipboard, notifications, shortcuts, sidecars, SQLite, secure storage, deep links, autostart, single instance, window state, drag-and-drop) | **3–4** (Implemented / Unit tested) | Cross-platform Linux/macOS/Windows backends compiled & unit-tested in CI; live GUI verification pending |
| 12 Non-Reserved Plugins + `PluginHost` SDK | **4** (Unit tested) | `fs`, `storage`, `http`, `log`, `osinfo`, `i18n`, `localhost`, `oauth`, `power`, `connectivity`, `printing`, `process_info` + `PluginTestHarness` |
| Full `vulpi` CLI, Cross-OS `bundler` & Ed25519 `updater` | **4–5** (Unit / `.deb` CI tested) | Full CLI (`build`, `dev`, `bundle`, `package`, `codegen`, `completion`, etc.); `.deb` `dpkg -i` -> Xvfb -> `dpkg -r` CI smoke; RFC 8032 vectors |
| `vulpi` Module Layout & Scaffolding (`Create-Vlang-App` / `Create-Node-App`) | **5** (Integration tested) | Root `v.mod` installable via `v install --git`; `cva-templates` passes; `cna-templates` integration in review |
| `vulpi-apps/js` (`@vulpi-apps/*` npm workspaces) | **4** (Unit tested) | `tsc` + `node --test` + tarball install verification across `npm`/`pnpm`/`yarn`/`bun` green; unpublished on npm |
| CI & Distribution (`action`, `homebrew-tap`, `aur-package`) | **4** (CI verified) | Composite GitHub Action, Homebrew formula CI, and Arch `makepkg` container CI green |
| `examples` & `benchmarks` | **4** (Unit tested, headless) | Headless mock/in-process runs only; live GUI examples & webview RTT not yet measured |
| Mobile (`Android` / `iOS`, ADR 0009) & Optional CEF (`ADR 0002`) | **2** (Designed / Scaffolded) | Transport contracts, C-codegen / `_d_cef.v` scaffolding only; no device builds or bundled Chromium |

---

## Governance, Standards & Contributing

- **Standards & Governance:** [Engineering Standards](../ENGINEERING_STANDARDS.md) · [Governance](../GOVERNANCE.md) · [Contributing](../CONTRIBUTING.md)
- **Community & Security:** [Security Policy](../SECURITY.md) · [Code of Conduct](../CODE_OF_CONDUCT.md) · [Support](../SUPPORT.md)

---

<div align="center">
  <p>
    <img
      src="../assets/vulpi-mascot.png"
      width="148"
      height="148"
      alt="Veasel wearing a fox costume — the Vulpi mascot"
    >
  </p>
  <p>
    <sub>
      <strong>Vulpi Mascot</strong> — V's official mascot <strong>Veasel</strong> in a fox hoodie costume.<br>
      Veasel vector paths adapted from <a href="https://github.com/vlang/v-mascot/blob/add-mascot/veasel.svg"><code>vlang/v-mascot/veasel.svg</code></a> (<a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a>); V emblem adapted from <a href="https://github.com/vlang/v-logo"><code>vlang/v-logo</code></a> (MIT). Vulpi code and brand templates are MIT-licensed.
    </sub>
  </p>
</div>
