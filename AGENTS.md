# AGENTS.md — podman-desktop/agent-skills

This repository hosts [Agent Skills](https://agentskills.io/specification) for the Podman ecosystem.
Skills are installed by users with the [`skills` CLI](https://github.com/vercel-labs/skills)
(e.g. `npx skills add podman-desktop/agent-skills`), and must therefore follow the
[agentskills.io specification](https://agentskills.io/specification) exactly.

## 1. Overview

Each skill is a self-contained directory under `skills/`. This document defines the repository
conventions for laying out and authoring skills. When this document and the specification
disagree, the specification wins.

## 2. Layout

- **No `SKILL.md` at the repository root.** The root is not a skill.
- Reference files with **relative paths from the skill root**, and keep references **one level
  deep** from `SKILL.md` (no nested reference chains).

See [`skills/containerfile-best-practices/`](skills/containerfile-best-practices/) for a real
skill with `references/`.

## 3. Frontmatter

`SKILL.md` must start with a YAML frontmatter block. Only the keys defined by the
specification are allowed — harness-specific keys (e.g. Claude-only `when_to_use`) are
forbidden: claude.ai and the Skills API reject unknown keys.

| Field           | Required | Constraints                                                                 |
| --------------- | -------- | --------------------------------------------------------------------------- |
| `name`          | Yes      | 1–64 chars, lowercase `a-z`, `0-9`, hyphens; no leading/trailing or double hyphens; must match the directory name |
| `description`   | Yes      | 1–1024 chars, non-empty; what the skill does **and** when to use it         |
| `license`       | No       | License name or reference to a bundled license file                         |
| `compatibility` | No       | 1–500 chars; environment requirements (product, system packages, network)   |
| `metadata`      | No       | Map of string keys to string values for additional metadata                |
| `allowed-tools` | No       | Space-separated string of pre-approved tools (experimental)                 |

Example:

```yaml
---
name: podman-quadlet
description: Generate and debug Podman Quadlet systemd units for containers, pods, and volumes. Use when the user mentions quadlet, .container files, or running Podman workloads under systemd.
license: Apache-2.0
compatibility: Requires podman 5.0+
metadata:
  version: "0.1.0"
---
```

`metadata.version` is good practice (semantic version string) but not required.

## 4. Body authoring

- Keep the `SKILL.md` body **at most 500 lines**. `pnpm run lint:skills` enforces this.
- Structure the body for **progressive disclosure**: the agent loads `name` and `description`
  at startup, the full body when the skill activates, and referenced files only when needed.
- Recommended sections: step-by-step instructions, examples of inputs and outputs, common
  edge cases.
- Move detailed reference material into `references/`; keep individual reference files small
  and focused so agents load less context.
- Scripts in `scripts/` should be self-contained (or clearly document their dependencies),
  include helpful error messages, and handle edge cases gracefully.

## 5. Writing a good `description`

The `description` is what agents use to decide whether to activate your skill. It must state
**what the skill does** and **when to use it**, and include the specific keywords a user would
plausibly mention.

Good:

> Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when
> working with PDF documents or when the user mentions PDFs, forms, or document extraction.

Poor:

> Helps with PDFs.

## 6. Commit convention

- Skill changes: `feat(<skill-name>): …` and `fix(<skill-name>): …`, where `<skill-name>` is
  the skill's directory name (e.g. `fix(podman-quadlet): clarify volume options`).
- Repository-level changes (CI, docs, layout): `chore: …`.

## 7. Validation

Node comes from `.nvmrc`; install dependencies with `pnpm install`. Run locally before pushing:

```bash
# Unit tests for the linter
pnpm test

# Frontmatter, naming, body length and link checks for every skill
pnpm run lint:skills

# Discoverability by the skills CLI
pnpm exec skills add ./ --list
```

CI (`.github/workflows/pr-check.yaml`) runs on every pull request and enforces:

1. `pnpm test` and `pnpm run lint:skills` pass (spec-only frontmatter keys, `name` matches the
   directory, `metadata.version` is semver when present, body ≤ 500 lines, linked files in the body exist — fragments and links inside referenced files are not checked)
2. `skills add ./` discovers and installs every directory under `skills/` for Claude Code and Codex
