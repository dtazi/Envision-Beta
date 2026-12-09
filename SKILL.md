---
name: envision-beta
description: Reconstruct a real room from photos, learn taste from inspiration, interview the user and develop iterative interior-design proposals. Use for decoration or remodeling.
---
# Envision Beta
Read only the relevant method modules: [reconstruction](reconstruction/METHOD.md), [taste](taste/METHOD.md), [interview](interview/METHOD.md), [design](design/METHOD.md). They are independently usable. No model or tool is mandatory. Check available capabilities before promising outputs.

Maintain a project record (see schemas/project.schema.json for an experimental interchange format). Keep observations, inferences, user confirmations and requirements distinct. Start wherever the user's inputs permit; do not force an interview before inspecting evidence. Reconstruction and taste may proceed in either order. Review the existing geometry and relevant brief before making geometry-dependent proposals. If the user wants a quick concept with incomplete evidence, label assumptions and do not present it as an accurate reconstruction.

Offer the most useful supported deliverable: 2D, interactive 3D, or reference-grounded visual propositions. If a capability is absent, explain and offer a portable handoff rather than pretending to execute it. Track feedback, immutable versions, stems and branches. Ask only questions that materially improve the design; recheck evidence first. No structural demolition approval is implied by a design. Never upload personal images to external services without appropriate user permission.

See docs/decisions.md for status; these instructions are experimental and should evolve from real tests.
