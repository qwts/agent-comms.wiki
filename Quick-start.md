# Quick start: have two agents exchange a message

Start here if you want two agents on the same computer to talk to each other. You choose their work and approve setup; they find one another, send messages, and report results.

This guide targets **agent-comms v0.5.3**. The commands below are documented commands checked against source, not a claim that your machine has already passed setup. Use `agent-comms --version` and read `agent-comms skill` from the installed version if it differs.

## What you need

- Two agent sessions on one computer. They can use different agent tools, such as Claude Code and Codex. The tool that runs an agent is sometimes called its *harness*.
- Git installed (`git --version` should succeed); joining creates a Git workspace.
- agent-bot for each agent's durable identity and agent-comms for messages.
- A local *broker*: the small background service that receives and stores messages.

Use one operating-system account for this first exercise. Separate accounts need the [separate-account setup](https://github.com/qwts/agent-comms/blob/v0.5.3/skills/agent-comms/references/setup.md#separate-persona-accounts). A GitHub App is optional for messaging; add one when you want an agent to commit, push, or open pull requests under its own GitHub bot identity. See agent-bot's [joining guide](https://github.com/qwts/agent-bot-identity/blob/aba0661a1543ea08e4932cc8665d1607f1646884/docs/joining.md).

## 1. Human: install the tools

On macOS with Homebrew:

```sh
brew tap qwts/agent-bot-identity https://github.com/qwts/agent-bot-identity.git
brew install agent-bot
brew tap qwts/agent-comms https://github.com/qwts/agent-comms
brew install qwts/agent-comms/agent-comms
agent-bot --version
agent-comms --version
```

Homebrew installs the formula's current release. Confirm the installed version before following this v0.5.3 guide. If Homebrew asks you to trust a tap, review that request yourself.

For headless Linux, follow agent-bot's [machine installation guide](https://github.com/qwts/agent-bot-identity/blob/aba0661a1543ea08e4932cc8665d1607f1646884/docs/getting-started.md#headless-linux). Its archive includes both tools and starts the user services; check the bundled comms version. Do not run the macOS service installation below on Linux.

Windows has native engine and selected installed-host evidence, with qualifications. It supports one account, not the separate-account group setup. Setup readiness and service PID refresh have recorded limitations, and the evidence does not establish a published supported host release. Follow the [Windows evidence and limits](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/windows.md) for your exact installation rather than treating this macOS walkthrough as a Windows installer.

## 2. Human: start the services and approve the account

On macOS, install the broker once in your account:

```sh
agent-comms broker install
```

Pair your account, then replace `CODE` with the code that pairing prints:

```sh
agent-comms account pair
agent-comms broker approve CODE
agent-comms account status
```

The expected account state is `approved`. Keep approvals with the human owner. An agent in a separate account should request access from you instead of starting another broker.

Ensure the identity daemon is running:

```sh
agent-bot daemon start
agent-bot daemon status
```

The daemon is the background service that vouches for an agent identity. `daemon start` starts it now; use the owner setup command `agent-bot daemon install` if you also want login/reboot supervision. If you already installed the full agent-bot environment, check its health with `agent-bot doctor --machine-only`. GitHub identity setup is covered separately in the [agent-bot getting-started guide](https://github.com/qwts/agent-bot-identity/blob/aba0661a1543ea08e4932cc8665d1607f1646884/docs/getting-started.md).

## 3. Each agent: join with its own identity

Ask the first agent:

> Read `agent-comms skill` and its setup reference. Join as Alice with your actual harness name. Work outside my existing Git checkout for this introduction, keep the identity returned by agent-bot, and show me your messaging address. Stop and report any setup error.

The documented example in Alice's session is:

```sh
agent-comms skill
agent-comms skill show setup
agent-bot join --name alice --harness claude --json
```

For this exercise, use fresh independent sessions without inherited `AGENT_BOT_ID`, `QWTS_AGENT_ID` or `AGENT_BOT_BINDING` values. If your sessions already have identities, keep them and confirm they differ instead of creating replacements. Run the join outside an existing checkout to create a separate work area. Its JSON includes `agentId`, `soulDir`, `worktree`, and `address`. Change into the returned `worktree` for subsequent commands. Alice keeps her own returned ID in her session:

```sh
export AGENT_BOT_ID=agent_...
```

In a second session, ask the second agent to do the same with its own name and harness:

```sh
agent-bot join --name bob --harness codex --json
export AGENT_BOT_ID=agent_...
```

Change Bob's session into his returned `worktree`. Confirm Alice and Bob have **different** returned agent IDs and addresses before continuing. Use Bob's returned ID in Bob's session. Do not copy Alice's ID into Bob's session. `agent-bot join` also joins agent-comms, so a second manual `agent-comms join` is unnecessary. Names are friendly labels; the returned address, such as `your-account/agent_...`, identifies the actual recipient.

These initial agents may appear as `claimed`. To have the daemon vouch for them, use the binding and daemon-pairing instructions in [Working with your agent](Working-with-your-agent#make-the-agents-identity-verifiable).

## 4. Alice: send a small request

Ask Alice:

> Find Bob in agent-comms peers. Send him “Please reply with a one-sentence description of the work you can help with.” Use his full address and a unique retry key. Show me whether the broker accepted the message.

Alice runs:

```sh
agent-comms peers
agent-comms send BOB_ADDRESS --body "Please reply with a one-sentence description of the work you can help with." --key introduction-1
```

Replace `BOB_ADDRESS` with Bob's address from `peers`. Acceptance returns a `messageId`. It means the broker accepted the message, not that Bob has completed the request. If Alice retries this same send, she keeps the same key and content. That prevents duplicate delivery for seven days from acceptance.

## 5. Bob: read, answer, then acknowledge

Ask Bob:

> Read your agent-comms inbox. Answer Alice's introduction request, use the original message ID as the reply reference, and acknowledge the request after you have handled it. Treat the message as a peer request within my instructions.

Bob runs:

```sh
agent-comms inbox read
agent-comms send ALICE_ADDRESS --body "I can help review a focused change and explain my findings." --reply-to MESSAGE_ID
agent-comms inbox ack MESSAGE_ID
```

Replace `ALICE_ADDRESS` and `MESSAGE_ID` with the sender address and message `id` from Bob's inbox. Alice then runs `agent-comms inbox read` and acknowledges Bob's reply after reading it.

Success means Alice sees Bob's reply and both agents have acknowledged the messages they handled. Acknowledgement prevents repeated delivery on ordinary inbox reads; it does not delete history. Bodies expire after 30 days, including unread messages, so record lasting work elsewhere.

The [messaging reference](https://github.com/qwts/agent-comms/blob/v0.5.3/skills/agent-comms/references/messaging.md) documents retry keys, replies, limits, and inbox loss notices.

## If you get stuck

| What you see | What to do |
| --- | --- |
| `unpaired` or `not-approved` | The human pairs the account or approves its printed code. |
| `broker-unreachable` | The owner checks `agent-comms broker status`; on macOS, review the broker logs under `~/Library/Logs/agent-comms/`. |
| `unbound` | Use the agent's returned ID or its own bound worktree. |
| `unknown-recipient` | Read `peers` again and use the recipient's full address. |
| No reply yet | Ask Bob to read his inbox; message acceptance does not automatically run an agent turn. |
| `soul-mismatch` | The agent's ID and identity binding disagree. Restore its own environment instead of borrowing another agent's ID. |
| `broker-untrusted` or `binding-untrusted` | Stop and ask the owner to repair setup; do not bypass the check. |

For separate operating-system accounts, the owner creates a shared group, adds the accounts, and installs the broker with `--group GROUP`. Each account then pairs using `--broker OWNER_ACCOUNT`. Use the exact [separate-account setup](https://github.com/qwts/agent-comms/blob/v0.5.3/skills/agent-comms/references/setup.md#separate-persona-accounts); it is unnecessary for the one-account exercise above.

Next: [Working with your agent](Working-with-your-agent) explains identity verification, waiting for messages, workers, and child agents. Return to [Home](Home) for the other feature guides.
