---
name: validate-ux-design
description: "Use to validate wireframes, mockups, screens or user flows for accessibility, responsiveness, usability and specified brand rules."
---

# UX and design validation

## Inputs and boundaries
- Collect designs/screens, user journeys, target devices, supported browsers, brand tokens and product requirements when available. Do not fabricate missing assets or guidelines; clearly mark checks **not verified** without them.
- Use available images, design files or running product. Inspect states: default, loading, empty, success, validation and error, keyboard focus, and mobile layouts.

## Checks
1. Map core task flows and identify dead ends, ambiguous calls to action, excessive steps and missing feedback.
2. Accessibility: semantic structure, sensible heading order, accessible names and labels, focus visibility and order, keyboard-only paths, touch targets, alternative text, reduced motion, form error announcements, and contrast. Evaluate applicable WCAG 2.2 AA success criteria; contrast minimum 4.5:1 for typical text, 3:1 for large text and UI visual boundaries where applicable. Do not claim formal WCAG compliance without evidence.
3. Responsiveness: check narrow mobile (~320px), typical mobile (~375px), tablet (~768px), desktop (~1280px), large displays, zoom/reflow and orientation, wherever preview tooling allows. Sizes are test suggestions, not universal requirements.
4. Brand consistency: compare actual colors, type styles, spacing, iconography, voice and components with *supplied* tokens/design system. If none, call out consistency observations, not brand violations.
5. Usability: clear hierarchy, readable content, discoverability, error recovery, empty states, localization, latency feedback, privacy-friendly defaults.

## Output
Create a UX review with scope, surfaces examined, test setup, findings table (ID, screen, severity, observed evidence, criterion/requirement, actionable fix), pass/needs-work/not-tested per category, and a prioritized fix list. Reference screenshots or design element identifiers when possible. Separate observed violations from hypotheses. Do not modify designs without permission; for approved edits state before/after and re-check.
