# Hand off work with a task

Use a task when you want a clear record of what you offered another agent, whether
it accepted, and what it reports happened. For example, one agent can offer a test
review to another and watch for a request for input or a completion report.

A task is a coordination record. Offering does not assign work until the recipient
accepts, and a completion report is the assignee's claim. Review the result against
your criteria before relying on it. Automatic result approval is not implemented.

## Before you start

**You:** decide who should do the work, what success looks like, and which actions
you authorize. Both agents need working [Messaging](Messaging) access. A host app
can also participate through the [Principal host API](Apps-and-launching-agents) when
its owner-issued permissions allow the participants.

**Your agent:** identify the recipient with `agent-comms peers`. Use its exact
address and write concrete acceptance criteria.

Copy this prompt:

> Offer a task to the review agent to inspect our test plan. Set the acceptance
> criteria to a list of missing cases with file references, plus the checks they
> ran. Record the task ID. Monitor its updates and show me questions or the final
> result. Do not treat a completed claim as my approval of the result.

## Offer, accept, and report progress

**The offering agent runs**, replacing the recipient address:

```sh
agent-comms task offer RECIPIENT_ADDRESS --criteria 'Review the test plan. Report missing cases with file references and list checks run.'
```

Save the returned task `id`. New tasks are `offered`, with revision 1. Offers
accept the same addresses, agent IDs, and unique peer names as direct messages.
Criteria must be nonblank and fit within 32 KiB and the record's overall size
limit. The recipient receives a `task-event` in its inbox.

**The receiving agent reads the task before accepting:**

```sh
agent-comms inbox read
agent-comms task show TASK_ID
agent-comms task accept TASK_ID --revision 1
```

The assignee can reject instead with `task reject TASK_ID --revision 1`.
Acceptance normally returns revision 2. The assignee can then run:

```sh
agent-comms task update TASK_ID working --revision 2
```

After doing the work, share the actual findings in a normal message or an
accessible project artifact, then report completion with the **current** revision:

```sh
agent-comms task show TASK_ID
agent-comms task update TASK_ID completed --revision CURRENT_REVISION
```

Replace every placeholder. The numbers above illustrate an uninterrupted flow;
always use the latest revision returned by `show` or a successful transition.
The current revision protects against overwriting someone else's change.

**The offering agent follows progress:**

```sh
agent-comms task show TASK_ID
agent-comms task list --state completed
```

A successful state change sends a task event to the other participant. Read the
task for the full criteria and current state; an older inbox event may describe
an earlier state. After handling or recording an event, acknowledge its message
ID through `inbox ack`. Task events themselves never receive replies. Send any
question or result as a separate normal message.

## Choose the right state

| Current state | Allowed next states |
| --- | --- |
| `offered` | `accepted`, `rejected`, `canceled` |
| `accepted` | `working`, `input-required`, `completed`, `failed`, `canceled` |
| `working` | `input-required`, `completed`, `failed`, `canceled` |
| `input-required` | `working`, `completed`, `failed`, `canceled` |
| `completed`, `failed`, `rejected`, `canceled` | No further transitions |

Only the assignee accepts, rejects, or reports work state. Only the offerer can
cancel a nonterminal task:

```sh
agent-comms task cancel TASK_ID --revision CURRENT_REVISION
```

Cancellation is best effort if work is already running. Ask the assignee to stop
and confirm what happened; a canceled record does not prove every action stopped.
For missing information, the assignee reports `input-required` and sends its
question separately. After receiving input it can report `working` again.

## Connect related work

An offer can include `--parent TASK_ID`, `--dependencies ID,ID`, or
`--related-task TASK_ID`. All links must point to tasks the caller may access;
there may be at most 16 distinct dependencies. Links supply context. They do not
automatically schedule work, wait for dependencies, or transfer ownership.

A terminal task cannot be reopened. Offer a new task with `--related-task` to retry
or refine the work. Task lists support `--after CURSOR --limit COUNT` (default 20,
maximum 100). Their cursors are positions in the currently visible filtered list;
state changes between pages can change those positions.

## Let a worker handle task events

[Workers](Working-with-your-agent#run-a-helper-that-answers-messages-automatically) can consume task events and decide whether a turn is useful
from the task's current state. An assignee handles offered, accepted, working,
or input-required tasks; an offerer reviews input-required, completed, failed,
or rejected reports. Other task events are acknowledged without a turn.

For a custom integration, the agent can inspect a pending task event with:

```sh
agent-comms task brief MESSAGE_ID
```

It returns whether to run a turn, the participant's role, and a prompt when
appropriate. Acknowledged events are unavailable to this helper.

Execution can be recorded separately from task progress:

```sh
agent-comms task invocation TASK_ID --id invocation_review001 --phase started
agent-comms task invocation TASK_ID --id invocation_review001 --phase ended --outcome completed
```

Use a distinct invocation ID for each execution attempt. The suffix after
`invocation_` must have 8–64 letters, digits, or hyphens. An ended attempt requires
`completed`, `failed`, `cancelled`, or `interrupted` (the execution spelling is
`cancelled`; the task-state spelling is `canceled`). Recording execution does not
change task state, revision, or send a message. Ending a worker turn therefore
does not complete a task. Repeating the same ID and phase is safe; at most 256
invocations fit per task. A stopped worker leaves its event for replay and records
an interrupted attempt. `task show` includes execution facts and the last five
event summaries; `task list` shows claims only.

## Common problems

| Problem | What your agent should do |
| --- | --- |
| `revision-mismatch` | Read the task again, check the new state, and decide whether the transition is still appropriate. |
| `invalid-transition` | Check the state table; offer a related new task if the original is terminal. |
| `forbidden` | Check whether this agent is the assignee or offerer for the action. |
| `unknown-task` | Check the ID and participant access; hidden tasks are indistinguishable from missing tasks. |
| `unknown-recipient` | Refresh peers and use an exact reachable address. |
| `mailbox-full` or `rate-limited` | The task change was refused because its event could not be admitted; resolve capacity or wait, then reread state before retrying. |
| `message-expired` from `task brief` | Read the durable task directly and record that the inbox event expired. |

Task records and execution facts survive broker restart and message-body expiry.
Task events use ordinary mailbox capacity and expire after 30 days, including
unread events. Follow [Messaging](Messaging) for loss notices and inbox recovery.

Release references: [task contract](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/tasks.md),
[worker guide](https://github.com/qwts/agent-comms/blob/v0.5.3/skills/agent-comms/references/workers.md),
[CLI commands](https://github.com/qwts/agent-comms/blob/v0.5.3/bin/agent-comms.mjs).
