# Standard Admin Foundations

The owner accepted the complete Foundations and visual showcase for KV-74. Apply this edition to subsequent dashboard design. Reopening a foundational decision requires a concrete reason and explicit owner approval. The showcase demonstrates the visual language. Individual component and page arrangements have their own acceptance gates. Phase A contains individual readiness badges. The standalone badge principle below governs subsequent Phase B work. [Owner acceptance in Linear](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system#comment-c1d9b59f-ae33-4454-b49b-cf1836326951)

The owner extended the baseline on 17 December 2026 with selection, hover, control sizing and progress decisions. The canonical reference is the Foundations page in the [Pencil library](admin-components.lib.pen). Its **Selection, hover and progress** frame compares the same interactions across four contexts. The [24-page PDF](kv-74-foundations.pdf) records that edition.

| Archived owner-approved edition | SHA-256 |
| --- | --- |
| [Approved Pencil snapshot](kv-74-foundations-approved.pen) | `46985a5645b7e1d7a1c54c934951a230b66c9a18d7a110d78448fdc3df2782a7` |
| [Complete 23-page review PDF](kv-74-foundations-approved.pdf) | `2a344706ca23197cdfac3096c4b1bb79c4a76c107f9ce06734a206ec07ba72e2` |

Preserve the two archived files as the record of the original acceptance. The standard dashboard is English, with multilingual editorial content. Existing conditions, transitions, permissions, validation, persistence and available actions determine what the UI can say or do.

## Reading and orientation

Design for one editor who benefits from large type, distinct functional areas and predictable cues. Keep labels short, use sentence case, retain prerequisites and recovery instructions, and show important information where it applies. Pair colour with a recognisable icon, word or shape. Preserve relevant unavailable actions and sections. Explain a non-obvious restriction beside the affected item. Use consistent reading order as layouts stack. Use middle dots only between visible items on the same rendered line. Omit the separator at a line break and at either end of a line, including when adjacent items are absent.

| Role | Family | Size / line height |
| --- | --- | --- |
| Workspace title | Atkinson Hyperlegible Next | 32 / 40 px |
| Section | Atkinson Hyperlegible Next | 26 / 34 px |
| Panel | Atkinson Hyperlegible Next | 22 / 30 px |
| Body, control values and labels | Atkinson Hyperlegible Next | 20 / 28 px |
| Supporting text and metadata | Atkinson Hyperlegible Next | 18 / 26 px |
| Technical values, identifiers and timestamps | IBM Plex Mono | Use the applicable reading role |

Use regular 400 and medium 500. Primary foreground is `#F1F4F4`, supporting foreground `#CEDADB`. Leave room for Czech and Swedish diacritics, long values and wrapping. Use 4 and 8 px between related cues, 12 and 16 px within groups, and 24 and 32 px between groups. Controls, standalone actions and tabs are 48 px high. Compact inline actions are 40 px with a 44 px hit target. Standard corners are 4 px.

Use the documented Tabler vocabulary. Detail icons are 20 px with 1.8 px strokes. Standard icons are 24 px with 2 px strokes. Centre the viewBox without a global scale multiplier. Align a multiline label’s icon to its first line. Preserve the eye, pencil, lock and shield distinctions, and the blue pencil for both write grants. Distinguish planned geometry, recorded files, live telemetry, imported files and automation sources. A user-selected tag or achievement glyph identifies the record. Region remains outside the canonical Standard Admin vocabulary. See PDF pages 21–22 for the symbol mappings.

## Responsive layout

The minimum supported Standard Admin viewport width is **375 CSS px**. Verify responsive compositions at that viewport inside their real page hierarchy. Use the width remaining after shell, section and panel insets to decide how each component reflows. Preserve the established control sizes, touch targets and keyboard focus clearance.

Align Button faces and Select contours to their layout tracks. The 3 px keyboard focus ring and 2 px clearance paint outside the control without adding layout padding. Keep room for the ring around the control. Compact buttons retain their 44 px hit target around the 40 px face.

## Surfaces, identity and fields

| Surface | Colour | Usage |
| --- | --- | --- |
| Workspace | `#0D0D0D` | Canvas |
| Content | `#121212` | Main content plane |
| Panel | `#15191B` | Group related content |
| Raised | `#191919` | Local raised content |
| Overlay | `#181E20` | Dialogs and overlays |
| Inset | `#0B1013` | Fields and alerts |

Entity panels use a 5% accent tint over their immediate parent. Blend approximately 8% of the visible accent into the resolved panel fill for the 1 px outline. Give the panel a 4 px leading edge in its entity accent. Use that accent on the entity icon and panel heading. Keep semantic panels as siblings, side by side or stacked. Preserve their relationship through headings, proximity and reading order.

| Entity | Accent | Resting required-field edge |
| --- | --- | --- |
| Hike, Photo, Achievement | `#4C72BA` | `#2E4359` |
| Trail | `#0B8277` | `#1D4545` |
| Hiking area | `#64873D` | `#374733` |
| Route template | `#AD9658` | `#4D4B3B` |
| Page | `#B9478E` | `#51334C` |
| Garmin inReach | `#BB633D` | `#513C33` |
| Tag | `#7D5EC5` | `#3F3A5C` |
| Generic | `#97A9B2` | `#708090` |

Input atoms grow to fill the track supplied by their parent. Field widths and labelled-field layouts belong to Phase B. Fields have a 1 px `#242B2F` outline. Required fields add a 2 px subdued leading edge and a medium primary label. Optional labels use regular secondary text. Omit asterisks. Hover strengthens the full contour. An actual validation error takes the full contour and suppresses the resting entity edge. Keep its reason adjacent. Keyboard focus adds an independent 3 px `#CDE3E4` ring with 2 px dark clearance. Preserve control dimensions. Selection persists with a check and neutral content text. Read-only and protected values retain legibility and their existing accessibility and interaction behaviour.

The standard single-line TextField accepts an optional 48 × 48 px square prefix. Centre its content on both axes and leave 8 px from the divider’s trailing edge to the value. The prefix shares the outer contour and corners. Match the divider colour and thickness to the current input contour. A passive prefix uses the standard input border colour token `$field-outline` at full opacity. An interactive prefix uses the primary action colour at 80% opacity over the input at rest and the full primary hover colour on hover. Use the established pressed and disabled treatments. Prefix keyboard focus is local to the square. Value focus uses the input’s outer ring.

Start disabled treatments at approximately 60%. Retain the entity or semantic hue, keep values readable and let the whole region recede. Use the resolved disabled tokens to avoid applying opacity twice. All backgrounds stay dark. Colour inversion is prohibited.

## Selection, hover and language identity

Use the fixed selection fill `#1C3035` and indicator `#A7CFDB`. Keep the option or record text neutral and preserve its entity icon and status colours. Apply the same rule to selectable options, gallery items, directory rows and navigation. Pointer hover composites white at exactly 3% over the current surface. Hovering a selected item composites that same overlay over `#1C3035`. Keyboard focus remains an independent ring. Use the button-role colours below for command hover.

Attach an open dropdown directly to its field. The inset field and overlay menu fill their respective boundaries. Pad their content and use a check on the selected option. Use the same Switch atom for every setting, including Protected and Wand. Its borderless 46 × 26 px primary track and 20 px primary-foreground thumb keep the same dimensions across states. The on state uses both paints at full opacity and the off state at 60%. Centre the label and track vertically with an 8 px gap. The existing disabled opacity applies to the complete switch or checkbox. Use the canonical circular 24 × 24 px flag in every Standard Admin context. Centre it on both axes in passive and interactive square prefixes. In multiline fields, centre it on the first value line with 8 px before the value. Keep the existing spacing, alignment and control heights for inputs, tables, tabs and popovers.

## Commands

| Purpose | Rest | Hover | Disabled |
| --- | --- | --- | --- |
| Primary | `#176E80` | `#1B8196` | `#19515A` |
| Meaningful secondary, e.g. Set as cover | `#A17DAD` | `#B08DBB` | `#6A5775` |
| Ordinary secondary | `#97A2AB` | `#ADB7BF` | `#646D73` |
| Destructive | `#EA2E40` | `#EF4C5C` | `#962833` |

Fill the primary action, with `#F1F4F4` foreground and `#9A9EA0` disabled foreground. Primary press uses `#00596B`. Keep other commands transparent with matching text, icon and outline colours. A pressed outlined command shifts its content. Reserve mauve for meaningful secondary actions. Use alignment and spacing for button groups, including Save with Unsaved. The parent supplies the only surface. Keep safe initial focus and existing confirmation requirements. A shortcut belongs inside its action on keyboard devices. Standard desktop text buttons are 48 px high with a 128 px minimum width and intrinsic sizing above it. In narrow layouts, give buttons equal widths within each row. Wrap the group before a label would break or padding would shrink. A single button fills its row. Keep existing typography and horizontal padding. The responsive button specimens demonstrate these sizing and wrapping capabilities. Phase B owns group composition, spacing, alignment, hierarchy and destructive-action placement. A local command reserves the larger idle or pending footprint. Replace its label and icon inside that footprint and guard against duplicate activation.

## Status and feedback

| Role | Base and inline foreground | Badge ink | Alert title |
| --- | --- | --- | --- |
| Information | `#009BC2` | `#00A8D1` | `#9BCAD6` |
| Success | `#00AC48` | `#00BA4E` | `#99CEB0` |
| Attention or warning | `#E5A000` | `#EDA800` | `#E1CE9E` |
| Critical or error | `#DF2638` | `#EA2E40` | `#E1ABB0` |
| Neutral | `#89949D` | `#97A2AB` | — |

All badges are 24 px high with 14 px Atkinson Hyperlegible Next Regular (400) text and 14 × 14 px icons where present. Centre both content boxes vertically with 5 px above and below. Measure equal 6 px horizontal insets from the outer pill edge, including the 1 px inner outline. Leave 4 px between an icon and its label. Width follows the content, including for badges without icons. Keep the fully rounded pill and the approved outline icon artwork. Scale each glyph and its stroke by 14/24 from the original 24 px viewBox. The 2 px standard stroke renders at approximately 1.17 px and the 1.8 px detail stroke renders at 1.05 px. Badges are transparent by default. Where a badge sits over a photo, mix 15% of its semantic colour into the existing `$overlay` colour and apply that fill at 75% opacity. Use exactly the same semantic colour token at full opacity for the icon, text and outline. Readiness maps Ready to success, Incomplete / Missing / Missing translations to attention, Optional / Not assessed / Not yet available / Not applicable to neutral, and Action to information. Preserve all predicates and the target-gap override that can replace Ready or Optional. Preserve the heading and index’s distinct display rules. Keep eligibility, publication, lifecycle, persistence, credentials, operation outcomes and translation status independent.

Use the translation status atom’s Approved badge for a positive approval, with the success colour and checked circle. Use its Not approved badge for a negative approval, with the neutral colour and the existing dashed circle. In the translation approval popover, keep the language identity, badge, action and metadata aligned at the left. Leave 16 px from language identity to badge, from badge to the visible Revoke approval or Approve face, and from that face to the metadata. Freshness, queue and review workflow cues retain their own meanings.

Use one bare key–value layout for standalone informational pairs. Left-align the muted labels and stronger values in consistent tracks, with 8 px between columns and 4 px between rows. The pairs inherit their parent surface.

Inline feedback uses its full base colour on both icon and text. Unsaved remains inline warning feedback at the owning save action. The [selected-detail pattern](README.md#phase-b--level-1--batch-k--collection-with-selected-detail) uses standalone warning badges in the section and changed panel headings and lets warning surfaces and validation indicators coexist. A persistent status may coexist with a scoped operation failure. Every in-progress save needs a loading indicator. Show a manually initiated write within its control, with quiet inline feedback for autosave where there is no initiating control.

For measured work, place the operation at the left and the actual count at the right. Use a fully rounded, 6 px track with a continuous primary-teal `#176E80` completed portion. The unfinished track composites white at 6.5% over its actual parent. An initial page read uses a centred 24 px spinner with the same track treatment and a teal moving arc, with neutral supporting text beneath. Preserve the existing delayed reveal and smooth 2.4 s rotation. Reduced motion retains the static ring and label. Keep the shell visible during initial loading and existing content in place during refresh.

Alerts use the inset surface and an extremely subtle 1 px `#192024` neutral outline. Use the full base colour on the icon, the opaque softened colour on the title and supporting foreground on the description. Keep actual reasons and existing recovery actions within the scope of the operation. PDF pages 10–17 illustrate how these rules work together.

**Badges communicate standalone states or classifications.** The badge must be understandable on its own. Never attach explanatory text or build a badge-plus-text composition. Use an approved information or feedback pattern for an explanation, prerequisite, instruction or contextual detail. The consuming surface owns where that independent message appears. The approved badge atoms remain canonical. [Owner decision in Linear](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system#comment-a39f23ac-b7d8-4708-843c-b622227fd045)
