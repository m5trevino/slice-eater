# slice-eater

slice-eater runs machine-talk slice contracts. The script's own docstring calls it `slice-eater-mt`, but the command name and `--version` output are `slice-eater`. It reads a slice plan in YAML or JSON, passes each slice's compiled prompt to a CLI coding app as a fresh subprocess, then verifies the work itself instead of trusting a token in the reply. Every slice is judged on its own contract with no conversation carried between slices.

## Why a fresh agent per slice

Each slice is a separate CLI invocation with only that slice's prompt. No conversation is carried from one slice to the next. Context from earlier slices cannot bleed into later ones, each slice is judged on its own contract, and failures are attributable to one slice.

## How it works

1. Load the slice plan (YAML or JSON): a list, or a dict with `tracer_bullets` or `slices`.
2. Pick an agent (`droid`, `kimchi`, `hermes`, `goose`, `claude`) and model interactively or via flags.
3. For each slice:
   - Snapshot the workdir (file sizes and mtimes, skipping `.git`, `node_modules`, `__pycache__`, venvs).
   - Launch a fresh agent subprocess in its own process group with stdin closed.
   - Send the slice's compiled prompt (or the fallback machine-talk prompt if none is provided).
   - Capture output, snapshot the workdir again, and extract the last balanced JSON object containing `slice_result`.
   - Run machine acceptance checks independently and compare with the agent's claimed result.
   - Record status and state for resume.
4. Write session logs and summary.

## Install

Copy `slice-eater` onto a directory on your `PATH` and make it executable:

```bash
install -m 755 slice-eater ~/.local/bin/slice-eater
```

The script requires Python 3. PyYAML is optional and only needed to read `.yaml` plans:

```bash
pip install pyyaml
```

## Usage

```bash
slice-eater [plan] [agent] [options]
```

With no plan or agent and a TTY, it asks interactively.

Examples:

```bash
# Run a plan with droid, skipping confirmation
slice-eater plan.yaml droid -y

# Dry run: list what would run without executing
slice-eater plan.yaml kimchi -n

# Run a single slice by id
slice-eater plan.json goose --only auth

# Keep going after slice failures
slice-eater plan.yaml claude --keep-going

# Override model and provider
slice-eater plan.yaml hermes --model qwen-3.6-35b --provider hetzner

# Start a plan over, ignoring saved state
slice-eater plan.yaml droid --fresh

# Check status of a plan
slice-eater plan.yaml droid --status
```

## Options

| Flag | Description |
|------|-------------|
| `plan` | Slice plan file (YAML or JSON). |
| `agent` | CLI coding app: `droid`, `kimchi`, `hermes`, `goose`, `claude`. |
| `-s SLICE`, `--slice` | Path to the slice plan (same as the positional `plan`). |
| `-a AGENT` | Agent to use (same as positional agent). |
| `--model MODEL` | Model to use. |
| `--provider PROVIDER` | Model provider. |
| `--cwd CWD` | Working directory (defaults to the plan's directory). |
| `-y` | Skip the "run?" confirmation. |
| `-n` / `--dry-run` | List what would run without executing. |
| `--status` | Show plan status and exit. |
| `--only ONLY` | Run exactly one slice id. |
| `--from FROM_INDEX` | Start from this slice index. |
| `--keep-going` | Continue after schema, mismatch, or infra conditions that would otherwise halt. |
| `--fresh` | Start over, ignoring saved state. |
| `--timeout TIMEOUT` | Per-slice timeout in seconds (default 1800). |
| `--inactive INACTIVE` | Seconds of no output before stalling (default 240). |
| `--kimchi-mode KIMCHI_MODE` | Kimchi mode (default `yolo`). |
| `--no-stream` | Disable output streaming. |
| `--version` | Print version (3.2.1) and exit. |

## Slice plan format

A plan is a YAML or JSON list, or a dict with `tracer_bullets` or `slices`. Each slice is a dict. The slice id comes from `slice_id` or `id`, else `slice-NNN`.

```yaml
slices:
  - slice_id: auth-login
    objective: Implement login endpoint
    reads:
      - src/auth.py
    writes:
      - src/auth.py
      - tests/test_auth.py
    forbids:
      - src/auth.py:print
    acceptance_criteria:
      - Login returns 200 with valid credentials
    acceptance:
      - id: AC-001
        check: file_exists
        path: src/auth.py
      - id: AC-002
        check: grep_present
        path: src/auth.py
        pattern: def login
      - id: AC-003
        check: command_ok
        cmd: pytest tests/test_auth.py
```

Slice fields:

- `slice_id` / `id`: slice identifier.
- `prompt`: if non-empty, sent to the agent as-is.
- `objective`, `reads`, `writes`, `forbids` / `hard_gates`: used to compile the fallback machine-talk prompt.
- `acceptance`: machine checks. Each check has an `id` (e.g. `AC-001`) so the agent's claimed results can be matched, and a `check` key naming the check type (`type` is accepted as a fallback).
- `acceptance_criteria`: prose criteria (not machine-verified).
- `writes`: scope boundary; files changed outside these paths/globs cause a SCOPE violation.

## Verification and statuses

If a slice has machine `acceptance` checks, the JSON envelope is required. The envelope must name the same `slice_id` and have status `DONE`, `BLOCKED`, or `FAILED`, otherwise status is `NO ENVELOPE`. Each check is run by the script itself and compared with the agent's claimed result; disagreement is `mismatch`. If any check fails, `failed`. If all pass, `verified`.

| Status | Meaning |
|--------|---------|
| `VERIFIED` | All machine acceptance checks passed independently. |
| `MISMATCH` | Agent claim disagreed with an independent check. |
| `FAILED` | A check failed, scope violation, or agent timeout. |
| `NO ENVELOPE` | Missing or invalid JSON envelope when acceptance checks exist. |
| `STALLED` | No agent output for `--inactive` seconds. |
| `INFRA` | Agent exited nonzero with provider infrastructure failure markers. Halts unless `--keep-going`. |
| `RAN` | Slice ran but had only prose acceptance criteria (UNVERIFIED). |
| `PENDING` | Slice has not been run yet. |

`schema` and `mismatch` halt unless `--keep-going`. `failed` and `stalled` are counted but the loop continues.

## State, resume, and logs

Per plan and agent state is stored in `~/.slice-eater/state/`, keyed by a hash of the plan path and agent. Resume skips slices already `verified`. If the plan file hash changes, state resets. If a slice's own content hash changes, that slice returns to pending. On resume in a TTY it asks to continue or redo all. `--fresh` starts over.

Session logs go to `~/slice-runs/<agent>_<YYYYmmdd_HHMMSS>/` with `NN-<slice>.log` (raw output), `NN-<slice>.result.json` (envelope), `NN-<slice>.report.json` (status and checks), and `00-SUMMARY.md`.

Exit code: `0` if no failures, `1` if failures, `2` if halted on infra.

## Supported agents

| Agent | Notes |
|-------|-------|
| `droid` | Fresh subprocess per slice, own process group, stdin closed. |
| `kimchi` | Invoked with `--no-session`. `--kimchi-mode` default `yolo`. |
| `hermes` | Fresh subprocess per slice, own process group, stdin closed. |
| `goose` | Invoked with `--no-session`. Loads env from `~/.config/modelhub/goose.env` if present and sets `GOOSE_MODE=auto`. |
| `claude` | Fresh subprocess per slice, own process group, stdin closed. |

Models are discovered from each app's own config (`~/.factory/settings.json`, `kimchi --list-models` or its `models.json`, `~/.hermes/config.yaml`, goose config and custom providers, built-in Claude list). Built-in defaults point at a Qwen 3.6 35B A3B FP8 model on a Hetzner provider for droid/kimchi/hermes/goose, and Claude Sonnet 4 for claude. `--model` and `--provider` override. Last plan and last model per agent are remembered in `~/.slice-eater/last.json`. An interactive curses model picker is available on TTY (filter by typing, Tab cycles providers, `e` edits the exclusion list); a text fallback is used when not a TTY.

Before each slice the workdir is snapshot (size + mtime of files, skipping noise dirs like `.git`, `node_modules`, `__pycache__`, venvs), and again after the agent runs. Output parsing unwraps JSON-lines streams into text and finds the last balanced JSON object containing `slice_result`.

Check types: `file_exists`, `file_absent`, `json_valid`, `json_array`, `keys_present`, `count_equals`, `count_gt`, `key_equals`, `grep_present`, `grep_absent`, `stdout_matches`, `symbol_exists` (def/class/func/function/const/let/var/type/interface), `no_files_changed` (with `except` globs), `command_ok` (runs `cmd` in a shell in the workdir, default timeout 120s). Unknown checks fail.

Scope check: if the slice lists `writes`, any file changed outside those paths/globs is a SCOPE violation and the slice is `failed`.

Watchdog kills the process group on stall or timeout. When the agent emits a settle marker (`agent_settled`/completion, claude `end_turn`, or `total_cost_usd` line) the process is stopped and treated as exit 0.

## License

MIT License. Copyright (c) 2026 Matthew Trevino.
