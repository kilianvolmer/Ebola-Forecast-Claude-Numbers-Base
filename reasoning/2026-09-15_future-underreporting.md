# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-15 (from run context — no clock, no web, no code execution)
**Output CSV:** `forecasts/future_underreporting/2026-09-15.csv` (36 data rows + header; 18 per country). No prior file existed for this date, so **no `_v2` suffix**.
**Prior companion:** `reasoning/2026-09-08_future-underreporting.md` — used as a **prior to be updated, not copied**. §7 scores it item by item. This week is the first in which the prior's *whole method* — cohort reconstruction, growth, curve scale, branch choice — is validated by the arriving data rather than partly overturned.

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we now have, and how fast does it fill in?" It is **not** a four-week count forecast, and it is **not** the permanent undercount (`forecasts/underreporting/…`). The only bridge to permanent underreporting is `still_unreported_fraction` at **+4** — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-09-12** (114 dated rows; **7 new rows** since the last run: 09-06 … 09-12, no rewrites of any earlier row); also `national_cumulative_recovered_cases` (now ends **09-10**) and `national_suspected_cases_in_isolation` (also ends **09-10**) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror plus an INSP-PDF parser fallback. Mirror per-indicator `latest_date` **2026-09-10** for all four core indicators — cases **7022**, deaths **3398**, recovered **1671**, isolation **837** — with `downloaded_this_run: false` **and** `used_local_cache: false` on *all seven* files (last run the four core files were `true`). The three suspect channels are unchanged for a **fifth** consecutive run: `national_cumulative_suspected_cases` **2026-08-04 / 270**, `national_suspected_cases_under_investigation` **2026-08-04 / 13393**, `national_cumulative_suspected_deaths` **2026-07-11 / 91**. `insp_fallback`: date **2026-09-12**, SitRep **N°121**, values cases **7200**, deaths **3475**, recovered **"7"**; `missing_columns` = isolation + the three suspect channels; `post_url` = `insp.cd/sitrep-n121-mvebdb-12-09-2026/`, `pdf_url` = `SitRep_MVEBDB_121_12_09_2026.pdf`. **Two new `insp_gap_fallbacks`**: **2026-09-12 (N°121)** and **2026-09-11 (N°120, cases 7113 / deaths 3437, only those two indicators found)**. `parser_preferred_dates` unchanged at **[2026-08-08, 2026-08-25]**; no new `github_parser_conflicts` |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **unchanged for a seventh consecutive week**; `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28; last case **2026-06-21** (value 1, cumulative 20) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Still only two snapshots, 2026-07-21 and 2026-07-28. `total_persons_tested` **2482 (07-21) / 3525 (07-28)** — **unchanged for a third consecutive week**, i.e. the one measured revision has gone **21 days** without a successor. All 15 other fields identical on both rows: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed_all_time 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, travellers_screened 5465, inbound 2105, outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_as_of_text` = "Tuesday, 28 July 2026", `dashboard_updated_relative` = "**Updated 49 days ago**" (42 → 49), `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` "20", `latest_total_persons_tested` "3525" |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged for a seventh week** — still exactly 3 superseded PDFs, newest `moved_at` 2026-07-28. **No republication/supersession event in seven weeks** |
| `reasoning/2026-09-08_future-underreporting.md` | Prior. Its cohort reconstruction (588), branch weights, r = 1.04, dump-due-09-10 call, booking-date variants, death-residence estimate and Uganda +1 = 0.430 are all scored in §7 |
| `forecasts/future_underreporting/2026-09-08.csv` | The prior's published numbers, scored in §7 |

**Authority / reconciliation.** DRC = INSP (national MoH institute), the authoritative source; Uganda = national MoH dashboard, single source. No aggregator is used for either. Two DRC channels coexist: the **mirror** (`INRB-UMIE/BDBV2026-Data`, now ending **09-10**) and the **INSP PDF parser** (now ending **09-12**). **For the first time the parser is the fresher channel, by two days** — the 09-11 and 09-12 rows exist only because of `insp_gap_fallbacks` on N°120 and N°121. The two standing reconciliations are retained unchanged: **2026-08-25 deaths = 2744** (INSP N°103 preferred over the mirror's 2755) and **2026-08-08 = 4294 / 1960** (parser preferred). No *new* disagreement this run.

### 1.1 Data quality in the cohort week: clean on the two metrics, thinner on the ancillaries

| date | cases | deaths | recovered | isolation | source channel |
|---|---|---|---|---|---|
| 09-07 | 6757 | 3267 | 1590 | 813 | mirror |
| 09-08 | 6843 | 3310 | 1611 | 833 | mirror |
| 09-09 | 6942 | 3349 | 1647 | 823 | mirror |
| 09-10 | 7022 | 3398 | 1671 | 837 | mirror (head) |
| 09-11 | 7113 | 3437 | — | — | parser N°120 |
| 09-12 | 7200 | 3475 | — | — | parser N°121 |
| **09-13** | *no row* | *no row* | *no row* | *no row* | — |

**Defect rate on cases and deaths: 0/6 = 0%** — a second consecutive fully clean cohort week (43% two runs ago, 57% three runs ago). Every used column is monotone non-decreasing. The series now has **45 consecutive complete daily rows on cases and deaths** (07-30 → 09-12: 2 + 31 + 12 = 45 days, no gaps). The ancillary columns *did* degrade: `recovered` and `isolation` are absent on 09-11 and 09-12 because `grid_indicators_found` for N°120/N°121 lists only cases/deaths (+recovered for N°121). That matters for the delay-scale proxies in §3.3, not for the counts.

**A junk value was correctly suppressed.** `insp_fallback` for 09-12 carries `national_cumulative_recovered_cases: "7"`, which is arithmetically impossible (recovered stood at 1671 on 09-10 and the series never falls). The combined CSV leaves 09-12 recovered **blank** — the pipeline dropped it. I likewise disregard it. **Earlier exclusions retained unchanged:** the 2026-08-05 row (cases "1", deaths "850") is excluded; the 2026-08-06 row's `suspected_cases` = 22 is disregarded. Neither affects any figure below. **Basis:** confirmed cases and confirmed deaths only; suspected counts are used *as pipeline evidence about delay*, never added to any count. Countries and metrics kept strictly separate; no series merged.

### 1.2 The publication channel, measured properly this week

SitRep numbering: **N°114 = 09-05** (prior run) → **N°120 = 09-11** → **N°121 = 09-12**. 121 − 114 = **7 report numbers over 7 calendar days**, so INSP published a SitRep on **every** day 09-06 … 09-12, Sunday 09-06 (N°115) included, with **no skipped number**. Every one of those seven days now has a complete cases/deaths row. This is the strongest publication-health signal in the record.

**Head lag of the data available to this run = 3 days** (anchor 09-12 vs forecast_date 09-15). Measured head lags across runs: 2 d (09-01), 3 d (09-08), **3 d** (this run). Note that the URL slug dates are *report* dates, not posting dates (N°121's slug and PDF both read 12-09-2026 = its data date; N°114's slug read 06-09-2026 against a 05-09 data date), so the repo contains **no** reliable measurement of INSP's posting lag — only of our own pipeline's reach, which has now been **exactly 3 days twice in a row**. §3.5 uses that stability, not a posting-lag assumption, to set the branch weights.

---

## 2. Frame

### 2.1 Calendar (verified by hand, and one correction to the run context)

2026-01-01 is a **Thursday** (2024-01-01 Monday; 2024 leap ⇒ 2025-01-01 Wednesday; ⇒ 2026-01-01 Thursday), so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Days-before-month: Jan 0, Feb 31, Mar 59, Apr 90, May 120, Jun 151, Jul 181, Aug 212, Sep 243, Oct 273.

- **2026-09-15** = 243 + 15 = day **258**; 257 = 7×36 + 5 ⇒ Thursday + 5 = **Tuesday**. The run context describes 2026-09-15 as a Monday; by Gregorian arithmetic it is a **Tuesday**, consistent with all seven prior runs having been Tuesdays (09-08 = day 251, 250 = 7×35 + 5 ⇒ Tuesday). **Independent in-repo confirmation:** `numerical_data_uganda_metadata.json` says `dashboard_as_of_date` 2026-07-28 with `dashboard_updated_relative` "Updated **49** days ago"; 07-28 = day 209, and 209 + 49 = **258 = 2026-09-15** ✓. The discrepancy is immaterial — week-endings are Sundays either way, and the most recent completed Sunday-ending week is 2026-09-13 under both readings — but it is recorded rather than silently absorbed.
- **2026-09-12** = day **255**; 254 = 7×36 + 2 ⇒ **Saturday** ✓ (the anchor is a Saturday, one day short of the week end — the same geometry as last week).
- **2026-09-13** = day **256**; 255 = 7×36 + 3 ⇒ **Sunday** ✓ (valid week-ending).
- **2026-09-07** = day **250**; 249 = 7×35 + 4 ⇒ **Monday** ✓ (valid week-start).
- **2026-10-11** = 273 + 11 = day **284**; 283 = 7×40 + 3 ⇒ **Sunday** ✓ (horizon +4).

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (same as all seven priors).

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-09-13** (epi week Mon 2026-09-07 → Sun 2026-09-13) — the most recent *completed* reporting week as of forecast_date 09-15, and the cohort whose completeness is assessed.
- **`anchor_date` = 2026-09-12 for DRC** (last dated row in the processed series; the data date of SitRep N°121) and **2026-07-28 for Uganda** (`dashboard_as_of_date`; the case series also still ends 07-28). Anchors are country-specific and carried per row: the two systems now differ by **46 days** in staleness, and that difference *is* part of the answer.
- **Anchor position.** Identical geometry to last week: the anchor sits **one day short** of the week end for **both** metrics.
  - cohort-day ages at anchor: 09-07 → 5, 09-08 → 4, 09-09 → 3, 09-10 → 2, 09-11 → 1, 09-12 → 0, **09-13 → unobserved (F = 0)** ⇒ **6 of 7** days for cases **and** 6 of 7 for deaths. The metrics are symmetric in coverage; the difference between them is purely a *delay-shape* difference.
- **Horizons.** +1 = **2026-09-20**, +2 = **2026-09-27**, +3 = **2026-10-04**, +4 = **2026-10-11** (successive Sundays: 09-13 + 7 = 09-20 ✓; +7 = 09-27 ✓; 09-27 + 7 = 10-04 ✓ since September has 30 days; 10-04 + 7 = 10-11 ✓). Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition, and the booking-date variant scored

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 09-07 → 09-13, deaths that **occurred** in that window — not of cases whose lab confirmation happened to be *booked* in that week. That is what makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Scoring last week's booking-date figures.** The prior quoted **0.143** for both metrics (a pure 6/7-day partial).
- *Cases.* Printed 6-day partial was 6604 − 6100 = 504; the completed week reads 6686 − 6100 = **586** ⇒ realised **1 − 504/586 = 0.1399 ≈ 0.140**. Error **0.003** ✓ — the 7th day booked 82, almost exactly the 84.0/day run-rate.
- *Deaths.* Printed partial 3175 − 2950 = 225; completed week 3226 − 2950 = **276** ⇒ realised **1 − 225/276 = 0.1848**. Error **0.042**, an under-estimate: the 7th day booked **51** deaths against a 37.5/day run-rate (**1.36×**). Lesson carried into §3.7: the death channel has a *late-in-week* lumpiness that a flat 7/6 scaling misses, so the deaths booking-date variant below is quoted with that caveat.

**For the current week the booking-date variant is again 6/7-day truncation on both metrics.** Printed 6-day increments: cases 7200 − 6686 = **514**; deaths 3475 − 3226 = **249**. Full-week estimates at the observed flat daily rates: cases 514 × 7/6 = **599.7 ≈ 600**, deaths 249 × 7/6 = **290.5 ≈ 290**. ⇒ booking-date truncation **1 − 514/599.7 = 0.143** for cases and **1 − 249/290.5 = 0.143** for deaths (identical by construction of the 6/7 partial; on the deaths side last week's scoring says the realised value is more likely ~0.15–0.19). Anyone consuming this CSV as "revision of the printed increment" must use **≈0.143**, **not** the 0.769 / 0.861 headlines. The epidemiologically meaningful backfill question is necessarily occurrence-based.

### 2.4 Countries included / excluded

- **DRC — included.** Large, ongoing transmission: 7200 confirmed cases / 3475 confirmed deaths at 09-12.
- **Uganda — included per run context, with the caveat now at its strongest yet.** `local_cases` = 5 alongside `imported_cases` = 15 ⇒ documented in-country onward transmission, so this is **not** a single-imported / medevac-only situation and is not excludable on those grounds. But it is almost certainly over: `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days**; last case **2026-06-21** (day 172), which is **84 days** before the cohort week end 09-13 (day 256) = **exactly 4.0 full 21-day follow-up periods**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%** closed; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recoveries + 2 deaths = 20 = every case resolved; `total_persons_tested` 3525 for 20 cases = **176.25 tests per confirmed case**. **The expected true size of Uganda's current-week cohort is ≈ 0, so all Uganda fractions must be read as conditional on a case/death actually having occurred in 09-07 → 09-13.** Implied late counts ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no imported-case-only or medevac-only country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the ISO (Sunday-ending) grid

Cumulative confirmed read directly off `DRC_numerical_data_daily.csv` — again **no interpolation is needed on any Sunday**. The current week is a 6-day partial for both metrics (no 09-13 row).

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 07-26 | 3262 | **839** | 1437 | **470** |
| 08-02 | 3802 | 540 | 1707 | 270 |
| 08-09 | 4381 | 579 | 2011 | 304 |
| 08-16 | 5021 | 640 | 2378 | 367 |
| 08-23 | 5584 | 563 | 2680 | 302 |
| 08-30 | 6100 | 516 | 2950 | 270 |
| 09-06 | **6686** | **586** | **3226** | **276** |
| **09-13 (current)** | **7200 @ 09-12** | **514 over 6 d** | **3475 @ 09-12** | **249 over 6 d** |

**Booked rates per day:** cases 80.4 (w/e 08-23) → 73.7 (08-30) → 83.7 (09-06) → **85.7** (current, 6-day); deaths 43.1 → 38.6 → 39.4 → **41.5**.

⇒ Both rates are rising, but gently: cases **+2.3%**, deaths **+5.3%** week-over-week on the booked daily rate. Last week's sharp divergence (cases +14.0%, deaths −2.8%) has **closed**.

**Matched trailing-7-day windows on cases** (no interpolation anywhere; C(D) − C(D−7) against the same statistic 7 days earlier):

| window end | cases | window 7 d earlier | cases | ratio |
|---|---|---|---|---|
| 09-07 | 6757 − 6186 = 571 | 08-31 | 6186 − 5656 = 530 | 1.0774 |
| 09-08 | 6843 − 6250 = 593 | 09-01 | 6250 − 5713 = 537 | 1.1043 |
| 09-09 | 6942 − 6342 = 600 | 09-02 | 6342 − 5794 = 548 | 1.0949 |
| 09-10 | 7022 − 6436 = 586 | 09-03 | 6436 − 5863 = 573 | 1.0227 |
| 09-11 | 7113 − 6522 = 591 | 09-04 | 6522 − 5945 = 577 | 1.0243 |
| 09-12 | 7200 − 6604 = 596 | 09-05 | 6604 − 6041 = 563 | 1.0586 |

Sum = 1.0774 + 1.1043 + 1.0949 + 1.0227 + 1.0243 + 1.0586 = 6.3822; mean = **1.0637**. Note the *within-week* fade: the first three windows average 1.0922, the last three 1.0352.

**Matched trailing-7-day windows on deaths:**

| window end | deaths | 7 d earlier | deaths | ratio |
|---|---|---|---|---|
| 09-07 | 3267 − 3007 = 260 | 08-31 | 3007 − 2715 = 292 | 0.8904 |
| 09-08 | 3310 − 3039 = 271 | 09-01 | 3039 − 2744 = 295 | 0.9186 |
| 09-09 | 3349 − 3072 = 277 | 09-02 | 3072 − 2786 = 286 | 0.9685 |
| 09-10 | 3398 − 3095 = 303 | 09-03 | 3095 − 2824 = 271 | 1.1181 |
| 09-11 | 3437 − 3134 = 303 | 09-04 | 3134 − 2862 = 272 | 1.1140 |
| 09-12 | 3475 − 3175 = 300 | 09-05 | 3175 − 2911 = 264 | 1.1364 |

Sum = 6.1460; mean = **1.0243**. ⇒ **cases +6.4%/week, deaths +2.4%/week** on matched windows. Sunday-grid check: cases 600/586 = **1.024**; deaths 290.5/276 = **1.053**.

**The deaths windows contain the week's most informative shape signal:** they run 260, 271, 277, **303, 303, 300** — a **+15%** step between the first and second halves of the cohort week, on a series whose underlying trend is +2.4%. That is the signature of **death-attribution catch-up arriving mid-week**, and it is used in §3.7 to speed the death curve back up.

**Publication cadence inside the cohort week 09-07 … 09-13.** Six of seven dates have a row, all clean on cases/deaths, and the SitRep numbering (§1.2) shows no report was skipped. **09-13 has no row and no indexed SitRep** (newest post = N°121, data 09-12). Usable cases 6/7 = 86%; usable deaths 6/7 = 86%; defect rate **0/6 = 0%**.

### 3.2 The dump regime is over — the 32-day precedent has been exceeded

Daily increments across the cohort window:

| date | Δ cases | Δ deaths |
|---|---|---|
| 09-06 | +82 | +51 |
| 09-07 | +71 | +41 |
| 09-08 | +86 | +43 |
| 09-09 | +99 | +39 |
| 09-10 | +80 | +49 |
| 09-11 | +91 | +39 |
| 09-12 | +87 | +38 |

Cohort-week (09-07…09-12) totals: cases 71 + 86 + 99 + 80 + 91 + 87 = **514** ✓; deaths 41 + 43 + 39 + 49 + 39 + 38 = **249** ✓. Largest single-day steps in the cohort week: **+99** cases (09-09) and **+49** deaths (09-10), against week means of 85.7 and 41.5 ⇒ peak/mean **1.16** and **1.18**. Nothing remotely like 07-22 (+369 / +236) or 08-09 (+172 / +95).

⇒ **No reconciliation dump since 2026-08-09.** At the anchor 09-12, **34 days** have elapsed (Aug 9 → Aug 31 = 22, + 12 = 34).

**Dump inventory (unchanged in composition).** Elevated joint case+death steps: 05-28/29, 06-29/30, 07-06, 07-22, 08-09 ⇒ gaps **32, 7, 16, 18** days; mean 18.25 d, max **32**.

**The prior's dump conditional has now failed.** For two runs the single 32-day precedent implied a batch due ≈ 08-09 + 32 = **2026-09-10**. 09-10 fell inside the cohort week and booked **+80 cases / +49 deaths** — entirely ordinary. The elapsed gap is now **34 days > 32**, i.e. **beyond every observed precedent**. Last week I gave ~40% weight to the competing reading "the dump regime has ended and been replaced by a distributed trickle"; that reading has now been vindicated and I raise it to **~70%**. The practical consequence is *not* to drain +1 — a trickle regime delivers backfill smoothly and quickly — but to remove the "a lumpy batch is scheduled into +1" justification that supported last week's 0.585, and to mildly fatten +2/+3 against the residual chance that an unusually large batch is still accumulating.

**The catch-up is now balanced across metrics again.** Counterfactual for cases: had the booking rate held at the previous week's 83.71/day, the week would have booked 586. It booked ≈ **600** ⇒ excess ≈ **14 cases = 2.3%** (last week: +72 = 12.2%). For deaths: expected 276, realised ≈ 290.5 ⇒ excess **+14.5 = 5.0%** (last week: **−7.5**). The depth ratio deaths:cases is therefore ≈ **2.2×** this week, back on the death-enriched side and in the same family as the two measured dumps (07-22: 19.3%/11.7% = **1.65×**; 08-09: 2.68%/2.16% = **1.24×**). Last week's "case-only catch-up" was a one-week phenomenon, and the inference built on it (a 2.9-day case–death curve gap) is partially walked back in §3.7.

### 3.3 Right-truncation / backlog depth at the anchor

**Isolation-stock weekly means.** The current week has only **4 of 6** isolation values (09-11 and 09-12 came via the parser, which did not carry the indicator), so a raw partial mean would repeat last week's 4.5% upward-bias mistake. I therefore use a **weekday-matched** correction.

- w/e 08-30 (7 d): 5529/7 = **789.86**
- w/e 09-06 (7 d): (830 + 869 + 770 + 738 + 817 + 851 + 819) = 5694 /7 = **813.43**
- current week, Mon–Thu only (09-07…09-10): (813 + 833 + 823 + 837) = 3306/4 = **826.50**
- same Mon–Thu in w/e 09-06 (08-31…09-03): (830 + 869 + 770 + 738) = 3207/4 = **801.75**
- weekday-matched scaling: 813.43 × (826.50/801.75) = 813.43 × 1.03087 = **838.6** ⇒ adopted current-week mean **838.6** (raw 4-day mean 826.5 is the lower alternative; the whole §3.3 block moves < 1.5% between them).

**Clearance rate (case confirmations/day ÷ isolation stock):**
- w/e 08-30: 73.71 / 789.86 = **0.09332**/day
- w/e 09-06: 83.71 / 813.43 = **0.10292**/day
- current: 85.67 / 838.6 = **0.10216**/day ⇒ **−0.7%**, i.e. **flat** after last week's +10.8%.

**Implied case residence time (stock ÷ confirmation throughput) is flat, +0.7%:**
789.86/73.71 = **10.716 d** (08-30) → 813.43/83.71 = **9.717 d** (09-06) → 838.6/85.67 = **9.789 d** (current). *(An upper bound on true residence, since discharges include discards; used only as a ratio.)*

**This validates the proxy.** Last week the 09-06 residence was *estimated from a 6-day partial with a 4-day isolation mean* at **9.673 d**; the completed week reads **9.717 d** — an error of **+0.45%**. The stock/throughput ratio is therefore a usable, low-bias measure of the delay scale, which is the single strongest methodological result of this run.

**Death-side residence proxy moved the other way to the case side, −2.05%:** 789.86/38.57 = **20.478 d** (08-30) → 813.43/39.43 = **20.630 d** (09-06) → 838.6/41.50 = **20.207 d** (current). Note the prior's estimate for w/e 09-06 was **21.67 d**; the completed week gives **20.630 d**, so the prior's death residence was **overstated by 5.0%** and its widening of the death curve to 7.6 d was too aggressive (§3.7, §7).

**Outcome ascertainment still rising.** `national_cumulative_recovered_cases` throughput: 1383 − 1215 = 168/7 = **24.00**/day (w/e 08-23→08-30) → 1563 − 1383 = 180/7 = **25.71**/day (09-06, **+7.1%**) → 1671 − 1563 = 108 over the 4 available days 09-07…09-10 = **27.00**/day (**+5.0%**).

**Inflow arithmetic.** inflow ≈ Δstock/day + outflow.
- Current: (838.6 − 813.43)/6 = +4.20/day, plus confirmations 85.67 ⇒ ≈ **89.9/day + discards**.
- Prior week: (813.43 − 789.86)/7 = +3.37/day, plus 83.71 ⇒ ≈ **87.1/day + discards**.
Ratio ignoring discards = 89.9/87.1 = **1.032** (last week 1.194).

**The queue evidence remains dark and is getting darker.** `national_suspected_cases_under_investigation` has no mirror value after **08-04 (13393)**, `national_cumulative_suspected_cases` likewise stops at **08-04 (270)** — now **39 days** stale at the anchor; `national_cumulative_suspected_deaths` has had **no value since 2026-07-11 (91)** — now **63 days** dark. All three `downloaded_this_run: false` for a **fifth** consecutive run, and this run *all seven* mirror files carry that flag while the four core indicators nevertheless advanced 09-05 → 09-10, so the flag does not track content freshness and I do not read anything into it beyond the suspect channels' unchanged `latest_date`s.

**Crude CFR has stabilised.**
- 08-30: 2950/6100 = **0.483607**
- 09-06: 3226/6686 = **0.482501** ⇒ ln(0.482501/0.483607)/7 = ln(0.997713)/7 = (−0.0022896)/7 = **−0.0327%/day**
- 09-12: 3475/7200 = **0.482639** ⇒ ln(0.482639/0.482501)/6 = ln(1.000286)/6 = **+0.0048%/day**
Sequence: +0.463 → +0.257 → +0.109 → −0.033 → **+0.005** %/day. Flat.

**Incremental (booked) CFR is back to parity with the cumulative.**
- 08-23 → 08-30: 270/516 = 0.5233 vs cumulative 0.4836 ⇒ ratio **1.082**
- 08-30 → 09-06: 276/586 = 0.4710 vs 0.4825 ⇒ ratio **0.976**
- 09-06 → 09-12: 249/514 = 0.4844 vs 0.4826 ⇒ ratio **1.004**
⇒ Bookings are neither case- nor death-enriched. Last week's reading ("the case backlog is draining faster than the death backlog") was a single-week excursion measured on a 6-day partial (0.928); on the completed week it was 0.976, and it has now crossed back above 1. Together with the −2.05% death residence and the mid-week deaths step (§3.1), this forces a **narrowing** of the case–death curve gap.

**Pending-outcome reservoir** (cases − deaths − recovered, using the latest date with a recovered value): 6100 − 2950 − 1383 = **1767** (08-30, 28.97% of cases) → 6686 − 3226 − 1563 = **1897** (09-06, 28.37%) → 7022 − 3398 − 1671 = **1953** (09-10, **27.81%**). Absolute rise 09-06 → 09-10 = +56 over 4 d = **+14.0/day**, down from +18.6/day the prior week, with the *share* falling for a sixth consecutive week.

### 3.4 Resolving the trend — `r` settles at ~1.03

| Reading | Supporting evidence | Against |
|---|---|---|
| **Mild continued growth** (r ≈ 1.02–1.07) | six matched trailing-7-day case ratios averaging **1.0637**; queue inflow ratio **1.032**; Sunday-grid deaths **1.053**; isolation stock still climbing (+3.1% weekday-matched) | the within-week fade (first three windows 1.092, last three 1.035); Sunday-grid cases only **1.024** |
| **Flat** (r ≈ 0.98–1.02) | Sunday-grid cases 1.024; deaths matched windows 1.024; pending-outcome absolute growth slowing (+18.6 → +14.0/day) | inflow, stock and both metrics' booked rates all point up, however slightly |

**Crucially, the delay-shortening artefact has vanished.** Last week 9–14% of the booked case rise was mechanical, because E[d] shortened by ~0.62 d. This week the case residence moved **+0.7%**, so the artefact correction is 1.0637/1.007 = **1.057** — essentially the raw number. Averaging the four channels (booked-corrected 1.057, queue inflow 1.032, Sunday-grid cases 1.024, deaths matched 1.024) gives **1.034**.

I take **`r` = 1.03/week central**, 90% range **0.93–1.15** — a touch below last week's 1.04 and, for the first time in four runs, *not* a reversal of the prior.

Daily factor g = 1.03^(1/7) = exp(0.0295588/7) = exp(0.00422269) = **1.0042316** (check: 1.0042316^7 = exp(0.0295621) = 1.03000 ✓).

### 3.5 Daily reporting curve F(d) for DRC cases, and its validation

Let F(d) = P(an occurrence is booked in a SitRep within d days). The scale is set by the measured case residence time, calibrated against the 08-25 run's median of 4.6 d at R = 9.836 d ⇒ m/R = **0.4677**. Applying that ratio: current R = 9.789 ⇒ m = 0.4677 × 9.789 = **4.58 d** (w/e 09-06, R = 9.717 ⇒ 4.54 d).

I adopt **median 4.6 days** — essentially the pure scaling value, a touch faster than last week's 4.7 because (a) residence is flat so no speed change is warranted beyond the small recalibration, (b) the publication channel is at its healthiest (unbroken N°114→N°121 numbering, 45 consecutive complete cases/deaths rows), and (c) the prior's reconstruction method has now been validated to 0.34% on counts and 0.45% on the residence proxy. Held from going faster by: **34 dumpless days** of ageing backlog, the queue channels 39/63 days stale, and the new ancillary extraction gap on 09-11/09-12.

**Asymptote 0.966** (residual 0.034), up from 0.964. For the rise: second consecutive **0/6** slot-defect cohort week; **45 consecutive complete daily rows**; seven consecutive SitRep numbers with no skip; the two days the prior treated as unobserved (09-06, 09-07) materialised promptly and cleanly; `outdated_INSP_reports.csv` unchanged for a **seventh** week (no republication/supersession event); pending-outcome share falling for a sixth week. Against a bigger rise: 34 dumpless days; the queue channels dark for a fifth run; the parser-fallback rows carry only 2 of 4 core indicators.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .079 | .178 | .305 | .432 | .545 | .641 |

continuing .719 .780 .825 .857 .880 .899 .912 (d = 7…13); .923 .931 .938 .943 .947 .950 .953 (14…20); .955 .956 .958 .959 .960 .961 .962 (21…27); .962 .963 .963 .964 .964 .965 .966 (28…34); asymptote **0.966**.

Median: F(4) = .432, F(5) = .545 ⇒ 4 + (0.500 − 0.432)/(0.545 − 0.432) = 4 + 0.068/0.113 = **4.60 days** ✓
Mean lag conditional on ever being reported, E[d] = Σ_{d=0}^{34}(1 − F(d)/0.966) = 3.948240 + 1.366461 + 0.371635 + 0.125263 + 0.050725 + 0.022775 + 0.008281 = 5.893380, plus a ~0.01 tail ⇒ **5.90 days** (prior 6.02 d, **−2.0%** — consistent with the flat residence, not with a further speed-up).

**Growth weights.** Cohort days 09-07 (i = 0) … 09-13 (i = 6), w_i = g^i with g = 1.0042316:
w = 1.000000, 1.004232, 1.008481, 1.012749, 1.017034, 1.021338, 1.025660; **Σw = 7.089493**.

**On-time fraction at the anchor — Branch A (no 09-13 value; ages 5,4,3,2,1,0, then F = 0):**
.545(1.000000) + .432(1.004232) + .305(1.008481) + .178(1.012749) + .079(1.017034) + .022(1.021338) + 0
= 0.545000 + 0.433828 + 0.307587 + 0.180269 + 0.080346 + 0.022469 = **1.569499**; / 7.089493 = **0.221384**
⇒ `unreported_this_week` = 1 − 0.2214 = **0.7786**

**Branch B (a 09-13 figure exists in the authoritative channel that our snapshot missed; ages 6…0):**
.641(1.000000) + .545(1.004232) + .432(1.008481) + .305(1.012749) + .178(1.017034) + .079(1.021338) + .022(1.025660)
= 0.641000 + 0.547306 + 0.435664 + 0.308888 + 0.181032 + 0.080686 + 0.022565 = **2.217141**; / 7.089493 = **0.312737** ⇒ **0.6873**

**Branch weights 0.90 A / 0.10 B — and why I did *not* raise B despite a tempting argument.** The unbroken SitRep numbering (N°114 → N°121, seven numbers over seven days) proves INSP *produces* a report every day, which at first sight argues that an N°122 covering 09-13 exists and that Branch B should carry most of the weight. Two in-repo facts defeat that argument:
1. **Our pipeline's reach has been exactly forecast_date − 3 days on two consecutive runs** (09-08 run reached 09-05; this run reaches 09-12), across *both* channels — the mirror independently and the PDF parser independently. A stable 3-day lag reproduced by two independent channels is far better explained by a genuine 2–3-day availability lag at source than by a scraping failure that happens to be exactly 3 days twice.
2. **The URL slug dates are report dates, not posting dates** (§1.2), so the repo contains no evidence at all of same-day posting — the "0-day publish lag" that the raw slug would suggest is an artefact of reading a data date as a timestamp.
Under reading (1), last week's Branch A was **correct**: the 09-06 value genuinely was not available at the 09-08 anchor and arrived a day or two later. I therefore keep **B = 0.10**, unchanged, as the residual probability that N°122 was posted early and simply not indexed.

**`unreported_this_week` = 0.90 × 0.7786 + 0.10 × 0.6873 = 0.70076 + 0.06873 = 0.76949 ⇒ 0.769.**

*Decomposition of the change from last week's 0.776:*
- **anchor geometry**: identical (6/7 both metrics, anchor one day short of week end) ⇒ **0.000**. Re-running last week's curve (m = 4.7, asymptote .964) on this week's weights gives branch A 0.78415, branch B 0.69451, blend **0.775** — i.e. the frame reproduces the prior almost exactly, which is the cleanest confirmation available that the two runs are comparable.
- **curve recalibration** (median 4.7 → 4.6 d, asymptote .964 → .966): 0.775 → **0.769** ⇒ **−0.006**
- **branch weights**: unchanged ⇒ **0.000**
Net **−0.006**. This is the smallest week-on-week move of any run, and it reflects a system that has stopped changing rather than a model that has stopped responding.

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4 — these do **not** depend on the anchor branch):
- **+1** (F = .912 .899 .880 .857 .825 .780 .719): 0.912000 + 0.902804 + 0.887463 + 0.867925 + 0.839053 + 0.796643 + 0.737452 = **5.943340**; /7.089493 = **0.838332** ⇒ still **0.1617**
- **+2** (.953 .950 .947 .943 .938 .931 .923): 0.953000 + 0.954020 + 0.955032 + 0.955022 + 0.953978 + 0.950865 + 0.946684 = **6.668601**; /7.089493 = **0.940633** ⇒ still **0.0594**
- **+3** (.962 .961 .960 .959 .958 .956 .955): 0.962000 + 0.965067 + 0.968142 + 0.971226 + 0.974319 + 0.976399 + 0.979505 = **6.796658**; /7.089493 = **0.958695** ⇒ still **0.0413**
- **+4** (.966 .965 .964 .964 .963 .963 .962): 0.966000 + 0.969084 + 0.972176 + 0.976290 + 0.979404 + 0.983548 + 0.986685 = **6.833187**; /7.089493 = **0.963848** ⇒ still **0.0362**

Pure-curve increments on the branch-A basis (h0 = 0.7786): +1 = 0.6170, +2 = 0.1023, +3 = 0.0181, +4 = 0.0052, residual 0.0362 (sum 0.7425 + 0.0362 = 0.7786 ✓). Branch-blending (the +k cumulatives are anchor-independent, so only the +1 increment changes): +1 = 0.90 × 0.61695 + 0.10 × (0.68726 − 0.16167) = 0.55526 + 0.05256 = **0.60782**; blended sum 0.60782 + 0.10230 + 0.01806 + 0.00515 = 0.73333, + 0.03615 = **0.76948** ✓.

**Validation — decompose the observed 514 / 600.**
With a growing epidemic, booked(W) ≈ F(∞) · I(W) · g^(−E[d]); g^(−5.90) = exp(−5.90 × 0.00422269) = exp(−0.024914) = **0.975394**, so booked = 0.966 × 0.975394 × I(W) = **0.942231 × I(W)**.
- *Current week:* booked ≈ 600 (6-day 514 scaled 7/6 = 599.7; the 7th day would book ≈ 87 × 1.0043 ≈ 87.4, giving 601.4) ⇒ true cohort ≈ 600/0.942231 = **637**.
- *Previous week:* booked 586 ⇒ true ≈ 586/0.942231 = **622**; propagating by r = 1.03 gives 622 × 1.03 = **641** for w/e 09-13.
The two routes differ by **0.6%** (631 vs 576 = 9% last week). I adopt **≈ 639 true cases** in 09-07…09-13 (roughly 560–730 across r ∈ [0.93, 1.15] and curve variation).
*Trickle check:* on-time-in-report from the current cohort = (1 − 0.769) × 639 = 0.231 × 639 = **148** cases, so of the ≈ **600** booked in 09-07…09-13, ≈ **452 (75.3%) were late reports for earlier cohorts** = **64.6/day** of trickle backfill. Recomputing the same statistic for the now-completed week w/e 09-06 (booked 586, true 622, prior h0 0.776 ⇒ on-time 139) gives 447/7 = **63.9/day**. Sequence: 61.3 → 63.4 → 57.7 → 63.9 → **64.6**/day, ratio 1.011. Coherent: bookings rose 2.4% while the pipeline speed was flat, so the catch-up stream should rise by about as much. This is my main internal check and it is the tightest it has been.
*Scoring last week's cohort estimate:* the 09-08 run put the true w/e 09-06 cohort at **605**; the completed-week re-estimate is **622** (**+2.8%**), versus the 09-01 run's **+22%** error. The method has converged.

### 3.6 From F to the reported quantities — DRC cases

Scale the blended curve increments to the adopted residual (**0.035**, a shade below the curve's 0.0362): Σ late = 0.769 − 0.035 = 0.734; scaling factor 0.734/0.73333 = 1.000909 ⇒ +1 = 0.6084, +2 = 0.1024, +3 = 0.0181, +4 = 0.0052. Then two adjustments, each with its cited evidence:

1. **Shave the +1 arrival** from 0.608 to **0.588** (−0.020). *Against a bigger shave:* the head lag is a mechanical **3 days** on a series with **45 consecutive complete daily rows** and **seven consecutive un-skipped SitRep numbers**, so the 09-13 and 09-14 reports are very likely in hand inside +1; the mirror advanced five days (09-05 → 09-10) in the seven days between runs and the parser added two more; clearance is flat rather than deteriorating; the trickle rate is stable at 64.6/day. *For the shave:* curve-based +1 has over-predicted in every prior run, and **34 days** of unreleased backlog will not all clear in seven days — and, newly this week, the lumpy-batch argument that supported last week's 0.585 has been **withdrawn**, because the 09-10 dump prediction failed (§3.2).
2. **Load the freed mass onto +2/+3/+4** (+2 0.1024 → **0.114**, +3 0.0181 → **0.023**, +4 0.0052 → **0.009**; added 0.0116 + 0.0049 + 0.0038 = 0.0203, offsetting the shave to within rounding), and set the **residual to 0.035** (curve 0.0362; prior adopted 0.038). *Below last week:* a second consecutive defect-free cohort week, 45 consecutive clean rows, unbroken SitRep numbering, seven weeks with no republication event, pending-outcome share falling for a sixth week. *Not lower:* 34 days of ageing unreleased backlog now past every precedent; queue channels 39/63 days stale for a fifth run; the standing 08-25 mirror-vs-authority discrepancy shows the two channels can differ.

| quantity | +1 (09-20) | +2 (09-27) | +3 (10-04) | +4 (10-11) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.588** | **0.114** | **0.023** | **0.009** |
| `still_unreported_fraction` (cumulative) | **0.181** | **0.067** | **0.044** | **0.035** |

Coherence: 0.588 + 0.114 + 0.023 + 0.009 = 0.734; 0.734 + 0.035 = **0.769** = `unreported_this_week` ✓. Cumulative: 0.769 − 0.588 = 0.181; − 0.114 = 0.067; − 0.023 = 0.044; − 0.009 = 0.035 ✓ (non-increasing ✓).

**Intervals on the headline** come from re-running the §3.5 growth-weighted anchor arithmetic on faster/slower curves in **both** branches and blending 90/10. Curves are generated by compressing/stretching the adopted F(d) in time at fixed asymptote 0.966:
- **median 3.0 d** (F(0…6) = .022 .131 .314 .501 .652 .762 .832): branch A numerator = 2.395712 ⇒ /7.089493 = 0.337921 ⇒ 0.6621; branch B = 3.237851 ⇒ 0.456712 ⇒ 0.5433; blend ⇒ **0.650**
- **median 3.8 d** (.022 .099 .230 .383 .527 .645 .735): A = 1.916565 ⇒ 0.270339 ⇒ 0.7297; B = 2.659677 ⇒ 0.375156 ⇒ 0.6248; blend ⇒ **0.719**
- **median 5.7 d** (.022 .069 .140 .231 .333 .436 .528): A = 1.237797 ⇒ 0.174603 ⇒ 0.8254; B = 1.771036 ⇒ 0.249811 ⇒ 0.7502; blend ⇒ **0.818**
- **median 7.8 d** (.022 .055 .097 .153 .221 .296 .371): A = 0.848876 ⇒ 0.119738 ⇒ 0.8803; B = 1.223469 ⇒ 0.172575 ⇒ 0.8274; blend ⇒ **0.875**
Interpolating for a 4.0 d / 5.4 d quartile range: 0.719 + (0.2/0.8)(0.769 − 0.719) = **0.732** and 0.769 + (0.8/1.1)(0.818 − 0.769) = **0.805**.

⇒ 90% **[0.650, 0.875]**, 50% **[0.732, 0.805]**. The quartile range on the delay median (4.0–5.4 d) is narrower than last week's (4.0–5.6 d) because the residence proxy has now been validated out-of-sample to 0.45% and the two cohort-reconstruction routes agree to 0.6%; the 90% band is essentially unchanged because the headline still depends mostly on F(0)…F(5), the least directly observed part of the curve. The +1 interval stays wide (90% [0.410, 0.735]) because whether the 09-13/09-14 SitReps mirror inside seven days is a discrete event.

**Note on revision behaviour.** With the 08-05 row excluded, cases, deaths and recovered are **monotone non-decreasing over every used row** (cases 8 → 7200, deaths 4 → 3475, recovered 1 → 1671). INSP does not revise a published confirmed cumulative down, so all correction arrives as forward additions — which is why the whole backfill is modelled as late arrivals. **This week, unusually, not one previously published row was rewritten** (last run rewrote or filled six). The standing qualification remains: the *mirror* can be corrected downward when reconciled to the authority (08-25 deaths 2755 → **2744**), an 11-death (0.40% of cumulative, 4.1% of that week's increment) move that keeps the death intervals from narrowing further.

### 3.7 DRC deaths

Same construction with a slower curve F_d. Calibrating on the 08-25 run's death median 6.7 d at R_d = 18.34 (m/R = 0.3653) and the current R_d = 20.207 gives 0.3653 × 20.207 = **7.38 d**. I adopt **median 7.2 days** ⇒ **case–death curve gap 7.2 − 4.6 = 2.6 d**, **narrowed** from last week's 2.9 d.

Four measurements force that narrowing, all of which reverse or correct last week's reasoning:
1. **The death-side residence proxy fell 2.05%** (20.630 → 20.207 d) after rising last week — and last week's figure was itself **overstated by 5.0%** (21.67 estimated vs 20.630 realised), because it was computed from a 6-day death partial against a 4-day isolation mean.
2. **The incremental CFR ratio to the cumulative recovered:** 1.082 → 0.976 (completed w/e 09-06, not the 0.928 measured on that week's 6-day partial) → **1.004**. Bookings are balanced, not case-enriched.
3. **The crude-CFR decline reversed:** −0.033 → **+0.005 %/day**.
4. **This week's catch-up excess was death-enriched, not case-only:** +14 cases (2.3%) vs +14.5 deaths (5.0%), depth ratio ≈ **2.2×**, versus last week's ≈0 and the two historical dumps' 1.65× and 1.24×. Reinforced by the mid-week step in the trailing-7-day death windows (260, 271, 277 → **303, 303, 300**, +15%), the signature of retrospective death attribution arriving *now*.

Death-specific drag that keeps the curve slower than cases: `national_cumulative_suspected_deaths` unpublished for **63 days**; **1953** confirmed cases with no recorded outcome at 09-10; the one documented mirror-vs-authority discrepancy is on **deaths**; and last week's realised booking-date truncation on deaths (0.185) exceeded the flat-rate expectation (0.143), i.e. the death channel loads late in the week.

Asymptote **0.934** (was 0.932): raised marginally on the defect-free deaths column across all six cohort days and 45 consecutive complete rows; held down by the 63-day-dark suspected-deaths channel.

F_d: .021 .058 .107 .172 .251 .332 .412 (d = 0…6); .487 .555 .614 .667 .712 .749 .782 (7…13); .806 .826 .842 .856 .867 .877 .884 (14…20); .891 .896 .902 .906 .910 .913 .915 (21…27); .917 .919 .921 .922 .924 .925 .925 (28…34); asymptote **0.934**.
Median = 7 + (0.500 − 0.487)/(0.555 − 0.487) = 7 + 0.013/0.068 = **7.19 d** ✓; E_d[d] = Σ(1 − F_d/0.934) = 4.347965 + 2.430408 + 1.021413 + 0.430407 + 0.204497 + 0.102784 + 0.056746 = 8.594220, plus a ~0.10 tail ⇒ **8.69 days** (prior 9.12 d, **−4.7%**).

**Branch D-A — no 09-13 deaths value** (ages 5…0, F = 0 on 09-13):
.332(1.000000) + .251(1.004232) + .172(1.008481) + .107(1.012749) + .058(1.017034) + .021(1.021338)
= 0.332000 + 0.252062 + 0.173459 + 0.108364 + 0.058988 + 0.021448 = **0.946321**; /7.089493 = **0.133482** ⇒ **0.8665**

**Branch D-B — a 09-13 SitRep exists that we did not index** (ages 6…0):
.412(1.000000) + .332(1.004232) + .251(1.008481) + .172(1.012749) + .107(1.017034) + .058(1.021338) + .021(1.025660)
= 0.412000 + 0.333405 + 0.253129 + 0.174193 + 0.108823 + 0.059238 + 0.021539 = **1.362327**; /7.089493 = **0.192155** ⇒ **0.8078**

Weights **0.90 D-A / 0.10 D-B** — same as cases, for the same reason (§3.5): the missing day is missing from *both* channels, and our pipeline's reach has been exactly forecast_date − 3 on two consecutive runs.

**`unreported_this_week` = 0.90 × 0.8665 + 0.10 × 0.8078 = 0.77987 + 0.08078 = 0.86065 ⇒ 0.861.**

Cumulatives (anchor-independent):
- **+1** (F_d = .782 .749 .712 .667 .614 .555 .487): 0.782000 + 0.752170 + 0.718039 + 0.675503 + 0.624459 + 0.566842 + 0.499496 = **4.618509**; /7.089493 = **0.651458** ⇒ still **0.3485**
- **+2** (.884 .877 .867 .856 .842 .826 .806): 0.884000 + 0.880711 + 0.874353 + 0.866913 + 0.856343 + 0.843625 + 0.826682 = **6.032627**; /7.089493 = **0.850925** ⇒ still **0.1491**
- **+3** (.915 .913 .910 .906 .902 .896 .891): 0.915000 + 0.916863 + 0.917718 + 0.917550 + 0.917365 + 0.915119 + 0.913863 = **6.413478**; /7.089493 = **0.904646** ⇒ still **0.0954**
- **+4** (.925 .925 .924 .922 .921 .919 .917): 0.925000 + 0.928914 + 0.931836 + 0.933754 + 0.936688 + 0.938609 + 0.940530 = **6.535331**; /7.089493 = **0.921833** ⇒ still **0.0782**

Pure-curve increments on the D-A basis (h0 = 0.8665): +1 = 0.5180, +2 = 0.1995, +3 = 0.0537, +4 = 0.0172, residual 0.0782. Branch-blended +1 = 0.90 × 0.51798 + 0.10 × (0.80785 − 0.34854) = 0.46618 + 0.04593 = **0.51211**.

**Residual.** The curve implies 0.0782, a ratio of 0.0782/0.0362 = **2.16×** the cases residual — above anything measured. I set the deaths residual to **0.062**, a ratio of **1.77×**: above the 07-22 dump's directly measured **1.65×** depth ratio (justified by the 63-day-dark suspected-deaths channel, the 1953 pending outcomes and the deaths-side source discrepancy) but **below last week's 1.84×**, because the death channel is now speeding up rather than slowing (four measurements, above), and far below the raw curve implication of 2.16×.

Rescale the blended increments to Σ late = 0.861 − 0.062 = 0.799 (factor 0.799/0.78248 = 1.021110): +1 = 0.5229, +2 = 0.2037, +3 = 0.0549, +4 = 0.0176. Then shave +1 by **0.018** and load +2/+3/+4 — a *smaller* shave than last week's 0.024, because the death-attribution catch-up is visibly arriving right now (the mid-week +15% step in the trailing death windows) and deaths share the cases' 3-day mechanical head lag; partly offset by the fact that the death channel is the more retrospective one and that the suspected-deaths feed has been dark for 63 days.

| quantity | +1 (09-20) | +2 (09-27) | +3 (10-04) | +4 (10-11) |
|---|---|---|---|---|
| `late_report_fraction` | **0.505** | **0.213** | **0.060** | **0.021** |
| `still_unreported_fraction` | **0.356** | **0.143** | **0.083** | **0.062** |

Coherence: 0.505 + 0.213 + 0.060 + 0.021 = 0.799; + 0.062 = **0.861** ✓; cumulative 0.861 − 0.505 = 0.356 → 0.143 → 0.083 → 0.062 ✓.

Headline interval, from the same branch-blended arithmetic on death curves of median 4.9 / 5.9 / 11.0 / 13.5 days (time-compressions of F_d at fixed asymptote 0.934):
- **m = 4.9 d** (.021 .074 .164 .280 .400 .509 .602): D-A = 1.455868 ⇒ 0.205356 ⇒ 0.7946; D-B = 2.064028 ⇒ 0.291138 ⇒ 0.7089; blend **0.786**
- **m = 5.9 d** (.021 .065 .133 .221 .319 .419 .508): D-A = 1.184475 ⇒ 0.167068 ⇒ 0.8329; D-B = 1.697487 ⇒ 0.239438 ⇒ 0.7606; blend **0.826**
- **m = 11.0 d** (.021 .045 .068 .102 .143 .185 .237): D-A = 0.567552 ⇒ 0.080055 ⇒ 0.9199; D-B = 0.806953 ⇒ 0.113823 ⇒ 0.8862; blend **0.917**
- **m = 13.5 d** (.021 .041 .060 .081 .114 .147 .182): D-A = 0.467080 ⇒ 0.065876 ⇒ 0.9341; D-B = 0.651058 ⇒ 0.091834 ⇒ 0.9082; blend **0.932**
Interpolating the 50% band at m ≈ 6.4 d and 8.4 d: 0.826 + (0.5/1.3)(0.861 − 0.826) = **0.839**; 0.861 + (1.2/3.8)(0.917 − 0.861) = **0.879**.
⇒ 90% **[0.786, 0.932]**, 50% **[0.839, 0.879]**.

Deaths sit **0.092 above cases** at horizon 0 (0.861 vs 0.769) — marginally narrower than last week's 0.095 and, as last week, **entirely a delay-shape difference**: both metrics have identical 6/7-day anchor coverage. The gap is the 2.6-day curve difference.

---

## 4. Uganda — truncation and delay-shape evidence

**Nothing new arrived this week except the freeze getting longer, and that is itself the evidence.** `dashboard_as_of_date` is still **2026-07-28**; `dashboard_updated_relative` moved 42 → "**Updated 49 days ago**", and 07-28 + 49 = **2026-09-15** = forecast_date exactly, so this run's scrape *did* execute today and found the headline as-of date unchanged. `numerical_data_uganda_cases.csv` still ends 07-28 with **66 rows**; the snapshot CSV still has exactly two rows with `total_persons_tested` 2482 (07-21) / 3525 (07-28) — **the one measured revision has now gone 21 days without a successor**. The freeze is **49 days** long, against a series that had essentially no gaps from 2026-06-11 to 2026-07-28 (66 rows over the 75 days 05-15 → 07-28 ⇒ only 9 missing days).

**This scores last week's Uganda profile as a third consecutive miss in the same direction.** The 09-08 run put `late_report_+1` at **0.430**, i.e. it assigned 43% of the missing cohort to a refresh landing in 09-07…09-13. No refresh landed. The 09-01 run's 0.520 and the 08-25 run's 0.640 likewise did not land. Three consecutive misses, against exactly **one** measured revision lag of **28 days**, say the dashboard refreshes on a multi-week, irregular cadence — or has stopped. I flatten and delay the profile again, moving mass out of +1 for a third time (0.640 → 0.520 → 0.430 → **0.360**).

**Hard structural floor from day-coverage.** Anchor 07-28 vs cohort week 09-07 → 09-13: **all seven cohort days lie after the anchor**, by **41 to 47 days** (last week 34–40). So **0/7 are observable** and the literal value of `unreported_this_week` is **1.000**. Because the brief requires avoiding the 1.00 extreme — and because a dashboard refresh could still deliver the whole cohort week at once — I adopt **0.991** for cases, 90% **[0.948, 0.998]**, 50% **[0.979, 0.996]**, a small increase on last week's 0.990 to reflect the wider gap. **Read this as "essentially all of it, by construction", not as a fitted estimate.**

**Ascertainment itself is strong, which is why the backfill would be near-complete and the residual small** (all as-of the 07-21/07-28 panel): `total_persons_tested` **3525** for 20 cases = **176.25 tests per confirmed case**; `alerts_verified` 594 / `total_alerts` 604 = **98.34%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%**; `travellers_screened` 5465 ⇒ active point-of-entry detection, consistent with 15 of 20 cases caught as importations. (`inbound` 2105 + `outbound` 1714 = 3819 ≠ 5465, so `travellers_screened` must include other categories; I use only the headline 5465.) The freeze is therefore an interruption in an otherwise reliable system, and nearly all of the 0.991 is *recoverable publication lag*.

**Reprofiling on 49 dumpless days plus the single measured 28-day revision lag** — mass moves further from +1 into +2/+3/+4:

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.991 | 0.360 | 0.330 | 0.175 | 0.081 | 0.631 | 0.301 | 0.126 | **0.045** |
| deaths | 0.993 | 0.340 | 0.332 | 0.180 | 0.085 | 0.653 | 0.321 | 0.141 | **0.056** |

(Last week: cases 0.430 / 0.320 / 0.145 / 0.055, residual 0.040; deaths 0.405 / 0.325 / 0.152 / 0.060, residual 0.050.)

Coherence: cases 0.360 + 0.330 + 0.175 + 0.081 = 0.946, + 0.045 = **0.991** ✓ (0.991 − 0.360 = 0.631 → 0.301 → 0.126 → 0.045 ✓). Deaths 0.340 + 0.332 + 0.180 + 0.085 = 0.937, + 0.056 = **0.993** ✓ (0.993 − 0.340 = 0.653 → 0.321 → 0.141 → 0.056 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution, and a death must be preceded by a case confirmation); the deaths:cases residual ratio 0.056/0.045 = **1.24×** is deliberately far smaller than DRC's 1.77× because Uganda's gap is publication lag, not investigative backlog. With `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline in Uganda at all**.

**Read the Uganda column with its caveat:** the headline 0.991 is almost entirely *recoverable publication lag* (residual at +4 only 0.045), the opposite composition to DRC's, where a much lower headline (0.769) carries a residual of comparable size (0.035) built out of genuine investigative backlog, 34 days of unreleased batch and a 3-day head lag.

---

## 5. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 09-07…09-13 ≈ **639** (§3.5; direct route 637, propagated route 641; ~560–730 across r ∈ [0.93, 1.15]). Applying the adopted profile: ≈ 0.231 × 639 = **148** already captured in the week's own reports; **≈ 376** arriving as late reports in week +1 (by 09-20); ≈ **73** at +2; ≈ **15** at +3; ≈ **6** at +4; **≈ 22 still missing at +4**. (148 + 376 + 73 + 15 + 6 + 22 = 640 ≈ 639 ✓)
Cross-check: 148 on-time out of the ≈ **600** booked in 09-07…09-13 leaves **452** of backfill for earlier cohorts = **64.6/day**, against 63.9/day on the completed prior week ✓ (§3.5).

**DRC deaths.** Booked in 09-07…09-12 = 3475 − 3226 = **249** over 6 days = 41.5/day; full-week booked ≈ **290**. With F_d(∞) = 0.934 and E_d = 8.69 d, g^(−8.69) = exp(−8.69 × 0.00422269) = exp(−0.036695) = 0.963970 ⇒ booked = 0.934 × 0.963970 = **0.900348 × I_d(W)** ⇒ direct-route true cohort ≈ 290.5/0.900348 = **323**. Propagated route: previous week booked 276 ⇒ true ≈ 276/0.900348 = 307, × the deaths' own 1.024 = **314**. The two routes agree to 2.9%; I adopt **≈ 319**. Then ≈ 0.139 × 319 = **44** captured at anchor; **≈ 161** at +1; ≈ **68** at +2; ≈ **19** at +3; ≈ **7** at +4; **≈ 20 still missing at +4**. (44 + 161 + 68 + 19 + 7 + 20 = 319 ✓)
Internal check: implied true death:case ratio 319/639 = **0.499**, against the observed incremental 249/514 = 0.484, the cumulative 0.483, and the two dumps' 0.672 / 0.564. It sits just above the cumulative, as it must when the death curve is slower than the case curve, and the run-to-run sequence is tightening: 0.585 (08-25) → 0.527 (09-01) → 0.504 (09-08) → **0.499**.

**Uganda.** `new_confirmed_cases` = 0 on all 37 days 06-22 → 07-28, last case 06-21 (**84 days** before the cohort week end 09-13 = exactly 4.0 full 21-day follow-up periods), all 20 cases resolved, 0 admissions, 0 active contacts, 176.25 tests per confirmed case ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements — useful for interpreting any single case that does appear — not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **The delay scale rests on a stock/throughput proxy, not on an observed onset→report lag.** There is still no line list, no onset-date epidemic curve and no lab-turnaround field anywhere in `data/processed/`. F(d) and F_d(d) are built from (a) the isolation stock/throughput residence ratios, (b) the anchor's day-coverage, and (c) validation against the decomposition of the week's ≈600 bookings. The proxy has now been validated out-of-sample once (9.673 predicted vs 9.717 realised, +0.45%), which is genuine progress — but the *shape* of the curve, hence the whole +1…+4 split, is still not independently observed. Only the aggregate lag scale is.
2. **The isolation series lost its two freshest days.** `national_suspected_cases_in_isolation` is absent on 09-11 and 09-12 (parser rows), so the current-week mean rests on 4 Mon–Thu values corrected by a weekday-matched ratio (826.50 → 838.6, +3.1%). Using the raw 4-day mean instead would give residence 9.647 d for cases and 19.916 d for deaths, moving the adopted medians by ~1.5% — small, but it is an assumption, and last week's uncorrected 4-day mean produced a 4.5% bias.
3. **Branch weighting is the biggest discretionary choice and I nearly moved it the wrong way.** The unbroken SitRep numbering N°114→N°121 is strong evidence that INSP *produces* a daily report, which superficially argues for loading Branch B (a 09-13 figure exists). I kept B = 0.10 on the grounds that two independent channels both reach exactly forecast_date − 3 on two consecutive runs. If instead the truth is that reports are posted promptly and our pipeline simply lags, the cases headline should be nearer **0.687** and the deaths headline nearer **0.808** — a 0.08/0.05 shift. This is the single largest identified risk in the file.
4. **The dump regime call has flipped, and it is one observation either way.** For two runs I predicted a batch around 09-10 on a single 32-day precedent; 09-10 passed with an ordinary +80/+49. I now weight "regime ended, replaced by a distributed trickle" at ~70%. But 34 dumpless days is also 34 days of material accumulating somewhere, and if a large reconciliation batch lands in +2 or +3 the +2 (0.114 cases / 0.213 deaths) and +3 (0.023 / 0.060) values are too low and the +1 values too high.
5. **Last week's "case-only catch-up" inference has been partly reversed, which is a warning about single-week partials.** The 09-08 run measured the incremental CFR ratio at 0.928 on a 6-day partial and built a 2.9-day case–death curve gap on it; the completed week reads 0.976 and this week 1.004. The gap is now 2.6 d. Any quantity computed on a 6-day partial and compared to a 7-day history inherits a systematic bias — this is why §2.3 now flags that the deaths booking-date variant (0.143) understated the realised value (0.185) last week.
6. **The investigation-queue evidence has been dark for five weeks running.** `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` stop at 08-04 (13393 / 270) — **39 days** stale — while `national_cumulative_suspected_deaths` is **63 days** dark. If the investigation queue has resumed growing faster than the isolation stock suggests, both residuals are too low.
7. **All seven mirror files carry `downloaded_this_run: false` *and* `used_local_cache: false` while the four core indicators nevertheless advanced 09-05 → 09-10.** The flags therefore do not track content freshness, and I have used only the `latest_date`/`latest_value` fields, which reconcile exactly with the combined CSV (7022 / 3398 / 1671 / 837 at 09-10). If the flags do mean something I have not inferred, the mirror channel's health is less certain than §3.5's asymptote of 0.966 assumes.
8. **The two freshest DRC rows come from the PDF parser alone.** 09-11 (N°120) and 09-12 (N°121) are `insp_gap_fallbacks`, not mirror rows, and N°120 yielded only cases and deaths. The parser has been wrong before at scale (the 2026-05/06 `github_parser_conflicts` show parser values of 2, 4, 1000001 against mirror values in the hundreds) and it produced the junk `recovered: "7"` for 09-12 this run. Cases 7113/7200 and deaths 3437/3475 are monotone and on-trend, so I accept them; but the anchor now rests on a channel with a documented failure mode.
9. **The growth factor is modest and the channels disagree in the second decimal.** Booked-corrected 1.057, queue inflow 1.032, Sunday-grid cases 1.024, deaths 1.024 ⇒ r = 1.03. The within-week fade in the case ratios (1.092 early, 1.035 late) may mean the true current value is nearer 1.00. That would lower the implied cohort (639) by ~3% but barely move the fractions, which depend on the growth weights only through their ratio.
10. **Uganda is quantitatively conditional and now has 49 days of nothing.** The anchor (07-28) precedes the whole cohort week by 41–47 days, so the literal headline is 1.000 and my 0.991 is a deliberate non-extreme encoding, not a fitted value. Its profile rests on exactly one measured revision (the 2482 → 3525 tests figure, visible 28 days late) plus three consecutive weeks of no refresh. If the next refresh confirms Uganda has passed its end-of-outbreak criterion (last case 06-21, **84 days** = 4.0 follow-up periods before the cohort week end), the whole Uganda block becomes moot rather than wrong.
11. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed, verified by day-of-year arithmetic (§2.1) and cross-checked against the Uganda metadata's "Tuesday, 28 July 2026" plus 07-28 + 49 = 2026-09-15. Note the run context's description of 2026-09-15 as a Monday is arithmetically incorrect (it is a Tuesday); the current week-ending is 2026-09-13 either way.
12. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — DRC cases **0.035** (90% 0.010–0.092), DRC deaths **0.062** (0.020–0.145), Uganda cases **0.045** (0.010–0.145), Uganda deaths **0.056** (0.014–0.160) — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment.

---

## 7. What changed from the prior (`reasoning/2026-09-08_future-underreporting.md`)

| quantity | prior (w/e 09-06) | now (w/e 09-13) | driver, with evidence |
|---|---|---|---|
| prior's **full-week case estimate 588** (from a 6-day 504) | estimate | **realised 586** | ✓ Error **2 (0.34%)**. The 7/6 scaling was right for cases. |
| prior's **full-week death estimate 262.5** (from a 6-day 225) | estimate | **realised 276** | ✗ **−13.5 (−4.9%)**. The 7th day booked 51 deaths against a 37.5/day rate (1.36×). Deaths load late in the week; §2.3 now carries the caveat. |
| prior's **booking-date variants** (0.143 both metrics) | quoted | **realised 0.140 (cases), 0.185 (deaths)** | Cases error 0.003 ✓; deaths error 0.042 ✗, same cause as the row above. |
| prior's **Branch A** (no 09-06 value available at the 09-08 anchor), weight 0.90 | assumed | **upheld** | Both channels reach exactly forecast_date − 3 on two consecutive runs; the 09-06 value arrived afterwards. Branch weights kept at **0.90/0.10** — §6.3 records the argument for moving them and why I did not. |
| prior's **case residence estimate 9.673 d** for w/e 09-06 | 6-day partial / 4-day isolation mean | **realised 9.717 d** | ✓ **+0.45%**. First out-of-sample validation of the stock/throughput proxy. |
| prior's **death residence estimate 21.67 d** for w/e 09-06 | same construction | **realised 20.630 d** | ✗ **−4.8%** overstated. The prior's death-curve widening to 7.6 d was therefore too aggressive, and is walked back. |
| prior's **cohort estimate 605 cases / 305 deaths** for w/e 09-06 | estimate | **re-estimated 622 / 307** | ✓ **+2.8% / +0.7%** — versus the 09-01 run's +22% case error. The two reconstruction routes now agree to **0.6%** (637 vs 641). |
| prior's **dump due ≈09-10, inside +1** | mass loaded into +1 | **no dump; 09-10 booked +80/+49; 34 dumpless days > the 32-day maximum precedent** | **Revised away.** The single precedent has been exceeded. "Trickle regime" weight raised 40% → **~70%**; the lumpy-batch justification for a heavy +1 is withdrawn (though +1 stays heavy on head-lag grounds). |
| **growth factor `r`** | 1.04/week (90% 0.90–1.20) | **1.03/week** (90% 0.93–1.15) | Matched case windows **1.0637**, queue inflow **1.032**, Sunday-grid **1.024**, deaths **1.0243**. The delay-shortening artefact has **vanished** (residence +0.7% vs −9.7%), so almost no correction is needed. First run in four that does not reverse its predecessor. |
| **case delay median** | 4.7 d | **4.6 d** | Pure scaling on flat residence (0.4677 × 9.789 = 4.58); healthier publication channel (unbroken N°114→N°121, 45 consecutive complete rows). E[d] 6.02 → **5.90 d** (−2.0%). |
| **death delay median** | 7.6 d | **7.2 d** | **Narrowed.** Death residence −2.05% (20.630 → 20.207); incremental CFR ratio 0.928 (partial) → 0.976 (completed) → **1.004**; crude CFR turned back positive; this week's excess was **death-enriched** (+14.5 deaths = 5.0% vs +14 cases = 2.3%, ratio 2.2×); trailing death windows stepped 260/271/277 → **303/303/300**. E_d 9.12 → **8.69 d**. |
| **case–death curve gap** | 2.9 d | **2.6 d** | Narrowed on the four measurements above. Last week's "case-only catch-up" was a one-week excursion measured on a 6-day partial. |
| DRC cases `unreported_this_week` | 0.776 | **0.769** | **−0.007**, the smallest move of any run, and entirely from the curve recalibration (4.7 → 4.6 d, asymptote .964 → .966). Anchor geometry and branch weights are unchanged; re-running the prior's own curve on this week's weights reproduces **0.775**. |
| DRC cases `late_report_+1` | 0.585 | **0.588** | Essentially unchanged. The dump-in-+1 argument is gone, but the mechanical 3-day head lag on a 45-row clean series, a mirror that advanced 5 days between runs, and a stable 64.6/day trickle all keep +1 heavy. Shave reduced 0.021 → 0.020. |
| DRC cases `still_unreported_+4` | 0.038 | **0.035** | Down: second consecutive defect-free cohort week, 45 consecutive clean rows, unbroken SitRep numbering, **seven** weeks with no republication event, pending-outcome share falling a sixth week. Held up by 34 days of ageing backlog past every precedent. |
| DRC deaths `unreported_this_week` | 0.871 | **0.861** | −0.010 from the faster death curve (7.6 → 7.2 d). Coverage remains symmetric (6/7 both metrics), so the whole cases-deaths gap is delay-shape. |
| **deaths-minus-cases gap at h0** | 0.095 | **0.092** | Narrowed slightly, tracking the curve gap 2.9 → 2.6 d. |
| DRC deaths `still_unreported_+4` | 0.070 (1.84× cases) | **0.062 (1.77× cases)** | Ratio lowered as the death channel sped up, but held above the 07-22 dump's measured 1.65× by the 63-day-dark suspected-deaths channel and 1953 pending outcomes; still far below the raw curve implication of 2.16×. |
| DRC data-quality defect of the week | none (0/6) | **none on cases/deaths (0/6); recovered + isolation lost on 09-11, 09-12** | Second consecutive clean cohort week on the two metrics. The new defect is that the head of the series now comes from the **PDF parser**, which carries fewer indicators and produced a junk `recovered: "7"` (correctly suppressed). |
| **row rewrites** | six rows rewritten/filled (08-16, 08-23, 08-25, 08-27, 08-29, 08-30) | **zero** | No previously published row changed this run — the first such week. |
| Uganda `late_report_+1` | 0.430 | **0.360** | **Scored as a third consecutive miss** — no refresh landed in 09-07…09-13 either. Freeze now **49 days** (07-28 + 49 = forecast_date exactly). Mass moves into +2 (0.320 → **0.330**), +3 (0.145 → **0.175**) and +4 (0.055 → **0.081**). |
| Uganda `unreported_this_week` | 0.990 / 0.992 | **0.991 / 0.993** | Structural: anchor 07-28 now precedes cohort days by **41–47 days** (was 34–40). Still 0/7 days covered, literal floor 1.000; these are the intentionally non-extreme encodings. |
| Uganda `still_unreported_+4` | 0.040 / 0.050 | **0.045 / 0.056** | Nudged up with the longer freeze and a third week without a successor revision; held small because ascertainment quality is well evidenced (176.25 tests/case, 98.34% alerts verified, 98.80% contacts closed). |
| Uganda snapshot | `total_persons_tested` 3525 (unchanged 2 weeks) | **still 3525, third week unchanged** | The one measured revision has now gone **21 days** without a successor. |

Newly confirmed rather than changed: INSP's never-revise-down behaviour on *published* confirmed cumulatives; the trickle-between-dumps character of DRC backfill (trickle volume 61.3 → 63.4 → 57.7 → 63.9 → **64.6**/day, the most stable pair yet); `outdated_INSP_reports.csv` unchanged for a **seventh** week; and the isolation stock/throughput ratio as the delay-scale proxy — now validated **out-of-sample** to 0.45% rather than merely used.

---

## 8. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓ (min 0.002, max 0.998)
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.588 + 0.114 + 0.023 + 0.009 = 0.734, + 0.035 = **0.769** ✓;
  DRC deaths 0.505 + 0.213 + 0.060 + 0.021 = 0.799, + 0.062 = **0.861** ✓;
  Uganda cases 0.360 + 0.330 + 0.175 + 0.081 = 0.946, + 0.045 = **0.991** ✓;
  Uganda deaths 0.340 + 0.332 + 0.180 + 0.085 = 0.937, + 0.056 = **0.993** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.181 ≥ 0.067 ≥ 0.044 ≥ 0.035 ✓; DRC deaths 0.356 ≥ 0.143 ≥ 0.083 ≥ 0.062 ✓; Uganda cases 0.631 ≥ 0.301 ≥ 0.126 ≥ 0.045 ✓; Uganda deaths 0.653 ≥ 0.321 ≥ 0.141 ≥ 0.056 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = **36 data rows** + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-09-13; +1…+4 → 2026-09-20 / 09-27 / 10-04 / **2026-10-11**, successive Sundays, each verified by day-of-year arithmetic (§2.1) ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-09-12 / 2026-07-28) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, `data/processed/outdated_INSP_reports.csv`, `forecasts/future_underreporting/2026-09-08.csv`, or `reasoning/2026-09-08_future-underreporting.md`. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence and clearance-rate arithmetic and validated against the in-repo decomposition of the current week's ≈600 bookings ✓
- Source reconciliation declared: on **2026-08-25** the authoritative INSP PDF (N°103) value **2744** is used for deaths in preference to the mirror's 2755 (`parser_preferred_override`); on **2026-08-08** the parser values 4294 / 1960 are used in preference to the mirror's 4209 / 1916. For **2026-09-11** and **2026-09-12** the parser is the *only* channel (mirror ends 09-10) and its cases/deaths are accepted as authoritative INSP SitRep values ✓
- Data-quality exclusions declared: the **2026-08-05** row (cases "1", deaths "850") is excluded as arithmetically impossible national cumulatives; the **2026-08-06** row's `national_cumulative_suspected_cases` = 22 is disregarded; the **2026-09-12** `insp_fallback` value `national_cumulative_recovered_cases: "7"` is junk (recovered stood at 1671 on 09-10) and is disregarded, as the pipeline itself did. None affects any figure above. **No slot corrections were required for any cohort-week cases or deaths value** ✓
- Calendar discrepancy declared: the run context describes 2026-09-15 as a Monday; day-of-year arithmetic and the Uganda metadata's "Updated 49 days ago" both make it a **Tuesday**. `current_week_ending` = 2026-09-13 under either reading ✓
