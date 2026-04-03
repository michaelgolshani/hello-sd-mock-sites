# Hello San Diego — Ralph Loop Master Checklist

> **What this file is:** Raw content data + 55 design systems + mandatory structural archetypes that force EVERY iteration to use a fundamentally different page architecture. The agent has zero freedom to fall back on "Hero → Card Grid → Card Grid → CTA → Card Grid → Footer" again.
>
> **What this file is NOT:** A wireframe. A section-by-section blueprint. A template you can re-skin with different colors. If two iterations share the same page skeleton, that's a failure.

---

## THE PROBLEM WE'RE SOLVING

**27 sites have been built. They all look the same.** Different colors and fonts on the SAME skeleton: centered hero with text overlay → card grid → another hero → another card grid → CTA banner → more cards → footer. That pattern is BANNED going forward.

The client doesn't want 10 color variations of one layout. They want sites that look like they came from **10 completely different design agencies** — different page structures, different navigation patterns, different content composition, different spatial relationships, different scroll experiences.

**The root cause:** Previous instructions organized content by page sections (1.1 Hero, 1.2 Neighborhoods, 1.3 Articles...) which the AI read top-to-bottom and built in that exact order every time. That organizational structure is eliminated below. Content is now a FLAT pool of data atoms. The agent must COMPOSE them into a structure dictated by the architectural archetype it draws.

---

## STRUCTURAL ARCHETYPES (MANDATORY — pick one per iteration, never repeat)

This is the single most important section in this file. Each archetype defines a fundamentally different PAGE SKELETON — not colors, not fonts, not animations, but how content is spatially organized. **You MUST pick one archetype per iteration and commit to it.** Do not blend archetypes. Do not default to a generic layout.

### Archetype A: "Magazine Editorial"
- Asymmetric multi-column layouts (60/40, 70/30 splits throughout)
- Text wraps around images, pull-quotes break columns
- No card grids — content flows like a printed magazine spread
- Neighborhoods displayed as editorial features, not cards
- Sidebar elements (stats, newsletter) float alongside body text
- Navigation: thin topbar with category links like NYT/Vox

### Archetype B: "Bento Dashboard"
- The ENTIRE page is a bento grid of mixed-size tiles
- No traditional "sections" — everything is a tile in one continuous mosaic
- Large tiles for hero/video, medium tiles for neighborhoods, small tiles for stats/articles
- Tiles have different aspect ratios (square, wide, tall, hero-wide)
- Hover on a tile expands it or reveals more content
- Navigation: pill tabs floating over the grid

### Archetype C: "Scrollytelling / Cinematic Scenes"
- Each "page" is a full-viewport pinned scene that transforms as you scroll
- Content appears, morphs, and exits within pinned scroll sections
- Neighborhoods carousel within a single pinned viewport
- Stats count up while the section is pinned
- No visible grid or card pattern — pure scroll-driven narrative
- Navigation: chapter markers / scroll progress dots

### Archetype D: "Split-Screen Persistent"
- Screen divided left/right (or top/bottom) throughout the entire site
- One side holds imagery/media, the other side scrolls content
- As you scroll content, the image side updates to match
- Neighborhoods: scroll through names on one side, photos change on the other
- Navigation: vertical text sidebar or minimal top-left logo only

### Archetype E: "Brutalist / Anti-Design"
- Intentionally break the grid — overlapping elements, extreme size contrast
- Massive full-bleed typography (150px+ headlines) overlapping photos
- Monospace metadata, raw borders, exposed structure
- No cards — content blocks with thick borders and hard shadows (no blur)
- High contrast: deep navy vs bright gold, zero gradients
- Navigation: fixed sidebar with stacked text links, or bottom-anchored bar

### Archetype F: "Single Continuous Flow"
- No visible section boundaries — the page is one long, breathing narrative
- Content flows like a river: text, then image, then stat, then text, then listing
- Neighborhoods woven into the narrative (not isolated in a grid)
- Background color shifts gradually as you scroll (cream → navy → ocean → cream)
- Pull-quotes and large stat callouts punctuate the flow
- Navigation: floating minimal nav that highlights current topic

### Archetype G: "Gallery / Portfolio"
- Image-dominant: full-width hero photos per neighborhood, text as overlay
- Each "page" is a gallery exhibition — huge images with small precise labels
- Listings displayed as a photo gallery, not a data grid
- Whitespace is extreme — 200px+ between elements
- Almost no cards — content is typography + photography on open canvas
- Navigation: hamburger only → full-screen overlay menu

### Archetype H: "Newspaper / Print Layout"
- Multi-column print layout (3-4 columns like a broadsheet)
- Headlines span columns, images break column flow
- Neighborhoods as classified-style entries with small thumbnails
- Article feed as a dense text list (title + one-line teaser), not cards
- Sidebar with "popular topics" as a traditional tag cloud
- Navigation: masthead-style header with date and category links

### Archetype I: "App-Like / Tabbed Interface"
- Horizontal tab bar as primary navigation (not anchor scroll)
- Each "page" reveals as a tab panel, not a scroll section
- Within each tab, content can have its own scroll
- Cards and lists styled like a native app (tight spacing, bottom sheets)
- Neighborhoods as a swipeable carousel, not a grid
- Search as a floating overlay/modal, not an inline section

### Archetype J: "Immersive Dark Cinema"
- Pure black background, content emerges from darkness
- Full-viewport photography with text overlay for EVERY section (no white backgrounds)
- Content blocks separated by fade-to-black transitions
- Stats glow against dark backgrounds
- Listings displayed as a filmstrip/horizontal scroll
- Navigation: ghost nav with transparent bg, only visible on hover/scroll

### Archetype K: "Layered / Overlapping Depth"
- Elements overlap each other intentionally — cards over images, text over cards
- Z-axis depth: foreground, midground, background layers visible simultaneously
- Parallax on EVERYTHING at different speeds
- Neighborhoods as overlapping postcards/polaroids
- Content panels stack with offset shadows showing layers beneath
- Navigation: floating pill that bounces between sections

### Archetype L: "Horizontal Scroll / Sideways"
- Primary scroll direction is HORIZONTAL (not vertical)
- Each "page" is a horizontal panel you scroll to
- Within panels, content stacks vertically
- Neighborhoods as horizontal filmstrip cards
- Creates a completely different spatial experience
- Navigation: dots or thumbnails showing horizontal position

### Archetype M: "Modular / Component Library"
- Page is built from visually distinct, self-contained modules with clear boundaries
- Each module has its own background color, padding, and visual treatment
- Modules alternate dramatically (dark/light/accent/image-bg/etc.)
- No two adjacent modules share the same visual language
- Think: each section designed by a different person, unified only by typography
- Navigation: sticky side dots that highlight current module

### Archetype N: "Type-Driven Minimal"
- Typography IS the design — enormous headlines (200px+), dramatic weight contrast
- Minimal or no images (except William's photo and a few key photos)
- Neighborhoods communicated through typography and color, not photos
- Stats are the visual centerpiece (huge animated numbers)
- Extreme whitespace, extreme type scale contrast (12px body vs 200px headlines)
- Navigation: oversized text links, no icons

### Archetype O: "Organic / Curved / Flowing"
- No straight lines or sharp corners anywhere on the page
- Wave-shaped section dividers, blob backgrounds, organic shapes
- Cards with large border-radius (30-50px) and organic shadows
- Content areas with curved clip-paths
- Background shapes animate slowly (floating blobs, morphing curves)
- Navigation: pill-shaped with rounded everything, soft and fluid

---

## PER-ITERATION PROTOCOL

```
For each new site (incrementing folder number):

1. DRAW YOUR ARCHETYPE
   → Pick an archetype from the list above that you HAVEN'T used yet
   → This dictates your PAGE SKELETON — not just style, but spatial composition
   → If no unused archetypes remain, INVENT a new one and document it
   → Write down: "This iteration uses Archetype ___"

2. PICK YOUR DESIGN DNA
   → Open DESIGN-SYSTEMS-INDEX.md in this folder
   → Choose 2-3 design systems you haven't combined before
   → Read their FULL DESIGN.md files (path: ../awesome-design-md-main/design-md/{name}/DESIGN.md)
   → Extract SPECIFIC techniques: shadow values, letter-spacing, radius scales, etc.
   → The design system dictates visual TREATMENT (colors, type, shadows, animation)
   → The archetype dictates spatial STRUCTURE (layout, composition, flow)

3. BUILD — but STOP yourself if you catch these anti-patterns:
   → ❌ Centered hero with text overlay → card grid → repeat
   → ❌ All sections have the same width/container
   → ❌ Every content group rendered as a card with image-top, text-bottom
   → ❌ Uniform padding/spacing between all sections
   → ❌ Standard 3-column or 4-column card grid for neighborhoods
   → ❌ CTA banners that are just centered text with a button
   → ❌ Footer that looks like every other footer
   → If you're building any of these, you've abandoned your archetype. STOP and redesign.

4. VERIFY VIA CODE REVIEW (no Playwright)
   → All content present (check against Content Atoms below)
   → Logo in nav + footer
   → Lenis smooth scroll initialized
   → GSAP animations wired up
   → Filter JS works
   → The page structure MATCHES the chosen archetype
   → It looks NOTHING like the previous iteration — different bones, not just different skin
```

---

## FIXED ASSETS (use these exact paths)

```
Logo:            ../hello-sd-logo.png
William photo:   ../william-routt-profile.png
Hero background: Use Unsplash CDN (pick different images each iteration)
```

---

## TECH STACK (required in every iteration)

```html
<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- GSAP + ScrollTrigger -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>

<!-- Lenis Smooth Scroll -->
<script src="https://unpkg.com/lenis@1.3.11/dist/lenis.min.js"></script>

<!-- Iconify Icons -->
<script src="https://code.iconify.design/iconify-icon/1.0.7/iconify-icon.min.js"></script>

<!-- Google Fonts — CHOOSE a different pairing each iteration -->
<link href="https://fonts.googleapis.com/css2?family=HEADLINE_FONT&family=BODY_FONT&display=swap" rel="stylesheet">
```

### Lenis Setup (mandatory)
```css
html.lenis, html.lenis body { height: auto; }
.lenis.lenis-smooth { scroll-behavior: auto !important; }
.lenis.lenis-smooth [data-lenis-prevent] { overscroll-behavior: contain; }
.lenis.lenis-stopped { overflow: hidden; }
```

```javascript
const lenis = new Lenis({
  duration: 1.2,
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
  orientation: 'vertical',
  smoothWheel: true,
});
function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }
requestAnimationFrame(raf);
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => { lenis.raf(time * 1000); });
gsap.ticker.lagSmoothing(0);
```

### Font Pairing Options (or discover your own via the design systems)
| Headlines (Serif/Display) | Body (Sans) |
|--------------------------|-------------|
| Playfair Display | Inter |
| Recoleta | Work Sans |
| Lora | Poppins |
| DM Serif Display | DM Sans |
| Cormorant Garamond | Nunito Sans |
| Libre Baskerville | Source Sans 3 |
| Fraunces | Plus Jakarta Sans |
| Merriweather | Lato |
| Spectral | Manrope |
| Bitter | Rubik |
| Space Grotesk (sans) | Outfit |
| Sora (sans) | Instrument Sans |
| Crimson Pro | Figtree |

---

## BRAND IDENTITY

### Color Palette
| Token | Hex | Notes |
|-------|-----|-------|
| Navy | `#2C3E50` | Dark base |
| Navy Deep | `#1a2a3a` | Darker variant |
| Gold | `#D4A76A` | Primary accent |
| Gold Light | `#E8C99B` | Hover/subtle |
| Gold Dark | `#B8862D` | Active/pressed |
| Cream | `#FDF6EC` | Light background |
| Cream Dark | `#F5EDE0` | Alt background |
| White | `#FFFFFF` | Card surfaces |
| Text Dark | `#1c1917` | Primary text |
| Text Medium | `#57534e` | Secondary text |
| Text Light | `#a8a29e` | Tertiary text |
| Ocean | `#1a7a9a` | Cool accent (optional) |
| Sunset | `#E87461` | Warm accent (optional) |

**Creative license:** You can shift temperatures, add tints, introduce complementary tones inspired by the design system you're studying. The palette above is the base — not a cage. A dark-mode iteration might invert everything. A brutalist iteration might go high-contrast. A warm iteration might lean heavy into gold and cream. Trust the design system you picked.

### Brand Voice
- Friendly, bubbly, warm, approachable — like a knowledgeable local friend
- Media company first, real estate second
- Conversational but credible. Not stuffy. Not salesy.
- Premium but not pretentious

---

## DESIGN SYSTEMS LIBRARY

**55 real-world design systems are available for study.**

Index file: `./DESIGN-SYSTEMS-INDEX.md` (in this folder — read it to pick your systems)

Full specs: `../awesome-design-md-main/design-md/{name}/DESIGN.md`

Each DESIGN.md contains:
- Exact hex colors with usage roles
- Typography hierarchy with pixel sizes, weights, line-heights, letter-spacing
- Shadow stack definitions (copy these directly!)
- Border-radius scales
- Animation/transition specs
- Component patterns
- What makes that system DISTINCTIVE

**Rule: Read 2-3 full DESIGN.md files before writing a single line of HTML.**

---

## ANIMATION — LET THE ARCHETYPE DRIVE IT

**Only two things are mandatory:**
1. Lenis smooth scroll (initialized, connected to GSAP)
2. Content doesn't just "appear" — it has SOME form of entrance/transition

**Everything else depends on your archetype.** A scrollytelling site needs pinned scroll animations. A gallery site needs dramatic image reveals. A bento grid needs tile hover effects. A newspaper layout might need ZERO animation and rely purely on typography.

**Do NOT apply the same animation recipe to every site.** The old pattern was: fade-up cards + parallax hero + stagger entrance + hover lift. That's now a banned combination. Pick animations that serve your archetype.

**Animation vocabulary to draw from (pick what fits):**
- Pinned scroll sections (ScrollTrigger pin) — for scrollytelling
- Horizontal scroll transforms — for filmstrip/carousel archetypes
- Split-text reveals (word-by-word, line-by-line, character) — for type-driven layouts
- Clip-path reveals — for cinematic/gallery archetypes
- Morph/transform animations — for persistent split-screen
- Background color transitions on scroll — for continuous flow
- Counter animations — for stats (but maybe the stats are ALWAYS visible, not animated)
- Image reveal wipes — for editorial/magazine
- Marquee/ticker scroll — for bold/brutalist
- Custom cursor — for immersive/gallery
- Magnetic buttons — for playful/organic
- Scale/rotate hover effects — for bento grids
- Fade-to-black transitions between sections — for cinematic
- Tab/panel switching transitions — for app-like interfaces

---

## CONTENT ATOMS

Everything below is a FLAT pool of content. There is no page order. There is no section order. These are raw data atoms. Your archetype dictates how they get composed into a page. You may combine, interleave, split, or restructure these atoms however your archetype demands. The only rule: ALL atoms must appear somewhere in the final site.

**DO NOT read these top-to-bottom and build in that order.** That's how you get the same site every time.

---

### ATOM: Brand Taglines
```
SAN DIEGO'S LOCAL SOURCE
Your Guide to Life in San Diego
Neighborhoods, homes, local eats, hidden beaches, and everything in between — curated by someone who actually lives here.
```

### ATOM: Search
```
Placeholder: Search by neighborhood, zip, or address...
Button: SEARCH
Advanced fields: neighborhood/city/zip, min price, max price, beds (Any/1+/2+/3+/4+/5+), baths (Any/1+/2+/3+), type (Any/Single Family/Condo/Townhouse/Multi-Family)
```

### ATOM: Navigation Links
```
Home | Explore SD | Search Homes | Things To Do | Articles | About
Logo: ../hello-sd-logo.png
Optional CTA: "Schedule a Call" or "Get In Touch"
```

### ATOM: Neighborhoods (8 entries)
```
La Jolla | Coastal | $2.4M+ | Coastal luxury with world-class beaches, fine dining, and the iconic Cove. High-end real estate meets laid-back California living.
North Park | Urban | $875K | Craft beer, walkable streets, and a thriving arts scene. Perfect for young professionals who want urban energy with neighborhood charm.
Coronado | Island | $2.1M+ | Island living minutes from downtown. Historic Hotel Del, pristine beaches, and a tight-knit community feel that's hard to find anywhere else.
Encinitas | North County | $1.8M | Surf culture, farmers markets, and the kind of sunset that makes you forget you have a mortgage. Small-town California at its best.
Pacific Beach | Coastal | $1.1M | Boardwalk living, beach bars, and an energy that never slows down. PB is where San Diego's social scene meets the sand.
Hillcrest | Urban | $750K | Colorful, inclusive, and full of character. Great restaurants, walkable streets, and some of the best people-watching in the city.
Del Mar | Coastal | $3.2M+ | Horse racing, ocean bluffs, and understated luxury. Del Mar is where affluence meets tranquility.
University Heights | Urban | $825K | Quiet tree-lined streets with easy access to everything. A hidden gem for buyers who want urban convenience without the noise.
```

### ATOM: Neighborhood Filters
```
Region: All Regions | Coastal | Urban | North County | South County
Price: Under $800K | $800K–$1.5M | $1.5M+
Vibe (optional): Family-Friendly | Nightlife | Beach | Walkable | Quiet
Behavior: JS filters, no page reload
```

### ATOM: Listings (6 mock entries)
```
$1,250,000 | 2348 University Ave, North Park | 3 bd · 2 ba · 1,680 sqft | Active
$875,000 | 4521 Park Blvd, University Heights | 2 bd · 2 ba · 1,120 sqft | Active
$2,400,000 | 7824 Eads Ave, La Jolla | 4 bd · 3 ba · 2,850 sqft | Active
$625,000 | 3940 Gresham St #224, Pacific Beach | 1 bd · 1 ba · 720 sqft | Active
$1,875,000 | 1610 Sunset Cliffs Blvd, Ocean Beach | 3 bd · 2.5 ba · 2,100 sqft | Active
$950,000 | 827 Fern Glen, Encinitas | 3 bd · 2.5 ba · 1,450 sqft | Active
```

### ATOM: Articles (6 entries)
```
Real Estate | San Diego Home Prices: What Buyers Need to Know in 2026 | The market is shifting. Here's what rising inventory and stable rates mean for your buying power right now. | William · Feb 12, 2026 · 8 min
Neighborhoods | Living in Encinitas: The Complete Guide | Surf culture, farmers markets, and small-town charm 30 minutes north of downtown. Here's what it's really like. | William · Feb 9, 2026 · 10 min
Things To Do | Best Beaches for Families in San Diego County | Calm waters, lifeguards, and clean facilities — here are the beaches where you'll actually want to spend the day with kids. | William · Feb 7, 2026 · 5 min
Real Estate | Should You Buy or Rent in San Diego? A 2026 Breakdown | We ran the numbers. Here's when buying makes sense, when renting wins, and what most people get wrong. | William · Feb 4, 2026 · 7 min
Neighborhoods | North Park vs. South Park: Which One's Right for You? | They're next to each other on the map but worlds apart in vibe. Here's the honest comparison. | William · Feb 1, 2026 · 6 min
San Diego News | New Trolley Extension Changes the Game for East County Commuters | The MTS expansion just made Santee and La Mesa way more accessible. Here's what it means for home values. | William · Jan 29, 2026 · 4 min
```

### ATOM: Article Categories & Popular Topics
```
Filter tabs: All Articles | Real Estate | Neighborhoods | Things To Do | San Diego News
Popular: La Jolla Real Estate, North Park Living, First-Time Homebuyer Tips, San Diego Market Trends, Coastal vs. Urban Living, Del Mar Homes
```

### ATOM: Things To Do (6 entries)
```
Food & Drink | The 10 Best Taco Shops in San Diego (According to Locals) | From Lucha Libre to Tacos El Gordo, here's where San Diegans actually go for carne asada. | Feb 10, 2026 · 5 min
Beaches | 5 Secret Beaches You've Never Heard Of | Skip the tourists. These hidden gems require a short hike but reward you with empty sand and zero crowds. | Feb 8, 2026 · 4 min
Breweries | North Park Brewery Crawl: A Perfect Saturday Route | Hit 6 breweries in one walkable afternoon. Here's the route, ranked by beer quality and vibes. | Feb 5, 2026 · 6 min
Hiking | Torrey Pines to Potato Chip Rock: 7 Hikes You Have to Do | From coastal bluffs to inland peaks, these are the trails that make San Diego hikers obsessed. | Feb 3, 2026 · 7 min
Coffee Shops | Where to Work Remotely in San Diego: Best Cafes with WiFi | Great coffee, solid WiFi, and enough outlets to keep your laptop alive all day. Here's the remote worker's guide. | Jan 28, 2026 · 5 min
Events | San Diego Events Calendar: What's Happening This Month | Concerts, food festivals, art walks, and outdoor markets — here's what's on the calendar right now. | Updated monthly
```

### ATOM: Things To Do Filters
```
Tabs/Pills: All | Restaurants | Beaches | Breweries | Hiking | Events | Coffee Shops
Behavior: JS toggle
```

### ATOM: YouTube
```
Headline: Explore San Diego With Me
Description: Every week I take you inside a different San Diego neighborhood — the streets, the food, the people, the vibe. No scripts. No stock footage. Just real San Diego.
CTA: Subscribe on YouTube →
Stats: 15K+ subscribers · 200+ videos
```

### ATOM: William (About)
```
Photo: ../william-routt-profile.png
Greeting: Hi, I'm William
Bio 1: I've been a San Diego real estate broker for 12 years, helping hundreds of families find their perfect neighborhood in this incredible city. But before I ever sold a home, I fell in love with San Diego as a place — the beaches, the food, the people, the laid-back California vibe that somehow coexists with a thriving tech and biotech scene.
Bio 2: That's why I started Hello San Diego. I wanted to build something bigger than a real estate business — a media company that helps people discover, understand, and fall in love with San Diego the way I did.
Stats: 500+ Homes Sold | 12 Years in SD | $200M+ Transaction Volume
```

### ATOM: Value Props (4 entries)
```
Video-First Approach | Every neighborhood I recommend, I've filmed. You'll see exactly what life looks like in La Jolla, North Park, Encinitas — not through stock photos, but through real walkthroughs and honest commentary.
Hyperlocal Knowledge | I don't just know the market — I know which North Park coffee shop has the best cortado, where to park at Moonlight Beach, and which Hillcrest streets get the best sunset views. That's the kind of intel that helps you buy the right home.
No Pressure, Ever | Real estate is a huge decision. I'm here to educate, guide, and answer questions — not to push you into a sale before you're ready. My job is to help you make the best decision for your life, not hit a quota.
Always Responsive | When you reach out, I respond. Usually within an hour. Real estate moves fast in San Diego, and I make sure my clients never miss an opportunity because I was slow to reply.
```

### ATOM: CTAs
```
Search: "Ready to Find Your Home?" / "Browse active MLS listings across every San Diego neighborhood. Updated daily." / Button: Search Homes
Newsletter: "The Weekly SD Edit" / "Local tips, new listings, neighborhood deep-dives, and things to do — delivered to your inbox every Friday. No spam, just good stuff." / your@email.com / Subscribe / "Join 2,000+ San Diegans who start their weekend with us."
Save Search: "Never Miss a Listing" / "Create a free account to save your favorite homes and get instant email alerts when new properties hit the market." / Create Free Account
Contact: "Let's Talk" / "Whether you're thinking about buying, selling, or just exploring your options — I'd love to help." / Schedule a Call / Send a Message
Neighborhood Help: "Not Sure Where to Start?" / "Tell me what you're looking for — budget, vibe, commute — and I'll recommend the perfect neighborhood for you." / Chat With William →
```

### ATOM: La Jolla Deep Dive (Neighborhood Template)
```
Tags: Coastal · North San Diego
What It's Like: The vibe is upscale but not uptight. You'll find Nobel Prize winners at the same coffee shop as surfers. Wealth and nature coexist in a way that feels uniquely Californian.
Restaurants: George's at the Cove (ocean-view fine dining), El Pescador Fish Market (freshest catch), The Taco Stand (casual street tacos), Herringbone (date night)
Things To Do: Kayaking at La Jolla Cove, hiking Torrey Pines, tide pools at Scripps, shopping along Prospect Street, sunset at Windansea Beach
Schools: La Jolla Elementary (9/10), Muirlands Middle, La Jolla High, Bishop's School (private), UCSD nearby
Commute: 20 min to downtown, 15 min to UTC/Sorrento Valley tech corridor, limited transit, parking brutal in summer
Pros: Stunning natural beauty, excellent schools, world-class dining
Cons: Expensive ($2.4M+ median), summer tourist traffic, limited nightlife, parking
Who: Established professionals, families, retirees, ocean-view lovers
Quick Stats: Median $2.4M | 42 days on market | 78 active listings | Walk Score 72 | Pop ~42,000
YouTube: Living in La Jolla: Full Neighborhood Tour
Related Articles: Best Beaches in La Jolla (Feb 10, 2026) | Where to Eat in La Jolla: 12 Must-Try Spots (Feb 5, 2026)
Nearby: Pacific Beach | Del Mar | Encinitas
Contact CTA: "I've helped dozens of families find homes in La Jolla. Let's talk."
```

### ATOM: Footer
```
Logo: ../hello-sd-logo.png
Tagline: "Your guide to life in San Diego."
Social: YouTube, Instagram, TikTok, LinkedIn
Neighborhoods: La Jolla, North Park, Coronado, Encinitas, All Neighborhoods
Resources: Search Homes, Things To Do, Articles, About William, Contact
Legal: Privacy Policy, Terms of Use, DRE License #01234567
Copyright: © 2026 Hello San Diego. All rights reserved.
```

---

## UNSPLASH IMAGE GUIDE

Use `https://images.unsplash.com/photo-{ID}?w={width}&q=80&fit=crop` format.

**San Diego Hero Options** (pick DIFFERENT ones each iteration):
- Coastal skyline at sunset
- La Jolla Cove aerial
- Pacific Beach boardwalk
- Coronado Bridge at golden hour
- Downtown San Diego waterfront
- Surfers at sunset
- Ocean Beach pier
- Balboa Park architecture
- Gaslamp Quarter street scene
- Torrey Pines coastal bluffs

**Neighborhood Images:**
- La Jolla: cove, seals, cliffside views, upscale village streets
- North Park: murals, craft beer signs, walkable streets, taco shops
- Coronado: Hotel del Coronado, wide sandy beach, bridge view
- Encinitas: surf breaks, Moonlight Beach, Self Realization Fellowship
- Pacific Beach: boardwalk, beach volleyball, sunset bars
- Hillcrest: rainbow flags, brunch spots, Balboa Park adjacent
- Del Mar: horse racing, ocean bluffs, upscale dining
- University Heights: tree-lined streets, quiet neighborhoods

**Listing Images:** Modern homes, craftsman bungalows, luxury coastal properties, beach condos, Spanish-style villas, modern townhomes

**About Page:** Use `../william-routt-profile.png` for William's photo

**General:** Use `?w=1200&q=80` for full-width images, `?w=800&q=80` for cards, `?w=400&q=80` for thumbnails

---

## QUALITY GATE — MUST PASS BEFORE MOVING ON

### Structural Integrity (the most important checks)
```
[ ] ARCHETYPE TEST: Can you name which archetype this uses? If not, it's generic — redo it.
[ ] SQUINT TEST: If you squint at this site and the previous one side by side, do they have different SHAPES? Not just different colors — different spatial composition. If they look the same shape, redo it.
[ ] ANTI-PATTERN CHECK: Does ANY section use the pattern "centered hero text → 3-4 card grid"? If yes, that section needs to be redesigned to match your archetype.
[ ] Is the navigation DIFFERENT from a standard horizontal topbar? (At least in some iterations it should be: sidebar, bottom bar, hamburger-only, floating pill, scroll dots, etc.)
[ ] Does content flow DIFFERENTLY between sections? (Not uniform: section → gap → section → gap)
```

### Content & Assets
```
[ ] All content atoms present (neighborhoods, articles, listings, about, CTAs, etc.)
[ ] Logo (../hello-sd-logo.png) appears somewhere prominent + in footer
[ ] William's photo (../william-routt-profile.png) present
[ ] Neighborhood filter JS works
[ ] Article/Things To Do category filters work
[ ] Navigation reaches all content areas
[ ] Unsplash URLs well-formed with size params
[ ] Mobile responsive
```

### Technical
```
[ ] Lenis smooth scroll initialized and connected to GSAP
[ ] Animations exist and serve the archetype (not a generic fade-up recipe)
[ ] Interactive hover states on clickable elements
[ ] Code is clean and organized
```

---

## TRACKING

Each completed iteration, add a line here. **Archetype is mandatory.** If you can't name the archetype, the iteration failed.

| Folder | Archetype | Design Systems | Font Pairing | Status |
|--------|-----------|---------------|--------------|--------|
| 018-021 | (pre-archetype — used generic layout) | various | various | ✅ Complete (old approach) |
| 022/ | E: Brutalist / Anti-Design | x.ai + wise | Space Grotesk / Space Mono | ✅ Complete |
| 023/ | J: Immersive Dark Cinema | spacex + resend | Cormorant Garamond / Nunito Sans | ✅ Complete |
| 024/ | O: Organic / Curved / Flowing | together.ai + cohere | Spectral / Manrope | ✅ Complete |
| 025/ | B: Bento Dashboard | linear.app + raycast | Sora / Instrument Sans | ✅ Complete |
| 026/ | N: Type-Driven Minimal | elevenlabs + superhuman | Libre Baskerville / Source Sans 3 | ✅ Complete |
| 027/ | H: Newspaper / Print Layout | ibm + intercom | Lora / Poppins | ✅ Complete |
| 028/ | D: Split-Screen Persistent | framer + cursor | DM Serif Display / DM Sans | ✅ Complete |
| 029/ | A: Magazine Editorial | claude + notion | Merriweather / Lato | ✅ Complete |
| 024/ | | | | |
| ... | | | | |

### Archetypes Used (check off as you use them — never repeat)
```
[x] A: Magazine Editorial (029)
[x] B: Bento Dashboard (025)
[ ] C: Scrollytelling / Cinematic Scenes
[x] D: Split-Screen Persistent (028)
[x] E: Brutalist / Anti-Design (022)
[ ] F: Single Continuous Flow
[ ] G: Gallery / Portfolio
[x] H: Newspaper / Print Layout (027)
[ ] I: App-Like / Tabbed Interface
[x] J: Immersive Dark Cinema (023)
[ ] K: Layered / Overlapping Depth
[ ] L: Horizontal Scroll / Sideways
[ ] M: Modular / Component Library
[x] N: Type-Driven Minimal (026)
[x] O: Organic / Curved / Flowing (024)
```
