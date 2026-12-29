# Git & GitHub Practice Repository

A structured reference repository documenting hands-on version control exercises, branching workflows, and troubleshooting resolutions for Git and GitHub.

![Git](https://shields.io)
![GitHub](https://shields.io)

---

## Overview

This repository serves as a practical log of core Git operations and collaborative GitHub workflows. It covers local repository initialization, commit history management, feature branching, pull request workflows, and resolving common synchronization errors.

---

## Key Objectives

* **Version Control Lifecycle:** Manage code states across the working directory, staging area, local repository, and remote repository.
* **Branching & Integration:** Implement feature-branch workflows, execute merges, and resolve merge conflicts.
* **Remote Collaboration:** Synchronize local and remote repositories using `fetch`, `pull`, `push`, and GitHub Pull Requests.
* **Issue Resolution:** Diagnose and resolve history mismatches, push rejections, and authentication configurations.

---

## Commands & Workflows Covered

### 1. Repository Setup & Configuration

| Command | Description |
| :--- | :--- |
| `git init` | Initialize a new local Git repository |
| `git config --global user.name "<name>"` | Configure the global commit author name |
| `git config --global user.email "<email>"` | Configure the global commit author email |
| `git remote add origin <url>` | Associate a local repository with a remote GitHub URL |
| `git remote -v` | Verify configured remote repository endpoints |

### 2. Core Workflow & History Inspection

| Command | Description |
| :--- | :--- |
| `git status` | Display modified, staged, and untracked files |
| `git add <file>` / `git add .` | Stage specific files or all changes for commit |
| `git commit -m "<message>"` | Record staged changes with a descriptive commit message |
| `git log --oneline --graph` | Inspect a concise visual representation of commit history |

### 3. Branching & Pull Requests

| Command / Workflow | Description |
| :--- | :--- |
| `git branch` | List, create, or remove local branches |
| `git checkout -b <branch-name>` | Create and switch to a new working branch |
| `git merge <branch-name>` | Integrate changes from a target branch into the current branch |
| **Pull Requests (PRs)** | Submit changes on GitHub for peer review, validation, and merge |

### 4. Synchronization & Troubleshooting

| Scenario / Command | Resolution |
| :--- | :--- |
| `git pull origin main` | Fetch and integrate remote updates into the local branch |
| `git push -u origin main` | Push local commits and set upstream tracking |
| `non-fast-forward` push rejection | Reconcile divergent branch histories using rebase or merge strategies |
| `src refspec` mismatch | Verify local branch existence and align branch naming with remote targets |
| Authentication configuration | Configure Personal Access Tokens (PAT) or SSH keys for secure access |

---

## Best Practices

* **Verify State Before Acting:** Run `git status` and pull the latest upstream changes before starting new tasks or pushing commits.
* **Atomic Commits:** Keep commits focused on a single logical change with clear, concise commit messages.
* **Protect Shared History:** Avoid force-pushing (`git push --force`) to shared branches such as `main`.

