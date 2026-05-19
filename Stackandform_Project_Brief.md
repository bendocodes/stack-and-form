# Stack&form inc — Project Brief
**Prepared for:** Claude (or any collaborator)  
**Company:** Stack&form inc  
**Location:** Ontario, Canada  
**Status:** Registered ✅ — fresh sole proprietorship, day one.  
**Owner:** bendo  
**Date:** May 2026  

---

## 1. What This Company Does

Two revenue streams, one brand:

1. **Website Sales** — Custom-built websites (landing pages, portfolios, e-commerce). Built to convert. Fast delivery.
2. **3D Print Sales** — Functional and aesthetic 3D-printed objects. Brand merch, desk organizers, prototypes, custom logo plaques. Multi-color capable via Bambu Lab P1S + AMS.

The pitch: *Digital craft and physical form. From screen to shelf.*

---

## 2. Brand Identity

### Name Rationale
**Stack** = tech stack, layers, digital architecture, 3D print layers  
**Form** = physical shape, the end object, convergence into something real  
**&** = the bridge between digital and physical  

### Vibe / Aesthetic
- **Clean tech.** Not corporate-boring, not overdesigned.
- Dark mode, modern, precise.
- Reference points: Vercel (clean engineering), Bambu Lab (tech-meets-making), Nothing (minimal dark hardware aesthetic).

### Color System
| Role | Hex | Usage |
|------|-----|-------|
| Deep space black | `#040810` | Page background |
| Elevated surface | `#0a1628` | Cards, nav, raised elements |
| Electric cyan | `#00f0ff` | Primary accent, CTAs, logo highlight |
| Cyan dim | `#007a8a` | Secondary accent, borders |
| Soft white | `#e0e4e8` | Primary text |
| Muted gray | `#6e7a88` | Secondary text, captions |

### Typography
- Font family: `Inter` or system sans stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif`)
- Headings: Light weight (300), wide letter-spacing (8–14px), uppercase
- Body: Regular (400), comfortable line-height (1.6–1.8)
- No serif fonts. No decorative type.

---

## 3. Logo Spec

### Concept
Isometric stacked layers converging into a single crystalline form:
- **Bottom layer** — widest, dark, represents foundation
- **Middle layer** — medium, slightly raised
- **Top layer** — smallest, glows electric cyan (the "form" emerging)
- **Floating fragments** — tiny detached cubes near the stack, hinting at 3D print deposition (material being laid down)

### Existing Asset
A finalized SVG logo already exists:
- **File:** `stackandform_logo.svg`
- **Size:** 800×800 viewBox, scales to any dimension
- **Style:** Inline SVG with gradients, glow filter, geometric isometric construction
- **Colors:** Deep black background, monochrome stack with cyan top layer and accents
- **Floating animation-ready** — the mark is built from discrete polygons, perfect for subtle float/rotate effects

### Logo Usage Rules
- Always on dark backgrounds. Never on white.
- The cyan top layer should glow when possible (CSS `filter: drop-shadow` or SVG glow filter).
- Minimum clear space: equivalent to the "&" character width on all sides.
- Do not distort, rotate 3D, or add effects beyond subtle glow.

---

## 4. Website — MVP Requirements

### Goal
Single-page landing site that looks like a $50k agency built it, but ships as one lean HTML file. Must work when opened locally (double-click).

### Sections

#### 1. Navigation (fixed)
- Left: "STACK&FORM" wordmark (light + cyan ampersand)
- Right: links to Services, Work, Contact
- Backdrop blur, 1px border-bottom in subtle cyan

#### 2. Hero (full viewport)
- Centered logo (240px, subtle float animation)
- "STACK&FORM" — massive, wide-tracked, light weight
- Tagline: "Websites · 3D Prints · Ontario, Canada"
- 1px cyan divider line
- 2-sentence pitch about digital craft + physical form
- CTA button: "Start a Project" — bordered, fills cyan on hover

#### 3. Services (two cards)
| Website Sales | 3D Print Sales |
|---------------|----------------|
| Desktop icon (SVG line art) | 3D cube / print layer icon |
| "Custom sites built to convert. E-commerce, landing pages, portfolios. Fast delivery." | "Multi-color prints via Bambu Lab AMS. Functional prototypes, brand merch, desk objects." |
| Feature list: Responsive, E-commerce, SEO, Fast Deploy | Feature list: Multi-Color AMS, Prototyping, Custom Brand Items, Canada Shipping |

- Cards: dark raised surface, thin cyan top-border on hover
- Grid: 2 columns desktop, stack on mobile

#### 4. Portfolio / Proof (2×2 grid)
- Four placeholder cards
- Each card: dark background, subtle geometric CSS pattern, project name, category tag
- Projects listed (placeholders for now):
  1. E-commerce Platform — Website
  2. Brand Logo Plaque — 3D Print
  3. SaaS Landing Page — Website
  4. Custom Desk Organizers — 3D Print
- Cards are clickable-looking but can be dead links for MVP

#### 5. Contact
- Heading: "Let's Build Something"
- Subtext: "Tell me what you need — a site, a print, or both. I'll reply within 24 hours."
- Email: `hello@stackandform.ca` (styled link)
- Optional: simple form (name, email, project type dropdown, message) — if no backend, use `mailto:` or note "form submission coming soon"

#### 6. Footer
- "Stack&form inc — Ontario, Canada © 2026"
- Minimal. One line.

### Technical Specs
- **Format:** Single `.html` file
- **CSS:** All inline in `<style>`
- **SVG:** All inline (no external files)
- **JS:** None unless absolutely necessary
- **Frameworks:** None
- **Dependencies:** None
- **File size:** Under 30KB total
- **Responsive:** Must work on mobile without breaking
- **Performance:** No heavy animations. Subtle hover states only.

### Responsive Breakpoints
- **Desktop:** Full layout, 2-column grids, large type
- **Tablet:** Slightly reduced spacing, maintained grids
- **Mobile:** Single column, stacked cards, reduced letter-spacing, hamburger or simple stacked nav

---

## 5. Existing Assets in Workspace

| File | Description |
|------|-------------|
| `stackandform_logo.svg` | Final logo mark — 800×800, isometric stack, cyan glow |
| `stackandform_website.html` | v1 landing page prototype (can be used as reference or discarded) |
| `BENDO_Logo_Plaque_v*.svg` | Previous 3D print logo work (shows owner's design taste — cinematic, multi-layer, bold) |

---

## 6. Claude Prompt (Ready to Paste)

Use this prompt verbatim to generate the production landing page:

```
Build a single-file, production-ready landing page for Stack&form inc — a new Ontario, Canada company selling two things: (1) custom websites and (2) 3D-printed products. This is an MVP. Ship fast, look premium.

BRAND & VIBE
- Dark mode, modern tech. Think Vercel meets Bambu Lab.
- Primary: #040810 (deep space black)
- Accent: #00f0ff (electric cyan)
- Text: #e0e4e8 (soft white), #6e7a88 (muted)
- Typography: Inter or system sans. Light weights. Wide tracking on headings.

THE LOGO IDEA (SVG, inline in the page)
- Abstract isometric mark: three stacked diamond/layer shapes getting smaller toward the top, suggesting "stack" (layers) and "form" (convergence into shape)
- Top layer glows cyan. Floating fragments nearby hint at 3D print deposition.
- Keep it under 3KB of SVG paths.

SECTIONS (scroll, single page)

1. Hero — Full viewport. Logo centered, name "STACK&FORM" in wide-tracked light weight, tagline "Websites · 3D Prints · Ontario, Canada", short pitch (2 sentences max), one CTA button: "Get a Quote".

2. What We Do — Two cards side-by-side (stack on mobile):
   - Website Sales: "Custom sites built to convert. E-commerce, landing pages, portfolios. Fast delivery."
   - 3D Print Sales: "Multi-color prints via Bambu Lab AMS. Functional prototypes, brand merch, desk objects."
   Each card has a thin cyan top border on hover. Clean icon (SVG line art) per card.

3. Work / Proof — A 2×2 grid of project placeholders. Each is a dark card with subtle geometric pattern (CSS or tiny SVG), project name, and category tag ("Website" or "3D Print"). These are placeholders — real projects get swapped in later.

4. Contact — Simple. Email + a short form (name, email, project type dropdown: Website / 3D Print / Both, message). Submit button. No backend needed — just mailto: or a note saying "Form submission coming soon" if you can't wire it.

5. Footer — "Stack&form inc — Ontario, Canada © 2026". Minimal.

TECH REQUIREMENTS
- Single .html file. All CSS in <style>. All SVG inline.
- No external frameworks. No JS unless essential.
- Responsive: works on mobile without breaking.
- File size: lean. Under 30KB total.

MVP CONSTRAINTS
- No animations that break mobile performance.
- No external image dependencies.
- No CMS, no backend, no API calls.
- Everything must work when opened locally in a browser (double-click the HTML file).

OUTPUT
- Give me the complete .html file content inside a markdown code block.
- Also give me a one-sentence summary of what you built so I can tweet it.
```

---

## 7. Notes for the Builder

- **Owner taste:** Likes bold, dimensional, tactile design. The BENDO plaque iterations (v2→v5) show he cares about how things *look* and isn't afraid to iterate. He also values clean, self-contained deliverables (asked for PDF exports before, now wants single-file HTML).
- **Tone:** The site should feel confident but not arrogant. Like a skilled craftsperson showing their workshop, not a VC-backed startup pitching for funding.
- **Future features (not MVP):** Real portfolio images, e-commerce integration for print sales, blog/content section, client testimonials, automated quote form.

---

*End of brief. Build something sharp.* 🔥
