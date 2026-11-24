# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-11-24 (Tuesday; pipeline runtime contract)
**Information cutoff:** 2026-11-24T06:00Z
**Output CSV:** `forecasts/numbers/2026-11-24.csv` (16 rows, DRC only, 19-quantile schema; first run for this date, so no `_v2` suffix)
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-11-17.csv` + `reasoning/2026-11-17_numbers-forecast.md` — scored in §3, used as a prior, not copied.

**Headline: the series extended six days to 2026-11-20 (Friday) and the picture is "flat cases with a soft last three days, and a death series that has become remarkably regular."** The anchor is now a **Friday**, so all weekly statistics are re-cut on a **Sat–Fri** grid ending exactly at the anchor. The last three Sat–Fri weeks are cases **464 → 438 → 446** and deaths **244 → 230 → 243**. Deaths are now within 33.8–34.7/day on *every* window from 7 to 28 days — the tightest the death series has ever been. Cases are flat at the weekly level (+1.8% w/w) but the last three daily readings (11-18/19/20 = 67/43/39) are soft after a +109 spike on 11-17, which pulls the level call down about 1%. **The corrections this round: alignment Sun–Sat → Sat–Fri (forced by the Friday anchor), λ₀ 65.0 → 63.5 cases/day, λ_D 34.4 → 34.3 deaths/day, the case ratio path 0.995/0.99/0.985/0.98 → 0.990/0.985/0.980/0.975 (deaths keep 0.995/0.99/0.985/0.98), the `+1` window is now 9 days and is costed at 8.91 (cases) / 8.84 (deaths) day-equivalents, the death:case ratio 0.520–0.529 → 0.535–0.550, case base σ trimmed a further ~3%, death σ scaling 1.14 × cases → 1.17 ×, and the right-skew ratio σ_R/σ_L 1.16 → 1.18** because `national_suspected_cases_in_isolation` rose another ~61% week-on-week to the two highest readings of the outbreak. **No turning point is imposed in either direction.**

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-11-20**; also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor confirmation (curated GitHub CSVs `latest_date: 2026-11-20`, cases **11762**, deaths **5775**, recovered **3240**, isolation **2036**; `insp_fallback` for SitRep **N°190** of 2026-11-20); recorded curated-vs-parser conflicts |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest **2026-10-05**. **Unchanged for a seventh round** — no new republication. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Re-checked this run (inventory table). Contains **no case or death counts and no intervention data**; every layer is static or ends 2026-06-08 or earlier. No mobility figure enters the forecast |
| `data/processed/uganda/` | Listed (3 files), not used. DRC is the forecast target; other countries enter only through the separate spillover forecast |
| `forecasts/numbers/2026-11-17.csv`, `reasoning/2026-11-17_numbers-forecast.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository**: no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. INSP (the DRC national public-health institute) is the sole authority, so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV, and **the metadata agrees with the series at the anchor** (no disagreement to note).

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Only population-level surveillance counts, dates and provenance fields were used. Nothing laboratory-, clinical- or protocol-related was retrieved, restated or reconstructed; where a source could have contained such material (the mobility README, the SitRep provenance records) I used only the high-level count/date/provenance facts.

### 1.1 Data-quality notes taken from the files themselves

1. **The anchor row (2026-11-20, Friday) is corroborated by both routes.** The metadata records the curated GitHub CSVs with `latest_date: 2026-11-20` for cases (**11762**), deaths (**5775**), recovered (**3240**) and isolation (**2036**), and an `insp_fallback` entry for 2026-11-20 (SitRep **N°190**, `pdf_url` …`SitRep_N190_20-11-2026_corrige_VF-1.pdf`) with `grid_indicators_found` covering those same four indicators and `values: {}` — the fallback fired only for the three suspected-case columns, none of which enters this forecast. The anchor file name carries `corrige_VF`, i.e. the 11-20 report is already a *corrected final* version, which argues against a further downward revision of the last reading.
2. **The reporting lag lengthened from 3 to 4 days.** Last round the cutoff was 11-17 and the series ran to 11-14; this round the cutoff is 11-24 and the series runs to 11-20. The consequence is a **9-day `+1` bridging window** (11-21 … 11-29) instead of 8, and one more day of forecast horizon at every level. This is priced into both the day-of-week weighting (§4.1) and the width (§7.2).
3. **No new curated-vs-parser conflicts since last round.** The newest `github_parser_conflicts` entry is still 2026-11-06 (cases github 10878 vs parser 10879, recovered 2919 vs 2935; `github_retained` in both). A one-case discrepancy is immaterial.
4. **2026-11-02 (Monday) still has no row at all**, and nothing has been back-filled. Every weekly figure below is a difference of two *observed* cumulative endpoints, so the gap biases nothing; it only forces Mon and Tue to be kept as a pair in the one week that contains it (§4.1).
5. **Earlier gaps unchanged:** 10-07 and 10-08 blank for cases and deaths; 2026-10-03 has a row, 2026-11-02 does not; the 08-05 row (cases "1", deaths "850") remains a mis-parsed grid and is excluded from every rate window. **No value is interpolated across any of them.**
6. **2026-11-14 … 2026-11-20 is a gap-free seven-day run**, as is 11-07 … 11-13. So the day-of-week decomposition in §4.1 is clean for the two newest weeks.
7. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single case reading in the last 14 days is **+109 (11-17)** and the smallest **+39 (11-20)**; +109 is the highest daily case figure since 10-18 (+97) but is nowhere near dump scale.
8. **`national_suspected_cases_in_isolation` shows duplicate consecutive readings** — **1681** on both 11-14 and 11-15, **1743** on both 11-16 and 11-17 — which looks like carry-forward in that column. It does not touch the confirmed counts. The fresh readings 11-18 **1722**, 11-19 **2079**, 11-20 **2036** are the two highest of the outbreak plus one. I use this column only as a directional corroborator and a width argument, never as a level input (§5.3).

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification (independent, by day-of-year).** 2026 is not a leap year. Cumulative day-of-year at month start: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Nov d → doy 304 + d; Dec d → doy 334 + d. The fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-11-20 → doy 324; 324 − 209 = 115; 115 mod 7 = 3 → Tue + 3 = **Friday** (anchor) ✔
- 2026-11-21 → doy 325; 116 mod 7 = 4 → **Saturday** ✔
- 2026-11-24 → doy 328; 119 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract)
- 2026-11-29 → doy 333; 124 mod 7 = 5 → **Sunday** ✔
- 2026-12-06 → doy 340; 131 mod 7 = 5 → **Sunday** ✔
- 2026-12-13 → doy 347; 138 mod 7 = 5 → **Sunday** ✔
- 2026-12-20 → doy 354; 145 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-29, 12-06, 12-13, 12-20** ✔ (matching the contract, verified independently). Last round's +1 target 2026-11-22 is now before forecast_date; it is scored in §3 (6 of its 8 days are now observed — the file ends 11-20).

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-11-20** (Fri) | **11762** | **5775** | `DRC_numerical_data_daily.csv` last row; corroborated by `DRC_numerical_data_daily_metadata.json` → curated GitHub CSVs `latest_date 2026-11-20`, `latest_value` 11762 (cases) / 5775 (deaths), and the `insp_fallback` record for SitRep N°190 of the same date |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both.

**`days_from_anchor`** (doy subtraction from 324): 333 − 324 = **9**; 340 − 324 = **16**; 347 − 324 = **23**; 354 − 324 = **30**.

So the **+1 bridging interval is 9 days** (2026-11-21 … 2026-11-29 inclusive) and +2/+3/+4 are clean 7-day Mon–Sun weeks (11-30…12-06, 12-07…12-13, 12-14…12-20). The +1 window contains **two Saturdays (11-21, 11-28) and two Sundays (11-22, 11-29)** plus one each of Mon–Fri; §4.1 prices that.

**Alignment change, named.** Because the anchor moved from a Saturday to a Friday, every weekly statistic below is re-cut on a **Sat–Fri** grid so that the newest complete week ends *exactly* at the anchor. This is not a methodological preference; it is the only alignment under which the anchor week is a whole, day-of-week-balanced week and all multi-week rates are gap-immune endpoint differences. It does mean the weekly totals are **not** directly comparable to last round's Sun–Sat totals, and §3 scores the prior round on the quantity it actually predicted (the 8-day window), not on a re-cut week.

---

## 3. Scoring the 2026-11-17 forecast — cases ≈43rd–46th percentile, deaths ≈49th–53rd

The prior +1 horizon was **2026-11-22**, over the 8-day window 11-15 … 11-22. **The series ends 11-20, so that window is 6/8 observed**, and the two missing days are a Saturday and a Sunday. I score it two ways and report both.

- **Observed, 11-15 … 11-20 (6 days):** cases 11762 − 11376 = **386**; deaths 5775 − 5568 = **207**.
- **(a) Pro-rated to 8 days** (× 8/6 = 1.333333): cases 386 × 1.333333 = **514.7**; deaths 207 × 1.333333 = **276.0**.
- **(b) Day-of-week completed.** Using this round's factors (§4.1) and the current daily rate: cases, Sat 11-21 ≈ 63.5 × 0.891 = 56.6 and Sun 11-22 ≈ 63.5 × 1.020 = 64.8 → 386 + 121.4 = **507.4 ≈ 509** (rounding the rate to the anchor-week mean 63.71 gives 509). Deaths, Sat ≈ 34.3 × 0.966 = 33.1 and Sun ≈ 34.3 × 0.876 = 30.0 → 207 + 63.1 = **270.1 ≈ 271**.

| Prior +1 target (2026-11-22) | lo90 | lo20 | lo10 | median | hi10 | hi90 | est. observed | percentile |
|---|---|---|---|---|---|---|---|---|
| DRC cases new (8 d) | 408 | 501 | 513 | **525** | 539 | 703 | 509 (b) / 514.7 (a) | ≈ **43rd** / ≈ **46th** |
| DRC deaths new (8 d) | 204 | 258 | 265 | **272** | 280 | 379 | 271 (b) / 276 (a) | ≈ **49th** / ≈ **53rd** |

Percentile arithmetic (prior ladder: lo90 = 5th, lo80 = 10th, … lo20 = 40th, lo10 = 45th, median = 50th, hi10 = 55th …).
Cases (b): 509 lies between lo20 501 (40th) and lo10 513 (45th); (509 − 501)/12 = 0.667 → 40 + 3.3 = **43.3rd**.
Cases (a): 514.7 lies between lo10 513 (45th) and median 525 (50th); (514.7 − 513)/12 = 0.142 → 45 + 0.7 = **45.7th**.
Deaths (b): 271 lies between lo10 265 (45th) and median 272 (50th); (271 − 265)/7 = 0.857 → 45 + 4.3 = **49.3rd**.
Deaths (a): 276 lies between median 272 (50th) and hi10 280 (55th); (276 − 272)/8 = 0.500 → 50 + 2.5 = **52.5th**.

Both metrics inside the 90% band — **sixteen rounds running** — and, for the second round running, **both inside the central 50% band**. Deaths were the best-calibrated single call of the series (≈50th percentile).

**Diagnosis (level log errors, measured on the day-of-week-balanced Sat–Fri week that ends at the new anchor).**

1. **Cases: a small over-call.** λ₀ was 65.0/day with a +1 ratio of 0.990 → predicted 64.675/day. Observed over the balanced week 11-14 … 11-20: 446/7 = **63.71/day**. Log error ln(63.71/64.675) = ln(0.985079) = **−0.01503**. Case level log errors now run +0.062, +0.099, +0.003, +0.041, −0.100, +0.005, **−0.015**; rms = √(0.025585/7) = **0.0605** (was 0.0650).
2. **Deaths: the λ_D nudge was vindicated.** λ_D was 34.4/day × 0.995 = 34.228 → observed 243/7 = **34.71/day**. Log error ln(34.71/34.228) = ln(1.014082) = **+0.01398**. Death level log errors now run +0.219, −0.002, −0.174, +0.078, **+0.014**; rms = √(0.084521/5) = **0.1300** (was 0.1452). The decision last round to nudge λ_D up 1.8% off the mechanical construction — explicitly because the previous round had treated a trough as a level — was the right call and is *not* repeated this round, because the death windows now agree with each other (§6.1).
3. **The `+1` day-of-week weighting was close.** The prior window was priced at 8.12 (cases) / 7.95 (deaths) day-equivalents. The one Sunday that has since been observed, 11-15, came in at 56 cases and 25 deaths against week means of 63.71 and 34.71 → ratios **0.879** and **0.720**, i.e. *still* below the 1.12 / 0.95 used. Direction of error: the Sunday factors have kept falling and I was still slightly high on both. This round's factors (1.02 cases / 0.88 deaths) continue the cut, and the extra Saturday is priced at 0.89 / 0.97.
4. **Width.** Case percentile history over fifteen scored rounds: ~87, ~20, ~12, ~84, ~61, ~6, ~11, ~82, ~65, ~68, ~55, ~61, ~23, ~47, **~45**. Mean = 727/15 = **48.5** — unbiased. **Eight of fifteen outside the central 50% band** (expected 7.5) — in line, so the body is right. **Zero of sixteen outside the 90% band** (expected 1.6; P = 0.9¹⁶ = 0.185) — still weak but now persistent evidence the far tails are generous. Net: trim the case base σ a further ~3% and keep spending the trim on the right tail rather than symmetrically, because the isolation series has produced another, larger upside signal (§5.3).

**What I changed as a result.**

1. **Weekly alignment Sun–Sat → Sat–Fri** (forced by the Friday anchor; §2).
2. **λ₀ 65.0 → 63.5 cases/day** (§5.1) — the mechanical construction gives 64.12; I nudge **down** ~1% on the softness of the last three days.
3. **λ_D 34.4 → 34.3 deaths/day** (§6.1) — essentially unchanged, and this time taken straight off the construction with no nudge, because the 7/14/21/28-day death rates now span only 33.79–34.71/day.
4. **Case ratio path 0.995/0.99/0.985/0.98 → 0.990/0.985/0.980/0.975** (geometric mean 0.9875 → **0.9825**/week): the case structural estimates moved down (mean 0.9794 → 0.9666) and the 6-week fit flipped from 1.0023 to 0.9751.
5. **Death ratio path kept at 0.995/0.99/0.985/0.98.** For the first time the two metrics get *different* paths, because their structural evidence has genuinely diverged (deaths structural mean **0.9908** vs cases 0.9666) and because deaths lag cases, so a case decline that is just starting should reach deaths later (§6.2).
6. **`+1` day-equivalents 8.12/7.95 (8-day window) → 8.91/8.84 (9-day window)** (§4.1).
7. **Death:case ratio path 0.520–0.529 → 0.535–0.550**, tracking the four same-window aggregates (0.5154–0.5448, mean 0.5318) and the continuing rise of the cumulative CFR.
8. **Lagged death:case ratio 0.510 → 0.515.**
9. **Case base σ trimmed ~3%** (0.165/0.180/0.197/0.218 → **0.160/0.175/0.191/0.210**): sixteen rounds with no 90% breach, the realised level error was −0.015, and the level-uncertainty term falls from 0.070 to 0.065.
10. **Death σ scaling 1.14 × cases → 1.17 ×**, matching the measured death/case innovation-sd ratio on the new alignment (0.1669/0.1425 = 1.171).
11. **Right-skew ratio σ_R/σ_L 1.16 → 1.18**, because isolation occupancy rose another ~61% week-on-week to 2079/2036 (§5.3).
12. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics are gap-immune cumulative differences; the φ shoulder factor and the between-horizon shrink (ρ ≈ 0.85) are unchanged; the three-method death blend (1/1/0.5) is unchanged; **no turning point is imposed beyond what the data show.**

---

## 4. The data window used

**Daily flow, 11-14 → 11-20** (gap-free; curated and parser agree at the anchor):

| date | wkday | cases | Δ | deaths | Δ | isolation |
|---|---|---|---|---|---|---|
| 11-14 | Sat | 11376 | — | 5568 | — | 1681 |
| 11-15 | Sun | 11432 | +56 | 5593 | +25 | 1681 |
| 11-16 | Mon | 11504 | +72 | 5630 | +37 | 1743 |
| 11-17 | Tue | 11613 | +109 | 5678 | +48 | 1743 |
| 11-18 | Wed | 11680 | +67 | 5715 | +37 | 1722 |
| 11-19 | Thu | 11723 | +43 | 5752 | +37 | 2079 |
| **11-20** | **Fri** | **11762** | **+39** | **5775** | **+23** | **2036** |

Increment check: cases 56+72+109+67+43+39 = **386** = 11762 − 11376 ✔; deaths 25+37+48+37+37+23 = **207** = 5775 − 5568 ✔.

**Complete Sat–Fri weekly totals** (exact cumulative differences at Friday endpoints; Friday values 08-28 5945/2862, 09-04 6522/3134, 09-11 7113/3437, 09-18 7614/3676, 09-25 7989/3852, 10-02 8442/4080, 10-09 8914/4315, 10-16 9415/4536, 10-23 9876/4803, 10-30 10414/5058, 11-06 10878/5302, 11-13 11316/5532, **11-20 11762/5775**):

| week (Sat–Fri) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-29 → 09-04 | 577 | — | 272 | — | 0.471 |
| 09-05 → 09-11 | 591 | 1.0243 | 303 | 1.1140 | 0.513 |
| 09-12 → 09-18 | 501 | 0.8477 | 239 | 0.7888 | 0.477 |
| 09-19 → 09-25 | 375 | 0.7485 | 176 | 0.7364 | 0.469 |
| 09-26 → 10-02 | 453 | 1.2080 | 228 | 1.2955 | 0.503 |
| 10-03 → 10-09 | 472 | 1.0419 | 235 | 1.0307 | 0.498 |
| 10-10 → 10-16 | 501 | 1.0614 | 221 | 0.9404 | 0.441 |
| 10-17 → 10-23 | 461 | 0.9202 | 267 | 1.2081 | 0.579 |
| 10-24 → 10-30 | 538 | 1.1670 | 255 | 0.9551 | 0.474 |
| 10-31 → 11-06 | 464 | 0.8625 | 244 | 0.9569 | 0.526 |
| 11-07 → 11-13 | 438 | 0.9440 | 230 | 0.9426 | 0.525 |
| **11-14 → 11-20** | **446** | **1.0183** | **243** | **1.0565** | **0.545** |

Over eleven week-steps the net case move is 577 → 446: ln(446/577) = ln(0.772964) = −0.257523; /11 = −0.0234112 → e^ = **0.9769/week**. For deaths, 272 → 243: ln(0.893382) = −0.112741; /11 = −0.0102492 → e^ = **0.9898/week**. (10-step readings from week 2: cases (446/591)^(1/10): ln(0.754653) = −0.281497, /10 → **0.9722**; deaths (243/303)^(1/10): ln(0.801980) = −0.220672, /10 → **0.9782**. 7-step readings from the 09-26 week: cases ln(446/453) = −0.015574, /7 → **0.9978**; deaths ln(243/228) = +0.063704, /7 → **1.0091**.)

**Trailing-7-day totals**, V(d) − V(d−7), all seven endpoints present:

| ending | 11-14 | 11-15 | 11-16 | 11-17 | 11-18 | 11-19 | 11-20 |
|---|---|---|---|---|---|---|---|
| cases | 456 | 442 | 462 | 499 | 483 | 469 | **446** |
| deaths | 245 | 239 | 243 | 245 | 244 | 247 | **243** |

(e.g. 11-17: 11613 − 11114 = 499 and 5678 − 5433 = 245; 11-20: 11762 − 11316 = 446 and 5775 − 5532 = 243.) **In-week trailing-7 means: cases (456+442+462+499+483+469+446)/7 = 3257/7 = 465.3; deaths (245+239+243+245+244+247+243)/7 = 1706/7 = 243.7.** The case trace rose to 499 (the window containing the +109 Tuesday) and has fallen back to 446; the death trace is essentially a straight line at 239–247.

### 4.1 Day-of-week structure

Four Sat–Fri weeks 2026-10-24 … 2026-11-20. Weeks A, C and D are gap-free; week B contains the 11-02 gap, so Mon and Tue are kept as a pair.

**Cases**, daily increments by weekday:

| weekday | wkA (10-24) | wkB (10-31) | wkC (11-07) | wkD (11-14) |
|---|---|---|---|---|
| Sat | 88 | 53 | 42 | **60** |
| Sun | 96 | 65 | 70 | **56** |
| Mon | 81 | *(136 Mon+Tue)* | 52 | **72** |
| Tue | 52 | — | 72 | **109** |
| Wed | 81 | 73 | 83 | **67** |
| Thu | 77 | 62 | 57 | **43** |
| Fri | 63 | 75 | 62 | **39** |
| **total** | **538** | **464** | **438** | **446** |

Totals check: wkD 60+56+72+109+67+43+39 = 446 ✔; wkA 88+96+81+52+81+77+63 = 538 ✔; wkB 53+65+136+73+62+75 = 464 ✔; wkC 42+70+52+72+83+57+62 = 438 ✔.

Week means: A 76.857, B 66.286, C 62.571, D 63.714.

**Saturday-to-week-mean ratios:** 88/76.857 = 1.145; 53/66.286 = 0.800; 42/62.571 = 0.671; **60/63.714 = 0.942**. Recency-weighted (0.35 each on C and D, 0.15 each on A and B): 0.35 × 0.942 + 0.35 × 0.671 + 0.15 × 0.800 + 0.15 × 1.145 = 0.32970 + 0.23485 + 0.12000 + 0.17175 = **0.856**. The six Saturdays 10-10 … 11-14 average (0.894 + 0.607 + 1.145 + 0.800 + 0.671 + 0.942)/6 = **0.843**; the eight back to 09-26 average **0.972**. I publish **0.90**, between the recent cluster and the longer mean, because six observations are thin.

**Sunday-to-week-mean ratios:** 96/76.857 = 1.249; 65/66.286 = 0.981; 70/62.571 = 1.119; **56/63.714 = 0.879**. Same weights: 0.35 × 0.879 + 0.35 × 1.119 + 0.15 × 0.981 + 0.15 × 1.249 = 0.30765 + 0.39165 + 0.14715 + 0.18735 = **1.034**. The last four average 1.057, the last two 0.999, the six back to 10-11 average 1.155. I publish **1.03** — a third consecutive cut (1.33 → 1.12 → 1.03) tracking a Sunday peak that has essentially disappeared.

The remaining weekday factors, same construction (week B's merged Mon+Tue excluded): Mon (1.054, 0.831, 1.130) → **1.01**; Tue (0.677, 1.151, 1.711) → **1.15** (shrunk toward 1 because the three readings disagree wildly and 1.711 is the single +109 day); Wed (1.054, 1.101, 1.326, 1.052) → **1.10**; Thu (1.002, 0.935, 0.911, 0.675) → **0.93**; Fri (0.820, 1.131, 0.991, 0.612) → **0.95**. Raw sum 0.90 + 1.03 + 1.01 + 1.15 + 1.10 + 0.93 + 0.95 = 7.07; normalised ×7/7.07: **Sat 0.891, Sun 1.020, Mon 1.000, Tue 1.139, Wed 1.089, Thu 0.921, Fri 0.940** (sum 7.000).

**Consequence for the `+1` window.** 2026-11-21 … 2026-11-29 contains **two Saturdays and two Sundays** and one each of Mon–Fri. Expected size = 7 + (extra Sat 0.891) + (extra Sun 1.020) = **8.91 day-equivalents**, i.e. **1.0% below** the naive 9/7 = 1.2857 scaling. This is the first round in which the day-of-week correction is *downward* on cases; it is downward because the weekend peak has inverted into a weekend trough.

**Deaths**, same decomposition:

| weekday | wkA | wkB | wkC | wkD |
|---|---|---|---|---|
| Sat | 38 | 45 | 21 | **36** |
| Sun | 46 | 23 | 31 | **25** |
| Mon | 41 | *(72 Mon+Tue)* | 33 | **37** |
| Tue | 32 | — | 46 | **48** |
| Wed | 32 | 32 | 38 | **37** |
| Thu | 34 | 37 | 34 | **37** |
| Fri | 32 | 35 | 27 | **23** |
| **total** | **255** | **244** | **230** | **243** |

Checks: 38+46+41+32+32+34+32 = 255 ✔; 45+23+72+32+37+35 = 244 ✔; 21+31+33+46+38+34+27 = 230 ✔; 36+25+37+48+37+37+23 = 243 ✔.
Week means: A 36.43, B 34.857, C 32.857, D 34.714.
Saturday ratios: 1.043, 1.291, 0.639, **1.037** → weighted 0.35 × 1.037 + 0.35 × 0.639 + 0.15 × 1.291 + 0.15 × 1.043 = **0.937**; unweighted mean 1.003. Use **0.97**.
Sunday ratios: 1.263, 0.660, 0.943, **0.720** → weighted 0.35 × 0.720 + 0.35 × 0.943 + 0.15 × 0.660 + 0.15 × 1.263 = **0.871**; unweighted mean 0.897. Use **0.88**.
Others: Mon (1.125, 1.004, 1.066) → 1.065; Tue (0.878, 1.400, 1.383) → 1.220; Wed (0.878, 0.918, 1.157, 1.066) → 0.980; Thu (0.933, 1.061, 1.035, 1.066) → 1.006; Fri (0.878, 1.004, 0.822, 0.663) → 0.897. Raw sum 7.030; normalised ×7/7.030: **Sat 0.966, Sun 0.876, Mon 1.060, Tue 1.215, Wed 0.980, Thu 1.006, Fri 0.897** (sum 7.000).
**+1 death window = 7 + 0.966 + 0.876 = 8.84 day-equivalents** — the two extra weekend days are together worth only 1.84 ordinary days.

**Why this is not double-counting the trend.** The weekly totals used for λ₀ and λ_D are whole Sat–Fri weeks, day-of-week balanced by construction; the factors apply *only* to the one window that is not a whole number of weeks.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-11-20)

Endpoint-exact windows ending at the anchor (V(11-20) − V(11-20 − k)); all are whole-week and therefore day-of-week balanced.

| k (days) | window | new cases | per day |
|---|---|---|---|
| **28** | 10-24 → 11-20 | 11762 − 9876 = 1886 | **67.36** |
| **21** | 10-31 → 11-20 | 11762 − 10414 = 1348 | **64.19** |
| **14** | 11-07 → 11-20 | 11762 − 10878 = 884 | **63.14** |
| **7** | 11-14 → 11-20 | 11762 − 11316 = 446 | **63.71** |

The four-window recency-weighted blend (0.35/0.30/0.20/0.15) gives 0.35 × 63.71 + 0.30 × 63.14 + 0.20 × 64.19 + 0.15 × 67.36 = 22.299 + 18.942 + 12.838 + 10.104 = **64.18/day**.

**λ₀ = 63.5 cases/day = 444.5/week at 2026-11-20.** Construction, the same two-stage form that has now produced level log errors of +0.005 and −0.015 in consecutive rounds, then nudged:

> (i) midpoint of the Sat–Fri anchor week **446** and the in-week trailing-7 mean **465.3** → (446 + 465.3)/2 = **455.65/week** (65.09/day);
> (ii) the 14-day rate: 884/2 = **442.0/week** (63.14/day);
> (i) and (ii) averaged: (455.65 + 442.0)/2 = **448.8/week** (64.12/day). Published **444.5/week = 63.5/day**, a **−1.0% nudge downward**.

The downward nudge is a named judgement call resting on three things, each checkable above: (a) the in-week trailing-7 mean (465.3) is inflated because four of its seven windows contain the single +109 Tuesday, and the Tuesday day-of-week factor (1.139) explains only part of that reading; (b) the last three days, day-of-week adjusted, are materially softer — 67 + 43 + 39 = 149 against factors summing to 1.089 + 0.921 + 0.940 = 2.950, i.e. **50.5/day equivalent (354/week)**, against 63.7 for the whole week; (c) the 14-day rate (63.14/day) is the lowest multi-week rate of the autumn and brackets the anchor week from below. I do **not** go lower than 63.5 because three days is a very small sample, the 21- and 28-day rates sit above (64.19, 67.36), the lag-1 autocorrelation of the weekly innovations is negative (r₁ = −0.224, below) so a soft patch tends to revert, and **the death series shows no corresponding softness at all** (the same three days give 37 + 37 + 23 = 97 against death factors summing 0.980 + 1.006 + 0.897 = 2.883, i.e. 33.6/day, exactly in line with the week). Cross-check: λ₀ is 0.3% below the last Sat–Fri week, 0.6% above the 14-day rate, 1.1% below the 21-day rate, and 1.1% below the four-window blend.

### 5.2 Growth: structural estimates, plus the long trend

All on the Sat–Fri weekly totals. Natural logs used throughout: ln501 = 6.216606, ln461 = 6.133398, ln538 = 6.287858, ln464 = 6.139884, ln438 = 6.082219, ln446 = 6.100319.

- **6-week log-linear regression** on (501, 461, 538, 464, 438, 446), t = 0…5. Σln = 36.960284, mean = **6.1600473**; Σ(t−2.5)² = 17.5. Deviations +0.056559, −0.026649, +0.127811, −0.020163, −0.077828, −0.059728 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.141398 + 0.039974 − 0.063906 − 0.010082 − 0.116742 − 0.149320 = **−0.441474**; slope = −0.441474/17.5 = **−0.0252271** → **0.9751**/week. *(Last round the Sun–Sat fit read 1.0023 — the flip is driven by the 538 week entering as the high point.)*
- **5-week regression** (461, 538, 464, 438, 446): mean 6.1487356; Σ(t−2)² = 10; Σ(t−2)·dev = +0.030676 − 0.139122 + 0 − 0.066517 − 0.096834 = −0.271797; slope −0.0271797 → **0.9732**/week.
- **4-week regression** (538, 464, 438, 446): mean 6.152570; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = −0.202932 + 0.006343 − 0.035176 − 0.078377 = −0.310142; slope −0.0620284 → **0.9399**/week.
- **3-week regression** (464, 438, 446): mean 6.107474; Σ(t−1)·dev = −0.032410 + 0 − 0.007155 = −0.039565; /2 → slope −0.0197825 → **0.9804**/week.
- **Fortnight blocks.** 10-24 → 11-06 (14 d): 10878 − 9876 = 1002. 11-07 → 11-20 (14 d): 11762 − 10878 = 884. Ratio 0.882236; ln = −0.125295; /2 → **0.9393**/week.
- **Three-week blocks.** 10-10 → 10-30 (21 d): 10414 − 8914 = 1500. 10-31 → 11-20 (21 d): 11762 − 10414 = 1348. Ratio 0.898667; ln = −0.106843; /3 → **0.9650**/week.
- **Four-week blocks.** 09-26 → 10-23 (28 d): 9876 − 7989 = 1887. 10-24 → 11-20 (28 d): 11762 − 9876 = 1886. Ratio 0.999470; ln = −0.000530; /4 → **0.9999**/week.
- **Long endpoint trends.** 11-step **0.9769**/week; 10-step **0.9722**/week; 7-step **0.9978**/week.

**Regression residual sd.** Fitted = 6.1600473 − 0.0252271(t − 2.5); residuals −0.006509, −0.064490, +0.115197, −0.007550, −0.039988, +0.003339 (Σ ≈ 0 ✔); Σr² = 0.0000424 + 0.0041590 + 0.0132703 + 0.0000570 + 0.0015990 + 0.0000111 = **0.0191388**; /4 = 0.0047847 → **s = 0.0692/week** (0.0701 last round). Slope SE = 0.0692/√17.5 = 0.0692/4.18330 = **0.016542**; t₄ = 2.776 → ±0.045921 → slope CI [−0.071148, +0.020694] → **weekly-ratio 95% CI [0.9313, 1.0209]**, still straddling 1.0.

**Noise structure.** The eleven week-to-week log changes are +0.023973, −0.165210, −0.289680, +0.188967, +0.041089, +0.059634, −0.083208, +0.154461, −0.147974, −0.057665, **+0.018100**. Mean = −0.257513/11 = **−0.0234103** (= the 11-step trend 0.9769 ✔). Σx² = 0.209066; Σ(x − mean)² = 0.209066 − 11 × 0.00054804 = **0.2030376**; /10 → **innovation sd = 0.1425 per week** (the Sun–Sat estimate last round was 0.1214; the two alignments average **0.132**, which is what §7.2 uses). Lag-1 autocovariance over ten pairs = **−0.041370**; /10 = −0.0041370; variance (Σ(x−m)²/11) = 0.0184580 → **r₁ = −0.224**. Mean reversion is stronger on this alignment than last round's −0.148, and the newest innovation is a small positive (+0.018), so reversion implies only a small negative next step.

**Synthesis.** Six structurally distinct estimates: 6-week fit 0.9751, 4-week fit 0.9399, 3-week fit 0.9804, fortnight blocks 0.9393, 3-week blocks 0.9650, 4-week blocks 0.9999. Simple mean = 5.7996/6 = **0.9666**; log-sd of the six = **0.0246** (was 0.0311). Long trends **0.9769** (11-step) / **0.9722** (10-step) / **0.9978** (7-step). Momentum 446/438 = **1.0183**.

**Central call: 0.990 / 0.985 / 0.980 / 0.975 per week** (product 0.931756; geometric mean **0.9825**/week). Three judgement calls, each named:

1. **The 4-week fit and the fortnight blocks (0.9399, 0.9393) are distorted by a single high week.** 10-24 → 10-30 came in at **538**, the highest Sat–Fri week since 09-11 and 16.7% above the week before it; it is the starting point of both of those estimates. Mechanically they measure a fall from an outlier, not a trend. The longest clean read — the 4-week blocks, which average four weeks against the preceding four — is **0.9999**, i.e. dead flat; the 7-step endpoint trend is **0.9978**.
2. **Why not flat, then?** Because the 11- and 10-step endpoint trends are clearly below 1 (0.9769, 0.9722), the six-estimate structural mean is 0.9666, the 6-week and 5-week fits agree at 0.975/0.973, and the last three weeks (464, 438, 446; mean 449.3) sit ~5% below the eight-week mean (471.6). The geometric midpoints of the structural mean with the two long trends are √(0.9666 × 0.9769) = √0.944232 = **0.9717** and √(0.9666 × 0.9722) = √0.939664 = **0.9694**. Those are the "take the backward-looking estimates seriously" corner. The published 0.9825 sits between that corner and flat (1.000), somewhat nearer the corner than last round's 0.9875 did — which is the correct response to the structural mean moving 0.9794 → 0.9666.
3. **Mild steepening across horizons (0.990 → 0.975) rather than a constant ratio.** The autumn trajectory is downward on every long measure, and the further out the horizon the more weight the long trend deserves relative to the flat recent block reads. The steepening is small (the +4 ratio is 1.5 points below the +1 ratio) and strictly inside the slope CI [0.9313, 1.0209]. **No floor, end date, re-acceleration or epidemic end is imposed.**

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak (§1). I therefore cannot attribute the late-October step, the November flattening, the recent three-day softness, or the isolation surge to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the level, the ratio path and the death:case ratio, and attributes it to nothing.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — the upward break has continued and accelerated.** Sat–Fri weekly means: 10-24 … 10-30 = (1008 + 999 + 936 + 1052 + 1101 + 1002)/6 = 6098/6 = **1016.3** (10-25 blank); 10-31 … 11-06 = (980 + 961 + 1056 + 1026 + 1020 + 1016)/6 = 6059/6 = **1009.8** (11-02 absent); 11-07 … 11-13 = (1010 + 966 + 651 + 981 + 1676 + 1538 + 1055)/7 = 7877/7 = **1125.3**; **11-14 … 11-20 = (1681 + 1681 + 1743 + 1743 + 1722 + 2079 + 2036)/7 = 12685/7 = 1812.1** — **+61.0%** on the preceding week and roughly **1.8 ×** the October plateau. The two newest readings (2079, 2036) are the highest of the outbreak. Suspects in isolation are the proximate feedstock for confirmations, so **this is a live upside signal for confirmations in the +1/+2 windows** and the main reason I (a) do not project a decline steeper than ~2%/week and (b) widen the right tail further (σ_R/σ_L 1.16 → 1.18). It is a *directional* input only: §1.1 note 8 records duplicate consecutive readings in this column (1681/1681, 1743/1743), the series produced a 651 on 11-09 three days before a 1676, and **confirmed cases actually fell on 11-19 and 11-20 while occupancy hit its records** — so no level is taken from it, and the possibility that it reflects admission policy or active case-finding rather than transmission is left explicitly unresolved.

**`national_cumulative_recovered_cases`:** Sat–Fri weekly 10-31 → 11-06 = 2919 − 2803 = **116**; 11-07 → 11-13 = 3069 − 2919 = **150**; 11-14 → 11-20 = 3240 − 3069 = **171**. Recoveries lag confirmation by ~2–3 weeks, so this reflects late-October/early-November incidence, not the forecast window. The only forecast quantity derived from it is the resolved-outcome ratio in §6.3.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **108 days stale**. An unresolved investigation pool of that size against 11762 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, latest 2026-10-05 — unchanged for seven rounds. The curated feed and the SitRep parser **agree** at the anchor (§1.1 note 1), and the anchor report is itself flagged `corrige_VF`; that is one of the reasons the case base σ is trimmed again.

### 5.4 Central path for cases

λ₀ = **63.5 cases/day** at 11-20; window ratios 0.990 (+1), 0.985 (+2), 0.980 (+3), 0.975 (+4) applied cumulatively to the mean daily rate of each window; the +1 window is costed at **8.91 day-equivalents** (§4.1) and +2…+4 at 7 each.

- daily rate +1 = 63.5 × 0.990 = **62.865**; **+1 (9 days, 11-21 … 11-29, two Sats + two Suns):** 62.865 × 8.91 = 560.13 → **560**
- daily rate +2 = 62.865 × 0.985 = **61.92203**; **+2 (7 days, 11-30 … 12-06):** 61.92203 × 7 = 433.45 → **433**
- daily rate +3 = 61.92203 × 0.980 = **60.68359**; **+3 (7 days, 12-07 … 12-13):** 60.68359 × 7 = 424.79 → **425**
- daily rate +4 = 60.68359 × 0.975 = **59.16650**; **+4 (7 days, 12-14 … 12-20):** 59.16650 × 7 = 414.17 → **414**

**Case medians (new): 560 / 433 / 425 / 414.** Total over the 30 days = **1832** (mean 61.07/day).
**Case medians (cumulative):** 11762 + 560 = **12322** → **12755** → **13180** → **13594**.

Cross-checks. The +1 median of 560 over 9 days is 62.2/day; its **weekly equivalent is 560 × 7/8.91 = 439.9**, i.e. 1.4% below the last observed week (446) and 0.5% below the 14-day rate (442). The whole 30-day path implies a fall from 446/week to 414/week — a 7.2% decline over four weeks, against a two-week observed move of −3.9% (464 → 446) and a one-week move of +1.8%.

**Scenario bracket over the 30-day horizon:**

| scenario | new cases | cumulative at 12-20 |
|---|---|---|
| flat at λ₀ = 63.5/day (DOW-weighted: 8.91 + 21 days) | 1897 | 13659 |
| flat at the last observed week (446/week, DOW-weighted) | 1905 | 13667 |
| **this forecast (0.990/0.985/0.980/0.975)** | **1832** | **13594** |
| decline at the 11-step trend 0.9769/week | ≈ 1838 | ≈ 13600 |
| decline at the 10-step trend 0.9722/week | ≈ 1815 | ≈ 13577 |
| the structural-mean/long-trend midpoint 0.9717/week compounded | ≈ 1813 | ≈ 13575 |
| continue the 6-week fit 0.9751/week | ≈ 1826 | ≈ 13588 |

The median sits just above the long-trend continuations and clearly below "flat", which is the intended position.

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone, on the Sat–Fri grid. **Each baseline's +1 value is multiplied by the naive 9/7 = 1.285714**, the convention my day-of-week weighting replaces.

| baseline | +1 (9 d) | +2 | +3 | +4 | 30-day total | cum. at 12-20 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (446) | 573 | 446 | 446 | 446 | 1911 | 13673 |
| **B2** last week-on-week ratio (1.0183) continued from 446 | 584 | 462 | 471 | 479 | 1996 | 13758 |
| **B3** 6-week log-linear fit continued (fitted 444.5 at t = 5, × 0.9751/wk) | 557 | 423 | 412 | 402 | 1794 | 13556 |
| **B4** 4-week mean held constant (1886/4 = 471.5) | 606 | 472 | 472 | 472 | 2022 | 13784 |
| **this forecast** | **560** | **433** | **425** | **414** | **1832** | **13594** |

B3 arithmetic: fitted at t = 5 is e^(6.0969795) = 444.51; one week on, 444.51 × 0.9751 = 433.44, × 9/7 = 557.3; then × 0.9751 successively → 422.65, 412.13, 401.87.

Why the published path should beat all four:

- **B1 is again the strongest baseline and I sit 4.1% below its total.** Its specific defects: (i) its level is a single Sat–Fri week, while λ₀ averages that week with the seven in-week trailing-7 readings and the 14-day rate, roughly thirding the level variance; (ii) its +1 uses the naive 9/7 and therefore *over*-weights a window whose two extra weekend days are now running at 0.89 and 1.02 × the week mean, not above 1 as they were in October (573 against my 560); (iii) it holds flat for 30 days while the 11- and 10-step trends (0.977/0.972), the 6- and 5-week fits (0.975/0.973) and the structural mean (0.967) all sit below 1.
- **B2** compounds a one-week ratio of 1.0183 — statistically indistinguishable from flat — when r₁ = −0.224 says the next innovation leans *against* the last, and when B2 ignores every multi-week measure below 1. It is 9% above my total.
- **B3** is the closest competitor and my path sits 2.1% *above* it. The difference is deliberate: B3's slope is the 6-week fit alone, whose starting point is the 538 outlier week and whose own CI is [0.931, 1.021]; mine blends six structural reads with the flat 4-week-block and 7-step readings, and so declines more slowly. B3 also uses the naive 9/7 at +1.
- **B4** is the weakest: 471.5/week is the four-week mean, which gives the 538 outlier equal weight with the three weeks around 450.
- The published forecast is additionally **probabilistic**: all four baselines are points. The interval construction (§7) has contained the outturn in the 90% band sixteen rounds running, and the case median has averaged the 48.5th percentile over fifteen scored rounds.

The same four baselines for deaths are in §6.4.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

### 6.1 Level at the anchor

Windows ending 11-20 (all whole-week, DOW-balanced):

| k | window | new deaths | per day |
|---|---|---|---|
| **28** | 10-24 → 11-20 | 5775 − 4803 = 972 | **34.71** |
| **21** | 10-31 → 11-20 | 5775 − 5058 = 717 | **34.14** |
| **14** | 11-07 → 11-20 | 5775 − 5302 = 473 | **33.79** |
| **7** | 11-14 → 11-20 | 5775 − 5532 = 243 | **34.71** |

**This is the tightest the death series has ever been: a 2.7% spread across 7-to-28-day windows.** The recency-weighted blend gives 0.35 × 34.71 + 0.30 × 33.79 + 0.20 × 34.14 + 0.15 × 34.71 = 12.149 + 10.137 + 6.828 + 5.207 = **34.32/day**.

**λ_D = 34.3 deaths/day = 240.1/week.** Construction, mirroring the case construction, **with no nudge this round**:

> (i) midpoint of the Sat–Fri anchor week **243** and the in-week trailing-7 mean **243.7** → **243.36/week** (34.77/day);
> (ii) the 14-day rate 473/2 = **236.5/week** (33.79/day);
> (i) and (ii) averaged: (243.36 + 236.5)/2 = **239.93/week = 34.28/day**. Published **240.1/week = 34.3/day**.

Last round the same construction was nudged **up** 1.8% because the 21/28-day death rates sat well above the 14-day rate and because the previous round had mistaken a trough for a level; that nudge was vindicated (realised level log error +0.014). This round no nudge is warranted: the four windows agree to within 0.9 deaths/day, the construction lands within 0.1% of the four-window blend (34.32), and the last three daily readings are exactly on the week's own rate (§5.1). Internal cross-check: λ_D/λ₀ = 34.3/63.5 = **0.5402**, which sits just above the 7-day same-window death:case ratio (0.5448 is the 7-day, 0.5350 the 14-day) — consistent by construction with §6.3.

### 6.2 Death growth

Logs used: ln221 = 5.398162, ln267 = 5.587249, ln255 = 5.541263, ln244 = 5.497168, ln230 = 5.438079, ln243 = 5.493061.

- **6-week log-linear regression** on (221, 267, 255, 244, 230, 243): Σ = 32.954982, mean **5.492497**. Deviations −0.094335, +0.094752, +0.048766, +0.004671, −0.054418, +0.000564 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = +0.235838 − 0.142128 − 0.024383 + 0.002336 − 0.081627 + 0.001410 = **−0.008554**; slope = −0.008554/17.5 = **−0.00048880** → **0.9995**/week. Residuals −0.095557, +0.094019, +0.048522, +0.004915, −0.053685, +0.001786; Σr² = 0.009131 + 0.008840 + 0.002354 + 0.000024 + 0.002882 + 0.000003 = **0.023234**; /4 → **s = 0.0762/week** (0.1092 last round — a large drop); slope SE = 0.0762/4.18330 = 0.018216, t₄ = 2.776 → ±0.050568 → ratio CI **[0.9502, 1.0514]**.
- **4-week regression** (255, 244, 230, 243): mean 5.492393; Σ(t−1.5)·dev = −0.073305 − 0.002388 − 0.027157 + 0.001002 = −0.101848; /5 → slope −0.0203696 → **0.9798**/week.
- **3-week regression** (244, 230, 243): mean 5.476103; Σ(t−1)·dev = −0.021065 + 0 + 0.016958 = −0.004107; /2 → slope −0.0020535 → **0.9979**/week.
- **Fortnight blocks.** 10-24 → 11-06: 5302 − 4803 = 499. 11-07 → 11-20: 5775 − 5302 = 473. Ratio 0.947896; ln = −0.053510; /2 → **0.9736**/week.
- **Three-week blocks.** 10-10 → 10-30: 5058 − 4315 = 743. 10-31 → 11-20: 5775 − 5058 = 717. Ratio 0.965007; ln = −0.035621; /3 → **0.9882**/week.
- **Four-week blocks.** 09-26 → 10-23: 4803 − 3852 = 951. 10-24 → 11-20: 5775 − 4803 = 972. Ratio 1.022082; ln = +0.021841; /4 → **1.0055**/week.
- **Long endpoint trends.** 11-step **0.9898**/week; 10-step **0.9782**/week; 7-step **1.0091**/week.
- **Innovation sd.** The eleven weekly log changes are +0.107920, −0.237269, −0.305979, +0.258862, +0.030240, −0.061422, +0.189087, −0.045985, −0.044095, −0.059089, **+0.054982**; mean −0.0102498; Σx² = 0.279592, Σ(x−m)² = 0.279592 − 11 × 0.00010506 = **0.2784363**, /10 → **sd = 0.1669/week** (vs 0.1425 for cases; ratio **1.171**).

Six-estimate structural mean = (0.9995 + 0.9798 + 0.9979 + 0.9736 + 0.9882 + 1.0055)/6 = 5.9445/6 = **0.9908**; log-sd of the six = **0.0125** (vs 0.0246 for cases — for the first time the death estimates agree *better* than the case ones).

**Ratio path used for deaths: 0.995 / 0.990 / 0.985 / 0.980** (geometric mean 0.9875/week) — i.e. **shallower than the case path for the first time**. Named as a judgement call with two supports:

1. **The structural evidence has genuinely diverged.** Deaths: structural mean **0.9908**, 6-week fit 0.9995, 3-week fit 0.9979, 4-week blocks 1.0055, long trends 0.9898/0.9782. Cases: structural mean 0.9666, 6-week fit 0.9751, long trends 0.9769/0.9722. Last round the two were nearly identical (0.9794 vs 0.9812) and I used one path; this round they are not, and manufacturing a single path would be ignoring the data. Geometric midpoints for deaths: √(0.9908 × 0.9898) = √0.980694 = **0.9903**; √(0.9908 × 0.9782) = √0.969201 = **0.9845**. The published 0.9875 sits between them — i.e. the death path is placed *at* its own evidence, not above it, whereas the case path (0.9825) is placed above its evidence (midpoints 0.9717/0.9694).
2. **Mechanism.** Deaths lag confirmations. If the case decline is only now beginning (the case softness is three days old), deaths should decline later and more gently inside a four-week window. A shallower death ratio path is the coherent expression of that lag, not an independent claim about fatality.

The death-specific excess volatility enters the **width** instead (§7.2, deaths σ = 1.17 × cases).

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 4803/9876 = 0.48633 (10-23) · 5058/10414 = 0.48569 (10-30) · 5302/10878 = 0.48741 (11-06) · 5532/11316 = 0.48887 (11-13) · **5775/11762 = 0.49099 (11-20)**. The rise continued: +0.0015 then **+0.0021** in the last two weeks.

**Same-window death:case ratio (Sat–Fri weeks):** 0.471, 0.513, 0.477, 0.469, 0.503, 0.498, 0.441, 0.579, 0.474, 0.526, 0.525, **0.545**. Aggregates ending at the anchor: 7-day 243/446 = **0.5448**; 14-day 473/884 = **0.5350**; 21-day 717/1348 = **0.5319**; 28-day 972/1886 = **0.5154**.

Forward point estimate: the simple average of the four aggregates is (0.5448 + 0.5350 + 0.5319 + 0.5154)/4 = 2.1271/4 = **0.5318**; the λ_D/λ₀ check gives **0.5402**; the last four weekly ratios average (0.474 + 0.526 + 0.525 + 0.545)/4 = **0.5175**. I set the drifting ratio at **0.535 / 0.540 / 0.545 / 0.550**, starting just above the four-aggregate average and rising gently, because (i) in a flat-to-declining case trend the contemporaneous ratio is mechanically pushed *up* by the case-to-death lag (this week's deaths draw partly on last week's larger case pool), and (ii) the shallower death ratio path of §6.2 implies exactly this drift. Working band [0.46, 0.61]. The whole path stays below the highest observed weekly ratio (0.579, week of 10-17).

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.525, 0.404, 0.351, 0.608, 0.519, 0.468, 0.533, 0.553, 0.454, 0.496, **243/438 = 0.555**. Mean of eleven = 5.466/11 = **0.4969**; last five (0.533, 0.553, 0.454, 0.496, 0.555) → mean **0.5182**. Use **0.515** and down-weight it: the lagged series remains far noisier (range 0.351–0.608) than the same-window series (0.441–0.579), which says reported deaths in this series behave close to contemporaneously with confirmations.

**Resolved-outcome CFR (at the anchor):** 5775/(5775 + 3240) = 5775/9015 = **0.64060**. **Unresolved confirmed pool at 11-20 = 11762 − 5775 − 3240 = 2747 cases**, which at that eventual ratio alone owes **≈ 1760 further deaths** (2747 × 0.6406 = 1759.7). This is the capacity argument that keeps the lower bound on deaths well above zero and makes the upper tail physically available: weekly reported deaths are not supplied only by weekly new confirmations.

### 6.4 Central path for deaths — three methods, then a blend

- *(A) Same-window ratio, drifting 0.535 → 0.550, applied to the case medians.* 560 × 0.535 = **299.60**; 433 × 0.540 = **233.82**; 425 × 0.545 = **231.63**; 414 × 0.550 = **227.70**. Total = **992.75**.
- *(B) Direct death-series extrapolation* from λ_D = 34.3/day with the death ratio path (0.995/0.99/0.985/0.98) and the death DOW weight of 8.84 at +1. Daily rates 34.1285, 33.787215, 33.280407, 32.614799. +1 = 34.1285 × 8.84 = **301.70**; +2 = 33.787215 × 7 = **236.51**; +3 = 33.280407 × 7 = **232.96**; +4 = 32.614799 × 7 = **228.30**. Total **999.47**.
- *(C) Lagged ratio 0.515 on the case path shifted back one window.* +1 ← the 9-day case window one week earlier (11-14 … 11-22) = 446 observed (11-14…11-20) + Sat 11-21 at 63.5 × 0.891 = 56.6 + Sun 11-22 at 63.5 × 1.020 = 64.8 ≈ **567.4** → 292.21; +2 ← the +1 window's weekly equivalent 439.9 → 226.55; +3 ← the +2 case median 433 → 223.00; +4 ← the +3 case median 425 → 218.88. Total **960.64**.

The three bracket 960.6–999.5 (a 4.0% spread). Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment):

+1 = (299.60 + 301.70 + 0.5 × 292.21)/2.5 = (299.60 + 301.70 + 146.105)/2.5 = 747.405/2.5 = **298.96 → 299**
+2 = (233.82 + 236.51 + 0.5 × 226.55)/2.5 = (233.82 + 236.51 + 113.275)/2.5 = 583.605/2.5 = **233.44 → 233**
+3 = (231.63 + 232.96 + 0.5 × 223.00)/2.5 = (231.63 + 232.96 + 111.50)/2.5 = 576.09/2.5 = **230.44 → 230**
+4 = (227.70 + 228.30 + 0.5 × 218.88)/2.5 = (227.70 + 228.30 + 109.44)/2.5 = 565.44/2.5 = **226.18 → 226**

**Death medians (new): 299 / 233 / 230 / 226** (total **988**). **Cumulative:** 5775 → **6074** → **6307** → **6537** → **6763**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 9 (8.84 d-equiv) | **299** | 33.2 | 6074 | 299/560 = 0.534 | 6074/12322 = 0.4929 |
| +2 | 7 | **233** | 33.3 | 6307 | 233/433 = 0.538 | 6307/12755 = 0.4945 |
| +3 | 7 | **230** | 32.9 | 6537 | 230/425 = 0.541 | 6537/13180 = 0.4960 |
| +4 | 7 | **226** | 32.3 | 6763 | 226/414 = 0.546 | 6763/13594 = 0.4975 |

Implied same-window ratios 0.534–0.546 sit between the 21/28-day aggregates (0.532/0.515) and the newest week (0.545). Implied cumulative CFR drifts from 0.49099 at the anchor to 0.4975 (+0.0016/week, between the last two observed weekly moves of +0.0015 and +0.0021) and stays far below the 0.6406 resolved-outcome ratio.

**Floor sanity:** the +1 median needs 33.2 deaths/day, against 34.71 over the last complete week, 33.79 over 14 days, 34.14 over 21 and 34.71 over 28 — i.e. "hold roughly the current level, concede a little." The +1 weekly equivalent is 299 × 7/8.84 = **236.8**, essentially the 14-day rate. **Capacity sanity:** the whole 30-day median death total (988) is comfortably under the ~1760 owed by the unresolved pool alone (§6.3), so no path here requires newly reported cases to die.

**Death baselines**, with the +1 scaled by the naive × 9/7:

| baseline | +1 (9 d) | +2 | +3 | +4 | 30-day total | cum. at 12-20 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (243) | 312 | 243 | 243 | 243 | 1041 | 6816 |
| **B2** last week-on-week ratio (1.0565) continued from 243 | 330 | 271 | 287 | 303 | 1191 | 6966 |
| **B3** 6-week fit continued (fitted 242.6 at t = 5, × 0.9995/wk) | 312 | 242 | 242 | 242 | 1038 | 6813 |
| **B4** 4-week mean held constant (972/4 = 243.0) | 312 | 243 | 243 | 243 | 1041 | 6816 |
| **this forecast** | **299** | **233** | **230** | **226** | **988** | **6763** |

Note that B1, B3 and B4 have essentially collapsed onto one another (the 4-week mean equals the last week exactly, 243.0, and the 6-week slope is 0.9995) — a direct consequence of how regular the death series has become. My total is 5.1% below them. The gap comes entirely from two places, both defensible: (i) the day-of-week weighting costs the 9-day window at **8.84** rather than 9 (the two extra weekend days are worth 1.84 ordinary days for deaths, because Sunday runs at 0.876 and Saturday at 0.966) — that alone is −1.8% at +1 relative to the naive scaling, and −4.2% relative to B1's ×9/7; (ii) λ_D (240.1/week) sits 1.2% below the newest week, plus the mild fade of 0.9875/week. **B2** compounds a single +5.7% week to 303 deaths/week on one observation from a series with innovation sd 0.167 that has alternated −16%, +11%, −6%, +6% in recent weeks; it is 21% above my total and above every week since mid-September.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (realised case level log errors have run +0.062, +0.099, +0.003, +0.041, −0.100, +0.005, **−0.015**) and whether the three-day case softness is the start of a decline or noise (case structural estimates span 0.939–1.000; regression CI [0.931, 1.021]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the window-specific component is large (innovation sd 0.143 cases / 0.167 deaths on this alignment) and, per §5.2, is *negatively* autocorrelated at lag 1 (r₁ = −0.224), which argues against ρ = 1.

The practical consequence, stated explicitly: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = **1.000000**, √3.7/2 = **0.961769**, √8.1/3 = **0.948683**, √14.2/4 = **0.942072** for h = 1…4. Per-window one-sd spreads are close to equal (cases 560 × 0.160 = 89.6, 433 × 0.175 = 75.8, 425 × 0.191 = 81.2, 414 × 0.210 = 86.9; deaths 55.9, 47.8, 51.3, 55.6), so those four factors are used directly.

Worked example (cases, lo90): per-window deviations from the median are −120, −100, −106, −112; running sums −120, −220, −326, −438; shrunk by 1.000000/0.961769/0.948683/0.942072 → −120, −211.59 → −212, −309.27 → −309, −412.63 → −413; subtracted from the median cumulatives 12322, 12755, 13180, 13594 → **12202, 12543, 12871, 13181**. Every cumulative cell in the CSV is built this way (running sum of deviations, shrunk, rounded to the nearest integer, then applied to the median cumulative).

Worked example (deaths, hi90): deviations +118, +103, +112, +124; running sums +118, +221, +333, +457; shrunk → +118, +213, +316, +431; added to 6074, 6307, 6537, 6763 → **6192, 6520, 6853, 7194**.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations:

- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0692, n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (t = 2.5) to each horizon's window end: 11-29 is 9/7 = 1.2857 week past t = 5, so k = 5 + 1.2857 − 2.5 = 3.7857, then 4.7857, 5.7857, 6.7857. √-factors √1.985610 = 1.409117, √2.475404 = 1.573341, √3.079484 = 1.754846, √3.797850 = 1.948808 → **0.0975, 0.1089, 0.1214, 0.1349**.
- *Variance decomposition.* Window-specific noise **0.133** (the average of the two alignments' innovation-sd estimates, 0.1425 Sat–Fri and 0.1214 Sun–Sat); reduced to **0.128** at +1 because that window averages 9 days rather than 7. λ₀ level uncertainty **0.065** (realised case level log errors rms = 0.0605, rounded up a little for estimation error; **down from 0.070**). Trend uncertainty **0.028/week** (between the slope SE 0.0165 and the 0.0246 log-sd of the six structural estimates; down from 0.030) × weeks from anchor to window mid-point (0.714, 1.857, 2.857, 3.857) = 0.0200, 0.0520, 0.0800, 0.1080. Root-sum-square → √(0.016384 + 0.004225 + 0.000400) = **0.1450**; √(0.017689 + 0.004225 + 0.002704) = **0.1569**; **0.1683**; **0.1833**.

Midpoints 0.1212, 0.1329, 0.1448, 0.1591. I publish **cases base σ = 0.160 / 0.175 / 0.191 / 0.210**, i.e. ~**1.32 ×** the two routes' midpoint (last round 1.37 ×; the round before 1.40 ×). The multiple is cut because: (i) **sixteen** rounds have produced **zero** 90%-band breaches against an expected 1.6 (P = 0.9¹⁶ = 0.185) — still weak individually but now a run; (ii) the proportion outside the central 50% band is 8/15 against an expected 7.5, so the body is right and only the tails are generous; (iii) the realised level error was −0.015 and the anchor is corroborated by both the curated feed and a `corrige_VF` SitRep (§1.1 note 1). The multiple is cut only modestly, and not further, because s is still a six-point, four-df estimate that has moved 0.1384 → 0.0863 → 0.0611 → 0.0663 → 0.0701 → 0.0692 across six rounds, and because the series has demonstrated that it can move ±10–17% in a week.

**Base σ for deaths = 1.17 × cases: 0.187 / 0.205 / 0.223 / 0.246.** The multiplier rises from 1.14 because:

- the death weekly innovation sd on the anchor-aligned Sat–Fri grid is **0.1669** against **0.1425** for cases — ratio **1.171**, which is exactly the multiplier used;
- the death regression residual sd is 0.0762 against 0.0692 (ratio 1.10) and the death slope CI [0.9502, 1.0514] is ~1.10 × the width of the case CI [0.9313, 1.0209] in logs;
- the realised death level errors (+0.219, −0.002, −0.174, +0.078, +0.014; rms **0.1300**) remain more than twice the case figure (0.0605), though the last two rounds have been good.
- Counter-evidence, acknowledged: the six death structural estimates now agree *better* than the case ones (log-sd 0.0125 vs 0.0246), which argues for a *lower* multiplier. Cross-check: route 1 for deaths (s = 0.0762) gives 0.1074/0.1199/0.1337/0.1485 and route 2 (window noise 0.149 at +1 / 0.155 at +2…+4, level uncertainty 0.125, trend 0.025/week) gives 0.1953/0.2045/0.2115/0.2212; the two-route midpoints are 0.1514/0.1622/0.1726/0.1849 and the published σ is **1.24/1.26/1.29/1.33 ×** those — slightly *below* the 1.32 × applied to cases at the near horizons. In absolute terms the death σ is essentially unchanged from last round (0.188/0.205/0.225/0.249 → 0.187/0.205/0.223/0.246); the multiplier moved because the case σ was trimmed, not because deaths were widened.

**Right skew widened: σ_L = 0.917431 × base, σ_R = 1.082569 × base (σ_R/σ_L = 1.18**, up from 1.16). The reason is specific and has strengthened: `national_suspected_cases_in_isolation` rose from a weekly mean of 1125 to **1812** (+61%), with the two highest readings of the outbreak on 11-19 and 11-20 (§5.3). Suspects in isolation are the proximate feedstock for confirmations, so an occupancy surge of this size is an asymmetric upside channel for the +1/+2 case windows (and, through the ~0.54 ratio, for deaths). It has no symmetric counterpart: there is no mechanism by which occupancy falling would subtract confirmations already made. The 108-day-stale 13,393-case investigation pool and the 07-22 dump precedent point the same way. The skew is raised only 2 points, not more, because the same column also contains duplicate carry-forward readings and because confirmed cases fell on the two days occupancy peaked.

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.146789 | 0.173211 | 0.171560 | 0.202440 |
| +2 | 0.160550 | 0.189450 | 0.188073 | 0.221927 |
| +3 | 0.175229 | 0.206771 | 0.204587 | 0.241413 |
| +4 | 0.192661 | 0.227339 | 0.225688 | 0.266312 |

Why these, and why they grow:

1. **Trend direction is genuinely two-sided.** The case slope CI [0.9313, 1.0209] straddles 1.0; the 4-week blocks read 0.9999 (flat) while the fortnight blocks read 0.9393; the newest week was +1.8% but the newest three days were ~20% soft; isolation occupancy has broken sharply upward. Whether November is a plateau or the start of a decline is the central open question, and the data cannot resolve it.
2. **Both tails are open.** Upside: the isolation surge; the 108-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five entries in `outdated_INSP_reports.csv`); the 4-week block estimates at ~1.00 (cases) and above 1 (deaths); r₁ = −0.224 implying the next innovation leans against the last. Downside: both long trends below 1 for both metrics; the fortnight blocks at 0.939 (cases) / 0.974 (deaths); the 6- and 5-week case fits at 0.975/0.973; the three soft days at the end of the series.
3. **Growth with horizon.** Case `new` 90% widths run 305 → 258 → 278 → 300 in absolute counts; the +1 figure exceeds +2 only because its window is 9 days. **As a fraction of the median the sequence is strictly increasing: 0.545 → 0.596 → 0.654 → 0.725.** Death `new` 90% widths: 192 → 166 → 178 → 194; as fractions 0.642 → 0.712 → 0.774 → 0.858, likewise strictly increasing.

Worked example (+1 cases, median 560, σ_L = 0.146789, σ_R = 0.173211): lo90 = 560 × e^(−1.6449 × 0.146789) = 560 × e^(−0.2414493) = 560 × 0.785489 = 439.9 → **440**; lo50 = 560 × e^(−0.762185 × 0.146789) = 560 × e^(−0.1118804) = 560 × 0.894148 = 500.7 → **501**; hi50 = 560 × e^(+0.762185 × 0.173211) = 560 × e^(0.1320211) = 560 × 1.141132 = 639.0 → **639**; hi90 = 560 × e^(1.6449 × 0.173211) = 560 × e^(0.2849137) = 560 × 1.329648 = 744.6 → **745**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

Worked example (+1 deaths, median 299, σ_L = 0.171560, σ_R = 0.202440): lo90 = 299 × e^(−0.2821790) = 299 × 0.754139 = 225.5 → **225**; median 299; hi90 = 299 × e^(0.3329944) = 299 × 1.395139 = 417.1 → **417**.

### 7.3 Reading the bounds

- **+1 cases lo90 = 440** over 9 days = 48.9/day (weekly equivalent 440 × 7/8.91 = 345.7), 0.77 of λ₀ — below every Sat–Fri week of the outbreak since early July except none; the lowest observed week in the table is 375. The "the three soft days were real and the decline is steep" corner.
- **+1 cases hi90 = 745** over 9 days = 82.8/day (weekly equivalent 585.3), +30% on λ₀ and above every week since 09-11 (591) — the isolation-surge / backlog-release / report-revision corner, which r₁ = −0.224 and the 1812 occupancy mean both make live.
- **+4 cases lo90 = 302/week = 43.1/day**, −32% on λ₀: a sustained ≈0.91/week decline for four straight weeks.
- **+4 cases hi90 = 602/week = 86.0/day**, +35% on λ₀, above every week since 09-11.
- **+1 deaths lo90 = 225** over 9 days = 25.0/day (weekly equivalent 178.2) — just above the lowest observed Sat–Fri death week (176, 09-19 → 09-25). A genuine floor, kept well above zero by the ~1760 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 350/week = 50.0/day**, +46% on λ_D — the "deaths resume the mid-September trajectory" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 7194 / hi90 cases 14256 = 0.5046; median 6763/13594 = 0.4975; lo90 6506/13181 = 0.4936. All near the ~0.54 incremental ratio blended with the 0.49099 anchor CFR, and far below the 0.6406 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 7194 − 5775 = **1419**, against ~1760 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 305, 258, 278, 300 · 50%: 138, 117, 126, 135
- cases cumulative — 90%: 305, 542, 798, 1075 · 50%: 138, 245, 362, 486
- deaths new — 90%: 192, 166, 178, 194 · 50%: 87, 74, 79, 87
- deaths cumulative — 90%: 192, 345, 509, 688 · 50%: 87, 154, 228, 308

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms purely because the +1 window is 9 days; per day and as a fraction of the median they increase monotonically (§7.2 point 3). The +4 cumulative 90% width for cases (1075) is below the arithmetic sum of the four `new` 90% widths (305 + 258 + 278 + 300 = 1141), as the ρ = 0.85 shrink requires; for deaths, 688 < 730.

Comparison with last round, like for like: +1 cases `new` 90% width moves 295 (8-day window) → 305 (9-day window); **relative to the median it is 0.562 → 0.545**, a ~3% relative narrowing. +4 cases `new` 90% width moves 325 → 300 in counts and 0.751 → 0.725 of the median. +1 deaths `new` 90% width moves 175 → 192 in counts and 0.643 → 0.642 of the median — flat in relative terms, the net of a case-σ trim, the σ-scaling step from 1.14× to 1.17×, and a larger median over a longer window.

---

## 8. Key assumptions and limitations

1. **The central case path is a mild fade: weekly ratios 0.990 / 0.985 / 0.980 / 0.975** (geometric mean 0.9825). Evidence: Sat–Fri weekly case totals 577, 591, 501, 375, 453, 472, 501, 461, 538, 464, 438, **446**; long endpoint trends 0.9769 (11-step) / 0.9722 (10-step) / 0.9978 (7-step); a 6-week log-linear fit of 0.9751 with 95% CI [0.9313, 1.0209]; 5-week fit 0.9732, 4-week fit 0.9399, 3-week fit 0.9804, fortnight blocks 0.9393, 3-week blocks 0.9650, 4-week blocks 0.9999; six-estimate structural mean **0.9666**. The geometric midpoints of the structural mean with the two long trends are 0.9717 and 0.9694; the published 0.9825 deliberately sits between those and flat, because the 4-week and fortnight estimates are measuring a fall from the 538 outlier week rather than a trend (§5.2 point 1).
2. **λ₀ = 63.5 cases/day and λ_D = 34.3 deaths/day at 2026-11-20.** Cases: the midpoint of the Sat–Fri week (446) and the in-week trailing-7 mean (465.3) is 455.65/week; the 14-day rate is 442.0/week; their average 448.8/week (64.12/day) is nudged **down** 1.0% to 444.5/week (63.5/day) on the three soft closing days. Deaths: the same construction gives 239.93/week = 34.28/day, published at 34.3/day with **no nudge**, because the 7/14/21/28-day death rates span only 33.79–34.71/day. The four-window recency-weighted blend is reported as a check (64.18 and 34.32/day).
3. **The `+1` bridging window is 9 days and is costed at 8.91 (cases) / 8.84 (deaths) day-equivalents, not 9.** 2026-11-21 … 2026-11-29 contains two Saturdays and two Sundays. Saturday-to-week-mean ratios over the last four weeks are 1.145, 0.800, 0.671, **0.942** for cases and 1.043, 1.291, 0.639, **1.037** for deaths; Sunday ratios are 1.249, 0.981, 1.119, **0.879** and 1.263, 0.660, 0.943, **0.720**. Published factors: cases Sat 0.891 / Sun 1.020; deaths Sat 0.966 / Sun 0.876. **This remains the judgement most likely to be wrong**, and it is the first round in which the correction is downward for cases; it rests on the weekend peak having inverted into a weekend trough over the last four weeks, which three consecutive cuts (1.33 → 1.12 → 1.03 on Sundays) now support.
4. **The weekly grid changed from Sun–Sat to Sat–Fri** because the anchor moved from Saturday to Friday. Weekly totals in this document are therefore **not** directly comparable with last round's. The prior round is scored on the quantity it actually predicted (§3), not on a re-cut week.
5. **2026-11-02 still has no row**, and 10-07, 10-08 remain blank. No value is interpolated across any of them; every weekly and multi-day figure is a gap-immune difference of two *observed* cumulative endpoints. The anchor week 11-14 … 11-20 is itself gap-free, as is 11-07 … 11-13.
6. **The prior round scored ≈43rd–46th percentile on cases and ≈49th–53rd on deaths** (prior +1 target 2026-11-22, 6/8 days observed; observed 11-15 … 11-20 cases 386, deaths 207). Inside the 90% band for the sixteenth round running and inside the central 50% band on both metrics for the second round running. **What changed:** alignment Sun–Sat → Sat–Fri; λ₀ 65.0 → 63.5; λ_D 34.4 → 34.3 (no nudge); case ratio path steepened to 0.990/0.985/0.980/0.975 while deaths keep 0.995/0.99/0.985/0.98; +1 day-equivalents 8.12/7.95 → 8.91/8.84; death:case ratio 0.520–0.529 → 0.535–0.550; lagged ratio 0.510 → 0.515; case σ trimmed ~3%; death σ scaling 1.14× → 1.17×; skew 1.16 → 1.18. λ₀'s two-stage construction, φ, ρ and the three-method death blend are unchanged.
7. **The anti-whipsaw rule is retained.** The weekly case log-innovations have lag-1 autocorrelation **r₁ = −0.224** (eleven observations), so a move tends to be partly reversed. The newest case innovation is only +0.018, so reversion implies very little; the newest death innovation is +0.055 and λ_D sits 1.2% below that week. This rests on eleven data points and could itself be noise; it is applied only to keep the level between the newest week and the multi-week average, to reject momentum as the ratio, and to keep both tails open.
8. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.535 → 0.550 on the case medians → 992.8; (B) direct death-series extrapolation at λ_D = 34.3/day → 999.5; (C) the 1-week-lagged ratio 0.515 on the case path shifted back one window → 960.6. Weighted 1/1/0.5 → **299 / 233 / 230 / 226**.
9. **For the first time the two metrics get different ratio paths** (cases 0.9825/week geometric, deaths 0.9875/week). This is a named judgement call resting on (a) the structural means having diverged (0.9666 vs 0.9908) and (b) the case-to-death lag, which means a case decline that is at most three days old should reach deaths later. If the case softness proves to be noise, the death path will have been right and the case path slightly low; if it is real, the death path will be slightly high at +3/+4. The width absorbs both.
10. **The same-window death:case ratio rose to 0.545 and the cumulative CFR kept rising** (0.48633 → 0.48569 → 0.48741 → 0.48887 → **0.49099**). The forecast sits on 0.534–0.546, implying a CFR drift of +0.0016/week. Weekly deaths are not capped by weekly new cases: **2747 confirmed cases were unresolved at 11-20, owing ≈ 1760 further deaths** at the observed 0.6406 resolved-outcome ratio — well above the 988 the whole 30-day median path requires.
11. **Data quality remains good and is priced into width, not level.** The curated GitHub CSVs and the INSP SitRep parser (N°190) both reach 2026-11-20 and agree on cases (11762), deaths (5775), recovered (3240) and isolation (2036); the only `insp_fallback` gaps are the three suspected-case columns, none of which enters this forecast. No new curated-vs-parser conflict has been recorded since 2026-11-06 (a one-case difference). The one visible blemish is duplicate consecutive values in the isolation column (§1.1 note 8), which touches no forecast quantity.
12. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (1075 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1141) but far wider than a single window's.
13. **The +1 window is 9 days** (2026-11-21 … 2026-11-29) because the anchor is a Friday and the reporting lag lengthened to four days; +2/+3/+4 are clean 7-day Mon–Sun weeks. `days_from_anchor` = 9 / 16 / 23 / 30. Every baseline comparison in §5.5 and §6.4 rescales its +1 value by the naive 9/7; my forecast uses the day-of-week weighting instead, and the difference is stated explicitly.
14. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) whether the November level is a plateau or the start of a decline; (b) whether the three soft closing days (11-18/19/20) are a genuine turn, a reporting artefact, or noise — three days cannot tell, and the fact that deaths show no matching softness argues against a real turn; (c) what drove the +61% week-on-week jump in suspected cases in isolation, and whether it reflects transmission, active case-finding, or an admission-policy change — the repository contains nothing that can distinguish these, so it is used only directionally and only in the right tail; (d) why the +109 case reading occurred on 11-17; (e) why Sunday reporting peaks have inverted from ~1.33 to ~0.88–1.03; (f) why 2026-11-02 has no report; (g) anything about suspected cases or the investigation pool after 2026-08-04.
15. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **9-day** bridging interval at +1 (2026-11-21 … 2026-11-29) and clean **7-day** weeks at +2/+3/+4 (11-30…12-06, 12-07…12-13, 12-14…12-20); `days_from_anchor` = 9 / 16 / 23 / 30 by day-of-year subtraction from doy 324. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 11762 + (440, 460, 476, 489, 501, 513, 524, 536, 548, 560, 575, 590, 605, 622, 639, 657, 679, 705, 745) = (12202, 12222, 12238, 12251, 12263, 12275, 12286, 12298, 12310, 12322, 12337, 12352, 12367, 12384, 12401, 12419, 12441, 12467, 12507) ✔. Deaths: 5775 + (225, 238, 247, 255, 262, 270, 277, 284, 291, 299, 308, 318, 328, 338, 349, 361, 374, 392, 417) = (6000, 6013, 6022, 6030, 6037, 6045, 6052, 6059, 6066, 6074, 6083, 6093, 6103, 6113, 6124, 6136, 6149, 6167, 6192) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 12202 > 11762; the minimum death cumulative is 6000 > 5775. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 12202 → 12543 → 12871 → 13181; cases median 12322 → 12755 → 13180 → 13594; cases hi90 12507 → 13085 → 13669 → 14256; deaths lo90 6000 → 6175 → 6344 → 6506; deaths median 6074 → 6307 → 6537 → 6763; deaths hi90 6192 → 6520 → 6853 → 7194. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 11762 + 560 + 433 + 425 + 414 = **13594** ✔; deaths 5775 + 299 + 233 + 230 + 226 = **6763** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-29 / 12-06 / 12-13 / 12-20, all strictly after forecast_date 2026-11-24, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-11-17.csv` / `reasoning/2026-11-17_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
