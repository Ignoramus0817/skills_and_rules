# dev-orchestration installation

This folder is directly installable as a local OpenClaw Skill.

## Prerequisites

Before enabling this skill, verify:

```bash
openclaw plugins install @openclaw/acpx
openclaw config set plugins.entries.acpx.enabled true
/acp doctor
```

Cursor CLI must be installed and authenticated on the Gateway host.

The skill is gated on:
- Linux
- Discord enabled
- ACPX plugin enabled
- either `cursor-agent` or `agent` on PATH

## Install from a local folder

Upload/extract this `dev-orchestration` folder to the VPS, then:

```bash
openclaw skills install ./dev-orchestration --as dev-orchestration
openclaw skills info dev-orchestration
openclaw skills list
openclaw gateway restart
```

If your active workspace already directly contains this directory at:

```text
~/.openclaw/workspace/skills/dev-orchestration/
```

OpenClaw can discover it without `skills install`; restart the gateway or start a fresh chat session after changes.

## First run

From `#control`:

```text
/skill dev-orchestration bootstrap
```

Ask it to:
1. audit the current Discord server;
2. create/reuse CONTROL and PROJECTS structure;
3. initialize `dev-orchestration.yaml`;
4. register one test project;
5. do a dry-run routing example before enabling autonomous channel creation.

Then:

```text
/skill dev-orchestration audit
```

## Recommended first test

In `#control` say:

```text
Register my project test-app at /home/agentdev/code/test-app, then create a task to inspect its architecture. Do not edit code.
```

Expected:
- a project Forum is created/reused;
- a structured Forum post is created;
- control receives only a short routing acknowledgement.

For interactive Cursor coding, open that post and reply `start`. The post session should then bind Cursor to the exact thread.

## Why the `start` handshake exists

OpenClaw can create a Forum post from `#control`, but that post is a different conversation. A plain Skill should not pretend it can always perform an atomic cross-conversation ACP bind into a thread it just created.

The reliable workflow is:
`control -> create Forum post -> user opens/replies start -> thread session binds Cursor`.

If you later want truly zero-touch:
`control -> create post -> bind Cursor -> stream there`
without the one-message handshake, implement a small OpenClaw plugin/hook that owns task creation and conversation binding deterministically.
