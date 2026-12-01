# CLAUDE.md

Setup, running, agent config, guardrails, limitations: [README.md](README.md). Read it
before changing anything; don't duplicate it here. There is no automated test suite.

## Shell scripts (`setup.sh`, `scripts/*.sh`)

- Must run on Bash 3.2 (macOS default), Linux/WSL2 and Git Bash on Windows: no associative
  arrays, `readlink -f`, `realpath`, `sed -i`, or other GNU-only / Bash-4+ constructs.
- `scripts/common.sh` is a sourced library: no shebang, no executable bit (pre-commit flags
  a mismatch). Keep `# shellcheck shell=bash`; without it shellcheck reports SC2148 and
  skips the bash-only constructs (`${!key+x}`, `${line%$'\r'}`).

## Python helpers (`scripts/*.py`)

- Python 3.11+ floor (enforced by `common.sh:check_python`); `configure-codex.py` needs
  `tomllib`. Don't lower it.
- `configure-claude.py` is the only writer of `~/.claude/settings.json`;
  `set-max-context.sh` wraps it. Don't add a second implementation (a `jq` copy drifted).
- `configure-codex.py` is the only writer of `~/.codex/config.toml`: parse with `tomllib`,
  apply targeted line edits tracking the current `[table]`, re-parse every edit before
  replacing the file. Keep this: the stdlib has no TOML writer, `tomli_w` loses comments
  and order, `sed` can't tell tables apart.
- `update-codex-catalog.py` writes `codex/codex-model-catalog.json`. A model is emitted only
  if it is a `mode: responses` alias in `litellm-config.yaml` and in
  `codex debug models --bundled`; models Codex stops bundling are dropped and reported.
  `context_window` = Copilot `max_prompt_tokens`, deliberately not
  `max_context_window_tokens` (that includes output headroom).

## Guardrails (`litellm-config.yaml`)

- `hooks/responses_tools.py` is required while guardrails are `default_on`. LiteLLM's
  guardrail layer round-trips `/responses` tools through chat-completions format,
  flattening `namespace` (MCP) tools and turning `custom` tools (`apply_patch`, code-mode
  `exec`) into `function`. The hook snapshots tools in `async_pre_call_hook` and restores
  them in `async_pre_call_deployment_hook`. Don't reintroduce the old workarounds
  (stripping `tool_mode` from the catalog, disabling `[features.code_mode]`).
- Values are double-quoted (yamllint). Textual parsers (`configure-codex.py:responses_models()`,
  the model-list `sed` in `setup.sh`) must accept quoted and bare values; test both.
  Quoting once silently broke Codex setup (`no models with 'mode: responses' found`).
- `secret-filter` deliberately avoids LiteLLM's `hide-secrets` (why: README "Secret
  guardrail"); don't suggest switching back. New secret patterns need a stable
  prefix/format, not entropy.
- After editing, run the `curl` checks in README "PII guardrail" and "Secret guardrail".

## Version pins

`compose.yaml` (image tag) and `scripts/common.sh:run_litellm` (native) each pin LiteLLM.
The native pin exists because a newer version broke `uv run` resolution (FastAPI
incompatibility) without affecting the Docker image.

## Secrets

- `.env` holds live credentials: never print, cat, or commit it. Use `.env.example` for
  its structure.
- The `LITELLM_API_KEY` export that `setup.sh` adds to shell rc files reads `.env` at
  shell startup instead of embedding the key. Keep the credential in that one file.
