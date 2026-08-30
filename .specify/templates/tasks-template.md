---

description: "Task list template for chapter production"
---

# Tasks: [CHAPTER NAME]

**Input**: Design documents from `/specs/[###-chapter-name]/`

**Prerequisites**: `plan.md` and `spec.md` (required), current `world-state.yaml`, visual master,
`research.md`, `storyboard.md`, `shot-list.md`, and `world-state-delta.yaml` when generated

**Validation**: Narrative, Continuity, Visual, Engagement, and applicable Commercial checks are
MANDATORY. Test and evidence tasks MUST NOT be omitted because constitutional gates are publication
requirements, not optional implementation tests.

**Organization**: Tasks are grouped by production phase. Every task must name an exact output path,
dependency, and objective completion evidence.

## Format: `[ID] [P?] [Gate?] Description`

- **[P]**: Can run in parallel because it touches different artifacts and has no unmet dependency.
- **[NAR]**: Narrative Check evidence.
- **[CON]**: Continuity Check evidence.
- **[VIS]**: Visual Check evidence.
- **[ENG]**: Engagement Check evidence.
- **[COM]**: Commercial Check evidence when applicable.

## Phase 1: Canon Baseline (Blocking)

**Purpose**: Freeze the exact source of truth before writing or generation begins.

- [ ] T001 Record the immutable starting `world-state.yaml` revision in
  `specs/[###-chapter]/validation/source-state.md`
- [ ] T002 [CON] Reconcile the specification with prior published chapters, open mysteries,
  persistent inventory, relationships, threats, and unresolved consequences in
  `specs/[###-chapter]/validation/continuity-baseline.md`
- [ ] T003 [P] [VIS] Register Álex's visual master and persistent-series references in
  `specs/[###-chapter]/asset-register.md`
- [ ] T004 [P] [COM] When applicable, document product facts and disclosure obligations in
  `specs/[###-chapter]/validation/commercial-baseline.md`

**Checkpoint**: No narrative work begins until the starting canon and required references are
complete and free of unexplained conflicts.

## Phase 2: Narrative Design (Blocking)

**Purpose**: Turn constitutional chapter requirements into a production-ready narrative.

- [ ] T005 [NAR] Draft the chapter script in `production/[###-chapter]/source/script.md` with an
  immediate hook, conflict, declared progression, reveal, consequence, and legitimate cliffhanger
- [ ] T006 [CON] Trace every Álex action to observed, communicated, deduced, recorded, or legitimately
  remembered knowledge in `specs/[###-chapter]/validation/knowledge-trace.md`
- [ ] T007 [ENG] Define meaningfully distinct audience options and free-proposal handling in
  `production/[###-chapter]/source/audience-decision.md` without predetermining consequences
- [ ] T008 [CON] Draft the explicit state update in
  `specs/[###-chapter]/world-state-delta.yaml`, including all object, mystery, relationship, threat,
  location, knowledge, and unresolved-consequence changes
- [ ] T009 [NAR] Review solutions, reveals, apparent contradictions, and mystery movement against
  established setup in `specs/[###-chapter]/validation/narrative-review.md`

**Checkpoint**: The script advances a declared axis, preserves canon, and yields a complete state
delta before media production.

## Phase 3: Visual and Audio Preproduction

**Purpose**: Convert the approved script into verifiable shots and reusable references.

- [ ] T010 [VIS] Create `specs/[###-chapter]/storyboard.md` with spatial continuity, stable-room
  rules, city echoes, and the current city's distinct identity
- [ ] T011 [VIS] Create `specs/[###-chapter]/shot-list.md` with reference IDs for Álex, wardrobe,
  backpack, persistent objects, locations, text, lighting, and sound
- [ ] T012 [P] [VIS] Prepare required character, object, location, title, interface, and sound
  reference assets under `production/[###-chapter]/source/`
- [ ] T013 [P] [COM] When applicable, map product placement and disclosure to exact shots in
  `specs/[###-chapter]/shot-list.md`

**Checkpoint**: Every shot is traceable to canon and has enough reference material for consistent
generation.

## Phase 4: Media Production

**Purpose**: Produce and assemble the chapter without treating generative errors as canon.

- [ ] T014 [VIS] Generate or capture planned shots under `production/[###-chapter]/generated/` using
  the registered references and versioned prompts/settings
- [ ] T015 [VIS] Record provenance, model/tool versions, prompts, seeds/settings, and selected takes
  in `specs/[###-chapter]/asset-register.md`
- [ ] T016 Assemble picture, dialogue, sound, titles, interface, captions, and required disclosures
  under `production/[###-chapter]/edit/`
- [ ] T017 Export the review candidate to `production/[###-chapter]/deliverables/review/`

## Phase 5: Mandatory Quality Gates

**Purpose**: Gather evidence from the actual review candidate. A completed task or plan is not gate
evidence.

- [ ] T018 [NAR] Validate story advancement, conflict, state change, exposition, setup/payoff, and
  cliffhanger in `specs/[###-chapter]/validation/narrative-check.md`
- [ ] T019 [CON] Compare the review candidate shot-by-shot with the Constitution, starting World
  State, previous episodes, and proposed delta in
  `specs/[###-chapter]/validation/continuity-check.md`
- [ ] T020 [VIS] Inspect Álex identity, anatomy, clothes, spatial orientation, persistent objects,
  text, architecture, time, color, interface, and sound in
  `specs/[###-chapter]/validation/visual-check.md`
- [ ] T021 [ENG] Validate opening hook, completion rationale, comment rationale, meaningful choice,
  free-proposal path, and next-episode pull in `specs/[###-chapter]/validation/engagement-check.md`
- [ ] T022 [COM] When applicable, validate natural integration, factual representation, and visible
  disclosure in `specs/[###-chapter]/validation/commercial-check.md`
- [ ] T023 Fix every blocking finding in the source/edit artifacts and re-run the affected checks
- [ ] T024 Record each gate as `PASS`, `BLOCK`, `NOT_RUN`, or `UNAVAILABLE` with evidence in
  `specs/[###-chapter]/validation/release-gate.md`

**Checkpoint**: Publication is blocked unless Narrative, Continuity, Visual, Engagement, and every
applicable Commercial gate are `PASS`.

## Phase 6: Publication and Canon Update

**Purpose**: Publish the approved artifact and update dynamic truth without rewriting history.

- [ ] T025 Export the approved master and platform variants to
  `production/[###-chapter]/deliverables/final/`
- [ ] T026 [CON] Apply the approved `world-state-delta.yaml` to `world-state.yaml` only after the
  chapter is approved/published
- [ ] T027 [CON] Verify the resulting World State records the episode/cycle, audience decision,
  inventory, mysteries, relationships, threats, and unresolved consequences
- [ ] T028 Archive final validation evidence, publication metadata, and immutable asset identifiers
  under `specs/[###-chapter]/validation/`

## Dependencies & Execution Order

- Phase 1 blocks all subsequent work.
- Phase 2 depends on the canon baseline and blocks media generation.
- Phase 3 begins after script approval; independent reference preparation tasks may run in parallel.
- Phase 4 depends on the relevant storyboard, shot, and reference tasks.
- Phase 5 runs against the actual review candidate; findings loop back to the affected phase.
- Phase 6 requires all applicable gates to be `PASS`.
- `world-state.yaml` MUST NOT change before publication approval.

## Notes

- `[P]` means separate artifacts with no unmet dependency, not merely multiple available workers.
- Never silently repair canon in `world-state.yaml`; amend the specification, production artifact, or
  Constitution through its governance process.
- Generated defects are production defects unless an explicit, approved narrative decision makes
  them canon.
- Use precise paths and evidence; avoid vague tasks such as “ensure continuity” without a named
  comparison artifact.
