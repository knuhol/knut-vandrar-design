# Knut vandrar admin design library

## Standard Admin dashboard

The [canonical Pencil library](admin-components.lib.pen) contains the approved **Foundations** and **A · Atomic components** pages. Read the [Foundations rules](foundations.md) for the visual language. The owner accepted and closed Phase A on 17 December 2026. [Linear acceptance record](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system#comment-f903b411-9b08-4b01-a072-4001204cff37)

**KV-74 scope.** Start from the established application. Preserve working hierarchy, compactness, arrangements, functionality and workflows. Choose the smallest change that addresses the issue. Distinguish unchanged reuse, adoption of approved theme and tokens, geometry or responsive corrections, and architectural consolidation with unchanged presentation. A new component can preserve the existing layout. Reserve substantive visual redesign for a demonstrated deficiency, a provisional design or an explicit owner rejection. Additional redesign requires owner approval. Reclassification leaves all approved visual decisions and exceptions intact. See [KV-74, especially C4 and the scope clarification](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system).

## Approved atomic components

Open page `siBxy` for the masters and specimens. The five master frames hold 26 native variant sets. Each set has an adjacent component contract and application mapping.

| Master family | Pencil frame | Contents |
| --- | --- | --- |
| Text and labels | `bJ36k` | Typography, form labels, circular language indicators and Tabler icons |
| Fields and choice controls | `gkqIQ` | TextField, Select, Autocomplete, field help, checkbox, radio and switch |
| Actions and icon buttons | `VXbwC` | Button, IconButton and file upload trigger, including applicable pending and validation states |
| Status indicators | `n1YWS` | Publication, lifecycle, readiness, persistence, credentials, operation outcomes, translation and environment |
| Alerts and progress | `tgqtQ` | Alerts, inline feedback, measured progress and the initial page loader |

**Input sizing.** Input atoms fill the available container. This applies when a consumer inserts the master and when its parent resizes. Phase B owns field widths, label placement and labelled-field composition. TextField (`JvpSE`) uses the square prefix for single-line flag specimens. In multiline fields, the optional circular 24 × 24 px flag aligns to the first value line with an 8 px gap inside the existing padding. The ordinary input height and state geometry apply.

**Flag atom.** `LanguageIndicator` (`I2Hvz`) supplies circular 24 × 24 px artwork for every language flag in Standard Admin. Instances inherit the same size in input prefixes, labels, tables, tabs and popovers. The parent keeps its established gap, alignment and control footprint.

**Shared controls and approval.** The Switch master (`z9Qhw0`) serves Protected, Wand and other binary settings. It uses a solid borderless 46 × 26 px track, a 20 px thumb and 8 px between label and track. The off paints use 60% of the on colours. Disabled applies the established opacity to the complete control. Approved and Not approved are semantic badge variants of the existing TranslationStatus atom (`Ismk4`). Approved uses the green check and Not approved uses the existing neutral dashed circle. Review their representative states at **A · Batch E · Shared controls and translation approval** (`o86Ke9`).

**Square prefix.** The same TextField master holds an optional 48 × 48 px leading slot for single-line controls. It uses one shared contour and a state-matched divider. The slot is absent by default. In the illustrated Standard Admin uses, value text starts 8 px after the divider. A passive prefix uses the standard `$field-outline` background at full opacity. Standard square prefixes centre circular 24 px flags in both interaction modes. Other prefix glyphs keep their existing sizes. The interactive translation flag uses 80% primary action at rest and full primary hover on hover. Its opening behaviour remains with the caller. **A · Batch E · TextField square prefixes** (`XY9s5`) shows both treatments and the interactive states. The Pencil measurements use the approved 48 px design standard. The deployed input height uses its current application configuration.

**Button examples.** The desktop sizing frame `c9EJo` and narrow wrapping frame `PhhKR` demonstrate the approved capabilities. See [Foundations](foundations.md#commands) for button sizing and [Batch 2](#phase-b--level-1--batch-2) for the accepted group behaviour, including the exception for a wrapped destructive action.

**Tertiary Button.** The owner accepted this scoped Phase A extension with Batch T. See **A · Tertiary Button** (`LQtGy`). The one accepted master (`qH2cT`) supports icon-only and text presentation in default, hover, pressed, keyboard focus and disabled states. The target is 48 px high. The square icon-only face centers 20 px Tabler artwork with a 2-unit stroke. Text has 16 px horizontal padding and an intrinsic width. Default and disabled use a transparent face, hover uses the approved 3% white treatment, pressed uses `$surface-pressed`, and focus uses the existing 3 px ring with 2 px clearance. Position and overflow use identical geometry, ink and states. The caller supplies the action and an accessible name. The matching position and overflow controls in the accepted Table specimens link to this atom. [Existing Undo order text action](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/Tags/TagGroupEditor/TagGroupEditor.tsx#L717-L722)

**Readiness.** Frame `W04WPx` contains the nine individual badges. See the [Batch 3 decision](#phase-b--level-1--batch-3) and [Foundations](foundations.md#status-and-feedback) for the distinction between standalone badges and separate feedback.

The final Phase A Pencil file has SHA-256 `afaea90bf643a95baf5be1b41972b8fffda761f1fa5707d5e11f97cf3df378cd`. The [original Foundations snapshot](kv-74-foundations-approved.pen) and its [23-page PDF](kv-74-foundations-approved.pdf) preserve the earlier acceptance. The [24-page Foundations PDF](kv-74-foundations.pdf) records the later interaction and progress extensions. Export future PDFs only on explicit owner request.

## Phase B review convention

Every review frame has a **Review only** block identifying the component boundary, component and parent responsibilities, and the current approval gate. Enclose each complete unit under current review in one continuous 1 px dashed outline using the existing light selection-indicator colour, with 8 px of review-only clearance on every side. An action-group outline encloses all its buttons across every wrapped row. Accepted and deferred components, headings, surfaces and other showcase context stay outside the review outlines.

Name which slots and spacing the component owns. Identify the surrounding headings, surfaces, messages, spacing and arrangements that the parent supplies. State which decisions are open, which rules are already approved, and which compositions belong to a later batch or level. Keep all review notes and markers outside the reusable definitions and their instances.

Level 1 masters consume no B-level components. A master may contain ordinary layout, typography, icons and internal interactions such as links or disclosure controls. Level 2 consumes accepted Level 1 masters. Independently reusable atoms require a demonstrated use case and explicit owner approval.

## Phase B · Level 1 · Batch 1

The owner accepted Batch 1 at checkpoint `d2a0662` on `codex/kv-74-phase-1`. The **B · Level 1** page contains the accepted `EditorFieldRow` (`Acuqx`), `EditorChoiceGroup` (`vObnl`), and `EditorReadOnlyFields` (`I3QUe6`) masters and contracts. [Linear acceptance record](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system#comment-78858c07-ec55-4282-89ba-66818a5a2cee)

- **EditorFieldRow.** The parent selects a whole-field width of 128, 192, 256 or 384 px, or fluid full width. Prefer one family within a panel and vary it where content requires. The composition owns the tracks and the input fills its control track. Stack the label when horizontal placement leaves insufficient usable control space. The same master serves every width.
- **Horizontal labels.** Use a fixed 160 px label track and a 16 px gap. Centre a single-line label vertically against the input and align a wrapping label to the input’s top edge. Apply the same rule to read-only labelled values. Wrap labels naturally.
- **Language indicator.** Place the circular indicator immediately before the label with an 8 px gap. Start the combined label at the leading edge of its track in either placement.
- **EditorChoiceGroup.** Align group validation to the leading edge of the radio controls and leave 12 px after the final option. Option-specific explanations align with their own option labels and follow them by 4 px.

## Phase B · Level 1 · Batch 2

The owner accepted **EditorActionGroup** at checkpoint `28f5d39` on `codex/kv-74-phase-1`. Its master (`Y8uNrC`) and accepted contract are on **B · Level 1**. The inline and stacked Pencil states demonstrate reflow within one group. In the application, the existing `EditorActionRow` and `EntityActions` are the closest usage references. The group takes ordered approved Button atoms. Parents supply command roles, availability, confirmation and operation state. [Linear acceptance record](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system#comment-dbeaf4e3-67ba-48c8-98c0-f541e0adac61)

- Use 12 px between visible edges for 48 px standard buttons and 8 px for 40 px small buttons. Apply the same gap across and down. Preserve the atoms’ focus clearance and interaction targets. Consumers have no spacing override.
- Keep commands in one compact cluster. The parent positions the whole group. The group preserves command order and handles wrapping internally. Wide buttons retain intrinsic sizing and the 128 px standard minimum. Narrow rows give their buttons equal widths, and a lone button fills its narrow row.
- Automatically use 32 px immediately before a trailing destructive action when the group has at least three buttons and fits on one row with that gap. Wrapped groups and two-button groups use their size-based gap throughout. The group exposes no switch or flexible spacer for this rule.
- When a trailing destructive action wraps alone below a row of multiple equal-width buttons, it automatically matches the width and rightmost alignment of that row. Keep the 12 px standard or 8 px small vertical gap. This rule takes precedence over lone-button fill. Fully stacked groups retain full-width buttons.
- The 8 px clearance inside the dashed boundary belongs to the review annotation. Panel, dialog and operation feedback compositions remain outside this master.

## Phase B · Level 1 · Batch 3

The owner closed Batch 3 after investigating readiness at checkpoint `e0ad8be`. The investigation produced zero new masters. `SectionReadiness` and the badge-plus-text specimens were removed. The canonical Pencil page retains the standalone badge principle (`QmwxS`) and four usage evidence boards. The approved readiness badge remains available directly. [Owner decision in Linear](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system#comment-a39f23ac-b7d8-4708-843c-b622227fd045)

- `sectionReadinessBadges` returns one label. Missing target translations override Ready or Optional. Missing source or required data retains Missing. The Optional override specimen records the predicate without claiming a live occurrence.
- `EditorSection` may suppress readiness when custom status or validation is present. Validation retains the Missing badge where applicable. `SectionIndex` still reports its own readiness and dirty state. Unsaved, validation and operation failures remain independent.
- Stage completion without a saved route template is unavailable. A single-stage hike and the overnight cutoff illustrate inapplicability. Carry the independent reasons and existing interaction constraints into the consuming-surface reviews.
- Header, section index and scoped feedback placement are later consuming-composition work. An investigation can close with zero new components. Introduce a reusable abstraction only when it earns its own contract.

## Phase B · Level 1 · Batch 4

The owner accepted the B4 designs and authorised closure with the final RelationshipPanel and Breadcrumbs spacing corrections. The accepted masters and specimens are on **B · Level 1**. B4.09 preserves the overflow comparison as decision evidence. Batch 5 requires separate authorisation. The [Batch 5 preservation record](#phase-b--level-1--batch-5) contains the subsequent relationship spacing corrections.

The complete relationship panel is Level 1. It keeps the existing single-record link and multiple-record disclosure. The link, summary and owned result presentation stay internal. B5 still owns independent directory and collection questions where meaningful reuse is demonstrated.

- Use a 320 px fixed width or fluid full width. Align the entity icon with the heading and use secondary text for the record count.
- Disclosure headers and linked records share one content track. Use 8 px from the accent’s inner edge and the inside of the right outline to each interactive surface. With a 4 px accent and a 1 px inner outline, the surfaces start 12 px from the panel’s outer left edge and end 9 px from its outer right edge. Use 8 px between consecutive surfaces and between the final surface and the panel bottom.
- Each compact link has 4 px vertical padding and 8 px visible horizontal padding. The name starts 8 px from the left edge. Trim the navigation chevron's icon box to its stroke so the visible chevron ends 8 px from the right edge.
- Single-record and collapsed panels rest at 86 px across widths and entity types. Every linked row is 36 px, including rows with inline metadata. Expanding a disclosure keeps its summary height and adds results below it. An always-visible collection grows with its contents.
- The panel owns its resting and expanded height. The parent aligns sibling panels at the top and lets each retain its own height. The B4 desktop showcase shows expanded and collapsed siblings, an expanded panel beside a single-record panel, and two expanded panels with different result counts.
- B4.09 compares name-priority and metadata-priority ellipsis at the fixed 320 px width. The chevron stays at the 8 px right inset and the text lane fills the remaining width, with 8 px before the chevron. Both treatments share unused space between name and metadata. The specimens use measured text widths and keep complete values when they fit. Overflow behaviour remains pending owner review.
- Show optional metadata as inline secondary text beside the name. Preserve Owner, Current selection and existing joined labels. The consumer supplies the metadata and the panel owns its placement. The relationship link has no badge slot. Keep entity-specific business rules in consuming views.
- Apply 3% white over the complete hovered disclosure header or record link independently. The disclosure header is transparent at rest. Hover uses the header’s existing bounds. Static panel headings have no hover treatment.

**Usage evidence.** Locations and tag usage use count-driven disclosure, while hike and editor relationships also use always-visible collections. The Route templates directory joins multiple roles on the same deduplicated record link. Affected-owner links can show the conflicting tag names as inline metadata. The Pencil coverage also records translation owner links, Search’s caller-owned match snippets, tag-deletion and tag-selector contexts, static zero counts, and the search and scrolling behaviour of large collections.

**Deferred to Phase C.** Refine the Route templates directory while preserving its structure. Replace Owner metadata with a standalone Template owner badge using the Tabler crown. Badge colour is undecided. Investigate Current selection and remove it only where it is confirmed redundant. The generic relationship panel does not determine ownership or selection.

**Similar-tag validation · Phase C workflow evidence.** The owner rejected the match-link, inline metadata and adjacent action composition for reuse. The Phase C review will evaluate the existing flow in the Tags workspace. The shared `TagValidation` match list shows a tag's group, applicability and usage count to help the editor assess whether to use the match or acknowledge that it is a separate tag. The separate-tag acknowledgement is available for similarity warnings.

- In `Tags/TagEditor/TagEditor.tsx`, a similarity warning after saving a new or edited tag provides **Use existing tag** as a link to the matched tag's editor.
- In `Tags/TagGroupEditor/TagGroupEditor.tsx`, a validation issue with matches can appear inside member editing. For a new member draft, **Use existing tag** stages the matching tag in the group if it is absent and closes the draft and validation state. Existing-member edits keep their validation feedback without that reuse action.

**Orientation and navigation.** The active Pencil masters are `RelationshipPanel` (`AfBYx`), `Breadcrumbs` (`bfBul`), `TabStrip` (`Q4TyY`) and `EditorSectionIndex` (`DGxAf`). They have no B-level children. Breadcrumbs owns its ancestor links, separators and current item. The existing AdminNavigation also has no B-level dependency. Its shared sidebar and drawer destinations stay in their existing owner, with the shell outside this review. Assembled headers consuming Breadcrumbs or EditorActionGroup and reusable editor assemblies consuming EditorSectionIndex are Level 2. Audit coverage before final Phase B acceptance.

**EditorSectionIndex.** B4.04 keeps the desktop master and shows collapsed, hovered and expanded mobile states using the same linked master. The mobile index uses opaque `$canvas`, spans the available width and meets the header with zero margin. The 48 px toggle shows the current section number and name, readiness, unsaved state where applicable and disclosure chevron. Rows are 44 px high with 16 px horizontal padding, square corners and zero row gaps. Hover applies 3% white over the complete toggle or enabled row, including its padding. Persistent selection uses `$surface-selected` and unavailable rows retain their disabled appearance and behaviour.

The mobile index owns one full-width 1 px bottom stroke, rendered using the neutral white overlay at 6.5% over the underlying surface. That pixel is reserved in every state. The stroke follows the last visible row or the collapsed toggle. The Level 2 parent owns the sticky offset, the flush header join, scroll and follow coordination with EditorSections, and the editor body's normal padding. The surrounding mobile page in Pencil demonstrates these constraints.

**Breadcrumbs.** B4.02 compares the single-line and wrapped trails side by side. The trail uses one 8 px horizontal gap between intrinsic-width labels and the visible chevron. Trim chevrons to their stroke bounds so icon whitespace adds no extra gap. Wrapped rows retain the 4 px vertical gap and the trail grows with its content.

**SurfaceLayout.** Pencil board B4.07 contains the Level 1 master (`mFlOG`), isolated surfaces and linked specimens. The required zero-based `level` resolves to workspace (0, `$canvas`, `#0D0D0D`), content (1, `$shell`, `#121212`), panel (2, `$surface`, `#15191B`) or raised surface (3, `$group-surface`, `#191919`). The required `children` accepts one or more arbitrary siblings, including other SurfaceLayout instances. Surface levels are independent of component dependency levels.

- Use the proposed 16 px token for every internal inset and both grid gaps. Padding and gaps have no separate consumer overrides. SurfaceLayout owns the background and grid. The consumer supplies child content, order and available space. Children own their styling and behaviour.
- In the workspace specimen, Breadcrumbs and main content sit on separate level 1 sibling surfaces inside level 0. Breadcrumbs inherits the content surface and uses its existing linked master.
- The outer workspace background at level 0 stays square. Nested surfaces use the existing `$corner` token (4 px), shared with entity links. Breadcrumbs and main content inherit the corners from their surface wrappers. The parent still places the selected tab flush against its associated content surface.
- `loading` is an optional boolean and defaults to `false`, which renders the children in the grid. When true, hide the children and centre the approved AdminPageLoader on both axes within the padded area. Show the optional `loadingLabel` using the atom’s existing label treatment. Preserve the resolved background, 16 px inset and externally allocated dimensions.
- Loading applies to the individual surface. The consumer controls when to show it. Background refreshes keep displayed content in place. Board B4.08 shows the labelled and unlabelled states at matching dimensions, and a nested loading surface with visible siblings.

### TabStrip

B4.03 shows the canonical Level 1 TabStrip. The strip owns internal tab layout, state presentation and overflow. The consumer supplies ordered labels, selected item, panel IDs or route destinations, disabled state and optional counts, circular language indicators and existing Processing cues. Preserve existing in-place and routed navigation, keyboard handling, scroll controls, and busy and discard guards.

- Use the 48 px tab height with intrinsic widths, one scrollable row and a `$canvas` background. The selected tab uses `$shell`, rounded top corners, square bottom corners and a 2 px `$selection-mark` top edge. Unselected tabs are transparent. Unselected hover uses only a 2 px `$surface-selected` top edge. Selected hover keeps the selected appearance. Keep the independent focus ring and disabled text treatment at identical geometry.
- The parent owns associated content. Place its content-level SurfaceLayout immediately below the strip with zero gap, an intentional exception for this connection. The selected tab face and the rounded content wrapper share `$shell`. The strip leaves the corner-token clearance at the start of the row so the selected face can meet the content surface beyond its curved corner.
- The prior WorkspaceTabs and proposed standalone Tab are superseded. Phase C can adopt TabStrip throughout Admin when authorised.

## Phase B · Level 1 · Batch T

The owner accepted the complete-table foundation subject to the 8 px gap before a stacked relationship section. The final spacing correction passed independent verification and Batch T is closed. In the [canonical Pencil library](admin-components.lib.pen), open **B · Level 1 → T.00 · Table · Level 1** (`UFk4p`). The one active Table master is `gPnJj` in **T.90** (`gfCcd`). Its rows, cell treatments, track layouts and informational pairs are internal. No TableCell, row or feature-specific master is required.

### Table contract

| Responsibility | Table | Consumer |
| --- | --- | --- |
| Content and associations | Align header and row tracks. Support column labels and row identification in columns and stacked layouts. Keep each disclosure associated with its detail. | Supply ordered columns, rows, labels, meaningful record keys and ordinary text or generic content. Preserve the applicable native table, list, link or disclosure semantics and accessible names. |
| Cells and width | Lay out text, first-line identity, optional supporting content and generic controls in shared tracks. Carry relevant labels into stacked rows. Preserve the focus clearance inside the cell inset. | Supply the column proportions and the available width. Choose the existing reflow points where a consumer has established behaviour. Supply optional icon, flag or cover, inline states and independent controls. |
| Interaction and detail | Support optional row actions and expandable details. Keep summary geometry stable as detail appears. Allow more than one open record to render independently. | Supply native destinations and actions, open state and cardinality, selection, editing, validation, order, save and retry behaviour. Access log retains one open event. History details retain their independent state. |
| Nested information | Render informational label/value pairs as a supported internal layout inside detail or in the Table’s information presentation. | Supply the visible labels, values and prose or technical roles. Keep read-only forms in the accepted Batch 1 contract. |

Select the standard collapsed height once for the complete table. Use **64 px** for an ordinary table and **102 px** for a relationship table, including records without links. The latter fits the approved 86 px RelationshipPanel and two 8 px insets. Centre content vertically, use 8 px cell insets and standard content spacing, and leave 4 px between rows and cell tracks. Use 8 px between visible main row content and a linked entity section below it, measured from the content to the first panel. Give the complete stacked group one outer inset. Retain the 8 px gap between adjacent RelationshipPanels. Genuine content growth, responsive stacking and expanded details can increase height. Draft, Unsaved, hover, selection and focus preserve the footprint.

Use a 96 px cover and matching fallback. Derive their desktop height from the table-wide resting geometry. The resulting content heights are 48 px and 86 px, respectively. All desktop covers and fallbacks in the same table use the same dimensions. The cover crops proportionally. On narrow layouts it follows the natural height of the identity block, with 8 px along the outside and between the image and text. A long Hike title may continue on a second line when the leading Draft indicator and available width would otherwise obscure the name.

Preserve the application’s inline Tabler navigation chevron after the title, with a 15 px slot, 6 px title-to-slot gap, the original 2-unit stroke and muted secondary ink. The shared linked identity applies one 1.375 px downward optical correction to the artwork inside the slot for the approved Atkinson type. The disclosure cue and independent RelationshipPanel link retain their own geometry. Centre flags and entity icons with the adjoining title line. Keep Hike Draft before the linked title and Page Draft after the linked title. [Directory link source](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/EntityList/DirectoryParts/DirectoryParts.tsx#L145-L193)

Use the persistence-unsaved colour at 14% over the row surface and a 2 px leading indicator at full opacity for modified table records. Keep ordinary foreground colours and expose the unsaved state accessibly. Hover, persistent selection and keyboard focus retain their independent treatments. This supersedes the earlier inline Unsaved label and edit icon for table records. Scoped editor and save feedback retains its established contract. [Existing ordered-row state](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/EntityList/DirectoryParts/DirectoryParts.module.scss#L54-L71)

In stacked layouts use one outer inset, and keep compact label/value pairs together with 4 px between the label and value. Labels covered by the row context can be implicit visually while the control retains its accessible name. A separator belongs between items that share a rendered line.

Use the same raised surface through the summary and detail, with no gap at the join and 24 px desktop or 16 px narrow leading detail inset. The internal informational table uses continuous `$overlay` and `$shell` columns, a 4 px outer radius, flush rows and columns, and 8 px cell padding. Use the approved 152 px desktop and 124 px narrow label tracks in the Access log reference. Keep secondary labels, primary prose and primary monospace technical values. Long values wrap in the available track.

### Pencil review and verification

| Owner review frame | Evidence |
| --- | --- |
| **T.00** `UFk4p` | Direct master instances with ordinary text at 800 and 360 px. |
| **T.01** `G2eUkt` | Matched stage records in plain, linked, editable, ordered and expandable tables. Linked and editable specimens keep the master’s header and records structure while replacing individual content slots. The same summary is shown open and closed. |
| **T.02** `A6exc` | Hike covers and fallback, long linked names, separate relationship navigation, and three Page locales at desktop and narrow widths. |
| **T.03** `degnG` | The same Access events at 897 and 360 px, with the approved two-column informational treatment. |
| **T.04** `r1D2gY` | Fixed field assignments and stages with existing inline controls, the unsaved row treatment on an edited stage and separate action targets. |

**Verification references.** **T.91** `nXa0X` checks two independent History expansions and the nested Retry target. **T.92** `i1qzd` checks Access log at 895, 896 and 897 px of actual table width. **T.93** `i6lF2` checks Hike relationships around 512/832 px and metadata at 223/224/225 px plus the measured 267 px fit case. The inline arrangement is available above the existing 224 px threshold when both items fit. Here the lifecycle indicator takes 125 px, the gap 8 px and the full date 134 px. At 225 px the two items stack and the date stays whole. **T.94** `H6IIMc` checks the 383/384/385 px stage track and the 600 px Pages and assignment transition. At 384 and 385 px, each place name has 108 px usable width and the measured 103 px “Abiskojaure” stays on one line. [Pinned application evidence](kv-74-recovery/evidence.md#responsive-and-interaction-evidence)

**Independent saved-design checks passed.** All three wide Hike rows measure 102 px with 96 × 86 px covers or fallbacks, including Evening walk. The linked source proof in **T.90** (`Sfgmf`) uses the relationship Table variant and measures 102, 102 and 102 px with a relationship only in the first row. At 832 px the two Hike rows both grow to 118 px because the 212 px metadata lane needs a separate line for the full date. The standard desktop cover stays centred and keeps its size. Stacked T.00, narrow assignments and narrow stages measure 80, 100 and 136 px per row. The 897 px Access log summary retains its 72 px height when details open. All 18 Table review outlines have 8 px clearance on every side. The two 360 px relationship rows and the 511, 512 and 831 px probes each measure exactly 8 px from main content to linked panels. At 100% scale the measured alignment of the printed title and chevron in the saved Pencil render agrees within 0.13 px with the Chromium render of the existing Admin layout rules and bundled Roboto. The isolated source specimen supplies the app reference because the managed preview was unavailable. Runtime behaviour is subject to separate application verification.

**PDF rendering.** Pencil’s PDF exporter previously dropped gradient opacity in the drag hover, directory hover and relationship link specimens. The corrected shapes retain the same solid-alpha encoding. Poppler renders of the current review and verification PDFs match the native Pencil colours within two RGB levels per channel across 30 sampled paint locations. The amber leading indicators match exactly.

**Inherited contrast.** The approved Failed badge text measures 4.16:1 against the raised row. The approved Trail heading measures 3.59:1 against its tinted surface. Both colour pairs are preserved.

## Phase B · Level 1 · Batch P · Finite paging

Open **B · Level 1 → P.00** (`s8q7rY`) in the [canonical Pencil library](admin-components.lib.pen). **P.90** (`LTM3b`) contains the accepted Level 1 `EditorTablePagination` master (`G1OBWO`). The dashed outline marks the complete pager. Results, persistence actions, matching, progress and surrounding surfaces belong to the caller.

| Responsibility | Pager | Caller |
| --- | --- | --- |
| Required controls | Lay out Previous and Next in that order. Show each supplied availability state on the existing neutral outlined button. Keep keyboard focus visible. Both button faces are 94 × 40 px in every layout and state. | Supply accessible scope, button availability and actions. Own current window, independent offsets, requests, errors and recovery when totals change. |
| Optional details | Independently support “Showing 1–12 of 59” and a select labelled “Per page”. The caller supplies the accessible context for result and position ranges. | Supply the range, current size, allowed sizes and a size-change action. Access log and ordered positions allow 12, 20 and 50. Fixed-window Processing and ordinary member lists expose Previous and Next only. |
| Layout | Use one surface-free cluster. Keep 8 px between visible small-button edges after focus clearance. Keep both buttons the same size throughout. Reflow the groups according to their rendered width. | Allocate width and position the cluster in the footer. Existing Access and Processing contexts align it to the end. Order persistence remains outside the pager. |

| Review | Existing use and behaviour |
| --- | --- |
| **P.00** `s8q7rY` | Full and buttons-only instances, first, middle and last pages, inline and wrapped details, and narrow equal-width buttons. |
| **P.01** `j94N0` | Access log. With 12 per page, page 3 starts at result 25. Changing to 20 shows 21–40 and retains result 25 in that window. Same-query refresh keeps the existing results and disables the controls. |
| **P.02** `unlC7` | Ordered positions, buttons-only membership and the disabled position pager during Find in order. A match at position 5 has a 1–9 window in this 26-item example. The save action stays with its existing footer. |
| **P.03** `zFyPG` | A single current-job pager covers both Processing groups. A refreshed empty later window retains Previous. History pages 20 submissions, and each open submission pages 30 jobs independently. Sections use the same buttons at desktop and narrow widths. |

**Verification references.** **P.91** (`ybTB7`) compares 560/561 px for inline fit and 346/347 px for the range and size fitting on one line. These are measurements of the saved example, and a longer range wraps earlier. All 31 button pairs measure 94 × 40 px per face with an 8 px visible gap, including disabled and keyboard-focus states. The size select has a 112 px footprint, with 38 px for the two-digit value. The adverse cases cover independent optional details, focus, same-query failure with retained results, a new query awaiting results, Previous after an emptied Access log page, a clamped registry window and conditions in which the caller hides paging.

**Accepted.** The owner approved finite paging subject to the final wording and equal-size corrections. The saved library passed independent verification after those corrections, including all 21 visible range and page-size labels. All 18 review outlines retain 8 px clearance on every side. The master resolves only approved Button and Select atoms. Native comparison found no changes to the accepted Batch T specimens. Application interaction and accessibility remain separate verification.

Finite paging is closed. Append and Save and advance keep their existing owners. [Approved A6 direction](../../admin-ui-review.md#a6--finding-a-page-or-the-next-item) · [Access log source](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/ApiAccess/AccessLog.tsx#L187-L215) · [OrderedTable source](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/OrderedTable/OrderedTable.tsx#L152-L193) · [Processing source](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/TranslationProcessing/TranslationProcessing.tsx#L464-L502)

## Phase B · Level 1 · Batch P · Applied options and read recovery

Open **B · Level 1 → P.04** (`aXq0o`) in the [canonical Pencil library](admin-components.lib.pen). The dashed outline in the preserved review identifies the complete accepted `AppliedOptions` (`t3hko`), containing the applied summary and its Reset action.

| Responsibility | AppliedOptions | Caller |
| --- | --- | --- |
| Active options | Render the active values and confirmed count, when available, as one status. Use “1 result” or “N results”, including “0 results” after a confirmed zero. When there are no active values, omit the entire summary. | Supply ordered values, confirmed count and Reset. Locations counts its filtered loaded records. Access log counts the matching query. A pre-response fallback zero does not represent a confirmed result. |
| Reset and layout | Use one approved 40 px neutral outlined Reset list button. Keep it adjacent to the text at wide widths and below when the group no longer fits. Use 8 px to the visible button edge and 4 px between status lines. Keep focus clearance. Middle dots join values on the same line. Wrap long values without clipping. | Position the summary and own filter defaults, count availability, fetch identity, persistence and page reset. Edits update local options immediately. Each caller retains its existing read timing. Dismissal keeps changes. Persisted page restoration closes and resets. A reversed date range suspends the read and disables Done. |

**Scoped reads.** Reuse the approved initial loader and inline status. Preserve compact read recovery with an 8 px inset, 8 px message-to-action gap, and the linked neutral small Retry button on a 40 px face. The caller places the feedback at the failed scope and supplies the existing retry. For invalid dates, the list uses the approved error Alert without Retry. Its softened title measures 9.70:1 on the inset surface and preserves the existing validation copy. The initial Admin page gate owns its loading and aggregate failure display. A same-query refresh and its failure keep available data. A new query can load or fail while it has no rows. A valid settled empty response owns its empty or no-match copy. A batch read can fail inside one open history entry while neighbouring entries remain usable. Search owns its existing query, Clear and Retry. Session reauthentication stays with the shell, and write feedback and the options dialog keep their own review gates.

| Pencil location | Review evidence |
| --- | --- |
| **P.04** `aXq0o` | Isolated wide and narrow component and consumer contract. |
| **P.05** `R5uyYj` | Locations and Access log with populated, unfiltered empty, filtered zero and invalid-date cases. Approved relationship panels and paging appear as context. |
| **P.06** `l6pZXQ` | Retained and new-query reads, initial loading, a failed Search query and an independent History batch error. |
| **P.92** `QDRoz` | Source, 507/508 px fit threshold for the measured English example, long text at 360 px, delayed and reduced-motion loading, aggregate read failure and the session boundary. |

**Independent saved-design checks passed.** All 14 linked units have one 1 px dashed outline with 8 px review clearance. The Reset faces measure 100 × 40 px with an 8 px visible gap in both arrangements. Wrapped status rows have a 4 px gap. The compact error specimens preserve the 8 px inset and action gap, including the full Retry focus area. The comparison found the earlier approved boards unchanged.

**Accepted and closed.** The owner approved the applied options and scoped read recovery review at `3def04b` without changes. Show active values immediately and include the result count once it is known. A confirmed zero shows “0 results”. Browser accessibility and interaction checks belong to implementation.

[AppliedOptions source](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/EntityList/ListOptions/ListOptions.tsx#L250-L278) · [Locations source](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/Locations/Locations.tsx#L22-L65) · [Access log source](https://github.com/knuhol/knut-vandrar/blob/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src/app/admin/ui/ApiAccess/AccessLog.tsx#L109-L220) · [Read coverage and owner decisions](kv-74-recovery/patterns.md)

## Phase B · Level 1 · Batch E · Entry and anchored primitives

Open **B · Level 1 → E.00** (`aHeqv`) in the [canonical Pencil library](admin-components.lib.pen). The two accepted Level 1 components have no required B-level children.

| Component | Owned presentation | Consumer responsibilities |
| --- | --- | --- |
| `EditingTextField` (`r85J4d`) | Markdown only. One master contains the approved multiline TextField, the preview toggle and an optional rendered preview underneath. Leave 8 px between the visible textarea and button. Keep the input mounted and respect caller row bounds as content grows. A trim-only acknowledgement preserves the focused text buffer and caret until blur. | Supply Markdown value, row bounds, accessible label, language and field state. The surrounding editor owns its label, language tabs, comparisons, validation and persistence. Ordinary text and optional flag prefixes use TextField directly. |
| `AnchoredPopover` (`MCnhf`) | Required anchor reference and arbitrary content region. The overlay surface fits the viewport and scrolls inside its allocated bounds. Keep the established overlay token and corner radius. | Supply the existing position, viewport clearance and width cap, trigger, content, opening and dismissal policy, and focus placement and return. Translation retains its status anchor, 4 px offset, 12 px viewport margin and 352 px cap. Wand retains its field/readout/heading anchor, 8 px gap, 16 px viewport margin and 374 px cap. It can move above its anchor. Their commands, state, permission rules and inner content belong to their consumers. |

| Pencil board | Scope |
| --- | --- |
| **E.00** `aHeqv` | Existing multilingual Summary with Czech, English and Swedish selectors. The same Czech draft demonstrates the closed and open preview. |
| **E.01** `B0r6Su` | Translation shows Not approved in isolation and Approved below its trigger. The flag sits 8 px beside the language name. Both states have 16 px visible gaps from the language identity to the badge, the badge to the command face, and the face to metadata. The 304 px specimens show stacked metadata. Wand shows the same overlay contract above the field. |
| **E.02** `wc1V9` | Verification evidence for numeric, date, and local-time entry, including stage completion and repeated-hour offsets. |
| **E.03** `dRhq5` | Verification evidence for months, rating, credential permissions and queries. |
| **E.90** `Y6N9aq` | Sources and adverse evidence for narrow Markdown, popup scrolling, keyboard return, width caps, month fit, otherwise empty/unrated states and locked or masked controls. |

The scalar, month, rating, choice and query specimens preserve the distinct existing controls. The 44 px month controls have 4 px gaps. Seven fit at 332 px of usable width and six fit at 331 px. Months retain unspecified, enabled empty and selected states. Ratings retain half-step values, zero, N/A and unrated. A credential write grant selects and locks Read hikes and keeps the reason beside that option. Existing dialog, date parsing, time-zone resolution, search and save behaviour remain with their current owners.

**Informational pairs.** Reuse the standalone presentation with left-aligned columns, a shared label width within the panel, 8 px column separation and 4 px row separation. Use secondary labels and primary values on the inherited surface. Size the shared track to the longest English label at the established text style. The 128 px track accommodates Freshness, AI configuration, Model and Generated at on single lines, with values starting at 136 px. Expand the overlay within its existing cap when the viewport permits. When there is insufficient width for both tracks, stack each label and value on the same left edge. Approval appears with its action. The Table detail and labelled read-only field contracts retain their distinct roles.

**Saved-design checks.** Both approval states use three 16 px visible gaps. The four metadata rows stay on single lines in the 336 × 236 px bounded popover, with a 66 px scroll extent. Its 304 px counterpart stacks the metadata pairs. All 84 single-line square slots retain the contour-matched divider and 48 px input height. Passive paint uses the standard border token and both square flag presentations measure 24 px.

**Accepted and closed.** E.00 and E.01 show the accepted Level 1 compositions. The shared controls and square-prefix frames record the scoped atom corrections. E.02, E.03 and E.90 retain verification evidence. The inherited inline field-help error colour `#DF2638` measures 3.99:1 against the content surface `#121212` at 18 px regular. Live interaction and accessibility checks belong to application implementation.

[Entry and anchor decisions](kv-74-recovery/decisions.md) · [EditingTextField](https://github.com/knuhol/knut-vandrar/blob/ae667238d862552d6c065038ec35934c31a1036e/frontend/src/app/admin/ui/EditingTextField/EditingTextField.tsx) · [DateTimeField](https://github.com/knuhol/knut-vandrar/blob/ae667238d862552d6c065038ec35934c31a1036e/frontend/src/app/admin/ui/DateTimeField.tsx) · [TranslationPopover](https://github.com/knuhol/knut-vandrar/blob/ae667238d862552d6c065038ec35934c31a1036e/frontend/src/app/admin/ui/TranslationPopover/TranslationPopover.tsx) · [WandSourcePopover](https://github.com/knuhol/knut-vandrar/blob/ae667238d862552d6c065038ec35934c31a1036e/frontend/src/app/admin/ui/WandSourcePopover/WandSourcePopover.tsx)

## Phase B · Level 1 · Batch M · Staged and previewed media

Open **B · Level 1 → M.00–M.01** in the [canonical Pencil library](admin-components.lib.pen). Both candidates use atoms and ordinary internal elements. The gallery, logo editor, Hikes directory and route examples provide context.

| Candidate | Owned presentation | Consumer responsibilities |
| --- | --- | --- |
| `PendingUploadRow` (`VreuL`) | A staged filename in IBM Plex Mono, optional inline validation and one linked compact Button. Use 4 px between filename and error. The line uses the available width, breaks long names and moves the whole action below when needed. Leave 8 px from the filename and issue track to the visible action face, including when stacked. Preserve the Button’s 40 px face and its focus clearance in every state. | Supply the file name, validation result, action callback and availability. Gallery uses Remove and ResourceImage uses Cancel. The parent owns the picker, file limits, row placement, preview results, persistence, pending progress and retry. |
| `ImagePreview` (`X1qWy`) | A passive viewport with aspect-ratio-preserving contain or cover fitting and clipping. It can render a caller-supplied passive fallback. | Supply the source, accessible text, dimensions, fit, and the visibility or fallback policy. The gallery tile owns focus, selection, overlays, caption and commands. The directory owns its link and stable fallback footprint. The logo editor owns staging, confirmation, write results and version-specific preview suppression. |

| Pencil location | Review and verification |
| --- | --- |
| **M.00** `j31UEO` | Isolated staged row, Gallery Remove, Logo Cancel, inline validation, busy removal and long names at narrow width. Dashed outlines identify the representative reusable units. |
| **M.01** `D1Uyo` | Isolated contain and crop, selected Gallery thumbnail with independent cover states, Hikes directory fallback and narrow logo controls. |
| **M.90** `f2rN6h` | Sources, 297/296 px keyboard-focus probes, interrupted Gallery upload and eligible retry, staged replacement and removal, hidden failed logo preview, and route staging evidence. |

**Saved-design measurements.** The measured file and Remove example fits inline at 297 px and stacks at 296 px. Both retain an 8 px gap to the 40 px command face and the full focus clearance. The Gallery thumbnail keeps 4 px around the Cover pending badge horizontally. The Hikes directory comparison keeps 96 × 86 px cover and fallback footprints in 102 px rows with 4 px between rows. Live upload and preview behaviour are implementation checks.

**Scoped progress.** The active request’s file index is an ordinal. Show it with the existing indeterminate save treatment. An acknowledged upload leaves the staged list. A validation rejection remains inline and is excluded from subsequent upload attempts. A transport interruption leaves the current and unattempted eligible files staged. Existing Save photos retries that remaining work. Saved files and acknowledged order are retained. The separate measurable-progress review stays in Batch S.

**Visual boundary.** A location’s saved logo remains visible during a staged replacement unless its current image revision fails to load. Gallery cover status, featured status, selection and persistent deletion retain their current owners. Route preview requests, ZIP ordering and the GPX-only optional Plotaroute JSON companion remain evidence for the later route-preparation review. The pending file row does not establish a route-field master.

[Pending row](https://github.com/knuhol/knut-vandrar/blob/df7fc7a30c8a50eac38bef6247b65c3ee72854c8/frontend/src/app/admin/ui/PendingUploadRow/PendingUploadRow.tsx) · [Gallery](https://github.com/knuhol/knut-vandrar/blob/df7fc7a30c8a50eac38bef6247b65c3ee72854c8/frontend/src/app/admin/ui/GalleryEditor/GalleryEditor.tsx) · [Logo editor](https://github.com/knuhol/knut-vandrar/blob/df7fc7a30c8a50eac38bef6247b65c3ee72854c8/frontend/src/app/admin/ui/ResourceEditor/ResourceImage.tsx) · [Hikes directory](https://github.com/knuhol/knut-vandrar/blob/df7fc7a30c8a50eac38bef6247b65c3ee72854c8/frontend/src/app/admin/ui/EntityList/Hikes/Hikes.tsx) · [Route staging and preparation evidence](kv-74-recovery/coverage.md)

## Phase B · Level 1 · Batch 5

**Preservation checkpoint.** Batch 5 as a whole remains unaccepted. The preserved [revision `f8dc30a`](https://github.com/knuhol/knut-vandrar-design/commit/f8dc30aa093f4246f5e1ebc9a11607ea51aa7cd6) contains the original B5.00 review and B5.90 provisional sources. The library retains B5.01–.07 as historical specimens. Batch T uses the Table source and consolidates the former TableCell presentations as private structure.

### Visual decisions at the preservation checkpoint

The [current Batch T contract](#phase-b--level-1--batch-t) records the later table-wide height, title-chevron and unsaved-row corrections. The rules below describe the preserved Batch 5 record.

- **Table geometry.** Keep one 64 px entity-row minimum. Equivalent single-line rows share that height, and taller content drives expansion. Centre the cells vertically. Use 8 px internal padding and content spacing, with 4 px between ordinary rows and cell tracks. Keep Draft and Unsaved inline. Hover, selection and status treatments use the same geometry.
- **Relationship panels.** Use 8 px gaps between adjacent panels in both directions inside and outside tables. Align adjacent panels at their top edges and centre the complete content group within each panel. Use equal 8 px visible block insets inside the outline. Static headings use the existing 26 px line and a 6 px heading-to-track gap. The collapsed and expanded disclosure header uses the same 68 px track. With 9 px Pencil layout insets accounting for the 1 px outline, the approved 86 px resting panel and 36 px record links are retained. The entity icon centres on the heading's first line. The disclosure chevron centres on the full heading/count group. Existing chevron styling, independent hover areas and 8 px gaps between interactive surfaces are preserved.
- **Tertiary actions and outlines.** Reorder position and overflow actions have transparent resting faces and retain their 48 px targets and approved hover, focus and disabled treatments. Persistent selection uses the selection surface and indicator. A thin outline in the ordering specimen identifies the current **Find in order** result. The focus ring identifies keyboard focus on the active target. Use surface and spacing for other row boundaries.
- **Empty and recovery states.** Use 8 px visible padding on all four sides and an 8 px gap between message and action. Align the button's visible outer edge with the message. Keep the approved button face and its complete focus clearance.
- **Entity links.** Centre the muted Tabler navigation chevron on the title and leave 8 px before the visible glyph. Match the application's 15 px icon box and standard 2-unit Tabler stroke. The Pencil crop preserves the visible icon proportions and measures the spacing at its side. Preserve the existing title overflow and independent link targets.
- **Expansion.** A continuous record surface includes the summary and detail. Place detail directly below the summary. Use 24 px total leading padding on desktop and 16 px in the narrow Access log and translation-job specimens. Content drives height. The approved nested information surface is the intentional exception to the general continuous-background treatment.
- **Nested informational values.** Use a continuous `$overlay` label column and a continuous `$shell` value column, with one 4 px radius around the complete table. Centre labels and values vertically. Use 8 px cell padding and flush rows and columns. Keep muted Atkinson Hyperlegible Next labels, primary Atkinson Hyperlegible Next prose, and primary IBM Plex Mono technical values. Both value roles share their surface. B5.07 uses a 152 px label track on desktop and 124 px on mobile. Long values wrap in the remaining track. Batch 1 read-only form fields retain their approved form contract.
- **Translation-job hierarchy.** Place model, date and disclosure cue in the first line, with submitted, completed and failed counts below. The expanded detail gives the entity, field, language and status. Failed counts and statuses use the semantic error colour. Centre Retry on the detail group. Preserve the mobile treatment as the feature composition reference. The desktop reference follows the same information order and semantics.
- **Middle dots.** Use them only between present items that share a rendered line. Omit the dot when its items occupy separate lines. This applies throughout Standard Admin. [Foundations](foundations.md#reading-and-orientation)

### Preserved designs and verification

| Pencil location | Evidence at this checkpoint |
| --- | --- |
| **B5.01** `GkIj5` | Hikes and Locations, including wide and narrow relationship groups. B4 showcase groups outside tables also use the restored 8 px spacing. |
| **B5.02** `y5Dd4` | Page locale entries and translation configurations, including the muted inline chevron, title/flag alignment and inline Draft. |
| **B5.03** `KKRKM` | Tags and registry order, including the current order match and borderless direct position action. |
| **B5.04** `VGRui` | Access log with continuous expansion and responsive nested information. The translation-job feature references are desktop `adyj5` and mobile `cKj4o`. |
| **B5.05** `Y0dQxa` | Inline assignments, stage movement and menus, and the selected member editor. Existing stage specimens are retained for the audit. |
| **B5.06** `jRpbP` | Search and retained results, initial load, empty, no-match, and request failure. |
| **B5.07** `so8Bd` | The approved two-column informational treatment with matched desktop and mobile examples. The earlier unapproved comparison remains in Git history. |

The mobile translation hierarchy and informational treatment are approved visual decisions. The desktop translation reference and other rendering corrections are preserved as specimens. The [approved recovery plan](kv-74-phase-b-plan.md) governs classification and subsequent batches. Batch 4.09’s relationship overflow comparison remains a prior open decision.

Verification uses the saved Pencil geometry and visual specimens, with current Admin source as the behavior and chevron reference. The original owner decisions and existing functional contracts remain the basis for caller behavior. [KV-74 owner decisions](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system)

## Earlier application and Field references

The remaining inventory, measurements and screenshots document the earlier synchronization and the separate Field workspace. The synchronization baseline is application revision `ec99a2d6eca14db69c29eb0fbe142f6459a63884` from `knut/kv-48-translation-management-audit-and-workflow`. The owner-approved Locations directory remains the reference for listing density and relationship interactions. [Admin UI guidelines](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/docs/admin-ui.md)

- [Admin library](admin.lib.pen) holds the editable foundations, form controls, shell, directory rows, editor sections, persistence, Field and translation workflow controls.
- [Reference screens](reference.pen) holds desktop and mobile examples for standard admin and Field. Its component source and variable snapshots travel with the document. The original KV-37 browser captures are kept in a separate page and use relative paths into [captures](captures).
- [KV-48](../features/kv-48.pen) holds translation queues, configuration and assignment workflows, processing, permissions and contextual editors on a single canvas. The feature keeps editable local component sources so its instances resolve independently.

## Component inventory

| Pencil components | Accepted source |
| --- | --- |
| Dark surfaces, Roboto, focus, buttons, chips and control dimensions | [AdminTheme](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/AdminTheme.tsx), [admin.css](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/admin.css) |
| Entity icons, route provenance, lifecycle, publication and readiness | [palette](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/admin/palette.ts), [entities](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/admin/entities.ts), [LifecycleStatus](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/LifecycleStatus.tsx), [DraftBadge](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/DraftBadge.tsx) |
| Wordmark, sign-in, desktop sidebar, mobile header and drawer, environment labels | [WordmarkArtwork](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/brand/WordmarkArtwork.tsx), [AdminBranding](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/AdminBranding.tsx), [Login](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/Login.tsx), [AdminShell](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/AdminShell.tsx), [AdminNavigation](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/AdminNavigation.tsx), [EnvironmentIndicator](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EnvironmentIndicator.tsx) |
| Workspace headers, listing rows, thumbnail fallback, zero counts, named links, independent disclosures and list options | [ResourceListHeader](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/ResourceListHeader.tsx), [DirectoryParts](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EntityList/DirectoryParts.tsx), [Relations](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EntityList/Relations.tsx), [LocationRow](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/Locations/LocationRow.tsx), [Hikes](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EntityList/Hikes.tsx), [ListOptions](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EntityList/ListOptions.tsx) |
| Horizontal and stacked field rows, validation, read-only values, entity panels, date comparison and save feedback | [EditorFieldRow](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EditorFieldRow.tsx), [adminFormLayout](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/adminFormLayout.ts), [EditorPanels](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EditorPanels.tsx), [EditorComparison](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EditorComparison.tsx), [PersistenceControls](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/PersistenceControls.tsx) |
| Numbered accordion header, readiness and dirty states, side index and sticky disclosure | [EditorSection](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EditorSection.tsx), [EditorSections](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/EditorSections.tsx), [SectionIndex](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/SectionIndex.tsx), [UnsavedBadge](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/UnsavedBadge.tsx) |
| Consequential confirmation and contextual alerts | [AdminDialog](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/AdminDialog.tsx), [AdminConfirmation](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/AdminConfirmation.tsx), [AdminMessage](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/AdminMessage.tsx) |
| Ongoing hike identity, overview, distance progress, overnight summary and live tracking | [FieldWorkspace](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/field/FieldWorkspace.tsx), [FieldReadings](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/field/FieldReadings.tsx), [OvernightOverview](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/field/OvernightOverview.tsx) |
| Translation workspace headers, tabs, parent links, queues and submissions | [TranslationWorkspaceParts](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/TranslationWorkspaceParts.tsx), [Translations](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/Translations.tsx), [TranslationProcessing](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/TranslationProcessing.tsx) |
| Translation field indicators, status forecasts, popovers and protection | [ManagedTranslationField](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/ManagedTranslationField.tsx), [TranslationPopover](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/TranslationPopover.tsx) |
| Model selection, deprecation, glossary, assignments and manual persistence | [TranslationConfigurations](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/TranslationConfigurations.tsx), [PersistenceControls](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/PersistenceControls.tsx) |
| In-button keyboard shortcut hints and Markdown previews | [ShortcutButton](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/ShortcutButton.tsx), [AdminMarkdownPreview](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/frontend/src/app/admin/ui/AdminMarkdownPreview.tsx) |

## Typography and variables

The dark admin theme uses Roboto for standard and Field administration. Primary text is white and secondary text is white at 70% opacity. The library stores both as semantic colour variables. Keep independent variable roles for entity identity, provenance, publication, lifecycle, persistence and validation.

| Theme role | Size, line height and weight |
| --- | --- |
| Workspace title | 24 px, 1.35, 500 |
| Section heading and dialog title | 20 px, 1.4, 500 |
| Listing name and panel heading | 18 px, 1.4, 500. Semantic panel headings use 600. |
| Body, form values and labels | 16 px. Body uses 1.5 and outlined inputs use 1.4375. Required labels use 500 and optional labels use 400. |
| Relationship names | 16 px, 1.4, 400 |
| Secondary text, metadata, chips, captions and shortcut hints | 14 px, 1.4, 400 |
| Standard buttons and tabs | 16 px, 1.5, 500. Small actions use 14 px, 1.4, 500. |

The geometry variables include `relationship-width` (288 px), `required-field-border` (2 px), `corner` (4 px), `control-height` (40 px), `action-height` (44 px), `tab-height` (48 px), `panel-gap` (12 px), `field-gap` (8 px) and `field-row-gap` (16 px). The outlined input’s content padding is measured from the inner edge. The required leading border consumes one extra pixel at the start inside the same control box. Keep the 3 px panel accent visually stronger than the 2 px field accent.

## Form and interaction conventions

Required fields use medium primary labels and the containing panel’s semantic border colour. Outside a semantic panel, use the neutral accent. Optional fields use the standard outline and regular secondary labels at the same size. Omit asterisks. Use sentence case and derive required status from the implementation, including the translation policy. The Field accommodation control has an optional name label and a required type selector. Its integrated outline carries the hike accent, and its 56 px combined control keeps the icon and text aligned.

Hover highlights the full contour and restores the semantic edge when the pointer leaves. Keyboard focus thickens the enclosing outline to 2 px and uses the admin focus colour. The required leading edge retains its semantic colour in the verified focus example. Error uses the validation colour and a visible message. The Field validation example retains the semantic leading edge. Keep the disabled palette and the original control dimensions. Read-only form values use the same value size at the adjacent label and control tracks.

Use 160, 240, 320 and 480 px tracks for compact through wide inputs. Use the full available width for long-form text and keep Preview Markdown adjacent to its editor. Available group widths of at least 640, 480 and 360 px use label tracks of 160, 128 and 112 px respectively. Stack labels when there is insufficient room for a usable control. Maintain 16 px between tracks, 8 px between rows and 12 px between panels.

Use the 288 px linked-entity panel width on wider layouts, limited by available width. In compact layouts and constrained directory columns, let cards fill their track. Put semantic entity colour on the icon and accent edge and use the standard link text colour. Preserve independent relationship links and disclosure targets.

Keep stable page titles and the navigation groups Content, Translations and System. The shell switches from the 248 px sidebar to the mobile header and 224 px drawer below 900 px. Locations relationship tracks reflow at 512 and 832 px of directory width. The 224 px editor section index sits beside the editor at 1316 px of available width. Field uses a dedicated centered workspace up to 640 px wide. Keep mobile tabs on a single horizontally scrollable line.

Show the current device’s keyboard hint inside **Save and next** using the shared shortcut-capable button. The caption displays Command + Enter on macOS and Ctrl + Enter elsewhere, with touch-only layouts hiding it. Preserve button size during persistence, show the operation bar above the editorial form and keep the draft visible when a save fails. Pencil represents static interaction states. The application supplies scrolling, focus restoration, loading and writes.

## Translation languages and status transitions

Show English, Czech and Swedish in full-language editors and lists. Show Czech then Swedish when a control displays only target languages. Shared settings precedes the target-language configuration tabs. Queue comparisons present the English source first and stack Czech above Swedish at every width.

Both human editorial queues share the **Saved → After saving** layout. At desktop width the saved track is 200 px at the default text size, followed by a 16 px arrow and 6 px gaps on both sides. The anticipated track takes the remaining width. When space is constrained, split the available space on either side of the arrow equally. At a 390 px viewport, the 316 px comparison gives each state a 144 px track. Keep both 28 px flag controls and the arrow aligned at the top. Keep labels and status text at 14 px in the reference examples, allowing lines to wrap inside their columns. Use the same positions across all statuses. The desktop and mobile examples in the library and reference screens show short and wrapped labels.

## Verification

The synchronization comparison ran the accepted frontend in Chromium with isolated synthetic API responses. Desktop at 1440 px and mobile at 390 px covered sign-in, the short and long human editorial layouts and Field overnight review. Measurements included Roboto, required contours and label weight, hover and keyboard focus, a 288 px desktop owner card, a 48 px scrollable mobile tab strip, a 44 px save action and its touch-only shortcut treatment, and the 640 px Field desktop shell. A synthetic deprecated model and a browser-intercepted validation error verified the configuration warning, required and optional labels, the 56 px accommodation control and preservation of the draft on error.

The historical capture board records production sign-in and the earlier KV-37 fixture. It documents the provenance of the original designs.
