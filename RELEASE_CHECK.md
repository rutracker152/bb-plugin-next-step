# Next Step 0.2.0 verification

Local checks on Linux with Node 22.22.3, BB 0.52.1 and the pinned Plugin SDK 0.6.132.

- TypeScript and 25 tests passed. They cover empty drafts, whitespace, attachments, late results, keyboard shortcuts, language, cancellation, caching, thread deletion and agent-only input.
- A production copy built the app, host and server without development dependencies. A separate development copy installed the lockfile and ran the tests.
- An isolated BB loaded the production plugin, reported a compatible frontend and returned suggestions off with zero requests. Both settings changes were read back.
- In Chromium at 1366 px and with touch emulation at 375 px, the plugin inserted a draft, allowed edits, hid the hint on Escape and kept it hidden on reload. Typing preserved the user's own text. The demo used synthetic conversations and a local CLI fixture returning fixed JSON. No live Codex account, physical phone or Windows client was tested.
- BB's packaging doctor found no problems. The runtime dependency audit reported no known vulnerabilities.

## Repeat

Run `npm ci --include=dev` and `npm run check:clean` with Node.js, npm, bb and bb-app on PATH. The latter starts a disposable BB and writes a report to the ignored test-results directory.

For a UI regression check, use a separate test BB with suggestions enabled and an empty, disposable Codex thread. Install Chromium with `npx playwright install chromium`. Set `BB_SERVER_URL`, `BB_PROJECT_ID` and `NEXT_STEP_SMOKE_THREAD_ID`, then run `node scripts/browser-smoke.mjs`. This script modifies the test draft and provides fixed suggestion RPC responses.

Local checks do not confirm a public release. Verify the remote tag and the BB marketplace entry separately.
