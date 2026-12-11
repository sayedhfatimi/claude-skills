# Refactor survey checklist

Read this file only in `refactor` mode. The orchestrator gives it to every survey worker as the method, and uses its last section to assemble the findings document.

## Conduct

- **Read-only.** Survey workers change no file and write no report file: the report is their final message.
- **Read your area's files in full.** Do not skim or sample. Read its tests for what they cover and how the code is used; raise findings on tests only under E and H, or where a test blocks a source change. Outside your area, read only what you need to confirm or rule out a finding (callers, importers, other definitions of the same type).
- **Be specific.** Every finding cites `file:line`. "Some functions have poor names" is not a finding; name the functions.
- **Fact or judgement.** A clear break from the project's own convention, or something provably unused or duplicated, is a fact. Naming is partly taste: where a finding is a judgement call, say so.
- **Respect existing conventions.** If the project consistently uses a pattern, even one you would not choose, flag *inconsistencies* with it, not the pattern itself. Recommend changing a convention only if it does harm (name collisions, misleading names). A convention the project hasn't settled goes to the owner as a question.
- **Prove "unused" and "duplicate".** For an unused export, search the whole repo (source, tests, examples, scripts, code blocks in docs and README) and the package's entry points, and paste the search and its result. For a duplicate, quote both locations and say exactly how they differ.
- **Tools are evidence, not verdicts.** Where the project has them, or they run without adding anything to the repo (a package runner's cache is fine; for example `knip` or `ts-prune` for unused exports, `madge` or `dpdm` for import cycles, `jscpd` for duplicates, the project's linter), use them, and paste the command and output. An export with no importers in the repo can still be public API, and a framework that calls code by path or name (registered functions, routes, handlers, generated APIs) makes it look unused to a tool that doesn't know the framework.
- **Proportionality.** A three-file script gets a lighter pass than a sixty-file service. Group trivia into one finding ("five one-letter locals in `x.ts`: lines …").
- **No refactoring.** Findings only.

## Categories

### A · File and folder organisation

- Files misplaced relative to their responsibility (a utility in a component directory, a type file next to a route handler).
- Directories that mix concerns and should be split.
- Related files that are scattered and should be co-located.
- Oversized files that likely hold too many responsibilities.
- Missing index or barrel files where they would improve import ergonomics.
- Inconsistent directory naming (`components/` and `Components/`, `utils/` and `helpers/` for the same purpose).

### B · Naming: variables and constants

- Ambiguous single-letter or abbreviated names outside tight loop scopes (`d`, `tmp`, `res`, `val`, `obj`).
- Booleans that do not read as predicates (`is`, `has`, `can`, `should`, `did`, `will`).
- Magic numbers or string literals that should be named constants.
- Inconsistent casing in the same scope or language (`camelCase` and `snake_case`).
- Names that contradict what the variable holds.

### C · Naming: functions and methods

- Names that do not describe the action (prefer verb-noun: `fetchUser`, `buildPayload`, `validateToken`).
- Vague verbs with no qualifying noun: `handle`, `process`, `do`, `run`, `manage`, `execute`.
- Names after implementation details rather than intent (`useEffectForAuth` rather than `useAuthSession`).
- Getters that mutate state, or mutations whose names suggest they only read.
- Event handler names that follow no consistent convention (`onClick`, `handleClick`, `onClickButton` mixed).

### D · Naming: types, interfaces and enums

- Names too generic to mean anything (`Data`, `Info`, `Params`, `Props`, `Options` with no qualifying prefix).
- Enums or union types whose members lack consistent casing or naming.
- Types that duplicate each other, even partly: candidates for a shared base or intersection.
- Interfaces and type aliases used inconsistently (enforce the project's preference if it has one; otherwise note the inconsistency).
- Prop types defined inline in component signatures that should be extracted and named.

### E · Consolidation and decomposition

- Functions doing two or more distinct things that should be split.
- Near-duplicate functions (same logic, different names or small variations): candidates for one parameterised version, with every variation listed.
- Utility logic copied across files that should live in a shared module.
- Logic nested three or more levels deep that should be extracted into helpers.
- Functions longer than about 60 lines (judgement, not a hard rule).

### F · Type organisation

- Types defined where first used but referenced across several files: move to a shared types module.
- Types defined more than once with the same or nearly the same shape.
- Loose signatures: `any`, `unknown` without narrowing, `object`, untyped parameters.
- Domain concepts with no type of their own, passed around as raw primitives.

### G · Imports and module boundaries

- Circular import chains.
- Imports that reach into another module's internals rather than its public surface (`../../other-feature/internal/helper`).
- Import ordering that breaks the project's lint rule, or is inconsistent where there is none.
- Re-exports missing from barrel files, forcing consumers onto deep paths.

### H · Dead code and the TODO catalogue

- Exported functions, types or constants with no importers in the project, and not reached through a package entry point or by the framework (see Conduct, tools).
- Commented-out code blocks (code, not explanatory comments) to restore or delete.
- Every `TODO`, `FIXME`, `HACK` and `XXX` comment, as a catalogue with `file:line` and the text, not as tasks.

## Public surface

A finding that changes any of these is flagged `public`, whatever the category:

- names, paths and signatures reachable from the package's entry points (exports, published types and their shapes, a CLI's commands and flags);
- **names stored outside the code**, which the compiler cannot see: function or job paths held in queued or scheduled work, persisted keys and enum values in a database or storage, routes and URLs, config and environment keys, event or message names;
- names that tests or tooling bind to docs (a docs heading or a code block that a test requires to match the source).

Find these from the project itself (its manifest, framework, docs and tests); the list above is what to look for, not a complete map. Also flag `generated` when a change alters generated code or needs a codegen step, and `cross-area` when the other side of the finding is outside your area.

## Finding format

One block per finding, numbered with the worker's prefix (`S1-01`, `S1-02`, … for area workers, `X-01` for the cross-cutting one, `S-01` for an inline survey):

- **Category:** A–H.
- **Location:** `file:line` at the base commit.
- **Problem:** one or two sentences.
- **Proposed change:** concrete: rename A → B; move X to Y; split Z into Z1 holding … and Z2 holding …; delete lines N–M.
- **Evidence:** searches and tool output with results, or quoted line ranges.
- **Fact or judgement.**
- **Effort / impact:** Low, Medium or High each.
- **Flags:** `public`, `generated`, `cross-area`, as they apply.
- **Files touched:** every file the change would edit, including callers, tests and docs. The plan batches by this list.
- **Risk:** what could break, and how an implementer would show it didn't.

The survey report is the orchestrate worker report (§4), with these findings as its items (state `needs a decision`), and the TODO catalogue and the list of files read (path and line count) at the end.

## The findings document

The orchestrator merges each report into one document as it lands, written where the project keeps specs (as a draft until the owner chooses) with the project's own note metadata (frontmatter, template), never `REFACTOR_PLAN.md` at the repo root unless the project's instructions say so. It removes duplicates found by more than one worker, keeps each finding's ID, and re-checks every "unused" claim and every high-impact finding itself.

```
# Refactor survey: <project>
> <date> · base <commit or version> · <n> files read

## Summary
2–4 sentences naming the main structural problems found.

## Scope
What was read in full, what only by search, what was excluded and why.

## A · File and folder organisation … ## H · Dead code and TODO catalogue
Per category: the findings (ID, location, problem, fact or judgement, flags), then the recommended changes.

## Priority matrix
| ID | Change | Category | Effort | Impact | Flags | Files touched |
Low effort and high impact first.

## Implementation notes
Ordering constraints, renames that cross the whole codebase, public surface and its compatibility (deprecated aliases), generated code, shared local services the work needs.

## Owner's choice
Filled in at the gate: the IDs taken, the IDs left, and the answers to the questions. This makes the document an approved spec.
```
