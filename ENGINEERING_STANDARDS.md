# Vulpi Engineering Standards (`ENGINEERING_STANDARDS.md`)

**Status:** Active Organization Standard  
**Derived From:** [`vlang-science/.github/STANDARDS_CHECKLIST.md`](https://github.com/vlang-science/.github/blob/main/STANDARDS_CHECKLIST.md)  
**Applies To:** All repositories in [`vulpi-apps`](https://github.com/vulpi-apps) (`vulpi`, `js`, `examples`, `benchmarks`, `conformance`, `website`, `vulpi-apps.github.io`, `.github`, and future justified repositories).

---

## 1. Adopt / Adapt / Reject Matrix (`vlang-science` -> `vulpi-apps`)

| Practice | Decision | Rationale & Vulpi Application |
|---|---|---|
| Root `v.mod` + root module layout | **ADOPT** | `vulpi` uses root `v.mod` (`name: 'vulpi'`, `version`, `license: 'MIT'`, `repo_url`). External V consumers pin `https://github.com/vulpi-apps/vulpi@v<tag>`. |
| `v fmt -verify` + `audit_public_docs.py` (`missing_public_docs=0`) + `v check-md` | **ADOPT** | Enforces formatting, 100% public API documentation coverage, and compiling Markdown code blocks (` ```v ignore ` for illustrative snippets). |
| Sequential `bin/test` + `Makefile` + zero `systemd-run` in CI | **ADOPT** | Prevents local OOM and keeps Linux `-prod -cflags -fno-lto` parity; never embed `systemd-run` or workstation paths in CI workflows or `bin/test`. |
| `ci.yml` (`changes` + `CI Gate`) + `v-lint.yml` (`V Lint Gate`) + 40-char Action SHAs + pinned V SHA | **ADOPT** | Pin all GitHub Actions by exact 40-char commit SHA and pin `vlang/setup-v` to exact V `0.5.3` commit SHA `d339825c9603448b2cbff630078ffc2b746d5269`. |
| Cross-OS release smoke + `SHA256SUMS` + third-party `licenses/` bundle | **ADOPT** | Required for native `vulpi` CLI release tarballs and `@vulpi-apps/cli-*` platform packages. |
| Deterministic benchmark pre-timing checks + honest `STATUS.md` | **ADOPT** | No fabricated competitor metrics; separate per-OS measurements; preserve raw sample runs. |
| Astro 5 docs portal + `v doc` + link/browser WCAG 2.2 AA verification | **ADOPT** | Serves unified EN/ES docs and API reference on `https://vulpi-apps.github.io/`. |
| `check_repo_standards.py` compliance checker | **ADAPT** | Adapted in `vulpi-apps/conformance` for `vulpi-apps` repo types (`vulpi-core`, `npm-sdk`, `examples`, `benchmarks`, `conformance`, `website`, `portal`, `dot-github`). |
| `dangerfile.js` + `danger-core.mjs` + `knownTopLevelDirs` | **ADAPT** | Keep fork-safe `pull_request_target` + anti-sprawl directory checks; allowlist `vulpi`'s canonical modules explicitly. |
| `MAINTAINERS.md` / `OWNERSHIP_MATRIX.md` | **ADAPT** | Codifies `@medvednikov`'s ownership of 14 reserved native capabilities and draft PRs `#6` and `#8` with strict non-interference. |
| MegaLinter (`APPLY_FIXES: none`, `zizmor`, `secretlint`, `lychee`, `shellcheck`, `devskim`) | **ADAPT** | Enable JS/TS linters on `js` and `website`; keep `COPYPASTE` and noisy native C/C++ linters disabled where V/shims manage formatting. |
| Immediate Danger auto-close on unlinked PRs | **REJECT** | Replaced with non-blocking warnings and explicit exemptions for org owners/maintainers (`@medvednikov`, `@ulises-jeremias`) and protected PRs (`#6`, `#8`) so contributor/owner workflows are never disrupted. |
| `vsl`-specific GSL/OpenCL/CUDA scripts or unpinned V refs | **REJECT** | Vulpi targets native OS webviews (WebKitGTK 4.1, WKWebView, WebView2), not scientific BLAS/GPU toolchains; never leave V unpinned in CI. |
| `MockBackend`-only starter templates | **REJECT** | Unit tests run headlessly on `MockBackend`; generated starter apps must target real `vulpi.webview` + typed IPC alongside `MockBackend` tests. |

---

## 2. V Module Layout & Anti-Sprawl (`vulpi-apps/vulpi`)

### 2.1 Root `v.mod` & Canonical `knownTopLevelDirs`

- Root `v.mod` uses flat identifier-safe `name: 'vulpi'` (`[a-z0-9_]+`), SemVer `version` matching latest release tag, `license: 'MIT'`, `repo_url: 'https://github.com/vulpi-apps/vulpi'`, and `dependencies: []`.
- To prevent unapproved top-level directory sprawl while supporting core modules and M1 tooling additions, `.github/danger/danger-core.mjs` and `conformance/check_repo_standards.py` explicitly allowlist `vulpi`'s `knownTopLevelDirs`:

```text
.clusterfuzzlite, .github, assets, bin, bundler, capabilities, cmd, docs, examples,
fuzz, ipc, platform, plugins, runtime, schemas, skills, tools, updater, webview, window
```

- **Nested `*/v.mod` policy:** `webview/v.mod` is preserved where required for `@VMODROOT` C/ObjC/C++ shim linking; legacy redundant submodule `v.mod` files are audited/cleaned up in M1 rather than adding new nested `v.mod` sprawl.
- **Conditional compilation & platform files:** `_d_<flag>.v` MUST always pair with `_notd_<flag>.v` so default OS-webview builds compile cleanly. Platform files use standard V suffixes (`*_linux.c.v`, `*_darwin.c.v`, `*_windows.c.v`, `*_android.c.v`, `*_ios.c.v`).

### 2.2 Acyclic Dependency DAG

```text
vulpi-apps/.github (governance, standards, Danger, reusable workflows)
   └──► vulpi-apps/vulpi (core V framework + canonical native CLI)
           ├──► vulpi-apps/js (@vulpi-apps/* npm workspaces)
           ├──► vulpi-apps/conformance (matrix, standards, cross-repo gates)
           ├──► vulpi-apps/examples (runnable apps importing vulpi.* + @vulpi-apps/*)
           ├──► vulpi-apps/benchmarks (reproducible multi-framework benchmarks)
           └──► Create-Vlang-App / Create-Node-App (canonical project scaffolding)
vulpi-apps/website ──► vulpi-apps/vulpi-apps.github.io (GitHub Pages root site)
```

Downstream repositories must never become dependencies of `vulpi-apps/vulpi`. Inside `vulpi`, `webview` imports `platform`/`capabilities`/`ipc`, and `runtime` imports `window` and `webview`, never vice versa.

---

## 3. Code Quality, Formatting, Documentation & Testing

1. **Formatting:** `v -no-parallel fmt -verify` must pass on all tracked `.v` files. `.editorconfig` enforces UTF-8, LF, tabs for `*.{v,js,mjs,ts,css}`, 2 spaces for `*.{yml,yaml,json}`, and `max_line_length = 100` for `*.md`.
2. **Public Documentation (`missing_public_docs = 0`):** Every `pub fn`, `pub struct`, `pub interface`, `pub enum`, `pub type`, and `pub const` outside `examples/**`, `benchmarks/**`, `**/*_test.v`, and `**/*.c.v` must have an immediate `//` doc comment directly above it.
3. **Markdown Code Verification:** `v -no-parallel check-md -hide-warnings` must pass on tracked `*.md` files (illustrative non-runnable snippets must use ` ```v ignore `).
4. **V `0.5.3` (`d339825c96`) Stdlib & Verification Standards:**
   - **JSON Codecs (`x.json2`):** Use `json2.decode_standard` and `json2.encode_append` for strict IPC envelopes, plugin payloads, and manifest serialization instead of hand-rolled string concatenation.
   - **Static Analysis (`v vet -u`):** Run `v vet -u` alongside `v fmt -verify` and `v check-md` to catch unused variables, dead imports, and unreachable bindings.
   - **Secret Handling & Wiping:** Wrap API tokens, OAuth secrets, and sensitive credentials in `vlib/x/secret` so accidental logging redacts values, and wipe raw secret byte buffers with `crypto.subtle.secure_zero`.
   - **Bounded Decompression:** Apply `compress.szip.untrusted_limits()` and bounded gzip/zlib limits whenever extracting untrusted archives or HTTP streams to prevent decompression bombs.
   - **Formal & Property Verification:** Verify critical finite state machines (such as capability states and multi-window lifecycles) with `vlib/x/verify`, and run randomized property tests on parsers and security boundaries with `vlib/quick`.
5. **Testing & Runners:**
   - Tests live in focused `*_test.v` files (`fn test_*` per failure mode). Never chain `or { return }` blocks that silently skip assertions.
   - `bin/test` supports `--prod`, `--stats`, `--skip-examples`, `--examples-only`, `--help`, executes module tests sequentially (`VJOBS=1`, `-no-parallel`) with `-cc gcc` on Linux/Windows (`-prod -cflags -fno-lto` on Linux) and `-cc clang` on macOS, and cleans temporary test binaries.
   - `Makefile` wraps `bin/test`, `audit_public_docs.py`, `v fmt -verify`, and `v check-md`.

---

## 4. Local Workstation vs GitHub CI Execution Rules

- **Local Linux workstation (`colibri`):**
  1. Check `pgrep -a -x v` first and wait if another V process is running.
  2. Run from `/home/ulisesjcf/.vmodules` (where `vulpi` symlink resolves).
  3. Serialize with `flock /tmp/vlang_science_v.lock` and cap resources with:
     `systemd-run --user --scope --quiet -p MemoryMax=2G -p MemorySwapMax=0 -p CPUQuota=150% /usr/bin/env VJOBS=1 <cmd>`
- **GitHub-hosted CI:** Never invoke `systemd-run` or workstation-specific paths inside `.github/workflows/`, `bin/test`, or `Makefile`. Use `VJOBS=1` / `-no-parallel` directly.

---

## 5. CI/CD Pinning, Security & Branch Governance

1. **Action & Toolchain Pinning:**
   - Pin all GitHub Actions to **exact 40-char commit SHAs** (e.g., `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7`).
   - Pin `vlang/setup-v` to `39e85ebb450a46c4411a8c23f3fd241e354bdc62` with `version: d339825c9603448b2cbff630078ffc2b746d5269` (V 0.5.3).
2. **Workflow Permissions & Concurrency:**
   - Workflow-level `permissions: contents: read`; `persist-credentials: false` on `actions/checkout`.
   - `concurrency` cancels superseded PR runs (`cancel-in-progress: ${{ github.event_name == 'pull_request' }}`) without cancelling `main` builds.
3. **Standard Gates:**
   - `ci.yml` exposes a final `CI Gate` (`if: always()`) aggregator job after a `changes` path-filter job.
   - `v-lint.yml` exposes a final `V Lint Gate` (`if: always()`) running `audit_public_docs.py`, `bash -n bin/test`, `v fmt -verify`, and `v check-md`.
   - `mega-linter.yml` runs with `APPLY_FIXES: none` (`actionlint`, `zizmor`, `secretlint`, `devskim`, `trivy`, `lychee`, `cspell`, `shellcheck`, `markdownlint`).
   - `danger.yml` uses fork-safe `pull_request_target` checking out only the trusted base branch, zero `child_process` / PR-head `readFileSync`, and never auto-closes owner/maintainer PRs or protected capability PRs.
4. **Branch Protection Sequencing:** Never push directly to `main`. Require PRs and only add `CI Gate` / `V Lint Gate` to branch protection after those workflows are present on `main`.
