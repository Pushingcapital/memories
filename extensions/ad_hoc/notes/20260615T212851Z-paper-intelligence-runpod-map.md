# Paper Intelligence Route and RunPod Work Order

The paper/title/DMV intelligence map is now represented by the read-only site route `/api/agent-context/paper-intelligence`, owned by `src/app/api/agent-context/paper-intelligence/route.ts`.

That route ties `/asset-studio/paper` to:

- `/api/agent-context/form-descriptions?scope=paper`
- `/api/forms/prefill`
- `/api/forms/generate`
- `/api/esign/send`
- `/esign/sign/[token]`
- `/api/doc-croc/extract`
- `/api/documents`
- `/api/triggers/fire`
- `/api/agent-context/forms-wiring`

The route exposes the canonical formula:

`form + required_fields + evidence_documents + api_calls + trigger_events + registry_tables + output_artifacts = workflow_logic`

Verified local counts for the full paper scope: 2,460 paper workflows, including 27 first-party paper/legal/vehicle forms and 2,433 DMV forms. The full logical form universe is 2,552 descriptions.

The route also maps 10 Doc Croc paper lanes and 9 packet definitions, and includes a plan-only RunPod section for OCR/PDF coordinate extraction, signature-anchor detection, schema discovery, and RAG chunking.

The metadata-only work order generator is `scripts/create-paper-intelligence-work-order.mjs`, exposed through `npm run operator:paper:work-order`. It writes propose-only work orders under `/Users/emmanuelhaddad/.codex/collab/paper-intelligence-work-orders`.

Generated work order `paper-intelligence-20260615T2126Z` found 3,183 document-like SSD corpus items under `/Volumes/Fresh SanDisk SSD/Artifacts-Checker/ORGANIZED/09_PUSHING_FORMS`: 2,667 `pdf-office` lane items and 516 `text-code-log-json-csv-md` lane items. It did not hash files, did not extract raw bodies, did not dispatch RunPod, and did not mutate originals.

Chrome connector status for this session: the Chrome extension bridge was unavailable, so verification used Cloudflare route probes, local route source, local RAG harness output, and direct API route invocation instead. The Pushing Capital RAG app connector surfaced but required reauthentication before search/use.
