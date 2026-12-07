# Maps / navigation — system design outline

**Prompt:** Design **Google Maps**-style map + directions: show the map, geocode an address, route A→B with an ETA, optionally live traffic. Classic geo hour.

**Not** [system-design-proximity.md](system-design-proximity.md) (POI **candidates** in a radius). **Not** [system-design-ride-sharing.md](system-design-ride-sharing.md) (**matching** drivers). Wikipedia [Tiled web map](https://en.wikipedia.org/wiki/Tiled_web_map): the picture is a **pyramid of tiles**, not one giant image. Routing is a **preprocessed graph**, not Dijkstra on the whole planet at query time.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Pan/zoom map; geocode / reverse-geocode | Tile p99 tens of ms from a nearby POP |
| Route A→B (drive v1); ETA | Continental route in **tens of ms**, not minutes |
| Optional: live traffic → re-weight + reroute | Battery/data: fetch only visible tiles |
| Optional: turn-by-turn | v1: one region; no indoor / transit unless asked |

Out of v1 unless asked: Street View, 3D buildings, “friends on a map,” full POI search (that is proximity).

**Three systems.** Tiles, routing, traffic barely share a write path. Conflating them is the usual fail.

## Estimation sketch (example)

Zoom `z` has `4^z` tiles (256×256; Web Mercator). Zoom 0 = one world tile. Most tile GETs must be **CDN hits**. A national road graph is tens of millions of nodes — Wikipedia [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) on the raw graph is too slow for NY→LA.

## High-level — split the three problems

```
Client (slippy map)
  → CDN  GET /tiles/{z}/{x}/{y}     [raster PNG or vector]
  → Geocode service  address ⇄ lat/lng
  → Route service    (src, dst, mode) → polyline + ETA
         reads: routing graph (+ live edge weights)
GPS probes → map-match → per-segment speed → traffic store
Offline: OSM/vendor → tile renderer → object storage
         → contraction-hierarchy / CRP preprocess
```

Trace a **pan** (tile cache) and a **GetDirections** (graph query) separately.

## Deep dives

### Tiles, not a WMS blob

Wikipedia [Tiled web map](https://en.wikipedia.org/wiki/Tiled_web_map): Google/OSM XYZ — zoom doubles both axes; URL `/{z}/{x}/{y}`. Pre-render (or serialize vector) offline; origin is object storage; **CDN** with a long TTL (roads change slowly). Vector tiles: smaller, style on device, rotate map without rotating labels. Raster: cheaper clients, worse restyle. Do not render the viewport on the server per request.

### Routing is preprocessing

Wikipedia [Contraction hierarchies](https://en.wikipedia.org/wiki/Contraction_hierarchies): contract low-importance nodes offline and add **shortcut** edges so a bidirectional query mostly climbs the highway hierarchy. Online Dijkstra/A* on the **augmented** graph, not the raw 36M-node CONUS graph. Traffic: keep topology, **re-weight** edges (customizable CH / CRP) instead of rebuilding shortcuts every minute.

### Traffic + ETA

Phones send anonymized pings. Map-match to a segment; aggregate speed; blend with **historical** (day-of-week, weather). ETA is a model on that speed, not “distance / speed-limit.” Reroute when the remaining path’s live cost jumps.

## Common mistakes

- One Postgres table of `(lat, lng)` scanned with Haversine for the visible map.
- Dijkstra from NYC to LA on the full graph “because it is O((V+E) log V).”
- Treating nearby-POI search as this hour (use [system-design-proximity.md](system-design-proximity.md)).
- Caching “3 min to destination” on the tile CDN.
- Skipping geocode (address → node) or saying “the client has the whole planet.”

## Sources

- [Tiled web map — Wikipedia](https://en.wikipedia.org/wiki/Tiled_web_map) — accessed 2026-12-07
- [Contraction hierarchies — Wikipedia](https://en.wikipedia.org/wiki/Contraction_hierarchies) — accessed 2026-12-07
- [Dijkstra's algorithm — Wikipedia](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) — accessed 2026-12-07
- [Geocoding — Wikipedia](https://en.wikipedia.org/wiki/Geocoding) — accessed 2026-12-07
- [Design Google maps — ByteByteGo](https://blog.bytebytego.com/p/design-google-maps) — accessed 2026-12-07
- [Design Google Maps (routing & navigation) — Ironclad Academy](https://ironclad.academy/system-design/articles/design-google-maps) — accessed 2026-12-07
