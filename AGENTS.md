# AGENTS.md

## Cursor Cloud specific instructions

MoneyPrinterTurbo is a single Python 3.11 application (AI short-video generator) with three
entry points that all share the `app/` core pipeline: an HTTP API (`main.py`), a Streamlit
WebUI (`webui.sh` / `webui/Main.py`), and a CLI (`cli.py`). Dependencies are managed with
`uv` (`pyproject.toml` + `uv.lock`); the startup update script runs `uv sync --frozen --python 3.11`
into `.venv`. Standard commands live in `README-en.md` and `.github/workflows/ci.yml`.

Key notes for developing/running here:

- Run everything through the project venv, e.g. `uv run --no-sync <cmd>` (deps are already
  synced by the startup update script). `uv` is installed at `~/.local/bin` and is on `PATH`
  via `~/.bashrc`.
- Lint/test/build commands mirror CI (`.github/workflows/ci.yml`):
  - Lint: `uv run --no-sync ruff check app cli.py main.py webui test`
  - Compile: `uv run --no-sync python -m compileall app cli.py main.py webui test`
  - Tests: `uv run --no-sync python -X utf8 -m pytest -q test`
- `config.toml` is auto-created from `config.example.toml` on first run and is gitignored, as
  are `storage/` (task outputs) and `.venv`. No SQL database is used.
- Redis is optional. Redis-backed tests are skipped unless `MPT_TEST_REDIS_HOST` is set (see
  the CI `redis` service); the default suite passes without Redis.
- FFmpeg is required for audio/video work and is preinstalled in the base image
  (`/usr/bin/ffmpeg`); `imageio-ffmpeg` also bundles a fallback binary.
- Running the services (start these yourself when needed; do not put them in the update script):
  - API: `uv run --no-sync python main.py` → http://127.0.0.1:8080/docs (port 8080).
  - WebUI: `MPT_WEBUI_HOST=127.0.0.1 sh webui.sh` → http://127.0.0.1:8501 (auto-falls back to
    8502-8599 if busy). Bind to `127.0.0.1`, not `0.0.0.0`, for browser access.
  - CLI: `uv run --no-sync python cli.py --help`.
- Non-obvious gotcha: full video/script generation needs external LLM keys (default provider
  `moonshot`) and a stock-footage key (default `pexels`) configured in `config.toml`. To exercise
  the pipeline offline, use `video_source=local` with a provided `video_script` and the free
  built-in Edge TTS voices (e.g. `en-US-AvaNeural-Female`). Note the pipeline runs the `terms`
  stage before `audio`; `--video-source local` skips the LLM-dependent `terms` stage so
  `--stop-at audio` works without any API keys.
