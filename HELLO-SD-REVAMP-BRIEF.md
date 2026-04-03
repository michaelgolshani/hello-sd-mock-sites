# Hello San Diego — Site Revamp Brief

> **What this file is for:** You have an existing website in another directory. That site has its own design, layout, components, and copy — but it's NOT a Hello San Diego site. Your job is to transform it INTO a Hello San Diego site while KEEPING the original site's design DNA, layout structure, and visual personality.
>
> **The philosophy:** Don't gut the existing site and rebuild from scratch. Think of it like moving into someone else's beautifully designed house — you bring your furniture (Hello SD content), hang your art (brand assets), paint a few walls (brand colors), but you keep the architecture, the floor plan, the fixtures that make the house special.

---

## HOW THIS WORKS

You're running in a Ralph loop. Each iteration, you:

1. **Study the existing site** — Read the HTML. Understand its layout structure, navigation pattern, section composition, animation approach, component designs. What makes this site look the way it does? What's special about its spatial composition?

2. **Map Hello SD content onto that structure** — Figure out where each Hello SD content atom naturally fits into the existing layout. A hero section becomes a Hello SD hero. A features grid becomes neighborhoods. A testimonials section becomes William's about/value props. A pricing section becomes listings. Be creative with the mapping.

3. **Replace copy, keep design** — Swap all text content with Hello SD copy. Swap images with San Diego Unsplash photos. Swap brand colors with Hello SD palette. Swap the logo. But KEEP the original site's:
   - Layout structure and spatial composition
   - Navigation pattern (sidebar, topbar, bottom bar, hamburger, whatever it has)
   - Component designs (cards, buttons, inputs — just re-skin them)
   - Animation approach (scroll effects, hovers, transitions)
   - Typography system (or swap fonts but keep the sizing/weight hierarchy)
   - Section ordering and content flow

4. **Fill gaps** — If the existing site doesn't have a section for something Hello SD needs (like neighborhood filters or a search form), ADD it in a way that feels native to the existing design. Don't just bolt on a generic section — design it in the same visual language as the rest of the site.

5. **Verify** — Make sure all Hello SD content is present, brand assets are in place, and the site still looks cohesive.

---

## BRAND IDENTITY — Hello San Diego

### Who We Are
Hello San Diego is a **media company first, real estate second**. William Routt is a San Diego real estate broker who started a YouTube-driven lifestyle brand about San Diego neighborhoods, culture, food, beaches, and homes. The site should feel like a knowledgeable local friend — warm, approachable, credible, premium but not pretentious.

### Brand Voice
- Friendly, warm, conversational — like talking to someone who genuinely loves where they live
- Confident but never salesy or pushy
- Informative and useful — every page should feel like it teaches you something about San Diego
- Premium lifestyle feel without being exclusive or snobby

### Logo
```
Path: ../hello-sd-logo.png
Usage: Navigation (primary) + Footer (secondary)
Note: On dark backgrounds, apply brightness-0 invert filter for white version
```

### William's Photo
```
Path: ../william-routt-profile.png
Usage: About/bio section, wherever the agent is introduced
```

### Color Palette
These are the brand colors. You can adapt, shift, tint, or expand based on the existing site's design language — but these are home base.

| Token | Hex | Role |
|-------|-----|------|
| Navy | `#2C3E50` | Dark base / text |
| Navy Deep | `#1a2a3a` | Darker variant |
| Gold | `#D4A76A` | Primary accent |
| Gold Light | `#E8C99B` | Hover / subtle |
| Gold Dark | `#B8862D` | Active / pressed |
| Cream | `#FDF6EC` | Light background |
| Cream Dark | `#F5EDE0` | Alt background |
| White | `#FFFFFF` | Card surfaces |
| Text Dark | `#1c1917` | Primary text |
| Text Medium | `#57534e` | Secondary text |
| Text Light | `#a8a29e` | Tertiary text |
| Ocean | `#1a7a9a` | Cool accent (optional) |
| Sunset | `#E87461` | Warm accent (optional) |

**Adaptation rules:**
- If the existing site is dark-themed, shift the palette dark: navy becomes the primary bg, gold becomes the accent, cream becomes text
- If the existing site uses a signature accent color (like a bright blue or green), replace it with Gold `#D4A76A` or find a blend
- Keep the existing site's neutral scale if it works — just warm-shift any cool grays toward the cream/sand family
- The Gold accent should be the most recognizable Hello SD element — it must appear on CTAs, highlights, and key moments

---

## CONTENT ATOMS — Everything You Need to Place

These are ALL the content pieces that need to appear somewhere in the final site. They are NOT in any particular order. Map them to whatever sections exist in the original site.

### Navigation
```
Links: Home | Explore SD | Search Homes | Things To Do | Articles | About
Logo: ../hello-sd-logo.png
Optional CTA: "Schedule a Call" or "Get In Touch"
```

### Hero / Primary Headline
```
Eyebrow: SAN DIEGO'S LOCAL SOURCE
Headline: Your Guide to Life in San Diego
Subheadline: Neighborhoods, homes, local eats, hidden beaches, and everything in between — curated by someone who actually lives here.
```

### Search
```
Placeholder: Search by neighborhood, zip, or address...
Button: SEARCH
Advanced fields (if the layout supports it): neighborhood/city/zip, min price, max price, beds (Any/1+/2+/3+/4+/5+), baths (Any/1+/2+/3+), type (Any/Single Family/Condo/Townhouse/Multi-Family)
```

### Neighborhoods (8 entries)
```
La Jolla | Coastal | $2.4M+ | Coastal luxury with world-class beaches, fine dining, and the iconic Cove.
North Park | Urban | $875K | Craft beer, walkable streets, and a thriving arts scene.
Coronado | Island | $2.1M+ | Island living minutes from downtown. Pristine beaches and tight-knit community.
Encinitas | North County | $1.8M | Surf culture, farmers markets, and small-town California at its best.
Pacific Beach | Coastal | $1.1M | Boardwalk living, beach bars, and an energy that never slows down.
Hillcrest | Urban | $750K | Colorful, inclusive, and full of character.
Del Mar | Coastal | $3.2M+ | Horse racing, ocean bluffs, and understated luxury.
University Heights | Urban | $825K | Quiet tree-lined streets with easy access to everything.
```
**Filters needed:** Region (All/Coastal/Urban/North County/Island) + Price (Under $800K / $800K-$1.5M / $1.5M+). Must work with JavaScript, no page reload.

### Listings (6 mock entries)
```
$1,250,000 | 2348 University Ave, North Park | 3 bd · 2 ba · 1,680 sqft | Active
$875,000 | 4521 Park Blvd, University Heights | 2 bd · 2 ba · 1,120 sqft | Active
$2,400,000 | 7824 Eads Ave, La Jolla | 4 bd · 3 ba · 2,850 sqft | Active
$625,000 | 3940 Gresham St #224, Pacific Beach | 1 bd · 1 ba · 720 sqft | Active
$1,875,000 | 1610 Sunset Cliffs Blvd, Ocean Beach | 3 bd · 2.5 ba · 2,100 sqft | Active
$950,000 | 827 Fern Glen, Encinitas | 3 bd · 2.5 ba · 1,450 sqft | Active
```

### Articles (6 entries)
```
Real Estate | San Diego Home Prices: What Buyers Need to Know in 2026 | The market is shifting. Here's what rising inventory and stable rates mean for your buying power. | William · Feb 12, 2026 · 8 min
Neighborhoods | Living in Encinitas: The Complete Guide | Surf culture, farmers markets, and small-town charm. | William · Feb 9, 2026 · 10 min
Things To Do | Best Beaches for Families in San Diego County | Calm waters, lifeguards, and clean facilities. | William · Feb 7, 2026 · 5 min
Real Estate | Should You Buy or Rent in San Diego? A 2026 Breakdown | We ran the numbers. | William · Feb 4, 2026 · 7 min
Neighborhoods | North Park vs. South Park: Which One's Right for You? | They're next to each other on the map but worlds apart in vibe. | William · Feb 1, 2026 · 6 min
San Diego News | New Trolley Extension Changes the Game for East County | The MTS expansion just made Santee and La Mesa way more accessible. | William · Jan 29, 2026 · 4 min
```
**Filter tabs:** All Articles | Real Estate | Neighborhoods | Things To Do | San Diego News

### Things To Do (6 entries)
```
Food & Drink | The 10 Best Taco Shops in San Diego | From Lucha Libre to Tacos El Gordo. | Feb 10, 2026 · 5 min
Beaches | 5 Secret Beaches You've Never Heard Of | Hidden gems with empty sand and zero crowds. | Feb 8, 2026 · 4 min
Breweries | North Park Brewery Crawl: A Perfect Saturday Route | 6 breweries in one walkable afternoon. | Feb 5, 2026 · 6 min
Hiking | Torrey Pines to Potato Chip Rock: 7 Hikes | Coastal bluffs to inland peaks. | Feb 3, 2026 · 7 min
Coffee Shops | Best Cafes with WiFi for Remote Workers | Great coffee, solid WiFi, all day. | Jan 28, 2026 · 5 min
Events | San Diego Events Calendar: What's Happening This Month | Concerts, festivals, art walks, markets. | Updated monthly
```
**Filter tabs:** All | Restaurants | Beaches | Breweries | Hiking | Events | Coffee Shops

### YouTube
```
Headline: Explore San Diego With Me
Description: Every week I take you inside a different San Diego neighborhood — the streets, the food, the people, the vibe. No scripts. No stock footage. Just real San Diego.
CTA: Subscribe on YouTube
Stats: 15K+ subscribers · 200+ videos
```

### William / About
```
Photo: ../william-routt-profile.png
Greeting: Hi, I'm William
Bio: I've been a San Diego real estate broker for 12 years, helping hundreds of families find their perfect neighborhood. But before I ever sold a home, I fell in love with San Diego as a place — the beaches, the food, the people, the laid-back California vibe that somehow coexists with a thriving tech and biotech scene. That's why I started Hello San Diego — a media company that helps people discover, understand, and fall in love with San Diego the way I did.
Stats: 500+ Homes Sold | 12 Years in SD | $200M+ Transaction Volume
```

### Value Props (4 entries)
```
Video-First Approach | Every neighborhood I recommend, I've filmed. Real walkthroughs, honest commentary — not stock photos.
Hyperlocal Knowledge | I know which North Park coffee shop has the best cortado, where to park at Moonlight Beach, and which Hillcrest streets get the best sunset views.
No Pressure, Ever | I'm here to educate, guide, and answer questions — not to push you into a sale before you're ready.
Always Responsive | When you reach out, I respond. Usually within an hour. You never miss an opportunity.
```

### CTAs (use wherever natural)
```
Search CTA: "Ready to Find Your Home?" + "Browse active MLS listings across every San Diego neighborhood." + Button: Search Homes
Newsletter: "The Weekly SD Edit" + "Local tips, new listings, neighborhood deep-dives — delivered every Friday." + Email input + Subscribe + "Join 2,000+ San Diegans who start their weekend with us."
Contact: "Let's Talk" + "Whether you're buying, selling, or exploring — I'd love to help." + Schedule a Call + Send a Message
Neighborhood Help: "Not Sure Where to Start?" + "Tell me what you're looking for — budget, vibe, commute — and I'll recommend the perfect neighborhood." + Chat With William
```

### La Jolla Deep Dive (if the layout supports a detailed page/section)
```
Tags: Coastal · North San Diego
Headline: La Jolla
What It's Like: Upscale but not uptight. Nobel Prize winners at the same coffee shop as surfers.
Restaurants: George's at the Cove, El Pescador Fish Market, The Taco Stand, Herringbone
Things To Do: Kayaking at La Jolla Cove, hiking Torrey Pines, tide pools at Scripps, Windansea sunsets
Schools: La Jolla Elementary (9/10), Muirlands Middle, La Jolla High, Bishop's School, UCSD
Commute: 20 min downtown, 15 min to UTC/Sorrento Valley, car recommended
Pros: Stunning beauty, excellent schools, world-class dining
Cons: Expensive ($2.4M+), tourist traffic, limited nightlife
Who: Professionals, families, retirees, ocean-view seekers
Stats: Median $2.4M | 42 days on market | 78 active | Walk Score 72 | Pop ~42,000
Nearby: Pacific Beach | Del Mar | Encinitas
```

### Footer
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

## MAPPING GUIDE — How to Match Existing Sections to Hello SD Content

When you encounter a section in the existing site, here's how to think about what Hello SD content fills it:

| Existing Site Has... | Replace With... |
|---------------------|-----------------|
| Hero / landing section | Hello SD hero (headline + subheadline + search) |
| Features / services grid | Neighborhoods (8 entries with filters) |
| Product showcase | Home listings (6 entries) |
| Testimonials / reviews | William's about + value props |
| Blog / news section | Articles (6 entries with category filters) |
| Pricing / plans | Listings with search form |
| Team / about section | William bio + stats + YouTube |
| Gallery / portfolio | Things To Do (6 entries with filters) OR neighborhood photos |
| FAQ / accordion | La Jolla deep dive (or neighborhood details) |
| Contact section | Contact CTA + newsletter signup |
| Stats / metrics | 500+ homes, 12 years, $200M+ volume |
| Video / media section | YouTube feature (15K+ subs, 200+ videos) |
| Call to action | Any of the CTAs (search, newsletter, contact, neighborhood help) |
| Sidebar / aside | Popular topics, newsletter, or neighborhood quick stats |
| Footer | Hello SD footer content |

**If the existing site has sections that don't map cleanly**, get creative:
- A "partners" or "logos" section could become "Neighborhoods at a glance" (just names + price tags)
- A "process" or "how it works" section could become the value props
- A "comparison" section could become "North Park vs South Park" or "Coastal vs Urban"
- An "integrations" grid could become the Things To Do grid
- A "changelog" or "updates" could become the article feed

**If Hello SD needs something the existing site doesn't have**, add it in the existing site's visual style. Study the existing site's component patterns (how it does cards, buttons, headings, spacing) and build the new section using those same patterns.

---

## IMAGES

Use Unsplash for all photography. Format: `https://images.unsplash.com/photo-{ID}?w={width}&q=80&fit=crop`

**Use VERIFIED working photo IDs:**
- `photo-1507525428034-b723cf961d3e` — beach/coastal (works for La Jolla, hero)
- `photo-1449824913935-59a10b8d2000` — urban street scene (works for North Park)
- `photo-1519046904884-53103b34b206` — sandy beach (works for Coronado)
- `photo-1506929562872-bb421503ef21` — ocean/coastal (works for Encinitas)
- `photo-1518509562904-e7ef99cdcc86` — beach lifestyle (works for Pacific Beach)
- `photo-1551524559-8af4e6624178` — urban neighborhood (works for Hillcrest)
- `photo-1500382017468-9049fed747ef` — ocean bluffs (works for Del Mar)
- `photo-1560185007-cde436f6a4d0` — residential street (works for University Heights)
- `photo-1542744094-3a31f272c490` — San Diego skyline (works for hero/YouTube)
- `photo-1468413253725-0d5181091126` — coastal sunset (works for hero)
- `photo-1473116763249-2faaef81ccda` — beach aerial (works for general)
- `photo-1560518883-ce09059eeffa` — real estate (works for articles/listings)
- `photo-1600596542815-ffad4c1539a9` — luxury home exterior
- `photo-1600585154340-be6161a56a0c` — home interior
- `photo-1512917774080-9991f1c4c750` — modern home
- `photo-1560448204-e02f11c3d0e2` — condo/apartment
- `photo-1564013799919-ab600027ffc6` — modern house
- `photo-1583608205776-bfd35f0d9f83` — home with red door
- `photo-1565299585323-38d6b0865b47` — tacos/food
- `photo-1535958636474-b021ee887b13` — craft beer/brewery
- `photo-1551632811-561732d1e306` — hiking trail
- `photo-1495474472287-4d71bcdd2085` — coffee shop
- `photo-1533174072545-7a4b6ad7a6c3` — outdoor event/concert
- `photo-1544620347-c4fd4a3d5957` — trolley/transit
- `photo-1505228395891-9a51e7e86bf6` — ocean/waves

Use `?w=1200&q=80` for full-width, `?w=800&q=80` for cards, `?w=400&q=80` for thumbnails.

---

## TECH REQUIREMENTS

The final site must include:
```html
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
<script src="https://unpkg.com/lenis@1.3.11/dist/lenis.min.js"></script>
<script src="https://code.iconify.design/iconify-icon/1.0.7/iconify-icon.min.js"></script>
```

Lenis must be initialized and connected to GSAP:
```javascript
const lenis = new Lenis({ duration: 1.2, easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)), orientation: 'vertical', smoothWheel: true });
function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }
requestAnimationFrame(raf);
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => { lenis.raf(time * 1000); });
gsap.ticker.lagSmoothing(0);
```

**For GSAP scroll-triggered animations, always use `immediateRender: false`:**
```javascript
gsap.from(el, {
  scrollTrigger: { trigger: el, start: 'top 85%', once: true },
  immediateRender: false,
  opacity: 0, y: 24, duration: 0.6, ease: 'power3.out'
});
```

---

## WHAT SUCCESS LOOKS LIKE

When you're done, the site should:
1. Be immediately recognizable as a Hello San Diego site (gold accent, logo, William, neighborhoods)
2. Still feel like the original site's designer built it (same layout bones, same spatial feel)
3. Have ALL Hello SD content atoms present and accessible
4. Have working JavaScript filters for neighborhoods, articles, and things to do
5. Be responsive (works on mobile)
6. Have smooth scroll and meaningful animations
7. Look like a REAL site a REAL design studio built — not like an AI template

The goal is NOT to make a generic Hello SD site. The goal is to make a Hello SD site that **inherited the creative vision** of whatever reference site you're transforming.
