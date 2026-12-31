---
name: session-handoff
description: Writing a short honest handoff so another session, computer, developer or agent can go on - done, checked, not checked, open questions, next steps. Use when finishing or pausing, before the context runs out, when moving to another machine, or when asked for a summary or rundown.
---
# Handoff

Write for somebody who has the repo and nothing else: no chat, no memory, no scratch folder.

## First
1. Commit and push the branch. Check that the remote really has it.
2. Save the place; note the version number next to the commit. Is all code of this commit in the place?
3. **Look for what Git does not carry:** ignored folders (rules files, check scripts, renders), untracked files, worktrees, scratch,
   the assistant's memory files, local settings, Studio plugins. Move what matters into the repo or list it.

## Content, in this order
1. **What this is** and where: repo, branch, commit, place name and version.
2. **What works**, and how it was checked (command and result, or "seen in play by the owner on <date>").
3. **Not checked.** Be complete here.
4. **The owner's last requests**, in their words, with state: done, half, not started.
5. **Open questions** only a person can answer.
6. **Next steps**, the first one small enough to start now.
7. **Traps** that are not visible in the code.
8. **Standing rules** of the owner: what needs a yes, who presses Play, how they like answers.

Facts, not a story. One page. Update the old handoff instead of adding a second one that disagrees. No secrets or tokens.
A handoff ages: later log lines and the code win over it, and say so at the top.
