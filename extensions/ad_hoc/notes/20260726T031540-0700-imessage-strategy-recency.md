# Pushing Capital iMessage strategy recency rule

Owner-stated on 2026-07-26 by Emmanuel Haddad:

- When iMessages are newer than other operational data, use the newer identity-bound messages as the leading signal for current intent, urgency, blockers, commitments, next actions, and company strategy.
- Recency applies within the communications lane. It does not overwrite verified legal records, signed agreements, identity records, payment records, lender decisions, or completed transactions.
- A newer operator-authored message proves company intent, not client agreement. Recent client-authored confirmation is stronger evidence of client intent.
- Recency alone never merges phone numbers, emails, Messages handles, or Golden Records.
- Keep raw bodies and raw routes in approved source systems. Persist only governed summaries, timestamps, truth labels, conflict state, and opaque evidence witnesses in Pushing Memory or profile projections.

Observed during the same run: the local Messages database had client activity through July 2026, while the BigQuery `bronze_imessage_live` copy stopped in April 2026 and `silver_imessage` stopped in January 2026. Treat those warehouse dates as a refreshable observation, not a permanent fact.
