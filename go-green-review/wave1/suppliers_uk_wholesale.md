# UK wholesale solar suppliers and price sheet: INCOMPLETE (research blocked)

Status date: 16 December 2026. **This file is a placeholder. It holds no verified market data yet.**

## Why it is incomplete
1. **Web search budget used up.** On the first WebSearch call, the tool said the turn's shared limit of 200 searches across all agents had been reached. It refills at about 100 per hour. No search results were returned.
2. **Direct fetching is blocked.** `midsummerwholesale.co.uk` and `www.segen.co.uk` both returned HTTP 403 "network settings don't allow this host" (WebFetch gave ENOTFOUND). The proxy says not to probe other hosts. Supplier websites need to be added to the session's allowed network hosts, or the task has to rely on search snippets.
3. The brief bans guessing and needs a source URL for every number. So **no supplier details or prices were filled in from memory.**

## Supplier frame (24 candidates, none verified)
See `suppliers_uk_wholesale.csv`. It lists the 24 suppliers named in the task. Every row is marked NOT VERIFIED, with no prices, branches, terms or ratings. To reach the 35+ target, these still need adding and checking: local North West electrical wholesalers with solar ranges (for example Merseyside branches of CEF, Edmundson, Rexel, Denmans and YESSS), Sunsynk/Sigenergy/Aiko UK distributors, and mounting specialists (Renusol, Esdec, K2, Van der Valk, GSE resellers).

## Price sheet
`uk_wholesale_prices.csv` has the header row only, with **0 price rows**.

## The study's own assumptions: package materials cost (estimated, from BRIEF.md figures)
These are calculations from the study's inputs, **not market data**.
- UK basis: panel £51.78; inverter £750 / £896 / £1,000 / £1,300; LFP £280/kWh; mounting £48 per panel + £244 per system.
- China landed basis: brief FOB × 1.15, converted at 1 GBP = 1.3158 USD. A 440 W panel at 0.11 USD/W is 48.40 USD, which is £42.30 landed. LFP is 145 USD/kWh, which is £126.73/kWh landed. Mounting is assumed to be UK-bought in both cases.

| Package | Panels | Inverter | Battery | Mounting | **UK total ex VAT** | China landed total | Saving per set |
|---|---|---|---|---|---|---|---|
| Compact (10×440 W, 3.68 kW, 5 kWh) | £517.80 | £750 | £1,400 | £724 | **£3,391.80** | £2,217.65 | £1,174.15 |
| Home 5 (16 panels, 5 kW, 5 kWh) | £828.48 | £896 | £1,400 | £1,012 | **£4,136.48** | £2,825.01 | £1,311.47 |
| Home 6 (20 panels, 6 kW, 10 kWh) | £1,035.60 | £1,000 | £2,800 | £1,204 | **£6,039.60** | £3,920.37 | £2,119.23 |
| Home 8 (26 panels, 8 kW, 10 kWh) | £1,346.28 | £1,300 | £2,800 | £1,492 | **£6,938.28** | £4,663.20 | £2,275.08 |
| Battery retrofit 10 kWh | n/a | AC-coupled/battery inverter: not stated in study | £2,800 | n/a | £2,800 + inverter (not stated) | £1,267.29 + inverter | not computable |

The lowest and median UK wholesale costs per package, and how they compare with the study, **could not be computed** because no market prices were collected.

## Verdict
None possible yet. The table above only shows what the study assumes. Whether those assumptions hold has to be tested against real UK wholesale and China FOB prices. Whether importing is worth it at 1 to 3 containers a year depends on those prices, plus the hidden costs the ×1.15 factor may leave out (port and haulage to Liverpool, warehousing, warranty and RMA handling without a UK distributor, MCS listing of the imported models, and stock risk). None of these were researched.

## Key findings that change the study
1. None. No sourced data was collected in this run (search budget used up and supplier hosts blocked, 16 Dec 2026).

## Gaps / not found
- All supplier verification (trading in 2026, branches, NW/Merseyside presence, trade terms, delivery, Trustpilot).
- All 150+ price rows (panels, hybrid and AC-coupled inverters, LFP batteries, mounting, bird mesh, isolators, cable).
- Lowest and median package costs, and the comparison with China landed costs.
- Fix needed: rerun once the search budget refills, and/or allow supplier hosts (e.g. midsummerwholesale.co.uk, segen.co.uk) in the session network settings.
