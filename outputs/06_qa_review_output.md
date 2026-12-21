# Output: Prompt 06 (QA Review)

**Inputs used:** `client_brief` = 01_client_brief.md · `draft_copy` = outputs 02 + 03 + 04
**Model:** Claude (claude.ai), run as a separate "skeptical editor" pass

## Issues found
| # | Section | Problem | Fix |
|---|---|---|---|
| 1 | Trust points | "six years of birthdays…": 2019 → 2026 is about 7 years, and the exact count changes every year | Changed to "since 2019" wording that doesn't go out of date |
| 2 | Homepage "Why choose" | "midnight-ish cravings": they close at 11 PM, so "midnight" could mislead | Changed to "late-night cravings" |
| 3 | Services: Bento | "for 1–2 people": serving size is not in the brief | Changed to [CONFIRM: serves how many] |
| 4 | Services: Café | "huge dessert menu" is vague | Changed to "100+ items on the menu" |
| 5 | Homepage intro | 52 words ✅, but "we'll make it happen" is a generic phrase | Changed to "and we'll help you plan it" |
| 6 | Sub-headline | 24 words ✅ within limit | none |
| 7 | Banned phrases | None found ✅ | none |
| 8 | Readability | Longest sentence 22 words (Intro, sentence 2) | Split into two sentences |

All fixes are applied in the final copy: [`../WEBSITE_COPY_FINAL.md`](../WEBSITE_COPY_FINAL.md)

## Owner confirmation list
1. Eggless options available? For which cakes?
2. Bento cake serving size
3. How much notice is needed for custom / 1 kg / wedding cakes
4. Wedding cake starting price
5. Bulk order minimum quantity
6. Delivery: own delivery / Swiggy / Zomato / pickup only? Which areas?
7. Google or Zomato rating + review count, and permission to quote 3 reviews
