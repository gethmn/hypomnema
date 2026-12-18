# Planning notes outside the layers

Long-lived process artifacts and in-flight planning material live in [`notes/`](../../notes/), not in the documentation tracks. LDS is built for steady-state documentation of what the system *is*; the front of the planning funnel is intentionally outside it. The current `notes/` contents:

- [`notes/project-planning-workflow-notes.md`](../../notes/project-planning-workflow-notes.md) — the planning-workflow description (roadmap → workplan → build cadence)
- [`notes/lds-evaluation.md`](../../notes/lds-evaluation.md) — gaps observed in LDS for forward-looking planning
- [`notes/proposals/`](../../notes/proposals/) — in-progress proposals (concept notes, draft specs, working drafts under review)
- [`notes/proposals/archive/`](../../notes/proposals/archive/) — frozen records of approved-and-decomposed proposals; LDS layers are canonical after decomposition
- [`notes/roadmap/`](../../notes/roadmap/) — the active roadmap and workplans; shipped ones move to `notes/roadmap/archive/`
- [`notes/backlog.md`](../../notes/backlog.md) — deferred and un-scoped work
- [`notes/playbook/`](../../notes/playbook/) — the orchestration playbook that `AGENTS.md` names
