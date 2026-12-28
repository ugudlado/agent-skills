# agent-skills

Reusable agent skills (SKILL.md format). The development skills are maintained here; `humanizer`, `ideator`, `ux-generator` and `ux-reviewer` are promoted one way from a private repo. Issues welcome. Contributors and agents: see [AGENTS.md](AGENTS.md).

| Skill | Description |
|---|---|
| `code-reviewer` | Review a code change or PR in one pass: requirements, correctness, security, over-engineering (ponytail: what to delete) and reuse. Use for PR or implementation review, merge readiness, 'what can we delete' or 'simplify review'. In develop: after developer, before the goal check. Not for reviewing a plan (use design-reviewer) or a UI's usability (use ux-reviewer). |
| `debugger` | Find the root cause of a bug with a reproduction and file:line evidence. Use for bug reports, failing or flaky tests, regressions and performance bugs. In develop: the first stage for a bug; its diagnosis with the minimal fix is the plan. Proposes a fix only when asked. Not for scoping a feature (use explorer). |
| `design-reviewer` | Review a software design and task plan before implementation: completeness, traceability, feasibility, scope and over-engineering (ponytail). Use for plan review, design sign-off, or before handing a plan to developer. In develop: after designer (or debugger, for a bug), before developer. Not for reviewing code (use code-reviewer). |
| `designer` | Design a software change and break it into the fewest implementable tasks, choosing the simplest approach (ponytail). Use when requirements need an approach, trade-offs, acceptance criteria or an execution plan. In develop: after explorer (and ux-designer for UI), before design-reviewer. Not for implementing (use developer). |
| `develop` | Take a software change from request or ticket to a reviewed pull request with evidence for every acceptance criterion, by running the role skills as a pipeline. Use for any feature, bug fix or refactor that should end in a PR. Not for coding one scoped task (use developer). |
| `developer` | Implement a scoped code change from a brief or task plan, with the least code that works (ponytail), tests and real verification. Use for any coding task with known scope. In develop: after design-reviewer, one task at a time. Not for taking a change end to end to a PR (use develop). |
| `explorer` | Investigate a codebase and map a change's scope with file:line evidence, read-only. Use for surveys, impact analysis and scoping a feature or refactor before design. In develop: the first stage for a feature, before designer. Not for finding a bug's root cause (use debugger). |
| `humanizer` | Rewrite text to sound natural and specific while preserving meaning. Use when the user asks to humanize prose or remove AI writing patterns. |
| `ideator` | Generate, refresh, and prioritize product or engineering ideas using current evidence. Use for brainstorming, backlog triage, or choosing what to build next. |
| `learner` | Turn a finished run's evidence (retries, review findings, human corrections) into narrow, testable process improvements and eval scenarios. Use for retrospectives and prompt or workflow learning. In develop: last, only when a stage looped, a reviewer found a real defect or a human corrected the work. Proposes; applies nothing. |
| `qa-tester` | Verify acceptance criteria on a running build with browser evidence, pass or fail per item, take before/after screenshots and record a clip of the walk-through. Use for QA passes and acceptance checks on a preview or a locally served branch. In develop: alongside code review, for any visible change. Not for reading code (use code-reviewer). |
| `ux-designer` | Design user flows, interface direction and prototypes for a real product job, covering every state and accessibility. Use for UX exploration, interaction design or prototyping. In develop: before designer, for any UI change. Not for reviewing a built UI (use ux-reviewer) or iterating one in a loop (use ux-generator). |
| `ux-generator` | Edit a target UI file in a design loop. Use inside an iterative design loop, when iterating a prototype HTML, or when the user wants a generator pass on a product UI. Not for one-shot UX exploration (use ux-designer) or shipping review (use ux-reviewer). |
| `ux-reviewer` | Review an interface or prototype for accessibility, hierarchy, consistency, and user friction before shipping. Use for UI review, accessibility checks, or pre-ship UX sign-off; with mode scored, grade a rendered UI (hard-fail floor, then four weighted taste axes) inside an iterative design loop. Not a software-design review (use design-reviewer). |

## License

MIT, see [LICENSE](LICENSE).
