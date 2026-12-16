# Wave 1 – Company, tax and employment assumptions check (UK domestic solar installer, Ltd company, trading from May 2027)

Research note for a solicitor / chartered accountant to confirm. **This is not legal or tax advice.**
Prepared 16 December 2026. Scope: items 1–6 of the task (company formation, VAT, corporation tax, employment, CIS, owner pay).

## 0. Read this first – how far each figure was verified

This session had **two hard limits**, and they affect how much weight each figure can bear:

1. **GOV.UK, legislation.gov.uk, the Commons Library and ICAEW could not be opened.** Every page fetch was refused by the sandbox network ("host not allowed"). So no HMRC manual, VAT Notice or statutory text was read directly.
2. **The shared web-search budget ran out after 6 searches.** Those searches returned result lists with short summaries. Most of the sites behind them are secondary (accountancy firms, aggregators, installer blogs), and some are lead-generation sites.

Each row below is therefore tagged with one of three labels:

- **[S]**: supported by this session's web-search results. The source is named. Secondary sources are flagged as such.
- **[K]**: the researcher's understanding of the law as at mid-2026. It was **not re-verified in this session** and must be checked against the GOV.UK or legislation.gov.uk reference given.
- **[U]**: uncertain or conflicting. A professional must check it.

Every £ figure the researcher calculated is labelled **estimated** and its method is shown. All £ figures are GBP. VAT treatment is stated where it matters.

One caution about the search results: some secondary pages described the 28 October 2026 Budget in ways that could not be checked. For example, one named the Chancellor in a way the researcher could not confirm. Treat every Budget-2026 detail tagged [S] as **"reported by secondary sources, not yet confirmed against the Budget 2026 document (HC 726) or HMRC's Overview of tax legislation and rates (OOTLAR)"**.

---

## 1. Summary table

| # | Item | Study assumption (brief) | Verified / understood position | Source | Status of study | Impact on study |
|---|---|---|---|---|---|---|
| 1 | VAT rate on installed solar PV and batteries in homes | 0% until 31 Mar 2027, then 5% | Zero rate (VATA 1994 Sch 8 Group 23) ends **31 Mar 2027**. Reduced rate 5% (Sch 7A Group 2, "from 1 April 2027") applies after that. Secondary sources say the **28 Oct 2026 Budget did NOT extend** the zero rate. The *domestic electricity* zero rate was extended to 30 Jun 2027 instead, and one guide appears to confuse the two. [S] | museco.co.uk; coolpowerco.co.uk; epcadvisor.co.uk; heatpumpsrenewablesjournal.co.uk; HoC Library CBP-8602 (summary only) | **Right** | None for the company's own sales: the first paid install (Oct 2027) falls entirely in the 5% period |
| 2 | Conditions on the post-April-2027 5% rate | Not stated (5% assumed for everything) | The pre-2022 GB 5% regime (1 Oct 2019 to 31 Mar 2022) applied **only if** a social-policy condition was met **or** materials were ≤60% of the price. Otherwise the rate was 20%. The researcher understands that the 2022 legislation re-wrote Sch 7A Group 2 for GB from 1 Apr 2027 **without** those conditions. **No source in this session confirmed that they were removed.** [U] | Search summary citing HoC Library CBP-8602; VAT Notice 708/6 (not opened) | **Missing – must confirm** | If the 60% test applied, a PV+battery job is materials-heavy (likely >60%) and would be **20%**, not 5%. Estimated loss at constant VAT-inclusive prices: weighted price £11,788 × (1/1.05 − 1/1.20) = **£1,403 per job; about £47.7k in year 1 at 34 installs** (estimated). This is a low-probability but high-impact check |
| 3 | Battery retrofit (stand-alone) | £5,500 incl. 5% VAT | Batteries installed on their own or retrofitted to existing systems were brought into the relief from **1 Feb 2024** (SI 2024/24). Water-source heat pumps and diverters were added at the same time. From 1 Apr 2027 they should follow the same 5% rule as other energy-saving materials. [S] for the SI, [K] for the detail | legislation.gov.uk/uksi/2024/24 (Explanatory Memorandum, listed in results); ICAEW Dec 2023 (listed, not opened) | **Right** (subject to row 2) | None |
| 4 | Revenue net of VAT | Prices quoted "incl. 5% VAT" | A VAT-registered company keeps only price ÷ 1.05 [K] | VATA 1994 s.19 | **Check** – the brief does not say whether contribution was calculated on net revenue | If the study used gross prices as revenue: weighted £11,788 × 0.05/1.05 = **£561 per job; £19.1k in year 1 (34 jobs)** overstated (estimated) |
| 5 | VAT registration | Not stated | Threshold **£90,000** for 2026/27 (deregistration £88,000), unchanged at the 28 Oct 2026 Budget per secondary sources [S]. Expected turnover is about £400k, so **registration is compulsory**. Voluntary registration from incorporation is advisable to recover pre-trading input VAT (goods still held: 4 years back; services: 6 months back) [K]. The business will be in a **repayment position**: it pays 20% on materials and charges 5% on sales. Monthly returns help cash flow [K] | Clive Owen LLP "Budget 2026: VAT changes"; Sage UK budget blog; moneyguide.org.uk; VAT Notice 700/1 (not opened) | **Missing** | Positive for cash flow. Estimated VAT repayment ≈ 20% × materials cost of ≈ £5–6k per job ≈ **£1.0–1.2k per job** reclaimable (estimated, on brief's UK wholesale prices) |
| 6 | Flat Rate Scheme | Not stated | **Unsuitable and probably not available**: entry needs expected taxable turnover ≤ £150k excluding VAT. The flat percentage is charged on gross turnover *including* reduced-rate sales, and a "limited cost trader" pays 16.5%. Input VAT on materials would be lost [K] | VAT Notice 733 (not opened) | n/a | Using it would cost tens of £k a year – avoid |
| 7 | Import VAT (Phase 2 containers) | Landing factor 1.15; duty £750 per container | **Postponed VAT accounting (PVA)** lets a VAT-registered importer account for import VAT on the same return it reclaims it, so there is no cash outlay. A GB EORI number is needed [K]. Duty rates are outside this note's scope | GOV.UK "Check when you can account for import VAT on your VAT Return" (not opened) | **Check** – make sure the 1.15 factor does not include 20% import VAT as a cost | If import VAT were wrongly included as a cost, the overstatement would be large (≈20% of CIF). The brief's 1.15 suggests it was not included |
| 8 | VAT on deposits / tax point | Not stated | A deposit or advance payment creates a tax point **when it is received**, to the extent of the payment. VAT is due at the rate in force on that date [K] | VAT Notice 700 s.14 (not opened) | Missing, but low impact | All sales fall after 1 Apr 2027, so all are at 5%. Competitors may have pre-sold at 0% (deposits received before 1 Apr 2027) – this is a market-timing point (see §3.6) |
| 9 | Bad-debt relief | 1% bad debt | VAT bad-debt relief is available once the debt is **more than 6 months overdue and written off in the accounts**; it must be claimed within 4 years 6 months [K] | VAT Notice 700/18 (not opened) | Right (minor) | 5/105 of the bad debt is recoverable ≈ £5.6 per job (estimated) |
| 10 | Corporation tax rates | Not stated | FY2026 and FY2027: small profits rate **19%** (profits ≤ £50k), main rate **25%** (> £250k), marginal relief fraction **3/200** in between. **No change** for 2027/28 per secondary reports of the 28 Oct 2026 Budget [S]. The limits are divided by the number of associated companies [K] | Armstrong Watson; Accounts-OS; Zuizz; Jack Ross briefing PDF (all secondary); CTA 2010 Part 3A (not opened) | Missing / probably right | Year-1 loss means no tax payable at first |
| 11 | Losses | Not stated | Trading losses carried forward **indefinitely** and set against total profits (post-April-2017 losses). A £5m deductions allowance applies, which is irrelevant at this size [K] | CTA 2010 Part 7ZA; HMRC CTM05000 (not opened) | Missing | Year-1/2 losses shelter later profits. CT saving ≈ 19–25% of losses used (estimated) |
| 12 | Capital allowances | Van and tools not shown | AIA **£1m** (100%) covers van and tools, new or second-hand. Full expensing applies to new plant. Secondary reports say the **28 Oct 2026 Budget kept full expensing and the AIA**, raised the main-rate FYA from 40% to 50% from 1 Jan 2027, and cut the main-pool WDA from 14% to 12% from 1 Apr 2027 [S, unverified]. Since April 2025, double-cab pick-ups are treated as cars [K] | Alto Accounting; Shipleys; Treybridge; Armstrong Watson (secondary) | Missing | No CT cash effect until the company is profitable. Allowances add to carried-forward losses |
| 13 | CT payment and filing | Not stated | Pay **9 months + 1 day** after the period ends. CT600 due within 12 months, iXBRL format. Register for CT within 3 months of starting to trade [K] | HMRC CTM92000s (not opened) | Missing | Cash-timing only |
| 14 | National Living Wage | Salaries £48k / £28k / £17.5k p/t | **£12.71/h (21+) from 1 Apr 2026** [K]. **£13.21/h from 1 Apr 2027** (+3.9%); 18–20: £11.27; 16–17: £8.31 [S – GOV.UK press release listed in results, "LPC recommendations take the National Living Wage to £13.21"] | gov.uk/government/news/lpc-recommendations-take-the-national-living-wage-to-1321 (not opened) | Right for salaried staff | The part-time admin post at £17.5k must not exceed ≈ 25.5 h/week (17,500 ÷ 13.21 ÷ 52) (estimated) |
| 15 | Employer NIC | Not stated (fixed costs £11,711 a month) | **15%** above the secondary threshold of **£5,000 a year (£96/week)** for 2026/27 and, per secondary sources, **unchanged for 2027/28**. Some sources say the threshold is frozen to April 2031 [S, unverified] | employerscalculator.co.uk; Affinia; Jack Ross tax tables (secondary) | **Check** | Gross NIC on £93.5k payroll = 15% × [(48,000−5,000)+(28,000−5,000)+(17,500−5,000)] = **£11,775 a year** (estimated) |
| 16 | Employment Allowance | Not stated | **£10,500** for 2026/27 and 2027/28 [S]. The £100k previous-year NIC cap was removed from April 2025 [K]. **Not available** where the only employee paid above the secondary threshold is a director. **This company qualifies** because it has non-director employees [K]. One claim per group of connected companies [K] | Affinia; accountingstack (secondary); HMRC "Employment Allowance" guidance (not opened) | **Check** | Net employer NIC ≈ £11,775 − £10,500 = **£1,275 a year** (estimated). If the study budgeted gross NIC without the allowance, costs are overstated by £10.5k a year. If it budgeted zero, they are understated by £1.3k |
| 17 | Auto-enrolment pension | Not stated | Minimum **8%** of qualifying earnings, of which **employer pays 3%**. Band **£6,240–£50,270**, trigger £10,000 (2026/27, assumed unchanged) [K] | The Pensions Regulator (not opened) | **Check** | 3% × [(48,000−6,240)+(28,000−6,240)+(17,500−6,240)] = **£2,243 a year** (estimated) |
| 18 | Employment Rights Act 2025 | Not stated | SSP from **day one** and lower-earnings limit removed (Apr 2026). Day-one paternity and parental leave (Apr 2026). Fire-and-rehire curbs, harassment duty, 6-month tribunal time limit (Oct 2026). **Unfair-dismissal qualifying period cut to 6 months (1 Jan 2027)** and compensation cap lifted. Zero-hours and flexible-working changes in 2027 [K/U – dates not re-verified] | gov.uk "Implementing the Employment Rights Act: roadmap" (not opened) | **Missing** | Estimated £1–3k a year (extra SSP, HR advice, tighter probation management). The bigger risk is a dismissal claim against the electrician / MCS supervisor after 6 months |
| 19 | Right to work | Not stated | Check before employment starts. Civil penalty up to **£45,000** per illegal worker (£60,000 repeat), in force from 13 Feb 2024 [K]. Government plans to extend checks to casual and gig engagements (Border Security, Asylum and Immigration Act 2025) – commencement not verified [U] | Home Office code of practice (not opened) | Missing | Admin only if done properly |
| 20 | Employers' liability insurance | Insurance £5k a year | **Compulsory** (Employers' Liability (Compulsory Insurance) Act 1969). Minimum cover **£5m**. Fine up to £2,500 per day uninsured [K] | HSE "Employers' liability insurance" (not opened) | Probably right | Confirm that the £5k includes EL + public liability + contract works. If EL is extra, estimated £1–2.5k a year more (not sourced – needs a broker quote) |
| 21 | CIS – company as contractor | Day-rate installer £250/day; scaffolding £875 | Installing power-supply systems (PV) and erecting scaffolding are **construction operations**. A business paying subcontractors for them is a **mainstream contractor** and must register for CIS, verify each subcontractor, deduct **20%** (registered) / **30%** (unverified) / **0%** (gross), and file monthly CIS300 by the 19th [K]. Householders are not contractors, so **no CIS deductions are made from the company's sales** [K] | FA 2004 ss.57–77; HMRC CISR14000 / CIS340 (not opened) | **Missing** | Cash-neutral. Admin cost; £100+ penalty per late return |
| 22 | CIS gross payment status | Not stated | Only needed if the company works *as a subcontractor* (e.g. for energy suppliers or group-buying installers). Turnover test: £30k net construction turnover per director, or £100k for the whole company, over the previous 12 months. Business and compliance tests also apply [K]. A new company **cannot qualify in year 1** [K] | CISR41000s (not opened) | Missing | If the company subcontracts, 20% of the labour element is withheld until year-end – estimated cash-flow drag |
| 23 | VAT domestic reverse charge (construction) | Not stated | DRC applies to **standard- and reduced-rated** CIS-reportable supplies between VAT-registered businesses, **excluding supplies to end users**. Sales to householders: **no DRC**. Zero-rated subcontract installation (until 31 Mar 2027): no DRC. **From 1 Apr 2027, a VAT-registered installer subcontractor's 5% supply to the company falls under the DRC**: the company self-accounts, which is cash-neutral [K] | VAT Notice "VAT domestic reverse charge for building and construction services" (not opened) | Missing | Admin only |
| 24 | Status of day-rate installers | £250/day, self-employed | CIS registration does **not** decide employment status. If installers work under the company's control, at set times, using its kit and with no substitution, they may be **workers or employees** (status tests: control, substitution, mutuality). Off-payroll (IR35) rules apply only if engaged through their own company; a small client is exempt and the worker's company decides status [K] | HMRC ESM manual; CEST tool; ITEPA 2003 Ch 8/10 (not opened) | **Missing** | If treated as employees: about 15% NIC + 12.07% holiday + 3% pension ≈ +30%, so £250 → ≈ £325/day. At ≈ 2.5 days × 34 jobs = 85 days ≈ **+£6.4k a year**. As "workers" only (holiday + pension) ≈ **+£3.3k a year** (estimated) |
| 25 | Owner pay | Owner draws no salary (implied) | Allowed: no law requires a director to be paid. NMW does not apply to an office-holder director without an employment contract [K]. Directors' duties under CA 2006 ss.171–177 apply. The duty to consider creditors once insolvency is likely (*BTI v Sequana* [2022] UKSC 25) and wrongful-trading exposure (IA 1986 s.214) also apply [K] | CA 2006; IA 1986 (not opened) | Right | Consider a salary at or below the NIC primary threshold to build state-pension credits (accountant to advise) |
| 26 | Dividends | Not stated | From **6 Apr 2026**: ordinary **10.75%**, upper **35.75%**, additional **39.35%**; allowance **£500** [K – Budget Nov 2025 measure, not re-verified]. Dividends can be paid **only from distributable profits** (CA 2006 s.830). **Accumulated losses block dividends until they are recovered** [K] | CA 2006 s.830; ITTOIA 2005 s.8 (not opened) | Missing | No dividends are likely before year 3 (estimated) |
| 27 | Owner's £238k funding route | Own funds, no loans | Share capital vs director's loan: a loan can be repaid tax-free; share capital cannot be returned easily. **SEIS/EIS income-tax relief is not available** to an investor with more than 30% (connected person) [K] | ITA 2007 ss.170, 257BF (not opened) | Missing | Structuring point for the accountant. No relief should be assumed |
| 28 | Companies House fees | Not stated | Online incorporation **£100** and confirmation statement **£50** from **1 Feb 2026** (previously £50 / £34 from 1 May 2024) [K/U – not re-verified] | GOV.UK "Companies House fees" (not opened) | Missing | Immaterial: about £150 in year 1 |
| 29 | Identity verification (ECCT Act 2023) | Not stated | Mandatory for **new directors and PSCs from 18 Nov 2025**. A new company cannot be incorporated without verified IDs (GOV.UK One Login or an Authorised Corporate Service Provider). Existing directors must verify at their next confirmation statement (12-month transition) [K] | ECCT Act 2023 Part 1; GOV.UK Companies House ID guidance (not opened) | Missing | Admin only. Do it before May 2027 |
| 30 | Registered office, email, accounts | Not stated | Registered office must be an "appropriate address" (no PO box). A registered email address and a lawful-purpose statement are needed (since 4 Mar 2024) [K]. First accounts within 21 months of incorporation, then 9 months after year end. Confirmation statement every 12 months [K]. Software-only accounts filing and removal of abridged accounts / P&L filing for small companies were planned from about April 2027 – **timing not verified** [U] | CA 2006 s.86, s.442; ECCT Act (not opened) | Missing | Accountancy fee – check that the study's fixed costs include it (not stated in brief) |

---

## 2. Method

- Read BRIEF.md. All searches used generic terms only, never the project or owner.
- Ran 6 web searches covering: the energy-saving-materials (ESM) VAT end date and Budget 2026; conditions on the 5% rate after 2027; the Budget 2026 date and contents; NLW April 2027; employer NIC and Employment Allowance 2027/28; corporation tax and capital allowances in Budget 2026; and the VAT threshold.
- Tried to open GOV.UK VAT Notice 708/6, legislation.gov.uk (VATA Sch 8 Group 23), Commons Library CBP-8602 and ICAEW. All were blocked by the sandbox network.
- The search budget (shared with the other agents) then ran out. The remaining items rest on the researcher's understanding up to mid-2026, tagged [K], with the statutory reference given so that a professional can confirm them.

## 3. Detailed notes by topic

### 3.1 Company formation and Companies House (items 28–30)
- **Fees:** [K/U] online incorporation £100 and online confirmation statement £50 from 1 Feb 2026. **Confirm on GOV.UK "Companies House fees".** Amount is immaterial.
- **ID verification (ECCT Act 2023 s.64 inserting CA 2006 Part 10 provisions):** compulsory for new directors and people with significant control (PSCs) from 18 Nov 2025 [K]. In practice the owner must verify before incorporation. The electrician, if made a director, must verify too.
- **Registered office:** must be an "appropriate address" where documents reach a person and delivery can be acknowledged. PO boxes are not allowed. A registered email address is mandatory and is not published [K].
- **Duties:** annual confirmation statement; accounts; register of PSCs; statutory registers. Directors face personal fines for failures [K].
- **Economic crime:** the "failure to prevent fraud" offence (ECCT Act s.199, in force 1 Sept 2025) applies only to **large** organisations, so not to this company [K]. Anti-money-laundering supervision does not apply to a solar installer [K].

### 3.2 VAT (items 1–9)
- **Legislation:** zero rate – VATA 1994 Sch 8 Group 23 (installation of energy-saving materials in residential accommodation in GB, 1 Apr 2022 – 31 Mar 2027). Reduced rate after that – VATA 1994 Sch 7A Group 2, "Installation of energy-saving materials from 1st April 2027" (heading reported in search results) [S/K].
- **Budget 2026 (28 Oct 2026):** secondary sources say the zero rate **was not extended**. The Red Book reportedly lists the return to the reduced rate at para 6.215. They also report that installed **heat batteries** will get the 5% rate from 1 Apr 2027 by secondary legislation [S, unverified]. **Conflict:** one guide (wattproof.co.uk) says VAT Notice 701/19 extended "the zero rate" to 30 Jun 2027. The other sources tie the 30 Jun 2027 date to the **domestic electricity** zero rate, not to installations. Both are reported here; the weight of sources says installations end on 31 Mar 2027.
- **Batteries:** stand-alone and retrofit batteries have been included since 1 Feb 2024 (SI 2024/24) [S].
- **Conditions (understood) [K]:**
  - the supply must be installation **plus** materials by the same supplier. Materials sold without installation are standard-rated;
  - the building must be residential accommodation, or (since Feb 2024) used solely for a relevant charitable purpose;
  - subcontracted installation services in such buildings also qualify.
- **Key open check (row 2):** whether the social-policy / 60% conditions return for GB from 1 Apr 2027. The researcher believes they do not, but no source in this session confirmed it. **This is the single item most worth a professional's 10 minutes.**
- **Market-timing effect (not in study):** until 31 Mar 2027, competitors sell 5% cheaper on a like-for-like VAT-inclusive basis. Customers may rush to install before April 2027 (pull-forward), which could make demand weak in mid-2027, just as this company starts. **Not quantified (estimated effect unknown).** Pass to the market-demand workstream.

### 3.3 Corporation tax (items 10–13)
- 19% / 25% / marginal relief 3/200 between £50k and £250k [S, secondary]. The Corporate Tax Roadmap (Oct 2024) committed to keeping the main rate at 25% for this Parliament [K].
- **Losses** carried forward without time limit [K].
- **Capital allowances:** van and tools covered by the AIA. Budget 2026 FYA/WDA changes as reported in row 12 [S, unverified].
- Quarterly instalment payments apply only to large companies (profits over £1.5m), so not relevant here [K].

### 3.4 Employment (items 14–20)
- **Estimated on-costs on the study's three salaried staff** (method in rows 15–17): employer NIC net of the Employment Allowance about £1,275 plus pension about £2,243 = **about £3,518 a year (≈ £293 a month)** (estimated). The brief does not say whether the £11,711 a month of fixed costs includes these.
- **ERA 2025** [K/U]: the government roadmap phases it in from April 2026 to 2027. Dates should be confirmed on GOV.UK. Most relevant to a 3–5 person employer:
  - day-one SSP (adds roughly 3 waiting days per sickness spell);
  - **6-month unfair-dismissal qualifying period from 1 Jan 2027**, so the MCS-supervisor electrician gains protection after 6 months;
  - stronger harassment duties;
  - possible guaranteed-hours offers for any zero-hours staff.
- **Estimated cost:** £1–3k a year (HR retainer / advice plus extra SSP). Not sourced.

### 3.5 CIS and status (items 21–24)
- The company is a CIS **contractor** as soon as it pays day-rate installers or labour-only scaffolders [K].
- **Status risk** is the larger financial exposure, at £3.3k–£6.4k a year (estimated, row 24). It also carries back-pay and penalty risk if HMRC or a tribunal reclassifies the installers.
- **DRC:** no effect on sales to householders. It applies to VAT-registered subcontractors' 5% supplies from April 2027 [K].

### 3.6 Owner pay and dividends (items 25–27)
- No salary is lawful [K]. Dividends at 10.75% / 35.75% / 39.35% from April 2026 [K]. They are blocked while the profit-and-loss reserve is negative [K].
- **The £238k should be documented** as share capital and/or a director's loan [K].

---

## 4. Key findings that change the study

1. **The 0% → 5% assumption is right for the company's own sales:** the zero rate ends 31 Mar 2027 and, per secondary reports, the 28 Oct 2026 Budget did not extend it. Every install from Oct 2027 is at 5%. But **confirm that the post-April-2027 5% rate carries no social-policy / 60%-materials condition**. If it did, PV+battery jobs could be 20%: an estimated hit of about £1,403 per job, or about £47.7k in year 1. Sources: museco.co.uk; coolpowerco.co.uk; epcadvisor.co.uk; heatpumpsrenewablesjournal.co.uk; HoC Library CBP-8602 (via search summary); VATA 1994 Sch 7A Group 2.
2. **Competitors have a 5% price advantage until 31 Mar 2027, and demand may be pulled forward** into Q1 2027, before this company trades. This is a demand risk for mid-2027 that the study does not mention. Sources: same as finding 1.
3. **Employer on-costs need to be explicit.** Gross employer NIC is about £11,775 a year. The £10,500 Employment Allowance is available because the company has non-director staff, leaving net NIC of about £1,275. Pension adds about £2,243. Together that is **about £3.5k a year** (estimated). NLW rises to **£13.21 from 1 Apr 2027**, which caps the part-time admin role at about 25.5 h/week. Sources: GOV.UK LPC press release (listed in search); Affinia, employerscalculator.co.uk (secondary).
4. **CIS registration as a contractor and the status of day-rate installers are missing.** If the £250/day installers are in substance employees or workers, labour cost rises by an estimated **£3.3k–£6.4k a year** at year-1 volume. CIS does not settle status. Source: FA 2004 ss.57–77 and HMRC Employment Status Manual [K – confirm].
5. **VAT mechanics favour cash flow, but contribution must be on net revenue.** Registration is compulsory (threshold £90k, unchanged) and the company will reclaim about £1.0–1.2k of input VAT per job; postponed VAT accounting removes import-VAT cash lock-up; the Flat Rate Scheme must be avoided. If the study's contribution used VAT-inclusive prices, it is overstated by **about £561 per job / £19.1k in year 1** (estimated). Sources: Clive Owen LLP, Sage (secondary); VAT Notices 700/1, 733 [K].
6. **Corporation tax is 19% / 25% with marginal relief, unchanged for 2027/28** (secondary reports). Early losses carry forward without time limit. Dividends are blocked until accumulated losses are recovered, and SEIS/EIS relief is not available to a more-than-30% owner. So the owner should expect **no tax-efficient return of funds in years 1–2** unless part of the £238k is structured as a director's loan. Sources: Armstrong Watson, Accounts-OS (secondary); CA 2006 s.830; ITA 2007 [K].

## 5. Gaps / not found

- **No primary source was opened.** GOV.UK, legislation.gov.uk, the Commons Library and ICAEW were all blocked by the sandbox network ("host not allowed"). To finish verification, allow these hosts in the session's network settings and re-run, or have a professional check the references given.
- **The web-search budget was exhausted** after 6 searches (shared limit across agents). Not searched in this session:
  - Companies House fees for 2026/27;
  - ID-verification dates;
  - the ERA 2025 timetable;
  - SSP rate 2026/27;
  - auto-enrolment thresholds 2026/27;
  - CIS changes in Budgets 2025/2026;
  - dividend rates;
  - right-to-work extension commencement;
  - Companies House accounts-filing reform dates.

  All of these are marked [K] or [U].
- **Budget 2026 details** (28 Oct 2026) come only from secondary commentary. Not verified against HC 726 or OOTLAR. Some secondary pages looked unreliable.
- **Whether the post-April-2027 5% rate has conditions:** not found. High priority.
- **The study's own treatment** of VAT-inclusive vs net revenue, employer NIC, Employment Allowance, pension and insurance scope: not stated in the brief. The full study (Drive file) was not read for this task.
- **SSP weekly rate 2026/27, LEL/PT thresholds 2026/27 and 2027/28:** not stated / not verified.
