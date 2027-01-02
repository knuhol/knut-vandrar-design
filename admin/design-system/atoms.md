# Standard Admin atoms

[Design system](README.md) · [Foundations](foundations.md) · [Pencil library](admin-components.lib.pen)

The **Atoms** page (`siBxy`) holds the canonical definitions. Use its named variants with the geometry in [Foundations](foundations.md). The caller supplies accessible names, values, availability, actions and actual progress.

| Family | Master | Definition board |
| --- | --- | --- |
| Typography and icons | Typography `AazWk`, FormLabel `tvnoy`, LanguageIndicator `I2Hvz`, Tabler icon `Imx1x` | `bJ36k` |
| Form controls | TextField `JvpSE` | `gkqIQ` |
| Form controls | Select `CbgSU`, Autocomplete `yNBE6`, FieldHelp `bSEhk`, Checkbox `MEu9B`, Radio `jfhWX`, Switch `z9Qhw0` | `ufEt7` |
| Commands | Button `RSydl`, IconButton `v7KrAC`, UploadButton `xppxy` | `VXbwC` |
| Commands | TertiaryButton `qH2cT` | `v3N9lQ` |
| Status | DraftBadge `VksmB`, LifecycleStatus `nnJ0Q`, ReadinessBadge `f3uVm`, PersistenceStatus `gENdV`, CredentialStatus `jHbL8`, AccessOutcome `tgQsK`, TranslationStatus `Ismk4`, EnvironmentBadge `XGf0H`, Badge `IwUFp` | `n1YWS` |
| Feedback | AdminMessage `Wak9L`, InlineFeedback `W6F6kQ`, LinearProgress `J4IBY`, AdminPageLoader `a4SQXq` | `tgqtQ` |

## Typography and icons

Use Typography for the established title, section, panel, body and supporting roles, and the technical typeface for technical values. FormLabel supplies required, optional and disabled presentations. Validation applies the shared error ink to the applicable label and keeps its required or optional typography. Take the semantic icon roles from **Icon vocabulary** (`EH8XU`) and their geometry from [Foundations](foundations.md#reading-and-orientation). Align the icon with the first line when a label wraps.

Use LanguageIndicator for a 24 × 24 px circular flag everywhere. Keep its relationship to the text and the control’s existing height in forms, tables, tabs and popovers. The caller supplies its language and any interactive semantics.

## Form controls

TextField, Select and Autocomplete fill the width supplied by the parent. Use the standard 48 px height for single-line controls. Multiline input grows within its caller’s row bounds. Use the established required edge, hover contour, field help, invalid, disabled and protected treatments. Invalid paint replaces the resting required edge and keyboard focus paints independently. The caller supplies native input semantics, value, validation and events.

The optional square prefix for a single-line TextField occupies 48 × 48 px and shares the input’s contour and radius. Its divider follows the current input border. Centre the glyph and leave 8 px from the divider to the input value. The passive slot uses `$field-outline` at full opacity. The interactive slot uses 80% of the primary action colour over the input and the full primary hover colour on hover, with its own pressed, focus and disabled states. Value focus uses the field’s outer ring. Keep flags 24 × 24 px in both slots. A multiline flag prefix aligns with the first line and leaves 8 px to the value without changing the existing input padding. See **Field prefixes and language flags** (`XY9s5`) and **Field interaction states** (`D7iJud`).

Select and Autocomplete menus attach to the field, maintain independent hover and selection, and use neutral option text with the selection check. Preserve keyboard focus and the control’s visible footprint. FieldHelp presents the reason at the owning field, using full error colour for validation. See **Open dropdown and selection** (`SIBaj`).

Checkbox and Radio preserve their checked and disabled treatments and accessible names. Use one Switch for all binary settings, including Protected and Wand. Its borderless track is 46 × 26 px and thumb 20 px, with 8 px to the vertically centred label. On paints use full opacity and Off 60%. Disabled uses the shared disabled treatment. See **Choice control states** (`dAoJe`).

The date and choice examples preserve the existing time-zone validation and repeated-hour offset selection. Month controls distinguish unspecified, enabled with no months and a saved selection. Use 44 px controls with 4 px gaps. Seven fit in a 332 px track and six in 331 px. Ratings retain half steps, zero, N/A and unrated as distinct states. Keep parsing, availability and editorial decisions with the current callers.

## Commands

Button uses standard 48 px and small 40 px faces. Standard text buttons start at 128 px and grow to fit. Small controls retain the 44 px hit target. The painted border defines the layout edge and the focus ring paints outside it. Use [the role’s fill, outline and colours](foundations.md#commands), and preserve the optical press shift and internal padding. In-flight commands use the spinner and pending label within a reserved footprint. IconButton requires an accessible name. UploadButton provides the standard file trigger. Nested media commands use the small Button and the same underlying file input.

TertiaryButton supports icon-only and text use in resting, hover, pressed, keyboard focus and disabled states. Use a 48 px target. Centre 20 px Tabler artwork with the original 2-unit stroke in the square face. The text variant has intrinsic width and 16 px horizontal padding. The resting and disabled faces are transparent, hover adds 3% white and pressed uses `$surface-pressed`. Keyboard focus paints the 3 px ring with 2 px clearance. Position and overflow commands have the same appearance. See [EditorActionGroup](level-1.md#action-groups) for composition and reflow.

## Status and feedback

Keep independent status axes independent. Badge communicates a standalone state. It takes a semantic variant, a short label, optional artwork and the photo background where applicable. Use the 24 px capsule with Atkinson Hyperlegible Next 14 px regular, 14 px proportional-stroke artwork, 6 px insets, 4 px icon gap and identical full-opacity semantic ink on outline, icon and label. See **Standalone badges** (`QmwxS`) and **Badge backgrounds on photographs** (`WbZ2w`). Photo fill uses 15% semantic tint in `$overlay` at 75% opacity. Text contrast depends on the underlying crop.

ReadinessBadge provides the nine labels in [Foundations](foundations.md#status-and-feedback). The caller resolves the predicate and override. Missing target translations can override Ready or Optional. Missing source or required data retains Missing. The section heading can suppress its readiness badge when custom status or validation is present, and retains Missing with validation where applicable. The index reports its own readiness and dirty state. Unavailable, inapplicable, unsaved, validation and failed-operation states keep their own meaning.

Approved and Not approved use the success check and neutral dashed circle respectively. Retranslation requested uses the transparent warning badge and clock. Keep source review, processing, failure, freshness, protection and translation availability distinct. Borderless status and inline feedback keep their own established proportions.

AdminMessage uses the inset surface and subtle neutral outline. Use the base semantic ink on the icon, softened title ink and secondary description. Centre the 24 px icon in the first 30 px title line for every severity. A single-line title centres on the same axis. Wrapped lines extend below that axis. Preserve the existing padding and 12 px icon-to-title gap. InlineFeedback uses full semantic ink for both icon and text. LinearProgress takes a real completed count and total. AdminPageLoader is a centred 24 px spinner with an optional label, delayed initial reveal and reduced-motion treatment. Keep loaded content visible through refresh. See **Feedback across surfaces** (`NwS2M`) and **Operation feedback and loading** (`IOO6c`).
