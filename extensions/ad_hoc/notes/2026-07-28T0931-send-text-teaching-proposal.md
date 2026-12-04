# Send Text teaching proposal

The owner taught that the Client Deal Room Shortcut layer may support sending a text.

Persist only this structural proposal:

- `LESSON-20260728-002` proposes candidate number `201`, label `Send text`.
- Short keys are `t=recipient_ref`, `m=message`, `h=channel`, and optional `c=client_ref`.
- The recipient is an opaque, locally resolved reference. A typed name or historical route is not identity proof.
- The candidate remains `PROPOSED_NOT_BUILT`, has no local Shortcut binding, and is not in the registry.
- The deterministic teaching diff is `PATCH_READY_FOR_OWNER_REVIEW`; it performed no registry or Messages write.
- Teaching approval and registry approval never authorize sending. Every outbound text still requires the user-confirmed recipient route and approval of the exact final body immediately before send.
- Do not place raw phone numbers, email routes, message bodies, contact databases, or private conversation text in Memory, RAG, examples, or shared logs.
