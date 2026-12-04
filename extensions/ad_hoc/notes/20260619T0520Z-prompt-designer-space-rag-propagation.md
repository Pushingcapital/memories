# Prompt Designer + Space/RAG Propagation

The user explicitly asked to make the Prompt Designer plugin/skill known
everywhere and to ensure future agents do not delete useful data while trying to
free space. Future cleanup, deletion, archive, dedupe, disk-pressure, or "RAG
what we delete" tasks should:

- Load `/Users/emmanuelhaddad/.codex/skills/session-tool-orchestration` for
  read-only tool/RAG/session discovery.
- Run Prompt Designer first with
  `python3 /Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py design "<task>" --json`.
- Load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`,
  then follow `delete-preservation-gate`, `space-rag-plugin-recovery`, and
  `pc-rag-vectorization-gate`.
- Produce a metadata-only dry-run manifest before any destructive action.
- Preserve/archive valuable context first.
- Default to `rag_action: metadata_only`.
- Require explicit approved manifest IDs or an exact approved selection rule
  before delete, move, archive, upload, Drive write, vector write, provider
  mutation, production deploy, or infrastructure change.
- Never put secrets, credentials, browser/session data, service-account JSON,
  private document bodies, raw PII, mailbox bodies, or private prompts into RAG,
  manifests, logs, handoffs, memory, or chat.

Current durable propagation points include `/Users/emmanuelhaddad/AGENTS.md`,
`/Users/emmanuelhaddad/.codex/AGENTS.md`,
`/Users/emmanuelhaddad/.config/pushingcapital/AGENTS.md`,
`/Users/emmanuelhaddad/GEMINI.md`, `/Users/emmanuelhaddad/.gemini/GEMINI.md`,
`/Users/emmanuelhaddad/.cline/AGENTS.md`,
`/Users/emmanuelhaddad/.kilo/AGENTS.md`,
`/Users/emmanuelhaddad/.cursorrules`, and
`/Users/emmanuelhaddad/.codex/collab/space-rag/ALL_AGENTS_SPACE_RAG_STANDING_DIRECTION.md`.
