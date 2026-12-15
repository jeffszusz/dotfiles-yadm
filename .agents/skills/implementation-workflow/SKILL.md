---
name: implementation-workflow
description: Use when starting work on a Jira ticket. Creates a per-ticket folder of Herdr-managed git worktrees, one per repository involved, each in its own workspace. Requires HERDR_ENV=1.
---

# Implementation workflow

Never implement a ticket in a primary checkout. Each ticket gets one folder holding a worktree for every repository it touches, all on the same branch, each in its own Herdr workspace. A project skill (for example a project's delegation skill) may add steps; follow it too.

## Naming

- Branch: `<JIRA-KEY>_<short_description>`, e.g. `F3-1234_fix_navigation`. Bare key, no project prefix.
- Ticket folder: `~/work/herdr-workspaces/<branch>/`. Change this root in one place, here, if a machine needs another.
- Worktree path: `<ticket folder>/<repo-dir-name>`.
- Workspace label: `<project>-<branch>`, a short human-obvious project slug.
- If you can't determine the Jira key, ask. Don't invent one.

## Setup

1. Load the `herdr` skill. If `HERDR_ENV` isn't `1`, stop and tell the user.
2. For each repository the ticket needs, check `herdr worktree list --cwd <repo>` for an existing worktree on this branch. Reuse it if the branch and path match; ask if anything conflicts.
3. Otherwise create it with an explicit path inside the ticket folder, using the same branch in every repo:

   ```bash
   herdr worktree create --cwd <repo> --branch <branch> --path ~/work/herdr-workspaces/<branch>/<repo-dir-name> --label <label> --no-focus
   ```

   Pass `--base` only when the intended base is known (fetch first). With `--base`, git makes the base branch the new branch's upstream; run `git -C <worktree> branch --unset-upstream` so a bare `git push` can't target it. Don't use `--trust-repository` unless the user has verified the repository.
4. Each `worktree create` opens a Herdr workspace for that worktree. Keep them: plugins such as reviewr attach to them. Run the agent in the root pane of the primary repo's workspace, so its working directory is that worktree and the repo's own instructions load; the other repos' worktrees are siblings at `../<repo-dir-name>`.
5. Work in the worktree paths, never in the primary checkouts. Keep the user's focus unchanged unless asked.

## Running the app

Only when the ticket needs it. Use the project's own compose or environment skill. If there isn't one, say so; don't fall back to running servers on the host. Always pass a Compose project name derived from the branch so tickets never share containers, networks, or volumes.

## Cleanup

Only when the user asks. `herdr worktree remove` for checkouts, `docker-compose -p <project> down` for containers (no `-v` without agreement). Closing a Herdr workspace doesn't stop containers or remove worktrees.
