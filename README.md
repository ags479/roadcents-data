# RoadCents station data

Gas station data for the RoadCents app, rebuilt every week. **Generated: don't edit here**; changes
are made in the app's private repo and this branch is replaced on each run.

| File | What it is |
|---|---|
| `manifest.json` | Version (bigger = newer), when it was made, counts, warnings |
| `stations.json` | Stations for brands with membership discounts |
| `fallback_stations.json` | Every US gas station, as `[id, lat, lon, name]` rows |
| `rules.json` | Membership discounts and suggested programs |
| `rest_areas.json` | US highway rest areas from OpenStreetMap, as `[id, lat, lon, name, toilets]` rows |
| `privacy.html`, `terms.html`, `support.html` | The app's Privacy Policy, Terms of Use and Support page (App Store Support URL) |

Station locations come from [All The Places](https://www.alltheplaces.xyz/) (CC0 1.0) and
[OpenStreetMap](https://www.openstreetmap.org/copyright).

**License.** These files include data from OpenStreetMap, © OpenStreetMap contributors, made available
under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The
station files (`stations.json`, `fallback_stations.json`) and `rest_areas.json` are therefore also made available under the
ODbL 1.0. Stations with ids starting `osm:` come from OpenStreetMap.
