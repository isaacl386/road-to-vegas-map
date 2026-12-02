# The Road to Vegas

An interactive Leaflet map of city population, Las Vegas direct-air visitor origins, visitor gambling behavior, and U.S. state gambling-law status.

## Run locally

From this folder, run:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. The page uses external CDN libraries and map tiles, so the browser needs an internet connection.

## Layers and definitions

- **City populations:** the supplied QGIS-exported 2025 Census place-boundary layer was converted to EPSG:4326 centroids, then joined to Census Vintage 2025 population estimates by the seven-digit state-plus-place GEOID. The supplied layer produced 13,553 exact matches; the downloadable map layer keeps the 3,035 places with 5,000 or more residents for a smaller, clearer nationwide map. Population values are place estimates, not metro-area populations.
- **Vegas air-origin markets:** the 53 origin markets shown in LVCVA's 2025 Top Air Feeder Markets report. Counts are sampled direct-air passenger arrivals to Harry Reid International Airport, not unique people or all Vegas visitors. Lines are great-circle market-to-destination links, not flight tracks. Representative airports anchor each metro market.
- **Visitor behavior:** LVCVA's 2025 Visitor Profile reports that 81% of surveyed visitors gambled during their stay; the mean gaming budget among gamblers was $848.95; 49% listed vacation/pleasure as their primary trip purpose. These statistics describe visitors in aggregate.
- **Who gambles:** NCPG's NGAGE 2.0 national survey reports 73% of U.S. adults gambled on at least one of 14 activities in the prior 12 months. The city popup labels this as national context only. No local city gambling percentage is inferred or fabricated.
- **State gambling laws:** state status categories come from the American Gambling Markets Atlas download. The choropleth shows commercial casino status, while state popups include commercial casinos, tribal gaming, online and retail sports betting, online casino gaming, and lottery status. State laws vary by activity.

## Data sources and credits

- U.S. Census Bureau, [2025 Cartographic Boundary files](https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html) and [Vintage 2025 place estimates](https://www.census.gov/data/datasets/time-series/demo/popest/2020s-total-cities-and-towns.html).
- Las Vegas Convention and Visitors Authority, [2025 Top Air Feeder Markets](https://assets.simpleviewcms.com/simpleview/image/upload/v1/clients/lasvegas/2025_Top_Air_Markets_City_State_Intl_1f39499a-7aed-442c-b405-50c2237e31fe.pdf) and [2025 Visitor Profile research page](https://www.lvcva.com/research/).
- National Council on Problem Gambling, [NGAGE 2.0 National Survey](https://www.ncpgambling.org/training/ngage-survey/download-ngage-2-national-report/).
- American Gambling Markets Atlas, [data and methodology](https://gamblingatlas.org/data/), licensed under CC BY 4.0.
- [OurAirports](https://ourairports.com/data/) airport coordinates.
- Standard basemap tiles by [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

Map and interactive page: **Isaac Linford**. Built with Leaflet and QGIS-exported Census place data.
