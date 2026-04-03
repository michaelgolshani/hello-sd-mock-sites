# Hello San Diego — Full Site Blueprint & Iteration Guide

> **Purpose:** This document is the master blueprint for building the Hello San Diego website. A Ralph loop will use this file to generate **10 distinct design variations** of the entire site, each as a single `index.html` file in its own numbered folder (e.g., `004/`, `005/`, ... `013/`).

---

## !! CRITICAL: READ THIS FIRST !!

### Awwwards-Level Design Standard
Every variation MUST be built to **Awwwards / FWA / CSS Design Awards** quality. This is NOT a generic template site. Think:
- **Stripe.com** level polish and micro-interactions
- **Airbnb** level warmth and visual hierarchy
- **Linear.app** level smooth scrolling and transitions
- **Apple.com** level typography and whitespace
- **Monopo.co** level creative layouts and scroll experiences

If a section looks like it came from a free WordPress theme, it's wrong. Every pixel matters.

### Refero MCP = Your Primary Design Brain
**The Refero MCP is your #1 design tool.** Before writing a SINGLE line of HTML, you MUST search Refero for real-world inspiration. Refero contains curated screenshots from the world's best products. Your job is to:
1. Search Refero for each page section you're about to build
2. Study the layouts, spacing, color usage, typography, and visual hierarchy
3. Adapt the best patterns to Hello SD's brand colors and copy
4. Combine inspiration from 2-3 different Refero results into something unique

**You have COMPLETE creative freedom** on layout, spacing, component design, animation style, and visual details. The only things that are LOCKED are:
- The **copy/text** (use exactly what's in Section 6)
- The **Hello SD logo** (`../hello-sd-logo.png`) — must appear in every navbar and footer
- The **core color palette** (navy, gold, cream as the base — but you can shift temperatures, add tints, introduce complementary accents)
- The **page sections** (all 7 pages must exist with all their sections)

Everything else — go wild. Be creative. Surprise us.

### Smooth Scroll is Non-Negotiable
Every variation MUST feel like butter when you scroll. Lenis smooth scroll is mandatory. The scroll experience should feel like gliding through the page, not jumping. This is what separates amateur sites from Awwwards winners.

### The Hello SD Logo
The `../hello-sd-logo.png` logo MUST appear:
- In the navbar (linked to the top of the page)
- In the footer
- Sized appropriately per the design style (don't stretch, don't shrink too small)
- With proper spacing — give the logo room to breathe

---

## Table of Contents

1. [Brand Identity & Color System](#1-brand-identity--color-system)
2. [Typography System](#2-typography-system)
3. [Tech Stack & Libraries](#3-tech-stack--libraries)
4. [Animation & Interaction Spec](#4-animation--interaction-spec)
5. [Refero MCP Research Protocol](#5-refero-mcp-research-protocol)
6. [Page-by-Page Copy & Structure](#6-page-by-page-copy--structure)
7. [10 Design Variation Directions](#7-10-design-variation-directions)
8. [Ralph Loop Execution Protocol](#8-ralph-loop-execution-protocol)
9. [Quality Checklist](#9-quality-checklist)

---

## 1. Brand Identity & Color System

### Core Palette (derived from wireframe)

| Token | Hex | Usage |
|-------|-----|-------|
| `--navy` | `#2C3E50` | Header, footer, dark sections |
| `--navy-deep` | `#1a2a3a` | Darker navy for contrast |
| `--gold` | `#D4A76A` | Primary accent — buttons, links, highlights |
| `--gold-light` | `#E8C99B` | Hover states, subtle accents |
| `--gold-dark` | `#B8862D` | Active states, pressed buttons |
| `--cream` | `#FDF6EC` | Primary background |
| `--cream-dark` | `#F5EDE0` | Alternate section backgrounds |
| `--white` | `#FFFFFF` | Card backgrounds, content areas |
| `--text-dark` | `#1c1917` | Primary body text |
| `--text-medium` | `#57534e` | Secondary text, descriptions |
| `--text-light` | `#a8a29e` | Tertiary text, timestamps |
| `--ocean` | `#1a7a9a` | Optional cool accent (maps, links) |
| `--sunset` | `#E87461` | Optional warm accent (badges, alerts) |

### Brand Personality
- **Tone:** Friendly, bubbly, warm, approachable — like a knowledgeable local friend
- **Voice:** Conversational but credible. Not stuffy. Not salesy. Think "cool neighbor who happens to be a broker"
- **Visual Feel:** Media company first, real estate second. Editorial quality. Premium but not pretentious.

---

## 2. Typography System

### Font Pairings (choose one per variation)

| # | Headlines (Serif) | Body (Sans-serif) | Vibe |
|---|---|---|---|
| A | Playfair Display | Inter | Classic editorial |
| B | Recoleta | Work Sans | Warm & friendly |
| C | Lora | Poppins | Confident & modern |
| D | DM Serif Display | DM Sans | Balanced & refined |
| E | Cormorant Garamond | Nunito Sans | Elegant & soft |
| F | Libre Baskerville | Source Sans 3 | Traditional & trustworthy |
| G | Fraunces | Plus Jakarta Sans | Contemporary & playful |
| H | Merriweather | Lato | Reliable & readable |
| I | Spectral | Manrope | Intellectual & clean |
| J | Bitter | Rubik | Bold & geometric |

### Type Scale
- Hero headline: `clamp(2.5rem, 5vw, 4.5rem)`
- Section headline: `clamp(1.75rem, 3vw, 3rem)`
- Card title: `1.25rem` - `1.5rem`
- Body text: `1rem` - `1.125rem`
- Small/meta text: `0.875rem`
- Eyebrow/label text: `0.75rem` (uppercase, letter-spacing: 0.1em)

---

## 3. Tech Stack & Libraries

Every variation MUST use:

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

<!-- Google Fonts (varies per variation) -->
<link href="https://fonts.googleapis.com/css2?family=HEADLINE_FONT&family=BODY_FONT&display=swap" rel="stylesheet">
```

### Shared Assets
- Logo: `../hello-sd-logo.png` — MUST be used in every variation's navbar and footer
- All other images: Use high-quality Unsplash URLs with proper sizing params (e.g., `?w=1200&q=80`)
- Each variation should pick its OWN hero imagery that matches the aesthetic direction

### Required Lenis Setup
```css
html.lenis, html.lenis body { height: auto; }
.lenis.lenis-smooth { scroll-behavior: auto !important; }
.lenis.lenis-smooth [data-lenis-prevent] { overscroll-behavior: contain; }
.lenis.lenis-stopped { overflow: hidden; }
```

---

## 4. Animation & Interaction Spec (Awwwards Standard)

> The scroll experience is what separates a $500 template from a $50,000 website. Every animation must feel intentional, smooth, and premium. Think: the user should FEEL the quality before they read a single word.

### Lenis Smooth Scroll (MANDATORY — the foundation of everything)

Lenis creates the buttery-smooth scroll that Awwwards sites are known for. Without it, all other animations feel cheap.

```javascript
// REQUIRED: Initialize Lenis on every variation
const lenis = new Lenis({
  duration: 1.2,        // Smooth deceleration — not too fast, not sluggish
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)), // Natural ease-out
  orientation: 'vertical',
  smoothWheel: true,
});

function raf(time) {
  lenis.raf(time);
  requestAnimationFrame(raf);
}
requestAnimationFrame(raf);

// Connect Lenis to GSAP ScrollTrigger
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => { lenis.raf(time * 1000); });
gsap.ticker.lagSmoothing(0);
```

### Required Animations (every variation must include ALL of these)

1. **Lenis smooth scroll** — Buttery page scrolling, the absolute baseline
2. **Hero entrance timeline** — Hero elements (eyebrow → headline → subheadline → search bar) animate in sequence on page load. This is the user's FIRST impression. Make it cinematic.
3. **Staggered card entrances** — Cards in ALL grids fade + slide up sequentially on scroll (stagger: 0.08-0.15s between cards)
4. **Headline reveals** — Every section headline animates in. Options: fade-up, split-text word-by-word, line-by-line mask reveal, or clip-path reveal
5. **Image parallax** — At least the hero AND two other sections use parallax depth. Images should move at ~0.3-0.5x scroll speed.
6. **Button hover fills** — Buttons animate their background on hover (options: left-to-right wipe, scale fill from center, color shift with ease). Transition duration: 300-400ms.
7. **Card hover lift** — Cards translate up 4-8px and gain a stronger, wider shadow on hover. Add a subtle scale(1.02) for extra polish.
8. **Navbar scroll behavior** — Navbar hides on scroll down, reappears on scroll up. Use backdrop-blur on the navbar background for a frosted-glass effect.
9. **Section transitions** — Sections don't just "appear" — they have a sense of depth. Use opacity + translateY(30-60px) on section content with ScrollTrigger.

### Optional Animations (pick 3-5 per variation — more is better for Awwwards)

- **Stat counter animations** — Numbers count up from 0 when scrolled into view (GSAP + ScrollTrigger). Use easing for the count, not linear.
- **Image reveal wipes** — A colored container (gold or navy) slides away to reveal the image underneath. Very premium.
- **Gold accent line animations** — Thin gold lines or borders draw themselves between sections on scroll
- **Marquee/ticker scroll** — Infinite horizontal scroll for featured neighborhoods, testimonials, or "As seen in" logos
- **Multi-layer parallax hero** — Background image, midground element, foreground text — all moving at different speeds
- **Hover-reveal info on cards** — On hover, a card's image darkens and additional stats/info fade in over it
- **Custom cursor** — Replace the default cursor with a branded circle that scales on hover over interactive elements
- **Section background color transitions** — Background color smoothly transitions as user scrolls between sections (e.g., cream → navy → cream)
- **Map pin pulse animations** — Custom gold circles that pulse/breathe on the interactive map
- **Magnetic buttons** — Buttons that subtly follow the cursor when nearby (GSAP)
- **Text scramble effects** — Headlines or numbers that "scramble" through random characters before settling on final text
- **Scroll progress indicator** — Thin gold line at the top of the page showing scroll progress
- **Parallax text** — Large background text (like neighborhood names) scrolling at different speeds behind content
- **Reveal on scroll with clip-path** — Sections reveal using CSS clip-path animations triggered by scroll

---

## 5. Refero MCP Research Protocol

> **THIS IS STEP ZERO. NOTHING GETS BUILT UNTIL REFERO IS SEARCHED.**
>
> Refero is a curated database of real-world UI/UX screenshots from the world's best products. It is your PRIMARY source of design taste and layout intelligence. Every variation you build should be INFORMED by what the best companies in the world are doing — then adapted to Hello SD's brand.

### How Refero Works (MCP Tools)

You have access to these Refero MCP tools:
- **`refero_search_screens`** — Search for individual page screenshots by type, style, or UI pattern. Returns thumbnails, layout descriptions, color palettes (exact hex codes), typography (font names), UI elements, and UX patterns.
- **`refero_search_flows`** — Search for multi-step user journeys. Returns step-by-step breakdowns with previews.
- **`refero_get_screen`** — Get full details of a specific screen by ID (use after finding interesting results).
- **`refero_get_flow`** — Get full details of a specific flow by ID.

### MANDATORY: Pre-Build Research Phase

**Before writing ANY HTML for a new variation, you MUST complete this research phase.** This is not optional. This is the thing that makes these sites look good.

#### Step 0A: Overall Style Research (run FIRST for each variation)
Search Refero for the overall aesthetic you're targeting. Each variation has a different style direction (see Section 7). Match your searches to that direction.

```
Example for "Coastal Editorial" variation:
  refero_search_screens: "luxury editorial landing page"
  refero_search_screens: "travel magazine web design"
  refero_search_screens: "premium real estate website dark header"

Example for "Digital Nomad Dark" variation:
  refero_search_screens: "dark mode SaaS landing page"
  refero_search_screens: "dark theme dashboard cards"
  refero_search_screens: "tech startup hero section dark"
```

**After this search:** Write down 3-5 specific design decisions you're borrowing:
- Layout structure (e.g., "asymmetric 60/40 hero split like [Company X]")
- Spacing rhythm (e.g., "generous 120px section gaps like [Company Y]")
- Card style (e.g., "borderless image-dominant cards like [Company Z]")
- Animation approach (e.g., "staggered fade-up with 0.1s delay between cards")

#### Step 0B: Section-by-Section Research (run as you build each section)

For EACH major section you're about to code, search Refero first. Here's what to search:

**Homepage:**
| Section | Refero Search Query | What to Study |
|---------|-------------------|---------------|
| Hero | "hero section with search bar" OR "real estate hero" | CTA placement, text hierarchy, image treatment |
| Neighborhoods | "card grid featured locations" OR "destination cards" | Card aspect ratios, hover effects, badge placement |
| Articles | "blog preview section editorial" | Grid vs list layout, metadata display, card proportions |
| YouTube | "video embed section" OR "media showcase" | Play button design, thumbnail treatment, surrounding layout |
| Newsletter | "newsletter signup section" OR "email capture CTA" | Input styling, value proposition placement, trust signals |
| Footer | "footer navigation columns" | Column layout, social icon treatment, legal text placement |

**Explore SD:**
| Section | Refero Search Query | What to Study |
|---------|-------------------|---------------|
| Filter bar | "filter bar with pills" OR "category filter tabs" | Active state design, spacing, mobile behavior |
| Grid | "directory listing filterable grid" | Card density, gutter size, responsive breakpoints |
| Map | "interactive map with listings" | Map-to-content relationship, pin design, panel layout |

**Search Homes:**
| Section | Refero Search Query | What to Study |
|---------|-------------------|---------------|
| Search form | "property search advanced form" | Field grouping, dropdown design, submit button prominence |
| Listings | "property listing card grid" | Price display, stat pills, image carousel patterns |
| Save CTA | "save search CTA" OR "account creation prompt" | Urgency without pressure, benefit-focused copy |

**Things To Do:**
| Section | Refero Search Query | What to Study |
|---------|-------------------|---------------|
| Content grid | "lifestyle blog grid" OR "magazine content grid" | Mixed card sizes, emoji/icon integration, hover states |
| Video section | "YouTube channel embed" OR "video gallery" | Custom player chrome, grid vs carousel, title placement |

**Articles:**
| Section | Refero Search Query | What to Study |
|---------|-------------------|---------------|
| Article list | "blog listing page" OR "article feed with sidebar" | Scanability, featured vs regular, metadata density |
| Sidebar | "blog sidebar newsletter" | Sticky behavior, tag cloud design, signup form |

**About:**
| Section | Refero Search Query | What to Study |
|---------|-------------------|---------------|
| Bio hero | "founder story page" OR "about personal brand" | Photo treatment, text flow, warmth vs authority balance |
| Stats | "stats counter row" OR "credibility metrics" | Number sizing, label placement, animation triggers |
| Values cards | "feature cards icon" OR "why choose us section" | Icon vs emoji, card density, visual weight balance |

**Neighborhood Template:**
| Section | Refero Search Query | What to Study |
|---------|-------------------|---------------|
| Hero banner | "location page hero" OR "neighborhood hero full width" | Overlay opacity, tag pills, breadcrumb placement |
| Content article | "long form content with sidebar" | Text width, pull quotes, stat sidebar stickiness |
| Listings | "property listing grid neighborhood" | Card count per row, load-more pattern, price prominence |

### How to Apply Refero Findings

1. **Extract the pattern, not the pixel** — You're looking for layout structures, spacing ratios, and hierarchy decisions. NOT copying exact designs.
2. **Translate to Hello SD's palette** — Every Refero finding gets recolored into navy/gold/cream. But you CAN introduce subtle new tones if the Refero reference inspires it (e.g., a dusty sage green or warm terracotta as a tertiary accent).
3. **Mix 2-3 references per section** — Don't just clone one reference. Take the layout from one, the typography rhythm from another, and the animation approach from a third.
4. **Each variation MUST use DIFFERENT Refero results** — If you used "Airbnb-style cards" for Variation 1, use "Apple-style minimal cards" for Variation 2. This is how we get 10 genuinely distinct sites.
5. **Check the box** — After completing each section, mentally check it off. Did the Refero research actually change how you built it? If you built it the same way you would have without Refero, you didn't use it enough.

### Creative Freedom Within the Refero Process

You are NOT constrained to only what Refero shows you. Refero is your starting point, your taste-maker, your "what does world-class look like for this type of section." From there, you have FULL creative freedom to:
- Invent new layout combinations Refero didn't show
- Introduce animation ideas beyond what you saw
- Push the design further than any single reference
- Mix unexpected styles (e.g., brutalist typography with organic shapes)
- Create entirely new component patterns inspired by but not found in Refero

The goal is: **Refero-informed, creatively original, Hello SD branded.**

---

## 6. Page-by-Page Copy & Structure

---

### PAGE 1: HOMEPAGE

The front door. Media company feel. Hero + search + content preview sections.

#### Section 1.1: Navigation Bar
```
Links: Home | Explore SD | Search Homes | Things To Do | Articles | About
Logo: Hello San Diego (hello-sd-logo.png)
CTA Button (optional): "Schedule a Call" or "Get In Touch"
```

#### Section 1.2: Hero
```
Eyebrow: SAN DIEGO'S LOCAL SOURCE
Headline: Your Guide to Life in San Diego
Subheadline: Neighborhoods, homes, local eats, hidden beaches, and everything in between — curated by someone who actually lives here.
Search bar placeholder: Search by neighborhood, zip, or address...
Button: SEARCH
Background: Full-width photo/video of San Diego skyline, coastline, or lifestyle scene
```

#### Section 1.3: Featured Neighborhoods (3-4 cards)
```
Section eyebrow: EXPLORE
Section headline: Find Your San Diego Neighborhood

Card 1 — La Jolla
  Image: Aerial or coastal view of La Jolla Cove
  Tag: Coastal
  Title: La Jolla
  Stat: Median $2.4M+
  Teaser: Coastal luxury meets California cool. World-class beaches, fine dining, and sunset views that never get old.

Card 2 — North Park
  Image: Walkable street scene, murals, craft beer
  Tag: Urban
  Title: North Park
  Stat: Median $875K
  Teaser: Craft beer, street art, and the best tacos in the city. Walkable, vibrant, and unapologetically cool.

Card 3 — Coronado
  Image: Hotel del Coronado or Coronado Beach
  Tag: Island
  Title: Coronado
  Stat: Median $2.1M+
  Teaser: Island vibes minutes from downtown. Pristine beaches, tree-lined streets, and a community that feels like a small town.

Card 4 — Encinitas (optional)
  Image: Moonlight Beach or Swami's
  Tag: North County
  Title: Encinitas
  Stat: Median $1.8M
  Teaser: Surf culture, farmers markets, and small-town charm 30 minutes north. This is where laid-back California lives.

CTA Link: Explore All Neighborhoods →
```

#### Section 1.4: Latest Articles (3 cards)
```
Section eyebrow: FROM THE BLOG
Section headline: What's New in San Diego

Article 1:
  Category badge: Real Estate
  Title: San Diego Home Prices: What Buyers Need to Know in 2026
  Teaser: The market is shifting. Here's what rising inventory and stable rates mean for your buying power.
  Meta: William · Feb 12, 2026 · 8 min read

Article 2:
  Category badge: Neighborhoods
  Title: Living in Encinitas: The Complete Guide
  Teaser: Surf culture, farmers markets, and small-town charm. Here's what it's really like to live here.
  Meta: William · Feb 9, 2026 · 10 min read

Article 3:
  Category badge: Things To Do
  Title: Best Beaches for Families in San Diego County
  Teaser: Calm waters, lifeguards, and clean facilities — the beaches where you'll actually want to spend the day with kids.
  Meta: William · Feb 7, 2026 · 5 min read

CTA Link: Read All Articles →
```

#### Section 1.5: YouTube Feature
```
Section eyebrow: ON YOUTUBE
Section headline: Explore San Diego With Me
Description: Every week I take you inside a different San Diego neighborhood — the streets, the food, the people, the vibe. No scripts. No stock footage. Just real San Diego.
Video embed: Placeholder for YouTube video (custom play button overlay)
CTA: Subscribe on YouTube →
Channel stats (optional): 15K+ subscribers · 200+ videos
```

#### Section 1.6: Mid-Page Search CTA
```
Headline: Ready to Find Your Home?
Subheadline: Browse active MLS listings across every San Diego neighborhood. Updated daily.
Search bar: Neighborhood, city, or zip...
Button: Search Homes
```

#### Section 1.7: Newsletter Signup
```
Headline: The Weekly SD Edit
Subheadline: Local tips, new listings, neighborhood deep-dives, and things to do — delivered to your inbox every Friday. No spam, just good stuff.
Input placeholder: your@email.com
Button: Subscribe
Small print: Join 2,000+ San Diegans who start their weekend with us.
```

#### Section 1.8: Footer
```
Column 1 — Brand
  Logo
  "Your guide to life in San Diego."
  Social icons: YouTube, Instagram, TikTok, LinkedIn

Column 2 — Explore
  La Jolla
  North Park
  Coronado
  Encinitas
  All Neighborhoods

Column 3 — Resources
  Search Homes
  Things To Do
  Articles
  About William
  Contact

Column 4 — Legal
  Privacy Policy
  Terms of Use
  DRE License #01234567

Bottom bar: © 2026 Hello San Diego. All rights reserved.
```

---

### PAGE 2: EXPLORE SD — NEIGHBORHOODS HUB

#### Section 2.1: Hero
```
Eyebrow: NEIGHBORHOODS
Headline: Explore San Diego
Subheadline: From coastal villages to urban hotspots — find the neighborhood that fits your lifestyle.
```

#### Section 2.2: Filter Bar
```
Filters:
  Region: All Regions | Coastal | Urban | North County | South County
  Price: Under $800K | $800K–$1.5M | $1.5M+
  Vibe (optional): Family-Friendly | Nightlife | Beach | Walkable | Quiet

Behavior: JavaScript filters that show/hide cards in the grid below. No page reload.
```

#### Section 2.3: Neighborhood Grid (6-8 cards)
```
Card template:
  - Full-width image (top)
  - Neighborhood name
  - Median price · Region tag
  - 2-3 sentence description
  - "Explore →" link

Cards:

La Jolla · Median: $2.4M+ · Coastal
Coastal luxury with world-class beaches, fine dining, and the iconic Cove. High-end real estate meets laid-back California living.

North Park · Median: $875K · Urban
Craft beer, walkable streets, and a thriving arts scene. Perfect for young professionals who want urban energy with neighborhood charm.

Coronado · Median: $2.1M+ · Island
Island living minutes from downtown. Historic Hotel Del, pristine beaches, and a tight-knit community feel that's hard to find anywhere else.

Encinitas · Median: $1.8M · North County
Surf culture, farmers markets, and the kind of sunset that makes you forget you have a mortgage. Small-town California at its best.

Pacific Beach · Median: $1.1M · Coastal
Boardwalk living, beach bars, and an energy that never slows down. PB is where San Diego's social scene meets the sand.

Hillcrest · Median: $750K · Urban
Colorful, inclusive, and full of character. Great restaurants, walkable streets, and some of the best people-watching in the city.

Del Mar · Median: $3.2M+ · Coastal
Horse racing, ocean bluffs, and understated luxury. Del Mar is where affluence meets tranquility.

University Heights · Median: $825K · Urban
Quiet tree-lined streets with easy access to everything. A hidden gem for buyers who want urban convenience without the noise.
```

#### Section 2.4: Interactive Map
```
Full-width Google Map or Mapbox embed
- Custom styled to match brand colors (cream land, muted water, gold pins)
- Each neighborhood has a clickable polygon or marker
- Click jumps to that neighborhood's page
- Custom gold pulse markers
- Legend showing regions by color
Caption: Click any neighborhood to explore homes, restaurants, and local guides.
```

#### Section 2.5: CTA
```
Headline: Not Sure Where to Start?
Subheadline: Tell me what you're looking for — budget, vibe, commute — and I'll recommend the perfect neighborhood for you.
Button: Chat With William →
```

---

### PAGE 3: SEARCH HOMES — MLS/IDX INTEGRATION

#### Section 3.1: Hero / Search Widget
```
Headline: Find Your San Diego Home
Subheadline: Browse every active listing on the MLS. Updated in real time.

Search form fields:
  - Neighborhood, city, or zip (text input)
  - Min price (dropdown)
  - Max price (dropdown)
  - Beds (dropdown: Any, 1+, 2+, 3+, 4+, 5+)
  - Baths (dropdown: Any, 1+, 2+, 3+)
  - Property type (dropdown: Any, Single Family, Condo, Townhouse, Multi-Family)
  - Button: Search Homes
```

#### Section 3.2: Active Listings Grid (mock data)
```
Listing 1:
  Image: Modern home exterior
  Price: $1,250,000
  Address: 2348 University Ave, North Park
  Stats: 3 bd · 2 ba · 1,680 sqft
  Status badge: Active

Listing 2:
  Image: Craftsman bungalow
  Price: $875,000
  Address: 4521 Park Blvd, University Heights
  Stats: 2 bd · 2 ba · 1,120 sqft
  Status badge: Active

Listing 3:
  Image: Luxury coastal home
  Price: $2,400,000
  Address: 7824 Eads Ave, La Jolla
  Stats: 4 bd · 3 ba · 2,850 sqft
  Status badge: Active

Listing 4:
  Image: Beach condo
  Price: $625,000
  Address: 3940 Gresham St #224, Pacific Beach
  Stats: 1 bd · 1 ba · 720 sqft
  Status badge: Active

Listing 5:
  Image: Spanish-style villa
  Price: $1,875,000
  Address: 1610 Sunset Cliffs Blvd, Ocean Beach
  Stats: 3 bd · 2.5 ba · 2,100 sqft
  Status badge: Active

Listing 6:
  Image: Modern townhome
  Price: $950,000
  Address: 827 Fern Glen, Encinitas
  Stats: 3 bd · 2.5 ba · 1,450 sqft
  Status badge: Active
```

#### Section 3.3: Save Search CTA
```
Headline: Never Miss a Listing
Subheadline: Create a free account to save your favorite homes and get instant email alerts when new properties hit the market in your target neighborhoods.
Button: Create Free Account
Secondary link: How saved searches work →
Icon/illustration: Bell or notification motif
```

---

### PAGE 4: THINGS TO DO — LIFESTYLE GUIDES

#### Section 4.1: Hero
```
Eyebrow: LOCAL GUIDES
Headline: Things To Do in San Diego
Subheadline: Beaches, breweries, hikes, restaurants, and hidden gems — your guide to living like a local.
```

#### Section 4.2: Category Filter
```
Filter pills/tabs:
  All | Restaurants | Beaches | Breweries | Hiking | Events | Coffee Shops
Behavior: JavaScript toggle filters on the content grid below
```

#### Section 4.3: Content Grid (6 cards)
```
Card 1:
  Emoji/icon: 🌮
  Category: Food & Drink
  Title: The 10 Best Taco Shops in San Diego (According to Locals)
  Teaser: From Lucha Libre to Tacos El Gordo, here's where San Diegans actually go for carne asada.
  Meta: Feb 10, 2026 · 5 min read

Card 2:
  Emoji/icon: 🏖️
  Category: Beaches
  Title: 5 Secret Beaches You've Never Heard Of
  Teaser: Skip the tourists. These hidden gems require a short hike but reward you with empty sand and zero crowds.
  Meta: Feb 8, 2026 · 4 min read

Card 3:
  Emoji/icon: 🍺
  Category: Breweries
  Title: North Park Brewery Crawl: A Perfect Saturday Route
  Teaser: Hit 6 breweries in one walkable afternoon. Here's the route, ranked by beer quality and vibes.
  Meta: Feb 5, 2026 · 6 min read

Card 4:
  Emoji/icon: 🥾
  Category: Hiking
  Title: Torrey Pines to Potato Chip Rock: 7 Hikes You Have to Do
  Teaser: From coastal bluffs to inland peaks, these are the trails that make San Diego hikers obsessed.
  Meta: Feb 3, 2026 · 7 min read

Card 5:
  Emoji/icon: ☕
  Category: Coffee Shops
  Title: Where to Work Remotely in San Diego: Best Cafes with WiFi
  Teaser: Great coffee, solid WiFi, and enough outlets to keep your laptop alive all day. Here's the remote worker's guide.
  Meta: Jan 28, 2026 · 5 min read

Card 6:
  Emoji/icon: 🎶
  Category: Events
  Title: San Diego Events Calendar: What's Happening This Month
  Teaser: Concerts, food festivals, art walks, and outdoor markets — here's what's on the calendar right now.
  Meta: Updated monthly
```

#### Section 4.4: YouTube Video Section
```
Section headline: Latest YouTube Videos
Description: Every week I explore a different side of San Diego. Subscribe to follow along.
Video embeds: 3-4 YouTube video placeholders with custom play buttons
CTA: Visit Channel → (links to YouTube)
```

#### Section 4.5: Strategic Insight CTA
```
Callout box (styled differently — gold border or accent):
Title: Why This Page Matters
Body: People searching "best breweries North Park" are likely relocating or considering a move. They land on the brewery guide, see you're the local expert, then click over to your North Park neighborhood page. That's how content funnels to real estate.
(Note: This is for the wireframe/internal reference — can be hidden or shown as a subtle "How this works" tooltip in production)
```

---

### PAGE 5: ARTICLES — BLOG & CONTENT HUB

#### Section 5.1: Hero
```
Eyebrow: BLOG
Headline: Articles & Insights
Subheadline: Everything you need to know about San Diego real estate, neighborhoods, and local life. New stories every week.
```

#### Section 5.2: Category Tabs
```
Tabs: All Articles | Real Estate | Neighborhoods | Things To Do | San Diego News
Behavior: JavaScript tab switching filters the article feed below
```

#### Section 5.3: Article Feed (6 articles)
```
Article 1:
  Category: Real Estate
  Icon: 🏡
  Title: San Diego Home Prices: What Buyers Need to Know in 2026
  Teaser: The market is shifting. Here's what rising inventory and stable rates mean for your buying power right now.
  Author: William · Feb 12, 2026 · 8 min read

Article 2:
  Category: Neighborhoods
  Icon: 📍
  Title: Living in Encinitas: The Complete Guide
  Teaser: Surf culture, farmers markets, and small-town charm 30 minutes north of downtown. Here's what it's really like.
  Author: William · Feb 9, 2026 · 10 min read

Article 3:
  Category: Things To Do
  Icon: 🌊
  Title: Best Beaches for Families in San Diego County
  Teaser: Calm waters, lifeguards, and clean facilities — here are the beaches where you'll actually want to spend the day with kids.
  Author: William · Feb 7, 2026 · 5 min read

Article 4:
  Category: Real Estate
  Icon: 📊
  Title: Should You Buy or Rent in San Diego? A 2026 Breakdown
  Teaser: We ran the numbers. Here's when buying makes sense, when renting wins, and what most people get wrong.
  Author: William · Feb 4, 2026 · 7 min read

Article 5:
  Category: Neighborhoods
  Icon: 🏘️
  Title: North Park vs. South Park: Which One's Right for You?
  Teaser: They're next to each other on the map but worlds apart in vibe. Here's the honest comparison.
  Author: William · Feb 1, 2026 · 6 min read

Article 6:
  Category: San Diego News
  Icon: 📰
  Title: New Trolley Extension Changes the Game for East County Commuters
  Teaser: The MTS expansion just made Santee and La Mesa way more accessible. Here's what it means for home values.
  Author: William · Jan 29, 2026 · 4 min read
```

#### Section 5.4: Sidebar (desktop) or Bottom Section (mobile)
```
Popular Topics (tag cloud or list):
  La Jolla Real Estate
  North Park Living
  First-Time Homebuyer Tips
  San Diego Market Trends
  Coastal vs. Urban Living
  Del Mar Homes

Newsletter:
  Headline: Get new articles delivered every Friday.
  Input: your@email.com
  Button: Subscribe
```

---

### PAGE 6: ABOUT WILLIAM

#### Section 6.1: Hero with Photo
```
Image: Professional but approachable photo of William (placeholder: use a warm, friendly headshot area)
Greeting: Hi, I'm William
Bio paragraph 1: I've been a San Diego real estate broker for 12 years, helping hundreds of families find their perfect neighborhood in this incredible city. But before I ever sold a home, I fell in love with San Diego as a place — the beaches, the food, the people, the laid-back California vibe that somehow coexists with a thriving tech and biotech scene.
Bio paragraph 2: That's why I started Hello San Diego. I wanted to build something bigger than a real estate business — a media company that helps people discover, understand, and fall in love with San Diego the way I did.
```

#### Section 6.2: Stats / Credibility
```
Stat 1: 500+ | Homes Sold
Stat 2: 12 | Years in SD
Stat 3: $200M+ | Transaction Volume
(Animate numbers counting up on scroll)
```

#### Section 6.3: Why Work With Me (4 cards or sections)
```
Card 1:
  Icon: 🎬 (or camera icon)
  Title: Video-First Approach
  Body: Every neighborhood I recommend, I've filmed. You'll see exactly what life looks like in La Jolla, North Park, Encinitas — not through stock photos, but through real walkthroughs and honest commentary.

Card 2:
  Icon: 📍 (or map pin icon)
  Title: Hyperlocal Knowledge
  Body: I don't just know the market — I know which North Park coffee shop has the best cortado, where to park at Moonlight Beach, and which Hillcrest streets get the best sunset views. That's the kind of intel that helps you buy the right home.

Card 3:
  Icon: 🤝 (or handshake icon)
  Title: No Pressure, Ever
  Body: Real estate is a huge decision. I'm here to educate, guide, and answer questions — not to push you into a sale before you're ready. My job is to help you make the best decision for your life, not hit a quota.

Card 4:
  Icon: 📧 (or lightning/chat icon)
  Title: Always Responsive
  Body: When you reach out, I respond. Usually within an hour. Real estate moves fast in San Diego, and I make sure my clients never miss an opportunity because I was slow to reply.
```

#### Section 6.4: YouTube CTA
```
Headline: Follow Along on YouTube
Subheadline: New neighborhood tours, market updates, and local guides every week.
Video embed or channel preview thumbnail
Button: Subscribe Now →
```

#### Section 6.5: Contact CTA
```
Headline: Let's Talk
Subheadline: Whether you're thinking about buying, selling, or just exploring your options — I'd love to help. Reach out and let's start a conversation.
Button 1: Schedule a Call
Button 2: Send a Message
```

---

### PAGE 7: NEIGHBORHOOD PAGE TEMPLATE (La Jolla as example)

#### Section 7.1: Hero Banner
```
Background: Full-width real photo of neighborhood
Tags: Coastal · North San Diego
Headline: La Jolla
Subheadline: Coastal luxury, world-class beaches, and California living at its finest
(H1 in actual HTML: "Homes for Sale in La Jolla" for SEO, visually displayed as "La Jolla")
```

#### Section 7.2: Living Guide Article
```
Title: Living in La Jolla: The Complete Guide
Content outline (1,500-2,000 words covering):
  • What It's Like to Live Here — The vibe is upscale but not uptight. You'll find Nobel Prize winners at the same coffee shop as surfers. It's a place where wealth and nature coexist in a way that feels uniquely Californian.
  • Restaurants & Dining — George's at the Cove for ocean-view fine dining, El Pescador Fish Market for the freshest catch, The Taco Stand for casual street tacos, Herringbone for date night.
  • Things To Do — Kayaking at La Jolla Cove, hiking Torrey Pines, exploring the tide pools at Scripps, shopping along Prospect Street, catching sunset at Windansea Beach.
  • Schools — La Jolla Elementary (9/10), Muirlands Middle School, La Jolla High School, Bishop's School (private), UCSD nearby.
  • Commute & Transportation — 20 min to downtown, 15 min to UTC/Sorrento Valley tech corridor, limited public transit (car recommended), parking can be brutal in summer.
  • Pros & Cons — PRO: Stunning natural beauty, excellent schools, world-class dining. CON: Expensive (median $2.4M+), summer tourist traffic, limited nightlife, parking.
  • Who Should Live Here — Established professionals, families who value education and outdoor lifestyle, retirees who want an active community, anyone who can't live without ocean views.

Quick Stats sidebar:
  Median Home Price: $2.4M
  Avg. Days on Market: 42
  Active Listings: 78
  Walk Score: 72
  Population: ~42,000

Contact CTA: "Have Questions? I've helped dozens of families find homes in La Jolla. Let's talk." → Contact William
```

#### Section 7.3: YouTube Video Embed
```
Embed: Living in La Jolla: Full Neighborhood Tour
Description: Watch the full video breakdown on YouTube
Custom play button with gold accent
```

#### Section 7.4: Active Listings in La Jolla
```
Section headline: La Jolla Homes for Sale
Subheadline: Browse 78 active MLS listings in La Jolla
Grid: 4-6 listing cards (same format as Search Homes page)
CTA: View All La Jolla Listings →
```

#### Section 7.5: Nearby Neighborhoods
```
3 cards linking to adjacent neighborhoods:
  Pacific Beach | Del Mar | Encinitas
Label: Explore Nearby →
```

#### Section 7.6: Related Articles
```
2-3 article cards tagged "La Jolla":
  Article 1: Best Beaches in La Jolla: Local's Guide (Things To Do · Feb 10, 2026)
  Article 2: Where to Eat in La Jolla: 12 Must-Try Spots (Food & Drink · Feb 5, 2026)
```

---

## 7. 10 Design Variation Directions

Each variation MUST include ALL 7 pages above in a single `index.html` file, using internal anchor links for navigation. Each variation gets its own folder.

---

### Variation 1: "Coastal Editorial" → `004/index.html`
- **Vibe:** Sophisticated, airy, high-end travel magazine (Conde Nast Traveler meets Dwell)
- **Typography:** Playfair Display + Inter
- **Layout:** Asymmetric grids, large hero images with overlaid text, lots of whitespace
- **Cards:** Elevated white with soft shadows, generous padding
- **Nav:** Classic topbar with gold underline on active link
- **Hero:** Full-bleed photo with centered text overlay and subtle dark gradient
- **Color emphasis:** Heavy cream backgrounds, gold accents on CTAs only
- **Animations:** Elegant fades, slow parallax, word-by-word headline reveals
- **Unique touch:** Editorial pull-quotes between sections, thin gold divider lines

### Variation 2: "Golden Hour Minimalist" → `005/index.html`
- **Vibe:** Warm, clean, calm — Apple-level restraint with a California warmth
- **Typography:** DM Serif Display + DM Sans
- **Layout:** Simple centered layouts, generous spacing, single-column content areas
- **Cards:** Outlined cards with 1px border, transparent background, cream fill on hover
- **Nav:** Minimal floating pill navbar (like Linear) with few links + hamburger
- **Hero:** Clean text-only hero with subtle background gradient (cream to white)
- **Color emphasis:** Almost monochrome cream/white with gold used extremely sparingly
- **Animations:** Minimal — subtle fades only, very fast transitions
- **Unique touch:** Typography-driven design, oversized headlines, dramatic whitespace

### Variation 3: "SoCal Modern" → `006/index.html`
- **Vibe:** Designer-forward, confident, slightly tech-inspired (like Stripe meets Airbnb)
- **Typography:** Fraunces + Plus Jakarta Sans
- **Layout:** Bento grid on homepage, overlapping elements, geometric accents
- **Cards:** Rounded corners (12px), subtle glass morphism with backdrop-blur
- **Nav:** Bold centered logo with navigation split on either side
- **Hero:** Split-screen — stunning photo left, text + search right
- **Color emphasis:** Navy used more prominently, gold as secondary
- **Animations:** Crisp, snappy GSAP timelines, card entrance with slight rotation
- **Unique touch:** Geometric shapes as decorative elements, gradient text on headlines

### Variation 4: "The Local's Guide" (Warm Bohemian) → `007/index.html`
- **Vibe:** Approachable, handcrafted, authentic — like a local zine went digital
- **Typography:** Recoleta + Work Sans
- **Layout:** Organic, slightly irregular grids, mixed card sizes, cozy spacing
- **Cards:** Warm backgrounds with rounded corners (16px), no shadows, soft borders
- **Nav:** Friendly topbar with rounded nav pills and active state fill
- **Hero:** Warm photo with a polaroid-frame aesthetic, handwritten-style eyebrow
- **Color emphasis:** Warmest palette — heavier gold tones, earth browns mixed in
- **Animations:** Playful bounces, staggered pop-ins, gentle wobbles on hover
- **Unique touch:** Hand-drawn icon style, cursive accent text, postcard-like section breaks

### Variation 5: "Sun-Drenched Brutalism" → `008/index.html`
- **Vibe:** Bold, high-fashion, unconventional — makes a statement
- **Typography:** Bitter + Rubik
- **Layout:** Intentionally breaking the grid, overlapping text over images, extreme sizing contrast
- **Cards:** Hard drop shadows (no blur), thick borders, high contrast
- **Nav:** Fixed sidebar navigation (desktop) / bottom bar (mobile)
- **Hero:** Massive full-screen image with huge typography overlaid, high saturation
- **Color emphasis:** High contrast — deep navy against bright gold, minimal cream
- **Animations:** Hard cuts, fast wipes, content sliding in from edges
- **Unique touch:** Monospace text for metadata, exposed grid lines, raw aesthetic

### Variation 6: "Pacific Calm" (Organic Modern) → `009/index.html`
- **Vibe:** Serene, trustworthy, spa-like — the real estate equivalent of a deep breath
- **Typography:** Cormorant Garamond + Nunito Sans
- **Layout:** Soft, flowing sections with gentle curves, no hard edges
- **Cards:** Very rounded corners (20px), subtle cream-to-white gradients, no borders
- **Nav:** Transparent navbar that fills with cream background on scroll
- **Hero:** Soft-focus beach photo with frosted glass text container
- **Color emphasis:** Ocean blue (`#1a7a9a`) introduced alongside gold, serene palette
- **Animations:** Very slow, fluid — 800ms+ transitions, gentle parallax, breathing effects
- **Unique touch:** Wave-shaped section dividers (SVG), organic blob shapes as backgrounds

### Variation 7: "Digital Nomad Dark" → `010/index.html`
- **Vibe:** Tech-forward, premium, sleek — for the younger affluent buyer (Linear meets Vercel)
- **Typography:** Spectral + Manrope
- **Layout:** Dark backgrounds with bento grids, card-heavy, dashboard-like
- **Cards:** Dark navy cards with subtle lighter borders, gold text accents, glow on hover
- **Nav:** Slim floating topbar with backdrop blur, gold active indicator
- **Hero:** Dark navy background with glowing gold gradient text, no image
- **Color emphasis:** Dark-mode-first — navy primary, gold pops intensely against dark
- **Animations:** Glowing effects, border animations, neon-style gold highlights
- **Unique touch:** Code-style metadata (monospace), terminal-inspired search bar, glow effects

### Variation 8: "Retro California" → `011/index.html`
- **Vibe:** Nostalgic, fun, 70s California vibes — warm and groovy
- **Typography:** Libre Baskerville + Source Sans 3
- **Layout:** Vintage magazine layouts, 3-column grids, badge-heavy design
- **Cards:** Rounded with warm amber/tan borders, cream fills, retro badge labels
- **Nav:** Thick topbar with pill-shaped nav items, vintage color blocking
- **Hero:** Stylized photo with warm color filter, retro rounded search bar
- **Color emphasis:** Expanded warm palette — mustard, terracotta, sage green introduced
- **Animations:** Smooth slide-ins, vintage film-reel transitions, slight image grain filter
- **Unique touch:** Sunset gradient accents, retro icons, rounded everything

### Variation 9: "Architectural Digest" → `012/index.html`
- **Vibe:** Ultra-luxury, gallery-like — the UI disappears so the content breathes
- **Typography:** Lora + Poppins
- **Layout:** Massive full-width images, minimal text, gallery-style scrolling
- **Cards:** Borderless, image-dominant with text overlay on dark gradient
- **Nav:** Ultra-minimal — logo + hamburger only, slide-out full-screen menu
- **Hero:** Stunning full-screen architectural photo, tiny centered text
- **Color emphasis:** Nearly monochrome — charcoal/cream with gold on micro-details only
- **Animations:** Dramatic image reveals (wipe/mask), ultra-smooth parallax, cinematic
- **Unique touch:** Full-screen image transitions between sections, gallery lightbox effects

### Variation 10: "Interactive Storyteller" → `013/index.html`
- **Vibe:** Immersive, narrative-driven — the homepage is a scroll-driven experience
- **Typography:** Merriweather + Lato
- **Layout:** Scrollytelling format — content transforms as you scroll, pinned sections
- **Cards:** Standard elevated style but with scroll-triggered micro-animations per card
- **Nav:** Scroll progress indicator bar + minimal fixed nav
- **Hero:** Multi-layered parallax with depth — background, midground, foreground text
- **Color emphasis:** Full palette utilization — navy, gold, cream, ocean, sunset all appear
- **Animations:** Most animation-heavy — pinned scroll sections, content morphing, timeline reveals
- **Unique touch:** Scroll progress bar, "chapter" markers for each page section, pinned stats

---

## 8. Ralph Loop Execution Protocol

### How the Ralph Loop Should Work

Each iteration of the Ralph loop creates ONE complete variation. The loop runs 10 times total. Each variation MUST look like it could win an Awwwards Honorable Mention.

### Per-Iteration Steps

```
╔══════════════════════════════════════════════════════════════╗
║  ITERATION {N} — Building Variation "{Name}" → folder {NNN}/ ║
╚══════════════════════════════════════════════════════════════╝

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 0: REFERO RESEARCH (DO THIS FIRST — NOTHING ELSE UNTIL DONE)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This is the most important step. The quality of the entire site depends on this research phase.

  □ Read this variation's style direction from Section 7
  □ Search Refero for the OVERALL aesthetic:
    → refero_search_screens: "{variation style} landing page" (e.g., "luxury editorial landing page")
    → refero_search_screens: "{variation style} web design" (e.g., "dark mode premium web design")
    → Get 2-3 screen details with refero_get_screen for the best matches
  □ Search Refero for KEY SECTIONS:
    → refero_search_screens: "hero section {style keyword}" (study hero layouts)
    → refero_search_screens: "card grid {style keyword}" (study card patterns)
    → refero_search_screens: "{style keyword} navigation" (study nav patterns)
    → refero_search_screens: "footer {style keyword}" (study footer patterns)
  □ Search Refero for SPECIFIC COMPONENTS you want to nail:
    → refero_search_screens: "newsletter signup {style}" (CTA patterns)
    → refero_search_screens: "filter bar {style}" (filter UX)
    → refero_search_screens: "stats section {style}" (credibility display)
  □ WRITE DOWN your design decisions based on Refero findings:
    → Layout structure: _______________
    → Spacing rhythm: _______________
    → Card style: _______________
    → Animation approach: _______________
    → Unique detail to borrow: _______________

  ⚠️ DO NOT proceed to Step 1 until you have searched Refero AT LEAST 6 times
     and documented your design decisions.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 1: SETUP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  □ Create folder {NNN}/
  □ Create index.html with boilerplate:
    → Tailwind CSS CDN
    → GSAP + ScrollTrigger CDN
    → Lenis smooth scroll CDN
    → Iconify CDN
    → Google Fonts for this variation's typography pairing
  □ Configure Tailwind with this variation's color palette (extend defaults)
  □ Add Lenis CSS reset styles
  □ Add custom scrollbar styling (match the design)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 2: BUILD — HOMEPAGE (use copy from Section 6)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Before each section: glance at your Refero notes from Step 0.

  □ Navigation bar (MUST include ../hello-sd-logo.png, sized properly)
  □ Homepage hero (cinematic, the first thing people see — make it stunning)
  □ Featured neighborhoods grid (cards with hover effects)
  □ Latest articles section (editorial layout)
  □ YouTube feature section (custom play button, not default embed)
  □ Mid-page search CTA (branded, not generic)
  □ Newsletter signup (benefit-driven, visually distinct)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 3: BUILD — INNER PAGES (use copy from Section 6)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  For each page section: search Refero AGAIN if unsure about layout.

  □ EXPLORE SD — hero + filter bar + neighborhood grid + map placeholder + CTA
  □ SEARCH HOMES — search widget + listings grid + save search CTA
  □ THINGS TO DO — hero + category filter pills + content grid + video section
  □ ARTICLES — hero + category tabs + article feed + sidebar/bottom section
  □ ABOUT — hero with photo + stats (animated counters) + why work with me cards + YouTube CTA + contact CTA
  □ NEIGHBORHOOD TEMPLATE — hero banner + living guide article + video + listings + nearby neighborhoods + related articles
  □ Footer (MUST include ../hello-sd-logo.png, social icons, all nav links)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 4: ANIMATIONS (Awwwards-level smooth)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  □ Initialize Lenis smooth scroll (use the exact code from Section 4)
  □ Connect Lenis to GSAP ScrollTrigger
  □ Hero entrance timeline (eyebrow → headline → sub → search, sequenced)
  □ ALL card grids: staggered fade-up entrance on scroll
  □ ALL section headlines: animate in on scroll
  □ Image parallax on hero + at least 2 other sections
  □ Button hover fill animations (300-400ms ease)
  □ Card hover: translateY(-4px) + scale(1.02) + shadow increase
  □ Navbar scroll behavior (hide/show or backdrop-blur fill)
  □ Stat counter animations (About page — numbers count up)
  □ 3-5 variation-specific animations from Section 7

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 5: FUNCTIONALITY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  □ Neighborhood filter (Explore SD) — JS filters cards by region AND price
  □ Article category tabs — JS filters article feed by category
  □ Things To Do category filter — JS filters content grid by category
  □ Internal anchor navigation — all nav links scroll to correct section
  □ Active nav link highlighting based on scroll position (optional but nice)
  □ Mobile hamburger menu (if design calls for it)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 6: POLISH & VERIFY (CODE REVIEW — NO PLAYWRIGHT)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ⚠️ DO NOT use Playwright or browser automation. Review the code directly.

  □ Read the finished HTML — verify all 7 page sections exist with correct IDs
  □ Verify all copy matches Section 6 EXACTLY (spot-check headlines, teasers, stats)
  □ Verify Hello SD logo: <img src="../hello-sd-logo.png"> exists in navbar AND footer
  □ Verify Lenis is initialized with correct config and connected to GSAP
  □ Verify GSAP ScrollTrigger animations are set up for all card grids and headlines
  □ Verify hero entrance timeline exists and fires on DOMContentLoaded/load
  □ Verify filter JS: check that click handlers exist, filtering logic is correct
  □ Verify nav anchors: all href="#section-id" values match actual section IDs
  □ Verify responsive classes: check for mobile breakpoints (sm:, md:, lg:) on key sections
  □ Verify hover states: check for hover: classes on all interactive elements
  □ Verify Tailwind config: colors, fonts, and custom values are properly defined
  □ Verify no broken image URLs — all Unsplash URLs are well-formed
  □ The overall code quality: clean, organized, well-structured HTML
  □ Mark iteration as COMPLETE ✓
```

### Important Notes for the Loop

1. **Each variation is a SINGLE `index.html` file** — all 7 pages are sections within one long page, connected by anchor links in the nav
2. **Use the EXACT copy from Section 6** — don't improvise on the text. The words are already written and friendly/bubbly. Your job is to make them LOOK incredible.
3. **Each variation MUST feel distinctly different** — if you squint at two variations and they look the same, you've failed. Different layouts, different card styles, different animation approaches, different overall feel.
4. **Hello SD Logo:** `../hello-sd-logo.png` — MUST appear in every navbar and footer. Give it room. Don't squish it.
5. **Images:** Use high-quality Unsplash images for EVERYTHING — hero backgrounds, neighborhood photos, listing images, article thumbnails, about page headshot. Each variation should pick different hero imagery that fits its aesthetic. Unsplash URLs should use `?w=1200` or `?w=800` for proper sizing.
6. **JavaScript:** Filter functionality must ACTUALLY work — no fake buttons, no non-functional UI.
7. **File size target:** 30-80KB per file (similar to existing sites but may be larger due to more sections).
8. **Quality over speed:** Each variation should be production-quality. If it looks like a draft, don't move on.
9. **Refero is your taste-maker:** EVERY iteration starts with Refero research. No exceptions. If you skip Refero, the design will look generic. Refero is what makes each variation look like it was designed by a real studio.
10. **Creative freedom is YOURS:** Within the copy and branding constraints, you have total freedom. Invent new layouts. Try unexpected animations. Push boundaries. The 10 variations should range from refined and editorial to bold and experimental.
11. **Smooth scroll is your signature:** The Lenis smooth scroll must be configured properly on every variation. Test it. The scroll should feel like silk.
12. **NO PLAYWRIGHT.** Do NOT use Playwright or any browser automation to verify the site. It's too slow and unreliable. Instead, review the code directly — read the HTML, check the JavaScript logic, verify the CSS classes, and ensure everything is structurally correct by analyzing the code itself. Code review > browser automation.
13. **Verification = code analysis.** After building each variation, review the finished `index.html` by reading the code. Check that: all sections exist, all copy matches the blueprint, GSAP/Lenis are initialized, filters have working JS, nav anchors point to correct IDs, the logo path is correct, and Tailwind classes are valid. No need to open a browser — the code tells you everything.

---

## 9. Quality Checklist

### Refero Research (GATE CHECK — must pass before building)
- [ ] Searched Refero for overall style direction (at least 2 searches)
- [ ] Searched Refero for hero section inspiration
- [ ] Searched Refero for card/grid layout patterns
- [ ] Searched Refero for at least 2 specific component types (nav, footer, CTA, filter, etc.)
- [ ] Documented design decisions based on findings (layout, spacing, card style, animation)
- [ ] Total Refero searches for this variation: minimum 6

### Awwwards-Level Design Quality (every variation)
- [ ] Typography hierarchy is clear, consistent, and BEAUTIFUL — not just functional
- [ ] Color palette follows the variation's direction AND stays within Hello SD brand
- [ ] Whitespace is generous, intentional, and creates visual rhythm
- [ ] Cards and components feel cohesive and polished — no generic template vibes
- [ ] Hover/active states exist on ALL clickable elements with smooth transitions
- [ ] Mobile layout is DESIGNED for mobile, not just stacked desktop cards
- [ ] Every section has a clear design intention — nothing looks like filler
- [ ] Images have proper aspect ratios, object-fit, and visual treatment (overlays, borders, etc.)
- [ ] Hello SD logo (`../hello-sd-logo.png`) appears in navbar AND footer, properly sized with breathing room
- [ ] Footer is complete with logo, all nav links, social icons, and legal info
- [ ] Overall impression: "This looks like it was designed by a real studio, not generated by AI"

### Smooth Scroll & Animation (the make-or-break)
- [ ] Lenis smooth scroll is initialized and working — scrolling feels like SILK
- [ ] Lenis is connected to GSAP ScrollTrigger (so animations trigger smoothly)
- [ ] Hero entrance timeline plays on page load — elements animate in SEQUENCE
- [ ] ALL card grids animate in with stagger on scroll (not all at once)
- [ ] ALL section headlines animate in on scroll
- [ ] Image parallax on hero + at least 2 other sections
- [ ] Button hover fill animations are smooth (300-400ms ease)
- [ ] Card hover: lift + scale + shadow increase — feels tactile
- [ ] Navbar scroll behavior works (hide/show or backdrop-blur)
- [ ] Stat counters (About page) count up when scrolled into view
- [ ] 3-5 variation-specific animations from Section 7 are implemented
- [ ] NO janky, choppy, or broken animations — if it doesn't look good, remove it
- [ ] Performance: page scrolls at 60fps with no jank even with all animations active

### Functionality (every variation)
- [ ] Navigation anchor links work for ALL 7 pages
- [ ] Neighborhood filter (Explore SD) filters by region AND price via JavaScript
- [ ] Article category tabs filter the article feed via JavaScript
- [ ] Things To Do category filter works via JavaScript
- [ ] All filters have smooth show/hide transitions (not instant pop)
- [ ] No console errors
- [ ] Mobile hamburger menu works (if the design uses one)

### Copy & Content (every variation)
- [ ] ALL section copy matches Section 6 of this blueprint EXACTLY
- [ ] Tone is friendly, bubbly, warm — not corporate or salesy
- [ ] All neighborhood data (names, prices, descriptions) is consistent
- [ ] All article titles, dates, and read times are consistent
- [ ] William's bio and stats are consistent across About page
- [ ] Footer links and DRE license info are complete

### The Gut Check
- [ ] Would this site get featured on Awwwards, FWA, or CSS Design Awards?
- [ ] Does the smooth scroll make you want to keep scrolling?
- [ ] Does each page section feel like it was designed with intention and care?
- [ ] Is this variation CLEARLY different from the other variations?
- [ ] Would William be PROUD to show this to a potential client?
- [ ] Performance is smooth (no scroll jank)

---

## Appendix: Image Placeholders

Use these Unsplash URLs as starting points. **You are free to find better images** — these are just suggestions. Each variation should pick images that match its aesthetic direction.

```
HERO BACKGROUNDS (pick one per variation — each should feel different):
  San Diego skyline at sunset: https://images.unsplash.com/photo-1538964173425-93640e32cd34?w=1400&q=80
  Coastal cliffs and ocean: https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1400&q=80
  Beach boardwalk lifestyle: https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=1400&q=80
  Aerial coastal view: https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=1400&q=80
  Palm trees and sunset: https://images.unsplash.com/photo-1506953823976-52e1fdc0149a?w=1400&q=80

NEIGHBORHOODS:
  La Jolla: https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800&q=80
  North Park: https://images.unsplash.com/photo-1514565131-fce0801e5785?w=800&q=80
  Coronado: https://images.unsplash.com/photo-1519046904884-53103b34b206?w=800&q=80
  Encinitas: https://images.unsplash.com/photo-1506953823976-52e1fdc0149a?w=800&q=80
  Pacific Beach: https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=800&q=80
  Del Mar: https://images.unsplash.com/photo-1510414842594-a61c69b5ae57?w=800&q=80
  Hillcrest: https://images.unsplash.com/photo-1514565131-fce0801e5785?w=800&q=80
  University Heights: https://images.unsplash.com/photo-1560185893-a55cbc8c57e8?w=800&q=80

HOME LISTINGS:
  Modern home exterior: https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=800&q=80
  Craftsman bungalow: https://images.unsplash.com/photo-1568605114967-8130f3a36994?w=800&q=80
  Luxury coastal home: https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=800&q=80
  Beach condo: https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=800&q=80
  Spanish villa: https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=800&q=80
  Modern townhome: https://images.unsplash.com/photo-1600566753086-00f18fb6b3ea?w=800&q=80

LIFESTYLE / THINGS TO DO:
  Beach lifestyle: https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=800&q=80
  Brewery: https://images.unsplash.com/photo-1532634922-8fe0b757fb13?w=800&q=80
  Hiking trail: https://images.unsplash.com/photo-1551632811-561732d1e306?w=800&q=80
  Taco shop: https://images.unsplash.com/photo-1565299585323-38d6b0865b47?w=800&q=80
  Coffee shop: https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?w=800&q=80
  Surfing: https://images.unsplash.com/photo-1502680390548-bdbac40e4a9f?w=800&q=80

ABOUT:
  William headshot placeholder: https://images.unsplash.com/photo-1560250097-0b93528c311a?w=400&q=80
```

---

*This blueprint was generated on March 23, 2026. All copy, structure, and design directions are final — the Ralph loop should execute against this document without modification.*
