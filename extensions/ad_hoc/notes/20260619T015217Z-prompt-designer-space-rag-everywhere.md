# Prompt Designer + Space/RAG Guard Everywhere

The user asked to make Prompt Designer and the preserve-first cleanup/RAG rule known everywhere because local disk space is tight. Treat this as a standing agent rule: for cleanup, deletion, pruning, dedupe, archive planning, disk pressure, or "RAG what we delete," run Prompt Designer first, then load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`.

Default to a metadata-only dry-run manifest. Preserve or archive valuable context before any destructive action. `rag_action` defaults to `metadata_only`; redacted summaries or full content ingestion require explicit approval for exact files or manifest IDs. No delete, move, archive, upload, Drive write, vector write, provider mutation, production deploy, or infrastructure change may run without approved manifest IDs or an exact approved selection rule.

Do not put secrets, credentials, browser/session data, service-account JSON, raw private document bodies, raw PII, mailbox bodies, or private prompts into RAG, manifests, logs, handoffs, or chat.
