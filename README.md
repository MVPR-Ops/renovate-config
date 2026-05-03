# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for MVPR-Ops and personal repos.

## Usage

In any repo where the Renovate GitHub App is installed, add a `renovate.json` at the root:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>MVPR-Ops/renovate-config"]
}
```

That's it. The repo inherits all rules from `default.json` here.

## What the preset does

- Runs weekly on Monday morning (Europe/London).
- Groups all dev dependency minor + patch updates into one PR; auto-merges when CI passes.
- Groups all production patches into one PR; auto-merges when CI passes.
- Groups production minor updates into one PR for manual review.
- Opens separate PRs for major updates to Next.js, React, and the AI SDK so the changelog gets read.
- Refreshes lockfiles weekly.
- Maintains a "Dependency Dashboard" issue in each repo summarising state.

## Tuning

Edit `default.json` here. All consumer repos pick up changes automatically on the next Renovate run.

To override per-repo, add rules in that repo's `renovate.json` after the `extends`.
