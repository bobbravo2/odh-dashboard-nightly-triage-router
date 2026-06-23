# nightly-triage-router

Route `odh-dashboard` nightly e2e test failures to the correct scrum team.

## Problem

The `odh-dashboard` repo has 6+ scrum teams sharing one codebase. When nightly
tests fail, triaging to the right team is error-prone — people tag the wrong
Slack group, tests go unowned, and fixes stall.

## Solution

A test-name-to-team routing table (`data/test-routing.yaml`) and a Claude Code
skill that automates the routing.

## Usage

Install via the opendatahub-skills marketplace:

```
/plugin install nightly-triage-router@opendatahub-skills
```

Then invoke:

```
/nightly-triage https://redhat-internal.slack.com/archives/C05SMJ09DD2/p1782209656767239
```

Or paste build output directly:

```
/nightly-triage
```

## Updating the routing table

When tests are added, renamed, or moved between teams:

```
/nightly-triage --update-routing
```

This scans the `odh-dashboard` Cypress test directory and suggests additions
to the routing table.

## Contributing

The routing data in `skills/nightly-triage/data/test-routing.yaml` is the
source of truth. PRs welcome — especially from scrum leads who know their
team's test ownership.

## License

Apache-2.0
