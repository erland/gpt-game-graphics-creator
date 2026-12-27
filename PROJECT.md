# Game Graphics Creator — project model

Version 1.3.0, GPT Byggaren 1.7.1. GitHub is the delivery workflow.

- Shared behavior: `canonical/core.md`; Skill-specific behavior: `canonical/skills/*/behavior.md`; assembly: `canonical/assembly.json`.
- `gpt-project.yaml` declares six peer targets with runtime target contract 2.
- Knowledge, schemas, fixtures and tests define the graphics/asset contract; original Builder and assistant instructions are preserved.
- The original vendored GPT Byggaren engine produces the packages. No separate project runtime engine: Python scripts are build, validation or test infrastructure rather than mandatory assistant tools.
- Critical image generation, exact file processing and persistent delivery are host-dependent. Claude Plugin is structurally verified only; Custom GPT remains historical.
- Authoritative status: `project-status.yaml` and `STATUS.md`.
