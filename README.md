# Git Branching – Notes

## 1. Initialize Repository

* `git init`
  → Creates a new Git repository.

---

## 2. Create and Track Files

* `touch a1.txt`
  → Creates a new file.

* `git status`
  → Shows current state (tracked/untracked files).

* `git add .`
  → Adds all files to staging area.

* `git commit -m "message"`
  → Saves changes to repository.

---

## 3. Viewing Branches

* `git branch --list`
  → Displays all local branches.

* `git branch -a`
  → Shows all branches (local + remote).

* `git branch -r`
  → Shows only remote branches.

---

## 4. Creating Branches

* `git branch feature-1`
  → Creates a new branch (does NOT switch).

* ❌ `git branch -b feature-3` (WRONG)
  → This gives error (invalid option).

* ✅ `git checkout -b feature-3`
  → Creates AND switches to new branch.

---

## 5. Switching Branches

* `git checkout feature-1`
  → Switch to existing branch.

---

## 6. Viewing Commit History

* `git log`
  → Detailed commit history.

* `git log --oneline`
  → Short version of commit history.

---

## 7. Working with Remote Repository

* `git remote add origin <repo_url>`
  → Connect local repo to GitHub.

* `git remote -v`
  → Shows linked remote URLs.

---

## 8. Pushing Code to GitHub

* `git push -u origin feature-1`
  → Push branch and set upstream.

* `git push origin master`
  → Push master branch.

---

## 9. Deleting Branches

* `git branch -d feature-2`
  → Deletes branch (safe delete).

* `git branch -D feature-1`
  → Force delete branch.

* ❌ Cannot delete current branch
  → Error occurs if you try:

  ```
  git branch -d feature-3
  ```

  (because you're currently on it)

---

## 10. Important Notes

* A branch is just a pointer to a commit.
* All branches initially point to the same commit.
* Changes in one branch do NOT affect others unless merged.
* Always switch branch before deleting current one.


## 12. Correct Workflow Example

1. `git init`
2. Create file → `touch file.txt`
3. `git add .`
4. `git commit -m "first commit"`
5. `git branch feature-1`
6. `git checkout feature-1`
7. Work on feature
8. Push → `git push -u origin feature-1`

---

## 13. Summary

* Use `git branch` → create branch
* Use `git checkout` → switch branch
* Use `git checkout -b` → create + switch
* Use `git push` → upload branch
* Use `git branch -d/-D` → delete branch

---

