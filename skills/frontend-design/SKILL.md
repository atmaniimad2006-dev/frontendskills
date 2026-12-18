---
name: frontend-design
description: Create distinctive, production-grade frontend interfaces, landing pages, and web applications with high design quality. Use when building web components, landing pages, or UI layouts and you want bold, memorable craft instead of generic templates.
---

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic, cookie-cutter aesthetics. Implement real working code with exceptional attention to aesthetic details and creative choices.

The user provides frontend requirements: a component, landing page, application, or interface to build. They may include context about the purpose, audience, or constraints.

## Design Thinking

Before coding, understand the context and commit to a BOLD aesthetic direction:
- **Purpose**: What problem does this interface solve? Who uses it, and what primary action should visitors take?
- **Tone**: Pick a clear direction: brutally minimal, maximalist, retro-futuristic, organic/natural, luxury/refined, playful, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, etc. Use these for inspiration and design one true to the chosen direction.
- **Constraints**: Framework, performance, accessibility, and responsive viewport targets.
- **Differentiation**: What makes this UNFORGETTABLE? What is the one visual or interactive detail someone will remember?

**CRITICAL**: Choose a clear conceptual direction and execute it with precision. Bold maximalism and refined minimalism both work — the key is intentionality, not intensity.

Then implement working code (HTML/CSS/JS, Astro, React, Vue, etc.) that is:
- Production-grade and functional
- Visually striking and memorable
- Cohesive with a clear aesthetic point-of-view
- Meticulously refined in every detail

## Frontend Aesthetics Guidelines

Focus on:
- **Typography**: Choose fonts that are distinctive and expressive. Avoid generic defaults like Arial, Roboto, and Inter; pair a characterful display font with a clean, legible body font.
- **Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.
- **Motion**: Use animations for purposeful effects and micro-interactions. Prioritize CSS-only solutions for static HTML, or the Motion library for React when available. Focus on high-impact moments: a well-orchestrated page load with staggered reveals (`animation-delay`) creates more delight than scattered micro-interactions. Respect `prefers-reduced-motion`.
- **Spatial Composition**: Unexpected layouts. Asymmetry. Overlap. Diagonal flow. Grid-breaking elements. Generous negative space OR controlled density.
- **Backgrounds & Visual Details**: Create atmosphere and depth rather than defaulting to flat solid colors everywhere. Add contextual effects and textures that match the overall aesthetic (e.g., gradient meshes, subtle grid lines, noise/grain overlays, geometric patterns, layered transparencies, dramatic shadows, decorative borders).

NEVER default to generic templates like overused font families (Inter, Roboto, Arial, system fonts), cliched purple-on-white gradients, or predictable cookie-cutter card grids that lack context-specific character.

Interpret creatively and make unexpected choices that feel genuinely designed for the context. Vary between light and dark themes, fonts, and layouts. NEVER converge on the exact same look across builds.

**IMPORTANT**: Match implementation complexity to the aesthetic vision. Maximalist designs need rich motion and visual layering; minimalist designs need restraint, precision, and careful attention to spacing, typography, and subtle details.

## Scroll-Driven Website Design Guidelines (Optional for Kinetic Editorial Sites)

When building a scroll-driven animated landing page, follow these guidelines:

### Typography as Design
- Hero headings: **6rem minimum** on desktop, tight line-height (`0.9–1.0`), heavy weight (`700–800`)
- Section headings: **3rem minimum**, confident weight (`600–700`)
- Horizontal marquee text: **10–15vw**, uppercase, letterspaced
- Section labels: small (`0.7rem`), uppercase, letterspaced (`0.15em+`), muted color — like `"001 / Features"`
- Text hierarchy replaces card containers. Size, weight, and color create the structure.

### No Cards, No Boxes (Editorial Scroll Mode)
- Avoid glassmorphism cards, frosted glass, or repetitive rounded boxes around text on editorial scroll-driven sites.
- Text sits directly on the background — clean, confident, editorial.
- Ensure strong contrast and legibility across every section and background visual.
- Let generous section padding and typographic scale create structure instead of nested boxes.

### Color Zones
- Background color shifts cleanly between sections (light -> dark -> accent -> light).
- Define color zones in CSS variables: `--bg-light`, `--bg-dark`, `--bg-accent`.
- Text color inverts cleanly: `--text-on-light`, `--text-on-dark`.

### Layout Variety
Every multi-section page benefits from at least 3 different layout patterns:
1. **Centered** — hero sections, CTAs
2. **Left-aligned** — highlights with supporting visual on the right
3. **Right-aligned** — alternate highlights
4. **Full-width** — horizontal marquee text, key metrics rows
5. **Split** — text on one side, supporting visual on the other

Avoid repeating the exact same layout for consecutive sections.

### Animation Choreography
- Vary entrance animations across sections (`fade-up`, `slide-left`, `slide-right`, `scale-up`, `clip-path` reveal).
- Elements within a section enter with staggered delays (`0.08–0.12s` between items): label -> heading -> body text -> CTA.
- Honor `prefers-reduced-motion: reduce` for accessibility.

### Stats & Numbers
- Display key metrics at **4rem+** font size.
- Animate counters cleanly on scroll (or render static tabular numerals when reduced motion is active).
- Pair units (`x`, `M`, `%`, etc.) at a smaller scale and labels in small uppercase muted text below.
