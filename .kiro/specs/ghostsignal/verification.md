# GhostSignal — verification and acceptance matrix

> Living verification document for Kiroween 2026, category **Resurrection**. This document connects existing implementation to observable acceptance checks. It is not a fabricated Kiro chat or execution log.

| Behavior | Implementation | Reproducible evidence |
|---|---|---|
| Encode a pager message with Unicode | `src/codec.ts` | `tests/codec.test.mjs` round-trip test |
| Detect accidental payload corruption | GS1 payload / CRC32 in `src/codec.ts` | CRC known-vector and tamper tests |
| Preserve message identity during relay | `src/codec.ts` | Hop-count and ID test |
| Enforce expiry and message limits | `src/codec.ts` | Expired and oversized packet tests |
| Support camera/image and manual input | `src/scanner.ts`, `src/main.ts` | Real-device scanner must be tested separately |
| Offline-capable PWA | `sw.js`, manifest and bundled assets | Check HTTPS caching on an actual phone |
| Deploy and test | `.github/workflows/` | CI and GitHub Pages workflow runs |

## Verified automated checks
- `npm test` completed successfully in the packaging environment: **10 tests passed** (2026-12-03).
- The repository already includes a public HTTPS deployment through GitHub Pages; a separate live physical-device offline/camera check is still required.
- A Kiro IDE `Stop` hook is configured in `.kiro/hooks/verify-tests-on-stop.json` to run `npm test`. Its **configuration is not proof it has executed in Kiro**.

## Manual acceptance run for judges
1. Open https://idreamcatcher10-lgtm.github.io/ghostsignal/ while connected and allow assets to cache.
2. Fill the demo message, create a GS1 QR packet, and inspect the visible QR.
3. On a second device, scan the QR; if camera support fails, paste the packet manually.
4. Verify Inbox persistence, duplicate rejection and relay increments.
5. Test airplane mode only *after* the initial application cache has loaded. Never claim background mesh networking or encrypted messaging.

## Kiro attribution
The entrant reports using Kiro during development. The individual Kiro IDE / CLI sessions and their exact generated edits have not been independently reconstructed from these files. The specs, steering and hook are tangible project configuration, not substitutes for truthful attribution. If available, link genuine Kiro transcripts, commits or screenshots when completing the submission.
