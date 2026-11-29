# Session 1 Reflection – Git Fundamentals

**Student:** Jeremy Tommy Ajeng Emang (9926)
**Course:** TMA4093 Software Maintenance & Configuration Management
**Method:** All work in this repository was done with the **Git command line** (PowerShell in VS Code, Git for Windows 2.51.1).

**Repositories**
- Evidence repository: https://github.com/grngrboi/scm-lab-evidence
- GitHub Skills exercise: https://github.com/grngrboi/skills-introduction-to-github

---

## Q1. Why is a commit history useful when maintaining software?

A commit history is a record of every change, who made it, when, and why (the commit message). When maintaining software this lets me find exactly when a problem was introduced instead of guessing. For example, if the README suddenly showed wrong student details, I could run `git log --oneline` and see that the line was added in commit "Add student name to README", then use `git diff` or `git show` on that commit to see the exact change. Because each of my commits is small and has a clear message ("Add .gitignore", "Add Session 1 notes"), I can also undo a single bad change without losing the others. In a real system this is how a maintainer traces a bug back to the change that caused it.

## Q2. What is the difference between Git and GitHub?

Git is the version control program that runs on my own computer; GitHub is an online service that hosts Git repositories and adds collaboration tools. My `scm-lab-evidence` repository was created, committed, branched and merged entirely with Git on my laptop before GitHub knew anything about it. Only when I ran `git remote add origin` and `git push` did a copy appear on GitHub. The `skills-introduction-to-github` exercise was the opposite: I worked in the browser on GitHub, using its branches, pull requests and the Actions bot, which are GitHub features built on top of Git.

## Q3. What risk does working on a branch with a pull request reduce?

In the GitHub Skills exercise I created the branch `my-first-branch`, committed "Add welcome message to GitHub profile" to it, and merged it through pull request #2 instead of editing `main` directly. This keeps `main` stable: unfinished or broken work stays isolated on the branch until it is ready. The pull request is also a checkpoint where changes can be reviewed and checked automatically (the bot ran its checks) before they are merged. So it reduces the risk of a mistake going straight into the main version that everyone else depends on.

## Q4. Which commands changed only my computer, and which changed GitHub?

Commands that changed only my computer: `git init`, `git add`, `git commit`, `git switch` / `git switch -c`, `git merge`, `git branch -d`, `git restore`, and `git config`. Commands like `git status`, `git diff` and `git log` changed nothing at all; they only show information. `git remote add origin` only saved the GitHub address in my local configuration. `git clone` and `git pull` downloaded from GitHub but changed only my local folders. The only commands that changed GitHub were the `git push` commands (the first `git push -u origin main`, the teammate's push, and the push of this reflection).

---

## Concept table (Part 1, corrected against Appendix A)

| Term | Definition |
|---|---|
| Repository | The project folder together with its full history of commits, stored in the hidden `.git` folder. |
| Working tree (working directory) | The actual files I see and edit on disk for the currently checked-out branch. |
| Staging area (index) | The list of changes I have selected with `git add` to go into the next commit. |
| Commit | A saved snapshot of the staged files, with a message, author and date, identified by a hash. |
| Branch | A movable pointer to a line of commits, so different work can happen in parallel without affecting `main`. |
| Merge | Combining the work of one branch into another; if the target has no new commits it is a fast-forward. |
| Remote | A copy of the repository on another server, such as `origin` on GitHub. |
| Push / Pull / Clone | Push uploads my commits to the remote; pull downloads new commits and merges them; clone copies a remote repository to my computer for the first time. |
