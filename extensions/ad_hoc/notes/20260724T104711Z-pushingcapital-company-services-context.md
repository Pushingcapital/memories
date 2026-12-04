# Memory update: Pushing Capital company and service context

Requested by the user on 2026-07-24. Add this as sanitized durable context;
do not ingest the linked raw Claude export or private artifact bodies.

## Company doctrine

Pushing Capital is a technology company first and a software platform second.
It is the intelligence and execution layer for complex automotive, financial,
and business-capital workflows. It keeps verified records, requirements,
approvals, routing decisions, and downstream work attached to one traceable
operating record.

The operating loop is:

1. verify source data;
2. map requirements;
3. orchestrate execution;
4. preserve the audit trail.

Forms are governed workflows carrying evidence, formulas, SLAs, required
fields, signature roles, compliance gates, and completion rules. A rendered or
ready artifact is not proof of sent, booked, filed, signed, funded, or accepted.

## Public operating lanes

- Financial Data Orchestration: financial records, credit, income/capacity,
  accounting, program mapping, lender routing, and funding handoffs.
- Automotive Transaction Infrastructure: vehicle records, appraisals,
  inspections, repair/condition, parts, title/lien, DMV, transport/logistics,
  sales, and delivery.
- Business Capital Readiness: entity/ownership, formation, banking, diligence,
  operating records, compliance, and institutional readiness.

## Platform capability families

Compute & Intelligence; Decision & Execution; Financial; Sales & Deals;
Identity & Security; Legal & Compliance; Transport & Logistics; Communication
& Outreach; Media & Documents; Human & Behavioral.

Major surfaces include P, workflows, pipelines, tasks, tickets, automations,
contacts, finance, credit strategy, forms, Doc Croc, DMV, documents,
inspections, parts, transport, business foundation, sales/CRM, client portals,
PushingSecurity, memory/data, userOne, and Deal Architect.

## Truth and production boundaries

Production truth routes through `https://www.pushingcap.com` and the Cloudflare
sovereign conductor; direct `*.vercel.app` URLs are not production truth.
Keep local code, browser state, production, GitHub, data rows, provider
permissions, human authentication, archived Claude artifacts, and memory as
separate truth planes. Treat archived artifacts and memory as routing evidence,
not proof of current deployment or completion.

## 2026-07-24 Claude capture

One currently visible authenticated Claude Max account was exported through the
official Claude Desktop data-export flow. The verified local vault contains the
raw export, a checksum, 42 previously local artifacts, and 535 reconstructed
artifact files. Five reconstructions retain complete raw operation history but
have patches that cannot be replayed exactly; do not call those exact.

Private vault:
`/Users/emmanuelhaddad/Documents/Codex/2026-07-24/record-and-replay-plugin-record-and-3/outputs/claude-artifact-vault`

Reusable local plugin:
`/Users/emmanuelhaddad/plugins/pushingcapital-knowledge-capture`

The plugin provides `claude-account-artifact-custodian` and
`pushingcapital-service-router`. It contains sanitized doctrine, schemas,
scripts, and source pointers only; it does not contain raw conversations,
credentials, cookies, session data, or client documents.
