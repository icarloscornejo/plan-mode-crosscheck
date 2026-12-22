# How it works

The details behind the [README](../README.md): the pieces, the review rounds,
and how isolated each engine is.

## The pieces: one hook, two skills

**Hook** (`hooks/crosscheck.sh`, `PreToolUse` on `ExitPlanMode`): pure bash and
`jq`, no audit call. It hashes the plan text (`tool_input.plan`) and checks a
small state file for that hash:

- No decision on record yet: mark it `pending`, **deny** the `ExitPlanMode`
  call with a reason telling Claude to ask you and invoke the `crosscheck`
  skill.
- Already `reviewed` or `skipped` for this exact plan text: **allow**.

Because the hook never runs an audit itself, it returns in a fraction of a
second every time. There's nothing to wait on.

**Skills** (`skills/crosscheck/SKILL.md`, invoked by Claude after the deny; and
`skills/crosscheck-research/SKILL.md`, small and self-contained, for an
on-demand audit via `/crosscheck-research`): assemble the actual request (the
plan plus the original task, or whatever's live in the conversation for an
on-demand one), runs the engines in the background via the `Bash` tool, waits
for the result, and relays the findings to you in its own words rather than
dumping the raw report. On the plan-review path, a successful run marks that
plan's hash `reviewed`, which is what lets the next `ExitPlanMode` call
through. With the Claude engine, the skill itself makes the `Agent` call
(a shell script cannot) and the script only does the mechanical halves:
`crosscheck --prepare` assembles the task and `crosscheck --record` publishes
the report, so the `ExitPlanMode` gate sees the same `reviewed` state whatever
the engine. It invokes the CLI as a bare `crosscheck` command rather than a
full path: this plugin ships a thin wrapper at `bin/crosscheck`, and Claude
Code adds an enabled plugin's own `bin/` directory to `PATH`, so the skill
never has to know (or guess wrong, across installs and updates) where the
plugin actually lives on disk.

**Setup skill** (`skills/crosscheck-setup/SKILL.md`, `/crosscheck-setup`):
asks for engines, models and efforts and saves them with
`crosscheck --config set`.

If the plan changes after being reviewed or skipped, its hash changes too, and
the whole cycle starts over for the new text. You can't silently carry a stale
approval forward onto a plan that's since been edited.

**Skipping needs your answer.** `crosscheck --skip --hash H` (and
`--accept-critical`, which lets an unedited plan with CRITICAL findings
through) only works after you answered the matching `AskUserQuestion`: a
`PostToolUse` hook on that tool records your answer as a one-use token for that
plan hash. If that hook ever fails, type it yourself in the prompt:
`! crosscheck --skip --hash H --manual` (logged as manual). This stops the
model from skipping on its own; it is not a sandbox, both run as your user.

## Failure handling

If an engine isn't available (Codex not installed, not logged in, timed out,
`agy` missing or not signed in, or the subagent returns nothing), the skill
tells you which one failed and why (for Gemini, `agy`'s own message). With
several engines, if some failed and at least one worked, it carries on with
the ones that worked. An `agy` run that succeeds with an empty answer counts
as failed, never as a clean review. So does a Codex run where every tool call
failed: it never read the repo. If only some calls failed (or Claude or Gemini
had actions denied) the report is published as `degraded`, with a line at the
end saying so. If every configured engine fails, it marks
that plan's hash `skipped` so you aren't stuck waiting on a broken tool, and
continues. A model the account cannot use is reported as `model MODEL not
available for this account, run /crosscheck-setup` (from Codex's `model_not_found`,
Claude Code's "issue with the selected model" or `agy`'s "invalid model
selection"), in the round summary and the log; no other model is tried, and the
other engines carry on. `/crosscheck-setup` prevents it by checking each chosen
model with one tiny real call before saving, and `crosscheck --config check`
repeats that check on the saved models. A corrupt `config.json` is handled the same way (`--skip` never
reads the config) and is repaired by re-running `/crosscheck-setup`. You always
find out; you're never blocked indefinitely.

## How isolated each engine is

- **Codex** runs `codex exec` under a read-only sandbox, as a separate process.
- **Claude** is a separate `claude -p` process with `--safe-mode` (no
  CLAUDE.md, skills, plugins, hooks or MCP servers, so no recursion into this
  plugin) and `--tools Read,Grep,Glob` (no Bash, Edit or Write), a fresh
  context and your normal Claude login. It is read-only by tool restriction,
  not by an OS sandbox. For a plan that spans repos, the git roots of the
  sibling repos the prompt names (`../x/...`, absolute or `~/` paths) are added
  with `--add-dir`, never your home directory, a dot folder or the state dir.
- **Gemini** runs the Antigravity CLI read-only (`--mode plan --sandbox`;
  `--disable-slash-commands` is not used because `agy` then ignores
  `--mode plan`). `agy` only reads the directory you launched from and its own
  task directory, so when you launch from a subdirectory of a git repo the
  repo root is added as well (never `/`, never your home directory, and paths
  a task names outside that root and its sibling repos stay denied, with the
  path in the log; sibling repos the task names are added too, as for Claude).
  A denied read is told to be survivable: the model continues and names the
  denied path in its Coverage line. A
  quota error (429) marks Gemini skipped until the time `agy` gives, and later
  rounds skip it without calling `agy`. A Codex usage limit that names its
  reset time does the same for Codex (delete `state/codex-skip-until` to try
  sooner). A run that times out with a partial
  answer that already has findings is published as degraded. `agy` (1.5.6) has no flag to turn off MCP
  servers, extensions, hooks or workspace rule files, so those load as they
  would in your own `agy` session. `agy` has no stdin mode for the prompt, so
  the task goes through a `0600` file the run deletes afterwards, and the task
  ends with a read-proof line that the reply must open with: a reply that does
  not echo it is a failed run, not a review. `agy` in print mode cannot ask
  for approval, so it denies any shell command the model tries (even a plain
  `ls`) and ends the turn with an empty answer. The task therefore tells the
  model to use only its file reading and search tools; `agy` denies every
  shell command, and a run that still ends that way fails with
  `denied: command`. No allow rules are added: they did not fix it alone and
  would let the model read paths outside the repo. Failures (not signed in, quota,
  unknown model, timeout, empty answer) are reported with their reason, never
  as an empty review.

## Several Claude advisors

The Claude engine can be configured as 1 to 4 advisors, each with its own model
and effort. Internally an advisor is just one more engine id: advisor 1 is
`claude`, the others `claude2`, `claude3`, `claude4`. `crosscheck --config get`
prints them in `claude_advisors` and lists what an audit launches in
`run_engines` (the configured engines with every advisor listed). The skill
starts one `--run --engine <id>` per entry, in parallel with the other engines,
and each has its own process, model, effort and timeout budget. The id is the
advisor's label in the `engine` of its `run` metrics line, in finding sources
(`claude2`, `claude+claude2`, `claude2+codex`; only exactly claude plus codex is
`ambos`), in `--engines` and in `--stats`, so every finding names the advisor
that raised it. A scoped round after a CRITICAL or change HIGH re-checks with
every advisor. A config saved with a single Claude is read as a list of one.

## Review rounds

If a finding changes the plan text, that's a new hash, and the cycle above runs
again on it: the hook denies `ExitPlanMode` again, and Claude asks again
whether to audit. That's not a bug, it's the same one-hash-one-decision gate
applying to the plan's new text. Every round is an independent audit; there's
no state that numbers rounds against each other or remembers what an earlier
round found (each round's prompt carries a `PRIOR ROUNDS` summary instead,
assembled by the skill).

Because each round is independent, the `crosscheck` skill posts every finding
from the round that just finished as plain chat text, one at a time, ordered
by severity, **before** asking whether to run another round or stop, never as
a bare count or trend. A shrinking finding count doesn't tell you whether it's
safe to stop; the actual findings do. Right after the findings, the skill
states an explicit recommendation, one more round or show the plan, with
reasons that weigh this round's findings against what earlier rounds already
found, incorporated, or rejected, and only then asks you to decide, with the
recommended option listed first.

**There is no round cap** (except in [unattended mode](#unattended-mode)). Version 3.2.0 capped rounds at 3 so each one would
be as valuable as possible, but a cap only cuts rounds off; it does not make
any of them find more. 3.3.0 removes it and goes after the cause instead, so
that every round is written as if it were the only one:

- The auditor is told this is the only review the plan will get, and sweeps
  every path the plan adds or changes against every existing mechanism those
  paths touch (state, permissions, counters, error handling, cleanup, gates),
  checking sibling paths for the same defect. The old "at most 8 findings"
  limit is gone; "do not pad" stays, so nothing is reported just to have a
  finding.
- The sweep stays tied to what the request and the conversation require, plus
  what the plan changes and what depends on it. It is not a survey of the
  project.
- Fixes cover every instance of a defect, not only the one cited, and from
  round 2 on the prompt carries `CHANGES SINCE LAST ROUND`, which the auditor
  reviews as unreviewed text.
- Each report ends with a `Coverage:` line listing what was examined, so "found
  nothing" can be told apart from "did not look".

Nothing loops on its own: every extra round still needs your explicit "Otra
ronda", with the skill's recommendation in front of you.

### Scoped rounds (3.9.0)

With a user answering, there is still no round cap and no limit that scales
with the size of the change. A size-based limit would be the 3.2.0 cap again, and the 3.3.0
reasoning still holds: a cap only cuts rounds, it does not make any of them
find more. Size does not predict rounds anyway: in two measured tickets the
small change took 6 and 8 rounds, because after the first rounds every HIGH was
about how the work is run, measured or approved (each fix creating the next
one), not about the change itself.

What 3.9.0 adds is a cheaper next step for exactly that case. Each auditor now
labels every finding `Kind: change` (a defect in what the plan delivers,
including a stale or contradictory description of what will be built) or
`Kind: process` (how the work is run, measured, approved or worded); in doubt,
change. The labels are the auditors', never the orchestrator's, which can only
raise a finding to `change`. `crosscheck --next-round --round N
[--scoped-streak S] --item SEV:KIND:STATUS ...` is a pure function (it writes
nothing) that turns the round's findings into `scoped` or `show` plus the
exact `--run` arguments to launch. Since 3.14.0 it never answers `full`: from
round 2 on a round only audits again the flagged points and what the plan
changed to fix them, with the bundle and the prior reports as context:

- any CRITICAL, or any HIGH that is `change` or has no valid Kind (rejected or
  not): `scoped`, every configured engine launched with `--run --scope delta`.
- only incorporated `process` HIGHs: `scoped`, one round with one engine
  (Codex when configured). `--scoped-streak` counts only these process-only
  rounds, so the skill passes 0 after a round launched for a CRITICAL or
  change HIGH.
- a `process`-only round right after a process-only scoped one, no HIGH at
  all, or only rejected `process` findings: `show` (a recommendation; "Otra
  ronda" still gives a full round).

The scoped prompt says that the independent derivation of the request and the
systematic sweep apply only to the flagged items (incorporated ones, and
rejected CRITICAL or change HIGH ones), the changes and the unchanged text they
contradict; a defect elsewhere is reported only at HIGH or above.

The skill must call the command and follow its answer, ask you before every
round as before, and offer a full round if a scoped run fails in every engine.

### Context bundle (3.14.0)

Every tool call of an auditor resends its whole context, and an audit made 6
to 19 of them (220k to 1.47M input tokens). `crosscheck --bundle --plan-file
PLAN [--prior-report REPORT ...]` builds the context bundle: it reads once what the plan names (paths, and
backticked symbols cut to the lines that hold them plus two lines of context)
and prints a `CONTEXT BUNDLE:` section that the skill appends to the round's
one prompt file, so every engine reads the same bundle and it is built once per
round. The auditor is told to read only what the bundle lacks and to label each
finding `Read: bundle`, `Read: repo <path:line>` or `Read: plan`.

What may enter the bundle: only tracked, regular, text files inside the git
root, with no dot directory or file in the path and no secret-looking name
(`*.pem`, `*.key`, `*credential*`, `*secret*`, ...), never a symlink. Caps: 6000
bytes per file, 12 files and 40000 bytes in all, 12000 more for prior reports,
which must be regular files directly in the reports directory. A bundle with
nothing to ship prints nothing.

`--stats` shows the effect: audits, tool calls (Codex) or turns (Claude,
Gemini) and input tokens per engine, round kind and bundle (with or without),
plus which read produced each finding, so a cap can be set later with data.
Both are recorded in the existing `metrics.jsonl`; old plans are not replayed
to compare quality.

What the measurements showed, stated plainly (replay of one saved ticket,
Codex gpt-6-luna high, 9 full against 9 scoped rounds on the same input, plus
the recorded rounds of two tickets):

- A scoped round is not cheaper per round: mean Codex input was 164,716 tokens
  scoped against 164,961 full (output and time were about 10% lower, within the
  spread). The saving comes from not running the Claude auditor in
  process-only rounds and from running fewer rounds. Projected on the two
  recorded tickets with their measured costs: about 4.5 USD of 7.2 (auditors
  plus orchestrator rounds) for the first and about 5.1 USD of 16.6 for the
  second, a projection, not a re-run.
- Scoped rounds lose process findings by design: the three process defects of
  the replay were seen almost only by full rounds.
- One CHANGE defect (a weak assertion on the real rate table) was seen by a
  full run and never by a scoped one (1 of 9 against 0 of 9).
- 4 of 9 scoped rounds reported nothing at all, against 0 of 9 full.
- The acceptance criteria were changed during the work by decision of Carlos:
  the first one (reproduce four specific defects with one run) was failed by a
  full-round control too, so it measured auditor chance. The replacement
  primary criterion (change defects present in 6 of 9 full runs must be present
  in 6 of 9 scoped) was empty twice; the verdict rests on a secondary
  criterion fixed beforehand (change defects present in 3 of 9 full runs, here
  two, were present in 2 of 9 scoped each).
- The real Stage 2 cost of a ticket under the new rule is still to be measured
  on the first comparable ticket after release.

Scoped rounds are in their own block of `--stats`, outside the per-engine
tables and acceptance rates, which keep describing full rounds.

## Unattended mode

With `CROSSCHECK_UNATTENDED=1` in the environment of the Claude Code process,
the `ExitPlanMode` deny orders the audit instead of asking for it, and the hook
decides from the reports `--run` saved, never from what the session says.

- **One id per round.** The `Hash de este plan:` of the deny is a random id,
  kept per session and plan file. Two sessions, or a new plan after one that
  passed, never share a pass.
- **What passes.** Every report recorded for the round must count as `approve`
  under `--verdict` (no CRITICAL or HIGH, readable, file unaltered), with at
  least one answer. A plan edited after a clean round, to fold in MEDIUM or LOW
  findings, passes. After a CRITICAL or HIGH it needs a new round. A round where
  an engine is still running waits.
- **At most 3 rounds.** After that the deny says to stop and ask the conductor.
  Engines that failed do not use up a round.
- **Skips.** Only an answer to a `[crosscheck:skip:<id>]` question opens a plan,
  and only the text it was asked about. `--manual` is refused and
  `--accept-critical` opens nothing.
- **Fail closed.** The `DISABLED` file is ignored, and a missing `jq`, an empty
  plan, no `session_id` or unwritable state deny instead of allowing.

Limits:

- The session runs as your user: it can forge metrics, state or an engine on
  `PATH`. The hook stops mistakes and shortcuts, not deliberate forgery.
- It does not check that the prompt held the whole plan, that every configured
  engine was launched (one clean answer is enough; the log names who answered),
  or how much changed after a clean round.
- A command cannot change the running hook's environment, but whether Claude
  Code reloads `env` from an edited settings file mid-session is not verified.
  If it does, a session could turn the mode off and get the attended gate.
- If the hook crashes or passes its 15 s timeout, Claude Code lets the tool
  through.

## The nightly dream (3.16.0)

`crosscheck --dream` learns from the audits of one local day: which findings
were real and which were false alarms, per engine. It reads the day's `run`
lines of `metrics.jsonl` and their reports (each run line now names its
report and carries its sha256, so a report that a later run replaced is
skipped). Outcomes (incorporated, rejected) live on the round's `findings`
line; they are joined to a run only when exactly one such line exists for its
hash, round and repo, and only the outcomes that name the run's engine.
Research audits have no hash, so a `findings` line that matches no run joins,
per engine, the latest run of its repo in the hour before it (and after that
repo's previous `findings` line). A report with no recorded outcome costs no
model call (`no_outcomes` counts them).

One `claude -p` per report (a cheap model, `haiku` by default) classifies the
findings; one more (`sonnet`) settles conflicts and nominates proposals. Both
run with `--safe-mode` and an empty `--tools` list: no shell and no network
tool. The CLI's own connection to the inference service is the only network
use. A 429 or any failed call stops the run with no branch, and the local
report says why (`dream_error`).

A day with no confirmed or reverted finding creates no branch. Failed audits
of the day are listed in both reports by cause (`failed_run: codex quota 2`);
the local one also keeps each engine's own error text.

The result is one commit on `dream/YYYY-MM-DD`, built in a detached worktree
from the newest dream branch not merged yet (else `main`). Your current
branch, index and working tree are never touched, and nothing is pushed. The
commit holds `dream/learnings.md` (per engine and category: real and
false-alarm counts, with a date), `dream/proposals.md` (a test, a mechanical
check or a REVIEW.md line for a category that came back in 2 or more rounds)
and a counts-only report.

The repo may be public, so no model text ever reaches git. The models answer
in a closed vocabulary (engine id, one of 12 categories, a verdict), and the
script computes every number and renders every line from a template. A line
of the base branch that does not fit a template is not republished: it goes
to the private `dreams/quarantine.txt` in the state directory. Nothing is
deleted: a line whose counts change moves under `## Superseded <date>`. A
`CONFLICT` marker is added when the organizer cannot decide. Private extras
(a report copy listing the units, the ledger of rounds behind the repeat rule)
stay in `<state>/dreams/`. That local report also holds the concrete
proposals, in the analyzer's own words, one per confirmed or reverted finding
that names a file: `proposal: <verdict> | <file> | <exact change>`.

```
crosscheck --dream --repo /path/to/plan-mode-crosscheck            # yesterday
crosscheck --dream --repo ... --date 2026-05-10 --dry-run          # what it would read
```

`--max-calls` (default 30, at least 2) caps the calls: one is kept for the
organizer and reports beyond the budget are listed as skipped. `--dry-run`
makes no call and writes nothing.

### Scheduling it with launchd

The plugin does not install anything. A launchd job that runs at 02:00 for the
day that just ended (save as `~/Library/LaunchAgents/crosscheck.dream.plist`,
then `launchctl load` it; adjust the paths, and point `CLAUDE_CONFIG_DIR` at
the profile whose audits you want read):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>crosscheck.dream</string>
  <key>ProgramArguments</key>
  <array>
    <string>/path/to/plan-mode-crosscheck/hooks/crosscheck.sh</string>
    <string>--dream</string>
    <string>--repo</string>
    <string>/path/to/plan-mode-crosscheck</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key><string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
    <key>CLAUDE_CONFIG_DIR</key><string>/path/to/your/claude-profile</string>
  </dict>
  <key>StartCalendarInterval</key>
  <dict><key>Hour</key><integer>2</integer><key>Minute</key><integer>0</integer></dict>
  <key>StandardErrorPath</key><string>/tmp/crosscheck-dream.err</string>
</dict>
</plist>
```

The job needs `jq`, `claude` and `timeout` or `gtimeout` on that `PATH`. In
the morning, `git branch --no-merged main` shows the night's branch to merge
or drop.

## Why audit the finished plan, not research the whole time

Earlier versions of this plugin launched Codex the instant Plan Mode started
and fed it whatever your most recent chat message happened to be, on the
theory that running in parallel with Claude's own exploration was worth more
than waiting. In practice that meant Codex was as likely to receive a bare
"go ahead" or "sounds good" as an actual task description, and it would
confidently investigate the wrong thing. A finished plan does not have that
problem: it is, by construction, a complete, self-contained description of
what's being built. Trading the parallelism for a research target that's
actually worth researching turned out to be a better deal.
