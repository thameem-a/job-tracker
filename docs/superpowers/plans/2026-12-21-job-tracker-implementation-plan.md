# Job Tracker (v1) Implementation Plan

> **For the agent:** Execute tasks in order. Keep changes small, run tests after each task, and do not add features outside the spec.

**Goal:** Build a local-first Python CLI (`job-tracker`) that watches Gmail, classifies job-related emails with Jev, extracts structured fields with a BYOK LLM (PII-masked), and stores/updates applications in local SQLite.

**Architecture:** Modular Python package with a reusable `core` pipeline. CLI drives `auth/watch/sync/list/show`. Providers are behind an interface (Gmail first). `watch` polls Gmail on an interval; per-message pipeline is shared by `watch` and `sync`. Dedupe by `message_id`; match by `thread_id` then normalized company+role.

**Tech Stack:** Python 3.11+, `uv`/`pyproject.toml`, `typer` (CLI), `sqlite3` (stdlib), `pydantic` (schemas), `httpx` (Jev/LLM HTTP), `google-auth` + `google-auth-oauthlib` + `google-api-python-client` (Gmail OAuth/read), `python-dotenv` optional, `pytest` for tests.

**Spec:** `docs/superpowers/specs/2026-12-21-job-application-tracker-design.md`

---

## Task 1: Project scaffold

**Files:**
- Create: `pyproject.toml`
- Create: `job_tracker/__init__.py`
- Create: `job_tracker/cli.py`
- Create: `tests/__init__.py`
- Create: `tests/test_smoke.py`
- Create: `.gitignore`
- Create: `LICENSE` (MIT)
- Create: `.env.example`

**Step 1: Initialize package**
- `pyproject.toml` with package name `job-tracker`, console script `job-tracker = job_tracker.cli:app`, Python >=3.11.
- Dependencies: `typer`, `pydantic`, `httpx`, `google-auth`, `google-auth-oauthlib`, `google-api-python-client`, `tomli` (or stdlib `tomllib` read-only; use `tomli-w` only if needed).
- Dev deps: `pytest`, `pytest-cov`, `ruff`.

**Step 2: Minimal CLI**
- `cli.py` with Typer app and placeholder commands: `auth`, `watch`, `sync`, `list`, `show` (print “not implemented” / stub).

**Step 3: Add meta files**
- `.gitignore`: `.venv/`, `__pycache__/`, `*.pyc`, `.env`, `*.sqlite`, `.DS_Store`, `dist/`.
- `.env.example`: `JEV_API_KEY=`, `JOB_TRACKER_LLM_API_KEY=`, `GOOGLE_CLIENT_SECRETS=path/to/client_secret.json`.
- `LICENSE`: MIT (copyright Affan / thameem-a, 2026).

**Step 4: Verify**
- Run: `uv run pytest -q` (smoke test passes)
- Run: `uv run job-tracker --help` (shows commands)

**Step 5: Commit**
- `git add -A && git commit -m "chore: scaffold python package and cli"`

---

## Task 2: Config and local paths

**Files:**
- Create: `job_tracker/config.py`
- Create: `tests/test_config.py`

**Step 1: Write failing tests**
- Defaults resolve to `~/.config/job-tracker/config.toml` and `~/.local/share/job-tracker/tracker.db`.
- Env overrides: `JOB_TRACKER_CONFIG_DIR`, `JOB_TRACKER_DATA_DIR`.
- Config loads poll interval (default 60), Jev settings (api key env name, endpoint/model), LLM settings (api key env name, base_url, model), Gmail account id.
- Secret values are read from env by name; missing required key raises clear error.

**Step 2: Implement**
- `AppConfig` pydantic model with defaults.
- `load_config()` reads TOML if present, else defaults; env vars override.
- Helper `get_secret(name)` reads env and raises `ConfigError` with actionable message.
- Ensure config/data dirs exist with restrictive perms for token dir (`0700`).

**Step 3: Verify**
- Run: `uv run pytest tests/test_config.py -q`

**Step 4: Commit**
- `git commit -m "feat: add local config and path resolution"`

---

## Task 3: Data model and SQLite storage

**Files:**
- Create: `job_tracker/models.py`
- Create: `job_tracker/db.py`
- Create: `tests/test_db.py`

**Step 1: Write failing tests**
- DB init creates tables `applications`, `emails`, `sync_state`.
- Insert application + fetch by id.
- `message_id` unique (dedupe) — second insert is a no-op/returns existing.
- Upsert/update status by latest `received_at`.
- Query list with status filter; `needs_review` flag stored.
- Sync state get/set cursor per provider+account.

**Step 2: Implement models**
- Dataclasses/pydantic models: `Application`, `EmailRecord`, `SyncState`, `ExtractionResult`.
- Status enum: `Applied|Assessment|Interview|Offer|Rejected|Withdrawn|Unknown`.

**Step 3: Implement db.py**
- `connect(db_path)`; `init_db(conn)` creates schema (idempotent).
- CRUD: `insert_application`, `get_application`, `list_applications`, `find_applications_by_norm`, `update_application_status`.
- `insert_email` (unique `message_id`), `get_email_by_message_id`, `list_emails_for_application`.
- `get_sync_state` / `set_sync_state`.
- Store timestamps as ISO strings; normalize company/role on write.

**Step 4: Verify**
- Run: `uv run pytest tests/test_db.py -q`

**Step 5: Commit**
- `git commit -m "feat: add sqlite schema and storage layer"`

---

## Task 4: PII masking

**Files:**
- Create: `job_tracker/pii.py`
- Create: `tests/test_pii.py`

**Step 1: Write failing tests (cover spec guarantees)**
- Masks email addresses -> `[EMAIL]`.
- Masks phone numbers -> `[PHONE]`.
- Masks configured user name variants -> `[PERSON]`.
- Masks signature blocks / mailing-address-like lines best-effort -> `[ADDRESS]` / `[PERSON]` as appropriate.
- Preserves company name, role title, URLs, dates, job content.
- Redaction is deterministic and returns redacted text + redaction count/flags (for logging, no raw PII).

**Step 2: Implement**
- `mask_pii(text, *, user_name=None, user_emails=None) -> MaskResult(text, replacements)`.
- Regex-based passes: emails, phones, URLs preserved (mask emails but do not break http links), signature separator (`--`, `Thanks,`, `Best,` lines) handling.
- Name masking uses configured name tokens (case-insensitive word boundary) to avoid over-masking common words.
- Keep it best-effort and local; no network.

**Step 3: Verify**
- Run: `uv run pytest tests/test_pii.py -q`

**Step 4: Commit**
- `git commit -m "feat: add local pii masking"`

---

## Task 5: Jev classification client

**Files:**
- Create: `job_tracker/classify.py`
- Create: `tests/test_classify.py`

**Step 1: Write failing tests**
- Builds Jev request with redacted `state` and typed questions (`Noul` job-related, `Choice` status enum).
- Parses calibrated response into `ClassificationResult(is_job_related, job_related_prob, status, status_confidence, needs_review)`.
- Gating: below threshold -> ignored; low confidence -> needs_review.
- Handles malformed/partial response safely (no crash, returns needs_review/error result).

**Step 2: Implement**
- `JevClient` (httpx) with configurable endpoint/model/api key.
- `classify_email(redacted_text, *, config) -> ClassificationResult`.
- Keep request/response mapping isolated so the exact Jev wire format can be adjusted to the real API without touching core logic. (Document assumed shape in code comment; confirm against TypeSafe docs during implementation.)
- Never log raw email content or API key.

**Step 3: Verify**
- Run: `uv run pytest tests/test_classify.py -q`

**Step 4: Commit**
- `git commit -m "feat: add jev classification client"`

---

## Task 6: BYOK LLM extraction client

**Files:**
- Create: `job_tracker/extract.py`
- Create: `tests/test_extract.py`

**Step 1: Write failing tests**
- Sends redacted email + classification context; requests strict JSON schema.
- Valid extraction parses into `ExtractionResult` (company/role/status/stage_detail/event_date/links/deadline/confidence).
- Invalid JSON / invalid enum / missing fields -> returns error/needs_review result (no exception escaping to pipeline).
- Links/dates normalized.

**Step 2: Implement**
- `LlmExtractor` for OpenAI-compatible chat/completions endpoint (configurable base_url/model/api_key env).
- Prompt instructs: use only redacted content, do not guess PII, return JSON matching schema, pick status from fixed enum.
- Pydantic validation of response.
- No raw unredacted content accepted by this function (takes redacted payload only).

**Step 3: Verify**
- Run: `uv run pytest tests/test_extract.py -q`

**Step 4: Commit**
- `git commit -m "feat: add byok llm extraction"`

---

## Task 7: Gmail provider (auth + fetch)

**Files:**
- Create: `job_tracker/providers/base.py`
- Create: `job_tracker/providers/gmail.py`
- Create: `tests/test_gmail_provider.py`

**Step 1: Write failing tests (mock Google API)**
- Auth flow stores token with restrictive perms; loads/refreshes token.
- `list_new_messages(cursor, since)` returns message ids/thread ids and next cursor.
- `get_message(message_id)` returns normalized email record (id, thread_id, from, subject, date, snippet, body text).
- Dedupe/pagination/cursor handling.

**Step 2: Implement**
- `EmailProvider` protocol/base: `authenticate()`, `list_messages(...)`, `get_message(...)`, `profile_identity()` (for PII name/email).
- Gmail provider uses read-only scope `https://www.googleapis.com/auth/gmail.readonly`.
- Query filter narrows likely job mail where practical, but classifier remains the gate (avoid over-filtering).
- Normalize Gmail message payload to plain text body + metadata.

**Step 3: Verify**
- Run: `uv run pytest tests/test_gmail_provider.py -q`

**Step 4: Commit**
- `git commit -m "feat: add gmail provider"`

---

## Task 8: Matching and pipeline core

**Files:**
- Create: `job_tracker/match.py`
- Create: `job_tracker/core.py`
- Create: `tests/test_match.py`
- Create: `tests/test_pipeline.py`

**Step 1: Write failing tests**
- Normalize company/role (`Amazon`, `amazon` / `FDE`, `Forward Deployed Engineer` cases handled by normalized key; keep original display).
- Thread match wins.
- New thread + single normalized company+role match -> links (Amazon recruiter follow-up case).
- New thread + no match -> creates application.
- New thread + >1 match -> marks needs_review, no silent merge.
- Pipeline: masked before Jev/LLM; ignored when not job-related; idempotent on same `message_id`; cursor advances only after commit.

**Step 2: Implement**
- `normalize_company_role(company, role)`.
- `match_application(conn, *, thread_id, company, role) -> MatchResult`.
- `process_message(...)` (one message) and `run_sync(...)` / `run_watch(...)` in `core.py`.
- `run_watch` polls interval, handles backoff, catches per-message errors, supports graceful shutdown (SIGINT).

**Step 3: Verify**
- Run: `uv run pytest tests/test_match.py tests/test_pipeline.py -q`

**Step 4: Commit**
- `git commit -m "feat: add matching and watch/sync pipeline"`

---

## Task 9: Wire CLI commands

**Files:**
- Modify: `job_tracker/cli.py`
- Create: `tests/test_cli.py`

**Step 1: Write failing tests**
- `list` renders empty/populated table; `--status` filters.
- `show <id>` renders application + timeline.
- `sync --dry-run` uses pipeline without committing.
- `watch` calls run_watch (mocked) with interval/config.
- `auth` calls provider auth.

**Step 2: Implement**
- Wire commands to config/db/core/provider.
- Human-readable output; clear errors for missing config/keys/auth.
- `sync` prints summary: scanned/new/updated/ignored/needs_review/errors.
- Exit codes non-zero on fatal config/auth errors.

**Step 3: Verify**
- Run: `uv run pytest tests/test_cli.py -q`
- Manual smoke: `uv run job-tracker --help`

**Step 4: Commit**
- `git commit -m "feat: wire cli commands"`

---

## Task 10: Docs, polish, and end-to-end verification

**Files:**
- Create: `README.md`
- Modify: `.env.example` (if needed)
- Create: `docs/` notes only if useful (optional)

**Step 1: README**
- What it is + local-first/privacy model (Jev classifies redacted payload; BYOK LLM extracts redacted payload).
- Prereqs: Python 3.11+, Google Cloud OAuth client (Desktop) for Gmail readonly.
- Setup: clone, install (`uv sync`), configure env, `job-tracker auth`.
- Usage: `watch` (automatic), `sync` (backfill/one-shot), `list`, `show`.
- Config file location and options (poll interval, model/endpoints).
- Limitations: best-effort PII masking; classification confidence gating; local polling (not cloud push).

**Step 2: Final verification**
- Run: `uv run ruff check .`
- Run: `uv run pytest -q`
- Run: `uv run job-tracker --help`

**Step 3: Commit**
- `git commit -m "docs: add readme and usage"`

---

## Notes / Risks to confirm during implementation

- **Jev API shape:** the spec captures Jev’s documented primitives (Noul/Choice/Score, state + questions). Confirm the actual request/response fields against TypeSafe’s current API/docs before wiring real calls; keep `classify.py` behind an interface and fully mocked in tests.
- **Gmail body extraction:** MIME multipart messages need robust plain-text extraction; fall back to snippet.
- **Company/role normalization:** heuristic (lowercase, strip punctuation, collapse whitespace, common suffixes). Don’t over-normalize distinct roles.
- **PII masking is best-effort:** document clearly; never send unredacted payloads.
- **No daemon install in v1:** document running `watch` in a terminal or via user-managed launchd/cron.

## Definition of Done (v1)

- `auth`, `watch`, `sync`, `list`, `show` work locally against Gmail + SQLite.
- New job-related emails are detected automatically by `watch` (polling) with no manual per-application command.
- Jev gates/classifies; BYOK LLM extracts; only redacted payloads are sent.
- Thread-first matching + company/role fallback + ambiguous -> `needs_review`.
- Tests pass with no network access.
- README explains setup, privacy, and limitations.
