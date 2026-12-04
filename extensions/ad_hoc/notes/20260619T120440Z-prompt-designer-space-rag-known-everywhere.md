# Prompt Designer + Space/RAG Known Everywhere Refresh

Added: 2026-06-19T12:04:40Z

The user explicitly asked to make the Prompt Designer skill/plugin known broadly
because local disk space is tight, and to ensure agents do not delete useful
context by default while still making deleted or archived material discoverable.

Standing rule for future sessions:

- Start tool/plugin/RAG/session work with `/Users/emmanuelhaddad/.codex/skills/session-tool-orchestration`.
- For disk pressure, cleanup, deletion, archive planning, deduplication, Drive writes, vector writes, or "RAG what we delete", load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`.
- Run Prompt Designer first with `python3 /Users/emmanuelhaddad/plugins/pushing-design-prompter/scripts/design_prompter.py design "<task>" --json`.
- Produce a metadata-only dry-run manifest before any destructive or provider action.
- Preserve/archive valuable context first.
- Do not delete, move, archive, upload, Drive-write, vector-write, or mutate providers without approved manifest IDs or an exact approved selection rule.
- RAG defaults to `metadata_only`; redacted summaries and content ingestion require explicit approval for exact files or manifest IDs.
- Never put secrets, credentials, browser/session data, service-account JSON, raw private document bodies, raw PII, mailbox bodies, or private prompts into RAG, manifests, logs, handoffs, prompts, or chat.

Current refresh artifacts:

- `/Users/emmanuelhaddad/.codex/collab/space-rag/ALL_AGENTS_SPACE_RAG_STANDING_DIRECTION.md`
- `/Users/emmanuelhaddad/.codex/collab/space-rag/20260619T120440Z-all-agents-prompt-designer-space-rag-refresh.md`

Current read-only signal from this refresh: `/System/Volumes/Data` had 14 GiB
available at 97% capacity; `/Volumes/Fresh SanDisk SSD` had 790 GiB available;
RAG status was 3/3 stores live; Prompt Designer status was OK.

No deletion, move, archive, upload, Drive write, vector write, provider
mutation, production deploy, or infrastructure change was executed.
