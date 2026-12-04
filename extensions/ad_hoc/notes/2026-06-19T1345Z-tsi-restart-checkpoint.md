# Terraform Subscription Intelligence restart checkpoint

On 2026-06-19 at 13:44Z, the restart-safe checkpoint for the Terraform Subscription Intelligence lane was written here:

```text
/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/restart-ready-checkpoint-2026-06-19T1344Z.md
```

The current pointer file is:

```text
/Users/emmanuelhaddad/.codex/state/plugins/terraform-subscription-intelligence/RESTART_RESUME_CURRENT.md
```

Key state to recover after restart:

```text
vectorization=complete
records=1873266/1873266
writer_process_alive=false
rag=local_chroma,memory_vectorize,pc_rag_agent all green at checkpoint
runpod_pods=[]
hugging_face_jobs=none
not_ready_subscriptions=charles,stripe,twilio
```

Resume rule: do not start a duplicate vector writer. Run the TSI resume helper only to restore local Chroma or after a fresh completion audit; it has a completion guard and should skip the writer while the completed ledger/report remain valid.
