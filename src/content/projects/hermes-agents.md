---
title: "Hermes Agents — AI Test Automation"
client: "Kano Solution"
date: "2026"
category: "corporate"
type: "Test Automation · AI Agents"
description: "AI-powered QA automation pipeline with two parallel strategies: deterministic test-case-based testing and project-scope automation. Integrated with GitLab — every issue tested end-to-end (UI + API 1:1), then auto-closed on pass or reopened with bug report on failure."
stack: ["Node.js", "AI Agents", "LLM-driven", "GitLab API", "Playwright", "Automation"]
icon: "🤖"
metrics: ["UI + API 1:1 verification", "Hourly GitLab-driven QA"]
thumbClass: "thumb-jobhunter"
image: "/gallery/hermes-kanban-testcase.png"
---

---

## 1. Project Identity

**Hermes Agents** is an AI-powered QA automation pipeline built alongside the Kano POS system — a 259-endpoint, 11-module Laravel backend with a Next.js frontend. Rather than relying solely on manual regression testing or flat script execution, Hermes employs **two complementary automation strategies** working in parallel: **test-case scenario automation** (deterministic, documented scenarios) and **project-scope automation** (adaptive testing across all features based on deep system knowledge). Every issue labeled `Done` is tested end-to-end — UI verified 1:1 against raw API responses — then auto-closed on pass or reopened with a detailed bug report on failure.

## 2. Dual Automation Strategies

### 2.1 Test Case Scenario Automation — Deterministic Verification

Pre-documented test cases define the gold standard — expected inputs, exact steps, and guaranteed outcomes. This strategy ensures every critical user journey is covered systematically.

- **39 standardized test-case documents** — one per application page — in fixed 8-column format (Step, Description, Iteration, Expected, Actual, Result, Evidence, Defect ID)
- Split into **UI/UX test cases** and **API test cases** per page
- Each case maps directly to GitLab issues (#42–#80), tracked by a Master Control issue with status tables (Done / In Progress / Open)

Test cases are not static; they are **versioned, linked to commits**, and regenerated hourly as the product evolves. When a new feature lands, its corresponding test cases are created or updated before development work is marked complete.

<div class="mt-4 rounded-xl border-2 border-ink bg-paper shadow-brutal-sm p-4">
<img src="/gallery/hermes-kanban-testcase.png" alt="Hermes Agent test case documentation" class="rounded-lg border border-ink/10">
</div>

### 2.2 Project Scope Automation — Adaptive Coverage Testing

Beyond scripted test cases lies deeper automation: testing the entire project surface based on comprehensive system knowledge rather than predefined checklists. This catches edge cases no document could anticipate.

- **95 end-to-end scenarios** covering all 56 application pages and 259 API endpoints
- Tests run against the actual running system — not just what the spec says, but what the code actually does
- Cross-checks every displayed UI value against raw API JSON responses, identifying mismatches between documentation and reality
- Verifies pagination, empty states, error boundaries, concurrent operations, and edge-case user flows

The agent understands the domain: how inventory moves from purchase to sale, how approval workflows cascade through levels, how accounting entries must balance. It tests accordingly.

Each automated run produces a structured result in Kanban format — test cases organized by status with clear pass/fail visibility. Failed tests surface exact errors (HTTP mismatch, UI-API desync, empty-state bugs) while passing tests are logged for audit trail.

<div class="grid grid-cols-1 gap-4 mt-4 sm:grid-cols-2">
<img src="/gallery/hermes-kanban-failed.png" alt="Hermes Agent test result kanban - failed tests" class="rounded-xl border-2 border-ink shadow-brutal-sm">
<img src="/gallery/hermes-kanban-passed.png" alt="Hermes Agent test result kanban - successful tests" class="rounded-xl border-2 border-ink shadow-brutal-sm">
</div>

## 3. How It Works

### 3.1 The Three-Pipeline System

```
┌─────────────────┐
│  GitLab Issues  │ ← Label "Done" triggers workflow
│   (Project 565) │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────┐
│ 1. UI/UX Tester (hourly cron)                           │
│    • Logs into dev UI                                   │
│    • Runs scenarios (from test cases OR project scope) │
│    • Cross-checks UI vs API 1:1                         │
│    • Captures screenshots                              │
│    • Uploads evidence to GitLab                        │
│    • Posts verdict comment                             │
└────────────────┬─────────────────────────────────────────┘
                 │
                 ├─ PASS ───────────────────────────► CLOSE + appreciate
                 ├─ UI bug ─────────────────────────► REOPEN + label + screenshot
                 ├─ Backend error ──────────────────► REOPEN + "Backend Issue"
                 ├─ No data (0 rec) ────────────────► KEEP OPEN + seed request
                 └─ Questions ──────────────────────► Reply Bot handles

┌──────────────────────────────────────────────────────────┐
│ 2. Comment Reply Bot (hourly cron)                      │
│    • Monitors issue comments                           │
│    • Replies to unanswered questions via API           │
│    • Anti-spam rules (skip self/system notes)         │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ 3. Sync & Test Case Generator (hourly cron)            │
│    • Updates Master Control issue (#89) status tables  │
│    • Keeps GitLab ↔ internal tracking in sync          │
└──────────────────────────────────────────────────────────┘
```

### 3.2 Automated Reporting

- Screenshots captured during testing are uploaded and embedded directly in the GitLab comment.
- Every decision leaves a full audit trail: comments, screenshots, label changes, and state changes.

### 3.3 Anti-Spam Comment Handling

The reply bot never replies to itself, skips system notes, skips already-answered questions, and skips informational messages — only genuinely unanswered questions get a reply (max 3 per run).

## 4. Bugs Caught (Real Findings)

| Area | Finding |
|------|---------|
| Reports (3 issues) | Export Excel returned **HTTP 405** — frontend & spec sent `POST`, backend only accepted `GET` |
| Receivables spec | Documented endpoint returned **404**; the real endpoint was verified via OpenAPI + live calls |
| Stock API | `GET /stock` was forced to `per_page=100` — pagination loop required |
| POS item click | Toast "Stok kosong" despite available stock — client-side stock map out of sync with API |
| Journal list | "Lihat Detail" button unbound — API returned 200 OK, UI handler missing |
| Empty data | Several modules had 0 records — flagged as backend issues with seed-data requests |

### Live Defects Tracked per Run

Every run also tracks defects inline alongside passing tests. Here are representative examples caught during automation runs:

- **#134**: Purchase cancel on completed transaction returns **HTTP 500** instead of voiding. Draft cancellation works fine, but post-approval void fails silently with `InvalidArgumentException`.
- **#135**: Price calculation endpoint `POST /purchases/calculate` returns **404**; discount header `DSC-ALL-01` silently ignored — subtotal 60,000 yields total_discount = 0.
- **#136**: Concurrent `POST /purchase` requests produce **[201, 500]** — race condition on document counter prevents safe parallel execution despite pessimistic locking.

## 5. Kanban Reporting Workflow

After each automated run, results are posted back to GitLab as structured kanban issues — one per application module tested. Each issue follows a fixed 8-column format covering both UI/UX and API/integration dimensions.

### Sample Output: Purchases Module Test Report

Below is a truncated example of the actual output generated by Hermes Agents for the **Purchases (Transaksi Pembelian)** module. Every step produces verifiable evidence: HTTP status codes, API response bodies, and screenshot uploads to GitLab.

<div class="mt-4 overflow-x-auto rounded-xl border-2 border-ink bg-paper p-4 shadow-brutal-sm">
<table class="min-w-full text-xs leading-relaxed">
<thead><tr class="bg-accent/10 text-accent-deep"><th style="width:4rem">Step</th><th>Description & Data</th><th>Iteration</th><th>Expected</th><th>Actual</th><th>Result</th><th>Evidence</th><th>Defect</th></tr></thead>
<tbody>
<tr><td>1.1</td><td>Akses halaman transaksi Pembelian</td><td>1</td><td>List & form ter-render tanpa error</td><td>Paginasi list + filter, form lengkap; console JS = 0</td><td>✅ PASS</td><td><code>GET /purchases → 200</code></td><td></td></tr>
<tr><td>1.2</td><td>Kalkulasi qty × harga pada form</td><td>1</td><td>Subtotal & PPN dihitung otomatis presisi</td><td>2×5000=10.000, PPN=1.100, GT=11.100</td><td>✅ PASS</td><td><code>POST /purchase → 201</code></td><td></td></tr>
<tr><td>1.7</td><td>Void purchase yang sudah completed</td><td>1</td><td>Status berubah Void, jurnal direversal</td><td>**HTTP 500**, InvalidArgumentException, status tetap *completed*</td><td>❌ FAIL</td><td><code>POST /purchase/2996/cancel → 500</code></td><td>#134</td></tr>
<tr><td>2.2</td><td>Price list & discount resolution API</td><td>1</td><td>HTTP 200, kalkulasi bertingkat</td><td>**Endpoint 404**, diskon DSC-ALL-01 diabaikan (discount=0)</td><td>❌ FAIL</td><td><code>POST /purchases/calculate → 404</code></td><td>#135</td></tr>
<tr><td>2.3</td><td>Pessimistic lock concurrent test</td><td>1</td><td>Dua request paralel aman, hanya 1 lolos</td><td>**[201, 500]** — salah satu gagal race condition counter</td><td>❌ FAIL</td><td><code>2x POST /purchase → [201,500]</code></td><td>#136</td></tr>
<tr><td>2.4</td><td>Auto-journal generation (gross method)</td><td>1</td><td>Jurnal balance Debit=Kredit otomatis</td><td>DR=11.100 persediaan + DR=1.100 PPN = CR=11.100 hutang ✓</td><td>✅ PASS</td><td><code>GET /journal/3057 balanced=true</code></td><td></td></tr>
</tbody>
</table>
<p class="mt-3 text-[0.65rem] text-ink-mute italic">Full table contains 8 steps across UI/UX and API categories — shown here as representative sample.</p>
</div>

### Structure of GitLab Kanban Issues

Each run creates kanban issues organized by module with three columns:
- **PASS** — steps that passed with full evidence attached
- **FAIL** — steps that surfaced bugs, linked to their defect IDs
- **Not Applicable** — edge cases confirmed non-applicable (e.g., negative-stock check on purchase transactions, which inherently increases stock)

Screenshots captured by Playwright are uploaded directly to the GitLab issue via `POST /projects/{id}/uploads`, creating permanent visual evidence tied to every failing step.

## 6. Business Impact

- **From manual to hourly automated**: regression testing that previously ran per-issue by hand now runs automatically every hour.
- **Bug feedback loop: days → real-time** — verdict + screenshot + @mention land on the right developer's desk within minutes.
- **6+ backend & UI bugs** caught and documented before release.
- **Empirical API verification** — multiple spec errors (404 endpoints, wrong HTTP methods) discovered by testing reality instead of trusting documentation.
- **Full audit trail** — every test decision is permanently recorded in GitLab.
