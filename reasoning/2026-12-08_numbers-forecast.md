# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date 2026-12-08** (Tuesday) · information cutoff 2026-12-08T18:00Z · country **DRC only**
**Output:** `forecasts/numbers/2026-12-08.csv` (16 rows)

Scope: reported **confirmed** cases and confirmed deaths in the DRC national series. Not curve-shape
change, not spillover, not under-ascertainment. Population-level surveillance counts only. No
operational biological, laboratory, clinical or protocol content is used, sought or reproduced; the
sources read here are count tables and provenance metadata.

---

## 1. Sources read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` (whole file, 197 data rows, 2026-05-14 → **2026-12-05**) | The entire count basis: anchor, daily and weekly increments, isolation occupancy, recoveries |
| `data/processed/DRC_numerical_data_daily_metadata.json` (whole file) | Provenance; latest fetched values; stale columns; INSP SitRep **N205 `corrige_VF`**; GitHub/parser conflict log |
| `data/processed/outdated_INSP_reports.csv` (all 6 lines) | Republication history — 5 entries, latest **2026-10-05**, unchanged for 9 rounds |
| `data/processed/README_bdbv2026_mobility_data.md` (listed; mirror is static/pre-outbreak) | No temporal driver for Dec 2026 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda frozen at 20 cases / 2 deaths; file ends 2026-07-28. Contributes nothing to a DRC count forecast |
| `forecasts/numbers/2026-12-01.csv`, `forecasts/numbers/2026-11-24.csv`, `forecasts/numbers/2026-11-17.csv` | Prior published quantiles, for scoring |
| `reasoning/2026-12-01_numbers-forecast.md` (whole file) | Prior method, σ and ρ conventions, baseline conventions, realised level-error history. A prior, not a template to copy |

### Data-quality notes taken from the files themselves

1. Metadata agrees with the combined CSV at the anchor: `latest_date 2026-12-05`,
   `national_cumulative_confirmed_cases` = **12758**, `national_cumulative_confirmed_deaths` = **6332**,
   recovered 3596, isolation 1019. Two routes (curated GitHub feed and the INSP SitRep fallback) agree.
2. The anchor SitRep is `SitRep_N205_05-12-2026_corrige_VF.pdf` — a *corrigé* version, i.e. already
   revised upstream, which slightly reduces near-anchor revision risk (same as last round's N199).
3. Three columns remain long stale: `national_cumulative_suspected_cases` (270, 2026-08-04),
   `national_cumulative_suspected_deaths` (91, 2026-07-11),
   `national_suspected_cases_under_investigation` (**13393, 2026-08-04 — 123 days stale**). The metadata
   lists all three under `insp_fallback.missing_columns` for 2026-12-05, so they were not re-reported.
4. Missing rows/cells in the window used: **no row for 2026-11-02**; cases and deaths **blank on
   2026-10-07 and 2026-10-08**; isolation blank on 2026-10-25. None falls on a Saturday or Sunday, so
   every weekly increment below is the difference of two observed cumulative endpoints and is exact.
5. `national_suspected_cases_in_isolation` has duplicate consecutive readings (1681/1681, 1743/1743 in
   mid-November) and implausible jumps (651 on 11-09 → 1676 on 11-11; 2124 on 11-22 → 1161 on 11-23).
   Used **directionally only**, never as a level.
6. `github_parser_conflicts` shows repeated parser failures (values of "4"/"2" for cumulative cases and
   deaths on several October dates) resolved in favour of the GitHub feed. This is a reminder that the
   pipeline can mis-read a SitRep; it is priced into width, not into the median.

### Intervention effects

The repository contains **no** vaccination-coverage series, no ring-vaccination or therapeutic-deployment
record, no response-capacity indicator and no narrative source; the mobility mirror is static or
pre-outbreak. I therefore cannot attribute the autumn/winter plateau, the mid-November isolation surge
and its reversal, or the current fall in isolation occupancy to any specific pharmaceutical or
non-pharmaceutical intervention. I neither insert a step-change for one nor exclude one. The forecast is
empirical: level, weekly ratio and death:case ratio read off the series, attributed to nothing.

---

## 2. Frame (verified against the files, not taken on trust)

- `forecast_date` = **2026-12-08**, a Tuesday. Consistent with the series: the prior round established
  2026-11-29 as a Sunday, so 11-30 Mon … 12-05 **Sat**, 12-06 Sun, 12-07 Mon, **12-08 Tue** ✔.
- `anchor_date` = **2026-12-05** — the last row of `DRC_numerical_data_daily.csv` and the latest date at
  or before the cutoff with a reported cumulative confirmed case or death value. It is a **Saturday**.
- Anchors: `national_cumulative_confirmed_cases` = **12758**; `national_cumulative_confirmed_deaths` =
  **6332**.
- First four Sundays strictly after 2026-12-08: **2026-12-13 (+1)**, **2026-12-20 (+2)**,
  **2026-12-27 (+3)**, **2027-01-03 (+4)** ✔ (matches the runtime contract).
- `days_from_anchor`: 12-05 → 12-13 = **8**; → 12-20 = **15**; → 12-27 = **22**; → 01-03 = **29**.
- `new` at **+1** = the increase over 2026-12-06 … 2026-12-13 inclusive — an **8-day bridging interval**
  (Sun, Mon, Tue, Wed, Thu, Fri, Sat, Sun: a full week **plus an extra Sunday**). `new` at +2…+4 = the
  7 days ending each horizon date. `cumulative` = anchor + the sum of `new` on each path.
- **Grid choice.** Because the anchor is a Saturday, all weekly increments below are read on the
  **Sun–Sat grid ending each Saturday**, so that the last complete week ends exactly at the anchor and
  no horizon window straddles a partially-observed week. Last round used a Mon–Sun grid (its anchor was a
  Sunday). This re-alignment matters — see §7.2 — and is itself a judgement call, named here.

---

## 3. Scoring the previous rounds

### 3.1 The 2026-12-01 round (+1 target 2026-12-06) — *partially* observable

The 2026-12-01 round anchored at 2026-11-29 (cases 12366, deaths 6082) and forecast a clean 7-day +1
window 2026-11-30 … 2026-12-06. The series now ends **2026-12-05**, so **6 of those 7 days are
observed**; the seventh (Sunday 12-06) is not. Observed 11-30 … 12-05:

- cases 12758 − 12366 = **392** in 6 days (65.3/day)
- deaths 6332 − 6082 = **250** in 6 days (41.7/day)

Prorating to 7 days (crude, but the only like-for-like available): cases 392 × 7/6 = **457.3**,
deaths 250 × 7/6 = **291.7**.

| metric | 2026-12-01 median (7 d) | prorated outturn | log error ln(obs/med) |
|---|---|---|---|
| cases new +1 | 468 | 457.3 | ln(0.977137) = **−0.023128** (forecast ~2.3% high) |
| deaths new +1 | 245 | 291.7 | ln(1.190612) = **+0.174461** (forecast ~16% low) |

Where those sit in the published bands (using that round's σ_L/σ_R and the shared exponents w):
cases, −0.023128/0.111321 = −0.2078 → between the 45th (w = 0.150840) and the median → ≈ **42nd
percentile**. Deaths, +0.174461/0.156377 = **+1.1157** in w-units → between hi70 (w = 1.108948) and
hi80 (1.332864) → ≈ **85th–86th percentile**. Both inside the 90% band, but the deaths outturn is in
the upper shoulder.

Caveat, stated plainly: the prorating assumes the missing Sunday behaves like the average of the other
six days. Recent Sundays have run **below** average (§5.2), so the true 7-day case outturn is probably a
little *below* 457 and the true death outturn a little below 292. That makes the case median look
slightly worse and the death median slightly better than the table — but the sign of both errors is
secure.

### 3.2 The 2026-11-24 round (+1 target 2026-11-29) — fully observed, re-checked

Observed: cases 12366 − 11762 = 604 vs median 560 (≈64th pct); deaths 6082 − 5775 = 307 vs median 299
(≈54th pct). Both inside the central 50% band.

### 3.3 The 2026-11-17 round (+2 target 2026-11-29) — fully observed

Window 11-23…11-29: cases 12366 − 11886 = **480** vs median 448 → ln(480/448) = +0.068993, i.e. the
outturn was ~7.1% above the median (upper shoulder, inside 80%). Deaths 6082 − 5832 = **250** vs median
235 → +6.2% above the median, similarly placed.

### 3.4 Running record and what I changed because of it

Across the last three scoreable targets the case median was **low, low, slightly high** and the death
median was **low, low, clearly low**. No 90%-band breach has occurred in 18 rounds (expected ≈1.8;
P(0 breaches | calibrated) = 0.9¹⁸ = 0.150 — this is now weak evidence that the bands are a touch wide,
but not strong enough to narrow on).

**Four changes made this round, each traceable to a specific miss:**

1. **The death level is reset sharply upward.** The 12-01 round set λ_D = 244 and a same-window
   death:case ratio of ≈0.523; the realised week to 12-05 ran **276 deaths on 440 cases, a ratio of
   0.627**, and the 14/21/28-day aggregates have moved to 0.557/0.553/0.549. λ_D is raised to **255**
   and the ratio path to **0.548–0.557** (§6). This is the single largest change this round.
2. **I resist extrapolating the death spike.** The death series' own short-run fits are now *above* 1
   (3-week 1.068, 5-week 1.047), but the lagged structure explains the spike: the w/e 11-28 **case**
   week was high (497) and the w/e 12-05 **death** week followed it (276). The w/e 12-05 case week is
   low (440), so the lagged route predicts deaths easing back to ~240–250. I therefore publish a death
   path that **steps down** from 276 (§6.4), explicitly against the short-run death fits.
3. **Widths are widened ~12% for cases and ~16% for deaths**, reversing part of last round's large
   narrowing. On the anchor-aligned Sun–Sat grid the series is **noisier** than the Mon–Sun grid
   suggested: regression residual sd 0.0596 (was 0.0484) and recent-8 weekly innovation sd 0.0861 (was
   0.0510). Last round's narrowing was partly a grid artifact (§7.2). The deaths widening is also a
   direct response to the +0.174 level miss in §3.1.
4. **Right skew trimmed 1.12 → 1.10.** The downside now has corroboration it lacked last round:
   isolation occupancy has fallen to **1019** on 12-05, its lowest since 2026-11-08, declining on five of
   the last six days.

---

## 4. The data window

Weekly increments on the **Sun–Sat grid ending each Saturday** (later cumulative − earlier cumulative;
both endpoints observed in every row):

| wk # | week ending (Sat) | cum. cases | new cases | cum. deaths | new deaths | d:c ratio |
|---|---|---|---|---|---|---|
| 0 | 08-01 | 3748 | — | 1657 | — | — |
| 1 | 08-08 | 4294 | 546 | 1960 | 303 | 0.555 |
| 2 | 08-15 | 4945 | 651 | 2325 | 365 | 0.561 |
| 3 | 08-22 | 5514 | 569 | 2642 | 317 | 0.557 |
| 4 | 08-29 | 6041 | 527 | 2911 | 269 | 0.510 |
| 5 | 09-05 | 6604 | 563 | 3175 | 264 | 0.469 |
| 6 | 09-12 | 7200 | 596 | 3475 | 300 | 0.503 |
| 7 | 09-19 | 7672 | 472 | 3699 | 224 | 0.475 |
| 8 | 09-26 | 8067 | 395 | 3901 | 202 | 0.511 |
| 9 | 10-03 | 8544 | 477 | 4114 | 213 | 0.447 |
| 10 | 10-10 | 8978 | 434 | 4336 | 222 | 0.512 |
| 11 | 10-17 | 9455 | 477 | 4561 | 225 | 0.472 |
| 12 | 10-24 | 9964 | 509 | 4841 | 280 | 0.550 |
| 13 | 10-31 | 10467 | 503 | 5103 | 262 | 0.521 |
| 14 | 11-07 | 10920 | 453 | 5323 | 220 | 0.486 |
| 15 | 11-14 | 11376 | 456 | 5568 | 245 | 0.537 |
| 16 | 11-21 | 11821 | 445 | 5810 | 242 | 0.544 |
| 17 | 11-28 | 12318 | 497 | 6056 | 246 | 0.495 |
| **18** | **12-05** | **12758** | **440** | **6332** | **276** | **0.627** |

**Daily reconciliation of the anchor week** (11-29 … 12-05). Cases: +48, +60, +58, +66, +67, +51, +90 =
440 ✔. Deaths: +26, +40, +40, +47, +49, +31, +43 = 276 ✔. No single-day spike explains the death week:
six of the seven days ran 40–49 against a recent norm of ~35.

**The central fact: a ten-week plateau in cases.** Weeks 9–18 are 477, 434, 477, 509, 503, 453, 456,
445, 497, 440 — sum **4691**, mean **469.1**, range 434–509, first 477 and last 440. The first five sum
2400 (mean 480.0), the last five 2291 (mean 458.2): ratio 458.2/480.0 = 0.954583, ln = −0.046466, /5 =
−0.0092932 → **0.99075/week**. A ten-week log-linear fit (§5.2) gives **0.9966/week**. There is no
turning point in these numbers — only a very slow drift.

**Deaths over the same ten weeks:** 213, 222, 225, 280, 262, 220, 245, 242, 246, 276 — sum **2431**,
mean **243.1**. The last week (276) is the highest since w/e 10-24 (280) and the series' fourth-highest
week overall.

**Right-truncation / backlog check.** The anchor day 12-05 is the week's **largest** daily case
increment (+90), so there is no sign of right-truncation at the anchor. There is no backlog dump in the
window (the in-repo precedent, +369 cases / +236 deaths on 2026-07-22, is nothing like anything since).
The anchor SitRep is a corrigé. `outdated_INSP_reports.csv` has had no new entry since 2026-10-05.

---

## 5. Cases

### 5.1 Level at the anchor (λ₀)

| read | arithmetic | weekly rate |
|---|---|---|
| last week (w/e 12-05) | 12758 − 12318 | **440** |
| trailing 14 d | (12758 − 11821)/2 = 937/2 | **468.5** |
| trailing 21 d | (12758 − 11376)/3 = 1382/3 | **460.7** |
| trailing 28 d | (12758 − 10920)/4 = 1838/4 | **459.5** |
| 10-week plateau mean | 4691/10 | **469.1** |
| 10-week log-linear fit at wk 18 | e^6.13403132 (§5.2) | **461.3** |
| 6-week log-linear fit at wk 18 | e^6.1123975 (§5.2) | **451.4** |

I set **λ₀ = 460 cases/week** (65.7/day), as the mean of the same four reads used in previous rounds —
last week, 14-day, 21-day and plateau mean:
(440 + 468.5 + 460.7 + 469.1)/4 = 1838.3/4 = **459.6 → 460**.

Named judgement calls:

- This sits **above** the last observed week (440) and **below** the 14-day rate (468.5). The 440 week
  is the lowest in eight weeks; two of its days (Sun 11-29 +48, Mon 11-30 +60) were soft, and the
  lag-1 autocorrelation of the weekly case log-innovations is **r₁ = −0.251** (§5.2), so a below-trend
  week leans the next step up. Mean reversion is the reason λ₀ > 440.
- It is also almost exactly the 10-week regression fit (461.3), which is reassuring: two very different
  constructions land within 0.3%.
- Counter-evidence I did **not** follow: the last four days ran 66+67+51+90 = 274 → 68.5/day = 479/week,
  and the last three 69.3/day. Four days is too short a base to move λ₀ to ~475; it is instead one of
  the reasons the right tail is kept open.
- Realised level-error history of this four-read construction (ln(realised +1 rate / λ₀)): +0.062,
  +0.099, +0.003, +0.041, −0.100, +0.005, −0.015, +0.055, **−0.027** (the last from §3.1). Mean
  **+0.0137**, rms √(0.029339/9) = **0.0571**. The small residual downward bias is now smaller than it
  was, so no extra uplift is applied beyond the mean-reversion already embedded.

### 5.2 Growth: eight structural estimates, plus trends and noise

All logs natural. Key values used repeatedly: ln440 = 6.0867748, ln445 = 6.0980743, ln453 = 6.1158922,
ln456 = 6.1224928, ln477 = 6.1675165, ln497 = 6.2085900, ln503 = 6.2205902, ln509 = 6.2324478,
ln434 = 6.0730446.

- **6-week log-linear fit** on weeks 13–18 (503, 453, 456, 445, 497, 440), t = 0…5. Σln = 36.8524143,
  mean **6.14206905**. Deviations +0.0785211, −0.0261769, −0.0195763, −0.0439948, +0.0665209,
  −0.0552943 (Σ = 0 ✔). Σ(t−2.5)·dev = −0.1963028 + 0.0392654 + 0.0097882 − 0.0219974 + 0.0997814
  − 0.1382358 = **−0.2077010**; Σ(t−2.5)² = 17.5 → slope **−0.01186863** → **0.9882/week**.
  Fitted level at t = 5: e^(6.14206905 − 0.0296716) = e^6.1123975 = **451.4**.
- **5-week fit** (453, 456, 445, 497, 440): mean 6.12636482; Σ(t−2)·dev = 0.0209452 + 0.0038720 + 0
  + 0.0822252 − 0.0791800 = +0.0278624; /10 → +0.00278624 → **1.0028/week**.
- **4-week fit** (456, 445, 497, 440): mean 6.12898298; Σ(t−1.5)·dev = 0.0097353 + 0.0154544 + 0.0398035
  − 0.0633123 = +0.0016809; /5 → +0.00033618 → **1.0003/week**.
- **3-week fit** (445, 497, 440): Σ(t−1)·dev = ln440 − ln445 = −0.0112995; /2 → −0.00564975 →
  **0.9944/week**.
- **Fortnight blocks.** 11-22…12-05 = 937; 11-08…11-21 = 11821 − 10920 = 901. 937/901 = 1.039956;
  ln = 0.0391793; /2 → **1.0198/week**.
- **Three-week blocks.** 11-15…12-05 = 1382; 10-25…11-14 = 11376 − 9964 = 1412. 1382/1412 = 0.978754;
  ln = −0.0214752; /3 → **0.9929/week**.
- **Four-week blocks.** 11-08…12-05 = 1838; 10-11…11-07 = 10920 − 8978 = 1942. 1838/1942 = 0.946447;
  ln = −0.0550402; /4 → **0.9863/week**.
- **10-week log-linear fit** on weeks 9–18, t = 0…9. Σln = 61.4929397, mean **6.14929397**;
  Σ(t−4.5)² = 82.5; Σ(t−4.5)·dev = −0.0820013 + 0.2668729 − 0.0455563 − 0.1247307 − 0.0356481
  − 0.0167009 − 0.0402018 − 0.1280493 + 0.2075360 − 0.2813364 = **−0.2798159**; slope
  **−0.00339171** → **0.9966/week**. Fitted level at t = 9: e^(6.14929397 − 0.01526265) = e^6.13403132
  = **461.3**.

**Simple mean of the eight: 0.99766 → 0.9977/week**; log-sd of the eight = **0.0105**.

**Endpoint trends** (noisier, shown for completeness): 17-step 440/546 → 0.9874; 16-step 440/651 →
0.9758; 12-step 440/596 → 0.9750; 8-step 440/434 → 1.0017; 4-step 440/453 → 0.9927. The 16- and
12-step reads are steep only because their start weeks (651, 596) are the series' two highest; this is
exactly why I lean on the fits and blocks rather than on endpoint ratios.

**Regression residual sd (6-week).** Residuals +0.0488495, −0.0439798, −0.0255106, −0.0380605,
+0.0843238, −0.0256227 (Σ = 0 ✔); Σr² = 0.00238627 + 0.00193422 + 0.00065079 + 0.00144860 + 0.00711050
+ 0.00065652 = **0.01418690**; /4 = 0.00354673 → **s = 0.0596**. Slope SE = 0.0596/√17.5 = 0.0142362;
t₄ = 2.776 → ±0.0395197 → slope CI [−0.0513883, +0.0276511] → **weekly-ratio 95% CI [0.9499, 1.0280]**,
straddling 1.0 with t = −0.0118686/0.0142362 = **−0.83** (indistinguishable from flat).

**Noise structure.** The seventeen week-to-week log changes sum to −0.2158453 → mean −0.01269678
(= the 17-step trend ✔). Σx² = 0.24512460; Σ(x−m)² = 0.24512460 − 17(0.01269678)² = **0.24238403**;
/16 → **innovation sd 0.1231**. Over the **last 8** changes only: Σ(x−m)² = 0.05191250, /7 → **sd
0.0861**. Lag-1 autocovariance over 16 pairs = −0.0607367/17 = −0.00357275; variance 0.24238403/17 =
0.01425788 → **r₁ = −0.251**.

> The contrast with last round matters: on the Mon–Sun grid the same series gave s = 0.0484 and a
> recent-8 innovation sd of 0.0510; on the anchor-aligned Sun–Sat grid it gives 0.0596 and 0.0861. The
> weekly totals are sensitive to where the week boundary falls, so last round's 27% narrowing of σ was
> partly measuring a grid, not a calming of the epidemic. §7.2 acts on this.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — now clearly falling.** Weekly means on the Sun–Sat grid:
w/e 11-07 = 6089/6 = **1014.8** (no 11-02 row); w/e 11-14 = 8548/7 = **1221.1**; w/e 11-21 = 13212/7 =
**1887.4**; w/e 11-28 = 9190/7 = **1312.9**; **w/e 12-05 = 8039/7 = 1148.4**. Within the anchor week the
daily path is 1194, 1197, 1244, 1194, 1117, 1074, **1019** — down 18% from 12-02 to 12-05, and 1019 is
the lowest reading since 2026-11-08 (966). The November alert surge is fully unwound and occupancy is
now below its October plateau. Directionally this supports a flat-to-mildly-declining confirmed-case
path and is the main new reason the right skew is trimmed (§7.2). It is **not** used as a level.

**`national_cumulative_recovered_cases` — rising.** Weekly: w/e 11-07 2940 − 2824 = 116; w/e 11-14
3083 − 2940 = 143; w/e 11-21 3265 − 3083 = 182; w/e 11-28 3406 − 3265 = 141; **w/e 12-05 3596 − 3406 =
190**. Recoveries lag confirmation by ~2–3 weeks. Used only for the resolved-outcome ratio in §6.3.

**`national_suspected_cases_under_investigation`:** 13393 at 2026-08-04, now **123 days stale**. An
unresolved pool of that nominal size keeps batch confirmation theoretically live (07-22 precedent:
+369 cases in one day). Priced into the **right tail only**, never the median.

**Report revision:** `outdated_INSP_reports.csv` unchanged since 2026-10-05 (9 rounds). The anchor
SitRep is a corrigé. Both reduce near-anchor revision risk — but the `github_parser_conflicts` log shows
the pipeline *has* mis-parsed SitReps repeatedly, so revision risk is not zero.

### 5.4 Central path for cases

**Weekly ratios: 0.993 (+1), 0.991 (+2), 0.989 (+3), 0.987 (+4).** Geometric mean:
0.993 × 0.991 = 0.984063; × 0.989 = 0.97313831; × 0.987 = 0.96048751; ln = −0.04031428; /4 =
−0.01007857 → **0.9900/week**.

Three named judgement calls:

1. **Slightly steeper than last round (0.9900 vs 0.9925).** Four things moved that way with the extra
   week of data: the ten-week first-half/second-half comparison (480.0 → 458.2, **0.9908/week**); the
   four-week blocks (0.9863); the six-week fit (0.9882); and isolation occupancy falling to an 8-week
   low with recoveries at a window high. All of the 0.25-point move is attributable to those.
2. **Still only *just* below 1, not a turning point.** The eight structural estimates average **0.9977**,
   the 10-week fit is 0.9966, and three of the eight are ≥ 1 (5-week 1.0028, 4-week 1.0003, fortnight
   blocks 1.0198). The 6-week slope has t = −0.83 and a CI of [0.9499, 1.0280] that straddles 1. The
   published path sits between the structural mean (0.9977) and the four-week blocks (0.9863).
   **No floor, end date, re-acceleration or epidemic end is imposed.**
3. **Mild steepening (0.993 → 0.987), not a constant ratio**, because the further out, the more weight
   the longer-window reads (all < 1) deserve relative to the short fits (≈1). The step is 0.2 points per
   week and the whole path stays well inside the slope CI.

**Bridging-interval scaling at +1 (named judgement call).** The +1 window is 8 days and contains **two
Sundays**. Over the last four complete weeks (11-08 … 12-05, 1838 cases, mean 65.64/day) the
day-of-week means are Sun 59.75, Mon 63.25, Tue 76.25, Wed 71.0, Thu 63.5, Fri 57.5, Sat 68.25
(Σ = 1838 ✔), i.e. relative factors 0.910, 0.964, 1.162, 1.082, 0.967, 0.876, 1.040. An 8-day Sun→Sun
window is therefore worth (7 + 0.910)/7 = **1.1300** weeks rather than the naive 8/7 = **1.1429**.
But the Sunday factor is unstable — October Sundays ran +96, +97, +88, +65 (above average) while
November Sundays ran +70, +56, +65, +48 (below). I therefore use the **midpoint, 1.136 weeks**, and
carry the residual ±0.6% in the width (§7.2). The baselines in §5.5 deliberately use the naive 8/7 so
that this adjustment is one of the things that has to earn its keep.

Medians:

- +1: 460 × 0.993 = 456.78 /week → × 1.136 = 518.90 → **519** (8 days, 64.9/day)
- +2: 456.78 × 0.991 = 452.67 → **453** (7 days, 64.7/day)
- +3: 452.67 × 0.989 = 447.69 → **448** (64.0/day)
- +4: 447.69 × 0.987 = 441.87 → **442** (63.1/day)

**Case medians (new): 519 / 453 / 448 / 442**; 29-day total **1862** (64.2/day).
**Cumulative:** 12758 + 519 = **13277** → +453 = **13730** → +448 = **14178** → +442 = **14620**.

Cross-checks. The +1 median is 64.9/day against 62.9/day in the anchor week, 66.9/day over 14 days,
65.6/day over 28 days, and 68.5/day over the last four days — i.e. squarely inside the recent daily
range. The 7-day-equivalent path 457 → 453 → 448 → 442 implies 440 → 442 over four weeks measured from
the *observed* last week, which is a 0.5% rise, because λ₀ steps **up** from 440 to 460 (mean reversion)
and then fades. That is the intended shape.

| scenario (29 days from anchor) | new cases | cum. at 2027-01-03 |
|---|---|---|
| flat at the last week (440/wk, 8/7 at +1) | 1823 | 14581 |
| flat at λ₀ = 460/wk (1.136 at +1) | 1903 | 14661 |
| **this forecast** | **1862** | **14620** |
| flat at the 10-week plateau mean (469.1/wk) | 1940 | 14698 |
| 6-week fit 0.9882/wk continued from 451.4 | 1817 | 14575 |
| 10-week fit 0.9966/wk continued from 461.3 | 1872 | 14630 |

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone. All use the **naive 8/7 = 1.142857** scaling at +1.

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 2027-01-03 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (440) | 503 | 440 | 440 | 440 | 1823 | 14581 |
| **B2** last week-on-week ratio (0.885312) continued from 440 | 445 | 345 | 305 | 270 | 1365 | 14123 |
| **B3** 6-week fit continued (451.4 at wk 18, × 0.9882/wk) | 510 | 441 | 436 | 430 | 1817 | 14575 |
| **B4** 4-week mean held constant (1838/4 = 459.5) | 525 | 460 | 460 | 460 | 1905 | 14663 |
| **this forecast** | **519** | **453** | **448** | **442** | **1862** | **14620** |

Arithmetic. B1: 440 × 1.142857 = 502.86 → 503. B2: 440/497 = 0.885312; 440 × 0.885312 = 389.54, ×
1.142857 = 445.19 → 445; then 389.54 × 0.885312 = 344.86 → 345 → 305.29 → 305 → 270.28 → 270. B3:
451.4 × 0.9882 = 446.07, × 1.142857 = 509.80 → 510; then 440.81 → 441, 435.61 → 436, 430.47 → 430.
B4: 459.5 × 1.142857 = 525.14 → 525.

Why the published path should beat all four:

- **B1 is the strongest competitor and I sit 2.1% above it.** Its defects: (i) its level is a *single*
  week (440) that is −0.86σ on the recent-8 innovation sd (ln(440/497) = −0.1218 vs sd 0.0861) and the
  lowest in eight weeks, while λ₀ averages four reads; (ii) it ignores r₁ = −0.251, which says a
  below-trend week is followed by an above-trend step; (iii) it then holds that low level flat for 29
  days even though seven of eight structural growth estimates and the plateau mean sit above 440.
- **B2** compounds that single −0.86σ innovation to 270 cases/week by +4 — 39% below anything in the
  last ten weeks — on one observation, against negative lag-1 autocorrelation and against a daily rate
  that ran 68.5/day over the last four days. It is 27% below my total and is the baseline I most
  expect to beat.
- **B3** is the closest competitor from below (1817 vs 1862, 2.5% apart). The gap is deliberate: B3's
  level (451.4) sits below five of my six level reads, and its slope has t = −0.83 with CI
  [0.9499, 1.0280] — not distinguishable from flat, yet B3 compounds it for four weeks.
- **B4** is the nearest on totals (1905 vs 1862, 2.3% apart) but is a pure flat hold with **no trend
  term at all**, despite every multi-week block read (0.9929, 0.9863) and both long fits (0.9882,
  0.9966) sitting below 1.
- **None of the four adjusts the 8-day +1 window for its extra Sunday** (§5.4). That adjustment alone
  moves my +1 by −1.1% relative to a naive 8/7 and is grounded in 28 days of day-of-week data.
- All four are **points**; the published forecast is a calibrated distribution with 18 rounds of
  interval history behind its width calibration (§7.2).

---

## 6. Deaths

### 6.1 Level at the anchor (λ_D)

Last week **276**; trailing 14 d (6332 − 5810)/2 = 522/2 = **261.0**; trailing 21 d (6332 − 5568)/3 =
764/3 = **254.7**; trailing 28 d (6332 − 5323)/4 = 1009/4 = **252.25**; 10-week mean 2431/10 = **243.1**;
6-week fit at wk 18 = e^5.55463152 = **258.4**.

The four-read construction used for cases gives (276 + 261.0 + 254.7 + 243.1)/4 = 1034.8/4 = **258.7**.
I publish **λ_D = 255 deaths/week**, a hair below it. Named reason: the four-read mean leans twice on
the 276 week (directly and through the 14-day rate), and §6.4 route C shows that week is the lagged
echo of the high 497-case week, not a new level. 255 still sits above every one of the last five weeks
except 276, and is a 4.5% *upward* revision of last round's 244.

### 6.2 Death growth

ln220 = 5.3936276, ln242 = 5.4889377, ln245 = 5.5012582, ln246 = 5.5053316, ln262 = 5.5683445,
ln276 = 5.6204009.

- **6-week fit** (262, 220, 245, 242, 246, 276), t = 0…5: Σln = 33.0779005, mean **5.51298342**;
  deviations +0.0553611, −0.1193558, −0.0117252, −0.0240457, −0.0076518, +0.1074175 (Σ = 0 ✔);
  Σ(t−2.5)·dev = −0.1384028 + 0.1790337 + 0.0058626 − 0.0120229 − 0.0114777 + 0.2685438 =
  **+0.2915367**; /17.5 → slope **+0.01665924** → **1.0168/week**. Fitted at t = 5 = e^5.55463152 =
  **258.4**.
- **5-week fit** (220, 245, 242, 246, 276): Σ(t−2)·dev = 0.2165672 + 0.0006530 + 0 + 0.0034204 +
  0.2369794 = +0.4576200; /10 → **1.0468/week**.
- **4-week fit** (245, 242, 246, 276): Σ(t−1.5)·dev = 0.0415859 + 0.0200222 − 0.0118253 + 0.1371282 =
  +0.1869110; /5 → **1.0381/week**.
- **3-week fit** (242, 246, 276): Σ(t−1)·dev = ln276 − ln242 = 0.1314632; /2 → **1.0679/week**.
- **Fortnight blocks.** 522 vs 487 (5810 − 5323); 522/487 = 1.071869; ln = 0.0694033; /2 →
  **1.0353/week**.
- **Three-week blocks.** 764 vs 727 (5568 − 4841); 764/727 = 1.050894; ln = 0.0496428; /3 →
  **1.0167/week**.
- **Four-week blocks.** 1009 vs 987 (5323 − 4336); 1009/987 = 1.022290; ln = 0.0220448; /4 →
  **1.0055/week**.
- **Endpoint trends.** 17-step 276/303 → **0.9945**; 12-step 276/300 → **0.9931**; 8-step 276/222 →
  **1.0276**; 4-step 276/220 → **1.0583**.

Residual sd (6-week): residuals +0.0970092, −0.0943669, −0.0033956, −0.0323753, −0.0326407, +0.0657694;
Σr² = **0.02476660**; /4 → **s_D = 0.0787**. Slope SE = 0.0787/4.1833 = 0.0188096; ×2.776 → CI
[−0.0355563, +0.0688747] → **ratio CI [0.9651, 1.0713]**.
Death weekly innovation sd: 17 changes → Σ(x−m)² = 0.30642237, /16 → **0.1384**; last 8 → **0.1209**.
Mean of the eight structural estimates = **1.0277** — but see the warning below.

> **I do not use 1.0277.** Seven of the eight structural estimates include the w/e 12-05 week, whose
> +0.1151 log step is +0.74σ on the recent-8 death innovation sd and which §6.4 route C explains
> mechanically. Compounding 1.0277 for four weeks would give 276 × 1.0277⁴ ≈ 308 deaths/week by +4 while
> the case path declines — an implied same-window ratio of 308/442 = 0.70, far above anything ever
> observed in this series. The long-horizon death trends (0.9945, 0.9931) point the other way.

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 5323/10920 = 0.48746 (11-07) · 5568/11376 = 0.48945 · 5810/11821 = 0.49150 ·
6056/12318 = 0.49163 · **6332/12758 = 0.49632 (12-05)**. Weekly moves +0.00199, +0.00205, +0.00013,
+0.00469 → 4-week drift **+0.00222/week** (the previous 4-week drift was ≈+0.0013, so the drift has
accelerated).

**Same-window death:case aggregates ending at the anchor:** 7-day 276/440 = **0.6273**; 14-day
522/937 = **0.5571**; 21-day 764/1382 = **0.5528**; 28-day 1009/1838 = **0.5490**.
Mean of the four = 2.2862/4 = **0.5716**; mean of the three multi-week reads = **0.5530**.
Last five weekly ratios: 0.486, 0.537, 0.544, 0.495, 0.627.

**Lagged (1-week) ratio** — deaths in week *t* against cases in week *t−1*: 220/503 = 0.437,
245/453 = 0.541, 242/456 = 0.531, 246/445 = 0.553, **276/497 = 0.555**. Mean of the last four =
2.1796/4 = **0.5449**, and the last four span only 0.531–0.555. The lagged alignment is **much tighter**
than the contemporaneous one (0.486–0.627) over the same weeks. That is the structural finding of this
round: **the death spike is the echo of the 497-case week**, and the 440-case week implies the next
death week eases to ≈ 440 × 0.545 = 240.

I set the **same-window ratio path at 0.548 / 0.551 / 0.554 / 0.557** — starting just below the
three-aggregate mean (0.5530) and drifting +0.003/week. Named reasons: (i) the 0.627 week should
mean-revert; (ii) in a mildly declining case trend the contemporaneous ratio is mechanically nudged up
by the case-to-death lag; (iii) cumulative CFR is still drifting up at +0.0022/week. Working band
[0.47, 0.63]; the whole path stays below the highest observed weekly ratio (0.627) and far below the
resolved-outcome ratio.

**Resolved-outcome CFR at the anchor:** 6332/(6332 + 3596) = 6332/9928 = **0.63779**. Unresolved
confirmed pool = 12758 − 6332 − 3596 = **2830**, which at that ratio alone owes ≈ 2830 × 0.63779 =
**1805 further deaths**. This is the capacity argument: weekly reported deaths are not supplied only by
weekly new confirmations, which keeps the lower bound well above zero and makes the upper tail
physically available.

### 6.4 Central path for deaths — three routes, then a blend

- **(A) Same-window ratio on the case medians.** 519 × 0.548 = **284.41**; 453 × 0.551 = **249.60**;
  448 × 0.554 = **248.19**; 442 × 0.557 = **246.19**. Total **1028.39**.
- **(B) Direct death-series extrapolation** from λ_D = 255 with death weekly ratios
  0.995 / 0.992 / 0.990 / 0.988 (near-flat near term, fading slowly; deliberately *not* the death
  series' own short-run fits — see the box in §6.2 — and deliberately a touch flatter than the case
  ratios because deaths lag cases): 255 × 0.995 = 253.73 /wk → × 1.136 = **288.24**;
  253.73 × 0.992 = **251.70**; × 0.990 = **249.18**; × 0.988 = **246.19**. Total **1035.31**.
- **(C) Lagged ratio 0.545 on the case series shifted back one window.** +1 is driven by the observed
  anchor-week case rate 440/wk scaled to the 8-day window: 440 × 1.136 = 499.84 → × 0.545 = **272.41**;
  +2 ← the +1 case rate 456.78 → **248.95**; +3 ← 452.67 → **246.70**; +4 ← 447.69 → **243.99**.
  Total **1012.05**.

The three routes bracket 1012.1–1035.3, a **2.3% spread**. Blend with weights **1 / 1 / 0.5** (A and B
are the structurally distinct extremes; C shares its case input with A and is the noisier alignment):

- +1 = (284.41 + 288.24 + 0.5 × 272.41)/2.5 = 708.855/2.5 = 283.54 → **284**
- +2 = (249.60 + 251.70 + 0.5 × 248.95)/2.5 = 625.775/2.5 = 250.31 → **250**
- +3 = (248.19 + 249.18 + 0.5 × 246.70)/2.5 = 620.72/2.5 = 248.29 → **248**
- +4 = (246.19 + 246.19 + 0.5 × 243.99)/2.5 = 614.375/2.5 = 245.75 → **246**

**Death medians (new): 284 / 250 / 248 / 246** (29-day total **1028**).
**Cumulative:** 6332 → **6616** → **6866** → **7114** → **7360**.

| horizon | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 (8 d) | 284 | 35.5 | 6616 | 284/519 = 0.5473 | 6616/13277 = 0.49830 |
| +2 | 250 | 35.7 | 6866 | 250/453 = 0.5519 | 6866/13730 = 0.50007 |
| +3 | 248 | 35.4 | 7114 | 248/448 = 0.5536 | 7114/14178 = 0.50176 |
| +4 | 246 | 35.1 | 7360 | 246/442 = 0.5566 | 7360/14620 = 0.50342 |

Implied same-window ratios 0.547–0.557 sit inside the observed multi-week aggregate band (0.549–0.557)
and well below the 0.627 single week. Implied cumulative CFR drifts +0.00178/week from 0.49632 — just
under the observed recent drift (+0.00222) — and stays far below the 0.63779 resolved-outcome ratio.

**Floor / step-down sanity.** The +1 median needs 35.5 deaths/day against **39.4** in the anchor week,
37.3 over 14 days, 36.4 over 21 and 36.0 over 28. So the median **concedes a step down of ~10%** from
the last week. That is the deliberate consequence of route C and of the lag structure; it is also the
most likely way this forecast is wrong, which is why the death σ is the widest it has been in several
rounds and the band reaches 382 at +1 hi90 (i.e. 334/week, above the 276 week).
**Capacity sanity.** The 29-day median total (1028) is well under the ~1805 deaths owed by the
unresolved pool alone, so no path here requires newly reported cases to die.

**Death baselines** (naive 8/7 at +1):

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 2027-01-03 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (276) | 315 | 276 | 276 | 276 | 1143 | 7475 |
| **B2** last week-on-week ratio (1.121951) continued from 276 | 354 | 347 | 390 | 437 | 1528 | 7860 |
| **B3** 6-week fit continued (258.4 at wk 18, × 1.0168/wk) | 300 | 267 | 272 | 276 | 1115 | 7447 |
| **B4** 4-week mean held constant (1009/4 = 252.25) | 288 | 252 | 252 | 252 | 1044 | 7376 |
| **this forecast** | **284** | **250** | **248** | **246** | **1028** | **7360** |

My total sits 10.1% below B1, 32.7% below B2, 7.8% below B3 and 1.5% below B4. B1, B2 and B3 all key off
the single 276 week; B2 compounds its +0.74σ innovation to 437 deaths/week by +4 — above the outbreak's
highest ever week (365) — while the case path declines, implying a ratio near 1.0. B3's slope
(+1.0168/wk) has t = +0.0167/0.0188 = **+0.89**, indistinguishable from flat, and it is driven by the
same week. B4 has no trend term. My path is anchored on three structurally different routes that agree
to 2.3% and on a lagged ratio whose last four readings span only 0.531–0.555.

---

## 7. Joint distribution, dependence, and intervals

### 7.1 The one joint distribution and the dependence assumed

I model a single predictive distribution over the four increments as **a shared level-and-trend factor
plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on
λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent
window-specific shock. The dominant uncertainties — where the current rate really is (realised level log
errors +0.062, +0.099, +0.003, +0.041, −0.100, +0.005, −0.015, +0.055, −0.027 for cases) and whether the
ten-week plateau breaks up or down (growth estimates span 0.9863–1.0198; 6-week CI [0.9499, 1.0280]) —
are by construction common to all four windows.

**I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons** (unchanged from
last round). High but not 1: the window-specific component is still material (recent-8 innovation sd
0.0861 cases / 0.1209 deaths) and is *negatively* autocorrelated at lag 1 (**r₁ = −0.251** for cases),
which argues against ρ = 1.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile
(one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the
median and shrink it, because a sum of imperfectly correlated deviations has smaller spread than the
arithmetic sum of the individual spreads. With approximately equal per-window spreads and uniform
ρ = 0.85, the shrink factor is sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h:

- h = 1: √1 / 1 = **1.000000**
- h = 2: √(2 + 1.7)/2 = √3.7/2 = 1.9235384/2 = **0.9617692**
- h = 3: √(3 + 5.1)/3 = √8.1/3 = 2.8460499/3 = **0.9486833**
- h = 4: √(4 + 10.2)/4 = √14.2/4 = 3.7682887/4 = **0.9420722**

Equal-spread approximation checked: case one-sd spreads are 519 × 0.132 = 68.5, 453 × 0.142 = 64.3,
448 × 0.154 = 69.0, 442 × 0.169 = 74.7 (max/min 1.16); deaths 48.8, 46.3, 49.6, 54.1 (1.17). Close
enough that the uniform factors are used directly.

**Worked example (cases, lo90):** per-window deviations from the medians are −97, −90, −96, −103;
running sums −97, −187, −283, −386; shrunk by 1.000000/0.9617692/0.9486833/0.9420722 → −97,
−179.85 → −180, −268.48 → −268, −363.64 → −364; subtracted from the median cumulatives 13277, 13730,
14178, 14620 → **13180, 13550, 13910, 14256**.

**Worked example (deaths, hi90):** deviations +98, +94, +102, +113; running sums +98, +192, +294, +407;
shrunk → +98, +184.66 → +185, +278.91 → +279, +383.42 → +383; added to 6616, 6866, 7114, 7360 →
**6714, 7051, 7393, 7743**.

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

*Route 1, regression prediction sd*: s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.059554, n = 6,
Σ(t−t̄)² = 17.5, k = weeks from the 6-week regression centre (t = 2.5) to each horizon (t = 6, 7, 8, 9 →
k = 3.5, 4.5, 5.5, 6.5). k²/17.5 = 0.700000, 1.157143, 1.728571, 2.414286; +1.166667 → 1.866667,
2.323810, 2.895238, 3.580953; √ → 1.366260, 1.524404, 1.701540, 1.892341; × s →
**0.0814 / 0.0908 / 0.1013 / 0.1127**.

*Route 2, variance decomposition*: window-specific noise **0.100** (midpoint of the recent-8 estimate
0.0861 and the 17-week estimate 0.1231, rounded down a hair); λ₀ level uncertainty **0.060** (rms of the
nine realised level log errors = 0.0571, rounded up); trend uncertainty **0.020/week** (between the
slope SE 0.0142 and the structural-estimate log-sd 0.0105, raised for model uncertainty because the
endpoint trends span 0.975–1.002) × weeks from the anchor-week centre to each window centre (1.07, 2.14,
3.14, 4.14) = 0.0214, 0.0428, 0.0628, 0.0828. Root-sum-square:
√(0.010000 + 0.003600 + 0.000458) = **0.11857**; √(0.010000 + 0.003600 + 0.001832) = **0.12423**;
√(0.010000 + 0.003600 + 0.003944) = **0.13245**; √(0.010000 + 0.003600 + 0.006856) = **0.14302**.
A bridging term for the +1 day-of-week factor (sd ≈ 0.006 in logs, from the 1.1300–1.1429 range) adds
√(0.11857² + 0.006²) = 0.11872 — negligible, but it is carried.

Two-route midpoints: 0.10004 / 0.10751 / 0.11690 / 0.12786. I publish
**cases base σ = 0.132 / 0.142 / 0.154 / 0.169**, i.e. **1.32 ×** the midpoints (last round 1.35 ×,
before that 1.32 ×). The *multiple* is slightly lower than last round; the *absolute* σ rises ~12%
because both input routes grew on the anchor-aligned Sun–Sat grid (s 0.0484 → 0.0596; window noise
0.090 → 0.100).

Why this widening is defensible, and why it is not larger:

- **For (wider):** the grid re-alignment alone moved the residual sd up 23% and the recent-8 innovation
  sd up 69%, which shows last round's narrowing was measuring a grid as much as a regime; the +1 window
  is 8 days with an unstable day-of-week composition; the deaths miss in §3.1 (+0.174) came from a
  series that had looked calm; `github_parser_conflicts` shows the pipeline can mis-read a SitRep.
- **Against (so not wider still):** s rests on 4 df; the series has held a 434–509 band for ten weeks;
  both reporting routes agree at the anchor and the anchor SitRep is a corrigé; `outdated_INSP_reports`
  has had no new entry in nine rounds; eighteen rounds have produced zero 90%-band breaches against ≈1.8
  expected, which is weak evidence the bands are already generous.

**Base σ for deaths = 1.30 × cases: 0.172 / 0.185 / 0.200 / 0.220.** Grounds:

- death 6-week residual sd 0.0787 vs case 0.0596 → **ratio 1.32**; death slope CI width in logs 0.1044
  vs case 0.0790 → **ratio 1.32**;
- death weekly innovation sd 0.1384 vs case 0.1231 full-period (**1.12**); recent-8 0.1209 vs 0.0861
  (**1.40**);
- realised death level log errors (+0.219, −0.002, −0.174, +0.078, +0.014, −0.006, **+0.179**; rms
  √(0.116598/7) = **0.1291**) are **2.26 ×** the case figure (0.0571).
  1.30 sits just below the two regression reads (1.32), above the full-period innovation ratio (1.12),
  below the recent-8 ratio (1.40) and far below the level-error ratio (2.26). It is a deliberate
  increase on last round's 1.25, driven by the §3.1 miss.
  Cross-check against the deaths' own two routes: route 1 (s_D = 0.0787 × the same √-factors) gives
  0.1075/0.1199/0.1339/0.1489; route 2 (window noise 0.130, level uncertainty 0.129, trend 0.028/week)
  gives 0.1856/0.1927/0.2031/0.2167; midpoints 0.1465/0.1563/0.1685/0.1828. The published death σ is
  **1.17/1.18/1.19/1.20 ×** those midpoints — in multiple terms *less* generous than the 1.32 applied to
  cases, which is the right outcome given that the death route 2 already carries a large level term.

**Right skew trimmed: σ_L = 0.952381 × base, σ_R = 1.047619 × base (σ_R/σ_L = 1.10**, down from 1.12).
A modest right skew is retained because the asymmetric channels are genuinely one-sided: the 123-day
stale 13,393-case investigation pool with the 07-22 dump precedent, and INSP republication — there is no
mechanism by which a *downward* reporting surprise of comparable size occurs, since confirmations
already made are not subtracted. It is trimmed because the downside now has corroboration it lacked last
round: isolation occupancy fell to 1019 on 12-05 (lowest since 11-08), down on five of the last six
days, with recoveries at a window high of 190.

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.125714 | 0.138286 | 0.163810 | 0.180190 |
| +2 | 0.135238 | 0.148762 | 0.176190 | 0.193810 |
| +3 | 0.146667 | 0.161333 | 0.190476 | 0.209524 |
| +4 | 0.160952 | 0.177048 | 0.209524 | 0.230476 |

**Why they grow with horizon.** (i) Trend direction is genuinely two-sided: the 6-week slope CI
[0.9499, 1.0280] straddles 1, three of eight case growth estimates are ≥ 1 and five are < 1, and whether
the ten-week plateau is a plateau or the top of a slow decline cannot be resolved from this data.
(ii) Both tails stay open: upside = the stale investigation pool, republication, the 68.5/day last four
days, the fortnight-block read of 1.0198; downside = falling isolation occupancy, the 4-week block read
0.9863, the September precedent (596 → 395 in two weeks, −34%). (iii) Only the shared level error is
common; window noise and trend error accumulate.

**Worked example (+1 cases, median 519, σ_L = 0.125714, σ_R = 0.138286):**
lo90 = 519 × e^(−1.6449 × 0.125714) = 519 × e^(−0.206790) = 519 × 0.8131905 = 422.05 → **422**;
lo50 = 519 × e^(−0.762185 × 0.125714) = 519 × e^(−0.095817) = 519 × 0.9086304 = 471.58 → **472**;
hi50 = 519 × e^(+0.762185 × 0.138286) = 519 × e^(0.105398) = 519 × 1.1111526 = 576.69 → **577**;
hi90 = 519 × e^(1.6449 × 0.138286) = 519 × e^(0.227458) = 519 × 1.2554046 = 651.55 → **652**.
Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

**Worked example (+1 deaths, median 284, σ_L = 0.163810, σ_R = 0.180190):**
lo90 = 284 × e^(−0.269437) = 284 × 0.7638090 = 216.92 → **217**;
hi90 = 284 × e^(0.296385) = 284 × 1.3449876 = 381.98 → **382**.

### 7.3 Reading the bounds

- **+1 cases lo90 = 422 over 8 days = 52.8/day** (7-day equivalent 371/week) — below every week in the
  last ten (lowest 434). The "the plateau has just broken downward" corner.
- **+1 cases hi90 = 652 over 8 days = 81.5/day** (7-day equivalent 571/week) — above every week since
  w/e 09-12 (596). The batch-confirmation / republication corner.
- **+4 cases lo90 = 339/week**, −26% on λ₀: a sustained ≈0.925/week decline for four straight weeks,
  milder than the observed September descent (596 → 395 in two weeks) and therefore genuinely reachable.
- **+4 cases hi90 = 591/week**, +28% on λ₀ — just below the outbreak's second-highest week (596).
- **+1 deaths lo90 = 217 over 8 days = 27.1/day** (7-day equivalent 190/week) — just below the lowest
  week in the ten-week window (202, w/e 09-26). A real floor, kept well above zero by the ~1805 deaths
  owed by the unresolved pool.
- **+1 deaths hi90 = 382 over 8 days = 47.8/day** (7-day equivalent 334/week) — above the 276 week, i.e.
  the band comfortably contains "the death surge was a new level, not an echo", which is the main way
  the median could be wrong.
- **+4 deaths hi90 = 359/week = 51.3/day**, +41% on λ_D — just below the outbreak's highest week (365).
- **CFR coherence at +4:** hi90 7743 / hi90 14620→15132 = 0.5117; median 7360/14620 = 0.5034;
  lo90 7107/14256 = 0.4985. All near the ~0.55 incremental ratio blended with the 0.49632 anchor CFR,
  and far below the 0.63779 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is
  7743 − 6332 = **1411** against ~1805 owed by the unresolved pool alone — feasible, not arithmetically
  impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 230, 216, 232, 252 · 50%: 105, 98, 106, 115
- cases cumulative — 90%: 230, 429, 643, 876 · 50%: 105, 196, 293, 399
- deaths new — 90%: 165, 157, 169, 185 · 50%: 75, 71, 77, 83
- deaths cumulative — 90%: 165, 310, 466, 636 · 50%: 75, 141, 212, 288

`new` 90% widths as a fraction of the median are strictly increasing: cases 0.443 → 0.477 → 0.518 →
0.570; deaths 0.581 → 0.628 → 0.681 → 0.752. (The +1 case and death relative widths are not directly
comparable with +2 because +1 covers 8 days, but the ordering holds either way.) Cumulative widths
increase strictly with horizon for both metrics and are **below** the arithmetic sum of the four `new`
widths, as the ρ = 0.85 shrink requires (cases 876 < 230 + 216 + 232 + 252 = 930; deaths
636 < 165 + 157 + 169 + 185 = 676).

Comparison with last round, like for like at +1 relative to the median: cases `new` 90% width
0.395 → 0.443 (+12%); deaths `new` 0.498 → 0.581 (+17%). At +4: cases 0.520 → 0.570; deaths
0.657 → 0.752. The widening is deliberate (§3.4 items 3–4, §7.2) and is, with the death level reset,
the largest change this round.

---

## 8. Key assumptions, judgement calls and limitations

1. **Grid re-alignment to Sun–Sat.** Because the anchor is a Saturday, all weekly reads are on the
   Saturday grid. This changes nearly every derived statistic relative to last round's Mon–Sun reads
   (residual sd 0.0484 → 0.0596; recent-8 innovation sd 0.0510 → 0.0861; last-week case total 480 → 440;
   last-week death total 250 → 276). It is the right alignment because it makes the last complete week
   end exactly at the anchor, but it means round-to-round comparisons of σ and of "the last week" are
   not strictly like for like.
2. **Central case path = a near-flat plateau with a mild fade: 0.993/0.991/0.989/0.987** (geometric mean
   0.9900). Rests on: ten weekly totals 477, 434, 477, 509, 503, 453, 456, 445, 497, 440 with a 10-week
   fitted slope of 0.9966; eight structural estimates averaging 0.9977; a first-half/second-half read of
   0.9908; a 6-week fit of 0.9882 with CI [0.9499, 1.0280] and t = −0.83.
3. **λ₀ = 460 is a judgement call** (§5.1) — above the last observed week (440) because r₁ = −0.251 and
   because 440 is the lowest week in eight; below the 14-day rate (468.5). If the 440 week was the start
   of a real decline, the +1 median is ~4% high; if the last four days (68.5/day) are the truth, it is
   ~4% low. Both are inside the central 40% band.
4. **The +1 bridging factor 1.136 (not 8/7 = 1.1429)** is a judgement call resting on 28 days of
   day-of-week data in which Sunday runs at 0.91 of an average day, discounted because the Sunday
   factor was *above* 1 in October. It moves the +1 median by −1.1%.
5. **The death median deliberately steps down ~10% from the anchor week.** This rests on the lagged
   ratio (last four readings 0.541, 0.531, 0.553, 0.555 — a span of only 0.024) explaining the 276 week
   as the echo of the 497-case week. If instead the death:case ratio has genuinely shifted to ~0.63, the
   +1 median is ~15% low — roughly the hi70–hi80 of the published band, which is why the death σ was
   raised to 1.30 × the case σ. This is the single most consequential judgement in this file.
6. **ρ = 0.85 across horizons** is an assumption, not an estimate; it is the only dependence input and it
   determines the cumulative widths (§7.1). A lower ρ would narrow the far-horizon cumulative bands.
7. **The width widening is the second-riskiest choice.** It partially reverses last round's narrowing.
   If the Mon–Sun calm was real and the Saturday-grid noise is the artifact, these bands are too wide
   and interval scores will suffer. The evidence I acted on is that the grid change moved the residual
   sd and the innovation sd in the same direction and by a lot, and that the one large recent miss
   (deaths, +0.174) came from the metric whose σ I am raising most.
8. **No turning point is imposed in either direction.** I do not assert the plateau breaks downward in
   December, and I do not extrapolate the short-run death fits (up to 1.068/week). Both one-sided reads
   are explicitly *not* followed.
9. **Data too thin for a defensible forecast, so not attempted:** suspected cases and suspected deaths
   (stale since 2026-08-04 and 2026-07-11); `national_suspected_cases_under_investigation` (123 days
   stale, used only to keep the right tail open); any sub-national or health-zone breakdown (absent from
   the processed series); any intervention effect (no vaccination, therapeutic or response-capacity data
   anywhere in the repository); Uganda / spillover (frozen at 20 cases / 2 deaths since 2026-06-21, file
   ends 2026-07-28). Isolation occupancy is used **directionally only** because of its duplicate and
   implausible readings.
10. **Reporting-artifact watch.** No right-truncation at the anchor (12-05 is the week's largest daily
    case increment, +90), no backlog dump and no testing-scale-up step is visible in the ten-week
    window. The late-December horizons (+3 at 12-27, +4 at 2027-01-03) span the Christmas–New Year
    period, when reporting cadence in many surveillance systems becomes irregular; the repository
    contains no evidence either way for INSP, so I have not shifted the medians for it, but it is one
    more reason the +3 and +4 σ are the widest.

## 9. Self-check

- Header matches the required string exactly; **16 rows** (2 metrics × 2 types × 4 horizons); `country`
  = DRC throughout; `horizon` ∈ {+1,+2,+3,+4}; `horizon_date` ∈ {2026-12-13, 2026-12-20, 2026-12-27,
  2027-01-03}.
- Ordering lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90 verified for all 16 rows; all values are
  non-negative integers.
- `new` at +1 covers 2026-12-06 … 2026-12-13 (**8 days**, `days_from_anchor` = 8); +2…+4 each cover the
  7 days ending 12-20, 12-27 and 2027-01-03 (`days_from_anchor` 15, 22, 29).
- `+1` cumulative = anchor + `+1` new at **every** quantile: checked cell by cell, e.g. cases
  12758 + 422 = 13180, 12758 + 519 = 13277, 12758 + 652 = 13410; deaths 6332 + 217 = 6549,
  6332 + 284 = 6616, 6332 + 382 = 6714.
- Cumulative quantiles are ≥ the anchors (12758 / 6332) and non-decreasing across horizons at every
  quantile level (e.g. cases lo90 13180 → 13550 → 13910 → 14256; cases hi90 13410 → 13979 → 14553 →
  15132; deaths lo90 6549 → 6741 → 6927 → 7107; deaths hi90 6714 → 7051 → 7393 → 7743).
- Every CSV value traces to §5.4 (case medians), §6.4 (death medians), §7.2 (quantile exponents and sds)
  and §7.1 (cumulative shrinkage), with worked examples shown for the extremes of each metric.
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv` (counts) or
  `data/processed/DRC_numerical_data_daily_metadata.json` / `outdated_INSP_reports.csv` /
  `data/processed/uganda/*` (provenance and staleness). No external or remembered figure is used.
