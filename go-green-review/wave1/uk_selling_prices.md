# UK domestic solar PV and battery selling prices, 2026 (Wave 1 pricing review)

Date of review: 16 December 2026. Prepared under /home/user/finjan4/go-green-review/BRIEF.md.

## 0. READ FIRST: limits of this review (honest status)

This output is **partial**. The task asked for 30+ sellers, official DESNZ/MCS tables, consumer forum quotes, SEG rates from 10+ suppliers, time-of-use rates and PVGIS. What was actually achievable:

- **No page fetching.** WebFetch and curl were blocked by the session network policy for gov.uk, ofgem.gov.uk, pv-magazine.com, solar4good.co.uk and others (403 / DNS refusal). Every figure below comes from **web-search result summaries of secondary sources**, not from the official spreadsheets or the sellers' own pages. None of it has been verified against a primary document.
- **Search budget exhausted** (a shared limit of 200 searches was hit after about 14 queries of mine). The forum searches (MoneySavingExpert, Reddit r/UKSolar, Navitron), the SEG, Flux/Intelligent Go/Cosy and PVGIS searches did not run.
- Result: 35 rows in the CSV (about 12 distinct sellers or sources with price points, of which only about 6 are real seller list prices). The target of 30 sellers was **not met**. A median/IQR table comparable to the study could not be built honestly; section 3 gives indicative ranges instead.
- Many search summaries carried odd dates (one review titled "2027"; "October 2026" and "April 2026" prices on the same seller). Treat dates as approximate.
- Search-summary figures also conflict with one another. Conflicts are reported, not resolved.
- Many sources are lead-generation or affiliate sites (ExpertSure, SolarBriton, GoingSolarUK, SolarLove, TopGreenDeals, batterystoragequotes and similar). Flagged where relevant.

A follow-up run with fetch access (gov.uk, ofgem.gov.uk, mcscertified.com, re.jrc.ec.europa.eu, seller sites, reddit.com, forums.moneysavingexpert.com, navitron.org.uk) and a fresh search budget is needed to finish items 1, 2, 5 properly.

## 1. Official data

### 1.1 DESNZ "Solar PV cost data"
Official page: https://www.gov.uk/government/statistics/solar-pv-cost-data (not fetched). Search summary says the page was last updated 28 May 2026 and includes a 2025/26 release; figures are published on Declared Net Capacity (DNC) and Total Installed Capacity (TIC) bases, with TIC costs typically 6-12% lower than DNC.

| Item | Figure | Basis | Source (secondary) |
|---|---|---|---|
| 2024/25 median, up to 4 kW | £1,876/kW | not stated | pv magazine 12 Jun 2025, https://www.pv-magazine.com/2025/06/12/uk-small-scale-solar-costs-tumble-as-competition-heats-up-for-installers/ |
| 2024/25 median, 4-10 kW | £1,780/kW | not stated | same |
| 2025/26 change vs 2024/25 | 0-4 kW -9%; 4-10 kW -8%; 10-50 kW -3% | medians | pv magazine 4 Jun 2026, https://www.pv-magazine.com/2026/06/04/uk-hits-22-3-gw-solar-capacity-as-cost-per-kw-falls/ |
| 2025/26 median, 0-4 kW | £1,595/kW (about 264,742 installs, batteries excluded) | TIC per search summary | blog sites citing DESNZ, e.g. https://solar4good.co.uk/solar-panel-costs-uk-government-data-2026/ |
| 2025/26 median, 4-10 kW | £1,546/kW | TIC per search summary | same |
| Estimated 2025/26 DNC-basis medians | about £1,707/kW (0-4 kW) and £1,638/kW (4-10 kW) | **estimated**: 2024/25 figure x (1 - reported fall) | my calculation |

Conflicts: another secondary source quotes £1,697-£1,780/kW for 2025/26 and a third £1,955/kW (up to 4 kW) and £1,645/kW (4-10 kW) "VAT included" ( https://switchtogether.co.uk/resource-hub/blog/how-much-do-solar-panels-cost ). Basis (DNC vs TIC, mean vs median, year) is not consistent, so the official table must be read directly.

Regional: one search summary gives London mean £2,101/kW up to 4 kW (4,364 installs) and £1,759/kW for 4-10 kW, and Wales cheapest at £1,424/kW (4-10 kW). **North West median and install count: not found.** The study should not claim a North West figure from this review.

VAT status of DESNZ figures: not stated in the summaries.

### 1.2 MCS Data Dashboard
Not accessed. Secondary quotes only: "average £1,668/kW for 2-10 kW as of October 2026" and England £5,552 for a 3.5 kWh system (ExpertSure, via search summary; https://www.theecoexperts.co.uk/solar-panels/cost). Battery means attributed to the 2025/26 MCS/DESNZ data by a secondary summary (https://switchtogether.co.uk/resource-hub/blog/how-much-do-solar-panels-cost): **£1,280/kWh (<6 kWh), £870/kWh (6-11 kWh), £670/kWh (11-30 kWh)**. Whether these include installation and VAT, and whether they are solar-plus-battery or battery-only, is not stated.

Ofgem and DESNZ battery-specific cost series: not found.

## 2. Price points collected (see CSV for all 35 rows)

Normalised, VAT status as reported. Domestic solar and battery installs are 0% VAT until 31 March 2027, 5% from 1 April 2027 (reported by several secondary sources, e.g. https://goingsolaruk.co.uk/british-gas-solar-review/); this was not checked against HMRC.

### 2.1 Seller list prices (installed, 0% VAT, 2026)

| Seller | System | Price | £/kWp or £/kWh | Source |
|---|---|---|---|---|
| E.ON Next | 5.82 kWp, no battery | £6,495 | £1,116/kWp | https://goingsolaruk.co.uk/eon-solar-panels-review/ |
| E.ON Next | 6 panels | £4,995 | kWp not stated | same |
| British Gas/Hive | 3.76 kWp (8x470 W), no battery | £5,035 | £1,339/kWp | https://goingsolaruk.co.uk/british-gas-solar-review/ |
| British Gas/Hive | 3.76 kWp + 5.23 kWh | £6,835 | £1,818/kWp all-in; battery increment £1,800 (£344/kWh) | https://goingsolaruk.co.uk/hive-solar-panels-review/ |
| Octopus | 12 panels + 10 kWh | £11,115 (Apr 2026); £11,845 elsewhere | kWp not stated | https://solarbriton.co.uk/octopus-energy-solar-installation-review/ |
| Octopus | battery only 5 kWh | £3,947 (Apr); £3,447 (Oct) | £789 / £689 per kWh | https://batterystoragequotes.co.uk/octopus-home-battery/ |
| Octopus | battery only about 10 kWh | £5,336 | £534/kWh | same |
| Octopus | Powerwall 3 13.5 kWh | £7,999 (blog) / £7,499 (FAQ) | £593 / £556 per kWh | same |
| EDF | 4 panels incl scaffold | £5,775 | not stated | https://solarlove.org/edf-solar-tariffs/ |
| OVO | battery 5.2 kWh | £2,444 | £470/kWh | https://goingsolaruk.co.uk/ovo-solar-panels-review/ |
| Sunsave guide | 10 kWh battery | £4,000-£6,000 | £400-£600/kWh | https://www.sunsave.energy/solar-panels-advice/batteries/costs |
| Powerwall 3 installers | 13.5 kWh retrofit | £7,096 (no gateway) / £7,345 / £7,996 (gateway); guide range £7,400-£9,900 | £526-£734/kWh | https://www.expertsure.com/uk/solar-panels/tesla-powerwall-cost/ ; https://goingsolaruk.co.uk/tesla-powerwall-review/ |

Caveats: Supplier "from" prices are for small systems (2-12 panels, under about 6 kWp), often subsidised by tariff lock-in; larger systems are "quote only" (British Gas). Sunsave's range is a lead-gen/finance seller's own guide. Supplier battery prices (OVO £2,444, E.ON "from £1,900") may only apply when bundled with solar; E.ON's standalone Sunsynk 5.12 kWh is £3,995 (https://batterystoragequotes.co.uk/eon-next-battery/).

Not found: seller list prices for GivEnergy, FoxESS, SolaX, Sigenergy retrofits as published prices; Good Energy; Project Solar, Solar Panels Network, Tesla direct; regional/local installers' price lists (Liverpool/Wirral): only one local installer's own blog figures (4 kW £5,950, 6 kW £7,950, https://www.ecoheat.ltd/blog/solar-panels-liverpool-cost-2026).

### 2.2 Regional (Merseyside / North West) indications

- Merseyside 4 kW "MCS-based" average £7,154 (£1,789/kWp), ExpertSure, lead-gen, primary not verified: https://www.expertsure.com/uk/solar-panels/solar-panels-liverpool/
- Liverpool guides, 4 kW £5,000-£9,000, 6 kW £7,500-£14,000 (several lead-gen sites; ranges include different battery assumptions).
- Wirral modelled 5 kW + 5 kWh: £11,600-£13,700 (**modelled, not quotes**; assumes £1,628/kW + £700/kWh): https://solarbypostcode.co.uk/l61-wirral/
- Solar Together (LCRCA/Wirral) bids: 4 kWp + 5 kWh £8,500-£11,500; 4 kWp + 10 kWh £10,500-£14,000, claimed 15-20% saving vs retail, **estimates by a battery vendor's blog, not scheme-published**: https://haboenergy.co.uk/solar-together-uk-home-battery . Other sites claim 33-37% discounts in earlier rounds (unverified, conflicts). The official scheme prices were not found.
- **Consumer-reported quotes (MSE, Reddit, Navitron, Which?): not found** (searches not run, budget exhausted). Which? cost table is paywalled.

## 3. Comparison to the study (indicative only, no median/IQR possible)

Study prices incl 5% VAT converted to £/kWp: Compact 4.4 kWp + 5 kWh £9,450 = £2,148/kWp; Home 5 7.04 kWp + 5 kWh £11,340 = £1,611/kWp; Home 6 8.8 kWp + 10 kWh £14,385 = £1,635/kWp; Home 8 11.44 kWp + 10 kWh £16,800 = £1,469/kWp; retrofit 10 kWh £5,500 = £550/kWh (about £524/kWh ex VAT). These are my calculations.

| Study product | Study price (incl 5% VAT) | Evidence found | Reading |
|---|---|---|---|
| Compact 4.4 kWp + 5 kWh | £9,450 (£2,148/kWp) | Hive 3.76 kWp + 5.23 kWh £6,835 at 0% VAT (£1,818/kWp; +5% = £1,909/kWp, about £8,400 for 4.4 kWp, **estimated** scaling); modelled Wirral 5 kWp + 5 kWh £11,600 (£2,320/kWp); Solar Together 4 kWp + 5 kWh £8,500-£11,500 (blog) | Study price sits inside the range but above supplier entry prices; not obviously undercutting |
| Home 5 7.04 kWp + 5 kWh | £11,340 (£1,611/kWp) | No direct comparable price point found; DESNZ 4-10 kW median £1,546/kW (no battery) + battery £2,000-£3,950 (ex-VAT) gives roughly £12,900-£15,000 at 7.04 kWp (**estimated**: 7.04 x £1,546 = £10,884 + battery) | Study price looks at or below market; margin risk |
| Home 6 8.8 kWp + 10 kWh | £14,385 (£1,635/kWp) | Octopus 12 panels (about 5.3-5.6 kWp, **estimated**) + 10 kWh £11,115-£11,845 | Study looks higher than Octopus per kWp for a larger system but Octopus is subsidised and smaller; no like-for-like |
| Home 8 11.44 kWp + 10 kWh | £16,800 (£1,469/kWp) | none found | not assessable |
| Retrofit 10 kWh | £5,500 (£550/kWh) | Octopus about 10 kWh £5,336 (0% VAT; +5% = £5,603); Sunsave £4,000-£6,000; Checkatrade 10 kWh £9,000; MCS mean 6-11 kWh £870/kWh (secondary) | Study price is in line with Octopus (a loss-leader seller) and far below the MCS mean per kWh and Checkatrade; either competitive or underpriced vs installers' real costs |

The study's market medians (£9,885 / £12,565 / £16,513 / £17,950) could not be confirmed or refuted from this evidence. No median/IQR table is given because the data are too thin and mixed (list vs modelled vs guide).

## 4. Trends, VAT, terraced houses, extras

- Trend: DESNZ median per kW fell about 9% (0-4 kW) and 8% (4-10 kW) in 2025/26 vs 2024/25, attributed to competition among installers (pv magazine, links above). 2024/25 vs earlier years: not retrieved.
- Price volatility in 2026: Hive prices "moved several times in 2026" (https://solarbriton.co.uk/sunsave-review/); Octopus 5 kWh battery moved £3,947 (Apr) to £3,447 (Oct).
- VAT: 0% until 31 Mar 2027, 5% from 1 Apr 2027 per secondary sources; effect: +5% on ex-VAT prices; many sellers may be pulling forward demand to Q1 2027 (my inference, not sourced). The study's assumption (0% until 31 Mar 2027 then 5%) matches the secondary reports.
- Terraced houses (scaffolding, small roofs): no specific data found. EDF's package mentions scaffolding up to £995; study uses £875-£1,100. Not verified.
- Typical extras (bird mesh, optimisers, EPS/backup gateway, consumer unit upgrade, G99 fee): only Powerwall Backup Gateway (+£500 to +£900 range: £7,096 vs £7,996; BOXT +£500) and "labour and electrical upgrades add £2,000-£6,000 above Tesla hardware" (guide, https://www.expertsure.com/uk/solar-panels/tesla-powerwall-cost/). Others: not found.

## 5. Customer economics inputs

Ofgem price cap, 1 Jan to 31 Mar 2027 (announced 25 Nov 2026 per search summary, not fetched; +26% on the Oct-Dec 2026 cap):
- GB average electricity unit rate 32.69p/kWh (up from 26.32p), standing charge 54.77p/day, direct debit (secondary: https://www.lowerbills.uk/price-cap ; Ofgem's own post rounds to 33p and 55p, https://x.com/ofgem/status/2125492197445239064). Typical dual fuel £2,166/yr (from £1,723).
- Merseyside and North Wales region: daily standing charge **67.59p** (Ofgem figures via https://www.hellobill.com/guides/energy-price-cap-by-region-2027). **Regional unit rate not found** (London 33.08p/kWh only).
- VAT: summary states electricity is shown without VAT because domestic electricity is "zero-rated" for this period; this conflicts with the usual 5% and must be verified on Ofgem.
- Study's 31p vs cap average 32.69p: the study is slightly conservative on the average, but the North West unit rate is unverified. Next cap due by 23 Feb 2027.

Smart Export Guarantee (very partial; from search summaries):
- OVO 20p/kWh, requires buying solar and battery from OVO and taking OVO electricity (https://goingsolaruk.co.uk/ovo-solar-panels-review/).
- Good Energy 25p/kWh, requires Good Energy customer with solar and battery installed by Good Energy Solar; reverts to about 15p after 12 months (https://www.theecoexperts.co.uk/solar-panels/smart-export-guarantee).
- EDF 18p for 12 months for installer-linked qualifying installs (https://solarlove.org/edf-solar-tariffs/).
- Octopus Outgoing fixed/agile, British Gas, E.ON and others: **not found**. 10-supplier requirement not met. Study's 12p export assumption: not verified; headline rates are installation-locked and temporary.

Time-of-use tariffs (Flux, Intelligent Go, Cosy) rates in Merseyside: **not found**.

PVGIS yield for Liverpool (south 35 degrees, east-west) and check of the study's 850 kWh/kWp: **not found** (no access to re.jrc.ec.europa.eu). Cannot confirm.

## Key findings that change the study

1. DESNZ median installed cost fell about 8-9% in 2025/26; secondary figures are £1,546-£1,595/kW (TIC) for 4-10 kW and 0-4 kW (possibly £1,640-£1,710 on DNC, estimated). Study solar prices per kWp (£1,469-£1,635 incl VAT for Homes 5/6/8) are at or below national median PV-only costs before adding batteries. Source: pv-magazine 4 Jun 2026 and blog citations above; official table not read.
2. Retrofit battery pricing is inconsistent: seller prices £470-£790/kWh (Octopus £534/kWh at 10 kWh, OVO £470/kWh), vs MCS mean £870/kWh (6-11 kWh) per secondary summary. Study's £550/kWh sits with the loss-leader suppliers, with little margin cushion if wholesale is £280/kWh plus install. Sources: https://batterystoragequotes.co.uk/octopus-home-battery/ ; https://switchtogether.co.uk/resource-hub/blog/how-much-do-solar-panels-cost
3. Large suppliers advertise very low entry prices (E.ON £1,116/kWp at 5.82 kWp; Hive £1,339/kWp at 3.76 kWp, both 0% VAT), setting a competitive anchor under the study's £1,469-£2,148/kWp. Sources: goingsolaruk.co.uk reviews linked above (affiliate site, unverified).
4. Supplier export rates of 18-25p are tied to buying the install from that supplier (OVO, Good Energy, EDF), a structural advantage against an independent installer. Sources: links in section 5.
5. Ofgem cap from 1 Jan 2027: GB average 32.69p/kWh, a 26% rise, supporting the study's 31p assumption as roughly right or slightly low; Merseyside standing charge 67.59p/day. North West unit rate not confirmed. Sources: lowerbills.uk, hellobill.com above.

## Gaps / not found

- Official DESNZ and MCS tables read directly; North West median and install counts.
- 30+ seller list prices (about 6 real seller list prices found, rest guides or modelled). No GivEnergy/FoxESS/SolaX/Sigenergy published prices, no local Merseyside installer list prices beyond one blog.
- Consumer-reported quotes (MSE, Reddit, Navitron, Which?).
- Median/IQR table; terraced-house premium; extras price list; price trend 2024 to 2026 beyond DESNZ medians.
- SEG rates for Octopus, British Gas, E.ON and others; Flux/Intelligent Go/Cosy rates; PVGIS yield; North West unit rate; VAT treatment of electricity.
- Cause: fetch blocked by network policy and the shared search budget (200) exhausted. Hosts to allow: www.gov.uk, www.ofgem.gov.uk, www.pv-magazine.com, re.jrc.ec.europa.eu and seller/forum domains.
