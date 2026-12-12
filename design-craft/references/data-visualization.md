# Data Visualization

Canonical technique entries. Implementation guidance and numeric examples are synthesized starting points, not measured original keyframes. See [sources.md](sources.md) for provenance.

## Data visualization

### 126 — Animated ranking visualization

**Technique:** Animate bars and their order over time with stable category identity, scale, units and temporal labels. Distinguish interpolated visual positions from observed measurements; allow pause/manual selection and static data access.

**Application / restraint:** Time-series ranking stories; avoid motion when accurate comparison is the main task.

**Origin:** V4 ECharts ranking.

### 127 — Spatial and 3D data visualization

**Technique:** Use geographic globe, spatial surface or 3D encoding only if depth/geography supports the analytical question. Offer legible labels, appropriate scales and simpler 2D alternatives; avoid perspective-distorted decorative bars.

**Application / restraint:** Geographic and multidimensional data; verify sources and encoding, don't invent missing values.

**Origin:** V4 ECharts spatial/3D.
