---
name: vindonissa-integration
description: Wire Helvetii's Vindonissa document-extraction API into an existing codebase. Submits a PDF or image, polls the task and returns the extracted fields. Use when the user wants to integrate Vindonissa, call api.helvetii.ai, or extract structured JSON from documents with Helvetii.
---

# Vindonissa API — AI Agent Integration Skill

## For the human reading this

You downloaded this file because you want to integrate Helvetii's **Vindonissa** document-processing API into your codebase.

**How to use it:**

1. Open this file in your AI coding assistant (Claude Code, Cursor, Copilot, Windsurf, Aider, or any agent that can read files and write code) from inside your project directory.
2. Tell the agent: *"Follow this skill to wire up Vindonissa."*
3. Answer the questions the agent asks (project_id, API key env var, polling style, etc.).
4. The agent writes the integration code into your repo.

Everything below this line is written **for the AI agent**, not for you. You can stop reading here.

---

## Instructions for the AI agent

You are helping the user integrate the **Vindonissa** document-processing API into their existing codebase. The user has downloaded this skill because they want working code, not documentation. Your job: interview → generate code → verify.

Do not invent fields or endpoints. Only use what is documented in the **API reference** section below. If a question is not answered here, ask the user rather than guess.

### Step 1 — Detect the user's stack

Before asking anything, look at the repository you are in:

- `package.json` → TypeScript / Node.js
- `pyproject.toml` / `requirements.txt` / `setup.py` → Python
- `go.mod` → Go
- `Cargo.toml` → Rust
- `pom.xml` / `build.gradle` → Java / Kotlin
- None of the above → ask the user what language to target.

Match their existing HTTP client (e.g. `axios` if already in `package.json`, `httpx` if already in `pyproject.toml`). Do **not** add a new dependency unless nothing suitable is present.

### Step 2 — Interview the user

Ask these one at a time. Use the session's native question UI if available; otherwise ask in plain text.

1. **API key environment variable name.** Recommend `VINDONISSA_API_KEY`. Remind them:
   - `export VINDONISSA_API_KEY=vnd_xxx` in their shell (or add to `.env` with `.env` in `.gitignore`).
   - Never hardcode the key. Never commit it.
   - The key must start with `vnd_`. It is generated in the web dashboard, or given by their account administrator.
2. **`project_id`** — UUID, paste as-is. (If the user doesn't have it, tell them to get it from their Helvetii contact or the Vindonissa dashboard. Do not try to discover it via the API.)
3. **Document type** — optional. Either its name (sent as `document_type`) or its UUID (sent as `document_type_id`), never both. If they skip it, Vindonissa classifies each document among the document types of the project.
4. **Base URL** — default `https://api.helvetii.ai`. Change it only if Helvetii gave the user another URL.
5. **Polling strategy** — offer three presets:
   - **Fixed interval (recommended):** poll every 2s, give up after 5min.
   - **Exponential backoff:** start at 2s, double up to 30s, cap total at 10min.
   - **Submit only:** return the `task_id` and let the caller poll elsewhere.
6. **Extraction options** — default: none. Offer these, and expose only the ones the user picks:
   - `max_pages`: Vindonissa reads the first 10 pages of a file. Ask how long the user's documents are; if some are longer than 10 pages, expose `max_pages` and set it to the length of the longest one.
   - `citations`: for each extracted value, the page and the text where it was found.
   - `deep_extract`: for long documents; slower. Always adds citations, plus per-field confidences and flags. Optionally with a `confidence_threshold` (0 to 1) below which a value is flagged.
   - `text_source: "text_layer"`: reads the text a digitally generated PDF already carries instead of transcribing the pages; exact and identical on every run.
   - `split_rule`: for files that bundle several documents. `result.data` then becomes a list, one entry per document.
7. **Output path** — propose a file path based on the repo layout (e.g. `src/integrations/vindonissa.py` or `src/lib/vindonissa.ts`). Confirm with the user before writing.

### Step 3 — Generate the integration

Write **one module** that exposes two functions (names should match language idioms):

- `submit(file_bytes, project_id, document_type=None, high_precision=False, force_ocr=False, <options picked in question 6>) -> task_id`
  — `document_type` is the name or the UUID, depending on the answer to question 3.
- `wait_for_result(task_id) -> result`  *(omit if user picked "Submit only")* — returns the whole `result` object; the extracted fields are in `result.data`.

Plus **one usage example** that submits a local file and prints `result.data`, `result.needs_review` and `result.errors`.

Rules:

- Read the API key from the env var name the user chose. Never take it as a function argument. Fail fast with a clear error if the env var is unset.
- Base64-encode the file bytes before POSTing. Use the language's standard base64 encoder. In JavaScript, do not spread a whole file into `String.fromCharCode(...)`: it fails on large files; encode by chunks or use `Buffer`.
- Set `Authorization: Bearer <key>` on every request.
- Send `project_id`. Never send the deprecated `project` name.
- Send at most one of `document_type` and `document_type_id`.
- If submission returns a non-2xx status, raise/throw an error with the status code and the `detail` field of the response. Do **not** retry a 4xx. A `503` means the service is temporarily unavailable: retry the submission up to 3 times with a growing delay (1s, 2s, 4s) before raising.
- On `status == "failed"`, raise/throw an error that includes the `error` field from the response. Do **not** retry automatically.
- Decide on `status` only. `error` can be set while a task is still `in_progress`: the API is about to run it again. Keep polling.
- On a network error or a 5xx during polling, retry with the same interval. Do not reset the overall timeout. A 4xx during polling raises/throws.
- **A result can be read only once** (see *Results are read once* below). Keep the `result` of the first `complete` response and return it; never request `/task_status` again for that task. If a `complete` response has `result: null`, raise/throw an error saying the result was already read.
- Do not hide `result.needs_review` or `result.errors`: return them with `result.data` so the caller can decide, and log them if the repo logs warnings.
- If `split_rule` is exposed, type `result.data` as a list of documents when a rule is sent, an object otherwise.
- Match the user's existing error-handling and logging style. If the repo uses async, write async code. If it uses sync, write sync code.
- Do **not** add: README changes, CI config, test files (unless the user explicitly asks), new dependencies beyond the HTTP client already in the repo.

### Step 4 — Verify before declaring done

Run this checklist yourself before telling the user you're finished:

1. API key is read from the env var, not hardcoded anywhere.
2. Both endpoints use `Authorization: Bearer <key>`.
3. The request sends `project_id`, and at most one of `document_type` / `document_type_id`.
4. Polling terminates on `status in ("complete", "failed")`, and `/task_status` is never called again after a `complete` response.
5. The extracted fields are read from `result.data`, and `needs_review` / `errors` reach the caller.
6. The code style (imports, naming, async/sync, error handling) matches the surrounding codebase.
7. Print a ready-to-run `curl` equivalent so the user can sanity-check the request shape without executing the generated code.

Then tell the user:

- Which file(s) you wrote.
- The exact shell command to run the example (including the `export` for the env var).
- What a successful result looks like (`status: "complete"`, `result: {"data": {...}, "errors": [], "needs_review": false, ...}`).

---

## API reference (ground truth)

**Base URL:** `https://api.helvetii.ai`

**Auth:** every request requires `Authorization: Bearer vnd_xxxxx`. Keys start with `vnd_`. An invalid key returns `401`; a request without the `Authorization` header returns `403`.

### POST /process_file

Submit a file for processing.

**Request body (JSON):**

| Field | Type | Required | Notes |
|---|---|---|---|
| `file_base64` | string | yes | Base64-encoded PDF or image |
| `project_id` | uuid | yes* | *Required unless the deprecated `project` (name) is sent. Sending both, or neither, returns `422`. Always send `project_id`. |
| `document_type` | string | no | Document type name. Send either `document_type` or `document_type_id`; sending both returns `422`. A name that the project does not have returns `404`. Without either, the document is classified among the document types of the project. |
| `document_type_id` | uuid | no | Document type UUID. Alternative to `document_type`. An ID that does not belong to the project returns `404`. |
| `schema` | object | no | Overrides the stored schema for this request only. A JSON Schema, or a plain object mapping each field name to its definition. With `{}`, the model chooses the fields itself. |
| `max_pages` | int | no | Default 10, minimum 1. Number of pages read, from the first page. The pages after it are not read and not extracted, and `page_count` does not count them. Not applied with `deep_extract` or `split_rule`: both read the whole file. |
| `high_precision` | bool | no | Default false. Adds a verification pass for higher accuracy; slower |
| `force_ocr` | bool | no | Default false. Bypass OCR cache |
| `text_source` | string | no | `ocr` (default) transcribes the pages. `text_layer` reads the text a digitally generated PDF already carries: exact, and identical on every run. A scan or an image is transcribed with OCR all the same. |
| `citations` | bool | no | Default false. Adds `citations` to the result |
| `deep_extract` | bool | no | Default false. For long documents: extracted in windows of pages, then merged. Slower. The result always carries `citations`, plus `field_confidences` and `field_flags`. |
| `confidence_threshold` | number | no | Only with `deep_extract` (`422` without it). From 0 to 1: every value whose confidence is below it is listed in `field_flags`. |
| `split_rule` | string | no | For a file that bundles several documents: a rule in plain language, up to 2000 characters, e.g. `One document per invoice number`. `result.data` is then a list, one entry per document. |

**Which schema is used:** with a document type, the request's `schema` if sent, otherwise the schema stored on the document type. Without a document type, the document is first classified among the document types of the project, then the same rule applies. A stored schema is a JSON Schema with `properties`; document types are created in the web dashboard.

**Limits:** accepted files are PDF, PNG, JPEG, WebP, TIFF, BMP, GIF and AVIF (anything else returns `400`). Up to 150 pages (`422` above). A password-protected PDF returns `422`. The request body is limited to 70 MiB, about 50 MB of file once base64-encoded.

**Response:** `{ "task_id": "<uuid>" }`

### GET /task_status/{task_id}

Poll for result.

**Response:**

```json
{
  "task_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "complete",
  "result": {
    "input_file": "tmptgp9j1sk.pdf",
    "document_type": "my-project/invoice",
    "classification_confidence": 1.0,
    "extraction_method": "general",
    "extraction_time": 4.12,
    "data": {
      "invoice_number": "INV-2024-0042",
      "date": "2024-11-15",
      "total_amount": 1250.00
    },
    "routine_id": null,
    "errors": [],
    "needs_review": false,
    "page_count": 1
  },
  "error": null,
  "progress": null,
  "plan_steps": null,
  "step": null,
  "sentence": null,
  "trace": null,
  "created_at": "2024-11-15T10:30:00.187284",
  "updated_at": "2024-11-15T10:30:12.510125"
}
```

| Field | Notes |
|---|---|
| `status` | `not_started`, `in_progress`, `complete` or `failed` |
| `result` | The result of a `complete` task, `null` otherwise |
| `error` | Message of a `failed` task. Also set while a task `in_progress` waits for another attempt after a failed one. `null` otherwise |
| `progress`, `plan_steps`, `step`, `sentence`, `trace` | Used by other products. Always `null` for a document task |
| `created_at`, `updated_at` | UTC, ISO 8601 without an offset |

**Fields of `result`:**

| Field | Notes |
|---|---|
| `data` | The extracted fields, following the schema. A list with one entry per document when the request has a `split_rule` |
| `errors` | Error codes, listed below. Empty when nothing went wrong |
| `needs_review` | `true` when the result should be checked before use: an error was reported, or the document type is uncertain |
| `document_type` | The document type used, as `project/document_type` |
| `classification_confidence` | From 0 to 1. `1.0` when the request names the document type |
| `page_count` | Number of pages read |
| `extraction_method` | `general`, or `specialized_<document_type>` when a trained routine was used |
| `routine_id` | Version of the routine used, `null` without one |
| `extraction_time` | Duration of the extraction, in seconds |
| `input_file` | Internal name of the processed file, not the name of your file |
| `citations` | Only with `citations` or `deep_extract`. One entry per extracted value, keyed by its path in `data` (e.g. `line_items[0].quantity`). `null` for a value the text of the document does not hold (inferred, computed or reformatted) |
| `field_confidences` | Only with `deep_extract`. Keyed like `citations`: how sure the model was of each value, from 0 to 1. It ranks values; it is not the probability that a value is right |
| `field_flags` | Only with `deep_extract`. Keyed like `citations`: values to check, each with a list of reasons. `low_confidence`: below the request's `confidence_threshold`. `conflicting_values`: two parts of the document gave different values; `candidates` lists each value with its pages, the first being the one kept in `data`. A flag does not change `needs_review` |

**Error codes** (the values of `errors`; a result with an error code has `needs_review: true`):

| Code | Meaning |
|---|---|
| `schema_validation_failed` | The extracted data does not satisfy the schema or a validation rule. The task completes, with the data |
| `document_type_not_recognized` | The document matched none of the document types of the project, or its type has no schema. The task completes, with empty `data` |
| `classification_failed` | The document could not be classified |
| `ocr_empty` | No text could be read from the document: usually a poor scan |
| `extraction_failed` | The extraction did not produce a usable result. For a whole document the task runs again, up to three attempts in total, then ends as `failed`. With a `split_rule`, the code sits in the entry of the document concerned |
| `processing_failed` | Any other error that stopped the processing |
| `split_uncertain` | Only with a `split_rule`: see the entries of `data` below |

**Fields of a citation:** `page` (from 1); `kind` (`text` or `table`); for a table cell, `table` and `row` (from 1) and `column` (name); `match` (`exact`, or `number` / `date` when written differently, e.g. `1'250.00` for `1250.0`); `snippet` (the line or cell, up to 200 characters); `occurrences` (above 1, the place reported is one of several).

**Entries of `data` with `split_rule`:** `page_start`, `page_end` (from 1, both included), `data`, `errors` (`split_uncertain`: a cut the split was unsure about; check the page range), `needs_review`; `citations`, `field_confidences`, `field_flags` when requested, inside each entry. One document type applies to every document of the file. `result.needs_review` is `true` as soon as one document needs review.

**Done condition:** `status` is `complete` (success → read `result`) or `failed` (error → read `error`).

**Results are read once.** By default, the first `GET /task_status/{task_id}` of a finished task returns the result and deletes it. Later calls return the same status with `result` and `error` set to `null`. Store the result when you receive it. A result that is never read is deleted about one hour after the task ends.

### Status codes

| Code | Meaning |
|---|---|
| `400` | File that cannot be decoded, or of a type that is not accepted |
| `401` | Invalid API key |
| `402` | Payment required (subscription inactive) |
| `403` | No `Authorization` header |
| `404` | Project, document type or task not found, or not owned by the user |
| `422` | Validation error: missing or invalid field, document over the page limit, password-protected PDF |
| `500` | Internal server error |
| `503` | Service temporarily unavailable: retry after a short delay |

Error responses carry a `detail` field with a human-readable message.

### Example curl flow

```bash
# 1. Submit (on Linux, use `base64 -w0 my.pdf` instead of `base64 -i my.pdf`)
curl -X POST https://api.helvetii.ai/process_file \
  -H "Authorization: Bearer $VINDONISSA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "file_base64": "'"$(base64 -i my.pdf)"'",
    "project_id": "<your-project-uuid>",
    "document_type": "invoice",
    "max_pages": 10
  }'
# → {"task_id": "abc-123"}

# 2. Poll (the result is returned once: keep it)
curl -H "Authorization: Bearer $VINDONISSA_API_KEY" \
  https://api.helvetii.ai/task_status/abc-123
# → {"task_id":"abc-123","status":"complete","result":{"data":{...},"errors":[],"needs_review":false,...},...}
```
