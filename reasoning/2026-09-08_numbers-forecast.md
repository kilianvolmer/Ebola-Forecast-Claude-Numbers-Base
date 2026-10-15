# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-08 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-09-08.csv`
**Prior companion:** `reasoning/2026-09-01_numbers-forecast.md` + `forecasts/numbers/2026-09-01.csv` (used as a prior and scored in §3, not copied).

**Headline change: the DRC case curve is a plateau, not a decline.** The curated INSP series has been backfilled and now runs unbroken through **2026-09-05** with every previously-missing or mislabelled day resolved. On that clean series the last three Saturday-weeks of new confirmed cases are **569 / 527 / 563** — flat. Last week's central path assumed weekly ratios 0.90/0.89/0.88/0.87 on a λ₀ of 72 cases/day; the realised rate was ~82.6/day and the +1 median came in **~17% too low**. This week the level moves up to **λ₀ = 82 cases/day** and the ratios move to a mild **0.97 / 0.96 / 0.95 / 0.94**. Deaths, by contrast, *are* declining (weekly 365 → 317 → 269 → 264) and the incremental death:case ratio has fallen from ~0.56 to ~0.47, so the death path decays faster than the case path.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-09-05** (107 data rows); also recovered, suspected-in-isolation, suspected-under-investigation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now run to **2026-09-05** and were **downloaded this run** (`downloaded_this_run: true`) for cases (`latest_value` **6604**), deaths (**3175**), recovered (**1548**) and isolation (**851**). Suspected cases and under-investigation still stop at **2026-08-04** (270; 13393); suspected deaths at 2026-07-11 (91). `insp_fallback` for 2026-09-05 (SitRep N°114) has `values: {}` — no parser values were needed because the curated series already covers that date. `insp_gap_fallbacks` now carry **correctly-labelled four-indicator** rows for 08-16, 08-18, 08-21, 08-23, 08-27, 08-29 (e.g. 08-23 = cases 5584 / deaths 2680 / recovered 1215 / isolation 846), and `insp_parser_preferred_overrides` gives 08-25 = 5713 / **2744** / 1269 / 770 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows; series end unchanged for a **sixth** week). Last non-zero day = **2026-06-21** (+1 → cumulative 20); all 37 days 06-22 → 07-28 are `0` |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and 2026-07-28 — **byte-unchanged from last week** (still the single field difference `total_persons_tested` 2482 → 3525) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_as_of_text = "Tuesday, 28 July 2026"`, `case_series_end = 2026-07-28`, `case_series_rows = 66`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 3525`, **`dashboard_updated_relative = "Updated 42 days ago"`** (35 → 42 since last week) |
| `data/processed/outdated_INSP_reports.csv` | Housekeeping only (3 superseded SitRep PDFs); no numbers used |
| `forecasts/numbers/2026-09-01.csv` | Prior forecast, scored in §3 |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Absent from the repo**, so the curated series is inspected via the metadata `latest_date`/`latest_value` fields plus the merged combined CSV |

Still **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text). Every number below is arithmetic on the two numeric series. Sole authority per country — INSP (the DRC national MoH institute) for DRC, Uganda MoH dashboard for Uganda — so there are no inter-organisation conflicts to reconcile. The two *within*-INSP conflict classes recorded in the metadata (`github_parser_conflicts`, all resolved `github_retained`; and `insp_parser_preferred_overrides` for 08-08 and 08-25) are already applied in the combined CSV, and the anchor date is covered directly by the re-downloaded curated series.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `..._confirmed_deaths` for DRC; `cumulative_confirmed_cases` / `cumulative_deaths` for Uganda). Suspected cases/deaths are **not** included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large epidemic, reported cases on a plateau) and Uganda (cross-border chain: 15 imported + **5 local** cases, i.e. a genuine transmission chain, not medevac-only; contained-but-not-closed, so it still counts).

**Week-ending verification.** Day-of-year (2026 is not a leap year): Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273. So a July date = 181 + d, August = 212 + d, September = 243 + d, October = 273 + d.

The independent weekday fix is `dashboard_as_of_text = "Tuesday, 28 July 2026"` in the Uganda metadata → **2026-07-28 (doy 209) is a Tuesday.** Everything else follows by doy subtraction mod 7:

- 2026-09-05 → doy 248; 248 − 209 = 39; 39 mod 7 = 4 → Tue + 4 = **Saturday** (DRC anchor).
- 2026-09-08 → doy 251; 42; 42 mod 7 = 0 → **Tuesday** (forecast_date; consistent with the run cadence).
- 2026-09-13 → doy 256; 47; 47 mod 7 = 5 → Tue + 5 = **Sunday** ✔
- 2026-09-20 → doy 263; 54; 54 mod 7 = 5 → **Sunday** ✔
- 2026-09-27 → doy 270; 61; 61 mod 7 = 5 → **Sunday** ✔
- 2026-10-04 → doy 277; 68; 68 mod 7 = 5 → **Sunday** ✔

So the next four **Sunday** week-endings on/after forecast_date are **2026-09-13, 09-20, 09-27, 10-04**. (2026-09-06 was last week's +1 and is now in the past; it is scored in §3.)

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-09-05** | **6604** | **3175** | `DRC_numerical_data_daily.csv` last row, **dual-sourced**: identical to the curated GitHub series' `latest_value` for cases (6604), deaths (3175), recovered (1548) and isolation (851) in the metadata, and all four of those files were re-downloaded this run. No column inference, no transposition correction, no fallback values needed |
| Uganda | **2026-07-28** | **20** | **2** | Uganda snapshot CSV row 2026-07-28 + cases CSV last row + metadata |

Unlike the last three runs I anchor on the **freshest** DRC row. The 09-05 row is not a two-indicator SitRep fallback: the curated series covers it for all four live indicators, and the `insp_fallback` block for 09-05 carries an empty `values` map precisely because nothing had to be scraped. This is the first week since early August with no anchor-side data-integrity caveat.

`days_from_anchor` (doy subtraction): DRC 256−248 = **8**, 263−248 = **15**, 270−248 = **22**, 277−248 = **29** (the +1 window is **8 days**, 09-06…09-13; +2/+3/+4 are clean 7-day weeks — handled explicitly in every rate integration below). Uganda 256−209 = **47**, **54**, **61**, **68**.

---

## 3. Scoring the 2026-09-01 forecast — the median was ~17% too LOW, reversing three weeks of being too high

Prior +1 horizon was **2026-09-06**, one day past the end of the current file. Best estimate of the outturn:

- **Cases at 09-06.** 6604 (09-05, curated) + one day at the trailing rate. Trailing daily increments 08-30…09-05 are 59, 86, 64, 92, 94, 86, 82 (mean 80.4); Sundays run low (see §5.4) and 09-06 is a Sunday, so use ~84 (the 6-day 08-30→09-05 rate) shaded to the Sunday mean of 68 → take **~84** → **≈6688**.
- **Deaths at 09-06.** 3175 + one day at the trailing 7-day rate of 264/7 = 37.7 → **≈3213**.

| Prior +1 target (2026-09-06) | lo90 | lo50 | median | hi50 | hi90 | best estimate of outturn | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases cumulative | 6405 | 6485 | 6560 | 6635 | 6760 | **≈6688** | ~84th |
| DRC deaths cumulative | 3117 | 3157 | 3192 | 3232 | 3292 | **≈3213** | ~63rd |

In increment space (where the band was placed, off the 5945 anchor): cases increment outturn 6688 − 5945 = **743** against a median of 615 — the median was **17% low**; 743 sits between the 75th percentile (690) and the 95th (815), interpolating to ≈**84th percentile**. Deaths increment 3213 − 2862 = **351** against a median of 330 — 6% low, ≈**63rd percentile**. The 90% band contained both outturns again (five weeks running).

**Diagnosis — the correction I am making, and why last week's read was wrong.** Percentile history: 2026-08-11 ≈ 87th, 08-18 ≈ 17–24th, 08-25 ≈ 11–13th, 09-01 ≈ 84th (cases). Last week I explicitly "stopped damping toward flat" after three high medians and adopted 0.90/0.89/0.88/0.87 with λ₀ = 72/day. Both moves were wrong in the same direction:

1. **λ₀ was too low.** At 08-28 the six overlapping short windows averaged 72.96/day and the 7-day window gave 69.57/day. But those windows were depressed by a genuine local trough: the 7-day totals ending 08-28/08-29/08-30 were 487 / 527 / 516, against 563 for the week ending 09-05. Setting λ₀ *below* the short-window mean compounded the error.
2. **The decline was a dip, not a trend.** The now-complete series shows the matched-window ratio recovering above 1: windows ending 09-01 through 09-05 give **1.063, 1.087, 1.174, 1.185, 1.068** (§5.1). The 0.874 matched-window ratio I leaned on at 08-28 was real but transient.

**Prior inferences now checkable — all vindicated.** (i) I read the 08-30 `6100` in the recovered slot as **cumulative confirmed cases**; the curated backfill gives 08-30 = **6100** cases exactly. (ii) I read 08-21 as cases 5458 / deaths 2606 (transposed); the backfill gives **5458 / 2606 / 1182**. (iii) I read 08-23/08-27/08-29 "cases"-slot values 2680/2824/2911 as **deaths**; the backfill gives deaths 2680/2824/2911 with cases 5584/5863/6041. (iv) The unidentifiable `39` on 08-30 was discarded; it never appears in the backfilled row (08-30 = 6100/2950/1383/814), confirming the decision to discard rather than guess. **One prior figure needs correcting:** I used 2755 for 08-25 deaths; the curated/parser-preferred value is **2744** (metadata `insp_parser_preferred_overrides`). And my weekly table used 4209 for 08-08; 4209 is the **08-07** value and 08-08 = **4294**, which raises the 08-01→08-08 week from 461/539 to **546** and lowers 08-08→08-15 from 736/658 to **651**. Both corrections are applied below.

Retained judgements: the **07-22 dump** (+369 cases / +236 deaths in one day) is still a one-off — no recurrence in the 45 days to 09-05 — kept in the anchor, excluded from forward rates. The **08-06 row** (metadata: cases 4120 / deaths 1887 / suspected 22, only three grid indicators) is now consistent with its neighbours (08-05 broken, 08-07 = 4209) and is left in the cumulative series but not used as a rate endpoint. The **08-05 row** (metadata: cases "1", deaths "850", recovered "1") remains a mis-parsed grid and is excluded from every window.

---

## 4. DRC — data integrity: the series is now clean through the anchor

This is the first week in which the previously-flagged extraction problems have been **resolved by the upstream curated pipeline** rather than by my inference. All the days I had to reconstruct in the 08-12 → 08-30 stretch now carry four correctly-labelled indicators.

| date | cases | deaths | recovered | isolation | status |
|---|---|---|---|---|---|
| 08-21 | 5458 | 2606 | 1182 | 798 | **backfilled** (was transposed; my inference confirmed) |
| 08-23 | 5584 | 2680 | 1215 | 846 | **backfilled** (cases were previously not extracted) |
| 08-25 | 5713 | **2744** | 1269 | 770 | parser-preferred override; deaths corrected from my 2755 |
| 08-27 | 5863 | 2824 | 1318 | 795 | **backfilled** |
| 08-29 | 6041 | 2911 | 1366 | 619 | **backfilled** |
| 08-30 | 6100 | 2950 | 1383 | 814 | **backfilled** — the `6100`-as-cases reading confirmed, the stray `39` gone |
| **09-05** | **6604** | **3175** | **1548** | **851** | **curated `latest_value` for all four — the anchor** |

Residual known defects, all outside every window used below: **08-05** (cases "1", deaths "850", recovered "1" — mis-parsed); **08-12/08-13/08-14** where the metadata gap-fallbacks set `national_cumulative_recovered_cases` equal to the case value (4665/4727/4843) — the combined CSV correctly leaves recovered blank on those days, and the deaths (2184/2214/2272) are continuous with 2128 (08-11) and 2325 (08-15), so the earlier transposition worry is resolved in favour of the stored deaths; date gaps at 06-12, 06-26, 06-28, 07-16, 07-28, 07-29, 08-05(partial). `national_cumulative_suspected_cases` remains non-monotonic (246 … 1077 … 349 … 270), so it is a **daily new** suspected count and is used qualitatively only.

**Curated daily flow, 08-15 → 09-05 (the whole evidence base for the forward rates):**

| date | cases | Δ | deaths | Δ | recovered | isolation |
|---|---|---|---|---|---|---|
| 08-15 | 4945 | — | 2325 | — | 1040 | 730 |
| 08-16 | 5021 | +76 | 2378 | +53 | 1061 | 751 |
| 08-17 | 5105 | +84 | 2420 | +42 | 1091 | 782 |
| 08-18 | 5208 | +103 | 2476 | +56 | 1115 | 730 |
| 08-19 | 5290 | +82 | 2516 | +40 | 1152 | 837 |
| 08-20 | 5375 | +85 | 2557 | +41 | 1167 | 737 |
| 08-21 | 5458 | +83 | 2606 | +49 | 1182 | 798 |
| **08-22** | **5514** | **+56** | **2642** | **+36** | 1200 | 808 |
| 08-23 | 5584 | +70 | 2680 | +38 | 1215 | 846 |
| 08-24 | 5656 | +72 | 2715 | +35 | 1245 | 792 |
| 08-25 | 5713 | +57 | 2744 | +29 | 1269 | 770 |
| 08-26 | 5794 | +81 | 2786 | +42 | 1293 | 843 |
| 08-27 | 5863 | +69 | 2824 | +38 | 1318 | 795 |
| 08-28 | 5945 | +82 | 2862 | +38 | 1327 | 896 |
| **08-29** | **6041** | **+96** | **2911** | **+49** | 1366 | 619 |
| 08-30 | 6100 | +59 | 2950 | +39 | 1383 | 814 |
| 08-31 | 6186 | +86 | 3007 | +57 | 1409 | 830 |
| 09-01 | 6250 | +64 | 3039 | +32 | 1439 | 869 |
| 09-02 | 6342 | +92 | 3072 | +33 | 1475 | 770 |
| 09-03 | 6436 | +94 | 3095 | +23 | 1495 | 738 |
| 09-04 | 6522 | +86 | 3134 | +39 | 1516 | 817 |
| **09-05** | **6604** | **+82** | **3175** | **+41** | **1548** | **851** |

**Saturday-aligned weekly series** (no interpolation needed anywhere from 08-01 on):

| Saturday | cases | Δcases | deaths | Δdeaths | Δd/Δc |
|---|---|---|---|---|---|
| 07-04 | 1561 | 287 | 506 | 146 | 0.509 |
| 07-11 | 1926 | 365 | 702 | 196 | 0.537 |
| 07-18 | 2344 | 418 | 930 | 228 | 0.545 |
| 07-25 | 3200 | 856 (incl. 07-22 dump +369) | 1405 | 475 (incl. +236) | 0.555 |
| 08-01 | 3748 | 548 | 1657 | 252 | 0.460 |
| 08-08 | 4294 | **546** | 1960 | 303 | 0.555 |
| 08-15 | 4945 | **651** | 2325 | 365 | 0.561 |
| 08-22 | 5514 | **569** | 2642 | 317 | 0.557 |
| 08-29 | 6041 | **527** | 2911 | 269 | 0.510 |
| **09-05** | **6604** | **563** | **3175** | **264** | **0.469** |

---

## 5. DRC cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios: the decline reversed

7-day windows compared with the identically-aligned 7-day window one week earlier (cumulative differences, so gap-immune; **all endpoints are now curated**):

| ending | window B | one week earlier (A) | ratio B/A |
|---|---|---|---|
| 08-29 | 6041 − 5514 = **527** | 5514 − 4945 = 569 | **0.926** |
| 08-30 | 6100 − 5584 = **516** | 5584 − 5021 = 563 | **0.917** |
| 08-31 | 6186 − 5656 = **530** | 5656 − 5105 = 551 | **0.962** |
| 09-01 | 6250 − 5713 = **537** | 5713 − 5208 = 505 | **1.063** |
| 09-02 | 6342 − 5794 = **548** | 5794 − 5290 = 504 | **1.087** |
| 09-03 | 6436 − 5863 = **573** | 5863 − 5375 = 488 | **1.174** |
| 09-04 | 6522 − 5945 = **577** | 5945 − 5458 = 487 | **1.185** |
| 09-05 | 6604 − 6041 = **563** | 6041 − 5514 = 527 | **1.068** |

Mean of the five most recent = (1.063 + 1.087 + 1.174 + 1.185 + 1.068)/5 = 5.577/5 = **1.115**. The high ratios on 09-03/09-04 are inflated by the *denominator* (the 487–488 trough weeks ending 08-27/08-28), not by anything unusual in the numerator; the honest reading is not "+11%/week growth" but "**the trough was transient and the level is back where it was**".

**Trailing 7-day case totals**, which say the same thing more plainly:
569 (to 08-22) · 551 (08-24) · 505 (08-25) · 504 (08-26) · 488 (08-27) · 487 (08-28) · **527 (08-29)** · 516 (08-30) · 530 (08-31) · 537 (09-01) · 548 (09-02) · 573 (09-03) · 577 (09-04) · **563 (09-05)**.
V-shaped: down to 487, back up to ~563–577. Over the whole 21 days 08-15 → 09-05 the mean is 1659/21 = **79.0/day** with no trend.

### 5.2 Longer windows and regressions: flat to very mildly declining

- **Fortnight blocks (gap-immune).** 08-08 → 08-22 (14 d): 5514 − 4294 = 1220 → 87.14/day, centred 08-15. 08-22 → 09-05 (14 d): 6604 − 5514 = 1090 → 77.86/day, centred 08-29. Ratio 1090/1220 = 0.89344 over exactly 2 weeks → per week √0.89344 = **0.9452**.
  Second pair: 08-01 → 08-15 (14 d) = 4945 − 3748 = 1197 → 85.5/day (centre 08-08); 08-15 → 08-29 (14 d) = 6041 − 4945 = 1096 → 78.29/day (centre 08-22). Ratio 0.91563 → √ = **0.9569**/week.
- **Three-week blocks.** 07-25 → 08-15 (21 d) = 4945 − 3200 = 1745 → 83.10/day; 08-15 → 09-05 (21 d) = 6604 − 4945 = 1659 → 79.00/day. Ratio 0.95072 over 3 weeks → e^{ln(0.95072)/3} = e^{−0.050533/3} = e^{−0.016844} = **0.9833**/week.
- **5-week log-linear regression** on Δcases (546, 651, 569, 527, 563). ln = 6.302619, 6.478509, 6.343880, 6.267200, 6.333280; mean = 31.725488/5 = **6.3450976**; deviations −0.042479, +0.133411, −0.001218, −0.077898, −0.011818. With t = 0…4 and Σ(t−2)² = 10: Σ(t−2)·dev = 0.084958 − 0.133411 + 0 − 0.077898 − 0.023636 = **−0.149987**; slope = −0.0149987 → ratio e^{−0.015} = **0.9851**/week.
- **Regression residual sd.** Fitted 6.375095, 6.360096, 6.345098, 6.330099, 6.315100; residuals −0.072476, +0.118413, −0.001218, −0.062899, +0.018180; Σr² = 0.005253 + 0.014022 + 0.0000015 + 0.003956 + 0.000331 = 0.0235635; /3 → **sd = 0.08863/week** (down from 0.1101 last week, because the 651/546 correction removed the 658 outlier). Slope SE = 0.08863/√10 = 0.028027 → 95% CI on the weekly ratio = 0.9851 × exp(±1.96 × 0.028027) = **[0.9324, 1.0407]**.
- **3-week regression** (569, 527, 563): ln 6.343880, 6.267200, 6.333280; mean 6.3147867; devs +0.029093, −0.047587, +0.018493; Σ(t−1)² = 2; Σ(t−1)·dev = −0.029093 + 0.018493 = −0.010600; slope = −0.0053 → **0.9947**/week. Flat.

**Synthesis.** Point estimates: 0.9452, 0.9569 (fortnight blocks) · 0.9833 (3-week blocks) · 0.9851 (5-week fit) · 0.9947 (3-week fit) · ~1.115 (freshest matched windows, denominator-distorted). The regression CI [0.932, 1.041] cannot distinguish decline from flat. Central call **≈0.96–0.97/week** — a plateau with a slight downward drift, deliberately *not* the aggressive decline of last week and *not* the re-acceleration the freshest matched windows nominally suggest.

### 5.3 Level at the anchor (2026-09-05)

Endpoint-exact windows, all ending at the anchor, all endpoints curated:

- 08-22 → 09-05 (14 d): 1090 → **77.86/day**
- 08-29 → 09-05 (7 d): 563 → **80.43/day**
- 08-30 → 09-05 (6 d): 6604 − 6100 = 504 → **84.00/day**
- 08-31 → 09-05 (5 d): 6604 − 6186 = 418 → **83.60/day**
- 09-01 → 09-05 (4 d): 6604 − 6250 = 354 → **88.50/day**
- 09-02 → 09-05 (3 d): 6604 − 6342 = 262 → **87.33/day**
- 09-03 → 09-05 (2 d): 6604 − 6436 = 168 → **84.00/day**

Mean of the six short windows = (80.43 + 84.00 + 83.60 + 88.50 + 87.33 + 84.00)/6 = 507.86/6 = **84.64/day**. The sequence 77.86 (14 d) → 80.43 (7 d) → 84.64 (mean of 2–7 d) rises monotonically as the window shortens toward the endpoint, which is the signature of a level that is at least holding and possibly edging up.

**λ₀ = 82 cases/day = 574/week at 2026-09-05.** Set above the 7-day window (80.43) because the shorter windows all read higher, and below the six-window mean (84.64) because averages of overlapping short windows overweight a noisy tail (09-02 +92 and 09-03 +94 are the two largest daily increments since 08-18). **Method note: this is the opposite of last week's choice** — last week λ₀ was placed *below* the six-window mean and that contributed roughly half of the 17% miss (§3).

### 5.4 Corroborating indicators

- **Day-of-week structure (checked for reporting artefacts).** Δcases by weekday over the three clean weeks 08-16 → 09-05: Sun 76/70/59 (mean 68.3) · Mon 84/72/86 (80.7) · Tue 103/57/64 (74.7) · Wed 82/81/92 (85.0) · Thu 85/69/94 (82.7) · Fri 83/82/86 (83.7) · Sat 56/96/82 (78.0). Overall mean 553.1/7 = 79.0/day, matching the 21-day rate exactly. Sundays run ~13% below average; no other weekday effect and **no backlog-dump or scale-up signature** in the last three weeks. The +1 window (09-06…09-13) contains two Sundays, which is a mild downward pull already absorbed by using λ₀ = 82 rather than 84.6.
- **`national_suspected_cases_in_isolation` — now a plateau signal, not a counter-signal.** Weekly means: 08-15…08-21 = (730+751+782+730+837+737+798)/7 = 5365/7 = **766.4**; 08-22…08-28 = (808+846+792+770+843+795+896)/7 = 5750/7 = **821.4**; 08-30…09-05 = (814+830+869+770+738+817+851)/7 = 5689/7 = **812.7**. Occupancy rose ~7% then flattened at ~815–820. Consistent with a plateau in transmission pressure; it no longer contradicts the case path (last week it did).
- **`national_cumulative_recovered_cases`:** 1040 (08-15) → 1200 (08-22) → 1366 (08-29) → 1548 (09-05). Weekly: 160 (22.9/day), 166 (23.7/day), **182 (26.0/day)**. Mildly accelerating. Recoveries lag confirmations by ~2–3 weeks, so a rising recovery rate now reflects the mid-August case level feeding through — again consistent with a plateau rather than a turn.
- **`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **32 days stale**. An unresolved investigation pool of that size against 6604 confirmed cases keeps batch confirmation live; the 07-22 dump (+369 in one day) is the in-repo precedent. Priced into the right tail, not the median.
- **Daily new suspected cases:** last value 270 (08-04), also stale. Suspected deaths: 91 (07-11), 56 days stale.

### 5.5 Central path

λ₀ = **82 cases/day (574/week)** at 09-05. Weekly ratios **0.97 / 0.96 / 0.95 / 0.94** (g_k = ln r_k = −0.0304592, −0.0408220, −0.0512933, −0.0618754). Rates: day 0 = 82.00; day 7 = 79.54; day 14 = 76.358; day 21 = 72.540; day 28 = 68.188.

Piecewise-exponential integration (window integral = rate_start × (7/g)(e^{gΔ/7} − 1)):

- **+1 (days 1–8, 09-06…09-13).** Days 1–7: 574 × (0.97 − 1)/(−0.0304592) = 574 × 0.984923 = **565.35**. Day 8: rate at day 7 = 79.54; factor = (7/−0.0408220)(e^{−0.00583171} − 1) = (−171.475)(−0.0058147) = 0.997138 → 79.54 × 0.997138 = **79.31**. Total **644.66** → **645**.
- **+2 (days 9–15, 09-14…09-20).** Rate at day 8 = 79.54 × 0.9941853 = 79.078. Days 9–14 (6 d at g₂): factor = (−171.475)(e^{−0.0349903} − 1) = (−171.475)(−0.034385) = 5.89620 → 79.078 × 5.89620 = 466.26. Rate at day 14 = 79.54 × 0.96 = 76.358; day 15 (1 d at g₃): factor = (−136.470)(e^{−0.00732761} − 1) = 0.996378 → 76.08. Total **542.34** → **540**.
- **+3 (days 16–22, 09-21…09-27).** Rate at day 15 = 76.358 × 0.992699 = 75.800. Days 16–21: (−136.470)(e^{−0.0439657} − 1) = 5.86995 → 75.800 × 5.86995 = 444.94. Rate at day 21 = 76.358 × 0.95 = 72.540; day 22 (at g₄): (−113.130)(e^{−0.00883934} − 1) = 0.995544 → 72.22. Total **517.16** → **515**.
- **+4 (days 23–29, 09-28…10-04).** Rate at day 22 = 72.540 × 0.991200 = 71.902. Days 23–28: (−113.130)(e^{−0.0530360} − 1) = 5.84364 → 71.902 × 5.84364 = 420.16. Rate at day 28 = 72.540 × 0.94 = 68.188; day 29 (continuing at 0.94): 68.188 × 0.995544 = 67.88. Total **488.04** → **490**.

Medians **645 / 540 / 515 / 490**; total 29-day new cases **2190**.

Cumulative medians: 6604 + 645 = **7249** → **7789** → **8304** → **8794**.

Weekly-equivalents: +1 = 645 × 7/8 = **564.4**, then 540, 515, 490 — monotone declining, implied ratios 540/564.4 = 0.957, 515/540 = 0.954, 490/515 = 0.951. So the rounded path encodes ~0.95/week, landing between the fortnight blocks (0.945–0.957) and the regressions (0.983–0.995). The +1 weekly-equivalent of 564 sits squarely inside the last three observed weeks (569, 527, 563).

**Scenario bracket over the 29-day horizon.** Flat at λ₀ = 82/day → 2378 (cumulative 8982). Flat at the last observed weekly rate (563/week = 80.4/day) → 2332 (8936). Flat at the 14-day rate 77.86/day → 2258 (8862). Pure 0.945/week from 574/week → 82 × (1 − e^{−0.234360})/0.00808137 = 82 × 25.853 = **2120** (8724). Steeper 0.90/week → 82 × (1 − e^{−0.436494})/0.0150515 = 82 × 23.503 = **1927** (8531). Re-acceleration at 1.05/week from 84.64/day → 84.64 × (e^{0.20213} − 1)/0.0069700 = 84.64 × 32.140 = **2721** (9325). The median (2190) sits between the pure-0.945 decline and flat-at-77.9, and well inside the bracket.

---

## 6. DRC deaths — CFR read (arithmetic)

**Level at the anchor.** Windows ending 09-05:
- 08-22 → 09-05 (14 d): 3175 − 2642 = 533 → **38.07/day**
- 08-29 → 09-05 (7 d): 3175 − 2911 = 264 → **37.71/day**
- 08-30 → 09-05 (6 d): 3175 − 2950 = 225 → **37.50/day**
- 08-31 → 09-05 (5 d): 3175 − 3007 = 168 → **33.60/day**
- 09-01 → 09-05 (4 d): 3175 − 3039 = 136 → **34.00/day**
- 09-02 → 09-05 (3 d): 3175 − 3072 = 103 → **34.33/day**
- 09-03 → 09-05 (2 d): 3175 − 3095 = 80 → **40.00/day**

Mean of the six short = 217.14/6 = **36.19/day**. Unlike cases, the death rate **falls** as the window shortens (38.07 → 37.71 → 36.19), the opposite pattern. **λ_D = 36.0 deaths/day (252/week) at the anchor.**

**Death growth — clearly declining, unlike cases.** Weekly deaths 303, 365, 317, 269, 264.
- **5-week log-linear regression.** ln = 5.713733, 5.899897, 5.758902, 5.594711, 5.575949; mean = 28.543192/5 = **5.7086384**; devs +0.005095, +0.191259, +0.050264, −0.113927, −0.132689. Σ(t−2)·dev = −0.010190 − 0.191259 + 0 − 0.113927 − 0.265378 = **−0.580754**; slope = −0.0580754 → ratio **0.9436**/week. Residuals −0.111056, +0.133183, +0.050264, −0.055852, −0.016539; Σr² = 0.035990; /3 → **sd = 0.10953/week**; slope SE = 0.034636 → 95% CI on the ratio **[0.8824, 1.0099]**.
- **Fortnight blocks.** 08-08 → 08-22: 2642 − 1960 = 682 → 48.71/day (centre 08-15). 08-22 → 09-05: 533 → 38.07/day (centre 08-29). Ratio 533/682 = 0.78152 over 2 weeks → √ = **0.8840**/week.
- **3-week regression** (317, 269, 264): ln 5.758902, 5.594711, 5.575949; mean 5.6431873; devs +0.115715, −0.048476, −0.067238; slope = −0.182953/2 = −0.0914765 → **0.9126**/week.

Central death growth **≈0.93–0.95/week** — faster decay than cases.

**Crude cumulative CFR:** 192/808 = 0.238 (06-14) · 967/2423 = 0.399 (07-19) · 1707/3802 = 0.449 (08-02) · 2325/4945 = 0.470 (08-15) · 2862/5945 = 0.4814 (08-28) · **3175/6604 = 0.4808 (09-05)** — flat for the first time, and marginally down.

**Same-window incremental death:case ratio — now on a clear downward trend, which is the key new parameter this week:**

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 07-25 → 08-01 | 252 | 548 | 0.460 |
| 08-01 → 08-08 | 303 | 546 | 0.555 |
| 08-08 → 08-15 | 365 | 651 | 0.561 |
| 08-15 → 08-22 | 317 | 569 | 0.557 |
| 08-22 → 08-29 | 269 | 527 | **0.510** |
| 08-29 → 09-05 | 264 | 563 | **0.469** |
| 08-22 → 09-05 (14 d) | 533 | 1090 | 0.489 |
| 08-15 → 09-05 (21 d) | 850 | 1659 | 0.512 |
| 08-08 → 09-05 (28 d) | 1215 | 2310 | 0.526 |

The same-window ratio has fallen 0.561 → 0.557 → 0.510 → **0.469** over four weeks. Last week's point estimate was 0.535; the two most recent weeks average 533/1090 = **0.489**, and the latest single week is 0.469. **Point estimate 0.47; working band [0.40, 0.58].**

**Lagged (1-week) death:case ratio — much more stable, and the structure I actually use.** Because deaths lag confirmation, compare deaths in the week ending t with cases in the week ending t−7:
- deaths 08-15→08-22 (317) / cases 08-08→08-15 (651) = **0.487**
- deaths 08-22→08-29 (269) / cases 08-15→08-22 (569) = **0.473**
- deaths 08-29→09-05 (264) / cases 08-22→08-29 (527) = **0.501**
Mean **0.487**, no trend, spread only ±3%. This is the best-pinned death parameter in the dataset and it explains the apparent paradox of flat cases with falling deaths: deaths are tracking the *previous* week's cases, and the 08-22→08-29 case week (527) was the trough.

**Resolved-outcome CFR:** 2862/(2862+1327) = 0.6832 (08-28) · **3175/(3175+1548) = 3175/4723 = 0.6723 (09-05)**. Drifting down. **Unresolved confirmed pool at the anchor = 6604 − 3175 − 1548 = 1881 cases**, which at a 0.672 eventual CFR alone owes **~1264 further deaths**. This is why the near-term death floor is sticky and why weekly deaths are not bounded above by weekly new cases.

**Central path — three independent methods, then a blend.**

- *(A) Same-window ratio, drifting 0.475 → 0.460, applied to the case medians* (645, 540, 515, 490): 306.4, 253.8, 239.5, 225.4. Total **1025**.
- *(B) Direct death-series extrapolation* from λ_D = 36.0/day (252/week) at 09-05 with weekly ratios **0.95 / 0.94 / 0.93 / 0.92**: +1 = 252 × 0.974778 + 34.20 × 0.995544 = 245.64 + 34.05 = **279.7**; +2 = 34.048 × 5.84364 + 32.148 × 0.994828 = 198.96 + 31.98 = **230.9**; +3 = 31.816 × 5.81714 + 29.898 × 0.994074 = 185.08 + 29.72 = **214.8**; +4 = 29.544 × 5.79049 + 27.506 × 0.994074 = 171.08 + 27.34 = **198.4**. Total **924**.
- *(C) Lagged ratio 0.487 applied to the case path shifted back one week*: +1 ← cases 08-30…09-06 = (6604 + 84) − 6041 = 643 → 313.1; +2 ← cases 09-07…09-13 = 645 − 84 = 561 → 273.2; +3 ← the +2 case window (540) → 263.0; +4 ← the +3 case window (515) → 250.8. Total **1100**.

The three bracket 924–1100. Blend with weights 1 / 1 / 0.5 (A and B are the two structurally distinct extremes; C shares its case input with A and so is down-weighted): +1 = (306.4 + 279.7 + 156.6)/2.5 = 297.1; +2 = (253.8 + 230.9 + 136.6)/2.5 = 248.5; +3 = (239.5 + 214.8 + 131.5)/2.5 = 234.3; +4 = (225.4 + 198.4 + 125.4)/2.5 = 219.7.

Rounded, with +1 nudged so that its implied daily rate matches the observed trailing 7-day rate: **300 / 255 / 240 / 225** (total **1020**). Cumulative: 3175 → **3475** → **3730** → **3970** → **4195**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied lagged ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 | **300** | 3475 | 300/645 = 0.465 | 300/643 = 0.467 | 3475/7249 = 0.4794 |
| +2 | **255** | 3730 | 255/540 = 0.472 | 255/561 = 0.455 | 3730/7789 = 0.4789 |
| +3 | **240** | 3970 | 240/515 = 0.466 | 240/540 = 0.444 | 3970/8304 = 0.4781 |
| +4 | **225** | 4195 | 225/490 = 0.459 | 225/515 = 0.437 | 4195/8794 = 0.4771 |

All four same-window ratios (0.459–0.472) sit inside the observed 0.469–0.561 range at its recent end and well inside the working band [0.40, 0.58]. The implied lagged ratios (0.437–0.467) sit just below the observed 0.473–0.501, which is the deliberate consequence of extending the four-week downward drift in the same-window ratio. Weekly-equivalent new deaths: 300 × 7/8 = 262.5, then 255, 240, 225 → implied weekly ratios 0.971, 0.941, 0.938, straddling the regression estimate (0.944) and above the fortnight-block estimate (0.884). Implied cumulative CFR eases 0.4808 → 0.4771, bounded well below the 0.672 resolved-outcome ratio.

Floor sanity: the +1 median needs 300 deaths in 8 days = 37.5/day, against 37.71/day observed over the last 7 days and 38.07/day over the last 14 — i.e. essentially "no change" at +1, which is the honest read. Capacity sanity: the whole 29-day death total of 1020 is comfortably below the ~1264 owed by the 1881-case unresolved pool alone, so nothing in this path requires new cases to die.

---

## 7. DRC intervals

Bands are placed on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are set as multipliers on the window total; cumulative bands are built by summing the weekly deviations from the median and shrinking the running sum by **1.00 / 0.95 / 0.92 / 0.90** (trend error dominates and is near-perfectly correlated across weeks).

**Width calibration from the fit.** The 5-week case fit has residual sd **0.08863/week** and is centred on the week ending 08-22. The horizon week-endings sit k = 22/7 = 3.14, 4.14, 5.14, 6.14 weeks past that centre. Prediction sd = 0.08863 × √(1 + 1/5 + k²/10) = **0.13104, 0.15130, 0.17373, 0.19758**, giving 90% multipliers (× exp(±1.645 sd)) of ×(0.806, 1.241) at +1 rising to ×(0.723, 1.384) at +4, and 50% multipliers (× exp(±0.6745 sd)) of ×(0.915, 1.092) to ×(0.875, 1.143). The corresponding death fit has sd 0.10953/week → prediction sd 0.16194, 0.18697, 0.21469, 0.24418 → 90% ×(0.766, 1.305) to ×(0.669, 1.494).

The statistical widths are **narrower than last week's** (the 546/651 correction removed the outlier that had inflated the case residual sd from 0.0739 to 0.1101; it is now 0.0886). I do **not** pass that narrowing straight through, because the fit cannot see:

1. **Trend-direction uncertainty, which is now genuinely two-sided.** The fortnight blocks say 0.945/week; the freshest matched windows say +7% to +19%/week; the regression CI is [0.9324, 1.0407] and contains 1.0. Both "the plateau breaks downward" and "the trough was the anomaly and the level resumes ~80–85/day" are live. Last week I resolved this tension toward decline and was wrong by 17%.
2. **Batch confirmation.** 13,393 suspected cases were under investigation at the last measurement (08-04, now **32 days stale**); the 07-22 precedent added +369 cases and +236 deaths in a single day. A repeat would blow through any statistically-derived upper bound.
3. **Extraction fragility.** The series is clean *today*, but in the four weeks to 08-30 the pipeline lost case values on three days, transposed columns on four, and emitted one unidentifiable integer. A horizon week can be truncated by extraction failure or inflated by the subsequent catch-up; both have happened in this series.
4. **Right-truncation of the horizon week.** The +1 window ends on a Sunday and Sundays are the lowest-reporting weekday (68.3 vs 79.0 mean).

I therefore inflate the statistical widths by ~1.20× on the log scale for cases and ~1.10× for deaths (deaths are structurally tighter: the lagged ratio is pinned to ±3% over three windows, and the 1881-case unresolved pool makes the floor sticky), and skew them with the right tail fatter than the left. I also require **absolute** interval widths to be non-decreasing with horizon.

Multipliers used on the window total:

| horizon | cases 50% | cases 90% | deaths 50% | deaths 90% |
|---|---|---|---|---|
| +1 | ×(0.898, 1.112) | ×(0.775, 1.300) | ×(0.890, 1.123) | ×(0.757, 1.320) |
| +2 | ×(0.880, 1.135) | ×(0.735, 1.365) | ×(0.871, 1.145) | ×(0.706, 1.392) |
| +3 | ×(0.862, 1.160) | ×(0.700, 1.446) | ×(0.854, 1.168) | ×(0.688, 1.442) |
| +4 | ×(0.845, 1.190) | ×(0.665, 1.531) | ×(0.836, 1.193) | ×(0.653, 1.511) |

Resulting **case new** bands: +1 500/580/**645**/715/840 · +2 395/475/**540**/615/740 · +3 360/445/**515**/595/745 · +4 325/415/**490**/585/750.
- +1 lo90 500 over 8 days = 62.5/day, a 24% break below the anchor rate; the lowest 7-day total observed in the last month was 487 (69.6/day), so this is a genuine floor requiring a fresh downward break.
- +4 hi90 750/week = 107/day, 31% above the anchor rate — the batch-dump-plus-re-acceleration corner, kept live by the 13,393-case investigation pool and by the fact that the *observed* matched-window ratios in the last five days were 1.06–1.19.
- +4 lo90 325/week = 46.4/day, 43% below the anchor rate, implying a sustained ~−12%/week decline for four weeks. That is roughly the fortnight-block rate compounded — a fast-burnout floor, not an impossibility.
- The 90% upper bound is nearly flat across +2/+3/+4 (740/745/750) while the median falls. That is deliberate: the upper tail is dominated by a batch-dump or plateau-resumption scenario whose magnitude does not decay with horizon, so the *band* widens (345 → 385 → 425) even though the median declines.

Resulting **death new** bands: +1 225/265/**300**/335/395 · +2 180/222/**255**/292/355 · +3 165/205/**240**/280/346 · +4 147/188/**225**/268/340.
- +1 lo90 225 over 8 days = 28.1/day, below every 7-day death rate observed since early August (lowest 37.5/day) but above the lowest single-day increment (+23 on 09-03). A floor.
- +4 lo90 147/week = 21.0/day is hard to reconcile with the ~1264 deaths owed by the 1881-case unresolved pool, which is precisely why it is the 5th percentile and not the median.
- +4 hi90 340/week = 48.6/day, back to the mid-August death rate (48.71/day over 08-08→08-22) — the "deaths follow a case re-acceleration with a one-week lag" corner.

Widths, all monotonically non-decreasing with horizon:
- cases new — 90%: 340, 345, 385, 425 · 50%: 135, 140, 150, 170
- cases cumulative — 90%: 340, 650, 984, 1346 · 50%: 135, 261, 391, 535
- deaths new — 90%: 170, 175, 181, 193 · 50%: 70, 70, 75, 80
- deaths cumulative — 90%: 170, 327, 484, 647 · 50%: 70, 133, 198, 266

**CFR coherence at the bounds (+4):** hi90 deaths 4569 / median cases 8794 = 0.520 and / hi90 cases 9591 = **0.4764**; lo90 deaths 3922 / median cases 8794 = 0.446 and / lo90 cases 8245 = **0.4757**. All below the 0.672 resolved-outcome ceiling and around the 0.47 incremental ratio. **Upper-tail capacity check:** the +4 hi90 death increment is 4569 − 3175 = 1394, against an available ~1264 owed by the unresolved pool plus (9591 − 6604) × 0.47 = 1404 from hi90 new cases, i.e. ~2668 — feasible, not arithmetically impossible.

---

## 8. Uganda

**Sixth consecutive week with no new case data. `dashboard_updated_relative` has moved 7 → 10 → 21 → 28 → 35 → "Updated 42 days ago" while `dashboard_as_of_date` stays at 2026-07-28, and the snapshot CSV is byte-unchanged from last week. This remains a hazard-of-reintroduction statement, not a curve extrapolation. Medians are "no change"; the upper tails carry all the content.**

Evidence from `numerical_data_uganda_cases.csv` (read in full, 66 rows): cumulative confirmed 1 (05-15) → 19 (06-05) → **20 (06-21, +1)**, then **0 new on every one of the 37 days from 06-22 to 07-28**. From the last confirmed case (06-21, doy 172) to forecast_date (09-08, doy 251) is **79 days**, 37 days beyond the 42-day (2 × 21) end-of-outbreak clock — but that clock cannot be run on a dashboard that stopped publishing case data 42 days ago.

Evidence from the 07-28 snapshot: active contacts under follow-up **0**; 821 of 831 listed contacts completed 21-day follow-up; current admissions **0**; 18 recoveries + 2 deaths = 20, so **all known cases are resolved and no deaths are pending**; 15 imported / 5 local; 5465 travellers screened; 604 alerts / 594 verified; total persons tested 3525.

**Case-hazard arithmetic.** 0 detected events in 06-21 → 07-28 = 37 days = **5.286 weeks** (the case-observation window has not lengthened, so the point estimate is unchanged). Jeffreys/Gamma(0.5) posterior mean = 0.5/5.286 = **0.0946 events/week** (rule-of-three 95% upper = 3/5.286 = 0.568/week). P(≥1 case in any single week) = 1 − e^{−0.0946} = **0.090** ≪ 0.25 → **median = lo50 = lo90 = 0 new cases and 0 new deaths at every horizon.**

Expected unobserved events since the anchor, μ = 0.0946 × (days/7); P(≥1) = 1 − e^{−μ}:
+1 (47 d = 6.714 wk) μ = 0.6352 → **0.4701**; +2 (54 d = 7.714 wk) μ = 0.7298 → **0.5181**; +3 (61 d = 8.714 wk) μ = 0.8244 → **0.5615**; +4 (68 d = 9.714 wk) μ = 0.9190 → **0.6011**.

**Publication hazard — the methodological change this week, and the reason the Uganda band tightens.** Because the metric is the **reported** count, each of the above must be multiplied by the probability the dashboard publishes case data by the horizon. Last week I applied 0.46/0.56/0.64/0.70 at lags of 40/47/54/61 days *from the anchor*. That was wrong: it failed to **condition on what has since been observed**, namely that nothing was published in the 40 days to 09-08. The horizons are only **5, 12, 19 and 26 days after forecast_date**, so those are the only windows in which resumption can still occur.

Constant-hazard read: 42 days (6.0 weeks) of freeze with no resumption → Jeffreys resumption hazard 0.5/6 = **0.0833/week**. P(resumed by horizon) = 1 − e^{−0.0833 × wk}: +1 (0.714 wk) 0.058; +2 (1.714) 0.133; +3 (2.714) 0.203; +4 (3.714) 0.266. I inflate these ~1.5× because resumption is plausibly *not* a constant hazard — a periodic (e.g. monthly) refresh, a formal end-of-outbreak declaration, or a new detection would each trigger an update, and the scraper is still successfully fetching the page (the `dashboard_updated_relative` string advances every run, so the page is live and only its content is frozen). **P(publish) = 0.15 / 0.25 / 0.34 / 0.42.**

P(≥1 reported) = P(event) × P(publish) = 0.4701×0.15 = **0.0705**; 0.5181×0.25 = **0.1295**; 0.5615×0.34 = **0.1909**; 0.6011×0.42 = **0.2525**.

- **hi50 (75th pct).** Requires P(≥1) > 0.25. +1 (0.0705), +2 (0.1295), +3 (0.1909) no; +4 (0.2525) yes, barely. → **hi50 cumulative cases 20, 20, 20, 21.**
- **hi50 new cases = 0 at every horizon.** For the *weekly increment* the probability is P(resumption lands in that specific week) × P(≥1 accrued event) + P(already resumed) × P(a fresh case that week) ≈ 0.065, 0.073, 0.079 at +2/+3/+4 — far below 0.25. (This is a marginal-quantile statement and is deliberately not path-consistent with the hi50 cumulative rising to 21 at +4; marginal quantiles of increments and of levels need not chain.)
- **hi90 (95th pct).** Required conditional P(cluster ≥ k | ≥1 reported) = 0.05 / P(≥1 reported) = **0.709, 0.386, 0.262, 0.198**. Cluster-size distribution from in-repo evidence only: the series contains single-day batches of **+6** (06-02), **+3** (05-24 and 06-05) and **+2** (05-25), and 5 local cases arose from 15 importations (secondary ratio 0.33), so mean cluster ≈ 3 with a long right tail; reading that tail gives P(≥2|≥1) ≈ 0.62, P(≥3|≥1) ≈ 0.44, P(≥4|≥1) ≈ 0.33, P(≥5|≥1) ≈ 0.24, P(≥6|≥1) ≈ 0.18. Matching the four requirements gives k ≈ 1, 3, 4, 5. Because that tail is estimated from **four** observed batches and the resumption hazard is itself lumpy (a single update could dump everything accrued at once), I widen by 1–2 to k = **2, 4, 6, 7** → **hi90 cumulative cases 22, 24, 26, 27**.
  At matching dates this is tighter than last week (which gave 27 at 09-13, 28 at 09-20, 29 at 09-27). The tightening is driven entirely by the conditioning correction above, plus one more week without a case (79 days now, 37 past the 42-day clock). It is *partly offset*: last week I tightened on the grounds that the DRC source epidemic was declining, and that read was wrong — DRC is running at ~80 confirmed cases/day, flat, so importation pressure is higher than last week assumed. That is why I widened the arithmetic k values rather than taking them at face value.
- **hi90 weekly-new cases = 2, 3, 4, 4.** At +1, "new" is by definition cumulative − anchor, so it must equal 22 − 20 = 2. At +2…+4 the 7-day increments have P(≥1) ≈ 0.065–0.079, so the arithmetic 95th percentile is 1–2; I carry 3–4 to reflect the dump-timing and cluster-tail uncertainty, so that the upper bound does not collapse.
- **Deaths.** All 20 cases resolved (18 recoveries + 2 deaths), 0 current admissions, 0 active contacts ⇒ no deaths pending among known cases ⇒ median/lo50/lo90/hi50 new deaths 0 and cumulative 2 throughout. hi50 stays 2 because P(≥1 death reported) ≈ 0.2525 × ~0.4 = 0.101 < 0.25 even at +4. hi90 new deaths **1, 1, 1, 2**; hi90 cumulative deaths **3, 3, 3, 4**. At +1 the arithmetic P(≥1 death) ≈ 0.0705 × 0.4 = 0.028 is just below 0.05, so hi90 = 3 is a deliberately conservative (wide) rounding rather than a strict quantile — the instruction not to let a near-zero median collapse the upper bound applies here. Consistency check: at +4 that is 2 extra deaths against 7 extra cases = **0.29**, between Uganda's observed 2/20 = 0.10 (early-detected importations) and DRC's 0.47.

**Where the data were too thin for a defensible forecast.** Uganda's case series has not advanced in six weeks. The medians are not a curve forecast — they are the statement "the most likely reported count is unchanged, because there is nothing to report and no one reporting." Any Uganda number in this file should be read as a hazard bound, not an epidemic projection.

---

## 9. Key assumptions and limitations

1. **The DRC central path is now a plateau with a mild drift down (weekly ratios 0.97 / 0.96 / 0.95 / 0.94), replacing last week's genuine decline (0.90/0.89/0.88/0.87).** The evidence is the now-complete Saturday-weekly series 546, 651, 569, 527, **563** and the trailing-7-day totals, which fell to a trough of 487 (week ending 08-28) and then recovered to 563–577. The 5-week regression gives 0.985/week with CI [0.932, 1.041]; the 3-week regression 0.995; fortnight blocks 0.945 and 0.957; three-week blocks 0.983. The rounded path encodes ~0.95/week.
2. **λ₀ = 82 cases/day and 36.0 deaths/day at 2026-09-05.** Cases: seven endpoint-exact windows give 77.86 (14 d), 80.43 (7 d), 84.00, 83.60, 88.50, 87.33, 84.00 (6→2 d); the six short windows average 84.64 and the rate rises monotonically as the window shortens, so λ₀ was set **above** the 7-day figure. Deaths: 38.07 (14 d), 37.71 (7 d), then 37.50/33.60/34.00/34.33/40.00 (6→2 d), six-window mean 36.19 — the death rate *falls* as the window shortens, so λ_D was set below the 7-day figure.
3. **The prior median was 17% too LOW on cases and the correction is to both level and ratio.** Percentile history: ~87th (08-11), ~17–24th (08-18), ~11–13th (08-25), **~84th (09-01)**. The 09-01 miss came from (a) setting λ₀ below the short-window mean and (b) extrapolating a 0.874 matched-window ratio that turned out to be a transient trough. Both are reversed this week. The 90% band has contained the outturn five weeks running, so width calibration remains roughly right; the medians have now over- and under-shot, which argues for the central, plateau-shaped read rather than another directional bet.
4. **The anchor needs no inference for the first time since early August.** 2026-09-05 cases 6604, deaths 3175 (also recovered 1548, isolation 851) appear identically in the combined CSV row and as the curated GitHub series' `latest_value` in the metadata, and all four of those files were re-downloaded this run. The `insp_fallback` block for 09-05 carries an empty `values` map because no scraping was required.
5. **Last week's four contested inferences were all vindicated by the backfill** (§3): 08-30 cases = 6100 exactly as inferred; 08-21 = 5458/2606; 08-23/08-27/08-29 "cases"-slot values were deaths (2680/2824/2911) with cases 5584/5863/6041; the unidentifiable `39` correctly discarded. Two corrections to last week's own arithmetic are applied: 08-25 deaths = **2744** (not 2755) and 08-08 cases = **4294** (not 4209 — that is the 08-07 value), which reshapes the weekly series from 461/539/658 to **546/651**.
6. **Deaths use a blend of three methods, not a single CFR.** (A) same-window ratio 0.475→0.460 on the case medians → 1025 total; (B) direct death-series extrapolation at 0.95/0.94/0.93/0.92 → 924; (C) the **1-week-lagged** death:case ratio of **0.487** (observed 0.487, 0.473, 0.501 — spread only ±3%) applied to the case path shifted back a week → 1100. Weighted 1/1/0.5 → **300 / 255 / 240 / 225**. The lagged structure is what reconciles flat cases with falling deaths: deaths track the *previous* week's cases, and the week ending 08-29 was the case trough.
7. **The same-window death:case ratio is falling and the forecast extends that drift.** Observed 0.555, 0.561, 0.557, **0.510**, **0.469** over five weeks; two-week mean 0.489. Point estimate **0.47** (down from 0.535 last week), band [0.40, 0.58]. Implied forecast ratios 0.459–0.472. Weekly deaths are not capped by weekly new cases: **1881 confirmed cases were unresolved at the anchor, owing ~1264 further deaths** at the observed 0.672 resolved-outcome CFR — comfortably more than the 1020 deaths the whole 29-day median path requires.
8. **No reporting artefact is visible in the last three weeks.** Day-of-week means (Sun 68.3, Mon 80.7, Tue 74.7, Wed 85.0, Thu 82.7, Fri 83.7, Sat 78.0; overall 79.0 = the 21-day rate exactly) show a mild Sunday dip and nothing else — no dump, no testing step-change, no right-truncation in the observed window. The 07-22 dump (+369 cases / +236 deaths) remains a one-off, retained in the anchor and excluded from every forward rate; no recurrence in the 45 days to 09-05. The ~13,400 cases under investigation (last measured 08-04, now **32 days stale**) mean a second dump remains live; that is what the fat right tail is for, not the median.
9. **Corroborating DRC indicators now point the same way as the case curve.** Isolation occupancy weekly means 766.4 → 821.4 → 812.7 (rose, then flat); recovered weekly 160 → 166 → 182 (mildly accelerating, consistent with the mid-August case level resolving); resolved-outcome CFR 0.6832 → 0.6723; crude cumulative CFR flat at 0.481. None of these contradicts a plateau, and — unlike last week, when record isolation occupancy fought the assumed decline — none is now in tension with the central path.
10. **Interval widths were NOT narrowed in line with the improved fit.** The case residual sd fell from 0.1101 to 0.0886/week once the 08-08 correction removed the outlier, but I inflated the statistical widths by ~1.20× (cases) and ~1.10× (deaths) and skewed them, and forced absolute widths non-decreasing with horizon. The reasons are listed in §7: two-sided trend uncertainty (fortnight blocks 0.945/week vs freshest matched windows 1.06–1.19/week vs a regression CI containing 1.0), a 32-day-stale 13,393-case investigation pool with an in-repo dump precedent, demonstrated extraction fragility in the four weeks to 08-30, and a Sunday-ending +1 window.
11. **Uganda's publication-hazard treatment was corrected this week and it dominates the Uganda numbers.** Last week's P(publish) schedule was indexed on days from the *anchor* and so implicitly re-used probability mass for a period (07-29 → 09-08) that we have since observed to contain no publication. Conditioning correctly leaves only 5/12/19/26 days of opportunity, which drops P(publish) from ~0.46 to ~0.15 at the nearest horizon and tightens the whole band. I inflated the constant-hazard estimate ~1.5× (0.15/0.25/0.34/0.42) and widened the cluster-tail exponent by 1–2 to avoid over-confidence, since the tail rests on four observed batches. **The Uganda anchor is 42 days stale; the medians assume nothing happened in the unobserved 07-29 → 09-08 window and would not be defensible as a curve forecast.**
12. **Uganda's hi50 new-cases column is 0 at all four horizons while hi50 cumulative reaches 21 at +4.** Both are correct marginal quantiles — of a 7-day increment and of a level respectively — and marginal quantiles do not chain into a single path. This is stated explicitly rather than smoothed over, and it differs from last week's convention (0/1/1/1), which was path-motivated rather than quantile-motivated.
13. **No qualitative/narrative source exists in this repository**, so interval widths could not be informed by response-capacity, vaccination-coverage, insecurity or data-contestation reporting. This is a pure time-series read.
14. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover. Reported confirmed cases are a lower bound on true infections. No forecast is offered for any other country: nothing in the repository documents transmission elsewhere.

---

## 10. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths non-decreasing with horizon for every country × metric × type. DRC widths listed in §7. Uganda: cases-cumulative 90% widths 2, 4, 6, 7 and 50% widths 0, 0, 0, 1; cases-new 90% widths 2, 3, 4, 4 and 50% widths 0, 0, 0, 0; deaths-cumulative and deaths-new 90% widths 1, 1, 1, 2 and 50% widths 0, 0, 0, 0. ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 minimum 7104 > 6604; DRC deaths lo90 minimum 3400 > 3175; Uganda lo90 = 20 and 2 = the anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 6604 + 645 + 540 + 515 + 490 = **8794** ✔; DRC deaths 3175 + 300 + 255 + 240 + 225 = **4195** ✔; Uganda 20 + 0×4 = 20 ✔ and 2 + 0×4 = 2 ✔.
- At +1, cumulative = anchor + new at **every** quantile: DRC cases 6604 + 500/580/645/715/840 = 7104/7184/7249/7319/7444 ✔; DRC deaths 3175 + 225/265/300/335/395 = 3400/3440/3475/3510/3570 ✔; Uganda cases 20 + 0/0/0/0/2 = 20/20/20/20/22 ✔; Uganda deaths 2 + 0/0/0/0/1 = 2/2/2/2/3 ✔.
- Implied DRC cumulative CFR eases 0.4808 (anchor) → 0.4794 / 0.4789 / 0.4781 / 0.4771, bounded above by the 0.672 resolved-outcome ratio; implied same-window death:case ratios 0.465, 0.472, 0.466, 0.459 against nine observed windows spanning 0.460–0.561 (most recent 0.469, two-week 0.489) and a working band [0.40, 0.58]. Bound-level CFRs at +4 range 0.446–0.520, all below the resolved ceiling; the +4 hi90 death increment (1394) is below the available capacity (~2668). ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 data rows + header; header matches the specified schema and the row structure of `forecasts/numbers/2026-09-01.csv` exactly. ✔
- Horizon dates are the four Sundays 09-13 / 09-20 / 09-27 / 10-04, all on/after forecast_date 2026-09-08, weekday verified by day-of-year arithmetic anchored on the Uganda metadata string "Tuesday, 28 July 2026" (doy 209); DRC `days_from_anchor` 8/15/22/29 (the +1 window is 8 days, handled explicitly in the rate integration), Uganda 47/54/61/68. ✔
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `forecasts/numbers/2026-09-01.csv`. ✔
