# FLW-Inspired Color Palettes & Material Tokens

These palettes translate Frank Lloyd Wright's material sensibility (brick, wood, stone, light, and landscape) into digital interfaces. They prioritize warmth, depth, and natural harmony over pure vibrancy.

## Primary Earth Palette (Recommended Starting Point)

Use these as Tailwind `extend.colors` or CSS custom properties.

```css
:root {
  /* Warm plaster & paper surfaces */
  --flw-bg: #F8F4E8;
  --flw-surface: #F0E9D9;
  --flw-surface-2: #E8DFCC;

  /* Stone & concrete neutrals */
  --flw-stone: #8C8577;
  --flw-stone-dark: #5C564D;

  /* Signature Cherokee-red inspired accent (FLW's favorite brick tone) */
  --flw-accent: #9C2A1F;
  --flw-accent-light: #C65D3B;
  --flw-accent-dark: #6B1E15;

  /* Organic wood & forest tones */
  --flw-wood: #5C4033;
  --flw-forest: #3D4F3D;
  --flw-olive: #6B7F5A;

  /* Sky & water light accents (used sparingly for depth and focus) */
  --flw-sky: #A8B9C8;
  --flw-sky-dark: #6E7E8C;

  /* Deep grounding tones for dark mode & text */
  --flw-charcoal: #2C2522;
  --flw-text: #3A322B;
  --flw-text-light: #F8F4E8;
}
```

### Tailwind Config Extension (recommended)

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        flw: {
          bg: '#F8F4E8',
          surface: '#F0E9D9',
          surface2: '#E8DFCC',
          stone: '#8C8577',
          stoneDark: '#5C564D',
          accent: '#9C2A1F',
          accentLight: '#C65D3B',
          accentDark: '#6B1E15',
          wood: '#5C4033',
          forest: '#3D4F3D',
          olive: '#6B7F5A',
          sky: '#A8B9C8',
          skyDark: '#6E7E8C',
          charcoal: '#2C2522',
          text: '#3A322B',
        }
      },
      fontFamily: {
        'flw-heading': ['Inter', 'system-ui', 'sans-serif'], // or 'Playfair Display' for classic warmth
        'flw-body': ['Inter', 'system-ui', 'sans-serif'],
      },
      borderRadius: {
        'flw': '12px',      // solid but soft "joinery"
        'flw-lg': '16px',
      },
      boxShadow: {
        'flw-sm': '0 2px 4px rgb(0 0 0 / 0.06), 0 1px 2px rgb(0 0 0 / 0.04)',
        'flw': '0 4px 12px rgb(0 0 0 / 0.08), 0 2px 4px rgb(0 0 0 / 0.06)',
        'flw-lg': '0 10px 30px rgb(0 0 0 / 0.12), 0 4px 12px rgb(0 0 0 / 0.08)',
        'flw-float': '0 20px 40px rgb(44 37 34 / 0.15), 0 8px 16px rgb(0 0 0 / 0.1)', // cantilever lift
      }
    }
  }
}
```

## Alternative Palettes by Mood

**Fallingwater (Water + Stone + Forest)**  
Use when the interface needs cool serenity + grounded strength:
- bg: #F1EDE4
- accent: #2E4A3E (deep forest)
- secondary: #6B8E6B
- stone: #7D7466

**Taliesin (Wisconsin Prairie – Warm Gold & Brick)**  
Rich, welcoming, horizontal warmth:
- bg: #F5EDE0
- accent: #A0522D (sienna)
- wood: #4A3728
- highlight: #C9A96E (prairie gold)

**Usonian (Simple, Affordable, Modern Prairie)**  
Minimal, efficient, light-filled:
- bg: #FAF7F0
- accent: #8B4513 (warm saddle)
- neutrals: cooler stone grays with warm undertones
- Very generous whitespace

## Dark Mode Tokens (Interior Night Lighting)

```css
.dark {
  --flw-bg: #1F1A17;
  --flw-surface: #2C2522;
  --flw-surface-2: #38302B;
  --flw-text: #E8DFCC;
  --flw-accent: #C65D3B; /* keep warmth */
  --flw-stone: #8C8577;
}
```

Use `dark:` variants in Tailwind. Dark mode should feel like entering a beautifully lit interior — warm, protected, and focused — never cold or clinical.

## Usage Notes

- Always start with `--flw-bg` or `flw.bg` as page background.
- Use `flw.surface` and `flw.surface2` for cards, panels, and "built-in" modules.
- Reserve `flw.accent` for primary CTAs, active states, and key focal points (like a signature brick chimney).
- Stone and wood tones for secondary text, borders, and subtle dividers.
- Sky tones only for very light accents or data visualization highlights.
- Test all palettes in both light and dark. The goal is harmony, not high contrast for its own sake (though accessibility contrast ratios must still be met).