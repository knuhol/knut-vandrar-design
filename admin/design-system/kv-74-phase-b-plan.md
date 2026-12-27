# KV-74 remaining design execution plan

**Recovery plan approved. Batches T, P, E, M and K Level 1 closed.** The owner accepted the recovery architecture and sequence at planning commit `56523dd` and separately authorised **T · Complete-table foundation** from the `6a78e56` handover. The owner accepted Batch T with its final 8 px relationship-section correction, both Batch P slices, and Batch E with its final corrections. Batch 5 remains unaccepted as a whole. The baseline is the [preservation checkpoint](https://github.com/knuhol/knut-vandrar-design/commit/f8dc30aa093f4246f5e1ebc9a11607ea51aa7cd6), the [verified audit](kv-74-recovery/README.md) at documentation checkpoint `83fa87d`, and application [d30a5bc9](https://github.com/knuhol/knut-vandrar/tree/d30a5bc92a69e39c4cbe7a076ebcab8d67994e12/frontend/src). Recheck relevant application changes at batch intake. Linear owns owner decisions and status. The [canonical Pencil library](admin-components.lib.pen), its adjacent contracts and [library guide](README.md) own accepted designs. This plan owns proposed boundaries, remaining scope and acceptance. The audit remains historical.

## What the original plan missed

| Original plan and execution evidence | Correction |
| --- | --- |
| `6260564` correctly called out whole-field sizing, group actions, independent readiness, row/relationship anatomy, paging vs search, pickers and scoped saves. Batches 1–3 resolved several of these. The plan lacked a responsibility map for the surrounding content plane, sibling grid, sticky offset and allocated loading space. SurfaceLayout arrived late in B4 through `e29bf7b`, `481b5a7` and `5a38e95`. | Reconstruct the parent, including empty/loading siblings and where its geometry ends, before designing any child. Retain the accepted SurfaceLayout and distinguish semantic panels, tab joins and shell/navigation ownership. |
| Identity, disclosure, fields and relationships were identified but under-specified for actual slots, interaction boundaries, narrow sizes and exceptional states. The original organisation plan deferred page coverage. Month and rating, translation/automation popovers, staging, partial saves and conflict/paid consent lacked explicit coverage checks. | Use the trace below and verify state ownership with composition exercises before scheduling work. Preserve actual behaviours even where the target keeps the rendering and parts local. |
| The original lowest-level wording encouraged extracting internals, as with the proposed Tab at `447005c`. `40e9a17` corrected the definition and `c239eac` retained TabStrip whole. The B5.90 proposals still leave Table/Cell dependency ambiguous. | Count mandatory reusable dependencies, including typed slots. Keep meaningful independent units whole. Resolve Table/Cell before any reusable collection or ordered assembly. |
| Batch 5 already named separate paging, ordering and filter decisions, but its boundaries allowed entity-specific specimens and provisional fragments to become the review units. `fa19a6b`, `04c98a0`, `bde34c9` and `f8dc30a` reused board identifiers as concepts changed. | Preserve the complete specimens with revision and node references. Split the work by reusable responsibility and review complete tables. Each independent requirement gets a contract or an explicit private/C disposition. |
| The plan required geometry checks and meaningful reuse. Relationship spacing, truncation and alignment needed corrections at `03fe3df`, `80fb397` and `3666e35`. B5 also needed complete-table and geometry corrections. Asking for acceptance exposed objective defects that should have been caught beforehand. | Make saved-render inspection and measured geometry an independent pre-owner gate. Fix objective defects and repeat verification. Do not treat unresolved assets as a passed visual check. |

These assessments distinguish missing analysis, planning carry-through and execution divergence. The [fault evidence](kv-74-recovery/evidence.md#where-the-chain-broke) documents the chain, including why the early viewer omission does not explain it.

## Scope, approval and dependency rules

Start from established Admin hierarchy, compactness, layout and workflows. For each change record the least applicable delta: **1** unchanged reuse, **2** approved theme/token adoption, **3** measured geometry or responsive correction, **4** architectural consolidation preserving presentation, **5** substantive visual redesign with explicit owner approval and evidence that smaller changes fail. These can apply independently to the same component. Business rules, validation, conditions, permissions, focus semantics and write effects stay with the existing owners. A common component does not imply a common page layout. Field, public design, app code, publication, cleanup and new tooling are excluded.

Phase A owns Foundations and independent atoms. Phase B owns reusable units with a concrete reuse case. B level is one plus the highest **mandatory** B dependency, or Level 1 if there is none. Generic content and optional caller composition, private tracks, roles, controls, review specimens and recursive growth do not increment the level. A required named component counts even when supplied via a slot. Record actual required children in each contract and prohibit cycles. Level assignment below is a proposed contract boundary. Keep a slice at its true level if a dependency is established. Obtain explicit owner acceptance of the full lower level before designing a higher one, and approval of the concrete batch scope before execution. Introducing a deeper level or changing an accepted boundary requires owner approval. Preserve closed levels, batches and decisions unless the owner explicitly agrees otherwise.

<a id="whole-field-width"></a>

## Approved and retained work

- **Closed, no redesign.** Foundations and all accepted A masters, Batch 1 `EditorFieldRow`, `EditorChoiceGroup`, `EditorReadOnlyFields`, Batch 2 `EditorActionGroup`, Batch 3 standalone readiness principle with zero masters, and Batch 4 `RelationshipPanel`, `Breadcrumbs`, `TabStrip`, `EditorSectionIndex`, `SurfaceLayout`. Use the [library acceptance records](README.md#approved-atomic-components) and Pencil IDs there for exact contracts.
- **Integration checks only.** Check actual field space with indicators and help, action wrap and destructive exception within the parent, SurfaceLayout loading size and isolated siblings, the flush tab/index joins, and relationship alignment and fit. Retain accepted metrics. B4.09 name/metadata overflow remains open. Test the existing title and joined roles first. Route template Owner badge colour and Current selection redundancy remain page-context decisions. Keep similar-tag validation as the existing Tags workflow.
- **Batch 5 accepted visual decisions.** Keep all [recorded geometry and treatments](README.md#approved-visual-decisions), including relationship spacing, entity identity/links, nested information and the mobile job hierarchy. The corrected desktop job, other preserved frames and the Table/TableCell masters are unaccepted execution specimens or provisional boundaries. Preserve the entire `f8dc30a` visual checkpoint and reference B5.00 `yAUOE`, B5.90 `QAK9K` and B5.01–.07 by revision plus node. Use entity, log and translation-job showcases as Phase C evidence. History remains excluded as a visual model for the log. Verify unresolved covers and flags in a resolving render before certifying those specimens.

## Component architecture

The following join key resolves the [40 historical pattern references](kv-74-recovery/patterns.md). It groups references by the responsible contract or existing owner. In each row the named sources justify reuse. Required reusable dependencies are explicit. Unspecified content slots are optional or caller-provided, and consumer-specific predicates, data, copy and persistence stay with the consumer. Listed states and fit cases are contract requirements for planning; accepted metrics stay in Pencil. **Keep** means reuse an accepted contract, **retain** means existing owner or private structure, **propose** means an unaccepted B boundary. Batch keys link to the roadmap below.

| Audit key | Contract, reuse evidence and classification | Slots, geometry, states and ownership | Disposition |
| --- | --- | --- | --- |
| F0, A0 | Foundations and A, keep. `AdminTheme`, Fields, Login and all Standard Admin callers | Theme owns roles and tokens. Use accepted variants for message, focus, selection, progress, labels, states and controls as shown in the library. Caller owns content, semantics and placement. | Closed. Verify fit at consumers. |
| L1 | SurfaceLayout B1, keep. EditorWorkspace, AdminPage and tab content | Required arbitrary children. Surface and grid, shared inset, optional local loader/label and unchanged allocated bounds. Caller supplies allocation, loading and retained refresh. | Closed. Verify in G. |
| L2 | EditorPanels, retain existing semantic panel anatomy and C sibling arrangement. EntityEditorPanels, HikeFields, Garmin and MapShareSettings justify shared presentation | Title/accent and optional body/help/action retain their source owner. Preserve sized, stacked and unequal adjacent panels, disabled context and local heights. Use SurfaceLayout only where its contract applies. | G checks existing boundary. Propose a separate B contract only if equivalent anatomy has no supported existing owner. |
| L3, L7 | AdminNavigation and existing affordances, retain at B1 where independently reused. Shell, shortcut, guard and scroll behaviour remain their owners or C | Existing destinations, selection, responsive rail/drawer, safe area, sign-out, modified links, focus return and interrupted transitions. No new shell or focus widget. | G, C. |
| L4 | Breadcrumbs B1 keep. Propose AdminHeader family B2 consuming Breadcrumbs or EditorActionGroup where required. ResourceListHeader, EntityHeader, TranslationWorkspaceHeading | Required title, optional identity/status/description/relations and applicable actions/trail. Header owns arrangement and wrapping, action group owns internal gaps. Parent owns saved vs unsaved identity, link destinations, command rules and filter placement. | G. |
| L5, L6 | TabStrip and EditorSectionIndex B1 keep. Propose EditorSections B2 for repeated index-led section structure in ResourceEditor, TrackCollections and Garmin | Indexed contract requires EditorSectionIndex. Section summary, numbering, readiness/dirty and disclosure coordinate under existing owners. Optional local content, unindexed form stays local. Parent owns allocated extent, sticky joins and fragments. Preserve mounted drafts, validation reveals, scroll reservation, focus-before-open, interruption and disabled destination rules. | G. No SectionReadiness master. |
| I1 | EditorFieldRow and EditorReadOnlyFields B1 keep. HikeFields, Garmin, Credentials, StageCompletionsEditor | Required label and input/value, optional indicator, help, accessory and issue. Accepted whole-field widths and label tracks apply. Caller supplies width and field rules. Check short numeric, long label, dates, read-only and ring clearance. | Closed visual contract. H verifies users. |
| I2 | Propose EditorFormGroup B2 where coordinated rows are needed across editors. Preserve EditorComparison axes in C | Requires accepted labelled rows in the coordinated variant. Group owns shared tracks and group issue. Caller chooses axes, comparison order and proportions. Optional indicators/attachments, horizontal to stacked with label association. | H. No mandatory comparison master. |
| I3, I4 | Accepted EditorChoiceGroup B1. Existing NumberField and DateTimeField, MonthField and RatingField remain their respective controls. Shared where current reuse warrants, without new generic selector | Keep units and partially typed values, local date vs instant, both offsets, nonexistent hour, dependent options, empty month vs unspecified and ratings zero/N/A/unrated. Compounds that require the accepted labelled row belong to B2; scalar entry remains A plus owned internals. | E, H. Check fit and state support before proposing extensions. |
| I5, I6, I11 | ReferenceField, TagSelector, existing query input. Keep separate selection contracts. HikeImport, TrackCollections, HikeFields and tag assignment/membership | Reference updates draft without Add, retains off-page identity, clears invalidated results and offers scoped retry. Tags stage or commit only via existing Add/Move and retain failed query. Field chrome uses A. Required labelled row or action group makes the containing composition B2. Query text, minimum/debounce, pagination and results stay with owner. | E then H. Avoid a new common search master. |
| I7 | ManagedTranslationField B3 and TranslationPopover B2. Shared managed fields in hike, location, tags and nested record editors. Use TranslationPopover in its existing field and queue contexts. | ManagedTranslationField requires B1 EditingTextField for Markdown, EditorFieldRow in its supported label mode, and TranslationPopover B2 for language actions. Ordinary text uses the TextField atom. TranslationPopover requires AnchoredPopover B1. Required language/value association, optional source comparison, read-only/protected and retired or failed action states. Preserve simultaneous short and switched long fields, source first on narrow and independent metadata/text writes. Caller owns eligible languages, provenance and draft. | E verifies B1 anchored presentation, H reviews B2 language actions and then the B3 field after Level 2 acceptance. Queue arrangement remains C. |
| I8 | Markdown EditingTextField B1, used by record body, Summary and managed Markdown. Retain AdminMarkdownPreview as its private preview part. | Approved textarea, local preview toggle and optional rendered preview. Ordinary entry and the optional language prefix belong to the TextField atom. Preserve focused/caret behaviour, saved normalisation, long wrapping and hidden drafts through caller language switches. The consumer owns language tabs, outer label and save layout. | E verifies the B1 Markdown editor, H applies it in fields and groups. |
| I9 | HikeAutomationIndicator B2 uses the common AnchoredPopover B1. Keep WandSourcePopover as its private content unit because it has no independent caller. Use hike route, geography and other field/section automation as reuse evidence. | Indicator supplies scoped evidence and requires AnchoredPopover in its supported menu mode. Preserve availability vs retained evidence, ranked choices, protection, selected source and narrow position/focus. Caller owns provenance, field/section scope and writes. BulkWandActions remains separate, using standard confirmation for affected scope. | E verifies B1 anchored rules, H verifies B2 indicator. J handles existing bulk confirmation. |
| I10 | IconPickerDialog, shared among tag, member and achievement flows. Propose B3 with required AdminDialog B2 | Body owns searchable responsive glyph grid, bounded scroll, incremental results and tentative choice. Dialog/action contracts own dismissal and order. Explicit Use, no-match, invalid and return focus. Caller owns identifier and commit. | J. Creation selection cards remain a separate owner question. |
| R1–R4 | Propose Table B1 for DirectoryParts, AccessLog, OrderedTable and TranslationConfigurations. Propose nested informational presentation as a Table-supported mode, with no separate master unless independent reuse is demonstrated. | Shared tracks, header association, minimum row and one inset. Required column/row content and accessible associations, optional actions/expanded detail. TableCell is private structure with identity/text/content/control variants. Layout survives with ordinary text or generic content and no TableCell master. Inline identity handles optional icon/flag/cover, title, metadata and real destinations. Table owns expanded geometry and association, caller owns open cardinality, selection, navigation, editing, requested data and inner state. Nested key–value mode keeps the approved B5.07 treatment and need not consume a separate Table. Form readouts keep I1. | T. If typed mandatory cell or separately reusable informational master becomes necessary, return for approval and relevel the dependency honestly. |
| R5 | RelationshipPanel B1 keep. Hikes, Locations, editor relationships and tag usage | Required entity/record data, optional inline metadata, internal independently interactive links and disclosure. Zero/many/search, fixed/fluid and scoped loading preserve accepted geometry. Caller supplies retrieval, role meanings and deduplication. No badge slot. | Closed except pending overflow decision after targeted fit test. |
| R6, R11 | OrderedTable B2 with required Table B1. Retain OrderedRows mechanics and find-in-order in their owners. Registry, stages and tag membership | Keep drag and keyboard preview, absolute position and cancel, anchors and window movement, live announcements and disabled/busy states. Find is a distinct capability that seeks in unchanged order. No independent find master without a real separate consumer. EditorTablePagination B1 is a required dependency in paging modes, even when the current window needs no visible controls. Find and direct position remain internal to the supported order modes; membership keeps its existing narrower controls. Caller owns persistence and staged vs explicit save. | U. |
| R7 | Propose EditorTablePagination B1. AccessLog, OrderedTable and TranslationProcessing | Required Previous/Next, optional count/range and allowed page size. Preserve wrapped controls and disabled/pending/error boundaries. Caller owns result window, independent offsets, requests and recovery after shrinking results. Append and sequential save remain distinct. | P. |
| R8 | Propose AppliedOptions B1 and ListOptions B3 consuming AdminDialog B2. Directory and AccessLog | Summary owns active values/count/reset fit. Dialog hosts arbitrary live filter controls and existing Done/Reset; if a particular B field is mandatory record that edge. Keep existing reset, persisted restoration and invalid-date behaviour. Search grouping and query/fetch scopes remain C. | P, J. |
| R9 | Accepted MasterDetail B1 with arbitrary list and detail content. Hike Cards, Stays, Stage completion, Achievements and Gallery. Tag Group retains its equal-track Panels arrangement. | Required list with a caller-provided empty state and optional detail. MasterDetail owns available-space placement and below-list reflow. The caller supplies proportions, detail content, selection, draft, guards and save scope. | K closed. |
| R10 | Existing inline repetition under EditorCollection/field owners. Compare country/options and glossary | Optional repeated values, Add/Remove and group issue remain distinct from selected detail and fixed assignments. Required field/action families would place a reusable composition at B2. Preserve sibling draft, typed value and removal semantics. | H, K. Extract only if shared contract distinct from existing owner. |
| M1–M3 | PendingUploadRow and ImagePreview, B1 candidates where reused. RouteFileUpload/TemplatePreparation, GalleryEditor, ResourceImage and actual route files | Accepted upload trigger plus staged filename/help, optional remove/progress/error; image preview supports missing/saved/pending, selection and failed item. Preserve separate remove-staged, replace and delete. RoutePreparation uses actual staging/preview children (B2 if required) with optional GPX/ZIP/JSON, endpoints and orientation. Caller sets format, ownership, cut points, data, consent and commit. | M. Feature gallery arrangement and route derivation remain C. |
| O1 | EditorActionGroup B1 keep. Forms, dialogs and row commands | Ordered button atoms, owns wrap and destructive exception, parent places group and controls command availability and feedback. Preserve pending footprint. | Closed, verify at J and S. |
| O2, O3 | Propose AdminDialog B2 with required EditorActionGroup B1 for standard actions. AdminConfirmation B3 requires AdminDialog. Propose AnchoredPopover B1 as the D6 presentation wrapper shared by translation and wand, with caller-owned interaction semantics | Dialog owns scroll, accessible title, safe focus, bounds and dismissal. Optional explanation and typed input; confirmation adds decision and consent gates. AnchoredPopover owns surface, spacing, anchor position and responsive bounds. Its required anchor and content slots accept ordinary content. It supports focus placement and return at the call site while the caller owns triggers, open state and existing dismissal policy. Translation and wand variants retain their different hover/hold, keyboard and focus semantics. Native listboxes, action menus and modal behaviour remain separate. Menus/listboxes/drawer/native pickers keep existing owners. | E for popover, J for dialog and consumers. |
| O4–O6 | Propose PersistenceControls B2 where EditorActionGroup required. Scoped recovery/progress B1 when shared between AdminPage, ReadError, TranslationProcessing and ConnectionTestPanel. Keep standalone A status and use existing translation status transition | Separate manual action, eligible autosave and nested scopes, with saved, dirty, pending, blocked, failed, stale conflict and recovery. Independently compose durable statuses with scoped feedback, measured count or indeterminate progress. Caller retains delay, predicates, versions, data, conditional writes and retry. | P verifies scoped read/recovery, S verifies persistence and progress. No universal feedback widget. |

<a id="inventory-and-review-order"></a>

## Batch 5 disposition and remaining roadmap

The four independent Batch 5 responsibilities are recovered in **T**, **P**, **U** and **K**, with the live options dialog in **J**. T is the first batch after authorization. Measure matched complete tables and settle the base boundary before treating feature boards as design work. When testing ordered, editable and nested cases in T, use existing caller context, so those checks do not approve their later compositions. Batch labels below describe review boundaries, not levels.

**Batch T closure.** The [Table contract](README.md#phase-b--level-1--batch-t), T.00–T.04 and T.90–T.94 record the accepted design and the verified 8 px correction. Batch P starts with finite paging. Applied options and scoped read/recovery retain a separate review gate.

**Batch P · finite paging accepted.** The [pager contract and saved evidence](README.md#phase-b--level-1--batch-p--finite-paging) start at P.00. The owner accepted R7 after standardising the range copy, Per page label and equal Previous/Next faces. P.01–P.03 show Access log, ordered collections and Processing. P.90–P.91 contain the source and adverse verification.

**Batch P closed.** The owner accepted the [applied options and scoped read/recovery review](README.md#phase-b--level-1--batch-p--applied-options-and-read-recovery) at `3def04b` without changes. R8 defines the accepted Level 1 `AppliedOptions`. O5 uses the established initial loader, inline feedback and compact recovery layout at existing read scopes. The options dialog stays in J. The owner authorised continuing with E.

**Batch E closed.** The owner accepted the [entry and anchored contracts](README.md#phase-b--level-1--batch-e--entry-and-anchored-primitives) with final corrections to the square input prefixes, approval badge, and translation popover spacing and metadata fit. E.00, E.01 and the A control frames record the result. E.02–E.03 and E.90 retain consumer and fit evidence. The managed editing assemblies retain their H review gate. The owner authorised continuing with the Level 1 media slice in M.

**Batch M Level 1 closed.** The owner accepted the [staged row and image preview](README.md#phase-b--level-1--batch-m--staged-and-previewed-media) and selected option B for the shared Badge atom’s optional background. M.00 and M.01 record the accepted components. M.90 retains lifecycle, route and fit evidence. The owner authorised continuing directly with K Level 1. M3 route preparation remains behind full Level 1 acceptance and separate Level 2 authorisation.

**Batch K Level 1 closed.** The owner accepted [MasterDetail](README.md#phase-b--level-1--batch-k--collection-with-selected-detail), including independent unsaved and validation states, the current theme tokens and the final list and Save copy. K.00 and K.01 show the accepted layout and its Cards and Stays usage. K.90 retains the master and the breakpoint, sizing, state and caller evidence.

**Batch U Level 2 closed. Batch G authorised for visual review.** The owner accepted [Ordered collections and find](README.md#phase-b--level-2--batch-u--ordered-collections-and-find), including the visible control alignment at the shared sources, the transparent 4 px Table row gaps, and the [375 px minimum supported viewport](foundations.md#responsive-layout). Batch G covers editor layout and orientation using the approved Level 1 components.

**Batch G Level 2 closed. Batch H authorised for visual review.** The owner accepted the [editor header and edit form shell](README.md#phase-b--level-2--batch-g--editor-layout-and-orientation), the global 24 px Badge with proportionally scaled icon strokes, and the shared entity action-in-progress treatment. G.00–G.02 show the accepted states. G.90 holds the `AdminHeader` and `EditorSections` masters. Batch S retains the persistence behavior review. Batch H begins with its Level 2 contracts. The Level 3 managed translation field follows Level 2 acceptance.

**Batch H Level 2 closed. Batch J authorised for visual review.** The owner accepted the [coordinated field group, translation popover and field automation contracts](README.md#phase-b--level-2--batch-h--grouped-and-multilingual-editing), including the warning clock badge, 16 px translation action rhythm and the 4 px Wand spacing with the approved overlay and panel surfaces. H.00–H.02 show the accepted states. H.90 holds the accepted masters, and H.91 retains consumer evidence. Batch J starts with the shared Level 2 dialog shell. The Level 3 managed translation field remains separately gated.

**Batch J Level 2 closed. Batch S authorised for visual review.** The owner accepted the [AdminDialog shell](README.md#phase-b--level-2--batch-j--dialogs-confirmations-and-pickers), including uniform 18 px internal padding and primary icon-picker artwork. J.00–J.02 show the accepted shell in use, J.90 holds the master and J.91 retains consumer evidence. Batch S covers persistence and progress at existing owners. Level 3 confirmation, list options, picker and managed-field contracts retain their separate scope gate.

**Batch S closed. Phase B accepted.** The owner approved the [persistence and progress contracts](README.md#phase-b--level-2--batch-s--persistence-and-progress) and accepted all Phase B batches after the final failure-spacing correction. S.00–S.02 show the accepted arrangements. S.90 holds the master and S.91 retains supporting evidence. Phase C awaits separate owner authorisation.

**Production-readiness handoff.** The owner approved the Phase A/B checkpoint at `824d765` on `codex/kv-74-phase-1`. Production-readiness work uses `codex/kv-74-phase-2`, rooted at that checkpoint. Commit the initial nonvisual library cleanup, then have two independent Astra High reviewers verify visual precision and functional coverage in parallel. The reviewers work read-only. The primary design editor applies corrections and requests re-review. Present verified changes together in Pencil. Commit audit changes only after the owner approves. Phase C has a separate authorisation gate.

| Batch and dependencies | Scope and approved directions | Showcases and acceptance boundary for independent verification |
| --- | --- | --- |
| **T · Complete-table foundation**, B1, accepted A and B5 visual decisions | Table and internal tracks/cells/identity, optional disclosure and nested information mode. A1–A5, C2, D3, E5–E6. Use B5.01–.07 from the preserved Git checkpoint. | Same content in plain, linked, editable, ordered and expanded complete tables, representative Hikes/Pages, stages, assignments and Access log. Measure the approved 64 px minimum, 8 px padding/content spacing, 4 px row/track separation, 24/16 px expanding insets, and the 152/124 px B5.07 label-track references. Set actual available-width probes using the pinned [responsive evidence](kv-74-recovery/evidence.md#responsive-and-interaction-evidence), including near the Access log transition. Check growing content, first-line identity, missing assets and overflow, line separators, stacked labels, native links and nested actions and stable summary when detail opens. Test multiple independent expansions using history context. Accept common table contract and internal-cell treatment only. Excludes pager, order state machine, options, collection layouts and feature redesign. |
| **P · Finite paging, applied summary and scoped read/recovery**, B1 slices after T; separate owner review for paging, and for applied/reset/recovery | Pager, applied options summary and reusable read/empty/error placement where justified. A6–A7, D1, E4. Existing pager users, Locations and Search. | Verify log resize retains first item, current Processing shares one 30-job page across both groups, history has outer and per-batch pages, Previous survives later-page shrink, optional page size/range, narrow wrap, read failure vs no-match and stale retained content. Keep append and Save and advance separate. Excludes filter dialog and workflow redesign. |
| **E · Existing entry and anchored primitives**, B1 slices, accepted A/B1 fields | EditingTextField, numbers, local dates/offsets, month/rating, approved choice use, query and existing anchored popovers. C1–C4, C6, D1–D2, D6–D7, E3–E5. | Fit units, both repeated-hour offsets, invalid/gap, locked and partial-entry states, zero/N/A/unrated, choices with permission dependencies, query clear and dismiss/return. Use location ratings, stay/stage dates, credential form and wand/translation popup contexts. No new primitive by inference. Excludes higher-level managed fields, picker dialog and revised choice semantics. |
| **M · Staged and previewed media**, B1 row/preview then B2 preparation after lower-level acceptance | Pending row, preview and supported route preparation. C4, C7, E2. | Gallery and Garmin/route import examples with narrow wrap, optional companion, measured progress, pending replace, preview failure and retry only failed items after partial success. Preserve staging vs persistent operations. Excludes gallery layout, cut-point rules, publication and duplicate workflows. |
| **K · Collection with selected detail**, B1 generic layout after T, higher-level inline repetition only where H establishes a required child | Shared reflow and optional detail, C5, C7–C8, D3. | Same layout contract in cards/stays and tag members or achievements. Check long/empty/no selection, side-by-side to below, dirty selected draft, deleted/replaced selection, independent/staged saves. Verify gallery can reuse parts while preserving tile layout. Excludes fixed assignments and generic list editor API. |
| **U · Ordered collections and find**, B2 after Level 1, T/P | OrderedTable with real Table edge, direct position where available and distinct in-order find. A1–A2, A6, D1, D3. | Compare registry, itinerary and staged membership. Check absolute bounds across pages, explicit save vs staging, drag/keyboard cancellation and announcements, independent focus vs match/selection, no-match and narrow position controls. Excludes filtering in place of find, duplicate move actions or changes to save semantics. |
| **G · Editor header and edit form shell**, B2 after Level 1 | Editor header and indexed form shell. Preserve the accepted navigation, surface, index, badge and action components. | Compare Normal, Unsaved, Loading, Error and Stale headers, including retained drafts on refresh. Check expanded and collapsed summaries, title and badge wrapping, unavailable presentation, and the isolated chevron at 375 px and the desktop rail breakpoint. Expanded section content and persistence behavior retain their separate scopes. |
| **H · Grouped and multilingual editing**, B2 after Level 1 E and accepted fields, then B3 managed editing after Level 2 acceptance | Field groups, remote reference, tags, language and Markdown controls where evidenced. C1–C4, C6, C8, D2, D6–D7, E2–E3. | Hike journey/route, page body and translation queue. Check long values and conditional/accessory space, source order, hidden draft, read-only or protected state, off-page reference, retained failed Add and focused stale acknowledgement. Keep axes, proportions and save placement local. Excludes context-specific screens and creation card decision. |
| **J · Overlay contracts and supported consumers**, B2 AdminDialog, B3 confirmation/list options/visual picker after Level 2 | D1–D2, D5–D8, E1/E4. Shared dialog shell and actual named children, anchored content adoption with existing interaction variants. | Review portable dialog structure first. Then live options, icon picker, changed tag impact, typed deletion, equal conflict choices, paid cap changes and one-time credential reveal. Check safe focus, bounded scrolling, dismissal, invalid range suspends read and Done, reset rules, View activity preset vs ordinary tab reset, no secret evidence. Protect portal and affected scope. Excludes new confirmations, generic anchored interaction and strategy redesign. |
| **S · Persistence and progress**, B1 scoped feedback verification in P, B2 persistence after Level 1, consume overlays only after their level is accepted | E1–E4, D7–D8. Scoped status/actions, conflicts and progress at existing owners. | Compare manual, eligible autosave, background refresh, unavailable session, independent nested saves, partial upload/translation success, newer input during acknowledgement and work outliving a trigger. Check real metrics vs indeterminate, busy/failed action footprint, retry remaining work and preserved navigation. Excludes new writes, schedules or statuses. |

After required B1 slices complete, obtain Level 1 acceptance before higher-level design. Sequence U/G/H/J(B2)/M(B2)/S(B2) by their actual dependencies. Confirmation, filter-dialog, picker and managed-field work needing B2 follows Level 2 acceptance. Authorize further levels only for an evidenced mandatory dependency. Each batch or slice uses the common gates below and may close without a new master.

## Composition proofs before design

Use these as paper reconstructions against pinned code and audit evidence, then as measured Pencil cases at the appropriate batch. Under Gate 1, a mismatch blocks only the affected scope and is resolved before scheduling that design.

- **Surface and editor** (L1–L7, G). Place Breadcrumbs and content as siblings, attach selected TabStrip flush, give a loading surface its existing allocated bounds while an adjacent surface stays interactive. Keep semantic panel accents and parent widths independent. At the compact index, follow a late fragment with a dirty sibling. Parent reserves old extent, focuses and aligns, then opens if available. A subsequent jump or validation supersedes stale work.
- **Fields** (I1–I4/I7/I9, E/H). Test a unit-bearing value and long select with indicator, helper and issue against the approved 160 px label track and available input width. Stack without losing association. A repeated local hour shows both relevant choices. Mixed Garmin/credential readouts use I1. The nested log uses R4. Do not apply R4 column geometry to those forms.
- **Dense table and paging** (R1–R8, T/P/U/J). A plain text row needs no cell master. A title/flag/cover, inline Draft and independent action still share the baseline. Open one access event, several history batches and five assignment groups using their own controllers. One current window, separate outer/inner history cursors and one staged assignments write survive. Keep filters live and dismissal without rollback. Global search is a different caller.
- **Order and selected detail** (R6/R9–R11, U/K). Find a registry member and retain the complete ordered sequence, then cancel keyboard drag and restore focus. Moving a selected member stages the group draft while stage/registry persistence stays explicit. Gallery uses its own earlier/later operations. A selected pane survives reflow without losing draft or changing save scope.
- **Overlays and partial completion** (I5–I10/M1–M3/O2–O6, H/J/M/S). Reference updates draft, tag match requires Add and visual picker requires Use. An achievement creation followed by failed translation retains the created identity. Partial upload retries remaining files only. Changed paid or deletion scope renews consent where implemented. Dismissal restores focus, and errors retain input and context.

## Phase C reconstruction

Each Standard Admin page imports the canonical library under the [approved organisation](kv-74-plan.md#pencil-documents). One document per existing page, with state/viewport frames, rather than one per entity ID or nested step. Keep nested photo/achievement records in the hike editor, preserve separate create flows, retain Garmin alias, local-only dev tools and existing shared shell. Keep actual feature hierarchy, proportions, filters, workflow roles, actions and persistence. Default to unchanged reuse plus theme/geometry correction. Use the preserved entity, log and translation-job references to transfer approved choices into their actual hosts. An out-of-scope change, or a gap that would require a reusable part, returns to planning instead of being patched locally. No Phase C execution before Phase B acceptance and separate authorization.

## Coverage trace

The [historical interface map](kv-74-recovery/coverage.md) owns the source citations and exceptional states at the audited revision. Each row below joins its interface and Phase C host to the contract keys above. Standard context, Directory and Editing inherit the roles described in the audit. Batch and applicable board codes are transitive through the contract and direction joins. In the intake record, cite the source row and relevant board and specify the required states, actual dependencies and change class for the affected specimen. Recheck against current owning code.

<details>
<summary>Entry and movement · 6</summary>

[Source conditions and test cases](kv-74-recovery/coverage.md#entry-and-movement)

| Audit interface | Phase C host | Responsible contract keys |
| --- | --- | --- |
| Valid route without session | Sign-in | F0, A0, L2, L3, I1, I3, O1, O6 |
| Authenticated workspace | All authenticated Admin pages | Standard context, O2 |
| Session, leave and initial read | Existing workspace and session return | L7, O2, O4, O5 |
| Keyboard routes | Existing shortcut destinations | L7, O1 |
| `search` | Search | L4, I3, I11, R1, R2, R5, O2, O5 |
| Common resource frame | Resource editor/create | Editing, L6, L7, R5, O2 |

</details>

<details>
<summary>Directories · 6</summary>

[Source conditions and test cases](kv-74-recovery/coverage.md#directories)

| Audit interface | Phase C host | Responsible contract keys |
| --- | --- | --- |
| `hikes` | Hikes directory | Directory, R5, M2 |
| `locations` | Locations directory | Directory, R5 |
| `track-collections` | Route templates directory | Directory, R5 |
| `page-locales` | Pages directory | Directory |
| `tags` | Tags registry | Directory, R5 |
| Related records everywhere | Existing directory, editor and overlay hosts | R5, L7, O5 |

</details>

<details>
<summary>Hikes · 13</summary>

[Source conditions and test cases](kv-74-recovery/coverage.md#hikes)

| Audit interface | Phase C host | Responsible contract keys |
| --- | --- | --- |
| `hikes/new` | Hike creation | Editing, L6, I4, I5, M1, M3 |
| `hikes/{id}` | Hike editor | Editing, L6, L7, R5, I9, O2, O4 |
| Previous/next hike | Hike editor | L7, O5 |
| 1 — `journey` General | Hike editor | I2, I3, I4, I6, I7, I9 |
| 2 — `route` | Hike editor | I3, I4, I5, I9, M1, M3, O2 |
| 3 — `geography` | Hike editor | I2, I3, I7, I9 |
| 4 — `sourceContent` Article | Hike editor | I7, I8 |
| 5 — `cards` | Hike editor | R9, I1, I4 |
| 6 — `supplementary` Actual route files | Hike editor | I3, M1, O2, O4 |
| 7 — `overnight-stays` | Hike editor | R9, I2, I3, I4, I9, O2 |
| 8 — `stage-completion` | Hike editor | R9, I1, I3, I4, I9, O2 |
| 9 — `gallery` | Hike editor | M1, M2, R9, I7, O2, O4 |
| 10 — `achievements` | Hike editor | R9, I3, I10, I7, O2, O4 |

</details>

<details>
<summary>Locations, pages and route templates · 10</summary>

[Source conditions and test cases](kv-74-recovery/coverage.md#locations-pages-and-route-templates)

| Audit interface | Phase C host | Responsible contract keys |
| --- | --- | --- |
| `locations/new` and `locations/{id}` | Location editor/create | Editing, L6, O2, R5 |
| General, Geography and Trail | Location editor/create | I6, I7, R10, I3 |
| Season, Water, Overnights, Ratings | Location editor/create | I3, I4, R10 |
| Logo | Location editor/create | M1, M2, O2, O4 |
| `page-locales/new` and `page-locales/{id}` | Page locale editor/create | Editing, L6, I4, I8 |
| Content | Page locale editor/create | I1, I2, I8 |
| `track-collections/new` | Route template creation | Editing, I5, M1, M3 |
| `track-collections/{id}` | Route template editor | Editing, L6, L7, R5, I5, O2 |
| `metadata` | Route template editor | I1, I4, O1, O2, O4 |
| `itinerary` | Route template editor | R1, R6, R7, M1, O2, O3, O4 |

</details>

<details>
<summary>Tags and order · 6</summary>

[Source conditions and test cases](kv-74-recovery/coverage.md#tags-and-order)

| Audit interface | Phase C host | Responsible contract keys |
| --- | --- | --- |
| `tags/reorder` | Tag registry order | R1, R2, R6, R7, R11, O4 |
| `tags/new` and `tags/{id}` | Tag editor/create | Editing, I4, I10, I7, R5 |
| `tags/groups/new` and `tags/groups/{id}` | Group editor/create | Editing, I4, I6, I10, R5, R6, R9 |
| Assignment and tag matching | Existing assignment/member editors | I6, I11, R2, R5, O5 |
| Deletion impact | Tag and group deletion dialogs | O2, R5, O6 |
| Shared order mechanics | Registry, itinerary and member editors | R6, R7, R11, O4 |

</details>

<details>
<summary>Translation work · 11</summary>

[Source conditions and test cases](kv-74-recovery/coverage.md#translation-work)

| Audit interface | Phase C host | Responsible contract keys |
| --- | --- | --- |
| Inline across records | Record editors | I7, I8, O2, O3, O4 |
| Language actions | Record editors and translation queues | I7, O3, O6 |
| `translations` | Translations | L4, L5, O2, O5 |
| Awaiting AI | Translations | R1, R2, R5, O1, O2, O6 |
| Manual action and Awaiting review | Translations | I7, I8, R5, O1, O3, O4, O6 |
| Processing → current | Translations | R1, R2, R5, R7, O2, O5, O6 |
| Processing → history | Translations | R1, R2, R3, R5, R7, O5 |
| `translation-configurations` | Translation configurations directory | L4, L5, R1, R2, O1 |
| `translation-configurations/new` and `translation-configurations/{id}` | Translation configuration editor/create | Editing, L5, I3, I4, I8, O2 |
| English and Swedish | Translation configuration editor | I1, I4, I8, R10, O4 |
| `translation-configurations/assignments` | Translation assignments | L5, R1, R3, I4, O4 |

</details>

<details>
<summary>System and separate Field surface · 9</summary>

[Source conditions and test cases](kv-74-recovery/coverage.md#system-and-separate-field-surface)

| Audit interface | Phase C host | Responsible contract keys |
| --- | --- | --- |
| `garmin-inreach` or `settings` | Garmin workspace (including settings alias) | L4, L6, L7, I1, R2, O2, O5, O6 |
| `garmin-connection` and `garmin-settings` | Garmin workspace (including settings alias) | I1, I3, O1, O4, O6 |
| `api-access` Credentials | API Access | L4, L5, I1, R3, R8, O1, O2 |
| Create and reveal | API Access | O2, I1, I3, I4, O6 |
| Access log | API Access | R1, R3, I1, R4, R7, R8, O2 |
| `dev-tools` | Developer Tools (LOCAL only) | L2, I4, O1, O2, O5 |
| `field` | Field, excluded | Preserve existing Field |
| Active Field | Field, excluded | Preserve existing Field |
| Field overnight | Field, excluded | Preserve existing Field |

</details>

<details>
<summary>Overlay and interaction cross-check · 8</summary>

[Source conditions and test cases](kv-74-recovery/coverage.md#overlay-and-interaction-cross-check)

| Audit interface | Phase C host | Responsible contract keys |
| --- | --- | --- |
| List options | Directory and API Access | I11, I3, I4, R8, O2 |
| Search help and icon picker | Search and invoking editor | O2, I10, I11 |
| Confirmation and conflict | Existing initiating editor/workspace | O1, O2, O4 |
| Conditional writes | Existing initiating editor/workspace | O2, O4 |
| Command-specific choices | Existing initiating editor/workspace | O2, O6 |
| Wand | Affected fields and sections | I9, O3, O6 |
| Menu, drawer, nonmodal, attached and native controls | Existing initiating workspace/control | L3, L6, I3, I5, I7, O3, M1 |
| Supplemental hints | Existing initiating workspace/control | L7, I7, I9, O3 |

</details>

### Direction join

Use the [36 source board references and later supersessions](kv-74-recovery/decisions.md) to locate the original owner-approved direction and current governing decision. Board letters are unrelated to Phase A–C.

| Board | Responsible contracts, batch or retained C responsibility |
| --- | --- |
| A1 | R1/R2 row geometry and identity in T, R6 order in U. |
| A2 | R1 inline controls in T, R10 repeated editing in H/K. |
| A3 | R3 record disclosure in T, independent open state by caller. |
| A4 | R1/R2 table presentation in T, R7 paging in P, queue grouping in C. |
| A5 | R1/R2 directory and search results in T, R5 relationships already accepted, grouping and search snippets in C. |
| A6 | R7 finite paging in P, sequential save in S/C. |
| A7 | R5 relationship panel accepted. Append remains A plus caller retrieval. |
| A8 | Earlier alternatives retired. Use current expansion evidence in T and preserve the log/history distinction in C. |
| B1 | L1 accepted surface, L3 existing shell and destinations retained. G verifies integration. |
| B2 | L4 shared workspace heading and O1 action arrangement in G. |
| B3 | L4 identity and Breadcrumbs integration in G, saved identity ownership in C. |
| B4 | L5/L6 accepted tabs and index, coordinated editor in G. Existing hike creation choices remain C pending the selection-card question. |
| B5 | L6 indexed editor in G, standalone readiness and separate feedback. R3 record detail in T remains a different interaction. |
| B6 | L7 reach and guard rules in G, accepted O1 wrap, D5 overlay fit in J. |
| C1 | I1 accepted, I2 group coordination in H and usable control fit in E. |
| C2 | I1 accepted readouts, I3 date/value in E, distinct R4 nested information in T. |
| C3 | I7/I8 language and long-text arrangements in H, record and queue placement in C. |
| C4 | I2/I3 shared field rules in E/H. Comparison axes, offsets and proportions remain with their consumers. |
| C5 | R9 selected detail in K, R10 inline repeat in H/K, order U and detail arrangement C. |
| C6 | I4 accepted choice and special month/rating checks in E; dependent choices in H/J. |
| C7 | M1–M3 staging, previews and prep in M, R9 in K, persistence S. Gallery and route layout remain C. |
| C8 | I1/I2/I8/R10 reuse in H, existing panel and authored-locale arrangements C. |
| D1 | R8 applied summary P and live options J, R11 find U, grouped global search C. |
| D2 | I5/I6 selection in H, I10 confirmed glyph picker in J, assignments retain staged save in C. |
| D3 | R1–R3 row actions in T, R6 in U, R9 in K. Preserve independent targets at caller. |
| D4 | O1 accepted group and A button rules, integration G/J/S including touch and scoped pending. |
| D5 | O2 dialog and confirmation in J. Caller supplies consequence and existing dismissal guards. |
| D6 | O3 anchored surface in E, I7/I9 language/automation content in H/J, R5 and L6 reuse. |
| D7 | Visible reasons in G/H/J/S, eligibility predicates remain at owning consumer. |
| D8 | O2 rich confirmation in J, O4 conflict and persistence in S; stale consent and affected scope remain caller rules. |
| E1 | Accepted A/O6 roles, standalone readiness in G, separate operation feedback in S. |
| E2 | O4/O6 persistence and scope in S, M1/M2 staged and partial operations in M. |
| E3 | I1/I4 accepted states, E/H validate focused-invalid, required and restricted combinations at fit. |
| E4 | O5 retained/scoped read in P, O4/O6 write recovery in S, session remains C. |
| E5 | A canonical vocabulary, R2 identity in T, I9 sources in H and permission/reveal placement in J/C. |
| E6 | F0 accepted hierarchy and spacing, T/G verify density and geometry at consumers. |

<a id="deliverables-and-acceptance"></a>

## Mandatory execution and quality gates

Use the [repository design workflow](../../README.md#batch-design-verification) for all remaining batches. For KV-74, gate evidence includes the accepted revision and Pencil frame/node IDs, all impacted coverage rows and decision sources, changed contracts and exact thresholds, saved-render screenshots or Pencil references with measured actual dimensions, and verified linkage/overrides after reopen and representative variant switches. Inspect fit at useful zoom and record actual pixel geometry at the saved document scale. Close dependents before library changes and verify affected consumers afterward. Phase B review is in Pencil. Export PDF only when the owner asks. Manual acceptance applies to components, batches, levels and phases, with execution authorization recorded separately. Stage no unrelated changes.

**Owner approval and remaining decisions.** The owner accepted the Table/internal-cell boundary, information ownership, dependency model and revised batch sequence. Batch 3’s standalone readiness decision is already closed. The classification of the two preserved provisional masters is the only proposed reversal of the prior recorded B5 level suggestion, which was never accepted. No accepted contract or visual decision is reopened. At the relevant future batch, bring B4.09 title/metadata priority only if the existing fit tests cannot resolve it, the creation selection-card question only with a real comparison, and the Template owner badge colour/current-selection question in C. Any evidence requiring a new reusable boundary, a higher level or substantive redesign returns for approval. The corrected desktop translation-job specimen still needs a resolving native render and its existing acceptance gate.

**Review workload and evidence.** Coverage and adverse specimens are for the designer and independent reviewers. Give the owner representative reusable components, genuine visual decisions and material unresolved trade-offs. Resolve objective defects independently and recheck before handover. Review saved visual designs and their represented states in Pencil. Verify live interactions and business behaviour separately during future application implementation. Pencil evidence and code inspection do not certify runtime behaviour.

**Planning verification limits.** The 69-row trace and 36-direction join establish a proposed composition path at the examined revisions, including the three excluded Field rows. The paper exercises and audit/source checks do not certify rendered fit, actual accessibility, live race handling or saved Pencil links at a future revision. Each authorised batch requires its own saved-design review.

**Independent planning review passed after correction.** The reviewer challenged the plan against the historical audit, library guide and owning code at `d30a5bc9`. The recheck cleared the ordered-mode pager dependency, shared anchored presentation and its actual consumers, complete-table measurement criteria and historical links. Source checks included independent Processing cursors, log filter reset and activity presets, and compact index focus/scroll. The review found no remaining material planning issue. It did not certify saved Pencil visuals or live interactions.
