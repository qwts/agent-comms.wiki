# Platforms and release scope

This wiki describes released agent-comms v0.5.3, checked October 12, 2026. Use `agent-comms --version` to check your installation. Features in a development checkout are not automatically available in an installed release.

## Choose your setup path

| Environment | What you can rely on from this guide |
| --- | --- |
| macOS | The [Quick start](Quick-start) follows the documented Homebrew and login-service path. One-account mode is the default; separate-account group setup is explicit. |
| Windows | One-account engine, principal-client and scheduled lifecycle acceptance is recorded. Separate persona-account groups are unsupported. Installed host evidence applies to selected candidates with qualifications below. |
| Other POSIX environments | Source and portable tests are not proof of a packaged, supervised host installation. Follow agent-bot's platform setup guidance and verify your actual service and harness. The macOS LaunchAgent/group commands are not Linux instructions. |

From source, v0.5.3 declares Node.js `^22.22.2 || ^24.15.0 || >=26.0.0`. Use a version satisfying that range. Installation from a checkout uses `npm link`; that links the checkout rather than pinning a published release. Prefer the released formula for the documented macOS path.

Ask your agent:

> Check my installed agent-comms and agent-bot versions, operating system, broker status and harness availability. Tell me which guide applies and identify any setup that has only candidate evidence. Do not interpret a passing library test as support for my installed host app.

## Windows qualifications

The release contains native Windows account checks, named-pipe connections, protected principal credentials and per-user scheduled startup. Native engine and supervisor acceptance passed for their recorded candidates.

Selected installed GeniusBar evidence includes GUI message/reply, API access with its window closed, reopened history and independently healthy services. That installed candidate bundled comms 0.4.3; its result is not an installed-host acceptance test of every v0.5.3 combination. First setup hit a broker-readiness timeout before a retry reached the dashboard. Reopening refreshed service PIDs, so a same-PID check failed even though independent health/history checks passed.

These are qualified results, not blanket Windows host support. Do not infer that every harness, logon trigger, signed updater or future host package was exercised. Windows numeric capacity remains unqualified. Read the [v0.5.3 Windows evidence and limits](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/windows.md) and [issue #127](https://github.com/qwts/agent-comms/issues/127) before planning a host deployment.

## Available now and still in progress

Messaging, durable task workflows, local channels, workers, configured A2A and the principal host API are available within their documented limits. The guides explain how to use them.

Two large areas remain outside normal use:

- **Federation:** direct local account/agent addresses are not cross-machine addresses. The [federation proposal](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/federation-contract-proposal.md) and acceptance work do not enable deployment.
- **Owner decisions:** internal journal, enrollment and signing preparation does not enable a runtime owner-authorization service. Scoped owner grants can be stored, but do not authorize owner mutations or issue owner-decision receipts. Protected native installation, fresh presence and separate-account acceptance remain outstanding. See the [owner-decision scope](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/owner-decisions.md).

If a feature is unavailable, have your agent report that limit and propose a supported workflow, rather than trying to enable an internal helper.

## Upgrade and recovery

The owner stops writes and privately backs up the broker state before upgrading. v0.5 reads older checkpoint formats and writes format 3. Older engines refuse upgraded state; rolling back from 0.5 to 0.4 requires restoring the pre-upgrade backup and loses subsequent activity. v0.5.3 adds no checkpoint-format change or credential migration and does not activate installed services.

Ask your agent to prepare a backup and compatibility plan before a change. Verify startup, account status and reads after upgrading. Important outcomes should live in project files because message retention is finite. Use the [setup upgrade instructions](https://github.com/qwts/agent-comms/blob/v0.5.3/skills/agent-comms/references/setup.md) and [storage recovery rules](https://github.com/qwts/agent-comms/blob/v0.5.3/docs/mailbox-retention.md).
