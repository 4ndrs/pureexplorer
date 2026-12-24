# Working on PureExplorer

PureExplorer is an experiment. Start with the [map](https://github.com/4ndrs/pureexplorer/issues/1), [domain](docs/agents/domain.md), [issue tracker](docs/agents/issue-tracker.md) and [triage labels](docs/agents/triage-labels.md). Resolve design questions with the owner before turning them into implementation issues.

## Checks

There is no application build yet. Check Markdown links, run `git diff --check` and review workflow changes. Document build and platform checks alongside the first executable target. Test observable behavior first and verify a regression test fails before fixing a bug.

Use synthetic media and isolated settings. Keep personal paths, server names, credentials and diagnostic logs private. Distinguish source research, simulated tests and owner observations on real hardware.

## Changes

Verify the destination is `4ndrs/pureexplorer`. Inspect existing branches and worktrees. Isolate concurrent work and preserve unrelated edits. Use one implementation issue per feature branch and PR. Stage only the intended files and sign clean Conventional Commits with `git agent-commit`. No additional trailers, force pushes or direct pushes to the default branch.

Include the closing issue reference, behavior, checks, limitations and pending manual tests in the PR. Keep incomplete work in draft. Apply `needs-testing` after checks pass. Only the owner applies `tested` or `changes-requested`. Remove `tested` before revising a head. Verify approval for the exact head and current CI before merging. Merge only with explicit instruction. Tags, releases and publication require separate authorization.
