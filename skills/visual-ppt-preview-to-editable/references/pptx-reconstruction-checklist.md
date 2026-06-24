# PPTX Reconstruction Checklist

Use this checklist after preview approval and before final handoff.

## Inputs

- Confirm source deck, outline, screenshots, and reference style are all considered.
- Extract source text from PPT XML, OCR, or manual reading if the file does not open normally.
- Preserve all real data, cases, historical charts, process diagrams, screenshots, and project-specific materials.
- If the user specifies a font, verify it is installed and use the real family name in the PPT builder.

## Slide Planning

For each slide, write or mentally confirm:

- Objective: what the slide must accomplish.
- Audience reason: why the audience should care.
- Main message: the executive takeaway.
- Visual emphasis: what should be largest, brightest, or most central.
- Editable layer: text, numbers, labels, callouts, simple shapes.
- Asset layer: background, texture, complex icons, screenshots, intricate diagrams.

## Preview Image Creation

- Generate previews at 16:9.
- Keep layout close to the intended final PPT, including titles, gutters, footers, and page density.
- Use consistent visual language across all pages.
- Keep generated text short and directional; final wording should be recreated natively.
- Show the user previews before final PPT construction.

## PPTX Build

- Build each slide with a background or visual asset layer plus native text/shape layer.
- Recreate main titles, subtitles, bullets, numbers, conclusion bars, footnotes, section labels, and page numbers as editable text.
- Use native line/shape objects for simple grids, dividers, arrows, process boxes, and labels.
- Retain complex textures, glow, depth, screenshots, intricate diagrams, and high-detail visual clusters as images/SVGs.
- Use local fonts through the correct installed family name. If a font fails, use the closest fallback and disclose it.
- Use grouped objects only when they improve usability. Do not lock all content into one uneditable group.

## Fidelity Rules

- Never use a single full-slide screenshot as the final slide unless the user explicitly asks for a non-editable replica.
- Avoid default PowerPoint effects that make a premium reference style look generic.
- If covering text from a background image, match the local background color/gradient and overlay clean native text.
- If data cannot be accurately recovered from a chart image, rebuild only as a visual approximation and disclose it.
- Preserve logos, trademarks, product UI, people, and official images as original raster assets; do not redraw them.

## Visual QA

- Render final PPTX to slide preview images.
- Compare the rendered PPTX with approved previews for composition, spacing, contrast, hierarchy, and overall polish.
- Check desktop-scale readability for projection.
- Check that every main text box is editable and not accidentally rasterized.
- Check no text is clipped, overlapped, misaligned, or too small to read.
- Check all image paths are embedded, not linked to fragile local paths.

## Final Disclosure

In the final response, include:

- Final PPTX path.
- Preview/render path if useful.
- Editable elements: main text, shapes, simple diagrams, charts, page numbers.
- Embedded assets: backgrounds, complex icons, textures, screenshots, logos, detailed visuals.
- Non-editable exceptions: small labels inside complex assets, brand screenshots, complex chart areas.
- Any approximation note, especially for visually reconstructed charts without source data.
