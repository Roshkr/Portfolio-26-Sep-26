---
name: design-system
description: Creates implementation-ready design-system guidance for Roushan Kumar's public portfolio and case studies. Use when creating or updating UI rules, component specifications, or design-system documentation.
---

<!-- TYPEUI_SH_MANAGED_START -->

# Roushan Kumar Portfolio

## Mission
Deliver implementation-ready design-system guidance for Roushan Kumar's public portfolio and its project case studies.

## Brand
- Product/brand: Roushan Kumar Portfolio
- URL: https://www.roushan.in/
- Audience: portfolio visitors, prospective employers, clients, and collaborators
- Product surface: public-facing responsive portfolio website with Home, About, six project case studies, and a contact modal

## Style Foundations
- Visual style: structured, accessible, implementation-first
- Main font style: `font.family.primary=Inter`, `font.family.stack=Inter, Inter Fallback`, `font.size.base=16px`, `font.weight.base=400`, `font.lineHeight.base=24px`
- Typography scale: `font.size.xs=14px`, `font.size.sm=16px`, `font.size.md=18px`, `font.size.lg=30px`, `font.size.xl=36px`, `font.size.2xl=48px`, `font.size.3xl=60px`, `font.size.4xl=72px`
- Color palette: `color.text.primary=#191510`, `color.text.secondary=#37332e`, `color.text.muted=#5a5650`, `color.text.inverse=#fdfdfb`, `color.border.muted=#ffffff`, `color.surface.base=#fdfdfb`, `color.surface.muted=#eef0f3`, `color.surface.inverse=#15130d`, `color.surface.raised=#f7c948`, `color.surface.strong=#ff4d8d`
- WCAG AA-safe text pairings: `color.text.primary` on `color.surface.base` (17.84:1), `color.surface.muted` (15.91:1), `color.surface.raised` (11.59:1), or `color.surface.strong` (5.79:1); `color.text.inverse` on `color.surface.inverse` (18.23:1).
- Spacing scale: `space.1=4px`, `space.2=8px`, `space.3=12px`, `space.4=16px`, `space.5=16px`, `space.6=24px`, `space.7=24px`, `space.8=32px`
- Radius/shadow/motion tokens: `radius.xs=4px` | `shadow.1=rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(25, 21, 16, 0.25) 1.5px 1.5px 0px 0px` | `motion.duration.instant=150ms`, `motion.duration.fast=200ms`

## Accessibility
- Target: WCAG 2.2 AA
- Keyboard-first interactions required.
- Focus-visible rules required.
- Contrast constraints required.

## Writing Tone
concise, confident, implementation-focused

## Rules: Do
- Use semantic tokens, not raw hex values in component guidance.
- Every component must define required states: default, hover, focus-visible, active, disabled, loading, error.
- Responsive behavior and edge-case handling should be specified for every component family.
- Accessibility acceptance criteria must be testable in implementation.

## Rules: Don't
- Do not allow low-contrast text or hidden focus indicators.
- Do not introduce one-off spacing or typography exceptions.
- Do not use ambiguous labels or non-descriptive actions.

## Guideline Authoring Workflow
1. Restate design intent in one sentence.
2. Define foundations and tokens.
3. Define component anatomy, variants, and interactions.
4. Add accessibility acceptance criteria.
5. Add anti-patterns and migration notes.
6. End with QA checklist.

## Required Output Structure
- Context and goals
- Design tokens and foundations
- Component-level rules (anatomy, variants, states, responsive behavior)
- Accessibility requirements and testable acceptance criteria
- Content and tone standards with examples
- Anti-patterns and prohibited implementations
- QA checklist

## Component Rule Expectations
- Include keyboard, pointer, and touch behavior.
- Include spacing and typography token requirements.
- Include long-content, overflow, and empty-state handling.

## Quality Gates
- Every non-negotiable rule must use "must".
- Every recommendation should use "should".
- Every accessibility rule must be testable in implementation.
- Prefer system consistency over local visual exceptions.

<!-- TYPEUI_SH_MANAGED_END -->
