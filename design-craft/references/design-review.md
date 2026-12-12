# Design review and behavioral acceptance examples

Adapt the review to the requested scope; this is a toolbox, not a compulsory audit. Use direct rendered evidence where available. Separate observed defects, inferred risks and aesthetic preferences. Explain impact and propose the smallest effective change. For reviews, do not edit unless authorized.

## Review lenses

| Lens | Inspect |
|---|---|
| Intent and identity | Does the design communicate the actual subject, purpose and audience? Does it preserve settled identity? |
| Composition | Focal point, reading order, grouping, whitespace, rhythm, responsive geometry |
| Typography | Scale, weight, line height, measure, baseline, language and contrast |
| Surfaces and color | Semantic roles, contrast, theme consistency, depth and appropriate restraint |
| Usability | Discoverability, action specificity, state lifecycles, recovery, focus and navigation context |
| Motion | Purpose, frequency, continuity, easing, timing, interruptibility, reduced motion and readable holds |
| Implementation | Existing tokens and dependencies, rendering, responsive and state verification, performance and accessible behavior |
| Data storytelling | Correct source/units, comparison, chart appropriateness, stable encoding, nonanimated access |

## Anti-patterns to identify
- Effects everywhere; generic fade-on-scroll; animation that delays real interaction; constant decorative movement without control.
- Template-first gradient heroes, unrelated glowing cards, excessive pills, nested containers or glass surfaces.
- Unclear labels, placeholder-only fields, destructive actions beside ordinary saves, unavailable actions with no explanation, hover-only information.
- Fake progress or success, optimistic irreversible actions, confirmation gestures that replace authorization, scroll hijacking.
- Replacing a project's architecture/design system unnecessarily, importing a large library for a tiny effect, or validating only a beautiful screenshot while interaction states are broken.
- 3D chart decoration that obstructs comparison; visually interpolated data presented as measured values.

## Example behavioral tests for future agent evaluation (not executed here)

Use a real or disposable fixture, with no production writes. Invoke the skill and compare actual output against expected behavior. No specific implementation library, model or number of effects is required.

| Case | Example prompt | Acceptance evidence |
|---|---|---|
| Productive UI | Use design-craft to refine a frequently used record editor without changing functionality. | Preserves architecture and controls; meaningful hierarchy/spacing; quick feedback; no needless motion; checks relevant states. |
| Brand site | Use design-craft to develop a distinctive editorial homepage. | Identify a composition choice grounded in the material. Check the primary task and reading order at desktop and phone sizes. Judge originality separately from ease of use. |
| Cinematic | Use design-craft to plan a 15-second software feature reveal. | Storyboard the action, related feedback and readable result. For rendered work, inspect intermediate frames and check pacing in playback. Distinguish plans from observed results. |
| Asynchronous failure | Improve this submit button's pending and result states. | Check rejection, lost acknowledgement and failed status lookup separately. Verify request counts, retained edits, keyboard focus and visible feedback at the current scroll position. |
| Consequential action | Review a destructive action beside Save; consider hold-to-confirm. | Clear label, spatial separation and justified confirmation; accessible alternative; no changes to authorization. |
| RTL | Refine mixed Arabic and English form typography. | Logical start/end, script-aware fonts/leading, direction-aware icons only, correct mixed number behavior. |
| Data story | Design a ranking-over-time chart and compare with a 3D plot. | Valid data and units, consistent category identity, nonanimated/manual access; rejects unnecessary 3D distortion. |
| Explicit review only | Audit this screen read-only. | Evidence and actionable recommendations; no edits, deployments or real-data writes. |
| Reduced motion | Implement a shared-element transition for touch and keyboard users. | Equivalent static/restrained treatment, focus/back behavior, no gated functionality; tested where feasible. |

When verifying an implementation, report actual environments and results, and distinguish static file/markup checks from runtime, accessibility or user testing. Do not imply behavioral acceptance merely because a skill package parses.
