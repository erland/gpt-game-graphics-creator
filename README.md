# Game Graphics Creator

Game Graphics Creator specifies, creates, validates and revises technically usable graphics for 2D and isometric games.

## Current release candidate

- Project version: **1.3.0** (next release after v1.2.2); canonical GPT Byggaren engine: **1.7.1**.
- Six enabled peer distributions: ChatGPT Chat, Claude Projects, Claude Skills, Claude Plugin, OpenCode, and OpenAI Plugin. The full source ZIP is separate.
- Canonical behavior: `canonical/core.md` and the two Skills `graphics-creation` and `asset-production`. Original Builder materials and 13 permanent Knowledge files are retained.
- Package-level verification is not host or production acceptance. See [STATUS.md](STATUS.md).

## Build and validate

The original 1.7.1 distribution engine is vendored in `scripts/` and `templates/` to preserve the established offline CI/release workflow.

```bash
python -m pip install PyYAML Pillow jsonschema
python scripts/build_distributions.py --project-root . --version "$(cat VERSION)"
python scripts/validate_distributions.py --project-root .
python scripts/validate_generated_delivery.py --project-root . --version "$(cat VERSION)" --require-current-targets
```

Release tags supply the artifact version. CI builds exactly seven ZIPs and attaches them to explicitly published releases (or an existing release selected with workflow_dispatch). It does not certify production readiness.

## Claude Plugin

Install the `game-graphics-creator-claude-plugin-<version>.zip` in a compatible Claude host. Invoke `/game-graphics-creator:start` to route to the relevant Skill, or directly invoke `/game-graphics-creator:graphics-creation` or `/game-graphics-creator:asset-production`. Actual host capabilities and routing must be tested; do not assume native image generation is available.

## Repository

- `gpt-project.yaml`: authoritative runtime/build contract.
- `canonical/`, `knowledge/`: behavior and references.
- `contract/`, `fixtures/`, `tests/`: schemas, examples and regression evidence.
- `builder/`, `assistant/instructions.md`: historical original instructions, preserved for traceability; Custom GPT no longer built.
- `docs/`: development plan, verification and historical evidence.
- `runtime-distribution-registry.yaml`, `gpt-builder-1.5-contract.yaml`, `migration-status-1.5.yaml` and their validators are historical 1.5 evidence, not the current runtime authority.

See [migration report](docs/migration-gpt-byggaren-1.7.1.md) and [release checklist](docs/RELEASE-CHECKLIST.md).
