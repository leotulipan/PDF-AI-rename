## Objectives
- Add Mistral OCR API support to convert PDFs to Markdown and feed that into naming.
- Make the filename generation prompt more robust and reliable, with strict validation and collision handling.
- Improve CLI/UX, reliability, and test coverage.

---

## Milestone 1: PDF-to-Markdown via Mistral OCR

- [ ] Provider: Mistral OCR integration
  - Add a pluggable OCR provider system with a `MistralOcrProvider` implementation.
  - Read `MISTRAL_API_KEY` and `MISTRAL_OCR_ENDPOINT` from env; fail with helpful message if missing.
  - Accept local PDF file path; POST to the OCR endpoint; parse Markdown response.
  - Normalize Markdown (trim, normalize whitespace, remove trailing code fences if present).
  - Fallback behavior: if OCR fails, log reason and fall back to current `PyPDF2` text extraction.

- [ ] CLI flags and configuration
  - `--ocr-provider`: one of `mistral|pypdf2|none` (default: `pypdf2`).
  - `--ocr-format`: `markdown|text` (default: `markdown` for Mistral, `text` for others).
  - `.env` additions: `MISTRAL_API_KEY`, `MISTRAL_OCR_ENDPOINT`.
  - Document error handling, timeouts, and retry policy (e.g., 429/backoff).

- [ ] Chunking & truncation
  - Use the Markdown output as the canonical content for prompting.
  - When content is long, take top N and bottom N characters/paragraphs with a clear separator.
  - Cut by model token budget (using `tiktoken`/model-agnostic estimate), not only characters.

- [ ] Acceptance criteria
  - When `--ocr-provider mistral` is used, the script calls the configured endpoint with the PDF and consumes returned Markdown.
  - If the OCR call fails, the script logs a clear error and continues using `PyPDF2` extraction.
  - End-to-end run produces reasonable Markdown for at least 3 sample PDFs (scanned, native, multipage).

---

## Milestone 2: Robust filename generation prompt

- [ ] Structured output schema
  - Switch to structured JSON schema for responses with fields: `filename` (string), `company` (string|null), `date_iso` (YYYY-MM-DD|null), `confidence` (0-1 number), `reasoning` (string, short).
  - Enforce strict JSON-only responses via the model's JSON mode.

- [ ] Prompt improvements
  - Provide clear constraints: only `A–Z a–z 0–9 space _ -` in filename, max length 80 (pre-trim to 100, then sanitize to 80).
  - Filename template rules: If a clear document date is present, prefix in `YYYY-MM-DD - `; include company name when confidently identified; remove non-informative words.
  - Give 3–5 few-shot examples spanning invoices, statements, receipts, letters.
  - Ask the model to return empty fields when uncertain rather than guessing.

- [ ] Validation and sanitization
  - Implement `sanitize_filename(raw: str) -> str`:
    - Replace disallowed chars with space; collapse multiple spaces/underscores/dashes; trim; coerce to ASCII (optional transliteration).
    - Enforce max length; ensure not empty. Fall back: `untitled_<timestamp>`.
  - Collision strategy: If target exists, append `-01`, `-02`, ... until unique.

- [ ] Acceptance criteria
  - For a set of sample PDFs, model returns valid JSON conforming to schema; filenames always pass sanitizer and contain allowed characters only.
  - Dates are ISO-formatted when present; collisions are resolved with numeric suffixes.

---

## Milestone 3: Architecture and refactor

- [ ] Provider interfaces
  - Create `ocr_providers.py` with `BaseOcrProvider` and implementations: `MistralOcrProvider`, `PyPdfTextProvider`, `NoOcrProvider`.
  - Create `naming_providers.py` with `BaseNamingProvider` and current `OpenAiNamingProvider`.
  - Central factory methods driven by CLI flags/env.

- [ ] Config and constants
  - Move strings, prompts, and regex patterns into `config.py`.
  - Centralize model names and token budgets.

- [ ] Error handling and logging
  - Consistent exceptions with clear user-facing messages.
  - Optionally log to file with `--log-file` and levels with `--verbose`.

- [ ] Acceptance criteria
  - Code is modular; adding new OCR or naming providers requires minimal edits.

---

## Milestone 4: Reliability fixes and quality

- [ ] Fix filename regex logic
  - Current code uses `re.match("^[A-Za-z0-9_]$", ...)` and `re.sub("^[A-Za-z0-9_]$", ...)`, which only match single-char strings.
  - Replace with `^[A-Za-z0-9 _-]+$` for validation and `re.sub(r"[^A-Za-z0-9 _-]", "", name)` for cleaning.

- [ ] Correct token trimming function
  - `content_token_cut` uses an incorrect length reduction calculation; update to reduce proportional to token ratio or directly target `max_tokens`.

- [ ] Dependency correction
  - Replace `load-dotenv` with `python-dotenv` in `pyproject.toml` to match imports.

- [ ] Dry-run safety
  - Ensure `--dry-run` never renames files and shows a preview table of `old -> new`.

- [ ] Robust PDF reading
  - Gracefully handle empty or image-based pages; ensure no crashes when text is empty.

- [ ] Acceptance criteria
  - Unit tests cover sanitization, trimming, and empty-content paths; dependencies install cleanly in a fresh environment.

---

## Milestone 5: CLI/UX improvements

- [ ] Preview and confirm
  - `--preview`: show planned renames; `--apply` to actually rename; default to `--preview` unless explicitly `--apply`.
  - `--undo` using a transaction log written to disk per run.

- [ ] Filters and recursion
  - `--recursive`, `--include-glob`, `--exclude-glob`, `--min-size`, `--max-size`.

- [ ] Concurrency and performance
  - `--jobs N` to process multiple PDFs in parallel with safe rate-limiting for API calls.

- [ ] Output
  - Progress bar and a final summary (renamed, skipped, failed).

- [ ] Acceptance criteria
  - Default run shows a non-destructive preview; user can apply changes with a clear flag; undo restores original names.

---

## Milestone 6: Testing, CI, and packaging

- [ ] Tests
  - Add `pytest` with tests for: OCR provider selection; OCR failures; prompt/JSON parsing; filename sanitization; collision handling; CLI flags.

- [ ] CI
  - GitHub Actions workflow: lint (ruff/flake8), type-check (mypy optional), test matrix for Python 3.12.

- [ ] Packaging
  - Add console script entrypoint `pdfs-ai-rename` in `pyproject.toml`.
  - Optional Dockerfile for reproducible runs.

- [ ] Acceptance criteria
  - CI runs green on main; `uv run pdfs_ai_rename.py` and installed console script both work.

---

## Documentation updates

- [ ] README
  - Update usage with OCR provider instructions, env vars, and examples.
  - Add before/after examples of filenames; document preview/apply/undo flows.

- [ ] `.env.template`
  - Replace `env template` file with `.env.template` and include the new keys.

---

## Implementation notes and stubs

- Mistral OCR HTTP call (example shape; adjust to your endpoint):

```bash
curl -X POST "$MISTRAL_OCR_ENDPOINT" \
  -H "Authorization: Bearer $MISTRAL_API_KEY" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@/path/to/file.pdf" | jq '.'
```

- Suggested sanitizer signature:

```python
def sanitize_filename(raw_name: str, max_length: int = 80) -> str:
    ...
```

- Suggested JSON schema (conceptual):

```json
{
  "type": "object",
  "properties": {
    "filename": {"type": "string"},
    "company": {"type": ["string", "null"]},
    "date_iso": {"type": ["string", "null"], "pattern": "^\\d{4}-\\d{2}-\\d{2}$"},
    "confidence": {"type": "number", "minimum": 0, "maximum": 1},
    "reasoning": {"type": "string"}
  },
  "required": ["filename"],
  "additionalProperties": false
}
```

---

## Nice-to-haves / future work
- Extract and persist structured metadata (date, company, amount) alongside the file in a sidecar JSON.
- Optional database/catalog mode to index processed PDFs.
- Add alternate naming provider for Mistral text models.
- Support non-PDF inputs (images) using the same OCR provider abstraction.