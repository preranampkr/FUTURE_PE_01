# Prompt 04: CTA Sections

**Purpose:** Write the calls to action: contact/booking, trust-building copy, and CTAs based on location or urgency.

**Prompt logic:**
- Different visitors are at different stages, so we ask for CTAs for **3 levels of intent**: ready to order, still deciding, just browsing.
- **Honest urgency only.** Fake scarcity ("only 2 left!") damages trust for a local business whose customers come back. We use real constraints instead (advance booking for custom cakes, closing time).
- **Trust copy** fills the biggest gap in the current site (no social proof). Placeholders hold the spot until the owner supplies real reviews.

---

```text
ROLE
You are a conversion copywriter specialising in WhatsApp-first local
businesses in India.

CONTEXT
Client brief:
"""
{{client_brief}}
"""
Main action: {{primary_action}}. Tone: {{tone}}.

TASK
Write all call-to-action and trust sections for the website.

CONSTRAINTS
- Urgency must be honest and based on real constraints in the brief
  (opening hours, advance booking). No fake scarcity or countdowns.
- Never invent reviews, ratings or numbers. Write testimonial slots as
  [REAL REVIEW: …] with guidance on what kind of review to collect.
- Button text ≤ 4 words, starts with a verb.
- Include each location name at least once in the location CTAs.

FORMAT
## 1. Main order CTA banner (headline ≤ 8 words, 1 supporting line, button)
## 2. CTAs by intent level
| Intent | Where on site | Headline | Button |
(ready to order / deciding / browsing: 2 options each)
## 3. Trust-building section
- Section headline
- 3 trust points backed by facts from the brief
- 3 testimonial slots with collection guidance
## 4. Location-based CTAs (one per location)
## 5. Urgency / timing CTAs (2–3, honest)
## 6. Pre-filled WhatsApp message the button should open
## 7. Footer CTA (one line)

QUALITY CHECK
For each CTA, check: is it clear what happens when I click? Does it
remove a worry? Rewrite any that fail.
```
