# Client Deal Room public teaching surface

- The local Client Deal Rooms Sites source adds `GET /api/v1/shortcuts/teaching` and a five-stage teaching explanation on `/shortcuts`.
- The public teaching route is schema-only. It accepts no lesson bodies, creates no proposals or approvals, writes no registry, exposes no teaching hashes or client/device identifiers, and cannot execute a Shortcut.
- Teaching approval and execution approval remain separate owner decisions.
- The local site build and 8 rendering/API tests pass with zero production dependency vulnerabilities. The source is not saved as a Sites version and is not deployed.
