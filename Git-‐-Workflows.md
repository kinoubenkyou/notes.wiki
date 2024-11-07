[Centralized workflow](https://www.atlassian.com/git/tutorials/comparing-workflows):

- Has a single `main` branch
- All changes are committed to `main`
- Allows centralized code base

[Feature Branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow):

- Has multiple `feature` branches that branched from `main`
- Changes are committed to `feature` branches and then merged to `main`
- Separates development from release
- Encapsulates development in branches

[Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow):

- Has multiple `feature` branches that branched from `develop`
- Feature changes are committed to `feature` branches and then merged to `develop`
- Has multiple `hotfix` branches that branched from `main`
- Hotfix changes are committed to `hotfix` branches and then merged to `main` and `develop`
- Has multiple `release` branches that branched from `develop`
- Release changes are committed to `release` branches and then merged to `main` and `develop`
- Allows pre-production environment through `develop`
- Separates changes dedicated for features, hotfixes and releases from each others

[Forking workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow):

- Is used beside Feature Branch or Gitflow workflow
- The official repository is copied into a new `forked` repository
- `forked/feature` branches are branched from `forked/main` or `forked/develop` branch
- `forked/feature` branches are pulled to the official repository's `main` or `develop`
- Allows contributors without write access to the official repositories

[Trunk-based Development](https://trunkbaseddevelopment.com):

- Has a single branch referred as the trunk
- Branching from the trunk is referred as cutting branches
- Commits directly to the trunk or to `feature` or `hotfix` branches
- `features` or `hotfixes` are branched from and merged to the trunk every 1-2 days
- Releases directly from the trunk or from `release` branches
- `releases` are branched from and cherry-pick hotfix commits the trunk