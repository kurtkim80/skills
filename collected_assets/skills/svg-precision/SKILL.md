---
name: svg-precision
description: Generate, validate, and render structurally accurate, cross-viewer compatible SVGs for icons, diagrams, charts, UI mockups, and technical drawings. Use when creating crisp vector assets, debugging malformed SVG geometry, or enforcing deterministic viewBox and coordinate rules; use technical-diagram-expert for C4/Mermaid architecture docs and data-visualization for statistical charts.
---

# SVG Precision

Produce clean, deterministic, valid SVG markup that renders consistently across browsers, Figma, Illustrator, and CLI rasterizers.

## Inspect First

Before authoring or editing SVGs, inspect:

- Target use case and canvas dimensions (icons: `24x24` or `32x32`; web UI mockups: `1440x900` or `390x844`; diagrams/charts: `1200x800` or `800x450`)
- Existing SVG conventions in the project (`currentColor` for UI icons, stroke widths, corner radii, CSS variables vs inline attributes)
- Available validation/rendering tools (`svgo`, `xmllint`, `rsvg-convert`, `resvg`, or `cairosvg` if PNG inspection is needed)

## Core Design & Structural Rules

1. **Always Set `viewBox` + Explicit Dimensions:** Define `viewBox="0 0 W H"` alongside explicit `width` and `height` (except fluid UI containers where `width="100%"` is intentional, still keeping `viewBox`).
2. **Deterministic Coordinates:** Prefer explicit absolute coordinates; round floats to 2–3 decimal places; never emit `NaN`, `Infinity`, or negative `width`/`height` attributes.
3. **Centralize Reusable Assets in `<defs>`:** Put gradients, arrowheads (`<marker>`), `<clipPath>`, and `<pattern>` definitions inside `<defs>` with unique `id` attributes so multi-SVG pages never suffer ID collisions.
4. **Cross-Viewer Predictability:** Avoid heavy/exotic SVG filter primitives when clean vector paths, opacity, or simple strokes achieve the goal. Remember text metrics vary by installed system fonts—leave generous text padding, specify generic fallback font families, or convert critical display marks to paths.
5. **Accessibility & Semantics:** Include `role="img"` and `<title>` for standalone meaningful SVGs, or `aria-hidden="true"` for purely decorative UI icons.

See [svg-spec-and-validation.md](references/svg-spec-and-validation.md) for clean SVG templates, icon vs. diagram defaults, and CLI validation/rendering commands.

## Verification Checklist

- [ ] XML is well-formed (`xmllint --noout file.svg` or XML parser passes)
- [ ] `viewBox` matches coordinate bounds with zero clipped strokes at edges (`stroke-width / 2` margin respected)
- [ ] Unique `<defs>` IDs (prefixed per asset when multiple SVGs share one DOM)
- [ ] Visual preview inspected (browser or rasterized PNG via `resvg` / `rsvg-convert`)

## Reference

Adapted for this repository's standards with reference to `dkyazzentwatwa/chatgpt-skills` (`svg-precision-skill`).
