# Pushing Capital e-sign routing preference

Pushing Capital operates and uses its own e-sign service. For Pushing Capital
or Pushing Security client agreements, default to the first-party e-sign
service and do not propose a third-party e-sign provider unless the user
explicitly requests one. Verify the current first-party route and contract in
the live repo or Cloudflare-routed product surface before wiring a workflow.
Do not store client PII, agreement bodies, signatures, or credentials in
memory.
