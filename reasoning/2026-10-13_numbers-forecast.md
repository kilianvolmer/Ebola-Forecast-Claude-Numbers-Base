# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-10-13 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-10-13T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-10-13.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo, no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-10-06_v2.csv` + `reasoning/2026-10-06_numbers-forecast_v2.md` — scored in §3, used as a prior, not copied.

**Headline: the decline has stalled. The reported confirmed-case curve is now a flat plateau, not a declining one, and the forecast moves accordingly.** The file runs to **2026-10-10** (with three gap days: 10-03, 10-07, 10-08). Complete Sat–Fri weekly confirmed-case totals now read **549 · 615 · 487 · 577 · 591 · 501 · 375 · 453 · 472**; the last four are 501, 375, 453, **472**, and a log-linear fit through just those four gives a weekly ratio of **1.001** — dead flat. The 14-day rate ending at the anchor (65.07/day) is now *above* the 28-day rate (63.50/day), the first time that has been true in six weeks. Deaths did the same: 239 · 176 · 228 · **235**. Last week's path (geometric mean 0.945/week) was again modestly too low — the +1 outturn lands at roughly the **65th percentile** on cases and the **57th** on deaths, which is well calibrated by the standards of this series but is the fourth time in six rounds that the decline assumption ran ahead of the data. **The correction this round is to raise the weekly ratio path from 0.945 to 0.975/week (0.97 / 0.97 / 0.98 / 0.98) and to leave the interval widths essentially where last round put them**, trimmed by ~5% because every residual-variance estimate fell.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-10-10** (141 data rows); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor confirmation; identification of the 10-07/10-08 mis-parses and of the 10-09/10-10 fallback rows |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). No new republication since the last round. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Read in full again. Contains **no case or death counts and no intervention data**. Every layer is static or ends before/early in the outbreak (OSRM static 2026-03; cross-border static; IDP ends 2025-12-22; Flowminder OD snapshot 2026-03/04; short-trip cohorts end 2026-06-08). Nothing here can inform the October trend, so no mobility figure enters the forecast |
| `forecasts/numbers/2026-10-06_v2.csv`, `reasoning/2026-10-06_numbers-forecast_v2.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV, and §1.1 states where I disagree with the raw metadata.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### 1.1 Data-quality notes taken from the files themselves

1. **Data quality fell back this week, in a specific and identifiable way.** The metadata shows all seven curated GitHub CSVs with `downloaded_this_run: false`, `used_local_cache: true`, `latest_date: 2026-10-06` (cases **8728**, deaths **4205**). Everything after 10-06 in the combined file comes from the **INSP SitRep parser**, via `insp_gap_fallbacks` (10-09, SitRep N°148: 8914 / 4315) and `insp_fallback` (10-10, SitRep N°149: 8978 / 4336). The curated series therefore does **not** yet corroborate the anchor. This is a width argument (§7.2), not a level argument: the two fallback values are monotone, mutually consistent, and give entirely ordinary increments (10-06 → 10-09 → 10-10: +186 over three days, then +64).
2. **The 10-07 and 10-08 parser rows are garbage and were correctly dropped.** The metadata records `national_cumulative_confirmed_cases: "4"` and `..._deaths: "2"` for both dates — the same wrong-grid-cell failure the metadata logs for 10-01, 10-04, 10-05 and 10-06, where the curated values 8376/4042, 8603/4148, 8665/4178, 8728/4205 were retained over parser values of "4" and "2". The combined CSV leaves cases and deaths **blank** on 10-07 and 10-08 while keeping `recovered` (2292, 2320) and `isolation` (980, 950), which are plausible. **I use no interpolation across these days**; every rate below is a gap-immune cumulative difference between two observed endpoints.
3. **2026-10-03 has no row at all.** The 10-02 → 10-04 step is therefore a two-day increment: cases 8603 − 8442 = **161**, deaths 4148 − 4080 = **68**. Spread over Sat+Sun that is 80.5 cases/day, high but inside the observed Saturday range (09-12 Sat +87, 09-26 Sat +78). I treat it as a two-day block, not as a backlog dump, and it is never used as a rate endpoint on its own.
4. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single *observed* day in the last 30 is **+78** (09-26); the largest since 10-01 is +76. The 08-05 row (cases "1", deaths "850") remains a mis-parsed grid and is excluded from every rate window; 08-06 stays in the cumulative series but is never used as a rate endpoint.
5. **Three missing days in eight break the Sun–Sat alignment used in earlier rounds.** I therefore work in **Sat–Fri weeks**, which are intact: the week 10-03 → 10-09 is computable exactly as V(10-09) − V(10-02), and the anchor (Sat 10-10) adds one further observed day.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So Sep d → doy 243 + d; Oct d → 273 + d; Nov d → 304 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-10 → doy 283; 283 − 209 = 74; 74 mod 7 = 4 → Tue + 4 = **Saturday** (anchor).
- 2026-10-13 → doy 286; 77 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-10-18 → doy 291; 82 mod 7 = 5 → Tue + 5 = **Sunday** ✔
- 2026-10-25 → doy 298; 89 mod 7 = 5 → **Sunday** ✔
- 2026-11-01 → doy 305; 96 mod 7 = 5 → **Sunday** ✔
- 2026-11-08 → doy 312; 103 mod 7 = 5 → **Sunday** ✔
- 2026-10-11 (doy 284; 75 mod 7 = 5) is a Sunday but is **before** forecast_date, so it drops out of the horizon set; it was last week's +1 and is scored in §3.

The four Sundays strictly after forecast_date are therefore **2026-10-18, 10-25, 11-01, 11-08**.

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-10** (Sat) | **8978** | **4336** | `DRC_numerical_data_daily.csv` last row; corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-10-10 (SitRep N°149), `values` = cases 8978, deaths 4336, recovered 2356, isolation 945 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both. Note (§1.1) that the curated GitHub series stops at 10-06 (8728 / 4205); the anchor rests on parser output for 10-09 and 10-10.

**`days_from_anchor`** (doy subtraction from 283): 291 − 283 = **8**; 298 − 283 = **15**; 305 − 283 = **22**; 312 − 283 = **29**.

So the **+1 window is 8 days** (2026-10-11 … 2026-10-18 inclusive) — one day longer than a week, because the anchor is a Saturday and the first horizon is a Sunday. +2/+3/+4 are clean 7-day weeks. This is handled explicitly in every rate integration below, and it means the +1 `new` figures are **not** directly comparable with +2…+4 (weekly-equivalent = ×7/8).

---

## 3. Scoring the 2026-10-06 forecast — ≈65th percentile on cases, ≈57th on deaths

The prior +1 horizon was **2026-10-11**, one day past the end of the current file, over the 9-day window 10-03 … 10-11.

- **Observed 10-03 … 10-10 (8 of 9 days):** cases 8978 − 8442 = **536**; deaths 4336 − 4080 = **256**. Pro-rata, the prior 9-day median of 542 implies 481.8 over eight days; the outturn was 536, i.e. **11% above** the pro-rata median already.
- **Estimated 10-11 (Sun).** Current level ≈ 65 cases/day (§5.3). The Sunday factor from the three complete Sun–Sat weeks 09-06 → 09-26 was 67.00/69.67 = **0.962**, but the last two observed Sundays ran 61 (09-20) and 49 (09-27), below that. I take Sun ≈ **60** cases. Cases at 10-11 ≈ 8978 + 60 = **9038**, i.e. 9-day `new` ≈ **596**.
- **Deaths.** Level ≈ 32/day. Sunday deaths ran 33 (09-20) and 23 (09-27); the Sat+Sun block 10-03/10-04 gives 68, i.e. ~34/day. I take Sun ≈ **28**. Deaths at 10-11 ≈ 4336 + 28 = **4364**, 9-day `new` ≈ **284**.

| Prior +1 target (2026-10-11) | lo90 | lo50 | median | hi50 | hi90 | best estimate | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new (9 d) | 397 | 469 | **542** | 637 | 768 | **≈ 596** | ~**65th** |
| DRC deaths new (9 d) | 194 | 233 | **272** | 324 | 396 | **≈ 284** | ~**57th** |
| DRC cases cumulative | 8839 | 8911 | **8984** | 9079 | 9210 | **≈ 9038** | ~**65th** |
| DRC deaths cumulative | 4274 | 4313 | **4352** | 4404 | 4476 | **≈ 4364** | ~**57th** |

Percentile arithmetic: cases 596 is exactly the published hi30 = 596, i.e. the **65th** percentile. Deaths 284 lies between hi10 = 282 (55th) and hi20 = 291 (60th); (284 − 282)/(291 − 282) = 0.22 → 55 + 0.22 × 5 ≈ **56th**. The 90% band contained both — **ten rounds running**; and for the first time in three rounds the outturn fell **inside** the central 50% band.

**Diagnosis.** Case percentile history: ~87th (08-11), ~20th (08-18), ~12th (08-25), ~84th (09-01), ~61st (09-08), ~6th (09-15), ~11th (09-22), ~82nd (09-29), **~65th (10-06)**. Mean of the nine ≈ 47.6 — unbiased on average — but the spread of percentiles is still far wider than uniform would give. Two readings:

1. **The width fix worked.** Last round I fattened the inner quantiles (the φ factor, §7.2) and raised the base σ by ~30%; the outturn landed at the 65th, inside the 50% band, for the first time since 09-08. Of nine scored forecasts, six are now outside the central 50% (expected 4.5) and none outside the 90% (expected ~0.9) — still peaked, but no longer badly so. **I keep the φ construction and keep the widths essentially unchanged**, trimmed ~5% because every variance estimate fell (case regression residual sd 0.1522 → **0.1405**; case weekly innovation sd 0.1994 → **0.1861**).
2. **The level/trend call was still slightly low, for the fourth time in six rounds.** λ₀ was set at 63.0 cases/day; the realised 8-day rate to 10-10 was **67.0/day**, a log error of ln(67.0/63.0) = +0.0616. The ratio path (0.945/week geometric mean) was also too steep: the realised Sat–Fri week-on-week ratio was 472/453 = **1.042**, and the 14-day rate is now above the 28-day rate. **The correction is to raise the ratio path to 0.975/week and λ₀ to 65.0/day** (§5.2, §5.3).

**What I changed as a result.**

1. **Weekly ratio path 0.93/0.94/0.95/0.96 → 0.97 / 0.97 / 0.98 / 0.98** (geometric mean 0.945 → **0.975**/week). This is a move to the new four-estimate structural mean (0.974, §5.2), not to the momentum reading (1.04–1.27), which I continue to refuse to extrapolate.
2. **λ₀ 63.0 → 65.0 cases/day; λ_D 31.4 → 32.0 deaths/day**, each built as a three-window blend rather than the complete-week rate alone (§5.3, §6).
3. **Widths trimmed ~5%** (cases base σ 0.200/0.235/0.258/0.283 → **0.198/0.225/0.246/0.270**), tracking the fall in both residual-sd estimates, but **not** narrowed further despite the good hit, because the anchor now rests on parser rather than curated data (§1.1).
4. **Alignment switched from Sun–Sat to Sat–Fri weeks**, forced by the three missing days (§1.1 note 5).
5. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics use gap-immune cumulative differences; the between-horizon shrink construction (ρ ≈ 0.85) is retained; no turning point is imposed.

---

## 4. The data window used

**Daily flow, 09-26 → 10-10** (curated GitHub through 10-06, parser for 10-09/10-10):

| date | wkday | cases | Δ | deaths | Δ |
|---|---|---|---|---|---|
| 09-26 | Sat | 8067 | +78 | 3901 | +49 |
| 09-27 | Sun | 8116 | +49 | 3924 | +23 |
| 09-28 | Mon | 8171 | +55 | 3954 | +30 |
| 09-29 | Tue | 8224 | +53 | 3982 | +28 |
| 09-30 | Wed | 8300 | +76 | 4018 | +36 |
| 10-01 | Thu | 8376 | +76 | 4042 | +24 |
| 10-02 | Fri | 8442 | +66 | 4080 | +38 |
| 10-03 | Sat | — | — | — | — |
| 10-04 | Sun | 8603 | +161 (2 d) | 4148 | +68 (2 d) |
| 10-05 | Mon | 8665 | +62 | 4178 | +30 |
| 10-06 | Tue | 8728 | +63 | 4205 | +27 |
| 10-07 | Wed | — | — | — | — |
| 10-08 | Thu | — | — | — | — |
| 10-09 | Fri | 8914 | +186 (3 d) | 4315 | +110 (3 d) |
| **10-10** | **Sat** | **8978** | **+64** | **4336** | **+21** |

Increment check: 161 + 62 + 63 + 186 + 64 = **536** = 8978 − 8442 ✔; deaths 68 + 30 + 27 + 110 + 21 = **256** = 4336 − 4080 ✔.

**Complete Sat–Fri weekly totals** (cumulative differences at Friday endpoints — all intact despite the gaps):

| week (Sat–Fri) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-08 → 08-14 | 549 | — | 312 | — | 0.568 |
| 08-15 → 08-21 | 615 | 1.120 | 334 | 1.071 | 0.543 |
| 08-22 → 08-28 | 487 | 0.792 | 256 | 0.766 | 0.526 |
| 08-29 → 09-04 | 577 | 1.185 | 272 | 1.063 | 0.471 |
| 09-05 → 09-11 | 591 | 1.024 | 303 | 1.114 | 0.513 |
| 09-12 → 09-18 | 501 | 0.848 | 239 | 0.789 | 0.477 |
| 09-19 → 09-25 | 375 | 0.749 | 176 | 0.736 | 0.469 |
| 09-26 → 10-02 | 453 | 1.208 | 228 | 1.295 | 0.503 |
| **10-03 → 10-09** | **472** | **1.042** | **235** | **1.031** | **0.498** |

Arithmetic: 472 = 8914 − 8442; 235 = 4315 − 4080. Over the nine weeks the net is 549 → 472, i.e. **(472/549)^(1/8)**: ln(472/549) = ln 0.859745 = −0.151086; /8 = −0.0188858 → e^ = **0.9813/week**. The last four weeks are 501, 375, 453, 472 — one deep dip and three readings in a 450–500 band.

**Trailing-7-day totals**, V(d) − V(d−7), computed only where both endpoints exist:

| ending | 10-02 | 10-04 | 10-05 | 10-06 | 10-09 |
|---|---|---|---|---|---|
| cases | 453 | 487 | 494 | **504** | 472 |
| deaths | 228 | 224 | 224 | 223 | **235** |

(10-04: 8603 − 8116 = 487; 10-05: 8665 − 8171 = 494; 10-06: 8728 − 8224 = 504; 10-09: 8914 − 8442 = 472. Deaths: 4148 − 3924 = 224; 4178 − 3954 = 224; 4205 − 3982 = 223; 4315 − 4080 = 235.) The case trace rose from the 09-25 trough of 375 to 504 and has settled around 470–500; deaths are flat at 223–235. **This is a plateau, and it is the single most important fact in this round.**

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

7-day windows against the identically-aligned window one week earlier (gap-immune, computed only where all four endpoints exist):

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 10-02 | 8442 − 7989 = 453 | 7989 − 7614 = 375 | 1.2080 |
| 10-04 | 8603 − 8116 = 487 | 8116 − 7733 = 383 | 1.2715 |
| 10-05 | 8665 − 8171 = 494 | 8171 − 7773 = 398 | 1.2412 |
| 10-06 | 8728 − 8224 = 504 | 8224 − 7820 = 404 | 1.2475 |
| 10-09 | 8914 − 8442 = 472 | 8442 − 7989 = 453 | **1.0419** |

The first four are inflated because their comparison window is the 375 dip week; the 10-09 reading (1.042), which compares two post-dip weeks, is the honest one. 14-day matched: 911 (09-26→10-10) vs 867 (09-12→09-26) = 1.0508 over a fortnight → **1.0251/week**. **I do not use the momentum reading as the central call** — doing exactly that is what produced the whipsaw of 09-15 → 09-29. It enters only as the upper reference point.

### 5.2 Longer windows, regressions, and the noise structure

- **Fortnight blocks (gap-immune).** 09-12 → 09-26 (14 d): 8067 − 7200 = 867 → 61.93/day. 09-26 → 10-10 (14 d): 8978 − 8067 = 911 → 65.07/day. Ratio 911/867 = 1.050750 over 2 weeks → per week √1.050750 = **1.0251**. *The recent fortnight is running faster than the one before it — the first such crossover since early September.*
- **Three-week blocks.** 08-29 → 09-19 (21 d): 7672 − 6041 = 1631. 09-19 → 10-10 (21 d): 8978 − 7672 = 1306. Ratio 1306/1631 = 0.800736 → ln = −0.222224, /3 = −0.0740747 → e^ = **0.9286**/week.
- **Four-week blocks.** 08-15 → 09-12 (28 d): 7200 − 4945 = 2255. 09-12 → 10-10 (28 d): 1778. Ratio 1778/2255 = 0.788470 → ln = −0.237655, /4 = −0.0594138 → e^ = **0.9423**/week.
- **Rate levels ending at the anchor.** 28-day 1778/28 = 63.50/day; 21-day 1306/21 = 62.19; 14-day 911/14 = 65.07. The 14-day now exceeds the 28-day.
- **6-week log-linear regression** on the Sat–Fri weekly totals (577, 591, 501, 375, 453, 472), t = 0…5. ln = 6.357842, 6.381816, 6.216606, 5.926926, 6.115892, 6.156979; Σ = 37.156061, mean = **6.192677**; Σ(t−2.5)² = 17.5. Σ(t−2.5)·dev = −0.412913 − 0.283709 − 0.011965 − 0.132876 − 0.115178 − 0.089245 = **−1.045886**; slope = −1.045886/17.5 = **−0.0597649** → weekly ratio e^(−0.0597649) = **0.9420**.
- **Regression residual sd.** Residuals +0.015753, +0.099492, −0.005953, −0.235869, +0.012862, +0.113714 (sum ≈ 0 ✔); Σr² = **0.078912**; /4 = 0.019728 → **sd = 0.1405/week** (down from 0.1522 last run). Slope SE = 0.1405/√17.5 = 0.033576; t₄ = 2.776 → ±0.093207 → slope CI [−0.152972, +0.033442] → **weekly-ratio 95% CI [0.8584, 1.0340]**, comfortably containing 1.0.
- **4-week regression** (501, 375, 453, 472): ln 6.216606, 5.926926, 6.115892, 6.156979; mean 6.104101; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = −0.168758 + 0.088588 + 0.005896 + 0.079317 = +0.005043 → slope **+0.0010086** → **1.0010**/week.
- **3-week regression** (375, 453, 472): mean 6.066599; Σ(t−1)·dev = +0.139673 + 0.090380 = 0.230053; Σ(t−1)² = 2 → slope **+0.1150265** → **1.1219**/week.
- **9-week endpoint trend.** (472/549)^(1/8) = **0.9813**/week.

**Noise structure.** The eight week-to-week log changes of the Sat–Fri case series are +0.113524, −0.233366, +0.169614, +0.023976, −0.165209, −0.289682, +0.188934, +0.041087. Mean = **−0.0188903** (= the 0.9813/week trend ✔). Deviations from that mean give Σd² = 0.242429, /7 → **innovation sd = 0.1861 per week**. Lag-1 autocovariance = −0.071212/7 = −0.0101731, so **r₁ = −0.0101731/0.0346327 = −0.294** (was −0.369 on seven points). The mean-reversion signal persists but has weakened. Two consequences, both used below: (i) the level estimate must *shrink* the newest week toward a longer average rather than extrapolate it; (ii) multi-week-ahead uncertainty grows **slower** than a random walk, because the innovations partly cancel.

**Synthesis.** Four structurally distinct estimates: 6-week fit **0.9420**, 4-week fit **1.0010**, fortnight blocks **1.0251**, 3-week blocks **0.9286**. Simple mean = 3.8967/4 = **0.9742**; sd of the four ≈ 0.046. Momentum (matched windows) = **1.042–1.272**. 9-week endpoint trend **0.9813**. Last observed week-on-week ratio **1.042**.

**Central call: weekly ratios 0.97 / 0.97 / 0.98 / 0.98**, geometric mean = (0.9409 × 0.9604)^(1/4) = 0.903640^(1/4) = e^(−0.101354/4) = e^(−0.0253385) = **0.975/week**. Three judgement calls, each named:

1. **The central ratio sits at the four-estimate structural mean (0.974) and just below the 9-week endpoint trend (0.981) — above the 6-week fit (0.942) and deliberately *not* at the momentum reading (1.04–1.27).** The 6-week fit is dominated by the 577 and 591 weeks five and six weeks back; within the last four weeks the fitted slope is +0.001/week, i.e. flat. With r₁ = −0.29 on weekly innovations I will not extrapolate the newest ratio either. This is the same anti-whipsaw rule as last round, applied to an upward move this time: a +3.0pp shift in the weekly ratio, not a jump to 1.04.
2. **The path flattens slightly (0.97 → 0.98) rather than holding one constant ratio.** Rationale: (a) the longer the window, the shallower the estimated slope (3-week blocks 0.929 → 4-week blocks 0.942 → 9-week trend 0.981 → last 4 weeks 1.001), the signature of a curve flattening into a tail; (b) `national_suspected_cases_in_isolation` has turned back **up** (§5.4); (c) declines in reported Ebola counts generally decelerate into a long tail as residual chains in peripheral zones persist after the main hotspot is controlled. The effect is small — the +4 weekly total moves from 408 (flat 0.975) to 414.
3. **No turning point is imposed in either direction.** I do not assume re-acceleration, a floor, a plateau as a terminal state, or an end date. The plateau is carried forward at the rate nine weeks of data support, with the uncertainty that nine noisy weeks warrant. The flat 4-week fit is *described*, not adopted as a new regime: the median path still declines gently.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak. I therefore cannot attribute the plateau — or the earlier decline — to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing.

### 5.3 Level at the anchor (2026-10-10)

Endpoint-exact windows, all ending at the anchor (V(10-10) − V(10-10 − k)); windows whose start date is missing (k = 3, 7) are omitted:

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 09-12 → 10-10 | 1778 | 63.50 |
| 21 | 09-19 → 10-10 | 1306 | 62.19 |
| 14 | 09-26 → 10-10 | 911 | **65.07** |
| 11 | 09-29 → 10-10 | 754 | 68.55 |
| 8 | 10-02 → 10-10 | 536 | 67.00 |
| 6 | 10-04 → 10-10 | 375 | 62.50 |
| 5 | 10-05 → 10-10 | 313 | 62.60 |
| 4 | 10-06 → 10-10 | 250 | 62.50 |
| 1 | 10-09 → 10-10 | 64 | 64.00 |
| — | complete Sat–Fri week 10-03 → 10-09 | 472 | **67.43** |

The short windows (k = 4, 5, 6 — Mon–Sat composition, weekday-neutral at 70.11/69.67 = 1.006 of the overall daily mean, using the three-week weekday means Sun 67.00, Mon 66.00, Tue 64.00, Wed 80.00, Thu 67.33, Fri 69.00, Sat 74.33) read **62.5/day**; the complete week reads 67.43; the 14-day reads 65.07; the 21-day reads 62.19.

**λ₀ = 65.0 cases/day = 455/week at 2026-10-10.** Construction: 0.5 × 67.43 (complete Sat–Fri week) + 0.3 × 65.07 (14-day) + 0.2 × 62.19 (21-day) = 33.715 + 19.521 + 12.438 = **65.67**, rounded down to 65.0 to respect the 62.5/day short-window reading. This sits essentially on the 14-day rate, which is the most robust gap-immune estimate available given three missing days. I deliberately did **not** take the complete-week rate alone (67.4), which last round's post-mortem shows is the chasing error in its upward form, nor the short-window rate alone (62.5), which excludes Sunday and rests on four days.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — has turned back up.** Weekly means: 09-12 … 09-18 = 6440/7 = **920.0**; 09-19 … 09-25 = 6000/7 = **857.1**; 09-26 … 10-02 = 5757/7 = **822.4**; 10-04 … 10-10 (seven observed values 896, 890, 1066, 980, 950, 946, 945; 10-03 missing) = 6673/7 = **953.3**. That is a **+16%** rebound off the 822.4 trough and the highest weekly mean since early September. Isolation occupancy is a leading indicator of confirmations (suspects enter isolation before being confirmed or discharged), so this independently supports a plateau rather than a renewed decline, and it is one of the two reasons the ratio path flattens toward 0.98. The single value 1066 on 10-06 is the highest in the file; I treat it as noise within the weekly mean rather than as a signal.

**`national_cumulative_recovered_cases`:** 2213 (10-02) → 2338 (10-09) → 2356 (10-10). Weekly 10-03 → 10-09 = **125** (17.9/day), against 180 (25.7/day) the week before. Recoveries lag confirmation by roughly 2–3 weeks, so this reflects mid-to-late-September incidence — the dip week — rather than late-October incidence. It is not evidence about the forecast window, and no forecast quantity is derived from it except the resolved-outcome ratio in §6. I flag it as a mild downside hint and nothing more.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **67 days stale**. An unresolved investigation pool of that size against 8978 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest on 2026-10-05 (N°140 → N°141). The anchor values for 10-09/10-10 come from the parser, which the metadata shows failing badly (to "4"/"2") on six of the preceding ten days. Both are width arguments, not level arguments (§7.2).

### 5.5 Central path for cases — piecewise-exponential integration

λ₀ = **65.0 cases/day** at 10-10. Weekly ratios **0.97 / 0.97 / 0.98 / 0.98** applied to days 1–7, 8–14, 15–21, 22–29 respectively (the last ratio carried through day 29). g₁ = g₂ = ln 0.97 = **−0.0304592**; g₃ = g₄ = ln 0.98 = **−0.0202027**. 7/g₁ = **−229.8158**; 7/g₃ = **−346.4891**.

Window integral over Δ days from a boundary rate R: `R × (7/g)(e^{gΔ/7} − 1)`.

Boundary rates: R(0) = 65.0000; R(7) = 65.0000 × 0.97 = 63.0500; R(14) = 63.0500 × 0.97 = 61.1585; R(21) = 61.1585 × 0.98 = 59.9353; R(28) = 59.9353 × 0.98 = 58.7366.

- **Days 1–7** (g₁): 65.000 × (−229.8158)(0.97 − 1) = 65.000 × (−229.8158)(−0.03) = 65.000 × 6.894474 = **448.14**.
- **Day 8** (g₂, Δ=1 from R(7) = 63.0500): e^(g₂/7) = e^(−0.00435131) = 0.99565816; 63.0500 × (−229.8158)(−0.00434184) = 63.0500 × 0.997793 = **62.91**.
- **+1 (days 1–8, 10-11 … 10-18; 8 days) = 448.14 + 62.91 = 511.05 → 511.**
- **Days 9–14** (g₂, Δ=6 from R(8) = 63.0500 × 0.99565816 = 62.7761): e^(6g₂/7) = e^(−0.0261079) = 0.97422994; 62.7761 × (−229.8158)(−0.02577006) = 62.7761 × 5.922370 = **371.78**.
- **Day 15** (g₃, Δ=1 from R(14) = 61.1585): e^(g₃/7) = e^(−0.00288610) = 0.99711806; 61.1585 × (−346.4891)(−0.00288194) = 61.1585 × 0.998584 = **61.07**.
- **+2 (days 9–15, 10-19 … 10-25) = 371.78 + 61.07 = 432.85 → 433.**
- **Days 16–21** (g₃, Δ=6 from R(15) = 61.1585 × 0.99711806 = 60.9823): e^(6g₃/7) = e^(−0.0173166) = 0.98283246; 60.9823 × 5.948366 = **362.75**.
- **Day 22** (g₄, Δ=1 from R(21) = 59.9353): 59.9353 × 0.998584 = **59.85**.
- **+3 (days 16–22, 10-26 … 11-01) = 362.75 + 59.85 = 422.60 → 423.**
- **Days 23–28** (g₄, Δ=6 from R(22) = 59.9353 × 0.99711806 = 59.7626): 59.7626 × 5.948366 = **355.49**.
- **Day 29** (g₄, Δ=1 from R(28) = 58.7366): 58.7366 × 0.998584 = **58.65**.
- **+4 (days 23–29, 11-02 … 11-08) = 355.49 + 58.65 = 414.14 → 414.**

**Case medians (new): 511 / 433 / 423 / 414.** Total over the 29 days = **1781** (mean 61.4/day, against 65.0 at the anchor and 58.65 implied at day 29 — consistent ✔).
**Case medians (cumulative):** 8978 + 511 = **9489** → **9922** → **10345** → **10759**.

Midpoint cross-checks (independent of the integration): +1 → 65.0 × 8 × e^(−0.0304592 × 4.5/7) = 65.0 × 8 × 0.98061 = 509.9 ✔; +2 → 65.0 × 7 × e^(−0.0304592 × 12/7) = 65.0 × 7 × 0.949124 = 431.9 ✔; +3 → 65.0 × 7 × 0.940901 × e^(−0.0202027 × 5/7) = 65.0 × 7 × 0.927419 = 422.0 ✔; +4 → 65.0 × 7 × 0.940901 × e^(−0.0202027 × 12/7) = 65.0 × 7 × 0.908866 = 413.5 ✔.

Weekly-equivalents: +1 = 511 × 7/8 = **447.1**, then 433, 423, 414. Against the last observed week (472): 447.1/472 = 0.947 at +1, then step ratios 433/447.1 = 0.968, 423/433 = 0.977, 414/423 = 0.979. Geometric mean over the four weeks from the last observed week = (414/472)^(1/4) = e^(−0.131095/4) = **0.9678**/week — slightly steeper than the stated 0.975 because λ₀ (65.0) deliberately sits below the last complete week's rate (67.43).

**Scenario bracket over the 29-day horizon** (integrals from λ₀ = 65.0/day unless stated):

| scenario | new cases | cumulative at 11-08 |
|---|---|---|
| re-acceleration at 1.04/week from 67.4/day | ≈ 2133 | ≈ 11111 |
| flat at the complete-week rate 67.43/day | 1955 | 10933 |
| flat at λ₀ = 65.0/day | 1885 | 10863 |
| decline at the 9-week trend 0.981/week | ≈ 1816 | ≈ 10794 |
| **decline at 0.975/week (≈ this forecast)** | **≈ 1789** | **≈ 10767** |
| **published median path** | **1781** | **10759** |
| decline at the 6-week fit 0.942/week | ≈ 1639 | ≈ 10617 |
| last week's published ratio path (0.945/week from 63.0/day) | ≈ 1595 | ≈ 10573 |

The median sits just below the 0.975/week continuous path (the small difference is the day-29 tail) and comfortably inside the bracket. Last week's path now sits near this round's 20th percentile on the cumulative.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 10-10:

| k | new deaths | per day |
|---|---|---|
| 28 | 4336 − 3475 = 861 | 30.75 |
| 21 | 4336 − 3699 = 637 | 30.33 |
| 14 | 4336 − 3901 = 435 | 31.07 |
| 8 | 4336 − 4080 = 256 | 32.00 |
| 6 | 4336 − 4148 = 188 | 31.33 |
| 5 | 4336 − 4178 = 158 | 31.60 |
| 4 | 4336 − 4205 = 131 | 32.75 |
| complete Sat–Fri week 10-03 → 10-09 | **235** | **33.57** |

**λ_D = 32.0 deaths/day = 224/week**, by the same blend as cases: 0.5 × 33.57 + 0.3 × 31.07 + 0.2 × 30.33 = 16.785 + 9.321 + 6.066 = **32.17**, rounded to 32.0. The short windows (31.3–32.8/day) independently corroborate it. Internal check: λ_D/λ₀ = 32.0/65.0 = **0.4923**, right on the stable same-window death:case ratio below.

**Death growth.**
- **6-week log-linear regression** on the Sat–Fri totals (272, 303, 239, 176, 228, 235): ln = 5.605802, 5.713733, 5.476463, 5.170484, 5.429345, 5.459586; Σ = 32.855413, mean **5.475902**. Σ(t−2.5)·dev = −0.324750 − 0.356747 − 0.000281 − 0.152709 − 0.069836 − 0.040790 = **−0.945113**; slope = −0.0540065 → **0.9474**/week. Residuals −0.005116, +0.156821, −0.026442, −0.278415, +0.034453, +0.118700; Σr² = **0.118110**; /4 → **sd = 0.1718/week**; slope SE = 0.041078, t₄ = 2.776 → ±0.114033 → ratio CI **[0.8458, 1.0609]**.
- **4-week regression** (239, 176, 228, 235): mean 5.383970; Σ(t−1.5)·dev = −0.138740 + 0.106743 + 0.022688 + 0.113424 = +0.104115; /5 → slope +0.020823 → **1.0210**/week.
- **3-week regression** (176, 228, 235): slope = 0.289102/2 = +0.144551 → **1.1555**/week.
- **Fortnight blocks.** 09-12 → 09-26: 3901 − 3475 = 426 → 30.43/day. 09-26 → 10-10: 435 → 31.07/day. Ratio 435/426 = 1.021127 → √ = **1.0105**/week.
- **Three-week blocks.** 08-29 → 09-19: 3699 − 2911 = 788. 09-19 → 10-10: 637. Ratio 637/788 = 0.808376 → ln = −0.212720, /3 = −0.0709067 → e^ = **0.9316**/week.
- **Innovation sd.** The eight weekly log changes are +0.068136, −0.265899, +0.060625, +0.107910, −0.237253, −0.305831, +0.258858, +0.030240; mean −0.0354018; Σd² = 0.298382, /7 → **sd = 0.2065/week** (vs 0.1861 for cases; ratio 1.110).

Structural mean = (0.9474 + 1.0210 + 1.0105 + 0.9316)/4 = 3.9105/4 = **0.9776** — within 0.0034 of the case structural mean (0.9742). I therefore use the **same ratio sequence 0.97 / 0.97 / 0.98 / 0.98** for deaths.

**Crude cumulative CFR:** 3901/8067 = 0.4836 (09-26) · 4080/8442 = 0.4833 (10-02) · 4205/8728 = 0.4817 (10-06) · **4336/8978 = 0.4830 (10-10)** — flat at ~0.483 for nine weeks.

**Same-window death:case ratio (Sat–Fri weeks):** 0.471, 0.513, 0.477, 0.469, 0.503, **0.498**. Six-week mean = 2.931/6 = **0.4886**. Aggregates ending at the anchor: 8-day 256/536 = **0.4776**; 14-day 435/911 = **0.4775**; 21-day 637/1306 = **0.4878**; 28-day 861/1778 = **0.4843**. **Point estimate 0.485; working band [0.43, 0.56].** This is a touch below last round's 0.49–0.50 placement, so the drifting ratio is set at **0.486 / 0.485 / 0.484 / 0.483** — the six-week mean and the 21-day aggregate, nudged toward the lower recent 8- and 14-day readings, and drifting down very slightly rather than up (last round I drifted it up on an ascertainment argument; with a flat case curve that argument loses its force, and the two freshest aggregates point the other way).

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.608, 0.416, 0.559, 0.525, 0.404, 0.351, 0.608, **0.519**. Mean of eight = **0.4988**; last three = 0.493. The lagged ratio remains far noisier than the same-window ratio (range 0.35–0.61 vs 0.47–0.51), which says reported deaths in this series behave close to contemporaneously with confirmations rather than with a clean one-week lag. **Use 0.49** for the lagged method and down-weight it.

**Resolved-outcome CFR (at the anchor):** 4336/(4336 + 2356) = 4336/6692 = **0.6479**. **Unresolved confirmed pool at 10-10 = 8978 − 4336 − 2356 = 2286 cases**, which at that eventual ratio alone owes **≈ 1481 further deaths**. This is why the near-term death floor is sticky: weekly reported deaths are not bounded above by weekly new cases, and a collapse in reported deaths is less plausible than a collapse in reported cases.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, drifting 0.486 → 0.485 → 0.484 → 0.483, applied to the case medians.* 511 × 0.486 = 248.35; 433 × 0.485 = 210.01; 423 × 0.484 = 204.73; 414 × 0.483 = 199.96. Total **863.1**.
- *(B) Direct death-series extrapolation* from λ_D = 32.0/day with the same ratio sequence. Because the integration factors are identical to §5.5, this is the case path scaled by 32.0/65.0 = 0.4923077: 511.05 → **251.59**; 432.85 → **213.10**; 422.60 → **208.05**; 414.14 → **203.88**. Total **876.6**.
- *(C) Lagged ratio 0.49 on the case path shifted back one week.* +1 ← observed cases 10-04 … 10-10 (375) plus forecast day 1 (65.0 × 0.997793 = 64.86) = 439.86 → **215.53**. +2 ← forecast days 2–8 = 511.05 − 64.86 = 446.19 → **218.63**. +3 ← days 9–15 = 432.85 → **212.10**. +4 ← days 16–22 = 422.60 → **207.07**. Total **853.3**.

The three bracket 853–877. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment here):

+1 = (248.35 + 251.59 + 107.77)/2.5 = 607.71/2.5 = **243.1**; +2 = (210.01 + 213.10 + 109.32)/2.5 = 532.43/2.5 = **213.0**; +3 = (204.73 + 208.05 + 106.05)/2.5 = 518.83/2.5 = **207.5**; +4 = (199.96 + 203.88 + 103.54)/2.5 = 507.38/2.5 = **203.0**.

**Death medians (new): 243 / 213 / 208 / 203** (total **867**). **Cumulative:** 4336 → **4579** → **4792** → **5000** → **5203**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **243** | 4579 | 243/511 = 0.476 | 4579/9489 = 0.4826 |
| +2 | **213** | 4792 | 213/433 = 0.492 | 4792/9922 = 0.4830 |
| +3 | **208** | 5000 | 208/423 = 0.492 | 5000/10345 = 0.4833 |
| +4 | **203** | 5203 | 203/414 = 0.490 | 5203/10759 = 0.4836 |

Implied same-window ratios 0.476–0.492 straddle the six-week mean (0.4886) and the freshest 8-/14-day aggregates (0.4776/0.4775); the lower +1 value comes from method C, which uses the observed 10-04 … 10-10 case block (375) rather than the model level. Implied cumulative CFR is essentially flat, 0.4826 → 0.4836 over the month, and stays far below the 0.648 resolved-outcome ratio.

Weekly-equivalent new deaths: 243 × 7/8 = 212.6 (against 235 observed in the last complete week), then 213, 208, 203 → geometric mean over the four weeks = (203/235)^(1/4) = e^(−0.146242/4) = **0.9641**/week. **Floor sanity:** the +1 median needs 243 deaths in 8 days = 30.4/day, against 33.57/day over the last complete week, 31.07/day over 14 and 30.33/day over 21 — i.e. "hold roughly at the three-week rate". **Capacity sanity:** the whole 29-day median death total (867) is well under the ~1481 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus week-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-decline multiplier, both applying to *all four* windows, plus (iii) an independent week-specific shock. The dominant uncertainties — where the current rate really is (last week's λ₀ was 6% off in logs, the week before 13%) and how fast the trend actually runs (structural estimates span 0.929–1.025, regression CI [0.858, 1.034]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the week-specific component is large here (innovation sd 0.186) and, per §5.2, is *negatively* autocorrelated at lag 1 (r₁ = −0.29), which argues against ρ = 1.

The practical consequence, stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = 1.000, √3.7/2 = 0.962, √8.1/3 = 0.949, √14.2/4 = 0.942 for h = 1…4. Per-window one-sd spreads here are close to equal (cases 511 × 0.198 = 101, 433 × 0.225 = 97, 423 × 0.246 = 104, 414 × 0.270 = 112; deaths 52, 52, 55, 59), so I use **shrink factors 1.00 / 0.96 / 0.95 / 0.94**.

Worked example (cases, lo90): per-window deviations from the median are −135, −128, −134, −142; running sums −135, −263, −397, −539; shrunk by 1.00/0.96/0.95/0.94 → −135, −252, −377, −507; added to the median cumulatives 9489, 9922, 10345, 10759 → **9354, 9670, 9968, 10252**. Every cumulative cell in the CSV is built this way.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (introduced last round and retained; see §3, diagnosis 1) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are therefore **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ (which fixes the 90% band).** Two independent derivations:

- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.1405 (cases), n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (09-21.5) to each horizon's window end (26.5, 33.5, 40.5, 47.5 days = 3.786, 4.786, 5.786, 6.786 weeks): √-factors 1.40917, 1.57340, 1.75491, 1.94886 → **0.1980, 0.2211, 0.2466, 0.2738**.
- *Variance decomposition.* Week-specific noise 0.1861 (× √(7/8) = 0.1741 for the 8-day +1 window); λ₀ level uncertainty ≈ 0.08 (common to all horizons; the realised level error was 0.062 in logs last round, 0.13 the round before); trend uncertainty ≈ 0.040/week (between the regression slope SE 0.0336 and the ≈0.0475 log-sd of the four structural estimates) × weeks from anchor to window mid-point (0.643, 1.714, 2.714, 3.714) = 0.026, 0.069, 0.109, 0.149. Root-sum-square → **0.1933, 0.2139, 0.2298, 0.2512**. This grows slowly because the week-noise term dominates and, per §5.2, does not compound.

The midpoints are 0.1957, 0.2175, 0.2382, 0.2625. I take values just above them: **cases base σ = 0.198 / 0.225 / 0.246 / 0.270** (last round: 0.200 / 0.235 / 0.258 / 0.283 — a ~5% trim, matching the ~8% fall in both residual-sd estimates, but no more, because the anchor now rests on parser rather than curated data). Deaths are scaled by 1.08 of the case values (innovation-sd ratio 0.2065/0.1861 = 1.110, damped slightly because the death path is partly pinned by the stable death:case ratio): **deaths base σ = 0.214 / 0.243 / 0.266 / 0.292**.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12):

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.187 | 0.209 | 0.202 | 0.226 |
| +2 | 0.213 | 0.238 | 0.230 | 0.257 |
| +3 | 0.232 | 0.260 | 0.251 | 0.281 |
| +4 | 0.255 | 0.286 | 0.276 | 0.309 |

Why these, and why they grow:

1. **Trend direction is two-sided at the 95% level.** The case regression CI is [0.8584, 1.0340] and the death CI [0.8458, 1.0609]; both contain 1.0 comfortably. The four case structural estimates span 0.929–1.025.
2. **Both tails are genuinely open.** Upside: the 67-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five entries in `outdated_INSP_reports.csv`); isolation occupancy up 16% off its trough; and the matched-window momentum reading is 1.04–1.27. Downside: four of the nine recent weeks fell 0.75–0.85 on the prior week; the 6-week fit is 0.942; recoveries fell from 180 to 125 per week; and the anchor's final two days are unconfirmed parser output. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term.** The 90% width of case `new` runs 345 → 335 → 360 → 391 in absolute counts but **0.675 → 0.774 → 0.851 → 0.944** as a fraction of the median, strictly increasing. Per-day, the case 90% widths are 43.1, 47.9, 51.4, 55.9 — also increasing. The +1 absolute width is largest only because its window is 8 days.

Worked example (+1 cases, median 511, σ_L = 0.187, σ_R = 0.209): lo90 = 511 × e^(−1.6449 × 0.187) = 511 × e^(−0.3075963) = 511 × 0.735212 = 375.7 → **376**; lo50 = 511 × e^(−0.762185 × 0.187) = 511 × e^(−0.1425286) = 511 × 0.867164 = 443.1 → **443**; hi50 = 511 × e^(+0.762185 × 0.209) = 511 × e^(0.1592967) = 511 × 1.172686 = 599.2 → **599**; hi90 = 511 × e^(1.6449 × 0.209) = 511 × e^(0.3437841) = 511 × 1.410274 = 720.6 → **721**. Every other `new` cell in the CSV is the same operation with the horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 376** over 8 days = 47.0/day, weekly-equivalent 329 = 0.70 of the last observed week. That is the "the dip resumes and deepens" corner — below everything observed except the 375 week itself.
- **+1 cases hi90 = 721** over 8 days = 90.1/day, weekly-equivalent 631 — above every weekly total in the series (max 615, week to 08-21). The backlog-release / report-revision / genuine-re-acceleration corner.
- **+4 cases lo90 = 272/week = 38.9/day**, −40% on the anchor rate: a sustained ≈0.86/week decline for four straight weeks.
- **+4 cases hi90 = 663/week = 94.7/day**, +46% on the anchor rate: the plateau turns into renewed growth and the curve exceeds its August peak. Given the series produced 615 in the week to 08-21 and has just risen 375 → 472 in two weeks, this is a live 5%-tail scenario, not a fantasy.
- **+1 deaths lo90 = 174** over 8 days = 21.8/day, below every multi-day death rate observed since early August (lowest 30.33/day over 21 days) though above the lowest single days (+19 on 09-25, +21 on 10-10). A genuine floor, kept non-trivially above zero by the ~1481 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 337/week = 48.1/day**, a half above the current rate — the "deaths stall or rebound while cases fall" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 5651 / hi90 cases 11597 = 0.4873; median 5203/10759 = 0.4836; lo90 4940/10252 = 0.4819. All near the ~0.485 incremental ratio and far below the 0.648 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 5651 − 4336 = **1315**, against ~1481 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 345, 335, 360, 391 · 50%: 156, 151, 162, 174
- cases cumulative — 90%: 345, 652, 988, 1345 · 50%: 156, 295, 446, 605
- deaths new — 90%: 178, 179, 192, 208 · 50%: 81, 80, 86, 93
- deaths cumulative — 90%: 178, 343, 522, 711 · 50%: 81, 154, 235, 319

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip slightly from +1 to +2 in absolute terms only because the +1 window is 8 days and its median is larger; per-day and as a fraction of the median they increase monotonically (cases 90% width / median: 0.675, 0.774, 0.851, 0.944).

Comparison with last week, like for like: the +4 cases `new` 90% width moves 352 → **391** and the 50% width 156 → **174** — wider in absolute terms purely because the median is higher (414 vs 355); as a fraction of the median the 90% width *narrows* from 0.99 to 0.944, which is the deliberate ~5% trim.

---

## 8. Key assumptions and limitations

1. **The central path is a flat-to-very-mildly-declining plateau: weekly ratios 0.97 / 0.97 / 0.98 / 0.98, geometric mean 0.975/week** — up from last week's 0.945. The evidence: Sat–Fri weekly case totals 549, 615, 487, 577, 591, 501, 375, 453, **472**; a 9-week endpoint trend of 0.9813/week; a 4-week log-linear fit of **1.001**; a 6-week fit of 0.9420 with 95% CI [0.858, 1.034]; fortnight blocks at **1.0251** (the 14-day rate 65.07/day now exceeds the 28-day rate 63.50/day); and the four-estimate structural mean of **0.9742**.
2. **λ₀ = 65.0 cases/day and λ_D = 32.0 deaths/day at 2026-10-10**, each constructed as 0.5 × (last complete Sat–Fri week) + 0.3 × (14-day) + 0.2 × (21-day): cases 0.5 × 67.43 + 0.3 × 65.07 + 0.2 × 62.19 = 65.67 → 65.0; deaths 0.5 × 33.57 + 0.3 × 31.07 + 0.2 × 30.33 = 32.17 → 32.0. The rounding down respects the 62.5/day reading of the last 4–6 days. Internal check: λ_D/λ₀ = 0.4923, on the observed death:case ratio.
3. **The prior round scored ≈65th percentile on cases and ≈57th on deaths** (best estimates at 10-11: cases `new` ≈ 596 vs a median of 542; deaths ≈ 284 vs 272) — the first outturn inside the central 50% band in three rounds, and the tenth consecutive one inside the 90% band. One of those nine days (10-11) is estimated rather than observed; the eight observed days alone already ran 11% above the pro-rata median, so the sign and rough size of the miss do not depend on the imputation. **What changed:** the ratio path up from 0.945 to 0.975; λ₀ up from 63.0 to 65.0; widths trimmed ~5%; weekly alignment switched to Sat–Fri.
4. **The anti-whipsaw rule is retained and now cuts upward.** The weekly log-innovations have lag-1 autocorrelation **r₁ = −0.294** (eight observations), so a dip tends to be followed by a rebound and vice versa. I therefore do not extrapolate the newest week in either direction: the central ratio is the structural mean (0.974), not the momentum reading (1.04–1.27) and not the 6-week fit (0.942). This rests on eight data points and could itself be noise; it is applied only to shrink the level estimate and to choose the structural mean over momentum, not to impose any oscillation on the forecast path.
5. **The flattening of the decline (0.97 → 0.98) is a secondary judgement call.** It rests on the monotone shallowing of the estimated slope with window length (3-week blocks 0.929 → 4-week blocks 0.942 → 9-week trend 0.981 → last-4-week fit 1.001), the 16% rebound in isolation occupancy, and general long-tail behaviour in declining Ebola outbreaks. Its effect is small: a flat 0.975/week would give a +4 median of 408 rather than 414.
6. **Data quality regressed this run, and this is priced into width, not level.** The curated GitHub CSVs were not re-downloaded and stop at 2026-10-06 (8728 / 4205); 10-09 (8914 / 4315) and 10-10 (8978 / 4336) come from the INSP SitRep parser via the metadata's `insp_gap_fallbacks` / `insp_fallback` entries, and the same parser produced the nonsense values "4" and "2" on 10-01, 10-04, 10-05, 10-06, 10-07 and 10-08. The 10-07/10-08 rows were correctly left blank in the combined file; 10-03 has no row at all. **No value was interpolated across any gap**; every rate is a gap-immune difference of two observed cumulative endpoints.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.486 → 0.483 on the case medians → 863; (B) direct death-series extrapolation at 0.97/0.97/0.98/0.98 from 224/week → 877; (C) the 1-week-lagged ratio 0.49 on the case path shifted back a week → 853. Weighted 1/1/0.5 → **243 / 213 / 208 / 203**.
8. **The same-window death:case ratio is stable at ~0.485 and the forecast sits on it (0.476–0.492).** Observed over six Sat–Fri weeks: 0.471, 0.513, 0.477, 0.469, 0.503, **0.498**; aggregates 0.478 (8 d), 0.478 (14 d), 0.488 (21 d), 0.484 (28 d). Weekly deaths are not capped by weekly new cases: **2286 confirmed cases were unresolved at 10-10, owing ≈ 1481 further deaths** at the observed 0.648 resolved-outcome ratio — well above the 867 the whole 29-day median path requires.
9. **No backlog dump and no weekday artefact explains the plateau.** The largest single observed day in the last 30 is +78; the 2-day 10-03/10-04 block (161) and the 3-day 10-06 → 10-09 block (186) are both within the normal per-day range (80.5 and 62.0/day); there is no level shift in the weekday pattern. The rebound off the 375 week is distributed across all days.
10. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the plateau, or of the late-September dip and its reversal; (b) whether the dip was a true incidence trough or a reporting lull later made up; (c) anything about suspected cases or the investigation pool after 2026-08-04; (d) whether the 10-06 isolation spike to 1066 is real.
11. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval (1345 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1431) but far wider than a single window's.
12. **The +1 window is 8 days (2026-10-11 … 2026-10-18), not 7,** because the anchor falls on a Saturday. Handled explicitly in every rate integration; the weekly-equivalents of the +1 medians are 511 × 7/8 = 447 cases and 243 × 7/8 = 213 deaths.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-10-11 … 2026-10-18) and clean **7-day** weeks at +2/+3/+4; `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 283. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 8978 + (376, 398, 415, 430, 443, 457, 470, 483, 497, 511, 527, 544, 561, 580, 599, 620, 644, 675, 721) = (9354, 9376, 9393, 9408, 9421, 9435, 9448, 9461, 9475, 9489, 9505, 9522, 9539, 9558, 9577, 9598, 9622, 9653, 9699) ✔. Deaths: 4336 + (174, 186, 194, 202, 208, 215, 222, 229, 236, 243, 251, 260, 269, 278, 289, 300, 312, 328, 352) = (4510, 4522, 4530, 4538, 4544, 4551, 4558, 4565, 4572, 4579, 4587, 4596, 4605, 4614, 4625, 4636, 4648, 4664, 4688) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 9354 > 8978; the minimum death cumulative is 4510 > 4336. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 9354 → 9670 → 9968 → 10252, cases median 9489 → 9922 → 10345 → 10759, cases hi90 9699 → 10322 → 10956 → 11597; deaths lo90 4510 → 4661 → 4804 → 4940, deaths median 4579 → 4792 → 5000 → 5203, deaths hi90 4688 → 5004 → 5326 → 5651. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 8978 + 511 + 433 + 423 + 414 = **10759** ✔; deaths 4336 + 243 + 213 + 208 + 203 = **5203** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-10-18 / 10-25 / 11-01 / 11-08, all strictly after forecast_date 2026-10-13, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-10-06_v2.csv` / `reasoning/2026-10-06_numbers-forecast_v2.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
