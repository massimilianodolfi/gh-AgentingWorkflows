---
name: Weekly Report Status
description: Publish a concise report of repository activity from the previous seven days.
intent: Give repository maintainers a concise view of recent commit, issue, and pull request activity.
engine: copilot
on:
  schedule: weekly on monday
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
  copilot-requests: write
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
network:
  allowed: []
safe-outputs:
  create-issue:
    title-prefix: "[weekly-report] "
    max: 1
strict: true
model-routing: false
---

# Weekly Report Status

At the start of each run, define the reporting window as the previous seven days in UTC, ending at the run start time. Include activity at or after the window start and before its end.

Review repository commits on the default branch by commit timestamp, issues created or updated during the window, and pull requests created or updated during the window. Keep issues and pull requests in their own categories, and do not count pull requests as issues. Paginate read queries as needed so the report covers the full window. Summarize each item once with its title or message, number or short SHA, status where applicable, and a link.

Create one new issue using the configured `create-issue` safe output. Title it with the configured prefix followed by "Activity report" and the UTC date range. Keep the report concise, with separate sections for commits, issues, and pull requests; state "No activity" in any empty section. If all three sections are empty, clearly state that no activity occurred during the reporting window. Do not omit the issue when the window has no activity.
