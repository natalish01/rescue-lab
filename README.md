# Rescue Lab: Stash, Reflog and Recovery

Practice repository for Git course Lab 3.4. It shows how to rescue work that looks lost.

## What I practiced

- **Stashing:** `git stash`, `git stash list`, `git stash pop`
- **Reflog:** finding "lost" commits after an accidental `git reset --hard HEAD~2`
- **Recovering commits:** `git branch recovered <hash>` and `git switch recovered`
- **Restoring a deleted branch:** `git branch temp-feature <hash>` after `git branch -D temp-feature`

## Commands used

| Situation | Command |
|---|---|
| Switch branches with unfinished work | `git stash` |
| Discard uncommitted edits to a file | `git restore <file>` |
| Undo a shared commit | `git revert` |
| Undid too much with `reset --hard` | `git reflog`, then `git branch` |
| Deleted a branch by accident | `git reflog`, then `git branch` |
| Copy one commit from another branch | `git cherry-pick` |

## Branches

- `main`: main history (Start, Add A)
- `recovered`: Start, Add A, Add B, Add C, restored from the reflog
- `temp-feature`: restored after being deleted with `-D`

## Key takeaway

The reflog records every move of `HEAD`, so committed work can almost always be recovered. It cannot recover changes that were never committed or stashed.
