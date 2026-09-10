# Git Command Quick Reference

Use this page as a quick reference for common Git commands used throughout the project.

---

## Repository

### Check Repository Status

```bash
git status
```

### Pull Latest `main`

```bash
git switch main
git pull origin main
```

---

## Branches

### Check Current Branch

```bash
git branch
```

### Create and Switch to a New Branch

```bash
git switch -c <branch-name>
```

Or:

```bash
git checkout -b <branch-name>
```

### Switch to an Existing Branch

```bash
git switch <branch-name>
```

### Delete a Merged Local Branch

```bash
git branch -d <branch-name>
```

---

## Stage Changes

### Stage Everything

```bash
git add .
```

### Stage One File

```bash
git add <file-name>
```

---

## Commit Changes

```bash
git commit -m "Describe your changes"
```

---

## Push Changes

### First Push of a New Branch

```bash
git push -u origin <branch-name>
```

### Future Pushes

```bash
git push
```

---

## Update Your Branch with `main`

```bash
git switch main
git pull origin main
git switch <your-branch>
git merge main
```

---

# Quick Reference Table

| Task | Command |
|---|---|
| Check repository status | `git status` |
| Check current branch | `git branch` |
| Switch to `main` | `git switch main` |
| Pull latest `main` | `git pull origin main` |
| Create + switch to branch | `git switch -c <branch-name>` |
| Create branch with checkout | `git checkout -b <branch-name>` |
| Switch branches | `git switch <branch-name>` |
| Stage everything | `git add .` |
| Stage one file | `git add <file-name>` |
| Commit | `git commit -m "message"` |
| First branch push | `git push -u origin <branch-name>` |
| Push later changes | `git push` |
| Merge `main` into branch | `git merge main` |
| Delete merged branch | `git branch -d <branch-name>` |

---

# Workflow Cheat Sheet

## Starting a New Task

```bash
git switch main
git pull origin main
git switch -c feature/my-task
```

## Saving Your Work

```bash
git status
git add .
git commit -m "Describe your changes"
git push -u origin feature/my-task
```

## Additional Commits on the Same Branch

```bash
git add .
git commit -m "Describe additional changes"
git push
```

## After Your PR Is Merged

```bash
git switch main
git pull origin main
git branch -d feature/my-task
```

---

> **Remember:** `Pull → Branch → Work → Stage → Commit → Push → Pull Request → Review → Merge`