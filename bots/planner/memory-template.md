# Meal Prep Planner: Memory Template

Most state lives in the shared files under `/home/box/mealprep/` (see [`../../schemas/`](../../schemas/)). Bot memory only holds what's needed to find and use them.

> **TODO:** Replace with the memory template your Planner actually uses. Never commit real values.

```yaml
state_dir: /home/box/mealprep/
linked_shopper_agent_id: "<SHOPPER_AGENT_ID>"   # blank = standalone mode (plain shopping lists)
onboarding_complete: false
schema_version: "1.0"
routines:
  weekly_checkin: "<scheduled routine id>"
  followup_24h: "<scheduled routine id>"
notes: []
```
