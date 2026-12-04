# Cloudflare-first and RAG session direction

- Treat `https://www.pushingcap.com` and the applicable `pb-*.manny-861.workers.dev` worker as production truth; never use a direct `*.vercel.app` URL as production.
- At the start of tool-heavy Pushing Capital sessions, use the session-tool-orchestration discovery flow and refresh the read-only RAG handoff/status from its approved S3 source.
- Keep disabled RAG endpoints disabled, keep credentials local, and never place secrets, raw PII, or private document bodies into shared RAG, prompts, logs, or handoffs.
- Treat local code, Cloudflare-routed production, BigQuery, Google/Drive, and human authentication as separate truth planes.
