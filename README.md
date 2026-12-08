# VPN price history

Point-of-sale prices for commercial VPN subscriptions, as read from the provider's own
checkout, with the date each figure was captured.

Most VPN comparisons quote one number and no date. Prices on these services move several
times a year, and the number that matters after the first term — the renewal — moves
separately from the number used to sell the plan. This repository keeps both, dated.

## What is in here

| File | Contents |
|---|---|
| `data/nordvpn-us.csv` | NordVPN plans in the US store, one row per plan per reading |
| `data/nordvpn-us.json` | The same records, structured, with the reading method attached |
| `data/nordvpn-eur.csv` | NordVPN plans read in euros, with gross totals where the checkout was set to France |

## Columns

- `date_read` — the day the checkout was read. Not the day the provider changed the price;
  we cannot see that, and guessing it would make the data worse.
- `plan` — the tier name at the time of reading. Tiers get renamed (NordVPN's top tier was
  sold as *Complete Max* until late 2026 and is *Prime* now), so the name is a fact about
  that date too, not a permanent label.
- `term_months` — length of the first term the price applies to.
- `intro_monthly_usd`, `intro_total_usd` — the promotional price for the first term.
- `renewal_annual_usd` — the list price the subscription renews at, which is what the
  customer actually pays from year two onward.
- `note` — anything needed to read the row correctly.

All figures in `nordvpn-us.*` are **before tax**, in USD, from the US store. Other regions
and currencies differ, sometimes a lot.

`nordvpn-eur.csv` uses the same shape with euro column names and three extra fields:

- `intro_total_eur_incl_vat` — the first-term total shown after France is selected as the
  tax jurisdiction at checkout (20 % VAT). Blank on readings where no jurisdiction was set;
  no gross figure is inferred.
- `vat_rate_pct` — 20 on those rows, blank otherwise.
- `checkout_exit` — the network exit country used for the reading. NordVPN varies offers by
  country, so a date alone is not enough to reproduce a figure. `market` is `FR` because the
  VAT jurisdiction is France, even when the exit was China or Japan.

## How it is collected

A person opens the provider's checkout in a browser, selects the plan and term, and writes
down what the order summary says — twice, once for the first term and once for the renewal.
No scraping, no affiliate feed, no third-party price API. The method is described in full at
[how we test](https://isvpnworth.com/how-we-test-vpns).

## What this data cannot tell you

- It is not a real-time price. If the newest row is a month old, the checkout may disagree.
- The US readings do not include taxes, which are added at checkout and vary by jurisdiction.
  The euro file includes a gross column only for readings where France was explicitly set as
  the tax jurisdiction; blank cells mean "not captured", not "zero tax".
- It says nothing about whether a plan is worth buying. That judgement is editorial, and it
  lives on the site rather than here.

## Citing this

The **Cite this repository** button in GitHub's sidebar generates a ready-to-paste citation
from `CITATION.cff`. Its preferred citation points to
[the pricing page](https://isvpnworth.com/nordvpn-pricing), which is kept current and carries
the editorial context; this repository is the dated record behind the numbers.

If you quote a figure directly, cite the row and the date, for example: "NordVPN Basic, US
store, $2.99/month for the first 27 months, renewing at $139.08/year (read 2 December 2026)."
For a euro reading, state the tax basis as well: "NordVPN Basic, 2,99 €/month for the first
27 months (80,73 € net, 96,88 € incl. 20 % French VAT), renewing at 139,08 €/year (read 7
December 2026, checkout exit Japan)." A link to the
[pricing page](https://isvpnworth.com/nordvpn-pricing) or to this repository is appreciated
but not required — the data is CC0.

## Updates

Rows are appended when a checkout reading differs from the last one. There is no fixed
schedule; readings happen roughly monthly, and more often when a provider is known to be
running a promotion change.

## Licence

Data: CC0 1.0 — public domain, use it however you like. The full legal text is in
[`LICENSE`](LICENSE); it covers everything under `data/`. Attribution is not required,
though the citation above is what makes the figures checkable.

No warranty. These are observations made on the dates stated, not a promise about the
price you will be charged. Verify at the provider's checkout before buying.
