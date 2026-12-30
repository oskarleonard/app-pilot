# Mission: scenario-exec

## Goal
Execute a corpus of predefined QA scenarios (steps → expected results)
against the project's pinned tester and produce an **execution log**: one
verdict per execution of a scenario — PASS / FAIL / SKIPPED — with evidence
and notes, written back where the corpus keeps its run logs. A scenario is
executed once, or once per platform when it has to hold on several
(§ Routing). This is regression verification, not exploration: the corpus
decides WHAT to test; the engine decides HOW to drive the app.

## Input source
All parameters — supplied by the invoker (a thin per-corpus file that fills
them; nothing here is hardcoded):

| Parameter | Meaning |
|---|---|
| `corpus_dir` | Where scenario files live (markdown). |
| `selection` | Which scenarios to run: a file, an ID/glob, a release checklist, or "all". |
| `automatable_marker` | The metadata field + values that gate execution (e.g. `Automatable: yes` = run fully; `partial` = run the automatable steps, mark the rest SKIPPED(manual); `no` = SKIPPED). |
| `platform_field` | The metadata field that routes a scenario to a rig (e.g. `Platforms: web, mobile`) + the invoker's platform→adapter-dir map, its **default platform**, and how the corpus's steps name a platform (e.g. "on web", "in the mobile app"). What a session executes with one rig or with several: § Routing. |
| `runlog_dir` + `runlog_naming` | Where the execution log is written back and how the file is named. |
| `env_label` | The environment tag for the log (e.g. `local`). |

## Routing
A session executes the platforms whose rigs it drives: one rig, or several
(a cross-surface session).

- **One rig.** The scenarios that list its platform run, starting on that
  rig; the others are SKIPPED(other-platform).
- **Several rigs.** Every scenario that lists a platform the session drives
  runs. One that lists a single such platform starts there. One that lists
  several:
  - *Some step names a platform* → ONE execution, starting on the invoker's
    default platform.
  - *No step names a platform* → the scenario has to hold on each: one
    execution per platform, logged with the platform after the ID
    (`<id> [web]`, `<id> [mobile]`).
- **Where a step runs.** On the platform it names; a step that names several
  runs on each. A step that names none runs on the platform of the last step
  in the same scenario that named one — also when that step was skipped —
  and where the execution started before any step has. Nothing carries over
  between scenarios.
- **A step on a platform the session does not drive** is
  SKIPPED(other-platform), whether it names that platform or inherits it,
  and so is every step, Expected check or Negative case that depends on it
  (§ Rails: a skip carries forward). The rest runs.
- **A step that names a platform the scenario does not list** runs there
  when the session drives that platform, and is skipped as above when it
  does not. The platform field selects the scenario and says where it has to
  hold; it does not limit which rigs its steps use.
- **Checks go where their result shows.** An Expected check or Negative case
  is asserted on the platform it names; when it names none, on the platform
  that ran the step producing it.
- **A skipped check is never part of a PASS.** An execution with a step,
  Expected check or Negative case SKIPPED(other-platform) is FAIL when
  something that ran failed; otherwise SKIPPED(other-platform: <what did not
  run>), with what was observed in the notes.
- **Primary rig.** With several rigs, the default platform's rig is the
  primary: its run dir holds the journal and `findings.md`, and its record
  carries the verdict. The other rigs' run dirs hold their own captures and
  machine record.

## Done-criteria
Every selected scenario is in the run log with exactly one verdict per
execution: one for the scenario, or one per platform it ran on (and per role,
when the invoker runs it as several), each with its suffix on the ID. A
scenario that is not executed keeps its one SKIPPED line. The log ends with a
`## Summary` section (totals per verdict, issues filed/flagged, environment,
run duration). Bound: a per-execution time cap (default **10 min** — an
execution that exceeds it gets FAIL(timeout) with evidence) and an overall
deadline derived from `executions × cap` (confirm with the user when the
selection is large).

## Rails
The engine RUNBOOK's HARD RULES + the adapter's product rails apply in full.
On top of them:
- **NO code changes, no fixes, no branches.** A scenario failure is a
  logged verdict + evidence, never a fix-in-place. (Bugs worth fixing →
  hand to the bug-hunt mission afterwards.)
- **No verdict without observed evidence**: PASS requires every Expected
  assertion observed (screenshot per assertion via `app-pilot shot`); FAIL requires
  the failing observation + a minimal repro note. Ambiguity (precondition
  impossible, role unavailable, flow blocked by the environment) is
  SKIPPED(reason) — never a guessed verdict.
- **A skip carries forward**: a step that depends on a skipped step — it
  needs the record that step creates, or the state or screen it leaves — is
  skipped too, with the same reason, and so are the Expected checks and
  Negative cases that need either step. It is never FAIL(step N
  unreachable): nothing that ran failed. Steps and checks that do not depend
  on the skipped step still run.
- **Preconditions are setup, not findings**: build them through the app when
  possible; impossible in this environment → SKIPPED(precondition) with the
  reason.
- **Negative cases count**: a scenario's "Negative cases" are assertions too
  — probe them before issuing PASS.
- Money/destructive steps follow the engine's universal audit
  (`app-pilot shot` + `app-pilot act CONFIRM <what>`) and the adapter's mode rails; where
  the adapter has a ground-truth layer, bracket write-steps with
  `app-pilot snapshot` / `app-pilot diff --expect-new N`.
- The run journal (`runs/<id>/journal.md`) is the durable state: execution
  queue, current position, verdicts so far — re-read it every iteration
  (compaction-proof). With several rigs there is ONE journal, in the primary
  rig's run dir (§ Routing).

## Options
| Flag | Default | Meaning (implementation is the adapter's) |
|---|---|---|
| `stop_on_fail` | `off` | When on: stop after the first FAIL (report what remains as not-run). |
| `check_figma` | `off` | When on: for screens the scenario touches that the `product/FIGMA_MAP.md` of the adapter showing them maps (with several rigs: each platform's own map), also run the design-verification procedure; record as a `[design]` note on the scenario, not a verdict change. |
| `fix` | `off` | Reserved — v1 never fixes. If a user asks for fixing, run bug-hunt after this mission instead. |

---

## Procedure
1. **Resolve the selection**: read the corpus per the parameters, parse each
   scenario's metadata table; filter by `automatable_marker` and route by
   `platform_field` (§ Routing). Print the resulting queue — one line per
   execution: ID, title and, with several rigs, where it runs — and the
   derived bound before starting.
2. **Set up the world**: engine preflight per the bug-hunt mission §2 minus
   branching (no branch — no code changes): `app-pilot serve` → `app-pilot health` →
   `app-pilot init --scope <selection-label> --driver <wake|goal> --label <STAMP>`;
   seed the journal with the queue + rails + bound. With several rigs: the
   same three on EACH rig, with the SAME `--label <STAMP>` (the shared label
   is what ties their run dirs to one run); seed the journal in the primary
   rig's run dir and leave a one-line pointer to it in the others'. Call
   every rig by its own adapter path, and pass per-rig environment (tester
   mode, product mount) on the call itself — an exported variable reaches
   every rig.
3. **Per execution** (one or two per iteration, journal-tracked):
   a. Preconditions → satisfy or SKIPPED(reason).
   b. Steps → drive via the engine, each on the rig it routes to
      (tree/tap/type on mobile; ARIA snapshot/click/type on web). A step
      that cannot be performed
      (unfindable element, gesture limitation) → FAIL(step N unreachable) if
      the step is the subject, else SKIPPED(not-automatable-here); log which.
      A step that depends on a skipped step is neither: it takes that step's
      skip (§ Rails: a skip carries forward).
   c. Expected (+ Negative cases) → assert each with evidence.
   d. Verdict + notes into the run log immediately (the log grows as you go —
      a crashed session loses nothing).
4. **Write-back**: the run log lives at `runlog_dir` per `runlog_naming`,
   in the corpus's own convention (the invoker describes it). Keep
   screenshots in the `runs/<id>/` of the rig that took them and reference
   them by filename.
5. **Finish**: `app-pilot check` ground-truth sweep (if the adapter has one) —
   failures become log notes; append `## Summary` (the completion sentinel)
   to BOTH the run log and `findings.md`; `app-pilot stop`; settle the machine
   record (the last run-dir action) — `app-pilot close --status done
   --verdict <pass|fail|mixed>` (aborted midway → `--status failed`); then
   report totals. With several rigs: `check`, `stop` and `close` on EACH rig
   the session served — the verdict on the primary's `close`, a bare
   `close --status done` on the others (a record that is never closed stays
   "running") — and the `## Summary` once, in the run log and the primary's
   `findings.md`.

## Driver notes
Same pacing machinery as bug-hunt (wake = `ScheduleWakeup` ≈90 s with the
mandatory status footer, iterating the scenario queue; goal = preflight then
print the `/goal` line whose exit condition is "every queued execution has a
verdict OR deadline"; `--driven` watchdog rules identical).
