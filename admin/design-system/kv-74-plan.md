# KV-74 Admin document organisation and Phase 1 plan

The owner approved this document organisation and Phase 1 plan. The accepted [KV-74 decisions](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system) govern the design. Use the existing library, the approved Locations reference and the application as evidence when reconciling those decisions. The code names below were checked against application revision `9053e0603040`.

**Phase A is closed.** This section records the original handover. For active planning, coverage and Phase C reconstruction use the [remaining execution plan](kv-74-phase-b-plan.md).

## Handover to the Phase 1 agent

- Work in the `knut-vandrar-design` repository on a new branch based on `admin-ui-consolidation`. This plan was saved in the planning checkout at `admin/design-system/kv-74-plan.md`. Carry the file into the implementation checkout if you create a separate worktree.
- Read the design repository's `AGENTS.md`, the KV-74 issue and approved boards, and the [existing library notes](README.md). Use `admin/design-system/admin.lib.pen` and `admin/design-system/reference.pen` as source material. Inspect current Admin code for component names and behaviours before proposing mappings.
- Execute Phase 1 only for standard Admin. The deliverable is the **Foundations** and **A · Atomic components** pages in the new `admin/design-system/admin-components.lib.pen`. Use existing design documents as read-only references. Field, public design, application implementation, B compositions, C feature files and document cleanup are outside this assignment.
- Present Foundations first and obtain explicit manual owner acceptance before finalising A. Present atomic components in the families below, then obtain explicit manual acceptance of the complete Phase 1 deliverable and stop. Owner acceptance of this plan authorizes the Phase 1 assignment only.
- ChatGPT owns the separate meta-documentation of the refinement and delivery process. Give ChatGPT the reviewed Pencil paths and IDs, decision and acceptance records, verification results and any lessons learned. Keep the approved component contracts in Pencil and the process notes in ChatGPT's separate documentation.

## Pencil documents

| Category | Approved location | Contents |
| --- | --- | --- |
| Foundations | `admin/design-system/admin-components.lib.pen`, page **Foundations** | Semantic colours, typography, spacing, theme rules and canonical Tabler icon vocabulary |
| A | Same library, page **A · Atomic components** | One authoritative master or variant set per approved atomic component, with state and variant specimens grouped by review family |
| B | Same library, pages **B · Level 1**, **B · Level 2**, and further levels only when needed | Level 1 has no required B children. Higher levels follow required B dependencies, including typed slots. Private structure and generic content stay inside their owner. See the [dependency rules](kv-74-phase-b-plan.md#scope-approval-and-dependency-rules). |
| C | `admin/pages/<page-slug>.pen` | One file per Admin page, importing the shared library by relative path. Keep viewport examples and interaction states of that page together. |

Use stable page slugs drawn from the Admin route and view names. For example, use `hikes.pen` for the hike directory, `hike-editor.pen` for the record editor and `api-access.pen` for API access, with its tab states together. Reuse the same design for different IDs on the same page. Use the [recovery coverage trace](kv-74-phase-b-plan.md#coverage-trace) before scheduling reusable design work. Recheck the page inventory against `frontend/src/admin/routes.ts` and `resources.ts` before Phase 3. Keep the existing design files available as references until full acceptance.

Use visible headings and include the category in the Pencil layer name as a metadata suffix, for example `DraftBadge [A]`, `EditorFieldRow [B · Level 1]` if its child contract qualifies, and `ApiAccess [C]`. Keep the canonical name in the adjacent contract text and use the exact export name in handover. Record the approved props or variants, supported slots and children, interaction states, and source or proposed code path beside the master. Use the document path and node ID to identify a specific master or screen in the handover.

## Application directory proposal

Use these paths under `frontend/src/app/admin/ui/` when application alignment is separately authorized. Move a component with its adjacent styles when its approved contract is implemented. Keep the current export name where it still describes that contract.

| Proposed path | Evidence and mapping |
| --- | --- |
| `AdminTheme/AdminTheme.tsx` | Existing theme entry point. Keep semantic values with their current owners in `admin.css`, `src/admin/palette.ts` and existing icon mappings. |
| `atomic/DraftBadge/DraftBadge.tsx` | Existing `DraftBadge` export wraps MUI `Chip` and exposes `published`. Preserve the name if the accepted contract keeps that identity. For standard primitives such as MUI `Button` and `TextField`, record the upstream export and approved interface in Pencil and keep using the existing theme. |
| `composed/level-1/EditorFieldRow/EditorFieldRow.tsx` | Existing `EditorFieldRow` export. This location is a candidate if the accepted row contains only A children. The source also exports other field layouts, whose placement follows their own accepted contracts. |
| `composed/level-2/EditorSections/EditorSections.tsx` | Existing `EditorSections` export. This location is illustrative if its accepted contract consumes a Level 1 master. The approved child dependencies determine its final level. |
| `features/api-access/ApiAccess.tsx` | Existing `ApiAccess` workspace owns credential and access-log context, including its tabs. Keep page-local arrangements alongside the workspace. |

`EditingTextField` already adds edit behaviour and optional preview or adornments. `ShortcutButton` wraps a MUI button with platform-specific hint behaviour. Preserve those names for the corresponding contracts and classify the visual primitives separately during inventory. A code wrapper or its current prop type does not establish an approved design interface. A uses the theme and approved variants and states. B styles only its own wrapper layout and uses accepted A/B children through their supported interfaces. C controls its own layout. A/B consumers have no styling escape hatches.

## Phase 1 execution

1. **Inventory and reconcile.** Read the approved KV-74 boards against the existing Admin library and current theme and components. For each atomic family, record the existing Pencil origin and application export or MUI primitive, the applicable approved decisions, and the intended supported variants and states. Record B/C candidates for later phases. Put unresolved visual choices in clearly marked review frames outside the authoritative masters.
2. **Build and present Foundations.** Bind semantic variables for surfaces, text, focus, validation, status, typography and spacing. Document the approved Roboto hierarchy, density rules, and control and action geometry. Map existing Tabler symbols to approved entity, action, permission and provenance meanings, including optical size, stroke, alignment and semantic colour. Preserve user-selected tag and achievement glyphs as a distinct use. Give the owner the saved Pencil page and representative examples and record explicit manual acceptance before finalising atomic components.
3. **Build and review A by family.** Group review as **Text and labels**, **Fields and choice controls**, **Actions and icon buttons**, **Status indicators**, and **Alerts and progress**. Present each family with its application mapping, supported variants and representative states. Include required and optional, hover, keyboard focus, invalid, focused-invalid, disabled and read-only or protected where applicable. Keep the distinct semantics of publication, lifecycle, readiness, persistence, credentials, operation outcomes and translations. Show approved alert severities against representative supported surfaces. Present unresolved choices, such as the button-width exploration, with their affected family and record the owner's decisions before finalising those masters.
4. **Verify the saved library.** Confirm specimens are linked instances of the canonical master or variant set for each component, use the canonical variables, and retain variant selections and content overrides after save and reopen. Check a disposable consumer for linked masters and representative variants. Close dependent documents before saving library changes. Reopen them afterward and verify inheritance, selected variants and overrides. Review representative rendered consumers even when their Git files do not change.
5. **Present Phase 1 for manual acceptance.** Provide the library path, page and master IDs, foundations acceptance record, reviewed family examples, application mappings and verification results. Resolve any pending choices that affect canonical masters and record the owner's explicit Phase 1 acceptance against the reviewed revision. Deliver the review evidence to ChatGPT for the separate process documentation.

Phase 2 begins only after explicit Phase 1 acceptance. Present each B level for separate manual acceptance before building the next. After the owner accepts Phase 2, assemble C using the accepted library and request manual Phase 3 acceptance. Any proposed extension of an accepted master or promotion from C follows the existing owner approval rules. Remove obsolete Admin documents only after full design acceptance, retaining their Git history.
