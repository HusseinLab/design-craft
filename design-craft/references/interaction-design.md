# Interaction Design

Canonical technique entries. Implementation guidance and numeric examples are synthesized starting points, not measured original keyframes. See [sources.md](sources.md) for provenance.

## UX psychology and performance

### 026 — Motion proportional to interaction frequency

**Technique:** Make constant actions nearly instant, frequent interactions brief, occasional transitions purposeful and rare moments more expressive. Don't force users to wait for decorative motion.

**Application / restraint:** All interactive interfaces; a cinematic video has different pacing from a repeated task.

**Origin:** V2 tip frequency principle.

### 027 — Fitts's Law

**Technique:** Larger and nearer targets are generally easier to acquire. Provide sufficient hit areas, group controls near related content and use appropriately prominent marketing CTAs without enlarging all buttons.

**Application / restraint:** Touch, toolbar and primary action design; consider motor accessibility and keyboard pathways.

**Origin:** V2 tip 7; V5 tip 20.

### 028 — Hick's Law

**Technique:** Decision time can rise with choice complexity; prioritize, group and disclose options in context. Preserve access to important functionality and account for familiar choices and expert users.

**Application / restraint:** Menus, onboarding, settings; not a justification for hiding necessary features.

**Origin:** V2 tip 8.

### 029 — Doherty threshold

**Technique:** Keep feedback prompt enough to maintain interaction rhythm; approximately 400 ms is a historical heuristic, not a hard threshold. Use optimistic updates only for low-risk reversible actions with reconciliation; acknowledge consequential requests without claiming success.

**Application / restraint:** Async interactions and responsive interfaces; actual performance measurement supersedes arbitrary timing.

**Origin:** V2 tip 9.

## Interaction design

### 060 — Affordances and signifiers

**Technique:** Make available actions recognizable by placement, form, labels and feedback. Prefer outcome-specific labels such as Pay $48 or Review registration rather than ambiguous Submit; match the real next step.

**Application / restraint:** Controls and navigation; don't rely on unfamiliar icons without labels.

**Origin:** V5 tip 14; R2 research/synthesis: NNG usability heuristics.

### 061 — Progressive disclosure

**Technique:** Present essentials first and disclose specialized options when needed, keeping common actions discoverable.

**Application / restraint:** Settings and forms; don't hide necessary controls merely for visual minimalism.

**Origin:** R2 research/synthesis: NNG usability heuristics.

### 062 — Recognition over recall

**Technique:** Keep relevant labels, recent items, choices and contextual details visible so users need not memorize information.

**Application / restraint:** Menus and workflows; avoid duplicating sensitive information unnecessarily.

**Origin:** R2 research/synthesis: NNG usability heuristics.

### 063 — Familiar mental models

**Technique:** Use conventional task language and interaction patterns unless an alternative offers clear benefit.

**Application / restraint:** All products; test unusual metaphors with intended users.

**Origin:** R2 research/synthesis: NNG usability heuristics.

### 064 — Visibility of system status

**Technique:** Show truthful pending, saving, done, offline, failure or confirmation states; distinguish request from result.

**Application / restraint:** Async applications; don't fabricate progress or success.

**Origin:** R2 research/synthesis: NNG usability heuristics.

### 065 — Error prevention

**Technique:** Prevent predictable mistakes with appropriate validation, constraints, duplicate protection and spatial/visual separation of destructive actions from routine Save. Use risk-appropriate confirmation or undo.

**Application / restraint:** Consequential actions; do not weaken authorization or burden harmless actions.

**Origin:** V5 tip 5; R2 research/synthesis: NNG usability heuristics.

### 066 — Reversibility and undo

**Technique:** Make ordinary actions reversible when supported; communicate undo availability and expiry accurately.

**Application / restraint:** Editing and low-risk actions; don't promise undo if not actually implemented.

**Origin:** R2 research/synthesis: NNG usability heuristics.

### 067 — Constructive error recovery

**Technique:** Retain input. After a definite rejection, explain how to correct or retry. A missing response can follow a successful write. Check authoritative status using the existing operation identity or a trustworthy readback. If still uncertain, explain what is unknown and let the user check again without repeating the write. Never infer success from elapsed time.

**Application / restraint:** Forms and integrations; avoid exposing internal secrets or raw stack traces.

**Origin:** R2 research/synthesis: NNG usability heuristics.

### 068 — Novice and expert pathways

**Technique:** Offer discoverable controls plus efficient keyboard shortcuts, bulk actions or advanced tools for experienced users.

**Application / restraint:** Professional tools; maintain equivalent access and clear shortcut guidance.

**Origin:** R2 research/synthesis: NNG usability heuristics.

### 069 — Contextual help

**Technique:** Provide concise explanations near relevant decisions instead of forcing a manual lookup.

**Application / restraint:** Complex forms and settings; don't use tooltips as the only source of essential instructions.

**Origin:** R2 research/synthesis: NNG usability heuristics.

### 111 — Hold-to-confirm progress

**Technique:** Show hold progress. Reaching the threshold arms the action. Commit once on deliberate release over the target. Allow cancellation by releasing early, moving away, losing focus or pointer cancellation. Provide an equivalent untimed keyboard and tap confirmation. Test a starting hold of 0.8–1.5 s if appropriate.

**Application / restraint:** Selected consequential actions; never substitute gesture for authorization or review.

**Origin:** V3 tip 2.

### 112 — Slide-to-confirm gesture

**Technique:** Drag a handle along a progress track. Indicate when the target is reached and confirm once on release within it. Allow dragging back to cancel. Reset on cancellation or incomplete release and prevent duplicate activation. Provide equivalent tap and keyboard confirmation.

**Application / restraint:** Selected mobile or physical-device flows; never make drag the only essential pathway.

**Origin:** V3 tip 3.

### 113 — Disabled-state explanation

**Technique:** Place a visible reason and required next step near an unavailable action; remove it when the prerequisite is met. Keep disabled semantics accurate and avoid hover-only explanations.

**Application / restraint:** Booking, forms and settings; do not expose protected conditions unnecessarily.

**Origin:** V3 tip 8.

### 124 — Physical-object interaction metaphors

**Technique:** Use a recognizable object (pull-cord lamp, dial, container) and coherent environmental feedback to express an action.

**Application / restraint:** Creative products; conventional controls usually win for frequent essential tasks, provide accessible alternative.

**Origin:** V4 Kokonut UI lamp.

## Website and application patterns

### 090 — Focused hero composition

**Technique:** Communicate purpose, main message, supporting context and one clear prominent CTA, with subject-driven art direction.

**Application / restraint:** Landing pages; scale the marketing CTA appropriately rather than making every button large.

**Origin:** V5 tip 20; R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 091 — Editorial section rhythm

**Technique:** Alternate dense and spacious compositions, different alignments or media while preserving visual tokens and narrative flow.

**Application / restraint:** Websites and long-form pages; avoid repetitive generic cards and feature grids.

**Origin:** R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 092 — Scroll-linked storytelling

**Technique:** Tie selective transforms to scrolling where it helps explain a story; preserve natural scrolling and accessible content without effects.

**Application / restraint:** Editorial and portfolio sites; avoid scroll hijack and forced animation gates.

**Origin:** R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 093 — Meaningful empty states

**Technique:** Distinguish first use, empty search, permission/unavailable data and errors. Explain the actual situation and give a next action such as Create, Clear filters or Retry when appropriate.

**Application / restraint:** Lists and dashboards; a completed list may need no CTA.

**Origin:** V5 tip 19; R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 094 — Purposeful loading states

**Technique:** Choose skeleton, indeterminate status or determinate progress based on actual known information. Keep space reserved and handle failures.

**Application / restraint:** Async UI; don't fabricate percentages or unnecessarily block usable content.

**Origin:** R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 095 — Form design and validation

**Technique:** Use persistent associated labels, logical grouping, helpful examples, field-level errors and preserved input. Placeholders supplement labels, not replace them.

**Application / restraint:** Data entry, registration and checkout; accessible names and error associations are essential.

**Origin:** V5 tip 11; R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 096 — Review-before-submit

**Technique:** Show consequential data and effects before final commitment, allowing targeted corrections without repeating the workflow.

**Application / restraint:** Payments, sensitive submissions and irreversible operations; avoid adding review pages to every low-risk action.

**Origin:** R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 097 — Master-detail layout

**Technique:** Keep collection and selected detail together when space permits; adapt to sequential views on smaller screens and retain selected item.

**Application / restraint:** Databases and inboxes; preserve focus and navigation context.

**Origin:** R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 098 — Efficient data tables

**Technique:** Choose meaningful columns, density, sorting/filtering and selection. Right-align comparable numeric amounts, use consistent units/precision and tabular digits; identifiers are not quantities. Use decimal alignment if necessary.

**Application / restraint:** Reports and admin apps; preserve headers, keyboard accessibility and clear empty/error states.

**Origin:** V5 tip 17; R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.

### 099 — Context-preserving navigation

**Technique:** Retain relevant filters, selection, scroll position and unsaved work across related views when safe.

**Application / restraint:** Workspaces and search; handle stale or invalid state intentionally.

**Origin:** R2 research/synthesis: GOV.UK, Carbon, NNG, MDN.
