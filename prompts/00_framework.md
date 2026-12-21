# Prompt Framework: R-C-T-C-F-Q

Every prompt in this system follows the same 6-part structure, so it can be reused for **any** local business by changing only the variables in `{{double braces}}`.

| Part | What it does | Why it matters |
|---|---|---|
| **R**ole | Tells the AI who to act as (an expert conversion copywriter) | Moves the output away from generic "AI blog voice" toward agency-quality copy |
| **C**ontext | Gives the business brief (facts, customers, USPs) | The AI can only be specific if we give it specifics |
| **T**ask | One clear job per prompt (homepage OR services OR CTAs) | One prompt per job gives more focused, higher-quality output than "write my whole website" |
| **C**onstraints | Word limits, reading level, banned phrases, "no invented facts" | Keeps copy website-ready and stops made-up claims |
| **F**ormat | An exact output layout (labelled sections, character limits) | Output can be pasted straight into a site builder |
| **Q**uality check | The AI scores its own draft against a checklist and rewrites weak parts | Catches generic lines before a human sees them |

## Workflow (prompt chain)

```
[01 Brief Builder] → structured brief
        │
        ├─→ [02 Homepage]  ─┐
        ├─→ [03 Services]  ─┼─→ [05 Tone Adapter] (optional: switch tone/business)
        └─→ [04 CTAs]      ─┘
                     │
               [06 QA Review] → final website-ready copy
```

## Shared variables

| Variable | Example (Flurry's) |
|---|---|
| `{{business_name}}` | Flurry's Bake n Brew |
| `{{business_type}}` | Dessert café & cake bakery |
| `{{locations}}` | Manipal (MIT Student Plaza), Udupi (Kunjibettu) |
| `{{audience}}` | MIT/MAHE students; Udupi families; party organisers |
| `{{offerings}}` | Celebration & custom cakes, bento cakes, desserts, café drinks |
| `{{proof_points}}` | Since 2019; bento from ₹350; open 10 AM–11 PM daily; 100+ menu items |
| `{{primary_action}}` | Order on WhatsApp |
| `{{tone}}` | friendly / professional / premium (see 05) |
| `{{unknowns}}` | Facts not confirmed. The AI must use [PLACEHOLDER] instead of guessing. |

## Global rules (included in every prompt)

1. Use **only** facts given in the brief. Anything missing becomes `[CONFIRM: …]`.
2. Avoid these generic phrases: "look no further", "elevate", "unleash", "in today's fast-paced world", "one-stop shop", "delve", "indulge your senses".
3. Write for an 8th-grade reading level, in short sentences, with the benefit first.
4. Every section ends with, or leads to, one clear action.
