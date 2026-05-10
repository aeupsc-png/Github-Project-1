# Git practice session – Python app project

This document records a Git practice session using a simple Python project (`app.py`) in the `D:\devops\Github` directory.[web:1][web:3]

---

## 1. Run the Python script

```powershell
PS D:\devops\Github> & C:/Users/HP/AppData/Local/Programs/Python/Python314/python.exe d:/devops/Github/app.py
Hello from my Python project!
This is a new feature added later.
Hello from my Python project!
This is a new feature added later.
Goodbye from the app!
```

---

## 2. Initialize Git and push `master` to GitHub

```powershell
PS D:\devops\Github> git init
Reinitialized existing Git repository in D:/devops/Github/.git/

PS D:\devops\Github> git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   app.py

no changes added to commit (use "git add" and/or "git commit -a")
```

Stage and commit `app.py`:

```powershell
PS D:\devops\Github> git add app.py

PS D:\devops\Github> git status
On branch master
Your branch is up to date with 'origin/master'.
- <img width="655" height="298" alt="git remote" src="https://github.com/user-attachments/assets/768d042b-f6fa-463a-aff7-167bf7dd851e" />

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   app.py

PS D:\devops\Github> git commit -m "Initial commit: add app.py with simple Python code"
[master 509c36d] Initial commit: add app.py with simple Python code
 1 file changed, 13 insertions(+), 1 deletion(-)
```

Remote already exists:

```powershell
PS D:\devops\Github> git remote add origin https://github.com/aeupsc-png/Github-Project-1
error: remote origin already exists.

PS D:\devops\Github> git remote -v
origin  https://github.com/aeupsc-png/Github-Project-1 (fetch)
origin  https://github.com/aeupsc-png/Github-Project-1 (push)
```

Push the `master` branch:

```powershell
PS D:\devops\Github> git push -u origin main
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/aeupsc-png/Github-Project-1'

PS D:\\devops\\Github> git push -u origin master
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 4 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 630 bytes | 57.00 KiB/s, done.
Total 6 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), done.
remote: 
remote: Create a pull request for 'master' on GitHub by visiting:
remote:      https://github.com/aeupsc-png/Github-Project-1/pull/new/master
remote: 
To https://github.com/aeupsc-png/Github-Project-1
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
```

---

## 3. Create and merge `feature-update` branch

Create `main` and `feature-update` branches:

```powershell
PS D:\\devops\\Github> git branch
* master

PS D:\\devops\\Github> git checkout main
branch 'main' set up to track 'origin/main'.
Switched to a new branch 'main'

PS D:\\devops\\Github> git checkout -b feature-update
Switched to a new branch 'feature-update'
```

Run the updated script:

```powershell
PS D:\\devops\\Github> & C:/Users/HP/AppData/Local/Programs/Python/Python314/python.exe d:/devops/Github/app.py
Hello from my Python project!
This is a new feature added later.
Goodbye from the app!
Sum: 8
```

Stage and commit `app.py` in `feature-update`:

```powershell
PS D:\\devops\\Github> git status
On branch feature-update
Untracked files:
        Screenshot 2026-05-10 223926.png
        Screenshot 2026-05-10 224027.png
        Screenshot 2026-05-10 224113.png
        app.py

PS D:\\devops\\Github> git add app.py

PS D:\\devops\\Github> git commit -m "Add calculate_sum() feature and use it in main"
[feature-update abecb3b] Add calculate_sum() feature and use it in main
 1 file changed, 21 insertions(+)
 create mode 100644 app.py
```

Merge `feature-update` into `main`:

```powershell
PS D:\\devops\\Github> git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

PS D:\\devops\\Github> git merge feature-update
Updating 032e1ab..abecb3b
Fast-forward
 app.py | 21 +++++++++++++++++++++
 1 file changed, 21 insertions(+)
 create mode 100644 app.py
```

Delete the feature branch:

```powershell
PS D:\\devops\\Github> git branch -d feature-update
Deleted branch feature-update (was abecb3b).
```

---

## 4. Temporary dummy branch

Create and delete a dummy branch:

```powershell
PS D:\\devops\\Github> git branch
* main
  master

PS D:\\devops\\Github> git checkout -b dummy-branch
Switched to a new branch 'dummy-branch'

PS D:\\devops\\Github> git add app.py
PS D:\\devops\\Github> git commit -m "Dummy change in dummy-branch"
On branch dummy-branch
Untracked files:
        Screenshot 2026-05-10 223926.png
        Screenshot 2026-05-10 224027.png
        Screenshot 2026-05-10 224113.png

nothing added to commit but untracked files present (use "git add" to track)

PS D:\\devops\\Github> git checkout main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

PS D:\\devops\\Github> git branch -d dummy-branch
Deleted branch dummy-branch (was abecb3b).
```

---

## 5. Using `git stash`

Check status and stash changes including untracked files:

```powershell
PS D:\\devops\\Github> git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes not staged for commit:
        modified:   app.py

Untracked files:
        Screenshot 2026-05-10 223926.png
        Screenshot 2026-05-10 224027.png
        Screenshot 2026-05-10 224113.png

PS D:\\devops\\Github> git add app.py
PS D:\\devops\\Github> git stash push --include-untracked -m "WIP: temporary wrong_function"
Saved working directory and index state On main: WIP: temporary wrong_function
```

List and apply the stash:

```powershell
PS D:\\devops\\Github> git stash list
stash@{0}: On main: WIP: temporary wrong_function

PS D:\\devops\\Github> git stash apply
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
Changes not staged for commit:
        modified:   app.py
Untracked files:
        Screenshot 2026-05-10 223926.png
        Screenshot 2026-05-10 224027.png
        Screenshot 2026-05-10 224113.png
```

Attempt `git stash pop` (conflict due to local changes):

```powershell
PS D:\\devops\\Github> git stash pop
error: Your local changes to the following files would be overwritten by merge:
        app.py
Please commit your changes or stash them before you merge.
Aborting
Screenshot 2026-05-10 223926.png already exists, no checkout
Screenshot 2026-05-10 224027.png already exists, no checkout
Screenshot 2026-05-10 224113.png already exists, no checkout
error: could not restore untracked files from stash
The stash entry is kept in case you need it again.
```

---

## 6. Wrong, broken, and fixed functions

Commit a temporary wrong function:

```powershell
PS D:\\devops\\Github> git add app.py
PS D:\\devops\\Github> git commit -m "Add wrong_function (temporary)"
[main 4969143] Add wrong_function (temporary)
 1 file changed, 2 insertions(+), 21 deletions(-)
```

Add a broken function, then soft reset:

```powershell
PS D:\\devops\\Github> git add app.py
PS D:\\devops\\Github> git commit -m "Add broken_function (incorrect code)"
[main 65e0aac] Add broken_function (incorrect code)
 1 file changed, 2 insertions(+), 2 deletions(-)

PS D:\\devops\\Github> git reset --soft HEAD~1
```

Commit fix and then a good function:

```powershell
PS D:\\devops\\Github> git status
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
Changes to be committed:
        modified:   app.py

PS D:\\devops\\Github> git add app.py
PS D:\\devops\\Github> git commit -m "Fix: remove broken_function"
[main b3edf8c] Fix: remove broken_function
 1 file changed, 2 insertions(+), 2 deletions(-)

PS D:\\devops\\Github> git add app.py
PS D:\\devops\\Github> git commit -m "Add good_function"
[main 8039cd9] Add good_function
 1 file changed, 2 insertions(+), 2 deletions(-)
```

Log after these commits:

```powershell
PS D:\\devops\\Github> git log --oneline
8039cd9 (HEAD -> main) Add good_function
b3edf8c Fix: remove broken_function
4969143 Add wrong_function (temporary)
abecb3b Add calculate_sum() feature and use it in main
032e1ab (origin/main, origin/HEAD) Initial commit
```

---

## 7. Attempting a revert with a bad revision

```powershell
PS D:\\devops\\Github> git revert abc1234
fatal: bad revision 'abc1234'
```

Final detailed log:

```powershell
PS D:\\devops\\Github> git log
commit 8039cd98596f4ceeeada7031cdaa8772cc266678 (HEAD -> main)
Author: aeupsc-png <aeupsc@gmail.com>
Date:   Sun May 10 22:56:48 2026 +0530

    Add good_function

commit b3edf8c879572815c5990b466ec255773a407866
Author: aeupsc-png <aeupsc@gmail.com>
Date:   Sun May 10 22:56:03 2026 +0530

    Fix: remove broken_function

commit 4969143614a61e062870166207d311d0fcdfaefd
Author: aeupsc-png <aeupsc@gmail.com>
Date:   Sun May 10 22:54:00 2026 +0530

    Add wrong_function (temporary)

commit abecb3bd7b5c385d8ac2ed372c49ac57667b2d0b
Author: aeupsc-png <aeupsc@gmail.com>
Date:   Sun May 10 22:47:04 2026 +0530

    Add calculate_sum() feature and use it in main

commit 032e1ab3e6edbc42dd7b88458cfc4312bd43bee6 (origin/main, origin/HEAD)
Author: aeupsc-png <aeupsc@gmail.com>
Date:   Sun May 10 22:00:57 2026 +0530

    Initial commit
```

---

## 8. Summary of Git concepts practiced

- Initializing a repository and linking to a remote (`git init`, `git remote -v`, `git push -u`).
- Creating, switching, and deleting branches (`git branch`, `git checkout -b`, `git branch -d`). 
- Staging and committing changes (`git add`, `git commit -m`). 
- Merging branches with fast-forward merges (`git merge`). 
- Temporarily saving work with `git stash` and using `stash apply` / `stash pop`. 
- Editing history with `git reset --soft` and understanding commit logs with `git log --oneline`.
- Handling errors like invalid revisions in `git revert`.
