# Configuration and reference

Everything you can tune, where files live, and how to check the plugin works.
Most people only need `/crosscheck-setup`; see the [README](../README.md).

## Saved config

Engines, models and efforts are saved by `/crosscheck-setup` in `config.json`,
in the state root next to `logs/` and `state/` (it is never pruned). You can
also manage it directly:

```bash
crosscheck --config get
crosscheck --config set --engine E --claude-model C --codex-model M \
  --claude-effort G --codex-effort F [--gemini-model N --gemini-effort H]
```

- The first five flags are required. The Gemini pair is optional and defaults
  to `default` and `high`. `set` replaces the file whole, which also
  repairs a corrupt one.
- `E` is one engine, the legacy `both` (Claude and Codex), or a comma list in
  any order (`claude,gemini`), saved in the order Claude, Codex, Gemini.
- Effort for Claude and Gemini is `low`, `medium`, `high`, `xhigh` or `max`;
  for Codex `low`, `medium`, `high` or `xhigh`.
- **Several Claude advisors.** Add one `--claude-advisor 'MODEL|EFFORT[|LABEL]'`
  per advisor (1 to 4; the label is optional, up to 30 letters, digits, spaces
  and `. _ -`). They are saved as `claude_advisors` in `config.json`; advisor 1
  is also `claude_model`/`claude_effort`, which `set` keeps equal to it. Each
  advisor runs as its own `claude -p` in parallel with the other engines and
  is called `claude`, `claude2`, `claude3`, `claude4` in reports, finding
  sources and `--stats`. A config saved without `claude_advisors` is one
  advisor, with nothing to migrate. `config get` also prints `run_engines`
  (the engines with every advisor listed), which is what an audit launches.
  Each advisor has its own timeout budget (from its effort), and each costs a
  full audit of its own.
- **Cost keys (all on by default).** They are saved in `config.json`, a full
  `set` keeps the saved values, and given alone they change just those keys:
  `crosscheck --config set --single-engine-max-bytes N --plan-claude-effort E --verdict-record on|off`.
  - `single_engine_max_bytes` (default 8000, `0` turns it off): a plan prompt
    smaller than this, counted before the context bundle, runs ONE engine when
    two or more are configured (codex if configured, else the first), and so do
    its scoped rounds. `crosscheck --engines-for --prompt-file PF` prints the
    engines to launch. If that one engine fails, the skill launches the next one.
  - `plan_claude_effort` (default `medium`; `low`..`max`, or `inherit` to give
    every advisor its own effort back): the effort of every Claude advisor in
    plan audits (a plan-review run, or a research run whose prompt opens with
    `ROUND:`). It is the `effort` of the run line in `metrics.jsonl`, next to
    `cost_usd`.
  - `verdict_record` (default on): `crosscheck --verdict` writes a `verdict`
    line per round (see "Verdict" below). Off prints the verdict only.
- **Verdict.** `crosscheck --verdict [--hash H] --round N [--scope full|delta]
  --report ENGINE:PATH ...` counts the severities of every report itself and
  prints `verdict: approve` (no CRITICAL or HIGH in any report) or `verdict:
  another round`, then the totals. It fails closed: a report with more `Kind:`
  or severity-looking lines (any case, a `Severity:` label) than findings read,
  with no closing `Coverage:` line, or that is a partial answer from a timeout,
  prints `another round` and an `unverified:` line. The `verdict` line it appends to
  `metrics.jsonl` (hash, round, scope, engines, per-engine counts, verdict) is
  a separate type from the model's `findings` line, so the CRITICAL gate, the
  stats tables and the nightly dream still read one line per round; `--stats`
  adds a `Veredictos del script` line. Without `--hash` (an on-demand audit)
  the hash is taken from the reports' own text.
- **Cost per ticket.** Every `run` line carries `ticket` when the working
  directory is on a branch named `KEY-123` or `team/key-123-something` (two or
  more letters, any case, stored upper-case), next to
  `repo`, `started_at` and `cost_usd`, which is what a per-ticket cost sum
  reads. Only Claude runs report `cost_usd`; Codex and Gemini runs record
  tokens and `cost_usd: null` (they bill on a subscription).
- Model IDs are opaque strings: they may not be empty, start with `-`, or
  contain whitespace or shell metacharacters. If you compose the command by
  hand, single-quote every value.
- Gemini model IDs are base IDs (no `-high` or `-low` suffix); the effort goes
  in its own flag.
- The model value `default` means "start the engine without a model flag": it
  uses the engine's own default model, so it never goes stale. It is the
  built-in fallback for Codex and Gemini when nothing is saved. The saved
  config keeps `default` as typed; the audit prints a
  `crosscheck-model: <engine> ran <model> (configured <value>)` line above the
  report whenever it can tell which model actually ran (Claude and Codex can;
  `agy` names none, so Gemini says `ran unknown`).

### Listing and checking models

```bash
crosscheck --config models <claude|codex|gemini>
crosscheck --config check [--engine E --model M [--effort F]]
```

- `models` asks the engine's own CLI for what it can run, newest first:
  `agy models` for Gemini (effort suffixes stripped), `codex debug models` for
  Codex (hidden entries dropped). Claude Code has no listing, so it prints its
  aliases (`fable`, `opus`, `sonnet`, `haiku`). A listing is a suggestion: an
  account can still be refused a listed model, which only a real call shows.
  `codex debug models` refreshes Codex's own `models_cache.json`, as every
  `codex exec` does; nothing in `~/.codex/config.toml` or the login is touched.
- `check` runs one tiny real call per engine through the same command an audit
  uses (same flags, read-only, same account), in a throwaway state directory,
  so it leaves no report, log or metrics line behind. With no flags it checks
  every saved engine (each Claude advisor by id, `claude2: ok MODEL`), one line each: `codex: ok MODEL`, `codex: FAIL MODEL:
  reason`, or `codex: TIMEOUT MODEL: could not confirm`; exit 0 only when all
  are ok. With `--engine/--model` it checks one candidate and never reads the
  saved config, so a corrupt one cannot block `/crosscheck-setup`.
  `/crosscheck-setup` runs it before saving and saves nothing that fails. The
  budget is 300 seconds per engine (`CROSSCHECK_CHECK_TIMEOUT`).
- At audit time, an engine refused for its model reports `model MODEL not
  available for this account, run /crosscheck-setup` in the round summary and
  the log. The other engines carry on and no other model is tried.

## Environment variables

Optional. All but `CROSSCHECK_UNATTENDED` are read by `hooks/crosscheck.sh --run`:

| Variable | Default | Purpose |
|---|---|---|
| `CROSSCHECK_MODEL` | from `config.json`, else `default` (Codex's own default) | Model passed to `codex exec -m`. Overrides the saved choice. |
| `CROSSCHECK_EFFORT` | from `config.json`, else `medium` | `model_reasoning_effort` passed to Codex (`low`, `medium`, `high`, `xhigh`). Overrides the saved choice. |
| `CROSSCHECK_TIMEOUT` | by effort: `low`/`medium` 600, `high` 1200, `xhigh`/`max` 1800 | Budget, in seconds, for each engine call (Claude, Codex or Gemini, by that engine's effort). Set explicitly, it wins over the effort-based default. Runs in the background, so this only matters if an engine is genuinely stuck. |
| `CROSSCHECK_STATE_DIR` | unset | Override where logs and state live entirely. |
| `CROSSCHECK_UNATTENDED` | unset (off) | `1` turns on [unattended mode](how-it-works.md#unattended-mode). Read by the hook from its own environment: set it where Claude Code is launched. No config key or flag does the same. |

**About the default Codex model:** with nothing saved, Codex runs without a
model flag and uses its own default, which is always one your account can use.
A specific model that your ChatGPT account does not support fails with `model
MODEL not available for this account, run /crosscheck-setup`; pick another one
there, or use `default`.

**About the default Codex effort:** `medium`, not `high`, unless you pick
otherwise in `/crosscheck-setup`. Measured in practice, `high` took Codex up to
roughly 11 minutes on some plan reviews. That's a real cost even with nothing
else waiting on it, and one good result at `high` isn't evidence it's worth
paying by default.

## Where logs and state live

Resolved in this order:

1. `CROSSCHECK_STATE_DIR`, if set.
2. `$CLAUDE_CONFIG_DIR/plan-mode-crosscheck`, if `CLAUDE_CONFIG_DIR` is set
   (this is how Claude Code multi-profile setups pick a config directory other
   than `~/.claude`).
3. `~/.claude/plan-mode-crosscheck`, otherwise.

Inside that directory:

| Path | What it holds | Pruned |
|---|---|---|
| `config.json` | Your saved engines, models and efforts | Never |
| `metrics.jsonl` | Counts per run and round (see [Metrics](#metrics)) | Never |
| `logs/crosscheck.log` | Structured, one line per run | No |
| `logs/crosscheck.stderr.log` | Codex's own stderr, timestamped and delimited per call | No |
| `state/` | One small JSON file per plan hash (`pending`, `reviewed` or `skipped`) | After 7 days |
| `state/reports/` | The full text of every report, so a large one is never lost | After 7 days |
| `state/tmp/` | Prompt files staged before a run | After 7 days |

## Privacy of prompts, reports and state

Plan text, the original request and the engines' findings can contain secrets
or PII, so `hooks/crosscheck.sh` treats all of it as sensitive:

- The prompt handed to `codex exec` travels over its stdin, never as a process
  argument, so it isn't visible to `ps`, `/proc`, or other same-user process
  inspection. `agy` has no stdin mode, so for Gemini the assembled task is
  written to a `0600` file in a per-run `0700` directory under `state/tmp`,
  and only a fixed sentence naming that file goes in argv. The file is deleted
  when the run ends and any left over by a killed run is pruned after 7 days.
  `agy`'s stderr goes to a per-run file that is deleted with it, not to the
  persistent log (a failed run logs one capped line of its error).
- Everything the script creates under its own state directory (prompts,
  reports, state files, logs) is created under a `umask 077` the script sets
  for itself: new directories `0700`, new files `0600`. This only applies to
  paths the plugin manages; a custom `CROSSCHECK_STATE_DIR` you point elsewhere
  isn't recursively re-permissioned.
- `--out` (used internally and by `--selftest`) is confined to resolve strictly
  under the state root; this protects against an untrusted or injected path
  value and against an ancestor directory being swapped out during the long
  engine call, not against a concurrent same-user attacker winning the exact
  final rename.

## Metrics

Every audit leaves numbers behind in `metrics.jsonl`: which engine and model
ran, the round, and how many findings of each severity each engine (Claude,
Codex, Gemini) found. With several engines it also records which findings only
one engine found, or which engines found together (`claude`, `codex`, `gemini`,
`claude+gemini`, `ambos` for Claude and Codex, ...). It stores counts and short
labels only, never finding text, so it is safe to keep and share even when the
plans were about private repos.

```bash
crosscheck --stats
```

prints the totals. To combine several instances, pass each one's file (with
explicit paths it reads only those):

```bash
crosscheck --stats ~/.claude/plan-mode-crosscheck/metrics.jsonl \
  ~/.claude-me/plan-mode-crosscheck/metrics.jsonl
```

Each run line also carries when it started and ended, how long it took, whether
it succeeded, was degraded (some tool calls failed or were denied, with their
counts), failed or timed out (with the engine's error), and the tokens it
used (Codex from its event stream, Claude and Gemini from their JSON result,
Claude with cost, Gemini with cost `null` because `agy` reports none). After
each round the skill records what it did with every finding (incorporated,
rejected with a short reason, or not applicable), and `--stats` shows the
acceptance rate per engine and model. A finding with no reason stores `null`
(older lines may hold `""`, read as the same thing). Successful research runs
and legacy `--record` runs are listed in their own section, not in the audits
table; failed or timed-out runs of any mode are counted in the failed section,
apart from each other by mode. A degraded run is a published audit: it stays in
the audits table and is also counted on its own line. If a round's findings were never recorded, the
next `ExitPlanMode` hook call notes it as unknown and `--stats` counts those
rounds apart, so they never skew the rates.

Counting starts the day you install the version that added metrics; old reports
are not parsed.

## Kill switch

Touch `<state dir>/state/DISABLED` to disable the hook entirely until you
remove that file. No restart needed; it's checked on every hook invocation.
This does not affect manual `/crosscheck`, which is a separate path by design.
In unattended mode the file is ignored (the session could create it): unset
`CROSSCHECK_UNATTENDED` instead.

## Verifying it works

From a checkout of this repo:

```bash
./hooks/crosscheck.sh --selftest
```

Or, inside a Claude Code session with the plugin enabled: `crosscheck --selftest`.

It runs the full state machine (hash-keyed pending, reviewed and skipped
transitions, `--run` in both modes against stubbed Claude, Codex and Gemini
binaries, `--config`, `--prepare`, `--record`, `--skip`, argument validation,
state-root resolution) with no real API calls and no ChatGPT or Google auth
needed (a sentinel `agy` first on `PATH` fails the run if any test reaches the
real one).

The checks are split into sections that run at the same time, each in its own
process and temporary folder, and the second run under the system bash shares
the same pool, so the whole suite takes about a minute on a 12-core Mac. There
is one job per core; `CROSSCHECK_SELFTEST_JOBS` lowers it. Each section's output prints whole when all are done, and the last
line names the sections that failed. `--selftest <section>` runs one of them and
prints as it goes (an unknown name lists them).

It does not confirm that the Codex CLI or `agy` is installed and signed in, or
that the skill behaves correctly inside an actual Claude Code session. For
that, try both routes for real (`/crosscheck`, and a real Plan Mode session
through to `ExitPlanMode`) and check `logs/crosscheck.log` (lines carry
`engine=claude`, `engine=codex` or `engine=gemini`).
