# China mounting and BOS suppliers, freight and landed cost to Liverpool (wave 1)

Prepared 16 December 2026 by a research agent. Public sources only; no contact with any supplier, forwarder or agency; no project-specific terms were used in searches.

## Coverage and limits (read first)

- **Network limits in this session.** These hosts did not resolve from the session and were not read: www.gov.uk (incl. the UK Trade Tariff, trade-remedy notices and the 2022 aluminium taxation notice), www.trade-tariff.service.gov.uk, www.drewry.co.uk, midsummerwholesale.co.uk (MCS certificate PDF). All UK tariff and anti-dumping points below come from search-result snippets, not from the official pages. They must be verified before use. The session network needs these hosts allowed.
- **Supplier target not met with verified data.** The brief asked for at least 25 suppliers. I captured 27 candidate rows in `suppliers_china_mounting_bos.csv`, each with a source URL. Only one has any MCS certificate reference (Fasten Solar, IK0251, seen in a file name only). No row has a verified FOB price with date, Incoterm and MOQ together. Most figures are marketplace listings.
- **Freight target partly met.** Freightos FBX11 could not be read. No Liverpool-specific rate was found. Drewry's WCI does not publish a Liverpool lane.
- Forwarder list: 11 candidates (target 10). None is confirmed as Liverpool-based and DG-battery capable.

## 1. Supplier summary (China, mounting systems and BOS)

Full table: `/home/user/finjan4/go-green-review/wave1/suppliers_china_mounting_bos.csv`

| Group | Count (rows) | Notes |
|---|---|---|
| Pitched-roof / tile hook and rail makers (Xiamen-centred) | 11 | Antaisolar, Clenergy (Xiamen), Fasten Solar, Sic Solar, Grace Solar, Mibet, Egret, BSL ECO, Angels Solar, Huge Energy, Artsign |
| PV DC cable makers (TUV or IEC claims) | 7 | Cyrus, Haodong, Pntech, Sunkean, Kingwooh, Shqifan, Qianwang |
| DC isolators | 5 | Benyi, Onccy, Moreday, Gaonenggele, Wenzhou Jinhong |
| Bird mesh | 3 | Tengfei, Megan Solar, one Hebei listing |
| Other candidate | 1 | 9Sun Solar (role not confirmed) |

**Certification evidence (UK).**
- MCS 012 (pitched-roof kits): one reference found, Fasten Solar IK0251 Issue 03 dated 21.09.2023 (file name in a UK reseller folder; not opened). Source: https://midsummerwholesale.co.uk/pdfs/mcs-ik0251-issue-03-xiamen-fasten-solar-21.09.2023.pdf
- Kiwa states MCS 012 certified pitched-roof kits have been mandatory for MCS pitched-roof PV since 2 May 2016. Source: https://www.kiwa.com/en/gb/services/certification/mcs012-pitched-roof-mounting-kit-certification/
- MCS 012 Issue 3.0 became mandatory 10 May 2025 and extends to flat roofs. Source: https://reonic.com/en-gb/blog/mcs-012-solar-mounting-standard/ (vendor blog; verify against the MCS standard).
- Kseng Solar: no certificate or listing found in search. Status: not stated.
- Mibet: no MCS 012 pitched-roof certificate found. Its pitched-roof listing (MRac tile hook) makes no MCS claim.
- Antaisolar: EnFSolar datasheet 881 lists a pitched-roof product but says it is no longer manufactured. No MCS certificate found. Source: https://www.enfsolar.com/pv/mounting-system-datasheet/881
- BS EN 1991 wind and snow evidence: none found for a named Chinese pitched-roof maker. Supplier listings quote wind and snow figures (e.g. Huge Energy 216 km/h, 2.4 kN/m2) with no BS EN standard cited. One TUV certificate cites Eurocodes (EN 1991-1-3, EN 1991-1-4). Snow and wind zones are site-specific, so a UK engineer must check the UK National Annex. Source for UK standards framing: https://www.designingbuildings.co.uk/wiki/Wind_loads_on_roof-mounted_photovoltaic_and_solar_thermal_systems_DG_489 (search result URL).

**Prices (listed, not verified as FOB quotes).**

| Supplier | Item | Listed price | MOQ | Source |
|---|---|---|---|---|
| Sic Solar | Tile roof hook | USD 2.80 per piece (Alibaba listing) | 100 pcs | https://sic-solar.en.alibaba.com/company_profile.html |
| Egret Solar | L-foot bracket | USD 0.28-0.30 (unit basis not stated) | 50 sets | https://egretsolar.en.alibaba.com/company_profile.html |
| Egret Solar | Tile roof hook | USD 0.32-0.35 (unit basis not stated) | 500 pcs | same |
| Tengfei | PVC bird mesh kit | USD 6.23-9.58 | 50 rolls | https://tf-mesh.en.alibaba.com/videoshow.html?d_type=cv |
| Hebei (unnamed) | Black PVC bird mesh | USD 15.50-18.50 per roll | 500 rolls | https://china.org.ru/product/1600799797861 |
| Xiamen BSL ECO | Tile hook kit | EUR 0.0153 per Wp (no source URL captured, withheld) | 100+ | not sourced |
| Xiamen Angels Solar | Tile hook / mini-rail | EUR 0.0158 / 0.0154 per Wp (no source URL captured, withheld) | not stated | not sourced |

Per-Wp figures from EnFSolar-type marketplace summaries are not usable as FOB per piece. Stainless bird mesh (304 or 316) is available, but no reliable stainless price was found. Source for context: several listings, see CSV.

## 2. Freight, import and landed cost (China to Liverpool)

Conversion: GBP = USD / 1.3158 (brief rule). Each figure below keeps its original currency.

### 2a. Rate benchmarks

| Item | Original figure | GBP (converted) | Date | Source | VAT / basis |
|---|---|---|---|---|---|
| Xeneta market average spot, Far East to North Europe, 40ft | USD 4,043 per FEU | GBP 3,073 | 10 Dec 2026 | https://www.ajot.com/news/xeneta-weekly-ocean-container-shipping-market-update-december-11-2026 | Spot, ocean only |
| SINO Shipping desk, North Europe 40GP | USD 3,950 | GBP 3,002 | 1 Dec 2026 | https://www.sino-shipping.com/lane-tracker/story/2026-12/ | Quote desk; basis not stated |
| Drewry WCI Shanghai to Rotterdam (Feb 2026 update) | USD 2,127 | GBP 1,617 | Feb 2026 | https://www.drewry.co.uk/WCI (page not read; figure from search) | CY to CY, no inland |
| Drewry WCI Shanghai to Rotterdam (undated page) | USD 3,485 | GBP 2,649 | date not stated | same | Date unknown; do not rely |
| Drewry WCI composite | USD 4,500 | GBP 3,420 | 17 Sep 2026 | https://www.drewry.co.uk/WCI (search result) | Composite, not Liverpool |
| Xeneta trend | USD 3,839 (3 Dec), USD 2,862 (mid-Jan 2026), USD 3,698 (late Oct 2026) | - | 2026 | https://www.xeneta.com/news/xeneta-weekly-ocean-container-market-update-17.01.26 | Context |
| Liverpool-specific 40HC or 20GP rate | not stated | not stated | - | - | Not found |
| 20GP rate | not stated | not stated | - | - | Not found |
| Freightos FBX11 China to North Europe | not stated (page loaded without data) | - | - | https://www.freightos.com/enterprise/terminal/fbx-11-china-to-northern-europe/ | Not read |

Note: Liverpool is usually served via a North Europe or Felixstowe transshipment. Rotterdam or North Europe benchmarks are proxies, not Liverpool rates. Surcharges (BAF, PSS, DG) are not in these figures.

### 2b. Transit and Red Sea

- Shanghai to Liverpool port-to-port: working figure 35-45 days (estimated). Sources: 33-40 day table and 40-45 day guide, cited in search summary (https://www.shipafreight.com/tradelane/china-to-uk/); Flexport quote 32-35 days (expired, https://www.flexport.com/rates/zhongshan-guangdong_province-china/liverpool-uk); Fluent Cargo outlier 74 days via transshipment (https://fluentcargo.com/routes/shanghai-cn/liverpool-gb).
- Red Sea 2026: Maersk and Hapag-Lloyd said in mid-September 2026 they would resume Suez sailings on four joint routes. Al Jazeera (5 Dec 2026) reports Bab al-Mandeb traffic at its highest since Dec 2023, with about 35% of Asia-Europe sailings using the Red Sea by September, and a 29 Nov Houthi threat to Saudi ports (https://www.aljazeera.com/amp/news/2026/12/5/how-are-ships-getting-through-bab-al-mandeb-despite-houthi-threat). Xeneta reports Far East to North Europe schedule reliability at 6.4% December to date (https://www.ajot.com/news/xeneta-weekly-ocean-container-shipping-market-update-december-11-2026). Full carrier return expected by Q1 2027 (Seatrade headline, https://www.seatrade-maritime.com/containers/full-suez-return-for-container-carriers-expected-by-q1-2027). Status is uneven; verify with carriers.

### 2c. Dangerous goods (UN3480 lithium-ion, Class 9)

- Singapore transshipment DG handling charges for UN3480 and other battery UN numbers. ONE advisory says immediate effect; Portcast says effective 3 Aug 2026. Amount: not stated. Sources: https://www.portcast.io/carrier-advisories/one-dg-handling-surcharge-bbf5 and https://container-news.com/one-announces-new-dangerous-goods-charges-for-singapore-transshipments/
- DHL Sep 2026 customer advisory: battery declaration mandatory, incomplete documents can delay booking. Source: https://www.dhl.com/content/dam/dhl/global/dhl-global-forwarding/documents/pdf/dhl-dgf-customer%20advisory-mandatory-battery-declaration-25September2026.pdf
- Ningbo port DG lithium document submission (ONE, Nov 2025): https://us.one-line.com/news/new-document-submission-dg-lithium-batteries-ningbo-port
- China use-qualification inspection for packed batteries is mandatory for DG booking (forwarder guide). Source: https://www.sino-shipping.com/regulation-batteries-shipments-from-china/
- DG surcharge per container for UN3480: **not stated**.

### 2d. Insurance, inspection, customs, port, haulage

| Cost item | Figure | Source | Status |
|---|---|---|---|
| Marine cargo insurance (ICC A) | 0.1%-0.5% of cargo value (UK forwarder); 0.15%-0.60% for FCL (China-UK guide); 0.3%-0.7% all-risk (other guide) | https://www.sino-shipping.com/cargo-services-from-china/insurance/how-to-calculate-your-cargo-insurance-premium/ ; https://www.logrock.com/uncategorized/marine-cargo-insurance-rates/ | Vendor claims, not insurer quotes |
| Pre-shipment inspection (SGS, QIMA, V-Trust) | USD 180-350 per man-day (sourcing guides); planning range USD 250-400 per man-day; QIMA from USD 309 per man-day Zone A (self-conflicting) | https://www.sino-shipping.com/cargo-services-from-china/inspection/third-party-inspection-companies-sgs-bureau-veritas/ ; https://qualityinspection.org/inspection-china-cost/ | Estimate, no official SGS or QIMA rate card found |
| UK customs broker fee per declaration | GBP 100-200 | secondary guide (no URL verified) | Unverified; HMRC publishes no per-entry fee |
| Liverpool port charges (Maersk UK import, Jan 2026 schedule) | Entry GBP 26.93; ISPS/security GBP 68.27; infrastructure GBP 21.24; inventory GBP 1.93 (sum GBP 118.37) | https://www.maersk.com/news/articles/2025/12/24/uk-import-port-charges-effective-jan-2026 (snippet, not opened) | Carrier schedule; confirm per-box basis |
| Peel Ports Liverpool common user charge | GBP 144.43 per ISO container (in-profile, 2026 schedule, snippet) | https://www.peelports.com/media/vhuot31c/2026-common-user-charges-for-l2-ver-2.pdf | Basis unclear |
| Terminal handling charge (THC), Liverpool 40ft | GBP 215 per container (forwarder tariff, location ambiguous) | https://explore.forto.com/hubfs/General%20tariff/2026/July%202026/Q3%20General%20Tariff%20_%20UK_valid%20until%202026-09-30.pdf | Not confirmed for Liverpool |
| Haulage Liverpool port to warehouse, 40ft | not stated | - | Not found |
| Demurrage and detention | not stated | - | Not found |

### 2e. UK tariff and trade remedies

| HS code | Product | UK third-country duty | Source and status | Other |
|---|---|---|---|---|
| 8541.43 | PV modules | 0% (aggregator sites; official Trade Tariff page not reached) | https://tariffschart.com/tariff-rates/united-kingdom/hs/854143 (unverified) | PV modules from China: UK anti-dumping duties on crystalline silicon PV modules and cells (ADD 2188, 2233, 2292) appear on gov.uk; current status not verified. One gov.uk page reportedly states AD 53.4% and CVD 11.5% apply if the origin invoice is not presented (snippet). **Verify before assuming 0%.** Sources: https://www.gov.uk/government/publications/imports-of-crystalline-silicon-photovoltaic-modules-and-cells-anti-dumping-duty-2233 ; https://www.gov.uk/government/publications/solar-panels-and-cells-originating-or-consigned-from-china-malaysia-and-taiwan-anti-dumping-duty-2292/solar-panels-and-cells-originating-or-consigned-from-china-malaysia-and-taiwan-anti-dumping-duty-2292 |
| 8504.40 | Inverters (static converters) | not stated (not reached) | - | - |
| 8507.60 | Li-ion batteries | not stated (not reached) | - | - |
| 7616 / 7610 | Aluminium articles / structures (mounting) | not stated (not reached) | - | Anti-dumping duty on certain aluminium extrusions from China, in force since Dec 2022: definitive 15.6% (Press Metal), 11.4% (Haomei), 15.4% (non-sampled cooperators); exemption where maximum cross-section exceeds 310 mm. The "all other exporters" rate is not stated in the snippets. A 2026 report of up to 29% (The Standard, date unclear) is unverified. Source: https://www.gov.uk/government/publications/trade-remedies-notices-anti-dumping-duty-on-certain-aluminium-extrusions-from-china/taxation-notice-202211-definitive-anti-dumping-duties-on-certain-aluminium-extrusions-originating-from-china (not opened) |

Status of the aluminium duty for mounting rails depends on whether the rails are extruded profiles and on their CN heading. Needs a customs classification check.

### 2f. Landed-cost comparison with the study (per 40HC)

Study (v12): FOB GBP 65,010 + GBP 9,000 freight/inspection/clearance + GBP 750 duty; landing factor 1.15 applied. Study landed = (65,010 + 9,000 + 750) x 1.15 = **GBP 85,974**.

Bottom-up estimate from the sources above (estimated, GBP):

| Line | Low | High | Basis |
|---|---|---|---|
| Ocean freight 40HC | 1,617 | 3,073 | Feb 2026 Rotterdam (low, stale) to Xeneta 10 Dec 2026 (high) |
| Pre-shipment inspection, 1-2 man-days | 190 | 608 | USD 250-800 per the estimate above |
| UK clearance (broker) | 100 | 200 | Unverified secondary range |
| Marine insurance on ~GBP 74,900 insured value | 75 | 524 | 0.1%-0.7%, estimated |
| Liverpool port charges (carrier schedule) | 118 | 118 | Maersk Jan 2026 snippet |
| THC | 0 | 215 | Forto tariff, location unconfirmed |
| DG surcharge, UN3480 | not stated | not stated | Not found |
| Haulage Liverpool | not stated | not stated | Not found |
| Subtotal (before duty and unquantified items) | 2,100 | 4,738 | |
| Duty (8541.43 at 0% if verified; aluminium AD if extrusions; batteries and inverters not stated) | 0 | not stated | Unverified |
| Landed (FOB + subtotal, no landing factor) | 67,110 | 69,748 | |
| With study's 1.15 factor | 77,177 | 80,210 | Factor itself unsourced; applies to total |

Verdict: the study's GBP 9,000 freight-plus-clearance and GBP 750 duty cannot be reproduced from public sources for the lines identified. Identifiable costs total roughly GBP 2,100-4,700 per 40HC. The gap could be haulage, DG surcharges, demurrage or contingency, but the study does not itemise these. The 1.15 landing factor is unsourced and, if applied to a total that already contains freight, may double-count. The GBP 750 duty is only plausible if the goods are 0%-rated battery, inverter and panel lines (not verified) and the aluminium AD does not apply. Ask for an itemised study build-up.

## 3. Verdict on the study's assumptions

1. Freight and clearance GBP 9,000: **not supported as an itemised figure.** Public rates point lower (about GBP 2,100-4,700 identifiable). Haulage and DG costs are the unknowns and could close the gap.
2. Duty GBP 750: **unverified.** The aluminium AD (in force since 2022) and the China PV AD measures could make duty materially higher for the relevant lines. Official tariff pages must be checked.
3. Landing factor 1.15: **unsourced.** Apply itemised costs instead.
4. Transit: 35-45 days port-to-port, plus Liverpool inland. The study's timing (May 2027 start, Phase 2 imports) should allow for this plus clearance and any DG documentation delays.
5. Mounting from UK wholesale (study) vs China: Chinese mounting is cheap per piece, but MCS 012 certification of each specific product must be checked before use on an MCS job. Only one reference found so far.

## 4. Freight forwarders and customs brokers (China to Liverpool)

Full list: `/home/user/finjan4/go-green-review/wave1/freight_forwarders.csv` (11 rows). Summary:

| Company | Website | DG batteries evidence |
|---|---|---|
| Kuehne+Nagel Liverpool | https://uk.kuehne-nagel.com/-/kuehne-nagel-liverpool | Not stated |
| Tudor Freight | https://customs.tudorfreight.com/dangerous-goods-shipping/ | IMDG shipments; batteries not stated |
| Forest Leopard | https://forestleopard.com/knowledgedetail/Shipping-from-China-to-Liverpo | Not stated |
| Sino-Shipping | https://www.sino-shipping.com | Battery export guidance published |
| Good Hope Freight | https://goodhopefreight.com/dg/lithium-battery.html | Lithium DG pages (content claim) |
| Fluent Cargo | https://fluentcargo.com | Not stated |
| Flexport | https://www.flexport.com | Not stated |
| DP World (route page) | https://www.dpworld.com/en/freight-routes/china-to-united-kingdom | Not stated (operator) |
| Forto | https://explore.forto.com | Not stated |
| Shipafreight | https://www.shipafreight.com | Not stated (marketplace) |
| HongOcean | https://hongocean.com | Not stated |

Several of these are marketing or lead-generation sites. None was confirmed as Liverpool-based DG-battery capable. Before contacting any, verify credentials (IMDG training, battery shipment experience, UK customs broker status). Do not contact anyone under this brief.

## Key findings that change the study

1. **Freight cost is not reproducible from public data at GBP 9,000.** Xeneta puts Far East to North Europe spot at USD 4,043 per FEU on 10 Dec 2026 (about GBP 3,073). Identifiable add-ons (inspection, insurance, broker, Liverpool port) total about GBP 2,100-4,700 per 40HC. Haulage and DG surcharges are missing, so the study needs an itemised build-up. Sources: https://www.ajot.com/news/xeneta-weekly-ocean-container-shipping-market-update-december-11-2026 ; https://www.maersk.com/news/articles/2025/12/24/uk-import-port-charges-effective-jan-2026
2. **UK anti-dumping duty on Chinese aluminium extrusions has applied since Dec 2022** (15.6%, 11.4%, 15.4% for named or cooperating exporters; exemption above 310 mm cross-section). Mounting rails made from extrusions may be in scope, which the study's GBP 750 duty does not reflect. Source (snippet, verify on gov.uk): https://www.gov.uk/government/publications/trade-remedies-notices-anti-dumping-duty-on-certain-aluminium-extrusions-from-china/taxation-notice-202211-definitive-anti-dumping-duties-on-certain-aluminium-extrusions-originating-from-china
3. **UK AD measures on Chinese PV modules and cells** (ADD 2188, 2233, 2292) may apply to panels from China. The 0% HS 8541.43 rate is an aggregator figure, not verified. If panels are China-origin, the duty could be far above the study. Source: https://www.gov.uk/government/publications/solar-panels-and-cells-originating-or-consigned-from-china-malaysia-and-taiwan-anti-dumping-duty-2292/solar-panels-and-cells-originating-or-consigned-from-china-malaysia-and-taiwan-anti-dumping-duty-2292
4. **Battery shipping compliance adds cost and time.** UN3480 needs DG documentation, the China use-qualification inspection, and battery declarations. Singapore transshipment DG handling charges were introduced in 2026 (amount and date conflicting). Source: https://www.portcast.io/carrier-advisories/one-dg-handling-surcharge-bbf5
5. **Chinese mounting systems: MCS 012 evidence is thin.** Of 27 candidates, only one has an MCS reference seen (Fasten Solar IK0251, unopened). No supplier has verified BS EN 1991 wind and snow evidence. Any China-sourced racking needs its own MCS certificate and UK engineer sign-off before use. Source: https://midsummerwholesale.co.uk/pdfs/mcs-ik0251-issue-03-xiamen-fasten-solar-21.09.2023.pdf

## Gaps / not found

- Official UK Trade Tariff rates for 8541.43, 8504.40, 8507.60, 7616, 7610, and the "all other" aluminium AD rate: not reached (host blocked). Needs allowlisting of www.trade-tariff.service.gov.uk and www.gov.uk.
- Current UK trade-remedy status for China PV modules (ADD 2188/2233/2292) and whether any 2026 aluminium review exists: not verified.
- Drewry WCI page and Liverpool lane: not reached; WCI has no Liverpool route. Freightos FBX11 figure: not found.
- Liverpool-specific 40HC and 20GP spot rates: not found.
- DG surcharge per UN3480 container: not stated.
- Haulage Liverpool port to Wirral or warehouse: not stated.
- Demurrage and detention: not stated.
- Marine insurance: only vendor-claim ranges; no insurer quote.
- Inspection: no SGS, QIMA or V-Trust rate card; only sourcing-guide ranges.
- UK customs broker fees: no HMRC source; GBP 100-200 is a secondary claim.
- Suppliers: 25 target not met with verified FOB, MOQ and certification data together. Kseng Solar: no data found. Mibet MCS: not found. BS EN 1991 test evidence from any named Chinese maker: not found.
- MC4 connector makers: not searched; no data.
- DC isolator MCS-certified Chinese makers: none found.
- Stainless bird-mesh reliable pricing: not found.
