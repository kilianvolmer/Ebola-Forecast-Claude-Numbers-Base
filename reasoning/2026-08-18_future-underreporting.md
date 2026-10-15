# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-18 (Tuesday; from run context — no clock available)
**Output CSV:** `forecasts/future_underreporting/2026-08-18.csv` (36 data rows + header; 18 per country). No prior file existed for this date, so no `_v2` suffix.
**Prior companion:** `reasoning/2026-08-11_future-underreporting.md` — used as a **prior to be updated, not copied**. §7 lists what the new week of data forced me to change, including **two figures of the prior that the new data revised away** (the "decline" reading and the booking-date sensitivity figure).

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we now have, and how fast does it fill in?" It is **not** a four-week count forecast, and it is **not** the permanent undercount (`forecasts/underreporting/`). The only bridge to permanent underreporting is `still_unreported_fraction` at `+4` — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-08-15** (85 dated rows; 7 new rows since last week: 08-09…08-15); plus `national_cumulative_recovered_cases`, `national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths`, `national_suspected_cases_in_isolation`, `national_suspected_cases_under_investigation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator `latest_date`: cases **2026-08-11 / 4566**, deaths **2026-08-11 / 2128**, recovered **2026-08-11 / 918**, isolation **2026-08-11 / 570**; `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` still stop at **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11 / 91**. **All seven mirror files are `downloaded_this_run: false` and `used_local_cache: false` this run** — the mirror advanced 3 days (08-09…08-11) but was not re-fetched today. `insp_fallback` = **2026-08-15**, SitRep **N°93** (`insp.cd/sitrep-n093-mvebdb-15-08-2026/`), values cases **4945**, deaths **2325**, recovered **1040**. `insp_gap_fallbacks` add **08-12** (N°90), **08-13** (N°91), **08-14** (N°92) — each with a **deaths/recovered column swap** (§1.2) — plus the previously-seen 08-05, **08-06 artifact**, and the July gap fills |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **unchanged for a third consecutive week**; `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Still **only two** snapshots, 2026-07-21 and 2026-07-28, **identical in all 16 fields**: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed_all_time 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, total_persons_tested 2482, travellers_screened 5465, inbound 2105, outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_as_of_text` = "Tuesday, 28 July 2026", `dashboard_updated_relative` = "**Updated 21 days ago**" (was "10 days ago" last week, "7 days ago" the week before), `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` "20", `latest_total_persons_tested` "2482" |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged for a third week** — still exactly 3 superseded PDFs, newest `moved_at` 2026-07-28. No republication/supersession event in three weeks (§6.6) |
| `reasoning/2026-08-11_future-underreporting.md` | Prior. Its `r` = 0.95 (decline), its w/e 08-09 true cohort of 480, and its booking-date sensitivity range 0.10–0.16 are all **overturned** below (§3.1, §3.5, §2.3) |
| `reasoning/2026-08-04_future-underreporting.md` | Second-order prior; used only for the dump-spacing history and the 07-22 dump sizing that §3.2 re-derives |

**Authority / reconciliation.** DRC = INSP. Two channels now coexist and had to be reconciled:

1. **Mirror (08-09…08-11) vs INSP PDF fallback (08-12…08-15).** The mirror's per-indicator series is the processed INSP product and is more authoritative, but it stops at 08-11 and was not refreshed this run. Days 08-12…08-15 exist only as direct SitRep-PDF scrapes (N°90–93). I use the mirror where it exists and the PDF fallback beyond it, and I flag every fallback-only value.
2. **A deaths/recovered column swap on 2026-08-12, 08-13, 08-14 — new this week, and decisive to detect.** The combined CSV shows, in the `national_cumulative_confirmed_deaths` column, 634 / 749 / 777, and in `national_cumulative_recovered_cases`, 2184 / 2214 / 2272. Read literally the death series would run 2128 (08-11) → 634 → 749 → 777 → **2325 (08-15)**, grossly non-monotone for a cumulative. Under the swap hypothesis the deaths run **2128 → 2184 → 2214 → 2272 → 2325**: monotone, with plausible daily steps **+56, +30, +58, +53**, bracketed at both ends by clean values (08-11 from the mirror, 08-15 from SitRep N°93 whose columns are *not* swapped). The swap reading is therefore forced by monotonicity. **I adopt deaths = 2184 / 2214 / 2272 for 08-12/13/14 and treat `recovered` on those three days as unusable** (634/749/777 fits neither deaths nor recovered — recovered goes 918 at 08-11 → 1040 at 08-15, so it cannot dip to 634 — so that column carries some third, unidentified SitRep quantity). Recovered is therefore read only at its clean endpoints 08-11 (918) and 08-15 (1040).
3. **The 2026-08-06 artifact row (cases 5 / deaths 53 / recovered 3 / suspected 4 / isolation 2) remains excluded**, as last week — arithmetically impossible as national cumulatives.

With those three fixes, cases (8 → 4945), deaths (4 → 2325) and recovered (1 → 1040, at its clean points) are **monotone non-decreasing over every used row**.

Uganda = national MoH dashboard, single source, and for the **third** consecutive week it supplied no new information. Countries and metrics are kept strictly separate; no series were merged. **Basis:** confirmed cases and confirmed deaths only; suspected counts are used *as pipeline evidence about delay*, never added to any count.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a Thursday, so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Month offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212.
- **2026-08-18** = 212 + 18 = day **230**; (230 − 1) mod 7 = 229 − 224 = 5 ⇒ Thursday + 5 = **Tuesday** ✓ (matches the three prior runs, all Tuesdays).
- **2026-08-16** = day **228**; 227 − 224 = 3 ⇒ **Sunday** ✓ (a valid week-ending).
- **2026-08-15** = day **227**; 226 − 224 = 2 ⇒ **Saturday** ✓.
- Independent check: **2026-07-28** = day 209; 208 − 203 = 5 ⇒ **Tuesday**, matching the Uganda metadata's "Tuesday, 28 July 2026" ✓. And 07-28 + 21 days = **08-18** = forecast_date, matching `dashboard_updated_relative` = "Updated 21 days ago" — so the Uganda scrape did run today (§4).

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (same as all three priors).

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-08-16** (epi week Mon 2026-08-10 → Sun 2026-08-16). This is the most recent reporting week — just ended as of forecast_date 08-18 — and the cohort whose completeness is assessed.
- **`anchor_date` = 2026-08-15 for DRC** (newest usable datum: cases 4945 / deaths 2325, SitRep N°93) and **2026-07-28 for Uganda** (`dashboard_as_of_date`; the case series also still ends 07-28). Anchors are country-specific and carried per row: the two systems now differ by **18 days** in staleness, and that difference *is* part of the answer.
- **Anchor position is unchanged from last week and again dominates the DRC headline.** The anchor (08-15) falls **one day before** the week end (08-16), so the final cohort day has **zero** observation. Cohort-day ages at anchor: 08-10 → 5, 08-11 → 4, 08-12 → 3, 08-13 → 2, 08-14 → 1, 08-15 → 0, **08-16 → unobservable (F = 0)**. Structurally identical to the 08-11 and 07-28 runs.
- **Horizons.** +1 = 2026-08-23, +2 = 2026-08-30, +3 = **2026-09-06**, +4 = **2026-09-13** (successive Sundays; 08-16 + 7 = 08-23 ✓; 08-30 + 7 = 09-06 ✓ since August has 31 days; 09-06 + 7 = 09-13 ✓). Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition, and a booking-date figure the new data corrected

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 08-10 → 08-16, deaths that **occurred** in that window — not of cases whose lab confirmation happened to be *booked* in that week. That is what makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Sensitivity to this choice — now measured out-of-sample rather than asserted.** Last week I stated that under a *booking-date* cohort ("by how much will the printed week increment be revised?") the DRC figure would be ≈ 0.10–0.16. The completed data falsify that: at the equivalent anchor position (6 of 7 days), week 08-03…08-09 read **407** cases; the completed week reads **579**. So the booking-date truncation for that week was
**1 − 407/579 = 0.297**, not 0.10–0.16 — because a reconciliation dump (+172 cases, +95 deaths) landed on the seventh day, 08-09 (§3.2).
For the current week the 6-day partial is **564** (08-10…08-15) and the surrounding daily rate is ~95–100/day, so the no-dump expectation for 08-16 gives 1 − 564/660 = **0.145**, and a dump-on-08-16 scenario gives 1 − 564/740 = **0.238**. I therefore quote **≈ 0.15 (range 0.10–0.25)** as the booking-date variant, weighted toward the no-dump case because the last dump was only 7 days before the week end (§3.2). Anyone consuming this CSV as "revision of the printed increment" must use that figure, not the 0.733 headline. The epidemiologically meaningful backfill question is necessarily occurrence-based.

### 2.4 Countries included / excluded

- **DRC — included.** Large, ongoing, and now visibly *accelerating* transmission: 4945 confirmed cases / 2325 confirmed deaths at 08-15.
- **Uganda — included per run context, with the caveat now at its strongest.** `local_cases` = 5 alongside `imported_cases` = 15 ⇒ documented in-country onward transmission, so this is **not** a single-imported / medevac-only situation and is not excludable on those grounds. But it is almost certainly over: `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days**, last case **2026-06-21**, which is **56 days** before the cohort week end 08-16 — more than 2.5 of the dashboard's own 21-day contact-follow-up periods (`contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%** closed), with `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and 18 recoveries + 2 deaths = 20 = every case resolved. **The expected true size of Uganda's current-week cohort is ≈ 0, so all Uganda fractions must be read as conditional on a case/death actually having occurred in 08-10 → 08-16.** Implied late counts ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no imported-case-only country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the ISO (Sunday-ending) grid — the prior's "decline" is overturned

Cumulative confirmed read off `DRC_numerical_data_daily.csv` at each Sunday. 06-28 is absent → midpoint of 06-27 (1274 / 360) and 06-29 (1333 / 399): cases 1303.5 → **1304**, deaths 379.5 → **380**. **08-16 is absent**, so the current week is shown as its 6-day partial (08-10…08-15). Crucially, **08-09 is now present (4381 / 2011)**, so the week that was a partial last week is complete.

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 05-17 | 13 | — | 4 | — |
| 05-24 | 105 | 92 | 10 | 6 |
| 05-31 | 321 | 216 | 48 | 38 |
| 06-07 | 550 | 229 | 101 | 53 |
| 06-14 | 808 | 258 | 192 | 91 |
| 06-21 | 1048 | 240 | 267 | 75 |
| 06-28 (interp) | 1304 | 256 | 380 | 113 |
| 07-05 | 1624 | 320 | 521 | 141 |
| 07-12 | 1963 | 339 | 719 | 198 |
| 07-19 | 2423 | 460 | 967 | 248 |
| 07-26 | 3262 | **839** | 1437 | **470** |
| 08-02 | 3802 | **540** | 1707 | **270** |
| 08-09 | **4381** | **579** | **2011** | **304** |
| **08-16 (current)** | **4945 @ 08-15** | **564 over 6 d** | **2325 @ 08-15** | **314 over 6 d** |

**The single most important correction this week.** Last week I read w/e 08-09 as a 6-day partial of **407** cases = 67.8/day and concluded "the booked series has moved from plateau to decline (~−12% cases, ~−10% deaths week-over-week)". The completed week is **579** = **82.7/day** — i.e. **+7.3%** over w/e 08-02, not −12%. The 6-day partial understated the completed week's rate by 1 − 67.8/82.7 = **18.0%**. **There was no decline; there was right-truncation plus the worst publication week of the outbreak.** I record this as the prior's central reading being revised away.

**Rates per day, the only fair comparison given the partial week:**
- cases: w/e 07-26 organic (839 − 296 dump excess, §3.2) = 543/7 = **77.6/day**; w/e 08-02 = 540/7 = **77.1/day**; w/e 08-09 = 579/7 = **82.7/day**; w/e 08-16 (6 d) = 564/6 = **94.0/day**.
- deaths: w/e 07-26 organic (470 − 199) = 271/7 = **38.7/day**; w/e 08-02 = 270/7 = **38.6/day**; w/e 08-09 = 304/7 = **43.4/day**; w/e 08-16 (6 d) = 314/6 = **52.3/day**.

Week-over-week ratios of booked rate: cases 0.994 → **1.073** → **1.137**; deaths 0.997 → **1.124** → **1.205**.

**Independent windowing check (removes the Sunday-grid / gap artefacts).** Cumulative differences over strict 7-day and 5-day windows:
- 07-27 (3360) → 08-03 (3874) = 514/7 = **73.4** cases/day; deaths 1751 − 1487 = 264/7 = **37.7**/day
- 08-03 (3874) → 08-10 (4449) = 575/7 = **82.1** cases/day; deaths 2061 − 1751 = 310/7 = **44.3**/day
- 08-10 (4449) → 08-15 (4945) = 496/5 = **99.2** cases/day; deaths 2325 − 2061 = 264/5 = **52.8**/day
Ratios: cases 1.119 then 1.208; deaths 1.175 then 1.192. **Every consistent windowing shows acceleration of the booked series of roughly +12% to +20% per week.**

**Counter-evidence, stated so it is not buried.** A dump-adjusted matched 12-day comparison gives ~flat: 07-21 → 08-02 = 3802 − 2536 = 1266/12 = 105.5/day, minus the 07-22 dump excess 296 ⇒ **80.8/day organic**; 08-03 → 08-15 = 4945 − 3874 = 1071/12 = 89.3/day, minus the 08-09 dump excess 91 ⇒ **81.7/day organic** — a ratio of 1.011 over 12 days ≈ **+0.6%/week**. This construction is partly circular (the 08-09 "excess" is measured against a baseline that averages a depressed pre-week and an elevated post-week), but it is the honest low end and it is why my growth range extends down to 0.95 (§3.4).

**Publication cadence has recovered sharply — the second big change.** Usable published confirmed-case values inside the cohort week: 08-10 ✓, 08-11 ✓, 08-12 ✓, 08-13 ✓, 08-14 ✓, 08-15 ✓, 08-16 ✗ (no row) ⇒ **6 of 7 days (86%)**, against **3 of 7 (43%)** last week. Mean days-to-next-usable-publication over the six observable cohort days = 0 + 0 + 0 + 0 + 0 + 0 = **0.0 days**, versus **1.0** last week and **0.43** the week before — the best cadence of the outbreak. The offsetting defect is qualitative, not quantitative: the **deaths/recovered swap on 3 of those 6 days** (§1.2), and the total absence of `suspected`, `isolation` and `under_investigation` fields for 08-12…08-15.

### 3.2 The 2026-08-09 dump — a new, much shallower one; and the 07-22 dump re-derived

Daily increments (differences of the cumulative columns; the 08-06 artifact row excluded, so 08-05…08-08 is one 4-day block; 08-12/13/14 deaths from the swap correction of §1.2):

| date | Δ cases | Δ deaths |
|---|---|---|
| 07-21 | +63 | +34 |
| **07-22** | **+369** | **+236** |
| 07-23 | +68 | +40 |
| 07-24 | +102 | +45 |
| 07-25 | +125 | +51 |
| 07-26 | +62 | +32 |
| 07-27 | +98 | +50 |
| 07-30 | +245 over 3 d = 81.7/day | +100 / 3 d = 33.3/day |
| 07-31 | +69 | +34 |
| 08-01 | +74 | +36 |
| 08-02 | +54 | +50 |
| 08-03 | +72 | +44 |
| 08-04 | +99 | +50 |
| 08-08 | +236 over 4 d = 59.0/day | +115 / 4 d = 28.8/day |
| **08-09** | **+172** | **+95** |
| 08-10 | +68 | +50 |
| 08-11 | +117 | +67 |
| 08-12 | +99 | +56 |
| 08-13 | +62 | +30 |
| 08-14 | +116 | +58 |
| 08-15 | +102 | +53 |

**The prior predicted this dump's date.** §3.2 of `reasoning/2026-08-11_future-underreporting.md` computed a mean dump spacing of 18.3 days from 07-22 and wrote "the next batch was due ≈ **08-09**". A batch landed on **08-09**. That is the cleanest out-of-sample validation available in this repo, and it is why I keep using dump spacing to place the +1/+2 split.

**Sizing the 08-09 dump.** Pre-window baseline 08-03…08-08 = 407/6 = **67.8** cases/day; post-window baseline 08-10…08-15 = 564/6 = **94.0** cases/day; symmetric baseline (67.8 + 94.0)/2 = **80.9** ⇒ excess ≈ 172 − 80.9 = **91 cases**. Deaths: pre 209/6 = **34.8**/day, post 314/6 = **52.3**/day, baseline **43.6** ⇒ excess ≈ 95 − 43.6 = **51 deaths**.

**Re-derivation of the 07-22 dump (unchanged, third week of stability).** Pre-dump 07-18…07-21 case mean = (77+79+50+63)/4 = **67.3**/day; the two following full weeks gave 77.1 and 82.7 ⇒ baseline band 67–83, take **73** ⇒ excess ≈ 369 − 73 = **296 cases**. Deaths: 07-18…07-21 mean = 138/4 = **34.5**/day; following weeks 38.6, 43.4 ⇒ baseline **37** ⇒ excess ≈ 236 − 37 = **199 deaths**. (289/198 two runs ago, 296/199 last run, 296/199 now — stable to ±3%.)

What the two dumps together measure:
1. **Batch lethality.** 07-22: 199/296 = **0.672**. 08-09: 51/91 = **0.564**. Both well above the cumulative CFR (0.455 then, 0.470 now) ⇒ backlog is persistently enriched in fatal / post-mortem-confirmed cases ⇒ **death backfill runs deeper than case backfill**, but the enrichment ratio fell from 1.48× to 1.20×.
2. **Relative depth at release.** 07-22: 296/2536 = **11.7%** of pre-dump cumulative cases, 199/1033 = **19.3%** of deaths ⇒ deaths **1.65×** as deep. 08-09: 91/4209 = **2.16%** of cases, 51/1916 = **2.68%** of deaths ⇒ deaths **1.24×** as deep. **The backlog released is now 5.4× shallower for cases and 7.2× shallower for deaths than in July**, and the deaths-vs-cases gap has narrowed. This is the strongest single argument this week for a lower residual than last week's.
3. **Dump cadence, for the +1/+2 split — and it points the opposite way from last week.** Elevated joint case+death steps: 05-28/29, 06-29/30, 07-06, 07-22, **08-09** ⇒ gaps **32, 7, 16, 18** days; mean = 73/4 = **18.25 d**. From 08-09 the next batch is due ≈ **08-27**, with the observed spacing range (7–32 d) putting it anywhere from 08-16 to 09-10. At the anchor only **6 days** have elapsed since the last dump. Last week a dump was *overdue* and I loaded horizon +1; this week the central due date **08-27 falls inside horizon +2 (08-24…08-30)**. That reverses the adjustment: mass moves from +1 to +2 (§3.6).
4. **Between dumps the backfill is a trickle, not a batch.** Largest single-day case step in the six days since 08-09 is **+117** (08-11), against a mean of 94.0; deaths peak at +67. Nothing like +369/+236 or even +172/+95.

### 3.3 Right-truncation / backlog depth at the anchor

- **Throughput is up sharply — the clearest new signal.** The queue field is stale (below), so I use a clearance-rate measure that needs only in-repo confirmations and isolation stock: confirmations/day ÷ isolation stock.
  - 08-01…08-04: confirmations (3973 − 3748)/3 = **75.0**/day; isolation mean (690 + 707 + 717 + 674)/4 = **697.0** ⇒ ratio **0.1076/day**.
  - 08-09…08-11: confirmations (4566 − 4381)/2 = **92.5**/day; isolation mean (704 + 716 + 570)/3 = **663.3** ⇒ ratio **0.1394/day**.
  ⇒ **+29.6%** more confirmations produced per unit of isolated-suspect stock. Lab/classification turnaround has genuinely improved.
- **Outcome ascertainment nearly doubled.** `national_cumulative_recovered_cases`: 828 (08-08) → 869 (08-09) → 886 (08-10) → 918 (08-11) → **1040 (08-15)**. From 08-08 to 08-15: 212 over 7 days = **30.3/day**, against 101 over the previous 6 days = **16.8/day** ⇒ **+80%**. (Recovered on 08-12/13/14 is unusable per §1.2, but the 08-08 and 08-15 endpoints are both clean, so the rate is valid.)
- **Isolation stock at its lowest since 06-30.** 707 (08-02) → 717 → 674 → 595 (08-08) → 704 (08-09) → 716 (08-10) → **570 (08-11)**, the last value available. Block means: 08-02…08-04 = **699.3**; 08-08/08-09 = **649.5**; 08-10/08-11 = **643.0**. Falling stock alongside a *rising* confirmation rate is the signature of faster classification, not of fewer suspects.
- **Little's law, with the caveat that inflow is stale.** The only usable `national_cumulative_suspected_cases` (a *periodic*, not cumulative, count — §3.6) values are 08-01…08-04 = (227 + 275 + 301 + 270)/4 = **268.25/day**. With the cohort-week isolation mean 643.0 ⇒ mean residence = 643.0/268.25 = **2.40 days** (2.32 d last week, 2.37 d before). Taken at face value that is marginally *worse*, but the inflow numerator is 6–11 days stale and was itself falling, so I weight the clearance-rate measure (+29.6%) above it.
- **The queue evidence has gone dark, and this is the main countervailing signal.** `national_suspected_cases_under_investigation` has no value after **08-05 (14673)**; the mirror file's `latest_date` is **08-04 (13393)** and `downloaded_this_run: false`. `national_cumulative_suspected_cases` likewise stops at **08-04 (270)**. So the investigation-backlog ratio that drove last week's tail (2.30 unresolved added per confirmation, itself down from 3.39) **cannot be updated at all** — it is 10–11 days stale at the anchor. I therefore do not let the tail fall as far as the throughput evidence alone would justify.
- **Death-reporting channel degraded further.** `national_cumulative_suspected_deaths` has had **no value since 2026-07-11 (91)** — now **35 days** dark (was 28) — and appears in `missing_columns` for every one of SitReps N°90, 91, 92, 93. Direct in-repo evidence that death accounting remains the weaker, slower channel. Reinforced by the fact that the extraction defect this week hit **the deaths column specifically** (§1.2).
- **Cohort maturation in the crude CFR — accelerating.** 1707/3802 = 0.4490 (08-02) → 1916/4209 = 0.4552 (08-08) → 2011/4381 = 0.4590 (08-09) → 2128/4566 = 0.4661 (08-11) → **2325/4945 = 0.4702 (08-15)**.
  - 08-02 → 08-08: (0.4552/0.4490)^(1/6) − 1 = (1.01381)^(1/6) − 1 = **+0.229%/day** relative.
  - 08-08 → 08-15: (0.4702/0.4552)^(1/7) − 1 = (1.032863)^(1/7) − 1 = exp(0.032335/7) − 1 = **+0.463%/day**.
  - Excluding the 08-09 dump day, 08-09 → 08-15: (0.4702/0.4590)^(1/6) − 1 = exp(0.023978/6) − 1 = **+0.400%/day**.
  ⇒ Retrospective death attribution has **roughly doubled in pace** and is not finished.
- **The current week's bookings are the most death-enriched yet.** Incremental CFR 314/564 = **0.557**, against 304/579 = 0.525 (w/e 08-09), 270/540 = 0.500 (w/e 08-02) and the cumulative 0.470.
- **Pending-outcome reservoir still growing in absolute terms, shrinking as a share.** Confirmed cases with no recorded outcome = cases − deaths − recovered: 4209 − 1916 − 828 = **1465** (08-08) → 4566 − 2128 − 918 = **1520** (08-11) → 4945 − 2325 − 1040 = **1580** (08-15), i.e. **+115 in 7 days (+16.4/day)**, essentially the previous week's +16.2/day; as a share of cases, 34.8% → **31.9%** (falling, as outcome ascertainment outpaces case growth).

### 3.4 Resolving the trend (how much truncation to assign) — `r` flips back above 1

| Reading | Supporting evidence | Against |
|---|---|---|
| **Genuine re-acceleration** (r ≈ 1.10–1.25) | booked rate 77.1 → 82.7 → 94.0 cases/day and 38.6 → 43.4 → 52.3 deaths/day; strict-window check 73.4 → 82.1 → 99.2 cases/day; clearance rate +29.6%; recovered rate +80%; publication cadence 3/7 → 6/7 so the numbers are better observed, not worse | isolation stock roughly flat-to-down (699 → 650 → 643) does not corroborate a surge in suspects; capacity may be the binding constraint |
| **Catch-up masquerading as growth** (true r ≈ 0.95–1.02) | dump-adjusted matched 12-day windows give 80.8 → 81.7 cases/day = **+0.6%/week**; part of the elevated 08-10…08-15 rate is recovery from the depressed 08-05…08-08 block; the queue indicator is 10–11 days stale so I cannot see whether the backlog is being drained into the counts | the 08-05…08-08 shortfall was already made good by the 08-09 dump (08-05…08-09 = 408/5 = 81.6/day, in line with neighbours), so the 08-10…08-15 elevation is *additional* to that catch-up |

I take **`r` = 1.10/week central**, 90% range **0.95–1.28**. Daily factor g = 1.10^(1/7) = exp(0.0953102/7) = exp(0.0136157) = **1.013709**. This **reverses last week's r = 0.95 (90% 0.82–1.12)**; the two ranges overlap only in 0.95–1.12, which is the honest measure of how much the completed week moved the picture.

### 3.5 Daily reporting curve F(d) for DRC cases, and its validation

Let F(d) = P(an occurrence is booked in a SitRep within d days). Calibrated to: isolation residence ~2.4 d + care-seeking + the anchor's 1-day shortfall, sped up by the **+29.6%** clearance rate and the **0.0-day** publication lag; a slow tail held up by the stale queue and the insecure-zone drag; a small permanent residual raised slightly (asymptote 0.963 → **0.968**) because the 08-09 dump released a backlog only **2.16%** deep versus 11.7% on 07-22.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .035 | .105 | .23 | .385 | .525 | .635 | .720 |

continuing .780 .822 .853 .877 .896 .910 .921 (d = 7…13); .930 .937 .943 .948 .952 .955 .958 (14…20); .960 .962 .963 .964 .965 .966 .966 (21…27); .967 .967 .967 .968 .968 .968 .968 (28…34).

Median: F(3) = .385, F(4) = .525 ⇒ median ≈ **3.8 days** (last week 4.5 d). Mean lag conditional on ever being reported, E[d] = Σ_d (1 − F(d)/F(∞)), summed term by term over d = 0…34 = **5.21 days**.

**Growth weights.** Cohort days 08-10 (i = 0) … 08-16 (i = 6), w_i = g^i with g = 1.013709:
w = 1.000000, 1.013709, 1.027606, 1.041693, 1.055974, 1.070450, 1.085125; **Σw = 7.294557**.

**On-time fraction at the actual anchor (08-15).** Ages 5, 4, 3, 2, 1, 0 for 08-10…08-15 and **no observation for 08-16 (F = 0)**:
.635(1.000000) + .525(1.013709) + .385(1.027606) + .23(1.041693) + .105(1.055974) + .035(1.070450) + 0(1.085125)
= 0.635000 + 0.532197 + 0.395628 + 0.239589 + 0.110877 + 0.037466 + 0 = **1.950757**; / 7.294557 = **0.2674**.
⇒ **`unreported_this_week` = 1 − 0.267 = 0.733.**

*Robustness to the curve choice:* re-running the same weights with **last week's** (slower) curve gives 0.590000 + 0.486580 + 0.349386 + 0.208339 + 0.092926 + 0.029973 = 1.757204; /7.294557 = 0.2409 ⇒ 0.759. So this week's curve speed-up moves the headline by only **−0.026**; the level is again dominated by **anchor position**, not curve shape.

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4):
- **+1** (F = .921 .910 .896 .877 .853 .822 .780): 0.921000 + 0.922475 + 0.920735 + 0.913565 + 0.900746 + 0.879910 + 0.846398 = **6.304829**; /7.294557 = **0.8643** ⇒ still 0.1357
- **+2** (.958 .955 .952 .948 .943 .937 .930): 0.958000 + 0.968092 + 0.978281 + 0.987525 + 0.995784 + 1.003012 + 1.009166 = **6.899860**; /7.294557 = **0.9459** ⇒ still 0.0541
- **+3** (.966 .966 .965 .964 .963 .962 .960): 0.966000 + 0.979243 + 0.991640 + 1.004192 + 1.016903 + 1.029773 + 1.041720 = **7.029471**; /7.294557 = **0.9637** ⇒ still 0.0363
- **+4** (.968 .968 .968 .968 .967 .967 .967): 0.968000 + 0.981270 + 0.994723 + 1.008359 + 1.021127 + 1.035125 + 1.049316 = **7.057920**; /7.294557 = **0.9676** ⇒ still 0.0324

Pure-curve increments: late +1 = 0.7326 − 0.1357 = **0.5969**, +2 = **0.0816**, +3 = **0.0178**, +4 = **0.0039**, residual **0.0324**. (Sum 0.7002 + 0.0324 = 0.7326 ✓)

**Validation — decompose the observed 564, and score last week's forecast.**
With F(∞) = 0.968, steady-state bookings/day = 0.968 × I(t − 5.21). Observed 08-10…08-15 = **94.0/day** ⇒ I ≈ 94.0/0.968 = **97.1/day**, referring to incidence centred at 08-12.5 − 5.21 ≈ **08-07.3**. Rolling forward 5.7 days to the cohort centre 08-13: I(08-13) ≈ 97.1 × exp(5.7 × 0.0136157) = 97.1 × 1.0807 = **104.9/day** ⇒ **true cohort ≈ 104.9 × 7 = 734**. Adopt **≈ 735 true cases** in 08-10…08-16 (roughly 640–830 across r ∈ [0.95, 1.28]).
Consistency check: a *complete* week's bookings/true-of-week is c = 0.968 × r^(−5.21/7) = 0.968 × exp(−0.7443 × 0.0953102) = 0.968 × 0.93152 = **0.902**. Applied to w/e 08-09: booked 579 ⇒ true ≈ 579/0.902 = **642** — and the direct rate route gives 82.7/0.968 = 85.4/day centred 07-31.8, rolled 5.2 d to 08-06 ⇒ 91.6/day × 7 = **641** ✓ (two independent routes agree to 0.2%).
Then on-time-in-report from the current cohort = 0.2674 × 735 = **196** cases, so of the **564** booked in 08-10…08-15, ≈ **368 (65.2%) were late reports for earlier cohorts** = **61.3/day of trickle backfill**, up 28% from last week's 47.8/day — matching the independently measured **+29.6%** clearance-rate rise almost exactly. That coincidence is not forced and is my main check that the curve and the growth rate are mutually consistent.
**Scoring last week's +1.** The 08-11 run predicted `late_report_+1` = 0.530 of a true w/e 08-09 cohort it put at **480**, i.e. **254** late cases arriving in 08-10…08-16. The re-estimated true w/e 08-09 cohort is **641** (+34%, driven by r flipping to 1.10 and by that week's booked rate turning out to be 82.7/day, not 67.8/day). Against 6 of the 7 days of window +1, observed total backfill from *all* cohorts was ≈ 368 cases (≈ 429 scaled to 7 days), of which the prior's own profile assigns 0.530 × 641 = **340** to the w/e 08-09 cohort alone — i.e. ~79% of observed backfill from one cohort, leaving a plausible ~21% for older cohorts. **The prior's 0.530 is validated as roughly right in fraction terms even though its count was too low**, because the fraction is what this file forecasts. I nevertheless again shade the raw curve's +1 (0.597) downward, for the reasons in §3.6.

### 3.6 From F to the reported quantities — DRC cases

Two adjustments to the pure curve, each with its cited evidence:

1. **Slow the +1 arrival** from the curve's 0.597 to **0.545**. Evidence: curve-based +1 values have over-predicted in each prior run; the next reconciliation dump is due ≈ **08-27**, inside horizon **+2**, not +1 (only 6 days had elapsed since the 08-09 dump at the anchor, versus 17 last week); and the investigation-queue indicator is **10–11 days stale**, so I cannot confirm the deep backlog is clearing.
2. **Move the freed mass mainly to +2** (raw 0.082 → **0.115**), with small top-ups at +3 (0.018 → **0.028**) and +4 (0.004 → **0.012**), and **hold the residual at the curve's level, 0.033** (curve 0.0324). The shallow 08-09 dump (2.16% depth vs 11.7%), the +29.6% clearance rate, the +80% recovered rate and the 6/7 publication cadence all argue for a lower residual than last week's 0.040; the dark queue field, the 35-day-dark suspected-deaths channel and three weeks with no republication event argue against cutting it further.

| quantity | +1 (08-23) | +2 (08-30) | +3 (09-06) | +4 (09-13) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.545** | **0.115** | **0.028** | **0.012** |
| `still_unreported_fraction` (cumulative) | **0.188** | **0.073** | **0.045** | **0.033** |

Coherence: 0.545 + 0.115 + 0.028 + 0.012 = 0.700; 0.700 + 0.033 = **0.733** = `unreported_this_week` ✓. Cumulative: 0.733 − 0.545 = 0.188; − 0.115 = 0.073; − 0.028 = 0.045; − 0.012 = 0.033 ✓ (non-increasing ✓).

**Intervals on the headline** come from the median onset→booking lag, re-running the §3.5 growth-weighted anchor arithmetic (08-16 still at F = 0) on steeper/flatter curves:
- median lag **2.5 d** (F(0…5) ≈ .06 .17 .34 .55 .68 .77): numerator = 0.770000 + 0.689322 + 0.565183 + 0.354176 + 0.179516 + 0.064227 = 2.622424; /7.294557 = 0.3595 ⇒ unreported **0.640**
- median lag **7 d** (F(0…5) ≈ .015 .05 .12 .21 .31 .42): numerator = 0.420000 + 0.314250 + 0.215797 + 0.125003 + 0.052799 + 0.016057 = 1.143906; /7.294557 = 0.1568 ⇒ unreported **0.843**

⇒ 90% **[0.635, 0.845]**, 50% **[0.700, 0.770]**. The +1 interval stays wide (90% [0.360, 0.685]) and the +2 interval is right-skewed (90% hi 0.265) precisely because the next dump's central due date sits inside +2 with a 7–32-day empirical spread.

**Note on non-revision (bears on §2.3).** With the 08-06 artifact excluded and the 08-12/13/14 swap corrected, cases, deaths and recovered are **monotone non-decreasing over every used row** (cases 8 → 4945, deaths 4 → 2325, recovered 1 → 1040). INSP never revises a published confirmed cumulative down; all correction arrives as forward additions. The *non-confirmed* fields behave differently: `national_cumulative_suspected_cases` is non-monotone (…301, 270), confirming it is a *periodic* count despite its name, and `national_suspected_cases_under_investigation` was revised down by 416 on 08-02 (found last week) and swings ±~1000 day-to-day. Those fields are used only as inflow/queue rates, never as counts.

### 3.7 DRC deaths

Same construction with a slower curve F_d (median ≈ **5.5 days**, versus 3.8 d for cases; last week 6.0 d). Justification, every item from §3.2–§3.3: batch CFR **0.564** in the 08-09 dump and **0.672** in the 07-22 dump vs cumulative 0.470; dump depth at release **2.68% of deaths vs 2.16% of cases = 1.24×** (was 1.65× in July); `national_cumulative_suspected_deaths` unpublished **35 days** and in `missing_columns` for all of SitReps N°90–93; the extraction defect this week hit **the deaths column** specifically; crude CFR climbing at **+0.463%/day** (+0.400%/day excluding the dump day), roughly double the previous week's +0.229%/day; the current week's incremental CFR **0.557** — the highest yet; and **1580** confirmed cases with no recorded outcome at 08-15 (up +115 from 08-08).

F_d: .022 .068 .150 .255 .360 .455 .545 (d = 0…6); .625 .688 .736 .773 .803 .827 .846 (7…13); .862 .875 .886 .895 .903 .909 .914 (14…20); .918 .921 .924 .926 .928 .930 .931 (21…27); .933 .934 .935 .936 .937 .937 .938 (28…34). Median = 5 + (0.500 − 0.455)/(0.545 − 0.455) = **5.5 d**; asymptote 0.938 (up from 0.930, for the same shallow-dump reason as cases).

At the anchor (ages 5…0 plus 08-16 at F = 0, same weights):
.455(1.000000) + .360(1.013709) + .255(1.027606) + .150(1.041693) + .068(1.055974) + .022(1.070450) + 0
= 0.455000 + 0.364935 + 0.262040 + 0.156254 + 0.071806 + 0.023550 = **1.333585**; /7.294557 = **0.1828**
⇒ `unreported_this_week` ≈ **0.817**.

Cumulatives:
- **+1** (F_d = .846 .827 .803 .773 .736 .688 .625): 0.846000 + 0.838337 + 0.825168 + 0.805229 + 0.777197 + 0.736470 + 0.678203 = **5.506604**; /7.294557 = **0.7549** ⇒ still 0.2451
- **+2** (.914 .909 .903 .895 .886 .875 .862): 0.914000 + 0.921461 + 0.927928 + 0.932315 + 0.935593 + 0.936644 + 0.935378 = **6.503319**; /7.294557 = **0.8915** ⇒ still 0.1085
- **+3** (.931 .930 .928 .926 .924 .921 .918): 0.931000 + 0.942749 + 0.953618 + 0.964608 + 0.975720 + 0.985884 + 0.996145 = **6.749724**; /7.294557 = **0.9253** ⇒ still 0.0747
- **+4** (.938 .937 .937 .936 .935 .934 .933): 0.938000 + 0.949845 + 0.962867 + 0.975025 + 0.987336 + 0.999800 + 1.012422 = **6.825295**; /7.294557 = **0.9357** ⇒ still 0.0643

Pure-curve increments: +1 = 0.572, +2 = 0.137, +3 = 0.034, +4 = 0.010, residual 0.064.

Adjusted exactly as in §3.6 (slow +1, load +2 for the 08-27 dump due date), with the residual set to **0.058** so that the deaths:cases residual ratio is 0.058/0.033 = **1.76×** — deliberately between the 07-22 dump's directly measured **1.65×** depth ratio and last week's adopted 1.80×, and *above* the 08-09 dump's **1.24×** because that dump is a single small sample (91 cases / 51 deaths) while the 35-day-dark suspected-death channel and the doubled CFR-climb rate argue against convergence:

| quantity | +1 (08-23) | +2 (08-30) | +3 (09-06) | +4 (09-13) |
|---|---|---|---|---|
| `late_report_fraction` | **0.520** | **0.175** | **0.045** | **0.019** |
| `still_unreported_fraction` | **0.297** | **0.122** | **0.077** | **0.058** |

Coherence: 0.520 + 0.175 + 0.045 + 0.019 = 0.759; + 0.058 = **0.817** ✓; cumulative 0.817 − 0.520 = 0.297 → 0.122 → 0.077 → 0.058 ✓.
Headline interval: the case curve (median 3.8 d) applied to deaths ⇒ **0.733**; a median-9-day curve (F_d(0…5) ≈ .010 .033 .080 .142 .218 .295) ⇒ numerator 0.295000 + 0.220989 + 0.145920 + 0.083335 + 0.034847 + 0.010705 = 0.790796; /7.294557 = 0.1084 ⇒ **0.892**. ⇒ 90% **[0.725, 0.890]**, 50% **[0.783, 0.848]**.

Deaths sit **0.084 above cases** at horizon 0 (0.817 vs 0.733) and carry a residual **1.76×** as large — consistent with, though no longer identical to, the depth ratios the two dumps measured directly (1.65× in July, 1.24× in August).

---

## 4. Uganda — truncation and delay-shape evidence

**Uganda contributed no new data for a third consecutive week, and the anchor again precedes the entire cohort week — by more than before.** `numerical_data_uganda_cases.csv` still ends **2026-07-28** with **66 rows**; `numerical_data_uganda_numerical_values.csv` still has only the 07-21 and 07-28 snapshots, identical in all 16 fields; `dashboard_as_of_date` is still 2026-07-28. The only field that moved is `dashboard_updated_relative`, from "Updated 10 days ago" to "**Updated 21 days ago**". Since 07-28 + 21 = **2026-08-18** = forecast_date exactly, this run's Uganda scrape *did* execute today and found the dashboard still frozen at 07-28. The freeze is therefore confirmed, dated, and now **21 days** long — the longest interruption in a series that had **no gaps at all from 2026-06-11 to 2026-07-28** (66 rows over the 75 days 05-15 → 07-28 ⇒ only 9 missing days, all in 05-16…05-23 plus 06-10).

**Hard structural floor from day-coverage.** Anchor 07-28 vs cohort week 08-10 → 08-16: **all seven cohort days lie after the anchor**, and now by **13 to 19 days** (last week the gaps were 6–12 days). So **0/7 are observable** and the literal value of `unreported_this_week` is **1.000**. Because the brief requires avoiding the 1.00 extreme — and because a dashboard refresh could still deliver the whole cohort week at once — I adopt **0.980** for cases, 90% **[0.920, 0.997]**, 50% **[0.962, 0.991]**, a small increase on last week's 0.975 to reflect the doubled gap. **Read this as "essentially all of it, by construction", not as a fitted estimate.**

**Ascertainment itself is strong, which is why the backfill would be fast and the residual small** (all as-of the frozen 07-21/07-28 panel): `total_persons_tested` 2482 for 20 cases = **124.1 tests per confirmed case**; `alerts_verified` 594 / `total_alerts` 604 = **98.34%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%**; `travellers_screened` 5465 ⇒ active point-of-entry detection, consistent with 15 of 20 cases caught as importations. (`inbound` 2105 + `outbound` 1714 = 3819 ≠ 5465, so `travellers_screened` must include other categories; I use only the headline 5465 and do not lean on the split.) The freeze is therefore an interruption in an otherwise reliable system, and nearly all of the 0.980 is *recoverable publication lag*. But three weeks with no refresh is no longer plausibly a one-off lapse, so I move mass out of +1 into +2 (0.770 → 0.720 at +1; 0.135 → 0.180 at +2) and raise the residual (0.022 → **0.026** cases, 0.028 → **0.033** deaths).

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.980 | 0.720 | 0.180 | 0.040 | 0.014 | 0.260 | 0.080 | 0.040 | **0.026** |
| deaths | 0.984 | 0.685 | 0.205 | 0.044 | 0.017 | 0.299 | 0.094 | 0.050 | **0.033** |

Coherence: cases 0.720 + 0.180 + 0.040 + 0.014 = 0.954, + 0.026 = **0.980** ✓ (0.980 − 0.720 = 0.260 → 0.080 → 0.040 → 0.026 ✓). Deaths 0.685 + 0.205 + 0.044 + 0.017 = 0.951, + 0.033 = **0.984** ✓ (0.984 − 0.685 = 0.299 → 0.094 → 0.050 → 0.033 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution, and a death must be preceded by a case confirmation); the deaths:cases residual ratio 0.033/0.026 = **1.27×** is deliberately smaller than DRC's 1.76× because Uganda's gap is publication lag, not investigative backlog. With `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline in Uganda at all**.

**Read the Uganda column with its caveat:** the headline 0.980 is almost entirely *recoverable publication lag* (residual at +4 only 0.026), the opposite composition to DRC's, where a much lower headline (0.733) carries a residual of comparable size (0.033) built out of genuine investigative backlog.

---

## 5. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 08-10…08-16 ≈ **735** (§3.5; ~640–830 across r ∈ [0.95, 1.28]). Applying the adopted profile: ≈ 0.267 × 735 = **196** already in the 08-15 SitRep; **≈ 401** arriving as late reports in week +1 (by 08-23); ≈ **85** at +2; ≈ **21** at +3; ≈ **9** at +4; **≈ 24 still missing at +4**. (196 + 401 + 85 + 21 + 9 + 24 = 736 ≈ 735 ✓)
Cross-check: 196 on-time out of the 564 booked in 08-10…08-15 leaves **368** of backfill for earlier cohorts = **61.3/day**, and the independently measured clearance-rate rise was +29.6% against last week's 47.8/day ⇒ 47.8 × 1.296 = 61.9/day ✓.

**DRC deaths.** Booked in 08-10…08-15 = **314** over 6 days = 52.3/day; F_d(∞) = 0.938 ⇒ I_d ≈ 52.3/0.938 = **55.8/day**, referring to ~08-05.8 (mean lag ≈ 6.7 d for F_d) ⇒ rolled 7.2 days to the cohort centre 08-13: 55.8 × exp(7.2 × 0.0136157) = 55.8 × 1.103 = **61.5/day** ⇒ true cohort ≈ 61.5 × 7 = **431**, take **430**. Then ≈ 0.183 × 430 = **79** booked at anchor; **≈ 224** at +1; ≈ **75** at +2; ≈ **19** at +3; ≈ **8** at +4; **≈ 25 still missing at +4**. (79 + 224 + 75 + 19 + 8 + 25 = 430 ✓)
Internal check: implied true death:case ratio 430/735 = **0.585**, against the observed incremental 314/564 = 0.557, the cumulative 0.470 and the two dumps' 0.672 / 0.564. It sits just above the printed increment, as it must when the death curve is slower than the case curve, but **0.585 is a very high implied CFR and I flag it as an uncertainty (§6.5) rather than a finding.**

**Uganda.** `new_confirmed_cases` = 0 on all 37 days 06-22 → 07-28, last case 06-21 (**56 days** before the cohort week end), all 20 cases resolved, 0 admissions, 0 active contacts ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements — useful for interpreting any single case that does appear — not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **Last week's central reading was wrong in sign, and that is a warning about this week's.** I read a 6-day partial (407 cases) as evidence of a ~12% weekly decline; the completed week was 579, a 7% rise. The same trap is live now: the current 6-day partial (564) sits inside a week whose seventh day is unobserved, and whose predecessor's seventh day happened to carry a +172 dump. My defence is that this week I compare only *rates* on matched windows (§3.1) and that six independent indicators (clearance rate, recovered rate, incremental CFR, CFR-climb rate, publication cadence, trickle volume) all move the same way. But the possibility that the 08-10…08-15 elevation is catch-up rather than incidence remains, and it is why r = 1.10 carries a 90% floor of 0.95.
2. **The deaths/recovered column swap on 08-12/13/14 is a new, serious pipeline defect.** Monotonicity forces the correction (§1.2) and the endpoints 08-11 (mirror) and 08-15 (SitRep N°93) bracket it cleanly, so I am confident in the *deaths* reconstruction. But it means three of the six cohort-week days were mis-parsed in a way that a naive read would have taken at face value, and it destroys the recovered series on those days. If SitRep N°93 itself is swapped in some field I did use, the deaths level shifts. Related: **all seven mirror files are `downloaded_this_run: false` this run**, so 08-12…08-15 rest entirely on direct PDF scrapes with no mirror cross-check.
3. **The investigation-queue evidence has gone dark and cannot be updated.** `national_suspected_cases_under_investigation` stops at 08-05 (14673) / 08-04 (13393) and `national_cumulative_suspected_cases` at 08-04 (270) — 10–11 days stale at the anchor. Last week that ratio (2.30 unresolved added per confirmation, itself halved from 3.39) was the main argument for a lighter tail. I cannot re-measure it, so I substituted a clearance-rate proxy (+29.6%) and held the residual at the raw curve's value rather than cutting it further. If the queue has resumed growing, the residual (cases 0.033, deaths 0.058) is too low.
4. **The +1/+2 split rests on a four-gap dump-spacing sample** (32, 7, 16, 18 days; mean 18.25). It has now earned some credibility — the 08-11 run used it to predict a dump "due ≈ 08-09" and a dump landed on 08-09 — but four observations is four observations. If INSP reconciles inside 08-17…08-23, `late_report_+1` (0.545) is too low; if the batch lands near the 08-27 central date as I assume, +2 (0.115) is about right; if it slips past 08-30, +3 is too low. This drives the wide 90% [0.360, 0.685] on `late_report_+1` and the right-skewed [0.038, 0.265] on `+2`.
5. **The implied true CFR of 0.585 (§5) is uncomfortably high** and is a joint consequence of the death curve being slower than the case curve and of deaths' booked rate growing faster than cases' (+20.5% vs +13.7% w/w). If the true death curve is closer to the case curve, both the deaths headline (0.817) and the implied 430 are too high. The counterweight is that every direct death-channel indicator in the repo — dump lethality, the 35-day-dark suspected-deaths field, the incremental CFR of 0.557, the accelerating CFR climb — says deaths lag cases.
6. **`outdated_INSP_reports.csv` is unchanged for a third week and I did not lean on it.** Still exactly 3 rows, newest `moved_at` 2026-07-28 ⇒ **no republication event in three weeks**, weakly favouring a small residual. Read literally, the earlier supersession lags (53 d, 22 d, 70 d) would imply a revision tail beyond four weeks and a larger `still_unreported_+4`, but those `moved_at` events may be scraper filename dedup rather than INSP reissuing revised numbers, so they inform only the *direction*.
7. **The onset→booking lag is still not directly measured anywhere in this repo.** No line list, no onset-date epidemic curve, no lab turnaround field. F(d) is built from (a) isolation stock/flow residence ~2.4 d and the clearance-rate change, (b) the anchor's 1-day shortfall and the cohort week's 0.0-day publication lag, and (c) validated *as a result* against the decomposition of the 564 (§3.5). The headline is dominated by anchor position (±0.026 between this week's and last week's curves), but the *shape* — hence the whole +1…+4 profile — is not independently observed.
8. **Testing / surveillance scale-up cuts both ways.** The +29.6% clearance rate and +80% recovered rate both accelerate catch-up *and* surface older backlog into current bookings, which inflates the apparent growth rate and so inflates the estimated true cohort (735) and every implied count. My profile cannot separate these.
9. **Uganda is quantitatively conditional and its evidence is entirely stale.** The anchor (07-28) precedes the whole cohort week by 13–19 days, so the literal headline is 1.000 and my 0.980 is a deliberate non-extreme encoding, not a fitted value. With an expected cohort of ≈ 0 and a dashboard frozen 21 days, nothing can be validated. If the next refresh confirms Uganda has passed its end-of-outbreak criterion (last case 06-21, 56 days before the cohort week end; 98.80% of listed contacts have completed 21-day follow-up), the whole Uganda block becomes moot rather than wrong.
10. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed, verified by calendar arithmetic against the Uganda metadata's "Tuesday, 28 July 2026" and against 07-28 + 21 = 08-18. No `forecasts/turning_points/2026-08-18.csv` exists yet, so no cross-run calendar check was available this week.
11. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — DRC cases **0.033** (90% 0.010–0.098), DRC deaths **0.058** (0.017–0.135), Uganda cases **0.026** (0.007–0.092), Uganda deaths **0.033** (0.009–0.108) — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment, which must come from `forecasts/underreporting/`.

---

## 7. What changed from the prior (`reasoning/2026-08-11_future-underreporting.md`)

| quantity | prior (w/e 08-09) | now (w/e 08-16) | driver, with evidence |
|---|---|---|---|
| **growth factor `r`** | 0.95/week (90% 0.82–1.12) | **1.10/week** (90% 0.95–1.28) | **Revised away.** The prior's "decline" rested on a 6-day partial reading 407 cases (67.8/day). The completed week is **579 (82.7/day)**, +7.3% on w/e 08-02, and the current 6-day window runs at **94.0/day**. Strict-window check: 73.4 → 82.1 → 99.2 cases/day. Deaths likewise 37.7 → 44.3 → 52.8/day. |
| DRC cases `unreported_this_week` | 0.750 | **0.733** | Anchor position is unchanged (one day before week end, cohort day 08-16 blind), so the level is nearly unchanged; the −0.017 comes entirely from a faster curve (median 4.5 → **3.8 d**), justified by clearance rate **+29.6%**, recovered rate **+80%**, and publication cadence **3/7 → 6/7 days** with a 0.0-day mean lag. |
| DRC cases `late_report_+1` | 0.530 | **0.545** | Raw curve gives 0.597 (vs 0.587 last week); I shade less this week because the prior's 0.530 scored well out-of-sample (§3.5), but I still shade, because the next dump is due **08-27**, i.e. in +2. |
| DRC cases `late_report_+2` | 0.130 | **0.115** | Lower in absolute terms only because more mass sits in +1; as a share of the post-+1 remainder it is *higher* (0.115/0.188 = 61% vs 0.130/0.220 = 59%), reflecting the 08-27 dump due date. |
| DRC cases `still_unreported_+4` | 0.048 → 0.040 | **0.033** | The **08-09 dump released a backlog only 2.16% deep** (91 cases on a 4209 base) versus 11.7% on 07-22 — a 5.4× shallower release. Plus +29.6% clearance, +80% recovered throughput, no republication event in 3 weeks. Held at the raw curve's 0.0324 rather than lower, because the queue indicator is 10–11 days stale. |
| DRC deaths `unreported_this_week` | 0.823 | **0.817** | Same anchor mechanics; curve sped from median 6.0 → **5.5 d**; but the gap over cases *widened* (0.073 → 0.084) because the incremental CFR rose to **0.557** (from 0.514) and the crude-CFR climb roughly doubled to **+0.463%/day**. |
| DRC deaths `still_unreported_+4` | 0.080 → 0.072 | **0.058** | Deaths:cases residual ratio set to **1.76×** (was 1.80×), between the 07-22 dump's measured **1.65×** depth ratio and the 08-09 dump's **1.24×**. Absolute fall driven by the same shallow-dump evidence as cases. |
| DRC true cohort estimate for **w/e 08-09** | 480 cases / 250 deaths | **641 cases / ~340 deaths** | A correction to the prior, not a new forecast: driven by r flipping to 1.10 and by that week's booked total turning out to be 579, not the 407 visible at the time. **+34% on cases.** |
| booking-date sensitivity figure (§2.3) | "≈ 0.10–0.16" | **measured 0.297 for w/e 08-09; ≈ 0.15 (0.10–0.25) for w/e 08-16** | **Revised away by measurement.** At the equivalent 6-day anchor the printed w/e 08-09 increment was 407; completed it was 579 ⇒ 1 − 407/579 = 0.297, because a dump landed on the seventh day. |
| dump inventory | 4 events, mean spacing 18.3 d, next due ≈ 08-09 | **5 events (add 08-09), mean spacing 18.25 d, next due ≈ 08-27** | The prior's predicted date was hit. Consequence: last week a dump was 17 days *overdue* and I loaded +1; this week only **6 days** have elapsed and the due date falls in **+2**, so mass moves the other way. |
| DRC data-quality defect of the week | 08-06 impossible row; 08-07 empty extraction | **deaths/recovered column swap on 08-12, 08-13, 08-14** (08-06 still excluded) | New defect class. Corrected by monotonicity (§1.2): deaths = 2184 / 2214 / 2272; recovered unusable on those days. |
| Uganda cases `unreported_this_week` | 0.975 | **0.980** | Structural: anchor 07-28 now precedes cohort days by **13–19 days** (was 6–12). Still 0/7 days covered, literal floor 1.000; 0.980 is the intentionally non-extreme encoding. |
| Uganda deaths `unreported_this_week` | 0.980 | **0.984** | Same. |
| Uganda `late_report_+1` | 0.770 / 0.735 | **0.720 / 0.685** | Freeze lengthened 10 → **21 days** (`dashboard_updated_relative`, and 07-28 + 21 = forecast_date exactly, so the scrape did run today). A three-week freeze is no longer plausibly a one-off lapse; mass moves to +2. |
| Uganda `still_unreported_+4` | 0.022 / 0.028 | **0.026 / 0.033** | Nudged up for the same reason. |

Newly confirmed rather than changed: the trickle-between-dumps character of DRC backfill (max single-day step +117 since 08-09, against a 94.0/day mean); the death channel as the slower, more batch-driven one; and the value of dump-spacing as a +1/+2 allocator.

---

## 8. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓ (min 0.002, max 0.997)
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.545 + 0.115 + 0.028 + 0.012 = 0.700, + 0.033 = **0.733** ✓;
  DRC deaths 0.520 + 0.175 + 0.045 + 0.019 = 0.759, + 0.058 = **0.817** ✓;
  Uganda cases 0.720 + 0.180 + 0.040 + 0.014 = 0.954, + 0.026 = **0.980** ✓;
  Uganda deaths 0.685 + 0.205 + 0.044 + 0.017 = 0.951, + 0.033 = **0.984** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.188 ≥ 0.073 ≥ 0.045 ≥ 0.033 ✓; DRC deaths 0.297 ≥ 0.122 ≥ 0.077 ≥ 0.058 ✓; Uganda cases 0.260 ≥ 0.080 ≥ 0.040 ≥ 0.026 ✓; Uganda deaths 0.299 ≥ 0.094 ≥ 0.050 ≥ 0.033 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = **36 data rows** + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-08-16; +1…+4 → 2026-08-23 / 08-30 / 09-06 / **09-13**, successive Sundays ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-08-15 / 2026-07-28) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, `data/processed/outdated_INSP_reports.csv`, or the two prior reasoning files. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence and clearance-rate arithmetic and validated against the in-repo decomposition of the current week's 564 bookings ✓
- Data-quality exclusions and corrections declared: the **2026-08-06** row (5 / 53 / 3 / 4 / 2) excluded as a parsing artifact; **2026-08-12/13/14** deaths taken as **2184 / 2214 / 2272** via the monotonicity-forced column-swap correction, with `recovered` on those days discarded; **2026-08-07** still has no data ✓
