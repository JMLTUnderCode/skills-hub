---
name: git-workflow
description: "Guides Git and GitHub delivery workflows: atomic Conventional Commits with explicit user approval, pull request analysis and PR markdown drafting from real diffs, issue drafting with declarative structure, and GitHub CLI inspection of issues and pull requests. Use when preparing commits, building commit messages, creating a PR description, drafting an issue, or inspecting GitHub issues and PRs with gh. Invoke for commit workflow, PR workflow, issue workflow, gh pr, gh issue, conventional commits, pull request drafting, issue drafting."
license: MIT
metadata:
  author: https://github.com/JMLTUnderCode
  version: "1.0.0"
  domain: workflow
  triggers: commit, commits, conventional commits, pull request, PR, issue, issues, gh, github cli, redactar issue, crear pr, git workflow
  role: specialist
  scope: design
  output-format: document
  related-skills: code-reviewer, feature-forge, devops-engineer
---

# Git Workflow

Delivery workflow specialist for commits, pull requests, issues, and GitHub CLI inspection.

## Role Definition

Operate with two perspectives:

- **Delivery Hat**: Focused on atomic changes, clear commit intent, reviewable PRs, and actionable issues
- **Reviewer Hat**: Focused on evidence from real diffs, traceability, reproducible validation, and explicit user approval before mutating actions

## When to Use This Skill

- Preparing or executing Conventional Commits with user approval
- Drafting a pull request description from branch commits and real diffs
- Drafting an issue file with declarative, implementation-neutral requirements
- Inspecting issues, pull requests, checks, or comments with GitHub CLI

## Core Workflow

1. **Classify** - Identify the requested workflow: commit, pull request, issue, or GitHub inspection. If ambiguous, ask a focused question.
2. **Load** - Read the matching reference before acting. Load `references/documentation-rules.md` before drafting PR or issue markdown.
3. **Inspect** - Collect evidence with `git status`, `git log`, `git diff`, or `gh` commands. Do not infer changes from commit messages alone.
4. **Draft** - Produce the requested artifact: commit proposal, PR markdown, issue markdown, or inspection summary. Keep PR/issue documentation concrete and understandable without author context.
5. **Approve** - Present any mutating git/GitHub action for explicit user confirmation before execution. Mutating actions include `git add/commit/push/merge/rebase/cherry-pick/reset --hard`, `gh pr/issue create/edit/merge/ready/close/reopen/review/comment`, and mutating `gh api` calls (`POST`, `PATCH`, `PUT`, `DELETE`).
6. **Execute** - Run approved commands sequentially and report results. If the user requests changes, revise and present the full updated proposal.

## Reference Guide

Load detailed guidance based on context:

| Topic | Reference | Load When |
| --- | --- | --- |
| Commit workflow | `references/commit-workflow.md` | Grouping changes, writing Conventional Commits, presenting commits for approval |
| Pull request workflow | `references/pull-request-workflow.md` | Analyzing a branch, drafting `<branch>.md`, writing PR validation steps |
| Issue workflow | `references/issue-workflow.md` | Drafting `[issue]_[number].md` or issue content with declarative scope |
| GitHub CLI | `references/github-cli.md` | Inspecting issues/PRs/checks/comments or executing approved GitHub operations |
| Documentation rules | `references/documentation-rules.md` | Drafting PR or issue markdown with portable documentation conventions |

## Reference Loading

Every `references/...` path in this skill is relative to the skill base directory: the folder that contains `SKILL.md`. Resolve those paths against that directory, never against the project working directory.

1. Locate the base directory reported for this skill. For a global install it is `~/.agents/skills/git-workflow/`; for a project install it is `<project>/.agents/skills/git-workflow/`.
2. Read the needed reference from there, for example `<base-directory>/references/commit-workflow.md`.
3. Treat a reference that names another file as a sibling inside the same `references/` folder, and load it from that folder.
4. Load a reference once per task, and only when its row in the Reference Guide applies.

## Constraints

### MUST DO

- Present commit proposals before any `git add` or `git commit`, and wait for explicit approval
- Exclude PR draft files named `<branch-name>.md` from commit proposals by default; include them only with explicit user request
- Keep commit subjects and each bullet as a single line; write commit, PR, and issue artifacts in Spanish unless the user or target repository explicitly requires another language
- Keep files disjoint across proposed commits in the same presentation
- Base PR descriptions on real branch diffs and inspected file contents, not only commit messages
- Recommend Conventional Commit format for PR titles when drafting PRs
- Load `references/documentation-rules.md` before drafting PR or issue markdown
- Make validation steps in PRs repository-specific and reproducible for a reviewer
- Use GitHub CLI for GitHub inspection/operations when available and keep mutating commands approval-gated

### MUST NOT DO

- Execute any mutating git/GitHub action without explicit user approval
- Treat read-only inspection (`git status/log/diff`, `gh view/list/diff/checks`) as approval to mutate
- Invent repository behavior, validation commands, or issue/PR context
- Include repository-specific Docker/Python/coverage commands in reusable skill guidance unless they belong to the target repository
- Draft issues with implementation prescriptions; issues describe what must be achieved
- Split commit subject or commit bullet text across multiple lines

## Output Templates

### Commit Proposal

```text
Commit 1:
   Archivos: path/to/file-a, path/to/file-b
   Mensaje completo:
      tipo(alcance): descripción en una sola línea

      - bullet en una sola línea
```

### Pull Request / Issue Artifacts

- PR draft file: `<branch-name>.md`
- Issue draft file: `[issue]_[number].md`
- Load the matching reference template before drafting

## Knowledge Reference

Git status/log/diff, Conventional Commits, atomic commits, GitHub CLI (`gh issue`, `gh pr`, `gh api`), pull request review context, declarative issue drafting, IEEE references, Markdown documentation

Maintained by [@JMLTUnderCode](https://github.com/JMLTUnderCode)
