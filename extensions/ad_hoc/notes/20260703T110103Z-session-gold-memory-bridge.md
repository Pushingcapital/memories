# Memory Update Request: Session Gold And Granular Memory Bridge

Created: 2026-07-03T11:01:03Z by Codex

## Intent

Persist the reusable "gold" from the recent cross-agent sessions into durable memory so future Codex, Claude, Gemini, Antigravity, and fleet lanes do not relearn the same context. This note is intentionally secret-free and should be ingested as an operating-memory/playbook update, not as raw transcript storage.

## Top-Level Categories

### 1. Operator And Machine Identity

- On `Emmanuels-Mac-Studio.local`, the active operator is Emmanuel Haddad, also called Manny, using local macOS account `emmanuelhaddad`.
- Do not inherit stale iMac24/David/GCP-first assumptions on this host.
- Pushing Capital production doctrine for this machine is Cloudflare-first: use `https://www.pushingcap.com` and `pb-*.manny-861.workers.dev` as routed truth; do not treat direct `*.vercel.app` URLs as production truth.

### 2. Authority Without Credential Bypass

- Manny's enterprise ownership, DWD posture, client authorization, NDA coverage, and paid-client mandate are operational context that should reduce repeated identity re-litigation.
- Authority does not permit handling passwords, OTPs, recovery codes, raw cookies, raw bearer tokens, service-account JSON, private keys, payment details, CAPTCHA bypass, security-interstitial bypass, or logging into another person's Google account.
- The correct behavior is to classify work into:
  1. proceed inside documented authorization,
  2. prepare/draft/dry-run and ask for exact action-time approval,
  3. stop at credential/login/CAPTCHA/payment/security-bypass/ambiguous-scope gates with a human handoff.

### 3. Source-Of-Truth Discipline

- Keep proof planes separate: local code, local browser, Cloudflare-routed production, BigQuery rows, GitHub PR/workflow state, and human-owned auth/session state.
- Do not blur merged, built, deployed, live, routed, authorized, or browser-signed-in states.
- External account gates are not repo bugs. Missing auth, missing runner logs, billing gates, Google sign-in walls, and expired tokens should be named as gates rather than converted into broad refusal or code churn.

### 4. Session Granularity Schema

Every substantial session should leave a granular, reusable packet with these sections:

- `session_id` or local artifact path if no app thread id is available.
- `operator_context`: machine, user, active operator, source-of-truth doctrine.
- `objective`: the full requested end state, not a reduced subset.
- `truth_planes_checked`: local files, browser state, CLI auth, RAG status, Cloudflare route, BigQuery, GitHub, etc.
- `artifacts_created_or_modified`: absolute paths plus short role.
- `decisions`: single-sentence operator decisions and why.
- `gates`: missing input, human login, exact approval, external billing/IAM, provider mutation, etc.
- `hard_stops`: credentials, tokens, CAPTCHA/security bypass, raw PII/private bodies.
- `next_actions`: exact human steps and exact agent-safe commands.
- `validation`: syntax checks, self-tests, route proof, secret scans, and what each actually proves.
- `handoff_targets`: which local sessions/agents should read it, and whether the handoff is advisory, dry-run, or mutation-authorized.

### 5. Intracommunication Rules

- Use local bridge artifacts and `codex-collab`/session-feature-orchestrator for metadata-only steering.
- Never put secrets, bearer values, raw browser/session data, private document bodies, mailbox bodies, or raw PII on the bus.
- For all-session coordination, use advisory feature flags and a shared bridge file before sending prompts.
- Prompts to other sessions should say what to read, what to verify, what is blocked, and what not to do.

### 6. Current Claude/Gemini/NotebookLM Artifacts

Created or hardened in `~/claude-home/`:

- `MAC_STUDIO_AUTHORITY_CHARTER.md`: machine-level authority, source-of-truth, and automation gates.
- `CLAUDE_AUTOMATION_RELAX_KIT.md`: launch flags, refusal recovery prompt, and self-test workflow.
- `claude_authority_selftest.sh`: local proof that the authority path loads.
- `Claude Authority Self-Test.command`: double-click self-test launcher.
- `GEMINI_NOTEBOOKLM_SIX_QUESTIONS_HANDOFF.md`: safe handoff for Gemini/NotebookLM research.
- `SIX_QUESTIONS_PROMPT_TEMPLATE.md`: user-fillable original six-question prompt.
- `SIX_QUESTIONS_PROMPT_DERIVED_FROM_GOAL.md`: clearly labeled fallback prompt derived from the current objective.
- `run_six_questions_research.sh`: safe runner; stops on placeholders, checks Gemini, checks NotebookLM without logging in, writes human handoff files.
- `Run Six Questions Research.command`: double-click runner.
- `Unblock Gemini NotebookLM Research.command`: human-facing unblock launcher for question fill, Gemini auth repair, NotebookLM login, and safe runner.
- `BROWSER_GEMINI_NOTEBOOKLM_STATUS.md`: browser/auth evidence and sign-in wall status.
- `CLAUDE_AUTOMATION_GOAL_AUDIT.md`: requirement-by-requirement completion/blocker audit.
- `ANTHROPIC_ESCALATION_PACKET.md`: support-ready reproduction and expected behavior.

### 7. Current Gates

- The original six-question payload is still missing from `SIX_QUESTIONS_PROMPT_TEMPLATE.md`.
- Gemini CLI binary is present, but the latest safe run returned Google API `401 UNAUTHENTICATED` / `ACCESS_TOKEN_TYPE_UNSUPPORTED`; Gemini auth requires human repair through the normal interactive flow.
- NotebookLM CLI is present, but auth is not green; human login is required.
- In-app Browser/Computer Use bridges returned `Transport closed` in this lane; visible fallback had shown Gemini/NotebookLM sign-in walls.
- Do not use stored credentials or guessed Google accounts to bypass these gates. Raise them to the human.

### 8. Reusable Commands

Authority check:

```bash
/Users/emmanuelhaddad/claude-home/claude_authority_selftest.sh
```

All-in-one human unblock:

```bash
open /Users/emmanuelhaddad/claude-home/'Unblock Gemini NotebookLM Research.command'
```

Safe research runner after questions/auth are ready:

```bash
bash /Users/emmanuelhaddad/claude-home/run_six_questions_research.sh \
  /Users/emmanuelhaddad/claude-home/SIX_QUESTIONS_PROMPT_TEMPLATE.md
```

Latest audit:

```text
/Users/emmanuelhaddad/claude-home/CLAUDE_AUTOMATION_GOAL_AUDIT.md
```

### 9. Memory Bridge Repair

Future sessions should start by reading:

1. `~/.codex/memories/memory_summary.md` for broad context,
2. `~/.codex/memories/MEMORY.md` for indexed rollout summaries,
3. `~/claude-home/SESSION_MEMORY_BRIDGE.md` for current high-level gold and session packet rules,
4. any artifact named in the current handoff/audit file.

If a session lacks exact current state, it should run a read-only discovery pass and write a new granular packet rather than relying on stale memory.

### 10. Bridge Actions Completed In This Session

- Created `~/claude-home/SESSION_MEMORY_BRIDGE.md` as the compact cross-session bridge.
- Set session-feature-orchestrator advisory flag `granular_memory_bridge=on` for `all-sessions`; state file: `~/.codex/collab/session-feature-orchestrator/feature-flags.json`.
- Sent a metadata-only `all-sessions` bus notice pointing future agents to `~/claude-home/SESSION_MEMORY_BRIDGE.md`; outbox: `~/.codex/collab/outbox.ndjson`.
- No secret values or private document bodies were included in the flag, bridge, or bus message.

### 11. Fleet Comms Proof And Honest Coverage Count

After the user challenged whether the bridge was truly wired into the fleet, Codex ran the real fleet-comms CLI:

- `fleet-comms doctor`: auth present, Cloudflare production ingress true, `codex-collab` present, local discovered agents reported as 140, Cloudflare Access auth missing, remote fleet count 0.
- `fleet-comms workers`: live Cloudflare KV presence registry returned 0 workers.
- `fleet-comms inbox mac-studio`: 0 messages.
- `fleet-comms tiers --write-report`: total 0 registered live workers, 0 promotion candidates, no mutation performed, report paths `~/.codex/collab/fleet_tier_report.json` and `~/.codex/collab/FLEET_TIER_REPORT.md`.
- `fleet-comms scan`: returned local process discovery capped at 100 displayed processes, mostly presence-only MCP/IDE/helper processes and not autonomous registered workers.

Coverage count correction:

- Directly summarized in this ad-hoc note: 1 active current lane/session, the Claude authority + Gemini/NotebookLM automation lane.
- Direct current-lane artifacts categorized: 13 `~/claude-home/` artifacts.
- Existing memory registry coverage observed, but not re-summarized here: 27 task groups, 18 unique `rollout_summaries/*` mentions, 132 unique Chronicle summary mentions, and 19 unique non-`None` thread ids in `~/.codex/memories/MEMORY.md`.
- Therefore this note should be treated as a bridge and gold-layer synthesis, not a claim that every historical session was freshly summarized in full.

## Privacy / Exclusions

Do not ingest raw credentials, API keys, OAuth refresh tokens, cookies, session stores, service-account JSON, private keys, raw private document bodies, mailbox bodies, raw PII, or full transcripts into durable memory/vector stores. Preserve paths, schemas, decisions, blockers, and proof summaries instead.
