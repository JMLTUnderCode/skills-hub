# Pull Request Workflow

Use this reference when the user asks to draft or prepare a pull request.

## Objective

Produce a PR markdown draft grounded in real branch changes and reproducible validation steps.

## Workflow

### 1. Analyze the Branch

Identify the base branch (`main`, `develop`, or the branch named by the user) and inspect only branch-specific changes.

```bash
git log origin/<base>..HEAD --oneline
git log origin/<base>..HEAD --name-only --pretty=format:"Commit: %h - %s"
git diff --stat origin/<base>..HEAD
git diff origin/<base>..HEAD
```

### 2. Inspect Real Changes

- Read the full diff and the relevant file contents.
- Do not write the PR from commit messages alone.
- Contrast commit intent with actual code/documentation changes.

### 3. Draft the PR File

- Load `references/documentation-rules.md` before drafting.
- Create `<branch-name>.md` in the repository root unless the user requests another path.
- Treat `<branch-name>.md` as an untracked local artifact: it is never staged, committed, or listed in a commit proposal, and a generic "commit everything" request does not waive the rule. If the repository would otherwise show it as noise, add it to `.git/info/exclude`, not to `.gitignore`.
- Write the PR artifact in Spanish unless the user or target repository explicitly requires another language.
- Recommend a PR title in Conventional Commit format when it fits the change.
- Keep the issue-closing line compatible with GitHub keywords; preserve the project-preferred format when present (for example: `Este Pull Request resolve #[Número del issue que resuelve, preguntar al usuario el número]`).
- Describe the current state of the change clearly, without relying on private author context.
- Keep the body prose-first: around 80% descriptive natural text and around 20% code, commands, or identifiers that a reviewer genuinely needs.

### 4. Write Repository-Specific Validation

The "Notas operativas y pasos para validar localmente" section must help a reviewer reproduce the implementation and observe results in the target repository.

Do not copy repo-specific commands from other projects. Instead:

- Identify the project's actual setup, build, test, lint, runtime, or data-preparation commands.
- Order steps from essential to complex.
- Include expected observable outcomes where useful (test pass, endpoint response, UI state, generated artifact).
- If a step cannot be executed in the current environment, state the exact command and the expected result.

### 5. GitHub CLI Support

When useful, inspect or operate PRs with `gh` after checking the GitHub CLI reference:

```bash
gh pr view <number> --json number,title,state,body,commits,files,reviews
gh pr diff <number>
gh pr checks <number>
```

- Prefer `--body-file <branch-name>.md` when creating or editing a PR body.
- Do not create, update, merge, close, reopen, review, or comment on a remote PR without explicit user approval.

## Text and Code Proportion

A PR description explains a change; it is not a patch transcript.

- Target roughly 80% descriptive natural text and 20% code or literal excerpts.
- The 20% covers only what truly belongs in the body: commands a reviewer runs, configuration keys, paths, or a short signature that prose cannot name precisely.
- Never paste diff hunks, whole functions, or long file listings; describe the behavior in sentences and point to the affected component.
- Prefer paragraphs over bullet dumps; reserve lists for ordered validation steps or acceptance items.

## Anti-Patterns

- Vague PR titles such as "fix" or "update".
- Bodies dominated by code blocks or file inventories instead of explanation.
- Giant PRs that mix unrelated concerns; recommend splitting by atomic concern.
- Empty or generic descriptions that do not explain what changed and why.
- Drafting from commit messages without reading the real diff.
- Validation steps copied from another repository or not reproducible in the target repository.

## PR Template

```markdown
# [Título descriptivo de los cambios]

## Resumen

[Resumen claro y conciso del problema, la solución y el estado actual.]

[El agente debe marcar con una "X" las opciones que apliquen.]
- [ ] Nueva funcionalidad (feature)
- [ ] Corrección de errores (bugfix)
- [ ] Refactorización / Optimización de código (refactor)
- [ ] Documentación (docs)
- [ ] Configuración / CI/CD / DevOps

Este Pull Request resolve #[Número del issue que resuelve, preguntar al usuario el número]

## Descripción técnica por componente

[Explicar en prosa la lógica aplicada por componente, contrastada con el diff real.]

### [Componente 1]

[Detalle técnico]

### [Componente 2]

[Detalle técnico]

## Notas operativas y pasos para validar localmente

[Escribir pasos específicos del repositorio objetivo para que un revisor pueda replicar la implementación y observar resultados.]

1. [Preparación del entorno o dependencias necesarias]
   ```bash
   [comando real del repositorio]
   ```
2. [Ejecución/verificación principal]
   ```bash
   [comando real del repositorio]
   ```
3. [Validación de resultado observable: tests, build, endpoint, UI, artefacto, log, etc.]
   ```bash
   [comando real del repositorio, si aplica]
   ```

## Referencias

- [Autor/Organización, "Título", Fuente, Año. Disponible: URL. [Accedido: día-mes-año].]
```
