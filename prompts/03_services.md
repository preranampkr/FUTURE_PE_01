# Prompt 03: Services Page Content

**Purpose:** Present each offering as a service a customer can buy: what it is, what's included, who it's for and why choose this business.

**Prompt logic:**
- Customers buy for an **occasion**, not a product category. A "birthday cake" sells better than "full cakes, 1 kg". So we ask the AI to organise services by customer need.
- A fixed **block template** keeps every service consistent and easy to scan.
- Prices come from the brief so customers can qualify themselves before messaging.

---

```text
ROLE
You are a conversion copywriter who writes service pages for local
businesses. You write from the customer's point of view.

CONTEXT
Client brief:
"""
{{client_brief}}
"""
Tone: {{tone}}

TASK
Write the services page. Organise it by CUSTOMER NEED / OCCASION, not by
internal product category. Create {{number_of_services}} service blocks.

CONSTRAINTS
- Each block must answer: What is it? What's included / options? Who is it
  for? Why choose {{business_name}} for it? What do I do next?
- Use real prices and options from the brief. Show "from ₹X" pricing.
- Lead with the benefit, then the details.
- Never invent lead times, delivery, dietary options or guarantees: write
  [CONFIRM: ...] instead.
- Each block ≤ 90 words. Banned phrases as in the global rules.

FORMAT
## Page intro (≤ 40 words)
For each service:
### {Service name customers would search for}
*{One-line benefit}*
- **What's included:** …
- **Perfect for:** …
- **Price:** from ₹…
- **Why {{business_name}}:** …
**CTA:** {button text ≤ 4 words}

QUALITY CHECK
Ask yourself: "Could this text be pasted onto a competitor's website
unchanged?" If yes, rewrite it with details specific to {{business_name}}.
```
