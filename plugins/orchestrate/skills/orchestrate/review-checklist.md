# Review survey checklist

Read this file only in `review` mode. The orchestrator gives it to every survey worker as the method, and uses its last sections to check the findings and assemble the findings document.

Review looks for defects: code that does the wrong thing, or will, under conditions it can meet. Structure and naming belong to `refactor`; a tracker that disagrees with the code belongs to `housekeep`. The category letters below are this checklist's own, not refactor's.

## Conduct

- **Read-only.** Survey workers change no file, write no report file and fix nothing: the report is their final message. Where a check needs code to run (a reproduction, a tool), it runs in your own scratch worktree or clone that the brief names, and nothing written there is committed.
- **Read your area's files in full.** Do not skim or sample. For a PR target, your area is the files the PR changes, read in full at the PR head, and the PR's description and linked issue or spec are its intent. Follow a value or a call outside your area only as far as it takes to confirm or rule out a finding (callers, the definition of a type, the handler on the other side of a queue).
- **A finding is a failing scenario, not a smell.** Name the input, state or sequence of events, and what goes wrong: the wrong result, the crash, the leaked data, the lost write. "This could be fragile" is not a finding. If you can't construct the scenario, it isn't one; at most it is a question for the owner.
- **Prove it as far as is cheap.** Trace the path with `file:line` at each step. Where the project's tests run and a test would show it in a few minutes, write one in the scratch worktree and paste the command and its failure. Mark each finding `confirmed` (shown failing, or the trace leaves no doubt) or `plausible` (the trace depends on something you couldn't check; say what).
- **Respect what the project decided.** A behaviour its specs or recorded decisions chose on purpose is not a defect, even if you would choose differently. Code that contradicts them is (category F).
- **Tools are evidence, not verdicts.** Where the project has them, or they run without adding anything to the repo (a package runner's cache is fine; for example the project's linter and typechecker, a dependency audit, a secret scanner), use them and paste the command and output. Treat each hit as a lead to verify, not a finding.
- **Proportionality.** A three-file script gets a lighter pass than a sixty-file service. Spend the reading on the paths where a defect would cost most: money, auth, data that can't be rebuilt, anything run unattended.
- **No fixes.** One line on what the fix would be, never a patch.

## Categories

### A · Correctness and edge cases

- Off-by-one errors, wrong comparisons, inverted conditions, wrong operator precedence.
- Empty, single, duplicate, very large, negative, zero, missing, `null`/`undefined` and non-ASCII inputs.
- Time: time zones, DST, clock skew, date boundaries, durations in mixed units.
- Numbers: floating point used for money or exact quantities, rounding, overflow, integer division, unit mismatches.
- Branches that can't be reached, and states the code assumes can't happen but can.

### B · Error handling and failure paths

- Errors swallowed, logged and ignored, or turned into a success value.
- Partial failure: a step fails after earlier steps have side effects, with no rollback or compensation.
- Retries without backoff or a limit; retries of operations that aren't safe to repeat.
- Timeouts missing on network, disk or child-process calls.
- Resources (handles, connections, locks, subscriptions, timers) not released on the error path.

### C · Security

- Input reaching a query, shell, path, template, regex or deserialiser without validation or escaping.
- Missing or wrong authorisation: a check on the wrong subject, a check only in the client, an ID taken from the request and trusted.
- Secrets in code, logs, error messages, URLs or client bundles.
- Webhooks and callbacks accepted without signature checks; redirects to unchecked URLs.
- Dependencies with known vulnerabilities that the code actually reaches.

### D · Concurrency, races and idempotency

- Read-modify-write without a transaction, lock or compare-and-swap.
- Check-then-act races (exists-then-create, balance-then-spend).
- Handlers that run twice (at-least-once delivery, retries, double submits) and aren't idempotent.
- Ordering assumptions about events, messages or async callbacks that the platform doesn't guarantee.
- Shared mutable state across requests, workers or tests.

### E · Data integrity and persistence

- Writes that can leave records inconsistent with each other.
- Schema or stored-format changes with no migration, or a migration that loses data.
- Deletes that orphan dependants, or cascade further than intended.
- Values stored in one unit, format or time zone and read in another.
- Caches that can serve data after it changed, with no invalidation path.

### F · Contract and spec drift

- Code that does something other than the project's specs, plans or recorded decisions say, with the passage quoted on both sides.
- Implementations that disagree with their own published types, schemas, docs or README.
- Two parts of the system that disagree about a shared contract (a field's meaning, an enum's members, an error's shape).

### G · Test gaps

- Paths found in A–F with no test, where a test would have caught the defect.
- Tests that assert nothing, assert the mock, or pass whatever the code does.
- Tests skipped, marked flaky or disabled, with the reason if given.

Raise a G finding for a path that matters, not for coverage numbers.

### H · Performance hazards

- Unbounded work on input size: N+1 queries, loading a whole table, quadratic loops over user data.
- Missing pagination or limits on lists that grow.
- Hot paths that block (synchronous I/O, work in a render loop, a lock held across a network call).

Raise an H finding only with a realistic trigger (the data size or traffic at which it bites); otherwise it is a judgement and says so.

## Severity

- **critical:** reachable in normal use or by an outside party, and causes data loss or corruption, a security breach, lost money, or an outage.
- **high:** a wrong result or failure that users or an unattended run will meet, with no easy workaround.
- **medium:** a wrong result or failure under less common conditions, or with a workaround.
- **low:** a real defect with small consequences, or one that needs unusual conditions.

Severity grades what happens if it ships, not how sure you are; confidence is its own field.

## Finding format

One block per finding, numbered with the worker's prefix (`R1-01`, `R1-02`, … for area workers, `RX-01` for the cross-cutting one, `R-01` for an inline survey):

- **Category:** A–H.
- **Severity:** critical, high, medium or low.
- **Location:** `file:line` at the commit under review (main's head, or the PR head).
- **Scenario:** the input, state or sequence, and what goes wrong.
- **Evidence:** the traced path with `file:line`, quoted lines, test or tool commands with their output.
- **Confidence:** `confirmed` or `plausible`, and what's unchecked if plausible.
- **Suggested fix:** one line.
- **Files touched:** the files a fix would likely edit, including tests. A later sweep batches by this list.

The survey report is the orchestrate worker report (§4), with these findings as its items (state `needs a decision`), and the list of files read (path and line count) at the end.

## Disproving pass

Once every report is merged, the orchestrator gives each critical and high finding to a fresh agent with the finding, read access to the code at the same commit, a fresh scratch worktree of its own, and the paths of the project's instruction files and of any spec or decision the finding touches. It is a check, not a worker: it gets this brief, not the worker brief. Its brief: try to show the finding is wrong. Look for a guard elsewhere, a caller that can't produce the input, a platform guarantee, or a spec that chose this behaviour. Where cheap, write a test that should fail if the finding is right and run it. It reports `stands` (with the failing test or the trace it confirmed), `falls` (with the reason) or `can't tell`. Findings that fall are dropped and counted in the document; `can't tell` keeps the finding, marked `plausible`.

## The findings document

For a codebase target, the orchestrator merges each report into one document as it lands, written where the project keeps specs or reviews (as a draft until the owner chooses) with the project's own note metadata, never at the repo root unless the project says so. It removes duplicates found by more than one worker, keeps each finding's ID, re-reads every critical and high finding itself (as well as the disproving pass) and records the pass's result on each.

```
# Review: <project>
> <date> · commit <commit or version> under review · <focus, or "full"> · <delta since <commit>, or "whole codebase"> · <n> files read

## Summary
2–4 sentences naming the most serious defects found.

## Scope
What was read in full, what only by search, what was excluded and why.

## Findings
By severity, then category: each finding in the format above, with its disproving-pass result.

## Dropped
The count of findings that fell in the disproving pass, each ID with its one-line reason.

## Priority table
| ID | Severity | Category | Confidence | Summary | Files touched |

## Owner's choice
Filled in at the gate: the IDs filed (with their tracker entries), the IDs left, any severity the owner changed (old → new), and the answers to the questions.
```

For a PR target there is no document: the summary, the findings, the dropped list and the priority table go to the owner in the orchestrator's message, in the same format and order, and nothing is posted to the PR or filed unless the owner says so.
