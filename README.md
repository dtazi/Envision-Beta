# Envision Beta

A conversational interior-design skill: understand a real room from photos, learn a person's taste from inspiration (including Pinterest), interview them about their needs and constraints, and develop visual design propositions iteratively.

**Status:** experimental foundation; not a validated or install-ready product. Separate from [Envision](https://github.com/dtazi/envision), whose research and methods we reuse without inheriting its app infrastructure.

## Principles

- Model, tool, platform and rendering engine deliberately unassigned. Choose capabilities per experiment, not by architectural commitment.
- Conversational and adaptable; evidence and validation are rigorous even when the order of conversation is not.
- Start with one room; allow adjacent spaces or larger scope when useful without pretending to solve whole-home assembly.
- Keep the observed existing room distinct from proposed changes. Never mistake a plausible image for accurate geometry.
- Preferences are evidence-backed hypotheses until confirmed; a liked image is not a list of requirements.
- Preserve alternative designs as stems and branches; users can lock features and revise others.
- Portable project data; no mandatory backend, account system, catalog, or image-generation service.

## Initial work

See [SKILL.md](SKILL.md) for orchestration, [decisions](docs/decisions.md) for agreed and open questions, and [source map](docs/source-map.md) for the original Envision research. The four method modules are reconstruction, taste, interview and design. Start with small experiments, evaluate against real rooms and feedback, and revise the method before investing in implementation.

No actual user photos, private mood boards, credentials, or project-specific outputs belong in this repository by default.
