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
- **Vegas air-origin markets:** the 53 origin markets shown in LVCVA's 2025 Top Air Feeder Markets report. Counts are sampled direct-air passenger arrivals to Harry Reid International Airport, not unique people or all Vegas visitors. Darker blue marks higher 2025 passenger arrivals. Lines are great-circle market-to-destination links, not flight tracks. Representative airports anchor each metro market.
- **Visitor behavior:** LVCVA's 2025 Visitor Profile reports a mean gaming budget of $848.95 among gamblers, and 49% of visitors listed vacation or pleasure as their primary trip purpose.
- **Strip area casinos:** The Nevada Gaming Control Board counts 51 nonrestricted gaming licensees in the Las Vegas Strip area that reported at least $1 million in gaming revenue in the fiscal year ended June 30, 2025.
- **Online sports betting:** Pew Research Center's 2025 survey gives past-year participation among U.S. adults and among adults ages 18–29, including a breakdown by gender. The sidebar presents these national figures separately from the Las Vegas visitor survey and Census place estimates.
- **State gambling laws:** state status categories come from the American Gambling Markets Atlas download. The choropleth shows commercial casino status, while state popups include commercial casinos, tribal gaming, online and retail sports betting, online casino gaming, and lottery status. State laws vary by activity.

## Data sources and credits

- U.S. Census Bureau, [2025 Cartographic Boundary files](https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html) and [Vintage 2025 place estimates](https://www.census.gov/data/datasets/time-series/demo/popest/2020s-total-cities-and-towns.html).
- Las Vegas Convention and Visitors Authority, [2025 Top Air Feeder Markets](https://assets.simpleviewcms.com/simpleview/image/upload/v1/clients/lasvegas/2025_Top_Air_Markets_City_State_Intl_1f39499a-7aed-442c-b405-50c2237e31fe.pdf) and [2025 Visitor Profile research page](https://www.lvcva.com/research/).
- Nevada Gaming Control Board, [FY 2025 Nevada Gaming Abstract](https://www.gaming.nv.gov/siteassets/content/about/abstract/abstract-fy-2025.pdf#page=59).
- Pew Research Center, [2025 U.S. sports betting survey](https://www.pewresearch.org/short-reads/2025/10/02/americans-increasingly-see-legal-sports-betting-as-a-bad-thing-for-society-and-sports/).
- American Gambling Markets Atlas, [data and methodology](https://gamblingatlas.org/data/), licensed under CC BY 4.0.
- [OurAirports](https://ourairports.com/data/) airport coordinates.
- Standard basemap tiles by [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

Map and interactive page: **Isaac Linford**. Built with Leaflet and QGIS-exported Census place data.
