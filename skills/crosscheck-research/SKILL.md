---
name: crosscheck-research
description: On-demand independent audit (entry B of crosscheck) of whatever is being discussed, or of a plan file a ticket runner wrote, from the engine(s) chosen in /crosscheck-setup (Claude, Codex, Gemini, alone or in parallel). Small and self-contained: use it instead of the full crosscheck skill when no Plan Mode hash is involved. Only when the user types /crosscheck-research or asks for a crosscheck of a plan file; it costs real time and model usage, never invoke it on your own initiative.
---

# Crosscheck, on demand

Entry B of crosscheck: no hash, no gating, nothing is blocked. `crosscheck` is
this plugin's CLI (on `PATH` while the plugin is enabled; if `command -v
crosscheck` fails, say so and stop, do not guess a path). A Plan Mode denial of
`ExitPlanMode` is the other entry, in the `crosscheck` skill.

## 1. Config

```
crosscheck --config get
```

Read `run_engines` (the engines the config has, order claude, claude2..4,
codex, gemini; each Claude advisor is an engine) and `claude_advisors`. Nonzero
exit: the config is broken, tell the user `/crosscheck-setup` repairs it, stop.

## 2. The request file

One `Bash` call, no `Write` tool (it prompts), quoted and unique heredoc
delimiter (a plan text with `$(...)` or a line `EOF` must stay inert):

```
umask 077
tmp="$(crosscheck --tmp-dir)"
pf="$tmp/request-<random-token>.md"
cat > "$pf" <<'CROSSCHECK_REQUEST_<random-token>'
<a self-contained description of what to investigate, in your own words: if
the user's last message alone would not do for someone with no context, it
does not do for the auditor>

SCOPE:
<what is in scope, and if it matters what is not>
CROSSCHECK_REQUEST_<random-token>
crosscheck --bundle --plan-file "$pf" >>"$pf"
crosscheck --engines-for --prompt-file "$pf"
printf '%s\n' "$pf"
```

`<random-token>` is one fixed string you pick (not `$$`). `--bundle` appends the
files and symbols the request names, cut to the relevant lines; add one
`--prior-report <path>` per report of the previous round for a scoped round.
`--engines-for` prints the engines to launch: all of `run_engines`, or one
(codex if configured, else the first) when the plan text, bundle aside, is
small. Launch exactly those.

A plan audit round from a ticket runner has `ROUND: N` as the first line, the
plan, and from round 2 a `PRIOR ROUNDS` list and a line starting `CHANGES SINCE
LAST ROUND:` (a scoped round needs it).

## 3. Launch

In one message, one `Bash` call per engine printed by `--engines-for`, each
`run_in_background: true`, with a `description` that says what runs:

```
crosscheck --run --engine <claude|claude2..4|codex|gemini> --mode research --prompt-file <pf>
```

Never `--hash`: this mode touches no plan state. A scoped round launches the
entries of the `launch` list of step 6 verbatim (they carry `--scope delta`), or
the engines step 6 names for the `Coverage:` case.
Wait for the notifications; do not poll.

## 4. The verdict, from the script

For a plan audit round (reports with severities), first, one foreground call
with every report that arrived (the path each `--run` printed on its
`crosscheck-report:` line):

```
crosscheck --verdict --round N [--scope delta] --report claude:<path> --report codex:<path>
```

It counts the severities itself and prints `verdict: approve` (no CRITICAL or
HIGH in any report) or `verdict: another round`, plus the totals, and appends a
`verdict` line to `metrics.jsonl` (unless `verdict_record` is off). Do not
decide by eye. An `unverified:` line means a report may hold findings the count
missed (an odd severity form, or a cut-off answer): read that report yourself.
On `approve` the audit is over once step 5 is done and you fold in the MEDIUMs
and LOWs you accept, unless the `Coverage:` line leaves out a part that changed
this round. On `another round`, fix the CRITICAL and HIGH and go to step 6.

## 5. Relay

A report is inline or points at an artifact file (`Read` it). A report ending
with a `crosscheck: ` line about failed or denied tool calls, or a timeout with
a partial answer, is degraded: say so with its numbers. A line `crosscheck-model:
<engine> ran <model> ...` names the model that ran: use it in the header.

- **Research** (reports with no severities): keep the auditor's structure
  (evidence, current behavior, minimal implementation, tests, risks, open
  questions). With several engines give one answer in that structure, merge
  the reports and mark where the engines disagreed. No verdict, no round.
- **Plan audit round** (a `ROUND:` line and reports with severities): post the
  findings as plain text, strictly CRITICAL, HIGH, MEDIUM, LOW, in the order the
  auditor returned them within a severity (with several engines, the first to
  report it, order Claude, Codex, Gemini); one block per finding:

  ```
  N. [SEVERITY] one-line title
  Kind: change|process
  Evidence: <what the auditor cited>
  Required correction: <what it asked>
  Status: incorporated (<what you changed>) | rejected: <why> | not applicable: <why>
  Source: claude:<model> | codex | gemini:<model> | joined with +
  ```

  `Kind` is the auditor's label, copied; you may raise a finding to `change`,
  never lower it to `process`; no label is `unknown` (counts as change);
  engines that disagree on a merged finding give `change`; a CRITICAL is never
  `process`. Merge findings that point at the same problem (highest severity
  and best evidence). Name each report path. Then one line on the closing
  `Coverage:` line and what changed this round that it did not list. Do not
  replace the list by a count or a trend. A finding never widens the plan beyond
  the request, but its fix covers every instance of the same defect.

## 6. Next round

Never after `approve`, with one exception: a `Coverage:` line that leaves out a
part this round changed raises the round to a scoped one without `--next-round`,
run as `--run --engine <e> --mode research --scope delta --prompt-file <pf>` for
each engine `--engines-for` printed for the prompt file. After `verdict: another
round` with an `unverified:` line that names a missing `Coverage:` line or a
timeout, and a report you read yourself that gives no HIGH to pass,
`--next-round` would say `show` with nothing launched: do not follow that, run a
scoped round on that engine again (the first other engine of `run_engines` when
the size gate had picked it alone). Otherwise after `another round`:

```
crosscheck --next-round --round <completed> --scoped-streak <S> --prompt-file <pf> --item HIGH:change:incorporated ...
```

One `--item SEVERITY:KIND:STATUS` per relayed finding; `--scoped-streak` is the
count of consecutive process-only scoped rounds ending here, kept by you. It
prints `{"next":"scoped|show","launch":[...],"reason":"..."}`. Say it in chat
(`scoped`: "I recommend one scoped round" with the engines of `launch`; `show`:
"I recommend showing the plan now"), then ask with `AskUserQuestion`, the
recommended option first; launch nothing without the user's "Otra ronda". A
caller that runs unattended (a ticket runner with its own rule, for example
"approve with 0 HIGH/CRITICAL, fold MEDIUMs, at most 3 rounds") follows its
rule instead of asking. If `--next-round` fails, recommend a full round with the
engines as configured. A research report has no verdict: skip steps 4 and 6.

## 7. Failures

Some engines failed and one worked: use the ones that did and say which failed.
When the size gate ran one engine and it failed, launch the first other engine of
`run_engines` once (same prompt file) before giving up.
`model <id> not available for this account, run /crosscheck-setup`: relay that
line word for word next to the engine, tell the user to run `/crosscheck-setup`
for it, do not retry with another model. Every engine failed: say why and stop
(there is no hash, so no `--skip`).
