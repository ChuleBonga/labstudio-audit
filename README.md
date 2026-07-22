# Founder's Prompt Audit — Lab Studio

A free, single-page revenue surface for the Lab Studio AI Prompt Pack ($27 on Whop).

**Mechanic:** A founder pastes their business type + one prompt they use. The page
runs an instant on-page "audit" that:
1. Scores their prompt maturity (0–100 + tier)
2. Names 3 specific gaps in their prompt
3. Shows 3 prompts from the pack that fix those gaps

The result renders as a shareable card with a **Download as image** button
(native `<canvas>`, no external dependencies). Every submission is posted to a
Slack webhook for lead capture. A Whop tracking pixel (`biz_mq2nWbR4AjIBlZ`) sits in `<head>`.

Built $0, static, no paid tools. Deploy target: Vercel (`labstudio-audit`).

## Local

Open `index.html` in a browser — it's fully self-contained.

## Deploy

```
vercel --prod
```

Repo auto-deploys on push to `main`.
