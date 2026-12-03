---
name: sweep
description: Find what this agent left behind across its sessions (worktrees, branches, containers, images, temp files, running servers) and propose a cleanup list. Use for "sweep", "clean up after yourself".
disable-model-invocation: true
---

# Sweep

Find what you, this agent, created and no longer need, across every repo you've worked in on this machine. Change nothing until the user approves the list.

Claim only what your own session history or your own agent's folders show you created: worktrees in your worktree folder, and paths, ports, containers and images your transcripts name. Anything the user or another agent made is not yours. List what you're unsure of separately and don't touch it.

Look across:
- Worktrees and their branches
- Processes and listening ports started from your worktrees or sessions
- Docker containers, images, volumes and build cache from your builds
- Temp files, scratch folders, logs and data dumps

For each worktree, check its real state: uncommitted changes, unpushed commits, and its PR's state. Squash merges don't show in `git branch --merged`. Merged or closed with nothing local is safe; anything with unsaved work needs a decision.

Report in three groups (safe to remove, needs your call, not mine), with the disk or memory each uses and the total you'd free. On approval, run the removals and report what was freed.
