# Kitsmith delivery milestones

Date: 2026-11-05
Status: proposed delivery baseline for review; no implementation authorized by this file alone.

Planning review: independent builder check completed on 2026-11-05 against this roadmap and the M1 plan. No blocking questions or contradictions were found. This checks planning completeness; it is not implementation verification or user acceptance.

## Intent and evidence

Deliver a complete first workflow for a person using a coding agent with an unfamiliar private React UI kit. The person should be able to connect Kitsmith, request a screen, view a working prototype, and receive useful validation without ongoing assistance. A participant has been found; participant testing starts only after the working workflow is complete. Internal engineering tests, smoke runs, and benchmark development happen before that point.

Repository snapshot: `main` at `911136c`, three local documentation commits ahead of the local `origin/main` tracking reference. No remote freshness is implied. `docs/goals-and-benchmarks.md` is an existing untracked local document and must be preserved. The last recorded 108-test result is historical, not a new verification.

Sources, in precedence order for scope:

- The current conversation: preserve the old critical work, implement by milestones, finish the tool before participant testing.
- `docs/goals-and-benchmarks.md`: private-kit knowledge, minimal preparation, installed-kit and knowledge-only operation; design quality is a separate track.
- `docs/superpowers/plans/2026-10-28-bench-harness.md`: the original 15 implementation tasks, including core support and the private adapter.
- `docs/superpowers/specs/2026-10-28-bench-harness-design.md`: original pilot design; its draft status and historical Codex CLI assumptions are preserved rather than silently treated as verified current behavior.
- `docs/superpowers/specs/2026-10-26-kitsmith-design.md`: v1 architecture and future directions.

## Approaches and selected direction

1. Finish the original 15 tasks unchanged, then address product delivery. This preserves useful detail but defers the knowledge-only requirement and leaves setup undefined.
2. Replace the old plan with a product-first rewrite. This makes delivery visible but risks losing the concrete private-kit prerequisites and independent evaluation design.
3. Preserve and regroup the old tasks, then explicitly add autonomous knowledge and delivery milestones. This is the direction accepted in conversation. It retains technical prerequisites and separates actual completion from future work.

This document makes the regrouping concrete. The exact implementation of new subsystems still requires its own approved design and plan; this roadmap does not invent settled choices where none exist.

## Scope and constraints

- Retain TypeScript/Node, the existing adapter boundary, CLI/MCP, and React prototype workflow. Node requirement remains `>=22` unless a later approved design changes it.
- Core code remains kit-agnostic; preserve `tests/core-is-kit-agnostic.test.ts`.
- Windows is the primary acceptance platform; use `path` APIs and portable stored paths.
- Private package identity, sources, registry addresses, adapters, screenshots, and experiment results stay outside the public repository. Never copy auth files or registry credentials into generated projects or run artifacts.
- Use the existing Codex login for internal benchmarks. A new API key or copied auth is not a prerequisite.
- Do not push, merge, publish, deploy, or modify global user settings as an implicit milestone step.
- Preserve unrelated local work. Use a separate branch/worktree at implementation time; inspect the actual current state before choosing a base.
- New code, repository planning documents, identifiers, commits, and PR text are English; conversation is Russian. No assistant authorship or Co-Authored-By trailers.
- M2 uses two documented Figma components as private knowledge sources. Automated Figma integration, design improvement, a second public kit, local-model support and broad statistical claims remain future work.

## Complexity and estimation

Scores are relative technical complexity, not elapsed time or a promise of delivery dates:

- 1/5: isolated behavior with existing contracts and low uncertainty.
- 2/5: several local changes with established tests.
- 3/5: cross-module behavior, compatibility or AST/type-system edge cases.
- 4/5: external integration, real private dependencies, or process/platform behavior.
- 5/5: a new subsystem or cross-environment guarantees with unresolved design decisions.

Each milestone's implementation chat must reassess complexity after its preflight, state changed assumptions, and estimate its task count and verification effort. A score is not a percentage complete. External blockers are listed separately and cannot be hidden inside an estimate.

## Dependency order and old-task coverage

Updated 2026-11-27. Product delivery follows M1 -> M2 -> M5 -> M6 -> participant testing. The measurement track follows M2 -> M3 -> M4. M6 requires a reproducible internal rehearsal. The full A/B run has its own acceptance criteria in M4.

### Delivery backlog as of 2026-11-27

- Next up — M1 (3/5). Four tasks have an [implementation plan](../plans/2026-11-05-m1-core-readiness.md). Completion evidence is pending.
- Queued — M2 (4/5). Start from the accepted M1 revision. Follow the [private adapter and CLI/MCP plan](../plans/2026-11-27-m2-private-adapter-and-lookup.md). Private materials can be identified in advance.
- Product priority after M2 — M5 (5/5), then M6 (4/5). Settle declaration-sharing rights and the build/preview environment in M5 design. Schedule the participant after M6 acceptance.
- Measurement track after M2 — M3 (4/5), then M4 (5/5). Use the M2 traces to prioritize instrumentation. Keep the original benchmark tasks and their independent acceptance checks.
- Conditional research — Code Mode. Open a prototype task only if M2 records a persistent composition bottleneck after the bounded lookup experiment.

### Checking how the agent discovers kit knowledge

For the M2 host smoke, start a fresh session with the normal project setup. Ask for a screen using the language of the task, without naming a tool. Record host/model versions, discovered tools where observable, the first knowledge lookup, the selected component and props, validation findings, and whether the screen builds and renders. If the agent misses the kit, repeat with an explicit tool hint to distinguish discovery from retrieval or API errors.

For M5, use the same versioned knowledge in the existing MCP interface and in readable files. During internal evaluation, compare these paths on the same task, model, runtime access and validation setup. Record task correctness, knowledge consumed, latency and manual intervention. This small comparison informs the supported setup. Larger experiments belong to M3/M4.

The [MCP roadmap](https://blog.modelcontextprotocol.io/posts/mcp-roadmap/) describes progressive discovery as ongoing work. [OpenAI tool search](https://developers.openai.com/api/docs/guides/tools-tool-search) documents host-dependent deferred loading. [Anthropic's engineering example](https://www.anthropic.com/research/code-execution-with-mcp) illustrates filtering intermediate results in code. Verify the selected host's behavior before adopting a new interface.

- M1 preserves original Tasks 1-4.
- M2 preserves original Task 14, moved earlier because it validates the real-kit assumptions.
- M3 preserves original Tasks 5-9.
- M4 preserves original Tasks 10-13 and 15.
- M5 adds the autonomous knowledge requirement already recorded in the goals document.
- M6 adds a complete supported user setup, visible prototype, recovery instructions, and release-readiness evidence.

All 15 old tasks have an owner. Milestones are sequential review units; they do not require every task to be implemented in one unreviewable commit or PR. Their detailed plans should split independently reviewable changes.

## M1 — Core support for a real private kit

Complexity: **3/5**, medium uncertainty. Input: current public repository only; no private files needed. Original Tasks: **1-4**.

Deliverables:

- Verify nested barrel re-exports and styled-components declaration extraction with a public stand-in fixture. Preserve required/optional union props, inherited HTML attributes, and exclusion of non-component constants. Modify extraction only where tests demonstrate a gap.
- Add `RuleHelpers.styledTarget` for intrinsic tags, imported kit components, aliases, and `.attrs()`; distinguish kit restyling from possible hand-rolled controls.
- Add `validate --json` with the existing report shape and exit semantics: 0 clean/complete, 1 findings, 2 incomplete/no findings. Keep readable output by default.
- Add `new --kit-source` and `--npmrc`: local built folder, tarball, or version spec, with only the kit dependency overridden. Forward the user config path to npm without copying its contents.
- Preserve prototype failure handling, MCP setup, unrelated dependencies, and paths containing spaces.

Boundary: extraction, helper, validation serialization, and prototype inputs; no private adapter, bench, knowledge bundle, or participant testing.

Acceptance: task-level RED/GREEN evidence; full `npm test`, `npm run typecheck`, `npm run build`; compiled CLI behavior for new flags; independent code review with findings resolved. No untested claim that the real private kit is supported yet.

Plan: `docs/superpowers/plans/2026-11-05-m1-core-readiness.md`.

## M2 — Private adapter and working prototype

Complexity: **4/5**, high uncertainty from real declarations and runtime setup. Depends on M1. Original Task: **14**.

Preflight inputs, provided or located privately: actual kit source/build, package entry, stories/reference notes, providers, theme requirements, compatible peers, and an approved private output directory. Historical availability is not proof the files still exist. If inputs are unavailable, identify the exact blocker; do not substitute invented kit APIs.

Deliverables in a private workspace:

- Adapter config and indexing against real built declarations.
- Descriptions/categories for every indexed component and RU/EN synonyms for at least the original target of 30 commonly used components, provided the kit contains that many. Any smaller target requires an explicit scope decision.
- Rules for kit-covered intrinsic/styled controls, with positive and negative fixtures; negatives include `styled(KitComponent)` and ordinary layout containers.
- Runtime providers, theme declarations, sandbox Home, and 2-4 recipes for real page patterns and loading/error feedback.
- A local-source prototype that builds, validates, and renders in a browser, plus an internal MCP-host smoke that obtains real kit knowledge. Record actual tool use and the result, not only config-file existence.

Acceptance: the original >=30 indexed-component criterion, complete categories, rule fixture results, prototype build/validation, visible provider/theme correctness, and an independently reviewed private report. If the kit has fewer components, resolve the criterion before claiming acceptance. Keep the public diff free of private identifiers and artifacts.

Boundary: this establishes the installed-kit workflow. Knowledge-only operation remains M5. Real-kit discoveries may require bounded M1 fixes with regression tests; record them rather than silently reopening M1.

### M2 experiment — one Kitsmith workflow with CLI and MCP

The primary acceptance run uses both interfaces. The CLI prepares the prototype and starts the MCP server through `kitsmith serve`. The agent looks up component knowledge through MCP. The CLI can validate the files the agent produced. Both entry points use the same adapter and core services. Record one successful end-to-end run on the component-pair task with this setup.

Run this internal comparison alongside the original Task 14 acceptance checks. Complexity stays 4/5. The private inputs are links to the component sets and their documentation frames, a matching kit build and permission to use the material in the private evaluation environment.

1. Choose two similar components whose documented usage rules lead to different decisions. Capture their stable Figma IDs, document revisions or dated snapshots, decision rules, supported states, and one verified example each. Match each to a public React export, props, providers and a working story from the pinned kit build. Store disagreements and unresolved mappings privately. Ask the DS owner to resolve any ambiguity that changes the expected answer before scoring.
2. Write one realistic task in the user's language and seal its rubric before any run. Describe the intent and interaction, leaving component names and tool instructions out of the prompt. State acceptable alternatives and the documented reason for the intended choice. Define observable success through the rendered interaction, relevant state and keyboard behavior, correct export/props and a successful build. Assess those outcomes independently of Kitsmith's detector.
3. Expose thin CLI search/detail commands over the same underlying lookup used by MCP find_component/get_component. Give both access to identical decision rules, examples, IDs, rankings, defaults and validation feedback. Freeze the evidence snapshot and check parity for the same search, detail and missing-name requests. A dump of the cached type index omits adapter knowledge. Include comparable discovery cues through CLI help and MCP descriptions. Verify actual payload visibility in the chosen host.
4. Run the same task with the same model/version, host, template, installed kit, budgets and permissions. Enable only the assigned knowledge interface in each fresh session. Keep build and editing tools equivalent. Check global skills, history, kit source reads and Figma access for alternate routes to the answer. Log bypasses and score such runs separately. A practical initial budget is two independent trials per interface in counterbalanced order. Record actual versions and failures. An explicit-tool-hint retry is diagnostic and has a separate label.
5. Score the anonymized result before inspecting the trace. Then compare discovery, selected component and reason, correctness of interaction, retries, user help, lookup count, returned data volume and elapsed time. Record tokens only where observable with a comparable method, including tool discovery and CLI help. Keep private transcripts outside the public repo. Keep the task as a regression case and reserve a different unseen task for subsequent confirmation.
6. Use the paired lookup trials to diagnose the shared workflow. Wrong or stale guidance calls for a knowledge fix. Discovery failures call for clearer descriptions or help. If agents repeatedly retrieve and discard large intermediate results or need avoidable round trips, first test a bounded multi-component lookup. Persistent composition costs justify trying Cloudflare-style Code Mode as an optional MCP capability over the same core. Record the evidence for adding or deferring that capability. Both CLI and MCP retain their product roles.

Acceptance evidence includes the private source mapping, parity checks, frozen rubric, per-trial outcomes and the decision record. Task-level RED/GREEN applies to new CLI behavior. At the end of M2 conduct independent specification and quality reviews, resolve findings and then release dependent milestones.

Before the first paired run, rebuild the index and fingerprint the declarations, adapter descriptions, synonyms, examples and guidelines. The current cache follows the installed kit version while those inputs can change independently. Verify full types for the two candidates and compile their actual examples. The extractor can shorten long types and the formatter can generate a placeholder example. In the pilot record these as missing evidence until a verified source supplies the detail. Record cold-start time separately for the CLI process and the persistent stdio server.

## M3 — Reproducible benchmark execution foundations

Complexity: **4/5**, high platform/external-CLI uncertainty. Depends on M2. Original Tasks: **5-9**.

Deliverables:

- Validated bench configuration, defaults, unique task/model/repetition/condition cells, and deterministic iteration.
- Codex-home preflight detecting kit knowledge in instructions, skills, and configured MCP; save a file/hash fingerprint. Report offenders without modifying the user's global setup.
- Argument-array process invocation, model/image support, timeout and child cleanup, JSONL/stderr/final-message capture, and per-condition MCP wiring.
- Probe actual login and sandbox behavior on the execution machine; capture sanitized real Codex log fixtures before finalizing the parser.
- Parser for actual observed events, MCP response sizes, available token usage, and errors; unavailable metrics stay unavailable rather than becoming zero.

Acceptance: unit/process tests, real probe evidence, sanitized fixture review, and demonstrable CLI `bench probe`. M3 is a foundation milestone; `bench run/report` are not claimed ready yet.

Required design check: verify current Codex CLI behavior using local installation/help and official docs when needed. The old plan's flag syntax and automatic unrestricted fallback are historical assumptions. Define an explicit failure policy before a run; do not silently replace failed isolation with an unrestricted run. If isolation is absent, the run cannot claim the network-disabled condition.

## M4 — Independent evaluation and end-to-end benchmark

Complexity: **5/5**, high integration uncertainty. Depends on M3. Original Tasks: **10-13, 15**.

Deliverables:

- Independent AST counter for kit use, kit restyling, styled lookalikes, intrinsic controls, and other UI libraries; it must not reuse the Kitsmith detector. Report raw counts and denominators; the share is an indicator, not task correctness.
- Playwright screenshot of `/target`, all supplied mockups, and a separate advisory visual judge with a fixed rubric and no condition/model information.
- `bench run`: shared prepared template, fresh cells, equivalent A/B prompts and dependencies, offline agent execution under the selected policy, build/validate/count/log/screenshot/judge pipeline, timeouts, failure statuses, and resumability.
- `bench report`: blind IDs and assets, separate condition key, human scoring/export, aggregate report and CSV. Hidden condition metadata must not leak through image paths or attributes.
- Public stand-in smoke, private minimal internal pilot, README/config documentation, and evidence of failure/recovery paths.

Acceptance: deterministic fake-process tests plus real single-cell smoke; record agent/build/measurement statuses separately. A harness smoke may correctly record a failed build, but product readiness requires a successful built and rendered prototype. Run a small internal A/B comparison before scaling; the historical 48-run proposal is not an automatic paid execution request. Models, budgets, tasks, and repetitions are fixed before an actual pilot.

Boundary: this is internal engineering evaluation, not testing with the found participant. Baseline A and Kitsmith B both have the kit installed. C and the no-kit experiment must be explicitly designed later; no unsupported improvement claims.

## M5 — Portable knowledge and operation without an installed kit

Complexity: **5/5**, high architectural uncertainty. Depends on M2. This requirement comes from the goals document.

Mandatory design decisions before the detailed implementation plan:

- Confirm which declarations and documentation may be included and shared, including transitive type dependencies.
- Define package manifest/schema, identity/version/compatibility checks, required/optional assets, and prepare/load commands.
- Define local bundle versus hosted delivery and the selected first user host. A local bundle is a candidate, not a previously approved choice.
- Define the declaration-only validation environment, required React/peer declarations, supported module resolution, and what completeness guarantees mean without runtime code.
- Define where the real runtime kit is installed for final build/preview, how code reaches that environment, and what the person receives. Do not promise a runnable local prototype without its runtime dependency.

Deliverables:

- Separate knowledge preparation from serving. Capture index, semantic knowledge, tokens, examples/recipes, and permitted declarations while the kit is available.
- Load and serve a prepared bundle without probing the kit's installed `package.json`, importing its runtime, or silently rebuilding from `node_modules`.
- Type validation against permitted declarations with explicit incomplete/error states for missing dependencies. Preserve installed-kit operation.
- Version/compatibility failure messages, missing/corrupt asset behavior, and documented limitations.

Acceptance: prepare in environment A; use in a clean environment B with no kit runtime, no source-copy fallback, and no network retrieval; prove MCP knowledge and valid/invalid type cases; build and render the result in the separately defined runtime environment. Also exercise installed-kit regressions. Independently review bundle contents and claimed guarantees.

## M6 — Complete supported user workflow and readiness

Complexity: **4/5**, medium/high uncertainty until host and preview decisions are settled. Depends on M5 and an internal rehearsal of the supported workflow.

Deliverables:

- One named supported host and a documented installation/connect path with prerequisites and expected outputs. Do not imply support for every host.
- A complete path from a fresh supported setup through a screen request to a viewable, built prototype; validation findings can be used to fix a deliberately introduced error.
- Diagnostics and recovery for missing kit/bundle, incompatible versions, unavailable MCP, install failure, and validation incompleteness. Preserve existing user MCP entries and instructions on repeated setup.
- User quickstart and engineering troubleshooting instructions that agree with the delivered package and commands.
- Internal clean-environment rehearsal by the project team and a readiness report mapping each promise to evidence. Remaining defects are explicitly categorized; unresolved blockers mean no participant handoff.

Acceptance: complete an agreed realistic task in a fresh supported environment using only the supplied instructions, with no hidden manual repair or undocumented source access. Verify both installed-kit and knowledge-only paths where promised. A prototype must actually build and render; green unit tests and benchmark completion alone are insufficient.

Only after this gate: freeze a version/configuration, prepare consented participant tasks and observation notes, and conduct participant testing. The participant is not required to debug the setup for us.

## Workflow required in every implementation chat

1. Read this roadmap, the milestone's source spec, its implementation plan, applicable repository instructions, current `git status/log`, and relevant code/tests. Check predecessor evidence. Do not infer current readiness from this snapshot.
2. State scope, exclusions, complexity, risks, task count, and unresolved inputs. Distinguish decisions already accepted from proposed implementation calls.
3. Follow `superpowers:brainstorming` for substantive unresolved design, including approaches, a written design, a builder check, and user review. For M2-M6 this document is a milestone brief, not a substitute for a subsystem design.
4. Use `superpowers:writing-plans` to produce an executable plan: exact files, interfaces, meaningful tests, expected commands/results, migration/compatibility handling, and task boundaries. Review the plan before implementation. For M1 the linked plan supplies this detail.
5. Use `superpowers:using-git-worktrees` to isolate implementation. Preserve dirty/untracked work and use an English semantic branch name. Never blindly reset or move unrelated files.
6. Implement natively by default. When the user selects SDD, explicitly set model and reasoning effort on every dispatch. Use Sol/medium for orchestration and reviews, Luna for simple implementation and Terra for other implementation. Keep RED/GREEN and verification per task. Run independent specification and quality reviews once at each logical milestone boundary and resolve findings before dependent work.
7. Use `superpowers:test-driven-development` for behavior changes: meaningful RED -> minimal implementation -> GREEN -> regression check. Use `superpowers:systematic-debugging` for failures. Preserve backward compatibility or document and approve a change.
8. Use `superpowers:requesting-code-review` and resolve review findings; verify corrections. Use `superpowers:verification-before-completion` before claiming completion. Review evidence must name the reviewed revision and scope.
9. Apply `superpowers:finishing-a-development-branch` within current authorization. Local commits may record reviewed changes; do not infer permission to push, merge, publish, or deploy.
10. Write a milestone handoff listing actual branch/revision, completed deliverables, exact verification results, review disposition, known limitations, blockers, and next milestone inputs. Mark a milestone complete only when its acceptance conditions pass. Unavailable external prerequisites mean incomplete/blocked work, not a passing substitute.

Completion evidence should live in `docs/superpowers/reports/YYYY-MM-DD-mN-<topic>.md` for public-only work; private milestone evidence stays in the private workspace, with only a sanitized status pointer here. Do not commit private paths or identifiers. Never turn a planned check into a completed checkbox without evidence.

## Starting another chat

Start one milestone per chat. Pass the roadmap, milestone ID, detailed plan if present, and predecessor completion report. No new chat has been created by this planning work.

First-chat prompt:

```text
Continue Kitsmith with milestone M1 only.
Read docs/superpowers/specs/2026-11-05-delivery-milestones-design.md and
docs/superpowers/plans/2026-11-05-m1-core-readiness.md, then inspect the
current repository state and relevant source/tests.
Follow the milestone workflow, reassess complexity and confirm the plan
still matches the code before implementation. Implement natively unless
I explicitly choose SDD. Preserve old Tasks 1-4 and all acceptance gates.
Do not start M2 or benchmarks, push, merge, or touch private kit files.
Report verified completion with independent review and a handoff.
```

For later chats, replace M1 with the chosen milestone and attach its predecessor report. First create/review that milestone's detailed design and implementation plan; do not execute a high-level brief as if all technical decisions had been made.
