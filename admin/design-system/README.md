# Standard Admin design system

## Implementation entry point

Open [admin-components.lib.pen](admin-components.lib.pen) in Pencil. Use the four pages in order of dependency. Each component family places its definitions beside examples of distinct states, layouts and content.

| Pencil page | Use it for | Implementation reference |
| --- | --- | --- |
| **Foundations** (`page`) | Theme variables, reading hierarchy, surfaces, entity identity, commands and interaction cues | [Foundations](foundations.md) |
| **Atoms** (`siBxy`) | Independently reusable controls, text, icons, status and feedback | [Atom contracts](atoms.md) |
| **Level 1 components** (`NoC2c`) | Field layouts, navigation, panels, tables, paging, popovers and media | [Level 1 contracts](level-1.md) |
| **Level 2 components** (`GWmZJ`) | Editor layout, coordinated editing, ordering, dialogs and persistence | [Level 2 contracts](level-2.md) |

Use the named master and its native variants. The implementation references give the Pencil master and example IDs, required and optional content, ownership, geometry and responsive rules. Apply the same contract across screens and let the existing consumer supply its data, permissions, validation, actions and outcomes.

- **Atoms** provide independent primitives. Ordinary text, layout and icons can also be internal to a component.
- **Level 1** components use atoms and ordinary internal elements. They can accept arbitrary child content without depending on the types of their children.
- **Level 2** components consume specific Level 1 components and can also use atoms. Supply runtime state and feature-specific content from the existing caller.
- The minimum Standard Admin viewport is **375 CSS px**. Calculate reflow from the actual width after workspace, section and panel insets. Keep native reading order, visible focus, touch targets and stable control footprints.

## Admin component contract

Apply this section **only to Admin UI**. Field, public, preview and other interfaces retain
their existing conventions, including when sharing a file or component. Treat the inventory
as a starting point. Only owner-approved references define canonical designs.

Reuse an approved component unchanged first. If insufficient, propose an exact extension
before justifying a new component. Show the identity and class visibly on the design.
Prefer composition to a large collection of props. Preserve distinct interactions and
entity information. Document variants, sizes, states and supported children.

| Class | Composition and styling |
| --- | --- |
| A · atomic | Theme and supported variants, sizes and states only. No custom CSS. |
| B · reusable composition | List supported A/B children. Internal CSS Modules only for the wrapper’s own layout. |
| C · feature layout | Compose approved pieces for this feature. CSS only on the layout itself. |

A/B expose no consumer styling through `className`, `style`, `sx` or equivalents.
Never restyle A/B children directly or indirectly, including through descendant selectors.
For every new or revised design consider whether a C should become A or B. Mark proposed
promotions explicitly and obtain owner approval before promoting.

Unchanged approved A/B reuse in an established arrangement and restoration of approved
appearance or behavior need no new design. New or modified A/B, new or intentionally
redesigned C, and new kinds of MUI composition require an owner-approved Pencil design
before implementation. Follow the [handover procedure](../../.agents/skills/knut-vandrar-design/SKILL.md#admin-ui-handover-to-codex).

## Admin design principles

Keep the interface English-only, dark, accessible, predictable and easy to scan. Apply new
principles only to in-scope designs. Prefer compact layouts, whitespace and alignment to
nested panels, badges, repeated information or unnecessary dividers. Keep content visible
unless progressive disclosure genuinely reduces effort. Convey important states beyond colour.
Give primary actions clear priority. Prefer inline editing for configuration tables, switches
for genuine binary settings and explicit buttons for editorial decisions. Preserve predictable
save behavior and clearly indicate unsaved changes.

## Typography and variables

Standard Admin uses Atkinson Hyperlegible Next and IBM Plex Mono. Match the visual roles and semantic tokens in [Foundations](foundations.md). Standard Admin interface copy is English. Content and language controls support the existing Czech, English and Swedish roles. Verify diacritics, long identifiers and wrapping.

## Implementation verification

Compare the saved Pencil master and its linked examples at the relevant container widths. Measure the painted control boundaries, padding, row heights and spacing. Exercise long content, disabled and pending states, selection alongside keyboard focus, and component-owned scrolling. Check asset resolution and test behavior with the applicable application workflow. Verify focus order and restoration, accessible names, loading, read recovery, permissions, validation and persistence on the running application.

The earlier [Admin library](admin.lib.pen), [reference screens](reference.pen) and [Field workspace](https://github.com/knuhol/knut-vandrar/tree/dev/frontend/src/app/admin/field) remain separate references. Their captures resolve through the local [captures directory](captures).
