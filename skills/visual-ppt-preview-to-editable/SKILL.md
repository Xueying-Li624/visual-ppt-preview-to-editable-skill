---
name: visual-ppt-preview-to-editable
description: Create executive consulting-style PowerPoint decks from user outlines and reference styles by first producing full-slide preview images for approval, then reconstructing a 16:9 editable PPTX with high visual fidelity. Use when the user asks for PPT/PPTX design, deck polishing, consulting presentation creation, image-to-editable-slide reconstruction, or explicitly wants a preview-first workflow before building the final PowerPoint.
---

# Visual PPT Preview To Editable

## Core Promise

Transform a rough outline, source PPT, screenshots, and/or a visual reference into a professional presentation through a two-stage workflow:

1. Produce complete slide preview images first so the user can approve direction, storyline, and visual style.
2. After approval, rebuild the deck as a `.pptx` with editable main text and high-fidelity visual layers.

Do not jump directly into PPTX construction unless the user explicitly asks to skip previews.

## Operating Principles

- Preserve truth before design: do not invent data, cases, facts, logos, charts, project names, or results.
- Reuse source materials before generating new assets: original PPT assets, user uploads, local reference decks, web sources when requested/needed, then AI-generated visuals.
- Treat the work as consulting communication, not decoration: clarify storyline, page objective, information hierarchy, executive takeaway, and visual emphasis.
- Keep main text editable in PowerPoint: titles, subtitles, bullets, captions, key numbers, conclusions, footnotes, page numbers, section labels, and speaker-facing copy should be native text boxes where possible.
- Preserve complex design quality with image/SVG/raster layers when rebuilding everything as editable shapes would make the slide look low-quality.
- Use the user's specified language, tone, brand, font, aspect ratio, and reference style. For Lee's BMW/client-management decks, default to concise American executive English, `BMWGroupTN Condensed` when installed, 16:9, dark premium consulting style, cyan/BMW-blue highlights, and strict grid alignment.

## Stage 1: Understand Before Designing

Before creating visuals, inspect and summarize:

- Input outline and source PPT text.
- Any reference PPT, screenshot, brand style, font requirement, and language requirement.
- Intended audience, especially whether it is for client management, students, internal teams, or technical reviewers.
- Slide count, desired storyline, and whether the user expects a full deck or only selected pages.

For each slide, decide:

- Page objective: what this page must make the audience understand.
- Audience reason: why this page matters to the audience.
- Main message: the one sentence the audience should remember.
- Visual strategy: chart, flow, timeline, matrix, cards, dashboard, map, hero visual, or mixed layout.

If the outline is thin, enrich the content only by reframing and sharpening the user's existing facts. Label assumptions. Do not add unsupported claims.

## Stage 2: Produce Preview Images First

Create one full-slide preview image per slide before building the PPTX.

Preview requirements:

- Match final slide ratio, normally 16:9.
- Show complete composition, not isolated components.
- Use no-text or low-text generated backgrounds when possible, then plan native text overlays for final PPTX.
- If preview text is generated inside the image, treat it as directional only; rebuild final main text natively.
- Keep style consistent across all slides: color system, typography, spacing, icon treatment, footer, page numbers, and visual density.
- Present previews to the user and wait for approval or revision direction before final PPTX build.

For multi-slide decks, deliver all requested preview images together when feasible so the user can judge system consistency.

## Stage 3: Build The Editable PPTX

After the user approves previews, split each slide into two layers:

- Complex visual asset layer: backgrounds, photos, glows, textures, network fields, 3D renders, brand screenshots, intricate diagrams, complex icons, and high-detail charts may be embedded as image/SVG assets.
- Editable information layer: main titles, subtitles, bullets, key figures, labels, conclusion bars, callouts, footnotes, and page numbers must be rebuilt with native PowerPoint text/shapes wherever feasible.

Use a mixed-fidelity strategy:

- Do not flatten a whole slide into one screenshot.
- Do not rebuild complex visual effects with default low-quality PowerPoint shapes if it damages visual quality.
- If source-image text must become editable, cover or crop the original text area, then overlay native text to avoid double text.
- For charts with reliable data, rebuild native charts. If data cannot be recovered, use visual approximation and disclose it.
- For simple lines, separators, boxes, tables, labels, and progress markers, use editable PPT elements.

## Page-Type Handling

Choose visual patterns automatically:

- Timeline: use timeline/progress layout.
- Bar/line/pie chart: rebuild as chart component when data is available.
- Map: use map component or retained map image plus editable labels.
- Process or workflow: use diagram layout with editable step labels.
- Persona or expert profile: use person-card layout.
- Case page: use situation-to-impact or growth-path layout.
- Data page: use KPI cards, chart blocks, and executive takeaway.
- Capability page: use card grid, maturity model, or value-chain layout.
- Strategy page: use phased roadmap, decision tree, or operating model.

## Visual System

Define the deck system once and reuse it:

- Colors: primary background, accent, secondary accent, neutral text, muted text, line color, warning/success colors if needed.
- Typography: font family, title scale, section labels, body text, captions, numeric emphasis.
- Layout: margins, grid, footer, page number location, header rhythm.
- Icons: consistent stroke width and color; use real logos or official icons only when provided or legitimately sourced.
- Images: prefer real project/client materials; avoid generic handshake, staged business stock, and obvious AI-looking people.

For consulting decks, favor dense but readable pages, clear executive takeaways, tight hierarchy, and crisp alignment. Avoid marketing landing-page composition unless the deck truly needs it.

## QA Before Delivery

Read `references/pptx-reconstruction-checklist.md` when building a final PPTX.

Always verify:

- The `.pptx` opens successfully.
- Slides render as preview images for visual inspection.
- Main text remains editable, not trapped in full-slide images.
- Font requirements are applied or clearly disclosed if unavailable.
- No text overflows, overlaps, or drifts outside containers.
- Page numbers, footers, section labels, and titles are consistent.
- Any non-editable areas, visual approximations, and tradeoffs are disclosed in the final response.

## Final Handoff

Return the PPTX file path and, when available, preview image path(s). Briefly state:

- Which elements are editable text/shapes/charts.
- Which elements are embedded images/SVGs.
- Which small text or complex visual areas remain non-editable.
- Where visual fidelity was prioritized over editability.
