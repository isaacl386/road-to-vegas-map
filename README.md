# The Road to Vegas

An interactive Leaflet map of 2024 U.S. commercial gaming revenue per resident and 2025 direct-air passenger markets to Las Vegas. State popups show commercial gaming revenue, Census population, and gambling-law categories. A collapsed gambling statistics panel groups visitor, national survey, and industry data.

## Run locally

From this folder, run:

python -m http.server 8000

Then open http://localhost:8000. The page uses external CDN libraries and map tiles, so the browser needs an internet connection.

## State revenue choropleth

The map shades state polygons by commercial gaming revenue per resident for 2024. The rate is AGA-reported state commercial gaming revenue divided by the U.S. Census Bureau Vintage 2024 July 1 resident population estimate. The population provides a consistent denominator; the ratio is a comparison of statewide market activity. It does not estimate residents’ personal gambling losses, gambling participation, or addiction prevalence. Visitors and nonresidents contribute to state revenue.

The American Gaming Association’s State of the States 2025 report summarizes 38 jurisdictions with legal commercial casino gaming or sports betting at year-end 2024. A state absent from its 2024 state table is shown in gray with “Not reported in AGA table”; it is not assigned a zero. The report excludes tribal gaming and most noncommercial gaming, with a stated exception for some Nevada restricted gaming locations. Gaming products, reporting methods, and state definitions vary. AGA-reported gaming revenue is after patrons’ winnings are paid, but before operating expenses; it is not operator profit.

Color breaks group the 38 reported jurisdictions into roughly equal-sized revenue-per-resident bands to keep Nevada’s outlier from washing out smaller state differences. Legend range labels are rounded; popups show the exact per-resident value, total commercial gaming revenue, and the 2024 population denominator.

## Air-market layer

The map preserves the 53 origin markets in LVCVA’s 2025 Top Air Feeder Markets report. Counts are sampled direct-air passenger arrivals to Harry Reid International Airport, not unique people or all Vegas visitors. Darker blue marks higher 2025 arrivals. Lines are great-circle market-to-destination links, not flight tracks. Representative airports anchor each metro market.

The LVCVA 2025 visitor survey reports that 3.1% of surveyed air visitors named gambling as the primary purpose of their current trip. That is a broad visitor segment, not a feeder-market or city-level estimate.

## Gambling statistics panel

The collapsed “Gambling statistics” panel collects Las Vegas visitor-profile figures, visitor trip-purpose segments, national gambling-risk context, online sports betting demographics, U.S. commercial gaming revenue, and the Strip-area aggregate.

- LVCVA’s 2025 visitor profile reports 38.5 million annual visitors, 81% who gambled during their stay, an average gaming budget of $848.95 among gamblers, and 49% whose primary trip purpose was vacation or pleasure.
- NCPG estimates 2.5 million U.S. adults (1%) meet criteria for a severe gambling problem in a given year. The 1% is national context only; no city-level or comparable state-level prevalence estimate is attached to the map. NCPG’s NGAGE 3.0 survey separately reports potential risk indicators, not diagnosis or prevalence.
- Pew’s 2025 survey reports online sports betting within the past year among U.S. adults and age/gender subgroups.
- The Nevada Gaming Control Board’s FY2025 abstract reports $5,509,848,670 in gaming revenue for 51 Strip-area licensees in the at-least-$1-million cohort. This is aggregate gaming win after patron payouts and before expenses, not tourist-specific or origin-city losses.

## Data sources

- American Gaming Association, [State of the States 2025](https://www.americangaming.org/wp-content/uploads/2025/05/AGA-State-of-the-States-2025.pdf), including the 2024 state gaming table and report definitions.
- U.S. Census Bureau, [Vintage 2024 State Population Estimates CSV](https://www2.census.gov/programs-surveys/popest/datasets/2020-2024/state/totals/NST-EST2024-ALLDATA.csv).
- Las Vegas Convention and Visitors Authority, [2025 Top Air Feeder Markets](https://assets.simpleviewcms.com/simpleview/image/upload/v1/clients/lasvegas/2025_Top_Air_Markets_City_State_Intl_1f39499a-7aed-442c-b405-50c2237e31fe.pdf), [2025 Visitor Profile](https://www.lvcva.com/research/), and [2025 visitor survey matrix](https://assets.simpleviewcms.com/simpleview/image/upload/v1/clients/lasvegas/2025_LasVegasVPS_Matrix_Snapshot_c10c3a3f-f58b-4d4b-a15e-cdb0e673e247.pdf).
- Nevada Gaming Control Board, [FY 2025 Nevada Gaming Abstract](https://www.gaming.nv.gov/siteassets/content/about/abstract/abstract-fy-2025.pdf#page=59).
- National Council on Problem Gambling, [problem-gambling estimate FAQs](https://www.ncpgambling.org/help-treatment/faqs-what-is-problem-gambling/) and [NGAGE 3.0](https://www.ncpgambling.org/training/ngage-survey/ngage-3/).
- Pew Research Center, [2025 U.S. sports betting survey](https://www.pewresearch.org/short-reads/2025/10/02/americans-increasingly-see-legal-sports-betting-as-a-bad-thing-for-society-and-sports/).
- American Gambling Markets Atlas, [data and methodology](https://gamblingatlas.org/data/), licensed under CC BY 4.0.
- Basemap tiles by [CARTO](https://carto.com/attributions/) and [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

Map and interactive page: **Isaac Linford**. Built with Leaflet.
