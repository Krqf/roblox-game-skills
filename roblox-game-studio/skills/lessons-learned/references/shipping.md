# Git and pull request traps

Daily workflow: `github-task-management`. Conflicts between agents: `make-roblox-game` (`references/agents-and-code.md`).

- **Ready can mean merge.** In the diving game a workflow merges a ready pull request as soon as the checks pass; creating one without `--draft` does
  the same. A fix pushed a minute later missed the merge.
- **Check the merge yourself**: `gh pr view <n> --json state,mergedAt`, and the file on `origin/main`.
- **A conflicting pull request runs no checks.** Merge main into your branch.
- **Stacked pull requests** land bottom first; the next one is then pointed at main.
- **Workflows, hooks and agent permissions are merged by a person.** Do not go around a deny rule with another tool.
- **GitHub Free does not enforce branch protection on private repos.** Hooks and habits are the only guard.
- **Pushes can hang.** `timeout 60 git -c http.lowSpeedLimit=1000 -c http.lowSpeedTime=30 push`.
- **A 403 from the secret scanner was a missing permission**, not a secret. Read the message.
- **Numbered notes collide between branches.** Look at main right before you take a number.
- **A log that everyone adds to** needs a union merge driver in `.gitattributes`.
- **Skills kept in two folders drift.** Generate one from the other. Links to folders are unreliable on Windows.
- **The place is not in Git.** A merge changes nothing for players until the code is synced, saved and published.
