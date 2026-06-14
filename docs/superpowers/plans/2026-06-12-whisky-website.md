# Whisky Vault — Five-Page Bootstrap 5 Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a five-page static HTML whisky showcase site with warm amber editorial styling, Bootstrap 5 carousels, tasting notes, distilling details, and pricing.

**Architecture:** Five standalone `.html` files sharing one `style.css`. No build tools. Bootstrap 5.3.3 via CDN. All images from Unsplash CDN. Open files directly in browser.

**Tech Stack:** HTML5, Bootstrap 5.3.3 (CDN), Bootstrap Icons 1.11.3 (CDN), Google Fonts — Playfair Display + Lato, Custom CSS (`style.css`).

---

## File Structure

```
c:\Development\Websites\Whisky\
├── index.html          — Home: hero, editorial carousel, bottle of the month, ethos strip
├── collection.html     — The Collection: carousel + 6-bottle card grid
├── distilling.html     — The Art of Distilling: process timeline, distillery carousel, cask types
├── tasting.html        — Tasting Notes: accordion per whisky (nose / palate / finish)
├── rare.html           — Rare & Collectable: pricing table, auction records, investment tiers
└── style.css           — Shared warm amber theme
```

---

## Task 1: Project Setup + Shared CSS

**Files:**
- Create: `style.css`

- [ ] **Step 1: Initialise git repository**

```bash
cd "c:\Development\Websites\Whisky"
git init
```

Expected output: `Initialized empty Git repository in c:/Development/Websites/Whisky/.git/`

- [ ] **Step 2: Create `style.css` with full warm amber theme**

Create `c:\Development\Websites\Whisky\style.css` with this exact content:

```css
:root {
  --cream: #f5e6d0;
  --copper: #cd7f32;
  --amber: #e8a87c;
  --saddle: #8b4513;
  --deep-brown: #2c1810;
  --off-white: #fff8f0;
  --body-text: #3d1c00;
}

*, *::before, *::after { box-sizing: border-box; }

body {
  font-family: 'Lato', sans-serif;
  background-color: var(--cream);
  color: var(--body-text);
  margin: 0;
}

h1, h2, h3, h4, h5 { font-family: 'Playfair Display', serif; color: var(--deep-brown); }

/* ── Navbar ── */
.navbar-whisky { background-color: var(--deep-brown); }
.navbar-whisky .navbar-brand {
  font-family: 'Playfair Display', serif;
  color: var(--copper) !important;
  font-size: 1.3rem;
  letter-spacing: 2px;
}
.navbar-whisky .nav-link {
  color: var(--off-white) !important;
  font-size: 0.8rem;
  letter-spacing: 1px;
  text-transform: uppercase;
  padding: 0.5rem 1rem !important;
  border-bottom: 2px solid transparent;
  transition: color 0.2s, border-color 0.2s;
}
.navbar-whisky .nav-link:hover,
.navbar-whisky .nav-link.active { color: var(--copper) !important; border-bottom-color: var(--copper); }
.navbar-toggler { border-color: var(--copper); }
.navbar-toggler-icon { filter: invert(60%) sepia(60%) saturate(400%) hue-rotate(5deg); }

/* ── Hero ── */
.hero { background-color: var(--cream); min-height: 75vh; display: flex; align-items: center; padding: 4rem 0; }
.hero-inner { min-height: 45vh; display: flex; align-items: center; padding: 3rem 0; }
.hero-eyebrow { font-size: 0.72rem; letter-spacing: 4px; text-transform: uppercase; color: var(--copper); margin-bottom: 1rem; }
.hero h1 { font-size: clamp(2rem, 5vw, 3.8rem); line-height: 1.1; margin-bottom: 1.5rem; }
.hero-divider { width: 50px; height: 2px; background: var(--copper); margin: 1.5rem 0; }
.hero p { color: var(--saddle); font-size: 1rem; max-width: 480px; }
.hero-img { width: 100%; height: 480px; object-fit: cover; border-radius: 4px; box-shadow: 0 20px 60px rgba(44,24,16,0.2); }

/* ── Buttons ── */
.btn-copper {
  background-color: var(--copper); color: var(--off-white); border: none;
  padding: 0.75rem 2rem; font-size: 0.8rem; letter-spacing: 2px;
  text-transform: uppercase; font-family: 'Lato', sans-serif; font-weight: 700;
  border-radius: 2px; text-decoration: none; display: inline-block;
  transition: background-color 0.2s;
}
.btn-copper:hover { background-color: var(--saddle); color: var(--off-white); }
.btn-outline-copper {
  border: 1.5px solid var(--copper); color: var(--copper); background: transparent;
  padding: 0.6rem 1.6rem; font-size: 0.8rem; letter-spacing: 2px;
  text-transform: uppercase; font-family: 'Lato', sans-serif; font-weight: 700;
  border-radius: 2px; text-decoration: none; display: inline-block;
  transition: all 0.2s;
}
.btn-outline-copper:hover { background-color: var(--copper); color: var(--off-white); }

/* ── Carousel ── */
.carousel-img { width: 100%; height: 500px; object-fit: cover; }
.carousel-caption-custom {
  position: absolute; bottom: 0; left: 0; right: 0;
  background: linear-gradient(to top, rgba(44,24,16,0.88) 0%, transparent 100%);
  padding: 2.5rem 2rem 1.5rem; text-align: left;
}
.carousel-caption-custom h3 { color: var(--off-white); margin-bottom: 0.25rem; }
.carousel-caption-custom p { color: var(--amber); font-size: 0.875rem; margin: 0; }

/* ── Section headers ── */
.section-header { text-align: center; margin-bottom: 3rem; }
.section-header .eyebrow { font-size: 0.72rem; letter-spacing: 4px; text-transform: uppercase; color: var(--copper); margin-bottom: 0.5rem; }
.section-header h2 { font-size: 2.1rem; }
.section-divider { width: 50px; height: 2px; background: var(--copper); margin: 1rem auto 0; }

/* ── Whisky card (collection) ── */
.whisky-card {
  background: var(--off-white); border: 1px solid #e8d5be; border-radius: 4px;
  overflow: hidden; height: 100%;
  transition: transform 0.2s, box-shadow 0.2s;
}
.whisky-card:hover { transform: translateY(-4px); box-shadow: 0 12px 40px rgba(44,24,16,0.15); }
.whisky-card-img { width: 100%; height: 220px; object-fit: cover; }
.whisky-card .card-body { padding: 1.25rem; }
.whisky-origin { font-size: 0.72rem; color: var(--saddle); text-transform: uppercase; letter-spacing: 2px; margin-bottom: 0.4rem; }
.whisky-card h5 { font-size: 1.05rem; margin-bottom: 0.5rem; }
.badge-age {
  background-color: var(--copper); color: var(--off-white); font-size: 0.68rem;
  letter-spacing: 1px; font-weight: 700; padding: 0.25rem 0.65rem; border-radius: 20px;
}
.badge-price {
  background-color: var(--deep-brown); color: var(--off-white); font-size: 0.72rem;
  letter-spacing: 1px; font-weight: 700; padding: 0.3rem 0.75rem; border-radius: 2px;
}
.tasting-teaser { font-style: italic; font-size: 0.85rem; color: var(--saddle); margin: 0.75rem 0; }

/* ── Bottle of the month ── */
.botm-section { background: var(--off-white); padding: 5rem 0; }

/* ── Ethos strip ── */
.ethos-strip { background-color: var(--copper); padding: 4.5rem 0; color: var(--off-white); }
.ethos-strip blockquote { font-family: 'Playfair Display', serif; font-size: 1.35rem; color: var(--off-white); border: none; text-align: center; margin-bottom: 3rem; font-style: italic; }
.ethos-pillar { text-align: center; padding: 1.5rem; }
.ethos-pillar i { font-size: 2rem; color: var(--off-white); margin-bottom: 1rem; display: block; }
.ethos-pillar h5 { font-family: 'Playfair Display', serif; color: var(--off-white); letter-spacing: 2px; text-transform: uppercase; font-size: 0.9rem; margin-bottom: 0.5rem; }
.ethos-pillar p { color: rgba(255,248,240,0.82); font-size: 0.85rem; margin: 0; }

/* ── Process timeline (distilling) ── */
.timeline-step { text-align: center; padding: 1.5rem 1rem; }
.timeline-number {
  width: 52px; height: 52px; background: var(--copper); color: var(--off-white);
  border-radius: 50%; display: flex; align-items: center; justify-content: center;
  font-family: 'Playfair Display', serif; font-size: 1.2rem; margin: 0 auto 1rem;
}
.timeline-step img { width: 100%; height: 140px; object-fit: cover; border-radius: 4px; margin-bottom: 1rem; }
.timeline-step h5 { font-size: 1rem; margin-bottom: 0.4rem; }
.timeline-step p { font-size: 0.83rem; color: var(--saddle); }

/* ── Cask cards (distilling) ── */
.cask-card { background: var(--off-white); border: 1px solid #e8d5be; border-radius: 4px; padding: 1.75rem; height: 100%; }
.cask-card h4 { color: var(--copper); font-size: 1.2rem; margin-bottom: 0.3rem; }
.cask-origin { font-size: 0.7rem; letter-spacing: 2px; text-transform: uppercase; color: var(--saddle); margin-bottom: 0.75rem; }
.cask-card p { font-size: 0.875rem; }
.cask-examples { font-size: 0.8rem; font-style: italic; color: var(--saddle); border-top: 1px solid #e8d5be; padding-top: 0.75rem; margin-top: 0.75rem; }

/* ── Tasting accordion ── */
.accordion-whisky .accordion-button {
  background-color: var(--off-white); color: var(--deep-brown);
  font-family: 'Playfair Display', serif; font-size: 1.05rem;
}
.accordion-whisky .accordion-button:not(.collapsed) {
  background-color: var(--cream); color: var(--deep-brown);
  box-shadow: none; border-bottom: 2px solid var(--copper);
}
.accordion-whisky .accordion-body { background-color: var(--cream); padding: 1.75rem; }
.tasting-sub-head {
  font-size: 0.7rem; letter-spacing: 3px; text-transform: uppercase;
  color: var(--copper); margin-bottom: 0.75rem; display: flex; align-items: center; gap: 0.5rem;
}
.tasting-notes-list { list-style: none; padding: 0; margin-bottom: 0; }
.tasting-notes-list li { padding: 0.35rem 0; font-size: 0.9rem; border-bottom: 1px solid #e8d5be; }
.tasting-notes-list li:last-child { border-bottom: none; }
.finish-length {
  display: inline-block; background: var(--copper); color: var(--off-white);
  padding: 0.2rem 0.8rem; border-radius: 20px; font-size: 0.72rem;
  letter-spacing: 1px; text-transform: uppercase; margin-bottom: 0.5rem;
}
.score-badge { background: var(--deep-brown); color: var(--off-white); padding: 0.2rem 0.65rem; border-radius: 2px; font-size: 0.78rem; font-weight: 700; }
.meta-pill { display: inline-block; border: 1px solid var(--copper); color: var(--copper); padding: 0.12rem 0.55rem; border-radius: 20px; font-size: 0.68rem; letter-spacing: 1px; margin-right: 0.35rem; }

/* ── Food pairing strip ── */
.pairing-strip { background-color: var(--saddle); padding: 4rem 0; }
.pairing-card { background: rgba(255,248,240,0.1); border: 1px solid rgba(232,168,124,0.3); border-radius: 4px; padding: 2rem; text-align: center; }
.pairing-card i { font-size: 2.5rem; color: var(--amber); margin-bottom: 1rem; display: block; }
.pairing-card h5 { color: var(--off-white); margin-bottom: 0.5rem; }
.pairing-card p { font-size: 0.85rem; color: rgba(255,248,240,0.78); margin: 0; }

/* ── Pricing table (rare) ── */
.table-whisky thead { background: var(--deep-brown); }
.table-whisky thead th { color: var(--off-white); font-size: 0.72rem; letter-spacing: 2px; text-transform: uppercase; padding: 1rem 1.25rem; border: none; }
.table-whisky tbody tr:nth-child(odd) { background: var(--cream); }
.table-whisky tbody tr:nth-child(even) { background: var(--off-white); }
.table-whisky tbody td { padding: 0.9rem 1.25rem; vertical-align: middle; font-size: 0.875rem; border-color: #e8d5be; }
.rarity-stars { color: var(--copper); }
.price-up { color: #2a7a2a; font-weight: 700; }

/* ── Auction cards (rare) ── */
.auction-card { border: 2px solid var(--copper); background: var(--deep-brown); border-radius: 4px; padding: 1.75rem; height: 100%; }
.auction-house-label { font-size: 0.68rem; letter-spacing: 3px; text-transform: uppercase; color: var(--copper); margin-bottom: 0.5rem; }
.auction-card h5 { color: var(--off-white); margin-bottom: 0.5rem; }
.hammer-price { font-size: 1.5rem; font-weight: 700; color: var(--amber); font-family: 'Playfair Display', serif; }
.above-estimate { font-size: 0.8rem; color: rgba(255,248,240,0.65); }

/* ── Investment tier cards (rare) ── */
.tier-card { background: var(--off-white); border: 1px solid #e8d5be; border-radius: 4px; padding: 2rem 1.5rem; text-align: center; height: 100%; }
.tier-card.tier-trophy { background: var(--deep-brown); border-color: var(--copper); }
.tier-card.tier-trophy h4 { color: var(--off-white); }
.tier-card.tier-trophy p { color: rgba(255,248,240,0.78); }
.tier-card.tier-trophy ul { color: var(--off-white); }
.tier-card.tier-trophy li { border-color: rgba(255,248,240,0.15) !important; }
.tier-card h4 { font-size: 1.2rem; margin-bottom: 0.3rem; }
.tier-price-range { font-size: 1.05rem; color: var(--copper); font-weight: 700; margin-bottom: 1.25rem; }
.tier-card ul { list-style: none; padding: 0; font-size: 0.85rem; color: var(--body-text); text-align: left; }
.tier-card li { padding: 0.4rem 0; border-bottom: 1px solid #e8d5be; }
.tier-card li::before { content: "✦ "; color: var(--copper); font-size: 0.6rem; }

/* ── Footer ── */
.site-footer { background-color: var(--deep-brown); padding: 3rem 0 1.5rem; border-top: 2px solid var(--copper); }
.footer-brand { font-family: 'Playfair Display', serif; color: var(--copper); font-size: 1.2rem; letter-spacing: 2px; margin-bottom: 0.5rem; }
.site-footer p, .site-footer a { color: rgba(255,248,240,0.7); font-size: 0.85rem; text-decoration: none; }
.site-footer a:hover { color: var(--copper); }
.site-footer h6 { color: var(--copper); font-size: 0.7rem; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 1rem; }
.footer-links { list-style: none; padding: 0; }
.footer-links li { margin-bottom: 0.4rem; }
.footer-bottom { border-top: 1px solid rgba(255,248,240,0.1); margin-top: 2rem; padding-top: 1rem; text-align: center; }

/* ── Responsive ── */
@media (max-width: 767px) {
  .hero { min-height: auto; padding: 2.5rem 0; }
  .hero h1 { font-size: 2rem; }
  .hero-img { height: 280px; }
  .carousel-img { height: 260px; }
  .section-header h2 { font-size: 1.7rem; }
}
```

- [ ] **Step 3: Verify style.css created**

```bash
ls "c:\Development\Websites\Whisky\style.css"
```

Expected: file listed, size > 0.

- [ ] **Step 4: Commit**

```bash
cd "c:\Development\Websites\Whisky"
git add style.css
git commit -m "feat: add shared warm amber CSS theme"
```

---

## Task 2: Home Page (`index.html`)

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create `index.html`**

Create `c:\Development\Websites\Whisky\index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Home — The Whisky Vault</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
  <link href="style.css" rel="stylesheet">
</head>
<body>

  <nav class="navbar navbar-expand-lg navbar-whisky sticky-top">
    <div class="container">
      <a class="navbar-brand" href="index.html">THE WHISKY VAULT</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMain" aria-controls="navMain" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navMain">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link active" href="index.html">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="collection.html">The Collection</a></li>
          <li class="nav-item"><a class="nav-link" href="distilling.html">The Art of Distilling</a></li>
          <li class="nav-item"><a class="nav-link" href="tasting.html">Tasting Notes</a></li>
          <li class="nav-item"><a class="nav-link" href="rare.html">Rare &amp; Collectable</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <section class="hero">
    <div class="container">
      <div class="row align-items-center g-5">
        <div class="col-lg-6">
          <div class="hero-eyebrow">Est. in Excellence</div>
          <h1>Liquid History<br>in a Glass</h1>
          <div class="hero-divider"></div>
          <p class="mb-4">The world's most extraordinary whiskies — curated for collectors, connoisseurs, and those who believe that time is the greatest ingredient of all.</p>
          <a href="collection.html" class="btn-copper">Explore the Collection</a>
        </div>
        <div class="col-lg-6">
          <img src="https://images.unsplash.com/photo-1527281400683-1aae777175f8?w=800&q=80&fit=crop" alt="Whisky bottle" class="hero-img">
        </div>
      </div>
    </div>
  </section>

  <!-- Editorial Carousel -->
  <section class="py-0" style="background: var(--deep-brown);">
    <div class="container text-center pt-5 pb-3">
      <div class="eyebrow" style="font-size:0.72rem;letter-spacing:4px;text-transform:uppercase;color:var(--copper);margin-bottom:0.5rem;">Featured Expressions</div>
      <h2 style="color:var(--off-white);">From the Vault</h2>
      <div class="section-divider"></div>
    </div>
    <div id="editorialCarousel" class="carousel slide carousel-fade mt-4" data-bs-ride="carousel" data-bs-interval="5000">
      <div class="carousel-indicators">
        <button type="button" data-bs-target="#editorialCarousel" data-bs-slide-to="0" class="active" aria-current="true"></button>
        <button type="button" data-bs-target="#editorialCarousel" data-bs-slide-to="1"></button>
        <button type="button" data-bs-target="#editorialCarousel" data-bs-slide-to="2"></button>
        <button type="button" data-bs-target="#editorialCarousel" data-bs-slide-to="3"></button>
      </div>
      <div class="carousel-inner">
        <div class="carousel-item active">
          <img src="https://images.unsplash.com/photo-1569529465841-dfecdab7503b?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Macallan 1926">
          <div class="carousel-caption-custom">
            <h3>The Macallan 1926 Fine &amp; Rare</h3>
            <p>Speyside, Scotland &nbsp;·&nbsp; 60 Years Old &nbsp;·&nbsp; £2,100,000</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1516535794938-6063878f08cc?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Yamazaki 55">
          <div class="carousel-caption-custom">
            <h3>Yamazaki 55 Year Old</h3>
            <p>Japan &nbsp;·&nbsp; 55 Years Old &nbsp;·&nbsp; £450,000</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1547595628-c61a29f496f0?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Bowmore Black 1964">
          <div class="carousel-caption-custom">
            <h3>Bowmore Black Bowmore 1964</h3>
            <p>Islay, Scotland &nbsp;·&nbsp; 31 Years Old &nbsp;·&nbsp; £40,000</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1474552226712-ac0f0961a954?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Karuizawa 1960">
          <div class="carousel-caption-custom">
            <h3>Karuizawa 1960 52 Year Old</h3>
            <p>Japan &nbsp;·&nbsp; 52 Years Old &nbsp;·&nbsp; £120,000</p>
          </div>
        </div>
      </div>
      <button class="carousel-control-prev" type="button" data-bs-target="#editorialCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Previous</span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#editorialCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Next</span>
      </button>
    </div>
    <div class="pb-5"></div>
  </section>

  <!-- Bottle of the Month -->
  <section class="botm-section">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">Bottle of the Month</div>
        <h2>The Crown Jewel</h2>
        <div class="section-divider"></div>
      </div>
      <div class="row align-items-center g-5">
        <div class="col-lg-5">
          <img src="https://images.unsplash.com/photo-1560512823-829485b8bf24?w=700&q=80&fit=crop" alt="The Macallan 1926" class="img-fluid rounded" style="box-shadow:0 20px 60px rgba(44,24,16,0.2);">
        </div>
        <div class="col-lg-7">
          <div class="hero-eyebrow">The Macallan Distillery &nbsp;·&nbsp; Speyside, Scotland</div>
          <h2>The Macallan 1926<br>Fine &amp; Rare</h2>
          <div class="hero-divider"></div>
          <p class="mb-3">Distilled in 1926 and bottled 60 years later, this is widely considered the holy grail of whisky collecting. Only 40 bottles were ever produced — each a vessel of extraordinary history, with tasting notes that unfold across hours.</p>
          <p class="mb-4" style="font-style:italic;color:var(--saddle);font-size:0.95rem;">"Dried fruits, dark chocolate, worn leather, orange peel — a whisky that has transcended the category entirely."</p>
          <div class="d-flex align-items-center gap-3 flex-wrap">
            <span class="badge-price">£2,100,000</span>
            <a href="tasting.html" class="btn-outline-copper">Read Full Tasting Notes</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Ethos Strip -->
  <section class="ethos-strip">
    <div class="container">
      <blockquote>"The finest whisky is not merely a drink — it is a conversation between the distiller, the cask, and time itself."</blockquote>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="ethos-pillar">
            <i class="bi bi-geo-alt-fill"></i>
            <h5>Provenance</h5>
            <p>Every bottle we feature carries a documented lineage — distillery, vintage, cask number, and an unbroken chain of custody.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="ethos-pillar">
            <i class="bi bi-gem"></i>
            <h5>Rarity</h5>
            <p>We showcase only expressions that exist in genuinely limited quantities — many numbering fewer than 100 bottles worldwide.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="ethos-pillar">
            <i class="bi bi-award-fill"></i>
            <h5>Connoisseurship</h5>
            <p>Our notes are written by experienced tasters who understand that the finest whiskies reward patience, attention, and context.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="site-footer">
    <div class="container">
      <div class="row">
        <div class="col-lg-4 mb-4">
          <div class="footer-brand">THE WHISKY VAULT</div>
          <p>Celebrating the world's rarest and most extraordinary whisky expressions. For connoisseurs, collectors, and the deeply curious.</p>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>Navigate</h6>
          <ul class="footer-links">
            <li><a href="index.html">Home</a></li>
            <li><a href="collection.html">The Collection</a></li>
            <li><a href="distilling.html">The Art of Distilling</a></li>
            <li><a href="tasting.html">Tasting Notes</a></li>
            <li><a href="rare.html">Rare &amp; Collectable</a></li>
          </ul>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>For Connoisseurs Only</h6>
          <p>The Whisky Vault is an editorial showcase dedicated to the finest liquid treasures ever created. Every bottle represents decades of craft, patience, and extraordinary provenance.</p>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2026 The Whisky Vault. All prices are indicative and subject to market conditions.</p>
      </div>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `c:\Development\Websites\Whisky\index.html` in a browser. Check:
- Dark brown sticky navbar with copper "THE WHISKY VAULT" brand
- Cream hero section, bottle image right, CTA button visible
- Dark section with auto-playing carousel (5 s interval, fade transition)
- Cream "Bottle of the Month" two-column section
- Copper ethos strip with three pillars
- Dark footer with copper top border

- [ ] **Step 3: Commit**

```bash
cd "c:\Development\Websites\Whisky"
git add index.html
git commit -m "feat: add home page with hero, editorial carousel and ethos strip"
```

---

## Task 3: Collection Page (`collection.html`)

**Files:**
- Create: `collection.html`

- [ ] **Step 1: Create `collection.html`**

Create `c:\Development\Websites\Whisky\collection.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>The Collection — The Whisky Vault</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
  <link href="style.css" rel="stylesheet">
</head>
<body>

  <nav class="navbar navbar-expand-lg navbar-whisky sticky-top">
    <div class="container">
      <a class="navbar-brand" href="index.html">THE WHISKY VAULT</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMain" aria-controls="navMain" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navMain">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="index.html">Home</a></li>
          <li class="nav-item"><a class="nav-link active" href="collection.html">The Collection</a></li>
          <li class="nav-item"><a class="nav-link" href="distilling.html">The Art of Distilling</a></li>
          <li class="nav-item"><a class="nav-link" href="tasting.html">Tasting Notes</a></li>
          <li class="nav-item"><a class="nav-link" href="rare.html">Rare &amp; Collectable</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <section class="hero-inner" style="background:var(--cream);">
    <div class="container">
      <div class="row align-items-center g-5">
        <div class="col-lg-6">
          <div class="hero-eyebrow">Curated for the Discerning</div>
          <h1>The World's Finest<br>Expressions</h1>
          <div class="hero-divider"></div>
          <p>Six bottles. Six countries. Six once-in-a-lifetime opportunities. Each expression featured here represents the absolute pinnacle of the distiller's craft.</p>
        </div>
        <div class="col-lg-6">
          <img src="https://images.unsplash.com/photo-1516535794938-6063878f08cc?w=800&q=80&fit=crop" alt="Whisky bottles" class="hero-img" style="height:360px;">
        </div>
      </div>
    </div>
  </section>

  <!-- Featured Carousel -->
  <section style="background:var(--deep-brown);padding-bottom:3rem;">
    <div id="collectionCarousel" class="carousel slide" data-bs-ride="carousel" data-bs-interval="4500">
      <div class="carousel-indicators">
        <button type="button" data-bs-target="#collectionCarousel" data-bs-slide-to="0" class="active" aria-current="true"></button>
        <button type="button" data-bs-target="#collectionCarousel" data-bs-slide-to="1"></button>
        <button type="button" data-bs-target="#collectionCarousel" data-bs-slide-to="2"></button>
      </div>
      <div class="carousel-inner">
        <div class="carousel-item active">
          <img src="https://images.unsplash.com/photo-1560512823-829485b8bf24?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Macallan 1926">
          <div class="carousel-caption-custom">
            <h3>The Macallan 1926 — Crown of the Collection</h3>
            <p>Only 40 bottles exist worldwide &nbsp;·&nbsp; Auction record: £2,100,000</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1474552226712-ac0f0961a954?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Yamazaki 55">
          <div class="carousel-caption-custom">
            <h3>Yamazaki 55 Year Old — The Pride of Japan</h3>
            <p>Aged in rare Mizunara oak &nbsp;·&nbsp; £450,000</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1547595628-c61a29f496f0?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Karuizawa 1960">
          <div class="carousel-caption-custom">
            <h3>Karuizawa 1960 — A Ghost Distillery's Legacy</h3>
            <p>Distillery closed in 2000 &nbsp;·&nbsp; £120,000</p>
          </div>
        </div>
      </div>
      <button class="carousel-control-prev" type="button" data-bs-target="#collectionCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Previous</span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#collectionCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Next</span>
      </button>
    </div>
  </section>

  <!-- Collection Grid -->
  <section class="py-5" style="background:var(--cream);">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">The Six Bottles</div>
        <h2>A World of Rarity</h2>
        <div class="section-divider"></div>
      </div>
      <div class="row g-4">

        <!-- Card 1 -->
        <div class="col-lg-4 col-md-6">
          <div class="whisky-card">
            <img src="https://images.unsplash.com/photo-1560512823-829485b8bf24?w=600&q=80&fit=crop" alt="Macallan 1926" class="whisky-card-img">
            <div class="card-body">
              <div class="whisky-origin">🏴󠁧󠁢󠁳󠁣󠁴󠁿 Speyside, Scotland</div>
              <h5>The Macallan 1926<br>Fine &amp; Rare</h5>
              <div class="d-flex align-items-center gap-2 mb-2">
                <span class="badge-age">60 Years Old</span>
              </div>
              <p class="tasting-teaser">"Dried fruits, dark chocolate, worn leather — a whisky that has transcended the category."</p>
              <div class="d-flex justify-content-between align-items-center mt-3">
                <span class="badge-price">£2,100,000</span>
                <a href="tasting.html" class="btn-outline-copper" style="font-size:0.7rem;padding:0.4rem 1rem;">Tasting Notes</a>
              </div>
            </div>
          </div>
        </div>

        <!-- Card 2 -->
        <div class="col-lg-4 col-md-6">
          <div class="whisky-card">
            <img src="https://images.unsplash.com/photo-1474552226712-ac0f0961a954?w=600&q=80&fit=crop" alt="Yamazaki 55" class="whisky-card-img">
            <div class="card-body">
              <div class="whisky-origin">🇯🇵 Osaka, Japan</div>
              <h5>Yamazaki<br>55 Year Old</h5>
              <div class="d-flex align-items-center gap-2 mb-2">
                <span class="badge-age">55 Years Old</span>
              </div>
              <p class="tasting-teaser">"Sandalwood, candied citrus, Mizunara oak — silky refinement beyond compare."</p>
              <div class="d-flex justify-content-between align-items-center mt-3">
                <span class="badge-price">£450,000</span>
                <a href="tasting.html" class="btn-outline-copper" style="font-size:0.7rem;padding:0.4rem 1rem;">Tasting Notes</a>
              </div>
            </div>
          </div>
        </div>

        <!-- Card 3 -->
        <div class="col-lg-4 col-md-6">
          <div class="whisky-card">
            <img src="https://images.unsplash.com/photo-1547595628-c61a29f496f0?w=600&q=80&fit=crop" alt="Bowmore Black 1964" class="whisky-card-img">
            <div class="card-body">
              <div class="whisky-origin">🏴󠁧󠁢󠁳󠁣󠁴󠁿 Islay, Scotland</div>
              <h5>Bowmore Black<br>Bowmore 1964</h5>
              <div class="d-flex align-items-center gap-2 mb-2">
                <span class="badge-age">31 Years Old</span>
              </div>
              <p class="tasting-teaser">"Sea salt, dark chocolate, coastal peat — an Islay masterpiece of time and tide."</p>
              <div class="d-flex justify-content-between align-items-center mt-3">
                <span class="badge-price">£40,000</span>
                <a href="tasting.html" class="btn-outline-copper" style="font-size:0.7rem;padding:0.4rem 1rem;">Tasting Notes</a>
              </div>
            </div>
          </div>
        </div>

        <!-- Card 4 -->
        <div class="col-lg-4 col-md-6">
          <div class="whisky-card">
            <img src="https://images.unsplash.com/photo-1569529465841-dfecdab7503b?w=600&q=80&fit=crop" alt="Karuizawa 1960" class="whisky-card-img">
            <div class="card-body">
              <div class="whisky-origin">🇯🇵 Nagano, Japan</div>
              <h5>Karuizawa 1960<br>52 Year Old</h5>
              <div class="d-flex align-items-center gap-2 mb-2">
                <span class="badge-age">52 Years Old</span>
              </div>
              <p class="tasting-teaser">"Ancient Sherry cask richness — raisin, walnut oil, leather-bound books."</p>
              <div class="d-flex justify-content-between align-items-center mt-3">
                <span class="badge-price">£120,000</span>
                <a href="tasting.html" class="btn-outline-copper" style="font-size:0.7rem;padding:0.4rem 1rem;">Tasting Notes</a>
              </div>
            </div>
          </div>
        </div>

        <!-- Card 5 -->
        <div class="col-lg-4 col-md-6">
          <div class="whisky-card">
            <img src="https://images.unsplash.com/photo-1527281400683-1aae777175f8?w=600&q=80&fit=crop" alt="Dalmore 62" class="whisky-card-img">
            <div class="card-body">
              <div class="whisky-origin">🏴󠁧󠁢󠁳󠁣󠁴󠁿 Highlands, Scotland</div>
              <h5>The Dalmore 62 Year Old<br>Trinitas</h5>
              <div class="d-flex align-items-center gap-2 mb-2">
                <span class="badge-age">62 Years Old</span>
              </div>
              <p class="tasting-teaser">"Chocolate orange, plum pudding, ginger preserve — mahogany richness in a glass."</p>
              <div class="d-flex justify-content-between align-items-center mt-3">
                <span class="badge-price">£100,000</span>
                <a href="tasting.html" class="btn-outline-copper" style="font-size:0.7rem;padding:0.4rem 1rem;">Tasting Notes</a>
              </div>
            </div>
          </div>
        </div>

        <!-- Card 6 -->
        <div class="col-lg-4 col-md-6">
          <div class="whisky-card">
            <img src="https://images.unsplash.com/photo-1516535794938-6063878f08cc?w=600&q=80&fit=crop" alt="Midleton Silent Distillery" class="whisky-card-img">
            <div class="card-body">
              <div class="whisky-origin">🇮🇪 Cork, Ireland</div>
              <h5>Midleton Very Rare<br>Silent Distillery Ch.1</h5>
              <div class="d-flex align-items-center gap-2 mb-2">
                <span class="badge-age">45 Years Old</span>
              </div>
              <p class="tasting-teaser">"Honeysuckle, vanilla cream, ripe pear — the soul of Irish whiskey in one bottle."</p>
              <div class="d-flex justify-content-between align-items-center mt-3">
                <span class="badge-price">£50,000</span>
                <a href="tasting.html" class="btn-outline-copper" style="font-size:0.7rem;padding:0.4rem 1rem;">Tasting Notes</a>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <footer class="site-footer">
    <div class="container">
      <div class="row">
        <div class="col-lg-4 mb-4">
          <div class="footer-brand">THE WHISKY VAULT</div>
          <p>Celebrating the world's rarest and most extraordinary whisky expressions. For connoisseurs, collectors, and the deeply curious.</p>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>Navigate</h6>
          <ul class="footer-links">
            <li><a href="index.html">Home</a></li>
            <li><a href="collection.html">The Collection</a></li>
            <li><a href="distilling.html">The Art of Distilling</a></li>
            <li><a href="tasting.html">Tasting Notes</a></li>
            <li><a href="rare.html">Rare &amp; Collectable</a></li>
          </ul>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>For Connoisseurs Only</h6>
          <p>The Whisky Vault is an editorial showcase dedicated to the finest liquid treasures ever created. Every bottle represents decades of craft, patience, and extraordinary provenance.</p>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2026 The Whisky Vault. All prices are indicative and subject to market conditions.</p>
      </div>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `collection.html`. Check:
- Inner hero (45 vh, not full screen)
- Carousel auto-plays with 3 slides
- 6 cards in a 3-column grid, each with image, origin, age badge, teaser note, price badge, and "Tasting Notes" link

- [ ] **Step 3: Commit**

```bash
cd "c:\Development\Websites\Whisky"
git add collection.html
git commit -m "feat: add collection page with 6-bottle card grid and carousel"
```

---

## Task 4: Distilling Page (`distilling.html`)

**Files:**
- Create: `distilling.html`

- [ ] **Step 1: Create `distilling.html`**

Create `c:\Development\Websites\Whisky\distilling.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>The Art of Distilling — The Whisky Vault</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
  <link href="style.css" rel="stylesheet">
</head>
<body>

  <nav class="navbar navbar-expand-lg navbar-whisky sticky-top">
    <div class="container">
      <a class="navbar-brand" href="index.html">THE WHISKY VAULT</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMain" aria-controls="navMain" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navMain">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="index.html">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="collection.html">The Collection</a></li>
          <li class="nav-item"><a class="nav-link active" href="distilling.html">The Art of Distilling</a></li>
          <li class="nav-item"><a class="nav-link" href="tasting.html">Tasting Notes</a></li>
          <li class="nav-item"><a class="nav-link" href="rare.html">Rare &amp; Collectable</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <section class="hero-inner" style="background:var(--cream);">
    <div class="container">
      <div class="row align-items-center g-5">
        <div class="col-lg-6">
          <div class="hero-eyebrow">Craftsmanship &amp; Heritage</div>
          <h1>Where Craft<br>Meets Time</h1>
          <div class="hero-divider"></div>
          <p>Every drop of great whisky begins the same way — with water, grain, yeast, and years of patience. Understanding the process is the first step to appreciating the spirit.</p>
        </div>
        <div class="col-lg-6">
          <img src="https://images.unsplash.com/photo-1528360983277-13d401cdc186?w=800&q=80&fit=crop" alt="Copper pot stills" class="hero-img" style="height:360px;">
        </div>
      </div>
    </div>
  </section>

  <!-- Process Timeline -->
  <section class="py-5" style="background:var(--off-white);">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">From Grain to Glass</div>
        <h2>The Six Steps</h2>
        <div class="section-divider"></div>
      </div>
      <div class="row g-4">

        <div class="col-lg-4 col-md-6">
          <div class="timeline-step">
            <img src="https://images.unsplash.com/photo-1547595628-c61a29f496f0?w=400&q=80&fit=crop" alt="Malting">
            <div class="timeline-number">1</div>
            <h5>Malting</h5>
            <p>Barley is steeped in water until it begins to germinate, activating the enzymes needed to convert starches into fermentable sugars. It is then dried in a kiln — over peat fires at Islay distilleries — to halt germination and impart flavour.</p>
          </div>
        </div>

        <div class="col-lg-4 col-md-6">
          <div class="timeline-step">
            <img src="https://images.unsplash.com/photo-1516535794938-6063878f08cc?w=400&q=80&fit=crop" alt="Mashing">
            <div class="timeline-number">2</div>
            <h5>Mashing</h5>
            <p>Ground malt (grist) is mixed with hot water in a large vessel called a mash tun. The hot water activates the enzymes, dissolving the sugars into a sweet liquid called wort. The spent grain solids are removed and used as animal feed.</p>
          </div>
        </div>

        <div class="col-lg-4 col-md-6">
          <div class="timeline-step">
            <img src="https://images.unsplash.com/photo-1569529465841-dfecdab7503b?w=400&q=80&fit=crop" alt="Fermentation">
            <div class="timeline-number">3</div>
            <h5>Fermentation</h5>
            <p>Yeast is added to the cooled wort in large wooden or steel washbacks. Over 48–96 hours, yeast converts the sugars to alcohol and CO₂, producing a liquid called wash (approximately 8% ABV) with complex fruity and floral character.</p>
          </div>
        </div>

        <div class="col-lg-4 col-md-6">
          <div class="timeline-step">
            <img src="https://images.unsplash.com/photo-1528360983277-13d401cdc186?w=400&q=80&fit=crop" alt="Distillation">
            <div class="timeline-number">4</div>
            <h5>Distillation</h5>
            <p>The wash is heated in copper pot stills. Alcohol vapour rises, condenses, and is collected. Most Scotch malt whiskies are distilled twice — the second distillation in the spirit still produces new make spirit at around 65–70% ABV.</p>
          </div>
        </div>

        <div class="col-lg-4 col-md-6">
          <div class="timeline-step">
            <img src="https://images.unsplash.com/photo-1560512823-829485b8bf24?w=400&q=80&fit=crop" alt="Maturation">
            <div class="timeline-number">5</div>
            <h5>Maturation</h5>
            <p>New make spirit enters oak casks — previously used for Sherry, Bourbon, or Port — and rests in bonded warehouses for years, decades, or even generations. The cask contributes up to 70% of the final flavour: colour, sweetness, spice, and structure.</p>
          </div>
        </div>

        <div class="col-lg-4 col-md-6">
          <div class="timeline-step">
            <img src="https://images.unsplash.com/photo-1474552226712-ac0f0961a954?w=400&q=80&fit=crop" alt="Bottling">
            <div class="timeline-number">6</div>
            <h5>Bottling</h5>
            <p>The master distiller or blender selects only the finest casks for bottling — often at cask strength (55–65% ABV) for collector expressions. Non-chill filtration preserves the natural oils and texture that give premium whiskies their distinctive mouthfeel.</p>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- Distillery Image Carousel -->
  <section style="background:var(--deep-brown);padding:3rem 0;">
    <div class="container text-center mb-4">
      <div style="font-size:0.72rem;letter-spacing:4px;text-transform:uppercase;color:var(--copper);margin-bottom:0.5rem;">Inside the Distillery</div>
      <h2 style="color:var(--off-white);">Where Legend is Made</h2>
      <div class="section-divider"></div>
    </div>
    <div id="distilleryCarousel" class="carousel slide" data-bs-ride="carousel" data-bs-interval="4000">
      <div class="carousel-indicators">
        <button type="button" data-bs-target="#distilleryCarousel" data-bs-slide-to="0" class="active" aria-current="true"></button>
        <button type="button" data-bs-target="#distilleryCarousel" data-bs-slide-to="1"></button>
        <button type="button" data-bs-target="#distilleryCarousel" data-bs-slide-to="2"></button>
        <button type="button" data-bs-target="#distilleryCarousel" data-bs-slide-to="3"></button>
      </div>
      <div class="carousel-inner">
        <div class="carousel-item active">
          <img src="https://images.unsplash.com/photo-1528360983277-13d401cdc186?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Copper pot stills">
          <div class="carousel-caption-custom">
            <h3>The Copper Pot Still</h3>
            <p>The shape of the still directly influences the character of the spirit — taller stills produce lighter, more floral whiskies.</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1547595628-c61a29f496f0?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Cask warehouse">
          <div class="carousel-caption-custom">
            <h3>The Dunnage Warehouse</h3>
            <p>Traditional low-roofed warehouses maintain consistent temperature and humidity — ideal conditions for slow, complex maturation.</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1516535794938-6063878f08cc?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Casks">
          <div class="carousel-caption-custom">
            <h3>The Cask — Heart of the Whisky</h3>
            <p>Each cask is chosen by the master distiller for its previous contents, toasting level, and the flavour it will impart over decades.</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1560512823-829485b8bf24?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Bottling">
          <div class="carousel-caption-custom">
            <h3>The Final Selection</h3>
            <p>Of thousands of casks, only the most exceptional are chosen — a decision that separates the memorable from the extraordinary.</p>
          </div>
        </div>
      </div>
      <button class="carousel-control-prev" type="button" data-bs-target="#distilleryCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Previous</span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#distilleryCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Next</span>
      </button>
    </div>
  </section>

  <!-- Cask Types -->
  <section class="py-5" style="background:var(--cream);">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">The Oak Influence</div>
        <h2>Cask Types &amp; Their Flavours</h2>
        <div class="section-divider"></div>
      </div>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="cask-card">
            <h4>Sherry Butt</h4>
            <div class="cask-origin">Jerez, Spain · 500 litre</div>
            <p>Previously used to age Oloroso or Pedro Ximénez Sherry, these large casks impart rich, dried-fruit character — dark plum, raisin, fig, walnut, and Christmas cake spice. Whiskies aged in Sherry butts are typically deep mahogany in colour.</p>
            <div class="cask-examples">Used by: The Macallan, Glenfarclas, GlenDronach</div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="cask-card">
            <h4>Ex-Bourbon Barrel</h4>
            <div class="cask-origin">Kentucky, USA · 200 litre</div>
            <p>American white oak barrels, charred on the inside, that previously held Bourbon. They contribute vanilla, coconut, caramel, honey, and a gentle sweetness. The smaller size means more oak contact per litre, producing quicker maturation.</p>
            <div class="cask-examples">Used by: Yamazaki, Auchentoshan, Glenmorangie</div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="cask-card">
            <h4>Port Pipe</h4>
            <div class="cask-origin">Douro Valley, Portugal · 550 litre</div>
            <p>Casks that held vintage Port wine deliver a distinctive ruby-red hue and flavours of dark berries, dried rose, mocha, and rich fruit. Port-finished whiskies are prized for their complexity and deep colour.</p>
            <div class="cask-examples">Used by: The Dalmore, Glenmorangie Quinta Ruban</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer class="site-footer">
    <div class="container">
      <div class="row">
        <div class="col-lg-4 mb-4">
          <div class="footer-brand">THE WHISKY VAULT</div>
          <p>Celebrating the world's rarest and most extraordinary whisky expressions. For connoisseurs, collectors, and the deeply curious.</p>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>Navigate</h6>
          <ul class="footer-links">
            <li><a href="index.html">Home</a></li>
            <li><a href="collection.html">The Collection</a></li>
            <li><a href="distilling.html">The Art of Distilling</a></li>
            <li><a href="tasting.html">Tasting Notes</a></li>
            <li><a href="rare.html">Rare &amp; Collectable</a></li>
          </ul>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>For Connoisseurs Only</h6>
          <p>The Whisky Vault is an editorial showcase dedicated to the finest liquid treasures ever created. Every bottle represents decades of craft, patience, and extraordinary provenance.</p>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2026 The Whisky Vault. All prices are indicative and subject to market conditions.</p>
      </div>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `distilling.html`. Check:
- Inner hero with copper pot still image
- 6-step timeline grid, each step has image + number circle + title + description
- Distillery image carousel (4 slides, auto-plays)
- 3 cask type cards with flavour descriptions

- [ ] **Step 3: Commit**

```bash
cd "c:\Development\Websites\Whisky"
git add distilling.html
git commit -m "feat: add distilling page with process timeline, carousel and cask types"
```

---

## Task 5: Tasting Notes Page (`tasting.html`)

**Files:**
- Create: `tasting.html`

- [ ] **Step 1: Create `tasting.html`**

Create `c:\Development\Websites\Whisky\tasting.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tasting Notes — The Whisky Vault</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
  <link href="style.css" rel="stylesheet">
</head>
<body>

  <nav class="navbar navbar-expand-lg navbar-whisky sticky-top">
    <div class="container">
      <a class="navbar-brand" href="index.html">THE WHISKY VAULT</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMain" aria-controls="navMain" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navMain">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="index.html">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="collection.html">The Collection</a></li>
          <li class="nav-item"><a class="nav-link" href="distilling.html">The Art of Distilling</a></li>
          <li class="nav-item"><a class="nav-link active" href="tasting.html">Tasting Notes</a></li>
          <li class="nav-item"><a class="nav-link" href="rare.html">Rare &amp; Collectable</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <section class="hero-inner" style="background:var(--cream);">
    <div class="container">
      <div class="row align-items-center g-5">
        <div class="col-lg-6">
          <div class="hero-eyebrow">Nose · Palate · Finish</div>
          <h1>From Nose<br>to Finish</h1>
          <div class="hero-divider"></div>
          <p>The language of whisky tasting is precise, sensory, and deeply personal. These notes are our attempt to translate the untranslatable — to put words to something that can only truly be understood in the glass.</p>
        </div>
        <div class="col-lg-6">
          <img src="https://images.unsplash.com/photo-1474552226712-ac0f0961a954?w=800&q=80&fit=crop" alt="Whisky in glass" class="hero-img" style="height:360px;">
        </div>
      </div>
    </div>
  </section>

  <!-- How to Taste -->
  <section class="py-5" style="background:var(--off-white);">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">The Technique</div>
        <h2>How to Taste Whisky</h2>
        <div class="section-divider"></div>
      </div>
      <div class="row g-5 align-items-start">
        <div class="col-lg-7">
          <p>Begin by pouring a measure — around 30ml — into a tulip-shaped glass. Allow the whisky to rest for a minute. Then bring the glass slowly to your nose with your mouth slightly open, letting the alcohol vapour dissipate before the aromas reach you.</p>
          <p>For the palate, take a small sip and let it coat your entire mouth before swallowing. Add a few drops of still water to open up the spirit — particularly useful for cask-strength expressions above 55% ABV. Notice how the flavours evolve over 30–60 seconds.</p>
          <p class="mb-0">The finish is what remains after swallowing. The finest whiskies can sustain a complex, evolving finish for several minutes — a hallmark of extraordinary maturation.</p>
        </div>
        <div class="col-lg-5">
          <div style="background:var(--cream);border:1px solid #e8d5be;border-radius:4px;padding:1.5rem;">
            <h5 style="color:var(--copper);margin-bottom:1rem;font-size:0.85rem;letter-spacing:2px;text-transform:uppercase;">Flavour Categories</h5>
            <div class="d-flex flex-wrap gap-2">
              <span class="badge-age">Fruity</span>
              <span class="badge-age">Floral</span>
              <span class="badge-age">Peaty</span>
              <span class="badge-age">Spicy</span>
              <span class="badge-age">Woody</span>
              <span class="badge-age">Sweet</span>
              <span class="badge-age">Nutty</span>
              <span class="badge-age">Coastal</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Tasting Accordion -->
  <section class="py-5" style="background:var(--cream);">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">The Six Bottles</div>
        <h2>Tasting Notes</h2>
        <div class="section-divider"></div>
      </div>
      <div class="accordion accordion-whisky" id="tastingAccordion">

        <!-- 1: Macallan 1926 -->
        <div class="accordion-item border-0 mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#note1" aria-expanded="true" aria-controls="note1">
              <span class="me-auto">The Macallan 1926 Fine &amp; Rare &nbsp; 🏴󠁧󠁢󠁳󠁣󠁴󠁿</span>
              <span class="score-badge ms-3 me-3">99 / 100</span>
            </button>
          </h2>
          <div id="note1" class="accordion-collapse collapse show" data-bs-parent="#tastingAccordion">
            <div class="accordion-body">
              <div class="row g-4">
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-droplet-half"></i> Nose</div>
                  <ul class="tasting-notes-list">
                    <li>Dried fruits — fig, Medjool date, sultana</li>
                    <li>Dark chocolate and bitter orange peel</li>
                    <li>Worn leather and aged mahogany</li>
                    <li>Faint cigar box and Moroccan spice</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-cup-hot"></i> Palate</div>
                  <ul class="tasting-notes-list">
                    <li>Rich Oloroso Sherry — sultanas, raisin</li>
                    <li>Beeswax and dark treacle</li>
                    <li>Cinnamon bark and all-spice</li>
                    <li>Deep tobacco and old leather</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-stars"></i> Finish</div>
                  <span class="finish-length">Exceptional</span>
                  <p style="font-size:0.875rem;">Endless. Dark dried fruit gives way to bitter chocolate, drying oak tannins and a warmth that lingers for many minutes. Nothing compares.</p>
                </div>
              </div>
              <div class="mt-3">
                <span class="meta-pill">60 Years Old</span>
                <span class="meta-pill">Speyside, Scotland</span>
                <span class="meta-pill">Sherry Butt</span>
                <span class="meta-pill">43% ABV</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 2: Yamazaki 55 -->
        <div class="accordion-item border-0 mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#note2" aria-expanded="false" aria-controls="note2">
              <span class="me-auto">Yamazaki 55 Year Old &nbsp; 🇯🇵</span>
              <span class="score-badge ms-3 me-3">98 / 100</span>
            </button>
          </h2>
          <div id="note2" class="accordion-collapse collapse" data-bs-parent="#tastingAccordion">
            <div class="accordion-body">
              <div class="row g-4">
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-droplet-half"></i> Nose</div>
                  <ul class="tasting-notes-list">
                    <li>Sandalwood and aged Mizunara oak</li>
                    <li>Candied yuzu and dried mango</li>
                    <li>White jasmine blossom</li>
                    <li>Delicate incense and sweet cedar</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-cup-hot"></i> Palate</div>
                  <ul class="tasting-notes-list">
                    <li>White peach and caramelised vanilla</li>
                    <li>Cardamom and star anise</li>
                    <li>Silky coconut and toasted oak</li>
                    <li>Gentle smoke rising at the back</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-stars"></i> Finish</div>
                  <span class="finish-length">Very Long</span>
                  <p style="font-size:0.875rem;">Extraordinarily elegant — delicate oak spice, exotic fruit, and a fading whisper of Mizunara incense. Japan's greatest expression of restraint.</p>
                </div>
              </div>
              <div class="mt-3">
                <span class="meta-pill">55 Years Old</span>
                <span class="meta-pill">Osaka, Japan</span>
                <span class="meta-pill">Mizunara Oak</span>
                <span class="meta-pill">43% ABV</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 3: Bowmore Black 1964 -->
        <div class="accordion-item border-0 mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#note3" aria-expanded="false" aria-controls="note3">
              <span class="me-auto">Bowmore Black Bowmore 1964 &nbsp; 🏴󠁧󠁢󠁳󠁣󠁴󠁿</span>
              <span class="score-badge ms-3 me-3">97 / 100</span>
            </button>
          </h2>
          <div id="note3" class="accordion-collapse collapse" data-bs-parent="#tastingAccordion">
            <div class="accordion-body">
              <div class="row g-4">
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-droplet-half"></i> Nose</div>
                  <ul class="tasting-notes-list">
                    <li>Sea salt and Atlantic brine</li>
                    <li>Rich dark chocolate and espresso</li>
                    <li>Medicinal coastal peat smoke</li>
                    <li>Black cherry and aged leather</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-cup-hot"></i> Palate</div>
                  <ul class="tasting-notes-list">
                    <li>Intense, warming Islay peat</li>
                    <li>Bitter orange marmalade</li>
                    <li>Coconut oil and dark truffle</li>
                    <li>Iodine and antique furniture wax</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-stars"></i> Finish</div>
                  <span class="finish-length">Long</span>
                  <p style="font-size:0.875rem;">Medicinal smoke persists alongside dark berry sweetness and a final wave of salty sea air. Unmistakably Islay, unmistakably great.</p>
                </div>
              </div>
              <div class="mt-3">
                <span class="meta-pill">31 Years Old</span>
                <span class="meta-pill">Islay, Scotland</span>
                <span class="meta-pill">Sherry Butt</span>
                <span class="meta-pill">49.9% ABV</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 4: Karuizawa 1960 -->
        <div class="accordion-item border-0 mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#note4" aria-expanded="false" aria-controls="note4">
              <span class="me-auto">Karuizawa 1960 52 Year Old &nbsp; 🇯🇵</span>
              <span class="score-badge ms-3 me-3">97 / 100</span>
            </button>
          </h2>
          <div id="note4" class="accordion-collapse collapse" data-bs-parent="#tastingAccordion">
            <div class="accordion-body">
              <div class="row g-4">
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-droplet-half"></i> Nose</div>
                  <ul class="tasting-notes-list">
                    <li>Ancient Sherry cask — raisin, walnut</li>
                    <li>Dried rose petals and dark plum</li>
                    <li>Leather-bound books and camphor</li>
                    <li>Rich beef jus and umami depth</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-cup-hot"></i> Palate</div>
                  <ul class="tasting-notes-list">
                    <li>Prune and soy caramel</li>
                    <li>Clove, nutmeg and star anise</li>
                    <li>Sandalwood and dark miso</li>
                    <li>Tar, liquorice and bitter orange</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-stars"></i> Finish</div>
                  <span class="finish-length">Very Long</span>
                  <p style="font-size:0.875rem;">Deeply warming with persistent spice. A ghost distillery's final gift — impossible to replicate, irreplaceable once gone.</p>
                </div>
              </div>
              <div class="mt-3">
                <span class="meta-pill">52 Years Old</span>
                <span class="meta-pill">Nagano, Japan</span>
                <span class="meta-pill">Sherry Butt</span>
                <span class="meta-pill">52.1% ABV</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 5: Dalmore 62 -->
        <div class="accordion-item border-0 mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#note5" aria-expanded="false" aria-controls="note5">
              <span class="me-auto">The Dalmore 62 Year Old Trinitas &nbsp; 🏴󠁧󠁢󠁳󠁣󠁴󠁿</span>
              <span class="score-badge ms-3 me-3">96 / 100</span>
            </button>
          </h2>
          <div id="note5" class="accordion-collapse collapse" data-bs-parent="#tastingAccordion">
            <div class="accordion-body">
              <div class="row g-4">
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-droplet-half"></i> Nose</div>
                  <ul class="tasting-notes-list">
                    <li>Dark chocolate and orange truffle</li>
                    <li>Fresh pine resin and old oak</li>
                    <li>Dried fig and warm toffee</li>
                    <li>Subtle Highland peat smoke</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-cup-hot"></i> Palate</div>
                  <ul class="tasting-notes-list">
                    <li>Mahogany richness and plum pudding</li>
                    <li>Preserved ginger and dark cherry</li>
                    <li>Espresso and bittersweet marmalade</li>
                    <li>Deep winter spice and clove</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-stars"></i> Finish</div>
                  <span class="finish-length">Exceptional</span>
                  <p style="font-size:0.875rem;">Warming, spiced, and extraordinarily complex. Vanilla and oak tannins linger alongside dark fruit for many long minutes.</p>
                </div>
              </div>
              <div class="mt-3">
                <span class="meta-pill">62 Years Old</span>
                <span class="meta-pill">Highlands, Scotland</span>
                <span class="meta-pill">Multi-cask</span>
                <span class="meta-pill">42% ABV</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 6: Midleton Silent Distillery -->
        <div class="accordion-item border-0 mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#note6" aria-expanded="false" aria-controls="note6">
              <span class="me-auto">Midleton Very Rare Silent Distillery Ch.1 &nbsp; 🇮🇪</span>
              <span class="score-badge ms-3 me-3">95 / 100</span>
            </button>
          </h2>
          <div id="note6" class="accordion-collapse collapse" data-bs-parent="#tastingAccordion">
            <div class="accordion-body">
              <div class="row g-4">
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-droplet-half"></i> Nose</div>
                  <ul class="tasting-notes-list">
                    <li>Honeysuckle and meadow flowers</li>
                    <li>Vanilla cream and barley sugar</li>
                    <li>Green apple and ripe Conference pear</li>
                    <li>Light toasted oak and coconut</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-cup-hot"></i> Palate</div>
                  <ul class="tasting-notes-list">
                    <li>Smooth triple-distilled Irish character</li>
                    <li>Vanilla custard and ripe pear</li>
                    <li>Gentle toasted oak spice</li>
                    <li>Meadow grass and cereal sweetness</li>
                  </ul>
                </div>
                <div class="col-md-4">
                  <div class="tasting-sub-head"><i class="bi bi-stars"></i> Finish</div>
                  <span class="finish-length">Long</span>
                  <p style="font-size:0.875rem;">Medium-long, clean and elegantly sweet. Vanilla fades to a gentle cereal note — the very definition of Irish whiskey grace.</p>
                </div>
              </div>
              <div class="mt-3">
                <span class="meta-pill">45 Years Old</span>
                <span class="meta-pill">Cork, Ireland</span>
                <span class="meta-pill">Ex-Bourbon</span>
                <span class="meta-pill">48.5% ABV</span>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- Food Pairing Strip -->
  <section class="pairing-strip">
    <div class="container">
      <div class="section-header mb-4">
        <div class="eyebrow" style="color:var(--amber);">At the Table</div>
        <h2 style="color:var(--off-white);">Food Pairings</h2>
        <div class="section-divider"></div>
      </div>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="pairing-card">
            <i class="bi bi-star-fill"></i>
            <h5>Dark Chocolate (70%+)</h5>
            <p>The bittersweet intensity of dark chocolate mirrors the dried fruit and tannin character of Sherry-aged whiskies. Best with: Macallan 1926, Karuizawa 1960.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="pairing-card">
            <i class="bi bi-fish"></i>
            <h5>Cold-Smoked Salmon</h5>
            <p>The oily richness of smoked salmon complements the coastal peat and brine of Islay whiskies beautifully. Best with: Bowmore Black Bowmore 1964.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="pairing-card">
            <i class="bi bi-egg-fried"></i>
            <h5>Aged Comté or Cheddar</h5>
            <p>The crystalline, nutty richness of aged hard cheese softens tannins and brings out vanilla and caramel notes. Best with: Yamazaki 55, Midleton Silent Distillery.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer class="site-footer">
    <div class="container">
      <div class="row">
        <div class="col-lg-4 mb-4">
          <div class="footer-brand">THE WHISKY VAULT</div>
          <p>Celebrating the world's rarest and most extraordinary whisky expressions. For connoisseurs, collectors, and the deeply curious.</p>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>Navigate</h6>
          <ul class="footer-links">
            <li><a href="index.html">Home</a></li>
            <li><a href="collection.html">The Collection</a></li>
            <li><a href="distilling.html">The Art of Distilling</a></li>
            <li><a href="tasting.html">Tasting Notes</a></li>
            <li><a href="rare.html">Rare &amp; Collectable</a></li>
          </ul>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>For Connoisseurs Only</h6>
          <p>The Whisky Vault is an editorial showcase dedicated to the finest liquid treasures ever created. Every bottle represents decades of craft, patience, and extraordinary provenance.</p>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2026 The Whisky Vault. All prices are indicative and subject to market conditions.</p>
      </div>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `tasting.html`. Check:
- Hero with backlit whisky glass image
- "How to Taste" two-column section with flavour category badges
- Accordion: first panel (Macallan 1926) open by default, others collapsed
- Each panel shows 3 columns: Nose / Palate / Finish with styled lists
- Finish-length badge (copper pill), score badge (dark brown)
- Food pairing strip in saddle brown with 3 cards

- [ ] **Step 3: Commit**

```bash
cd "c:\Development\Websites\Whisky"
git add tasting.html
git commit -m "feat: add tasting notes page with accordion (nose, palate, finish) for all 6 whiskies"
```

---

## Task 6: Rare & Collectable Page (`rare.html`)

**Files:**
- Create: `rare.html`

- [ ] **Step 1: Create `rare.html`**

Create `c:\Development\Websites\Whisky\rare.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rare &amp; Collectable — The Whisky Vault</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
  <link href="style.css" rel="stylesheet">
</head>
<body>

  <nav class="navbar navbar-expand-lg navbar-whisky sticky-top">
    <div class="container">
      <a class="navbar-brand" href="index.html">THE WHISKY VAULT</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMain" aria-controls="navMain" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navMain">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="index.html">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="collection.html">The Collection</a></li>
          <li class="nav-item"><a class="nav-link" href="distilling.html">The Art of Distilling</a></li>
          <li class="nav-item"><a class="nav-link" href="tasting.html">Tasting Notes</a></li>
          <li class="nav-item"><a class="nav-link active" href="rare.html">Rare &amp; Collectable</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <section class="hero-inner" style="background:var(--cream);">
    <div class="container">
      <div class="row align-items-center g-5">
        <div class="col-lg-6">
          <div class="hero-eyebrow">Investment &amp; Rarity</div>
          <h1>Investments<br>Worth Savouring</h1>
          <div class="hero-divider"></div>
          <p>The rarest whiskies don't just reward the palate — they reward the portfolio. These six expressions have consistently outperformed traditional asset classes, driven by genuine scarcity and insatiable global demand.</p>
        </div>
        <div class="col-lg-6">
          <img src="https://images.unsplash.com/photo-1560512823-829485b8bf24?w=800&q=80&fit=crop" alt="Rare whisky bottles" class="hero-img" style="height:360px;">
        </div>
      </div>
    </div>
  </section>

  <!-- Pricing & Rarity Table -->
  <section class="py-5" style="background:var(--off-white);">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">The Numbers</div>
        <h2>Pricing &amp; Rarity Index</h2>
        <div class="section-divider"></div>
      </div>
      <div class="table-responsive">
        <table class="table table-whisky table-bordered">
          <thead>
            <tr>
              <th>Whisky</th>
              <th>Country</th>
              <th>Vintage</th>
              <th>Rarity</th>
              <th>Retail / Estimate</th>
              <th>Auction Record</th>
              <th>Trend</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>The Macallan 1926 Fine &amp; Rare</strong></td>
              <td>🏴󠁧󠁢󠁳󠁣󠁴󠁿 Scotland</td>
              <td>1926</td>
              <td><span class="rarity-stars">★★★★★★★★★★</span></td>
              <td>£1,500,000+</td>
              <td>£2,100,000</td>
              <td><span class="price-up">▲ 340%</span></td>
            </tr>
            <tr>
              <td><strong>Yamazaki 55 Year Old</strong></td>
              <td>🇯🇵 Japan</td>
              <td>c. 1960</td>
              <td><span class="rarity-stars">★★★★★★★★★</span>☆</td>
              <td>£400,000+</td>
              <td>£450,000</td>
              <td><span class="price-up">▲ 210%</span></td>
            </tr>
            <tr>
              <td><strong>Karuizawa 1960 52 Year Old</strong></td>
              <td>🇯🇵 Japan</td>
              <td>1960</td>
              <td><span class="rarity-stars">★★★★★★★★★</span>☆</td>
              <td>£100,000+</td>
              <td>£120,000</td>
              <td><span class="price-up">▲ 180%</span></td>
            </tr>
            <tr>
              <td><strong>The Dalmore 62 Year Old Trinitas</strong></td>
              <td>🏴󠁧󠁢󠁳󠁣󠁴󠁿 Scotland</td>
              <td>c. 1942</td>
              <td><span class="rarity-stars">★★★★★★★★</span>☆☆</td>
              <td>£80,000+</td>
              <td>£100,000</td>
              <td><span class="price-up">▲ 95%</span></td>
            </tr>
            <tr>
              <td><strong>Midleton Silent Distillery Ch.1</strong></td>
              <td>🇮🇪 Ireland</td>
              <td>c. 1975</td>
              <td><span class="rarity-stars">★★★★★★★</span>☆☆☆</td>
              <td>£45,000+</td>
              <td>£50,000</td>
              <td><span class="price-up">▲ 75%</span></td>
            </tr>
            <tr>
              <td><strong>Bowmore Black Bowmore 1964</strong></td>
              <td>🏴󠁧󠁢󠁳󠁣󠁴󠁿 Scotland</td>
              <td>1964</td>
              <td><span class="rarity-stars">★★★★★★★★</span>☆☆</td>
              <td>£35,000+</td>
              <td>£40,000</td>
              <td><span class="price-up">▲ 85%</span></td>
            </tr>
          </tbody>
        </table>
      </div>
      <p style="font-size:0.78rem;color:var(--saddle);margin-top:0.75rem;">* Trend figures represent estimated 10-year price appreciation. Past performance is not indicative of future returns.</p>
    </div>
  </section>

  <!-- Auction Record Highlights -->
  <section class="py-5" style="background:var(--cream);">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">Under the Hammer</div>
        <h2>Auction Record Highlights</h2>
        <div class="section-divider"></div>
      </div>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="auction-card">
            <div class="auction-house-label">Sotheby's London</div>
            <h5>The Macallan 1926 Fine &amp; Rare</h5>
            <p style="font-size:0.85rem;color:rgba(255,248,240,0.7);margin-bottom:1rem;">October 2018 — Lot 2. One of only 14 bottles produced with the Michael Dillon label. Sold to a private Asian collector.</p>
            <div class="hammer-price">£1,500,000</div>
            <div class="above-estimate">44% above pre-sale estimate · World record at time of sale</div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="auction-card">
            <div class="auction-house-label">Bonhams Edinburgh</div>
            <h5>Yamazaki 55 Year Old</h5>
            <p style="font-size:0.85rem;color:rgba(255,248,240,0.7);margin-bottom:1rem;">May 2020 — Part of the Icons of Whisky sale. Only 100 decanters ever released by Suntory. Rare secondary market appearance.</p>
            <div class="hammer-price">£390,000</div>
            <div class="above-estimate">30% above estimate · Highest Japanese whisky at auction that year</div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="auction-card">
            <div class="auction-house-label">Christie's Hong Kong</div>
            <h5>Karuizawa 1960 52 Year Old</h5>
            <p style="font-size:0.85rem;color:rgba(255,248,240,0.7);margin-bottom:1rem;">September 2019 — The Asian market's appetite for Karuizawa continues to drive extraordinary results for this closed distillery's remaining stock.</p>
            <div class="hammer-price">£120,000</div>
            <div class="above-estimate">60% above estimate · Ghost distillery premium</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Investment Tier Cards -->
  <section class="py-5" style="background:var(--off-white);">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">Where to Begin</div>
        <h2>Investment Tiers</h2>
        <div class="section-divider"></div>
      </div>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="tier-card">
            <h4>Entry Collector</h4>
            <div class="tier-price-range">£5,000 – £50,000</div>
            <p style="font-size:0.85rem;margin-bottom:1.25rem;">Ideal starting point for serious whisky investment. Focus on named limited releases from established distilleries with strong secondary market activity.</p>
            <ul>
              <li>Bowmore Black Bowmore 1964</li>
              <li>Midleton Silent Distillery Ch.1</li>
              <li>Glenfarclas Family Casks</li>
              <li>Port Ellen annual releases</li>
            </ul>
          </div>
        </div>
        <div class="col-md-4">
          <div class="tier-card">
            <h4>Serious Collector</h4>
            <div class="tier-price-range">£50,000 – £200,000</div>
            <p style="font-size:0.85rem;margin-bottom:1.25rem;">Expressions with strong provenance, limited cask counts, and historically consistent auction outperformance. Often from distilleries no longer in operation.</p>
            <ul>
              <li>Karuizawa 1960 vintage series</li>
              <li>The Dalmore Trinitas range</li>
              <li>Springbank 50 Year Old</li>
              <li>Brora 40 Year Old releases</li>
            </ul>
          </div>
        </div>
        <div class="col-md-4">
          <div class="tier-card tier-trophy">
            <h4>Trophy Cabinet</h4>
            <div class="tier-price-range">£200,000+</div>
            <p style="font-size:0.85rem;margin-bottom:1.25rem;">The apex of whisky collecting. Bottles at this level combine extreme rarity (often fewer than 50 in existence), extraordinary age, and iconic status in the global collector community.</p>
            <ul>
              <li>The Macallan 1926 Fine &amp; Rare</li>
              <li>Yamazaki 55 Year Old</li>
              <li>Macallan in Lalique 60 Year Old</li>
              <li>Dalmore Paterson Collection</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Most Wanted Carousel -->
  <section style="background:var(--deep-brown);padding:3rem 0;">
    <div class="container text-center mb-4">
      <div style="font-size:0.72rem;letter-spacing:4px;text-transform:uppercase;color:var(--copper);margin-bottom:0.5rem;">The Most Wanted</div>
      <h2 style="color:var(--off-white);">Bottles Every Collector Desires</h2>
      <div class="section-divider"></div>
    </div>
    <div id="wantedCarousel" class="carousel slide" data-bs-ride="carousel" data-bs-interval="5000">
      <div class="carousel-indicators">
        <button type="button" data-bs-target="#wantedCarousel" data-bs-slide-to="0" class="active" aria-current="true"></button>
        <button type="button" data-bs-target="#wantedCarousel" data-bs-slide-to="1"></button>
        <button type="button" data-bs-target="#wantedCarousel" data-bs-slide-to="2"></button>
        <button type="button" data-bs-target="#wantedCarousel" data-bs-slide-to="3"></button>
      </div>
      <div class="carousel-inner">
        <div class="carousel-item active">
          <img src="https://images.unsplash.com/photo-1560512823-829485b8bf24?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Macallan 1926">
          <div class="carousel-caption-custom">
            <h3>The Macallan 1926 Fine &amp; Rare</h3>
            <p>The holy grail of whisky collecting · Current estimated value: £2,100,000+</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1474552226712-ac0f0961a954?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Yamazaki 55">
          <div class="carousel-caption-custom">
            <h3>Yamazaki 55 Year Old</h3>
            <p>Japan's most coveted expression · Only 100 decanters ever produced · £450,000</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1569529465841-dfecdab7503b?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Karuizawa 1960">
          <div class="carousel-caption-custom">
            <h3>Karuizawa 1960 52 Year Old</h3>
            <p>A ghost distillery's greatest achievement · Value rising 15% annually · £120,000</p>
          </div>
        </div>
        <div class="carousel-item">
          <img src="https://images.unsplash.com/photo-1527281400683-1aae777175f8?w=1400&q=80&fit=crop" class="carousel-img d-block w-100" alt="Dalmore Trinitas">
          <div class="carousel-caption-custom">
            <h3>The Dalmore 62 Year Old Trinitas</h3>
            <p>Only 3 bottles produced worldwide · One of whisky's true unicorns · £100,000</p>
          </div>
        </div>
      </div>
      <button class="carousel-control-prev" type="button" data-bs-target="#wantedCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Previous</span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#wantedCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Next</span>
      </button>
    </div>
  </section>

  <footer class="site-footer">
    <div class="container">
      <div class="row">
        <div class="col-lg-4 mb-4">
          <div class="footer-brand">THE WHISKY VAULT</div>
          <p>Celebrating the world's rarest and most extraordinary whisky expressions. For connoisseurs, collectors, and the deeply curious.</p>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>Navigate</h6>
          <ul class="footer-links">
            <li><a href="index.html">Home</a></li>
            <li><a href="collection.html">The Collection</a></li>
            <li><a href="distilling.html">The Art of Distilling</a></li>
            <li><a href="tasting.html">Tasting Notes</a></li>
            <li><a href="rare.html">Rare &amp; Collectable</a></li>
          </ul>
        </div>
        <div class="col-lg-4 mb-4">
          <h6>For Connoisseurs Only</h6>
          <p>The Whisky Vault is an editorial showcase dedicated to the finest liquid treasures ever created. Every bottle represents decades of craft, patience, and extraordinary provenance.</p>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2026 The Whisky Vault. All prices are indicative and subject to market conditions.</p>
      </div>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify**

Open `rare.html`. Check:
- Inner hero with pricing/investment tone
- Pricing table with 6 rows, copper rarity stars, green trend arrows
- 3 auction record cards (dark background, copper border)
- 3 investment tier cards — "Trophy Cabinet" is deep brown with off-white text
- Auto-playing "Most Wanted" carousel with 4 slides

- [ ] **Step 3: Commit**

```bash
cd "c:\Development\Websites\Whisky"
git add rare.html
git commit -m "feat: add rare & collectable page with pricing table, auction records and investment tiers"
```

---

## Task 7: Final Cross-Page Verification

- [ ] **Step 1: Check all nav links work**

Open each page in sequence, clicking every navbar link. Verify:
- Active link is highlighted with copper underline on the correct page
- All 5 pages load without errors in browser console (F12 → Console)

- [ ] **Step 2: Test responsiveness**

In browser DevTools (F12), toggle device toolbar and test at 375px (iPhone) and 768px (iPad). Verify:
- Navbar collapses to hamburger at mobile widths
- Hero stacks (text above image) on mobile
- Carousel images resize correctly
- Collection grid drops to 1 column on mobile
- Pricing table scrolls horizontally on small screens

- [ ] **Step 3: Final commit**

```bash
cd "c:\Development\Websites\Whisky"
git status
git commit --allow-empty -m "chore: complete five-page whisky vault website"
```
