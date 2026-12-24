# GitHub Issues

Use `gh repo view --json nameWithOwner,hasIssuesEnabled` to verify `4ndrs/pureexplorer`. Read the full issue and comments before acting. Use GitHub Issues for requests and specifications. Use PRs to review changes.

## Wayfinding operations

Start with [Plan the first PureExplorer experiment on a large SMB share](https://github.com/4ndrs/pureexplorer/issues/1). The map has the `wayfinder:map` label. Create one sub-issue per decision with `gh issue create --parent "$map"` and one Wayfinder type label. Wire native dependencies with `gh issue edit "$child" --add-blocked-by "$blocker"` after creation. Keep open questions in sub-issues and the decision index in the map.

Find open, unclaimed questions with no remaining blockers in map order.

```sh
map=1
gh api --paginate "repos/4ndrs/pureexplorer/issues/$map/sub_issues" \
  --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | [.title, .html_url] | @tsv'
```

Claim a question with `gh issue edit "$child" --add-assignee @me` before work. Follow Wayfinder for the assigned type. Record research on a signed `research/<topic>` branch with a permanent link to the findings. These branches have no PR and are never merged.

Post the answer with `gh issue comment`, close with `gh issue close` and add a single linked summary under Decisions so far. Re-read the map before editing it. Discuss human decisions with the owner. Work through one decision per session except for parallel research.

## Implementation

When a spec is ready, create a parent issue and split it into observable changes with acceptance criteria. Set the parent and native blockers, apply a [triage label](triage-labels.md) and start only authorized, unblocked work.
