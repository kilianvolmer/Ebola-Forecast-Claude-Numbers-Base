# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-09-29 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-09-29T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-09-29.csv` (16 rows, DRC only, 19-quantile schema)
**Prior (mounted in-repo):** `forecasts/numbers/2026-09-22.csv` + `reasoning/2026-09-22_numbers-forecast.md` — scored in §3, not copied.

**Headline: the decline the series first showed a fortnight ago has not only held, it has deepened.** The file now runs unbroken to **2026-09-26**. The trailing-7-day confirmed-case total has fallen from **596** (09-12) to **395** (09-26) — a 34% drop in fourteen days, and decisively *below* the 08-28 trough of 487 that bounded the previous plateau oscillation. Deaths fell in parallel, 300 → 202. Complete Sun–Sat weekly case totals now read **527 · 563 · 596 · 472 · 395**, i.e. week-on-week ratios of **0.792** and **0.837** after three weeks at or above 1.0. This is a regime change, not the ±10% oscillation of August. My last two forecasts were ~27% and ~25% too high because I damped the trend back toward a six-week regression that is, by construction, a lagging estimate of a changing regime. **The correction this week is in the trend, not the level**: λ₀ is set essentially at the observed complete-week rate (57.0 cases/day) and the weekly ratios are moved down to **0.86 / 0.88 / 0.90 / 0.92** (geometric mean **0.890/week**), close to the multi-week structural mean of 0.895 and materially below last week's 0.969. Intervals are wide and near-symmetric in log space: the fit's residual sd rose again (0.1016 → **0.1170**/week for cases), and last week's one contradicting indicator (rising isolation occupancy) has itself reversed.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-09-26** (128 data rows); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now carry `latest_date` **2026-09-21** (`downloaded_this_run: false`, `used_local_cache: true`) with `latest_value` cases **7773**, deaths **3759**, recovered **1935**, isolation **839**. Suspected cases / under-investigation still stop at **2026-08-04** (270; 13393); suspected deaths at 2026-07-11 (91). `insp_fallback` = **2026-09-26** (SitRep N°135, cases 8067 / deaths 3901, **two** grid indicators). New `insp_gap_fallbacks` this run: 09-22 (N°131), 09-23 (N°132), 09-24 (N°133), 09-25 (N°134); the 09-17/09-18/09-20 fallbacks carry forward unchanged. `insp_parser_preferred_overrides` still give 08-08 = 4294/1960 and 08-25 = 5713/2744 |
| `data/processed/outdated_INSP_reports.csv` | Records that on **2026-09-26** the 2026-09-22 SitRep N°131 PDF was superseded by a republished version (`sitrep-n131-…-2/`). Direct evidence that INSP revises reports; no numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Read in full for context. Contains **no case or death counts and no intervention data**. Every layer is static or ends before/early in the outbreak (OSRM static; IDP ends 2025-12-22; Flowminder April 2026 OD snapshot; short-trip cohorts end 2026-06-08). Nothing here can inform the October trend, so no mobility figure enters the forecast |
| `forecasts/numbers/2026-09-22.csv`, `reasoning/2026-09-22_numbers-forecast.md` | Prior forecast + method, scored in §3 |
| `data/processed/uganda/*` | Not used. This run is **DRC-only** per the runtime contract; Uganda enters this task not at all (it belongs to the spillover forecast) |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. Sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata (`github_parser_conflicts`, all resolved `github_retained`; `insp_parser_preferred_overrides` for 08-08 and 08-25) are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### Data-quality notes taken from the file itself

1. **A value disappeared between runs.** Last week's file carried `national_cumulative_confirmed_deaths = 3605` at **2026-09-16**; in the current file that cell is **blank** (cases 7475 is still present). The curated deaths series has therefore *lost* a point it previously published. Every growth statistic below is computed from cumulative differences over gap-immune windows, never by interpolation, so this costs one matched-window ratio (d = 09-23 for deaths) and nothing else. It is also a concrete reason to keep the bands wide.
2. **The last five rows are SitRep parser fallbacks** (09-22 … 09-26, N°131–135). Their `national_cumulative_recovered_cases` fields read **70, 56, 43** on 09-23/24/25 — impossible against 1951 on 09-22, the same class of mis-parse seen on 09-12 and 09-17. Their `national_suspected_cases_in_isolation` fields drop from 885 (09-22) to **453/446/474**, a near-halving in one day that I treat as unreliable.
3. **But the cases/deaths fields of fallback rows keep being vindicated.** Last week's fallbacks 09-17 (7541/3639) and 09-18 (7614/3676) still stand unchanged now that the curated series has advanced to 09-21, exactly as 09-11/09-12 were vindicated the week before. Their increments this week (+70, +56, +43, +78 cases; +20, +34, +19, +49 deaths) are all inside the observed daily range. I therefore retain them for cases and deaths and compute all *recovered*-based statistics at **2026-09-21/22**, the last trustworthy dates.
4. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode; the largest single day in the last 35 is **+78** (09-26). The 08-05 row (cases "1", deaths "850") is still a mis-parsed grid and is excluded from every rate window; 08-06 stays in the cumulative series but is never used as a rate endpoint.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273. So Sept d → doy 243 + d, Oct d → doy 273 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-09-26 → doy 269; 269 − 209 = 60; 60 mod 7 = 4 → Tue + 4 = **Saturday** (anchor).
- 2026-09-29 → doy 272; 63 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-10-04 → doy 277; 68 mod 7 = 5 → Tue + 5 = **Sunday** ✔
- 2026-10-11 → doy 284; 75 mod 7 = 5 → **Sunday** ✔
- 2026-10-18 → doy 291; 82 mod 7 = 5 → **Sunday** ✔
- 2026-10-25 → doy 298; 89 mod 7 = 5 → **Sunday** ✔
- 2026-09-27 (doy 270; 61 mod 7 = 5) is a Sunday but is **before** forecast_date, so it drops out of the horizon set; it was last week's +1 and is scored in §3.

The four Sundays strictly after forecast_date are therefore **2026-10-04, 10-11, 10-18, 10-25**.

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-09-26** (Sat) | **8067** | **3901** | `DRC_numerical_data_daily.csv` last row = `insp_fallback` SitRep N°135. Cross-checked against the curated GitHub series at 09-21 (7773 / 3759) plus four parser days: 09-22 +47/+20, 09-23 +70/+20, 09-24 +56/+34, 09-25 +43/+19, 09-26 +78/+49 — all inside the observed daily range |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both.

**`days_from_anchor`** (doy subtraction from 269): 277 − 269 = **8**; 284 − 269 = **15**; 291 − 269 = **22**; 298 − 269 = **29**.

So the **+1 window is 8 days** (2026-09-27 … 2026-10-04 inclusive) — one day longer than a week, because the anchor is a Saturday. +2/+3/+4 are clean 7-day weeks. This is handled explicitly in every rate integration below, and it means the +1 `new` figures are **not** directly comparable with +2…+4 (weekly-equivalent = ×7/8).

---

## 3. Scoring the 2026-09-22 forecast — the median was ~27% too high on cases, ~21% too high on deaths, for the **second week running**

The prior +1 horizon was **2026-09-27**, one day past the end of the current file. Best estimate of the outturn, built from the file:

- **Cases at 09-27 (Sunday).** 8067 (09-26) + one Sunday. Current level 56.43/day (§5.3). Sunday weekday factor from the four complete weeks 08-23 → 09-19: Sunday mean 67.25 against an overall daily mean of 539.5/7 = 77.07 → **0.873**. One further day of decline at 0.86/week is a factor of about e^(−0.1508/7) = 0.979. So 56.43 × 0.873 × 0.979 ≈ **48**; the most recent observed Sunday (09-20) was 61, so I centre the estimate at **≈ +52** → **cases ≈ 8119** (plausible range 8107–8132).
- **Deaths at 09-27.** Current level 28.86/day. Sunday death factor: Sunday mean 40.75 against a daily mean of 264.25/7 = 37.75 → **1.079**. 28.86 × 1.079 × 0.98 ≈ 30.5; the most recent Sunday (09-20) was 33. Centre at **≈ +28** → **deaths ≈ 3929**.

| Prior +1 target (2026-09-27) | lo90 | lo50 | median | hi50 | hi90 | best estimate | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases cumulative | 8094 | 8184 | **8254** | 8339 | 8474 | **≈ 8119** | ~**11th** |
| DRC deaths cumulative | 3916 | 3951 | **3981** | 4016 | 4081 | **≈ 3929** | ~**12th** |

In increment space from the 7614 / 3676 anchor: cases **≈ 505** against a median of 640 → the median was **27% too high**; interpolating between lo90 (480, 5th) and lo50 (570, 25th), (505 − 480)/90 = 0.278 → percentile ≈ 5 + 0.278 × 20 = **11th**. Deaths **≈ 253** against 305 → **21% too high**; (253 − 240)/35 = 0.371 → ≈ **12th** percentile. The 90% band contained both outturns — **eight weeks running** — so the *width* calibration is sound.

**Diagnosis — the error has stopped alternating and become one-sided.** Case percentile history: ~87th (08-11), ~17–24th (08-18), ~11–13th (08-25), ~84th (09-01), ~61st (09-08), ~6th (09-15), **~11th (09-22)**. Two consecutive low readings during a decline is not oscillation noise; it is the signature of a forecaster shrinking a *changing* trend back toward a six-week regression whose centre of mass sits three weeks in the past. Last week I wrote, explicitly, that I would not extrapolate the momentum estimate (0.874/week) and would use the six-week regression (0.968) instead. The realised ratio was **0.837** (Sat-aligned) / **0.749** (Fri-aligned). Even the momentum estimate was slightly too high; the regression was badly too high.

**What I changed as a result.**

1. **The trend, not the level, is where the correction goes.** Decomposing last week's miss: with λ₀ = 72/day, a flat 9-day window would have given 648 — almost exactly the published median of 640. So essentially *all* of the error came from the decline being far faster than 0.98/week, not from a mis-set level. Accordingly λ₀ this week is set at the observed complete-week rate with only a ~1% upward nudge, and the ratio sequence is moved from a geometric mean of 0.969 to **0.890**.
2. **The six-week regression is demoted from "central estimate" to "upper anchor".** It is retained (0.9418/week for cases) only as one of four structural estimates and as the source of the residual sd for interval width; the central call is the simple mean of the four structural estimates (0.895), not the regression alone.
3. **The left tail is opened as far as the right.** Previously I fattened the right tail on the strength of a rising isolation-occupancy series. That series has now reversed (§5.4), so the two tails are set nearly symmetric in log space (σ_R only ~15% above σ_L), which materially lowers lo90 relative to a like-for-like version of last week's method.
4. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics use gap-immune cumulative differences.

---

## 4. The data window used

**Daily flow, 09-13 → 09-26** (curated to 09-21 except the flagged days; 09-22 onward are fallbacks):

| date | wkday | cases | Δ | deaths | Δ |
|---|---|---|---|---|---|
| 09-13 | Sun | 7258 | +58 | 3510 | +35 |
| 09-14\* | Mon | 7345 | +87 | 3545 | +35 |
| 09-15 | Tue | 7404 | +59 | 3577 | +32 |
| 09-16 | Wed | 7475 | +71 | *(blank — lost this run)* | — |
| 09-17\* | Thu | 7541 | +66 | 3639 | +62 over 2 d |
| 09-18\* | Fri | 7614 | +73 | 3676 | +37 |
| 09-19 | Sat | 7672 | +58 | 3699 | +23 |
| 09-20\* | Sun | 7733 | +61 | 3732 | +33 |
| 09-21 | Mon | 7773 | **+40** | 3759 | +27 |
| **09-22\*** | Tue | 7820 | +47 | 3779 | +20 |
| 09-23\* | Wed | 7890 | +70 | 3799 | +20 |
| 09-24\* | Thu | 7946 | +56 | 3833 | +34 |
| 09-25\* | Fri | 7989 | **+43** | 3852 | +19 |
| **09-26\*** | Sat | **8067** | **+78** | **3901** | **+49** |

\* parser-fallback rows. Increment checks: cases 58+61+40+47+70+56+43+78 = **453** = 8067 − 7614 ✔; deaths 23+33+27+20+20+34+19+49 = **225** = 3901 − 3676 ✔.

**Trailing-7-day case totals, V(d) − V(d−7)** (gap-immune, no interpolation):

| ending | 09-12 | 09-13 | 09-14 | 09-15 | 09-16 | 09-17 | 09-18 | 09-19 | 09-20 | 09-21 | 09-22 | 09-23 | 09-24 | 09-25 | 09-26 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cases | **596** | 572 | 588 | 561 | 533 | 519 | 501 | 472 | 475 | 428 | 416 | 415 | 405 | **375** | **395** |

596 → 395 in fourteen days: 395/596 = 0.6628 over two weeks → **√0.6628 = 0.814/week**. The August plateau oscillated between a 487 trough (08-28) and a 600 peak (09-09); the current reading is **19% below that trough**, which is the single strongest argument that this is a regime change and not another dip in the same band.

**Trailing-7-day death totals:** 300 (09-12), 284, 278, 267, — , 241, 239, 224, 222, 214, 202, —, 194, **176** (09-25), **202** (09-26). 300 → 202 = 0.6733 over two weeks → **√ = 0.821/week**. The two series agree to within 0.007/week.

**Complete Sun–Sat weekly totals** (all from cumulative differences):

| week (Sun–Sat) | cases | Δ ratio | deaths | Δ ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-02 → 08-08 | 546 | — | 303 | — | 0.555 |
| 08-09 → 08-15 | 651 | 1.192 | 365 | 1.205 | 0.561 |
| 08-16 → 08-22 | 569 | 0.874 | 264 | 0.723 | 0.464 |
| 08-23 → 08-29 | 527 | 0.926 | 269 | 1.019 | 0.510 |
| 08-30 → 09-05 | 563 | 1.068 | 264 | 0.981 | 0.469 |
| 09-06 → 09-12 | 596 | 1.059 | 300 | 1.136 | 0.503 |
| 09-13 → 09-19 | **472** | **0.792** | **224** | **0.747** | 0.475 |
| **09-20 → 09-26** | **395** | **0.837** | **202** | **0.902** | **0.511** |

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios

7-day windows against the identically-aligned window one week earlier (gap-immune):

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 09-20 | 7733 − 7258 = **475** | 7258 − 6686 = 572 | **0.8304** |
| 09-21 | 7773 − 7345 = **428** | 7345 − 6757 = 588 | **0.7279** |
| 09-22 | 7820 − 7404 = **416** | 7404 − 6843 = 561 | **0.7415** |
| 09-23 | 7890 − 7475 = **415** | 7475 − 6942 = 533 | **0.7786** |
| 09-24 | 7946 − 7541 = **405** | 7541 − 7022 = 519 | **0.7803** |
| 09-25 | 7989 − 7614 = **375** | 7614 − 7113 = 501 | **0.7485** |
| 09-26 | 8067 − 7672 = **395** | 7672 − 7200 = 472 | **0.8369** |

Mean of all seven = 5.4441/7 = **0.7777**; mean of the freshest three = 2.3657/3 = **0.7886**. Every reading is well below 1.0 and the spread (0.728–0.837) is narrow — a week ago the same table ran 0.848–1.030.

### 5.2 Longer windows and regressions

- **Fortnight blocks (gap-immune).** 08-29 → 09-12 (14 d): 7200 − 6041 = 1159 → 82.79/day. 09-12 → 09-26 (14 d): 8067 − 7200 = 867 → 61.93/day. Ratio 867/1159 = 0.74806 over 2 weeks → per week **√0.74806 = 0.8649**. Last week this same statistic read **1.013** (it still contained the 08-28 trough); it has now flipped decisively. This is the single most important change in the evidence base.
- **Three-week blocks.** 08-15 → 09-05 (21 d): 6604 − 4945 = 1659. 09-05 → 09-26 (21 d): 8067 − 6604 = 1463. Ratio 1463/1659 = 0.88186 → e^(ln 0.88186 / 3) = e^(−0.125725/3) = e^(−0.0419083) = **0.9590**/week.
- **Four-week rate.** 08-29 → 09-26 (28 d): 2026 → **72.36/day**; first fortnight 82.79/day, second **61.93/day**.
- **6-week log-linear regression** on the Sun–Sat weekly totals (569, 527, 563, 596, 472, 395), t = 0…5. ln = 6.3438713, 6.2672025, 6.3332740, 6.3902400, 6.1569780, 5.9788850; Σ = 37.4704508, mean = **6.2450751**; Σ(t−2.5)² = 17.5. Σ(t−2.5)·dev = −0.2469905 − 0.0331911 − 0.0440995 + 0.0725825 − 0.1321457 − 0.6654753 = **−1.0493196**; slope = −1.0493196/17.5 = **−0.0599611** → weekly ratio e^(−0.0599611) = **0.9418**.
- **Regression residual sd.** Residuals −0.0511066, −0.0678143, +0.0582183, +0.1751455, +0.0018446, −0.1162873; Σr² = **0.0548021**; /4 = 0.0137005 → **sd = 0.11705/week** (up from 0.10162 last week, and 0.08282 the week before — the fit is getting worse, as it must when a linear-in-log model is fitted across a break). Slope SE = 0.11705/√17.5 = 0.027980; t₄ = 2.776 → ±0.077672 → slope CI [−0.137633, +0.017711] → **weekly-ratio 95% CI [0.8714, 1.0179]**. It still just contains 1.0, which is why the upper tail stays open.
- **3-week regression** (596, 472, 395): ln 6.3902400, 6.1569780, 5.9788850; mean 6.1753677; Σ(t−1)·dev = −0.229217 − 0.196483 = −0.411355 (Σ(t−1)² = 2) → slope **−0.2056775** → **0.8141**/week.

**Synthesis.** Four structurally distinct estimates: 6-week fit **0.9418**, 3-week fit **0.8141**, fortnight blocks **0.8649**, 3-week blocks **0.9590**. Simple mean = 3.5798/4 = **0.8950**. Momentum (matched windows) = **0.778–0.789**. Realised last two weeks = 0.792, 0.837 (geometric mean **0.814**).

**Central call: weekly ratios 0.86 / 0.88 / 0.90 / 0.92**, geometric mean = (0.86 × 0.88 × 0.90 × 0.92)^(1/4) = 0.6266304^(1/4) = e^(−0.4673988/4) = e^(−0.1168497) = **0.890/week**. Three judgement calls are embedded here and each is named:

1. **The first step (0.86) sits between the realised last week (0.837) and the fortnight-block estimate (0.865), not at the six-week regression (0.942).** This is the deliberate reversal of last week's over-damping (§3).
2. **The path flattens (0.86 → 0.92) rather than holding the momentum rate.** Rationale: (a) the trailing-7 series has stopped falling at the very end — 375 (09-25) then **395** (09-26), and the weekday-matched Saturday comparison is 78 vs 58, up 34%; (b) the two lowest daily increments in the window (Mon +40, Fri +43) are 0.51/0.52 of their own four-week weekday means while Sat/Sun are at 0.97/0.91, so part of the 472-week's steepness came from two anomalously low single days rather than a uniform fall; (c) as a general matter declines in reported Ebola counts decelerate into a long tail as residual chains in peripheral zones persist after the main hotspot is controlled. I recognise the flattening as a *modest* assumption — it moves the +4 weekly total from 172 (pure 0.814 momentum) to 258.
3. **A turning point is recognised, not imposed.** Five independent lines support the decline: matched windows uniformly at 0.73–0.84; the fortnight blocks flipping from +1.3%/week to −13.5%/week; the trailing-7 breaking 19% below the previous trough; the death series moving in lockstep (§6); and the fall appearing in *curated* rows (09-19, 09-21) as well as fallbacks. No turning point is imposed anywhere else: I do **not** assume a floor, a re-acceleration, or an end date.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment data, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak. I therefore cannot attribute the decline to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one. What the evidence *does* support is that something changed the reported trajectory around 2026-09-13, and that whatever it is has persisted for two weeks. The forecast encodes that empirically, through the ratio sequence, rather than through an assumed mechanism.

### 5.3 Level at the anchor (2026-09-26)

Endpoint-exact windows, all ending at the anchor (V(09-26) − V(09-26 − k)):

| k (days) | window | new cases | per day | weekday-composition-adjusted |
|---|---|---|---|---|
| 14 | 09-12 → 09-26 | 867 | 61.93 | — |
| 7 | 09-19 → 09-26 | **395** | **56.43** | 56.43 (complete Sun–Sat week, no bias) |
| 6 | 09-20 → 09-26 | 334 | 55.67 | 54.51 |
| 5 | 09-21 → 09-26 | 294 | 58.80 | 57.62 |
| 4 | 09-22 → 09-26 | 247 | 61.75 | 58.26 |
| 3 | 09-23 → 09-26 | 177 | 59.00 | 56.61 |
| 2 | 09-24 → 09-26 | 121 | 60.50 | 56.95 |

Mean of the six short windows = 352.15/6 = **58.69/day** raw, **56.73/day** weekday-adjusted. (Adjustment = raw × 77.07 / mean of the constituent weekdays' four-week means, where the weekday means are Sun 67.25, Mon 79.00, Tue 66.50, Wed 85.75, Thu 77.25, Fri 83.00, Sat 80.75, overall daily mean 539.5/7 = 77.07.)

The within-week pattern has **flattened**: a fortnight ago the rate fell steadily as the window shortened (78.00 → 71.57 → ~69.75), signalling an accelerating drop. Now the 7-day figure (56.43) and the weekday-adjusted short-window mean (56.73) agree to within 0.5%, with no drift in either direction. The level has stepped down and is now sitting still.

**λ₀ = 57.0 cases/day = 399/week at 2026-09-26.** This is 1.0% above the complete-week figure and 0.5% above the weekday-adjusted short-window mean — a deliberately minimal upward nudge for the strong final day (+78), and far below the 14-day rate (61.93). Contrast last week, where λ₀ was set 0.6% above the complete week and shrunk toward the 14-day rate; the level was never the problem, so the level treatment is essentially unchanged.

### 5.4 Corroborating indicators — and the one that has now stopped disagreeing

**Day-of-week structure (reporting-artefact check).** Δcases by weekday, five weeks:

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat | total |
|---|---|---|---|---|---|---|---|---|
| wk A (08-23→08-29) | 70 | 72 | 57 | 81 | 69 | 82 | 96 | 527 |
| wk B (08-30→09-05) | 59 | 86 | 64 | 92 | 94 | 86 | 82 | 563 |
| wk C (09-06→09-12) | 82 | 71 | 86 | 99 | 80 | 91 | 87 | 596 |
| wk D (09-13→09-19) | 58 | 87 | 59 | 71 | 66 | 73 | 58 | 472 |
| **wk E (09-20→09-26)** | **61** | **40** | **47** | **70** | **56** | **43** | **78** | **395** |
| mean wk A–D | 67.25 | 79.00 | 66.50 | 85.75 | 77.25 | 83.00 | 80.75 | 539.50 |
| **wk E / mean A–D** | 0.907 | **0.506** | 0.707 | 0.816 | 0.725 | **0.518** | 0.966 | **0.732** |

**All seven** weekdays are below their own four-week mean, so the decline is not weekday composition. Sum-based, wk E is 0.732 of the four-week baseline. But the dispersion matters for the *shape*: Sat (0.97) and Sun (0.91) are near baseline while Mon (0.51) and Fri (0.52) are less than half. Two very weak single days carry most of wk E's steepness, which is the main quantitative reason I flatten the ratio path after the first step rather than extrapolating 0.814/week. There is no backlog-dump signature (no day above +78) and no testing-step signature (no level shift in the weekday pattern).

**`national_suspected_cases_in_isolation` — last week's contradicting indicator has reversed.** Weekly means: 09-13…09-16 **919.5** (series max 938 on 09-14); 09-19…09-22 (three available: 886, 839, 885) = 2610/3 = **870.0**; 09-23…09-25 (453, 446, 474) = 1373/3 = **457.7**. The last group is from fallback rows whose `recovered` fields are demonstrably mis-parsed, so I do **not** take the near-halving at face value. What I do take is the direction: occupancy is flat-to-down, not up. Last week's single strongest upside argument — "more suspected cases held while fewer are confirmed, implying a confirmation bottleneck building a backlog" — no longer has support in the data. This is why the right tail is no longer fattened relative to the left.

**`national_cumulative_recovered_cases`** (trustworthy to 09-22): 1798 (09-16) → 1879 (09-19) → 1935 (09-21) → 1951 (09-22). Over 09-17…09-22 (6 days): 1951 − 1798 = 153 → **25.5/day**, up from 21.2/day the week before. Recoveries lag confirmation by roughly 2–3 weeks, so this reflects the early-September case level and is consistent with the peak having passed through the care pathway. It is not evidence about October incidence.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **53 days stale**. An unresolved investigation pool of that size against 8067 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

### 5.5 Central path — piecewise-exponential integration

λ₀ = **57.0 cases/day** at 09-26. Weekly ratios **0.86 / 0.88 / 0.90 / 0.92**; g_k = ln r_k = **−0.1508229, −0.1278334, −0.1053605, −0.0833816**. Boundary rates: day 0 = 57.000; day 7 = 49.020; day 14 = 43.1376; day 21 = 38.8238; day 28 = 35.7179.

Window integral = rate_at_start × (7/g)(e^{gΔ/7} − 1).

- **+1 (days 1–8, 09-27 … 10-04; 8 days).** Days 1–7 at g₁: 57 × (7/−0.1508229)(0.86 − 1) = 57 × (−46.412744)(−0.14) = 57 × 6.4977842 = **370.37**. Day 8 at g₂ from rate 49.020: factor = (−54.75704)(e^(−0.01826191) − 1) = (−54.75704)(−0.01809618) = 0.990853 → 49.020 × 0.990853 = **48.57**. Total **418.95 → 419**.
- **+2 (days 9–15, 10-05 … 10-11).** Rate at day 8 = 49.020 × 0.98190382 = 48.133. Days 9–14 at g₂ (Δ=6): factor = (−54.75704)(e^(−0.10957149) − 1) = (−54.75704)(−0.1037818) = 5.682772 → 48.133 × 5.682772 = 273.53. Day 15 at g₃ from 43.1376: factor = 66.43666 × (1 − e^(−0.0150515)) = 66.43666 × 0.0149388 = 0.992444 → 42.81. Total **316.34 → 316**.
- **+3 (days 16–22, 10-12 … 10-18).** Rate at day 15 = 43.1376 × 0.9850612 = 42.4932. Days 16–21 at g₃ (Δ=6): factor = 66.43666 × (1 − e^(−0.0903090)) = 66.43666 × 0.0863511 = 5.736684 → 42.4932 × 5.736684 = 243.77. Day 22 at g₄ from 38.8238: factor = 83.95126 × (1 − e^(−0.01191166)) = 0.994082 → 38.59. Total **282.37 → 282**.
- **+4 (days 23–29, 10-19 … 10-25).** Rate at day 22 = 38.8238 × 0.988159 = 38.3642. Days 23–28 at g₄ (Δ=6): factor = 83.95126 × (1 − e^(−0.0714699)) = 83.95126 × 0.0689756 = 5.790572 → 38.3642 × 5.790572 = 222.15. Day 29 from 35.7179 × 0.994082 = 35.51. Total **257.65 → 258**.

**Case medians (new): 419 / 316 / 282 / 258.** Total over the 29 days = **1275**.
**Case medians (cumulative):** 8067 + 419 = **8486** → **8802** → **9084** → **9342**.

Weekly-equivalents: +1 = 419 × 7/8 = **366.6**, then 316, 282, 258. Implied step ratios 316/366.6 = 0.862, 282/316 = 0.892, 258/282 = 0.915; and 366.6/395 = 0.928 for the first step against the last observed week (the +1 window's mid-point is only 4.5 days past the anchor, so this is the expected mid-window factor of a 0.86/week decline, e^(−0.1508 × 4.5/7) = 0.907, slightly lifted by the piecewise flattening on day 8). Geometric mean over the four weeks = (258/395)^(1/4) = e^(−0.425846/4) = **0.899/week**, consistent with the stated 0.890 ratio sequence once the window-length effects are taken out.

**Scenario bracket over the 29-day horizon** (all integrals from λ₀ = 57/day unless stated):
| scenario | new cases | cumulative at 10-25 |
|---|---|---|
| flat at the complete-week rate 56.43/day | 1636 | 9703 |
| flat at the 14-day rate 61.93/day | 1796 | 9863 |
| re-acceleration at 1.03/week from 62/day | 1913 | 9980 |
| decline at 0.95/week | 1489 | 9556 |
| **decline at 0.89/week (≈ this forecast)** | **1311** | **9378** |
| **published median path** | **1275** | **9342** |
| momentum sustained at 0.814/week | 1103 | 9170 |

The median sits between the 0.89/week and 0.814/week continuous paths and well inside the bracket.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 09-26:

| k | new deaths | per day | weekday-adjusted |
|---|---|---|---|
| 14 | 3901 − 3475 = 426 | 30.43 | — |
| 7 | 3901 − 3699 = **202** | **28.86** | 28.86 (complete week) |
| 6 | 3901 − 3732 = 169 | 28.17 | 28.55 |
| 5 | 3901 − 3759 = 142 | 28.40 | 29.53 |
| 4 | 3901 − 3779 = 122 | 30.50 | 31.22 |
| 3 | 3901 − 3799 = 102 | 34.00 | 34.61 |
| 2 | 3901 − 3833 = 68 | 34.00 | 33.78 |

Six-window mean = 183.93/6 = **30.66/day** raw, **31.09/day** adjusted — but the 2–3 day figures are dominated by the single +49 on 09-26, the largest death day since 09-06. The complete Sun–Sat week (28.86/day) is the only composition-clean read. **λ_D = 28.8 deaths/day = 201.6/week** — essentially the complete-week figure, chosen over the short-window mean because a single day should not set the level, and because setting it higher pushes the implied forward death:case ratio above everything observed (see the check below).

**Death weekday table** (Δdeaths; wk D's Wed/Thu split 62 as 31/31 because the 09-16 value was lost):

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat | total |
|---|---|---|---|---|---|---|---|---|
| wk A | 38 | 35 | 29 | 42 | 38 | 38 | 49 | 269 |
| wk B | 39 | 57 | 32 | 33 | 23 | 39 | 41 | 264 |
| wk C | 51 | 41 | 43 | 39 | 49 | 39 | 38 | 300 |
| wk D | 35 | 35 | 32 | 31* | 31* | 37 | 23 | 224 |
| **wk E** | **33** | **27** | **20** | **20** | **34** | **19** | **49** | **202** |
| mean A–D | 40.75 | 42.00 | 34.00 | 36.25 | 35.25 | 38.25 | 37.75 | 264.25 |
| wk E / mean | 0.810 | 0.643 | 0.588 | 0.552 | 0.965 | 0.497 | 1.298 | **0.764** |

Six of seven weekdays below baseline; the Saturday outlier (1.298) is the +49. No weekday artefact.

**Death growth.**
- **6-week log-linear regression** on (264, 269, 264, 300, 224, 202): ln = 5.575949, 5.594711, 5.575949, 5.703782, 5.411646, 5.308267; Σ = 33.170304, mean **5.528384**. Σ(t−2.5)·dev = −0.1189125 − 0.0994905 − 0.0237825 + 0.0876990 − 0.1751070 − 0.5502925 = **−0.879886**; slope = −0.0502792 → **0.9510**/week. Residuals −0.078133, −0.009092, +0.022425, +0.200538, −0.041319, −0.094419; Σr² = **0.0575287**; /4 → **sd = 0.11993/week**; slope SE = 0.028668, t₄ = 2.776 → ±0.079582 → ratio CI **[0.8782, 1.0297]**.
- **3-week regression** (300, 224, 202): slope = −0.395515/2 = −0.1977575 → **0.8206**/week.
- **Fortnight blocks.** 08-29 → 09-12: 3475 − 2911 = 564 → 40.29/day. 09-12 → 09-26: 426 → 30.43/day. Ratio 426/564 = 0.755319 → √ = **0.8691**/week (last week this read 1.013 — same flip as the cases).
- **Three-week blocks.** 08-15 → 09-05: 850. 09-05 → 09-26: 726. Ratio 0.854118 → e^(−0.157686/3) = **0.9488**/week.
- **Matched 7-day death windows:** 09-20 222/284 = 0.7817; 09-21 214/278 = 0.7698; 09-22 202/267 = 0.7566; 09-24 194/241 = 0.8050; 09-25 176/239 = 0.7364; 09-26 202/224 = 0.9018 (09-23 unavailable — lost 09-16 value). Mean **0.7919**; freshest three **0.8144**.

Structural mean = (0.9510 + 0.8206 + 0.8691 + 0.9488)/4 = **0.8974** — within 0.003 of the case structural mean. **Death ratio sequence: 0.87 / 0.89 / 0.91 / 0.92** (geometric mean 0.897), a whisker above the case path because reported deaths lag reported cases slightly.

**Crude cumulative CFR:** 3175/6604 = 0.4808 (09-05) · 3475/7200 = 0.4826 (09-12) · 3676/7614 = 0.4828 (09-18) · **3901/8067 = 0.4836 (09-26)** — flat at ~0.48 for seven weeks.

**Same-window death:case ratio (Sun–Sat weeks):** 0.464 (08-22), 0.510, 0.469, 0.503, 0.475, **0.511** (09-26). Six-week mean = 2.932/6 = **0.4887**. Aggregates: 14-day 426/867 = **0.4913**; 21-day 726/1463 = **0.4962**; 28-day 990/2026 = **0.4886**. **Point estimate 0.49; working band [0.43, 0.57].**

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 269/569 = 0.473; 264/527 = 0.501; 300/563 = 0.533; 224/596 = 0.376; 202/472 = **0.428**. Mean of five = **0.462**; last three = 0.446. The lagged ratio is drifting down while the same-window ratio is stable, which tells us the reported deaths in this series behave close to contemporaneously with confirmations rather than with a clean one-week lag. **Use 0.46** for the lagged method and down-weight it.

**Resolved-outcome CFR (computed at 2026-09-21, the last curated recovered date):** 3759/(3759 + 1935) = 3759/5694 = **0.6602**. **Unresolved confirmed pool at 09-21 = 7773 − 3759 − 1935 = 2079 cases**, which at that eventual CFR alone owes **≈ 1372 further deaths**. This is why the near-term death floor is sticky: weekly reported deaths are not bounded above by weekly new cases, and a collapse in deaths is less plausible than a collapse in cases.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, drifting 0.492 → 0.490 → 0.488 → 0.486, applied to the case medians.* 419 × 0.492 = 206.1; 316 × 0.490 = 154.8; 282 × 0.488 = 137.6; 258 × 0.486 = 125.4. Total **623.9**.
- *(B) Direct death-series extrapolation* from λ_D = 28.8/day with ratios 0.87/0.89/0.91/0.92 (g = −0.1392621, −0.1165338, −0.0943107, −0.0833816), integrated exactly as in §5.5: +1 = 28.8 × 6.534444 + 25.056 × 0.991625 = 188.19 + 24.85 = **213.04**; +2 = 24.6420 × 5.710002 + 22.3016 × 0.993273 = 140.70 + 22.15 = **162.86**; +3 = 22.0018 × 5.763762 + 20.2929 × 0.994082 = 126.81 + 20.17 = **146.99**; +4 = 20.0528 × 5.790572 + 18.6695 × 0.994082 = 116.12 + 18.56 = **134.68**. Total **657.6**.
- *(C) Lagged ratio 0.46 on the case path shifted back one week.* +1 ← observed cases 09-19…09-26 (8 d) = 8067 − 7614 = 453 → 208.4; +2 ← forecast case days 1–7 = 370.37 → 170.4; +3 ← days 8–14 = 48.57 + 273.53 = 322.10 → 148.2; +4 ← days 15–21 = 42.81 + 243.77 = 286.58 → 131.8. Total **658.8**.

The three bracket 624–659. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment here):

+1 = (206.1 + 213.04 + 104.2)/2.5 = **209.3**; +2 = (154.8 + 162.86 + 85.2)/2.5 = **161.1**; +3 = (137.6 + 146.99 + 74.1)/2.5 = **143.5**; +4 = (125.4 + 134.68 + 65.9)/2.5 = **130.4**.

**Death medians (new): 209 / 161 / 143 / 130** (total **643**). **Cumulative:** 3901 → **4110** → **4271** → **4414** → **4544**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **209** | 4110 | 209/419 = 0.499 | 4110/8486 = 0.4843 |
| +2 | **161** | 4271 | 161/316 = 0.510 | 4271/8802 = 0.4852 |
| +3 | **143** | 4414 | 143/282 = 0.507 | 4414/9084 = 0.4859 |
| +4 | **130** | 4544 | 130/258 = 0.504 | 4544/9342 = 0.4864 |

Implied same-window ratios 0.499–0.510 sit at the upper end of the six observed weeks (0.464–0.511) and right at the most recent reading (0.511), above the 14/21/28-day aggregates (0.491/0.496/0.489). That upward placement is intentional and rests on two things: the last observed week's ratio *is* 0.511, and in a declining, well-established outbreak the reported death:case ratio typically drifts up as ascertainment concentrates on severe presentations and post-mortem-confirmed community deaths while milder detections fall away. Implied cumulative CFR rises only from 0.4836 to 0.4864 over the month and stays far below the 0.660 resolved-outcome ratio.

Weekly-equivalent new deaths: 209 × 7/8 = 182.9 (against 202 observed), then 161, 143, 130 → step ratios 0.905, 0.880, 0.888, 0.909; geometric mean over the four weeks = (130/202)^(1/4) = e^(−0.440734/4) = **0.896/week**, matching the death structural mean (0.897).

**Floor sanity:** the +1 median needs 209 deaths in 8 days = 26.1/day against 28.86/day observed over the last complete week and 30.43/day over 14 — i.e. "keep declining with the cases". **Capacity sanity:** the whole 29-day median death total (643) is less than half the ~1372 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared trend factor plus independent weekly noise**, and read off its marginals. Concretely: each path draws a level multiplier and a weekly-decline multiplier that apply to *all four* windows, plus a small week-specific shock. The dominant uncertainties — where λ₀ really is (the anchor rests on parser fallbacks and a series that lost a value this week) and how fast the decline actually runs (structural estimates span 0.81 to 0.96/week) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** That is high but not 1: the weekday-level noise in the table of §5.4 is clearly idiosyncratic week to week.

The practical consequence is stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, so the mapping is monotone and exact). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads s and uniform ρ = 0.85, sd(Σ_h)/Σ s = √(h + h(h−1)ρ)/h = 1.000, 0.962, 0.949, 0.942 for h = 1…4. The per-window absolute spreads here are close to equal (≈ 419 × 0.17 = 71, 316 × 0.20 = 63, 282 × 0.225 = 63, 258 × 0.25 = 65 at one sd), so I use **shrink factors 1.00 / 0.96 / 0.94 / 0.93** — the ρ = 0.85 values with a small extra widening at +3/+4 to reflect that the trend component (which is perfectly correlated) grows as a share of total variance with horizon. These are wider than the 1.00/0.95/0.92/0.90 used last week.

### 7.2 Width calibration

Each `new` increment is lognormal about its median with a two-piece sd: quantile q = median × exp(σ · z_q), σ = σ_L for z < 0 and σ_R for z > 0. Percentile-to-z map: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, and mirrored above.

Statistical baseline from the fits: prediction sd = s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.11705 (cases) / 0.11993 (deaths), n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (the week ending 09-05) to each horizon's window end: (277−248)/7 = 4.143, 5.143, 6.143, 7.143. That gives √-factors 1.4654, 1.6365, 1.8229, 2.0205 → **cases 0.1715, 0.1916, 0.2134, 0.2365** and **deaths 0.1757, 0.1963, 0.2186, 0.2423**.

Published sds (rounded, and set essentially at the statistical values with a small right skew):

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.170 | 0.195 | 0.170 | 0.195 |
| +2 | 0.200 | 0.230 | 0.198 | 0.228 |
| +3 | 0.225 | 0.260 | 0.222 | 0.257 |
| +4 | 0.250 | 0.290 | 0.245 | 0.286 |

Why these, and why they grow:

1. **Trend direction is still two-sided at the 95% level.** The case regression CI is [0.8714, 1.0179] and the death CI [0.8782, 1.0297]; both contain 1.0. The four structural estimates span 0.814–0.959 for cases.
2. **The residual sd is itself rising** (cases 0.0828 → 0.1016 → **0.1170**/week over three runs), because a straight line in logs cannot fit a break. The fit therefore now carries most of the uncertainty by itself, and — unlike two runs ago — I apply no blanket inflation on top.
3. **The right tail stays open but is no longer privileged.** σ_R/σ_L ≈ 1.15 (last week's implied skew was larger). The remaining upside arguments are the 53-day-stale 13,393-case investigation pool with the 07-22 dump as precedent, and the fact that INSP demonstrably republishes reports (`outdated_INSP_reports.csv`, N°131 superseded on 09-26). The argument I have *removed* is the isolation-occupancy jump, which has reversed.
4. **The left tail is now genuinely open.** Momentum at 0.78–0.81/week, if it simply continued, would produce roughly 1103 new cases over the 29 days against my median 1275 — about the 20th–25th percentile of the published distribution, which is where a live and well-evidenced scenario belongs.
5. **Growth with horizon is driven by the k² term**: the 90% width of case `new` runs 260 → 234 → 237 → 245 in absolute counts but 0.62 → 0.74 → 0.84 → 0.95 as a fraction of the median, strictly increasing. The +1 window is 8 days versus 7, so its absolute width is the least comparable; per-day, the case 90% widths are 32.5, 33.4, 33.9, 35.0 — also increasing.

Worked example (+1 cases, median 419, σ_L = 0.170, σ_R = 0.195): lo90 = 419 × e^(−1.6449 × 0.170) = 419 × e^(−0.279633) = 419 × 0.756061 = 316.8 → **317**; lo50 = 419 × e^(−0.114665) = 419 × 0.891665 = 373.6 → **374**; hi50 = 419 × e^(+0.131528) = 419 × 1.140570 = 477.9 → **478**; hi90 = 419 × e^(+0.320756) = 419 × 1.378169 = 577.5 → **577**. Every other cell in the CSV is the same operation with the horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 317** over 8 days = 39.6/day, weekly-equivalent 277 = 0.70 of the last observed week. That is the "decline steepens to ~0.6/week" corner — implausible as a central case, appropriate as a 5th percentile given that the series has already produced two consecutive 0.79/0.84 weeks.
- **+1 cases hi90 = 577** over 8 days = 72.1/day, weekly-equivalent 505 — back to the 09-18 level and above every reading since. This is the backlog-release / report-revision corner.
- **+4 cases lo90 = 171/week = 24.4/day**, −57% on the anchor rate: momentum (0.814/week) sustained for four straight weeks and then some.
- **+4 cases hi90 = 416/week = 59.4/day**, +5% on the anchor rate: the decline stalls completely and the curve returns to a plateau.
- **+1 deaths lo90 = 158** over 8 days = 19.8/day, below every 7-day death rate observed since early August (lowest 28.86/day) though above the lowest single day (+19 on 09-25). A genuine floor, kept non-trivially above zero by the ~1372 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 208/week = 29.7/day**, slightly above the current rate — the "deaths stall while cases fall" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 4828 / median cases 9342 = 0.517 and / hi90 cases 9910 = 0.487; lo90 deaths 4374 / lo90 cases 9003 = 0.486. All near the 0.49 incremental ratio and far below the 0.660 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 4828 − 3901 = **927**, against ~1372 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 260, 234, 237, 245 · 50%: 104, 93, 94, 96
- cases cumulative — 90%: 260, 474, 687, 907 · 50%: 104, 190, 273, 360
- deaths new — 90%: 130, 118, 119, 121 · 50%: 52, 47, 47, 48
- deaths cumulative — 90%: 130, 238, 345, 454 · 50%: 52, 95, 137, 180

Cumulative widths are strictly increasing with horizon for both metrics; `new` widths dip from +1 to +2 in absolute terms only because the +1 window is 8 days and the median is much larger there — per-day and as a fraction of the median they increase monotonically.

---

## 8. Key assumptions and limitations

1. **The central path is a real, moderately damped decline: weekly ratios 0.86 / 0.88 / 0.90 / 0.92, geometric mean 0.890/week** — down hard from last week's 0.969. The evidence is the trailing-7 case total falling 596 → 395 in fourteen days and breaking 19% below the August trough of 487; seven matched-window ratios spanning 0.728–0.837; Sun–Sat weekly totals of 472 then 395 after 527/563/596; the fortnight-block statistic flipping from +1.3%/week to −13.5%/week; and a death series moving in lockstep (300 → 202). The turning point is **recognised, not imposed** — it was already visible a fortnight ago and has now been confirmed by two more weeks of data.
2. **λ₀ = 57.0 cases/day and λ_D = 28.8 deaths/day at 2026-09-26.** Cases: seven endpoint-exact windows give 61.93 (14 d), **56.43** (7 d, complete Sun–Sat), 55.67, 58.80, 61.75, 59.00, 60.50 (6→2 d); weekday-adjusted short-window mean 56.73. Deaths: 30.43 (14 d), **28.86** (7 d), 28.17/28.40/30.50/34.00/34.00 (6→2 d); the short windows are inflated by the single +49 on 09-26, so the complete week governs.
3. **The prior median was ~27% too high on cases and ~21% too high on deaths, for the second consecutive week** (best estimates at 09-27: cases ≈ 8119 vs a median of 8254, ~11th percentile; deaths ≈ 3929 vs 3981, ~12th percentile). Decomposing the miss shows essentially all of it came from the trend, not the level. **What changed:** the six-week regression is demoted from central estimate to upper anchor; the central ratio is the four-estimate structural mean (0.895) rather than the regression; the left and right tails are now near-symmetric in log space; and the between-horizon shrink factors were widened (1.00/0.96/0.94/0.93 from 1.00/0.95/0.92/0.90).
4. **Flattening of the decline (0.86 → 0.92) is a judgement call, and the largest single one in this file.** It rests on the trailing-7 ticking up on the final day (375 → 395), the weekday-matched Saturday rising 58 → 78, the observation that two anomalously low single days (Mon 0.51×, Fri 0.52× of baseline) carry much of the previous week's steepness, and general long-tail behaviour in declining Ebola outbreaks. If instead the momentum rate (0.814/week) simply continued, the 29-day new-case total would be ~1103 against my median 1275 — around the 20th–25th percentile of the published distribution, i.e. explicitly inside the band.
5. **The anchor rests on five consecutive parser-fallback rows, and the series lost a previously-published value.** 09-22 … 09-26 come from SitReps N°131–135, whose `recovered` fields (70, 56, 43) and isolation fields (453, 446, 474) are unreliable. The 09-16 deaths value present last week (3605) is **blank** this week. Cases/deaths are retained because their increments are unremarkable and because three successive cohorts of fallback rows (09-11/12, then 09-17/18) have been vindicated once the curated series advanced past them. All recovered-based statistics are computed at 09-21/22.
6. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.492→0.486 on the case medians → 624; (B) direct death-series extrapolation at 0.87/0.89/0.91/0.92 from 201.6/week → 658; (C) the 1-week-lagged ratio 0.46 on the case path shifted back a week → 659. Weighted 1/1/0.5 → **209 / 161 / 143 / 130**.
7. **The same-window death:case ratio is stable at ~0.49 and the forecast sits slightly above it (0.499–0.510).** Observed 0.464, 0.510, 0.469, 0.503, 0.475, **0.511**; aggregates 0.491 (14 d), 0.496 (21 d), 0.489 (28 d). The upward placement tracks the most recent week and the standard drift in reported CFR as a declining outbreak's ascertainment concentrates on severe and post-mortem-confirmed cases. Weekly deaths are not capped by weekly new cases: **2079 confirmed cases were unresolved at 09-21, owing ≈ 1372 further deaths** at the observed 0.660 resolved-outcome ratio — more than double the 643 the whole 29-day median path requires.
8. **Last week's one contradicting indicator has reversed.** `national_suspected_cases_in_isolation` went 919.5 (09-13…09-16) → 870.0 (09-19…09-22) → 457.7 (09-23…09-25, unreliable rows). It no longer argues that confirmations are being throttled by a bottleneck. This is why σ_R/σ_L is only ~1.15 rather than the larger skew used previously.
9. **No weekday reporting artefact explains the decline.** All seven weekdays in the most recent week run below their own four-week means (sum ratio 0.732); for deaths, six of seven (sum ratio 0.764). There is no backlog-dump day (max +78) and no testing-step signature.
10. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08. The forecast encodes the observed change in trajectory empirically through the ratio sequence and attributes it to nothing. Where the data were too thin for a defensible statement, I have said so rather than filled the gap: (a) the cause of the decline; (b) whether the isolation-occupancy collapse on 09-23 is real or a parse error; (c) anything about suspected cases or the investigation pool after 2026-08-04.
11. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why, for example, the +4 cumulative 90% interval (907 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (976) but far wider than a single window's.
12. **The +1 window is 8 days (2026-09-27 … 2026-10-04), not 7,** because the anchor falls on a Saturday. Handled explicitly in every rate integration; the weekly-equivalents of the +1 medians are 419 × 7/8 = 367 cases and 209 × 7/8 = 183 deaths.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-09-27 … 2026-10-04) and clean **7-day** weeks at +2/+3/+4; `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 269. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 8067 + (317, 337, 351, 363, 374, 383, 392, 401, 410, 419, 429, 440, 452, 464, 478, 494, 513, 538, 577) = (8384, 8404, 8418, 8430, 8441, 8450, 8459, 8468, 8477, 8486, 8496, 8507, 8519, 8531, 8545, 8561, 8580, 8605, 8644) ✔. Deaths: 3901 + (158, 168, 175, 181, 186, 191, 196, 200, 205, 209, 214, 220, 225, 232, 238, 246, 256, 268, 288) = (4059, 4069, 4076, 4082, 4087, 4092, 4097, 4101, 4106, 4110, 4115, 4121, 4126, 4133, 4139, 4147, 4157, 4169, 4189) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 8384 > 8067; the minimum death cumulative is 4059 > 3901. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 8384 → 8619 → 8823 → 9003, cases median 8486 → 8802 → 9084 → 9342, cases hi90 8644 → 9093 → 9510 → 9910; deaths lo90 4059 → 4179 → 4282 → 4374, deaths median 4110 → 4271 → 4414 → 4544, deaths hi90 4189 → 4417 → 4627 → 4828. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 8067 + 419 + 316 + 282 + 258 = **9342** ✔; deaths 3901 + 209 + 161 + 143 + 130 = **4544** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-10-04 / 10-11 / 10-18 / 10-25, all strictly after forecast_date 2026-09-29, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-09-22.csv` / `reasoning/2026-09-22_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
