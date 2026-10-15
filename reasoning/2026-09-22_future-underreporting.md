# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-22 (from run context — no clock, no web, no code execution)
**Output CSV:** `forecasts/future_underreporting/2026-09-22.csv` (36 data rows + header; 18 per country). No prior file existed for this date, so **no `_v2` suffix**.
**Prior companion:** `reasoning/2026-09-15_future-underreporting.md` — used as a **prior to be updated, not copied**. §7 scores it item by item. Last week's headline was "a system that has stopped changing"; this week the data overturn that, and the change is the largest of any run.

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we now have, and how fast does it fill in?" It is **not** a four-week count forecast, and it is **not** the permanent undercount (`forecasts/underreporting/…`). The only bridge to permanent underreporting is `still_unreported_fraction` at **+4** — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-09-18** (120 dated rows; **6 new rows** since the last run: 09-13 … 09-18, and **no rewrites of any earlier row**); `national_cumulative_recovered_cases` now ends **09-16** (1798); `national_suspected_cases_in_isolation` also ends **09-16** (905) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror plus an INSP-PDF parser fallback. Mirror per-indicator `latest_date` **2026-09-16** for cases **7475**, deaths **3605**, recovered **1798**, isolation **905**, with `downloaded_this_run: false` **and** `used_local_cache: false` on all seven files (a **second** consecutive run with that pattern while the four core indicators nevertheless advanced 09-10 → 09-16). The three suspect channels are unchanged for a **sixth** consecutive run: `national_cumulative_suspected_cases` **2026-08-04 / 270**, `national_suspected_cases_under_investigation` **2026-08-04 / 13393**, `national_cumulative_suspected_deaths` **2026-07-11 / 91**. `insp_fallback`: date **2026-09-18**, SitRep **N°127**, cases **7614**, deaths **3676**; `missing_columns` = recovered + isolation + the three suspect channels; `post_url` = `insp.cd/sitrep-n127-mvebdb-18-09-2026/`. **Three new `insp_gap_fallbacks`**: **09-14 (N°123**, cases 7345 / deaths 3545 / isolation 938 / recovered 1753), **09-17 (N°126**, cases 7541 / deaths 3639, recovered reported as junk **"7"**) and **09-18 (N°127**, cases + deaths only). `parser_preferred_dates` unchanged at **[2026-08-08, 2026-08-25]**; no new `github_parser_conflicts` |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **unchanged for an eighth consecutive week**; `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28; last case **2026-06-21** (value 1, cumulative 20) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Still only two snapshots, 2026-07-21 and 2026-07-28. `total_persons_tested` **2482 (07-21) / 3525 (07-28)** — **unchanged for a fourth consecutive week**, i.e. the one measured revision has now gone **28 days** without a successor. All 15 other fields identical on both rows: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed_all_time 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, travellers_screened 5465, inbound 2105, outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_as_of_text` = "Tuesday, 28 July 2026", `dashboard_updated_relative` = "**Updated 56 days ago**" (49 → 56), `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` "20", `latest_total_persons_tested` "3525" |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged for an eighth week** — still exactly 3 superseded PDFs, newest `moved_at` 2026-07-28. **No republication/supersession event in eight weeks** |
| `reasoning/2026-09-15_future-underreporting.md` | Prior. Its cohort reconstruction (639 / 319), r = 1.03, branch weights, median 4.6 d / 7.2 d, residence estimates and Uganda +1 = 0.360 are all scored in §7 |
| `forecasts/future_underreporting/2026-09-15.csv` | The prior's published numbers, scored in §7 |

**Authority / reconciliation.** DRC = INSP (national MoH institute), the authoritative source; Uganda = national MoH dashboard, single source. No aggregator is used for either. Two DRC channels coexist: the **mirror** (`INRB-UMIE/BDBV2026-Data`, now ending **09-16**) and the **INSP PDF parser** (now ending **09-18**). The parser is the fresher channel by two days for the second run running. The two standing reconciliations are retained unchanged: **2026-08-25 deaths = 2744** (INSP N°103 preferred over the mirror's 2755) and **2026-08-08 = 4294 / 1960** (parser preferred). No *new* disagreement this run.

### 1.1 Data quality in the cohort week: clean on the two metrics, thinner still on the ancillaries

| date | cases | deaths | recovered | isolation | source channel |
|---|---|---|---|---|---|
| 09-13 | 7258 | 3510 | 1726 | 905 | mirror |
| **09-14** | **7345** | **3545** | 1753 | 938 | parser N°123 |
| **09-15** | **7404** | **3577** | 1776 | 930 | mirror |
| **09-16** | **7475** | **3605** | 1798 | 905 | mirror (head) |
| **09-17** | **7541** | **3639** | — (junk "7" dropped) | — | parser N°126 |
| **09-18** | **7614** | **3676** | — | — | parser N°127 |
| **09-19** | *no row* | *no row* | — | — | — |
| **09-20** | *no row* | *no row* | — | — | — |

**Defect rate on cases and deaths: 0/5 = 0%** — a third consecutive fully clean cohort week. Every used column is monotone non-decreasing (cases 8 → 7614, deaths 4 → 3676, recovered 1 → 1798, with the 08-05 row excluded). The series now has **51 consecutive complete daily rows on cases and deaths** (07-30 → 09-18: 2 + 31 + 18 = 51 days, no gaps).

**The ancillaries degraded further, and in a *new* way.** Isolation and recovered are now missing on **four** of the last eight dates (09-11, 09-12, 09-17, 09-18) — and, importantly, the 09-11/09-12 gaps were **not** backfilled even though the mirror advanced from 09-10 to 09-16 in the meantime. The mirror's isolation and recovered files genuinely skip those two dates. That matters for §3.3's delay-scale proxies: the current-week isolation mean rests on **3 of 7** days (09-14, 09-15, 09-16), the thinnest basis in any run.

**A junk value was again correctly suppressed.** `insp_gap_fallbacks` for 09-17 (N°126) carries `national_cumulative_recovered_cases: "7"`, arithmetically impossible (recovered stood at 1798 on 09-16 and the series never falls) — the *identical* failure mode as 09-12 (N°121) last run. The combined CSV leaves 09-17 recovered **blank**; I likewise disregard it. **Earlier exclusions retained unchanged:** the 2026-08-05 row (cases "1", deaths "850") is excluded; the 2026-08-06 row's `suspected_cases` = 22 is disregarded. **Basis:** confirmed cases and confirmed deaths only; suspected counts are used *as pipeline evidence about delay*, never added to any count. Countries and metrics kept strictly separate; no series merged.

### 1.2 The publication channel: cadence perfect, our reach one day worse

SitRep numbering: **N°121 = 09-12** (prior run's head) → **N°123 = 09-14** → **N°126 = 09-17** → **N°127 = 09-18**. 127 − 121 = **6 report numbers over 6 calendar days**, so INSP published on every day 09-13 … 09-18 (N°122 = 09-13, N°124 = 09-15, N°125 = 09-16), Sunday 09-13 included, with **no skipped number**. Eight-week record: `outdated_INSP_reports.csv` unchanged, i.e. no SitRep has been republished or superseded since 07-28.

**Head lag of the data available to this run = 4 days** (anchor 09-18 vs forecast_date 09-22), against **3, 3, 2** on the three previous runs. The mirror's own reach also slipped, from forecast_date − 5 (09-10 at the 09-15 run) to forecast_date − 6 (09-16 at this run). Both channels lost a day. As before, the URL slug dates are *report* dates, not posting dates (N°127's slug and PDF both read 18-09-2026 = its data date), so the repo still contains **no** measurement of INSP's posting lag — only of our pipeline's reach. That reach has now been 2, 3, 3, **4** days over four runs, and the widening is the single largest mechanical driver of this week's headline.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a **Thursday** (2024-01-01 Monday; 2024 leap ⇒ 2025-01-01 Wednesday; ⇒ 2026-01-01 Thursday), so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Days-before-month: Jan 0, Feb 31, Mar 59, Apr 90, May 120, Jun 151, Jul 181, Aug 212, Sep 243, Oct 273.

- **2026-09-22** = 243 + 22 = day **265**; 264 = 7×37 + 5 ⇒ Thursday + 5 = **Tuesday** ✓ (all nine runs have been Tuesdays). **Independent in-repo confirmation:** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_date` 2026-07-28 with `dashboard_updated_relative` "Updated **56** days ago"; 07-28 = day 209, and 209 + 56 = **265 = 2026-09-22** ✓. The scrape therefore executed today and found Uganda's headline as-of date unchanged.
- **2026-09-20** = day **263**; 262 = 7×37 + 3 ⇒ **Sunday** ✓ (valid week-ending).
- **2026-09-14** = day **257**; 256 = 7×36 + 4 ⇒ **Monday** ✓ (valid week-start).
- **2026-09-18** = day **261**; 260 = 7×37 + 1 ⇒ **Friday** ✓ — the anchor is a **Friday**, i.e. **two** days short of the week end. This is a geometry change from the last two runs, where the anchor was a Saturday (one day short).
- Horizons: **2026-09-27** = day 270, 269 = 7×38 + 3 ⇒ Sunday ✓; **2026-10-04** = 273 + 4 = 277, 276 = 7×39 + 3 ⇒ Sunday ✓; **2026-10-11** = 284, 283 = 7×40 + 3 ⇒ Sunday ✓; **2026-10-18** = 291, 290 = 7×41 + 3 ⇒ Sunday ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (same as all eight priors).

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-09-20** (epi week Mon 2026-09-14 → Sun 2026-09-20) — the most recent *completed* reporting week as of forecast_date 09-22, and the cohort whose completeness is assessed.
- **`anchor_date` = 2026-09-18 for DRC** (last dated row; the data date of SitRep N°127) and **2026-07-28 for Uganda** (`dashboard_as_of_date`; the case series also still ends 07-28). Anchors are country-specific and carried per row: the two systems now differ by **52 days** in staleness, and that difference *is* part of the answer.
- **Anchor position — the geometry worsened by a full day.** Cohort-day ages at anchor: 09-14 → 4, 09-15 → 3, 09-16 → 2, 09-17 → 1, 09-18 → 0, **09-19 → unobserved (F = 0)**, **09-20 → unobserved (F = 0)** ⇒ **5 of 7** days for cases **and** 5 of 7 for deaths (last week 6 of 7). The metrics remain symmetric in coverage; the difference between them is purely a *delay-shape* difference.
- **Horizons.** +1 = **2026-09-27**, +2 = **2026-10-04**, +3 = **2026-10-11**, +4 = **2026-10-18**. Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition, and the booking-date variant scored

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 09-14 → 09-20, deaths that **occurred** in that window — not of cases whose lab confirmation happened to be *booked* in that week. That is what makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Scoring last week's booking-date figures.** The prior quoted **0.143** for both metrics (a flat 6/7-day partial).
- *Cases.* Printed 6-day partial was 7200 − 6686 = 514; the completed week reads 7258 − 6686 = **572** ⇒ realised **1 − 514/572 = 0.1014**. Error **−0.042**, an **over**-estimate: the 7th day (Sunday 09-13) booked only **58** cases against the 85.7/day run-rate (**0.68×**).
- *Deaths.* Printed partial 249; completed week 3510 − 3226 = **284** ⇒ realised **1 − 249/284 = 0.1232**. Error **−0.020**, also an over-estimate: the 7th day booked **35** deaths against 41.5/day (**0.84×**).

**Both errors have the same cause, and it is now measurable: Sunday is a low-booking day.** Flat 7/6 or 7/5 scaling of a partial week is biased. Weekday factors, computed from the four complete weeks w/e 08-23 … 09-13 as each day's increment over its own week's mean:

| weekday | cases (4-week mean ratio) | deaths (4-week mean ratio) |
|---|---|---|
| Mon | 0.979 | 1.0845 |
| Tue | 0.968 | 0.9805 |
| Wed | 1.107 | 0.9535 |
| Thu | 1.024 | 0.9315 |
| Fri | 1.071 | 1.0178 |
| Sat | 1.011 | 1.0203 |
| Sun | **0.840** | 1.0120 |
| **Σ** | **7.000** ✓ | **7.000** ✓ |

(Cases Sunday ratios by week: 70/80.43 = 0.870, 59/73.71 = 0.800, 82/83.71 = 0.980, 58/81.71 = 0.710 ⇒ mean 0.840. Last run's caveat "deaths load late in the week" is *not* supported on the completed data — deaths are nearly flat across weekdays, ratio spread 0.93–1.08 versus cases' 0.84–1.11.)

**For the current week the observed days are Mon–Fri only.** Mon–Fri weight: cases 0.979 + 0.968 + 1.107 + 1.024 + 1.071 = **5.149** of 7 (73.56%, not the naive 71.43%); deaths 1.0845 + 0.9805 + 0.9535 + 0.9315 + 1.0178 = **4.9678** of 7 (70.97%).
Printed 5-day increments: cases 7614 − 7258 = **356**; deaths 3676 − 3510 = **166**.
Weekday-corrected full-week booking estimates: cases 356 × 7/5.149 = 356 × 1.35949 = **484**; deaths 166 × 7/4.9678 = 166 × 1.40906 = **234**. (Naive 7/5 would give 498 and 232.)
⇒ booking-date truncation **1 − 356/484 = 0.264** for cases and **1 − 166/234 = 0.291** for deaths. Anyone consuming this CSV as "revision of the printed increment" must use **≈0.26 / ≈0.29**, **not** the 0.884 / 0.928 headlines. The epidemiologically meaningful backfill question is necessarily occurrence-based.

### 2.4 Countries included / excluded

- **DRC — included.** Large, ongoing transmission: 7614 confirmed cases / 3676 confirmed deaths at 09-18.
- **Uganda — included per run context, with the caveat now at its strongest yet.** `local_cases` = 5 alongside `imported_cases` = 15 ⇒ documented in-country onward transmission, so this is **not** a single-imported / medevac-only situation and is not excludable on those grounds. But it is almost certainly over: `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days**; last case **2026-06-21** (day 172), which is **91 days** before the cohort week end 09-20 (day 263) = **exactly 13 weeks = 4.33 full 21-day follow-up periods**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%** closed; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recoveries + 2 deaths = 20 = every case resolved; `total_persons_tested` 3525 for 20 cases = **176.25 tests per confirmed case**. **The expected true size of Uganda's current-week cohort is ≈ 0, so all Uganda fractions must be read as conditional on a case/death actually having occurred in 09-14 → 09-20.** Implied late counts ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no imported-case-only or medevac-only country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the ISO (Sunday-ending) grid — bookings have decelerated sharply

Cumulative confirmed read directly off `DRC_numerical_data_daily.csv` — again **no interpolation is needed on any Sunday**. The current week is a 5-day partial for both metrics.

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 08-02 | 3802 | 540 | 1707 | 270 |
| 08-09 | 4381 | 579 | 2011 | 304 |
| 08-16 | 5021 | 640 | 2378 | 367 |
| 08-23 | 5584 | 563 | 2680 | 302 |
| 08-30 | 6100 | 516 | 2950 | 270 |
| 09-06 | 6686 | **586** | 3226 | **276** |
| 09-13 | **7258** | **572** | **3510** | **284** |
| **09-20 (current)** | **7614 @ 09-18** | **356 over 5 d** | **3676 @ 09-18** | **166 over 5 d** |

**Booked rates per day:** cases 83.71 (w/e 09-06) → 81.71 (09-13) → **69.14** (current, weekday-corrected 484/7); deaths 39.43 → 40.57 → **33.43** (234/7).

⇒ Bookings fell **−15.4%** on cases and **−17.6%** on deaths week-over-week. That is the largest weekly fall in the record.

**Matched trailing-7-day windows on cases** (no interpolation anywhere; C(D) − C(D−7) against the same statistic 7 days earlier):

| window end | cases | window 7 d earlier | cases | ratio |
|---|---|---|---|---|
| 09-14 | 7345 − 6757 = 588 | 09-07 | 6757 − 6186 = 571 | 1.0298 |
| 09-15 | 7404 − 6843 = 561 | 09-08 | 6843 − 6250 = 593 | 0.9460 |
| 09-16 | 7475 − 6942 = 533 | 09-09 | 6942 − 6342 = 600 | 0.8883 |
| 09-17 | 7541 − 7022 = 519 | 09-10 | 7022 − 6436 = 586 | 0.8857 |
| 09-18 | 7614 − 7113 = 501 | 09-11 | 7113 − 6522 = 591 | 0.8477 |

Sum = 1.0298 + 0.9460 + 0.8883 + 0.8857 + 0.8477 = 4.5975; mean = **0.9195**. Note the *monotone within-week decay*: 1.030 → 0.848, i.e. the deceleration is accelerating.

**Matched trailing-7-day windows on deaths:**

| window end | deaths | 7 d earlier | deaths | ratio |
|---|---|---|---|---|
| 09-14 | 3545 − 3267 = 278 | 09-07 | 3267 − 3007 = 260 | 1.0692 |
| 09-15 | 3577 − 3310 = 267 | 09-08 | 3310 − 3039 = 271 | 0.9852 |
| 09-16 | 3605 − 3349 = 256 | 09-09 | 3349 − 3072 = 277 | 0.9242 |
| 09-17 | 3639 − 3398 = 241 | 09-10 | 3398 − 3095 = 303 | 0.7954 |
| 09-18 | 3676 − 3437 = 239 | 09-11 | 3437 − 3134 = 303 | 0.7888 |

Sum = 4.5628; mean = **0.9126**. Sunday-grid check on the completed weeks: cases 572/586 = **0.976**; deaths 284/276 = **1.029**.

**Daily increments across the cohort window:**

| date | Δ cases | Δ deaths |
|---|---|---|
| 09-13 (Sun) | +58 | +35 |
| 09-14 (Mon) | +87 | +35 |
| 09-15 (Tue) | +59 | +32 |
| 09-16 (Wed) | +71 | +28 |
| 09-17 (Thu) | +66 | +34 |
| 09-18 (Fri) | +73 | +37 |

Cohort-week (09-14…09-18) totals: cases 87 + 59 + 71 + 66 + 73 = **356** ✓; deaths 35 + 32 + 28 + 34 + 37 = **166** ✓. Largest single-day steps in the cohort week: **+87** cases and **+37** deaths against 5-day means of 71.2 and 33.2 ⇒ peak/mean **1.22** and **1.11**. **No dump.**

**Publication cadence inside the cohort week 09-14 … 09-20.** Five of seven dates have a row, all clean on cases/deaths, and the SitRep numbering (§1.2) shows no report was skipped. **09-19 and 09-20 have no row and no indexed SitRep** (newest post = N°127, data 09-18). Usable cases 5/7 = 71%; usable deaths 5/7 = 71%; defect rate **0/5 = 0%**.

### 3.2 The dump regime is over — 40 dumpless days — but a *queue* is building instead

**Dump inventory (unchanged in composition).** Elevated joint case+death steps: 05-28/29, 06-29/30, 07-06, 07-22, 08-09 ⇒ gaps **32, 7, 16, 18** days; mean 18.25 d, max **32**.

⇒ **No reconciliation dump since 2026-08-09.** At the anchor 09-18, **40 days** have elapsed (Aug 9 → Aug 31 = 22, + 18 = 40), i.e. **125% of the maximum precedent**. Last run I raised the "the dump regime has ended, replaced by a distributed trickle" weight to ~70%; a second dumpless week takes it to **~80%**.

**But this week the trickle itself slowed, and the queue behind it grew.** That is the central new fact, and §3.3 quantifies it. Counterfactual for cases: had the booking rate held at last week's 81.71/day, the week would have booked 572. It booked ≈ **484** ⇒ a **deficit of 88 cases (−15.4%)**. For deaths: expected 284, realised ≈ 234 ⇒ **deficit 50 (−17.6%)**. Every previous run measured a catch-up *excess*; this is the first measured *deficit*, and it is present on both metrics in near-equal proportion (ratio deaths:cases = 17.6/15.4 = **1.14×**, i.e. balanced, not death-enriched).

### 3.3 Right-truncation / backlog depth at the anchor — the confirmation pipeline has slowed ~25%

**Isolation-stock weekly means.** The current week has only **3 of 7** isolation values (09-14, 09-15, 09-16; 09-17 and 09-18 are parser rows without the indicator, 09-19/09-20 do not exist). I therefore use the same **weekday-matched** correction as last run, applied twice.

- w/e 09-06 (7 d): (830 + 869 + 770 + 738 + 817 + 851 + 819) = 5694 / 7 = **813.43**
- w/e 09-13, available Mon–Thu + Sun (09-07…09-10, 09-13): 813 + 833 + 823 + 837 + 905 = 4211 / 5 = **842.20**
  - same five weekdays in w/e 09-06 (08-31, 09-01, 09-02, 09-03, 09-06): 830 + 869 + 770 + 738 + 819 = 4026 / 5 = **805.20**
  - scaling: 813.43 × (842.20 / 805.20) = 813.43 × 1.045951 = **850.8** ⇒ adopted w/e 09-13 mean **850.8**
- current week, Mon–Wed only (09-14…09-16): 938 + 930 + 905 = 2773 / 3 = **924.33**
  - same Mon–Wed in w/e 09-13 (09-07, 09-08, 09-09): 813 + 833 + 823 = 2469 / 3 = **823.00**
  - scaling: 850.8 × (924.33 / 823.00) = 850.8 × 1.123122 = **955.5** ⇒ adopted current-week mean **955.5** (raw 3-day mean 924.33 is the lower alternative; the §3.3 block moves ~3% between them)

Sequence: 813.43 → 850.8 (**+4.6%**) → 955.5 (**+12.3%**). **09-14's 938 is the highest isolation value anywhere in the series** (previous maximum 896 on 08-28).

**Clearance rate (case confirmations/day ÷ isolation stock) has collapsed:**
- w/e 09-06: 83.71 / 813.43 = **0.10292**/day
- w/e 09-13: 81.71 / 850.8 = **0.09604**/day (**−6.7%**)
- current: 69.14 / 955.5 = **0.07236**/day (**−24.7%**)

**Implied case residence time (stock ÷ confirmation throughput) has jumped 32.7%:**
813.43/83.71 = **9.717 d** (09-06) → 850.8/81.71 = **10.412 d** (09-13, **+7.2%**) → 955.5/69.14 = **13.819 d** (current, **+32.7%**). *(An upper bound on true residence, since discharges include discards; used only as a ratio.)*

**Death-side residence proxy moved with it, slightly harder:** 813.43/39.43 = **20.630 d** (09-06) → 850.8/40.57 = **20.971 d** (09-13, +1.65%) → 955.5/33.43 = **28.58 d** (current, **+36.3%**).

**The decisive test: is the inflow falling too?** inflow ≈ Δstock/day + outflow (confirmations + discards).
- w/e 09-13: (850.8 − 813.43)/7 = +5.34/day, plus confirmations 81.71 ⇒ ≈ **87.0/day + discards**
- current: (955.5 − 850.8)/7 = +14.96/day, plus confirmations 69.14 ⇒ ≈ **84.1/day + discards**
Ratio ignoring discards = 84.1/87.0 = **0.967**.

⇒ **Presentation of suspected cases is essentially flat (−3.3%) while confirmations fell 15.4% and the stock rose 12.3%.** That is the arithmetic signature of a **confirmation/lab bottleneck**, not of a true epidemic turn. It is the single most important inference in this file: this week's low bookings are mostly *postponed*, i.e. recoverable backfill, which is exactly the quantity this CSV reports.

**Outcome ascertainment held up.** `national_cumulative_recovered_cases` throughput: 1563 − 1383 = 180/7 = **25.71**/day (w/e 09-06) → 1726 − 1563 = 163/7 = **23.29**/day (09-13, **−9.4%**) → 1798 − 1726 = 72 over the 3 available days 09-14…09-16 = **24.00**/day (**+3.1%**). Recoveries did *not* fall with confirmations, consistent with the bottleneck sitting at confirmation rather than at case management.

**The queue evidence is darker still.** `national_suspected_cases_under_investigation` has no mirror value after **08-04 (13393)**, `national_cumulative_suspected_cases` likewise stops at **08-04 (270)** — now **45 days** stale at the anchor; `national_cumulative_suspected_deaths` has had **no value since 2026-07-11 (91)** — now **69 days** dark. Sixth consecutive run with all three frozen. I therefore cannot see the investigation queue directly and must infer backlog from the isolation stock alone — the main reason the intervals below are wider than last week's.

**Crude CFR is flat.**
- 09-06: 3226/6686 = **0.482501**
- 09-13: 3510/7258 = **0.483604** ⇒ ln(0.483604/0.482501)/7 = ln(1.0022859)/7 = **+0.0326%/day**
- 09-18: 3676/7614 = **0.482796** ⇒ ln(0.482796/0.483604)/5 = ln(0.9983289)/5 = **−0.0334%/day**
Sequence: +0.257 → +0.109 → −0.033 → +0.005 → +0.033 → **−0.033** %/day. Flat, oscillating.

**Incremental (booked) CFR — weekday correction matters here.**
- 09-06 → 09-13: 284/572 = 0.4965 vs cumulative 0.4836 ⇒ ratio **1.027**
- 09-13 → 09-18 raw 5-day: 166/356 = 0.4663 vs 0.4828 ⇒ ratio **0.966**
- 09-13 → 09-18 **weekday-corrected**: 234/484 = 0.4835 vs 0.4828 ⇒ ratio **1.001**
The raw 0.966 is almost entirely a weekday artefact (Sat+Sun carry 26.4% of a week's cases but 29.0% of its deaths). On the corrected basis, **bookings are balanced between metrics**, so the deficit is a whole-pipeline slowdown, not a metric-specific one.

**Pending-outcome reservoir** (cases − deaths − recovered, using the latest date with a recovered value): 6686 − 3226 − 1563 = **1897** (09-06, 28.37%) → 7258 − 3510 − 1726 = **2022** (09-13, 27.86%) → 7475 − 3605 − 1798 = **2072** (09-16, **27.72%**). Absolute rise 09-13 → 09-16 = +50 over 3 d = **+16.7/day** (prior week +17.86/day), with the *share* falling for a seventh consecutive week.

### 3.4 Resolving the trend — `r` settles at ~1.02, and the booked fall is a delay artefact

| Reading | Supporting evidence | Against |
|---|---|---|
| **True incidence has turned down** (r ≈ 0.90) | five matched trailing-7-day case ratios averaging **0.9195**, monotonically decaying within the week; deaths **0.9126**; Sunday-grid cases 0.976 | isolation stock at a series high and rising 12.3%; isolation inflow essentially flat (0.967); recoveries throughput up 3.1% |
| **True incidence flat, bookings postponed** (r ≈ 1.00–1.05) | inflow ratio **0.967**; residence +32.7% and clearance −24.7% mechanically depress bookings; the 88-case / 50-death deficit is exactly what a lengthening delay produces | the inflow proxy itself is built on confirmations plus an unobserved discard stream |

**The delay-lengthening artefact is back, and this time it is large.** In steady state with a *stable* delay distribution, bookings/day = F(∞)·I/day regardless of the delay's shape; a one-off lengthening of the mean lag by ΔE days removes approximately I·ΔE bookings from the transition period.
- *Deficit route:* at flat incidence the deficit of 88 cases at I ≈ 82/day implies **ΔE ≈ 88/82 = 1.07 d**.
- *Residence route:* with the prior's E[d]/R ratio 5.90/9.789 = **0.6027**, R going 10.412 → 13.819 implies E[d] going 6.28 → 8.33, i.e. **ΔE ≈ 2.06 d**, which at flat delay would have required incidence to *grow* 14% to produce the observed 484.
The truth lies between. Adopting the midpoint **ΔE ≈ 1.4 d** and solving 484 + 82×1.4 = 599 against 572 gives **r ≈ 1.047**; the deficit route at ΔE = 1.07 gives r = 1.000; the inflow proxy gives 0.967.

Averaging the three channels (1.047, 1.000, 0.967) gives **1.005**; I take **`r` = 1.02/week central** — a shade above the average, because the inflow proxy is a *lower* bound (it subtracts an unobserved discard stream that scales with confirmations, which fell) — with a 90% range **0.88–1.15**, wider than last week's 0.93–1.15 to carry the genuine possibility of a turn. This is a step down from the prior's 1.03 but **not** the 0.92 that raw bookings would suggest.

Daily factor g = 1.02^(1/7) = exp(0.0198026/7) = exp(0.00282894) = **1.0028329** (check: 1.0028329^7 = exp(0.0198026) = 1.02000 ✓).

### 3.5 Daily reporting curve F(d) for DRC cases, and its validation

Let F(d) = P(an occurrence is booked in a SitRep within d days). The scale is set by the measured case residence time, calibrated against the 08-25 run's median of 4.6 d at R = 9.836 d ⇒ m/R = **0.4677**.
- *Residence route:* current R = 13.819 ⇒ m = 0.4677 × 13.819 = **6.46 d**.
- *Deficit route:* E[d] rising by ΔE ≈ 1.07–1.4 d from 5.90 gives E[d] ≈ 6.97–7.30; with the prior's E[d]/m ratio 5.90/4.6 = 1.283 ⇒ m ≈ **5.4–5.7 d**.

I adopt **median 5.8 days** (prior 4.6 d, **+26%**), between the two routes and a touch below their midpoint of 5.9, because the current-week isolation mean rests on only 3 days and the residence proxy has now shown a **+6.0%** out-of-sample error (§7). Held from going slower by: an unbroken publication cadence (N°121 → N°127, six numbers over six days), 51 consecutive complete daily rows, a third consecutive defect-free cohort week, and zero row rewrites.

**Asymptote 0.962** (residual 0.038), down from 0.966. For the fall: 40 dumpless days of ageing unreleased material; a 24.7% collapse in clearance rate with the isolation stock at a series high; the suspect channels dark for a sixth run (45 / 69 days stale); the ancillary extraction gap now covering four of the last eight dates and **not** backfilled by the mirror's advance. Against a bigger fall: INSP never revises a published confirmed cumulative down, so all correction is forward addition; no republication event in eight weeks; the 09-13 row arrived complete on all four indicators.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .067 | .136 | .225 | .326 | .426 | .516 |

continuing .596 .665 .724 .773 .809 .838 .861 (d = 7…13); .878 .893 .904 .914 .921 .928 .933 (14…20); .937 .941 .944 .946 .949 .950 .951 (21…27); .952 .954 .955 .956 .956 .957 .958 (28…34); asymptote **0.962**.

Median: F(5) = .426, F(6) = .516 ⇒ 5 + (0.500 − 0.426)/(0.516 − 0.426) = 5 + 0.074/0.090 = **5.82 days** ✓
Mean lag conditional on ever being reported, E[d] = Σ_{d=0}^{34}(1 − F(d)/0.962) = 6.740125 (d = 0…13) + 0.377340 (14…20) + 0.120584 (21…27) + 0.047818 (28…34) = 7.285867, plus a ~0.03 tail ⇒ **7.32 days** (prior 5.90 d, **+24%** — consistent with the residence and deficit routes).

**Growth weights.** Cohort days 09-14 (i = 0) … 09-20 (i = 6), w_i = g^i with g = 1.0028329:
w = 1.000000, 1.002833, 1.005674, 1.008523, 1.011380, 1.014245, 1.017118; **Σw = 7.059773**.

**On-time fraction at the anchor — Branch A (no 09-19/09-20 values; ages 4,3,2,1,0, then F = 0 twice):**
.326(1.000000) + .225(1.002833) + .136(1.005674) + .067(1.008523) + .022(1.011380) + 0 + 0
= 0.326000 + 0.225638 + 0.136772 + 0.067571 + 0.022250 = **0.778231**; / 7.059773 = **0.110234**
⇒ `unreported_this_week` = 1 − 0.1102 = **0.8898**

**Branch B (a 09-19 figure exists in the authoritative channel that our snapshot missed; ages 5,4,3,2,1,0, then F = 0 on 09-20):**
.426(1.000000) + .326(1.002833) + .225(1.005674) + .136(1.008523) + .067(1.011380) + .022(1.014245) + 0
= 0.426000 + 0.326923 + 0.226277 + 0.137159 + 0.067762 + 0.022313 = **1.206434**; / 7.059773 = **0.170888** ⇒ **0.8291**

**Branch weights 0.90 A / 0.10 B — unchanged, and now upheld twice.** Last run's Branch A assumed no 09-13 value was available at the 09-15 anchor. The 09-13 row (7258 / 3510 / 1726 / 905, all four indicators, mirror channel) arrived *after* that anchor — Branch A was right for a **third** consecutive run. The unbroken SitRep numbering still proves INSP *produces* a report every day, but our pipeline's reach has been forecast_date − 2, −3, −3, **−4** across four runs on *both* channels independently, which is far better explained by a genuine availability lag at source than by a scraping failure. B = **0.10** is the residual probability that N°128 (09-19) was posted early and simply not indexed.

**`unreported_this_week` = 0.90 × 0.8898 + 0.10 × 0.8291 = 0.80079 + 0.08291 = 0.88370 ⇒ 0.884.**

*Decomposition of the change from last week's 0.769 (+0.115):*
- **anchor geometry** (6/7 → 5/7 observed days; anchor two days short of week end rather than one): re-running **last week's** curve (m = 4.6, asymptote .966) on this week's ages and weights gives branch A 0.855689, branch B 0.778083, blend **0.848** ⇒ **+0.079**. This is the larger half of the move and is purely mechanical.
- **curve slowdown** (median 4.6 → 5.8 d, asymptote .966 → .962): 0.848 → **0.884** ⇒ **+0.036**
- **branch weights**: unchanged ⇒ **0.000**
- **growth weights** (r 1.03 → 1.02): < 0.001, absorbed above
Net **+0.115**, the largest move of any run — and it decomposes 69% mechanical / 31% pipeline.

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4 — these do **not** depend on the anchor branch):
- **+1** (F = .861 .838 .809 .773 .724 .665 .596): 0.861000 + 0.840374 + 0.813590 + 0.779588 + 0.732239 + 0.674473 + 0.606202 = **5.307466**; /7.059773 = **0.751790** ⇒ still **0.2482**
- **+2** (.933 .928 .921 .914 .904 .893 .878): 0.933000 + 0.930629 + 0.926226 + 0.921790 + 0.914288 + 0.905721 + 0.893030 = **6.424684**; /7.059773 = **0.910042** ⇒ still **0.0900**
- **+3** (.951 .950 .949 .946 .944 .941 .937): 0.951000 + 0.952691 + 0.954385 + 0.954063 + 0.954743 + 0.954405 + 0.953040 = **6.674327**; /7.059773 = **0.945400** ⇒ still **0.0546**
- **+4** (.958 .957 .956 .956 .955 .954 .952): 0.958000 + 0.959711 + 0.961424 + 0.964148 + 0.965868 + 0.967590 + 0.968296 = **6.745037**; /7.059773 = **0.955418** ⇒ still **0.0446**

Pure-curve increments on the branch-A basis (h0 = 0.889766): +1 = 0.641556, +2 = 0.158252, +3 = 0.035358, +4 = 0.010018, residual 0.044582 (sum 0.845184 + 0.044582 = 0.889766 ✓). Branch-blending (the +k cumulatives are anchor-independent, so only the +1 increment changes): +1 = 0.90 × 0.641556 + 0.10 × (0.829112 − 0.248210) = 0.577400 + 0.058090 = **0.635490**; blended sum 0.635490 + 0.158252 + 0.035358 + 0.010018 = 0.839118, + 0.044582 = **0.883700** ✓.

**Validation — decompose the observed 356 / 484.**
With a growing epidemic and a *stable* curve, booked(W) ≈ F(∞) · I(W) · g^(−E[d]); g^(−7.32) = exp(−7.32 × 0.00282894) = exp(−0.020708) = **0.979505**, so booked = 0.962 × 0.979505 = **0.942284 × I(W)**.
- *Naive direct route:* booked ≈ 484 ⇒ I(W) ≈ 484/0.942284 = **514**. But this route assumes the delay distribution was stable through the week, which §3.3 shows it was not; it therefore reads the transition deficit as a fall in incidence and is **biased low**.
- *Transition-corrected direct route:* adding back the 88-case deficit, (484 + 88)/0.942284 = **607**.
- *Propagated route:* the completed previous week booked 572; at last week's factor 0.942231 that is a true cohort of **607** for w/e 09-13; propagating by r = 1.02 gives 607 × 1.02 = **619** for w/e 09-20.
The two unbiased routes differ by **2.0%** (607 vs 619). I adopt **≈ 610 true cases** in 09-14…09-20 (roughly 510–700 across r ∈ [0.88, 1.15], ΔE ∈ [1.0, 2.1] and curve variation).
*Trickle check:* on-time-in-report from the current cohort = (1 − 0.884) × 610 = 0.116 × 610 = **71** cases, so of the ≈ **484** booked in 09-14…09-20, ≈ **413 (85.3%) were late reports for earlier cohorts** = **59.0/day** of trickle backfill. Recomputing the same statistic for the now-completed week w/e 09-13 (booked 572, true 607, prior h0 0.769 ⇒ on-time 140) gives 432/7 = **61.7/day**. Sequence: 61.3 → 63.4 → 57.7 → 63.9 → 61.7 → **59.0**/day, ratio 0.956. Coherent: the backfill stream shrank about 4%, far less than the 15% fall in total bookings, which is exactly what a slowed pipeline with flat inflow produces — the *on-time* component collapses while the catch-up stream merely eases.
*Scoring last week's cohort estimate:* the 09-15 run put the true w/e 09-13 cohort at **639**; the completed-week re-estimate is **607** (**−5.0%**), versus errors of +2.8% (09-08 run) and +22% (09-01 run). The overshoot came entirely from scaling a 6-day partial by a flat 7/6 on a week whose 7th day was a Sunday.

### 3.6 From F to the reported quantities — DRC cases

Scale the blended curve increments to the adopted residual (**0.040**): Σ late = 0.884 − 0.040 = 0.844; scaling factor 0.844/0.839118 = 1.005819 ⇒ +1 = 0.639188, +2 = 0.159173, +3 = 0.035564, +4 = 0.010076. Then two adjustments, each with its cited evidence:

1. **Shave the +1 arrival** from 0.639 to **0.594** (−0.045, a bigger shave than last week's −0.020). *For the shave:* the confirmation pipeline demonstrably slowed (clearance −24.7%, residence +32.7%); the isolation stock is at a series high (938 on 09-14) with **40 dumpless days** of material behind it; our pipeline's own reach widened from 3 to 4 days, so even the mechanical part of the catch-up now has a day less to land in; curve-based +1 has over-predicted in every prior run. *Against a bigger shave:* the publication cadence is unbroken (six SitRep numbers over six days) so the 09-19/09-20 reports are almost certainly produced and very likely in hand inside +1; the mirror advanced six days (09-10 → 09-16) in the seven days between runs and the parser added two more; recoveries throughput did **not** fall, so case management is not the bottleneck; the trickle rate eased only 4%.
2. **Load the freed mass onto +2/+3/+4** (+2 0.159 → **0.185**, +3 0.036 → **0.049**, +4 0.010 → **0.016**; added 0.026 + 0.013 + 0.006 = 0.045, exactly offsetting the shave), and set the **residual to 0.040** (curve 0.0446; prior adopted 0.035). *Above last week:* the clearance collapse, the record isolation stock, 40 dumpless days past every precedent, the suspect channels 45/69 days dark for a sixth run, and the fact that the mirror's advance did **not** repair the 09-11/09-12 ancillary gaps. *Not higher:* third consecutive defect-free cohort week on cases/deaths, 51 consecutive clean rows, unbroken SitRep numbering, eight weeks with no republication event, zero row rewrites, pending-outcome share falling for a seventh week.

| quantity | +1 (09-27) | +2 (10-04) | +3 (10-11) | +4 (10-18) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.594** | **0.185** | **0.049** | **0.016** |
| `still_unreported_fraction` (cumulative) | **0.290** | **0.105** | **0.056** | **0.040** |

Coherence: 0.594 + 0.185 + 0.049 + 0.016 = 0.844; 0.844 + 0.040 = **0.884** = `unreported_this_week` ✓. Cumulative: 0.884 − 0.594 = 0.290; − 0.185 = 0.105; − 0.049 = 0.056; − 0.016 = 0.040 ✓ (non-increasing ✓).

**Intervals on the headline** come from re-running the §3.5 growth-weighted anchor arithmetic on faster/slower curves in **both** branches and blending 90/10. Curves are generated by compressing/stretching the adopted F(d) in time at fixed asymptote 0.962:
- **median 3.4 d** (F(0…5) = .022 .1157 .2666 .4366 .5819 .6962): A = 1.426786 ⇒ 0.202101 ⇒ 0.7979; B = 2.127028 ⇒ 0.301289 ⇒ 0.6987; blend **0.788**
- **median 3.8 d** (.022 .1033 .2303 .3839 .5244 .6396): A = 1.267425 ⇒ 0.179528 ⇒ 0.8205; B = 1.910616 ⇒ 0.270635 ⇒ 0.7294; blend **0.811**
- **median 4.7 d** (.022 .0832 .1777 .2959 .4196 .5296): A = 1.001155 ⇒ 0.141812 ⇒ 0.8582; B = 1.533611 ⇒ 0.217233 ⇒ 0.7828; blend **0.851**
- **median 7.2 d** (.022 .0583 .1092 .1731 .2474 .3288): A = 0.611796 ⇒ 0.086660 ⇒ 0.9133; B = 0.942309 ⇒ 0.133475 ⇒ 0.8665; blend **0.909**
- **median 9.5 d** (.022 .0495 .0823 .1244 .1754 .2303): A = 0.454941 ⇒ 0.064442 ⇒ 0.9356; B = 0.686550 ⇒ 0.097248 ⇒ 0.9028; blend **0.932**
- **median 11.0 d** (.022 .0457 .0708 .1072 .1457 .1926): A = 0.392696 ⇒ 0.055624 ⇒ 0.9444; B = 0.586447 ⇒ 0.083068 ⇒ 0.9169; blend **0.942**
Interpolating for a 5.0 d / 6.8 d quartile range: 0.851 + (0.3/1.1)(0.884 − 0.851) = **0.860** and 0.884 + (1.0/1.4)(0.909 − 0.884) = **0.902**.

⇒ 90% **[0.788, 0.942]**, 50% **[0.860, 0.902]**. The quartile range on the delay median (5.0–6.8 d) is *wider in absolute days* than last week's (4.0–5.4 d) because the residence proxy now rests on three isolation values rather than four, because it mis-estimated last week by 6.0% rather than 0.45%, and because the split of the booked deficit between "delay lengthened" and "incidence fell" is genuinely unresolved (§3.4). The band in *fraction* terms is narrower than last week's because a deeper truncation compresses the achievable range — when only 5 of 7 days are observed and the oldest is 4 days old, even a fast curve cannot deliver much on time.

**Note on revision behaviour.** With the 08-05 row excluded, cases, deaths and recovered are **monotone non-decreasing over every used row**. INSP does not revise a published confirmed cumulative down, so all correction arrives as forward additions — which is why the whole backfill is modelled as late arrivals. **For the second consecutive run, not one previously published row was rewritten.** The standing qualification remains: the *mirror* can be corrected downward when reconciled to the authority (08-25 deaths 2755 → **2744**), an 11-death move (0.30% of cumulative) that keeps the death intervals from narrowing.

### 3.7 DRC deaths

Same construction with a slower curve F_d.
- *Residence route:* calibrating on the 08-25 run's death median 6.7 d at R_d = 18.34 (m/R = 0.3653), the current R_d = 28.58 gives 0.3653 × 28.58 = **10.44 d**; scaling last week's adopted 7.2 d by 28.58/20.971 gives **9.81 d**.
- *Deficit route:* at r = 1.02, expected deaths bookings at unchanged delay ≈ 284 × 1.02 = 290 against ≈ 234 observed ⇒ deficit ≈ 56 at I_d ≈ 41/day ⇒ ΔE_d ≈ **1.37 d** on E_d = 8.69 ⇒ E_d ≈ 10.06, ratio 1.158 ⇒ m_d = 7.2 × 1.158 = **8.34 d**.

I adopt **median 8.9 days** ⇒ **case–death curve gap 8.9 − 5.8 = 3.1 d**, **widened** from last week's 2.6 d. Evidence for the widening, and its limits:
1. **The death-side residence proxy rose 36.3%** against cases' 32.7% (28.58/20.971 = 1.363 vs 13.819/10.412 = 1.327) — the death channel slowed slightly harder.
2. **The booked deficit is proportionally larger on deaths** (−17.6% vs −15.4%), ratio **1.14×**.
3. **The suspected-deaths channel is now 69 days dark** and **2072** confirmed cases carried no recorded outcome at 09-16, so retrospective death attribution has the deeper unobserved queue.
4. *Limiting the widening:* the weekday-corrected incremental CFR ratio is **1.001** — bookings are balanced, not case-enriched — and the death weekday profile is nearly flat (0.93–1.08) versus cases' (0.84–1.11), so last run's "deaths load late in the week" inference is **withdrawn** as a weekday artefact of a single week.

Asymptote **0.930** (was 0.934): lowered marginally on the 69-day-dark suspected-deaths channel and the 40-day backlog; held up by a defect-free deaths column across all five cohort days and 51 consecutive complete rows.

F_d: .021 .051 .088 .134 .190 .254 .319 (d = 0…6); .383 .445 .504 .558 .605 .649 .687 (7…13); .721 .750 .777 .797 .814 .828 .841 (14…20); .852 .861 .869 .876 .882 .887 .891 (21…27); .896 .900 .903 .906 .909 .910 .912 (28…34); asymptote **0.930**.
Median = 8 + (0.500 − 0.445)/(0.504 − 0.445) = 8 + 0.055/0.059 = **8.93 d** ✓; E_d[d] ≈ 8.69 × (8.93/7.19) ≈ **10.8 days** (prior 8.69 d, **+24%**, the same proportional slowdown as cases).

**Branch D-A — no 09-19/09-20 deaths values** (ages 4,3,2,1,0, then F = 0 twice):
.190(1.000000) + .134(1.002833) + .088(1.005674) + .051(1.008523) + .021(1.011380)
= 0.190000 + 0.134380 + 0.088499 + 0.051435 + 0.021239 = **0.485553**; /7.059773 = **0.068784** ⇒ **0.9312**

**Branch D-B — a 09-19 SitRep exists that we did not index** (ages 5,4,3,2,1,0, then F = 0):
.254(1.000000) + .190(1.002833) + .134(1.005674) + .088(1.008523) + .051(1.011380) + .021(1.014245)
= 0.254000 + 0.190538 + 0.134760 + 0.088750 + 0.051580 + 0.021299 = **0.740927**; /7.059773 = **0.104950** ⇒ **0.8951**

Weights **0.90 D-A / 0.10 D-B** — same as cases, for the same reason (§3.5): the missing days are missing from *both* channels.

**`unreported_this_week` = 0.90 × 0.9312 + 0.10 × 0.8951 = 0.83809 + 0.08951 = 0.92760 ⇒ 0.928.**

Cumulatives (anchor-independent):
- **+1** (F_d = .687 .649 .605 .558 .504 .445 .383): 0.687000 + 0.650839 + 0.608433 + 0.562756 + 0.509735 + 0.451339 + 0.389556 = **3.859658**; /7.059773 = **0.546710** ⇒ still **0.4533**
- **+2** (.841 .828 .814 .797 .777 .750 .721): 0.841000 + 0.830346 + 0.818619 + 0.803793 + 0.785842 + 0.760684 + 0.733342 = **5.573626**; /7.059773 = **0.789490** ⇒ still **0.2105**
- **+3** (.891 .887 .882 .876 .869 .861 .852): 0.891000 + 0.889513 + 0.887004 + 0.883466 + 0.878889 + 0.873265 + 0.866585 = **6.169722**; /7.059773 = **0.874026** ⇒ still **0.1260**
- **+4** (.912 .910 .909 .906 .903 .900 .896): 0.912000 + 0.912578 + 0.914158 + 0.913722 + 0.913276 + 0.912821 + 0.911338 = **6.389893**; /7.059773 = **0.905113** ⇒ still **0.0949**

Pure-curve increments on the D-A basis (h0 = 0.931216): +1 = 0.477926, +2 = 0.242780, +3 = 0.084536, +4 = 0.031087, residual 0.094887 (sum 0.836329 + 0.094887 = 0.931216 ✓). Branch-blended +1 = 0.90 × 0.477926 + 0.10 × (0.895050 − 0.453290) = 0.430133 + 0.044176 = **0.474309**; blended total 0.832712 + 0.094887 = **0.927599** ✓.

**Residual.** The curve implies 0.0949, a ratio of 0.0949/0.0446 = **2.13×** the cases residual — above anything measured. I set the deaths residual to **0.074**, a ratio of **1.85×** the adopted cases residual (0.040): above last week's 1.77× (justified by the suspected-deaths channel now **69 days** dark, 2072 pending outcomes, the deaths-side source discrepancy on 08-25, and the slightly harder death-channel slowdown) but far below the raw curve implication of 2.13×, because the weekday-corrected incremental CFR of 1.001 shows the two channels are degrading together rather than the death channel decoupling.

Rescale the blended increments to Σ late = 0.928 − 0.074 = 0.854 (factor 0.854/0.832712 = 1.025565): +1 = 0.486433, +2 = 0.248987, +3 = 0.086697, +4 = 0.031882. Then shave +1 by **0.034** (7.0% of the +1 mass, the *same relative* shave as cases — last week's slightly smaller death shave rested on the "death attribution arriving now" reading, which the weekday correction has withdrawn) and load +2/+3/+4 by 0.019 / 0.010 / 0.005.

| quantity | +1 (09-27) | +2 (10-04) | +3 (10-11) | +4 (10-18) |
|---|---|---|---|---|
| `late_report_fraction` | **0.452** | **0.268** | **0.097** | **0.037** |
| `still_unreported_fraction` | **0.476** | **0.208** | **0.111** | **0.074** |

Coherence: 0.452 + 0.268 + 0.097 + 0.037 = 0.854; + 0.074 = **0.928** ✓; cumulative 0.928 − 0.452 = 0.476 → 0.208 → 0.111 → 0.074 ✓.

Headline interval, from the same branch-blended arithmetic on death curves of median 5.2 / 5.8 / 7.2 / 11.0 / 14.0 days (time-compressions of F_d at fixed asymptote 0.930):
- **m = 5.2 d** (.021 .0775 .1583 .2639 .3746 .4796): D-A = 0.897936 ⇒ 0.127191 ⇒ 0.8728; D-B = 1.380090 ⇒ 0.195487 ⇒ 0.8045; blend **0.866**
- **m = 5.8 d** (.021 .0710 .1384 .2296 .3292 .4263): D-A = 0.791450 ⇒ 0.112107 ⇒ 0.8879; D-B = 1.219983 ⇒ 0.172807 ⇒ 0.8272; blend **0.882**
- **m = 7.2 d** (.021 .0599 .1101 .1744 .2515 .3319): D-A = 0.618748 ⇒ 0.087645 ⇒ 0.9124; D-B = 0.952391 ⇒ 0.134904 ⇒ 0.8651; blend **0.908**
- **m = 11.0 d** (.021 .0454 .0741 .1080 .1479 .1938): D-A = 0.397652 ⇒ 0.056327 ⇒ 0.9437; D-B = 0.592558 ⇒ 0.083934 ⇒ 0.9161; blend **0.941**
- **m = 14.0 d** (.021 .0401 .0612 .0848 .1134 .1446): D-A = 0.321678 ⇒ 0.045565 ⇒ 0.9544; D-B = 0.467190 ⇒ 0.066177 ⇒ 0.9338; blend **0.952**
Interpolating the 50% band at m ≈ 7.8 d and 10.3 d: 0.908 + (0.6/1.7)(0.928 − 0.908) = **0.915**; 0.928 + (1.4/2.1)(0.941 − 0.928) = **0.937**.
⇒ 90% **[0.866, 0.952]**, 50% **[0.915, 0.937]**.

Deaths sit **0.044 above cases** at horizon 0 (0.928 vs 0.884) — much narrower than last week's 0.092, and **not** because the curves converged (the gap widened, 2.6 → 3.1 d) but because deeper truncation compresses the difference: at ages 0–4 both curves are in their low, flat region (F(4) = .326 vs F_d(4) = .190; F(0) = .022 vs .021), so the same curve gap buys less separation. Coverage remains symmetric (5/7 on both metrics), so the whole cases-deaths gap is still delay-shape.

---

## 4. Uganda — truncation and delay-shape evidence

**Nothing new arrived this week except the freeze getting longer, and that is itself the evidence.** `dashboard_as_of_date` is still **2026-07-28**; `dashboard_updated_relative` moved 49 → "**Updated 56 days ago**", and 07-28 + 56 = **2026-09-22** = forecast_date exactly, so this run's scrape *did* execute today and found the headline as-of date unchanged. `numerical_data_uganda_cases.csv` still ends 07-28 with **66 rows**; the snapshot CSV still has exactly two rows with `total_persons_tested` 2482 (07-21) / 3525 (07-28) — **the one measured revision has now gone 28 days without a successor**, i.e. exactly the length of the single measured revision lag itself. The freeze is **56 days** long, against a series that had essentially no gaps from 2026-06-11 to 2026-07-28 (66 rows over the 75 days 05-15 → 07-28 ⇒ only 9 missing days).

**This scores last week's Uganda profile as a fourth consecutive miss in the same direction.** The 09-15 run put `late_report_+1` at **0.360**, i.e. it assigned 36% of the missing cohort to a refresh landing in 09-14…09-20. No refresh landed. The 09-08 run's 0.430, the 09-01 run's 0.520 and the 08-25 run's 0.640 likewise did not land. Four consecutive misses, against exactly **one** measured revision lag of **28 days**, say the dashboard refreshes on a multi-week, irregular cadence — or has stopped. I flatten and delay the profile again, moving mass out of +1 for a fourth time (0.640 → 0.520 → 0.430 → 0.360 → **0.300**) and pushing the peak decisively into **+2**.

**Hard structural floor from day-coverage.** Anchor 07-28 (day 209) vs cohort week 09-14 (day 257) → 09-20 (day 263): **all seven cohort days lie after the anchor**, by **48 to 54 days** (last week 41–47). So **0/7 are observable** and the literal value of `unreported_this_week` is **1.000**. Because the brief requires avoiding the 1.00 extreme — and because a dashboard refresh could still deliver the whole cohort week at once — I adopt **0.992** for cases, 90% **[0.952, 0.998]**, 50% **[0.981, 0.996]**, a small increase on last week's 0.991 to reflect the wider gap. **Read this as "essentially all of it, by construction", not as a fitted estimate.**

**Ascertainment itself is strong, which is why the backfill would be near-complete and the residual small** (all as-of the 07-21/07-28 panel): `total_persons_tested` **3525** for 20 cases = **176.25 tests per confirmed case**; `alerts_verified` 594 / `total_alerts` 604 = **98.34%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%**; `travellers_screened` 5465 ⇒ active point-of-entry detection, consistent with 15 of 20 cases caught as importations. (`inbound` 2105 + `outbound` 1714 = 3819 ≠ 5465, so `travellers_screened` must include other categories; I use only the headline 5465.) The freeze is therefore an interruption in an otherwise reliable system, and nearly all of the 0.992 is *recoverable publication lag*.

**Reprofiling on 56 dumpless days plus the single measured 28-day revision lag** — the modal arrival now sits at **+2**, which is where a 28-day-cadence refresh measured from the last successful one (07-28 + 28 = 08-25, + 28 = 09-22 ≈ now, next window ≈ 10-04 = **+2**) would land:

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.992 | 0.300 | 0.320 | 0.200 | 0.122 | 0.692 | 0.372 | 0.172 | **0.050** |
| deaths | 0.994 | 0.285 | 0.320 | 0.205 | 0.122 | 0.709 | 0.389 | 0.184 | **0.062** |

(Last week: cases 0.360 / 0.330 / 0.175 / 0.081, residual 0.045; deaths 0.340 / 0.332 / 0.180 / 0.085, residual 0.056.)

Coherence: cases 0.300 + 0.320 + 0.200 + 0.122 = 0.942, + 0.050 = **0.992** ✓ (0.992 − 0.300 = 0.692 → 0.372 → 0.172 → 0.050 ✓). Deaths 0.285 + 0.320 + 0.205 + 0.122 = 0.932, + 0.062 = **0.994** ✓ (0.994 − 0.285 = 0.709 → 0.389 → 0.184 → 0.062 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution, and a death must be preceded by a case confirmation); the deaths:cases residual ratio 0.062/0.050 = **1.24×** is deliberately far smaller than DRC's 1.85× because Uganda's gap is publication lag, not investigative backlog. With `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline in Uganda at all**.

**Read the Uganda column with its caveat:** the headline 0.992 is almost entirely *recoverable publication lag* (residual at +4 only 0.050), the opposite composition to DRC's, where a lower headline (0.884) carries a smaller residual (0.040) built out of genuine investigative backlog, a slowed confirmation pipeline and a 4-day head lag.

---

## 5. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 09-14…09-20 ≈ **610** (§3.5; transition-corrected direct route 607, propagated route 619; ~510–700 across the stated ranges). Applying the adopted profile: ≈ 0.116 × 610 = **71** already captured in the week's own reports; **≈ 362** arriving as late reports in week +1 (by 09-27); ≈ **113** at +2; ≈ **30** at +3; ≈ **10** at +4; **≈ 24 still missing at +4**. (71 + 362 + 113 + 30 + 10 + 24 = 610 ✓)
Cross-check: 71 on-time out of the ≈ **484** booked in 09-14…09-20 leaves **413** of backfill for earlier cohorts = **59.0/day**, against 61.7/day on the completed prior week ✓ (§3.5).

**DRC deaths.** Booked in 09-14…09-18 = 3676 − 3510 = **166** over 5 days; weekday-corrected full week ≈ **234**. With F_d(∞) = 0.930 and E_d ≈ 10.8 d, g^(−10.8) = exp(−10.8 × 0.00282894) = exp(−0.030552) = 0.969910 ⇒ booked = 0.930 × 0.969910 = **0.902016 × I_d(W)** ⇒ naive direct route 234/0.902016 = **259** (biased low for the same transition reason as cases); transition-corrected (234 + 50)/0.902016 = **315**. Propagated route: the completed previous week booked 284 ⇒ true ≈ 284/0.900348 = 315, × r = 1.02 ⇒ **322**. The two unbiased routes agree to 2.2%; I adopt **≈ 318**. Then ≈ 0.072 × 318 = **23** captured at anchor; **≈ 144** at +1; ≈ **85** at +2; ≈ **31** at +3; ≈ **12** at +4; **≈ 24 still missing at +4**. (23 + 144 + 85 + 31 + 12 + 24 = 319 ≈ 318 ✓)
Internal check: implied true death:case ratio 318/610 = **0.521**, against the weekday-corrected incremental 234/484 = 0.484, the cumulative 0.483, and the two dumps' 0.672 / 0.564. It sits above the cumulative, as it must when the death curve is slower than the case curve, and the run-to-run sequence is 0.585 → 0.527 → 0.504 → 0.499 → **0.521** — the first uptick, tracking the widened curve gap.

**Uganda.** `new_confirmed_cases` = 0 on all 37 days 06-22 → 07-28, last case 06-21 (**91 days** before the cohort week end 09-20 = exactly 13 weeks), all 20 cases resolved, 0 admissions, 0 active contacts, 176.25 tests per confirmed case ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements — useful for interpreting any single case that does appear — not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **The split of this week's 15–18% booking deficit between "delay lengthened" and "incidence fell" is the dominant uncertainty, and it is not resolvable from this repo.** The isolation inflow proxy (0.967, flat) and the 12.3% stock rise argue strongly for a confirmation bottleneck; the five matched trailing-7-day ratios (0.9195, monotonically decaying) would, read alone, say the epidemic has turned. I resolved it ~80/20 toward the bottleneck. If it is really a turn, the delay median is nearer 4.8 d than 5.8 d, the headline nearer **0.848**, and the cohort nearer 520 than 610.
2. **The delay scale rests on a stock/throughput proxy, not on an observed onset→report lag,** and the proxy's basis has thinned to **three** isolation values. There is still no line list, no onset-date epidemic curve and no lab-turnaround field anywhere in `data/processed/`. Worse, the proxy **failed its second out-of-sample test**: last run predicted R = 9.789 for w/e 09-13 and the completed week reads **10.412** (**−6.0%**), after a +0.45% hit the run before. Using the raw 3-day isolation mean (924.33) instead of the weekday-matched 955.5 would give R = 13.37 d and a median of ~5.6 d.
3. **The anchor geometry did two-thirds of the work this week.** Of the +0.115 move in the cases headline, **+0.079** is purely the loss of one observed cohort day (pipeline reach 3 → 4 days) and only +0.036 is the pipeline slowdown. If next week's reach returns to 3 days, most of this week's rise unwinds mechanically without anything real having changed.
4. **Branch weighting remains the biggest discretionary choice.** Branch A has now been upheld three runs running (the 09-06, and now the 09-13, values each arrived *after* the anchor that lacked them), which is why B stays at 0.10. If instead reports are posted promptly and our pipeline simply lags, the cases headline should be nearer **0.829** and the deaths headline nearer **0.895** — a 0.055 / 0.033 shift.
5. **Forty dumpless days is forty days of material accumulating somewhere.** The dump regime call ("ended, replaced by a distributed trickle") is now at ~80%, but the isolation stock at a series high is precisely the fuel for a large reconciliation batch. If one lands in +2 or +3 the +2 (0.185 cases / 0.268 deaths) and +3 (0.049 / 0.097) values are too low and the +1 values too high.
6. **Last week's "deaths load late in the week" inference is withdrawn, which is a second warning about single-week partials.** It rested on one Sunday (09-06: 51 deaths at 1.36× the run-rate); the four-week weekday table shows deaths are nearly flat across days (0.93–1.08) while **cases** have the real weekday structure (Sunday 0.840). Any quantity computed on a partial week and compared to a 7-day history inherits a systematic bias — which is why §2.3 now uses weekday-matched scaling throughout rather than flat 7/k.
7. **The investigation-queue evidence has been dark for six weeks running.** `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` stop at 08-04 (13393 / 270) — **45 days** stale — while `national_cumulative_suspected_deaths` is **69 days** dark. The isolation stock is now the *only* visible queue, and it is measured on 3 of 7 days.
8. **The ancillary gaps are no longer transient.** Isolation and recovered are missing on 09-11, 09-12, 09-17 and 09-18, and the 09-11/09-12 gaps were **not** repaired when the mirror advanced from 09-10 to 09-16 — so they are gaps in the source, not in our snapshot. The parser also reproduced its junk `recovered: "7"` failure on 09-17, the identical error it made on 09-12.
9. **The two freshest DRC rows again come from the PDF parser alone.** 09-17 (N°126) and 09-18 (N°127) are `insp_gap_fallbacks` carrying only cases and deaths. The parser has been wrong at scale before (the 2026-05/06 `github_parser_conflicts` show parser values of 2, 4, 1000001 against mirror values in the hundreds). Cases 7541/7614 and deaths 3639/3676 are monotone and on-trend, so I accept them; but the anchor rests on a channel with a documented failure mode that fired again this very week.
10. **All seven mirror files again carry `downloaded_this_run: false` *and* `used_local_cache: false` while the four core indicators nevertheless advanced 09-10 → 09-16.** The flags do not track content freshness; I use only the `latest_date`/`latest_value` fields, which reconcile exactly with the combined CSV (7475 / 3605 / 1798 / 905 at 09-16).
11. **Uganda is quantitatively conditional and now has 56 days of nothing.** The anchor (07-28) precedes the whole cohort week by 48–54 days, so the literal headline is 1.000 and my 0.992 is a deliberate non-extreme encoding, not a fitted value. Its profile rests on exactly one measured revision (the 2482 → 3525 tests figure, visible 28 days late) plus four consecutive weeks of no refresh. If the next refresh confirms Uganda has passed its end-of-outbreak criterion (last case 06-21, **91 days** = 13 weeks before the cohort week end), the whole Uganda block becomes moot rather than wrong.
12. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed, verified by day-of-year arithmetic (§2.1) and cross-checked against the Uganda metadata's "Tuesday, 28 July 2026" plus 07-28 + 56 = 2026-09-22.
13. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — DRC cases **0.040** (90% 0.012–0.105), DRC deaths **0.074** (0.026–0.165), Uganda cases **0.050** (0.011–0.155), Uganda deaths **0.062** (0.015–0.170) — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment.

---

## 7. What changed from the prior (`reasoning/2026-09-15_future-underreporting.md`)

| quantity | prior (w/e 09-13) | now (w/e 09-20) | driver, with evidence |
|---|---|---|---|
| prior's **full-week case estimate ≈600** (from a 6-day 514) | estimate | **realised 572** | ✗ **−28 (−4.7%)**. The 7th day (Sunday) booked **58** against an 85.7/day rate (0.68×). Flat 7/6 scaling was wrong. |
| prior's **full-week death estimate ≈290** (from a 6-day 249) | estimate | **realised 284** | ✗ **−6.5 (−2.3%)**, same cause, smaller because deaths have a flatter weekday profile. |
| prior's **booking-date variants** (0.143 both metrics) | quoted | **realised 0.101 (cases), 0.123 (deaths)** | Both over-estimates. §2.3 now derives and applies a **four-week weekday factor table** instead of flat 7/k scaling. |
| prior's caveat **"deaths load late in the week"** | asserted from one Sunday | **withdrawn** | The four-week table shows deaths are nearly flat (0.93–1.08) while *cases* carry the weekday structure (Sun **0.840**). |
| prior's **Branch A** (no 09-13 value available at the 09-15 anchor), weight 0.90 | assumed | **upheld, third run running** | The 09-13 row (7258/3510/1726/905, mirror, all four indicators) arrived after that anchor. Branch weights kept at **0.90/0.10**. |
| prior's **case residence estimate 9.789 d** for w/e 09-13 | 6-day partial / 4-day isolation mean | **realised 10.412 d** | ✗ **−6.0%**, after +0.45% the run before. The proxy is usable but not reliable to better than ~5%. |
| prior's **death residence estimate 20.207 d** for w/e 09-13 | same construction | **realised 20.971 d** | ✗ **−3.6%** understated. |
| prior's **cohort estimate 639 cases / 319 deaths** for w/e 09-13 | estimate | **re-estimated 607 / 315** | ✗ **−5.0% / −1.3%**, entirely from the 7/6 Sunday bias. |
| prior's **dump-regime-ended call (~70%)** | probabilistic | **raised to ~80%** | A second dumpless week; **40 days** since 08-09, 125% of the 32-day maximum precedent; cohort-week peak/mean only 1.22 (cases) / 1.11 (deaths). |
| **new this week: a booked *deficit*, not an excess** | every prior run measured catch-up excess | **−88 cases (−15.4%), −50 deaths (−17.6%)** | Clearance rate **−24.7%**, residence **+32.7%**, isolation stock **+12.3%** to a series-high 938, while isolation **inflow was flat (0.967)** and recoveries throughput **+3.1%**. A confirmation bottleneck, not an epidemic turn. |
| **growth factor `r`** | 1.03/week (90% 0.93–1.15) | **1.02/week** (90% **0.88**–1.15) | Raw matched windows say 0.92, but ΔE ≈ 1.07–2.06 d of delay-lengthening accounts for most of the fall; three channels give 1.047 / 1.000 / 0.967. Band widened downward to carry the "real turn" possibility. |
| **case delay median** | 4.6 d | **5.8 d** (+26%) | Residence route 6.46 d, deficit route 5.4–5.7 d. E[d] 5.90 → **7.32 d**. |
| **death delay median** | 7.2 d | **8.9 d** (+24%) | Residence route 9.8–10.4 d, deficit route 8.34 d. E_d 8.69 → **~10.8 d**. |
| **case–death curve gap** | 2.6 d | **3.1 d** | Widened: death residence +36.3% vs cases +32.7%; death deficit −17.6% vs −15.4%; suspected-deaths channel 69 days dark. Limited by a weekday-corrected incremental CFR ratio of **1.001**. |
| **anchor coverage** | 6 of 7 days (head lag 3 d) | **5 of 7 days (head lag 4 d)** | Our reach slipped on **both** channels (mirror −5 → −6 d, parser −3 → −4 d). Worth **+0.079** of the cases headline on its own. |
| DRC cases `unreported_this_week` | 0.769 | **0.884** | **+0.115**, the largest move of any run: **+0.079** anchor geometry, **+0.036** curve slowdown, 0.000 branch weights. |
| DRC cases `late_report_+1` | 0.588 | **0.594** | Nearly unchanged in *level* but a much bigger shave (0.045 vs 0.020) off a much bigger curve value (0.639 vs 0.608), because the pipeline slowed and the head lag widened. |
| DRC cases `still_unreported_+4` | 0.035 | **0.040** | Up: clearance −24.7%, record isolation stock, 40 dumpless days, suspect channels 45/69 days dark, ancillary gaps now permanent in the source. Held down by 51 clean rows, unbroken cadence, zero rewrites, eight weeks with no republication. |
| DRC deaths `unreported_this_week` | 0.861 | **0.928** | +0.067, from the same geometry loss plus the slower death curve. |
| **deaths-minus-cases gap at h0** | 0.092 | **0.044** | Compressed *despite* a wider curve gap: at ages 0–4 both curves sit in their low flat region, so the same 3.1-day gap buys less separation than 2.6 days did at ages 0–5. |
| DRC deaths `still_unreported_+4` | 0.062 (1.77× cases) | **0.074 (1.85× cases)** | Ratio raised on the 69-day-dark suspected-deaths channel, 2072 pending outcomes and the harder death-side slowdown; still far below the raw curve implication of 2.13×. |
| DRC data-quality defect of the week | recovered + isolation lost on 09-11, 09-12 | **the 09-11/09-12 gaps were *not* backfilled when the mirror advanced to 09-16; 09-17/09-18 lost them too; parser repeated its junk `recovered: "7"` on 09-17** | Third consecutive clean cohort week on cases/deaths (0/5), but the ancillary damage is now confirmed to be in the **source**, not the snapshot. |
| **row rewrites** | zero | **zero** | Second consecutive run with no previously published row changed. |
| Uganda `late_report_+1` | 0.360 | **0.300** | **Scored as a fourth consecutive miss** — no refresh landed in 09-14…09-20 either. Freeze now **56 days** (07-28 + 56 = forecast_date exactly). The modal arrival moves to **+2** (0.320), where a 28-day-cadence refresh would land. |
| Uganda `unreported_this_week` | 0.991 / 0.993 | **0.992 / 0.994** | Structural: anchor 07-28 now precedes cohort days by **48–54 days** (was 41–47). Still 0/7 days covered, literal floor 1.000; these are the intentionally non-extreme encodings. |
| Uganda `still_unreported_+4` | 0.045 / 0.056 | **0.050 / 0.062** | Nudged up with the longer freeze and a fourth week without a successor revision; held small because ascertainment quality is well evidenced (176.25 tests/case, 98.34% alerts verified, 98.80% contacts closed). |
| Uganda snapshot | `total_persons_tested` 3525 (unchanged 3 weeks) | **still 3525, fourth week unchanged** | The one measured revision has now gone **28 days** without a successor — exactly one revision-lag with nothing to show. |

Newly confirmed rather than changed: INSP's never-revise-down behaviour on *published* confirmed cumulatives; `outdated_INSP_reports.csv` unchanged for an **eighth** week; the unbroken daily SitRep cadence (N°121 → N°127, six numbers over six days); and Branch A as the correct reading of our pipeline's reach, now upheld three runs in a row.

---

## 8. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓ (min 0.004, max 0.998)
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.594 + 0.185 + 0.049 + 0.016 = 0.844, + 0.040 = **0.884** ✓;
  DRC deaths 0.452 + 0.268 + 0.097 + 0.037 = 0.854, + 0.074 = **0.928** ✓;
  Uganda cases 0.300 + 0.320 + 0.200 + 0.122 = 0.942, + 0.050 = **0.992** ✓;
  Uganda deaths 0.285 + 0.320 + 0.205 + 0.122 = 0.932, + 0.062 = **0.994** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.290 ≥ 0.105 ≥ 0.056 ≥ 0.040 ✓; DRC deaths 0.476 ≥ 0.208 ≥ 0.111 ≥ 0.074 ✓; Uganda cases 0.692 ≥ 0.372 ≥ 0.172 ≥ 0.050 ✓; Uganda deaths 0.709 ≥ 0.389 ≥ 0.184 ≥ 0.062 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = **36 data rows** + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-09-20; +1…+4 → 2026-09-27 / 2026-10-04 / 2026-10-11 / **2026-10-18**, successive Sundays, each verified by day-of-year arithmetic (§2.1) ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-09-18 / 2026-07-28) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, `data/processed/outdated_INSP_reports.csv`, `forecasts/future_underreporting/2026-09-15.csv`, or `reasoning/2026-09-15_future-underreporting.md`. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence, weekday and clearance-rate arithmetic and validated against the in-repo decomposition of the current week's ≈484 bookings ✓
- Source reconciliation declared: on **2026-08-25** the authoritative INSP PDF (N°103) value **2744** is used for deaths in preference to the mirror's 2755 (`parser_preferred_override`); on **2026-08-08** the parser values 4294 / 1960 are used in preference to the mirror's 4209 / 1916. For **2026-09-14**, **2026-09-17** and **2026-09-18** the parser is the only (or fresher) channel and its cases/deaths are accepted as authoritative INSP SitRep values ✓
- Data-quality exclusions declared: the **2026-08-05** row (cases "1", deaths "850") is excluded as arithmetically impossible national cumulatives; the **2026-08-06** row's `national_cumulative_suspected_cases` = 22 is disregarded; the **2026-09-17** `insp_gap_fallback` value `national_cumulative_recovered_cases: "7"` is junk (recovered stood at 1798 on 09-16) and is disregarded, as the pipeline itself did — as was the identical **2026-09-12** value last run. None affects any figure above. **No slot corrections were required for any cohort-week cases or deaths value** ✓
- Calendar verified: forecast_date 2026-09-22 is a **Tuesday** (day 265), anchor 2026-09-18 a **Friday** (day 261), `current_week_ending` 2026-09-20 a **Sunday** (day 263); independently confirmed by the Uganda metadata's "Updated 56 days ago" against `dashboard_as_of_date` 2026-07-28 ✓
