# GAJETOso organisation defaults

This repository is special. GitHub applies the files here to **every repo in the GAJETOso organisation** that does not have its own copy:

| File | What it does |
| --- | --- |
| `.github/ISSUE_TEMPLATE/` | Bug, feature and task forms on the "New issue" page |
| `.github/PULL_REQUEST_TEMPLATE.md` | Checklist pre-filled in every pull request |
| `SECURITY.md` | How to report a vulnerability (shown in each repo's Security tab) |
| `CONTRIBUTING.md` | Linked when someone opens an issue or PR |
| `workflow-templates/` | Starter CI workflows under **Actions → New workflow → By GAJETOso** |

The repo must be named exactly `.github` and must be **public** for the defaults to reach every repo, private ones included. Nothing here is confidential.

A repo that needs something different just adds its own file at the same path; that copy wins.
