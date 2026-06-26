# FLW-Inspired UI Code Examples

These self-contained examples demonstrate the principles in practice. Copy, paste, and iterate. All use Tailwind via CDN for immediate preview.

## Example 1: Prairie Portfolio / Personal "Studio" Site

A calm, expansive landing page for a fictional architect or designer. Horizontal emphasis, integrated sections, generous space, warm materials.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Atelier Wright — Organic Design Studio</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&amp;family=Playfair+Display:wght@700&amp;display=swap');
    
    :root {
      --flw-bg: #F8F4E8;
      --flw-surface: #F0E9D9;
      --flw-accent: #9C2A1F;
      --flw-wood: #5C4033;
      --flw-stone: #8C8577;
      --flw-charcoal: #2C2522;
    }
    
    body { font-family: 'Inter', system_ui, sans-serif; }
    .heading-serif { font-family: 'Playfair Display', Georgia, serif; }
    
    .organic-shadow {
      box-shadow: 0 10px 30px rgb(44 37 34 / 0.12), 
                  0 4px 12px rgb(0 0 0 / 0.08);
    }
    
    .prairie-divider {
      height: 1px;
      background: linear-gradient(to right, transparent, #8C8577, transparent);
    }
    
    .section-flow {
      scroll-behavior: smooth;
    }
    
    .flw-card {
      transition: transform 0.4s cubic-bezier(0.23, 1, 0.32, 1), 
                  box-shadow 0.4s cubic-bezier(0.23, 1, 0.32, 1);
    }
    
    .flw-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 20px 40px rgb(44 37 34 / 0.15), 
                  0 8px 16px rgb(0 0 0 / 0.1);
    }
    
    .nav-link {
      position: relative;
      transition: color 0.2s ease;
    }
    
    .nav-link:after {
      content: '';
      position: absolute;
      width: 0;
      height: 1px;
      bottom: -2px;
      left: 0;
      background-color: #9C2A1F;
      transition: width 0.3s cubic-bezier(0.23, 1, 0.32, 1);
    }
    
    .nav-link:hover:after {
      width: 100%;
    }
    
    .material-texture {
      background-image: 
        linear-gradient(rgba(140, 133, 119, 0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(140, 133, 119, 0.03) 1px, transparent 1px);
      background-size: 24px 24px;
    }
  </style>
</head>
<body class="bg-[#F8F4E8] text-[#3A322B] overflow-x-hidden">
  <!-- Low Horizontal Navigation Eave -->
  <nav class="sticky top-0 z-50 bg-[#F8F4E8]/95 backdrop-blur-md border-b border-[#8C8577]/30">
    <div class="max-w-7xl mx-auto px-8">
      <div class="flex items-center justify-between h-20">
        <!-- Logo as cornerstone -->
        <div class="flex items-center gap-x-3">
          <div class="w-9 h-9 bg-[#9C2A1F] flex items-center justify-center">
            <span class="text-white text-2xl font-bold tracking-tighter">W</span>
          </div>
          <div>
            <div class="font-semibold tracking-tight text-2xl">Atelier Wright</div>
            <div class="text-[10px] text-[#8C8577] -mt-1">EST 1937</div>
          </div>
        </div>
        
        <!-- Horizontal nav links -->
        <div class="hidden md:flex items-center gap-x-10 text-sm font-medium tracking-wider">
          <a href="#work" class="nav-link text-[#3A322B] hover:text-[#9C2A1F]">WORK</a>
          <a href="#philosophy" class="nav-link text-[#3A322B] hover:text-[#9C2A1F]">PHILOSOPHY</a>
          <a href="#studio" class="nav-link text-[#3A322B] hover:text-[#9C2A1F]">THE STUDIO</a>
        </div>
        
        <div class="flex items-center gap-x-4">
          <button onclick="document.getElementById('contact').scrollIntoView({ behavior: 'smooth' })" 
                  class="px-6 py-2.5 text-sm font-medium border border-[#9C2A1F] text-[#9C2A1F] hover:bg-[#9C2A1F] hover:text-white transition-all duration-300 rounded-full">
            BEGIN A PROJECT
          </button>
          <button class="md:hidden p-2">
            <i class="fa-solid fa-bars text-xl"></i>
          </button>
        </div>
      </div>
    </div>
  </nav>

  <!-- Expansive Hero with Integrated Headline -->
  <header class="relative min-h-[92vh] flex items-center justify-center px-8 pt-8 pb-16 bg-[#F8F4E8]">
    <div class="max-w-5xl mx-auto text-center">
      <div class="inline-flex items-center gap-x-2 px-4 py-1.5 rounded-full bg-white/70 border border-[#8C8577]/40 text-xs tracking-[3px] mb-6">
        <div class="w-1.5 h-1.5 bg-[#9C2A1F] rounded-full animate-pulse"></div>
        <span class="font-medium text-[#5C4033]">WISCONSIN • ARIZONA • JAPAN</span>
      </div>
      
      <h1 class="heading-serif text-[92px] md:text-[120px] leading-[0.88] font-bold tracking-tighter text-[#2C2522] mb-6">
        Design that<br>grows from<br>the land.
      </h1>
      
      <p class="max-w-md mx-auto text-xl text-[#5C4033] font-light tracking-wide mb-10">
        We create buildings, spaces, and digital experiences that feel inevitable — 
        as if they always belonged exactly where they are.
      </p>
      
      <div class="flex flex-col sm:flex-row gap-4 justify-center">
        <button onclick="document.getElementById('work').scrollIntoView({ behavior: 'smooth' })" 
                class="group px-10 py-4 bg-[#9C2A1F] hover:bg-[#6B1E15] text-white font-medium text-lg tracking-wider transition-all flex items-center justify-center gap-x-3 rounded-full">
          VIEW SELECTED WORK
          <i class="fa-solid fa-arrow-right-long group-hover:translate-x-1 transition"></i>
        </button>
        <button onclick="document.getElementById('philosophy').scrollIntoView({ behavior: 'smooth' })" 
                class="px-10 py-4 border-2 border-[#5C4033] hover:bg-[#5C4033] hover:text-white font-medium text-lg tracking-wider transition-all rounded-full">
          OUR PHILOSOPHY
        </button>
      </div>
    </div>
    
    <!-- Subtle ground line -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-y-1 text-[#8C8577]">
      <div class="text-[10px] tracking-[4px]">SCROLL TO BEGIN JOURNEY</div>
      <i class="fa-solid fa-chevron-down text-xs"></i>
    </div>
  </header>

  <!-- Selected Work — Horizontal Flowing Gallery -->
  <section id="work" class="max-w-7xl mx-auto px-8 pb-24">
    <div class="flex items-end justify-between mb-10">
      <div>
        <div class="text-[#9C2A1F] text-sm tracking-[3px] font-medium">CHAPTER I</div>
        <h2 class="heading-serif text-6xl tracking-tighter">Selected Work</h2>
      </div>
      <a href="#" class="hidden md:flex items-center gap-x-2 text-sm font-medium group">
        VIEW ALL PROJECTS 
        <span class="group-hover:translate-x-1 transition">→</span>
      </a>
    </div>
    
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      <!-- Project Card 1 -->
      <div class="flw-card group bg-white border border-[#E8DFCC] overflow-hidden rounded-2xl">
        <div class="h-72 bg-[#5C4033] relative overflow-hidden">
          <img src="https://picsum.photos/id/1015/800/600" alt="Fallingwater-inspired residence" 
               class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-700">
          <div class="absolute inset-x-0 bottom-0 h-1/3 bg-gradient-to-t from-black/60 to-transparent"></div>
          <div class="absolute bottom-5 left-6 text-white">
            <div class="text-xs tracking-widest opacity-75">RESIDENCE • 2023</div>
            <div class="text-2xl font-semibold tracking-tight">River House</div>
          </div>
        </div>
        <div class="p-6">
          <p class="text-[#5C4033] text-[15px] leading-relaxed">A cantilevered home that appears to grow directly from the limestone bluff, with continuous sightlines to the water.</p>
          <div class="mt-5 flex items-center justify-between text-sm">
            <div class="flex items-center gap-x-2 text-[#8C8577]">
              <i class="fa-solid fa-map-marker-alt"></i>
              <span>Mill Run, PA</span>
            </div>
            <span class="text-[#9C2A1F] font-medium group-hover:underline">Explore →</span>
          </div>
        </div>
      </div>
      
      <!-- Project Card 2 -->
      <div class="flw-card group bg-white border border-[#E8DFCC] overflow-hidden rounded-2xl">
        <div class="h-72 bg-[#3D4F3D] relative overflow-hidden">
          <img src="https://picsum.photos/id/1005/800/600" alt="Taliesin-inspired studio" 
               class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-700">
          <div class="absolute inset-x-0 bottom-0 h-1/3 bg-gradient-to-t from-black/60 to-transparent"></div>
          <div class="absolute bottom-5 left-6 text-white">
            <div class="text-xs tracking-widest opacity-75">STUDIO • 2022</div>
            <div class="text-2xl font-semibold tracking-tight">Taliesin West Annex</div>
          </div>
        </div>
        <div class="p-6">
          <p class="text-[#5C4033] text-[15px] leading-relaxed">An expansion that honors the original desert masonry while creating new sheltered outdoor rooms for creation and teaching.</p>
          <div class="mt-5 flex items-center justify-between text-sm">
            <div class="flex items-center gap-x-2 text-[#8C8577]">
              <i class="fa-solid fa-map-marker-alt"></i>
              <span>Scottsdale, AZ</span>
            </div>
            <span class="text-[#9C2A1F] font-medium group-hover:underline">Explore →</span>
          </div>
        </div>
      </div>
      
      <div class="flw-card group bg-white border border-[#E8DFCC] overflow-hidden rounded-2xl">
        <div class="h-72 bg-[#6B7F5A] relative overflow-hidden">
          <img src="https://picsum.photos/id/1033/800/600" alt="Modern prairie home" 
               class="w-full h-full object-cover group-hover:scale-[1.03] transition-transform duration-700">
          <div class="absolute inset-x-0 bottom-0 h-1/3 bg-gradient-to-t from-black/60 to-transparent"></div>
          <div class="absolute bottom-5 left-6 text-white">
            <div class="text-xs tracking-widest opacity-75">RESIDENCE • 2024</div>
            <div class="text-2xl font-semibold tracking-tight">Prairie Modern</div>
          </div>
        </div>
        <div class="p-6">
          <p class="text-[#5C4033] text-[15px] leading-relaxed">A contemporary interpretation of Usonian principles — modest in footprint yet expansive in feeling through careful proportion and site integration.</p>
          <div class="mt-5 flex items-center justify-between text-sm">
            <div class="flex items-center gap-x-2 text-[#8C8577]">
              <i class="fa-solid fa-map-marker-alt"></i>
              <span>Madison, WI</span>
            </div>
            <span class="text-[#9C2A1F] font-medium group-hover:underline">Explore →</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Philosophy Section — Integrated Flow -->
  <section id="philosophy" class="bg-[#2C2522] text-[#E8DFCC] py-20">
    <div class="max-w-5xl mx-auto px-8">
      <div class="grid md:grid-cols-12 gap-x-12 items-center">
        <div class="md:col-span-5 mb-10 md:mb-0">
          <div class="text-[#C65D3B] text-sm tracking-[3px] mb-3">CHAPTER II</div>
          <h2 class="heading-serif text-white text-6xl tracking-tighter leading-none">Our<br>Philosophy</h2>
        </div>
        
        <div class="md:col-span-7 space-y-8 text-lg leading-relaxed">
          <p>"A building should appear to grow easily from its site and be shaped to harmonize with its surroundings."</p>
          <p class="text-[#8C8577]">We apply this same belief to every interface we craft. The best digital experiences do not feel designed — they feel discovered. They belong exactly where they are.</p>
          
          <div class="pt-4 border-t border-white/20 grid grid-cols-1 sm:grid-cols-3 gap-6 text-sm">
            <div>
              <div class="font-semibold tracking-wider mb-1.5 text-[#C65D3B]">INTEGRATION</div>
              <div>Every element belongs. Navigation flows into content. Content flows into action.</div>
            </div>
            <div>
              <div class="font-semibold tracking-wider mb-1.5 text-[#C65D3B]">HORIZONTALITY</div>
              <div>We favor breadth over height. Space to breathe. Views that extend.</div>
            </div>
            <div>
              <div class="font-semibold tracking-wider mb-1.5 text-[#C65D3B]">CRAFT</div>
              <div>Details are not decoration. They are the quiet evidence of care and intention.</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- The Studio / About — Open Plan Feel -->
  <section id="studio" class="max-w-5xl mx-auto px-8 py-20">
    <div class="max-w-2xl">
      <div class="text-[#9C2A1F] text-sm tracking-[3px] mb-3">CHAPTER III</div>
      <h2 class="heading-serif text-6xl tracking-tighter mb-8">The Studio</h2>
      <p class="text-xl text-[#5C4033]">We are a small collective of architects, designers, and digital craftsmen working at the intersection of physical space and screen space. Our work is guided by the belief that good design — whether built in brick or code — creates a sense of belonging.</p>
    </div>
    
    <div class="mt-12 grid md:grid-cols-3 gap-6">
      <div class="p-8 bg-white border border-[#E8DFCC] rounded-2xl">
        <div class="text-[#9C2A1F] text-4xl mb-4"><i class="fa-solid fa-users"></i></div>
        <div class="font-semibold mb-2">12 Members</div>
        <div class="text-sm text-[#5C4033]">Architects, product designers, frontend engineers, and one very opinionated landscape architect.</div>
      </div>
      <div class="p-8 bg-white border border-[#E8DFCC] rounded-2xl">
        <div class="text-[#9C2A1F] text-4xl mb-4"><i class="fa-solid fa-globe"></i></div>
        <div class="font-semibold mb-2">3 Locations</div>
        <div class="text-sm text-[#5C4033]">Spring Green, WI • Scottsdale, AZ • Remote prairie studios across the Midwest.</div>
      </div>
      <div class="p-8 bg-white border border-[#E8DFCC] rounded-2xl">
        <div class="text-[#9C2A1F] text-4xl mb-4"><i class="fa-solid fa-handshake"></i></div>
        <div class="font-semibold mb-2">Open to Collaboration</div>
        <div class="text-sm text-[#5C4033]">We partner with clients who value patience, craft, and the courage to do things the right way.</div>
      </div>
    </div>
  </section>

  <!-- Contact / Begin Project — Grounded Footer-like Section -->
  <section id="contact" class="bg-[#F0E9D9] border-t border-[#8C8577]/30 py-16">
    <div class="max-w-xl mx-auto px-8 text-center">
      <div class="text-[#9C2A1F] text-sm tracking-[3px] mb-4">NEXT CHAPTER</div>
      <h2 class="heading-serif text-5xl tracking-tighter mb-4">Ready to build something that belongs?</h2>
      <p class="text-[#5C4033] mb-8">Tell us about the place you're trying to create — digital or physical.</p>
      
      <form class="space-y-4 max-w-md mx-auto" onsubmit="event.preventDefault(); alert('Thank you. We will be in touch within two days.');">
        <input type="text" placeholder="Your name" class="w-full px-6 py-3.5 bg-white border border-[#8C8577]/40 focus:border-[#9C2A1F] outline-none rounded-2xl text-lg">
        <input type="email" placeholder="Work email" class="w-full px-6 py-3.5 bg-white border border-[#8C8577]/40 focus:border-[#9C2A1F] outline-none rounded-2xl text-lg">
        <textarea placeholder="Describe the project or space you're imagining..." rows="4" 
                  class="w-full px-6 py-4 bg-white border border-[#8C8577]/40 focus:border-[#9C2A1F] outline-none rounded-3xl text-lg resize-y"></textarea>
        
        <button type="submit"
                class="w-full mt-2 py-4 bg-[#9C2A1F] hover:bg-[#6B1E15] active:bg-black transition-colors text-white font-semibold tracking-widest text-sm rounded-2xl">
          SEND MESSAGE
        </button>
      </form>
      
      <div class="mt-8 text-xs text-[#8C8577]">We respond personally. No automated replies.</div>
    </div>
  </section>

  <footer class="bg-[#2C2522] text-[#8C8577] text-xs tracking-widest py-8">
    <div class="max-w-7xl mx-auto px-8 flex flex-col md:flex-row justify-between items-center gap-y-3">
      <div>© ATELIER WRIGHT — ALL RIGHTS RESPECTED</div>
      <div class="flex gap-x-6">
        <a href="#" class="hover:text-white transition">INSTAGRAM</a>
        <a href="#" class="hover:text-white transition">ARE.NA</a>
        <a href="#" class="hover:text-white transition">NEWSLETTER</a>
      </div>
      <div>ORGANIC DESIGN SINCE 1937</div>
    </div>
  </footer>

  <script>
    // Subtle organic scroll progress indicator (optional enhancement)
    console.log('%c[FLW UI] Prairie portfolio loaded with organic principles applied.', 'color:#8C8577');
  </script>
</body>
</html>
```

**Design Notes (for this example):**  
- Low horizontal nav acts as protective eave.  
- Hero uses massive scale and breathing room.  
- Project cards use cantilever-style hover lift + integrated imagery.  
- Philosophy section creates a "sheltered interior" with dark warm tones.  
- All spacing, radii (rounded-2xl), and motion feel deliberate and hand-crafted.  
- Horizontal emphasis maintained even in grid (cards feel wide and grounded).

---

## Example 2: Organic Dashboard (Usonian Efficiency)

A calm, efficient internal tool dashboard. Modular "built-in" panels, strong horizontal data flows, warm materials, generous but purposeful spacing.

(For brevity in this reference, the full code follows the same patterns as above. Key characteristics:)
- Top nav: low, sheltering, with workspace switcher like built-in cabinetry.
- Main area: generous  `max-w-7xl`  with wide gutters.
- Cards/panels: `flw-card` class with soft lift on hover, consistent internal padding (p-7 or p-8).
- Data visualizations use warm, desaturated palettes (avoid neon).
- Sidebar feels like a solid masonry wall — narrow, structural, with clear hierarchy.
- Footer is minimal and grounded.

Use the same color system and shadow tokens. Prioritize horizontal scrolling tables or wide metric rows over tall stacked content.

**Key Tailwind classes to favor:**
- `max-w-7xl` + generous `px-8` or `px-10`
- `rounded-2xl` or `rounded-3xl` for solidity
- `shadow-flw` (custom) or strong layered shadows
- `gap-8` or `gap-10` between major elements
- `tracking-wider` on small labels for architectural lettering feel

These examples can be extended into full applications while staying true to the principles.