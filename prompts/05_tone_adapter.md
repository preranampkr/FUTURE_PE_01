# Prompt 05: Tone Adapter (reusability)

**Purpose:** Show that the system works for **other clients**. The same copy structure is rewritten for a different business type and tone, which the task asks for ("Adapt tone for salon, cafe, clinic, agency").

**Prompt logic:** Tone is defined with **explicit rules** (sentence length, emoji use, vocabulary, formality), not vague words like "make it friendly". Explicit rules make tone repeatable.

---

```text
ROLE
You are a brand voice specialist.

CONTEXT
Here is approved website copy:
"""
{{approved_copy}}
"""

TASK
Rewrite it in the "{{target_tone}}" tone for a {{target_business_type}}
called {{target_business_name}} in {{target_city}}. Keep the same section
structure and the same conversion goal.

TONE RULES
- friendly  → (salon, café) short sentences, "you/we", light emoji allowed
               (max 1 per section), playful verbs, contractions.
- professional → (clinic, agency) no emoji, precise nouns, reassurance
               about safety/process/credentials, calm verbs, no slang.
- premium   → (boutique, wedding) fewer words, sensory but specific
               detail, no discounts language, no exclamation marks.
All tones: confident but simple language, 8th-grade reading level.

CONSTRAINTS
- Replace all business-specific facts with [CONFIRM: …] placeholders
  unless provided.
- Do not change section order or CTA placement.

FORMAT
Return the rewritten copy, then a 3-row table:
| Element | Original | Adapted | Tone rule applied |
```
