# Memory update request: JAG Sheet access and range gate

Action: add durable operating context
Observed: 2026-07-28
Scope: Pushing Memory, Google Sheets, Shortcuts operator, JAG automation

## Verified current state

- Pushing Memory project `appgprj_6a63456b8d0c8191a75867fc42d083ba` resolves to the active `https://memory.pushingcap.com` Site.
- Google Sheet `1D1mcSGwLCBRJdfi8Olu3mMNUQad16mvzLEGetgtYJqA` contains the `Shortcut Details API` tab with sheet ID `2026072858`.
- The named JAG service account has verified edit capability on the Sheet.
- The MacBook runner at `/Users/Charles/charles-agent/shortcuts/pushing_jag_automation.py` targets `Shortcut Details API!A1:D5` with a 5-by-4 replacement payload.
- `Shortcut Details API!A1:D5` is already populated with the tab title, description, and summary data; the field table begins at row 6. Re-firing the runner against the current range would overwrite existing structure.
- The Sheet content remained unchanged during the access handoff, and the JAG runner was not executed.
- A current read-only Shortcuts inventory found no Apple Shortcut named for JAG. Existing Pushing Memory and Memory Bench shortcuts remain separate operator surfaces and were not run.
- Current Association Intelligence and Golden Record reads did not verify a stable customer/situation binding for the JAG payload. Keep execution blocked until the runner is retargeted and the binding is verified.

## Safe routing

- Treat the Drive permission, Sheet contents, MacBook runner, Apple Shortcuts estate, Pushing Memory Site, and customer association as separate truth planes.
- Preserve only metadata, states, hashes, and source pointers in memory.
- Never store client message bodies, raw Sheet values, Shortcut parameter payloads, credentials, tokens, account data, or service-account key material in memory, RAG, NotebookLM, or shared logs.
- Do not claim the JAG automation ran merely because the service account can edit the Sheet.

## Source pointers

- `https://memory.pushingcap.com`
- `https://docs.google.com/spreadsheets/d/1D1mcSGwLCBRJdfi8Olu3mMNUQad16mvzLEGetgtYJqA`
- `/Users/Charles/charles-agent/shortcuts/pushing_jag_automation.py`
- `/Users/emmanuelhaddad/.codex/collab/shortcuts-operator/jag-memory-capture-20260728T2225Z/inventory.json`
- Memory Bench request `7692ad50442a6edd`
