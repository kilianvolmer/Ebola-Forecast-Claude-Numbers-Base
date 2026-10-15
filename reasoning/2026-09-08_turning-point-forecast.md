# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-08 (Tuesday; supplied by run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-09-08.csv` (80 data rows + header; 40 rows/country). No `_v2` suffix needed — `Glob forecasts/turning_points/*.csv` returned only `2026-07-28`, `2026-08-04`, `2026-08-11`, `2026-08-18`, `2026-08-25`, `2026-09-01`.
**Prior companion:** `reasoning/2026-09-01_turning-point-forecast.md` — used as a **prior to update, not to copy**.

> **Headline: last week's declaration of a decline was premature. The decline stalled and has partly reversed; DRC is on a plateau, not a downslope.** The INRB-UMIE mirror has advanced **2026-08-28 → 2026-09-05** and, for the first time in this series, delivers a **completely clean, fully-populated, gapless block** (08-31 → 09-05, all four core columns monotone, no mislabelled rows). It also **backfilled the three missing case values and repaired the corrupt row** the prior run had to reconstruct: 08-23 = **5584** (prior run interpolated 5585, error 1), 08-27 = **5863**, 08-29 = **6041**, 08-30 = **6100** (prior run's forced repair, confirmed to the unit). The prior run's repair rules are therefore validated a third consecutive time — but the *conclusion* they supported is not. The trailing-7 confirmed-case rate **bottomed at 69.6/day on 08-28 and has climbed back to 80.4/day at 09-05**; non-overlapping 7-day blocks read **93.0 (→08-15) → 81.3 (→08-22) → 75.3 (→08-29) → 80.4 (→09-05)**, i.e. two down weeks then a **+6.8 %** up week. Every window from 1 to 4 weeks now has |r| < 0.01/day (**+0.0094, −0.0080, −0.0024, +0.0036**), Rt proxy **0.89–1.14, centred ≈0.95–1.00**. Deaths tell the same story one notch lower: blocks **52.1 → 45.3 → 38.4 → 37.7/day**, the last week flat (−1.8 %, r = −0.0026/day). The apparent late-August turn was a **~2-week reporting/throughput trough, not a transmission inflection** — and critically, none of the late-August cumulative values was revised *upward*, so the trough was real in the reported series and the rebound is real too. Uganda has had **zero new information for a sixth consecutive run**; `dashboard_updated_relative` has moved to **"Updated 42 days ago"** and `total_persons_tested` is frozen at 3525 for a second run.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

`Glob data/**/*` returns exactly six files; all six were read (the DRC metadata JSON is 1721 lines — read pages 1–1434 in full and Grep'ed for the 2026-08/09 date keys to confirm nothing relevant sits in the tail), plus the newest prior companion and the prior CSV header/format.

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-deaths / suspects-in-isolation / suspects-under-investigation, daily, 2026-05-14 → **2026-09-05** (107 dated rows; **6 new dates** since the prior run: 08-31 → 09-05, plus **08-23, 08-27, 08-29 case values supplied and 08-30 repaired**, and one small downward revision at 08-25) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Mirror `latest_date` = **2026-09-05** for cases (**6604**), deaths (**3175**), recovered (**1548**), isolation (**851**), all `downloaded_this_run: true`. Suspected-cases and under-investigation mirrors **still frozen at 2026-08-04** (270; 13393); suspected-deaths still stale at **2026-07-11** (91). `insp_gap_fallbacks` ends at **n°107 = 08-29**; the top-level `insp_fallback` block is **n°114 = 2026-09-05**. Crucially, the 08-23 / 08-27 / 08-29 fallback entries now carry **correctly labelled** values (e.g. 08-23: cases 5584, deaths 2680, recovered 1215, isolation 846) — the parser's column-labelling bug is fixed for those dates |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **byte-unchanged for a sixth consecutive run** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dashboard snapshots (2026-07-21, 2026-07-28), **byte-identical to last run**: cases 20, deaths 2, recoveries 18, admissions 0, active contacts 0, contacts completed 821 / listed 831, imported 15, local 5, alerts verified 594 / total 604, travellers screened 5465 (inbound 2105 / outbound 1714), `total_persons_tested` 2482 → **3525**, still frozen at 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` still **2026-07-28** ("Tuesday, 28 July 2026"), `case_series_end` 2026-07-28, 66 rows, cases 20, `latest_total_persons_tested` **3525**. `dashboard_updated_relative` has moved "35 days ago" → **"Updated 42 days ago"** |
| `data/processed/outdated_INSP_reports.csv` | Still exactly 3 superseded SitReps (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19) — no new entries for a **fourth** consecutive run; in-repo proof the series *can* be retrospectively revised, but no large revision is in flight |

**Source authority / reconciliation.** DRC has a single authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror (now through **2026-09-05** on all four core columns) and direct SitRep PDF-grid fallbacks. Per the "trust the more authoritative source" rule I **anchor on the mirror (09-05)**. Where the mirror and the parser disagreed on the same date, `github_parser_conflicts` and `insp_parser_preferred_overrides` record the resolution; I use the resolved values as they appear in the combined CSV. Uganda has one source (national dashboard). No aggregator is used; **every weekly figure below is a difference of the same daily cumulative column**, so no WHO-weekly/daily mixing occurs; the two countries are never combined.

**Calendar / week-ending verification.** `numerical_data_uganda_metadata.json` gives **2026-07-28 = Tuesday**; +42 days ("Updated 42 days ago") = **2026-09-08**, also a Tuesday, consistent with the run context. Sundays are therefore 08-23, 08-30, 09-06, **09-13**, 09-20, 09-27, 10-04. The newest DRC rows include 08-23 and 08-30, both Sundays; both are the low day of their week (see §4.1), confirming Sunday is the week-ending reporting day. The first Sunday week-ending **on/after forecast_date 2026-09-08** is **2026-09-13** (09-06 falls before it).

**Horizons:** +1 = **2026-09-13**, +2 = **2026-09-20**, +3 = **2026-09-27**, +4 = **2026-10-04**.
`days_from_anchor`: DRC (anchor 2026-09-05) = **8 / 15 / 22 / 29**; Uganda (anchor 2026-07-28) = **47 / 54 / 61 / 68** (Jul 28→Sep 13 = 3 + 31 + 13 = 47).

---

## 2. Countries included / excluded

**Included — DRC.** Large, active transmission, now clearly **on a high plateau**. **Anchor 2026-09-05 (mirror): 6604 cumulative confirmed cases, 3175 confirmed deaths, 1548 recovered, 851 suspects in isolation.**

**Included — Uganda.** **Anchor 2026-07-28: 20 cumulative confirmed cases, 2 deaths.** `local_cases` = 5 documents onward in-country transmission, so this is *not* a single imported/recovered case and is not excludable on that ground. But all 20 are resolved (18 recoveries + 2 deaths), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28. A **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is `reacceleration`.

**Excluded.** No third country appears anywhere under `data/processed/`, so there is no single imported/recovered case elsewhere to exclude on this run. Uganda's own 15 `imported_cases` are importations *into* an included country and are not grounds for exclusion (5 local cases followed them).

---

## 3. Data quality — the cleanest block of the series, and three validated repairs

**No repairs were required for the new data.** Rows 08-31 → 09-05 are complete on all four live columns and strictly monotone: cases **6186, 6250, 6342, 6436, 6522, 6604**; deaths **3007, 3039, 3072, 3095, 3134, 3175**; recovered **1409, 1439, 1475, 1495, 1516, 1548**; isolation 830, 869, 770, 738, 817, 851. This is the first block in the series needing no monotonicity surgery at all.

**Retrospective validation of the prior run's forced repairs** (three consecutive weeks of validated repairs now):

| Date | Prior run's repaired reading | Now in the CSV / metadata | Verdict |
|---|---|---|---|
| 2026-08-23 | deaths 2680, recovered 1215, cases interpolated **5585** | cases **5584**, deaths 2680, recovered 1215, isolation 846 | correct; interpolation off by **1 case (0.02 %)** |
| 2026-08-27 | deaths 2824, recovered 1318, cases missing | cases **5863**, deaths 2824, recovered 1318 | correct |
| 2026-08-29 | deaths 2911, recovered 1366, cases missing | cases **6041**, deaths 2911, recovered 1366 | correct |
| 2026-08-30 (the flagged artefact `39 / — / 6100`) | **cases 6100**, the value 39 discarded | cases **6100**, deaths 2950, recovered 1383, isolation 814 | **exactly correct** |

**One small revision, and it goes the *wrong* way for a right-truncation story.** 2026-08-25 confirmed deaths now read **2744**; the prior run read 2755 (−11, −0.4 %). `insp_parser_preferred_overrides` for 08-25 (n°103) gives 2744, so the combined CSV takes the parser-preferred value. This is a **downward** revision inside the late-August window, i.e. it *deepens* the late-August trough rather than filling it in. That is directly relevant to confounder #1 below: the trough was not an unfilled backlog.

Carried forward unchanged from prior runs (all outside the load-bearing windows or handled): **2026-08-06 is corrupt** as originally parsed and the mirror value 4120 is used; **2026-08-05** carries only investigations = 14673 (its `insp_gap_fallbacks` entry shows cases "1" / recovered "1" / isolation "10", plainly mislabelled, and is not used); **2026-08-07** is a grid-parse (4209 / 1916); 08-12 / 08-13 / 08-14 had deaths in the recovered slot and the CSV now carries the repaired values (4665/2184, 4727/2214, 4843/2272 with recovered blank); the **2026-07-22 dump** (+369 cases, +236 deaths in one day against neighbours of 50–125 and 32–51) is handled throughout by removing its excess over a normal day (369 − 93 = **276** cases; 236 − 45 = **191** deaths) from any window that spans it.

**No publication gap.** `insp_gap_fallbacks` ends at **n°107 = 2026-08-29**; the current-day `insp_fallback` is **n°114 = 2026-09-05**. Seven consecutive report numbers (107→114 inclusive is 8 numbers) for the eight consecutive days 08-29 → 09-05, with n°108 = 08-30 documented in the prior companion. The "gapless reporting week" rule adopted on 2026-08-18 (the rule that falsified the 2026-08-11 false turn) is **satisfied for the complete Mon–Sun week 24–30 Aug and for the Mon–Sat block 31 Aug–05 Sep**; only 09-06 is missing from the newest week, and it is a Sunday, the systematically lowest day (§4.1).

---

## 4. DRC — dynamics read, with arithmetic

All figures are differences of cumulative columns in `DRC_numerical_data_daily.csv`.

### 4.1 Daily confirmed-case increments, 08-16 → 09-05 (no gaps, no interpolation)

76, 84, 103, 82, 85, 83, 56, 70, 72, 57, 81, 69, 82, 96, 59, **86, 64, 92, 94, 86, 82**

By weekday over 08-17 → 09-05 (three cycles): Mon 84, 72, 86 → **80.7**; Tue 103, 57, 64 → 74.7; Wed 82, 81, 92 → 85.0; Thu 85, 69, 94 → 82.7; Fri 83, 82, 86 → 83.7; Sat 56, 96, 82 → 78.0; **Sun 70, 59 → 64.5**. Sunday is systematically ~19 % below the weekly mean — a real day-of-week effect, which is why all headline estimates use 7-day windows or Mon–Sat like-for-like blocks, never a raw partial week.

The two low days that produced last week's "decline" were **08-22 (+56)** and **08-25 (+57)**; the highest days since are **08-29 (+96), 09-03 (+94), 09-02 (+92)**. No day in the new block approaches a dump (07-22 was +369, 08-09 +172; the all-time single-day maximum outside dumps is 117 on 08-11). So the rebound is **not** a backlog dump.

### 4.2 Trailing-7 confirmed cases (= C(d) − C(d−7)) — the central evidence

| Ending | Arithmetic | per day |
|---|---|---|
| 08-16 | 5021 − 4381 = 640 | 91.4 |
| 08-17 | 5105 − 4449 = 656 | **93.7 ← series high** |
| 08-20 | 5375 − 4727 = 648 | 92.6 |
| 08-22 | 5514 − 4945 = 569 | 81.3 |
| 08-24 | 5656 − 5105 = 551 | 78.7 |
| 08-25 | 5713 − 5208 = 505 | 72.1 |
| 08-27 | 5863 − 5375 = 488 | 69.7 |
| 08-28 | 5945 − 5458 = 487 | **69.6 ← trough** |
| 08-29 | 6041 − 5514 = 527 | 75.3 |
| 08-30 | 6100 − 5584 = 516 | 73.7 |
| 08-31 | 6186 − 5656 = 530 | 75.7 |
| 09-01 | 6250 − 5713 = 537 | 76.7 |
| 09-02 | 6342 − 5794 = 548 | 78.3 |
| 09-03 | 6436 − 5863 = 573 | **81.9** |
| 09-04 | 6522 − 5945 = 577 | **82.4** |
| 09-05 | 6604 − 6041 = 563 | **80.4** |

The series is **U-shaped**: 93.7 (08-17) → 69.6 (08-28) → 80.4 (09-05). The prior run fitted a log-linear slope over 08-16 → 08-30 and obtained r = −0.028/day. That fit is now revealed as a fit through the descending limb of a trough.

**Log-linear slope, 15 points 08-22 → 09-05** (t = days from 08-22; t̄ = 7, Σ(t−t̄)² = **280**; Σ(t−t̄)·ln y = **+1.0103**): **r = +0.0036 /day**. Rt proxy = exp(0.0036 × 14) = **1.05**.
**Same, last 9 points 08-28 → 09-05** (t̄ = 4, Σ(t−t̄)² = **60**; Σ(t−t̄)·ln y = **+1.0923**): **r = +0.0182 /day**, Rt proxy = exp(0.255) = **1.29**. (Overlapping trailing-7 windows are strongly autocorrelated, so this is an upper bound on the rebound's steepness, not a growth estimate to be extrapolated.)

**Every value in this table is now mirror-sourced.** None depends on an interpolation or a repair.

### 4.3 Non-overlapping 7-day blocks — the artefact-free spine of the read

| Block (7 days, cumulative endpoints) | Arithmetic | per day |
|---|---|---|
| 08-01 → 08-08 | 4294 − 3748 = 546 | 78.0 |
| 08-08 → 08-15 | 4945 − 4294 = 651 | **93.0 ← peak block** |
| 08-15 → 08-22 | 5514 − 4945 = 569 | 81.3 |
| 08-22 → 08-29 | 6041 − 5514 = 527 | 75.3 |
| **08-29 → 09-05** | 6604 − 6041 = 563 | **80.4** |

Log-ratios: ln(93.0/78.0) = **+0.176**; ln(81.3/93.0) = **−0.134**; ln(75.3/81.3) = **−0.0767**; ln(80.4/75.3) = **+0.0655**. As daily r: **+0.0251, −0.0192, −0.0110, +0.0094**.

**The prior run's third-consecutive-negative-week trigger did not fire; the sign flipped instead.**

Mon–Sun weeks give the same answer: W 03–09 Aug = 4381 − 3802 = 579 → 82.7/day; W 10–16 Aug = 5021 − 4381 = 640 → **91.4/day (peak week)**; W 17–23 Aug = 5584 − 5021 = 563 → 80.4/day; W 24–30 Aug = 6100 − 5584 = 516 → 73.7/day; W 31 Aug–06 Sep *partial (6 of 7 days)* = 6604 − 6100 = 504 → **84.0/day**.

**Like-for-like Mon–Sat blocks, to remove the Sunday effect and the partial-week bias:** 03–08 Aug = 4294 − 3802 = 492 → 82.0/day; 10–15 Aug = 4945 − 4381 = 564 → 94.0/day; 17–22 Aug = 5514 − 5021 = 493 → 82.2/day; 24–29 Aug = 6041 − 5584 = 457 → 76.2/day; **31 Aug–05 Sep = 6604 − 6100 = 504 → 84.0/day**. Log-ratios +0.137, −0.138, −0.076, **+0.098**. The rebound survives the day-of-week correction.

### 4.4 Window-length structure — the signature of a plateau, not a peak

| Window | Arithmetic | r /day | Rt proxy |
|---|---|---|---|
| 1-week blocks | 80.4 vs 75.3 → ln(1.0677)/7 | **+0.0094** | 1.14 |
| 2-week | 08-22→09-05 = 1090/14 = 77.9 vs 08-08→08-22 = 1220/14 = 87.1 → ln(0.8944)/14 | **−0.0080** | 0.89 |
| 3-week | 08-15→09-05 = 1659/21 = 79.0 vs 07-25→08-15 = 1745/21 = 83.1 → ln(0.9507)/21 | **−0.0024** | 0.97 |
| 4-week | 08-08→09-05 = 2310/28 = 82.5 vs 07-11→08-08 = 2368/28 = 84.6, **dump-adjusted** 2092/28 = 74.7 → ln(1.1044)/28 | **+0.0036** | 1.05 |
| 15-day trailing-7 slope | §4.2 | **+0.0036** | 1.05 |

**Every window from one to four weeks now sits inside |r| < 0.010/day.** Last week the ordering was monotone by window length (short strongly negative, long positive) — the arithmetic signature of a recent peak. That ordering has **dissolved**: the signs now alternate (+, −, −, +) with tiny magnitudes. Alternating small signs across window lengths **is** the arithmetic signature of a flat curve with ~±10–15 % weekly noise. Doubling/halving time from the central 3-week estimate: ln2/0.0024 = **289 days** — operationally infinite. The peak week (10–16 Aug, 91.4/day) still stands ~12 % above the current level, so there is a shallow *net* downward tilt from the peak (ln(80.4/91.4)/21 = **−0.0061/day**, Rt ≈ 0.92), but nothing that qualifies as a sustained decline.

**Anchor regime = plateau at ~80 confirmed cases/day, with a shallow residual downward tilt from the mid-August peak and an upward wobble in the most recent week.** Rt proxy across estimators **0.89–1.14, centred ≈0.95–1.00**.

### 4.5 Deaths

Daily death increments 08-16 → 09-05: 53, 42, 56, 40, 41, 49, 36, 38, 35, 29, 42, 38, 38, 49, 39, **57, 32, 33, 23, 39, 41**.

**Non-overlapping 7-day death blocks:**

| Block | Arithmetic | per day |
|---|---|---|
| 08-01 → 08-08 | 1960 − 1657 = 303 | 43.3 |
| 08-08 → 08-15 | 2325 − 1960 = 365 | **52.1 ← peak block** |
| 08-15 → 08-22 | 2642 − 2325 = 317 | 45.3 |
| 08-22 → 08-29 | 2911 − 2642 = 269 | 38.4 |
| **08-29 → 09-05** | 3175 − 2911 = 264 | **37.7** |

Log-ratios **+0.185, −0.140, −0.165, −0.0184**; as daily r **+0.0264, −0.0200, −0.0236, −0.0026**. The last step is **essentially zero**: deaths have fallen 27.6 % from their peak block and then **flattened at ~38/day**.

**Trailing-7 deaths:** 45.3 (08-22), 43.1, 42.1, 38.3 (08-25), 38.6, 38.1, **36.6 (08-28, trough)**, 38.4, 38.6, 41.7 (08-31), **42.1 (09-01)**, 40.9, 38.7, 38.9, **37.7 (09-05)**. Same U-shape as cases, shallower.
**Log-linear slope, 15 points 08-22 → 09-05** (Σ(t−t̄)·ln y = **−1.5627**, Σ(t−t̄)² = **280**): **r = −0.00558 /day**; halving time ln2/0.00558 = **124 days**; Rt-equiv = exp(−0.078) = **0.92**.
**Last 9 points 08-28 → 09-05** (Σ = **+0.1439**, Σ(t−t̄)² = **60**): **r = +0.0024 /day** — flat.

Other death windows: **2-week** 08-22→09-05 = 533/14 = 38.1 vs 08-08→08-22 = 682/14 = 48.7 → ln(0.7823)/14 = **−0.0175/day**; **3-week** 08-15→09-05 = 850/21 = 40.5 vs 07-25→08-15 = 920/21 = 43.8 → ln(0.9247)/21 = **−0.0037/day**; **4-week** 08-08→09-05 = 1215/28 = 43.4 vs 07-11→08-08 = 1258/28 = 44.9 (dump-adjusted 1067/28 = 38.1) → ln(1.139)/28 = **+0.0047/day**.

**Read: deaths peaked in the week ending 08-15 at ~52/day, fell 27.6 % over two weeks, and have now been flat at 37.7–38.4/day for a full week (r = −0.0026/day). Deaths are one step *further* into the taper than cases** — consistent with the 1–3-week case-to-death lag operating on the cases that were still growing through mid-August — **but they are no longer declining.**

### 4.6 Corroborating series (semi-independent of the confirmed-case count)

- **Apparent CFR — the death-backfill gauge, now fully quiet and slightly reversing.** 47.02 % (08-15: 2325/4945) → 47.91 % (08-22: 2642/5514) → 48.19 % (08-29: 2911/6041) → **48.08 % (09-05: 3175/6604)**. Climb rate: 08-15→08-22 = 0.89 pt/7 d = **+0.127 pt/day**; 08-22→08-29 = 0.28 pt/7 d = **+0.040 pt/day**; 08-29→09-05 = −0.11 pt/7 d = **−0.016 pt/day**. **The backfill wave is exhausted and CFR has stabilised at ~48.1 %.** Two consequences: (i) the death series is now a clean transmission signal and its flatness must be read at face value; (ii) the channel that could have driven deaths artefactually *down* is also closed, so death `plateau`/`continued_trend` deserve more weight than a month ago.
- **A crude positivity proxy from the isolation stock.** No test-positivity series exists for DRC (see below), so confirmations per unit of isolation prevalence is the substitute. Isolation stock: 808 (08-22), 846, 792, 770, 843, 795, **896 (08-28, series high)**, 619 (08-29, outlier low), 814, 830, 869, 770, 738, 817, **851 (09-05)**. Seven-value window means: 08-22→08-28 = 5750/7 = **821.4**; 08-30→09-05 = 5689/7 = **812.7** — **flat** (−1.1 % over an 8-day centre gap → r = −0.0013/day). Confirmations per suspect-in-isolation: 69.6/821.4 = **0.0847/day** (week to 08-28) → 80.4/812.7 = **0.0989/day** (week to 09-05), i.e. **+16.8 %**, r = ln(1.168)/8 = **+0.0194/day**. **Last week this proxy was falling 21.6 %; this week it is rising 16.8 % on a flat suspect stock.** Read across three weeks: 0.1147/day (week to 08-21, mean isolation 766.4, trailing-7 87.9) → 0.0847 → 0.0989 — a shallow net decline (r ≈ −0.0099/day over 15 days) with a clear rebound in the last week. **A flat suspect pipeline with a rebounding confirmation yield is the opposite of a genuine transmission decline**; it is what a lab/reporting-throughput trough followed by catch-up looks like. This single reversal is the largest driver of the change in my read. Caveat unchanged: isolation stock is a prevalence measure confounded by length-of-stay and bed capacity, so this proxy is weak in both directions.
- **Unresolved pool** (cases − deaths − recovered): 1672 (08-22), 1756 (08-28), 1764 (08-29), 1770 (08-31), **1881 (09-05)**. Growth 08-29→09-05: 1764 → 1881 = +117/7 d, ratio 1.0663 → r = **+0.0092 /day**; over two weeks 1672 → 1881 → ln(1.125)/14 = **+0.0084 /day**. **Still growing at ~0.9 %/day, and now the largest it has ever been.** At 48.1 % apparent CFR the pool commits roughly **0.481 × 1881 ≈ 905 further deaths**. Resolution rate 08-29→09-05: deaths +264 and recoveries +182 = 446/7 = **63.7/day** against incidence **80.4/day** — resolution is 79 % of incidence, essentially unchanged from last week's 80 %. **The pool has not begun to turn over. This is the single strongest mechanical constraint against a steep death decline and the main reason death `peak_decline` is held below the case value at every horizon.**
- **Recoveries have picked up:** 1200 (08-22) → 1366 (08-29) = +166/7 = **23.7/day** → 1548 (09-05) = +182/7 = **26.0/day**, versus 21.2/day the week before. Recovered share 1548/6604 = **23.4 %** (from 22.3 %). Implied mean residence in the unresolved pool = 1881/63.7 ≈ **29.5 days**, still long for Ebola, so the recovered column probably lags and the "905 committed deaths" figure is soft in both directions. The reversal of the recoveries slowdown mildly weakens last week's "clinical capacity is strained" argument for a hard floor.
- **Investigation volume** (`national_suspected_cases_under_investigation`): mirror **still frozen at 13393 (08-04)**; the last value anywhere is 14673 (08-05), now **34 days stale**. The direct effort/yield decoupling test — the strongest artefact-vs-reality discriminator available — remains **retired**; the isolation-stock proxy above is its stand-in. What survives is the *level*: a ~14,700-deep backlog remains available for conversion into confirmations, a live `reacceleration` artefact channel I cannot monitor.
- **Suspected-case columns remain unusable.** `national_cumulative_suspected_cases` is non-monotone (…340 → 275 → 301 → 270) so despite its name it is a periodic count — **no test-positivity series is derivable for DRC**. `national_cumulative_suspected_deaths` is stale at 2026-07-11 (91).

### 4.7 Confounder assessment — DRC

1. **Was the late-August decline a reporting artefact?** **Yes, at least in large part — and this is now testable rather than speculative.** Three independent checks: (i) the cumulative values for 08-22, 08-24, 08-26, 08-28 are **byte-identical** to last week, so the trough was not an unfilled backlog awaiting revision (had it been, those values would have risen); (ii) the one revision that did occur, 08-25 deaths 2755 → **2744**, is *downward*, deepening the trough; (iii) the trough was concentrated in **two specific low days (+56 on 08-22, +57 on 08-25)** and reversed within a week without any dump-sized day. The most parsimonious reading is a genuine ~2-week dip in *confirmation throughput* (lab batching / reporting cadence) around late August, followed by catch-up at a rate the pipeline could absorb — i.e. a **level wobble, not a transmission inflection**. The methodological lesson: the "two consecutive negative weekly log-ratios + gapless week" trigger the prior run relied on was **not sufficient**; ±10–15 % weekly noise can manufacture two negative weeks. This run therefore requires slope evidence to survive **three** blocks and to be corroborated by the yield proxy before the anchor regime is re-labelled.
2. **Is the current level an under-ascertainment artefact in the other direction?** The suspect stock is flat (821 → 813) while confirmations rose 16.8 %, so yield is up. That could be (a) catch-up on a deferred lab queue — artefactual, and my leading reading; or (b) genuinely rising positivity — worse epidemiology. Both point away from a sustained decline; they differ only in whether the near future drifts back to ~75/day or pushes toward ~90/day. This ambiguity is why `plateau` + `continued_trend` together hold 0.71 of the mass at +1 while `reacceleration` gets 0.15.
3. **Right-truncation of the *newest* days.** The anchor (09-05) is **3 days** behind forecast_date — the shortest anchor lag of any run in this series (prior runs: 5, 7, 3, 4 days). The newest 2–3 days could still be understated, which if anything means the current level is **understated**, biasing against `peak_decline` rather than towards it.
4. **Dump risk remains open.** Two documented catch-up dumps in seven weeks (07-22 **+369 cases / +236 deaths**; 08-09 **+172 / +95**). A third would print as `reacceleration` on both metrics without any transmission change. Together with the ~14,700 convertible investigation backlog this is the dominant contributor to `reacceleration` ≈ 0.14–0.15.
5. **Death backfill is spent** (CFR climb +0.127 → +0.040 → **−0.016 pt/day**). The death series can now be read at face value in both directions; the reverse channel (a reconciliation dump printing as death `reacceleration`) stays open but is quieter than a month ago, so death `reacceleration` is set **at or just below** the case value rather than above it, reversing last week's ordering.
6. **Data quality is at its best.** No mislabelled or corrupt rows in the new block; three prior forced repairs validated to within 1 case; report numbering n°107 (08-29) → n°114 (09-05) gapless; `outdated_INSP_reports.csv` unchanged for a fourth run, so no large retrospective revision is in flight. The residual weakness is *coverage* (no onset-date curve, no health-zone breakdown, no tests-performed series), not *fidelity*.
7. **Day-of-week structure is real and must not be mistaken for a turn.** Sundays average 64.5 vs ~80 overall. A forecast anchored on a Sunday week-ending will systematically look like a dip; all estimates here use 7-day windows or Mon–Sat blocks.
8. **No onset-date curve, no geographic granularity.** I cannot distinguish intensification in existing zones from extension into new ones, nor convert reporting-date to onset-date counts. Onset curves typically turn 1–2 weeks *before* reporting curves; if the reporting curve is flat, the onset curve may already be tilting down — which supports `peak_decline` at +3/+4. Conversely, extension into a fresh health zone is invisible until it prints as `reacceleration`.

### 4.8 Framing: what "now" is, and what therefore counts as change

> **Anchor regime = plateau.** Trailing-7 confirmed cases **80.4/day (09-05, mirror)**; non-overlapping blocks 93.0 → 81.3 → 75.3 → **80.4**; all windows 1–4 weeks inside **|r| < 0.010/day** (+0.0094, −0.0080, −0.0024, +0.0036); Rt proxy **0.89–1.14, centred ≈0.95–1.00**; a shallow net tilt of **−0.0061/day** from the 10–16 Aug peak week (−12 % in level). Deaths **37.7/day (09-05)**, flat for a week (r = −0.0026/day), 27.6 % below their peak block, 2-week r = −0.0175/day.

This is a **downgrade** of last week's "decline" label, not a return to the "growth" label of a month ago. The honest description is: *the epidemic peaked in mid-August, gave back ~12–28 % of its peak level over the following fortnight, and has since been running flat.*

Because the anchor is a plateau, the four regimes are operationalised as follows (trailing-7 daily confirmed-case rate and its slope at the horizon, measured over a gapless week):

| Regime | Operational band at the horizon |
|---|---|
| `continued_trend` | the plateau-with-shallow-tilt persists: trailing-7 in ~**70–92/day** with sustained r in roughly (−0.012, +0.010)/day. Includes the current ±10–15 % weekly wobble, and includes a slow continued taper at the observed −0.002 to −0.008/day |
| `plateau` | the residual downward tilt is **lost** and the curve pins hard flat: \|r\| ≤ ~0.002/day sustained with trailing-7 held in ~**76–86/day** — a stalled epidemic on a persistent floor, a genuine and distinct Ebola state and the natural end-state of multi-chain transmission in an insecure setting |
| `peak_decline` | the plateau **breaks downward** into sustained decline: r < ~−0.015/day, trailing-7 below ~**65/day** at +1/+2, ~**55/day** at +3, ~**48/day** at +4, surviving a complete gapless week |
| `reacceleration` | the plateau **breaks upward**: sustained r > ~+0.012/day, trailing-7 back above ~**95/day** (above the mid-August series high), whether from renewed transmission, geographic extension, or a backlog/reconciliation dump printing as a surge |

**Stated sensitivity, not buried.** `continued_trend` and `plateau` are close neighbours under a plateau anchor — they are separated only by whether the residual −0.002 to −0.008/day tilt survives, which is smaller than the spread across my own estimators. Their **sum** (**0.71 / 0.65 / 0.62 / 0.58** on cases) is far more robust than either alone, and a reader who merges them would read DRC `any_substantial_change` as **0.29 / 0.35 / 0.38 / 0.42** on cases. The other robust quantities: **P(clear break, either direction)** = `peak_decline` + `reacceleration` = **0.29 / 0.35 / 0.38 / 0.42** on cases, and **P(net downward)** = `peak_decline` alone = 0.14 / 0.20 / 0.24 / 0.28 versus **P(net upward)** = 0.15 / 0.15 / 0.14 / 0.14. Downward becomes the more likely break from +2 onward.

### 4.9 Balance of forces — DRC

**Toward the plateau persisting (`continued_trend`, modal at every horizon):** four consecutive weekly blocks inside a 75–93/day band (93.0, 81.3, 75.3, 80.4) with no window from 1 to 4 weeks outside |r| < 0.010/day; the demonstrated ±10–15 % weekly reporting noise, which means a single week's move in either direction is more likely wobble than regime change and, under the net-endpoint rule, reverts to `continued_trend`; the suspect stock flat at ~813 and the isolation series showing no directional trend; the unresolved pool still growing at +0.9 %/day, which sustains a steady stream of both deaths and recoveries; a 3-day anchor lag, so the current level is well measured; and the plain base rate that an epidemic measured at Rt ≈ 1.0 over four weeks most often still reads Rt ≈ 1.0 one to four weeks later.

**Toward a hard floor (`plateau`, 0.18 → 0.20):** the mechanism is specific. **Bundibugyo virus has no licensed vaccine or therapeutic** (Ervebo and the licensed monoclonals are Zaire-specific — a qualitative judgement, explicitly **not** an in-repo number), so the abrupt ring-vaccination-driven collapses seen in recent EBOV outbreaks are unavailable; control must come from case-finding, isolation and burial practice alone. Multi-chain Ebola epidemics in insecure, mobile settings characteristically decelerate onto a floor of hard-to-reach chains and **sit there for months**. The ~14,700-deep investigation backlog (unmonitorable for 34 days) and the record 1,881-case unresolved pool both argue there is plenty of unfinished business to keep incidence pinned. `plateau` rises only slightly with lead time because the anchor is already nearly flat, so the increment `plateau` adds over `continued_trend` is small at every horizon.

**Toward a downward break (`peak_decline`, 0.14 → 0.28):** the mid-August peak (91.4–94/day) has not been re-approached in three weeks; the level is 12 % below it and deaths are 27.6 % below theirs; the 2-week and 3-week case windows are both negative; recoveries have re-accelerated (21.2 → 23.7 → 26.0/day), so clinical throughput is improving rather than saturating; ~6,600 confirmed cases imply real susceptible depletion and behaviour change in the index health zones; ~4 months of accumulated response effort; and the onset-date curve, which I cannot see, typically turns 1–2 weeks ahead of the reporting curve, so the true state may already be tilting down. Restrained at +1 (0.14) because 80.4/day must fall below ~65/day within 8 days *and* survive a gapless week; rising steeply to +4 (0.28) where a 29-day lead makes r ≈ −0.015/day mechanically sufficient and where the "flat forever" alternative gets progressively less plausible. From +2 onward this is the **most likely single break direction**.

**Toward an upward break (`reacceleration`, 0.15 → 0.14, near-flat):** the most recent week is **up 6.8 %** on a like-for-like basis and the 9-day trailing-7 slope is +1.8 %/day, which extrapolated for another 8 days reaches ~93/day — the old series high; confirmation yield per suspect is up 16.8 % on a flat suspect stock; the ~14,700 convertible investigation backlog with its monitoring column frozen 34 days; two documented dump precedents in seven weeks, either of which would print as a surge; geographic extension invisible in a national-only series; and possible response relaxation after the (premature) "decline" narrative. Held near-flat across horizons rather than decaying, because the artefactual channels do not weaken with lead time while the genuine-resurgence channel slowly strengthens; nudged down marginally at +3/+4 as the current catch-up bounce washes out of the windows.

**Resulting DRC-cases allocation.** `continued_trend` **0.53 → 0.46 → 0.42 → 0.38**: modal throughout, highest at +1 where 8 days is short relative to the observed noise. `plateau` **0.18 → 0.19 → 0.20 → 0.20**: a modest, slowly rising increment over `continued_trend`. `peak_decline` **0.14 → 0.20 → 0.24 → 0.28**: rising with lead time, overtaking `reacceleration` from +2. `reacceleration` **0.15 → 0.15 → 0.14 → 0.14**: near-flat, artefact-dominated. `any_substantial_change` **0.47 / 0.54 / 0.58 / 0.62`.

**DRC deaths** carry uniformly **lower** change probability than cases at the same horizon (**0.42 / 0.49 / 0.54 / 0.59** vs **0.47 / 0.54 / 0.58 / 0.62**), respecting the case-to-death lag. Specific reasoning: (i) deaths are already one step further into the taper than cases (27.6 % below peak vs 12 %) and have a **committed** flat-to-slightly-down trajectory through mid-September from the 1,881-case pool, so death `continued_trend` is higher than the case value at every horizon — the pool guarantees ~63.7 resolutions/day for weeks regardless of what transmission does now; (ii) that same pool, **still growing at +0.9 %/day and committing ~905 further deaths at 48.1 % CFR**, mechanically resists a *steeper* death decline, so death `peak_decline` (0.11 → 0.25) sits below the case value at every horizon; (iii) death `plateau` (0.17 → 0.21) is close to the case value because deaths have already been flat for a full week at 37.7–38.4/day — for deaths the hard-floor state is the nearer neighbour; (iv) death `reacceleration` (0.14 → 0.13) is set **at or just below** the case value, reversing last week's ordering, because the CFR-reconciliation channel that used to make deaths *more* dump-prone has gone quiet (CFR climb now −0.016 pt/day).

---

## 5. Uganda — dynamics read, with arithmetic

### 5.0 A sixth consecutive run with no new dated data

`numerical_data_uganda_cases.csv` is byte-unchanged: 66 rows, ending 2026-07-28. `numerical_data_uganda_numerical_values.csv` is byte-identical to the prior run, including `total_persons_tested` = **3525** — a **second consecutive freeze**, firing the prior run's leading indicator #10 ("a third consecutive freeze ⇒ raise `reacceleration` by ~0.02"; this is the second freeze of the value, i.e. the third run with no new snapshot row). `dashboard_updated_relative` has moved "35 days ago" → **"Updated 42 days ago"**.

The one-off +1043-test increment observed two runs ago (2482 → 3525, cumulative positivity falling 0.81 % → 0.57 %) has not been followed by any further increment. Uganda is **effectively unmonitored** at forecast_date, and the confidence in its zeros rests on elapsed-time and resolved-case arithmetic rather than on current surveillance output.

### 5.1 Cases

Cumulative = 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days** in the dated series, and the live cumulative of 20 (re-stamped onto the 07-28 row) implies the zero run continues to at least 07-28. Weekly new cases: week ending 06-21 = 20 − 19 = **1**; every Mon–Sun week from 22 Jun through 30 Aug = **0**. r is not estimable from a run of zeros.

**Elapsed-time arithmetic, which needs no dashboard refresh:** last case confirmed **2026-06-21**; forecast_date 2026-09-08 is 9 (remainder of June) + 31 (July) + 31 (August) + 8 = **79 days** later. At a ~14-day generation interval that is 79/14 = **5.6 generation intervals** with no descendant, consistent with in-country **Rt ≈ 0**. It is **58 days beyond** the maximum ~21-day incubation period and **37 days past** the 42-day two-incubation-period clock from last confirmation (which expired 2026-08-02).

Corroborating snapshot indicators (all unchanged): `active_contacts_under_follow_up` = **0**; contacts completed 821 / listed 831 = **98.8 %** cleared; `current_admissions` = **0**; alerts verified 594 / total 604 = **98.3 %** worked; 18 recoveries + 2 deaths = 20 = **all cases resolved**. Cumulative positivity 20/3525 = **0.57 %**. **Read: quiescent; the chain is interrupted.**

A formal end-of-outbreak declaration inside the window would be **administrative, not a curve-shape change**, and is scored `continued_trend`.

### 5.2 Deaths

`cumulative_deaths` = **2** against 20 cases (CFR 2/20 = **10 %**) and 18 recoveries — **zero unresolved cases** that could yield a further death. A new Uganda death requires a new infection first, then a further ~1–3 weeks. **Read: flat with no pipeline whatsoever.**

### 5.3 Confounders — Uganda

- **The anchor is 47–68 days ahead of the horizons**, versus 8–29 days for DRC. A newly detected Uganda case could already exist unpublished at forecast_date; the dashboard has not moved in 42 days.
- **Testing counter frozen at 3525 for a second run.** 3525 cumulative tests is a modest denominator, and with active contacts at 0 and 98.8 % of contacts discharged, the contact-tracing apparatus that produced June's zeros is largely stood down. A low-level missed chain would be harder to see now than in June. This is the main reason `reacceleration` is not floored near zero.
- **Importation hazard: substantial, and this week rising rather than falling.** 15 of 20 Uganda cases were imported (local:imported = 5:15) and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) documents heavy cross-border movement. DRC trailing-7 incidence has moved **69.6/day (08-28, last run's anchor) → 80.4/day (09-05)**, i.e. per-day importation pressure is **~16 % higher** than at the last run, reversing last week's ~26 % downward force. It remains ~14 % below the mid-August peak of 93.7/day. Net: a mild upward force on Uganda `reacceleration`, which together with 7 days of extra lead just offsets 7 more days of accumulated quiescence.
- **Definitional care at exactly zero.** `plateau` ("levelled off relative to now") is near-degenerate with `continued_trend` at zero, so I reserve it for a distinct real state: **sporadic low-level non-zero incidence** — an isolated importation or two establishing a flat non-zero floor without sustained onward transmission. `peak_decline` is near-impossible below zero (a small cluster stamped out within the window nets to `plateau` under the endpoint rule), so it is held at a **0.01** floor rather than 0.00.

### 5.4 Balance of forces — Uganda

Quiescence is now very well established: 0 active contacts, 0 admissions, all 20 cases resolved, **79 days ≈ 5.6 generation intervals** since the last confirmation, 98.8 % of contacts through 21-day follow-up, the 42-day clock expired 37 days ago, cumulative positivity 0.57 %. `continued_trend` is strongly modal at **0.87 / 0.85 / 0.83 / 0.81**.

Compared **per unit lead time** with the prior run (0.86 at lead 47, 0.84 at lead 54 → now 0.87 at lead 47, 0.85 at lead 54), this is a marginal *increase* in confidence: 7 more days of elapsed quiescence slightly outweigh the 16 % rise in DRC importation pressure, the second testing freeze and the 42-day-stale dashboard. The absolute numbers still decay across horizons because the leads are longer (47–68 days).

The only meaningful change channel is `reacceleration` (**0.07 / 0.08 / 0.10 / 0.12**), and it remains almost entirely **exogenous**: re-importation from a large, no-longer-declining DRC epidemic across a busy border, plus reduced contact-tracing sensitivity. It stays modest because importation of a *case* is considerably more likely than **renewed sustained transmission**, and only the latter qualifies. `plateau` gets **0.05–0.06** (the sporadic-importation floor), `peak_decline` **0.01**.

**Uganda deaths** are held strictly and substantially below cases (**0.03 / 0.05 / 0.07 / 0.10** vs 0.13 / 0.15 / 0.17 / 0.19): with **zero unresolved cases**, a death-curve change needs a new infection *plus* the 1–3-week case-to-death lag, which consumes most of even the 47-day +1 lead. Death `reacceleration` starts at 0.01 and reaches only 0.07 by +4.

---

## 6. Leading indicators to watch (would move this forecast most)

1. **The complete Mon–Sun week 07–13 Sep, and specifically whether the 08-29→09-05 block rate of 80.4/day is confirmed or exceeded.** A third consecutive weekly block in **75–85/day** ⇒ plateau entrenched; move ~0.05 from `peak_decline` into `plateau`/`continued_trend`. A block **below ~65/day** ⇒ the downward break has begun; move decisively into `peak_decline`. A block **above ~95/day** ⇒ upward break; move into `reacceleration`. Any single day > ~250 is a reconciliation dump, **not** a turn (precedents 07-22 +369, 08-09 +172).
2. **Isolation prevalence (851 at 09-05; window mean flat at ~813) paired with confirmation yield (0.0989/day, up 16.8 %).** The pivotal ambiguity, and the indicator that flipped my read this week. Yield continuing to rise on a flat stock ⇒ the late-August trough was throughput, and the "true" level is ~85–90/day ⇒ raise `reacceleration`. Yield falling back toward ~0.085/day with the stock holding ⇒ the taper is resuming ⇒ raise `peak_decline`. Stock falling below ~700 *alongside* falling confirmations ⇒ effort winding down, decline partly artefactual ⇒ raise `plateau`.
3. **Unresolved pool (1881 at 09-05, +0.9 %/day; resolution 79 % of incidence).** The pool must **stop growing** before a steep death decline is possible. A pool that flattens or falls at the next run would justify raising death `peak_decline` at +2/+3 by ~0.05–0.08 and is the single best early warning on the death side.
4. **Apparent CFR (48.08 %, climb now −0.016 pt/day).** Holding flat ⇒ deaths remain a clean transmission signal and their −0.0026/day can be taken at face value. A renewed steep climb ⇒ backfill resumed ⇒ raise death `reacceleration` and discount death signals in both directions.
5. **Weekly block log-ratio trajectory.** Cases **+0.176 → −0.134 → −0.077 → +0.066**; deaths **+0.185 → −0.140 → −0.165 → −0.018**. A negative case ratio next week *plus* a negative death ratio ⇒ the taper resumed and last week's bounce was catch-up; a second consecutive positive case ratio ⇒ genuine re-acceleration.
6. **Whether `national_suspected_cases_under_investigation` (13393 at 08-04, now 34 days stale) and `national_cumulative_suspected_cases` resume.** If the mirror restores these, the effort/yield decoupling test — the strongest artefact-vs-reality discriminator available — becomes usable again and would largely settle indicator 2.
7. **Recoveries (26.0/day, up from 23.7 and 21.2) and recovered share (23.4 %).** Continued acceleration argues clinical throughput is improving and supports `peak_decline` over `plateau`; a renewed slowdown flips that.
8. **Further entries in `outdated_INSP_reports.csv`** (still 3 for a fourth run) — any new supersession means a retrospective revision is in flight and the recent block is unsafe.
9. **Whether 09-06 (Sunday, expected n°115) prints low (~60–75) or high.** A Sunday above ~85 would be the first break in the day-of-week pattern and would strengthen `reacceleration`.
10. **Uganda: any non-zero `new_confirmed_cases`; `total_persons_tested` moving off 3525; `active_contacts_under_follow_up` off 0; `dashboard_as_of_date` advancing past 2026-07-28.** One new case ⇒ move mass from `continued_trend` to `plateau`; a second-generation *local* case ⇒ move decisively to `reacceleration`. Tests resuming with cases held at 20 ⇒ lower `reacceleration` by ~0.02; a further freeze ⇒ raise it by ~0.02.

---

## 7. Prior-vs-now delta (what changed and why)

| Cell | Prior (2026-09-01) | Now (2026-09-08) | Driver |
|---|---|---|---|
| DRC anchor | 2026-08-28, 5945 / 2862 (mirror) | **2026-09-05, 6604 / 3175 (mirror)** | Mirror advanced 8 days; 08-23/27/29 case values supplied and 08-30 repaired, all confirming the prior run's forced repairs (08-30 = 6100 exactly, 08-23 off by 1) |
| DRC case regime | "declining: trailing-7 93.7 → 69.6/day, r −0.028/day, Rt ≈ 0.68, halving ≈ 25 d" | **"plateau: trailing-7 80.4/day; blocks 93.0 → 81.3 → 75.3 → 80.4; all 1–4-week windows \|r\| < 0.010/day; Rt ≈ 0.95–1.00"** | The trailing-7 trough (69.6, 08-28) reversed to 80.4; the third weekly log-ratio came in **+0.066**, not negative; the monotone window-length ordering that signalled a peak has dissolved into alternating small signs |
| DRC cases `continued_trend` | 0.55 / 0.48 / 0.42 / 0.38 (meaning "the decline persists") | **0.53 / 0.46 / 0.42 / 0.38** (meaning "**the plateau persists**") | Numerically almost unchanged but the referent regime changed from decline to plateau; the numbers are not comparable without that relabelling |
| DRC cases `plateau` | 0.22 / 0.24 / 0.26 / 0.27 ("the decline stalls") | **0.18 / 0.19 / 0.20 / 0.20** ("the residual tilt is lost; hard floor") | The stall *happened*; forward-looking `plateau` is now only a small increment beyond `continued_trend`, so it loses mass to the two break regimes |
| DRC cases `peak_decline` | 0.10 / 0.15 / 0.19 / 0.22 | **0.14 / 0.20 / 0.24 / 0.28** | Raised: the bar is now "break the plateau downward" (r < −0.015/day from ~0) rather than "steepen beyond −0.028/day", a materially easier and more plausible transition, and the 2–3-week windows still tilt down |
| DRC cases `reacceleration` | 0.13 flat | **0.15 / 0.15 / 0.14 / 0.14** | Raised at short horizons: the most recent week is up 6.8 % like-for-like, the 9-day trailing-7 slope is +1.8 %/day, and yield per suspect rose 16.8 % on a flat suspect stock |
| DRC cases `any_substantial_change` | 0.45 / 0.52 / 0.58 / 0.62 | **0.47 / 0.54 / 0.58 / 0.62** | Marginally up: a plateau is a less stable reference state than a running decline, so a break either way is slightly likelier — but most of the change is *internal reallocation* between regimes, not a change in the aggregate |
| DRC deaths `any_substantial_change` | 0.40 / 0.47 / 0.53 / 0.58 | **0.42 / 0.49 / 0.54 / 0.59** | Same relabelling; deaths have flattened (last block −1.8 %) so their reference state is also a plateau; CFR climb turning slightly negative confirms backfill is spent |
| DRC deaths `reacceleration` vs cases | held *above* cases at +1 (0.14 vs 0.13) | **at/just below cases (0.14 vs 0.15; 0.13 vs 0.14 at +3/+4)** | Reversed: the CFR-reconciliation channel that made deaths more dump-prone has gone quiet (climb +0.040 → −0.016 pt/day) |
| Uganda cases | 0.12 / 0.14 / 0.16 / 0.18 (leads 40–61) | **0.13 / 0.15 / 0.17 / 0.19** (leads 47–68) | Slightly *lower per unit lead*: +7 days quiescence (79 d ≈ 5.6 generations) against a ~16 % rise in DRC importation pressure and a second testing freeze |
| Uganda deaths | 0.03 / 0.05 / 0.07 / 0.09 | **0.03 / 0.05 / 0.07 / 0.10** | Essentially unchanged; still zero unresolved cases ⇒ no death pipeline at all; +4 nudged up by the longer 68-day lead |

**Methodological note — the lesson of this run.** The prior run escalated to a decline on a trigger it had pre-committed to ("a second consecutive negative weekly log-ratio", plus a gapless week, plus mirror sourcing, plus three agreeing slope estimators). That trigger fired and was **wrong**: the third block came in positive. Two negative weekly log-ratios are inside the noise band of a series with ±10–15 % weekly reporting variance and a documented ~19 % day-of-week effect. The three "independent" slope estimators were not independent — all were fits through the same descending limb of a two-week trough. This run therefore adopts a stricter standard: **a regime relabel requires three consecutive same-sign non-overlapping weekly blocks, corroboration from the yield-per-suspect proxy moving the same way, and a 2-week *and* 3-week window agreeing in sign.** None of those conditions is met for a decline today, and none is met for growth either — hence `plateau`.

---

## 8. Key uncertainties

- **Whether the late-August trough was throughput or transmission is not fully resolved.** My reading (throughput, with early-September catch-up) rests on: no upward revision of the trough values, one *downward* revision inside it, the trough concentrated in two specific low days, and yield per suspect reversing from −21.6 % to +16.8 % on a flat suspect stock. That is a coherent story but it is inferential. If instead the trough was real transmission decline and the rebound is a genuine new push, `reacceleration` at 0.14–0.15 is too low.
- **`continued_trend` versus `plateau` is a near-degenerate boundary** under a plateau anchor, separated by ~0.006/day — smaller than the spread across my estimators. Their **sum** (0.71 / 0.65 / 0.62 / 0.58 on cases) is the robust quantity; a reader who merges them reads DRC `any_substantial_change` as 0.29 / 0.35 / 0.38 / 0.42.
- **Effort vs transmission still cannot be tested directly.** `national_suspected_cases_under_investigation` has been frozen 34 days. The isolation-stock yield proxy is confounded by length-of-stay and bed capacity and has now pointed in **three different directions in three weeks** (0.1147 → 0.0847 → 0.0989 confirmations per suspect per day). It is load-bearing evidence and it is weak evidence.
- **The unresolved pool is at a record 1,881 and still growing** (+0.9 %/day, ~905 committed deaths at 48.1 % CFR), with implied ~29.5-day mean residence suggesting the recovered column lags. This caps death `peak_decline` below cases at every horizon, but it also means the death series could stay elevated for weeks after transmission falls — a channel that would make deaths look like `continued_trend` even during a genuine case decline.
- **Reporting noise is now quantified and it is large:** ±10–15 % week-over-week and a ~19 % Sunday deficit. Any single-week move within that band is not evidence of a turn. This is the main reason `continued_trend` stays modal at +1 despite the visible upward wobble.
- **Dump risk.** Two documented catch-up dumps in seven weeks and a ~14,700-deep convertible backlog. A third dump would print as `reacceleration` on both metrics with no transmission change.
- **No onset-date curve, no geographic granularity, no tests-performed series, no DRC positivity series.** Onset curves typically turn 1–2 weeks before reporting curves, so the true state may already be tilting down and `peak_decline` at +3/+4 may be too low. Conversely, extension into a new health zone is invisible until it prints as `reacceleration`.
- **Uganda's dated series is six runs stale** and the one live field that moved two runs ago has stayed frozen. The 0.81–0.87 `continued_trend` rests on elapsed-time and resolved-case arithmetic, not on current surveillance output.
- **Uganda's 42-day clock expired 37 days ago.** A formal declaration inside the window may remove Uganda from scope on future runs; that is administrative, not a regime change, and is scored `continued_trend` here.

---

## 9. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 16 cells: DRC cases 0.53+0.47, 0.46+0.54, 0.42+0.58, 0.38+0.62; DRC deaths 0.58+0.42, 0.51+0.49, 0.46+0.54, 0.41+0.59; Uganda cases 0.87+0.13, 0.85+0.15, 0.83+0.17, 0.81+0.19; Uganda deaths 0.97+0.03, 0.95+0.05, 0.93+0.07, 0.90+0.10. **All = 1.00** ✓
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: DRC cases 0.18+0.14+0.15=0.47, 0.19+0.20+0.15=0.54, 0.20+0.24+0.14=0.58, 0.20+0.28+0.14=0.62 ✓; DRC deaths 0.17+0.11+0.14=0.42, 0.19+0.16+0.14=0.49, 0.20+0.21+0.13=0.54, 0.21+0.25+0.13=0.59 ✓; Uganda cases 0.05+0.01+0.07=0.13, 0.06+0.01+0.08=0.15, 0.06+0.01+0.10=0.17, 0.06+0.01+0.12=0.19 ✓; Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.02=0.05, 0.02+0.01+0.04=0.07, 0.02+0.01+0.07=0.10 ✓
- **Deaths change ≤ cases change at each horizon:** DRC 0.42≤0.47, 0.49≤0.54, 0.54≤0.58, 0.59≤0.62 ✓; Uganda 0.03≤0.13, 0.05≤0.15, 0.07≤0.17, 0.10≤0.19 ✓
- All probabilities in [0,1]; **no 0.00 and no 1.00 anywhere** ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; **no monotonicity imposed** — DRC cases `reacceleration` is flat then *falls* (0.15, 0.15, 0.14, 0.14) while `peak_decline` rises; DRC cases `plateau` is nearly flat where last week it rose; DRC deaths `reacceleration` falls across horizons ✓
- Row count: 2 metrics × 5 events × 4 horizons = **40 per country** × 2 countries = **80 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Anchors and leads: DRC **2026-09-05** (6604 cases / 3175 deaths, INRB-UMIE mirror, `latest_date` 2026-09-05), `days_from_anchor` 8/15/22/29; Uganda **2026-07-28** (20 cases / 2 deaths), 47/54/61/68 ✓
- Horizon week-endings are Sundays (verified from `dashboard_as_of_text` "Tuesday, 28 July 2026" plus `dashboard_updated_relative` "Updated 42 days ago" ⇒ 2026-09-08 is a Tuesday; corroborated by 08-23 and 08-30 being the low days of their weeks): **2026-09-13 / 09-20 / 09-27 / 10-04**, all on/after forecast_date (09-06 is the last Sunday *before* it and is excluded) ✓
- **Data-quality status flagged (§3):** the new block 08-31 → 09-05 required **no repairs** (all four core columns present and monotone); the prior run's forced repairs of 08-23 / 08-27 / 08-29 / 08-30 are all **confirmed by the mirror** (08-30 cases = 6100 exactly; 08-23 interpolation off by 1 case); one small downward revision at 08-25 deaths (2755 → 2744) is noted and *deepens* the late-August trough; 2026-07-22 remains a dump and is excess-adjusted (−276 cases, −191 deaths) wherever a window spans it; report numbering n°107 (08-29) → n°114 (09-05) is gapless ✓
- **Apparent-turn artefact explicitly flagged:** last week's apparent peak-and-decline is reassessed here as a **~2-week reporting/throughput trough followed by catch-up**, not a transmission inflection — see §4.7.1 and §7 ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `reasoning/2026-09-01_turning-point-forecast.md` (used only for n°108 = 08-30 and for the prior probability set). The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §4.9 ✓
