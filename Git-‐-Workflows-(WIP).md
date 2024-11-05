Centralized workflow:

- Has a single `main` branch
- All changes are committed to `main`
- Allows centralized code base

Feature branch workflow:

- Has multiple `feature`s that branched from `main`
- Changes are committed to `features` and then merged to `main`
- Separates development from release
- Encapsulates development in branches

Gitflow workflow:

- Has multiple `feature` branches that branched from `develop`
- Feature changes are committed to `features` and then merged to `develop`
- Has multiple `hotfix` branches that branched from `main`
- Hotfix changes are committed to `hotfixes` and then merged to `main` and `develop`
- Has multiple `release` branches that branched from `develop`
- Release changes are committed to `releases` and then merged to `main` and `develop`
- Allows pre-production environment through `develop`
- Separates changes dedicated for features, hotfixes and releases from each others

Forking Workflow:

- Is used beside Feature Branch or Gitflow workflow
- `feature` branches are branched from separated remote repositories
- `remote/features` are pulled to `main`/`develop`
- Allows contributors without write access

Trunk-based Workflow: