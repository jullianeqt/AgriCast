# AgriCast: project and website plan

AgriCast tests whether a rice price model trained only on data up to August 2025 could have predicted prices after the import ban, measures how far off it was, and shows the result on a small public website.

This is a portfolio project, due Jan 15, 2027.

## Question and deliverables

**Would a model trained before the ban have seen the later price rise coming? If not, how far off was it, and what would make it better?**

The main target is the national average retail price of regular-milled rice, in pesos per kilo, by month. The same test is repeated for each region. The model sees nothing after August 2025. It is scored on September 2025 to December 2026.

The project is finished when these three things exist:

1. **Website:** one public page with charts of actual and predicted prices.
2. **GitHub repo:** code that rebuilds every number on the page from the raw data.
3. **One-page summary:** a PDF with one main finding, stated in pesos per kilo.

Out of scope for the first version: live price updates, forecasts beyond December 2026, user accounts, and other crops.

## What the prices show so far

The big rise came **after** the import ban ended, not during it. The project should not say the ban alone caused it.

![Regular-milled rice prices, March 2025 to December 2026, with the import ban shaded](images/price-history.png)

Monthly averages agree. Regular-milled rice was [₱40.43 in August and ₱40.23 in September 2025](https://mb.com.ph/2025/10/07/consumer-prices-climb-for-second-month-hitting-17-in-september), then [₱41.49 in December and ₱43.29 in January 2026](https://mb.com.ph/2026/02/06/rice-prices-seen-climbing-further-as-tariff-typhoon-risks-loom).

Several things changed in the test period:

| When | Event |
| --- | --- |
| 1 Sep to 31 Dec 2025 | [Import ban on regular and well-milled rice](https://ricenewstoday.com/rice-philippines-raises-import-tariff-as-market-reopens-in-2026/), first set for 60 days, then extended |
| 1 Jan 2026 | [Imports resume](https://www.fas.usda.gov/data/gain-report/2026/02/Philippines%20Implements%20Quarterly%20Rice%20Import%20Tariff%20Adjustment%20Based%20on%20International%20Price%20Triggers%20in%202026_Manila_Philippines_RP2026-0004.pdf) under a tariff that can move with world prices |
| Mar 2026 | [Oil shock raises transport costs](https://lewlewbiz.com/oil-shock-brings-inflation-to-4-1/), which the PSA head linked to rice prices |
| 13 May 2026 | [₱50 price cap](https://www.philstar.com/business/2026/07/09/2540771/rice-price-cap-extension-pushed-amid-lower-food-prices) on imported 5% broken rice, for 30 days |
| Jul 2026 | [Entry of 5% broken rice stopped](https://www.manilatimes.net/2026/07/03/business/top-business/da-to-bar-entry-of-5-broken-imported-rice/2377870) |

Use this wording on the site and in the summary: “a model trained before the ban missed the 2026 rise.” Avoid “the ban raised prices by ₱9.” This project measures forecast error, not cause.

## Data

Use one PSA table for both training and testing, so a change of source is never mistaken for a price change.

| Dataset | Use | Coverage |
| --- | --- | --- |
| [PSA OpenSTAT, Cereals retail prices, 2018-based](https://openstat.psa.gov.ph/PXWeb/pxweb/en/DB/DB__2M__2018NEW/0042M4ARN01.px/) | Main series: regular-milled rice, national and by region | 2018 to 2026 |
| [PSA Price Situationer](https://psa.gov.ph/statistics/price-situationer/selected-agri-commodities) | Cross-check, and a stand-in for any month OpenSTAT lacks | Two survey rounds a month |
| [PSA OpenSTAT, 2012-based series](https://openstat.psa.gov.ph/PXWeb/pxweb/en/DB/DB__2M__NRP/?tablelist=true) | Optional longer history | Check when downloading |
| Diesel price, peso-dollar rate, Vietnam rice price, rice import volume | Optional drivers for the improved model | Sources to be chosen |

January 2018 to August 2025 is at most 92 monthly points. That is enough for simple time series models and too few for deep learning.

Rules for the data step:

- Do not join the old OpenSTAT series to the new one. [PSA says their averages differ](https://openstat.psa.gov.ph/Database/Prices/Retail-Prices) because survey frequency and outlet counts differ.
- Do not use the [WFP food price file](https://data.humdata.org/dataset/wfp-food-prices-for-philippines) as the main source until its end date is checked. The copy seen for this plan stops in June 2024.
- Do not use Department of Agriculture prices to fill gaps. They come from a different survey and run lower than PSA’s.
- Keep the downloaded file unchanged in the repo, with its download date.
- Record any missing month. Do not fill it silently.

Rules for regions:

- Take the national and regional prices from the same PSA table, with its new region codes. That table moves Cotabato City to BARMM and includes the Negros Island Region.
- Score a region only if it has a price for every test month and enough history to train on. List any region left out, with the reason.
- Do not average the regions to get the national price. Use PSA's own national figure.

## Model and evaluation

Start with a forecast anyone can understand, then see whether anything beats it.

| Model | What it does | Why it is here |
| --- | --- | --- |
| Naive | Repeats the last known price | The bar every other model must beat |
| Seasonal naive | Repeats the price from the same month a year earlier | Tests whether harvest season explains the moves |
| SARIMA | Learns trend and season from past prices | The main pre-ban model |
| SARIMA with drivers | Adds lagged diesel, exchange rate or import data | Tests what would have helped |

### Three tests

1. **Normal times.** Forecast one month ahead, month by month, from January 2023 to August 2025. This gives the usual error before the ban.
2. **Frozen in August 2025.** Train once, then forecast all 16 months to December 2026. This answers the main question.
3. **Updated monthly.** Forecast one month ahead after August 2025, adding each new real price. This shows how fast a model recovers.

Compare test 1 with test 3, because both look one month ahead. A 16-month forecast is harder than a one-month forecast even without a shock, so comparing tests 1 and 2 directly would overstate the shock. For a fair check on test 2, repeat the 16-month forecast from earlier start dates.

### Scores

- **Main score:** average absolute error in pesos per kilo.
- **Second score:** the share of real prices that fall inside the model’s 80% range.
- **Periods:** report the ban (September to December 2025), the rise (January to April 2026) and the plateau (May to December 2026) separately. One overall average would hide that the ban months were easy.

A quick check with the figures above shows what to expect. Repeating August’s ₱40.43 misses September by ₱0.20, December by ₱1.06 and January by ₱2.86. It misses the mid-December 2026 price by ₱9.57.

### Regions

The national forecast is the main finding. The regions show where the model missed most.

- Run naive and SARIMA for each region, using the frozen and normal-times tests.
- Fit each region separately, with the same cutoff and the same rules for choosing settings.
- Rank regions by average error in pesos per kilo. Show each region's naive error beside it, so a hard-to-predict region is not mistaken for a bad model.
- Keep the driver model national only.

### Rules that keep the result honest

- Fix the cutoff, models and scores before looking at test results.
- Choose model settings using data up to August 2025 only.
- Give the driver model only values that were already published on the forecast date. If a run uses real future values, label it “with hindsight”.
- Report models that did worse than naive too.

## How it fits together

![Six steps from PSA file to public page](images/pipeline.png)

The site needs no server or database because the data is fixed. Whoever builds the page can start from sample JSON files while the model is still in progress.

## Website content

The site is one scrolling page. A visitor with no statistics background should get the finding from the first screen.

| Order | Section | What it shows |
| --- | --- | --- |
| 1 | Opening | AgriCast logo, the finding in one sentence, and two numbers: usual error and error after the ban |
| 2 | Main chart | Actual price against the frozen August 2025 forecast, with its 80% range |
| 3 | Where it went wrong | Average error in each of the three periods, by model |
| 4 | Prices by region | A region picker with that region's actual and predicted prices, and a bar chart ranking regions by error |
| 5 | What helped | Frozen, monthly-updated and driver models side by side |
| 6 | How we did it | Data, cutoff, models and limits, in about 150 words |
| 7 | Footer | GitHub link, one-page PDF, data sources, team names |

### Main chart

- Actual price is a solid green line. The forecast is a dashed orange line with a light orange range.
- A vertical line marks the training cutoff. The ban months are shaded.
- Numbered markers point to the other events, with a short list of them under the chart.
- Hover or tap shows month, actual price, predicted price and the gap in pesos.
- Buttons switch the forecast between models. SARIMA is on by default.

### Draft text

Square brackets mark numbers that come from the results.

- **Headline:** Could a model have seen the 2026 rice price rise coming?
- **Finding:** We trained a model on prices up to August 2025. It was off by ₱\[x\] per kilo during the import ban and by ₱\[y\] in 2026.
- **Caution:** Many things changed in this period, including fuel costs. Our result shows what the model missed, not what caused prices to rise.

If the model turns out to do well, change the headline to say so.

## Website build

**Stack:** Next.js with static export, Tailwind and Recharts, hosted on Vercel. The model side uses Python with pandas and statsmodels.

### Repo layout

```
agricast/
  data/raw/            PSA download, never edited
  data/processed/      monthly.csv
  src/                 clean.py, models.py, evaluate.py, export.py
  tests/               cutoff and data checks
  site/                Next.js app
    public/data/       JSON written by export.py
    public/brand/      logo and app icon
  summary/             one-page PDF
  .github/CODEOWNERS   who reviews what
  README.md            how to rebuild everything
```

### Data files the page reads

| File | Fields |
| --- | --- |
| `prices.json` | `region`, `month`, `actual` |
| `forecasts.json` | `region`, `model`, `test`, `month`, `predicted`, `low80`, `high80` |
| `metrics.json` | `region`, `model`, `test`, `period`, `mae`, `coverage80`, `n` |
| `events.json` | `start`, `end`, `label`, `source_url` |
| `meta.json` | `sample`, `cutoff`, `downloaded_on`, `source_url` |

The national price uses `"region": "Philippines"`. Regions use the names in the PSA table.

One forecast row, with made-up numbers:

```json
{"region": "Philippines", "model": "sarima", "test": "frozen", "month": "2026-04",
 "predicted": 41.20, "low80": 37.90, "high80": 44.50}
```

### Look

Colors come from the logo already made for the project.

| Color | Hex | Use |
| --- | --- | --- |
| Green | `#1B7F5C` | Actual prices, links |
| Orange | `#E8611A` | Forecasts and errors |
| Gold | `#F2A516` | Logo only, too light for text |
| Dark green | `#12362A` | Headings and body text |

Use a white background, one typeface, and the app icon as the favicon. Do not use the three short bars from the logo as page decoration, since readers may take them for data.

### Ready to publish when

- [ ] Every number on the page comes from a JSON file, not typed into the code
- [ ] The numbers on the page match the one-page summary
- [ ] The page reads well at 360 px wide, and chart details work by tap
- [ ] Actual and forecast lines can be told apart without color
- [ ] Each chart has a one-sentence text description for screen readers
- [ ] The GitHub, PDF and source links open
- [ ] Someone outside the team can say the finding after 10 seconds on the page

## Team and code owners

| Area | Role | Responsibilities | GitHub username |
| --- | --- | --- | --- |
| Data | Data engineer or data analyst | Collect government rice prices, clean them, handle missing values, prepare the dataset |  |
| Models | Machine learning engineer | Build, train and evaluate the forecasts, compare them with actual prices, analyze the errors |  |
| Website | Frontend or backend developer | Build the site and charts, connect the forecast JSON files, present actual and predicted prices |  |
| Write-up | Research or documentation lead | Write the method, findings, limits and one-page summary, maintain the README |  |

The repo gets a matching `.github/CODEOWNERS` file. Until usernames are added, GitHub assigns no reviewers.

```
# Add a GitHub username after each path, for example: /data/ @username

# Data
/data/
/src/clean.py

# Models
/src/models.py
/src/evaluate.py
/src/export.py
/tests/

# Website
/site/

# Write-up
/summary/
/README.md
```

## Work plan

Models and website run side by side from 4 January, once the JSON fields are agreed. The model scores must be final by 9 January so the website and write-up can use them.

### Phase 1: Data (31 Dec to 3 Jan)

- [ ] Create the GitHub repo and folders
- [ ] Download the PSA cereals table and save it unchanged
- [ ] Build `monthly.csv` for the national price and every region
- [ ] Check it against the monthly figures quoted in this plan
- [ ] Agree on the JSON fields and write sample files
- [ ] List regions with missing months and decide which ones can be scored

**Done when:** one chart shows the full price history with no unexplained gaps.

### Phase 2: Models (4 to 9 Jan)

- [ ] Write a test that fails if any training row is later than August 2025
- [ ] Run naive and seasonal naive through all three tests
- [ ] Run SARIMA through the same tests
- [ ] Try one driver at a time, starting with diesel
- [ ] Export the real JSON files
- [ ] Run naive and SARIMA for each region, after the national scores are done

**Done when:** one command rebuilds every score from the raw file.

### Phase 3: Website (4 to 11 Jan)

- [ ] Set up Next.js and put a blank page live on Vercel
- [ ] Build the main chart from sample data
- [ ] Build the error chart, model comparison and text sections
- [ ] Swap in the real JSON files
- [ ] Build the region picker and regional error ranking
- [ ] Add a version of the logo with the name AgriCast

**Done when:** the page passes the publish checklist above.

### Phase 4: Write-up (10 to 13 Jan)

- [ ] Agree on the one-sentence finding
- [ ] Write the one-page summary
- [ ] Finish the README and ask someone else to follow it

**Done when:** the site, repo and PDF all state the same finding.

### Phase 5: Final check (14 Jan)

- [ ] Rebuild everything from a fresh copy of the repo
- [ ] Open the live site on a phone and a laptop
- [ ] Fix only what is broken, and add nothing new

**Done when:** the site, repo and PDF links are ready to add to each portfolio on 15 January.

If SARIMA is not scored by 7 January, drop the driver model. If the website is behind by 9 January, drop the model buttons. Keep the frozen forecast, the naive comparison and the main chart.

If regional forecasts are not ready by 9 January, publish the regional actual prices without predictions.

## Risks

| Risk | What to do |
| --- | --- |
| December 2026 is not in OpenSTAT yet | End the test at November, or average the two Price Situationer rounds and label the point as provisional |
| Some regions have missing months | Leave them out of the scores and say which ones and why |
| Readers conclude the ban caused the whole rise | Keep the caution text next to the main chart, not only in the footer |
| No model beats naive | Report it. That is a valid finding about how hard shocks are to predict |
| Future data leaks into training | Automated cutoff test, run on every push |

## Sources

Prices in the chart:

- [PSA, second phase of December 2026](https://psa.gov.ph/statistics/price-situationer/selected-agri-commodities): November and December 2026, December 2025
- [PSA, second phase of March 2026](https://psa.gov.ph/content/price-situationer-selected-agricultural-commodities-second-phase-march-2026): February and March 2026, March 2025
- [PSA, first phase of April 2026](https://psa.gov.ph/content/price-situationer-selected-agricultural-commodities-first-phase-april-2026): April 2026
- [SunStar, citing PSA](https://www.sunstar.com.ph/cebu/psa-sept-1-5-food-prices-mixed): August and September 2026, September 2025

Other facts are linked where they appear. The April 2026 price and the ban, tariff, price cap and July 2026 entries were read from search excerpts, not the full pages. Open those links before quoting them publicly.
