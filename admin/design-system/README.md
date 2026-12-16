# Knut vandrar admin design library

The synchronization baseline is application revision `ec99a2d6eca14db69c29eb0fbe142f6459a63884` from `knut/kv-48-translation-management-audit-and-workflow`. The owner-approved Locations directory remains the reference for listing density and relationship interactions. [Admin UI guidelines](https://github.com/knuhol/knut-vandrar/blob/ec99a2d6eca14db69c29eb0fbe142f6459a63884/docs/admin-ui.md)

- [Admin library](admin.lib.pen) holds the editable foundations, form controls, shell, directory rows, editor sections, persistence, Field and translation workflow controls.
- [Reference screens](reference.pen) holds desktop and mobile examples for standard admin and Field. Its component source and variable snapshots travel with the document. The original KV-37 browser captures are kept in a separate page and use relative paths into [captures](captures).
- [KV-48](../features/kv-48.pen) holds translation queues, configuration and assignment workflows, processing, permissions and contextual editors on a single canvas. The feature keeps editable local component sources so its instances resolve independently.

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

Required fields use medium primary labels and the containing panel’s semantic border colour. Outside a semantic panel, use the neutral accent. Optional fields use the standard outline and regular secondary labels at the same size. Omit asterisks. Use sentence case, preserve proper nouns and abbreviations, and derive required status from the implementation, including the translation policy. The Field accommodation control has an optional name label and a required type selector. Its integrated outline carries the hike accent, and its 56 px combined control keeps the icon and text aligned.

Use a rounded 2 px leading border for required controls and measure padding from its inner edge. Hover highlights the full contour and restores the semantic edge when the pointer leaves. Keyboard focus thickens the enclosing outline to 2 px and uses the admin focus colour. The required leading edge retains its semantic colour in the verified focus example. Error uses the validation colour and a visible message. The Field validation example retains the semantic leading edge. Keep the disabled palette and the original control dimensions. Read-only form values use the same value size at the adjacent label and control tracks.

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
