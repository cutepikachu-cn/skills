---
name: contentional-commit
description: Use when drafting, reviewing, refining, or selecting Conventional Commit messages for Git changes in one or more repositories, including during commit preparation.
---

# Conventional Commits

Before drafting or reviewing a message, read [Conventional Commits](references/conventional-commits.md). Use its Summary, Examples, and Specification as the complete writing guide. Check the final message against the Specification.

## Workflow

1. Identify the relevant repositories. In each one, inspect `git status` and the relevant changes with `git diff` and/or `git diff --cached`. Use only read-only Git commands. Never stage changes or create commits.
2. Draft a separate message for each repository with changes. Describe only changes supported by the diff or the user's context.
3. Write in Simplified Chinese, preserving commit types, footer tokens, and necessary code identifiers. Use an imperative description. If a body lists several changes, use Markdown bullets.

## Output

Return only the commit message in a fenced Markdown code block. For multiple repositories, put a short repository name or path before each block. Never combine changes across repositories.

---

The reference and the section below are unmodified excerpts from [Conventional Commits](https://www.conventionalcommits.org/en/) by the Conventional Commits contributors.

## Why Use Conventional Commits

* Automatically generating CHANGELOGs.
* Automatically determining a semantic version bump (based on the types of commits landed).
* Communicating the nature of changes to teammates, the public, and other stakeholders.
* Triggering build and publish processes.
* Making it easier for people to contribute to your projects, by allowing them to explore
  a more structured commit history.
