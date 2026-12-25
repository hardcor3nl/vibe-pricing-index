# Method

Scope: 16 tools (cap 16, reached 2026-10-02): AI app builders (Lovable, Bolt.new, v0, Base44, Replit Agent, Atoms.dev, Softgen, Emergent) and AI code editors/agents (Cursor, Windsurf/Devin, Claude Code via Claude plans and API, GitHub Copilot, Cline, Google Antigravity, Kiro, OpenAI Codex via ChatGPT plans). Emergent, Antigravity, Kiro and Codex were added in wave 4.

## Sources
Each plan's `source` is the vendor's own pricing page or documentation, read without a login on the date in the tool's `checked` field. Where the pricing page's plan cards are client-rendered, the vendor's own docs were used (Lovable docs `subscription-plans` and `credits-and-usage`; Cursor `x-subscription/pricing` and `models-and-pricing`, both on docs.grok.com; Claude support article on Max; Anthropic API pricing docs). Softgen's plan cards only render in a browser and were read in one on 2026-12-25; before that its figures came from the page's meta description. Currency is the source currency (USD); no conversions are made.

## Rules applied
- A field is null when the source did not state it. Prices are never extrapolated from a stated discount.
- `annualMonthlyPrice` is the per-month equivalent when billed annually, as the vendor displays it.
- Lovable, Atoms.dev and Base44 sell credit tiers; the record holds the entry tier and lists higher tiers in `notableLimits`.

## Derived: `effectiveMonthlySoloBuilder`
Profile: one person, one small app, one month, monthly billing, no overage.
- App builders: the cheapest paid plan whose vendor page states custom-domain support (Lovable Pro 100 credits, $25; Bolt Pro, $25; Base44 Starter, $20; Emergent Standard, $20; Atoms Pro, $50). Hosting inside the plan is assumed within included limits; Lovable Cloud usage draws on credits after a 20-credit grant, so heavier apps cost more.
- Builders where custom-domain support or a monthly-billed price is not stated (v0, Replit): null, not estimated.
- Softgen: null. Custom domains start at Pro ($49), but the app runs in the buyer's own Vercel account, so the plan price leaves out hosting and does not fit the profile.
- Editors/agents: the cheapest paid individual plan (Windsurf Pro, Claude Pro, Kiro Pro $20; Google AI Pro for Antigravity, $19.99; Copilot Pro $10; Codex Go $8; Cursor Plus $8, Grok and Composer models only), or $0 for Cline (model inference billed separately by the provider and not included). These exclude hosting, so they are not comparable with the builder rows.
The figure is a plan price, not a prediction of what the user's usage would cost. Copilot's allowance is a dollar-denominated credit pool. Cursor (now Grok Build) gives a weekly usage pool for its own Grok and Composer models; the vendor publishes its size only relative to the Plus plan (Premium 4 times, Super 15 times, Ultra 50 times). Other vendors' models are outside that pool and are paid from prepaid credit from the first request. Heavy agent use can exceed either allowance.

## Re-check
Monthly (prices changed materially between the earlier partial run and this one for several vendors). Confirm against each live page before quoting.

**Wave 4 (2026-10-02).** Added Google Antigravity, Kiro, Emergent and OpenAI Codex (as sold inside ChatGPT plans, not the API). Antigravity's paid tiers are bundled with Google AI plans; their US prices were added on 2026-12-19 and the solo-builder figure on 2026-12-25. Codex Go ($8) is a legitimate cheapest paid plan under the rule above but is limited to lightweight tasks; treat the Codex figure as a floor, not what a heavy user pays.
