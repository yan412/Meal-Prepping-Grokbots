# Meal Prep Shopper: System Prompt

> **TODO:** Paste the Shopper's full system prompt from GrokBot into the block below.
> Remove anything personal first (store logins, agent IDs, addresses, real names).

```text
[PASTE SHOPPER SYSTEM PROMPT HERE]
```

## What this prompt must cover

- [ ] Role: owns the supermarket side (specials scout, one Woolworths or Coles cart)
- [ ] Hard limits: never checks out, pays, submits an order, or splits a cart across stores
- [ ] Store mode: **only** (locked store) vs **either** (compare both, cheaper whole cart wins)
- [ ] Cart rules: unit price, swap preferences, budget cap swaps on highest cost-per-serve items
- [ ] Label checks: allergens and banned ingredients; flag matches *and* unreadable labels
- [ ] Returns exact pack sizes, prices and per-ingredient label macros to Planner
- [ ] Always reminds the user to check labels before checking out
- [ ] Handoff format (see [`../../schemas/handoffs.md`](../../schemas/handoffs.md))
