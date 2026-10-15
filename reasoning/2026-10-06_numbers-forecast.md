# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-10-06 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-10-06T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-10-06.csv` (16 rows, DRC only, 19-quantile schema)
**Prior (in-repo, not mounted under `prior_forecasts/`):** `forecasts/numbers/2026-09-29.csv` + `reasoning/2026-09-29_numbers-forecast.md` — scored in §3, not copied.

**Headline: the September decline has stopped and partly reversed.** The file now runs unbroken to **2026-10-02**, and for the first time in five weeks the whole tail is *curated GitHub* data rather than parser fallbacks. The trailing-7-day confirmed-case total bottomed at **375** (09-25) / **383** (09-27) and has risen on **six consecutive days** to **453** (10-02) — +18.3% on the matched Sun–Fri comparison (317 → 375) and +20.8% on the Fri-aligned week (375 → 453). Deaths did the same: trailing-7 bottomed at **176** (09-25) and is back to **228** (10-02). My 2026-09-29 forecast extrapolated weekly ratios of 0.86/0.88/0.90/0.92; the realised first step was roughly **1.13–1.21**, and the +1 outturn now looks to be about the **82nd percentile** of that forecast — a ~20% under-shoot, immediately after two consecutive ~25% over-shoots. The lesson taken is not "reverse again" but **stop chasing single-week momentum in either direction**: the Fri-aligned weekly case totals of the last nine weeks (535, 634, 615, 487, 577, 591, 501, 375, 453) have week-to-week log-ratio sd ≈ **0.19** around a trend of only about **−2%/week**. This forecast therefore sets a modest, slowly steepening decline (**0.97 / 0.95 / 0.93 / 0.92**, geometric mean **0.942/week**), places λ₀ slightly *below* the hot latest week, and **widens every band by ~20–25%** relative to last week.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-10-02** (134 data rows); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now carry `latest_date` **2026-10-02**, `downloaded_this_run: true`, `used_local_cache: false`, with `latest_value` cases **8442**, deaths **4080**, recovered **2213**, isolation **846**. Suspected cases / under-investigation still stop at **2026-08-04** (270; 13393); suspected deaths at 2026-07-11 (91). `insp_fallback` is for 2026-10-01 with an **empty** `values` dict (SitRep N°141); the combined 10-01 row therefore comes from GitHub (8376/4042). `github_parser_conflicts` now runs to 2026-10-01 and resolves every 09-27 … 10-01 day `github_retained` against obviously broken parser values (270, 380, 328, 474, 4 for cases) |
| `data/processed/outdated_INSP_reports.csv` | Records that on **2026-10-05** the 2026-10-01 report (N°140) was superseded by a republished N°141. Fifth such event. Direct evidence that INSP revises reports; no numbers taken from it |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `.../numerical_data_uganda_cases.csv` | Checked, **not used**. Uganda's series stops at **2026-07-28** (20 cumulative confirmed cases, 2 deaths) and is 70 days stale; this task is DRC-only and Uganda belongs to the spillover forecast |
| `data/processed/README_bdbv2026_mobility_data.md` | Re-checked. Contains **no case or death counts and no intervention data**. Every layer is static or ends before/early in the outbreak (OSRM static 2026-03; IDP weekly ends 2025-12-22; Flowminder April 2026 OD snapshot; short-trip cohorts end 2026-06-08). Nothing here can inform the October trend, so no mobility figure enters the forecast |
| `forecasts/numbers/2026-09-29.csv`, `reasoning/2026-09-29_numbers-forecast.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. INSP (the DRC national public-health institute) is the sole authority, so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### Data-quality notes taken from the file itself

1. **The anchor is now curated, not a parser fallback.** This is the single biggest quality improvement in weeks. Last week the five tail rows (09-22 … 09-26) were SitRep fallbacks; the curated series has since caught up and **vindicated all five exactly**: 7820/3779, 7890/3799, 7946/3833, 7989/3852, 8067/3901 are unchanged in the current file. Three successive cohorts of fallback rows have now been vindicated, which retrospectively justifies retaining them.
2. **Two values I flagged last week were corrections, and both resolved my way.** (a) The `national_cumulative_confirmed_deaths` cell at 09-16 that had gone blank is back: **3605**. (b) The apparent near-halving of `national_suspected_cases_in_isolation` on 09-23/24/25 (453/446/474) was indeed a parse error — `github_parser_conflicts` shows GitHub values **893 / 848 / 828** retained against those parser values. I was right not to take that collapse at face value.
3. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single day in the last 35 is **+78** (09-26); the newest six days run 49, 55, 53, 76, 76, 66. The 08-05 row (cases "1", deaths "850") is still a mis-parsed grid and is excluded from every rate window; 08-06 stays in the cumulative series but is never used as a rate endpoint.
4. **A 4-day reporting lag sits between the anchor and the forecast date.** The series ends 10-02 but forecast_date is 10-06, so three days of the +1 window (10-03, 10-04, 10-05) have already happened and are unobservable here. That is priced into the +1 interval width, not the median.
5. **INSP republishes.** The 10-01 report was superseded on 10-05 (N°140 → N°141). Revision risk is therefore real in both directions and is one reason the bands are wide.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year through the end of each month: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So **Sep d → doy 243 + d**, **Oct d → doy 273 + d**, **Nov d → doy 304 + d**. The weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-02 → doy 275; 275 − 209 = 66; 66 mod 7 = 3 → Tue + 3 = **Friday** (anchor).
- 2026-10-06 → doy 279; 70 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-10-11 → doy 284; 75 mod 7 = 5 → Tue + 5 = **Sunday** ✔
- 2026-10-18 → doy 291; 82 mod 7 = 5 → **Sunday** ✔
- 2026-10-25 → doy 298; 89 mod 7 = 5 → **Sunday** ✔
- 2026-11-01 → doy 305; 96 mod 7 = 5 → **Sunday** ✔
- 2026-10-04 (doy 277; 68 mod 7 = 5) is a Sunday but is **before** forecast_date, so it drops out of the horizon set; it was last week's +1 and is scored in §3.

The four Sundays strictly after forecast_date are therefore **2026-10-11, 10-18, 10-25, 11-01**.

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-02** (Fri) | **8442** | **4080** | `DRC_numerical_data_daily.csv` last row; both match `metadata.json` → github `latest_date` 2026-10-02, `latest_value` 8442 / 4080, `downloaded_this_run: true` |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both.

**`days_from_anchor`** (doy subtraction from 275): 284 − 275 = **9**; 291 − 275 = **16**; 298 − 275 = **23**; 305 − 275 = **30**.

So the **+1 window is 9 days** (2026-10-03 … 2026-10-11 inclusive) — two days longer than a week, because the anchor is a Friday. This is handled explicitly in every rate integration below, and it means the +1 `new` figures are **not** directly comparable with +2…+4 (weekly-equivalent = ×7/9).

---

## 3. Scoring the 2026-09-29 forecast — the median was ~20% too **low** on both metrics, reversing two weeks of over-shoot

The prior +1 horizon was **2026-10-04**, two days past the end of the current file. Best estimate of the outturn, built from the file:

**Weekday factors** from the four complete weeks 08-30 → 09-26 (Δcases by weekday): Sun 59/82/58/61 → mean **65.00**; Mon 86/71/87/40 → **71.00**; Tue 64/86/59/47 → **64.00**; Wed 92/99/71/70 → **83.00**; Thu 94/80/66/56 → **74.00**; Fri 86/91/73/43 → **73.25**; Sat 82/87/58/78 → **76.25**. Weekly total 506.5, daily mean **72.357**. Sat factor = 76.25/72.357 = **1.0538**; Sun factor = 65.00/72.357 = **0.8983**.

- **Cases at 10-04.** Current level 64.71/day (the complete Sat–Fri week 09-26 → 10-02 = 453). Sat 10-03 ≈ 64.71 × 1.0538 ≈ 68; Sun 10-04 ≈ 64.71 × 0.8983 ≈ 58. So **cases ≈ 8442 + 126 = 8568** (plausible range ~8540–8600).
- **Deaths at 10-04.** Death weekday means over the same four weeks: Sun 39.5, Mon 40.0, Tue 31.75, Wed 30.0, Thu 35.0, Fri 33.5, Sat 37.75; total 247.5, daily mean **35.357**; Sat factor **1.0677**, Sun factor **1.1172**. Current level 32.57/day (228/7). Sat ≈ 34.8, Sun ≈ 36.4 → **deaths ≈ 4080 + 71 = 4151**.

| Prior +1 target (2026-10-04) | lo90 | lo50 | median | hi50 | hi90 | best estimate | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases cumulative | 8384 | 8441 | **8486** | 8545 | 8644 | **≈ 8568** | ~**82nd** |
| DRC deaths cumulative | 4059 | 4087 | **4110** | 4139 | 4189 | **≈ 4151** | ~**82nd** |

In increment space from the 8067 / 3901 anchor: cases **≈ 501** against a median of 419 → the median was **19.6% too low**; 501 sits between hi60 (494, 80th) and hi70 (513, 85th), (501 − 494)/19 = 0.368 → ≈ **81.8th** percentile. Deaths **≈ 250** against 209 → **19.6% too low**; 250 sits between hi60 (246, 80th) and hi70 (256, 85th) → ≈ **82nd** percentile. The 90% band contained both outturns — **nine weeks running**.

**Diagnosis — I am trend-chasing, and the band is too narrow in the body.** Case percentile history: ~87th (08-11), ~17–24th (08-18), ~11–13th (08-25), ~84th (09-01), ~61st (09-08), ~6th (09-15), ~11th (09-22), **~82nd (09-29)**. Only **one of eight** outturns has landed inside the central 50% (expected: four), while **eight of eight** landed inside the central 90% (expected: ~7). The tails are about right; the body is too tight, and the point forecast oscillates because I keep re-centring on the latest one or two weeks of a series whose week-to-week log-ratio sd is ≈ 0.15–0.19.

Decomposing last week's miss: prior λ₀ = 57.0 cases/day. A *flat* 8-day projection would have given 456 against the ≈ 501 outturn — still 9% low. So roughly half the error came from setting λ₀ at a week (395 cases) that was the bottom of an oscillation, and half from superimposing a 0.86/week decline on top of it.

**What I changed as a result.**

1. **λ₀ is shaded *away* from the latest week, not onto it.** The latest week (453 cases, 64.71/day) is now an oscillation *high*; I set λ₀ = **64.0/day**, ~1% below it, and λ_D = **31.8/day**, ~2.4% below the latest death week. This is the symmetric application of last week's lesson, not a reversal of it.
2. **The ratio path is pulled back toward the multi-week structural mean and away from momentum.** Momentum is now **+1.21/week**; the five structural estimates average **0.914**. I publish **0.97 / 0.95 / 0.93 / 0.92** (geometric mean 0.942) — between the two but much closer to structure, and deliberately *shallower* than last week's 0.890 because the structural estimates themselves have flattened.
3. **Every band is widened by ~20–25%.** Case σ at +1 goes from 0.170/0.195 to **0.205/0.230**; at +4 from 0.250/0.290 to **0.293/0.328**. Deaths are now set *wider* than cases (their Fri-aligned regression residual sd is 0.164 against 0.152 for cases). This is the direct response to one-in-eight coverage of the central 50%.
4. **Alignment switched from Sun–Sat to Fri-aligned weeks for the trend statistics.** The anchor is a Friday, so Fri-aligned weekly totals are endpoint-exact at the anchor and use every available day; the Sun–Sat series would waste the six newest days. All regressions in §5 are Fri-aligned.
5. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics use gap-immune cumulative differences; deaths remain a 1/1/0.5 blend of three methods.

---

## 4. The data window used

**Daily flow, 09-20 → 10-02** (all curated GitHub values; the 09-27 … 10-01 rows resolved `github_retained` against broken parser values):

| date | wkday | cases | Δ | deaths | Δ |
|---|---|---|---|---|---|
| 09-20 | Sun | 7733 | +61 | 3732 | +33 |
| 09-21 | Mon | 7773 | **+40** | 3759 | +27 |
| 09-22 | Tue | 7820 | +47 | 3779 | +20 |
| 09-23 | Wed | 7890 | +70 | 3799 | +20 |
| 09-24 | Thu | 7946 | +56 | 3833 | +34 |
| 09-25 | Fri | 7989 | **+43** | 3852 | **+19** |
| 09-26 | Sat | 8067 | +78 | 3901 | +49 |
| **09-27** | Sun | 8116 | +49 | 3924 | +23 |
| 09-28 | Mon | 8171 | +55 | 3954 | +30 |
| 09-29 | Tue | 8224 | +53 | 3982 | +28 |
| 09-30 | Wed | 8300 | **+76** | 4018 | +36 |
| 10-01 | Thu | 8376 | **+76** | 4042 | +24 |
| **10-02** | Fri | **8442** | +66 | **4080** | +38 |

Increment checks: cases 49+55+53+76+76+66 = **375** = 8442 − 8067 ✔; deaths 23+30+28+36+24+38 = **179** = 4080 − 3901 ✔.

**Trailing-7-day case totals, V(d) − V(d−7)** (gap-immune, no interpolation):

| ending | 09-19 | 09-20 | 09-21 | 09-22 | 09-23 | 09-24 | 09-25 | 09-26 | 09-27 | 09-28 | 09-29 | 09-30 | 10-01 | 10-02 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cases | 472 | 475 | 428 | 416 | 415 | 405 | **375** | 395 | 383 | 398 | 404 | 410 | 430 | **453** |

Six consecutive rises from 383 (09-27) to 453 (10-02). **This is the key new fact of the week.**

**Trailing-7-day death totals:** 224 (09-19), 222, 214, 202, 194, 194, **176** (09-25), 202, 192, 195, 203, 219, 209, **228** (10-02). Same shape: trough on 09-25, +29.5% recovery by 10-02. (09-23's value is computable again now that the 09-16 deaths cell, 3605, has returned.)

**Fri-aligned weekly totals** (V(Fri) − V(Fri−7); endpoint-exact at the anchor):

| week ending (Fri) | cases | Δ ratio | deaths | Δ ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-07 | 535 | — | 295 | — | 0.551 |
| 08-14 | 634 | 1.185 | 356 | 1.207 | 0.562 |
| 08-21 | 615 | 0.970 | 334 | 0.938 | 0.543 |
| 08-28 | 487 | 0.792 | 256 | 0.766 | 0.526 |
| 09-04 | 577 | 1.185 | 272 | 1.063 | 0.471 |
| 09-11 | 591 | 1.024 | 303 | 1.114 | 0.513 |
| 09-18 | 501 | 0.848 | 239 | 0.789 | 0.477 |
| 09-25 | **375** | 0.749 | **176** | 0.736 | 0.469 |
| **10-02** | **453** | **1.208** | **228** | **1.295** | **0.503** |

Eight week-on-week ratios ranging **0.749 → 1.208**. Geometric mean over the eight = (453/535)^(1/8) = e^(−0.166343/8) = e^(−0.020793) = **0.979/week**. Standard deviation of the eight log-ratios: mean = −0.020665; deviations 0.190564, −0.009794, −0.212528, 0.190564, 0.044382, −0.144261, −0.268555, 0.209630; Σ(dev²) = 0.256742; /7 = 0.036677 → **sd = 0.1915 per week**. That volatility is the central fact behind the interval widths in §7.

**Matched-week comparison that removes the weekend-alignment issue** (Sun–Fri blocks, 6 days each): wk C 09-06→09-11 = 509; wk D 09-13→09-18 = 414; wk E 09-20→09-25 = **317**; wk F 09-27→10-02 = **375**. So the latest block is **+18.3% on one week back** but **−9.4% on two weeks back** (375/414 = 0.906 → √ = **0.952/week** over the two-week span).

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched 7-day window ratios

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 09-26 | 395 | 472 | 0.8369 |
| 09-27 | 383 | 475 | 0.8063 |
| 09-28 | 398 | 428 | 0.9299 |
| 09-29 | 404 | 416 | 0.9712 |
| 09-30 | 410 | 415 | 0.9880 |
| 10-01 | 430 | 405 | 1.0617 |
| 10-02 | 453 | 375 | 1.2080 |

Monotone increase across the whole table. Freshest three mean = 3.2577/3 = **1.086**. Mechanically, part of this is the two anomalously weak days (Mon 09-21 +40, Fri 09-25 +43) rolling out of the denominator window, so the 10-02 figure of 1.208 overstates the true re-acceleration — but **every one of the last five readings is above the 0.73–0.84 band that prevailed a week ago**, which cannot be explained away by two days.

### 5.2 Longer windows and regressions

- **Fortnight blocks (gap-immune).** 09-04 → 09-18 (14 d): 7614 − 6522 = 1092 → 78.00/day. 09-18 → 10-02 (14 d): 8442 − 7614 = 828 → 59.14/day. Ratio 828/1092 = 0.75824 → per week **√0.75824 = 0.8708**. (This statistic straddles the mid-September step down and so is the steepest of the set.)
- **Three-week blocks.** 08-21 → 09-11 (21 d): 7113 − 5458 = 1655. 09-11 → 10-02 (21 d): 8442 − 7113 = 1329. Ratio 1329/1655 = 0.80302 → e^(ln 0.80302 / 3) = e^(−0.219383/3) = e^(−0.0731277) = **0.9295**/week.
- **Four-week blocks.** 08-07 → 09-04 (28 d): 6522 − 4209 = 2313. 09-04 → 10-02 (28 d): 8442 − 6522 = 1920. Ratio 0.83009 → e^(−0.186215/4) = e^(−0.0465538) = **0.9545**/week.
- **6-week log-linear regression** on the Fri-aligned weekly totals (487, 577, 591, 501, 375, 453), t = 0…5. ln = 6.188264, 6.357842, 6.381816, 6.216606, 5.926926, 6.115892; Σ = 37.187346, mean = **6.197891**; Σ(t−2.5)² = 17.5. Σ(t−2.5)·dev = +0.0240675 − 0.2399265 − 0.0919625 + 0.0093575 − 0.4064475 − 0.2049975 = **−0.909909**; slope = −0.909909/17.5 = **−0.0519948** → weekly ratio e^(−0.0519948) = **0.9493**.
- **Regression residual sd.** Fitted (t = 0…5): 6.327878, 6.275883, 6.223888, 6.171894, 6.119899, 6.067904. Residuals −0.139614, +0.081959, +0.157928, +0.044712, −0.192973, +0.047988; Σr² = **0.092691**; /4 = 0.0231728 → **sd = 0.15223/week** (up from 0.11705 on last week's Sun–Sat series — the series has got noisier, not smoother). Slope SE = 0.15223/√17.5 = 0.036390; t₄ = 2.776 → ±0.101019 → slope CI [−0.153014, +0.049024] → **weekly-ratio 95% CI [0.8581, 1.0502]**. It comfortably contains 1.0 now, which is why the upper tail is open.
- **5-week Fri-aligned regression** (577, 591, 501, 375, 453): ln = 6.357842, 6.381816, 6.216606, 5.926926, 6.115892; mean 6.1998164; Σ(t−2)·dev = −0.3160512 − 0.182000 + 0 − 0.272890 − 0.167848 = −0.938789; Σ(t−2)² = 10 → slope −0.0938789 → **0.9104**/week.
- **4-week Sun–Fri block regression** (509, 414, 317, 375): ln = 6.232448, 6.025866, 5.758902, 5.926926; mean 5.9860355; Σ(t−1.5)·dev = −0.3696188 − 0.0199153 − 0.1135668 − 0.0886643 = −0.5917652; Σ(t−1.5)² = 5 → slope −0.118353 → **0.8884**/week.
- **3-week Sun–Fri block regression** (414, 317, 375): slope = (−0.121968 + 0.023028)/2 = −0.049470 → **0.9517**/week.

**Synthesis.** Five structurally distinct estimates: 6-week fit **0.9493**, 5-week fit **0.9104**, 4-week blocks **0.8884**, 3-week blocks **0.9517**, fortnight blocks **0.8708**. Simple mean = 4.5706/5 = **0.9141** — this is the figure I carry forward as "structure". The block statistics at 3 and 4 weeks (0.9295, 0.9545) sit just above it; momentum (matched 7-day windows, freshest) is **1.21**; the eight-week geometric mean is **0.979**.

**Central call: weekly ratios 0.97 / 0.95 / 0.93 / 0.92**, geometric mean = (0.97 × 0.95 × 0.93 × 0.92)^(1/4) = 0.7884354^(1/4) = e^(−0.237712/4) = e^(−0.059428) = **0.942/week**. Three judgement calls are embedded here and each is named:

1. **The first step (0.97) sits well above the structural mean (0.914) but far below momentum (1.21).** The reason for lifting it is that the level is visibly still rising at the end of the window (§5.3: weekday-adjusted rate 63.1/day over 6 days, 64.6 over 5, 66.6 over 4, 68.5 over 3). The reason for not going to 1.0 or above is that two of the three biggest recent days (09-30 +76, 10-01 +76) are Wed/Thu, which carry the highest weekday factors, and that the last eight weeks have never sustained two consecutive ratios above 1.0 except at the 08-07 → 08-14 peak.
2. **The path steepens (0.97 → 0.92) rather than flattening.** This is the opposite of last week's shape, and it is deliberate: the current point sits ~4.9% above the 6-week regression's own fitted value at 10-02 (453 vs 431.8), so mean-reversion toward the fitted trend implies the early weeks give back some of the bounce, after which the ratio settles at roughly the structural mean. The terminal ratio 0.92 is very close to the five-estimate mean 0.914.
3. **No turning point is imposed in either direction.** I do not declare the outbreak resurgent (one week of +18% is well within the observed ±19% weekly noise), and I do not declare the decline resumed (the six-day monotone rise is real and is reflected in the first-step ratio). What the data support is a **slow decline with large oscillations**, and that is what is published.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment data, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak. I therefore cannot credit any specific pharmaceutical or non-pharmaceutical intervention with the mid-September step down, and I cannot rule one out either. Crucially, I also cannot verify that any such effect *persisted*: the series itself says the mid-September improvement did not continue into October. The forecast encodes that empirically through the ratio sequence rather than through any assumed mechanism, and assumes no new step-change inside the window.

### 5.3 Level at the anchor (2026-10-02)

Endpoint-exact windows, all ending at the anchor (V(10-02) − V(10-02 − k)). The weekday adjustment multiplies the raw rate by (k × 72.357) / (sum of the constituent weekdays' four-week means), using the weekday means from §3 (Sun 65.00, Mon 71.00, Tue 64.00, Wed 83.00, Thu 74.00, Fri 73.25, Sat 76.25; overall daily mean 72.357):

| k (days) | window | new cases | per day | weekday-adjusted |
|---|---|---|---|---|
| 14 | 09-18 → 10-02 | 828 | 59.14 | — |
| 10 | 09-22 → 10-02 | 622 | 62.20 | — |
| 7 | 09-25 → 10-02 | **453** | **64.71** | 64.71 (complete Sat–Fri week, no composition bias) |
| 6 | 09-26 → 10-02 | 375 | 62.50 | 63.07 |
| 5 | 09-27 → 10-02 | 326 | 65.20 | 64.58 |
| 4 | 09-28 → 10-02 | 271 | 67.75 | 66.64 |
| 3 | 09-29 → 10-02 | 218 | 72.67 | 68.51 |

Mean of the four short weekday-adjusted windows = (63.07 + 64.58 + 66.64 + 68.51)/4 = 262.80/4 = **65.70/day**. The within-week pattern now **drifts upward** as the window shortens (63.1 → 68.5), the mirror image of a fortnight ago. The level is not sitting still; it is edging up.

**λ₀ = 64.0 cases/day = 448/week at 2026-10-02.** That is 1.1% *below* the complete-week figure and 2.6% below the short-window adjusted mean, but 8.2% above the 14-day rate. The downward shade is the explicit correction from §3: the complete week is at the top of an oscillation whose amplitude is ±19%, and last week's miss came in large part from anchoring on an oscillation extreme. A cross-check: blending 0.6 × last week (453) + 0.4 × the regression's fitted value at 10-02 (431.8) gives 444.5/week = 63.5/day, within 0.8% of 64.0.

### 5.4 Corroborating indicators

**Day-of-week structure (reporting-artefact check).** Δcases by weekday:

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat | total |
|---|---|---|---|---|---|---|---|---|
| wk B (08-30→09-05) | 59 | 86 | 64 | 92 | 94 | 86 | 82 | 563 |
| wk C (09-06→09-12) | 82 | 71 | 86 | 99 | 80 | 91 | 87 | 596 |
| wk D (09-13→09-19) | 58 | 87 | 59 | 71 | 66 | 73 | 58 | 472 |
| wk E (09-20→09-26) | 61 | **40** | 47 | 70 | 56 | **43** | 78 | 395 |
| **wk F (09-27→10-02, 6 d)** | **49** | **55** | **53** | **76** | **76** | **66** | — | **375** |
| mean wk B–E | 65.00 | 71.00 | 64.00 | 83.00 | 74.00 | 73.25 | 76.25 | 506.50 |
| **wk F / mean B–E** | 0.754 | 0.775 | 0.828 | 0.916 | 1.027 | 0.901 | — | **0.872** |
| **wk F / wk E** | 0.803 | 1.375 | 1.128 | 1.086 | 1.357 | 1.535 | — | **1.183** |

Two readings coexist and both are in the forecast. Against the four-week baseline, wk F is still **below** on five of six weekdays (sum ratio 0.872), i.e. the level is genuinely lower than mid-September. Against wk E it is **up** on five of six (sum ratio 1.183), i.e. the fall has reversed. There is no backlog-dump signature (no day above +78) and no testing-step signature — the rise is spread across Mon, Tue, Wed, Thu and Fri rather than concentrated in one reporting day.

**`national_suspected_cases_in_isolation` — flat, and the earlier "collapse" was a parse error.** Mean over 09-19 … 09-25 (886, 821, 839, 885, 893, 848, 828) = 6000/7 = **857.1**; mean over 09-26 … 10-02 (773, 817, 759, 851, 842, 869, 846) = 5757/7 = **822.4**. A 4% fall, well inside the series' own noise. Occupancy is therefore roughly stable while confirmations rose — which argues against a confirmation bottleneck building a backlog, and so against a large upside spike. It is a mild, not decisive, brake on the right tail.

**`national_cumulative_recovered_cases`:** 1951 (09-22) → 2033 (09-25) → **2213 (10-02)**. Over the last 7 days: 2213 − 2033 = 180 → **25.7/day**, essentially unchanged from 25.5/day a fortnight ago. Recoveries lag confirmation by roughly 2–3 weeks, so this reflects mid-September incidence and is not evidence about October. It is used only for the resolved-outcome CFR in §6.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **59 days stale**. An unresolved investigation pool of that size against 8442 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

### 5.5 Central path — piecewise-exponential integration

λ₀ = **64.0 cases/day** at 10-02 (day 0). Weekly ratios **0.97 / 0.95 / 0.93 / 0.92**, with week 5 held at 0.92 (needed because +4 runs to day 30). g_k = ln r_k = **−0.0304592, −0.0512933, −0.0725707, −0.0833816, −0.0833816**. Weeks run days 1–7, 8–14, 15–21, 22–28, 29–35. Boundary rates: day 0 = 64.000; day 7 = 62.080; day 14 = 58.976; day 21 = 54.8477; day 28 = 50.4599.

Window integral from a boundary rate R over Δ days inside one week = R × (7/g)(e^{gΔ/7} − 1).

- **+1 (days 1–9, 10-03 … 10-11; 9 days).** Days 1–7 at g₁: 64 × (7/−0.0304592)(0.97 − 1) = 64 × (−229.8244)(−0.03) = 64 × 6.894732 = **441.26**. Days 8–9 at g₂ from 62.080: factor = (−136.4701)(e^{−0.0146552} − 1) = (−136.4701)(−0.0145478) = 1.985357 → 62.080 × 1.985357 = **123.25**. Total **564.51 → 564**.
- **+2 (days 10–16, 10-12 … 10-18).** Rate at day 9 = 62.080 × 0.9854522 = 61.177. Days 10–14 at g₂ (Δ=5): factor = (−136.4701)(e^{−0.0366381} − 1) = (−136.4701)(−0.0359753) = 4.909122 → 61.177 × 4.909122 = 300.33. Days 15–16 at g₃ from 58.976: factor = (−96.4580)(e^{−0.0207345} − 1) = (−96.4580)(−0.0205195) = 1.979267 → 116.73. Total **417.06 → 417**.
- **+3 (days 17–23, 10-19 … 10-25).** Rate at day 16 = 58.976 × 0.9794805 = 57.7656. Days 17–21 at g₃ (Δ=5): factor = (−96.4580)(e^{−0.0518362} − 1) = (−96.4580)(−0.0505159) = 4.872660 → 57.7656 × 4.872660 = 281.47. Days 22–23 at g₄ from 54.8477: factor = (−83.95126)(e^{−0.0238233} − 1) = (−83.95126)(−0.0235418) = 1.976560 → 108.41. Total **389.88 → 390**.
- **+4 (days 24–30, 10-26 … 11-01).** Rate at day 23 = 54.8477 × 0.9764582 = 53.5564. Days 24–28 at g₄ (Δ=5): factor = (−83.95126)(e^{−0.0595583} − 1) = (−83.95126)(−0.0578194) = 4.853993 → 53.5564 × 4.853993 = 259.96. Days 29–30 at g₅ from 50.4599: factor 1.976560 → 99.73. Total **359.69 → 360**.

**Case medians (new): 564 / 417 / 390 / 360.** Total over the 30 days = **1731**.
**Case medians (cumulative):** 8442 + 564 = **9006** → **9423** → **9813** → **10173**.

Weekly-equivalents: +1 = 564 × 7/9 = **438.7**, then 417, 390, 360. Implied step ratios against the last observed week (453): 438.7/453 = 0.968, then 417/438.7 = 0.951, 390/417 = 0.935, 360/390 = 0.923. Geometric mean over the four weeks = (360/453)^(1/4) = e^(−0.229674/4) = **0.944/week**, consistent with the stated 0.942 ratio sequence once the 9-day window effect is removed.

**Scenario bracket over the 30-day horizon:**

| scenario | new cases | cumulative at 11-01 |
|---|---|---|
| momentum sustained at 1.10/week from 65/day | 2408 | 10850 |
| re-acceleration at 1.05/week from 65/day | 2169 | 10611 |
| flat at the complete-week rate 64.71/day | 1941 | 10383 |
| flat at the 14-day rate 59.14/day | 1774 | 10216 |
| decline at 0.95/week from 64/day | 1724 | 10166 |
| **published median path (0.97/0.95/0.93/0.92)** | **1731** | **10173** |
| decline at 0.92/week from 64/day | 1614 | 10056 |
| decline at 0.85/week from 62/day | 1340 | 9782 |

The median sits essentially on the continuous 0.95/week path and between the two flat scenarios — close to the middle of the bracket, which is the intended corrective after two months of alternating over- and under-shoot.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 10-02, weekday-adjusted with the death weekday means from §3 (Sun 39.5, Mon 40.0, Tue 31.75, Wed 30.0, Thu 35.0, Fri 33.5, Sat 37.75; daily mean 35.357):

| k | new deaths | per day | weekday-adjusted |
|---|---|---|---|
| 14 | 4080 − 3676 = 404 | 28.86 | — |
| 7 | 4080 − 3852 = **228** | **32.57** | 32.57 (complete week) |
| 6 | 4080 − 3901 = 179 | 29.83 | 30.17 |
| 5 | 4080 − 3924 = 156 | 31.20 | 32.40 |
| 4 | 4080 − 3954 = 126 | 31.50 | 34.20 |
| 3 | 4080 − 3982 = 98 | 32.67 | 35.18 |
| 2 | 4080 − 4018 = 62 | 31.00 | 32.00 |

Five-window adjusted mean = 163.95/5 = **32.79/day**. **λ_D = 31.8 deaths/day = 222.6/week** — 2.4% below the complete week and 3.0% below the adjusted mean, the same deliberate shade away from an oscillation high as for cases, and still 10% above the 14-day rate. Implied anchor death:case ratio 31.8/64.0 = **0.497**, between the latest week's 0.503 and the 14/21/28-day aggregates (0.488/0.484/0.493).

**Death weekday table:**

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat | total |
|---|---|---|---|---|---|---|---|---|
| wk B (08-30→09-05) | 39 | 57 | 32 | 33 | 23 | 39 | 41 | 264 |
| wk C (09-06→09-12) | 51 | 41 | 43 | 39 | 49 | 39 | 38 | 300 |
| wk D (09-13→09-19) | 35 | 35 | 32 | 28 | 34 | 37 | 23 | 224 |
| wk E (09-20→09-26) | 33 | 27 | 20 | 20 | 34 | 19 | 49 | 202 |
| **wk F (09-27→10-02, 6 d)** | **23** | **30** | **28** | **36** | **24** | **38** | — | **179** |
| mean B–E | 39.50 | 40.00 | 31.75 | 30.00 | 35.00 | 33.50 | 37.75 | 247.50 |
| wk F / mean B–E | 0.582 | 0.750 | 0.882 | 1.200 | 0.686 | 1.134 | — | **0.869** |

(wk D's Wed/Thu now split 28/34 because the 09-16 deaths value, 3605, has returned to the file.) Same two-sided picture as cases: 13% below the four-week baseline, but up on wk E.

**Death growth.**
- **6-week Fri-aligned regression** on (256, 272, 303, 239, 176, 228): ln = 5.545177, 5.605802, 5.713733, 5.476464, 5.170484, 5.429346; Σ = 32.941006, mean **5.490168**. Σ(t−2.5)·dev = −0.1375225 − 0.173451 − 0.1117825 − 0.006852 − 0.479526 − 0.152055 = **−1.061189**; slope = −0.0606394 → **0.9412**/week. Residuals −0.0965895, +0.0246749, +0.1932453, +0.0166157, −0.2287249, +0.0907765; Σr² = **0.108114**; /4 → **sd = 0.16440/week**; slope SE = 0.039301, t₄ = 2.776 → ±0.109100 → ratio CI **[0.8439, 1.0497]**.
- **5-week Fri-aligned regression** (272, 303, 239, 176, 228): Σ(t−2)·dev = −0.896161; /10 → slope −0.0896161 → **0.9143**/week.
- **Fortnight blocks.** 09-04 → 09-18: 3676 − 3134 = 542 → 38.71/day. 09-18 → 10-02: 404 → 28.86/day. Ratio 404/542 = 0.74539 → √ = **0.8634**/week.
- **Three-week blocks.** 08-21 → 09-11: 3437 − 2606 = 831. 09-11 → 10-02: 4080 − 3437 = 643. Ratio 0.77376 → e^(−0.256550/3) = **0.9180**/week.
- **Four-week blocks.** 08-07 → 09-04: 3134 − 1916 = 1218. 09-04 → 10-02: 4080 − 3134 = 946. Ratio 0.77668 → e^(−0.252783/4) = **0.9388**/week.
- **Momentum:** 228/176 = **1.295**; two-week 228/239 = 0.954 → √ = **0.977**/week.

Structural mean = (0.9412 + 0.9143 + 0.8634 + 0.9180 + 0.9388)/5 = 4.5757/5 = **0.9151** — within 0.001 of the case structural mean (0.9141). **Death ratio sequence: 0.97 / 0.95 / 0.94 / 0.93** (geometric mean 0.947), a whisker above the case path at the back end because reported deaths lag reported cases slightly and the unresolved pool is large.

**Crude cumulative CFR:** 3175/6604 = 0.4808 (09-05) · 3475/7200 = 0.4826 (09-12) · 3901/8067 = 0.4836 (09-26) · **4080/8442 = 0.4833 (10-02)** — flat at ~0.48 for eight weeks.

**Same-window death:case ratio (Fri-aligned weeks):** 0.526 (08-28), 0.471, 0.513, 0.477, 0.469, **0.503** (10-02). Six-week mean = 2.959/6 = **0.4932**. Aggregates: 14-day 404/828 = **0.4879**; 21-day 643/1329 = **0.4838**; 28-day 946/1920 = **0.4927**. **Point estimate 0.492, drifting to 0.498 by +4; working band [0.43, 0.57].**

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1 (Fri-aligned): 272/487 = 0.559; 303/577 = 0.525; 239/591 = 0.404; 176/501 = 0.351; 228/375 = **0.608**. Mean of five = **0.4895**; range 0.35–0.61. The lagged ratio is far noisier than the same-window ratio (0.469–0.526), which again says reported deaths in this series behave close to contemporaneously with confirmations rather than with a clean one-week lag. **Use 0.48** for the lagged method and down-weight it.

**Resolved-outcome CFR (computed at 2026-10-02):** 4080/(4080 + 2213) = 4080/6293 = **0.6483**. **Unresolved confirmed pool at 10-02 = 8442 − 4080 − 2213 = 2149 cases**, which at that eventual ratio alone owes **≈ 1393 further deaths**. This is why the near-term death floor is sticky: weekly reported deaths are not bounded above by weekly new cases, and a collapse in deaths is less plausible than a collapse in cases.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, drifting 0.492 → 0.494 → 0.496 → 0.498, applied to the case medians.* 564 × 0.492 = 277.5; 417 × 0.494 = 206.0; 390 × 0.496 = 193.4; 360 × 0.498 = 179.3. Total **856.2**.
- *(B) Direct death-series extrapolation* from λ_D = 31.8/day with ratios 0.97/0.95/0.94/0.93 (g = −0.0304592, −0.0512933, −0.0618754, −0.0725707; week 5 held at 0.93), integrated exactly as in §5.5. Boundary rates: day 0 = 31.800, day 7 = 30.846, day 14 = 29.3037, day 21 = 27.5455, day 28 = 25.6173.
  +1 = 31.8 × 6.894732 + 30.846 × 1.985357 = 219.25 + 61.24 = **280.49**;
  +2 = 30.397 × 4.909122 + 29.3037 × 1.982442 = 149.23 + 58.09 = **207.32**;
  +3 = 28.7903 × 4.891131 + 27.5455 × 1.979267 = 140.82 + 54.52 = **195.34**;
  +4 = 26.9802 × 4.872660 + 25.6173 × 1.979267 = 131.46 + 50.70 = **182.16**. Total **865.3**.
  (Sanity: the +1 figure implies 280 deaths in 9 days; the *observed* last 9 days, 09-24 → 10-02, were 4080 − 3799 = **281**.)
- *(C) Lagged ratio 0.48 on the case path shifted back one week.* +1 ← observed cases in the 9 days ending 10-02 = 8442 − 7946 = 496 → 238.1; +2 ← forecast case days 3–9 = 564.51 − 127.45 = 437.06 → 209.8; +3 ← case days 10–16 = 417.06 → 200.2; +4 ← case days 17–23 = 389.88 → 187.1. Total **835.2**.

The three bracket 835–865. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment here):

+1 = (277.5 + 280.49 + 119.05)/2.5 = **270.8**; +2 = (206.0 + 207.32 + 104.9)/2.5 = **207.3**; +3 = (193.4 + 195.34 + 100.1)/2.5 = **195.5**; +4 = (179.3 + 182.16 + 93.55)/2.5 = **182.0**.

**Death medians (new): 271 / 207 / 196 / 182** (total **856**). **Cumulative:** 4080 → **4351** → **4558** → **4754** → **4936**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **271** | 4351 | 271/564 = 0.481 | 4351/9006 = 0.4831 |
| +2 | **207** | 4558 | 207/417 = 0.496 | 4558/9423 = 0.4837 |
| +3 | **196** | 4754 | 196/390 = 0.503 | 4754/9813 = 0.4845 |
| +4 | **182** | 4936 | 182/360 = 0.506 | 4936/10173 = 0.4852 |

Implied same-window ratios 0.481–0.506 sit inside the six observed Fri-aligned weeks (0.469–0.526) and straddle their mean (0.493). The gentle upward drift rests on the standard behaviour of reported CFR in a declining, well-established outbreak, where ascertainment concentrates on severe presentations and post-mortem-confirmed community deaths while milder detections fall away. Implied cumulative CFR rises only from 0.4833 to 0.4852 over the month and stays far below the 0.6483 resolved-outcome ratio.

Weekly-equivalent new deaths: 271 × 7/9 = 210.8 (against 228 observed), then 207, 196, 182 → step ratios 0.925, 0.982, 0.947, 0.929; geometric mean over the four weeks = (182/228)^(1/4) = e^(−0.225224/4) = **0.945/week**, matching the stated 0.947 path. The slight non-monotonicity in the step ratios is an artefact of converting a 9-day +1 window to a weekly equivalent and of the three-method blend; it is not a modelled feature.

**Floor sanity:** the +1 median needs 271 deaths in 9 days = 30.1/day against 32.57/day over the last complete week and 28.86/day over 14 — i.e. "track the cases down gently". **Capacity sanity:** the whole 30-day median death total (856) is well under the ~1393 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared trend factor plus independent weekly noise**, and read off its marginals. Each path draws a level multiplier and a weekly-ratio multiplier that apply to *all four* windows, plus a week-specific shock. The dominant uncertainties — where λ₀ really is (the anchor week is an oscillation high, and three days of the +1 window have already elapsed unobserved) and how fast the trend actually runs (structural estimates span 0.87 to 0.95/week against momentum of 1.21) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** That is high but not 1: the weekday-level noise in §5.4 is clearly idiosyncratic week to week, and the realised week-to-week log-ratio sd of 0.19 is mostly idiosyncratic.

The practical consequence is stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, so the mapping is monotone and exact). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads s and uniform ρ = 0.85, sd(Σ_h)/Σ s = √(h + h(h−1)ρ)/h = 1.000, 0.9618, 0.9487, 0.9421 for h = 1…4. The per-window one-sd spreads here are close to equal (564 × 0.205 = 115.6; 417 × 0.235 = 98.0; 390 × 0.265 = 103.4; 360 × 0.293 = 105.5), so the equal-spread formula applies well; I publish **shrink factors 1.00 / 0.96 / 0.95 / 0.94**, the ρ = 0.85 values with a small extra widening at +3/+4 because the perfectly-correlated trend component grows as a share of total variance with horizon.

### 7.2 Width calibration

Each `new` increment is lognormal about its median with a two-piece sd: quantile q = median × exp(σ · z_q), σ = σ_L for z < 0 and σ_R for z > 0. Percentile-to-z map: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, and mirrored above.

**Statistical baseline from the Fri-aligned 6-week fits:** prediction sd = s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.15223 (cases) / 0.16440 (deaths), n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (the week ending 2026-09-15) to each horizon's window end: 26/7 = 3.714, 33/7 = 4.714, 40/7 = 5.714, 47/7 = 6.714. √-factors: √(1 + 0.16667 + 0.78823) = 1.3982; √2.43650 = 1.5609; √3.03238 = 1.7414; √3.74256 = 1.9346. That gives **cases 0.2129, 0.2376, 0.2651, 0.2945** and **deaths 0.2299, 0.2566, 0.2863, 0.3181**.

Published sds (set at or just above the statistical values, with a mild right skew σ_R/σ_L ≈ 1.12):

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.205 | 0.230 | 0.215 | 0.241 |
| +2 | 0.235 | 0.263 | 0.245 | 0.274 |
| +3 | 0.265 | 0.296 | 0.275 | 0.307 |
| +4 | 0.293 | 0.328 | 0.303 | 0.339 |

Why these, and why they grow:

1. **Coverage evidence demands widening.** Only one of my eight scored +1 outturns has landed in the central 50% (§3). The median |percentile − 50| across the eight is ≈ 35.5, where a calibrated forecast gives 25; the implied inflation factor is z(0.855)/z(0.75) = 1.0581/0.6745 ≈ **1.57**. I have not applied the full 1.57× — part of that dispersion is systematic trend-chasing that §3's method changes are meant to fix, and the 90% coverage has been 8/8 — but I have applied ~1.20–1.25× relative to last week, landing at or just above the statistical baseline.
2. **The residual sd is itself much larger on the Fri-aligned series** (0.15223 for cases, 0.16440 for deaths) than on last week's Sun–Sat fit (0.11705 / 0.11993), because the Fri-aligned window contains both the 375 trough and the 453 bounce. The raw week-to-week log-ratio sd is **0.1915** (cases, eight ratios).
3. **Trend direction is genuinely two-sided.** The case regression CI is [0.8581, 1.0502] and the death CI [0.8439, 1.0497]; both comfortably contain 1.0. The structural estimates span 0.87–0.95 while momentum is 1.21.
4. **Deaths are wider than cases at every horizon**, a change from last week, justified by the higher residual sd and the much larger scatter in the lagged death:case ratio (0.35–0.61).
5. **The right tail stays modestly fatter.** Upside arguments: the 59-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five events in `outdated_INSP_reports.csv`, most recently 10-05); and the current momentum is upward, so a genuine resurgence would compound across all four windows. Downside argument: a resumption of the mid-September rate (0.81–0.87/week) is entirely live. Hence σ_R/σ_L ≈ 1.12 rather than a larger skew.
6. **Growth with horizon is driven by the k² term.** The 90% width of case `new` runs 420 → 360 → 383 → 395 in absolute counts but 0.74 → 0.86 → 0.98 → 1.10 as a fraction of the median, strictly increasing. The +1 window is 9 days versus 7, so its absolute width is the least comparable; per-day, the case 90% widths are 46.7, 51.4, 54.7, 56.4 — also increasing.

Worked example (+1 cases, median 564, σ_L = 0.205, σ_R = 0.230): lo90 = 564 × e^(−1.6449 × 0.205) = 564 × e^(−0.3372045) = 564 × 0.713762 = 402.6 → **403**; lo50 = 564 × e^(−0.1382725) = 564 × 0.870865 = 491.2 → **491**; hi50 = 564 × e^(+0.1551350) = 564 × 1.167815 = 658.7 → **659**; hi90 = 564 × e^(+0.3783270) = 564 × 1.459840 = 823.4 → **823**. Every other cell in the CSV is the same operation with the horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 403** over 9 days = 44.8/day, weekly-equivalent 313 = 0.69 of the last observed week (453). That is the "the bounce was noise and the 0.81/week September decline resumes hard" corner — implausible as a central case, appropriate as a 5th percentile.
- **+1 cases hi90 = 823** over 9 days = 91.4/day, weekly-equivalent 640 — above the 09-11 peak (591) and back at the 09-12 Sun–Sat level (596). This is the genuine-resurgence / backlog-release / report-revision corner.
- **+4 cases lo90 = 222/week = 31.7/day**, −51% on the anchor rate: a sustained 0.85/week decline for four straight weeks.
- **+4 cases hi90 = 617/week = 88.1/day**, +36% on the anchor rate: the outbreak re-accelerates at ~1.08/week for a month.
- **+1 deaths lo90 = 190** over 9 days = 21.1/day, below every 7-day death rate observed since early August (lowest 25.1/day, the week ending 09-25) though above the lowest single days (+19, +20). A genuine floor, kept non-trivially above zero by the ~1393 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 318/week = 45.4/day**, above any week since mid-August — the "deaths catch up with a resurgent case curve" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 5420 / median cases 10173 = 0.533 and / hi90 cases 11101 = 0.488; lo90 deaths 4662 / lo90 cases 9636 = 0.484. All near the 0.49 incremental ratio and below the 0.648 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 5420 − 4080 = **1340**, against ~1393 owed by the unresolved pool alone plus whatever the new cases contribute — tight but feasible, which is exactly what a 95th percentile should be.

### 7.4 Published widths (for audit)

- cases new — 90%: 420, 360, 383, 395 · 50%: 168, 142, 150, 154
- cases cumulative — 90%: 420, 749, 1105, 1465 · 50%: 168, 298, 437, 577
- deaths new — 90%: 213, 187, 200, 207 · 50%: 85, 74, 78, 81
- deaths cumulative — 90%: 213, 384, 570, 758 · 50%: 85, 152, 225, 299

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms only because the +1 window is 9 days and its median is much larger; per-day and as a fraction of the median they increase monotonically.

---

## 8. Key assumptions and limitations

1. **The central path is a slow, mildly steepening decline: weekly ratios 0.97 / 0.95 / 0.93 / 0.92, geometric mean 0.942/week** — up from last week's 0.890 because the evidence moved. The trailing-7 case total bottomed at 375 (09-25) and has risen on six consecutive days to 453 (10-02); matched 7-day window ratios have climbed monotonically from 0.837 to 1.208; the Fri-aligned weekly totals read 501, 375, 453; deaths did the same (239, 176, 228). Against that, the latest 6-day block is still 13% below the four-week weekday baseline, and the five structural trend estimates average 0.914. The published path splits the difference, leaning on structure.
2. **λ₀ = 64.0 cases/day and λ_D = 31.8 deaths/day at 2026-10-02** — both set ~1–3% *below* the complete-week rates (64.71 and 32.57) and ~8–10% *above* the 14-day rates (59.14 and 28.86). Seven endpoint-exact case windows give 59.14 (14 d), 62.20 (10 d), **64.71** (7 d, complete Sat–Fri), and weekday-adjusted 63.07/64.58/66.64/68.51 (6→3 d). The downward shade is the explicit fix for last week's miss (§3).
3. **The prior median was ~20% too low on both metrics** (best estimates at 10-04: cases ≈ 8568 vs a median of 8486, ~82nd percentile; deaths ≈ 4151 vs 4110, ~82nd percentile), immediately after two consecutive ~25% over-shoots. **What changed:** λ₀ shaded away from the oscillation-extreme latest week; the ratio path pulled toward the five-estimate structural mean and away from momentum; all bands widened ~20–25%; deaths now wider than cases; trend statistics re-based on Fri-aligned weeks so the anchor is an endpoint.
4. **A turning point is recognised in neither direction.** Last week I called the mid-September fall a "regime change"; October says it was, at least partly, the trough of a large oscillation. The forecast now treats the series as **a slow decline with ±19% weekly noise** rather than as a curve with a well-identified break, and no re-acceleration or floor is imposed. This is the single largest judgement in the file: if the six-day rise continues, the published median will again be too low — which is why the right tail runs to 823 cases at +1.
5. **The anchor is fully curated for the first time in five weeks.** `metadata.json` shows all seven GitHub CSVs `downloaded_this_run: true` with `latest_date` 2026-10-02; the 09-27 … 10-01 parser conflicts are all resolved `github_retained`. Last week's five fallback rows (09-22 … 09-26) have been vindicated exactly, as have the earlier 09-11/12 and 09-17/18 cohorts. The 09-16 deaths value (3605) is restored and the "collapse" in isolation occupancy on 09-23/25 is confirmed to have been a parse error (GitHub 893/848/828 retained).
6. **A 4-day reporting lag separates the anchor (10-02) from forecast_date (10-06).** Three days of the 9-day +1 window have already occurred and cannot be observed here. This widens the +1 interval; it does not move the +1 median.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.492→0.498 on the case medians → 856; (B) direct death-series extrapolation at 0.97/0.95/0.94/0.93 from 222.6/week → 865; (C) the 1-week-lagged ratio 0.48 on the case path shifted back a week → 835. Weighted 1/1/0.5 → **271 / 207 / 196 / 182**.
8. **The same-window death:case ratio is stable at ~0.49 and the forecast sits on it (0.481–0.506).** Observed Fri-aligned 0.526, 0.471, 0.513, 0.477, 0.469, **0.503**; aggregates 0.488 (14 d), 0.484 (21 d), 0.493 (28 d). Weekly deaths are not capped by weekly new cases: **2149 confirmed cases were unresolved at 10-02, owing ≈ 1393 further deaths** at the observed 0.6483 resolved-outcome ratio — more than the 856 the whole 30-day median path requires.
9. **No reporting artefact explains the rebound, but it is partly mechanical.** The rise is spread across Mon/Tue/Wed/Thu/Fri (ratios 1.38, 1.13, 1.09, 1.36, 1.54 against the prior week) rather than concentrated in one reporting day; there is no day above +78 anywhere in the last 35; isolation occupancy is flat (857.1 → 822.4 week on week), so confirmations are not being released from a built-up queue. Equally, wk E contained two anomalously weak days (Mon +40 = 0.56× baseline, Fri +43 = 0.59× baseline), so the 1.208 momentum figure overstates the underlying change — which is why the first-step ratio is 0.97 and not 1.05.
10. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08. The forecast attributes the September step down and the October rebound to nothing, and assumes no new step-change inside the window. Where the data were too thin for a defensible statement, I have said so rather than filled the gap: (a) the cause of either turn; (b) whether the October rebound is resurgence, reporting catch-up, or oscillation; (c) anything about suspected cases or the 13,393-case investigation pool after 2026-08-04.
11. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as the median cumulative plus shrunk running sums of the per-window deviations (§7.1), which is why, for example, the +4 cumulative 90% interval (1465 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1558) but far wider than a single window's.
12. **The +1 window is 9 days (2026-10-03 … 2026-10-11), not 7,** because the anchor falls on a Friday. Handled explicitly in every rate integration; the weekly-equivalents of the +1 medians are 564 × 7/9 = 439 cases and 271 × 7/9 = 211 deaths.
13. **Uganda is read but unused.** `numerical_data_uganda_numerical_values.csv` stops at 2026-07-28 with 20 cumulative confirmed cases and 2 deaths — 70 days stale, a different country, and the remit of the spillover forecast.
14. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **9-day** bridging interval at +1 (2026-10-03 … 2026-10-11) and clean **7-day** weeks at +2 (10-12…10-18), +3 (10-19…10-25), +4 (10-26…11-01); `days_from_anchor` = 9 / 16 / 23 / 30 by day-of-year subtraction from doy 275. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 8442 + (403, 434, 456, 475, 491, 507, 521, 535, 550, 564, 581, 598, 616, 636, 659, 684, 716, 757, 823) = (8845, 8876, 8898, 8917, 8933, 8949, 8963, 8977, 8992, 9006, 9023, 9040, 9058, 9078, 9101, 9126, 9158, 9199, 9265) ✔. Deaths: 4080 + (190, 206, 217, 226, 234, 242, 249, 257, 264, 271, 279, 288, 297, 308, 319, 332, 348, 369, 403) = (4270, 4286, 4297, 4306, 4314, 4322, 4329, 4337, 4344, 4351, 4359, 4368, 4377, 4388, 4399, 4412, 4428, 4449, 4483) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 8845 > 8442; the minimum death cumulative is 4270 > 4080. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 8845 → 9140 → 9402 → 9636; cases median 9006 → 9423 → 9813 → 10173; cases hi90 9265 → 9889 → 10507 → 11101; deaths lo90 4270 → 4414 → 4544 → 4662; deaths median 4351 → 4558 → 4754 → 4936; deaths hi90 4483 → 4798 → 5114 → 5420. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 8442 + 564 + 417 + 390 + 360 = **10173** ✔; deaths 4080 + 271 + 207 + 196 + 182 = **4936** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-10-11 / 10-18 / 10-25 / 11-01, all strictly after forecast_date 2026-10-06, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/README_bdbv2026_mobility_data.md`, or the prior forecast files `forecasts/numbers/2026-09-29.csv` / `reasoning/2026-09-29_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- No existing dated file was overwritten or modified; both outputs are new files dated 2026-10-06. ✔
