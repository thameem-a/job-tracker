# Job Application Tracker (Local-First) — Design Spec

Date: 2026-12-21
Status: Approved (user)

## Overview

An open-source, local-first job application tracker. Users apply for jobs as normal; the tracker watches Gmail, detects job-related emails automatically, extracts structured application data, and maintains a local recruitment pipeline with minimal manual intervention.

## Goals

- Automatically track job applications from incoming Gmail emails (no manual fetch per application).
- Classify job-related emails and extract company/role/status/metadata.
- Match updates (recruiter replies, interview invites, rejections, offers) to the original application and update its stage.
- Store everything locally in SQLite and expose it via a simple CLI (web UI later).
- Keep PII off third-party LLM calls by masking before send.

## Non-goals (v1)

- Cloud-hosted push webhook / Google Pub/Sub infrastructure (use a local polling watcher).
- Web UI (planned next; CLI first).
- Outlook/IMAP providers (planned later; Gmail first).
- Background installer/service manager (user runs `watch`; can add launchd/cron docs later).
- Cloud DB, multi-user, or auto-replies.

## Key Decisions

- **Local-first, single user.** Clone, run, sign in; data stays on machine.
- **CLI first**, web app later. Core logic reusable by both.
- **Gmail first** via OAuth; provider interface so Outlook/IMAP can be added.
- **Automatic detection** via `job-tracker watch`: a long-running local watcher that polls Gmail every ~60s (configurable). No manual `sync` per application. `sync` remains as a one-shot/backfill command.
- **Jev classifies, BYOK LLM extracts.** Jev (TypeSafe, calibrated decision API) classifies job-relatedness and status; a BYOK LLM extracts structured fields. PII is masked locally before any external call.
- **PII masked before send (personal identifiers only):** name, email, phone, address, signature blocks -> placeholders. Company/role/dates/links/job content kept.
- **Matching:** Gmail `thread_id` first; fallback normalized `company + role`; ambiguous (>1 match) -> `needs_review` (no guessing).
- **Status:** fixed enum chosen by classifier: `Applied`, `Assessment`, `Interview`, `Offer`, `Rejected`, `Withdrawn`, `Unknown` (plus freeform `stage_detail`).
- **Language:** Python. **License:** MIT. **Name:** `job-tracker`.

## Architecture

Modular Python package, one console script `job-tracker`:

- `job_tracker/cli.py` — CLI entrypoint/commands.
- `job_tracker/core.py` — orchestration (watch/sync pipeline) used by CLI now, web later.
- `job_tracker/providers/gmail.py` — Gmail OAuth + fetch/search/thread messages behind a provider interface (Outlook/IMAP later).
- `job_tracker/providers/base.py` — provider interface (list messages since cursor, fetch message/thread, auth).
- `job_tracker/pii.py` — local PII masking/redaction.
- `job_tracker/classify.py` — Jev client: calibrated `Noul` (job-related?) + `Choice` (status) with probability/confidence gating.
- `job_tracker/extract.py` — BYOK LLM client: strict JSON schema extraction.
- `job_tracker/match.py` — link email to application (thread_id, then normalized company+role).
- `job_tracker/db.py` — SQLite schema + queries/migrations.
- `job_tracker/models.py` — dataclasses/types (Application, EmailRecord, ExtractionResult).
- `job_tracker/config.py` — config/env loading.
- `tests/` — unit + integration (mocked network).

## Data Flow

### Commands

- `job-tracker auth` — run Google OAuth (read-only Gmail scope), store refresh token locally.
- `job-tracker watch` — primary mode. Long-running local watcher; polls Gmail every ~60s (configurable). Processes new emails automatically. Run while applying / keep running at login.
- `job-tracker sync [--since ...] [--dry-run]` — one-shot/backfill through the same pipeline.
- `job-tracker list [--status ...]` — table: id, company, role, status, last_update, needs_review.
- `job-tracker show <id>` — full record + linked email/interaction timeline.

### Per-message pipeline (watch and sync share this)

1. **Detect** — fetch messages since last stored cursor (`historyId`/internal date). `--since` for manual backfill. Skip any `message_id` already seen (idempotent).
2. **Mask PII (local, before any network classification/extraction)** — replace personal identifiers (user name, emails, phones, addresses, signature block) with placeholders `[PERSON]`, `[EMAIL]`, `[PHONE]`, `[ADDRESS]`. Keep company, role, dates, URLs, job content intact. Best-effort.
3. **Classify (Jev, calibrated)** — send redacted state + typed questions:
   - `Noul`: "Is this email about a job application the user submitted or its recruiting process?" -> probability.
   - `Choice` (if job-related): status from `Applied|Assessment|Interview|Offer|Rejected|Withdrawn|Unknown` with probabilities/confidence.
   - Gating: low job-related probability -> ignore; low confidence -> mark `needs_review`.
4. **Extract (BYOK LLM, job-related only)** — send redacted email + Jev classification; request strict JSON:
   - `is_job_related` (bool, corroborates)
   - `company` (string|null)
   - `role` (string|null)
   - `status` (enum as above)
   - `stage_detail` (string|null)
   - `event_date` (ISO date|null)
   - `links` (string[])
   - `deadline` (ISO date/datetime|null)
   - `confidence` (0-1)
   Validate schema; invalid JSON/enum -> `needs_review`, never crash the run.
5. **Match & store** — link to application and persist (see Matching). Update application status from latest event.
6. **Commit cursor** — advance cursor only after DB commit. Failures resume cleanly.

### Matching & dedupe

- **Primary:** Gmail `thread_id` — if a thread is already linked to an application, attach the email to it.
- **Fallback (new thread):** normalized `company + role` (case/punctuation/whitespace normalized).
  - 1 match -> link to it.
  - 0 matches -> create new application.
  - >1 match -> ambiguous; create/link record marked `needs_review` and surface in output (no guessing).
- **Dedupe:** `message_id` unique; reprocessing is a no-op.
- **Status update:** record the interaction; set application `status`/`stage_detail`/`last_activity_at` from the latest linked event by `received_at` (manual override can be a future field; v1 uses latest-event-wins, history preserved).

### Concrete example

1. Day 1 ATS confirmation "Thanks for applying to Amazon – Forward Deployed Engineer" -> Jev job-related/high; status `Applied`; no existing match -> create Application #1 (Amazon, FDE, Applied) + interaction.
2. Day 3 recruiter reply in a **new thread** "Hey [PERSON] thank you for applying to Amazon FDE role we want to set a call" -> PII masked; Jev job-related, status `Interview`; thread unknown but normalized company+role matches #1 uniquely -> link to #1, append interaction, update status to `Interview`, keep timeline.

## Data Model (SQLite)

DB path: `~/.local/share/job-tracker/tracker.db` (created on first run).

### `applications`
- `id` INTEGER PK
- `company` TEXT NOT NULL
- `role` TEXT NOT NULL
- `company_norm` TEXT NOT NULL (for matching)
- `role_norm` TEXT NOT NULL (for matching)
- `status` TEXT NOT NULL (enum)
- `stage_detail` TEXT NULL
- `applied_date` TEXT NULL (ISO date)
- `last_activity_at` TEXT NOT NULL (ISO datetime)
- `source` TEXT NOT NULL DEFAULT 'gmail'
- `needs_review` INTEGER NOT NULL DEFAULT 0
- `created_at` TEXT NOT NULL
- `updated_at` TEXT NOT NULL

### `emails` (interaction history)
- `id` INTEGER PK
- `application_id` INTEGER NULL FK -> applications.id
- `provider` TEXT NOT NULL ('gmail')
- `message_id` TEXT NOT NULL UNIQUE
- `thread_id` TEXT NOT NULL (indexed)
- `from_address` TEXT NULL
- `subject` TEXT NULL
- `received_at` TEXT NULL
- `snippet` TEXT NULL
- `classification` TEXT NOT NULL ('job_related'|'ignored'|'needs_review')
- `extracted_json` TEXT NULL
- `confidence` REAL NULL
- `created_at` TEXT NOT NULL

### `sync_state`
- `provider` TEXT NOT NULL
- `account` TEXT NOT NULL
- `cursor` TEXT NULL (e.g. Gmail historyId)
- `last_sync_at` TEXT NULL
- PRIMARY KEY (provider, account)

Notes: local DB may keep original email metadata for useful `show` output; no full raw body needs to be persisted (snippet/metadata suffice). Redaction is applied to payloads sent to Jev/LLM.

## PII Masking

- Runs locally before any Jev/LLM call.
- Mask personal identifiers only: user name(s), email addresses, phone numbers, mailing addresses (best-effort), signature blocks -> `[PERSON]`, `[EMAIL]`, `[PHONE]`, `[ADDRESS]`.
- Preserve company, role, dates, links, and job content.
- Best-effort (names/addresses ambiguous). Guarantee: redaction applied before network call; only redacted payload sent.

## Config & Secrets

- Config: `~/.config/job-tracker/config.toml` (provider/model/base URL; name of env vars; poll interval; Jev settings).
- Secrets via env (never stored in DB/logs): `JEV_API_KEY`, `JOB_TRACKER_LLM_API_KEY` (default name, configurable).
- Gmail OAuth token stored locally with restrictive file permissions. Scope: `gmail.readonly`.

## Error Handling & Reliability

- `watch` runs continuously with polling interval + backoff on rate limits/network errors; per-message isolation (one failure does not stop the watcher).
- `sync`/`watch` idempotent via `message_id` dedupe; cursor advanced only after successful DB commit.
- Strict schema validation for Jev/LLM outputs; invalid/low-confidence -> `needs_review` or skipped, never guessed.
- Clear errors for missing keys, expired/revoked OAuth, rate limits; no secrets/PII in logs.

## Testing

- **Unit:** PII masking (masks PII, preserves job content/links), company+role normalization/matching, thread-vs-heuristic matching, status-update rules, Jev confidence gating/response parsing, LLM schema validation, DB upsert/dedupe.
- **Integration:** pipeline over fixture emails with mocked Gmail + mocked Jev + mocked LLM (includes Amazon confirmation -> recruiter new-thread case). `--dry-run` covered.
- No live network in tests.

## Packaging & OSS

- Python package with `pyproject.toml`, console script `job-tracker`; runnable via `uv`/`pipx`/`python -m job_tracker`.
- Repo name: `job-tracker`. License: MIT.
- Deliverables: README (setup, Google OAuth client setup, config/env, commands, privacy note), `.env.example`, LICENSE.
- Privacy note in README: local-first; redacted payloads only sent to Jev (classification) and BYOK LLM (extraction).

## Future (post-v1)

- Local web app reusing `core`/`db`.
- Outlook/Microsoft 365 and generic IMAP providers (via provider interface).
- Gmail Pub/Sub push mode as an advanced real-time option.
- Manual `edit`/review-resolve command, launchd/service install helper.
