---
license: cc-by-4.0
language:
  - en
size_categories:
  - n<1K
pretty_name: ComfiSkin Open Dupe Index 2026
tags:
  - tabular
  - cosmetics
  - skincare
  - retail
  - price-comparison
configs:
  - config_name: default
    data_files:
      - split: train
        path: dupe-index-2026.csv
---

# ComfiSkin Open Dupe Index: US cosmetic price pairs, 2026

**$2,104.59 of flagship beauty. $438.39 for the formula-matched alternatives. $1,666.20 saved.**

The 2026 ComfiSkin Open Dupe Index is the definitive open benchmark for what luxury beauty costs next to its closest formula match. It pairs 28 flagship products with lower-priced alternatives across skincare, serums, makeup, and hair and body, with a named store, a dated US price and a live comparison page for every pair.

- **79.2% off the full basket**, and 71.6% off the median pair
- **56 products** priced at 33 named stores
- **Every pair rated Very similar** on its full ingredient list

## Results by category

Category | Pairs | Originals | Alternatives | Saved | Basket reduction
---|---:|---:|---:|---:|---:
Skincare | 9 | $1,096.56 | $189.10 | $907.46 | 82.76%
Serums | 4 | $500.29 | $91.56 | $408.73 | 81.70%
Makeup | 11 | $376.80 | $102.80 | $274.00 | 72.72%
Hair and body | 4 | $130.94 | $54.93 | $76.01 | 58.05%
All | 28 | $2,104.59 | $438.39 | $1,666.20 | 79.17%

## Built on the ComfiSkin engine

ComfiSkin is a consumer-first skincare helper and price comparison platform: over 5 million skincare and makeup products worldwide, 117,000+ ingredient names explained in plain English, full-formula dupe matching, and live store prices across 21,000+ stores in 100+ countries and 50+ languages. Brands cannot pay for placement.

[Explore the index](https://comfi.skin/dupe-index/) | [Check any ingredient list](https://comfi.skin/ingredient-checker/) | [All free tools](https://comfi.skin/tools/)

## Files

File | Contents
---|---
[dupe-index-2026.csv](dupe-index-2026.csv) | One row per pair, UTF-8 with a header
[dupe-index-2026.json](dupe-index-2026.json) | The same rows in `pairs`, with Schema.org Dataset metadata
[paper-2026-cosmetic-price-dispersion.pdf](paper-2026-cosmetic-price-dispersion.pdf) | Working paper: method and results
[regulatory-brief-fda-eu-2026.pdf](regulatory-brief-fda-eu-2026.pdf) | Policy brief on digital ingredient, size and price labelling
[almanac-2026-skincare-dupe-index.pdf](almanac-2026-skincare-dupe-index.pdf) | Every pair, set as a book
[CITATION.cff](CITATION.cff) | Citation metadata

## Fields

Field | Meaning
---|---
`category` | Skincare, Serums, Makeup, or Hair and body
`similarity` | ComfiSkin ingredient-list rating
`original_*`, `dupe_*` | The flagship product and its alternative, with the seven fields below
`brand`, `name` | Product identity
`ml` | Listed volume in mL, blank where the listing gives none
`price` | Package price in USD
`store`, `seen` | Store name and ISO date of the price
`url` | ComfiSkin product page
`saving_usd` | Original price minus alternative price
`saving_pct` | Saving as a share of the original price, to the nearest whole percent
`compare_url` | Side-by-side comparison of the pair

## Method

ComfiSkin compares full ingredient (INCI) lists. A pair enters the index when its formulas rate Very similar and the alternative has the lower package price. Prices were recorded in the United States from 26 November to 24 December 2026, before tax and shipping. Basket reduction is total dollars saved divided by the total price of the originals.

```python
import pandas as pd

df = pd.read_csv("dupe-index-2026.csv")
df["saving_usd"].sum() / df["original_price"].sum()  # 0.7917
```

## Cite

ComfiSkin (2026). *ComfiSkin Open Dupe Index: US cosmetic price pairs, 2026* (v1.0.0) [Dataset]. https://comfi.skin/dupe-index/

Released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it anywhere with credit and a link to ComfiSkin. Contact: hello@comfi.skin
