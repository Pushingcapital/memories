# Space/RAG Preservation Known Everywhere

User requested that Prompt Designer and the preserve-first Space/RAG cleanup
rule be made broadly visible to Pushing Capital agents while disk space is
tight.

Standing rule:

- Run Prompt Designer before substantial cleanup, RAG, terminal coordination,
  Cloudflare/site truth, or cross-agent handoff work.
- Load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard` for
  disk pressure, cleanup, deletion, archive planning, deduplication, moving
  files, Drive writes, vector writes, or "RAG what we delete."
- Produce metadata-only dry-run manifests first.
- Preserve/archive valuable context before deletion.
- RAG defaults to `metadata_only`; summaries/content ingestion require explicit
  approval for exact files or manifest IDs.
- Do not delete, move, archive, upload, Drive-write, vector-write, or mutate
  providers without approved manifest IDs or an exact approved selection rule.
- Do not put secrets, credentials, browser/session data, service-account JSON,
  raw private document bodies, raw PII, mailbox bodies, or private prompts into
  RAG, manifests, logs, handoffs, memory, or chat.

Propagation updated:

- `/Users/emmanuelhaddad/AGENTS.md`
- `/Users/emmanuelhaddad/.codex/AGENTS.md`
- `/Users/emmanuelhaddad/.config/pushingcapital/AGENTS.md`
- `/Users/emmanuelhaddad/.codex/collab/space-rag/ALL_AGENTS_SPACE_RAG_STANDING_DIRECTION.md`
- local `codex-collab` constraint bus

Tooling hardened:

- `/Users/emmanuelhaddad/.codex/skills/space-rag-plugin-recovery/scripts/inventory_archive_candidates.py`
  now emits manifest-contract fields and redacts sensitive filename/path hints
  in the shareable manifest.
- `/Users/emmanuelhaddad/.codex/skills/space-rag-plugin-recovery/scripts/archive_from_manifest.py`
  blocks archive execution for redacted source entries and requires manual
  review.
