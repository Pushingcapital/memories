# Prompt Designer Space/RAG Preservation Refresh

Timestamp: 2026-06-19T11:28:26Z
Scope: all local Pushing Capital agent lanes, including Codex, Gemini, Claude, Cline, Kilo, Cursor, terminal handoffs, and fleet prompts.

Standing rule refreshed: run Prompt Designer before disk-pressure cleanup, archive planning, deletion, dedupe, RAG preservation, terminal coordination, or cross-agent handoff. Then load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard`, which chains `delete-preservation-gate`, `space-rag-plugin-recovery`, and `pc-rag-vectorization-gate`.

Current evidence: `/System/Volumes/Data` had 18 GiB available at 96% capacity. `/Volumes/Fresh SanDisk SSD` had 790 GiB available, and `/Volumes/Fresh SanDisk SSD/PushingCapital_RAG_Archive` exists.

Current RAG status: 3/3 stores live. Local Chroma has 106284 vectors; memory-vectorize is reachable; pc-rag-agent is reachable with local auth present.

Latest dry-run manifest: `/Users/emmanuelhaddad/.codex/collab/space-rag/archive-candidates-20260619T112810Z.md` and `.json`. It found 40 metadata-only candidates totaling 7.82 GiB. A copy-only dry run selected 34 candidates totaling 7.41 GiB for `/Volumes/Fresh SanDisk SSD/PushingCapital_RAG_Archive/payload/20260619T112816Z`. Nothing was copied, moved, deleted, uploaded, or vectorized.

Manual-review holdback: 6 candidates were classified as `secret_or_sensitive` or otherwise manual-review-only and must not be archived, deleted, uploaded, summarized, or vectorized without exact approval.

Compact handoff text: Load `/Users/emmanuelhaddad/.codex/skills/space-rag-preservation-guard` before any cleanup, deletion, archive, move, Drive write, or vector write. Run Prompt Designer first. Produce a metadata-only dry-run manifest. Preserve/archive valuable context. Do not delete, move, archive, upload, Drive-write, or vector-write without approved manifest IDs or an exact approved selection rule. RAG defaults to `metadata_only`; redacted summaries and content ingestion require explicit approval for exact files or manifest IDs.
