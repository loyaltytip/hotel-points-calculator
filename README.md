# Hotel Points Calculator

A free, standalone **hotel points calculator** that turns a points balance into a real dollar figure — and tells you whether a specific award or a points purchase is actually worth it. No sign-up, no tracking, no build step: it is a pure static site that runs entirely in your browser.

**[Try the live calculator →](https://loyaltytip.github.io/hotel-points-calculator/)**

## Version and citation

Current release: **v1.1.0** (18 December 2026). See [CHANGELOG.md](CHANGELOG.md) for dated changes.

To reference this tool, cite: LoyaltyTip, *Hotel Points Calculator*, v1.1 (December 2026), [loyaltytip.github.io/hotel-points-calculator/](https://loyaltytip.github.io/hotel-points-calculator/). Typical values are the midpoints of LoyaltyTip's December 2026 planning bands; the methodology and programme-by-programme reasoning are on the [LoyaltyTip value chart](https://www.loyaltytip.com/hotel/how-much-are-hotel-points-worth/).

This tool is part of [LoyaltyTip](https://www.loyaltytip.com/), an independent resource covering airline and hotel loyalty programs, points valuations, award charts, promotions and status guides. The reasoning behind every number here is written up in the [hotel points value chart and buying guide](https://www.loyaltytip.com/hotel/how-much-are-hotel-points-worth/).

---

## What problem does it solve?

Points are quoted in a currency you cannot spend. "100,000 Hilton points" means nothing until you know what those points buy. This calculator answers three separate questions that are often mixed together:

1. **What is a balance worth?** — a quick screen of 100,000 points against a low / typical / high value band for each program.
2. **Is this specific award a good deal?** — the real cents-per-point return on a room you can actually book, after the taxes and fees the award still charges.
3. **Should I buy points at this sale price?** — a verdict based on where the price sits relative to the program's value band, not on the size of the discount.

The tool deliberately separates a *screening value* (a sensible average) from a *real redemption* (the exact room in front of you). A high screen value is a reason to look harder, not a promise that any given night is good value.

## Features

- **Nine programs in one place** — Accor, Hyatt, Choice, Marriott, Best Western, IHG, Wyndham, Radisson and Hilton, each with a low / typical / high value band.
- **Live three-box readout** — enter any balance and instantly see its low, typical and high dollar value, plus a scale bar showing where the typical value sits.
- **Buy-or-pass verdict** — enter a sale price per point and get one of four plain-English outcomes, from "buy only the shortfall on a priced award" to "do not buy at this price."
- **Real-award formula** — plug in the cash rate, the points an award costs, and the mandatory fees to get the true return on that booking.
- **Guard rails** — small balances, impossible fee figures and non-numeric input are handled explicitly instead of returning a misleading number.
- **Honest precision** — half-cent midpoints (Hilton 0.475¢, Radisson 0.325¢) keep three decimals so the figure on screen is the figure the maths actually used.
- **No dependencies** — plain HTML, CSS and vanilla JavaScript. No framework, no API calls, no cookies, no data leaves the page.
- **Responsive** — works from desktop down to a 390 px phone screen.

## The only formula you need

Everything in the award-pricing section comes from one calculation:

```text
cents per point = (cash rate for the same room − taxes and fees still charged) ÷ points the award costs × 100
```

For example, a room that costs **$350** in cash, an award that costs **50,000 points**, and **$40** in mandatory fees:

```text
($350 − $40) ÷ 50,000 × 100 = 0.62 cents per point
```

Compare 0.62¢ with the program's typical value. Above it, the award is a good use of points; below it, look for another date or property. Notice that the fees are **subtracted** from the cash rate — they are money you pay on the award and therefore reduce the value you get. Ignoring them flatters the redemption.

## How to read the verdict

| Situation | What the tool says | What it means |
|---|---|---|
| Balance under 25,000 points | A small balance: earn, do not buy on spec | Too small for most free nights; keep it alive and top up only for a priced booking. |
| Price below the low end | Buy only the shortfall on a priced award | A genuinely cheap price, but only worth buying for a room you have already found. |
| Price between low and typical | Buy only with a priced award in mind | Works if you can find an award above the sale price; loses if you cannot. |
| Price at or above typical | Do not buy at this price | Earn the points instead, or wait for a cheaper sale. |
| No price entered, typical ≤ 0.8¢ | Redeem selectively | Spend on nights whose cash rate beats the screen value. |
| No price entered, typical > 0.8¢ | Price one award before you move | The screen value is a filter, not a quote; check a real room first. |

## Hotel points value chart

Typical values are the **midpoints** of the planning bands published on LoyaltyTip, expressed in US cents as of **December 2026**. They are travel values — what the points buy toward a room — not cash you can withdraw.

| Program | Value per point | Typical | 100,000 points worth | Where the value comes from |
|---|---|---|---|---|
| Accor Live Limitless | 2.0 – 2.2¢ | 2.1¢ | $2,000 – $2,200 | Fixed redemption value set by Accor; no upside beyond the guaranteed rate |
| World of Hyatt | 1.4 – 2.2¢ | 1.8¢ | $1,400 – $2,200 | Low-category awards and luxury properties under the same chart |
| Choice Privileges | 0.6 – 1.2¢ | 0.9¢ | $600 – $1,200 | Strong at European and Asian properties, weak in the United States |
| Marriott Bonvoy | 0.7 – 0.9¢ | 0.8¢ | $700 – $900 | Dynamic pricing; luxury and resort dates create the high end |
| Best Western Rewards | 0.5 – 0.6¢ | 0.55¢ | $500 – $600 | Broad footprint but few high-value redemption sweet spots |
| IHG One Rewards | 0.5 – 0.7¢ | 0.6¢ | $500 – $700 | Fourth night reward and point breaks improve ordinary redemptions |
| Wyndham Rewards | 0.6 – 1.4¢ | 1.0¢ | $600 – $1,400 | Flat-rate tiers make the value predictable, not exceptional |
| Radisson Rewards | 0.25 – 0.4¢ | 0.325¢ | $250 – $400 | Editorial estimate; frequent promotions matter more than the base rate |
| Hilton Honors | 0.35 – 0.6¢ | 0.475¢ | $350 – $600 | Fifth night free and points-and-money help, but points are plentiful |

Two special cases are worth knowing:

- **Accor Live Limitless** does not have a value *band* in the usual sense. Points redeem at a fixed rate, so 2.1¢ is a ceiling rather than an average — there is no low-category sweet spot to stretch it further.
- **Radisson Rewards** is an editorial estimate rather than a figure drawn from the monthly valuation tables, because the program is not tracked there. Treat it as a rough screen, not a precise quote.

## Data source and how to update

The calculator has **one source of truth**: the `table.lt-table` value chart in `index.html`. On load, `app.js` reads each table row and builds the program dropdown from it. To refresh the valuations:

1. Edit the **Value per point** and **Typical** cells in the table rows in `index.html`.
2. Save. The dropdown, the three value boxes and the scale bar all rebuild automatically — **no JavaScript change is needed**.
3. Keep the full write-up on the [LoyaltyTip value chart](https://www.loyaltytip.com/hotel/how-much-are-hotel-points-worth/) in sync so the two copies never disagree.

The `pc()` helper in `app.js` formats values to two decimals but keeps a third when it is meaningful (0.475, 0.325). This matters: rounding 0.475 to 0.48 would make the screen disagree with the maths.

## File structure

```text
hotel-points-calculator/
├── index.html   # the whole tool page: chart, calculator, formula, rules, FAQ
├── style.css    # responsive layout and the calculator cards / scale bar
├── app.js       # reads the table, renders values, handles all inputs and verdicts
└── README.md    # this file
```

There is no package manager, no build output and no server component. Open `index.html` directly in a browser and it works.

## Three rules that protect your points

These are built into the tool's wording, because the common mistake is treating points as a speculative asset:

1. **Do not buy points on spec.** Most hotel points sell above their typical redemption value. A sale only works when the price per point is below the value of an award you have already found.
2. **Check the fees the award still charges.** Award nights can still attract taxes, resort fees and parking. Programs differ on whether elite status waives them. An ignored fee line makes the cents-per-point figure look better than it is.
3. **A high typical value is not a promise.** Hyatt and Accor sit well above the rest, but Hyatt value depends on low-category availability and Accor has a hard ceiling. A mid-range Hilton night is not improved by the existence of a luxury Hyatt.

## Frequently asked questions

**How much are hotel points worth?** Across these nine programs in 2026, roughly 0.325¢ to 2.2¢ each. World of Hyatt is about 1.8¢ at the midpoint; Accor Live Limitless is roughly 2.1¢ and fixed. The exact value depends on the room you replace.

**How much are 100,000 hotel points worth?** About $325 to $1,000 for most programs at the midpoint. The same balance is about $1,800 with Hyatt and $2,100 with Accor. These are travel values, not cash.

**Are hotel points worth more than airline miles?** Usually no — airline miles typically return 1.0–1.5¢ against 0.4–0.8¢ for most hotel points. Hyatt and Accor are the exceptions that can match or beat a mile.

**Is it worth buying hotel points?** Only when the price per point is below the value you will get from a specific award. Sales between 0.5¢ and 1.0¢ can work for Hyatt or Accor and usually fail for Hilton or IHG.

**Do hotel points expire?** Rules vary by program and by account activity. Elite status or a co-branded card often exempts a balance, and qualifying activity usually resets the clock. Check the program terms before letting a balance sit.

## Deploy to GitHub Pages

The repository is already live at `https://loyaltytip.github.io/hotel-points-calculator/`. To host your own copy:

1. Create a public repository on GitHub (any name, for example `hotel-points-calculator`).
2. Upload the four files (`index.html`, `style.css`, `app.js`, `README.md`) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. After a minute or two the site is live at `https://<username>.github.io/<repository-name>/`.

Because the site is static, any host that serves files over HTTPS works just as well — GitHub Pages is simply the simplest option.

## About LoyaltyTip

[LoyaltyTip](https://www.loyaltytip.com/) publishes independent guides to airline and hotel loyalty programs: valuations, award charts, buying-points guides, promotions and elite status. This calculator is a small, self-contained utility from that project, shared on its own so it can be used and forked without the rest of the site.

For the full reasoning, source links and program-by-program guidance, read the [hotel points value chart and buying guide](https://www.loyaltytip.com/hotel/how-much-are-hotel-points-worth/).

---

*Values and guidance current as of December 2026. This tool is informational and is not affiliated with any hotel loyalty program. All trademarks belong to their respective owners. Always confirm award prices, fees and terms with the program before booking.*
