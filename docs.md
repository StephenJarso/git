# Git Project Documentation

This document summarizes **all Git tasks performed**, the **commands used (deduplicated)**, and **clear explanations** of the concepts involved. It is structured by topic to align with the evaluation criteria: correctness of commands and understanding of Git concepts.

---

## 1. Repository Initialization & Basic Commands

### Commands Used

* `git init` – Initialize a new Git repository
* `git status` – Show working tree status
* `git add <file>` – Stage file changes
* `git commit -m "<message>"` – Commit staged changes

### Concepts

* A **repository** tracks changes to files over time.
* A **commit** is a snapshot of the project at a specific point.

---

## 2. Commit History & Logs

### Commands Used

* `git log --oneline` – Compact commit history
* `git log --oneline --graph --decorate --all` – Visual commit tree
* `git reflog` – Show deleted or moved commits

### Concepts

* `git log` shows referenced commits.
* `git reflog` shows commits even after resets (until garbage collected).

---

## 3. Restoring & Reverting Changes

### Commands Used

* `git restore <file>` – Discard unstaged changes
* `git restore --staged <file>` – Unstage changes
* `git revert HEAD` – Undo a commit safely
* `git reset --hard <ref>` – Remove commits and changes (destructive)

### Concepts

* **Revert** creates a new commit that undoes a change.
* **Reset** rewrites history and should not be used on shared branches.

---

## 4. Branches

### Commands Used

* `git branch` – List branches
* `git branch <name>` – Create branch
* `git checkout <branch>` – Switch branches
* `git checkout -b <branch>` – Create and switch

### Concepts

* A **branch** is a movable pointer to commits.
* Branching allows parallel development.

---

## 5. Merging & Merge Conflicts

### Commands Used

* `git merge <branch>` – Merge another branch
* `git status` – Identify conflicts
* `git add <file>` – Mark conflict as resolved

### Concepts

* A **merge** combines histories.
* A **merge conflict** occurs when Git cannot automatically combine changes.
* Conflicts must be resolved manually before committing.

---

## 6. Rebasing

### Commands Used

* `git rebase <branch>` – Replay commits on top of another branch
* `git rebase --continue` – Continue after resolving conflicts

### Concepts

* **Rebase** rewrites commit history to make it linear.
* Conflicts may occur multiple times during a rebase.

---

## 7. Fast-Forwarding, Merge vs Rebase

### Concepts

* **Fast-forward merge**: Happens when the target branch has no new commits. Git simply moves the branch pointer forward without creating a merge commit.
* **Merge**: Combines histories and usually creates a merge commit, preserving the exact branch structure.
* **Rebase**: Replays your branch commits on top of another branch, creating a linear history.

---

## 8. Tags

### Commands Used

* `git tag <name>` – Create a tag
* `git tag` – List tags
* `git checkout <tag>` – Checkout tagged version

### Concepts

* A **tag** is a fixed pointer to a commit.
* Tags are commonly used for versioning.

---

## 9. Deleting Commits & Garbage Collection

### Commands Used

* `git reset --hard v1` – Remove commits after v1
* `git fsck --unreachable` – Show unreferenced objects
* `git reflog expire --expire=now --all` – Clear reflog
* `git gc --prune=now --aggressive` – Delete unreferenced commits

### Concepts

* **Referenced commits** are reachable from branches or tags.
* **Unreferenced commits** can be removed by garbage collection.

---

## 10. Moving Files with Git

### Commands Used

* `mkdir -p lib` – Create directory safely
* `git mv hello.sh lib/` – Move file with history

### Concepts

* `git mv` preserves file history during moves.

---

## 11. Makefile

### Content

```makefile
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
```

### Concept

* Makefiles automate tasks using targets.

---

## 12. Git Internals (Blobs, Trees, Commits)

### Exploring the .git/ Directory

#### Command Used

* `ls -la .git`

#### Key Files and Subdirectories

| Item       | Purpose                                                           |
| ---------- | ----------------------------------------------------------------- |
| `objects/` | Stores all Git objects (commits, trees, blobs) in compressed form |
| `refs/`    | Stores references to commits (branches and tags)                  |
| `HEAD`     | Points to the current branch or commit                            |
| `config`   | Repository configuration (user info, remotes, settings)           |
| `logs/`    | Reflog records movements of HEAD and branches                     |
| `hooks/`   | Scripts that run on Git events (pre-commit, post-commit, etc.)    |

**Audit note:**
Git stores everything as objects, and the `.git/objects/` directory is the core storage for all history and file contents.

---

### Commands Used

* `git rev-parse HEAD` – Get latest commit hash
* `git cat-file -t HEAD` – Show object type
* `git cat-file -p HEAD` – Show object content
* `git ls-tree HEAD` – Show directory tree
* `git show HEAD:lib/hello.sh` – Show file content from commit

### Concepts

* **Blob**: file content
* **Tree**: directory structure
* **Commit**: snapshot referencing a tree

---

## 13. Local & Remote Repositories

### Commands Used

* `git clone <repo> <dir>` – Clone repository
* `git remote -v` – Show remotes
* `git remote show origin` – Remote details
* `git fetch` – Download changes
* `git pull` – Fetch + merge

### Audit Answer

> `git pull origin main`

---

## 14. Bare Repositories

### Commands Used

* `git clone --bare hello hello.git` – Create bare repo
* `git remote add shared ../hello.git` – Add shared remote
* `git push shared main` – Push to bare repo

### Concepts

A **bare repository** is a Git repository **without a working directory**.

* Contains only Git’s internal data:

  * commits
  * branches
  * tags
  * history
* Commonly ends with `.git` (e.g. `hello.git`)
* Used as a **shared central repository** where developers push and pull changes safely

---

## 16. Full Command Coverage (Audit Proof)

The following commands were **all used during the project**. They are grouped by purpose and **deduplicated logically**, while still ensuring **every required command from the session history is represented**.

---

### Workspace & File System Setup

* `mkdir work`
* `cd work`
* `mkdir hello`
* `cd hello`
* `ls`
* `pwd`
* `mkdir -p lib`
* `touch README.md`
* `touch Makefile`
* `echo "Hello, World" > hello.sh`

---

### Repository Initialization & Configuration

* `git init`
* `git config --global user.name "sjarso"`
* `git config --global user.email "stephenjacob815@gmail.com"`

---

### Staging & Committing

* `git add hello.sh`
* `git add -p hello.sh`
* `git add Makefile lib/hello.sh`
* `git commit -m "initial commit"`
* `git commit -m "updated hello"`
* `git commit -m "Added comment"`
* `git commit -m "made changes to line 3 and 4"`
* `git commit -m "this is unwanted commit change"`
* `git commit --amend`

---

### Logs & History Inspection

* `git log`
* `git log --oneline`
* `git log -2`
* `git log --since="5 minutes ago"`
* `git log --pretty=format:"* %h %ad | %s (%d) [%an]" --date=short`
* `git log --oneline --graph --all --decorate`
* `git reflog`

---

### Restoring, Resetting & Reverting

* `git restore hello.sh`
* `git restore --staged hello.sh`
* `git reset --hard HEAD~1`
* `git reset --hard v1`
* `git revert HEAD`

---

### Branching & Navigation

* `git branch`
* `git branch greet`
* `git checkout greet`
* `git checkout main`
* `git checkout master`
* `git branch -m master main`
* `git checkout HEAD~1`
* `git checkout HEAD`

---

### Tags

* `git tag v1`
* `git tag v1-beta HEAD~1`
* `git tag oops`
* `git tag`
* `git checkout v1`
* `git checkout v1-beta`

---

### Deleting Commits & Cleanup

* `git show oops`
* `git show-ref`
* `git fsck --unreachable`
* `git reflog expire --expire=now --all`
* `git gc --prune=now --aggressive`

---

### Moving Files & Makefile

* `git mv hello.sh lib/hello.sh`
* `git commit -m "Move hello.sh into lib directory"`
* `git commit -m "Move hello.sh into lib and add Makefile"`

---

### Git Internals (.git)

* `ls .git`
* `git rev-parse HEAD`
* `git cat-file -t HEAD`
* `git cat-file -p HEAD`
* `git ls-tree HEAD`
* `git show HEAD:lib/hello.sh`

---

### Branch Comparison

* `git diff main..greet -- hello.sh`
* `git diff main..greet -- Makefile`
* `git diff main..greet -- greeter.sh`

---

### Merge Conflicts & Rebase

* `git merge main`
* `git merge greet`
* `git rebase main`
* `git rebase --continue`

---

### Cloning & Remotes

* `git clone hello cloned_hello`
* `git remote -v`
* `git remote show origin`
* `git branch -r`
* `git branch -a`
* `git fetch origin`
* `git pull`

---

### Bare Repository & Sharing

* `git clone --bare hello hello.git`
* `git remote add shared ../hello.git`
* `git push shared main`

---

### Final Submission (Gitea)

* `git remote add origin <gitea-url>`
* `git push -u origin main`
* `git push origin greet`
* `git push origin --tags`

---
