# 1-Day Hackathon Full-Stack Plan: “Time to Order” Forecasting + Sales Alerts

## 0) Problem statement (what you are building)
Build a full-stack application that:
1. Ingests historical order events + CRM/email engagement signals.
2. Trains a lightweight time-series + tabular model to predict **"time to next order"** for each account/customer.
3. Surfaces an **alert queue** to sales reps: “This account is likely to order in X days” or “This account is overdue”.
4. Lets reps mark alerts as acted on / snoozed.

---

## 1) Scope for a 1-day hackathon (keep this strict)
### In scope
- Batch pipeline (not streaming) that runs every 30–60 minutes.
- One primary model (baseline + simple boosted trees/regression).
- Dashboard with alert list + account drill-down.
- Demo-ready synthetic or sampled data.

### Out of scope
- Real-time event bus (Kafka, etc.).
- Complex MLOps (model registry, canary rollout).
- Enterprise SSO/roles beyond simple rep identity.

---

## 2) Suggested tech stack (fastest path)
- **Frontend**: Next.js + TypeScript + Tailwind.
- **Backend API**: FastAPI (Python).
- **ML/feature pipeline**: pandas + scikit-learn + XGBoost/LightGBM (or only scikit-learn).
- **Database**: PostgreSQL.
- **Queue/Scheduler**: cron/APScheduler (simple).
- **ORM**: SQLModel or SQLAlchemy.
- **Charts**: Recharts.
- **Deployment**: Docker Compose locally; optional Render/Railway/Fly.

Alternative (single-language): Node + Python microservice for model inference.

---

## 3) High-level architecture
1. **Data ingest job** pulls:
   - Orders table: account_id, order_date, amount, product.
   - CRM interactions: calls, meetings, stage changes.
   - Email events: open, click, reply counts over windows.
2. **Feature job** creates per-account feature rows (daily snapshot).
3. **Training job** learns target = days until next order.
4. **Inference job** scores all active accounts and writes predictions.
5. **Alert engine** converts predictions into actionable alerts.
6. **Frontend** reads alerts and account timelines from API.

---

## 4) Data model (minimal schema)
Use these tables:

### `accounts`
- id (pk)
- name
- segment
- owner_rep_id

### `orders`
- id (pk)
- account_id (fk)
- order_date (date)
- order_value (float)

### `crm_events`
- id (pk)
- account_id (fk)
- event_type (call|meeting|opportunity_update)
- event_date (timestamp)
- metadata (jsonb)

### `email_events`
- id (pk)
- account_id (fk)
- event_type (sent|open|click|reply)
- event_date (timestamp)
- campaign_id

### `account_features_daily`
- account_id
- as_of_date
- days_since_last_order
- avg_order_gap_3
- avg_order_gap_6
- order_count_90d
- crm_touch_30d
- email_open_rate_30d
- email_reply_count_30d
- pipeline_stage_encoded
- target_days_to_next_order (nullable in inference mode)

### `predictions`
- id (pk)
- account_id
- as_of_date
- predicted_days_to_order
- confidence_score
- model_version

### `alerts`
- id (pk)
- account_id
- rep_id
- alert_type (upcoming|overdue|high_risk)
- message
- priority
- status (new|acknowledged|snoozed|done)
- created_at

---

## 5) Feature engineering strategy (hackathon-safe)
For each account on date D:
- **Recency features**: days_since_last_order, days_since_last_crm_touch.
- **Frequency features**: order_count_30d/90d, crm_touch_30d, emails_sent/open/click/reply_30d.
- **Trend features**: 30d vs previous 30d deltas (engagement trend).
- **Seasonality proxy**: month, week_of_year.
- **Account priors**: average historical reorder interval, std dev of interval.

Target creation:
- For each historical snapshot date, compute days until the next actual order.
- Drop rows where no future order exists (or cap with censoring logic for advanced version).

---

## 6) Modeling approach (simple and robust)
### Baseline (must have)
- Predict with median historical reorder interval per account segment.

### Main model
- Regression model: RandomForestRegressor / XGBoostRegressor.
- Train/validation split by time (not random):
  - Train: old dates
  - Validate: recent dates

### Metrics to show in demo
- MAE (days)
- % predictions within ±7 days
- Precision@K for top alert accounts likely to order soon

### Confidence score (quick hack)
- Use model ensemble variance or normalized absolute error from validation bucket.
- Convert to 0–1 confidence for UI badge.

---

## 7) Alert logic (business rules)
After scoring each account:
1. **Upcoming order alert**: predicted_days_to_order <= 7.
2. **Overdue alert**: days_since_last_order > historical_avg_gap + threshold.
3. **High-risk churn-ish alert**: predicted_days_to_order high + engagement dropping.

Priority formula example:
`priority = w1*(1/predicted_days_to_order) + w2*order_value_potential + w3*engagement_signal`

Generate one top alert per account per day to avoid noise.

---

## 8) API design (FastAPI)
### Auth (hackathon)
- `POST /auth/mock-login` (returns rep token)

### Alerts
- `GET /alerts?rep_id=...&status=new`
- `PATCH /alerts/{id}` (acknowledge/snooze/done)

### Accounts
- `GET /accounts/{id}/timeline` (orders + crm + email + prediction)
- `GET /accounts/{id}/prediction`

### Admin / jobs
- `POST /jobs/run-feature-pipeline`
- `POST /jobs/run-training`
- `POST /jobs/run-inference`

---

## 9) Frontend pages
1. **Rep Dashboard**
   - KPI cards: New alerts, due today, avg predicted days.
   - Alert table with filters: priority/status/type.
   - Actions: acknowledge, snooze, mark done.

2. **Account Detail Page**
   - Timeline chart: past orders + predicted next order marker.
   - Engagement widgets: CRM touches, email opens/replies.
   - Recommendation panel: suggested outreach action.

3. **Model Performance Page** (optional but impressive)
   - MAE trend, calibration chart, top features.

---

## 10) 1-day execution plan (hour-by-hour)
### Hour 0–1: Setup
- Create mono-repo structure:
  - `/backend`
  - `/frontend`
  - `/ml`
  - `docker-compose.yml`
- Spin up Postgres + backend skeleton + frontend skeleton.

### Hour 1–3: Data + backend core
- Create DB schema + seed script with synthetic accounts/orders/events.
- Implement `/alerts` and `/accounts/{id}/timeline` read APIs.

### Hour 3–5: ML pipeline
- Build feature generation notebook/script.
- Train baseline + main regression model.
- Save model artifact (`joblib`) and inference script.

### Hour 5–7: Alert engine
- Implement inference job writing to `predictions`.
- Implement rule-based alert generation writing to `alerts`.

### Hour 7–9: Frontend dashboard
- Alerts table with statuses and action buttons.
- Account detail charts + predicted order date display.

### Hour 9–10: Integrate + polish
- Hook UI to real API.
- Add loading/error states.
- Add seed reset button/script for demo.

### Hour 10–11: QA + demo script
- Test end-to-end flow:
  1. Run inference job
  2. See alerts appear
  3. Open account detail
  4. Update alert status

### Hour 11–12: Presentation prep
- Prepare architecture slide.
- Prepare “before/after” business value slide.
- Record backup demo video.

---

## 11) Folder structure template
```text
pharma-hackathon-sample/
  backend/
    app/
      main.py
      api/
      models/
      services/
      jobs/
  ml/
    train.py
    features.py
    infer.py
    artifacts/
  frontend/
    src/
      app/
      components/
      lib/
  scripts/
    seed_data.py
  docker-compose.yml
  README.md
```

---

## 12) Pseudocode for pipeline
```python
# features.py
for account in accounts:
    history = load_order_history(account)
    crm = load_crm_events(account)
    email = load_email_events(account)

    row = {
      "days_since_last_order": ...,
      "avg_order_gap_3": ...,
      "crm_touch_30d": ...,
      "email_reply_count_30d": ...,
      "target_days_to_next_order": ...
    }
    save_feature_row(row)
```

```python
# infer.py
features = load_latest_features()
preds = model.predict(features)
for account_id, yhat in preds:
    save_prediction(account_id, yhat)
    generate_alert_if_needed(account_id, yhat)
```

---

## 13) Demo narrative (what judges care about)
- “We predict when each account is likely to reorder.”
- “We combine transaction behavior + CRM + email intent signals.”
- “Instead of static CRM reminders, reps get prioritized, explainable alerts.”
- “Outcome: better timing, higher conversion, less missed revenue.”

---

## 14) Stretch goals if time remains
- LLM-generated personalized outreach suggestion per alert.
- SHAP-based feature explanation on account page.
- Slack/Teams notification integration.
- Retraining trigger when performance drifts.

---

## 15) Risks and hackathon mitigations
- **Sparse/noisy CRM data** → use fallbacks and segment-level priors.
- **Data leakage** → strict time-based split and feature cutoff at as_of_date.
- **Too many alerts** → cap per rep/day and deduplicate account alerts.
- **Model instability** → keep baseline model as fail-safe.

---

## 16) Definition of done (for submission)
- End-to-end run from seed data -> features -> model -> predictions -> alerts -> UI.
- Rep can view/act on alerts and inspect account timeline.
- README includes setup + architecture + metrics.
- 3-minute demo script runs without manual DB edits.
