---
title: "JobHunter — Autonomous Job Application Pipeline"
client: "Personal"
date: "2025-05"
category: "personal"
type: "Autonomous Pipeline · Browser Automation · LLM"
description: "End-to-end autonomous job pipeline: LinkedIn + ATS scraping → keyword gating → SQLite dedup → multi-model LLM match scoring → tailored CV & cover-letter PDF generation → automated email dispatch. Zero manual intervention from discovery to application."
stack: ["Node.js", "Playwright", "OpenRouter", "SQLite", "node-cron", "Winston"]
icon: "🎯"
thumbClass: "thumb-jobhunter"
image: ""
---

## 1. Project Identity

**JobHunter** is a fully autonomous job-search and application pipeline. It periodically scans LinkedIn and company ATS boards, filters out irrelevant and already-seen listings, scores each remaining job against a candidate profile using LLM reasoning, and — for high-match roles — generates a tailored CV + cover letter and dispatches the application automatically.

The design goal: **zero manual intervention from job discovery to application submitted**, while keeping AI token spend minimal through cheap pre-filters that run before any LLM call.

## 2. The Pipeline (9 Stages)

```
LinkedIn Scanner + ATS API Fetch
      │
      ▼
[1] Title Filter (positive / negative keywords)      rejected → discard
      ▼
[2] Description Fetch (HTML → text, max 15,000 chars) failed/empty → discard
      ▼
[3] Remote / Region Pre-Filter                       on-site foreign → discard
      ▼
[4] Deduplication (SQLite — URL + company/title)     already seen → skip
      ▼
[5] AI Evaluation via OpenRouter (model rotation)
      ▼
[6] Score Threshold
      ├── ≥ threshold → pending_generation
      └── < threshold → rejected_low_score
      ▼
[7] Document Generation (CV PDF + Cover Letter PDF)
      ▼
[8] Email Dispatch (SMTP or Outlook Web automation)
      ▼
[9] Status Persistence (applied / manual_apply_needed / email_failed)
```

### Stage 1 — Multi-Source Discovery

Two complementary collectors feed the pipeline:

| Source | Mechanism |
|--------|-----------|
| **LinkedIn Scanner** | `playwright-extra` + stealth plugin, persistent authenticated session (Edge channel), infinite scroll, past-24h filter (`f_TPR=r86400`), keyword × location search |
| **ATS API Fetch** | Direct JSON API calls to Greenhouse, Ashby, and Lever job boards — ATS type auto-detected from each company's `careers_url` |

ATS detection patterns:

| ATS | Detection | Endpoint |
|-----|-----------|----------|
| Greenhouse | `boards.greenhouse.io/<slug>`, `job-boards.greenhouse.io` | `boards-api.greenhouse.io/v1/boards/<slug>/jobs` |
| Ashby | `jobs.ashbyhq.com/<slug>` | `api.ashbyhq.com/posting-api/job-board/<slug>` |
| Lever | `jobs.lever.co/<slug>` | `api.lever.co/v0/postings/<slug>` |

Up to **15 companies are fetched concurrently**; unrecognized boards are silently skipped. Tracked companies are fully config-driven (`config/portals.yml`), including a `websearch` fallback method for companies without a public ATS API.

### Stage 2 — Title Filter (Zero-Cost Gate)

Each job title is checked against two keyword lists. A job passes **only if** it matches ≥1 positive keyword **and** 0 negative keywords:

```yaml
title_filter:
  positive: [Backend, Golang, Node, Software Engineer, Platform Engineer, ...]
  negative: [Junior, Intern, Frontend, iOS, Android, Data Scientist, QA, Casino, ...]
  seniority_boost: [Senior, Lead, Principal, Staff]
```

This discards irrelevant roles before any HTTP fetch, protecting both bandwidth and AI credits.

### Stage 3 — Description Fetch

Cleared jobs have their full page HTML fetched **concurrently (up to 10 requests)** with:

- Random **200–500 ms jitter** between requests to avoid bot detection
- In-memory HTML stripping (`<style>`, `<script>`, tags removed) to extract plain text
- **Truncation at 15,000 characters** to stay within model token limits

### Stage 4 — Remote / Region Pre-Filter

Before any LLM call, a keyword check runs across `title + location + description`:

```
accepted if: contains "remote" OR "indonesia" OR "anywhere" OR "wfa"
```

Purely on-site foreign roles are dropped here — the last cheap gate before paid inference.

### Stage 5 — Deduplication (SQLite)

Every surviving job is checked against the local `data/jobhunter.sqlite` database. A job is considered known if its **URL** or its **(company, title)** combination already exists, preventing redundant AI evaluations across repeated hourly runs.

### Stage 6 — AI Evaluation with Model Rotation

Each unique job is scored by `matcher.mjs` via the OpenRouter API. The payload combines the base CV (`templates/cv.md`), the candidate profile (`config/profile.yml`), the prompt templates (`config/prompt.yml`), and the job's company / title / description.

The model is instructed to return a structured JSON verdict:

```json
{
  "match_score": 87,
  "reasons": ["matches 11+ years .NET experience", "distributed systems background aligns"],
  "gaps": ["Kubernetes not explicitly mentioned at production scale"],
  "tailored_summary": "Senior Backend Engineer with 11+ years of experience...",
  "tailored_skills": ["C#", ".NET", "Golang", "Distributed Systems"],
  "cover_letter_snippet": "I am writing to express my strong interest in..."
}
```

**Model rotation** works as a sticky cache over a pool of 16 free-tier models across three tiers plus an `openrouter/auto` last resort. A model is used until it fails (HTTP 429, 25-second timeout, or any error), at which point the next model is promoted. When the pool is exhausted, it reloads and cools down before retrying — so the pipeline keeps running on free inference without manual key rotation.

### Stage 7 — Score Threshold & Persistence

`index.mjs` applies a configurable `MATCH_THRESHOLD` (default `80`) to the returned score:

| Score | Outcome | DB Status |
|-------|---------|-----------|
| **≥ threshold** | Excellent fit — queued for document generation | `pending_generation` |
| **< threshold** | Low fit — recorded but not actioned | `rejected_low_score` |

In `--dry-run` mode nothing is written to the database; scores and verdicts are logged to console only.

### Stage 8 — Document Generation

For every job meeting the threshold, `generator.mjs` creates a **per-job output folder** containing:

- `job_description.md` — the raw posting plus the AI evaluation (reasons, gaps, tailored summary)
- `cv_mas-muhammad_{company}.pdf` — CV rendered from an HTML/CSS template with AI-tailored content
- `cover_letter_{company}.pdf` — cover letter built from the AI's `cover_letter_snippet`

PDFs are produced by rendering the HTML templates through headless Chromium, then linked back to the job record in the database.

### Stage 9 — Email Dispatch

When `AUTO_SEND_EMAIL=true`, the pipeline dispatches the application through one of two `MAIL_PROVIDER` strategies:

1. **SMTP** — traditional sending via `nodemailer`.
2. **Browser (Outlook Web)** — Playwright automation over an authenticated Outlook session using a **shared persistent browser context**, the most reliable path when SMTP deliverability is blocked.

Between sends the pipeline applies a randomized delay to avoid provider throttling. Outcomes are persisted as `applied`, `manual_apply_needed` (no recruiter email found), or `email_failed`.

## 3. Status Lifecycle

| Status | Meaning |
|--------|---------|
| `pending_review` / `pending_generation` | Scored, awaiting document generation or human review |
| `generated` | PDFs created; auto-send disabled |
| `applied` | Email dispatched successfully |
| `manual_apply_needed` | No recruiter email found — requires manual submission |
| `email_failed` / `generation_failed` | Downstream failure, recorded with error notes |
| `rejected_low_score` | Below match threshold |

## 4. Key Engineering Decisions

- **Cheap gates before expensive inference** — title, region, and dedup filters run before any LLM call, cutting token spend dramatically.
- **Sticky multi-model rotation** — resilient free-tier inference with automatic failover and cool-down instead of hard rate-limit failures.
- **One persistent browser session for two jobs** — the same authenticated context serves both LinkedIn scanning and Outlook email dispatch, sidestepping SMTP auth and bot-detection issues.
- **Idempotent by design** — URL + (company, title) dedup makes repeated hourly runs safe.
- **Dry-run first** — `npm run dev` executes the full pipeline without committing, ideal for tuning selectors or onboarding a new portal.

## 5. Tech Stack

| Component | Technology |
|-----------|-----------|
| Runtime | Node.js (ESM) |
| Browser Automation | Playwright + `playwright-extra` stealth plugin |
| LLM API | OpenRouter (16-model rotating pool) |
| Storage | SQLite (`sqlite3`) |
| Scheduling | `node-cron` (hourly daemon) |
| Email | `nodemailer` (SMTP) / Outlook Web automation |
| Config | `js-yaml` (portals, profile, prompts) |
| Templating | `marked` (Markdown → HTML → PDF) |
| Logging | Winston (rotated logs) |

## 6. CLI Commands

```bash
npm run setup     # install Playwright browsers
npm run login     # one-time LinkedIn / Outlook session auth
npm run dev       # full pipeline, dry-run (no DB writes)
npm run scan      # single scan, commit to SQLite
npm run start     # hourly daemon (node-cron)
npm run retry     # retry previously failed jobs
```

## 7. Operational Notes

- Matches are inspectable directly in `data/jobhunter.sqlite` (any SQLite viewer) under the `applications` table.
- All secrets and model lists live in `.env` — never committed.
- A `TEST_EMAIL` redirect variable allows safe end-to-end verification without sending to real recruiters.
