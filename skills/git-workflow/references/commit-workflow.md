# Commit Workflow

Use this reference when the user asks to prepare commits, build commit messages, or execute commits.

## Objective

Produce atomic Conventional Commits with explicit user approval before execution.

## Workflow

### 1. Inventory Changes

- Run `git status --short` and collect modified, staged, untracked, and deleted files.
- Exclude PR draft files named `<branch-name>.md` from commit proposals by default; include them only if the user explicitly requests it.
- Present the complete list to the user, indicating any PR draft excluded by default.

### 2. Ask for Exclusions

- Ask: "¿Quieres excluir algún archivo o directorio?"
- If the user excludes paths, remove them from the proposal and keep them out of `git add`.

### 3. Group by Atomic Responsibility

Group remaining files by one logical concern.

| Files touch                                | Same commit   | Example                                             |
| ------------------------------------------ | ------------- | --------------------------------------------------- |
| Same feature/configuration needed together | Yes           | dependency manifest + configuration that enables it |
| Different layers or concerns               | No            | UI change vs CI workflow                            |
| Single self-contained file                 | Usually alone | `.gitignore`, one workflow                          |
| Code and its tests                         | Yes           | implementation + tests for same behavior            |

**Rule:** one commit = one atomic concern that can be reverted independently.

### 4. Select Commit Type

| Type       | Use when                                     |
| ---------- | -------------------------------------------- |
| `feature`  | New capability that did not exist before     |
| `fix`      | Bug fix or security correction               |
| `refactor` | Internal restructure without behavior change |
| `test`     | Tests only                                   |
| `docs`     | Documentation only                           |
| `chore`    | Maintenance not affecting user behavior      |
| `style`    | Formatting/style only                        |
| `perf`     | Performance improvement                      |
| `ci`       | CI/CD workflows                              |
| `build`    | Build system, dependencies, packaging        |
| `delete`   | Removal of obsolete files/code               |
| `revert`   | Revert a previous commit                     |

### 5. Message Format

```text
tipo(alcance opcional): descripción imperativa

- Bullet con qué se hizo y por qué
- Bullet con qué se hizo y por qué
```

**Strict formatting rules:**

- Write commit messages in Spanish unless the user or target repository explicitly requires another language.
- No column limit for commit messages.
- The subject and each bullet must be a complete sentence written on a single line.
- Never wrap or split a subject or bullet across multiple lines.

### 6. Present for Approval

Always present the full proposal before execution:

```text
Commit 1:
   Archivos: ruta/a/archivo1, ruta/a/archivo2
   Mensaje completo:
      tipo(alcance): descripción imperativa en una sola línea

      - bullet 1 en una sola línea
      - bullet 2 en una sola línea

Commit 2:
   ...
```

**Disjoint rule:** a file may appear in only one commit in the same proposal.

User responses:

- `Todo OK, ejecuta` - execute commits sequentially.
- `Cambia el commit N por ...` - adjust and present the full proposal again.

### 7. Execute After Approval

Only after explicit approval:

```bash
git add <archivos-del-commit>
git commit -m "tipo(alcance): descripción" -m "- bullet"
```

- Execute one commit at a time.
- Wait for command completion before the next commit.
- Do not push, amend, rebase, cherry-pick, or use destructive reset without explicit user approval.
- Do not push unless the user explicitly asks.
