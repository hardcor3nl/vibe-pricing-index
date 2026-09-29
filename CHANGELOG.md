# Changelog

## 2026-09-28
Initial compilation, 2026-09-28. Partial: 2 of 12 tools verified (GitHub Copilot, Claude).

## 2026-09-28 (second run)
Vendor pages became reachable. Added plans for all 12 tools (10 previously empty), re-checked Claude plans (Max 5x/20x, Team, API), computed `effectiveMonthlySoloBuilder` for 7 tools, rewrote METHOD.md and GAPS.md.

## 2026-09-29 (re-check, content wave 2)
Re-checked against vendor pages: Lovable, Bolt.new, v0, Base44, Replit, Cursor, Windsurf, GitHub Copilot, Claude. No plan price changed for those tools. Recorded changes in structure or wording:
- Windsurf (now served from devin.ai/pricing): Teams is $80 per month base plus $40 per developer, up to 200 users. The index carried $80 only. Pro $20 and Max $200 confirmed; SWE-2 free through 10 Oct 2026.
- v0: Plus $30 confirmed; the pricing page shows a struck-through $90 (not a price). v0 docs list a $20 Premium plan as sunsetted for new users. Credits: monthly expire after 65 days, purchased after one year.
- Claude: Pro $20 ($17 annual), Team standard $25/$20 and premium $125/$100 confirmed. The pricing page lists Max as "from $100" for both multiples; $100 (5x) and $200 (20x) kept from the Max help page. API: Opus 5.5 $4/$20, Sonnet 5.5 $2/$10, Haiku 4.5 $1/$5 per million tokens confirmed.
- GitHub Copilot: Pro $10, Pro+ $39, Max $100 confirmed; 1 AI credit is $0.01; Pro $15, Pro+ $70, Max $200 of credits.
- Bridge tools (not in the index, listed on /tools/*): Neon no longer shows a $19 plan; billing is usage-based (Launch $0.106 per compute-hour, $0.35 per GB-month). Hostinger Premium $2.99 promo renews at $10.99 (48-month term). Stripe's US pricing page redirected to the Dutch page, so the US 2.9% + 30 cents rate could not be confirmed.

## 2026-09-29 (Base44 month-to-month prices, wave 3 audit)
Base44 `monthlyPrice` filled: Starter 20, Builder 50, Pro 100, Elite 200. Source: Base44 blog "How much does Base44 cost" (26 Jul 2026), checked 2026-09-29; annual rates 16/40/80/160 match the pricing page and the 20% annual discount. Custom domain from Starter and above (Base44 pricing page and custom-domain help page; only the blog says Builder).
