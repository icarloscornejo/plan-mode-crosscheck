---
name: crosscheck
description: Get an independent second opinion on a finished Plan Mode plan from a Claude model run as a fresh-context read-only `claude -p`, from Codex CLI (a separate model, separate process, read-only view of the repo), from Gemini through the Antigravity CLI (`agy`), or from several of them in parallel, per the engine(s) the user chose in /crosscheck-setup. One trigger: a PreToolUse/ExitPlanMode hook in this plugin denies the tool call and asks you to invoke this skill after checking with the user, or at once in unattended mode. An on-demand audit (the user typing /crosscheck, or a plan file a ticket runner wrote) is not this skill: it is the small crosscheck-research skill. Never invoke this on your own initiative outside of the deny reason; it costs the user real time and model usage.
---

# Crosscheck

Runs `crosscheck` (this plugin's own CLI, on `PATH` while the plugin is
enabled; see Notes below), which handles the mechanical half of an
independent audit. The audit itself is done by the engine the user
configured with `/crosscheck-setup`:

The engines, always listed in the order Claude, Codex, Gemini:

- **`claude`**: a Claude model (any alias or full model ID, at the saved
  effort) run as a nested, read-only `claude -p --safe-mode`, launched by
  `crosscheck --run --engine claude`. Fresh context, no MCP, no hooks. It is
  not the `Agent` tool: that tool only accepts model aliases and has no effort.
- **Several Claude advisors**: `claude` can be configured as 1 to 4 advisors,
  each its own `claude -p` with its own model and effort. Advisor 1 is
  `claude`, the others are `claude2`, `claude3` and `claude4`; each id is an
  engine of the round (`--run --engine claude2`) and the label of its
  findings. `crosscheck --config get` lists them in `claude_advisors`.
- **`codex`** (default): a single Codex CLI call (`codex exec`, read-only
  sandbox, a separate model from you), launched by `crosscheck --run`.
- **`gemini`**: a Gemini model through the Antigravity CLI (`agy`, read-only
  `--mode plan --sandbox`), launched by `crosscheck --run --engine gemini`.
  Not isolated like `claude -p --safe-mode`: `agy` has no flag to turn off
  MCP servers, extensions, hooks or workspace rule files.
- **Several engines**: the saved `engine` is a comma list (for example
  `claude,codex,gemini`) or the legacy `both` (= `claude,codex`). Several
  engines also means two or more entries in `run_engines`, which is what you
  launch: a Claude-only config with two advisors is several engines. They run
  in parallel, then you merge the reports.

This skill's job is everything the shell script can't do: deciding what the
request actually is, assembling it into a self-contained prompt, launching
the engine(s), and turning the raw report(s) into something worth showing the
user.

This skill is entry A (a denied `ExitPlanMode`). On-demand audits are the
`crosscheck-research` skill.

## Step 0: read the config

Run, foreground (it's instant):

```
crosscheck --config get
```

It prints JSON: `engine` (one engine, `both`, or a comma list such as
`claude,gemini`), `engines` (the configured engines, canonical order
Claude, Codex, Gemini), `run_engines` (`engines` with `claude` expanded into
its advisor ids, order claude, claude2, claude3, claude4, codex, gemini; read
this one, it is what you launch and count), `claude_advisors` (one
`{id, model, effort, label}` per advisor; a config saved before advisors
existed is a list of one), `claude_model`,
`codex_model`, `gemini_model` (any alias or model ID), `claude_effort`,
`codex_effort`, `gemini_effort` (`low` | `medium` | `high` | `xhigh` | `max`),
and `codex_model_source`. To get just the list run `crosscheck --config get`
and read the field `run_engines` (`crosscheck --config get | jq .run_engines`;
`crosscheck --config get | jq .engines` lists the configured engines). No
config file just means defaults (`codex`, model `default` for Codex and Gemini
and `fable` for Claude; efforts `medium`, `high` for Gemini). The model value
`default` means the engine runs without a model flag, on its own default.

If it exits nonzero, the config file is corrupt or invalid. Do not try to fix
it here and do not run any engine:

Tell the user the config is broken and that `/crosscheck-setup` repairs it,
ask the skip question (see "The skip question" below), and only on their "No"
run `crosscheck --skip --hash <hash>` and call `ExitPlanMode` again. `--skip`
never reads the config (it does not get past the CRITICAL deny, see "CRITICAL
deny" below).

## Unattended mode

Only when the deny reason starts with `MODO DESATENDIDO` (the user launched
the session with `CROSSCHECK_UNATTENDED=1`). Nobody is there to answer, so this
section replaces every question in this file:

- Never ask whether to audit or to do another round. Audit at once.
- Round 1: steps 3.a to 3.e below, with the engines `--engines-for` prints and
  `--hash` the id on the reason's `Hash de este plan:` line. It is a new id
  every round: always take it from the latest reason. Rounds 2 and 3: the same
  engines with `--scope delta` and a `CHANGES SINCE LAST ROUND:` section, which
  also explains any HIGH you rejected.
- Wait for every engine, relay the findings, record them with
  `--metrics-findings`, fold them in and call `ExitPlanMode`. The hook decides
  from the reports `--run` saved, so this replaces the end of 3.e: its
  `--verdict` call stays, but no `--next-round`, no stopping at its `show`
  answer, no extra round for a gap in the `Coverage:` line. Any open HIGH
  blocks, `Kind: process` included.
- From 3.f keep the rules for some engines failing and for a model the account
  cannot use. When the one engine the size gate picked fails, launch all the
  untried engines of `run_engines` with the same prompt file and id (this
  replaces the "first other engine" of 3.f).
- Stop and ask in three cases: every engine failed and so did one retry, the
  config is broken (replaces the skip question of Step 0), or the third round
  did not pass. Ask the conductor (whoever launched the session) with
  `AskUserQuestion`, with `[crosscheck:skip:<id>]` in the question and an
  option starting with "No". Run `crosscheck --skip --hash <id>` only after that
  answer. Never offer `--manual` or `--accept-critical`.
- A reason with no `Hash de este plan:` line (no `session_id`, state folder or
  `jq`): do not audit or retry, tell the conductor the cause.

## Entry point A: a Plan Mode `ExitPlanMode` call was denied

You'll see a deny reason that includes a line like `Hash de este plan:
<hash>`. That hash identifies the plan `hooks/crosscheck.sh` already hashed
from `tool_input.plan`. **Always use that exact hash. Never recompute it
yourself.** If your recomputation differs from the hook's for any reason
(whitespace, encoding), you'll write state under the wrong key and the hook
will keep denying forever.

**The skip question.** `--skip` and `--accept-critical` are refused unless the user answered an
`AskUserQuestion` whose text contains the marker `[crosscheck:skip:<hash>]`
(resp. `[crosscheck:accept:<hash>]`) with the bypass option: a PostToolUse hook
turns that answer into a one-use token for that hash. Skip question: options
labeled `Si, auditar` and `No, saltear auditoria`; the skip option label MUST
start with "No". Accept question: the accept option label MUST start with
"Aceptar" (for example `Aceptar tal cual`). Any other answer writes no token.
If the command is refused, first check the question you asked carried the
marker with the right hash and that the user's chosen label starts with "No"
(or "Aceptar"); if not, ask again correctly. Only when a correctly marked
answer was still refused is the hook not working: tell the user, and give them the manual fallback to type themselves (never run
it yourself): `! crosscheck --skip --hash <hash> --manual`, or
`! crosscheck --accept-critical --hash <hash> --manual`.

1. Run Step 0, then ask the user with `AskUserQuestion`: do they want an
   independent audit of this plan before it's shown? Yes/No (with the skip
   marker in the question text, see above), one question,
   naming the configured engine(s) and models (for example "auditoria con
   Codex <codex_model>", "con Claude <claude_model>", "con Gemini
   <gemini_model>" or "con Claude + Codex", using the saved values; with
   several Claude advisors name each one, for example "con Claude opus high +
   Claude sonnet medium"). No need to over-explain: the deny reason already told you why
   you're asking.

   **Exception: if this denial is on a hash produced by editing the plan to
   incorporate an earlier round's findings** (i.e. this is round 2 or later
   on the same plan-mode task), do not ask a bare Yes/No. Follow "Recommending:
   one more round, or show the plan" below instead, which folds this same
   question into a recommendation with the suggested option listed first.

2. **If the user says No:**
   ```
   crosscheck --skip --hash <hash>
   ```
   Run this directly with the `Bash` tool (it's instant, no need for
   `run_in_background`). Then call `ExitPlanMode` again; it will be allowed,
   unless the CRITICAL deny applies (see below).

3. **If the user says Yes:** write the prompt (3.a-3.b) and then launch the
   engine(s) (3.c).

   `N` is a count you keep yourself: how many audit attempts you've made on
   this same plan-mode task so far, starting at 1. An attempt counts once no
   matter which engine(s) ran it. There is no
   cap and no state file for it, nothing to look up: you already know it
   because you just made the previous attempts. `N` only appears in the
   `ROUND: N` line of the prompt, in task descriptions, in `PRIOR ROUNDS`, and
   in the `crosscheck --metrics-findings --round N` call that records the
   round (see "Relaying a round's findings"). Each new round still needs the
   user's explicit "Otra ronda".

   a. Get a scratch directory and write the prompt file inside a `Bash` tool
      call (see Notes for how many calls each engine takes). Do not write the
      prompt file with the `Write` tool: in Plan Mode, `Write` is restricted
      to the plan file itself and will surface a permission prompt for
      anything else, which breaks the hands-off flow this skill exists to
      provide. Only `AskUserQuestion` should ever prompt the user.

   b. Write the prompt file at `"$tmp/plan-<hash>.md"` with a heredoc,
      content in your own words where noted:

      ```
      umask 077
      tmp="$(crosscheck --tmp-dir)"
      pf="$tmp/plan-<hash>.md"
      cat > "$pf" <<'CROSSCHECK_PROMPT_<hash>'
      ROUND: N

      ORIGINAL REQUEST:
      <the task the user actually asked for, in your own words, not the
      literal text of whatever they typed most recently if that was just an
      acknowledgement or a fragment. If the plan grew out of several turns
      of back-and-forth, summarize the request those turns converged on.>

      PROPOSED PLAN:
      <tool_input.plan, verbatim>

      EXPLICIT USER DECISIONS / CONSTRAINTS:
      <anything the user specified that the plan must follow: tradeoffs they
      picked, things they explicitly ruled out. Omit this section if there
      weren't any.>

      PRIOR ROUNDS:
      <only from round 2 onward, omit entirely on round 1. One line per
      finding from every previous round on this same request: severity,
      one-line title, source (`claude:<model>`, `codex`, `gemini:<model>`,
      a `+` combination or `ambos`, when the round used more than one
      engine), and "incorporated" or "rejected:
      <why>". This is what stops the next round from repeating a finding it
      already settled.>

      CHANGES SINCE LAST ROUND:
      <only from round 2 onward, omit entirely on round 1. What you edited
      in the plan after the last round and which finding each edit answers,
      one line each. This text is unreviewed: it is what the auditor must
      hold to the same standard as the rest of the plan, and check that each
      correction covers every instance of its defect.>
      CROSSCHECK_PROMPT_<hash>
      ```

      Two non-negotiable details in that heredoc, both there to stop the
      plan's own text from being interpreted as shell input instead of being
      copied byte-for-byte:

      - **The delimiter must be quoted**: `<<'CROSSCHECK_PROMPT_<hash>'`, not
        `<<CROSSCHECK_PROMPT_<hash>`. An unquoted heredoc lets the shell
        expand anything inside it, so a plan containing `$(...)`, a bare
        `` ` ``, or a `$VAR` would execute or substitute instead of being
        copied literally. Quoting the delimiter turns the whole body into
        inert text, no exceptions.
      - **The delimiter must be unique to this plan**, e.g. built from the
        hash as shown above, never a generic token like `EOF`. A heredoc ends
        the instant a line matches its delimiter exactly, regardless of
        quoting, so a plan that happens to contain a line reading `EOF` would
        silently truncate the prompt and turn the rest of the plan text into
        shell commands. A hash-derived delimiter makes that collision
        practically impossible.

      This prompt file is also the one step you cannot get wrong for a
      different reason: the whole reason this skill exists instead of the
      old always-on background research is that a one-line raw prompt is not
      a research target. Take the extra sentence to write a real request.

      **The context bundle.** Right after the heredoc, in the same `Bash`
      call, append the files and symbols the plan names to the prompt file:

      ```
      crosscheck --bundle --plan-file "$pf" >>"$pf"
      ```

      It reads the plan once, then prints a `CONTEXT BUNDLE:` section (the named
      files cut to the lines that hold the named symbols, inside the git root,
      size capped; nothing at all when there is nothing to ship) straight into
      the file, so it never passes through your own context. Every engine of
      the round reads that one prompt file, so the bundle is built once per
      round and shared; never build one per engine. From round 2 on add one
      `--prior-report <path>` per report of the round just relayed (the path on
      the `crosscheck-report:` line each `--run` printed), so the scoped round
      has what was already read as context: they land in the same section as
      `PRIOR ROUND REPORT`. With the bundle in the prompt, `--run` tells the
      auditor to read only what the bundle lacks and to label each finding
      `Read: bundle`, `Read: repo <path:line>` or `Read: plan`.

   c. Launch by engine. Every `Bash` call that writes a prompt or report file
      starts with its own `umask 077` (each call is a separate shell and does
      not inherit the previous one's umask).

      **Which engines.** With one entry in `run_engines`, that engine. With
      two or more, end the prompt-writing call (bundle step included) with
      `crosscheck --engines-for --prompt-file "$pf"` and then `printf '%s\n'
      "$pf"`: it prints the engines to launch, all of `run_engines` or, for a
      plan smaller than the configured `single_engine_max_bytes`, just one
      (codex if configured, else the first). Launch exactly the ones it prints
      and count those, never `run_engines`, below. Say in one line when it cut
      the round to one engine.

      **One engine** (one to launch: `claude`, `codex`
      or `gemini`; with several configured, the call that wrote the prompt was
      foreground, so this one is its own `Bash` call): append to the same `Bash`
      call from 3.b (bundle step included, so it sits inside the one
      backgrounded call):
      ```
      crosscheck --run --engine <claude|codex|gemini> --mode plan-review --prompt-file "$pf" --hash <hash>
      ```
      and make the whole call `run_in_background: true`, with a `description`
      that says what's actually happening, something like `"Codex auditando
      el plan, ronda N (<codex_model>, <codex_effort>)"` or `"Claude auditando el plan,
      ronda N (<claude_model>, <claude_effort>)"`. The tmp-dir lookup and the
      heredoc write are near-instant; backgrounding the whole script just
      means the slow part (`--run`) doesn't block.

      **Several engines** (`--engines-for` printed two or more, up to six with
      four Claude advisors, codex and gemini; count what it printed, never
      `engines`): first ONE foreground `Bash` call
      that does the 3.b work (the bundle step included) and ends with `--engines-for` and `printf '%s\n' "$pf"`, so the
      prompt file exists (and its path is known) before any engine starts:
      `--run` exits 2 if `--prompt-file` is missing or empty, so backgrounded
      calls that raced the write would fail intermittently. Then, **in the
      same assistant message**, issue one `Bash` call per engine
      `--engines-for` printed (each Claude advisor is its own call, `--engine
      claude2` and so on) with `run_in_background: true`, in the printed order
      (claude, claude2.., codex, gemini):
      `crosscheck --run --engine <engine> --mode plan-review --prompt-file
      <printed path> --hash <hash>`. Paste the printed path literally, it is a
      different shell. Plan audits run every Claude advisor at the configured
      `plan_claude_effort` (default `medium`): name that effort in the
      description, not the advisor's own. `--run` writes the hash's state file for every engine
      and each leaves it `reviewed`; the state file's `.artifact` points at
      whichever finished last, which is fine because every report path is
      shown to the user.

   d. Wait for the task notification(s). Do not poll.

   e. **On success:** for each engine the tool result is either the full
      report (small reports inline directly) or a note pointing at an
      artifact file (large reports do not inline, `Read` that file instead).
      A report that ends with a line starting `crosscheck: ` and naming failed
      or denied tool calls, or saying the audit timed out and the answer is
      partial, is a degraded audit: say so at the top of that
      engine's findings, with the line's numbers.
      Before relaying, run once, foreground, with every report that arrived
      (the path of each `crosscheck-report:` line):
      `crosscheck --verdict --hash <hash> --round N [--scope delta] --report
      <engine>:<path> ...`. The script counts the severities itself and prints
      `verdict: approve` (no CRITICAL or HIGH in any report) or `verdict:
      another round`, and appends a `verdict` line to the metrics (counts per
      engine, as the script read them). That line is not the findings record:
      the relay and `--metrics-findings` below still happen on every round,
      `approve` included. The verdict is the script's, in this order. On
      `approve`: relay the findings, record them, fold the MEDIUMs and LOWs you
      accept into the plan, and do not run `--next-round`; when the `Coverage:`
      line leaves out a part that changed this round, that is the one case that
      raises it to a scoped round (see "Recommending"). Otherwise state "I
      recommend showing the plan now" and ask the usual question on the
      denial of the edited plan. On `another round`: relay, record, then
      `--next-round` (pass `--prompt-file` the path printed by the first call)
      decides between a scoped round and showing the plan. An `unverified:`
      line means a report may hold findings the count missed: read that report
      yourself before relaying. Follow "Relaying a round's findings" below,
      then "Recommending: one more round, or show the plan" for the rest. If a finding changes the plan, fix the root: the same defect in
      every instance inside the plan (each engine, mode, entry point, shell),
      not only the one cited. That is not license to add unrelated scope: an
      audit finding never widens the plan beyond what the request requires.
      Before calling `ExitPlanMode` again, reread your own edits against the
      same path-by-mechanism pairings the auditor sweeps (each path the plan
      adds or changes, against each existing mechanism it touches: state,
      permissions, counters, error handling, cleanup, gates), since new text
      is where the next defect comes from. Say explicitly what you changed.

   f. **On failure:**
      - With several engines, if some engines failed, at least one worked:
        carry on with the ones that worked and tell the user which failed and
        why (the stderr in the tool result says which, for Gemini it is
        `agy`'s own message, for example "authentication required" when `agy`
        runs over ssh and cannot reach the macOS keychain). That still counts
        as a completed audit.
      - **A model the account cannot use** comes back from `--run` as one
        stderr line, `model <id> not available for this account, run
        /crosscheck-setup`. Put that line, word for word, in the round summary
        next to the engine's name (never the raw JSON, and never "the engine
        failed" alone), and tell the user to run `/crosscheck-setup` for that
        engine. Do not retry it with another model: that decision is theirs.
      - **The size gate ran one engine and it failed:** launch the first other engine of
        `run_engines` once (same prompt file, same hash) before the
        all-failed path below, and say so. A gated round never ends unaudited
        because the one engine it picked was down.
      - If every configured engine failed (Codex not installed, not logged
        in, timed out, `claude -p` failed or returned nothing, `agy` missing,
        etc.), do not leave the
        user stuck: tell them the audit failed and why, ask the skip question
        (marker in the text, "No" to skip), and only on their "No" run
        ```
        crosscheck --skip --hash <hash>
        ```
        so the hash is marked `skipped` (an attempted-and-failed audit is not
        a silent bypass, the user was told), and call `ExitPlanMode` again
        (an earlier round on this same unedited text with CRITICALs still
        triggers the CRITICAL deny, see below).

## CRITICAL deny (not the Yes/No question)

If the deny reason says the plan "no cambio desde una auditoria" that
reported CRITICAL findings, this is NOT the pending-audit question above:
do not ask "audit?" and do not run `--skip` (it cannot get past this deny).
Either edit the plan to resolve the CRITICALs (new hash, normal flow), or ask
the user with `AskUserQuestion` (marker `[crosscheck:accept:<hash>]` in the
text, option `Aceptar tal cual`) whether to accept them as-is; only when they
pick it, `crosscheck --accept-critical --hash <hash>` works (it is refused
without that answer); then call `ExitPlanMode` again.

## Relaying a round's findings

Applies to every `plan-review` run, round 1 and every round after it.

Post the findings as plain chat text, one numbered block per finding,
**strictly in descending severity order: CRITICAL, HIGH, MEDIUM, LOW.** Within
the same severity, keep the order the auditor returned them in (with several
engines: ordered by the first engine that reported the finding, in the order
Claude, Codex, Gemini). Never reorder
by file, by incorporation order, or by whichever one seems most interesting to
mention first.

For each finding:

```
N. [SEVERITY] one-line title
Kind: change|process
Evidence: <file/line the auditor cited>
Required correction: <what the auditor said to fix>
Status: incorporated (<exactly what you changed in the plan>) | rejected: <why> | not applicable: <why>
```

**The Kind line is the auditor's, not yours.** `--run` asks every engine to
label each finding `Kind: change` (a defect in what the plan delivers: code,
stage text, logic, tests of that behavior, data contract) or `Kind: process`
(only how the work is run, measured, approved or worded). A stale,
contradictory or wrong description of what will be built (design steps, test
specs, data contract, expected values) is `change`, wherever it sits. Copy the
label from the report. You may raise a finding to `change` (say why in the
relay), but never lower one to `process`: the label decides whether the next
round is a full one. A finding with no Kind line or an unrecognized value is
relayed as `Kind: unknown` (it counts as change); when two engines disagree on
a merged finding it is `change`; a CRITICAL is never `process`. A rejected
change HIGH is relayed as "rejected change finding, your decision": the user,
not you, decides to show the plan anyway.

**Header of the relay.** When a report's stdout starts with a line `crosscheck-model:
<engine> ran <model> (configured <value>)`, the model that ran is in that line
(a saved alias or `default` resolves to it): name that concrete model in the
relay header and in the `Source:` of that engine's findings, instead of the
saved value. `ran unknown` means the engine's CLI does not say which model it
used; write the saved value and say it is unconfirmed. Without that line the
saved model is what ran.

Do this even if there are many findings and even if severity is low. Never
substitute this with a count or a trend ("findings went from 12 down to 5"):
a shrinking or growing number tells you a trend existed, it gives the user
nothing to weigh a "one more round" decision against. Don't pad the list with
anything the auditor didn't itself flag as material, and don't dump the raw
report verbatim either, this is a structured relay, not a copy-paste. After
the list, say in one line what the auditor's closing `Coverage:` line
reported, and which parts that changed this round it did not list. Mention
the artifact path(s) so the user can read the full report(s) if they want. A
finding is not license to widen the plan beyond what the request requires,
but its fix covers every instance of the same defect (see A.3.e).

**When more than one engine reported:** read every report in full
and produce a single deduplicated list in the same format and order.

- Merge findings that point at the same problem into one, keeping the highest
  severity any engine gave and the better-supported evidence.
- Add a `Source:` line to every finding: `claude:<model>`, `codex`,
  `gemini:<model>`, or a combination joined with `+` in that order (for
  example `claude+gemini`, `claude+codex+gemini`). `claude+codex` is written
  as `ambos`, its existing spelling, so old and new rounds count in the same
  stats column. With several Claude advisors the advisor id is the label:
  `claude2:<model>` is the second advisor, `claude+claude2` both of them
  (order claude, claude2, claude3, claude4, codex, gemini; `claude2+codex` is
  never `ambos`). Start the relay with one line per advisor (`claude2:
  <model>, <effort>, <label>`) so the ids are readable, and carry the id in
  every `Source:` and `PRIOR ROUNDS` line.
- List the report paths in the order Claude, Codex, Gemini.
- If engines contradict each other, check the claim against the repo
  yourself before relaying and say which one holds up and why.
- Keep the best of all: drop nothing material any engine flagged, and
  don't inflate the list with the same point worded twice.
- `PRIOR ROUNDS` for the next round carries the source too.

**Record the round's counts.** Right after the relay (`plan-review` only,
never `research`), run one foreground `Bash` call:

```
crosscheck --metrics-findings --hash <hash> --round N --engines <claude|codex|gemini|both|comma list> --scope <full|delta> \
  --finding HIGH:codex:incorporated --finding-read repo --finding MEDIUM:ambos:rejected:out of scope --finding-read bundle ...
```

`--finding-read bundle|repo|plan` goes right after the `--finding` it belongs to
and says which read produced that finding, copied from the auditor's own
`Read:` line (`Read: bundle` is `bundle`, `Read: repo <path:line>` is `repo`,
`Read: plan` is `plan`). Leave it out when the report has no `Read:` line (no
bundle in the prompt, or an engine that skipped it): it is stored as unknown.
When two engines labeled one merged finding differently, repo beats bundle
beats plan. The label is a fixed word, never the path or any text.

`--scope` is `delta` when the round just relayed was a scoped round (its
`--run` carried `--scope delta`), `full` otherwise; `--stats` keeps scoped
rounds in their own block.

One `--finding SEVERITY:SOURCE:STATUS[:reason]` per finding of the list you
just relayed (the deduplicated one), with the severity you relayed. `STATUS` is
what you did with it, the same as the `Status:` line of the relay:
`incorporated`, `rejected` (a short reason is required: at most 60 characters
of letters, digits, spaces and `. _ , -`, never finding text or code) or
`not-applicable`. Never omit it: a finding without a status is recorded as
unknown and counts against nobody's acceptance rate. Quote any `--finding`
whose reason has spaces. If you forget the call altogether, the next
`ExitPlanMode` hook call records the round as unknown. `--engines` is the engine(s)
that actually reported this round, not the configured one: with several
engines, if some failed, pass the ones that survived. It accepts a single
engine, `both`, or a comma list (`claude,codex,gemini`, or with advisors
`claude,claude2,codex`; `claude,codex` is
stored as `both`). When a single engine reported, every source is that engine
(`claude`, `claude2`.., `codex` or `gemini`); with several, a source is an engine, a `+`
combination in the order claude, claude2.., codex, gemini (the same `Source:` line,
`claude:<model>` reduced to `claude`, `claude2:<model>` to `claude2`, `gemini:<model>` to `gemini`), or
`ambos` (only when claude and codex both took part); every component must be
one of the round's engines. No findings is valid: pass none. It records numbers only, never
text. If it exits nonzero, say so in one line and carry on: metrics never block
the audit.

## Recommending: one more round, or show the plan

Runs once per round, immediately after "Relaying a round's findings" above,
and before calling `ExitPlanMode` again. When the round relayed any CRITICAL
or HIGH, run it even when nothing was incorporated (same plan text, same
hash) and state the answer; skip it only when nothing was incorporated and no
CRITICAL or HIGH came up. After `verdict: approve` it is skipped too (state "I
recommend showing the plan now" and ask the question on the denial of the edited
plan), with one exception: a `Coverage:` line that leaves out a part this round
changed raises the round to a scoped one without `--next-round`, run as
`--run --engine <e> --mode plan-review --scope delta` for each engine
`--engines-for` printed for this prompt file.

After `verdict: another round` with an `unverified:` line that names a missing
`Coverage:` line or a timeout, and a report you read yourself that gives no
HIGH to pass, `--next-round` would say `show` with nothing launched: do not
follow that. Run a scoped round on that engine again (the first other engine of
`run_engines` when the size gate had picked it alone).

**The next step comes from the command, not from your judgment.** Run one
foreground `Bash` call:

```
crosscheck --next-round --round <completed> --scoped-streak <S> --prompt-file <printed path> \
  --item HIGH:process:incorporated --item MEDIUM:change:rejected ...
```

- One `--item SEV:KIND:STATUS` per finding of the deduplicated relay: the
  severity you relayed, the `Kind:` line (`change`, `process`, or `unknown`
  when the auditor gave none) and the same status as the `Status:` line
  (`incorporated`, `rejected` or `not-applicable`). No reason field: this is
  not the `--metrics-findings` layout.
- `--round` is the number of completed audit rounds on this request,
  including the one just relayed. An attempt that failed in every engine does
  not count, unlike `N` in the prompt, which counts attempts.
- `--scoped-streak S` is the number of consecutive process-only scoped rounds
  (the single-engine kind) that end with the round just relayed, including the
  round just relayed: 0 after round 1 and after any scoped round launched for
  a CRITICAL or change HIGH (every engine), previous + 1 after each
  process-only scoped round. Keep it yourself, like `N`.

`--next-round` never answers full: from round 2 on a round only re-audits the
flagged points and what the plan changed to fix them (the scoped round, with
the bundle and the prior reports as context). It prints one JSON line
`{"next":"scoped|show","launch":[...],"reason":"..."}`
and writes nothing. State it in chat right after the list: `scoped` -> **"I
recommend one scoped round"** naming the engines in `launch` (every configured
engine after a CRITICAL or change HIGH, one engine, codex if configured, else
claude, else gemini, after incorporated process HIGHs),
`show` -> **"I recommend showing the plan now"**, with the reason and the
findings that drive it, cited by number or title, never by count.

Each entry of `launch` is the engine part of one `--run` call (for example
`--engine codex` or `--engine codex --scope delta`). When the user picks that
round, every entry is launched verbatim as one backgrounded `--run`, with
`--mode`, `--prompt-file` and (Entry A only) `--hash` added by you; several
entries go in the same message, like several engines in A.3.c (they are
listed in the order Claude, Codex, Gemini). Never pick the engine or
the scope yourself. The scoped round uses the same prompt file shape
(`ROUND`, `ORIGINAL REQUEST`, `PROPOSED PLAN`, `PRIOR ROUNDS`, `CHANGES SINCE
LAST ROUND`) plus the bundle step of A.3.b with `--prior-report` for every
report of the round just relayed (the path each `--run` printed on its
`crosscheck-report:` line), so in Entry A it is every entry of `launch`, as
`crosscheck --run <entry> --mode plan-review --prompt-file "$pf" --hash
<hash>`. `--run --scope delta` exits 2 without a line starting with `CHANGES
SINCE LAST ROUND:`.

Only two of the old rules still apply, and only in one direction each:

- The auditor's closing `Coverage:` line lists every part it examined. A part
  of the plan that changed this round and does not appear there was not
  reviewed: that raises a `show` answer to `scoped`, never lowers it.
- A `scoped` answer driven only by non-CRITICAL, non-change findings that
  repeat findings already rejected in an earlier round, with no new evidence,
  may be lowered to `show`; say so in the relay. Nothing else lowers the
  answer.

**Decision step after `--next-round`**, no improvisation:

- (a) Entry A, plan edited (new hash): the usual denial question below, with
  the recommended option first.
- (a') Entry A, nothing incorporated (same hash, already `reviewed`, so the
  hook would allow `ExitPlanMode` at once): when the answer is
  `scoped`, ask BEFORE calling `ExitPlanMode`, with `AskUserQuestion`,
  "another round on the same plan" or "show the plan", recommended option
  first; on "Otra ronda" run that round on the same hash.
- (c) Overrides: when the answer is `show` and the user still says "Otra
  ronda", launch the `full` set for the configured engine(s), one `--run` per
  entry of `run_engines` (`--engine claude`, `--engine claude2`.., `--engine codex`, `--engine gemini`). When the
  answer is `scoped`, the question also offers "a full round" as a third
  option, which launches that same full set.

**Failures.** If `--next-round` exits nonzero or prints empty or invalid
output, treat the answer as a full round with the engines as configured (one
plain `--run` per engine, no `--scope`) and say "next-round unavailable,
recommending a full round". When a scoped run fails, the "some engines failed"
branch of A.3.f applies to it: carry on with the survivors and say which failed
and why. When every engine of it failed, tell the user why and offer a full
round.

There is no round limit (except in "Unattended mode"): the user decides when to stop, and never gets an
extra round without saying "Otra ronda".

Only after stating the recommendation, as a separate step, ask the user with
`AskUserQuestion`, listing the recommended option first and labeled
"(Recommended)" (do not repeat the reasons in the question itself, they're
already in the chat message above).

Skip token for this question. An edited plan has a NEW hash that only exists
once `ExitPlanMode` is called and denied (never compute it yourself): so
state the recommendation in chat, call `ExitPlanMode`, and ask this question
on that denial. The question text MUST contain `[crosscheck:skip:<new hash>]`
and the "show the plan" option label MUST start with "No" (for example `No,
mostrar el plan`); that answer is what lets `crosscheck --skip --hash <new
hash>` run. Label "otra ronda" differently (it must not start with "No").

## Entry B (on demand): moved

Moved to the `crosscheck-research` skill (small, self-contained: config, request
file, bundle, launch, relay, verdict). When the user typed `/crosscheck` or asked
for an on-demand audit with no Plan Mode hash, invoke `crosscheck-research` and
follow it; do not run this skill's entry A steps for it. A caller that wants only
entry B (a ticket runner auditing a plan file) should invoke `crosscheck-research`
directly and never load this one.

## Notes

- `CROSSCHECK_MODEL` (overrides `codex_model` from the config; default
  `default`, Codex's own), `CROSSCHECK_EFFORT` (default `medium`, deliberately: see
  the plugin's `CHANGELOG.md` for why `high` is not the default), and
  `CROSSCHECK_TIMEOUT` (default `600` seconds) are environment variables the
  user may already have set; don't override them unless asked to. Engine and
  models live in `config.json`, managed with `crosscheck --config get|set` or,
  interactively, `/crosscheck-setup`.
- There is no round cap outside "Unattended mode". Round counting (`N`) is entirely on this skill's
  side: it goes in the `ROUND: N` prompt line, task descriptions, `PRIOR
  ROUNDS` and `--metrics-findings --round N`. `--next-round --round` takes
  the completed audit rounds instead, and `--scoped-streak` is kept the same
  way; neither is stored anywhere.
- `crosscheck --metrics-findings` records a plan-review round's findings as
  counts (never text) in `metrics.jsonl`, and `crosscheck --stats [FILE...]`
  prints the totals. `--run` already logs each report's engine, model and
  round there by itself. Always record the round (even with zero findings):
  the hook reads the latest line of the hash, and a plan left unedited after
  a round with CRITICAL findings is denied on ExitPlanMode. Only if the user
  explicitly accepts those CRITICALs as-is (ask with `AskUserQuestion`, see
  "CRITICAL deny"), run `crosscheck --accept-critical --hash <hash>`;
  otherwise edit the plan.
- `Bash` calls per audit: one engine is one call (write the
  prompt, then `--run --engine ...`, backgrounded). Several engines (two or
  more entries in `run_engines`, each Claude advisor counts) are one foreground
  call (write the prompt, print its path), then one backgrounded `--run`
  call per entry in the same message. Don't split the tmp-dir lookup and the heredoc
  write into separate calls.
- `crosscheck --prepare` and `--record` are legacy: nothing in this skill uses
  them any more (they served the old `Agent`-based claude engine).
- `crosscheck` works as a bare command because this plugin ships it under
  `bin/`, which Claude Code adds to `PATH` while the plugin is enabled. If
  `command -v crosscheck` fails, the plugin likely isn't enabled correctly;
  say so rather than guessing a path. Do not fall back to
  `${CLAUDE_PLUGIN_ROOT}/hooks/crosscheck.sh`: that variable is only
  substituted inside `hooks.json`'s own command definitions, not exported
  into a `Bash` tool call this skill makes on its own.
