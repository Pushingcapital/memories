# Delete preservation gate

The user asked to make cleanup guidance persistent and visible to future agents: when disk space is tight, do not delete valuable data by default. Use the local skill `/Users/emmanuelhaddad/.codex/skills/delete-preservation-gate` before cleanup, pruning, deduplication, archive moves, or deletion.

Operational rule: preserve first, delete last. Build a metadata-only manifest before destructive action, classify candidates, archive or otherwise preserve valuable context, and only delete selected IDs after explicit approval. Treat completed data, queue outputs, notebooks, source documents, session histories, datasets, generated artifacts, and ambiguous files as preserve/block by default.

RAG rule: make metadata and redacted approved summaries discoverable, not raw private document bodies. Never put secrets, tokens, service-account JSON, cookies, private keys, `.env*`, raw PII, raw mailbox contents, or private prompt bodies into RAG, shared manifests, logs, prompts, or chat. Vector writes and content ingestion remain approval-gated.
