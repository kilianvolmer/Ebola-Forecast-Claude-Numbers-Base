# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date 2026-12-29** (Tue) · cutoff 2026-12-29T06:15Z · country **DRC only** ·
output `forecasts/numbers/2026-12-29.csv` (16 rows)

Scope: reported **confirmed** cases and confirmed deaths in the DRC national series. Not curve-shape
change, not spillover, not under-ascertainment. Every source read is a count table, a provenance record or
a dataset description; no operational biological, laboratory, clinical or protocol content is used, sought
or reproduced. All arithmetic done by hand; no code run.

---

## 1. Sources read, and data-quality findings

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` (217 data rows, 2026-05-14 → **2026-12-27**) | The entire count basis: anchor, daily/weekly increments, recoveries, isolation occupancy, gap checks |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; GitHub feed latest **2026-12-25** (14001 / 7066); `github_parser_conflicts` (daily increments 12-06…12-25); `insp_fallback` / `insp_gap_fallbacks` for **12-26 (SitRep N226)** and **12-27 (N227)** → the 12-26/12-27 increments |
| `data/processed/outdated_INSP_reports.csv` (6 lines) | Republication history: 5 entries, latest **2026-10-05**, unchanged for 12 rounds |
| `data/processed/README_bdbv2026_mobility_data.md`; `data/processed/uganda/*` (read in prior rounds, unchanged) | Mobility layers static/pre-outbreak (newest in-window snapshot ends 2026-06-08); Uganda frozen at 20 cases / 2 deaths, file ends 2026-07-28. Neither contributes to a DRC count forecast |
| `forecasts/numbers/2026-12-22.csv` + `reasoning/2026-12-22_numbers-forecast.md` | Previous published quantiles and method, scored in §3 (no `prior_forecasts/` mount this run). **A prior, not a template** |

1. **The last two CSV rows (12-26, 12-27) have blank cumulative confirmed cases and deaths.** 12-26 carries
   only isolation = 229; 12-27 carries recovered = 3963 and isolation = 900. **Anchor = 2026-12-25.**
2. **The 12-26 / 12-27 increments are recoverable and used as supplementary evidence.** Since 2026-12-06
   the SitRep layout defeats the parser: it reads the "new today" cell. `github_parser_conflicts` logs a
   `parser_value` for every day 12-06…12-25; the gap-fallback entries for 12-26 (N226) and 12-27 (N227)
   have the same shape. **Validation on 12-06…12-25:** parser cases 82, 48, 68, 81, 68, 53, 52, 67, 68,
   46, 53, 48, 73, 71, 72, 50, 69, 47, 71, 55 vs GitHub cumulative first differences — **20/20 exact**.
   Parser deaths 52, 32, 29, 50, 50, 30, 23, 36, 43, 32, 31, 26, 33, 43, 36, 38, 38, 19, 43, 45 —
   **18/20** (12-13 off by 1, 12-24 off by 4). Last round I predicted 12-19 = +71/+43 on this logic and the
   series then printed 13637 / 6843 — **exactly +71/+43**; the method is confirmed.
   So **12-26 = +47 cases / +34 deaths** (cum. 14048 / 7100) and **12-27 = +59 / +26** (cum. 14107 / 7126).
   I do **not** move the anchor to them (the pipeline declined to write those cells); they are used as the
   first two of the nine days in the +1 window and as the last day of the last complete Sun–Sat week.
   Residual risk goes in the width (§7.2), not the median. Deaths are the weaker reconstruction (2/20
   misses) — one reason death σ exceeds case σ.
3. Long-stale columns: suspected cases (270, 2026-08-04), suspected deaths (91, 2026-07-11),
   `national_suspected_cases_under_investigation` (**13393, 2026-08-04 — 146 days stale**).
4. Missing rows/cells elsewhere (no rows 06-12, 06-26, 06-28, 07-16, 07-28, 07-29, 11-02; blanks on 10-07,
   10-08 and now 12-26, 12-27) fall on **no Saturday** used below, so every Sun–Sat weekly increment in §4
   is an exact difference of two observed (or, for 12-26, reconstructed) endpoints.
5. `national_suspected_cases_in_isolation` still has duplicates and implausible jumps (**229 on 12-26**
   against 846 on 12-25 and 900 on 12-27). Used **directionally only**; the 12-26 reading is discarded.
6. `outdated_INSP_reports.csv`: no new entry since 2026-10-05.

**Holiday check against the series itself.** 2026-08-01 (Parents' Day): +74 cases against a surrounding
73.6/day — no dip. 2026-06-30 (Independence Day): +73 against ~60/day — no dip. **2026-12-25 itself
(Christmas Day, now observed): +55 cases / +45 deaths** — the +45 is the second-highest death day of
December, i.e. **no dip on the day**. 12-26 and 12-27 (reconstructed): 47 + 59 = 53.0 cases/day against
the week's implied ~58.7 and 34 + 26 = 30.0 deaths/day against ~36.7 — a **~10 % / ~18 % two-day sag**, but
both SitReps were published on time. Conclusion: a mild post-Christmas sag, no persistent level effect.
I therefore shift **no median** for New Year, but (i) decline to treat the last two days as the new level
and (ii) keep the skew that prices "deferred report at +1, catch-up in +2" (§7.2).

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or
therapeutic-deployment record, no response-capacity indicator and no narrative source; the mobility mirror
is static or pre-outbreak. I cannot attribute the autumn plateau, the December case decline, or the
flatness of deaths to any specific pharmaceutical or non-pharmaceutical intervention. I neither insert a
step-change for one nor exclude one. The forecast is empirical: level, weekly ratio and death:case ratio
read off the series, attributed to nothing.

---

## 2. Frame (verified against the files)

- **forecast_date 2026-12-29**, a Tuesday. Consistent with the series: the prior round established 12-19
  Sat, 12-20 Sun, 12-22 Tue; so 12-26 **Sat**, 12-27 **Sun**, 12-29 **Tue** ✔. 2026-12-25 is a **Friday**.
- **anchor_date = 2026-12-25**; anchors **cases 14001**, **deaths 7066**. Both confirmed independently by
  the metadata (`latest_date 2026-12-25`, `latest_value` 14001 and 7066).
- Horizons (first four Sundays strictly after 12-29): **+1 2027-01-03**, **+2 2027-01-10**,
  **+3 2027-01-17**, **+4 2027-01-24**. `days_from_anchor` = **9 / 16 / 23 / 30**.
- `new` at **+1** = the increase over **2026-12-26 … 2027-01-03 inclusive**, a **9-day bridging interval**
  (Sat, Sun, then a full Mon–Sun week), of which the **first two days are already reconstructed**.
  `new` at +2…+4 = the 7 days ending each horizon date. `cumulative` = anchor + Σ `new` on each path.
- **Grid.** The anchor is a Friday. Trend work runs on the **Sun–Sat grid through w/e 2026-12-26** (the
  grid of the whole scoring history, ending one day after the anchor via the reconstructed 12-26); the
  Sat–Fri week ending exactly at the anchor is a cross-check. +2…+4 are Mon–Sun weeks, so no grid aligns
  exactly anyway.

---

## 3. Scoring the previous round

**The 2026-12-22 round** anchored at 12-18 (13566 / 6800) and published +1 medians of **560 cases** /
**321 deaths** over 12-19…12-27. That window is now **fully resolved**: 12-19…12-25 observed, 12-26/12-27
reconstructed.

- cases 14107 − 13566 = **541** (observed part 14001 − 13566 = 435, plus 47 + 59)
- deaths 7126 − 6800 = **326** (observed part 7066 − 6800 = 266, plus 34 + 26)

| metric | 12-22 median | outturn | ln(obs/med) | position in that round's band |
|---|---|---|---|---|
| cases new +1 | 560 | **541** | ln(0.966071) = **−0.034513** | −0.034513/0.114563 = −0.3013 w → **exactly that row's lo20 (541)** → **40th pct** |
| deaths new +1 | 321 | **326** | ln(1.015576) = **+0.015456** | +0.015456/0.169806 = +0.0910 w → between median and hi10 (329) → ≈ **53rd pct** |

Both landed inside the central 20 %. The case median was 3.5 % high, the death median 1.6 % low. The two
headline judgements (a mild case decline; a downward death reset with a mild fade) were broadly vindicated,
but the case path was still too shallow — the **third consecutive negative case level error**.

**Updated level-error record.** Cases: λ₀ was 435; realised weekly-equivalent 541 × 7/9 = **420.8**;
ln(420.8/435) = **−0.0332**. Record: +0.062, +0.099, +0.003, +0.041, −0.100, +0.005, −0.015, +0.055,
−0.027, −0.022, −0.065, **−0.033** → mean 0.003/12 = **+0.00025**, rms √((11 × 0.0556² + 0.0332²)/12) =
√0.00292557 = **0.0541**. Unbiased over 12 rounds, **but the last three are all negative**.
Deaths: λ_D was 250; realised 326 × 7/9 = **253.6**; ln(253.6/250) = **+0.0143**. Record: +0.219, −0.002,
−0.174, +0.078, +0.014, −0.006, +0.179, +0.028, −0.083, **+0.014** → mean +0.0267, rms
√((9 × 0.1175² + 0.0143²)/10) = **0.1116**. Last round's downward death reset was right in direction but
**1.4 % too far**.

**Four changes made this round.** (1) The case decline is steepened, geometric mean **0.98500 → 0.97700**
(6-week fit 0.98854 → 0.97668, t −0.921 → **−1.895**; 10-week fit 0.98650 → 0.98151; median of nine
0.98512 → 0.97668; three negative level errors in a row). (2) **λ₀ cut 435 → 419** and **λ_D lifted
250 → 253**. (3) The death:case ratio path is **raised** (0.575→0.581 last round, **0.610→0.619** now):
the contemporaneous ratio jumped 0.574 → **0.6253** and the lagged ratio 0.542 → **0.602**. (4) **Widths
narrowed ~2.5 %** (case σ 0.118/0.130/0.142/0.157 → **0.115/0.126/0.138/0.154**) and the **death σ
multiple cut 1.40 → 1.36 ×** (case innovation sd 0.0755 → 0.0699; death 0.1201 → 0.0934; both level-error
rms fell; two of nine +1 days reconstructed rather than one).

---

## 4. The data window

**Sun–Sat weekly increments through w/e 2026-12-26** (12-26 reconstructed as 13637 + 411 = 14048 and
6843 + 257 = 7100):

| wk | w/e (Sat) | cum. cases | new cases | cum. deaths | new deaths | same-week d:c |
|---|---|---|---|---|---|---|
| 12 | 10-24 | 9964 | 509 | 4841 | 280 | 0.550 |
| 13 | 10-31 | 10467 | 503 | 5103 | 262 | 0.521 |
| 14 | 11-07 | 10920 | 453 | 5323 | 220 | 0.486 |
| 15 | 11-14 | 11376 | 456 | 5568 | 245 | 0.537 |
| 16 | 11-21 | 11821 | 445 | 5810 | 242 | 0.544 |
| 17 | 11-28 | 12318 | 497 | 6056 | 246 | 0.495 |
| 18 | 12-05 | 12758 | 440 | 6332 | 276 | 0.627 |
| 19 | 12-12 | 13210 | 452 | 6598 | 266 | 0.588 |
| 20 | 12-19 | 13637 | 427 | 6843 | 245 | 0.574 |
| **21** | **12-26 (last day reconstructed)** | **14048** | **411** | **7100** | **257** | **0.625** |

(Week 11, w/e 10-17: 9455 / 477 cases, 4561 / 225 deaths — used only for the 11-week context.)

**Daily reconciliation of the last week** (12-20…12-26): cases +72, +50, +69, +47, +71, +55, **+47** =
**411**; deaths +36, +38, +38, +19, +47, +45, **+34** = **257**. First six of each from CSV cumulative
differences; seventh from §1 note 2.

**Sat–Fri grid ending at the anchor** (cross-check): w/e 12-25 = 14001 − 13566 = **435** cases,
7066 − 6800 = **266** deaths. The grids disagree by **5.8 %** (cases) and **3.5 %** (deaths) on nearly
identical data — the reason neither level is keyed off a single week and the reason the single-week
baselines in §5.5 / §6.5 are split into two variants.

**Rolling 7-day windows ending 12-19 … 12-27.** Cases 427, 431, 413, 436, 430, 453, 435, 411, **398**;
mean 3834/9 = **426.0**. Deaths 245, 244, 239, 245, 233, 254, 266, 257, **247**; mean 2230/9 = **247.8**.
The two most recent case windows are the two lowest of the nine, and both contain the post-Christmas sag.

**The case decline has steepened; deaths have not followed.** Ten weekly case totals (wk 12–21) sum
**4593** (mean 459.3); first five 2366 (473.2), last five 2227 (445.4): 2227/2366 = 0.941251, ln =
−0.060545, /5 → **0.98796/week**. Three consecutive declining weeks (452 → 427 → 411) is the longest such
run in the file. Deaths over the same weeks sum **2539** (mean 253.9) and the last reading is **up**.

**Truncation / backlog check.** The last two days sit ~10 % (cases) and ~18 % (deaths) below day-of-week
expectation — a mild right-edge sag, handled through λ₀ selection and width, not a truncation correction
(both SitReps were published; nothing is missing). No backlog dump is present (the in-repo precedent,
+369 cases / +236 deaths on 2026-07-22, is unlike anything since). No republication since 2026-10-05. The
one live artifact is the **parser failure on every day since 12-06**, so the cumulative series is carried
entirely by the GitHub feed — priced into width (§7.2).

---

## 5. Cases

### 5.1 Level λ₀ (weekly rate at the centre of w/e 12-26, i.e. 12-23)

| read | arithmetic | weekly rate |
|---|---|---|
| last Sun–Sat week (w/e 12-26) | 14048 − 13637 | **411** |
| last Sat–Fri week (w/e 12-25, anchor-aligned) | 14001 − 13566 | **435** |
| last rolling 7 days (to 12-27) | 14107 − 13709 | **398** |
| trailing 14 d to 12-26 | 838/2 | **419.0** |
| trailing 21 d to 12-26 | 1290/3 | **430.0** |
| trailing 28 d to 12-26 | 1730/4 | **432.5** |
| 10-week mean (wk 12–21) | 4593/10 | **459.3** |
| mean of the 9 rolling 7-day windows | 3834/9 | **426.0** |
| 6-week log-linear fit at wk 21 | 411 × e^0.019494 | **419.1** |
| 10-week log-linear fit at wk 21 | 411 × e^0.024824 | **421.3** |

Four-read construction (last week, 14-day, 21-day, 10-week mean) = (411 + 419.0 + 430.0 + 459.3)/4 =
1719.3/4 = **429.8**; mean of that and the two fits = (429.8 + 419.1 + 421.3)/3 = 1270.2/3 = **423.4**.

**I set λ₀ = 419 cases/week** (59.9/day) at centre 12-23. Named judgement calls:

- It is essentially the mean of the two log-linear fits (419.1, 421.3 → 420.2), shaded down 0.3 %. Those
  are the best "level at the last week" reads; the four-read figure is pulled up by the 10-week mean
  (459.3), which still contains the October 500s the trend says we have left behind.
- **Mean reversion argues against setting λ₀ at 411.** Lag-1 autocorrelation of the nine weekly case
  log-innovations is **r₁ = −0.0228644/0.03913335 = −0.5843**. The last innovation was ln(411/427) =
  −0.038186; the AR(1) one-step log change is mean + r₁ × (last deviation) = −0.023761 +
  (−0.5843)(−0.014425) = **−0.015333** → 411 × 0.98479 = **404.8** for the next week (centre ≈ 12-30). My
  trended rate at that centre is 419 × 0.980 = **410.6**, i.e. 1.4 % above the AR(1) read — they agree.
- **Counter-evidence weighted the other way:** the rolling-7 to 12-27 reads **398**, 4.9 % below the
  λ₀-implied rate at the same centre. Not followed, because two of its seven days are the post-Christmas
  sag — but it is the main reason the +1 σ is **not** cut much despite two of nine days being known
  (§7.2). The Sat–Fri anchor week (435) pulls the other way and is also not followed: it ends before the
  sag.
- Level-error history is unbiased (mean +0.00025 over 12 rounds), so **no blanket level correction**; the
  three consecutive negative errors were handled in the **slope** (§5.4), where the evidence moved.

### 5.2 Growth: nine structural estimates, significance, noise

Logs used: ln411 = 6.018594, ln427 = 6.056780, ln440 = 6.086775, ln445 = 6.098074, ln452 = 6.113682,
ln453 = 6.115892, ln456 = 6.122493, ln497 = 6.208590, ln503 = 6.220590, ln509 = 6.232447.

- **6-week fit**, wk 16–21 (445, 497, 440, 452, 427, 411), t = 0…5: Σln = 36.582495, mean **6.0970825**;
  deviations +0.000991, +0.111507, −0.010308, +0.016599, −0.040303, −0.078489 (Σ ≈ 0);
  Σ(t−2.5)·dev = −0.0024775 − 0.1672605 + 0.0051540 + 0.0082995 − 0.0604545 − 0.1962225 = **−0.4129615**;
  /17.5 → slope **−0.0235978** → **0.97668/week**. Fitted at t = 5 = 411 × e^0.019494 = **419.1**.
- **5-week fit** (497, 440, 452, 427, 411), mean 6.0968842: Σ(t−2)·dev = −0.223412 + 0.010109 + 0 −
  0.040104 − 0.156580 = −0.409987; /10 → **0.95983**.
- **4-week fit** (440, 452, 427, 411), mean 6.0689578: Σ(t−1.5)·dev = −0.0267255 − 0.022362 − 0.006089 −
  0.075546 = −0.1307225; /5 → **0.97419**.
- **3-week fit** (452, 427, 411): (ln411 − ln452)/2 = −0.095088/2 = −0.047544 → **0.95357**.
- **Fortnight blocks:** 838 (12-13…12-26) vs 892 (11-29…12-12); 838/892 = 0.939462, ln = −0.062447, /2 →
  **0.96926**.
- **Three-week blocks:** 1290 vs 1382; ratio 0.933430, ln = −0.068890, /3 → **0.97730**.
- **Four-week blocks:** 1730 vs 1851; ratio 0.934630, ln = −0.067605, /4 → **0.98324**.
- **Halves of the 10 weeks:** 2227/2366 = 0.941251, ln = −0.060545, /5 → **0.98796**.
- **10-week fit**, wk 12–21, t = 0…9: Σln = 61.273917, mean **6.1273917**; Σ(t−4.5)·dev = −0.4727475 −
  0.3261930 + 0.0287500 + 0.0073485 + 0.0146590 + 0.0405990 − 0.0609255 − 0.0342750 − 0.2471420 −
  0.4895910 = **−1.5395175**; /82.5 → slope **−0.0186608** → **0.98151**. Fitted at t = 9 =
  411 × e^0.024824 = **421.3**.

**Mean of the nine = 8.76354/9 = 0.973727; median = 0.97668; log-sd ≈ 0.0115.** Sorted: 0.95357, 0.95983,
0.96926, 0.97419, **0.97668**, 0.97730, 0.98151, 0.98324, 0.98796 — all nine below 1 for a second round,
and the whole distribution has shifted down from last round (median 0.98512).

**6-week residual sd.** Residuals −0.0580035, +0.0761103, −0.0221069, +0.0283979, −0.0049063, −0.0194945;
Σr² = **0.01085645**; /4 → **s = 0.05210**. Slope SE = 0.05210/4.18330 = **0.012454** → **t = −1.895**.
t₄ = 2.776 → CI [−0.058170, +0.010974] → **weekly-ratio CI [0.9435, 1.0110]** — still straddles 1, but
only barely on the upside. Hence a *mild* published decline and wide bands.

**Noise.** The nine week-to-week log changes (wk 12→21) are −0.011857, −0.104698, +0.006601, −0.024419,
+0.110516, −0.121815, +0.026907, −0.056902, −0.038186; mean **−0.0237614**; Σ(x−m)² = **0.03913335**;
/8 → **innovation sd 0.0699** (was 0.0755). Lag-1 Σd_t·d_{t+1} = −0.0228644 → **r₁ = −0.5843**.

### 5.3 Corroborating indicators

**Isolation occupancy — falling.** Sun–Sat weekly means: w/e 12-05 1148.4; 12-12 1050.9; 12-19 1080.6;
**w/e 12-26 = (946+890+929+909+874+846)/6 = 5394/6 = 899.0** on the six usable days (229 discarded,
§1 note 5); 12-27 reads 900. The lowest weekly mean since early November — directionally **consistent with
a continuing decline**. Not used as a level.

**Recoveries.** Weekly: 12-05 190; 12-12 125; 12-19 128; 12-20…12-27 (8 days) 3963 − 3849 = **114**
(≈100/week). Low and falling for a fourth week.

**Unresolved confirmed pool** (cases − deaths − recoveries): 12-12 **2891**; 12-19 **2945**;
12-25 14001 − 7066 − 3945 = **2990**; 12-27 14107 − 7126 − 3963 = **3018**. Grown for a fifth straight
week. A pool of ~3000 keeps weekly reported deaths supplied even as confirmations fall — the main reason
the death path fades more slowly than the case path (§6.4) and the death lower bound stays well above zero.

**`national_suspected_cases_under_investigation`:** 13393 at 2026-08-04, **146 days stale**. Keeps batch
confirmation theoretically live (07-22 precedent, +369 cases in a day). Priced into the **right tail
only**, never the median.

### 5.4 Central path for cases

**Weekly ratios 0.980 / 0.978 / 0.976 / 0.974.** Geometric mean: ln-sum = −0.020203 − 0.022245 − 0.024293
− 0.026343 = −0.093084, /4 = −0.023271 → **0.97700/week**. Judgement calls:

1. **Steeper than last round (0.9770 vs 0.9850)**: 6-week fit 0.98854 → 0.97668 with t −0.921 → **−1.895**;
   10-week fit 0.98650 → 0.98151; median of nine 0.98512 → 0.97668; a third consecutive negative level
   error; the longest run of declining weeks in the file.
2. **Still mild, no turning point imposed.** 0.97700 is the **median of the nine** (0.97668) to within
   0.03 %, between the mean (0.97373) and the longest-window read (halves, 0.98796). The slope CI still
   contains 1. No floor, end date, re-acceleration or epidemic end.
3. **Mild steepening (0.980 → 0.974)** because the shorter-window reads (3-week 0.95357, 5-week 0.95983,
   fortnight blocks 0.96926) all sit below the longer ones. Step 0.2 pts/week; whole path inside the CI.

**Day-of-week factors (last four Sun–Sat weeks 11-29…12-26; total 1730 cases, 61.786/day):**

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| 11-29→12-05 | 48 | 60 | 58 | 66 | 67 | 51 | 90 |
| 12-06→12-12 | 82 | 48 | 68 | 81 | 68 | 53 | 52 |
| 12-13→12-19 | 68 | 68 | 46 | 53 | 48 | 73 | 71 |
| 12-20→12-26 | 72 | 50 | 69 | 47 | 71 | 55 | 47 |
| **4-wk mean** | 67.50 | 56.50 | 60.25 | 61.75 | 63.50 | 58.00 | 65.00 |
| **factor** | **1.09249** | 0.91446 | 0.97515 | 0.99942 | 1.02775 | 0.93873 | **1.05202** |

(Columns sum to 1730 ✔; factors sum to 7.000 ✔.) A **Mon–Sun** block weighs exactly **1.000**, so the 7
unobserved days of the +1 window need no day-of-week correction. Four weeks is a thin base and the
structure has shifted again (Sunday 1.014 → 1.092, Friday 0.983 → 0.939), so the day-of-week adjustment is
used only in the 9-day route and only at 50 % weight against naive scaling.

**Bridging construction at +1.** The window is **9 days** (Sat 12-26 → Sun 01-03), of which **12-26 (+47)
and 12-27 (+59) = 106 cases are already reconstructed**.

- **Route A (preferred): observed 106 + forecast 12-28…01-03 (7 days, Mon→Sun, weight 1.000).** Window
  centre 12-31 = 8 days (1.1429 wk) after the λ₀ centre 12-23: 419 × 0.980^1.1429 =
  419 × e^(1.1429 × −0.020203) = 419 × e^−0.023090 = 419 × 0.977175 = **409.4**. +106 → **515.4**.
- **Route B: forecast all 9 days.** Day-of-week weight (1.05202 + 1.09249 + 7.00000)/7 = 9.14451/7 =
  1.306359; naive 9/7 = 1.285714; 50/50 → **1.296037**. Centre 12-30 = 1.000 wk after 12-23:
  419 × 0.980 = 410.6 × 1.296037 = **532.2**.

Route B is higher because the reconstructed days ran below their day-of-week expectation. I weight
**0.75 A / 0.25 B** — favouring the observation but not fully, because (i) those figures come from a parse
the pipeline declined to write and (ii) if the sag was a deferral, the catch-up lands on 12-28 onward,
inside the same window, which Route A misses and Route B implicitly carries:
0.75 × 515.4 + 0.25 × 532.2 = 386.6 + 133.1 = **519.7 → 520**.

Medians (weekly rates at centres 12-31, 01-07, 01-14, 01-21, each 7 days apart):
**+1 = 520** (9 d, 57.8/day; weekly-equivalent 520 × 7/9 = 404.4) · **+2 = 400** (409.4 × 0.978 = 400.39) ·
**+3 = 391** (400.39 × 0.976 = 390.78) · **+4 = 381** (390.78 × 0.974 = 380.62).

**Case medians (new): 520 / 400 / 391 / 381**; 30-day total **1692** (56.4/day).
**Cumulative:** 14001 → **14521** → **14921** → **15312** → **15693**.

Cross-check: 56.4/day sits below the last week (58.7), the 14-day (59.9), 21-day (61.4) and 28-day (61.8)
rates — a ~2.3 %/week fade, exactly the intended shape.

### 5.5 Baseline benchmarking (required)

All baselines use the naive 9/7 = 1.285714 at +1 and none uses the reconstructed 12-26/12-27.

| baseline | +1 (9 d) | +2 | +3 | +4 | 30-day total | cum. at 2027-01-24 |
|---|---|---|---|---|---|---|
| **B1a** last Sun–Sat increment held (411) | 528 | 411 | 411 | 411 | 1761 | 15762 |
| **B1b** last Sat–Fri increment held (435) | 559 | 435 | 435 | 435 | 1864 | 15865 |
| **B2** last week-on-week ratio (0.962529) continued from 411 | 509 | 381 | 367 | 353 | 1610 | 15611 |
| **B3** 6-week fit continued (419.1 × 0.97668/wk) | 526 | 400 | 390 | 381 | 1697 | 15698 |
| **B4** 4-week mean held (432.5) | 556 | 433 | 433 | 433 | 1855 | 15856 |
| **this forecast** | **520** | **400** | **391** | **381** | **1692** | **15693** |

Arithmetic: B1a 411 × 1.285714 = 528.4; B1b 435 × 1.285714 = 559.3; B2 411 × 0.962529 = 395.6 (× 1.285714
= 508.6), then 380.8, 366.5, 352.8; B3 419.1 × 0.97668 = 409.3 (× 1.285714 = 526.2), then 399.7, 390.4,
381.3; B4 432.5 × 1.285714 = 556.1.

Why the published path should beat all five:

- **B1a/B1b differ by 5.8 % purely from grid alignment** (411 vs 435 on nearly identical data). A single
  week is a ±0.070-log draw (innovation sd 0.0699). λ₀ = 419 blends two log-linear fits, four trailing
  reads and an AR(1) correction and is immune to that choice; neither B1 has a trend term, while **all
  nine** structural estimates are below 1 with the 6-week t at −1.895. I sit 3.9 % below B1a, 9.2 % below
  B1b.
- **B2** compounds a single −0.038186 innovation (only **−0.55σ**) to 353/week by +4, below every week
  since w/e 2026-09-19, against **r₁ = −0.5843** (a down-week leans the next step up). 4.8 % below my
  total — closer than last round, because the trend really has turned down.
- **B3 is the closest competitor (1697 vs 1692, 0.3 %)**, deliberately: my slope is the median of nine,
  which this round equals the 6-week fit. Where I differ and expect to gain: (i) my +1 uses the two
  reconstructed days (106 of 520 = **20.4 %** of the window) instead of naive 9/7 scaling — worth −1.1 %
  at +1 and removing a whole day-of-week mis-scaling; (ii) B3's level rests on six points containing the
  497 outlier, while λ₀ = 419 is corroborated by the 10-week fit (421.3) and the AR(1) one-step (404.8);
  (iii) B3 holds one slope while I steepen mildly to match the shorter-window reads.
- **B4** has no trend term; its level (432.5) still contains the 497 week; 9.6 % above my total.
- All five are **points**; this forecast is a calibrated distribution with 22 rounds of interval history
  behind the width calibration (§7.2).

---

## 6. Deaths

### 6.1 Level λ_D (weekly rate at centre 12-23)

| read | arithmetic | weekly rate |
|---|---|---|
| last Sun–Sat week (w/e 12-26) | 7100 − 6843 | **257** |
| last Sat–Fri week (w/e 12-25) | 7066 − 6800 | **266** |
| last rolling 7 days (to 12-27) | 7126 − 6879 | **247** |
| trailing 14 d | 502/2 | **251.0** |
| trailing 21 d | 768/3 | **256.0** |
| trailing 28 d | 1044/4 | **261.0** |
| 10-week mean (wk 12–21) | 2539/10 | **253.9** |
| mean of the 9 rolling 7-day windows | 2230/9 | **247.8** |
| 6-week fit at wk 21 | 257 × e^0.010310 | **259.7** |
| 10-week fit at wk 21 | 257 × e^−0.012184 | **253.9** |

Four-read construction = (257 + 251.0 + 256.0 + 253.9)/4 = 1017.9/4 = **254.5**; with the two fits,
(254.5 + 259.7 + 253.9)/3 = 768.1/3 = **256.0**.

**I publish λ_D = 253 deaths/week** (36.1/day) — a **1.2 % upward revision** of last round's 250, which
overshot downward by 1.4 %. It sits just below the four-read figure and the 10-week fit/mean, below the
6-week fit (259.7) and the Sat–Fri read (266), above the rolling-window mean (247.8) and the last rolling
7 days (247). Reasons: (1) last round's reset was right in direction but slightly too far; (2) mean
reversion argues against following the last week up — death r₁ = −0.0127115/0.06978169 = **−0.1821**, last
innovation ln(257/245) = +0.047818 (deviation +0.057342), AR(1) one-step = −0.009524 +
(−0.1821)(0.057342) = **−0.019966** → 257 × 0.98023 = **251.9**; (3) I stop short of the 6-week fit
(259.7), still carrying the 276/266 excursion; (4) the rolling-7 read (247) would argue lower but two of
its days are the sag and the death reconstruction is the weaker one (2/20 misses).

### 6.2 Death growth

ln220 = 5.393628, ln242 = 5.488938, ln245 = 5.501258, ln246 = 5.505332, ln257 = 5.549076,
ln262 = 5.568344, ln266 = 5.583496, ln276 = 5.620401, ln280 = 5.634790.

- **6-week fit** (242, 246, 276, 266, 245, 257), t = 0…5: Σln = 33.248501, mean **5.5414168**; deviations
  −0.052479, −0.036085, +0.078984, +0.042079, −0.040159, +0.007659 (Σ ≈ 0); Σ(t−2.5)·dev = +0.1311975 +
  0.0541275 − 0.0394920 + 0.0210395 − 0.0602385 + 0.0191475 = **+0.1257815**; /17.5 → slope **+0.0071875**
  → **1.00721/week**. Fitted at t = 5 = 257 × e^0.010310 = **259.7**.
- **5-week fit** (246, 276, 266, 245, 257), mean 5.5519126: Σ(t−2)·dev = +0.093162 − 0.068488 + 0 −
  0.050655 − 0.005674 = −0.031655; /10 → **0.99684**.
- **4-week fit** (276, 266, 245, 257), mean 5.5635578: Σ(t−1.5)·dev = −0.0852645 − 0.009969 − 0.031150 −
  0.021723 = −0.1481065; /5 → **0.97081**.
- **3-week fit** (266, 245, 257): (ln257 − ln266)/2 = −0.017210 → **0.98294**.
- **Fortnight blocks:** 502 vs 542; 0.926199, ln = −0.076666, /2 → **0.96239**.
- **Three-week blocks:** 768 vs 764; 1.005236, ln = +0.005222, /3 → **1.00174**.
- **Four-week blocks:** 1044 vs 953; 1.095488, ln = +0.091200, /4 → **1.02306**.
- **Halves of the 10 weeks:** 1290/1249 = 1.032826, ln = +0.032299, /5 → **1.00648**.
- **10-week fit**, t = 0…9: Σln = 55.346521, mean **5.5346521**; Σ(t−4.5)·dev = −0.450621 − 0.117922 +
  0.352560 + 0.050091 + 0.022857 − 0.014660 + 0.128624 + 0.122110 − 0.116879 + 0.064908 = **+0.041068**;
  /82.5 → slope **+0.00049779** → **1.00050**. Fitted at t = 9 = 257 × e^−0.012184 = **253.9**.

**Mean of the nine = 8.95197/9 = 0.994663; median = 1.00050.** The death series is **flat**.

Residual sd (6-week): residuals −0.034510, −0.025304, +0.082578, +0.038485, −0.050940, −0.010310;
Σr² = **0.01283264**; /4 → **s_D = 0.05664**. Slope SE = 0.05664/4.18330 = 0.013540 → **t = +0.531**
(was +0.848). CI [−0.030400, +0.045575] → **ratio CI [0.9701, 1.0466]**, containing 1. Death innovation
sd: Σ(x−m)² = 0.06978169, /8 → **0.0934** (cases 0.0699; ratio **1.34**, down from 1.59); lag-1
Σd_t·d_{t+1} = −0.0127115 → **r₁ = −0.1821**.

> **I use a mildly declining death path, not a flat one.** The nine estimates average 0.99466 (median
> 1.00050), but holding deaths flat at 253/week while cases fade to 381/week by +4 implies a same-window
> ratio of 253/381 = **0.664** — above every observed week (max 0.6253) and above the resolved-outcome
> ratio (0.6426, §6.3). Deaths lag cases by roughly a week, so a case series declining at ~2.3 %/week must
> pull deaths down at close to the same rate with a lag. Published death ratios **0.990 / 0.987 / 0.984 /
> 0.981** (geometric mean **0.98550/week**) — a fade **slower than the case path (0.97700)** because of the
> lag and the growing unresolved pool, but a fade nonetheless.

### 6.3 CFR and the death:case ratio

**Cumulative CFR:** 0.49150 (11-21) · 0.49163 (11-28) · 0.49632 (12-05) · 0.49947 (12-12) · 0.50180
(12-19) · **7100/14048 = 0.50541 (12-26)**; at the anchor 7066/14001 = **0.50468**. Weekly moves +0.00469,
+0.00315, +0.00233, **+0.00361** — the drift re-accelerated. 4-week drift (0.50541 − 0.49163)/4 =
**+0.003445/week**.

**Same-window aggregates ending 12-26:** 7-day 257/411 = **0.6253**; 14-day 502/838 = **0.5990**; 21-day
768/1290 = **0.5953**; 28-day 1044/1730 = **0.6035**. Mean of four = 2.4231/4 = **0.6058**. Last four
weekly ratios 0.627, 0.588, 0.574, **0.625**.

**Lagged (1-week) ratio** (deaths week *t* / cases week *t−1*): 246/445 = 0.553, 276/497 = 0.555,
266/440 = 0.605, 245/452 = 0.542, **257/427 = 0.602**. Last four mean **0.576**.

**This reverses last round's reversal.** Last round the lagged ratio had dropped to 0.542 and I read the
0.627/0.588 pair as a two-week excursion; one week later the contemporaneous ratio is 0.625 and the lagged
0.602. The honest reading is a **noisy ratio around a rising trend**: as cases decline and deaths lag, the
contemporaneous ratio is mechanically pushed up, and the cumulative CFR has risen in each of the last four
weeks. So this round the ratio sits near the top of its observed range rather than at the long-run
aggregate. **Ratio path 0.610 / 0.613 / 0.616 / 0.619** — starting between the 4-read aggregate (0.6058)
and the last week (0.6253), drifting +0.003/week to match the 4-week CFR drift (+0.003445) and the lag
effect. Working band [0.52, 0.66]; the path stays at or below the highest observed weekly ratio.

**Resolved-outcome CFR at 12-27:** 7126/(7126 + 3963) = 7126/11089 = **0.64264**. The unresolved pool of
**3018** owes ≈ 3018 × 0.64264 = **1940 further deaths** at that ratio — the capacity argument that keeps
the lower bound well above zero and makes the upper tail physically available.

### 6.4 Central path for deaths — three routes, then a blend

**Death day-of-week factors (11-29…12-26; total 1044, 37.286/day):** Sun 37.75 (1.01245), Mon 38.25
(1.02586), Tue 34.75 (0.93199), Wed 36.75 (0.98563), Thu 43.00 (1.15327), Fri 34.75 (0.93199), Sat 35.75
(0.95882). Column sums 151, 153, 139, 147, 172, 139, 143 = 1044 ✔. A Mon–Sun block again weighs **1.000**;
the 9-day Sat→Sun weight = (0.95882 + 1.01245 + 7.00000)/7 = 1.281610, blended 50/50 with 9/7 →
**1.283662**. Reconstructed deaths already inside the +1 window: 12-26 **+34**, 12-27 **+26** = **60**.

- **(A) Ratio route.** +1 = 60 + 0.610 × (520 − 106) = 60 + 252.5 = **312.5**; +2 = 0.613 × 400 =
  **245.2**; +3 = 0.616 × 391 = **240.9**; +4 = 0.619 × 381 = **235.8**. Total 1034.4.
- **(B) Direct death extrapolation** from λ_D = 253 with ratios 0.990/0.987/0.984/0.981. +1 Route A =
  60 + 253 × 0.990^1.1429 = 60 + 253 × 0.988580 = 60 + 250.1 = 310.1; +1 Route B = 253 × 0.990 ×
  1.283662 = 250.5 × 1.283662 = 321.5; 0.75/0.25 blend = **313.0**. +2 = 250.1 × 0.987 = **246.9**;
  +3 = 246.9 × 0.984 = **242.9**; +4 = 242.9 × 0.981 = **238.3**. Total 1041.1.
- **(C) Lagged ratio 0.580 on the case series shifted back one window** (0.580 just above the four-read
  lagged mean 0.576). +1 ← the previous 9-day window's cases (12-19…12-27 = 541): 541 × 0.580 = **313.8**;
  +2 ← 409.4 → **237.5**; +3 ← 400.4 → **232.2**; +4 ← 390.8 → **226.7**. Total 1010.2.

The three routes bracket 1010.2–1041.1 (**3.1 % spread**). Blend **1 / 1 / 0.5** (A and B are the
structurally distinct extremes; C shares its case input with A and is the noisier alignment):

- +1 = (312.5 + 313.0 + 156.9)/2.5 = 782.4/2.5 = 312.96 → **313**
- +2 = (245.2 + 246.9 + 118.75)/2.5 = 610.85/2.5 = 244.34 → **244**
- +3 = (240.9 + 242.9 + 116.1)/2.5 = 599.90/2.5 = 239.96 → **240**
- +4 = (235.8 + 238.3 + 113.35)/2.5 = 587.45/2.5 = 234.98 → **235**

**Death medians (new): 313 / 244 / 240 / 235** (30-day total **1032**).
**Cumulative:** 7066 → **7379** → **7623** → **7863** → **8098**.

| horizon | new | per day | cumulative | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 (9 d) | 313 | 34.8 | 7379 | 313/520 = 0.6019 | 7379/14521 = 0.50816 |
| +2 | 244 | 34.9 | 7623 | 244/400 = 0.6100 | 7623/14921 = 0.51089 |
| +3 | 240 | 34.3 | 7863 | 240/391 = 0.6138 | 7863/15312 = 0.51352 |
| +4 | 235 | 33.6 | 8098 | 235/381 = 0.6168 | 8098/15693 = 0.51602 |

Implied ratios 0.602–0.617 sit inside the observed aggregate band (0.5953–0.6253) and at/below the highest
single week. Implied CFR drifts +0.00348, +0.00276, +0.00260, +0.00247 per week from 0.50468 — straddling
the observed 4-week drift (+0.003445) and the latest weekly move (+0.00361), decelerating — and far below
the 0.64264 resolved ceiling. **Floor sanity:** the +1 median needs 34.8 deaths/day against 36.7 (last
week), 35.9 (14 d), 36.6 (21 d), 37.3 (28 d) — 3–7 % below every window, consistent with a mild fade plus
the two low reconstructed days. **Capacity sanity:** the 30-day total (1032) is well under the ~1940
deaths owed by the unresolved pool alone.

### 6.5 Death baselines (required)

| baseline | +1 (9 d) | +2 | +3 | +4 | 30-day total | cum. at 2027-01-24 |
|---|---|---|---|---|---|---|
| **B1a** last Sun–Sat increment held (257) | 330 | 257 | 257 | 257 | 1101 | 8167 |
| **B1b** last Sat–Fri increment held (266) | 342 | 266 | 266 | 266 | 1140 | 8206 |
| **B2** last ratio (1.048980) continued from 257 | 347 | 283 | 297 | 311 | 1238 | 8304 |
| **B3** 6-week fit continued (259.7 × 1.00721/wk) | 336 | 263 | 265 | 267 | 1131 | 8197 |
| **B4** 4-week mean held (261.0) | 336 | 261 | 261 | 261 | 1119 | 8185 |
| **this forecast** | **313** | **244** | **240** | **235** | **1032** | **8098** |

My total sits 6.3 % below B1a, 9.5 % below B1b, 16.6 % below B2, 8.8 % below B3, 7.8 % below B4 — the
widest deliberate gap to the baselines in any round of this file. The justification is a **ratio-ceiling
argument**, not a view about deaths in isolation:

- **B1a/B1b/B4** hold deaths flat while cases decline, implying +4 same-window ratios of 257/381 =
  **0.674**, 266/381 = **0.698**, 261/381 = **0.685** — all above every observed weekly ratio (max 0.6253)
  and above the resolved-outcome ratio (0.6426). Not credible as medians unless the ratio breaks out of
  its entire observed range.
- **B3** compounds a slope with **t = +0.531** (CI containing 1) to 267/week by +4 → 0.699. Same objection.
- **B2** compounds a single +0.047818 innovation (+0.51σ) to 311/week → 311/381 = **0.816**.
  Arithmetically absurd; the baseline I most expect to beat.
- **Where my path could lose:** if deaths genuinely stay flat for a month — which the death series alone
  (mean structural estimate 0.99466) mildly supports — B1a wins and my +4 median is ~9 % low, about hi40
  of the published band. That risk is explicitly priced in the right skew and the large death σ.

---

## 7. Joint distribution, dependence, intervals

### 7.1 One joint distribution; dependence assumed

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus
window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D,
(ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent
window-specific shock. The dominant uncertainties — where the current rate really is (grids disagree by
5.8 %/3.5 %, §4; level-error rms 0.0541/0.1116, §3) and whether the decline continues, flattens or steepens
(nine case estimates span 0.9536–0.9880; 6-week CI [0.9435, 1.0110]) — are common to all four windows by
construction.

**ρ ≈ 0.85 between the log-increments of any two horizons** (unchanged). High but not 1: the
window-specific component is material (innovation sd 0.0699 cases / 0.0934 deaths) and is *negatively*
autocorrelated at lag 1 (r₁ = −0.5843 cases, −0.1821 deaths), which argues against ρ = 1. I did not lower
ρ despite the strong negative case r₁, because r₁ describes the window shock only, not the shared
level/trend factor that dominates the variance decomposition in §7.2.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile
(one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the
median and shrink it, because a sum of imperfectly correlated deviations has smaller spread than the
arithmetic sum. With approximately equal per-window spreads and uniform ρ = 0.85, the shrink factor is
√(h + h(h−1)ρ)/h: h = 1 **1.000000**; h = 2 √3.7/2 = **0.961769**; h = 3 √8.1/3 = **0.948683**;
h = 4 √14.2/4 = **0.942072**. Equal-spread check: case one-sd spreads 59.8, 50.4, 54.0, 58.7 (max/min
1.19); deaths 48.8, 41.7, 45.1, 49.1 (1.18) — close enough to use the uniform factors.

**Worked example (cases, lo90):** per-window `new` deviations −87, −71, −76, −82; running sums −87, −158,
−234, −316; shrunk → −87, −151.96 → −152, −221.99 → −222, −297.69 → −298; applied to the median
cumulatives 14521, 14921, 15312, 15693 → **14434, 14769, 15090, 15395**.
**Worked example (deaths, hi90):** deviations +95, +84, +92, +102; running sums +95, +179, +271, +373;
shrunk → +95, +172.16 → +172, +257.09 → +257, +351.39 → +351; applied to 7379, 7623, 7863, 8098 →
**7474, 7795, 8120, 8449**. Every cumulative cell in the CSV is built this way.

### 7.2 Width calibration

Each `new` increment is median × exp(±φ(|z|) · σ · |z|), σ = σ_L below the median, σ_R above.
Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244,
35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above. **Shoulder-fattening φ** (unchanged): 1.20 at
45/55, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at
10/90, **1.00 at 5/95** — so the 90 % interval is exactly lognormal while the 50 % interval is ~13 % wider.
Effective exponents **w = φ·|z|**:

| central | 10 % | 20 % | 30 % | 40 % | 50 % | 60 % | 70 % | 80 % | 90 % |
|---|---|---|---|---|---|---|---|---|---|
| **w** | 0.150840 | 0.301427 | 0.450801 | 0.603060 | 0.762185 | 0.925760 | 1.108948 | 1.332864 | 1.644900 |

**Case base σ — two derivations.**
*Route 1 (regression prediction sd)*: s√(1 + 1/n + k²/Σ(t−t̄)²), s = 0.05210, n = 6, Σ(t−t̄)² = 17.5,
k = weeks from the 6-week regression centre (t = 2.5 ⇒ 2026-12-05.5) to each window centre (12-30, 01-07,
01-14, 01-21 ⇒ 24.5, 32.5, 39.5, 46.5 days ⇒ k = 3.500, 4.643, 5.643, 6.643). k²/17.5 = 0.700000,
1.231829, 1.819623, 2.521680; +1.166667 → 1.866667, 2.398496, 2.986290, 3.688347; √ → 1.366260, 1.548708,
1.728088, 1.920508; × s → **0.0712 / 0.0807 / 0.0900 / 0.1001**.
*Route 2 (variance decomposition)*: window noise **0.072** (just above the 9-change estimate 0.0699); λ₀
level uncertainty **0.0541** (12-round rms); trend uncertainty **0.020/week** (above the slope SE 0.01245
and the structural log-sd 0.0115, held at 0.020 for model uncertainty) × weeks from the λ₀ centre to each
window centre (1.000, 2.143, 3.143, 4.143) = 0.0200, 0.04286, 0.06286, 0.08286. Base = 0.072² + 0.0541² =
0.00811081 → √0.00851081 = 0.09225; √0.00994779 = 0.09974; √0.01206219 = 0.10983; √0.01497659 = 0.12238.
**+1 is reduced** because 2 of its 9 days are reconstructed (106 of 520 = 20.4 %): scaling the window-noise
sd by √0.796 = 0.892 → 0.0642, so √(0.0642² + 0.0541² + 0.020²) = √0.00745153 = **0.08632**. I carry
**0.0900**, hedged up because those two figures are reconstructions and because the rolling-7 to 12-27
(398) sits 4.9 % below the λ₀-implied rate — the level itself is genuinely ambiguous between ~398 and ~420.

Two-route midpoints **0.0806 / 0.0902 / 0.0999 / 0.1112**. Published **case base σ = 0.115 / 0.126 /
0.138 / 0.154**, i.e. **1.43 / 1.40 / 1.38 / 1.38 ×** the midpoints — a ~2.5 % narrowing of last round.
*For narrower:* 22 rounds, **zero** 90 % breaches against ≈2.3 expected (0.9²² = 0.098); last +1 outturns
at the ≈40th and ≈53rd percentiles; case innovation sd 0.0755 → 0.0699 and death 0.1201 → 0.0934; both
level-error rms fell; **two** of nine +1 days reconstructed (not one); the case reconstruction is 20/20;
the 6-week slope is better determined (t −0.921 → −1.895). *Against:* the +1 interval is 9 days and
contains **New Year's Day**; INSP cells can go unwritten (12-26, 12-27 are the latest instances) and rows
can be missing; the parser has failed every day since 12-06, so the series is carried by one route; and
the two candidate levels (398 vs 419) differ by 5 %.

**Death base σ = 1.36 × cases: 0.156 / 0.171 / 0.188 / 0.209** (was 1.40 ×). Grounds: death/case 6-week
residual sd 0.05664/0.05210 = **1.09**; slope-CI-width ratio 0.075174/0.069144 = **1.09**; innovation sd
0.0934/0.0699 = **1.34** (was 1.59 — the main reason for the cut); level-error rms 0.1116/0.0541 =
**2.06**. 1.36 sits essentially at the innovation read. Cross-check on the deaths' own routes: route 1
(0.05664 × the same √-factors) = 0.0774/0.0877/0.0979/0.1088; route 2 (window noise 0.096 with the same +1
reduction, level 0.112, trend 0.030/week) = 0.1441/0.1609/0.1751/0.1929; midpoints
0.1108/0.1243/0.1365/0.1508 → published is **1.41/1.38/1.38/1.39 ×**, consistent with the 1.38–1.43 on
cases.

**Right skew σ_R/σ_L = 1.06 (+1), 1.12 (+2), 1.10 (+3/+4)**, with σ_L = base × 2/(1+k),
σ_R = base × 2k/(1+k). Named one-sided reasons: *upside* — the 146-day-stale 13,393-case investigation
pool with the 2026-07-22 dump precedent (+369 cases, +236 deaths in a day), INSP republication, and
catch-up for any deferred reporting; there is no mechanism for a comparable *downward* surprise, since
confirmations already made are not subtracted. *Downside at +1* — the +1 horizon date is the Sunday two
days after New Year's Day; if the 01-03 SitRep is skipped, delayed, or printed with the confirmed cells
blank (**exactly what happened on 12-26 and 12-27**), the reported cumulative on 01-03 is low and the
deferred increments land in **+2**. Hence 1.06 at +1, 1.12 at +2, back to 1.10 once the holiday washes out.
Medians are **not** shifted for this (§1 holiday check).

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.111650 | 0.118350 | 0.151456 | 0.160544 |
| +2 | 0.118868 | 0.133132 | 0.161321 | 0.180679 |
| +3 | 0.131429 | 0.144571 | 0.179048 | 0.196952 |
| +4 | 0.146667 | 0.161333 | 0.199048 | 0.218952 |

**Why widths grow with horizon.** (i) Trend direction is genuinely two-sided — case CI [0.9435, 1.0110]
and death CI [0.9701, 1.0466] both straddle 1. (ii) Both tails stay open: upside = the stale investigation
pool, republication, the halves read 0.98796, the death four-week block 1.02306; downside = the 3-week
case fit 0.95357, fortnight blocks 0.96926, the September precedent (596 → 395 in two weeks, −34 %).
(iii) Only the shared level error is common across windows; window noise and trend error accumulate.
(iv) Two ninths of +1 are reconstructed; none of +2…+4 is.

**Worked example (+1 cases, median 520, σ_L = 0.111650, σ_R = 0.118350):**
lo90 = 520 × e^(−1.6449 × 0.111650) = 520 × e^−0.183653 = 520 × 0.832225 = 432.76 → **433**;
lo50 = 520 × e^(−0.762185 × 0.111650) = 520 × e^−0.085098 = 520 × 0.918423 = 477.58 → **478**;
hi50 = 520 × e^(+0.762185 × 0.118350) = 520 × e^0.090205 = 520 × 1.094398 = 569.09 → **569**;
hi90 = 520 × e^(1.6449 × 0.118350) = 520 × e^0.194674 = 520 × 1.214915 = 631.76 → **632**.
**(+1 deaths, median 313):** lo90 = 313 × e^−0.249129 = 313 × 0.779480 = 243.98 → **244**;
hi90 = 313 × e^0.264079 = 313 × 1.302231 = 407.60 → **408**. Every other `new` cell is the same operation
with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 433** over 9 days = 48.1/day (7-day equivalent **337**/week) — below every week in the
  last eleven (lowest 411): the "decline steepened sharply and/or a SitRep is missed over New Year" corner.
- **+1 cases hi90 = 632** = 70.2/day (equivalent **492**/week) — above every week since w/e 2026-11-28
  (497): the batch-confirmation / republication corner.
- **+4 cases lo90 = 299/week**, −28.6 % on λ₀ = 419: a sustained ≈0.920/week decline for four weeks —
  milder than the observed September descent (596 → 395 in two weeks), therefore reachable.
  **+4 cases hi90 = 497/week**, +18.6 % on λ₀ — equal to the w/e 11-28 week: the band contains "the
  plateau resumes".
- **+1 deaths lo90 = 244** = 27.1/day (equivalent **190**/week) — below every week since w/e 2026-09-26; a
  real floor, kept above zero by the ~1940 deaths owed by the unresolved pool. **+1 deaths hi90 = 408** =
  45.3/day (equivalent **317**/week) — above every one of the last eleven weeks (max 280); the band
  comfortably contains "deaths stay flat at 257–266", the main way the median is wrong on the high side.
- **+4 deaths hi90 = 337/week**, +33 % on λ_D = 253, still below the outbreak's highest week (365);
  **lo90 = 169/week**, below every week since early September — the band contains a ratio reversion to
  ~0.45.
- **CFR coherence at +4:** hi90 8449/16099 = 0.5248; median 8098/15693 = 0.5160; lo90 7860/15395 = 0.5106
  — all far below the 0.64264 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is
  8449 − 7066 = **1383** against ~1940 owed by the unresolved pool alone — feasible, not impossible.

### 7.4 Published widths (audit)

- cases new — 90 %: 199, 169, 181, 198 · 50 %: 91, 78, 83, 90
- cases cumulative — 90 %: 199, 354, 521, 704 · 50 %: 91, 162, 239, 322
- deaths new — 90 %: 164, 141, 153, 168 · 50 %: 75, 64, 70, 76
- deaths cumulative — 90 %: 164, 293, 434, 589 · 50 %: 75, 134, 198, 269

`new` 90 % widths as a fraction of the median increase strictly: cases 0.383 → 0.423 → 0.463 → 0.520;
deaths 0.524 → 0.578 → 0.638 → 0.715. (The +1 relative width is not directly comparable with +2 because +1
covers 9 days, but the ordering holds either way.) Cumulative widths increase strictly with horizon and are
**below** the arithmetic sum of the four `new` widths, as the ρ = 0.85 shrink requires
(cases 704 < 199 + 169 + 181 + 198 = 747; deaths 589 < 164 + 141 + 153 + 168 = 626). Versus last round at
+1, relative to the median: cases 0.393 → 0.383 (−2.5 %), deaths 0.551 → 0.524 (−4.9 %); at +4: cases
0.528 → 0.520, deaths 0.753 → 0.715.

---

## 8. Key assumptions, judgement calls, limitations

1. **The anchor is 2026-12-25 (14001 / 7066)**, not 12-27, because 12-26 and 12-27 have cases and deaths
   blank. The 12-26 (+47/+34) and 12-27 (+59/+26) increments are **supplementary evidence** only,
   reconstructed from `insp_gap_fallbacks` parser values and validated on 20/20 days (cases) and 18/20
   (deaths) over 12-06…12-25; the identical reconstruction for 12-19 last round was confirmed exactly.
   **If that reading is wrong**, the +1 medians are ~1–2 % off and week 21 in §4 changes. This is the
   largest data-interpretation call here, and the reason the +1 σ was hedged up from 0.0863 to 0.0900.
2. **λ₀ = 419 is a judgement call** — essentially the mean of the two log-linear fits, below the
   three-construction figure (423.4) and the four-read figure (429.8), above the last Sun–Sat week (411)
   and the rolling-7 to 12-27 (398), well below the Sat–Fri anchor week (435). If 398 is the truth, the +1
   median is ~4 % high (about lo40 of the band); if 429.8 is, it is ~2.5 % low.
3. **Central case path = a mild decline, 0.980/0.978/0.976/0.974** (gmean 0.97700). Rests on ten weekly
   totals 509, 503, 453, 456, 445, 497, 440, 452, 427, 411; nine structural estimates **all below 1**,
   median 0.97668; 6-week fit 0.97668 (t = −1.895, CI [0.9435, 1.0110]); 10-week fit 0.98151; halves
   0.98796; three consecutive negative +1 level errors.
4. **The +1 bridging construction** (reconstructed 106 + a 7-day Mon–Sun forecast at weight 1.000, blended
   0.75/0.25 with a full 9-day forecast at factor 1.296037) is worth −1.1 % on the +1 median versus a naive
   9/7 on λ₀. The day-of-week table shifted a lot in four weeks (Sunday 1.014 → 1.092, Friday 0.983 →
   0.939), so it is used only at 50 % weight against naive scaling and only in Route B.
5. **λ_D lifted to 253 and the death path made to fade (0.990 → 0.981), with the ratio path raised to
   0.610 → 0.619.** Rests on: the contemporaneous ratio rising 0.574 → **0.6253**; the lagged ratio
   0.542 → **0.602**; the cumulative CFR rising in each of the last four weeks (4-week drift +0.003445);
   and the ceiling that a flat death path pushes the ratio to 0.66–0.70, above everything observed and
   above the 0.64264 resolved ratio. **If deaths simply stay flat at ~257/week, the +4 median is ~9 % low**
   (≈ hi40 of the band); **if deaths follow cases down with no lag cushion, it is ~4 % high.** This is the
   most consequential judgement here and the reason the death path departs furthest from every baseline.
6. **ρ = 0.85 across horizons** is an assumption, not an estimate; it is the only dependence input and it
   sets the cumulative widths. A lower ρ would narrow the far-horizon cumulative bands.
7. **No turning point is imposed in either direction.** I do not assert the decline accelerates into an
   endgame, and I do not extrapolate the death series' own flat-to-rising fits (up to 1.0231/week). Both
   one-sided reads are explicitly *not* followed. No floor and no end date on either metric.
8. **Reporting-artifact watch.** No backlog dump and no testing-scale-up step in the eleven-week window;
   no republication since 2026-10-05. There is a mild **right-edge sag** (12-26, 12-27 at ~10 %/~18 % below
   day-of-week expectation), handled through λ₀ selection and width rather than a truncation correction,
   because both SitReps were published and nothing is missing. Live artifacts: (a) the parser failure every
   day since 12-06, so the cumulative series is carried by one route; (b) the New Year period spanning +1
   and the start of +2. The holiday check found **no level effect on Christmas Day itself**, so **no median
   was shifted**; the risk is carried by the horizon-varying skew.
9. **Data too thin for a defensible forecast, so not attempted:** suspected cases and suspected deaths
   (stale since 2026-08-04 and 2026-07-11); `national_suspected_cases_under_investigation` (146 days stale,
   used only to keep the right tail open); any sub-national or health-zone breakdown (absent); any
   intervention effect (no vaccination, therapeutic or response-capacity data anywhere in the repository;
   the mobility mirror is static or pre-outbreak); Uganda / spillover (frozen at 20 cases / 2 deaths, file
   ends 2026-07-28). Isolation occupancy is used **directionally only** and its 12-26 reading (229) is
   discarded as an artifact.
10. **Scope.** This forecasts reported *confirmed counts* only. It is not a statement about true incidence,
    under-ascertainment, curve-shape change, or cross-border spread.

## 9. Self-check

- Header matches the required string exactly; **16 rows** (2 metrics × 2 types × 4 horizons);
  `country` = DRC throughout; `metric` ∈ {cases, deaths}; `type` ∈ {new, cumulative};
  `horizon` ∈ {+1,+2,+3,+4}; `horizon_date` ∈ {2027-01-03, 2027-01-10, 2027-01-17, 2027-01-24};
  `days_from_anchor` ∈ {9, 16, 23, 30}.
- Ordering lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90 verified for all 16 rows; all values are
  non-negative integers.
- `new` at +1 covers 2026-12-26 … 2027-01-03 (**9 days**); +2…+4 each cover the 7 days ending 2027-01-10,
  2027-01-17 and 2027-01-24.
- `+1` cumulative = anchor + `+1` new at **every** quantile: checked cell by cell, e.g. cases
  14001 + 433 = 14434, 14001 + 520 = 14521, 14001 + 632 = 14633; deaths 7066 + 244 = 7310,
  7066 + 313 = 7379, 7066 + 408 = 7474.
- Cumulative quantiles are ≥ the anchors (14001 / 7066) and non-decreasing across horizons at every
  quantile level (cases lo90 14434 → 14769 → 15090 → 15395; cases hi90 14633 → 15123 → 15611 → 16099;
  deaths lo90 7310 → 7502 → 7686 → 7860; deaths hi90 7474 → 7795 → 8120 → 8449).
- Every CSV value traces to §5.4 (case medians), §6.4 (death medians), §7.2 (exponents and sds) and §7.1
  (cumulative shrinkage), with worked examples for the extremes of each metric.
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv` (counts),
  `data/processed/DRC_numerical_data_daily_metadata.json` (12-26/12-27 increments; anchor confirmation),
  `data/processed/outdated_INSP_reports.csv`, `data/processed/uganda/*` or
  `data/processed/README_bdbv2026_mobility_data.md` (provenance and staleness). No external or remembered
  figure is used.
