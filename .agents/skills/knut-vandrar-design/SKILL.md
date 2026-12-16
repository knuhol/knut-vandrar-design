---
name: knut-vandrar-design
description: Start a Knut vandrar Pencil design task, verify the approved design source and prepare the implementation handover.
---

## Before drawing

Read the current checkout’s [repository instructions](../../../AGENTS.md) and the approved
Linear requirements. Read the [Admin library guide](../../../admin/design-system/README.md)
for Admin or Field, or the [public guide](../../../public/design-system/README.md) for the website.
Follow the scope in the guide. Identify the actual surface even when a file contains several.

State the issue, surface, source file and applicable contract in your first response.
Cite a concrete rule from the current guide that affects the request. Stop and ask for
missing or conflicting requirements, approval or source material. Never infer approval from
a comparison board, a screenshot or an existing implementation.

## Work in Pencil

- Keep one feature file and one canvas per issue, named with its lowercase ID (for example
  `kv-48.pen`). Group related screens and states with clear headings and enough space.
  Update existing examples unless a distinct interaction state needs another.
- Inspect existing masters and shared variables first. For Admin UI apply the guide’s
  component contract before drawing. Keep proposals separate from approved designs.
- Use portable relative library and asset links where supported. Verify saved links,
  instance targets, overrides, visible states and responsive examples in Pencil.
  Focus the canvas on the changed designs after each batch. Flag unresolved differences.

## Admin UI handover to Codex

Prepare one entry per changed design for the Linear issue. Follow repository publication
permissions. Include the approved repository-relative `.pen` path and exact frame and
component IDs (including linked masters), the owner’s approval and the matching code identity.
For each visibly classified component specify unchanged reuse, exact approved extensions
or an explicitly approved new component. Record promotions, supported children, variants,
states, responsive behavior and interactions. Leave implementation details within that
contract to Codex. Mark incomplete or pending items as blocked. Only hand off for
implementation once the issue references the approved source and IDs.
