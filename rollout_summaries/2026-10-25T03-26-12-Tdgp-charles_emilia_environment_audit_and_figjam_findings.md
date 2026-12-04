thread_id: 01a17118-2d4c-7f10-9f72-6d5b25c67d15
updated_at: 2026-11-04T02:07:27+00:00
rollout_path: /Users/emmanuelhaddad/.codex/sessions/2026/10/24/rollout-2026-10-24T20-26-12-01a17118-2d4c-7f10-9f72-6d5b25c67d15.jsonl
cwd: /Users/emmanuelhaddad

# Charles Emilia environment audit and findings-board update

Rollout context: Work targeted the exact shared V2 repository `/Users/emmanuelhaddad/pushing-platform/projects/pushingcap-web-v2` and the verified Emilia MacBook Pro (3), user Charles. The owner required preserve-first, read-only discovery, no secret exposure, no destructive cleanup, no paid inference without approval, and no replacement Charles app/scaffold.

## Task 1: Audit Charles environment and supported connection path

Outcome: partial

Preference signals:
- The owner explicitly required using the exact V2 path, preserving Antigravity’s dirty work, and not silently substituting V3 or another checkout -> future agents should verify the supplied path, Git state, and AGENTS before editing and never reset/stash/clean another actor’s work.
- The owner corrected the sequence to use the existing Charles app first, obtain its missing-information response, then perform a second research/code pass -> future agents should not write application code before proving existing Charles participation and context loading.
- The owner requested cleanup only as a metadata-only dry run with exact approval needed for moves/deletes -> future cleanup work should produce a manifest and preserve originals rather than acting directly.

Key steps:
- Verified Mac Studio identity and Tailscale; authenticated SSH to Emilia with strict host-key checking. Remote identity was Charles on Emilia’s MacBook Pro (3), Tailscale online.
- Read the applicable orchestration, owner-ingress, learning, Piano/Vertex, Notebook Enterprise, and repository rules. Piano exists but its bridge was not run; Vertex Prime Python is missing.
- V2 local Git state: branch `fix/conductor-principal-verifier`, origin `Pushingcapital/pushingcap-web-v2`, `mbp-emilia` remote configured. Existing uncommitted changes remained untouched.
- Found the configured `/Users/Charles/pushingcap-web-v2` path initially absent, but multiple other V2 clones existed on Emilia; no clone was selected or modified.
- Confirmed Studio-only connector access: Cloudflare account/zone and routed production health worked; Figma identity worked; QuickBooks identity-only access worked for Pushing Capital LLC. This did not prove equivalent Charles-side authentication.
- Confirmed Cloudflare-routed production behavior: `www.pushingcap.com` returned `/gate`, `/api/health` returned 200, and `/api/mesh/agents` returned 401. No production mutation occurred.
- Audited V2 Charles paths. `/charles` sends to `/api/fleet` but omits required fleet authentication. `/api/charles/memory` contains an embedded credential literal and lacks caller auth; the credential was not reused or probed. Existing Cloudflare service binding `pc_fleet_comms` was present.
- Audited Emilia runtime. The Drive-backed `.venv` imports of `mcp` timed out, while framework Python 3.13 imports worked. Existing launchers use the framework Python but also restore memory/start audio, TTS, Sonos and microphone, so they were not used as harmless probes.
- Found `mcp_brain.py` expects `codex mcp-server`; installed Codex 0.154.0 has no `mcp-server`, causing `Error: stdin is not a terminal` / `McpError: Connection closed`. MCP initialize/list-tools failed; zero model tools were called and no files changed.
- Notebook Enterprise metadata reads succeeded for the pinned John project `lustrous-bus-510806-t8` / `pc-brain` / `811995484710` / `global`; selected Charles-related notebooks had complete source metadata, but no semantic answer or Emilia-side notebook authentication was proven.

Failures and how to do differently:
- The first presumed V2 remote path was missing; later screen evidence suggested a symlink/shared-folder repair. Re-check live filesystem, Git, and runtime before relying on earlier absence evidence.
- Do not treat Studio connectors, notebook metadata GETs, health endpoints, process presence, or queued requests as proof that Charles can authenticate, load context, answer semantically, or reply.
- Do not use `mcp_brain.py` until its transport is repaired for the installed Codex CLI or a compatible CLI/server is installed. Do not bypass with AppleScript, synthetic input, credential extraction, or new grants.
- Do not reuse embedded credentials. Route credential rotation/auth repair through separately approved application/provider work.

Reusable knowledge:
- Charles’s existing supported analysis path is `charles_orchestrator.py:_codex_analysis`, using `/usr/local/bin/codex exec --ephemeral --skip-git-repo-check --sandbox read-only --cd /Users/Charles --model gpt-5.6-sol --color never -`; this is distinct from the broken MCP adapter and is not a replacement app.
- Charles’s runtime has no active Charles HTTP listener in the observed state; voice port 8088 and other endpoints are not proof of a safe conversational request/reply API.
- Cloudflare is the production truth plane; never use direct `*.vercel.app` URLs. Preserve Tailscale and DNS-over-HTTPS; `warp=off` alone was not proof of a needed VPN repair.
- Notebook source metadata is evidence only. Semantic-query proof requires the exact question, selected notebook/resource, authenticated transport, returned textual answer, and citations where available.

References:
- `/Users/emmanuelhaddad/pushing-platform/projects/pushingcap-web-v2/src/app/charles/page.tsx`
- `/Users/emmanuelhaddad/pushing-platform/projects/pushingcap-web-v2/src/app/api/fleet/route.ts`
- `/Users/emmanuelhaddad/pushing-platform/projects/pushingcap-web-v2/src/app/api/charles/memory/route.ts`
- `/Users/Charles/charles-agent/mcp_brain.py:45-82`
- Error: `Error: stdin is not a terminal` / `McpError: Connection closed`
- Validation: `node_modules/.bin/vitest run --config vitest.unit.config.ts src/lib/__tests__/charles-event-webhook-auth.test.ts` -> 3/3 passed.

## Task 2: Add findings to the existing Figma/FigJam board

Outcome: success

Key steps:
- Added “Document intake, DocCroc and Charles findings” to the existing board at `https://www.figma.com/board/TnTN9I2yxEMhqBH5xBroXm?node-id=156-410`.
- Added six evidence-labeled cards with source references and unresolved handoff gaps while preserving existing board content.
- The user asked “is it done?” and the assistant confirmed the board update was complete and visually checked.

Reusable knowledge:
- The board update is a presentation/findings artifact, not proof that the Charles runtime or universal form is live. Implementation gaps remained explicitly marked.

References:
- FigJam board: `TnTN9I2yxEMhqBH5xBroXm`, node `156-410`
- User confirmation request: “is it done?” -> assistant replied that findings were added and visually checked.
