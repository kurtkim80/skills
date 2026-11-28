# Standalone Interactive HTML Dashboards (Chart.js)

Use this pattern when delivering shareable, zero-server interactive dashboards as a single `.html` file alongside Python exploratory charts.

## 1. Core Architecture

- **Single self-contained HTML file:** Inline CSS, embedded JSON dataset (or clean fetch hook), and Chart.js loaded from an explicit versioned CDN or bundled locally when offline use is required.
- **Top control bar:** Global dropdown/date-range filters + reset button driving all KPI cards and charts from one `applyFilters()` pipeline.
- **Accessible KPI & Chart Grid:** CSS Grid (`repeat(auto-fit, minmax(240px, 1fr))`), explicit canvas container heights (`min-height: 300px`), and colorblind-safe categorical palettes (`#4C72B0`, `#DD8452`, `#55A868`, `#C44E52`).

## 2. Filter-Driven Chart Update Pattern

```javascript
function applyFilters() {
  const region = document.getElementById('regionFilter').value;
  const filtered = RAW_DATA.filter(
    (row) => region === 'ALL' || row.region === region,
  );

  updateKpis(filtered);
  trendChart.data.labels = filtered.map((r) => r.date);
  trendChart.data.datasets[0].data = filtered.map((r) => r.value);
  trendChart.update();
}
```

- Always handle zero-row filter states cleanly (show an empty-state message rather than `NaN` in KPI cards).
- Include data source, date range, and units in card subtitles or footer notes.
