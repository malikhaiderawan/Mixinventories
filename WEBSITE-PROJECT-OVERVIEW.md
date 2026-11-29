# Mix Inventories — Luxury Watch E-Commerce Platform Overview & Technical Dossier

**Prepared For:** Client Review & Project Valuation  
**Platform:** Mix Inventories Digital Flagship (`mixinventories.com`)  
**Business Model:** Direct-to-Consumer Curated Luxury Watch Boutique with AI Concierge & WhatsApp Commerce (Cash on Delivery Across Pakistan)

---

## 1. Executive Summary & Platform Uniqueness

**Mix Inventories** is not a generic template store—it is a **custom-engineered, dark-luxury horology flagship** built with bespoke visual motion, an interactive multi-image product gallery per watch, a **3-tier Hybrid AI Watch Sales Concierge**, and a **frictionless WhatsApp Order Engine** tailored specifically for Pakistani COD e-commerce (`PKR`).

### What Makes This Website Unique (Key USPs)
1. **Bespoke Dark-Luxury Atelier Design:** Obsidian `#090909` + Champagne Gold `#C6A46B` editorial interface engineered with custom CSS design tokens, smooth 120Hz scrolling (`Lenis`), and GPU-accelerated scroll choreography (`GSAP` + `ScrollTrigger`).
2. **Custom Studio & Real-Angle Watch Photography System:** Every watch features clean black-background studio front shots paired with custom-cropped zoomed dial close-ups and real hand/caseback/buckle/strap photographs (`173` product image files).
3. **Dual-Engine Hybrid AI Sales Concierge (Groq + Gemini + Instant Local Fallback):** An embedded AI advisor that understands English and Roman Urdu, answers questions about movements, delivery, and pricing, keeps track of whichever watch the customer is currently viewing (`Ask with AI`), accepts voice dictation, and renders clickable **Add to Bag / WhatsApp watch cards** right inside the chat.
4. **Zero-Friction WhatsApp Checkout Cart:** Customers assemble multi-watch orders in the slide-over bag drawer, track complimentary delivery eligibility (`PKR 15,000` threshold, `PKR 200` standard flat rate below threshold), and send a structured itemized invoice message directly to the store's WhatsApp (`+92 328 4037431`) with one tap.
5. **App-Like Mobile Experience:** Pinned top image gallery with independent scrollable specs on mobile product modals, touch swipe gallery navigation, horizontally scrollable filter pills, and dedicated mobile navigation & drawer controls.
6. **Zero Database Overhead & Vercel-Ready Architecture:** Fast static frontend + serverless `/api/chat` endpoint with immutable asset caching headers (`vercel.json`), keeping hosting costs near zero while supporting instant inventory updates via `js/config.js` / `products.csv`.

---

## 2. Inventory & Media Metrics (Verified Codebase Totals)

### Catalog & Brand Distribution
- **Total Active Watch Products:** **32** curated models
- **Total Brands Represented:** **11** brands across **8** featured brand collections
- **Price Range:** `PKR 3,500` – `PKR 11,500`
- **Active Catalog Breakdown by Brand:**
  | Brand | Products | Notes |
  | :--- | :---: | :--- |
  | **Omega** | 6 | Seamaster Co-Axial, Master Chronometer (Black, Olive, Choco, Redwine), Professional |
  | **Tissot** | 5 | PRX, Quartz, PRX 1853 Automatic, PRX Blue, PRX Two-Tone Green |
  | **Richard Mille** | 5 | Classic White, Blue Fabric, Orange Strap, Red Strap, Black Fabric |
  | **Tubular** | 5 | Tubular 1, Big 7, Digital Analogue, Tubular 2, Tubular 3 |
  | **TAG Heuer** | 2 | Carrera, Monaco |
  | **Patek Philippe** | 2 | Geneve, Nautilus Two-Tone |
  | **INSUCH** | 2 | 1998 Fully Automatic (Bottle Blue & Bottle Green) |
  | **Martyn Line** | 2 | Rose Gold White Dial, Silver Black/Gold Dial |
  | **Cartier** | 1 | Unisex / Women's Green Dial Steel Chain (`38mm`) |
  | **Belleda** | 1 | Belleda Automatic Green Skeleton (`42mm`) |
  | **Annie Time** | 1 | Annie Time Female Watch (`24mm x 32mm`, Crystal Gold Bezel & Bottle Green Dial) |

- **Catalog Breakdown by Movement & Audience Filter:**
  - **Quartz:** 21 models
  - **Automatic:** 9 models
  - **Semi-Automatic:** 2 models
  - **Women / Unisex Collection Filter:** 2 dedicated matches (`CARTIER`, `ANNIE TIME FEMALE WATCH`)

### Visual Assets & Photography Inventory
- **Total Image Assets (`assets/images/`):** **201 image files** (202 total files under `assets/`)
  - **Product Photography (`assets/images/products/`):** **173 image files** powering **172 configured gallery views** (each watch includes a studio front display shot, zoomed `800×800` / `1024×1024` dial macro close-up, and multiple real-life hand, side crown, buckle/clasp, strap, and caseback angles)
  - **Brand Collection Artwork (`assets/images/collections/`):** **8** custom dark-studio brand cards
  - **3D Exploded Watch Layers (`assets/images/watch-layers/`):** **5** component layer visuals
  - **Collector Perspectives (`assets/images/perspectives/`):** **5** city collector showcase visuals
  - **Hero Campaign Banners (`assets/images/hero/`):** **4** full-width editorial slides
  - **Presentation Cushion Visuals (`assets/images/cushion/`):** **3** atelier display visuals
  - **Standalone Feature Visuals (`assets/images/`):** **3** showcase images (`patek-philippe-nautilus.jpg`, `horology-lounge-bg.jpg`, `story-legacy-watch-square.png`)

---

## 3. Complete End-to-End Customer Website Flow

1. **Stage 1 — Luxury Intro Preloader & Page Entry (`#preloader`)**
   - Displays the animated `MIX INVENTORIES` wordmark, tagline (`CURATED LUXURY TIMEPIECES`), and gold progress bar (`js/animations.js`).
   - Built-in click/Escape skip and a 3.2-second failsafe ensure visitors are never blocked.
2. **Stage 2 — Announcement Bar & Smart Navigation Header**
   - Top rotating ticker highlights free insured courier above `PKR 15,000`, sizing kit inclusion, and WhatsApp concierge availability.
   - Header provides section navigation, live **Search** trigger, **Compare** drawer trigger, **Saved Wishlist** badge, **Your Order Bag** badge, and **Concierge** quick-launch button.
3. **Stage 3 — Editorial Hero Slider (`#hero`)**
   - Full-bleed 4-slide timepiece campaign carousel (`#hero-slider`) with subtle pointer parallax, pagination controls, and direct CTAs to explore collections or open WhatsApp.
4. **Stage 4 — Interactive 3D Movement Showcase (`#watch-category-showcase`)**
   - Interactive visual stage allowing shoppers to switch between **Automatic**, **Semi-Automatic**, and **Quartz** calibres (`js/category-showcase.js`) with clickable mechanical hotspots explaining movement specs.
5. **Stage 5 — Brand Collections Bento Grid (`#bento-collections`)**
   - Displays 8 luxury brand tiles (`Omega`, `Tissot`, `Patek Philippe`, `Tubular`, `TAG Heuer`, `Richard Mille`, `Cartier`, `Martyn Line`); clicking any brand tile smoothly scrolls to the catalog and auto-filters to that brand.
6. **Stage 6 — Multi-Filter Catalog Grid (`#shop-catalog`)**
   - **Movement & Audience Pills:** `ALL` · `AUTOMATIC` · `QUARTZ` · `SEMI-AUTOMATIC` · `WOMEN`
   - **Dropdown Controls:** Filter by **Brand** (10 brand options + All), **Strap Material** (`316L Steel`, `Calf Leather`, `Fluororubber`, `Milanese Mesh`), and **Price Sort** (`Featured`, `Low to High`, `High to Low`), plus a live active filter count badge and one-click Reset button.
   - **Real-Time Synchronized Search:** Instant keyword filtering across watch names, brands, dials, straps, and movement specs on desktop and mobile.
   - **Interactive Product Cards:** Hovering swaps the studio front photo to the zoomed dial close-up; cards show stock/mechanical badges, movement metadata, PKR pricing, **Add to Bag**, **Wishlist (Heart)**, and **Compare** buttons, plus `View All Watches` expansion pagination (8 initially, expandable to all 32).
7. **Stage 7 — Luxury Product Detail Quick-View Modal (`#product-detail-modal`)**
   - **Multi-Angle Gallery:** Interactive main stage with left/right arrows, horizontal thumbnail strip, swipe-to-switch touch support on mobile, and mobile **pinned-top gallery** where images stay fixed while specifications scroll underneath.
   - **Rich Specs & Conversion Actions:** Shows Brand, Stock status, Title, PKR Price, Variant pills, 4 quick spec boxes (`Diameter`, `Calibre`, `Reserve`, `Strap`), **Add to Bag**, **Buy via WhatsApp** (direct single-item pre-filled message), and **Ask with AI** (opens the AI concierge pre-locked onto that watch).
   - **Collapsible Accordions:** Atelier Highlights & Craftsmanship, Technical Specifications, and Insured Courier (`PKR 200` standard / free above `PKR 15,000`) + 2-Year Atelier Warranty + 7-Day Returns.
8. **Stage 8 — Slide-Over Bag, Wishlist & Watch Comparison**
   - **Your Order Bag (`#cart-drawer`):** Persistent `localStorage` cart (`orvel_cart_v1`), live free-delivery progress bar (`PKR 15,000` threshold), `+ / −` quantity steppers, item removal, live PKR subtotal, and **Order via WhatsApp Concierge**.
   - **WhatsApp Order Generation (`js/store.js`):** Compiles a cleanly formatted itemized WhatsApp message containing every watch name, case size & configuration, `Qty × Unit Price = Line Total`, total watch count, delivery tier (`Complimentary Insured Armoured Delivery` or `PKR 200 Standard Insured Courier`), and `Subtotal Payable`—opening `https://wa.me/923284037431?text=...` with popup-blocker fallback.
   - **Wishlist & Compare Modals:** Persistent favorites drawer (`orvel_wishlist_v1`) and up to 3-watch side-by-side comparison grid.
9. **Stage 9 — Social Proof, Reels, Client Care & Footer**
   - **Collector Perspectives (`#collector-perspectives`):** 5 interactive city cards (Lahore, Islamabad, Karachi, Rawalpindi) linked directly to open their featured timepiece modal.
   - **Trust Pillars (`#trust-pillars`) & Atelier Reels (`#instagram-gallery`):** 8 visual watch reels with an interactive lightbox viewer and direct `"Explore Timepiece"` triggers.
   - **Client Care, Shipping/Warranty Modals & Global Floating WhatsApp Button:** Dedicated policy modals, newsletter signup, and persistent floating WhatsApp launcher.

---

## 4. Hybrid AI Watch Sales Concierge (Chatbot Architecture)

The embedded **Mix Inventories Concierge** (`js/concierge.js` + `api/chat.js` + `js/brand-context.js` + `src/data/brandContext.ts`) is designed as a **3-tier fail-safe sales assistant** so it never goes silent even if an external AI provider hits rate limits or runs offline:

### 3-Tier Intelligence Flow
1. **Tier 1 — Zero-Latency Local Intent Engine (`_tryInstantLocalMatch`):**
   - Instantly resolves direct **budget queries** (`under 8000`, `below 10k`), **brand/model lookups** (`Tissot`, `PRX`, `Omega`, `Seamaster`, `Patek`, `TAG Heuer`, `Richard Mille`, `Tubular`, `Martyn Line`, `Cartier`, `INSUCH`, `Annie`), and **women's / ladies' watch queries** (`women`, `ladies`, `wife`, `sister`, `female`) locally in milliseconds without burning API tokens.
2. **Tier 2 — Cloud Hybrid LLM Endpoint (`/api/chat` via `api/chat.js`):**
   - Handles open-ended recommendations, watch-vs-watch comparisons, occasion advice (wedding, office, party, gift), warranty/delivery FAQs, and natural **English + Roman Urdu** conversations.
   - **Primary Provider (`GROQ_API_KEY`):** Cycles cleanly across `openai/gpt-oss-20b` → `qwen/qwen3.8-27b` → `openai/gpt-oss-120b`.
   - **Automatic Fallback Provider (`GEMINI_API_KEY`):** Seamlessly fails over to `gemini-flash-lite-latest` → `gemini-3-flash-preview` → `gemini-3.8-flash`.
   - **Catalog Grounding & Anti-Hallucination:** Injects `COMPACT_PRODUCT_CATALOG`, store policies, and `activeProductContext` (when opened via `"Ask with AI"`), strips internal SKU IDs (`csv-prod-XX`) from visible replies, parses `<!--RECOMMENDED:[...]-->` tags, and renders **live interactive product cards** inside the chat bubble (`Add to Bag`, `WhatsApp`, click-to-inspect).
3. **Tier 3 — Deterministic Offline Bridge & Keyword Engine:**
   - If running offline or without API keys configured, gracefully falls back to `js/basic-concierge-bridge.js` (`vendor/orvel-basic-engine.esm.js` + `orvel-basic-kb.json`) and `_localKeywordFallback` so customers still receive accurate catalog recommendations and WhatsApp order links.

### Chatbot UX Features
- **Product-Aware Context Banner:** Clicking `"Ask with AI"` inside any watch modal locks the assistant onto that watch's calibre, size, and price (clearable anytime).
- **Voice-to-Text Dictation:** Built-in Web Speech API microphone button (`#concierge-btn-mic`) for hands-free inquiries.
- **Smart Turn-Top Auto-Scroll:** Scrolls to keep the user's question + the beginning of long AI answers visible at the top so customers read comfortably from top to bottom.
- **Expandable Workspace & Pre-Chat Teasers:** Expand to wide screen (`960px` modal mode), minimize, reset chat, quick-reply suggestion chips, and automated rotating pre-chat teaser prompts.

---

## 5. Technical Specifications & File Architecture

| Layer | Technologies & Implementation | Key Files |
| :--- | :--- | :--- |
| **Frontend Core** | Semantic HTML5, Modular CSS3 (`21,000+` lines of responsive component styles + custom design system), Vanilla ES2022+ Modules (zero build-step fragility) | `index.html`, `css/main.css`, `css/components.css`, `css/animations.css`, `css/category-showcase.css` |
| **Application & Catalog Engine** | Centralized state & catalog driven by `boutiqueConfig` (`32` products) and `products.csv` backup | `js/app.js`, `js/config.js`, `products.csv`, `js/category-showcase.js` |
| **E-Commerce State & UI** | `localStorage`-backed Cart (`orvel_cart_v1`), Wishlist (`orvel_wishlist_v1`), Compare modal, Detail modal, WhatsApp invoice URL builder | `js/store.js`, `js/ui.js` |
| **Motion & Smooth Scroll** | `GSAP`, `ScrollTrigger`, `Lenis` smooth scrolling, IntersectionObserver section reveals | `js/animations.js`, `js/gsap.min.js`, `js/ScrollTrigger.min.js`, `js/lenis.min.js` |
| **AI Concierge Backend & Grounding** | Node/Vercel Serverless `/api/chat` (`Groq` + `Gemini` multi-model failover) + runtime knowledge base & offline fallback bridge | `api/chat.js`, `js/concierge.js`, `js/brand-context.js`, `src/data/brandContext.ts`, `js/basic-concierge-bridge.js`, `js/orvel-basic-kb.json` |
| **Deployment & Caching** | Clean URLs, immutable 1-year `/assets/` CDN cache headers, security headers (`nosniff`, `SAMEORIGIN`, `X-XSS-Protection`) | `vercel.json`, `package.json` |

---

## 6. Shipping, Pricing & Store Policy Logic Built Into Code

- **Currency:** Pakistani Rupee (`PKR`) formatted consistently across cards, modals, cart drawer, AI chat cards, and WhatsApp invoices.
- **Complimentary Delivery Threshold:** `PKR 15,000` (tracked live in Cart Drawer progress bar).
- **Standard Courier Fee:** Flat `PKR 200` on orders below `PKR 15,000` (configured consistently across `js/config.js`, `js/store.js`, `js/basic-concierge-bridge.js`, `js/orvel-basic-kb.json`, and `index.html`).
- **COD & Order Channels:** Nationwide Pakistan Cash on Delivery (24–48 hrs in Lahore, 2–3 business days nationwide) + direct WhatsApp checkout (`+92 328 4037431`).
- **Warranty & Returns:** 2-Year Atelier Warranty badge/modal details, movement inspection notice, and 7-day return/exchange policy clearly documented inside modals and Client Care.

---

## 7. Project Scope Summary (For Client Proposal / Invoicing)

This delivery represents a **complete end-to-end luxury e-commerce + AI concierge build**, including:
1. Custom responsive UI/UX across Desktop, Tablet, and Mobile (pinned mobile product image viewer, custom dropdowns, drawers, lightboxes, and floating concierge).
2. Full catalog ingestion, **32 watch listings**, and **201 curated/cropped/studio image assets** (including studio front poses, zoomed dial macros, and multi-angle product galleries).
3. Multi-criteria catalog filtering (`All`, `Automatic`, `Quartz`, `Semi-Automatic`, `Women`), brand/strap filters, price sorting, and instant search.
4. Custom **Bag + Wishlist + Compare** state management with structured WhatsApp invoice checkout.
5. **3-Tier Hybrid AI Sales Concierge** (`Groq` + `Gemini` multi-model failover + instant local matching + Roman Urdu support + voice input + in-chat shoppable product cards).
6. Production deployment configuration (`vercel.json`) with CDN caching and security headers.

