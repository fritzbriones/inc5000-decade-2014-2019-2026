# How the 2026 data was collected

Inc. publishes the full 2026 Inc. 5000 only through an interactive page; there is no free download. The 2026 company rows in this project were therefore assembled by hand from public coverage, with a source recorded for every row.

## 1. Sources

News and press coverage that states a company's **overall** rank (for example "No. 413 on the 2026 Inc. 5000"), in order of how many rows each yields:

- Complete state or regional lists published by business journals and economic-development groups (NJBIZ: 147 New Jersey companies; AZ Big Media: 131 Arizona; Utah Business: 96 Utah; BizTimes: 44 Wisconsin; CLT Alliance: Charlotte; citybiz: South Florida).
- Metro "top companies" roundups.
- Company press releases (PR Newswire, GlobeNewswire, Business Wire) for single rows.
- Inc.'s own public list page for the complete Top 100.

## 2. Extraction rules

- A row needs an explicit **overall** rank and a company name. State, industry or regional ranks ("No. 49 in Utah") are skipped.
- Growth %, industry, city, state and founding year are recorded when the source gives them.

## 3. Merging and verification

- Rank is the key. When a second source gives the same rank and name, the row is tagged as verified by a second source.
- A different name at the same rank is a conflict: it is annotated, never silently overwritten.
- Growth values from different sources are always compared.

## 4. Quality checks

- **Monotonic check:** growth must never rise as rank gets worse. A violation means a source typo; the growth value is blanked and flagged, and the rank kept (example: StrawFish, No. 1,123, printed as 3.12%).
- Spelling variants are resolved by hand and annotated (for example Kinective/Kinactive).

## 5. Independent validation

Two tests show the mined rows are accurate:

1. **Against Inc.'s official Top 100:** all 76 mined Top-100 companies sat at the correct rank, and 70 of 71 growth figures matched exactly (the exception came from a company's own press release).
2. **Against Inc.'s official list-wide statistics:** interpolating growth between the mined ranks reproduces Inc.'s official median growth (130.2% vs 130%) and Top-500 median (1,337% vs 1,338%).

## 6. Known bias

Coverage is very uneven by state: complete for New Jersey, Arizona, Utah and Wisconsin, but under 10% for California, New York and Georgia. The notebook therefore never uses the mined rows for list-wide shares or averages (Section 5 shows how wrong that would be).
