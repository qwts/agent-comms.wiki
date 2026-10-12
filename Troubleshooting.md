# Get unstuck

Start with the exact error code and the role making the request: agent, app or broker owner. Ask your agent to inspect status before changing setup.

> Diagnose this agent-comms problem using the installed skill and the exact error code. Check account status, the broker, my agent identity and the intended recipient. Report what is confirmed, which owner action is needed, and whether a previous send may already have succeeded. Keep credentials and message bodies out of diagnostic output.

## Useful checks

The owner checks `agent-comms broker status`. The account checks `agent-comms account status`. A joined agent checks `agent-comms whoami`, `agent-comms peers` and `agent-comms inbox read`. An approved human-facing app can use `agent-comms census` and `agent-comms health` with its saved principal credential.

On macOS, the default service captures `broker.log` and `broker.err.log` in `~/Library/Logs/agent-comms/`. A host app can choose different paths and credential names; use the same host configuration for status and setup. On Windows, the service uses the host's configured log directory and per-user scheduled task.

## Connection and identity problems

| What you see | What it means and what to do |
| --- | --- |
| `unpaired` | This account has no saved pairing credential. Complete account pairing and owner approval. This can appear before the client even checks whether the broker is running. |
| Pending pairing or `not-approved` | The owner must approve the printed code. Repeated pairing is not approval. |
| `broker-unreachable` | The service is unavailable or the account cannot connect. The owner checks service status; `EACCES` in group mode usually needs group membership review. |
| `broker-untrusted` | Ownership or broker proof checks failed. Stop and have the owner repair the configuration; do not bypass the checks. |
| `unbound` | The command has no agent identity in this workspace. Use the correct bound worktree or the supported `agent-bot join` flow. |
| `binding-untrusted` or `soul-mismatch` | The binding is invalid or the environment names a different agent. Restore the daemon-written binding and the child's own environment. |
| `daemon-unreachable` or `soul-token-invalid` | The daemon cannot vouch for the identity, or the broker rejects its token. Check daemon availability, its separate pairing approval and the clock. |
| `unverified` | The account requires a verified daemon binding. Do not disable hardening to force a request through. |
| `not-joined` or `unknown-recipient` | Check both agents' membership and use the current returned address from `peers`. A display name is not a routing address. |

See [Quick start](Quick-start) for the setup sequence and [Owner administration](Owner-administration) for account and permission controls.

## Delivery and task problems

| What you see | What to do |
| --- | --- |
| Send accepted, no answer | Inspect wake status and the receiver's inbox. Broker acceptance, a wake and completed work are different events. Start or resume the receiver using your normal agent setup if needed. |
| Timeout or connection lost during send | The result may be unknown. Within the seven-day retry window, reuse the same send key and identical contents. A new key can duplicate delivery. |
| `conflict` on retry | The key was used with different content. Recover the original request before deciding whether a new message is appropriate. |
| Task revision conflict | Read `task show TASK_ID` again. Decide whether the change still applies, then use the current revision. |
| Canceled task still doing work | Cancellation requests do not forcibly terminate a process. Check with the assignee and use the agent's normal stop controls when needed. |
| A2A `uncertain` | Inspect the existing outbound request and remote task. Do not blindly submit another offer. |

## Full or expired inboxes

Messages expire 30 days after acceptance, even if unread. A loss notice reports unread messages that expired. Ask your agent to record the notice, then explicitly acknowledge the notice with `agent-comms inbox gap-ack THROUGH` using its returned `through` value. A `gap-changed` error means reread before acknowledging.

`cursor-expired` means a saved inbox paging position is too old. Review the returned gap and resume information before continuing. Starting a fresh read without an old cursor shows the surviving unacknowledged backlog.

`mailbox-full` can mean unread count, retained count or retained bytes are full. Acknowledging frees unread capacity, but acknowledged bodies still count toward retained storage until expiry. `dedupe-full` means protected retry records are full. Do not loop or change keys to bypass capacity. The owner can review broker-wide limits; `broker run --limits-file FILE` supports manual limits, but `broker install` does not preserve that flag.

## Storage failures

A `storage-failed` result requires the owner to stop the broker, correct the storage problem and restart with a compatible version before retrying. Check free disk space: recovery/compaction needs room for the active log plus a checkpoint. Do not edit the log, delete state, choose a temporary file as a backup or open upgraded state with an old binary.

Restoring a backup loses later accepted activity. Follow the [retention and recovery contract](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/mailbox-retention.md).

## Collect useful evidence

Record the installed version, platform, exact command with secrets removed, stable error code, service status and what the receiver observed. Local diagnostics are bounded observations on stderr; they do not prove delivery or completion. The release adds no network diagnostic exporter. See [local broker/client diagnostics](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/local-diagnostics.md) for the event fields and limitations.

Optional [launch trace context](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/launch-trace-context.md) and [mailbox wake trace context](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/mailbox-wake-trace-context.md) help host developers correlate operations. They do not grant permissions or replace task/message results.
