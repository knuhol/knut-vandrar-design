# Administration UI comparison guide

[Open the editable review](admin-ui-review.pen) · [Phase 1 reconciliation](design-review.md) · [Admin library guide](admin/design-system/README.md) · [Application baseline](https://github.com/knuhol/knut-vandrar/commit/de538c14414b1eb0304f0bb009ac345c7c1249bd)

**Owner review pending throughout.** Start at `00` (Pencil node `l3r1yM`). In Layers, locate a board by code, then its numbered column, for example `A1.02`. View a column at 100% to compare actual type sizes. Read across each row and down to its narrow examples. The five vertical groups on the canvas follow this guide. A column can group multiple states or places sharing an implementation. The counts below include reference columns.

For each family record the chosen existing column or library component, any request for a new design, and the precise contexts where an exception should remain. Record the owner and date with each decision. No option is preselected. An exception in one dimension, such as a drag handle, does not decide the other dimensions, such as type size.

**Canvas check.** The index and 36 comparison boards share one page. Layers should contain `00`, A1–A8, B1–B6, C1–C8, D1–D8 and E1–E6. A view ending at A6 and B5 omits 25 boards. Reopen the saved file in a fresh view before making decisions from a partial canvas.

## Four translation examples to review

Start with **A3.01–A3.03**. The owner flagged the current submission history as a problem in its own right. It should not be used as a model for Access log. Compare what opens, what stays visible and how the next entry is distinguished before returning to the earlier surface studies in A8.

| Supplied view | What the earlier comparison covered | Where to inspect the additional evidence |
| --- | --- | --- |
| Processing → Submission history | A4.03 showed closed batches. D3.05 showed failure, retry and paging. Neither showed the cumulative effect of completed jobs. | **A3.02** places a completed batch, repeated links and the next closed batches beside the log. Compare row boundaries with A3.01, relationships with A3.05 and paging with A6.04. |
| General content → Shared settings | B3.04 covered identity, C1.05 a model error and D7.01 the deletion restriction. The populated long form was missing. | **C3.07–C3.09** show shared and target instructions, the assignment link and the distance to Save. Compare the language tabs in B4.02, preview in C3.02 and feedback in E2.10. |
| Field assignments | A2.02 and D2.04 showed a field and its selector. They did not show how separate groups work together. | **A3.03** shows Hikes and Locations open, with Photos, Achievements and Tags closed. Compare B5 and **E2.11** for expansion and the single save across groups. |
| Configurations | A4.04 and E6.06 already covered the list row. | **A4.04** now includes Add configuration, both tabs and the General content row with nine assigned fields. **E6.06** compares the same link with Locations at the same scale. |

**Follow a completed job across the comparisons.** Use B6.01 to find Processing on a phone. Compare the long relationship list in A7.04 and separate focus targets in B6.05 with the repeated links in A3.02. A job needs a route to its owner even when many jobs have the same owner. Review whether repeating the entire panel helps people distinguish the jobs. Compare the outcome chip in E1.05, progress and failure in E1.06, and the repeated green Completed labels in A3.02. A batch total can hide a single failure. Check mixed outcomes in D3.05 before deciding which status detail to retain.

The supplied production views establish the states to examine. The editable examples use the accepted application with sample data at 1440 and 390 CSS pixels. Six jobs represent the longer completed batch, including English to Swedish and Czech, linked hikes and a hiking area. The long form uses shorter synthetic instructions. The production prompt and screenshots are excluded from the files. The phone states come from the application rendering.

## Questions to resolve together

| Question | Existing differences to inspect | Review together |
| --- | --- | --- |
| What defines a table row? | Stage and tag rows emphasize a name. The log gives multiple facts equal weight. Glossary and field assignments edit cells. Order rows, joined events and independent directory links have different targets. | A1–A5, E6, then A8 |
| What expands, and what remains reachable? | The log shows one open event. Assignment groups and job batches can stay open together. Compare them with numbered sections, linked collections and editor side panels. | A2–A4, A7, B4–B6, C5, D3, D6 |
| How do users find the rest of a set? | Page steps, append, load all, fixed limits, query-within-list and save-and-advance use different language and placement. | A6–A7, D1–D4, E4 |
| Which value or action owns a change? | Some section saves are automatic. A child can be saved while a parent is dirty. A reorder, batch or review has its own commitment. | C3–C8, D3–D8, E1–E4 |
| Can a user tell what is required? | Credential Name gates creation without the field treatment. Page indexing shows a boolean selector. A disabled prerequisite, an invalid value and a read-only fact can look alike. | C1–C2, C6, D7, E3 |
| Where does hierarchy come from? | Workspace titles are broadly shared. Glyph slots, duplicate headings, status repetitions, accent tints, dividers and heading weights differ below them. | B1–B5, C1, C8, E1, E5–E6 |

**Two open Phase 1 questions.** The previous table type and disclosure surface alternatives are reproduced in A8 for context. Compare both against the implemented families, including editable cells, queues and directories. Neither question has an application-wide answer here. The original boards and reconciliation remain unchanged.

## Coverage by destination

Paths below are relative to `/admin`. The [route parser](https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/admin/routes.ts), [resource declarations](https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/admin/resources.ts), [workspace switch](https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminApp.tsx) and [interaction guide](https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/docs/admin-ui.md) define the inventory. Each workspace below was reviewed at wide and narrow sizes. Aliases, shared controls and repeated model or language rows inherit the comparison shown for their renderer.

| Destination and reach | Layouts, sections and paths through the UI | Comparison codes |
| --- | --- | --- |
| Entry and shared shell | Password entry, sign-in action, persistent navigation, drawer, environment indicator, public exit, sign out, keyboard commands, session expiry, page boundary, dirty exit. The empty path resolves to Hikes. | B1–B4, B6, C1, D4–D5, E4 |
| `hikes`, `hikes/new`, `hikes/{id}` | Ongoing, upcoming and year groups, location and route links. Planning and documenting a past hike. General, Route, Geography, Article, Information cards, Actual route files, Overnight stays, Stages, Photos and Achievements. Timeline, automated fields, translations, publication, lifecycle and delete flows. | A5–A7, B2–B5, C1–C8, D1–D8, E1–E6 |
| Hike child records | Stay register and completion entries, individual cards, selected image and achievement details, staged originals and cover, featured controls, ordering, icon choice and per-child actions. Photo and achievement links land on the hike via `#gallery` and `#achievements`. There is no separate top-level listing for either. | A7, C3–C7, D2–D4, D6, D8, E2 |
| `locations`, `locations/new`, `locations/{id}` | Trails and hiking areas, relationships with zero, one, several and searchable links. General, Location and geography, Location information, Hiking season, Water sources, Overnight stays and rules, Ratings and Location logo. Includes country codes, months, rating states and image staging. | A1, A3, A5, A7, B2–B6, C1, C5–C8, D1–D3, E2–E6 |
| `track-collections`, `track-collections/new`, `track-collections/{id}` | Route template ownership, file preparation, direction and itinerary, Template details, stage selection and review, Stage management, movement, geometry, pagination, duplication and record actions. | A1–A2, A5–A6, A8, B2–B5, C1, C4, C6–C7, D1–D4, D6–D7, E2, E6 |
| `tags`, `tags/new`, `tags/{id}`, `tags/groups/new`, `tags/groups/{id}`, `tags/reorder` | Registry, usage, single and group editors, applicability, existing and new members, order and position, search, deletion impact. Entity tag selection also appears on hikes and locations. | A1–A2, A6–A7, B2–B3, C5–C6, D1–D5, E2–E3, E6 |
| `page-locales`, `page-locales/new`, `page-locales/{id}` | Logical page groups, flags and paths, Page identity, search visibility, unavailable and populated Content. Locale-specific introduction, body, portrait, aside and call to action. | A5, A7, B2–B5, C3, C6, C8, D1, D7, E2–E3 |
| `translations` | Awaiting AI translation, Requires manual action, Awaiting review, Processing. Submission authorization and changed count, saved and anticipated statuses, navigation, current submissions, attention jobs, retry, completed batches, repeated owner links and nested history. | A3–A4, A6, A8, B2, B4, B6, C3, D3–D4, D8, E1, E4, E6 |
| `translation-configurations` with `assignments`, `new` and `{id}` subpaths | Linked configurations and usage, multiple open field groups, cross-group save, populated shared settings, model and reasoning, English and Swedish instructions and glossary, duplicate and delete restrictions. | A2–A4, A8, B2–B5, C1, C3, D2, D7, E2, E6 |
| `garmin-inreach`, also `settings` | Tracking status and automatic discovery, MapShare configuration and connection test, tracking settings and device interval. Shared controls also occur in Field. | B2, B4–B5, C1–C2, D4, D8, E5–E6 |
| `api-access` | Credentials, grant dependencies, one-time reveal, active and revoked disclosures, permission and scope key, revoke, activity shortcut, chronological Access log, filters, date range, expansion, retention and pagination. | A1, A3, A6, A8, B2, B4–B5, C2, C6, D1, D5, D7, E1, E3–E6 |
| `dev-tools` in LOCAL | Replay creation, completed-hike selector and unavailable action. Running simulation controls belong to Field. | B1–B2, C1, D4 |
| `search` | Persistent global query, sticky heading and help, grouped native links and relationships, keyboard traversal, missing results and retry. | A5–A6, B2, B6, D1, D3, D5, E4 |
| `field` | Separate shell, idle connection and discovery, planned starts, active overview, overnight summary, accommodation, review and rejection, live tracking and replay controls. | B1, B5, C2, C6, D3–D5, D8, E6 |

## Reading the evidence

The implementation baseline is accepted `origin/dev` at `de538c14414b1eb0304f0bb009ac345c7c1249bd`. The local render checkout and that revision had the same Git tree, `462d68faf7e54ceeb066be2a7e10630a0178fc9d`. Design references are from `origin/main` at `dc853597309c1d5828408e09ec676d7640e44335`. The library's own historical baseline remains in its README.

- The light background and captions are review aids. Dark samples are editable static layers reconstructed from the application's rendered text, computed geometry, colours, controls and SVGs, or detached copies of existing Pencil nodes. No full-screen raster captures are used as controls. Individual sample frames include their crop width. The same parent can appear again when a different interaction or dimension is under review.
- Application fixtures used the Administration theme, routing and UI components with intercepted requests in isolated headless Chromium. Principal viewports were 1250 and 390 CSS pixels wide, with supplementary intermediate and wide views. Captures include states reached by input and states supplied directly to the real components, for example E1, E2, E4 and D8. Data, timestamps, counts, grant labels and the token example are illustrative. Some totals deliberately exceed the displayed fixture rows. A sample photograph and flag assets are local.
- The [component library](admin/design-system/admin.lib.pen), [editable reference](admin/design-system/reference.pen), [access studies](admin/features/kv-66.pen) and [design conventions](AGENTS.md) supply the comparison evidence. A column containing a reference as well as an application sample lists its original node IDs below. A8 draws from the earlier studies. An analogous reference only covers the roles it shows. No generic table, queue or job layout is inferred from shared buttons or a directory row.
- Each entry gives the board and its exact column IDs. The source links following it are pinned to the accepted revision. Read the destination table and shared caller notes with each entry to trace reuse. The functional explanations identify constraints and possible reasons. Each exception still needs approval.

## Shared callers and interactions

| Decision boundary | Existing reuse and differences that affect rollout |
| --- | --- |
| Listing, sorting and pagination | Hikes, Locations, Route templates and Pages share list options, applied summary, reset and directory primitives. The filters are lifecycle, location kind, attachment and language respectively. Title sort is common and Hikes adds recent first. Locations loads all 100-row pages before local filtering. The other three request more records on demand. See the [listing options](https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/admin/listings.ts) and [directory reader][src-entitylist-directoryread]. |
| Dense and ordered rows | Stage management and global tag reorder use the ordered table. Member tags reuse row ordering inside a draft. The log shares pagination choices with ordering. Its body and details use a separate grid. Registry, glossary, policy rows, configuration links, translation jobs and nested history use their own layouts. Compare position, identity, primary data, secondary data, action cell and disclosure as separate decisions. The generic MUI table theme alone would miss these renderers. |
| Amount revealed | Hike and template relationships, location links and usage summaries lead to independent targets. Relationship collections show five rows before scrolling, with 25-item reads on the paged path. Search caps each group at eight. Tags append 50, icons 48. Ordered rows and log pages offer 12, 20 and 50. Processing uses 30 jobs and 20 submissions. Photo and achievement editors expose additional records and operations that depend on the complete collection. |
| Responsive structure | Standard navigation switches below 900 px. Locations reflows at 512 and 832 px of available width. The section index needs 1316 px. Ordered data uses a 24 rem container threshold, log rows stack at 56 rem or less, and member actions adapt at 23 rem. The tag registry and policy grid use 600 px viewport rules. Glossary columns appear at 900 px, with target alignment changing again at 1200 px. A single phone breakpoint would miss several of these transitions. |
| Identity and relationships | The standard breadcrumb is shared by create and edit routes, configuration assignments, tag groups and reorder. Top-level pages rely on the shell. Hikes combine publication with lifecycle. Templates can identify an owner and a current selection. Pages combine language, path and publication. Inspect the title, supporting line, separate links and disabled action explanation together. |
| Panels and forms | Shared field rows are used across resource editors, route preparation, Garmin, credentials and read-only details. Standard control tracks are 160, 240, 320 and 480 px. The library pairs 112, 128 and 160 px label tracks with 360, 480 and 640 px group widths when usable. Compare full-width text, the optional automation gutter, 16 px between tracks, 8 px rows and 12 px panels with the independent assignment, login, telemetry and local tool layouts. |
| Saving and errors | Draft section autosave, explicit published updates, manual creation, ordered lists, gallery and child edits, credentials, translation policies and review queues have different ownership. Shared status and recovery can occur at field, panel, section, record, tab, page or session level. Check the first edit, in-flight state, rejected request, retained input, retry, conflict choices and leaving the page for each affected caller. |
| Confirmations | Ordinary discard, publish, unpublish, duplicate, replace, delete, revoke, start and overnight actions use the common host with different flags. Compare name-gated lifecycle and deletion paths, tag impacts, compact discovery, paid requests, bulk automation and concurrency. The filter, icon, credential, result and shortcut dialogs have their own contents and actions. Popovers, the native file chooser and an in-place disclosure are separate interaction families. |
| Navigation and keyboard | Global search uses Command/Ctrl + K, arrow traversal, Enter on the primary link and Tab for nested targets. Local options reset independently. Command/Ctrl + Enter invokes the active save or advances review. Shift reverses stage review. A keyboard hint may disappear without the screen changing size. Common confirmations initially focus Cancel. Popovers, dialogs and menus alter what owns keyboard input. |
| Visual conventions | The [type scale and tokens](admin/design-system/README.md#typography-and-variables) describe Roboto, 24/20/18 px titles, 16 px body and 14 px supporting roles. Compare 40 px controls, 44 px standalone actions, 30 px inline actions, 48 px tabs, a 2 px required edge, 3 px panel accent and 4 px corners. A tinted identity, a selected row, a dirty section and a validation error can all coexist. Compare the accompanying label or icon as well as colour. |

## Comparison register

The 36 boards contain 221 labelled columns. These hold 421 application excerpts and 121 reference or study instances. Counts include repeated views of the same control in different comparisons. Each code in the tables below matches the beginning of a Pencil layer name.

### A · Lists & tables

#### A1 · Reading and acting on rows

**Pending owner decision** · Pencil board `CW4hK`

Scan records and act on one item. Include the editable grids in A2, disclosure in A3 and job rows in A4 when comparing tables.

Which cells carry the record identity? Compare table type and row surfaces independently. Both questions remain open.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| A1.01 · `Z3FQx` | Route templates · Stage management | 18 px route, 14 px endpoints. Separate 52 px rows, 4 px gaps. Drag, move and menu targets. |
| A1.02 · `epvAR` | API access · Access log | 16 px values and headings. Joined rows expand as a unit. Mobile promotes time and outcome. |
| A1.03 · `h4wyI` | Tags · Registry | 18 px links, 14 px scope and counts. Entire row links to a tag or group. Narrow headings disappear. |
| A1.04 · `SC4NR` | Tags · Reorder | One named column plus position and movement. A group and a tag share the order. |
| A1.05 · `Bnt6r` | Tag groups · Member tags | No column header. Usage, drag, edit and removal share a smaller row. Usage drops under the name. |
| A1.06 · `Tdb58` | Library · Locations | Reference for directory density and independent links. No generic data table is defined here. |

An ordinal and drag handle preserve order. An event needs disclosure and a directory needs navigation. Those needs do not explain different value weights, divider policies or header density. Stage columns switch at 384 px of data space. The log introduces a Credential label but leaves operation and hike implicit.

**Design basis** · Locations rows, shared type roles and the two studies in A8. Library nodes by column · A1.06 `Vu751`, `YBgtu`.

**Implementation** · [StageManagement][src-stagemanagement] · [OrderedTable][src-orderedtable] · [OrderedRows][src-orderedrows] · [Tags/TagRegistry][src-tags-tagregistry] · [Tags/TagGroupEditor][src-tags-taggroupeditor] · [ApiAccess/AccessLog][src-apiaccess-accesslog] · [EntityList/DirectoryParts][src-entitylist-directoryparts] · [AdminTheme][src-admintheme]

#### A2 · Editing inside grids

**Pending owner decision** · Pencil board `y0pEd`

Edit several records without leaving their parent. Also see the stage selector in C4 and collection panels in C5.

Compare what replaces column headings on a phone. An input may keep an accessible name even when its visible label disappears.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| A2.01 · `x94bQO` | Configuration · Language glossary | Three headings over inputs. A checkbox sits beside the target and a remove action ends the row. The compact view loses the heading line. |
| A2.02 · `ZIp5s` | Field assignments · All owner groups | Each group repeats Field and AI configuration. On phones the field becomes the select label. See A3.03 for two open groups and E2.11 for Save. |
| A2.03 · `nf2GF` | Library · Glossary | Compare input widths and the meaning of the checkbox. Also compare the independent row actions in A1. |
| A2.04 · `JO6jK` | Tag groups · Edit in group | Selected member opens an adjacent form on wide screens and a form below on phones. Edits belong to the group. |
| A2.05 · `lrFbK` | Stage management · Move to position | A companion panel reduces available column space. On phones the same panel follows the order list. |

Editable cells avoid a context switch. A complex member needs multiple fields, while a move needs its current and destination positions. The separate header fills, removed labels, action anchoring and breakpoint choices remain reviewable.

**Design basis** · Glossary row, outlined controls and inline configuration editing. Library nodes by column · A2.03 `s30sr0`.

**Implementation** · [TranslationConfigurations][src-translationconfigurations] · [OrderedTable][src-orderedtable] · [OrderedRows][src-orderedrows] · [Tags/TagGroupEditor][src-tags-taggroupeditor] · [StageManagement][src-stagemanagement]

#### A3 · Opening a record in place

**Pending owner decision** · Pencil board `YJ9mf`

Inspect a record, a batch or a field group in place. Compare the closed log in A1, closed history in A4.03, failed jobs in D3.05 and editor sections in B5.

Compare the last open item with the next closed one. Where does a group end? Submission history and Access log both need review.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| A3.01 · `AxOak` | API access · Events | One event opens at a time. Ruled summaries share five columns. Each detail is a series of label and value pairs. |
| A3.02 · `R5VUw` | Processing · Completed submissions | Each batch opens independently. Rules divide jobs, then stop before the next batch. Repeated owner links truncate beside empty action space. |
| A3.03 · `dJ75W` | Field assignments · Independent groups | Two groups stay open. Each panel repeats the column headings. On phones the headings disappear and each field sits above its selector. |
| A3.04 · `EYC5g` | API access · Credentials | Separate editor sections with an outlined state chip. Grants and dates precede View activity and Revoke. |
| A3.05 · `D4o373` | Locations · Linked hikes | Disclosure stays inside the relationship track. Neighboring route link and primary row keep independent targets. |

The log opens one event. Jobs have separate destinations and occasional retries. Field groups can stay open for cross-group editing. These differences explain the contents and targets. They leave the boundary between groups, emphasis, spacing, chevron and surface treatment open. The owner flagged submission history itself as inconsistent. Do not copy it into Access log.

**How does an open entry end?**

| Behaviour | Access log · A3.01 | Submission history · A3.02 | Field assignments · A3.03 |
| --- | --- | --- | --- |
| What opens | One event ID. The next selection closes the previous one. | Independent batches load jobs when opened. Each has its own page within the history page. | Hikes starts open. The other four groups can open alongside it without changing the draft. |
| Visible hierarchy | Five column headings, a 16 px chevron, an outcome chip and a ruled boundary between events. | A 16 px chevron beside model, date and totals. Rules separate sibling jobs. No equivalent rule distinguishes the final job from the next summary. | Separate panels with 8 px gaps, a minimum 56 px summary, an 18 px chevron and a shaded heading strip per open group. |
| Secondary content | Read-only pairs. The timestamp uses the browser time zone shown above the log. | Stockholm time. Each job repeats its flag, direction, status and linked owner. The link gets at most 218 px or 30% of the grid, whichever is smaller. At least 74 px remains for actions even on success. | A field name and a selector for Manual only or a configuration. One footer applies changes across groups. |
| Narrow layout | The outcome remains with the time. The operation, hike and credential stack above the detail. | Below 600 px the owner link follows the job and a retry action can follow the link. Repeated links increase the distance back to the batch summary. | Below 600 px column headings disappear and each field sits above its control. The footer follows all groups. |

Different actions justify different detail layouts. Review the weak transition between batches, truncation beside unused space, repeated relationship panels and the prominence of Completed independently of the need to retain access to each linked record. Compare the [log layout](https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ApiAccess/ApiAccess.module.scss), [job grid](https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TranslationProcessing/TranslationProcessing.module.scss) and [assignment grid](https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TranslationConfigurations/TranslationConfigurations.module.scss).

**Design basis** · Expanded Location row, separate relationship targets and A8. Library nodes by column · A3.05 `hdN7T`.

**Implementation** · [ApiAccess/AccessLog][src-apiaccess-accesslog] · [ApiAccess/ApiAccess][src-apiaccess-apiaccess] · [EditorSection][src-editorsection] · [Locations/LocationRow][src-locations-locationrow] · [EntityList/Relations][src-entitylist-relations] · [TranslationProcessing][src-translationprocessing] · [TranslationWorkspaceParts][src-translationworkspaceparts] · [TranslationConfigurations][src-translationconfigurations]

#### A4 · Work queues and secondary lists

**Pending owner decision** · Pencil board `y0OcKk`

Locate work and inspect its progress. Includes failed jobs, retries, model eligibility, batches and configuration links.

Compare the same model across a request, a progress summary, a job and history. Which parts need column alignment?

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| A4.01 · `rYCnc` | Translations · Awaiting AI | One model per request row. Eligibility sits between warning text and a submission action. The button drops below on phones. |
| A4.02 · `kD4JZ` | Processing · Current and attention | Progress plus counts by state above a compact retry row. Retry moves below the failure at narrow widths. |
| A4.03 · `cqD4P` | Processing · Submission history | Model, time and totals replace the progress bar. Each batch loads its own jobs. See A3.02 for completed jobs and D3.05 for Retry. |
| A4.04 · `Ihf4D` | Configuration directory | Add sits above both tabs. A blue name, usage count and chevron open one editor. Compare the neutral directory names in A5 and the grid in A1. |
| A4.05 · `RhDub` | Translations · Human queues | One field at a time with a linked owner and relative position. The counter moves below the owner. |

Job recovery, expanding a submission and selecting a configuration are different operations. Their use of surfaces, counts, timestamp emphasis and mobile action alignment is independent. Manual and review queues share one editor. Each directory link has a 65 px minimum height. Adjacent entries have a divider. The full row opens the editor. Its assignment count is supporting text, whereas the count in the editor is a separate link to assignments. Compare whether link colour, the repeated settings icon and the chevron each contribute.

**Design basis** · Workspace tabs, operation progress and listing hierarchy.

**Implementation** · [Translations][src-translations] · [TranslationProcessing][src-translationprocessing] · [TranslationWorkspaceParts][src-translationworkspaceparts] · [TranslationConfigurations][src-translationconfigurations]

#### A5 · Directories and search results

**Pending owner decision** · Pencil board `a3Ar9`

Recognize and open an entity. Tags uses the same primary link inside a column list. Search can also show usage by type.

Compare what stays on the primary link, how a second destination is signalled and what survives on a phone. Tags is in A1.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| A5.01 · `u54zq` | Locations · Trails and areas | Name, country and two relationship tracks. Zero is plain text. At intermediate widths both cards move below the name. |
| A5.02 · `aX5na` | Hikes · Upcoming, ongoing and years | Cover fallback, publication and date share the lead. Location and route keep separate links. |
| A5.03 · `D3eWJ` | Route templates · By ownership | Two linked tracks can carry Owner and Current selection. Neither role uses the publication badge. |
| A5.04 · `gx2zs` | Pages · Logical page | Flag and locale title lead. A public path takes the second column, then sits below. Draft follows the title here. |
| A5.05 · `s3Y2b` | Search · Groups and translations | Related hit and matched translation use different second lines. The primary row remains a keyboard destination. |
| A5.06 · `ReJnz` | Library · Locations | Accepted density, independent targets and alternate input states. Compare desktop hover and focus with the intermediate reflow. |

A cover or locale identifies a record. Status and relationship roles must survive. Draft precedes a hike or location name but follows a page title. Row metadata, group icons, chevrons and empty tracks vary. Relationship layouts use 512 and 832 px container thresholds.

**Design basis** · Location, hike and named relationship rows. Library nodes by column · A5.06 `Cnw6n`, `OaTgk`, `qNG59`.

**Implementation** · [EntityList/Hikes][src-entitylist-hikes] · [EntityList/Pages][src-entitylist-pages] · [EntityList/CollectionDirectory][src-entitylist-collectiondirectory] · [Locations][src-locations] · [SearchWorkspace][src-searchworkspace] · [Tags/TagRegistry][src-tags-tagregistry] · [Tags/TagUsage][src-tags-tagusage]

#### A6 · Finding a page or the next item

**Pending owner decision** · Pencil board `v1yGK`

Navigate a subset while preserving position. Compare directory appends and query limits in D1.

Compare range text, table alignment and the action that advances. A fixed page of positions behaves differently from appended matches.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| A6.01 · `F4yyf9` | Stage management · Ordered footer | Positions share the footer with order persistence. The cluster moves as available space changes. |
| A6.02 · `cM45J` | Reorder tags · Same ordered footer | The save and mode occupy the leading space. Narrow controls wrap onto subsequent lines. |
| A6.03 · `xRFxw` | Access log · Results | The same page-size and step controls align to the end. Retention sits on its own line below. |
| A6.04 · `DYLYi` | Processing · Jobs and history | Only Previous and Next. Jobs and submission history use different fixed page lengths. |
| A6.05 · `Hpb1d` | Human translation · Manual and review | One field position in the heading. Save and next coexists with Previous and Next. |
| A6.06 · `dYqJ9` | Tags · Append | Show more preserves the existing results. The icon chooser also reveals another batch. |

Order and audit pages both offer 12, 20 and 50. Position versus result language is meaningful. End alignment can come from shared footer space, so a single wide capture cannot establish a left alignment rule. Jobs use 30, history 20. Queues advance by acknowledgement. Global search caps each group instead of paging.

**Design basis** · Shared action and outlined control sizes, plus Phase 1 pagination observations.

**Implementation** · [EditorTablePagination][src-editortablepagination] · [OrderedTable][src-orderedtable] · [ApiAccess/AccessLog][src-apiaccess-accesslog] · [TranslationProcessing][src-translationprocessing] · [Translations][src-translations] · [Tags/TagRegistry][src-tags-tagregistry] · [IconPicker][src-iconpicker] · [EntityList][src-entitylist] · [SearchWorkspace][src-searchworkspace]

#### A7 · Revealing related and remaining items

**Pending owner decision** · Pencil board `KdCEH`

Inspect subsets or related entities without losing the parent.

Compare adding another page, retrieving all children and searching inside a relationship. See A6 for paged results and D6 for disclosure controls.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| A7.01 · `w751L` | Hikes, routes and pages · Append | A count and Load more records extend the top-level list. Locations fetches the complete directory. |
| A7.02 · `YcbTO` | Achievements and photos · More or all | The list and detail actions expose different retrieval scopes. One explicitly asks for all remaining items. |
| A7.03 · `Rrn8w` | Library · Count and disclosure | The expanded and zero-count states distinguish an available action from information. |
| A7.04 · `W5SN5d` | Locations · Long relationship | More than five links introduces a local search and a scrolling list. Mobile uses larger targets. |
| A7.05 · `r2tRE` | Tag and group usage · Linked records | Grouped links sit inside the editor, above the fields, with no directory-style relationship control. |

Directories append records, whereas a single operation on a gallery may need all children loaded. A short usage summary and a long searchable list serve different volumes. Count, verb, position and target size still vary.

**Design basis** · Count, named relationship, zero and expanded states. Library nodes by column · A7.03 `Kx0Ij`, `Ub2r4`.

**Implementation** · [EntityList][src-entitylist] · [Tags][src-tags] · [GalleryEditor][src-galleryeditor] · [AchievementsEditor][src-achievementseditor] · [ResourceEditor][src-resourceeditor] · [IconPicker][src-iconpicker]

#### A8 · Reopening the two provisional decisions

**Pending owner decision** · Pencil board `XKQIJ`

Isolate hierarchy from row separation using the existing Phase 1 comparisons.

Earlier studies only. Inspect A3.01–03 together first. Both Access log and submission history need review. The type and surface decisions remain open.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| A8.01 · `li094` | Earlier study A · Stage management | 18 px route and 14 px supporting cells. Compare headers and secondary values with Tags and Access log. |
| A8.02 · `j51lc0` | Earlier study B · Stage management | 16 px throughout the body. Alternative from Phase 1, outside the accepted application. |
| A8.03 · `XMg1Y` | Earlier study A · Access log | Joined dividers. Compare open content, the boundary between events and the narrow stack. |
| A8.04 · `HHPqB` | Earlier study B · Access log | Gaps and rounded surfaces. Alternative from Phase 1, outside the accepted application. |

Sorting, disclosure, compact editing and line wrapping are separate constraints. Compare the other table families before deciding whether either pair can serve them. These are historical studies, including their sample data and labels. The current history layout provides evidence of the grouping problem. It cannot settle the Access log decision.

**Design basis** · Phase 1 reference J5hIqz and access comparisons UREvF and lZlAj. Study nodes by column · A8.01 `WtYPn`, `JZy9A` · A8.02 `h1JBx`, `DeyvA` · A8.03 `lnRlu`, `J7AFQw` · A8.04 `sCosZ`, `vGEm1`.

**Implementation** · [StageManagement][src-stagemanagement] · [ApiAccess/AccessLog][src-apiaccess-accesslog] · [OrderedRows][src-orderedrows] · [Tags][src-tags] · [TranslationProcessing][src-translationprocessing] · [TranslationConfigurations][src-translationconfigurations]

### B · Wayfinding & hierarchy

#### B1 · Entering and moving between workspaces

**Pending owner decision** · Pencil board `b5wHe`

Enter Administration, change workspaces, identify the deployment and leave safely. The root opens Hikes. The settings alias leads to Garmin.

Compare the way back, access to search and the deployment cue. The Field shell changes the whole starting point.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| B1.01 · `e4cQBC` | Standard · Sidebar | 248 px persistent rail. Search precedes three groups. Field, public site and logout sit above the environment. |
| B1.02 · `m55AR2` | Compact · Header and drawer | Below 900 px a menu opens a 224 px drawer. The deployment marker can move independently. |
| B1.03 · `Y5Z4d` | Sign-in · All destinations | Centered password panel. Full-width action and deployment band are inside the panel. |
| B1.04 · `w8cf5` | Field · Active and idle | Centered up to 640 px. Active hike first, or connection test, discovery and planned starts. No standard navigation rail. |
| B1.05 · `o1gVah` | Library · Environment | Bar and movable marker are different interaction targets. Dev tools is local only. |

Authentication and field use justify different shells. Contrast the repeated brand, environment location and public-site exit. The mobile marker is session-positioned. Field omits the standard environment cue. Its navigation is contextual.

**Design basis** · Sign-in, branding, navigation, deployment and Field shell. Library nodes by column · B1.05 `KYGMv`, `M2VEb`, `BaVBc`, `Gpz1e`, `hcn9A`, `HeUtF`.

**Implementation** · [AdminApp][src-adminapp] · [AdminShell][src-adminshell] · [AdminNavigation][src-adminnavigation] · [EnvironmentIndicator][src-environmentindicator] · [Login][src-login] · [AdminBranding][src-adminbranding] · [field/FieldShell][src-field-fieldshell] · [field/FieldWorkspace][src-field-fieldworkspace]

#### B2 · Workspace titles and action priority

**Pending owner decision** · Pencil board `oIs7b`

Orient the user and place workspace actions before changing records. B3 covers nested identity. D1 compares active criteria.

Where does an operator look first for Create, options or a section switch? Compare the number of header lines before the first record.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| B2.01 · `H2kLRP` | Directories · Hikes, Locations, Pages, Routes | List options and Create share the heading. The route title breaks while its action retains space. |
| B2.02 · `IxQIb` | Tags · Registry and reorder | Two create actions sit in the heading. Reorder sits with filters. The order editor replaces the actions with a breadcrumb. |
| B2.03 · `HftD6` | API access · Two tabs | Create credential changes to an options icon in the same title slot. The tabs stay in place below. |
| B2.04 · `c4BFq` | Translations · Both workspaces | A descriptive line precedes tabs. Configuration creation drops to its own line on narrow screens. |
| B2.05 · `rCgFn` | Search · Sticky heading | Help belongs to the heading. The field and result status remain close as the list moves. |
| B2.06 · `pr0co` | Garmin and local Dev tools | Status and configuration actions live inside sections. Replay creation is scoped to a developer panel. |

A heading with one action needs less space than a descriptive configuration page. The icon slot, leading indent, wrap points, case of create verbs and placement of options vary even between list workspaces. Heading and action height remain shared references.

**Design basis** · Locations and Hikes listing headers, translation workspace heading. Library nodes by column · B2.01 `BCWNF`.

**Implementation** · [ResourceListHeader][src-resourcelistheader] · [Tags/TagRegistry][src-tags-tagregistry] · [ApiAccess/ApiAccess][src-apiaccess-apiaccess] · [TranslationWorkspaceParts][src-translationworkspaceparts] · [SearchWorkspace][src-searchworkspace] · [GarminWorkspace][src-garminworkspace] · [developmentTools/DevelopmentTools][src-developmenttools-developmenttools]

#### B3 · Record identity and return paths

**Pending owner decision** · Pencil board `IA8s6`

Identify the saved record and navigate to its parent without losing context. Group membership can introduce an intermediate tag-group crumb. Field assignments is a nested destination even though presented as a tab.

Compare the breadcrumb, the saved name and the operation group. The same words can appear in the crumb, title and first field.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| B3.01 · `pBS5u` | Hikes · Saved resource | Lifecycle below title, publication above it, actions beside it. Links to saved relationships follow. Locations and Pages reuse the header. |
| B3.02 · `jgPyh` | Route templates · Saved resource | Long operations consume the right track. On a phone each wraps onto its own row before saved relationships. |
| B3.03 · `EFNb6` | Tags · Standalone and group | A typed breadcrumb disambiguates the name. Delete is isolated on the right. The edited tag name repeats below. |
| B3.04 · `kRWJz` | Configuration · Edit | Assignment count replaces publication. Restriction text sits underneath Duplicate and Delete. |
| B3.05 · `yQN6J` | Creation · Hike and template | Creation title repeats the leaf. The submit action sits at the end of the form. Hikes insert a mode choice. |
| B3.06 · `Jps8R` | Pages · Published record | Page and language add a public path under the title. No lifecycle or relationship area is needed. |

Publication, lifecycle and assignment constraints are separate facts. New records lack a saved title. Repeating the leaf, prefixing tag names, grouping restrictions and exposing destructive buttons before primary fields are independent choices. No breadcrumb is rendered for ordinary top-level workspaces.

**Design basis** · Breadcrumbs in the [admin navigation study](admin/features/kv-57.pen), listing identity and draft badge.

**Implementation** · [AdminBreadcrumbs][src-adminbreadcrumbs] · [EntityHeader][src-entityheader] · [EditorCreation][src-editorcreation] · [EditorActions][src-editoractions] · [EditorRelationships][src-editorrelationships] · [Tags/TagEditor][src-tags-tageditor] · [Tags/TagGroupEditor][src-tags-taggroupeditor] · [TranslationConfigurations][src-translationconfigurations]

#### B4 · Tabs, modes and the section index

**Pending owner decision** · Pencil board `b4Rcka`

Move among related views or jump to fields. Includes all numbered resource, route template and Garmin indexes. Article language selection is in C3.

Distinguish navigation that changes the URL from a local view switch or a change to form values. The visual affordances overlap.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| B4.01 · `w4m3jU` | Translate · Queue tabs | Counts and a processing signal share one scrolling line. Selection can require a discard confirmation. |
| B4.02 · `XSIyI` | Configuration · Destinations and settings | Assignments has its own address. Shared settings and target languages switch within the same draft. |
| B4.03 · `pztxe` | API access and hike creation | Plain local tabs reset log options on switch. Hike creation changes the form path with a mode control. |
| B4.04 · `fxHMj` | Editor · Persistent index | At 1316 px of available width an index sits beside the form. On narrower workspaces it becomes a sticky disclosure. |
| B4.05 · `lZZGd` | Library · Section navigation | Readiness dots and ordered links share the section definitions. Compare the open compact panel with the full index. |

URL-backed navigation supports history and stable fragment links. A mode may affect input. Count styling, bottom rules, section indicators and the gap around otherwise similar tabs are presentation decisions. The index is single-open and follows the selected section.

**Design basis** · Workspace tabs and section indexes. Library nodes by column · B4.01 `Srdhe`, `qFazu` · B4.05 `lFdew`, `f4Mf5I`, `sFIhG`.

**Implementation** · [TranslationWorkspaceParts][src-translationworkspaceparts] · [Translations][src-translations] · [TranslationConfigurations][src-translationconfigurations] · [ApiAccess/ApiAccess][src-apiaccess-apiaccess] · [HikeWorkspace][src-hikeworkspace] · [SectionIndex][src-sectionindex] · [EditorSections][src-editorsections]

#### B5 · Section disclosure and state

**Pending owner decision** · Pencil board `tBHVc`

Expose an editor, operational test or independent item. Include creation panels, the saved editor, template management, Garmin, Field and credentials.

Compare single-open sections with one open event, independent submission batches and multiple open field groups in A3.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| B5.01 · `D1J8B` | Resource editor · Hikes | Readiness and a count can follow the heading. An unavailable section adds a reason. Narrow summaries wrap independently. |
| B5.02 · `zhoQ1` | Garmin · Status and settings | Tracking activity uses operational state in the first numbered section. The remaining summaries show readiness. |
| B5.03 · `j7ymH0` | Field · Connection test | A single unnumbered summary controls an operational test. Inside actions wrap on a phone. |
| B5.04 · `NG5Ok` | Pages · Unavailable content | The explanatory sentence is part of the summary and moves below the label when space is limited. |
| B5.05 · `SBGLJ` | Library · Section states | Compare the status vocabulary with current readiness. The library still includes Incomplete. Unsaved is independent. |
| B5.06 · `T983w` | Credentials · No numbering | Individual items carry their own status and actions. Open detail is in A3. |

One-open navigation keeps an editing section aligned with its index. Independent items can remain open together. Numbering, disclosure mark, header density, count wrapping, tinted surfaces and gaps can be evaluated separately. A disabled prerequisite needs its reason.

**Design basis** · Accordion status variants and section indexes. Library nodes by column · B5.05 `OHNjF`, `pPvZO`, `VzYI8`.

**Implementation** · [EditorSection][src-editorsection] · [EditorSections][src-editorsections] · [SectionIndex][src-sectionindex] · [ApiAccess/ApiAccess][src-apiaccess-apiaccess] · [GarminWorkspace][src-garminworkspace] · [field/FieldStart][src-field-fieldstart] · [ResourceEditor][src-resourceeditor] · [TranslationProcessing][src-translationprocessing] · [TranslationConfigurations][src-translationconfigurations]

#### B6 · Overflow, input method and reach

**Pending owner decision** · Pencil board `oWQDn`

Expose destinations and secondary actions across input methods.

Compare states at the same width. An off-screen tab, a keyboard hint and a collapsed link each change what can be reached without another action.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| B6.01 · `IquuO` | Queue tabs · Narrow viewport | Three visible parts of one scrollable strip. Processing is selected in the last sample. Counts use their own background. |
| B6.02 · `Mkv3B` | Save and next · Keyboard or touch | At 390 px the hint can force Previous and Next onto another line. The touch profile leaves the actions together. |
| B6.03 · `Y9qHD` | Library · Horizontal navigation | A partial next label signals additional destinations. Compare the settings and API switches in B4. |
| B6.04 · `XxtfU` | Library · Pointer and keyboard | Row identity and the independent relationship targets have distinct focus areas. |
| B6.05 · `nltpc` | Location and search · Independent targets | The directory and search reuse the link and nested relationship. Hover highlights the parent. Tab reaches nested controls. |
| B6.06 · `kEX7X` | Library · Inline cancellation | Compare the text action at rest and in keyboard focus with the filled and outlined choices in D4. |

Keyboard-specific hints can disappear without changing available actions. Scroll affordances, motion and focus outlines need checking independently from the compact grid. The tab samples are visible excerpts. They do not imply that changing scroll position changes the selected tab.

**Design basis** · Mobile scroll, row focus and cancellation states. Library nodes by column · B6.03 `qFazu` · B6.04 `Cnw6n`, `OaTgk` · B6.06 `p8Ym7v`, `CThX5`.

**Implementation** · [TranslationWorkspaceParts][src-translationworkspaceparts] · [Translations][src-translations] · [AdminShortcuts][src-adminshortcuts] · [ShortcutButton][src-shortcutbutton] · [EntityList/DirectoryParts][src-entitylist-directoryparts] · [SearchWorkspace][src-searchworkspace]

### C · Fields & information

#### C1 · Aligning labels and controls

**Pending owner decision** · Pencil board `K4GWy`

Enter a value and understand whether it is required. Shared rows also cover page identity, hike dates, template metadata, tag identity, settings and dialog fields.

Compare the space consumed by the label, the location of guidance and the leading edge. Required and optional must remain distinguishable.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| C1.01 · `Vrm86` | Library · Required, stacked and validation | 16 px labels. Required is medium primary with a 2 px leading edge. Optional is regular secondary. Control height is 40 px. |
| C1.02 · `mQ2aQ` | Location creation · Identity and notes | Accent follows the panel. Storage guidance starts at the input, long optional text uses the full row. |
| C1.03 · `BYKr0` | Template details · Shared tracks | Single-line name, controlling checkbox and dependent name. Guidance follows the control track. |
| C1.04 · `CRw8M` | Garmin · Device settings | Compact number with suffix and helper. A long label wraps even on a wide screen. |
| C1.05 · `FFFnG` | Configuration · Shared settings | A full-width error sits alongside the field layout. Compare outlined selects and long instructions in the populated form in C3.07–08. |
| C1.06 · `sF6f1` | Dev tools · Replay and sign-in | Standalone label sits above the selection even with room alongside. Login uses the same stacked convention. |

The available group selects 112, 128 and 160 px label tracks at 360, 480 and 640 px when controls fit. Compact, standard, medium and wide inputs use 160, 240, 320 and 480 px. Text length warrants full width. Standalone labels, parenthesized optional copy in credential creation and varying message placement still need review.

**Design basis** · Field rows, outlined inputs and input geometry. Library nodes by column · C1.01 `rGfDx`, `xmnQc`, `tkqsA`.

**Implementation** · [EditorFieldRow][src-editorfieldrow] · [adminFormLayout][src-adminformlayout] · [Fields][src-fields] · [EditorFieldset][src-editorfieldset] · [MapShareSettings][src-mapsharesettings] · [TranslationConfigurations][src-translationconfigurations] · [Login][src-login] · [developmentTools/DevelopmentTools][src-developmenttools-developmenttools]

#### C2 · Reading values, dates and restrictions

**Pending owner decision** · Pencil board `evkNH`

Read facts and constraints without editing. Covers credential grants, event IDs, Garmin operations, derived stage values, Field readings and translation status.

Compare aligned definitions with right-aligned measurements, metric labels under values and prose. Look for how each layout represents absence.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| C2.01 · `cWcbW` | Garmin and API · Shared read-only fields | Labels lead. Garmin uses dashes while credentials explain absence. Compare event details in A3. |
| C2.02 · `xzLf0` | Field · Telemetry and overnight | Telemetry pushes values to the far edge. Overnight places the large value above the caption. Phone width retains the pairs. |
| C2.03 · `mq3kj` | Library · Read-only tracks | Multiline detail aligns to its first line, then stacks. Compare fixed single-line values. |
| C2.04 · `uVfWp` | Stage completion · Derived facts | A derived status shares the form with an editable date. Unavailable has a different meaning from an unset value. |
| C2.05 · `a27QqE` | API access · Permission reference | An icon and explanation lead each column. The content scope is grouped separately. Mobile stacks the same categories. |
| C2.06 · `K1ETCV` | Translation popover · Facts | Short labels and values follow commands in a constrained overlay. Status is repeated at the top. |

Telemetry benefits from comparable numbers. Descriptive text can wrap. Keep never, unknown, zero, inapplicable and unavailable distinct. Compare label weight, alignment and the repetition of status. Log timestamps are client-local with an explicit zone while hike dates use the hike zone.

**Design basis** · Read-only paired and stacked rows, Field overview and tracking. Library nodes by column · C2.03 `c5WUp0`, `u2iy3`, `YINBE`.

**Implementation** · [EditorFieldRow][src-editorfieldrow] · [ApiAccess/PermissionReference][src-apiaccess-permissionreference] · [GarminWorkspace][src-garminworkspace] · [StageCompletionsEditor][src-stagecompletionseditor] · [field/FieldReadings][src-field-fieldreadings] · [field/OvernightOverview][src-field-overnightoverview] · [TranslationPopover][src-translationpopover]

#### C3 · Source, translation and long text

**Pending owner decision** · Pencil board `uWCX3`

Write short or long multilingual content, inspect a source and anticipate a save. Also applies to location notes, geographic labels and supported card text. The third row compares shared instructions at both widths with per-language instructions and glossary editing.

Compare simultaneous fields, a single manuscript and instructions that grow with their content. How far is Save from the controls it affects?

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| C3.01 · `jwYfa` | Hikes · Title and other short fields | Three simultaneous fields with flags and independent state. Also used by location names, tags, gallery and achievements. |
| C3.02 · `X9d3lA` | Article · Summary and manuscript | A language switch replaces multiple editors. Markdown preview expands underneath its own control. |
| C3.03 · `viUsz` | Translate · Manual and review | Read-only Czech beside two drafts. Last-change times and saved versus anticipated states add height. On phones the source precedes targets. |
| C3.04 · `Y8sbTH` | Gallery and achievements · Chosen field | The record editor selects a field before presenting its localized inputs. Icon and order sit between selection and title on achievements. |
| C3.05 · `xqpk4` | Pages · Independent locale | Page and language identify the record. The content section depends on the chosen page. No Czech target comparison is implied. |
| C3.06 · `c3fhkh` | Library · State and protection | Protection and approval answer different questions. Compare the older state vocabulary and forecast with the active editor. |
| C3.07 · `lQLRC` | Configuration · Populated shared settings | The assignment count opens a separate destination. Compact controls give way to a full-width text area. As it grows, the only save action moves down. |
| C3.08 · `MEUi9` | Configuration · Narrow settings | The actions wrap above the tabs. Stacked labels and reflowed instructions increase the distance to Save. |
| C3.09 · `U18tE` | Configuration · Target language | Language instructions share the draft with the glossary. Compare the save position with the shared tab and the article preview above. |

A single long editor saves space. Human review needs side-by-side context and protected fields require explicit decisions. Compare flag placement, label visibility, status repetition, source controls and when preview or metadata displaces an action. Source order is Czech, English, Swedish. Configuration uses targets only. Shared and language instructions start at three lines and grow with the text. Full width follows the long-text convention. At production length the form separates Save and Saved from the model, reasoning level and tabs by several viewports. Review height and feedback independently of width. See C1.05 for an error and E2 for the footers.

**Design basis** · Inline language inputs, status transition, protection and translation popover. Library nodes by column · C3.01 `u2Kydo` · C3.06 `jA4E1`, `VzAgo`, `mnKn8`.

**Implementation** · [ManagedTranslationField][src-managedtranslationfield] · [EditingTextField][src-editingtextfield] · [AdminMarkdownPreview][src-adminmarkdownpreview] · [TranslationPopover][src-translationpopover] · [TranslationStatusTransition][src-translationstatustransition] · [Translations][src-translations] · [GalleryEditor][src-galleryeditor] · [AchievementsEditor][src-achievementseditor] · [PageLocaleIdentity][src-pagelocaleidentity] · [TranslationConfigurations][src-translationconfigurations]

#### C4 · Comparing values and editing stages

**Pending owner decision** · Pencil board `Yxo9j`

Compare start and end, plan and observation, or move through a sequence of stages. Applies to hike General, Geography, actual recordings, stage corrections and template review.

Compare two-axis forms with a selector-driven record. Do the axes and their labels stay clear when the fields stack?

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| C4.01 · `L7gXR` | Hike · Timeline | Planned and actual share Start and End tracks. Narrow form repeats the labels inside each date group. |
| C4.02 · `EnTFo` | Hike · Geography | Start and End become column headings. Coordinates share labels and automation space. Mobile repeats all three labels. |
| C4.03 · `PklkE` | Route templates · Stage selector | One selected record, followed by its fields. Review adds progress alongside the selector. See D4 for its save pair. |
| C4.04 · `vWC52` | Tracking · Local date and time | A zone explanation sits below the control. Compare the shorter stage date with an optional time. |
| C4.05 · `tbJsd` | Completion · Include time | Date-only storage remains a distinct path. The checkbox changes the precision of the field. |
| C4.06 · `i3lMYc` | Library · Timeline | Shared panel comparison at the established desktop width. |

Shared axes reduce repeated labels. Turning columns into groups must preserve meaning. Separate date precision and time-zone feedback are functional requirements. The order of headings, automation gutters and repeated labels is a separate decision.

**Design basis** · Timeline panels and paired field rows. Library nodes by column · C4.06 `X0tzF`.

**Implementation** · [EditorComparison][src-editorcomparison] · [HikeDates][src-hikedates] · [HikeWorkspace/HikeFields][src-hikeworkspace-hikefields] · [DateTimeField][src-datetimefield] · [StageCompletionsEditor][src-stagecompletionseditor] · [TemplatePreparation][src-templatepreparation] · [TrackCollections][src-trackcollections]

#### C5 · Lists beside detail editors

**Pending owner decision** · Pencil board `fFSEX`

Manage collections within a parent. Photos use a thumbnail master in C7. Template stages also support direct selection in C4 and reordering in A1.

Compare how an item is selected, added and saved. Narrow views move the detail below the register. A selected item can be far from its form.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| C5.01 · `eljET` | Stages · Itinerary | Number plus completion summary. Bulk controls precede the pair. The selected stage owns the footer. |
| C5.02 · `nj1Zi` | Overnight stays · Stay register | The add action precedes named, dated stays. Accommodation and location have separate panels. |
| C5.03 · `QiJhO` | Information cards · Empty collection | An add action and a reserved detail area stay visible without an item. Compare simple value rows below. |
| C5.04 · `HNjBH` | Achievements · Icon records | A text and icon choice drives a detail editor. Order and localized title use different tracks. More records load outside the pair. |
| C5.05 · `GdvcU` | Tags · Group membership | Member actions operate on the group draft. Compare the open editor in A2 with add-existing and creation actions. |
| C5.06 · `wmrVn` | Location · Country codes | Simple values edit directly in the collection. Add precedes existing rows. Compare glossary cells in A2. |

A one-value collection does not need a record form. Selection, independent child persistence and bulk operations justify a split. The empty right-hand side, scroll region, action position, order editing and location of Load more differ. Compare whether secondary actions still read as belonging to their item.

**Design basis** · Editor panels, collection actions and field spacing.

**Implementation** · [EditorCollection][src-editorcollection] · [EditorRecord][src-editorrecord] · [EditorPanels][src-editorpanels] · [HikeWorkspace/HikeCards][src-hikeworkspace-hikecards] · [AchievementsEditor][src-achievementseditor] · [StageCompletionsEditor][src-stagecompletionseditor] · [OvernightStaysEditor][src-overnightstayseditor] · [Tags/TagGroupEditor][src-tags-taggroupeditor]

#### C6 · Binary, multiple and explicit choices

**Pending owner decision** · Pencil board `fbpIt`

Choose scope, set a configuration, record an assessment or grant a permission. Include the glossary Keep Czech term checkbox, translation protection, stage precision and publish actions.

Compare what selecting a control commits. A preference, a permission dependency, an editorial action and a recorded absence have different consequences.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| C6.01 · `wC4QT` | Tags and groups · Applicability | A radio choice gates multiple checkboxes. Explanation stays underneath. Choices change to a column on a phone. |
| C6.02 · `B9MjF4` | Credentials · Dependent grants | A write implicitly selects Read and locks it. The warning sits by the first permission. Credential name has no required accent here. |
| C6.03 · `ghTHN` | Location · Hiking season and ratings | Months wrap into another row. Zero, N/A and Unrated are independent of star selection. |
| C6.04 · `O9Stp` | Hike creation · Mutually exclusive modes | Mode selection sits above the numbered form. A template checkbox below instead controls a dependent text value. |
| C6.05 · `lE7FO` | Pages · Search visibility | A value selector represents a boolean. Contrast the direct checkboxes and the protection switch in the library. |
| C6.06 · `l6qzOk` | Field · Accommodation | The type and optional name share one outline. The regular stay editor uses a labelled field instead. |

The choices have different cardinality. A write permission has a prerequisite, and zero must survive as a rating. The library favors switches for genuine binary settings. Compare page visibility, checkboxes and explicit action buttons without collapsing them into one interaction. Credential creation disables submission for an empty name even though the input lacks the required styling.

**Design basis** · Accommodation control, protection switch and form conventions. Library nodes by column · C6.05 `VzAgo` · C6.06 `HBKN1`.

**Implementation** · [Tags/Applicability][src-tags-applicability] · [EditorCheckbox][src-editorcheckbox] · [ApiAccess/CredentialForm][src-apiaccess-credentialform] · [MonthField][src-monthfield] · [RatingField][src-ratingfield] · [Fields][src-fields] · [AccommodationControl][src-accommodationcontrol] · [TranslationConfigurations][src-translationconfigurations] · [TemplatePreparation][src-templatepreparation]

#### C7 · Staging files and managing media

**Pending owner decision** · Pencil board `jdDLC`

Choose and review local assets for a record or import. Covers new templates, hike preparation, recording imports, gallery photos, featured and cover selection, logos, achievements and replacement geometry.

Compare the file picker, what stays visible after selection and where an operator removes or accepts the change.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| C7.01 · `ZUq21` | Route templates · New and prepared | Single picker, optional metadata, staged filename and Remove precede direction and itinerary. Hike preparation shares this control. |
| C7.02 · `gR2rp` | Hike · Actual route files | GPX or ZIP and tracking files have separate semantic panels. Local timestamps and an explicit save share the scope. |
| C7.03 · `xhH43` | Locations · Logo | A single image action belongs to a dedicated section save. Compare the gallery upload and record controls below. |
| C7.04 · `Q978AS` | Hike · Gallery | File selection, thumbnail, selected photo, cover and featured actions, original download and deletion use separate positions. |
| C7.05 · `pVOij` | Achievements · Icon instead of a photograph | Choose icon beside the saved icon name. Deletion belongs to the selected record, followed by loading more records. |
| C7.06 · `ZWPyp` | Stage management · Replace geometry | Per-stage file replacement is under the row menu. The parent template picker stays outside this menu. |

An import requires orientation and provenance. A staged change must preserve saved media. The presentation of Remove, replacement, per-record delete, status and load-more differs even where the action only affects the selected item. The image is a local sample. Provider-specific processing was not run.

**Design basis** · Upload and record action roles, nested footer and icon chooser.

**Implementation** · [UploadButton][src-uploadbutton] · [RouteFileUpload][src-routefileupload] · [HikeImport][src-hikeimport] · [HikeDatasets][src-hikedatasets] · [TemplatePreparation][src-templatepreparation] · [GalleryEditor][src-galleryeditor] · [GalleryCover][src-gallerycover] · [PendingImageOperation][src-pendingimageoperation] · [PendingUploadRow][src-pendinguploadrow] · [StageManagement][src-stagemanagement] · [ResourceEditor][src-resourceeditor]

#### C8 · Related fields and independent content

**Pending owner decision** · Pencil board `yuosB`

Group fields that belong together and show what is inherited, editable or independently authored.

Compare full-width copy, locale identity, short facts and adjacent groups. The same panel can contain either a single value or a complete subform.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| C8.01 · `P4UNr` | Pages · Independent locale | The stored page and language generate a public path. No source and target editor is involved. Compare language controls in C3. |
| C8.02 · `dlJWP` | Page body and portrait · Manual copy | Introduction, Markdown, preview action and image description share the locale. Missing publication data is explained at the field. |
| C8.03 · `r8Znq` | Hike · Translation and preview | Preview stays with the source. Compare the language controls and long-form editor with independent page text. |
| C8.04 · `BB5nm` | Location · One fact or two | Water availability fills a row alone. Overnight rules and restrictions use two panels with the same control and stack when narrow. |
| C8.05 · `OkAeb` | Location · Access and identity | A website uses one field. Location type and country codes combine a selector, a collection and removal controls. |
| C8.06 · `BiJEY` | Library · Paired to stacked | Read-only values keep label and control tracks. Compare the alignment of editable, disabled and informational versions. |

Independent locales and managed translations have different ownership. Markdown still raises the same width, helper and preview-placement questions. Page introduction and body can pair from 63 rem of panel space. The left-to-right grouping becomes an order decision on a phone.

**Design basis** · Paired and stacked fields, full-width copy and preview placement. Library nodes by column · C8.06 `c5WUp0`, `u2iy3`.

**Implementation** · [EntityEditorPanels][src-entityeditorpanels] · [EditorPanels][src-editorpanels] · [EditorFieldRow][src-editorfieldrow] · [Fields][src-fields] · [PageLocaleIdentity][src-pagelocaleidentity] · [AdminMarkdownPreview][src-adminmarkdownpreview] · [ManagedTranslationField][src-managedtranslationfield] · [Locations][src-locations] · [ResourceEditor][src-resourceeditor]

### D · Actions & overlays

#### D1 · Filtering, sorting and finding

**Pending owner decision** · Pencil board `UkBeU`

Narrow directories, sort them, find a record in context or open global search. Hikes uses status and recent or name. Locations uses kind, templates attachment, Pages language. All three support name order.

Compare how a query starts, what it changes and how the user clears it. Finding a position leaves the sequence intact.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| D1.01 · `cTcvA` | Hikes, Locations, Routes and Pages | List options combines search, entity filter and sort. Done closes the dialog. Applied text and Reset list appear above groups. |
| D1.02 · `p3LkO` | API access · Log | Credential, outcome and local date bounds replace sorting. View activity preselects a credential. The reset summary is shared. |
| D1.03 · `UDGyb` | Tags · Registry | Inline query and applicability. Reorder sits alongside on desktop. Phone width stacks the toolbar. No applied summary. |
| D1.04 · `dqt2l` | Tags · Find in order | Match position above an intact order. The nonmatching group is still present. Compare highlighting with D3. |
| D1.05 · `fWUZf` | Search · Cross-resource | Persistent query, explicit title and result count. Arrow traversal focuses a primary row. Related records remain separate links. |
| D1.06 · `OFXIa` | Library · List options | Compare dialog sizing, action order and reset state. D2 covers selection inside an editor. |

An order search cannot hide surrounding items. Global search restores its query and caps groups. A tag lookup starts at three characters. Compare filter visibility, clear affordances and use of counts across the ordinary lists. Log order is fixed newest first. The filter dialog can disable Done on reversed dates.

**Design basis** · List options and applied filters. Library nodes by column · D1.06 `zWToH`, `vCHla`.

**Implementation** · [EntityList/ListOptions][src-entitylist-listoptions] · [Locations][src-locations] · [Tags/TagRegistry][src-tags-tagregistry] · [SearchInput][src-searchinput] · [SearchWorkspace][src-searchworkspace] · [ApiAccess/AccessLogOptions][src-apiaccess-accesslogoptions] · [OrderedTable][src-orderedtable]

#### D2 · Choosing an item

**Pending owner decision** · Pencil board `vaWlH`

Pick a linked resource, tag, icon or configuration. D1 covers filtering the workspace itself. C6 covers finite choice sets.

Compare immediate selection, explicit Add and a dialog with a confirmation button. Check what happens to the query and the current value.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| D2.01 · `EZAAG` | Reference fields · Hike creation | Autocomplete anchored to the control. A selection updates the parent draft. Template ownership and route choice share this family. |
| D2.02 · `EQJoL` | Tag assignment · Entities and groups | Inline search, minimum-length guidance and an Add action. The query stays available after failure. |
| D2.03 · `zU5qb` | Tags and achievements · Icon picker | Search and a three-column grid become two columns. Cancel comes before Use icon. More icons can be revealed inside the dialog. |
| D2.04 · `n9FFQG` | Translation assignments · Configuration | A compact selector in an editable row. Changes accumulate for one save. An empty assignment is Manual only. |

An icon grid needs visual inspection. A tag can conflict with existing scope or membership. Compare the number of confirmations, visible placeholder, clear behavior and placement of inline feedback. Relationship collections add a search when there are more than five entries and constrain the visible result list.

**Design basis** · Autocomplete, outlined controls and icon chooser. Library nodes by column · D2.01 `iIAEn` · D2.04 `Rewdk`.

**Implementation** · [ReferenceField][src-referencefield] · [Tags/TagSelector][src-tags-tagselector] · [IconPicker][src-iconpicker] · [IconPickerDialog][src-iconpickerdialog] · [TranslationConfigurations][src-translationconfigurations] · [EntityList/Relations][src-entitylist-relations] · [EntityList/RelationshipCollection][src-entitylist-relationshipcollection]

#### D3 · Row actions, ordering and side effects

**Pending owner decision** · Pencil board `p7lZHv`

Act on an ordered item, a link, a failed job or a planned hike without changing the wrong record. Includes the drag and position controls in A1 and A2.

Which action follows the whole row and which needs its own target? Compare how the operator knows what will be saved.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| D3.01 · `VMAqx` | Tag and group order · Moved | Keyboard movement leaves two highlighted positions and an unsaved footer. The parent group has its own draft. |
| D3.02 · `P29Fi3` | Stage management · Menu and move | The trailing menu includes movement as well as file replacement and removal. A separate position button opens the A2 panel. |
| D3.03 · `oniDJ` | Hikes · Card settings | A newly added card changes the list and the detail surface. Delete and URL validation stay close to the selection. |
| D3.04 · `FPjmJ` | Search and directories · Link targets | The primary row link stretches. A relationship remains a separate destination. Hover and focus have separate reference states in A5. |
| D3.05 · `LJbJc` | Translation history · Nested actions | A failed job offers Retry inside a batch. Two pager pairs control different lists. A4.03 shows closed batches and A3.02 shows completed jobs. |
| D3.06 · `k4eyJ` | Field · Planned start | The record name and scheduling detail lead directly to an explicit start action. Replay controls stay in their own panel. |

Moving, routing, selecting and disclosing require different semantics. The menu duplicates a direct move affordance. Tag order, group membership and record drafts signal changed items differently. Two visually identical pager pairs in expanded history have different scopes.

**Design basis** · Location row interactions, action targets and ordered table studies.

**Implementation** · [OrderedRows][src-orderedrows] · [OrderedTable][src-orderedtable] · [StageManagement][src-stagemanagement] · [Tags/TagGroupEditor][src-tags-taggroupeditor] · [HikeWorkspace/HikeCards][src-hikeworkspace-hikecards] · [EntityList/DirectoryParts][src-entitylist-directoryparts] · [TranslationProcessing][src-translationprocessing] · [field/FieldStart][src-field-fieldstart] · [field/FieldReplayControls][src-field-fieldreplaycontrols]

#### D4 · Commands, shortcut hints and wrapping

**Pending owner decision** · Pencil board `AYYy0`

Trigger commands, expose keyboard navigation and communicate disabled states. Header actions are in B2–B3, row operations in D3 and dialog ordering in D5.

Compare primary, secondary and destructive actions, their order, and the space taken by keyboard hints. Narrow captures here still have a keyboard.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| D4.01 · `r7sLsP` | Library · Button states | Primary, hover, secondary, keyboard focus, destructive, disabled and inline roles. The shortcut belongs inside its action. |
| D4.02 · `ZWDDV` | Review stages · Directional saves | Save and previous and Save and next are the primary navigation. On a phone they wrap and the boundary explanation follows. |
| D4.03 · `PwboM` | Translation · Save and advance | A filled shortcut action is separated from uncommitted navigation. Directional navigation sits below on narrow screens. |
| D4.04 · `lAKee` | Field · Overnight review | Review and its persistence state precede rejection. Secondary danger moves onto another line. |
| D4.05 · `QzR74` | System · Connection and test | Test belongs to a panel. Password save remains at section level. Retry in a message has a smaller target. |
| D4.06 · `eHnfg` | Record operations · Publish and delete | Entity publication, recalculation and deletion are visible together. The same action roles also appear in compact form. |
| D4.07 · `WZxND` | Local tools · Replay | Create requires a selection. The operational version exposes equal-weight controls for changing speed and pausing. |

Shared theme sets 44 px standalone actions, 30 px inline and enlarged touch hit areas. Keyboard hints depend on input capability and can change at the same width. Compare verb specificity, icon-only commands, whether disabled actions explain themselves and which direction is primary.

**Design basis** · Button roles and Save and next with shortcut. Library nodes by column · D4.01 `L0D6ds`, `uRVJz`, `wBsAt`, `a2FOq`, `N8CRX`, `awz7d`, `nJnzx`, `sl3nT`.

**Implementation** · [EditorActions][src-editoractions] · [ShortcutButton][src-shortcutbutton] · [PersistenceControls][src-persistencecontrols] · [AdminShortcuts][src-adminshortcuts] · [TemplatePreparation][src-templatepreparation] · [TrackCollections][src-trackcollections] · [Translations][src-translations] · [ConnectionTestPanel][src-connectiontestpanel] · [field/OvernightReview][src-field-overnightreview]

#### D5 · Dialog actions and consequences

**Pending owner decision** · Pencil board `aAS83`

Confirm irreversible work, collect input, show a one-time result or explain an action. Other confirmation callers include publication, paid translation and retry, deletion, bulk changes, discovery, replay and lifecycle transitions.

Compare where the safe action sits, what initially receives focus and how the user verifies the affected record.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| D5.01 · `vndX8` | Library · Consequential action | Shared dialog, consequence and cancellation reference. Compare the ordering of primary and safe actions. |
| D5.02 · `FDmYN` | Navigation · Dirty exit | A concise consequence with no extra fields. Cancel is the protective path. |
| D5.03 · `zpNnb` | Hike deletion · Typed identity | The exact name gates the action. The destructive option and Cancel follow the form. Field completion and cancellation share the name check. |
| D5.04 · `k3pzO` | Tag deletion · Affected entities | Linked records extend the consequence. Group deletion can list members. A changed preview can require a second confirmation. |
| D5.05 · `PkltR` | Field · Reject a night | A consequence wraps above the action pair. Arming and starting use the same confirmation family. |
| D5.06 · `dO4IP` | API access · Create and reveal | Create then Cancel on the form. The one-time result has Copy token and a single Done action. Specimen value is synthetic. |
| D5.07 · `NFkkm` | Search · Keyboard help | One Close action. Compare Done and Reset in D1, Cancel and Use icon in D2. |
| D5.08 · `INRqH` | Access log · Invalid range | An error inside the dialog prevents Done while Reset remains available. |

Typed identity and affected links are justified by consequence. Cancel-first focus is distinct from visual order. Headers, safe action position, danger styling, neutral secondary color and close verbs vary. Treat copied data and a destructive command as different tasks.

**Design basis** · Consequential action, dialog title and button order. Library nodes by column · D5.01 `h7xb9P`.

**Implementation** · [AdminDialog][src-admindialog] · [AdminConfirmation][src-adminconfirmation] · [Tags/TagDeletion][src-tags-tagdeletion] · [ApiAccess/CredentialForm][src-apiaccess-credentialform] · [ApiAccess/AccessLogOptions][src-apiaccess-accesslogoptions] · [IconPickerDialog][src-iconpickerdialog] · [SearchWorkspace][src-searchworkspace] · [field/FieldWorkspace][src-field-fieldworkspace]

#### D6 · Context, automation and disclosure

**Pending owner decision** · Pencil board `UaKXD`

Show source, alternatives, navigation or consequences in context. Includes managed fields, automation groups, inline selectors, glossary switches and expandable relationships.

Compare an editor that stays in place with a small anchored surface and a large disclosure. Each changes how much of the source remains visible.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| D6.01 · `ufDft` | Article · English and Czech | The source appears beside the target, then above it. Preview belongs to the active editor. Compare the Czech-only preview in C3. |
| D6.02 · `O6E480` | Overnight · Source priority | The wand controls a group of related fields. The anchored popover names the affected values. Bulk operations remain separate. |
| D6.03 · `jELZR` | Section jump · Narrow workspace | Compact index opens a list above the editor. Number, dot and destination carry different information. See B4 for the sidebar. |
| D6.04 · `gk9PT` | Translation field · State popover | Action, approval and protection share a constrained surface. Contrast the wand switch and its group scope. |
| D6.05 · `D3aTzY` | Relationships · Multiple or none | A count disclosure contains distinct links. A sole relation can be named directly. Empty collections retain counts. |
| D6.06 · `W8GGr` | Inline controls · Editing a route | A controlling checkbox leaves the dependent control in place. Compare the location field and helper to the picker in D2. |

Anchors preserve the editing position. Different ownership of a wand group, a translation and a relationship must stay explicit. Visibility by default, how to close, width and order of actions versus evidence remain review questions.

**Design basis** · Translation popover, section disclosure and relationships. Library nodes by column · D6.04 `mnKn8` · D6.05 `Kx0Ij`, `i2nzF`, `Ub2r4`.

**Implementation** · [WandSourcePopover][src-wandsourcepopover] · [HikeAutomationIndicator][src-hikeautomationindicator] · [BulkWandActions][src-bulkwandactions] · [TranslationPopover][src-translationpopover] · [ManagedTranslationField][src-managedtranslationfield] · [SectionIndex][src-sectionindex] · [EntityList/Relations][src-entitylist-relations] · [TemplatePreparation][src-templatepreparation]

#### D7 · When an operation is unavailable

**Pending owner decision** · Pencil board `u7cbM`

Explain when an operation can proceed and when it needs an explicit commitment.

Compare prerequisites, destructive outcomes and blocked commands. A disabled button and an explicit explanation can signal different routes forward.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| D7.01 · `tVIT7` | Configurations · Assigned or unused | An assigned configuration explains how to unlock Delete. An unassigned one uses the common confirmation with the record name. |
| D7.02 · `jMO7Q` | API access · Revoke | The action is attached to one expanded credential. A named confirmation describes the loss of access. |
| D7.03 · `HSxKd` | Hike · Unsaved changes | A blocked publication action explains how to proceed below the commands. Compact actions wrap separately. |
| D7.04 · `SEkr9` | Page creation · Prerequisite | The locked section stays visible. Its reason appears beside the heading above the creation footer. |
| D7.05 · `pkBa5` | Review stages · End of sequence | The footer preserves both directions and explains the boundary locally. Compare Prev and Next in A6. |
| D7.06 · `vkz1Y` | Library · Disabled and cancel | Compare action eligibility with dismissal and the stronger destructive treatment in D4–D5. |

A blocked action, a confirmation and a typed challenge address different conditions. Compare how eligibility is conveyed before invocation and whether the destructive action has a clear subject. Configurations and credentials reuse the common confirmation mechanism.

**Design basis** · Disabled and destructive button roles and unavailable panels. Library nodes by column · D7.06 `awz7d`, `p8Ym7v`, `N8CRX`.

**Implementation** · [AdminConfirmation][src-adminconfirmation] · [AdminDialog][src-admindialog] · [TranslationConfigurations][src-translationconfigurations] · [ApiAccess/ApiAccess][src-apiaccess-apiaccess] · [EditorActions][src-editoractions] · [EditorSection][src-editorsection] · [TemplatePreparation][src-templatepreparation] · [admin/confirm][src-admin-confirm]

#### D8 · Confirmation roles and extra choices

**Pending owner decision** · Pencil board `coTDR`

Explain a consequence and distinguish consent to a new scope from leaving or replacing work.

The same confirmation component has several layouts. Compare action emphasis, leading symbols, changing counts and the location of the escape route.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| D8.01 · `zTcwp` | Garmin and Field · Discovery | Arm and disarm use the compact setting. The consequence names the automatic event. Compare a typed challenge in D5. |
| D8.02 · `fuBgH` | Stays and stages · Bulk wands | The leading icon changes with the automation direction. Both use a filled action and neutral Cancel. |
| D8.03 · `y6aH7` | Child record · Concurrent edit | The existing value is a third action after Cancel. It wraps to another row. Compare the inline resolution in E2. |
| D8.04 · `UXJL6` | Translations · Initial submission | A count is part of the confirmation button. The informational treatment also applies to a single retry. |
| D8.05 · `VNNt1` | Translations · Changed eligibility | The revised cost scope needs a new decision. Compare revised and authorized counts with a simple retry. |
| D8.06 · `CHweo` | Library · Consequential action | Use this to compare leading marks and action hierarchy across D5, D7 and D8. |

Cancel takes initial focus in the common confirmation. Cost, a changed request count, a destructive action and a recoverable conflict require different information. Button placement, choice of icon and wrapping remain open. Direct confirmation states use application messages and sample values. No requests were submitted.

**Design basis** · Consequential action and keyboard focus. Library nodes by column · D8.06 `h7xb9P`.

**Implementation** · [AdminConfirmation][src-adminconfirmation] · [AdminDialog][src-admindialog] · [admin/confirm][src-admin-confirm] · [admin/saveFields][src-admin-savefields] · [BulkWandActions][src-bulkwandactions] · [GarminWorkspace][src-garminworkspace] · [field/FieldWorkspace][src-field-fieldworkspace] · [Translations][src-translations] · [TranslationProcessing][src-translationprocessing]

### E · Status & feedback

#### E1 · Distinguishing different kinds of status

**Pending owner decision** · Pencil board `Eqvxv`

Distinguish a fact about the record from its completeness, an edit in progress and an operation outcome.

Publication, lifecycle, readiness, persistence and operation results can appear together. Compare what each shape, colour and position tells the reader.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| E1.01 · `L61FwZ` | Library · Readiness | Six section assessments, including states that preclude editing. |
| E1.02 · `X3eoO8` | Library · Identity and progress | Lifecycle is independent of draft publication and an unsaved change. |
| E1.03 · `ewp7k` | Hike and location · Section assessments | Optional and unavailable have context. Not assessed adds a state outside the six reference examples. |
| E1.04 · `l8Ni0Z` | Hikes · Record and directory | Draft sits alongside Unsaved. Lifecycle moves below the title. The directory uses the same lifecycle with a date. |
| E1.05 · `q0WRu` | Credentials and events · Two vocabularies | Active or revoked describes a credential. Successful or denied describes an event. Neither is publication. |
| E1.06 · `ubfnq` | Processing · Aggregate and item | Counts, a progress bar and a failure line compete for emphasis. The attention list offers a retry per job. |
| E1.07 · `vqs2f` | Translation queue · Proposed state | Saved and After saving name a transition. A state may be repeated for each target language. |

The meanings justify separate vocabularies. Compare neutral versus warning treatments, fixed-width lifecycle rows, line wrapping and repeated unsaved signals before consolidating indicators. The last lifecycle strip is a direct component fixture.

**Design basis** · Readiness, lifecycle, persistence and translation status. Library nodes by column · E1.01 `rGgDJ`, `WhWjP`, `OSzgZ`, `y67jt`, `fquf8`, `cy4dG` · E1.02 `llgBz`, `FapgQ`, `qSOJS`, `b5T1G`, `NRXZ0`, `vz46G` · E1.07 `jA4E1`.

**Implementation** · [DraftBadge][src-draftbadge] · [UnsavedBadge][src-unsavedbadge] · [LifecycleStatus][src-lifecyclestatus] · [EditorSection][src-editorsection] · [EditorSections][src-editorsections] · [ApiAccess][src-apiaccess] · [TranslationProcessing][src-translationprocessing] · [TranslationStatusTransition][src-translationstatustransition] · [EntityHeader][src-entityheader] · [EntityList][src-entitylist]

#### E2 · Saving, staging and resolving changes

**Pending owner decision** · Pencil board `XtvMt`

Identify the scope of a save and the route back to a safe state.

Compare the same edit before, during and after a save. Notice which action commits the change, where recovery appears and which state belongs to the parent.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| E2.01 · `WQOOd` | Library · Persistence | Not yet saved, Unsaved, Saving, Saved and Save failed. Compare the operation-level progress reference below. |
| E2.02 · `e4mOH` | Tag group · New, dirty, saving and failed | The save button stays in place. A failed request adds a message and returns the status to Unsaved. |
| E2.03 · `wxkTu` | Saved record · Auto or manual | Draft hike sections autosave. Template details require an explicit save. The phone drops the object from the verb. |
| E2.04 · `RvmCb` | Library · Nested editor | Compare a child action, persistence and cancellation with the parent footer. |
| E2.05 · `X9lmT` | Hikes · Gallery and photo | A saved child can coexist with an unsaved parent. Set as cover changes the gallery, independently of photo text. |
| E2.06 · `XpiXo` | Location · Logo | Unsaved appears on the section, the panel and its footer. Cancel sits next to the file, away from Save. |
| E2.07 · `t0nko` | Photo operations · Pending | A staged cover is distinct from a saved one. Cancellation can wrap independently of the action. Direct state examples. |
| E2.08 · `Wj8pF` | Editing conflicts · Two resolutions | A duplicate name blocks creation. A concurrent change offers a value choice. The second sample is a direct component state. |
| E2.09 · `xSAls` | Pages · Published identity | Publication changes persistence. Compare the section footer with draft autosave, queue advancement in D4 and ordered saves in A6. |
| E2.10 · `VIoHL` | Configuration · Shared draft | Save configuration follows the last line of instructions. Saved remains beside it. The phone label shortens to Save. |
| E2.11 · `EF3i3` | Assignments · All field groups | Save changes follows the last group, even when it is closed. The phone shows the same Save label as the configuration editor. |
| E2.12 · `crPBF` | Template · Section save | The section keeps its own persistence information. Compare what identifies the scope after the label shortens. |

Creation, draft autosave, explicit publication-safe saves, batches and review-and-advance have different commitments. A save error may surface in a separate alert, a status line or a recovery choice. A spinner, a disabled button and an unsaved badge are not interchangeable. Configuration settings and all field assignments each have a separate manual save. Collapsing an assignment group does not narrow that save to the visible rows. Compare the scope conveyed by the surrounding content when mobile labels match.

**Design basis** · Persistence variants, operation progress and nested editor footer. Library nodes by column · E2.01 `nm471`, `QJ4Wk`, `gAJ2O`, `Z4tInw`, `cKKfR`, `v87BFz` · E2.04 `kv49NestedEditorFooter`.

**Implementation** · [PersistenceControls][src-persistencecontrols] · [SectionSave][src-sectionsave] · [EditorActions][src-editoractions] · [FieldConflicts][src-fieldconflicts] · [PendingImageOperation][src-pendingimageoperation] · [GalleryCover][src-gallerycover] · [GalleryEditor][src-galleryeditor] · [Locations][src-locations] · [Tags][src-tags] · [TrackCollections][src-trackcollections] · [ResourceEditor][src-resourceeditor] · [useEditableRecord][src-useeditablerecord] · [TranslationConfigurations][src-translationconfigurations]

#### E3 · Required, focused, disabled and invalid

**Pending owner decision** · Pencil board `nb6Zd`

Explain what can be edited and why the requested command may be unavailable.

Follow a field from idle through pointer hover and focus to validation. Compare the treatment of locked dependencies and blocked submission.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| E3.01 · `D2AQQ` | Library · Input sequence | Default, required hover, focus, error, focused error and disabled. |
| E3.02 · `t8SwOY` | Tag group · Same required field | Rest, hover and keyboard-style focus on Name. Disabled checkboxes below depend on a scope selection. |
| E3.03 · `hiA5G` | Tag creation · Failed submit | Field text and the icon chooser have separate inline instructions. The footer adds a general status. |
| E3.04 · `IBBD0` | Credentials · Required by the action | Name must have a value for Create. It lacks the required styling. Granting write locks the Read prerequisite. |
| E3.05 · `z79jv5` | Page identity · Restricted | The content section stays unavailable until a page is chosen. Required-for-publication hints appear before submission. |
| E3.06 · `ID4rw` | Log filters · Range validation | The dialog keeps the date values visible while the inline range error blocks application. |

A dependency lock, server-owned value, unmet prerequisite and invalid entry have different remedies. Disabled styling alone does not explain the distinction. The theme hides the literal required asterisk. Compare the required label and 2 px leading treatment in C1 with the credential form.

**Design basis** · Required hover, focus, inline validation and disabled fields. Library nodes by column · E3.01 `ZoNXO`, `M8oYD`, `N6fVg`, `m34LEn`, `wHUH8`, `VU5Iu`.

**Implementation** · [AdminTheme][src-admintheme] · [EditorFieldRow][src-editorfieldrow] · [Tags][src-tags] · [ApiAccess][src-apiaccess] · [PageLocaleIdentity][src-pagelocaleidentity] · [EditorSection][src-editorsection] · [EditorCheckbox][src-editorcheckbox]

#### E4 · Waiting, recovering and starting over

**Pending owner decision** · Pencil board `t5Pbbh`

Distinguish first load, no data, no matches, failed reads, expired sessions and action feedback.

Where does an error replace content? Compare recovery at the page, active tab, query, record and session boundaries.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| E4.01 · `AZnUZ` | Library · Page boundary | The 112 px ring also represents the shared application loader at rest. The shell remains mounted until initial reads resolve or fail. |
| E4.02 · `aBAcy` | Initial read and session loss | An initial failure replaces the page. A session notice can sit above the current workspace and offer Sign in. |
| E4.03 · `q2O0FS` | Access log · Tab and retry | The tab, time zone and retention text survive a failed reload. A genuinely empty history has no retry action. |
| E4.04 · `MfXfL` | Search · Failure and no match | Plain query feedback with a separate retry action. Compare the same input without matches. |
| E4.05 · `ZqGQA` | Directory and queue · Nothing to show | Filters offer Reset list. A completed queue explains that there is no work in this category. |
| E4.06 · `SFIht` | Library · Severity sequence | Info, success, warning and error. The same role may contain an action or extra explanation. |
| E4.07 · `JnZk2` | Shared messages · Same four roles | Direct component states with short fixture text. Compare inline query errors, E2 save failures and E3 validation. |

The recovery scope should match the failed operation. Search and an initial page read can legitimately retain different amounts of context. Retry position, message surface and severity are separate decisions. The shared loader has a delayed reveal and a reduced-motion mode.

**Design basis** · Page loader, retry, unavailable panel and four alert severities. Library nodes by column · E4.01 `kv49PageLoader`, `kv49PageRetry`, `kv49Unavailable` · E4.06 `IEA7Q`, `rw7fk`, `C7xtv`, `sUyHg`.

**Implementation** · [AdminPage][src-adminpage] · [ReadError][src-readerror] · [AdminMessage][src-adminmessage] · [AdminShell][src-adminshell] · [SearchWorkspace][src-searchworkspace] · [ApiAccess/AccessLog][src-apiaccess-accesslog] · [EntityList][src-entitylist] · [Translations][src-translations] · [useEditorRead][src-useeditorread]

#### E5 · Entity icons, permissions and sources

**Pending owner decision** · Pencil board `N5dVA`

Identify the object, origin or command, even when colour alone cannot do so.

Compare identity, operational meaning and provenance. The same symbol or colour can carry different information depending on its neighbours.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| E5.01 · `piAgO` | Library · Places and routes | Hike, trail, hiking area, region and route template. Region is present in the library but lacks its own destination. |
| E5.02 · `O8TE0u` | Library · Content and system | Page, Garmin, photo, achievement and tag. Compare title icons and command icons separately. |
| E5.03 · `I4TX9y` | Library · Geometry source | Planned, recorded and MapShare sources. Colour and icon together distinguish source from entity. |
| E5.04 · `fo4lc` | Directory and record · Entity accent | Location combines two icons. A single hike, page and tag use one. The record title stays in primary text. |
| E5.05 · `j0Mbi` | Credentials · Permission actions | Read has an eye. Draft and published write share the blue pencil. The scope key adds lock and shield meanings. |
| E5.06 · `J2ZMin` | Geometry and automation · Origin | The source selector, wand state, priority popover and satellite heading distinguish manual control from an entity link. |
| E5.07 · `M58m6E` | Children · Identity or chosen glyph | A camera or award identifies the section. Tags and achievements also have an editable icon that describes one record. |

Identity uses a shared set of Tabler symbols. The admin stylesheet scales SVGs by 1.08. The same route, satellite and editing motifs also signal source, feature and permission. A user-selected glyph has a different purpose. Check the symbol, optical size, adjacent text and hit target independently.

**Design basis** · Entity and source symbols and [permission study](admin/features/kv-66.pen). Library nodes by column · E5.01 `KdxUl`, `ML2Pf`, `SRdA2`, `uM0LI`, `FWFz6` · E5.02 `Fp4PM`, `zNmLS`, `W0G1f`, `q25Iqw`, `mPCbF` · E5.03 `QIANl`, `l2AKSD`, `bSb4Z`.

**Implementation** · [admin/entities][src-admin-entities] · [admin.css][src-admin-css] · [EntityHeader][src-entityheader] · [ResourceListHeader][src-resourcelistheader] · [WandSourcePopover][src-wandsourcepopover] · [HikeAutomationIndicator][src-hikeautomationindicator] · [ApiAccess/PermissionReference][src-apiaccess-permissionreference] · [IconPicker][src-iconpicker] · [GalleryEditor][src-galleryeditor] · [AchievementsEditor][src-achievementseditor]

#### E6 · Hierarchy, spacing and information density

**Pending owner decision** · Pencil board `s0RK6`

Align type and spacing decisions across workspaces. Numbers give CSS pixels and font weight at default zoom.

Compare equivalent type roles at the same scale. The table header, panel title, relationship caption and supporting metadata do not follow a single density rule.

| Column and node | Application location or reference | Difference visible in Pencil |
| --- | --- | --- |
| E6.01 · `odqYQ` | Library · Section and field group | The type guide distinguishes 20 px sections, 18 px panel headings, 16 px values and 14 px supporting text. |
| E6.02 · `EISi2` | Hike and Garmin · Section to panel | 24/500 title, 20/500 section, 18/500 panel in these examples. The library guide also names 600 for semantic headings. |
| E6.03 · `tvbfD` | Field · Compact hierarchy | 18/500 section and night titles. Tracking values use 16/600 against smaller labels. The workspace caps its own width. |
| E6.04 · `JqHeV` | Ordered values and tag records | 14/400 header, 18/500 name and 14/400 supporting values. Stages use 4 px gaps. The tag registry has more breathing room. |
| E6.05 · `efWh3` | Events and editable terms | Events use 16/500 headers and 16/400 values. Glossary headers are 14/500 over 16 px controls with a shaded band. |
| E6.06 · `tb9Bq` | Directory and configuration list | Directory groups use 20 px headings and neutral 18 px names. The configuration link uses a blue 18 px name over a 14 px count in a bordered list. |

Prominence helps when a record has one identifying value. It is less obvious in an event with several equally important values. Tighter spacing can support scanning, while touch targets and text wrapping constrain data density. The theme’s generic table styles do not govern these custom grids.

**Design basis** · Type scale, action geometry, section and semantic panel examples. Library nodes by column · E6.01 `OHNjF`, `ftVbX`.

**Implementation** · [AdminTheme][src-admintheme] · [admin.css][src-admin-css] · [_listing][src--listing] · [EditorPanels][src-editorpanels] · [EditorSection][src-editorsection] · [OrderedTable][src-orderedtable] · [StageManagement][src-stagemanagement] · [Tags/TagRegistry][src-tags-tagregistry] · [ApiAccess][src-apiaccess] · [TranslationConfigurations][src-translationconfigurations] · [field/FieldReadings][src-field-fieldreadings]

## Verification and limits

- Reconciled the destinations with the route switch and nested editor definitions. Reviewed repeated implementations together, including CSS grids that function as tables. The local-only replay tool and the separate Field workspace are included. Public pages, public gallery, mail and deployment tooling are outside Administration.
- Reopened the saved project file in the embedded Pencil editor. Checked the index and all 36 boards in Layers and inspected every board overview plus selected details at reading scale. This includes A7–A8, B6, C1–C8, D1–D8 and E1–E6, which were missing from an earlier view. Matched the register to native board and column names, IDs and sample counts. Checked for overlapping boards, empty sample frames, clipped text at sample boundaries, unresolved local image paths and remaining work placeholders. Both referenced assets are tracked in this repository. The copy of the library fingerprint uses the available Lucide fingerprint glyph. The source documents were left intact.
- This is a visual and source review. The owner supplied four production screenshots. No live production access, authenticated preview, external API, credential operations, paid requests, server uploads, GPS device or simultaneous writers were used. Fixture-driven success, conflict, retention, permission and recovery states show presentation only. They do not verify server behavior, data integrity, real latency, or state after a reload.
- The sample set covers the distinct structures identified, with representative states. It does not enumerate every possible combination of data length, locale, page template, permission subset, expired credential, job outcome, automation source, file format or failure message. Shared renders are mapped to their callers. Conditional copy and availability outside the examples were checked in source where possible.
- Static Pencil crops approximate browser font metrics, SVG strokes, shadows, pseudo-elements, native dates, overflow masks and portal placement. The page loader uses the matching library still. Timed transitions, focus restoration, animation, live polling, drag gestures, browser file and date pickers, actual soft keyboards, screen readers, forced colours and behavior on physical touch devices or other browser engines remain unverified. Review these in the application when evaluating a selected pattern.

All decisions remain with the owner. This review changes no implementation, canonical component or previously accepted design.

[src--listing]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/_listing.scss
[src-accommodationcontrol]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AccommodationControl
[src-achievementseditor]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AchievementsEditor
[src-admin-confirm]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/admin/confirm.ts
[src-admin-css]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/admin.css
[src-admin-entities]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/admin/entities.ts
[src-admin-savefields]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/admin/saveFields.ts
[src-adminapp]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminApp.tsx
[src-adminbranding]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminBranding
[src-adminbreadcrumbs]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminBreadcrumbs
[src-adminconfirmation]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminConfirmation
[src-admindialog]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminDialog
[src-adminformlayout]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/adminFormLayout.ts
[src-adminmarkdownpreview]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminMarkdownPreview
[src-adminmessage]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminMessage
[src-adminnavigation]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminNavigation
[src-adminpage]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminPage
[src-adminshell]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminShell
[src-adminshortcuts]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminShortcuts.tsx
[src-admintheme]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/AdminTheme
[src-apiaccess]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ApiAccess
[src-apiaccess-accesslog]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ApiAccess/AccessLog.tsx
[src-apiaccess-accesslogoptions]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ApiAccess/AccessLogOptions.tsx
[src-apiaccess-apiaccess]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ApiAccess/ApiAccess.tsx
[src-apiaccess-credentialform]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ApiAccess/CredentialForm.tsx
[src-apiaccess-permissionreference]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ApiAccess/PermissionReference.tsx
[src-bulkwandactions]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/BulkWandActions
[src-connectiontestpanel]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ConnectionTestPanel
[src-datetimefield]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/DateTimeField.tsx
[src-developmenttools-developmenttools]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/developmentTools/DevelopmentTools
[src-draftbadge]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/DraftBadge
[src-editingtextfield]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditingTextField
[src-editoractions]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorActions
[src-editorcheckbox]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorCheckbox
[src-editorcollection]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorCollection
[src-editorcomparison]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorComparison
[src-editorcreation]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorCreation
[src-editorfieldrow]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorFieldRow
[src-editorfieldset]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorFieldset
[src-editorpanels]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorPanels
[src-editorrecord]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorRecord
[src-editorrelationships]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorRelationships
[src-editorsection]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorSection
[src-editorsections]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorSections
[src-editortablepagination]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EditorTablePagination
[src-entityeditorpanels]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityEditorPanels.tsx
[src-entityheader]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityHeader
[src-entitylist]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList
[src-entitylist-collectiondirectory]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList/CollectionDirectory
[src-entitylist-directoryparts]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList/DirectoryParts
[src-entitylist-directoryread]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList/DirectoryRead.tsx
[src-entitylist-hikes]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList/Hikes
[src-entitylist-listoptions]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList/ListOptions
[src-entitylist-pages]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList/Pages
[src-entitylist-relations]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList/Relations
[src-entitylist-relationshipcollection]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EntityList/RelationshipCollection
[src-environmentindicator]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/EnvironmentIndicator
[src-field-fieldreadings]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/field/FieldReadings
[src-field-fieldreplaycontrols]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/field/FieldReplayControls
[src-field-fieldshell]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/field/FieldShell
[src-field-fieldstart]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/field/FieldStart
[src-field-fieldworkspace]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/field/FieldWorkspace
[src-field-overnightoverview]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/field/OvernightOverview
[src-field-overnightreview]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/field/OvernightReview
[src-fieldconflicts]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/FieldConflicts.tsx
[src-fields]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Fields
[src-gallerycover]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/GalleryCover
[src-galleryeditor]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/GalleryEditor
[src-garminworkspace]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/GarminWorkspace
[src-hikeautomationindicator]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/HikeAutomationIndicator
[src-hikedatasets]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/HikeDatasets.tsx
[src-hikedates]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/HikeDates
[src-hikeimport]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/HikeImport.tsx
[src-hikeworkspace]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/HikeWorkspace
[src-hikeworkspace-hikecards]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/HikeWorkspace/HikeCards
[src-hikeworkspace-hikefields]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/HikeWorkspace/HikeFields
[src-iconpicker]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/IconPicker
[src-iconpickerdialog]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/IconPickerDialog
[src-lifecyclestatus]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/LifecycleStatus
[src-locations]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Locations
[src-locations-locationrow]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Locations/LocationRow
[src-login]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Login
[src-managedtranslationfield]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ManagedTranslationField
[src-mapsharesettings]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/MapShareSettings
[src-monthfield]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/MonthField
[src-orderedrows]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/OrderedRows
[src-orderedtable]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/OrderedTable
[src-overnightstayseditor]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/OvernightStaysEditor
[src-pagelocaleidentity]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/PageLocaleIdentity
[src-pendingimageoperation]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/PendingImageOperation
[src-pendinguploadrow]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/PendingUploadRow
[src-persistencecontrols]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/PersistenceControls
[src-ratingfield]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/RatingField
[src-readerror]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ReadError.tsx
[src-referencefield]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ReferenceField
[src-resourceeditor]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ResourceEditor
[src-resourcelistheader]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ResourceListHeader
[src-routefileupload]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/RouteFileUpload
[src-searchinput]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/SearchInput.tsx
[src-searchworkspace]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/SearchWorkspace
[src-sectionindex]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/SectionIndex
[src-sectionsave]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/SectionSave.tsx
[src-shortcutbutton]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/ShortcutButton
[src-stagecompletionseditor]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/StageCompletionsEditor
[src-stagemanagement]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/StageManagement
[src-tags]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Tags
[src-tags-applicability]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Tags/Applicability
[src-tags-tagdeletion]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Tags/TagDeletion
[src-tags-tageditor]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Tags/TagEditor
[src-tags-taggroupeditor]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Tags/TagGroupEditor
[src-tags-tagregistry]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Tags/TagRegistry
[src-tags-tagselector]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Tags/TagSelector
[src-tags-tagusage]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Tags/TagUsage
[src-templatepreparation]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TemplatePreparation
[src-trackcollections]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TrackCollections
[src-translationconfigurations]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TranslationConfigurations
[src-translationpopover]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TranslationPopover
[src-translationprocessing]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TranslationProcessing
[src-translations]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/Translations
[src-translationstatustransition]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TranslationStatusTransition
[src-translationworkspaceparts]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/TranslationWorkspaceParts
[src-unsavedbadge]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/UnsavedBadge
[src-uploadbutton]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/UploadButton
[src-useeditablerecord]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/useEditableRecord.ts
[src-useeditorread]: https://github.com/knuhol/knut-vandrar/blob/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/useEditorRead.ts
[src-wandsourcepopover]: https://github.com/knuhol/knut-vandrar/tree/de538c14414b1eb0304f0bb009ac345c7c1249bd/frontend/src/app/admin/ui/WandSourcePopover
