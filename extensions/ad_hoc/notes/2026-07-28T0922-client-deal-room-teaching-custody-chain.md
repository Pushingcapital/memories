# Client Deal Room teaching custody chain

The owner asked for the Client Deal Room Shortcut plugin and skill to be teachable and remembered.

Persist this structural rule:

- Plugin `pushing-client-deal-room-shortcuts` version `0.2.0` uses `pc.shortcut.teaching.v1`.
- Validation is read-only and returns a lesson hash.
- `propose-teaching --write-proposal` creates an append-only, mode-`0600` `LESSON-*` proposal.
- `approve-teaching` requires a fresh teaching-only `TAPR-*` ID plus explicit owner confirmation and creates a receipt bound to the lesson and proposal hashes.
- A proposal or `TAPR-*` receipt does not edit the registry or skill and never authorizes Shortcut execution.
- Patch preparation, patch review, patch application, preview verification, Sheet writes, Sites changes, NotebookLM writes, Memory writes, vector writes, AirDrop, and remote dispatch remain separate lifecycle states and approvals.
- Store structural rules and source pointers only. Do not store private example bodies, credentials, tokens, device session material, or raw client data.
