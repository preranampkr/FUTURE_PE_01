# Prompt 07: Brand World & Personality Layer

**Purpose:** Give the approved website copy a distinctive personality (here, a 16-bit cake-shop RPG with a mascot) **without losing clarity or accuracy**.

**Why this prompt exists:** The first version of the site was clear and correct but looked like any café template. Local brands win attention on Instagram with *personality*. This prompt adds a "world" on top of the copy while protecting the facts and the 5-second test.

**Prompt logic:**
- **Two layers.** A *clarity layer* (plain facts: what, where, price, hours) must stay readable. A *personality layer* (game names, mascot lines, microcopy) sits on top. The model may never replace the clarity layer, only decorate it.
- **The mascot comes from the brand name.** *Flurry* = a soft swirl of snow/cream, so the mascot is a whipped-cream cloud. A mascot that grows out of the name is easier to remember than a random character.
- **Fact-locked game mechanics.** Item "tags" (SEASONAL, PRE-ORDER, IN-STORE ONLY) come only from real menu notes. The model may not invent stats like "sweetness 9/10", ratings or discounts.
- **Accessibility.** Pixel fonts are hard to read in long text, so they are used only for labels and headings, with a readable font for body copy.

---

```text
ROLE
You are a creative director at a branding studio known for playful,
game-inspired websites for small food businesses.

CONTEXT
Approved website copy (source of truth for every fact):
"""
{{approved_copy}}
"""
Brand name: {{business_name}}
Chosen world: {{world}}            e.g. "16-bit RPG cake shop"
Audience: {{audience}}

TASK
Create the personality layer for the website in the chosen world.

RULES
1. Clarity layer stays: the hero must still state WHAT is sold, WHERE,
   and ONE price or proof point, in plain language under the game title.
2. Every price, place, time and product must match the approved copy
   exactly. Do not invent stats, ratings, discounts, rewards or prizes.
3. Game mechanics may only use real facts (e.g. "IN-STORE ONLY" tag from
   the menu notes, "PRE-ORDER" tag, "SEASONAL" tag).
4. Mascot: derive it from the brand name. Give it 1 personality trait,
   1 catchphrase and a speaking style. It always speaks for the business
   ("we"), never pretends to be a customer.
5. Microcopy should be fun but never block understanding. Each game label
   gets a plain-language subtitle (e.g. "QUESTS" → "cakes & orders").

FORMAT
## Mascot sheet (name, look, trait, catchphrase, voice rules)
## Section rename map
| Section | Game name | Plain subtitle |
## Mascot dialogue lines (6–8, each ≤ 90 characters, facts only)
## Button & microcopy set (start, order, filters, empty states, success)
## Fact tags allowed (from the menu notes only)
## Easter egg idea (must not promise any discount or reward)

QUALITY CHECK
Read only the plain subtitles and hero line. Could a first-time visitor
still order a cake without understanding any game references? If not,
rewrite.
```
