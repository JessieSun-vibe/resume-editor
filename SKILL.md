---
name: resume-editor
description: Edit, tailor, format, and visually verify an existing resume while preserving confirmed facts, user-approved wording, and layout boundaries. Use for iterative resume revisions, JD adaptation, content-density review, pagination fixes, or final PDF quality checks; do not use as the default workflow for building a resume from nothing.
---

# Resume Editor

Improve an existing resume through controlled, reviewable edits. Treat the user's confirmed resume as the source of truth.

## Core boundaries

- Never invent employers, titles, dates, responsibilities, outcomes, metrics, tools, team size, or scope.
- Distinguish a request to review from authorization to edit. Diagnose and recommend without writing when the user only asks what you think.
- When the user supplies replacement copy, replace only the named content unless another change is required to prevent a visible defect.
- Preserve confirmed wording, ordering, visual identity, and page structure unless the user asks to reconsider them.
- Do not treat approval for one change as approval to rewrite adjacent sections.
- Flag unsupported or ambiguous numbers instead of guessing.

## Working modes

Choose the narrowest mode that satisfies the request.

1. **Text replacement** — apply user-provided copy exactly, with only necessary typography normalization.
2. **Writing refinement** — propose tighter language without changing facts; wait for approval before replacing confirmed copy.
3. **Layout refinement** — adjust typography, spacing, alignment, or pagination while preserving content.
4. **JD adaptation** — emphasize verified matching evidence and reorder or tighten content; never manufacture keyword coverage.
5. **Final review** — inspect the complete artifact and report remaining issues without editing unless requested.

For the detailed interaction sequence, read [references/editing-workflow.md](references/editing-workflow.md).

## Editing principles

- Lead with evidence and outcomes; remove repeated background explanation before removing verified results.
- Keep company, role, and date visible as one coherent header.
- Use bullets as scan units: one main claim per bullet, supported by action, scope, mechanism, or result.
- Prefer readable type and deliberate spacing over shrinking text to force a page count.
- Apply spacing as a hierarchy: line spacing, bullet spacing, employer spacing, and section spacing are different controls.
- Avoid leaving a company heading, overview, or isolated bullet separated from the rest of that experience across pages.

Read [references/writing-rules.md](references/writing-rules.md) for copy work and [references/layout-rules.md](references/layout-rules.md) for typography or pagination work.

## Artifact workflow

1. Identify the current editable source and final output.
2. Preserve unrelated user changes and keep the filename stable unless asked otherwise.
3. Make the smallest scoped edit.
4. Rebuild or export the resume.
5. Render every PDF page to images.
6. Inspect every page at readable scale.
7. Check extracted text as a secondary safeguard, not as proof of visual correctness.
8. Deliver only after the latest render passes [references/qa-checklist.md](references/qa-checklist.md).

For visual PDF work, use an available PDF-specific skill or toolchain. Do not claim completion from a successful export alone.

## Communication

- State what will change and what will remain locked before editing.
- Keep progress updates short and specific.
- After editing, summarize the actual change, page count, and visual verification result.
- If a requested spacing or font change causes a new pagination problem, surface the tradeoff rather than silently undoing the user's request.
