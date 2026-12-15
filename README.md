# Podman agent skills

Agent skills are reusable instructions that help coding agents such as Claude Code
or Codex work with Podman: containers, images and Containerfiles. The Podman
Desktop team maintains them. You do not need Podman Desktop to use them; install
them into your agent with one of the CLIs below.

## Prerequisites

For `npx skills`, you need [Node.js](https://nodejs.org/) with npx, and
[Git](https://git-scm.com/downloads). Some skills list extra requirements in their
`SKILL.md`.

## Discover

Run the commands in this README from the project where you want to use the skills.

```sh
npx skills add podman-desktop/agent-skills --list
```

## Install

```sh
npx skills add podman-desktop/agent-skills --skill "<name>"                    # one skill
npx skills add podman-desktop/agent-skills --skill "<name>" -a claude-code     # for one agent
npx skills add podman-desktop/agent-skills --skill "<name>" -g                 # for all your projects
```

Use `--skill '*'` to install every skill, and repeat `-a` to install for several
agents. See the [skills CLI documentation](https://github.com/vercel-labs/skills)
for every option.

## Update

Unpinned installations follow this repository's `main` branch, so a change merged
there reaches you on the next update; no release is needed.

```sh
npx skills check    # show available updates
npx skills update   # apply them
```

## Pin

Install from a specific commit to stay on it until you run `add` again:

```sh
npx skills add "podman-desktop/agent-skills#<commit-sha>" --skill "<name>"
```

## GitHub CLI alternative

```sh
gh skill install podman-desktop/agent-skills "<name>"
gh skill install podman-desktop/agent-skills "<name>" --pin "<tag-or-sha>"
gh skill update
```

Unlike `npx skills`, `gh skill` prefers the latest tagged release over `main`. See
the [`gh skill install`](https://cli.github.com/manual/gh_skill_install) documentation.

## Contributing

Each skill lives in `skills/<name>/SKILL.md`, with frontmatter like
[`skills/example-skill/SKILL.md`](skills/example-skill/SKILL.md): a kebab-case
`name` that matches the directory, a `description`, and a semantic
`metadata.version`.

Use the Node.js version in `.nvmrc`, then run the same checks as CI:

```sh
pnpm install
pnpm test
pnpm run lint:skills
```
