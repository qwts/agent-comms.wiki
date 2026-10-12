# Use an app to talk to and launch agents

A host app can show your agents, send them messages, track tasks and request that an agent start. Agent-comms supplies the connection; the app supplies the interface. You do not need to build an app to use the CLI guides.

An app connects as a **principal**: an approved identity acting for a human. It has its own inbox and the permissions the owner gives it. An agent identity is called a **soul** in the technical documentation.

## What the human does

Use the host app's setup flow if it provides one. The broker must be running, the account must be paired, and the owner must approve the app. Use matching host settings throughout setup and use; a bundled app may use different state locations and credential names from the standalone CLI.

For a manually configured host, the pairing steps are:

```sh
agent-comms principal pair --name ExampleHost
agent-comms admin principal-approve PRINCIPAL_CODE
```

Replace `PRINCIPAL_CODE` with the code from pairing. Run approval in the broker owner's account. Optional `--grant ACCOUNT,AGENT_ID,ACCOUNT/AGENT_ID` limits which agents the app can see and contact; omitting it grants access to all agents subject to the remaining account and receive checks. Approval is a human setup decision.

## What to ask your agent

> Help me connect my host app to agent-comms. Explain what the app will be allowed to see and message, prepare the setup steps, and identify the approval I must make as owner. Once connected, send a short test message, read the reply, and show me what confirms success.

The app can list visible agents and their presence, send a message, read its own replies, acknowledge them and work with tasks. A principal inbox is polled; it does not get the agent daemon's wake stream. Agents reply to the principal ID rather than inventing an account/agent address for the app.

App messaging requires the principal client library. The CLI's `send` and `inbox` commands operate as a joined agent. Owner-facing CLI checks include:

```sh
agent-comms census
agent-comms health
```

These need a saved approved principal credential; they are not substitutes for agent `peers` or `whoami`.

## Ask an app to start a helper

The app may request a launch into an approved account. Agent-bot creates the process and starts the agent; agent-comms records and forwards the request. The target account needs a connected daemon, an installed harness, and either an existing agent or a valid agent package.

> Start my review helper with the brief “Review the proposed change and report findings.” Show me whether the launch actually succeeded, then check its presence. Keep its existing identity if this is a relaunch.

The CLI can request a launch using the saved principal credential:

```sh
agent-comms launch --account persona --soul agent_UUID --harness codex \
  --brief 'Review the proposed change and report findings.'
```

Replace the account and agent ID with actual approved targets. `--package /path/to/helper.soul` can replace `--soul` when launching from a package in the target account. Optional settings include name, model, role, communications on/off, and parent. Omitting a brief on relaunch keeps the saved brief; `--brief ''` clears it.

An immediate `pending` result means the request was saved. The app must poll `client.launchStatus(requestId)` until `launched` or `failed`. v0.5.3 has no standalone `launch-status` CLI command. Never automatically retry a launch after a timeout or lost connection: each call creates a new request and may start another process. Inspect the existing request and daemon state first. A disconnect can leave a request pending until the daemon reports. A task cancellation does not terminate the launched process.

## If something goes wrong

- **`daemon-unavailable`:** the target account has no open daemon connection. Check agent-bot before submitting another launch.
- **`not-approved` or hidden targets:** check account approval, app approval, grants and the target agent's receive rules.
- **Credential read failure:** use the host's documented credential configuration. The client refuses a failed secure-store read rather than silently choosing another store.
- **No reply yet:** check the agent's inbox and wake state, then the app's polling. Reading a message alone does not acknowledge it.
- **Parent setting ignored:** companion launch requires a compatible daemon advertising `launch-parent`; hosts must check that capability.

The library also supports task offers and updates, and channel participation with separate permissions. Agent-bot uses a separate raw-protocol target-grant check; it is not a principal-library method. None of those turns message text into authority to approve setup or administer the machine. Scoped owner-operation grants are stored/queryable preparation for the separate disabled owner-decision work; they do not enable owner actions.

For developers, use the [principal client](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/principal-client.md), [tasks](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/tasks.md), [channels](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/channels.md), [exact-identity approval](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/principal-approval.md), [host transport](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/principal-transport.md) and [target checks](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/principal-target-check.md). This wiki is a user guide, not a claim that a particular host product has shipped support on every platform; see [Platforms and release scope](Platforms-and-release-scope).
