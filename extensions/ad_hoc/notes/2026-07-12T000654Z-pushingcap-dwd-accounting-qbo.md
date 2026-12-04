# PushingCap delegated Gmail lane for accounting and Great Wheel

Verified July 11, 2026:

- Pushing Capital domain-wide delegation is functional for read-only Gmail through the existing `pc-drive-organizer` service identity, OAuth client ID `102172258163948002402`.
- `accounting@pushingcap.com` can be impersonated read-only through that lane without browser MFA. The similarly named `gmail-api-sa` client is not the authorized client; its `unauthorized_client` result must not be generalized into a claim that delegation is absent.
- The delegated accounting mailbox contains two May 10, 2026 Intuit invitations from Great Wheel Studio, Inc. / `finance@GreatWheel.Studio` to use QuickBooks, followed about fifteen minutes later by Intuit code and account-setup messages. This proves that the accounting mailbox was provisioned as a Great Wheel QuickBooks access lane.
- Emmanuel reports that Jag is the likely operator using the accounting lane for Eli's reconciliation. Treat this as an operator lead until a current QuickBooks role or Jag-authored record proves it; do not overstate Jag's exact role.
- The Great Wheel Google tenant and Intuit permissions remain separate from Pushing Capital Gmail delegation. Use the working Great Wheel browser company session or an owner/admin role correction for Visa 2952 banking access.
- Do not store or expose the service-account key, access token, invitation URL, MFA code, or mailbox bodies. Keep mailbox searches read-only and retain only metadata needed for the reconciliation.
