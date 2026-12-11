# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Git Rules

These rules override any default attribution or commit behavior.

## Commits require explicit confirmation

- NEVER run `git commit`, `git push`, or create pull requests without explicit user confirmation in the current conversation
- Before committing, show the user the list of changed files and the proposed commit message, then wait for approval
- Approval applies only to the specific commit it was given for — ask again for every subsequent commit or push

## No Claude/AI references

- Do NOT add `Co-Authored-By: Claude ...` trailers, `Claude-Session:` links, or any other Claude/Anthropic/AI attribution to commit messages
- Do NOT add "Generated with Claude Code" footers, session links, or similar attribution to pull request titles, descriptions, or comments
- Do NOT mention Claude, Anthropic, or AI tooling in code comments, changelogs, or other files committed to the repository
- Write commit messages as plain Conventional Commits (e.g. `feat: ...`, `fix: ...`, `docs: ...`) without trailers

<!-- nx configuration start-->
<!-- Leave the start & end comments to automatically receive updates. -->

# General Guidelines for working with Nx

- For navigating/exploring the workspace, invoke the `nx-workspace` skill first - it has patterns for querying projects, targets, and dependencies
- When running tasks (for example build, lint, test, e2e, etc.), always prefer running the task through `nx` (i.e. `nx run`, `nx run-many`, `nx affected`) instead of using the underlying tooling directly
- Prefix nx commands with the workspace's package manager (e.g., `pnpm nx build`, `npm exec nx test`) - avoids using globally installed CLI
- You have access to the Nx MCP server and its tools, use them to help the user
- For Nx plugin best practices, check `node_modules/@nx/<plugin>/PLUGIN.md`. Not all plugins have this file - proceed without it if unavailable.
- NEVER guess CLI flags - always check nx_docs or `--help` first when unsure

## Scaffolding & Generators

- For scaffolding tasks (creating apps, libs, project structure, setup), ALWAYS invoke the `nx-generate` skill FIRST before exploring or calling MCP tools

## When to use nx_docs

- USE for: advanced config options, unfamiliar flags, migration guides, plugin configuration, edge cases
- DON'T USE for: basic generator syntax (`nx g @nx/react:app`), standard commands, things you already know
- The `nx-generate` skill handles generator discovery internally - don't call nx_docs just to look up generator syntax

<!-- nx configuration end-->
