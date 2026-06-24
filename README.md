# Visual PPT Preview to Editable Skill

Reusable Codex skill for building executive consulting-style PowerPoint decks through a preview-first workflow:

1. Start from the user's outline and reference visual style.
2. Generate full-slide preview images for approval.
3. Reconstruct the approved design as a 16:9 editable PPTX.
4. Preserve main text as native PowerPoint text while keeping complex visual layers high-fidelity.

## Install

Use the skill directory URL:

```text
https://github.com/Xueying-Li624/visual-ppt-preview-to-editable-skill/tree/main/skills/visual-ppt-preview-to-editable
```

## Default Prompt

```text
Use $visual-ppt-preview-to-editable to turn my outline and reference style into preview images first, then an editable PPTX after approval.
```

## Notes

- Main text should be rebuilt as editable PPT text where possible.
- Complex backgrounds, textures, screenshots, and detailed visual regions can remain embedded image/SVG assets.
- The workflow is intended for consulting-style decks where storyline, executive clarity, and visual fidelity matter.
