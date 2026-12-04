# Paper Template Contract Harvest

The paper intelligence work order now harvests template contracts from SSD schema JSON files, not only file metadata.

Updated script:

`scripts/create-paper-intelligence-work-order.mjs`

The script parses `*SCHEMA*.json` files under `/Volumes/Fresh SanDisk SSD/Artifacts-Checker/ORGANIZED/09_PUSHING_FORMS` into template contracts with:

- source pointer
- blank template pointer when a matching blank PDF is present
- form code
- bible code
- name
- direction
- lane
- BigQuery table
- packet codes
- custom e-sign requirement
- notary requirement
- disclosure
- field count
- required fields
- signature fields
- field descriptors
- coordinate status
- anchor status

Generated work order `paper-intelligence-20260615T2136Z` found 3,183 document-like SSD items and 81 template contracts. Those contracts include 381 required fields and 13 signature fields. It still did not hash files, extract raw private bodies, dispatch RunPod, or mutate originals.

The paper intelligence API now also exposes repo template contracts from `src/lib/pushing-forms/pkt-schemas.json` through `/api/agent-context/paper-intelligence`, including packet membership, required fields, optional fields, signature roles, and coordinate extraction status.

Regression tests were updated and passed:

`npx vitest run --config vitest.unit.config.ts src/lib/__tests__/paper-intelligence-route.test.ts src/lib/__tests__/paper-work-order-script.test.ts`

Focused eslint also passed on the paper intelligence route, work-order script, and tests.

Chrome connector status remains unavailable for this session because the extension bridge closes during setup; verification used source files, route invocation, generated work-order JSON, tests, and lint instead.
