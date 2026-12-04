# Owner-confirmed paydown calculation rule

Date: 2026-07-13

- For credit-card paydown and mortgage-score planning, perform and reconcile the actual dollar, limit, utilization, account-count, and allocation calculations. Do not rely only on online guidance.
- Separate exact arithmetic from any rough score-planning estimate. Never present a planning estimate as a FICO calculation or guarantee.
- Treat the scoring/planning mechanism as versioned. Do not change thresholds, weights, allocation logic, caps, or wording silently; create a new model version when those assumptions change.
- Keep the reusable skill at `/Users/emmanuelhaddad/.codex/skills/calculate-credit-paydown`.
- Use the deterministic script and its tests as the calculation authority. The standalone client artifact is the local-first shareable app under `/Users/emmanuelhaddad/claude-home/projects/credit-paydown-calculator-2026-07-13/output/paydown-calculator/index.html`.
- Production provisioning remains a separate Cloudflare-first decision and requires exact approval.
