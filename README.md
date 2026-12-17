# Meal Prep Planner & Shopper

A two-bot Grok Bot system that plans tasty, high-protein weekly meal preps, tracks your real pantry stock, writes mobile-friendly cooking guides, and fills your Woolworths or Coles cart. Checkout stays completely in your hands.

High-protein meal prep usually means guessing macros, buying "800 g" of chicken when it only comes in 1 kg packs, cooking for half a day, then eating the same thing five days straight because planning a second meal was too much effort. This system fixes that.

It's the cleaned-up public version of the 6-bot setup I presented at the **Brisbane Grok Bot meetup**, cut down to two bots that share one workspace.

## Before / after

| | Before | After |
|---|---|---|
| Weekly prep time | 4–5 hours | **~2 hours** |
| Meals per week | 1 meal, repeated | **2 different meals** |
| Quantities | Recipe grams, half-used packs | **Scaled to whole supermarket packs** |
| Groceries | Manual list, manual cart | **Cart filled for you. You still check out.** |
| Macros | Generic database estimates | **Calculated from the nutrition labels of what you bought** |
| Pantry | "I think we have paprika?" | **Tracked quantities with confidence tiers** |

---

## 🚀 Quick start / import

| Bot | Marketplace template |
|---|---|
| 🧠 **Meal Prep Planner** | [Import Meal Prep Planner](PLANNER_MARKETPLACE_LINK) <!-- TODO: paste Marketplace link --> |
| 🛒 **Meal Prep Shopper** | [Import Meal Prep Shopper](SHOPPER_MARKETPLACE_LINK) <!-- TODO: paste Marketplace link --> |

Import **both**. Planner can run on its own and give you plain shopping lists, but the full loop needs Shopper. To build them by hand instead, everything is in [`bots/`](bots/).

---

## How it works

```mermaid
flowchart LR
    U([You])
    P[Meal Prep Planner]
    S[Meal Prep Shopper]
    FS[("Shared state<br/>/home/box/mealprep/")]
    C[["Woolworths or Coles cart<br/>unsubmitted"]]
    CR[(Cronometer)]

    S -->|"1. specials scout"| FS
    P -->|"2. check-in + meal pitch"| U
    U -->|"3. pick a pair, Check First answers"| P
    P -->|"one-line cart request"| S
    S -->|"4. fill cart + label checks"| C
    S -->|"pack sizes, prices, label macros"| P
    P -->|"rescale, cook guides, pantry commit"| FS
    P -.->|"optional macro logging"| CR
    P -->|"mobile HTML cook guides"| U
    U -->|"review labels and check out"| C
    U -->|"24h follow-up: Keep / Tweak / Bin"| P
    P <--> FS
```

### How the two bots split the work

| Bot | Responsibilities | What it never does |
|---|---|---|
| **Meal Prep Planner** | Weekly check-ins, recipe search and quality vetting, whole-pack scaling, pantry and freezer tracking, receipt reading, mobile HTML cook guides, optional Cronometer macro logging, and 24-hour follow-up ratings. | Never opens supermarket checkouts, orders, pays, or posts/comments on social media. |
| **Meal Prep Shopper** | Weekly specials scouting (proteins and produce) and filling one Woolworths or Coles cart with unit-price, allergen, banned-ingredient, budget, and nutrition-label checks. | Never checks out, pays, submits an order, or splits a cart across stores. |

Both bots share a small set of JSON files (`/home/box/mealprep/`) and pass only short one-line handoffs to each other to keep token usage low.

---

## Setup guide (about 3 minutes)

### 1. Import both bots
Use the Marketplace links above, or create two bots by hand from:
- [`bots/planner/`](bots/planner/): system prompt, skills, routines, memory template
- [`bots/shopper/`](bots/shopper/): system prompt, skills, routines, memory template

### 2. Run Planner onboarding
Start chatting with **Meal Prep Planner**. It first shows a **sample week** (two meals, macros, estimated cost, shared produce) so you can see what you're getting, then asks three short sets of questions:

**Step 1: Where and when**
- Suburb and postcode (sets country and timezone)
- Store: **Woolworths** or **Coles**, and mode: **only** (always that store, e.g. for a staff discount) or **either** (Shopper compares both and picks the cheaper whole cart)
- Fulfilment (Direct to boot, pickup, delivery)
- Cook day and weekly check-in time (default: cook-day morning, 8:15am)

**Step 2: What you eat**
- Meals per week and serves per meal (default: 2 meals × 3 serves)
- Eating slots (e.g. lunch, dinner)
- Diet (omnivore, pescatarian, vegetarian, vegan, halal, kosher, other) and whether every meal must include meat or seafood
- Allergens and banned ingredients
- Macro targets (kcal and protein per serve), or *"estimate for me"* (650 kcal / 40 g protein; gym preset 1,000 kcal / 60 g)
- Optional weekly budget cap (off by default)

**Step 3: Your kitchen and linking Shopper**
- Appliances (oven, air fryer, rice cooker, slow cooker, blender, egg cooker…), stove burners, biggest pot size
- Staples check: Planner lists everyday staples and asks only what you **don't** have. Exact quantities fill in from your first few carts and receipts.
- **Wire the handoff:** paste your **Meal Prep Shopper** agent ID (or skip it and run Planner standalone with plain shopping lists)

Planner then creates the shared state files and schedules two routines: the **weekly check-in** and the **24-hour post-cook follow-up**.

### 3. Run Shopper setup
One quick chat with **Meal Prep Shopper**:
- Save swap preferences (e.g. extra lean mince, free range, brand bans)
- Sign in to Woolworths/Coles in the browser via the secure form
- Link Planner (paste Planner's agent ID)
- Schedule the weekly specials scout (default: 30 minutes before your check-in)

That's it. Your first check-in arrives on your next cook day.

---

## How a normal week runs

**Stage 1: Specials scout (Shopper).** Shortly before check-in, Shopper checks that week's specials for proteins and produce and saves them to `weekly_plan.json`. It doesn't open a browser or touch a cart at this stage.

**Stage 2: Check-in and meal pitch (Planner).** Planner messages you with perishables expiring within 3 days, any unanswered rating from last week, and asks what cuisine you feel like. It then searches YouTube, TikTok, Instagram and recipe sites (favouring what's on special), runs every candidate through the quality gate, and pitches **2–3 distinct Meal A + Meal B pairs**. Each pitch shows the creator link, prep time, kcal/protein per serve, estimated cost and key ingredients. If your freezer stash has built up, one option can be a freezer-clear week.

**Stage 3: Pick and 30-second "Check First" (Planner).** Every scaled ingredient is checked against real pantry quantities. An item only counts as covered if `current stock - recipe need >= low-stock threshold`. For up to 5 uncertain staples, Planner asks one quick **Check First** question. Then it sends Shopper a one-line cart request.

**Stage 4: Cart fill and safety checks (Shopper).** Shopper fills one cart: optimises for unit price and your swap preferences, checks ingredient panels against your allergens and bans (flagging matches *and* unreadable labels), offers swaps if you're over budget, reads exact pack sizes and nutrition labels, **stops at an unsubmitted cart**, and sends everything back to Planner.

> **Safety reminder:** Shopper always reminds you to check product labels yourself before checking out.

**Finish (Planner).**
1. **Whole-pack rescale and real macros** from supermarket nutrition labels
2. **Mobile HTML cook guides**: grouped ingredients (spoons + g/ml), prep/sauce cards, numbered timed steps with checkboxes, heat badges, "taste and adjust" cues, and a mandatory **Storage, Day-4 Texture & Reheat** section
3. **Pantry commit**: adds bought packs, deducts everything used (spices, oils and sauces included), and appends every change to `pantry_ledger.jsonl`
4. **Optional macro logging** to Cronometer, one entry per dish per eating day

**24-hour follow-up (Planner).** The evening after cook day, one message asks for Keep / Tweak / Bin and a 1–5 for each meal, plus anything that ran out or was left over. Winners go to `keepers.json`, flops go on the blocklist, and leftovers/freezer portions are updated.

---

## Key features & toggles

| Feature | What it does | Where it lives |
|---|---|---|
| 🚫 **Allergens & bans** | Excluded from recipes *and* checked against product ingredient panels. Unreadable labels get flagged, not assumed safe. | `user_profile.json` |
| 😋 **Taste & reheat** | Taste beats macros: targets are hit with plain protein/carbs/measured fats, never by multiplying sauces. Every guide has a Day-4 texture and reheat section. | Built in |
| 📦 **Pantry confidence tracking** | Three tiers: `exact_pack`, `estimated`, `verify_before_cart`. After 3 cooks on an estimated item, or once it drops below its low-stock threshold, it gets flagged for a check before the next cart. | `pantry.json` |
| 🎯 **Macro targets** | kcal and protein per serve, with an "estimate for me" default and a gym preset. Final macros come from real labels. | `user_profile.json` |
| 🏬 **Store choice** | Woolworths or Coles, in **only** or **either** mode. Always one store per cart. | `user_profile.json` |
| 👥 **Household split** | One shared base (carbs, veg, sauce) for 2+ people, branching only the protein and portion multiplier. | `user_profile.json` toggle |
| 💰 **Weekly budget cap** | Over-budget swap suggestions before the cart is handed back. Off by default. | `user_profile.json` toggle |
| 📊 **Food tracker logging** | Optional Cronometer logging, or paste-ready macro blocks if no tracker is connected. | `user_profile.json` toggle |
| 🧊 **Freezer stash** | Tracks frozen portions and triggers freezer-clear weeks. | `freezer_stash.json` |
| ⭐ **Keepers & ratings** | Favourite dishes, creator scores, blocklisted recipes. | `keepers.json` |
| 🛑 **No auto-checkout** | Shopper only fills the cart. Always on, by design. | Built in |

### Recipe quality and scaling guardrails

- **Engagement bars:** YouTube 50k+ views and 2%+ likes (or 20k+ and 3%+); TikTok 100k+ views and 1%+ saves; recipe sites 4+ stars from 50+ ratings; Instagram needs verified "I made it" comments or a linked written recipe.
- **Verbatim amounts only:** every ingredient, spices and sauces included, needs an explicit amount from the creator. "Comment for the recipe" posts are rejected.
- **Comment and ratio audits:** top comments are scanned for recurring complaints (bland, dry, too salty, soggy), and ratios, cook times and stated macros are sanity-checked.
- **Sub-linear spice scaling with hard caps:** proteins and carbs scale linearly; potent spices, salt and strong sauces scale at 65–75% of the increase and are capped per 500 g of meat (e.g. Chinese five spice max 2 tsp / 500 g).
- **Start at ⅔:** cook guides tell you to add ~⅔ of potent seasonings first and adjust to taste.

### Pantry and receipts, anytime

Message Planner whenever:
- *"Bought 1kg chicken thighs"*, *"Finished the soy sauce"*, *"Sriracha is half a bottle"*
- Send a **receipt** photo or text: food lines are extracted, non-food skipped, duplicates of recent carts removed
- Send a **fridge/pantry photo** to log visible items as estimates
- Ask *"Do I have paprika?"*

---

## Shared state files (`/home/box/mealprep/`)

| File | Purpose | Schema |
|---|---|---|
| `user_profile.json` | Preferences, store mode, schedule, diet, allergens, gear, feature toggles | [schema](schemas/user_profile.schema.json) |
| `pantry.json` | Stock with quantities, units, confidence tiers, low-stock thresholds, use-by dates | [schema](schemas/pantry.schema.json) |
| `pantry_ledger.jsonl` | Append-only log of every addition and deduction | [schema](schemas/pantry_ledger.schema.json) |
| `keepers.json` | Rated recipes (Keep / Tweak / Bin), creator averages, blocklist | [schema](schemas/keepers.schema.json) |
| `freezer_stash.json` | Frozen portions and dates frozen | [schema](schemas/freezer_stash.schema.json) |
| `weekly_plan.json` | Live state of the current week's 4-stage run | [schema](schemas/weekly_plan.schema.json) |

The one-line messages the bots send each other are documented in [`schemas/handoffs.md`](schemas/handoffs.md).

---

## Repo layout

```
.
├── README.md
├── LICENSE
├── bots/
│   ├── planner/   system-prompt.md · skills.md · routines.md · memory-template.md
│   └── shopper/   system-prompt.md · skills.md · routines.md · memory-template.md
└── schemas/       *.schema.json · handoffs.md
```

---

## Contributing / feature requests

Got an idea? **[Open an Issue](../../issues/new/choose).** Some I'd love help with:
- More stores (Aldi, IGA, Harris Farm, overseas supermarkets)
- Other food trackers besides Cronometer
- Better recipe sources or vetting rules
- Bugs in pack scaling, spice caps or pantry deductions

PRs welcome. If you change a state file or handoff format, update the matching file in `schemas/` and both bot prompts in the same PR.

## Disclaimer

Hobby project, not nutrition or medical advice. Always read allergen labels yourself and review your cart before paying. Not affiliated with Woolworths, Coles, Cronometer or xAI.

## License

[MIT](LICENSE)
