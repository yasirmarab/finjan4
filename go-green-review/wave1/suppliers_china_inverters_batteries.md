# China hybrid inverter and LFP home battery suppliers: prices, UK compliance and benchmarks

Wave 1, procurement review. Prepared 16 Dec 2026. Companion CSV: `suppliers_china_inverters_batteries.csv` (50 rows).

## 0. Limits of this research session (read first)
- **Direct page fetching was blocked** for every host tried: ena-eng.org (ENA Type Test Register), mcscertified.com (MCS Product Directory), alibaba.com, pv-magazine, infolink-group.com, list.solar, solarbytes.info. All figures below come from **search-engine summaries of the cited pages**. I did not open the pages, so check each figure against its page before it goes into the financial model.
- **The shared web-search budget ran out** after about 20 searches in this task, because all parallel agents draw on one limit. So:
  - Only about 12 of the 50 suppliers have any verified data (UK price, ENA evidence or a cyber/reliability item).
  - The other rows give identity, home city and product family from analyst knowledge, each marked "(analyst knowledge)" or "not verified". **The study cannot use these rows for prices or compliance claims.**
- **The target of 45 suppliers is met as a list (50 rows), not as verified data.** A follow-up run is needed with ena-eng.org, mcscertified.com and alibaba.com allowed in the session network settings.
- No supplier was contacted, no quote was requested, and no search contained project details.

## 1. Market benchmarks (Q4 2026)

| Benchmark | Value | Date | Basis | Source |
|---|---|---|---|---|
| InfoLink ESS LFP cell, 280 Ah and 314 Ah | RMB 0.340/Wh | 9 Dec 2026 | China domestic spot, RMB, VAT basis not stated | InfoLink via search summary: https://www.infolink-group.com/energy-article/ess-spot-price-20261125 ; https://solarbytes.info/battery-and-energy-storage-system/infolink-consulting-china-lithium-lfp-cell-bess-price-update-december-2026-12909015 |
| InfoLink ESS LFP cell, 100 Ah | RMB 0.380/Wh | 9 Dec 2026 | as above | as above |
| InfoLink cell, 4 Nov 2026 | 100 Ah RMB 0.408/Wh; 280/314 Ah RMB 0.353/Wh | Nov 2026 | as above | as above |
| Lithium carbonate | RMB 86,000/t | 9 Dec 2026 | China spot | as above |
| 314 Ah cell trend | CNY 0.300/Wh (late Oct 2025) rising to CNY 0.365/Wh (20 Apr 2026), about +20% | Apr 2026 | China | https://www.ess-news.com/2026/04/22/chinas-314-ah-storage-cell-prices-climb-more-than-20-in-six-months/ |
| Conflicting figure | 314 Ah cells "CNY 0.310/Wh in early Dec 2026" (one article). This conflicts with InfoLink's 0.340, and both are reported here. | Dec 2026 | — | per search summary, same InfoLink/solarbytes group |
| BNEF Battery Price Survey 2026: all-segment pack average | USD 117/kWh, up 5% from USD 111 in 2025. Only the second annual rise since 2010. | published ~1 Dec 2026 | real 2026 USD | https://pv-magazine-usa.com/2026/12/07/battery-pack-prices-rise-5-to-117-kwh-in-2026-as-storage-costs-increase/ ; https://list.solar/news/bnef-battery-pack-prices-2026-117-kwh/ |
| BNEF stationary storage (now a rack metric) | USD 89/kWh, up 23%. The 2025 figure was USD 70/kWh on a pack metric, so the two are not directly comparable. | Dec 2026 | volume-weighted global | same as above (secondary reports) |
| BNEF lowest LFP, China-made | cells USD 38/kWh, packs USD 44/kWh (search summary) | Dec 2026 | volume-weighted, very large buyers | pv-magazine-usa as above |
| Ember | all-in utility storage outside China/US about USD 125/kWh; core equipment from China about USD 75/kWh | Oct–Dec 2025 (older than 2026, flagged) | utility scale | https://ember-energy.org/app/uploads/2025/12/How-cheap-is-battery-storage.pdf |
| Residential wall-mount LFP, FOB China (vendor pages) | USD 145–280/kWh (5–15 kWh); complete 10 kWh system USD 1,500–2,800 FOB | undated | FOB USD, marketing pages | https://www.weisourcing.com/products/lovsun-energy/lifepo4-energy-storage-battery-systems-china-wholesale-guide.html |
| 51.2 V rack pack, FOB China | USD 105–145/kWh; MOQ 1 pallet | "2026" (supplier page) | FOB USD, supplier marketing | https://www.everraysolar.com/solar-battery-wholesale-price/ |
| 1 kWh LFP pack module | USD 130–220, MOQ 20 | undated | sourcing-agent page | https://www.sinbo-machining.com/sourcing/batteries-power |

**Converting the InfoLink cell price to USD (estimated):**
- RMB 0.34/Wh = RMB 340/kWh. At about 7.1 CNY/USD this is about **USD 48/kWh for cells**.
- The 7.1 rate is my assumption: the brief gives no CNY rate, so verify it.
- A finished residential module adds BMS, enclosure, certification, packaging, brand margin and the cost of a small order. That is why vendor pages show USD 105–280/kWh FOB.

**UK inverter prices found (UK retail/trade-web, GBP, VAT as stated, pages undated, found 16 Dec 2026):**

| Model (single-phase) | Price | Source |
|---|---|---|
| Fox ESS KH7 (7 kW) | £945 ex VAT / £1,134 inc | https://www.pluginsolar.co.uk/?p=14723 |
| Fox ESS KH8 (8 kW) | £931 + VAT | https://www.itstechnologies.uk/collections/fox-ess-hybrid-inverters/products/fox-8kw-k-series-single-phase-hybrid-inverter |
| Fox ESS KH10 (10 kW) | £1,230.13 ex VAT / £1,476.16 inc | https://www.powerland.co.uk/products/fox-10kw-k-series-single-phase-hybrid-inverter |
| Solis S6-EH1P8K-L-PLUS (8 kW) | £1,033.56 and £1,083 ex VAT, from two retailers | https://www.bimblesolar.com/S6-EH1P8K-L-PLUS ; https://www.energian.co.uk/products/solis-8-0kw-single-phase-off-grid-hybrid-energy-storage-inverter |
| Solis S6 range (smallest model) | "from £624 + VAT" (review site, possibly lead-generation or affiliate) | https://goingsolaruk.co.uk/solis-inverter-review/ |
| Sunsynk ECCO 8 kW | £1,285 ex VAT (out of stock); £1,310 + VAT; £1,407.32 ex VAT / £1,688.78 inc; one listing £1,999 (VAT unclear) | https://solartradesales.co.uk/sunsynk-sun-8k-ecco-hybrid-inverter ; https://www.ecowizard.co.uk/inverters/sunsynk-ecco-8kw-single-phase-hybrid-inverter-sunsynk-8k-sg05lp1/ ; https://qualityheating.co.uk/products/sunsynk-8k-ecco-hybrid-inverter |

No published FOB prices were found for branded hybrid inverters (FoxESS, SolaX, Sungrow, Solis, Deye). Alibaba could not be reached.

## 2. Key question: is there a single-phase 8 kW hybrid with G98/G99 documents in the UK?

**Yes, at least three, and all are already sold through UK distributors.**

| Model | G98/G99 evidence found | UK availability | Confidence |
|---|---|---|---|
| **Fox ESS KH8 (FE-KH1-8.0)** | Retailer states "certified to G99 / EN50549" | Segen, Midsummer, ITS, Powerland, Ecowizard; £931 + VAT | Medium. Retailer claim; ENA register not opened. |
| **Sunsynk ECCO 8 kW (Deye-made)** | Retailer states G98 and G99 certified and quotes ENA ref **NINGZ/02417/V1/A5**. An older Sunsynk G99 report is on the ENA register (SUNSY_01603, 2020). | City Plumbing, Segen, YESSS and others; £1,285–1,407 ex VAT | Medium. Model codes differ between listings (SG01LP1 / SG04 / SG05LP1), so the certificate must match the exact code supplied. |
| **Solis S6-EH1P8K-L-PLUS** | UK retailer: "always needs G99 approval" before installation | Bimble, Energian, Off Grid Renewables; £1,034–1,083 ex VAT | Medium. Register entry not opened. |
| Sungrow SH8.0RS | Product exists (suits SBR 9.6–19.2 kWh batteries); **UK G99 not confirmed** | Only non-UK retailers found | Low |

**Rules that matter regardless of brand:**
- G98 covers only up to 16 A per phase, about 3.68 kW single-phase. **Every 5, 6 and 8 kW single-phase system therefore goes through a G99 application to the DNO** (SP Energy Networks for Merseyside), usually with export limitation.
- This adds lead time and possible refusals for Home 5, 6 and 8. The study should model it. This rule is from ENA G98/G99 scope (general knowledge), consistent with https://energynetworks.org/assets/images/Publications/2024/240801ttr-guidance-240325-clean.pdf
- ENA guidance requires test reports at the **current G99 amendment**. Some documents in circulation, such as the SolaX 2019 Form A2-3, are on old amendments.

**ENA register test reports that surfaced in search** (URLs on ena-eng.org, not opened):
- Afore (AFORE_08029, 2023)
- Sunsynk (SUNSY_01603, 2020)
- Sofar (SOFAR_02479, 2020)
- Lux Power (LUXPO_07491, 2023)
- "SHANZ" (07295, 2023)

## 3. Verdict on the study's assumptions
All GBP conversions use 1 GBP = 1.3158 USD and landing factor 1.15 from the study. All are **estimated**.

| Assumption | Study | Evidence | Verdict |
|---|---|---|---|
| LFP battery FOB USD 145/kWh | USD 1,450 per 10 kWh → £1,102 FOB → about £1,267 landed (£127/kWh) | Cells about USD 48/kWh (est.). BNEF rack USD 89. Vendor residential FOB USD 145–280/kWh; rack packs USD 105–145. | **Achievable only for generic or rack-style packs. Optimistic for branded, MCS-listed residential units (Fox EP/EQ, Dyness, Pylontech) bought by a 36-set importer.** Use a USD 160–200/kWh base and USD 145 as the best case. Also add the China battery VAT-rebate removal on 1 Jan 2027 (below): up to about 6% upward pressure, i.e. about USD 154/kWh, if fully passed on (estimated). |
| Inverter FOB 3.68/5/6/8 kW = USD 500/575/690/920 | Landed about £437 / £503 / £603 / £804 (est.) | No published FOB found for branded units. UK web prices: 8 kW £931 (Fox KH8) to £1,407 (Sunsynk) ex VAT. | **Unverified. The saving from importing is small:** 8 kW landed £804 vs £931 UK = about £127 per unit (about 14%) before warranty, RMA, stock and FX risk. FoxESS and Sungrow sell in the UK through distributors, so a 36-set direct FOB order from the brand may not be offered at all. |
| UK wholesale 8 kW £1,300 (not sourced in study) | — | Fox KH8 £931 + VAT; Solis 8 kW £1,034–1,083; Sunsynk £1,285–1,407 | **Too pessimistic for FoxESS.** Phase 1 margins on Home 8 could be better than modelled. |
| UK benchmark "Sungrow SH5.0RT £896" | — | "RT" is Sungrow's **three-phase** series; the single-phase series is "RS" (naming knowledge) | **Wrong model for a mostly single-phase housing stock.** Replace it with SH5.0RS or Fox H1-5.0 pricing. |
| Duty £750 per container | about 1.15% of FOB | UK tariff codes not checked this session | Not verified. Confirm UK Global Tariff rates for HS 8507.60 (Li-ion) and 8504.40 (inverters). |

**Is a 36-set order realistic?**
- Vendor pages show low MOQs (one pallet, or 20 packs), so generic batteries are buyable in that quantity.
- Branded, MCS-listed products are a different matter: brands normally route small UK buyers to their UK distributors.
- The UK warranty on a direct or grey import is **not stated by any source found**. Get it in writing before ordering.
- The Nov-2024 Deye remote-disable episode (below) is the practical example of grey-channel risk.

## 4. Tariffs, trade measures and cyber-security
- **China export VAT rebates** (MoF/STA notice, Jan 2026):
  - PV products: rebate ended 1 Apr 2026.
  - Batteries: rebate cut from 9% to 6% for Apr–Dec 2026, then **0% from 1 Jan 2027**, based on the customs export date.
  - Expected effect: higher export prices for batteries in all of the study's Phase 2 (2027+).
  - Sources: https://www.caixinglobal.com/2026-01-10/china-to-eliminate-export-tax-rebates-for-solar-and-batteries-by-2027-102402312.html ; https://www.ess-news.com/2026/01/09/battery-export-costs-set-to-rise-as-china-cuts-vat-rebates/ ; https://www.vatcalc.com/china/china-vat-credits-cut-to-prevent-battery-price-dumping-and-trade-retaliation/
  - Sources conflict on the earlier cut: 13%→9% in Dec 2024, or 12%→9%.
- **US / EU / UK measures:** not checked this session (search budget). From analyst knowledge, unverified:
  - US Section 301 tariff on Chinese non-EV Li-ion batteries was scheduled to rise to 25% from 1 Jan 2026.
  - The UK has had no anti-dumping measures on Chinese solar since 2018.
  - The EU Battery Regulation adds labelling and passport duties from 2027.
  - All three need verification.
- **UK cyber-security and remote access:**
  - There is no UK ban and no removal order.
  - PSTI Act baseline security rules for connectable consumer products have applied since April 2024.
  - A government review of Chinese renewable tech, including inverters, was reported by Fox News citing an unnamed source; no official publication was found.
  - Reported 2025 findings of undocumented communication components in Chinese inverters come from secondary coverage.
  - Hoymiles vulnerabilities (CCC researchers) allowed remote control using the serial number.
  - Lithuania blocked remote Chinese access to installations over 100 kW.
  - Sources: https://cybernews.com/security/china-solar-inverters-hack/ ; https://solarbriton.co.uk/does-your-solar-inverter-have-a-hidden-kill-switch/ ; https://www.iss.europa.eu/publications/briefs/dragon-grid-limiting-chinas-influence-europes-energy-system ; https://noticias.foxnews.com/world/hidden-devices-found-chinese-solar-power-inverters-spark-national-security-alarm.print ; https://www.innobu.com/en/articles/chinese-inverters-security-risk-high-risk-list-2026.html
  - Several of these are blogs or low-quality sites; treat them as signals, not facts.

## 5. Supplier summary (50 rows in the CSV)
- **Inverter or hybrid brands with UK channel evidence found this session:** Fox ESS, Sunsynk/Deye, Solis, SolaX, Sungrow (8 kW unit seen only outside the UK).
- **ENA register files seen:** Afore, Sofar, Lux Power, Sunsynk, "SHANZ".
- **Cyber or reliability items found:** Deye (remote disable, Nov 2024), Hoymiles (vulnerability).
- **Identity only, not verified:** Huawei, GoodWe, Growatt, Sigenergy, Alpha ESS, SAJ, Hinen, Livoltek, Senergy, Kehua, Megarevo, Felicity, Must, Voltronic, SRNE, Solplanet, Kstar, INVT, Sinexcel, EcoFlow, Anker SOLIX, GivEnergy (UK brand), Dyness, Pylontech, BYD, Pytes, Narada, Great Power, Jinko ESS, Trina Storage, BSLBATT, Fogstar (UK).
- **Cell makers** (benchmark only, not realistic counterparties for 36 sets): CATL, EVE, Hithium, Sunwoda, REPT, Gotion.
- **Generic Shenzhen pack traders:** price ranges only.
- **Not done for any brand:** MCS Product Directory status (site blocked). This is a gap.

## 6. Shortlist of 8 for a small UK importer (provisional; verify MCS, ENA and warranty first)
1. **Fox ESS (KH8 / H1 + EP/EQ batteries).** Single-phase 3–10.5 kW range including 8 kW with a G99 claim, deep UK wholesale network, UK price £931 + VAT for 8 kW. Best fit; buying through a UK distributor may beat direct import once risk is counted.
2. **Solis S6-EH1P (3–8 kW) + third-party LV battery.** 8 kW at about £1,034–1,083 ex VAT; low price; needs an Eastron meter.
3. **Sunsynk ECCO (Deye-made).** 8 kW with an ENA reference quoted. Higher UK price; Deye remote-disable history means you need written cloud and warranty terms.
4. **SolaX X1-Hybrid + T-BAT.** Study's alternative; single-phase 8 kW not confirmed.
5. **Sungrow SH-RS + SBR.** Tier-1 bankability; confirm SH8.0RS UK G99 status.
6. **Dyness** (study's battery choice). No price found; needs MCS and IEC 62619 check.
7. **Pylontech.** Widely compatible LV modules; data not verified.
8. **GivEnergy or Sigenergy** (UK-supported alternatives). Benchmark only.

## 7. Key findings that change the study
1. **Single-phase 8 kW hybrids with UK G99 paperwork exist:** Fox KH8, Sunsynk ECCO 8 kW (ENA ref NINGZ/02417/V1/A5), Solis S6-EH1P8K-L-PLUS. But any system over about 3.68 kW on single phase needs a **G99 application to the DNO**; it cannot go through G98 notification alone. This affects Home 5, 6 and 8 timelines. Sources: https://www.itstechnologies.uk/collections/fox-ess-hybrid-inverters/products/fox-8kw-k-series-single-phase-hybrid-inverter ; https://qualityheating.co.uk/products/sunsynk-8k-ecco-hybrid-inverter ; https://www.bimblesolar.com/S6-EH1P8K-L-PLUS
2. **The study's UK 8 kW inverter cost of £1,300 is too high for FoxESS.** The KH8 is listed at £931 + VAT, which also shrinks the import saving to about £127 per unit (estimated). Source: ITS Technologies URL above.
3. **The "Sungrow SH5.0RT" UK benchmark is a three-phase model**, so it is not comparable for single-phase homes. Source: Sungrow naming (RS single-phase, RT three-phase); SH8.0RS is described as single-phase at https://acsolarwarehouse.com/shop/sungrow-single-phase-8kw-residential-hybrid-inverter-19923
4. **The battery FOB of USD 145/kWh sits at the bottom of the vendor range** (USD 145–280/kWh residential FOB). Cell prices rose about 20% Oct 2025–Apr 2026 before easing to RMB 0.34/Wh in Dec 2026. BNEF reports 2026 pack prices **up** 5% (USD 117/kWh) and stationary storage up 23% (USD 89/kWh rack). Sources: https://www.weisourcing.com/products/lovsun-energy/lifepo4-energy-storage-battery-systems-china-wholesale-guide.html ; https://www.ess-news.com/2026/04/22/chinas-314-ah-storage-cell-prices-climb-more-than-20-in-six-months/ ; https://pv-magazine-usa.com/2026/12/07/battery-pack-prices-rise-5-to-117-kwh-in-2026-as-storage-costs-increase/
5. **China ends its battery export VAT rebate on 1 Jan 2027** (6%→0). Every Phase 2 container is exposed to this. Source: https://www.ess-news.com/2026/01/09/battery-export-costs-set-to-rise-as-china-cuts-vat-rebates/
6. **Grey or direct imports carry remote-access and warranty risk.** Example: the Deye remote-disable episode of Nov 2024 (secondary sources). The UK is reportedly reviewing Chinese inverters and battery cyber rules. Source: https://solarbriton.co.uk/does-your-solar-inverter-have-a-hidden-kill-switch/

## 8. Gaps / not found
- ENA Type Test Register and MCS Product Directory were not queried directly (hosts blocked). Every ENA/MCS status in the CSV needs checking.
- No FOB or EXW price for any branded hybrid inverter or branded battery (FoxESS, SolaX, Dyness, Pylontech). Alibaba was blocked.
- No UK wholesale price for LFP batteries per kWh was found, so the study's £280/kWh could not be tested.
- No 3.68, 5 or 6 kW UK prices per brand, except the "Solis from £624 + VAT" claim.
- Warranty terms for direct or grey imports: not stated by any source.
- Certifications (IEC 62619, UN38.3, IEC 62109, UKCA) not verified per supplier.
- UK Global Tariff duty rates, US/EU tariff changes, and any official UK government inverter-review document: not verified.
- 38 of 50 CSV rows hold identity data only.
- A follow-up run with ena-eng.org, mcscertified.com and alibaba.com allowed, and fresh search budget, is required.
