# Vectorization Restart-Ready Breadcrumb - 2026-06-19T02:58Z

User asked to make the system restart-safe before rebooting.

Current safe resume file:
- `/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/restart-checkpoint-2026-06-19T0255Z.md`

Related handoff files:
- `/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/restart-handoff-2026-06-17.md`
- `/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/vectorization-both-ends-focus-brief.md`
- `/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/vectorization-both-ends-operator-board.json`
- `/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/vectorization-both-ends-monitor.json`
- `/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/vectorization-both-ends-completion-audit.json`

Latest verified state:
- Run ID: `full-vector-write-1781684823`
- Status: `running`
- Completion ready: false
- Progress: 1,353,840 / 1,873,266 records, 72.272%
- Remaining: 519,426 records
- Active shard: `shard-000271.jsonl`, line 3,840 / 5,000
- Completed shard checkpoint: 270 / 375
- Failures: 4, with review still required before completion
- Writer process was alive before reboot check in tmux session `pc_full_memvec_write`
- Local Chroma lane was alive in tmux session `pc-local-chroma`

Safe after-reboot rule:
- First inspect tmux and the checkpoint files.
- Do not start duplicate writers if `pc_full_memvec_write` is already alive.
- If the lanes are missing after reboot, run exactly once:

```bash
/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/after-restart-resume-vectorization.sh
```

Then poll in order:

```bash
python3 /Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/scripts/vectorization_both_ends_monitor.py
python3 /Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/scripts/vectorization_both_ends_completion_audit.py
python3 /Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/scripts/vectorization_both_ends_operator_board.py
```

Do not mark the active goal complete until the writer is terminally successful, failures are reviewed or cleared, and retrieval probes pass after the completion gate is true.
