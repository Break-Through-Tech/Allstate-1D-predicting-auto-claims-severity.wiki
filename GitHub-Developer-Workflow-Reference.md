# GitHub Setup & Daily Workflow

This guide covers the standard day-to-day GitHub workflow for contributing to this project.

> **Golden Rule:** Never make project changes directly on `main`. Pull the latest `main`, then work from a branch specific to your task.

---

## Step 1: Clone the Repository

### What Does Cloning Do?

Cloning downloads a local copy of the GitHub repository to your computer, including the project's files and Git history.

**You normally only clone the repository once.** After cloning, use `git pull` to retrieve new changes instead of cloning the repository again.

### How to Clone Using VS Code

1. Open the GitHub repository in your web browser.
2. Click **Code**.
3. Select **HTTPS** and copy the repository URL.

![](https://raw.githubusercontent.com/Break-Through-Tech/Allstate-1D-predicting-auto-claims-severity/refs/heads/main/docs/Wiki-Guide-Images/github-workflow-ref/How-to-clone.png)

4. Open **VS Code**.
5. Open the Command Palette:
   - macOS: `Cmd + Shift + P`
   - Windows: `Ctrl + Shift + P`
6. Search for `Git: Clone`.
7. Paste the repository URL.
8. Choose where you want the repository stored on your computer.
9. Open the cloned repository in VS Code.

You can also open **Source Control** in VS Code and select **Clone Repository**.

---

## Step 2: Start Every Work Session by Updating `main`

Before starting new work, make sure your local copy of `main` contains the team's latest changes.

```bash
git switch main
git pull origin main
```

### Why?

Other developers may have merged changes since you last worked on the project.

Pulling first ensures you are starting from the team's most recent approved code and reduces unnecessary merge conflicts.

> **Always update `main` before creating a new branch for a new task.**

---

## Step 3: Create a Branch for Your Task

Never begin development directly on `main`.

Create a branch specific to your task:

```bash
git switch -c <branch-name>
```

Example:

```bash
git switch -c feature/data-validation
```

You can also use:

```bash
git checkout -b feature/data-validation
```

### Recommended Branch Names

```text
feature/data-validation
feature/target-eda
feature/categorical-eda
fix/data-loading
docs/september-report
```

---

## Step 4: Confirm Your Branch

Before making changes:

```bash
git branch
```

The `*` identifies your current branch.

Example:

```text
* feature/data-validation
  main
```

You can also see your current branch in the bottom-left corner of VS Code.

> If `main` has the `*`, do not begin development. Switch to your task branch first.

---

## Step 5: Make Your Changes

Work normally in VS Code.

Periodically check:

```bash
git status
```

This shows:

- Modified files
- New/untracked files
- Staged files
- Your current branch

---

## Step 6: Stage Your Changes

Stage all changes:

```bash
git add .
```

Or stage a specific file:

```bash
git add <file-name>
```

Example:

```bash
git add notebooks/data_validation.ipynb
```

Then check:

```bash
git status
```

> Review your files before committing to make sure you are only including changes related to your task.

---

## Step 7: Commit Your Changes

Create a checkpoint of your staged changes:

```bash
git commit -m "Describe your changes"
```

Example:

```bash
git commit -m "Add data validation checks"
```

### Good Commit Messages

```text
Add data validation checks
Create target distribution plots
Fix shared drive path
Update September EDA documentation
```

Avoid vague messages such as:

```text
changes
stuff
update
fixed
work
```

### Remember

**Save → Stage → Commit → Push**

- **Save** = Saves the file on your computer.
- **Stage** = Selects changes for your next commit.
- **Commit** = Records those changes in your local Git history.
- **Push** = Sends your commits to GitHub.

---

## Step 8: Push Your Changes

The first time you push a new branch:

```bash
git push -u origin <branch-name>
```

Example:

```bash
git push -u origin feature/data-validation
```

After the first push:

```bash
git push
```

### Standard Save & Push Workflow

```bash
git status
git add .
git commit -m "Describe your changes"
git push
```

---

## Step 9: When Your Task Is Finished

When your task is ready for review:

1. Make sure all changes are committed.
2. Push your branch to GitHub.
3. Open a Pull Request.
4. Request review when required.
5. Merge the approved Pull Request into `main`.

See **[Branches & Pull Requests](Branches-&-Pull-Requests)** for the complete process.

---

## Step 10: After Your Pull Request Is Merged

Return to `main`:

```bash
git switch main
```

Pull the newly merged changes:

```bash
git pull origin main
```

Delete your completed local branch:

```bash
git branch -d <branch-name>
```

Then create a **new branch from the updated `main`** when beginning your next task.

---

# Standard Daily Workflow

```text
Pull → Branch → Work → Stage → Commit → Push → Pull Request → Review → Merge
```

### Start

```bash
git switch main
git pull origin main
git switch -c feature/my-task
```

### Work

```bash
git status
git add .
git commit -m "Describe your changes"
git push -u origin feature/my-task
```

### After Merge

```bash
git switch main
git pull origin main
git branch -d feature/my-task
```

---

# Team Rules

1. **Never work directly on `main`.**
2. **Pull the latest `main` before creating a new branch.**
3. **Use one branch for one specific task, feature, fix, or documentation change.**
4. **Check your branch before beginning work.**
5. **Use descriptive branch and commit names.**
6. **Check `git status` before committing.**
7. **Never commit `.env` files, credentials, API keys, or secrets.**
8. **Push your branch so your work is stored on GitHub.**
9. **Use Pull Requests to merge completed work into `main`.**
10. **After a merge, pull the latest `main` before beginning your next task.**