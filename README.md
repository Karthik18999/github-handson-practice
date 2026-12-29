

# Git & GitHub Hands-On Practice 🚀

Welcome to my **Git & GitHub Practice Repository**! This repo documents my hands-on exercises, command-line workflows, and troubleshooting notes as I master version control and collaborative development.

---

## 🎯 Objectives
* Understand the core Git lifecycle (Working Directory → Staging Area → Local Repo → Remote Repo).
* Practice branching, merging, and resolving merge conflicts.
* Master remote repository operations (`push`, `pull`, `fetch`, `clone`, and Pull Requests).
* Document and fix common Git errors encountered during real-world workflows.

---

## 🛠️ Topics & Commands Practiced

### 1. Repository Setup & Configuration
* `git init` — Initialize a new local Git repository.
* `git config --global user.name` & `user.email` — Configure author identity.
* `git remote add origin <URL>` & `git remote -v` — Connect and verify remote GitHub repositories.

### 2. Daily Workflow
* `git status` — Check modified, staged, and untracked files.
* `git add .` — Stage changes for commit.
* `git commit -m "message"` — Record snapshots in version history.
* `git log --oneline --graph` — Inspect commit history cleanly.

### 3. Branching & Merging
* `git branch` / `git checkout -b <branch-name>` — Create and switch between feature branches.
* `git merge <branch-name>` — Integrate changes into the main branch.
* Creating **Pull Requests (PRs)** on GitHub for code review and merging.

### 4. Syncing & Troubleshooting
* `git pull origin main` & `git push -u origin main` — Sync local work with GitHub.
* Handling `non-fast-forward` push rejections and divergent branches (`--rebase` vs. `--no-rebase`).
* Resolving `src refspec` mismatches when pushing local branches.
* Authenticating via Personal Access Tokens (PAT) / SSH keys.

---

## 💡 Key Takeaways
* Always run `git status` and `git pull` before starting new work or pushing changes.
* Keep commits small, atomic, and descriptive.
* Never force-push (`--force`) to shared branches without verifying branch history first.

