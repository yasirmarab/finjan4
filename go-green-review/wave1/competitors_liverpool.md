# Competitor census – domestic solar PV / battery installers, City of Liverpool (L1–L38)

Wave 1 · prepared 16 Dec 2026 · companion data file: `competitors_liverpool.csv` (57 rows)
Scope: local independents, regional firms, electricians and roofers that do solar and are based in, or say they serve, Liverpool. National suppliers (Octopus, British Gas, EDF, E.ON, OVO, Sunsave, Project Solar, Effective Home, Heatable, Spirit) are left out because another agent covers them.

---

## 1. Method, and a serious limit on it

**What was planned:** search the MCS installer register, Checkatrade, TrustATrader, Which? Trusted Traders, Rated People, MyBuilder, Yell, Renewable Energy Hub, ENF and Companies House. Then open each company's own site to check accreditation, prices, brands and warranties.

**What could actually be done:**
- **Pages could not be opened.** In this session the network blocked every page fetch: mcscertified.com, find-and-update.company-information.service.gov.uk, trustedtraders.which.co.uk, trustatrader.com, renewableenergyhub.co.uk, propertoasty.com and the Checkatrade mirror all failed with "host not allowed". **No company page, MCS register entry or Companies House record could be opened directly.**
- **Search ran out.** The web-search tool worked for about 20 queries. Then the search budget shared by all agents in this turn (200 calls) ran out.
- **So every data point here comes from search-engine result snippets.** These are directory listings and short extracts of company pages, as summarised by the search tool. Each CSV row has `verification_level = "search-engine snippet only (page fetch blocked)"`.
- **MCS status uses three levels:**
  - "listed on MCS-derived directory": propertoasty, solarable and findcertifiedinstallers, which say they reproduce the MCS register and quote certificate numbers.
  - "claimed only": the company's own site or a directory says so.
  - "not stated".
  - **No firm could be confirmed on the official MCS register.**
- **Two things need the session's network settings changed before they can be done:**
  - Companies House checks (incorporation date, accounts type, status)
  - Price pages
  The hosts to allow are mcscertified.com, find-and-update.company-information.service.gov.uk, trustedtraders.which.co.uk, trustatrader.com, checkatrade.com, renewableenergyhub.co.uk and propertoasty.com.
- Privacy rule followed: every query used generic terms only, such as "solar panel installers Liverpool". No project details were used.

All sources were accessed on 16 Dec 2026.

---

## 2. Counts

| Measure | Count | Note |
|---|---|---|
| Distinct companies recorded | **57** | 1 row per company in the CSV |
| Based inside L1–L38 (address seen in a source) | **16** | ACC, Conscious Energy, Generating Energy, Northern Solar (conflict: L6 vs St Helens), Everything Energy (L20), KECO (L3), Elevated Energy (L1), Delta Electrical & Solar PV (L9), Genergy (L1), Energizing Lives (L31), Fairway Energy (L33), 7 Electrical (L18), Liberty Group (L33), Heatio (L3), Links Energy (L21), "Solar Installer" (Checkatrade) |
| Regional firms that explicitly market to Liverpool (St Helens, Wirral, Cheshire, Bury, Chorley, Preston, Flintshire, etc.) | ~22 | E-Verve, Gen-Green, Integral Solar, Peak Solar, Applegarth, Electrifyd, Greentech, Install Solar Panels Ltd, Ecolive, etc. |
| Directory-only names with unknown base | ~19 | Need the blocked hosts to resolve |
| **With an MCS certificate number** (from an MCS-derived directory) | **10** | ACC NAP-31382; Conscious NAP-31827; Generating Energy NAP-74298; Northern Solar NIC-4132; Everything Energy NIC-602222; KECO NAP-75996; A.C. Electrics NAP-50465; Solar Power Provider UK NAP-16297; Spectra Solar NAP-66549; Ecolive NAP-69465 |
| Listed on an MCS-derived directory without a number | 3 | Elevated Energy, Delta Electrical & Solar PV, Woodhouse Plumbing |
| MCS claimed only | 13 | |
| Checked on the official MCS register | **0** | Blocked |
| Companies House record checked directly | **0** | Two company numbers were seen in secondary sources (Generating Energy 14969031; Gen-Green 14299966) |
| **Firms with published prices** | **0 found** | See section 3 |
| Firms with a usable review rating | 7 | See section 4 |

Other estimates of the market's size, for comparison (the numbers in these sources do not agree):
- solarinstallerlist.com: "155 solar installers serving Liverpool, 115 MCS-certified".
- findcertifiedinstallers.co.uk: "268 MCS certified solar PV installers within 30 miles of Liverpool".
- Solarable: "24 MCS-certified installers covering L4" (its intro text says 23).
- Rated People: "243 solar panel installation specialists in Merseyside".
- Checkatrade: only 4–9 solar firms in its Liverpool categories (4 solar installation, 9 solar PV, 5–6 battery storage).

Sources: https://solarinstallerlist.com/solar-installers/uk/liverpool ; https://findcertifiedinstallers.co.uk/solar-pv/liverpool/ ; https://solarable.org/solar-installers/postcode/l4 ; https://elb-proxy.ratedpeople.com/local-solar-panel-installation/merseyside ; https://www.checkatrade.com/Search/Solar-Panel-Installation/in/Liverpool

**Point for the study:** the study assumed "~15 local installers". That figure only roughly matches the core of firms with an L-postcode base (16 found). The firms actually competing for a Liverpool homeowner number 100+ MCS firms that cover L postcodes, before counting the national suppliers.

---

## 3. Price table (published prices, normalised)

**No Liverpool or regional installer was found with a published £ price for a specific system size.** This could not be checked on the companies' own sites, because those sites could not be opened. The only price data found was this:

| Source | What it is | Size | Price | VAT | £/kWp (estimated) | Date | URL |
|---|---|---|---|---|---|---|---|
| Checkatrade, "Solar Panel Installation in Liverpool" | Checkatrade's own cost guide range, not a firm's price | not stated | £7,329 – £12,545 | not stated | n/a | page live 16 Dec 2026 | https://www.checkatrade.com/Search/Solar-Panel-Installation/in/Liverpool |
| Checkatrade, "Solar Battery Storage in Liverpool" | Cost guide range for batteries | not stated | £3,538 – £6,447 | not stated | n/a | 16 Dec 2026 | https://www.checkatrade.com/Search/Solar-Battery-Storage/in/Liverpool |
| Sunsave Liverpool guide, quoting MCS data | Average installed cost in Liverpool (Sunsave is a national competitor) | 4.5 kWp, PV only | £7,154 | not stated (domestic PV is 0% VAT until 31 Mar 2027) | ≈ £1,590/kWp (estimated: 7,154 ÷ 4.5) | 2026 page | https://www.sunsave.energy/solar-panels-advice/cities-and-regions/liverpool |
| Electrifyd customer review (Checkatrade) | System spec only, **no price** | 16 panels + 6 kW inverter + 5.18 kWh battery (Liverpool home) | not stated | – | – | not stated | https://www.checkatrade.com/trades/electrifyd/reviews |

**Comparing these with the study (estimated):**
- Using the MCS-derived Liverpool average of about £1,590/kWp for PV only, Home Compact's PV part (4.4 kWp) would cost about £7,000 without a battery.
- The study's Home Compact price is £9,450 including a 5 kWh battery. The Checkatrade battery range is £3.5k–£6.4k.
- So the study's price falls at or below the low end of (PV average + battery range). The study is not overpriced on these indicators.
- These indicators are coarse, and the VAT basis of the Checkatrade figures is not stated.

The earlier research found "7 local firms publishing prices". **This could not be reproduced.** Re-run section 3 once the hosts in section 1 are allowed.

---

## 4. What the data shows

- **Typical system size:** the one real Liverpool spec seen was 16 panels, a 6 kW inverter and a 5.18 kWh battery (Electrifyd review). The 5.18 kWh figure matches a common single-module LFP battery size. This is the same shape as the study's "Home 5/Home 6" products.
- **Brands:** **none captured.** No brand data came through in the snippets.
- **Warranties:** none captured.
- **Finance:** none captured.
- **Review depth is very thin.** The highest-rated local and regional firms have very few platform reviews:
  - E-Verve: TrustATrader 4.89 from 6 reviews
  - Heatio: TrustATrader 5.0 from 6
  - UPS Solar: Which? 5.0 from 10, endorsed since May 2024
  - Rawson Evpower: Checkatrade, 11 reviews
  - Quanta Energy: Google 5.0 from 13
  - Genergy: Google 4.9 from 42, but the listing showed as closed
  - Checkatrade's own Merseyside solar PV average is "10/10 from a sample of 42 reviews".
  - By contrast, national firms have thousands of reviews (e.g. Project Solar, 7,000+ Trustpilot reviews per construction.co.uk, July 2026).
  - **Implication (analyst view):** in Liverpool, a new entrant that collects 30–50 genuine reviews would quickly have more reviews than almost every local competitor. But it still could not match the national suppliers' social proof.
- **Many firms do more than solar.** A large share of the local firms are multi-trade:
  - Heat pumps: ACC, Conscious, KECO, Heatio
  - EV chargers: Rawson Evpower, Genergy, Applegarth
  - General electrical: Delta, TB Electrics, G M Electrical, A.C. Electrics, 7 Electrical
  - Roofing: Furber Roofing, and "Conscious Roofing" on Checkatrade
  - Plumbing: Woodhouse Plumbing

  Pure solar specialists are a minority.
- **Certification bodies:** of the 10 MCS numbers, 8 are NAP- prefixed (NAPIT) and 2 are NIC- prefixed (NICEIC). Inferred from the prefix (estimated).
  - Low numbers (NIC-4132 Northern Solar, NAP-16297 Solar Power Provider UK) suggest older certifications.
  - High numbers (NAP-74298 Generating Energy, NAP-75996 KECO) suggest recent entrants.
- **Churn and new entrants** (indicators only, since Companies House was blocked):
  - Generating Energy Ltd: incorporated 29 Jun 2023, according to solarable.
  - Gen-Green Ltd: company no. 14299966, which implies about 2022 (estimated from the number). Yet it claims "847 Liverpool installs since 2015", so there may be a predecessor company. This is unverified.
  - Genergy: the Google listing shows as **closed** despite 4.9/42 reviews.
  - Checkatrade "Solar Installer" (Liverpool): one review only (0/10, Nov 2022) and nothing since. Looks dormant.
  - construction.co.uk (July 2026) notes that one installer on its national shortlist "ceased trading at the end of June 2026".
  - **Count:** 4 of 16 L-based firms (25%) show a recent-entry or exit signal. This is a small sample and unverified.
- **Lead-generation and template sites:** these sites look like lead-gen or templated city pages rather than local installers. Treat their "Liverpool installer" claims with caution:
  - Alliant Energy ("solar-panel-quotes-north-west")
  - Clever Energy Boilers (claims "L1–L40")
  - Cozy Home Solutions (Oxford-based, excluded)
  - solarpanels-uk.co.uk (excluded)
  - CRG Direct
  - Solar Maintenance Solutions
  - Smarter Energy UK

---

## 5. The 10 strongest local and regional competitors (provisional)

Ranked on the evidence available: MCS listing, visibility across several directories, Liverpool-specific marketing, reviews and scale claims. **This ranking is provisional because nothing could be checked on the firms' own sites or registers.**

| # | Company | Why it is strong | Source |
|---|---|---|---|
| 1 | **E-Verve Energy Ltd** (St Helens WA9) | Appears in Which? Trusted Traders, TrustATrader (4.89/6) and Checkatrade. Dedicated Liverpool page naming Allerton, Woolton, Childwall and Mossley Hill. Self-described NW award winner (2024). Solar + battery + EV. | https://e-verveenergy.co.uk/locations/solar-panels-liverpool/ ; https://trustedtraders.which.co.uk/businesses/e-verve-energy-ltd/ |
| 2 | **Gen-Green Ltd (Generation Green)** | Claims 847 Liverpool installs and 3–4 installs a week in South Liverpool (Allerton, Woolton, Garston). If true, that is about 150–200 a year in the study's target area, more than 4× the study's year-2 forecast. These are marketing claims and unverified. | https://gen-green.co.uk/solar-panels-liverpool/ |
| 3 | **Everything Energy Renewables Ltd** (Bootle L20) | MCS NIC-602222. Claims NICEIC. Solar + battery. Local base. Covers Liverpool, Merseyside and North Wales. | https://www.everything-energy.co.uk/solar-installers-liverpool.html |
| 4 | **Conscious Energy Ltd** (Allerton L18) | MCS NAP-31827. Solar, battery and heat pumps. Based in the affluent South Liverpool area the study targets. Named in Sunsave's Liverpool top list. | https://www.propertoasty.com/solar-panels/pc-l12 ; https://www.sunsave.energy/solar-panels-advice/cities-and-regions/liverpool |
| 5 | **Northern Solar Ltd** (L6 / St Helens – conflict) | Long-standing NIC-4132 certificate (a low number). Covers Liverpool, Wirral, St Helens and Warrington. | https://surge-website.pages.dev/solar-installers/northern-solar |
| 6 | **ACC Renewable Energy Ltd** (L9/L4) | MCS NAP-31382. Solar, battery and ASHP. Listed in many directories. | https://www.propertoasty.com/solar-panel-installers/pc-l16 |
| 7 | **KECO Energy Ltd** (L3) | MCS NAP-75996 (a recent certification). Full stack: PV, battery and ASHP. | https://www.propertoasty.com/solar-panels/la-liverpool |
| 8 | **Generating Energy Ltd** (L1) | MCS NAP-74298. Claims 33 L-districts. Young company (2023), the same profile as the planned entrant. | https://solarable.org/solar-installers/generating-energy-ltd |
| 9 | **UPS Solar Ltd** (Merseyside) | Which? Trusted Trader since May 2024, 5.0 from 10 reviews. Solar + battery. | https://trustedtraders.which.co.uk/renewable-energy-in-merseyside/ |
| 10 | **Integral Solar** (St Helens) / **Peak Solar & Electrical** (St Helens) (tie) | Regional MCS-claimed firms with Liverpool landing pages. St Helens appears to be a regional hub for installers. | https://integralsolar.co.uk/solar-panels-liverpool |

Also worth watching: Applegarth Engineering (Wirral, MCS claimed, PV + battery + EV), Rawson Evpower (Checkatrade, 11 reviews), Heatio (L3), and Links Energy (Litherland).

---

## 6. Key findings that change the study

1. **The competitor count is understated by roughly 7–10×.** The study assumed "~15 local installers". Directory counts put 115 MCS-certified installers serving Liverpool (solarinstallerlist.com) and 268 MCS solar firms within 30 miles (findcertifiedinstallers.co.uk). This census found 57 named firms, 16 of them with an L-postcode base, using only ~20 searches. The study's share assumptions (34 installs in year 1, about 2.6% of the claimed ~1,300 owner-paid retrofits) face more competitors than assumed. Sources: https://solarinstallerlist.com/solar-installers/uk/liverpool ; https://findcertifiedinstallers.co.uk/solar-pv/liverpool/
2. **At least one regional rival claims more volume in South Liverpool than the whole study plans.** Gen-Green claims 3–4 installs a week in Allerton, Woolton and Garston, and 847 Liverpool installs. This is unverified marketing, but even half of it beats the study's 53–59 installs a year. Source: https://gen-green.co.uk/solar-panels-liverpool/
3. **Local competitors have few reviews.** The leading local and regional firms have 6–13 platform reviews each (E-Verve 4.89/6, Heatio 5.0/6, UPS Solar 5.0/10, Quanta 5.0/13). Building 30+ reviews is achievable and would stand out locally, and the study's £1,000/£800 acquisition cost should fund a review-first strategy. Sources: TrustATrader and Which? URLs in the CSV.
4. **The study's prices look competitive, not premium, against the few benchmarks found.** MCS-derived Liverpool PV-only average: £7,154 for 4.5 kWp (≈£1,590/kWp, estimated). Checkatrade battery range in Liverpool: £3,538–£6,447. Against these, Home Compact at £9,450 (with 5 kWh) sits at or below PV average + battery low end. Margins, not price, are the risk. Sources: https://www.sunsave.energy/solar-panels-advice/cities-and-regions/liverpool ; https://www.checkatrade.com/Search/Solar-Battery-Storage/in/Liverpool
5. **There is visible churn and many young firms.** Signals:
   - Generating Energy, incorporated 2023
   - Gen-Green's 2022-era company number (estimated)
   - Genergy's Google listing shows closed
   - a dormant Checkatrade "Solar Installer"
   - a national shortlisted installer that ceased trading in June 2026 (construction.co.uk)

   The study should model customer distrust of new installers. This means insurance-backed warranties and RECC/HIES membership as must-haves, and it raises the risk of the study's 34 installs in year 1. Sources: https://solarable.org/solar-installers/generating-energy-ltd ; https://www.bark.com/en/gb/company/genergy-/N2ALE/ ; https://www.construction.co.uk/construction-news/332391/best-solar-panel-installers-in-2026
6. **Most local rivals sell several technologies (PV + battery + heat pump + EV charger).** A solar + battery-only entrant has a narrower basket per customer than ACC, Conscious, KECO, E-Verve and Applegarth. The study should consider at least EV chargers as an upsell. Sources: propertoasty and surgepv URLs in the CSV.

## 7. Gaps / not found

- **No firm was checked on the MCS register, Companies House, RECC/HIES or TrustMark.** These hosts were blocked in this session. Every "MCS" field is either "listed on MCS-derived directory" or "claimed".
- **Not found for any firm:** published system prices with kWp/kWh, brands of panels, inverters and batteries, warranty terms, finance offers, employee counts, accounts category.
- Base town is unknown for ~19 directory-only names, e.g. Power Volt Energy, ASK Renewable Solutions, Sirius Solar, Greener Energy Northwest, GGRS Energie, TJS Solar, HSB Renewable Energy, Quanta Energy.
- Checkatrade scores for most listed firms were not captured.
- MyBuilder, Rated People profiles, Yell and Trustpilot were not searched (search budget ran out).
- Northern Solar's base is in conflict: L6 5DR (propertoasty) vs St Helens (Renewable Energy Hub snippet). Both are reported.
- ACC Renewable Energy has two addresses: L9 7AT (MCS-derived directory) and L4 9RB (profile). Both are reported.
- **To finish this census:** allow the hosts listed in section 1. Then, for each CSV row, check the MCS register and Companies House, and look for price pages.
