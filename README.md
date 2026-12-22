# Malta — OpenStreetMap places and cities

The named places and the cities of **Malta** (MT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 24,764 places in 2 part(s) of this repository
- 690 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 3,183 transport stops and 317 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **2 cities**, **29 towns** and 659 smaller settlements, 690 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Ir-Rabat | city | 36.0429 | 14.2399 |
| Valletta | city | 35.8990 | 14.5137 |
| Birkirkara | town | 35.8995 | 14.4650 |
| Birżebbuġa | town | 35.8269 | 14.5274 |
| Bormla | town | 35.8826 | 14.5227 |
| Il-Birgu | town | 35.8881 | 14.5238 |
| Il-Fgura | town | 35.8728 | 14.5208 |
| Il-Furjana | town | 35.8930 | 14.5053 |
| Il-Gżira | town | 35.9078 | 14.4961 |
| Il-Mosta | town | 35.9079 | 14.4241 |
| Il-Ħamrun | town | 35.8868 | 14.4854 |
| In-Naxxar | town | 35.9133 | 14.4433 |
| Ir-Rabat | town | 35.8819 | 14.3988 |
| Is-Swieqi | town | 35.9236 | 14.4695 |
| Iż-Żejtun | town | 35.8537 | 14.5315 |
| Iż-Żurrieq | town | 35.8295 | 14.4745 |
| L-Imdina | town | 35.8859 | 14.4025 |
| L-Imsida | town | 35.8957 | 14.4892 |
| L-Isla | town | 35.8872 | 14.5173 |
| Pembroke | town | 35.9281 | 14.4796 |
| Raħal Ġdid | town | 35.8718 | 14.5074 |
| San Pawl il-Baħar | town | 35.9479 | 14.3972 |
| San Ġiljan | town | 35.9199 | 14.4877 |
| San Ġwann | town | 35.9093 | 14.4788 |
| Ta' Xbiex | town | 35.8991 | 14.4949 |
| Tas-Sliema | town | 35.9128 | 14.5021 |
| Wied il-Għajn | town | 35.8629 | 14.5592 |
| Ħ'Attard | town | 35.8909 | 14.4430 |
| Ħal Qormi | town | 35.8775 | 14.4740 |
| Ħaż-Żabbar | town | 35.8753 | 14.5375 |
| Ħaż-Żebbuġ | town | 35.8726 | 14.4399 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
