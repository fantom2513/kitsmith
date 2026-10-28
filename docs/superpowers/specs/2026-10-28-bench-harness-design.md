# kitsmith bench — first-run harness design

Date: 2026-10-28
Status: draft, awaiting approval

## 1. Intent

Run the first real measurements of kitsmith on a private, project-specific
React UI kit that models do not know, and see whether kitsmith reduces
hand-rolled duplicates of kit components and API mistakes while producing
screens that match a mockup.

The author will provide tasks as screenshots of design mockups. Runs are
executed unattended through `codex exec`; the harness prepares each run,
drives the agent, evaluates the result (code and visuals) and builds a
report. Frontier models first; local models later through Codex's `--oss`
provider.

Context: `docs/goals-and-benchmarks.md` (goals, conditions, metrics). This
document covers only what is needed for the first pilot.

## 2. Scope

Three pieces:

1. **Harness** (`kitsmith bench`, public, kit-agnostic): prepare → run →
   evaluate → report.
2. **Private kit adapter**: built for the author's kit, stored outside this
   repository (see §7). Only its generic requirements are written here.
3. **Core changes** needed by 1 and 2 (see §8).

Non-goals: pixel-diff pass/fail; Figma MCP or other structured design input;
design-quality rules (spacing etc.); local models in the first pilot;
automated statistics beyond simple aggregates.

Anti-goals (failure even if it "works"):
- Runs contaminated by the user's global Codex setup (global `AGENTS.md`,
  user skills — one of them is about the private kit) — condition A would no
  longer mean "no kitsmith".
- Any private kit name, code, screenshot or result entering this repository.
- The visual judge or the human reviewer seeing which condition produced a
  screen.

## 3. Conditions

| | Kit installed in the project | kitsmith MCP + kitsmith `AGENTS.md` block |
|---|---|---|
| A — baseline | yes | no |
| B — kitsmith | yes | yes |

Both conditions get the same prompt, the same images, the same project
template with the kit and its providers already set up, the same model and
budget. Condition C (same knowledge as plain files) is out of the first
pilot.

## 4. Inputs

```
<bench-dir>/
  bench.config.json
  tasks/<task-id>/
    mockup.png            # one or more images: mockup*.png
    task.md               # optional short text from the author
```

`bench.config.json` (field names are the builder's call):
- `adapter`: path to the kit adapter;
- `kitPackage`: how the kit gets into prototypes — a local tarball
  (`npm pack` of the kit) installed as a `file:` dependency, so runs need no
  private registry access;
- `tasks`: task ids (default: all in `tasks/`);
- `conditions`: `["A", "B"]`;
- `models`: list of Codex model ids;
- `repetitions`: per task × condition × model;
- `timeoutMinutes` per run;
- `viewport`: default width; height follows the mockup.

Task text is optional (assistant's call): when absent the prompt relies on
the image alone.

## 5. Run pipeline

For each task × condition × model × repetition, sequentially:

1. **Prepare.** Create `runs/<run-id>/<task>-<cond>-<model>-<rep>/` with a
   fresh prototype (`kitsmith new` machinery), dependencies installed before
   the agent starts (the agent's sandbox has no network). Condition B adds the
   kitsmith wiring; condition A gets none (no `AGENTS.md` kitsmith block, no
   MCP).
2. **Isolate Codex.** A fresh temporary `CODEX_HOME` per run containing only
   the auth file copied from the user's Codex home, and no `AGENTS.md`, skills,
   rules or user config. The temp home is deleted after the run. Condition B's
   MCP server is passed with `-c mcp_servers.kitsmith.*` overrides.
3. **Run the agent.** `codex exec --json -C <project> -s workspace-write -m
   <model> -i <mockup images> -o <last-message file> --skip-git-repo-check
   "<prompt>"` with a timeout. Exact flags for unattended approval are the
   builder's call; the run must never wait for a human. Raw JSONL events and
   the final message are saved in the run dir.
4. **Evaluate code** (outside the agent):
   - install-free build (`tsc -b && vite build`): pass/fail + errors;
   - `kitsmith validate` with machine-readable output: type findings,
     detector findings, completeness;
   - **independent counter** (does not reuse the detector): JSX elements whose
     component is imported from the kit; intrinsic interactive elements
     (`button`, `input`, `select`, `textarea`, `table`, `dialog`, `a` with
     handlers); styled-components wrappers (`styled.<tag>`, `styled(X)`);
     imports from other UI libraries;
   - agent log: kitsmith tool calls (name, count, response size), total token
     usage if the log provides it, duration, exit status.
5. **Evaluate visuals.**
   - Serve the built app and screenshot route `/target` with Playwright
     (Chromium) at the mockup's width, full page.
   - **Judge:** a separate isolated `codex exec` with both images
     (mockup, result), a fixed rubric and `--output-schema`, never told the
     condition. Output: 1–5 scores for layout structure, set of blocks and
     components, visual hierarchy, content/text, plus a list of concrete
     differences. Advisory only.
6. **Write `result.json`** with everything above.

Prompt (same for A and B; wording is the builder's call within these
points): build the screen from the attached mockup in this project; use the
installed kit `<package name>`; register it at route `/target` in
`src/routes.tsx`; mock data is fine; finish when it builds. The kit package
name comes from the adapter config.

## 6. Report

`kitsmith bench report <run-id>`:
- `report.html`: one card per run with mockup and result side by side,
  judge scores and differences, build/validate/counter numbers. Runs are
  labelled with blind ids; the condition key is stored in a separate file and
  shown only in the aggregate section, which the reviewer opens after
  scoring.
- A place for the human score per run (stored in a JSON file next to the
  report; mechanism is the builder's call).
- Aggregates per condition × model: build pass rate, kit-component share,
  hand-rolled counts, detector findings, judge scores, tokens, time.

## 7. Private kit adapter (requirements only)

Stored in a private local folder outside this repository (assistant's call:
`C:\work\kitsmith-private\`, local git, no remote), next to bench dirs and
run results.

It needs:
- config pointing at the kit's built type declarations;
- descriptions and categories for every indexed component (sources: the
  kit's stories, docs and the author's existing reference notes);
- synonyms in Russian and English;
- detector rules for the kit's real failure mode: styled-components
  lookalikes of kit components and raw intrinsic elements where the kit has
  a component;
- sandbox overlay with the kit's required providers and theme typing;
- recipes/guidelines describing the author's usual page patterns (brief).

## 8. Core changes required

- **Extractor robustness:** index a kit whose entry re-exports barrels
  (`export * from './components'`) and whose components are typed through
  styled-components; verify on the private kit before the first run.
- **Detector helpers for styled-components:** helpers to recognise
  `styled.<tag>` / `styled(Component)` tagged templates so adapters can
  write lookalike rules.
- **Prototype creation with a local kit package:** `kitsmith new` (or the
  harness) can replace the adapter's dependency spec with a local tarball and
  install without network access to private registries.
- **Machine-readable validate:** `kitsmith validate --json`.
- **No secrets in run dirs** other than the temporary `CODEX_HOME`, which is
  deleted after each run.

## 9. Constraints

- Windows first (author's machine), POSIX-safe paths.
- Runs are sequential (one agent at a time).
- Public repo contains only generic harness code and docs; all private
  material lives in the private folder.
- No network for the agent during runs; preparation installs dependencies
  beforehand.

## 10. Decisions settled after the builder check

- **Adapter is in scope and the kit is available.** The private kit's
  sources, built type declarations and stories are on the author's machine;
  the adapter is authored from them in the private folder. Repository tests
  use a stand-in: the mini-kit fixture extended with barrel re-exports and a
  styled-components-typed component. *(from conversation)*
- **Condition A sees whatever a normal project has:** the installed package
  as shipped (types, any bundled docs) and any kit files the agent can read on
  disk. Nothing is stripped. This matches "current way" in
  `goals-and-benchmarks.md`. *(from the goals doc)*
- **Codex sandbox on Windows** *(assistant's call)*: the harness starts with
  a probe run (`workspace-write`, trivial task that tries a network request
  and a write outside the project). If the sandbox works, runs use it. If
  not, runs fall back to `danger-full-access`, and `result.json` records
  `sandbox: "none"` so the lack of network/write isolation is visible. Other
  UI libraries the agent might install are caught by the counter's
  "imports from other UI libraries".
- **Codex auth** *(assistant's call)*: the probe also checks that a fresh
  `CODEX_HOME` with only the copied auth file works. Fallback: an API key
  from an environment variable. Changes to auth tokens inside the temp home
  are discarded with it.
- **Dependencies** *(assistant's call)*: the kit's runtime dependencies are
  public npm packages, so preparation may use the public registry; only the
  kit itself comes from the local tarball. A template project is installed
  once per bench run and copied per run cell, so runs are fast and identical.
- **Counting definitions** *(assistant's call)*:
  - kit use = JSX elements whose component is imported from the kit
    package;
  - `styled(KitComponent)` = kit use with restyling, counted separately;
  - lookalikes = `styled.<tag>` and raw intrinsic interactive elements;
  - kit share = kit use ÷ (kit use + lookalikes + other-UI-library
    elements); both raw counts are reported next to the share.
- **Budget** *(assistant's call)*: the per-run timeout is the only budget in
  the pilot; token usage is recorded, not capped.
- **Resume** *(assistant's call)*: `bench run <run-id>` skips cells that
  already have a `result.json`, so a failed or interrupted run can be
  continued.
- **Locations** *(assistant's call)*: bench dirs and runs live in the private
  folder; the CLI takes `--bench-dir`.

## 11. Open questions

- Number of tasks, repetitions and which frontier models for the pilot.
- Whether the human score uses the same rubric as the judge.
