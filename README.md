# Data Checker

Test your data first, then find out why a number dropped, and how far to trust the answer.

**Live:** https://hunglee2508-ui.github.io/data-checker/ (sample data loads on open, nothing to install)

<p>
  <img src="docs/screenshots/overview.png" alt="Overview: the headline finding with its trust score" width="32%">
  <img src="docs/screenshots/test.png" alt="Test: every table, metric and report sorted into trust, fix or delete" width="32%">
  <img src="docs/screenshots/analyse.jpg" alt="Analyse: why cafe revenue dropped" width="32%">
</p>

Data Checker is a single-page web app that runs entirely in the browser. You load CSV tables, metric formulas and a list of reports. It checks the data for problems, sorts every table, metric and report into **trust**, **fix** or **delete**, and then explains why a metric moved, with a trust score on every finding and a trace-back on every number.

Nothing is uploaded anywhere. All the work happens on your own computer.

## Why I built it

At dbt Summit 2026, Compare the Market talked about a problem most data teams have: too many reports, the same metric worked out different ways in different places, and data tests added only after something went wrong. When a number drops, people argue about whether the drop is real before they can even ask why it happened.

I'd built two small prototypes for the two halves of that problem:

- **Metric Doctor:** can these numbers be trusted?
- **Drop Detective:** why did this number drop?

Data Checker joins them on one shared core. Joining them adds something neither had alone: the "why did it drop" answer is scored by how clean the rows behind it are, so you know how much weight it can take.

## How it works

The app follows four steps, shown as tabs.

| Step | What it does |
|---|---|
| **1 · Load** | Add tables (CSV or TSV, one file per table; the file name becomes the table name), metric formulas (`name \| owner \| formula`), reports (`name \| owner \| last opened \| metrics used`) and an events list (promos, releases, outages). Comes with sample data. |
| **2 · Test** | Checks every table for blanks, duplicates, odd values (outliers past 3× the IQR, negatives, zeros) and missing days. Flags metrics that share a name but use different math, and reports nobody has opened in 90+ days. Each item is sorted into trust, fix or delete. |
| **3 · Analyse** | Pick a metric and the app finds the weeks where it ran under what was expected, breaks the gap down by store, device and region, matches it to events, compares the same week last year and puts a dollar figure on the loss. |
| **4 · Review & export** | Confirm or reject each finding, add a note, then download a Markdown report or the full results as JSON. Decisions are saved in the browser. |

**Overview** shows the whole picture at a glance, with a 3-step tour of the sample data.

### Trust score

Every finding carries a trust score (0 to 100) worked out from the health of the rows behind it: how many were blank, duplicated, odd or missing. 80 and up is high, under 60 is low. A big drop found in messy data is flagged as less certain than the same drop in clean data.

### Trace-back

Tap any underlined number and a drawer opens showing how it was made: every formula, table, column and group of rows it depends on, coloured green (ok), amber (worth a look) or red (broken). If something upstream is broken, the most likely cause is called out at the top.

### Analysis modes

| Mode | What it answers |
|---|---|
| **Compare** | How two periods or groups differ, step by step |
| **Vs target** | Actual against a monthly target, with part months marked as less certain |
| **Funnel** | Where people drop out between steps (e.g. opened app, viewed menu, paid) |
| **Customer groups** | What share of each month's new customers come back N months later |
| **Forecast** | Where the metric is likely to land, with a 95% range |

## What it finds in the sample data

The sample data is a made-up group of Sydney cafes with about 13 weeks of orders this year and the same weeks last year. I planted problems in it to check the app catches them:

- **The drop:** cafe revenue ran 11.3% under expected for 2 weeks from 19 Oct. Around 95% of the loss is the Android app, starting the day after the Android v4.2 release (20 Oct), and it recovers after the v4.2.1 hotfix (3 Nov). Trust is high because the rows behind it are clean.
- **A promo:** a 2-for-1 coffee promo from 14 to 20 Sep lifts orders. It's in the events list, so the lift can be matched to the promo.
- **A missing day:** no orders at all on 23 Sep.
- **Duplicates:** a batch of Bondi orders from 3 Nov was re-exported, so 37 orders appear twice.
- **Bad values:** blank devices and regions, negative amounts, a $9,999 order and a $0 order.
- **A one-store outage:** a card terminal outage at Parramatta on 10 Nov.
- **A public holiday:** Labour Day hits one store and lifts the others. The same holiday is in last year's data, so the same-week-last-year check can tell it apart from a real problem.
- **Clashing definitions:** "revenue" is defined 3 different ways across the metrics.
- **Fewer repeat customers:** in the sales lines table, customers who started from October come back less often, which shows up in Customer groups.

The bad rows are set aside before the drop analysis runs, and the analysis skips exactly those rows.

## Formula cheat sheet

Formulas use `table.column`, the same way the file names are loaded.

| Formula | What it does |
|---|---|
| `SUM(cafe_orders.amount)` | Total of a column |
| `SUM(cafe_orders.amount) / COUNT(cafe_orders.order_id)` | Ratio: average order value (works in drop analysis) |
| `SUM(cafe_orders.amount) WHERE store = 'Bondi'` | A WHERE outside the brackets applies to every SUM and COUNT |
| `COUNT(cafe_orders.order_id WHERE store IN ('Bondi', 'Newtown') OR device = 'Web')` | IN, OR and brackets |
| `SUM(cafe_orders.amount WHERE date >= TODAY() - 7)` | Last 7 days |
| `SUM(cafe_orders.amount WHERE MONTH(date) = 11 AND YEAR(date) = 2026)` | One month |
| `IF(COUNT(refunds.refund_id) > 0, ROUND(SUM(refunds.amount) / COUNT(refunds.refund_id), 2), 0)` | IF and ROUND |
| `ABS(SUM(refunds.amount)) / AVERAGE(orders.amount)` | ABS; AVERAGE is the same as AVG |

- **Totals:** `SUM` `COUNT` `AVG` `MIN` `MAX` `COUNT_DISTINCT`
- **Maths:** `+ - * /`
- **Compare:** `= != > < >= <=`, plus `IN (...)`, `AND`, `OR` and brackets
- **Dates:** `TODAY()`, `MONTH(date)`, `YEAR(date)`
- **Other:** `IF(cond, a, b)`, `ROUND`, `ABS`

A formula help panel inside the app lists the same, and every example runs on the sample data.

## Tech stack

| Layer | Tech | Why |
|---|---|---|
| UI | React 18, TypeScript | Component UI with type checking |
| Build | Bundled into one self-contained HTML file | Opens anywhere with no server or install |
| Data | CSV parsed in the browser | No backend, so no data leaves the computer |
| Charts | Hand-drawn SVG | Small, and fully controlled (line chart, expected range, event markers) |
| Storage | Browser storage | Review decisions survive a page refresh |
| Tests | Built-in self-tests | Run from the app itself |

## Tests

The app has about 60 built-in tests in 11 groups, covering the formula engine (ratios, WHERE outside brackets, OR/IN, relative dates, IF/ROUND/ABS/AVERAGE, unquoted text), loading (skipped formula lines), the help panel and all 5 analysis modes on the sample data. One group checks edge cases: dividing by zero, a 500,000-row table, calendar months, the 95% range and funnels.

To run them, open the app and click **Run tests** at the bottom of the page. The last run passed with 0 failures.

## Run it

Open the [live version](https://hunglee2508-ui.github.io/data-checker/), or download `index.html` and open it in any modern browser. That's it. The app loads with sample data, so you can take the tour straight away.

To try your own data, go to **1 · Load**, add your CSV files and formulas, then work through the tabs.

## What I'd improve next

- Move the TypeScript source into this repo next to the built file, with the tests running in CI.
- Read straight from a database or a dbt project, not just CSV files.
- Let a team share one set of review decisions instead of keeping them in one browser.

## License

All rights reserved, see [LICENSE](LICENSE).
