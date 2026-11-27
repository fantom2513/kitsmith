# M1 Core Readiness Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans for native execution. Use superpowers:subagent-driven-development only if the user explicitly selects it. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Complete original Tasks 1-4 so Kitsmith can accurately describe styled-components-based kits, expose validation to automation, and create prototypes from a chosen kit source.

**Architecture:** Keep the current extractor, adapter boundary, ValidationReport, and prototype generator. Add fixture-driven coverage and minimal extractor fixes, one rule helper, JSON CLI serialization, and source/install options. No new service or private-kit dependency is introduced.

**Tech Stack:** existing TypeScript/Node >=22, ts-morph, ESLint parser, Commander and Vitest; styled-components v6 development dependency for public fixture types.

**Spec:** `docs/superpowers/specs/2026-11-05-delivery-milestones-design.md`, M1 and shared workflow. Preserves Tasks 1-4 of `docs/superpowers/plans/2026-10-28-bench-harness.md`.

**Status:** proposed executable plan for review. This planning chat does not start implementation. Read the spec and this plan in the implementation chat; resolve review changes before product edits.

**Planning review:** independent builder check on 2026-11-05 found no blocking questions for M1. All tests and implementation review remain pending until execution.

## Global Constraints

- Core remains kit-agnostic; no real private-kit identifiers, files, credentials, or registry access.
- Node remains >=22; Windows first and POSIX-safe paths.
- Preserve existing report fields, default readable CLI output, and exit-code precedence.
- Preserve prototype overlays, peers, init idempotency, rollback before install, and recoverable install failures.
- No benchmark code, paid agent runs, Playwright, portable knowledge format, or participant testing in M1.
- English code/docs/commits; Russian conversation; no assistant attribution.
- No push, merge, publication, or global setting changes.
- Unrelated `docs/goals-and-benchmarks.md` is existing local work: do not delete, overwrite, or stage it incidentally.

## Complexity and task boundaries

Overall **3/5**. Four independently reviewable tasks. Highest uncertainty: styled-components declaration internals and AST forms. Source resolution and JSON serialization are smaller but must preserve existing failure semantics. Re-estimate after baseline inspection; no elapsed-time commitment.

Task 1 -> validates extraction; Task 2 -> adds classification; Tasks 3 and 4 -> CLI/generator interfaces. All four are required for M1 completion. M2 must not start under this plan.

## Review Focus

1. Existing barrel traversal may already work: a passing new regression test is valid evidence; do not manufacture RED or rewrite traversal without a demonstrated gap. Own props overriding inherited HTML props must survive any filter expansion. Cover in Task 1.
2. Aliased or shadowed `styled`/component names and package-prefix collisions must not classify a non-kit control as a kit wrapper. Cover in Task 2.
3. JSON stdout must remain parseable for incomplete checks, with exit 1 taking precedence over exit 2 when findings exist. Cover in Task 3.
4. Local kit/npmrc paths containing spaces must resolve before npm changes cwd; typo paths must fail clearly rather than become accidental registry requests. Cover in Task 4.
5. Source override or failed installation must preserve non-kit dependencies and existing recovery behavior, without copying `.npmrc` contents into generated files. Cover in Task 4.

## Explicit implementation calls for review

These refine unspecified edges of the old plan; they are proposed choices, not historical user decisions:

- `styledTarget` returns the local component identifier as `name`; kit membership follows import package/subpaths. Unsupported/computed dynamic targets return `undefined`. A shadowed import does not count as that import. The helper classifies; adapter rules own whether to report and avoid duplicate findings.
- A kit source is explicitly local when it has a `file:` prefix, is absolute, starts `./`, `../`, `.\\`, or `..\\`, or is a non-URL `.tgz` path. An existing relative directory is also local. Local inputs must exist and be a directory or `.tgz` file; otherwise throw `PrototypeConfigError` before generating the target. Non-local specs are returned verbatim. An ambiguous nonexistent bare folder name is a registry spec; documentation tells callers to use `./folder` for local intent.
- Resolve local sources and `npmrc` against the invocation cwd, not the generated project. `npmrc` must be an existing regular file when supplied, including under `--no-install`; do not read it for logging. Use existing `PrototypeConfigError` for invalid source/config paths.
- A runtime exception in index warmup after installation is an existing adjacent concern, not silently fixed here. Preserve current behavior and report it as a limitation if observed; a newly introduced regression is in scope.

## File structure

- `tests/index/extract-types-barrel.test.ts`: public declaration fixture assertions.
- `tests/fixtures/barrel-kit-project/`: public stand-in declarations, package and tsconfig.
- `tests/helpers/temp-project.ts`: only extend if needed to reuse dependency-link setup safely; otherwise keep fixture setup in the new test.
- `src/index/extract-types.ts`: only demonstrated extraction/filter fixes.
- `package.json`, `package-lock.json`: styled-components v6 dev dependency and matching lock.
- `src/validate/rule-helpers.ts`, `tests/validate/styled-target.test.ts`: styled target contract and probe tests.
- `src/cli.ts`, `tests/cli.test.ts`: JSON output and new prototype flags.
- `src/project/new.ts`, `tests/project/new.test.ts`: source resolution, config forwarding and generator regressions.
- `README.md`: concise command/exit-code documentation without private material.

## Preflight — required before implementation

- [ ] Read applicable instructions, roadmap, original Tasks 1-4, and current source/tests. Inspect `git status --short --branch` and `git log -5 --oneline`; do not assume the planning snapshot is still current.
- [ ] Review this plan with the user if it was changed or not yet accepted. Resolve substantive design changes before implementation.
- [ ] Establish isolated branch/worktree using `superpowers:using-git-worktrees`. Keep the planning docs available in the chosen base without copying unrelated dirty work. Record base revision and branch.
- [ ] Check installed Node/npm and dependencies. Run baseline `npm test`, `npm run typecheck`, `npm run build`, recording actual results. An existing failure requires diagnosis and a scope decision; it is not silently counted as caused by M1 or ignored.
- [ ] Record the execution method and task complexity. Native is the default; explicit SDD selection requires the skill's dispatch/review/model rules.

## Task 1 — Extractor fidelity for barrels and styled-components

**Files:** create the barrel fixture and `tests/index/extract-types-barrel.test.ts`; modify `src/index/extract-types.ts` only if tests expose gaps; update dev dependency/lock and fixture setup as needed.

**Interfaces:** consumes the existing `extractComponents({ projectDir: string, packageName: string, typesEntry: string }): ComponentEntry[]`. Produces the same contract; no schema expansion.

- [ ] **Step 1: Add the public declaration fixture and dependency setup.** Root declaration re-exports `./components`; nested barrels export `Pill` and `Panel`. `Pill` is `React.FC<PillProps>` with required `tone: "info" | "danger"` and optional `startIcon`. `Panel` uses styled-components v6 `IStyledComponent` with own `elevated?: boolean` and inherited HTML attributes. Include a non-component `LIGHT_THEME` constant. Use a devDependency compatible with the original `styled-components@^6` requirement and commit the lock update.
- [ ] **Step 2: Write assertions before any production fix.** Test `finds components through nested barrels`: sorted names exactly `["Panel", "Pill"]`; `styled component exposes its own props`: `elevated` exists and inherited HTML props are summarized via `extendsHtmlAttributes`, without styled implementation props; `required union prop`: `tone.required === true` and readable union values; constant absent. Include a path with spaces. Assert the existing mini-kit own `Button.type`/`onClick` behavior is retained.
- [ ] **Step 3: Establish actual RED or regression baseline.** Run `npx vitest run tests/index/extract-types-barrel.test.ts tests/index/extract-types.test.ts`. Failures caused by unresolved fixture dependencies are setup failures, not proof of an extractor defect. Ensure React, its declarations, styled-components and required transitive declarations resolve in the fixture. Record passing behavior that already exists; `getExportedDeclarations()` may already handle barrels.
- [ ] **Step 4: Fix only a demonstrated gap.** Preserve exported-name/subcomponent/context/constant behavior. Expand inherited-prop filtering without removing the component's own overrides. If all assertions pass without a production change, keep the meaningful regression coverage and do not invent a fix.
- [ ] **Step 5: Verify GREEN and fixture delivery.** Repeat the command, then run `npm test`. Confirm declaration files under fixture `node_modules` are included by repository ignore exceptions (`git check-ignore`/`git status`); do not depend on untracked local fixture files.
- [ ] **Step 6: Review the diff and commit the bounded task.** Suggested message: `feat: verify barrel and styled component extraction` (use `test:` if no behavior changes). Record evidence and the actual nature of the change.

## Task 2 — styledTarget rule helper

**Files:** modify `src/validate/rule-helpers.ts`; create `tests/validate/styled-target.test.ts`.

**Interfaces:** extend both `RuleHelpers` and `ruleHelpers` with `styledTarget(context, node): { kind: "intrinsic"; tag: string } | { kind: "component"; name: string; fromKit: boolean } | undefined`. Accept tagged-template and call-expression AST views consistent with the existing ESLint helper types. Do not export an untyped helper that accepts every AST shape without checks.

- [ ] **Step 1: Write a failing probe-rule test suite using `runDetector`.** Assert `styled.button`, `styled("button")`, `styled.button.attrs(...)`, `styled(Button)`, and `styled(Button).attrs(...)` classify the underlying target; repeat with a renamed default import. Test both tagged-template and supported call-expression inputs. Capture probe observations rather than coupling assertions to private traversal code.
- [ ] **Step 2: Add membership/negative assertions.** Imported kit alias and kit subpath -> `fromKit: true`; local or other-library component and `kit-extra` when package is `kit` -> false. `css` templates, unrelated functions, computed unsupported targets, and a shadowed `styled` binding -> `undefined`. A shadowed component binding is not treated as the kit import. Verify no new antd detector findings are introduced merely by adding the helper.
- [ ] **Step 3: Run RED.** `npx vitest run tests/validate/styled-target.test.ts` must fail because the helper/behavior is absent, not because the test rule is malformed.
- [ ] **Step 4: Implement minimal classification with checked AST traversal and binding resolution.** Unwrap supported `.attrs()` chains, verify the actual styled-components import, and retain package/subpath membership semantics. Return `undefined` for unsupported forms. Do not add kit-specific detector rules.
- [ ] **Step 5: Verify GREEN and regressions.** Run `npx vitest run tests/validate/styled-target.test.ts tests/validate/detector.test.ts`, then `npm test` and `npm run typecheck`.
- [ ] **Step 6: Review and commit.** `feat: add styled target classification helper`.

## Task 3 — Machine-readable validation

**Files:** modify `src/cli.ts`, `tests/cli.test.ts`; document JSON mode and exit semantics in `README.md`.

**Interfaces:** `kitsmith validate [files...] --json` emits exactly the existing `ValidationReport`: `filesChecked`, `typeFindings`, `detectorFindings`, `notes`, `complete`. Existing known setup errors stay on stderr; this task does not invent a JSON error schema. Default human-readable behavior remains.

- [ ] **Step 1: Write subprocess assertions with the existing shell-free CLI test helper.** `cli validate --json emits a parseable complete report`: clean file -> parseable full report, complete true, status 0; raw-button -> detector finding/status 1; type-error -> type finding/status 1. Compare expected report fields, not an implementation-specific serialization call.
- [ ] **Step 2: Add incomplete/compatibility tests.** `cli validate --json preserves incomplete exit status`: missing input file -> complete false, explanatory notes, status 2; mixed existing file with findings and missing file -> complete false/status 1. JSON stdout contains no readable banner. Without `--json`, retain readable output and current stderr behavior for setup errors.
- [ ] **Step 3: Run RED.** `npx vitest run tests/cli.test.ts`; expected failure is unsupported option or output assertions.
- [ ] **Step 4: Implement.** Add optional boolean `json` to validate options; serialize the unchanged report in JSON mode, otherwise use `formatReport`; preserve finding-before-incomplete exit precedence.
- [ ] **Step 5: Verify GREEN.** Repeat CLI tests; run `npm test` and `npm run typecheck`. Update documented usage to match tested behavior.
- [ ] **Step 6: Review and commit.** `feat: add JSON validation output`.

## Task 4 — Explicit kit source and npm config

**Files:** modify `src/project/new.ts`, `src/cli.ts`, `tests/project/new.test.ts`, `tests/cli.test.ts`, and `README.md`.

**Interfaces:**

- Export `resolveKitSpec(kitSource: string): string` with the resolution/error policy above.
- Extend `createPrototype` options with `kitSource?: string`, `npmrc?: string`, `installer?: (dir: string, extraArgs: string[]) => Promise<void>`; preserve the existing `{ dir: string }` result. Existing one-argument injected functions remain usable.
- CLI: `kitsmith new <name> --adapter <dir> [--kit-source <spec>] [--npmrc <path>] [--no-install]`.
- Installer gets `[]` by default or `["--userconfig", absoluteNpmrcPath]`; default npm invocation is `install` plus those arguments. Preserve the current Windows npm-launch convention, validate argument handling, and do not build user-input shell strings.

- [ ] **Step 1: Write failing resolver tests.** Existing directory and `.tgz`, relative/absolute and spaced paths -> `file:<absolute forward-slash path>`; local `file:` input normalized once; `^1.2.3`, tag, and supported non-local specs unchanged. Missing explicitly local source, unsupported ordinary local file, or missing/directory npmrc -> `PrototypeConfigError` before the output target is created.
- [ ] **Step 2: Write failing generator tests.** Override only `adapter.config.package`, including a scoped stand-in package; preserve React/peer/other dependencies. Relative paths resolve against caller cwd. No override keeps the existing package spec. `--no-install` still writes the chosen dependency and never calls installer. Use injected installers; do not reach a real registry.
- [ ] **Step 3: Write forwarding/recovery tests.** Installer receives the absolute npmrc path as a separate argv entry, including spaces; no `.npmrc` or config contents appear in generated project/config/MCP files. Default installer seam receives empty extra args. Existing pre-install rollback, pre-existing empty-directory preservation, and `InstallError` retaining the project still hold. CLI `new --kit-source ... --no-install` writes the correct source; add `--npmrc` acceptance/invalid-path tests without real installation.
- [ ] **Step 4: Run RED.** `npx vitest run tests/project/new.test.ts tests/cli.test.ts`; confirm failures correspond to missing options/resolver/forwarding behavior.
- [ ] **Step 5: Implement.** Resolve/validate inputs before generation; pass only the resolved override into dependency merging and only npm arguments into the installer. Do not persist the npmrc path unnecessarily or log its contents. Keep overlays/init/index warmup behavior unchanged.
- [ ] **Step 6: Verify GREEN and regression coverage.** Run `npx vitest run tests/project/new.test.ts tests/project/init.test.ts tests/cli.test.ts`, then `npm test`, `npm run typecheck`, `npm run build`. Check README examples use public stand-ins and explicit local-path syntax.
- [ ] **Step 7: Review and commit.** `feat: select prototype kit source and npm config`.

## Final verification, review, and handoff

- [ ] Run `npm test`, `npm run typecheck`, and `npm run build` against the final implementation revision. Record counts/status, not assumed historical results. Repeat affected checks after review fixes.
- [ ] Check compiled CLI via `node dist/cli.js validate --help` and `node dist/cli.js new --help`. In a public temporary fixture, verify compiled `validate --json` parses and preserves expected status, and compiled `new --no-install --kit-source <existing-public-path>` writes the intended dependency. Inspect generated files. Safely remove only verified task-created temporary paths.
- [ ] Obtain independent review under `superpowers:requesting-code-review`, covering all four tasks, interfaces, backwards compatibility, and the five Review Focus items. Record reviewed revision and findings. Resolve findings and verify fixes before calling M1 complete.
- [ ] Inspect final Git diff/status for unintended files or private material. Commit only intentional M1 changes; no remote operation.
- [ ] Write `docs/superpowers/reports/YYYY-MM-DD-m1-core-readiness.md` with actual revision/branch/base, task results, RED/GREEN or already-working baseline evidence, full-suite/typecheck/build results, compiled CLI smoke, review disposition, limitations, and M2 input checklist.
- [ ] Explicitly state whether M1 acceptance passed. Missing dependency access, incomplete review, or failing tests means M1 is incomplete; do not replace required checks with a claim of likely correctness.

M2 handoff inputs: accepted M1 revision, private source/build availability, package entry and peer/provider/theme setup, stories/reference material, and approved private workspace. No private adapter is created by M1.
