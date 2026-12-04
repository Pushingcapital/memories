# Pushing Capital Forms, Documents, API Registry, and Semantic Memory Map

The site truth routes for forms/document automation are Cloudflare-routed under `https://www.pushingcap.com` and should not use direct Vercel URLs.

Core idea: `form + required_fields + evidence_documents + api_calls + trigger_events + registry_tables + output_artifacts = workflow_logic`.

Important routes and contracts:

- `/forms-catalog`: first-party forms catalog plus DMV and immigration form catalogs. Local source is `src/lib/forms-catalog.json`; SSD source is `/Volumes/Fresh SanDisk SSD/Artifacts-Checker/ORGANIZED/09_PUSHING_FORMS`.
- `/api/agent-context/forms`: RAG-facing forms and packet search.
- `/api/agent-context/forms-wiring`: RAG-facing forms/pages/API/webhook wiring map. It includes custom e-sign, registry fillout, SSD audit snapshot, packet rollups, and product lane required-field contracts.
- `/api/agent-context/form-descriptions`: read-only formula descriptions for first-party, DMV, and immigration forms. Supports `scope=starter|active|first_party|dmv|immigration|all`, `q`, `limit`, and `offset`.
- `/asset-studio/form-builder`: visual block builder. Signature block means Pushing Capital custom e-sign, not DocuSign; it routes through `/api/esign/send` and completes with `unlock:<packet_code>_signed`.
- `/asset-studio/forms/machines`: machine registry intake. Required fields come from `REGISTRY_FIELDS.machine`; Tailscale hostname and IP are network evidence/backfill fields. Terraform/Tailscale/Cloudflare discovery should backfill labels but the form itself does not mutate infra.
- `/api-registry`: route-driven API registry page. Toggle writes to `pc_operations.api_call_registry`; treat toggles as operator registry mutations. It now displays read-only product lane required-field contracts.
- `/documents`: Heavy Doc Croc staging. Documents must record source pointer, checksum, old parse status, inferred lane, required-field coverage, missing fields, evidence anchors, and audit decision: reparse, human review, or promote.
- `/semantic-memory`: BigQuery-backed semantic corpus viewer. It should preserve forms, Doc Croc, custom e-sign, API Registry, Tailscale machine labels, Terraform backfill surfaces, product lane required fields, triggers, and registry tables as linked searchable facts.

Product drawer lanes are lane contracts, not just nav links. Each product/service lane should expose required fields, evidence documents, trigger events, API routes, registry tables, and memory tags. These contracts live in `src/lib/lane-required-fields.ts`.

Custom e-sign is canonical. DocuSign wording in old catalog keys or routes is legacy/provider-specific and should be presented as `custom e-sign` on user-facing surfaces. Do not run legacy `/api/docusign/webhook` as the source of truth.

All extraction, form description, and semantic memory work must avoid printing secrets, raw private document bodies, bearer tokens, cookies, service keys, PSKs, or raw PII in logs/prompts/vectors.
