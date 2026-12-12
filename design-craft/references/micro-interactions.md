# Micro Interactions

Canonical technique entries. Implementation guidance and numeric examples are synthesized starting points, not measured original keyframes. See [sources.md](sources.md) for provenance.

## Spatial transformations

### 001 — Cursor-reactive 3D tilt

**Technique:** Map pointer position relative to the card center to restrained X/Y rotation, moving radial reflection and consistent shadow. Smooth entry and return to neutral; use a stable hit area and static touch/reduced-motion fallback.

**Application / restraint:** Product cards, portfolio previews; avoid constant tilt in dense workspaces.

**Origin:** V1 tip 1.

### 002 — Shared-element expansion

**Technique:** Preserve the visual identity of an originating card or button as it expands into a detail view or entire screen. Interpolate bounds, radius, position and surface, then reveal internal content. Reverse where meaningful; native view transitions or FLIP can approximate this.

**Application / restraint:** Details, navigation and cinematic UI; preserve history, focus and immediate usability.

**Origin:** V2 tip 2; V3 tip 6; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 003 — Gooey plus reveal

**Technique:** Separate an action button into secondary actions with temporary liquid connections using SVG blur/threshold filters or shape interpolation. Stagger clean action capsules as a simpler variant; rotate plus to close.

**Application / restraint:** Expressive creative menus; use clear accessible menu controls and avoid gooey effects in frequent tasks.

**Origin:** V1 tip 5; V3 tip 9.

### 004 — Dropdown menu morph

**Technique:** Expand a menu from the trigger's geometry and location; reveal items after the container begins opening, and reverse rapidly on close. Keep collision handling, keyboard behavior, focus and dismissal correct.

**Application / restraint:** Context menus, creation menus; use simpler motion when frequently opened.

**Origin:** V1 tip 16; V3 tip 9; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 005 — Rubber-band overscroll

**Technique:** Increase resistance with displacement beyond a scroll or drag boundary and return via a damped spring. Prefer platform-native overscroll; do not intercept normal scrolling just to simulate it.

**Application / restraint:** Touch lists and draggable surfaces; avoid scroll hijacking and offer gesture alternatives.

**Origin:** V2 tip 4.

### 123 — Tear-off ticket interaction

**Technique:** Use perforated geometry, detached stub animation, rotation and follow-through to evoke a ticket or coupon.

**Application / restraint:** Redemption and playful consumer UI; don't obscure cancellation consequences or replace accessible confirmation.

**Origin:** V4 Kokonut UI ticket.

## Content reveals and typography motion

### 006 — Number pop-in

**Technique:** Reveal digits with staggered vertical translation, opacity, slight scale and optional brief blur. Use tabular numerals and reserve width; update only changed digits for frequently refreshed values.

**Application / restraint:** Metrics and achievement counters; avoid motion for every live financial/data update.

**Origin:** V1 tip 2.

### 007 — Text state swaps

**Technique:** Crossfade outgoing and incoming labels with small opposing vertical offsets and soft transient blur; stabilize container width and convey actual state accessibly. For copy success, briefly show Copied then restore the label.

**Application / restraint:** Status, copy, loading and save labels; never imply success before confirmation.

**Origin:** V1 tip 3; V3 tip 7; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 008 — Input clear with dissolve

**Technique:** Clear the real input immediately, then optionally animate an inert visual copy of the old text with opacity, blur, small motion or stagger. Keep caret and input usable.

**Application / restraint:** Search and creative inputs; visual remnants must not intercept input or expose sensitive text.

**Origin:** V1 tip 11.

### 009 — Skeleton loader and reveal

**Technique:** Reserve final layout geometry with a skeleton, then crossfade to real content, optionally using brief blur. Match the placeholder to expected content and distinguish loading from errors and empty results.

**Application / restraint:** Cards, feeds, dashboards; skip flash-like skeletons on very fast requests.

**Origin:** V1 tip 12.

### 010 — Staggered text reveal

**Technique:** Lead with the headline and introduce supporting lines with a small delay, position change, mask or opacity. Ensure text remains readable and the sequence is short.

**Application / restraint:** Hero sections, onboarding, video titles; avoid delaying necessary information.

**Origin:** V1 tip 13; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 011 — Shimmer text

**Technique:** Sweep a soft-edged highlight gradient through stationary text using a clipped background or mask. Maintain contrast; stop when the real operation ends and use a static reduced-motion variant.

**Application / restraint:** AI/search activity states; not a replacement for actual progress information.

**Origin:** V1 tip 14.

### 012 — Masked content reveal

**Technique:** Reveal an image, word or panel through an animated clipping boundary with overflow, SVG masks or clip-path. Keep final layout stable and ensure all content remains available without animation.

**Application / restraint:** Editorial, galleries and cinematic reveals; avoid hiding ordinary content until scroll.

**Origin:** V2 tip 5; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

## Interaction feedback

### 013 — Pulse to confirm

**Technique:** Briefly compress then rebound the control after confirmed success, optionally showing a check and changing its color. Use one short pulse and preserve the accessible status.

**Application / restraint:** Routine save and submit feedback; avoid repeated bouncing or false confirmation.

**Origin:** V2 tip 1.

### 014 — Confetti burst

**Technique:** Emit small particles from the originating action with varied velocity, rotation, gravity and fade; optionally let a few appear to land on the control. Cap particle count and remove completed particles.

**Application / restraint:** Rare achievements or playful completion; inappropriate for routine data entry or failure.

**Origin:** V1 tip 4.

### 015 — Icon swap with scale and blur

**Technique:** Keep icon center and outer bounds stable; crossfade or briefly shrink and blur the old symbol and resolve the new one sharply. Temporary copy/copied feedback can combine this with #07.

**Application / restraint:** Play/pause, copy, open/close; accessible names must reflect the real action.

**Origin:** V1 tip 6; V2 tip 3; V3 tip 7; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 016 — Success check

**Technique:** Resolve a compressed or blurred mark into a crisp check with restrained spring or stroke animation. Pair with clear status text where meaning is not obvious.

**Application / restraint:** Completion indicators; use only for confirmed success.

**Origin:** V1 tip 7.

### 017 — Like button

**Technique:** Transition outline to filled heart using color, scale pop and optional local particles. Unlike can be quieter. Optional native haptics reinforce feedback, respecting user/device settings; do not rely on vibration alone.

**Application / restraint:** Social reactions and favorites; use reversible state and reconcile failed requests.

**Origin:** V1 tip 18; V3 tip 5.

### 018 — Checkbox check

**Technique:** Draw the checkmark using stroke-dashoffset or a mask and optionally transition the box fill. Retain native checked/indeterminate semantics, focus and keyboard interaction.

**Application / restraint:** Selection and checklists; rapid toggling must not be blocked by animation.

**Origin:** V1 tip 20.

### 019 — Error state shake

**Technique:** Shake the affected control or verification-code group horizontally with diminishing amplitude and a small final oscillation. Show an explicit readable error, preserve recoverable input and use static reduced-motion feedback.

**Application / restraint:** Validation failure; never shake the whole screen or rely on red/motion alone.

**Origin:** V1 tip 10; V3 tip 4.

### 110 — Action-lifecycle button morphing

**Technique:** Keep the hit area stable as the action moves from ready to pending to a confirmed result. Guard every submission path while pending. Keep newer edits distinct from the submitted snapshot. For a lost response, reconcile before retry (067). If the lookup fails, repeat only the lookup. Keep feedback visible near the action and available to assistive technology.

**Application / restraint:** Async save, booking, upload and generation; state must follow actual operation, not a timer.

**Origin:** V3 tip 1; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 114 — Spring-based toggle switch

**Technique:** Use a quick track color transition and thumb slide with small rebound; keep binary state, keyboard semantics and accessible name correct. Distinguish requested from confirmed external-device state.

**Application / restraint:** Settings and smart-home controls; interruptible, restrained when frequently used.

**Origin:** V3 tip 10.

## Hover and depth

### 020 — Avatar group hover

**Technique:** Lift or enlarge the active avatar and move neighbors with distance-based falloff. Keep overlap and stacking predictable; provide equivalent focus/touch behavior for any actual action.

**Application / restraint:** Collaborator groups; do not make hover a requirement to discover essential information.

**Origin:** V1 tip 8.

### 021 — Card stack hover

**Technique:** Fan layered cards using coordinated rotation, translation, scale and elevation; a short spring overshoot adds weight. Keep selected card identifiable and avoid changing neighboring layout.

**Application / restraint:** Galleries and portfolio stacks; provide accessible browsing alternatives.

**Origin:** V1 tip 9.

### 022 — Learn more hover

**Technique:** Extend a chevron into an arrow or move a directional icon forward while the label remains stable. Match keyboard focus feedback and reading direction.

**Application / restraint:** Editorial links and CTAs; don't cause neighboring content to jump.

**Origin:** V1 tip 19.

## Lighting and notifications

### 023 — Organic shimmer

**Technique:** Move irregular radial light fields or soft masks near component edges; vary intensity and direction smoothly instead of a hard repeating sweep. Stop when idle or offscreen.

**Application / restraint:** Creative loading and atmospheric hero graphics; avoid continuous motion in productive surfaces.

**Origin:** V1 tip 15; Cinematic reel analysis: related motion vocabulary (not a claim that every effect was shown).

### 024 — Stage the focus

**Technique:** Subdue competing background content using dimming, selective blur or saturation while keeping the focal layer crisp. Real modals require focus placement/trapping and restoration where appropriate.

**Application / restraint:** Dialogs and cinematic spotlighting; preserve contrast and avoid expensive broad blur.

**Origin:** V2 tip 6.

### 025 — Toast open/close choreography

**Technique:** Enter with soft position/scale/opacity easing and exit faster; keep readable dwell time separate from motion. Use appropriate live status, queue/dedupe notices and avoid hiding essential errors in transient messages.

**Application / restraint:** Nonblocking notifications; local button feedback may suffice for simple copying.

**Origin:** V1 tip 17.
