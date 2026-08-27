# Resume Editor

`resume-editor` is a reusable Codex skill for controlled, iterative editing of an existing resume.

It focuses on preserving confirmed facts and user-approved wording while improving clarity, layout, pagination, JD relevance, and final PDF quality.

## What it does

- Replaces or refines resume copy without inventing experience or metrics.
- Separates review-only requests from authorization to edit.
- Preserves confirmed layout and content boundaries.
- Handles typography, spacing, alignment, density, and pagination as distinct decisions.
- Renders and inspects every PDF page before delivery.
- Supports evidence-based JD adaptation without manufacturing keyword matches.

## Install

Copy or clone this folder into your Codex skills directory:

```bash
git clone https://github.com/JessieSun-vibe/resume-editor.git ~/.codex/skills/resume-editor
```

Restart or refresh Codex so the skill appears in the available skills list.

## Use

Invoke it explicitly:

```text
Use $resume-editor to revise this resume while preserving confirmed facts and layout decisions.
```

The skill can also be selected automatically for iterative resume editing, JD tailoring, layout refinement, pagination fixes, and final resume review.

## Structure

```text
resume-editor/
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── editing-workflow.md
│   ├── writing-rules.md
│   ├── layout-rules.md
│   └── qa-checklist.md
├── LICENSE
└── NOTICE
```

## Independence and attribution

This is an independent implementation based on observed resume-editing workflows and user feedback. It does not copy templates, scripts, schemas, or instruction text from yanliudesign's MIT-licensed `resume-skill`. See [NOTICE](NOTICE) for context.

## License

MIT License. See [LICENSE](LICENSE).
