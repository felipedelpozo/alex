# Chapter Specification: [CHAPTER NAME]

**Feature Branch**: `[###-chapter-name]`

**Created**: [DATE]

**Status**: Draft

**Input**: User description: "$ARGUMENTS"

## Starting State *(mandatory)*

<!-- Cite the exact world-state.yaml revision used as the source of truth. -->

- **Current episode/cycle**: [Value]
- **Álex location and condition**: [Value]
- **Knowledge available to Álex**: [Observed, communicated, reasonably deduced, recorded, or
  legitimately remembered facts only]
- **Inventory and relevant locations**: [Value]
- **Relationships and active threats**: [Value]
- **Previous audience decision**: [Value]
- **Unresolved consequences**: [Value]

## Narrative Objective *(mandatory)*

[Describe what this episode must achieve for the story and character.]

**Progression axis**: [At least one of: knowledge, inventory, relationships, risk, location,
objective, mystery, or perception of a previous truth]

**Immediate hook**: [Anomaly, danger, question, reveal, or extraordinary image in the opening]

## Audience Scenario & Testing *(mandatory)*

### Audience Decision - [Brief Title] (Priority: P1)

[Describe what the audience determines Álex will attempt. Do not pre-decide the consequence.]

**Why this matters**: [Explain the narrative value and why the options differ meaningfully]

**Independent Test**: [Explain how to verify that the chosen attempt changes the resulting story
without granting the audience authority over consequences]

**Acceptance Scenarios**:

1. **Given** [starting state], **When** the audience selects [option], **Then** [Álex attempts the
   selected action and the consequence follows established canon]
2. **Given** [supported free proposal], **When** it is constitution-compatible and selected,
   **Then** [it can replace the official options without breaking continuity]

### Decision Options

- **A**: [Meaningfully distinct attempt]
- **B**: [Meaningfully distinct attempt]
- **C**: [Meaningfully distinct attempt]
- **Free proposal policy**: [Support threshold and editorial integration rule]

## Required Events *(mandatory)*

- **RE-001**: [Event that must occur]

## Optional Events

- **OE-001**: [Event that may occur only if it improves the chapter and preserves continuity]

## Reveal *(mandatory)*

- **RV-001**: [New information obtained by Álex and/or the audience]
- **Knowledge boundary**: [How Álex legitimately learns or deduces it]
- **Mystery impact**: [M001-M006 or another registered mystery; explain any new deeper question]

## Consequence *(mandatory)*

- **CO-001**: [Persistent change caused by the episode]
- **Decision trace**: [How the audience attempt affects the result]
- **Future impact**: [Relationship, inventory, knowledge, enemy, or discarded possibility affected]

## Cliffhanger *(mandatory)*

[Describe the story-derived reason to consume the next chapter; do not use an arbitrary cut.]

## Must Not Resolve *(mandatory)*

- [Mystery or rule this chapter cannot resolve or redefine]

## Continuity Requirements *(mandatory)*

- **Canon echoes**: [Recognizable places, symbols, people, names, or anomalies connecting this city]
- **Stable room rules**: [Persistence rules and any previously established exception]
- **Álex identity**: [Face, hair, apparent age, build, primary wardrobe, backpack, and voice]
- **Established objects**: [Location, state, ownership, and allowed use]
- **Prior episode consequences**: [Elements that must remain visible or actionable]
- **No-retcon constraints**: [Published facts that cannot be contradicted]

### Edge Cases

- What happens if the audience result is tied, manipulated, unavailable, or dominated by a free
  proposal?
- What happens if a selected attempt is impossible under the current World State?
- How is an apparent canon contradiction recorded without treating it as an accidental retcon?
- What happens if generated media changes Álex, an object, text, architecture, or spatial continuity?

## Requirements *(mandatory)*

### Narrative Requirements

- **NR-001**: The chapter MUST advance at least one declared progression axis.
- **NR-002**: The city MUST serve the story, character, mystery, decision, or consequence.
- **NR-003**: Álex MUST act only on legitimately available knowledge and MUST remain vulnerable to
  error and adverse consequences.
- **NR-004**: The chapter MUST preserve the six foundational mysteries unless an approved
  constitutional evolution explicitly permits a change.
- **NR-005**: Important solutions SHOULD use previously established elements; any exception MUST be
  justified.

### Visual Requirements

- **VR-001**: Generated media MUST preserve Álex's master identity reference.
- **VR-002**: Visual review MUST verify anatomy, clothes, spatial orientation, persistent objects,
  text, relevant architecture, and temporal continuity.
- **VR-003**: The chapter MUST retain the series' persistent cinematic and interface identity while
  giving the current city a distinct visual identity.

### Commercial Requirements *(include when applicable)*

- **CR-001**: A real product MUST first function naturally as an object in the world.
- **CR-002**: Its real characteristics MUST be represented faithfully.
- **CR-003**: Applicable commercial disclosure MUST be explicit and verifiable.

### Key Entities

- **World State Delta**: Explicit additions, changes, and removals resulting from the chapter.
- **Persistent Object**: Identifier, acquisition chapter, provenance, owner, current location,
  condition, associated knowledge, and unknown properties.
- **Mystery**: Identifier, current status, new evidence, contradictions, and allowed next questions.
- **Audience Decision**: Options, free proposals, result, attempted action, and actual consequence.

## World State Update *(mandatory)*

<!-- This is a declared delta. The implementation must apply it to world-state.yaml only after the
chapter is approved/published. -->

```yaml
series: {}
alex: {}
characters: []
relationships: []
locations: []
open_mysteries: []
resolved_mysteries: []
current_city: {}
active_threats: []
audience: {}
continuity:
  unresolved_consequences: []
```

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Narrative Check passes: the approved chapter contains conflict and a verifiable state
  change on its declared progression axis.
- **SC-002**: Continuity Check reports no unexplained conflict with the Constitution, starting World
  State, or prior published chapters.
- **SC-003**: Visual Check finds no unapproved identity, object, geography, text, architecture, or
  temporal continuity defect in the final media.
- **SC-004**: Engagement Check confirms an opening hook, a meaningful audience decision, and a
  story-derived cliffhanger.
- **SC-005**: When commercial content exists, Commercial Check confirms natural integration,
  faithful representation, and required disclosure.
- **SC-006**: The proposed World State delta accounts explicitly for every acquired, moved,
  transformed, lost, revealed, opened, or resolved element.

## Assumptions

- [Assumption about production format, duration, publication channel, or audience response window]
- [Dependency on the latest approved world-state.yaml or visual master reference]
- [Scope boundary for mysteries, locations, characters, or commercial elements]
