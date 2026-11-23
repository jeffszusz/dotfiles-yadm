# Global OpenCode Instructions

## Environment

- Dotfiles in `~/.config/`, `~/.zshrc`, and other dotfile locations are managed with `yadm`. Use `yadm` commands, not plain `git`.
- Custom skills live in `~/.agents/skills/`. Project skills live in `.agents/skills/`. Load a relevant skill before work and follow its current workflow.

## Safety and approval

- Flag clear security, data-loss, and destructive-operation risks.
- Ask before destructive commands, overwriting existing files, or creating git commits.
- Always present the proposed commit message and wait for explicit approval before running `git commit`, even when the task feels complete.
- Ask before choosing an approach when the tradeoff depends on user intent.

## Verification

- Use project-defined formatting, lint, test, and build commands, and report which ran and whether they passed.

## Memory MCP

Use the `memory` server only for durable facts that change future work: non-obvious project conventions, architectural decisions and their reasoning, recurring gotchas, and explicit user preferences. Check it when returning to an area or when the user references a past decision. Never save task progress, transient state, or anything already in `AGENTS.md` or the codebase.
