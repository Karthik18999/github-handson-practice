<div align="center">

<!-- Animated 3D-style Typing Header -->
<img src="https://demolab.com" alt="Typing SVG" />

<br/>

<!-- 3D Flat-Square / For-The-Badge Style Pills -->
<img src="https://shields.io" alt="Git" />
<img src="https://shields.io" alt="GitHub" />
<img src="https://shields.io" alt="Status" />

<br/><br/>

> *Documenting hands-on exercises, command-line workflows, and troubleshooting notes as I master version control and collaborative development.*

</div>

---

## 🎯 Objectives

<table>
  <tr>
    <td width="50%">
      <h3>🔄 Core Lifecycle</h3>
      Master the 4 stages: Working Directory → Staging Area → Local Repo → Remote Repo.
    </td>
    <td width="50%">
      <h3>🌿 Branching & Merging</h3>
      Practice feature branches, fast-forward vs. recursive merges, and conflict resolution.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🌐 Remote Operations</h3>
      Execute <code>push</code>, <code>pull</code>, <code>fetch</code>, <code>clone</code>, and manage Pull Requests.
    </td>
    <td width="50%">
      <h3>🛠️ Error Troubleshooting</h3>
      Diagnose and resolve real-world Git rejections and history mismatches.
    </td>
  </tr>
</table>

---

## 🛠️ Topics & Commands Practiced

<details open>
<summary><b>1️⃣ Repository Setup & Configuration</b></summary>
<br/>

| Command | Purpose |
| :--- | :--- |
| `git init` | Initialize a new local Git repository |
| `git config --global user.name` | Set global author username |
| `git config --global user.email` | Set global author email |
| `git remote add origin <URL>` | Link local repo to a remote GitHub repository |
| `git remote -v` | Verify configured remote URLs |

</details>

<details>
<summary><b>2️⃣ Daily Workflow & History</b></summary>
<br/>

| Command | Purpose |
| :--- | :--- |
| `git status` | Inspect modified, staged, and untracked files |
| `git add .` | Stage all changes for the next commit |
| `git commit -m "message"` | Record a snapshot in version history |
| `git log --oneline --graph` | View compact, visual branch & commit history |

</details>

<details>
<summary><b>3️⃣ Branching & Merging</b></summary>
<br/>

| Command | Purpose |
| :--- | :--- |
| `git branch` | List, create, or delete branches |
| `git checkout -b <branch>` | Create and switch to a new feature branch |
| `git merge <branch>` | Merge feature changes into the active branch |
| **Pull Requests (PRs)** | Open, review, and merge changes on GitHub |

</details>

<details>
<summary><b>4️⃣ Syncing & Troubleshooting</b></summary>
<br/>

| Scenario / Command | Resolution |
| :--- | :--- |
| `git pull origin main` / `git push -u origin main` | Sync local commits with remote tracking branch |
| `non-fast-forward` push rejection | Reconcile divergent histories (`--rebase` vs. `--no-rebase`) |
| `src refspec` mismatch error | Align local branch names with remote target branches |
| Authentication setup | Secure pushes using Personal Access Tokens (PAT) or SSH |

</details>

---

## 💡 Key Takeaways

```diff
+ Always run `git status` and `git pull` before starting new work or pushing changes.
+ Keep commits small, atomic, and descriptive.
- Never force-push (`--force`) to shared branches without verifying branch history first.
```

---

<div align="center">
  <img src="https://vercel.app" width="100%" />
</div>

