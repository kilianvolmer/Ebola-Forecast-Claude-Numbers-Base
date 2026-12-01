# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date 2026-12-01** · information cutoff 2026-12-01T06:00Z · country DRC only
**Output:** `forecasts/numbers/2026-12-01.csv` (16 rows)

Scope: reported **confirmed** cases and confirmed deaths in the DRC national series. Not curve-shape
change, not spillover, not under-ascertainment. Population-level surveillance counts only; no
operational biological, laboratory, clinical or protocol content is used, sought or reproduced.

---

## 1. Sources read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` (header + rows 72–192, i.e. 2026-07-31 → 2026-11-29) | The entire count basis: anchor, weekly increments, isolation occupancy, recoveries |
| `data/processed/DRC_numerical_data_daily_metadata.json` (lines 1–240) | Provenance; latest fetched values; stale columns; SitRep N199 `corrige_VF` |
| `data/processed/outdated_INSP_reports.csv` (all 6 lines) | Republication history — 5 entries, latest 2026-10-05, **unchanged for 8 rounds** |
| `data/processed/README_bdbv2026_mobility_data.md` (all) | Mobility mirror is static / pre-outbreak; no temporal driver for Dec 2026 |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `…_numerical_values.csv` | Uganda frozen at 20 cases since 2026-06-21; files end 2026-07-28 / 2026-07-28 |
| `forecasts/numbers/2026-11-24.csv` (all) | Prior round's published quantiles, for scoring |
| `reasoning/2026-11-24_numbers-forecast.md` (§5.2–5.5, §6.3–6.4, §7.1–7.2 by grep) | Prior method, λ/σ parameters, baseline conventions |

**Data-quality notes taken from the files themselves**

1. Metadata confirms the two forecast columns were re-downloaded this run and agree with the combined
   CSV at the anchor: `latest_date 2026-11-29`, cases **12366**, deaths **6082**. Two independent
   routes (curated GitHub feed and the INSP SitRep fallback for N199) agree.
2. The anchor SitRep (`SitRep_N199_29-11-2026_corrige_VF.pdf`) is itself a *corrigé* version — i.e.
   already revised upstream, which slightly reduces revision risk at the anchor.
3. Three columns are long stale: `national_cumulative_suspected_cases` (270, 2026-08-04),
   `national_cumulative_suspected_deaths` (91, 2026-07-11),
   `national_suspected_cases_under_investigation` (**13393, 2026-08-04 — 117 days stale**).
4. Missing rows/cells in the window used: **no row for 2026-11-02**; cases and deaths **blank on
   2026-10-07 and 2026-10-08**; `national_suspected_cases_in_isolation` blank on 2026-10-25. None of
   these fall on a Sunday, so every Sunday-to-Sunday increment below is computed from two observed
   endpoints and is exact.
5. `national_suspected_cases_in_isolation` contains duplicated consecutive readings (1681/1681 on
   11-14/11-15; 1743/1743 on 11-16/11-17) and implausible jumps (651 on 11-09 → 1676 on 11-11;
   2124 on 11-22 → 1161 on 11-23). Treated as **directional only**, never as a level.
6. Uganda and the mobility mirror contribute nothing quantitative to this DRC forecast.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination
or therapeutic-deployment record, no response-capacity indicator and no narrative source. The mobility
mirror is static or pre-outbreak. I therefore cannot attribute the autumn plateau, the mid-November
isolation surge or its reversal to any specific pharmaceutical or non-pharmaceutical intervention, and
I neither insert a step-change for one nor exclude one. The forecast is empirical: level, weekly
ratio and death:case ratio read off the series, attributed to nothing.

---

## 2. Frame

- `forecast_date` = **2026-12-01**, a Tuesday (given by the runtime contract and consistent with the
  series: 2026-11-29 is a Sunday, so 11-30 Mon, 12-01 Tue).
- First four Sundays **strictly after** 2026-12-01: 12-01 Tue → +4 d = **12-05 Sat**, +5 d =
  **2026-12-06 Sun (+1)**, then **12-13 (+2)**, **12-20 (+3)**, **12-27 (+4)**.
- `anchor_date` = **2026-11-29** — the latest date at or before the cutoff with a reported cumulative
  confirmed case or death value (last row of the series).
- Anchors: `national_cumulative_confirmed_cases` = **12366**;
  `national_cumulative_confirmed_deaths` = **6082**.
- `days_from_anchor`: 11-29 → 12-06 = **7**; → 12-13 = **14**; → 12-20 = **21**; → 12-27 = **28**.
- `new` at +1 = increase over 2026-11-30 … 2026-12-06 inclusive — a **clean 7-day Mon–Sun bridging
  interval**. This is the first round in many with no odd-length bridge, so **no day-of-week weighting
  is applied anywhere** and every horizon is a like-for-like calendar week. `new` at +2…+4 = the 7 days
  ending each horizon date. `cumulative` = anchor + the sum of `new` on each path.

---

## 3. Scoring the 2026-11-24 round

The prior round anchored at 2026-11-20 (cases 11762, deaths 5775) with a 9-day +1 bridge to 11-29.
Its +1 target is now **fully observed**; its +2 target (2026-12-06, window 11-30 … 12-06) lies
entirely after the end of the series and is **not yet observable at all** — contrary to the run
note, no part of the +2 window has been reported.

Observed +1: cases 12366 − 11762 = **604**; deaths 6082 − 5775 = **307**.

| metric | prior median | observed | bracketing quantiles | percentile |
|---|---|---|---|---|
| cases new +1 | 560 | **604** | hi20 590 < 604 < hi30 605 | ≈ **64.5th** |
| cases cum +1 | 12322 | **12366** | 12352 < 12366 < 12367 | ≈ 64.5th |
| deaths new +1 | 299 | **307** | median 299 < 307 < hi10 308 | ≈ **54.3rd** |
| deaths cum +1 | 6074 | **6082** | 6074 < 6082 < 6083 | ≈ 54.4th |

Percentile arithmetic for cases: ln(604/560) = 0.075632; the prior's hi20 exponent was
0.301427 × σ_R(0.173211) = 0.052211 and hi30 was 0.450801 × 0.173211 = 0.078084;
(0.075632 − 0.052211)/(0.078084 − 0.052211) = 0.9052 → 60 + 5 × 0.9052 = **64.5**.
For deaths: ln(307/299) = 0.026420 against hi10 exponent 0.150840 × 0.202440 = 0.030536 →
0.026420/0.030536 = 0.8652 → 50 + 5 × 0.8652 = **54.3**.

Both outturns sat inside the central 50% band. This is the **17th consecutive round with no 90%-band
breach** for either metric (expected breaches ≈ 1.7; P(0 | calibrated) = 0.9¹⁷ = 0.167).

**What went wrong and what I changed**

1. *The case median under-shot by 7.9%.* The prior imposed a fade (weekly ratios 0.990/0.985/0.980/
   0.975) from λ₀ = 63.5 cases/day; the realised 9-day rate was 67.1/day. It correctly diagnosed that
   its steepest estimates were "measuring a fall from the 538 outlier week", yet still published a
   declining path. **Change: a materially flatter central path this round (§5.4)** and a λ₀ that
   explicitly includes the most recent week and the plateau mean rather than mostly trailing averages.
2. *The death:case ratio was too high.* The prior used 0.535 at +1; realised 307/604 = **0.5083**.
   The two errors offset, which is why the death median scored near 50th. **Change: the ratio path is
   reset to ≈0.523–0.529, matching the observed 7/14/21/28-day aggregates (§6.3).**
3. *The right skew (σ_R/σ_L = 1.18) rested on the isolation surge.* The sign was vindicated (outturn
   above median), but occupancy has since **collapsed back to the October plateau** (§5.3). **Change:
   skew cut to 1.12.**
4. *Widths.* On the anchor-aligned Mon–Sun grid the series is much more regular than the prior's
   Sat–Fri grid implied (regression residual sd 0.0484 vs 0.0692; recent-8 innovation sd 0.051 vs the
   prior's 0.1425). **Change: case base σ cut from 0.160/0.175/0.191/0.210 to 0.118/0.127/0.139/0.154.**
   This is a large one-round narrowing and is the main judgement call of this round (§7.2).

---

## 4. The data window

Weekly increments on the **Mon–Sun grid ending each Sunday**, read as the difference of two observed
cumulative values (arithmetic: later cumulative − earlier cumulative):

| week ending | cum. cases | new cases | cum. deaths | new deaths | d:c ratio |
|---|---|---|---|---|---|
| 08-02 | 3802 | — | 1707 | — | — |
| 08-09 | 4381 | 579 | 2011 | 304 | 0.525 |
| 08-16 | 5021 | 640 | 2378 | 367 | 0.573 |
| 08-23 | 5584 | 563 | 2680 | 302 | 0.536 |
| 08-30 | 6100 | 516 | 2950 | 270 | 0.523 |
| 09-06 | 6686 | 586 | 3226 | 276 | 0.471 |
| 09-13 | 7258 | 572 | 3510 | 284 | 0.497 |
| 09-20 | 7733 | 475 | 3732 | 222 | 0.467 |
| 09-27 | 8116 | 383 | 3924 | 192 | 0.501 |
| 10-04 | 8603 | 487 | 4148 | 224 | 0.460 |
| 10-11 | 9066 | 463 | 4381 | 233 | 0.503 |
| 10-18 | 9552 | 486 | 4602 | 221 | 0.455 |
| 10-25 | 10060 | 508 | 4887 | 285 | 0.561 |
| 11-01 | 10532 | 472 | 5126 | 239 | 0.506 |
| 11-08 | 10990 | 458 | 5354 | 228 | 0.498 |
| 11-15 | 11432 | 442 | 5593 | 239 | 0.541 |
| 11-22 | 11886 | 454 | 5832 | 239 | 0.526 |
| **11-29** | **12366** | **480** | **6082** | **250** | **0.521** |

Daily increments in the anchor week (cases): 11-23 +69, 11-24 +66, 11-25 +68, 11-26 +87, 11-27 +78,
11-28 +64, 11-29 +48 → 480 ✔. Deaths: +35, +37, +39, +35, +47, +31, +26 → 250 ✔.

**The central fact: a nine-week plateau.** From w/e 10-04 to w/e 11-29 the nine weekly case totals are
487, 463, 486, 508, 472, 458, 442, 454, 480 — sum 4250, **mean 472.2**, range 442–508, first 487 and
last 480. The 8-step endpoint trend is (480/487)^(1/8): ln(0.985626) = −0.014478, /8 = −0.0018098 →
**0.99819/week**, i.e. dead flat. The ~1.2%/week decline visible over 16 weeks is entirely the
August–September descent (640 → 383), which **ended in early October**. Deaths over the same nine
weeks: 224, 233, 221, 285, 239, 228, 239, 239, 250 — mean 239.8, equally flat.

Within the plateau the last three weeks rise: 442 → 454 → 480 (+2.7%, +5.7%).

**Right-truncation / backlog check.** There is no sign of right-truncation at the anchor: the last two
days (64, 48) are soft but 48 is not unprecedented for a Sunday (11-20 Fri was 39, 11-19 was 43). There
is no backlog dump in the window (the in-repo precedent, +369 cases / +236 deaths on 2026-07-22, is
nothing like anything in the last nine weeks). The anchor SitRep is a corrigé, which reduces, not
raises, near-term revision risk.

---

## 5. Cases

### 5.1 Level at the anchor (λ₀)

| read | arithmetic | weekly rate |
|---|---|---|
| last week | 12366 − 11886 | **480** |
| trailing 14 d | (12366 − 11432)/2 = 934/2 | **467.0** |
| trailing 21 d | (12366 − 10990)/3 = 1376/3 | **458.7** |
| trailing 28 d | (12366 − 10532)/4 = 1834/4 | **458.5** |
| 9-week plateau mean | 4250/9 | **472.2** |
| 6-week regression fit at t = 5 | e^6.118467 (§5.2) | **454.2** |

I set **λ₀ = 470 cases/week** = the mean of the last week, the 14-day rate, the 21-day rate and the
plateau mean: (480 + 467.0 + 458.7 + 472.2)/4 = 1877.9/4 = 469.5 → **470** (= 67.1/day).

Judgement call, named: this deliberately sits **above** a pure trailing-14 (467) and above the
regression fit (454). Two reasons. (i) The realised level log errors of this procedure across the last
eight rounds are +0.062, +0.099, +0.003, +0.041, −0.100, +0.005, −0.015, **+0.055**; mean **+0.0188**,
rms **0.0598** — i.e. the level step has had a small persistent *downward* bias, and last round it
under-shot by 5.5% in logs. (ii) A trailing average mechanically lags a series whose last three weeks
are rising. Counter-pressure, also named: lag-1 autocorrelation of the weekly log-innovations is
**r₁ = −0.203** (§5.2), and the last two innovations were both positive (+0.0268, +0.0557), so the
next step leans slightly negative — which is why λ₀ is 470 and not 480.

### 5.2 Growth: eleven estimates

All logs natural. ln480 = 6.173786, ln454 = 6.118097, ln442 = 6.091310, ln458 = 6.126869,
ln472 = 6.156979, ln508 = 6.230481.

- **6-week log-linear fit** on (508, 472, 458, 442, 454, 480), t = 0…5. Σln = 36.897522,
  mean **6.1495870**. Deviations +0.080894, +0.007392, −0.022718, −0.058277, −0.031490, +0.024199
  (Σ = 0 ✔). Σ(t−2.5)·dev = −0.202235 − 0.011088 + 0.011359 − 0.029139 − 0.047235 + 0.060498 =
  **−0.217840**; Σ(t−2.5)² = 17.5 → slope **−0.0124480** → **0.9876/week**.
- **5-week fit** (472, 458, 442, 454, 480): mean 6.1334082; Σ(t−2)·dev = −0.047142 + 0.006539 + 0
  − 0.015311 + 0.080756 = +0.024842; /10 → slope +0.0024842 → **1.0025/week**.
- **4-week fit** (458, 442, 454, 480): mean 6.1275155; Σ(t−1.5)·dev = +0.000971 + 0.018103 − 0.004710
  + 0.069407 = +0.083771; /5 → +0.0167542 → **1.0169/week**.
- **3-week fit** (442, 454, 480): Σ(t−1)·dev = +0.036421 + 0 + 0.046055 = 0.082476; /2 → +0.041238 →
  **1.0421/week**.
- **Fortnight blocks.** 11-02 → 11-15: 11432 − 10532 = 900. 11-16 → 11-29: 12366 − 11432 = 934.
  934/900 = 1.037778; ln = 0.037085; /2 → **1.0187/week**.
- **Three-week blocks.** 11-09 → 11-29: 12366 − 10990 = 1376. 10-19 → 11-08: 10990 − 9552 = 1438.
  1376/1438 = 0.956885; ln = −0.044069; /3 → **0.9854/week**.
- **Four-week blocks.** 11-02 → 11-29: 1834. 10-05 → 11-01: 10532 − 8603 = 1929. 1834/1929 =
  0.950751; ln = −0.050499; /4 → **0.9875/week**.
- **Endpoint trends.** 16-step 480/579: ln = −0.187442, /16 → **0.9884**. 12-step 480/586: ln =
  −0.199460, /12 → **0.9835**. 8-step **0.9982**. 4-step 480/472: ln = 0.016807, /4 → **1.0042**.

**Regression residual sd.** Fitted = 6.1495870 − 0.0124480(t − 2.5); residuals +0.049774, −0.011280,
−0.028942, −0.052053, −0.012818, +0.055319 (Σ = 0 ✔); Σr² = 0.00247745 + 0.00012724 + 0.00083764 +
0.00270951 + 0.00016430 + 0.00306019 = **0.00937633**; /4 = 0.00234408 → **s = 0.0484**. Slope SE =
0.0484157/√17.5 = 0.0115738; t₄ = 2.776 → ±0.0321289 → slope CI [−0.0445769, +0.0196809] →
**weekly-ratio 95% CI [0.9564, 1.0199]**, straddling 1.0.

**Noise structure.** The sixteen week-to-week log changes are +0.100166, −0.128188, −0.087173,
+0.127213, −0.024182, −0.185824, −0.215280, +0.240229, −0.050536, +0.048482, +0.044272, −0.073502,
−0.030110, −0.035560, +0.026787, **+0.055689**; sum −0.187517 → mean −0.0117198 (= the 16-step trend
✔). Σx² = 0.207677; Σ(x−m)² = 0.207677 − 16(0.0117198)² = 0.205479; /15 → **innovation sd 0.1170**.
Over the **last 8** changes only: Σ(x−m)² = 0.018233, /7 → **sd 0.0510**; last 5 → **0.0518**. The
process has become roughly **2.3× calmer** since early October. Lag-1 autocovariance over 15 pairs
= −0.039085/15 = −0.00260567; variance 0.205479/16 = 0.01284244 → **r₁ = −0.203**.

**Synthesis.** Six structurally distinct estimates: 6-week 0.9876, 4-week 1.0169, 3-week 1.0421,
fortnight 1.0187, 3-week blocks 0.9854, 4-week blocks 0.9875 → simple mean **1.0064**, log-sd of the
six **0.0229**. Long trends 0.9884 (16), 0.9835 (12), 0.9982 (8), 1.0042 (4). Momentum 480/454 =
**1.0573**.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — the November surge has fully reversed.** Mon–Sun weekly
means: w/e 11-01 = 7031/7 = **1004.4**; w/e 11-08 = 6094/6 = **1015.7** (11-02 row absent);
w/e 11-15 = 9263/7 = **1323.3**; w/e 11-22 = 13655/7 = **1950.7**; **w/e 11-29 = 8260/7 = 1180.0**.
Occupancy peaked at 2208 (11-21) and 2124 (11-22), then fell to 1161 on 11-23 — a one-day drop of
~960 against a same-day confirmed-case increment of only +69. Almost the whole bulge was therefore
**discharged or reclassified, not confirmed**: it was an alert / active-case-finding wave, not a
hidden pipeline of confirmations. Consequences for this forecast, both named: (i) the prior round's
asymmetric upside argument has **expired**, so σ_R/σ_L is cut 1.18 → 1.12; (ii) the +5.7% rise in
confirmed cases in w/e 11-29 is at most *partly* explained by the bulge, so it is treated as a real
but modest level signal rather than a transient artifact to be discarded.

**`national_cumulative_recovered_cases`:** weekly 3069 − 2919 = 150 (w/e 11-13 basis), 11-16 → 11-22:
3282 − 3142 = 140… on the Mon–Sun grid: w/e 11-15 3109 − 2951 = 158; w/e 11-22 3282 − 3109 = 173;
w/e 11-29 3421 − 3282 = 139. Recoveries lag confirmation by ~2–3 weeks, so this reflects early-November
incidence. The only forecast quantity derived from it is the resolved-outcome ratio in §6.3.

**`national_suspected_cases_under_investigation`:** 13393 at 2026-08-04, now **117 days stale**. An
unresolved pool of that size keeps batch confirmation theoretically live (07-22 precedent: +369 cases
in one day). Priced into the **right tail only**, never the median.

**Report revision:** `outdated_INSP_reports.csv` has five entries, latest 2026-10-05 — unchanged for
eight rounds. Combined with the corrigé anchor, this is the main reason the case σ can be trimmed.

### 5.4 Central path for cases

**Weekly ratios: 0.995 (+1), 0.995 (+2), 0.990 (+3), 0.990 (+4)** — geometric mean
(0.995 × 0.995 × 0.990 × 0.990)^(1/4) = 0.970324^0.25 = **0.9925/week**.

Three judgement calls, each named and rested on specific numbers:

1. **Much flatter than last round (0.9925 vs 0.9825).** On this Mon–Sun alignment the short fits are
   *above* 1 (5-week 1.0025, 4-week 1.0169, 3-week 1.0421), the fortnight blocks are 1.0187, the
   structural mean of six is **1.0064**, and the 8-week endpoint trend is 0.9982. The nine-week
   plateau has no measurable slope. Last round's steeper fade was the single largest source of its
   case error (§3).
2. **Still slightly below 1, not above.** The two longest trends remain below 1 (0.9884, 0.9835), the
   6-week fit is 0.9876, and both multi-week block reads are below 1 (0.9854, 0.9875). r₁ = −0.203
   after two positive innovations leans the next step down. Extrapolating the 3-week fit (1.0421) or
   the momentum (1.0573) would reach ~600 cases/week by +4 — above every week since 09-06 — with no
   corroborating indicator (isolation occupancy has gone the other way). The published 0.9925 sits
   between the structural mean (1.0064) and the two long trends (0.9884/0.9835), a little nearer the
   latter.
3. **Mild steepening (0.995 → 0.990), not a constant ratio.** The further out, the more weight the
   long trends deserve relative to the three-week uptick. The step is tiny (0.5 points) and the whole
   path is far inside the slope CI [0.9564, 1.0199]. **No floor, end date, turning point,
   re-acceleration or epidemic end is imposed.**

Medians, applying the ratios cumulatively to λ₀ = 470 (each window is exactly 7 days):

- +1: 470 × 0.995 = 467.65 → **468**
- +2: 467.65 × 0.995 = 465.31 → **465**
- +3: 465.31 × 0.990 = 460.66 → **461**
- +4: 460.66 × 0.990 = 456.05 → **456**

**Case medians (new): 468 / 465 / 461 / 456**; 28-day total **1850** (66.1/day).
**Cumulative:** 12366 + 468 = **12834** → +465 = **13299** → +461 = **13760** → +456 = **14216**.

Cross-checks. The +1 median is 2.5% below the last observed week (480), 0.2% above the 14-day rate
(467), 2.0% above the 21-day rate. The full path implies 480 → 456 over four weeks = −5.0%, i.e.
0.9873/week realised from the *observed* last week — a little steeper than the published ratios
because λ₀ itself steps down from 480 to 470 (the mean-reversion step).

| scenario (28 days) | new cases | cum. at 12-27 |
|---|---|---|
| flat at the last week (480/wk) | 1920 | 14286 |
| flat at λ₀ = 470/wk | 1880 | 14246 |
| **this forecast (0.995/0.995/0.990/0.990 on 470)** | **1850** | **14216** |
| flat at the 9-week plateau mean (472.2/wk) | 1889 | 14255 |
| 6-week fit 0.9876/wk continued from 454.2 | 1761 | 14127 |
| 16-step trend 0.9884/wk from 470 | 1832 | 14198 |

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone. The +1 window is 7 days, so **no scaling factor is
needed this round** — a cleaner comparison than in recent rounds.

| baseline | +1 | +2 | +3 | +4 | 28-day total | cum. at 12-27 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (480) | 480 | 480 | 480 | 480 | 1920 | 14286 |
| **B2** last week-on-week ratio (1.0573) continued from 480 | 507 | 537 | 567 | 600 | 2211 | 14577 |
| **B3** 6-week fit continued (fitted 454.2 at t = 5, × 0.9876/wk) | 449 | 443 | 438 | 432 | 1761 | 14127 |
| **B4** 4-week mean held constant (1834/4 = 458.5) | 459 | 459 | 459 | 459 | 1834 | 14200 |
| **this forecast** | **468** | **465** | **461** | **456** | **1850** | **14216** |

B3 arithmetic: fitted at t = 5 is e^(6.1495870 − 0.0124480 × 2.5) = e^6.118467 = 454.17; then
× 0.987629 successively → 448.55, 443.00, 437.52, 432.10 (sum 1761.2).
B2 arithmetic: 480 × 1.057269 = 507.49 → 536.55 → 567.27 → 599.76 (sum 2211.1).

Why the published path should beat all four:

- **B1 is the strongest baseline and I sit 3.6% below it.** Its defects: (i) its level is a *single*
  week that was +1.09σ on the recent innovation sd (ln(480/454) = 0.0557 vs sd 0.051) and the highest
  since w/e 10-25, while λ₀ averages four level reads; (ii) it ignores r₁ = −0.203 after two
  consecutive positive innovations; (iii) it holds flat for 28 days although the 16-, 12-step trends
  and both block reads sit below 1.
- **B2** compounds that same single innovation to 600 cases/week — above every week since 09-06 (586)
  — on one observation, against negative lag-1 autocorrelation and a collapsing isolation occupancy.
  It is 19.5% above my total.
- **B3** is the closest competitor from below and my total is 5.0% above it. The gap is deliberate:
  B3's level (454.2) discards the last week entirely, and its slope is one six-point fit with CI
  [0.9564, 1.0199] whose own t-statistic is −1.08 (slope −0.012448 / SE 0.011574) — not distinguishable
  from flat. Five of my eleven growth estimates are ≥ 1.0.
- **B4** is the nearest on totals (1834 vs 1850, 0.9% apart) but is a pure flat hold of a four-week
  mean: no trend term, no level weighting of the most recent week, and it inherits the 10-25 week
  (508) at equal weight with w/e 11-15 (442).
- All four are **points**; the published forecast is a calibrated distribution with 17 rounds of
  interval history behind its width calibration (§7.2).

---

## 6. Deaths

### 6.1 Level at the anchor (λ_D)

Last week 250; trailing 14 d (6082 − 5593)/2 = 489/2 = **244.5**; trailing 21 d (6082 − 5354)/3 =
728/3 = **242.7**; trailing 28 d (6082 − 5126)/4 = 956/4 = **239.0**; 9-week mean 2158/9 = **239.8**;
6-week regression fit at t = 5 = e^5.4620175 = **235.6**.

λ_D = (250 + 244.5 + 242.7 + 239.8)/4 = 977.0/4 = **244.25 → 244 deaths/week** — the same four-read
construction used for cases (last week, 14 d, 21 d, 9-week mean), for consistency.

### 6.2 Death growth

ln285 = 5.6524892, ln239 = 5.4764635, ln228 = 5.4293456, ln250 = 5.5214609.

- **6-week fit** (285, 239, 228, 239, 239, 250): mean **5.5054477**; deviations +0.1470415,
  −0.0289842, −0.0761021, −0.0289842, −0.0289842, +0.0160132 (Σ = 0 ✔);
  Σ(t−2.5)·dev = −0.3676038 + 0.0434763 + 0.0380511 − 0.0144921 − 0.0434763 + 0.0400330 =
  **−0.3040118**; /17.5 → slope −0.0173721 → **0.9828/week**.
- **5-week fit** (239, 228, 239, 239, 250): Σ(t−2)·dev = +0.1371127; /10 → **1.0138/week**.
- **4-week fit** (228, 239, 239, 250): Σ(t−1.5)·dev = +0.1381730; /5 → **1.0280/week**.
- **3-week fit** (239, 239, 250): Σ(t−1)·dev = +0.0449974; /2 → **1.0228/week**.
- **Fortnight blocks.** 489 vs 467 (5593 − 5126); 489/467 = 1.047109; ln = 0.046032; /2 →
  **1.0233/week**.
- **Three-week blocks.** 728 vs 752 (5354 − 4602); 728/752 = 0.968085; ln = −0.032432; /3 →
  **0.9893/week**.
- **Four-week blocks.** 956 vs 978 (5126 − 4148); 956/978 = 0.977505; ln = −0.022752; /4 →
  **0.9943/week**.
- **Endpoint trends.** 16-step 250/304: ln = −0.195496, /16 → **0.9879**. 12-step 250/276 → **0.9918**.
  8-step 250/224 → **1.0138**. 4-step 250/239 → **1.0113**.

Residual sd: residuals +0.1036112, −0.0550424, −0.0847882, −0.0202982, −0.0029261, +0.0594434;
Σr² = **0.02490809**; /4 → **s_D = 0.0789**. Slope SE = 0.0789115/4.1833 = 0.0188639; ×2.776 →
CI [−0.0697383, +0.0349941] → **ratio CI [0.9326, 1.0356]**.
Death weekly innovation sd: 16 changes → Σ(x−m)² = 0.296907, /15 → **0.1407**; last 8 → **0.1225**
(inflated by the w/e 10-25 spike of 285); last 5 → **0.0922**.
Six structural estimates mean = **1.0068**, log-sd **0.0200**.

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 5126/10532 = 0.48671 (11-01) · 5354/10990 = 0.48717 · 5593/11432 = 0.48924 ·
5832/11886 = 0.49066 · **6082/12366 = 0.49183 (11-29)**. Weekly moves +0.00046, +0.00207, +0.00142,
**+0.00117** — a steady drift of ≈ **+0.0013/week**.

**Same-window death:case aggregates ending at the anchor:** 7-day 250/480 = **0.5208**;
14-day 489/934 = **0.5236**; 21-day 728/1376 = **0.5291**; 28-day 956/1834 = **0.5213**.
Mean of the four = 2.0948/4 = **0.5237**. Last four weekly ratios (0.498, 0.541, 0.526, 0.521) average
**0.5215**. The series is remarkably tight around 0.52; the prior round's 0.535–0.550 was too high and
realised 0.5083 at +1 (§3).

I set the drifting same-window ratio at **0.523 / 0.525 / 0.527 / 0.529** — starting a hair below the
four-aggregate mean and rising +0.002/week, because in a flat-to-very-slightly-declining case trend the
contemporaneous ratio is mechanically nudged up by the case-to-death lag, and because cumulative CFR is
still drifting up. Working band [0.46, 0.58]; the whole path stays below the highest observed weekly
ratio (0.573, w/e 08-16).

**Lagged (1-week) ratio** — deaths in week *t* against cases in week *t−1*: 0.470, 0.483, 0.522, 0.541,
**0.551** for the five weeks to 11-29; mean **0.5134**. Use **0.513**, down-weighted: the lagged series
(range here 0.470–0.551) is the noisier alignment, consistent with reported deaths in this series
behaving close to contemporaneously with confirmations.

**Resolved-outcome CFR at the anchor:** 6082/(6082 + 3421) = 6082/9503 = **0.64001**. Unresolved
confirmed pool = 12366 − 6082 − 3421 = **2863**, which at that ratio alone owes ≈ 2863 × 0.640 =
**1832 further deaths**. This is the capacity argument: weekly reported deaths are not supplied only by
weekly new confirmations, which keeps the lower bound well above zero and makes the upper tail
physically available.

### 6.4 Central path for deaths — three methods, then a blend

- **(A) Same-window ratio on the case medians.** 468 × 0.523 = **244.76**; 465 × 0.525 = **244.13**;
  461 × 0.527 = **242.95**; 456 × 0.529 = **241.22**. Total **973.06**.
- **(B) Direct death-series extrapolation** from λ_D = 244 with death ratios 0.998/0.996/0.994/0.992
  (slightly flatter than the case ratios because deaths lag cases and the death structural mean is
  1.0068 while its long trends are 0.988–0.992): 244 × 0.998 = **243.512**; × 0.996 = **242.538**;
  × 0.994 = **241.083**; × 0.992 = **239.154**. Total **966.29**.
- **(C) Lagged ratio 0.513 on the case series shifted back one window.** +1 ← observed w/e 11-29 cases
  480 → 480 × 0.513 = **246.24**; +2 ← 468 → **240.08**; +3 ← 465 → **238.55**; +4 ← 461 → **236.49**.
  Total **961.36**.

The three bracket 961.4–973.1 (a 1.2% spread — much tighter than last round's 4.0%). Blend with
weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A
and is the noisier alignment):

- +1 = (244.76 + 243.512 + 0.5 × 246.24)/2.5 = 611.392/2.5 = 244.56 → **245**
- +2 = (244.13 + 242.538 + 0.5 × 240.08)/2.5 = 606.708/2.5 = 242.68 → **243**
- +3 = (242.95 + 241.083 + 0.5 × 238.55)/2.5 = 603.308/2.5 = 241.32 → **241**
- +4 = (241.22 + 239.154 + 0.5 × 236.49)/2.5 = 598.619/2.5 = 239.45 → **239**

**Death medians (new): 245 / 243 / 241 / 239** (total **968**).
**Cumulative:** 6082 → **6327** → **6570** → **6811** → **7050**.

| horizon | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 | 245 | 35.0 | 6327 | 245/468 = 0.5235 | 6327/12834 = 0.49299 |
| +2 | 243 | 34.7 | 6570 | 243/465 = 0.5226 | 6570/13299 = 0.49402 |
| +3 | 241 | 34.4 | 6811 | 241/461 = 0.5228 | 6811/13760 = 0.49498 |
| +4 | 239 | 34.1 | 7050 | 239/456 = 0.5241 | 7050/14216 = 0.49592 |

Implied ratios 0.5226–0.5241 sit inside the observed aggregate range 0.5208–0.5291. Implied cumulative
CFR drifts +0.00116/week from 0.49183 — essentially the observed recent drift (+0.0013) — and stays far
below the 0.64001 resolved-outcome ratio.

**Floor sanity:** the +1 median needs 35.0 deaths/day against 35.7 over the last week, 34.9 over 14
days, 34.7 over 21 and 34.1 over 28 — "hold the current level, concede a hair."
**Capacity sanity:** the 28-day median total (968) is well under the ~1832 owed by the unresolved pool
alone, so no path here requires newly reported cases to die.

**Death baselines** (7-day +1 window, no scaling):

| baseline | +1 | +2 | +3 | +4 | 28-day total | cum. at 12-27 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (250) | 250 | 250 | 250 | 250 | 1000 | 7082 |
| **B2** last week-on-week ratio (1.0460) continued from 250 | 262 | 274 | 286 | 299 | 1121 | 7203 |
| **B3** 6-week fit continued (fitted 235.6 at t = 5, × 0.9828/wk) | 232 | 228 | 224 | 220 | 902 | 6984 |
| **B4** 4-week mean held constant (956/4 = 239) | 239 | 239 | 239 | 239 | 956 | 7038 |
| **this forecast** | **245** | **243** | **241** | **239** | **968** | **7050** |

My total sits 3.2% below B1, 1.3% above B4, 7.3% above B3 and 13.6% below B2. The reasoning mirrors
cases: B1 and B2 both key off the single 250-week (+1.1σ on the recent death innovation sd of 0.092);
B3 discards the last week and rests on a fit whose t-statistic is −0.92 (−0.017372/0.018864) — not
distinguishable from flat, and whose starting point is the 285 spike week; B4 has no trend term. My
path is anchored on three structurally different routes (contemporaneous ratio, direct extrapolation,
lagged ratio) that agree to within 1.2%.

---

## 7. Joint distribution, dependence, and intervals

### 7.1 The one joint distribution and the dependence assumed

I model a single predictive distribution over the four weekly increments as **a shared level-and-trend
factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier
on λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an
independent window-specific shock. The dominant uncertainties — where the current rate really is (the
level log errors have run +0.062, +0.099, +0.003, +0.041, −0.100, +0.005, −0.015, +0.055) and whether
the nine-week plateau breaks up or down (growth estimates span 0.9835–1.0421; regression CI
[0.9564, 1.0199]) — are by construction common to all four windows.

**I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1:
the window-specific component is still material (recent innovation sd 0.051 cases / 0.092 deaths) and
is *negatively* autocorrelated at lag 1 (r₁ = −0.203), which argues against ρ = 1.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile
(one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from
the median and shrink it, because a sum of imperfectly correlated deviations has smaller spread than
the arithmetic sum of the individual spreads. With approximately equal per-window spreads and uniform
ρ = 0.85, the shrink factor is sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h:

- h = 1: √1 / 1 = **1.000000**
- h = 2: √(2 + 1.7)/2 = √3.7/2 = 1.923538/2 = **0.961769**
- h = 3: √(3 + 5.1)/3 = √8.1/3 = 2.846050/3 = **0.948683**
- h = 4: √(4 + 10.2)/4 = √14.2/4 = 3.768289/4 = **0.942072**

Equal-spread approximation checked: case one-sd spreads are 468 × 0.118 = 55.2, 465 × 0.127 = 59.1,
461 × 0.139 = 64.1, 456 × 0.154 = 70.2 (max/min 1.27); deaths 36.3, 38.6, 41.9, 46.1 (1.27). Close
enough that the uniform factors are used directly; the residual effect is well inside rounding.

**Worked example (cases, lo90):** per-window deviations from the medians are −78, −83, −89, −97;
running sums −78, −161, −250, −347; shrunk by 1.000000/0.961769/0.948683/0.942072 → −78, −154.84 →
−155, −237.17 → −237, −326.90 → −327; subtracted from the median cumulatives 12834, 13299, 13760, 14216
→ **12756, 13144, 13523, 13889**.

**Worked example (deaths, hi90):** deviations +72, +77, +85, +95; running sums +72, +149, +234, +329;
shrunk → +72, +143.30 → +143, +221.99 → +222, +309.94 → +310; added to 6327, 6570, 6811, 7050 →
**6399, 6713, 7033, 7360**.

Every cumulative cell in the CSV is built this way: running sum of `new` deviations, shrunk, rounded to
the nearest integer, applied to the median cumulative.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L
below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416,
25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**Shoulder-fattening factor φ** (retained unchanged from previous rounds): 1.20 at the 45th/55th, 1.19
at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90,
**1.00 at 5/95**. So the 90% interval is exactly the lognormal one while the 50% interval is ~13% wider.
The effective exponents **w = φ·|z|** used for every cell are

| central interval | 10% | 20% | 30% | 40% | 50% | 60% | 70% | 80% | 90% |
|---|---|---|---|---|---|---|---|---|---|
| **w** | 0.150840 | 0.301427 | 0.450801 | 0.603060 | 0.762185 | 0.925760 | 1.108948 | 1.332864 | 1.644900 |

**Base σ for cases — two independent derivations.**

*Route 1, regression prediction sd*: s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0484157, n = 6,
Σ(t−t̄)² = 17.5, k = weeks from the regression centre (t = 2.5) to each horizon (t = 6, 7, 8, 9 → k =
3.5, 4.5, 5.5, 6.5). k²/17.5 = 0.700000, 1.157143, 1.728571, 2.414286; +1.166667 → 1.866667, 2.323810,
2.895238, 3.580953; √ → 1.366260, 1.524404, 1.701540, 1.892341; × s → **0.0662 / 0.0738 / 0.0824 /
0.0916**.

*Route 2, variance decomposition*: window-specific noise **0.090** (between the recent-8 estimate
0.0510 and the 16-week estimate 0.1170, nudged above the arithmetic midpoint 0.084 because the calm
estimate has only 7 df — its sampling SE is ≈ 0.051/√14 = 0.014, ±27% — and because a backlog or
republication break is not in the recent sample); λ₀ level uncertainty **0.060** (rms of the eight
realised level log errors = 0.0598); trend uncertainty **0.024/week** (between the slope SE 0.0116 and
the 0.0229 log-sd of the six structural estimates) × weeks from the anchor to each window mid-point
(0.5, 1.5, 2.5, 3.5) = 0.012, 0.036, 0.060, 0.084. Root-sum-square:
√(0.0081 + 0.0036 + 0.000144) = **0.10883**; √(0.0081 + 0.0036 + 0.001296) = **0.11400**;
√(0.0081 + 0.0036 + 0.003600) = **0.12369**; √(0.0081 + 0.0036 + 0.007056) = **0.13695**.

Two-route midpoints: 0.08752 / 0.09390 / 0.10305 / 0.11428. I publish
**cases base σ = 0.118 / 0.127 / 0.139 / 0.154**, i.e. **1.35 ×** the midpoints (last round 1.32 ×,
before that 1.37 ×). The multiple is held roughly where it was; the *absolute* σ falls by ~27% because
both input routes shrank on the Mon–Sun alignment (s 0.0692 → 0.0484; window noise 0.133 → 0.090).

Why this narrowing is defensible, and why it is not larger:
- **For:** the anchor-aligned regression residual sd is 0.0484 with six points; the last eight weekly
  innovations have sd 0.0510 against 0.1170 over sixteen; the series has held a 442–508 band for nine
  weeks; both reporting routes agree at the anchor and the anchor SitRep is a corrigé; seventeen
  rounds have produced zero 90%-band breaches against ≈1.7 expected.
- **Against (so not narrower):** s rests on 4 df; the 2.3× calming could itself be a temporary regime;
  the 13,393-case investigation pool is 117 days stale with the 07-22 dump as in-repo precedent; INSP
  demonstrably republishes; and the September record (586 → 383 in three weeks, −35%) shows this series
  *can* move far faster than the plateau suggests. The +4 lo90 of 359 is ~25% below the median, which
  covers a decline of that character; a much narrower band would not.

**Base σ for deaths = 1.25 × cases: 0.148 / 0.159 / 0.174 / 0.193.** Grounds:
- the death regression residual sd is 0.0789 against 0.0484 for cases — **ratio 1.63**; the death slope
  CI is 0.1047 wide in logs against 0.0643 for cases — also **1.63**;
- the death weekly innovation sd is 0.1407 against 0.1170 full-period (**1.20**), 0.0922 against 0.0518
  on the last five changes (**1.78**);
- the realised death level log errors (+0.219, −0.002, −0.174, +0.078, +0.014, **−0.006**; rms
  **0.119**) are about twice the case figure (0.0598).
  1.25 is set between the innovation-ratio reads (1.20–1.78) and well below the regression reads
  (1.63), because the six death structural estimates agree *better* than the case ones (log-sd 0.0200
  vs 0.0229), which argues the other way.
  Cross-check against the deaths' own two routes: route 1 (s_D = 0.0789115 × the same √-factors) gives
  0.1078/0.1203/0.1343/0.1493; route 2 (window noise 0.125, level uncertainty 0.119, trend 0.020/week)
  gives 0.1729/0.1752/0.1797/0.1862; midpoints 0.1403/0.1477/0.1570/0.1678. The published death σ is
  **1.05/1.08/1.11/1.15 ×** those midpoints — i.e. in multiple terms *less* generous than the 1.35
  applied to cases, which is the right outcome given that the death route 2 already carries a large
  level term driven by one old +0.219 miss.

**Right skew cut: σ_L = 0.943396 × base, σ_R = 1.056604 × base (σ_R/σ_L = 1.12**, down from 1.18).
The prior round's wider skew rested specifically on the isolation-occupancy surge; that surge has
reversed completely (weekly mean 1950.7 → 1180.0, back to the October plateau of ~1005–1016), and the
one-day fall of ~960 on 11-23 against a +69 case increment shows the bulge was discharged, not
confirmed (§5.3). A modest right skew is retained because the asymmetric channels that remain are
genuinely one-sided: the 117-day-stale 13,393-case investigation pool with the 07-22 dump precedent,
and INSP republication. There is no mechanism by which a *downward* reporting surprise of comparable
size can occur — confirmations already made are not subtracted.

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.111321 | 0.124679 | 0.139623 | 0.156377 |
| +2 | 0.119811 | 0.134189 | 0.150000 | 0.168000 |
| +3 | 0.131132 | 0.146868 | 0.164151 | 0.183849 |
| +4 | 0.145283 | 0.162717 | 0.182075 | 0.203925 |

**Why they grow with horizon.** (i) Trend direction is genuinely two-sided: the slope CI
[0.9564, 1.0199] straddles 1, five of eleven growth estimates are ≥ 1 and six are < 1, and whether the
nine-week plateau is a plateau or the top of a slow decline cannot be resolved from this data.
(ii) Both tails stay open: upside = the stale investigation pool, republication, three consecutive
rising weeks, the 4-week fit at 1.0169; downside = 16-/12-step trends at 0.9884/0.9835, both block
reads below 1, r₁ = −0.203 after two positives, and the September precedent of a 35% fall in three
weeks. (iii) Only the shared level error is common; window noise and trend error accumulate.

**Worked example (+1 cases, median 468, σ_L = 0.111321, σ_R = 0.124679):**
lo90 = 468 × e^(−1.6449 × 0.111321) = 468 × e^(−0.183112) = 468 × 0.832675 = 389.69 → **390**;
lo50 = 468 × e^(−0.762185 × 0.111321) = 468 × e^(−0.084847) = 468 × 0.918652 = 429.93 → **430**;
hi50 = 468 × e^(+0.762185 × 0.124679) = 468 × e^(0.095028) = 468 × 1.099690 = 514.65 → **515**;
hi90 = 468 × e^(1.6449 × 0.124679) = 468 × e^(0.205085) = 468 × 1.227630 = 574.53 → **575**.
Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

**Worked example (+1 deaths, median 245, σ_L = 0.139623, σ_R = 0.156377):**
lo90 = 245 × e^(−0.229666) = 245 × 0.794799 = 194.73 → **195**;
hi90 = 245 × e^(0.257225) = 245 × 1.293328 = 316.87 → **317**.

### 7.3 Reading the bounds

- **+1 cases lo90 = 390/week = 55.7/day**, 0.83 × λ₀ — below every week since w/e 09-27 (383). The
  "the plateau has just broken downward" corner.
- **+1 cases hi90 = 575/week = 82.1/day**, +22% on λ₀ and above every week since w/e 09-06 (586 is the
  nearest) — the batch-confirmation / republication corner.
- **+4 cases lo90 = 359/week**, −24% on λ₀: a sustained ≈0.93/week decline for four straight weeks,
  which is milder than the observed September descent (0.88/week) and therefore genuinely reachable.
- **+4 cases hi90 = 596/week**, +27% on λ₀ — above every week since w/e 09-06.
- **+1 deaths lo90 = 195/week = 27.9/day** — just above the lowest observed week of the outbreak in
  this window (192, w/e 09-27). A real floor, kept well above zero by the ~1832 deaths owed by the
  unresolved pool.
- **+4 deaths hi90 = 334/week = 47.7/day**, +37% on λ_D — below the outbreak's highest week (367).
- **CFR coherence at +4:** hi90 deaths 7360 / hi90 cases 14676 = 0.5015; median 7050/14216 = 0.4959;
  lo90 6841/13889 = 0.4925. All near the ~0.52 incremental ratio blended with the 0.49183 anchor CFR
  and far below the 0.64001 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is
  7360 − 6082 = **1278** against ~1832 owed by the unresolved pool alone — feasible, not arithmetically
  impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 185, 198, 215, 237 · 50%: 85, 91, 99, 108
- cases cumulative — 90%: 185, 369, 567, 787 · 50%: 85, 169, 261, 361
- deaths new — 90%: 122, 130, 142, 157 · 50%: 56, 59, 64, 71
- deaths cumulative — 90%: 122, 242, 374, 519 · 50%: 56, 111, 170, 236

`new` 90% widths as a fraction of the median are strictly increasing: cases 0.395 → 0.426 → 0.466 →
0.520; deaths 0.498 → 0.535 → 0.589 → 0.657. Cumulative widths increase strictly with horizon for both
metrics, and are **below** the arithmetic sum of the four `new` widths as the ρ = 0.85 shrink requires
(cases 787 < 185 + 198 + 215 + 237 = 835; deaths 519 < 122 + 130 + 142 + 157 = 551).

Comparison with last round, like for like: +1 cases `new` 90% width moves 305 (9-day window) → 185
(7-day window); relative to the median **0.545 → 0.395**, a 28% relative narrowing. +4 cases `new`
relative width moves 0.725 → 0.520. +1 deaths `new` relative width moves 0.642 → 0.498. All three are
deliberate (§3 item 4, §7.2) and together form the largest single change this round.

---

## 8. Key assumptions, judgement calls and limitations

1. **Central case path = a near-flat plateau with a very mild fade: 0.995/0.995/0.990/0.990**
   (geometric mean 0.9925). Rests on: nine weekly totals 487, 463, 486, 508, 472, 458, 442, 454, 480
   with an 8-step endpoint trend of 0.9982; six structural estimates averaging 1.0064; long trends
   0.9884/0.9835; a 6-week fit of 0.9876 with CI [0.9564, 1.0199] and t = −1.08.
2. **λ₀ = 470 is a judgement call** (§5.1) — above the trailing-14 (467) and the regression fit (454),
   below the last week (480). It is driven by the documented +0.0188 mean level bias of this procedure
   over eight rounds and tempered by r₁ = −0.203. If the 480 week was a one-off, the +1 median is ~2%
   high; if the three-week rise is real, it is ~2% low. Both are inside the central 20% band.
3. **No turning point is imposed in either direction.** I do not assert the plateau breaks downward in
   December, and I do not extrapolate the three-week uptick. The one-sided reads (3-week fit 1.0421,
   momentum 1.0573) are explicitly *not* followed.
4. **Death medians rest on a ≈0.523 death:case ratio**, reset down from last round's 0.535–0.550 after
   that ratio over-predicted. The three death routes agree to 1.2%, which is why the death median is
   the better-determined of the two metrics this round, despite its wider published σ.
5. **ρ = 0.85 across horizons** is an assumption, not an estimate; it is the only dependence input and
   it determines the cumulative widths (§7.1). A lower ρ would narrow the far-horizon cumulative bands.
6. **The width narrowing is the riskiest choice this round.** It follows from the Mon–Sun alignment's
   much smaller residual and innovation sds, and from a 17-round clean 90% record. If the series
   reverts to its August–September volatility, these bands are too tight. The retained 1.35 × multiple
   on the two-route midpoints, the fat shoulders and the 1.12 right skew are the hedges.
7. **Data too thin for a defensible forecast, so not attempted:** suspected cases and suspected deaths
   (stale since 2026-08-04 and 2026-07-11); any sub-national or health-zone breakdown (absent from the
   processed series); any intervention effect (no vaccination, therapeutic or response-capacity data in
   the repository); Uganda / spillover (frozen at 20 cases since 2026-06-21, file ends 2026-07-28).
   Isolation occupancy is used **directionally only** because of its duplicate and implausible readings.
8. **Reporting-artifact watch.** No right-truncation, backlog dump or testing-scale-up step is visible
   in the nine-week window; the mid-November isolation surge was the one candidate artifact and it
   resolved without a matching confirmation surge. If INSP republishes a corrected SitRep inside the
   window, the +1 and +2 outturns could step; that risk is carried in the right tail, not the median.

## 9. Self-check

- Header matches the required string exactly; **16 rows** (2 metrics × 2 types × 4 horizons); `country`
  = DRC throughout.
- Ordering lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90 verified for all 16 rows; all values are
  non-negative integers.
- `new` at +1 covers 2026-11-30 … 2026-12-06 (7 days, `days_from_anchor` = 7); +2…+4 each cover the
  7 days ending 12-13, 12-20, 12-27 (`days_from_anchor` 14, 21, 28).
- `+1` cumulative = anchor + `+1` new at **every** quantile: checked cell by cell, e.g. cases
  12366 + 390 = 12756, 12366 + 468 = 12834, 12366 + 575 = 12941; deaths 6082 + 195 = 6277,
  6082 + 245 = 6327, 6082 + 317 = 6399.
- Cumulative quantiles are ≥ the anchors (12366 / 6082) and non-decreasing across horizons at every
  quantile level (e.g. cases lo90 12756 → 13144 → 13523 → 13889; deaths hi90 6399 → 6713 → 7033 → 7360).
- Every CSV value traces to §5.4 (case medians), §6.4 (death medians), §7.2 (quantile exponents and
  sds) and §7.1 (cumulative shrinkage), with the worked examples shown.
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv` (counts) or
  `data/processed/DRC_numerical_data_daily_metadata.json` / `outdated_INSP_reports.csv` /
  `data/processed/uganda/*` (provenance and staleness). No external or remembered figure is used.
