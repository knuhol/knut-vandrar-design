# KV-19 interactive reference

Knut locked the visual design for bug fixes only. The copywriting pass and implementation handoff are pending. The example content, links and simulated hiking activity are fixtures.

From the design checkout, serve just this directory on loopback.

```sh
python3 -m http.server 51994 --bind 127.0.0.1 --directory public/features/kv-19
```

Open [the preview](http://127.0.0.1:51994/) in a browser. The HTML embeds the artwork, photographs, styles, fonts and interaction logic. It has no build step. External destinations and film playback need a network connection. Keep the preview in the design repository. Use production components, responsive images, data sources and localized links in the application.

- Use **My screen** for native scrolling. Use a preset for a scaled overview. Compare 390, 768, 1440, 1920 and 3840 px. The wide reference is **B · Closer together**. Other compositions and motion options are comparisons. Use **Mixed** for the locked behavior.
- Scroll in both directions. Use **Walk trail** or the slider to inspect occlusion, including the end behind the footer. Reload to see either campsite. The toolbar and controls are for review only.
- Compare [film and plan](http://127.0.0.1:51994/?content=film-plan), [film and seasonal pick](http://127.0.0.1:51994/?content=film-pick), [pick and plan](http://127.0.0.1:51994/?content=pick-plan), [pick and latest hike](http://127.0.0.1:51994/?content=pick-latest), [live](http://127.0.0.1:51994/?content=live) and [ongoing without live updates](http://127.0.0.1:51994/?content=ongoing). Test planning with [zero](http://127.0.0.1:51994/?picks=0), [one](http://127.0.0.1:51994/?picks=1) and [two](http://127.0.0.1:51994/?picks=2) results.
- The [Pencil canvas](../kv-19.pen) records the visual reference. Use this prototype for motion, responsive relationships and state changes. See [KV-19](https://linear.app/knutvandrar/issue/KV-19) for authorized scope and pending decisions.
