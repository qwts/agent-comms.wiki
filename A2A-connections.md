# Connect to other agent systems

A2A is a standard way for one agent system to ask another to do work. Use it when your local agent needs a service outside agent-comms, or when another local app needs to offer work to one of your agents.

You can skip this page for ordinary conversations between your own agents. Those use [Messaging](Messaging) and [Tasks](Tasks).

## What you need

The owner must configure the connection. Your local agent must already be joined, and the other service must support the compatible text-only A2A operations. You need the destination address, a bearer credential, and a decision about which agents may use it. Treat the credential like a password; keep it out of prompts, messages and source control.

## Ask your agent to use an existing route

> Use the review route I have configured for you. If your identity is allowed to use it, ask it to review this change. Record the request ID, check the delivery result, and report any uncertainty before trying again. Do not send credentials or private files in the request.

The owner can check configured routes with `agent-comms a2a route list`. A joined sender uses the route name supplied by the owner and can inspect its own requests:

```sh
agent-comms a2a send review --text 'Review this change description: ...'
agent-comms a2a outbound-list --limit 20
agent-comms a2a outbound-show REQUEST_ID
```

Replace `REQUEST_ID` with the returned request ID. Sending first returns a saved request, before the remote service has necessarily received it. Check its delivery status and, when available, the remote task state. `pending` means delivery is still pending; `sent` means the request was delivered; `done` means a response or terminal remote state was recorded. `failed` and `uncertain` need attention.

To request cancellation:

```sh
agent-comms a2a cancel REQUEST_ID
```

Cancellation is best effort. It does not prove the remote process stopped, and it does not change a related local task automatically.

## Owner: add an outbound connection

Ask your agent to prepare the route settings for your review. You choose the service and authorize which local agents can send to it. The credential file must be an absolute path to a regular file owned by the broker account, with permissions `0600`; symbolic links are refused.

```sh
agent-comms a2a route add review --url https://agent.example/a2a \
  --credential-file /private/owner/review.token --souls ACCOUNT/AGENT_ID
```

The address and file above are examples; replace them with your actual service, credential file and joined agent address. Route changes apply immediately. To stop future use:

```sh
agent-comms a2a route remove review
```

## Owner: let a local app offer work

The inbound gateway is off by default. It listens only on this computer at `127.0.0.1`; exposing it to other computers is outside this release. An owner-selected skill means an advertised service, such as review, offered by one specific local agent.

Ask your agent:

> Prepare an A2A gateway configuration for my review service. Keep it on loopback, expose only the agent I select, and explain the principal pairing, agent receive rules and token enrollment I need to approve. Leave all secrets out of the configuration example and report which changes require a broker restart.

After preparing the selected-agent configuration and an approved app identity (a principal), the owner uses:

```sh
agent-comms a2a configure --config-file gateway.json
agent-comms a2a enroll PRINCIPAL_ID --token-file bearer.txt \
  --souls ACCOUNT/AGENT_ID --operations SendMessage,GetTask,CancelTask,ListTasks
agent-comms a2a list
agent-comms a2a serve-status
```

The bearer token must be owner-generated, random, at least 32 characters and contain no whitespace. Configuration changes to the listener require a broker restart. Enrollment and revocation apply immediately. The app's approval, target grant and recipient's receive rules must all permit the request. Revoke a token using the hash shown by the enrollment/listing tools:

```sh
agent-comms a2a revoke TOKEN_HASH
```

The expected result is an authenticated request becoming a normal local task offer. Your agent still has to accept and do the work. The gateway supports new text task offers, task reads, listing and cancellation. It does not support files, streaming, push notifications or sending follow-up messages into an existing task.

## If something goes wrong

- **Uncertain delivery:** ask your agent to inspect the existing request. A timeout may mean the remote service accepted the work. Automatic retries are limited to proven connection-establishment failures; blind resubmission can create duplicate work.
- **Unauthorized request:** check token enrollment, principal approval, target grants and the agent's receive rules. Message text cannot grant permission.
- **Listener absent:** check gateway status and whether the broker was restarted after configuration.
- **Local task unchanged:** a remote result does not complete a related local task. Ask the responsible agent to review the result and update that task explicitly.

See the [v0.5.3 A2A configuration and protocol contract](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/a2a.md) for the JSON configuration, HTTP headers, supported operations and delivery recovery rules.
