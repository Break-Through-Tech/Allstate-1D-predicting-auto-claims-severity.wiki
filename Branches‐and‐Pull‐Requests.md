# Branches & Pull Requests

This guide explains how to create, switch, push, review, and merge development branches.

> **Never work directly on `main`.**

---

## Create a New Branch

Before creating a branch, update `main`:

```bash
git switch main
git pull origin main
```

Create and switch to your new branch:

```bash
git switch -c <branch-name>
```

Example:

```bash
git switch -c feature/target-eda
```

Equivalent `checkout` command:

```bash
git checkout -b feature/target-eda
```

---

## Check Your Current Branch

```bash
git branch
```

Example:

```text
* feature/target-eda
  main
```

The `*` identifies your current branch.

---

## Switch to an Existing Branch

```bash
git switch <branch-name>
```

Example:

```bash
git switch feature/target-eda
```

You can also use:

```bash
git checkout feature/target-eda
```

---

## Push a New Branch

After staging and committing your work:

```bash
git add .
git commit -m "Add target EDA"
```

Push a new branch for the first time:

```bash
git push -u origin feature/target-eda
```

After the first push, use:

```bash
git push
```

---

# Opening a Pull Request

Once your task is complete and your branch has been pushed:

1. Open the project repository on GitHub.
2. Select **Pull requests**.
3. Click **New pull request**.
4. Set the base branch to `main`.
5. Set the compare branch to your task branch.

Example:

```text
main ← feature/target-eda
```

6. Review the files and changes.
7. Add a descriptive title.
8. Explain what was changed.
9. Link the related GitHub Issue when applicable.
10. Click **Create pull request**.

---

## Example Pull Request Description

```md
## Summary

Completes the target distribution analysis for the September EDA milestone.

## Changes

- Added loss summary statistics
- Added raw loss distribution
- Added `log1p(loss)` visualization
- Added percentile analysis

## Related Issue

Closes #24
```

Using:

```text
Closes #24
```

will automatically close Issue `#24` when the Pull Request is merged.

---

# Responding to PR Feedback

If another developer requests changes, **continue using the same branch**.

Make the requested changes and then:

```bash
git add .
git commit -m "Address PR review feedback"
git push
```

You do **not** need to create another Pull Request.

The existing PR automatically updates when new commits are pushed to its branch.

---

# Pull Request Review Checklist

Before merging:

- [ ] The intended files were changed.
- [ ] No unrelated files were accidentally included.
- [ ] The code/notebook runs successfully.
- [ ] The assigned task is complete.
- [ ] No `.env` files, credentials, API keys, or secrets were committed.
- [ ] Any merge conflicts have been resolved.
- [ ] Required team members have reviewed the changes.

---

# Merge into `main`

Once the Pull Request is approved:

1. Open the Pull Request.
2. Confirm the base branch is `main`.
3. Confirm required reviews/checks have passed.
4. Click **Merge pull request**.
5. Confirm the merge.

> Completed work should enter `main` through Pull Requests rather than direct pushes.

---

# After Merging

Update your local `main`:

```bash
git switch main
git pull origin main
```

Delete the completed local branch:

```bash
git branch -d <branch-name>
```

Example:

```bash
git branch -d feature/target-eda
```

GitHub may also provide a **Delete branch** button for deleting the remote branch.

---

# Start Your Next Task

Always start your next branch from the newest `main`:

```bash
git switch main
git pull origin main
git switch -c <new-branch-name>
```