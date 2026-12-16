# Liverpool and Wirral competitors - round 2 verification (accessed 16 Dec 2026)

Files: `competitors_liverpool_r2.csv` (66 rows), `competitors_wirral_r2.csv` (48 rows). Both are complete replacements of round 1.

## 0. Method and limits (read first)
- Companies House (CH): search result pages opened for each name (gives number, incorporation date, active vs dissolved/liquidation). Accounts type, SIC and officer counts were NOT collected (company pages not opened) - "not stated".
- MCS: the official MCS installer search was queried only a few times (name search for Conscious Energy, one location search returning 12 Liverpool-centre results). A bulk crawl of the MCS search endpoint was blocked by the environment's auto-mode classifier and was not retried, so I did not enumerate the register. MCS data otherwise comes from copies: Solarable profiles (MCS cert no., certification body, CH number/date/status - Solarable states it copies the MCS register and Companies House) and Propertoasty postcode pages (MCS-derived list with Google rating/count, "verified Dec 2026"). Both are commercial lead-gen sites.
- Not obtained: Trustpilot (returns a block page), Checkatrade (HTTP 403), Which?, findcertifiedinstallers.co.uk (404), RECC/HIES/TrustMark registers. RECC/TrustMark appear only as claims on a few own sites. Employees: not stated anywhere.
- WebFetch could not reach solarable.org (DNS); curl worked. 4 searches were not used; no WebSearch calls made.
- Verification levels: A = MCS record (register or copy) AND CH both confirmed; B = one of the two, or MCS search hit/site opened; C = CH name match only / directory only; X = flagged and excluded (dissolved, insolvent, not local, not a competitor, identity doubtful).

## 1. Counts by verification level
| File | A | B | C | X (excluded/flagged) | Total rows | A+B+C usable |
|---|---|---|---|---|---|---|
| Liverpool | 28 | 15 | 14 | 9 | 66 | 57 (target 50 met; A+B = 43) |
| Wirral | 9 | 16 | 10 | 13 | 48 | 35 (target 35 met only counting C and firms based outside Wirral) |

Important caveats: only about 8 Wirral firms are actually based in Wirral postcodes (A.C. Electrics CH48, Your Energy Systems CH41, Live Manage Facilitate CH41, GENr8 CH46, Applegarth CH62, Wirral Electrical CH62, Furber Roofing CH44, plus a London-registered "Wirral Roofing"). The rest of the Wirral list is Liverpool, Flintshire/Wrexham, Chester or Lancashire firms that list Wirral coverage. Several rows appear in both files (marked "see Liverpool file"); the true unique count across both files is about 85 usable firms, not 92.
Round-1 items removed/flagged: 22 (9 Liverpool X + 13 Wirral X), including 9 dissolved companies, 1 in liquidation, and several non-local or misidentified names.

## 2. Published prices found (local firms)
| Firm | Item | Price | VAT | Normalised | Source |
|---|---|---|---|---|---|
| Everything Energy Renewables (Bootle) | Tesla Powerwall, battery only | £7,600 | not stated | if 13.5 kWh: about £563/kWh (estimated, kWh not on page) | https://www.everything-energy.co.uk (accessed Dec 2026) |
| Everything Energy | Powerwall with backup gateway | £8,900 | not stated | about £659/kWh (estimated, same caveat) | same |
| Alliant Energy (Nelson, Lancs) | "Fixed-price packages from £5,999" | £5,999 | not stated | cannot normalise: product (heat pump/solar) and size not stated | https://alliantenergy.co.uk |
| Atlantic Renewables (Stockport) | Estimator example, 20 panels | £9,468-£11,572 | not stated | kWp/battery not stated (20 x about 440 W = about 8.8 kWp, estimated, would be £1,076-1,315/kWp) | https://atlanticrenewables.co.uk |
Result: essentially NO local firm publishes a solar or solar+battery price list. This confirms (and strengthens) the round-1 finding that the market median must come from non-local sources. No £/kWp could be normalised from a local firm with certainty.

## 3. Age and churn (Companies House incorporation dates, 66 unique active local/regional companies)
- Median incorporation year 2020 (about 6 years old). Age bands: 1 yr or less 1; 2-3 yrs 12; 4-5 yrs 13; 6-10 yrs 21; over 10 yrs 19.
- Of 33 firms with an MCS certificate: median age 6 yrs; 10 are 3 yrs old or less (Bloxt 2023, Bromer 2024, KECO 2024, Generating Energy 2023, Green Wats 2023, EGI 2023, Energy & Utility Group 2023, QuantumSolarUK 2023, Your Energy Systems 2024, Alliant 2024). New MCS entrants appear at roughly 3-5 a year in this area - the market is not closed to newcomers.
- Churn evidence among round-1 names: 10 dissolved/liquidated (Delta Electrical and Solar PV, liquidation, inc. Jul 2023, so under 3 yrs; Peninsula Solar PV & EV, dissolved Feb 2026, inc. 2023; Versatyle Solar 2023; Greenleaf Energy Services Jan 2026; Allbrite Dec 2024; Electric4u 2024; Energy Green 2016; Mercury Electrical 2021; Electech 2020; Winstanley (old) 2023). A material minority of the names in round-1 directories were already dead - survival of tiny entrants is poor.

## 4. Review benchmarks (Google rating/count via Propertoasty, Dec 2026; Trustpilot/Checkatrade/Which? not retrievable)
Everything Energy 5.0 (184); ACC Renewable 5.0 (185); Spectra Solar 4.9 (155, Wigan); Prolec (NW) 4.9 (110); JCW Electrical 5.0 (91); Woodhouse 4.8 (91); Generating Energy 5.0 (87, firm only 3 yrs old); PV Fit/Genfit 4.9 (77); A.C. Electrics 5.0 (56); Solar Power Provider 5.0 (48); Your Energy Systems 4.9 (45); Integrated Energy 5.0 (18); Northern Solar 5.0 (12); Conscious Energy 5.0 (8). Everyone is 4.8-5.0: a new entrant needs 4.9+ and realistically 50-100 Google reviews to look credible; the top local firms have 180+. Note ratings are self-selected and Propertoasty may show only a subset.

## 5. Top 15 competitors (by verified age, MCS, reviews, local base)
1. Everything Energy Renewables (Bootle) - MCS NIC-602222, NICEIC, claims RECC/TrustMark, 184 Google reviews, publishes Powerwall prices.
2. ACC Renewable Energy (Aintree) - 185 reviews, 6 yrs, solar+ASHP.
3. Generating Energy (L1) - 87 reviews in 3 yrs, claims 33 L districts; likely the model for a fast entrant.
4. Conscious Energy (Mossley Hill) - solar+battery+HP, consumer finance via FCA-authorised broker, Trustpilot presence.
5. Your Energy Systems (Birkenhead) - Wirral-based, 45 reviews, growing (new group company Nov 2026).
6. A.C. Electrics (CH48) - Wirral electrician, 56 reviews.
7. Prolec (NW) - 110 reviews, solar only, covers Wirral.
8. JCW Electrical (Mold) - 91 reviews, solar+battery.
9. Solar Power Provider UK (Holywell, 15 yrs) - 48 reviews.
10. Spectra Solar (Wigan) - 155 reviews, large regional.
11. Feed It Green (15 yrs, solar specialist).
12. Northern Solar (24 yrs, few reviews).
13. Zenith Eco Solutions (Speke, 8 yrs, solar+battery).
14. E-Verve Energy (St Helens) - Which? Trusted Trader, advertises "0% VAT until March 2027".
15. Alliant Energy (Nelson) - aggressive pricing ("from £5,999"), Warm Homes loan and 0% finance marketing.
Plus Liberty Gas Group, Glyn Nuttall, MJ Quinn as established multi-trade firms with solar side lines.

## Key findings that change the study
1. Local competitor density is much higher than "about 15": 28 firms are confirmed on MCS + Companies House for Liverpool/Merseyside (Solarable lists 26 for Liverpool alone; plus Wirral, Chester, Flintshire and Lancashire firms covering the area). Source: https://solarable.org/solar-installers/liverpool (accessed 16 Dec 2026); Propertoasty CH pages. Many are tiny (sole-trader style, under 100 reviews), but a 34-installs-in-year-1 plan must win share from 40-60 active MCS firms.
2. Local firms with strong reputation already exist: Everything Energy and ACC each have about 185 Google reviews at 5.0; Generating Energy reached 87 in 3 years. The study's customer-acquisition cost and review-building assumptions for a new, un-reviewed firm in 2027 need a ramp for the first 12-18 months. Source: Propertoasty pages, Dec 2026.
3. Published local prices are almost absent (only battery-only Powerwall £7,600/£8,900 at Everything Energy; ambiguous "from £5,999" at Alliant; one estimator range at Atlantic). The study's price positioning cannot be benchmarked against local list prices; quotes are opaque, so price transparency could be a differentiator, but also means the median in the brief is from non-local sources. Sources: firm sites, Dec 2026.
4. Churn is real: about 10 of the round-1 names are dissolved or in liquidation, including firms incorporated 2023 (Delta Electrical and Solar PV in liquidation; Peninsula Solar PV & EV dissolved Feb 2026). At the same time about 10 new MCS entrants started in 2023-24. Entry is easy; survival is hard - supports a conservative base case and the need for cash buffer. Source: Companies House search pages.
5. Competitors are already marketing around the study's own variables: E-Verve advertises "0% VAT until March 2027" and Which? Trusted Trader; Alliant promotes Warm Homes loans/0% finance; Conscious Energy brokers consumer finance. A cash-only offer without finance and without TrustMark/RECC-type membership would be at a disadvantage. Sources: https://e-verveenergy.co.uk, https://alliantenergy.co.uk, https://consciousenergy.co.uk (Dec 2026).

## Gaps / not found
- Full MCS register enumeration (bulk query blocked; only copies used), exact MCS certificate dates, and technology flags for most firms.
- CH accounts type, SIC codes, officer counts, turnover/employee numbers for every firm (company pages not opened).
- Trustpilot, Checkatrade, Which? ratings; RECC/HIES/TrustMark register checks; install volume claims.
- Per-site price scraping for about 40 firms with no website or heavy JS sites (GENr8 site fetched but nothing extracted; ACC site not found).
- Checkatrade Liverpool/Birkenhead pages (403) and findcertifiedinstallers.co.uk (404).
- Wirral-based firm count (about 8) is likely a floor: directories index by MCS address; firms working from home addresses outside CH postcodes may be missed.
