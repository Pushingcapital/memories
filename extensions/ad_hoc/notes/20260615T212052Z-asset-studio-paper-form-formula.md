# Asset Studio Paper Form Formula

The canonical form-workflow formula for Pushing Capital is:

`form + required_fields + evidence_documents + api_calls + trigger_events + registry_tables + output_artifacts = workflow_logic`

Use `/asset-studio/paper` as the title, DMV, legal, vehicle, packet, and paper-workflow operating surface. The route is gated in production, but the local source is `src/app/asset-studio/paper/page.tsx` and it is backed by `src/lib/forms-catalog.json`, `src/lib/pushing-forms/pkt-schemas.json`, and the SSD form corpus under `/Volumes/Fresh SanDisk SSD/Artifacts-Checker/ORGANIZED/09_PUSHING_FORMS`.

The RAG/API entry point for describing every paper form is `/api/agent-context/form-descriptions?scope=paper`. It should be used before custom e-sign, Doc Croc parse promotion, filing, or registry writes. The conversation process is elimination-based: start broad with all paper forms, then narrow by packet, state, form id, SKU, lane, evidence document, trigger, required field, or source pointer.

Priority order: first describe and validate forms already used by packets and high-use lanes; then expand through DMV title, registration, driver-license, vehicle, legal, notary, and signature-required forms; then preserve the rest as catalog descriptions until a product lane needs them.

Custom e-sign is canonical. Old DocuSign labels are legacy/provider-specific and should normalize to `/api/esign/send`, `/esign/sign/[token]`, and `unlock:<packet_code>_signed`.

No secrets, raw private document bodies, bearer tokens, cookies, service keys, PSKs, or raw PII should be stored in prompts, logs, vectors, or shared RAG bundles.
