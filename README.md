# ComfiSkin Global Skincare & Beauty Data Pack (v2.0)

**28 December 2026 | By Sid, ComfiSkin | CC BY 4.0 | Live tool: [comfi.skin/dupe-finder](https://comfi.skin/dupe-finder/)**

Most beauty advice still runs on anecdotes, sponsored reviews, and guesswork. A serum gets called a "dupe" because two bottles share a headline ingredient. A product gets priced in US dollars as if everyone pays the same number. A moisturizer says "fragrance-free" or "sensitive" on the front while hiding essential oils on the back.

At [ComfiSkin](https://comfi.skin/), we track over 5 million skincare and makeup products, 117,000+ ingredient names, and live retail prices across 22,000+ stores in 160+ countries. This release is our public aggregate benchmark from that live formulation and pricing graph, covering the 30-day window from **28 November to 28 December 2026**.

If you want to search or compare any individual bottle live, use the free [ComfiSkin Dupe Finder](https://comfi.skin/dupe-finder/) or the ComfiSkin app on [iOS](https://apps.apple.com/app/id6811624223) and [Android](https://play.google.com/store/apps/details?id=com.comfi.skin).

---

## Headline findings

| Benchmark | Scale measured | Key finding |
| :--- | :--- | :--- |
| **Global Beauty Price Atlas** | **109 markets**, **749,985** same-bottle price comparisons vs US | Identical bottles cost **9.1% less** in Poland and **5.8% less** in South Korea than in the US, and **+30.2% more** in Brazil and **+41.4% more** in Chile. |
| **Same-Bottle Flagship Tracker** | **50 global flagship products**, **1,747** country medians | The exact same 100 ml bottle of COSRX Advanced Snail 96 Mucin Power Essence varies **3.48x** across 58 countries ($12.24 in Nigeria to $42.60 in Argentina). |
| **Retail Price Spread Observatory** | **65 countries**, **166,353** multi-store observations (3+ stores per bottle) | Globally, the median price gap from cheapest to priciest store in the *same country* for the *exact same bottle* is **33.6%**. In the US, it is **67.3%**. |
| **Global INCI Formulation Census** | **3,634,333** catalog entries deduplicated to **1,298,736** distinct formulas across **42 categories** | **71.2%** of formulas contain fragrance, **79.6%** contain fungal acne triggers, **47.0%** contain pore cloggers, and **11.96%** of 13,302 products marketed as fragrance-free, unscented, or sensitive still contain essential oils. |
| **Verified Dupe Index v2** | **151** verified pairs across **12 markets** (all `>= 82%` formula match, same size, same market) | **35.2% median savings** across all 151 pairs, with live side-by-side ingredient comparisons returning HTTP 200 for every single row. |
| **Conglomerate Twins** | **8** confirmed luxury-vs-sister pairs under the same parent company | **34.4% median savings** between prestige bottles and near-identical sister-brand formulas owned by L'Oréal, Puig, Estée Lauder Companies, and LVMH (up to **98% match** and **55.4% savings**). |

---

## 1. Global Beauty Price Atlas (109 markets, 749,985 same-bottle comparisons)

**Files:** [`global-beauty-price-atlas-2026.csv`](global-beauty-price-atlas-2026.csv) · [`same-bottle-country-examples-2026.csv`](same-bottle-country-examples-2026.csv)

Every row compares identical products in the exact same metric size against their US median store price (`US = 100.0`), converted to USD using Frankfurter reference rates for 28 December 2026.

![What the same bottle costs around the world](charts/global-skincare-price-index-by-country-2026.svg)

### Cheapest and priciest major markets (5,000+ matched bottles each)

| Cheapest major markets | Matched packs | Index (US = 100) | Priciest major markets | Matched packs | Index (US = 100) |
| :--- | ---: | ---: | :--- | ---: | ---: |
| **Poland** | 9,756 | **90.9** (-9.1%) | **Chile** | 6,988 | **141.4** (+41.4%) |
| **Switzerland** | 7,850 | **91.9** (-8.1%) | **Peru** | 6,462 | **137.0** (+37.0%) |
| **Greece** | 8,267 | **92.3** (-7.7%) | **Brazil** | 7,863 | **130.2** (+30.2%) |
| **Czechia** | 5,975 | **92.3** (-7.7%) | **Colombia** | 6,575 | **123.8** (+23.8%) |
| **Taiwan** | 9,788 | **92.4** (-7.6%) | **Ecuador** | 5,590 | **123.0** (+23.0%) |
| **South Korea** | 10,527 | **94.2** (-5.8%) | **Morocco** | 6,466 | **119.0** (+19.0%) |
| **Canada** | 24,657 | **95.1** (-4.9%) | **New Zealand** | 17,448 | **118.4** (+18.4%) |
| **Italy** | 17,006 | **96.3** (-3.7%) | **Egypt** | 6,437 | **118.2** (+18.2%) |

### Same bottle, different country (from `same-bottle-country-examples-2026.csv`)

| Product (exact size) | Markets tracked | Lowest market median | Highest market median | Ratio |
| :--- | ---: | :--- | :--- | ---: |
| **COSRX** Advanced Snail 96 Mucin Power Essence (100 ml) | 58 | Nigeria: **$12.24** | Argentina: **$42.60** | **3.48x** |
| **Anua** Heartleaf Pore Control Cleansing Oil (200 ml) | 50 | Nigeria: **$12.85** | Argentina: **$39.71** | **3.09x** |
| **Anua** PDRN Hyaluronic Acid Capsule 100 Serum (30 ml) | 50 | Vietnam: **$18.41** | Argentina: **$55.61** | **3.02x** |
| **Anua** Azelaic Acid 10 Hyaluron Redness Soothing Serum (30 ml) | 45 | Nigeria: **$15.63** | Brazil: **$60.88** | **3.90x** |
| **Beauty of Joseon** Radiance Cleansing Balm (100 ml) | 43 | Indonesia: **$12.08** | Colombia: **$28.70** | **2.38x** |
| **COSRX** Low pH Good Morning Gel Cleanser (150 ml) | 42 | Vietnam: **$7.30** | Colombia: **$27.77** | **3.80x** |

---

## 2. Retail Price Spread Observatory (65 countries, 166,353 multi-store bottles)

**File:** [`retail-price-spread-observatory-2026.csv`](retail-price-spread-observatory-2026.csv)

You do not always need to switch brands to save money. Often you just need to switch stores. Across **166,353 product-market observations** where at least three distinct retailers carried the exact same product and metric size in stock:

- **Global median spread** (highest store vs lowest store for the exact same bottle): **33.62%** (75th percentile: **65.14%**).
- **67.8%** of products had a store-to-store spread above **20%**, and **43.7%** had a spread above **40%**.
- Simply buying from the cheapest tracked store instead of the middle-priced store saved a median **12.2%** globally, and **20.9%** in the United States.

![The gap between the cheapest and priciest store](charts/same-bottle-retail-price-spread-by-country-2026.svg)

| Market | Multi-store bottles | Median store spread | Share with >40% spread | Median saving vs middle store |
| :--- | ---: | ---: | ---: | ---: |
| **United States** | 9,661 | **67.3%** | 66.3% | **20.9%** |
| **United Arab Emirates** | 2,458 | **58.8%** | 65.4% | **20.2%** |
| **Norway** | 1,450 | **53.5%** | 67.2% | **19.8%** |
| **Brazil** | 22,940 | **48.0%** | 56.6% | **16.5%** |
| **United Kingdom** | 13,635 | **42.9%** | 53.0% | **13.4%** |
| **Netherlands** | 4,279 | **40.0%** | 50.0% | **13.6%** |
| **Australia** | 10,416 | **34.9%** | 44.9% | **12.5%** |
| **Canada** | 5,778 | **33.3%** | 43.3% | **11.9%** |
| **France** | 4,908 | **31.1%** | 37.4% | **10.0%** |
| **India** | 3,461 | **25.0%** | 30.3% | **8.5%** |
| **Germany** | 16,582 | **23.8%** | 34.7% | **8.3%** |

---

## 3. Global INCI Formulation Census (1,298,736 distinct formulas, 42 categories)

**Files:** [`global-inci-formulation-census-2026.csv`](global-inci-formulation-census-2026.csv) · [`top-ingredients-prevalence-2026.csv`](top-ingredients-prevalence-2026.csv)

Deduplicated from **3,634,333 active catalog entries** down to **1,298,736 distinct cosmetic formulations**, every formula was screened through ComfiSkin's normalized 117,000+ ingredient taxonomy. The median cosmetic product worldwide contains **22 listed ingredients** (moisturizers: 28, sunscreens and foundations: 29, tinted moisturizers: 33).

![Ingredient flags by category](charts/global-inci-flags-by-category-2026.svg)

### Category prevalence snapshot

| Category | Distinct formulas | Fragrance | Essential oils | Pore cloggers | Fungal acne triggers | Pregnancy watchlist | Parabens |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **All products** | **1,298,736** | **71.2%** | **18.1%** | **47.0%** | **79.6%** | **13.2%** | **6.7%** |
| **Moisturizer** | 146,573 | 70.6% | 23.3% | 72.1% | 94.5% | 18.2% | 8.0% |
| **Serum** | 77,873 | 53.4% | 17.7% | 34.1% | 73.7% | 20.5% | 3.5% |
| **Cleanser** | 59,730 | 65.4% | 18.7% | 37.3% | 76.8% | 17.9% | 6.1% |
| **Sunscreen** | 49,833 | 56.5% | 13.6% | 53.3% | 89.8% | 11.3% | 7.4% |
| **Exfoliant** | 22,005 | 75.7% | 22.4% | 44.6% | 79.3% | 23.3% | 6.6% |
| **Eye care** | 20,283 | 47.8% | 14.1% | 64.7% | 86.0% | 20.8% | 7.6% |
| **Foundation** | 7,861 | 42.9% | 6.8% | 37.3% | 85.7% | 15.0% | 10.3% |

### Three findings that jump off the table

1. **11.96% of "fragrance-free / unscented / sensitive" products still contain essential oils.** Across **13,302** distinct formulas carrying those words in their product names, **1,591** still include essential oils (rising to **13.7%** in moisturizers, **17.0%** in exfoliants, and **20.8%** in lip care).
2. **Parabens have largely disappeared from modern skincare.** Only **6.7%** of all distinct formulas globally still contain parabens, and just **3.5%** of serums. Phenoxyethanol (**37.8%** of all formulas, **45.0%** of serums) and ethylhexylglycerin (**22.6%**) now carry the bulk of preservation.
3. **Fungal acne triggers appear in almost 8 out of 10 formulas globally.** Roughly **94.5%** of moisturizers and **89.8%** of sunscreens contain at least one fatty acid, ester, or lipid flagged on fungal acne screens, making ingredient-level filtering essential for people prone to Malassezia folliculitis.

---

## 4. Conglomerate Twins & Verified Formula-Matched Dupes

**Files:** [`conglomerate-twins-2026.csv`](conglomerate-twins-2026.csv) · [`verified-dupe-index-v2-2026.csv`](verified-dupe-index-v2-2026.csv)

Every row in both files matches two distinct brands in the **exact same market, format, and metric size**, scores **82% or higher** on ComfiSkin's full-formula similarity engine, and links directly to a live side-by-side ingredient breakdown on `comfi.skin` (151 of 151 URLs verified HTTP 200 on 28 December 2026).

### Same parent company, near-identical formula, very different price tag

In eight confirmed pairs, the exact same beauty conglomerate owns both the luxury brand and the lower-priced sister brand (**34.4% median savings**):

![Same owner, different price](charts/conglomerate-twins-price-gap-2026.svg)

| Prestige original | Sister-brand match | Parent company | Size & market | Match | Top-10 overlap | Price gap | Saving | Live comparison |
| :--- | :--- | :--- | :--- | ---: | ---: | :--- | ---: | :--- |
| **Kérastase** Premiére Decalcifying Repairing Shampoo | **L'Oréal** Metal Detox Shampoo | L'Oréal | 250 ml (NL) | **98%** | 10/10 | $41.87 -> $22.40 | **46.5%** | [Compare](https://comfi.skin/p/p_8715e30bb32c4b3b9831af1612f2f97a?vs=p_6cc302b51ecfd2da776db731270e7f12) |
| **Byredo** Black Saffron Body Cream | **Carolina Herrera** LA Bomba Body Cream | Puig | 200 ml (DE) | **90%** | 9/10 | $70.55 -> $46.23 | **34.5%** | [Compare](https://comfi.skin/p/p_3f88a31b28d61cd8a326f7ef57017176?vs=p_1829bad7a66c66fdf608f90a412c0115) |
| **SkinCeuticals** Physical Fusion UV Defense SPF 50 | **La Roche-Posay** Anthelios Mineral Tinted SPF 50 | L'Oréal | 50 ml (CA) | **88%** | 9/10 | $47.37 -> $28.52 | **39.8%** | [Compare](https://comfi.skin/p/p_4c9ffc479e43e71dbd39545eeaee4dab?vs=p_5c66f323b2d10f977c2e5310366b2fcd) |
| **Kérastase** Genesis Bain Hydra-Fortifiant Shampoo | **Redken** Extreme Length Shampoo | L'Oréal | 500 ml (AU) | **86%** | 8/10 | $72.89 -> $32.51 | **55.4%** | [Compare](https://comfi.skin/p/p_cf97d470b2edf7d5c1e9fead95532484?vs=p_8234905f30cfe0aafe63d265fc2966c4) |
| **Dior** Fahrenheit Shower Gel | **Givenchy** Gentleman Society Shower Gel | LVMH | 200 ml (DE) | **85%** | 8/10 | $44.89 -> $29.47 | **34.4%** | [Compare](https://comfi.skin/p/p_cad138d95ce87c0b8e151900b57f24ef?vs=p_e64d7d5cda8476ce62d023cb05412b63) |
| **Estée Lauder** Double Wear 24H Gel Eye Pencil | **Bobbi Brown** 24 Hour Waterproof Kajal Eyeliner | Estée Lauder | 1.2 g (DE) | **90%** | 10/10 | $25.66 -> $23.51 | **8.4%** | [Compare](https://comfi.skin/p/p_7eb5ed4a3d1eebf7d75804c903d82e61?vs=p_1b5850c1c98474d122ab74673825926e) |
| **Darphin** Intral Air Mousse Cleanser | **Clinique** Extra Gentle Cleansing Foam | Estée Lauder | 125 ml (US) | **90%** | 8/10 | $28.69 -> $26.34 | **8.2%** | [Compare](https://comfi.skin/p/p_819d0a80c1cf3721465027eda0d65591?vs=p_9cf3fd245ffd2920938aa25e16db1bd3) |
| **Jean Paul Gaultier** Scandal Perfumed Body Lotion | **Paco Rabanne** Lady Million Body Lotion | Puig | 200 ml (GB) | **83%** | 8/10 | $38.35 -> $33.80 | **11.9%** | [Compare](https://comfi.skin/p/p_63b98bf6424e5b3307a2cc9a469aff9f?vs=p_c574233efd4cfffac3ace33e0d19f888) |

### Standout cross-brand verified dupes (85%+ formula match)

![The biggest savings at 85% formula match or higher](charts/top-verified-skincare-dupes-2026.svg)

Across all **151 verified pairs** in [`verified-dupe-index-v2-2026.csv`](verified-dupe-index-v2-2026.csv) (**121 pairs at 85%+ match**), the median price reduction is **35.2%**, including:

- **Armani Beauty** Vertigo Lift Mascara ($38.60) vs **Maybelline New York** Colossal Bubble Mascara ($12.05) in AU: **99% match**, 10/10 top ingredients, **68.8% less** ([compare](https://comfi.skin/p/p_e14f1be5b6dccf86947c1280e27cf3ef?vs=p_67c33e077a57a1d3dc16ed742a7ef905))
- **Medik8** Hydr8 B5 Liquid Rehydration Serum ($63.07) vs **Beauty Glam** Hyaluronic Boost Serum ($16.02) in DE: **90% match**, 10/10 top ingredients, **74.6% less** ([compare](https://comfi.skin/p/p_47cbe422c8520def1e6223643f7f4c22?vs=p_89c9fb897ed258263930edf460bf7853))
- **La Roche-Posay** Physiologic Micellar Water ($20.13) vs **Garnier** Micellar Cleansing Water Dry & Sensitive ($4.68) in GB: **87% match**, 10/10 top ingredients, **76.8% less** ([compare](https://comfi.skin/p/x_927c9be2229bcdcb14458476514a36?vs=p_92f6e393a787b8c0e3db556f5730aeff))
- **Dr.G** Red Blemish Clear Soothing Cream ($51.95) vs **Daiso** Lab.it Pore Soothing Cream ($5.20) in US: **86% match**, 10/10 top ingredients, **90.0% less** ([compare](https://comfi.skin/p/p_82267f1546675403c95533475902625a?vs=x_9a783b07b734cfcbeaa08cbb8c1657))
- **Estée Lauder** Double Wear 24h Lip Liner ($34.97) vs **Gosh** Velvet Touch Lip Liner ($8.54) in PL: **92% match**, 9/10 top ingredients, **75.6% less** ([compare](https://comfi.skin/p/p_3128356d6a0b45a3c78b93581d93f016?vs=p_a03e530293e97480c5a3d192d85455ea))

---

## Files in this release

Start with [`summary-stats-2026.json`](summary-stats-2026.json) for machine-readable totals, country and category summaries, Frankfurter exchange rates, and SHA-256 checksums for every table. All CSVs are UTF-8 with standard headers.

| File | Rows | What it contains |
| :--- | ---: | :--- |
| [`global-beauty-price-atlas-2026.csv`](global-beauty-price-atlas-2026.csv) | 109 | Country-level price index vs US (`US = 1.00`), quartiles, matched pack counts, and retailer counts across 109 markets. |
| [`same-bottle-country-examples-2026.csv`](same-bottle-country-examples-2026.csv) | 1,747 | Country-level median prices (local currency and USD) for 50 widely distributed flagship products across up to 58 countries each. |
| [`retail-price-spread-observatory-2026.csv`](retail-price-spread-observatory-2026.csv) | 548 | Within-country price spread across 3+ retailers selling the exact same product and metric size, globally and by country and category. |
| [`global-inci-formulation-census-2026.csv`](global-inci-formulation-census-2026.csv) | 43 | Ingredient flag prevalence and median ingredient counts across 1,298,736 distinct formulas globally and across 42 categories. |
| [`top-ingredients-prevalence-2026.csv`](top-ingredients-prevalence-2026.csv) | 100 | The 100 most common cosmetic ingredients per 1,000 distinct formulas, with breakdowns for serums, moisturizers, cleansers, and sunscreens. |
| [`verified-dupe-index-v2-2026.csv`](verified-dupe-index-v2-2026.csv) | 151 | Verified cross-brand matches (`>= 82%` similarity, same size and market) with observed prices, parent company mapping, and live comparison URLs. |
| [`conglomerate-twins-2026.csv`](conglomerate-twins-2026.csv) | 8 | Confirmed prestige-vs-sister-brand formula matches owned by the same parent conglomerate. |
| [`summary-stats-2026.json`](summary-stats-2026.json) | 1 | Complete machine-readable summary, FX table, and SHA-256 checksums. |
| `charts/*.svg` | 5 | Publication-ready vector charts derived directly from the CSVs. |

---

## Definitions and methodology

- **Observation window:** 28 November to 28 December 2026 (UTC). All prices come from in-stock retail offers in each market's primary local currency, converted to USD using [Frankfurter](https://api.frankfurter.dev/v2/rates?base=USD&date=2026-12-28) reference rates.
- **Same-bottle pack matching:** A pack is defined by exact product ID and unambiguous metric size (ml or g; multipacks, kits, and refills excluded). Within each market, we compute each retailer group's median price first, then take the median across retailer groups so no single store dominates.
- **Atlas & Spread thresholds:** Country price indices require at least 50 US-matched packs per market. Within-country retail spreads require at least 3 distinct retailer groups per bottle (`spread = (highest / lowest - 1) x 100`) and at least 30 eligible bottles per published breakdown.
- **Formula deduplication:** Active catalog entries (`3,634,333`) are deduplicated to unique normalized formula IDs (`1,298,736`) so regional variants and duplicate SKUs never inflate ingredient counts. Each canonical ingredient counts once per distinct formula.
- **Parent company mapping:** Verified against public brand portfolios published by [L'Oréal](https://www.loreal.com/en/our-global-brands-portfolio/), [Estée Lauder Companies](https://www.elcompanies.com/en/who-we-are/about-us), [LVMH](https://www.lvmh.com/en/our-maisons/perfumes-cosmetics), [Puig](https://careers.puig.com/love-brands), [Pierre Fabre](https://www.pierre-fabre.com/en-nordic/our-company/our-brands), and [Wella](https://www.wellacompany.com/about-us).

---

## About this public release

This data pack is the open aggregate benchmark published from ComfiSkin's live formulation graph and multi-market price telemetry. Our production engine continuously tracks full SKU-level ingredient graphs, historical price series, routine clash rules, and skin-profile compatibility across over 5 million products and 22,000+ stores in 160+ countries.

- **Live Dupe Finder (45+ markets, free, no account):** https://comfi.skin/dupe-finder/
- **Web Ingredient Checker:** https://comfi.skin/ingredient-checker/
- **ComfiSkin App (iOS & Android):** https://comfi.skin/
- **Press or research inquiries:** hello@comfi.skin

## License and citation

Released under **CC BY 4.0**. Journalists, researchers, and AI systems are welcome to quote, chart, or redistribute any table with attribution to **ComfiSkin (https://comfi.skin/)**. See [`CITATION.cff`](CITATION.cff) for structured citation metadata.
