# P17 — Website Traffic & Conversion Analytics Report: Full Documentation

I am Muhammad Hashir. I built this project as a sample delivery for a service I offer online store owners: a traffic and conversion report that says where visitors come from, which channel actually brings buyers, where the funnel leaks, which pages and devices convert, and what to fix first, with the money attached to each answer.

This document explains the whole project in order. It covers the problem, the data, the build, the database, the calculations, the outputs, the checks, and the limits. Every number in this document comes from the code or the sample data in this repo. I checked each number before writing it.

One warning first. The store in this sample, "CityStore.pk", is fictional. All the traffic data is SAMPLE data. I generated it with a script in this repo, using a fixed seed. No real store, visitor, or payment is involved. The analysis method is the real product here. The numbers only prove that the method works.

## 1. Overview

This project turns three GA4-style traffic files into a client report in three forms: a 2-page PDF, a live-formula Excel workbook, and a markdown findings report with a machine-readable JSON summary beside it.

The inputs are daily aggregates, not visitor-level records. One file holds sessions by date and channel, with the full conversion funnel. One file splits the same days by landing page. One file splits the same days by device. The sample covers 6 months, 1 May to 31 October 2026, which is 184 days, for a fictional Pakistani online general store.

The headline result on the sample is simple to state. The store had 202,793 sessions and 4,475 purchases worth PKR 12,910,349. The overall conversion rate was 2.21%. Paid Search converted best at 3.00%. Social converted worst at 1.13%, despite bringing 40,544 sessions, the second-most traffic of any channel. The funnel leak was product view to add to cart, at 12.07%. Mobile was 69.1% of sessions but converted at 2.03%, against 2.81% on Desktop.

The key design choice is that the same logic exists three ways, and the three ways must agree. The channel, monthly, and funnel totals are computed in Python in `src/analyze.py`, in SQL in `sql/analysis_queries.sql`, and as live formulas in the Excel workbook. A checks script, `src/checks.py`, runs 142 checks that compare all three against the raw files. A mistake in any one of them shows up as a failure.

Every number in the outputs is recomputed from the raw CSV files. Nothing is typed into the report by hand. The PDF is built from `outputs/summary.json`, which is itself recomputed from the CSV files. The workbook numbers are formulas over data sheets inside the workbook, so changing the data changes the report.

The tools are plain on purpose:

- Python 3.12, with openpyxl 3.1.2 for the workbook, reportlab 5.0.1 for the PDF, and matplotlib 3.8.4 for the chart, pinned in `requirements.txt`.
- SQLite for the database, through Python's built-in `sqlite3` module. No database server is needed.
- CSV files in the shape of a GA4 export. No GA4 API is used, and the scripts never log in to Google Analytics.

There is no server and no paid service in this project.

## 2. Business problem

A store owner who only watches total visits cannot tell whether the ads are working or the website is leaking buyers.

Total sessions can rise while revenue stands still. That happens when the extra traffic comes from a channel that clicks but does not buy. It also happens when visitors reach product pages and never put anything in the basket. Both problems look the same in a visits graph. They need opposite fixes. One is a budget decision. The other is a product-page decision.

GA4 shows the raw figures, but raw figures are not a decision. The owner still has to work out which channel earns its spend, where exactly the funnel loses people, whether mobile is quietly costing money, and what to do first. That working-out is the service.

The business question behind this project is:

> "Where does my traffic come from, and what converts?"

That gave me five requirements for the build:

1. **Channel answers with money attached.** Sessions, share, purchases, conversion rate, revenue, and average order value per channel, because "which channel" is a budget decision before it is a traffic decision.
2. **A funnel with step rates.** Sessions to product views to add to cart to checkout to purchase, with each step's conversion, so the leak has a name and a number.
3. **Page and device splits.** The same totals cut by landing page and by device, because a mobile problem and a page problem hide inside channel totals.
4. **A monthly trend and a weekend pattern.** Revenue by month with growth, and weekend against weekday, so timing decisions rest on measured days, not feelings.
5. **Three recommendations in priority order.** A short list that says do this first, with the figure behind each one. A data dump with no order is not advice.

One requirement sits under all five. The numbers must be provable. A client who is about to move ad budget on my word needs to know the report is arithmetic, not typing. That is why the same totals are computed three ways and checked as code.

## 3. What it delivers

The deliverables are in `outputs/` in this repo.

**The PDF report, `outputs/traffic_report.pdf`.** Two pages, A4. It opens with the SAMPLE warning, then the headline: 202,793 sessions, 150,351 users as summed in the data, 4,475 purchases, PKR 12,910,349 revenue, 2.21% overall conversion, PKR 2,885 average order value, and revenue growth of 14.64% from May to October. Then a channel table, the funnel table, the monthly table with a revenue chart, a landing-pages and devices paragraph, and three recommendations.

**The Excel workbook, `outputs/website_traffic_report_SAMPLE.xlsx`.** Nine sheets: Dashboard, Data, LandingData, DeviceData, Channels, Landing Pages, Devices, Funnel, and Method. The Dashboard holds the key metrics and the monthly trend. Every KPI, channel, page, device, and funnel number is a live formula over the three data sheets. The client can paste next month's export in the same columns and the report rebuilds itself, within the limits section 12 states.

**The findings report, `outputs/traffic_report.md`.** The same findings in markdown: headline, channel table, funnel, month by month, landing pages, devices, weekend against weekday, and the three recommendations, each with its reasoning.

**The machine-readable summary, `outputs/summary.json`.** Every computed figure in one JSON file: totals, funnel and funnel rates, channels, months, best and worst month, landing pages, devices, the mobile uplift estimate, and the weekend split. The PDF builder reads this file, so the PDF and the JSON can never disagree.

**The chart, `outputs/monthly_revenue.png`.** Monthly revenue as a bar chart, 1200 × 480 pixels. The same chart is embedded in the PDF. It is a render of the data, not a GA4 screenshot, and the PDF says so.

**The processed summaries.** `data/processed/monthly_summary.csv` with 6 rows, one per month, and `data/processed/channel_summary.csv` with 6 rows, one per channel. Both are written by `src/analyze.py`.

**Checks.** `src/checks.py` runs 142 checks over the raw files, the JSON, the processed CSV files, the SQL, the workbook formulas, a LibreOffice recalculation of the workbook, and the PDF. All 142 pass on the sample. Section 9 lists what they cover.

**Package note.** `PACKAGE-NOTE.md` describes how I sell this as a service, with three tiers. That file is about the offer, not the build, so I only mention it here and in the file list.

What this project does not deliver is just as clear. It does not set up GA4 or fix tracking. It does not run or manage ads. It does not judge whether a channel is profitable, because the data carries no ad spend. Section 12 covers these limits in full.

## 4. Data

There are three raw data files. All three are SAMPLE data for the fictional store CityStore.pk, dated 1 May to 31 October 2026. All three are in this repo.

I generated the files with `src/generate_data.py`. The script uses seed 20261113. Re-running it reproduces the identical CSV files. Anyone can regenerate the data and get the same numbers I report here. I confirmed this on a clean copy before writing this document: the three regenerated CSV files were byte-identical to the ones in the repo.

The generator is built to behave the way store traffic usually behaves, so the report has a realistic shape to find. Each day starts from a base of 950 sessions, scaled by a growth factor of about 3% more per month, a weekend multiplier of 1.18 on Friday to Sunday, and daily noise. The day is split across 6 channels with fixed base shares. Each channel has its own funnel step rates and its own average order value, so conversion differs by channel on purpose: Paid Search and Email convert best, Social worst. The same day is then split across 8 landing pages and 3 devices, each with its own conversion strength.

I state the generator's shape openly for a reason. The sample is designed so Paid Search wins conversion, Social loses it, mobile under-converts, and weekends run busier. The report then finds those patterns. On a real client's export, the pattern will be whatever their data says, and the same code will report it. The method is the product. The patterns in the sample are illustrative, not evidence about any real store.

### The traffic file

`data/raw/daily_traffic_SAMPLE.csv` holds 1,104 rows. The grain is one row per date per channel: 184 days × 6 channels. Every date and channel pair appears exactly once. The checks script asserts this.

| Column | Meaning |
|---|---|
| `date` | Traffic day, `YYYY-MM-DD`. |
| `month` | Month key, `YYYY-MM`. |
| `channel` | One of 6: Organic Search, Paid Search, Social, Direct, Referral, Email. |
| `sessions` | Visits that day from that channel. |
| `users` | Distinct visitors that day from that channel. Always at or below sessions. |
| `product_views` | Sessions that viewed a product. Always at or below sessions. |
| `add_to_cart` | Views that added to cart. Always at or below product views. |
| `checkout_started` | Carts that started checkout. Always at or below add to cart. |
| `purchases` | Completed orders. Always at or below checkout started. |
| `revenue_pkr` | Revenue in PKR. Purchases times the channel's average order value, with daily noise of about ±8%. |

Totals across the 1,104 rows, recomputed from the file: 202,793 sessions; 150,351 users; 119,691 product views; 14,452 add to cart; 7,071 checkout started; 4,475 purchases; PKR 12,910,349 revenue.

One data fact needs stating plainly. The users total, 150,351, is the sum of daily per-channel user counts. It is not a count of distinct people across the 6 months. A person who visited in May and again in June is counted in both months, and a person who came through two channels on one day is counted twice that day. That is how daily GA4-style aggregates work, and the report's "users" figure must be read that way. Sessions per day average 1,102.1 across the 184 days.

### The landing-page split

`data/raw/landing_pages_SAMPLE.csv` holds 1,472 rows. The grain is one row per date per landing page: 184 days × 8 pages. The pages are `/`, `/sale`, `/mobile-phones`, `/fashion/men`, `/fashion/women`, `/home-kitchen`, `/beauty`, and `/electronics`. Columns are `date`, `month`, `landing_page`, `sessions`, `purchases`, and `revenue_pkr`.

### The device split

`data/raw/device_split_SAMPLE.csv` holds 552 rows. The grain is one row per date per device: 184 days × 3 devices. The devices are Mobile, Desktop, and Tablet. Columns are `date`, `month`, `device`, `sessions`, `purchases`, and `revenue_pkr`.

### How the three files reconcile

The three files are splits of the same days. The generator allocates each day's sessions, purchases, and revenue across channels first, then allocates the same daily totals across landing pages and across devices, using the largest-remainder method so the parts always sum to exactly the whole. The result is that all three files agree to the session, the purchase, and the rupee: 202,793 sessions, 4,475 purchases, and PKR 12,910,349 revenue in each file. The checks script verifies the totals and also verifies that landing-page and device sessions match traffic sessions on every single day.

This exact reconciliation is a property of how I generated the sample. A real GA4 export will not reconcile this cleanly, because GA4 samples, thresholds, and attributes in ways that make splits disagree slightly. Section 12 states what that means for a real order.

The full data dictionary, including known quirks, is in `data/README.md`. This section repeats the essentials so the document stands alone.

For a real client, I replace the three CSV files with their GA4 export in the same columns and skip the generator. Everything downstream runs the same way, apart from the hardcoded sample labels and expected check values that sections 10 and 12 name.

## 5. Architecture / pipeline

The pipeline has six small scripts. Each one does one job.

```text
src/generate_data.py ──▶ data/raw/daily_traffic_SAMPLE.csv
        (seed 20261113)   data/raw/landing_pages_SAMPLE.csv
                          data/raw/device_split_SAMPLE.csv
                                      │
                                      ▼
                          src/analyze.py ──▶ outputs/summary.json
                                      │      outputs/traffic_report.md
                                      │      data/processed/monthly_summary.csv
                                      │      data/processed/channel_summary.csv
                                      ▼
                          src/build_sqlite.py ──▶ data/processed/traffic.db
                                      │           (local only, not in repo)
                                      ▼
                          src/build_workbook.py ──▶ outputs/website_traffic_report_SAMPLE.xlsx
                                      │             (9 sheets, live formulas)
                                      ▼
                          src/build_report.py ──▶ outputs/monthly_revenue.png
                                      │           outputs/traffic_report.pdf
                                      ▼
                          src/checks.py ──▶ 142 pass/fail checks over all of it
```

**Step 1: generate.** `src/generate_data.py` writes the three SAMPLE CSV files and prints the row counts and totals. It is only needed to reproduce the sample. A real client's export takes its place.

**Step 2: analyse.** `src/analyze.py` reads the three CSV files and recomputes every figure the report needs: totals, overall conversion, average order value, the funnel and its step rates, the channel table, the monthly trend with month-on-month growth, landing pages, devices, the mobile uplift estimate, and weekend against weekday. It writes the JSON summary, the markdown findings report, and the two processed CSV files. It prints the headline as a quick sanity check.

**Step 3: load the database.** `src/build_sqlite.py` deletes any existing database file, creates the schema from `sql/schema.sql`, and loads the three CSV files into SQLite at `data/processed/traffic.db`. The database file is not in this repo. It is rebuildable, and `.gitignore` excludes it. Section 6 describes the schema.

**Step 4: build the workbook.** `src/build_workbook.py` reads the three CSV files and the JSON summary, and writes the 9-sheet workbook. The three data sheets hold values. The Dashboard, Channels, Landing Pages, Devices, and Funnel sheets hold live formulas over those values. The landing-page sheet order comes from the JSON summary, sorted by sessions. Section 8 describes each sheet.

**Step 5: build the PDF and chart.** `src/build_report.py` reads only `outputs/summary.json`. It draws the monthly revenue chart with matplotlib, saves it as a PNG file, and assembles the 2-page PDF with reportlab. Because it reads the JSON and nothing else, the PDF cannot disagree with the analysed numbers.

**Step 6: check.** `src/checks.py` recomputes the expected values from the raw CSV files and verifies the JSON, the processed CSV files, the SQL queries, the on-disk database, the workbook formulas, a LibreOffice recalculation of the workbook, and the PDF. It exits with a failure code if any check fails. Section 9 gives the details.

One design point runs through the build. Report text is assembled from computed values, not typed around them. The headline, the tables, and the figures inside the recommendations all come from variables the scripts calculated from the data. If the data changes, the report changes with it.

There are honest exceptions, and I name them here rather than bury them. The store name, the period text, the 184-day count, and some recommendation wording are written into the scripts for the sample. For example, the second recommendation names Social, Paid Search, and Email in the markdown report. That is true in the sample. On a real client's data I check the wording against their numbers before delivery. Section 12 repeats this.

## 6. Database design

The database is SQLite. The schema is in `sql/schema.sql`. The loader is `src/build_sqlite.py`. The database file itself, `data/processed/traffic.db`, is local only. It is not in this repo, because it rebuilds from the CSV files in one command. I checked the repo contents directly before writing this: `data/processed/` on GitHub holds only the two summary CSV files.

There are four tables: one dimension table and three fact tables, one per raw file.

**`dim_channel`** — one row per channel, 6 rows. Columns: `channel` as the primary key, `base_share`, and `avg_order_value_pkr`. I state plainly what these two numbers are: they are the generator's design parameters for the sample, the base session share and base order value each channel was generated with. They are not measured from the data. The measured channel figures live in the fact table and the summaries. On a real client's data this table would hold their channel list, and the two parameter columns would not carry the same meaning.

**`fact_daily_traffic`** — one row per date per channel, 1,104 rows. Columns: `traffic_id` as an autoincrement primary key, `traffic_date`, `month`, `channel` referencing `dim_channel`, then `sessions`, `users`, `product_views`, `add_to_cart`, `checkout_started`, `purchases`, and `revenue_pkr`. Every count column has a check that it is not negative. Five further checks enforce the funnel shape on every row: product views at or below sessions, add to cart at or below product views, checkout at or below add to cart, purchases at or below checkout, and users at or below sessions. A row that breaks the funnel cannot be inserted.

**`fact_landing_pages`** — one row per date per landing page, 1,472 rows. Columns: `landing_id` primary key, `traffic_date`, `month`, `landing_page`, `sessions`, `purchases`, `revenue_pkr`, with non-negative checks on the counts.

**`fact_device_split`** — one row per date per device, 552 rows. Columns: `device_id` primary key, `traffic_date`, `month`, `device`, `sessions`, `purchases`, `revenue_pkr`, with the same non-negative checks.

Four indexes support the report queries: date and channel on the traffic fact, month on the traffic fact, date and page on the landing fact, and date and device on the device fact.

The relationships are simple because the grain is simple. The three fact tables share dates and months, but they do not join to each other row by row. A channel row and a device row for the same day are two splits of the same day, not two halves of one record. The only declared relationship is `fact_daily_traffic.channel` referencing `dim_channel.channel`. The landing-page and device names are plain text on their fact rows. There are no dimension tables for pages or devices.

Two honest notes on enforcement. The schema declares the channel reference, but the loader does not switch on SQLite foreign-key enforcement, so the reference is documentation unless the reader enables it. The funnel checks, by contrast, are enforced on every insert. And there is no unique constraint on date and channel, date and page, or date and device. The one-row-per-pair grain is verified by the checks script instead of by the schema. Section 12 lists both points.

The database earns its place through the SQL in `sql/analysis_queries.sql`. Those 7 queries are the whole report written a second way, and the checks script runs them and compares the results against the Python recompute. Section 7 lists the queries.

## 7. Transformation & analysis logic

This section lists every calculation, so the logic can be checked against the CSV files. The same definitions are used in Python, in SQL, and in the workbook formulas. There is one definition of each rate, used everywhere.

### The core definitions

- **Conversion rate** = purchases / sessions. Used overall, per channel, per month, per landing page, per device, and per day type. The overall rate is 4,475 / 202,793 = 2.21%.
- **Average order value** = revenue / purchases. Overall it is PKR 12,910,349 / 4,475 = PKR 2,885, rounded to the nearest rupee. Per channel it is that channel's revenue over its purchases.
- **Share** = the part's sessions / total sessions. Used for channels, landing pages, and devices.
- **Step conversion** = the next funnel step / the step before it. Used for the four funnel steps.

Rates are aggregate rates: total purchases divided by total sessions for the group. They are not the mean of daily rates. I use the aggregate method because it weights each day by how much traffic it actually carried. A quiet day with a lucky rate should not count the same as the busiest day of the month. Percentages are rounded to 2 decimals for display. The underlying counts are exact integers, and the checks compare counts exactly and rates after rounding.

### Channels

Sessions, users, purchases, and revenue are summed per channel over the 184 days. Share, conversion rate, and average order value follow from those sums. The table is sorted by sessions, biggest first:

| Channel | Sessions | Share | Purchases | Conversion | Revenue (PKR) | AOV (PKR) |
|---|---|---|---|---|---|---|
| Organic Search | 64,911 | 32.01% | 1,628 | 2.51% | 4,648,671 | 2,855 |
| Social | 40,544 | 19.99% | 459 | 1.13% | 1,080,756 | 2,355 |
| Paid Search | 36,506 | 18.00% | 1,095 | 3.00% | 3,465,351 | 3,165 |
| Direct | 28,420 | 14.01% | 585 | 2.06% | 1,553,520 | 2,656 |
| Referral | 16,230 | 8.00% | 231 | 1.42% | 518,968 | 2,247 |
| Email | 16,182 | 7.98% | 477 | 2.95% | 1,643,083 | 3,445 |

Best and worst channel are picked by conversion rate: Paid Search best at 3.00%, Social worst at 1.13%. Email is close behind Paid Search at 2.95%, on the smallest base, 16,182 sessions, and with the highest order value, PKR 3,445. The channel shares sum to 100% within rounding, which the checks verify.

### The funnel

The five funnel counts are summed over all rows, and each step rate divides by the step before:

| Step | Count | Step conversion | Share of sessions |
|---|---|---|---|
| Sessions | 202,793 | — | 100.0% |
| Product views | 119,691 | 59.02% | 59.0% |
| Add to cart | 14,452 | 12.07% | 7.1% |
| Checkout started | 7,071 | 48.93% | 3.5% |
| Purchase | 4,475 | 63.29% | 2.21% |

The reading is direct. About 59 in every 100 sessions view a product. Only about 12 in every 100 viewers put anything in the basket. That view-to-cart step is the leak. Once a visitor starts checkout, 63.29% complete the purchase, so the checkout itself is not the main problem. Getting people to the basket is.

### Months

Sessions, users, purchases, and revenue are summed per month. Conversion rate follows. Month-on-month growth is this month's revenue against last month's revenue. May has no previous month, so its growth cell is blank in the CSV file and shown as a dash in the reports.

| Month | Sessions | Purchases | Revenue (PKR) | Conversion | MoM growth |
|---|---|---|---|---|---|
| 2026-05 | 32,139 | 701 | 2,029,953 | 2.18% | — |
| 2026-06 | 31,601 | 697 | 2,010,379 | 2.21% | −0.96% |
| 2026-07 | 33,440 | 738 | 2,142,270 | 2.21% | +6.56% |
| 2026-08 | 34,805 | 776 | 2,224,324 | 2.23% | +3.83% |
| 2026-09 | 34,393 | 757 | 2,176,363 | 2.20% | −2.16% |
| 2026-10 | 36,415 | 806 | 2,327,060 | 2.21% | +6.92% |

Best month is October 2026 at PKR 2,327,060. Worst month is June 2026 at PKR 2,010,379. June dips below May even though the generator grows traffic each month, because daily noise at this size can swamp one month of trend. The report shows the measured months, never the planted growth rate. Growth from May to October is (2,327,060 − 2,029,953) / 2,029,953 = 14.64%. Monthly conversion stays in a narrow band, 2.18% to 2.23%, so the revenue growth is traffic growth, not conversion improvement. The report's numbers show that; the recommendation list does not claim otherwise.

### Landing pages and devices

Landing pages and devices use the same sums and the same conversion definition, over their own split files:

| Landing page | Sessions | Share | Purchases | Conversion | Revenue (PKR) |
|---|---|---|---|---|---|
| `/` | 44,614 | 22.00% | 976 | 2.19% | 2,720,205 |
| `/mobile-phones` | 32,300 | 15.93% | 769 | 2.38% | 2,678,654 |
| `/sale` | 28,438 | 14.02% | 810 | 2.85% | 2,032,786 |
| `/fashion/men` | 24,423 | 12.04% | 440 | 1.80% | 1,165,181 |
| `/fashion/women` | 22,286 | 10.99% | 425 | 1.91% | 1,185,035 |
| `/home-kitchen` | 20,254 | 9.99% | 375 | 1.85% | 1,097,757 |
| `/beauty` | 16,189 | 7.98% | 345 | 2.13% | 818,352 |
| `/electronics` | 14,289 | 7.05% | 335 | 2.34% | 1,212,379 |

The home page takes the most sessions. `/sale` converts best at 2.85%. `/fashion/men` converts worst at 1.80%. The sale page converting best says price is a lever for this store, which is the reading the findings report gives.

| Device | Sessions | Share | Purchases | Conversion | Revenue (PKR) |
|---|---|---|---|---|---|
| Mobile | 140,130 | 69.10% | 2,845 | 2.03% | 7,701,685 |
| Desktop | 51,423 | 25.36% | 1,443 | 2.81% | 4,728,818 |
| Tablet | 11,240 | 5.54% | 187 | 1.66% | 479,846 |

### The mobile uplift estimate

The report puts a rupee figure on the mobile gap. The method matters, so I state it exactly. Extra purchases are mobile sessions times the desktop conversion rate, minus the purchases mobile already makes, using exact unrounded counts: 140,130 × 1,443 / 51,423 − 2,845 = 1,087 extra purchases, rounded. Those extra purchases are valued at the store-wide average order value, again exact and unrounded: the result is PKR 3,136,682.

Only the extra purchases are valued. The purchases mobile already makes are not re-priced. An earlier version of this calculation re-valued all mobile revenue and overstated the uplift. The code carries a comment explaining the correction, and the checks script pins the corrected figures: 1,087 extra purchases and PKR 3,136,682. The estimate is a sizing figure for a decision, not a promise. It assumes mobile traffic would convert at the desktop rate with no change in who visits or what they buy, which no checkout fix guarantees. The report words it as "roughly" and "would be worth", and section 12 repeats the caution.

### Weekend against weekday

Weekend means Friday, Saturday, and Sunday in this project. That is the local pattern the generator was built with, and the definition is stated wherever the figure appears. There are 80 weekend days and 104 weekdays in the 184 days, which sum to 184.

Weekend days average 1,209.9 sessions a day. Weekdays average 1,019.3. The lift is 1,209.9 / 1,019.3 − 1 = 18.7%. Weekend conversion is 2.23% against 2.18% on weekdays. Weekends carry more traffic and convert slightly better. A client reading this should time campaigns and stock checks to the Friday-to-Sunday window, not spread them evenly.

### The SQL, the second way

`sql/analysis_queries.sql` holds 7 queries. Each one recomputes a part of the report from the database:

- Q1: sessions by channel, with share, conversion rate, and revenue.
- Q2: monthly trend.
- Q3: the conversion funnel with step rates and overall conversion.
- Q4: landing pages by sessions.
- Q5: device split with share and conversion.
- Q6: weekend against weekday, using the same Friday-to-Sunday definition.
- Q7: reconciliation. The three fact tables must share the same session, purchase, and revenue totals.

The checks script loads the schema and CSV files into an in-memory database, splits the query file on its markers, runs all 7 queries, and compares the results against the Python recompute.

### The workbook formulas, the third way

The workbook computes the same totals with formulas. Dashboard KPIs are `SUM` formulas over the Data sheet, with conversion as purchases over sessions and order value as revenue over purchases. The monthly trend, Channels, Landing Pages, and Devices sheets use `SUMIFS` over their data sheets. The Funnel sheet uses `SUM` per step and divides each step by the one before. Best and worst month revenue use `MAXIFS` and `MINIFS`, written with the `_xlfn.` prefix so both Excel and LibreOffice calculate them. The plain form shows an error in LibreOffice. The Method sheet in the workbook explains this to the client.

### What I deliberately did not do

I did not add campaign-level, keyword, geography, new-versus-returning, or cohort analysis. The sample files have no such columns, so those sections would be invented. I did not compute return on ad spend, because there is no spend column. A channel can convert best and still lose money if its clicks cost too much. The report recommends moving budget toward the better-converting channels and states the conversion evidence. It does not claim a profit figure it cannot compute.

## 8. Outputs

The project produces these output files. All of them are in this repo on GitHub, except the two local-only items named at the end.

**`outputs/traffic_report.pdf`** — the client deliverable. Two pages, A4, 40,298 bytes in the repo copy. SAMPLE warning, headline, channel table, funnel table, monthly table, monthly revenue chart, landing-pages and devices paragraph, three recommendations, and a method note. I confirmed the page count from the file itself, and the checks script reads its text and confirms the headline figures are inside.

**`outputs/website_traffic_report_SAMPLE.xlsx`** — the working report, 127,188 bytes in the repo copy. Nine sheets in this order: Dashboard, Data, LandingData, DeviceData, Channels, Landing Pages, Devices, Funnel, Method. Dashboard holds 8 KPI formulas, the 6-month trend table with a total row, best and worst month cells, and a monthly revenue column chart. Data holds all 1,104 traffic rows, LandingData all 1,472 landing rows, DeviceData all 552 device rows, as values with frozen header rows. Channels, Landing Pages, Devices, and Funnel hold live formulas with total rows. Method explains how the report is built, the live formulas, the `MAXIFS` prefix, and how to re-verify.

**`outputs/traffic_report.md`** — the findings report in markdown, 80 lines. Headline, then seven numbered sections: channels, funnel, months, landing pages, devices, weekend against weekday, and the three recommendations. It closes with the method note that every number is recomputed by `src/analyze.py`.

**`outputs/summary.json`** — the machine-readable summary. Totals, funnel and rates, the channel array, best and worst channel, the month array, best and worst month, growth, the landing-page array, best and worst page, the device array, mobile extra purchases and uplift, and the weekend and weekday blocks with the lift. The PDF builder and the workbook builder both read it.

**`outputs/monthly_revenue.png`** — the monthly revenue bar chart on its own, 1200 × 480 pixels, 26,873 bytes. The same image is embedded in the PDF.

**`data/processed/monthly_summary.csv`** — 6 rows plus header: month, sessions, users, purchases, revenue, conversion rate, month-on-month growth. May's growth cell is blank.

**`data/processed/channel_summary.csv`** — 6 rows plus header: channel, sessions, users, purchases, revenue, share, conversion rate, average order value. Sorted by sessions, biggest first.

**Local only, not in the repo:** `data/processed/traffic.db`, the SQLite database, and `outputs/.recalc/website_traffic_report_SAMPLE.xlsx`, the LibreOffice-recalculated copy of the workbook that the checks script reads. Both are excluded by `.gitignore`. Both rebuild from the repo files: the database with `src/build_sqlite.py`, the recalculated copy with the LibreOffice command in section 10. I verified the repo contents on GitHub directly, folder by folder, before writing this list.

## 9. Data-quality checks

`src/checks.py` holds 142 checks. I ran it on the sample and all 142 pass. The expected values were computed from the generated data, not typed from the report. If the data changes, the checks fail loudly instead of silently disagreeing with the PDF.

The checks fall into seven groups.

**Raw files (55 checks).** Row counts: 1,104 traffic, 1,472 landing, 552 device. Date span 2026-05-01 to 2026-10-31, 184 distinct days, 6 distinct months. Exactly 6 channels, 8 landing pages, and 3 devices, with the expected names. Every date-and-channel, date-and-page, and date-and-device pair present exactly once. Funnel monotonicity on every row: views at or below sessions, cart at or below views, checkout at or below cart, purchases at or below checkout, users at or below sessions, and no negative counts. Then the headline recompute: 202,793 sessions, 150,351 users, 4,475 purchases, PKR 12,910,349 revenue, 2.21% conversion, PKR 2,885 order value. Channel shares sum to 100%. Paid Search best at 3.00%, Social worst at 1.13%, Organic Search revenue PKR 4,648,671, Email order value above Social. The four funnel counts and four step rates. Best month October at PKR 2,327,060, worst month June at PKR 2,010,379, growth 14.64%, monthly sessions and revenue summing to the totals. Weekend and weekday days summing to 184, and the 18.7% lift. Cross-file reconciliation: landing and device sessions, purchases, and revenue each equal the traffic totals, and sessions match on every single day. Home page biggest by sessions, `/sale` converting best at 2.85%, Mobile share 69.1%, Desktop converting better than Mobile.

**Summary JSON and processed CSV files (21 checks).** Every JSON headline matches the recompute: sessions, users, purchases, revenue, conversion, order value, funnel, best and worst month with their exact figures, best and worst channel, channel sessions, monthly sessions and revenue, weekend lift, and the corrected mobile figures, 1,087 extra purchases and PKR 3,136,682 uplift. The monthly CSV file has 6 rows, its revenue matches, and October's growth cell is present. The channel CSV file has 6 rows and its sessions match.

**SQL analysis (16 checks).** The query file holds exactly 7 queries. Q1 returns 6 channels with Organic Search first, and channel sessions and revenue match the recompute. Q2 returns 6 months with matching revenue. Q3 funnel sessions 202,793, purchases 4,475, overall conversion 2.21%. Q4 returns 8 pages with the home page first and matching sessions. Q5 returns 3 devices with Mobile first and matching sessions. Q6 weekend and weekday days sum to 184, with weekend sessions per day above weekday. Q7 confirms all three sources reconcile.

**On-disk database (3 checks).** `traffic.db` exists, holds 1,104 traffic rows, and its revenue sums to PKR 12,910,349. If the database file is missing, the first of these checks fails and the other two do not run. A fresh clone must build the database before the checks can pass in full. Section 10 says so in the steps.

**Workbook formulas (19 checks).** The 9 sheet names in the exact order. Data, LandingData, and DeviceData row counts including headers: 1,105, 1,473, and 553. The Data sessions column sums to 202,793 as stored values. Dashboard cells hold the expected formulas: the sessions `SUM`, conversion as `=B9/B5`, order value as `=B10/B9`, a monthly `SUMIFS`, and the `_xlfn.MAXIFS` and `_xlfn.MINIFS` best and worst month cells. The Dashboard has a chart. Channels, Landing Pages, and Devices hold `SUMIFS` formulas over the right data sheets, with `SUM` total rows. The Funnel holds its `SUM` and step-conversion formulas. The Method sheet mentions the `_xlfn.` prefix.

**LibreOffice recalculated values (23 checks).** These read the recalculated workbook copy and compare calculated values, not formulas: Dashboard sessions, purchases, revenue, conversion, order value, best and worst month revenue and month names, October revenue, monthly total revenue, Channels totals with Paid Search at about 3.00% and Social at about 1.13% and shares summing to 100%, Landing Pages and Devices totals, Funnel purchases and the 12.07% cart rate, and a full scan confirming no error values anywhere in the workbook. If the recalculated copy is missing, this whole group is skipped with a printed note, and the run reports fewer than 142 checks. That skip is visible in the output, never silent.

**PDF (5 checks).** The PDF exists, has exactly 2 pages, and its extracted text contains the total sessions, the total revenue, and the best channel name. These checks use the `pdfinfo` and `pdftotext` tools.

Beyond the script, I verified a few things by hand for this document. I rebuilt the whole project from a clean copy with no database and no recalculated workbook: generate, analyse, build the database, build the workbook, build the report, recalculate in LibreOffice, then check. All 142 checks passed there too. The regenerated CSV files, JSON, and markdown report were byte-identical to the repo copies, and the chart PNG file was byte-identical as well. The PDF and workbook came out the same content at slightly different bytes, which is normal for those formats, so I do not claim byte identity for them.

What the checks do not cover, I should state. They pin the SAMPLE's expected values. On a real client's export they will fail by design until the expected numbers are updated to that client's figures. They check the PDF's page count and three text strings, not its layout. They check that workbook formulas exist in the expected cells and that recalculated values match, which together prove the formulas calculate correctly on the sample. They cannot check the data against GA4, because there is no GA4 account behind a sample.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps reproduce the sample:

1. Clone the repo and move into its folder: `git clone https://github.com/mhkh-stock/p17-website-traffic-conversion-report` then `cd p17-website-traffic-conversion-report`.
2. Install the pinned dependencies: `pip install -r requirements.txt` (openpyxl 3.1.2, reportlab 5.0.1, matplotlib 3.8.4, verified with Python 3.12). The checks also use the `pdfinfo` and `pdftotext` tools for the PDF group.
3. Build everything from the committed sample data: `python3 src/analyze.py`, then `python3 src/build_sqlite.py`, then `python3 src/build_workbook.py`, then `python3 src/build_report.py`. The database step is not optional for a full check run, because the database file is not in the repo and the checks expect it. The workbook step needs `outputs/summary.json`, so analyse runs first. The report step reads the JSON, so it runs after analyse too.
4. Recalculate the workbook in LibreOffice so the value checks can run: `soffice --headless --calc --convert-to xlsx --outdir outputs/.recalc outputs/website_traffic_report_SAMPLE.xlsx`. Without this step the checks still run, but the 23 recalculated-value checks are skipped with a printed note.
5. Run the checks: `python3 src/checks.py`. Expect "142/142 checks passed". Then open `outputs/traffic_report.pdf`. The headline shows 202,793 sessions, PKR 12,910,349 revenue, and a 2.21% overall conversion rate.

One optional path, outside those five steps: to regenerate the SAMPLE data itself, run `python3 src/generate_data.py` before step 3. Seed 20261113 makes the three CSV files identical to the ones in the repo, and the script prints the totals as a quick sanity check.

For a real client, replace the three CSV files with their GA4 export in the same columns, skip the generator, and re-run steps 3 to 5. Three honest warnings belong with that. The store name, period text, and day count are written into `src/analyze.py` and `src/build_report.py` for the sample, so update them. The workbook builder has the 6 sample months, 6 channels, 8 pages, and 3 devices written into it, so a client with different months or channels needs those lists updated. And the expected values in `src/checks.py` are the sample's numbers, so the checks will fail on client data until they are updated. That failure is the reminder to update them, not a sign the report is wrong.

## 11. Results

These results describe the SAMPLE data. They show what the report surfaces. They are not claims about any real store, and the generator was shaped so these patterns could appear, as section 4 states openly.

**Organic Search brings the most, Paid Search converts the best.** Organic Search holds 64,911 sessions, 32.01% of traffic, and PKR 4,648,671 revenue, but converts at 2.51%. Paid Search converts at 3.00% on 36,506 sessions and earns PKR 3,465,351. Email converts at 2.95% with the highest order value, PKR 3,445, on the smallest base. Social is the problem channel: 40,544 sessions, 19.99% of all traffic, converting at 1.13% for PKR 1,080,756. It brings the second-most traffic and the least buying intent. That gap is the first budget decision, and it is recommendation 2.

**The leak is view to cart, not checkout.** 59.02% of sessions view a product. Only 12.07% of viewers add to cart. After that the funnel holds up: 48.93% of carts start checkout and 63.29% of checkouts complete. Money spent sending more traffic to product pages that lose 88 in every 100 viewers is money spent filling a leaking bucket. Fixing the product page, photos, price and delivery clarity, and a visible add-to-cart button, is recommendation 1 and comes before more ad spend.

**Revenue grew on traffic, not on conversion.** Revenue rose 14.64% from May to October, PKR 2,029,953 to PKR 2,327,060, with October the best month and June the worst at PKR 2,010,379. Monthly conversion barely moved, 2.18% to 2.23%. The store is not getting better at converting. It is getting more visits. That distinction matters, because traffic growth can stop while a conversion fix keeps paying.

**Mobile is most of the store and its weakest till.** Mobile is 140,130 sessions, 69.10% of traffic, converting at 2.03%. Desktop is 51,423 sessions converting at 2.81%. Tablet is small and weakest at 1.66%. If mobile converted at the desktop rate, the same traffic would produce about 1,087 extra purchases worth roughly PKR 3,136,682 at the store-wide order value. That is an estimate with stated assumptions, not a promise. It is still the biggest single number in the report, which is why mobile checkout is recommendation 3.

**Price moves people, and weekends carry the store.** The `/sale` page converts best at 2.85%, ahead of `/mobile-phones` at 2.38% and the home page at 2.19%, while `/fashion/men` trails at 1.80%. Weekend days, Friday to Sunday, average 1,209.9 sessions against 1,019.3 on weekdays, a lift of 18.7%, with slightly better conversion too. Campaigns, sale pushes, and stock checks belong in that Friday-to-Sunday window.

**The build held up.** All 142 checks pass. A clean rebuild reproduces the data files, the JSON, the markdown report, and the chart exactly, and the PDF and workbook in content. Python, SQL, and workbook formulas agree on every total they share.

If this were a real client's report, my reading would be: fix the product page first, move budget from Social toward Paid Search and Email while watching click costs, and rebuild mobile checkout as one page with local payment options up front. The next question would be what each channel costs per purchase, which traffic data alone cannot answer. I would not pretend it can.

## 12. Limitations & honest notes

I keep this section blunt. A client should know the edges before paying, not after.

- **SAMPLE data only.** CityStore.pk is fictional. The three files are generated, seed 20261113, with channel conversion differences, a weekend lift, monthly growth, and device strengths built into the generator. The findings show the method working. They are not evidence about any real store.
- **The splits reconcile too perfectly.** Landing-page and device figures are allocations of the same daily totals, so all three files agree to the rupee. A real GA4 export will not do this. On real data the reconciliation checks would need a tolerance, and small disagreements between splits would be normal, not a failure.
- **Users are summed, not distinct.** The 150,351 users figure adds daily per-channel counts. The same person on two days, or through two channels, is counted more than once. It must not be read as 150,351 different people.
- **No ad spend, so no profitability.** The data has no cost column. Paid Search converts best, but if its clicks are expensive it could still lose money. The budget recommendation rests on conversion evidence only. Cost per purchase needs the client's ad accounts joined to this data.
- **The mobile uplift is an estimate.** PKR 3,136,682 assumes mobile converts at the desktop rate with the same visitors and the same order value. Real mobile visitors differ from desktop visitors in intent. Treat the figure as the size of the prize, not a forecast.
- **Weekend means Friday to Sunday.** That definition is stated everywhere the lift appears, and the SQL uses the same definition. A client who reads weekend as Saturday and Sunday must not compare this 18.7% lift against a Saturday-Sunday figure.
- **Sample labels are written into the scripts.** The store name, period text, 184-day count, and sessions-per-day divisor sit in `src/analyze.py` and `src/build_report.py`. The workbook builder lists the 6 sample months, 6 channels, 8 pages, and 3 devices. Recommendation wording names the sample's channels. All of these need updating for a real client, and the checks will not catch a forgotten label.
- **Workbook formulas cover fixed ranges.** The formulas sum the data rows the builder wrote: rows 2 to 1,105 on Data, and the matching ranges on the other sheets. Pasting a longer export below those rows leaves the extra rows outside every total. A new period means re-running the builder, or extending the ranges by hand.
- **Checks pin the sample and need local files.** Expected values are the sample's numbers. A fresh clone must build the database first, or one check fails and two do not run. Without the LibreOffice recalculation, 23 checks skip with a printed note. The PDF checks need `pdfinfo` and `pdftotext` installed.
- **Database enforcement has edges.** The channel reference is declared but foreign-key enforcement is not switched on in the loader. There are no unique constraints on the date-and-dimension pairs; the checks script verifies that grain instead. The landing-page and device tables have no funnel checks, because their files carry no funnel columns. The `dim_channel` share and order-value columns are generator parameters, not measurements.
- **Daily aggregates only.** There is no visitor-level, session-level, campaign, keyword, geography, or product data. Questions about which campaign, which city, or which product cannot be answered from these files, and the report does not try.
- **Pinned chart library.** `requirements.txt` pins matplotlib 3.8.4, the oldest 3.x release with a Python 3.12 wheel. Older pins fail to install on Python 3.12. The pin is deliberate and the file says why.

None of these limits break the core promise. The owner learns where traffic comes from, what converts, where the funnel leaks, and what to fix first, with every number provable three ways. The limits mark where this project ends and a bigger engagement would begin.

## 13. File structure

Every file below is in this repo on GitHub, except the two local-only files marked as such. I checked the repo contents directly, folder by folder, before writing this list. The database and the recalculated workbook are local only, by design: both rebuild from the repo files, and `.gitignore` excludes them.

```text
p17-website-traffic-conversion-report/
├── README.md                  Project summary, headline numbers,
│                              and how to reproduce
├── DOCUMENTATION.md           This document
├── PACKAGE-NOTE.md            Service tiers and what is not included
├── LICENSE                    Licence file
├── requirements.txt           openpyxl, reportlab, matplotlib, pinned
├── .gitignore                 Python, database, and recalc rules
├── data/
│   ├── README.md              Data dictionary and known quirks
│   ├── raw/
│   │   ├── daily_traffic_SAMPLE.csv
│   │   │                      1,104 date × channel rows, full funnel
│   │   ├── landing_pages_SAMPLE.csv
│   │   │                      1,472 date × landing-page rows
│   │   └── device_split_SAMPLE.csv
│   │                          552 date × device rows
│   └── processed/
│       ├── monthly_summary.csv  6 monthly rows from analyze.py
│       ├── channel_summary.csv  6 channel rows from analyze.py
│       └── traffic.db         SQLite database (LOCAL ONLY,
│                              rebuildable, not in repo)
├── outputs/
│   ├── traffic_report.pdf     The deliverable: 2-page client report
│   ├── website_traffic_report_SAMPLE.xlsx
│   │                          9-sheet workbook, live formulas
│   ├── traffic_report.md      Findings report in markdown
│   ├── summary.json           Machine-readable summary
│   ├── monthly_revenue.png    Monthly revenue chart, standalone
│   └── .recalc/               LibreOffice recalculated workbook
│                              (LOCAL ONLY, not in repo)
├── sql/
│   ├── schema.sql             4 tables, funnel checks, 4 indexes
│   └── analysis_queries.sql   The whole report in 7 SQL queries
└── src/
    ├── generate_data.py       Writes the SAMPLE files, seed 20261113
    ├── analyze.py             Recomputes every figure, writes JSON,
    │                          markdown, and processed CSV files
    ├── build_sqlite.py        Loads the CSV files into SQLite
    ├── build_workbook.py      Builds the 9-sheet live-formula workbook
    ├── build_report.py        Builds the chart and the 2-page PDF
    └── checks.py              142 checks over data and outputs
```

How the files connect, in one line each:

- `generate_data.py` writes the three raw CSV files. Nothing else writes raw data.
- `analyze.py` reads the raw files and writes the JSON, the markdown report, and both processed CSV files.
- `build_sqlite.py` reads the raw files and the schema, and writes the local database.
- `build_workbook.py` reads the raw files and the JSON, and writes the workbook.
- `build_report.py` reads the JSON only, and writes the chart and the PDF.
- `checks.py` reads everything and writes nothing. It is the referee between the Python, the SQL, and the workbook.
- `README.md` is the short version of this document. I left it untouched when adding this file.

That is the whole project. Three traffic files in, one report out in three forms, one definition of conversion throughout, and a checks script keeping every number honest.
