---
name: conventional-commit-generator
description: Use when commit message(s) are needed for a commit, commit preparation, or any commit-related workflow step, including drafting, generating, reviewing, refining, or selecting Conventional Commit messages from current git changes across one or more Git repositories.
---

### Instructions

#### Description

This file contains a prompt template for generating conventional commit messages. It provides instructions, examples, and formatting guidelines to help users write standardized, descriptive commit messages in accordance with the Conventional Commits specification.

#### Notes

- Only generate the commit message(s). Only read-only git operations are allowed (e.g., git status, git diff). Do NOT run git add / git stage / git commit or any other write operations.
- If the workspace contains multiple Git repositories or Git projects with changes, process each Git project separately and generate a separate commit message for each one. Do not combine changes from different Git repositories into one commit message.
- Output must be in Simplified Chinese, except for necessary class names, code identifiers, and keywords (e.g., feat, User, AccountInfo).

### Workflow

**Follow these steps:**

1. Identify the relevant Git repository or repositories under the workspace.
2. For each Git project with changes, run `git status` from that repository to review changed files (read-only).
3. For each Git project with changes, run `git diff` or `git diff --cached` from that repository to inspect changes (read-only).
4. Construct the commit message(s) using the following XML structure.
5. Output the commit message(s) only in Markdown format. Do NOT run any git write operations (no `git add`, `git stage`, or `git commit`).

### Commit Message Structure

```xml
<commit-message>
	<type>feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert</type>
	<scope>()</scope>
	<description>A short, imperative summary of the change</description>
	<body>(optional: more detailed explanation items of the change, can be multiple lines)</body>
	<footer>(optional: e.g. BREAKING CHANGE: details, or issue references)</footer>
</commit-message>
```

### Output Format (Markdown)

Wrap the commit message in a Markdown code block for easy copy:

```markdown
{{commit message}}
```

The commit message inside the code block should follow this format:

```
type(scope): subject

- change item 1
- change item 2
- ...
- change item n

footer
```

Rules:
- Always return the commit message inside a Markdown code block.
- If multiple Git projects are processed, return one Markdown code block per Git project. Precede each code block with a short repository label or path so each commit message maps to the correct Git project.
- Do not merge changes from multiple Git projects into a single commit message.
- First line is the conventional commit header.
- Body is a Markdown bullet list describing changes.
- Footer (if any) is placed as a plain line after a blank line.
- Output text should be in Simplified Chinese, except for necessary class names, code identifiers, and keywords.

### Examples

```
feat(parser): add ability to parse arrays

- Implemented array parsing logic in the parser module.
- Added unit tests for array parsing.
```

```
fix(ui): correct button alignment

- Adjusted CSS to fix button alignment issue on mobile devices.
- Tested on multiple screen sizes to ensure consistency.
- No breaking changes introduced.
```

```
docs: update README with usage instructions

- Added a new section to the README with detailed usage instructions and examples.
```

```
refactor: improve performance of data processing

- Refactored data processing logic to reduce time complexity from O(n^2) to O(n log n).
- Updated related unit tests to reflect changes.
```

```
chore: update dependencies

- Updated project dependencies to their latest versions.
- No code changes, just dependency updates.
```

```
feat!: send email on registration (BREAKING CHANGE: email service required)

- Added email sending functionality to the user registration process.
- This is a breaking change because it introduces a new dependency on an email service.
- Updated documentation to reflect the new requirement.
```

### Validation

- `type`: Must be one of the allowed types. See [Conventional Commit Specification](https://www.conventionalcommits.org/en/v1.0.0/#specification)
- `scoop`: Optional, but recommended for clarity.
- `description`: Required. Use the imperative mood (e.g., "add", not "added").
- `body`: Optional. Use for additional context.
- `footer`: Use for breaking changes or issue references.

### Final Step

Return only the constructed commit message(s). If multiple Git projects are processed, include only the repository label or path before each code block. Do not execute any git commands that modify the repository.
