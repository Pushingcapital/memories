# Pushing Memory grounding and backfill baseline

Observed on 2026-07-24 from Manny Mac Studio.

- Sites project: `appgprj_6a63456b8d0c8191a75867fc42d083ba`
- Live route: `https://memory.pushingcap.com`
- Live version: 6 at source commit
  `d8820581f2d2c9fd6ef586d7cc2d73a344ded496`
- Local source:
  `/Users/emmanuelhaddad/Documents/Codex/2026-07-24/sites-plugin-sites-openai-bundled-create`
- Local baseline commit:
  `f18a98387480b6096e7def71311006237f16a1f2`
- Live and local source histories diverge after merge base
  `e87ecc1004411c11e841d8d958527d7d4ddc0d85`; reconcile before another Sites
  version is saved or deployed.
- Local private Docker D1 counts at grounding: zero memory records, zero source
  pointers, two ready link-context runs, and six audit events.
- Production D1 contents remain unverified because the required authenticated
  in-app Browser control tool was not exposed in the session.
- Local branch `agent/pushing-memory-backfill-hygiene` adds source-pointer
  persistence, separate record/source hashes, bounded source verification,
  application-layer duplicate detection, atomic D1 batch writes, and
  `pc.memory.hygiene.v1` aggregate evidence.
- An isolated temporary D1 integration test proved: first write created one
  memory and one pointer; the identical retry returned the existing record;
  hygiene reported zero active duplicate groups and zero missing pointers.
- Metadata-only backfill packet:
  `docs/PUSHING_MEMORY_BACKFILL_AND_CLEANUP_2026-07-24.md`
- Metadata-only manifest:
  `manifests/pushing-memory-backfill-2026-07-24.json`
- Every candidate remains `dry_run` with `rag_action=metadata_only`.
- No production D1 write, memory-vectorize write, Sites save/deploy, file
  deletion, archive move, or outbound dispatch occurred.
- A Sites metadata response contained a secret-bearing bypass-token field. Its
  value was not used or copied into memory. Rotation is a separate
  production-auth action requiring explicit approval.
