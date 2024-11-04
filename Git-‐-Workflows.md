Centralized Workflow:

- All changes are committed to a single `main` branch

Feature Branch Workflow:

- Has multiple `feature` branches that branched from `main`
- Changes are commited to `feature` and then merged to `main`

Gitflow Workflow:

- Has `develop` branch beside `main` branch
- Also has feature branches, but branches from and merges to `develop`
- For each release, a release branch is branched from `develop`
- Release-related changes are committed only to release branches
- When releases are ready, release branches are merged to both `main` and `develop`
- For each hotfix, a hotfix branch is branched from `main`
- Hotfix changes are committed only to hotfix branches
- When hotfixes are done, hotfix branches are merged to `main`