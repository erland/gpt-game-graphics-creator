# Status — 2026-12-27

**Package readiness: verified locally; production/host parity: NO-GO.** Project 1.3.0, canonical engine 1.7.1.

- Six peer runtime distributions plus source ZIP, including new Claude Plugin with generated start Skill.
- Canonical core, two Skills, knowledge, domain contracts and test evidence preserved.
- G01, G02, G11, G12 and G16 have scoped user-supplied ChatGPT acceptance evidence for **1.2.1** only. See `docs/evidence/ACCEPTANCE-G01-G02-G11-G12-G16-1.2.1.md`.
- G03–G10 and G13–G15 host execution remains outstanding; synthetic fixture checks are not functional acceptance.
- Actual image generation/editing, binary export, host compatibility and Claude start invocation have not been independently verified in 1.3.0.
- CI on GitHub still needs to run for the migration branch. No release published.

Next: execute the remaining functional cases and verify Claude Plugin in target hosts; see `docs/REMAINING-G03-G15-TEST-PLAN.md`.
