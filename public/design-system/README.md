# Knut vandrar public website design system

The extraction uses application commit `166aec9986ad00663e572a03afee8920ead9972d`. That was the checked-out `dev` baseline. The live application and its CSS define the public visual system. The Pencil files record representative compositions for design review.

- [Public component library](public.lib.pen) contains 211 reusable components and state specimens, with 178 design variables.
- [Public reference canvas](reference.pen) contains 28 editable screens on one canvas. Its 181 instances reference the adjacent library through a relative import. The canvas includes 17 desktop, 1 tablet, and 10 mobile examples.
- [Icons and flags](../../assets/icons/public/), [landscape and map artwork](../../assets/illustrations/public/), and [photo samples](../../assets/photos/public/) are part of the checkout. Their paths are relative to the Pencil files.

The fixture uses Knut’s local hiking text and photographs, the baseline’s published-page seed content, and representative hike records, routes, dates, and tracking states. Fixture data illustrates the interface. In particular, the planned and ongoing examples describe UI states using sample records.

## Component inventory

Paths below are relative to the [application baseline](https://github.com/knuhol/knut-vandrar/tree/166aec9986ad00663e572a03afee8920ead9972d). The shared component directory is `frontend/src/components`. The two hike component directories are `frontend/src/app/[locale]/components` for the home listing and `frontend/src/app/[locale]/hikes/[slug]/components` for hike detail.

| Pencil family | Components and states | Application source |
| --- | --- | --- |
| Site chrome | Full and compact wordmarks, glass header, desktop links and active underline, mobile menu, translated language trigger and menu items, reading navigation, footer, social and help links | `Shell`, `Logo`, `WordmarkArtwork`, `SiteHeader`, `Navigation`, `LanguageSwitcher`, `DropdownSurface`, `MenuItem`, `PublicFlag`, `KeyboardShortcuts`, `HikeNavigation` |
| Page and collection layout | Shared content insets, home hero, collection headings and counts, responsive grids, collection pagination, static page headings | `Container`, `PageHeader`, `Hero`, `HikeCollection`, `hiking/pagination.ts` |
| Hiking | Cover and no-cover cards, lifecycle labels, time and distance statistics, planned and live presentations, mastheads, endpoints, resources, route scope and stages, overnights, achievements, trail and area facts, terrain tags, seasonal guidance, practicalities, ratings, previous and next hike | `HikeCard`, `HikeStatus`, `HikeLiveBadge`, `HikeStats`, `HikeMasthead`, `HikeFacts`, `HikeOverview`, `InfoCard`, `HikeJourney`, `HikeAchievements`, `FactTag`, `TrailFacts`, `TrailTags`, `TrailRatings`, `TrailPracticalities`, `HikePagination`, `StarRating` |
| Maps and tracking | Inline and fullscreen map frames, camera controls, selected and resting toggles, route and position indicators, endpoint and overnight detail, stale position, expanded and collapsed progress, conflict, unavailable warning, position resource and copyable password | `DynamicHikeMap`, `RouteMap`, `MapFrame`, `MapCameraControls`, `HikeProgressPanel`, `useStageLayer`, `useOvernightLayer`, `mapDetailsPopup`, `MapUnavailable`, `TrackingPassword`, `InfoCards`, `maps/config.json` |
| Editorial | Display type and prose, paragraphs, Markdown links, lists, quotations and tables, collapse and expand, gallery grid, thumbnail, caption, previous and next controls, photo viewer, film player shell | `Heading`, `Markdown`, `Chapter`, `ChapterControls`, `HikeSection`, `HikeGallery`, `MediaModal`, `MediaControl`, `VideoModal` |
| Shared controls and feedback | Primary, secondary, tertial and inverted actions in four sizes, pills, resting and active links, hover, keyboard focus, disabled controls, semantic alerts, message pages, empty collections | `Button`, `Pill`, `Alert`, `MessagePage`, `styles/interactions.css`, `[locale]/error.tsx`, `[locale]/not-found.tsx` |

## Outline buttons

Knut approved **B · Fill on hover** for the entire public website in [KV-19](../features/kv-19.md#site-wide-outline-buttons). This decision supersedes the older shade-only hover examples. It applies to every size of outlined action in every locale. Ordinary links, pills and map controls keep their existing states.

At rest, keep a transparent background. On hover or keyboard focus, fill the button with its resting border colour and keep that border colour. Give the label and icons the same contrasting colour. Keep dimensions, border width, padding and hit area unchanged.

| Public variant | Resting border and text → active fill | Label and icons on fill | Example |
| --- | --- | --- | --- |
| `tertial` | Forest `#2f4f3e` | Cream `#faf4e5` | Explore all locations |
| `primaryOutline` | Orange `#f39200` | Ink `#1b211e` | Watch the trailer |
| Cream outline on dark | Cream `#faf4e5` | Forest `#2f4f3e` | Plan a hike |
| `beigeOutline` | Beige `#e8dec4` | Forest `#2f4f3e` | Trailer ↗ and More about my hikes |

Use the public colour tokens and `currentColor` for icons. Restrict pointer hover to `@media (hover: hover)`. Apply the filled state to `:focus-visible` independently and retain the standard 2 px orange focus ring with a 2 px gap. Disabled actions keep their disabled appearance. Restore the resting appearance when neither hover nor keyboard focus applies.

In [public.lib.pen](public.lib.pen), the forest examples are `kvb111576825ffdc` (rest), `kv24f6f16307a3bb` (hover) and `kvb927c4a1286c87` (focus). The compact beige examples are `uvaam` (rest), `ZUkpD` (hover) and `NUet7` (focus) in `z5IJg`.

## Button motion

Knut approved the [KV-19 button transitions](../features/kv-19.md#button-hover-transitions) for **all public solid and outline buttons**. Apply them to `Button`, `ButtonLink` and `ExternalButtonLink` in every locale and size, including `feature`. The library records these rules in each button master’s context. Pencil specimens show the resting and final states.

| Pencil variable | Value | Use |
| --- | --- | --- |
| `duration-control-color` | 150 ms | Pointer entry and exit, with no delay |
| `ease-button-fill` | `ease-in-out` | Background colour on all buttons |
| `ease-button-label` | `steps(2, jump-none)` | Outline labels and icons change together halfway through the fill |

Every solid primary button uses the same colours on every background. Use `color-orange` (`#f39200`) at rest and `color-primary-hover` (`#f5b450`, 65% orange and 35% cream in sRGB) for hover and keyboard focus. Keep the ink label and icons unchanged. The shared Pencil examples are `kvd322a68125db81` (rest), `kv95c5b4c7e53ccd` (hover) and `kvdb3f59d0b69c71` (focus).

Every solid green secondary button uses `color-forest` (`#2f4f3e`) at rest and `color-secondary-hover` (`#446550`, 65% forest and 35% sage in sRGB) on hover and keyboard focus. Keep the label and icons cream (`#faf4e5`) throughout. The shared Pencil examples are `kv8a67fb0c627d96` (rest), `kvd84faf27ecea4a` (hover) and `kvb58970a5e899ee` (focus).

Keep the existing inverted secondary fills and fixed outline borders. Preserve `color-forest-dark` and `color-orange-dark` for their other uses.

Animate only on hover-capable devices with motion enabled. Show keyboard focus and reduced-motion states immediately. Keep touch free of persistent hover and disabled controls inert. Preserve pressed states, dimensions and hit areas.

## Design variables

| Group | Source values and usage |
| --- | --- |
| Brand and surfaces | Orange `#f39200`, dark orange `#d97a00`, cream `#faf4e5`, beige `#e8dec4`, forest `#2f4f3e`, sage `#6b8f71`, ink `#222222`, muted `#6b6b6b`, white, paper, dividers, glass and map surfaces. The palette board shows the resolved sRGB values. |
| Semantic colors | Success, information, warning, error, and neutral colors and tints. Live position uses the error palette. Lifecycle labels use forest for completed, orange for ongoing, beige for planned, muted for aborted, and live-position red for draft. |
| Type | Montserrat 700 for display headings. Source Sans 3 for prose, metadata and controls. Barlow Condensed for metrics, labels and eyebrows. The type board shows the measured sizes alongside the `clamp()` source formulas. Tight line height is 1.2 and reading line height is 1.55. |
| Geometry | 4 px spacing unit, 8 px and 16 px corner radii, full pill radius, 1 px common borders, 2 px orange focus outline, 44 px map control target, 8 px text-link underline offset, and the 1240 px page / 68ch reading containers. |
| Elevation | Small shadow is 0 2px 8px at 10% ink, with large elevation 0 16px 48px at 20% ink. Map and photo scrims retain their CSS paint values or derived artwork. |
| Responsive and motion | Site breakpoints are 641, 1001, 1500 and 2560 px. The gallery also uses 768 and 1024 px. Transition durations, easing and CSS formulas are recorded as variables or source strings where Pencil lacks a direct equivalent. |
| Maps and icons | Route and outline widths, endpoint radii and strokes, topography paint parameters and selected controls. The site uses Tabler outlines, custom outdoor icons, localized flags and the original Knut vandrar wordmark. |

The primary sources are `frontend/src/styles/tokens.css`, `styles/fonts.ts`, `styles/landscapes.css`, `styles/interactions.css`, `config/breakpoints.ts`, and `maps/config.json`. Component-level dimensions come from the corresponding component or CSS module.

## Reference screens

| Canvas group | References |
| --- | --- |
| Home and hike collections | Swedish desktop, English tablet and Czech mobile. Includes both hike categories, a missing cover, and completed, ongoing, planned and aborted card examples. |
| Navigation and language | Czech mobile site menu, Swedish mobile language menu and English desktop language menu. |
| Hike detail and editorial | Completed Jämtland Triangle in English desktop and Czech mobile, with article chapters, gallery, milestones, trail facts and overnight information. Lemmenjoki shows the hiking-area variant and an unavailable map. |
| Gallery and media viewers | English desktop and mobile photo viewer with an editable caption, plus the hike film dialog. |
| Upcoming and live tracking | Kungsleden planned detail. Bergslagsleden desktop and mobile show progress, metrics, and the Garmin-position resource. |
| Map interactions | English fullscreen mobile map, fullscreen desktop map with overnight details, stage control, stale position and tracking conflict. |
| Static content and help | English desktop and Swedish mobile About, English desktop Privacy Policy, Czech mobile translation notes, and the keyboard-shortcuts dialog. |
| Empty and error states | Empty hike categories, Swedish mobile localized 404, and English desktop recoverable error. |

## Using the library

Open the library to browse the specimens. In a separate Pencil file, add the public library from the Libraries panel and save the relative link. Start from the closest component variant and override the content or image on the instance. Use the paired desktop and mobile components when a CSS breakpoint changes the structure. Take text, colors, radii, icons and spacing from the matching public roles. The component source column identifies the implementation to check before proposing a new variant.

The page container includes 20 px insets below tablet and 28 px from tablet up. Collections use one column below 641 px, two from 641 px, and three from 1001 px. The hike overview stacks on small screens and shows the map and facts side by side from desktop. Inline maps move from square to 16:9 at tablet. The article, photo viewer and live progress panel have separate narrow compositions. Use the locale switcher examples to check label width and the Czech article example to check wrapping and reading navigation.

Pencil shows the measured states at fixed viewport sizes. The application defines focus movement, keyboard shortcuts, translated routes, live refresh, disclosures, the map camera and reduced-motion behavior.

## Verification

The isolated production-mode Next.js preview rendered the 28 examples from local fixtures. Chromium checks passed for the 1440, 768 and 390 px collection grids and image dimensions, Czech-to-English language switching, gallery caption and Escape dismissal, and the 2 px keyboard focus outline. The captured states also cover the desktop and mobile map layouts, the overnight popup, fresh and stale tracking, and the tracking conflict.

Both files were opened in Pencil. Linked masters, text overrides and representative artworks were inspected in the editor. The saved files were checked against Pencil’s document schema and for unique IDs, relative asset paths, valid variable types, links to reusable masters, and valid descendant override targets.

## Existing differences to review

- The gallery uses Tailwind’s `md` and `lg` breakpoints at 768 and 1024 px. Most public layout uses the site’s tablet and desktop breakpoints at 641 and 1001 px. Both patterns are recorded.
- Barlow Condensed is loaded at weights 500 and 600. Some badges and eyebrows request 700 in CSS. The library records the requested weight.
- Shared button sizes are minimum heights. The inherited line height and padding make some rendered actions taller than the declared minimum. The library includes both the shared size variables and the measured examples.
- The standalone local webpack build returned HTTP 500 for the flag image route. The comparison used the matching square assets from the pinned `flag-icons` package. This result is scoped to the local webpack build.

## Scope and limitations

Hike collections are sections of the home page. Trails, hiking areas and achievements appear inside hike detail. The baseline offers About, Privacy Policy, Czech translation notes, social links and keyboard help. It has no separate public trail or achievement directories, contact form, subscription control, breadcrumb component, or generic page-loading indicator.

The Kungsleden example uses a sample mountain cover from the local Jämtland archive. The map examples use the actual MapLibre UI with an offline fixture basemap and representative geometry. The map artwork is an image layer with separate editable controls, progress, endpoint labels and popover content. The library has editable route and marker specimens. Pan, zoom, terrain tiles, live GPS and video playback remain application behavior. The film dialog shows the player shell without loading the external embed.

CSS gradients, glass, responsive units and some inline text runs can differ slightly across Pencil and Chromium renderers. The CSS source remains authoritative for those values and for features such as dotted text underlines and the responsive landscape crop.
