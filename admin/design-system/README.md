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

## Typography and variables

Standard Admin uses Atkinson Hyperlegible Next and IBM Plex Mono. Match the visual roles and semantic tokens in [Foundations](foundations.md). Standard Admin interface copy is English. Content and language controls support the existing Czech, English and Swedish roles. Verify diacritics, long identifiers and wrapping.

## Implementation verification

Compare the saved Pencil master and its linked examples at the relevant container widths. Measure the painted control boundaries, padding, row heights and spacing. Exercise long content, disabled and pending states, selection alongside keyboard focus, and component-owned scrolling. Check asset resolution and test behavior with the applicable application workflow. Verify focus order and restoration, accessible names, loading, read recovery, permissions, validation and persistence on the running application.

The earlier [Admin library](admin.lib.pen), [reference screens](reference.pen) and [Field workspace](https://github.com/knuhol/knut-vandrar/tree/dev/frontend/src/app/admin/field) remain separate references. Their captures resolve through the local [captures directory](captures).
