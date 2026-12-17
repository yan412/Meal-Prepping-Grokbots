# Handoffs between Planner and Shopper

The bots don't pass big JSON payloads to each other. Everything substantial is written to the shared files in `/home/box/mealprep/` (mostly `weekly_plan.json`), and the bots send each other **one-line messages** that say what to read next. This keeps token usage low.

> **TODO:** Replace the example lines below with the exact one-liners your bots send.

| From → To | When | Example message (placeholder) | Reads / writes |
|---|---|---|---|
| Shopper → (file only) | Specials scout | *(no message; writes specials)* | writes `weekly_plan.specials` |
| Planner → Shopper | End of Stage 3 | `CART_REQUEST week=<week_id>` | Shopper reads `weekly_plan.shopping_list` |
| Shopper → Planner | End of Stage 4 | `CART_READY week=<week_id> store=<store>` | Shopper writes `weekly_plan.cart_result` |
| Shopper → Planner | Cart blocked | `CART_BLOCKED week=<week_id> reason=<reason>` | e.g. sign-in expired, item flagged |

## Rules
- Shopper never sets `cart_result.submitted` to `true`. There is no checkout step.
- Any `allergen_match`, `banned_match` or `label_unreadable` flag must reach the user, not just Planner.
- If you change a handoff line or a file it points to, bump `schema_version` and update both system prompts.
