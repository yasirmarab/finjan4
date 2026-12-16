# China supplier verification and FOB benchmarks - round 2

Date: 16 Dec 2026. Public pages only; nobody contacted, no forms, no logins. Web searches used in this round: 0 (all data from opened pages). Raw pages saved in the scratchpad; extraction scripts are not part of the deliverable.
Companion table: `/home/user/finjan4/go-green-review/wave1/suppliers_china_all_r2.csv` (193 rows).

## 0. What was and was not reachable (important)
| Source | Result |
|---|---|
| InfoLink spot price (solar) https://www.infolink-group.com/spot-price/ | Opened. Week 3-9 Dec 2026 (published 9 Dec 2026). |
| InfoLink energy-storage spot price https://www.infolink-group.com/spot-price-energy-storage/ | Opened (cell prices; no residential pack price). Table date not shown in extracted text. |
| InfoLink article https://www.infolink-group.com/energy-article/pv-spot-price-20261209 | Opened (dated 9 Dec 2026 and a 2 Dec 2026 review). |
| Made-in-China search result pages (panel / hybrid inverter / home LFP battery) | Opened 16 Dec 2026; listing prices extracted. |
| Alibaba, Global Sources | Global Sources HTTP 403. Alibaba not re-opened this round (blocked/JS; R1 snippets only). |
| ENF Solar (enfsolar.com) | Blocked by Cloudflare (403). No directory or price page read. |
| pv magazine, OPIS | HTTP 403 to automated fetch. R1 figures (from search snippets) kept but flagged "not re-opened". |
| PVInsights | Connection failed (no response). |
| energy-storage.news | HTTP 403. |
| Sunsirs | Page opened but 681 bytes only (no data). |
| metal.com (SMM) | Homepage fetched, compressed/unreadable; no figures extracted. |
| MCS Product Directory (mcscertified.com/product-directory) | Page opens but is a JS shell; the product records are not in the HTML and no public API endpoint was found. NOT queryable here. |
| ENA type-test register (energynetworks.org) | HTTP 403 (Cloudflare). ena-eng.org document catalogue opens but is a search form needing JS. NOT queryable here. |

Consequence: the MCS / ENA column for every supplier reads "not checkable", not "not listed". The MCS and ENA checks remain an open task for a human with a browser (about 1 hour).

## 1. Benchmarks (all opened this round unless stated)
InfoLink, week 3-9 Dec 2026, USD/W, FOB where stated, ex-tax:
| Item | Avg (range) | Note |
|---|---|---|
| TOPCon module, Europe projects, China made, FOB | 0.113 (0.098-0.168), -1.7% w/w | utility/commercial-oriented |
| TOPCon module, export to markets outside China | 0.112 (article text) / 0.114 (2 Dec review) | |
| BC module, Europe C&I, China made, FOB | 0.129 (0.099-0.173) | |
| **BC all-black module, Europe residential, China made, FOB** | **0.190 (0.156-0.236)** | closest benchmark to the study's product |
| HJT 210 mm module | 0.110 (0.100-0.115) | |
| TOPCon module, India assembled FOB | 0.140 | |
| China domestic TOPCon distributed | RMB 0.720/W (0.67-0.76) | not export |
| TOPCon cell, China export | USD 0.041/W | cells falling, pessimistic outlook to January |
| Prismatic LFP storage cell 280/314 Ah, China, incl. VAT | RMB 0.340/Wh avg (0.315-0.365) = RMB 340/kWh | ~USD 48/kWh only if RMB ~7.1/USD (exchange rate NOT verified this round) |
| Battery-grade lithium carbonate | RMB 86,000/t (8.6 x 10,000) | |
| China ESS containers | RMB 0.48-0.84/Wh | utility, not residential |
Other months (R1, from search snippets; pages blocked, not re-opened): OPIS CMM TOPCon FOB 0.106 USD/W on 17 Nov 2026; 0.120 in Mar 2026; 0.083-0.089 in 2025 (pv magazine). sun.store EUR 0.106/Wp (Nov 2026, delivered Europe, R1).

Made-in-China listing prices (16 Dec 2026, USD, ex-VAT, incoterm not shown on search pages; MIC listing prices are normally FOB-type but this is not confirmed per listing):
- All-black panels 420-450 W: 31 listings read; headline ranges 0.06-0.15 USD/W at MOQ 4 kW to 390 kW. Typical Jinko/Trina-named all-black at MOQ 5-100 kW: 0.11-0.15 (e.g. Anhui Jingsun 0.11-0.15 MOQ 5,000 W; Anhui Kingwooh 0.115-0.123 MOQ 15,840 W; Zhongyu 0.11 MOQ 100 kW; Henan Livefun 0.09-0.12 MOQ 5 kW). Sub-0.09 offers (0.06-0.09 "Trina"/"Jinko") are almost certainly unbranded, P-type or fraudulent: do not use. Three traders quote 0.24-0.30 at 1 kW MOQ (small-lot retail premium).
- Hybrid inverters (single-phase 3-8 kW, mixed LV/HV, many off-grid): branded Deye 5-6 kW LV USD 559-689 (SunArk) and 895-966 (Hitek), Deye HV 740-1,009 (Sunsky), Solis S6-EH1P 3-8K-L-Plus 640-1,020 (Henan Livefun), Growatt 3-6 kW USD 550 MOQ 2 (Sunpal), unbranded 3.68-8 kW 300-700 (Honwin). MOQs 1-10 pcs. Several Deye listings 1,490-1,900 (three-phase/high-voltage or reseller markup).
- Home LFP packs: Justpower (Fuan) 5/10 kWh stackable 48 V USD 1,395-1,499 per piece, MOQ 2 (size/pack ambiguous, i.e. 140-300 USD/kWh); Hebei JY 10-30 kWh wall packs USD 2,079-4,222 (MOQ 50) and 291-1,493 (1-10 kWh, MOQ 1); GrenTech 10 kWh HV stack USD 510-642 (implausibly low, probably per module); Shenzhen Outputs 5/10/16 kWh stack USD 785 (size unclear). Pack prices are not comparable to the study's per-kWh figure without the pack size; treat as indicative only.

## 2. Verdict on each FOB assumption
| Study assumption | Evidence | Verdict | Recommended planning value |
|---|---|---|---|
| Panels 0.11 USD/W | InfoLink TOPCon Europe FOB 0.113; **BC all-black Europe-residential FOB 0.190 (0.156-0.236)**; MIC all-black named-brand 0.11-0.15 at 5-100 kW MOQ | OK only for generic (non-all-black) TOPCon; **too low for a residential all-black MCS-listed module**. UK wholesale in study is GBP 51.78/440 W = about GBP 0.118/W = about USD 0.155/W, which agrees with the 0.15-0.19 range | **0.15 USD/W (range 0.12-0.19)** if all-black Tier-1 with MCS paperwork; 0.12 only for non-black TOPCon. At 0.15, a 440 W panel is USD 66 = GBP 50.2 (calculated at 1.3158) before 1.15 landing, i.e. no saving against UK wholesale |
| Inverters 3.68/5/6/8 kW = 500/575/690/920 USD | Branded Deye/Solis/Growatt listings (LV hybrid 5-6 kW) 550-1,000; unbranded 300-700; no FOB for Fox ESS or SolaX opened | Plausible for Deye/Growatt/Solis-class; **not verified for Fox ESS / SolaX** (no listing opened). UK-compliant (G98/G99, MCS-listed) versions carry no proven FOB discount | Keep 500/575/690/920 as the low case; plan **560/640/760/1,000 USD** (estimated: +10-15% for UK-certified variants and small-lot terms) |
| LFP battery 145 USD/kWh | Cell RMB 340/kWh (about USD 48 at assumed 7.1). Pack listings 140-300 USD/kWh depending on size read; no branded Dyness/Pylontech FOB opened. Battery export rebate 6% to 0% on 1 Jan 2027 (R1: pv-tech/Caixin, not re-opened) | 145 is achievable for unbranded rack/wall packs at container volumes but is **exposed to the 1 Jan 2027 rebate removal (estimated +6% = about 154)** and to UN38.3/BS EN 62619 / MCS-listed battery requirements | **155-165 USD/kWh** for MCS-listable branded packs (estimated), 145 only as upside |
| Export VAT rebate | R1 sources: PV rebate abolished from 1 Apr 2026 (9% to 0); batteries 9% to 6% on 1 Apr 2026, 0% from 1 Jan 2027 (pv-tech, Caixin, pv magazine). Not re-opened this round (403) | Consistent with the Mar-2026 price step up to about 0.12 USD/W; **treat as probable, not confirmed from an opened page** | Already in current prices for PV; battery effect lands in 2027 shipments |

## 3. Shortlists (website opened = V2; MCS/ENA unverified for all)
Panels: LONGi, Jinko, Trina, Canadian Solar (CSI), AIKO (all-black ABC; MCS PV0330 certificate seen in R1), DMEGC, Huasun (HJT), Suntech, Znshine, Seraphim, Talesun, Runergy. JA Solar and Astronergy blocked bots (V1). Reseller/trader listings (Anhui Jingsun, Kingwooh, Sail Solar, Zhongyu, Henan Livefun, Enjoy Solar) give price signals only; brand authenticity unverified.
Inverters: Fox ESS, SolaX, Sungrow, Solis (Ginlong), Deye, Sunsynk (UK brand), GoodWe, Growatt, Sofar, Huawei, Hoymiles, Afore, Lux Power, SRNE, SAJ, Solplanet (all websites opened). Sigenergy site 404 at the guessed URL (exists; unverified).
Batteries: Dyness, Pylontech, BYD, BSLBATT, Seplos, Great Power, Hithium, EVE, Gotion, CALB, SVOLT, Ampace, Sunwoda (cell/pack makers; most sell via integrators only).
Mounting: Antai, Grace Solar, Mibet, Sunforson, Chiko, Kinsend (opened); Clenergy blocked; Xiamen Fasten (MCS IK0251 per R1 file name) domain guess unreachable.
BOS: only a few manufacturer sites opened (Zhejiang Benyi, Suntree, Hiconics); MIC cable/isolator vendors from R1 remain snippet-level.

## 4. Counts
193 rows: panel 68, inverter 59, battery 30, BOS 25, mounting 11. Verification: V2 website opened 82; V1 listing page or blocked-but-existing site 90; V0 not reachable / knowledge only 21. So 172 rows are at least website or listing verified (target 110 met), but only about 40-45 of those carry a price, and almost none carry an opened MCS or ENA record. Some rows are duplicate-risk traders under several names.
Note: 11 names guessed from analyst knowledge pointed to non-Chinese or wrong domains and were removed (Victron, Sol-Ark, Tigo, APsystems, Mersen, Staubli, Renusol, K2, Boviet (Vietnam/US), Sunrise Energy (unrelated), Yingfa domain for sale).

## 5. Key findings that change the study
1. The correct FOB benchmark for the study's product (all-black residential panel) is about 0.19 USD/W (0.156-0.236), not 0.11; 0.11 is the generic TOPCon price. Source: https://www.infolink-group.com/spot-price/ (week 3-9 Dec 2026, "BC All Black Module, Europe Residential, China made, FOB"). Even with TOPCon all-black from traders at 0.11-0.15, plan 0.15; the import saving on panels versus UK wholesale (GBP 0.118/W) is about nil.
2. Generic Tier-1 TOPCon FOB is confirmed at 0.112-0.114 USD/W and drifting down; cells are falling with a pessimistic January outlook, so a lower price is possible if non-black modules are acceptable. Source: https://www.infolink-group.com/energy-article/pv-spot-price-20261209
3. LFP storage cell prices are low (RMB 0.34/Wh, about USD 48/kWh at an assumed exchange rate), so the 145 USD/kWh pack figure is plausible for unbranded packs; the main risk is the battery rebate going from 6% to 0% on 1 Jan 2027 (R1-sourced) and MCS/UN38.3 compliance cost, not the cell price. Source: https://www.infolink-group.com/spot-price-energy-storage/
4. Branded Deye/Solis/Growatt single-phase hybrids list at USD 550-1,020 on Made-in-China, supporting the 500-920 inverter band only for the low end; no Fox ESS or SolaX price was found. Source: https://www.made-in-china.com/products-search/hot-china-products/Hybrid_Inverter_5kw.html (16 Dec 2026).
5. The MCS Product Directory and ENA type-test register could not be queried (JS shell / Cloudflare), so no supplier is confirmed MCS- or G98/G99-listed this round; this remains the binding gate for any import plan. Source: https://mcscertified.com/product-directory/

## 6. Gaps / not found
- MCS Product Directory and ENA type-test register results for any brand (manual browser check needed).
- ENF Solar directory/price pages, PVInsights, Sunsirs, OPIS, pv magazine, energy-storage.news, Global Sources, Alibaba: blocked or empty; their figures here are R1 snippets or absent.
- USD/RMB rate for the cell price conversion; date of the InfoLink storage table.
- Incoterm and payment terms per listing; Fox ESS / SolaX / Dyness FOB prices; UK official distributors for most brands; IEC and UN38.3 certificates (not read from any certificate page).
- UFLPA / forced-labour traceability per supplier.
- Many MIC listings are trading companies using brand names; brand authenticity unverified.
