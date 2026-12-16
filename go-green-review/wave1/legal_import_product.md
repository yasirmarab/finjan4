# UK import, product-compliance and supply-chain rules for importing solar PV, hybrid inverters and LFP batteries from China (Liverpool, 2027-2028)

Research note for a customs broker or solicitor to confirm. It is not legal advice. Prepared 16 Dec 2026 from public sources only. No project details were used in any search.

## 0. Read this first: verification limits of this note

- **No page could be fetched.** `www.gov.uk`, `www.trade-tariff.service.gov.uk` and `www.legislation.gov.uk` all failed DNS resolution in this session. They are outside the allowed network list. Every item below comes from web-search result summaries, not from reading the primary page. The URLs given are the ones the search returned.
- **The search budget ran out partway through.** These topics could not be searched: VAT on installations after 31 Mar 2027 and Postponed VAT Accounting (PVA); MCS and Solar Stewardship Initiative (SSI) supply-chain requirements; the Plug-in solar PV study; EMC/RED details; customs broker fees; DG sea-freight (IMDG) specifics.
- **How items are labelled.**
  - "Search-confirmed" means a search summary quoted a source.
  - "Prior knowledge, unverified" means I am stating it from background knowledge and no source was seen. Treat these as hypotheses for the broker or solicitor.
- **All duty rates are third-party figures.** They come from aggregator sites (treayo, tariffschart), not the GOV.UK Trade Tariff. Re-check each 10-digit code on trade-tariff.service.gov.uk before relying on them.
- **No £ cost figures could be sourced** for customs broker fees, compliance-scheme membership, DG surcharges or test reports. These are marked "not stated". Where I compute something, it is labelled "estimated" with the method.

### Basis for per-container estimates (all estimated)

The study's mix is 30/30/25/10/5. Panels use the study's 0.11 USD/W at 440 W. Inverters use 500/575/690/920 USD. Batteries are 145 USD/kWh.

| Item | Per container (36 sets) | Method |
|---|---|---|
| Panels | about 554 (15.4 per set) | 10/16/20/26 per set weighted by mix; retrofit has none |
| Panel value | about USD 26.8k, or £20.4k | 554 x 440 W x 0.11 USD/W |
| Inverters | about 34 | 95% of sets (the retrofit sets have none) |
| Inverter value | about USD 21.1k, or £16.0k | mix-weighted FOB x 36 |
| Battery capacity | about 252 kWh | average 7.0 kWh/set (5/5/10/10/10 kWh weighted by mix) x 36 |
| Battery value | about USD 36.5k, or £27.8k | 252 kWh x 145 USD/kWh |
| Total FOB | about £64k | consistent with the study's £65,010 |
| Panel weight | about 12.7 t | 554 x 23 kg. **The 23 kg module weight is my assumption, not sourced.** |
| Inverter weight | about 0.7 t | 34 x 20 kg. **Assumed, not sourced.** |
| Battery weight | about 2.0-2.5 t | 252 kWh x 8-10 kg/kWh. **Assumed, not sourced.** |

Conversion is at 1 GBP = 1.3158 USD. Containers per year: 34, 53 and 59 installs per year divide by 36 to give about 1.0, 1.5 and 1.6 containers per year.

---

## 1. Summary table

| # | Topic | Rule (status) | Cost | Study right, wrong or missing? | Estimated £ impact |
|---|---|---|---|---|---|
| 1a | EORI, customs broker | GB EORI needed to import (prior knowledge, unverified). Broker is optional but normal. | EORI free (unverified). Broker fee: not stated. | Not visible in the brief. The brief's £9,000 "freight/clearance" lumps the two together. | Broker fee not stated. Ask for 2 quotes. |
| 1b | Duty: PV modules 8541.43 | 0% third-country duty (treayo aggregator, undated) | £0 | Right (consistent with the study's low duty) | £0 |
| 1c | Duty: inverters 8504.40 | Code split by power: 85044085 for 7.5 kVA or less, 85044086 above that, 85044084 for MPPT inverters (uktradeinfo). **Duty not confirmed for any inverter line.** | Unknown | Unverified | Unknown. Treat 0% as a hypothesis only. |
| 1d | Duty: Li-ion 8507.60 | 2% (tariffschart, MFN applied 2025; treayo shows 2% for 8507600090) | About £0.6k per container (estimated: 2% x ~£27.8k, rising to about £0.65k if CIF is used) | Study's £750 duty per container is plausible | About £0.6-0.7k per container, about £0.9-1.1k a year (estimated) |
| 1e | Duty: aluminium 7610/7616, cable 8544 | **Not found.** Only one treayo line seen: 8544601010 (solar connector system) at 2%. | Unknown | Not an issue if mounting is bought in the UK (as the brief says) | Not stated |
| 1f | Anti-dumping on Chinese solar modules | Old EU-era measures (ADD 2233, 2286, 2292) appear on gov.uk. A 2018 notice says duties expired 3 Sep 2018. **No current UK solar ADD or CVD found.** | £0 found | Right, but check the "measures" tab for 8541430000 | £0 (to be confirmed) |
| 1g | Anti-dumping on aluminium extrusions from China (AD0012) | **In force.** Definitive duties since Dec 2022 (Taxation notice 2022/11). Rate listed: 15.6% for Press Metal entities. Other exporters' rates not seen. TRA upheld the decisions on 27 Feb 2024. Case page shows "Completed", last updated 22 Jun 2026. Codes seen: 7604xxxx. Whether 7610 or 7616 are caught is not confirmed. | If caught: up to about 15.6% or more on the value | Right to buy mounting in the UK. The study should say UK prices include the duty. | If mounting imported direct and caught: about 15.6% x CIF value (estimated). Mounting is about £1,060 per set retail-cost basis x 36 = £38k per container, so at 50% CIF share about £3k. **Illustrative only.** |
| 1h | UK CBAM (carbon border levy) | Starts 1 Jan 2027. Covers aluminium, steel and others by commodity code. Registration threshold £50,000 of goods over 12 months. First return due 31 May 2028 (search-confirmed: Clifford Chance 2026, Deloitte, DLA Piper). **Whether 7610/7616 are in scope was not verified.** | Unknown | **Missing from the study** | Likely small unless aluminium imports exceed £50k a year. Not stated. |
| 1i | VAT on import | Standard rate 20% on import (treayo). PVA only if VAT-registered (prior knowledge). | Cash timing only | Not visible in the brief | About £14-15k per container deferred (estimated: 20% x ~£72-75k CIF plus duty). Cash-neutral under PVA. About £14.5k of working capital if paid at the border. |
| 1j | Valuation, DCTS, UK-China 2026 measures | CIF basis (prior knowledge, unverified). DCTS: China is not a beneficiary (prior knowledge, unverified). Starmer visit Jan 2026: China cut whisky tariff 10% to 5%. **No UK measure on solar found.** | £0 | Right | £0 |
| 2a | CE vs UKCA | CE recognised indefinitely under the Product Safety and Metrology etc. (Amendment) Regulations 2024, in force 1 Oct 2024, covering 21 product regulations. Guidance updated 31 Mar 2026. **I could not confirm electrical, EMC and radio equipment are among the 21.** | £0 extra for CE-marked kit | Right if the supplier has CE | £0 |
| 2b | Electrical Equipment (Safety) Regs 2016, EMC, Radio | Importer duties: check conformity before placing on market (reg 16); do not place if non-conforming (reg 17); sample-test and handle complaints (reg 22) (search-confirmed). Name/address on product, technical file and DoC for 10 years: **prior knowledge, unverified**. | Test reports, DoC checks: not stated | **Missing from the study** | Not stated |
| 2c | PSTI Act 2022 | In force 29 Apr 2024. Importer must not supply a consumer connectable product without a statement of compliance and must keep a copy (search-confirmed). **Whether a WiFi inverter is in scope was not confirmed.** | Not stated | **Missing from the study** | Not stated |
| 2d | Product Regulation and Metrology Act 2025 | Royal Assent 21 Jul 2025, mostly in force that day. It is an enabling framework. Importer and online-marketplace duties await secondary legislation. Three consultations published 31 Mar 2026. | £0 now | Missing, but no immediate cost | £0 now, watch item |
| 3 | Batteries | Waste Batteries and Accumulators Regs 2009 and Batteries (Placing on the Market) Regs 2008 apply. UK reform consultation expected autumn 2026 (DAERA page). Industrial battery producers register with the Secretary of State and report tonnage and chemistry. Home storage classification **not confirmed**. | Registration fee and take-back cost: not stated | **Missing from the study** | Not stated |
| 4 | WEEE | PV panels are in WEEE scope (since Jan 2014; 2025 amendment lists "photovoltaic panels"). 5-tonne rule: above 5 t you must join a compliance scheme (PCS). Below 5 t you may register directly as a small producer. Switch to a PCS within 28 days of reaching 5 t. | PCS fee: not stated. Small-producer fee: £30 (EA 2018 consultation, **dated, unverified for 2026**). | **Missing from the study.** One container is about 13.4 t of PV and inverters, well above 5 t. | PCS fee not stated. Small-producer route is not available. |
| 5 | Dangerous goods | UN3480/UN3481 are Class 9. 30% state of charge applies to air (ICAO/IATA, 1 Jan 2026). **Sea (IMDG) rules not found in search.** | DG surcharges: not stated | **Missing from the study** | Not stated |
| 6 | Forced labour | Modern Slavery Act s.54 applies at £36m turnover (search-confirmed). Reform Bill (30 Jun 2026) keeps the threshold. GB Energy committed to exclude forced-labour-linked solar (Apr 2025). | £0 direct | Not visible in the brief | £0 direct. Reputational and customer-demand risk. |
| 7 | Cyber / remote access | **No UK rule found** restricting Chinese inverter remote access. A government review of Chinese energy tech is reported by press. | £0 now | Missing | £0 now, watch item |

---

## 2. Customs and duty

### 2.1 Commodity codes and duty rates

**Treat every rate here as unverified until checked on the Trade Tariff.**

- **PV modules, 8541.43:** third-country duty 0% per treayo aggregator (https://treayo.com/en/hs/uk/8541430000, undated). HMRC lists the heading at https://www.uktradeinfo.com/commodities/854143.
- **Inverters, 8504.40:** HMRC splits 8504 40 by power (https://www.uktradeinfo.com/commodities/850440).
  - 85044085: 7.5 kVA or less.
  - 85044086: above 7.5 kVA.
  - 85044084: MPPT inverters.
  - Treayo shows 0% for several other 8504 40 lines (for example civil-aircraft 8504408310), but **no duty figure for the inverter lines.**
  - Advance Tariff Rulings exist for inverters. One is ruling 600005730 (12V DC to 230V AC, class 85044090, expired 13 Feb 2026): https://www.tax.service.gov.uk/search-for-advance-tariff-rulings/ruling/600005730
  - Hybrid inverters with MPPT and battery charging may fit 85044084 or a different line. **Classification should be settled with a broker, ideally by an Advance Tariff Ruling.**
- **Li-ion batteries, 8507.60:** 2% MFN applied for the subheading (https://tariffschart.com/tariff-rates/united-kingdom/hs/850760, 2025). Treayo shows 2% for 8507600090 (https://treayo.com/en/hs/uk/8507600090). HMRC rulings put many Li-ion packs under 8507600090 (for example https://www.tax.service.gov.uk/search-for-advance-tariff-rulings/ruling/600015493).
- **Aluminium 7610 and 7616:** no UK duty found. Treayo confirms 7616991099 exists as "Other" but gives no rate (https://treayo.com/en/hs/uk/7616991099). No result covered 7610.
- **Cables, 8544:** no rate for solar DC cable found. Only 8544601010 (solar connector system) at 2% was returned (https://treayo.com/en/hs/uk/8544601010).

**Check against the study's duty line:** the study budgets £750 duty per container. My estimate is about £0.6k (batteries at 2% of ~£27.8k) to about £0.65k (if applied to a CIF-uplifted value), with panels at 0% and inverters assumed 0%. The study's figure is plausible. It is wrong only if inverters turn out to carry a non-zero rate.

### 2.2 Trade remedies

- **Chinese solar modules and cells:** several gov.uk notices exist (ADD 2188, 2233, 2286, 2292), all appearing to be EU-era or historic measures.
  - A 2018 notice states duties expired 23:59:59 on 3 Sep 2018 (search summary of gov.uk, e.g. https://www.gov.uk/government/publications/crystalline-silicon-photovoltaic-modules-and-cells-imported-from-china-anti-dumping-duty-2233).
  - A 2025 Upper Tribunal case, HMRC v Canadian Solar EMEA, concerned an anti-circumvention duty of 64.9% on goods consigned from Taiwan or Malaysia (https://caselaw.nationalarchives.gov.uk/ukut/tcc/2025/142). That is a legacy-period dispute about the EU-era measure, not evidence of a current duty. I did not confirm this reading. A solicitor should check.
  - **Conclusion: no current UK ADD or CVD on Chinese PV modules was found. This is not proof of absence. Check the Trade Tariff "measures" tab for 8541430000.**
- **Aluminium extrusions from China (AD0012):**
  - Definitive duties imposed Dec 2022 (Taxation notice 2022/11): https://www.gov.uk/government/publications/trade-remedies-notices-anti-dumping-duty-on-certain-aluminium-extrusions-from-china/taxation-notice-202211-definitive-anti-dumping-duties-on-certain-aluminium-extrusions-originating-from-china
  - Listed rate seen: 15.6% for three Press Metal entities. The full exporter table was cut off in the search summary.
  - Provisional rates in 2022 ranged from 9.50% to 22.35% for cooperating companies and 128.17% for PanAsia (https://www.gov.uk/government/publications/trade-remedies-notices-anti-dumping-duty-on-certain-aluminium-extrusions-from-china/taxation-notice-202203-provisional-anti-dumping-duty-on-certain-aluminium-extrusions-originating-from-china). Do not treat provisional rates as definitive.
  - The TRA upheld both decisions on 27 Feb 2024 (https://www.gov.uk/government/news/tra-upholds-recommendations-on-aluminium-extrusions-from-china).
  - Case page: https://public-file.trade-remedies.service.gov.uk/case/ad0012 (status "Completed", last updated 22 Jun 2026).
  - Scope seen: 7604 codes (7604101011 through 7604291030). Large extrusions (over 310 mm or 14 kg/m) excluded. **I did not confirm whether 7610 or 7616 mounting rails are caught.** One Hong Kong press item (thestandard.com.hk) mentions duties "up to 29%". Its date is unclear, so I did not rely on it.
  - For the study: this matters only if mounting is imported direct from China. Buying in the UK avoids the filing burden, but UK distributor prices will include the duty.

### 2.3 Other customs points (all prior knowledge, unverified)

- **EORI:** a GB EORI is required to import. Registration is free. Confirm at gov.uk.
- **Customs broker:** use is optional but normal. Fee: not stated.
- **Postponed VAT Accounting (PVA):** available to VAT-registered importers. It removes the cash cost of 20% import VAT. Estimated import VAT per container: 20% x (about £72-75k CIF plus about £0.65k duty) = about £14.5-15k. It is recoverable through the VAT return.
- **Valuation:** CIF basis (freight and insurance to the UK border are included in the customs value). The study's £9,000 "freight/clearance" should be split into freight (dutiable) and clearance (not dutiable).
- **DCTS:** China is not a beneficiary (prior knowledge). Irrelevant.
- **2026 UK-China measures:** Starmer's January 2026 visit produced a Chinese tariff cut on Scotch whisky from 10% to 5% and visa-free travel (https://www.ajbell.co.uk/news/articles/uk-pm-hails-trade-and-investment-deals-trip-china-concludes, https://www.semafor.com/article/01/29/2026/uk-pm-starmer-agrees-closer-trade-ties-with-china-on-visit). **No UK tariff or trade-remedy change on solar was found.**
- **UK CBAM:** starts 1 Jan 2027, covers aluminium, steel, cement, fertiliser and hydrogen. Threshold £50,000 of CBAM goods over 12 months. First annual return for 2027 due 31 May 2028 (https://www.gov.uk/government/publications/carbon-border-adjustment-mechanism-cbam-policy-summary/carbon-border-adjustment-mechanism-cbam-policy-summary, https://www.cliffordchance.com/content/dam/cliffordchance/briefings/2026/09/2026-UK-CBAM-primer.pdf). The in-scope code list (Annex) was not retrieved.

---

## 3. Product safety and marking

- **CE vs UKCA:** The Product Safety and Metrology etc. (Amendment) Regulations 2024 (made May 2024, in force 1 Oct 2024) extend CE recognition indefinitely for 21 product regulations (https://www.gov.uk/government/publications/product-safety-and-metrology-regulatory-changes-ukca-and-ce-regimes). Guidance was updated 31 Mar 2026 (https://www.gov.uk/government/publications/continued-recognition-of-eu-requirements-including-ce-marking-for-placing-products-on-the-gb-market). **I could not confirm that the Electrical Equipment (Safety), EMC and Radio Equipment regulations are among the 21.** A solicitor should check the list.
- **Electrical Equipment (Safety) Regulations 2016 (SI 2016/1101):** importer duties include checking conformity before placing on the market (reg 16), not placing non-conforming kit (reg 17), and sample testing and complaint handling (reg 22) (https://www.legislation.gov.uk/uksi/2016/1101/body/data.pdf). OPSS has used withdrawal and recall notices against online sellers (https://www.gov.uk/government/publications/opss-enforcement-actions/opss-enforcement-actions-1-april-2023-to-30-june-2023).
- **Prior knowledge, unverified:** the importer's name and UK address must be on the product or packaging. The technical file and declaration of conformity must be kept for 10 years. Instructions must be in English.
- **EMC Regulations 2016 and Radio Equipment Regulations 2017 (WiFi dongles):** not searched in detail. Same CE-recognition question applies.
- **PSTI Act 2022:** security requirements in force 29 Apr 2024. An importer may not make a consumer connectable product available without a statement of compliance, and must keep a copy (https://www.gov.uk/guidance/regulations-consumer-connectable-product-security, https://legislation.gov.uk/ukpga/2022/46/part/1/chapter/2/crossheading/duties-of-importers). **Whether a WiFi hybrid inverter or a battery with an app is in scope was not confirmed.** Check Schedule 3 exclusions and OPSS guidance. Penalty level (reported as up to £10m or 4% of turnover) is prior knowledge, unverified.
- **Product Regulation and Metrology Act 2025:** Royal Assent 21 Jul 2025 (https://www.legislation.gov.uk/ukpga/2025/20, https://www.jonesday.com/en/insights/2025/07/product-regulation-and-metrology-bill-receives-royal-assent). It is a framework Act. It allows future requirements on those who market or import products. Three consultations were published 31 Mar 2026 (Osborne Clarke: https://www.osborneclarke.com/insights/uk-government-overhaul-product-safety-regulatory-framework). **No commencement date for importer or marketplace duties found.**
- **Other regimes not researched:** RoHS, packaging EPR (if the thresholds are met), MCS product-directory rules and DNO type-test requirements for inverters (Energy Networks Association type-test register, G98/G99). Raise these with the compliance adviser.

---

## 4. Batteries (Waste Batteries and Accumulators Regulations 2009)

- Governing law: SI 2009/890 (https://legislation.gov.uk/uksi/2009/890) and the Batteries and Accumulators (Placing on the Market) Regulations 2008. Guidance: https://www.gov.uk/guidance/regulations-batteries-and-waste-batteries and https://www.gov.uk/waste-batteries-producer-responsibility.
- **Portable batteries:** producers placing over 1 tonne a year must join a Battery Compliance Scheme (search-confirmed). Smaller producers can register as small producers.
- **Industrial batteries:** no tonnage threshold seen. Producers register with the Secretary of State (reg 45) and report total tonnage, chemistry and brand name by 31 March for the previous year. Guidance says an industrial battery can be "of any size or weight".
- **Classification of home storage:** a wall-mounted LFP home battery is probably "industrial" rather than "portable" because it is not designed to be hand-carried. This reading is mine, not a quoted source. **Confirm with the Environment Agency or Defra.** Registration is needed either way.
- **Take-back and costs:** prior knowledge, unverified, is that industrial-battery producers must accept back waste industrial batteries from end users free of charge. Cost per battery: not stated.
- **UK reform:** DAERA says a UK-wide consultation on reforming the two main UK battery instruments is "expected in Autumn of 2026" (https://www.daera-ni.gov.uk/topics/batteries). I found no confirmation it has been published. A compliance blog says reform will draw on EU Battery Regulation 2023/1542 (https://eprcompliance.pages.dev/blog/battery-regulations-uk-2026). That is speculation. The Northern Ireland instrument is not relevant to Liverpool.
- **Study position:** missing. Registration fee, annual reporting and take-back cost: not stated.

---

## 5. WEEE

- **Scope:** PV panels are in scope (since Jan 2014; named in the 2025 amendment, https://www.legislation.gov.uk/uksi/2025/910/pdfs/uksiem_20250910_en_001.pdf). Producer guidance: https://www.gov.uk/guidance/electrical-and-electronic-equipment-eee-producer-responsibility.
- **Who is the producer:** the person who first places the equipment on the UK market. If the business buys from a UK wholesaler (Phase 1), the wholesaler is normally the producer. If it imports direct from China (Phase 2), **the business becomes the producer.** That is a prior-knowledge reading. A solicitor should confirm.
- **Small-producer route:** under 5 t a year may register directly with the regulator. At 5 t or more you must notify the regulator and join a PCS within 28 days (gov.uk guidance as summarised by search). Small-producer registration is through the WEEE online service from January each year, deadline 31 January.
- **Estimated tonnage:** about 13.4 t of PV panels and inverters per container (12.7 t + 0.7 t, weights assumed). **A single container exceeds the 5-tonne threshold, so the small-producer route is not available.** A compliance scheme is required.
- **Fees:**
  - Small producer: £30 (Environment Agency 2018 consultation, https://consult.environment-agency.gov.uk/engagement/environmentagency-charging-proposals-fromapril2018/user_uploads/section5.5.pdf). **Dated, unverified for 2026.** Irrelevant here because the business would not qualify.
  - PCS membership price per tonne for PV: **not found.**
  - Scheme-operator charges (£12,150 application, £12,500 annual) are paid by schemes, not by producers (https://www.gov.uk/guidance/weee-producer-compliance-scheme-apply-for-approval).
- **Take-back and reporting:** PV is category 14 in the 2026 compliance data, described as "notoriously variable" (https://erp-recycling.org/uk/news-and-events/2026/06/q1-uk-weee-compliance-data-for-2026/). B2C obligations and distributor take-back for household PV were not researched.
- **Commentary on PV WEEE costs:** https://www.solarpowerportal.co.uk/solar-pv/solar-pv-what-are-weee-costs-and-who-should-pay- (not read).
- **Study position:** missing. Cost: not stated.

---

## 6. Dangerous goods (UN3480, UN3481, Class 9)

- **Air rules (search-confirmed):** 30% state-of-charge limit for UN3480 and, from 1 Jan 2026, for UN3481 packed with equipment above 2.7 Wh (ICAO DGP working paper: https://www.icao.int/sites/default/files/DangerousGoods/DGP%20Meeting%20Documentation/Working%20Group%2024%20Working%20Papers/DGPWG.24.WP.025.4.en.pdf; DHL guide: https://www.dhl.com/discover/en-in/logistics-advice/import-export-advice/lithium-batteries-dangerous-goods-checklist). **These are air rules and do not directly govern a sea container.**
- **Sea (IMDG):** the search returned nothing on IMDG, P903 or sea state-of-charge. **Not verified.**
- **Prior knowledge, unverified:**
  - Batteries shipped separately are UN3480 (or UN3481 if packed with or contained in equipment).
  - Tested to UN 38.3, with a test summary required.
  - Class 9 DG declaration and container placarding.
  - Carriers may impose surcharges or refuse.
  - UK road leg is under the Carriage of Dangerous Goods regulations (ADR).
  - A UK warehouse holding the batteries needs insurer sign-off.
- **Costs:** not stated.

---

## 7. Forced labour and supply-chain due diligence

- **Modern Slavery Act s.54:** applies to businesses operating in the UK with turnover of £36m or more (https://www.gov.uk/guidance/publish-an-annual-modern-slavery-statement). **A start-up with a £2m-class turnover is outside the duty today.**
- **Reform:** the Immigration and Asylum Bill (introduced 30 Jun 2026, clauses 44 to 49) would add mandated statement content and fines of up to the greater of £1m or 1% of turnover. Commentary says it does not change the £36m threshold (https://www.skadden.com/insights/publications/2026/07/proposed-amendments-to-the-uk-modern-slavery-act, https://www.jenner.com/en/news-insights/client-alerts/what-global-companies-need-to-know-about-the-uks-proposed-modern-slavery-act-reforms). Status of the Bill after October 2026: not confirmed.
- **Great British Energy:** the government committed in April 2025 to bar GB Energy from backing projects with forced-labour-linked solar supply chains (https://www.spglobal.com/energy/en/news-research/latest-news/energy-transition/042425-uk-state-owned-energy-company-to-ban-forced-labor-in-solar-supply-chain). The final legal wording was not confirmed. A Lords answer of 31 Mar 2026 said DESNZ spend will embed ethical supply-chain standards (https://parallelparliament.co.uk/question/HL15630/energy-procurement). A GB Energy letter of 11 Aug 2026 on forced labour exists on parliament.uk; contents not read.
- **MCS, lenders, Solar Stewardship Initiative:** not researched (search budget exhausted).
- **UK import ban on forced-labour goods:** none found (prior knowledge: none exists, unverified).
- **Practical effect:** no direct legal cost. Risk is customer and lender demand and reputation. Origin evidence for polysilicon is a commercial must-have.

---

## 8. Cyber and remote access

- **No UK rule found** restricting remote access to Chinese inverters.
- **UK activity found:**
  - Press reports (pv-tech, GB News) of a government review of Chinese renewable technology including inverters. Dates not verified. A government spokesman declined to comment on individual cases.
  - DESNZ/Ofgem consultation on downstream gas and electricity cyber regulation, published 27 Mar 2026, closed 22 May 2026. A government response exists (https://www.gov.uk/government/consultations/whole-energy-cyber-resilience-requirements-reshaping-cyber-regulation-in-downstream-gas-and-electricity/outcome/reshaping-cyber-regulation-in-downstream-gas-and-electricity-government-response-accessible-webpage). I did not read it.
  - Energy sector cyber security strategy, published 28 May 2026 (https://www.gov.uk/government/publications/energy-sector-cyber-security-strategy).
  - A DESNZ "Plug-in solar PV study" PDF exists (https://assets.publishing.service.gov.uk/media/6a32bfea0bea238415c9a1c0/Plug-in-solar-PV-study.pdf). Not read.
- **Abroad:** Lithuania banned remote access by Chinese firms to solar, wind and storage over 100 kW (Nov 2024). An EU expert group urged curbs on high-risk suppliers (https://www.pv-magazine.com/2026/10/08/eu-expert-group-urges-curbs-on-high-risk-solar-suppliers/). A US ban on foreign-produced inverters is headlined by pv-tech (https://www.pv-tech.org/us-government-bans-foreign-produced-inverters/); details not read.
- **Study position:** missing. Regulatory risk is a plausible 2027-2028 tail risk for Chinese-brand inverters. A choice of inverter brand with a cloud-off or local-control mode would reduce it. No £ figure.

---

## 9. Estimated £ impact per container and per year

| Item | Per container | Per year (1.0 / 1.5 / 1.6 containers) | Basis |
|---|---|---|---|
| Duty (PV 0%, batteries 2%, inverters assumed 0%) | about £0.6-0.7k | about £0.6k / £0.9-1.0k / £1.0-1.1k | Estimated. Compare the study's £750. |
| Import VAT (cash only, under PVA nets to nil) | about £14.5-15k | n/a | Estimated: 20% x ~£72-75k plus duty |
| Aluminium ADD, if mounting imported direct and caught | up to about 15.6% x CIF | not stated | One exporter's rate only. Illustrative. |
| WEEE PCS membership | not stated | not stated | No source found |
| Battery registration and take-back | not stated | not stated | No source found |
| Customs broker | not stated | not stated | No source found |
| Test reports, PSTI statement, technical file | not stated | not stated | No source found |
| DG surcharge | not stated | not stated | No source found |

---

## Key findings that change the study

1. **WEEE producer status makes Phase 2 a regulated activity.** One container is about 13.4 t of PV panels and inverters (estimated; module and inverter weights assumed), well above the 5-tonne small-producer limit. A compliance scheme is required, and the cost is not stated in the study. Source for the 5-tonne rule: https://www.gov.uk/guidance/electrical-and-electronic-equipment-eee-producer-responsibility. PV in scope: https://www.legislation.gov.uk/uksi/2025/910/pdfs/uksiem_20250910_en_001.pdf. No PV fee found, so this is the largest unquantified item.
2. **The duty line looks about right but is unverified for inverters.** PV modules at 0% and Li-ion at 2% give about £0.6-0.7k per container against the study's £750. Inverter duty was not found, so a non-zero rate would make the study wrong. Sources: https://treayo.com/en/hs/uk/8541430000, https://tariffschart.com/tariff-rates/united-kingdom/hs/850760, https://www.uktradeinfo.com/commodities/850440. All third-party, none from the official Tariff.
3. **No current UK anti-dumping duty on Chinese solar modules was found, but aluminium extrusions are under duty.** The EU-era module duties expired in 2018. Duties on Chinese aluminium extrusions have been in force since Dec 2022 (15.6% for one exporter seen). If mounting is ever imported direct, check whether 7610/7616 are caught, and note UK CBAM starts 1 Jan 2027. Sources: https://www.gov.uk/government/publications/trade-remedies-notices-anti-dumping-duty-on-certain-aluminium-extrusions-from-china/taxation-notice-202211-definitive-anti-dumping-duties-on-certain-aluminium-extrusions-originating-from-china, https://www.cliffordchance.com/content/dam/cliffordchance/briefings/2026/09/2026-UK-CBAM-primer.pdf.
4. **Importing makes the business the "importer" under product-safety law.** CE marking is recognised indefinitely (2024 Regulations, in force 1 Oct 2024), so UKCA is not needed. The importer still carries conformity-check, testing and complaint duties, and a PSTI statement of compliance if the inverter is a connectable consumer product. None of this is visible in the study's costs. Sources: https://www.legislation.gov.uk/uksi/2016/1101/body/data.pdf, https://legislation.gov.uk/ukpga/2022/46/part/1/chapter/2/crossheading/duties-of-importers, https://www.gov.uk/government/publications/product-safety-and-metrology-regulatory-changes-ukca-and-ce-regimes.
5. **Battery producer registration and a UK battery reform are missing from the study.** Home LFP batteries need producer registration and tonnage reporting under the 2009 Regulations (probably as industrial batteries; unconfirmed). A UK-wide reform consultation was expected in autumn 2026 and its timing is unconfirmed. Sources: https://www.gov.uk/waste-batteries-producer-responsibility, https://www.daera-ni.gov.uk/topics/batteries.

Other points: import VAT is about £14.5-15k of cash per container unless PVA applies. The Modern Slavery Act duty does not apply below £36m turnover. No UK inverter remote-access rule exists yet, but government and EU activity in 2026 makes it a tail risk.

## Gaps / not found

- **Official Trade Tariff pages.** All duty rates are third-party. Fetch of trade-tariff.service.gov.uk, gov.uk and legislation.gov.uk failed (DNS; hosts need to be allowed in the session network settings). Duty on hybrid inverters (85044084/85/86), aluminium mounting (7610/7616) and DC cable (8544) was not found.
- **Full rate table for aluminium extrusion ADD** and whether mounting rails are caught.
- **UK CBAM annex code list** (is 7610/7616 in scope?).
- **VAT after 31 Mar 2027** for installations, and PVA mechanics: not searched. The study's 0% then 5% assumption is unchecked.
- **Customs broker fees, EORI process, valuation guidance:** not sourced.
- **Whether electrical safety, EMC and radio regulations are among the 21 regulations covered by indefinite CE recognition.**
- **PSTI scope for inverters**, and exact importer retention period.
- **WEEE compliance-scheme price for PV** (per tonne), B2C take-back and distributor obligations, and 2026 small-producer fee.
- **Home battery classification** (industrial vs portable), registration fee and take-back cost, and whether the battery reform consultation has been published.
- **IMDG (sea) rules** for UN3480/UN3481 including state of charge, packaging, documentation and UK warehouse storage.
- **GB Energy final legal wording**, MCS and lender supply-chain declarations, SSI: not researched.
- **UK government review of Chinese inverters:** only press reports with unclear dates. No NCSC or ENA guidance specific to inverter remote access found.
- **Packaging EPR and RoHS:** not researched.
- **Search budget:** exhausted before the remaining searches could be run.
