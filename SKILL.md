---
name: manage-skills
description: Install, remove, search, update, and list agent skills using npx skills (skills.sh). Use when the user wants to find, add, or manage skills.
---

# Manage Skills

Use `npx skills` to manage agent skills. Always use `--global` for this workspace (no project-level installs) and `--all` to skip interactive prompts and install to all agents.

## Install a skill

```bash
npx skills add <github-user/repo> --global --all
```

Source can be a GitHub `user/repo` or full URL.

To preview what's in a repo before installing:

```bash
npx skills add <source> --global --list
```

To install only specific skills from a multi-skill repo:

```bash
npx skills add <source> --global --skill <name> --agent '*' -y
```

## Remove a skill

```bash
npx skills remove <skill-name> --global --all
```

## List installed skills

```bash
npx skills ls -g
```

## Search for skills

```bash
npx skills find <query>
```

Or browse https://skills.sh/

## Update all skills

```bash
npx skills check   # check for updates
npx skills update  # apply updates
```

## Where skills end up

- Source cloned to: `~/.agents/.skills-cache/<repo>/`
- Installed to: `~/.agents/skills/<name>/`
- Symlinked into agent dirs including `~/.pi/agent/skills/<name>`

## Notes

- After installing or removing skills, run `/reload` in pi to pick up changes
- The `--all` flag is shorthand for `--skill '*' --agent '*' -y`
- Skills are cross-harness — they install for Claude Code, Cursor, pi, and others simultaneously
