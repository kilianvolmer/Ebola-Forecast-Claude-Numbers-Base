# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-10-20 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-10-20T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-10-20.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-10-13.csv` + `reasoning/2026-10-13_numbers-forecast.md` — scored in §3, used as a prior, not copied.

**Headline: the plateau held and tilted slightly up; the decline assumption is retired almost entirely.** The file now runs to **2026-10-18**, a Sunday, which for the first time in six rounds puts the anchor on the same weekday as the horizons: **all four `new` windows are clean 7-day Mon–Sun weeks, and the +1 bridging interval is exactly 7 days**. Mon–Sun weekly confirmed-case totals now read **640 · 563 · 516 · 586 · 572 · 475 · 383 · 487 · 463 · 486**; the last three (487, 463, 486) are dead flat, and the trailing-7 trace over the last 16 days (453 → 486) never leaves the 463–504 band. Last round's 0.975/week path was again too steep and λ₀ (65.0/day) again too low — the realised 8-day rate was **71.75/day** and the outturn landed at the **≈68th percentile** on cases, **≈63rd** on deaths. **The correction this round: λ₀ 65.0 → 68.5 cases/day, λ_D 32.0 → 32.0 deaths/day (unchanged), and the weekly ratio path 0.975 → a constant 0.99/week** — with intervals trimmed ~5–10% because the Mon–Sun alignment is measurably less noisy and the +1 window is 7 days rather than 8.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-10-18** (150 data rows); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor confirmation; curated-vs-fallback status; identification of the 10-07/10-08 mis-parses and of the 10-15/10-17/10-18 fallback rows |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). Unchanged since last round — no new republication. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Read in full again. Contains **no case or death counts and no intervention data**. Every layer is static or ends before/early in the outbreak (OSRM static 2026-03; cross-border static; IDP ends 2025-12-22; Flowminder OD snapshot 2026-03/04; short-trip cohorts end 2026-06-08). Nothing here can inform the October trend, so no mobility figure enters the forecast |
| `forecasts/numbers/2026-10-13.csv`, `reasoning/2026-10-13_numbers-forecast.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV, and §1.1 states where I read the metadata differently.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### 1.1 Data-quality notes taken from the files themselves

1. **Provenance improved this week, but the last two days are still parser output.** The metadata shows the curated GitHub CSVs with `downloaded_this_run: true`, `used_local_cache: false`, `latest_date: 2026-10-16` (cases **9415**, deaths **4536**). The two rows after that come from the INSP SitRep parser: `insp_gap_fallbacks` for 10-17 (SitRep N°156: 9455 / 4561) and `insp_fallback` for 10-18 (SitRep N°157: 9552 / 4602). Last round the curated series stopped **four** days short of the anchor; this round it stops **two** days short, and 10-15 (N°154: 9348 / 4510) is also a logged fallback that the curated series has since corroborated at the same value. Both fallback values are monotone, mutually consistent and give ordinary increments. This is a modest width argument (§7.2), not a level argument.
2. **The 10-07 and 10-08 parser rows remain garbage and remain correctly dropped.** The metadata records `national_cumulative_confirmed_cases: "4"` and `..._deaths: "2"` for both dates — the same wrong-grid-cell failure logged for 10-01, 10-04, 10-05 and 10-06, where the curated values were retained. The combined CSV leaves cases and deaths **blank** on 10-07 and 10-08 while keeping `recovered` (2292, 2320) and `isolation` (980, 950). **No value is interpolated across these days**; every rate below is a gap-immune difference of two *observed* cumulative endpoints. Note that this failure mode has **not recurred** since 10-08: the parser values for 10-11 (9066 vs curated 9065, `github_retained`), 10-15, 10-17 and 10-18 are all sensible.
3. **2026-10-03 still has no row at all.** It is never used as a rate endpoint. The 10-02 → 10-04 step remains a two-day block (cases +161, deaths +68).
4. **The gap structure no longer bites.** All eleven Sundays from 08-09 to 10-18 are present in the file, so **Mon–Sun weeks are intact back to 2026-08-10** and every weekly total below is an exact cumulative difference at two Sunday endpoints. This is why I switch the alignment again this round (see §4) — and it is a genuine improvement, not a convenience: the anchor itself is a Sunday, so the weekly grid, the anchor and all four horizons line up exactly.
5. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single observed day in the last 30 is **+97** (Sun 10-18), paired with the lowest (**+40**, Sat 10-17); the two together are 137 over two days = 68.5/day, i.e. a Saturday→Sunday reporting shift, not new signal. The 08-05 row (cases "1", deaths "850") remains a mis-parsed grid and is excluded from every rate window.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification (independent, by day-of-year).** 2026 is not a leap year. Cumulative day-of-year at month start: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So Oct d → doy 273 + d; Nov d → doy 304 + d. The weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-18 → doy 291; 291 − 209 = 82; 82 mod 7 = 5 → Tue + 5 = **Sunday** (anchor).
- 2026-10-20 → doy 293; 84 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-10-25 → doy 298; 89 mod 7 = 5 → **Sunday** ✔
- 2026-11-01 → doy 305; 96 mod 7 = 5 → **Sunday** ✔
- 2026-11-08 → doy 312; 103 mod 7 = 5 → **Sunday** ✔
- 2026-11-15 → doy 319; 110 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-10-25, 11-01, 11-08, 11-15** ✔ (matching the contract, verified independently). 2026-10-18 is a Sunday but is **before** forecast_date, so it drops out of the horizon set; it was last round's +1 and is scored in §3.

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-18** (Sun) | **9552** | **4602** | `DRC_numerical_data_daily.csv` last row; corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-10-18 (SitRep N°157), `values` = cases 9552, deaths 4602, recovered 2550, isolation 937 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both. The curated GitHub series stops at 10-16 (9415 / 4536); the anchor rests on parser output for 10-17 and 10-18 (§1.1 note 1).

**`days_from_anchor`** (doy subtraction from 291): 298 − 291 = **7**; 305 − 291 = **14**; 312 − 291 = **21**; 319 − 291 = **28**.

So **every window in this round is a clean 7-day week**, including the +1 bridging interval (2026-10-19 … 2026-10-25 inclusive). This is the first round since 2026-09-15 in which the +1 `new` figure is directly comparable with +2…+4; no 7/8 rescaling is needed anywhere.

---

## 3. Scoring the 2026-10-13 forecast — ≈68th percentile on cases, ≈63rd on deaths

The prior +1 horizon was **2026-10-18**, over the 8-day window 10-11 … 10-18. It is now **fully observed** (no imputation needed this time, unlike last round).

- **Observed cases, 10-11 … 10-18:** 9552 − 8978 = **574**. **Observed deaths:** 4602 − 4336 = **266**. Cumulative outturns: **9552** and **4602**.

| Prior +1 target (2026-10-18) | lo90 | lo50 | median | hi50 | hi90 | **observed** | percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new (8 d) | 376 | 443 | **511** | 599 | 721 | **574** | ≈ **68th** |
| DRC deaths new (8 d) | 174 | 208 | **243** | 289 | 352 | **266** | ≈ **63rd** |
| DRC cases cumulative | 9354 | 9421 | **9489** | 9577 | 9699 | **9552** | ≈ **68th** |
| DRC deaths cumulative | 4510 | 4544 | **4579** | 4625 | 4688 | **4602** | ≈ **63rd** |

Percentile arithmetic: cases 574 lies between hi30 = 561 (65th) and hi40 = 580 (70th); (574 − 561)/(580 − 561) = 13/19 = 0.684 → 65 + 0.684 × 5 = **68.4th**. Deaths 266 lies between hi20 = 260 (60th) and hi30 = 269 (65th); (266 − 260)/(269 − 260) = 6/9 = 0.667 → 60 + 0.667 × 5 = **63.3rd**. The cumulative rows give identical percentiles because at +1 cumulative = anchor + new at every quantile (9552 − 8978 = 574; 4602 − 4336 = 266). The 90% band contained both — **eleven rounds running** — and for the second round running the outturn fell **inside** the central 50% band.

**Diagnosis.**

1. **Level, again too low, and by more than last time.** λ₀ was set at 65.0 cases/day; the realised 8-day rate was 574/8 = **71.75/day**, a log error of ln(71.75/65.0) = ln(1.103846) = **+0.0988** (last round: +0.0616; the round before: +0.13). λ_D was 32.0/day against a realised 266/8 = 33.25/day, log error ln(1.039063) = **+0.0383** (last round +0.038). The case-level call has now run low five times in seven rounds, and the *mechanism* is identifiable: in each round I blended the windows and then **rounded λ₀ down** to respect a low short-window reading. That short-window reading (62.5/day on 10-04…10-10) was itself the artefact of a gap-truncated Mon–Sat block.
2. **The ratio path was too steep.** The 0.975/week path implied a +1 weekly-equivalent of 447 against a last-observed week of 472. The realised Mon–Sun week-on-week ratio was 486/463 = **1.0497**, and the 7-day rate at the anchor (69.43/day) now exceeds the 28-day rate (64.96/day) by 6.9%.
3. **Width was about right, maybe slightly wide in the middle.** Case percentile history across the ten scored rounds: ~87th, ~20th, ~12th, ~84th, ~61st, ~6th, ~11th, ~82nd, ~65th, **~68th**. Mean = 496/10 = **49.6** — unbiased on average. Six of ten fell outside the central 50% band (expected 5.0 — now essentially nominal, versus 6-of-9 last round), and **none** of eleven fell outside the 90% band (expected ~1.1). The φ shoulder-fattening introduced two rounds ago has done its job; I keep it unchanged.

**What I changed as a result.**

1. **λ₀ 65.0 → 68.5 cases/day**, taken from the three-window blend (68.73, §5.3) with **no downward rounding** — the explicit reversal of the error diagnosed above. λ_D stays at **32.0 deaths/day**, because the death blend genuinely lands there (31.97) and the death level error was small.
2. **Weekly ratio path 0.97/0.97/0.98/0.98 → a constant 0.99/0.99/0.99/0.99** (geometric mean 0.975 → **0.99**/week). This is a move to a position between the six-estimate structural mean (**1.009**) and the 10-week endpoint trend (**0.970**), *not* to the momentum reading (1.0497), which I continue to refuse to extrapolate.
3. **Alignment switched from Sat–Fri to Mon–Sun**, because the anchor is now a Sunday and all eleven Sunday endpoints back to 08-09 are present (§1.1 note 4). This also removes the 8-day +1 window.
4. **Widths trimmed ~5–10%** (cases base σ 0.198/0.225/0.246/0.270 → **0.188/0.203/0.223/0.246**), tracking (i) the lower weekly innovation sd under the Mon–Sun alignment (0.1861 → **0.1483**), (ii) the lower 6-week regression residual sd (0.1405 → **0.1384**), and (iii) the +1 window shrinking from 8 days to 7. Not trimmed further, because the anchor still rests on two days of parser output.
5. **Death width scaling flipped: deaths σ 1.08 × cases → 0.95 × cases.** Under Mon–Sun alignment the death innovation sd (0.1290) is *below* the case one (0.1483), and the death regression residual sd (0.1296) is below the case one (0.1384). Ratios 0.870 and 0.936 → mean 0.903, damped toward 1 at **0.95** because these are 9–10-point estimates.
6. **The death:case ratio drifts down slightly rather than up:** 0.475 → 0.472 (was 0.486 → 0.483), tracking the observed fall (§6).
7. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics are gap-immune cumulative differences; the φ shoulder factor, the right-skew ratio σ_R/σ_L = 1.12, and the between-horizon shrink (ρ ≈ 0.85) are unchanged; no turning point is imposed.

---

## 4. The data window used

**Daily flow, 10-10 → 10-18** (curated GitHub through 10-16, parser for 10-17/10-18):

| date | wkday | cases | Δ | deaths | Δ |
|---|---|---|---|---|---|
| 10-10 | Sat | 8978 | — | 4336 | — |
| 10-11 | Sun | 9066 | +88 | 4381 | +45 |
| 10-12 | Mon | 9144 | +78 | 4410 | +29 |
| 10-13 | Tue | 9212 | +68 | 4441 | +31 |
| 10-14 | Wed | 9277 | +65 | 4478 | +37 |
| 10-15 | Thu | 9348 | +71 | 4510 | +32 |
| 10-16 | Fri | 9415 | +67 | 4536 | +26 |
| 10-17 | Sat | 9455 | +40 | 4561 | +25 |
| **10-18** | **Sun** | **9552** | **+97** | **4602** | **+41** |

Increment check: 88+78+68+65+71+67+40+97 = **574** = 9552 − 8978 ✔; deaths 45+29+31+37+32+26+25+41 = **266** = 4602 − 4336 ✔.

**Complete Mon–Sun weekly totals** (exact cumulative differences at Sunday endpoints; Sunday values 08-09 4381/2011, 08-16 5021/2378, 08-23 5584/2680, 08-30 6100/2950, 09-06 6686/3226, 09-13 7258/3510, 09-20 7733/3732, 09-27 8116/3924, 10-04 8603/4148, 10-11 9066/4381, 10-18 9552/4602):

| week (Mon–Sun) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-10 → 08-16 | 640 | — | 367 | — | 0.573 |
| 08-17 → 08-23 | 563 | 0.880 | 302 | 0.823 | 0.536 |
| 08-24 → 08-30 | 516 | 0.917 | 270 | 0.894 | 0.523 |
| 08-31 → 09-06 | 586 | 1.136 | 276 | 1.022 | 0.471 |
| 09-07 → 09-13 | 572 | 0.976 | 284 | 1.029 | 0.497 |
| 09-14 → 09-20 | 475 | 0.830 | 222 | 0.782 | 0.467 |
| 09-21 → 09-27 | 383 | 0.806 | 192 | 0.865 | 0.501 |
| 09-28 → 10-04 | 487 | 1.272 | 224 | 1.167 | 0.460 |
| 10-05 → 10-11 | 463 | 0.951 | 233 | 1.040 | 0.503 |
| **10-12 → 10-18** | **486** | **1.050** | **221** | **0.948** | **0.455** |

Over ten weeks the net is 640 → 486: ln(486/640) = ln 0.759375 = −0.275260; /9 = −0.030584 → e^ = **0.9699/week**.

**Trailing-7-day totals**, V(d) − V(d−7), computed only where both endpoints exist:

| ending | 10-02 | 10-04 | 10-05 | 10-06 | 10-09 | 10-11 | 10-12 | 10-13 | 10-16 | 10-17 | 10-18 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cases | 453 | 487 | 494 | 504 | 472 | 463 | 479 | 484 | 501 | 477 | **486** |
| deaths | 228 | 224 | 224 | 223 | 235 | 233 | 232 | 236 | 221 | 225 | **221** |

(e.g. 10-18: 9552 − 9066 = 486 and 4602 − 4381 = 221; 10-16: 9415 − 8914 = 501 and 4536 − 4315 = 221; 10-13: 9212 − 8728 = 484 and 4441 − 4205 = 236.) Over sixteen days the case trace moves 453 → 486 and never leaves **463–504**; deaths never leave **221–236**. **This is a plateau that has now persisted for a month, and it is the central fact of this round.**

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

Mon–Sun weeks against the identically-aligned week before: 486/463 = **1.0497** (10-18), 463/487 = **0.9507** (10-11), 487/383 = **1.2715** (10-04, inflated because its comparison week is the 383 dip). 14-day matched: 10-05→10-18 = 949 vs 09-21→10-04 = 870 → 1.0908 over a fortnight → **1.0444/week**. **The momentum reading is not the central call** — extrapolating the newest ratio is exactly what produced the 09-15 → 09-29 whipsaw. It enters only as the upper reference point.

### 5.2 Longer windows, regressions, and the noise structure

- **Fortnight blocks (gap-immune).** 09-21 → 10-04 (14 d): 8603 − 7733 = 870 → 62.14/day. 10-05 → 10-18 (14 d): 9552 − 8603 = 949 → 67.79/day. Ratio 949/870 = 1.090805; ln = 0.086916; /2 = 0.043458 → e^ = **1.0444**/week.
- **Three-week blocks.** 09-07 → 09-27 (21 d): 8116 − 6686 = 1430. 09-28 → 10-18 (21 d): 9552 − 8116 = 1436. Ratio 1.004196; ln = 0.004187; /3 = 0.001396 → **1.0014**/week.
- **Four-week blocks.** 08-24 → 09-20 (28 d): 7733 − 5584 = 2149. 09-21 → 10-18 (28 d): 1819. Ratio 1819/2149 = 0.846440; ln = −0.166716; /4 = −0.041679 → **0.9592**/week.
- **Rate levels ending at the anchor.** 28-day 1819/28 = 64.96/day; 21-day 1436/21 = 68.38; 14-day 949/14 = 67.79; 7-day 486/7 = **69.43**. The 7-day now exceeds the 28-day by 6.9% — the second consecutive round of this crossover.
- **6-week log-linear regression** on the Mon–Sun totals (572, 475, 383, 487, 463, 486), t = 0…5. ln = 6.349139, 6.163315, 5.948035, 6.188264, 6.137726, 6.186208; Σ = 36.972687, mean = **6.162115**; Σ(t−2.5)² = 17.5. Deviations +0.187024, +0.001200, −0.214080, +0.026149, −0.024389, +0.024093 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.467560 − 0.001800 + 0.107040 + 0.013075 − 0.036584 + 0.060233 = **−0.325596**; slope = −0.325596/17.5 = **−0.0186055** → weekly ratio e^(−0.0186055) = **0.9816**.
- **Regression residual sd.** Residuals +0.140510, −0.026708, −0.223383, +0.035452, +0.003519, +0.070607 (Σ ≈ 0 ✔); Σr² = 0.019743 + 0.000713 + 0.049900 + 0.001257 + 0.000012 + 0.004985 = **0.076610**; /4 = 0.019153 → **sd = 0.1384/week** (0.1405 last run). Slope SE = 0.1384/√17.5 = 0.1384/4.18330 = 0.033084; t₄ = 2.776 → ±0.091841 → slope CI [−0.110447, +0.073236] → **weekly-ratio 95% CI [0.8954, 1.0760]**, comfortably containing 1.0.
- **5-week regression** (475, 383, 487, 463, 486): mean 6.124710; Σ(t−2)² = 10; Σ(t−2)·dev = −0.077210 + 0.176675 + 0 + 0.013016 + 0.122996 = 0.235477; slope +0.0235477 → **1.0238**/week.
- **4-week regression** (383, 487, 463, 486): mean 6.115058; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = 0.250535 − 0.036603 + 0.011334 + 0.106725 = 0.331991; slope +0.0663982 → **1.0687**/week (dominated by the 383 dip at t = 0).
- **3-week regression** (487, 463, 486): mean 6.170733; Σ(t−1)·dev = −0.017531 − 0.021453 = −0.002056; /2 → slope −0.001028 → **0.9990**/week — dead flat.
- **10-week endpoint trend.** (486/640)^(1/9) = **0.9699**/week.

**Noise structure.** The nine week-to-week log changes of the Mon–Sun case series are −0.128188, −0.087174, +0.127213, −0.024180, −0.185824, −0.215280, +0.240229, −0.050536, +0.048481. Mean = −0.275259/9 = **−0.0305843** (= the 0.9699/week trend ✔). Deviations give Σd² = **0.175871**; /8 → **innovation sd = 0.1483 per week** (0.1861 under the old Sat–Fri alignment — the Mon–Sun grid is genuinely smoother, because it never splits the Sat→Sun reporting shift seen on 10-17/10-18). Lag-1 autocovariance = −0.031717/8 = −0.0039646, so **r₁ = −0.0039646/0.021984 = −0.180** (was −0.294). Mean reversion persists but keeps weakening. Two consequences, both used below: (i) shrink the newest week toward a longer average rather than extrapolate it; (ii) multi-week-ahead uncertainty grows slower than a random walk.

**Synthesis.** Six structurally distinct estimates: 6-week fit **0.9816**, 4-week fit **1.0687**, 3-week fit **0.9990**, fortnight blocks **1.0444**, 3-week blocks **1.0014**, 4-week blocks **0.9592**. Simple mean = 6.0543/6 = **1.0091**. Log-sd of the six = **0.0399**. 10-week endpoint trend **0.9699**. Momentum **1.0497**.

**Central call: a constant weekly ratio of 0.99** (geometric mean 0.99/week; the +1.5pp move from last round's 0.975). Three judgement calls, each named:

1. **The central ratio sits between the six-estimate structural mean (1.009) and the 10-week endpoint trend (0.970), nearer the former.** The structural mean has crossed above 1.0 for the first time in this series, but two of its six members (the 4-week fit 1.069 and the fortnight blocks 1.044) start from the 383 dip week and are mechanically inflated by it; the three estimates that avoid the dip entirely (3-week fit 0.999, 3-week blocks 1.001, 6-week fit 0.982) average **0.994**. The 10-week endpoint trend (0.970) says the month-on-month decline was real. 0.99 is the honest midpoint, and it is deliberately **not** the momentum reading (1.0497): with r₁ = −0.18 on weekly innovations I will not extrapolate the newest ratio in either direction. This is the same anti-whipsaw rule as the last four rounds.
2. **The path is constant, not flattening.** Last round I used a 0.97 → 0.98 ramp on the grounds that the estimated slope shallowed monotonically with window length. **That pattern no longer holds** (3-week blocks 1.001, 4-week blocks 0.959, 6-week fit 0.982, 10-week trend 0.970 — non-monotone), so there is no evidence about curvature and I impose none. A constant ratio is the minimum-assumption choice.
3. **No turning point is imposed in either direction.** I do not assume re-acceleration, a floor, a plateau as a terminal state, or an end date. The plateau is carried forward with a whisper of decline, at the rate ten weeks of data support, with the uncertainty that ten noisy weeks warrant.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak (§1). I therefore cannot attribute the plateau — or the earlier decline — to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio and attributes it to nothing.

### 5.3 Level at the anchor (2026-10-18)

Endpoint-exact windows, all ending at the anchor (V(10-18) − V(10-18 − k)); every start date below exists in the file:

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 09-21 → 10-18 | 1819 | 64.96 |
| 21 | 09-28 → 10-18 | 1436 | 68.38 |
| 14 | 10-05 → 10-18 | 949 | 67.79 |
| 8 | 10-11 → 10-18 | 574 | 71.75 |
| **7** | **10-12 → 10-18 (Mon–Sun)** | **486** | **69.43** |
| 6 | 10-13 → 10-18 | 408 | 68.00 |
| 5 | 10-14 → 10-18 | 340 | 68.00 |
| 4 | 10-15 → 10-18 | 275 | 68.75 |
| 3 | 10-16 → 10-18 | 204 | 68.00 |
| 2 | 10-17 → 10-18 | 137 | 68.50 |

The short windows are now **remarkably consistent at 68.0–68.75/day** — unlike last round, when the gap-truncated short block read 62.5 and I wrongly let it pull λ₀ down.

**λ₀ = 68.5 cases/day = 479.5/week at 2026-10-18.** Construction (same blend as last round): 0.5 × 69.43 (last complete Mon–Sun week) + 0.3 × 67.79 (14-day) + 0.2 × 68.38 (21-day) = 34.715 + 20.337 + 13.676 = **68.73**, taken as **68.5** — a 0.3% trim only, and still above both the 14-day (67.79) and 21-day (68.38) readings, so unlike the last two rounds this is **not** a downward shade. Corroboration: the k = 2…6 windows all read 68.0–68.75.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — high and stable.** Weekly means: 09-21 … 09-27 = (839+885+893+848+828+773+817)/7 = 5883/7 = **840.4**; 09-28 … 10-04 (10-03 missing, six values 759, 851, 842, 869, 846, 896) = 5063/6 = **843.8**; 10-05 … 10-11 (890, 1066, 980, 950, 946, 945, 895) = 6672/7 = **953.1**; 10-12 … 10-18 (899, 903, 924, 916, 916, 925, 937) = 6420/7 = **917.1**. Occupancy stepped up ~13% in the week to 10-11 and has held near 920 since — well above the 822–844 trough of late September. Isolation occupancy leads confirmations (suspects enter isolation before being confirmed or discharged), so this independently supports a plateau rather than a renewed decline. It is one reason the central ratio moved up to 0.99.

**`national_cumulative_recovered_cases`:** 2418 (10-12) → 2550 (10-18); weekly 10-12 → 10-18 = 2550 − 2418 = **132** (18.9/day), against 2418 − 2269 = 149 the week before (21.3/day) and 125 the week before that. Recoveries lag confirmation by ~2–3 weeks, so this reflects late-September/early-October incidence (including the dip week), not the forecast window. No forecast quantity is derived from it except the resolved-outcome ratio in §6.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **75 days stale**. An unresolved investigation pool of that size against 9552 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, latest 2026-10-05 — unchanged this week. The anchor's final two days come from the parser, which failed badly (to "4"/"2") on six days in early October but has produced sensible values on every day since 10-09. Both are width arguments, not level arguments (§7.2).

### 5.5 Central path for cases — piecewise-exponential integration

λ₀ = **68.5 cases/day** at 10-18. Constant weekly ratio **0.99**, i.e. g = ln 0.99 = **−0.0100503** per week, applied continuously. 7/g = **−696.4967**.

Window integral over a full 7-day week from a boundary rate R: `R × (7/g)(e^g − 1) = R × (−696.4967)(−0.01) = R × 6.964967`.

Boundary rates: R(0) = 68.5000; R(7) = 67.8150; R(14) = 67.13685; R(21) = 66.46548.

- **+1 (days 1–7, 10-19 … 10-25):** 68.5000 × 6.964967 = **477.10 → 477**
- **+2 (days 8–14, 10-26 … 11-01):** 67.8150 × 6.964967 = **472.33 → 472** (= 477.10 × 0.99 ✔)
- **+3 (days 15–21, 11-02 … 11-08):** 67.13685 × 6.964967 = **467.61 → 468**
- **+4 (days 22–28, 11-09 … 11-15):** 66.46548 × 6.964967 = **462.93 → 463**

**Case medians (new): 477 / 472 / 468 / 463.** Total over the 28 days = 1879.97 ≈ **1880** (mean 67.1/day, against 68.5 at the anchor and 66.5 implied at day 28 — consistent ✔).
**Case medians (cumulative):** 9552 + 477 = **10029** → **10501** → **10969** → **11432**.

Midpoint cross-check (independent of the integration): +1 → 68.5 × 7 × e^(−0.0100503 × 3.5/7) = 479.5 × 0.994987 = 477.09 ✔; +4 → 479.5 × e^(−0.0100503 × 24.5/7) = 479.5 × 0.965501 = 462.96 ✔.

Against the last observed week (486): 477/486 = 0.981 at +1, then a flat 0.99 step each week; geometric mean over the four weeks from the last observed week = (463/486)^(1/4) = e^(−0.048481/4) = e^(−0.012120) = **0.9880**/week — slightly steeper than the stated 0.99 because λ₀ (68.5) sits just below the last week's rate (69.43).

**Scenario bracket over the 28-day horizon** (integrals from λ₀ = 68.5/day unless stated):

| scenario | new cases | cumulative at 11-15 |
|---|---|---|
| re-acceleration at the momentum ratio 1.0497/week from 69.43/day | ≈ 2232 | ≈ 11784 |
| flat at the last-week rate 69.43/day | 1944 | 11496 |
| flat at λ₀ = 68.5/day | 1918 | 11470 |
| **decline at 0.99/week (this forecast)** | **1880** | **11432** |
| decline at the 6-week fit 0.9816/week | ≈ 1849 | ≈ 11401 |
| decline at the 10-week trend 0.9699/week | ≈ 1806 | ≈ 11358 |
| last round's published ratio path (0.975/week from 65.0/day) | ≈ 1767 | ≈ 11319 |

The median sits in the middle of the bracket, just below "flat at λ₀".

### 5.6 Baseline benchmarking (required)

Four naive baselines built from the series alone, all on the Mon–Sun grid. Because the +1 window is exactly 7 days this round, **no length rescaling is needed** (had the anchor been a Saturday, each baseline's +1 value would be multiplied by 8/7).

| baseline | +1 | +2 | +3 | +4 | cum. at 11-15 |
|---|---|---|---|---|---|
| **B1** last weekly increment held constant (486) | 486 | 486 | 486 | 486 | 11496 |
| **B2** last week-on-week ratio (1.0497) continued from 486 | 510 | 536 | 562 | 590 | 11750 |
| **B3** 6-week log-linear fit continued (fitted 452.9 at t = 5, × 0.9816/wk) | 445 | 436 | 428 | 421 | 11282 |
| **B4** 4-week mean held constant (1819/4 = 454.75) | 455 | 455 | 455 | 455 | 11372 |
| **this forecast** | **477** | **472** | **468** | **463** | **11432** |

Why the published path should beat all four:

- **B1** ignores a decline that is real over any window longer than three weeks (4-week blocks 0.959, 10-week trend 0.970) and anchors on a single week whose innovations have r₁ = −0.18, i.e. are mean-reverting. My λ₀ is a three-window blend (variance ≈ halved relative to a single week) and my ratio is the damped structural mean, so I expect to beat B1 on average while remaining within ~2% of it at +1 (477 vs 486) where B1 is hardest to beat.
- **B2** compounds the newest ratio and reaches 590/week at +4, above every weekly total this outbreak has produced except the 640 week of mid-August. With r₁ < 0 this is the single most reliably wrong extrapolation available, and my refusal to chase momentum is exactly the lesson of the 09-15 → 09-29 whipsaw.
- **B3** and **B4** are both pinned to levels the curve has now left: B3's fitted value for the last week (452.9) is 7% below what was actually reported (486), and B4 averages in the 383 dip week, which the three subsequent weeks (487, 463, 486) have shown to be an outlier rather than a new level. My λ₀ reproduces the observed anchor-level rate to within 1.3%.
- The published forecast is additionally **probabilistic**: all four baselines are points. The interval construction (§7) has contained the outturn in the 90% band eleven rounds running and in the 50% band in each of the last two.

The same four baselines for deaths: B1 = 221 each (cum. 5486); B2 = 221 × 0.9485ⁿ = 210, 199, 189, 179 (cum. 5379); B3 (6-week fit, fitted 226.7 at t = 5, × 0.9731/wk) = 221, 215, 209, 203 (cum. 5450); B4 = 870/4 = 218 each (cum. 5474). The published death path (226/223/221/219, cum. 5491) sits just above B1 and B4, because λ_D is blended toward the slightly higher 14- and 21-day rates while the ratio path is only mildly declining.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 10-18:

| k | new deaths | per day |
|---|---|---|
| 28 | 4602 − 3732 = 870 | 31.07 |
| 21 | 4602 − 3924 = 678 | 32.29 |
| 14 | 4602 − 4148 = 454 | 32.43 |
| 8 | 4602 − 4336 = 266 | 33.25 |
| **7** | **4602 − 4381 = 221** | **31.57** |
| 6 | 4602 − 4410 = 192 | 32.00 |
| 5 | 4602 − 4441 = 161 | 32.20 |
| 4 | 4602 − 4478 = 124 | 31.00 |
| 3 | 4602 − 4510 = 92 | 30.67 |
| 2 | 4602 − 4536 = 66 | 33.00 |

**λ_D = 32.0 deaths/day = 224/week**, by the same blend as cases: 0.5 × 31.57 + 0.3 × 32.43 + 0.2 × 32.29 = 15.785 + 9.729 + 6.458 = **31.97** → **32.0**. The short windows (30.7–33.0/day) corroborate. Internal check: λ_D/λ₀ = 32.0/68.5 = **0.4672**, slightly below the same-window death:case ratio (§ below), which is why method A rather than method B alone sets the +1 median.

**Death growth.**
- **6-week log-linear regression** on the Mon–Sun totals (284, 222, 192, 224, 233, 221): ln = 5.648974, 5.402677, 5.257495, 5.411645, 5.451038, 5.398162; Σ = 32.569991, mean **5.428332**. Deviations +0.220642, −0.025655, −0.170837, −0.016687, +0.022706, −0.030170 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.551605 + 0.038483 + 0.085419 − 0.008344 + 0.034059 − 0.075425 = **−0.477413**; slope = −0.0272807 → **0.9731**/week. Residuals +0.152440, −0.066576, −0.184477, −0.003047, +0.063627, +0.038032; Σr² = **0.067205**; /4 → **sd = 0.1296/week**; slope SE = 0.030981, t₄ = 2.776 → ±0.086004 → ratio CI **[0.8929, 1.0605]**.
- **4-week regression** (192, 224, 233, 221): mean 5.379585; Σ(t−1.5)·dev = 0.183135 − 0.016030 + 0.035727 + 0.027866 = 0.230698; /5 → slope +0.0461396 → **1.0472**/week.
- **3-week regression** (224, 233, 221): Σ(t−1)·dev = 0.007970 − 0.021453 = −0.013483; /2 → slope −0.0067415 → **0.9933**/week.
- **Fortnight blocks.** 09-21 → 10-04: 4148 − 3732 = 416 → 29.71/day. 10-05 → 10-18: 454 → 32.43/day. Ratio 454/416 = 1.091346; ln = 0.087412; /2 → e^ = **1.0447**/week.
- **Three-week blocks.** 09-07 → 09-27: 3924 − 3226 = 698. 09-28 → 10-18: 678. Ratio 0.971347; ln = −0.029069; /3 → e^ = **0.9904**/week.
- **Four-week blocks.** 08-24 → 09-20: 3732 − 2680 = 1052. 09-21 → 10-18: 870. Ratio 0.826996; ln = −0.189955; /4 → e^ = **0.9536**/week.
- **10-week endpoint trend.** (221/367)^(1/9): ln 0.602180 = −0.507200; /9 = −0.056356 → **0.9452**/week.
- **Innovation sd.** The nine weekly log changes are −0.194935, −0.112005, +0.021979, +0.028573, −0.246296, −0.145182, +0.154151, +0.039394, −0.052875; mean −0.0563551; Σd² = 0.133111, /8 → **sd = 0.1290/week** (vs 0.1483 for cases; ratio **0.870**).

Six-estimate structural mean = (0.9731 + 1.0472 + 0.9933 + 1.0447 + 0.9904 + 0.9536)/6 = 6.0023/6 = **1.0004** — within 0.009 of the case structural mean (1.0091). I therefore use the **same constant ratio 0.99/week** for deaths. (The death 10-week trend, 0.945, is steeper than the case one, 0.970; this pulls in the same direction as the shared 0.99 call and is reflected in the slightly-declining death:case ratio below rather than in a separate ratio path.)

**Crude cumulative CFR:** 3901/8067 = 0.4836 (09-26) · 4336/8978 = 0.4830 (10-10) · **4602/9552 = 0.4818 (10-18)** — essentially flat, inching down.

**Same-window death:case ratio (Mon–Sun weeks):** 0.573, 0.536, 0.523, 0.471, 0.497, 0.467, 0.501, 0.460, 0.503, **0.455**. The August values (0.52–0.57) belong to an earlier regime; the last seven weeks average (0.471+0.497+0.467+0.501+0.460+0.503+0.455)/7 = 3.354/7 = **0.4791**, the last four (0.467+0.501+0.460+0.455)/4 = **0.4708**. Aggregates ending at the anchor: 7-day 221/486 = **0.4547**; 14-day 454/949 = **0.4784**; 21-day 678/1436 = **0.4721**; 28-day 870/1819 = **0.4783**. **Point estimate 0.474; working band [0.42, 0.55].** I set the drifting ratio at **0.475 / 0.474 / 0.473 / 0.472** — the centre of the recent aggregates, drifting down very slightly because the trend over ten weeks (0.573 → 0.455) is downward and the two freshest readings (7-day 0.455, 4-week mean 0.471) are the lowest.

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.472, 0.480, 0.535, 0.485, 0.388, 0.404, 0.585, 0.478, **0.477**. Mean of nine = 4.304/9 = **0.4782**; last two 0.478, 0.477. The lagged ratio remains far noisier than the same-window ratio (range 0.388–0.585 vs 0.455–0.503), which again says reported deaths in this series behave close to contemporaneously with confirmations rather than with a clean one-week lag. **Use 0.478** for the lagged method and down-weight it.

**Resolved-outcome CFR (at the anchor):** 4602/(4602 + 2550) = 4602/7152 = **0.6435**. **Unresolved confirmed pool at 10-18 = 9552 − 4602 − 2550 = 2400 cases**, which at that eventual ratio alone owes **≈ 1544 further deaths**. This is why the near-term death floor is sticky: weekly reported deaths are not bounded above by weekly new cases, and a collapse in reported deaths is less plausible than a collapse in reported cases.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, drifting 0.475 → 0.472, applied to the case medians.* 477.10 × 0.475 = **226.62**; 472.33 × 0.474 = **223.88**; 467.61 × 0.473 = **221.18**; 462.93 × 0.472 = **218.50**. Total **890.2**.
- *(B) Direct death-series extrapolation* from λ_D = 32.0/day with the same 0.99 ratio. Integration factor identical to §5.5: 32.0 × 6.964967 = **222.88**, then × 0.99 each week → **220.65**, **218.44**, **216.26**. Total **878.2**.
- *(C) Lagged ratio 0.478 on the case path shifted back one week.* +1 ← observed cases 10-12 … 10-18 (**486**) → **232.31**; +2 ← forecast week 1 (477.10) → **228.05**; +3 ← 472.33 → **225.77**; +4 ← 467.61 → **223.52**. Total **909.7**.

The three bracket 878–910. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment here):

+1 = (226.62 + 222.88 + 116.16)/2.5 = 565.66/2.5 = **226.3**; +2 = (223.88 + 220.65 + 114.03)/2.5 = 558.56/2.5 = **223.4**; +3 = (221.18 + 218.44 + 112.89)/2.5 = 552.51/2.5 = **221.0**; +4 = (218.50 + 216.26 + 111.76)/2.5 = 546.52/2.5 = **218.6**.

**Death medians (new): 226 / 223 / 221 / 219** (total **889**). **Cumulative:** 4602 → **4828** → **5051** → **5272** → **5491**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **226** | 4828 | 226/477 = 0.474 | 4828/10029 = 0.4814 |
| +2 | **223** | 5051 | 223/472 = 0.472 | 5051/10501 = 0.4810 |
| +3 | **221** | 5272 | 221/468 = 0.472 | 5272/10969 = 0.4806 |
| +4 | **219** | 5491 | 219/463 = 0.473 | 5491/11432 = 0.4803 |

Implied same-window ratios 0.472–0.474 sit between the freshest 7-day reading (0.4547) and the 14-/28-day aggregates (0.4784/0.4783), on the 4-week mean (0.4708) and just below the 7-week mean (0.4791). Implied cumulative CFR drifts gently from 0.4818 to 0.4803 and stays far below the 0.6435 resolved-outcome ratio.

**Floor sanity:** the +1 median needs 226 deaths in 7 days = 32.3/day, against 31.57/day over the last complete week, 32.43 over 14 days and 32.29 over 21 — i.e. "hold at the two-to-three-week rate". **Capacity sanity:** the whole 28-day median death total (889) is well under the ~1544 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus week-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent week-specific shock. The dominant uncertainties — where the current rate really is (the realised level error was +0.099 in logs last round, +0.062 the round before) and how fast the trend actually runs (structural estimates span 0.959–1.069, regression CI [0.895, 1.076]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the week-specific component is large (innovation sd 0.148) and, per §5.2, is *negatively* autocorrelated at lag 1 (r₁ = −0.18), which argues against ρ = 1.

The practical consequence, stated explicitly: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = 1.000, √3.7/2 = 0.962, √8.1/3 = 0.949, √14.2/4 = 0.942 for h = 1…4. Per-window one-sd spreads here are close to equal (cases 477 × 0.188 = 90, 472 × 0.203 = 96, 468 × 0.223 = 104, 463 × 0.246 = 114; deaths 40, 43, 46, 51), so I use **shrink factors 1.00 / 0.96 / 0.95 / 0.94**.

Worked example (cases, lo90): per-window deviations from the median are −121, −128, −137, −147; running sums −121, −249, −386, −533; shrunk by 1.00/0.96/0.95/0.94 → −121, −239, −367, −501; subtracted from the median cumulatives 10029, 10501, 10969, 11432 → **9908, 10262, 10602, 10931**. Every cumulative cell in the CSV is built this way.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (introduced two rounds ago, retained unchanged; see §3 diagnosis 3) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ (which fixes the 90% band).** Two independent derivations:

- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.1384 (cases), n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (the week "ending" 09-30.5) to each horizon's window end (10-25, 11-01, 11-08, 11-15 → 3.5, 4.5, 5.5, 6.5 weeks): √-factors 1.366261, 1.524404, 1.701540, 1.892341 → **0.1891, 0.2110, 0.2355, 0.2619**.
- *Variance decomposition.* Week-specific noise **0.16** (a compromise between the Mon–Sun estimate 0.1483 and the Sat–Fri estimate 0.1861 of last round — I do not credit the full smoothing gain of the alignment switch on one round's evidence); λ₀ level uncertainty **0.09**, common to all horizons (realised log errors +0.062, +0.099 in the last two rounds); trend uncertainty **0.037/week** (between the regression slope SE 0.0331 and the 0.0399 log-sd of the six structural estimates) × weeks from anchor to window mid-point (0.5, 1.5, 2.5, 3.5) = 0.0185, 0.0555, 0.0925, 0.1295. Root-sum-square → **0.1845, 0.1918, 0.2056, 0.2247**. This grows slowly because the week-noise term dominates and, per §5.2, does not compound.

The midpoints are 0.1868, 0.2014, 0.2205, 0.2433. I take values just above them: **cases base σ = 0.188 / 0.203 / 0.223 / 0.246** (last round: 0.198 / 0.225 / 0.246 / 0.270 — a 5–10% trim, justified by the 8→7-day +1 window, the fall in the residual sd 0.1405 → 0.1384, the lower aligned innovation sd, and eleven consecutive 90% hits; not trimmed further because two of the anchor's days are parser output).

Deaths: the same two routes with s = 0.1296, week noise 0.155, level uncertainty 0.075 (the death level error was only +0.038 and λ_D is partly pinned by the stable death:case ratio) and trend uncertainty 0.035/week give route-1 **0.1771, 0.1976, 0.2205, 0.2452** and route-2 **0.1731, 0.1800, 0.1932, 0.2113**; midpoints 0.1751, 0.1888, 0.2068, 0.2283 → **deaths base σ = 0.178 / 0.191 / 0.209 / 0.231**, i.e. **0.95 × the case values** (reversing last round's 1.08 ×; see §3 change 5).

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12):

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.1777 | 0.1989 | 0.1682 | 0.1883 |
| +2 | 0.1918 | 0.2148 | 0.1805 | 0.2021 |
| +3 | 0.2107 | 0.2359 | 0.1975 | 0.2211 |
| +4 | 0.2325 | 0.2603 | 0.2183 | 0.2444 |

Why these, and why they grow:

1. **Trend direction is two-sided at the 95% level.** The case regression CI is [0.8954, 1.0760] and the death CI [0.8929, 1.0605]; both contain 1.0 comfortably. The six case structural estimates span 0.959–1.069.
2. **Both tails are genuinely open.** Upside: the 75-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five entries in `outdated_INSP_reports.csv`); isolation occupancy up ~10% on its late-September trough and holding; and the momentum reading is 1.0497. Downside: four of the last ten weeks fell 0.81–0.93 on the prior week; the 4-week-block comparison is 0.959 and the 10-week trend 0.970; weekly recoveries fell 149 → 132; and the anchor's last two days are unconfirmed parser output. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term.** The 90% width of case `new` runs 306 → 328 → 359 → 394 in absolute counts and **0.642 → 0.695 → 0.767 → 0.851** as a fraction of the median, strictly increasing on both scales (unlike last round, where the 8-day +1 window made the absolute widths non-monotone).

Worked example (+1 cases, median 477, σ_L = 0.1777, σ_R = 0.1989): lo90 = 477 × e^(−1.6449 × 0.1777) = 477 × e^(−0.292299) = 477 × 0.746544 = 356.1 → **356**; lo50 = 477 × e^(−0.762185 × 0.1777) = 477 × e^(−0.135440) = 477 × 0.873332 = 416.6 → **417**; hi50 = 477 × e^(+0.762185 × 0.1989) = 477 × e^(0.151599) = 477 × 1.163694 = 555.1 → **555**; hi90 = 477 × e^(1.6449 × 0.1989) = 477 × e^(0.327171) = 477 × 1.387037 = 661.6 → **662**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 356** = 50.9/day, 0.73 of the last observed week — below every weekly total since the outbreak's early growth phase except the 383 dip. The "the dip resumes and deepens" corner.
- **+1 cases hi90 = 662** = 94.6/day, 1.36 of the last observed week and above every weekly total except the 640 of mid-August — the backlog-release / report-revision / genuine-re-acceleration corner.
- **+4 cases lo90 = 316/week = 45.1/day**, −34% on the anchor rate: a sustained ≈0.89/week decline for four straight weeks.
- **+4 cases hi90 = 710/week = 101.4/day**, +48% on the anchor rate: the plateau turns into renewed growth and the curve exceeds its August peak. Given the series produced 640 in the week to 08-16 and has just risen 383 → 486 in three weeks, this is a live 5%-tail scenario, not a fantasy.
- **+1 deaths lo90 = 171** = 24.4/day, below every multi-day death rate observed since early August (lowest 31.07/day over 28 days) though above the lowest single days (+19 on 09-25, +21 on 10-10, +25 on 10-17). A genuine floor, kept non-trivially above zero by the ~1544 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 327/week = 46.7/day**, half again the current rate — the "deaths stall or rebound while cases fall" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 5844 / hi90 cases 12235 = 0.4777; median 5491/11432 = 0.4803; lo90 5266/10931 = 0.4818. All near the ~0.474 incremental ratio blended with the 0.4818 anchor CFR, and far below the 0.6435 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 5844 − 4602 = **1242**, against ~1544 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 306, 328, 359, 394 · 50%: 138, 148, 161, 177
- cases cumulative — 90%: 306, 609, 944, 1304 · 50%: 138, 275, 424, 587
- deaths new — 90%: 137, 145, 158, 174 · 50%: 62, 66, 72, 79
- deaths cumulative — 90%: 137, 271, 418, 578 · 50%: 62, 123, 190, 263

Cumulative widths are strictly increasing with horizon for both metrics, and this round `new` widths increase monotonically too (absolute, per-day and as a fraction of the median), because all four windows are the same length.

Comparison with last round, like for like: the +4 cases `new` 90% width moves 391 → **394** (median up from 414 to 463), but as a fraction of the median it narrows from 0.944 to **0.851**; the +1 width narrows from 345 (over 8 days) to 306 (over 7 days), i.e. from 43.1 to 43.7 per day — essentially unchanged per day once the window-length change is removed.

---

## 8. Key assumptions and limitations

1. **The central path is a plateau with a whisper of decline: a constant weekly ratio of 0.99** — up from last round's 0.975 ramp. The evidence: Mon–Sun weekly case totals 640, 563, 516, 586, 572, 475, 383, 487, 463, **486**; a 10-week endpoint trend of 0.9699/week; a 6-week log-linear fit of 0.9816 with 95% CI [0.895, 1.076]; a 3-week fit of 0.9990 and 3-week blocks of 1.0014; fortnight blocks at 1.0444 (the 7-day rate 69.43/day now exceeds the 28-day rate 64.96/day); and a six-estimate structural mean of **1.0091**. A constant (not ramped) ratio was chosen because the monotone "slope shallows with window length" pattern that justified last round's ramp no longer holds.
2. **λ₀ = 68.5 cases/day and λ_D = 32.0 deaths/day at 2026-10-18**, each constructed as 0.5 × (last complete Mon–Sun week) + 0.3 × (14-day) + 0.2 × (21-day): cases 0.5 × 69.43 + 0.3 × 67.79 + 0.2 × 68.38 = 68.73 → 68.5; deaths 0.5 × 31.57 + 0.3 × 32.43 + 0.2 × 32.29 = 31.97 → 32.0. **Unlike the last two rounds I did not round λ₀ down**: the short windows (k = 2…6) all read 68.0–68.75, corroborating rather than contradicting the blend.
3. **The prior round scored ≈68th percentile on cases and ≈63rd on deaths** (observed at 10-18: cases `new` 574 vs a median of 511; deaths 266 vs 243) — fully observed, no imputation. Inside the central 50% band for the second round running, and inside the 90% band for the eleventh. **What changed:** λ₀ up 65.0 → 68.5; ratio path up 0.975 → 0.99; alignment switched to Mon–Sun; widths trimmed 5–10%; death σ scaling flipped from 1.08× to 0.95× of cases; death:case ratio drifted down rather than up.
4. **The anti-whipsaw rule is retained.** The weekly log-innovations have lag-1 autocorrelation **r₁ = −0.180** (nine observations), so a dip tends to be followed by a rebound and vice versa. I therefore do not extrapolate the newest week in either direction: the central ratio is a damped structural reading (0.99), not the momentum reading (1.0497) and not the 10-week trend (0.970). This rests on nine data points and could itself be noise; it is applied only to shrink the level estimate and to choose a damped ratio over momentum, not to impose any oscillation on the forecast path.
5. **The 383 dip week (09-21 → 09-27) is treated as an outlier, not a level.** Three subsequent weeks (487, 463, 486) have run 20–27% above it. This judgement matters: it is why I discount the 4-week fit (1.0687) and fortnight blocks (1.0444), both of which start from the dip, and also why I discount the 4-week mean baseline (455). I cannot tell from this repository whether the dip was a true incidence trough or a reporting lull later made up; both readings imply the same thing for the forward path.
6. **Data quality improved slightly and is priced into width, not level.** The curated GitHub CSVs were re-downloaded this run and reach 2026-10-16 (9415 / 4536); 10-17 (9455 / 4561) and 10-18 (9552 / 4602) come from the INSP SitRep parser via the metadata's `insp_gap_fallbacks` / `insp_fallback` entries. The same parser produced the nonsense values "4" and "2" on 10-01 and 10-04 … 10-08, but has not done so since 10-08. The 10-07/10-08 rows remain blank in the combined file; 10-03 has no row at all. **No value was interpolated across any gap**; every rate is a gap-immune difference of two observed cumulative endpoints.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.475 → 0.472 on the case medians → 890; (B) direct death-series extrapolation at 0.99/week from 224/week → 878; (C) the 1-week-lagged ratio 0.478 on the case path shifted back a week → 910. Weighted 1/1/0.5 → **226 / 223 / 221 / 219**.
8. **The same-window death:case ratio is ~0.474 and drifting gently down; the forecast sits on it (0.472–0.474).** Observed over the last seven Mon–Sun weeks: 0.471, 0.497, 0.467, 0.501, 0.460, 0.503, **0.455**; aggregates 0.455 (7 d), 0.478 (14 d), 0.472 (21 d), 0.478 (28 d). Weekly deaths are not capped by weekly new cases: **2400 confirmed cases were unresolved at 10-18, owing ≈ 1544 further deaths** at the observed 0.6435 resolved-outcome ratio — well above the 889 the whole 28-day median path requires.
9. **No backlog dump and no weekday artefact explains the plateau.** The 10-17/10-18 pair (+40 then +97) is a Saturday→Sunday reporting shift: 137 over two days = 68.5/day, exactly the level of every other short window. There is no level shift in the weekday pattern, and the rebound off the 383 week is distributed across all days.
10. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the month-long plateau, or of the late-September dip and its reversal; (b) whether the dip was a true incidence trough or a reporting lull; (c) anything about suspected cases or the investigation pool after 2026-08-04; (d) whether the 10-06 isolation spike to 1066 is real; (e) whether the Mon–Sun alignment's lower innovation sd is a durable property or one round's luck (hence the compromise week-noise term of 0.16 in §7.2).
11. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval (1304 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1387) but far wider than a single window's.
12. **Every window is 7 days this round,** because the anchor (2026-10-18) and all four horizons fall on Sundays. `days_from_anchor` = 7 / 14 / 21 / 28, and the +1 `new` figure is directly comparable with +2…+4 — no 7/8 rescaling anywhere.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **7-day** bridging interval at +1 (2026-10-19 … 2026-10-25) and clean **7-day** weeks at +2/+3/+4; `days_from_anchor` = 7 / 14 / 21 / 28 by day-of-year subtraction from doy 291. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 9552 + (356, 376, 392, 405, 417, 429, 440, 452, 464, 477, 492, 506, 522, 538, 555, 573, 595, 622, 662) = (9908, 9928, 9944, 9957, 9969, 9981, 9992, 10004, 10016, 10029, 10044, 10058, 10074, 10090, 10107, 10125, 10147, 10174, 10214) ✔. Deaths: 4602 + (171, 181, 188, 193, 199, 204, 210, 215, 220, 226, 233, 239, 246, 253, 261, 269, 278, 290, 308) = (4773, 4783, 4790, 4795, 4801, 4806, 4812, 4817, 4822, 4828, 4835, 4841, 4848, 4855, 4863, 4871, 4880, 4892, 4910) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 9908 > 9552; the minimum death cumulative is 4773 > 4602. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 9908 → 10262 → 10602 → 10931; cases median 10029 → 10501 → 10969 → 11432; cases hi90 10214 → 10871 → 11546 → 12235; deaths lo90 4773 → 4943 → 5108 → 5266; deaths median 4828 → 5051 → 5272 → 5491; deaths hi90 4910 → 5214 → 5526 → 5844. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 9552 + 477 + 472 + 468 + 463 = **11432** ✔; deaths 4602 + 226 + 223 + 221 + 219 = **5491** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-10-25 / 11-01 / 11-08 / 11-15, all strictly after forecast_date 2026-10-20, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-10-13.csv` / `reasoning/2026-10-13_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
