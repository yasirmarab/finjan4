# UK wholesale and trade solar suppliers, with a UK materials price sheet (Round 2)

Date: 16 December 2026. This file fully replaces `suppliers_uk_wholesale.md` from round 1, which held placeholders only.
Files:
- `suppliers_uk_wholesale_r2.csv`: 49 supplier rows, each marked "verified (page opened)", "search snippet only" or "not stated".
- `uk_wholesale_prices_r2.csv`: 1,182 price rows. 1,178 are in GBP from 17 UK sellers; 4 are in EUR from an Irish seller and are excluded from the statistics. 1,176 rows come from pages opened directly and 6 from search snippets only.

All prices are in GBP and **exclude VAT** unless a row says otherwise. Where a store showed prices including VAT (Energian, City Plumbing, and Fogstar, where this is assumed), the ex-VAT figure is the listed price divided by 1.2. That figure is "estimated" and the original price is kept in `price_listed`. USD figures were converted at 1 GBP = 1.3158 USD.

## 1. Method (and its limits)
- **Fetch first.** I used 7 WebSearch calls (the limit was 10). Most prices came from the public product feeds of six Shopify stores (`/products.json`): Powerland, ITS Technologies, Energian, Wind & Sun, Trade Superstore and Fogstar. The rest came from the category pages of Shop4Electrical and Plug In Solar. On one sample product page per store I checked whether prices include VAT. Powerland shows "Exc. VAT", ITS "+ VAT", Wind & Sun "exc tax", Trade Superstore "excl. VAT" and Shop4Electrical/Plug In Solar both figures. Energian's feed is VAT-inclusive (£73.14 inc = £60.95 ex). Fogstar's page states no VAT basis. It is assumed to include VAT because Energian lists the same Fogstar battery at £1,699.99 inc VAT.
- **Products were sorted into categories by a script** (panel, single-phase hybrid, three-phase, AC-coupled, battery, mounting, isolator, cable, bird mesh, gateway). I hand-checked the categories used in the package costs and fixed the battery capacity of multi-module listings (for example, "EQ5000 9.84–29.52 kWh" is priced per 4.92 kWh module). Rows with £/kWh below £60 or above £700 are marked as outliers and left out of the statistics. A few misclassified rows may remain among the mounting, isolator and three-phase rows. These are not used in the package totals.
- **These are public web prices for small quantities.** Real trade-account prices from Segen, Midsummer, CEF, Edmundson and others sit behind logins and were **not** obtained. Account holders usually pay less, so the "UK median" below is conservative (high).
- Companies House status was read directly from company pages. Trustpilot was read with WebFetch for 16 sellers; direct curl is blocked by a WAF.

## 2. Supplier census: summary
49 rows in the CSV:
- **38 UK suppliers verified as live (active company and/or live site, page opened, Dec 2026), including Viridian Solar (UK in-roof maker, via resellers).** This includes GivEnergy, whose brand site is live although its trading company is in administration.
- **3 snippet-only:** Solar Trade Sales, Costco, and Wholesale Solar.
- **2 NW directory listings not confirmed:** a Warrington distributor on Holmesfield Road, and EEC Solar Panels in Southport.
- **4 removed or dead:** Navitron Ltd, dissolved 23 Sep 2026. Krannich Solar Ltd UK, dissolved 2022. BayWa r.e. Solar Systems Ltd, a Liverpool L35 entity dissolved 2020. ElectricalDirect Ltd, dissolved 13 Jan 2026.
- **1 Irish supplier excluded:** Midland Battery Centre, in Co. Tipperary, which prices in EUR.

The target of 40+ verified suppliers was not quite met (38).

**North West / Merseyside presence (verified):**
- Sunsynk UK Ltd trades from Unit 8 Total Park, Widnes WA8 0GW (Liverpool City Region).
- ITS Technologies Ltd: registered office in Stockport.
- Eco Wizard Ltd: Macclesfield.
- Edmundson Electrical: head office in Knutsford.
- Toolstation stores at Birkenhead, Bootle, Liverpool (2), Southport, Speke, St Helens and Widnes (consumables only).

**Not verified:** Merseyside branches of CEF, Rexel/Denmans, YESSS and City Plumbing. Their sites blocked automated fetches or load store finders by script. **No solar-specialist wholesaler with a public price list was confirmed inside Liverpool or the Wirral.** Phase-1 buying will be by delivery, typically pallet delivery of around £120–£150 ex VAT per ≤50 panels (search snippets: Shop4Electrical, TradeSparky).

Trustpilot (opened 16 Dec 2026):

| Supplier | TrustScore | Reviews |
|---|---|---|
| TLC Direct | 4.9 | 10,994 |
| Fogstar | 4.8 | 1,057 |
| Bimble Solar | 4.7 | 146 |
| Toolstation | 4.7 | 576,062 |
| YESSS | 4.6 | 1,226 |
| Shop4Electrical | 4.6 | 1,695 |
| CEF | 4.5 | 30,358 |
| Powerland | 4.5 | 2,010 |
| City Plumbing | 3.9 | 6,196 |
| Energian | 3.3 | 10 |
| Screwfix | 2.6 | 6,276 |
| **Segen** | **2.1** | **26** |
| Trade Superstore | 2.0 | 595 |
| Midsummer Energy | no reviews | 0 |
| Wind & Sun | no reviews | 0 |
| ITS Technologies | no page (404) | – |

## 3. Component prices: UK public prices, ex VAT (from `uk_wholesale_prices_r2.csv`)

| Component | n | Lowest | Median | Study assumption | Comment |
|---|---|---|---|---|---|
| Panel 430–465 W, Tier-1 brands, all listings | 83 | £43.75 (Trina 450 W, Energian, out of stock) | £65.54 | £51.78 | |
| Panel 430–465 W, **in stock, page verified** | 30 | £58.00 (Astronergy 460 W, ITS) | **£67.37** | £51.78 | Pallet price: Jinko 440 W £49.99 at 36+ panels (Solar Trade Sales, snippet only) |
| 1-ph hybrid 3.6–3.7 kW | 24 | £516 (Sigenergy SP2 3.6, Powerland) | £805.66 | £750 | FoxESS H1-3.7: £638 (Shop4Electrical) – £826 |
| 1-ph hybrid 5 kW | 26 | £490 (Huawei L1, out of stock) | £891.18 | £896 (see finding 2) | FoxESS H1-5.0 £650–£841. SolaX X1 G4 5.0: £650 (Shop4Electrical), £663 (ITS), £696.95 (Plug In Solar). GivEnergy Gen3 5 kW £906–£1,309 |
| 1-ph hybrid 6 kW | 12 | £610 (Solis 6 kW, ITS) | £783.71 | £1,000 | FoxESS H1-6.0 £685–£892 |
| 1-ph hybrid 8 kW | 12 | £905 (FoxESS KH8, Shop4Electrical) | £1,277.50 | £1,300 | FoxESS KH8 £905–£1,138 |
| AC-coupled 3–7.5 kW | 18 | £450 (SolaX X1-FIT G4 5.0, Powerland) | £627.39 | not stated | FoxESS AC 3.7 £607 (ITS) – £741; Solis LV AC 3.6 £495 |
| LFP battery, all 2.5–16 kWh | 114 | £87.99/kWh (Fogstar ECO 16.1 kWh) | **£186/kWh** | £280/kWh | |
| LFP, FoxESS HV only | 31 | £149.66/kWh (CQ7 6.96 kWh, Shop4Electrical) | £218/kWh | £280/kWh | EP6 Plus 5.76 kWh £1,061. EP12 Plus 11.52 kWh £2,072 (ITS). EP11 £1,835 (snippet) |
| LFP, 48 V LV (Fogstar/Dyness/Pylontech) | 46 | £87.99/kWh | £140/kWh | – | Needs an LV inverter (Sunsynk, Solis LV, Luxpower); **does not work with FoxESS H1/KH** |
| Mounting, on-roof, per panel (estimated) | 5 systems | £19.66 | £28.38 | £48/panel | See method below |
| Mounting, in-roof GSE (frames only) | 2 | £47.18 (2 × £23.59, Shop4Electrical) | £54 (2 × £27, ITS) | £48/panel | Excludes flashings and side pieces |
| Per-system extras (estimated) | – | ~£166 | ~£245 | £244/system | |
| Bird mesh 30 m roll + clips | 6 | £48 (Fastensol, ITS) | ~£65 | – | |
| Backup/EPS gateway, single-phase | 4 | £482 (FoxESS EPS Box-SP, ITS, pre-order) | – | not stated | Sigenergy Gateway HomePro SP £825–£1,095 |

**Mounting estimate (estimated, method).** Per panel: 2.5 m of rail, 2 roof hooks and 2 mid clamps (portrait, 2 rails per row). Component prices are all from the sheet:
- Fastensol hooks + Clenergy rail: £19.66
- Clenergy: £26.24
- Renusol (Shop4Electrical): £28.38
- Renusol (ITS): £36.77
- Esdec ClickFit EVO (ITS): £42.60

Per-system extras: 8 end clamps, 4 rail connectors, an AC isolator (£8.95–£16.45), 50 m of 4–6 mm² PV cable (£38.81–£56.60), bird mesh (£48–£65), a generation meter (£36.75), labels (£5) and a cable entry box (£17.85–£34.17). MC4 connectors, roof flashings and the consumer-unit side are not included (not captured).

## 4. Package materials cost (ex VAT, estimated from the sheet)
Panels are priced at the verified in-stock low (£58.00) and median (£67.37). Mounting uses the low and median estimates above.

The "UK lowest" columns are **compatible builds**:
- **FoxESS build:** FoxESS hybrid + FoxESS HV battery (the study's chosen brand).
- **LV build:** Solis/Sunsynk LV hybrid + a 48 V LFP battery. Whether Fogstar works with Solis was not checked.

The China landed figure is the brief's FOB × 1.15 at 1.3158 USD/GBP: panel £42.30; inverters 3.68/5/6/8 kW £437.00/£502.55/£603.06/£804.07; LFP £126.73/kWh. UK mounting is added at the low and median estimates.

| Package | Study UK basis | UK lowest, FoxESS build | UK lowest, LV build | **UK median** | China landed (UK mounting low / median) | Saving per set from importing vs FoxESS-low / LV-low / median |
|---|---|---|---|---|---|---|
| Compact (10×440 W, 3.68 kW, 5 kWh) | £3,391.80 | £2,641.60 | £2,174.30 | **£3,103.29** | £1,856.25 / £2,022.58 | £785 / £318 / £1,081 |
| Home 5 (16 panels, 5 kW, 5 kWh) | £4,136.48 | £3,119.56 | £2,641.45 | **£3,763.31** | £2,293.57 / £2,512.22 | £826 / £348 / £1,251 |
| Home 6 (20 panels, 6 kW, 10 kWh) | £6,039.60 | £4,239.31 | £3,519.20 | **£4,967.34** | £3,275.57 / £3,529.10 | £964 / £244 / £1,438 |
| Home 8 (26 panels, 8 kW, 10 kWh) | £6,938.28 | £4,925.27 | £4,459.88 | **£6,035.63** | £3,848.36 / £4,154.21 | £1,077 / £612 / £1,881 |
| Retrofit 10 kWh + AC inverter | £2,800 + inverter (not stated) | £2,442.11 (EP11 £1,835 snippet + FoxESS AC 3.7 £607); £2,679 using the verified EP12 Plus | £1,685 (Fogstar 10 kWh £1,190 + Solis LV AC 3.6 £495) | £2,650.89 | £1,894.68 (battery landed + UK median AC; China AC FOB not stated) | £547 / –£210 / £756 |

How the components add up (low / median):

| Package | Panels | Inverter (low / FoxESS low / median) | Battery (LV low / FoxESS low / median) | Mounting + extras |
|---|---|---|---|---|
| Compact | £580 / £674 | £516 / £638 / £806 | £625 / £1,061 / £1,095 | £363 / £529 |
| Home 5 | £928 / £1,078 | £490 / £650 / £891 | £625 / £1,061 / £1,095 | £481 / £699 |
| Home 6 | £1,160 / £1,347 | £610 / £685 / £784 | £1,190 / £1,835 / £2,024 | £559 / £813 |
| Home 8 | £1,508 / £1,752 | £905 / £905 / £1,278 | £1,190 / £1,835 / £2,024 | £677 / £983 |

**Mix-weighted (30/30/25/10/5) saving per set (estimated):** ≈ **£860** against the FoxESS-low UK build. ≈ £290 against the UK LV-low build. ≈ £1,250 against the UK median.

The study's implied Phase-2 uplift is £4,988 − £3,797 = **£1,191 per job**. On UK prices a FoxESS buyer can actually get, the real gain is about 70% of that, and much less against a cheap LV build.

**On the study's UK basis:**
- It is **above the UK public median for every package**, by £289 (Compact), £373 (Home 5), £1,072 (Home 6) and £903 (Home 8).
- It is above the FoxESS-low build by £750–£2,013.
- So Phase-1 contribution is **understated**, and the benefit of switching to imports is **overstated**.

The study is too pessimistic on batteries (£280/kWh against a £186 median) and on 6 kW inverters, and too optimistic on panels (£51.78 against a £67 verified median). It also uses the wrong product for the 5 kW inverter (see finding 2).

## 5. Verdict: is importing worth it?
**Not in years 1–2, and probably only for batteries after that.**
1. Against the FoxESS-low UK build, the gross saving is about £860/set, or about £31,000 per 36-set container. The ×1.15 factor already includes the study's £9,000 freight and £750 duty. It does **not** include:
   - about £75,000 of cash tied up for each container. 36 sets is roughly 7–12 months of the forecast 34–53 installs a year.
   - import VAT cash-flow.
   - inland haulage to Liverpool, insurance and pre-shipment inspection.
   - breakage.
   - warranty and RMA handling with no UK distributor.
   - getting the exact imported models onto the MCS product list.
   - stock going obsolete as models change. FoxESS has already moved from EP11 to EP12, H1 to H1-G2 and KH, and EQ4800 to EQ5000 within this year's listings.
   None of these were costed here (not researched). A few of them could easily take £10–25k per container.
2. Against a cheap UK LV build (Solis/Sunsynk + 48 V LFP), the import saving drops to about £240–£610/set. Importing is then hard to justify at 1–2 containers a year.
3. Buying a trade account with Segen, Midsummer, CEF or Edmundson (prices not visible here) would probably narrow the gap further.
4. A smaller test fits the evidence better: **import only batteries**, which are the biggest gap. The China landed figure is £126.73/kWh against a UK median of £186 and a FoxESS median of £218. Panels, inverters and mounting would still be bought in the UK. This should be re-tested against the China and freight round-2 files.

## Key findings that change the study
1. **UK materials are cheaper than the study assumes.** The UK public median is £3,103 / £3,763 / £4,967 / £6,036 against the study's £3,392 / £4,136 / £6,040 / £6,938. The largest gaps are batteries (median **£186/kWh**, n=114; FoxESS HV median £218/kWh, against the study's £280) and the 6 kW inverter (median £784, FoxESS H1-6.0 £685, against £1,000). Phase-1 contribution per job is understated by roughly £300–£1,100 at median prices, and more with a FoxESS-low build. Source: `uk_wholesale_prices_r2.csv`, e.g. https://shop4electrical.co.uk/406-solar-inverters and https://www.itstechnologies.uk/products/465w-dmegc-n-type-double-glass-all-black-solar-panel (16 Dec 2026, ex VAT).
2. **The study's "£896 5 kW inverter" is a three-phase Sungrow SH5.0RT.** Senetic lists that exact model at £895.90 ex VAT (search snippet). UK homes need a single-phase hybrid. FoxESS H1-5.0 costs **£650** (Shop4Electrical) to £841 (Powerland); the single-phase 5 kW median is £891 (n=26). The Sungrow single-phase SH3.6RS is £1,347.07 ex VAT (Westbase, sold out), so Sungrow RS is the dearest option, not a typical one. Sources: https://www.senetic.co.uk/product/SH50RT (snippet), https://shop4electrical.co.uk/406-solar-inverters, https://westbasedirect.com/products/sh3-6rs.
3. **The panel price is optimistic.** The verified in-stock median for a 430–465 W Tier-1 panel is **£67.37** (n=30), against the study's £51.78. Only pallet pricing gets near the study figure (Jinko 440 W £49.99 at 36+, Solar Trade Sales, snippet). Midsummer warns of a further ~10–20% rise for 2026 because China removed its export VAT rebate (snippet, undated, trade supplier claim). Budget £58–£67 a panel unless buying by the pallet. Sources: https://www.powerland.co.uk/products/ja-solar-465w-n-type-double-glass-monofacial-lr-traceable-54-cell-all-black-mc4 and the panel rows in the CSV; https://midsummerwholesale.co.uk/Panel-Pricing-in-Practical-Terms (snippet).
4. **On-roof mounting is about half the study's figure.** Component pricing gives **£20–£43 a panel** (median £28) plus about £166–£245 a system, against the study's £48 a panel + £244. £48 a panel only matches **GSE in-roof** frames (£47–£54 a panel, frames only). The study should split on-roof and in-roof. Sources: Renusol, Clenergy, Fastensol, Esdec and GSE rows at Shop4Electrical (https://shop4electrical.co.uk/402-solar-panel-fixings) and ITS.
5. **Supplier and warranty risk.**
   - **GivEnergy Ltd (11571089) has been in administration since 21 Apr 2026.** An administrator's progress report was filed 3 Nov 2026 and the administration was extended on 23 Nov 2026. GivEnergy Commercial Ltd is in liquidation. The brand site is still live, and who now backs the warranty was not verified. Avoid GivEnergy as a core brand.
   - Four "suppliers" in the round-1 list are dissolved: Navitron (Sep 2026), Krannich Solar UK (2022), BayWa r.e. Solar Systems (2020), and the ElectricalDirect company (Jan 2026).
   - TradeSparky's registered office is c/o KPMG.
   - Segen, which describes itself as the UK's largest distributor, scores 2.1/5 on Trustpilot (26 reviews).
   Sources: https://find-and-update.company-information.service.gov.uk/company/11571089/filing-history and the company pages listed in the supplier CSV; https://uk.trustpilot.com/review/segen.co.uk.
6. **Importing is worth much less than the study claims.** The mix-weighted saving is about £860/set against a FoxESS UK build and about £290 against a UK LV build, compared with the study's +£1,191/job. That is before uncosted import overheads. Recommendation: stay on UK supply for Phase 1 and test a battery-only import later (see section 5). Source: the package table above (estimated).
7. **Pick one battery ecosystem; brands do not mix.** The cheapest LFP (Fogstar/Dyness 48 V, £88–£140/kWh) cannot pair with FoxESS H1/KH, which need FoxESS HV batteries at £150–£330/kWh. The study's FoxESS + Dyness pairing must be checked. Dyness HV Stack100 (£830–£986 per 5.12 kWh) is HV, but its FoxESS compatibility was not verified. Source: battery rows in the CSV.
8. **No local solar wholesaler with public prices was found in Liverpool or the Wirral.** The nearest verified are Sunsynk UK (Widnes), ITS Technologies (Stockport) and Eco Wizard (Macclesfield). Delivery is usually by pallet, at £120–£150 ex VAT per ≤50 panels (snippets). Sources: https://www.sunsynk.org/, the CH page for 08961559, and https://www.ecowizard.co.uk/.

## Gaps / not found
- **Trade-account prices** from Segen, Midsummer, CEF, Edmundson, Rexel/Denmans, City Plumbing, YESSS, Krannich EU, CCL and Alternergy. Behind logins; not attempted, per the rules.
- **Merseyside/Wirral branch lists** for CEF, Rexel/Denmans, YESSS, City Plumbing and Screwfix. The sites blocked fetches or render store finders by script. The ENF directory (Warrington and Southport distributors) is behind bot protection, so those rows are snippet-only.
- Prices still missing:
  - Sungrow SH-RS 5/6/8 kW: only the 3.6 kW at Westbase was found.
  - GivEnergy 3.6/6/8 kW: the 3.6 kW was found only at Plug In Solar (£989.98, out of stock).
  - Growatt SPH, Huawei single-phase other than the L1 5 kW.
  - Sungrow SBR, Aiko and Longi pallet prices.
  - K2 Systems rail and hooks, and Esdec ClickFit EVO full kits.
  - MC4 connectors and EPS/backup gateways other than FoxESS and Sigenergy.
- **Trustpilot** was not checked for about 25 smaller suppliers. Companies House numbers were not found for TLC Direct or Shop4Electrical.
- The **Fogstar VAT basis** is assumed, not stated on the page. Many Plug In Solar prices are for out-of-stock items and may be stale. Rows from Solar Trade Sales, Costco, TradeSparky and Senetic are search snippets only.
- **China AC-coupled inverter FOB** is not in the brief, so the retrofit China figure uses the UK AC inverter price. The import overheads listed in section 5 were not costed.
- The supplier target (40 verified) was missed at 38. The price-row target (200+) was met: 1,178 GBP rows.
