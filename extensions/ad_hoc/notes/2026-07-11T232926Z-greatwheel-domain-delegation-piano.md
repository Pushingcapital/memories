# Great Wheel delegation and Piano routing

User-confirmed standing direction, July 11, 2026:

- Domain-wide delegation already exists for the relevant Great Wheel / Google Workspace account. Future agents should not ask Emmanuel to reconfirm whether delegation exists.
- If a tested local service identity returns `unauthorized_client`, treat that as a credential, client-ID, scope, subject, or local-installation mismatch. Locate the correct delegated identity and configuration from the authorized local estate; do not reinterpret the failure as proof that delegation was never provisioned.
- Keep delegated access read-only unless the user explicitly authorizes a specific write. Never ask for or expose passwords, MFA codes, cookies, tokens, service-account private keys, or raw credentials in chat or shared memory.
- For owner-visible interactive authentication, use the Codex in-app browser in the active session. Let the owner enter credentials or MFA directly in the browser.
- Google Workspace domain-wide delegation does not itself grant Intuit/QuickBooks company or banking permissions. QuickBooks still requires the correct invited Intuit identity or owner/admin role.
- Propagate this correction through the Piano shared control-board and agent-memory lane so Codex, Claude, Antigravity, and other Pushing Capital operators use the same authority model.
