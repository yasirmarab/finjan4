# Wave 1 (Round 2): Demand and sales-volume check, Liverpool and Wirral domestic solar + battery

Prepared 16 December 2026. Complete replacement of the round-1 file. Public sources only; no one contacted; no project names in any query. Raw files were downloaded to the session scratchpad and parsed with python (`openpyxl`, `csv`). Status labels: **verified (file opened and parsed)**, **verified (page opened)**, **search snippet only**, **not stated**.

## 0. Sources actually opened (all accessed 16 Dec 2026)

| ID | Source | URL | Status |
|---|---|---|---|
| S1 | DESNZ, Solar photovoltaics deployment (ET 6.3, data to Oct 2026, published 26 Nov 2026; Tables 1, 3, 4) | https://assets.publishing.service.gov.uk/media/6b06afbedd1c746a6c9dbe61/ET_6.3_SOLAR_PV_NOV_26.xlsx (linked from https://www.gov.uk/government/statistics/energy-trends-section-6-renewables) | verified (parsed) |
| S2 | DESNZ, Renewable electricity by local authority 2014 to 2025 (sites and MW per LA, end-year) | https://assets.publishing.service.gov.uk/media/6aba6ebafe72ed1e2b02f151/Renewable_electricity_by_local_authority_2014_2025.xlsx (linked from https://www.gov.uk/government/statistics/regional-renewable-statistics, published 29 Sep 2026) | verified (parsed) |
| S3 | DESNZ, MCS certified domestic battery installation statistics (Apr 2024 to Mar 2026, published 28 May 2026; official statistics in development) | https://assets.publishing.service.gov.uk/media/6a15faac5e28c5cac81cf144/MCS_domestic_retrofit_battery_installations_2025_2026.xlsx | verified (parsed) |
| S4 | ONS Census 2021 via Nomis API: TS054-type tenure (NM_2072_1), TS044 accommodation type (NM_2062_1), RM003 accommodation type x tenure (NM_2103_1) | https://www.nomisweb.co.uk/api/v01/dataset/NM_2103_1.data.csv?geography=E08000012,E08000015 (and NM_2072_1, NM_2062_1) | verified (parsed) |
| S5 | MCS, The 2026 Low Carbon Landscape so far (H1 2026) | https://mcscertified.com/low-carbon-landscape-2026/ | verified (page opened) |
| S6 | MCS, The 2025 Low Carbon Landscape | https://mcscertified.com/the-2025-low-carbon-landscape/ | verified (page opened) |
| S7 | MCS, "MCS hits record number of certified contractors", 5 Mar 2025 | https://mcscertified.com/mcs-hits-record-number-of-certified-contractors/ | verified (page opened) |
| S8 | MCS Data Dashboard | https://datadashboard.mcscertified.com/ | **not readable**: Blazor (server-rendered, websocket) app; page returns "An unhandled error has occurred" to a plain HTTP client; no public JSON endpoint found. Dashboard figures therefore not extracted. |
| S9 | Powering Homes (third-party statistics aggregator, not primary), MCS installation statistics page, last checked 7 Oct 2026 | https://poweringhomes.co.uk/statistics/mcs-installation-statistics/ | page opened; secondary, used only for the July 2026 contractor count |
| S10 | EPC open data (epc.opendatacommunities.org / get-energy-performance-data service) | not opened | **not accessed**: bulk download requires registration (forbidden by round-2 rules). Not stated. |

Search budget used: 1 of 10 web searches (contractor counts). Caveat on all DESNZ monthly figures: provisional, revised each month; I derive monthly installs as the difference in cumulative counts between consecutive months in the Oct 2026 workbook, so they reflect the latest revision, not the figures originally published.

---

## 1. DESNZ solar PV deployment: Liverpool, Wirral and neighbours

### 1a. Which table the "local authority" data is in (important)
- The monthly deployment workbook (S1) does **not** contain a local-authority table. It has Table 3 (domestic installs by **parliamentary constituency**, cumulative, latest month plus the previous month only) and Table 4 (by region). There is no time series by constituency.
- Local-authority sites and capacity by year are in the annual **Regional Renewable Statistics** workbook (S2), end of year 2014 to 2025, all solar PV sites (domestic and non-domestic, cumulative). Year-end sites are therefore stock figures; "installs in a year" below are the **change in stock** (estimated by me, method: end-year sites minus prior end-year sites; includes any back-revisions).
- 2026 year-to-date by local authority is **not published**. I give the North West regional series and the constituency snapshot instead, and an estimate (section 1d).

### 1b. Local authority table (S2; sites = Solar PV sites at end of year; capacity MW; verified, parsed)

| Authority | Sites 2022 | 2023 | 2024 | 2025 | Add 2023 | Add 2024 | Add 2025 | Growth in adds 25 v 24 | Cap MW 2023 | 2024 | 2025 | kW/site 2025 | Households | Sites per hh 2025 | Adds per 1,000 hh 2025 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Liverpool | 4,859 | 5,632 | 6,916 | 8,074 | 773 | 1,284 | 1,158 | -10% | 24.2 | 28.4 | 32.9 | 4.08 | 207,500 | 3.9% | 5.6 |
| Wirral | 3,311 | 4,242 | 4,739 | 5,382 | 931 | 497 | 643 | +29% | 17.3 | 20.2 | 23.8 | 4.42 | 143,300 | 3.8% | 4.5 |
| Sefton | 2,374 | 2,796 | 3,272 | 3,964 | 422 | 476 | 692 | +45% | 13.8 | 15.9 | 19.0 | 4.80 | 123,100 | 3.2% | 5.6 |
| Knowsley | 3,793 | 4,532 | 4,826 | 5,272 | 739 | 294 | 446 | +52% | 16.6 | 17.7 | 19.4 | 3.68 | 66,100 | 8.0% | 6.7 |
| St. Helens | 2,586 | 3,001 | 3,211 | 3,621 | 415 | 210 | 410 | +95% | 14.9 | 15.9 | 17.5 | 4.83 | 81,000 | 4.5% | 5.1 |
| Halton | 1,566 | 2,014 | 2,260 | 2,733 | 448 | 246 | 473 | +92% | 10.7 | 11.7 | 13.6 | 4.97 | 56,000 | 4.9% | 8.4 |
| Cheshire West And Chester | 7,127 | 8,312 | 10,124 | 11,740 | 1,185 | 1,812 | 1,616 | -11% | 55.1 | 63.1 | 71.3 | 6.07 | 155,200 | 7.6% | 10.4 |
| Warrington | 4,468 | 4,766 | 5,192 | 5,661 | 298 | 426 | 469 | +10% | 25.0 | 27.2 | 29.7 | 5.25 | 90,500 | 6.3% | 5.2 |
| **Liverpool+Wirral** | 8,170 | 9,874 | 11,655 | 13,456 | 1,704 | 1,781 | 1,801 | +1% | 41.5 | 48.6 | 56.7 | 4.22 | 350,800 | 3.8% | 5.1 |
| **All 8** | 30,084 | 35,295 | 40,540 | 46,447 | 5,211 | 5,245 | 5,907 | +13% | 177.6 | 200.2 | 227.3 | 4.89 | 922,700 | 5.0% | 6.4 |


Notes: "Households" is the DESNZ file's ONS household estimate (not Census 2021). "Add" = change in cumulative sites (estimated). kW/site is MW x 1000 / sites (estimated). Average system size 4.2 kW for Liverpool+Wirral confirms the base is mostly domestic rooftop. The file gives no capacity-band split (<4 kW, <10 kW) by local authority; bands exist only nationally (section 1e).

### 1c. Check of the study's numbers (verified)
- **13,456 cumulative sites in Liverpool + Wirral: VERIFIED.** 8,074 (Liverpool) + 5,382 (Wirral) = 13,456 at end 2025 (S2, sheet "LA - Sites 2025").
- **+1,801 sites in 2025: VERIFIED.** 13,456 minus 11,655 (6,916 + 4,739 at end 2024) = 1,801.
- What the study's wording misses: these are **all solar PV sites** (incl. non-domestic and new-build) and they are a **change in stock**, not a count of sales to owner-occupiers. And the figure has been flat: additions were 1,704 (2023), 1,781 (2024), 1,801 (2025), i.e. +4.5% then +1.1%. Individual authorities swing a lot year to year (Liverpool 773, 1,284, 1,158; Wirral 931, 497, 643), which suggests allocation noise; use the two-authority total.
- **Local penetration is low.** Liverpool+Wirral have 3.8% of households with a solar site (13,456 / 350,800). England as a whole is 6.5% (1,525,467 sites / 23.44m households, my sum of the 296 English authorities in S2); North West 5.3%. Liverpool ranks 241st and Wirral 245th of 296 English authorities; Sefton 264th. The 2025 additions are 5.1 per 1,000 households vs 8.1 for England (estimated from S2). So the area adds PV at about **64% of the English rate**. This is both a headroom argument (low penetration) and a warning (weaker local propensity: lower owner-occupancy, more terraced and flat stock, lower incomes; the study should not assume England-average uptake).
- Neighbouring authorities (Cheshire West and Chester 7.6%, Warrington 6.3%, Knowsley 8.0% of households) are much more penetrated, which fits the mix of detached/semi housing and, for Knowsley, social-housing schemes (the latter is my inference, not stated in the source).

### 1d. 2026 year to date (S1, estimated)
- North West all-solar new installs (difference of cumulative counts, Table 4): **23,122 in Jan-Oct 2026 vs 19,573 in Jan-Oct 2025 (+18%)** and 14,136 in Jan-Oct 2024. North West calendar 2025: 23,513; 2024: 17,297; 2023: 16,340.
- Constituency snapshot (Table 3, domestic installs, cumulative at Oct 2026; verified): Liverpool Garston 2,577; Riverside 1,554; Walton 2,341; Wavertree 1,178; West Derby 1,686 = **9,336 (Liverpool)**; Birkenhead 1,597; Wallasey 1,756; Wirral West 2,028 = **5,381 (Wirral, three constituencies; Ellesmere Port and Bromborough, 1,890, straddles Wirral and Cheshire West so excluded)**. Total **14,717** domestic installs. Constituency and local-authority boundaries differ and this table is domestic only, so 14,717 cannot be compared one-for-one with 13,456 (all sites, end 2025). Sep to Oct 2026 change: Liverpool +85, Wirral three seats +129 (one month, noisy).
- **Estimate of Liverpool+Wirral all-solar additions in 2026:** 1,801 x (23,122 / 19,573) = about **2,130** (method: apply the North West Jan-Oct year-on-year growth to the 2025 local figure; the local share of the North West was 1,801 / 20,885 = 8.6% of S2 North West additions in 2025). Range 1,900 to 2,300. This is my estimate, not published data.

### 1e. Domestic bands and national growth (S1 Tables 1 and 3; verified)
UK installs by capacity band (difference of cumulative counts; whole calendar years; Jan-Oct 2026 shown separately):

| Year | UK domestic (all bands) | UK <4 kW | UK 4 to <10 kW | UK 10 to <50 kW | UK all solar | North West all solar |
|---|---|---|---|---|---|---|
| 2022 | 112,334 | 73,496 | 60,549 | 4,504 | 138,798 | 11,081 |
| 2023 | 167,380 | 86,653 | 102,218 | 9,613 | 199,067 | 16,340 |
| 2024 | 151,296 | 106,366 | 79,013 | 10,314 | 196,177 | 17,297 |
| 2025 | 182,670 | 157,053 | 96,899 | 15,081 | 269,582 | 23,513 |
| Jan-Oct 2025 | 155,289 | 130,947 | 82,379 | 12,704 | 226,502 | 19,573 |
| Jan-Oct 2026 | 175,234 | 140,548 | 96,509 | 18,329 | 255,683 | 23,122 |

- Growth Jan-Oct 2026 vs Jan-Oct 2025: UK domestic +13%, <4 kW +7%, 4 to <10 kW +17%, 10 to <50 kW +44%, all solar +13%, North West +18%.
- The band columns include non-domestic sites under 50 kW, so they do not sum to the "domestic" line. The study's systems are 3.68 to 8 kW inverters (about 4.4 to 11.4 kWp panels), straddling the <4 / 4-10 kW bands. The 4-10 kW band is growing fastest among domestic-size systems, which favours the study's Home 5/6/8 sizes.
- National context, 2025: DESNZ commentary says nearly 270,000 installs came online in 2025, "the most new installations in any calendar year" (my sum 269,582 matches). Oct 2026: 28,082 installs in the month (19,366 residential), 2,189,000 total sites, 23.6 GW. Round-1 conflicts (27,000 vs 28,782 for March 2026) are explained by revisions: the Oct 2026 workbook gives March 2026 as 28,935 all solar and 19,216 domestic; MCS reports 28,861 certified installs (all technologies) in March 2026 via S9.

---

## 2. MCS data and batteries

### 2a. Batteries (S3; verified, parsed): the study's 38,480 is CONFIRMED
Monthly MCS-certified domestic **retrofit** battery installs, UK, existing properties only (new-build and commercial excluded). Calendar 2025 sum: 2,519 + 2,672 + 2,890 + 2,841 + 3,327 + 3,259 + 3,470 + 3,231 + 3,726 + 4,059 + 3,717 + 2,769 = **38,480**, exactly the study figure. It is a DESNZ official statistic in development, UK-wide, retrofit only.
- Financial year 2024/25 (Apr to Mar): **24,242** in the May 2026 release (revised up from the 22,398 in the earlier release that round 1 found). 2025/26: **44,033**. Growth year on year 82%.
- Last published months: Dec 2025 2,769; Jan 2026 3,402; Feb 2026 4,458; Mar 2026 5,774 (record). Mix 2025/26: 1-5.99 kWh 16,270 (37%), 6-10.99 kWh 14,457 (33%), 11-29.99 kWh 12,176 (28%) of the sample. Median cost per kWh 2025/26: £1,300 (small), £890 (6-11 kWh), £630 (11+ kWh), incl. VAT where applicable (S3; rounded to nearest £10). These are DESNZ's price figures for battery-only retrofits and are relevant to the study's £5,500 10 kWh retrofit price: median 6-10.99 kWh ≈ £890/kWh implies about £8,900 for 10 kWh, and 11+ kWh ≈ £630/kWh implies about £6,900 for an 11 kWh unit (estimated multiplication; the sample is mixed sizes, VAT 0% for much of the period). The study's £5,500 for 10 kWh (£550/kWh) is **below the DESNZ median for every size band**. Flag for the pricing agent.
- MCS (S5/S6): more than 40,000 battery installs in 2025 (all MCS batteries, retrofit and new-build) and ~36,000 in H1 2026, "almost equalled last year's record"; **92% of battery installs in 2026 went onto properties with solar panels**. The round-1 pv-magazine figure of 41,460 is a secondary all-battery number and is consistent with MCS's ">40,000". The study's 38,480 is the DESNZ retrofit series; the two are different definitions, not a conflict.
- Local battery numbers: no local-authority battery table exists in S3. **Estimate (method: UK retrofit batteries x Liverpool+Wirral share of UK all-solar installs, 1,801 / 269,582 = 0.67%): about 257 retrofit batteries in 2025** in Liverpool+Wirral, and about 300 to 400 in 2026 if H1-2026 battery volume (36,000 MCS) is annualised to ~70,000 UK all-battery and ~50,000 retrofit. Low confidence; the share could be higher or lower.

### 2b. MCS solar installs and contractors
- MCS (S6): **267,032 certified rooftop solar installs in 2025** (all property types, including new-build). New-build was 28% of all MCS installs in 2025 and **more than 36% of solar**; in H1 2026 new-build was 25% of installs (S5). **H1 2026 solar: 148,531 certified installs.** DESNZ all-solar 2025 was 269,582 (S1); the two agree within 1%.
- Contractors: MCS says **over 5,250 certified contractors on 5 March 2025**, the highest since 2008; 1,443 gained certification in 2024; **718 gained solar PV certification in 2024, bringing solar-certified contractors to "over 4,000"**; heat pump over 2,000; battery over 2,000; around 700 new businesses a year since 2019 (S7). The third-party S9 says nearly 6,000 certified businesses by July 2026 (attributed to MCS, July 2026; I did not locate the primary release).
- **Study's 5,636 contractors (Q4 2025): not verified.** It lies between 5,250 (Mar 2025, official) and ~6,000 (Jul 2026, secondary), so it is plausible, but I found no source for that exact number; the MCS Data Dashboard is the only place it could be and could not be read (S8).
- **Study's 58,708 installs in Q4 2025: not verified and the scope is unclear.** DESNZ (S1) gives Q4 2025 UK domestic solar 44,829 (Oct 17,448, Nov 15,352, Dec 12,029) and all solar 69,707. MCS all-technology installs for 2025 sum to roughly 267,032 solar + >60,000 heat pumps + >40,000 batteries ≈ 367,000 (estimated), i.e. ~92,000 per quarter, so 58,708 matches neither all-technology nor all-solar. It might be a filtered dashboard view. Do not use it.
- **Installs per contractor (estimated, my method):** 267,032 solar installs / about 4,500 solar-certified contractors at end 2025 (assumption: ">4,000" in Mar 2025 plus ~7% to 12% growth; not a published number) = ~59 solar installs per solar-certified contractor per year, mean, including new-build. Excluding the ~36% new-build share gives ~38 retrofit solar installs per contractor per year (3.2 a month). The mean is dominated by large installers and new-build specialists; **no median is published**. The study's 3.5 per month per contractor is therefore a plausible **mean for the whole sector**, but not a benchmark for a firm in its first year.

### 2c. North West
- DESNZ North West all-solar sites: 170,345 (Dec 2025) to 193,467 (Oct 2026); installed capacity 995.9 MW to 1,105.8 MW (S1 Table 4). The MCS dashboard North West series was not readable (S8).

---

## 3. Housing stock, Census 2021 (S4; ONS via Nomis; verified, parsed)

| Measure | Liverpool | Wirral | Total |
|---|---|---|---|
| All households | 207,491 | 143,252 | 350,743 |
| Owned (outright + mortgage) | 97,041 (46.8%) | 93,114 (65.0%) | 190,155 |
| of which outright | 50,393 | 51,333 | 101,726 |
| of which with mortgage/loan | 46,648 | 41,781 | 88,429 |
| Shared ownership | 1,378 | 887 | 2,265 |
| Owned incl. shared ownership (RM003, rounded) | 98,417 | 93,999 | 192,416 |
| Social rented | 54,758 | 22,065 | 76,823 |
| Private rented | 54,067 | 27,091 | 81,158 |
| Owned, whole house or bungalow (RM003) | 91,702 | 87,781 | **179,483** |
| of which detached | 12,021 | 22,379 | 34,400 |
| of which semi-detached | 40,546 | 46,894 | 87,440 |
| of which terraced | 39,135 | 18,508 | 57,643 |
| Owned, flat/maisonette | 6,700 | 6,144 | 12,844 |
| All dwellings: detached / semi / terraced | 17,047 / 63,639 / 78,552 | 24,892 / 59,592 / 33,594 | 41,939 / 123,231 / 112,146 |
| All dwellings: purpose-built flats / converted / other | 35,589 / 8,162 / 4,502 | 16,980 / 5,629 / 2,565 | 52,569 / 13,791 / 7,067 |

- **Study's 179,487 owner-occupied homes: it is the Census count of owner-occupied whole houses and bungalows (179,483 from RM003, which carries ONS disclosure-control rounding of a few units), NOT all owner-occupied homes.** The total owner-occupied is 190,155 (192,416 with shared ownership). The study label "owner-occupied homes" is therefore slightly misleading (it excludes ~12,800 owner-occupied flats, which are mostly unsuitable for rooftop PV, so the choice is defensible). Round 1's residual estimate of 190,250 is confirmed to within 0.1% of 190,155; my round-1 Wirral residual (93,209) was within 0.1% of the actual 93,114. Verified.
- Round 1's remark that Liverpool has only 46.8% owner occupancy is confirmed. Liverpool's terraced and flat-heavy stock (terraced 37.9% and purpose-built flats 17.2% of all dwellings) suggests roof/ownership constraints in the city; Wirral is 65% owner-occupied with 34,400 detached and 87,440 semi-detached owned houses.
- **Share of the owned-house pool already with PV (estimated):** 13,456 sites / 179,483 = 7.5% if all sites were on owner-occupied houses. Since some are on social housing, new-build, non-domestic and landlord-owned property, the true owner-occupier share is lower, perhaps 5% to 7% (rough; no source separates tenure). So a pool of roughly 165,000 to 170,000 owner-occupied houses without PV remains. Annual additions of about 1,800 to 2,100 are about 1.1% to 1.3% of that pool per year.

---

## 4. EPC and share of homes with PV
- EPC open data: **not accessed** (registration required; S10). Share of households with a solar site comes instead from DESNZ S2 (section 1c): Liverpool 3.9%, Wirral 3.8%, England 6.5%, North West 5.3% (all sites per household, which overstates homes with PV because non-domestic sites are included, and understates it because some sites are multi-household).
- MCS H1 2026 (S5): one in three MCS installs in 2026 was onto a home that already had MCS certified kit or was multi-technology; 92% of batteries went onto homes with solar. Applied here, battery retrofit demand is largely a service to the ~13,500 existing PV sites, not new market.

---

## 5. Seasonality (S1; verified from monthly cumulative counts)

UK monthly installs, derived. North West monthly shown for volume; the series is noisier and has smaller counts.

| Month | UK domestic installs | UK all solar installs | North West all solar installs |
|---|---|---|---|
| Jan 2024 | 11,181 | 13,387 | 1,201 |
| Feb 2024 | 11,725 | 14,151 | 1,390 |
| Mar 2024 | 12,561 | 15,213 | 1,572 |
| Apr 2024 | 12,893 | 15,643 | 1,400 |
| May 2024 | 13,072 | 16,365 | 1,277 |
| Jun 2024 | 12,431 | 15,949 | 1,376 |
| Jul 2024 | 12,711 | 16,611 | 1,450 |
| Aug 2024 | 11,964 | 15,757 | 1,330 |
| Sep 2024 | 12,875 | 17,303 | 1,442 |
| Oct 2024 | 14,827 | 20,229 | 1,698 |
| Nov 2024 | 14,753 | 21,322 | 1,791 |
| Dec 2024 | 10,303 | 14,247 | 1,370 |
| Jan 2025 | 13,458 | 17,761 | 1,590 |
| Feb 2025 | 14,720 | 20,636 | 1,714 |
| Mar 2025 | 17,224 | 24,899 | 2,461 |
| Apr 2025 | 14,075 | 20,675 | 1,822 |
| May 2025 | 15,640 | 23,593 | 1,803 |
| Jun 2025 | 15,597 | 24,028 | 1,994 |
| Jul 2025 | 16,396 | 23,245 | 1,981 |
| Aug 2025 | 14,362 | 20,754 | 1,763 |
| Sep 2025 | 16,369 | 24,284 | 2,212 |
| Oct 2025 | 17,448 | 26,627 | 2,233 |
| Nov 2025 | 15,352 | 24,352 | 2,190 |
| Dec 2025 | 12,029 | 18,728 | 1,750 |
| Jan 2026 | 13,453 | 20,004 | 1,838 |
| Feb 2026 | 15,752 | 23,403 | 2,247 |
| Mar 2026 | 19,216 | 28,935 | 2,806 |
| Apr 2026 | 16,360 | 24,061 | 2,188 |
| May 2026 | 12,704 | 19,748 | 1,768 |
| Jun 2026 | 19,243 | 28,406 | 2,680 |
| Jul 2026 | 20,894 | 29,304 | 2,663 |
| Aug 2026 | 18,156 | 25,233 | 2,236 |
| Sep 2026 | 20,090 | 28,507 | 2,287 |
| Oct 2026 | 19,366 | 28,082 | 2,409 |


Seasonal index (month's installs divided by that year's monthly mean, averaged over 2023, 2024, 2025; UK domestic): Jan 0.94, Feb 1.00, Mar 1.13, Apr 0.98, May 1.05, Jun 1.05, Jul 1.01, Aug 0.95, Sep 1.02, Oct 1.08, Nov 1.04, **Dec 0.74**. North West all solar: Jan 0.92, Feb 1.03, Mar 1.28, Apr 0.96, May 0.94, Jun 0.99, Jul 0.96, Aug 0.90, Sep 1.04, Oct 1.09, Nov 1.09, Dec 0.80.
- Reading: seasonality in registered installs is **mild**: the only consistent trough is December (about 25% below average); March shows a pull-forward spike in 2023 and 2025 (deadline/policy effects in 2023 and 2025). The strong "spring/summer peak, winter trough" in round 1 is **not supported**: October and November are typically above average in 2024 and 2025. Caveat: months are registration/commissioning months, so they lag sales by 4 to 8 weeks; sales-lead seasonality may be stronger than install seasonality.
- Implication for the study: year 1 runs Oct 2027 to Sep 2028 and contains no seasonal handicap beyond a December dip; the real year-1 constraint is the ramp-up and certification, not weather.

---

## 6. Estimated low / base / high installs for one new team

### 6a. Pool (estimated)
1. Liverpool+Wirral all-solar additions: 1,704, 1,781, 1,801 (2023-2025, verified); 2026 estimated ~2,130 (range 1,900-2,300). I assume 2027 to 2029 growth of 5% to 10% a year (assumption, supported only by the +18% North West trend in 2026 and mild local growth in 2024-2025), giving ~2,300 (2027), ~2,500 (2028), ~2,700 (2029).
2. Remove new-build and non-domestic sites: nationally new-build is 25% to 36% of MCS solar installs (S5/S6); local share unstated; I use 30% (range 25-35%), giving a **retrofit pool of about 1,600 to 1,900 sites a year** in 2027 to 2029 (about 1,260 in 2025; consistent with the study's own ~1,300 owner-paid retrofit estimate, which I could not source but which agrees).
3. Add battery-only retrofits onto existing PV: about 260 (2025) rising to 400 to 600 (2027 to 2029, estimated, low confidence).
4. **Total contestable pool for a PV+battery installer: about 2,000 to 2,500 jobs a year** in years 1 to 3 (estimated). This is a competed market: the area has about 15 local installers (study's count) plus any MCS installer travelling in, plus national brands, group-buying schemes and 0% lender-routes.

### 6b. Share-of-pool approach and result

| Year | Share of ~2,100 / 2,300 / 2,500 pool: low / base / high | Installs: low | base | high |
|---|---|---|---|---|
| 1 (Oct 2027 to Sep 2028) | 0.6% / 1.1% / 1.7% of ~2,100 | 12 | 24 | 36 |
| 2 | 0.9% / 1.6% / 2.2% of ~2,300 | 20 | 36 | 50 |
| 3 | 1.2% / 1.8% / 2.4% of ~2,500 | 28 | 45 | 60 |

### 6c. Test against other evidence
- **Sector mean (estimated, section 2b):** ~38 retrofit solar installs per contractor per year (mean of mostly established firms; median unpublished and certainly lower). My year-3 base of 45 is **above that mean**, my year-1 base of 24 is **below** it. So my base is not conservative against the mean for year 3; it is only defensible if the firm is better-than-average (a paid salesperson, £1,000 acquisition budget, two to three day installs, 5 per month team capacity).
- **Capacity test:** a team at 5 jobs per month does 60 a year. Only my year-3 high reaches that. The study's year-2 and year-3 high (65, 70) exceed the study's own single-team capacity.
- **Break-even test (study's own figures):** Phase 1 break-even 3.1 jobs a month = 37 a year; Phase 2 2.4 a month = 29 a year. Study year-1 base 34 is below Phase 1 break-even; my year-1 base 24 is below both.
- **Share needed by the study:** year-1 base 34 is 1.6% of ~2,100 total pool (or 2.1% of the retrofit-only pool of ~1,600 to 1,900 jobs, estimated), year 3 base 59 is about 2.4% of ~2,500. A newly certified firm with no reviews winning 1.6% (year 1) rising to 2.4% (year 3) is not impossible but is above any sourced evidence. No public data on new-installer ramp-up was found (see gaps), so **neither my numbers nor the study's are data-derived; both are share assumptions**. The evidence supports only these claims: the market is about 2,000 jobs a year and growing, the area under-indexes England, and the mean certified solar contractor does ~3 retrofit jobs a month.

### 6d. Comparison table

| Year | Study low / base / high | Round-1 estimate (12/24/36, 20/36/50, 28/45/60) | My round-2 low / base / high | Verdict |
|---|---|---|---|---|
| 1 | 22 / 34 / 48 | 12 / 24 / 36 | **12 / 24 / 36** | Round-1 test passes. Study base 42% higher. |
| 2 | 38 / 53 / 65 | 20 / 36 / 50 | **20 / 36 / 50** | Pass. Study high exceeds 60/yr capacity. |
| 3 | 46 / 59 / 70 | 28 / 45 / 60 | **28 / 45 / 60** | Pass. Study high exceeds capacity. |

I keep the round-1 numbers: the pool I can now source (about 2,000 to 2,500 jobs a year) is within 5% of the one used in round 1 (~2,000), and the region's growth (+18% North West 2026) is not enough to lift the base materially. The bigger uncertainty is not the pool but the ramp, for which there is no data. A separate, important downside check: if the 0% lender-routes (Sunsave, E.ON) and group buying (Solar Together, round 1) take the price-sensitive third of the pool, the contestable pool for a new local installer shrinks by a similar share and low cases hold.

---

## Key findings that change the study

1. **Two study numbers are now verified from DESNZ files.** 13,456 cumulative and +1,801 in 2025 are exactly reproduced by S2 (Liverpool 8,074 + Wirral 5,382 at end 2025, minus 6,916 + 4,739). 38,480 batteries is exactly the DESNZ/MCS **retrofit** series for calendar 2025 (S3). Source: S2, S3 above. But the study should state they are all-solar site stock changes, not retrofit sales, and UK retrofit batteries, not local.
2. **179,487 is owner-occupied houses and bungalows only (Census 2021, 179,483 in RM003), not all owner-occupied homes (190,155).** The market is not smaller than stated, but the label is wrong. Source: ONS via Nomis NM_2103_1 and NM_2072_1.
3. **Local demand is flat and weak versus England.** Additions in Liverpool+Wirral were 1,704, 1,781, 1,801 (2023-2025), i.e. +1% in 2025, 5.1 per 1,000 households versus 8.1 in England; Liverpool ranks 241st and Wirral 245th of 296 English authorities for penetration (3.8% vs England 6.5%). North West installs are +18% year on year in 2026 (Jan-Oct), implying about 2,100 local additions in 2026 (estimated). Source: S1, S2.
4. **The study's per-contractor figures cannot be checked and are not a benchmark.** 5,636 contractors and 58,708 Q4 2025 installs are not on any page I could open (the MCS dashboard is unreadable by script). Official anchors: 5,250 certified contractors (5 Mar 2025), over 4,000 solar-certified, 267,032 solar installs in 2025 (36% new-build). My estimate is ~38 retrofit solar jobs per solar contractor per year (mean; no median). Source: S6, S7, S1.
5. **Round-1 volume estimates survive the test: 12/24/36, 20/36/50, 28/45/60.** Study base (34/53/59) needs 1.6% to 2.4% of a ~2,000 to 2,500 job pool from a standing start; its year-2 and year-3 high cases (65, 70) exceed its own 60-per-year single-team capacity, and year-1 base 34 is below its own Phase 1 break-even (37). Also: the study's £5,500 for a 10 kWh battery retrofit is below the DESNZ median cost for all battery size bands (about £6,900 to £8,900 at 11 and 10 kWh, S3). Source: S3, sections 6a-6d.

## Gaps / not found
- **MCS Data Dashboard** (North West monthly, contractors, Q4 2025): unreadable (Blazor app, no public API). The study's 5,636 and 58,708 are unverified; a manual dashboard export is needed.
- **Median installs per MCS contractor** and any **new-installer ramp-up** data: not published; none found.
- **Local-authority 2026 YTD**, capacity bands by local authority and local domestic-only counts: not published (only constituency snapshot and regional series).
- **EPC data** (roof, PV, share of homes with PV by tenure): not accessed (registration).
- **Local battery installs**: no local table; my 257 is a scaled estimate.
- **Tenure of existing PV sites** (owner-occupier vs social vs new-build) in Liverpool and Wirral: not stated.
- **Round-1 items not re-checked this round:** Ofgem price cap, VAT rules, Warm Homes Loan Scheme, Solar Together, insolvency list. They remain as in the round-1 file and should not be cited without opening the source pages.
