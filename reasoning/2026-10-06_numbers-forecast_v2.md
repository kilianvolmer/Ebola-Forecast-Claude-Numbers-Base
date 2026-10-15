# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-10-06 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-10-06T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-10-06.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo, no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-09-29.csv` + `reasoning/2026-09-29_numbers-forecast.md` — scored in §3, not copied.

**Headline: the "deepening decline" I called last week did not hold. It was a two-week dip, and the series has rebounded.** The file now runs unbroken to **2026-10-02**, and — unlike the last three runs — the whole tail is **curated GitHub data**, not parser fallbacks. The trailing-7-day confirmed-case total bottomed at **375** on 09-25 and has climbed every day since to **453** on 10-02 (+21% in a week). Deaths did the same: 176 → **228**. Complete Sat–Fri weekly case totals now read **549 · 615 · 487 · 577 · 591 · 501 · 375 · 453** — a noisy, slowly-declining plateau rather than a collapsing curve. My 2026-09-29 median was **~17% too low** on cases (~82nd percentile) and ~14% too low on deaths (~78th), the exact mirror of the two preceding rounds, which were 25–27% too *high*. That is whipsaw: I have been chasing the newest week. **The correction this round is to stop chasing.** The weekly ratio path is moved back up from last week's 0.890/week to **0.93 / 0.94 / 0.95 / 0.96 (geometric mean 0.945/week)**, close to the 6-week log-linear fit (0.9493) and the 8-week realised trend (0.973); λ₀ is set by shrinking the last complete week toward the 14-day rate rather than taking either alone; and the **intervals are materially widened**, because the calibration record now shows 6 of 8 outturns falling outside my own central 50% band while none has left the 90% band.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-10-02** (134 data rows); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. All seven curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` were **`downloaded_this_run: true`, `used_local_cache: false`** this run, with `latest_date` **2026-10-02**: cases **8442**, deaths **4080**, recovered **2213**, isolation **846**. Suspected cases / under-investigation still stop at **2026-08-04** (270; 13393); suspected deaths at 2026-07-11 (91). The `insp_fallback` entry (2026-10-01, SitRep N°141) carries an **empty `values` block** and was superseded by curated data. `github_parser_conflicts` now has entries for every day 09-23 → 10-01, **all resolved `github_retained`** |
| `data/processed/outdated_INSP_reports.csv` | New row: on **2026-10-05**, SitRep N°140 for 2026-10-01 was superseded by **N°141**. Continuing direct evidence that INSP republishes reports; no numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Read in full again. Contains **no case or death counts and no intervention data**. Every layer is static or ends before/early in the outbreak (OSRM static 2026-03; cross-border static; IDP ends 2025-12-22; Flowminder April 2026 OD snapshot; short-trip cohorts end 2026-06-08). Nothing here can inform the October trend, so no mobility figure enters the forecast |
| `forecasts/numbers/2026-09-29.csv`, `reasoning/2026-09-29_numbers-forecast.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. Sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### Data-quality notes taken from the files themselves

1. **The data quality improved sharply this week.** Last week's anchor rested on five consecutive SitRep-parser fallback rows. This week the curated GitHub series itself reaches **2026-10-02**, and the metadata shows GitHub preferred over the parser on every contested day. The parser's values for 09-27 … 10-01 were nonsense in the deaths column (49, 55, 53, 76) — note that those four numbers are *exactly* the curated **case** increments for those days, i.e. the parser was reading the wrong grid cell. Curated values were retained throughout.
2. **Last week's two flagged suspicions are now resolved, both in my favour.** (a) The `recovered` fields of 70/56/43 on 09-23/24/25 were indeed mis-parses — curated values are **1966 / 2001 / 2033**. (b) The isolation collapse to 453/446/474 was also a mis-parse — curated values are **893 / 848 / 828**. I was right to disregard them and right to keep the cases/deaths fields of those rows, which the curated series has now confirmed unchanged.
3. **The value that vanished last week has returned.** `national_cumulative_confirmed_deaths` at 2026-09-16 is **3605** again (it was blank in the previous run's file). All death weekday statistics below therefore use observed values, with no 2-day splitting.
4. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single day in the last 35 is **+78** (09-26); the rebound from 375 to 453 is spread across *all seven* days of the week, not concentrated in one. The 08-05 row (cases "1", deaths "850") remains a mis-parsed grid and is excluded from every rate window; 08-06 stays in the cumulative series but is never used as a rate endpoint.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So Sept d → doy 273 − 30 + d = 243 + d; Oct d → 273 + d; Nov d → 304 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-02 → doy 275; 275 − 209 = 66; 66 mod 7 = 3 → Tue + 3 = **Friday** (anchor).
- 2026-10-06 → doy 279; 70 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-10-11 → doy 284; 75 mod 7 = 5 → Tue + 5 = **Sunday** ✔
- 2026-10-18 → doy 291; 82 mod 7 = 5 → **Sunday** ✔
- 2026-10-25 → doy 298; 89 mod 7 = 5 → **Sunday** ✔
- 2026-11-01 → doy 305; 96 mod 7 = 5 → **Sunday** ✔
- 2026-10-04 (doy 277; 68 mod 7 = 5) is a Sunday but is **before** forecast_date, so it drops out of the horizon set; it was last week's +1 and is scored in §3.

The four Sundays strictly after forecast_date are therefore **2026-10-11, 10-18, 10-25, 11-01** — matching the runtime contract.

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-02** (Fri) | **8442** | **4080** | `DRC_numerical_data_daily.csv` last row; independently confirmed by `DRC_numerical_data_daily_metadata.json`, where both curated GitHub CSVs carry `latest_date: 2026-10-02`, `latest_value` 8442 / 4080, `downloaded_this_run: true` |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both.

**`days_from_anchor`** (doy subtraction from 275): 284 − 275 = **9**; 291 − 275 = **16**; 298 − 275 = **23**; 305 − 275 = **30**.

So the **+1 window is 9 days** (2026-10-03 … 2026-10-11 inclusive) — two days longer than a week, because the anchor is a Friday and the first horizon is a Sunday. +2/+3/+4 are clean 7-day weeks. This is handled explicitly in every rate integration below, and it means the +1 `new` figures are **not** directly comparable with +2…+4 (weekly-equivalent = ×7/9).

---

## 3. Scoring the 2026-09-29 forecast — the median was ~17% too **low** on cases, after two weeks of being ~25% too **high**

The prior +1 horizon was **2026-10-04**, two days past the end of the current file. Six of its eight days are observed:

- **Observed 09-27 … 10-02 (6 of 8 days):** cases 8442 − 8067 = **375**; deaths 4080 − 3901 = **179**. Pro-rata, the prior 8-day median of 419 cases implies 314 over six days; the outturn was 375, i.e. **19% above** the pro-rata median already.
- **Estimated 10-03 (Sat) and 10-04 (Sun).** Current level ≈ 62.8 cases/day (§5.3). Weekday factors from the three complete Sun–Sat weeks 09-06 → 09-26 (§5.4): Sat **1.0669**, Sun **0.9617** of the overall daily mean. So Sat ≈ 62.8 × 1.0669 = **67**, Sun ≈ 62.8 × 0.9617 = **60**. Cases at 10-04 ≈ 8442 + 127 = **8569**, i.e. 8-day `new` ≈ **502**.
- **Deaths.** Level ≈ 31.3/day. Death weekday factors: Sat 36.67/34.57 = **1.061**, Sun 39.67/34.57 = **1.147** — but the Sunday factor is inflated by the single 51 on 09-06 and the last four Sundays ran 51, 35, 33, 23, so I take Sat ≈ **32** and Sun ≈ **31** rather than the raw factor. Deaths at 10-04 ≈ 4080 + 63 = **4143**, 8-day `new` ≈ **242**.

| Prior +1 target (2026-10-04) | lo90 | lo50 | median | hi50 | hi90 | best estimate | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new (8 d) | 317 | 374 | **419** | 478 | 577 | **≈ 502** | ~**82nd** |
| DRC deaths new (8 d) | 158 | 186 | **209** | 238 | 288 | **≈ 242** | ~**78th** |
| DRC cases cumulative | 8384 | 8441 | **8486** | 8545 | 8644 | **≈ 8569** | ~**82nd** |
| DRC deaths cumulative | 4059 | 4087 | **4110** | 4139 | 4189 | **≈ 4143** | ~**78th** |

Percentile arithmetic: cases 502 lies between hi60 = 494 (80th) and hi70 = 513 (85th); (502 − 494)/(513 − 494) = 0.42 → 80 + 0.42 × 5 ≈ **82nd**. Deaths 242 lies between hi50 = 238 (75th) and hi60 = 246 (80th); (242 − 238)/8 = 0.50 → **77.5th**. The 90% band contained both — **nine weeks running**.

**Diagnosis — whipsaw, not bias.** Case percentile history: ~87th (08-11), ~20th (08-18), ~12th (08-25), ~84th (09-01), ~61st (09-08), ~6th (09-15), ~11th (09-22), **~82nd (09-29)**. Two separate problems are visible:

1. **The median chases the newest week.** Last week I read two low weeks (472, 395 Sun–Sat) as a "regime change", set λ₀ at the complete-week rate of 56.4/day and cut the weekly ratio to 0.890. Both moves were wrong in the same direction: the realised rate over the following week was **64.7/day** and the realised week-on-week ratio was **1.208** (Sat–Fri alignment). The week-to-week log innovations in this series have **lag-1 autocorrelation of −0.37** (§5.2), i.e. a low week is *more* likely than not to be followed by a high one. Extrapolating the newest week is therefore the worst thing to do.
2. **The inner intervals are too narrow.** Of eight scored forecasts, **six** fell outside my own central 50% band (expected: four) and **none** outside the 90% band (expected: ~0.8). The distribution shape is too peaked: the 90% width is about right, the 25–75 width is not.

**What I changed as a result.**

1. **λ₀ is a blend, not the latest week.** λ₀ = 0.7 × (last complete 7-day rate) + 0.3 × (14-day rate) = 0.7 × 64.71 + 0.3 × 59.14 = **63.0 cases/day**, instead of taking either endpoint (§5.3). Same construction for deaths.
2. **The weekly ratio path goes back up, to the structural centre.** 0.93 / 0.94 / 0.95 / 0.96, geometric mean **0.945/week**, against last week's 0.890 and the week before's 0.969. This sits essentially on the 6-week log-linear fit (0.9493) and the 3-week fit (0.9509), above the four-estimate structural mean (0.9251) and well below the current momentum reading (0.97–1.09).
3. **The inner quantiles are widened relative to a plain lognormal.** Quantiles are built as median × exp(±φ(|z|)·σ·|z|) with φ running from **1.20** at the 45th/55th percentile down to **1.00** at the 5th/95th (§7.2). This fattens the shoulders (the 50% interval is ~13% wider than a lognormal with the same 90% interval) without inflating the extremes, which is exactly what the calibration record asks for.
4. **The base σ is also raised**, because the 6-week regression residual sd rose from 0.1170 to **0.1522**/week for cases and to **0.1644** for deaths, and because the empirical one-week log-innovation sd is **0.199** (cases) / **0.221** (deaths).
5. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics use gap-immune cumulative differences; the between-horizon shrink construction (ρ ≈ 0.85) is retained.

---

## 4. The data window used

**Daily flow, 09-19 → 10-02** (all curated GitHub values):

| date | wkday | cases | Δ | deaths | Δ |
|---|---|---|---|---|---|
| 09-19 | Sat | 7672 | +58 | 3699 | +23 |
| 09-20 | Sun | 7733 | +61 | 3732 | +33 |
| 09-21 | Mon | 7773 | +40 | 3759 | +27 |
| 09-22 | Tue | 7820 | +47 | 3779 | +20 |
| 09-23 | Wed | 7890 | +70 | 3799 | +20 |
| 09-24 | Thu | 7946 | +56 | 3833 | +34 |
| 09-25 | Fri | 7989 | **+43** | 3852 | **+19** |
| 09-26 | Sat | 8067 | +78 | 3901 | +49 |
| 09-27 | Sun | 8116 | +49 | 3924 | +23 |
| 09-28 | Mon | 8171 | +55 | 3954 | +30 |
| 09-29 | Tue | 8224 | +53 | 3982 | +28 |
| 09-30 | Wed | 8300 | +76 | 4018 | +36 |
| 10-01 | Thu | 8376 | +76 | 4042 | +24 |
| **10-02** | **Fri** | **8442** | **+66** | **4080** | **+38** |

Increment checks: cases 49+55+53+76+76+66 = **375** = 8442 − 8067 ✔; deaths 23+30+28+36+24+38 = **179** = 4080 − 3901 ✔.

**Trailing-7-day case totals, V(d) − V(d−7)** (gap-immune, no interpolation):

| ending | 09-25 | 09-26 | 09-27 | 09-28 | 09-29 | 09-30 | 10-01 | 10-02 |
|---|---|---|---|---|---|---|---|---|
| cases | **375** | 395 | 383 | 398 | 404 | 410 | 430 | **453** |
| deaths | **176** | 202 | 192 | 195 | 203 | 219 | 209 | **228** |

The case series bottomed at 375 on 09-25 and has risen on six of the seven days since, ending 21% above the trough. This is the single most important fact in this round, and it is the direct refutation of last week's reading.

**Complete Sat–Fri weekly totals** (all from cumulative differences at Friday endpoints; these are the freshest *complete* weeks available, ending exactly at the anchor):

| week (Sat–Fri) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-08 → 08-14 | 549 | — | 312 | — | 0.568 |
| 08-15 → 08-21 | 615 | 1.120 | 334 | 1.071 | 0.543 |
| 08-22 → 08-28 | 487 | 0.792 | 256 | 0.766 | 0.526 |
| 08-29 → 09-04 | 577 | 1.185 | 272 | 1.063 | 0.471 |
| 09-05 → 09-11 | 591 | 1.024 | 303 | 1.114 | 0.513 |
| 09-12 → 09-18 | 501 | 0.848 | 239 | 0.789 | 0.477 |
| 09-19 → 09-25 | **375** | **0.749** | **176** | **0.736** | 0.469 |
| **09-26 → 10-02** | **453** | **1.208** | **228** | **1.295** | **0.503** |

Over the eight weeks the net is 549 → 453, i.e. **(453/549)^(1/7) = 0.973/week**. The week-to-week ratios oscillate between 0.75 and 1.21 around that slow drift. **This is a noisy plateau in gentle decline, not a collapsing epidemic curve.**

For reference, the Sun–Sat alignment used in previous rounds gives 569, 527, 563, 596, 472, **395**, and a partial 09-27 → 10-03 week of 375 in six days (≈ 442 with the Saturday imputed at 74.33 × 0.9073 = 67). The two alignments agree on the dip-then-rebound shape.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

7-day windows against the identically-aligned window one week earlier (gap-immune):

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 09-26 | 8067 − 7672 = 395 | 7672 − 7200 = 472 | 0.8369 |
| 09-27 | 8116 − 7733 = 383 | 7733 − 7258 = 475 | 0.8063 |
| 09-28 | 8171 − 7773 = 398 | 7773 − 7345 = 428 | 0.9299 |
| 09-29 | 8224 − 7820 = 404 | 7820 − 7404 = 416 | 0.9712 |
| 09-30 | 8300 − 7890 = 410 | 7890 − 7475 = 415 | 0.9880 |
| 10-01 | 8376 − 7946 = 430 | 7946 − 7541 = 405 | 1.0617 |
| 10-02 | 8442 − 7989 = 453 | 7989 − 7614 = 375 | **1.2080** |

Mean of all seven = 6.8020/7 = **0.9717**; mean of the freshest three = 3.2577/3 = **1.0859**. A week ago this table read 0.728–0.837 with a mean of 0.778. **I do not use the momentum reading as the central call** — doing exactly that in reverse is what produced the last three misses. It enters only as the upper reference point.

### 5.2 Longer windows, regressions, and the noise structure

- **Fortnight blocks (gap-immune).** 09-04 → 09-18 (14 d): 7614 − 6522 = 1092 → 78.00/day. 09-18 → 10-02 (14 d): 8442 − 7614 = 828 → 59.14/day. Ratio 828/1092 = 0.75824 over 2 weeks → per week **√0.75824 = 0.8708**.
- **Three-week blocks.** 08-21 → 09-11 (21 d): 7113 − 5458 = 1655. 09-11 → 10-02 (21 d): 8442 − 7113 = 1329. Ratio 1329/1655 = 0.80302 → e^(ln 0.80302 / 3) = e^(−0.219385/3) = e^(−0.0731283) = **0.9295**/week.
- **Four-week rate.** 09-04 → 10-02 (28 d): 1920 → **68.57/day**; first fortnight 78.00/day, second 59.14/day.
- **6-week log-linear regression** on the Sat–Fri weekly totals (487, 577, 591, 501, 375, 453), t = 0…5. ln = 6.188266, 6.357844, 6.381816, 6.216606, 5.926926, 6.115893; Σ = 37.187351, mean = **6.197892**; Σ(t−2.5)² = 17.5. Σ(t−2.5)·dev = 0.024065 − 0.239928 − 0.091962 + 0.009357 − 0.406449 − 0.204998 = **−0.909915**; slope = −0.909915/17.5 = **−0.0519951** → weekly ratio e^(−0.0519951) = **0.9493**.
- **Regression residual sd.** Residuals −0.139614, +0.081959, +0.157926, +0.044712, −0.192973, +0.047989 (sum ≈ 0 ✔); Σr² = **0.092690**; /4 = 0.0231725 → **sd = 0.15222/week** (up from 0.11705 last run and 0.10162 the run before). Slope SE = 0.15222/√17.5 = 0.036382; t₄ = 2.776 → ±0.100997 → slope CI [−0.152992, +0.049002] → **weekly-ratio 95% CI [0.8583, 1.0502]**, comfortably containing 1.0.
- **3-week regression** (501, 375, 453): ln 6.216606, 5.926926, 6.115893; mean 6.086475; Σ(t−1)·dev = −0.130131 + 0.029418 = −0.100713 (Σ(t−1)² = 2) → slope **−0.0503565** → **0.9509**/week.
- **8-week endpoint trend.** (453/549)^(1/7) = e^(−0.192222/7) = **0.9729**/week.

**Noise structure (new this run, and decisive).** The seven week-to-week log changes of the Sat–Fri case series are +0.1135, −0.2334, +0.1696, +0.0240, −0.1652, −0.2899, +0.1889. Mean = −0.027492 (= the 0.973/week trend ✔). Deviations from that mean give Σd² = 0.238451, /6 → **innovation sd = 0.1994 per week**. Lag-1 autocovariance = −0.0880/6 = −0.01467, so **r₁ = −0.01467/0.039742 = −0.369**. Two consequences, both used below: (i) the level estimate must *shrink* the newest week toward a longer average, not extrapolate it; (ii) multi-week-ahead uncertainty grows **slower** than a random walk, because the innovations partly cancel.

**Synthesis.** Four structurally distinct estimates: 6-week fit **0.9493**, 3-week fit **0.9509**, fortnight blocks **0.8708**, 3-week blocks **0.9295**. Simple mean = 3.7005/4 = **0.9251**. Momentum (matched windows) = **0.972–1.086**. Realised over the last two weeks (Sat–Fri) = 0.749 then 1.208, geometric mean **√(453/501) = 0.9509**. 8-week trend **0.9729**.

**Central call: weekly ratios 0.93 / 0.94 / 0.95 / 0.96**, geometric mean = (0.93 × 0.94 × 0.95 × 0.96)^(1/4) = 0.797270^(1/4) = e^(−0.226486/4) = e^(−0.0566215) = **0.945/week**. Three judgement calls, each named:

1. **The central ratio sits at the regression fits (0.949/0.951), between the structural mean (0.925) and the 8-week trend (0.973) — and deliberately *not* at the momentum reading (0.97–1.09) nor at last week's 0.890.** This is the anti-whipsaw move. With r₁ = −0.37 on weekly innovations, the single most recent ratio (1.208) carries almost no forward information; the regression over six weeks does.
2. **The path flattens slightly (0.93 → 0.96) rather than holding one constant ratio.** Rationale: (a) declines in reported Ebola counts generally decelerate into a long tail as residual chains in peripheral zones persist after the main hotspot is controlled; (b) the 8-week trend (0.973) is *milder* than the 6-week fit (0.949), i.e. the longer the window, the shallower the slope, which is the signature of a curve flattening; (c) `national_suspected_cases_in_isolation` is declining only gently (§5.4). The effect is small — the +4 weekly total moves from 344 (flat 0.945) to 355.
3. **No turning point is imposed in either direction.** I do not assume re-acceleration, a floor, a plateau, or an end date. The decline is carried at the rate six weeks of data support, with the uncertainty that six noisy weeks warrant.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak. I therefore cannot attribute the gentle decline to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing.

### 5.3 Level at the anchor (2026-10-02)

Endpoint-exact windows, all ending at the anchor (V(10-02) − V(10-02 − k)):

| k (days) | window | new cases | per day | weekday-composition-adjusted |
|---|---|---|---|---|
| 28 | 09-04 → 10-02 | 1920 | 68.57 | — |
| 21 | 09-11 → 10-02 | 1329 | 63.29 | — |
| 14 | 09-18 → 10-02 | 828 | 59.14 | — |
| **7** | **09-25 → 10-02** | **453** | **64.71** | 64.71 (complete Sat–Fri week, no bias) |
| 6 | 09-26 → 10-02 | 375 | 62.50 | 63.21 |
| 5 | 09-27 → 10-02 | 326 | 65.20 | 65.58 |
| 4 | 09-28 → 10-02 | 271 | 67.75 | 67.35 |
| 3 | 09-29 → 10-02 | 218 | 72.67 | 70.21 |
| 2 | 09-30 → 10-02 | 142 | 71.00 | 72.57 |

(Adjustment = raw × 69.67 / mean of the constituent weekdays' three-week means, where the weekday means over the three complete Sun–Sat weeks 09-06 → 09-26 are Sun 67.00, Mon 66.00, Tue 64.00, Wed 80.00, Thu 67.33, Fri 69.00, Sat 74.33, overall daily mean 487.67/7 = **69.67**.)

Mean of the five short windows (k = 2…6) = 339.12/5 = **67.82/day** raw, 338.92/5 = **67.78/day** weekday-adjusted — i.e. the rate is **rising** within the week, the opposite of last week's reading.

**λ₀ = 63.0 cases/day = 441/week at 2026-10-02.** Construction: 0.7 × 64.71 (complete Sat–Fri week) + 0.3 × 59.14 (14-day) = 45.30 + 17.74 = **63.04**. Cross-checks: the 8-day window 09-25 → 10-02 gives 496/8 = 62.00/day and the 10-day window gives 622/10 = 62.20/day, both within 1.6% of 63.0. I deliberately did **not** take the weekday-adjusted short-window mean (67.8), which would be chasing the newest three days, nor the 14-day rate alone (59.1), which is dragged down by the 375 dip week. Last week's λ₀ was set at the complete week and was 13% too low; the fix is the blend, not a jump to the other extreme.

### 5.4 Corroborating indicators

**Day-of-week structure (reporting-artefact check).** Δcases by weekday, four most recent Sun-anchored weeks (the last is partial, Sun–Fri only):

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat | total |
|---|---|---|---|---|---|---|---|---|
| wk C (09-06→09-12) | 82 | 71 | 86 | 99 | 80 | 91 | 87 | 596 |
| wk D (09-13→09-19) | 58 | 87 | 59 | 71 | 66 | 73 | 58 | 472 |
| wk E (09-20→09-26) | 61 | 40 | 47 | 70 | 56 | 43 | 78 | 395 |
| **wk F (09-27→10-02, 6 d)** | **49** | **55** | **53** | **76** | **76** | **66** | — | **375** |
| mean wk C–E | 67.00 | 66.00 | 64.00 | 80.00 | 67.33 | 69.00 | 74.33 | 487.67 |
| **wk F / mean C–E** | 0.731 | 0.833 | 0.828 | 0.950 | 1.129 | 0.957 | — | **0.907** |

Over its six observed days wk F runs at **375/413.33 = 0.907** of the C–E baseline, against wk E's 0.732 over the full week. Two of the six days are *above* their three-week mean. There is no single outsized day (max +78 in 35 days), so no backlog-dump signature, and no level shift in the weekday pattern, so no testing-step signature. The rebound is broad-based and therefore most plausibly real.

**`national_suspected_cases_in_isolation` — now trustworthy again, and declining gently.** Weekly means from curated values: 09-12 … 09-18 = (923+905+938+930+905+930+909)/7 = 6440/7 = **920.0**; 09-19 … 09-25 = (886+821+839+885+893+848+828)/7 = 6000/7 = **857.1**; 09-26 … 10-02 = (773+817+759+851+842+869+846)/7 = 5757/7 = **822.4**. A 10.6% fall over a fortnight — gentler than the case fall, and with no sign of the near-halving that the mis-parsed rows suggested last week. This supports a slow decline rather than a steep one, which is one reason the ratio path flattens toward 0.96.

**`national_cumulative_recovered_cases`** (now curated through the anchor): 1864 (09-18) → 2033 (09-25) → 2213 (10-02). Weekly: 169 then **180** → 24.1 then 25.7/day. Recoveries lag confirmation by roughly 2–3 weeks, so this reflects mid-September incidence; it is not evidence about late-October incidence, and no forecast quantity is derived from it except the resolved-outcome ratio in §6.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **59 days stale**. An unresolved investigation pool of that size against 8442 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision risk.** `outdated_INSP_reports.csv` records that SitRep N°140 for 2026-10-01 was replaced by N°141 on 2026-10-05 — the second such republication in two weeks. Anchored values can move. This is a width argument, not a level argument.

### 5.5 Central path — piecewise-exponential integration

λ₀ = **63.0 cases/day** at 10-02. Weekly ratios **0.93 / 0.94 / 0.95 / 0.96** applied to days 1–7, 8–14, 15–21, 22–30 respectively (the last ratio carried through days 29–30). g_k = ln r_k = **−0.0725707, −0.0618754, −0.0512933, −0.0408220**.

Window integral over Δ days from a boundary rate R: `R × (7/g)(e^{gΔ/7} − 1)`.

Boundary rates: R(0) = 63.000; R(7) = 63.000 × 0.93 = 58.590; R(14) = 58.590 × 0.94 = 55.0746; R(21) = 55.0746 × 0.95 = 52.3209; R(28) = 52.3209 × 0.96 = 50.2281.

- **Days 1–7** (g₁): 63.000 × (7/−0.0725707)(0.93 − 1) = 63.000 × (−96.4573)(−0.07) = 63.000 × 6.75201 = **425.38**.
- **Days 8–9** (g₂, Δ=2): e^(2g₂/7) = e^(−0.0176787) = 0.9824776; 58.590 × (−113.1322)(−0.0175224) = 58.590 × 1.982316 = **116.13**.
- **+1 (days 1–9, 10-03 … 10-11; 9 days) = 425.38 + 116.13 = 541.51 → 542.**
- **Days 10–14** (g₂, Δ=5 from R(9) = 58.590 × 0.9824776 = 57.5636): e^(5g₂/7) = e^(−0.0441967) = 0.9567656; 57.5636 × (−113.1322)(−0.0432344) = 57.5636 × 4.891168 = **281.56**.
- **Days 15–16** (g₃, Δ=2 from R(14) = 55.0746): e^(2g₃/7) = e^(−0.0146552) = 0.9854522; 55.0746 × (−136.4697)(−0.0145478) = 55.0746 × 1.985129 = **109.33**.
- **+2 (days 10–16, 10-12 … 10-18) = 281.56 + 109.33 = 390.89 → 391.**
- **Days 17–21** (g₃, Δ=5 from R(16) = 55.0746 × 0.9854522 = 54.2735): e^(5g₃/7) = e^(−0.0366381) = 0.9640247; 54.2735 × 4.909540 = **266.46**.
- **Days 22–23** (g₄, Δ=2 from R(21) = 52.3209): e^(2g₄/7) = e^(−0.0116634) = 0.9884046; 52.3209 × 1.988302 = **104.03**.
- **+3 (days 17–23, 10-19 … 10-25) = 266.46 + 104.03 = 370.49 → 370.**
- **Days 24–28** (g₄, Δ=5 from R(23) = 52.3209 × 0.9884046 = 51.7142): e^(5g₄/7) = e^(−0.0291586) = 0.9712623; 51.7142 × 4.927414 = **254.82**.
- **Days 29–30** (g₄, Δ=2 from R(28) = 50.2281): 50.2281 × 1.988302 = **99.86**.
- **+4 (days 24–30, 10-26 … 11-01) = 254.82 + 99.86 = 354.68 → 355.**

**Case medians (new): 542 / 391 / 370 / 355.** Total over the 30 days = **1658** (mean 55.3/day, against 63.0 at the anchor and 49.4 implied at day 30 — consistent ✔).
**Case medians (cumulative):** 8442 + 542 = **8984** → **9375** → **9745** → **10100**.

Weekly-equivalents: +1 = 542 × 7/9 = **421.6**, then 391, 370, 355. Implied step ratios 391/421.6 = 0.927, 370/391 = 0.946, 355/370 = 0.959; and 421.6/453 = 0.931 against the last observed week (the +1 window's mid-point is only 5 days past the anchor, so this is the expected mid-window factor of a 0.93/week decline, e^(−0.0726 × 5/7) = 0.949, pulled down slightly by the two extra days). Geometric mean over the four weeks = (355/453)^(1/4) = e^(−0.243745/4) = **0.941/week**, consistent with the stated 0.945 ratio sequence once window-length effects are removed.

**Scenario bracket over the 30-day horizon** (integrals from λ₀ = 63.0/day unless stated):

| scenario | new cases | cumulative at 11-01 |
|---|---|---|
| re-acceleration at 1.03/week from 65/day | 2114 | 10556 |
| flat at the complete-week rate 64.71/day | 1941 | 10383 |
| flat at λ₀ = 63.0/day | 1890 | 10332 |
| decline at the 8-week trend 0.973/week | 1800 | 10242 |
| **decline at 0.945/week (≈ this forecast)** | **1667** | **10109** |
| **published median path** | **1658** | **10100** |
| decline at the structural mean 0.925/week | 1580 | 10022 |
| last week's published path (0.890/week from 57/day) | ≈ 1320 | ≈ 9762 |

The median sits just below the 0.945/week continuous path (the small difference is the day-29/30 tail) and comfortably inside the bracket. Last week's path now sits near this round's 10th percentile.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 10-02:

| k | new deaths | per day |
|---|---|---|
| 28 | 4080 − 3134 = 946 | 33.79 |
| 21 | 4080 − 3437 = 643 | 30.62 |
| 14 | 4080 − 3676 = 404 | 28.86 |
| **7** | **4080 − 3852 = 228** | **32.57** (complete Sat–Fri week) |
| 6 | 4080 − 3901 = 179 | 29.83 |
| 5 | 4080 − 3924 = 156 | 31.20 |
| 4 | 4080 − 3954 = 126 | 31.50 |
| 3 | 4080 − 3982 = 98 | 32.67 |
| 2 | 4080 − 4018 = 62 | 31.00 |

Short-window (k = 2…6) mean = 156.20/5 = **31.24/day**. **λ_D = 31.4 deaths/day = 219.8/week**, by the same blend as cases: 0.7 × 32.57 + 0.3 × 28.86 = 22.80 + 8.66 = **31.46**. The short-window mean (31.24) independently corroborates it.

**Death weekday table** (Δdeaths; the 09-16 value 3605 is restored this run, so no splitting is needed):

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat | total |
|---|---|---|---|---|---|---|---|---|
| wk C (09-06→09-12) | 51 | 41 | 43 | 39 | 49 | 39 | 38 | 300 |
| wk D (09-13→09-19) | 35 | 35 | 32 | 28 | 34 | 37 | 23 | 224 |
| wk E (09-20→09-26) | 33 | 27 | 20 | 20 | 34 | 19 | 49 | 202 |
| **wk F (6 d)** | **23** | **30** | **28** | **36** | **24** | **38** | — | **179** |
| mean C–E | 39.67 | 34.33 | 31.67 | 29.00 | 39.00 | 31.67 | 36.67 | 242.00 |
| wk F / mean | 0.580 | 0.874 | 0.884 | 1.241 | 0.615 | 1.200 | — | **0.872** |

Overall daily mean across C–E = 242.00/7 = **34.57**. Three of the six observed wk F days are at or above their baseline. No weekday artefact.

**Death growth.**
- **6-week log-linear regression** on the Sat–Fri totals (256, 272, 303, 239, 176, 228): ln = 5.545177, 5.605802, 5.713732, 5.476464, 5.170484, 5.429345; Σ = 32.941004, mean **5.490167**. Σ(t−2.5)·dev = −0.137525 − 0.173453 − 0.111783 − 0.006852 − 0.479525 − 0.152055 = **−1.061193**; slope = −0.0606396 → **0.9412**/week. Residuals −0.096589, +0.024676, +0.193245, +0.016617, −0.228724, +0.090777; Σr² = **0.108113**; /4 → **sd = 0.16440/week**; slope SE = 0.039300, t₄ = 2.776 → ±0.109107 → ratio CI **[0.8438, 1.0497]**.
- **3-week regression** (239, 176, 228): slope = −0.047119/2 = −0.0235595 → **0.9767**/week.
- **Fortnight blocks.** 09-04 → 09-18: 3676 − 3134 = 542 → 38.71/day. 09-18 → 10-02: 404 → 28.86/day. Ratio 404/542 = 0.745387 → √ = **0.8634**/week.
- **Three-week blocks.** 08-21 → 09-11: 3437 − 2606 = 831. 09-11 → 10-02: 643. Ratio 0.773767 → e^(−0.256452/3) = **0.9181**/week.
- **Matched 7-day death windows:** 09-26 202/224 = 0.9018; 09-27 192/222 = 0.8649; 09-28 195/214 = 0.9112; 09-29 203/202 = 1.0050; 09-30 219/194 = 1.1289; 10-01 209/194 = 1.0773; 10-02 228/176 = 1.2955. Mean **1.0264**; freshest three **1.1672**.
- **Innovation sd.** The seven weekly log changes are +0.0681, −0.2659, +0.0606, +0.1079, −0.2372, −0.3058, +0.2589; mean −0.044767; Σd² = 0.293418, /6 → **sd = 0.2211/week** (vs 0.1994 for cases; ratio 1.11).

Structural mean = (0.9412 + 0.9767 + 0.8634 + 0.9181)/4 = 3.6994/4 = **0.9249** — within 0.0002 of the case structural mean (0.9251). I therefore use the **same ratio sequence 0.93 / 0.94 / 0.95 / 0.96** for deaths.

**Crude cumulative CFR:** 3475/7200 = 0.4826 (09-12) · 3676/7614 = 0.4828 (09-18) · 3901/8067 = 0.4836 (09-26) · **4080/8442 = 0.4833 (10-02)** — flat at ~0.483 for eight weeks.

**Same-window death:case ratio (Sat–Fri weeks):** 0.526 (08-28), 0.471, 0.513, 0.477, 0.469, **0.503** (10-02). Six-week mean = 2.959/6 = **0.4932**. Aggregates: 14-day 404/828 = **0.4879**; 21-day 643/1329 = **0.4838**; 28-day 946/1920 = **0.4927**. **Point estimate 0.49–0.50; working band [0.43, 0.57].**

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 334/549 = 0.608; 256/615 = 0.416; 272/487 = 0.559; 303/577 = 0.525; 239/591 = 0.404; 176/501 = 0.351; 228/375 = 0.608. Mean of seven = **0.4959**; last three = 0.454. The lagged ratio is far noisier than the same-window ratio (range 0.35–0.61 vs 0.47–0.53), which says the reported deaths in this series behave close to contemporaneously with confirmations rather than with a clean one-week lag. **Use 0.49** for the lagged method and down-weight it.

**Resolved-outcome CFR (at the anchor, now that recovered is curated to 10-02):** 4080/(4080 + 2213) = 4080/6293 = **0.6483**. **Unresolved confirmed pool at 10-02 = 8442 − 4080 − 2213 = 2149 cases**, which at that eventual ratio alone owes **≈ 1393 further deaths**. This is why the near-term death floor is sticky: weekly reported deaths are not bounded above by weekly new cases, and a collapse in reported deaths is less plausible than a collapse in reported cases.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, drifting 0.494 → 0.493 → 0.492 → 0.491, applied to the case medians.* 542 × 0.494 = 267.75; 391 × 0.493 = 192.76; 370 × 0.492 = 182.04; 355 × 0.491 = 174.31. Total **816.9**.
- *(B) Direct death-series extrapolation* from λ_D = 31.4/day with the same ratio sequence. Because the integration factors are identical to §5.5, this is the case path scaled by 31.4/63.0 = 0.498413: 541.51 → **269.90**; 390.89 → **194.82**; 370.49 → **184.66**; 354.68 → **176.78**. Total **826.2**.
- *(C) Lagged ratio 0.49 on the case path shifted back one week.* +1 ← observed 09-26 … 10-02 (453) plus forecast days 1–2 (63.0 × (−96.4573)(e^(−0.0207345) − 1) = 63.0 × 1.979398 = 124.70) = 577.70 → **283.07**. +2 ← forecast days 3–9 = 541.51 − 124.70 = 416.81 → **204.24**. +3 ← days 10–16 = 390.89 → **191.54**. +4 ← days 17–23 = 370.49 → **181.54**. Total **860.4**.

The three bracket 817–860. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment here):

+1 = (267.75 + 269.90 + 141.54)/2.5 = 679.19/2.5 = **271.7**; +2 = (192.76 + 194.82 + 102.12)/2.5 = **195.9**; +3 = (182.04 + 184.66 + 95.77)/2.5 = **185.0**; +4 = (174.31 + 176.78 + 90.77)/2.5 = **176.7**.

**Death medians (new): 272 / 196 / 185 / 177** (total **830**). **Cumulative:** 4080 → **4352** → **4548** → **4733** → **4910**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **272** | 4352 | 272/542 = 0.502 | 4352/8984 = 0.4845 |
| +2 | **196** | 4548 | 196/391 = 0.501 | 4548/9375 = 0.4851 |
| +3 | **185** | 4733 | 185/370 = 0.500 | 4733/9745 = 0.4857 |
| +4 | **177** | 4910 | 177/355 = 0.499 | 4910/10100 = 0.4861 |

Implied same-window ratios 0.499–0.502 sit just above the six-week mean (0.4932) and essentially at the most recent week (0.503) and the 28-day aggregate (0.4927). That modest upward placement rests on two things: the last observed week's ratio *is* 0.503, and in a declining, well-established outbreak the reported death:case ratio typically drifts up as ascertainment concentrates on severe presentations and post-mortem-confirmed community deaths while milder detections fall away. Implied cumulative CFR rises only from 0.4833 to 0.4861 over the month and stays far below the 0.648 resolved-outcome ratio.

Weekly-equivalent new deaths: 272 × 7/9 = 211.6 (against 228 observed), then 196, 185, 177 → step ratios 0.926, 0.944, 0.957; geometric mean over the four weeks = (177/228)^(1/4) = e^(−0.253163/4) = **0.939/week**, matching the case path (0.941).

**Floor sanity:** the +1 median needs 272 deaths in 9 days = 30.2/day, against 32.57/day over the last complete week and 28.86/day over 14 — i.e. "keep declining roughly with the cases". **Capacity sanity:** the whole 30-day median death total (830) is well under the ~1393 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus week-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-decline multiplier, both applying to *all four* windows, plus (iii) an independent week-specific shock. The dominant uncertainties — where the current rate really is (last week's λ₀ was 13% off) and how fast the decline actually runs (structural estimates span 0.87–0.97/week, regression CI [0.858, 1.050]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the week-specific component is large here (innovation sd 0.199) and, as §5.2 shows, is actually *negatively* autocorrelated at lag 1, which argues against ρ = 1.

The practical consequence, stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = **1.000, 0.962, 0.949, 0.942** for h = 1…4. Per-window absolute spreads here are close to equal (one-sd widths ≈ 542 × 0.200 = 108, 391 × 0.235 = 92, 370 × 0.258 = 95, 355 × 0.283 = 100), so I use **shrink factors 1.00 / 0.96 / 0.95 / 0.94**.

Worked example (cases, lo90): per-window deviations from the median are −145, −120, −122, −126; running sums −145, −265, −387, −513; shrunk by 1.00/0.96/0.95/0.94 → −145, −254, −368, −482; added to the median cumulatives 8984, 9375, 9745, 10100 → **8839, 9121, 9377, 9618**. Every cumulative cell in the CSV is built this way.

### 7.2 Width calibration — wider, and with fatter shoulders

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (new this run; see §3, diagnosis 2) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are therefore **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ (which fixes the 90% band).** Two independent derivations:

- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.15222 (cases), n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (09-14.5) to each horizon's window end (26.5, 33.5, 40.5, 47.5 days = 3.786, 4.786, 5.786, 6.786 weeks): √-factors 1.40917, 1.57340, 1.75491, 1.94887 → **0.2145, 0.2395, 0.2671, 0.2966**.
- *Variance decomposition.* Week-specific noise 0.1994 (×√(7/9) = 0.1759 for the 9-day +1 window); λ₀ level uncertainty ≈ 0.08 (common to all horizons; last week's realised level error was 0.13 in logs); trend uncertainty ≈ 0.030/week × weeks from anchor to window mid-point (0.71, 1.79, 2.79, 3.79) = 0.021, 0.054, 0.084, 0.114. Root-sum-square → **0.194, 0.221, 0.230, 0.243**. This grows slowly because the week-noise term dominates and, per §5.2, does not compound.

The first is the standard statistical answer; the second respects the observed mean reversion. I take values between them, leaning toward the wider: **cases base σ = 0.200 / 0.235 / 0.258 / 0.283**. Deaths are scaled by the innovation-sd ratio 0.2211/0.1994 = 1.11, rounded to **1.08** of the case values (the death path is partly pinned by the stable death:case ratio, which damps it): **deaths base σ = 0.216 / 0.254 / 0.279 / 0.306**.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12):

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.189 | 0.212 | 0.204 | 0.229 |
| +2 | 0.222 | 0.249 | 0.240 | 0.269 |
| +3 | 0.244 | 0.273 | 0.264 | 0.295 |
| +4 | 0.267 | 0.299 | 0.289 | 0.324 |

Why these, and why they grow:

1. **Trend direction is two-sided at the 95% level.** The case regression CI is [0.8583, 1.0502] and the death CI [0.8438, 1.0497]; both contain 1.0 comfortably. The four structural estimates span 0.871–0.951 for cases.
2. **The residual sd is itself rising** (cases 0.0828 → 0.1016 → 0.1170 → **0.1522**/week over four runs), because a straight line in logs cannot fit a dip-and-rebound. The empirical weekly innovation sd (0.199) is of the same order.
3. **Both tails are genuinely open.** Upside: the 59-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (N°140 → N°141 on 10-05); and the series has just produced a +21% week. Downside: four of the eight recent weeks fell 0.75–0.85 on the prior week, and three of the four structural estimates are below 0.95. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
4. **Growth with horizon is driven by the trend term.** The 90% width of case `new` runs 371 → 318 → 332 → 352 in absolute counts but **0.68 → 0.81 → 0.90 → 0.99** as a fraction of the median, strictly increasing. Per-day, the case 90% widths are 41.2, 45.4, 47.4, 50.3 — also increasing. The +1 absolute width is largest only because its window is 9 days.

Worked example (+1 cases, median 542, σ_L = 0.189, σ_R = 0.212): lo90 = 542 × e^(−1.6449 × 0.189) = 542 × e^(−0.3108861) = 542 × 0.732796 = 397.2 → **397**; lo50 = 542 × e^(−0.762185 × 0.189) = 542 × e^(−0.1440530) = 542 × 0.865843 = 469.3 → **469**; hi50 = 542 × e^(+0.762185 × 0.212) = 542 × e^(0.1615832) = 542 × 1.175370 = 637.0 → **637**; hi90 = 542 × e^(1.6449 × 0.212) = 542 × e^(0.3487188) = 542 × 1.417252 = 768.1 → **768**. Every other `new` cell in the CSV is the same operation with the horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 397** over 9 days = 44.1/day, weekly-equivalent 309 = 0.68 of the last observed week. That is the "the dip resumes and deepens" corner.
- **+1 cases hi90 = 768** over 9 days = 85.3/day, weekly-equivalent 597 — back to the 09-05 → 09-11 level (591) and above every reading since. The backlog-release / report-revision / genuine-re-acceleration corner.
- **+4 cases lo90 = 229/week = 32.7/day**, −48% on the anchor rate: a sustained 0.84/week decline for four straight weeks.
- **+4 cases hi90 = 581/week = 83.0/day**, +32% on the anchor rate: the decline reverses and the curve returns to its early-September level. Given the series produced 615 in the week to 08-21 and 591 in the week to 09-11, this is a live 5%-tail scenario, not a fantasy.
- **+1 deaths lo90 = 194** over 9 days = 21.6/day, below every 7-day death rate observed since early August (lowest 28.86/day) though above the lowest single day (+19 on 09-25). A genuine floor, kept non-trivially above zero by the ~1393 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 302/week = 43.1/day**, a third above the current rate — the "deaths stall or rebound while cases fall" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 5356 / hi90 cases 10908 = 0.491; median 4910/10100 = 0.486; lo90 4652/9618 = 0.484. All near the ~0.49 incremental ratio and far below the 0.648 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 5356 − 4080 = **1276**, against ~1393 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 371, 318, 332, 352 · 50%: 168, 143, 149, 156
- cases cumulative — 90%: 371, 661, 970, 1290 · 50%: 168, 299, 437, 579
- deaths new — 90%: 202, 173, 181, 192 · 50%: 91, 78, 81, 85
- deaths cumulative — 90%: 202, 360, 529, 704 · 50%: 91, 162, 238, 314

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms only because the +1 window is 9 days and its median is much larger; per-day and as a fraction of the median they increase monotonically (cases 90% width / median: 0.68, 0.81, 0.90, 0.99).

Comparison with last week, like for like: the +4 cases `new` 90% width rises from 245 to **352**, and the 50% width from 96 to **156** — a 43% and 63% widening respectively. That is the deliberate response to the calibration record in §3.

---

## 8. Key assumptions and limitations

1. **The central path is a mild, slowly flattening decline: weekly ratios 0.93 / 0.94 / 0.95 / 0.96, geometric mean 0.945/week** — up from last week's 0.890 and back near the six-week fit. The evidence: Sat–Fri weekly case totals 549, 615, 487, 577, 591, 501, 375, **453**, an 8-week endpoint trend of 0.973/week, a 6-week log-linear fit of 0.9493/week with 95% CI [0.858, 1.050], a 3-week fit of 0.9509, and a trailing-7 total that has risen from 375 (09-25) to 453 (10-02).
2. **λ₀ = 63.0 cases/day and λ_D = 31.4 deaths/day at 2026-10-02**, each constructed as 0.7 × (last complete Sat–Fri week) + 0.3 × (14-day rate): cases 0.7 × 64.71 + 0.3 × 59.14 = 63.04; deaths 0.7 × 32.57 + 0.3 × 28.86 = 31.46. Independent cross-checks: the 8- and 10-day case windows give 62.0 and 62.2/day; the death short-window mean gives 31.24/day.
3. **The prior median was ~17% too low on cases and ~14% too low on deaths** (best estimates at 10-04: cases `new` ≈ 502 vs a median of 419, ~82nd percentile; deaths ≈ 242 vs 209, ~78th). Two of those eight prior days (10-03, 10-04) are estimated rather than observed; the six observed days alone already ran 19% above the pro-rata median, so the sign and rough size of the miss do not depend on the imputation. **What changed:** λ₀ is now a blend rather than the latest complete week; the ratio path is set at the regression fits rather than at momentum in either direction; the inner quantiles are fattened by the φ factor; and the base σ is raised across the board.
4. **The anti-whipsaw rule is the main new structural judgement.** The weekly log-innovations of this series have lag-1 autocorrelation **r₁ = −0.369** (seven observations), so a dip tends to be followed by a rebound and vice versa. I therefore do not extrapolate the newest week in either direction. This is a judgement resting on seven data points and could itself be noise; it is applied only to shrink the level estimate and to choose the regression over momentum, not to impose any oscillation on the forecast path.
5. **The flattening of the decline (0.93 → 0.96) is a secondary judgement call.** It rests on the longer regression windows being shallower than the shorter ones (8-week 0.973 vs fortnight-blocks 0.871), the gentle decline in isolation occupancy (920 → 857 → 822 weekly means), and general long-tail behaviour in declining Ebola outbreaks. Its effect is small: a flat 0.945/week would give a +4 median of 344 rather than 355.
6. **Data quality improved this run and three prior flags were resolved favourably.** The entire tail 09-22 → 10-02 is curated GitHub data; the 09-16 deaths value (3605) has returned; the `recovered` fields 70/56/43 and isolation fields 453/446/474 that I disregarded last week were indeed parser errors (curated: 1966/2001/2033 and 893/848/828). The remaining known risk is report revision — `outdated_INSP_reports.csv` shows N°140 superseded by N°141 on 10-05.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.494 → 0.491 on the case medians → 817; (B) direct death-series extrapolation at 0.93/0.94/0.95/0.96 from 219.8/week → 826; (C) the 1-week-lagged ratio 0.49 on the case path shifted back a week → 860. Weighted 1/1/0.5 → **272 / 196 / 185 / 177**.
8. **The same-window death:case ratio is stable at ~0.49 and the forecast sits marginally above it (0.499–0.502).** Observed over six Sat–Fri weeks: 0.526, 0.471, 0.513, 0.477, 0.469, **0.503**; aggregates 0.488 (14 d), 0.484 (21 d), 0.493 (28 d). Weekly deaths are not capped by weekly new cases: **2149 confirmed cases were unresolved at 10-02, owing ≈ 1393 further deaths** at the observed 0.648 resolved-outcome ratio — well above the 830 the whole 30-day median path requires.
9. **No weekday reporting artefact and no backlog dump explain the rebound.** Over its six observed days the current week runs at 0.907 of the three-week weekday baseline, with two days above baseline; the largest single day in 35 is +78; there is no level shift in the weekday pattern. The rebound is distributed across the week.
10. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the decline or of the late-September dip; (b) whether the dip was a true incidence trough or a reporting lull later made up; (c) anything about suspected cases or the investigation pool after 2026-08-04.
11. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval (1290 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1373) but far wider than a single window's.
12. **The +1 window is 9 days (2026-10-03 … 2026-10-11), not 7,** because the anchor falls on a Friday. Handled explicitly in every rate integration; the weekly-equivalents of the +1 medians are 542 × 7/9 = 422 cases and 272 × 7/9 = 212 deaths.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **9-day** bridging interval at +1 (2026-10-03 … 2026-10-11) and clean **7-day** weeks at +2/+3/+4; `days_from_anchor` = 9 / 16 / 23 / 30 by day-of-year subtraction from doy 275. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 8442 + (397, 421, 440, 455, 469, 484, 498, 512, 527, 542, 560, 578, 596, 616, 637, 660, 686, 719, 768) = (8839, 8863, 8882, 8897, 8911, 8926, 8940, 8954, 8969, 8984, 9002, 9020, 9038, 9058, 9079, 9102, 9128, 9161, 9210) ✔. Deaths: 4080 + (194, 207, 217, 225, 233, 241, 248, 256, 264, 272, 282, 291, 302, 312, 324, 336, 351, 369, 396) = (4274, 4287, 4297, 4305, 4313, 4321, 4328, 4336, 4344, 4352, 4362, 4371, 4382, 4392, 4404, 4416, 4431, 4449, 4476) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 8839 > 8442; the minimum death cumulative is 4274 > 4080. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 8839 → 9121 → 9377 → 9618, cases median 8984 → 9375 → 9745 → 10100, cases hi90 9210 → 9782 → 10347 → 10908; deaths lo90 4274 → 4412 → 4536 → 4652, deaths median 4352 → 4548 → 4733 → 4910, deaths hi90 4476 → 4772 → 5065 → 5356. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 8442 + 542 + 391 + 370 + 355 = **10100** ✔; deaths 4080 + 272 + 196 + 185 + 177 = **4910** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-10-11 / 10-18 / 10-25 / 11-01, all strictly after forecast_date 2026-10-06, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-09-29.csv` / `reasoning/2026-09-29_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
