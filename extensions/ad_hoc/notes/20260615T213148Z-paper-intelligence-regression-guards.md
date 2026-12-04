# Paper Intelligence Regression Guards

The paper intelligence map now has focused regression tests in `pushingcap-web-v2`:

- `src/lib/__tests__/paper-intelligence-route.test.ts`
- `src/lib/__tests__/paper-work-order-script.test.ts`

Verified command:

`npx vitest run --config vitest.unit.config.ts src/lib/__tests__/paper-intelligence-route.test.ts src/lib/__tests__/paper-work-order-script.test.ts`

Result: 2 test files passed, 3 tests passed.

The route test protects `/api/agent-context/paper-intelligence` so it keeps the canonical formula, `/asset-studio/paper` source truth, custom e-sign routes, Doc Croc paper lanes, RunPod `propose_only` gate, read-only source posture, and no raw secret/body strings.

The script test protects `scripts/create-paper-intelligence-work-order.mjs` so generated work orders remain metadata-only, source-read-only, mutation `propose_only`, body-text-redacted, and not a RunPod dispatch.

Focused eslint also passed on the paper intelligence route, paper page, form description route, forms wiring route, workflow description library, work-order script, and both tests.
