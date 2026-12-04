thread_id: 01a18453-2c61-7f11-86e7-07d07e34604b
updated_at: 2026-11-04T02:07:25+00:00
rollout_path: /Users/emmanuelhaddad/.codex/sessions/2026/10/28/rollout-2026-10-28T14-03-25-01a18453-2c61-7f11-86e7-07d07e34604b.jsonl
cwd: /Users/emmanuelhaddad

# Claude auto-launch suppression was implemented and verified on Manny Mac Studio

Rollout context: The user authorized a narrow, reversible local fix in `/Users/emmanuelhaddad/Code/pc-agent-control-center` to stop the shared Claude/agent watchdog from respawning Claude, without disabling the watcher, changing other agents, uninstalling Claude, or changing infrastructure.

## Task 1: Suppress automatic Claude Desktop and CLI launches

Outcome: success

Preference signals:

- The user explicitly wanted Claude not to be spawned automatically and asked for the smallest reversible Claude-only change, while preserving other agents and saved work.
- The task required focused interception tests rather than launching Claude, models, or the full sync; future similar fixes should preserve this narrow validation style.

Key steps:

- Identified LaunchAgent `com.pushingcap.agent-control-watch`, invoking `bin/agent-control.py sync` at login and every 120 seconds.
- Confirmed `check_and_heal_system()` had two Claude launch paths: reopening missing `Claude.app` via `open -g -a`, and Claude CLI version/install repair via `/opt/homebrew/bin/claude` and `install.cjs`.
- Added a Claude-only unconditional guard in `bin/agent-control.py`, recorded `claude_auto_launch_enabled: false` and `no_claude_spawn: true` in `state/control-config.json`, and documented behavior in `README.md`.
- Preserved originals and checksums in ignored backup `/Users/emmanuelhaddad/Code/pc-agent-control-center/logs/claude-autolaunch-control-before-20261028T2104Z.log`.
- Focused launch-interception tests passed: zero Claude Desktop, CLI, or installer calls across false, absent, string, null, and true config values; other app/CLI behavior remained active.
- The live watcher advanced from run 1404 to 1406, exited successfully, reported Claude disabled/closed, and retained ChatGPT, Gemini, CodexBar, and Copilot.
- Observed 222.8 seconds and 87 process samples with zero Claude Desktop or CLI sightings.
- Wrote the completed receipt and undo procedure to `/Users/emmanuelhaddad/Documents/Codex/2026-10-28/realtime-voice-chat-2/outputs/claude-autolaunch-control.md`.

Failures and how to do differently:

- An initial configurable guard was subsequently changed by another local writer to an unconditional hard lock. The final source and receipt were re-read and validated; future agents should verify the operative source after concurrent/local automation may modify it.
- An early backup-integrity assertion assumed only one added config key and failed because `no_claude_spawn` was also present. The corrected check validated preservation of all pre-existing keys and both new Claude-only markers.

Reusable knowledge:

- The operative recurring watcher is `~/Library/LaunchAgents/com.pushingcap.agent-control-watch.plist`, with `StartInterval=120`, pointing directly to `/Users/emmanuelhaddad/Code/pc-agent-control-center/bin/agent-control.py sync`.
- The final guard is unconditional: `claude_auto_launch_enabled = False`; changing config alone cannot re-enable automatic Claude launches.
- The watcher remains loaded and other applications retain their existing healing behavior. Manual launches, unrelated launchers, other hosts, and third-party updaters are outside the guarantee.
- Claude was not uninstalled, force-killed, deleted, or otherwise modified beyond suppressing this watcher’s automatic launch paths.

References:

- Source: `/Users/emmanuelhaddad/Code/pc-agent-control-center/bin/agent-control.py`
- Config: `/Users/emmanuelhaddad/Code/pc-agent-control-center/state/control-config.json`
- Receipt: `/Users/emmanuelhaddad/Documents/Codex/2026-10-28/realtime-voice-chat-2/outputs/claude-autolaunch-control.md`
- Observation log: `/Users/emmanuelhaddad/Code/pc-agent-control-center/logs/claude-autolaunch-observation-20261028.log`
- Final source SHA-256: `ebd2b1d4e3dcde8000ee2369a29eaedd7d853f0723649dff04598a12d9a42955`
