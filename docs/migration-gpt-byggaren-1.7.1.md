# Migration to GPT Byggaren 1.7.1 — 2026-12-27

- Base: main commit `27e2098666cf08f7cca3bc155012c3f4910b31d2`; latest existing tag v1.2.2. The outdated source VERSION 1.0.0-rc2 is synchronized to proposed 1.3.0 for the new distribution.
- Original safe copy migration and self-test used; six-target contract upgraded and original engine installed.
- Existing modular Skill sources (graphics creation and asset production), knowledge, user-provided test evidence and legacy instructions unchanged.
- Claude Plugin adds a generated `start` router only in that distribution. All distribution IDs and filenames use `game-graphics-creator` without `gpt-`.
- Python candidates are maintainer/build/test scripts (including PNG fixture verification), not declared assistant runtime tools; no separate project engine activated.
- Current README, PROJECT, STATUS, plan, release notes/checklist and CI reconciled. Older migration documents, registry and validators are historical evidence; kept to avoid breaking specialized checks. No domain code deleted. Exact output validation uses the installed canonical delivery validator and explicit seven-archive guard.
- Structural build, fixtures, and source lint are not host acceptance. CI, visual approval, Claude installation/routing, remaining host cases and current-version functional parity still require verification. No release published.
