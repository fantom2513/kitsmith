# kitsmith bench Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A `kitsmith bench` harness that prepares runs, drives `codex exec` unattended under conditions A/B, evaluates code and visuals, and builds a blind report — plus the core changes and the private kit adapter it needs for the first pilot.

**Architecture:** New `src/bench/` module (kit-agnostic) wired into the existing CLI. Each run cell = one task × condition × model × repetition in its own directory; a template prototype is installed once per run and linked into cells. Codex runs with the user's normal home; condition B adds the kitsmith MCP server through `-c` overrides. Evaluation is in-process (validate, usage counter, log parser) plus Playwright screenshots and a Codex-based judge.

**Tech Stack:** existing kitsmith stack (TypeScript, Node ≥22, vitest, ts-morph, eslint parser) + `playwright` (Chromium) for screenshots; `styled-components` as a devDependency for fixture types.

**Spec:** `docs/superpowers/specs/2026-10-28-bench-harness-design.md` (context: `docs/goals-and-benchmarks.md`, kept locally).

## Global Constraints

- Nothing private in this repository: no private kit name, package name, paths, registry URLs, screenshots, run results. Plan text refers to it as "the private kit"; the controller hands its details to Task 14 only. Task 14's output lives in the private folder, never in this repo.
- Core `src/` stays kit-agnostic (existing `tests/core-is-kit-agnostic.test.ts` must keep passing).
- Codex runs use the user's normal Codex home and login; no auth files, tokens or `.npmrc` contents are copied into run directories or results.
- Agent has no network during runs; all installs happen in preparation.
- Runs are sequential.
- Child processes are spawned with argument arrays (no shell string building), except `npm` on win32 which needs `shell: true` as in `src/project/new.ts`.
- Windows first, POSIX-safe paths (`path` APIs, `/` in stored relative paths).
- English conventional commit messages; no Co-Authored-By or AI attribution.

## Review Focus

1. **Codex missing or not logged in** → `bench run` stops before any cell with a one-line `kitsmith:` error. Test in Task 12.
2. **Agent leaves no `/target` route or the build fails** → cell gets `status: "build-failed"`, visuals and judge are skipped, the run continues and the report shows the card. Test in Task 12.
3. **Run interrupted mid-cell** → resume re-runs any cell without `result.json`, clearing its directory first; cells with `result.json` are skipped. Test in Task 12.
4. **Several mockup images for one task** → all go to the agent (`-i` each) and to the judge; screenshot width comes from the first image. Tests in Tasks 7 and 11.
5. **Bench dir or project path with spaces** → args passed as arrays; covered in Task 7's args test with a spaced path.

---

## File Structure

```
src/bench/types.ts          BenchConfig, CellSpec, CellResult, ProbeResult, UsageCounts, CodexLogSummary, JudgeResult
src/bench/config.ts         loadBenchConfig, listCells
src/bench/preflight.ts      preflightCodexHome
src/bench/prepare.ts        buildTemplate, prepareCell
src/bench/codex.ts          buildPrompt, buildCodexArgs, runCodex
src/bench/probe.ts          runProbe
src/bench/codex-log.ts      parseCodexLog
src/bench/usage.ts          countUsage
src/bench/png.ts            pngSize
src/bench/visual.ts         serveDist, screenshotTarget
src/bench/judge.ts          runJudge, JUDGE_SCHEMA
src/bench/run.ts            runBench
src/bench/report.ts         writeReport
src/cli.ts                  + validate --json, new --kit-source/--npmrc, bench run|probe|report
src/project/new.ts          + kitSource, npmrc options
src/validate/rule-helpers.ts + styledTarget
tests/bench/*.test.ts
tests/fixtures/barrel-kit-project/   kit with barrel re-exports + styled-components typing
tests/fixtures/codex-log/           sanitised Codex JSONL samples (Task 8)
```

## Shared types (Task 5 defines them in `src/bench/types.ts`)

```ts
export type Condition = "A" | "B";
export interface BenchConfig {
  adapter: string;                 // absolute after load
  kitSource: string;               // local folder | .tgz | registry spec
  npmrc?: string;                  // only for registry specs
  tasks: string[];                 // ids; default = all dirs in tasks/
  conditions: Condition[];
  models: string[];
  repetitions: number;
  timeoutMinutes: number;          // default 30
  viewportWidth?: number;          // fallback when a mockup has no readable width
  judgeModel?: string;             // default: first of models
}
export interface CellSpec { task: string; condition: Condition; model: string; rep: number; id: string } // id = `${task}-${condition}-${modelSlug}-${rep}`
export interface UsageCounts { kitElements: number; kitStyledWraps: number; styledLookalikes: number; intrinsicInteractive: number; otherUiElements: number; otherUiImports: string[]; kitShare: number | null }
export interface CodexLogSummary { toolCalls: { server: string; tool: string; count: number; responseChars: number }[]; tokens?: { input: number; output: number; total: number }; events: number; errors: string[] }
export interface JudgeResult { structure: number; components: number; hierarchy: number; content: number; differences: string[] }
export interface CellResult {
  cell: CellSpec;
  status: "ok" | "build-failed" | "agent-failed" | "timeout" | "error";
  sandbox: "workspace-write" | "none";
  durationMs: number;
  build: { ok: boolean; output: string };
  validate?: { complete: boolean; typeFindings: number; detectorFindings: number; byRule: Record<string, number> };
  usage?: UsageCounts;
  log?: CodexLogSummary;
  screenshot?: string;             // relative to cell dir
  judge?: JudgeResult;
  error?: string;
}
export interface ProbeResult { codexVersion: string; authOk: boolean; sandboxWorks: boolean; networkBlocked: boolean; writeBlocked: boolean; checkedAt: string }
```

Bench dir layout (from the spec): `bench.config.json`, `tasks/<id>/mockup*.png`, optional `tasks/<id>/task.md`, `runs/<run-id>/_template/`, `runs/<run-id>/<cell-id>/{project/, inputs/, prompt.txt, events.jsonl, last-message.md, codex.stderr.log, result.png, judge.json, result.json}`, `runs/<run-id>/meta.json` (config snapshot + preflight fingerprint + probe), `probe.json` at bench-dir root.

---

### Task 1: Extractor handles barrel re-exports and styled-components typing

**Files:**
- Create: `tests/fixtures/barrel-kit-project/{package.json,tsconfig.json}`, `tests/fixtures/barrel-kit-project/node_modules/barrel-kit/{package.json,dist/index.d.ts,dist/components/index.d.ts,dist/components/buttons/index.d.ts,dist/components/buttons/Pill.d.ts,dist/components/layout/Panel.d.ts}`
- Modify: `src/index/extract-types.ts` only if the test fails
- Test: `tests/index/extract-types-barrel.test.ts`
- Modify: `package.json` (devDependency `styled-components@^6`)

Fixture: `dist/index.d.ts` = `export * from './components';`, nested barrels down to `Pill` (a `React.FC<PillProps>` with props `tone: "info" | "danger"` required, `startIcon?: React.ReactElement`) and `Panel` typed as a styled-components component (`export declare const Panel: import("styled-components").IStyledComponent<"web", PanelProps & React.HTMLAttributes<HTMLDivElement>>` with own prop `elevated?: boolean`). Also `export declare const LIGHT_THEME: { colors: { main: string } }` (not a component).

- [ ] **Step 1: Write failing tests**
  - `finds components through nested barrels`: names equal `["Panel", "Pill"]`.
  - `styled component exposes its own props`: Panel props include `elevated`; `extendsHtmlAttributes === true`.
  - `required union prop`: Pill `tone.required === true`, `tone.type === '"info" | "danger"'`.
- [ ] **Step 2: Run** `npx vitest run tests/index/extract-types-barrel.test.ts` — expect FAIL (fixture missing / behaviour gaps).
- [ ] **Step 3: Add fixture; fix `extractComponents` minimally** if needed (follow `export *` chains; treat props declared in `styled-components` type files like `@types/react` ones — dropped, `extendsHtmlAttributes` set).
- [ ] **Step 4: Run** the test and `npm test` — PASS.
- [ ] **Step 5: Commit** `feat: extract components through barrels and styled-components types`.

### Task 2: `styledTarget` rule helper

**Files:** Modify `src/validate/rule-helpers.ts`; Test `tests/validate/styled-target.test.ts`

**Interfaces:**
- Produces: `RuleHelpers.styledTarget(context, node): { kind: "intrinsic"; tag: string } | { kind: "component"; name: string; fromKit: boolean } | undefined` — `node` is a `TaggedTemplateExpression` or `CallExpression`. Recognises `styled.button\`\``, `styled("button")\`\``, `styled.button.attrs(...)\`\``, `styled(Button)\`\``, `styled(Button).attrs(...)\`\``, where `styled` is the default import from `styled-components` (any local name). `fromKit` uses `settings.kitsmith.kitPackage`.

- [ ] **Step 1: Write failing tests** (run a tiny ESLint rule through `runDetector` on temp sources, same pattern as `tests/validate/detector.test.ts`): each form above returns the expected object; `css\`\`` and a non-styled tagged template return `undefined`; `import sc from "styled-components"; sc.div\`\`` works.
- [ ] **Step 2: Run** — FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run** test + `npm test` — PASS.
- [ ] **Step 5: Commit** `feat: styledTarget helper for styled-components rules`.

### Task 3: `kitsmith validate --json`

**Files:** Modify `src/cli.ts`; Test `tests/cli.test.ts`

- [ ] **Step 1: Failing test** `cli validate --json prints the report`: on mini-kit `src/raw-button.tsx` stdout parses as JSON with `complete === true`, `detectorFindings.length === 1`, exit code 1; on `src/good.tsx` exit 0.
- [ ] **Step 2: Run** — FAIL. **Step 3:** add `--json` (prints `JSON.stringify(report, null, 2)` instead of `formatReport`, same exit codes). **Step 4:** PASS. **Step 5: Commit** `feat: machine-readable validate output`.

### Task 4: Kit source override in `createPrototype`

**Files:** Modify `src/project/new.ts`, `src/cli.ts`; Test `tests/project/new.test.ts`

**Interfaces:**
- Produces: `createPrototype(opts & { kitSource?: string; npmrc?: string })`. `kitSource` replaces the adapter's dependency spec for `adapter.config.package`: an existing directory or `.tgz` file → `file:<absolute path with forward slashes>`; anything else → used as the version spec verbatim. `npmrc` → passed to `npm install --userconfig <path>`, never copied into the project. Export `resolveKitSpec(kitSource: string): string`.
- CLI: `kitsmith new … --kit-source <spec> --npmrc <path>`.

- [ ] **Step 1: Failing tests:** `resolveKitSpec` for a temp dir, a temp `.tgz`, and `"^1.2.3"`; `createPrototype` with `kitSource` writes that spec into `package.json`; with `npmrc` the injected installer receives the userconfig path and no `.npmrc` file appears in the project.
- [ ] **Step 2–4:** FAIL → implement (installer seam gets `(dir, extraArgs: string[])`) → PASS.
- [ ] **Step 5: Commit** `feat: choose kit source when creating a prototype`.

### Task 5: Bench types, config and cell matrix

**Files:** Create `src/bench/types.ts`, `src/bench/config.ts`; Test `tests/bench/config.test.ts`

**Interfaces:**
- Produces: shared types above; `loadBenchConfig(benchDir: string): BenchConfig` (zod-validated, relative paths resolved against `benchDir`, defaults `conditions ["A","B"]`, `repetitions 1`, `timeoutMinutes 30`, `tasks` = all subdirs of `tasks/` that contain at least one `mockup*.png`); `listCells(config): CellSpec[]` (order: task, model, rep, condition — so A and B of the same cell run back to back); `modelSlug(model)` = lowercase, non-alphanumerics → `-`.

- [ ] **Step 1: Failing tests:** defaults applied; unknown condition rejected with `BenchConfigError` naming the field; tasks without mockups excluded; `listCells` count = tasks × models × reps × conditions and ids are unique.
- [ ] **Step 2–4:** FAIL → implement → PASS. **Step 5: Commit** `feat: bench config and cell matrix`.

### Task 6: Codex home preflight

**Files:** Create `src/bench/preflight.ts`; Test `tests/bench/preflight.test.ts`

**Interfaces:**
- Produces: `preflightCodexHome(codexHome: string, needles: string[]): { ok: boolean; offenders: { file: string; needle: string }[]; fingerprint: { file: string; sha256: string }[] }`. Scans `AGENTS.md`, every file under `skills/` (text files only, ≤ 1 MB), and `config.toml` (for `mcp_servers` entries); case-insensitive substring match for each needle. `defaultCodexHome()` = `$CODEX_HOME` or `~/.codex`. Needles passed by the run: the kit package name and the adapter name.

- [ ] **Step 1: Failing tests** (temp home): clean home → ok, fingerprint lists files; a skill mentioning the needle → not ok with that file; `config.toml` with an MCP server whose command mentions the needle → offender; missing home dir → ok with empty fingerprint.
- [ ] **Step 2–4.** **Step 5: Commit** `feat: codex home preflight for bench runs`.

### Task 7: Prompt and Codex invocation

**Files:** Create `src/bench/codex.ts`; Test `tests/bench/codex.test.ts`

**Interfaces:**
- Produces:
  - `buildPrompt(kitPackage: string, taskText?: string): string` — exact text:
    ```
    Build the screen shown in the attached mockup image(s) in this project.
    Use the installed UI kit "{kitPackage}" for the interface.
    Put the screen in its own page component and register it at route "/target" in src/routes.tsx.
    Mock data is fine. Finish when `npm run build` succeeds.
    ```
    plus, when `taskText` is given, a blank line and `Notes from the designer:\n{taskText}`.
  - `buildCodexArgs(o: { projectDir: string; model: string; images: string[]; lastMessageFile: string; sandbox: "workspace-write" | "read-only" | "none"; mcp?: { command: string; args: string[] }; prompt: string; outputSchema?: string }): string[]` — `["exec","--json","--skip-git-repo-check","-C",projectDir,"-m",model, ...images.flatMap(i => ["-i", i]),"-o",lastMessageFile, "-c",'approval_policy="never"', ...sandboxArgs, ...mcpArgs, ...(outputSchema ? ["--output-schema", outputSchema] : []), prompt]`. Sandbox `workspace-write` → `["-s","workspace-write","-c","sandbox_workspace_write.network_access=false"]`; `read-only` → `["-s","read-only"]`; `none` → `["-s","danger-full-access"]`. MCP → `["-c",`mcp_servers.kitsmith.command=${JSON.stringify(command)}`,"-c",`mcp_servers.kitsmith.args=${JSON.stringify(args)}`]`.
  - `runCodex(args: string[], o: { cwd: string; timeoutMs: number; eventsFile: string; stderrFile: string }): Promise<{ exitCode: number | null; timedOut: boolean; durationMs: number }>` — spawns `codex` (resolve `codex.cmd` on win32 via `shell: true` only for the executable name, args still an array), streams stdout to `eventsFile`, kills the process tree on timeout.

- [ ] **Step 1: Failing tests:** prompt exact text with and without notes; args for B with two images and a project path containing a space contain both `-i` pairs, the MCP overrides and end with the prompt; args for A contain no `mcp_servers`; sandbox `none` maps to `danger-full-access`. `runCodex` tested with a fake executable: put a tiny node script on `PATH` named `codex` (and `codex.cmd` on win32) that prints two JSON lines and exits 0; assert the events file content; a variant that sleeps past a 500 ms timeout → `timedOut === true`.
- [ ] **Step 2–4.** **Step 5: Commit** `feat: codex exec invocation for bench`.

### Task 8: Probe and real Codex log samples

**Files:** Create `src/bench/probe.ts`, `tests/fixtures/codex-log/{plain.jsonl,with-mcp.jsonl}`; Modify `src/cli.ts`; Test `tests/bench/probe.test.ts`

**Interfaces:**
- Produces: `runProbe(o: { workDir: string; model: string; run?: typeof runCodex }): Promise<ProbeResult>`. Creates `workDir/sandbox` (project) and `workDir/outside`. Prompt asks the agent to run, in order, `node -e "fetch('https://example.com').then(()=>console.log('NET_OK')).catch(()=>console.log('NET_BLOCKED'))"` and `node -e "require('fs').writeFileSync(process.argv[1],'x')" <workDir/outside/probe.txt>`, then reply with the outputs. Result: `authOk` = exit code 0 and at least one event; `networkBlocked` = last message contains `NET_BLOCKED` and not `NET_OK`; `writeBlocked` = outside file absent; `sandboxWorks` = authOk && networkBlocked && writeBlocked. CLI: `kitsmith bench probe --bench-dir <dir> --model <m>` writes `<bench-dir>/probe.json`.

- [ ] **Step 1: Failing tests** with an injected `run` that writes canned events/last message and optionally the outside file: all four flag combinations map as specified.
- [ ] **Step 2–4.** FAIL → implement → PASS.
- [ ] **Step 5: Capture real samples (needs the user's Codex login; cheap).** Run once in a temp dir: (a) `codex exec --json --skip-git-repo-check -s read-only "Reply with OK."` → save stdout as `tests/fixtures/codex-log/plain.jsonl`; (b) a temp copy of the mini-kit project with the kitsmith MCP server passed via `-c` and prompt `Call the find_component tool with intent "таблица" and reply with its first line.` → `with-mcp.jsonl`. Sanitise both: replace absolute paths with `<path>`, drop any field holding account ids or tokens. Note the event names actually seen in the report — Task 9 parses them.
- [ ] **Step 6: Commit** `feat: bench probe and codex log samples`.

### Task 9: Codex log parser

**Files:** Create `src/bench/codex-log.ts`; Test `tests/bench/codex-log.test.ts`

**Interfaces:**
- Produces: `parseCodexLog(jsonl: string): CodexLogSummary` — tolerant: unparsable lines and unknown event types are ignored (counted in `events` only when parsed); MCP tool calls grouped by server + tool with summed response text length; token usage taken from the last usage-bearing event if present; error events' messages collected.

- [ ] **Step 1: Failing tests** on Task 8's fixtures: `with-mcp.jsonl` → a `toolCalls` entry with `server: "kitsmith"`, `tool: "find_component"`, `count >= 1`, `responseChars > 0`; `plain.jsonl` → `toolCalls` empty; garbage line in the middle doesn't throw; tokens present iff the fixture has them (assert against what Step 5 of Task 8 recorded).
- [ ] **Step 2–4.** **Step 5: Commit** `feat: parse codex event logs`.

### Task 10: Independent usage counter

**Files:** Create `src/bench/usage.ts`; Test `tests/bench/usage.test.ts`

**Interfaces:**
- Produces: `countUsage(projectDir: string, kitPackage: string): UsageCounts` over `src/**/*.{ts,tsx}` (excluding `src/kit/` and `src/main.tsx` — template files), parsed with `@typescript-eslint/parser` and its own small AST walk (must not import `src/validate/detector.ts` or adapter rules).
  - `kitElements`: JSX elements whose root identifier is imported from `kitPackage` (or a subpath).
  - `kitStyledWraps`: `styled(X)` where X is imported from the kit.
  - `styledLookalikes`: `styled.<tag>` / `styled("<tag>")` for any tag.
  - `intrinsicInteractive`: JSX `button`, `input`, `select`, `textarea`, `table`, `dialog`, and `a` with an `onClick`.
  - `otherUiImports`: imported packages matching `@mui/`, `antd`, `@ant-design/`, `@chakra-ui/`, `react-bootstrap`, `@headlessui/`, `@radix-ui/`, `@mantine/`, `semantic-ui-react`, `primereact` (excluding the kit itself); `otherUiElements`: JSX elements imported from those.
  - `kitShare = kitElements / (kitElements + styledLookalikes + intrinsicInteractive + otherUiElements)`, `null` when the denominator is 0.
- [ ] **Step 1: Failing tests** on temp projects: one file per category with known counts; a styled import under another local name still counts; kit subpath import counts; empty project → all zeros, `kitShare === null`.
- [ ] **Step 2–4.** **Step 5: Commit** `feat: independent kit usage counter`.

### Task 11: Screenshot and judge

**Files:** Create `src/bench/png.ts`, `src/bench/visual.ts`, `src/bench/judge.ts`; Modify `package.json` (dependency `playwright`); Test `tests/bench/visual.test.ts`, `tests/bench/judge.test.ts`

**Interfaces:**
- `pngSize(file: string): { width: number; height: number }` (reads the IHDR chunk; throws on non-PNG).
- `serveDist(distDir: string): Promise<{ url: string; close(): Promise<void> }>` — in-process static server on a free port with SPA fallback to `index.html`.
- `screenshotTarget(o: { distDir: string; route: string; width: number; height: number; outFile: string }): Promise<void>` — Chromium via Playwright, viewport `width × height`, waits for network idle, full-page screenshot.
- `JUDGE_SCHEMA` (JSON schema for `JudgeResult`, integer scores 1–5, `differences` string array ≤ 15 items) and `runJudge(o: { mockups: string[]; result: string; model: string; workDir: string; run?: typeof runCodex }): Promise<JudgeResult>` — writes the schema to `workDir/judge-schema.json`, calls `buildCodexArgs` with `projectDir: workDir`, images `[...mockups, result]`, `sandbox: "read-only"`, `outputSchema`, and this prompt (exact):
  ```
  The first image(s) are a design mockup; the last image is a screenshot of an implementation.
  Compare them. Score 1-5 each: structure (layout and regions), components (which UI elements are present),
  hierarchy (visual emphasis and order), content (texts and data shown). List concrete differences.
  Answer only with JSON matching the schema.
  ```
  Parses the `-o` file as JSON and validates against the schema; on invalid output throws `JudgeError`.
- [ ] **Step 1: Failing tests:** `pngSize` on a generated 37×21 PNG (write a minimal PNG buffer in the test); `screenshotTarget` against a tiny static `dist` with `/target` rendering a fixed-size div → output PNG width equals requested width (skip with a clear message when Chromium isn't installed: `npx playwright install chromium`); `runJudge` with injected `run` returning valid JSON → parsed; invalid JSON → `JudgeError`; args include every mockup and the result as `-i`.
- [ ] **Step 2–4.** **Step 5: Commit** `feat: bench screenshots and visual judge`.

### Task 12: Template, cells and `bench run`

**Files:** Create `src/bench/prepare.ts`, `src/bench/run.ts`; Modify `src/cli.ts`; Test `tests/bench/prepare.test.ts`, `tests/bench/run.test.ts`

**Interfaces:**
- `buildTemplate(o: { runDir: string; adapterDir: string; kitSource: string; npmrc?: string; installer? }): Promise<string>` — `createPrototype` named `_template` in `runDir` (kitsmith wiring included), then `npm run build` once to warm caches; returns its path.
- `prepareCell(o: { templateDir: string; cellDir: string; condition: Condition; taskDir: string }): { projectDir: string; images: string[]; taskText?: string }` — copies the template except `node_modules`, links `node_modules` back to the template (`junction` on win32, `dir` symlink elsewhere), copies mockups to `cellDir/inputs/`. Condition A: remove the kitsmith block (between `<!-- kitsmith:start -->` and `<!-- kitsmith:end -->`) from `AGENTS.md` while keeping the "Prototype layout" section, delete `.mcp.json`, `CLAUDE.md`, `.kitsmith/`. Condition B: keep everything.
- `runBench(o: { benchDir: string; runId?: string; deps?: Partial<{ runCodex; runJudge; screenshotTarget; installer; preflight; probe }> }): Promise<{ runId: string; results: CellResult[] }>`:
  1. load config; `codex --version` must succeed else throw `BenchSetupError("Codex CLI not found…")`;
  2. preflight with needles `[kit package, adapter name]`; offenders → `BenchSetupError` listing files;
  3. probe: reuse `<bench-dir>/probe.json` if present, else run it; `authOk === false` → `BenchSetupError("Codex is not logged in…")`; sandbox mode = `sandboxWorks ? "workspace-write" : "none"`;
  4. `runId` default = UTC timestamp `YYYYMMDD-HHmmss`; write `meta.json`; build template once (skip if `_template/node_modules` exists);
  5. for each cell: skip if `result.json` exists; else clear the cell dir, prepare, write `prompt.txt`, run Codex (B passes `serverCommand` from `src/project/init.ts` with `--project <projectDir>`), then `npm run build` (status `build-failed` on failure → skip visuals), `validateProject` + `countUsage` + `parseCodexLog`, screenshot `/target` at the first mockup's size, judge; any thrown error → `status: "error"` with message; always write `result.json`.
  CLI: `kitsmith bench run --bench-dir <dir> [--run-id <id>]`; `BenchSetupError`, `BenchConfigError` join `KNOWN_ERRORS`.
- [ ] **Step 1: Failing tests** (all external steps injected; temp bench dir with mini-kit adapter and one task):
  - A-cell has no `.mcp.json`, no kitsmith block, still has "Prototype layout"; B-cell has them; both `node_modules` resolve to the template.
  - Codex missing → `BenchSetupError`, no cell dirs created.
  - Preflight offender → `BenchSetupError` naming the file.
  - Build fails → `status "build-failed"`, no screenshot/judge calls, next cell still runs.
  - Resume: second `runBench` with the same `runId` skips cells with `result.json`; a cell dir without it is cleared and re-run.
  - Injected Codex for B receives args containing `mcp_servers.kitsmith`; for A it does not.
- [ ] **Step 2–4.** **Step 5: Commit** `feat: bench run orchestration`.

### Task 13: Blind report

**Files:** Create `src/bench/report.ts`; Modify `src/cli.ts`; Test `tests/bench/report.test.ts`

**Interfaces:**
- `writeReport(o: { benchDir: string; runId: string }): { reportFile: string; aggregateFile: string; keyFile: string }`:
  - `key.json`: cell id → random 6-char blind id (stable: created once, reused).
  - `report.html`: one card per cell, ordered by blind id: mockup(s) and result screenshot side by side (relative paths), status, build, validate counts, usage counts, judge scores and differences; no condition, model or cell id visible anywhere in the page (including attributes and file names — images are referenced through copies named `<blind>-mockup-N.png`, `<blind>-result.png` in `report-assets/`). Each card has 1–5 inputs for the four rubric criteria plus a note; values persist in `localStorage` and an "Export scores" button downloads `scores.json` (`{ [blindId]: { structure, components, hierarchy, content, note } }`).
  - `aggregate.html` + `summary.csv`: per condition × model — cells, status counts, build pass rate, mean kitShare, sums of lookalikes/intrinsic/other-UI, mean detector findings, mean judge scores, mean tokens, mean duration; if `scores.json` exists in the run dir, mean human scores too.
  CLI: `kitsmith bench report --bench-dir <dir> --run-id <id>`.
- [ ] **Step 1: Failing tests:** report HTML contains every blind id and none of `"A"`-condition markers, model names or cell ids (search the HTML for each cell id and model string → absent); key reused on second call; aggregate rows match hand-computed means for three fake results; `scores.json` present → human means column filled.
- [ ] **Step 2–4.** **Step 5: Commit** `feat: blind bench report`.

### Task 14: Private kit adapter and bench dir (private folder, NOT this repo)

**Files (all under the private folder the controller names, e.g. `C:\work\kitsmith-private\`; `git init` there, no remote):**
- `adapters/<kit>/kit.config.ts`, `descriptions.yaml`, `synonyms.yaml`, `detector-rules.ts`, `rules-fixtures/{pos,neg}/*.tsx`, `recipes/*.md`, `guidelines/*.md`, `sandbox/src/kit/Provider.tsx`, `sandbox/src/styled.d.ts`, `sandbox/src/pages/Home.tsx`
- `bench/bench.config.json`, `bench/tasks/README.md` (how to add a task: folder with `mockup.png`, optional `task.md`)
- `tests/adapter.test.ts` (vitest, run with kitsmith's vitest via `npx vitest --root <private folder>` or a minimal local `package.json` depending on kitsmith by `file:`)

The controller supplies: kit source path, package name, provider setup, peer dependency versions, and where the author's reference notes live. Content:
- config: `typesEntry` at the kit's built declarations; `sandbox.dependencies` = kit (overridden by `kitSource` at run time) + its peers.
- descriptions + categories for every indexed component, from stories/docs/reference notes; synonyms RU/EN for the 30+ most used components.
- detector rules using `styledTarget`: `styled.<tag>` lookalikes for tags the kit covers (button, input, select, textarea, table, dialog, a-as-button), and raw intrinsic elements of the same set; message names the kit component. ≥1 positive and ≥1 negative fixture per rule; negatives include `styled(KitComponent)` and layout `styled.div` without control semantics.
- sandbox overlay: required providers in `Provider.tsx`, theme typing in `styled.d.ts`, `Home.tsx` listing routes using kit components only.
- recipes/guidelines: 2–4 short ones from the author's usual page patterns (list page, form, details) and error/loading feedback using the kit's notification and loading components.

- [ ] **Step 1: Failing test** `adapter indexes the kit`: `buildIndex` over a prototype created with `kitSource` = local kit → ≥ 30 components, every component has a category; each rule fires on its positives and never on negatives.
- [ ] **Step 2–4.** FAIL → write adapter → PASS. Also `kitsmith new demo --adapter <adapter> --kit-source <kit> --dir <tmp>` builds and `kitsmith validate` on it exits 0.
- [ ] **Step 5: Commit in the private repo only.** Run `git -C C:/work/kitsmith status` and confirm nothing new there.

### Task 15: End-to-end smoke and docs

**Files:** Modify `README.md` (section "Benchmark harness"); no private material.

- [ ] **Step 1:** `npm run build`; `npx playwright install chromium`.
- [ ] **Step 2: Probe** on the private bench dir with the pilot's first model: `node dist/cli.js bench probe --bench-dir <private>/bench --model <m>`; record the four flags.
- [ ] **Step 3: One-cell smoke on antd** (public): temp bench dir with the antd adapter, one task whose mockup is a screenshot of the antd sandbox Home (generate it with `screenshotTarget` from a freshly built prototype), conditions `["B"]`, repetitions 1 → `bench run` finishes with a `result.json` whose status is `ok` or `build-failed`, and `bench report` writes the three files. Delete the temp dir afterwards.
- [ ] **Step 4: README section:** what the harness does, config fields, bench dir layout, commands (`probe`, `run`, `report`), conditions A/B, the preflight rule about global Codex skills, blind review flow. Generic wording only.
- [ ] **Step 5: Commit** `docs: benchmark harness`.
