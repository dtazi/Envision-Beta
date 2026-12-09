# Decisions and open questions
## Agreed with owner
- Separate repository and conversational skill, distinct from Envision app.
- Reuse reconstruction and mood-board research, not rigid application flow.
- No default model/provider/platform chosen; deliberately unassigned. Remain flexible as capabilities change.
- Support photos, Pinterest inspiration, requirements interview, wall retention/removal questions and visual propositions including 3D where feasible.
## Proposed starting defaults (reversible, not owner-approved architecture)
- One room first, with neighboring context as needed.
- Four independently usable method modules and a thin orchestrator.
- JSON as a lightweight experimental exchange format, not a mandated storage layer.
- A separate current-state plan and proposed variants; artifact-style workspace if supported.
- No mandatory backend or external image engine.
## Open
1. How much interaction should the reconstruction require before a first usable sketch?
2. How much contrast testing is desirable for Pinterest vs direct interview?
3. What exact outputs should count as a successful first room session?
4. How should users save/resume and share projects across hosts?
5. Which tools and formats perform best in real experiments?
6. When should multi-room and demolition workflows be enabled?
Resolve by small tests and user feedback rather than choosing a stack prematurely.
