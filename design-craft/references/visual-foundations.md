# Visual Foundations

Canonical technique entries. Implementation guidance and numeric examples are synthesized starting points, not measured original keyframes. See [sources.md](sources.md) for provenance.

## Composition and hierarchy

When art direction is open, decide what the viewer should notice first and what they should be able to do next. Choose a specific property of the material to guide scale, rhythm or framing. If the same layout would suit an unrelated subject after swapping the name and colors, look for a stronger connection.

For example, a textile archive could lead with a full-width weave detail to show the maker's process, or align several swatches at the same scale to support comparison. Try the real headline, credits and primary action in the most constrained view. Check what each composition hides, implies or makes harder to find. A larger image can imply a featured maker. Use that emphasis deliberately.

### 030 — Visual hierarchy

**Technique:** Establish a deliberate reading order using scale, weight, placement, contrast and spacing; give the main message priority.

**Application / restraint:** All visual design; assess the composition at a glance before adding effects.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

### 031 — Scale contrast

**Technique:** Create clear size differences between primary and supporting elements rather than several similarly prominent headings.

**Application / restraint:** Editorial layouts, heroes and dashboards; maintain legibility and adapt to narrow viewports.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

### 032 — Negative space

**Technique:** Use intentional empty space to separate ideas and emphasize focal content instead of wrapping every element in decoration.

**Application / restraint:** All modes; productive layouts may need greater density without becoming cramped.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

### 033 — Asymmetric balance

**Technique:** Balance a visually heavy region with lighter content or space elsewhere, without requiring mirror symmetry.

**Application / restraint:** Editorial and campaign design; preserve reading order and responsive flow.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

### 034 — Gestalt proximity

**Technique:** Space related items closer together than unrelated groups. Give headings more space above than below so they visually belong to the following content.

**Application / restraint:** Forms, sections, tables and cards; avoid arbitrary equal gaps everywhere.

**Origin:** V5 tip 15; R2 research/synthesis: NNG visual design/Gestalt.

### 035 — Gestalt similarity

**Technique:** Give elements with related functions consistent shape, typography, color and interaction treatment.

**Application / restraint:** Design systems; visually distinguish different meanings even when shapes match.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

### 036 — Common region

**Technique:** Group truly related content with a boundary or surface when spacing alone is insufficient.

**Application / restraint:** Panels and controls; avoid cards within cards without semantic or spatial reason.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

### 037 — Common fate

**Technique:** Move related objects in the same direction or with coordinated timing to communicate grouping.

**Application / restraint:** Reordering, transitions, cinematic UI; avoid making unrelated controls move together.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

### 038 — Figure-ground separation

**Technique:** Distinguish foreground from background with contrast, whitespace, depth or restrained elevation.

**Application / restraint:** Overlays and dense pages; test actual contrast instead of assuming blur is enough.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

### 039 — Visual rhythm and repetition

**Technique:** Repeat key patterns of geometry, alignment, spacing or typography; introduce purposeful variation without losing coherence.

**Application / restraint:** Pages, editorial sequences and motion graphics; avoid monotonous identical grids.

**Origin:** R2 research/synthesis: NNG visual design/Gestalt.

## Typography and geometry

### 040 — Type scale

**Technique:** Define a compact system for display, heading, body, label and metadata roles, with responsive adjustments.

**Application / restraint:** All design; reuse existing tokens and avoid one-off font sizes.

**Origin:** R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 041 — Optical alignment

**Technique:** Align irregular visual objects by perceived center rather than bounding box alone; inspect the actual glyph and icon weight.

**Application / restraint:** Icon buttons and mixed shapes; use baseline alignment for text relationships (#120).

**Origin:** R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 042 — Optical typography

**Technique:** Tune tracking, weight and leading by role and font. Regular body weight (often 400) preserves hierarchy; display headings may use tighter leading (around 1.0–1.15) with ordinary headings around 1.15–1.35 and body around 1.4–1.65 as starting ranges.

**Application / restraint:** All text; inspect language, diacritics, font metrics and user text resizing, not just numeric settings.

**Origin:** V5 tip 3, 6; R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 043 — Controlled reading measure

**Technique:** Limit sustained prose to a comfortable measure, often around 45–75 characters per line as a starting point, adapting to language and font.

**Application / restraint:** Articles and descriptive text; data tables and compact labels have different needs.

**Origin:** R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 044 — Modular spacing system

**Technique:** Use existing spacing tokens or a coherent scale such as 4/8/12/16/24/32/48. Make inter-group gaps larger than inner gaps. Smaller text line-box height can inspire spacing between a metric and label, but use optical judgment.

**Application / restraint:** All layouts; avoid arbitrary rigid spacing or replacing existing tokens.

**Origin:** V5 tip 15, 18; R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 045 — Responsive grid

**Technique:** Align content to columns, margins and gutters; let layout reflow with available space and preserve priority and reading order.

**Application / restraint:** Websites and applications; test actual content rather than fixed-device assumptions.

**Origin:** R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 046 — Concentric corner radii

**Technique:** For uniform inset p, start with inner radius max(0, outer radius minus p), then inspect visual geometry and adjust for unusual shapes.

**Application / restraint:** Nested cards, buttons and panels; not a universal rule for continuous/squircle corners.

**Origin:** R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 047 — Fluid typography and spacing

**Technique:** Use bounded scaling (e.g. CSS clamp with appropriate rem and viewport terms) to adapt margins and type without extreme values.

**Application / restraint:** Responsive websites; preserve zoom and readable bounds.

**Origin:** R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 048 — Component-responsive layouts

**Technique:** Use available container size to adapt a reusable component, e.g. container queries when supported.

**Application / restraint:** Cards, sidebars and embedded panels; provide a resilient baseline layout.

**Origin:** R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 049 — Bidirectional layout

**Technique:** Use logical properties, start/end alignment, direction-aware navigation and script-appropriate fonts. Mirror only direction-dependent icons; test mixed text and numeric direction.

**Application / restraint:** Arabic and multilingual projects; respect language and typographic conventions.

**Origin:** R2 research/synthesis: Apple HIG, USWDS, Carbon, MDN; geometric heuristics.

### 115 — Start-aligned long text

**Technique:** Give multi-line reading content a stable starting edge using text-align:start for locale awareness. Center only short intentional statements when suitable.

**Application / restraint:** Prose, forms and descriptions; respect RTL and editorial exceptions.

**Origin:** V5 tip 1.

### 116 — Proportional control padding and sizing

**Technique:** Use label line-box height as a proportion reference: 20px label line box plus 10px vertical padding each side yields 40px height; horizontal padding often larger (e.g. 20px). Tune to content, icons, density and target size.

**Application / restraint:** Buttons and toasts; approximate half-height label is a heuristic, not a standard.

**Origin:** V5 tip 2, 13.

### 118 — Sentence-case interface typography

**Technique:** Use consistent natural sentence case for ordinary headings, buttons and labels; preserve proper nouns, language rules and established editorial identity.

**Application / restraint:** UI copy; not a blanket restriction on branded display text.

**Origin:** V5 tip 8.

### 120 — Mixed-size baseline alignment

**Technique:** Align neighboring large and small text along shared typographic baseline, e.g. flex align-items:baseline for price and billing period.

**Application / restraint:** Metrics, units and mixed-size headlines; inspect font and script behavior.

**Origin:** V5 tip 10.

## Colour and surfaces

### 050 — Semantic colour tokens

**Technique:** Separate palette values from roles such as surface, text, action, border, success and error. Map roles per theme.

**Application / restraint:** Reusable systems; preserve meaning and contrast across states.

**Origin:** R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 051 — Restrained accent colours

**Technique:** Reserve stronger color for meaningful states and focal actions, using an intentional neutral foundation.

**Application / restraint:** Productive and hybrid designs; expressive palettes may use more color with a clear hierarchy.

**Origin:** R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 052 — Perceptual colour scales

**Technique:** Build coherent tonal families using HSL or perceptually oriented OKLCH; tune lightness and chroma with deliberate hue shifts if needed. Check contrast and gamut separately.

**Application / restraint:** Brand scales and sequential charts; categorical charts need distinguishable categories.

**Origin:** V5 tip 12; R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 053 — Layered shadows

**Technique:** Combine subtle contact and ambient shadows with consistent light direction and elevation. Example: 0 1px 2px / 6%, 0 4px 10px / 6%, 0 12px 24px / 4% black, adjusted to theme.

**Application / restraint:** Raised surfaces; avoid heavy shadows everywhere and profile animated shadows.

**Origin:** V5 tip 7; R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 054 — Surface hierarchy

**Technique:** Distinguish base, raised and overlay surfaces by tone, border and appropriate elevation, not shadow alone.

**Application / restraint:** Dashboards and dialogs; verify both light and dark themes.

**Origin:** R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 055 — Inner highlights

**Technique:** Use a subtle illuminated edge or inset highlight to imply material thickness and directional light.

**Application / restraint:** Expressive surfaces and video objects; don't reduce text contrast.

**Origin:** R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 056 — Controlled glassmorphism and liquid glass

**Technique:** Use selective translucency, backdrop blur, subtle borders and highlights. Optically responsive glass may add lens distortion/reflection or deformation; CSS blur alone is not true refraction. Prefer native materials where suitable.

**Application / restraint:** Creative overlays and media controls; avoid unpredictable text contrast and costly full-screen blur.

**Origin:** V3 tip 11; R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 057 — Mesh and atmospheric gradients

**Technique:** Layer diffuse color fields for atmosphere; use slow optional motion in expressive settings and static alternatives for performance.

**Application / restraint:** Heroes and video backgrounds; gradients should support, not dominate, the focal point.

**Origin:** R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 058 — Micro-texture and grain

**Technique:** Add very subtle noise to soften banding or suggest material character.

**Application / restraint:** Editorial and cinematic surfaces; avoid legibility loss and oversized assets.

**Origin:** R2 research/synthesis: USWDS, Apple HIG; creative synthesis.

### 059 — Dynamic bloom and light propagation

**Technique:** Animate local halo intensity, gradient stroke and expanding fading light ripple in response to clicks or transformations. Separate sharp core from blurred bloom layers.

**Application / restraint:** Cinematic UI and selected creative interactions; avoid distracting bright flashes.

**Origin:** R2 research/synthesis: USWDS, Apple HIG; creative synthesis; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 117 — Chromatically tinted neutrals

**Technique:** Choose a subtle neutral undertone coherent with brand colors (cool blue, warm earth, green etc.). The V5 demonstration uses #E8EEF9 as one cool example.

**Application / restraint:** Surfaces and borders; no universal blue-grey mandate, check contrast.

**Origin:** V5 tip 4.

### 119 — Hue-harmonized foreground text

**Technique:** Choose darker/lighter foreground tones related to colored surfaces, e.g. #92400E on warm yellow, rather than automatically using pure black. Verify contrast for actual pair and states.

**Application / restraint:** Alerts, status badges and tinted cards; harmony never overrides readability.

**Origin:** V5 tip 9.

### 121 — Dark-mode saturation adjustment

**Technique:** Tune chroma, lightness and surface opacity for dark backgrounds rather than copying light-mode values blindly. Keep semantic tokens and contrast correct.

**Application / restraint:** Dark themes; vivid accents can still be intentional, not all colors need desaturation.

**Origin:** V5 tip 16.

### 122 — Pixelated and dithered atmospheres

**Technique:** Combine soft light fields with visible discrete dot/pixel/halftone patterns via SVG, canvas, shaders or masks. Animate the light or phase selectively.

**Application / restraint:** Technology branding and motion graphics; ensure a static fallback, don't reduce legibility.

**Origin:** V4 React Bits pixelated background.
