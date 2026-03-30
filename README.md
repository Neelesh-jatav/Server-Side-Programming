# Server-Side-Programming-Sem-VI

## Git Commands Quick Reference 📘

This section includes common Git commands you can use in daily workflow.

## 1. Clone Repository 🔽

Clone a repository from GitHub to your local machine:

git clone https://github.com/username/repository-name.git

Enter the project folder:

cd repository-name

## 2. Check Current Status 🔍

See changed files, staged files, and branch info:

git status

Short branch + status view:

git status --short --branch

## 3. Local to Repo (Commit and Push) 🚀

Step 1: Add files to staging area

git add .

Step 2: Commit changes

git commit -m "Your commit message"

Step 3: Push to remote repository

git push origin main

If your branch is master, use:

git push origin master

## 4. Repo to Local (Pull Latest Changes) 🔄

Download and merge latest updates from remote:

git pull origin main

Only download (without merge):

git fetch origin

## 5. View Commit History 🕒

Show commits in one line format:

git log --oneline

Show latest 5 commits with branch pointers:

git log --oneline --decorate --max-count=5

## 6. Revert / Undo Changes ↩️

Undo changes in a specific file (before commit):

git restore path/to/file

Undo all unstaged changes:

git restore .

Unstage a file (keep changes):

git restore --staged path/to/file

Revert a committed change safely by creating a new commit:

git revert COMMIT_HASH

## 7. Branch Commands 🌿

See all branches:

git branch

Create and switch to a new branch:

git checkout -b feature-branch

Switch to existing branch:

git checkout main

## 8. Remote Commands 🌐

See configured remotes:

git remote -v

Add a new remote:

git remote add origin https://github.com/username/repository-name.git

Change remote URL:

git remote set-url origin https://github.com/username/new-repository-name.git

## 9. Helpful Daily Workflow ✅

Typical sequence:

1. git pull origin main
2. git status
3. git add .
4. git commit -m "Update files"
5. git push origin main

## 10. Notes 📝

- Replace main with master if your repository uses master.
- Use clear commit messages.
- Pull latest changes before pushing to avoid conflicts.