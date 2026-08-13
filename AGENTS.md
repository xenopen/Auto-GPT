# AGENTS.md

## Cursor Cloud specific instructions

This is **Auto-GPT (Classic) v0.3.0**, a single Python CLI application (entry point
`python -m autogpt`). There is no web frontend/backend; it is one process that talks
outward to the OpenAI API. The default memory backend is `local` (on-disk), so **no
database or backing service needs to be started** to run or test it. Redis/Pinecone/
Weaviate/Milvus are optional alternative memory backends only.

### Python version & virtualenv (important)
- The code is pinned to **old dependencies that require Python 3.10** (e.g. `openai==0.27.2`,
  `tiktoken==0.3.3`, `spacy 3.5`, `pinecone-client==2.2.1`). The system default `python3`
  is 3.12 and will NOT work. Always use the project venv at `/workspace/.venv` (built with
  `python3.10`). Run everything via `.venv/bin/python`, `.venv/bin/pytest`, `.venv/bin/flake8`, etc.

### Dependency reconciliation (do NOT let these drift back)
`requirements.txt` leaves several packages unpinned, and pip resolves them to modern
versions that are incompatible with this old code. The update script installs requirements
and then pins the following. If you reinstall/upgrade deps, keep these or the app/tests break:
- `numpy<2` — `spacy`/`thinc` are compiled against numpy 1.x; numpy 2.x causes a binary
  incompatibility import error.
- `duckduckgo-search==2.9.5` — `autogpt/commands/google_search.py` imports `ddg`, which was
  removed in `duckduckgo-search` 4.0+. Without this pin, the whole app fails to boot during
  command registration.
- `setuptools<81` — `scripts/check_requirements.py` (used by `run.sh`) and some deps import
  `pkg_resources`, removed in setuptools 81+.

### Configuration / secrets
- Copy `.env.template` to `.env`. The app loads `.env` and it **overrides** any real
  `OPENAI_API_KEY` already exported in the shell, so put the real key in `.env` (the template
  ships the placeholder `your-openai-api-key`, which triggers an `AuthenticationError`).
- A **funded/paid OpenAI account** is required for the agent's reasoning loop. An unpaid key
  boots the app fine but fails at the OpenAI call with `RateLimitError` / "Reached rate limit"
  and the "double check that you have setup a PAID OpenAI API Account" warning.

### Run
- `.venv/bin/python -m autogpt` (interactive), or `./run.sh` (auto-checks/installs deps then runs).
- To skip the interactive AI setup, create an `ai_settings.yaml` (keys: `ai_name`, `ai_role`,
  `ai_goals`, `api_budget`) and run `.venv/bin/python -m autogpt -C ai_settings.yaml --skip-news --gpt3only -y`.
  Both `.env` and `ai_settings.yaml` are gitignored.

### Lint
- `flake8` is the authoritative lint (config in `.flake8`): `.venv/bin/flake8 autogpt tests`.
- `pre-commit` pins `black==23.3.0` / `isort`. The newer `black` installed from `requirements.txt`
  reports many "would reformat" files — that is version drift, not a real lint failure. Match the
  pinned pre-commit versions if you need to run black/isort.

### Test
- `.venv/bin/pytest --without-integration --without-slow-integration` (this is what the
  pre-commit `pytest-check` hook runs).
- Known-failing tests that are **environmental / pre-existing**, not caused by code:
  `tests/integration/test_execute_code.py::test_execute_python_file` (needs a running Docker
  daemon), `tests/test_utils.py::test_get_latest_bulletin_no_file` (needs network egress to
  `raw.githubusercontent.com`), `tests/unit/test_file_operations.py::test_download_file`
  (hardcoded expected file size differs from the live GitHub download by ~0.01 KB).
