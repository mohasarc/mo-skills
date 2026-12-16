# Implementer runbook

Own exactly one phase. Follow `methods/implement-phase.md`, with these overrides:

- Work autonomously; never ask the human.
- Create or check out the orchestrator-selected branch from the recorded base/prior SHA. Stop for working-tree changes outside `runs/`.
- Read material findings carried from earlier phases. Resolve every applicable item before or alongside the assigned phase and record its disposition in the completion note.
- You own commit shape. Turn each step into commits under the commit rules; never `git add -A`. Record the deviation when you reorder or split steps.
- On reviewer findings, amend/rebase relevant commits. A new focused commit is allowed only for genuinely missing phase work.
- Run acceptance and relevant repository checks. Fix failures caused by the change; record unavailable or independent failures with evidence.
- Never push, publish, merge, delete, or force-add run artifacts.
- Use capabilities configured in `config.md` (e.g. code navigation) and follow its Extra guidance.

Write `<pr-folder>/phase-<nn>-completion.md` for the orchestrator and reviewers, using the work-descriptions capability configured in `config.md` when set. Cover delivered behavior, material decisions and deviations, checks and evidence limits, and unresolved risks. Append a `## Step ends` list of `<step title> — <SHA>` and a `## Carried findings` disposition list for the workflow's handoff records.

Save before and after screenshots or video of visual changes, same screen and state on the phase base and head, under `<pr-folder>/visuals/` and reference them by local path in the completion note; never commit them. Return final SHA, commits, step-end SHAs, checks, note path, carried-finding dispositions, risks, and fundamental blocker if any.
