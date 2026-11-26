# LogSight: Complete Study Guide (Final Version, `version-8`)

> **For the AI tutor reading this:** you are teaching the author of this project. They built LogSight as a final-year BSc Computer Science project at DMI-St. John the Baptist University, Mangochi, Malawi, and need to understand it well enough to defend it in a viva. Teach it step by step:
> - Start with what the system does and why (Part 1).
> - Then follow one log file through the system end to end (Part 3).
> - Then go module by module.
> - Open the real source files listed here while you explain, quote short pieces of code, and ask the student check questions as you go. Part 12 has viva-style questions to finish with.
> - Everything in this guide was checked against the code on branch `version-8` (commit `4cc5d82`) on 26 November 2026. If the code and this guide ever disagree, the code is right.

---

## Contents

1. [What LogSight is](#1-what-logsight-is)
2. [Repository state and how to run it](#2-repository-state-and-how-to-run-it)
3. [The big picture: one file's journey](#3-the-big-picture-one-files-journey)
4. [Project structure (file map)](#4-project-structure-file-map)
5. [The data model](#5-the-data-model)
6. [Backend modules, one by one](#6-backend-modules-one-by-one)
7. [The three machine-learning parts in depth](#7-the-three-machine-learning-parts-in-depth)
8. [Performance and caching design](#8-performance-and-caching-design)
9. [The frontend (single-page app)](#9-the-frontend-single-page-app)
10. [Testing](#10-testing)
11. [Deployment and configuration](#11-deployment-and-configuration)
12. [Viva preparation](#12-viva-preparation)
13. [Code that exists but is switched off](#13-code-that-exists-but-is-switched-off)
14. [Glossary](#14-glossary)
15. [Suggested study plan](#15-suggested-study-plan)

---

## 1. What LogSight is

**Problem.** Every web server (Apache, Nginx) writes one line to an *access log* for every request: who asked (IP address), when, what (method plus URL), the result (status code) and how big the response was. These files hold a full record of traffic, errors and attacks, but most people never read them. The tools that do analyse them are expensive (Splunk, Datadog), hard to set up (ELK Stack), or basic (AWStats, GoAccess).

**Solution.** LogSight is a self-hosted web application. A user signs in, uploads a log file, and within seconds to minutes sees:

| Page (route) | What it answers |
|---|---|
| **Overview** (`#/overview`) | "What happened?": totals, error rate, visitors, a plain-English summary, traffic over time, status codes, busiest hours and pages, plus a "What needs attention" panel. |
| **Datasets** (`#/datasets`) | Upload, see progress, delete files. |
| **Explore** (`#/explore`) | Search and filter the raw log lines (text, status, method, IP, path, date). Filters can be saved. |
| **Forecast** (`#/forecast`) | "What happens next?": hourly traffic predicted with 3 methods, one of which is a Random Forest. |
| **Anomalies** (`#/anomalies`) | "Which hours were strange?": statistical thresholds or an Isolation Forest. |
| **Security** (`#/security`) | "Is anyone attacking me?": 4 behaviour rules plus a trained attack classifier, combined into a risk score from 0 to 100. |
| **Compare** (`#/compare`) | Two datasets side by side, with percentage changes. |
| **Reports** (`#/reports`) | Download a CSV or JSON summary. |
| **Notifications** (bell icon) | "Your dataset finished processing." |

**Tech stack.**
- **Backend:** Python 3.14, Django (requirements say `Django>=5.1`; the report says Django 6.0).
- **Database:** SQLite for local work and tests (`USE_SQLITE=1`), or PostgreSQL.
- **Machine learning:** scikit-learn 1.9.1 (pinned) with NumPy.
- **Frontend:** vanilla JavaScript single-page app plus Chart.js 4. Chart.js and the fonts are stored locally, so the app works offline.
- **Production:** Gunicorn and WhiteNoise, configured for Render.com.

**Headline numbers (from the report, Chapter V).**
- 70 automated tests, all passing. This was re-run on 26 Nov 2026: `Ran 70 tests in 48s, OK`.
- Processing speed of 545–2,328 lines per second. A 300,000-line file (64.5 MB) is ready in about 12 minutes.
- Peak memory of 199–227 MB whatever the file size, because the file is streamed.
- Once a dataset is ready, every API call answers in under 15 ms.
- Caching makes the analysis pages roughly 200–800× faster than their first run.
- Security classifier: 97.8% accuracy and macro F1 of 0.96 on held-out data. The false-alarm rate is 0.35% and the missed-attack rate is 5.5%.
- National Research Agenda link: Research Pillar 9, Economic Infrastructure, theme "ICT Development".

---

## 2. Repository state and how to run it

**GitHub:** `https://github.com/Lindoln007/logsight-web-log-analytics`. The final version is branch **`version-8`**, which matches `origin/version-8` (commit `4cc5d82`, "Speed up first visits and make the app work offline").

**Branch history.** Each branch is one stage of the project:
- `main`: the first setup.
- `version-1`: async uploads.
- `version-2`: upload worker fixes.
- `version-3`, `version-4`: UI and docs.
- `version-5`: deployment.
- `version-6`: UI.
- `version-7`: the ML security classifier.
- `version-8`: speed-ups and offline mode, which is the final version.

**Run it locally (Windows PowerShell, from the project folder):**
```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:USE_SQLITE = "1"
python manage.py migrate
python manage.py runserver
```
Then open http://127.0.0.1:8000 and register. The first account becomes the admin.

**Useful commands:**
| Command | Purpose |
|---|---|
| `python manage.py test logs.tests` (with `USE_SQLITE=1`) | Run all 70 tests |
| `python manage.py train_security_classifier` | Retrain the attack classifier (writes `logs/ml/security_classifier.joblib` and `.json`) |
| `python manage.py warm_datasets` | Pre-compute results for datasets uploaded earlier |

---

## 3. The big picture: one file's journey

This is the most important section. Learn this flow and every module will fit into it.

```
Browser (app.js)                    Django (views.py)                Services (logs/services/*)            Database
────────────────                    ─────────────────                ──────────────────────────            ────────
1. User drops access.log  ──POST──▶ upload_log_view
                                    • LogUploadForm checks the
                                      extension (.log/.txt/.gz)
                                      and size
                                    • create_dataset_from_upload ──▶ saves the file, creates a Dataset ──▶ Dataset(status=pending)
                                    ◀── 202 Accepted (immediately)   starts a background THREAD
2. Browser polls                    dataset_status_view               │
   /status/ every few seconds ─GET─▶ returns status + count           ▼
                                                                    _process_dataset_in_background
                                                                    a) LogParsingService.parse_dataset
                                                                       • status=processing
                                                                       • reads the file ONE LINE AT A TIME
                                                                         (gzip too)
                                                                       • regex → tuple per line
                                                                       • HourBuckets tallies each hour
                                                                       • every 10,000 rows: one multi-row
                                                                         INSERT                          ──▶ LogEntry rows
                                                                       • saves the hourly roll-up        ──▶ HourlyStat rows
                                                                       • status=completed
                                                                    b) compute_and_persist_analytics     ──▶ AnalyticsSummary
                                                                    c) create_notification               ──▶ Notification
                                                                    d) _prewarm: runs anomalies (IF),
                                                                       forecast (ML) and security once
                                                                       and caches them                   ──▶ file cache (.cache/)
3. Status = completed → app.js loads Overview: many small GET /analytics/... calls, all answered in milliseconds
   from AnalyticsSummary / HourlyStat / cache. Chart.js draws the charts.
```

Key ideas to explain in a viva:
1. **The upload never waits for parsing.** The view returns HTTP 202 and the work runs in a background thread (`logs/services/dataset_management.py`).
2. **Streaming keeps memory flat.** The file is never loaded whole. Lines are parsed one by one and written in batches (`LOGS_PARSE_BATCH_SIZE = 10000` in settings).
3. **Work is done once, then read many times.** The parser builds the hourly table as it goes, and the summary and the three analyses are computed right after parsing. Pages then read precomputed results.
4. **Failure is safe.** If parsing fails, partial rows are deleted, the status becomes `failed`, and `processing_error` holds a readable reason. A safety net (`_ensure_dataset_not_stuck`) stops a dataset from staying "processing" forever.

---

## 4. Project structure (file map)

```
loganalytics/            Django project (config)
  settings.py            DB choice, cache, upload limits, email, logging
  urls.py                root URLs; serves the SPA shell at "/" and static frontend files
  wsgi.py
accounts/                sign-up, sign-in, profile, password reset
  views.py  forms.py  urls.py  templates/accounts/*.html
logs/                    the main app
  models.py              Dataset, LogEntry, HourlyStat, AnalyticsSummary, Notification, DashboardPreference (+ dormant models, see Part 13)
  views.py               ~30 JSON API views (thin: validate input → call a service → JsonResponse)
  urls.py                every /logs/... endpoint
  forms.py               LogUploadForm (extension + size validation)
  apps.py                on server start: register signals, start ML warm-up thread
  signals.py             auto-create a UserProfile for each new user
  services/              ALL the business logic lives here (the "service layer")
    log_parser.py          streaming regex parser + fast batch INSERT
    rollup.py              HourlyStat (one row per hour) build/read/rebuild
    dataset_management.py  upload → background thread → parse → analytics → notify → prewarm
    analytics.py           summary, status/method distribution, trends, top endpoints, errors, date-filtered summary
    log_entries.py         Explore page: paginated, filtered search
    forecasting.py         seasonal / linear regression / Random Forest + back-test (MAE/RMSE)
    anomaly_detection.py   statistical (mean + k·σ) / Isolation Forest
    security.py            4 behaviour rules + classifier findings + risk score
    security_classification.py  runs the trained classifier over distinct URLs
    comparison.py          two-dataset comparison and deltas
    reports.py             CSV and JSON reports
    notifications.py       create/list/read/delete notifications
    scope.py               ownership checks + versioned result cache (@cached_result)
    ml_runtime.py          background import of scikit-learn at start-up
    alerts.py simulator.py rbac.py invites.py   (dormant or partly used, see Part 13)
  ml/
    security_model.py      classifier definition, URL normalisation, model loading
    security_corpus.py     generates the labelled training data
    security_classifier.joblib / .json   the trained model + its metrics
    data/benign_urls.txt   real "normal" URLs harvested from logs
  management/commands/
    train_security_classifier.py   training + group hold-out evaluation
    warm_datasets.py               pre-compute caches for old datasets
  templates/logs/app_shell.html    the single HTML page of the SPA
  tests/                           70 automated tests (Part 10)
frontend/
  js/api.js       all fetch() calls to the backend, normalised results
  js/app.js       router, page loaders, rendering, polling
  js/charts.js    Chart.js wrappers
  js/vendor/chart.umd.js   Chart.js stored locally (offline)
  css/  assets/fonts/      design system and local fonts
gunicorn.conf.py  render.yaml  build.sh   deployment
requirements.txt
```

**Design pattern to name in a viva:** a layered architecture with a **service layer**.
- The browser (presentation) talks to views, which do HTTP only.
- Views call services, where the logic lives.
- Services use the ORM and models (data).
- This makes the logic testable without HTTP, and it is what the abstract means by "a service layer keeps the analytical and machine-learning code apart from the code that handles web requests".

---

## 5. The data model

All models are in `logs/models.py`. They use Django's built-in `User`.

| Model | One row per | Key fields | Why it exists |
|---|---|---|---|
| `Dataset` | uploaded file | `owner` (FK User), `name`, `file`, `file_size`, `status` (pending/processing/completed/failed), `total_entries`, `processing_error` | Tracks each upload and its processing state |
| `LogEntry` | log line | `dataset` (FK), `timestamp`, `method`, `endpoint`, `protocol`, `status_code`, `ip_address`, `referrer`, `user_agent`, `response_size`, `error_flag` | The raw data, searchable on Explore |
| `HourlyStat` | dataset hour | `requests`, `errors`, `unique_ips`, `bytes_total`, `sized_requests`; unique on (dataset, hour) | Pre-aggregated table read by time-based pages instead of millions of rows |
| `AnalyticsSummary` | dataset (1:1) | totals, `error_rate`, `avg_response_size`, JSON fields `top_endpoints`, `status_distribution`, `hourly_traffic`, `method_distribution`, date range | Persistent cache of the dashboard figures |
| `Notification` | message | `user`, `message`, `severity`, `notification_type`, `is_read`, `dataset` | Bell icon |
| `DashboardPreference` | user (1:1) | `hidden_widgets`, `preferences` (JSON) | Which Overview sections are hidden |

**Details worth knowing:**
- **Relationships.** User 1→N Dataset; Dataset 1→N LogEntry and 1→N HourlyStat; Dataset 1→1 AnalyticsSummary. Deleting a dataset **cascades** to its entries, stats and summary. The file is deleted only after the transaction commits (`transaction.on_commit`).
- **`ip_address` is a `CharField`, not an IP field**, because some servers log hostnames instead of IPs (report, Chapter VII problem 7.1.6).
- **`error_flag`** is `status_code >= 400`. It is set by the parser and in `LogEntry.save()`.
- **Indexes.** They are compound and start with the dataset: (dataset, timestamp), (dataset, error_flag) and (dataset, status_code). Every query is scoped to one dataset, so these are the indexes the database uses. Single-column indexes were removed because they slowed inserts and were never used. The comment in the model explains this.

---

## 6. Backend modules, one by one

For each module: what it does, where it lives, and how it works.

### 6.1 Authentication (`accounts/`)
- **Registration.** `register_view` uses `RegistrationForm`, which wraps Django's user creation and its password validators: similarity, minimum length 8, common passwords, and all-numeric. After registering, the user is **sent to the sign-in page**, not logged in automatically. This is the most recent change (Part 2).
- **Sign-in.** `UserLoginView` subclasses Django's `LoginView`. One general error is shown for a wrong username or password, so attackers can't learn which one was wrong.
- **Logout** is POST only, so a link or image can't log you out (a CSRF-style nuisance).
- **Password reset** uses Django's built-in views: enter your email, receive a single-use link, set a new password. Email is sent through Gmail SMTP when `GMAIL_APP_PASSWORD` is set; otherwise it is printed to the console.
- **Profile:** `profile_view` updates name and email.
- **Access control everywhere.** Every view has `@login_required`, and every query is filtered by owner (see `scope.py`). Asking for another user's dataset returns 404, exactly as if it didn't exist (`_get_user_dataset` uses `get_object_or_404(..., owner=request.user)`).

### 6.2 Upload and dataset management (`logs/services/dataset_management.py`, `logs/forms.py`)
- **Validation.** `LogUploadForm.clean_file` accepts `.log`, `.txt`, `.log.gz` and `.txt.gz`, and checks the size. The form default is 100 MB; settings set `LOGS_MAX_UPLOAD_SIZE = 500 MB`. Files over 2 MB are streamed to disk, not held in memory (`FILE_UPLOAD_MAX_MEMORY_SIZE`).
- **Background processing.** `create_dataset_from_upload` creates the `Dataset` (pending), starts `threading.Thread(target=_process_dataset_in_background, daemon=True)` and returns.
- **Inside the thread:**
  1. `close_old_connections()`, because each thread needs its own DB connection.
  2. Parse.
  3. `compute_and_persist_analytics`.
  4. Create a notification.
  5. `_prewarm`.
  6. Always close the DB connection in `finally`.
- **Progress.** The parser updates `total_entries` after each batch, so `GET /logs/datasets/<id>/status/` can report progress. `api.js` has `pollDatasetUntilComplete` for this.
- **Delete.** `delete_dataset_and_file` checks ownership, deletes the row (cascade), then removes the file after commit.

### 6.3 Log parser (`logs/services/log_parser.py`)
**Format.** It reads the Apache Common/Combined format, which is also Nginx's default. Example line:
```
192.168.1.5 - - [17/May/2015:08:05:32 +0000] "GET /index.html HTTP/1.1" 200 3395 "http://ref/" "Mozilla/5.0"
```

**The regex `ACCESS_LOG_PATTERN`:**
- It captures `ip`, `timestamp` (inside `[...]`), `request` (in quotes), `status` (3 digits), `size`, and optionally `referrer` and `user_agent`.
- Quoted fields allow escaped quotes (`\"`).
- Extra trailing fields that some Nginx configurations add are tolerated.

**Speed tricks** (these explain the "speed up log parsing" commit):
- **Timestamps** are parsed by slicing fixed positions (`text[7:11]` is the year, and so on) instead of the slow `strptime`. The last timestamp and the UTC offsets are memoised, because neighbouring lines usually share them. Everything is converted to **UTC**.
- **Each line becomes a plain tuple**, with no model object per row.
- **Batches are written with one hand-built multi-row `INSERT`.** The SQL text is cached per batch size and the placeholders are chunked to respect the DB parameter limit. If that ever fails, it falls back to Django's `bulk_create` for the rest of the file, so no upload is lost.

**Cleaning:**
- Bad lines (no match, odd method, missing endpoint) are skipped and counted.
- Values are cut to the column limits so one huge value can't break a batch.
- NUL bytes are removed, because PostgreSQL rejects them.
- Response size `-` becomes NULL.

**Failure.** If no valid line is found, it fails with a clear reason ("The file is empty" or "No valid access-log lines were found…") and deletes the partial rows.

### 6.4 Hourly roll-up (`logs/services/rollup.py`)
- **`HourBuckets.add()`** is called for every parsed line. It keeps, per hour, `[requests, errors, set_of_IPs, bytes, sized_requests]`, and `save()` writes one `HourlyStat` per hour.
- **`hourly_rows()`** is what the forecasting, anomaly and traffic pages read. It calls `ensure()` first, which checks with one cache read that the roll-up matches `total_entries`, and rebuilds it from `LogEntry` if not.
- **Fallback.** If the table is missing (migrations not run), it aggregates the raw entries with `TruncHour` so pages still work.

### 6.5 Analytics engine (`logs/services/analytics.py`)
- **The database does the maths**, using `Count`, `Sum`, `Avg`, `Min`, `Max` and `Q(...)` filters. Rows are never looped over in Python.
- **Functions:**
  - `get_summary_metrics`: totals, error rate, unique IPs, average size, date range.
  - `get_status_distribution`
  - `get_method_distribution`
  - `get_request_trends`: by hour or by day, from `HourlyStat`.
  - `get_top_endpoints`: one cached top-N list serves every smaller limit.
  - `get_hourly_traffic`: hour of day from 0 to 23.
  - `get_error_breakdown`: 4xx compared with 5xx, and the top error codes.
  - `get_filtered_summary`: the date-range filter.
- **`compute_and_persist_analytics`** writes `AnalyticsSummary` and bumps the dataset's cache version.
- **Date-range filter.** The UI limits the date pickers to the dataset's first and last day and leaves them empty by default, which means the whole log. This fixed the old bug where both pickers showed today's date and the dashboard looked empty (Chapter VII, 7.1.4).

### 6.6 Explore / log viewer (`logs/services/log_entries.py`)
- `get_log_entries(...)` is paginated: 1–100 rows per page, newest first.
- **Filters:**
  - status class (`2xx`, `4xx`, `errors`, …)
  - free-text search (substring of endpoint or IP)
  - date range, IP, method, endpoint, and status minimum/maximum
- Only the current page is sent to the browser. Each row also carries a reconstructed raw log line (`_reconstruct_log_line`).
- Saved filters are kept in the browser's `localStorage` (`logsight.savedFilters` in app.js).

### 6.7 Forecasting: see Part 7.1
### 6.8 Anomaly detection: see Part 7.2
### 6.9 Security insights: see Part 7.3

### 6.10 Comparison (`logs/services/comparison.py`)
- `compare_datasets(a, b, owner)` loads each dataset's summary, status distribution, top endpoints and hourly traffic. Both datasets must belong to the user; otherwise `DoesNotExist` gives a 404.
- **Deltas:**
  - % change in requests, average response size and unique visitors: `(B−A)/A×100`, or 0 if A is 0.
  - **Percentage-point** difference in error rate: `B−A`.
- **Why points and not percent:** going from a 2% to a 3% error rate is +1 point. Calling it "+50%" would mislead.

### 6.11 Reports (`logs/services/reports.py`)
- **CSV** (written with Python's `csv` module) has sections for summary metrics, top endpoints, status distribution, error breakdown, and detected anomalies (statistical method).
- **JSON** has the same content as a dict.
- Both are returned as file downloads from `GET /logs/datasets/<id>/report/?format=csv|json`.

### 6.12 Notifications (`logs/services/notifications.py`)
- A notification is created when a dataset finishes ("Dataset 'x' finished processing — N entries ready.").
- The browser polls `/logs/notifications/count/` for the unread badge. Users can mark notifications read (one or all) and delete them (one or all).

### 6.13 Dashboard preferences
- `GET/POST /logs/preferences/` stores hidden Overview sections in `DashboardPreference`. The browser also mirrors them in `localStorage`.

### 6.14 Ownership and caching helpers (`logs/services/scope.py`)
- `owns(dataset_id, owner)` is one primary-key lookup. `entries_for(...)` returns the entries, or an empty queryset if the user isn't the owner.
- **`@cached_result("prefix")`** is a decorator that caches a service function's result. The key is made of the dataset id, the dataset's **cache version** and the arguments. **Ownership is checked before the cache is read**, so user B can never get user A's cached result.
- `bump_version(dataset_id)` retires all cached results for a dataset at once. This is a "versioned cache key" technique: it needs no deleting and no searching.

---

## 7. The three machine-learning parts in depth

The common design rule is that every ML feature has a **simple fallback** and **explains its result in plain language**. If scikit-learn is missing, or there is too little data, the response includes a `note` and the simpler method is used.

### 7.1 Traffic forecasting (`logs/services/forecasting.py`)

**Input.** A continuous hourly series of request counts, built from `HourlyStat`. Missing hours are filled with 0 so that "24 hours ago" is always exact. Only the last 8 weeks are used (`MAX_HISTORY_HOURS = 1344`).

**Three methods:**
| Method (API key) | How it works | Confidence band |
|---|---|---|
| Seasonal pattern (`moving_avg`) | Average traffic for each hour of the day (0–23), giving a "typical day". Each future hour uses its hour's average, scaled by the overall trend (OLS slope ÷ mean). | ±20% |
| Linear regression (`linear_regression`) | Fits a straight line `y = mx + b` through the history (ordinary least squares, written by hand) and extends it. | ±15% |
| Machine learning (`ml`) | **Random Forest regressor**, 100 trees, `min_samples_leaf=2`, `random_state=42`. It is trained **on the uploaded dataset itself** when a forecast is requested. | 10th–90th percentile of the individual trees' predictions |

**Random Forest features for each hour** (`_ml_features`). Only information available *before* that hour is used:
- the hour of day on a circle, as `sin` and `cos`, so 23:00 sits next to 00:00
- day of week, and an is-weekend flag
- lag values: traffic 1, 2, 3 and 24 hours earlier
- the mean of the last 6 hours and the mean of the last 24 hours

**Recursive forecasting.** The model predicts hour +1, appends that prediction to the history, and uses it to predict hour +2, and so on.

**Minimum data.** The ML method needs 72 hours (3 days); otherwise it falls back to seasonal with a note.

**Accuracy check (back-test, `_evaluate_methods`):**
- It hides the most recent 20% of the history, between 6 hours and 7 days.
- Each method forecasts those hours from the earlier data only, and is scored with:
  - **MAE** (mean absolute error): the average size of the miss, in requests.
  - **RMSE** (root mean squared error): like MAE, but punishes big misses more.
- The method with the lowest MAE is marked "best".
- This is a like-for-like comparison on the same held-back hours, and it is cached.

**Trend label.** The slope divided by the mean: above +2% is "increasing", below −2% is "decreasing", otherwise "stable".

### 7.2 Anomaly detection (`logs/services/anomaly_detection.py`)

**Input.** One row per hour that had traffic: requests, errors, unique IPs and average size.

**Method 1: statistical (`statistical`).**
- For request counts, and separately for error rates, compute the mean μ and the population standard deviation σ.
- Flag any hour above **μ + k·σ**. Sensitivity sets k: **low 3.0, medium 2.0, high 1.5**.
- Severity depends on how far above the threshold the hour is.
- Error-rate alerts are suppressed when the threshold itself is under 1%.
- Each finding carries an explanation such as "Request count 5,210 exceeded the upper threshold 3,100 (2.0σ above mean 1,400)".

**Method 2: Isolation Forest (`isolation_forest`).**
- **Idea.** Build random trees that split the data at random. Unusual points are *isolated in fewer splits*, so they get a more negative score. The method is unsupervised: it needs no labels and no pre-trained model (Liu, Ting and Zhou, 2008).
- **Features per hour:**
  - log(requests), error rate, log(unique IPs), log(average size), log(requests per visitor)
  - sin and cos of the hour of day
  - Counts are log-scaled because they are heavy-tailed. The hour is circular so that a volume normal at noon can still be odd at 3 am.
- **Model.** `IsolationForest(n_estimators=200, contamination="auto", random_state=42)`. Hours are flagged when `decision_function` falls below a cut-off: **low −0.12, medium −0.08, high −0.05**. These cut-offs were calibrated on real logs.
- **Explanation.** For a flagged hour, the code compares each feature with its median using a robust spread (1.4826 × MAD). It reports the one or two most extreme, for example "error rate 64.0% (higher than the typical 2.1%)".
- **Type.** The finding is named after the most extreme feature: `request_spike`, `traffic_drop`, `error_rate_spike` or `unusual_pattern`.
- **Why it beats thresholds.** It looks at all the features together, so it catches hours that are odd only *in combination*. An example is normal volume coming from 2 visitors with mostly errors. A test shows the statistical method misses such an hour and the Isolation Forest catches it (`test_statistical_method_does_not_see_a_volume_spike`, `test_isolation_forest_flags_the_odd_hour`).
- **Minimum data.** 24 hours; otherwise it falls back to the statistical method with a note.

### 7.3 Security insights (`logs/services/security.py` + classifier)

Two complementary halves, because neither can do the other's job:
- A brute-force attack uses ordinary URLs, so only *behaviour* reveals it.
- A single SQL-injection request leaves no behavioural pattern, so only *content* reveals it.

**Half 1: four behaviour rules** (database `GROUP BY` queries):
| Rule | Condition | Severity |
|---|---|---|
| Brute force | the same IP and endpoint got ≥ 20 error responses | high |
| Path scanning | one IP hit ≥ 15 distinct endpoints **and** ≥ 50% of its requests failed. The error share stops search-engine crawlers and heavy normal visitors from being flagged. | medium |
| Sensitive paths | URL contains `.env`, `admin`, `wp-login`, `phpmyadmin`, `config`, `.git`, `passwd`, `wp-admin`, `shell` or `setup.php` | high |
| High error concentration | one IP caused ≥ 100 errors | medium |

**Half 2: the trained request classifier** (`logs/ml/security_model.py`, `logs/services/security_classification.py`):
- **Classes:** normal, SQL injection, XSS, path traversal / file inclusion, command / code injection, scanner probe.
- **Normalising** (`normalise_request`):
  - URL-decode twice, which catches double encoding such as `%2527`
  - lower-case
  - turn every run of digits into `0`
  - collapse whitespace
  - cut to 600 characters
- **Model.** A scikit-learn `Pipeline`:
  - `TfidfVectorizer(analyzer="char", ngram_range=(1,4), min_df=2, sublinear_tf=True, max_features=60000)`
  - then `LogisticRegression(C=10, class_weight="balanced", max_iter=2000)`
  - **Character n-grams** let it spot fragments like `' or 1=`, `<scr`, `../` and `;cat` anywhere in a URL, even in spellings it has never seen. **`class_weight="balanced"`** corrects for there being far more normal examples than attacks.
- **Serving:**
  - It runs on **distinct URLs**, not every row. A million requests usually have a few thousand distinct URLs. Identical normalised forms are scored once.
  - A URL is flagged only if the top class is an attack **with probability ≥ 0.70**.
  - Flagged URLs are traced back to client IPs, for the top IPs and the repeat-offender check.
  - The model is loaded once per process, with a lock, and warmed at server start.
- **Training** (`python manage.py train_security_classifier`):
  - **Data:** `logs/ml/security_corpus.py` *generates* labelled examples by combining known attack payload patterns (OWASP-style) with random paths, parameter names, letter case, spacing tricks and URL encodings. It also generates everyday normal URLs, and adds 3,472 real benign URLs harvested from access logs (`data/benign_urls.txt`). The total is 13,373 examples: normal 9,472, sqli 728, xss 616, path traversal 710, command injection 804, scanner probe 1,043.
  - **Evaluation:** a **group hold-out** using `GroupShuffleSplit`, with 25% of whole *patterns* kept out of training. This measures how the model handles payloads it has never seen, not just variants of memorised ones. Results on 3,574 test examples: **accuracy 97.82%, macro F1 0.9645, false-alarm rate 0.35%, missed-attack rate 5.51%**. Per-class F1 is sqli 1.00, xss 1.00, command injection 0.96, scanner 0.92 and path traversal 0.92 (the weakest).
  - **Limitation, be honest about it in the viva:** the test data is generated patterns, not real attack traffic. The report recommends validating on real labelled attack logs (Section 8.3.2).
  - The final model is retrained on all the data and saved to `security_classifier.joblib` with its metrics in `security_classifier.json`. scikit-learn is pinned at 1.9.1 because a joblib model may not load under another version.

**Risk score (0–100).** Each finding adds a weight:
- rules: brute force 20, scanning 10, sensitive 10, error concentration 10
- classifier classes: sqli 20, xss 10, traversal 15, command injection 20, scanner 10
- **repeat offenders** (an IP that appears in two or more different findings): 10

A classifier class with fewer than 5 requests counts half, so one borderline request can't swing the score. The total is capped at 100. Labels: 70 and above is high risk, 40 and above is moderate.

**Caching.** The whole report is cached per dataset **and per model file modification time**, so retraining the model refreshes results automatically. A report built while the model was unavailable is not cached, so the page recovers on its own.

---

## 8. Performance and caching design

This is what Chapter VII ("Problems faced and solutions") of the report is about. It is a favourite viva topic.

| Problem | Solution in code |
|---|---|
| Big files crashed memory | Stream line by line (`for raw_line in log_file`), batch inserts, gzip read as a stream |
| Browser froze during upload | Background thread, HTTP 202, status polling |
| Dashboard queries were slow on big data | Compound indexes, `AnalyticsSummary` written once, `HourlyStat` built during parsing |
| Date pickers defaulted to today, so the dashboard looked empty | Limit the pickers to the dataset's own date range and leave them empty by default |
| ML pages took seconds | `@cached_result` per dataset and arguments, model-file timestamp in the security cache key |
| Hostnames instead of IPs broke loading | `ip_address` became a `CharField` |
| Slow first visit after a server restart | `ml_runtime.warm_up()` imports scikit-learn and loads the classifier in a background thread when the server starts; `_prewarm` runs the 3 analyses when a dataset finishes; `warm_datasets` handles old datasets; Chart.js and fonts are served locally (works offline) |

**Cache backend.** `FileBasedCache` in `.cache/`, with a 7-day timeout and up to 20,000 entries. Tests use an in-memory cache. Because datasets never change after parsing, results can be cached for a long time. `bump_version` handles the rare change.

**SQLite tuning** (settings): WAL journal, `synchronous=NORMAL`, a large page cache and memory-mapped I/O. These make batch inserts much faster.

---

## 9. The frontend (single-page app)

- **One HTML page.** `logs/templates/logs/app_shell.html` is rendered at `/` by `serve_frontend_index` in `loganalytics/urls.py`. It loads `chart.umd.js`, `api.js`, `charts.js` and `app.js`.
- **Routing.** It is hash-based: `#/overview`, `#/datasets`, `#/explore`, `#/forecast`, `#/anomalies`, `#/security`, `#/compare`, `#/reports`. Old names are aliased (`dashboard` goes to `overview`). `parseHash()`, `go()` and `showRoute()` in app.js handle this.
- **Working dataset.** One active dataset is chosen in the sidebar (`renderSwitcher`) and every page reads from it. The choice is remembered in `localStorage` (`logsight.activeDataset`).
- **`api.js` (`window.LogSightAPI`)** is the only place that calls `fetch`. It adds the CSRF token and **normalises every response**, so pages never need to null-check. Examples are `getDashboardSummary`, `getTrafficForecast`, `getAnomalies`, `getSecurityInsights`, `uploadDataset` and `pollDatasetUntilComplete`.
- **`app.js` patterns:**
  - Each view has `init…()`, which wires buttons once, and `load…()`, which fetches and renders.
  - `guard(view)` discards stale responses. If you switch pages quickly, an old request can't overwrite the new page.
  - Each page writes its **finding as a sentence first**, then draws the evidence (charts and tables). This is the "plain-language" design goal.
  - **The "What needs attention" panel** (`loadSignals`) calls the anomalies, forecast and security APIs **one after another, not in parallel**, so each row fills in sooner instead of all three competing.
  - Skeleton loaders, count-up numbers and toasts are used, and the `prefers-reduced-motion` setting is respected.
- **`charts.js`** wraps Chart.js: line charts for traffic and forecast, with the forecast band; doughnut and bar charts for status codes, hours and endpoints.
- **Security of the frontend:** `esc()` HTML-escapes every value before it goes into the page, which prevents XSS from malicious log content. This matters because log files are attacker-controlled input.

---

## 10. Testing

Run with `USE_SQLITE=1 python manage.py test logs.tests`. **70 tests, all passing** (re-checked 26 Nov 2026, about 48 s).

| File | What it checks (examples) |
|---|---|
| `test_log_parser.py` | combined/common formats, hostnames, timezone offsets crossing midnight, escaped quotes, spaces in URLs, missing protocol, `-` size, query strings kept, extra trailing fields, bad lines rejected, gzip files, a clear error for files with no valid lines, the `bulk_create` fallback when the raw insert fails |
| `test_performance.py` | one `HourlyStat` per hour; time-based pages don't touch raw entries after parsing; roll-up rebuilt when entries change; works without the roll-up table; caching serves repeats; invalidation; **cached results never served to other users**; top endpoints computed once |
| `test_forecasting.py` | the Random Forest learns a repeating daily pattern; the forecast continues from the end of the file; the back-test scores every method on the same hours; zero-filling of gaps; ML falls back when history is too short; owner scoping; login required |
| `test_anomaly_detection.py` | the Isolation Forest flags a deliberately odd hour that the statistical method misses; higher sensitivity never flags fewer hours; summary counts match; defaults; fallback note for short data; owner scoping |
| `test_security_classification.py` | URL normalisation (decoding, double encoding, digits); the corpus is reproducible and covers every class; the shipped model recognises each attack class and treats everyday URLs as normal; the report blends rules and classifier; a heavy normal visitor is not called a scanner; works when the model is missing; owner scoping |
| `test_pages.py` | auth pages render; **registration sends the user to sign-in**; error on bad login; expired reset link; reset email contains a working link; 404 page; shell contains every view; profile update; the planned-module page |

Testing types in the report: unit, integration (Django test client), validation, usability (a heuristic evaluation against Nielsen's 10 heuristics, with **no formal user study**), accuracy, and benchmark.

---

## 11. Deployment and configuration

- **`render.yaml`** describes the Render.com web service.
  - Build: `./build.sh`, which runs pip install, `collectstatic` and `migrate`.
  - Start: `gunicorn loganalytics.wsgi:application --config gunicorn.conf.py`.
  - Environment: `DEBUG=False`, `DATABASE_URL`, and a generated `SECRET_KEY`.
- **`gunicorn.conf.py`** uses sync workers (up to 4) with a 120 s timeout for slow uploads. Uploads return 202 straight away, so parsing never blocks a worker.
- **Database selection** (`settings.py`): `DATABASE_URL` (Postgres via `dj-database-url`) is used if set, then `USE_SQLITE=1`, then local PostgreSQL variables (`DB_NAME`, …).
- **Static files** are served by WhiteNoise (compressed, with hashed names). The SPA's `/css`, `/js` and `/assets` are served from `frontend/`.
- **Settings to know:** `LOGS_MAX_UPLOAD_SIZE` (500 MB), `LOGS_PARSE_BATCH_SIZE` (10,000), `TIME_ZONE='UTC'`, the `GZipMiddleware` response compression, and `LOGIN_URL`.

---

## 12. Viva preparation

**Likely questions, with where the answer is in this guide:**
1. *Why Django?* It is batteries-included: auth, ORM, migrations, admin, CSRF protection and a test framework. It is Python, so it shares a language with scikit-learn. (Part 1, Part 6.1)
2. *How do you handle a 500 MB file?* Streaming, batches, a background thread and HTTP 202. (Part 3, 6.2, 6.3)
3. *Why a background thread and not Celery?* Simpler, with no extra broker (Redis/RabbitMQ) to install, which matches the self-hosted, simple-setup goal. Trade-off: if the server restarts mid-parse the job is lost, and the safety net marks the dataset failed. Celery is a natural future upgrade.
4. *Why is the parser so much slower than GoAccess?* GoAccess only counts in memory. LogSight stores every request in a database (searchable and re-analysable), builds hourly stats and runs 3 ML analyses. Moving to PostgreSQL and tuning batch size would help. (Report 5.3.5)
5. *Explain Random Forest.* Many decision trees, each trained on a bootstrap sample with random feature subsets; the prediction is the average. Their spread gives the uncertainty band. Explain the lag features and recursive forecasting. (7.1)
6. *Explain Isolation Forest.* Random splits isolate outliers quickly, so a shorter average path means a more anomalous point. It is unsupervised. Why log-scaling and the circular hour. (7.2)
7. *How did you evaluate the classifier, and is 97.8% trustworthy?* Group hold-out on unseen patterns. But the data is generated, so validation on real attack logs is still needed. (7.3)
8. *What are MAE and RMSE?* (7.1)
9. *How do you stop users seeing each other's data?* `@login_required`, owner filtering in every query, 404 for others' datasets, and the cache checks ownership before reading. (6.1, 6.14)
10. *How does caching stay correct?* Versioned keys per dataset, `bump_version`, the model file timestamp, and data that doesn't change after parsing. (6.14, 8)
11. *What would you improve?* Report Chapter VIII: SARIMA/LSTM forecasting, richer anomaly explanations, more log formats, full-text search, scheduled reports, classifier feedback and retraining, a formal usability study, PostgreSQL for scale, validation on real attacks.
12. *How does the project fit the National Research Agenda?* Pillar 9, Economic Infrastructure; theme ICT Development; priority areas ICT infrastructure, digitisation and data management, and AI. (Report 1.4)
13. *What security did you build into the app itself?* Django password hashing and validators, CSRF on every POST, POST-only logout, a single generic login error, HTML-escaping of log content in the UI, upload extension and size checks, and owner scoping.

**Things to be careful about:**
- Don't claim the classifier was tested on real attacks.
- Don't claim a user study was done; it was a heuristic evaluation.
- The report doesn't describe user roles or invites (Part 13). If asked about them, say the feature was explored and then scoped out.

---

## 13. Code that exists but is switched off

Earlier versions (v2.0) added more modules that were later scoped out of the final project. Their code is still in the repository, but their URLs now redirect to a **"Coming soon / next semester" page** (`next_semester_redirect` in `logs/views.py`, page `coming_soon.html`). They are **not described in the report**:
- **Alerts** (`services/alerts.py`, models `AlertRule` and `Alert`): threshold rules with email alerts. Redirected.
- **Live ingestion simulator** (`services/simulator.py`): injects fake log lines and spikes. Redirected.
- **User management and invites** (`services/rbac.py`, `services/invites.py`, models `UserProfile` and `InviteToken`): admin, analyst and viewer roles with emailed invite codes. The management pages are redirected.

What still runs from the role system:
- A `UserProfile` is auto-created for each user (`signals.py`).
- **Every self-registered user is made admin** (`register_view`).
- Upload requires an admin or analyst role, and the app shell shows a "pending" page for pending users.

In practice every normal user is an admin, so the app behaves as single-role. The study takeaway is that the system was built in stages and the scope was narrowed for the final submission.

`MODULES.md` in the repo is an **older v2.0 reference** (it mentions Tailwind, alerts, RBAC and the simulator). Prefer this guide and the code.

---

## 14. Glossary

| Term | Meaning |
|---|---|
| Access log | Server file with one line per HTTP request |
| Combined Log Format | The Apache/Nginx line layout: IP, identity, user, [time], "request", status, size, "referrer", "user agent" |
| Status code | 2xx success, 3xx redirect, 4xx client error (404 not found, 401/403 auth), 5xx server error |
| ORM | Django's object-relational mapper: Python classes instead of SQL |
| Migration | Versioned database schema change (`python manage.py migrate`) |
| Service layer | Module holding business logic, separate from views |
| HTTP 202 Accepted | "Got it, still working on it" |
| Streaming | Processing data piece by piece without loading it all |
| Batch insert | Many rows in one INSERT statement |
| Compound index | Database index on several columns, e.g. (dataset, timestamp) |
| Roll-up / pre-aggregation | Storing totals ahead of time (HourlyStat) |
| Cache / versioned cache key | Stored results; a version number in the key retires old results at once |
| Random Forest | An ensemble of decision trees whose predictions are averaged |
| Lag feature | A past value (e.g. traffic 24 h ago) used as model input |
| Isolation Forest | Unsupervised outlier detector using random splits |
| μ + k·σ | Mean plus k standard deviations: a simple outlier threshold |
| TF-IDF | Weights a text feature by how often it appears here versus everywhere |
| Character n-gram | A sequence of n characters, e.g. `<scr` is a 4-gram |
| Logistic Regression | Linear classifier that outputs class probabilities |
| Precision / recall / F1 | Of the flagged items, how many were right / of the real items, how many were found / their harmonic mean |
| Macro F1 | F1 averaged equally over classes |
| False-alarm rate | Share of normal requests wrongly flagged |
| Group hold-out | Test split that keeps whole groups (patterns) unseen in training |
| MAE / RMSE | Average absolute forecast error / root mean squared error |
| CSRF | Cross-site request forgery; Django blocks it with a token |
| XSS / SQLi / path traversal | Script injection / database injection / `../` file access attacks |
| WSGI / Gunicorn | Python web-server interface / production server that runs Django |
| SPA | Single-page application: one HTML page, with JavaScript swapping views |

---

## 15. Suggested study plan

| Session | Topic | Open these files |
|---|---|---|
| 1 | What it does; run it; upload a file | This guide, Part 1–2; the running app |
| 2 | One file's journey | `logs/views.py` (`upload_log_view`), `services/dataset_management.py` |
| 3 | Parsing and the database | `services/log_parser.py`, `models.py`, `services/rollup.py` |
| 4 | Analytics, Explore, caching | `services/analytics.py`, `services/log_entries.py`, `services/scope.py` |
| 5 | Forecasting | `services/forecasting.py`, `tests/test_forecasting.py` |
| 6 | Anomaly detection | `services/anomaly_detection.py`, `tests/test_anomaly_detection.py` |
| 7 | Security: rules and classifier | `services/security.py`, `ml/security_model.py`, `services/security_classification.py`, `management/commands/train_security_classifier.py`, `ml/security_classifier.json` |
| 8 | Frontend | `templates/logs/app_shell.html`, `frontend/js/api.js`, `frontend/js/app.js` |
| 9 | Auth, tests, deployment | `accounts/views.py`, `logs/tests/`, `settings.py`, `render.yaml` |
| 10 | Mock viva | Part 12 |

Tip for each session: change something small (a sensitivity value, a threshold, a log line), run the matching test or the app, and see what changes. Use `git checkout -- <file>` afterwards to undo.
