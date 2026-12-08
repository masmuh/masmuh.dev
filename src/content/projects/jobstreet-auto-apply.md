---
title: "JobStreet Auto-Apply — In-Portal Application Bot"
client: "Personal"
date: "2026"
category: "personal"
type: "Browser Automation · LLM · Direct Portal Apply"
description: "Standalone multi-portal pipeline: parallel JobStreet + LinkedIn Easy Apply scanning, deterministic filters (location/salary), self-hosted LLM matching (≥75%), automated in-portal form submission with conservative rate limits and mandatory dry-run review."
stack: ["Node.js", "Playwright", "Self-hosted LLM Gateway", "SQLite", "YAML Config"]
icon: "🤖"
thumbClass: "thumb-jobhunter"
image: ""
---

## 1. Project Identity

**JobStreet Auto-Apply** is a standalone automation system that scans JobStreet (Indonesia + Malaysia multi-site) and LinkedIn (Easy Apply only, remote-filter active) in parallel, applies deterministic filters before any LLM call, scores matches against a candidate profile using a self-hosted OpenAI-compatible gateway, and — for high-confidence matches — submits the application directly inside the portal’s native form.

Design goal: **reduce manual job-search effort to near-zero while keeping automation safe and reviewable** — conservative attempt caps, randomized jitter, visible browser, and a mandatory dry-run phase before any real submission.

## 2. Architecture (Parallel Multi-Portal)

```
┌─────────────────────────────────────────────────────────────┐
│  PORTALS=jobstreet,linkedin  →  Promise.all per portal      │
│  (shared persistent browser context, shared attempt counter)│
└─────────────────────────────────────────────────────────────┘
      │                    │
      ▼                    ▼
┌─────────────┐    ┌─────────────┐
│  JobStreet  │    │  LinkedIn   │
│  (scan +    │    │  (scan +    │
│   apply)    │    │   apply)    │
└──────┬──────┘    └──────┬──────┘
       │                  │
       └────────┬─────────┘
                ▼
        ┌───────────────┐
        │  Dedup (SQLite) │
        │  URL / company+role │
        └───────┬───────┘
                ▼
        ┌───────────────┐
        │  AI Match     │
        │  (≥75%)       │
        └───────┬───────┘
                ▼
        ┌───────────────┐
        │  In-Portal    │
        │  Apply        │
        └───────────────┘
```

### Portal Registry (`src/portals.mjs`)
- Each portal registers `{ scan, apply, ensureLogin, configKey, requiresLogin }`.
- Active portals controlled by env `PORTALS` (e.g., `PORTALS=jobstreet,linkedin`).
- Both run in **parallel** with independent browser pages inside one persistent context, sharing the global `JOBSTREET_MAX_APPLICATIONS_PER_RUN` cap (default 5).

---

## 3. JobStreet Scan (`src/scanner.mjs`)

- **Primary**: Intercepts the private GraphQL endpoint `/api/chalice-search/...` for structured job data (title, company, location, salary, jobId, applyUrl).
- **Fallback**: DOM parsing when API is unavailable.
- **Multi-site support**: Config-driven `sites[]` in `config/jobstreet.yml`:
  - Indonesia (`www.jobstreet.co.id` + `/id` locale)
  - Malaysia (`my.jobstreet.com`, no locale prefix)
- **Concurrency**: Detail-page enrichment runs in parallel (configurable `JOBSTREET_DETAIL_CONCURRENCY`).

---

## 4. LinkedIn Scan (`src/scanner_linkedin.mjs`)

- **Easy Apply only** (`f_AL=true` + `f_WT=2` remote filter in search URL).
- **HTML payload intercept**: Listens for the streaming `/jobs/search-results` response (~4 MB), then regex-extracts **~25 job cards per page** (id, title, company, location) **without opening each detail page**.
- **Remote filter active**: Only jobs whose combined text contains `remote`, `WFH`, `WFA`, `work from home`, or `jarak jauh` proceed.
- Requires one-time manual login (`npm run login:linkedin`) to establish the `li_at` session cookie.

---

## 5. Deterministic Filters (Zero-Cost, Before LLM)

Filters run **before any AI call** to protect token budget and enforce hard rules:

| Filter | Rule |
|--------|------|
| **Title** | Negative keywords: `Junior`, `Intern`, `Frontend`, `iOS`, `Android`, `Data Scientist`, `QA`, `Casino`, `Gambling`, etc. |
| **Location** | `remote` / `WFH` / `WFA` / `jarak jauh` → **pass anywhere** (including foreign).<br>Onsite / Hybrid → **only East Java & Yogyakarta** (Surabaya, Malang, Sidoarjo, Yogyakarta, Sleman, etc.).<br>Foreign onsite/hybrid → **reject**. |
| **Salary** | Parse monthly IDR against a configurable floor (`salary.min_monthly_idr`, private).<br>MYR salaries converted via AI-updated rate (`src/currency.mjs` → `config/jobstreet.yml → currency_rates.MYR`).<br>If **max salary** < floor → reject. Unspecified salary → keep for AI. |
| **Dedup** | SQLite: skip if URL or `(company, role)` already processed. `portal` column tracks source. |

---

## 6. AI Matching (`src/matcher.mjs`)

- **Endpoint**: Self-hosted OpenAI-compatible gateway (local inference server).
- **Threshold**: `MATCH_THRESHOLD` (default **75**).
- **Input**: Candidate profile (`config/profile_jobstreet.yml`), CV (`templates/cv.yml`), prompt policy (`config/prompt_jobstreet.yml`), job details.
- **Output JSON**:
  ```json
  {
    "match_score": 87,
    "fit_analysis": "Backend distributed systems aligns; .NET 13yr exp matches",
    "recruiter_email": "hr@company.com",
    "cover_letter_snippet": "I am writing to express..."
  }
  ```
- **Resilience**: SSE parsing (`data: [DONE]`), reasoning-model token handling (`AI_MAX_TOKENS`), automatic retry, graceful degradation on empty content.

---

## 7. In-Portal Auto-Apply

| Portal | Flow | Safeguards |
|--------|------|------------|
| **JobStreet** (`src/auto_apply.mjs`) | Click Apply → select CV → optional cover letter → Continue → Submit. Detects: already applied, external link, expired session, unexpected popup. | Screenshots saved to `output/screenshots/` on failure. |
| **LinkedIn** (`src/auto_apply_linkedin.mjs`) | Easy Apply modal → multi-step walk (Next → Review → Submit) → fill cover letter if present → Submit. Detects: missing Submit button → safe fail + screenshot. | Same screenshot policy. |

**Global caps:**
- `JOBSTREET_MAX_APPLICATIONS_PER_RUN` (default 5) — shared counter across both portals.
- Random jitter: JobStreet **8–20 s**, LinkedIn **15–35 s** between submits.
- Browser **visible** (`JOBSTREET_HEADLESS=0`) during apply for human oversight.
- Mandatory dry-run review before any `--apply` run.

---

## 8. Auth & Session Management

| Portal | Mechanism |
|--------|-----------|
| **JobStreet** | Hybrid auto-login via Auth0 (`src/auth.mjs`). Handles OTP/CAPTCHA challenge → falls back to manual `npm run login`. Session persisted to `data/browser_session/`. |
| **LinkedIn** | Checks `li_at` cookie validity (`src/auth_linkedin.mjs`). Auto-login not implemented (anti-bot risk) → manual `npm run login:linkedin` required once. |

---

## 9. Currency Auto-Update (`src/currency.mjs`)

- On first pipeline run of the day, queries the LLM for current **MYR → IDR** rate.
- Stores rate + `updated_at` in `config/jobstreet.yml → currency_rates`.
- Used by `parseMonthlyIdr()` to convert foreign-currency postings into IDR before the salary floor check.
- Falls back to the last stored rate if the AI call fails.

---

## 10. Status Lifecycle (SQLite `data/jobhunter.sqlite`)

| Status | Meaning |
|--------|---------|
| `rejected_low_score` | AI score < 75 |
| `matched_dry_run` | ≥ 75, dry-run only |
| `applied` | Submitted in-portal (JobStreet / LinkedIn) |
| `applied_already` | Platform reports already applied |
| `ignored_external` | External apply link — skipped (config: ignore external) |
| `login_needed` | Session expired; auto-login attempted; if fails → run `npm run login` |
| `apply_failed` | Automation error — screenshot in `output/screenshots/` |
| `needs_answers` | Screening questions block wizard — fill `config/screening_answers_jobstreet.yml` or answer manually |
| `job_closed` | Posting closed / no longer advertised |
| `pending_review` | Exceeded per-run attempt cap |

---

## 11. Extra Capabilities

- **Profile / Career Auto-Update** (`src/update_profile.mjs`, `src/update_career.mjs`): Optional modules to sync LinkedIn/JobStreet profile sections from local config (dry-run + apply modes).
- **Smoke Test** (`npm run smoke`): Quick scan without login/AI to verify selector/API intercept health.
- **Unit Tests** (`scratch/`): `test_location_filter.mjs` (Jatim/Jogja + remote logic), `test_matcher_live.mjs` (SSE parser + live evaluate).

---

## 12. CLI Commands

```bash
npm run setup             # install Playwright Chromium
npm run login             # manual JobStreet login (once)
npm run login:linkedin    # manual LinkedIn login (once, required for Easy Apply)

# JobStreet only
npm run dry               # scan + AI match (no DB write, no apply)
npm run scan              # scan + match, save ≥75% to SQLite
npm run apply             # scan + match + auto-apply

# LinkedIn only (Easy Apply, remote filter active)
npm run dry:linkedin
npm run scan:linkedin
npm run apply:linkedin

# Both portals in parallel
npm run dry:all
npm run scan:all
npm run apply:all
```

---

## 13. Responsible Automation Notes

- **Conservative caps**: Max 5 applications per run across all portals; randomized jitter.
- **Mandatory dry-run**: Default mode is preview-only; `--apply` requires explicit flag.
- **Human-in-the-loop**: Browser remains visible; screenshots on every failure for post-mortem.
- **No credential storage**: `.env` in `.gitignore`; session cookies in `data/browser_session/` (local only).
- **External links ignored**: Both portals skip non-native apply links (no cross-site navigation).

---

## 14. Tech Stack

| Component | Technology |
|-----------|-----------|
| Runtime | Node.js (ESM) |
| Browser Automation | Playwright + `playwright-extra` stealth plugin, `msedge` channel |
| LLM API | Self-hosted OpenAI-compatible gateway (local) |
| Storage | SQLite (`sqlite3`) |
| Config | `js-yaml` (portals, profile, prompt, salary, currency) |
| Logging | Winston (rotated daily logs) |
| Scheduling | Manual / cron-wrapped `npm run apply:all` |