# M2 Private Adapter and CLI/MCP Implementation Plan

> Use superpowers:executing-plans for native execution or superpowers:subagent-driven-development when the user selects SDD. Track work with the checkboxes below.

**Goal:** Deliver a working private-kit prototype and determine whether agent lookup traces justify a Code Mode experiment.

**Architecture:** A private adapter supplies knowledge to the existing local server and CLI. Share the lookup implementation and snapshot. The primary acceptance path uses the CLI for project setup and validation and MCP for agent lookup.

**Tech stack:** TypeScript, Node >=22, existing MCP SDK, Commander, Vitest and the kit's actual React runtime.

**Spec:** [M2 acceptance and experiment protocol](../specs/2026-11-05-delivery-milestones-design.md). The [original Task 14](2026-10-28-bench-harness.md) supplies adapter coverage and fixture requirements.

## Global constraints

### Design and backlog skills

Use Matt Pocock's `codebase-design` for the shared lookup contract in task 2. Test the public CLI and MCP entry points against one fixture, including ranking, detail and missing-name recovery. Use `to-tickets` to turn the accepted plan into end-to-end backlog items with explicit dependencies. Candidate slices are (1) a documented pair accessible through MCP in the private prototype, (2) equivalent CLI lookups over the same pair, and (3) blind task evaluation and the Code Mode decision after both paths work. Keep the original adapter coverage criteria for milestone acceptance.

For unresolved product or domain decisions use `grill-with-docs`; it incorporates `domain-modeling`. Capture settled decisions in the existing milestone spec. Use Superpowers `writing-plans` for implementation details and the project's task-level TDD and milestone-level review workflow.

Depends on accepted M1. Complexity 4/5. Keep private names, mappings, screenshots, kit installation details and run traces in the private workspace. Use public fixtures for generic CLI and MCP changes. Recheck the actual CLI, SDK and M1 handoff before implementing.

## Review focus

Verify five failure modes across the tasks below: stale mappings after a documentation update, different information returned by the two interfaces, accidental disclosure of the expected answer through global instructions, a passing build with incorrect interaction, and premature conclusions from mixed trials.

## 1. Establish the private adapter and frozen evidence

- [ ] Obtain the actual kit build, stories, provider/peer requirements and two similar component sets with documentation frames. Pin the kit version, Figma revisions and adapter inputs. Record unresolved mappings in the private workspace.
- [ ] Follow original Task 14 in the private adapter directory. Write failing indexing and positive/negative rule fixture tests, implement adapter metadata, synonyms, rules, providers, theme and recipes, and rerun the tests. Record coverage against the original target of at least 30 indexed components and verify categories.
- [ ] For the chosen pair, map the deciding design rule to the source frame and each actual export to its declaration and working story. Compile both examples. Rebuild the index before freezing the snapshot and verify the rule visible through lookup matches the source revision.

## 2. Supply equivalent lookup operations

- [ ] Start with public command tests in `tests/cli.test.ts` and parity assertions alongside `tests/server/server.test.ts`. Proposed commands are `kitsmith search <intent>` and `kitsmith describe <name>` with the existing project/adapter options. A known intent must return the same ordered candidates, a known name the same props, guidance and example, and a miss the same recovery suggestions as MCP.
- [ ] Run `npx vitest run tests/cli.test.ts tests/server/server.test.ts` and record the failing CLI cases. Implement the commands in `src/cli.ts`. Reuse `src/search/components.ts` and the formatters in `src/server/format.ts`. Extract the current detail lookup from `src/server/server.ts` into a shared function if needed. Bind both interfaces to the same behavior. Preserve existing MCP names and output.
- [ ] Repeat the tests and verify both compiled entry points on a public fixture. Check that CLI help and MCP descriptions allow a new agent to discover the lookup without revealing the correct component. Confirm private adapter data stays outside the public diff.

## 3. Accept the combined workflow

- [ ] In a fresh private project run `kitsmith new` with the real adapter and chosen kit source. Connect the selected host via `kitsmith serve`. Ask for a screen using the task language. Observe real MCP lookup, then run CLI validation and the prototype build and open the resulting route.
- [ ] Check the documented interaction, relevant state and keyboard behavior against a rubric written before the run. Record build, render, validation completeness and manual interventions separately. A blocked lookup or broken interaction keeps this task open.

## 4. Compare lookup paths on one task

- [ ] Freeze the prompt and rubric before the combined run. Keep the grader's copy private. Prepare fresh paired sessions as specified in the roadmap. Keep the same model, snapshot, environment and validation route. Isolate the assigned knowledge interface only for these diagnostic trials.
- [ ] Start with two trials per interface, counterbalance the order, and capture privately which evidence actually reached the agent. Mark alternate source reads, explicit hints, retries and unavailable measurements. Separate process startup from lookup cost.
- [ ] Grade the result before examining the trace. Record correctness, help needed, elapsed time and comparable payload sizes. Reconcile a mismatch against the frozen source, parity tests and actual tool choice.

## 5. Record the decision and close the milestone

- [ ] If the traces support a content or discovery fix, record it with a regression case. If composition repeatedly costs time or context, try a bounded multi-component lookup first. Persistent costs justify a separately scoped read-only Code Mode spike. Mixed evidence leads to a repeat or a new task. Record which outcome occurred and why.
- [ ] Run `npm test`, `npm run typecheck` and `npm run build` on the public revision, plus the private adapter checks and prototype smoke. At the milestone boundary run independent spec and quality reviews and resolve findings. Keep the full evidence private and provide a sanitized handoff with revisions, results, limitations and M5/M3 inputs.
