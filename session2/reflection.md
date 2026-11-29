# Session 2 Reflection – Collaboration and Change Control

**Student:** Jeremy Tommy Ajeng Emang (9926)
**Course:** TMA4093 Software Maintenance & Configuration Management

## Q1. How do Issues and pull requests together support change control?

The Issue explains *why* a change is needed and what "done" looks like, like a job ticket. The pull request is *the actual change* plus the discussion and review around it. When I wrote "Closes #1" in pull request #2, GitHub linked the two together and closed issue #1 by itself when the PR was merged. This means anyone can later follow the chain from the reason (issue #1) to the branch, the review, and the exact merge commit (78de71b).

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

Both branch-a and branch-b started from the same version of `conflict-demo.md`, and both changed the same line in different ways (staging vs production). After branch-a was merged, Git could not tell which line was the correct one, so it stopped and asked me to choose. A team can reduce this by keeping branches small and short-lived, pulling from main often, and talking to each other before editing the same file. Using Issues to agree on who works on what also helps people avoid changing the same lines.

## Q3. What would be lost if people merged straight into main without a pull request?

There would be no review step, so mistakes could go straight into the main version that everyone uses. There would also be no place for discussion, and no link between the change and the reason for it, because the Issue would not be connected. Later, it would be much harder to find out why a change was made, who checked it, and when it was approved.
