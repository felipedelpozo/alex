# Production Plan: [CHAPTER]

**Branch**: `[###-chapter-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Chapter specification from `/specs/[###-chapter-name]/spec.md` and the current
`world-state.yaml`

**Note**: This template is filled in by the `/speckit-plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract the narrative objective, starting World State, audience decision, primary reveal,
consequence, and production approach from the chapter specification.]

## Narrative Context

**Starting World State revision**: [Path and immutable revision/hash]

**Progression axis**: [Knowledge, inventory, relationships, risk, location, objective, mystery, or
perception of a previous truth]

**Foundational mysteries affected**: [M001-M006 or N/A]

**Persistent objects affected**: [Identifiers or N/A]

**Prior consequences carried forward**: [List]

**Audience decision mechanism**: [Options, free proposal policy, collection window, and decision
record]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Production tools/versions**: [Writing, image, video, audio, editing, and state-management tools or
NEEDS CLARIFICATION]

**Primary Dependencies**: [Visual master, prior chapters, assets, models, services, or NEEDS
CLARIFICATION]

**State storage**: [`world-state.yaml`, asset registry, production metadata, or N/A]

**Validation**: [Narrative, continuity, visual, engagement, commercial, and technical checks]

**Publication platform**: [e.g., TikTok, derived formats, or NEEDS CLARIFICATION]

**Chapter format**: [Duration, aspect ratio, language, captioning, and delivery format]

**Engagement goals**: [Hook timing, completion target, comment prompt, or NEEDS CLARIFICATION]

**Constraints**: [Canon, disclosure, duration, generation limits, schedule, or NEEDS CLARIFICATION]

**Scale/Scope**: [Scenes, shots, characters, locations, variants, and derivative assets]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [ ] **Continuity**: The plan cites the exact starting World State and preserves all published canon,
      prior consequences, persistent objects, and the 317-cycle fact.
- [ ] **Coherent change**: The city has a distinct identity and at least one recognizable echo; no
      mid-scene arbitrary city change or unearned control mechanism is introduced.
- [ ] **Álex boundaries**: Every planned action uses legitimately available knowledge; vulnerability
      and the possibility of adverse consequences remain real.
- [ ] **Audience agency**: Options represent meaningfully different attempts, allow the declared free
      proposal policy, and do not predetermine consequences.
- [ ] **Progression**: The chapter advances at least one declared axis and the city serves narrative,
      character, mystery, decision, or consequence.
- [ ] **State delta**: Every change to knowledge, inventory, relationships, locations, mysteries,
      threats, and unresolved consequences is explicit.
- [ ] **Visual identity**: The plan references Álex's visual master and defines checks for identity,
      anatomy, clothing, space, text, architecture, objects, and time.
- [ ] **Commerce**: If applicable, products function naturally in-world, remain accurate, and include
      the required disclosure.
- [ ] **Quality evidence**: Narrative, Continuity, Visual, Engagement, and applicable Commercial
      checks have named evidence and owners.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Production Artifacts (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this chapter. Delete unused paths and add the actual production artifacts.
-->

```text
world-state.yaml
canon/
├── alex-visual-master/
├── locations/
└── inventory/

specs/[###-chapter]/
├── spec.md
├── plan.md
├── research.md
├── storyboard.md
├── shot-list.md
├── asset-register.md
├── world-state-delta.yaml
├── validation/
└── tasks.md

production/[###-chapter]/
├── source/
├── generated/
├── edit/
└── deliverables/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., canon contradiction] | [specific narrative necessity] | [why a compatible reveal is insufficient] |
| [e.g., identity exception] | [specific narrative necessity] | [why the visual master can no longer apply] |
