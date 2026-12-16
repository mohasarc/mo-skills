# Work-to-PRs Rules

## Reading work items
How the orchestrator turns your input into a brief.
- Tracker: none. Plain text is used as the work description; tracker references trigger discovery of the project's access skill/MCP.

## Models
Model per agent role; harness picks defaults for unset roles.
- Planner: default
- Companion: default
- Implementer: default
- Reviewer: default
- Grouper: default

## Publication
What the `publish` command does. Implementation runs never push or open PRs by themselves.
- Open draft PRs. (alternatives: open ready-for-review PRs / only push branches)
- Publish all parts together when `publish` is run. (alternative: publish each part as soon as it is cut and described)

## Runs
Where run output lives (brief, plan, dialogue, reviews, completion notes, proposed PR descriptions).
- Folder: runs/ inside this skill folder, one subfolder per run, git-ignored.
- Retention: keep everything.

## Review
When review runs and how long it continues.
- Cadence: review each phase. (alternative: review once per PR, over the whole range, when the grouper cuts it)
- Every phase except the final phase gets at most two reviewer rounds: the initial review and one re-review.
- Material findings remaining after round two carry into the next phase.
- The final phase has no review-round limit and must pass with all carried findings resolved.

## PR size
Reviewer budget per PR. The grouper cuts against it; the planner slices the steps of a larger phase so a PR can end between them.
- Target: ~10 commits, ~500 changed lines. Ceiling: 20 commits.
- Readability decides within the budget. Test commits and lines count in full.
- Strictness: firm. Past the ceiling only for mostly mechanical ranges (renames, file moves), up to ~30 commits.

## Conventions
Repo facts. Discovered from repo docs when unset; the agent asks before writing them here.
- Integration branch: discover (repo docs, else repository default branch)
- Branch naming: discover
- Verification commands: discover

## Capabilities
Tools agents may use when configured.
- Work descriptions: the describe-work skill, for phase completion notes and PR descriptions
- Code navigation: none
- Video links: none

## Extra guidance
Freeform rules passed verbatim to every agent. Rules here override the workflow's defaults.
- (none)
