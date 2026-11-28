# Issue Workflow

Use this reference when the user asks to draft an issue or task ticket.

## Objective

Transform an informal request into a professional, implementation-neutral issue draft.

## Workflow

### 1. Extract Context

- Identify the problem, missing capability, or risk.
- Determine work nature: backend, frontend, infrastructure/DevOps, integration, documentation, etc.
- Detect constraints, business rules, metrics, security, data flow, or operational limits.
- Classify needed work blocks.

### 2. Write Declaratively

- Load `references/documentation-rules.md` before drafting.
- Write the issue artifact in Spanish unless the user or target repository explicitly requires another language.
- Describe **what must be achieved**, not how to implement it.
- Avoid naming files, functions, libraries, or step-by-step implementation details.
- Use formulas such as: "Se debe investigar...", "Se debe implementar...", "Se debe integrar... para que...", "Se debe documentar... incluyendo...".
- Keep issue text understandable without author context.

### 3. Use the Required Structure

Create `[issue]_[number].md` in the repository root unless the user requests another path.

```markdown
# Título: [Título descriptivo del issue/tarea]

## Descripción

[Contexto del problema/tarea + bloques de trabajo]

## Propósito

[Beneficio esperado al completar la tarea]

## Referencias

- [Referencia IEEE si aplica]
```

Section rules:

- `## Descripción` contains context and work blocks.
- `## Propósito` is the penultimate section.
- `## Referencias` is the final section and nothing follows it.

### 4. Work Blocks

Use only the blocks that apply:

| Block                        | Use when                                         |
| ---------------------------- | ------------------------------------------------ |
| **Contexto / Problema**      | Explain current situation or gap                 |
| **Investigación**            | Understanding is needed before deciding          |
| **Análisis de alternativas** | Multiple viable paths must be evaluated          |
| **Implementación**           | Something new must be built                      |
| **Integración**              | Systems/components must connect                  |
| **Refactorización**          | Existing behavior/structure must be reorganized  |
| **Eliminación**              | Obsolete behavior must be removed                |
| **Documentación**            | Findings/decisions/instructions must be recorded |
| **Propuesta**                | A recommended path must be stated after analysis |

## Issue Template

```markdown
# Task [Número que debe preguntarse al usuario]: [Título descriptivo del issue/tarea]

## Descripción

[Contexto claro del estado actual.]

Se debe investigar [qué debe entenderse].

Se deben analizar las alternativas para [decisión], documentando la elección y su justificación.

Se debe implementar [capacidad necesaria] para [resultado esperado].

Se debe documentar [alcance de la documentación].

## Propósito

[Beneficio esperado, riesgo mitigado o valor entregado.]

## Referencias

- [Autor/Organización, "Título", Fuente, Año. Disponible: URL. [Accedido: día-mes-año].]
```

## GitHub CLI Support

If the issue will be created or inspected in GitHub, use the GitHub CLI reference. Do not create, edit, close, reopen, or comment on a remote issue without explicit user approval.
