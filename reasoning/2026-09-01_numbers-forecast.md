# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-01 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-09-01.csv`
**Prior companion:** `reasoning/2026-08-25_numbers-forecast.md` + `forecasts/numbers/2026-08-25.csv` (used as a prior and scored in §3, not copied). **Headline change: the DRC reported-case curve has now declined for two consecutive weeks on well-matched windows (~0.87/week), and deaths have followed. The central path moves from last week's "plateau with mild decay" (0.99/0.98/0.97/0.96) to a genuine decline (0.90/0.89/0.88/0.87).** This is the third consecutive week the prior median has come in too high, and the correction is deliberate.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-08-30** (100 rows); also recovered, suspected-in-isolation, suspected-under-investigation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now run to **2026-08-28** and were **downloaded this run** (`downloaded_this_run: true`): cases `latest_value` **5945**, deaths **2862**, recovered **1327**, isolation **896**. Suspected cases and under-investigation still stop at **2026-08-04** (270; 13393); suspected deaths at 2026-07-11 (91). `insp_fallback` = **2026-08-30** (SitRep N°108). New `insp_gap_fallbacks` this week: 08-23 (N°101), 08-27 (N°105), 08-29 (N°107), 08-30 (N°108) — each with only **two** `grid_indicators_found`, which is exactly why their column labels are unreliable (§4) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows; series end unchanged for a fifth week). Last non-zero day = **2026-06-21** (+1 → cumulative 20); every one of the 37 days 06-22 → 07-28 is `0` |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and 2026-07-28 — **unchanged from last week** (still the single field difference `total_persons_tested` 2482 → 3525) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `case_series_end = 2026-07-28`, `case_series_rows = 66`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 3525`, **`dashboard_updated_relative = "Updated 35 days ago"`** (28 → 35 since last week) |
| `data/processed/outdated_INSP_reports.csv` | Housekeeping only (3 superseded SitRep PDFs); no numbers used |
| `forecasts/numbers/2026-08-25.csv` | Prior forecast, scored in §3 |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Absent from the repo**, so the curated series is inspected via the metadata `latest_date`/`latest_value` fields plus the merged combined CSV |

Still **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text). Every number below is arithmetic on the two numeric series. Sole authority per country — INSP (the DRC national MoH institute) for DRC, Uganda MoH dashboard for Uganda — so there are no inter-organisation conflicts to reconcile. The one *within*-INSP conflict (curated GitHub series vs direct SitRep grid scrape) is resolved in §4; as last week, the anchor sits on a date fully covered by the curated series and needs no inference.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `..._confirmed_deaths` for DRC; `cumulative_confirmed_cases` / `cumulative_deaths` for Uganda). Suspected cases/deaths are **not** included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large epidemic, now declining in reported terms) and Uganda (cross-border chain: 15 imported + **5 local** cases, i.e. a genuine transmission chain, not medevac-only; contained-but-not-closed, so it still counts).

**Week-ending verification (arithmetic redone from scratch).** 2000-01-01 was a Saturday. 2000→2026 = 26×365 + 7 leap days (2000, 04, 08, 12, 16, 20, 24) = 9490 + 7 = 9497 days; 9497 = 7×1356 + 5, so Saturday + 5 = **Thursday** → 2026-01-01 is a Thursday. Day-of-year (2026 is not a leap year): a June date = 151 + d; July = 181 + d; August = 212 + d; September = 243 + d. Weekday = Thursday + ((doy − 1) mod 7).

- 2026-09-01 → doy 244; 243 mod 7 = 5 → **Tuesday** (forecast_date; consistent with 2026-08-25 having been a Tuesday).
- 2026-08-28 → doy 240; 239 mod 7 = 1 → **Friday** (DRC anchor).
- 2026-07-28 → doy 209; 208 mod 7 = 5 → **Tuesday** — matches the Uganda metadata string "Tuesday, 28 July 2026" ✔ (independent confirmation of the whole weekday scheme).
- 2026-09-06 → doy 249; 248 mod 7 = 3 → **Sunday** ✔
- 2026-09-13 → doy 256; 255 mod 7 = 3 → **Sunday** ✔
- 2026-09-20 → doy 263; 262 mod 7 = 3 → **Sunday** ✔
- 2026-09-27 → doy 270; 269 mod 7 = 3 → **Sunday** ✔

So the next four **Sunday** week-endings on/after forecast_date are **2026-09-06, 09-13, 09-20, 09-27**. (2026-08-30 was last week's +1 and is now in the past, so it drops out — and it is scored in §3.)

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-28** | **5945** | **2862** | `DRC_numerical_data_daily.csv` row 2026-08-28, **dual-sourced**: identical to the curated GitHub series' `latest_value` for cases (5945), deaths (2862), recovered (1327) and isolation (896) in the metadata, and that series was re-downloaded this run. No column inference, no transposition correction |
| Uganda | **2026-07-28** | **20** | **2** | Uganda snapshot CSV row 2026-07-28 + cases CSV last row + metadata |

As last week I deliberately did **not** anchor on the freshest rows. 2026-08-29 and 2026-08-30 are two-indicator SitRep fallbacks whose column labels are wrong (§4), and 2026-08-30 in particular carries the parsing artefact the task flagged. 2026-08-28 is the last date on which **both** metrics are directly observed, correctly labelled, and confirmed by the authoritative curated pipeline.

`days_from_anchor` (day-of-year subtraction): DRC 249−240 = **9**, 256−240 = **16**, 263−240 = **23**, 270−240 = **30** (the +1 window is **9 days**, 08-29…09-06; +2/+3/+4 are clean 7-day weeks — handled explicitly in every rate integration below). Uganda 249−209 = **40**, **47**, **54**, **61**.

---

## 3. Scoring the 2026-08-25 forecast — the median was ~18% too high for the third week running

Prior +1 horizon was **2026-08-30**, which is the last date in the current file. Best estimate of the outturn:

- **Cases at 08-30.** Two independent routes agree. (a) The 08-30 SitRep-108 fallback row contains `6100` (in the recovered slot; §4 identifies it as cases). (b) Curated 08-28 = 5945 plus two days at the trailing rate of ~73/day = 5945 + 146 = **6091**. Route (b) is derived without using 6100 at all, and lands within 0.15% of it. Take **≈6095**.
- **Deaths at 08-30.** Curated/corrected 08-29 = 2911 plus one day at the trailing ~38.5/day = **≈2950**.

| Prior +1 target (2026-08-30) | lo90 | lo50 | median | hi50 | hi90 | best estimate of outturn | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases cumulative | 6060 | 6155 | 6230 | 6315 | 6460 | **≈6095** | ~11th |
| DRC deaths cumulative | 2932 | 2982 | 3017 | 3057 | 3127 | **≈2950** | ~12th |

Working in increment space (which is where the band was placed): cases increment outturn 6095 − 5375 = **720** against a median of 855 — the median was **19% high**; 720 sits between the 5th percentile (685) and the 25th (780), interpolating to ≈**13th percentile**. Deaths increment 2950 − 2557 = **393** against a median of 460 — **17% high**; 393 sits between 375 (5th) and 425 (25th), ≈**12th percentile**.

**Diagnosis and the correction I am making.** Percentile history of the last three runs: 2026-08-11 ≈ 87th (too low), 2026-08-18 ≈ 17–24th, 2026-08-25 ≈ 11–13th. The 90% band has contained the outturn every week, so the *width* calibration is roughly right; but the last two medians have both fallen outside the 50% band on the low side, and both times for the same reason — **the assumed weekly ratio was closer to 1.0 than the data supported.** Last week I chose 0.99/0.98/0.97/0.96 against an observed matched-window ratio of ~0.87 and justified the damping by isolation occupancy. Isolation occupancy has since risen further (record 896 on 08-28) and the case decline continued anyway. I therefore stop damping toward flat: this week the central ratios are **0.90/0.89/0.88/0.87**, i.e. a mild damping of the observed 0.87 rather than a near-cancellation of it (§5.4).

Retained judgements: the **07-22 dump** (+369 cases / +236 deaths in one day) is still a one-off — no recurrence in the 37 days to 08-28 — kept in the anchor, excluded from forward rates. The **08-06 row** (cases 5 / deaths 53 / recovered 3 / isolation 2) is still discarded as a mis-parsed grid.

**One prior estimate that can now be checked:** last week I estimated 08-22 cases as 5458 + 85 = 5543 because the value had not been extracted. The curated series has since backfilled 08-22 = **5514**, i.e. my estimate was 29 cases (0.5%) high. Small, but it is part of why last week's level ran hot.

---

## 4. DRC — data integrity, including the flagged last-row artefact

The extraction pipeline keeps mislabelling columns on days when the SitRep grid yields only **two** indicators; the metadata's `grid_indicators_found` is the reliable tell. On those days the scraper assigns whatever two numbers it found to the `national_cumulative_confirmed_cases` and `national_cumulative_recovered_cases` slots regardless of what they actually are. Identification is by magnitude and continuity against the curated endpoints on either side.

| date | stored: cases | stored: deaths | stored: recovered | `grid_indicators_found` | reading |
|---|---|---|---|---|---|
| 08-20 | 5375 | 2557 | 1167 | (3, curated) | correct as stored |
| 08-21 | **2606** | — | **5458** | cases, recovered | **transposed**: cases = 5458 (5375 + 83), deaths = 2606 (2557 + 49). 5458 cannot be recovered (1167 on 08-20, 1200 on 08-22) |
| **08-22** | **5514** | **2642** | **1200** | (curated; was a 2-indicator fallback last week, now backfilled) | correct as stored. Confirms last week's inference that 2642 was deaths |
| 08-23 | **2680** | — | 1215 | cases, recovered | **2680 is deaths** (2642 + 38); 1215 is recovered (1200 + 15). **Cases on 08-23 were not extracted** |
| 08-24 | 5656 | 2715 | 1245 | (curated) | correct as stored |
| 08-25 | 5713 | 2755 | 1269 | (curated) | correct as stored |
| 08-26 | 5794 | 2786 | 1293 | (curated) | correct as stored |
| 08-27 | **2824** | — | 1318 | cases, recovered | **2824 is deaths** (2786 + 38); 1318 is recovered. **Cases on 08-27 were not extracted** |
| **08-28** | **5945** | **2862** | **1327** | (curated; = metadata `latest_value` for all four indicators) | **correct as stored — the anchor** |
| 08-29 | **2911** | — | 1366 | cases, recovered | **2911 is deaths** (2862 + 49); 1366 is recovered. **Cases on 08-29 were not extracted** |
| **08-30** | **39** | — | **6100** | cases, recovered | **the flagged artefact — see below** |

**How I handled the 2026-08-30 row (the parsing artefact the task flagged).** SitRep N°108 yielded only two grid values, `39` and `6100`, dumped into the cases and recovered slots.

- `6100` **cannot be recovered**: recovered was 1327 on 08-28 and 1366 on 08-29, and the series is monotone. It is the right order of magnitude for **cumulative confirmed cases**, and the continuity check is strong: 5945 (08-28) + 2 days at the independently-estimated trailing rate of ~73–77/day gives 6091–6100. I therefore read **6100 as cumulative confirmed cases on 2026-08-30**, but I use it **only** to score last week's forecast (§3) and as a corroborating scenario check (§5.2). It is **not** the anchor and **nothing load-bearing rests on it**.
- `39` **cannot be identified** from in-repo evidence. It is not deaths (which must be ≈2949 on 08-30, given 2911 on 08-29 and daily increments of +31…+49), not recovered, not isolation (recent values 770–896), not under-investigation (~13–15k). It is plausibly a *daily new* count that the grid scraper picked up instead of a cumulative, but the repository contains nothing that settles this. **I discard `39` entirely** rather than guess. Its presence is a live reminder that the extraction can emit values from the wrong row of the grid, and it is one of the reasons the intervals below are inflated above their pure statistical widths (§7).

Carried forward from previous weeks and unchanged: 08-12/13/14 store deaths as 634/749/777 with 2184/2214/2272 in the recovered slot — a transposition (deaths 2128 → 2184 → 2214 → 2272 → 2325 gives +56/+30/+58/+53, the right tempo, whereas 918 → 634 would be a fall in a monotone recovered series); the true recovered values for those three days remain unknown and are unused. 08-06 discarded; 08-05 has only `under_investigation`; 08-07 has no row; earlier gaps 06-12, 06-26, 06-28, 07-16, 07-28, 07-29. `national_cumulative_suspected_cases` remains non-monotonic (246 … 1077 … 349 … 270), so it is a **daily new** suspected count and is used qualitatively only.

**What the forecast depends on.** The anchor (5945 / 2862) and every primary case-rate window use **only curated, correctly-labelled rows**. Crucially, all my rate estimates are **differences of cumulative endpoints**, which are immune to the missing intermediate days (08-23, 08-27, 08-29 have no extracted case value, but 08-22 → 08-28 is still an exact 6-day total). The corrected 08-21/08-23/08-27/08-29 death values are used for the death series, where the continuity chain is unambiguous (+49, +36, +38, +35, +40, +31, +38, +38, +49 — no gaps, no jumps).

**Curated / corrected daily flow into and past the anchor:**

| date | cases | Δcases | deaths | Δdeaths | recovered | isolation |
|---|---|---|---|---|---|---|
| 08-15 | 4945 | — | 2325 | — | 1040 | 730 |
| 08-16 | 5021 | +76 | — | — | 1061 | — |
| 08-17 | 5105 | +84 | 2420 | +95 (2 d) | 1091 | 782 |
| 08-18 | 5208 | +103 | (2476) | +56 | — | — |
| 08-19 | 5290 | +82 | 2516 | +40 | 1152 | 837 |
| 08-20 | 5375 | +85 | 2557 | +41 | 1167 | 737 |
| 08-21 | (5458) | +83 | (2606) | +49 | — | — |
| 08-22 | **5514** | **+56** | 2642 | +36 | 1200 | 808 |
| 08-23 | — | — | (2680) | +38 | 1215 | — |
| 08-24 | 5656 | +142 (2 d) | 2715 | +35 | 1245 | 792 |
| 08-25 | 5713 | +57 | 2755 | +40 | 1269 | 770 |
| 08-26 | 5794 | +81 | 2786 | +31 | 1293 | 843 |
| 08-27 | — | — | (2824) | +38 | 1318 | — |
| **08-28** | **5945** | **+151 (2 d)** | **2862** | **+38** | **1327** | **896** |
| 08-29 | — | — | (2911) | +49 | 1366 | — |
| 08-30 | (6100)* | +155 (2 d)* | — | — | — | — |

\* inferred, §4; used for scoring and scenario checks only.

**Saturday-aligned weekly series** (08-29 cases were not extracted, so that entry is interpolated and is flagged wherever used):

| Saturday | cases | Δcases raw | Δcases used | deaths | Δdeaths raw | Δdeaths used |
|---|---|---|---|---|---|---|
| 07-04 | 1561 | 287 | 287 | 506 | 146 | 146 |
| 07-11 | 1926 | 365 | 365 | 702 | 196 | 196 |
| 07-18 | 2344 | 418 | 418 | 930 | 228 | 228 |
| 07-25 | 3200 | 856 | **487** (dump removed) | 1405 | 475 | **239** |
| 08-01 | 3748 | 548 | 548 | 1657 | 252 | 252 |
| 08-08 | 4209 | 461 | **539** (+78 catch-up reassigned) | 1916 | 259 | **301** (+42) |
| 08-15 | 4945 | 736 | **658** (−78) | 2325 | 409 | **367** (−42) |
| 08-22 | 5514 | **569** | 569 | 2642 | 317 | 317 |
| 08-29 | ~6023† | ~509† | ~509† | 2911 | 269 | 269 |

† 08-29 cases interpolated as 5945 + 77.5 = 6022.5. Used only for the weekly display and the 5-week regression; the central path is built on daily rates between curated endpoints, not on this figure.

---

## 5. DRC cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios: the decline is real and roughly −13%/week

Cumulative differences are gap-immune, so the cleanest growth evidence is a rate window compared with the same-length window exactly one week earlier.

| window A (7 days earlier) | rate | window B | rate | ratio B/A |
|---|---|---|---|---|
| 08-16 → 08-22 (6 d, **both endpoints curated**): 5514 − 5021 = 493 | 82.2/day | 08-22 → 08-28 (6 d, both curated): 5945 − 5514 = 431 | 71.83/day | **0.874** |
| 08-15 → 08-21 (6 d): 5458 − 4945 = 513 | 85.5/day | 08-22 → 08-28 (6 d): 431 | 71.83/day | **0.840** |
| 08-14 → 08-21 (7 d): 5458 − 4843 = 615 | 87.9/day | 08-21 → 08-28 (7 d): 5945 − 5458 = 487 | 69.57/day | **0.792** |
| 08-14 → 08-20 (6 d): 5375 − 4843 = 532 | 88.7/day | 08-20 → 08-26 (6 d): 5794 − 5375 = 419 | 69.83/day | **0.788** |
| 08-12 → 08-21 (9 d): 5458 − 4665 = 793 | 88.1/day | 08-21 → 08-30 (9 d, uses inferred 6100): 6100 − 5458 = 642 | 71.3/day | 0.809 over 9 d → **0.848**/wk |

Central matched-window read: **≈0.87/week** (the first row is the only comparison with all four endpoints curated and is worth the most weight).

**Trailing 7-day totals**, which show the same thing and also show where it stalls:
615 (to 08-21) · 569 (to 08-22) · 551 (to 08-24) · 505 (to 08-25) · 504 (to 08-26) · **487 (to 08-28)** · ~515 (to 08-30, using the inferred 6100 and an interpolated 08-23).
Monotone decline from 615 to 487 over one week (ratio 0.792), then a soft uptick to ~515 at 08-30 — which is why I damp the forward ratio slightly rather than extrapolating 0.79.

### 5.2 The longer-window and regression reads are flatter — and that is the main tension

- **Fortnight blocks (gap-immune).** 08-01 → 08-15 (14 d): 4945 − 3748 = 1197 → 85.5/day, centred 08-08. 08-15 → 08-28 (13 d): 5945 − 4945 = 1000 → 76.9/day, centred 08-21.5. Ratio 0.8994 over 13.5 days = 1.929 weeks → per week e^{ln(0.8994)/1.929} = e^{−0.10603/1.929} = e^{−0.05497} = **0.947/week**. Much gentler than 0.87.
- **5-week log-linear regression** on the "Δcases used" column, window ending 08-29 (548, 539, 658, 569, ~509). ln = 6.30628, 6.28972, 6.48920, 6.34388, 6.23245; mean 6.332306; devs −0.026026, −0.042586, +0.156894, +0.011574, −0.099856. With t = 0…4, Σ(t−2)² = 10: Σ(t−2)·dev = 0.052052 + 0.042586 + 0 + 0.011574 − 0.199712 = **−0.09350**; slope = −0.009350 → ratio e^{−0.009350} = **0.9907/week**. Essentially flat — but this window still contains three weeks from the growth phase, and it is dominated by the 658 outlier's effect on the mean.
- **3-week regression** on the last three weeks only (658, 569, 509): ln = 6.48920, 6.34388, 6.23245; mean 6.355177; devs +0.134023, −0.011297, −0.122727; Σ(t−1)² = 2; Σ(t−1)·dev = −0.134023 − 0.122727 = −0.256750; slope = −0.128375 → **0.8795/week**. This agrees with the matched-window read.
- **Regression residual sd** (5-week fit): fitted ln = 6.351006, 6.341656, 6.332306, 6.322956, 6.313606; residuals −0.044726, −0.051936, +0.156894, +0.020924, −0.081156; Σr² = 0.0020004 + 0.0026974 + 0.0246158 + 0.0004378 + 0.0065863 = 0.0363377; /3 → **sd = 0.1101/week** (up from 0.0739 last week, because the 658 week is a genuine outlier). Slope SE = 0.1101/√10 = 0.03482 → 95% CI on the weekly ratio = 0.9907 × exp(±1.96 × 0.03482) = 0.9907 × exp(±0.06825) = **[0.925, 1.061]**. The 5-week fit cannot distinguish decline from flat; the short-window evidence can.

### 5.3 Level at the anchor (2026-08-28)

Endpoint-exact windows, all ending at the anchor, all with curated or unambiguously-corrected endpoints:

- 08-20 → 08-28 (8 d): 5945 − 5375 = 570 → **71.25/day**
- 08-21 → 08-28 (7 d): 487 → **69.57/day**
- 08-22 → 08-28 (6 d): 431 → **71.83/day**
- 08-24 → 08-28 (4 d): 5945 − 5656 = 289 → **72.25/day**
- 08-25 → 08-28 (3 d): 5945 − 5713 = 232 → **77.33/day**
- 08-26 → 08-28 (2 d): 151 → **75.50/day**

Mean of the six = (71.25 + 69.57 + 71.83 + 72.25 + 77.33 + 75.50)/6 = 437.73/6 = **72.96/day**. The short windows (75–77/day) run above the 7-day window (69.6/day), and the inferred 08-28 → 08-30 pair runs at 77.5/day, so the endpoint level is if anything above the trailing average — an argument against extrapolating the steepest ratios.

**λ₀ = 72 cases/day = 504/week at 2026-08-28.** (Set marginally below the six-window mean of 72.96 because a trailing average of a declining series overstates its endpoint; set well above the 7-day figure of 69.6 because the freshest days read 75–77.5.) Method note: last week's λ₀ was also set by averaging overlapping short windows and it was *not* the source of the miss — the growth ratio was.

### 5.4 Corroborating indicators (and the one that argues against a fast decline)

- **`national_suspected_cases_in_isolation` — the counter-signal.** 730 (08-15), 782 (08-17), 837 (08-19), 737 (08-20), 808 (08-22), 792 (08-24), 770 (08-25), 843 (08-26), **896 (08-28, series record)**. Mean over 08-22…08-28 = (808 + 792 + 770 + 843 + 896)/5 = 4109/5 = **821.8**, against 771.5 over 08-15…08-20 — occupancy is **up 6.5%** while confirmations fell ~13%. Two readings: transmission pressure has not eased and confirmations are lab-limited (bearish for the decline), or the net is being cast wider with falling positivity (bullish). This is the single strongest reason the median ratios are 0.90/0.89/0.88/0.87 rather than the observed 0.87 compounding into 0.85/0.83/0.81.
- **`national_cumulative_recovered_cases`:** 1040 (08-15) → 1167 (08-20) → 1200 (08-22) → 1327 (08-28) → 1366 (08-29). Rates: 25.4/day (08-15→08-20), 22.9/day (08-15→08-22), 23.7/day (08-22→08-29). **Flat at ~23–24/day.** Recoveries lag confirmations by 2–3 weeks, so a flat recovery rate now is consistent with the confirmation peak having occurred around 08-10 — it neither confirms nor contradicts the current decline.
- **`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **24 days stale**. An unresolved investigation pool of that size against 5945 confirmed cases keeps batch confirmation live; the 07-22 dump (+369 in one day) is the in-repo precedent. Priced into the right tail, not the median.
- **Daily new suspected cases:** last value 270 (08-04), also stale.

### 5.5 Central path

λ₀ = **72 cases/day (504/week)** at 08-28. Weekly ratios **0.90 / 0.89 / 0.88 / 0.87** (g_k = ln r_k = −0.105361, −0.116534, −0.127833, −0.139262).

Rates: day 0 = 72.00; day 7 = 64.80; day 14 = 57.672; day 21 = 50.751; day 28 = 44.153.

Piecewise-exponential integration (window integral = rate_start × (7/g)(e^{gΔ/7} − 1)):

- **+1 (days 1–9, 08-29…09-06).** Days 1–7: 504 × (0.90 − 1)/(−0.105361) = 504 × 0.94911 = **478.3**. Days 8–9: rate at day 7 = 64.80; factor = (7/−0.116534)(e^{−0.033295} − 1) = (−60.0684)(−0.032747) = 1.96706 → 64.80 × 1.96706 = **127.5**. Total **605.8**. The inferred 08-29/08-30 pair ran at 77.5/day against a modelled ~71.5/day, so nudge up ≈ +9 → **615**.
- **+2 (days 10–16).** Rate at day 9 = 64.80 × e^{−0.033295} = 62.678. Days 10–14: 62.678 × 4.79766 = 300.7. Rate at day 14 = 57.672; days 15–16: 57.672 × 1.96398 = 113.3. Total **414.0** → **415**.
- **+3 (days 17–23).** Rate at day 16 = 57.672 × 0.964135 = 55.603. Days 17–21: 55.603 × 4.77862 = 265.7. Rate at day 21 = 50.751; days 22–23: 50.751 × 1.96073 = 99.5. Total **365.2** → **365**.
- **+4 (days 24–30).** Rate at day 23 = 50.751 × 0.960992 = 48.771. Days 24–28: 48.771 × 4.75934 = 232.1. Rate at day 28 = 44.153; days 29–30 (continuing at 0.87): 44.153 × 1.96073 = 86.6. Total **318.7** → **320**.

Medians **615 / 415 / 365 / 320**; total 30-day new cases **1715**.

Cumulative medians: 5945 + 615 = **6560** → **6975** → **7340** → **7660**.

Weekly-equivalents: +1 = 615 × 7/9 = **478.3**, then 415, 365, 320 — monotone declining, with implied ratios 415/478 = 0.868, 365/415 = 0.880, 320/365 = 0.877, i.e. the path really does encode ~0.87/week after the first (damped) week. (The raw +1 median of 615 exceeds the +2 median of 415 only because the +1 window is 9 days.)

**Scenario bracket over the 30-day horizon.** Flat at the anchor rate 72/day → 2160 (cumulative 8105). Flat at the last observed trailing-7 (487/week = 69.6/day) → 2087 (8032). Fortnight-block decline 0.947/week → ~1980 (7925). Pure 0.87/week decline from 504/week → ∫₀³⁰ 72 e^{−0.139262 t/7} dt = 72 × 50.2649 × (1 − e^{−0.596837}) = 3619.1 × 0.449435 = **1627** (7572). Steep 0.79/week → ~1230 (7175). Continued 5-week-fit near-flat 0.991/week → ~2140 (8085). The median (1715) sits between the pure-0.87 decline and the fortnight-block read, and well inside the bracket.

---

## 6. DRC deaths — CFR read (arithmetic)

**Level.** Deaths are observed one day past the anchor (2911 on 08-29), which tightens the near term.
- 08-22 → 08-28 (6 d): 2862 − 2642 = 220 → **36.67/day**
- 08-21 → 08-28 (7 d): 2862 − 2606 = 256 → **36.57/day**
- 08-22 → 08-29 (7 d): 2911 − 2642 = 269 → **38.43/day**
- 08-24 → 08-29 (5 d): 2911 − 2715 = 196 → **39.20/day**
- 08-25 → 08-28 (3 d): 2862 − 2755 = 107 → **35.67/day**
- 08-26 → 08-28 (2 d): 76 → **38.00/day**

Mean of the six = 224.54/6 = 37.42. **λ_D = 37.5 deaths/day (262.5/week) at the anchor.**

**Death growth.** 08-15 → 08-21 (6 d) = 281 → 46.83/day versus 08-22 → 08-28 (6 d) = 36.67/day → **0.783/week**. 08-14 → 08-21 (7 d) = 334 → 47.71/day versus 08-21 → 08-28 (7 d) = 36.57/day → **0.766/week**. 08-15 → 08-22 (7 d) = 317 → 45.29/day versus 08-22 → 08-29 (7 d) = 38.43/day → **0.849/week**. Fortnight blocks: 08-01 → 08-15 = 668/14 = 47.7/day versus 08-15 → 08-29 = 586/14 = 41.9/day → 0.877 over 2 weeks → **0.937/week**. Same structure as cases: short matched windows say ~0.78–0.85, the fortnight block says ~0.94.

**Crude cumulative CFR:** 192/808 = 0.238 (06-14) · 967/2423 = 0.399 (07-19) · 1707/3802 = 0.449 (08-02) · 2325/4945 = 0.470 (08-15) · 2557/5375 = 0.4757 (08-20) · **2862/5945 = 0.4814 (08-28)**.

**Same-window incremental death:case ratio** — the best-pinned parameter in this dataset:

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 07-18 → 07-25 (organic) | 239 | 487 | 0.491 |
| 07-25 → 08-01 | 252 | 548 | 0.460 |
| 08-01 → 08-15 (2-week block, gap-immune) | 668 | 1197 | 0.558 |
| 08-15 → 08-22 (7 d, both endpoints curated) | 317 | 569 | 0.557 |
| 08-20 → 08-28 (8 d, both curated) | 305 | 570 | 0.535 |
| 08-21 → 08-28 (7 d) | 256 | 487 | 0.526 |
| 08-22 → 08-28 (6 d, both curated) | 220 | 431 | 0.511 |
| 08-15 → 08-28 (13 d, both curated) | 537 | 1000 | 0.537 |
| 08-08 → 08-28 (20 d, both curated) | 946 | 1736 | 0.545 |
| 08-01 → 08-28 (27 d) | 1205 | 2197 | 0.549 |

Stable at **0.51–0.56**, easing slightly from last week's 0.545 read. **Point estimate 0.535; working band [0.45, 0.62].**

**Resolved-outcome CFR:** 2325/3365 = 0.6909 (08-15) · 2557/3724 = 0.6866 (08-20) · **2862/(2862+1327) = 2862/4189 = 0.6832 (08-28)** · 2911/(2911+1366) = 2911/4277 = 0.6806 (08-29). Stable, drifting marginally down. **Unresolved confirmed pool at the anchor = 5945 − 2862 − 1327 = 1756 cases**, which at a 0.683 eventual CFR alone owes **~1200 further deaths**. This is why the near-term death floor is sticky and why weekly deaths are not bounded above by weekly new cases.

**Central path — two independent methods.**

- *Same-window ratio 0.535 applied to the case medians* (615, 415, 365, 320): 329.0, 222.0, 195.3, 171.2. Total **917.5**.
- *Direct death-series extrapolation* from 37.5/day at 08-28 with weekly ratios **0.92 / 0.90 / 0.89 / 0.88** (deaths lag cases by ~1 week, so they decay one step behind the case ratios): +1 = 262.5 × 0.959441 (days 1–7) + 34.50 × 1.97006 (days 8–9) = 251.9 + 68.0 = **319.8**; +2 = 33.477 × 4.81609 + 31.05 × 1.96398 = 161.2 + 61.0 = **222.2**; +3 = 30.033 × 4.79766 + 27.635 × 1.96398 = 144.1 + 54.3 = **198.4**; +4 = 26.644 × 4.77862 + 24.319 × 1.96073 = 127.3 + 47.7 = **175.0**. Total **915.4**.

The two methods agree to within 0.3%. Blend and round, nudging +1 up slightly because the one observed post-anchor day (08-29) added +49 against a modelled 37.5: **330 / 220 / 195 / 175** (total **920**). Cumulative: 2862 → **3192** → **3412** → **3607** → **3782**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **330** | 3192 | 330/615 = 0.537 | 3192/6560 = 0.4866 |
| +2 | **220** | 3412 | 220/415 = 0.530 | 3412/6975 = 0.4892 |
| +3 | **195** | 3607 | 195/365 = 0.534 | 3607/7340 = 0.4914 |
| +4 | **175** | 3782 | 175/320 = 0.547 | 3782/7660 = 0.4937 |

All four same-window ratios sit inside the observed 0.51–0.56 and well inside [0.45, 0.62]. Weekly-equivalent new deaths: 330 × 7/9 = 256.7, then 220, 195, 175 — monotone. Implied cumulative CFR climbs 0.4814 → 0.4937, converging toward but staying well below the 0.683 resolved-outcome ratio, which is the expected arithmetic while a 1756-case unresolved pool progressively resolves.

Floor sanity against already-known data: deaths were 2911 on 08-29, so the +1 cumulative median of 3192 requires 281 more deaths over 08-30 → 09-06 (8 days) = 35.1/day, against a current 37–39/day. Consistent.

---

## 7. DRC intervals

Bands are placed on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are set as multipliers on the window total; cumulative bands are built by summing the weekly deviations from the median and shrinking the running sum by **1.00 / 0.95 / 0.92 / 0.90** (trend error dominates and is near-perfectly correlated across weeks).

**Width calibration from the fit.** The 5-week fit has residual sd **0.1101/week** and is centred on the week ending 08-15. The horizons sit k = 3.14, 4.14, 5.14, 6.14 weeks past that centre. Prediction sd = 0.1101 × √(1/5 + k²/10 + 1) = **0.1628, 0.1879, 0.2158, 0.2455**, giving 90% multipliers (×exp(±1.645 sd)) of ×(0.765, 1.307) at +1 rising to ×(0.668, 1.497) at +4, and 50% multipliers (×exp(±0.6745 sd)) of ×(0.896, 1.116) to ×(0.847, 1.180).

These are wider than last week's statistical widths (because the 658 outlier inflated the residual sd), but they still cannot see:
1. **Extraction fragility.** Case values were simply not extracted on 3 of the 8 days 08-23…08-30, and the 08-30 row emitted an unidentifiable `39` (§4). A horizon week can be truncated by extraction failure or inflated by the subsequent catch-up — both have now happened in this series.
2. **Batch confirmation.** 13,393 suspected cases were under investigation at the last measurement (08-04, now 24 days stale); the 07-22 precedent added +369 cases and +236 deaths in a single day.
3. **Model uncertainty about the decline rate.** The matched windows say 0.79–0.87/week; the fortnight blocks say 0.95; the 5-week fit's 95% CI is [0.925, 1.061] and includes 1.0. Isolation occupancy hit a series record of 896 on the anchor date. Both "the decline accelerates to a burnout" and "the plateau resumes" are live.

I therefore inflate the statistical widths by ~1.15× on the log scale and skew them, keeping the right tail fat (mechanisms 1–2) and stretching the left tail (a faster burnout plus reporting truncation). I also require **absolute** interval widths to be non-decreasing with horizon, which — because the medians are now falling — forces the relative bands to widen substantially by +4. That is deliberate: at +4 the honest range runs from a fast burnout to a batch-dump-driven re-acceleration.

Multipliers used on the window total:

| horizon | cases 50% | cases 90% | deaths 50% | deaths 90% |
|---|---|---|---|---|
| +1 | ×(0.878, 1.122) | ×(0.748, 1.325) | ×(0.894, 1.121) | ×(0.773, 1.303) |
| +2 | ×(0.819, 1.205) | ×(0.614, 1.518) | ×(0.818, 1.205) | ×(0.636, 1.523) |
| +3 | ×(0.795, 1.260) | ×(0.562, 1.644) | ×(0.795, 1.256) | ×(0.590, 1.641) |
| +4 | ×(0.766, 1.328) | ×(0.516, 1.781) | ×(0.743, 1.286) | ×(0.514, 1.743) |

Deaths are proportionally tighter than cases at the short horizons: the death series is gap-free and unambiguous through 08-29, the 1756-case unresolved pool makes the floor sticky, and the same-window ratio is pinned by six independent windows all giving 0.51–0.56.

Resulting **case new** bands: +1 460/540/**615**/690/815 · +2 255/340/**415**/500/630 · +3 205/290/**365**/460/600 · +4 165/245/**320**/425/570.
- +1 lo90 460 over 9 days = 51/day, a 29% break below the anchor rate; but the inferred 08-30 point already implies ~155 cases in days 1–2, so 460 needs only ~44/day thereafter — a genuine floor, not an impossibility.
- +4 lo90 165/week = 23.6/day, about one-third the current rate, implying a sustained ~−24%/week decline. The steepest matched window observed so far is −21%/week, so this is a fast-burnout floor.
- +4 hi90 570/week = 81/day, above the current 72/day — the batch-dump-plus-re-acceleration corner, which record isolation occupancy (896) and a 13,393-case investigation pool keep live.

Resulting **death new** bands: +1 255/295/**330**/370/430 · +2 140/180/**220**/265/335 · +3 115/155/**195**/245/320 · +4 90/130/**175**/225/305.
- +1 lo90 255 requires only 206 further deaths over the 8 days after 08-29 = 25.8/day, below the lowest recent daily increment (+31). A floor.
- +4 lo90 90/week = 12.9/day is hard to reconcile with ~1200 deaths owed by the unresolved pool, which is precisely why it is the 5th percentile and not the median.

Widths, all monotonically non-decreasing with horizon:
- cases new — 90%: 355, 375, 395, 405 · 50%: 150, 160, 170, 180
- cases cumulative — 90%: 355, 695, 1035, 1375 · 50%: 150, 290, 440, 595
- deaths new — 90%: 175, 195, 205, 215 · 50%: 75, 85, 90, 95
- deaths cumulative — 90%: 175, 351, 529, 711 · 50%: 75, 152, 230, 310

**CFR coherence at the bounds (+4):** hi90 deaths 4205 / median cases 7660 = 0.549 and / hi90 cases 8470 = **0.4965**; lo90 deaths 3494 / median cases 7660 = 0.456 and / lo90 cases 7095 = **0.4925**. All below the 0.683 resolved-outcome ceiling and around the 0.535 incremental ratio. **Upper-tail capacity check:** the +4 hi90 death increment is 4205 − 2862 = 1343, against an available 1756 × 0.683 = 1200 owed by the unresolved pool plus (8470 − 5945) × 0.535 = 1351 from hi90 new cases, i.e. ~2551 — feasible, not arithmetically impossible.

---

## 8. Uganda

**Fifth consecutive week with no new case data. `dashboard_updated_relative` has moved 7 → 10 → 21 → 28 → "Updated 35 days ago" while `dashboard_as_of_date` stays at 2026-07-28, and the snapshot CSV is byte-unchanged from last week. This remains a hazard-of-reintroduction statement, not a curve extrapolation. Medians are "no change"; the upper tails carry all the content.**

Evidence from `numerical_data_uganda_cases.csv` (read in full, 66 rows): cumulative confirmed 1 (05-15) → 19 (06-05) → **20 (06-21, +1)**, then **0 new on every one of the 37 days from 06-22 to 07-28**. From the last confirmed case (06-21, doy 172) to forecast_date (09-01, doy 244) is **72 days**, 30 days beyond the 42-day (2 × 21) end-of-outbreak clock — but that clock cannot be run on a dashboard that stopped publishing case data 35 days ago.

Evidence from the 07-28 snapshot: active contacts under follow-up **0**; 821 of 831 listed contacts completed 21-day follow-up; current admissions **0**; 18 recoveries + 2 deaths = 20, so **all known cases are resolved and no deaths are pending**; 15 imported / 5 local; 5465 travellers screened; 604 alerts / 594 verified; total persons tested 3525 (up from 2482 at 07-21 — last week's new negative evidence, unchanged this week).

**Hazard arithmetic.** 0 detected events in 06-21 → 07-28 = 37 days = **5.286 weeks** (the case-observation window has not lengthened, so the point estimate is unchanged). Jeffreys/Gamma(0.5) posterior mean = 0.5/5.286 = **0.0946 events/week** (rule-of-three 95% upper = 3/5.286 = 0.568/week).

- P(≥1 case in any single week) = 1 − e^{−0.0946} = **0.090** ≪ 0.25 → **median = lo50 = lo90 = 0 new cases and 0 new deaths at every horizon.**
- Expected events since the anchor, μ = 0.0946 × (days/7); P(≥1) = 1 − e^{−μ}: +1 (40 d = 5.714 wk) μ = 0.5405 → **0.418**; +2 (47 d = 6.714 wk) μ = 0.6352 → **0.470**; +3 (54 d = 7.714 wk) μ = 0.7298 → **0.518**; +4 (61 d = 8.714 wk) μ = 0.8244 → **0.562**.
- Because the metric is the **reported** count, multiply by the probability the dashboard publishes case data by the horizon. After a 35-day freeze: **0.46 / 0.56 / 0.64 / 0.70** (a step below last week's 0.50/0.60/0.68/0.74 at the equivalent lags, since a longer freeze is itself evidence of a slower publication process). P(≥1 reported) = **0.192, 0.263, 0.332, 0.393**. At matching *dates* these track last week's numbers closely (09-13: 0.320 then, 0.332 now; 09-20: 0.383 then, 0.393 now), so the two runs are internally consistent.
- **hi50 (75th pct).** Requires P(≥1) > 0.25. +1 (0.192) no; +2 (0.263), +3 (0.332), +4 (0.393) yes. → **hi50 cumulative cases 20, 21, 21, 21**; hi50 new cases 0, 1, 1, 1.
- **hi90 (95th pct).** Required conditional P(cluster ≥ k | ≥1 reported) = 0.05 / P(≥1 reported) = 0.260, 0.190, 0.151, 0.127. Cluster-size distribution from in-repo evidence only: the series contains single-day batches of **+6** (06-02) and **+3** (05-24, 06-05), and 5 local cases arose from 15 importations (secondary ratio 0.33), so mean cluster ~3 with a long right tail; a resumed dashboard would also publish several accrued cases at once. Reading k off that tail gives k ≈ 5, 7, 8, 9 → **hi90 cumulative cases 25, 27, 28, 29**.
  At matching dates this is **one to two cases tighter** than last week (which gave 26 at 09-06, 28 at 09-13, 30 at 09-20). Three reasons, all from data read this run: (i) the DRC source epidemic is now **declining** (72/day at 08-28 against 86/day at 08-20 and ~94/day at 08-15), so importation pressure is falling rather than flat; (ii) 72 days have now elapsed since Uganda's last confirmed case, 30 days past the 42-day clock; (iii) the freeze is a week longer, lowering P(reported).
- **hi90 weekly-new cases = 5, 5, 6, 6.** At +1, "new" is by definition cumulative − anchor, so it must equal 25 − 20 = 5 (over a 40-day window from a stale anchor). The 7-day windows at +2…+4 carry 5–6 not because a constant-hazard week's honest 95th percentile is that high (it is ~1), but because the dominant scenario is a long-frozen dashboard resuming and publishing several accrued cases at once.
- **Deaths.** All 20 cases resolved (18 recoveries + 2 deaths), 0 current admissions, 0 active contacts ⇒ no deaths pending among known cases ⇒ median/lo50/lo90/hi50 new deaths 0 and cumulative 2 throughout. hi50 stays 2 because P(≥1 death) ≈ 0.393 × ~0.4 = 0.157 < 0.25 even at +4. hi90 new deaths **1, 1, 1, 2**; hi90 cumulative deaths **3, 3, 3, 4** (the +1 pair is consistent by construction: 3 − 2 = 1). Consistency check: at +4 that is 2 extra deaths against 9 extra cases = **0.22**, between Uganda's observed 2/20 = 0.10 (early-detected importations) and DRC's 0.535.

**Where the data were too thin for a defensible forecast.** Uganda's case series has not advanced in five weeks. The medians are not a curve forecast — they are the statement "the most likely reported count is unchanged, because there is nothing to report and no one reporting." Any Uganda number below +1 should be read as a hazard bound, not an epidemic projection.

---

## 9. Key assumptions and limitations

1. **The central DRC path is now a genuine decline (weekly ratios 0.90 / 0.89 / 0.88 / 0.87), replacing last week's plateau.** The decline rests on matched same-length windows one week apart, which are immune to the missing intermediate days: 0.874 (both endpoint pairs fully curated), 0.840, 0.792, 0.788, 0.848. Deaths independently give 0.783, 0.766, 0.849. Trailing 7-day case totals fell 615 → 569 → 551 → 505 → 504 → 487 over one week.
2. **But the decline is damped relative to the observed 0.87, for three data-based reasons.** (i) `national_suspected_cases_in_isolation` hit a **series record of 896 on the anchor date**, with the 08-22…08-28 mean (821.8) above the 08-15…08-20 mean (771.5) — transmission pressure has not eased. (ii) The fortnight blocks (85.5/day → 76.9/day, centres 13.5 days apart) imply only 0.947/week, and the 5-week regression's 95% CI on the ratio, [0.925, 1.061], still includes 1.0. (iii) The freshest (inferred) days 08-29/08-30 ran at 77.5/day, above the anchor rate of 72/day. A pure 0.87/week path would give 1627 new cases over 30 days; flat would give 2160; the chosen path gives **1715**.
3. **This is the third consecutive week the prior median has been too high, and the correction is to the growth ratio, not the level.** Percentiles of the outturn under successive forecasts: ~87th (08-11), ~17–24th (08-18), ~11–13th (08-25). λ₀ has been set by averaging overlapping short windows for two weeks now and was not the source of the last two misses; the ratio was (0.99/0.98/0.97/0.96 against a realised ~0.87). I have stopped damping toward flat.
4. **λ₀ = 72 cases/day and 37.5 deaths/day at 2026-08-28**, from six overlapping curated windows each (cases 71.25 / 69.57 / 71.83 / 72.25 / 77.33 / 75.50 at 8/7/6/4/3/2-day lengths, mean 72.96; deaths 36.67 / 36.57 / 38.43 / 39.20 / 35.67 / 38.00, mean 37.42).
5. **The anchor needs no inference.** 2026-08-28 cases 5945 and deaths 2862 appear identically in the combined CSV row and as the curated GitHub series' `latest_value` in the metadata, and that series was re-downloaded this run. I passed over the fresher 08-29 and 08-30 rows precisely because their columns are mislabelled.
6. **The 2026-08-30 parsing artefact was handled explicitly (§4).** `6100` in the recovered slot is read as **cumulative confirmed cases** (recovered was 1366 the day before and is monotone; 5945 + 2 days × ~73/day = 6091, within 0.15%) and is used **only** for scoring §3 and as a scenario check. `39` **cannot be identified** against any indicator in the file and is **discarded** rather than guessed. Neither value enters the anchor or any rate window.
7. **Column transpositions remain pervasive and were resolved by magnitude/continuity, using `grid_indicators_found` as the diagnostic.** 08-21: cases 5458 / deaths 2606 (stored as cases 2606 / recovered 5458). 08-23, 08-27, 08-29: the "cases" slot holds deaths (2680, 2824, 2911) and the case value was not extracted at all. 08-12/13/14 remain transposed on deaths. Last week's inference that 08-22's 2642 was deaths has now been **vindicated** by the curated backfill (08-22 = 5514 / 2642 / 1200).
8. **Deaths use a same-window ratio of 0.535**, from ten windows spanning 0.51–0.56 near the anchor (08-20→08-28 = 0.535, 08-21→08-28 = 0.526, 08-22→08-28 = 0.511, 08-15→08-28 = 0.537, 08-08→08-28 = 0.545, 08-01→08-28 = 0.549). Cross-checked against direct extrapolation of the death series (917.5 vs 915.4 total deaths — 0.3% apart). Weekly deaths are not capped by weekly new cases: **1756 confirmed cases were unresolved at the anchor, owing ~1200 further deaths** at the observed 0.683 resolved CFR.
9. **The 07-22 dump (+369 cases / +236 deaths) is still treated as a one-off**, retained in the anchor and excluded from forward rates — no recurrence in the 37 days to 08-28. The ~13,400 cases under investigation (last measured 08-04, now 24 days stale) mean a second dump remains live; that is what the fat right tail is for, not the median.
10. **Corroborating DRC indicators are partly stale.** `national_suspected_cases_under_investigation` and daily new suspected cases stop at 08-04 (24 days), suspected deaths at 07-11. Only the confirmed-case, confirmed-death, recovered and isolation series reach the anchor. The decline assessment rests on those four.
11. **Uganda's anchor is 35 days stale and the dashboard has not refreshed its case data for five weeks.** The medians assume nothing happened in the unobserved 07-29 → 09-01 window; they are hazard-of-reintroduction numbers and **would not be defensible as a curve forecast**. Upper tails were tightened by one to two cases at matching dates, justified by the now-declining DRC source epidemic, 72 days since Uganda's last case, and the longer publication freeze.
12. **No qualitative/narrative source exists in this repository**, so interval widths could not be informed by response-capacity, vaccination-coverage, insecurity or data-contestation reporting. This is a pure time-series read; DRC intervals are inflated ~1.15× beyond the statistical fit and skewed, and absolute widths are forced non-decreasing with horizon (§7).
13. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover. Reported confirmed cases are a lower bound on true infections, and the DRC case count in particular is depressed by an extraction pipeline that lost case values on 3 of the last 8 days. No forecast is offered for any other country: nothing in the repository documents transmission elsewhere.

---

## 10. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths non-decreasing with horizon for every country × metric × type (DRC widths listed in §7; Uganda cases-cumulative 90% widths 5, 7, 8, 9 and 50% widths 0, 1, 1, 1; cases-new 90% widths 5, 5, 6, 6 and 50% widths 0, 1, 1, 1; deaths-cumulative and deaths-new 90% widths 1, 1, 1, 2 and 50% widths 0, 0, 0, 0). ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 minimum 6405 > 5945; DRC deaths lo90 minimum 3117 > 2862; Uganda lo90 = 20 and 2 = the anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 5945 + 615 + 415 + 365 + 320 = **7660** ✔; DRC deaths 2862 + 330 + 220 + 195 + 175 = **3782** ✔; Uganda 20 + 0×4 = 20 ✔ and 2 + 0×4 = 2 ✔.
- At +1, cumulative = anchor + new at **every** quantile: DRC cases 5945 + 460/540/615/690/815 = 6405/6485/6560/6635/6760 ✔; DRC deaths 2862 + 255/295/330/370/430 = 3117/3157/3192/3232/3292 ✔; Uganda cases 20 + 0/0/0/0/5 = 20/20/20/20/25 ✔; Uganda deaths 2 + 0/0/0/0/1 = 2/2/2/2/3 ✔.
- Implied DRC cumulative CFR 0.4866 → 0.4937 against 0.4814 observed at the anchor, bounded above by the 0.683 resolved-outcome ratio; implied same-window death:case ratios 0.537, 0.530, 0.534, 0.547 against ten observed windows at 0.511–0.558 and a working band [0.45, 0.62]. Bound-level CFRs at +4 range 0.456–0.549, all below the resolved ceiling. ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 data rows + header; header matches the specified schema and the row structure of `forecasts/numbers/2026-08-25.csv` exactly. ✔
- Horizon dates are the four Sundays 09-06 / 09-13 / 09-20 / 09-27, all on/after forecast_date 2026-09-01, weekday verified by day-of-year arithmetic anchored on 2000-01-01 = Saturday and independently confirmed against the Uganda metadata string "Tuesday, 28 July 2026"; DRC `days_from_anchor` 9/16/23/30 (the +1 window is 9 days, handled explicitly in the rate integration), Uganda 40/47/54/61. ✔
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `forecasts/numbers/2026-08-25.csv`. ✔
