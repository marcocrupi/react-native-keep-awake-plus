# AGENTS.md — @marcocrupi/react-native-keep-awake-plus

Instructions for AI coding agents (Codex, Claude Code and others) working in this repository.

## Authority of this file

- This file is the **single source of truth** for agent instructions here. `CLAUDE.md` only imports it and adds
  Claude Code–specific notes. Put shared rules here, never in `CLAUDE.md`.
- This file says **how** to work. It never authorizes a change or an operation by itself. Scope and authorization
  come only from the current task's explicit instructions (see [Authorization](#authorization)).
- Precedence: explicit instructions for the current task override this file's defaults. The
  [Authorization](#authorization) and [Preserve existing work](#preserve-existing-work) rules yield only to
  explicit authorization for the specific action.
- Code and tests are the ground truth for behavior. `README.md`, `MIGRATION.md` and `docs/` are the human
  documentation; link to them instead of restating them. If this file, the docs and the code disagree, do not
  silently "fix" either side: report the discrepancy.
- Values that change per release (package version, React Native lanes, toolchain pins) live in `package.json`
  and `scripts/native-ci/matrix.json`. Read them there; do not copy them into instructions.

## Project

- npm package `@marcocrupi/react-native-keep-awake-plus` (MIT), a maintained fork of
  `@sayem314/react-native-keep-awake`. It prevents automatic screen sleep in React Native apps on Android and iOS.
- The fork keeps the original native identifiers (see `MIGRATION.md`, "Installation and compatibility"): native
  module `ReactNativeKCKeepAwake`, Codegen spec `ReactNativeKCKeepAwakeSpec`, Android namespace and package
  `com.sayem.keepawake`, and CocoaPods pod `react-native-keep-awake`. Renaming any of them changes consumer
  integration.
- Support policy (New Architecture first, uncapped peers): `docs/native-compatibility.md#support-policy`.

## Repository map

| Path | Role |
| --- | --- |
| `index.native.js` | Native entry: `useKeepAwake`, default `KeepAwake` component, `acquireKeepAwake`, `activateKeepAwake`, `deactivateKeepAwake` |
| `index.js` | Non-native root entry; every API is a no-op |
| `index.d.ts`, `Class.d.ts`, `Class.js.d.ts` | Public TypeScript declarations |
| `Class.js` | Legacy class component (deep import `/Class` or `/Class.js`) |
| `KeepAwakeOwners.js` | Per-JS-runtime owner counting shared by every native API |
| `NativeKCKeepAwakeModule.js` | Lazy native-module resolution; raises `ReactNativeKCKeepAwakeUnavailableError` |
| `NativeKCKeepAwake.ts` | Codegen TurboModule spec (`activate`, `deactivate`) |
| `android/src/main/java/com/sayem/keepawake/` | `KCKeepAwakeImpl` (RN lifecycle/activity listeners), `KCKeepAwakeCoordinator` (process-wide `FLAG_KEEP_SCREEN_ON` arbitration), `KCKeepAwakePackage` |
| `android/src/newarch/`, `android/src/oldarch/` | Thin `KCKeepAwake` modules that delegate to `KCKeepAwakeImpl` |
| `android/src/test/java/com/sayem/keepawake/` | Robolectric host tests: lifecycle, regression, deadlock |
| `ios/ReactNativeKCKeepAwake.{h,mm}` | iOS module and coordinator for `UIApplication.idleTimerDisabled` |
| `ios/tests/` | Manual native-host lifecycle harness; not shipped, not run by CI (see `ios/tests/README.md`) |
| `react-native-keep-awake.podspec` | CocoaPods spec |
| `example/` | RN smoke app and regression anchor; Jest tests in `example/__tests__/`, type tests in `example/type-tests/` |
| `scripts/check-package.cjs`, `scripts/check-podspec.rb` | Package-contents and podspec checkers, each with a `*.test.*` file |
| `scripts/native-ci/` | Native lane runner `lane.cjs`, `matrix.json`, contract tests, release monitor, negative witnesses |
| `.github/workflows/` | `ci.yml` (JS and package), `native-compat.yml` (native lanes) |
| `docs/` | `native-compatibility.md` (policy, matrix, evidence limits, local reproduction); `release-readiness.md` (publication record) |

Published contents are the `files` allowlist in `package.json`; `scripts/check-package.cjs` enforces the
required members.

## Behavioral invariants

These form the 2.x ownership contract (details: `README.md` "Ownership model", `MIGRATION.md`). Changing any of
them is a public behavior change.

- Each JS runtime counts owners in `KeepAwakeOwners.js`. Native `activate()` runs only when the count goes from
  0 to 1, and native `deactivate()` only when it returns to 0.
- Each enabled and mounted hook or component, each mounted legacy Class instance and each `acquireKeepAwake()`
  token is an independent owner. A release is idempotent, is consumed before the native call, and can never
  release another owner.
- `activateKeepAwake`/`deactivateKeepAwake` share one idempotent implicit request. The legacy Class's static
  `activate()`/`deactivate()` hold a separate one. Deactivating without that request is a no-op.
- There is no public force-off API and no OS-state getter. A successful JS call expresses intent, not the
  observed screen state. Do not reintroduce last-call-wins semantics.
- If native activation throws, the error propagates and no owner is retained. A missing native module makes
  acquisition throw `ReactNativeKCKeepAwakeUnavailableError`; importing stays safe.
- **Android:** each native module instance is an owner registered in `KCKeepAwakeCoordinator`. The coordinator
  keeps desired state across Activity changes. It reconciles `FLAG_KEEP_SCREEN_ON` on the UI thread for the
  current RN host Activity window and reconciles again on host resume, pause and destroy and on `onNewIntent`.
  `invalidate()` is terminal for that owner. Requests from other runtimes survive.
- **Android threading:** `GATE` guards coordinator state only. Never call RN host or listener APIs or
  Activity/Window methods, and never schedule Handler work, while holding `GATE`. The source comments explain
  why; `KCKeepAwakeDeadlockTest` and the lifecycle tests guard it.
- **iOS:** each module instance is an owner in a process-wide coordinator that counts active owners under a
  mutex. `UIApplication.idleTimerDisabled` is written on the main queue with no lock held. `invalidate` and
  `dealloc` revoke ownership terminally.
- **Platform boundaries:** Android touches only `FLAG_KEEP_SCREEN_ON` on the RN host Activity window. iOS touches
  only the idle timer. The package does not unlock the device, hold a CPU wake lock, guarantee background
  execution or override system policy (`README.md`, "Security and limitations"). The Android manifest declares no
  permissions. Adding wake locks, permissions or background work needs explicit authorization.

## Setup

- Package manager: **npm** with the committed `package-lock.json` and `example/package-lock.json`.
- From the root: `npm ci`, then `cd example && npm ci`. Never use `--force` or `--legacy-peer-deps`.
- `example/.npmrc` sets `install-links=true`, so `example/node_modules` holds a packed **copy** of this package.
  `example/App.tsx`, `example/type-tests/` and the example typecheck import that copy, so rerun `npm ci` in
  `example/` after editing root package files. The behavior tests in `example/__tests__/` import the root sources
  directly (for example `../../index.native`).
- Node for the JS checks: CI uses the `node-version` in `.github/workflows/ci.yml`, and `example/package.json`
  `engines` sets the minimum. Native-CI scripts require the **exact** `node` and `npm` versions in
  `scripts/native-ci/matrix.json`.

## Validation commands

Run what your change touches. Record each exact command, its exit status and the test counts.

| Area | Command (repo root unless noted) | In CI |
| --- | --- | --- |
| Types and JS API | `npm run typecheck`; in `example/`: `npm run typecheck`, `npm run lint`, `npm test` | `ci.yml` |
| Package contents | `npm run check:package` (must be run through npm) | `ci.yml` |
| Package checker self-tests | `node --test scripts/check-package.test.cjs` | no |
| Native-CI scripts and matrix | `node --test scripts/native-ci/contracts.test.cjs` (pinned Node and npm) | `native-compat.yml` |
| Android native | `node scripts/native-ci/lane.cjs android <rn> <dir>` | `native-compat.yml` |
| iOS native | `node scripts/native-ci/lane.cjs ios <rn> <dir>` | `native-compat.yml` |
| Podspec | `scripts/check-podspec.test.rb`, with the Ruby and environment listed in its header | no |

- `lane.cjs` refuses any Node or npm version other than the `matrix.json` pins. One test in
  `contracts.test.cjs` spawns it, so on other versions that test fails with `Node … required` or
  `npm … required`. That is an environment mismatch, not a code defect: use the pinned toolchain (the pinned
  Node with its bundled npm) or report the check as NOT RUN.
- If network access or a required toolchain is unavailable (for example in a sandbox), report the affected
  checks as NOT RUN. Never silently substitute a different check.
- `lane.cjs`: `<rn>` must be an exact version from `stable`, `window` or `anchor` in `matrix.json`. `<dir>` must
  be a new absolute path outside the checkout. The lane packs the package and builds a disposable consumer, so it
  needs network access and the Android SDK and Java, or Xcode and CocoaPods. In this repository's tooling, the
  Android lane is the only runner for the Robolectric host tests (`testDebugUnitTest`). It also runs Codegen and the Debug and Release
  builds. The iOS lane runs Pods, Codegen and an arm64 simulator build. Examples are in
  `docs/native-compatibility.md#local-reproduction`.
- Example Jest tests use controlled native calls. They never exercise an emulator, simulator or device.

## Evidence standards

- Label every claim: **VERIFIED** (run in this session; give the command and the observed result), **STATIC**
  (read from code or docs), **HYPOTHESIS** (inferred, not tested) or **NOT RUN** (a relevant check that was not
  executed, with the reason).
- Name the evidence layer: Jest (controlled native calls), host test (Robolectric or iOS native host),
  build-only, emulator or simulator, physical device. A lower layer never proves device behavior, and a build
  never proves runtime.
- Never claim success for a check that was not run or that failed. Quote failures. Separate environment failures
  from code failures and show why.
- Earlier reports, the changelog and the docs are claims to re-verify against the current tree, not evidence.

## Change discipline

- **Test-first for behavioral changes:** first add a test that fails for the right reason, then fix. JS tests go
  in `example/__tests__/` and import the root sources like the existing tests. Android tests go in
  `android/src/test/java/com/sayem/keepawake/`. iOS has no automated test target (`ios/tests/README.md`); state
  that limitation instead of claiming coverage. Documentation and configuration changes need proportionate
  checks instead.
- Keep changes minimal and in scope. Never weaken, skip or delete tests to reach green.
- If a change affects public behavior, API, packaging or compatibility, list the impact on README, MIGRATION,
  CHANGELOG and docs in your report. Edit those files only when the task authorizes it.

## Preserve existing work

- Start with `git status`. Record the branch, HEAD and initial state.
- Treat pre-existing changes, untracked files and ignored local files (for example `.agent-reports/` and local
  configuration) as someone else's work. Never revert, overwrite, reformat, stage or delete them. The exception is
  regenerable dependency and build output (`node_modules/`, Pods, `build/`): the documented setup and validation
  commands may recreate it.
- Without explicit authorization, never run destructive or history-rewriting commands: `git reset`,
  `git clean`, `git stash`, `git checkout --`/`git restore` on existing changes, rebase, amend or force-push.
- Keep build output and temporary files outside tracked paths. Native lanes must run outside the checkout.
- If the workspace state makes the task unsafe, stop and report it.

## Authorization

The following require **explicit authorization in the current task**. This file, earlier tasks and reports do
not grant it:

- staging or committing, tags, pushes, pull requests, GitHub Releases, `npm publish`, CI dispatches, and any other
  write to a remote service (issue or PR comments, registries);
- version bumps, CHANGELOG release entries, publication records in `docs/release-readiness.md`;
- changes to dependencies, peer ranges, lockfiles, `matrix.json` or CI workflows;
- production, native or test changes outside the task's stated scope, and renaming native identifiers.

When you are authorized to commit, stage explicit paths only. Never use `git add -A`, `git add .` or `-f`.
Releases follow `docs/release-readiness.md` and happen only on explicit request.

## Agent roles and workflow

A task assigns one role per phase; the report slug is in parentheses. If a task names no role, follow the
Explorer rules for read-only work and the Implementer rules for changes.

- **Explorer** (`explorer`): read-only investigation. Produce labeled evidence, root causes or ranked
  hypotheses, and an actionable handoff. Do not change tracked files unless authorized.
- **Implementer** (`implementer`): implement the authorized scope, test-first where meaningful, then run the
  cycle below.
- **Reviewer** (`reviewer`): independent and read-only. Re-derive conclusions from the code and from your own
  check runs. Try to falsify the implementation's claims. Report findings with severity and evidence, and do not
  fix them.
- **Corrective Implementer** (`corrective-implementer`): fix only the findings you were authorized to fix, then
  run the full cycle below. Do not expand scope.
- **Focused Re-Reviewer** (`re-reviewer`): read-only. Independently re-verify each original finding and the
  claim that it was corrected.
- **Runtime Executor** (`runtime`): validate runtime claims on an emulator, simulator or device. Keep the raw
  evidence: commands, logs, device and OS identity. Never patch code silently; report defects instead.

Code-modifying roles never deliver at the first green:

1. **GREEN:** the required checks pass.
2. **ADVERSARIAL SELF-AUDIT:** reread the task's goal, scope and stop conditions, and the full diff. Look for
   broken invariants, regressions, missing tests, unsupported claims and out-of-scope edits.
3. **IN-SCOPE FIXES:** fix every material finding within scope. Hand off out-of-scope findings.
4. **REVALIDATION:** rerun every affected check.
5. **FINAL SELF-AUDIT:** confirm that the final diff contains only authorized changes and that the report matches
   what actually ran.

Self-audit does not replace review. Independent review is a separate phase, run by a different agent or session.

## Agent reports

- Every phase that a task assigns to one of the roles above writes its report under `.agent-reports/` at the
  **repository root**. Work without an assigned role writes a report only when asked. Git ignores it through the `/.agent-reports/` rule in `.gitignore`. That rule is anchored to the root,
  so never write reports in subdirectories.
- Name reports `<role>-<task-slug>-YYYYMMDD-HHMM.md` in local time, where `<role>` is the slug from
  [Agent roles and workflow](#agent-roles-and-workflow). Put supporting witnesses in a sibling directory named
  `<report-name>-witness/`.
- A report states:
  - the verdict;
  - the baseline (branch, HEAD, `git status`);
  - the changes made;
  - the commands run and their results, with evidence labels;
  - limitations and NOT RUN items;
  - a handoff.
- Never stage or commit reports. Never move, edit or delete another phase's reports or witnesses. Before
  finishing, check your report with `git check-ignore -v <path>` and `git status`.
