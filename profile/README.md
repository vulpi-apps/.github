# Vulpi

Web technologies. Native power. Built with V.

Cross-platform application ecosystem in [V](https://vlang.io) using native OS webviews (**Linux WebKitGTK 4.1**, **macOS WKWebView**, and **Windows WebView2**), typed IPC, and deny-by-default capabilities. Pre-release — see [STATUS](https://github.com/vulpi-apps/vulpi/blob/main/STATUS.md) for verified maturity levels and [https://vulpi-apps.github.io/](https://vulpi-apps.github.io/) for documentation.

| Repository | Purpose |
|---|---|
| [vulpi](https://github.com/vulpi-apps/vulpi) | Core V framework, native `vulpi` CLI, WebKitGTK / WKWebView / WebView2 backends, bundler, signed updater |
| [js](https://github.com/vulpi-apps/js) | `@vulpi-apps/*` npm workspace (`@vulpi-apps/api`, `@vulpi-apps/sdk`, `@vulpi-apps/cli`, plugins, Vite & test tooling) |
| [examples](https://github.com/vulpi-apps/examples) | Runnable reference applications |
| [benchmarks](https://github.com/vulpi-apps/benchmarks) | Reproducible startup, memory, binary size, and IPC benchmarks |
| [conformance](https://github.com/vulpi-apps/conformance) | Cross-repository standards, competitive feature matrix, and ownership boundary gates |
| [website](https://github.com/vulpi-apps/website) | Documentation and project website source |
| [vulpi-apps.github.io](https://github.com/vulpi-apps/vulpi-apps.github.io) | GitHub Pages root portal ([https://vulpi-apps.github.io/](https://vulpi-apps.github.io/)) |
| [.github](https://github.com/vulpi-apps/.github) | Organization governance, engineering standards, ownership matrix, and Danger/CI defaults |

## Governance & Scaffolding

- **Standards & Ownership:** See [`ENGINEERING_STANDARDS.md`](https://github.com/vulpi-apps/.github/blob/main/ENGINEERING_STANDARDS.md), [`OWNERSHIP_MATRIX.md`](https://github.com/vulpi-apps/.github/blob/main/OWNERSHIP_MATRIX.md), and [`TAKEOVER_AUDIT.md`](https://github.com/vulpi-apps/.github/blob/main/TAKEOVER_AUDIT.md).
- **Scaffolding:** Official project starters live in [Create-Vlang-App](https://github.com/Create-Vlang-App/cva-templates) and [Create-Node-App](https://github.com/Create-Node-App/cna-templates) targeting the canonical `vulpi` CLI and runtime.
