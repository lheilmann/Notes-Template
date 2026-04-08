---
tags:
  - reference
  - engineering
---
## Branching

```bash
# Create and switch to a new branch
git checkout -b feature/my-feature

# Push and set upstream
git push -u origin feature/my-feature
```

## Undoing Things

```bash
# Unstage a file
git restore --staged <file>

# Undo last commit, keep changes staged
git reset --soft HEAD~1

# Discard all local changes
git restore .
```

## Stashing

```bash
git stash push -m "work in progress"
git stash pop
git stash list
```

## Inspecting

```bash
# See what changed in the last commit
git show HEAD

# Find which commit introduced a string
git log -S "search term" --oneline

# Blame a file
git blame <file>
```

## Useful Aliases (add to `~/.gitconfig`)

```ini
[alias]
  st = status
  lg = log --oneline --graph --all
  undo = reset --soft HEAD~1
```
