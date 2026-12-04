# Client Deal Room teaching ledger

- `pushing-client-deal-room-shortcuts` version `0.5.0` adds a read-only `teaching-ledger`, a brain-federated `teaching-audit`, and teaching approval verification.
- The ledger returns structural lesson and approval IDs, hashes, scopes, diff states, counts, custody checks, and brain audit state. It deliberately returns no raw lesson bodies.
- The current ledger verifies two append-only mode-`0600` proposals with no invalid records or orphan approvals. `LESSON-20260728-001` is already satisfied; `LESSON-20260728-002` is patch-ready but still awaiting owner approval.
- Teaching authority and execution authority are separate. A structural lesson may move to owner review while the 15-brain execution audit remains `BLOCK_EXECUTION`.
- Verification passed 24 plugin tests. No registry, Sheet, Sites, NotebookLM, memory-vector, Shortcut, device, message, or production mutation was performed by the ledger or audit.
