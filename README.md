# Afghanistan — OpenStreetMap places and cities

The named places and the cities of **Afghanistan** (AF), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 4,449 places in 1 part(s) of this repository
- 3,865 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **36 cities**, **273 towns** and 3,556 smaller settlements, 3,865 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Serhetabat | city | 35.2755 | 62.3288 |
| Хоруғ | city | 37.4889 | 71.5515 |
| اسعد‌آباد | city | 34.8728 | 71.1508 |
| ایبک | city | 36.2731 | 68.0219 |
| بامیان | city | 34.8156 | 67.8315 |
| بغلان | city | 36.1201 | 68.6819 |
| بغلان | city | 36.1747 | 68.7490 |
| تالقان ښار | city | 36.7345 | 69.5409 |
| ترینکوټ | city | 32.6218 | 65.8688 |
| جلال آباد | city | 34.4302 | 70.4601 |
| حیرتان | city | 37.2221 | 67.4249 |
| خوست | city | 33.3391 | 69.9206 |
| سر پل | city | 36.2150 | 65.9333 |
| سمنگان | city | 36.2675 | 68.0215 |
| شبرغان | city | 36.6671 | 65.7509 |
| غزني | city | 33.5449 | 68.4132 |
| فراه | city | 32.3741 | 62.1146 |
| فیروزکوه | city | 34.5190 | 65.2555 |
| فیض‌آباد | city | 37.1187 | 70.5785 |
| قلات | city | 32.1034 | 66.9066 |
| قلعه نو | city | 34.9884 | 63.1337 |
| لښکرګاه | city | 31.5831 | 64.3601 |
| مزار شريف | city | 36.7090 | 67.1114 |
| میدان ښار | city | 34.3931 | 68.8641 |
| میمنه | city | 35.9209 | 64.7837 |
| هرات | city | 34.3491 | 62.2163 |
| پارون | city | 35.3131 | 70.8666 |
| پغمان | city | 34.5884 | 68.9580 |
| پل خمری | city | 35.9404 | 68.7166 |
| پل علم ښار | city | 34.0058 | 69.0113 |
| چاریکار | city | 35.0132 | 69.1742 |
| کابل | city | 34.5269 | 69.1851 |
| کندهار | city | 31.6206 | 65.7158 |
| کندوز | city | 36.7176 | 68.8673 |
| ګردېزښار | city | 33.6033 | 69.2212 |
| گردیز | city | 33.6014 | 69.2236 |
| Dalan Pass | town | 36.2151 | 67.1768 |
| Hesarak Bazaar د حصارک بازار | town | 34.2922 | 69.8096 |
| Joy Haft | town | 34.4272 | 70.4320 |
| Mīrābād | town | 30.5714 | 63.5969 |
| Obātu | town | 31.4839 | 67.0297 |
| Tere Zayi | town | 33.4362 | 70.0671 |
| Termiz | town | 37.2308 | 67.2776 |
| Tunian | town | 34.3105 | 62.5166 |
| Вамар | town | 37.9416 | 71.5745 |
| Вамар | town | 37.9417 | 71.5803 |
| Ишкошим | town | 36.7268 | 71.6142 |
| Қалъаи Хумб | town | 38.4542 | 70.7885 |
| آب بند | town | 32.9833 | 67.9667 |
| آب کمری | town | 35.0880 | 63.0678 |
| آسمار | town | 35.0333 | 71.3581 |
| آق کپرک | town | 36.0835 | 66.8403 |
| آقچه | town | 36.9026 | 66.1821 |
| اتفاق ښارګوټی | town | 34.5075 | 69.0113 |
| ادرسکن | town | 33.6460 | 62.2686 |
| ارغستان | town | 31.5699 | 66.5173 |
| ارغنداب | town | 31.6536 | 65.6505 |
| ارندو | town | 35.3101 | 71.5511 |
| ارچی | town | 37.0705 | 69.2984 |
| ارگون | town | 32.9411 | 69.1800 |

The other 249 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
