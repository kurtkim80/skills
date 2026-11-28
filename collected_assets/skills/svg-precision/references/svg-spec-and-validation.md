# SVG Templates & Validation Reference

## 1. UI Icon Template (`24x24`, `currentColor`)

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="24" height="24"
     fill="none" stroke="currentColor" stroke-width="2"
     stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
  <rect x="3" y="3" width="18" height="18" rx="3" />
  <path d="M9 12l2 2 4-4" />
</svg>
```

## 2. Diagram Template (`800x400`, Scoped `<defs>`)

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 400" width="800" height="400" role="img">
  <title>Pipeline Flow</title>
  <defs>
    <marker id="flow-arrow" viewBox="0 0 10 10" refX="9" refY="5"
            markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#475569" />
    </marker>
  </defs>
  <rect x="40" y="150" width="180" height="80" rx="10" fill="#f8fafc" stroke="#334155" stroke-width="2" />
  <text x="130" y="195" text-anchor="middle" font-family="system-ui, sans-serif" font-size="16" fill="#0f172a">Ingest</text>
  <line x1="220" y1="190" x2="340" y2="190" stroke="#475569" stroke-width="2" marker-end="url(#flow-arrow)" />
</svg>
```

## 3. CLI Validation & Raster Inspection

```bash
# Validate XML structure
xmllint --noout diagram.svg

# Rasterize for visual inspection (if librsvg or resvg is installed)
rsvg-convert -w 1600 diagram.svg -o preview.png
```
