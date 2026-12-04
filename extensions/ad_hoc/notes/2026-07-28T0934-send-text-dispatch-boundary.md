# Send Text dispatch boundary

Persist this structural safety rule for candidate Shortcut `201`:

- Safety class `OUTBOUND_MESSAGE_EXACT_APPROVAL` is rejected by the generic local Shortcut runner.
- A dedicated messaging adapter must bind the request ID, confirmed opaque contact reference, verified route-binding hash, exact final-body hash, channel, target node, expiry, and single-use nonce.
- Teaching approval, registry approval, Sites approval, and an ordinary Shortcut execution approval are not send authority.
- Do not claim `SENT` without a Messages send event or `DELIVERED` without a delivery receipt.
- Do not persist raw routes or message bodies in Memory, RAG, examples, or shared logs.
