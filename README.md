# FUTURE_PE_01: AI Website Copy Generator for Local Businesses

**Future Interns · Prompt Engineering · Task 1**

A reusable, structured **prompt system** that writes conversion-focused website copy for local businesses. It was applied to a real client, **Flurry's Bake n Brew**, a dessert café in Manipal & Udupi, Karnataka, and turned into **"Pixel Patisserie"**: a playful 16-bit cake-shop RPG website with its own mascot, **Flurry**.

🎮 **Live demo:** https://preranampkr.github.io/FUTURE_PE_01/ · 🗂 First version (classic layout): https://preranampkr.github.io/FUTURE_PE_01/classic.html

![Demo: Flurry's dialogue, the dessert-storm easter egg and the inventory menu](screenshots/demo.gif)

| Title screen | Quests (cakes & orders) | Mobile |
|---|---|---|
| ![Desktop](screenshots/desktop-hero.png) | ![Quests](screenshots/desktop-quests.png) | ![Mobile](screenshots/mobile-hero.png) |

---

## 1. Business chosen

**Flurry's Bake n Brew** began in 2019 as a student venture at MIT Manipal. It now has two dessert-café outlets (Manipal and Udupi), selling celebration cakes, bento cakes, cheesecakes and café drinks, with orders taken on WhatsApp.

**Why this business:** it's a real local business whose customers come mostly from Instagram. Its current website has a warm brand voice but a generic headline, no call to action in the hero, no social proof, and its most valuable services (wedding and bulk orders) are hidden inside a form dropdown.

- 📋 Client brief: [`01_client_brief.md`](01_client_brief.md)
- 🔍 Audit of current site copy (8 gaps found): [`02_current_site_audit.md`](02_current_site_audit.md)

## 2. Prompt logic

Every prompt follows one 6-part structure, **R-C-T-C-F-Q**:

| Part | Purpose |
|---|---|
| **R**ole | Expert persona (conversion copywriter, brand strategist, skeptical editor) |
| **C**ontext | The structured client brief, the only source of facts |
| **T**ask | One job per prompt, for focused output |
| **C**onstraints | Word limits, banned generic phrases, *"never invent facts → use [CONFIRM]"* |
| **F**ormat | An exact output layout, ready to paste into a site builder |
| **Q**uality check | The AI scores and rewrites its own draft before returning it |

### Prompt chain

```
01 Brief Builder → 02 Homepage ─┐
                  → 03 Services ─┼→ 06 QA Review → WEBSITE_COPY_FINAL.md → demo site
                  → 04 CTAs ─────┘
                  05 Tone Adapter (proves reuse for salon / clinic / wedding studio)
                  07 Brand World → mascot, game section names, microcopy → Pixel Patisserie site
```

| # | Prompt | Key technique | Output |
|---|---|---|---|
| 00 | [Framework](prompts/00_framework.md) | Shared variables + global rules | — |
| 01 | [Brief Builder](prompts/01_brief_builder.md) | Fact extraction; labels inferences; lists unknowns | [Client brief](01_client_brief.md) |
| 02 | [Homepage](prompts/02_homepage.md) | 3 headline angles + "5-second test" + self-scoring | [Output](outputs/02_homepage_output.md) |
| 03 | [Services](prompts/03_services.md) | Organised by customer *occasion*; "could a competitor paste this?" test | [Output](outputs/03_services_output.md) |
| 04 | [CTAs](prompts/04_cta.md) | CTAs per intent level; honest urgency only; pre-filled WhatsApp | [Output](outputs/04_cta_output.md) |
| 05 | [Tone Adapter](prompts/05_tone_adapter.md) | Tone defined as explicit rules, not adjectives | [Output](outputs/05_tone_adaptation_output.md) |
| 06 | [QA Review](prompts/06_qa_review.md) | Separate "editor" role fact-checks against the brief | [Output](outputs/06_qa_review_output.md) |
| 07 | [Brand World](prompts/07_brand_world.md) | Two-layer copy (clarity + personality); mascot from the brand name; fact-locked game mechanics | [Output](outputs/07_brand_world_output.md) |

### What the quality checks caught
- ❌ "Manipal's *Favourite* Dessert Café": an unproven claim → removed
- ❌ "3-tier wedding designs": not in the brief → replaced with `[CONFIRM]`
- ❌ "Hurry, limited slots!": fake urgency → removed
- ❌ "midnight-ish cravings": the café closes at 11 PM → corrected
- ❌ "Delicious cakes for every birthday": generic → rewritten with real flavours and prices

## 3. Results: before vs after

| | Before (current site) | After (this system) |
|---|---|---|
| Headline | "Freshly Baked Happiness For Every Moment" | "Celebration Cakes & Desserts, Baked Fresh in Manipal & Udupi" |
| Hero CTA | none | Order on WhatsApp · See the Menu |
| Value proof | "Premium Ingredients" (generic) | Bento from ₹350 · open till 11 PM · since 2019 |
| Services | hidden in a form dropdown | 6 occasion-based blocks with prices and CTAs |
| Trust | none | Story + trust points + review slots |
| Ordering | form → WhatsApp | Form → **pre-filled** WhatsApp message (name, date, occasion, outlet) |
| SEO | city names only as small labels | City in title, meta description, headline and CTAs |

📄 **Final copy:** [`WEBSITE_COPY_FINAL.md`](WEBSITE_COPY_FINAL.md) · 🌐 **Demo site:** [`docs/index.html`](docs/index.html)

## 4. Creative direction: "Pixel Patisserie"

Version 1 was clear and accurate but looked like any café template. For version 2, I built a **moodboard of 4 directions** (Pixel Patisserie, Cozy Café Sim, Kawaii Scrapbook, Dessert Arcade) ([see the moodboard](screenshots/moodboard.png)) and chose **Pixel Patisserie**, a 16-bit RPG cake shop, then wrote **Prompt 07** to add a personality layer without losing clarity.

| Game element | What it really is |
|---|---|
| **Flurry**, a whipped-cream-cloud mascot | The brand name made into a character; Flurry runs the dialogue box, using only real facts |
| **Title screen** + "A CAKE FOR EVERY QUEST" | Hero. The plain line underneath still says what, where and from ₹350 |
| **Power-ups** | Why choose Flurry's |
| **Choose your quest** | Services (Birthday, Bento, Wedding = *EPIC*, Party, Gift Tins, Café = *side quest*) |
| **Inventory** | The full 100+ item menu with real prices, in 13 slots; tags like `SEASONAL`, `PRE-ORDER`, `IN-STORE ONLY` come only from the real menu |
| **Lore** | Story told as levels (2019 MIT Manipal → Udupi → "You are here") |
| **Guestbook** | Review slots kept empty until real reviews are collected |
| **Quest log** | Order form with a live pixel preview → pre-filled WhatsApp message |
| **World map** | Both outlets with directions |
| HUD | Live **OPEN/CLOSED** status in IST (10 AM–11 PM) |
| Easter egg | Click Flurry 5 times for a pixel "dessert storm" (no fake discount promised) |

**Craft details:** all pixel art (mascot, 15 dessert sprites, the shop) is drawn in code from text grids, so there are no image files · readable body font (VT323), with the pixel font used only for labels · optional 8-bit sound (off by default) · respects *reduced motion* · mobile-first, tested at iPhone size.

## 5. Tools used

| Tool | Used for |
|---|---|
| **Claude** (Anthropic) | Running the prompt chain: brief, copy, self-checks, QA |
| HTML / CSS / JS | Demo website (single file, no framework, pixel sprites drawn in code, mobile-first) |
| Playwright + ffmpeg | Testing on desktop and mobile, screenshots, demo GIF |
| GitHub + GitHub Pages | Documentation and live hosting |

## 6. Before going live: owner confirmation list
These facts are deliberately **not invented** by the AI:
1. Eggless options · 2. Bento serving size · 3. Notice period for custom/wedding cakes · 4. Wedding cake starting price · 5. Bulk order minimum · 6. Delivery options · 7. Google rating and permission to quote reviews

## 7. Reusing this for another client
1. Paste the new business's raw info into **Prompt 01**.
2. Feed the brief into prompts **02–04**, setting `{{tone}}` (friendly / professional / premium).
3. Run **06 QA Review** and send the owner the confirmation list.

---
*Menu, prices and contact details are from the business's public website (flurrysbnb.in, Dec 2026). The demo is a concept proposal, not the official Flurry's website.*
