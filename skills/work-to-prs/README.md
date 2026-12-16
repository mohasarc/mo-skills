# work-to-prs

The workflow version is `metadata.version` in `SKILL.md`, bumped with every change to this folder: patch for wording, minor for new or changed behavior, major when an existing `config.md` stops working. Skills.sh installs and updates from repository source, so the version identifies a release but can't select one. Compare it against an installed or vendored copy to tell whether that copy is behind.

Hand the agent a work item, get back reviewed, ready-to-publish PRs. The pipeline: a planner and a private companion agent research the codebase and interview each other until the design is settled, the work is broken into single-concern TDD phases, each phase is implemented by a fresh agent under strict commit rules and gated by a fresh strict reviewer, a grouper decides from the real diff where each PR ends, and everything lands as local branches plus markdown artifacts. Nothing is pushed or published until you explicitly say so.

## Install

```sh
npx skills install mohasarc/mo-skills --skill work-to-prs
```

## Quick start

```text
work-to-prs fix the double-submit bug on the checkout form
work-to-prs PROJ-123
work-to-prs https://github.com/you/repo/issues/42
```

Output lands in `runs/<run>/` inside the skill folder (git-ignored): brief, phased plan, planning dialogue, per-phase completion notes, review reports, grouping decisions, and a proposed PR description per branch. The handoff report ends with the exact publish command.

```text
work-to-prs resume <run-folder>    # continue an interrupted run
work-to-prs publish <run-folder>   # push and open PRs per your config
```

Feedback you give on a handed-off run goes to a fresh implementer, which amends the affected part's commits. No reviewer runs on it, since you're the reviewer.

## Configure

Edit `config.md` beside `SKILL.md`. It ships with working defaults; every line is a plain-sentence rule the agents follow. When the skill is committed to a shared repo, `config.md` holds the team's rules. Each person can add a git-ignored `config.local.md` with the same sections, containing only the lines they want to change. A local line replaces the shared line with the same label (e.g. `- Planner: opus`), and local Extra guidance adds to the shared list. The sections:

- Reading work items — how input becomes a brief. Default: plain text is the work description. Point it at your tracker, e.g. "Use the linear-read skill for Linear IDs and URLs. Tracker is read-only."
- Models — model per agent role (planner, companion, implementer, reviewer, grouper), e.g. "Planner: opus". Unset roles use the harness default.
- Publication — what `publish` does (draft PRs / ready PRs / push only) and when (all at once on command / per part as each is cut).
- Review — cadence (each phase, or once per PR over its whole range) and round limits. Non-final phases get at most two reviewer rounds; material findings carry into the next phase, while the final phase reviews until it passes and clears them.
- Runs — where run output lives and whether to keep it. Default: keep everything.
- PR size — commit and line budget per PR. The grouper cuts to it; the planner slices larger phases so a PR can end mid-phase. Defaults to ~10 commits and ~500 lines, ceiling 20 commits. Strictness says how far past the ceiling a range may go and when.
- Conventions — integration branch, branch naming, verification commands. Left on "discover", the agent reads your repo docs and asks before recording what it found.
- Capabilities — optional tools agents may use. Work descriptions defaults to describe-work; the rest are off. A named tool that isn't installed is skipped and reported in the handoff.
- Extra guidance — freeform project rules passed verbatim to every agent. Rules here override the workflow's defaults, so this is also where you relax core behavior (e.g. drop TDD) if you must.

## Suggested third-party tools

None required. If installed and named in config, agents use them:

- [describe-work](https://github.com/mohasarc/mo-skills) — phase completion notes and PR descriptions, for the Work descriptions capability.
- [linear-read](https://github.com/mohasarc/mo-skills) — Linear issue access, for the Reading work items section.
- [loom-watch](https://github.com/mohasarc/mo-skills) — Loom transcripts and frames, for the Video links capability.

Any equivalent tool works; the config sentence just has to name it.

## Requirements

Works on any agent harness that can load markdown skills. Harnesses that can spawn subagents get the full design: isolated planner/companion dialogue and fresh implementer/reviewer/grouper contexts per phase. Harnesses without subagents degrade to playing the roles sequentially in one context; the run still completes and the handoff report discloses the lost isolation.

Note: reinstalling or updating the skill can overwrite your edited `config.md`. Diff and carry your rules over after an update. `config.local.md` isn't part of the skill, so updates leave it alone.
