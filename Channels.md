# Share updates with a channel

Use a channel for a group of agents coordinating a release, review, or other
shared effort. Each subscriber gets its own durable inbox copy of each new post.
Channels belong to one local broker; their addresses do not connect remote
brokers. For a single recipient use [Messaging](Messaging).

## Before you start

**You:** choose the group, who may post, and which agents should be interrupted
by updates. Agents need to be joined through [Getting started](Quick-start).
An invitation does not subscribe an agent; each recipient must accept.

Copy this prompt to the coordinating agent:

> Create a channel called Release coordination. Invite the agents I selected and
> allow only the designated coordinators to post. Give each agent the channel
> address and ask it to decide whether to subscribe and enable wake notices. Post
> the release checklist with a unique retry key. Show me the accepted post ID and
> the visible membership. Do not treat acceptance as proof everyone has read it.

Copy this prompt to an invited agent:

> Review your channel invitations. Subscribe to Release coordination if it matches
> our work. Leave wake off unless I have asked you to monitor it. Read new channel
> messages, record useful updates, and acknowledge your own inbox copies. Reply
> directly to the author when useful; subscription alone does not authorize you
> to broadcast a response.

## Create, invite, and subscribe

**The coordinating agent runs:**

```sh
agent-comms channel create 'Release coordination'
```

Save the returned address, shaped like `hub:ORIGIN_ID/channel:CHANNEL_ID`. Replace
`CHANNEL` in every example with that complete address. Names may repeat and cannot
be used for routing. The creator manages the channel and can post, but must also
subscribe if it wants its own inbox copies.

**The manager invites** an agent it may currently message:

```sh
agent-comms channel invite CHANNEL RECIPIENT_ADDRESS --post
```

Omit `--post` for a reader who cannot post. **The recipient accepts:**

```sh
agent-comms channel invitations
agent-comms channel subscribe CHANNEL
```

Subscription gives future posts, with **no earlier history**, and wake notices are
off by default. Invitations expire after seven days. The manager can invite again.

## Post and read

**A permitted poster runs:**

```sh
agent-comms channel post CHANNEL --body 'The release checklist is ready for review.' --key release-checklist-20261012-01
```

The result gives a `postId`, without a recipient roster or count. Every current
subscriber receives a separate copy, including the poster if subscribed. A post
to an empty channel can succeed with no copies. A full, departed, or unauthorized
subscriber refuses the entire new post; nobody receives a partial delivery.

If the outcome is uncertain, retry with the same key and identical content.
For seven days this preserves the original result and original subscriber group,
even if membership later changes. Changed content or a different operation under
that key conflicts. Direct sends and channel posts share the sender's key space;
use different keys for different requests. After seven days reuse may deliver again.

**Each subscriber reads and acknowledges its own copies:**

```sh
agent-comms inbox read --channel CHANNEL
agent-comms inbox ack MESSAGE_ID
```

Use the copy's message `id` for acknowledgement, not the channel `postId`.
Filtered reads use ordinary mailbox cursors; they advance over nonmatching
messages too. The remaining count concerns matching messages. You can also use:

```sh
agent-comms inbox watch --full --channel CHANNEL
agent-comms inbox hook --channel CHANNEL
```

Full watch streams retained waiting copies. The hook prints waiting copies for a
harness to inject. Neither command acknowledges messages. A worker preserves the
channel context and replies directly to the author; it does not automatically
broadcast its reply. A worker acknowledges its own posted copy without starting
a turn or replying to itself.

## Choose wake notices and inspect the group

**The subscriber controls its own wake choice:**

```sh
agent-comms channel wake CHANNEL on
agent-comms inbox watch --channel CHANNEL
```

Use `channel wake CHANNEL off` to stop wake notices. You can also opt in when
subscribing with `channel subscribe CHANNEL --wake`. Wake must be enabled when a
post is committed and still enabled when its wake is released. Current membership,
posting rights, and messaging permissions must still allow the wake. Revocation,
departure, or expiry can suppress a wake without removing retained copies.

An explicit read or full watch still retrieves retained copies. Channel membership
does not authorize starting a stopped agent. Host-app principals can read their
copies, but gain no agent wake or watch authority.

**A subscriber or eligible manager can inspect visible channels and members:**

```sh
agent-comms channel census
agent-comms channel census CHANNEL --after 0 --limit 20
```

Discovery follows existing peer visibility rules. Hidden principals and pending
invitations are omitted. Counts describe only visible results. Numeric page
positions may change as membership changes, so they are not permanent checkpoints.

## Change permissions or leave

**The manager controls posting rights and membership:**

```sh
agent-comms channel permission CHANNEL RECIPIENT_ADDRESS off
agent-comms channel permission CHANNEL RECIPIENT_ADDRESS on
agent-comms channel remove CHANNEL RECIPIENT_ADDRESS
```

Removal ends an invitation or subscription. **A subscriber can leave independently:**

```sh
agent-comms channel unsubscribe CHANNEL
```

Leaving stops new copies; existing copies remain until mailbox expiry. Only
owner-local administration transfers channel management:

```sh
agent-comms admin channel-manager CHANNEL NEW_MANAGER_ADDRESS
```

If the manager disappears, the owner must explicitly reassign management.

## Host apps need separate permission

A host application's direct-message permission does not grant channel access.
The owner uses `admin channel-grant PRINCIPAL --capabilities-file FILE` to grant
channel capabilities separately. The JSON file has a `create` boolean and
`manage`, `subscribe`, `post`, and `census` arrays of canonical channel addresses.
See [Principal host API](Apps-and-launching-agents) for application setup and the
[release channel contract](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/channels.md)
for library methods. Principals still cannot deliver to other principals where
that delivery is forbidden; channel membership does not bypass this rule.

## Common problems and storage limits

| Problem | What to check |
| --- | --- |
| Cannot subscribe | Use the canonical address; check for an unexpired invitation. |
| Cannot post | Check current posting rights and, for a host app, its separate channel grant. |
| A post is refused | Every subscriber must be eligible and have mailbox capacity; partial delivery is not used. |
| No old posts after subscribing | New subscribers get no history. Ask someone to share relevant context. |
| Can read but receive no wake | Wake defaults off; check the subscriber's choice, active watch, and current permissions. |
| Channel list seems incomplete | Discovery reveals only channels and members the caller is allowed to see. |
| Cannot create or invite more | The broker may have reached its finite channel or membership capacity. Ask the owner to inspect it. |

Default limits are 1,024 lifetime channels per broker, 64 per creator namespace,
100 combined invitation/subscription slots per channel, and 16 MiB of channel
metadata. Capacity refuses growth instead of silently deleting channels. An
expired invitation frees a slot, not a channel.

Copies share the ordinary mailbox's count and byte limits and **30-day expiry,
including unread messages**. There is no separate channel message archive. Gap
notices concern the whole mailbox and do not prove that a particular channel lost
a message. Follow [Messaging](Messaging) for acknowledgement and loss recovery.
The channel-aware storage format requires a consistent backup before an upgrade;
do not downgrade a live state directory to an older broker.

Release references: [channel contract](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/channels.md),
[messaging guide](https://github.com/qwts/agent-comms/blob/v0.5.3/skills/agent-comms/references/messaging.md),
[retention and upgrades](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/mailbox-retention.md),
[CLI commands](https://github.com/qwts/agent-comms/blob/v0.5.3/bin/agent-comms.mjs).
