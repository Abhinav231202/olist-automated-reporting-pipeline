# Automated E-Commerce Reporting Pipeline (Python + SQL)

New monthly data files arrive → Python cleans and validates them → they load incrementally into a SQL database →
39 data-quality checks and 10 KPI queries run → an Excel report with charts and plain-English headlines is built.
It runs on a schedule, every morning, with no manual steps.

- **Data:** the real, public [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
  (about 100,000 orders, 9 tables, 1.55 million rows, 2016–2018).
- **Scenario:** one I designed. The monthly file feed and the data issues it contains are **simulated** from that dataset
  to behave like a production feed (see [Honesty notes](#honesty-notes)).
- **Headline result:** a new month of data (about 26,000 rows) goes from file to finished report in **15.5 seconds**,
  versus an estimated 3 hours by hand. Re-running adds **0 rows**. A broken file is rolled back and set aside while the run carries on.

---

## 1. The business problem

An operations team builds its monthly performance report by hand in Excel: download the new order, payment and review
files, clean them, paste them into a master sheet, recalculate the KPIs and rebuild the charts. In this scenario that takes
about 3 hours a month (my estimate), depends on one person, and lets errors through: duplicated rows, inconsistent
status values, broken dates.

The report has to answer five questions for an operations manager:
1. How is revenue trending month over month?
2. Which product categories and states drive sales?
3. Are deliveries late, and where?
4. Does late delivery hurt review scores?
5. Do customers come back?

The goal: automate the whole process end to end, make it safe to re-run, and make it **prove** its own data quality
every time it runs.

---

## 2. Architecture

```
 data/incoming/                 Python (pandas)                      SQLite (db/olist.db)
 ┌──────────────────┐   ┌──────────────────────────────┐   ┌──────────────────────────────────────┐
 │ orders_YYYY_MM   │   │ clean.py                     │   │ star schema: 4 dimension tables,     │
 │ order_items_...  │──▶│  standardize text → parse    │──▶│ 4 fact tables, 3 pipeline tables     │
 │ payments_...     │   │  dates → dedupe → flag       │   │                                      │
 │ reviews_...      │   │ load.py                      │   │ views.sql   fan-out-safe base views   │
 └──────────────────┘   │  skip months already loaded, │   │ kpis.sql    10 KPI views (CTEs +      │
         │              │  1 transaction per month     │   │             window functions)        │
         │              └──────────────────────────────┘   │ checks.sql  39 data-quality checks   │
         ▼                             │                   │ triggers.sql audit trigger            │
 data/archive/  (loaded)               │                   └──────────────────────────────────────┘
 data/failed/   (rolled back)          │                                    │
                                       ▼                                    ▼
                         checks.py: run 39 checks,             report.py: reports/ops_report_YYYY-MM-DD.xlsx
                         store results in dq_results,          Summary sentences · 4 charts · 10 KPI sheets ·
                         any ERROR → stop before report        Definitions · Data Quality
                                       ▲                                    ▲
                                       └──────── run_pipeline.py ───────────┘
                                   lock → load → checks → report → summary + exit code
                                                        ▲
                                     Windows Task Scheduler, daily 07:00 (run_pipeline.bat)
```

### Data model

![Database schema: orders at the centre, joined to customers, order items, payments, reviews, products and sellers](docs/schema_diagram.png)

`orders` is the hub. `order_items`, `payments` and `reviews` hang off it; `customers`, `products` and `sellers` are dimensions;
`geolocation` is a soft join on zip code (278 customer zips have no location, so it isn't a foreign key). Three pipeline tables
(`load_log`, `dq_results`, `order_status_audit`) record what was loaded, what the checks found and what changed.

---

## 3. What the pipeline does, step by step

| # | Step | Script | What happens |
|---|---|---|---|
| 0 | Simulate the feed (one-off) | `src/make_batches.py` | Splits the 4 fact tables into monthly files. Injects documented mess with a fixed seed (about 1% duplicate rows, status casing variants, malformed dates, blank strings), and logs every injection to an answer key. Months with fewer than 100 orders are excluded and logged. The last 3 full months are held back for a live demo. |
| 1 | Lock | `src/run_pipeline.py` | Creates a lock file atomically, so two runs can never overlap. A stale lock is detected by age. |
| 2 | Load reference data (once) | `src/load.py` | Customers, products, sellers, and the 1,000,163-row geolocation file, streamed in 100,000-row chunks and reduced to 19,015 zip codes. |
| 3 | Clean each new month | `src/clean.py` | Ordered cleaning: trim and standardize text, turn hidden blanks into real nulls, parse dates strictly, remove exact duplicates, then duplicates by business key. Real problems (for example orders picked up before they were purchased) are **flagged, not deleted**. |
| 4 | Load incrementally | `src/load.py` | Skips any month already in `load_log`. Each month loads in **one transaction**: if any table fails, the whole month rolls back and its files move to `data/failed/`; the other months still load. Loaded files move to `data/archive/`. |
| 5 | Data-quality checks | `src/checks.py`, `sql/checks.sql` | 39 SQL checks, results stored per run with the change since the previous run. Any failed **ERROR** check stops the pipeline before the report. |
| 6 | KPIs | `sql/kpis.sql` | 10 KPI views: monthly revenue and growth (`LAG`, with a guard for missing months), running total, 3-month moving average, top categories by state (`DENSE_RANK`), late delivery by state, repeat customers, cohort retention, category share (Pareto), top sellers, second-highest order per customer. Every KPI has a written definition. |
| 7 | Report | `src/report.py` | Reads the KPI views (so the report can never disagree with the SQL) and writes a 14-sheet Excel workbook with generated headlines, 4 charts, the KPI tables, definitions and the latest data-quality results. |
| 8 | Summary | `src/run_pipeline.py` | Writes a summary block to a daily log and returns an exit code: 0 = success, 1 = a month failed, an ERROR check failed or a step crashed. Task Scheduler shows it as *Last Run Result*. |

---

## 4. How to run it

### Setup
Requires Python 3.11+ (built and tested on 3.13, Windows 11).

```bash
git clone https://github.com/Abhinav231202/olist-automated-reporting-pipeline.git
cd olist-automated-reporting-pipeline
pip install -r requirements.txt          # pandas, matplotlib, openpyxl, schedule
```

Download the dataset from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and put the 9 CSV files in
`data/raw/`. Data, the database, logs and reports are not in the repository (see `.gitignore`).

### Run
```bash
python src/make_batches.py               # one-off: build the simulated monthly feed in data/incoming + data/holdback
python src/run_pipeline.py               # load new months → 39 checks → report
```

The report appears in `reports/ops_report_YYYY-MM-DD.xlsx`; the run log in `logs/pipeline_YYYYMMDD.log`.
All paths are relative to the project folder (`pathlib`), so it runs from any location.

| Flag | What it does |
|---|---|
| `--dry-run` | Shows which months would load and what would run. Opens the database **read-only**, so nothing can change. |
| `--skip-report` | Load and checks only. |
| `--skip-checks` | Testing only: builds the report without a new check run (logged as a warning). |
| `--db PATH` | Runs against another database file, for example a copy used to test failure paths. |

### Tests
```bash
python tests/test_clean.py               # cleaning catches every planted issue (reconciled against the answer key)
python tests/test_db_objects.py          # views reconcile with base tables; trigger works
python tests/test_kpis.py                # each KPI matches an independent query (28 checks)
```
Each test exits with code 1 on failure, so it can run in automation.

### Schedule it (Windows Task Scheduler)
1. Edit the python.exe path in `run_pipeline.bat` to match your machine (`where python`; use the real interpreter, not the
   `WindowsApps` Store alias).
2. Task Scheduler → *Create Task*: trigger **daily 07:00**; action **`run_pipeline.bat`**; *Start in* = the project folder;
   *If the task is already running: do not start a new instance*. On a laptop, untick *Start only if on AC power* and tick
   *Run as soon as possible after a scheduled start is missed* (safe, because the pipeline is idempotent).
3. Test it: `schtasks /run /tn "Olist Pipeline"`, then `schtasks /query /tn "Olist Pipeline" /v /fo list` → *Last Run Result* 0.

On macOS or Linux the equivalent is a cron line: `0 7 * * * cd /path/to/project && python src/run_pipeline.py`.
`src/scheduler.py` (the `schedule` library) is an in-process alternative for testing; the OS scheduler is the one to rely on,
because it survives restarts and needs no open terminal.

---

## 5. Sample output

The report's **Summary** sheet, exactly as generated after loading June 2018:

> **Monthly Operations Report**
> Scope: 19 months of orders, Oct 2016 to Jun 2018 (Nov 2016, Dec 2016 not in the loaded data). 85,549 valid orders, R$ 11,767,133 revenue in total.
>
> 1. Revenue in Jun 2018 was R$ 863,266 from 6,145 orders, down 13.1% vs May 2018 (R$ 992,872).
> 2. The strongest month was Nov 2017 with R$ 1,003,862 (+52.1% vs the month before).
> 3. 7.1% of delivered orders arrived late (5,903 of 83,427). The worst state was AL: 22.6% late (81 of 358 deliveries).
> 4. Late deliveries hurt customer satisfaction: late orders scored 2.21 out of 5 on average, vs 4.28 for on-time orders (2.07 stars lower).
> 5. 3.0% of customers (2,502 of 82,763) ordered more than once, so most customers buy only once.
> 6. The top category was Watches gifts (R$ 1,029,696, 8.8% of revenue); 18 of 74 categories make up 80% of revenue.
>
> Data checks: 39 run, 0 critical problems; 13 known data issues are tracked (see Data Quality).

Every sentence is generated from the KPI views on each run; none is typed by hand. Revenue = product price, excluding
shipping (freight); including shipping would make it 16.4% higher.

![Monthly revenue line chart from Oct 2016 to Jun 2018, with a grey "not loaded" band for Nov–Dec 2016 and month-over-month bars below](docs/01_revenue_trend.png)

*Missing months show as a grey "not loaded" band, never as a drop to zero, and the month after a gap gets no growth figure.*

![Horizontal bar chart of late-delivery rate by state: AL highest at 22.6%, 16 of 27 states above the national 7.1%](docs/03_late_rate_by_state.png)

*Each state label shows its number of deliveries, so a high rate on a small base is visible as such.*

A plain-English findings memo for an operations manager is in [`reports/findings_memo.md`](reports/findings_memo.md).

---

## 6. Data-quality approach

**Three layers of proof:**
1. **An answer key for cleaning.** Every planted issue is logged when the feed is generated, so the cleaning test checks
   "found exactly what was planted", not just "ran without errors". Result: **100% of planted issues caught in all 21 months**.
2. **Reconciliation between stages.** Cleaned rows = rows recorded in `load_log` = rows in each table; revenue in the views
   matches the base tables to the cent.
3. **39 SQL checks on every run**, stored in `dq_results` with the change versus the previous run.

**ERROR vs WARNING:**

| Severity | Count | Meaning | Examples | What the pipeline does |
|---|---|---|---|---|
| **ERROR** | 14 | Structural: if it fails, every number could be wrong | orphan rows (e.g. an item whose order doesn't exist: 6 checks) and duplicate primary keys (8 checks) | **Stops before the report** and exits with code 1. The previous report stays untouched. |
| **WARNING** | 25 | Known business-data issues to track, not block | payment total ≠ item total (beyond R$ 1), orders paid but with no items, "delivered" with no delivery date, pickup recorded before purchase | Logs them, shows them on the report's Data Quality sheet with the change since the last run, and continues. |

Current state: **0 ERROR failures; 13 WARNINGs**, each one explained. Two design choices behind them:
- **Tolerance, not equality, for money.** On the first 18 months, comparing payment and item totals with `=` flagged 16,089 orders,
  mostly floating-point noise; a R$ 0.01 tolerance flagged 319, and R$ 1 left 216 worth investigating.
- **Flag, don't delete.** Orders picked up before they were purchased (166 in the raw data) stay in the data with a flag. Revenue KPIs keep them;
  delivery-time KPIs exclude them.

---

## 7. Key results (all measured)

| What | Result |
|---|---|
| End-to-end runtime, new month | **15.5 s** (load 2.0 · checks 0.9 · report 12.5), triggered by Task Scheduler |
| Daily run, no new files | ~13 s · stop on a failed ERROR check: 0.8 s |
| Manual process it replaces | ~3 hours a month (estimate) → 15.5 s, about 700× faster, plus 39 checks nobody does by hand |
| First full load | 18 months, 72 files, 335,683 fact rows in 23.1 s, 0 failures |
| Large file | geolocation 1,000,163 → 19,015 rows in 100k-row chunks, 4.7 s, ~30 MB memory instead of ~300 MB |
| Cleaning accuracy | 100% of planted issues caught (duplicates, status variants, malformed dates, hidden blanks), 21/21 months |
| Join bug avoided | a naive orders × items × payments join overstated revenue by **4.7% (R$ 599,485)**; the views aggregate first and reconcile to the cent |

**Live demo (June 2018, through the real scheduler):**
- Moved 4 files into `data/incoming` and triggered the scheduled task: **+25,805 rows** (6,167 orders, 7,078 items, 6,419 payments,
  6,141 reviews), each matching the raw file minus the injected duplicates. Last Run Result **0**.
- The report updated by itself to lead with June: **R$ 863,266, −13.1% vs May**, explained as orders −10.1% and average order value −3.3%.
  Total revenue rose by **exactly** June's revenue (R$ 863,265.53).
- One data-quality warning was predicted from the raw file before the run (+46 rows) and moved by exactly +46.

**Idempotency (safe to re-run):**
- Re-run with nothing new: **0 rows**. The same 4 files sent again: skipped via `load_log`, **0 rows**.
- With `load_log` wiped, primary keys still blocked every duplicate: 0 rows.
- A forced failure after 800 orders of a month had been inserted: rolled back to **0**, and the next month still loaded.

**Bad files:** two deliberately broken fake months (one with a missing column, one with a foreign-key error after 5 orders were inserted)
→ **0 rows kept**, 8 files moved to `data/failed/`, checks and report still ran, exit code 1 so the scheduler flags it.

---

## 8. Project structure

```
├── run_pipeline.bat          what Task Scheduler runs (sets folder + python.exe, passes the exit code back)
├── requirements.txt
├── src/
│   ├── make_batches.py       one-off: simulated monthly feed + documented mess (answer key)
│   ├── explore.py            profiling report (nulls, duplicates, types, ranges)
│   ├── clean.py              ordered cleaning: standardize → parse → dedupe → flag
│   ├── db.py                 connection, schema creation, applies views / KPIs / trigger
│   ├── load.py               incremental, transactional loader + chunked geolocation load
│   ├── checks.py             runs sql/checks.sql, stores results, decides stop / continue
│   ├── report.py             Excel report: Summary, charts, KPI sheets, Definitions, Data Quality
│   ├── run_pipeline.py       orchestrator: lock → load → checks → report → summary + exit code
│   └── scheduler.py          in-process alternative to Task Scheduler (schedule library)
├── sql/
│   ├── schema.sql            11 tables, keys, foreign keys, indexes
│   ├── views.sql             fan-out-safe base views (one row per order / per item)
│   ├── kpis.sql              10 KPI views with written definitions
│   ├── checks.sql            39 data-quality checks (ERROR / WARNING)
│   ├── triggers.sql          audit trigger on order status changes
│   └── practice_*.sql        SQL practice questions and tested solutions on this database
├── tests/                    test_clean.py · test_db_objects.py · test_kpis.py
├── docs/                     schema diagram + sample charts
├── reports/findings_memo.md  one-page findings for an operations manager
└── data/ db/ logs/ reports/  created at run time (not in the repository)
    data/raw → incoming → archive (loaded) / failed (rolled back); holdback = demo months
```

---

## 9. Tech stack

- **Python 3.13:** pandas (cleaning, chunked reads), sqlite3, matplotlib (charts), openpyxl (Excel), logging, argparse, pathlib
- **SQL (SQLite):** star schema, foreign keys, indexes, CTEs, window functions (`LAG`, `DENSE_RANK`, `ROW_NUMBER`, `NTILE`, `CUME_DIST`, running totals, moving averages), views, a trigger, anti-joins for checks
- **Automation:** Windows Task Scheduler (cron equivalent documented), exit codes, lock file, daily logs
- **Tooling:** Git/GitHub. Built with Claude Code as an AI pair programmer (see below).

---

## 10. Limitations and next steps

**Limitations (known and documented):**
- **Simulated feed.** Monthly files and their data issues are generated from a static dataset. Reviews are batched by the
  order's month; a real feed would deliver them later, by review date.
- **Inserts only.** The loader ignores changes to orders it has already loaded (for example a status update). A real feed needs an upsert, which would also fire the audit trigger.
- **Money is stored as floating point** (SQLite has no exact decimal type). Amounts are rounded in every query; PostgreSQL would use `NUMERIC`.
- **Runs on a laptop.** The scheduled task needs the machine on and the user logged in. A missed 07:00 run is caught up later, but in practice
  one catch-up run was killed when its console window was closed (Last Run Result 0xC000013A), and runs were missed while the laptop was off.
  A server with a service account (no window) and failure alerts would fix both.
- **No alerting.** A failed run shows as *Last Run Result 1* and in the log, so someone has to look.
- **13 WARNINGs fire every run.** Fine at this scale, but in production that's alert fatigue.

**Next steps:**
1. Move to PostgreSQL and run under a service account on a server.
2. Email or Teams alert on exit code 1, and alert on a *change* in a warning rather than its presence.
3. Upsert on orders so status changes are picked up.
4. Move orchestration to Airflow or Prefect for retries, run history and backfills (the steps already have clean boundaries and exit codes).
5. Add the cleaning statistics (duplicates removed, dates fixed) to the run summary.
6. Build an interactive dashboard (Power BI) on top of the KPI views.

---

## Honesty notes

- **Real:** the data (Olist, public on Kaggle), the code, and every number in this README, measured on this pipeline.
- **Simulated:** the business scenario and stakeholder, the monthly file delivery, and the injected data issues (generated with a fixed
  seed and logged, so cleaning can be tested against a known answer). The ~3-hour manual baseline is an estimate.
- **AI-assisted:** built with Claude Code (Anthropic's coding assistant) as a pair programmer. It drafted most of the Python and SQL;
  I directed the design and the key decisions, reviewed every change, and verified the results independently by re-running tests,
  checking row counts and reconciling totals. I practiced the SQL myself on this database (30+ tested practice queries in `sql/practice_*`).
