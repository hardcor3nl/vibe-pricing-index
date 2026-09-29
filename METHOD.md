# Method

Scope: 12 tools (cap 16): AI app builders (Lovable, Bolt.new, v0, Base44, Replit Agent, Atoms.dev, Softgen) and AI code editors/agents (Cursor, Windsurf/Devin, Claude Code via Claude plans and API, GitHub Copilot, Cline). No further tools were added in this pass.

## Sources
Each plan's `source` is the vendor's own pricing page or documentation, fetched 2026-09-28 with plain HTTP (no login, no rendering of JavaScript-only widgets). Where the pricing page's plan cards are client-rendered, the vendor's own docs were used (Lovable docs `subscription-plans` and `credits-and-usage`; Cursor `models-and-pricing`; Claude support article on Max; Anthropic API pricing docs). Softgen's figures come from the pricing page's meta description because the plan cards did not render without JavaScript. Currency is the source currency (USD); no conversions are made.

## Rules applied
- A field is null when the source did not state it. Prices are never extrapolated: Base44 shows only annual-billing monthly rates, so its `monthlyPrice` is null even though the page states a 20% yearly discount.
- `annualMonthlyPrice` is the per-month equivalent when billed annually, as the vendor displays it.
- Lovable, Atoms.dev and Base44 sell credit tiers; the record holds the entry tier and lists higher tiers in `allowance`.

## Derived: `effectiveMonthlySoloBuilder`
Profile: one person, one small app, one month, monthly billing, no overage.
- App builders: the cheapest paid plan whose vendor page states custom-domain support (Lovable Pro 100 credits, $25; Bolt Pro, $25). Hosting inside the plan is assumed within included limits; Lovable Cloud usage draws on credits after a 20-credit grant, so heavier apps cost more.
- Builders where custom-domain support or a monthly-billed price is not stated (v0, Base44, Replit, Atoms, Softgen): null, not estimated.
- Editors/agents: the cheapest paid individual plan (Cursor Pro, Windsurf Pro, Claude Pro $20; Copilot Pro $10), or $0 for Cline (model inference billed separately by the provider and not included). These exclude hosting, so they are not comparable with the builder rows.
The figure is a plan price, not a prediction of what the user's usage would cost. Copilot's and Cursor's allowances are dollar-denominated credit pools; heavy agent use can exceed them.

## Re-check
Monthly (prices changed materially between the earlier partial run and this one for several vendors). Confirm against each live page before quoting.
