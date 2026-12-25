# Gaps

## Current (25 December 2026)
- **Not published by the vendor:** the size of the usage pool at Cursor (now Grok Build), Windsurf (now Devin Desktop), Claude and Antigravity.
- **Softgen:** its own pages disagree. The Starter plan card says 10 projects and the home page FAQ says 7. The home page also advertises 12 or more AI models "at $25/mo", while the Starter card and the FAQ list two. Annual and top-up prices are not shown.
- **Replit Core yearly:** the price page shows $18 a month billed yearly ($216), which fits its "up to 10% off" label, and the index uses it. A help page still says $204. The checkout total needs an account and was not seen.
- **Atoms.dev:** its own pages disagree on whether Basic removes the badge.
- **Emergent:** publishing cost above the 50 credit minimum not stated.
- **GitHub Copilot:** its pages disagree on whether Pro includes the Claude and Codex agents.

The notes below are the record of the first run. Where they differ from the list above, the list above is current.

## First run (2026-09-28)

Vendor pages were reachable in this run. Every plan price recorded comes from a vendor page or docs page; the gaps below are fields the sources did not state or that could not be read without JavaScript.

- **Lovable:** higher credit tiers only summarised; hosting limits beyond the Cloud grant not itemised.
- **Bolt.new:** per-plan annual price not shown (only "save up to 28%"); token amounts above 10M/month and the Teams allotment not stated; custom domain on Free not stated.
- **v0:** overage price per credit not stated; annual price ambiguous on the page, left null; custom-domain plan not stated on the pricing page.
- **Base44:** monthly-billing prices not shown on the page (annual rates recorded); what one credit buys is not stated.
- **Replit Agent:** Core/Pro custom-domain plan, effort-based pay-as-you-go rates and credit pack prices not captured; annual/monthly prices from pricing page only.
- **Atoms.dev:** what one credit buys, annual prices and hosting/domain terms not captured.
- **Softgen:** plan cards unread (client-rendered); prices and credits from meta description only; free tier, hosting and domain terms unverified.
- **Cursor:** included usage amount for Pro+/Ultra and free-tier limits not stated; Pro+ and Ultra allowances only described as larger.
- **Windsurf:** quota sizes not published; annual pricing not shown (checked 2026-09-29 on devin.ai/pricing).
- **Cline:** Enterprise price is custom.
- **GitHub Copilot:** overage price and what one AI Credit buys, annual prices, Business/Enterprise seat prices unverified (docs fetch returned nothing usable).
- **Claude:** Max annual pricing not shown; usage allowances not quantified by Anthropic; Team standard seat inclusion of Claude Code taken from the pricing page.
- **Solo-builder cost:** null for v0, Base44, Replit, Atoms, Softgen (see METHOD.md).
- Tools beyond the twelve were not searched.
- Headless-browser rendering was not possible (browser did not trust the proxy CA), so JavaScript-only content could not be read.

## Added 2026-10-02 (wave 4)
- **Google Antigravity:** Google AI Pro and Ultra US dollar prices are not on antigravity.google/pricing; the Google One page served in the Netherlands showed EUR 21.99 (Pro), EUR 99.99 (Ultra 5x, "from") and EUR 219.99 (Ultra 20x). monthlyPrice null (filled on 2026-12-19: Google AI Pro $19.99, Google AI Ultra from $99.99, both now shown in US dollars on antigravity.google/pricing); rate-limit and AI credit pool sizes not stated anywhere read. Free-tier "basic weekly rate limits" unquantified. Business seat price is "starting at $30".
- **Kiro:** annual pricing and what one credit buys (tokens or tasks) not stated on the pricing page; Free plan model list from the page summary only.
- **Emergent:** what one credit buys, hosting limits and seat limits not stated on the pricing page (top-ups and custom domain from Standard are stated on help.emergent.sh). Hosting is only described as "private project hosting" from Standard; hostingIncluded null.
- **OpenAI Codex:** Pro tiers at $100, $200 and $500 are not labelled with usage multipliers on the page; Free and Go limits are not quantified; Plus/Business message estimates are ranges per five-hour period, not guarantees. Credit purchase prices "depend on your plan" and are not stated. Codex API pricing per token not recorded (token rates on the page are in credits).
- The pages for Kiro and Emergent were read through an automated text extraction, not a browser; a human spot check is advised.
