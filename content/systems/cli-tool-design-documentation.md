# CLI Tool Design + Documentation Systems

**Topic** 4.3 — Systems, Tooling & Infrastructure
**Date** 2027-01-01
**Subject** the `isonome` command-line surface (`isonome/cli.py`, 593 lines, Typer 0.35.0 / Python 3.11.15)
**Probe** `examples/cli_surface_probe.py` (8 cells A–H, read-only) · `tests/test_cli_surface_probe.py` (95 tests)
**Ratings** Quality **4 / 5** · Publishability **★☆☆** (engineering blog post / internal standard) · Contribution **◆◆◇**
**Status** complete — 4 blockers registered (DEP-052 … DEP-055)

---

## Summary

The CLI is the only surface a new developer reaches without reading code, and the only
one an agent can drive without an MCP server. Isonome's is small and correctly wired —
the parser, the streams and the completion protocol all work — and it is almost
completely undocumented as a *document*: 8 leaf commands, 27 options, **8 options and
7 of 9 positional arguments with no help text**, **0 examples in any command's help**, no
`--version`, no `--json`, no docs directory, and a README that mentions the CLI **zero
times**. The whole suite (3,489 tests) asserts the content of `--help` **once**.

Measured, in one sentence per cell:

| cell | question | answer |
|---|---|---|
| **A** tree | what is the surface? | 8 leaf commands under 6 top-level names (5 + the `cache` group of 3); 9 arguments, 27 options; 18 short flags, 22 defaults, 1 required, **1 boolean flag** (`--near-match`, no negated form); **0 commands with an example**; no root `--version` / `--json` / `--dry-run` / `--quiet` / `--no-color`; root epilog is `None`; no docs URL; no exit-code table |
| **B** help | is help a reference document? | root help 1,920 chars at `COLUMNS=100` (1,702 at 80); command help totals **1,088 chars** across 8 commands; 5 of 8 are one-liners (init 29, sim 29, cache list 35, calibrate 49, cache put 58); bare `isonome` is a **usage error on stderr (rc 2)** that does not list commands; `isonome help` → `No such command 'help'.`; `init` prints one line and names no next command; RST backticks from docstrings leak into `run --help` |
| **C** exit | are exit codes and streams a contract? | only 3 codes in use — 0, 1, 2; **5 failure kinds collapse onto 1** (conflict, two *no-input*, not-found); all errors on stderr, none on stdout; **two error formats** (8 usage errors in a rich box panel, 4 app errors as plain lines of which only 1 carries an `Error:` prefix); near-miss command suggests (`deply` → `deploy`), far miss does not |
| **D** json | is there a machine-readable channel? | **3 of 8** commands print JSON on stdout (`cache list`, `cache lookup`, `calibrate`), 5 print prose; no command mixes the two; `deploy` writes JSON to a file instead; **no `--json` / `--output` / `--format` flag**, no `--quiet`, no `NO_COLOR`, no `isatty` anywhere; JSON is `indent=2`; a cache miss prints no JSON at all (rc 1, stdout empty) |
| **E** docs | is the CLI documented where users look? | README **0** mentions of any of the 8 commands and 0 of the word "CLI"; PRD 4 mentions (4 commands); no `docs/`, no man page; **1** `--help` occurrence in the suite; the CLI cannot report its own version (`--version` rc 2, no `version` command) although `pyproject` and the installed dist both say 0.2.0 |
| **F** complete | does completion work? | yes, dynamically: the protocol returns 6 root commands and 3 `cache` subcommands (rc 0); the emitted script is **267 chars, identical for bash/zsh/fish/powershell** (the shell argument is ignored); `--show-completion` exists only at root (`cache --show-completion` → rc 2); invoked as `python -m isonome.cli` the script's protocol variable becomes **`_PYTHON _M ISONOME.CLI_COMPLETE`** (contains spaces — unusable) |
| **G** plugins | can a third party extend the command tree? | no: installed distribution declares **1 entry-point group** (`console_scripts: isonome`), 0 `[project.entry-points]`, 0 dynamic discovery calls, 0 `importlib.metadata` uses, 1 static `add_typer`, 8 static decorators, 0 hooks, 0 layer registry; **and** a stale `isonome.egg-info/` (v0.1.0, *zero* entry points) at the repo root shadows the installed 0.2.0 whenever the checkout is on `sys.path` — i.e. under pytest |
| **H** npx | does the npx-style path exist? | `python -m isonome.cli` works (rc 0, empty stderr) and a console script is installed; startup: `--help` **177 ms**, `init` 147 ms, `cache list` **2,445 ms** (13.8× help) because it imports torch (2,263 ms) to list a directory; works outside a project; `requires-python >=3.11`; **`pypi.org/pypi/isonome/json` → 404**, so `uvx isonome` cannot run at all, and there is no `--version` to verify what did |

Two structural findings sit under the table.

**1. The CLI has no reference document, only a help string.** Every other project surface
has a probe-pinned contract; the CLI's contract is the docstring of each command
function. Five of eight commands have a one-sentence description and nothing else — no
example, no long description, no exit codes, no link. The total command-level help is
1,088 characters, less than one page of prose for eight commands, 27 options and 9
positional arguments. Measured against every published CLI guideline (clig.dev §Help,
12-factor CLI rule 1, agent-native "stable, discoverable interface"), the failures are
not stylistic: 8 options and 7 arguments cannot be discovered from `--help`, and
`--version` does not exist [1][2][3][21].

**2. Where the CLI emits JSON it does so correctly, and the split is undocumented.**
Three commands print exactly one JSON document on stdout, exit 0 on success and write
only prose to stderr on failure; no command mixes prose and JSON on the same stream.
That is a better separation than most CLIs manage. What is missing is the *flag* and the
*statement*: an agent reading `--help` cannot learn that `cache list` is a JSON command
or that the other five are not, and a failure produces no machine-readable object —
`cache lookup` on a miss is rc 1 with an empty stdout and one English sentence on stderr.
The published agent-side guidance is explicit that the JSON channel should be
discoverable from `--help` and that errors should have a structured form [3][4][6]:

> "Emit machine-readable JSON. Either make JSON the default output … or provide a
> `--json` / `--output json` flag. If the JSON is the default, say so explicitly in
> `--help` and show an example of the output schema." — Monperrus, *Agent-Native CLI
> Design Patterns* [3]

---

## 1. What the surface is

### 1.1 The tree (cell A)

`typer.main.get_command(app)` returns a `TyperGroup` with six entries. One of them,
`cache`, is itself a group. Nine command objects in total, eight of them leaf commands:

```
isonome
├── init       Scaffold a new robot project.                     1 arg (no help)
├── sim        Run robot in simulation mode.                     3 opts (--config has no help)
├── run        Run robot on hardware.                           3 opts, 467-char docstring
├── deploy     Deploy a certified policy package …              1 arg + 4 opts
├── calibrate  Run the calibration / training pipeline (gap #3). 8 opts, 1 required
└── cache      Calibration cache management
    ├── lookup  3 positional args (none with help) + 4 opts
    ├── put     3 positional args + 1 path arg + 3 opts
    └── list    2 opts (--cache-root has no help), prints JSON
```

| measure | value |
|---|---|
| leaf commands | 8 |
| groups | 1 (`cache`) |
| tree nodes (incl. group) | 9 |
| positional arguments | 9, of which **7 undocumented** (`init:name`; 3 × `cache lookup`; 3 × `cache put`) |
| options | 27, of which **8 undocumented** (`cache_root` ×3, `calibrate:config/urdf/output_dir`, `run:config`, `sim:config`) |
| options with a short flag | 18 |
| options with a default shown | 22 |
| required options | 1 (`calibrate --topology-hash`) |
| boolean flags | 1 (`cache lookup --near-match`) — **no `--no-near-match`**, and `--near-match true` is rejected: `Got unexpected extra argument(s) (true)` (rc 2) |
| commands showing an example | **0** |
| root flags | only `--help`, `--install-completion`, `--show-completion` |
| root epilog | `None` |
| root `no_args_is_help` | `False` (bare invocation = error, see §2.2) |

The two undocumented option families are not marginal: `--config` is on `sim`, `run`
and `calibrate`; `--urdf` and `--output-dir` on `calibrate`; `--cache-root` on all three
cache commands. `--config`'s default (`config.yaml`) is shown but nothing says whether
it is relative to cwd or to the project, or that the file is *required to exist* before
`sim` will do anything.

### 1.2 Two behaviours the tree implies but does not state

* `--protocol` on `deploy` has the help text `Deployment protocol: ros2 | mqtt | serial |
  http` but is declared as a plain `str`. `cli.py` contains **0** uses of `Enum`,
  `Literal[...]` or `typer.Choice`, so all four + every other string are accepted by the
  parser. The help *documents a set the parser does not enforce* (cell G).
* `--near-match` is the only flag, and the boolean-value form that works for some
  Typer/Click options does not work here; the flag is on-or-absent with no negation.

Both are the same defect class: **the help string is the only contract, and the parser
does not share it**. clig.dev's argument for using an argument parser at all is that it
"will normally handle arguments, flag parsing, help text, and even spelling suggestions
in a sensible way" [1][2]; in this CLI the parser handles four of those and the fifth
(choices) was written into a docstring by hand.

---

## 2. Help as a document (cell B)

### 2.1 Size and shape

Root help: **1,920 chars** with `COLUMNS=100`, 1,702 at the default 80 — the rich box
reflows, so the number is width-dependent and any golden-file test must pin `COLUMNS`.
Command-level help totals **1,088 chars**:

| command | help chars | params | params with help | has `--help` |
|---|---|---|---|---|
| `init` | 29 | 1 | 0 | yes |
| `sim` | 29 | 3 | 2 | yes |
| `cache list` | 35 | 2 | 1 | yes |
| `calibrate` | 49 | 8 | 5 | yes |
| `cache put` | 58 | 7 | 3 | yes |
| `cache lookup` | 68 | 7 | 3 | yes |
| `deploy` | 353 | 5 | 5 | yes |
| `run` | 467 | 3 | 2 | yes |

The distribution is bimodal: two commands (`run`, `deploy`) carry real prose written for
a human; five are one sentence; `cache lookup` — the command with three required
positional arguments, the ones an agent most needs explained — has one sentence of 68
chars and no argument help at all. This is the inverse of the guidance: the commands
that need the most documentation have the least.

### 2.2 Behaviour when the user does not know what to type

| invocation | rc | stream | text |
|---|---|---|---|
| `isonome` | 2 | stderr | usage line + `Try 'isonome --help' for help.` + a boxed `Missing command.` — **no command list** |
| `isonome help` | 2 | stderr | `No such command 'help'.` |
| `isonome --help` | 0 | stdout | 1,920 chars, six commands |
| `isonome init` | 2 | stderr | `Missing argument 'name'.` |
| `isonome deply` | 2 | stderr | `No such command 'deply'. Did you mean 'deploy'?` |
| `isonome nope` | 2 | stderr | `No such command 'nope'.` |

clig.dev is explicit: when a command "requires arguments to function, and is run with
no arguments, display concise help text", and the concise help should include "a
description of what your program does", "one or two example invocations", and an
instruction to pass `--help` [1]. Isonome does the reverse — it is honest (`rc 2` on
stderr is correct POSIX usage-error behaviour, code 2 is what shells expect) but it is
not *helpful*: a first-time user who types the name of the tool sees a red box and no
list of commands. `jq` is the model in the guideline: bare invocation = description +
example + "for a listing of options, use `jq --help`" [1].

`isonome help` failing is a smaller but real inconsistency: git-style CLIs support both
`help <cmd>` and `<cmd> --help`, and agents trained on `git`, `gh`, `docker`, `npm` will
try `isonome help` first — the trajectory literature counts exactly this class of
"hallucinated flag / unrecognised argument" failure [3].

### 2.3 The scaffold does not teach the next command

```
$ isonome init demo
Scaffolded demo/ with default layers and config
```

One line, 48 chars, no path that was written, no next command, no test hint. The
template writes 12 files and a scaffold whose own `pytest` now exits 0 (iteration-057),
yet nothing tells the user that `cd demo && python -m pytest tests -q` is the thing to
type. clig.dev's "discoverable CLIs … suggest what command to run next" and "lead with
examples" [1] both point at this single line; it is the cheapest fix in the whole topic
(one `typer.echo`).

### 2.4 Markup leaking into the help

`isonome run --help` contains literal RST inline markup from the docstring — the double
backtick form (`` ``bridge.engine`` ``) — measured `docstring_style_backticks_in_help:
true`. In a terminal that renders as punctuation noise; for an LLM reader it is a token
tax and a chance of misreading an identifier. Typer renders the docstring verbatim; the
docstring is the surface.

---

## 3. Exit codes and streams (cell C)

13 invocations, measured with real subprocesses (exit codes and streams are only real
from a process):

| case | kind | rc | stdout | stderr | message |
|---|---|---|---|---|---|
| `--help` | success | 0 | 1,920 B | 0 | (help) |
| `cache list` (empty cache) | success | 0 | 3 B (`[]`) | 0 | — |
| `nope` | usage | 2 | 0 | 405 B | `No such command 'nope'.` |
| `deply` | usage | 2 | 0 | 405 B | `No such command 'deply'. Did you mean 'deploy'?` |
| (none) | usage | 2 | 0 | 405 B | `Missing command.` |
| `sim --bogus` | usage | 2 | 0 | 395 B | `No such option: --bogus` |
| `init` | usage | 2 | 0 | 404 B | `Missing argument 'name'.` |
| `calibrate` | usage | 2 | 0 | 407 B | `Missing option '--topology-hash' / '-t'.` |
| `sim --duration abc` | usage | 2 | 0 | 496 B | `Invalid value for '--duration' / '-d': Input should be a valid integer, …` |
| `cache lookup … --near-match true` | usage | 2 | 0 | — | `Got unexpected extra argument(s) (true)` |
| `init demo` (exists) | conflict | 1 | 0 | 28 B | `Error: demo/ already exists` |
| `sim --config nope.yaml` | no-input | 1 | 0 | 45 B | `Config not found: nope.yaml` |
| `deploy nope.zip` | no-input | 1 | 0 | 52 B | `Policy package not found: nope.zip` |
| `cache lookup h t v` (empty) | not-found | 1 | 0 | 31 B | `No matching cache entry found.` |

**What is right.** Codes are in the conventional shape: 0 success, 2 usage (what shells
and Click-family parsers use), 1 runtime failure. Every error goes to stderr and no
error writes a byte to stdout — the property that makes `isonome … | jq` safe. No
probed success is silent. A near-miss command gets a suggestion (`deply` → `deploy`).

**What is not.**

1. **Five failure kinds, one code.** `init` on an existing directory (conflict), a
   missing config, a missing package, and a cache miss (not-found) all exit 1. An
   agent cannot branch on the code without parsing English. Arcjet's agent-facing CLI
   uses four distinct codes for exactly these classes (1 general, 2 auth, 3 validation,
   4 confirmation required) [4]; the "semantic exit codes" synthesis recommends at least
   1 = command-level error, 2 = usage, 3+ = specific recoverable errors [7][8];
   sysexits.h offers a ready taxonomy (`EX_USAGE` 64, `EX_NOINPUT` 66, `EX_CANTCREAT` 73,
   `EX_NOPERM` 77) — though FreeBSD now marks it legacy, its categories still describe
   the distinctions this CLI makes in prose only [19].
   The cheapest useful split here is not 64–78: it is **0 / 2 / 1 = "you asked wrong"
   (usage) / 3 = config or input file missing / 4 = not found / 5 = already exists**,
   documented in the epilog. Two new codes and one documented table.
2. **Two error formats, three prefixes.** Usage errors are a bordered rich box with
   `Error` in the border and the text wrapped across lines; app errors are plain lines.
   Of four app errors exactly **one** (`init`) starts with `Error:`; the other three
   start with `Config not found:`, `Policy package not found:`, `No matching cache entry
   found:`. An agent doing string matching for `^error` or `^Error` finds a different
   answer per command, and the boxed form wraps (measured: a 96-char panel message split
   across two lines, so a single-line regex on stderr misses half of it). clig.dev and
   the agent-native patterns both ask for rewritten, consistent, human-readable errors
   with a stable prefix [1][3].
3. **No error schema.** With no `--json`, there is nothing machine-readable on failure;
   `cache lookup` on a miss is rc 1 + empty stdout, which forces the caller to parse
   prose to learn *what* was missing.

---

## 4. The machine-readable channel (cell D)

### 4.1 What exists

| command | stdout on success | mechanism |
|---|---|---|
| `cache list` | `[]` or a JSON array of keys (`indent=2`) | `typer.echo(json.dumps([k.to_dict() …]))` |
| `cache lookup` | `{"exact_match": …, "near_matches": []}` (`indent=2`) | same |
| `calibrate` | the pipeline result dict (`indent=2`), then `Exit(1)` if not certified | same |
| `deploy` | **prose** (`Deployed to …`, 2 more lines); JSON goes to `deployment_manifest.json` | file write |
| `init` | prose, 1 line | text |
| `sim` | prose (`Starting simulation with {bridge} bridge...` + app logs) | text |
| `run` | prose | text |
| `cache put` | prose (`Cached at {entry_dir}`) | text |

Counts: 3 JSON / 5 prose / **0 mixed** (no command prints prose and JSON on stdout in
one run — verified by AST classification of each `typer.echo` call plus a live
`cache list` run). JSON is valid and parses (`cache list` → `[]`, a `list`, rc 0,
stderr empty).

### 4.2 What is missing

* **No flag.** No `--json`, `--output`, `--format`, `--quiet`; `source_mentions_json_flag`
  is false, `NO_COLOR` is never read, `isatty` is never called. The JSON channel is a
  property of three commands that a caller can only learn by reading `cli.py`.
* **No schema statement.** Neither `--help` nor any doc says that `cache list` prints a
  JSON array, or what a key object contains. The agent-native guidance is that if JSON
  is emitted, `--help` should say so and show a one-line example [3][6].
* **No structured error.** Failures are prose; see §3.
* **Pretty, not line-delimited.** `indent=2` is right for a human and fine for
  `json.loads` on the whole stream, but it rules out `jq -c` / NDJSON streaming for a
  long-running command. A `--json` mode should probably emit one document per line
  (jsonl) for list-like output and keep pretty for a TTY.
* **No TTY detection.** Arcjet's CLI defaults to JSON when stdout is not a TTY and text
  when it is — a design that gives scripts and agents structured output without a flag
  [4]; Trevin Chow's list makes the same point ("suppress color, spinners, decorative
  output when not attached to a TTY") [5]. Isonome has zero such logic, so a subprocess
  gets exactly what a terminal gets (minus colour, since rich disables it when piped).

### 4.3 Why the channel matters more here than the prose

The quantitative argument for a CLI as the agent surface is now measured: a 75-task
comparison of `gh` against a Copilot MCP server found 200–9,000 tokens per task for the
CLI versus 32,000–82,000 for MCP, 100% vs 72% reliability, and $3.20 vs $55.20 at 10 k
monthly operations (Monperrus, citing the Scalekit benchmark) [3]. The reason is that
`git`, `curl`, `jq`, `gh` are in the weights and their contract is `--help` + exit codes
+ stdout. That contract only pays out if `--help` is complete and stdout is parseable —
the two things this CLI is weakest at. A CLI that is half prose, half undiscoverable
JSON gives an agent a tool it can call but not one it can *compose*.

---

## 5. Shell completion (cell F)

Completion is the one part of the surface that is better than it looks, and it has three
specific defects.

**What works.** Driven the way the generated script drives it (`COMP_WORDS`,
`COMP_CWORD`, `_ISONOME_COMPLETE=complete_bash`), the protocol returns:

* root: `init sim run deploy calibrate cache` — 6 items, rc 0;
* `isonome cache `: `lookup put list` — 3 items, rc 0;
* a positional slot (`isonome init `): empty, rc 0.

The emitted script is 267 chars, defines `_isonome_completion()`, sets
`_ISONOME_COMPLETE=complete_bash`, and **embeds no command names** — completion is
resolved at call time against the live tree. That is the right architecture: it cannot
drift from the command tree, and a test must therefore exercise the protocol rather
than grep the script (the recipes for doing so — `CliRunner` with `prog_name`, and the
framework's `complete_bash` value — are documented [21]).

**Defect 1 — the shell argument is ignored.** `--show-completion bash`, `zsh`, `fish`,
`powershell` all return the *same* 267-char bash script (one distinct output across
four shells). A zsh user is told to source a bash completion; a fish user gets a bash
`complete -o default -F` directive. Click/Typer expose completion per shell; here the
argument does nothing.

**Defect 2 — completion flags exist only on the root app.** `isonome cache
--show-completion bash` and `isonome init --show-completion bash` both return rc 2
`No such option: --show-completion`. Typer adds `--install-completion` /
`--show-completion` to the root group only; users of subcommands have no per-command
install path (they do not need one — the script is installed once — but the asymmetry
is what an agent probing the help tree will see).

**Defect 3 — the module invocation produces an unusable script.** Run as
`python -m isonome.cli`, the program name has spaces and dots, and Typer's script
generator interpolates it *into the environment variable name*:

```
_python_misonomecli_completion() { … _PYTHON _M ISONOME.CLI_COMPLETE=complete_bash $1 … }
```

`_PYTHON _M ISONOME.CLI_COMPLETE` is not a valid variable assignment, so completion
installed from the module form can never complete. The console-script form (`isonome`)
is fine. This matters for the npx-style path: `uvx --from isonome isonome` uses the
console script, so it is safe; `python -m isonome.cli` as a documented fallback is not.

**Seam — the shell is detected, and only from process ancestry.** Typer resolves the
shell with `shellingham`, which walks `/proc` parents rather than reading `$SHELL`, and
`--show-completion` is a boolean flag whose callback exits before its (ignored) `bash`
argument is validated — so there is no way to *name* a shell. From a bash parent the
output is the 267-char script above. With no shell among the parents — a container
entrypoint, a CI runner, a supervisor; the way this probe was first executed — the walk
falls back to `sh` and the command **fails**: rc 1, empty stdout, `Shell sh not
supported.` on stderr (`SHELL=/bin/bash` does not change it; measured). The probe
therefore measures the completion commands as a child of bash (`_as_shell_child`), which
is the behaviour a user's terminal shows, and records the bare invocation separately as
`without_shell_parent_rc` / `_message` / `_stdout_chars`. Consequence: completion cannot
be generated at all in a non-interactive context, which is precisely the context an
agent-driven install runs in, and the error names a shell the user never chose.

Completion is not documented anywhere in the repo — the root `--help` lists the two
flags, which is the only place a user learns it exists.

---

## 6. Plugin architecture (cell G)

### 6.1 Measured

| measure | value |
|---|---|
| entry-point groups in the installed distribution | **1** (`console_scripts: isonome`) |
| non-console groups | 0 |
| `[project.entry-points]` in `pyproject.toml` | absent |
| `entry_points(` calls in the whole package | **0** |
| `importlib.metadata` uses in the package | 0 |
| `add_typer(` call sites | **1** (static, line 14) |
| `@app.command` / `@cache_app.command` decorators | 8 (static) |
| tree nodes | 9 |
| hook/plugin words in `cli.py` | 0 |
| layer registry types in the package | 0 (cf. topic 3.1 cell E: `layers_dir` read nowhere) |

So a third-party package cannot add a command, and cannot add a layer. The tree is
built at import time from a literal module. This is not by itself wrong — many good
CLIs are closed — but it should be a **decision**, not an absence, because the two
extension points users will ask for (a custom `deploy` transport for a different robot,
a custom `calibrate` validator) are exactly the ones the PRD describes as
"follow-up enterprise" work [10].

Comparators for the two viable designs:

* **Entry-point discovery** is the Python-native way: declare
  `[project.entry-points."isonome.commands"]` and load with
  `importlib.metadata.entry_points(group=…)` [9][10][11]. virtualenv runs four such
  groups (`discovery`, `create`, `seed`, `activate`) and builds its CLI parser
  dynamically from all discovered plugins [12]; pytest's `pytest11` group is the same
  pattern; uv documents exactly this table and warns to namespace the group by package
  name [13].
* **Declarative plugin registries** (oclif's plugins/hooks, Salesforce CLI) let a plugin
  ship commands *and* lifecycle hooks (`init`, `prerun`, `command_not_found`) and let
  the CLI list which plugin owns a command [23][24][25][26]. That is heavier; the
  useful part for isonome is the *hook* concept (e.g. a `prerun` hook that checks a
  policy certificate before `deploy`).

### 6.2 The shadow that would break discovery

The repo root contains `isonome.egg-info/` — version **0.1.0**, generated by an old
`setup.py develop`, with **no `entry_points.txt`**. When the checkout is on `sys.path`
(which is what pytest does), `importlib.metadata.distribution("isonome")` resolves that
directory before the installed 0.2.0 distribution:

| resolution | version | entry-point groups |
|---|---|---|
| installed (cwd outside repo) | 0.2.0 | `{"console_scripts": ["isonome"]}` |
| checkout first on `sys.path` | **0.1.0** | **`{}`** |
| in-process, script invocation | 0.2.0 | `{"console_scripts": ["isonome"]}` |

Two consequences:

1. Any `--version` implemented as `importlib.metadata.version("isonome")` would print
   **0.1.0** when run from the repo (and from a worktree, and from pytest), and 0.2.0
   from site-packages — a version flag that lies inside the project it belongs to.
2. Any entry-point-based plugin discovery would find **zero** plugins in the primary
   development environment, because the shadow metadata has no entry-point file at all.
   The failure would be "my plugin doesn't load in the repo but works when installed",
   the most expensive class of plugin bug.

This is a real, present-day artefact (`isonome.egg-info/` is in the checkout, unignored)
and is adjacent to DEP-047 (version skew) but different: DEP-047 is about the wheel and
the docs; this is about `importlib.metadata` shadowing on `sys.path`. Removing the
directory (and/or adding it to `.gitignore`) is a one-line fix with a test that pins
`importlib.metadata.version("isonome") == pyproject version` under a repo-first
`sys.path`.

### 6.3 Choice values belong in the parser (repeated from §1.2)

`--protocol` documents four values; 0 of them are enforced (no `Enum`, `Literal`, or
`typer.Choice` anywhere in `cli.py`). With a constrained type, `--help` would render
`[ros2|mqtt|serial|http]` from the type system and a bad value would be a rc-2 usage
error with the list of valid choices; as written, a bad value reaches `deploy` and
writes a manifest claiming `"protocol": "bogus"`. That is the difference between a help
string and a contract.

---

## 7. The npx-style path (cell H)

"npx ergonomics" [14][15][16] means: run a tool without installing it, pin a version
for one run, cache the environment so the second run is cheap.

| requirement | isonome today |
|---|---|
| runnable as `python -m <pkg>` | yes — `python -m isonome.cli --help`, rc 0, stderr empty (cli.py has `if __name__ == "__main__": app()`) |
| a console script | yes — `/usr/local/bin/isonome` → `from isonome.cli import app` |
| a published distribution | **no** — `https://pypi.org/pypi/isonome/json` → **404** (measured 2027-01-01) |
| a resolvable Python | `requires-python = ">=3.11"` |
| `--version` to confirm what ran | **no** — rc 2 `No such option: --version` |
| works outside a project | yes — `cache list --cache-root <tmp>` from a temp dir, rc 0 |
| fast enough | help 177 ms, init 147 ms, but `cache list` 2,445 ms |

So `uvx isonome` cannot work (404), and `uvx --from isonome==0.2.0 isonome` — the
pinning form uv and pipx document (`uvx black@latest`, `pipx run app==1.2`) [14][15] —
has nothing to pin to. Even after publishing, there is no way to *verify* which version
answered: no `--version`, and no version printed in the help header.

**Startup is the surprise.** Two numbers, both medians of 3–5 runs on this sandbox:

| path | ms | what it loads |
|---|---|---|
| bare interpreter, `-c pass` | 23 | nothing |
| `import isonome.cli` | **70** | typer only |
| `import isonome.core.config` | 140 | pydantic |
| `import isonome.praxis.calibration_cache` | **2,452** | torch (2,263 ms) |
| `isonome --help` | **177** | typer (the cheap path) |
| `isonome init demo` | 147 | stays on the cheap path |
| `isonome sim --config nope.yaml` | 248 | config + error path |
| `isonome cache list` | **2,445** | imports `calibration_cache` → torch, to list a directory |

The lazy-import work of DEP-044/iteration-056 kept the public path torch-free, and the
laziness is *inside* the cache commands: `_load_cache()` does `from
isonome.praxis.calibration_cache import CalibrationCache`, which imports torch. So a
`cache list` that reads one directory costs **13.8×** what `--help` costs, and 2.4 s of
it is `import torch`. 12-factor CLI rule 9 puts the budget at "under 500 ms for a startup
is a must" [2]; measured against that, `help`, `init` and `sim` pass and every cache
command fails by 5×. The fix is local: the cache directory layout is JSON files and a
call to `cache.list_keys()`; `CalibrationCache` needs torch only for the tensor
near-match path (`_topology_hash_to_vector` / `find_near_matches`), which is exactly
the branch guarded by `--near-match`.

---

## 8. Documentation systems: where the CLI is documented (cell E)

| location | mentions the CLI |
|---|---|
| `README.md` (install, quick start, project structure, configuration) | **0** — not one of the 8 commands, not the word "CLI" |
| `PRD.md` | 4 — `deploy`, `calibrate`, `cache lookup`, `cache list`, one each |
| `docs/` | does not exist |
| man pages (`*.1`) | none |
| `--help` (root + 8 commands) | the only complete description; 1,088 chars of command text |
| tests | **1** occurrence of `"--help"` in 3,489 tests (test_calibration_pipeline.py:234 shows the calibrate help inside an error message) |
| a generated reference | none |

The README is a good document — it has architecture, quick start with Python snippets,
calibration, project structure, configuration — and it routes the reader around the CLI
entirely. The CLI is therefore documented *only* inside the program, and `--help` is not
written as a reference.

What the documentation literature says to do:

* **Diátaxis** separates *tutorials* (learning), *how-to guides* (goals), *reference*
  (information) and *explanation* (understanding), and insists reference is accurate,
  complete, and free of interpretation [17]. A `--help` tree is the natural *reference*
  quadrant; a README quick start is the tutorial; a "how do I deploy" page is the
  how-to. Today isonome has the tutorial (README quick start, Python only) and no
  reference quadrant at all for the CLI.
* **Generate reference from the command tree, do not write it twice.** Cobra's `doc`
  package walks the tree and emits one Markdown/man/ReST file per command
  (`GenMarkdownTree`, `GenManTree`) [20][21]; clap has `clap_mangen`; picocli has
  `ManPageGenerator`; tooling like Great Docs extracts `--help` from Click/Typer, Cobra,
  clap and urfave/cli into reference pages [22]. The point is that the reference cannot
  drift from the binary — the same property the probes in this repo have for behaviour.
* **llms.txt** is a proposal (v2.1) for a curated markdown index that agents read before
  a site [18]; adoption studies report that most files get no AI requests and Google
  does not read it [18b] — so it is a cheap *addition* for an agent-facing doc set, not
  a substitute for `--help` being complete. The 2025-11 practice for CLIs is stronger:
  make the tool self-describing through progressive disclosure (`--help`,
  `<cmd> --help`, `--list`, `--describe`) and errors that suggest the fix [6].
* **Help text needs a golden test.** The suite has 3,489 tests and asserts help content
  once, accidentally. If `--help` is the reference document, its text is a public
  contract and should be snapshotted (with `COLUMNS` pinned — measured: 1,920 vs 1,702
  chars at width 100 vs 80) or regenerated and diffed.

---

## 9. Design rules for this CLI

Derived from the measurements and the sources; each rule has a number the probe can
check.

| # | rule | why (measured) | check |
|---|---|---|---|
| R0 | The parser is the contract: every documented choice set is an `Enum` / `Literal`, never a `|` in a help string | `--protocol` lists 4 values, 0 enforced, 0 `Enum`/`Literal` in cli.py | `enum_literal_or_choice_types_in_cli > 0` |
| R1 | `--version` on root, printing `isonome <version>` to stdout, rc 0 | absent; rc 2 `No such option: --version`; dist 0.2.0 unverifiable from the CLI | `version_flag_rc == 0` |
| R2 | Documented exit-code table in the root epilog and the README; split the 5 failure kinds into ≥ 4 codes (usage 2, config/input-missing 3, not-found 4, exists 5) | 5 kinds → 1; `distinct_error_codes == 2` | `distinct_error_codes >= 4` |
| R3 | One error shape on stderr: `error: <message>` (lowercase prefix, one line, no box); errors never on stdout | two formats, 1 of 4 app errors prefixed | `app_errors_with_error_prefix == app_errors_total` and `usage_errors_panel_formatted == 0` |
| R4 | Every command's help: one-line summary + ≥ 1 example + all params documented; no docstring markup | 0 examples, 8 options + 7 args undocumented, RST backticks in `run --help` | `commands_with_examples == 8`, missing-help lists empty, `docstring_style_backticks_in_help == False` |
| R5 | Bare invocation shows concise help (description + 2 examples + "use --help") on stdout with rc 0, or an error that lists the commands; `isonome help [cmd]` works | bare = boxed `Missing command.` on stderr, no command list; `help` is `No such command` | `bare_invocation_shows_commands` / `isonome_help_subcommand_rc == 0` |
| R6 | stdout is data, stderr is commentary; a command is either JSON or prose, and `--help` says which | 3 JSON / 5 prose, 0 mixed — separation right, statement missing | `commands_mixing_prose_and_json_on_stdout == []` and help mentions the format |
| R7 | `--json` (or `-o json`) on every data-bearing command; in JSON mode stdout is one JSON document per line, no prose; failures emit a JSON error object (code, type, message, recoverable, suggestions) | no `--json` anywhere; a cache miss is rc 1 + empty stdout | `json_flag_declared == True`, miss emits JSON |
| R8 | Detect a TTY: JSON when not a TTY, text when it is (or at least drop the box/pager/colour) | 0 `isatty` calls | `source_mentions_stdout_is_a_tty == True` |
| R9 | `--dry-run` on every mutating command (`init`, `deploy`, `cache put`, `calibrate`), validated by the same path as the real run, `would_change` in JSON | none exists; `deploy` writes to `~/.isonome/deployments` | `dry_run_flag == True` |
| R10 | No prompts; `--yes` for anything that would ask; never read stdin implicitly | already true — keep, and state it in `--help` | (no prompt in cli.py) |
| R11 | Startup budget: `--help` ≤ 200 ms and no command that only lists files may import torch | help 177 ms; `cache list` 2,445 ms (torch 2,263 ms) | `cache_list_over_help_ratio < 2` |
| R12 | Decide plugins explicitly: either "no plugins, documented", or an `isonome.commands` entry-point group loaded with `importlib.metadata` — and delete the stale `isonome.egg-info/` so the group is visible in dev | 0 groups, 0 discovery calls; shadow reports 0 groups | `entry_point_group_count >= 2` or a documented decision |
| R13 | Generate the CLI reference + README section from the tree; snapshot `--help` in tests with `COLUMNS` pinned | README 0 mentions, 1 help assertion in 3,489 tests | help golden test exists |
| R14 | Completion: each shell gets its own script; `--show-completion` documented; module-invocation form not advertised while its var is broken | 4 shells → 1 bash script; broken var `_PYTHON _M ISONOME.CLI_COMPLETE` | `distinct_outputs_across_four_shells == 4` |

---

## 10. Proposed blockers

Registered in `dependency-tracker.md` as DEP-052 … DEP-055.

### DEP-052 — the CLI cannot say what it is: no `--version`, no exit-code table, no docs reference; README mentions 0 of 8 commands
* **Blocking**: any release note, any onboarding doc, any "which isonome is this" support question; the README's own project-structure section.
* **Suggested first scope (keep small)**: a Typer `@app.callback` with `--version` printing `isonome {version}` from `importlib.metadata` to stdout and exiting 0; an `epilog` on the root app listing the exit codes (R2's table) and a docs URL; a README "CLI" section listing the 8 leaf commands with one line each, generated from the tree (a `examples/`-free, `tools/`-free generator is fine for now).
* **Exit question**: does `isonome --version` exit 0 and print `isonome 0.2.0` (not 0.1.0 — see the egg-info shadow), and does the README mention all 8 leaf commands?
* **Do NOT**: do not add a `version` subcommand as well; do not duplicate the help text into the README by hand; do not fix the shadow here (DEP-055).
* **Detection**: `python -c "…version_flag_rc"` → 2 today; `grep -c "isonome init" README.md` → 0.

### DEP-053 — no machine-readable channel on the 5 prose commands and no `--json`/`--quiet`/`--no-color`; failures emit no JSON
* **Blocking**: an agent or CI script that wants to know what `init`/`deploy`/`cache put` wrote, or why a command failed, without regexing prose.
* **Suggested first scope**: a root-level `--json/--no-json` (or per-command) that (a) makes `cache list`/`cache lookup`/`calibrate` emit jsonl in non-TTY mode, (b) makes `init`/`deploy`/`cache put`/`sim`/`run` emit one `{"ok": true, …}` object instead of prose, (c) makes failures emit `{"ok": false, "code": <exit>, "type": "…", "message": "…"}` on stderr; `--help` states which commands are JSON by default.
* **Exit question**: does `isonome init demo --json` print exactly one parseable JSON object on stdout with `rc 0` and empty stderr, and does `isonome cache lookup … --json` on a miss print a JSON error object on stderr with rc 1 and empty stdout?
* **Do NOT**: do not change the default output of any command that already prints JSON; do not make stdout non-JSON in JSON mode for progress; do not add a colour config file.
* **Detection**: `grep -n '"--json"' isonome/cli.py` empty today; `cache_lookup_miss_stdout_bytes == 0`.

### DEP-054 — the help string is not the contract: `--protocol` documents 4 values and enforces none; exit codes collapse 5 failure kinds onto 1; two error formats and 3 prefixes; `--near-match` has no negated form
* **Blocking**: any caller that branches on exit status or on the documented choices; a second `deploy` transport added later would have to re-derive the protocol set from a docstring.
* **Suggested first scope**: (a) `Protocol = Literal["ros2","mqtt","serial","http"]` (or `str, Enum`) on `deploy --protocol`, so `--help` renders the set and a bad value is rc 2; (b) a single `_fail(message, code)` helper that prints `error: {message}` to stderr and exits with that code, mapping missing config/urdf/package → 3, cache miss / not found → 4, already-exists → 5, leaving usage at 2; (c) `--near-match/--no-near-match`; (d) the exit table from R2 goes in the epilog.
* **Exit question**: can a caller distinguish "config missing" from "package not found" from "cache miss" from "already exists" by exit code alone (4 distinct non-zero codes), and does `isonome deploy pkg.zip --protocol bogus` exit 2 naming the four choices?
* **Do NOT**: do not adopt sysexits' 64–78 numbering (a CLI called by shells and `uvx` should stay in the 0–5 range); do not change the usage-error rc 2; do not remove typer's `Did you mean` suggestion.
* **Detection**: `enum_literal_or_choice_types_in_cli == 0`; `distinct_error_codes == 2`; `app_errors_with_error_prefix == 1 of 4`.

### DEP-055 — no plugin discovery, and a stale `isonome.egg-info/` (0.1.0, zero entry points) shadows the installed distribution whenever the checkout is on `sys.path`
* **Blocking**: any plugin design for the CLI (a custom `deploy` transport, a custom `calibrate` validator); any `--version` implemented via `importlib.metadata`; reproducible test environments.
* **Suggested first scope**: delete `isonome.egg-info/` (or `.gitignore` it) and add a test that under a repo-first `sys.path`, `importlib.metadata.version("isonome") == pyproject version` and the declared entry-point groups are visible; then either (i) declare `[project.entry-points."isonome.commands"]` and load it in `cli.py` with `entry_points(group=…)`, or (ii) record "no CLI plugins" in the docs and close the question.
* **Exit question**: with the repo first on `sys.path`, does `importlib.metadata.version("isonome")` return 0.2.0, and does a test plugin package declaring `isonome.commands` appear in `cli.py`'s command list?
* **Do NOT**: do not add a plugin hook system before one consumer exists; do not couple plugin loading to `AppConfig.layers_dir` (DEP-046, still unread); do not move the `console_scripts` entry.
* **Detection**: `python -c "…shadowed_version"` → `0.1.0`, `shadowed_entry_point_groups` → `{}`.

---

## 11. Cross-domain impact

**Topic 3.1 (open-source agentic SDK) — the same surface, one layer up.** That report
measured that the declared install could not import the agent (DEP-044, resolved) and
that `isonome init`'s own scaffold test failed (DEP-045, resolved). This report measures
the surface those two fixes feed into: the CLI now constructs, boots and scaffolds, but
the *document* that should make it usable is missing and the distribution it would run
from is not published (404). SDK-001's own recommendation (README as product) and this
one (README as CLI reference) converge: the same 8 commands are the "one thing a new
user tries first".

**DEP-047 (version skew / release hygiene).** The egg-info shadow here is the same
0.1.0/0.2.0 skew seen there, but with a different mechanism: not the wheel, not the
docs, but `importlib.metadata` resolution on `sys.path`. A `--version` fix that reads
`importlib.metadata` will reproduce the bug inside the repo; the fix must read the
package's own `__version__` or the built metadata, not "the first distribution named
isonome on the path".

**Role B dashboard.** The dashboard is the graphical read of the same state
(`/api/state`); the CLI has no `state`/`snapshot` command and no `--json` at all. A
developer with no browser — a cron job, a CI log, a remote shell — cannot get any
framework state from the CLI. A `isonome state --json` (read-only, one snapshot) would
be the textual twin of the dashboard's Overview panel and the cheapest bridge between
the two surfaces (the snapshot already has a `model_dump` after iteration-058).

**The cron/agent loop itself.** These scheduled agents shell out and parse. Every agent
in this pipeline is a CLI consumer: whatever the CLI emits on stdout is the contract the
next agent parses, and today that is prose for 5 of 8 commands. The "stable, discoverable
interface" pattern is written from the trajectory corpus: an agent that guesses flags
(errors like `unrecognized arguments` appearing 31 times) or that cannot tell
success-from-silence wastes turns [3]. This is not a documentation nicety for this
pipeline; it is the pipeline's own input.

**Pillar/behaviour symmetry.** The framework treats every behaviour it cares about as a
measured contract with a probe and a pin (this is the house style — 90+ probes and
thousands of pins). The public CLI is the one behaviour with no pin on the text a user
reads: 1 occurrence of `--help` in 3,489 tests. A golden `--help` snapshot would be the
CLI's equivalent of `tests/test_snapshot_serialization.py`, and it fits the same
discipline.

**Distribution chain.** `uvx`/`pipx run`/`npx` [14][15][16] all short-circuit to "is
there a published artefact"; PyPI 404 makes the whole npx-ergonomics conversation moot
until publish. Conversely, publishing without `--version` produces a CLI that cannot be
pinned or supported: the first bug report will not say which version broke. These two
should ship in the same change.

---

## 12. Open questions

1. Should `init` refuse to write into a non-empty directory (it refuses on an existing
   path but accepts a directory that exists and is empty)? Measured only the exists
   path (`Error: demo/ already exists`, rc 1).
2. Does `calibrate`'s JSON on stdout plus `Exit(1)` when not certified read as a
   contract, or should non-certification be a distinct code (3)? Not measured here
   (calibration is a long pipeline; the branch is static in cli.py:468-470).
3. What does `--show-completion` do on Typer 0.35 when the shell argument is a
   supported choice vs a typo? All four returned the bash script; is there a shell that
   produces a different one (e.g. the value must be spelled `bash` only and the others
   fall through to the default)? A 10-second check on the Typer source would settle
   whether this is a Typer bug to report upstream.
4. Should the CLI gain a `state`/`snapshot` command (see §11) or is the dashboard's
   HTTP endpoint the only read surface by design?
5. XDG: every path defaults to `~/.isonome/…` (`~/.isonome/cache`,
   `~/.isonome/calibrations`, `~/.isonome/deployments`) and `XDG_CACHE_HOME` /
   `XDG_DATA_HOME` are never read [27]. 12-factor CLI rule 12 asks for XDG [2]. In a
   container or CI, `$HOME` is set but a sandbox may want the cache elsewhere; this
   probe's cells already pass `--cache-root` explicitly for that reason. Worth a
   decision (read XDG, or document the flag as the override — it exists).

---

## 13. Literature

1. A. Prasad, B. Firshman, C. Tashian, E. Parish — *Command Line Interface Guidelines*.
   <https://clig.dev/> — help (extensive on request, concise by default, examples
   first, link to web docs), exit codes mapped to failure modes, stdout/stderr split,
   argument-parser advice, discoverability ("suggest what command to run next"),
   spelling suggestions.
2. J. Dickey — *12 Factor CLI Apps* (Heroku, 2018).
   <https://medium.com/@jdxcode/12-factor-cli-apps-dd3c227a0e46> — great help is
   essential, prefer flags to args, make the version findable, mind the streams, error
   messages with code/title/description/fix/url, be speedy (<500 ms), XDG.
3. M. Monperrus — *Agent-Native CLI Design Patterns* (2026-10-15).
   <https://www.monperrus.net/martin/agent-native-cli-design> — headless by default,
   honest exit status, machine-readable JSON, explicit input channels, bounded
   execution, clean result channel, dry-run, retry-safe mutations; the Scalekit `gh` vs
   MCP benchmark (200–9,000 vs 32,000–82,000 tokens; 100% vs 72%; $3.20 vs $55.20).
4. Arcjet — *Designing a CLI for AI agents*.
   <https://arcjet.com/blog/designing-a-cli-for-ai-agents> — distinct exit codes (1
   general, 2 auth, 3 validation, 4 confirmation required), JSON errors on stderr, TTY
   detection to default to JSON off a TTY.
5. T. Chow — *7 Principles for Agent-Friendly CLIs*.
   <https://trevinsays.com/p/7-principles-for-agent-friendly-clis> — JSON on
   data-bearing commands, exit 0/non-zero, stdout data vs stderr diagnostics, suppress
   colour/spinners when not a TTY.
6. S. Dzumak (kumak) — *Self-Documenting CLI Design for LLMs* (2025-11-28).
   <https://kumak.dev/self-documenting-cli-design-for-llms/> — progressive disclosure,
   `--help --json`, `--list`, `--describe`, search, teaching errors with suggestions.
7. *Designing CLIs for AI Agents — Synthesis* (lescientifik/pm-tools).
   <https://github.com/lescientifik/pm-tools/blob/main/cli-design-for-agents.md> —
   semantic exit-code table (0 / 1 / 2 / 3+), output design, discovering capabilities.
8. J. King — *Designing CLIs people want to use*.
   <https://www.juststeveking.com/articles/designing-clis-people-want-to-use/> — "one
   exit code is not enough", document the codes in help, `--version` is easy to forget.
9. Python Packaging User Guide — *Creating and discovering plugins*.
   <https://packaging.python.org/en/latest/guides/creating-and-discovering-plugins/> —
   three discovery approaches; `entry_points(group=…)` and `EntryPoint.load()`.
10. Python Packaging — *Entry points specification*.
    <https://packaging.python.org/en/latest/specifications/entry-points/> — group /
    name / object reference; `pytest11` example; recommendation to read with
    `importlib.metadata`.
11. setuptools — *Entry points*.
    <https://setuptools.pypa.io/en/latest/userguide/entry_point.html> — declaring and
    discovering entry points; `importlib.metadata` since 3.8.
12. virtualenv — *Plugin architecture*.
    <https://virtualenv.pypa.io/en/21.15.3/plugin/architecture.html> — four entry-point
    groups; the CLI parser is built dynamically from discovered plugins at startup.
13. uv — *Entry points / plugin entry points*.
    <https://docs.astral.sh/uv/concepts/projects/config/> — `[project.entry-points]`
    table; namespace the group by package name.
14. uv — *Tools* (uvx).
    <https://docs.astral.sh/uv/concepts/tools/> — run without installing; cached env;
    version pinning; `uvx` = `uv tool run`.
15. pipx — *Comparisons* and *Running applications*.
    <https://pipx.pypa.io/latest/explanation/comparisons.html>,
    <https://pipx.pypa.io/stable/tutorial/run-applications.html> — `pipx run` vs `uvx`
    vs `npx`; ephemeral run caches (pipx 14 days); `--refresh`.
16. npx mental model write-up (taekyo-lee).
    <https://taekyo-lee.github.io/en/blog/npx/> — npx cache under `~/.npm/_npx`, no PATH
    registration, `uvx --from pkg==ver` equivalence, pin the exact version.
17. Diátaxis (D. Procida) — <https://diataxis.fr/>, and *The map* /
    <https://diataxis.fr/map/> — tutorials / how-to / reference / explanation as four
    needs, and reference as "accurate, complete, reliable information".
18. J. Howard — *The /llms.txt file, v2.1* (proposal, 2024-09-03).
    <https://llmstxt.org/>
    **18b.** agenticweb.wiki — *llms.txt adoption* — reports Google does not read it and
    most files get no AI requests. <https://agenticweb.wiki/protocols/llms-txt/>
19. `sysexits.h` — Linux man-pages <https://man7.org/linux/man-pages/man3/sysexits.h.3head.html>;
    FreeBSD <https://man.freebsd.org/cgi/man.cgi?query=sysexits> (marks the interface
    deprecated; `EX_USAGE` 64, `EX_NOINPUT` 66, `EX_CANTCREAT` 73).
20. Cobra — *Generate LLM-Ready CLI Docs*.
    <https://cobra.dev/docs/how-to-guides/clis-for-llms/> — `doc.GenMarkdownTree`
    / `GenManTree` / `GenReSTTree` from the command tree; doc comments become help.
21. Cobra `doc` package API. <https://pkg.go.dev/github.com/spf13/cobra/doc>.
22. I. ururueta — *Documenting CLIs*.
    <https://www.irurueta.com/ai/cli-for-agents/documenting-clis.html> — picocli
    `ManPageGenerator` (AsciiDoc), `clap_mangen` (ROFF), Cobra `GenMarkdownTree`; the
    checklist "`--help`, completion, man pages, the reference … all generated from the
    command tree".
23. oclif — *Plugins* and *API Reference* (command discovery, topics, hooks).
    <https://oclif.io/docs/plugins/>, <https://oclif.io/docs/api_reference/>.
24. Salesforce — *Overview of Salesforce CLI Plugins*.
    <https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_plugins.meta/wiki/cli_plugins_architecture_oclif.htm>.
25. Salesforce — *Hooks* (`init`, `prerun`, `postrun`, `command_not_found`).
    <https://developer.salesforce.com/docs/platform/salesforce-cli-plugin/guide/hooks.html>.
26. Click — *Testing Click applications* (`CliRunner`, exit codes, output capture).
    <https://click.palletsprojects.com/en/stable/testing/>.
27. FDO — *XDG Base Directory Specification* v0.8.
    <https://specifications.freedesktop.org/basedir/latest/>
28. *Testing Shell Completion in Python CLIs* (Typer `complete_bash` protocol,
    `CliRunner` with `prog_name`, one real-bash test in CI).
    <https://www.python-cli-toolcraft.com/advanced-input-parsing-user-experience/shell-completion-for-python-clis/testing-shell-completion-in-python-clis/>
29. *Python CLI Apps With Click and Typer* — Typer adds `--install-completion` and
    `--show-completion` to an installed app; completion only works for installed
    commands, not `python script.py`. <https://pynative.com/python-click-typer/>
30. *CLI-Anything: Towards Agent-Native Computer Use* (arXiv 2606.03854).
    <https://arxiv.org/html/2606.03854> — dual-mode CLI (REPL + one-shot), Click group
    with `invoke_without_command`, `--json`, `--dry-run`; "artifact validation over
    exit-code trust".
31. *Great Docs — CLI Documentation* (extracts `--help` from Click/Typer, Cobra, clap,
    urfave/cli into reference pages).
    <https://posit-dev.github.io/great-docs/user-guide/cli-documentation.html>
32. *Agent-Friendly CLI Spec / agentnative-cli* (monperrus cites it): 98 rules across
    three certification levels; eight principles.
    <https://www.monperrus.net/martin/agent-native-cli-design>

---

## 14. Reproduce

```bash
# the whole surface (8 cells, ~60–90 s; cells C/H spawn subprocesses)
python examples/cli_surface_probe.py --json

# one cell
python examples/cli_surface_probe.py --cell A
python examples/cli_surface_probe.py --cell C
python examples/cli_surface_probe.py --cell G

# the pins (95 tests)
python -m pytest tests/test_cli_surface_probe.py -q

# the facts behind the summary table
isonome --help | wc -c                      # 1920 at COLUMNS=100, 1702 at 80
isonome ; echo $?                           # rc 2, stderr, "Missing command."
isonome --version ; echo $?                 # rc 2, "No such option: --version"
isonome deply                               # "Did you mean 'deploy'?"
isonome cache list --cache-root /tmp/c ; echo $?   # [], rc 0
isonome cache lookup h t v --cache-root /tmp/c ; echo $?   # rc 1, no stdout
isonome --show-completion zsh | head -1     # the bash function, not zsh
bash -c 'isonome --show-completion bash; true' | wc -c   # 267
isonome --show-completion bash; echo $?     # from a non-shell parent: rc 1, "Shell sh not supported."
COMP_WORDS="isonome cache " COMP_CWORD=2 _ISONOME_COMPLETE=complete_bash isonome cache ""
                                            # lookup put list
python -c "import time,subprocess,sys; t=time.perf_counter(); subprocess.run([sys.executable,'-c','import torch']); print(round((time.perf_counter()-t)*1000),'ms')"
python -c "import importlib.metadata as m; print(m.version('isonome'))"   # 0.1.0 in the checkout, 0.2.0 installed
curl -s -o /dev/null -w '%{http_code}\n' https://pypi.org/pypi/isonome/json  # 404
```

Measured on 2027-01-01 in the project sandbox: Python 3.11.15, Typer 0.35.0, pydantic
2.14.4, torch 2.16.0+cpu. Full suite at the time of writing: **3,489 passed, 4 skipped**
plus the one env-only mujoco failure. Timing numbers vary ±2× with machine load; the
probe's pins are ratio-based for that reason (`cache_list > 3 × help`).

## 15. Resolution addendum — iteration-060 (2027-01-01)

DEP-052 landed the day it was registered. Re-measured after the change
(`python examples/cli_surface_probe.py --json`, Typer 0.35.0):

| quantity | §2/§8 value | now |
|---|---|---|
| `isonome --version` | rc 2 `No such option` | rc 0, `isonome 0.2.0` (stdout; same from checkout and `cwd=/tmp`) |
| root help chars (COLUMNS=100) | 1920 | 2425 (epilog + `--version` row) |
| `help_has_docs_url` / `help_mentions_exit_codes` | False / False | True / True |
| README mentions of the 8 leaf commands | 0 | 8 (1 each) |
| `--version` available for pinning (cell H) | False | True |

What the addendum changes in the *rules*, not just the numbers: §9 R2 said "exit codes
and streams are a contract". Trying `no_args_is_help=True` showed the contract has a
third leg — **which stream help lands on**. Typer writes the no-args help to *stdout*
while exiting 2, so a caller cannot keep reading "non-empty stdout = data". The flag was
reverted and bare `isonome` stays a stderr usage error; the command list remains one
`--help` away. Both the epilog and the generated README block state the coarse table
(0/1/2) and the docs URL, and both are generated from / pinned to the live tree
(`examples/gen_cli_readme.py --check`, `tests/test_cli_readme.py`).

Still open from §10: DEP-053 (no JSON channel on the 5 prose commands), DEP-054 (help is
not the parser contract: `--protocol` unconstrained, 5 failure kinds on exit 1), DEP-055
(plugin discovery; the stale `egg-info` shadow — `--version` deliberately reads
`isonome.__version__` rather than `importlib.metadata` because of it).

A probe caveat found while landing this: `_command_io()` classifies *every* module-level
function in `cli.py` by its `typer.echo` calls, so adding a private helper that echoes
(`_print_version`) made the probe report a ninth command emitting prose (3 JSON / 5 prose
became 3 / 6). The scan now skips underscore-prefixed helpers; any future probe that maps
AST functions to CLI commands should filter on the decorator, not on the presence of an
echo.
