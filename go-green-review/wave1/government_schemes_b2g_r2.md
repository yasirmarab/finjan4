# Government / public-sector routes for a new domestic solar installer – Liverpool City Region & Wirral (2027–2029)

Round 2 replacement of wave1/government_schemes_b2g.md. Prepared 16 Dec 2026 (accessed that day).
**PARTIAL SAVE – research in progress. Sections marked "pending" are not yet complete.**

Status legend: **verified (page opened)** = primary page fetched and text checked by me; **search snippet only**; **not stated**.

---

## 1. Route table

| # | Route | Buyer / money | Figures | Entry requirements | Realistic for new 1-team MCS firm, yrs 1–3? | Status |
|---|---|---|---|---|---|---|
| 1 | Warm Homes: Local Grant (WHLG), LCR consortium | LCRCA-led consortium: Liverpool, Halton, Knowsley, Sefton, St Helens, Wirral. Consortium funding **£31,805,813** (gov.uk list, updated 2 Jul 2026). Delivery 2025–Mar 2028 | Homes: ~2,000 (LCRCA launch release, secondary-verified). Per-home cap: **£15,000** (Wirral Council page, verified); a £16,600 + £16,600 cap is reported by FMB (not opened) | Owner-occupied or privately rented; EPC D–G; household income < £36k gross, or means-tested benefit, or in an eligible area; solar is an eligible measure, battery only with PV (Wirral page, verified) | Not as prime contractor. Possible PV subcontractor only if MCS + TrustMark + PAS 2030 held. Delivery contracts already placed with local contractors (see row 2) | **verified (page opened)** for consortium amount, members, eligibility, cap (£15k). Other figures search snippet only |
| 2 | WHLG delivery contractors | Named in round 1 as LMF Energy Services (Wirral-based installer; LCRCA apply page opened), Fairway Energy (Kirkby), Next Energy (Liverpool), Ecogee (Sefton) | Split of £31.8m by contractor: **not stated** | Subcontract terms: **not stated** | Subcontract work is the only realistic B2G route in yr 2 | LMF page opened (verified). Other three: **search snippet only / round-1 claim, not re-verified** |
| 3 | Warm Homes: Social Housing Fund Wave 3 – LCRCA strategic partnership | LCRCA lead, 24 member housing bodies (list below) | **£48,090,405** offered and accepted | Housing association frameworks; PAS 2030/2035 per scheme | Tier-2 PV subcontract only | **verified (page opened)** (gov.uk list, updated 7 Nov 2025) |
| 4 | WHSHF W3 – Riverside Group (separate award) | Riverside | **£35,923,650** | As row 3 | As row 3 | **verified (page opened)** |
| 5 | Warm Homes Loan Scheme (consumer finance) | Lenders; customer pays installer | Launch date, lender count, caps: **search snippet only** (round 1: 27 Oct 2026; not yet re-verified on gov.uk) | MCS-certified installer (secondary source) | Yes, from first MCS certificate; also a competitor enabler | search snippet only |
| 6 | Solar Together LCR / Wirral (now branded **Switch Together**, iChoosr trading name) | Homeowners buy; LCRCA / Wirral Council link to it | Round dates, homes, prices, winning installers: **not stated** on the static pages | Installer vetting described generally ("fully vetted for experience, accreditations ... financial stability"); MCS referenced. Installer list is JavaScript-rendered and was not extractable | Unlikely for a 1-team firm to win a group-buy allocation | Pages opened (switchtogether.co.uk LCR, Wirral, Liverpool, our-installers): **verified that pages exist and describe the model**; numbers **not stated** |
| 7 | Housing frameworks (Fusion21, Procure Plus, NHC, LHC, Efficiency North) | Housing associations / councils | Not yet researched in this round | – | – | **pending** |
| 8 | Great British Energy rooftop solar / Local Power Plan | GBE / councils / NHS / DfE | gov.uk GBE collection URL returned 404 on fetch; not yet researched | – | Commercial-scale PV, a different product | **pending** |
| 9 | Public notices (Find a Tender OCDS API) | Merseyside councils, LCRCA, HAs, schools, NHS | Scan in progress (see section 3) | – | – | **pending** |

### 1a. WHSHF Wave 3 – LCRCA consortium members (verified, gov.uk list)

Liverpool City Region Combined Authority (lead), with: Alpha (R.S.L.), Birkenhead Forum HA, Blackpool Coastal Housing, Cheshire West and Chester Council, Cobalt Housing, Community Gateway Association, Crosby Housing Association, Jigsaw Housing, Lancaster City Council, Magenta Living, One Vision Housing, Onward Homes, Pine Court HA, Plus Dane Housing, Prima Housing Group, Progress Housing Group, Regenda, South Liverpool Homes, Torus62, Warrington Borough Council, Weaver Vale Housing Trust, West Lancashire Borough Council, YMCA St Helens, Your Housing. Source: gov.uk WHSHF W3 successful landlords list (updated 7 Nov 2025). Per-member amounts: **not stated** in the consortium row.

Conflict: round 1 cited a national WHSHF W3 total of £1.29bn across 144 projects. The gov.uk statistics/landing text I opened says "just under £1.15 billion ... 138 projects". Both are reported; the gov.uk list is the primary source.

### 1b. WHLG – LCR consortium members (verified, gov.uk "successful local authorities", updated 2 Jul 2026)

Funding £31,805,813. Members: Liverpool, Halton, Knowsley, Sefton, St. Helens, Wirral.

---

## 2. Warm Homes: Local Grant – eligibility and cap (verified, Wirral Council page)

- WHLG "can provide energy efficiency measures worth up to £15,000 in eligible properties"; measures include solar panels; "multiple measures may be eligible in a home below the cost cap".
- Eligibility: EPC D, E, F or G; in an eligible area, or receives a means-tested benefit, or gross household income below £36,000; privately owned.
- Administered by LCRCA (per Wirral page).
- Conflict: FMB (search snippet) reports £16,600 energy-performance cap plus £16,600 low-carbon-heating cap (July 2026 guidance). Not opened.

---

## 3. Public notices – Find a Tender OCDS API scan (in progress)

Method: `https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages?updatedFrom=...&updatedTo=...` (JSON, opened via curl, works). Monthly windows Jan 2025–Dec 2026, all pages, filtered client-side for solar / photovoltaic / PV / battery / storage / retrofit / decarbonisation / heat pump / warm homes / energy efficiency in title or description AND a Merseyside buyer or place name. Results to be written to scratchpad file ft_hits.json. Contracts Finder keyword search pages are reachable but the keyword parameter did not filter results, so they are not used.

**Pending.** Table to be added when the scan completes.

---

## 4. Other items

- Warm Homes Plan total: round 1 reported £13.2bn (June 2025 spending review), raised to £14.7bn at the 2025 Budget (CIAT briefing). **Not re-verified this round.**
- Realistic access for a new 1-team MCS installer (section 6 of the brief): **pending**.

## 5. Key findings (interim)

1. Verified on gov.uk: the LCR WHLG consortium holds £31,805,813 and the LCR WHSHF W3 consortium holds £48,090,405 for 24 housing bodies. Both are already contracted, so a firm certified in 2027 cannot be a prime contractor.
2. Verified on Wirral Council: WHLG cap is £15,000 per home, eligibility EPC D–G and income below £36k, benefit or eligible area. This removes a segment from the owner-paid market.
3. Solar Together LCR/Wirral now runs as Switch Together (iChoosr). The public pages give no round, price or installer data.
4. Riverside Group holds a separate £35,923,650 WHSHF W3 award (verified).
5. Round-1 WHSHF national total conflicts (£1.29bn vs £1.15bn on gov.uk). Reported both.

## Gaps / not found (so far)

- Solar Together round dates, prices, winning installers, iChoosr installer criteria: not stated on public pages.
- Frameworks (Fusion21, Procure Plus, NHC, LHC, Efficiency North): pending.
- GBE rooftop solar and Local Power Plan: pending.
- Find a Tender / Contracts Finder notices (target 15+): pending.
- Warm Homes Loan Scheme details on gov.uk: pending.
