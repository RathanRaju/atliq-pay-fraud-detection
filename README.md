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

The core idea: **Lakebase runs the app, the lakehouse learns, and each one feeds the other.** Postgres makes the split-second call on every payment. Delta tables hold the full history the model learns from. The model's verdicts flow back into Postgres, so the very next payment benefits from them.

## Live app

**[Open the Fraud Ops app](https://atliq-fraud-ops-v2-7474647661700501.aws.databricksapps.com/)**

The app runs on Databricks Apps, which can't be opened anonymously: the link works for anyone signed in to Databricks with whom the app has been shared, so ask for access if you'd like to try it.

![Fraud Ops overview: payments checked, blocked and sent for a face check in the last hour](docs/screenshots/overview.jpg)

### Have a go

1. **Start the traffic.** On **Demo**, press **Start**. About 5 payments a second begin flowing through the fraud check, and the Overview fills up.
2. **Stage an attack.** Press **Account takeover on Sneha**. An attacker signs in from a new phone, changes her email and starts moving money to mule accounts. About 20 seconds later the payments appear in the **Review queue**, blocked or sent for a face check, with the reasons.
3. **Ask the guard directly.** Under **Try a payment**, choose a sender, a receiver, an amount and *A brand-new phone*. Nothing is paid; the guard returns its decision, its reasons and how long it took. Anything over ₹5,000 from a brand-new phone gets at least a face check.
4. **Change a rule.** On **Rules**, raise or lower a limit, save, and try the same payment again. The very next decision uses the new value.
5. **Make the call.** In the **Review queue**, press **Reject** on a payment. The receiver is blocked at once, and the verdict becomes a training label on the next refresh.

## What gets a payment blocked

Every payment is checked by `risk.authorize_payment()` inside Postgres before any money moves, and gets one of three answers:

| Decision | Customer sees | Money |
|---|---|---|
| APPROVE | "Payment successful" | Moves now |
| STEP_UP | "Please verify it's you" (face check) | Moves only if they pass |
| DECLINE | "Payment declined" | Never leaves the account |

The checks run in order. A hard stop or a high-risk receiver ends the check at once; otherwise every signal that fires is added to the reasons shown to the analyst.

```mermaid
flowchart TD
    P([Payment request]) --> H{Customer frozen or<br/>receiver blocked?}
    H -->|yes| D[DECLINE]
    H -->|no| M{Receiver on the<br/>model's risk list?}
    M -->|high| D
    M -->|"medium, or not listed"| S{Live signals}
    S -->|"someone else's phone,<br/>new receiver"| D
    S -->|"any signal, or medium risk"| U[STEP_UP<br/>face check]
    S -->|none| A[APPROVE]
```

| Check | What triggers it | Outcome |
|---|---|---|
| Frozen customer | The customer's account has been frozen | DECLINE |
| Blocked receiver | The receiver is on the fraud team's blocklist (Reject or Block in the app) | DECLINE |
| Model: high risk | The receiver is rated `high` on the model's risk list | DECLINE |
| Model: watch list | The receiver is rated `medium` | STEP_UP |
| Velocity | **5** or more payments by the customer in the previous 10 minutes | STEP_UP |
| New phone | A phone first seen in the last **24 hours**, sending more than **₹5,000** | STEP_UP |
| Borrowed phone | A phone registered to another customer | DECLINE to a new receiver, otherwise STEP_UP |
| Late night | A transfer to a person between 12 and 5 AM IST, of more than **₹2,000**, to someone never paid before | STEP_UP |
| Amount spike | A transfer to a person of at least **₹5,000** and more than **10 times** the customer's usual amount, to someone new | STEP_UP |

Values in bold are the live app's current settings, and the Risk team can change them on the **Rules** page without a deploy. `lakebase.sql` starts the new-phone limit at ₹10,000, the late-night limit at ₹5,000 and the amount-spike floor at ₹10,000. The "usual amount" is the customer's average successful payment over the last 30 days, and that check needs at least 3 past payments. The late-night and amount-spike checks cover only transfers to people, unless **Also check payments to shops** is switched on.

![Rules page: the guard's limits, editable live](docs/screenshots/rules.jpg)

## Results

### Model

Measured on the most recent 7 days of payments, held out from training. These figures come from the MLflow run behind `atliq_gold.fraud_model` version 1, the `@champion`.

| Metric | Result |
|---|---|
| Frauds caught (recall) | **253 of 253, 100%** |
| Precision | **70.5%**: 253 of the 359 flagged payments were fraud |
| False alarms | 106 |
| Average precision (area under the precision-recall curve) | 0.996 |
| Training set | 345,248 payments, 12 features |
| Flag threshold | 0.94: the lowest score that keeps precision at 70% or above |

Precision sits right at 70% because the threshold is set there on purpose: it is the most sensitive setting that still keeps most flags genuine, and at that setting no fraud in the test week got through. A flag doesn't decline a payment by itself. Flagged payments go to the analyst review queue, payments to watch-listed receivers get a face check, and only receivers flagged repeatedly with high confidence are declined outright.

Fraud is a small fraction of all payments, so plain accuracy would look near-perfect even for a model that never flagged anything; recall, precision and false alarms are the numbers that matter here.

### Live operations

A snapshot of the Overview page during an hour of simulated traffic in December 2026:

| Metric | Value |
|---|---|
| Payments checked | 2,051 |
| Sent for a face check | 25 |
| Blocked | 5 |
| Money protected | ₹16,095 |
| Time to decide, 95th percentile | 3.1 ms, measured inside the database |
| Risky accounts served back from the lakehouse | 21 |

All figures come from the synthetic data described [below](#the-simulated-data), so they show the system working end to end rather than serving as a production benchmark.

---

## Highlights

- **A fraud check before money moves.** `risk.authorize_payment()` runs inside Postgres and answers APPROVE, STEP_UP (face check) or DECLINE, with its reasons in plain English. It times itself and logs every decision.
- **Hand-built change data capture.** An `updated_at` trigger and a watermark table copy only changed rows into bronze, so an edit to a customer arrives as a new version instead of overwriting history.
- **AI inside the pipeline.** `ai_classify` and `ai_extract` turn messy customer complaints (typos, Hinglish, email sign-offs) into columns, and those columns become a model feature.
- **An explainable model.** A logistic regression tracked in MLflow and registered in Unity Catalog as `@champion`. Every flag keeps its three strongest contributing features, and `ai_query` turns them into one readable sentence.
- **A closed feedback loop.** An analyst's Reject in the Fraud Ops app blocks the receiver at once, travels back through CDC, and becomes a training label that outranks the answer key on the next retrain.
- **Safe change through branching.** A draft rule is tried on a copy-on-write Lakebase branch and replayed over the last 24 hours before production ever sees it.

## Tech stack

| Layer | Tools |
|---|---|
| Operational database | Databricks Lakebase (managed Postgres), PL/pgSQL, psycopg 3 |
| Lakehouse | Unity Catalog, Delta Lake, serverless compute |
| Pipeline | Lakeflow Spark Declarative Pipelines: expectations, AUTO CDC, SCD Type 2 |
| AI | `ai_classify`, `ai_extract` and `ai_query` with Llama 3.3 70B on Databricks Model Serving |
| Machine learning | scikit-learn, MLflow tracking, Unity Catalog model registry |
| Serving back | Lakebase synced tables, with a direct-write fallback |
| App | Databricks Apps, Streamlit, Altair |
| Run and govern | Lakeflow Jobs, Unity Catalog masking functions and lineage, AI/BI Genie |

---

## How it works

### 1. The live database and the fraud guard (`lakebase.sql`, notebook 01)

Everything that lives in Postgres is in one file: the app tables (`users`, `devices`, `transactions`, `complaints`), the `risk` schema that the guard and the analysts use, and a `serving` schema that the lakehouse fills later.

Before sending money, the payments backend calls `risk.authorize_payment(customer, amount, receiver, phone)`. Its checks, their order and the outcomes are listed in [What gets a payment blocked](#what-gets-a-payment-blocked); it stops at the first hard answer and otherwise collects every reason that applies.

Every threshold is a row in `risk.rules`, so the Risk team changes it from the app and the next payment uses the new value, with no deploy. Every decision is written to `risk.payment_decisions` with its reasons and its own measured latency, which serves as both the audit log and an input to the lakehouse.

**Why Postgres for the decision and not Delta?** A payment needs one small read and one small write, thousands of times a second, answered in milliseconds. That is OLTP work. The lakehouse is built for the opposite job.

| | Lakebase (Postgres) | Lakehouse (Delta tables) |
|---|---|---|
| Stores data as | Rows | Columns (files) |
| Best at | One small read or write in milliseconds | Scanning millions of rows for analytics and AI |
| In this project | Runs the app and decides every payment | Learns from every payment and complaint |
| Typical question | "Sneha's payments in the last 10 minutes" | "Every account's senders over 30 days" |

### 2. Change data capture into bronze (notebook 02)

Re-copying the whole payments table every few minutes would be wasteful, so only changed rows move:

1. Every Postgres table carries `updated_at`, set on insert and bumped by a trigger on every update.
2. A `_watermarks` Delta table remembers the newest `updated_at` already copied for each table.
3. Each pass copies rows changed between the watermark and *now minus 10 seconds* (leaving rows still being written for the next pass), appends them to `atliq_bronze.<table>_changes` with an ingest time and batch id, then moves the watermark.

Bronze is append-only, so an update arrives as a second row. When the account-takeover scenario changes Sneha's email, bronze holds both versions: hers, then the attacker's.

Changes are read either through Lakebase registered in Unity Catalog (a plain Spark read) or straight from Postgres with psycopg, chosen in `config.py`. The same notebook runs as a single pass inside the scheduled Job, or loops every 30 seconds during a live session. Its last cell puts each live fraud payment's arrival time under CDC next to when a 2 AM nightly dump would have picked it up.

### 3. Silver, AI and gold features (`03_pipeline.py`)

One Lakeflow Declarative Pipeline file does three jobs.

**Silver: quality first.** After fixing what can be fixed (` success ` becomes `SUCCESS`), payments are checked against four named rules: `has_txn_id`, `positive_amount`, `not_in_future` and `known_status`. Rows that break a rule stay out of silver and land in `transactions_quarantine`, tagged with the rules they broke. AUTO CDC keeps the latest version of each payment, phone, guard decision and analyst review. Customers are stored as **SCD Type 2** on email, phone, city, KYC level and status, so the attacker's email change stays visible in `users_history` for good.

**AI in the pipeline.** `complaints_ai` is a streaming table, so each complaint is read, and sent to the LLM, exactly once:

- `ai_classify` picks one label: `account_takeover`, `phishing`, `service_issue` or `other`
- `ai_extract` pulls out the amount mentioned, how the customer was contacted, and what they shared

**Gold: features as plain numbers.**

| Table | One row per | Holds |
|---|---|---|
| `receiver_profile` | Customer, as a receiver of money | Distinct senders and money received in 7 days, account age, use of a phone shared by 3+ customers, fraud complaints naming them |
| `payment_features` | Payment, last 30 days | The 12 model inputs |
| `fraud_labels` | Payment | `is_fraud` and where the label came from: an analyst's verdict first, then the simulator's answer key |
| `daily_summary` | Day (India time) | Payments, money declined, fraud attempted and stopped, face checks, guard p95 latency, complaints by AI category |

The 12 features are each something a non-technical reader can follow:
`amount_log`, `times_usual_amount`, `payments_last_10m`, `is_new_payee`, `is_new_phone`, `is_someone_elses_phone`, `is_night`, `is_to_person`, `receiver_senders_7d`, `receiver_account_age_days`, `receiver_on_shared_phone` and `receiver_fraud_complaints`. The last one is the AI's output becoming a model input.

### 4. Model, plain-English reasons, and serving back (notebook 04)

- **Train like production.** Older payments train the model and the most recent 7 days test it. The model is `StandardScaler` plus `LogisticRegression(class_weight="balanced")`, simple enough that every weight can be read.
- **Choose the threshold deliberately.** A payment is flagged at the lowest score where at least 70% of flagged test payments are really fraud.
- **Track everything.** MLflow records the parameters, average precision, precision, recall, frauds caught, false alarms and a CSV of feature weights. The model is registered in Unity Catalog as `atliq_gold.fraud_model`, and scoring loads it by its `@champion` alias, the way a production consumer would.
- **Explain each flag.** Each feature's contribution is its scaled value times its weight. The three strongest positive contributions become plain facts, such as "first ever payment to this receiver" or "sent from a phone first used in the last 24 hours". `ai_query` then turns them into one sentence of at most 25 words. The prompt gives the LLM only those facts to work from. Up to 100 payments are explained per run.
- **Reduce it to what the guard can use.** The guard can't run the model on a payment that hasn't happened yet, but it can ask in a millisecond whether the model has already seen this receiver taking fraud money. `account_risk` keeps one row per receiving account flagged in the last 7 days. An account is `high` when its top score is at least 0.95 across two or more flagged payments, otherwise `medium`.
- **Serve back.** `account_risk` and `flagged_payments` are copied into the Postgres `serving` schema as Lakebase synced tables. The fallback writes them directly, replacing each table in a single transaction, so the guard never reads a half-filled table.

### 5. The Fraud Ops app (`app.py`)

A Streamlit app on Databricks Apps that reads and writes the same Lakebase database the payments run on, so a click changes the very next payment. It signs in as its own service principal, with grants scoped per schema: read-only on `serving`, read and write on `risk`.

| Page | What the analyst does |
|---|---|
| Overview | Payments checked, blocked and sent for face check in the last hour, money protected, the guard's p95 latency, flags per 5 minutes |
| Review queue | Flags from the guard and from the model in one queue, with the AI's sentence. Approve marks a payment genuine. Reject blocks the receiver and closes every open case paying them |
| Risky accounts | The model's risk list from the lakehouse: Block, Dismiss (the guard stops applying the model to that account) or Unblock |
| Rules | Edit the guard's thresholds. Saved values apply to the next payment |
| Demo | Drives the simulator: live traffic, an account takeover or phishing scam on demand, and a "try a payment" check against the guard |

Every page carries a footer naming the Lakebase tables it reads and writes.

<p>
  <img src="docs/screenshots/review-queue.jpg" alt="Review queue: flags from the guard and the model, with Approve and Reject" width="49%">
  <img src="docs/screenshots/risky-accounts.jpg" alt="Risky accounts: mule accounts from the model, each with an AI-written reason" width="49%">
</p>

### 6. The feedback loop

```mermaid
flowchart TD
    R([Analyst clicks Reject]) --> BL[("risk.payee_blocklist")]
    R --> CR[("risk.case_reviews")]
    BL -->|"next payment to that receiver"| X[DECLINE]
    CR -->|CDC| B["bronze: case_reviews_changes"]
    B --> S["silver.case_reviews"]
    S --> L["gold.fraud_labels<br/>label_source = analyst"]
    L -->|"Job retrains"| M["fraud_model @champion"]
    M -->|"synced table"| AR[("serving.account_risk")]
    AR -->|"guard reads it"| X
```

An analyst's verdict overrides the answer key in `fraud_labels`, and notebook 04 prints how many labels came from analysts on each run.

### 7. Run, govern, ask (notebook 05)

- **Masking.** `mask_upi` and `mask_phone` show real values only to members of the `pii_readers` group. Genie reads views (`fraud_cases`, `risky_accounts`) that use business-friendly column names and masked UPI IDs.
- **Lineage.** Unity Catalog traces `account_risk` back through scored payments, gold features, silver and bronze to the Postgres tables, with no extra code.
- **One Job.** `atliq-fraud-refresh` runs CDC, then the pipeline, then the model, AI and serving step, hourly on India time. Every run retrains on the newest labels, including analysts' clicks. The notebook creates or updates the Job through the Databricks SDK, so it can be rebuilt at any time.
- **Genie.** A space over `daily_summary`, `fraud_cases` and `risky_accounts`, with instructions that pin down business terms. "Fraud stopped" means fraud the guard declined, not every declined payment, and "this week" means the last 7 days in India time. The answer to the CFO's question, *"How much fraud did we stop this week?"*, is cross-checked against a SQL query in the notebook.

### 8. Lakebase branching (notebook 06)

Lakebase storage is copy-on-write, so a branch is a full copy of the database that costs nothing until it changes.

| Scenario | How a branch helps |
|---|---|
| "Will this stricter rule bother genuine customers?" | Branch production, change the rule on the branch, and run `risk.replay_rules(24)`: it re-evaluates the last 24 hours of payments under the new rules and grades them against the answer key. Production never sees the draft |
| "What did this account look like before the takeover?" | Branch from a point in time just before the email changed |
| `UPDATE users SET status = 'blocked'` run without a `WHERE` | Branch from before the mistake, then copy back only the `status` values that differ, in one transaction, keeping every payment made since |

`risk.replay_reasons()` breaks the same replay down by rule, showing which reasons catch fraud and which mostly fire on genuine customers.

---

## The simulated data

Real payment data isn't available, so `simulator.py` builds a realistic AtliQ Pay. With a fixed seed it produces the same world every time:

- 30,000 customers across 20 Indian cities, 1,500 shops in 12 categories, and close to half a million payments over 30 days, shaped by time of day and each customer's own spending level
- a mule ring of young, minimum-KYC accounts, plus a few shared "farm" phones the ring logs in from
- three fraud patterns: **account takeover** (new phone, email changed, rapid transfers to mules), **phishing** (a victim tricked into paying a mule) and **mule cash-out** (stolen money moved on from farm phones)
- complaints written the way customers write them: typos, Hinglish, all lowercase, email sign-offs and call-centre notes
- deliberate data-quality faults: negative amounts, future timestamps, badly cased statuses, and payments that sync late from offline phones

The answer key lives in `sim.fraud_truth`. The guard never reads it; it is used only to grade the model and the rule replays. A live streamer sends about 5 payments a second, starts a fraud incident roughly every two minutes, and calls the guard on every payment. A STEP_UP becomes a face check that genuine customers usually pass and fraudsters usually fail, so the guard's decisions change what actually gets written.

---

## Working within Databricks Free Edition

The whole build runs on the free tier, which shaped several choices:

- **Serverless only, with a daily compute quota.** The Job is created paused, and live traffic runs only when it's needed.
- **CDC built by hand.** A trigger, a watermark and about 40 lines of PySpark, instead of a managed sync.
- **One Lakebase project.** Production plus short-lived branches covers rule testing, forensics and recovery.
- **Switches in `config.py`.** `CDC_SOURCE` chooses between reading through Unity Catalog and querying Postgres directly. `SERVE_MODE` chooses between synced tables and direct writes.

## Repository layout

| File | Purpose |
|---|---|
| `config.py` | Every catalog, schema, table, endpoint and model name, plus the Postgres connection helper. Nothing is hard-coded anywhere else |
| `lakebase.sql` | Everything inside Postgres: app tables, CDC triggers, the fraud guard, review tables, rule replay |
| `simulator.py` | The synthetic AtliQ Pay: history, live traffic and fraud incidents |
| `01_lakebase_app_database.py` | Builds the Postgres side, loads history, exercises the guard, grants the app's role |
| `02_cdc_to_bronze.py` | Watermark CDC from Postgres into bronze; CDC compared with a nightly dump |
| `03_pipeline.py` | Declarative pipeline: silver with quality rules and SCD Type 2, AI on complaints, gold features |
| `04_model_ai_and_serving.py` | Training and registration with MLflow, scoring, `ai_query` reasons, serving back to Postgres |
| `05_govern_and_genie.py` | Masking functions, Genie views, the scheduled Job |
| `06_lakebase_superpowers.py` | Branch-based rule testing, point-in-time forensics, recovery from a bad update |
| `app.py`, `app.yaml`, `requirements.txt` | The Fraud Ops app on Databricks Apps |
| `docs/screenshots/` | Screenshots of the live app used in this README |

## What's next

- **Score the payment itself.** Put the model behind a low-latency serving endpoint so the guard can score the payment in front of it, not only look up the receiver.
- **Challenger models.** Train a gradient-boosted model alongside the logistic regression, compare the two in MLflow, and promote the winner by moving the `@champion` alias.
- **Graph features for mule rings.** Fan-in and fan-out between accounts and shared phones, to spot a ring before stolen money lands.
- **Monitoring.** Track feature drift and the guard's decision mix over time, and alert when the share of face checks jumps.
- **Managed sync.** Swap the hand-built CDC for Lakebase's managed change feed where the workspace supports it.
