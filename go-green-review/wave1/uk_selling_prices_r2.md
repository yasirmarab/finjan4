# UK domestic solar PV and battery selling prices, customer economics (Round 2, complete replacement)

Date: 16 December 2026. Replaces `uk_selling_prices.md`. Rules: BRIEF.md and ROUND2_RULES.md. Every item is tagged **verified (page opened)**, **search snippet only** or **not stated**. Raw downloads are in the session scratchpad (`raw/ukprice`). CSV with every price point: `uk_price_points_r2.csv` (73 rows).

## 0. Honest status

- **Done from primary sources (files downloaded and read with Python):** DESNZ Solar PV cost data 2025/26 (DNC and TIC workbooks, published 28 May 2026); DESNZ/MCS domestic retrofit battery statistics (28 May 2026); Ofgem price cap annex 9 (Jan-Mar 2027) and PDF; Octopus public product API (region D = Merseyside and North Wales); PVGIS API; MoneySavingExpert SEG table (15 Dec 2026).
- **Target of 80 published price points NOT met.** CSV has 73 rows, but only about 24 are distinct seller or retailer list prices (Octopus 4, EDF 4, E.ON 2, Good Energy 2, Hive 1, Costco/Fresh Solar/Engenera 5, plus 6 undated expired Costco deal tiers and 3 Octopus items read via a review site). The rest are official statistics, aggregator averages and guide ranges. Reasons: most installers' sites do not publish prices; britishgas.co.uk, sunsave.energy (apex), checkatrade, heatable, reddit, navitron and the MSE forum returned 403/404/blocked; WebFetch could not resolve several hosts; only 6 of 10 searches were used productively. **No local Liverpool/Wirral installer price page was found.** Reddit r/UKSolar, Navitron and MSE-forum quotes: **not obtained** (blocked).
- **MCS Data Dashboard:** not accessed (JavaScript application). Replaced by the official DESNZ/MCS battery workbook, which is the same MCS database.

## 1. Official data (verified, files read)

### 1.1 DESNZ Solar PV cost data, FY2025/26 (April 2025 to March 2026), published 28 May 2026
Source: https://www.gov.uk/government/statistics/solar-pv-cost-data (xlsx files `Solar_Costs_2025-26__DNC_.xlsx` and `..._TIC_.xlsx`). Next release 27 May 2027. Costs are from MCS records and include equipment, installation, connection and VAT where applicable. **Batteries are excluded.** Northern Ireland excluded. DNC = declared net capacity (about 6-12% higher cost per kW than TIC = total installed capacity; TIC is closer to the kWp used by installers).

| Size band | UK median GBP/kW (DNC) | UK median GBP/kW (TIC) | UK mean DNC | Inflation-adjusted median DNC |
|---|---|---|---|---|
| 0-4 kW | 1,780.25 | 1,595.06 | 2,008.32 | 1,276.85 |
| 4-10 kW | 1,696.97 | 1,545.89 | 1,770.43 | 1,217.12 |
| 10-50 kW | 1,262.17 | 1,203.85 | 1,344.33 | 905.27 |

Prior year (DNC): 0-4 kW median 1,884.24 and 4-10 kW 1,779.83 in 2024/25 (-5.5% and -4.7% nominal). Commentary: record 265,682 installs in analysis (+28%), almost two thirds domestic, over 85% of domestic are retrofits.

**North West (regional sheet publishes MEANS only, no regional medians):**

| Basis | 0-4 kW mean GBP/kW (installs) | 4-10 kW mean GBP/kW (installs) | 10-50 kW mean (installs) | All sizes mean (installs) |
|---|---|---|---|---|
| DNC | 2,020.70 (16,496) | 1,767.60 (5,670) | 1,346.59 (815) | 1,934.35 (22,981) |
| TIC | 1,799.83 (14,142) | 1,626.86 (7,673) | 1,247.79 (1,168) | 1,714.03 (22,983) |

North West means are close to the GB average (all-size TIC GB range across regions 1,646 to 1,899; London highest at 1,899, Wales lowest at 1,646). Domestic only, UK: 0-4 kW mean DNC 2,095.51 (107,137 installs), 4-10 kW 1,785.16 (64,487), 10-50 kW 1,414.71 (5,270).

### 1.2 MCS/DESNZ domestic retrofit battery statistics (official statistics in development), published 28 May 2026
Source: https://www.gov.uk/government/statistics/mcs-certified-domestic-battery-installation-statistics. Batteries installed in EXISTING homes, UK, registered on MCS. Cost includes equipment, installation, connection and VAT where applicable (0% VAT now). Outliers removed (under 1 kWh, over 30 kWh).

| FY | Capacity band | Installs in sample | Total kWh | Mean GBP/kWh | Median GBP/kWh |
|---|---|---|---|---|---|
| 2025/26 | 1-5.99 kWh | 16,270 | 83,560 | 1,280 | 1,300 |
| 2025/26 | 6-10.99 kWh | 14,457 | 141,650 | 870 | 890 |
| 2025/26 | 11-29.99 kWh | 12,176 | 188,540 | 670 | 630 |
| 2024/25 | 1-5.99 / 6-10.99 / 11-29.99 | 10,494 / 8,476 / 4,926 | | 1,200 / 890 / 660 | 1,080 / 910 / 590 |

Average size in the 6-10.99 band = 141,650/14,457 = 9.8 kWh, so the median retrofit of that size costs about **GBP 8,700** (estimated: 9.8 x 890). Monthly installs reached 5,774 in March 2026 (about 82% of 2026 batteries installed with solar per pv magazine, search snippet only).

Round-1 secondary figures (switchtogether) of 1,280/870/670 per kWh are the **means** in this workbook, now confirmed.

## 2. Price points (CSV, 73 rows). Normalisation and VAT basis

VAT: domestic solar and battery installs are zero-rated until 31 March 2027; EDF's page footnote says "0% VAT relief is temporary and is due to expire on 31 March 2027" (verified, https://www.edfenergy.com/node/120047). The study assumes 5% from April 2027. Many seller prices below are therefore 0% VAT and should be multiplied by 1.05 for comparison with the study's post-April-2027 prices.

### 2.1 Seller and retailer list prices (page opened)

| Seller | System | Price GBP | VAT | GBP per kWp (bundle) | Date | Note |
|---|---|---|---|---|---|---|
| Octopus | 2 panels (0.91 kWp), no battery | 6,663 / 5,130 | 0% | 7,322 / 5,637 | Apr / Nov 2026 | CONFLICT on same site; "from" price |
| Octopus | 12 panels (5.46 kWp) + 10 kWh | 11,115 / 11,845 | 0% | 2,036 / 2,169 | Apr 2026 | CONFLICT on installation-packages page |
| Octopus (via SolarBriton review) | 4 panels + 5 kWh Fox / Enphase; + Powerwall 3 13.5 kWh | 7,915 / 9,187; 12,362 | 0% | | 2026 | secondary, review site |
| EDF/Contact Solar (Liverpool page) | 5 panels no battery; 4 panels 1.92 kWp | 5,645; 5,775 | 0% | 3,008 (1.92 kWp) | Dec 2026 | "from"; footnotes inconsistent; battery from 3,995, size not stated |
| E.ON Next | 6 panels (2.91 kWp); 12 panels (5.82 kWp, inferred) | 4,995; 6,495 | not stated | 1,716; 1,116 | Dec 2026 | solar only, "from" |
| Good Energy | 10 panels; 10 panels + Powerwall 3 | 6,930; 14,320 | 0% available | | Oct 2026 | kWp not stated |
| Hive | 5.32 kWh battery retrofit | 4,290 | not stated | 806 per kWh | 18 Nov 2026 | "from" |
| Costco / Fresh Solar | 2.91 kWp + 5.76 kWh | 8,249.99 | not stated | 2,835 | Dec 2026 | fully installed, "starting at" |
| Costco / Fresh Solar | 3.96 kWp + 11.52 kWh | 9,749.99 | not stated | 2,462 | Dec 2026 | page JSON also 8,774.99 |
| Costco / Fresh Solar | 8.1 kWp (18 panels) + 5.18 kWh | 10,499.99 | not stated | 1,296 | Dec 2026 | cheapest per kWp found |
| Costco / Engenera | 3.28 kWp + "5 kW" battery; 7.38 kWp + "5 kW" battery | 9,999.99; 12,499.99 | not stated | 3,049; 1,694 | Dec 2026 | battery kWh not stated |

Costco tier prices (8 to 18 panels, 5.18 kWh Fox Evo, 6,399 to 8,399, about 200 per extra panel) come from an expired, undated hotukdeals post; treated as a floor only.

### 2.2 Aggregators, guides, anecdotes (CSV rows with type shown)
Liverpool/Merseyside MCS-derived: Sunsave 4.95 kWp = 7,870 average (1,590/kWp), with 10 kWh battery 11,870 (battery added by Sunsave at about 4,000, not MCS); ExpertSure Merseyside 4.5 kWp 7,154, with 5 kWh 10,154 (battery added). Checkatrade Wallasey average 9,565 (7,329 to 12,545) and battery average 4,753 (3,538 to 6,447): **search snippet only**. BestBuilders Liverpool anecdote: 12 panels + 5 kWh at 8,500: **search snippet only**. MSE spot-checks (page opened, updated 7 Dec 2026): six panels + 5-6 kWh battery 6,000 to 7,000; separate battery 5 kWh about 2,800, 10 kWh about 4,000. OVO guide ranges (page opened): 4 kWp + 5 kWh 9,000-11,500; 4 kWp + 9.5 kWh 10,500-13,000; 5 kWp + 9.5 kWh 11,500-14,000; 6 kWp + 10 kWh 13,000-16,000; solar only 4/5/6 kWp 6-8k/7-9k/8-10k. These are marketing ranges, not quotes. Lead-generation sites flagged in the CSV (ExpertSure, EcoExperts, Solar4Good).

### 2.3 Spread observed (bundles with a battery, 0% VAT, 2026)
GBP per kWp of bundle ranges from about 1,300 (Costco 8.1 kWp + 5.18 kWh) through 1,700 (Costco 7.38 kWp) and 2,040-2,170 (Octopus 5.46 kWp + 10 kWh) to 2,500+ (OVO guide, small systems). Small systems cost far more per kWp. Cheapest published installed bundle found: Costco/Fresh Solar.

## 3. Median and IQR matched to the study's products

With 24 seller prices and few near the study sizes, a statistical median/IQR is NOT robust. Below are the matched comparables (n is shown) and an official-data cross-check. Study prices ex-VAT = price / 1.05.

| Study product | Study incl 5% VAT (ex VAT) | Comparable priced points (0% VAT, GBP) | n | Median (IQR) of comparables | Study vs median (VAT-equalised) | Study's earlier market median |
|---|---|---|---|---|---|---|
| Compact 4.4 kWp + 5 kWh | 9,450 (9,000) | OVO 4kWp+5kWh mid 10,250; ExpertSure Merseyside 4.5kWp+5kWh 10,154 (derived); Costco 3.28kWp+5 10,000; Costco 3.96kWp+11.5kWh 9,750 | 4 | 10,080 (9,940 to 10,180) | study 9,000 vs 10,080: **-11%** | 9,885 |
| Home 5 7.04 kWp + 5 kWh | 11,340 (10,800) | Costco 8.1kWp+5.18kWh 10,500; Octopus 5.46kWp+10kWh 11,480 (mean of two); Costco 7.38kWp+"5kW" 12,500 | 3 | 11,480 (10,990 to 12,000) | 10,800 vs 11,480: **-6%** | 12,565 |
| Home 6 8.8 kWp + 10 kWh | 14,385 (13,700) | OVO 6kWp+10kWh mid 14,500; Sunsave/MCS 6.75kWp+10kWh 14,732 (estimated battery) | 2 | 14,616 | 13,700 vs 14,616: **-6%** | 16,513 |
| Home 8 11.44 kWp + 10 kWh | 16,800 (16,000) | **no priced comparable found** | 0 | not stated | cannot test | 17,950 |
| Retrofit 10 kWh | 5,500 (5,238) | OFFICIAL MCS median 890/kWh x 9.8 = about 8,700; iHeat 8-10 kWh 6,000-8,000; EcoFlow 10 kWh 4,500-6,800 (maker); MSE spot-check 4,000; Hive 5.32 kWh 4,290 (806/kWh => about 8,000 for 10) | 5 | 6,800 (4,500 to 8,000) | official median 8,700: study is **-40%** | not stated |

Cross-check from official medians (estimated, method: study kWp x DESNZ TIC median GBP/kW for solar only, plus an installed battery add-on of 2,500-3,500 for 5 kWh and 4,000-5,500 for 10 kWh from OVO/MSE bundle guidance; official medians include every install in a band, so expensive jobs lift them):

| Product | Solar-only at DESNZ TIC median | + battery add-on | Implied market 0% VAT | Study ex VAT | Gap |
|---|---|---|---|---|---|
| Compact 4.4 kWp | 4.4 x 1,545.89 = 6,802 | 2,500-3,500 | 9,300-10,300 | 9,000 | -3% to -13% |
| Home 5 7.04 kWp | 10,883 | 2,500-3,500 | 13,400-14,400 | 10,800 | -19% to -25% |
| Home 6 8.8 kWp | 13,604 | 4,000-5,500 | 17,600-19,100 | 13,700 | -22% to -28% |
| Home 8 11.44 kWp | 11.44 x 1,203.85 = 13,772 (10-50 kW band) | 4,000-5,500 | 17,800-19,300 | 16,000 | -10% to -17% |

Reading: the study's Home 5 and Home 6 prices (GBP 1,534 and 1,557 per kWp ex VAT **including** a battery) are at or below the official median for solar alone (1,546 TIC / 1,697 DNC). They are only plausible if the study's cost base and volume discounts (Costco-like pricing) are real; they sit at the low end of the market, not the middle. The study's earlier "market medians" (9,885/12,565/16,513/17,950) are 3-24% above the study's own prices, consistent with that.

## 4. Customer economics

### 4.1 Ofgem price cap 1 Jan to 31 Mar 2027 (verified, Annex 9 xlsx and Ofgem pages)
Sources: https://www.ofgem.gov.uk/your-energy-supply/your-energy-bill/energy-price-cap-unit-rates-and-standing-charges ; annex https://www.ofgem.gov.uk/sites/default/files/2026-11/annex-9-levelisation-allowance-methodology-and-levelised-cap-levels.xlsx ; levels PDF 2026-11. Liverpool and Wirral are in the **"Merseyside and Northern Wales"** region (postcode lookup JSON lists CH and L prefixes; operator SP Energy Networks), NOT "North Western England".

| Item (electricity, single-rate, Direct Debit/"Other") | Merseyside and N Wales | GB average |
|---|---|---|
| Standing charge (annual, nil kWh) | GBP 246.72 = **67.59 p/day** | GBP 199.90 = 54.77 p/day (Ofgem page) |
| Annual cost at 2,500 kWh | GBP 1,107.64 | GBP 1,017.16 |
| **Unit rate** (calculated: (1,107.64 - 246.72)/2,500) | **34.44 p/kWh** | 32.69 p/kWh (matches Ofgem page) |
| Previous period (Oct-Dec 2026) GB average | 26.32 p/kWh, 54.83 p/day | |

Cap level rose 26% to GBP 2,166 (GB dual fuel). **VAT conflict:** Annex 9 states 0% VAT on electricity from October 2026 to March 2027; Ofgem's explainer page says "no VAT on electricity from 1 October 2026 to 30 June 2027" (as shown on the page). If VAT returns at 5% the Merseyside unit rate would be about 36.2 p (estimated, 34.44 x 1.05). The study's 31p is therefore **below** the current cap-based rate (34.4p) and well below the likely rate once VAT returns; but cap rates can also fall in later quarters.

### 4.2 SEG export rates (MoneySavingExpert table, "correct as at 15 December 2026", page opened)
https://www.moneysavingexpert.com/utilities/best-solar-rates-seg-tariffs

| Group | Supplier / tariff | p/kWh | Condition |
|---|---|---|---|
| Installer-linked, must buy install AND supply | Good Energy Solar Savings Exclusive | 25 (12 months, then 15) | solar+battery installed by Good Energy |
| | OVO SEG Install Exclusive | 20 | |
| | So Energy So Bright | 20 | |
| | EDF Export Exclusive 12m v3 | 18 | battery OR panels by EDF |
| | E.ON Next Export Premium v3 | 17.5 (21 for installs Oct 2024-Nov 2025) | |
| | Scottish Power SmartGen Premium Plus | 15 | |
| Must be supply customer | EDF Export 12m (fixed) | 13 | |
| | E.ON Next Export Exclusive v3 | 13 | also available if E.ON installed |
| | Ecotricity, Good Energy Solar Savings, British Gas Export Premium, Octopus Outgoing, OVO Beyond Exclusive, Scottish Power SmartGen Premium | 12 each | |
| | Utility Warehouse bundle / standard | 8 / 2 | |
| | EDF Export Variable Value | 5.6 | |
| Open to all (standalone) | E.ON Next Export 6; Scottish Power SmartGen 6; So Export Flex 4.5; Octopus SEG 4.1; Good Energy 4; OVO 4; British Gas 3; Voltx 3.02; Ruby 3; Utilita 3; EDF Export Variable 2 | 2 to 6 | none |

MSE note: linked tariffs can pay up to three times standalone. For a new installer with no supply arm, customers get 2-6 p unless they switch supplier to one paying 12-13 p. Octopus API confirms Outgoing Octopus 12.0 p (variable, from 1 Mar 2026), Octopus Outgoing SEG fixed 12M 4.1 p (new 21 Oct 2026, GBP 100 exit fee), Prime Outgoing 12M fixed 9 p base (higher 4-7pm) and Agile Outgoing 15.88 p current average rate. The study's 12p export is the supplier-linked rate, not the open-market rate.

### 4.3 Octopus tariffs for Merseyside (region D, API https://api.octopus.energy/v1/products/ , read 16 Dec 2026, direct debit, p/kWh, standing charge 66.74 p/day unless stated)
Rates shown are the **current Oct-Dec 2026** levels; Octopus variable tariffs reset around 1 January and will rise towards the Jan-Mar cap.

| Tariff (product code) | Import rates | Export |
|---|---|---|
| Octopus Flux import (FLUX-IMPORT-23-02-14), solar+battery owners | day 28.05; night 02:00-05:00 **16.94**; peak 16:00-19:00 **39.16** | Flux export: day 11.64; night 4.94; peak **31.75** |
| Intelligent Octopus Flux import | 25.40 flat; peak 16-19 31.75 | |
| Octopus Go (GO-VAR-22-10-14), EV tariff | day 35.75; **00:30-05:30 9.40** | |
| Intelligent Octopus Go (IOG-SMB-VAR-26-11-04, from 5 Nov 2026) | day 36.31; night 23:30-05:30 **9.90**; SC 67.01 | |
| IOG Max (26-10-29) | day 40.72; night 6.50 | |
| Cosy Octopus (COSY-22-12-08), heat pump | cheap 04-07, 13-16, 22-24 **14.79**; standard 30.17; peak 16-19 45.25 | |
| Flexible Octopus (VAR-22-11-01) | 27.86 flat; SC 67.27 | |
| Go 12M fixed (new 12 Dec 2026) | day 40.56; SC 67.01 | |

Eligibility not tested: Flux is described as for solar and battery owners; Go/IOG are EV-oriented; Cosy is a heat-pump tariff. A 10 kWh battery on Intelligent Go (night 9.9 p vs day 36.3 p, 90% round trip) arbitrages about 25 p per kWh; at 7 kWh a day that is about **GBP 647 per year** (estimated: 7 x 365 x (36.31 - 9.9/0.9)/100); Octopus Go gives the same (GBP 647). On Flux, shifting 3.3 kWh per day from night (16.94 p / 0.9) to peak (39.16 p) gives about GBP 735 a year (estimated).

### 4.4 PVGIS yield, Liverpool (53.41N, -2.98E, PVGIS-SARAH3, 14% system loss, 1 kWp, API v5.3)

| Orientation | kWh/kWp/year | Plane irradiation kWh/m2 |
|---|---|---|
| South, 20 degrees | 923.8 | 1,143.7 |
| South, 30 degrees | 956.7 | 1,179.7 |
| **South, 35 degrees** | **965.0** | 1,188.4 |
| South, 40 degrees | 968.0 | 1,190.8 |
| South-east/south-west (azimuth +/-45), 35 degrees | 899.6 | 1,112.2 |
| East only, 35 degrees | 749.3 | 940.6 |
| West only, 35 degrees | 766.2 | 963.1 |
| East-west split (average of E and W, estimated) | **757.8** | |

The study's 850 kWh/kWp is **12% below** PVGIS south 35 degrees and 12% above an east-west split; it is a reasonable all-roofs average (OVO uses 850 too). Unshaded south roofs on Merseyside would yield about 965; PVGIS has no shading allowance, MCS-style estimates normally include shading.

### 4.5 Recomputed customer payback (estimated)
Method: annual generation G = kWp x yield. Self-consumed S = min(share x G, 0.9 x household use D); share assumed 60% with 5 kWh battery and 72% with 10 kWh (**assumptions**; solar-battery sources in the research quote 65% and 70-80%); exported = G - S. Annual benefit = S x import price + exported x export price. Simple payback = study price (incl 5% VAT) / benefit. No tariff escalation, degradation, inverter replacement or battery arbitrage. D = household use 2,500 kWh (Ofgem benchmark) or 4,000 kWh (larger home). The study's own self-consumption share is not stated in the material I received.

Simple payback in years (study prices: Compact 9,450; Home 5 11,340; Home 6 14,385; Home 8 16,800):

| Yield, D, import, export | Compact 4.4 kWp | Home 5 7.04 | Home 6 8.8 | Home 8 11.44 |
|---|---|---|---|---|
| 850, D=2,500, 31p, 12p (study inputs) | 10.8 | 9.9 | 10.9 | 10.5 |
| 850, D=2,500, 34.44p, 12p (cap, linked SEG) | 9.9 | 9.3 | 10.3 | 10.0 |
| 850, D=2,500, 34.44p, 4.1p (cap, open-market SEG) | 11.3 | 12.2 | 14.5 | 15.5 |
| 850, D=2,500, 36.16p, 12p (VAT returns) | 9.5 | 9.0 | 10.0 | 9.8 |
| 965, D=2,500, 34.44p, 12p (south roof) | 9.3 | 8.6 | 9.4 | 9.2 |
| 850, D=4,000, 31p, 12p | 10.8 | 8.1 | 9.1 | 9.1 |
| 850, D=4,000, 34.44p, 12p | 9.9 | 7.4 | 8.4 | 8.5 |
| 850, D=4,000, 34.44p, 4.1p | 11.3 | 8.5 | 10.3 | 11.3 |
| 965, D=4,000, 34.44p, 12p | 8.7 | 7.0 | 7.9 | 7.9 |

East-west at 758 kWh/kWp and D=2,500 would lengthen each by roughly 10-15% (Compact about 11 to 14 years at 31p/12p/4.1p). Annual benefits in the central case (850, 2,500, 34.44p, 12p): Compact GBP 952, Home 5 GBP 1,223, Home 6 GBP 1,402, Home 8 GBP 1,672.

Battery retrofit 10 kWh at the study's 5,500: arbitrage on Intelligent Go/Go about GBP 647 a year gives about **8.5 years** (estimated), at the official median 8,700 about **13.4 years**; with solar owners also keeping about 1,000-1,500 kWh of otherwise exported solar worth (34.44 - 12) = 22 p, adding GBP 220-340. Intelligent Go/Go need an eligible EV or smart meter conditions (not tested).

Takeaways: (a) at 31p/12p the study's 10.1-12.5 year range reproduces within 9-11 years under a 2,500 kWh household; larger systems (Home 6, Home 8) do not pay back faster because self-consumption is capped by household demand; (b) payback hinges on export: with open-market SEG (4.1p) payback lengthens 1-5 years on the larger systems (to 14.5-15.5 years); (c) the cap-based import rate is higher than 31p, which shortens payback by about 0.5-1 year.

## Key findings that change the study

1. **Retrofit battery price is far below the official median.** MCS/DESNZ 2025/26 median for 6-10.99 kWh retrofits is GBP 890/kWh (about 8,700 for a 9.8 kWh unit, mean 870), vs the study's 10 kWh at 5,500 (550/kWh, 40% below). Only low-end guide ranges (MSE 4,000; EcoFlow 4,500-6,800) support 5,500. Source: https://www.gov.uk/government/statistics/mcs-certified-domestic-battery-installation-statistics (workbook read).
2. **Study bundle prices are at or below official solar-only medians.** Home 5 and Home 6 including batteries equal about GBP 1,534-1,557 per kWp ex VAT, against DESNZ 2025/26 solar-only medians of 1,546 (TIC) and 1,697 (DNC) for 4-10 kW. Cross-check implies market prices 19-28% above the study for Home 5/Home 6. Only Costco/Fresh Solar (8.1 kWp + 5.18 kWh GBP 10,499.99, about 1,296/kWp) undercuts the study. Source: DESNZ xlsx above; https://www.costco.co.uk/c/Fresh-Solar-81kW-Solar-PV-System-18-Panels-with-518kW-Fox-Battery-Fully-Installed/p/566275 .
3. **Liverpool is Ofgem region "Merseyside and Northern Wales" with a higher standing charge and unit rate than the study's 31p.** Jan-Mar 2027 cap: 34.44 p/kWh and 67.59 p/day (0% VAT on electricity per Annex 9; possibly 5% later, about 36.2 p). Source: Ofgem Annex 9 xlsx and unit-rate page.
4. **The 12p export rate is only available to supply customers; open-market SEG is 2-6p.** MSE table 15 Dec 2026: 12-13p needs the customer to switch supply; standalone tariffs pay 4-6p. A new installer cannot give its customers 12p. At 4.1p the larger systems pay back in 14.5-15.5 years. Source: https://www.moneysavingexpert.com/utilities/best-solar-rates-seg-tariffs .
5. **Large competitors publish prices and are falling:** Octopus 2-panel entry price fell from 6,663 to 5,130 (Nov 2026), EDF (via Contact Solar, Lancashire) advertises from 5,645 on its Liverpool page, E.ON from 4,995 for 6 panels; DESNZ solar medians fell 5-9% nominal in a year; zero VAT ends 31 March 2027, so the study's Oct 2027 prices face a customer-visible 5% step. Sources: https://octopus.energy/homesolar/installation-packages/ ; https://www.edfenergy.com/node/120047 ; https://www.eonnext.com/solar-panels .
6. **PVGIS south 35 degrees gives 965 kWh/kWp for Liverpool**, 12% above the study's 850; east-west roofs about 758. 850 is a fair average but mixes roofs; the study should model by orientation. Source: PVGIS API v5.3 query (parameters above).

## Gaps / not found
- No Liverpool/Wirral installer price pages; no Home 8-sized (11.4 kWp + 10 kWh) priced comparable; Reddit r/UKSolar, Navitron, MSE forum quotes not retrievable (403/blocked); British Gas, Sunsave, Checkatrade, Heatable pages not fetched (403/404 or snippet only); Which? SEG table not extracted.
- MCS Data Dashboard not accessible (JS). DESNZ publishes no regional medians, only means.
- Self-consumption shares and household consumption are my assumptions, not sourced to a metered study; the study's own assumption is unknown.
- VAT end-date for electricity: Annex 9 (31 Mar 2027) conflicts with the Ofgem page (30 Jun 2027); not resolved.
- Octopus rates are current Q4 2026 values, not Jan 2027; tariff eligibility (Flux, Go, IOG) not verified.
- Conflicting Octopus headline prices (6,663 vs 5,130; 11,115 vs 11,845) not resolved; Costco prices' VAT basis not stated.
