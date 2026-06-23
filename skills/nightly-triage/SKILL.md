---
name: nightly-triage
description: >
  Route odh-dashboard nightly test failures to the correct scrum team.
  Parses build notifications, matches test names against a routing table,
  and generates a triage message with correct Slack user group mentions.
  Eliminates the "too many scrum teams" routing friction.
user-invocable: true
argument-hint: "[SLACK_URL] [--update-routing]"
allowed-tools:
  - Read
  - Write
  - Glob
  - Grep
  - Bash
  - Agent
  - mcp__slack__get_thread
  - mcp__slack__get_channel_history
  - mcp__slack__post_message
  - mcp__atlassian__jira_search
---

# nightly-triage — Route Dashboard Test Failures to Owning Teams

## Problem

The `odh-dashboard` repo has 6+ scrum teams (razzmatazz, monarch, crimson, purple,
green, zaffre, onyx) sharing one codebase. When nightly e2e tests fail, the person
triaging must manually figure out which team owns each failing test. This is
error-prone — people tag the wrong team, tests go unowned, and fixes stall.

## What This Skill Does

1. Reads a nightly build notification (from Slack URL or pasted text)
2. Extracts failed test names
3. Matches each test against a routing table (`data/test-routing.yaml`)
4. Groups failures by owning scrum team
5. Generates a Slack-ready triage message with correct `<!subteam^ID>` mentions

## Arguments

- `SLACK_URL` (optional) — A Slack thread URL containing the nightly build notification.
  If omitted, prompt the user to paste the build output directly.
- `--update-routing` — Scan the `odh-dashboard` Cypress test directory and suggest
  additions/corrections to the routing table. Does not modify the table without approval.

## Instructions

### Step 1 — Get the build notification

**If a Slack URL is provided:**

Parse the URL to extract `channel_id` and `thread_ts`:
- URL format: `redhat-internal.slack.com/archives/{channel_id}/p{ts_no_dot}`
- Convert timestamp: strip `p`, insert `.` after 10th digit
- If `thread_ts` is in query params, use that for the thread root

Fetch the thread:
```
mcp__slack__get_thread(channel_id, thread_ts)
```

**If no URL is provided:**

Ask the user to paste the build notification text. Accept raw Jenkins output,
the bot's formatted Slack message, or an AI-generated analysis like Fede's agent produces.

### Step 2 — Extract failed test names

Parse the build output for test failure information. Look for:
- Test names in backticks or code blocks (e.g., `testArchiveModels`)
- "FAILED" or "failed" markers
- Cypress test result summaries
- Grouped failure clusters (from AI-generated analysis)

Build a list of failed test names. Also extract:
- Build number and Jenkins URL (if present)
- Cluster name
- Operator version
- OCP version
- Flaky tests (passed on retry) — note these separately

### Step 3 — Route failures to teams

Read the routing table from `data/test-routing.yaml` (relative to this skill's directory).

For each failed test name:
1. Match against `routing[].pattern` entries in order (first match wins)
2. Simple glob matching: `*` matches any characters
3. Case-insensitive matching
4. Record the matched team, area, contacts, and notes

If a test matches `cross_team.*`, look up the cross-team entry for additional context
(backend component, common root causes).

If a test matches `UNKNOWN`, flag it for manual routing and suggest checking the test
file path in `odh-dashboard/packages/cypress/` to determine the owning area.

### Step 4 — Check for breaking PRs (optional but recommended)

For each failure cluster, check if the build notification or AI analysis mentions
a suspect PR. If so, look up who merged it — this often reveals the correct team
even when the routing table says `cross_team` or `TBD`.

Heuristic: if a PR was merged by someone on team X, and the test broke in the
build immediately after, team X likely owns the fix.

### Step 5 — Generate triage message

Group failures by owning team and produce a Slack-formatted triage message.

**Format:**

```
:rotating_light: *Nightly Triage — Build #{number} — {date}*
Cluster: `{cluster}` | Operator: `{operator}` | OCP: `{ocp_version}`

*{Team A}* — <!subteam^{slack_group_id}> ({N} failures)
• `testName1` — {one-line description of failure}
• `testName2` — {one-line description of failure}
:point_right: Suspect: {PR link if known}

*{Team B}* — <!subteam^{slack_group_id}> ({N} failures)
• `testName3` — {one-line description of failure}

*Cross-team / Unrouted* ({N} failures)
• `testName4` — {one-line description}. Routing: check {suggestion}

:recycle: *Flaky (passed on retry):* `test1`, `test2`
```

**Rules for the triage message:**
- Always include the `<!subteam^ID>` mention so the right team gets notified
- If `slack_usergroup` is missing from the team entry, note it: `(Slack group TBD — manual tag needed)`
- For cross-team items, name both the dashboard area and the backend component
- Include suspect PRs inline when known
- Keep descriptions to one line per test — link to Jira if a tracking ticket exists
- Note stale operator images if the analysis mentions them (common root cause)

### Step 6 — Present for approval

Show the generated triage message to the user. Ask:
- **Post to channel** — send via Slack MCP
- **Copy only** — user will paste manually
- **Edit first** — user wants to modify before sending

If posting to Slack, use `post_message` to the thread (if routing from an existing
thread) or to the team channel (e.g., `team-openshift-ai-devel` C05SMJ09DD2).

---

## Update Routing Mode (`--update-routing`)

When invoked with `--update-routing`:

1. Clone or pull `opendatahub-io/odh-dashboard` (shallow, latest main)
2. Scan `packages/cypress/cypress/tests/` for test files
3. Extract test function names (look for `it('testName'` or `it("testName"` patterns)
4. Cross-reference against the current routing table
5. Report:
   - **Unrouted tests** — test names with no matching routing pattern
   - **Stale patterns** — routing entries whose patterns match no current test
   - **Suggested additions** — infer team from test file path/directory structure
6. Present suggested changes for user approval before writing

---

## Routing Table Schema

The routing data lives in `data/test-routing.yaml`. Key sections:

### `teams`
Each dashboard scrum team with:
- `label` — Jira scrum label (e.g., `dashboard-razzmatazz-scrum`)
- `slack_usergroup` — Slack user group ID for `<!subteam^ID>` mentions
- `manager` — team manager name
- `channel` — team's Slack channel ID
- `areas` — list of dashboard feature areas this team owns

### `cross_team`
Components that span dashboard + backend teams:
- `dashboard_area` — the dashboard feature area
- `backend_component` — the Jira component for the backend team
- `notes` — common root causes and routing hints

### `routing`
Ordered list of test name pattern → team mappings:
- `pattern` — glob pattern matched against test names
- `team` — team key (from `teams`) or `cross_team.{key}`
- `area` — dashboard area label
- `contacts` — kerberos IDs of primary contacts
- `notes` — context for the triager

---

## Examples

### Route from a Slack thread

```
/nightly-triage https://redhat-internal.slack.com/archives/C05SMJ09DD2/p1782209656767239
```

### Route from pasted text

```
/nightly-triage
> (paste build notification)
```

### Update the routing table

```
/nightly-triage --update-routing
```
