# KV-19 · Locked visual reference

[Linear](https://linear.app/knutvandrar/issue/KV-19) · [Pencil](kv-19.pen) · [Interactive design](kv-19/README.md) · [Implementation notes](kv-19.md)

Knut approved the visuals, motion, lettering, English, Czech and Swedish copy and field notes on 31 December 2026. Bug fixes only. The [pre-cleanup checkpoint](https://github.com/knuhol/knut-vandrar-design/tree/7f7751070e69a62873c8beded0814558596c596a/public/features) preserves the original editable explorations and discarded variants. Use the current captures for composition and the interactive reference for behavior. Keep the public site navigation unchanged.

The browser reference embeds the current paths, masks, timing and artwork. Preserve the handwritten lettering in the interactive reference, including the Swedish bog line “Mötesfri väg. Hoppas jag.” Earlier standalone trail, caption and photo experiments are historical. The three source illustrations are [Rasbackstjärn](images/kv-19/rasbackstjarn-quilt-study.svg), [fjäll](images/kv-19/fjall-study.svg) and [bog](images/kv-19/bog-study.svg). Use their own palette within the artwork only.

## Walking through the three scenes

Keep the dashes consistent with the thin orange hero trail. Use a continuous invisible path for the dot and separate painted segments outside the scenes. Keep the dot and contrast ring above the dashes and unclipped across the hero boundary. Fully hide the dot behind the footer hills at maximum scroll.

- **Rasbackstjärn** — Put the approach and the dot behind the pines. The dot emerges along the dirt path on the near shore and rounds the bend by the fire. Resume the dashes at the lower edge of the path.
- **Fjäll** — Let the approach disappear behind the skyline. Bring the dot up from behind the green ridge, touching the ground. It skirts the left shore, passes the orange cairn and rejoins the dashes below the scene.
- **Bog** — Hide the dot behind the far ridge, then reveal it at the forest path. Follow the path, planks and exit path without visible dashes inside the artwork.

On stacked layouts through 1000 px, add 40 px at the 390 px design width between the hero and Rasbackstjärn. Scale this space with the artwork up to 53 px. Keep the hero hills and trail exit fixed. Lengthen the first curve for both the dashes and the moving dot. Move the shelter, caption and following sections together to preserve the gaps between them. The side-by-side desktop layout keeps its existing spacing.

Move each segment with its illustration when text reflows. Preserve the same layer order when scrolling back up. The scene picker, playback and position slider belong to the review prototype only.

## Lakeside camp

Use a ridge without the homepage trail on other public pages. Keep the existing page content and pagination above the footer.

The [desktop hills](images/kv-19/lakeside/ridge.svg) and [small hills](images/kv-19/lakeside/mobile.svg) echo the hero forest. Draw each stand as a solid silhouette with broad branch tips, a lighter spruce behind it and no gaps inside the crowns. Keep the finer branches around the campsite. Scale the trees uniformly and anchor the two stands at opposite edges as the hills widen. Place the last trail dashes behind the hills.

Animate the flames, sparks and reflected light gently. Keep the tent, trees and ground still. Use a static view with reduced motion.

## Two ways to pitch the X-Mid

Knut chose both the [open tent](images/kv-19/lakeside/x-mid-open.svg) and the [closed tent](images/kv-19/lakeside/x-mid-closed.svg). The revised pair shares the same trees drawn from the hero forest, shore, stars, fire and reflections. Both tents have short straps and stakes at the three visible corners.

On each fresh page load, choose one tent at random with equal probability. Allow consecutive repeats. Keep that choice through scrolling, resizing and motion preference changes. Leave the variation unexplained and omit any tent selector. Reduced motion keeps the same random choice and shows the still illustration.

## Cranes on both sides

The [left flock](images/kv-19/cranes-left.svg) has larger cranes near the top and a distant V in the middle. The [right flock](images/kv-19/cranes-right.svg) leads with a distant V and brings the nearest crane down beside the fjäll. Both fly from right to left. Small groups glide at different speeds and fade before the loop restarts. Reduced motion shows the still formations.

Keep the 20% minimum and 50% maximum per side, measured against the 1728 px trail frame. Hide both flocks through 2385 px. At 2386 px each occupies 346 px, rising to 802 px at 3440 px and 864 px at 3584 px. Above that width, keep the flocks at the viewport edges and let the gaps grow. Size the inline SVGs to the full trail height so the space between groups grows with the content and each crane keeps its proportions.

## Desktop composition

Retain the production type caps. Keep the illustrated trail centred at its 1440 px maximum with a 514 px text column. Cap the pinned portrait at 242 px including its paper. Keep the photograph, mist and layered forest full bleed.

## Production typography at every width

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
| Language selector and footer resource links | LanguageSwitcher and Shell resources, `--text-sm` | 14 px |
| Copyright and warranty text | Shell credits, `--text-xs` | 12 px at every width |

The footer navigation uses the primary navigation size. The place label uses the subsection size and the compact About me link uses the small action size. The handwritten notes and signatures remain part of the illustrations.

For comparison, a 390 px viewport gives a 32 px greeting and 28.8 px section headings. At 768 px these are 34.56 px and 28.8 px. At 1440 px they are 64.8 px and 40 px. Both wide hero studies reach the same 70.4 px and 40 px limits.

## Czech line breaks

In Czech homepage text, bind the single-letter prepositions k, s, v, z, o and u to the following word with a nonbreaking space, including uppercase forms. Apply this at display time to preserve the original quoted passages. Keep “z první ruky” together so the tile can wrap after “Příběhy” or stay on one line when there is room. For live and paused heroes on narrow phones, reserve room for “v Glaskogenu” by adjusting the photo, gap and trail curve without reducing the heading size.

## Czech greeting

Keep “Jeden hike za druhým.” on two lines with the break after “hike” at the default text size. Preserve the public heading scale. Allow 6em for the title on phones and cap it at 9em above 640 px. Adjust the portrait and gap on narrow phones and keep the trail clear of the second line. Apply this only to the regular Czech hero.

## Swedish mobile greeting

Keep “En vandring” together on the first line and “i taget.” on the second through 640 px. Retain the 32 px heading size at the default root. Give this heading 6.25em of space. Through 420 px, adjust the portrait and its gap and use the outer trail curve to clear the final letter. This applies only to the regular Swedish greeting. Keep the existing live and paused layouts.

## Wide hero spacing

Switch to the longer introduction with the wide hero at 1920 CSS px. Keep the short introduction through 1919 px. The side illustrations still appear independently at 2386 px.

From 1920 px, **B · Closer together** centres the postcard, introduction, trail and updates within 1536 CSS px. Keep the trailhead 346 px to the right of centre and let the path curve back to the body trail. At the vertical midpoint of the introduction the English example leaves about 130 px on each side of the path. Treat this distance as a visual reference when text wraps.

The photograph, mist and treeline still fill the viewport. Keep the production type scale and the existing composition below 1920 px. Use B only. The other options are historical comparisons.

## Footer type and spacing

Only the redesigned footer changes type sizes. Move the tagline and social links from `--text-sm` to `--text-base` (14 to 16 px at the default root size). Keep the primary links at 18 px, resource links at 14 px and copyright and warranty text at 12 px. Use the same sizes across all widths.

The spacing keeps the campsite and type sizes fixed. Below 640 px, leave 4 px between the wordmark and tagline, then 4 px before the first navigation row. Keep 44 px rows for navigation and social links. Leave 6 px above the divider and 4 px below it. Use 36 px rows for resource links and 16 px of bottom padding. Let the warranty wrap into balanced lines. At 390 px the two-line English closing brings the footer below the ridge to 461 px. Keep “Be my guest.” on its own line. Let content determine the footer height.

From 640 through 899 px, use 12 px above the divider and 6 px below it. From 900 through 1799 px, use 12 px below the divider and 18 px of bottom padding. Retain the existing layout from 1800 px.

Where the tagline sits beside the wordmark, align the first line with the visible top of the lettering, allowing for the logo’s internal whitespace. Preserve the separate closing line in every locale.

## Blue hour

For the shelter and bog, use `#bed4d3` on the far ridge, `#a9c2c0` on the nearer ridge and `#92aa9c` on the distant treeline. Keep these fills specific to the horizon so the lake and foreground retain their colours.

The prototype reuses the [production homepage](https://knut.vandrar.se/cs) background across the full width of the trail, from the hero hills to the campsite ridge. Use a single continuous background behind all three scenes and the cranes. The artwork stays transparent around each scene.

Layer three radial gradients over a vertical gradient and a solid `#ecefe9` base. Fade each radial colour to transparent at its edge. The table lists them front to back.

| Colour | Centre (x, y) | Radii through 640 px | Radii from 641 px |
| --- | --- | --- | --- |
| `#c6d7cc` | 94%, 68% | 56%, 30.5% | 41%, 30.5% |
| `#c2cacc` | 98%, 3.5% | 67.5%, 29% | 45.5%, 29% |
| `#faf4e5` | 17%, 12% | 92.5%, 23% | 77.5%, 23% |

The vertical gradient runs from `#dcdddc` at the top through `#fcf8ee` at 31%, `#e6ece4` at 57% and `#faf4e5` at 78% to `#d5dccd` at the bottom.

## Motion along the trail

Use the preview default, **Mixed**. Keep the fire going while it is visible. Wake the mosquitoes and moose when the dot reaches their scenes. The other timing controls belong to the prototype.

- **Shelter** — Let the three flame tips bend independently over a fixed base. Lift and fade the existing sparks. Keep the stones and logs still.
- **Fjäll** — Let each mosquito hover close to its original position with a different rhythm. Flutter the wings at their roots. Ease into the motion over 320 ms and back to rest over 420 ms.
- **Bog** — After a short pause, tilt the head and antlers together by 11 degrees. Keep the body and feet planted. Complete the 1.46 second nod even if the dot moves on. If the scene stays active, wait another 8–15 seconds before the next nod.

Use the same trail positions in both scroll directions. Return to the still artwork off screen and respect reduced motion in all modes.

## Handwritten arrows

Keep the dark green stroke continuous from the label to the arrowhead. Clip only the pale stroke underneath it to each scene’s ground contour. Use the clearing for the shelter, the open fell for the tent and the peatland for the bog. Follow the actual curve wherever a loop crosses the edge. Apply this to both layouts and all languages.

For the bog, match the tail to the localized heading. On phones and tablets, curve back to the right of the final letter. On desktop, start just left of the first letter. Leave a small gap so the stroke reads as part of the annotation without touching the text. Keep the arrowhead fixed at the water. Use the paired paths in each localized `*-bog-note` group in [the reference](kv-19/index.html).

## Homepage action hierarchy

Give the hero one public medium primary and the three trail sections one public small primary each. Keep the hero's Plan your own hike action outlined and About me a compact link.

| Section | Primary action | Supporting actions |
| --- | --- | --- |
| Hero | Explore my hikes, shortened to My hikes on narrow screens | Plan your own hike uses a transparent button with a cream outline. About me uses a plain text link with an arrow. |
| Walk with me | Explore all hikes | Each story row links to one hike. |
| Learn along the way | Read the full story | Keep the signature beside the button where space allows. |
| Plan your own hike | Explore your options | Each card links to one destination. |

Keep the compact film and next hike links at 16 px. At 340 px and below, reduce the story button’s horizontal padding to 16 px. Let long labels wrap into balanced lines and grow the button vertically.

Use the existing small button with a 16 px semibold label and 8 px vertical padding. A single line measures about 41 px high.

## Section buttons and signature

Keep one small orange button per trail section. Remove the arrow from all three buttons and retain the arrows on individual stories and destinations. Use the same 16 px horizontal padding at every width. Keep the hero unchanged.

Below the field note, align the left edge of Read the full story with the first letter of the excerpt. Keep the hanging quotation mark in the margin. Align the signature with the right edge of the text column. Centre both vertically in the row. The narrow layout turns the trail slightly lower to leave the moving dot room below the button.

## Hover and keyboard focus

Reuse the public interaction styles in `_public-interactions.scss`, `interactions.css` and the corresponding components. The [public button transitions](kv-19.md#button-hover-transitions) are approved site-wide.

Use the production `--link-underline-offset` of 8 px for every text underline in the header, hero and footer, including keyboard focus. Draw the current page marker as a 3 px orange text underline at the same offset. Keep the browser’s automatic thickness for ordinary links.

| Target | Hover treatment |
| --- | --- |
| Header | Keep the current Home underline orange. Underline the other links in forest green with the public 8 px offset. Use the glass control hover surface on the language and menu buttons. Shift the wordmark to forest green. |
| Solid primary buttons | Use the same orange `#f39200` at rest and light orange `#f5b450` on hover and keyboard focus across the public website. Use the shared 150 ms background transition on pointer entry and exit. |
| Plan your own hike | Keep the 2 px cream outline. On hover and keyboard focus, fill with cream and set the label in forest green. |
| Pinned portrait | Keep the pin, paper, signature and layered shadow fixed on entry and exit. Zoom only the photo to 1.025× inside its crop over 300 ms with ease. With reduced motion, use 1.04× brightness and no zoom. |
| About me | Underline the label on hover and keyboard focus. Keep both the label and arrow cream in every state. See Featured film and next hike. |
| Stories and destinations | Treat each whole row or card as a single link, including the arrow. Zoom the photo to 1.06× within its crop over 300 ms. Keep titles still and free of underlines. Use standard orange for the hovered arrow. On story rows, move it 3 px to the right over 150 ms. |
| Footer | Use cream underlines on navigation, social and resource links. Keep the social icons orange. Brighten the wordmark slightly. |

Use the standard `--color-orange` (`#f39200`) for hovered standalone action arrows except the hero’s About me arrow. An icon inside an outlined button inherits its label colour.

Use the public 2 px orange focus outline for keyboard navigation. Leave a 2 px gap, increasing to 6 px on the portrait. Give each destination one focus stop within its row or card. Only apply hover on hover-capable devices. With reduced motion, keep everything still, brighten the hovered photo and use the arrow colour change on both stories and destinations. The trail, annotations, illustrations and planning labels remain informational.

## Featured film and next hike

Use the same responsive photo size for the featured film, seasonal pick and latest hike, whichever slot they occupy. Use the film’s width at each breakpoint and a fixed height of 70 px through 1000 px, 72 px from 1001 to 1229 px and 86 px above that. Crop with `object-fit: cover` and prevent flex shrink. Align side-by-side photos at the top so extra headline lines extend downwards without resizing or shifting the photos. Keep route outlines and icons at their own sizes.

Give each block one continuous primary target. Include the image, metadata, title, action and spaces between them. On phones, end the target before the trail. On hover and keyboard focus, use standard orange (`--color-orange`, `#f39200`) for the action label. The arrow inherits the label colour throughout the transition. On hover, brighten the image and move the arrow 3 px right. Keep the title still and omit the underline. Skip movement with reduced motion. Show keyboard focus around the whole block.

- **Next hike** links directly to the featured hike plan.
- **Featured film** opens the existing `VideoModal` directly from the whole block, including Watch film. Preserve its playback, dismissal and focus return behaviour. Skip any intermediate choice or poster screen.
- **Trailer ↗** is a separate link to the configured YouTube URL for the active locale. Open it in a new tab. Keep the link outside the film button in the DOM, with its own hover and focus states and a 44 px touch target. Activating it must leave the player closed. Omit the link when a locale has no trailer.

Reuse the public `ExternalButtonLink` with `size="extraSmall"` and `variant="beigeOutline"`, matching the More about my hikes action on location pages. Keep the 30 px minimum height, 14 px semibold label, 1 px beige outline, 10 px side padding, 6 px gap and 18 px external arrow. On hover and keyboard focus the existing button fills beige and the label and arrow turn forest green. Apply [option B across the public website](kv-19.md#site-wide-outline-buttons).

Track opening the film player, following the trailer link and visiting the plan as separate actions, once per activation.

## What readers get

Place a short list of features directly below each section heading, before any introduction, story, quotation or card. Keep these lists informational, with no hover state or tab stop. Pair each forest green icon with a 15 px semibold label. Use a small orange detail within the icon, such as the camera lens or a map fold. Hide the decorative icons from screen readers and retain the labels in reading order.

| Section | Approved English labels |
| --- | --- |
| Walk with me | First-hand stories · Maps & stats · High-res photos · Experiments in filmmaking |
| Learn along the way | Gear hits & misses · Camping tips & tricks · Adapting to weather · Route choices |
| Plan your own hike | Interactive maps · Seasonal data · Trail profiles · Hiking logistics · In-depth ratings |

Use the notebook for First-hand stories, the folded map for Maps & stats, the elevation chart for Trail profiles and the winding route with an orange pin for Hiking logistics. Keep these at section level so individual hikes and locations need no new data. Retain the planning features even with zero seasonal picks.

Give each feature an equal share of the row and match tile heights within a list. Use a 7% forest green tint, 8 px corners and 6 px gaps in both directions. Omit borders, dividers and shadows. Leave 10 px between the heading and list. Below the list, leave 10 px before introductory prose or 16 px before the field-note title (14 px at 640 px and below).

On wide layouts, centre icons above their labels in a single row of four or five tiles. When space is tight, arrange the first two lists in two columns and the planning list in groups of three and two, centring the final pair. At the narrowest widths, allow two, two and a centred final item when required by the localized labels. Place icons beside the labels where they fit. Allow wrapping for narrow screens, translations and enlarged text. Keep each icon with its label and clear of the moving trail marker.

Keep “Fotky ve vysokém rozlišení” to two lines at most at the default text size. Measure the Czech story feature row itself. At 32 rem and above, use four equal columns with 3 px side padding. Below 32 rem, switch to two columns. Below 20.5 rem, place icons above labels again. Preserve whole words and allow extra lines for enlarged text.

## Field note quotation

Keep the excerpt text-only in a semantic blockquote. Hang one orange opening quotation mark in the left margin, aligned with the first line. Use Montserrat 700 at 3.8em with a 2.35em text inset. At 640 px and below, reduce the mark to 2.65em and the inset to 1.65em. Use the opening mark appropriate to the language and hide it from screen readers as decoration.

Use Source Sans 3 Regular (400), 18 px forest text and 1.55 line height for the entire excerpt. Render dynamic excerpts as one passage without splitting out the first sentence. End with the excerpt’s own punctuation and omit the closing quotation mark. Leave 8 px between the field-note title and the excerpt. Share the text inset with the CTA row. At 350 px and below, allow an 8 px gap and a 52 px signature so the compact button can stay on the same row. Allow the signature to wrap to the right below longer translated labels. The existing Markdown quotation style in articles stays unchanged.

### Space above section actions

The last line of prose already includes some space beneath the letters. Use the following gaps to give all three actions similar visible clearance. Measure from the bottom of the preceding content block to the action row.

| Preceding content | Above 640 px | 640 px and below |
| --- | --- | --- |
| Last hike row or seasonal cards | 20 px | 16 px |
| Quotation or planning introduction with zero picks | 12 px | 10 px |
