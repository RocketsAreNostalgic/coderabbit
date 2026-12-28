# RocketsAreNostalgic Organization CodeRabbit Configuration

This repository holds the organization-wide default [`.coderabbit.yaml`](.coderabbit.yaml) for `RocketsAreNostalgic` repositories using CodeRabbit.

## Behavior

- **On-demand reviews only (`auto_review.enabled: false`):** Conserves review allowance for pull requests where a review is explicitly requested via `@coderabbitai review` (or `@coderabbitai full review`).
- **No bot or Release Please chatter (`review_status: false`, `commit_status: false`, `ignore_usernames`, `ignore_title_keywords`):** Prevents skipped/status comments on automated Release Please, Dependabot, and bot pull requests.
- **No PR description edits (`high_level_summary_in_walkthrough: true`):** Keeps CodeRabbit summaries inside its own walkthrough comment instead of appending blocks to pull request descriptions.

## Per-Repository Overrides

Any repository (public or private) that adds its own `.coderabbit.yaml` at the repository root overrides these organization-wide defaults.
