# Vulpi Ecosystem Takeover Audit

**Audit Date:** 2026-12-12
**Scope:** `vulpi-apps` GitHub organization (7 repositories), local clones, `~/.vmodules/vulpi`, `Create-Vlang-App` / `Create-Node-App` integration touchpoints, npm registry state, GitHub Pages, and Muse Code prior session `01a267f3-f0fc-7fb2-9ca2-7ceed7e29974`.

---

## 1. Executive Summary

The `vulpi-apps` ecosystem has a working, CI-green V core (`vulpi` `v0.13.0`), a TypeScript SDK (`js`, 42 passing tests on `feat/sdk-hardening`), a reproducible benchmark harness (`benchmarks`), 6 headless examples (`examples`), a static bilingual website (`website`), an ecosystem conformance checker (`conformance`), and organization governance files (`.github`). Takeover verification surfaced five critical findings:

1. **Two `@medvednikov` Draft PRs Must Remain Untouched:**
   - `vulpi-apps/vulpi#6` (`feat/linux-system-tray`, draft, commit `1becdbe`, CI green) — cross-platform system tray (`webview.TrayConfig`, `webview.run_with_tray`, X11/Wayland SNI/Cocoa/Win32).
   - `vulpi-apps/vulpi#8` (`feat/native-menus-desktop`, draft, commit `8e074f5`, created `2026-12-12T06:08:04Z`, macOS/Windows jobs green, Linux `test` job failing) — native application and context menus (`MenuItem`, `set_menu`, `show_context_menu`, `menu:action`).
   - Both belong to `@medvednikov`'s 14 reserved native capabilities and must never be edited, rebased, merged without approval, or auto-closed.
2. **Unfinished Workflow R Branches (No PRs Opened):**
   - `benchmarks` (`feat/ipc-bench`, `85f1e8f`): 1 commit ahead, 0 behind `origin/main`; merges cleanly; `ipc-bench` compiles and passes locally.
   - `js` (`feat/sdk-hardening`, `1a33139`): 1 commit ahead, 1 behind `origin/main` (`PR #1` `feat/sdk-channel` merged on `main`); merges cleanly; `npm run typecheck` and 42/42 `node --test` tests pass.
   - `examples` (`feat/notes-example`, `d5c662f`): 1 commit ahead, 3 behind `origin/main` (`PR #1` `feat/root-module-layout` merged on `main`); has content merge conflicts in `.github/workflows/ci.yml` and `README.md`, and reverts `plugin-bridge/setup.sh` from root-module layout `${repo}` back to pre-v0.8.0 `${repo}/vulpi`. Requires rebase preserving contributor history and fixing `plugin-bridge/setup.sh`.
3. **GitHub Pages Root 404:**
   - `https://vulpi-apps.github.io/` returns **HTTP 404** because `vulpi-apps/vulpi-apps.github.io` does not exist yet.
   - `https://vulpi-apps.github.io/website/` returns **HTTP 200** (deployed from `vulpi-apps/website`).
4. **Distribution, npm, and Scaffolding Gaps:**
   - `npm whoami` succeeds locally (`ulises-jeremias`), while `@vulpi-apps/*` packages are not yet published on npm (`@vulpi-apps/sdk` and `@vulpi-apps/cli` return 404; `npm org ls vulpi-apps` returns `E404 Scope not found`).
   - `vulpi` releases `v0.1.0`–`v0.13.0` ship Linux `x86_64` CLI tarballs only (`vulpi-cli-v0.13.0-linux-x86_64.tar.gz`) with no macOS/Windows release binaries, SBOMs, or OIDC provenance.
   - `Create-Vlang-App/cva-templates/templates/vulpi` is pinned to `vulpi@v0.8.0` (`MockBackend`-only headless test); `Create-Node-App` has no Vulpi target yet.
5. **Governance & Documentation Drift:**
   - Zero branch protection rulesets on `main` across all 7 repos at takeover time (`HTTP 404`).
   - `vulpi/AGENTS.md` claimed "Not released" and "No `v.mod` at the repository root" (invalidated since `v0.8.0` PR #1).
   - `vulpi/BLOCKERS.md` still listed `Internal: GUI live-display test pending, JS SDK not started` despite L6 live-display bridge probes on Linux/macOS/Windows and L4 `vulpi-apps/js`.
   - `vulpi/docs/COMPETITOR_MATRIX.csv` had 6 rows marking `signed-updater`, `bundler`, and `js-sdk` as `not-started`.
   - `website/index.html` contained internal contradictions (`Create Vlang App template` Level 5 vs Level 1) and `.github/profile/README.md` omitted `examples`, `conformance`, and `.github`.

---

## 2. GitHub Organization & Governance Baseline

| Property | Observed Baseline Value | Verification Source |
|---|---|---|
| Organization | `vulpi-apps` (`https://github.com/vulpi-apps`) | `gh api orgs/vulpi-apps` |
| Public repositories (baseline) | 7 (`vulpi`, `examples`, `js`, `benchmarks`, `website`, `conformance`, `.github`) | `gh repo list vulpi-apps` |
| Org members | `medvednikov`, `ulises-jeremias` | `gh api orgs/vulpi-apps/members` |
| Branch protection on `main` | None (`HTTP 404`) across all 7 repos | `gh api repos/vulpi-apps/<repo>/branches/main/protection` |
| Open issues | 0 across all 7 repos | `gh issue list --state all` |
| `vulpi-apps.github.io` | Missing at baseline (`HTTP 404` at apex `https://vulpi-apps.github.io/`) | `gh repo view`, `curl -sI` |
| `website` Pages | Live (`HTTP 200`) at `https://vulpi-apps.github.io/website/` | `gh api repos/vulpi-apps/website/pages` |
| npm auth & scope | `npm whoami` -> `ulises-jeremias`; `@vulpi-apps/*` -> 404 | `npm whoami`, `npm view` |

---

## 3. Repository-by-Repository Audit & Baseline Verification

All local clones under `/home/ulisesjcf/.ai-workspace/repos/github.com/vulpi-apps/` started with clean working trees. `~/.vmodules/vulpi` is symlinked to `vulpi-apps/vulpi`.

### 3.1 `vulpi-apps/vulpi` (Core Framework & Native CLI)

- **Baseline `main`:** `ee8783e` (`v0.13.0`), synced with `origin/main`.
- **Module layout:** Root `v.mod` (`name: 'vulpi'`, `version: '0.13.0'`, `dependencies: []`); root modules (`capabilities`, `ipc`, `platform`, `window`, `runtime`, `webview`, `plugins/{adapters,fs,http,i18n,log,osinfo,storage}`, `updater`, `bundler`), CLI at `cmd/vulpi/`, ADRs `0001`–`0009` at `docs/adr/`, examples at `examples/{minimal,notes,bridge-probe}`. Note: 14 submodules still retain legacy nested `v.mod` files (only `webview/v.mod` is needed for `@VMODROOT` C shim flags; the rest are slated for M1 verification/cleanup).
- **CI workflows (5):** `ci.yml` (`test` on `ubuntu-24.04` with GTK3 + WebKitGTK 4.1 via `./bin/test`, `darwin-webview` on `macos-15`, `windows-webview` on `windows-2022` with NuGet `Microsoft.Web.WebView2 1.0.4370.26` SHA-256 verified + `g++` shim precompile, and cross-OS `compile` matrix) + 4 manual smoke/spike workflows (`darwin-smoke.yml`, `windows-smoke.yml`, `darwin-spike.yml`, `windows-spike.yml`). Uses floating `vlang/setup-v@v1.7` (`version: 'master'`), lacking V commit SHA pinning, 40-char Action SHA pinning, `v-lint.yml`, `mega-linter.yml`, `danger.yml`, and `release.yml`.
- **Local baseline check (serialized with `flock` + 2 GiB `systemd-run`, `VJOBS=1`):**
  - `v fmt -verify` across modules, `cmd/`, and `examples/`: **PASS**.
  - `v test` across all 9 modules + `cmd/vulpi/` + `examples/notes/`: **PASS** (18/18 test files).
  - `v -o ... cmd/vulpi/` and `examples/minimal/`: **PASS**.
  - `vulpi doctor --json`: **PASS** (`V 0.5.3 3937500`, `gtk+-3.0 3.24.52`, `webkit2gtk-4.1 2.54.4`, `display: :1`).

### 3.2 `vulpi-apps/js` (TypeScript SDK)

- **Baseline state:** Local checked out `feat/sdk-hardening` (`1a33139`), 1 commit ahead and 1 behind `origin/main` (`14250be`, PR #1 `feat/sdk-channel`). Local `main` (`a78128f`) behind by 2 commits.
- **Contents:** `@vulpi-apps/sdk` (`0.0.0`, ESM, zero runtime dependencies, `typescript ^5.9.3` devDependency), exposing root `.` and `./fs`, `./log`, `./os`, `./storage`, `./i18n`, `./http` (`Channel`/`createChannel` on `origin/main`).
- **Local & CI baseline:** `npm run typecheck` (`tsc -p tsconfig.json --noEmit`) **PASS**; `node --test test/sdk.test.mjs test/plugins.test.mjs` **PASS** (42/42 tests). CI `ci.yml` (`ubuntu-24.04`, Node 22) green.
- **Gaps:** `README.md` still stated core does not inject `window.__vulpi__`; lacks npm workspaces for `@vulpi-apps/cli` + platform binary packages, `@vulpi-apps/api`, `vite-plugin`, `test`, `plugin-sdk`, `automation`, non-reserved `plugin-*` packages, SBOMs, and OIDC publish workflow.

### 3.3 `vulpi-apps/benchmarks` (Performance Benchmarks)

- **Baseline state:** Local checked out `feat/ipc-bench` (`85f1e8f`), 1 commit ahead of `origin/main` (`79cfb77`).
- **Contents:** `bench.py` (Python 3 stdlib startup/size/RSS harness), `results/vulpi-minimal*.json`, plus on `feat/ipc-bench`: `ipc-bench/main.v`, `run-ipc-bench.sh`, `results/vulpi-ipc.json`.
- **Local & CI baseline:** `python3 -m py_compile bench.py` **PASS**; `python3 bench.py /bin/true --runs 3 --label audit-smoke` **PASS**; `v -o ... ipc-bench/` **PASS**. CI green on `main`.
- **Gaps:** `bench.py` captures main-process `ru_maxrss` only rather than full process-tree PSS (`/proc/<pid>/smaps_rollup`), `ipc-bench` measures in-process dispatch only (~138.8 ns/op) rather than live webview bridge RTT, and competitor baselines (Tauri, Electron, Wails, Neutralinojs, Electrobun) are not yet benchmarked.

### 3.4 `vulpi-apps/examples` (Reference Applications)

- **Baseline state:** Local checked out `feat/notes-example` (`d5c662f`), 1 commit ahead and **3 behind** `origin/main` (`f7f641b`).
- **Contents:** `minimal/`, `multi-window/`, `markdown-editor/`, `ipc-echo/`, `plugin-bridge/`, and on `feat/notes-example`: `notes/`.
- **Local & CI baseline:** `v fmt -verify` and `v test` pass on all 6 examples (6/6 test files).
- **Branch defects on `feat/notes-example`:** Branched prior to PR #1 (`feat/root-module-layout`); `git merge-tree origin/main feat/notes-example` shows conflicts in `.github/workflows/ci.yml` and `README.md`, and `plugin-bridge/setup.sh` regresses `${repo}` back to `${repo}/vulpi`. Additionally, `minimal`, `multi-window`, `markdown-editor`, and `ipc-echo` still use local mock code instead of importing `vulpi.*`.

### 3.5 `vulpi-apps/website` (Website & Documentation)

- **Baseline state:** `main` (`c06bb9e`), synced with `origin/main`.
- **Contents:** Static HTML/CSS (`index.html`, `es/index.html`, `styles.css`, `.nojekyll`) deployed via `.github/workflows/pages.yml` to `https://vulpi-apps.github.io/website/`.
- **Gaps:** Internal contradictions in `index.html`, `es/index.html` out of sync on `v0.13.0` link, missing `conformance` repo entry, and missing `vulpi-apps.github.io` apex Pages site.

### 3.6 `vulpi-apps/conformance` (Ecosystem Conformance)

- **Baseline state:** `main` (`f3d71ad`), synced with `origin/main`.
- **Contents:** `check.py` (74 lines, stdlib GitHub API check), `.github/workflows/ci.yml` (push + Monday cron), `README.md`, `LICENSE`.
- **Local & CI baseline:** `python3 check.py` **PASS** (`"failures": []`), CI green.
- **Gaps:** Checked only file presence and brittle `'version: X.Y.Z\n'` regex in `cmd/vulpi/cli.v` + `website/index.html`; lacked `competitive-matrix.{schema.json,json}`, `vlang-science` standards validation, and `@medvednikov` boundary enforcement.

### 3.7 `vulpi-apps/.github` (Org Profile & Templates)

- **Baseline state:** `main` (`e0c6365`), synced with `origin/main`.
- **Contents:** `profile/README.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `SECURITY.md`, `SUPPORT.md`, `PULL_REQUEST_TEMPLATE.md`, `ISSUE_TEMPLATE/{bug_report,feature_request}.md`.
- **Gaps:** `profile/README.md` omitted `examples`, `conformance`, `.github`, and macOS/Windows backends; lacked `TAKEOVER_AUDIT.md`, `ENGINEERING_STANDARDS.md`, `OWNERSHIP_MATRIX.md`, Danger policy, and MegaLinter CI.

---

## 4. Complete Branch, PR, Release, and Worktree Matrix

- **Worktrees:** Zero detached/auxiliary git worktrees across all 7 repos.

| Repo | Branch | Commit | Status vs `origin/main` | Classification / Action |
|---|---|---|---|---|
| `vulpi` | `main` | `ee8783e` | Synced (`v0.13.0`) | Protected baseline |
| `vulpi` | `feat/root-module-layout` | `a939c6f` | Merged (PR #1) | Safe to prune |
| `vulpi` | `feat/cli-bundle` | `b9c666` / `b9c6b66` | Merged (PR #2) | Safe to prune |
| `vulpi` | `feat/bundler-packaging` | `eeb60a2` | Merged (PR #3) | Safe to prune |
| `vulpi` | `feat/signed-updater` | `195a19e` | Merged (PR #4) | Safe to prune |
| `vulpi` | `feat/deb-security` | `f79a97b` | Merged (PR #5) | Safe to prune |
| `vulpi` | `feat/package-cli` | `e1db7d1` | Merged (PR #7) | Safe to prune |
| `vulpi` | `feat/linux-system-tray` | `1becdbe` | Open Draft PR #6 (`@medvednikov`) | **DO NOT TOUCH** |
| `vulpi` | `feat/native-menus-desktop` | `8e074f5` | Open Draft PR #8 (`@medvednikov`) | **DO NOT TOUCH** |
| `js` | `main` | `a78128f` (local) / `14250be` (origin) | Local behind 2 | Sync local `main` |
| `js` | `feat/sdk-channel` | `5e633b4` | Merged (PR #1) | Safe to prune |
| `js` | `feat/sdk-hardening` | `1a33139` | 1 ahead, 1 behind (clean) | Open PR, CI, merge |
| `benchmarks` | `main` | `79cfb77` | Synced | Active |
| `benchmarks` | `feat/ipc-bench` | `85f1e8f` | 1 ahead, 0 behind (clean) | Open PR, CI, merge |
| `examples` | `main` | `888b167` (local) / `f7f641b` (origin) | Local behind 3 | Sync local `main` |
| `examples` | `feat/root-module-layout` | `79d5ea6` | Merged (PR #1) | Safe to prune |
| `examples` | `feat/notes-example` | `d5c662f` | 1 ahead, 3 behind (conflicts) | Rebase preserving history, fix `setup.sh`, PR, merge |
| `website` | `main` | `c06bb9e` | Synced | Active |
| `conformance` | `main` | `f3d71ad` | Synced | Active |
| `.github` | `main` | `e0c6365` | Synced | Active |

### Releases (`vulpi-apps/vulpi`)
- Tags `v0.1.0` through `v0.13.0` (13 releases). Each inspected release ships a single Linux `x86_64` tarball (`vulpi-cli-v0.13.0-linux-x86_64.tar.gz`, 620,261 bytes). macOS/Windows tarballs, `.deb`/`.AppImage`/`.dmg`/`.msi` assets, SBOMs, and OIDC provenance are not yet published.

---

## 5. Muse Code Session `01a267f3` Audit

Inspection of `/home/ulisesjcf/.local/share/muse/sessions/2026/12/11/01a267f3-f0fc-7fb2-9ca2-7ceed7e29974/` (18 workflow scripts, 93 subagent sessions):
- **Workflows 01–17 (`01a267f4`–`01a268ba`):** Built core `vulpi` `v0.1.0`–`v0.13.0`, Darwin WKWebView and Windows WebView2 backends, `@vulpi-apps/sdk` (`js`), `benchmarks`, `examples`, `website`, `conformance`, `.github`, and `Create-Vlang-App/cva-templates` PRs `#132`/`#134`/`#135`. All verified real.
- **Workflow 18 / Workflow R (`01a268cd`):**
  - Stage 1 (`2cc69401`): Pushed `benchmarks` `feat/ipc-bench` (`85f1e8f`) — verified passing.
  - Stage 2 (`2cc69101`): Pushed `js` `feat/sdk-hardening` (`1a33139`) — verified 42/42 passing.
  - Stage 3 (`2cc69201`): Pushed `examples` `feat/notes-example` (`d5c662f`) — branched from pre-PR-#1 `main`, leaving merge conflicts and a `plugin-bridge/setup.sh` path regression.
  - Stage 4 (`2cc68f01`): Interrupted mid-execution while inspecting `git merge-tree` in `examples`; synthesis never completed and no PRs were opened.

---

## 6. External Blockers vs Internal Engineering Backlog

### External / Human-Authorization Blockers
1. **Branding / Domain / Trademark (ADR 0005):** `vulpi.dev` is held by a third party; Nice 9/42 trademark clearance requires legal counsel. Use configurable branding and free GitHub Pages hosting (`https://vulpi-apps.github.io/`).
2. **npm Organization & OIDC Trusted Publisher Setup:** `npm whoami` (`ulises-jeremias`) is authenticated locally, while `npm org ls vulpi-apps` returns `E404 Scope not found`. Creating/configuring the `@vulpi-apps` npm org and Trusted Publisher bindings may require npmjs.com web/2FA actions if unavailable via CLI.
3. **Signing Custody & Physical Hardware:** Apple Developer ID / notarization credentials, Windows Authenticode certs, and Ed25519 production release signing keys are external. Physical macOS/Windows hardware is unavailable locally (`macos-15` and `windows-2022` CI runners are used for native verification).

### Internal Backlog (Milestones M0–M5)
- **M0:** Merge Workflow R branches (`benchmarks`, `js`, `examples`), publish takeover/standards/ownership docs + Danger/MegaLinter in `.github`, commit competitive matrix & upgraded `check.py` in `conformance`, sync `vulpi` docs (`AGENTS.md`, `BLOCKERS.md`, `COMPETITOR_MATRIX.csv`), deploy `vulpi-apps.github.io`, prune merged branches, and enable baseline `main` protections.
- **M1–M5:** Core V framework unification + security hardening + V Lint (`vulpi`), non-reserved plugins + CLI + bundler + updater (`vulpi`), cross-OS CLI releases + `@vulpi-apps/*` npm workspace (`js`), `Create-Vlang-App` + `Create-Node-App` integrations, and full conformance/benchmarks/examples/website delivery.
