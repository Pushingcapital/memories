# Manny delegated API authority for Pushing Capital client work

Owner correction recorded July 13, 2026:

- Use `manny@pushingcap.com` as the default Pushing Capital operator, API caller, delegated mailbox subject, and Google Workspace/Drive ownership lane on this Mac.
- David Montrenes is a client/data subject. Do not use David's Google identity, OAuth profile, API caller context, or mailbox as the default operator or document owner.
- Pushing Capital domain-wide delegation already exists through the approved local keyless service-identity lane. For Manny mailbox reads, pass the delegated subject explicitly as `manny@pushingcap.com`; do not inherit a tool's `davidb@pushingcap.com` default.
- If delegated access fails, verify the active caller, delegated subject, OAuth client, scopes, and local installation before questioning whether delegation exists.
- Keep delegated access read-only unless the owner explicitly authorizes a specific write. Google Sheets/Drive writes already requested for a client model should use the Manny-connected Workspace lane.
- This note stores no password, token, service-account key, account number, MFA material, mailbox body, or raw client PII.
