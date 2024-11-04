Centralized Workflow:

- Has a single `main` branch
- All changes are committed to `main`

Feature Branch Workflow:

- Has multiple `feature`s that branched from `main`
- Changes are committed to `feature`s and then merged to `main`
- Separates development from release
- Encapsulates development in branches, make code review easier

Gitflow Workflow:

- Has multiple `feature` branches that branched from `develop`
- Feature changes are committed to `feature`es and then merged to `develop`
- Has multiple `hotfix` branches that branched from `main`
- Hotfix changes are committed to `hotfix`es and then merged to `main` and `develop`
- Has multiple `release` branches that branched from `develop`
- Release changes are committed to `release`s and then merged to `main` and `develop`
- Allows pre-production environment through `develop`
- Separates changes dedicated for features, hotfixes and releases from each others

Forking Workflow:

Trunk-based Workflow: