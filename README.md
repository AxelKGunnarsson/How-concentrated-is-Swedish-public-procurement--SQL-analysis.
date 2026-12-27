# How concentrated is Swedish public procurement?

Do a few companies win most Swedish public contracts, or is competition spread out?
This project cleans 6.2 million rows of EU procurement data with **SQL (DuckDB)** and measures market concentration and competition
in Swedish public procurement, 2018–2023.

## Key findings

- **Not concentrated in general, but a few markets are.** By number of awards, every market is unconcentrated (highest HHI 529).
  By value, three markets exceed HHI 2,000 ("highly concentrated"): utilities, printed matter and food. Financial services is also
  above it, but it is an artefact of the data (AP fund mandates report the fund size, not fees).
- **Food: two large wholesalers with about half the market.** Menigo and Martin & Servera hold about half the market even without the
  largest single contract (Stockholms stad). Without that contract the HHI falls from 2,219 to 1,398.
- **Utilities (energy and water supply):** two firms (Entelios, Vattenfall) hold 77% of the value, but this builds on few and large contracts.
  Without its largest contract the HHI falls from 3,162 to 2,818, so utilities is the only market that stays above 2,000.
- **Printed matter is a borderline case.** The contracts under CPV 22456000 ("Permits") are software licences, mostly Atea, and are left out.
  In the rest of the market two booksellers (LäroMedia and Adlibris) have about 60% of the value and the HHI is 2,341 (from 2,718), but it
  falls below 2,000 without the largest contract (1,480) or if the police's passport contract is included (1,888).
- **One in five competitions got only one bid** (20.2%), and a typical competition got three bids. The share was highest in 2022 (23.3%).
  In specialised markets 29–46% of competitions got a single bid, highest for lab and precision equipment (46.3%); software has 33.3%.
- **Food is the only market that stands out on both measures** (concentrated by value and 32.4% single-bid competitions).
  Printed matter has 19.7% single-bid competitions, below the overall 20.2%.

![Concentration by number of awards vs by value](images/hhi_count_vs_value.png)

By number of awards (blue) every market is far below the "highly concentrated" line; by value (orange) utilities, printed matter and food
cross it, driven by a small number of very large contracts. Financial services is left out as an artefact, and printed matter is shown
without the software licences under CPV 22456000.

![Least competitive markets](images/single_bid_by_market.png)

In the ten least competitive markets, 29.4–46.3% of competitions received only one bid, about 1.5 to 2.3 times the overall 20.2%.

## Data

- **Source:** European Commission, [TED CSV open data](https://data.europa.eu/data/datasets/ted-csv?locale=en),
  contract award notices 2018–2023 (`export_CAN_2023_2018.csv`), with the official *Notes and Codebook*.
- **Coverage:** contracts above the EU thresholds (roughly €140–220k for goods and services, about €5m for construction).
- The raw data (~6.2 million rows, all countries) is not included in this repository. Download the contract award notices
  2018–2023 file from the link above and place it in `data/raw/`.

## Data cleaning

The cleaning (in `01_load.ipynb`) is the main part of the project. Key steps:

| Step | Rows |
|---|---|
| Raw data, all countries | 6,198,063 |
| Swedish rows | 130,082 |
| − lots without an award | 5,853 |
| − cancelled awards | 1 |
| − the same award repeated across lots | 311 |
| **Clean awards, one row = one award** | **123,917** |

- **A row is not a contract.** One notice contains several lots and winners, and notice-level values repeat on every row,
  so summing values directly would double-count.
- **Placeholder values.** Framework agreements often report 1 SEK per winner (checked against the original notice).
  Values below €4,500 are flagged as unrealistic, following the Commission's own statistics.
- **Company identifier.** Organisation numbers came in many formats (with and without dashes or spaces, Swedish VAT numbers, foreign company IDs).
  They were standardised into a key of country + number; joint winners and dummy numbers (e.g. `123456-1234`) were removed.
  87% of awards can be linked to a company.
- **Missing winners.** 10% of awards have no published winner (partly confidential utility contracts) and are excluded from market shares.

## Methods

- **Market** = CPV division (first two digits of the EU product code, e.g. `15` = food).
- **Concentration:** the Herfindahl–Hirschman index (HHI = sum of squared market shares × 10,000) and the top firm's share, measured both
  by number of awards and by value as a robustness check.
- **Competition:** the share of competitions with only one bid, and the median number of bids. One competition is one lot of a notice,
  so a framework agreement with many winners counts once, not once per winner.

## Repository structure

```
├── 01_load.ipynb        loading and cleaning (raw CSV → clean Parquet)
├── 02_analysis.ipynb    concentration and competition analysis, charts
├── images/              charts used in this README
├── data/
│   ├── raw/             TED CSV (not included, see Data)
│   └── clean/           se_awards.parquet (created by 01_load)
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
```

1. Create the folders `data/raw/` and `data/clean/` (`01_load` saves its file in `data/clean/`), and download the TED contract award
   notices 2018–2023 CSV into `data/raw/`.
2. Run `01_load.ipynb`: creates `ted.duckdb` and `data/clean/se_awards.parquet`.
3. Run `02_analysis.ipynb`.

## Limitations

- Only contracts above the EU thresholds.
- Award values are agreed or estimated values, not actual payments; framework values are often ceilings or placeholders, and many
  frameworks report the full value for every winner. The values add up to €374.5bn, but to €151.5bn when the same value in the same
  competition is counted once.
- CPV divisions are broad markets; narrower or regional markets could show more concentration.
- Over six years, single large contracts can determine a market's value-based HHI.

## Tools

Python, DuckDB (SQL), pandas, matplotlib, Jupyter.
