# Wave 1 round 2: nationals and wider-region competitors (Liverpool / Wirral)

Date of research: 16 Dec 2026. Currency GBP. Prices as published by each seller, with VAT basis stated where the page gives it. CSV companion: `competitors_nationals_wider_r2.csv` (same folder).

## 0. Method and status (replaces round 1)
- **Network:** The round-1 block is lifted for most seller sites. Pages opened directly with curl or WebFetch are marked "verified (page opened)". Trustpilot (uk/ie/www), Companies House search (via WebFetch-equivalent only where it returned 200), Glow Green, Heatable, Wickes, Project Solar and LCR council news returned 403, and effectivehome.co.uk / solartogether.co.uk did not resolve (DNS). Those rows stay "snippet only" or "not fetched".
- **Web searches used:** 1 of 10 (Solar Together LCR round 4).
- **Trustpilot:** no live rating or count was obtained. All Trustpilot figures are round-1 search snippets.
- **MCS:** the MCS installer directory (mcscertified.com/find-an-installer) is client-side filtered (`Showing 12 of 5688 results`, no static name or postcode query). No Group B firm's MCS status could be confirmed from a fetched record.
- **Companies House:** search result pages opened (200) for 31 names. Records for 11 in-scope firms are confirmed (number, status, incorporation date, registered address). Several searches returned 403.

## 1. National price comparison (verified page prices; £/kWp normalised)
| Seller | Configuration | kWp | Battery kWh | Price GBP | £/kWp (est.) | £/kWh battery (est.) | VAT basis | Date | Status |
|---|---|---|---|---|---|---|---|---|---|
| E.ON Next | 6 x 490 W, hybrid inverter, no battery | 2.94 | 0 | 4,995 | 1,699 | n/a | not stated on page | 2026 | verified |
| E.ON Next | 12 x 490 W, hybrid inverter | 5.88 | 0 | 6,495 | 1,105 | n/a | not stated on page | 2026 | verified (round 1 used 5.82) |
| Hive (page names Glow Green as installer) | 8 x 470 W, survey, scaffold | 3.76 | 0 | 5,035 "from" | 1,339 | n/a | not stated | 2026 | verified (round 1 said 8 x 400 W, £5,610: conflict) |
| Hive / Glow Green | 8 panels + 5 kWh battery | 3.76 | 5 | 6,835 | n/a | battery step £1,800 = £360/kWh | not stated | 2026 | verified |
| Good Energy | Packages from (10 panels = 4.75 kWp example) | 4.75 (example) | 0 | 6,930 | 1,459 (if 10 panels) | n/a | incl. installation, VAT not stated | Oct 2026 | verified |
| Good Energy | Gold: 10 panels + Powerwall 3 | not stated | 13.5 | 14,320 | n/a | n/a | not stated | Oct 2026 | verified |
| Spirit Energy | PW3, 4-5 kWp (8-10 panels) | 4-5 | 13.5 | 12,250-15,000 | ~2,722-3,750 | n/a | not stated | 2026 | verified (range) |
| Spirit Energy | PW3, 5-6 kWp / 6-7 / 7-8 / 8-9 | 5-9 | 13.5 | 12,750-23,000 (rows) | see CSV | n/a | not stated | 2026 | verified |
| Octopus | 2 panels x 455 W, no battery (headline) | 0.91 | 0 | 5,130 | 5,637 | n/a | not stated | Nov 2026 | verified, CONFLICT with 6,663 (April 2026 FAQ) on same page |
| Octopus | 2 panels, no battery (FAQ) | 0.91 | 0 | 6,663 | 7,322 | n/a | not stated | Apr 2026 | verified |
| Octopus | 12 x 455 W + 10 kWh smart battery | 5.46 | 10 | 11,115 (FAQ) / 11,845 (headline) | 2,036 incl. battery | not separable | not stated | Apr 2026 | verified, CONFLICT |
| Octopus | 8 panels + 5 kWh (essential / smart) | not stated | 5 | 8,623 / 9,018 | n/a | n/a | not stated | Jun 2026 | snippet only |
| EDF | Panels from (0% VAT) | not stated | 0 | 5,775 | not computable | n/a | 0% VAT stated | undated | verified |
| EDF | Sunsynk battery from (incl. inverter, 0% VAT) | n/a | not stated | 3,995 | n/a | n/a | 0% VAT | undated | verified |
| EDF | Tesla Powerwall 3 | n/a | 13.5 | 7,995 | n/a | ~592 (est.) | not stated | undated | verified |
| OVO | Solar, "typical home" | not stated | n/a | "from about 5,000" (range to 10,000+) | not computable | n/a | not stated | 2026 | verified (round-1 £4,999 for 4 panels not re-checked) |
| Sunsave | Solar & Battery / Home Battery | not stated | not stated | from £59/mo (3/10/20-yr); Home Battery from £32/mo | not computable | n/a | not stated | 2026 | verified (no GBP package price on page) |
| Study v12 (for reference) | Home 5: 16 x 440 W, 5 kWh | 7.04 | 5 | 11,340 (incl. 5% VAT) | 1,611 (incl. battery) | n/a | incl. 5% VAT | Nov 2026 | BRIEF.md |

Read-across: the nationals' panel-only or panel-led prices run about £1,100-1,460/kWp (E.ON, Hive/Glow Green, Good Energy), 15-30% below the study's £1,611/kWp, but the study figure includes battery and the nationals' figures do not. The like-for-like test is not possible from published "from" prices: scaffold, roof type and inverter differ. Battery-inclusive packages are roughly £2,000-2,100/kWp for Octopus's 5.46 kWp + 10 kWh bundle; Spirit PW3 packages run about £2,700-3,750/kWp, not directly comparable.

Glow Green: the Hive page presents Glow Green's own pricing (8 x 470 W, £5,035). glowgreenltd.com returned 403 on all paths, so the Glow Green row is "verified via Hive page only". Round-1's "£795-£1,195/kWp (Independent, Nov 2026)" is not confirmed.

## 2. Export tariffs tied to installs
| Supplier | Rate | Condition | Status | Source |
|---|---|---|---|---|
| E.ON Next | 17.5p/kWh (Premium v3) | E.ON import customers who buy E.ON solar | verified | https://www.eonnext.com/solar-panels/buy |
| OVO | 20p/kWh SEG | OVO supply, panels + battery; 15p panels-only (round 1) | verified (20p) | https://www.ovoenergy.com/solar-panels |
| Good Energy | 12p/kWh Solar Savings; 25p/kWh for 12 months | 25p only with solar and battery from Good Energy | verified | https://www.goodenergy.co.uk/products/solar-panels/ |
| EDF | 18p/kWh Export Exclusive 12m V2 | Battery purchase from EDF | verified | https://www.edfenergy.com/for-home/battery-storage |
| British Gas | 12.0p/kWh Export Premium | BG electricity customers | verified | https://www.britishgas.co.uk/smart-home/greener-homes/solar-panels-battery-storage.html |
| Octopus | Outgoing fixed 12p/kWh (from 1 Mar 2026, cut from 15p) | Octopus supply; not tied to buying solar | snippet only (round 1) | octopus.energy help article |

The study assumes 12p. Supplier-tied rates of 17.5-25p are available only to customers who buy that supplier's own solar or battery, so a standalone installer can match at most 12p. The gap is 5-13p/kWh for those customers (estimated; not modelled in annual value).

## 3. Finance and warranties
- **0% finance is now mainstream among nationals.** E.ON: 0% APR up to 5 years on homepage, with a representative 4.6% APR over 10 years (£9,695 at £100.38 x 120). Sunsave and Hive/BG: example 8.9% APR, 240 x £59, loan £6,753 at 5.2%, total repayable £14,160 (page). So Energy: 0% over 3 years on selected products. Octopus: fixed-term loan, GBP 500 deposit, APR not stated. OVO: finance offered, terms not stated.
- **Warm Homes Loan (launched Oct 2026, up to £15,000 per product, lender-set rates):** MSE (10 Nov 2026) lists Sunsave and Homeserve (partnering E.ON) among participating lenders and says rates are not yet confirmed. Whether an independent installer can offer it was not found.
- **Warranties (verified):** Sunsave 20-yr Solar & Battery Guarantee, 25-yr panels, 30-yr performance, 10-yr battery, 6-yr workmanship. Octopus 25-yr panels, 30-yr linear output, 25-yr inverter (IQ8), 10-yr Powerwall 3 (from Tesla). Good Energy 25-yr solar, 12-yr inverter, 10-yr PW3. E.ON 30-yr panel performance. OVO 10-yr workmanship (round 1 said 2-yr: conflict, page is authoritative).

## 4. Trustpilot and review counts
Not verified: all Trustpilot domains returned 403 to curl and failed in WebFetch. Round-1 snippets only (not re-checked): Glow Green 4.5-4.7 (14,424 reviews), Project Solar 4.5 (~7k), Effective Home 4.5 (~3.4k), Solar Fast/Wickes 4.5. Counts vary by source.

## 5. Solar Together / group buying
- **Liverpool City Region (LCR):** round 4 launch (late Oct 2025) confirmed by LCRCA news (page 403 via curl; date from search). Round-3 claim: typical 14-panel installation 37% below market; round 2: 33% (LCRCA claim, not independent). Round-4 winning installer and prices: **not found** (solartogether.co.uk did not resolve). Sources: https://www.liverpoolcityregion-ca.gov.uk/news/liverpool-city-region-combined-authority-launches-fourth-round-of-group-buying-scheme-for-solar-panels (search result).
- **Wirral:** council page (verified) says "registration now open" for the next round; no dates, installers or prices. https://wirral.gov.uk/housing/help-your-home/energy-efficiency/solar-panel-scheme-solar-together
- **Cheshire West & Chester / Warrington:** registration to 25 Sep 2026 (verified); the round is now closed as of 16 Dec 2026. 473 installs 2023-25 across the borough. Winner and prices not on page. https://www.cheshirewestandchester.gov.uk/residents/energy/home-energy/switch-together-solar

## 6. Group B summary (Companies House verified; MCS not verified)
| Result | Firms |
|---|---|
| In target region, Companies House verified (11) | Applegarth Engineering Ltd 05858271 (Bromborough, Wirral); M A Cooper Projects Ltd 06771944 (Deeside); JCW Electrical Services Ltd 12526978 (Mold, Flintshire); Solartech Installations Ltd 07913633 (Wrexham, adjacent); Spectra Solar Ltd 13758631 (Wigan); Atlantic Renewables Ltd 07893545 (Stockport); Solarus Energy Ltd 10560692 (Stockport); Greentech Renewables Ltd 12902505 (Middleton, Manchester); Apex Doma Ltd 11573613 (Wilmslow, Cheshire East); Carbon Zero Renewables Ltd 08334425 (St Asaph, N Wales); Smart Energi Ltd 13758492 (Denbigh, N Wales) |
| Outside core region, CH verified (6) | UPS Solar 14489131 (Chorley); Greener Energy Northwest 12667954 (registered London); Ecocute 07198100 (Barnsley); Certified Renewable Solutions 16087435 (Harrow); Bright Sky Solar 08127457 (Poole); Ecowise Renewables 14145427 (King's Lynn); Springwell Electrical 13880723 (Hartlepool) |
| Dissolved (exclude) | Electech Installations (10911612, 06755165) |
| No exact name match on first results page | Conscious Energy (possible link: NASD Energy Ltd 12014617, Mossley Hill, Liverpool: unverified), TJS Solar, The Solar Renewables Co, Soly Energy UK, Helpinu Solar |
| Companies House 403 via curl | ProElec Electrical Services, E-Verve Energy, JM Renewable Solutions, WOW Energy, HSB Renewable Energy, GGRS Energie |

**Status against the 25-firm target:** 11 firms are verified on Companies House in the target geography. None has a confirmed MCS number from a fetched record, and no firm website was fetched for the MCS check. The brief's "verified" standard (website + Companies House + MCS) is therefore met for 0 firms. The round-1 count of 30 names is not a verified list.

**Conflicts found in Group B:** Greentech (directory: Liverpool; registered Middleton, Manchester). Carbon Zero (directory: Liverpool; registered St Asaph, N Wales). Greener Energy Northwest (ExpertSure: Merseyside; registered London). Apex Doma (round 1: Chester; registered Wilmslow). Spectra (Which?: Chester also; registered Wigan).

## Key findings that change the study
1. **Nationals price panel-led systems well below the study's blended £/kWp.** E.ON 5.88 kWp at £6,495 = £1,105/kWp; Hive/Glow Green 3.76 kWp at £5,035 = £1,339/kWp; Good Energy 4.75 kWp example at £6,930 = £1,459/kWp (estimated). The study's £1,611/kWp includes battery, so the gap is partly a basis difference. Still, the study's price needs an explicit like-for-like test before it is used. (Sources: https://www.eonnext.com/solar-panels/buy; https://www.hivehome.com/shop/solar-panels; https://www.goodenergy.co.uk/products/solar-panels/)
2. **Finance is now a standard part of national offers, and the study has none.** E.ON offers 0% APR up to 5 years, Sunsave and Hive show an 8.9% APR example, and So Energy advertises 0% over 3 years on selected products (Sunsave 0% term not confirmed on its page). Round 1's claim that E.ON offers 0% for only 2 years is wrong. The Warm Homes Loan (up to £15,000) adds a further 0%-to-low-rate channel. (Sources: https://www.eonnext.com/solar-panels/buy; https://www.sunsave.energy/; https://so.energy/go/solar-finance; https://www.moneysavingexpert.com/news/2026/10/warm-homes-loan-scheme/)
3. **Supplier-tied export rates exceed the study's 12p.** E.ON 17.5p, OVO 20p, Good Energy 25p for 12 months (battery bundle), EDF 18p with battery. A standalone installer can offer at most 12p (British Gas and Octopus level). Study's export assumption holds for the general market but understates the competitive pull of supplier bundles. (Sources: https://www.eonnext.com/solar-panels/buy; https://www.ovoenergy.com/solar-panels; https://www.goodenergy.co.uk/products/solar-panels/; https://www.edfenergy.com/for-home/battery-storage)
4. **Warranty and guarantee claims set the bar.** Sunsave's 20-yr guarantee, Octopus's 25-yr panels plus 10-yr Powerwall 3 warranty, Good Energy's 25/12/10-yr, and OVO's 10-yr workmanship warranty (round 1's 2-yr claim is wrong) are all standard offers from nationals. A new entrant with no warranty product will be at a visible disadvantage. (Sources: https://www.sunsave.energy/; https://octopus.energy/homesolar/installation-packages/; https://www.goodenergy.co.uk/products/solar-panels/; https://www.ovoenergy.com/solar-panels)
5. **Group B is not yet a verified competitor list.** Only 11 in-target firms are confirmed on Companies House, and 0 have a confirmed MCS record. Three directory "Liverpool base" claims are contradicted by registered addresses (Greentech, Carbon Zero, Greener Energy Northwest). The study's competitor count (about 15 installers) cannot be updated upward on verified evidence. (Sources: Companies House search results, https://find-and-update.company-information.service.gov.uk/search/companies?q=greentech+renewables ; https://find-and-update.company-information.service.gov.uk/search/companies?q=carbon+zero+renewables ; https://find-and-update.company-information.service.gov.uk/search/companies?q=greener+energy+northwest)

## Gaps / not found
- Trustpilot ratings and counts for every seller: blocked (403) on all domains. Round-1 snippets only.
- Glow Green, Heatable, Wickes/Solar Fast, Project Solar, Effective Home, Sunsave's 0% 3-yr terms: own pages blocked or not parsed. Sunsave's 36 x £188 example from round 1 not confirmed.
- Solar Together LCR round 4 winning installer and prices; LCRCA and solartogether.co.uk not reachable; no published results found.
- Wirral round dates, installers and prices: not on the council page.
- MCS status for every Group B firm: the directory is client-side only.
- Companies House: 403 for ProElec, E-Verve, JM Renewable, WOW, HSB, GGRS; no exact match for TJS, Solar Renewables Co, Soly, Helpinu, Conscious Energy on the first results page.
- Octopus price conflict (£5,130 vs £6,663 for 2 panels; £11,115 vs £11,845 for 12 panels + 10 kWh) unresolved on the same page.
- OVO 4-panel £4,999 and E.ON battery £3,995 (round-1 snippets) not re-checked on fetched pages.
- EDF 0% VAT end date (31 Mar 2027) is round-1 information, not seen on the EDF page.
- Whether independent installers can offer Warm Homes Loans: not found.
