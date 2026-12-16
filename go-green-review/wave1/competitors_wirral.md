# Wirral solar PV / battery installer census (Wave 1)

Date: 16 December 2026. Written to the BRIEF.md rules (public sources, generic queries only, "not stated" where missing).

## 1. Method and critical limitations (read first)

- Tools available: web search only (snippet level). Direct page fetches to MCS, Checkatrade, TrustATrader, Which?, Renewable Energy Hub, Companies House and company sites all failed (hosts not allowed in this session: `getaddrinfo ENOTFOUND`). The shared search budget then ran out after about 30 searches here.
- Consequence: **no MCS register entry, no MCS certificate number, and no Companies House record was verified at source.** Every accreditation is "claimed only" (directory or company text seen in a search summary). Companies House data for 4 firms comes from search-result summaries of Companies House/Endole pages, not from opening the register.
- Queries were generic (area + "solar installer"); no project details were used.
- 44 distinct companies are in the CSV plus 2 Liverpool-based firms flagged `X` (excluded from the count). Tiers:
  - **A (14 rows)**: a listing places the base on the Wirral (CH41-CH63) or Ellesmere Port.
  - **B (16 rows)**: regional firm (Chester/Cheshire/Flintshire/Wrexham/Merseyside) with a claimed or plausible Wirral reach.
  - **C (14 rows)**: appeared in Wirral/Ellesmere Port/Merseyside directory searches; base and coverage not confirmed. Treat as weak candidates.
- The 35-company target is met only by counting tier C. **Confirmed Wirral-serving with explicit evidence is about 18 (A plus the B firms with explicit Wirral claims).** The rest need a fetch-enabled re-run.
- Directory counts (Rated People "49 specialists" in both Wallasey and Neston; BestBuilders "95+" in Birkenhead) are lead-generation marketing numbers and were not used. Checkatrade's Merseyside solar category showed only 4 approved installers.

## 2. Counts

| Item | Count |
|---|---|
| Distinct companies in CSV (excl. Liverpool-flagged) | 44 |
| Tier A (Wirral/Ellesmere Port base) | 14 |
| Tier B (regional, Wirral claimed/plausible) | 16 |
| Tier C (unconfirmed coverage) | 14 |
| With a Companies House number captured | 6 (GENr8, Smart Energi, E-Verve, SolarTech, Atlantic, Domelec) |
| With any published price | 0 company-specific (see section 3) |
| MCS verified on register | 0 |

## 3. Prices (normalised)

No Wirral installer in the evidence published an itemised price. Only directory and aggregator ranges were found. All below are directory or third-party figures, VAT status not stated unless noted, and mostly undated.

| Source | System | Price | £/kWp (estimated: price / kWp) | Notes |
|---|---|---|---|---|
| BizHub365 Wirral pricing guide (directory, undated; Ellesmere Port page cites 2024) | 6 kW PV (16-20 panels), no battery | £8,000-£11,000 | £1,333-£1,833 | Directory estimate, not a quote. https://www.bizhub365.com/find/solar-panel-installer/wirral/cost/ |
| same | + battery 5-10 kWh | +£3,500-£7,000 | n/a | Adding the ranges gives £11,500-£18,000 with battery = £1,917-£3,000/kWp (estimated, assumes 6 kWp) |
| BizHub365 Ellesmere Port page | typical domestic | £4,500-£12,000+ | not computable | 2024 pricing |
| Checkatrade listing (installer not identified in snippet) | 5 kWh battery retrofit | from £3,500 per job | £700/kWh (estimated) | https://www.checkatrade.com/trades/rtsolarlimited/ |
| Unnamed installer page (location unknown, not confirmed Wirral) | 6 kW + 5.12 kWh battery | from £10,874 | £1,812 (estimated, assumes 6 kWp) | Seen in search summary only |
| Sunsave (national supplier; MCS-data average, Liverpool) | 4.5 kWp, no battery | £7,154 | £1,590 | https://www.sunsave.energy/solar-panels-advice/cities-and-regions/liverpool |

Conflict with the study: the study's market medians with battery (Compact £9,885, Home 5 £12,565, Home 6 £16,513, Home 8 £17,950) cannot be confirmed or refuted from this wave; the only Wirral-labelled range (BizHub365) brackets them but is a low-quality directory estimate. No Wirral installer-level price was found, so the "7 publishing prices" count cannot be tested here.

## 4. Patterns (limited by evidence)

- **Sizes and brands**: not stated for almost every firm; only Peninsula Solar lists Jinko panels (ENF). Panel warranty claim of 25y, inverter 10y, workmanship 2y appears for Applegarth and Conscious Energy (aggregator text, not company-confirmed). Brands, finance and install counts: not found.
- **Reviews** (platform, rating, count; all small samples): Which? Trusted Traders - Atlantic Renewables 4.9/30, SolarTech 4.9/37, Smart Energi 5.0/15, PV Solar Installers 4.9/17, HSB Renewable 5.0/10, UPS Solar 5.0/10, Domelec 5.0/3. Trustpilot - Greentech Renewables 4.9/130 (coverage unclear), Atlantic ~32 reviews, GENr8 4.0/6, Conscious Energy 4.4/39 (Liverpool). Checkatrade - TB Electrics 10/93, Power Volt Energy 10/5, Electrifyd 26 reviews but none in 12 months. Houzz/directory - Applegarth about 4/5 from 17. Ratings cluster at 4.4-5.0, so rating alone does not discriminate; review volume does.
- **Churn / age**: Smart Energi incorporated 22 Nov 2021 (renamed from Skyline Solar Systems Ltd in Feb 2022). E-Verve 18 Oct 2018 (Endole). GENr8 15 Dec 2010. Applegarth said to date from 2010. Heat Electric Northwest 2013. Rainshield Roofing & Building began trading 2025 (roofer, solar not shown). A "Smart Energy Solar Ltd" (12074286, different firm) dissolved March 2026, a reminder that name-alike companies are common. A systematic newly-incorporated/dissolved scan was not possible without Companies House access.
- **Structure**: the local base is small electricians/roofers with solar side lines (Winstanley, LPM, Homelands, Mercury, Wirral Electrical, Wirral Roofing & Solar) plus 5-6 MCS-claiming specialists. Several regional firms (E-Verve, Alliant, Allbrite) run dedicated Wirral landing pages, so Wirral SEO is contested.
- **Directories**: the Wirral lists on Checkatrade (Hoylake 9, Heswall battery 9) and TrustATrader show listings that overlap heavily with the firms above; total unique solar-active local firms is probably well under 60.

## 5. Ten strongest competitors (judged on available evidence; low confidence)

1. **E-Verve Energy Ltd** - dedicated Wirral page; claims MCS, NAPIT, RECC, OZEV; appears on Which?, TrustATrader (Moreton); installs with Tesla battery. Status record in Endole is ambiguous, check.
2. **SolarTech Installations Ltd** - Which? 4.9 from 37 reviews; claims MCS since 2011; says it covers the Wirral.
3. **Atlantic Renewables Ltd** - Which? 4.9/30 and Trustpilot ~32; claims MCS; Altrincham base, Wirral reach unconfirmed.
4. **Applegarth Engineering Ltd** - Birkenhead; NICEIC + NAPIT/MCS claimed; since 2010; about 4/5 over 17 reviews; full solar/battery/EV offer.
5. **GENr8 Renewable Energy Ltd** - Moreton; Companies House active since 2010; whole-Wirral coverage; but only 6 Trustpilot reviews, some possibly misattributed.
6. **Smart Energi Ltd** - Which? 5.0/15; claims Wirral; young (2021).
7. **Allbrite UK Ltd** - explicit Wirral/Merseyside/Chester coverage from Mold.
8. **Alliant Energy Ltd** - MCS-claiming, Wirral landing page covering CH46.
9. **TB Electrics** - Checkatrade 10/93 (strongest review volume locally); solar scope and MCS to be confirmed.
10. **Greentech Renewables** - Trustpilot 4.9/130 if it serves the area; coverage unconfirmed. (Conscious Energy, Liverpool, is the next-strongest and belongs to the Liverpool agent.)

## 6. Key findings that change the study

1. The local installer field is dominated by small firms with sparse published pricing; no Wirral firm published a verifiable itemised price in the evidence collected (BizHub365 directory ranges only). The study's price medians remain untested by this wave. Source: sections 3 above, https://www.bizhub365.com/find/solar-panel-installer/wirral/cost/
2. At least 3 regional specialists (E-Verve, SolarTech, Atlantic) hold 30-37 Which?/Trustpilot reviews at 4.9, setting a review benchmark that a new entrant with no reviews, no MCS and no track record cannot match before 2028. Sources: https://trustedtraders.which.co.uk/businesses/solartech-installations-ltd , https://trustedtraders.which.co.uk/businesses/atlantic-renewables-ltd/
3. Wirral-based competitors (Applegarth, GENr8) have operated since about 2010, i.e. 15+ years of local reputation; Applegarth also holds NICEIC and NAPIT credentials the study's owner lacks. Sources: https://find-and-update.company-information.service.gov.uk/company/07469859 , https://www.houzz.co.uk/pro/inbox52/applegarth-engineering-ltd
4. Wirral Solar Together (council scheme) exists and sits alongside the firms above, adding price pressure. Source: https://wirral.gov.uk/housing/help-your-home/energy-efficiency/solar-panel-scheme-solar-together
5. Evidence quality: 0 MCS claims verified; the study's "~15 local installers" cannot be rejected, but this census lists about 18 explicitly Wirral-serving firms and 44 candidates in total, indicating a broader field (with the caveat that many tier C entries are unconfirmed).

## 7. Gaps / not found

- Official MCS register entries and certificate numbers for every firm (MCS site not reachable).
- Companies House: accounts type, employee counts, current status for most firms; churn scan (dissolved/newly incorporated) not performed. Endole data for E-Verve (status ambiguous) and SolarTech (company number link) needs checking.
- Company-specific prices (kWp, kWh, VAT, date), finance, brands, installs claimed: not found for nearly all firms.
- Base towns for tiers B/C; Wirral coverage for Atlantic, Horizon, HSB, Mara, JCW, Greentech, Contact Solar and all tier C firms.
- Trustpilot/Google/Yell/Rated People/MyBuilder per-firm ratings for tier A firms; Checkatrade ratings for esolar.
- Roofing firms doing solar: only Wirral Roofing & Solar identified; Ainscough, Element, Varney roofers showed no solar offer.
- Recommended: re-run with fetch access allowed to mcscertified.com, find-and-update.company-information.service.gov.uk, checkatrade.com, trustatrader.com, trustedtraders.which.co.uk, renewableenergyhub.co.uk, and ~30 more searches.
