# Unleash GitHub Workflows

Shared GitHub workflow configuration for Unleash repositories.

This repository is used to keep reusable workflow-related assets and branch-specific workflow support in one place.

## Workflows

### `.github/workflows/auto-assign-pr-author.yaml`

Assigns human authors to their own pull requests from branches in the same repository.
Forks, bots, and pull requests with existing assignees are skipped.
The workflow uses the GitHub CLI with the caller's pull request write permission.

```yaml
name: Auto Assign Author

on:
  pull_request:
    types: [opened, reopened]

permissions:
  pull-requests: write

jobs:
  assign-author:
    uses: Unleash/.github/.github/workflows/auto-assign-pr-author.yaml@main
```

### `.github/workflows/npm-release.yml`

Reusable release workflow for publishing packages to npm and creating the matching GitHub release.

The `v3-yarn-branch` branch supports Yarn-based release workflows for this file. Use this branch when a repository still needs the v3 Yarn release flow.

### `.github/workflows/add-item-to-project.yml`

Adds newly opened issues and pull requests to the Unleash GitHub project board.
Pull requests from forks are skipped, because their runs get no secrets.
The workflow uses the `ADD_TO_PROJECT_PAT` secret. Dependabot pull requests only get Dependabot secrets, so the organization also needs `ADD_TO_PROJECT_PAT` as a Dependabot secret.

```yaml
name: Add new item to project board

on:
  issues:
    types: [opened]
  pull_request:
    types: [opened]

jobs:
  add-to-project:
    uses: Unleash/.github/.github/workflows/add-item-to-project.yml@main
    secrets: inherit
```

## GitHub Templates

- `.github/ISSUE_TEMPLATE/` - issue forms for bugs and feature requests.
- `.github/pull_request_template.md` - shared pull request template.
- `.github/stale.yml` - stale issue and pull request configuration.
- `profile/README.md` - GitHub organization profile content.

## Notes

- Keep workflow changes small and easy to audit.
- Prefer updating the relevant support branch when behavior differs between release flows.
