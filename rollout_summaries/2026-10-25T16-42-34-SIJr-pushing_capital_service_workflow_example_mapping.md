thread_id: 01a173f1-45aa-7b43-a3f9-b3f12787a2c1
updated_at: 2026-11-04T04:49:19+00:00
rollout_path: /Users/emmanuelhaddad/.codex/sessions/2026/10/25/rollout-2026-10-25T09-42-34-01a173f1-45aa-7b43-a3f9-b3f12787a2c1.jsonl
cwd: /Users/emmanuelhaddad

# Mapped Pushing Capital services and workflows to internal and public examples

Rollout context: The user requested a read-only review of the Pushing Capital services/staged-workflows FigJam board, asking for examples for every service and workflow. No board edits, source ingestion, remote execution, customer assignments, or provider mutations were allowed.

## Task 1: Research and map service/workflow examples

Outcome: success

Preference signals:
- The user’s request explicitly required research without edits or mutations; future similar work should default to read-only inspection and clearly separate research from implementation.

Key steps:
- Created Figma session `c5fb666a-69cd-4bb6-8c22-59b7314c55dc` for file `TnTN9I2yxEMhqBH5xBroXm`.
- Read the FigJam board via `figma_get_figjam`, identifying 134 service plays, 21 lender references, 20 program workflows, 27 automotive modules, and a nine-stage lifecycle.
- Verified the internal web source: `src/lib/sku-plays-manifest.json` contains 155 entries, and all 155 corresponding Markdown playbooks exist under `src/content/sku-plays`.
- Verified live routes on `https://www.pushingcap.com/playbooks`; the directory returned HTTP 200 and 155 distinct playbook links. Sample routes A-001, D-001, and C-005 each returned HTTP 200.
- Produced `/Users/emmanuelhaddad/Documents/Codex/2026-10-28/figma-service-examples/EXAMPLE_GUIDE.md`, mapping all 155 entries, 20 workflows, 27 modules, nine lifecycle stages, and 41 public references.
- Public examples included California DMV, BAR Write It Right, NHTSA vPIC/recalls, Tesla repair procedures, FMCSA SAFER, eCFR freight fields, CFPB, Fannie Mae, HUD, VA, USDA, SBA, IRS, California SOS/DLSE, H5P, Retool, Cloudflare Workflows/Vectorize/observability, Google Document AI, and Backstage.

Failures and how to do differently:
- A broad Figma read exceeded the output budget (`Read exceeds output budget`); narrow reads to compact headings/previews and selected node IDs.
- An initial `rg` command referenced nonexistent `knowledge` directories. Use existing paths such as `pushing-platform/projects/pushingcap-web-v2/src/content/sku-plays`, `src/lib/sku-plays-manifest.json`, and `src/lib/forms-catalog.json`.
- Public examples were category-level references, not proof of installed or operational integrations. Preserve this distinction in future reports.

Reusable knowledge:
- Internal source of truth for service playbooks: `/Users/emmanuelhaddad/pushing-platform/projects/pushingcap-web-v2/src/content/sku-plays`.
- Manifest: `/Users/emmanuelhaddad/pushing-platform/projects/pushingcap-web-v2/src/lib/sku-plays-manifest.json`; it has 155 plays across 12 lanes.
- Forms catalog: `/Users/emmanuelhaddad/pushing-platform/projects/pushingcap-web-v2/src/lib/forms-catalog.json`; 84 form records, 9 packets, 50 DMV states, and 70 schemas were observed.
- Board anchors: parts quoting walkthrough `149:410`, finance evidence walkthrough `146:407`, automotive objects/forms `89:215`, finance objects/forms `89:222`, shared services/money `89:229`, workflows `13:138`, modules `13:142`.
- Three verified live examples: `/playbooks/A-001`, `/playbooks/D-001`, `/playbooks/C-005`.
- Important coverage limits: no universal lender packet was established for every specialty product; ACORD requires login/licensing; several specialist vehicle templates remain gaps; the board’s historical DMV crosswalk includes labels that should be checked against current DMV sources.

References:
- [1] Figma file key `TnTN9I2yxEMhqBH5xBroXm`; session `c5fb666a-69cd-4bb6-8c22-59b7314c55dc`.
- [2] Artifact: `/Users/emmanuelhaddad/Documents/Codex/2026-10-28/figma-service-examples/EXAMPLE_GUIDE.md`.
- [3] Internal manifest and content paths above; validation reported `manifest_entries=155`, `all_markdown_paths_exist=true`.
- [4] Live validation: `https://www.pushingcap.com/playbooks` returned HTTP 200 with 155 distinct links; A-001, D-001, and C-005 also returned HTTP 200.
