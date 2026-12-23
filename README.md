# Git workflow assignment

A two-page static site used to practise branching, merging, ignoring files and reverting a commit. The history is the exercise; the pages are only something to change.

## What to look at

| Skill | Commit |
|---|---|
| Work on `main` | `54f46ab` adds a link to the about page |
| Work on a `feature` branch | `7cf044f` adds a skills section |
| Merge the branch | `4a7dd78` is the merge commit |
| Ignore files | `6cdea74` ignores `*.log` and `temp/` |
| Undo a pushed commit safely | `3fd16d0` reverts `13b5741`, so `contact.html` is gone but its history stays |

See it as a graph:

```sh
git log --oneline --graph --all
```

To view the site, open `index.html` in a browser.
