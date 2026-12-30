# KV-19 · Illustration colour brief

[Homepage](https://linear.app/knutvandrar/issue/KV-19) · [Pencil study](kv-19.pen) · [Implementation notes](kv-19.md#analytics) · Rounds A–W, for visual review

Round I replaces the waterfall in the wide homepage prototype. Rounds B–D document earlier studies.

Send the complete reference palette below with every illustration request, followed by that scene’s short list of permitted paints. The reference gives the generator context. The short list determines the actual SVG paints.

## Direction for every generator

- Use the fewest colours that describe the forms clearly. Reuse an existing paint across all scenes for the same object and lighting. Prefer the public brand colours and the original forest. Reserve orange for intentional accents such as Swedish trail blazes.
- Use changes in silhouette, negative space and overlapping shapes for detail. Avoid extra shades for individual branches, facets or highlights. Keep distant shapes simpler. Use solid fills for still motifs.
- If an essential distinction is impossible with existing colours, propose a mix of two existing colours. Give the two source names, the sRGB proportions, the resulting hex and the reason. Try that same mix across scenes before introducing another. Keep new mixes outside the artwork until reviewed.
- Keep the page background outside the artwork. Treat transparency in moving mist as a separate effect. Check all fills, strokes, gradient stops and opacities after generation, including nested groups. Compare actual paints with the scene list before review.

## Complete reference palette

The public site's `frontend/src/styles/tokens.css` at `eef96957` supplies 74 colour tokens. These resolve to 65 distinct sRGB paints. The [Pencil library](../design-system/public.lib.pen) and the original `frontend/public/brand/forest.svg` bring the reference to 75 distinct paints. Eight-digit codes use alpha last. When names differ, use the website value for new work. The original hero and the library remain unchanged.

```text
Public website
#a4a89e badge-draft-border
#414440 badge-draft-ink
#91948b badge-draft-inverse-border
#f8f6f1 badge-draft-inverse-ink
#5e615d badge-draft-inverse-surface
#e5e5e0 badge-draft-surface
#aa9576 badge-lifecycle-border
#59442d badge-lifecycle-ink
#b29a76 badge-lifecycle-inverse-border
#fff9ec badge-lifecycle-inverse-ink
#806447 badge-lifecycle-inverse-surface
#e8dbc4 badge-lifecycle-surface
#c2958b badge-live-border
#6b2e2a badge-live-ink
#b7796b badge-live-inverse-border
#ffb5a1 badge-live-inverse-dot
#fff5ed badge-live-inverse-ink
#8d4a3f badge-live-inverse-surface
#edd0cc badge-live-surface
#e8dec4 beige
#2939303d cover-shadow
#faf4e5 cream
#e1e4de divider
#c94f3d error, live-halo, live-position, status-error
#a84638 error-ink, status-error-ink
#36504a eucalyptus
#000000 feature-media-overlay
#2f4f3e forest
#293930 forest-dark
#b1beb3 forest-outline
#e3e9e0 forest-soft
#bcbca4 glass-control-border
#d7d1b8 glass-control-hover
#faf4e573 glass-control-surface
#fbf7ec hike-archive
#a6b69b hike-cluster-day
#1b211e hike-cluster-long-distance, ink
#36795b hike-cluster-multi-day
#515f52 hike-day-footer
#576357 hike-day-locator
#475448 hike-day-title
#344850 lake
#ffffff80 map-caption
#fefcf9f2 map-popup-surface
#0000002e media-hover-overlay
#6b6b6b muted, status-neutral, status-neutral-ink
#222222 neutral-base
#f39200 orange
#d97a00 orange-dark, warning
#f392004d orange-outline
#f392001a orange-soft
#fefcf9 paper
#e5e7e2 progress-track
#6b8f71 sage
#f7e7e2 status-error-surface
#2c6e8f status-info, status-info-ink
#e5ebec status-info-surface
#ecebe8 status-neutral-surface
#3d8054 status-success
#386d4a status-success-ink
#e7ede5 status-success-surface
#b58420 status-warning
#896721 status-warning-ink
#f5eedf status-warning-surface
#ffffff white

Additional Pencil values, including earlier renderer rounding
#fbf4e473 glass-control-surface
#f292004d orange-outline
#f593001a orange-soft
#2a3b2e3d cover-shadow
#f4ddd7 live-position-soft
#2222221a shadow-sm-color
#22222233 shadow-lg-color

Original hero forest, including shared colours
#fcefd9 #faf4e5 #1b211e #000000 #2f4f3e #6b8f71 #52655b #c4d2cc
```

## Round A · Active paints for the forest study

Use up to five opaque paints across the whole strip. Each tree needs only one or two. No new colours, opacity, gradients, embedded images or background rectangles.

| Paint | Existing source | Use |
| --- | --- | --- |
| `#1b211e` | ink | Deep silhouette |
| `#2f4f3e` | forest | Main foliage |
| `#6b8f71` | sage | Light foliage and rear trees |
| `#b1beb3` | forest-outline | Distant treeline |
| `#806447` | badge-lifecycle-inverse-surface | Exposed Scots pine bark |

Use the same 1200 × 360 transparent strip and baseline for every comparison. Show a mature spruce, a young spruce, a Scots pine, a small stand and a distant treeline in that order. Match the irregular outline and broken gaps of the original forest. Keep each motif separately editable. Compare at full size, at footer scale and at 4× magnification.

The orange marks on sheets 06A–06E identify the 13 selected silhouettes. Use A1 and A5, B1–B5, C1, C2, C4 and C5, D3 and E4.

## Round B · Waterfall study

The three alternatives on 07B explore a high plunge, hanging pools and a boulder cascade. The [layered cascade](images/kv-19/cascade.svg) on 07C is the candidate for review. Sheet 07D shows it at 57% opacity in a separate 3440 px example. Keep the approved homepage intact during this study.

- Use the full reference palette above. For the cascade, restrict paints to forest `#2f4f3e`, eucalyptus `#36504a`, lake `#344850`, sage `#6b8f71`, the hero's cliff and water tones `#52655b` and `#c4d2cc`, forest outline `#b1beb3`, forest soft `#e3e9e0` and white `#ffffff`.
- Anchor the left edge to the viewport. Keep the upper crowns and the pool clear of the main trail. At narrow desktop widths, trim the left edge first.
- Keep the terrain fixed. Only the SVG groups `current`, `whitecaps`, `mist` and `ripples` move in the prototype. The static illustration is the reduced-motion view.

## Round C · A waterfall that grows with the page

08A contains the reusable pieces. 08B joins eight drops between the same forest and pool used in the short 3440 px example on 08C. Pencil shows a still frame. The animated study uses the same nine paints as 07C.

The [source SVGs](images/kv-19/waterfall/) share a horizontal coordinate system ending at x = 560. Keep the right edge clear of the trail. Reveal more of the forest to the left as space increases. Scale the ridge, trees and lower cascade uniformly. The study caps the artwork width at 80.4% of its height.

| Piece | Placement in drawing units |
| --- | --- |
| [Crown](images/kv-19/waterfall/crown.svg) | Once at y = 0–350 |
| [A](images/kv-19/waterfall/fall0.svg), [B](images/kv-19/waterfall/fall1.svg), [C](images/kv-19/waterfall/fall2.svg) | Fill the remaining drop with the nearest whole number of 200-unit pieces. Cycle A, B, C, A, C, B, C. Only these pieces change height. |
| [Pool](images/kv-19/waterfall/base.svg) | Place its local y = 300 at the end of the drop. Keep all 800 units of height. |
| [Pine shelves](images/kv-19/waterfall/shelfA.svg) | Use A on wide or tall cliffs. Add B near the foot at seven drops and C near halfway at eleven. Keep trees out of the repeating pattern. |

Use the inner SVG groups on one canvas. Allow 1.5 units of vertical overlap at both ends of each drop. Keep the matching colour strips at the joins visible. The water edges meet at x = 186 and 302. Avoid separate clipped image boxes at those joins.

The [motion overlay](images/kv-19/waterfall/current.svg) isolates the ten streaks and the animation styles for a 510 × 2150 example. Each streak follows one path from the crest through the entire drop. Adjust its vertical segment to end at y = 350 plus the total drop. Move the dash offset by one full 432-unit cycle with independent timing. Keep the terrain still and let the mist, foam and pool ripples move gently. Honour reduced motion with the static view.

## Round D · Let the water widen

The current proposal replaces Round C’s horizontal crop rule. Keep the narrow cliff at the left and the boulders on the right at their natural scale. Open the water between them as the screen widens. Carry the extra flow through a second channel below the plunge pool. Keep the vertical drop independent of width and run the moving streaks continuously from the rim to the spray.

| Pencil study | Screen | SVG artwork | Drop width at mid-height, approximately |
| --- | ---: | --- | ---: |
| 09A · C9KM2e | 2560 | [421 × 1969](images/kv-19/broad-falls/2560.svg) | 94 px |
| 09B · XtQPx | 3440 | [802 × 1997](images/kv-19/broad-falls/3440.svg) | 339 px |
| 09C · U2ippk | 5120 | [864 × 1997](images/kv-19/broad-falls/5120.svg) | 400 px |

09D (xnved) shows the 3440 px example at 60% opacity on a separate homepage study. The waterfall and cranes each occupy 802 px at opposite edges, leaving 148 px more room per side than in the first study. The trail stays centred at its original size. The waterfall starts 29 px below the top of the 1932 px body and extends 94 px beyond it. Draw the footer hills and foreground trees in front of the pool so the last ripples disappear behind the ridge. For taller content, add middle sections and retain the same width and overlap.

09E (DNfYB) tests a 50% limit per side at 5120 px. The reference is the 1728 px central trail frame (axk04). At 3584 px, both the waterfall and the cranes reach 864 px. Keep them at the viewport edges and let the space between the scenery and the centred trail grow equally on both sides. At 5120 px each gap measures 832 px between frame edges. Retain the footer overlap and let longer pages extend only the vertical drop.

09F (W3Zwj) and 09G (QWs3u) test a 20% minimum per side against the same 1728 px trail. Round 345.6 px up to 346 px. With the current margins, hide both illustrations at 2385 px and below. At 2386 px, show the [waterfall](images/kv-19/broad-falls/2386.svg) and cranes together at 346 px each. The two illustrations use the outer 17 px of the trail frame’s empty padding on each side. The trail stays centred, and the foreground footer trees remain visible at both sizes.

The desktop Pencil examples are editable stills. The standalone SVGs include the animated water and reduced-motion state for each size. The nine paints remain unchanged. The owner accepted the 20% minimum and 50% maximum for the trail scenery.

## Round E · The long sweep

10A (cr1be), 10B (ntR62) and 10C (eqKcK) show the proposed wide hero at 2386, 3440 and 5120 CSS pixels. The study starts at the same width as the waterfall and cranes. Both the layout and the longer introduction await visual approval.

The photograph fills the hero under drifting mist. Move the portrait and greeting to the left, leaving a clear view across to the trail marker at about 80% of the viewport width. Bring the trail back between the two timely features to meet the existing path below. The pinned print grows to 417, 506 and 593 px wide in the three examples at 1440 px viewport height. Reduce it on shorter screens to keep the trail visible.

The [Pencil backdrops](images/kv-19/panorama/) are stills from the responsive study. The navigation, portrait, text, actions, features, compass and trail remain editable. Review the moving mist, photograph rotation and scroll transition in the browser prototype.

## Round F · Walking through the three scenes

The placeholders in d7FW5 (1440 px), h2P7NW (390 px) and axk04 (wide master) test how the trail passes through each scene before the artwork is redrawn. In the [desktop](images/kv-19/trail-desktop.svg) and [phone](images/kv-19/trail-phone.svg) SVGs, `walking-route` stores the continuous, unpainted path for the dot. The visible dashes use brand orange without a white backing. Keep the dot’s own contrast ring.

- **Rasbackstjärn** — Put the approach and the dot behind the pines. The dot emerges along the dirt path on the near shore and rounds the bend by the fire. Resume the dashes at the lower edge of the path.
- **Fjäll** — Let the approach and the dot disappear behind the skyline. Reveal only the dot below the green ridge. It skirts the left shore, passes the orange cairn and rejoins the dashes at the lower edge of the scene.
- **Bog** — Keep the existing route along the planks between the two banks. The dashes stop and resume at the ends of the boardwalk.

On stacked layouts through 1000 px, add 40 px at the 390 px design width between the hero and Rasbackstjärn. Scale this space with the artwork up to 53 px. Keep the hero hills and trail exit fixed. Lengthen the first curve for both the dashes and the moving dot. Move the shelter, caption and following sections together to preserve the gaps between them. The side-by-side desktop layout keeps its existing spacing.

Move each segment with its illustration when text reflows. Preserve the same layer order when scrolling back up. The scene picker, playback and position slider belong to the review prototype only.

## Round G · Lakeside camp

The footer illustration studies are separate from the approved shared layout. Review 11A (r1OhB, 1440 px), 11B (P6uts7, 390 px), 11C (qTHl9, 768 px), 11D (jTqXR, 1920 px) and 11E (JPDOZ, enlarged detail).

The [closed fly](images/kv-19/lakeside/camp.svg) in 11A–11E uses the offset peaks, long diagonal seam, zipper and end vent from Knut’s first two photos. The [open fly](images/kv-19/lakeside/camp-open.svg) in 11F (Er93E) follows photo 4, with the door rolled up along the diagonal, the pole beside the entrance and the orange sleeping bag visible inside. These frames show earlier artwork. Use the revised pair below for the campsite.

The [desktop hills](images/kv-19/lakeside/ridge.svg) and [small hills](images/kv-19/lakeside/mobile.svg) echo the hero forest. Draw each stand as a solid silhouette with broad branch tips, a lighter spruce behind it and no gaps inside the crowns. Keep the finer branches around the campsite. Scale the trees uniformly and anchor the two stands at opposite edges as the hills widen. Place the last trail dashes behind the hills.

The SVGs use ten existing paints. Animate the flames, sparks and reflected light gently. Keep the tent, trees and ground still. The static view applies with reduced motion.

## Round H · Two ways to pitch the X-Mid

Knut chose both the [open tent](images/kv-19/lakeside/x-mid-open.svg) and the [closed tent](images/kv-19/lakeside/x-mid-closed.svg). The revised pair shares the same trees drawn from the hero forest, shore, stars, fire and reflections. Both tents have short straps and stakes at the three visible corners.

On each fresh page load, choose one tent at random with equal probability. Allow consecutive repeats. Keep that choice through scrolling, resizing and motion preference changes. Leave the variation unexplained and omit any tent selector. Reduced motion keeps the same random choice and shows the still illustration.

## Round I · Cranes on both sides

The [left flock](images/kv-19/cranes-left.svg) has larger cranes near the top and a distant V in the middle. The [right flock](images/kv-19/cranes-right.svg) leads with a distant V and brings the nearest crane down beside the fjäll. Both fly from right to left. Small groups glide at different speeds and fade before the loop restarts. Reduced motion shows the still formations.

Keep the 20% minimum and 50% maximum per side, measured against the 1728 px trail frame. Hide both flocks through 2385 px. At 2386 px each occupies 346 px, rising to 802 px at 3440 px and 864 px at 3584 px. Above that width, keep the flocks at the viewport edges and let the gaps grow. Size the inline SVGs to the full trail height so the space between groups grows with the content and each crane keeps its proportions.

## Round J · Desktop scale and hero studies

The [production homepage](https://knut.vandrar.se/cs) supplies the responsive type rules. Measurements at 1440, 1920 and 3440 CSS px match the page heading, section heading, hero and button styles in the application at `55ed45a9`. The desktop equivalents below assume a 16 px root. Round K covers every width.

| Role | Size | Maximum | Line height |
| --- | --- | --- | --- |
| Page title | `clamp(2rem, 4.5vw, 4.4rem)` | 70.4 px | 1.12 |
| Section title | `clamp(1.8rem, 3vw, 2.5rem)` | 40 px | 1.22 |
| Field note title and featured items | `1.25rem` | 20 px | 1.22 |
| Hero introduction | `1.25rem` | 20 px | 1.55 |
| Body, quotation and buttons | `1.125rem` | 18 px | 1.55 |
| Uppercase labels | `0.75rem` | 12 px | 1.55 |

Use −0.035em tracking on headings and 0.16em on bold Barlow Condensed labels. Medium buttons measure 54 px high including the border. Keep the outline button transparent at rest.

In this study the central trail reaches its maximum size at 1440 px. Each illustration keeps its original proportions alongside a 514 px text column. The postcard caps at 242 px including the paper, giving the portrait about 220 px. The flocks retain the independent edge spacing and limits from Round I.

Compare both hero compositions from 1920 px up. **A · Panorama** places the film and next hike below the introduction. The trail sweeps across the photograph and passes between the two updates. **B · Across the ridge** stacks the updates to the right, with the trail descending through the open landscape between them and the introduction. Both use the same type and postcard scale.

Review at 100% browser zoom with **My screen** selected. Wider presets shrink to fit the preview window. The two compositions and artwork sizes are pending visual approval.

## Round K · Production typography at every width

Keep the existing public font sizes for delivery. Reuse the application’s `frontend/src/styles/tokens.css` and component styles. Where space is tight, let text wrap and move the artwork, trail or controls to clear it. Preserve browser zoom and reader font settings. Defer any changes to the type scale until after delivery.

| Homepage role | Existing public style | Result at a 16 px root |
| --- | --- | --- |
| Greeting | Heading page, `--text-4xl` | 32–70.4 px, following 4.5vw |
| Three trail section headings | Heading section, `--text-3xl` | 28.8–40 px, following 3vw |
| Hero intro | Hero page lead | 18 px through 640 px, 20 px from 641 px |
| Story, field note, location and featured item titles | Heading subsection, `--text-xl` | 20 px |
| Prose, quotation, main links, navigation and medium actions | Body and Button medium, `--text-lg` | 18 px |
| Compact hero actions | Button feature or small, `--text-base` | 16 px |
| Uppercase labels | Heading eyebrow, `--text-xs` | 12 px |
| Location details | LocationCard body | 14 px below 310 px of card width, otherwise 15 px |
| Language selector, tagline, social and resource links | LanguageSwitcher and Shell resources, `--text-sm` | 14 px |
| Copyright and warranty text | Shell credits, `--text-xs` | 12 px at every width |

The new footer navigation uses the primary navigation size. The place label uses the subsection size and the compact About me link uses the small action size. The handwritten notes and signatures remain part of the illustrations.

For comparison, a 390 px viewport gives a 32 px greeting and 28.8 px section headings. At 768 px these are 34.56 px and 28.8 px. At 1440 px they are 64.8 px and 40 px. Both wide hero studies reach the same 70.4 px and 40 px limits.

## Round L · Wide hero spacing study

Switch to the longer introduction with the wide hero at 1920 CSS px. Keep the short introduction through 1919 px. The side illustrations still appear independently at 2386 px.

From 1920 px, **B · Closer together** centres the postcard, introduction, trail and updates within 1536 CSS px. Keep the trailhead 346 px to the right of centre and let the path curve back to the body trail. At the vertical midpoint of the introduction the English example leaves about 130 px on each side of the path. Treat this distance as a visual reference when text wraps.

The photograph, mist and treeline still fill the viewport. Keep Round K typography and the existing composition below 1920 px. The previous spacing remains available for comparison in the prototype. This study awaits visual approval.

## Round M · Footer type study

The only proposed exception to Round K is in the redesigned footer. Move the tagline and social links from `--text-sm` to `--text-base` (14 to 16 px at the default root size). Keep the primary links at 18 px, resource links at 14 px and copyright and warranty text at 12 px. Use the same sizes across all widths. This change awaits visual approval.

The accompanying spacing study keeps the campsite and type sizes fixed. Below 640 px, leave 4 px between the wordmark and tagline, then 4 px before the first navigation row. Keep 44 px rows for navigation and social links. Leave 6 px above the divider and 4 px below it. Use 36 px rows for resource links and 16 px of bottom padding. Let the warranty wrap into balanced lines. At 390 px the English footer measures 437 px below the ridge, down from 486 px. Let content determine the footer height.

From 640 through 899 px, use 12 px above the divider and 6 px below it. From 900 through 1799 px, use 12 px below the divider and 18 px of bottom padding. Retain the existing layout from 1800 px.

## Round N · Blue hour

For the shelter and bog, use `#bed4d3` on the far ridge, `#a9c2c0` on the nearer ridge and `#92aa9c` on the distant treeline. Keep these fills specific to the horizon so the lake and foreground retain their colours.

The prototype reuses the [production homepage](https://knut.vandrar.se/cs) background across the full width of the trail, from the hero hills to the campsite ridge. Use a single continuous background behind all three scenes and the cranes. The artwork stays transparent around each scene. This study awaits visual approval.

Layer three radial gradients over a vertical gradient and a solid `#ecefe9` base. Fade each radial colour to transparent at its edge. The table lists them front to back.

| Colour | Centre (x, y) | Radii through 640 px | Radii from 641 px |
| --- | --- | --- | --- |
| `#c6d7cc` | 94%, 68% | 56%, 30.5% | 41%, 30.5% |
| `#c2cacc` | 98%, 3.5% | 67.5%, 29% | 45.5%, 29% |
| `#faf4e5` | 17%, 12% | 92.5%, 23% | 77.5%, 23% |

The vertical gradient runs from `#dcdddc` at the top through `#fcf8ee` at 31%, `#e6ece4` at 57% and `#faf4e5` at 78% to `#d5dccd` at the bottom.

## Round O · Motion along the trail

The review toolbar compares four timings. **Mixed** keeps the fire going while it is visible and wakes the mosquitoes and moose when the dot reaches their scenes. **With dot** ties all three to the walker. **Always** runs each detail while it is visible. **Still** shows the original poses. These controls belong to the prototype only. The timing choice awaits visual approval.

- **Shelter** — Let the three flame tips bend independently over a fixed base. Lift and fade the existing sparks. Keep the stones and logs still.
- **Fjäll** — Let each mosquito hover close to its original position with a different rhythm. Flutter the wings at their roots. Ease into the motion over 320 ms and back to rest over 420 ms.
- **Bog** — After a short pause, tilt the head and antlers together by 11 degrees. Keep the body and feet planted. Complete the 1.46 second nod even if the dot moves on. If the scene stays active, wait another 8–15 seconds before the next nod.

Use the same trail positions in both scroll directions. Return to the still artwork off screen and respect reduced motion in all modes.

## Round P · Handwritten arrows

Keep the dark green stroke continuous from the label to the arrowhead. Clip only the pale stroke underneath it to each scene’s ground contour. Use the clearing for the shelter, the open fell for the tent and the peatland for the bog. Follow the actual curve wherever a loop crosses the edge. Apply this to both layouts and all languages.

## Round Q · Homepage action hierarchy

This study gives the hero and each trail section one orange primary button. Use the public medium button with dark ink on orange, an 8 px radius and a 54 px minimum height. Keep the primary, secondary and tertiary action labels at 18 px semibold. This changes About me from the compact size in Round K. It awaits visual approval.

| Section | Primary action | Supporting actions |
| --- | --- | --- |
| Hero | Explore my hikes, shortened to My hikes on narrow screens | Plan a hike uses a transparent button with a cream outline. About me uses a plain text link with an arrow. |
| Walk with me | Explore all my hikes | Each story row links to one hike. |
| Learn along the way | Read the full story | Keep the signature beside the button where space allows. |
| Plan your own hike | Explore trails and hiking areas | Each card links to one destination. |

Keep the compact film and next hike links at 16 px. At 340 px and below, reduce the story button’s horizontal padding to 16 px. Let long labels wrap into balanced lines and grow the button vertically.

## Round R · Section or item emphasis

The three trail sections now use the public small button size from Knut’s reference. Use 16 px semibold labels, 8 px vertical padding, 16 px horizontal padding and a 16 px trailing arrow. A single line measures about 41 px high. The hero keeps its medium buttons.

- **A · Sections** gives each section one orange button. Keep the individual story and destination arrows plain. On the narrowest screens, tighten the planning button’s side padding and icon gap before wrapping its label.
- **B · Items** gives each individual story and destination an orange arrow. The whole row or card is the intended target. Keep the collection links as plain text with an arrow. This variation gives several items equal emphasis in the same section.

The field note already leads to one story, so both versions keep its small orange button beside the signature. The comparison switch belongs only to the review toolbar. The choice awaits visual approval.

## Round S · Section buttons and signature

Knut chose A. Keep one small orange button per trail section. Remove the arrow from all three buttons and retain the arrows on individual stories and destinations. Use the same 16 px horizontal padding at every width. Keep the hero unchanged.

Below the field note, align the left edge of Read the full story with the first letter of the excerpt. Keep the hanging quotation mark in the margin. Align the signature with the right edge of the text column. Centre both vertically in the row. The narrow layout turns the trail slightly lower to leave the moving dot room below the button.

## Round T · Hover and keyboard focus

Reuse the public interaction styles in `_public-interactions.scss`, `interactions.css` and the corresponding components. The [public button transitions](kv-19.md#button-hover-transitions) are approved site-wide. Other homepage interactions remain separate review items.

Use the production `--link-underline-offset` of 8 px for every text underline in the header, hero and footer, including keyboard focus. Draw the current page marker as a 3 px orange text underline at the same offset. Keep the browser’s automatic thickness for ordinary links.

| Target | Hover treatment |
| --- | --- |
| Header | Keep the current Home underline orange. Underline the other links in forest green with the public 8 px offset. Use the glass control hover surface on the language and menu buttons. Shift the wordmark to forest green. |
| Solid primary buttons | Use the same orange `#f39200` at rest and light orange `#f5b450` on hover and keyboard focus across the public website. Use the shared 150 ms background transition on pointer entry and exit. |
| Plan a hike | Keep the 2 px cream outline. On hover and keyboard focus, fill with cream and set the label in forest green. |
| Pinned portrait | Keep the pin, paper, signature and layered shadow fixed on entry and exit. Zoom only the photo to 1.025× inside its crop over 300 ms with ease. With reduced motion, use 1.04× brightness and no zoom. |
| About me | Underline the label on hover and keyboard focus. Keep both the label and arrow cream in every state. See Round U for the film and next hike. |
| Stories and destinations | Treat each whole row or card as a single link, including the arrow. Zoom the photo to 1.06× within its crop over 300 ms. Keep titles still and free of underlines. Use standard orange for the hovered arrow. On story rows, move it 3 px to the right over 150 ms. |
| Footer | Use cream underlines on navigation, social and resource links. Keep the social icons orange. Brighten the wordmark slightly. |

Use the standard `--color-orange` (`#f39200`) for hovered standalone action arrows except the hero’s About me arrow. An icon inside an outlined button inherits its label colour.

Use the public 2 px orange focus outline for keyboard navigation. Leave a 2 px gap, increasing to 6 px on the portrait. Give each destination one focus stop within its row or card. Only apply hover on hover-capable devices. With reduced motion, keep everything still, brighten the hovered photo and use the arrow colour change on both stories and destinations. The trail, annotations, illustrations and planning labels remain informational.

## Round U · Featured film and next hike

Use the same responsive photo size for the featured film, seasonal pick and latest hike, whichever slot they occupy. Use the film’s width at each breakpoint and a fixed height of 70 px through 1000 px, 72 px from 1001 to 1229 px and 86 px above that. Crop with `object-fit: cover` and prevent flex shrink. Align side-by-side photos at the top so extra headline lines extend downwards without resizing or shifting the photos. Keep route outlines and icons at their own sizes.

Give each block one continuous primary target. Include the image, metadata, title, action and spaces between them. On phones, end the target before the trail. On hover and keyboard focus, use standard orange (`--color-orange`, `#f39200`) for the action label. The arrow inherits the label colour throughout the transition. On hover, brighten the image and move the arrow 3 px right. Keep the title still and omit the underline. Skip movement with reduced motion. Show keyboard focus around the whole block.

- **Next hike** links directly to the featured hike plan.
- **Featured film** opens the existing `VideoModal` directly from the whole block, including Watch film. Preserve its playback, dismissal and focus return behaviour. Skip any intermediate choice or poster screen.
- **Trailer ↗** is a separate link to the configured YouTube URL for the active locale. Open it in a new tab. Keep the link outside the film button in the DOM, with its own hover and focus states and a 44 px touch target. Activating it must leave the player closed. Omit the link when a locale has no trailer.

Reuse the public `ExternalButtonLink` with `size="extraSmall"` and `variant="beigeOutline"`, matching the More about my hikes action on location pages. Keep the 30 px minimum height, 14 px semibold label, 1 px beige outline, 10 px side padding, 6 px gap and 18 px external arrow. On hover and keyboard focus the existing button fills beige and the label and arrow turn forest green. Apply [option B across the public website](kv-19.md#site-wide-outline-buttons).

The trailer button placement awaits visual review. Track opening the film player, following the trailer link and visiting the plan as separate actions, once per activation.

## Round V · What readers get

Place a short list of features directly below each section heading, before any introduction, story, quotation or card. Keep these lists informational, with no hover state or tab stop. Pair each forest green icon with a 15 px semibold label. Use a small orange detail within the icon, such as the camera lens or a map fold. Hide the decorative icons from screen readers and retain the labels in reading order.

| Section | Working labels |
| --- | --- |
| Walk with me | Firsthand stories · Daily notes · Photos · Films |
| Learn along the way | Gear choices · Campsite tips · Weather · Navigation |
| Plan your own hike | Maps · Seasons · Difficulty · Overnight · Ratings |

The first two rows use placeholder copy for review. Keep these at section level so individual hikes and locations need no new data. Retain the planning features even with zero seasonal picks.

For visual review, give each feature an equal share of the row and match tile heights within a list. Use a 7% forest green tint, 8 px corners and 6 px gaps in both directions. Omit borders, dividers and shadows. Leave 10 px between the heading and list. Below the list, leave 10 px before introductory prose or 16 px before the field-note title (14 px at 640 px and below).

On wide layouts, centre icons above their labels in a single row of four or five tiles. When space is tight, arrange the first two lists in two columns and the planning list in groups of three and two, centring the final pair. Place icons beside the labels where they fit. Allow wrapping for narrow screens, translations and enlarged text. Keep each icon with its label and clear of the moving trail marker.

## Round W · Field note quotation

Homepage proposal for visual review. Keep the excerpt text-only in a semantic blockquote. Hang one orange opening quotation mark in the left margin, aligned with the first line. Use Montserrat 700 at 3.8em with a 2.35em text inset. At 640 px and below, reduce the mark to 2.65em and the inset to 1.65em. Use the opening mark appropriate to the language and hide it from screen readers as decoration.

Use Source Sans 3 Regular (400), 18 px forest text and 1.55 line height for the entire excerpt. Render dynamic excerpts as one passage without splitting out the first sentence. End with the excerpt’s own punctuation and omit the closing quotation mark. Leave 8 px between the field-note title and the excerpt. Share the text inset with the CTA row. At 350 px and below, allow an 8 px gap and a 52 px signature so the compact button can stay on the same row. Allow the signature to wrap to the right below longer translated labels. The existing Markdown quotation style in articles stays unchanged.

### Space above section actions

The last line of prose already includes some space beneath the letters. Use the following gaps to give all three actions similar visible clearance. Measure from the bottom of the preceding content block to the action row.

| Preceding content | Above 640 px | 640 px and below |
| --- | --- | --- |
| Last hike row or seasonal cards | 20 px | 16 px |
| Quotation or planning introduction with zero picks | 12 px | 10 px |
