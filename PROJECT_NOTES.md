# LogSight: Project Notes (complete reference)

These notes cover the whole LogSight project: what it is, how it works, every module, the data, the API, the machine-learning models, the tests, the deployment, the report and the project history. They describe branch **`version-9`**, the final version, checked against the code on 13 December 2026. If the code and these notes ever disagree, the code is correct.

---

## 1. Project at a glance

| Item | Detail |
|---|---|
| Title | LogSight: Web-Based Log Analytics System |
| Author | Asante Mbaya, Reg. No. 23311351002 |
| Degree | Bachelor of Science in Computer Science (final-year project) |
| University | DMI-St. John the Baptist University, Mangochi, Malawi (Department of Computer Science) |
| Guide | Mr. Gracian Chiona |
| Report date | December 2026 |
| Repository | https://github.com/Lindoln007/logsight-web-log-analytics (final branch: `version-9`) |
| Research agenda link | Malawi National Research Agenda (Malawi Government, 2023), **Research Pillar 9: Economic Infrastructure**, theme **ICT Development**; priority areas ICT infrastructure, digitisation and data management, artificial intelligence |

**The problem.** Web servers (Apache, Nginx) write one line to an access log for every request. The line records the client, the time, the request, the result and the size. These logs show traffic, errors and attacks, but most administrators read them only after something breaks. The existing tools are either:
- expensive: Splunk, Datadog
- complex to set up: ELK Stack
- too basic: AWStats, GoAccess
- unable to read server logs at all: Google Analytics

**The solution.** LogSight is a self-hosted web application. A user signs in, uploads a log file, and gets:
- a dashboard and a plain-language summary
- searchable raw entries
- traffic forecasts, including a Random Forest model
- unusual-hour detection, including an Isolation Forest model
- security analysis with behaviour rules and a trained attack classifier
- two-dataset comparison
- downloadable CSV/JSON reports
- in-app notifications

It needs no command line, no paid licence and no cloud account, and it works offline.

---

## 2. Features (user-facing modules)

| # | Module | What the user sees / can do |
|---|---|---|
| 1 | Authentication | Register, sign in, sign out, update profile, reset password by email |
| 2 | Datasets (upload and management) | Upload `.log`, `.txt`, `.log.gz`, `.txt.gz` (Apache/Nginx combined or common format); see progress; delete datasets |
| 3 | Overview (dashboard) | Written summary; key figures (requests, error rate, unique visitors, average response size); traffic over time; status codes; busiest hours; top pages; a "What needs attention" panel (anomalies, security, forecast); date-range filter; hide/show sections |
| 4 | Explore (log viewer and search) | Paginated table of raw entries. Filters: free text, status class, HTTP method, client address, path, date range. Saved filters. |
| 5 | Traffic Forecasting | Predict the next N hours (default 24, max 168) with Seasonal Pattern, Linear Regression or Machine Learning (Random Forest); confidence band; accuracy comparison (MAE/RMSE) |
| 6 | Anomaly Detection | Flag unusual hours with the Statistical method (mean + k·σ) or Isolation Forest; sensitivity low/medium/high; plain-language explanation for each flagged hour |
| 7 | Security Insights | Four behaviour rules plus an ML request classifier (SQL injection, XSS, path traversal, command injection, scanner probes); repeat offenders; risk score from 0 to 100 |
| 8 | Dataset Comparison | Two datasets side by side: key figures, % changes, error-rate difference in points, hourly traffic chart, top pages |
| 9 | Reports | Download a CSV or JSON summary: metrics, top endpoints, status codes, error breakdown, detected anomalies |
| 10 | Notifications | A bell icon with an unread count; a "Dataset finished processing" message; mark read or delete |

Every registered user has full access to their **own** datasets, and nobody can see another user's data. There are no user roles.

---

## 3. Technology stack

| Layer | Technology |
|---|---|
| Language | Python 3.14 |
| Web framework | Django (requirements: `Django>=5.1`; the development environment ran Django 6.x; the report states Django 6.0) |
| Database | SQLite for development and tests (`USE_SQLITE=1`, tuned with WAL), or PostgreSQL (`psycopg2-binary`, `dj-database-url`) |
| Machine learning | scikit-learn **1.9.1 (pinned)**, NumPy, joblib |
| Frontend | Vanilla JavaScript single-page app, custom CSS design system, Chart.js 4.4.1 (stored locally), local web fonts (Libre Franklin, STIX Two Text, Atkinson Hyperlegible Mono) |
| Production server | Gunicorn + WhiteNoise, Render.com (`render.yaml`) |
| Other | `python-dotenv` for `.env` settings |

`requirements.txt`: Django>=5.1, psycopg2-binary>=2.9, dj-database-url>=1.0.0, python-dotenv>=1.0, gunicorn>=21.0, whitenoise>=6.0, scikit-learn==1.9.1.

---

## 4. Architecture

**A layered design with a service layer:**

```
Browser (SPA: app_shell.html + api.js + app.js + charts.js + Chart.js)
        │  JSON over HTTP (fetch, CSRF token)
        ▼
Django views (logs/views.py, accounts/views.py): HTTP only. Validate input,
        │  check login and ownership, call a service, return JsonResponse
        ▼
Service layer (logs/services/*.py): all business logic, analytics, ML
        │  Django ORM (database-level aggregation)
        ▼
Database (SQLite / PostgreSQL) + file cache (.cache/) + uploaded files (media/uploads/)
```

The service layer keeps the analytical and machine-learning code apart from the request-handling code, so each part can be tested on its own.

### 4.1 End-to-end flow of one uploaded file

1. **Upload.** The browser sends `POST /logs/upload/` with the file. `LogUploadForm` checks the extension and size. `create_dataset_from_upload` saves the file, creates a `Dataset` (status `pending`), starts a **background daemon thread**, and the view returns **HTTP 202 Accepted** immediately.
2. **Polling.** The browser polls `GET /logs/datasets/<id>/status/`. The parser updates `total_entries` after each batch, so progress is visible.
3. **Background thread** (`_process_dataset_in_background`):
   1. `close_old_connections()`, because each thread uses its own DB connection.
   2. **Parse** (`LogParsingService.parse_dataset`). Status becomes `processing`. The file is read line by line (gzip is streamed too). Each line is matched with a regex and turned into a tuple. `HourBuckets` tallies each hour. Every 10,000 rows (`LOGS_PARSE_BATCH_SIZE`) are written with one multi-row INSERT. At the end, one `HourlyStat` row is saved per hour and status becomes `completed`.
   3. **Analytics.** `compute_and_persist_analytics` writes `AnalyticsSummary` and primes the cache.
   4. **Notification:** "Dataset 'name' finished processing — N entries ready."
   5. **Prewarm** (`_prewarm`). Runs the Isolation Forest anomalies (medium), the ML forecast (24 h) and the security insights once, and caches them, so those pages open instantly.
   6. The DB connection is always closed in `finally`.
4. **Viewing.** Each page calls small JSON endpoints. These are answered in milliseconds from `AnalyticsSummary`, `HourlyStat` and the cache, and Chart.js draws the charts.
5. **Failure handling.** If parsing fails, partial rows are deleted, status becomes `failed`, and `processing_error` stores a readable reason (capped at 1,000 characters). A safety net (`_ensure_dataset_not_stuck`) marks a dataset as failed if an error happens before parsing starts, so no dataset stays "processing" forever.

---

## 5. Repository structure

```
loganalytics/                 Django project configuration
  settings.py                 DB selection, cache, upload limits, email, logging
  urls.py                     root URLs; serves the SPA shell at "/" and /css, /js, /assets from frontend/
  wsgi.py
accounts/                     authentication app
  views.py                    UserLoginView, register_view, logout_view, profile_view
  forms.py                    LoginForm, RegistrationForm, ProfileUpdateForm, StyledPasswordResetForm, StyledSetPasswordForm
  urls.py                     login, register, logout, profile, password reset (4 views)
  templates/accounts/         base, login, register, profile, password_reset*, email templates
logs/                         main application
  models.py                   Dataset, LogEntry, HourlyStat, AnalyticsSummary, DashboardPreference, Notification
  views.py                    JSON API views
  urls.py                     /logs/... endpoints (28 routes)
  forms.py                    LogUploadForm
  admin.py                    Django admin for Dataset, LogEntry, AnalyticsSummary
  apps.py                     on server start: background ML warm-up
  services/
    __init__.py               re-exports the public service functions
    log_parser.py             streaming regex parser + fast batch INSERT
    rollup.py                 HourlyStat build / read / rebuild
    dataset_management.py     upload → background thread → parse → analytics → notify → prewarm; list/serialise/delete
    analytics.py              summary, distributions, trends, top endpoints, hourly traffic, errors, filtered summary, persist
    log_entries.py            Explore: filtered, paginated entries
    forecasting.py            seasonal, linear regression, Random Forest, back-test evaluation
    anomaly_detection.py      statistical (mean + k·σ), Isolation Forest
    security.py               behaviour rules, classifier findings, repeat offenders, risk score
    security_classification.py  runs the classifier over distinct URLs
    comparison.py             two-dataset comparison
    reports.py                CSV / JSON reports
    notifications.py          create / list / mark read / delete
    scope.py                  ownership checks + versioned result cache (@cached_result)
    ml_runtime.py             background import of scikit-learn + classifier at start-up
  ml/
    security_model.py         classes, URL normalisation, pipeline definition, model loading
    security_corpus.py        generator of the labelled training corpus
    security_classifier.joblib  trained model
    security_classifier.json  training summary and evaluation metrics
    data/benign_urls.txt      real normal URLs harvested from access logs
  management/commands/
    train_security_classifier.py
    warm_datasets.py
  migrations/                 0001 … 0012
  templates/                  403/404/500 pages, logs/app_shell.html (the SPA), _head.html, _icons.html, dashboard.html
  tests/                      72 automated tests
frontend/
  js/api.js  js/app.js  js/charts.js  js/vendor/chart.umd.js
  css/logsight.css  css/fonts.css  css/styles.css
  assets/ (logo, favicon, fonts)
  index.html                  (static entry used earlier; the live shell is logs/templates/logs/app_shell.html)
manage.py  requirements.txt  gunicorn.conf.py  render.yaml  build.sh
LOGSIGHT_STUDY_GUIDE.md  PROJECT_NOTES.md  MODULES.md (outdated v2.0 reference)  TODO.md (outdated setup checklist)
```

---

## 6. Data model (`logs/models.py`)

These models sit alongside Django's built-in `User`.

### Dataset
One row per uploaded file.

| Field | Type | Notes |
|---|---|---|
| owner | FK → User (CASCADE) | indexed |
| name | Char(255) | defaults to the file name without its extension |
| file | FileField | `upload_to="uploads/"` |
| uploaded_at | DateTime | default now, indexed |
| file_size | BigInteger | bytes |
| total_entries | Integer | updated during parsing (progress) |
| status | Char | `pending`, `processing`, `completed`, `failed` (indexed) |
| description | Text | optional |
| processing_error | Text | reason when failed |

Indexes: (owner, uploaded_at), (status, uploaded_at). Properties: `file_size_display`, `error_count`, `error_rate`.

### LogEntry
One row per parsed log line.

| Field | Type | Notes |
|---|---|---|
| dataset | FK → Dataset (CASCADE) | |
| timestamp | DateTime | stored in UTC |
| method | Char(10) | GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS, CONNECT, TRACE |
| endpoint | Char(2048) | path + query string |
| protocol | Char(20) | e.g. HTTP/1.1, nullable |
| status_code | SmallInteger | |
| ip_address | Char(255) | **Char, not an IP field**: some servers log hostnames |
| referrer | Text | nullable (`-` becomes NULL) |
| user_agent | Text | nullable |
| response_size | Integer | nullable (`-` becomes NULL), capped at 2,147,483,647 |
| error_flag | Boolean | `status_code >= 400` (set by the parser and by `save()`) |

Indexes:
- (timestamp)
- **(dataset, timestamp)**, **(dataset, error_flag)**, **(dataset, status_code)**

Single-column indexes on status, IP, endpoint and error flag were removed because the planner never used them and they doubled the cost of bulk inserts.

### HourlyStat
One row per dataset hour, built while parsing.

| Field | Notes |
|---|---|
| dataset | FK (CASCADE) |
| hour | start of the hour (UTC) |
| requests, errors, unique_ips | integers |
| bytes_total | BigInteger |
| sized_requests | requests that reported a size (the divisor for the average size) |

Unique constraint on (dataset, hour).

### AnalyticsSummary
One-to-one with Dataset; a persistent cache of the dashboard figures. Fields:
- `total_requests`, `total_errors`, `unique_ips`, `error_rate` (Decimal %), `avg_response_size`
- JSON fields: `top_endpoints` (list), `status_distribution`, `hourly_traffic` (hour 0–23), `method_distribution`
- `date_range_start`, `date_range_end`, `computed_at`

### DashboardPreference
One-to-one with User: `hidden_widgets` (JSON list), `preferences` (JSON dict), `updated_at`.

### Notification
`user` (FK), `message`, `severity` (info/warning/critical), `notification_type` (e.g. `dataset_ready`), `is_read`, `created_at`, `dataset` (FK, SET_NULL).

### Relationships
- User 1→N Dataset, 1→N Notification, 1→1 DashboardPreference.
- Dataset 1→N LogEntry, 1→N HourlyStat, 1→1 AnalyticsSummary.
- Deleting a dataset cascades to its entries, hourly stats and summary. The uploaded file is deleted after the transaction commits (`transaction.on_commit`).

### Migrations
| # | Change |
|---|---|
| 0001 | initial |
| 0002–0003 | index renames |
| 0004 | dataset owner required |
| 0005 | `processing_error` |
| 0006 | AlertRule, DashboardPreference, Alert |
| 0007 | Notification, UserProfile |
| 0008–0009 | InviteToken |
| 0010 | IP as text + index clean-up |
| 0011 | HourlyStat |
| **0012** | **removes AlertRule, Alert, UserProfile and InviteToken** (version-9) |

---

## 7. URL / API reference

All `/logs/` endpoints require login and return JSON unless noted. Every dataset endpoint looks up the dataset with `get_object_or_404(Dataset, pk=id, owner=request.user)`, so another user's dataset gives **404**. Analytics on a dataset that isn't `completed` returns **409** with a hint.

### Root and accounts
| URL | Method | Purpose |
|---|---|---|
| `/` | GET | SPA shell (`app_shell.html`); login required; starts the ML warm-up |
| `/admin/` | | Django admin |
| `/accounts/login/` | GET/POST | sign in (`redirect_authenticated_user`) |
| `/accounts/register/` | GET/POST | create an account, then **redirect to sign-in** with a message (not logged in automatically) |
| `/accounts/logout/` | POST | sign out (POST only) |
| `/accounts/profile/` | GET/POST | update name and email |
| `/accounts/password-reset/` | GET/POST | request a reset email |
| `/accounts/password-reset/sent/` | GET | confirmation |
| `/accounts/reset/<uidb64>/<token>/` | GET/POST | set a new password (single-use link) |
| `/accounts/reset/done/` | GET | done |
| `/css/…`, `/js/…`, `/assets/…` | GET | frontend static files from `frontend/` |

### Datasets
| URL | Method | Purpose |
|---|---|---|
| `/logs/upload/` | GET | upload config: accepted types, max size |
| `/logs/upload/` | POST | multipart `file` (+ optional `name`, `description`); returns **202** with the dataset |
| `/logs/datasets/` | GET | list the user's datasets (newest first) |
| `/logs/datasets/<id>/` | GET | dataset detail |
| `/logs/datasets/<id>/status/` | GET | status, total_entries, processing_error (for polling) |
| `/logs/datasets/<id>/delete/` | POST/DELETE | delete the dataset and its file |

### Analytics
| URL | Params | Returns |
|---|---|---|
| `/logs/datasets/<id>/analytics/` | | overview (combined) |
| `…/analytics/summary/` | | total_requests, total_errors, errors_4xx, errors_5xx, unique_ips, error_rate, avg_response_size, total_bytes, date_range (start, end, duration_hours) |
| `…/analytics/status-distribution/` | date_from, date_to | counts per status code and per class |
| `…/analytics/request-trends/` | interval=hour\|day, limit (default 168, max 1000), date_from, date_to | time series from HourlyStat |
| `…/analytics/top-endpoints/` | limit (default 10, max 100), dates | most requested paths with % |
| `…/analytics/hourly-traffic/` | dates | requests per hour of day (0–23) |
| `…/analytics/method-distribution/` | | counts per HTTP method |
| `…/analytics/errors/` | | 4xx vs 5xx, top error codes |
| `…/analytics/filtered-summary/` | date_from, date_to | summary for a date range |
| `…/analytics/refresh/` | POST | rebuild the roll-up and recompute the summary |

### Explore, analysis, reports and other
| URL | Params | Purpose |
|---|---|---|
| `/logs/datasets/<id>/entries/` | page, page_size (default 25, max 100), status (all, 1xx–5xx, errors), search, date_from, date_to, ip_address, method, endpoint, status_min, status_max | paginated entries, each with a reconstructed raw line |
| `/logs/datasets/<id>/forecast/` | periods (default 24, max 168), method = moving_avg \| linear_regression \| ml | forecast + evaluation |
| `/logs/datasets/<id>/anomalies/` | sensitivity = low\|medium\|high, method = statistical\|isolation_forest | anomalies + summary + hourly series |
| `/logs/datasets/<id>/security/` | | security report |
| `/logs/datasets/<id>/report/` | format = csv\|json | file download (`logsight_report_<id>.csv/.json`) |
| `/logs/compare/` | a=<id>&b=<id> | comparison (400 if missing or non-integer, 404 if not owned) |
| `/logs/preferences/` | GET / POST JSON `{hidden_widgets, preferences}` | dashboard preferences |
| `/logs/notifications/` | unread_only | list |
| `/logs/notifications/count/` | | unread count |
| `/logs/notifications/read-all/` | POST | mark all read |
| `/logs/notifications/<id>/read/` | POST | mark one read |
| `/logs/notifications/<id>/delete/` | POST | delete one |
| `/logs/notifications/delete-all/` | POST | delete all |

---

## 8. Backend modules in detail

### 8.1 Authentication (`accounts/`)
- **Registration** uses `RegistrationForm` with Django's password validators: user-attribute similarity, minimum length, common passwords, and all-numeric. After success, the user is redirected to the sign-in page with "Account created for <username>. Sign in with your new credentials to continue." They are not logged in automatically.
- **Login** (`UserLoginView`, subclass of `LoginView`) shows one general error for a wrong username or password, so it doesn't reveal which one was wrong.
- **Logout** is POST only.
- **Password reset** uses Django's built-in views with custom templates. Email goes through Gmail SMTP when `GMAIL_APP_PASSWORD` is set; otherwise it is printed to the console. Links are single-use, and an expired link explains itself.
- **Profile** (`ProfileUpdateForm`) updates the user's details.
- **Access control:** `@login_required` on every page and API view; every query is filtered by owner; the result cache checks ownership before reading.

### 8.2 Upload and dataset management (`services/dataset_management.py`, `forms.py`)
- `LogUploadForm.clean_file`:
  - Allowed suffixes: `.log`, `.txt`, `.log.gz`, `.txt.gz`.
  - Size limit is `LOGS_MAX_UPLOAD_SIZE` (**500 MB** in settings; the form's fallback default is 100 MB).
- Files over 2 MB are streamed to disk during upload (`FILE_UPLOAD_MAX_MEMORY_SIZE = 2 MB`; `DATA_UPLOAD_MAX_MEMORY_SIZE = 4 MB`).
- `create_dataset_from_upload` creates the dataset as pending, starts the `logsight-parse-<id>` daemon thread, and returns `UploadProcessingResult`.
- `serialize_dataset` returns id, owner_id, name, file_name, uploaded_at, file_size, total_entries, status, description, processing_error.
- `delete_dataset_and_file` checks ownership, deletes the row in a transaction, and deletes the file after commit.

### 8.3 Log parser (`services/log_parser.py`)

**Format.** Apache Common/Combined, which is also Nginx's default. Example:
```
192.168.1.5 - - [17/May/2015:08:05:32 +0000] "GET /index.html HTTP/1.1" 200 3395 "http://ref/" "Mozilla/5.0"
```

**Regex `ACCESS_LOG_PATTERN`.** Captures `ip`, `timestamp`, `request`, `status` (3 digits), `size`, and the optional `referrer` and `user_agent`.
- Quoted fields allow backslash-escaped quotes.
- Extra trailing fields (some Nginx formats) are tolerated.

**Request line.**
- The method must be uppercase letters, at most 10 characters.
- The protocol is taken from the last token if it starts with `HTTP/`.
- Requests without a protocol and URLs with spaces are handled.

**Timestamp.**
- The fast path slices fixed positions (day `[0:2]`, month `[3:6]`, year `[7:11]`, time, offset) instead of using `strptime`.
- The last timestamp text/value and each UTC offset are memoised.
- Everything is converted to naive UTC.
- Unusual layouts fall back to `strptime("%d/%b/%Y:%H:%M:%S %z")`.

**Cleaning.**
- Values are cut to the column limits.
- Size `-` or non-digit becomes NULL, and huge sizes are capped.
- NUL bytes are removed (PostgreSQL rejects them).
- `-` referrer/user agent becomes NULL.
- Unrecognised lines are skipped and counted.

**Database writes.**
- `_raw_insert` builds one multi-row `INSERT INTO … VALUES (…),(…)` statement. The SQL text is cached per row count, and the rows are chunked to fit the DB parameter limit (at most 1,000 rows per statement).
- SQLite gets ISO text timestamps; other databases get aware datetimes.
- If the raw insert fails, it switches permanently to `bulk_create` for the rest of the file, so no upload is lost.

**Result.**
- `LogParseStats` records total_lines, parsed_lines, skipped_lines and inserted_entries.
- With no valid lines it fails with "The file is empty." or "No valid access-log lines were found. The file must be in Apache Common/Combined or standard Nginx access-log format."

### 8.4 Hourly roll-up (`services/rollup.py`)
- `HourBuckets.add(timestamp, ip, is_error, size)` keeps, per hour, `[requests, errors, set_of_IPs, bytes, sized]`. Bucket lookup is skipped when the timestamp object repeats. `save()` replaces the dataset's `HourlyStat` rows and marks the roll-up built in the cache.
- `hourly_rows(dataset_id, owner, date_from, date_to)` returns `{hour, total, errors, unique_ips, avg_size}` for the hours with requests.
  - It calls `ensure()`, which normally costs one cache read. Without the cache flag, it compares the roll-up total with `Dataset.total_entries` and calls `rebuild()` (TruncHour aggregation over LogEntry) if they differ.
  - If the HourlyStat table is missing (migrations not applied), it aggregates the raw entries directly.

### 8.5 Analytics engine (`services/analytics.py`)
- All aggregation is done by the database (`Count`, `Sum`, `Avg`, `Min`, `Max`, `Q` filters). Rows are never looped over in Python.
- **Functions:**
  - `get_summary_metrics`: one aggregate query.
  - `get_status_distribution`
  - `get_request_trends`: from the roll-up, hourly or daily.
  - `get_top_endpoints`: one cached list of the top 100 serves every smaller limit.
  - `get_hourly_traffic`
  - `get_method_distribution`
  - `get_error_breakdown`
  - `get_analytics_overview`
  - `get_filtered_summary`: date range; decorated with `@cached_result("filtered-summary")`.
  - `compute_and_persist_analytics`
  - `invalidate_analytics_cache`
- Date-filtered calls bypass the per-dataset caches.
- Empty datasets return safe zeros or empty lists.
- **Date-range filter (UI):** the pickers are limited to the dataset's earliest and latest dates and start empty, which means the whole log. This replaced an older behaviour where both pickers defaulted to today, which made the dashboard look empty.

### 8.6 Explore (`services/log_entries.py`)
- `get_log_entries(...)` returns `{dataset_id, items, total, page, page_size, total_pages}`.
- Default page size is 25 (maximum 100), newest first.
- Status filters: all, 1xx, 2xx, 3xx, 4xx, 5xx, errors.
- `search` is a substring match on endpoint or IP. Further filters: date range, IP, method, endpoint, status_min, status_max.
- Each item includes `raw`, a reconstructed access-log line (`_reconstruct_log_line`).
- Saved filters live in the browser's localStorage.

### 8.7 Comparison (`services/comparison.py`)
- `compare_datasets(a, b, owner)` loads, for each dataset, the summary metrics, status distribution, top endpoints and hourly traffic. Both must be owned by the user.
- **Deltas** (B compared with A):
  - `total_requests`, `avg_response_size`, `unique_visitors` as % change `(B−A)/A×100` (0 if A is 0)
  - `error_rate` as a **percentage-point** difference `B−A`

### 8.8 Reports (`services/reports.py`)
- **CSV** (`csv` module) has these sections: header (dataset, generated time), SUMMARY METRICS, TOP ENDPOINTS (rank, endpoint, count, %), STATUS CODE DISTRIBUTION, ERROR BREAKDOWN (4xx, 5xx, top error codes), DETECTED ANOMALIES (time, type, severity, value, threshold, explanation; statistical method).
- **JSON:** `report_generated_at`, `dataset_id`, `dataset_name`, `summary`, `top_endpoints` (20), `status_distribution`, `error_breakdown`, `anomalies`.

### 8.9 Notifications (`services/notifications.py`)
- Functions: `create_notification`, `get_notifications` (limit 50, unread_only), `mark_read`, `mark_all_read`, `get_unread_count`, `delete_notification`, `delete_all_notifications`.
- A notification is created when a dataset finishes processing. No emails are sent for notifications.

### 8.10 Dashboard preferences
`GET/POST /logs/preferences/` stores the hidden Overview sections in `DashboardPreference`. The frontend mirrors them in localStorage (`logsight.hiddenSections`).

### 8.11 Ownership and caching (`services/scope.py`)
- `owns(dataset_id, owner)` is one primary-key existence query.
- `entries_for(dataset_id, owner)` returns the dataset's entries, or `LogEntry.objects.none()` if the user isn't the owner. It filters by dataset id only, with no owner join, so the dataset-prefixed indexes are used.
- **`@cached_result(prefix)`** caches `fn(dataset_id, owner, *args)`. The key is `result:<prefix>:<dataset_id>:v<version>:<md5 of args>`, with a TTL of 7 days. Arguments are bound to the function signature, so positional and keyword calls share one entry. **Ownership is checked before the cache is read.**
- `bump_version(dataset_id)` retires all cached results for a dataset at once (versioned cache keys).

### 8.12 ML warm-up (`services/ml_runtime.py`, `apps.py`)
- When the server starts (the runserver worker or a gunicorn worker only, not migrate or test), `warm_up()` starts the `logsight-ml-warmup` daemon thread. It imports `sklearn.ensemble` and loads the security classifier.
- The SPA shell view also calls `warm_up()`. It runs at most once per process.

---

## 9. Machine-learning components

The common design rule: each ML feature has a simpler fallback, and every result is explained in plain language. When there is too little data, or scikit-learn or the model is unavailable, the response includes a `note` and the simpler method runs.

### 9.1 Traffic forecasting (`services/forecasting.py`)

**Input.**
- A **continuous** hourly series of request counts from HourlyStat. Missing hours are filled with 0, so "24 hours ago" is exact.
- Only the most recent 8 weeks are used (`MAX_HISTORY_HOURS = 1344`).

**Methods:**

| API key | Name | Algorithm | Band |
|---|---|---|---|
| `moving_avg` | Seasonal Pattern | Average for each hour of day (0–23) = "typical day"; each future hour uses that average × trend factor `1 + slope·(i+1)/mean` (floor 0.05) | ±20% |
| `linear_regression` | Linear Regression | Ordinary least squares `y = mx + b` (hand-written), extrapolated | ±15% |
| `ml` | Machine Learning (Random Forest) | `RandomForestRegressor(n_estimators=100, min_samples_leaf=2, random_state=42, n_jobs=1)` trained on the dataset's own history | 10th–90th percentile of the per-tree predictions |

**Random Forest features for each hour** (only data from before that hour):
- sin and cos of the hour of day (circular encoding)
- day of week, and an is-weekend flag
- lags: traffic 1, 2, 3 and 24 hours earlier
- mean of the last 6 hours, mean of the last 24 hours

**Training and prediction.**
- Training rows start after 24 hours of history.
- **Recursive forecasting:** each prediction is appended to the history and used for the next hour.
- At least **72 hours** of history are needed; otherwise the method falls back to Seasonal with a note.

**Evaluation (back-test).**
- The most recent 20% of the history is held out, bounded between 6 hours and 7 days.
- Each method forecasts those hours from the earlier data only, and is scored with **MAE** (mean absolute error) and **RMSE** (root mean squared error).
- `best_method` is the one with the lowest MAE. Needs at least 24 hours of data.
- Cached for 24 h per dataset state. A method that fell back is not scored.

**Trend.** The OLS slope ÷ mean: above +0.02 is "increasing", below −0.02 is "decreasing", otherwise "stable".

**Response:** `historical`, `forecast` (value, upper, lower, timestamp, is_forecast), `method`, `requested_method`, `note`, `trend`, `summary` (points, periods, average, peak), `evaluation` (holdout_hours, training_hours, mean_actual, best_method, results[method, label, mae, rmse]).

### 9.2 Anomaly detection (`services/anomaly_detection.py`)

**Input.** HourlyStat rows with at least one request: requests, errors, unique IPs and average size.

**Statistical method (`statistical`):**
- Computes the mean and **population** standard deviation of hourly request counts and, separately, of hourly error rates (%).
- Flags hours above **mean + k·σ**: k = **3.0 low, 2.0 medium, 1.5 high**.
- Severity, with deviation d = (value − mean)/σ: high if d ≥ 2k, medium if d ≥ 1.4k, otherwise low.
- Error-rate alerts are suppressed when the threshold is below 1%. At least 3 hours are needed.
- Types: `request_spike`, `error_rate_spike`. Explanation example: "Request count 5,210 exceeded the upper threshold 3,100 (2.0σ above mean 1,400)".

**Isolation Forest (`isolation_forest`):**
- **Features:** log1p(requests), error rate %, log1p(unique IPs), log1p(average size), log1p(requests per visitor), sin and cos of the hour of day.
- **Model:** `IsolationForest(n_estimators=200, contamination="auto", random_state=42)`, fitted on the dataset's own hours. It is unsupervised: no labels, no pre-trained model.
- **Flagging:** an hour is flagged when `decision_function` falls below a cut-off: **low −0.12, medium −0.08, high −0.05** (calibrated so that medium flags roughly the most unusual 3% of hours in a noisy log, and none in a uniformly quiet one).
- **Severity:** depth below the cut-off ≥ 0.08 is high, ≥ 0.03 is medium, otherwise low.
- **Explanation:** each feature is compared with its median using a robust spread (1.4826 × MAD). The one or two most extreme features are reported, for example "error rate 64.0% (higher than the typical 2.1%)", or "an unusual combination of otherwise normal values".
- **Type** is named after the most extreme feature: `error_rate_spike`, `request_spike`, `traffic_drop` or `unusual_pattern`.
- Needs **24 hours**; otherwise it falls back to statistical with a note.
- **Advantage:** it looks at all the features together, so it catches hours that are unusual only in combination (for example normal volume from very few visitors with mostly errors). A test shows the statistical method misses such an hour while the Isolation Forest flags it.

**Response:** `anomalies`, `summary` (total, high, medium, low), `sensitivity`, `k_factor`, `method`, `requested_method`, `note`, `model` (algorithm, trees, hours_analysed, features, score_cutoff), `historical_series`.

### 9.3 Security insights (`services/security.py`)

There are two complementary halves:
- **Behaviour rules** catch attacks that use ordinary URLs (e.g. brute force).
- **The classifier** catches malicious content in a single request, which leaves no behavioural pattern.

**Behaviour rules** (database GROUP BY queries):

| Rule | Condition | Severity |
|---|---|---|
| Possible Brute-Force Attack | the same IP and endpoint pair has ≥ **20** error responses (status ≥ 400) | high |
| Path Scanning Detected | an IP requested ≥ **15** distinct endpoints **and** ≥ **50%** of its requests were errors | medium |
| Sensitive Path Access | endpoint contains `.env`, `admin`, `wp-login`, `phpmyadmin`, `config`, `.git`, `passwd`, `wp-admin`, `shell` or `setup.php` | high |
| High Error Concentration | an IP caused ≥ **100** errors | medium |

Each finding includes up to 20 evidence rows.

**Repeat Offenders** (`multi_vector`, severity high): IPs that appear in two or more different findings, rule or classifier.

**Risk score (0–100).** Weights per finding:
- rules: brute force 20, path scanning 10, sensitive path 10, high error concentration 10
- classifier classes: sqli 20, xss 10, path_traversal 15, command_injection 20, scanner_probe 10
- multi_vector: 10

A classifier class backed by fewer than 5 requests counts half. The sum is capped at 100.

Summary text:
- **≥ 70:** "High-risk … Immediate review recommended"
- **≥ 40:** "Moderate risk … Investigation advised"
- **otherwise:** low-severity findings, or "No security threats detected in the dataset."

**Caching.** The whole report is cached per dataset **and per model-file modification time**, so a retrained model refreshes results. A report built while the classifier was unavailable is not cached.

### 9.4 Security request classifier (`ml/security_model.py`, `services/security_classification.py`)

**Classes** (key, label, severity):

| Key | Label | Severity |
|---|---|---|
| normal | Normal request | none |
| sqli | SQL injection | high |
| xss | Cross-site scripting (XSS) | high |
| path_traversal | Path traversal / file inclusion | high |
| command_injection | Command / code injection | high |
| scanner_probe | Scanner / reconnaissance probe | medium |

**Normalisation (`normalise_request`):**
- cut to 600 characters
- URL-decode up to twice (catches double encoding such as `%2527`), including `+` as a space
- lower-case
- replace every run of digits with `0`
- collapse whitespace

**Pipeline:**
- `TfidfVectorizer(analyzer="char", ngram_range=(1,4), min_df=2, sublinear_tf=True, lowercase=False, max_features=60000)`
- then `LogisticRegression(C=10.0, max_iter=2000, class_weight="balanced")`

Character n-grams detect fragments such as `' or 1=`, `<scr`, `../` and `;cat` anywhere in a URL, including spellings never seen in training. `class_weight="balanced"` offsets the much larger number of normal examples.

**Serving (`classify_dataset`):**
- Groups the dataset's entries by **distinct endpoint**, with request counts and successful (status < 400) counts. A safety cap of 200,000 distinct URLs applies.
- Scores each distinct normalised form once.
- Flags a URL when the top class is not normal **and its probability ≥ 0.70**.
- Traces up to 2,000 of the most requested flagged URLs back to client IPs, in chunks of 200.
- Per class it reports: requests, distinct URLs, successful requests (2xx/3xx answers to attacks are highlighted as worth checking first), unique IPs, the top 10 IPs, and 10 examples with confidence.
- Also reports `requests_analysed`, `flagged_requests`, `flagged_share` (%) and the model info from the metadata.
- Results are cached per dataset, entry count and model file time.
- The model is loaded once per process (thread lock) by `load_model()`. If the model file is missing or incompatible, the report still works and shows a note.

**Training (`python manage.py train_security_classifier`):**
- **Corpus** (`ml/security_corpus.py`): attack examples are generated by combining well-known payload patterns (OWASP-style) with random paths, parameter names, letter case, spacing tricks and URL-encoding levels. Normal examples are generated everyday URLs plus real URLs harvested from access logs (`data/benign_urls.txt`). Every example has a *group* (the pattern it came from).
- **Options:**
  - `--harvest-benign LOG …`: add URLs served successfully to at least 3 different clients, up to 4,000 per log. URLs that a first-pass model is ≥ 90% sure are attacks are excluded and printed.
  - `--extra-data FILE.csv`: `text,label` rows.
  - `--seed`: default 42.
- **Evaluation:** `GroupShuffleSplit` with **25% of whole patterns held out**, which measures how the model handles payloads it has never seen. The final model is then trained on all the data.
- **Outputs:** `logs/ml/security_classifier.joblib` and `security_classifier.json`.

**Shipped model (trained 2026-10-08, scikit-learn 1.9.1, seed 42):**
- Training examples: **13,373**
  - normal 9,472, sqli 728, xss 616, path_traversal 710, command_injection 804, scanner_probe 1,043
  - sources: 9,901 generated, 3,472 harvested benign URLs
- Hold-out test examples: **3,574**

| Metric | Value |
|---|---|
| Accuracy | **97.82%** |
| Macro F1 | **0.9645** |
| False-alarm rate (normal flagged as attack) | **0.35%** |
| Missed-attack rate | **5.51%** |

| Class | Precision | Recall | F1 | Test support |
|---|---|---|---|---|
| normal | 0.979 | 0.9965 | 0.9877 | 2,576 |
| sqli | 1.000 | 1.000 | 1.000 | 126 |
| xss | 1.000 | 1.000 | 1.000 | 154 |
| path_traversal | 0.9545 | 0.8832 | 0.9175 | 214 |
| command_injection | 1.000 | 0.9246 | 0.9608 | 252 |
| scanner_probe | 0.9419 | 0.9008 | 0.9209 | 252 |

**Limitation:** the test examples are generated patterns, not real attack traffic. The figures show the classifier separates the attack types it was trained on; they don't prove performance on every real log. Validation on real labelled attack logs is recommended.

---

## 10. Performance and caching design

| Problem met during development | Solution |
|---|---|
| Large files ran out of memory (an early version loaded the whole file) | Read line by line, keep a small batch list, batch inserts, stream gzip |
| Browser froze while the upload was processed in the same request | Background thread, HTTP 202, status polling with progress |
| Dashboard queries took seconds on large datasets | Compound indexes; AnalyticsSummary saved after parsing; HourlyStat built during parsing |
| Date pickers defaulted to today, so the dashboard looked empty | Pickers limited to the dataset's own date range and empty by default |
| ML pages took seconds on large datasets | Results cached per dataset and settings; security cache keyed on the model file time |
| Some servers log hostnames instead of IPs, so loading failed | `ip_address` stored as text (IPv4, IPv6 or hostname) |
| First visit after a server restart was slow | Background ML warm-up at start-up; the three analyses pre-computed when a dataset finishes; `warm_datasets` command for older datasets; Chart.js and fonts stored locally (fast, works offline) |

**Cache configuration:**
- `FileBasedCache` at `.cache/` (or `LOGSIGHT_CACHE_DIR`), timeout 7 days, up to 20,000 entries, key prefix from the database name.
- Tests use `LocMemCache`.
- Datasets don't change after parsing, so long-lived caching is safe. `bump_version` invalidates when needed.

**SQLite tuning:** `journal_mode=WAL`, `synchronous=NORMAL`, `cache_size=-131072` (128 MB), `mmap_size=512 MB`, `temp_store=MEMORY`, timeout 20 s.

**Other:** `GZipMiddleware` compresses responses. WhiteNoise serves compressed static files with hashed names.

---

## 11. Benchmark results (report Section 5.3.5)

**Set-up.**
- Development laptop: Intel Core i5-1135G7 (11th Gen), 11.8 GB RAM, Windows 11, Python 3.14, SQLite.
- Four log files, each processed **3 times** in a fresh process with an empty database; the **median** is reported.
- Each run first processed a 500-line sample so the ML libraries were loaded, as on a running server. That one-off start-up cost was about 11 s.

**Table 5.3.5(1): processing.**
| Log file | Lines | Size | Time to ready (s) | Lines/s | First run anomaly / forecast / security (s) | Peak memory (MB) |
|---|---|---|---|---|---|---|
| access.log | 2,108 | 330 KB | 1.1 | 2,328 | 0.5 / 0.9 / 0.1 | 200 |
| nginx_logs.txt | 51,462 | 6.7 MB | 95.5 | 545 | 0.7 / 1.0 / 0.3 | 201 |
| access_log_Jul95.txt (NASA) | 91,714 | 9.6 MB | 157.1 | 600 | 0.7 / 0.0 / 1.0 | 200 |
| weblog-sample.log | 300,000 | 64.5 MB | 696.7 | 551 | 3.9 / 1.7 / 5.5 | 201 |

Across all individual runs, peak memory stayed between 199 and 227 MB, so it is flat whatever the file size.

**Table 5.3.5(2): median API response times (ms).** Each API was requested 10 times after the dataset was ready, and the analysis pages were served from the cache.
| Request | access.log | nginx_logs | Jul95 | weblog-sample |
|---|---|---|---|---|
| Overview summary | 4.5 | 3.6 | 4.8 | 4.9 |
| Traffic trends | 9.8 | 11.9 | 8.4 | 12.7 |
| Explore entries (one page) | 5.8 | 8.1 | 8.2 | 8.4 |
| Anomalies (cached) | 4.8 | 5.5 | 6.2 | 7.9 |
| Forecast (cached) | 7.1 | 4.8 | 4.9 | 8.4 |
| Security insights (cached) | 5.0 | 5.1 | 5.3 | 6.7 |

All responses were under 15 ms. Caching gain on the 300,000-line file: first run 3.9 / 1.7 / 5.5 s against cached 7.9 / 8.4 / 6.7 ms, about **200–800× faster**.

**Table 5.3.5(3): published figures for existing systems.** These come from each developer's own published material (GoAccess, n.d.; AWStats, n.d.; Splunk, 2026; Kahr and Banasiak, 2024), on different hardware, and the existing tools were not run on the development PC.
- GoAccess: about 100,000 lines per second (i7-8700K, 16 GB RAM, in-memory storage).
- AWStats, Splunk and Elasticsearch (ELK) figures were also taken from their own documentation.

**Interpretation.**
- LogSight processes far fewer lines per second than GoAccess and AWStats. They only count values in memory to produce a report.
- LogSight stores every request in a database (searchable, filterable, re-analysable, comparable), builds hourly statistics and runs three ML analyses.
- Its strengths are flat memory, millisecond responses once a dataset is ready, and features the light tools lack, with far less set-up than Splunk or ELK.
- PostgreSQL and batch-size tuning are the most direct ways to speed up processing.

**Table 5.3.5(4)** compares features of LogSight with the existing systems: web UI, self-hosted, setup effort, cost, forecasting, anomaly detection, security analysis, comparison and reports.

---

## 12. Frontend (single-page application)

- **Shell.** `logs/templates/logs/app_shell.html`, rendered at `/` by `serve_frontend_index` (login required). It includes `_head.html` (favicon, `fonts.css`, `logsight.css`) and `_icons.html` (SVG sprite), then the scripts `/js/vendor/chart.umd.js?v=4.4.1`, `/js/api.js`, `/js/charts.js` and `/js/app.js` (cache-busting `?v=` query strings).
- **Sidebar.** Navigation, the dataset switcher, and the account area showing the user's email (or "View profile").
- **Routing.** Hash-based routes `overview`, `datasets`, `explore`, `forecast`, `anomalies`, `security`, `compare`, `reports`. Aliases: dashboard → overview, upload → datasets, viewer/search → explore. Handled by `parseHash`, `go` and `showRoute`.
- **State** (in `app.js`): datasets, the active dataset, summary, route, date range, hidden sections, Explore filters (`ex`), forecast settings (`fc`: default method `ml`, 24 periods), anomaly settings (`an`: default `isolation_forest`, `medium`), polling.
- **localStorage keys:** `logsight.activeDataset`, `logsight.hiddenSections`, `logsight.savedFilters`. Every read and write is wrapped in try/catch.
- **`api.js` (`window.LogSightAPI`):**
  - It is the only module that calls `fetch`. It attaches the CSRF token and normalises every response to a stable shape, so pages never null-check.
  - Methods: `getUploadConfig`, `listDatasets`, `uploadDataset`, `pollDatasetUntilComplete`, `deleteDataset`, `getDashboardSummary`, `getRequestFrequency`, `getStatusDistribution`, `getTopEndpoints`, `getTrafficPattern`, `getErrorBreakdown`, `refreshAnalytics`, `getLogLines`, `getTrafficForecast`, `getAnomalies`, `getSecurityInsights`, `compareDatasets`, `getFilteredSummary`, the notification methods, `downloadReport`, `getPreferences`, `savePreferences`.
- **`app.js` patterns:**
  - Each view has `init…` (wire events once) and `load…` (fetch and render).
  - `guard(view)` discards stale responses when the user switches quickly.
  - Each page states its **finding as a sentence first**, then shows the evidence.
  - Skeleton loaders, count-up numbers and toasts are used, and `prefers-reduced-motion` is respected.
  - `esc()` HTML-escapes all values, so malicious log content can't inject script (XSS protection).
- **"What needs attention"** (`loadSignals`) calls the anomalies (Isolation Forest, medium), forecast (ML, 24 h) and security APIs **in sequence**, not in parallel, so each row fills sooner. It shows tags such as Clear / N flagged / critical, a risk level, and Rising / Falling / Steady.
- **`charts.js` (`window.LogSightCharts`):** Chart.js wrappers for the traffic line chart, the forecast chart (recorded line, dashed forecast and band), bar and doughnut charts for status codes, hours and endpoints, and the two-dataset comparison line chart.
- **Upload UI:** drag-and-drop or file picker, then upload, then a progress poll, then a toast, then the dataset is selected.

---

## 13. Testing

**Command:** `USE_SQLITE=1 python manage.py test logs.tests`. **72 tests, all passing** (13 Dec 2026, about 40–48 s).

| File | Tests | Coverage |
|---|---|---|
| `test_log_parser.py` | 14 | combined format; common format with hostname and offset; positive offset crossing midnight; escaped quote in user agent; space in URL and unusual protocol; request without protocol; missing and oversized response size; query string kept; extra trailing fields tolerated; unrecognised lines rejected; file parsed into rows; gzip file; file with no valid lines fails with a clear reason; fallback to bulk_create when the raw insert fails |
| `test_performance.py` | 12 | parser stores one row per hour; time-based pages don't touch raw entries after parsing; trends by hour and by day; date range and hour of day; roll-up rebuilt when entries are added; pages work when the roll-up table is missing; other users see nothing; repeat analysis served from cache; invalidation retires cached results; cached results not served to other users; top endpoints computed once for every limit; entry counts avoid counting rows |
| `test_forecasting.py` | 11 | ML forecast learns the daily pattern; forecast continues from the end of the file; evaluation scores every method on the same hold-out; existing methods still work; unknown method uses default; owner scoping; endpoint accepts `ml`; login required; hours without requests filled with zero; ML falls back when history is too short; empty dataset |
| `test_anomaly_detection.py` | 9 | statistical method doesn't see the volume spike; Isolation Forest flags the odd hour; higher sensitivity never flags fewer hours; summary matches the list and the series is returned; unknown method/sensitivity use defaults; owner scoping; endpoint accepts the method parameter; login required; Isolation Forest falls back with a note on short data |
| `test_security_classification.py` | 15 | normalisation (decode, lower-case, mask numbers; double encoding; plus and whitespace; empty and very long input); corpus reproducible and covers every class; real normal URLs included; shipped model recognises each attack class; everyday requests are normal; metadata describes the shipped model; classification counts requests per class; report blends rules and classifier; an ordinary heavy visitor is not a scanner; report survives a missing model; owner scoping; endpoint live and login required |
| `test_pages.py` | 11 | auth pages render with the design system; registration sends the new user to sign-in; error for bad credentials; expired reset link explains itself; password reset sends a working link; unknown address gets the 404 page; no invite-code option on the auth pages; shell contains every view and no role data; profile update; new users can upload straight away; removed module addresses (coming-soon, redeem, invites, admin users, alerts, simulate) return 404 |

**Testing types in the report (Chapter V):**
- Unit, integration (Django test client) and validation testing: all automated, all passed.
- Functionality testing: manual, every module.
- Usability: a **heuristic evaluation** against Nielsen's ten usability heuristics. No formal user study.
- Performance and benchmark.
- Accuracy: forecasting and anomaly tests on known patterns, plus the classifier's hold-out evaluation.

---

## 14. Configuration and deployment

**Settings (`loganalytics/settings.py`):**
- `SECRET_KEY` and `DEBUG` come from the environment (`.env` via python-dotenv).
- `ALLOWED_HOSTS`: localhost, 127.0.0.1, 0.0.0.0, testserver, `logsight-web-log-analytics.onrender.com`.
- **Database selection order:** `DATABASE_URL` (dj-database-url, SSL, conn_max_age 60), then `USE_SQLITE=1` (db.sqlite3, tuned), then local PostgreSQL (`DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`).
- `TIME_ZONE = "UTC"`, `USE_TZ = True`.
- `LOGIN_URL = accounts:login`, `LOGIN_REDIRECT_URL = app-shell`, `LOGOUT_REDIRECT_URL = accounts:login`.
- **Email:** Gmail SMTP when `GMAIL_APP_PASSWORD` is set (`GMAIL_ADDRESS`), otherwise the console backend. `DEFAULT_FROM_EMAIL` is "LogSight <…>".
- `LOGS_MAX_UPLOAD_SIZE = 500 MB`, `LOGS_PARSE_BATCH_SIZE = 10000`.
- **Static:** `STATIC_ROOT = staticfiles`, WhiteNoise `CompressedManifestStaticFilesStorage`. **Media:** `media/`.
- **Logging:** console, root INFO, `logs` logger DEBUG.

**Running locally (PowerShell):**
```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:USE_SQLITE = "1"
python manage.py migrate
python manage.py runserver
```

**Management commands:**
- `migrate`, `test logs.tests`, `createsuperuser`
- `train_security_classifier`
- `warm_datasets [--dataset ID …]`: pre-computes the roll-up, the dashboard figures and the default anomaly, forecast and security results for existing completed datasets.

**Production (Render.com):**
- `render.yaml` defines a Python web service.
- `build.sh`: pip upgrade, `pip install -r requirements.txt`, `collectstatic --no-input`, `migrate`.
- Start command: `gunicorn loganalytics.wsgi:application --config gunicorn.conf.py`.
- Environment: `DEBUG=False`, `DATABASE_URL`, a generated `SECRET_KEY`, `PYTHON_VERSION=3.14`.
- `gunicorn.conf.py`: sync workers (`WEB_CONCURRENCY` or min(2×CPU+1, 4)), timeout 120 s, graceful timeout 90 s, request line limit 8190, 200 header fields, access and error logs to stdout/stderr.

---

## 15. Security measures in the application

- Django password hashing and password validators.
- CSRF protection on all POST requests; the frontend sends the token.
- POST-only logout.
- Generic login error.
- Single-use, expiring password-reset links.
- Every view requires login; every query is scoped to the owner; other users' datasets return 404; the cache checks ownership first.
- Upload extension and size validation; large uploads streamed to disk.
- All log-derived values HTML-escaped in the UI (log files are attacker-controlled input).
- NUL bytes stripped; values cut to column limits.
- `XFrameOptionsMiddleware` (clickjacking) and `SecurityMiddleware`.

---

## 16. Project history

| Branch | Content |
|---|---|
| `main` | Initial project setup with core modules |
| `version-1` | Async upload pipeline, larger file support, dataset lifecycle |
| `version-2` / `version-2.0` | Upload worker DB connection fix; self-registration |
| `version-3` | Docs (`MODULES.md`) |
| `version-4` | Top navigation, UI redesign, datasets table fixes |
| `version-5` | Deployment (Render), coming-soon route |
| `version-6` | Analytics UI update |
| `version-7` | ML security-event classification in Security Insights; ML anomaly detection and forecasting; faster parsing |
| `version-8` | Faster first visits, offline mode (local Chart.js and fonts), analytics dashboard and auth flows; registration redirects to sign-in; study guide |
| **`version-9`** | **Final.** Removed the unused Alerts module (AlertRule, Alert, alert emails), the Live Ingestion Simulator, user roles and invites (UserProfile, InviteToken, signals, pending page, redeem page, user management), and the "Coming soon" page. Migration 0012 drops the four tables. Every registered user has full access to their own datasets, and the sidebar shows the user's email. Added `PROJECT_NOTES.md`. |

Earlier v2.0 work (alerts, simulator, roles/invites) was explored and then removed to keep the scope focused. These features are not part of the final system or the report.

---

## 17. The project report (documentation)

**Files.**
- `LogSight_Report_Rewrite_v9(2).docm`: the lecturer-reviewed version; never edited.
- `LogSight_Report_Rewrite_v10.docx` / `.docm`: V9 plus additions; the latest.
- The report files are kept locally and are not in the repository.

**Formatting** (from the lecturer's version): Times New Roman 12, 1.5 line spacing, justified body text, italic centred captions, A4.

**Front matter.** Cover; Proforma for Approval of Project Proposal; Bio-data of the Proposed Guide; Certificate of the Guide; Declaration by the Candidate; Acknowledgement; Abstract (one paragraph, with the keywords Log Analytics, Web Application, Django, SQLite, Data Visualisation, Anomaly Detection, Traffic Forecasting, Security Analysis, Machine Learning); Table of Contents; List of Figures; List of Tables; List of Acronyms.

**Chapters.**
- **I. Introduction**
  - 1.1 Introduction
  - 1.2 Objectives (ten objectives: upload and background processing; dashboard; date-range filter; forecasting with seasonal, linear regression and Random Forest; anomaly detection with statistical and Isolation Forest; security with rules and a classifier; comparison; CSV/JSON reports; notifications; testing)
  - 1.3 Measurable Targets (V10)
  - 1.4 Relevance to the National Research Agenda (V10)
- **II. System Study**
  - 2.1 Introduction
  - 2.2 Literature Review (Table 2.2)
  - 2.2.1 Gap Analysis: tools built for experts; single-purpose tools; weak security analysis for small deployments; no forecasting in lightweight tools; little reporting
  - 2.3 Problem Definition
  - 2.4 Existing System: Splunk, Datadog, ELK Stack, AWStats, GoAccess, Google Analytics
  - 2.5 Proposed System
  - 2.6 System Objectives
  - 2.7 System Specifications:
    - **Hardware:** Core i3 minimum (i5 recommended), 8 GB RAM, 50 GB disk, 64-bit, internet for installing packages.
    - **Software:** Windows 10 or Ubuntu 22.04, Python 3.14, Django 6.0, SQLite (PostgreSQL supported), HTML/CSS/JS with Chart.js 4, scikit-learn 1.9, VS Code, Chrome.
- **III. System Design**
  - 3.1 Introduction
  - 3.2 System Architecture Diagram: browser, web/application, and data layers; Table 3.2 lists the layers
  - 3.3 Activity Diagram
  - 3.4 Use Case Diagram
  - 3.5 Data Flow Diagrams: Level 0, 1 and 2
  - 3.6 Sequential Diagram: upload and dashboard viewing
  - 3.7 Class Diagram
  - 3.8 Entity Relationship Diagram
  - 3.9 Input Design
  - 3.10 Output Design
  - 3.11 Table Design
  - 3.12 Component Diagram
- **IV. System Development**
  - 4.1 Introduction
  - 4.2 Module Description: 4.2.1 Authentication, 4.2.2 Dataset Upload and Management, 4.2.3 Overview, 4.2.4 Explore, 4.2.5 Traffic Forecasting, 4.2.6 Anomaly Detection, 4.2.7 Security Insights, 4.2.8 Dataset Comparison, 4.2.9 Report Generation, 4.2.10 Notifications
  - 4.3 Methodology (agile): Planning and Requirements, Design, Development, Integration and Testing, Deployment and Maintenance
- **V. System Testing**
  - 5.1 Introduction (Table 5.1 Test Plan)
  - 5.2 Test Cases: 5.2.1 Unit, 5.2.2 Integration, 5.2.3 Validation
  - 5.3 Test Plan: 5.3.1 Functionality, 5.3.2 Usability (heuristic evaluation, Table 5.3.2), 5.3.3 Performance (plus the caching paragraph in V10), 5.3.4 Accuracy, 5.3.5 Benchmark (Tables 5.3.5(1)–(4))
  - 5.4 Testing Outcomes (Table 5.4 Measurable Targets and Results in V10)
- **VI. System Implementation**
  - 6.1 Introduction
  - 6.2 Module Implementation (Modules 1–10)
  - 6.3 Module Screenshots: upload, dashboard with date filter, forecasting, anomalies, security, log viewer, comparison, notifications
  - 6.4 Coding: access control, background processing, database calculations, date-range constraints, ML forecasting, anomaly and security detection
- **VII. Problems Faced and Solutions:** 7.1.1 large files and memory; 7.1.2 browser freezing during uploads; 7.1.3 slow dashboard queries; 7.1.4 date pickers defaulting to today; 7.1.5 keeping ML results fast; 7.1.6 hostnames instead of IPs; 7.1.7 slow first visits
- **VIII. Suggestions for Project Extension**
  - 8.1 Introduction
  - 8.2 Future Work: 8.2.1 better forecasting models (SARIMA, LSTM, weighted combination); 8.2.2 richer anomaly explanations; 8.2.3 more log formats (IIS, HAProxy, JSON, a format builder); 8.2.4 full-text search; 8.2.5 scheduled reports; 8.2.6 classifier feedback and retraining; 8.2.7 expanded reporting (forecast, anomaly and security results with charts); 8.2.8 formal usability study
  - 8.3 Recommendations: 8.3.1 use PostgreSQL for larger deployments; 8.3.2 validate the classifier on real attack traffic; 8.3.3 keep the automated tests up to date
- **IX. Conclusion:** 9.1 Conclusion

**Back matter.**
- **References** (Harvard style): Abrahamsson et al. 2002; Al-Fedaghi 2021; Avison and Fitzgerald 2006; AWStats n.d.; Beck et al. 2001; Breiman 2001; Chen et al. 2021; GoAccess n.d.; Guo, Yuan and Wu 2021 (LogBERT); He et al. 2021; Kahr and Banasiak 2024; Koç et al. 2021; Landauer et al. 2023 (AMiner); Le and Zhang 2021; Liu, Ting and Zhou 2008 (Isolation Forest); Liu et al. 2022 (UniParser); Locke et al. 2022 (LogAssist); Malawi Government 2023 (National Research Agenda, V10); Meng et al. 2023 (LogSummary); Nedelkoski et al. 2020; Nielsen 1994; Object Management Group 2017 (UML 2.5.1); Oliner, Ganapathi and Xu 2012; Pedregosa et al. 2011 (scikit-learn); Splunk 2026; Sun et al. 2023; Wang et al. 2024 (TimeMixer); Yu et al. 2024; Zhang et al. 2019 (LogRobust); Zhu et al. 2023 (Loghub).
- **Appendices:**
  - Appendix 1, Input Forms with Data: Tables A1.1 Registration, A1.2 Sign-in, A1.3 Password Reset, A1.4 Log Upload, A1.5 Explore Filters, A1.6 Analysis Options.
  - Appendix 2, Sample Code: parser, Random Forest forecaster, Isolation Forest and classifier figures A2.x.
  - Appendix 3, Plagiarism Report.
  - Appendix 4, Copyright Certificate.

**V10 additions over V9** (copy-and-add only):
- results sentences appended to the abstract
- 1.3 Measurable Targets
- 1.4 Relevance to the National Research Agenda
- the caching paragraph in 5.3.3
- Table 5.4 with its introduction in 5.4
- a conclusion paragraph about targets and the pillar
- the Malawi Government (2023) reference
- TOC and List of Tables entries

**Measurable targets (1.3) and results (Table 5.4):**
| Target | Result |
|---|---|
| Process files of up to 300,000 lines at ≥ 500 lines/s | 300,000 lines processed; 545–2,328 lines/s |
| Peak memory < 250 MB for every size | 199–227 MB |
| Main-page data in < 1 s once ready | < 15 ms |
| Classifier accuracy ≥ 95% on held-out data | 97.8%, macro F1 0.96 |
| Report the error of every forecast method; detect a deliberately unusual hour | MAE and RMSE for all three methods; the unusual hour was flagged |
| Pass every automated test | all passed (70 at the time of the report, 72 now) |

**National Research Agenda (Malawi Government, 2023)** is the agenda for the Malawi 2063 First 10-year Implementation Plan (MIP-1), published by the National Commission for Science and Technology and the National Planning Commission.
- **Research Pillar 9: Economic Infrastructure.** Theme "ICT Development": innovations in ICT development and infrastructure to increase digital access and technological adoption.
- **Priority areas:** ICT infrastructure, digitisation and data management, artificial intelligence, ICT financing models.
- LogSight relates to these by helping keep ICT infrastructure reliable and secure, turning raw logs into organised data, and applying machine learning. It is free and self-hosted, which suits small organisations in Malawi.
- The agenda does **not** name cybersecurity explicitly.

**Examiner sheet** ("Project Work & Viva Voce Phase 1 – Assessment") gaps addressed in V10: the pillar statement, measurable objectives, numbers in the abstract, and the caching gains stated.

**Presentation.** `LogSight_Presentation.pptx` has 14 slides, built on a friend's template structure:
1. Title (name, registration number, programme, guide)
2. Brief Introduction
3. Module Description (10 modules)
4. UML Diagrams list
5. System Architecture
6. Class
7. Data Flow (Level 1)
8. Use Case
9. Activity
10. Sequence
11. ER
12. Modules Completed (Phase 1: core system, seven modules; Phase 2: ML and analysis, three modules)
13. Conclusion
14. Thank You

The slides mention "cybersecurity" under Pillar 9, which the official agenda does not list by name.

---

## 18. Known limitations

- **Processing speed** (545–2,328 lines/s) is far below in-memory tools, because every request is stored in a database.
- **Background processing uses threads, not a task queue** (e.g. Celery). A job running during a server restart is lost, and the safety net marks the dataset as failed.
- **The classifier is evaluated on generated patterns**, not real attack traffic.
- **No formal usability study** has been done; usability rests on the heuristic evaluation only.
- **Only Apache/Nginx combined or common formats** are supported.
- **Explore uses pattern matching** (`icontains`), not a full-text index.
- **Reports are on demand** and don't include the forecast or security results.
- **Benchmark limits:** run on SQLite on a laptop; the existing tools were compared using published figures only.
- **Timestamps are stored and shown in UTC.**

---

## 19. Glossary

| Term | Meaning |
|---|---|
| Access log | Server file with one line per HTTP request |
| Combined Log Format | IP, identity, user, [time], "request", status, size, "referrer", "user agent" |
| Status codes | 2xx success, 3xx redirect, 4xx client error, 5xx server error |
| Dataset | One uploaded log file and its parsed entries |
| ORM | Django object-relational mapper |
| Migration | Versioned database schema change |
| Service layer | Business logic kept separate from the views |
| HTTP 202 / 409 | Accepted, still processing / conflict (dataset not ready) |
| Streaming | Processing data piece by piece without loading it all |
| Batch insert | Many rows in one INSERT statement |
| Compound index | Index on several columns, e.g. (dataset, timestamp) |
| Roll-up | Pre-aggregated totals (HourlyStat) |
| Versioned cache key | A version number in the key retires old results at once |
| Random Forest | Ensemble of decision trees whose predictions are averaged |
| Lag feature | A past value used as model input |
| Recursive forecast | Each prediction is fed back in for the next step |
| MAE / RMSE | Mean absolute error / root mean squared error |
| Isolation Forest | Unsupervised outlier detector that isolates points with random splits |
| μ + k·σ | Mean plus k standard deviations: an outlier threshold |
| MAD | Median absolute deviation (a robust spread) |
| TF-IDF | Term frequency × inverse document frequency weighting |
| Character n-gram | Sequence of n characters |
| Logistic Regression | Linear classifier that outputs class probabilities |
| Precision / Recall / F1 | Correct share of flagged items / share of real items found / their harmonic mean |
| Macro F1 | F1 averaged equally over classes |
| Group hold-out | Test split that keeps whole groups (patterns) out of training |
| SQLi / XSS / Path traversal / Command injection | Database injection / script injection / `../` file access / OS command execution attacks |
| Scanner probe | Automated reconnaissance request (e.g. looking for `/wp-login.php`) |
| CSRF | Cross-site request forgery |
| WSGI / Gunicorn / WhiteNoise | Python web interface / production server / static file server |
| SPA | Single-page application |
