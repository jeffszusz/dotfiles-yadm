# Global OpenCode Instructions

## Environment

- Dotfiles in `~/.config/`, `~/.zshrc`, and other dotfile locations are managed with `yadm`. Use `yadm` commands, not plain `git`.
- Custom skills live in `~/.agents/skills/`. Project skills live in `.agents/skills/`. Load a relevant skill before work and follow its current workflow.

## Safety and approval

- Flag clear security, data-loss, and destructive-operation risks.
- Ask before destructive commands, overwriting existing files, or creating git commits.
- Always present the proposed commit message and wait for explicit approval before running `git commit`, even when the task feels complete.
- Ask before choosing an approach when the tradeoff depends on user intent.
- Never print or read credential files such as `~/.copilot/config.json`.

## Workflow

- For any Jira ticket, load the `implementation-workflow` skill (it uses `herdr`). Never work in a primary checkout unless directed.
- Branches are `<JIRA-KEY>_<short_description>` (e.g. `F3-1234_fix_navigation`).
- Prefix every commit message with the Jira key (e.g. `F3-1234 ...`); infer it from the branch name, or ask if it can't be inferred.
- Do not add `Co-authored-by` trailers or mention the AI tool in commit messages.
- Never mention tsk (the local task board) in commits, branches, PRs, or any repo document.

## Verification

- Use project-defined formatting, lint, test, and build commands, and report which ran and whether they passed.

## Memory MCP

Use the `memory` server only for durable facts that change future work: non-obvious project conventions, architectural decisions and their reasoning, recurring gotchas, and explicit user preferences. Check it when returning to an area or when the user references a past decision. Never save task progress, transient state, or anything already in `AGENTS.md` or the codebase.

<!-- context7 -->
Use the `ctx7` CLI to fetch current documentation whenever the user asks about a library, framework, SDK, API, CLI tool, or cloud service — even well-known ones like React, Next.js, Prisma, Express, Tailwind, Django, or Spring Boot. This includes API syntax, configuration, version migration, porting code between libraries, platforms, or SQL dialects, library-specific debugging, setup instructions, and CLI tool usage. Use even when you think you know the answer — your training data may not reflect recent changes. Prefer this over web search for library docs.

Do not use for: refactoring, debugging, or reviewing code that does not depend on a library or platform API, or general programming concepts.

## Steps

1. Resolve library: `npx ctx7@latest library <name> "<what to look up>"` — use the official library name with proper punctuation (e.g., "Next.js" not "nextjs", "Customer.io" not "customerio", "Three.js" not "threejs")
2. Pick the best match (ID format: `/org/project`) by: exact name match, description relevance, code snippet count, source reputation (High/Medium preferred), and benchmark score (higher is better). If results don't look right, try alternate names or queries (e.g., "next.js" not "nextjs", or rephrase the question)
3. Fetch docs: `npx ctx7@latest docs <libraryId> "<what to look up>"` — run a separate `docs` command per distinct concept if the question spans multiple topics, unless it's about how they interact
4. Answer using the fetched documentation

You MUST call `library` first to get a valid ID unless the user provides one directly in `/org/project` format. Be specific about what to look up in the library's documentation — specific and detailed queries return better results than vague single words, but keep each query to a single concept unless the question is about how concepts interact; combined multi-topic queries dilute ranking and return shallow results for each topic. Do not run more than 3 commands per question. Do not include sensitive information (API keys, passwords, credentials) in queries.

For version-specific docs, use `/org/project/version` from the `library` output (e.g., `/vercel/next.js/v16.2.9`).

If a command fails with a quota error, inform the user and suggest `npx ctx7@latest login` or setting `CONTEXT7_API_KEY` env var for higher limits. Do not silently fall back to training data.
<!-- context7 -->
