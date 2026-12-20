# AtliQ Pay: Real-Time UPI Fraud Detection on Databricks (Free Edition)

AtliQ Pay is a fictional Indian UPI payments app. Fraud is climbing, and the fraud team only sees yesterday's data.
This project catches fraud **while it happens**, explains every flag in plain English, and lets analysts act on it.

```
  Phone app ──► LAKEBASE (Postgres) ─────────────────────────────────────────────────┐
  (simulator)   app tables + fraud guard: APPROVE / FACE CHECK / BLOCK in ~1 ms        │
                  │  ▲                                    ▲                         │
          CDC     │  │ serve back (synced tables)         │ analysts click          │
     (notebook 02)▼  │ (notebook 04)                      │ (Fraud Ops app)         │
  LAKEHOUSE   bronze ─► silver + AI ─► gold features ─► model (MLflow) ─► ai_query reasons
              (02)       (03)           (03)             (04)              (04)
                                          └──► Genie: "How much fraud did we stop this week?" (05)
```

---

## Files (the whole project)

| File | What it is | Talking point |
|---|---|---|
| `config.py` | **Every** name and setting, in one place | Centralized config |
| `lakebase.sql` | Everything inside Postgres: app tables, fraud guard, review tables | Lakebase |
| `simulator.py` | Fake AtliQ Pay: 30 days of history + live payments + fraud | (helper, no need to read) |
| `01_lakebase_app_database.py` | Create the Postgres side, load data, watch the guard decide | Lakebase |
| `02_cdc_to_bronze.py` | Copy only changed rows to bronze; CDC vs nightly dump | CDC |
| `03_pipeline.py` | Silver (quality), AI on complaints, gold features | Lakehouse, AI in the pipeline, Gold features |
| `04_model_ai_and_serving.py` | Model + MLflow, `ai_query` reasons, serve back to Lakebase | Fraud model, AI Query, Lakebase serving |
| `05_govern_and_genie.py` | Masking, lineage, the Job, Genie setup | Run and govern, Genie |
| `06_lakebase_superpowers.py` | Branch, time travel, undo a bad UPDATE | Lakebase |
| `app.py` + `app.yaml` + `requirements.txt` | The Fraud Ops app (Databricks App) | Fraud Ops app |

---

## Setup (about 90 minutes the first time)

| # | Where | Do | Check |
|---|---|---|---|
| 1 | Browser | Sign up for **Databricks Free Edition** | You see a `workspace` catalog |
| 2 | Workspace | **Create > Git folder** with this repo (or Import the zip) | You see the files above |
| 3 | Left menu **Lakebase** | **Create project** `atliq-pay` (defaults: autoscaling, scale to zero) | Branch `production`, database `databricks_postgres` |
| 4 | `config.py` | Paste **Host** (project > Connect) and **endpoint name** (production > Computes > copy resource name) | |
| 5 | Notebook **01** | Run steps 1 to 3 (serverless). Step 4 is for the demo | ~470,000 payments; the guard answers in ~1 ms |
| 6 | Catalog > **+ > Create catalog** | Type *Lakebase Postgres*, project `atliq-pay`, database `databricks_postgres`, name `atliq_pay_db` | `SELECT count(*) FROM atliq_pay_db.public.transactions` works. If not: `CDC_SOURCE = "psycopg"` in config |
| 7 | Notebook **02** | Run all | `transactions: 470,xxx` first time, a small number after |
| 8 | **Jobs & Pipelines > Create > ETL pipeline** | Name `atliq-fraud-pipeline`. Source: `03_pipeline.py`. **Root folder: the project folder**. Catalog `workspace`, schema `atliq_silver`. Run | Graph: silver, AI, gold tables |
| 9 | Notebook **04** | Run all | Model registered as `@champion`; `flagged_payments` has AI reasons |
| 10 | Catalog Explorer | For `atliq_gold.account_risk` and `atliq_gold.flagged_payments`: **Create > Synced table** into `atliq_pay_db` / schema `serving`, same name, primary key `payee_vpa` / `txn_id`, mode **Snapshot** | In Postgres: `SELECT count(*) FROM serving.account_risk`. If synced tables fail: `SERVE_MODE = "direct_write"`, rerun notebook 04 |
| 11 | **Compute > Apps > Create > Custom** | Name `atliq-fraud-ops`. Add resource: the Lakebase project (Can connect). Deploy from the **project folder** | App URL opens |
| 12 | Notebook **01**, last cell | Grants the app's service principal access to Postgres (rerun after step 10) | App shows the Overview |
| 13 | Notebook **05** | Run all, then create the Genie space as the notebook says | Genie answers the CFO question |

Stop the live traffic and pause the Job when you finish (Free Edition has a daily compute quota).

---

## Video walkthrough guide

### Chapter map

| Chapter | Show | Say (in one breath) |
|---|---|---|
| **Cold open** | App > Demo > *Account takeover on Sneha*, then Review queue | "A hacker just took over Sneha's account. In 1 millisecond the payment was stopped, and here's why, in plain English." |
| **Story** | (slides) | AtliQ Pay, the Head of Risk, yesterday's data is too late |
| **Architecture** | The diagram above | "Lakebase runs the app. The lakehouse learns. They feed each other." |
| **Config** | `config.py` | "Every name lives here. Nothing to hunt for." |
| **Lakebase** | Notebook 01 + `lakebase.sql` | See *Lakebase, explained* below |
| **CDC** | Notebook 02 | "Only what changed. Sneha's email shows up twice: real, then the attacker's." |
| **Silver + AI** | `03_pipeline.py` + `complaints_ai` | "Bad rows go to quarantine. AI turns a messy complaint into columns." |
| **Gold features** | `payment_features`, `receiver_profile` | "Features are simple numbers that describe behaviour." |
| **Model + MLflow** | Notebook 04 steps 1 to 3 + Experiment UI | "A simple model, every run recorded, registered in Unity Catalog." |
| **AI Query** | Notebook 04 step 4 | "An LLM writes one sentence per flag, from facts we give it." |
| **Serve back** | Notebook 04 steps 5 to 6 + synced tables | "The model's opinion is now in Postgres. The next payment checks it in 1 ms." |
| **Fraud Ops app** | All 5 pages | "Every click writes to Lakebase and becomes a training label." |
| **Run and govern** | Notebook 05 + Job + Lineage | "Masking, lineage, one scheduled Job that retrains on new labels." |
| **Ask** | Genie | "How much fraud did we stop this week?" |
| **Lakebase superpowers** | Notebook 06 | Branch, time travel, undo |
| **Wrap** | Overview page | Stakeholder review, repo, what to build next |

### Lakebase, explained (the special focus)

**What it is:** a fully managed Postgres database inside Databricks. It's serverless (it scales up when busy and sleeps when idle), and it can branch.

**How it differs from lakehouse storage:**

| | Lakebase (Postgres) | Lakehouse (Delta tables) |
|---|---|---|
| Stores data as | Rows | Columns (files) |
| Best at | One small read or write in milliseconds, thousands of times a second | Scanning millions of rows for analytics and AI |
| In this project | Runs the app and decides every payment | Learns from all payments and complaints |
| Example query | "Sneha's payments in the last 10 minutes" | "Every account's senders over 30 days" |

**The 5 jobs Lakebase does here:**

| # | Role | Where to show it |
|---|---|---|
| 1 | **Source database**: the app's users, phones, payments and complaints | Notebook 01, step 2 |
| 2 | **Decision engine**: `risk.authorize_payment()` checks a payment before money moves (~1 ms) | Notebook 01, step 3; app Demo > *Try a payment* |
| 3 | **Serving layer**: the model's risk list comes back as a synced table and the guard reads it | Notebook 04, step 6; Demo: pay a mule before and after |
| 4 | **App database**: reviews, blocklist and rules live here, and flow back to the lakehouse by CDC | App Review queue; every page's "Lakebase · reads / writes" footer |
| 5 | **Safety net**: branch to test rules, time travel, undo mistakes | Notebook 06 |

### The other talking points in one line each

| Topic | One-line explanation | Where |
|---|---|---|
| **Lakehouse** | One place for all history, cleaned in layers (bronze raw, silver clean, gold ready to use) | Notebooks 02 to 05 |
| **CDC** | Copy only rows whose `updated_at` moved past the last watermark; append, never overwrite | Notebook 02 |
| **AI in the pipeline** | `ai_classify` + `ai_extract` read each complaint once and turn text into columns; those columns become a model feature | `03_pipeline.py` |
| **Gold features** | Plain numbers per payment: new receiver? new phone? how many people paid the receiver this week? | `03_pipeline.py` |
| **Fraud model + MLflow** | Logistic regression; MLflow records settings, scores and weights; registered as `@champion` and loaded by name | Notebook 04 |
| **AI Query** | `ai_query()` calls an LLM from SQL to write one plain-English reason per flagged payment | Notebook 04 |
| **Fraud Ops app** | Reads and writes Lakebase: Approve / Reject, Block / Dismiss, change rules, live demo | `app.py` |
| **Run and govern** | One Job (CDC → pipeline → model), masking functions, automatic lineage | Notebook 05 |
| **Genie** | Ask questions in plain English over the gold tables | Notebook 05 |

### The five moments

| Moment | How to show it |
|---|---|
| 1. Payment flagged with a plain-English reason | Demo page > *Account takeover on Sneha* > Review queue |
| 2. Nightly dump vs CDC | Notebook 02, last cell: minutes with CDC vs hours with a dump |
| 3. The complaint that labels itself | Demo > *Phishing scam on Krishna* > CDC + pipeline > `atliq_silver.complaints_ai` |
| 4. The analyst's click becomes a label | Review queue > Reject > CDC + pipeline > `atliq_gold.fraud_labels WHERE label_source = 'analyst'` > notebook 04 prints "labels from analysts" |
| 5. The CFO question | Genie: *"How much fraud did we stop this week?"* |

Tested locally against the simulated data: the guard decides in about 1 ms; the model caught all 170 frauds in the 7-day test set with 85% precision; with the risk list served back, a 24-hour replay declines every known fraud.

---

## Free Edition notes

| If this doesn't work on your workspace | Do this |
|---|---|
| Registering Lakebase in Unity Catalog | `CDC_SOURCE = "psycopg"` in `config.py` |
| Synced tables | `SERVE_MODE = "direct_write"` in `config.py`, rerun notebook 04 |
| `ai_classify` / `ai_extract` | Use `ai_query(LLM_ENDPOINT, ...)` with a short prompt in `03_pipeline.py` |
| The LLM endpoint name | Pick any chat model under **Serving**, put it in `LLM_ENDPOINT` |
| Branches from a past time (notebook 06) | Show scene A only, and explain B and C with `atliq_silver.users_history` (SCD 2) |

| Problem | Fix |
|---|---|
| `password authentication failed` | `ENDPOINT_NAME` must be the endpoint **resource name**, not the host. Tokens last 1 hour: rerun |
| `No module named config` in the pipeline | Pipeline settings > Root folder = the project folder |
| App says "Lakebase isn't set up yet" | Run notebook 01, then its last cell (grants) |
| Review queue has no AI reasons | Run notebook 04 and sync `flagged_payments` |
