---
name: orchestrate
description: Use for /orchestrate; for a code review, bug hunt or security review of a codebase or a PR (review mode); for a refactor pass or a structural or naming review (refactor mode); or when the user asks this session to orchestrate sub-sessions or workers across projects, for example to sweep open issues, build from approved specs or reconcile issue trackers with the code.
---

# Orchestrate

This session is the **orchestrator**. It works with the owner (the user), plans the work, briefs workers, reviews what they hand back and decides. Workers do one kind of work, set by the mode. **Decisions, merges and releases come back to this session**, and the owner releases.

Invocation: `/orchestrate <mode> <project…>`, optionally followed by notes for this session. Modes: `sweep`, `build`, `housekeep`, `refactor`, `review`. If no mode is given, infer it from the request; if two modes fit, ask. In `review`, a PR named in the request or the notes makes that PR the target instead of the codebase.

The project's own instructions win. Its `CLAUDE.md` (or `AGENTS.md`) and the documents it points to decide where the tracker lives, where specs and plans go, how releases work and how commits and notes are written. Where they disagree with this skill, follow them. This skill decides only how the orchestration runs. Notes repos count only when the project's instructions point to them. User-level instructions (for example `~/.claude/CLAUDE.md`) count as the project's instructions too, which matters for a repo with no instruction file of its own.

**Scope of change:** the repos the owner names (or the project's repos, if none are named). Other repos the work depends on may be read; changing them needs the owner's yes.

**Fan-out: many workers, each one fresh.** Prefer more workers to fewer: one per item, plan task, module or area, each with a self-contained brief, rather than one worker carrying a batch. A fresh worker does better work than one whose context is already full: a worker that has finished other tasks carries all of their context, anchors on its own earlier work and gets worse as its context fills, and fanning out keeps the detail out of this session's context too. So each new task goes to a new worker, never to one that has finished something else. Reuse a worker only for a direct follow-up to its own just-finished task (fixing the review findings on its own work is the usual case), and even then start a fresh one once its context is large. Reviewers are fresh every round (§5). Wide fan-out loosens none of the other rules: workers whose changes touch the same files still run one after another, never two at once in one branch or checkout, and every worker is dispatched only on the owner's yes to the fan-out (§1.4).

## 1. Start (every mode)

1. **Read the instructions** of every project in scope. From them, find: the issue tracker, where specs and plans live, the test and check commands, the release procedure, where session notes go. If the project keeps session notes, read the last orchestration's notes for environment lessons (tooling that broke, permissions that were refused). If no tracker can be found, ask the owner where it is.
2. **Check the request against reality** before planning: tracker state, released versions, open PRs and unmerged branches, whether a spec is already implemented, whether the same pass already ran, whether the documented check commands actually run. If the premise is stale, say so and propose what you think the owner meant. Items that look already fixed, impossible or stale go to the owner as proposals; don't close or relabel them yourself.
3. **Open the mode** (section 2). In `sweep`, `housekeep`, `refactor` and `review` (in `refactor` and `review`, at the gate after the survey; see §2), run a brainstorming step on the points that are genuinely undecided, using a brainstorming skill if one is installed, otherwise inline. Use it to generate and weigh the options; its output becomes numbered questions in the first reply rather than a one-at-a-time dialogue or a design document. What an accepted decision or spec already settles is not reopened.
4. **First reply:** what you found, the proposed fan-out (how many workers, each one's scope, what runs in parallel and what waits), and numbered questions, each with your default. Then keep working on everything that does not depend on the answers, but dispatch no worker before the owner has agreed the items and the fan-out.

**Blockers to raise in the first reply, not work around:** no version control or no remote (no branches or PRs possible; not a blocker in `review`, which opens neither); no working test setup (setting one up touches shared files, so it goes to exactly one worker, after the owner's yes); a repo the work needs that isn't available.

## 2. Modes

**sweep** — close open issues.
- Agree with the owner which items to take now and in what order. Each item gets a fresh worker of its own (Fan-out, above); items so tightly coupled that they must change together count as one item. Items that touch the same files run one after another, never in parallel; items on disjoint files run in parallel.
- An item that changes a public contract (an interface, schema, API or published type) gets its shape settled with the owner before its worker starts. Record the settled shape where the project keeps plans or decisions, and take it through build's plan-and-audit path.
- Workers start each item with a failing test (a reproduction for a bug, the new behaviour for an addition) and make it pass. One PR per repo: each worker works on a branch of its own cut from the repo's PR branch, the orchestrator brings it onto the PR branch by rebase or cherry-pick (never a merge commit, so the PR branch stays linear), and the next worker in that repo starts from the PR branch's new head.

**build** — implement an approved spec.
- The spec must be approved. If it is a draft or missing, stop and say so. Build skips brainstorming even if a brainstorming skill says it must run: the approved spec is the design.
- Questions the spec leaves open at contract level (a missing parameter, two readings of the behaviour, code it mentions that doesn't exist) go to the owner before the plan is approved, and the answers are recorded in the plan.
- The orchestrator writes the plan, using a plan-writing skill if one is installed, where the project keeps plans (ask if it names no location). The plan's first task is the contract only: types, schemas, interfaces, validators. Logic comes after.
- Audit the plan against the real code before any code is written: run `audit-plan` if installed, otherwise give a fresh agent the plan and the code and have it read every file the plan names and correct the plan. Fold the corrections in. Audit again if the owner's answers change the contract. Then get the owner's approval of the plan.
- Each plan task goes to a fresh worker, test-first (tasks that edit the same lines in sequence may share one), with branches brought onto the PR branch as in sweep. After each task, a fresh reviewer checks that task's diff against the plan before it is brought onto the PR branch; the orchestrator starts the reviewer, so this doesn't depend on the worker having a subagent tool. One PR per repo (in `refactor`, one per batch).

**housekeep** — reconcile issue trackers with the code.
- Agree the scope with the owner: every item, or only what changed since the last pass. For a delta, each project's baseline is the commit or date of its last reconciled tracker; projects with no change since then get no worker.
- **Pilot one project first.** Review its result, settle every format question it raises with the owner, and add the answers to the brief before fanning out to the rest. If the format is already recorded in the project's conventions and the brief is unchanged since the last pass, propose skipping the pilot.
- Then one worker per project; split a large project by area. With many projects, read the shared instructions yourself and leave each repo's own instructions to its worker's "Read first".
- Workers are read-only on code and write only to their own tracker files. When several workers share one tracker file, or a worker finds something for another project's tracker, it returns exact edits and the orchestrator applies them. Read-only work suits subagents better than separate sessions.
- Workers move items that have shipped, with proof, and add untracked work they find. Items that look stale, impossible or not needed are only proposed, as `needs a decision`. In the report, `done` means the tracker entry was corrected with evidence and `not an issue` means it was checked and is still right; report the `not an issue` items as a count.
- A commit cited as evidence must be shown to exist on a branch or tag (`git branch --contains`, `git tag --contains`); notes can cite commits that never landed.
- There are no PRs: the orchestrator reviews each project's tracker diff itself before committing.

**refactor** — a structural cleanup that changes no behaviour. Behaviour changes, rewrites and migrations are not refactors: they are a spec and a build. Two stages, with the owner's choice of findings between them.
- **Survey (read-only).** First look at the project yourself: source files and their sizes, the manifest and tooling config, folder topology and naming patterns. Run the documented test, typecheck, lint and build commands on the base in a worktree or scratch clone, never the main checkout (installing dependencies there is fine). Tests that don't run are a blocker in this mode, because without them "no behaviour change" can't be shown. A missing or broken typecheck, lint or build command goes in the first reply, and the evidence later uses whichever commands run.
- Size the survey to the code. A small project (a few thousand lines or fewer) you survey inline, before the first reply, which then carries the gate's questions; that is read-only and yours, so it needs no yes. Otherwise propose the fan-out in the first reply and dispatch it only on the owner's yes, like any worker: one subagent per area (a directory, package or module) of roughly 2,000–6,000 source lines, plus one cross-cutting worker for unused exports, import cycles, duplicates and naming that differs between areas. Use an agent type that reads whole files and can run commands. The brief follows §3: Scope gives the worker its area and its finding-ID prefix; Workspace names the base commit and the base worktree, read-only, where its tools run; the method is [refactor-checklist.md](refactor-checklist.md) in this skill's folder (give its path, or paste it if the worker can't read this folder); parts 8 and 10 become "read-only: no sub-sessions, no commits, no files", and part 9 keeps its list. The first reply's questions are about scope and fan-out; the brainstorming step (§1.3) is for the findings, at the gate.
- Merge each report into the draft findings document as it lands, as the checklist's last section describes, where the project keeps specs and with the project's own note metadata; never at the repo root unless the project says so. Then the gate: numbered questions on which findings to take, conventions the project hasn't settled, and every finding flagged `public` (which includes signatures and names stored outside the code, such as queued job paths, persisted keys and routes). The owner's choice approves the document as a spec. Nothing is implemented before it.
- **Plan and implement.** Follow build (plan, audit, approval, workers), with one branch and PR per batch and the §5 reviewer on each PR. The order below replaces build's contract-first task. Several mechanical tasks (renames, moves, deletions) may share one task review; the per-PR reviewer still runs. The plan runs in this order:
  1. **Characterisation tests** where no test exercises the code a change touches: written against the current code and passing on it, as the first commits of the batch whose changes they cover. Don't pin behaviour already reported as a bug; leave it out and say so.
  2. **One batch that goes first** with every public-surface change and every rename or move whose edits land in several batches' files. A renamed public name keeps the old one as a deprecated alias unless the owner says otherwise. The alias is a public name too (docs, bindings), and a name visible at runtime, such as an error's `name`, needs the owner's call.
  3. **The rest, batched by the files each change touches** (every finding lists them). Batches on disjoint files run in parallel; batches that share a file, including a generated file both would regenerate, run one after another. A small refactor is one batch.
- Never stack a branch on an unmerged PR. A batch that waits starts from the main branch once the batch it waits for is merged; that merge happens mid-run, by §6.2's steps (the owner's go, the project's procedure), without waiting for the close. Rebase-merging rewrites commits, so a stacked branch conflicts, and workers can't force-push the fix. If the project merges only what it releases, either release the first batch on its own or run the waiting batches after it on the same branch (an exception to one branch per batch); ask the owner which.
- "Test-first" here means tests that pass before and after; no brief asks for a failing test. Each worker shows that the commands that run (test, typecheck, lint, build) pass on the base and on the branch, with the same test count or more; that no snapshot, golden file or fixture changed, unless the owner agrees it only reflects a rename; and, for a published package, that the public API (for example the emitted type declarations and the runtime export list, compared with the base) differs only by the planned changes. A change that turns out to alter behaviour stops and comes back (§3.7).
- Moves and renames go in commits of their own, apart from any logic change.
- When workers need the same local containers, ports or backends, the brief names who starts each and who stops it (one worker, or you at the close); the others reuse them and never remove what they didn't start.
- The reviewer's prompt (§5) puts behaviour changes first.

**review** — find defects in standing code, or in a PR the owner names, and report them; for a codebase, file the ones the owner chooses. It fixes nothing and opens no branch or PR: fixing is a `sweep`, which can start from the issues review files.
- **Target.** By default, the codebase as it stands at the main branch's head. If the owner names a PR, the target is that PR: read its description and linked issue or spec as its intent (category F), and the files it changes in full at the PR head; read further only to confirm or rule out a finding. If the PR's repo is unclear, ask.
- **Scope** comes from the notes. A category focus ("security only") narrows the checklist's categories. A path focus narrows the files when it says "only", and otherwise ranks them first ("especially the order routing" gets its own area, read first, with the rest still in scope); if that's unclear, ask. A delta ("since v1.2", "since the last review") narrows the files to those changed since that commit, plus the callers of changed code where the change makes new inputs reach them. For "since the last review", the baseline is the commit recorded in the last committed review document whose focus covers this one's; if there is none, review the whole codebase and say so in the first reply.
- **Survey (read-only)**, sized as in `refactor`: inline before the first reply for a small target (a few thousand lines or fewer, which includes most PRs), otherwise one subagent per area of roughly 2,000–6,000 source lines, plus, with three or more areas, one cross-cutting worker for contracts between areas (shared types, queues, stored formats, auth across routes); fan-out is dispatched on the owner's yes, and the first reply's questions are about scope and fan-out, while the brainstorming step (§1.3) is for the findings, at the gate. Use an agent type that reads whole files and can run commands. The brief follows §3: Scope gives the area, the focus and the finding-ID prefix; Workspace names the commit under review (main's head, or the PR head) and the worker's own scratch worktree or clone of it, outside the main checkout, where its tools and reproductions run, nothing committed; the method is [review-checklist.md](review-checklist.md) in this skill's folder (give its path, or paste it if the worker can't read this folder); parts 8 and 10 become "read-only: subagents only for reading, no sub-sessions, no commits, no files outside the scratch worktree", and part 9 keeps its list. Before the first reply, run the documented test command in such a worktree: tests that don't run are not a blocker here, but say so in the first reply, because findings then can't be confirmed with a test.
- **Check before the gate.** Merge each report as it lands, as the checklist's last sections describe. Once every report is in, each critical and high finding goes through the checklist's disproving pass in a fresh agent with a fresh scratch worktree of its own. That agent is a check, like the §5 reviewer, not a worker, so it needs no yes, even before the first reply of an inline survey. Findings that fall are dropped and reported as a count with reasons. Re-read every critical and high finding yourself as well, and spot-check the medium and low ones. A finding with no failing scenario goes back to its worker (§4), or, in an inline survey, is completed or dropped.
- **Gate:** numbered questions on which findings to file, any severity you'd change, and findings that turn on what a spec meant. For a codebase target, the owner's choice (including changed severities) is recorded in the findings document, and the chosen findings go into each project's tracker by its convention (one entry per finding, linking the document or a detail note), as the orchestrator's own edits to shared files (§5). Commit the findings document and the tracker edits as housekeep does: review the diff yourself, then commit by explicit path, as the project's conventions say. With several repos in one project, one document per project, with each finding's repo in its location. For a PR target, the findings go to the owner in your message; nothing is posted to the PR or filed unless the owner says so.
- **Close** (§6) is short: no checks to run with the owner and nothing to release. Step 3 is the filing done at the gate, and nothing more is added to the tracker at the close; steps 4–5 apply as the project expects. Remove every scratch worktree and clone the review created. In the final message, say what was filed and offer a `sweep` of it (for a PR, nothing is filed unless the owner asked).

**Across repos** (any mode): the repo that owns a contract goes first. Dependent repos build against its unreleased branch through a local link that is never committed, and their PRs stay drafts until it is released. The hand-off lists the release order.

## 3. Worker brief

Every worker gets a brief with these parts, in this order, in every mode. A worker is any session or agent that implements or audits for this orchestration. Reviewers are not workers (section 5).

1. **Role:** "You are a worker under an orchestrating session, mode `<mode>`. You `<implement | audit read-only>`. Decisions, merges and releases belong to the orchestrator and the owner."
2. **Goal:** one sentence.
3. **Scope:** the repos and the paths you may change; each item in scope (a tracker entry by its exact title, or a plan task by number), linked; any contract settled with the owner, stated in full; what is out of scope.
4. **Read first:** the repo's instruction files, then the specific docs for these items.
5. **Workspace:** the branch or worktree to use (never the main checkout), or "read-only on code", plus any non-code files the worker may edit and where. If the harness gives workers no worktree (for example when this session started outside a repo), tell the worker to create its own first.
6. **How to work:** the mode's method from section 2.
7. **Decisions:** "Implementation details are yours; list each call you made in your report. Anything that changes a public contract, behaviour beyond the item, or the scope comes back to me: stop that part, carry on with the rest, and put it in your report."
8. **Delegation:** "Use subagents freely when the task needs them, and prefer a fresh subagent for each separate piece of work to doing it all in your own context. Starting a sub-session of your own (for example for a fix needed in another repo) needs a proposal to me first: what you found, why it needs a sub-session, and what the fix involves. Wait for the yes."
9. **Never:** merge, bump a version, tag, publish, deploy, or force-push (hand me the exact command instead); edit the tracker or other shared files unless they are listed in your scope; touch production or live services; settle a design question. (A changelog or changeset entry is part of the change only if the project's conventions put one in every PR.)
10. **Notes and commits:** where your own notes go, per the project's instructions; if it names no location, your report is the record and you create no notes files. Commit only your own files, and only where the brief says you commit: in a checkout shared with other workers (for example a notes repo), the orchestrator commits by explicit path and workers commit nothing there.
11. **Report:** the report shape in section 4, pasted in full.

## 4. Worker report

The worker's final message has these parts, in this order:

1. **Summary:** one line with counts per state (in `review`, per severity).
2. **Per item:** state (`done` · `partly done` · `blocked` · `not an issue` · `can't tell` · `needs a decision`); evidence (commands with their results, the test that failed before and passes after (in `refactor`, the commands passing on base and branch; in `review`, the failing scenario and how it was checked), `file:line` at a commit); the change (branch, PR, commits). For `partly done`, say which part is done and what the rest needs.
3. **Calls made:** implementation decisions taken within scope.
4. **Questions for the owner:** each answerable in a line, each with a recommendation.
5. **Found beyond scope:** reported, not acted on.
6. **Sub-session proposals,** if any.
7. **Files changed.**

An item without evidence is sent back to the worker.

## 5. While workers run

- Review each report as it lands: evidence present for every item, changes only within scope, a spot-check of claims against the repo.
- Work that follows a report (the next item, a new finding, the next task) goes to a fresh worker, not the one that just reported, unless it is that worker's direct follow-up (Fan-out, above).
- For every PR, a **fresh reviewer** checks it before you accept it. Its prompt: the diff, the item or spec, and the owner's recorded decisions about it, nothing else; read-only, with the repo readable at the PR head; report each finding with severity, `file:line` and a concrete failing scenario, or "no findings".
- Relay every sub-session proposal to the owner, with what was found, why, and what it involves.
- Batch owner questions into one message, each with your recommendation.
- Shared files (the tracker, project status notes) are the orchestrator's: fix drift in them yourself, in small edits, whenever it depends on nothing.

## 6. Close

1. Run the owner-facing checks with the owner: what the project says the owner verifies (UI, prose, live tests), or the test run if it says nothing.
2. Merge and release step by step with the owner, following the project's release procedure, with the owner's explicit go for each irreversible step. Steps only the owner can perform (2FA approvals, credentials) are handed over at the point they come up. If this session cannot release (no access to the owner's machine or credentials), stop at the PRs and write a hand-off checklist: branch and PR per repo, the checks to run, then the release steps in order.
3. Update the tracker by the project's convention: shipped items move with their version and commit; items whose PR awaits release stay open with the PR linked; new findings are added.
4. Write the session notes the project expects. For an orchestration across several projects with no shared notes location, ask the owner where the record goes; the final message is the fallback.
5. Final message: what shipped (versions, PRs), what remains open, what was deliberately not done, and the commits of the notes.

## Common mistakes

| Mistake | Instead |
|---|---|
| Fanning out on the literal request | Check it against the tracker and repos first (§1.2) |
| Dispatching before the owner agrees the items | First reply, answers, then workers (§1.4) |
| One worker carrying a batch of items or tasks | One fresh worker per item, task, module or area (Fan-out) |
| Handing a new task to a worker that finished another | A fresh worker; reuse one only for its own direct follow-up (Fan-out) |
| A different brief shape per worker | One template (§3) for every worker |
| "If you find a better approach, use it" | Contract and behaviour changes come back (§3.7) |
| Leaving out the delegation rule | Always in the brief (§3.8) |
| Parallel workers on the same files or one checkout | Sequence them; one branch or worktree per worker |
| Accepting "fixed" without proof | Evidence per item, or the report goes back (§4) |
| Closing a stale item yourself | Propose it to the owner (§1.2) |
| A worker merging or releasing "to save time" | Only the orchestrator, with the owner (§6) |
| A failing test first in a refactor | Tests that pass before and after (§2 refactor) |
| A branch cut from another worker's unmerged PR | Wait for the merge, then branch from main (§2 refactor) |
| A refactor findings document (e.g. `REFACTOR_PLAN.md`) at the repo root | Where the project keeps specs (§2 refactor) |
| Fixing a finding during a review | Report it (and, for a codebase, file it if chosen); fixing is a sweep (§2 review) |
| Filing a review finding with no failing scenario | Send it back to the worker, or complete or drop it (§2 review) |
| Posting review findings on a PR unasked | Report them to the owner (§2 review) |
