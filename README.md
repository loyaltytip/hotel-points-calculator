# Hotel Points Calculator

**[Try the live calculator →](https://loyaltytip.github.io/hotel-points-calculator/)**

A free, standalone hotel points value calculator. Pure static site: no build step, no dependencies.

This tool is part of [LoyaltyTip](https://www.loyaltytip.com/), a frequent traveler resource covering airline and hotel loyalty programs, points values, award charts, promotions and status guides. For the full value chart and program-by-program guidance, see the [hotel points value chart and buying guide on LoyaltyTip](https://www.loyaltytip.com/hotel/how-much-are-hotel-points-worth/).

## Files

- `index.html` — the full tool page (value chart, calculator, formula, FAQ)
- `style.css` — responsive styling
- `app.js` — calculator logic; reads the value chart table as its single data source

## Data source

Typical values are US cents as of December 2026 and are the midpoints of the planning bands published on [LoyaltyTip's hotel points value chart](https://www.loyaltytip.com/hotel/how-much-are-hotel-points-worth/). Low and high columns are the ends of each band, except Accor Live Limitless, whose redemption value is fixed by the program. Radisson Rewards is an editorial estimate because it is not in the monthly valuation tables. To update, edit the figures in the `table.lt-table` rows in `index.html`; the calculator picks up low, typical and high values from that table automatically — no JavaScript change needed. The full write-up is published on [LoyaltyTip](https://www.loyaltytip.com/).

## Deploy to GitHub Pages

1. Create a new public repository on GitHub (any name, e.g. `hotel-points-calculator`).
2. Upload the three files (`index.html`, `style.css`, `app.js`) to the repository root.
3. Go to repository **Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**.
5. Choose branch `main` (or `master`) and folder `/ (root)`, then save.
6. After a minute or two the site is live at `https://<username>.github.io/<repository-name>/`.
