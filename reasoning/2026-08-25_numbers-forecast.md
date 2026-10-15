# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-25 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-08-25.csv`
**Prior companion:** `reasoning/2026-08-18_numbers-forecast.md` + `forecasts/numbers/2026-08-18.csv` (used as a prior and scored in §3, not copied). **Headline change: two consecutive gap-free weeks now show reported DRC incidence plateauing at ~600 confirmed cases/week, so the central path is revised down from "continued decelerating growth" to "plateau with mild decay."**

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-08-22** (92 rows); also recovered, suspected-in-isolation, suspected-under-investigation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now run to **2026-08-20**: cases `latest_value` **5375**, deaths **2557**, recovered **1167**, isolation **737**. Suspected cases and under-investigation still stop at **2026-08-04** (270; 13393); suspected deaths at 2026-07-11 (91). `insp_fallback` = **2026-08-22** (SitRep N°100), `grid_indicators_found` = cases + recovered only. `insp_gap_fallbacks` add 08-16 (N°94), 08-18 (N°96), 08-21 (N°99), 08-22 (N°100) — each with only **two** grid indicators found, which is exactly why their column labels are unreliable (§4) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (series end unchanged for a fourth week) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and 2026-07-28. **New this week:** the 07-28 row now differs from 07-21 in one field — `total_persons_tested` **2482 → 3525**. The other 15 fields are still identical |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28` ("Tuesday, 28 July 2026"), `case_series_end = 2026-07-28`, `case_series_rows = 66`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 3525`, **`dashboard_updated_relative = "Updated 28 days ago"`** (21 → 28 since last week) |
| `data/processed/outdated_INSP_reports.csv` | Housekeeping only (superseded SitRep PDFs); no numbers used |
| `forecasts/numbers/2026-08-18.csv` | Prior forecast, scored in §3 |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Absent from the repo** (metadata shows `downloaded_this_run: false`, `used_local_cache: false`), so the curated series could only be inspected via the metadata `latest_date` / `latest_value` fields and the merged combined CSV |

Still **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text). Every number below is arithmetic on the two numeric series. Sole authority per country — INSP (the DRC national MoH institute) for DRC, Uganda MoH dashboard for Uganda — so there are no inter-organisation conflicts to reconcile. The one *within*-INSP conflict (curated GitHub series vs direct SitRep scrape) is resolved in §4 and, critically, **this week the anchor sits on a date covered by the curated series, so it needs no inference at all.**

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `..._confirmed_deaths` for DRC; `cumulative_confirmed_cases` / `cumulative_deaths` for Uganda). Suspected cases/deaths are **not** included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large epidemic, now plateauing in reported terms) and Uganda (cross-border chain: 15 imported + **5 local** cases, i.e. a genuine transmission chain, not medevac-only; contained-but-not-closed, so it still counts).

**Week-ending verification (arithmetic redone from scratch).** 2000-01-01 was a Saturday. 2000→2026 = 26×365 + 7 leap days (2000, 04, 08, 12, 16, 20, 24) = 9497 days; 9497 = 7×1356 + 5, so Saturday + 5 = **Thursday** → 2026-01-01 is a Thursday. Day-of-year: an August date = 212 + day; a September date = 243 + day; a July date = 181 + day. Weekday = Thursday + ((doy − 1) mod 7).
- 2026-08-25 → doy 237; 236 mod 7 = 5 → **Tuesday** (forecast_date).
- 2026-08-20 → doy 232; 231 mod 7 = 0 → **Thursday** (DRC anchor).
- 2026-07-28 → doy 209; 208 mod 7 = 5 → **Tuesday** — matches the metadata string "Tuesday, 28 July 2026" ✔ (independent confirmation of the whole weekday scheme).
- 2026-08-30 → doy 242; 241 mod 7 = 3 → **Sunday** ✔
- 2026-09-06 → doy 249; 248 mod 7 = 3 → **Sunday** ✔
- 2026-09-13 → doy 256; 255 mod 7 = 3 → **Sunday** ✔
- 2026-09-20 → doy 263; 262 mod 7 = 3 → **Sunday** ✔

So the next four **Sunday** week-endings on/after forecast_date are **2026-08-30, 09-06, 09-13, 09-20**. (2026-08-23 was last week's +1 and is now in the past, so it drops out.)

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-20** | **5375** | **2557** | `DRC_numerical_data_daily.csv` row 2026-08-20, **dual-sourced**: identical to the curated GitHub series' `latest_value` for both cases (5375) and deaths (2557) in the metadata. No column inference, no transposition correction |
| Uganda | **2026-07-28** | **20** | **2** | Uganda snapshot CSV row 2026-07-28 + cases CSV last row + metadata |

I deliberately did **not** anchor on the freshest rows. 2026-08-22 is a Saturday and would have given the tidy 8/15/22/29 day offsets, but its cases value was not extracted at all and its deaths value sits in the wrong column (§4). 2026-08-20 is the last date on which **both** metrics are directly observed, correctly labelled, and confirmed by the authoritative curated pipeline. Freshness is worth less than not having to guess.

`days_from_anchor` (by day-of-year subtraction): DRC 242−232 = **10**, 249−232 = **17**, 256−232 = **24**, 263−232 = **31** (the +1 window is **10 days**, 08-21…08-30; +2/+3/+4 are clean 7-day weeks — handled explicitly in every rate calculation below). Uganda 242−209 = **33**, **40**, **47**, **54**.

---

## 3. Scoring the 2026-08-18 forecast — the level was ~17% too hot

Prior +1 horizon was **2026-08-23**, one day past the current data end. Best estimate of the outturn, using the transposition-corrected values of §4 (cases 5458 on 08-21, deaths 2642 on 08-22) plus the trailing rates of §5/§6 (86 cases/day, 45.5 deaths/day):

| Prior +1 target (2026-08-23) | lo90 | lo50 | median | hi50 | hi90 | best estimate of outturn | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases cumulative | 5465 | 5635 | 5745 | 5870 | 6125 | 5458 + 2×86 ≈ **5630** | ~24th |
| DRC deaths cumulative | 2640 | 2715 | 2765 | 2820 | 2950 | 2642 + 1×45 ≈ **2687** | ~17th |

Both inside the 50–90% region but **below** the median — the mirror image of last week, when the outturn sat near the 87th percentile. On the weekly-new metric: prior +1 median 800 cases for an 8-day window (= 100/day) against an observed 85.5/day (08-15→08-21), i.e. an 8-day equivalent of ~684 — the median was **17% high**. Prior +1 median 440 deaths (= 55/day) against an observed 45.3/day (08-15→08-22), 8-day equivalent ~362 — **18% high**.

**Diagnosis.** λ₀ was set at 95 cases/day and 52.1 deaths/day from the window 08-09 → 08-15, which begins on the day of the catch-up spike. Even excluding the +172 increment itself, a window that starts at a post-deficit catch-up level inherits some of the catch-up and overstates the underlying rate. The same window one week later reads 86.0 cases/day and 46.4 deaths/day. Two consecutive over-estimates of λ₀ (once via a spurious turning point, once via a spike-adjacent window) argue for anchoring the level on **several overlapping short windows around the anchor date**, which is what §5.2 does. This week the two independent readings of the interval-widening question also flip sign, which is reassuring about the interval widths themselves: the 90% band has now contained the outturn at ~87th and ~17th percentiles on successive weeks.

Retained judgements: the **07-22 dump** (+369 cases / +236 deaths in one day) is still a one-off — no recurrence in the 29 days to 08-20 — kept in the anchor, excluded from forward rates. The **08-06 row** (cases 5 / deaths 53) is still discarded as a mis-parsed grid.

---

## 4. DRC — data integrity, and what is usable

The extraction pipeline keeps mislabelling columns. The metadata gives the tell: on the days that went wrong, `grid_indicators_found` lists only **two** indicators, and the scraper then assigns whichever two numbers it found to whichever two slots it guessed. Identification therefore has to be by magnitude and continuity, using the known-good curated endpoints on either side.

| date | stored: cases | stored: deaths | stored: recovered | `grid_indicators_found` | reading |
|---|---|---|---|---|---|
| 08-15 | 4945 | 2325 | 1040 | (3, curated) | correct as stored |
| 08-16 | 5021 | — | 1061 | cases, recovered | correct as stored (+76 cases, +21 recovered) |
| 08-17 | 5105 | 2420 | 1091 | (3, curated) | correct as stored |
| 08-18 | 5208 | — | **2476** | cases, recovered | **2476 is deaths**, not recovered: recovered was 1091 on 08-17 and 1152 on 08-19, so 2476 cannot be recovered; deaths 2420 → 2476 → 2516 gives +56, +40 — the right tempo. Recovered on 08-18 is unknown |
| 08-19 | 5290 | 2516 | 1152 | (3, curated) | correct as stored |
| **08-20** | **5375** | **2557** | **1167** | (3, curated; = metadata `latest_value`) | **correct as stored — the anchor** |
| 08-21 | **2606** | — | **5458** | cases, recovered | **transposed**: cases = 5458 (5375 + 83), deaths = 2606 (2557 + 49). 5458 cannot be recovered (1167 on 08-20, 1200 on 08-22) |
| 08-22 | **2642** | — | 1200 | cases, recovered | **2642 is deaths** (2606 + 36); 1200 is recovered (1167 + 33 over 2 d). **Cases on 08-22 were not extracted at all** |

Carried forward from last week and unchanged: 08-12/13/14 still store deaths as 634/749/777 with 2184/2214/2272 in the recovered slot — a transposition (a cumulative death count cannot fall from 2128 to 634 and return to 2325); 08-06 discarded; 08-05 has only `under_investigation`; 08-07 has no row; earlier gaps 06-12, 06-26, 06-28, 07-16, 07-28, 07-29. `national_cumulative_suspected_cases` remains non-monotonic (246 … 1077 … 349 … 270), so it is a **daily new** suspected count and is used qualitatively only.

**What the forecast depends on.** The anchor (5375 / 2557) and the primary rate windows use **only curated, correctly-labelled rows: 08-13 through 08-20.** The corrected 08-21 and 08-22 values are used solely as corroboration and to score last week's forecast; nothing load-bearing rests on them. The 08-22 case value is *not* imputed into the anchor.

**Reporting-completeness check for the last two weeks — this is the crux.** Rows exist for **every single day** 08-08 → 08-22 except 08-07. Daily case increments 08-15 → 08-21 are +76, +84, +103, +82, +85, +83: no missing day, no catch-up spike, no batch dump. Contrast the week to 08-08, which had no case values on 08-05, a mis-parse on 08-06, no row on 08-07, and then +172 on 08-09. **The slowdown identified below is therefore measured on gap-free data, unlike the spurious "turn" I asserted on 2026-08-11.**

**Curated daily flow into the anchor:**

| date | cases | Δcases | deaths | Δdeaths | recovered | isolation |
|---|---|---|---|---|---|---|
| 08-15 | 4945 | — | 2325 | — | 1040 | 730 |
| 08-16 | 5021 | +76 | — | — | 1061 | — |
| 08-17 | 5105 | +84 | 2420 | +95 (2 d) | 1091 | 782 |
| 08-18 | 5208 | +103 | (2476) | +56 | — | — |
| 08-19 | 5290 | +82 | 2516 | +40 | 1152 | 837 |
| **08-20** | **5375** | **+85** | **2557** | **+41** | **1167** | **737** |
| 08-21 | (5458) | +83 | (2606) | +49 | — | — |
| 08-22 | — | — | (2642) | +36 | 1200 | — |

**Saturday-aligned weekly series** (08-22 cases unavailable, so the last entry is an estimate and is flagged wherever used):

| Saturday | cases | Δcases raw | Δcases used | deaths | Δdeaths raw | Δdeaths used |
|---|---|---|---|---|---|---|
| 06-20 | 1003 | 221 | 221 | 254 | 73 | 73 |
| 06-27 | 1274 | 271 | 271 | 360 | 106 | 106 |
| 07-04 | 1561 | 287 | 287 | 506 | 146 | 146 |
| 07-11 | 1926 | 365 | 365 | 702 | 196 | 196 |
| 07-18 | 2344 | 418 | 418 | 930 | 228 | 228 |
| 07-25 | 3200 | 856 | **487** (dump removed) | 1405 | 475 | **239** |
| 08-01 | 3748 | 548 | 548 | 1657 | 252 | 252 |
| 08-08 | 4209 | 461 | **539** (+78 catch-up reassigned) | 1916 | 259 | **301** (+42) |
| 08-15 | 4945 | 736 | **658** (−78) | 2325 | 409 | **367** (−42) |
| 08-22 | ~5543* | ~598* | ~598* | 2642 | 317 | 317 |

\* 08-22 cases estimated as 5458 + 85 = 5543. Used only for the weekly display and the 2-week block cross-check; the central path is built on daily rates from curated endpoints, not on this figure.

---

## 5. DRC cases — level and growth, with arithmetic

### 5.1 The rolling growth ratio has walked down to ~1.06

Log-linear regression of ln(weekly new) on week index, 5-week windows, using the "Δcases used" column. Slope = Σ(t−t̄)(ln y − ln̄ y) / Σ(t−t̄)², with Σ(t−2)² = 10 for five points.

- **Window ending 07-18** (221, 271, 287, 365, 418): ln = 5.39816, 5.60212, 5.65949, 5.89990, 6.03548; mean 5.71903; devs −0.32087, −0.11691, −0.05954, +0.18087, +0.31645. Σ(t−2)·dev = 0.64174 + 0.11691 + 0 + 0.18087 + 0.63290 = **1.57242**; /10 = 0.157242 → ratio e^0.157242 = **1.170/week**.
- **Window ending 07-25** (271, 287, 365, 418, 487): Σ = 0.54986 + 0.21756 + 0 + 0.15843 + 0.62242 = 1.54827; /10 → **1.167**.
- **Window ending 08-01** (287, 365, 418, 487, 548): Σ = 0.716784 + 0.117982 + 0 + 0.170378 + 0.576796 = 1.58194; /10 → **1.171**.
- **Window ending 08-08** (365, 418, 487, 548, 539): Σ = 0.488056 + 0.108448 + 0 + 0.162352 + 0.291584 = 1.05044; /10 → **1.111**.
- **Window ending 08-15** (418, 487, 548, 539, 658): ln = 6.03548, 6.18826, 6.30628, 6.28972, 6.48920; mean 6.261788. Σ = 0.452616 + 0.073528 + 0 + 0.027932 + 0.454824 = 1.00890; /10 → **1.106**.
- **Window ending 08-22** (487, 548, 539, 658, 598): ln = 6.18826, 6.30628, 6.28972, 6.48920, 6.39359; mean 6.33341; devs −0.14515, −0.02713, −0.04369, +0.15579, +0.06018. Σ = 0.29030 + 0.02713 + 0 + 0.15579 + 0.12036 = **0.59358**; /10 = 0.059358 → **1.0611/week**. Fitted level at t = 4: 6.33341 + 2(0.059358) = 6.45213 → e^6.45213 = **634/week**.

Trajectory: **1.170 → 1.167 → 1.171 → 1.111 → 1.106 → 1.061.** Flat near 1.17 through 08-01, then a clear two-step walk-down. Naive linear extrapolation of the last four points: mean 1.11225 at t̄ = 1.5; Σ(t−1.5)(y−ȳ) = (−1.5)(0.05875) + (−0.5)(−0.00125) + (0.5)(−0.00625) + (1.5)(−0.05125) = −0.088125 + 0.000625 − 0.003125 − 0.076875 = −0.1675; /5 = **−0.0335/week**, which would give 1.028 / 0.994 / 0.961 / 0.927 over the four horizons.

Residual sd about the 08-22 fit: fitted ln = 6.21470, 6.27405, 6.33341, 6.39277, 6.45213; residuals −0.02644, +0.03223, −0.04369, +0.09643, −0.05854; Σr² = 0.0006991 + 0.0010388 + 0.0019088 + 0.0092988 + 0.0034269 = 0.0163724; /3 → **sd = 0.0739/week** (much tighter than last week's 0.136, because the corrected series is smoother). Slope SE = 0.0739/√10 = 0.02337 → 95% CI on the weekly ratio = 1.0611 × exp(±1.96×0.02337) = 1.0611 × exp(±0.0458) = **[1.014, 1.111]**. Growth over the fitted window is still positive in sign, but only just.

### 5.2 Level at the anchor (2026-08-20)

Endpoint-exact windows, all from curated correctly-labelled rows:
- 08-13 → 08-20 (7 d): 5375 − 4727 = 648 → **92.6/day**
- 08-14 → 08-20 (6 d): 5375 − 4843 = 532 → **88.7/day**
- 08-15 → 08-20 (5 d): 5375 − 4945 = 430 → **86.0/day**
- 08-16 → 08-20 (4 d): 5375 − 5021 = 354 → **88.5/day**
- 08-17 → 08-20 (3 d): 5375 − 5105 = 270 → **90.0/day**
- 08-18 → 08-20 (2 d): 5375 − 5208 = 167 → **83.5/day**

Including the corrected 08-21: 08-15 → 08-21 (6 d) = 5458 − 4945 = 513 → **85.5/day**; 08-18 → 08-21 (3 d) = 250 → 83.3/day; 08-19 → 08-21 (2 d) = 168 → 84.0/day.

The 5-day curated window (86.0/day, centred 08-17.5) and the 6-day window through 08-21 (85.5/day, centred 08-18) agree; with growth now ≈ 0 the carry-forward to 08-20 is negligible. **λ₀ = 86 cases/day = 602/week at 2026-08-20.** The regression trend level (634/week = 90.6/day, centred ~08-19) is ~5% higher; it is pulled up by the 658 week, so the median sits with the direct observation and the fit is used for the interval widths.

**The step down, three independent ways.** Previous 6-day window 08-09 → 08-15 = 4945 − 4381 = 564 → 94.0/day, versus 86.0/day now: ratio **0.915** over roughly one week. Week-on-week on the corrected weekly series: 598/658 = **0.909**. Three-week average 08-01 → 08-21 (20 d): 5458 − 3748 = 1710 → **85.5/day**, i.e. the level has been flat at ~85–86/day for three weeks while the *first* of those weeks (to 08-08, corrected 539 = 77/day) was lower and the middle week (658 = 94/day) higher — a plateau with one high week in the middle, not a trend.

Two-week gap-immune blocks: 08-01 → 08-15 = 1197/14 = 85.5/day; 08-08 → 08-20 (12 d, curated both ends) = 5375 − 4209 = 1166 → 97.2/day, but that block contains the 08-09 catch-up; excluding it, 08-09 → 08-20 (11 d) = 5375 − 4381 = 994 → **90.4/day**.

### 5.3 Corroborating indicators

- `national_suspected_cases_in_isolation` (curated through 08-20): 674 (08-04), 595 (08-08), 704, 716, 570 (08-11), **730 (08-15), 782 (08-17), 837 (08-19), 737 (08-20)**. The 08-19 value of 837 is the **highest in the series**; the 08-15…08-20 mean is (730+782+837+737)/4 = **771.5** against 646.25 over 08-08…08-11 and a 690–775 plateau in late July. Isolation occupancy has **not** eased — this is the single strongest argument against reading the case slowdown as the start of a decline, and it is why the median is a plateau rather than a fall.
- `national_cumulative_recovered_cases`: 918 (08-11) → 1040 (08-15) → 1167 (08-20) → 1200 (08-22). Rates: 30.5/day (08-11→08-15), **25.4/day** (08-15→08-20), 16.5/day (08-20→08-22). Resolutions are slowing, consistent with a slowing inflow one to two weeks earlier — corroborates the plateau read.
- `national_suspected_cases_under_investigation`: last value **13393 (2026-08-04)** — now **16 days stale**. An unresolved investigation pool of that size against 5375 confirmed cases keeps batch confirmation live; the 07-22 dump (+369 in one day) is the in-repo precedent. This is priced into the right tail, not the median.
- Daily new suspected cases: last value 270 (08-04), also stale.

### 5.4 Central path

λ₀ = **86 cases/day (602/week)** at 08-20. Weekly ratios **0.99 / 0.98 / 0.97 / 0.96**.

Justification for ratios slightly below 1: the rolling 5-week growth ratio has walked 1.171 → 1.111 → 1.106 → 1.061 (naive extrapolation would give 1.028/0.994/0.961/0.927); the latest week-on-week ratio is 0.909; the daily rate fell 94.0 → 86.0; the death rate fell 52.3 → 46.4/day and the recovery rate 30.5 → 25.4/day, i.e. **three separate flow series moved the same way on gap-free data**. Justification for keeping them close to 1 rather than following the extrapolation down: the 5-week fitted slope is still positive with a 95% CI of [1.014, 1.111] that excludes 1.0; isolation occupancy hit a series record on 08-19; and a 13,400-case investigation pool is outstanding. **This is a plateau reading, not an imposed turning point** — the implied decline is only −1% to −4% per week, cumulating to about −10% over four weeks.

Piecewise-exponential integration (rate averaged over each window; g_k = ln r_k):
- Rates: day 0 = 86.0; day 7 = 86×0.99 = 85.14; day 14 = 83.44; day 21 = 80.94; day 28 = 77.71.
- **+1 (days 1–10, 08-21…08-30).** Days 1–7: mean rate = 86 × (e^{g1}−1)/g1 = 86 × (−0.01/−0.0100503) = 85.57 → 599.0. Days 8–10: rate at day 7 = 85.14, mean over 3 days at g2 = ln(0.98) = 85.14 × 0.99696 = 84.88 → 254.6. Total **853.6**. Observed 08-21 was +83 against a modelled 85.6, so nudge to ~851.
- **+2 (days 11–17).** Rate at day 10 = 84.41. Days 11–14 mean 83.92 → 335.7; days 15–17 mean 82.90 → 248.7. Total **584.4**.
- **+3 (days 18–24).** Rate at day 17 = 82.36. Days 18–21 mean 81.65 → 326.6; days 22–24 mean 80.24 → 240.7. Total **567.3**.
- **+4 (days 25–31).** Rate at day 24 = 79.54. Days 25–28 mean 78.62 → 314.5; days 29–31 mean 77.03 → 231.1. Total **545.6**.

Rounded, with a small upward nudge at +1/+2 to respect the still-positive fitted slope and record isolation occupancy: **855 / 590 / 570 / 550**. Total 31-day new cases **2565**.

Cumulative medians: 5375 + 855 = **6230** → **6820** → **7390** → **7940**.

Weekly-equivalents: +1 = 855 × 7/10 = **598.5**, then 590, 570, 550 — monotone declining, and the +1 weekly-equivalent lands exactly on the last observed week (~598). (The raw +1 median of 855 exceeds the +2 median of 590 only because the +1 window is 10 days.)

**Scenario bracket over the 31-day horizon.** Flat at the anchor rate 86/day → 2666 (cumulative 8041). Flat at the last observed week (598/week = 85.4/day) → 2648 (8023). Continued 5-week-fit growth at 1.0611/week from 602 → 638.8 + 677.9 + 719.5 + 763.4 = 2799.6 over 28 days, ~3100 over 31 (cumulative ~8475). Sustained decline at the observed 0.909/week → 547.8 + 498.5 + 453.6 + 412.8 = 1912.7 over 28 days, ~2100 over 31 (cumulative ~7475). The median (2565) sits just below "flat plateau" and well inside the bracket.

---

## 6. DRC deaths — CFR read (arithmetic)

**Level.** 08-15 → 08-20 = 2557 − 2325 = 232 over 5 days = **46.4/day** (curated both ends). 08-17 → 08-20 = 137/3 = 45.7/day. Including corrected rows: 08-15 → 08-22 = 317/7 = **45.3/day**; 08-20 → 08-22 = 85/2 = 42.5/day. Previous week 08-09 → 08-15 = 314/6 = 52.3/day, so the death rate stepped down by 46.4/52.3 = **0.887**. **λ_D = 45.5 deaths/day (318.5/week) at the anchor.**

**Crude cumulative CFR:** 192/808 = 0.238 (06-14) · 967/2423 = 0.399 (07-19) · 1707/3802 = 0.449 (08-02) · 2325/4945 = 0.470 (08-15) · **2557/5375 = 0.4757 (08-20)**.

**Same-window incremental death:case ratio** — the best-pinned parameter in this dataset:

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 07-11 → 07-18 | 228 | 418 | 0.545 |
| 07-18 → 07-25 (organic) | 239 | 487 | 0.491 |
| 07-25 → 08-01 | 252 | 548 | 0.460 |
| 08-01 → 08-15 (2-week block, gap-immune) | 668 | 1197 | 0.558 |
| 08-15 → 08-20 (curated, 5 d) | 232 | 430 | 0.540 |
| 08-15 → 08-21 (6 d) | 281 | 513 | 0.548 |
| 08-08 → 08-20 (curated, 12 d) | 641 | 1166 | 0.550 |
| 08-01 → 08-20 (19 d) | 900 | 1627 | 0.553 |
| 07-25 → 08-20 (26 d) | 1152 | 2175 | 0.530 |

Extremely stable at **0.54–0.56**, easing very slightly from the 0.558 of two weeks ago. **Point estimate 0.545; working band [0.47, 0.62].**

**Resolved-outcome CFR:** 2128/(2128+918) = 0.6986 (08-11) · 2325/3365 = 0.6909 (08-15) · **2557/(2557+1167) = 2557/3724 = 0.6866 (08-20)** · 2642/(2642+1200) = 0.6876 (08-22). Stable, drifting marginally down. **Unresolved confirmed pool at the anchor = 5375 − 2557 − 1167 = 1651 cases**, which at a 0.687 eventual CFR alone owes **~1134 further deaths**. This is why the near-term death floor is sticky and why weekly deaths are not bounded above by weekly new cases.

**Central path — two methods.**
- *Same-window ratio 0.545 on the case medians* (855, 590, 570, 550): 465.98, 321.6, 310.7, 299.8 → 466, 322, 311, 300. Total **1399**.
- *Direct death-series extrapolation* from 45.5/day at 08-20 with weekly ratios **1.00 / 0.99 / 0.98 / 0.97** (deaths lag cases by ~1 week, so they decay one step behind the case ratios): +1 = 7 days at 45.5 (318.5) + 3 days at 45.30 (135.9) = 454.4; +2 = 4 days at 45.17 (180.7) + 3 at 44.85 (134.6) = 315.3; +3 = 4 at 44.40 (177.6) + 3 at 43.85 (131.6) = 309.2; +4 = 4 at 43.19 (172.8) + 3 at 42.54 (127.6) = 300.4. Total **1379**.

Average and round: **460 / 320 / 310 / 300** (total **1390**). Cumulative: 2557 → **3017** → **3337** → **3647** → **3947**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **460** | 3017 | 460/855 = 0.538 | 3017/6230 = 0.484 |
| +2 | **320** | 3337 | 320/590 = 0.542 | 3337/6820 = 0.489 |
| +3 | **310** | 3647 | 310/570 = 0.544 | 3647/7390 = 0.494 |
| +4 | **300** | 3947 | 300/550 = 0.545 | 3947/7940 = 0.497 |

All four same-window ratios sit inside the observed 0.54–0.56 and well inside [0.47, 0.62]. Weekly-equivalent new deaths: 460 × 7/10 = 322, then 320, 310, 300 — monotone. Implied cumulative CFR climbs 0.476 → 0.497, converging toward but staying well below the 0.687 resolved-outcome ratio, which is the expected arithmetic while a large unresolved pool progressively resolves.

---

## 7. DRC intervals

Bands are placed on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are set as multipliers on the window total; cumulative bands are built by summing the weekly deviations from the median and shrinking the running sum by **1.00 / 0.95 / 0.92 / 0.90** (trend error dominates and is near-perfectly correlated across weeks).

**Width calibration from the fit.** The 08-22 5-week fit has residual sd 0.0739/week and is centred on the week ending 08-08. Predicting *k* weeks past that centre carries sd 0.0739 × √(1/5 + k²/10), plus one week's residual noise in quadrature. The horizons sit at k ≈ 3.14, 4.14, 5.14, 6.14 weeks past centre, giving total sd **0.109, 0.126, 0.145, 0.165** — 90% multipliers of only ×(0.84, 1.20) at +1 rising to ×(0.76, 1.31) at +4. **These pure-statistical widths are too narrow to use as-is**, for reasons the fit cannot see:
1. **Extraction fragility.** Column labels were wrong or incomplete on 6 of the 11 days 08-12…08-22, and the 08-22 case value is simply missing. A horizon week can be truncated by extraction failure (deflating reported counts) or inflated by the subsequent catch-up — both have now happened.
2. **Batch confirmation.** 13,393 suspected cases were under investigation at the last measurement (08-04, 16 days stale); the 07-22 precedent added +369 cases and +236 deaths in a single day.
3. **Model uncertainty about the turn.** The median is a plateau. Both "the fitted +6.1%/week resumes" and "the walk-down continues to 0.93/week" are live, and the log-linear model cannot represent a genuine turning point at all.

I therefore inflate the statistical sd by roughly 1.7× and skew it, keeping the right tail fat (mechanisms 1–2 above) and stretching the left tail (a real turn plus reporting truncation).

Multipliers used on the window total:

| horizon | cases 50% | cases 90% | deaths 50% | deaths 90% |
|---|---|---|---|---|
| +1 | ×(0.91, 1.10) | ×(0.80, 1.27) | ×(0.92, 1.09) | ×(0.82, 1.24) |
| +2 | ×(0.855, 1.16) | ×(0.71, 1.42) | ×(0.87, 1.14) | ×(0.74, 1.37) |
| +3 | ×(0.84, 1.20) | ×(0.65, 1.53) | ×(0.85, 1.18) | ×(0.68, 1.47) |
| +4 | ×(0.81, 1.24) | ×(0.59, 1.65) | ×(0.83, 1.22) | ×(0.62, 1.58) |

Deaths are proportionally tighter than cases on both sides: the weekly death series has never fallen since May, the 1651-case unresolved pool makes the floor sticky, and the same-window ratio is pinned by four independent windows all giving 0.54–0.55.

Resulting **case new** bands: +1 685/780/**855**/940/1085 · +2 420/505/**590**/685/840 · +3 370/480/**570**/685/870 · +4 325/445/**550**/680/905.
- +1 lo90 685 over 10 days = 68.5/day, a 20% break below the anchor rate — reachable via a sharp turn or a truncated reporting week.
- +4 lo90 325/week = 46/day, roughly half the current rate, implying a sustained ~−13%/week decline. The outbreak has never recorded that, so this is a floor rather than a scenario.
- +4 hi90 905/week = 129/day, ~50% above current — the batch-dump-plus-re-acceleration corner.

Resulting **death new** bands: +1 375/425/**460**/500/570 · +2 235/280/**320**/365/440 · +3 210/265/**310**/365/455 · +4 185/250/**300**/365/475.

Widths, all monotonically non-decreasing with horizon:
- cases new — 90%: 400, 420, 500, 580 · 50%: 160, 180, 205, 235
- cases cumulative — 90%: 400, 780, 1215, 1710 · 50%: 160, 320, 500, 705
- deaths new — 90%: 195, 205, 245, 290 · 50%: 75, 85, 100, 115
- deaths cumulative — 90%: 195, 380, 595, 840 · 50%: 75, 150, 240, 340

**CFR coherence at the bounds (+4):** hi90 deaths 4442 / median cases 7940 = 0.559 and / hi90 cases 8960 = **0.496**; lo90 deaths 3602 / median cases 7940 = 0.454 and / lo90 cases 7250 = **0.497**. All below the 0.687 resolved-outcome ceiling and around the 0.545 incremental ratio. **Upper-tail capacity check:** the +4 hi90 death increment is 4442 − 2557 = 1885, against an available 1651 × 0.687 = 1134 owed by the unresolved pool plus (8960 − 5375) × 0.545 = 1954 from hi90 new cases, i.e. ~3088 — feasible, not arithmetically impossible.

**Floor sanity against already-known data:** +1 lo90 cumulative cases 6060 requires 602 more cases in the 9 days after 08-21 (67/day); +1 lo90 cumulative deaths 2932 requires 290 more deaths in the 8 days after 08-22 (36/day, the lowest daily increment observed in the last fortnight). Both are genuine floors rather than impossibilities.

---

## 8. Uganda

**Fourth consecutive week with no new case data. `dashboard_updated_relative` has moved 7 → 10 → 21 → "Updated 28 days ago" while `dashboard_as_of_date` stays at 2026-07-28. This remains a hazard-of-reintroduction statement, not a curve extrapolation. Medians are "no change"; the upper tails carry all the content.**

Evidence from `numerical_data_uganda_cases.csv`: cumulative confirmed 1 (05-15) → 19 (06-05) → **20 (06-21)**, then **0 new on every one of the 37 days from 06-22 to 07-28**. From the last confirmed case (06-21) to forecast_date is 9 + 31 + 25 = **65 days**, 23 days beyond the 42-day (2 × 21) end-of-outbreak clock — but that clock cannot be run on a dashboard that stopped publishing 28 days ago.

Evidence from the 07-28 snapshot: active contacts under follow-up **0**; 821 of 831 listed contacts completed 21-day follow-up; current admissions **0**; 18 recoveries + 2 deaths = 20, so **all known cases are resolved and no deaths are pending**; 15 imported / 5 local; 5465 travellers screened; 604 alerts / 594 verified.

**New evidence this week, and it cuts toward containment.** Last week the 07-28 row was byte-identical to 07-21 in all 16 fields, which made every zero suspect. The file has since been revised: `total_persons_tested` now reads **3525** at 07-28 against **2482** at 07-21 — **+1043 persons tested in one week with cumulative confirmed cases unchanged at 20**, a 42% growth in the testing denominator with zero yield. That is genuine negative evidence rather than a stale copy, and it materially strengthens the "no detected transmission" reading. The remaining 14 fields are still frozen, so the snapshot is a partial refresh at best.

**Hazard arithmetic.** 0 detected events in 06-21 → 07-28 = 37 days = **5.286 weeks** (the case-observation window has not lengthened, so the point estimate is unchanged from last week). Jeffreys/Gamma(0.5) posterior mean = 0.5/5.286 = **0.0946 events/week** (rule-of-three 95% upper = 3/5.286 = 0.568/week).
- P(≥1 case in any single week) = 1 − e^{−0.0946} = **0.090** ≪ 0.25 → **median = lo50 = lo90 = 0 new cases and 0 new deaths at every horizon.**
- Expected events since the anchor, μ = 0.0946 × (days/7); P(≥1) = 1 − e^{−μ}: +1 (33 d = 4.714 wk) μ = 0.446 → **0.360**; +2 (40 d = 5.714 wk) μ = 0.541 → **0.418**; +3 (47 d = 6.714 wk) μ = 0.635 → **0.470**; +4 (54 d = 7.714 wk) μ = 0.730 → **0.518**.
- Because the metric is the **reported** count, multiply by the probability the dashboard publishes by the horizon. After a 28-day freeze: **0.50 / 0.60 / 0.68 / 0.74** (a step below last week's 0.55/0.65/0.72/0.78, since a longer freeze is itself evidence of a slower publication process). P(≥1 reported) = **0.180, 0.251, 0.320, 0.383**.
- **hi50 (75th pct).** Requires P(≥1) > 0.25. +1 (0.180) no; +2 (0.251) is on the razor's edge and is resolved *downwards* by the new negative testing evidence; +3 and +4 clearly yes. → **hi50 cumulative cases 20, 20, 21, 21**; hi50 new cases 0, 0, 1, 1.
- **hi90 (95th pct).** Required conditional P(cluster ≥ k | ≥1 reported) = 0.05 / P(≥1 reported) = 0.278, 0.199, 0.156, 0.131. Cluster-size distribution from in-repo evidence only: the series contains single-day batches of **+6** (06-02) and **+3** (05-24, 06-05), and 5 local cases arose from 15 importations (secondary ratio 0.33), so mean cluster ~3 with a long right tail; a resumed dashboard would also publish several accrued cases at once. Reading k off that tail gives k ≈ 4, 6, 8, 9–10 → **hi90 cumulative cases 24, 26, 28, 30**.
  At matching dates this is **one case tighter** than last week (which gave 27 at 08-30, 29 at 09-06, 31 at 09-13). Three reasons, all from data read this run: (i) the DRC source epidemic has stopped accelerating — ~600 confirmed/week and flat, against 736 and rising when last week's tails were set, so importation pressure is flat rather than climbing; (ii) +1043 Uganda tests with zero detections is new negative evidence; (iii) the freeze is a week longer, lowering P(reported).
- **hi90 weekly-new cases = 4, 5, 5, 6.** At +1, "new" is by definition cumulative − anchor, so it must equal 24 − 20 = 4 (over a 33-day window from a stale anchor). The 7-day windows at +2…+4 carry 5–6 not because a constant-hazard week's honest 95th percentile is that high (it is ~1), but because the dominant scenario is a long-frozen dashboard resuming and publishing several accrued cases at once.
- **Deaths.** All 20 cases resolved (18 recoveries + 2 deaths), 0 current admissions, 0 active contacts ⇒ no deaths pending among known cases ⇒ median/lo50/lo90/hi50 new deaths 0 and cumulative 2 throughout. hi50 stays 2 because P(≥1 death) ≈ 0.383 × ~0.4 = 0.15 < 0.25 even at +4. hi90 new deaths **1, 1, 1, 2**; hi90 cumulative deaths **3, 3, 3, 4** (the +1 pair is consistent by construction: 3 − 2 = 1). Consistency check: at +4 that is 2 extra deaths against 10 extra cases = **0.20**, between Uganda's observed 2/20 = 0.10 (early-detected importations) and DRC's 0.545.

---

## 9. Key assumptions and limitations

1. **The central DRC path is a plateau with mild decay (weekly ratios 0.99 / 0.98 / 0.97 / 0.96), not a turning point and not continued growth.** The plateau read rests on gap-free data: rows exist for every day 08-08 → 08-22 (except 08-07), daily case increments over 08-15 → 08-21 are +76/+84/+103/+82/+85/+83 with no missing day and no catch-up spike, and the daily rate fell 94.0 → 86.0 while deaths fell 52.3 → 46.4/day and recoveries 30.5 → 25.4/day. This is qualitatively different from the 2026-08-11 file's "turn", which was one weekly ratio computed across a three-day reporting gap.
2. **But the decay is deliberately much gentler than naive extrapolation.** The rolling 5-week growth ratio walked 1.171 → 1.111 → 1.106 → 1.061 (−0.0335/week), which extrapolates to 1.028/0.994/0.961/0.927 and would give ~2100 new cases over 31 days. The chosen path gives **2565**; flat at the anchor rate would give 2666; continued fitted growth ~3100. Two things hold the median up: the 5-week fitted slope is still positive with a 95% CI of [1.014, 1.111] excluding 1.0, and **isolation occupancy hit a series record of 837 on 08-19** (08-15…08-20 mean 771.5 vs 646.25 over 08-08…08-11), so transmission pressure has not eased even as confirmations flattened.
3. **λ₀ = 86 cases/day and 45.5 deaths/day at 2026-08-20**, from six overlapping curated windows (92.6 / 88.7 / 86.0 / 88.5 / 90.0 / 83.5 cases per day at 7/6/5/4/3/2-day lengths) reconciled with the 6-day read through 08-21 (85.5/day). Last week's λ₀ was set from a single window that began at a post-deficit catch-up level and came in ~17% too high (§3); averaging several short windows around the anchor is the correction.
4. **The anchor needs no inference.** 2026-08-20 cases 5375 and deaths 2557 appear identically in the combined CSV row and as the curated GitHub series' `latest_value` in the metadata. I passed over the fresher 08-21 and 08-22 rows precisely because their columns are mislabelled and 08-22's case value is missing entirely.
5. **Column transpositions are pervasive and were resolved by magnitude/continuity, using the metadata's `grid_indicators_found` as the diagnostic.** 08-18: 2476 is deaths, not recovered. 08-21: cases 5458 and deaths 2606 (stored as cases 2606 / recovered 5458). 08-22: 2642 is deaths; cases not extracted. 08-12/13/14 remain transposed as last week. Every one of these appears only in corroboration and scoring — the anchor and the primary rate windows use curated rows 08-13 → 08-20 exclusively.
6. **Deaths use a same-window ratio of 0.545**, from four consistent windows: 08-15→08-20 = 0.540, 08-15→08-21 = 0.548, 08-08→08-20 = 0.550, 08-01→08-20 = 0.553 (easing slightly from 0.558 two weeks ago). Cross-checked against direct extrapolation of the death series (1399 vs 1379 total deaths — 1.4% apart). Weekly deaths are not capped by weekly new cases: **1651 confirmed cases were unresolved at the anchor, owing ~1134 further deaths** at the observed 0.687 resolved CFR.
7. **The 07-22 dump (+369 cases / +236 deaths) is still treated as a one-off**, retained in the anchor and excluded from forward rates — no recurrence in the 29 days to 08-20. The ~13,400 cases under investigation (last measured 08-04, now 16 days stale) mean a second dump remains live; that is what the fat right tail is for, not the median.
8. **Corroborating DRC indicators are partly stale.** `national_suspected_cases_under_investigation` and daily new suspected cases stop at 08-04 (16 days), suspected deaths at 07-11. Only the confirmed-case, confirmed-death, recovered and isolation series reach the anchor. The plateau assessment rests on those four.
9. **Uganda's anchor is 28 days stale and the dashboard has not refreshed its case data for four weeks.** The medians assume nothing happened in the unobserved 07-29 → 08-25 window; they are hazard-of-reintroduction numbers and **would not be defensible as a curve forecast**. The one piece of new information (+1043 persons tested, 0 new cases) is real negative evidence and, together with a now-flat DRC source epidemic, justifies tightening the upper tails by one case at matching dates.
10. **No qualitative/narrative source exists in this repository**, so interval widths could not be informed by response-capacity, vaccination-coverage, insecurity or data-contestation reporting. This is a pure time-series read; DRC intervals are widened ~1.7× beyond the pure statistical fit and skewed right to compensate (§7).
11. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover. Reported confirmed cases are a lower bound on true infections, and the DRC case count in particular is depressed by an extraction pipeline that lost values on at least 4 of the last 18 days. No forecast is offered for any other country: nothing in the repository documents transmission elsewhere.

## 10. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths non-decreasing with horizon for every country × metric × type (DRC widths listed in §7; Uganda cases-cumulative 90% widths 4, 6, 8, 10 and 50% widths 0, 0, 1, 1; cases-new 90% widths 4, 5, 5, 6; deaths-cumulative and deaths-new 90% widths 1, 1, 1, 2). ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 minimum 6060 > 5375; DRC deaths lo90 minimum 2932 > 2557; Uganda lo90 = 20 and 2 = the anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 5375 + 855 + 590 + 570 + 550 = **7940** ✔; DRC deaths 2557 + 460 + 320 + 310 + 300 = **3947** ✔; Uganda 20 + 0×4 = 20 ✔ and 2 + 0×4 = 2 ✔.
- At +1, cumulative = anchor + new at **every** quantile: DRC cases 5375 + 685/780/855/940/1085 = 6060/6155/6230/6315/6460 ✔; DRC deaths 2557 + 375/425/460/500/570 = 2932/2982/3017/3057/3127 ✔; Uganda cases 20 + 0/0/0/0/4 = 20/20/20/20/24 ✔; Uganda deaths 2 + 0/0/0/0/1 = 2/2/2/2/3 ✔.
- Implied DRC cumulative CFR 0.484 → 0.497 against 0.4757 observed at the anchor, bounded above by the 0.687 resolved-outcome ratio; implied same-window death:case ratios 0.538, 0.542, 0.544, 0.545 against four observed windows at 0.540–0.553 and a working band [0.47, 0.62]. Bound-level CFRs at +4 range 0.454–0.559, all below the resolved ceiling. ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 data rows + header; header matches the specified schema exactly. ✔
- Horizon dates are the four Sundays 08-30 / 09-06 / 09-13 / 09-20, all on/after forecast_date, weekday verified by day-of-year arithmetic anchored on 2000-01-01 = Saturday and independently confirmed against the Uganda metadata string "Tuesday, 28 July 2026"; DRC `days_from_anchor` 10/17/24/31 (the +1 window is 10 days, handled explicitly in the rate integration), Uganda 33/40/47/54. ✔
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `forecasts/numbers/2026-08-18.csv`. ✔
