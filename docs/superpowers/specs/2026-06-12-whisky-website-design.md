# Whisky World — Five-Page Bootstrap 5 Website Design Spec

**Date:** 2026-06-12  
**Status:** Approved

---

## Overview

A five-page static HTML website showcasing the world's most expensive whiskies. Editorial magazine aesthetic with a warm amber colour palette. No build tools — pure HTML + Bootstrap 5 CDN + shared CSS. Designed to be opened directly in a browser or hosted on any static host.

---

## Technology Stack

| Item | Choice |
|---|---|
| CSS Framework | Bootstrap 5.3 (CDN) |
| Custom CSS | `style.css` (shared across all pages) |
| Typography | Google Fonts CDN — Playfair Display (headings), Lato (body) |
| Images | Unsplash (free, no attribution required for mockup use) |
| Icons | Bootstrap Icons (CDN) |
| JS | Bootstrap Bundle CDN (includes Popper for carousel/accordion) |

---

## Colour Palette

| Name | Hex | Usage |
|---|---|---|
| Cream | `#f5e6d0` | Page backgrounds, hero sections |
| Copper | `#cd7f32` | Primary accent, buttons, borders |
| Amber | `#e8a87c` | Secondary accent, card highlights |
| Saddle Brown | `#8b4513` | Hover states, section dividers |
| Deep Brown | `#2c1810` | Navbar, footer, headings |
| Off-White | `#fff8f0` | Card backgrounds |
| Body Text | `#3d1c00` | Paragraph text |

---

## Typography

- **Headings (h1–h3):** Playfair Display, serif, weight 700. Evokes heritage and luxury.
- **Body / Labels:** Lato, sans-serif, weight 300–400. Clean and readable at small sizes.
- **Price badges / caps:** Lato, weight 700, letter-spacing 2px, uppercase.

---

## Shared Components (every page)

### Navbar
- Sticky top, `background: #2c1810`, logo text "THE WHISKY VAULT" in Playfair Display copper.
- Nav links: Home, The Collection, The Art of Distilling, Tasting Notes, Rare & Collectable.
- Active state: copper underline. Mobile: Bootstrap hamburger collapse.

### Footer
- Dark background `#2c1810`, three columns: logo + tagline | quick links | "For connoisseurs only" blurb.
- Thin copper top border.

### Hero Section (per page)
- Style: **Light & Warm** — cream/sand background (`#f5e6d0`), product-forward.
- Structure: Two-column Bootstrap grid. Left: eyebrow label (letter-spaced uppercase), H1 in Playfair Display, short descriptor, CTA button in copper. Right: Unsplash whisky bottle/distillery image.
- Height: `min-height: 75vh` on home, `min-height: 45vh` on inner pages.

---

## Page Specifications

### Page 1 — `index.html` (Home)

**Sections:**
1. **Hero** — "Liquid History in a Glass". CTA: "Explore the Collection" → `collection.html`. Right image: Macallan bottle on dark wood.
2. **Editorial Carousel** — Bootstrap carousel, 4 slides. Each slide: full-width image, dark-overlay caption with whisky name, origin, teaser price. Auto-play, 5s interval, fade transition.
3. **Bottle of the Month Spotlight** — Two-column section. Left: large Unsplash bottle image. Right: whisky name, distillery, vintage, 2-line tasting intro, "Read Full Notes" button.
4. **Our Ethos Strip** — Full-width warm amber background band. Centered italic quote about whisky craft. Three icon+text pillars: Provenance | Rarity | Connoisseurship.
5. **Footer**

**Featured whisky in Bottle of the Month:** Macallan 1926 Fine & Rare.

---

### Page 2 — `collection.html` (The Collection)

**Sections:**
1. **Hero** — "The World's Finest Expressions". Shorter hero, inner-page height.
2. **Carousel** — 3-slide carousel of hero bottle images with name overlays.
3. **Collection Grid** — Bootstrap 3-col grid (2-col mobile), 6 cards total.

**Card anatomy:**
- Unsplash bottle image (fixed height, object-fit cover)
- Origin flag emoji + country name
- Whisky name (Playfair Display)
- Age statement badge (copper pill)
- 1-line teaser tasting note (italic)
- Price badge (deep brown, white text)
- "View Tasting Notes" button → `tasting.html`

**The 6 bottles:**

| # | Whisky | Country | Age | Price |
|---|---|---|---|---|
| 1 | The Macallan 1926 Fine & Rare | Scotland | 60 yr | £2,100,000 |
| 2 | Yamazaki 55 Year Old | Japan | 55 yr | £450,000 |
| 3 | Bowmore Black Bowmore 1964 | Scotland | 31 yr | £40,000 |
| 4 | Karuizawa 1960 52 Year Old | Japan | 52 yr | £120,000 |
| 5 | The Dalmore 62 Year Old Trinitas | Scotland | 62 yr | £100,000 |
| 6 | Midleton Very Rare Silent Distillery Ch.1 | Ireland | 45 yr | £50,000 |

4. **Footer**

---

### Page 3 — `distilling.html` (The Art of Distilling)

**Sections:**
1. **Hero** — "Where Craft Meets Time". Right image: copper pot still.
2. **Process Timeline** — Six-step horizontal timeline (stacked on mobile). Each step: numbered circle (copper), step name, 3-line description, Unsplash thumbnail.
   - Step 1: Malting — "Barley is soaked, germinated, and dried in a kiln..."
   - Step 2: Mashing — "Ground malt mixed with hot water to extract fermentable sugars..."
   - Step 3: Fermentation — "Yeast converts sugars to alcohol over 48–96 hours..."
   - Step 4: Distillation — "The wash is double-distilled in copper pot stills..."
   - Step 5: Maturation — "New make spirit rests in oak casks for years or decades..."
   - Step 6: Bottling — "Only the finest casks are selected, often at cask strength..."
3. **Distillery Image Carousel** — 4-slide carousel: distillery exteriors, warehouses, pot stills, cask rows.
4. **Cask Types Section** — Three Bootstrap cards: Sherry Butt | Ex-Bourbon Barrel | Port Pipe. Each: cask image, origin, flavour influence (vanilla/spice/fruit), whisky examples that use it.
5. **Footer**

---

### Page 4 — `tasting.html` (Tasting Notes)

**Sections:**
1. **Hero** — "From Nose to Finish". Right image: whisky poured in glass, backlit amber.
2. **How to Taste Intro** — Two columns: left text intro on nosing and tasting technique, right a simple flavour category legend (fruity / floral / peaty / spicy / woody / sweet).
3. **Tasting Notes Accordion** — Bootstrap accordion, one panel per whisky (6 total). Each panel:
   - **Header:** Whisky name + country flag + score badge (e.g. "98/100")
   - **Body (3 sub-sections with icons):**
     - 👃 **Nose / Smell** — 3–4 aroma descriptors in a styled list (e.g. dried fruits, dark chocolate, worn leather, orange peel)
     - 👄 **Palate** — 3–4 taste descriptors (e.g. rich sultanas, cinnamon, beeswax, tobacco)
     - 🔚 **Finish** — Length rating (Short / Medium / Long / Exceptional) + 2-line description
   - Small "Distillery" and "Age" metadata pills at the bottom of each panel
4. **Food Pairing Strip** — Warm amber background. Three pairing cards: Dark Chocolate | Smoked Salmon | Aged Cheddar. Icon + whisky recommendation for each.
5. **Footer**

---

### Page 5 — `rare.html` (Rare & Collectable)

**Sections:**
1. **Hero** — "Investments Worth Savouring". Right image: locked cellar/vault with bottles.
2. **Pricing & Rarity Table** — Bootstrap striped table. Columns: Whisky | Country | Vintage | Rarity Score (★ out of 10) | Retail Price | Auction Record | Change (▲/▼%).
3. **Auction Record Highlights** — Three highlight cards (copper border, deep brown bg): Macallan 1926 at Sotheby's 2018, Yamazaki 55 at Bonhams 2020, Karuizawa 1960 private sale. Each: auction house, date, hammer price, % above estimate.
4. **Investment Tier Cards** — Three Bootstrap cards side by side:
   - **Entry Collector** — £5,000–£50,000 — bottles like Bowmore, Midleton
   - **Serious Collector** — £50,000–£200,000 — Karuizawa, Dalmore range
   - **Trophy Cabinet** — £200,000+ — Macallan 1926, Yamazaki 55
5. **Most Wanted Carousel** — 4-slide carousel: bottle image, name, "Why it matters" 2-line caption, current estimated value.
6. **Footer**

---

## File Structure

```
c:\Development\Websites\Whisky\
├── index.html
├── collection.html
├── distilling.html
├── tasting.html
├── rare.html
└── style.css
```

No subdirectories, no build step. All images referenced via Unsplash CDN URLs.

---

## Responsive Behaviour

- Navbar collapses to hamburger at `<992px`
- Hero: two-column at `≥768px`, stacked (text above image) at `<768px`
- Collection grid: 3-col at `≥992px`, 2-col at `≥576px`, 1-col below
- Process timeline: horizontal at `≥768px`, vertical stacked below
- Tasting accordion: full-width at all breakpoints
- Pricing table: horizontally scrollable at `<768px` (Bootstrap `table-responsive`)

---

## Out of Scope

- No shopping cart or e-commerce
- No backend or database
- No user accounts
- No search functionality
- No JavaScript beyond Bootstrap's built-in bundle
