# Release checklist — 1.7.1

- [ ] Review source, canonical behavior, Knowledge and contracts.
- [ ] Confirm VERSION and proposed release tag; CI uses tag version on release.
- [ ] Run source lint, acceptance contract and remaining fixture checks.
- [ ] Build all six peers and source ZIP; validate distribution contents and generated delivery, exact filenames and SHA-256 integrity.
- [ ] Review historical acceptance evidence separately from current host testing.
- [ ] Execute G03–G10 and G13–G15 plus current-version regressions; test image generation, file processing, and Claude start routing in actual hosts.
- [ ] Review visual quality and external engine/device integration as applicable.
- [ ] Explicitly approve publication; a successful CI package build does not imply production readiness.
