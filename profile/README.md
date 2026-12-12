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
    <a href="https://github.com/vulpi-apps/examples/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/examples/actions/workflows/ci.yml/badge.svg?branch=main" alt="examples CI">
    </a>
    <a href="https://github.com/vulpi-apps/benchmarks/actions/workflows/ci.yml">
      <img src="https://github.com/vulpi-apps/benchmarks/actions/workflows/ci.yml/badge.svg?branch=main" alt="benchmarks CI">
    </a>
    <br>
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
    <a href="https://github.com/vulpi-apps/examples"><strong>examples</strong></a> ·
    <a href="https://github.com/vulpi-apps/benchmarks"><strong>benchmarks</strong></a> ·
    <a href="https://github.com/vulpi-apps/conformance"><strong>conformance</strong></a> ·
    <a href="https://github.com/vulpi-apps/vulpi/tree/main/docs/adr"><strong>Architecture</strong></a> ·
    <a href="../ENGINEERING_STANDARDS.md"><strong>Standards</strong></a> ·
    <a href="../OWNERSHIP_MATRIX.md"><strong>Ownership</strong></a>
  </p>
</div>

---

## Ecosystem Repositories

**Vulpi** (`vulpi-apps`) is a pre-release cross-platform application framework written in [V](https://vlang.io) (`0.5.3+`). Instead of bundling a heavyweight Chromium runtime, Vulpi pairs a native V host, deny-by-default capability gating, and typed IPC with each operating system's built-in webview.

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
        Root installable V module (<code>vulpi.*</code>) with <code>capabilities</code>, <code>ipc</code>, <code>platform</code>, <code>window</code>, <code>runtime</code>, native <code>webview</code> backends (WebKitGTK 4.1, WKWebView, WebView2), core non-reserved <code>plugins</code>, Ed25519 <code>updater</code> verification, cross-OS <code>bundler</code> (incl. Linux <code>.deb</code>), and the <code>vulpi</code> CLI.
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
      <p><strong>TypeScript SDK &amp; Bridge Tooling</strong> (<code>pre-release</code>)</p>
      <p align="left">
        Zero-dependency ESM TypeScript SDK (<code>@vulpi-apps/sdk</code>) providing typed <code>invoke</code>, <code>listen</code>, <code>emit</code>, streaming <code>Channel</code> / <code>createChannel</code>, fail-closed <code>VulpiError</code> handling, tree-shakeable plugin clients (<code>fs</code>, <code>log</code>, <code>os</code>, <code>storage</code>, <code>i18n</code>, <code>http</code>), and <code>createMockBridge()</code>. Not yet published to npm.
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/js/blob/main/README.md">README</a> ·
        <a href="https://github.com/vulpi-apps/js/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
  </tr>
  <tr>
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
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/conformance">vulpi-apps/conformance</a></h3>
      <p><strong>Cross-Repo Gates &amp; Competitive Matrix</strong> (<code>active</code>)</p>
      <p align="left">
        Machine-readable competitive feature matrix (<code>competitive-matrix.json</code> + JSON Schema), automated standards checker (<code>check_repo_standards.py</code>), single-source version alignment checks, and automated verification of <code>@medvednikov</code>'s 14 reserved native capabilities.
      </p>
      <p>
        <a href="https://github.com/vulpi-apps/conformance/blob/main/README.md">README</a> ·
        <a href="https://github.com/vulpi-apps/conformance/actions/workflows/ci.yml">CI</a>
      </p>
    </td>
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
  </tr>
  <tr>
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
    <td align="center" width="50%" valign="top">
      <h3><a href="https://github.com/vulpi-apps/.github">vulpi-apps/.github</a></h3>
      <p><strong>Governance, Standards &amp; Brand</strong> (<code>active</code>)</p>
      <p align="left">
        Organization profile, Veasel-in-fox-costume vector brand suite, engineering standards (<code>ENGINEERING_STANDARDS.md</code>), ownership boundaries (<code>OWNERSHIP_MATRIX.md</code>), DangerJS policy, and MegaLinter defaults.
      </p>
      <p>
        <a href="../ENGINEERING_STANDARDS.md">Standards</a> ·
        <a href="../OWNERSHIP_MATRIX.md">Ownership</a> ·
        <a href="../TAKEOVER_AUDIT.md">Audit</a>
      </p>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2" valign="top">
      <h3>Official Project Scaffolding Integrations</h3>
      <p align="left">
        <strong><a href="https://github.com/Create-Vlang-App/cva-templates">Create-Vlang-App (<code>cva-templates</code>)</a></strong> — Ships the official <code>templates/vulpi</code> starter (Level 5, wired to real <code>vulpi.runtime</code> + headless <code>MockBackend</code> tests).<br>
        <strong><a href="https://github.com/Create-Node-App/cna-templates">Create-Node-App (<code>cna-templates</code>)</a></strong> — Planned frontend/Node scaffolding target alongside the forthcoming <code>@vulpi-apps/cli</code> &amp; <code>@vulpi-apps/api</code> workspace release (not yet landed in <code>cna-templates</code>).
      </p>
    </td>
  </tr>
</table>

### Ecosystem Dependency DAG

```text
vulpi-apps/.github (governance, standards, Danger, brand assets)
   └──► vulpi-apps/vulpi (core V framework + native vulpi CLI)
           ├──► vulpi-apps/js (@vulpi-apps/* TypeScript SDK)
           ├──► vulpi-apps/conformance (matrix, standards, cross-repo gates)
           ├──► vulpi-apps/examples (headless reference apps)
           ├──► vulpi-apps/benchmarks (reproducible startup/RSS/IPC harnesses)
           └──► Create-Vlang-App/cva-templates (templates/vulpi)
vulpi-apps/website ──► vulpi-apps/vulpi-apps.github.io (https://vulpi-apps.github.io/)
```

---

## Honest Pre-Release Maturity Summary

Vulpi is **pre-release (`v0.13.0`)** and **not yet production-validated**. Verified status from [`vulpi/STATUS.md`](https://github.com/vulpi-apps/vulpi/blob/main/STATUS.md):

| Area | Maturity Level | Verified Evidence |
|---|---:|---|
| Core `capabilities`, `ipc`, `platform`, `window`, `runtime` | **4** (Unit tested) | `v test` per module via `bin/test` |
| Linux WebKitGTK 4.1 / macOS WKWebView / Windows WebView2 | **6** (Platform verified) | CI build + unit tests + live bridge dispatch probes (`os.info` allowed, `fs.read` denied) |
| `vulpi` Module layout & `Create-Vlang-App` template | **5** (Integration tested) | Root `v.mod` installable via `v install --git`; `cva-templates` scaffold matrix passes |
| `plugins` / `bundler` (incl. `.deb`) / Ed25519 `updater` / `vulpi` CLI | **4** (Unit tested) | Unit-tested paths & RFC 8032 vectors; `.deb` install/uninstall & external signing custody unverified |
| `vulpi-apps/js` (`@vulpi-apps/sdk`) | **4** (Unit tested) | `tsc` + `node --test` green; unpublished on npm |
| `examples` & `benchmarks` | **4** (Unit tested, headless) | Headless mock/in-process runs only; live GUI examples & webview RTT not yet measured |
| Mobile (`Android` / `iOS`, ADR 0009) | **2** (Designed) | Design ADR only; no mobile backend code or device builds |

---

## Ownership & Reserved Native Capabilities (`@medvednikov`)

Per [`OWNERSHIP_MATRIX.md`](../OWNERSHIP_MATRIX.md), [`@medvednikov`](https://github.com/medvednikov) (Alexander Medvednikov) holds exclusive ownership over extending the native API for **14 reserved native capabilities** and two active draft PRs in `vulpi-apps/vulpi`:

- **Draft PR `vulpi-apps/vulpi#6`** (`feat/linux-system-tray`) — cross-platform system tray
- **Draft PR `vulpi-apps/vulpi#8`** (`feat/native-menus-desktop`) — native application bar & context menus

**All 14 `@medvednikov`-reserved native capabilities:** `native-system-tray` (`vulpi#6`), `native-menus` (`vulpi#8`), `native-dialogs`, `native-clipboard`, `native-notifications`, `native-global-shortcuts`, `native-shell-sidecars`, `native-sql-sqlite`, `native-secure-storage`, `native-deep-links`, `native-autostart`, `native-single-instance`, `native-window-state`, and `native-drag-and-drop`.

Core maintainers (`@ulises-jeremias` & contributors) maintain the shared seams (`platform.Capability`, `capabilities.PermissionSet`, `ipc.Router`, `webview` sub-interfaces, `bundler`, `updater`, CLI, JS SDK, non-reserved plugins, conformance, examples, benchmarks, website, and `.github`) with **strict non-interference** around `#6`, `#8`, and all 14 reserved capabilities.

---

## Governance, Standards & Contributing

- **Standards & Policy:** [Engineering Standards](../ENGINEERING_STANDARDS.md) · [Ownership Matrix](../OWNERSHIP_MATRIX.md) · [Takeover Audit](../TAKEOVER_AUDIT.md)
- **Community & Security:** [Governance](../GOVERNANCE.md) · [Contributing](../CONTRIBUTING.md) · [Security Policy](../SECURITY.md) · [Code of Conduct](../CODE_OF_CONDUCT.md) · [Support](../SUPPORT.md)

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
