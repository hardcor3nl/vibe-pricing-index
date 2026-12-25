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

## 2026-09-29 (consistency pass)
Softgen re-read: softgen.ai/pricing meta description still reads Starter $25/mo with 500 credits and Pro $49/mo with 1,500 credits, so `checked` moved to 2026-09-29. Replit Core $20 / $18 annual and Pro $100 / $90 annual re-confirmed on replit.com/pricing. Claude Max 5x $100 and 20x $200 confirmed on Anthropic's Max help page; Codex Pro lists $100, $200 and $500 on OpenAI's Codex pricing page (Codex is not an indexed tool).

## 2026-10-02 (wave 4 extension)
- Added four tools (16 total): Google Antigravity (Individual free, Google AI Pro/Ultra without a readable US price, Business via Google Cloud from $30 a seat), Kiro (Free, Pro $20, Pro+ $40, Pro Max $100, Power $200, Enterprise; $0.04 per extra credit), Emergent (Free, Standard $20/$17 annual, Pro $200/$167 annual, Business custom) and OpenAI Codex as sold through ChatGPT plans (Free, Go $8, Plus $20, Pro $100/$200/$500, Business $25/$20, Enterprise, API key).
- Codex was previously noted as outside the index; it is now an indexed tool. The Codex Pro plans are three records because OpenAI sells three prices without naming the tiers.
- Solo-builder figures: Kiro $20 (cheapest paid individual plan), Codex $8 (Go, by the same rule; Go is limited to lightweight tasks, Plus at $20 is the plan the page positions for focused weekly sessions); null for Antigravity (paid price unreadable) and Emergent (custom domain not stated).

## 2026-10-03 (wave 4 audit correction)
- Emergent: custom domain is available from the Standard plan up (Free: no). Source: help.emergent.sh/plans-and-credits plan comparison table (Custom Domains: Free No, Standard Yes, Pro Yes), checked 2026-10-03. The index previously said not stated. `customDomainFromPlan` filled on Free, Standard and Pro.
- Emergent `effectiveMonthlySoloBuilder` set to 20 (Standard, the cheapest paid plan with custom-domain support) under the existing solo-builder rule. No plan price changed.

## 2026-12-19 (price refresh)
- Cursor (now Grok Build): new plans for new subscribers. Free, Plus $8, Premium $30, Super $100, Ultra $200 replace Hobby, Pro $20, Pro+ $60 and Teams Standard $40.
- Claude: the $200 plan is now recorded as Ultra and the $100 plan as Max.
- Google Antigravity: US prices for Google AI Pro ($19.99) and Google AI Ultra ($99.99) became readable.

## 2026-12-22 (app builder records)
Re-read the price page or docs of all eight app builders. `allowance` is now a short plain phrase that starts with the number a buyer gets; tier detail moved to `notableLimits`.
- Atoms.dev: new plans. Basic $20 (100 credits), Pro $50 (250) and Max from $100 (500). The old Pro at $20 is closed to new buyers. Annual rates of $11, $41 and $79 a month come from help.atoms.dev. Custom domains start at Pro. Badge removal: the plan card lists it under Pro, the pricing FAQ and help centre under Basic.
- v0: the Free plan gives new users $5 of credit once. Docs say existing Free users keep $5 a month. Token rates updated (Mini $0.10/$0.50, Pro $2/$10, Max $4/$20, Max Fast $8/$40).
- Base44: prices unchanged. Backend functions and connectors are on every plan; the free first-year domain needs yearly billing on Starter or higher; Elite is the entry size of several.
- Bolt.new: prices unchanged. Free allows up to 3 collaborators. The $9 Lite plan is closed to new subscribers.
- Lovable: prices unchanged. Single sign-on is listed on every plan. Hosting a published site is free; the backend draws on credits.
- Replit: Core and Pro prices confirmed, `checked` moved from 2026-09-29. New builders no longer get the free Starter plan. The price page's $18 a month on yearly billing conflicts with a help page that says $204 a year ($17 a month).
- Softgen: prices re-read from the page's meta description only.
- Emergent: the free 10 credits are given on the first day, so "10 credits per month" was corrected. Standard shows a $1 seven-day trial.
- `effectiveMonthlySoloBuilder`: Base44 set to 20 (Starter) and Atoms.dev to 50 (Pro), because both now meet the custom-domain rule. Cursor is 8 (Plus). No other figure changed.

## 2026-12-22 (coding tool records)
Re-read the price page or docs of GitHub Copilot, Claude, Cursor, Windsurf, Cline, Antigravity, Kiro and Codex. `allowance` is now a short plain phrase; detail moved to `allowanceUnitMeaning` and `notableLimits`.
- Cursor (now Grok Build; the `tool` key is unchanged): monthly prices confirmed. Annual rates added: Plus $7, Premium $25, Super $84, Ultra $167 a month. New Teams record: Premium $30, Super $100 and Ultra $200 per seat. Existing subscribers keep retired plans until they switch.
- Windsurf (now Devin Desktop): Teams is a flat $80 a month for up to 100 members with no per-seat price; the $40 developer seat is gone. The SWE-2 offer that ended on 10 October 2026 is removed. The vendor confirms that older subscribers keep $15.
- Cline: no new accounts, credits or ClinePass since 16 December 2026; credits and ClinePass end on 15 January 2027 (docs.cline.bot/joining-replit).
- GitHub Copilot: prices confirmed. The Free plan no longer states a chat number. Business $19 and Enterprise $39 per seat added.
- Claude: subscription prices confirmed. API row moved to Opus 5.6 ($4/$20) and Sonnet 5.6 ($2/$10).
- Antigravity: Gemini Team seats added ($25 monthly, $20 annual; Premium $125/$100). The Gemini Enterprise price of $30 is an annual rate, so it moved to `annualMonthlyPrice`.
- Kiro: Teams added at $20 a seat with 500 pooled credits. The $20 first-upgrade credit is replaced by the rest of the month free plus 500 trial credits.
- Codex: prices confirmed. Plus message range now quoted for GPT-6.2 Sol; the $100 and higher Pro tiers have no five-hour limit at present.

## 2026-12-25 (open doubts settled)
No plan price changed. `checked` moved to 2026-12-25 for the three tools below; the other 13 keep 2026-12-22.
- Google Antigravity: `effectiveMonthlySoloBuilder` set to 19.99. Google AI Pro is the cheapest paid individual plan on antigravity.google/pricing, so it meets the rule for editors and agents.
- Softgen: plan cards read in a browser for the first time since September. Starter $25 (500 credits) and Pro $49 (1,500 credits) confirmed. Added the vendor's credit estimates, custom domains from Pro, the model choice per plan, collaborators, top-ups and hosting (in the buyer's own Vercel account). The solo-builder figure stays null, now because hosting is not part of the plan.
- Replit Core: $18 a month billed yearly ($216) re-confirmed on the price page. A help page still says $204.
- METHOD.md: Cursor's allowance is described as a weekly usage pool, as the vendor's docs do. It was wrongly called a dollar credit pool.
- GAPS.md: list of open gaps updated; the October note on Antigravity now says when the missing prices were filled.

## 2026-12-25 (public release)
Brings the public files up to date with the index. The previous public release was 2026-09-29 with 12 tools and 42 plans. This release has 16 tools and 71 plans. Google Antigravity, Replit and Softgen were checked on 2026-12-25, the other 13 tools on 2026-12-22. The schema is unchanged. Plan names changed for Cursor, Claude and Atoms.dev, so anything that looks up plans by name needs updating.
