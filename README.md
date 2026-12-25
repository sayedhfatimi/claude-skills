# claude-skills

Personal [Claude](https://claude.com) plugins, kept under version control here.

Each plugin lives in `plugins/<name>/` and is served from this repo's plugin marketplace (`.claude-plugin/marketplace.json`). Add the marketplace once in Claude and its plugins work in chat, Cowork and Claude Code, and pick up changes from this repo when it syncs. This repo is the only copy: edit a plugin here, not in Claude's settings or `~/.claude`, so nothing goes stale.

## Layout

```
claude-skills/
  README.md
  CHANGELOG.md
  .gitignore
  .claude-plugin/
    marketplace.json
  plugins/
    imagegen/
      .claude-plugin/plugin.json
      skills/
        imagegen/
          SKILL.md
          scripts/generate.py
          references/openai-images-api.md
    audit-plan/
      .claude-plugin/plugin.json
      skills/audit-plan/SKILL.md
    orchestrate/
      .claude-plugin/plugin.json
      skills/orchestrate/
        SKILL.md
        refactor-checklist.md
        review-checklist.md
```

## Plugins

| Plugin | What it does | Needs |
|---|---|---|
| [`imagegen`](#imagegen) | Generates images with OpenAI's `gpt-image-2.6-sunburst` | `OPENAI_API_KEY` |
| [`audit-plan`](#audit-plan) | Checks a drafted implementation plan against the real code before any code is written | — |
| [`orchestrate`](#orchestrate) | Runs one session as an orchestrator of workers across projects, in five modes | Works best with a brainstorming skill and `audit-plan` |

### `imagegen`

Generates images with OpenAI's `gpt-image-2.6-sunburst` model via the [Images API](https://platform.openai.com/docs/api-reference/images).

- **Triggers** only when you explicitly ask Claude to generate or refine an image. It ignores loose wording like "visualise", because every call is a paid API request.
- **No dependencies:** the script is pure Python 3 standard library, so there's nothing to `pip install`.

#### API key

You don't need to export `OPENAI_API_KEY` yourself. `scripts/generate.py` looks for it in this order and stops at the first hit:

1. `IMAGEGEN_ENV_FILE` env var (explicit path to a `.env` file)
2. `.env` in the current working directory
3. `.env` found by walking up the directory tree to the project root
4. `~/.env` in your home directory
5. `OPENAI_API_KEY` already set in the environment

#### Parameters

CLI flags on `generate.py`, also chosen automatically by the skill:

| Parameter | Flag | Default | Options |
|---|---|---|---|
| Size | `--size` | `1024x1024` | `1024x1024`, `1536x1024` (landscape), `1024x1536` (portrait) |
| Quality | `--quality` | `medium` | `low`, `medium`, `high` |
| Complexity | `--complexity` | model default (`high`) | `low`, `medium`, `high` — planning before rendering |
| Format | `--format` | `png` | `png`, `jpeg`, `webp` |
| Count | `--n` | `1` | `1`–`10` |
| Background | `--background` | `auto` | `auto`, `transparent` (png/webp only), `opaque` |
| Output directory | `--output-dir` | `.` | any path |

#### Direct usage

The skill normally runs this for you:

```bash
python plugins/imagegen/skills/imagegen/scripts/generate.py \
  --prompt "A serene Japanese garden at dawn, soft mist, photorealistic" \
  --size 1024x1024 --quality medium --output-dir .
```

It prints the saved paths as JSON, e.g. `{"saved": ["./image-20260527-150000.png"]}`. See [`references/openai-images-api.md`](plugins/imagegen/skills/imagegen/references/openai-images-api.md) for advanced parameters.

### `audit-plan`

Run it once a plan has been drafted and before any code is written. It works with any language or stack.

- **What it reads:** the exact implementation of every file, function and module the plan references, and nothing else, so it gets precision without pulling unrelated code into context.
- **What it checks:** the assumptions the plan made, and the real type and interface shapes, signatures, exports and dependencies.
- **What it changes:** it revises the plan wherever an assumption turns out to be wrong, so the planned code fits the codebase's architecture and contracts rather than just looking like the code around it.

### `orchestrate`

Turns one session into an orchestrator of sub-sessions (or subagents) across one or more projects, so a long hand-typed opening prompt becomes one line:

```
/orchestrate <mode> <project…> [notes for this session]
```

#### Modes

| Mode | What it does | What you get |
|---|---|---|
| `sweep` | Closes open issues, test-first, batched so workers never touch the same files at once | One branch and PR per repo |
| `build` | Implements an approved spec: plan, `audit-plan`, your approval, then test-first tasks with a review after each | One PR per repo |
| `housekeep` | Reconciles issue trackers with the code, piloting one project before the rest | Corrected trackers, with evidence for each change |
| `refactor` | A structural cleanup with no behaviour change: a read-only survey ([`refactor-checklist.md`](plugins/orchestrate/skills/orchestrate/refactor-checklist.md)), your choice of findings, then build's path with proof that behaviour is unchanged | A findings document, then PRs per batch |
| `review` | Finds defects in standing code ([`review-checklist.md`](plugins/orchestrate/skills/orchestrate/review-checklist.md)); a fresh agent tries to disprove each serious finding before you see it. Fixes nothing. | The findings you choose, filed in the tracker for a later `sweep` |

Without `/orchestrate`, it picks the mode from what you ask: "a refactor pass" or "a structural review" runs `refactor`; "a code review", "bug hunt" or "security review" runs `review`. Name a PR and `review` reviews that PR's diff and reports to you, posting and filing nothing unless you say so.

#### How it runs

- **You decide.** The orchestrator works with you and keeps every decision, merge and release. Nothing is dispatched before you agree the items and the fan-out.
- **Many fresh workers.** One worker per item, task, module or area rather than one worker carrying a batch, and a new worker for each new task, because a fresh context does better work than a full one. Work that touches the same files still runs one worker at a time.
- **One brief, one report.** Every worker gets the same brief shape (scope, what it may decide, the rule for starting sub-sessions, what it must never do) and hands back the same report shape, with evidence for every item.
- **Your project's rules win.** It reads each project's own `CLAUDE.md` to find the tracker, where plans go and how releases work, and those instructions override it. It is stack- and tracker-agnostic.
- **Works best with** a brainstorming skill (e.g. superpowers) and `audit-plan` installed; without them it does the same steps inline.

## Installation

Add this repo as a plugin marketplace, then install the plugins you want from it:

- **Claude (web, desktop, Cowork):** Customize → Plugins → Add → Add marketplace → Add from a repository, and enter `sayedhfatimi/claude-skills`. Turn on **Sync automatically** so pushes to `main` update the installed plugins, or use **Check for updates** to pull them by hand. Plugins added here are saved to your account and sync to Claude Code when you sign in with the same account.
- **Claude Code only:**

  ```bash
  /plugin marketplace add sayedhfatimi/claude-skills
  /plugin install imagegen@claude-skills
  /plugin install audit-plan@claude-skills
  /plugin install orchestrate@claude-skills
  ```

Bump a plugin's `version` in its `plugin.json` whenever you change it, so every client sees it as an update.

## Versioning

Releases are semver git tags (`vMAJOR.MINOR.PATCH`). `main` is the rolling latest; tags mark stable points, and [`CHANGELOG.md`](CHANGELOG.md) records what changed in each one. The marketplace serves plugins from `main`, so installed plugins track the latest version.

### Releasing

For maintainers, to keep history clean and reproducible:

- The `CHANGELOG.md` entry and the tag go in their own release commit, separate from the feature/doc commits they describe.
- Make sure each changed plugin's `version` in its `plugin.json` matches the release.
- Tag from `main` (`git tag -a vX.Y.Z`), push the tag, and publish a GitHub release with notes mirroring the changelog entry.
- Never delete, rewrite, or force-push a tag — published releases are a historical record.

## Notes

No secrets are committed to this repo. The `imagegen` plugin needs your own `OPENAI_API_KEY`, supplied via one of the resolution paths listed above.

## License

[MIT](LICENSE)
