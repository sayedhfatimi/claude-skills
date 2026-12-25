# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.2.0] - 2026-12-25

### Changed
- `orchestrate` 4.2.0: the orchestrator now prefers more workers to fewer: one fresh worker per item, plan task, module or area, and a new worker for each new task rather than one that has already finished something else (a worker is reused only for its own direct follow-up, such as fixing its review findings). In sweep and build, each worker has its own branch, which the orchestrator rebases onto the repo's single PR branch; build's per-task review is started by the orchestrator, so it no longer depends on the worker having a subagent tool. Files shared between items still mean one worker at a time.

## [4.1.0] - 2026-12-21

### Added
- `orchestrate` 4.1.0: a fifth mode, `review`, that finds defects in standing code (or in a PR's diff, when you name one) without fixing anything. A read-only survey sized like refactor's follows the new `review-checklist.md` (correctness, error handling, security, concurrency, data integrity, spec drift, test gaps, performance hazards); every finding needs a failing scenario, and critical and high findings go to a fresh agent that tries to disprove them. The owner chooses which findings to file, and they go into the project's tracker for a later sweep. For a PR target the findings are reported to the owner and nothing is posted or filed unasked.

## [4.0.0] - 2026-12-11

### Added
- `orchestrate` 4.0.0: a fourth mode, `refactor`, for a structural cleanup that changes no behaviour. A read-only survey runs one subagent per area plus a cross-cutting one, using the checklist in `refactor-checklist.md` (refactor-pass's categories, plus public surface that includes names stored outside the code). The findings go where the project keeps specs, the owner chooses which to take, and the chosen findings follow build's path: plan, audit, workers batched by the files they touch, characterisation tests instead of failing tests, proof that behaviour is unchanged, and no branches stacked on unmerged PRs.

### Removed
- **Breaking:** the `refactor-pass` plugin. Its checklist now lives in `orchestrate` (`/orchestrate refactor <project>`, or ask for a refactor pass). Uninstall `refactor-pass` and install or update `orchestrate`.

## [3.1.1] - 2026-12-10

### Fixed
- Marketplace entries now set `displayName` to each plugin's kebab-case name, so Claude shows `audit-plan` rather than a title-cased "Audit Plan". No plugin's contents or version changed.

## [3.1.0] - 2026-12-10

### Added
- `orchestrate` plugin: one session orchestrates sub-sessions across projects in three modes (sweep, build, housekeep), with a fixed worker brief and report, a proposal rule for workers starting their own sub-sessions, and merges and releases kept with the orchestrator and the owner. Reads each project's own instructions, which override it.

## [3.0.0] - 2026-11-26

### Added
- `audit-plan` and `refactor-pass` plugins in the marketplace, so this repo is the single copy of each. Install them from the marketplace and remove any copies saved directly as skills in Claude.

### Changed
- **Breaking:** `audit-plan` and `refactor-pass` are now skills in `plugins/<name>/skills/<name>/SKILL.md` instead of commands in `commands/`. Delete the old symlinks in `~/.claude/commands/`.

### Removed
- **Breaking:** `install.sh`. It only symlinked the commands, which now ship as plugins.

## [2.0.0] - 2026-11-26

### Added
- This repo is now a Claude plugin marketplace (`.claude-plugin/marketplace.json`). Add it in Claude under Customize → Plugins, or with `/plugin marketplace add sayedhfatimi/claude-skills` in Claude Code, and install `imagegen` from it.

### Changed
- **Breaking:** `imagegen` moved from `skills/imagegen` to `plugins/imagegen/skills/imagegen` and ships as a plugin. `install.sh` no longer symlinks it; remove an existing `~/.claude/skills/imagegen` symlink and install the plugin from the marketplace instead.
- `imagegen` SKILL.md: run `generate.py` by its full path in the skill's own folder, so it works wherever the plugin is installed and images save in the working directory.
- `refactor-pass` now suggests turning the plan into an implementation plan with superpowers:writing-plans, instead of the removed `/structure-plan`.
- `imagegen` triggers only on explicit requests for an image file, not loose wording like "visualise" or "diagram". Every call is a paid API request, and in unattended cloud sessions the old casual triggers could spend credits unasked.
- `imagegen`: in a cloud session, save repo-bound images at their real path and commit them, since the user can't open files on the session's machine.

### Removed
- **Breaking:** `structure-plan` and `audit-implementation` commands, superseded by model and harness updates and the superpowers planning skills. `install.sh` no longer links them; delete any existing symlinks in `~/.claude/commands/`.

### Fixed
- `imagegen` SKILL.md: removed a non-working `import anthropic_imagegen_helper` example.

## [1.2.0] - 2026-11-22

### Changed
- `imagegen` now uses OpenAI's `gpt-image-2.6-sunburst`, the same model as Valeon's covers (`gpt-image-1.5` is removed from the API on 1 Dec 2026).

### Added
- `imagegen`: optional `--complexity` flag (`low` / `medium` / `high`) for how much the 2.6 models plan before rendering; omitted, the model default (`high`) applies.

### Fixed
- `imagegen` API reference: GPT image models don't return `revised_prompt`, and pricing is per token, not the old per-image table.
- `imagegen`: `generate.py` now reads a `.env` that's a named pipe (as 1Password mounts them) instead of skipping it, gives up on a silent pipe after 15s, and accepts `export KEY=value` lines.

## [1.1.0] - 2026-06-23

### Added
- `refactor-pass` command — read-only, stack-agnostic codebase analysis that writes a structured `REFACTOR_PLAN.md` (naming conventions, file/folder organisation, function/type consolidation, dead code, import boundaries, priority matrix). Complements the `structure-plan` → `audit-plan` → `audit-implementation` workflow as its structural-cleanup entry point.
- `install.sh` now symlinks `commands/refactor-pass.md`.

## [1.0.0] - 2026-05-27

Initial release.

### Added
- `imagegen` skill — image generation via OpenAI's `gpt-image-1.5` model, with a stdlib-only `scripts/generate.py` (size/quality/format/count/background options, `.env` key resolution) and an `references/openai-images-api.md` API reference.
- `structure-plan`, `audit-plan`, `audit-implementation` commands — a general-purpose, stack-agnostic plan → verify → implement → verify workflow.
- `install.sh` — symlinks the skills and commands into `~/.claude`, skipping existing targets.
- README documentation covering each skill/command, the workflow rationale, installation, and versioning.
- MIT license.

[4.2.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v4.2.0
[4.1.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v4.1.0
[4.0.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v4.0.0
[3.1.1]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v3.1.1
[3.1.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v3.1.0
[3.0.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v3.0.0
[2.0.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v2.0.0
[1.2.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v1.2.0
[1.1.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v1.1.0
[1.0.0]: https://github.com/sayedhfatimi/claude-skills/releases/tag/v1.0.0
