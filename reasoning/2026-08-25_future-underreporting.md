# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-25 (Tuesday; from run context — no clock, no web, no code execution)
**Output CSV:** `forecasts/future_underreporting/2026-08-25.csv` (36 data rows + header; 18 per country). No prior file existed for this date, so **no `_v2` suffix**.
**Prior companion:** `reasoning/2026-08-18_future-underreporting.md` — used as a **prior to be updated, not copied**. §7 lists what the new week forced me to change, including **three figures of the prior that the new data revised away** (r = 1.10, the "cadence has recovered" reading, and the Uganda "identical in all 16 fields" statement).

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we now have, and how fast does it fill in?" It is **not** a four-week count forecast, and it is **not** the permanent undercount (`forecasts/underreporting/2026-08-25.csv`). The only bridge to permanent underreporting is `still_unreported_fraction` at **+4** — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-08-22** (92 dated rows; **7 new rows** since last week: 08-16…08-22); plus `national_cumulative_recovered_cases`, `national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths`, `national_suspected_cases_in_isolation`, `national_suspected_cases_under_investigation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date`: cases **2026-08-20 / 5375**, deaths **2026-08-20 / 2557**, recovered **2026-08-20 / 1167**, isolation **2026-08-20 / 737**; `national_cumulative_suspected_cases` **still 2026-08-04 / 270**; `national_suspected_cases_under_investigation` **still 2026-08-04 / 13393**; `national_cumulative_suspected_deaths` **still 2026-07-11 / 91**. **All seven mirror files are `downloaded_this_run: false` and `used_local_cache: false`** for a second consecutive run. `insp_fallback` = **2026-08-22**, SitRep **N°100** (`insp.cd/sitrep-n0100-mvebdb-22-08-2026/`, `100.pdf`), `grid_indicators_found` = only `[cases, recovered]` with values **"2642"** and **"1200"**. New `insp_gap_fallbacks` this week: **08-16** (N°94; 5021 / 1061), **08-18** (N°96; 5208 / 2476), **08-21** (N°99; 2606 / 5458), **08-22** (N°100; 2642 / 1200) — each with `national_cumulative_confirmed_deaths` in `missing_columns` and only two grid indicators found (§1.2) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **unchanged for a fourth consecutive week**; `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28 (37 days); last case **2026-06-21** (value 1, cumulative 20) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Still only two snapshots, 2026-07-21 and 2026-07-28 — but they are **no longer identical**: `total_persons_tested` is **2482 (07-21) vs 3525 (07-28)**. Last week's run recorded **2482 on both rows**. All 15 other fields still identical on both rows: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed_all_time 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, travellers_screened 5465, inbound 2105, outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_as_of_text` = "Tuesday, 28 July 2026", `dashboard_updated_relative` = "**Updated 28 days ago**" (21 → 28), `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` "20", `latest_total_persons_tested` "**3525**" (was "2482") |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged for a fourth week** — still exactly 3 superseded PDFs, newest `moved_at` 2026-07-28. **No republication/supersession event in four weeks** |
| `reasoning/2026-08-18_future-underreporting.md` | Prior. Its `r` = 1.10, its "publication cadence has recovered sharply" reading, its booking-date figure ≈0.15 and its Uganda "identical in all 16 fields" claim are all revisited below (§3.4, §3.1, §2.3, §4) |
| `reasoning/2026-08-11_future-underreporting.md` | Second-order prior; used only for the dump-spacing history that §3.2 re-derives |
| `forecasts/turning_points/2026-08-25.csv` | Same-run calendar cross-check only: it uses `horizon_date` = **2026-08-30 / 09-06 / 09-13 / 09-20** for +1…+4, identical to my Sunday grid ✓. Its `anchor_date` is 2026-08-20 (the mirror's `latest_date`); I use **08-22** because the 08-21/08-22 PDF-fallback rows are recoverable (§1.2) and I state the difference rather than hide it |

**Authority / reconciliation.** DRC = INSP (national MoH institute) — the authoritative source; no aggregator is used, so no cross-source date reconciliation was needed. Two channels coexist and had to be reconciled:

**§1.1 Mirror (through 08-20) vs INSP PDF fallback (08-16, 08-18, 08-21, 08-22).** The mirror's per-indicator series is the processed INSP product and is the more authoritative, but it stops at 08-20 and was not refreshed this run. The mirror supplies **08-17, 08-19, 08-20** (full sets, including `isolation`); the PDF fallbacks supply **08-16, 08-18, 08-21, 08-22** (two grid indicators each). I use the mirror where it exists and the fallback beyond/between it, and flag every fallback-only value.

**§1.2 The column-slot defect has spread and changed form — decisive to detect.** On all four fallback dates the scraper found exactly two numbers and labelled them `national_cumulative_confirmed_cases` and `national_cumulative_recovered_cases`. Read literally, cases would run 5375 (08-20) → **2606** (08-21) → **2642** (08-22) — a fall of 2769 in a cumulative — and recovered would run 1167 (08-20) → **5458** → 1200. Both are impossible. Monotonicity, bracketed by the clean mirror value at **08-20** (5375 / 2557 / 1167), forces this reconstruction:

| date | cases | deaths | recovered | isolation | source / correction |
|---|---|---|---|---|---|
| 08-15 | 4945 | 2325 | 1040 | 730 | mirror (clean) |
| 08-16 | 5021 | *unpublished* | 1061 | — | N°94: cases ✓, recovered ✓, **deaths absent** |
| 08-17 | 5105 | 2420 | 1091 | 782 | mirror (clean) |
| 08-18 | 5208 | **2476** | *unusable* | — | N°96: `recovered` slot = **deaths** (2476 ∈ (2420, 2516) ✓; cannot be recovered, which is 1091→1152) |
| 08-19 | 5290 | 2516 | 1152 | 837 | mirror (clean) |
| 08-20 | 5375 | 2557 | 1167 | 737 | mirror (clean, `latest_date`) |
| 08-21 | **5458** | **2606** | *unusable* | — | N°99: `cases` slot = **deaths** (2606 > 2557 ✓), `recovered` slot = **cases** (5458 > 5375 ✓) |
| 08-22 | *unpublished/unextracted* | **2642** | 1200 | — | N°100: `cases` slot = **deaths** (2642 > 2606 ✓), `recovered` slot = recovered (1200 > 1167 ✓); **no cases value recoverable** |

With these corrections every used series is **monotone non-decreasing**: cases 8 → 5458; deaths 4 → 2642; recovered 1 → 1200; and the corrected values interleave the clean mirror values exactly. The **2026-08-06 artifact row** (cases 5 / deaths 53 / recovered 3 / suspected 4 / isolation 2) **remains excluded** as arithmetically impossible national cumulatives, as in the three prior runs. Last week's 08-12/13/14 correction (deaths = 2184 / 2214 / 2272, the deaths-slot values 634/749/777 unusable) is retained and is now independently confirmed by the identical defect class recurring on 08-18/21/22.

**Consequence that dominates this week's headline:** the cohort week has **no usable confirmed-case value for 08-22**, so DRC cases lose an observable day relative to last week (§3.5).

Uganda = national MoH dashboard, single source. Countries and metrics kept strictly separate; no series merged. **Basis:** confirmed cases and confirmed deaths only; suspected counts are used *as pipeline evidence about delay*, never added to any count.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a Thursday, so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Month offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212.
- **2026-08-25** = 212 + 25 = day **237**; (237 − 1) mod 7 = 236 − 231 = 5 ⇒ Thursday + 5 = **Tuesday** ✓ (all four prior runs were Tuesdays).
- **2026-08-23** = day **235**; 234 − 231 = 3 ⇒ **Sunday** ✓ (valid week-ending).
- **2026-08-17** = day **229**; 228 − 224 = 4 ⇒ **Monday** ✓ (valid week-start).
- **2026-08-22** = day **234**; 233 − 231 = 2 ⇒ **Saturday** ✓.
- Independent check: Uganda metadata says "Tuesday, 28 July 2026" and `dashboard_updated_relative` = "Updated **28** days ago"; **07-28 + 28 = 2026-08-25** = forecast_date ⇒ the Uganda scrape **did** run today (§4) and the calendar is consistent ✓.
- Second independent check: `forecasts/turning_points/2026-08-25.csv` uses +1…+4 dates 08-30 / 09-06 / 09-13 / 09-20 — identical to mine ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (same as all four priors).

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-08-23** (epi week Mon 2026-08-17 → Sun 2026-08-23) — the most recent reporting week, just ended as of forecast_date 08-25, and the cohort whose completeness is assessed.
- **`anchor_date` = 2026-08-22 for DRC** (newest usable datum: deaths 2642 / recovered 1200, SitRep N°100) and **2026-07-28 for Uganda** (`dashboard_as_of_date`; the case series also still ends 07-28). Anchors are country-specific and carried per row: the two systems now differ by **25 days** in staleness, and that difference *is* part of the answer.
- **Anchor position is structurally the same as the last three runs but metric-asymmetric for the first time.** 08-22 falls **one day before** the week end 08-23, so 08-23 has zero observation for both metrics. But the 08-22 case value is unrecoverable (§1.2), so:
  - **deaths** cohort-day ages at anchor: 08-17 → 5, 08-18 → 4, 08-19 → 3, 08-20 → 2, 08-21 → 1, 08-22 → 0, **08-23 → unobservable (F = 0)** ⇒ **6 of 7** days observed.
  - **cases** ages: 08-17 → 4, 08-18 → 3, 08-19 → 2, 08-20 → 1, 08-21 → 0, **08-22 → unobservable**, **08-23 → unobservable** ⇒ **5 of 7** days observed.
  This is the first week in which **deaths are better observed than cases** — a reversal of every prior run, and it compresses the deaths-minus-cases gap at horizon 0 (§3.7).
- **Horizons.** +1 = **2026-08-30**, +2 = **2026-09-06**, +3 = **2026-09-13**, +4 = **2026-09-20** (successive Sundays: 08-23 + 7 = 08-30 ✓; 08-30 + 7 = 09-06 ✓ since August has 31 days; +7 = 09-13 ✓; +7 = 09-20 ✓). Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition, and the booking-date variant now scored

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 08-17 → 08-23, deaths that **occurred** in that window — not of cases whose lab confirmation happened to be *booked* in that week. That is what makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Scoring last week's booking-date figure (a genuine out-of-sample check).** Last week I quoted a booking-date variant ("by how much will the printed week increment be revised?") of **≈ 0.15, range 0.10–0.25**, from a 6-day partial of 564 with a no-dump expectation of 660 and a dump branch of 740. The completed week 08-10…08-16 now reads **5021 − 4381 = 640** cases. So the realised booking-date truncation was

**1 − 564/640 = 0.11875 ≈ 0.119** — inside my range, below the 0.15 central, because **no dump landed on 08-16** (increment +76 against a 91.4/day week mean). Deaths: 1 − 314/362 = **0.133**. Both are well-calibrated, and both vindicate weighting the no-dump branch. Contrast the week before, where the same figure came out at 0.297 because a +172 dump hit the seventh day.

**For the current week** the booking-date variant is harder because 08-22 *and* 08-23 are missing for cases: the 5-day partial is **437** (08-17…08-21) against a surrounding rate of ~87/day, so the no-dump expectation for the full week is 437 + 2 × 87 = **611** ⇒ 1 − 437/611 = **0.285**, and a dump-in-08-22/23 branch gives 437 + 2 × 87 + 90 = 701 ⇒ 1 − 437/701 = **0.377**. I therefore quote **≈ 0.30 (range 0.25–0.40)** as the booking-date variant. Anyone consuming this CSV as "revision of the printed increment" must use that figure, **not** the 0.821 headline. The epidemiologically meaningful backfill question is necessarily occurrence-based.

### 2.4 Countries included / excluded

- **DRC — included.** Large, ongoing transmission: 5458 confirmed cases (08-21) / 2642 confirmed deaths (08-22).
- **Uganda — included per run context, with the caveat now at its strongest and newly *evidenced*.** `local_cases` = 5 alongside `imported_cases` = 15 ⇒ documented in-country onward transmission, so this is **not** a single-imported / medevac-only situation and is not excludable on those grounds. But it is almost certainly over: `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days**; last case **2026-06-21**, which is **63 days** before the cohort week end 08-23 = **three full 21-day follow-up periods**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%** closed; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recoveries + 2 deaths = 20 = every case resolved. **New this week:** the 07-28 snapshot's `total_persons_tested` was revised **2482 → 3525** (+1043 tests, **+42.0%**) with the case count unchanged at 20 ⇒ **1043 additional tests, zero positives**; tests per confirmed case 124.1 → **176.3** (§4). **The expected true size of Uganda's current-week cohort is ≈ 0, so all Uganda fractions must be read as conditional on a case/death actually having occurred in 08-17 → 08-23.** Implied late counts ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no imported-case-only or medevac-only country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the ISO (Sunday-ending) grid — the prior's acceleration is overturned

Cumulative confirmed read off `DRC_numerical_data_daily.csv` at each Sunday, using the §1.2 corrections. 06-28 is absent → midpoint of 06-27 (1274 / 360) and 06-29 (1333 / 399): cases 1303.5 → **1304**, deaths 379.5 → **380**. **Deaths at 08-16 are unpublished** → midpoint of 08-15 (2325) and 08-17 (2420) = 2372.5 → **2373** (equivalently 47.5 deaths/day over that 2-day step). **08-23 is absent** for both metrics, so the current week is shown as a partial.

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
| 08-02 | 3802 | 540 | 1707 | 270 |
| 08-09 | 4381 | 579 | 2011 | 304 |
| **08-16** | **5021** | **640** | **2373 (interp)** | **362** |
| **08-23 (current)** | **5458 @ 08-21** | **437 over 5 d** | **2642 @ 08-22** | **269 over 6 d** |

**Booked rates per day** (the only fair comparison given the partial week):
- cases: w/e 08-02 = 540/7 = **77.1**; w/e 08-09 = 579/7 = **82.7**; w/e 08-16 = 640/7 = **91.4**; w/e 08-23 (5 d) = 437/5 = **87.4**.
- deaths: w/e 08-02 = **38.6**; w/e 08-09 = **43.4**; w/e 08-16 = 362/7 = **51.7**; w/e 08-23 (6 d) = 269/6 = **44.8**.

**Matched-window checks (the discipline last week's error taught).**
- *First-5-days-of-week, like for like:* w/e 08-16 first five days 08-10…08-14 = 4843 − 4381 = 462/5 = **92.4/day**; w/e 08-23 first five days 08-17…08-21 = 437/5 = **87.4/day** ⇒ ratio **0.946**. Both weeks had all five of those days published, so this is clean.
- *Strict trailing 7-day windows on cases:* 08-10 (4449) → 08-17 (5105) = 656/7 = **93.7/day**; 08-14 (4843) → 08-21 (5458) = 615/7 = **87.9/day** ⇒ ratio **0.938**.
- *Strict trailing 7-day windows on deaths:* 08-11 (2128) → 08-18 (2476) = 348/7 = **49.7/day**; 08-15 (2325) → 08-22 (2642) = 317/7 = **45.3/day** ⇒ ratio **0.911**.

⇒ **The booked series has turned down by 5–6% (cases) and ~9% (deaths) week-over-week.** This **reverses last week's central reading** (r = 1.10, "+12% to +20% per week acceleration on every consistent windowing"). Last week's acceleration was real in the booked series — the completed w/e 08-16 at 640 confirms 91.4/day, above the 82.7 and 77.1 before it — but it did not continue.

**Publication cadence — the prior's "recovered sharply" reading also does not hold.** Usable published values inside the cohort week 08-17…08-23:
- **cases**: 08-17 ✓, 08-18 ✓, 08-19 ✓, 08-20 ✓, 08-21 ✓, 08-22 ✗ (slot defect, §1.2), 08-23 ✗ (no row) ⇒ **5 of 7 = 71%** (last week 6/7 = 86%).
- **deaths**: 08-17 ✓, 08-18 ✓ (corrected), 08-19 ✓, 08-20 ✓, 08-21 ✓ (corrected), 08-22 ✓ (corrected), 08-23 ✗ ⇒ **6 of 7 = 86%**.
- **Extraction-defect rate is rising:** 4 of the 7 rows 08-16…08-22 are slot-shifted or missing a core column (08-16 no deaths; 08-18 no recovered; 08-21 no recovered; 08-22 no cases) ⇒ **57%**, against 3 of 6 = 50% last week and 0% before 08-12. Three consecutive weeks of a worsening extraction pipeline.
- **Blind tail for cases has doubled:** the last usable cohort-week case value is **08-21**, i.e. a **2-day** blind tail (08-22, 08-23), against **1 day** in each of the three prior runs.

### 3.2 No dump for 13 days — and what that implies for the +1/+2 split

Daily increments over the new window (§1.2 corrections applied; 08-16 deaths interpolated):

| date | Δ cases | Δ deaths |
|---|---|---|
| 08-15 | +102 | +53 |
| 08-16 | +76 | +48 (interp) |
| 08-17 | +84 | +47 |
| 08-18 | +103 | +56 |
| 08-19 | +82 | +40 |
| 08-20 | +85 | +41 |
| 08-21 | +83 | +49 |
| 08-22 | — | +36 |

Largest single-day case step since 08-09 is **+103** (08-18) against a 5-day mean of 87.4; largest death step **+56** against 44.8. Nothing remotely like the 07-22 (+369 / +236) or 08-09 (+172 / +95) batches. ⇒ **No reconciliation dump has occurred since 2026-08-09**; at the anchor 08-22, **13 days** have elapsed.

**Dump inventory (unchanged in composition, one more inter-dump interval now observed as ongoing).** Elevated joint case+death steps: 05-28/29, 06-29/30, 07-06, 07-22, 08-09 ⇒ gaps **32, 7, 16, 18** days; mean = 73/4 = **18.25 d**. From 08-09 the central due date is 08-09 + 18.25 ≈ **2026-08-27**, which falls inside horizon **+1** (Mon 08-24 → Sun 08-30).

**Conditioning on "no dump within 13 days"** — the observed gaps exceeding 13 days are {16, 18, 32}: median **18** ⇒ due **08-27** (in +1); mean **22** ⇒ due **08-31** (the Monday that opens +2). So the central mass of the next batch sits in **+1**, with a real right tail into +2 and +3. **This reverses last week's adjustment**, where only 6 days had elapsed and the due date sat in +2, so I moved mass from +1 to +2. This week mass moves back toward +1.

**Re-derivation of the two measured dumps (unchanged, fourth week of stability).**
- *07-22:* pre-dump 07-18…07-21 case mean = (77 + 79 + 50 + 63)/4 = **67.3**/day; the two following full weeks 77.1 and 82.7 ⇒ baseline **73** ⇒ excess ≈ 369 − 73 = **296 cases**. Deaths: 07-18…07-21 mean = 138/4 = **34.5**/day; following weeks 38.6, 43.4 ⇒ baseline **37** ⇒ excess ≈ 236 − 37 = **199 deaths**.
- *08-09:* pre-window 08-03…08-08 = 407/6 = **67.8**/day; post-window 08-10…08-15 = 564/6 = **94.0**/day; symmetric baseline **80.9** ⇒ excess ≈ 172 − 80.9 = **91 cases**. Deaths: pre 209/6 = 34.8, post 314/6 = 52.3, baseline **43.6** ⇒ excess ≈ 95 − 43.6 = **51 deaths**.

What the two dumps together measure, carried forward:
1. **Batch lethality.** 07-22: 199/296 = **0.672**; 08-09: 51/91 = **0.564**. Both above the cumulative CFR (0.455 then, **0.477** now) ⇒ backlog is persistently enriched in fatal / post-mortem-confirmed cases ⇒ **death backfill runs deeper than case backfill**.
2. **Relative depth at release.** 07-22: 296/2536 = **11.7%** of pre-dump cumulative cases and 199/1033 = **19.3%** of deaths (deaths **1.65×** as deep). 08-09: 91/4209 = **2.16%** of cases and 51/1916 = **2.68%** of deaths (deaths **1.24×** as deep). The most recent release was 5.4× shallower for cases.
3. **New this week:** **13 days with no release while the suspect stock grew 16.9%** (§3.3) means unreleased backlog is **accumulating**. That raises the *late-report* fractions (it will come out, most likely in +1/+2) more than it raises the permanent residual — but it argues against cutting the residual further.

### 3.3 Right-truncation / backlog depth at the anchor — every throughput indicator reversed

- **Suspect stock in isolation is rising.** Values: 717 (08-03), 674 (08-04), 595 (08-08), 704 (08-09), 716 (08-10), 570 (08-11), 730 (08-15), 782 (08-17), 837 (08-19), 737 (08-20). Week means: w/e 08-09 = (717+674+595+704)/4 = **672.5**; w/e 08-16 = (716+570+730)/3 = **672.0**; w/e 08-23 = (782+837+737)/3 = **785.3** ⇒ **+16.9%** on the previous week.
- **Clearance rate (confirmations/day ÷ isolation stock) has fallen.**
  - w/e 08-09: 82.7 / 672.5 = **0.1230**/day
  - w/e 08-16: 91.4 / 672.0 = **0.1360**/day
  - w/e 08-23: 87.4 / 785.3 = **0.1113**/day
  ⇒ **−18.2%** vs last week and **−9.5%** vs w/e 08-09. Last week this same measure was **+29.6%** and was my main argument for speeding the curve; it has now more than given that back.
- **Implied residence time (stock ÷ confirmation throughput) up 22%.** 672.0/91.4 = **7.35 d** → 785.3/87.4 = **8.98 d** ⇒ **+22.2%**. (An upper bound on true residence, since discharges also include discards; used only as a ratio.)
- **Outcome ascertainment has slowed.** `national_cumulative_recovered_cases`: 828 (08-08) → 1040 (08-15) = 212/7 d = **30.3/day**; 1040 (08-15) → 1200 (08-22) = 160/7 d = **22.9/day** ⇒ **−24.4%**. Both endpoint pairs are clean (mirror at 08-08 and 08-15; N°100 at 08-22), so the rate is valid even though 08-18 and 08-21 recovered are unusable.
- **Rising queue + falling throughput = a classification slowdown, not fewer suspects.** Crude inflow arithmetic: inflow ≈ Δstock/day + outflow. Week-mean stock rose 672.0 → 785.3 = +113 over 7 days = **+16.1/day**; outflow (confirmations) = 87.4/day ⇒ inflow ≈ **103.5/day + discards**, against ≈ 91.4/day + discards last week (stock flat) ⇒ inflow ratio ≈ **1.132** if discards are comparable. So **suspect inflow is up ~13% while confirmations are down ~5%** — the pipeline, not the epidemic, is the binding constraint on the booked series.
- **The queue evidence has gone darker still.** `national_suspected_cases_under_investigation` has no value after **08-05 (14673)**; the mirror's `latest_date` is **08-04 (13393)**. `national_cumulative_suspected_cases` likewise stops at **08-04 (270)**. Both are now **17–18 days stale** at the anchor (was 10–11). The investigation-backlog ratio that drove the 08-11 run's tail cannot be updated for a second week.
- **Death-reporting channel degraded further.** `national_cumulative_suspected_deaths` has had **no value since 2026-07-11 (91)** — now **42 days** dark (was 35, then 28) — and appears in `missing_columns` for SitReps **N°94, N°96, N°99, N°100**. Direct in-repo evidence that death accounting remains the weaker channel. Reinforced by the extraction defect hitting the deaths column on all four fallback dates.
- **Cohort maturation in the crude CFR — the climb has halved.** 2325/4945 = 0.470172 (08-15) → 2420/5105 = 0.474045 (08-17) → 2516/5290 = 0.475614 (08-19) → 2557/5375 = 0.475721 (08-20) → 2606/5458 = **0.477464** (08-21).
  - 08-15 → 08-21 (6 d): (0.477464/0.470172) = 1.015509; ln = 0.0153896; /6 = 0.00256493 ⇒ **+0.257%/day**.
  - Last week's equivalent (08-08 → 08-15) was **+0.463%/day**. ⇒ Retrospective death attribution has **decelerated by ~45%** — read as an administrative stall (the suspected-deaths field is 42 days dark and recovered throughput fell 24%), not as the death series having caught up.
- **Incremental (booked) CFR has eased.** w/e 08-09 = 304/579 = **0.525**; w/e 08-16 = 362/640 = **0.566**; matched 08-16→08-21 = (2606 − 2373)/437 = 233/437 = **0.533**. Still above the cumulative 0.477 (ratio **1.12**), so current bookings remain death-enriched, but less so.
- **Pending-outcome reservoir.** Confirmed cases with no recorded outcome = cases − deaths − recovered: 4945 − 2325 − 1040 = **1580** (08-15) → 5290 − 2516 − 1152 = **1622** (08-19) → 5375 − 2557 − 1167 = **1651** (08-20), i.e. **+71 in 5 days (+14.2/day**, vs +16.4/day last week); as a share of cases 31.9% → **30.7%** (still falling).

### 3.4 Resolving the trend (how much truncation to assign) — `r` back to ~flat

| Reading | Supporting evidence | Against |
|---|---|---|
| **Genuine turn-down** (r ≈ 0.90–0.96) | matched first-5-days 87.4 vs 92.4 = **0.946**; trailing 7-day windows **0.938** (cases) and **0.911** (deaths); recovered rate −24.4%; CFR climb halved to +0.257%/day; incremental CFR eased 0.566 → 0.533; pending-outcome share falling | all six of those are outputs of the *same* clerical pipeline, which independently slowed (clearance −18.2%) — so they co-move for administrative reasons |
| **Plateau-to-mild-growth masked by a pipeline slowdown** (r ≈ 1.02–1.13) | isolation stock **+16.9%**; implied suspect inflow **+13%**; clearance rate **−18.2%** and residence **+22.2%** ⇒ confirmations are supply-constrained; bookings fell only 5% while capacity per unit of queue fell 18%, i.e. output held up better than throughput | the stock series is only 3 points this week and swings ±100 day-to-day (837 → 737); the discard flow is unobserved, so the inflow arithmetic is a bound, not a measurement |

Booked evidence says **≈ 0.94**; queue/inflow evidence says **≈ 1.13**. Geometric mean √(0.94 × 1.13) = √1.0622 = **1.031**. I take **`r` = 1.02/week central**, 90% range **0.88–1.18**, shading a little below the geometric mean because the booked series is the direct measurement and the inflow figure is a bound. Daily factor g = 1.02^(1/7) = exp(0.0198026/7) = exp(0.00282894) = **1.0028329**. This **reverses last week's r = 1.10 (90% 0.95–1.28)**; the ranges overlap on 0.95–1.18.

### 3.5 Daily reporting curve F(d) for DRC cases, and its validation

Let F(d) = P(an occurrence is booked in a SitRep within d days). Last week's curve had median **3.8 d** and asymptote **0.968**, justified by clearance +29.6%, recovered +80% and a 0.0-day publication lag. **Every one of those three has reversed.** I slow the curve in proportion to the measured residence-time increase: 3.8 × 1.222 ≈ **4.6 days**, and lower the asymptote to **0.962** (residual 0.038 vs last week's 0.032) because 13 days have passed with no backlog release while the suspect stock grew 16.9%, the queue channel is 17–18 days stale, and the extraction-defect rate rose to 4/7.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .028 | .085 | .182 | .310 | .435 | .545 | .635 |

continuing .715 .775 .818 .850 .874 .893 .907 (d = 7…13); .918 .927 .934 .939 .943 .947 .950 (14…20); .952 .954 .956 .957 .958 .959 .960 (21…27); .960 .961 .961 .961 .962 .962 .962 (28…34).

Median: F(4) = .435, F(5) = .545 ⇒ 4 + (0.500 − 0.435)/(0.545 − 0.435) = 4 + 0.065/0.110 = **4.59 ≈ 4.6 days** (last week 3.8 d). Mean lag conditional on ever being reported, E[d] = Σ_{d=0}^{34} (1 − F(d)/0.962), summed term by term = **5.86 days** (last week 5.21 d, +12.5%).

**Growth weights.** Cohort days 08-17 (i = 0) … 08-23 (i = 6), w_i = g^i with g = 1.0028329:
w = 1.000000, 1.002833, 1.005674, 1.008523, 1.011380, 1.014245, 1.017118; **Σw = 7.059773**.

**On-time fraction at the actual anchor.** Cases are observed only through **08-21** (§1.2), so ages are 4, 3, 2, 1, 0 for 08-17…08-21 and **F = 0 for both 08-22 and 08-23**:
.435(1.000000) + .310(1.002833) + .182(1.005674) + .085(1.008523) + .028(1.011380) + 0 + 0
= 0.435000 + 0.310878 + 0.183033 + 0.085724 + 0.028319 = **1.042954**; / 7.059773 = **0.14773**
⇒ Branch A (no usable 08-22 case value): `unreported_this_week` = 1 − 0.148 = **0.852**.

**Branch B — was the 08-22 case count published but lost in extraction?** SitRep N°100 exists and was published; its `grid_indicators_found` lists only `[cases, recovered]`, and the "cases" slot carried the **deaths** figure. If the SitRep grid did contain a confirmed-case cell, the extractor most likely would have taken it into the cases slot (as it did on 08-21, where it found both a deaths and a cases number). That the cases slot instead received deaths is weak evidence the case cell was absent or unparseable in N°100. Under branch B the anchor behaves as 08-22 with ages 5…0:
.545(1.000000) + .435(1.002833) + .310(1.005674) + .182(1.008523) + .085(1.011380) + .028(1.014245)
= 0.545000 + 0.436233 + 0.311759 + 0.183551 + 0.085967 + 0.028399 = **1.590909**; / 7.059773 = **0.22535** ⇒ 0.775.

The headline asks for the fraction not in **that week's report**, so branch B is the more faithful reading if the number was actually printed. Given the evidence above I weight **60% branch A / 40% branch B**:
**`unreported_this_week` = 0.6 × 0.852 + 0.4 × 0.775 = 0.5112 + 0.3100 = 0.8212 ⇒ 0.821.**

*Decomposition of the change from last week's 0.733 — worth stating plainly because most of it is not epidemiology:*
- curve slowdown (median 3.8 → 4.6 d), holding 6 observable days: 0.733 → **0.775** (**+0.042**)
- losing the sixth observable day to the extraction defect, at the 60/40 weight: 0.775 → **0.821** (**+0.046**)
Together **+0.088**, of which roughly half is a **data-pipeline** effect and half a genuine reporting-speed effect.

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4 — these do **not** depend on which anchor branch holds):
- **+1** (F = .907 .893 .874 .850 .818 .775 .715): 0.907000 + 0.895530 + 0.878959 + 0.857245 + 0.827309 + 0.786040 + 0.727239 = **5.879322**; /7.059773 = **0.83279** ⇒ still **0.1672**
- **+2** (.950 .947 .943 .939 .934 .927 .918): 0.950000 + 0.949683 + 0.948351 + 0.947001 + 0.944629 + 0.940205 + 0.933714 = **6.613583**; /7.059773 = **0.93679** ⇒ still **0.0632**
- **+3** (.960 .959 .958 .957 .956 .954 .952): 0.960000 + 0.961717 + 0.963436 + 0.965155 + 0.966879 + 0.967590 + 0.968296 = **6.753073**; /7.059773 = **0.95655** ⇒ still **0.0435**
- **+4** (.962 .962 .962 .961 .961 .961 .960): 0.962000 + 0.964726 + 0.967458 + 0.969190 + 0.971936 + 0.974691 + 0.976433 = **6.786434**; /7.059773 = **0.96128** ⇒ still **0.0387**

Pure-curve increments at the blended h0 = 0.8212: late +1 = 0.8212 − 0.1672 = **0.6540**, +2 = 0.1672 − 0.0632 = **0.1040**, +3 = 0.0632 − 0.0435 = **0.0197**, +4 = 0.0435 − 0.0387 = **0.0048**, residual **0.0387**. (Sum 0.7825 + 0.0387 = 0.8212 ✓)

**Validation — decompose the observed 437, and score last week's numbers.**
With F(∞) = 0.962, steady-state bookings/day = 0.962 × I(t − 5.86). Observed 08-17…08-21 = **87.4/day**, centred 08-19 ⇒ I ≈ 87.4/0.962 = **90.85/day**, referring to incidence centred at 08-19 − 5.86 ≈ **08-13.1**. Rolling forward 6.9 days to the cohort centre 08-20: 90.85 × exp(6.9 × 0.0028289) = 90.85 × 1.0197 = **92.6/day** ⇒ direct-route true cohort ≈ 92.6 × 7 = **648**.
*Consistency route via the completed week:* c = F(∞) × r^(−E[d]/7) = 0.962 × exp(−0.8371 × 0.0198026) = 0.962 × 0.98356 = **0.9462**. Applied to w/e 08-16: booked 640 ⇒ true ≈ 640/0.9462 = **676**; the independent rate route gives 91.4/0.962 = 95.0/day centred 08-07.1, rolled 5.9 d to the cohort centre 08-13 ⇒ 96.6/day × 7 = **676** ✓ (two routes agree to <0.1%). Propagating 676 by r = 1.02 gives **690** for w/e 08-23. The 648 (direct) vs 690 (propagated) gap of 6% is exactly the booked-decline-vs-queue-rise tension of §3.4; I adopt **≈ 670 true cases** in 08-17…08-23 (roughly 590–760 across r ∈ [0.88, 1.18] and curve variation) and flag the tension.
*Trickle check:* on-time-in-report from the current cohort = 0.179 × 670 = **120** cases, so of the **437** booked in 08-17…08-21, ≈ **317 (72.5%) were late reports for earlier cohorts** = **63.4/day** of trickle backfill, against last week's independently measured **61.3/day** ⇒ ratio **1.034**, essentially flat. That is coherent with the pipeline story: clearance per unit of queue fell 18.2% while total bookings fell only 4.4%, i.e. the pipeline kept producing about the same volume of catch-up while fresh confirmations slowed. This coincidence is not forced and is my main internal check.
*Scoring last week's forecast:* the 08-18 run put `unreported_this_week` at 0.733 with a true w/e 08-16 cohort of **735**. The re-estimate with a full week of data is **676** (−8%), driven by r falling from 1.10 to 1.02 and the completed week booking 640, not the ~700 implied by extrapolating the 6-day partial at 94.0/day. Its booking-date variant (≈0.15, range 0.10–0.25) realised at **0.119** — inside the range (§2.3). Its `late_report_+1` = 0.545 predicted 0.545 × 676 = **368** late cases arriving in 08-17…08-23 for that cohort; the observed total backfill from *all* cohorts across the five observable days of window +1 was ≈ 317 (≈ 444 scaled to 7 days), so the prior's 0.545 would claim ~83% of observed backfill for one cohort, leaving ~17% for older cohorts — plausible but tight, and consistent with 0.545 being, if anything, marginally high. I again shade the raw curve's +1 downward (§3.6), by less than last week.

### 3.6 From F to the reported quantities — DRC cases

Two adjustments to the pure curve, each with its cited evidence:

1. **Shade the +1 arrival** from the curve's 0.654 to **0.615** (a −0.039 shave, versus −0.052 last week). *For a smaller shave than last week:* the next reconciliation dump's central due date is **08-27**, inside horizon **+1** (13 days elapsed since 08-09; median of observed gaps >13 d is 18 d), and **unreleased backlog has been accumulating for 13 days** while the suspect stock grew 16.9% — so there is more than usual sitting ready to be released in +1. *For still shading at all:* curve-based +1 values have over-predicted in every prior run; the clearance rate fell 18.2% and residence rose 22.2%, which is exactly the mechanism that pushes arrivals from +1 into +2; and the queue indicator is 17–18 days stale so I cannot confirm the deep backlog is clearing.
2. **Move the freed mass mainly to +2** (raw 0.104 → **0.135**), with top-ups at +3 (0.020 → **0.026**) and +4 (0.005 → **0.010**), and set the **residual to 0.035** (curve 0.0387). *Trimming below the curve:* the last measured release (08-09) was only **2.16%** deep, `outdated_INSP_reports.csv` is unchanged for a **fourth** week (no republication event; newest `moved_at` 2026-07-28), and the pending-outcome share of cases keeps falling (34.8% → 31.9% → 30.7%). *Keeping it above last week's 0.033:* the queue channel is 17–18 days stale, the suspected-deaths channel is 42 days dark, the extraction-defect rate rose to 4/7, and 13 days without a release means accumulating backlog of which some fraction historically never surfaces.

| quantity | +1 (08-30) | +2 (09-06) | +3 (09-13) | +4 (09-20) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.615** | **0.135** | **0.026** | **0.010** |
| `still_unreported_fraction` (cumulative) | **0.206** | **0.071** | **0.045** | **0.035** |

Coherence: 0.615 + 0.135 + 0.026 + 0.010 = 0.786; 0.786 + 0.035 = **0.821** = `unreported_this_week` ✓. Cumulative: 0.821 − 0.615 = 0.206; − 0.135 = 0.071; − 0.026 = 0.045; − 0.010 = 0.035 ✓ (non-increasing ✓).

**Intervals on the headline** come from re-running the §3.5 growth-weighted anchor arithmetic on steeper/flatter curves, in **both** anchor branches and blending 60/40:
- median lag **2.8 d** (F(0…5) ≈ .055 .150 .300 .480 .620 .715): branch A numerator = 0.620000 + 0.481360 + 0.301702 + 0.151278 + 0.055626 = 1.609966 ⇒ /7.059773 = 0.22805 ⇒ 0.772; branch B = 0.715000 + 0.621757 + 0.482724 + 0.302557 + 0.151707 + 0.055784 = 2.329529 ⇒ 0.32997 ⇒ 0.670; blend ⇒ **0.731**
- median lag **8 d** (F(0…5) ≈ .012 .040 .095 .165 .245 .330): branch A = 0.245000 + 0.165467 + 0.095539 + 0.040341 + 0.012137 = 0.558484 ⇒ 0.07911 ⇒ 0.921; branch B = 0.330000 + 0.245694 + 0.165936 + 0.095810 + 0.040455 + 0.012171 = 0.890066 ⇒ 0.12608 ⇒ 0.874; blend ⇒ **0.902**

⇒ 90% **[0.730, 0.905]**, 50% **[0.790, 0.855]**. The +1 interval stays wide (90% [0.410, 0.775]) because the dump's arrival week is a 3-observation conditional distribution, and the +2 interval is right-skewed (90% hi 0.300) because slippage of that batch out of +1 lands in +2.

**Note on non-revision (bears on §2.3).** With the 08-06 artifact excluded and the 08-12/13/14 and 08-18/21/22 slot corrections applied, cases, deaths and recovered are **monotone non-decreasing over every used row** (cases 8 → 5458, deaths 4 → 2642, recovered 1 → 1200). INSP never revises a published confirmed cumulative *down*; all correction arrives as forward additions — which is why the whole backfill is modelled as late arrivals rather than as revisions. The *non-confirmed* fields behave differently: `national_cumulative_suspected_cases` is non-monotone (…301, 270), confirming it is a *periodic* count despite its name, and `national_suspected_cases_under_investigation` swings ±~1000 day-to-day. Those fields are used only as inflow/queue rates, never as counts.

### 3.7 DRC deaths

Same construction with a slower curve F_d (median ≈ **6.7 days**, versus 4.6 d for cases; last week 5.5 d vs 3.8 d). Justification, every item from §3.2–§3.3: batch CFR **0.564** (08-09 dump) and **0.672** (07-22 dump) against a cumulative **0.477**; dump depth at release **2.68% of deaths vs 2.16% of cases = 1.24×** (was 1.65× in July); `national_cumulative_suspected_deaths` unpublished for **42 days** and in `missing_columns` for all of N°94, 96, 99, 100; the extraction defect hit the deaths column on **all four** fallback dates; the crude-CFR climb **stalling** to +0.257%/day from +0.463%/day (read as administrative stall, not catch-up, given the 42-day-dark channel and the −24.4% recovered rate); the current week's incremental CFR **0.533**, still 1.12× the cumulative; and **1651** confirmed cases with no recorded outcome at 08-20.

**Offsetting, and new this week: deaths are the better-observed metric.** Deaths are usable on **08-22** (2642, monotonicity-forced), cases are not — so deaths get **6** observable cohort days against cases' 5-to-6 blend. This compresses the deaths-minus-cases gap at horizon 0 from last week's 0.084 to **0.028**, purely for data-pipeline reasons.

F_d: .018 .055 .120 .205 .290 .372 .450 (d = 0…6); .520 .583 .638 .685 .725 .758 .786 (7…13); .810 .830 .847 .861 .873 .883 .891 (14…20); .898 .904 .909 .913 .916 .919 .921 (21…27); .923 .925 .926 .927 .928 .929 .930 (28…34). Median = 6 + (0.500 − 0.450)/(0.520 − 0.450) = 6 + 0.714 = **6.71 d**; asymptote **0.930** (down from 0.938). E_d[d] = Σ (1 − F_d/0.930) = **8.04 days** (last week ≈ 6.7 d).

At the anchor 08-22 (ages 5, 4, 3, 2, 1, 0 for 08-17…08-22, plus 08-23 at F = 0; same weights):
.372(1.000000) + .290(1.002833) + .205(1.005674) + .120(1.008523) + .055(1.011380) + .018(1.014245) + 0
= 0.372000 + 0.290822 + 0.206163 + 0.121023 + 0.055626 + 0.018256 = **1.063890**; /7.059773 = **0.15070**
⇒ `unreported_this_week` ≈ **0.849**.

Cumulatives:
- **+1** (F_d = .786 .758 .725 .685 .638 .583 .520): 0.786000 + 0.760147 + 0.729114 + 0.690838 + 0.645260 + 0.591306 + 0.528901 = **4.731566**; /7.059773 = **0.67022** ⇒ still **0.3298**
- **+2** (.891 .883 .873 .861 .847 .830 .810): 0.891000 + 0.885502 + 0.877953 + 0.868338 + 0.856638 + 0.841823 + 0.823866 = **6.045120**; /7.059773 = **0.85628** ⇒ still **0.1437**
- **+3** (.921 .919 .916 .913 .909 .904 .898): 0.921000 + 0.921603 + 0.921197 + 0.920782 + 0.919345 + 0.916877 + 0.913372 = **6.434176**; /7.059773 = **0.91138** ⇒ still **0.0886**
- **+4** (.930 .929 .928 .927 .926 .925 .923): 0.930000 + 0.931632 + 0.933266 + 0.934902 + 0.936538 + 0.938177 + 0.938800 = **6.543315**; /7.059773 = **0.92698** ⇒ still **0.0730**

Pure-curve increments: +1 = 0.5195, +2 = 0.1861, +3 = 0.0551, +4 = 0.0156, residual 0.0730.

Adjusted exactly as in §3.6 (modest +1 shave because the 08-27 dump due date sits in +1 and death backfill is the more batch-driven channel; load +2), with the residual set to **0.060** so that the deaths:cases residual ratio is 0.060/0.035 = **1.71×** — between the 07-22 dump's directly measured **1.65×** depth ratio and last week's adopted 1.76×, and above the 08-09 dump's **1.24×** because that dump is a single small sample (91 cases / 51 deaths) while the 42-day-dark suspected-death channel and the stalled CFR climb argue against convergence:

| quantity | +1 (08-30) | +2 (09-06) | +3 (09-13) | +4 (09-20) |
|---|---|---|---|---|
| `late_report_fraction` | **0.495** | **0.212** | **0.062** | **0.020** |
| `still_unreported_fraction` | **0.354** | **0.142** | **0.080** | **0.060** |

Coherence: 0.495 + 0.212 + 0.062 + 0.020 = 0.789; + 0.060 = **0.849** ✓; cumulative 0.849 − 0.495 = 0.354 → 0.142 → 0.080 → 0.060 ✓.
Headline interval: the **case** curve (median 4.6 d) applied to deaths at the 08-22 anchor ⇒ numerator 0.545000 + 0.436233 + 0.311759 + 0.183551 + 0.085967 + 0.028399 = 1.590909 ⇒ /7.059773 = 0.22535 ⇒ **0.775**; a **median-10-day** curve (F_d(0…5) ≈ .008 .026 .062 .110 .165 .225) ⇒ numerator 0.225000 + 0.165467 + 0.110624 + 0.062528 + 0.026296 + 0.008114 = 0.598029 ⇒ /7.059773 = 0.08471 ⇒ **0.915**. ⇒ 90% **[0.770, 0.918]**, 50% **[0.818, 0.878]**.

Deaths sit **0.028 above cases** at horizon 0 (0.849 vs 0.821) — a much narrower gap than last week's 0.084, entirely because cases lost an observable day that deaths kept — but carry a residual **1.71×** as large and a markedly slower +1→+2 profile (0.495/0.212 vs 0.615/0.135), which is where the genuine death-vs-case delay difference now shows up.

---

## 4. Uganda — truncation and delay-shape evidence

**A retroactive revision was observed for the first time, and it is the one new piece of Uganda evidence in four weeks.** The 2026-07-28 snapshot row's `total_persons_tested` reads **3525** now, against **2482** recorded in the 08-18 run (prior §1 explicitly states the 07-21 and 07-28 rows were "identical in all 16 fields", `total_persons_tested` 2482). The 07-21 row still reads 2482, and `latest_total_persons_tested` in the metadata is now "3525". So a value **attached to 2026-07-28** was revised **+1043 (+42.0%)** and first became visible **28 days later**. Two consequences:

1. **The Uganda channel does backfill retroactively, on a measured ~4-week lag.** This is the only direct, in-repo measurement of Uganda's revision timing anywhere in the repo. It argues for pushing Uganda's late-report mass **later** than last week's profile, not earlier: last week I had `late_report_+1` = 0.720 on the assumption that a refresh would deliver the whole cohort at once; the one refresh actually observed took **28 days** ≈ horizon **+4** relative to its own reference date.
2. **The revision contained 1043 additional tests and zero new cases.** `cumulative_confirmed_cases` stayed 20, `cumulative_deaths` 2, `recoveries` 18. Tests per confirmed case rose 2482/20 = 124.1 → **3525/20 = 176.3**. This is the strongest evidence yet that Uganda's run of zeros is a **true zero** rather than a publication blackout: the system was testing, the testing figure was updated, and the case count did not move.

**Everything else is frozen for a fourth consecutive week.** `numerical_data_uganda_cases.csv` still ends **2026-07-28** with **66 rows**; `dashboard_as_of_date` is still 2026-07-28; `dashboard_updated_relative` moved 21 → "**Updated 28 days ago**", and 07-28 + 28 = **2026-08-25** = forecast_date exactly, so this run's scrape *did* execute today and found the headline as-of date still 07-28. The freeze is therefore confirmed, dated, and now **28 days** long — against a series that had **no gaps at all** from 2026-06-11 to 2026-07-28 (66 rows over the 75 days 05-15 → 07-28 ⇒ only 9 missing days, all in 05-16…05-23 plus 06-10).

**Hard structural floor from day-coverage.** Anchor 07-28 vs cohort week 08-17 → 08-23: **all seven cohort days lie after the anchor**, by **20 to 26 days** (last week 13–19). So **0/7 are observable** and the literal value of `unreported_this_week` is **1.000**. Because the brief requires avoiding the 1.00 extreme — and because a dashboard refresh could still deliver the whole cohort week at once — I adopt **0.985** for cases, 90% **[0.930, 0.998]**, 50% **[0.968, 0.993]**, a small increase on last week's 0.980 to reflect the wider gap. **Read this as "essentially all of it, by construction", not as a fitted estimate.**

**Ascertainment itself is strong, which is why the backfill would be near-complete and the residual small** (all as-of the 07-21/07-28 panel): `total_persons_tested` **3525** for 20 cases = **176.3 tests per confirmed case** (up from 124.1); `alerts_verified` 594 / `total_alerts` 604 = **98.34%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%**; `travellers_screened` 5465 ⇒ active point-of-entry detection, consistent with 15 of 20 cases caught as importations. (`inbound` 2105 + `outbound` 1714 = 3819 ≠ 5465, so `travellers_screened` must include other categories; I use only the headline 5465 and do not lean on the split.) The freeze is therefore an interruption in an otherwise reliable system, and nearly all of the 0.985 is *recoverable publication lag*.

**Reprofiling on the measured 28-day revision lag** — mass moves from +1 to +2/+3 relative to last week:

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.985 | 0.640 | 0.235 | 0.062 | 0.020 | 0.345 | 0.110 | 0.048 | **0.028** |
| deaths | 0.988 | 0.605 | 0.255 | 0.068 | 0.024 | 0.383 | 0.128 | 0.060 | **0.036** |

(Last week: cases 0.720 / 0.180 / 0.040 / 0.014; deaths 0.685 / 0.205 / 0.044 / 0.017.)

Coherence: cases 0.640 + 0.235 + 0.062 + 0.020 = 0.957, + 0.028 = **0.985** ✓ (0.985 − 0.640 = 0.345 → 0.110 → 0.048 → 0.028 ✓). Deaths 0.605 + 0.255 + 0.068 + 0.024 = 0.952, + 0.036 = **0.988** ✓ (0.988 − 0.605 = 0.383 → 0.128 → 0.060 → 0.036 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution, and a death must be preceded by a case confirmation); the deaths:cases residual ratio 0.036/0.028 = **1.29×** is deliberately much smaller than DRC's 1.71× because Uganda's gap is publication lag, not investigative backlog. With `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline in Uganda at all**.

**Read the Uganda column with its caveat:** the headline 0.985 is almost entirely *recoverable publication lag* (residual at +4 only 0.028), the opposite composition to DRC's, where a lower headline (0.821) carries a residual of comparable size (0.035) built out of genuine investigative backlog and a slowing lab pipeline.

---

## 5. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 08-17…08-23 ≈ **670** (§3.5; direct route 648, propagated route 690; ~590–760 across r ∈ [0.88, 1.18]). Applying the adopted profile: ≈ 0.179 × 670 = **120** already captured in the week's own reports; **≈ 412** arriving as late reports in week +1 (by 08-30); ≈ **90** at +2; ≈ **17** at +3; ≈ **7** at +4; **≈ 23 still missing at +4**. (120 + 412 + 90 + 17 + 7 + 23 = 669 ≈ 670 ✓)
Cross-check: 120 on-time out of the **437** booked in 08-17…08-21 leaves **317** of backfill for earlier cohorts = **63.4/day**, against last week's independently measured **61.3/day** — flat (ratio 1.034), which is what a pipeline with clearance down 18% but total bookings down only 4% should produce ✓.

**DRC deaths.** Booked in 08-17…08-22 = **269** over 6 days = 44.83/day; F_d(∞) = 0.930 ⇒ I_d ≈ 44.83/0.930 = **48.2/day**, referring to ~08-19.5 − 8.04 = **08-11.5** ⇒ rolled 8.5 days to the cohort centre 08-20: 48.2 × exp(8.5 × 0.0028289) = 48.2 × 1.0243 = **49.4/day** ⇒ direct-route true cohort ≈ 49.4 × 7 = **346**. Propagated route: c_d = 0.930 × 1.02^(−8.04/7) = 0.930 × 0.97751 = 0.9091 ⇒ true w/e 08-16 ≈ 362/0.9091 = **398**, × 1.02 = **406** for w/e 08-23. The 346-vs-406 gap (17%) mirrors the 9% booked-deaths decline; I adopt **≈ 375**. Then ≈ 0.151 × 375 = **57** captured at anchor; **≈ 186** at +1; ≈ **80** at +2; ≈ **23** at +3; ≈ **8** at +4; **≈ 23 still missing at +4**. (57 + 186 + 80 + 23 + 8 + 23 = 377 ≈ 375 ✓)
Internal check: implied true death:case ratio 375/670 = **0.560**, against the observed incremental 233/437 = 0.533, the cumulative 0.477 and the two dumps' 0.672 / 0.564. It sits just above the printed increment, as it must when the death curve is slower than the case curve. It is lower than last week's implied 0.585 but **0.560 is still a very high implied CFR and I flag it as an uncertainty (§6.6), not a finding.**

**Uganda.** `new_confirmed_cases` = 0 on all 37 days 06-22 → 07-28, last case 06-21 (**63 days** before the cohort week end 08-23 = three full 21-day follow-up periods), all 20 cases resolved, 0 admissions, 0 active contacts, and the one observed refresh added **1043 tests with zero positives** ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements — useful for interpreting any single case that does appear — not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **Roughly half this week's headline move is a data-pipeline artefact, not epidemiology.** The DRC cases headline rose 0.733 → 0.821, decomposing as +0.042 from the genuine curve slowdown and **+0.046 from the extraction defect eating the 08-22 case value** (§3.5). If SitRep N°100 did print a confirmed-case figure and a later scrape recovers it, the correct headline is ≈ **0.775**, not 0.821 — which is why branch B carries 40% weight and why lo90 sits at 0.730. This is the single largest sensitivity in the file, and it is a *measurement* uncertainty, not a delay uncertainty.
2. **The column-slot defect is worsening and has now hit three different slots.** 08-12/13/14 put deaths in the `recovered` slot; 08-18 did the same; 08-21 put deaths in `cases` **and** cases in `recovered`; 08-22 put deaths in `cases` and left cases unrecoverable. Monotonicity, bracketed by the clean mirror value at 08-20, forces each correction (§1.2), and the corrected series interleave the mirror exactly — so I am confident in the *deaths* reconstruction. But 4 of 7 cohort-week rows were mis-parsed in a way a naive read would take at face value (it would show deaths falling 2557 → nothing and cases falling 5375 → 2606), and it destroys `recovered` on 08-18 and 08-21. Related: **all seven mirror files are `downloaded_this_run: false` for a second run**, so 08-21 and 08-22 rest entirely on direct PDF scrapes with no mirror cross-check.
3. **The trend reversed sign again, and my two evidence blocks point opposite ways.** The booked series says r ≈ 0.94 (matched 5-day 0.946; trailing 7-day 0.938/0.911); the queue says r ≈ 1.13 (stock +16.9%, implied inflow +13%, clearance −18.2%). I took r = 1.02. Last week I made the opposite error in the opposite direction (r = 1.10 on a booked acceleration that did not persist), so I distrust *both* readings and carry a wide 90% band 0.88–1.18. If the booked reading is right, the implied cohort (670) and every implied count are ~6% too high; if the queue reading is right, they are ~3% too low.
4. **Every throughput indicator I used last week to speed the curve has reversed, and I have taken all of them at face value.** Clearance rate +29.6% → **−18.2%**; recovered rate +80% → **−24.4%**; publication cadence 6/7 → **5/7** for cases; CFR climb +0.463%/day → **+0.257%/day**. These are all outputs of the same clerical pipeline, so they are not independent evidence — a single administrative disruption (holiday, staff turnover, funding gap, insecurity) would move all of them together, and would also produce the 08-12-onward extraction defects. My curve slowdown (median 3.8 → 4.6 d) treats it as a real, persistent slowdown; if it is a one-week blip the headline is ~0.04 too high.
5. **The investigation-queue evidence has been dark for two weeks running.** `national_suspected_cases_under_investigation` stops at 08-05 (14673) / 08-04 (13393) and `national_cumulative_suspected_cases` at 08-04 (270) — **17–18 days stale**. I substituted a stock/throughput clearance proxy and an inflow bound, both built from `isolation` (3 points this week, swinging 837 → 737). If the investigation queue has resumed growing faster than the isolation stock suggests, the residual (cases 0.035, deaths 0.060) is too low.
6. **The implied true CFR of 0.560 (§5) remains uncomfortably high.** It is a joint consequence of the death curve being slower than the case curve and of the two independent cohort routes disagreeing more for deaths (346 vs 406) than for cases (648 vs 690). If the true death curve is closer to the case curve, both the deaths headline (0.849) and the implied 375 are too high. The counterweight is that every direct death-channel indicator in the repo — dump lethality 0.564/0.672, the **42-day-dark** suspected-deaths field, the incremental CFR of 0.533 at 1.12× the cumulative, the deaths column being the one the extractor keeps losing — says deaths lag cases.
7. **The +1/+2 split rests on a four-gap dump-spacing sample, now used conditionally.** Gaps 32, 7, 16, 18 (mean 18.25); conditioning on "no dump in 13 days" leaves {16, 18, 32}, median 18 ⇒ due 08-27 (in +1), mean 22 ⇒ due 08-31 (opens +2). The method earned credibility once (the 08-11 run predicted "due ≈ 08-09" and a dump landed on 08-09), but three conditional observations is three observations. If INSP reconciles inside 08-24…08-30 as I assume, `late_report_+1` (0.615) is about right; if it slips into September, +1 is too high and +2/+3 too low. This drives the wide 90% [0.410, 0.775] on `late_report_+1` and the right-skewed [0.045, 0.300] on `+2`.
8. **`outdated_INSP_reports.csv` is unchanged for a fourth week and I did not lean on it.** Still exactly 3 rows, newest `moved_at` 2026-07-28 ⇒ **no republication event in four weeks**, weakly favouring a small residual. Read literally, the earlier supersession lags (53 d, 22 d, 70 d) would imply a revision tail beyond four weeks and a larger `still_unreported_+4`, but those `moved_at` events may be scraper filename dedup rather than INSP reissuing revised numbers, so they inform only the *direction*.
9. **The onset→booking lag is still not directly measured anywhere in this repo.** No line list, no onset-date epidemic curve, no lab-turnaround field. F(d) is built from (a) the isolation stock/throughput residence ratio and its 22.2% rise, (b) the anchor's day-coverage shortfall, and (c) validation against the decomposition of the 437 bookings (§3.5). The headline is dominated by anchor position and by the 08-22 extraction loss; the *shape* — hence the whole +1…+4 profile — is not independently observed.
10. **Testing / surveillance scale-up cuts both ways, and this week it cut backwards.** A slowing pipeline both delays catch-up *and* stops surfacing older backlog into current bookings, which deflates the apparent growth rate and so deflates the estimated true cohort. My profile cannot separate these, which is part of why the direct and propagated cohort routes disagree by 6% (cases) and 17% (deaths).
11. **Uganda is quantitatively conditional; its one new datum is a testing field, not a case field.** The anchor (07-28) precedes the whole cohort week by 20–26 days, so the literal headline is 1.000 and my 0.985 is a deliberate non-extreme encoding, not a fitted value. The 2482 → 3525 revision is a real, in-repo measurement of a **28-day** revision lag, and I used it to slow the Uganda profile — but it revised `total_persons_tested`, not cases or deaths, so transferring its timing to the case/death channel is an assumption. If the next refresh confirms Uganda has passed its end-of-outbreak criterion (last case 06-21, **63 days** before the cohort week end; 98.80% of listed contacts completed 21-day follow-up; 1043 extra tests with zero positives), the whole Uganda block becomes moot rather than wrong.
12. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed, verified by calendar arithmetic (§2.1), against the Uganda metadata's "Tuesday, 28 July 2026" plus 07-28 + 28 = 08-25, and against `forecasts/turning_points/2026-08-25.csv`, which independently uses 08-30 / 09-06 / 09-13 / 09-20 for +1…+4.
13. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount (`forecasts/underreporting/2026-08-25.csv`) is `still_unreported_fraction` at **+4** — DRC cases **0.035** (90% 0.010–0.100), DRC deaths **0.060** (0.018–0.140), Uganda cases **0.028** (0.008–0.096), Uganda deaths **0.036** (0.010–0.115) — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment.

---

## 7. What changed from the prior (`reasoning/2026-08-18_future-underreporting.md`)

| quantity | prior (w/e 08-16) | now (w/e 08-23) | driver, with evidence |
|---|---|---|---|
| **growth factor `r`** | 1.10/week (90% 0.95–1.28) | **1.02/week** (90% 0.88–1.18) | **Revised away.** The prior's acceleration was real in the booked series (w/e 08-16 completed at **640** = 91.4/day, above 82.7 and 77.1) but did not persist: matched first-5-days 87.4 vs **92.4** = 0.946; trailing 7-day windows 87.9 vs **93.7** = 0.938 (cases) and 45.3 vs **49.7** = 0.911 (deaths). Offset upward by the queue: isolation stock **+16.9%**, implied inflow **+13%**. |
| prior's "**publication cadence has recovered sharply**" | 3/7 → 6/7 days, 0.0-day lag | **5/7 for cases**, 6/7 for deaths, defect rate 3/6 → **4/7** | **Revised away.** The 08-22 SitRep (N°100) yielded no usable confirmed-case value, and 08-16/08-18/08-21/08-22 are all slot-defective. Cases now carry a **2-day** blind tail, versus 1 day in the three prior runs. |
| prior's booking-date variant | ≈0.15 (range 0.10–0.25) | **realised 0.119**; now ≈**0.30** (0.25–0.40) for w/e 08-23 | **Scored and validated.** 1 − 564/640 = 0.119, inside the range, below the central because no dump landed on 08-16 (+76 vs a 91.4/day mean). The current variant is much larger only because two cohort days are missing for cases. |
| DRC cases `unreported_this_week` | 0.733 | **0.821** | +0.088, decomposing as **+0.042** curve slowdown (median 3.8 → **4.6 d**, from clearance **−18.2%** and residence **+22.2%**) and **+0.046** from losing the 08-22 case value (60/40 branch weight, §3.5). Roughly half is a data-pipeline effect. |
| DRC cases `late_report_+1` | 0.545 (curve 0.597, −0.052 shave) | **0.615** (curve 0.654, **−0.039** shave) | Smaller shave: the next dump's central due date is **08-27, inside +1** (13 days elapsed since 08-09; median of gaps >13 d = 18 d), and **13 days of unreleased backlog** have accumulated while the suspect stock grew 16.9%. Last week the due date sat in +2 and I shaded harder. |
| DRC cases `late_report_+2` | 0.115 | **0.135** | Higher in absolute terms because the raw curve's +2 rose with the slower curve (0.082 → 0.104) and because clearance −18.2% pushes arrivals from +1 into +2. |
| DRC cases `still_unreported_+4` | 0.033 | **0.035** | Up slightly. Against a cut: queue channel now **17–18 days** stale, suspected-deaths **42 days** dark, defect rate 4/7, and 13 days with no backlog release. For a cut: last release only **2.16%** deep, no republication event in **four** weeks, pending-outcome share still falling (31.9% → 30.7%). |
| DRC deaths `unreported_this_week` | 0.817 | **0.849** | Curve slowed (median 5.5 → **6.7 d**) on the same throughput reversal plus the **42-day-dark** suspected-deaths channel; but deaths kept their 6th observable day (08-22 recoverable) while cases lost theirs. |
| **deaths-minus-cases gap at h0** | 0.084 | **0.028** | **Compressed for data-pipeline reasons, not epidemiological ones**: deaths are the better-observed metric this week for the first time. The genuine death-vs-case delay difference now shows up in the *shape* (+1 0.495 vs 0.615; +2 0.212 vs 0.135) and the residual ratio, not the headline. |
| DRC deaths `still_unreported_+4` | 0.058 | **0.060** | Deaths:cases residual ratio set to **1.71×** (was 1.76×), between the 07-22 dump's measured 1.65× and the 08-09 dump's 1.24×; trimmed toward 1.7 because the incremental CFR eased 0.566 → **0.533** and the CFR climb halved to **+0.257%/day**. |
| DRC true cohort estimate for **w/e 08-16** | 735 cases / 430 deaths | **676 cases / ~398 deaths** | A correction to the prior, not a new forecast: the completed week booked **640**, not the ~700 implied by extrapolating the 6-day partial at 94.0/day, and r fell 1.10 → 1.02. **−8% on cases.** |
| dump inventory | 5 events, mean 18.25 d, next due ≈ 08-27 (then in +2) | **still 5 events; 13 days elapsed with no release; 08-27 now sits in +1** | Same inventory, opposite adjustment. Conditioning on gaps >13 d ({16, 18, 32}) gives median 08-27 (**+1**) and mean 08-31 (opens **+2**), so mass moves back toward +1. |
| DRC data-quality defect of the week | deaths/recovered swap on 08-12/13/14 | **slot defects on 08-16, 08-18, 08-21, 08-22 — including the loss of the 08-22 case value** | Same defect class, spread to a third slot pattern (deaths in the `cases` column) and now costing a core cohort-week datum. |
| Uganda snapshot | "identical in all 16 fields", tests 2482 | **`total_persons_tested` 2482 (07-21) vs 3525 (07-28)** | **Revised away by new data.** A value attached to 07-28 was revised **+1043 (+42.0%)** and became visible **28 days** later — the first measured Uganda revision lag in the repo — with **zero new cases** (still 20/2/18). Tests per case 124.1 → **176.3**. |
| Uganda `late_report_+1` | 0.720 / 0.685 | **0.640 / 0.605** | The one observed refresh took **28 days** ≈ horizon +4, so mass moves from +1 into **+2** (0.180 → **0.235** cases) and +3 (0.040 → **0.062**). Freeze now 28 days (`dashboard_updated_relative`; 07-28 + 28 = forecast_date exactly, so the scrape ran today). |
| Uganda `unreported_this_week` | 0.980 / 0.984 | **0.985 / 0.988** | Structural: anchor 07-28 now precedes cohort days by **20–26 days** (was 13–19). Still 0/7 days covered, literal floor 1.000; these are the intentionally non-extreme encodings. |
| Uganda `still_unreported_+4` | 0.026 / 0.033 | **0.028 / 0.036** | Nudged up with the longer freeze; held small because ascertainment quality is now *better* evidenced (176.3 tests/case, 98.34% alerts verified, 98.80% contacts closed, 1043 extra tests with zero positives). |

Newly confirmed rather than changed: the trickle-between-dumps character of DRC backfill (max single-day case step +103 since 08-09, against an 87.4/day mean, and a trickle volume flat at 63.4/day vs 61.3/day); the death channel as the slower, more batch-driven one; INSP's never-revise-down behaviour, so all correction arrives as forward additions; and the value of dump spacing as a +1/+2 allocator, now used conditionally.

---

## 8. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓ (min 0.002, max 0.998)
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.615 + 0.135 + 0.026 + 0.010 = 0.786, + 0.035 = **0.821** ✓;
  DRC deaths 0.495 + 0.212 + 0.062 + 0.020 = 0.789, + 0.060 = **0.849** ✓;
  Uganda cases 0.640 + 0.235 + 0.062 + 0.020 = 0.957, + 0.028 = **0.985** ✓;
  Uganda deaths 0.605 + 0.255 + 0.068 + 0.024 = 0.952, + 0.036 = **0.988** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.206 ≥ 0.071 ≥ 0.045 ≥ 0.035 ✓; DRC deaths 0.354 ≥ 0.142 ≥ 0.080 ≥ 0.060 ✓; Uganda cases 0.345 ≥ 0.110 ≥ 0.048 ≥ 0.028 ✓; Uganda deaths 0.383 ≥ 0.128 ≥ 0.060 ≥ 0.036 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = **36 data rows** + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-08-23; +1…+4 → 2026-08-30 / 09-06 / **09-13** / **09-20**, successive Sundays ✓, and identical to the +1…+4 dates in `forecasts/turning_points/2026-08-25.csv` ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-08-22 / 2026-07-28) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, `data/processed/outdated_INSP_reports.csv`, `forecasts/turning_points/2026-08-25.csv` (calendar only), or the two prior reasoning files. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence and clearance-rate arithmetic and validated against the in-repo decomposition of the current week's 437 bookings ✓
- Data-quality exclusions and corrections declared: the **2026-08-06** row (5 / 53 / 3 / 4 / 2) excluded as a parsing artifact; **08-12/13/14** deaths taken as 2184 / 2214 / 2272 and **08-18 / 08-21 / 08-22** deaths as **2476 / 2606 / 2642** via the monotonicity-forced slot corrections, with `recovered` discarded on 08-12/13/14, 08-18 and 08-21, **deaths absent on 08-16**, and **no usable cases value on 08-22**; 08-16 deaths interpolated as 2373 for the Sunday-grid increment only ✓
