# Consent-first texting plugin and owner-taught automation

The owner wants Codex and Emmanuel to design a PushingSecurity-centered plugin
that can help text Emmanuel while preserving the phone as the human authority
surface.

Core design intent:

- Apple Shortcuts is the phone-side witness and execution bridge. It should
  show Codex what the proposed automation, outgoing message, and resulting
  phone-side state look like from Emmanuel's side.
- Emmanuel teaches the automation interactively before it becomes active.
- The centralized brain is queried to understand existing capabilities and
  recommend only the automations Emmanuel actually needs.
- Do not copy the full brain into repositories or agents. Agents query the
  governed brain for context relevant to what they see in front of them.
- No silent message sending, phone spawning, permission changes, Shortcut
  creation, deployment, plugin installation, subscription changes, or access
  expansion. Those remain separate, exact owner-consent actions.
- Use Plugin Management to keep plugin boundaries legible, Pushing Design
  Prompter to design the contract, and the Vercel plugin only for a proposed
  web control surface. Cloudflare-routed PushingSecurity remains production
  truth.
- The design should distinguish draft, preview, owner approval, phone-side
  execution, and delivery receipt. Never infer delivery merely because a
  Shortcut ran or a UI looked successful.

Current state when recorded: design-only and stopped from prior implementation.
No text, Shortcut, phone permission, plugin install, deployment, or production
mutation was authorized by this note.
