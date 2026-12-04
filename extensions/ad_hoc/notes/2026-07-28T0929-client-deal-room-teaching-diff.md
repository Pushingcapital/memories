# Client Deal Room teaching diff

The teachable Shortcut plugin is now version `0.2.1`.

Persist this structural refinement:

- `diff-teaching` verifies the proposal hash and compares the lesson against an in-memory registry copy.
- Its decisions are `ALREADY_SATISFIED`, `PATCH_READY_FOR_OWNER_REVIEW`, or `BLOCK`.
- It emits deterministic JSON-pointer references and before/after registry hashes but never writes the registry.
- `LESSON-20260728-001` teaches `p` as the short key for Shortcut `101`'s `prompt` field. The current registry already satisfies that rule, so no patch is required.
- Owner ratification, teaching approval receipts, registry writes, Shortcut execution, Sites changes, Sheet writes, NotebookLM writes, Memory writes, vector writes, AirDrop, and remote dispatch remain separate decisions.
