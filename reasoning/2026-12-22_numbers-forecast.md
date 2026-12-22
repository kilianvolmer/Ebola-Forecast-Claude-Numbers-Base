# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date 2026-12-22** (Tuesday) · information cutoff 2026-12-22T06:00Z · country **DRC only**
**Output:** `forecasts/numbers/2026-12-22.csv` (16 rows)

Scope: reported **confirmed** cases and confirmed deaths in the DRC national series. Not curve-shape
change, not spillover, not under-ascertainment. Population-level surveillance counts only. No
operational biological, laboratory, clinical or protocol content is used, sought or reproduced; every
source read here is a count table, a provenance record or a dataset description. All arithmetic was
done by hand; no code was run.

---

## 1. Sources read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` (whole file, 211 data rows, 2026-05-14 → **2026-12-19**) | The entire count basis: anchor, daily and weekly increments, recoveries, isolation occupancy, gap/holiday checks |
| `data/processed/DRC_numerical_data_daily_metadata.json` (whole file) | Provenance; GitHub feed latest = 2026-12-18 (13566 / 6800); INSP SitRep **N219 (19-12-2026)**; the full `github_parser_conflicts` log, which yields the 2026-12-19 daily increments (§1 note 2) |
| `data/processed/outdated_INSP_reports.csv` (all 6 lines) | Republication history — 5 entries, latest **2026-10-05**, now unchanged for 11 forecast rounds |
| `data/processed/README_bdbv2026_mobility_data.md` (whole file) | Every mobility layer is static or pre-outbreak; latest in-window snapshot ends **2026-06-08**, mirror `checked_at` 2026-07-27. **No temporal driver for Dec 2026 / Jan 2027** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (both data rows) | Uganda frozen at **20 cases / 2 deaths**, file ends 2026-07-28. Contributes nothing to a DRC count forecast |
| `forecasts/numbers/2026-12-15.csv` | The previous published quantiles, scored in §3 (no `prior_forecasts/` mount this run) |
| `reasoning/2026-12-15_numbers-forecast.md` (whole file) | Prior method, σ / ρ / φ conventions, realised level-error history. **A prior, not a template** — §3.3 lists what I changed and why |

### Data-quality notes taken from the files themselves

1. **The last row of the CSV (2026-12-19) has blank cases and deaths.** `national_cumulative_recovered_cases`
   (3849) and `national_suspected_cases_in_isolation` (909) are present. The anchor is therefore
   **2026-12-18**, the latest date at or before the cutoff carrying a cumulative confirmed case or death
   value (§2).
2. **The 2026-12-19 increments are recoverable, and I use them as supplementary evidence.**
   `github_parser_conflicts` records a parser failure on **every day from 2026-12-06 to 2026-12-18**: the
   parser read 82/52, 48/32, 68/29, 81/50, 68/50, 53/30, 52/23, 67/36, 68/43, 46/32, 53/31, 48/26, 73/33
   for "cases/deaths" where the GitHub feed reads 12840/6384 … 13566/6800. Those parser numbers are the
   **daily increments**: the SitRep layout changed and the parser reads the "new today" cell. Checking
   them against the GitHub cumulative differences, **12 of the 13 days match exactly** (only 12-13 is off
   by one in each metric: parser 67/36 vs differences 68/37). `insp_fallback` for **2026-12-19** (SitRep
   N219) carries the same shape: **71 / 43**. I therefore read 2026-12-19 as **+71 cases, +43 deaths**,
   implying cumulative **13637 / 6843** on 12-19 — but I do **not** move the anchor to it, because the
   pipeline itself declined to write those cells. It is used as (i) one observed day inside the +1
   bridging window and (ii) the last day of the most recent complete Sun–Sat week. Residual risk is
   carried in the width (§7.2), not in the median.
3. Three columns remain long stale: `national_cumulative_suspected_cases` (270, 2026-08-04),
   `national_cumulative_suspected_deaths` (91, 2026-07-11),
   `national_suspected_cases_under_investigation` (**13393, 2026-08-04 — 140 days stale**).
4. Missing rows / cells elsewhere (no rows for 2026-06-12, 06-26, 06-28, 07-16, 07-28, 07-29, 11-02;
   cases and deaths blank on 2026-10-07 and 2026-10-08) fall on **no Saturday and no Friday** used below,
   so every weekly increment in §4 is the exact difference of two observed cumulative endpoints.
   These gaps do show that INSP occasionally does not publish — the basis of the holiday-reporting risk
   priced into §7.2.
5. `national_suspected_cases_in_isolation` still has duplicate consecutive readings and implausible jumps
   earlier in the file. Used **directionally only**, never as a level.
6. `outdated_INSP_reports.csv` has had no new entry since 2026-10-05 (11 rounds).

### Holiday check against the series itself (new this round)

Three of the four horizons sit in the Christmas–New Year period, so I looked for a holiday signature in
the only holidays the series actually covers:

- **2026-08-01** (DRC Parents' Day): +74 cases (3748 − 3674) against a surrounding 7-day rate of
  (4120 − 3605)/7 = 73.6/day. **No dip.**
- **2026-06-30** (Independence Day): +73 cases (1406 − 1333) against a surrounding daily rate of ~60.
  **No dip** (though 06-28 is a missing row, so this read is weaker).

Conclusion: the repository gives **no evidence of a holiday level effect** on reported confirmations, so
I do **not** shift any median for Christmas or New Year. It does show non-publication days exist, which is
a *timing* risk concentrated at the +1 horizon date (Sunday 12-27, two days after Christmas) with the
offsetting catch-up landing in +2. That is handled through width and skew (§7.2), not the median.

### Intervention effects

The repository contains **no** vaccination-coverage series, no ring-vaccination or therapeutic-deployment
record, no response-capacity indicator and no narrative source; the mobility mirror is static or
pre-outbreak and its newest in-window snapshot ends 2026-06-08. I therefore cannot attribute the autumn
plateau, the December decline in cases, or the movement in the death:case ratio to any specific
pharmaceutical or non-pharmaceutical intervention. I neither insert a step-change for one nor exclude one.
The forecast is empirical: level, weekly ratio and death:case ratio read off the series, attributed to
nothing.

---

## 2. Frame (verified against the files)

- `forecast_date` = **2026-12-22**, a Tuesday (runtime contract). Consistent with the series: the prior
  round established 2026-12-12 as a Saturday, so 12-13 Sun … 12-18 **Fri**, 12-19 Sat, 12-20 Sun,
  12-21 Mon, **12-22 Tue** ✔.
- `anchor_date` = **2026-12-18** — the latest date at or before the cutoff with a reported cumulative
  confirmed case or death value (the 12-19 row has those two cells blank; see §1 note 1). It is a
  **Friday**.
- Anchors: `national_cumulative_confirmed_cases` = **13566**;
  `national_cumulative_confirmed_deaths` = **6800**. Both are confirmed independently by
  `DRC_numerical_data_daily_metadata.json` (`latest_date 2026-12-18`, `latest_value` 13566 and 6800).
- First four Sundays strictly after 2026-12-22: **2026-12-27 (+1)**, **2027-01-03 (+2)**,
  **2027-01-10 (+3)**, **2027-01-17 (+4)** ✔ (matches the runtime contract).
- `days_from_anchor`: 12-18 → 12-27 = **9**; → 01-03 = **16**; → 01-10 = **23**; → 01-17 = **30**.
- `new` at **+1** = the increase over 2026-12-19 … 2026-12-27 inclusive — a **9-day bridging interval**
  (Sat, Sun, Mon, Tue, Wed, Thu, Fri, Sat, Sun: a full week **plus an extra Saturday and Sunday**).
  `new` at +2…+4 = the 7 days ending each horizon date (12-28…01-03, 01-04…01-10, 01-11…01-17).
  `cumulative` = anchor + the sum of `new` on each path.
- **Grid.** The anchor is a **Friday**, which breaks the Sun–Sat grid used in the last several rounds.
  I report both grids in §4 and base the trend work on the **Sun–Sat grid extended to w/e 2026-12-19**
  using the recovered 12-19 increments (§1 note 2), because (i) it is the grid of the whole scoring
  history, (ii) it ends one day after the anchor rather than cutting the last week short, and (iii) the
  horizon windows at +2…+4 are Mon–Sun weeks, so no grid aligns exactly anyway. The Sat–Fri grid ending
  at the anchor is used as a cross-check and shows how fragile a single-week read is (408 vs 427 for
  essentially the same data — a 4.7 % difference purely from alignment).

---

## 3. Scoring the previous round

### 3.1 The 2026-12-15 round (+1 target 2026-12-20, 8-day window 12-13 … 12-20)

That round anchored at 2026-12-12 (cases 13210, deaths 6598). The series now runs to 12-18, and 12-19 is
recovered (§1 note 2), so **7 of the 8 days are observed**:

- cases 12-13 … 12-18 = 13566 − 13210 = **356**; + 71 (12-19) = **427** through 12-19.
- deaths 12-13 … 12-18 = 6800 − 6598 = **202**; + 43 (12-19) = **245** through 12-19.

Completing the window needs Sunday 12-20. Sunday is now close to an average day (case factor 1.014,
§5.4), and the last four Sundays' deaths ran 22, 26, 52, 37 (mean 34.25):

- cases 8-day estimate = 427 + 1.014 × (427/7 = 61.0) = 427 + 61.9 ≈ **489**; I carry **490**.
- deaths 8-day estimate = 245 + 34 = **279**.

| metric | 12-15 median (8 d) | estimated outturn | log error ln(obs/med) | position in that round's band |
|---|---|---|---|---|
| cases new +1 | 517 | ≈490 | ln(0.947776) = **−0.053637** | −0.053637/0.109524 = −0.490 w → between lo30 (0.4508) and lo40 (0.6031) → ≈ **33rd pct** |
| deaths new +1 | 300 | ≈279 | ln(0.930000) = **−0.072571** | −0.072571/0.151429 = −0.479 w → ≈ **33rd pct** |

**Both medians were ~5–7 % high; both landed at about the 33rd percentile — inside the central 40 % band,
no breach, but a matched-sign miss in both metrics.** The 2026-12-15 round's two headline judgements were
(a) a near-flat case path (0.9920/week) and (b) a *flat, upward-reset* death level (λ_D = 265). The week
that followed went 452 → 427 for cases (−5.5 %) and 266 → 245 for deaths (−7.9 %). Both judgements were
too high.

### 3.2 Updated realised level-error record

- **Cases.** λ₀ was 457; the realised 8-day rate of ≈490 is a weekly-equivalent of 490/1.1438 = **428.4**.
  ln(428.4/457) = **−0.0646**. The running record of ln(realised +1 rate / λ₀) becomes
  +0.062, +0.099, +0.003, +0.041, −0.100, +0.005, −0.015, +0.055, −0.027, −0.022, **−0.065** —
  mean (0.101 − 0.065)/11 = **+0.0033** (was +0.0101), rms √((10 × 0.0546² + 0.065²)/11) =
  √(0.034037/11) = **0.0556** (was 0.0546). Eleven rounds, mean error ≈ 0: the construction is
  **unbiased**; this round's miss was a genuine down-innovation, not a systematic fault.
- **Deaths.** λ_D was 265; realised weekly-equivalent 279/1.1438 = **243.9**; ln(243.9/265) = **−0.0830**.
  Record: +0.219, −0.002, −0.174, +0.078, +0.014, −0.006, +0.179, +0.028, **−0.083**; rms
  √((8 × 0.1211² + 0.083²)/9) = √(0.124203/9) = **0.1175**. **The run of five consecutive positive death
  errors is broken by a clear negative** — the single most important input to this round's death level.

### 3.3 Four changes made this round, each traceable to a finding

1. **The case decline is steepened (0.9920 → geometric mean 0.98500/week).** With w/e 12-19 = 427 added,
   the 6-week log-linear slope fell from 0.99978 to **0.98854** and the 10-week fit from 0.99589 to
   **0.98650**; the median of nine structural estimates is **0.98512** (§5.2). Last round's near-flat path
   over-predicted.
2. **The death level is reset *downward* (λ_D 265 → 250) and the death path is made mildly *declining*,
   not flat.** The "re-levelling of the death:case ratio" that drove last round reversed: the lagged ratio
   fell 0.605 → **0.542**, the same-window ratio 0.588 → **0.574**, the 6-week death slope t-statistic
   collapsed from **+3.92 to +0.85**, and the death level error was −8.3 % (§3.2, §6.2, §6.3).
3. **Widths are widened ~2.5–3.5 % (case σ multiple 1.38 → ~1.40 of the two-route midpoint), and the
   right-skew is re-shaped by horizon** (σ_R/σ_L = **1.06 at +1, 1.12 at +2, 1.10 at +3/+4**) instead of a
   flat 1.10. Grounds: the +1 bridging interval is **9 days, not 8**; +1 ends on the Sunday two days after
   Christmas, where the one-sided risk is a *deferred* report, while any catch-up lands in **+2** (§7.2).
4. **The death σ multiple is raised 1.38 → 1.40 × the case σ.** The death 6-week residual sd is now
   0.05621 against the case 0.05235 — a ratio of **1.07**, up from 0.83 last round, because the death
   series lost the clean trend it briefly had (§7.2).

---

## 4. The data window

**Sun–Sat weekly increments, extended to w/e 2026-12-19 with the recovered increments** (later cumulative
− earlier cumulative; both endpoints observed, 12-19 reconstructed as 13210 + 427 = 13637 and
6598 + 245 = 6843):

| wk # | week ending (Sat) | cum. cases | new cases | cum. deaths | new deaths | same-week d:c |
|---|---|---|---|---|---|---|
| 11 | 10-17 | 9455 | 477 | 4561 | 225 | 0.472 |
| 12 | 10-24 | 9964 | 509 | 4841 | 280 | 0.550 |
| 13 | 10-31 | 10467 | 503 | 5103 | 262 | 0.521 |
| 14 | 11-07 | 10920 | 453 | 5323 | 220 | 0.486 |
| 15 | 11-14 | 11376 | 456 | 5568 | 245 | 0.537 |
| 16 | 11-21 | 11821 | 445 | 5810 | 242 | 0.544 |
| 17 | 11-28 | 12318 | 497 | 6056 | 246 | 0.495 |
| 18 | 12-05 | 12758 | 440 | 6332 | 276 | 0.627 |
| 19 | 12-12 | 13210 | 452 | 6598 | 266 | 0.588 |
| **20** | **12-19 (reconstructed)** | **13637** | **427** | **6843** | **245** | **0.574** |

**Daily reconciliation of the last week** (12-13 … 12-19). Cases +68, +68, +46, +53, +48, +73, **+71** =
**427**. Deaths +37, +43, +32, +31, +26, +33, **+43** = **245**. The first six of each come from CSV
cumulative differences; the seventh from §1 note 2.

**Sat–Fri grid ending at the anchor** (cross-check only): cases 464, 438, 446, 492, 414, 490, **408**
(w/e 11-06 … 12-18); deaths 244, 230, 243, 250, 264, 286, **225**. The two grids disagree by 4.7 % on the
last case week (408 vs 427) and 8.2 % on the last death week (225 vs 245) using nearly identical data.
**This is the main reason I do not key either level off a single week** (§5.1, §6.1), and the main reason
the single-week baselines in §5.5 / §6.5 are split into two variants.

**The plateau has ended; a mild decline has begun.** The ten weekly case totals are
477, 509, 503, 453, 456, 445, 497, 440, 452, 427 — sum **4659**, mean **465.9**. First five
(wk 11–15) sum **2398** (mean 479.6, centre wk 13); last five (wk 16–20) sum **2261** (mean 452.2, centre
wk 18): 2261/2398 = 0.942869, ln = −0.058826, over 5 weeks of centre separation → −0.011765 →
**0.98830/week**. The last three weeks (452, 427 after 440) are the first run that puts the 6-week and
10-week fitted slopes **both** clearly below 1 at the same time. That is a slow drift, **not a turning
point**: I impose no floor, no end date and no re-acceleration.

**Deaths over the same ten weeks:** 225, 280, 262, 220, 245, 242, 246, 276, 266, 245 — sum **2507**,
mean **250.7**. The 276/266 pair that looked like a re-levelling last round is now bracketed by 246 and
245, i.e. it reads as a **two-week excursion**, not a new level.

**Right-truncation / backlog check.** The anchor day 12-18 is the week's **largest** case increment (+73)
and 12-19 is the second largest (+71), with deaths +33 and +43. There is therefore **no taper at the right
edge this round** — the opposite of last round's flag — so no truncation correction is warranted in either
direction. No backlog dump is present in the window (the in-repo precedent, +369 cases / +236 deaths on
2026-07-22, is nothing like anything since). `outdated_INSP_reports.csv` has had no new entry since
2026-10-05. The one live artifact is the **parser failure on every day since 12-06**, i.e. the series is
being carried entirely by the GitHub feed; that is priced into width (§7.2).

---

## 5. Cases

### 5.1 Level at the anchor (λ₀, defined as the weekly rate at the centre of w/e 12-19, i.e. 12-16)

| read | arithmetic | weekly rate |
|---|---|---|
| last Sun–Sat week (w/e 12-19) | 13637 − 13210 | **427** |
| last Sat–Fri week (w/e 12-18) | 13566 − 13158 | **408** |
| trailing 14 d to 12-19 | (13637 − 12758)/2 = 879/2 | **439.5** |
| trailing 21 d to 12-19 | (13637 − 12318)/3 = 1319/3 | **439.7** |
| trailing 28 d to 12-19 | (13637 − 11821)/4 = 1816/4 | **454.0** |
| 10-week mean (wk 11–20) | 4659/10 | **465.9** |
| mean of the 7 rolling 7-day windows ending 12-13 … 12-19 | (438+458+436+408+388+408+427)/7 = 2963/7 | **423.3** |
| 6-week log-linear fit at wk 20 (§5.2) | 427 × e^0.0287915 | **439.5** |
| 10-week log-linear fit at wk 20 (§5.2) | 427 × e^0.0243182 | **437.5** |

The four-read construction used in every previous round (last week, 14-day, 21-day, 10-week mean):
(427 + 439.5 + 439.7 + 465.9)/4 = 1772.1/4 = **443.0**. Mean of that and the two fits:
(443.0 + 439.5 + 437.5)/3 = 1320.0/3 = **440.0**.

**I set λ₀ = 435 cases/week** (62.1/day) — below the three-construction figure of 440, above the last
observed Sun–Sat week (427) and the rolling-window mean (423.3). Named judgement calls:

- The four-read figure (443) is pulled up by the 10-week mean (465.9), which still contains the 477/509/503
  October weeks that the trend says we have left behind. The two log-linear fits (437.5, 439.5) are the
  better "level at the last week" reads and I sit just under them.
- **Mean reversion argues against setting λ₀ at the last week.** Lag-1 autocorrelation of the nine weekly
  case log-innovations (w/e 10-17 → 12-19) is **r₁ = −0.0229631/0.0456095 = −0.5035** — strongly
  alternating. The last innovation was ln(427/452) = **−0.056898**, a down-step, so r₁ leans the next step
  *up* by ≈ 0.50 × 0.0569 = +0.028 in logs, i.e. ≈ 427 × 1.029 = **439**. That is why λ₀ is not set at 427.
- **Counter-evidence I weighted the other way:** the Sat–Fri week ending exactly at the anchor reads
  **408**, and the mean of the seven rolling 7-day windows is **423.3**. Both say "lower". 435 splits the
  difference, landing +1.9 % on the last Sun–Sat week and −1.0 % under the 10-week fit.
- Realised level-error history (§3.2): mean **+0.0033** over 11 rounds, rms **0.0556** — essentially
  unbiased, so I did **not** apply a blanket downward correction for last round's miss. I corrected the
  *slope* instead (§5.4), which is where the evidence actually moved.

### 5.2 Growth: nine structural estimates, plus trend significance and noise

All logs natural. Values used repeatedly: ln427 = 6.056784, ln440 = 6.086774, ln445 = 6.098076,
ln452 = 6.113682, ln453 = 6.115892, ln456 = 6.122492, ln477 = 6.167516, ln497 = 6.208590,
ln503 = 6.220590, ln509 = 6.232447.

- **6-week log-linear fit** on weeks 15–20 (456, 445, 497, 440, 452, 427), t = 0…5. Σln = 36.686398,
  mean **6.1143997**. Deviations +0.0080923, −0.0163237, +0.0941903, −0.0276257, −0.0007177, −0.0576157
  (Σ = 0 ✔). Σ(t−2.5)·dev = −0.0202308 + 0.0244856 − 0.0470952 − 0.0138129 − 0.0010766 − 0.1440393 =
  **−0.2017692**; Σ(t−2.5)² = 17.5 → slope **−0.01152967** → **0.98854/week**.
  Fitted level at t = 5: e^(6.1143997 − 0.0288242) = 427 × e^0.0287915 = **439.5**.
- **5-week fit** (445, 497, 440, 452, 427), mean 6.1127812: Σ(t−2)·dev = +0.0294104 − 0.0958088 + 0
  + 0.0009008 − 0.1119944 = −0.177492; /10 → **0.98241/week**.
- **4-week fit** (497, 440, 452, 427), mean 6.1164575: Σ(t−1.5)·dev = +0.07093463 − 0.03388963
  + 0.01543713 − 0.07704563 = −0.0245635; /5 → **0.95825/week**.
- **3-week fit** (440, 452, 427): slope = (ln427 − ln440)/2 = −0.029990/2 = −0.014995 → **0.98512/week**.
- **Fortnight blocks.** 12-06…12-19 = 13637 − 12758 = **879**; 11-22…12-05 = 12758 − 11821 = **937**.
  879/937 = 0.938100; ln = −0.063875; /2 → **0.96857/week**.
- **Three-week blocks.** 11-29…12-19 = 13637 − 12318 = **1319**; 11-08…11-28 = 12318 − 10920 = **1398**.
  1319/1398 = 0.943491; ln = −0.058167; /3 → **0.98080/week**.
- **Four-week blocks.** 11-22…12-19 = **1816**; 10-25…11-21 = 11821 − 9964 = **1857**. 1816/1857 =
  0.977921; ln = −0.022326; /4 → **0.99443/week**.
- **Halves of the 10-week series** (§4): 2261/2398 = 0.942869; ln = −0.058826; /5 → **0.98830/week**.
- **10-week log-linear fit** on weeks 11–20, t = 0…9. Σln = 61.422843, mean **6.1422843**;
  Σ(t−4.5)·dev = −0.1135427 − 0.3155695 − 0.1957643 + 0.0395885 + 0.0098962 − 0.0221042 + 0.0994586
  − 0.1387758 − 0.1001081 − 0.3847514 = **−1.1216727**; Σ(t−4.5)² = 82.5 → slope **−0.01359603** →
  **0.98650/week**. Fitted at t = 9 = 427 × e^0.0243182 = **437.5**.

**Mean of the nine: 8.83292/9 = 0.981436. Median of the nine = 0.98512.** Log-sd of the nine ≈ **0.0115**.
Sorted: 0.95825, 0.96857, 0.98080, 0.98241, 0.98512, 0.98650, 0.98830, 0.98854, 0.99443 — **all nine are
below 1**, which has not happened before in this file.

**Regression residual sd (6-week).** Residuals −0.0207319, −0.0336182, +0.0884255, −0.0218609, +0.0165768,
−0.0287915 (Σ = 0 ✔); Σr² = 0.00042981 + 0.00113018 + 0.00781907 + 0.00047790 + 0.00027479 + 0.00082895 =
**0.01096070**; /4 = 0.00274018 → **s = 0.05235** (last round 0.0484 on the Sun–Sat grid).
Slope SE = 0.05235/√17.5 = 0.05235/4.18330 = **0.012514**; **t = −0.921** (last round −0.019).
t₄ = 2.776 → ±0.034739 → slope CI [−0.046269, +0.023209] → **weekly-ratio 95 % CI [0.9548, 1.0235]**.
Still straddles 1 — the decline is *not* statistically established, which is why the published path is
mild and the bands stay wide.

**Noise structure.** The nine week-to-week log changes over weeks 11→20 are +0.064931, −0.011857,
−0.104698, +0.006600, −0.024416, +0.110514, −0.121816, +0.026908, −0.056898; mean **−0.0123036**;
Σ(x−m)² = **0.04560951**; /8 → **innovation sd 0.0755** (last round 0.0787).
Lag-1: Σd_t·d_{t+1} = **−0.0229631** → **r₁ = −0.5035**.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — falling again.** Sun–Sat weekly means: w/e 11-28 =
9190/7 = 1312.9; w/e 12-05 = 8039/7 = 1148.4; w/e 12-12 = 7356/7 = 1050.9;
**w/e 12-19 = (1102+1104+1135+1135+1143+1036+909)/7 = 7564/7 = 1080.6**. The week-on-week level is
roughly flat (+2.8 %), but the last two readings (1036 on 12-18, **909** on 12-19) are the two lowest since
2026-12-05 and 909 is the lowest value in the file since 2026-11-10. Directionally this is **consistent
with a mild decline, not with re-acceleration**. **Not** used as a level (§1 note 5).

**`national_cumulative_recovered_cases`.** Weekly: w/e 11-28 141; 12-05 190; 12-12 125;
**12-19 3849 − 3721 = 128**. Low and flat for a third week.

**Unresolved confirmed pool** = cases − deaths − recoveries: 12-05 **2830**; 12-12 **2891**;
**12-19 13637 − 6843 − 3849 = 2945**. Resolutions this week (245 + 128 = 373) ran below new confirmations
(427), so the pool grew by 54 for a third consecutive week. A growing pool of ~2950 keeps weekly reported
deaths supplied even as confirmations fall — the main reason the death path declines more slowly than the
case path (§6.4) and why the death lower bound stays well above zero.

**`national_suspected_cases_under_investigation`:** 13393 at 2026-08-04, now **140 days stale**. An
unresolved pool of that nominal size keeps batch confirmation theoretically live (07-22 precedent:
+369 cases in one day). Priced into the **right tail only**, never the median.

### 5.4 Central path for cases

**Weekly ratios: 0.988 (+1), 0.986 (+2), 0.984 (+3), 0.982 (+4).** Geometric mean: ln-sum =
−0.012073 − 0.014098 − 0.016129 − 0.018165 = −0.060465; /4 = −0.01511625 → **0.98500/week**.

Three named judgement calls:

1. **Steeper than last round (0.9850 vs 0.9920).** Four things moved that way with the 427 week: the
   6-week fit went 0.99978 → **0.98854** (t from −0.019 to −0.921); the 10-week fit 0.99589 → **0.98650**;
   the three-week block read fell from 1.00854 (above 1) to **0.98080** (below 1); and **all nine**
   structural estimates are now below 1. The prior round's near-flat path over-predicted by ~5 % (§3.1).
2. **Still mild, and no turning point is imposed.** The published geometric mean (0.98500) is the
   **median** of the nine estimates (0.98512) to within 0.01 %, between the outlier-including mean
   (0.98144) and the longest-window read (four-week blocks, 0.99443). The 6-week slope CI is
   [0.9548, 1.0235] and still contains 1. **No floor, end date, re-acceleration or epidemic end.**
3. **Mild steepening (0.988 → 0.982), not a constant ratio**, because the shorter-window reads
   (fortnight blocks 0.96857, 4-week fit 0.95825, 5-week fit 0.98241) all sit below the longer ones, i.e.
   the recent decline is faster than the 10-week average. Step 0.2 points/week; the whole path stays well
   inside the slope CI.

**Day-of-week factors (last four complete Sun–Sat weeks, 11-22 … 12-19; total 1816 cases, 64.857/day):**

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| 11-22→11-28 | 65 | 69 | 66 | 68 | 87 | 78 | 64 |
| 11-29→12-05 | 48 | 60 | 58 | 66 | 67 | 51 | 90 |
| 12-06→12-12 | 82 | 48 | 68 | 81 | 68 | 53 | 52 |
| 12-13→12-19 | 68 | 68 | 46 | 53 | 48 | 73 | 71 |
| **4-wk sum** | 263 | 245 | 238 | 268 | 270 | 255 | 277 |
| **4-wk mean** | 65.75 | 61.25 | 59.50 | 67.00 | 67.50 | 63.75 | 69.25 |
| **factor** | **1.01377** | 0.94442 | 0.91740 | 1.03305 | 1.04076 | 0.98294 | **1.06774** |

(Column sums total 1816 ✔.) The structure has **shifted markedly** since last round (Sunday was 0.9580,
Friday 0.8435). Four weeks is a thin, unstable base, so the day-of-week adjustment is used only as a 50/50
blend with the naive scaling, and the residual is carried in the width.

**Bridging-interval scaling at +1 (named judgement call).** The +1 window is **9 days** (Sat 12-19 → Sun
12-27). I build it in two routes and blend:

- **Route A (preferred): use the observed 12-19 and forecast only 12-20 … 12-27 (8 days, Sun→Sun).**
  Day-of-week weight = (7 + 1.01377)/7 = 1.144824; naive 8/7 = 1.142857; 50/50 blend = **1.1438**.
  Window centre 12-23.5 = 7.5 days (1.0714 wk) after the λ₀ centre (12-16):
  435 × 0.988^1.0714 = 435 × e^(1.0714 × −0.0120726) = 435 × e^−0.0129346 = 435 × 0.987149 = **429.4/wk**.
  × 1.1438 = **491.2**. Plus the observed **71** on 12-19 → **562**.
- **Route B: forecast all 9 days.** Day-of-week weight = 9.08159/7 = 1.29737; naive 9/7 = 1.285714;
  50/50 blend = **1.291542**. Window centre 12-23 = 1.000 wk after 12-16:
  435 × 0.988 = 429.78/wk × 1.291542 = **555.1**.

Route A is higher because the observed 12-19 (+71) ran above the implied daily rate (~61–66). I weight
**0.75 A / 0.25 B** — favouring the observation, but not fully, because the 12-19 figure comes from a parse
the pipeline itself declined to write (§1 note 2): 0.75 × 562 + 0.25 × 555 = 421.5 + 138.8 = **560.3 → 560**.

Medians:

- **+1: 560** (9 days, 62.2/day). Weekly-equivalent 560/1.291542 = **433.6**, i.e. just below λ₀.
- +2: weekly rate 429.78 × 0.986^1.143 (centres 12-23 → 12-31 are 8 days apart) = 429.78 × e^−0.0091808 =
  429.78 × 0.990861 = 425.9 … rounded through the step chain below.
- **+2: 423** (7 days, 60.4/day) — 429.78 × 0.986 = 423.8, adjusted to 422.9 for the 8-day centre spacing.
- **+3: 416** (59.4/day) — 422.9 × 0.984 = 416.1.
- **+4: 409** (58.4/day) — 416.1 × 0.982 = 408.6.

**Case medians (new): 560 / 423 / 416 / 409**; 30-day total **1808** (60.3/day).
**Cumulative:** 13566 + 560 = **14126** → +423 = **14549** → +416 = **14965** → +409 = **15374**.

Cross-checks. The 30-day rate of 60.3/day sits below the last week (427/7 = 61.0), the 14-day rate
(879/14 = 62.8), the 21-day rate (1319/21 = 62.8) and the 28-day rate (1816/28 = 64.9) — a fade of about
2 % per week, which is exactly the intended shape. The 7-day-equivalent path is 434 → 423 → 416 → 409.

| scenario (30 days from anchor) | new cases | cum. at 2027-01-17 |
|---|---|---|
| flat at the last Sun–Sat week (427/wk, 9/7 at +1) | 1830 | 15396 |
| flat at the last Sat–Fri week (408/wk, 9/7 at +1) | 1749 | 15315 |
| **this forecast** | **1808** | **15374** |
| flat at λ₀ = 435/wk (blended bridging at +1) | 1867 | 15433 |
| 6-week fit 0.98854/wk continued from 439.5 | 1833 | 15399 |
| flat at the 10-week mean (465.9/wk) | 1997 | 15563 |

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone. All use the **naive 9/7 = 1.285714** scaling at +1 and
none uses the 12-19 observation, so my adjustments must earn their keep.

| baseline | +1 (9 d) | +2 | +3 | +4 | 30-day total | cum. at 2027-01-17 |
|---|---|---|---|---|---|---|
| **B1a** last Sun–Sat weekly increment held constant (427) | 549 | 427 | 427 | 427 | 1830 | 15396 |
| **B1b** last Sat–Fri weekly increment held constant (408) | 525 | 408 | 408 | 408 | 1749 | 15315 |
| **B2** last week-on-week ratio (0.944690) continued from 427 | 519 | 381 | 360 | 340 | 1600 | 15166 |
| **B3** 6-week fit continued (439.5 at wk 20, × 0.98854/wk) | 559 | 429 | 425 | 420 | 1833 | 15399 |
| **B4** 4-week mean held constant (1816/4 = 454.0) | 584 | 454 | 454 | 454 | 1946 | 15512 |
| **this forecast** | **560** | **423** | **416** | **409** | **1808** | **15374** |

Arithmetic. B1a: 427 × 1.285714 = 549.0 → 549. B1b: 408 × 1.285714 = 524.6 → 525.
B2: 427/452 = 0.944690; 427 × 0.944690 = 403.38, × 1.285714 = 518.6 → 519; then 403.38 × 0.944690 =
381.07 → 381 → 360.00 → 360 → 340.09 → 340. B3: 439.5 × 0.98854 = 434.46, × 1.285714 = 558.6 → 559; then
429.48 → 429, 424.56 → 425, 419.69 → 420. B4: 454 × 1.285714 = 583.7 → 584.

Why the published path should beat all five:

- **B1a/B1b are the "hold the last week" family, and the two variants differ by 4.6 %** purely because of
  grid alignment (427 vs 408 on nearly the same data, §4). A forecaster must choose, and a single week is
  a ±0.076-log draw (innovation sd 0.0755). My λ₀ = 435 blends four reads and two fits and is immune to
  that choice; neither B1 variant has a trend term, and the four-week blocks (0.99443), the halves read
  (0.98830), the 10-week fit (0.98650) and six other estimates are all below 1. I sit 1.2 % below B1a and
  3.4 % above B1b on the 30-day total — deliberately *between* them, which is where the evidence is.
- **B2** compounds a single −0.056898 innovation — only **−0.59σ** on the recent innovation sd (0.0755) —
  to 340 cases/week by +4, below every week in the file since w/e 2026-09-19, in direct contradiction of
  **r₁ = −0.5035** (a down-week is followed by an up-step). It is 11.5 % below my total and is the
  baseline I most expect to beat.
- **B3** is the closest competitor from above (1833 vs 1808, 1.4 %). Its level is sound; its weakness is
  that its slope rests on six points containing the 497 outlier and it ignores the shorter-window reads
  (fortnight blocks 0.96857, 4-week fit 0.95825, 5-week fit 0.98241), all steeper. My path uses the
  **median** of nine estimates rather than one of them.
- **B4** has no trend term at all and its level (454.0) is a 4-week mean that still contains the 497 week;
  it is 7.6 % above my total.
- **None of the five uses the observed 2026-12-19 increment (+71)**, which is one of the nine days in the
  +1 window (12.7 % of the forecast mass there), and none adjusts the 9-day bridging interval for its
  extra Saturday and Sunday. Together those move my +1 by +2.0 % relative to a naive-scaled λ₀.
- All five are **points**; the published forecast is a calibrated distribution with 21 rounds of interval
  history behind its width calibration (§7.2).

---

## 6. Deaths

### 6.1 Level at the anchor (λ_D, weekly rate at the centre of w/e 12-19)

| read | arithmetic | weekly rate |
|---|---|---|
| last Sun–Sat week (w/e 12-19) | 6843 − 6598 | **245** |
| last Sat–Fri week (w/e 12-18) | 6800 − 6575 | **225** |
| trailing 14 d to 12-19 | (6843 − 6332)/2 = 511/2 | **255.5** |
| trailing 21 d to 12-19 | (6843 − 6056)/3 = 787/3 | **262.3** |
| trailing 28 d to 12-19 | (6843 − 5810)/4 = 1033/4 | **258.25** |
| 10-week mean (wk 11–20) | 2507/10 | **250.7** |
| mean of the 7 rolling 7-day windows ending 12-13 … 12-19 | 1716/7 | **245.1** |
| 6-week fit at wk 20 (§6.2) | 245 × e^0.0606708 | **260.3** |
| 10-week fit at wk 20 (§6.2) | 245 × e^0.0471086 | **256.8** |

The four-read construction gives (245 + 255.5 + 262.3 + 250.7)/4 = 1013.5/4 = **253.4**; with the two fits,
(253.4 + 260.3 + 256.8)/3 = 770.5/3 = **256.8**.

**I publish λ_D = 250 deaths/week** (35.7/day) — a **5.7 % downward revision** of last round's 265,
reversing two consecutive upward resets (244 → 255 → 265). It sits above the last Sun–Sat week (245) and
the rolling-window mean (245.1), below the 10-week mean (250.7 — essentially equal), and well below the
four-read figure (253.4) and both fits (256.8, 260.3). Named reasons:

1. **The upward-bias story is dead.** Five consecutive positive death level errors ended with a −8.3 %
   error this round (§3.2). The thing that drove last round's reset — a death:case ratio climbing away
   from its base — reversed (§6.3).
2. **Mean reversion argues against going below 245.** Death weekly log-innovation lag-1 is
   r₁ = −0.022184/0.11533101 = **−0.1924**; the last innovation was ln(245/266) = **−0.082238**, so r₁
   leans the next step up by ≈ 0.0158 in logs → 245 × 1.016 ≈ **249**. λ_D = 250 is that figure.
3. **I stop well short of the fits (257–260)** because they are pulled up by the 276/266 pair, which is now
   bracketed by 246 and 245 and reads as a two-week excursion (§4).
4. The Sat–Fri week (225) is the lowest weekly death count in ten weeks and would argue for less than 245.
   I did **not** follow it: it is a one-grid artifact (§4) and it is the only read that low.

### 6.2 Death growth

ln220 = 5.393627, ln225 = 5.416100, ln242 = 5.488938, ln245 = 5.501258, ln246 = 5.505332,
ln262 = 5.568344, ln266 = 5.583496, ln276 = 5.620401, ln280 = 5.634789.

- **6-week fit** (245, 242, 246, 276, 266, 245), t = 0…5: Σln = 33.200683, mean **5.53344717**;
  deviations −0.03218917, −0.04450917, −0.02811517, +0.08695383, +0.05004883, −0.03218917 (Σ = 0 ✔);
  Σ(t−2.5)·dev = +0.08047293 + 0.06676376 + 0.01405759 + 0.04347692 + 0.07507325 − 0.08047293 =
  **+0.19937152**; /17.5 → slope **+0.01139266** → **1.01146/week**. Fitted at t = 5 = 245 × e^0.0606708 =
  **260.3**.
- **5-week fit** (242, 246, 276, 266, 245), mean 5.539885: Σ(t−2)·dev = +0.101894 + 0.034553 + 0
  + 0.043611 − 0.077254 = +0.102804; /10 → **1.01033/week**.
- **4-week fit** (246, 276, 266, 245), mean 5.55262175: Σ(t−1.5)·dev = +0.07093463 − 0.03388963
  + 0.01543713 − 0.07704563 = −0.0245635; /5 → **0.99510/week**.
- **3-week fit** (276, 266, 245): (ln245 − ln276)/2 = −0.119143/2 → **0.94217/week**.
- **Fortnight blocks.** 511 vs 522 (6332 − 5810); 511/522 = 0.978927; ln = −0.021299; /2 →
  **0.98941/week**.
- **Three-week blocks.** 787 vs 733 (6056 − 5323); 787/733 = 1.073670; ln = +0.071083; /3 →
  **1.02398/week**.
- **Four-week blocks.** 1033 vs 969 (5810 − 4841); 1033/969 = 1.066047; ln = +0.063960; /4 →
  **1.01612/week**.
- **Halves of the 10 weeks.** First five (225, 280, 262, 220, 245) = 1232; last five (242, 246, 276, 266,
  245) = 1275. 1275/1232 = 1.034903; ln = +0.034307; /5 → **1.00688/week**.
- **10-week fit** on weeks 11–20, t = 0…9: Σln = 55.213543, mean **5.5213543**; Σ(t−4.5)·dev =
  +0.4736444 − 0.3970215 − 0.1174743 + 0.1915910 + 0.0100482 − 0.0162082 − 0.0240335 + 0.2476168
  + 0.2174960 − 0.0904334 = **+0.4952255**; /82.5 → slope **+0.00600274** → **1.00602/week**.
  Fitted at t = 9 = 245 × e^0.0471086 = **256.8**.

**Mean of the nine = 9.00147/9 = 1.00016. Median = 1.00688.** The death series is now **flat**, not rising.

Residual sd (6-week): residuals −0.00370752, −0.02742018, −0.02241884, +0.08125750, +0.03295984,
−0.06067082 (Σ = 0 ✔); Σr² = **0.01263830**; /4 → **s_D = 0.05621** (last round 0.0403). Slope SE =
0.05621/4.18330 = 0.013437 → **t = +0.848** — down from **+3.92** last round, i.e. the one statistically
significant slope this file ever produced has evaporated with a single new week. CI ±2.776 × 0.013437 =
±0.037301 → slope CI [−0.025908, +0.048694] → **weekly-ratio CI [0.9744, 1.0499]**, which now **contains
1**. Death weekly innovation sd over the nine changes: Σ(x−m)² = 0.11533101, /8 → **0.1201** (cases
0.0755; ratio 1.59).

> **I use a mildly declining path, not a flat one and not the series' own flat fits.** The nine structural
> estimates average 1.00016, but holding deaths flat at 250/week while the case path fades to 409/week by
> +4 implies a same-window ratio of 250/409 = **0.611**, above everything except the single 0.627 week.
> Deaths lag cases by roughly one week, so a case series declining at ~1.5 %/week must pull deaths down at
> close to the same rate with a lag. The published death ratios are **0.995 / 0.992 / 0.990 / 0.988**
> (geometric mean 0.99125/week) — a fade **slower than the case path (0.98500)**, because of the lag and
> because the unresolved confirmed pool grew for a third week (§5.3), but a fade nonetheless.

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 5810/11821 = 0.49150 (11-21) · 6056/12318 = 0.49163 · 6332/12758 = 0.49632 ·
6598/13210 = 0.49947 · **6843/13637 = 0.50180 (12-19)**; at the anchor itself 6800/13566 = **0.50125**.
Weekly moves +0.00013, +0.00469, +0.00315, **+0.00233** — the drift is **decelerating**. 4-week drift
(0.50180 − 0.49150)/4 = **+0.00258/week**.

**Same-window death:case aggregates ending 12-19:** 7-day 245/427 = **0.5738**; 14-day 511/879 =
**0.5813**; 21-day 787/1319 = **0.5967**; 28-day 1033/1816 = **0.5689**. Mean of the four = 2.3207/4 =
**0.58018**. Last four weekly ratios: 0.495, **0.627, 0.588, 0.574** — falling for two weeks.

**Lagged (1-week) ratio** — deaths in week *t* against cases in week *t−1*: 245/453 = 0.541,
242/456 = 0.531, 246/445 = 0.553, 276/497 = 0.555, 266/440 = 0.605, **245/452 = 0.542**. Last four =
2.255/4 = **0.5638**; last two = **0.5735**.

**This reverses last round's structural finding.** Last round I argued that two contemporaneous ratios
(0.627, 0.588) plus a lagged jump to 0.605 constituted a genuine re-levelling from ~0.55 to ~0.59–0.61.
One week later the lagged ratio is back to **0.542** — inside the 0.531–0.555 band that held before the
excursion — and the contemporaneous ratio is 0.574. The excursion was **two weeks of noise**, not a level
shift. I therefore revert to a ratio path near the long-run aggregate rather than above it.

I set the **same-window ratio path at 0.575 / 0.577 / 0.579 / 0.581** — starting at the 7-day read
(0.5738), drifting **+0.002/week** (down from last round's +0.003, because the cumulative CFR drift is
decelerating: +0.00469, +0.00315, +0.00233). Named reasons: (i) the lagged ratio reverted; (ii) in a mildly
declining case trend the contemporaneous ratio is mechanically nudged up by the case-to-death lag
(0.5638 lagged × ~1.015 ≈ 0.572, which is where the path starts); (iii) the cumulative CFR is still
drifting up, just more slowly. Working band [0.50, 0.64]; the path stays below the highest observed weekly
ratio (0.627) and far below the resolved-outcome ratio.

**Resolved-outcome CFR at 12-19:** 6843/(6843 + 3849) = 6843/10692 = **0.64001**. Unresolved confirmed
pool = **2945** (§5.3), which at that ratio alone owes ≈ 2945 × 0.64001 = **1885 further deaths**. This is
the capacity argument: weekly reported deaths are not supplied only by weekly new confirmations, which
keeps the lower bound well above zero and makes the upper tail physically available.

### 6.4 Central path for deaths — three routes, then a blend

**Death day-of-week factors (same four weeks; total 1033 deaths, 36.893/day):** Sun 34.25 (0.92836),
Mon 37.5 (1.01646), Tue 34.5 (0.93513), Wed 41.75 (1.13165), Thu 40.0 (1.08422), Fri 35.25 (0.95547),
Sat 35.0 (0.94869). Column sums 137, 150, 138, 167, 160, 141, 140 = 1033 ✔. Bridging weights: 8-day
Sun→Sun = 7.92834/7 = 1.132620, blended 50/50 with 8/7 → **1.137739**; 9-day Sat→Sun = 8.87703/7 =
1.268147, blended with 9/7 → **1.276931**.

- **(A) Same-window ratio on the case medians.** 560 × 0.575 = **322.0**; 423 × 0.577 = **244.1**;
  416 × 0.579 = **240.9**; 409 × 0.581 = **237.6**. Total **1044.6**.
- **(B) Direct death-series extrapolation** from λ_D = 250 with death weekly ratios
  0.995 / 0.992 / 0.990 / 0.988 (§6.2 box). +1 by the same two routes as cases:
  Route A = 250 × 0.995^1.0714 = 248.66/wk × 1.137739 = 282.9, plus the observed **43** on 12-19 = 325.9;
  Route B = 250 × 0.995 = 248.75 × 1.276931 = 317.6; 0.75/0.25 blend = **323.8**.
  +2 = 248.75 × 0.992^1.143 = **246.5**; +3 = 246.5 × 0.990 = **244.0**; +4 = 244.0 × 0.988 = **241.1**.
  Total **1055.4**.
- **(C) Lagged ratio 0.567 on the case series shifted back one window** (0.567 sits between the four-read
  lagged mean 0.5638 and the last two 0.5735). +1 is driven by the observed last-week case rate 427/wk
  scaled to the 9-day window: 427 × 1.291542 = 551.5 → × 0.567 = **312.7**; +2 ← the +1 case weekly rate
  429.78 → **243.7**; +3 ← 422.9 → **239.8**; +4 ← 416.1 → **235.9**. Total **1032.1**.

The three routes bracket 1032.1–1055.4, a **2.3 % spread**. Blend with weights **1 / 1 / 0.5** (A and B are
the structurally distinct extremes; C shares its case input with A and is the noisier alignment):

- +1 = (322.0 + 323.8 + 0.5 × 312.7)/2.5 = 802.15/2.5 = 320.9 → **321**
- +2 = (244.1 + 246.5 + 0.5 × 243.7)/2.5 = 612.45/2.5 = 245.0 → **245**
- +3 = (240.9 + 244.0 + 0.5 × 239.8)/2.5 = 604.80/2.5 = 241.9 → **242**
- +4 = (237.6 + 241.1 + 0.5 × 235.9)/2.5 = 596.65/2.5 = 238.7 → **239**

**Death medians (new): 321 / 245 / 242 / 239** (30-day total **1047**).
**Cumulative:** 6800 → **7121** → **7366** → **7608** → **7847**.

| horizon | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 (9 d) | 321 | 35.7 | 7121 | 321/560 = 0.5732 | 7121/14126 = 0.50411 |
| +2 | 245 | 35.0 | 7366 | 245/423 = 0.5792 | 7366/14549 = 0.50629 |
| +3 | 242 | 34.6 | 7608 | 242/416 = 0.5817 | 7608/14965 = 0.50839 |
| +4 | 239 | 34.1 | 7847 | 239/409 = 0.5843 | 7847/15374 = 0.51040 |

Implied same-window ratios 0.573–0.584 sit inside the observed aggregate band (0.5689–0.5967) and below
the highest single week (0.627). Implied cumulative CFR drifts +0.00286, +0.00218, +0.00210, +0.00201 per
week from 0.50125 — straddling the observed 4-week drift (+0.00258) and the latest weekly move (+0.00233)
— and stays far below the 0.64001 resolved-outcome ratio.

**Floor / step sanity.** The +1 median needs 35.7 deaths/day against **35.0** in the last Sun–Sat week,
36.5 over 14 days, 37.5 over 21 and 36.9 over 28 — i.e. essentially flat on the last week and below every
longer window.
**Capacity sanity.** The 30-day median total (1047) is well under the ~1885 deaths owed by the unresolved
pool alone, so no path here requires newly reported cases to die.

### 6.5 Death baselines (required)

All use the naive 9/7 = 1.285714 at +1 and none uses the 12-19 observation.

| baseline | +1 (9 d) | +2 | +3 | +4 | 30-day total | cum. at 2027-01-17 |
|---|---|---|---|---|---|---|
| **B1a** last Sun–Sat weekly increment held constant (245) | 315 | 245 | 245 | 245 | 1050 | 7850 |
| **B1b** last Sat–Fri weekly increment held constant (225) | 289 | 225 | 225 | 225 | 964 | 7764 |
| **B2** last week-on-week ratio (0.921053) continued from 245 | 290 | 208 | 191 | 176 | 865 | 7665 |
| **B3** 6-week fit continued (260.3 at wk 20, × 1.01146/wk) | 338 | 266 | 269 | 272 | 1145 | 7945 |
| **B4** 4-week mean held constant (1033/4 = 258.25) | 332 | 258 | 258 | 258 | 1106 | 7906 |
| **this forecast** | **321** | **245** | **242** | **239** | **1047** | **7847** |

My total sits 0.3 % below B1a, 8.6 % above B1b, 21.0 % above B2, 8.6 % below B3 and 5.3 % below B4.

- **B1a is again the strongest competitor and my path is deliberately close to it** — the evidence says
  "near-flat with a mild lagged fade". Where I differ: B1a keys off one week (245) while λ_D = 250 blends
  four reads, two fits and a mean-reversion correction; B1a has no trend term, uses the naive 9/7, and
  ignores the observed 12-19 (+43, the equal-highest day of the week). **B1b** keys off the Sat–Fri week
  (225), the lowest in ten weeks and 8.2 % below the same data on the other grid.
- **B2** compounds a single −0.082238 innovation (−0.68σ on the death innovation sd 0.1201) to 176/week by
  +4 — below every week in the file since w/e 2026-09-19 — against r₁ = −0.19 and a growing unresolved
  pool of 2945. It is the baseline I most expect to beat.
- **B3** compounds a slope with **t = +0.848** (not significant, CI containing 1) to 272/week by +4,
  implying a same-window ratio of 272/409 = **0.665**: above every observed week (max 0.627) **and** above
  the 0.64001 resolved-outcome ceiling. Not credible as a median.
- **B4** has no trend term and its level (258.25) sits above both the last week and the 14-day rate.
- My path rests on three structurally distinct routes agreeing to 2.3 % and on a ratio path tied
  cell-by-cell to the case medians.

---

## 7. Joint distribution, dependence, and intervals

### 7.1 The one joint distribution and the dependence assumed

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus
window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D,
(ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent
window-specific shock. The dominant uncertainties — where the current rate really is (the two grids
disagree by 4.7 %/8.2 %, §4; realised level-error rms 0.0556/0.1175, §3.2) and whether the mild decline
continues, flattens or steepens (nine case estimates span 0.9583–0.9944; 6-week CI [0.9548, 1.0235]) — are
by construction common to all four windows.

**I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons** (unchanged for
several rounds). High but not 1: the window-specific component is still material (innovation sd 0.0755
cases / 0.1201 deaths) and is *negatively* autocorrelated at lag 1 (**r₁ = −0.5035** cases, **−0.1924**
deaths), which argues against ρ = 1. I did not lower ρ despite the strong negative case r₁, because r₁
describes the window-specific shock only, not the shared level/trend factor that dominates the variance
decomposition in §7.2.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile
(one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the
median and shrink it, because a sum of imperfectly correlated deviations has smaller spread than the
arithmetic sum of individual spreads. With approximately equal per-window spreads and uniform ρ = 0.85,
the shrink factor is sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h:

- h = 1: **1.000000** · h = 2: √3.7/2 = **0.9617692** · h = 3: √8.1/3 = **0.9486833** ·
  h = 4: √14.2/4 = **0.9420722**

Equal-spread approximation checked: case one-sd spreads are 560 × 0.118 = 66.1, 423 × 0.130 = 55.0,
416 × 0.142 = 59.1, 409 × 0.157 = 64.2 (max/min 1.20); deaths 53.0, 44.6, 48.2, 52.6 (1.19). Close enough
that the uniform factors are used directly. (+1 is the widest in absolute terms because it covers 9 days.)

**Worked example (cases, lo90):** per-window `new` deviations from the medians are −96, −77, −83, −89;
running sums −96, −173, −256, −345; shrunk by 1.000000/0.9617692/0.9486833/0.9420722 → −96,
−166.39 → −166, −242.86 → −243, −325.01 → −325; subtracted from the median cumulatives 14126, 14549,
14965, 15374 → **14030, 14383, 14722, 15049**.

**Worked example (deaths, hi90):** deviations +103, +91, +99, +110; running sums +103, +194, +293, +403;
shrunk → +103, +186.58 → +187, +277.96 → +278, +379.66 → +380; added to 7121, 7366, 7608, 7847 →
**7224, 7553, 7886, 8227**.

Every cumulative cell in the CSV is built this way: running sum of `new` deviations, shrunk, rounded to the
nearest integer, applied to the median cumulative.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below
the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416,
25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**Shoulder-fattening factor φ** (retained unchanged): 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65,
1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90 %
interval is exactly the lognormal one while the 50 % interval is ~13 % wider. The effective exponents
**w = φ·|z|** used for every cell are

| central interval | 10 % | 20 % | 30 % | 40 % | 50 % | 60 % | 70 % | 80 % | 90 % |
|---|---|---|---|---|---|---|---|---|---|
| **w** | 0.150840 | 0.301427 | 0.450801 | 0.603060 | 0.762185 | 0.925760 | 1.108948 | 1.332864 | 1.644900 |

**Base σ for cases — two independent derivations.**

*Route 1, regression prediction sd*: s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.05235, n = 6,
Σ(t−t̄)² = 17.5, and k = weeks from the 6-week regression centre (t = 2.5 ⇒ 2026-11-28.5) to each window
centre (12-23, 12-31, 01-07, 01-14 ⇒ 24.5, 32.5, 39.5, 46.5 days ⇒ k = 3.500, 4.643, 5.643, 6.643).
k²/17.5 = 0.700000, 1.231829, 1.819623, 2.521680; + 1.166667 → 1.866667, 2.398496, 2.986290, 3.688347;
√ → 1.366260, 1.548708, 1.728088, 1.920508; × s → **0.0715 / 0.0811 / 0.0905 / 0.1005**.

*Route 2, variance decomposition*: window-specific noise **0.078** (just above the 9-change estimate
0.0755); λ₀ level uncertainty **0.056** (rms of the eleven realised level log errors = 0.0556);
trend uncertainty **0.020/week** (above both the slope SE 0.0125 and the structural-estimate log-sd 0.0115,
held at 0.020 for model uncertainty because the nine estimates span 0.9583–0.9944) × weeks from the
anchor-week centre (12-16) to each window centre (1.000, 2.143, 3.143, 4.143) = 0.0200, 0.04286, 0.06286,
0.08286. Base = 0.078² + 0.056² = 0.006084 + 0.003136 = 0.009220. Root-sum-square:
√0.009620 = 0.09808; √0.011057 = 0.10515; √0.013171 = 0.11476; √0.016086 = 0.12683.
**+1 is reduced** because 1 of its 9 days is already observed (71 of a 560 median = 12.7 % of the window):
scaling the window-noise sd by √0.873 gives 0.0729, so √(0.0729² + 0.056² + 0.020²) = √0.008850 =
**0.09407**; I carry **0.0950**, hedged upward because the 12-19 figure is a reconstruction (§1 note 2).

Two-route midpoints: **0.08325 / 0.09315 / 0.10265 / 0.11365**. I publish
**cases base σ = 0.118 / 0.130 / 0.142 / 0.157**, i.e. **1.42 / 1.40 / 1.38 / 1.38 ×** the midpoints (last
round a flat 1.38 ×). In absolute terms that is a **~2.6–3.6 % widening** of last round's
0.115/0.125/0.137/0.152 — a small partial reversal of last round's 13 % narrowing.

Why a small widening, and why the extra is front-loaded:

- **For (wider):** the +1 bridging interval is **9 days, not 8**, so more calendar risk sits in it; the
  6-week residual sd rose 0.0484 → **0.05235** and the slope t went −0.019 → −0.921, i.e. the series is
  genuinely moving and the model is doing more work; the pipeline's parser has failed on **every day since
  2026-12-06**, so the whole series is carried by one route; **+1 ends on Sunday 2026-12-27**, two days
  after Christmas, and the file demonstrates INSP occasionally does not publish (7 missing rows, 2 blank
  cell-pairs, §1 note 4).
- **Against (so the widening is small, not large):** 21 rounds have now produced **zero** 90 %-band
  breaches against ≈2.1 expected (P = 0.9²¹ = 0.109), and the last two +1 outturns landed at ≈33rd and
  ≈33rd percentiles — inside the central 40 %. Both innovation sd (0.0787 → 0.0755) and the day-of-week
  bridging uncertainty fell. The holiday check in §1 found **no level effect** at the two holidays the
  series covers.

**Base σ for deaths = 1.40 × cases: 0.165 / 0.182 / 0.199 / 0.220** (last round 1.38 ×). Grounds:

- death 6-week residual sd **0.05621** vs case 0.05235 → ratio **1.07** (last round 0.83 — reversed,
  because the death series lost its clean trend); death slope CI width in logs 0.074602 vs case 0.069478 →
  ratio **1.07** likewise;
- death innovation sd 0.1201 vs case 0.0755 → ratio **1.59**;
- realised death level log-error rms 0.1175 vs case 0.0556 → ratio **2.11**.
  1.40 sits between the regression read (1.07) and the innovation read (1.59), far below the level-error
  read (2.11). Cross-check against the deaths' own two routes: route 1 (s_D = 0.05621 × the same
  √-factors) gives 0.0768/0.0871/0.0971/0.1080; route 2 (window noise 0.122 with the same +1 partial-
  observation reduction, level uncertainty 0.118, trend 0.030/week × 1.000/2.143/3.143/4.143) gives
  0.1680/0.1815/0.1942/0.2104; midpoints 0.1224/0.1343/0.1457/0.1592. The published death σ is
  **1.35/1.36/1.37/1.38 ×** those midpoints — consistent with the 1.38–1.42 applied to cases.

**Right skew, re-shaped by horizon this round: σ_R/σ_L = 1.06 (+1), 1.12 (+2), 1.10 (+3), 1.10 (+4)**,
with σ_L = base × 2/(1+k) and σ_R = base × 2k/(1+k). Reasons, each one-sided and named:

- The standing **upside** channels are unchanged: the 140-day-stale 13,393-case investigation pool with the
  2026-07-22 dump precedent (+369 cases, +236 deaths in a day), and INSP republication. There is no
  mechanism by which a *downward* reporting surprise of comparable size occurs, since confirmations
  already made are not subtracted.
- **New this round:** the +1 horizon date is the Sunday two days after Christmas. If a SitRep is skipped or
  delayed, the reported cumulative on 12-27 is **low**, and the deferred increments land inside **+2**.
  That is a genuine downside channel at +1 and a genuine *extra* upside channel at +2. Hence the skew is
  trimmed to 1.06 at +1 and raised to 1.12 at +2, returning to 1.10 at +3/+4 where the holiday has washed
  out. The medians are **not** shifted for this (§1 holiday check found no level effect).

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.114563 | 0.121437 | 0.160194 | 0.169806 |
| +2 | 0.122642 | 0.137359 | 0.171698 | 0.192302 |
| +3 | 0.135238 | 0.148762 | 0.189524 | 0.208476 |
| +4 | 0.149524 | 0.164476 | 0.209524 | 0.230476 |

**Why they grow with horizon.** (i) Trend direction is genuinely two-sided: the case 6-week slope CI
[0.9548, 1.0235] and the death CI [0.9744, 1.0499] both straddle 1. (ii) Both tails stay open: upside = the
stale investigation pool, republication, the four-week block read 0.99443, the death 3-week block read
1.02398; downside = the fortnight blocks 0.96857, the 4-week case fit 0.95825, the September precedent
(596 → 395 in two weeks, −34 %). (iii) Only the shared level error is common across windows; window noise
and trend error accumulate. (iv) One ninth of the +1 window is already observed; none of +2…+4 is.

**Worked example (+1 cases, median 560, σ_L = 0.114563, σ_R = 0.121437):**
lo90 = 560 × e^(−1.6449 × 0.114563) = 560 × e^(−0.188444) = 560 × 0.828248 = 463.82 → **464**;
lo50 = 560 × e^(−0.762185 × 0.114563) = 560 × e^(−0.087318) = 560 × 0.916385 = 513.18 → **513**;
hi50 = 560 × e^(+0.762185 × 0.121437) = 560 × e^(0.092557) = 560 × 1.096975 = 614.31 → **614**;
hi90 = 560 × e^(1.6449 × 0.121437) = 560 × e^(0.199752) = 560 × 1.221099 = 683.82 → **684**.
Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

**Worked example (+1 deaths, median 321, σ_L = 0.160194, σ_R = 0.169806):**
lo90 = 321 × e^(−0.263503) = 321 × 0.768356 = 246.64 → **247**;
hi90 = 321 × e^(0.279310) = 321 × 1.322218 = 424.43 → **424**.

### 7.3 Reading the bounds

- **+1 cases lo90 = 464 over 9 days = 51.6/day** (7-day equivalent **361**/week) — below every week in the
  last ten (lowest 427). The "the decline has just steepened sharply, and/or a SitRep is missed over
  Christmas" corner.
- **+1 cases hi90 = 684 over 9 days = 76.0/day** (7-day equivalent **532**/week) — above every week since
  w/e 2026-09-12. The batch-confirmation / republication corner.
- **+4 cases lo90 = 320/week**, −26.4 % on λ₀ = 435: a sustained ≈0.927/week decline for four straight
  weeks, milder than the observed September descent (596 → 395 in two weeks) and therefore reachable.
- **+4 cases hi90 = 536/week**, +23 % on λ₀ — just below the outbreak's second-highest week (596), i.e.
  the band contains "the plateau resumes".
- **+1 deaths lo90 = 247 over 9 days = 27.4/day** (7-day equivalent **192**/week) — below every week since
  w/e 2026-09-26 (202). A real floor, kept well above zero by the ~1885 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 424 over 9 days = 47.1/day** (7-day equivalent **330**/week) — above every one of the
  last ten weeks (max 280) and just below the outbreak's highest week (365). The band comfortably contains
  "the 0.627 ratio week was real and returns", which is the main way the median is wrong on the high side.
- **+4 deaths hi90 = 349/week = 49.9/day**, +40 % on λ_D = 250 — just below the outbreak's highest week
  (365). **+4 deaths lo90 = 169/week** — below every week since early September, i.e. the band contains a
  reversion of the ratio to ~0.45.
- **CFR coherence at +4:** hi90 8227/15820 = 0.5201; median 7847/15374 = 0.5104; lo90 7594/15049 = 0.5046.
  All near the ~0.58 incremental ratio blended with the 0.50125 anchor CFR, and far below the 0.64001
  resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 8227 − 6800 = **1427** against
  ~1885 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90 %: 220, 184, 198, 216 · 50 %: 101, 85, 91, 99
- cases cumulative — 90 %: 220, 388, 571, 771 · 50 %: 101, 179, 263, 354
- deaths new — 90 %: 177, 151, 164, 180 · 50 %: 81, 69, 75, 81
- deaths cumulative — 90 %: 177, 316, 467, 633 · 50 %: 81, 144, 214, 288

`new` 90 % widths as a fraction of the median are strictly increasing: cases 0.393 → 0.435 → 0.476 →
0.528; deaths 0.551 → 0.616 → 0.678 → 0.753. (The +1 relative widths are not directly comparable with +2
because +1 covers 9 days, but the ordering holds either way.) Cumulative widths increase strictly with
horizon for both metrics and are **below** the arithmetic sum of the four `new` widths, as the ρ = 0.85
shrink requires (cases 771 < 220 + 184 + 198 + 216 = 818; deaths 633 < 177 + 151 + 164 + 180 = 672).

Comparison with last round at +1 relative to the median: cases `new` 90 % width 0.383 → 0.393 (+2.6 %);
deaths `new` 0.537 → 0.551 (+2.6 %). At +4: cases 0.512 → 0.528 (+3.1 %); deaths 0.716 → 0.753 (+5.2 %).
The widening is deliberate (§3.3 items 3–4, §7.2) and is, with the steeper case slope and the downward
death reset, the third change this round.

---

## 8. Key assumptions, judgement calls and limitations

1. **The anchor is 2026-12-18 (13566 / 6800)**, not 12-19, because the 12-19 row has cases and deaths
   blank (§1 note 1, §2). The 12-19 increments (+71 / +43) are used as **supplementary evidence** inside
   the +1 window and as the last day of the last complete Sun–Sat week. They are a reconstruction from
   `github_parser_conflicts` + `insp_fallback`, validated on 12 of 13 preceding days (§1 note 2). **If that
   reading is wrong**, the +1 medians are ~2 % too high for cases and ~2 % too high for deaths, and the
   week-20 totals in §4 should read 356+x and 202+y instead of 427 and 245. This is the single largest
   data-interpretation call in this file and it is why the +1 σ was hedged upward from 0.0941 to 0.0950.
2. **λ₀ = 435 is a judgement call** (§5.1) — below the three-construction figure (440.0), above the last
   Sun–Sat week (427) and the rolling-window mean (423.3), well above the Sat–Fri week (408). It rests on
   mean reversion (r₁ = −0.5035 after a −0.0569 down-step) pulling up against the two lowest reads pulling
   down. If the Sat–Fri read (408) is the truth, the +1 median is ~6 % high (about lo30 of the published
   band); if the four-read figure (443) is, it is ~2 % low.
3. **Central case path = a mild decline: 0.988/0.986/0.984/0.982** (geometric mean 0.98500). Rests on: ten
   weekly totals 477, 509, 503, 453, 456, 445, 497, 440, 452, 427; nine structural estimates **all below
   1** with median 0.98512; a 6-week fit of 0.98854 (t = −0.921, CI [0.9548, 1.0235]); a 10-week fit of
   0.98650; a first-half/second-half read of 0.98830.
4. **The +1 bridging construction** (observed 12-19 + an 8-day forecast at factor 1.1438, blended 0.75/0.25
   with a full 9-day forecast at factor 1.291542) is a judgement call worth +2.0 % on the +1 median versus
   a naive 9/7 applied to λ₀. The day-of-week table has **shifted a lot** in four weeks (Sunday 0.958 →
   1.014, Friday 0.844 → 0.983), so it is used only at 50 % weight against the naive factor.
5. **The death level is reset DOWN to λ_D = 250 and the path made mildly declining**, reversing two rounds
   of upward resets and last round's flat path. This rests on: the lagged ratio falling 0.605 → **0.542**;
   the contemporaneous ratio 0.588 → **0.574**; the 6-week death slope t collapsing **+3.92 → +0.85** with
   a CI that now contains 1; a −8.3 % death level error last round; and the 276/266 pair now being
   bracketed by 246 and 245. **If the ratio instead resumes climbing at the 6-week fitted rate, the +4
   median is ~14 % low** — about hi70 of the published band. **If deaths follow cases down one-for-one
   without the lag cushion, the +4 median is ~5 % high.** This is the most consequential judgement in this
   file and the reason the death σ multiple is 1.40.
6. **ρ = 0.85 across horizons** is an assumption, not an estimate; it is the only dependence input and it
   determines the cumulative widths (§7.1). A lower ρ would narrow the far-horizon cumulative bands.
7. **No turning point is imposed in either direction.** I do not assert the decline accelerates into an
   endgame, and I do not extrapolate the death series' own flat-to-rising fits (up to 1.0240/week). Both
   one-sided reads are explicitly *not* followed. No floor and no end date are imposed on either metric.
8. **Reporting-artifact watch.** No backlog dump and no testing-scale-up step is visible in the ten-week
   window; `outdated_INSP_reports.csv` has had no entry since 2026-10-05. There is **no right-edge taper**
   this round (12-18 and 12-19 are the week's two largest case days), so no truncation correction.
   The live artifacts are (a) the parser failure on every day since 12-06, so the series is carried by one
   route, and (b) the Christmas/New Year period spanning +1 and +2. The holiday check in §1 found **no
   level effect** at 2026-08-01 or 2026-06-30, so **no median was shifted**; the risk is handled by the
   width increase and the horizon-varying skew (§7.2).
9. **Data too thin for a defensible forecast, so not attempted:** suspected cases and suspected deaths
   (stale since 2026-08-04 and 2026-07-11); `national_suspected_cases_under_investigation` (140 days stale,
   used only to keep the right tail open); any sub-national or health-zone breakdown (absent from the
   processed series); any intervention effect (no vaccination, therapeutic or response-capacity data
   anywhere in the repository, and the mobility mirror is static or pre-outbreak with nothing after
   2026-06-08); Uganda / spillover (frozen at 20 cases / 2 deaths, file ends 2026-07-28). Isolation
   occupancy is used **directionally only** because of its duplicate and implausible readings.
10. **Scope.** This forecasts reported *confirmed counts* only. It is not a statement about true incidence,
    under-ascertainment, curve-shape change, or cross-border spread.

## 9. Self-check

- Header matches the required string exactly; **16 rows** (2 metrics × 2 types × 4 horizons); `country`
  = DRC throughout; `metric` ∈ {cases, deaths}; `type` ∈ {new, cumulative}; `horizon` ∈ {+1,+2,+3,+4};
  `horizon_date` ∈ {2026-12-27, 2027-01-03, 2027-01-10, 2027-01-17}; `days_from_anchor` ∈ {9, 16, 23, 30}.
- Ordering lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90 verified for all 16 rows; all values are
  non-negative integers.
- `new` at +1 covers 2026-12-19 … 2026-12-27 (**9 days**); +2…+4 each cover the 7 days ending 2027-01-03,
  2027-01-10 and 2027-01-17.
- `+1` cumulative = anchor + `+1` new at **every** quantile: checked cell by cell, e.g. cases
  13566 + 464 = 14030, 13566 + 560 = 14126, 13566 + 684 = 14250; deaths 6800 + 247 = 7047,
  6800 + 321 = 7121, 6800 + 424 = 7224.
- Cumulative quantiles are ≥ the anchors (13566 / 6800) and non-decreasing across horizons at every
  quantile level (e.g. cases lo90 14030 → 14383 → 14722 → 15049; cases hi90 14250 → 14771 → 15293 →
  15820; deaths lo90 7047 → 7237 → 7419 → 7594; deaths hi90 7224 → 7553 → 7886 → 8227).
- Every CSV value traces to §5.4 (case medians), §6.4 (death medians), §7.2 (quantile exponents and sds)
  and §7.1 (cumulative shrinkage), with worked examples shown for the extremes of each metric.
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv` (counts),
  `data/processed/DRC_numerical_data_daily_metadata.json` (the 12-19 increments and anchor confirmation),
  `data/processed/outdated_INSP_reports.csv`, `data/processed/uganda/*` or
  `data/processed/README_bdbv2026_mobility_data.md` (provenance and staleness). No external or remembered
  figure is used.
