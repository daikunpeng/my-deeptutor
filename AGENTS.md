# DeepTutor - Agent Notes

Agent-native learning companion with a two-layer plugin model: single-shot
**Tools** (LLM-invoked) and multi-stage **Capabilities** (own a turn). Three
entry points share one runtime: CLI, WebSocket API, Python SDK.

## Development commands

```bash
# Dev install (full)
pip install -e ".[all]"
# Source checkout also needs frontend deps for `deeptutor start`:
( cd web && npm ci --legacy-peer-deps )

# Python tests (CI runs exactly this; testpaths in pyproject.toml)
pytest -q tests deeptutor/learning/tests
pytest tests/runtime/test_orchestrator.py::test_name   # single test

# Lint - CI is STRICT, do NOT rely on pre-commit alone
ruff check .
ruff format --check .
pre-commit run --all-files   # ruff hook uses --exit-zero (soft); CI is hard

# Frontend (Node 22 in CI; Next.js 16 / React 19)
( cd web && npm ci --legacy-peer-deps )
( cd web && npm run test:node )   # CI web job
( cd web && npm run lint )        # eslint
( cd web && npm run i18n:check )  # locale parity/audit
```

- Python **3.11+**. CI matrix: 3.11 / 3.12 / 3.13 (3.14 best-effort, non-blocking).
- Only registered pytest marker is `asyncio`; `--strict-markers` is on.
- mypy is intentionally relaxed (gradual adoption). `tests/*`, `scripts/*`,
  `deeptutor/agents/*`, `deeptutor/services/rag/*`, `deeptutor/api/routers/*`
  are excluded from mypy; don't try to enforce strict types there.

## Conventions & gotchas

- **`.env` is intentionally ignored.** All runtime config lives in
  `data/user/settings/*.json` (YAML for `main.yaml`/`agents.yaml`) under the
  runtime home. Home resolution: explicit `--home` > `DEEPTUTOR_HOME` env >
  current working directory. The Web Settings page is the canonical editor.
- **Default ports**: backend `8001`, frontend `3782` (in `system.json`).
- **Run mode**: `DEEPTUTOR_MODE` env (`cli` | `server`). Entry points call
  `set_mode()` early so server-only imports can be gated. CLI is default.
- **Branches / PRs**: target `dev` (default) or `multi-user` for multi-tenant
  work. **Never PR directly to `main`** (hotfixes/docs only).
- **Commit format**: `<type>: <short description>` where type is
  `feat|fix|docs|style|refactor|test|chore`.
- **Sandbox**: `sandbox_allow_subprocess` in `system.json` (default `true`)
  gates the `exec` / `code_execution` tools the office skills run on.
- **Secrets**: `.secrets.baseline` is committed; refresh with
  `detect-secrets scan > .secrets.baseline` when false positives appear.
- **Test isolation**: `tests/conftest.py` has an autouse fixture that points
  the legacy multi-user migration root at a nonexistent path so tests never
  move the developer's real `multi-user/` tree. Migration tests opt back in
  by patching the constants themselves.
- **Subprocesses**: use `shell=False`; use `pathlib.Path` for paths
  (cross-platform). LF line endings enforced via `.gitattributes`.

## Architecture

```
CLI (Typer) | WebSocket /api/v1/ws | Python SDK
            ↓
   ChatOrchestrator  -- routes UnifiedContext -> Capability (default `chat`)
            ↓
   ToolRegistry (L1)      CapabilityRegistry (L2)
```

All capabilities emit on a shared `StreamBus` (orchestrator fans out) and
converge on `emit_capability_result()` in `deeptutor/capabilities/_shared.py`
(response payload + `cost_summary` from `UsageTracker`). Capability class
paths are wired in `deeptutor/runtime/bootstrap/builtin_capabilities.py`.
Status copy / prompts are i18n'd via
`deeptutor/capabilities/prompts/{en,zh}/<name>.yaml`.

### Capabilities (Level 2 - own the turn)

| Capability | Stages |
| --- | --- |
| `chat` | exploring -> responding (single agentic loop; default) |
| `mastery_path` | responding (chat loop + mastery tools; gated per topic type) |
| `auto` | analyzing -> delegating -> synthesizing (routes to another capability) |
| `deep_solve` | planning -> reasoning -> writing |
| `deep_question` | ideation -> generation |
| `deep_research` | rephrasing -> decomposing -> researching -> reporting |
| `visualize` | analyzing -> generating -> reviewing (SVG / Chart.js / Mermaid / HTML; Manim via `render_type`) |
| `math_animator` | concept_analysis -> concept_design -> code_generation -> code_retry -> summary -> render_output |

### Tools (Level 1 - LLM picks on demand)

Single-function tools the LLM picks on demand. Four user-toggleable tools
surface in `/settings/tools`:

| Tool           | Description                                   |
| -------------- | --------------------------------------------- |
| `brainstorm`   | Breadth-first idea exploration with rationale |
| `web_search`   | Web search with citations                     |
| `paper_search` | arXiv preprint search                         |
| `reason`       | Dedicated deep-reasoning LLM call             |

The rest are **context-gated** - the chat capability auto-mounts them from
`ToolMountFlags` (KB present, attachments, sandbox available, ...) and any can
be force-enabled via `--tool`. Auto-mounted set: `rag`, `read_source`,
`read_memory`, `write_memory`, `read_skill`, `load_tools`, `exec`,
`code_execution` (sandboxed Python), `list_notebook`, `write_note`,
`web_fetch`, `github`, `cron`, `ask_user`, plus mastery-path tools. Run
`deeptutor plugin list` for the full registered set.

## CLI

```bash
deeptutor init                          # writes data/user/settings (ports, LLM, embedding)
deeptutor start                         # backend + frontend together (Ctrl+C to stop)
deeptutor serve --port 8001             # API server only
deeptutor chat                          # interactive REPL (/regenerate, /retry re-run last msg)
deeptutor run chat "Explain Fourier"    # one-shot capability
deeptutor run deep_solve "Solve x^2=4" -t rag --kb my-kb
deeptutor run auto "Animate sine wave"  # routes to the right capability
deeptutor run visualize "Animate sine wave" --config render_mode=manim_video

# Interactive REPL
deeptutor chat
# (inside the REPL: /regenerate or /retry re-runs the last user message)

# Partners (IM-connected companions)
deeptutor partner list

# Knowledge bases, memory, server
deeptutor kb list
deeptutor kb create my-kb --doc textbook.pdf
deeptutor memory show
```

`run` options: `--session`, `--tool/-t` (repeatable), `--kb` (repeatable),
`--notebook-ref`, `--history-ref`, `--language/-l` (default `en`),
`--config key=value`, `--config-json`, `--format/-f rich|json`.
Capabilities accepted by `run`/`chat -c`: `chat`, `auto`, `deep_solve`,
`deep_question`, `deep_research`, `visualize`, `math_animator`, `mastery_path`.

## Key files

| Path | Purpose |
| --- | --- |
| `deeptutor/runtime/orchestrator.py` | `ChatOrchestrator` - unified entry |
| `deeptutor/runtime/launcher.py` | backend + frontend lifecycle, port discovery |
| `deeptutor/runtime/mode.py` | `RunMode` + `DEEPTUTOR_MODE` (call `set_mode()` early) |
| `deeptutor/runtime/home.py` | runtime home resolution (`DEEPTUTOR_HOME` / `--home` / CWD) |
| `deeptutor/runtime/bootstrap/builtin_capabilities.py` | capability class paths |
| `deeptutor/runtime/registry/` | Tool + Capability registries |
| `deeptutor/services/config/runtime_settings.py` | JSON settings + process-env overrides |
| `deeptutor/core/` | `context.py` (UnifiedContext), `stream.py` + `stream_bus.py`, `tool_protocol.py`, `capability_protocol.py` |
| `deeptutor/capabilities/_shared.py` | `emit_capability_result()` - shared result envelope |
| `deeptutor/capabilities/prompts/{en,zh}/` | i18n capability prompts |
| `deeptutor/tools/builtin/__init__.py` | built-in tool wrappers |
| `deeptutor/app.py` | `DeepTutorApp` - Python SDK facade |
| `deeptutor/api/routers/unified_ws.py` | unified WebSocket endpoint |
| `deeptutor_cli/main.py` | Typer CLI entry (`deeptutor` script) |

## Dependency layers

Single source of truth: `pyproject.toml` `[project.optional-dependencies]`.
`requirements/*.txt` mirror the extras for Docker/CI. `pip install deeptutor`
ships the full app (CLI + Web/API + packaged Web assets); `pip install
deeptutor-cli` is CLI-only (built from `packaging/deeptutor-cli/`).

```
pip install -e ".[cli]"           # CLI-only deps
pip install -e ".[server]"        # Web/API server deps
pip install -e ".[partners]"      # + partner IM channel SDKs + MCP client (legacy alias: [tutorbot])
pip install -e ".[matrix]"        # + Matrix channel (matrix-nio; non-E2EE, no libolm)
pip install -e ".[matrix-e2e]"    # + Matrix E2EE (needs libolm)
pip install -e ".[math-animator]" # + Manim (powers visualize Manim + math_animator; needs LaTeX/cairo/ffmpeg)
pip install -e ".[dev]"           # + pytest/ruff/bandit/pre-commit tooling
pip install -e ".[all]"           # everything
```
