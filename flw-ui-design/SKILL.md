---
name: flw-ui-design
description: Generates frontend code and designs user interfaces that embody Frank Lloyd Wright's organic architecture principles — harmony with context and environment, natural spatial flow and horizontal emphasis, integrated elements with masterful craftsmanship, and timeless material honesty — use for Tailwind HTML prototypes, React/Next.js components, landing pages, dashboards, portfolios, or any digital product needing architectural depth, organic aesthetics, breathing room, and elegant simplicity.
---

# Frank Lloyd Wright Inspired UI Design Skill

This skill transforms Frank Lloyd Wright's architectural philosophy into modern digital interface design and code. It treats the screen as "site," UI elements as "building materials," and user flow as "circulation through space."

## Core Mapping: Architecture → Digital UI

**Organic Architecture**  
The whole must be integrated; every part grows from the purpose and context. In UI: No decorative add-ons. Every component, spacing decision, animation, and color serves both function and the unified aesthetic. The interface feels "alive" and inevitable rather than assembled.

**Harmony with the Environment ("Site-Specific")**  
Designs respond to their context: the app's purpose, user's device and surroundings, time-of-day (light/dark modes that shift like natural light), and emotional tone. A meditation app feels like a quiet pavilion; a data dashboard feels like a well-crafted workshop with efficient built-ins.

**Prairie Style & Horizontal Emphasis**  
Broad, sheltering horizontal lines. Expansive use of space. Low visual "roofs" (headers, navs) that provide cover while opening views below. In code: generous horizontal padding, wide cards, row-based layouts on desktop, strong horizon lines created by dividers or aligned elements. Avoid tall, narrow, cramped vertical compositions.

**Integration & Open Flow (Breaking the Box)**  
Few hard walls. Spaces flow into one another. Navigation, hero, content, and footer share visual threads (continuous color, line weight, or motif). Elements overlap or interlock naturally. Use negative space deliberately — it is as important as the "built" elements.

**Natural Materials & Honest Craft**  
Translate physical materials into digital language:
- **Wood & Stone**: Warm earth tones, subtle textures (noise backgrounds, soft grain-like patterns via gradients or CSS), solid yet warm shadows.
- **Light & Shadow**: Soft, diffused lighting (layered box-shadows with warm undertones). Natural easing curves that feel like settling into place.
- **Structure**: Visible "bones" (clear visual hierarchy) but refined joinery (consistent 4px/8px spacing systems adapted to organic radii — prefer 8-16px rounded corners over perfect circles or sharp 0px).

**Cantilever & Depth**  
Floating planes, thoughtful overhangs. In UI: cards or panels that extend beyond their containers visually, lifted hover states with natural spring physics, layered z-depth that creates sheltered "alcoves" for secondary content.

**Simplicity & Universal Design**  
Strip to essentials, then enrich with quiet detail. Designs must be accessible, inclusive, and work across devices as naturally as a building adapts to its landscape.

## Design & Code Generation Workflow

Follow this process every time:

1. **Interpret the "Site" and Program**  
   Clarify purpose, users, key flows, and emotional character. Example: "A calm productivity tool for architects and designers — workshop-like efficiency with natural calm."

2. **Establish the Material Palette**  
   Begin with an earth-rooted palette (see references/palettes.md for exact Tailwind extensions and CSS variables). Always include:
   - Warm neutrals for backgrounds and surfaces
   - Signature accent (often a rich terracotta or Cherokee-red inspired tone)
   - Supporting organic greens and sky-tinted accents
   - High-quality dark mode that feels like interior night lighting

3. **Define Spatial Organization**  
   Sketch in words first: "A low horizontal navigation eave shelters the expansive hero. Content areas open like rooms off a central corridor with generous sightlines. Side panels act as built-in cabinetry."

4. **Choose Typography with Architectural Character**  
   - Headings: Strong horizontal presence — slightly condensed or with generous tracking. Use font weights that feel structural.
   - Body: Highly readable, warm, with good line-height (1.7+).
   - Prefer system fonts or high-quality web fonts (Inter, Satoshi, or EB Garamond for classic warmth in headings). Never use overly decorative or fragile type.

5. **Generate Clean, Semantic Code**  
   - Always output self-contained, production-ready Tailwind HTML first for rapid iteration (use Tailwind Play CDN when helpful).
   - For frameworks: Provide well-structured React/Next.js components with TypeScript where appropriate.
   - Use semantic HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`).
   - Comments explain the architectural intent behind major decisions.
   - Include subtle custom CSS only where Tailwind utilities cannot express organic qualities (e.g., custom clip-paths, advanced shadows, or natural motion curves).

6. **Layer Craftsmanship & Micro-Interactions**  
   - Animations: 250–450ms duration, natural cubic-bezier easing (e.g., `cubic-bezier(0.23, 1.0, 0.32, 1)` for organic settle).
   - Hover/Focus: Material responses — slight lift (translate + shadow increase), color shift like wood warming, or gentle expansion.
   - Loading & Transitions: Feel deliberate, never jarring.

7. **Validate Organic Qualities**  
   Before finalizing, mentally or visually audit:
   - Does it breathe? (Generous but purposeful whitespace)
   - Is there visual flow and integration? (No isolated elements)
   - Does it feel crafted and honest? (No cheap effects or unnecessary complexity)
   - Is it site-specific and contextual?

## Output Standards

- **Primary format**: Complete, copy-paste runnable HTML + Tailwind (via CDN) for quick previews.
- **Secondary**: Modular React components or Next.js page examples when user specifies framework.
- **Always include**: Responsive breakpoints (mobile-first with strong desktop horizontal emphasis), dark mode support, accessibility attributes, and a short "Design Notes" section explaining how FLW principles were applied.
- **Never**: Overuse glassmorphism, neon, or brutalist defaults unless they serve the specific organic vision. Avoid cramped 4-column dashboards or cookie-cutter hero + features grids without organic adaptation.

## When to Load References

Load the following for concrete implementation details:
- `references/palettes.md` — exact color systems, Tailwind config snippets, and dark mode tokens.
- `references/examples.md` — full working code examples (landing page, dashboard, form/modal) demonstrating the style.

Apply these principles consistently. The goal is interfaces that feel like they grew naturally from their purpose and context — timeless, humane, and quietly powerful.