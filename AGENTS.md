# Working in knut-vandrar-design

Before any Pencil design task follow [Start a Pencil task](README.md#start-a-pencil-task).
Stop if the current repository skill or applicable instructions are unavailable.

## Workflow

- Keep work in this repository focused on design. Implement approved designs in the separate `knut-vandrar` application repository.
- Work through consolidated design instructions in batches and stay within the agreed scope. Obtain the owner's approval before introducing functionality.
- Preserve existing approved designs unless instructed otherwise. Leave unrelated mockups alone. Report inconsistencies for review.
- Focus the Pencil canvas on modified designs after each batch. Obtain explicit visual approval before treating a design as final.

## Pencil files

- Pencil is the canonical visual design source. Export a PDF only when the owner explicitly requests one.
- Keep one feature file and one canvas per Linear issue. Use the lowercase issue identifier as the filename, such as `kv-48.pen`.
- Place related screens and interaction states next to each other. Use clear group headings and enough space between mockups.
- Update existing mockups. Add a mockup only when needed to show a distinct interaction state.
- Reuse components and shared variables. Use portable, relative library and asset references where supported and verify them from the saved file.

For KV-74 Phase C, follow the approved [screen-file organization and acceptance plan](admin/design-system/kv-74-phase-c-plan.md#pencil-organization). Each stop is a distinct review scope.

## Admin design

Use the [owner-approved KV-74 Foundations](admin/design-system/foundations.md) for all subsequent Standard Admin dashboard design. The [admin library notes](admin/design-system/README.md) retain the earlier application and Field references. Use the approved Locations workspace for listing density and relationship interactions. The admin interface is English-only and uses a dark theme. Prioritize low cognitive load, accessibility, predictability and efficient scanning.

- Use the established components directly. Keep typography, spacing, alignment, iconography and controls consistent.
- For Standard Admin, follow the approved type, requirement and validation rules in Foundations. The following legacy typography and field measurements apply to Field. Use its shared Roboto typography. Use sentence case for field labels and preserve proper nouns and abbreviations. Required labels use 16 px medium (500) primary text. Optional labels use 16 px regular (400) secondary text. Omit asterisks. Use a rounded 2 px leading border in the panel’s semantic colour for required controls. Measure padding from the inner border and preserve dimensions through hover, focus and validation. Apply hover highlight to all sides. Retain the app’s disabled and read-only treatment.
- Prefer compact, readable layouts and avoid unnecessary containers, nested panels, badges, labels and controls.
- Use whitespace, alignment and typography for separation. Add a divider only where separation would otherwise be unclear. Avoid repeating information already visible elsewhere.
- Use semantic colors purposefully and sparingly. Apply entity-specific colors to icons. Use the approved accent for entity panel headings and standard text for ordinary record names and convey important states through text, iconography or other cues alongside color.
- Give primary actions clear visual priority over secondary actions. Prefer inline editing for configuration tables. Use switches for genuine binary settings and explicit buttons for editorial decisions.
- Preserve predictable save behavior and clearly communicate unsaved changes.
- Keep content visible by default. Use progressive disclosure where it genuinely reduces complexity.
- Use shared label and control tracks. Give long-text editors the full available width. Let tab strips scroll horizontally. Keep keyboard shortcut hints inside the related action button and hide them on touch-only devices.
- Apply new principles to approved designs only when those designs are in scope.

## Linear and publication

- Associate every feature design with a Linear issue. Linear governs functional requirements and approved product decisions. Approved Pencil mockups govern visual specifications.
- With authorization, record functional decisions and attach published Pencil links to the issue. Otherwise prepare the exact handover for the owner.
- Treat shared Pencil snapshots as explicitly published design revisions. Obtain authorization before publishing unfinished or unapproved designs. Preserve existing share URLs when updating snapshots.

## Git

- Commit related changes at meaningful design milestones with the owner's authorization. Obtain authorization before committing or pushing design iterations.
- Keep required assets with their source files. Exclude unrelated changes and temporary exports. Preserve owner control over publication and versioning.
- Add CI/CD, Git hooks or other automation only when explicitly requested.
