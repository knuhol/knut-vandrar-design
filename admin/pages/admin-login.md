# Admin login

[Phase C stop 01](../design-system/kv-74-phase-c-plan.md#handover--01-admin-login) · [Pencil screen](admin-login.pen) · [Admin design system](../design-system/README.md)

## Screen checkpoint

- Branch `codex/kv-74-phase-c`, planning checkpoint `f0ec422`. The owner accepted the screen and shared AdminMessage correction. [Linear acceptance](https://linear.app/knutvandrar/issue/KV-74/reconcile-and-consolidate-the-pencil-design-system#comment-865ea7ce-02cf-4a65-a585-4dd06ce271b1)
- Pencil review revision `42f83bc8b281cac2fbe2042906c167f3f4540ba6`. The library resolves through `../design-system/admin-components.lib.pen`. Use the saved library revision `f34e069fac941f33123a2f9f8ab751c5302b9839`, which includes the shared AdminMessage alignment correction.
- Functional source `2fa3fedfb939666d9f66e5fccee79069f254b411` on application main. The live signed-out `/admin` and `/admin/field` both returned the single password form, PROD and the public exit. [Login source](https://github.com/knuhol/knut-vandrar/blob/2fa3fedfb939666d9f66e5fccee79069f254b411/frontend/src/app/admin/ui/Login/Login.tsx) · [Admin route](https://github.com/knuhol/knut-vandrar/blob/2fa3fedfb939666d9f66e5fccee79069f254b411/frontend/src/app/admin/%5B%5B...segments%5D%5D/page.tsx)

| Review coverage | Pencil frame |
| --- | --- |
| Desktop signed out, 1440 × 900 | `naOY0` |
| Mobile signed out, 375 × 812 | `Rf2cS` |
| Password revealed with input focus, DEV | `ambn9` |
| Empty submission with focused validation, LOCAL | `e8wUt` |
| Masked value while submitting | `yErgY` |
| Invalid password with retry available | `l6NL55` |
| Rate-limit title and recovery description | `C8FpkN` |
| Supporting check on either side of the 600 px inset transition | `WntQ1`, `lGcOi` |

## Composition

**C · Admin login** owns the existing signed-out panel, wordmark, explanatory copy and public link. The panel retains the 416 px maximum, 16 px viewport gutters, horizontal centring and the existing upper-third placement with a 24 px minimum top gutter. It scrolls naturally if the viewport is short. Use a 24 px form inset below 600 px and 32 px at and above 600 px to align with the approved spacing scale. The login panel owns a solid 32 px environment band spanning the full inside width at the top. Keep the 1 px panel border continuous and use 3 px internal top corners within the 4 px panel radius. Keep the lower corners square. Centre the uppercase black label. Preserve the existing environment colours, LOCAL `#66BB6A`, DEV `#FBC02D` and PROD `#EF5350`. The wordmark uses the application artwork and theme primary accent.

| Reuse | Canonical master and use |
| --- | --- |
| EditorFormGroup and EditorFieldRow | `em3wb`, `Acuqx`. One stacked Password field. Field help occupies its existing description slot only when applicable. |
| FormLabel, TextField, FieldHelp and Tabler icon | `tvnoy`, `JvpSE`, `bSEhk`, `Imx1x`. Required password, focus and focused-invalid variants. The concealed value uses the existing eye artwork. The revealed specimen supplies the detail Conceal glyph and a synthetic string. Invalid label and help use the existing error token. |
| Button | `RSydl`. Standard primary at full available width. The pending variant shows the spinner and “Logging in…” inside the same 48 px face. |
| AdminMessage and Typography | `Wak9L`, `AazWk`. All authentication failures use the standard error message between the password field and Log in. Use the same position for invalid passwords, rate limits and other failures. Place it after any inline field help. The Administration and private-area copy use the standard metadata role. |

## Interaction and verification

- Password starts masked and retains `current-password` autocomplete. The existing Show password and Hide password control changes visibility without changing the value. The Pencil focus specimen shows the field retaining focus when the visibility control is used with the pointer.
- Empty submission displays “Enter a value.” at the field, reveals it and returns focus to the input. Editing clears the field error. An authentication rejection remains a form message. It keeps the entered value and permits another submission. The rate-limit response uses “Too many login attempts” as its title and “Try again in 15 minutes.” as its description.
- The existing submit becomes unavailable during the request. Upon success the current URL reloads, preserving the requested Admin or Field destination. The public link points to `/`. Runtime keyboard, screen reader and authentication checks belong to application implementation.
- Saved viewport measurements are 416 / 350 px panel / control at 1440, 343 / 293 px at 375, 416 / 366 px at 599 and 416 / 350 px at 600. Controls are 48 px high. The 375 px idle and pending buttons share the same 293 × 48 px face at the same position. Measure the standard 16 px form gap from the painted password contour to the authentication alert, and from the alert to the submit face. Without an alert or inline help, the contour and submit face are 16 px apart. The field’s 3 px focus ring and 2 px clearance paint outside the layout. Inline validation retains its 4 px field gap. Both error specimens inherit canonical AdminMessage padding and first-line icon alignment. At 375 px the rate-limit title wraps to two lines. Its description stays on one line and the controls and public link remain reachable. The [inherited inline error contrast](../design-system/foundations.md#contrast-in-context) applies.
- The library resolves in a relocated copy when the relative sibling library is present. The themed masters and the synthetic reveal override survive reopening.
- Independent review passed for all nine saved specimens at the recorded Pencil revision.
