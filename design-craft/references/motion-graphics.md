# Motion Graphics

Canonical technique entries. Implementation guidance and numeric examples are synthesized starting points, not measured original keyframes. See [sources.md](sources.md) for provenance.

## Advanced motion

### 070 — Anticipation

**Technique:** Add a small preparatory compression or motion before a larger expressive movement; acknowledge real user actions immediately.

**Application / restraint:** Motion graphics and selected transitions; avoid delaying task interaction for drama.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 071 — Squash and stretch

**Technique:** Briefly deform a shape to convey impact or elasticity while approximately preserving visual volume. Keep text legible.

**Application / restraint:** Expressive icons and video; avoid distorting essential text.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 072 — Follow-through

**Technique:** Let a secondary attachment, highlight or shadow settle slightly after the main object.

**Application / restraint:** Cinematic and tactile motion; keep the functional control ready immediately.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion.

### 073 — Overlapping action

**Technique:** Offset starts and stops of related motion instead of moving every element in lockstep.

**Application / restraint:** Sequence choreography and cards; avoid extended delays on essential content.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion.

### 074 — Arc-based motion

**Technique:** Move objects along curved trajectories through a path or keyframes to suggest organic movement.

**Application / restraint:** Object storytelling and expressive UI; choose direct paths for frequent tasks.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion.

### 075 — Secondary action

**Technique:** Add supporting movement, such as a shadow or reflection, that reinforces the primary action without competing for focus.

**Application / restraint:** Depth cues and video; use sparingly.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion.

### 076 — Velocity-aware springs

**Technique:** Retarget an in-flight spring from its current position and velocity when an interaction reverses. Adjust damping and stiffness to settle predictably.

**Application / restraint:** Drag, toggle and interactive transitions; use accessible instant alternatives.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion.

### 077 — Directional navigation transitions

**Technique:** Use coherent movement direction to signify hierarchy or navigation; adapt for locale and platform conventions.

**Application / restraint:** Screen transitions; preserve back navigation and avoid disorienting sweeps.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion.

### 078 — Magnetic interactions

**Technique:** Apply small pointer-proximity offsets to a decorative inner element with smooth return. Keep the actual control's hitbox stable.

**Application / restraint:** Expressive CTAs; avoid requiring precise moving targets or hover-only access.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion.

### 079 — Drag inertia and snap points

**Technique:** Track gesture velocity, let motion decay and settle at meaningful bounded snap positions. Support cancel and non-drag alternatives.

**Application / restraint:** Carousels, sheets and direct manipulation; prefer native behavior if available.

**Origin:** R2 research/synthesis: Adobe animation principles, Carbon motion.

### 125 — Procedural pattern animation

**Technique:** Derive repeated elements' position, scale, color or opacity from time, distance, angle and phase (e.g. sine/radial wave). Use seeded randomness for reproducible video where relevant.

**Application / restraint:** Particle grids, waves and atmospheric graphics; bound work per frame, pause when unnecessary.

**Origin:** V4 Anime.js procedural grids.

## Cinematic motion graphics

### 080 — Visual match cut

**Technique:** Transition between different scenes through matching position, shape, color or movement. A cut can be direct; a morph is not required.

**Application / restraint:** Motion graphics and product storytelling; make visual continuity intentional.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 081 — Occlusion transition

**Technique:** Let a foreground object cover the frame, hide the cut and reveal the next composition as it clears.

**Application / restraint:** Video transitions; ensure the reveal direction and scale make spatial sense.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis.

### 082 — 2.5D parallax

**Technique:** Place flat layers at simulated depth and move them at different rates; nearer layers travel further for a given camera shift.

**Application / restraint:** Cinematic scenes and selective web storytelling; avoid mandatory parallax under reduced motion.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis.

### 083 — Virtual camera choreography

**Technique:** Plan pan, tilt, dolly, zoom and perspective to guide attention; distinguish camera movement from scaling the whole composition.

**Application / restraint:** Product launch and explainer video; establish spatial anchors and avoid gratuitous camera motion.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 084 — Depth-of-field transitions

**Technique:** Move the focal plane between layers so relevant objects sharpen and other layers soften.

**Application / restraint:** Cinematic staging; do not blur information a viewer must currently read.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 085 — Velocity-dependent motion blur

**Technique:** Use renderer-native shutter/motion blur where possible or brief directional blur during fast motion; resolve to sharp resting frames.

**Application / restraint:** Video and fast expressive transitions; expensive filters and text readability matter.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 086 — Kinetic typography with anchor control

**Technique:** Animate glyphs, words or lines around meaningful baselines, masks and transform origins; choreograph emphasis and timing to meaning.

**Application / restraint:** Titles and explainers; preserve shaping for complex scripts and readable holds.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 087 — Animated paths and stroke tracing

**Technique:** Reveal paths progressively with stroke-dasharray/offset or renderer trim paths; coordinate direction and sequence.

**Application / restraint:** Logos, diagrams and line art; a final static accessible equivalent is necessary for informational diagrams.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis.

### 088 — Exploded-view assembly

**Technique:** Separate a product or interface into identifiable layers, then reassemble with coordinated transforms and depth.

**Application / restraint:** Explainers and technical visuals; don't imply an inaccurate real architecture.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis.

### 089 — Master timeline and visual beats

**Technique:** Compose the opening, decisive change and result at delivery size. Identify what the viewer must read in each. Reserve those holds first, then fit the movement and optional sound around them. Count reading time from when the needed information is legible and stable. If time is tight, simplify the sequence or shorten a decorative move.

**Application / restraint:** Track one visual anchor through the change. Group cues that describe the same event. For example, when a filter takes effect, update the selection, count and results coherently. If results are still pending, make that visible. A departing item can fade out without continuing to look selectable. Never imply that a request has succeeded before confirmation.

**Origin:** R2 research/synthesis: Adobe After Effects; cinematic synthesis; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

## Reviewing a sequence

Inspect just before, during and after each important handoff. Can the eye follow the selected object? Does a fading control briefly suggest the wrong choice? Check text contrast over changing backgrounds and look for jumps, collisions or accidental blank frames. A matched cut can preserve identity better than a strained morph.

Play the delivered clip at normal speed when possible. Check whether the intended reading order survives and whether the final hold is long enough for the actual copy. After a repair, replay the affected passage with its lead-in and exit. Separate observations from sampled frames, playback diagnostics and a viewer's judgment of pacing.

## Cinematic UI study

The V0 demonstration of Claude and CraftEffect informed this example. For an original sequence, pick one object the viewer can follow from an action to its result. A thumbnail might expand into a detail view as the surrounding controls recede. Keep the selected object recognizable and the product behavior accurate.

Build a coherent visual narrative: a central object evolves through recognizable states, with synchronized dimensions, corner radii, position, opacity, scale, gradient, rotation and blur. Design sharp readable resting compositions first. Use reactive localized lighting as feedback, not an unrelated constant effect. A cursor can be a choreographed actor in a demonstration, but fictional motion must not imply unsupported product functionality. Distinguish actual shared-element interpolation from a visually matched cut/crossfade.

Suggested layer order, top to bottom: cursor; typography/icons; active feedback/progress; shape containers; blurred halo/bloom; background. Keep camera motion and object transforms separable. Coordinate through a master timeline, including optional sound cues using appropriately licensed assets.

Illustrative production settings: 16:9, 1920×1080, 30–60 fps depending on delivery; 250–500 ms ordinary transitions, 400–700 ms major morphs, 50–120 ms stagger, 400–700 ms ripple. Exploratory perspective 800–1200px for a CSS-like renderer, Z rotation ±5–12°, X/Y ±8–20°, glow blur 30–100px ambient and 6–20px edge at suitable resolution. Adapt to actual composition, renderer and aspect ratio; these are not measurements of the reel. A short closing hold is essential for comprehension, sized to text length and audience.

## Motion vocabulary

- Geometry: translation, scale, rotation, bounds, radius, shape interpolation, anchor/pivot, perspective.
- Time and dynamics: duration, delay, stagger, easing, velocity, acceleration, spring, damping, inertia, anticipation, overlap, follow-through, hold.
- Visibility and material: opacity, masks, clipping, blur, gradient, highlight, reflection, shadow, bloom, texture, stroke reveal.
- Interaction: pointer tracking, press, hover/focus, drag, snap, state transition and feedback.
- Narrative: staging, focal hierarchy, scene continuity, visual beats and resolution.

Compose these primitives independently rather than choosing effects by name alone. Inspect key frames and in-between frames. For video, verify actual exported dimensions, frame rate, duration and readable text; for interactive designs, verify usability and reduced motion.
