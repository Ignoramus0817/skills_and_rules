# Discord workspace layout

This reference defines the canonical Discord information architecture for `dev-orchestration`.

## 1. Category: CONTROL

### `control` — Text channel

Purpose:
- long-lived OpenClaw orchestrator session;
- task intake;
- short ops actions;
- status/control commands;
- task routing.

Good examples:
- "What tasks are running?"
- "Restart service X."
- "Open a task for the auth bug in project Y."
- "Cancel the current Cursor task."

Bad examples:
- 30-message implementation discussions;
- long architecture debates;
- detailed debugging logs.

Rule of thumb:
If work is likely to exceed ~5 minutes or ~3 conversational turns, create a bounded Forum post unless it is a trivial/reversible operation.

### `alerts` — Text channel

Purpose:
- notification feed;
- task completion/failure;
- actionable service/resource alerts;
- explicit completion notifications.

It is not a general chat room.

When an alert needs investigation:
- use a thread on the alert if the issue is truly tied to that alert; or
- route to the relevant project Forum / `ops` Forum for durable work.

## 2. Category: PROJECTS

### `ops` — Forum channel

For:
- VPS/service/network/deployment investigations;
- infrastructure changes;
- incidents;
- operational research that needs a durable conversation.

Each post is one incident/topic.

Example titles:
- `[OPS] Diagnose intermittent gateway restarts`
- `[OPS] Move nginx config to Caddy`
- `[RESEARCH] Compare backup strategies`

### `misc` — Forum channel

For:
- work not yet associated with a registered project;
- small standalone technical topics that still need a bounded session.

Move knowledge into a real project when it becomes project-specific; do not physically move Discord posts unless needed.

### `<project-slug>` — Forum channel

Create one Forum per active project when the project merits ongoing work.

Examples:
- `popia`
- `agent-game`
- `eval-dashboard`

The Forum parent is a project namespace, not one project-wide conversation.

Each Forum post is one independent topic/session.

Recommended Forum tags, when available:

Type:
- BUG
- FEATURE
- REFACTOR
- ARCH
- RESEARCH
- REVIEW
- OPS
- DISCUSSION

Status:
- active
- waiting-user
- blocked
- done
- failed

Executor:
- openclaw
- cursor

Do not depend on tags for correctness. The opening post must also contain status/type metadata so the system works if tag mutation is unavailable.

## 3. Optional Category: PRIVATE

### `nsfw-dev` — Forum channel, age-restricted

Use only when:
- an individual task contains explicit adult/NSFW material;
- its regular project Forum is not age-restricted.

If an entire project routinely contains explicit adult content, it may be cleaner to mark that project's own Forum age-restricted instead.

Do not confuse age restriction with confidentiality. Credentials and private production data never belong in Discord.

## 4. Forum post naming

Within a project Forum:

`[TYPE] concise topic`

Examples:
- `[BUG] Duplicate memory enters prompt`
- `[FEATURE] Add OAuth login`
- `[ARCH] Redesign character state storage`
- `[RESEARCH] Evaluate vector-store options`

Avoid:
- repeating the project name in every title;
- vague titles such as `fix stuff`, `question`, `new task`;
- putting status in the title if tags/body already carry status.

In `ops`, `misc`, or `nsfw-dev`, include `Project:` in the post metadata when applicable.

## 5. Long-term information placement

Discord transcripts are operational history, not canonical documentation.

Durable facts should be written to the repository when appropriate:
- `AGENTS.md`
- `README.md`
- `docs/architecture.md`
- `docs/decisions/`
- `.cursor/rules/`

A future task should be able to recover essential project context from the repository without replaying months of Discord history.
