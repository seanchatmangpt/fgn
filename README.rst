# fgn

`fgn` (File Generator CLI) is a Python command-line file generator whose writes are receipt-bound.
`setup.cfg` describes it as "FGN: receipt-bound AI-powered file generation." and ships the `fgn`
console script (`console_scripts = fgn = fgn.core.fgn_cli:fgn`). The package lives under `src/fgn/`
alongside the bundled `src/typetemp/` typed-template library. Every externally consequential operation
(file writes, clipboard writes, local model execution, generated-Python execution, DSL shell
execution) is routed through `fgn.core.broker.Broker`, which persists an admitted JSON receipt before
the operation is attempted and enriches it after the consequence is observed
(`src/fgn/core/broker.py`, module docstring and `Receipt`). The repository also carries a
PyScaffold-derived Sphinx docs tree, a small Flask/`ddd` scaffold, and book drafts under `docs/books/`.
`FORWARD_DEPLOYMENT.md` places it in Sean Chatman's forward-deployment portfolio and states that
inclusion "does not assert original authorship, complete integration, production standing, or ambient
execution authority."

## Safety and standing

FGN separates parsing and construction from consequences. Receipts default to `~/.fgn/receipts` and may be
relocated with `FGN_RECEIPT_DIR` (`Broker.__init__`, `src/fgn/core/broker.py`). Generated Python has no
ambient execution authority: compiling rendered classes requires `admitted=True`, otherwise the broker
records `REFUSED:PYTHON_AUTHORITY_REQUIRED` (`Broker.execute_python`, `src/fgn/core/broker.py`). DSL
shell execution follows the same law: `REFUSED:SHELL_AUTHORITY_REQUIRED` unless `FGN_ALLOW_DSL_SHELL`
is set to `1`/`true`/`yes` (`execute_shell_command`, `src/fgn/core/dsl_parser.py`, delegating to
`Broker.run_shell`, `src/fgn/core/broker.py`). The shell gate is pinned by `tests/test_cli.py`
(`test_shell_requires_explicit_admission`); `tests/test_actuation_surfaces.py` pins the receipted
write paths (command scaffold, default-chain export, `__init__` markers), not the refusals.

## Provider boundaries

OpenAI and local Llama are optional execution providers. Importing FGN, rendering templates, generating
deterministic filenames, and running `--help` do not require either provider. OpenAI-backed generation
requires the `openai` extra plus `OPENAI_API_KEY` (`_openai_client`, `src/fgn/utils/llm_operations.py`,
raises `LLMProviderError("OPENAI_API_KEY_MISSING")` otherwise). Local llama.cpp integration
(`src/fgn/utils/llama_llm.py`) requires explicit invocation and executes through the broker.

## Installation

Requires Python >= 3.10 (`python_requires`, `setup.cfg`).

```bash
$ python -m pip install .
$ fgn --help
```

Optional providers and template enhancements (`[options.extras_require]`, `setup.cfg`):

```bash
$ python -m pip install '.[openai]'
$ python -m pip install '.[local_llama]'
$ python -m pip install '.[template_enhancements]'
```

## Usage

`fgn` is a `click.MultiCommand` (`FGNCommandsLoader`, `src/fgn/core/fgn_cli.py`). Subcommands are
discovered from the folders under `src/fgn/core/commands/`; at this tip those folders are
`blog`, `chain`, `code`, `core`, `dsl`, `help`, `howto`, `lts`, `nano`, `plan`, `prompt`, `shell`,
`template`, `ttemp`. Each folder's `<name>_cmd.py` is loaded on demand. A name without a matching
`<name>_cmd.py` falls back to the core chat command (`src/fgn/core/core_cmd.py`) with the name passed as
prompt text (`load_command`).

Group-level options shared by every subcommand (`-m/--model`, default `gpt-4o-mini`; `-i/--input`;
`-o/--output`; `-io/--in-n-out`; `-pr/--prompt`; `-t/--template`; `-e/--example`; `-sp/--system-prompt`;
`-sc/--schema`; `-p/--paste`; `-nc/--no-copy`; `-ao/--auto-output`; `-a/--append`; `-tk/--tokens`;
`-ext/--extension`; `-d/--dsl`; `-v/--verbose`; `--clear-history`) are defined on `fgn` in
`src/fgn/core/fgn_cli.py`. Token replacement splits `-tk` on `;` and expects `key=value` pairs
(`ChatAgent.submit`, `src/fgn/core/chat_agent.py`). `-d/--dsl` runs a YAML task file through
`src/fgn/core/dsl_parser.py` (schema in `src/fgn/models/dsl/`).

A minimal receipt-bound write that needs no provider is exercised in `tests/test_cli.py` via
`fgn.cli.main` (`src/fgn/cli.py`): it echoes the message and writes `-o` through `Broker.write_text`.

```bash
$ python -m fgn.cli --receipt-dir ./receipts -o hello.txt "Hello World!"
$ cat ./receipts/*.json
```

The `template` subcommand exposes `create_command_scaffold`, which writes a new `<name>_cmd.py`,
config, template, example, system-prompt and history set under a command root, one receipt per file
(`src/fgn/core/commands/template/template_cmd.py`; `tests/test_actuation_surfaces.py` asserts 7
`ALIVE` receipts for the `audit` scaffold).

## Repository layout

- `src/fgn/` - the package: `cli.py` (small receipt-bound echo command), `core/` (`broker.py`,
  `fgn_cli.py`, `core_cmd.py`, `chat_agent.py`, `dsl_parser.py`, `commands/`), `models/`, `utils/`,
  `completion/`.
- `src/typetemp/` - typed template library (`template/typed_template.py`, `template/typed_prompt.py`,
  `template/dsl_project.py`) shipped in the package but not imported anywhere under `src/fgn/`; it is
  exercised by `tests/typetemp/`, `tests/test_functional.py` and `tests/test_actuation_surfaces.py`.
- `tests/` - the suite (`test_cli.py`, `test_actuation_surfaces.py`, `test_dsl_project.py`,
  `test_jinja.py`, `test_llm_operations.py`, `typetemp/`, `utils/`).
- `docs/` - Sphinx docs (`conf.py`, `index.rst`) and `docs/books/` draft chapters (pragmatic, prag2,
  chat-prompt, tonights-book, testbed).
- `ddd/`, `web/`, `app.py`, `templates/` - a Flask CRUD scaffold for Email/Employee/Feedback/Report.
  `.audit/stubs-wip-2026-08-08.md` rates it `PARTIAL_ALIVE` and names `ddd/services/EmailService.py`
  `perform_operation()` as a literal stub. `flask` is not in `install_requires`.
- `.github/workflows/source-capsule.yml` - the "Clean Session Validation" workflow (pull_request and
  workflow_dispatch): exact-head admission, editable install of `.[testing]`, a behavioural test
  subset on Python 3.10-3.13, the full suite on 3.13, an sdist build, and a `git archive` source
  capsule plus JSON receipt.

## Development verification

The same steps `.github/workflows/source-capsule.yml` runs:

```bash
$ python -m pip install -e '.[testing]'
$ python -m pytest -q
$ python -m build --sdist
```

`pytest` is configured in `setup.cfg` (`[tool:pytest]`, `testpaths = tests`). The CI workflow also
byte-compiles `src` and `tests` with the standard library before running the suite.
`tox.ini` defines the `default` (runs the suite), `build`, `clean`, `docs`, `doctests`, `linkcheck` and
`publish` environments; the lint environment is commented out. `tox.ini` hardcodes an `OPENAI_API_KEY`
value in `[testenv] setenv`; treat it as a leaked credential and revoke it rather than reuse it.

Docs build with Sphinx from `docs/` (`.readthedocs.yml`, `docs/requirements.txt`); `docs/index.rst`
includes the README via `docs/readme.rst`. `CHANGELOG.rst` is still the PyScaffold placeholder
("Version 2023.7.20 ... add your changes here!").

## Repository status

All rows are read from the remote tip of the default branch, not from a local checkout. `<sha>` below
stands for `3066ab436de32350336ee0bc9c65fbd2eeb2a3a3`; every count is re-derived with
`git -C /Users/sac/fgn ls-tree -r --name-only <sha>` plus `git -C /Users/sac/fgn show <sha>:<path>`.

| Item | Value | How it was derived |
| --- | --- | --- |
| As-of commit | `3066ab4` | `git rev-parse --verify '3066ab436de32350336ee0bc9c65fbd2eeb2a3a3^{commit}'` |
| Branch | `main` (remote `https://github.com/seanchatmangpt/fgn.git`) | task subject; tip commit "Merge PR #2: Forward Deployment portfolio context" |
| Primary language | Python (`.py`, 244 files / 13095 lines; next is `.md`, 75 files / 12904 lines) | files: `git ls-tree -r --name-only <sha> \| grep '\.py$' \| grep -v __pycache__ \| wc -l` (244; `.md` -> 75). Lines: `git grep -c '' <sha> -- '*.<ext>' \| awk -F: '{s+=$NF} END{print s}'` (counts a final line even without a trailing newline) |
| Active source lines | 7174 lines in 127 files (`src/**/*.py`) | `git ls-tree -r --name-only <sha> \| grep -E '^src/.*\.py$' \| grep -v __pycache__ \| xargs -I{} git show <sha>:{} \| wc -l` |
| Tests | 1491 lines in `tests/**/*.py` | same pipeline with `grep -E '^tests/.*\.py$'` |
| Tree size | 476 files | `git ls-tree -r --name-only <sha> \| wc -l` |
| Last commit date | 2026-08-23T11:12:24-07:00 | `git log -1 --format=%cI 3066ab436de32350336ee0bc9c65fbd2eeb2a3a3` |
| Status word | dormant | last commit is 107 days before 2026-12-08 (between 30 and 365 days) |
| Status evidence | No commit since 2026-08-23. That day's merges landed the receipt-bound rewrite (PR #1 `agent/fgn-clean-session-update`, code authored 2026-08-05, last code commit 835d671), then `.audit/stubs-wip-2026-08-08.md` (PR #3) and `FORWARD_DEPLOYMENT.md` (PR #2). | `git log -m --first-parent --name-status 9abd2ce..<sha>` |
