# Session 1 Reflection – Git Fundamentals

**Student:** Jeremy Tommy Ajeng Emang (9926)
**Course:** TMA4093 Software Maintenance & Configuration Management
**Method:** I did all the Git work using the **Git command line** (PowerShell in VS Code, Git for Windows 2.51.1).

**My repositories**
- Evidence repository: https://github.com/grngrboi/scm-lab-evidence
- GitHub Skills exercise: https://github.com/grngrboi/skills-introduction-to-github

---

## Q1. Why is a commit history useful when maintaining software?

A commit history works like a diary for the project. Every change is saved with who made it, when, and a short note saying why. If something breaks later, I don't have to guess what happened. I can look back and find the exact change that caused it. For example, if my README suddenly showed the wrong student details, `git log --oneline` would show me the commit "Add student name to README", and `git diff` would show exactly which line changed. Because I kept each commit small, like "Add .gitignore" and "Add Session 1 notes", I could undo one bad change without losing the rest.

## Q2. What is the difference between Git and GitHub?

Git is a program on my own computer that keeps track of changes to my files. GitHub is a website that stores a copy of those projects online so other people can see them and work on them. I built my `scm-lab-evidence` repository with Git on my laptop first, and GitHub didn't know about it at all. It only appeared on GitHub after I connected it with `git remote add origin` and uploaded it with `git push`. The `skills-introduction-to-github` exercise was the opposite: I did everything in the browser on GitHub, using its branches, pull requests and the helper bot.

## Q3. What risk does working on a branch with a pull request reduce?

In the GitHub exercise, I didn't edit `main` directly. I made a separate branch called `my-first-branch`, saved my change there ("Add welcome message to GitHub profile"), and then asked to merge it through pull request #2. This keeps the main version safe, because unfinished or broken work stays on the side branch until it's ready. The pull request also acts as a checkpoint where the change can be reviewed and checked before it goes in. So it lowers the risk of a mistake going straight into the version everyone else uses.

## Q4. Which commands changed only my computer, and which changed GitHub?

Most commands only changed my computer: `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, `git restore` and `git config`. Some commands changed nothing at all and only showed me information: `git status`, `git diff` and `git log`. `git remote add origin` only saved GitHub's address on my computer, and `git clone` and `git pull` downloaded from GitHub into my local folders without changing GitHub. The only commands that changed GitHub were the `git push` commands: my first `git push -u origin main`, the teammate's push, and the push of this reflection.

---

## Concept table (Part 1, checked against Appendix A)

| Term | Simple meaning |
|---|---|
| Repository | The project folder plus its full saved history of changes. |
| Working tree (working directory) | The actual files I can see and edit right now. |
| Staging area (index) | A waiting area for changes I've picked with `git add` to go into the next save. |
| Commit | One saved snapshot of the project, with a short message, my name and the date. |
| Branch | A separate line of work, so I can try changes without touching the main version. |
| Merge | Bringing the changes from one branch into another. |
| Remote | A copy of the repository stored on another server, like `origin` on GitHub. |
| Push / Pull / Clone | Push uploads my commits to GitHub. Pull downloads new commits and adds them to my copy. Clone makes a full copy of a GitHub repository on my computer for the first time. |
