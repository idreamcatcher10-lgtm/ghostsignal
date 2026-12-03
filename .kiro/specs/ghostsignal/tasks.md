# GhostSignal implementation tasks — Kiro development backlog

**Note:** Checked items mean functionality exists in the source. The entrant reports using Kiro alongside other tools; this checklist alone does not attribute any individual task to a particular tool.

- [x] Create original responsive UI with compose/inbox/receive/guide views
- [x] Implement GS1 wire protocol, checksum and validation
- [x] Implement local QR encoder and PNG export
- [x] Implement indexed local storage and deduplication
- [x] Implement relay flow, max hops and expiry
- [x] Add native browser camera scan where available and manual import fallback
- [x] Add basic PWA service worker + install manifest
- [x] Add protocol unit tests and README
- [ ] **Kiro task:** Open this repo in Kiro and use actual specs/steering to review the architecture
- [ ] **Kiro task:** Choose a substantive improvement (e.g. broader offline scanning support) and have Kiro implement/test it
- [x] **Hook configuration:** Commit the Kiro `Stop` hook running `npm test` in `.kiro/hooks/verify-tests-on-stop.json` (configured; trigger execution in Kiro has not been separately verified).
- [ ] **Kiro task:** Use Kiro-driven test or PBT scenario; record prompts, results and diffs
- [ ] **Kiro task:** Test camera QR import and offline PWA on 2–3 physical phones
- [ ] **Submission:** Publish to GitHub, deploy HTTPS, record under-3-minute YouTube video, complete Devpost accurately
