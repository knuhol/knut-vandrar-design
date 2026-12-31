# KV-19 interactive reference

Knut approved the design and all three languages on 31 December 2026. The hiking status, promotional combinations and seasonal results are examples. The three stories and seven field notes are the approved editorial selections.

From the design checkout, serve this directory locally.

```sh
python3 -m http.server 51994 --bind 127.0.0.1 --directory public/features/kv-19
```

| Language | Homepage | All seven field notes |
| --- | --- | --- |
| English · approved | [Home](http://127.0.0.1:51994/?lang=en&note=0) | [Read all](notes-en.html) |
| Czech · approved | [Home](http://127.0.0.1:51994/?lang=cs&note=0) | [Read all](notes-cs.html) |
| Swedish · approved | [Home](http://127.0.0.1:51994/?lang=sv&note=0) | [Read all](notes-sv.html) |

Use the language and note selectors to compare the same excerpt. Omit `note` for a random choice on load or use `note=0` through `note=6`. The selectors are for review only. The [copy](copy.json) and [story links](storyLinks.json) are snapshots of the embedded content.

Compare [film and plan](?lang=en&content=film-plan), [film and pick](?lang=en&content=film-pick), [pick and plan](?lang=en&content=pick-plan), [pick and latest](?lang=en&content=pick-latest), [live](?lang=en&content=live) and [ongoing without live updates](?lang=en&content=ongoing). Test planning with [zero](?lang=en&picks=0), [one](?lang=en&picks=1) and [two](?lang=en&picks=2) results. See [between hikes](../kv-19.md#between-hikes) for sparse hero data beyond these six examples.

Scroll in both directions. Check the last dot behind the footer and both campsite variants on reload. Use native width to verify the longer introduction from 1920 px and the flocks from 2386 px. The desktop toolbar also supports a trail walkthrough. External story destinations and video require a network connection.

Use the [Pen](../kv-19.pen) for visual review and the [implementation notes](../kv-19.md) for reuse, authorised changes and data rules. The HTML is a local design reference. Use the application's own components and data sources for delivery.
