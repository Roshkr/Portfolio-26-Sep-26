# Plan: Convert Portfolio to NEO Brutalism (Crayon Template) Layout

**Goal:** Restructure the portfolio (Home, About, all 6 case studies) to follow the NEO Brutalism layout from the portfoliofy Crayon template preview (https://portfoliofy.io/preview/creative-artsy), with consistent structure across every page including case studies.

**Constraint:** All spacing must follow the AGENTS.md strict spacing scale (space-1 through space-24). No arbitrary spacing values.

---

## Current State

- **Stack:** React 19, TypeScript 5.8, Vite 8, Tailwind CSS 4.3
- **Theme:** Retro-window NEO Brutalism (thick black borders, drop shadows, titlebars, WindowControls, hard geometry)
- **Pages:** HomePage, AboutPage, CaseStudyPage (generic), RoushaniCaseStudy, UmbrellaCaseStudy, Bridge2BusinessCaseStudy, DesignSystemProjectPage
- **Case studies (6):** roushani, umbrella, bridge2business, maxlence, naie, design-system-icons
- **Layout problem:** Each page/section has custom inline classes, inconsistent structure, no shared page shell. Case studies diverge significantly in hero, backbar, and section patterns.
- **Layout standard:** AGENTS.md defines `max-w-6xl` container, `px-4 sm:px-6 xl:px-8` gutters, `gap-6 md:gap-12` section separation, `py-12 md:py-16` section inset, `py-3` backbar, case-study hero inset rules.

---

## Target Layout (from Crayon template)

**Header:** Logo (left) + nav: Home, About, Case Study, Playground + social icons + Contact (right)

**Hero:** Large background images → bold text stack ("my name is / Made things / Sweat the details") → name + role + location → "Open to new work" → CTA button

**About:** "about me!" kicker → image/caption pairs → bio → more image/caption pairs

**Skills:** Skill name + emojis (e.g. "Interaction Design✨🎨") → "explore my work!" CTA

**Featured Works:** Section header → intro text → 4 project cards (image, project #, date, title, description, tags, "View project")

**Trust Logos:** "trusted by" → row of client logos

**Contact:** "Let's talk" → intro → profile image + name + role + availability → "drop a line" CTA opens the existing ContactModal through an app-provided handler (there is no `/contact` route).

**Footer:** Name + role + nav links + social icons + copyright + "Made with Portfoliofy"

---

## Decisions

1. **Replace retro-window theme** with Crayon template's cleaner NEO Brutalism. Keep black/drop-shadow aesthetic but drop titlebars/WindowControls/retro-grid. Rationale: user explicitly asked to match the preview layout; consistency across pages requires a single visual system.

2. **Preserve all existing content** (text, images, videos, data in portfolioData.ts). Only structure/layout changes.

3. **All 6 case studies in scope** (roushani, umbrella, bridge2business, maxlence, naie, design-system-icons). Each must use the same standardized page shell.

4. **Add "Playground" nav item** (present in Crayon template, absent in current portfolio). Route to `/playground` — if no page exists, create a minimal placeholder.

5. **AGENTS.md spacing rules apply strictly** to all new/modified components.

---

## Affected Files

### New components to create

| File | Purpose |
|------|---------|
| `src/components/Layout.tsx` | Shared page shell: Header + main + Footer wrapper |
| `src/components/NeoHeader.tsx` | Crayon-style header: logo, nav, socials, contact |
| `src/components/NeoHero.tsx` | Home hero: bg images, bold text stack, name/role/location, CTA |
| `src/components/NeoAboutSection.tsx` | About section: kicker, image/caption pairs, bio |
| `src/components/NeoSkillsSection.tsx` | Skills: name + emojis, "explore my work!" CTA |
| `src/components/NeoFeaturedWorks.tsx` | Featured works grid: project cards |
| `src/components/NeoTrustLogos.tsx` | Client logos row |
| `src/components/NeoContactSection.tsx` | Contact: profile, name, role, CTA opens the existing ContactModal |
| `src/components/NeoFooter.tsx` | Footer: name, role, nav, socials, copyright |
| `src/components/CaseStudyShell.tsx` | Standardized case study page wrapper: backbar + hero + content sections |

### Files to modify

| File | Change |
|------|--------|
| `src/App.tsx` | Keep the shared Layout at the app level; pass the existing contact-modal handler to HomePage; add playground route if needed |
| `src/pages/HomePage.tsx` | Replace with NeoHero + NeoAboutSection + NeoSkillsSection + NeoFeaturedWorks + NeoTrustLogos + NeoContactSection; pass the contact handler to NeoContactSection |
| `src/pages/AboutPage.tsx` | Use NeoAboutSection and related About content; App.tsx owns the app-level Layout, so do not wrap AboutPage in another Layout |
| `src/pages/CaseStudyPage.tsx` | Use CaseStudyShell; standardize hero/backbar/sections |
| `src/pages/RoushaniCaseStudy.tsx` | Restructure into CaseStudyShell sections |
| `src/pages/UmbrellaCaseStudy.tsx` | Restructure into CaseStudyShell sections |
| `src/pages/Bridge2BusinessCaseStudy.tsx` | Restructure into CaseStudyShell sections |
| `src/pages/DesignSystemProjectPage.tsx` | Restructure into CaseStudyShell sections |
| `src/index.css` | Remove retro-window overrides; add NEO Brutalism token styles for new layout |
| `src/data/portfolioData.ts` | No content change (preserve all data) |

---

## Case Study Standardization (all 6 routes)

Every case study page must follow this order:

1. `case-study-backbar` — `py-3`, Back button + status/tag pill (left/right)
2. `case-study-hero` — category chip, H1 title, subtitle, meta grid (role/team/timeline/focus), hero media
3. Overview section
4. Before/After section
5. Process / design sections (per-case-study content)
6. Impact / metrics section
7. Learnings & Next Steps
8. Final screens gallery
9. Next Project teaser (if nextStudy exists)

Spacing per AGENTS.md:
- Backbar: `py-3`
- Gap between backbar and hero: `mt-4` (or shared `.case-study-backbar + .case-study-hero` rule)
- Hero inset: `pt-12 pb-12` mobile, `md:pt-16 md:pb-16` desktop
- Sections: `py-12 md:py-16`, separated by `gap-6 md:gap-12`
- Container: `max-w-6xl mx-auto px-4 sm:px-6 xl:px-8`

---

## Validation Steps

1. Run `npm run lint` (`tsc --noEmit`) — must pass with no type errors
2. Run `npm run build` — Vite build + SEO page generation must succeed
3. Verify all 9 routes render: home, about, playground, case-studies/roushani, case-studies/umbrella, case-studies/bridge2business, case-studies/maxlence, case-studies/naie, case-studies/design-system-icons
4. Verify spacing classes only use values from AGENTS.md table (space-1, 2, 3, 4, 6, 8, 12, 16, 24)
5. Verify header/footer/content all align within `max-w-6xl` shell with `px-4 sm:px-6 xl:px-8` gutters
6. Verify mobile hero uses `pt-24 pb-12` (not `min-h-screen`/`h-screen`/`100vh`) per AGENTS.md

---

## Risks

- Removing retro-window CSS overrides from `index.css` may break existing visuals if new components don't fully replace them. Mitigation: incrementally replace per-page, keep CSS overrides until all pages migrated.
- The `roushani-case-study` has custom sticky/reveal sections that are tightly coupled to its layout. Mitigation: preserve animation behavior, restructure only the shell/classes.
- `design-system-icons` has empty data fields (no hero image, screens, etc.). Mitigation: handle gracefully in standardized shell with placeholder states.

---

## Out of Scope

- Changing portfolio data/content (text, images, videos)
- Adding new case studies beyond the existing 6
- Backend/API changes
- Deployment/CI changes
