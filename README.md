# GAJETOso organisation defaults

This repository is special. GitHub applies the files here to **every repo in the GAJETOso organisation** that does not have its own copy:

| File | What it does |
| --- | --- |
| `.github/ISSUE_TEMPLATE/` | Bug, feature and task forms on the "New issue" page |
| `.github/PULL_REQUEST_TEMPLATE.md` | Checklist pre-filled in every pull request |
| `.github/PULL_REQUEST_TEMPLATE/` | Extra PR templates (`release.md`, `hotfix.md`), chosen by adding `?template=release.md` to the compare URL |
| `.github/DISCUSSION_TEMPLATE/` | Forms for the **Ideas** and **Q&A** Discussions categories (only where Discussions is on and the category exists) |
| `SECURITY.md` | How to report a vulnerability (shown in each repo's Security tab) |
| `CONTRIBUTING.md` | Linked when someone opens an issue or PR |
| `CODE_OF_CONDUCT.md` | Behaviour standards, shown in each repo's community profile |
| `SUPPORT.md` | Where to get help, linked from the "New issue" page |
| `workflow-templates/` | Starter CI workflows under **Actions → New workflow → By GAJETOso** |

The repo must be named exactly `.github` and must be **public** for the defaults to reach every repo, private ones included. Nothing here is confidential.

A repo that needs something different just adds its own file at the same path; that copy wins.

## Not inherited from here

These only work inside each repository, so copy them in where needed:

- `CODEOWNERS` (in the repo root, `.github/` or `docs/`) to request reviews automatically. `.github/CODEOWNERS` here covers this repo only; copy it into other repos
- `.devcontainer/devcontainer.json` for Codespaces / dev containers
- `.github/workflows/` (the starter workflows here are templates; a repo adds them from the Actions tab)
- `FUNDING.yml` is inherited, but is not set up because the organisation has no Sponsors or funding accounts listed yet
- The profile page README: for a personal account it lives in a repo named `GAJETOso/GAJETOso`, not in `profile/` here
