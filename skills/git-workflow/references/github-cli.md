# GitHub CLI Reference

Use this reference when inspecting or operating on GitHub issues and pull requests.

## Prerequisites

- Verify availability: `gh --version`
- Verify authentication when needed: `gh auth status`
- Prefer `gh` over browser scraping for repository metadata, PRs, issues, checks, and comments.

## Inspect Pull Requests

```bash
gh pr list --limit 20
gh pr view <number> --json number,title,state,author,baseRefName,headRefName,body,commits,files,reviews,comments
gh pr diff <number>
gh pr checks <number>
gh pr status
```

Use cases:

- Understand PR scope before reviewing or drafting follow-up.
- Check CI/check status before suggesting merge.
- Read existing review comments before responding.

## Inspect Issues

```bash
gh issue list --limit 20
gh issue view <number> --json number,title,state,author,labels,assignees,body,comments
```

Use cases:

- Gather context before drafting an issue or PR that resolves it.
- Confirm issue number, labels, and acceptance context.

## Mutating Commands (Approval-Gated)

All commands below require explicit user approval before execution.

| Command | Purpose | Guardrail |
| --- | --- | --- |
| `gh pr create --title "..." --body-file <branch-name>.md` | Create PR | Prefer `--body-file`; confirm base/head, reviewers, labels |
| `gh pr create --draft ...` | Create draft PR | Use when work is not ready for review |
| `gh pr edit <number> ...` | Edit PR metadata/body | Confirm exact fields to change |
| `gh pr ready <number>` | Mark draft ready | Confirm checks/review readiness |
| `gh pr review <number> --approve|--comment|--request-changes` | Submit review | Confirm review intent and message |
| `gh pr merge <number> --squash|--merge|--rebase` | Merge PR | Require explicit approval and green checks; never auto-merge |
| `gh pr close/reopen <number>` | Close/reopen PR | Confirm reason and target PR |
| `gh pr comment <number> --body "..."` | Comment on PR | Confirm audience and content |
| `gh issue create --title "..." --body-file [issue]_[number].md` | Create issue | Confirm repository and title/body |
| `gh issue edit/close/reopen <number> ...` | Edit issue state/metadata | Confirm exact change |
| `gh issue comment <number> --body "..."` | Comment on issue | Confirm content |
| `gh api -X POST/PATCH/PUT/DELETE ...` | GitHub API mutation | Use only when `gh` subcommand is insufficient; confirm endpoint/payload |

## Useful API Fallback

Use `gh api` for read-only cases when `gh` subcommands do not expose required fields:

```bash
gh api repos/{owner}/{repo}/pulls/<number>
gh api repos/{owner}/{repo}/issues/<number>/comments
```

## Safety

- Do not push, create/edit/merge/review/close/reopen PRs, or create/edit/close/reopen/comment issues without explicit user approval.
- Redact secrets/tokens from command output.
- Prefer read commands first; treat every mutating `gh` command as approval-gated.
