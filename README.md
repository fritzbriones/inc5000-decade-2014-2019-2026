# A Decade of the Inc. 5000: 2014 → 2019 → 2026

> 📝 **[Read the one-page decision memo](DECISION_MEMO.md)**: the recommendation, expected impact, risks and next step for decision-makers.

How has America's list of the 5,000 fastest-growing private companies changed over twelve years? A Python and Jupyter analysis comparing the **2014, 2019 and 2026** Inc. 5000 lists, including how to analyze 2026 data that is **incomplete and biased** without being misled.

📓 **[Open the notebook](notebooks/inc5000_decade.ipynb)**. It runs top to bottom, and GitHub displays it with every chart and table.

📊 **[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/fritz.jeffry.briones/viz/Inc5000DecadeREBUILD/Inc_5000EasiertoMakeHardertoTop)**: *Inc. 5000: Easier to Make, Harder to Top*, built from the CSVs in this repo.

[![Tableau dashboard preview](images/tableau_dashboard.png)](https://public.tableau.com/app/profile/fritz.jeffry.briones/viz/Inc5000DecadeREBUILD/Inc_5000EasiertoMakeHardertoTop)

![Growth needed by rank](images/growth_curve_by_rank.png)

## Business questions

1. Is it getting easier or harder to make the list, and how has the shape of growth changed?
2. Which states and industries gained or lost ground?
3. How often do fast growers come back years later?
4. How do you get reliable answers when the newest data is incomplete?

## Key findings

1. **The list is bigger and richer.** 2026 honorees had $385B of revenue and 1.45M employees, versus $215B and 1.04M in 2014 (nominal dollars).
2. **But the typical company grew more slowly.** Median 3-year growth fell to 130%, from 158% in 2019 and 152% in 2014.
3. **Growth became more top-heavy.** The 2026 No. 1 grew 546,533%, 3× the 2014 record. Yet at every cut-off from rank 100 down, 2026 needed *less* growth: a Top-1,000 spot took about 349%, versus 424% in 2019 and 447% in 2014.
4. **Florida gained the most ground,** from 6.1% of the list in 2014 to 9.4% in 2026. Texas also rose; California slipped slightly but is still No. 1.
5. **Financial Services gained the most industry share** (5.6% → 8.4%), while Software peaked in 2019.
6. **Utah consistently beats the national median and Wisconsin trails it,** in all three lists.
7. **Repeat honorees are rare.** About 9% of 2019 companies had been on the 2014 list, and only 1 of the 2026 Top 100 had been on the 2019 list.

![Headline trends](images/headline_trends.png)

## Working with incomplete data (2026)

The full 2026 list isn't publicly downloadable. This project uses three 2026 sources, each only where it is reliable:

| Source | Used for |
|---|---|
| Inc.'s official totals (median growth, revenue, employees, state and industry counts) | List-wide trends |
| Inc.'s official Top 100 (read from inc.com) | Top-of-list analysis |
| 1,132 companies mined from news coverage, a source for every row ([method](docs/2026_data_collection.md)) | The growth-by-rank curve |

**The mined rows were validated two ways:**
- All 76 mined Top-100 companies matched Inc.'s official list at the right rank.
- The growth-by-rank curve built from them reproduces Inc.'s official median growth (**130.2% vs 130%**) and Top-500 median (**1,337% vs 1,338%**).

**Used naively, the same rows would mislead:** they'd suggest a median growth of 200% and put California 10th by number of companies. That happens because coverage ranges from 100% of companies in four states to under 10% in California:

![Sampling bias](images/sampling_bias_by_state.png)

<details><summary>More charts</summary>

![State share](images/state_share_trend.png)
![Industry share](images/industry_share_trend.png)

</details>

## Data sources and verification

| Data | Source | Checked against |
|---|---|---|
| 2014 list | Full list scraped from Inc.'s public list (2014) | Fuhu No. 1 at 158,957%, average 516%, Top-500 median 1,828% ✅ |
| 2019 list | [Maven Analytics](https://mavenanalytics.io/data-playground/inc-5000-companies) / [Kaggle](https://www.kaggle.com/datasets/mysarahmadbhat/inc-5000-companies) | Freestar No. 1 at 36,680%, average 454%, median 157%, $237.7B ✅ |
| 2026 official totals | [Inc. 5000 2026 page](https://www.inc.com/inc5000/2026), [Inc. methodology](https://www.inc.com/inc-5000-methodology-how-we-selected-these-companies.html), [citybiz](https://www.citybiz.co/article/887225/) | Source URL stored with every figure |
| 2026 state and industry counts | [Site Selection: states](https://siteselection.com/california-extends-its-lead/), [Site Selection: industries](https://siteselection.com/advertising-and-healthcare-lead-inc-5000-sectors-while-consumer-products-grows-the-most/), state business journals | Source per row |
| 2026 Top 100 | Inc.'s official list page | Cross-checked with the mined rows |

Companion projects: [inc5000-2014-vs-2019-repeat-growers](https://github.com/fritzbriones/inc5000-2014-vs-2019-repeat-growers) and [inc5000-2019-growth-analysis](https://github.com/fritzbriones/inc5000-2019-growth-analysis).

## What's in the repo

```text
data/raw/                                   original 2014, 2019 and 2026 files (unchanged)
data/inc5000_2026_companies.csv             2026 rows after merging the official Top 100 (written by the notebook)
notebooks/inc5000_decade.ipynb              the full analysis
docs/2026_data_collection.md                how the 2026 rows were collected and verified
images/                                     charts
output/growth_needed_by_rank.csv            growth needed to reach each rank, by year
output/                                     other summary tables
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/inc5000_decade.ipynb   # then Run All
```

## Limitations

- **The full 2026 list isn't public,** so 2026 company-level analysis uses only complete groups or the validated growth curve.
- **Revenue is nominal;** part of the growth since 2014 is inflation.
- **Industry categories changed** between lists; only one-to-one matches are compared.
- **Name matching misses renamed companies,** so repeat counts are lower bounds.
- **The Inc. 5000 is not a random sample** of U.S. businesses.

## Disclaimer

This is an educational project. All company data, rankings and methodology belong to Inc. This project is not affiliated with, endorsed by or sponsored by Inc. Code is MIT-licensed (see `LICENSE`).
