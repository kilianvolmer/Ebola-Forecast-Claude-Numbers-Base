# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-11-17 (Tuesday; pipeline runtime contract)
**Information cutoff:** 2026-11-17T06:00Z
**Output CSV:** `forecasts/numbers/2026-11-17.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-11-10.csv` + `reasoning/2026-11-10_numbers-forecast.md` — scored in §3, used as a prior, not copied.

**Headline: the step down stopped. The series has now spent two weeks flat at the lower level, and deaths rebounded.** The file runs to **2026-11-14** (Saturday). The last three Sun–Sat weeks are cases 503 → 453 → **456** and deaths 262 → 220 → **245**. So the −10%/−16% week of 11-01…11-07 did not continue: cases are +0.7% and deaths +11.4% week on week, exactly the partial reversion that the lag-1 autocorrelation of the weekly innovations (now r₁ = −0.148 for cases) predicts. Last round's case call was almost exactly right (≈46th–48th percentile) and its death call was modestly low (≈59th–61st percentile). **The corrections this round: λ₀ 65.5 → 65.0 cases/day (essentially unchanged, now re-derived from two flat weeks), λ_D 32.7 → 34.4 deaths/day, the ratio path 0.99/0.985/0.98/0.975 → 0.995/0.99/0.985/0.98, the +1 Sunday day-equivalents 8.19/8.05 → 8.12 (cases) / 7.95 (deaths), the death:case ratio 0.492–0.501 → 0.520–0.529, case base σ trimmed ~4%, death σ scaling 1.12 × cases → 1.14 ×, and the right-skew ratio σ_R/σ_L 1.12 → 1.16** because `national_suspected_cases_in_isolation` jumped ~20% week-on-week with three readings above 1500. **No turning point is imposed in either direction:** the central path is a very mild fade from a level that the data say is currently flat.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-11-14**; also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor confirmation (SitRep N°184, 2026-11-14); curated-vs-parser status and recorded conflicts |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest **2026-10-05**. **Unchanged for a sixth round** — no new republication. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Previously read in full; contains **no case or death counts and no intervention data**, and every layer is static or ends before/early in the outbreak. Nothing in it can inform the November trend; no mobility figure enters the forecast |
| `data/processed/uganda/` | Listed, not used. DRC is the forecast target; other countries enter only through the separate spillover forecast |
| `forecasts/numbers/2026-11-10.csv`, `reasoning/2026-11-10_numbers-forecast.md` | Prior forecast + method, scored in §3 |

The `data/processed/` directory listing is unchanged (four DRC/context files plus the `uganda/` subdirectory). There are still **no qualitative/narrative sources in this repository**: no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. INSP (the DRC national public-health institute) is the sole authority, so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Only population-level surveillance counts, dates and provenance fields were used. Nothing laboratory-, clinical- or protocol-related was retrieved, restated or reconstructed; where a source could have contained such material (the mobility README, the SitRep provenance records) I used only the high-level count/date/provenance facts.

### 1.1 Data-quality notes taken from the files themselves

1. **The anchor row (2026-11-14) is from the INSP SitRep parser; the curated feed also reaches 2026-11-14.** The metadata records the curated GitHub CSVs with `latest_date: 2026-11-14` for cases (**11376**), deaths (**5568**), recovered (**3083**) and isolation (**1681**), and simultaneously an `insp_fallback` entry for 2026-11-14 (SitRep **N°184**, `pdf_url` …`SitRep_N184_14-11-2026_VF.pdf`) with `grid_indicators_found` covering those same four indicators and `values: {}` — i.e. the fallback was triggered only for the three columns the grid did not yield (`national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths`, `national_suspected_cases_under_investigation`), none of which enters this forecast. **Both routes agree on the anchor**, which is better than the last two rounds.
2. **No new curated-vs-parser conflicts since last round.** The newest `github_parser_conflicts` entry is still 2026-11-06 (cases github 10878 vs parser 10879, recovered 2919 vs 2935; `github_retained` in both). A one-case discrepancy is immaterial.
3. **2026-11-02 (Monday) still has no row at all**, and nothing has been back-filled. It is never used as a rate endpoint. Because every weekly figure below is a Saturday-endpoint cumulative difference, the gap biases nothing: the anchor week 11-08 → 11-14 = 11376 − 10920 = **456** cases and 5568 − 5323 = **245** deaths exactly, and the preceding week 11-01 → 11-07 = 10920 − 10467 = **453** / 5323 − 5103 = **220** exactly.
4. **Earlier gaps unchanged:** 10-07 and 10-08 blank for cases and deaths (the early-October wrong-grid-cell failure); 2026-10-03 and 2026-11-02 have no rows; the 08-05 row (cases "1", deaths "850") remains a mis-parsed grid and is excluded from every rate window. **No value is interpolated across any of them.**
5. **Every Saturday from 2026-08-08 to 2026-11-14 is present**, and 2026-11-08 … 2026-11-14 is a **gap-free seven-day run** — the first complete gap-free week since 10-25…10-31. So the day-of-week decomposition in §4.1 is clean for the newest week.
6. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single case reading in the last 14 days is +83 (11-11) and the smallest +42 (11-07); nothing resembles a dump.
7. **`national_suspected_cases_in_isolation` has moved sharply** (§5.3). The daily readings 11-11 **1676**, 11-12 **1538**, 11-14 **1681** are the three highest of the outbreak, against a ~1000–1100 plateau through late October. 11-09 reads **651**, the lowest since early summer. This column is noisy and I use it only as a directional corroborator and a width argument, never as a level input.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification (independent, by day-of-year).** 2026 is not a leap year. Cumulative day-of-year at month start: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Nov d → doy 304 + d; Dec d → doy 334 + d. The fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-11-14 → doy 318; 318 − 209 = 109; 109 mod 7 = 4 → Tue + 4 = **Saturday** (anchor) ✔
- 2026-11-17 → doy 321; 112 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract)
- 2026-11-22 → doy 326; 117 mod 7 = 5 → **Sunday** ✔
- 2026-11-29 → doy 333; 124 mod 7 = 5 → **Sunday** ✔
- 2026-12-06 → doy 340; 131 mod 7 = 5 → **Sunday** ✔
- 2026-12-13 → doy 347; 138 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-22, 11-29, 12-06, 12-13** ✔ (matching the contract, verified independently). 2026-11-15 was last round's +1 and is now before forecast_date; it is scored in §3 (it is **not yet in the series** — the file ends 11-14).

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-11-14** (Sat) | **11376** | **5568** | `DRC_numerical_data_daily.csv` last row; corroborated by `DRC_numerical_data_daily_metadata.json` → curated GitHub CSVs `latest_date 2026-11-14`, `latest_value` 11376 (cases) / 5568 (deaths), and the `insp_fallback` record for SitRep N°184 of the same date |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both.

**`days_from_anchor`** (doy subtraction from 318): 326 − 318 = **8**; 333 − 318 = **15**; 340 − 318 = **22**; 347 − 318 = **29**.

So the **+1 bridging interval is 8 days** (2026-11-15 … 2026-11-22 inclusive) and +2/+3/+4 are clean 7-day Mon–Sun weeks (11-23…11-29, 11-30…12-06, 12-07…12-13). The +1 window contains **two Sundays** (11-15 and 11-22) and one each of Mon–Sat; §4.1 prices that.

---

## 3. Scoring the 2026-11-10 forecast — cases ≈46th–48th percentile, deaths ≈59th–61st

The prior +1 horizon was **2026-11-15**, over the 8-day window 11-08 … 11-15. **The series ends 11-14, so that window is 7/8 observed**, and the missing day is a Sunday. I score it two ways and report both.

- **Observed cases, 11-08 … 11-14 (7 days):** 11376 − 10920 = **456** (65.14/day). **Observed deaths:** 5568 − 5323 = **245** (35.00/day).
- **(a) Pro-rated to 8 days** (× 8/7 = 1.142857): cases 456 × 1.142857 = **521.1**, deaths 245 × 1.142857 = **280.0**.
- **(b) Sunday-completed.** The two newest Sundays were 11-08 **+70** cases / **+31** deaths and 11-01 +65 / +23, against 96/97 and 46/41 on the two before. Taking a Sunday at the *current* level, ≈ 70 cases and ≈ 32 deaths: cases **≈ 526**, deaths **≈ 277**.

| Prior +1 target (2026-11-15) | lo90 | lo10 | median | hi10 | hi20 | hi30 | hi90 | est. observed | percentile |
|---|---|---|---|---|---|---|---|---|---|
| DRC cases new (8 d) | 406 | 518 | **531** | 546 | 561 | 576 | 716 | 521 (a) / 526 (b) | ≈ **46th** / ≈ **48th** |
| DRC deaths new (8 d) | 193 | 254 | **261** | 269 | 278 | 286 | 365 | 280 (a) / 277 (b) | ≈ **61st** / ≈ **59th** |

Percentile arithmetic (prior ladder: lo90 = 5th, lo80 = 10th, … lo10 = 45th, median = 50th, hi10 = 55th, hi20 = 60th, hi30 = 65th …).
Cases (a): 521.1 lies between lo10 518 (45th) and median 531 (50th); (521.1 − 518)/13 = 0.238 → 45 + 1.2 = **46.2nd**.
Cases (b): 526 → (526 − 518)/13 = 0.615 → 45 + 3.1 = **48.1st**.
Deaths (a): 280.0 lies between hi20 278 (60th) and hi30 286 (65th); (280.0 − 278)/8 = 0.250 → 60 + 1.3 = **61.3rd**.
Deaths (b): 277 lies between hi10 269 (55th) and hi20 278 (60th); (277 − 269)/9 = 0.889 → 55 + 4.4 = **59.4th**.

Both metrics inside the 90% band — **fifteen rounds running** — and, for the first time in several rounds, **both inside the central 50% band**. This was the best-calibrated round of the series.

**Diagnosis.**

1. **The case level call was essentially exact.** λ₀ was 65.5/day with a +1 ratio of 0.99 → predicted 64.845/day → over the seven observed (day-of-week balanced) days, 64.845 × 7 = **453.9** against an observed **456**. Log error ln(456/453.9) = ln(1.004627) = **+0.0046** — the smallest of the series (prior five: +0.062, +0.099, +0.003, +0.041, −0.100). The decision to abandon the four-window recency-weighted blend in favour of the midpoint of the Sun–Sat week and the in-week trailing-7 mean paid off: the blend would have given 67.49/day → 467.9 over seven days, a +0.026 log error.
2. **The death level call was low by ~8%.** λ_D was 32.7/day × 0.99 = 32.373 → 226.6 over seven days against **245**. Log error ln(245/226.6) = ln(1.081200) = **+0.0781**. Cause: the same midpoint construction was applied to a week (220) that turned out to be a **trough**, not a new level; deaths then rebounded +11.4%. Death level log errors now run +0.219, −0.002, −0.174, **+0.078** — rms **0.145**, roughly double the case figure (0.065). The death level is genuinely harder, and that belongs in the width.
3. **The Sunday weighting was still a touch high.** I priced the two-Sunday window at 8.19 (cases) / 8.05 (deaths) day-equivalents on Sunday-to-week-mean ratios of 1.19 / 1.05. The realised Sunday 11-08 came in at 70/(456/7) = **1.075** for cases and 31/(245/7) = **0.886** for deaths. Direction of error: right for cases (I had already cut from 8.321), still too high for deaths.
4. **Width.** Case percentile history over fourteen scored rounds: ~87, ~20, ~12, ~84, ~61, ~6, ~11, ~82, ~65, ~68, ~55, ~61, ~23, **~47**. Mean = 682/14 = **48.7** — unbiased. **Eight of fourteen outside the central 50% band** (expected 7) — now in line, so the body no longer looks narrow. **Zero of fifteen outside the 90% band** (expected 1.5; P = 0.9¹⁵ = 0.206) — still weak evidence the far tails are generous. Net: trim the case base σ slightly, and spend the trim on a fatter *right* tail rather than on a uniformly narrower one, because the isolation series has just produced a genuine new upside signal (§5.3).

**What I changed as a result.**

1. **λ₀ 65.5 → 65.0 cases/day**, same two-reading construction, now re-derived on two flat weeks (§5.1).
2. **λ_D 32.7 → 34.4 deaths/day** (§6.1) — the single biggest change, and a direct response to the +0.078 under-call plus the 245-death week.
3. **Ratio path 0.99/0.985/0.98/0.975 → 0.995/0.99/0.985/0.98** (geometric mean 0.9825 → **0.9875**/week), for both metrics: less decline, because the decline stopped.
4. **Sunday day-equivalents 8.19 → 8.12 (cases), 8.05 → 7.95 (deaths)**, using a four-week recency-weighted Sunday factor that now has two consecutive weak Sundays in it (§4.1).
5. **Death:case ratio path 0.492–0.501 → 0.520–0.529**, tracking the same-window ratio back up from 0.486 to 0.537 and the resumption of the cumulative-CFR rise.
6. **Lagged death:case ratio 0.490 → 0.510.**
7. **Case base σ trimmed ~4%** (0.172/0.187/0.203/0.223 → **0.165/0.180/0.197/0.218**): the realised level error was +0.005, the level-uncertainty term falls from 0.080 to 0.070, and fifteen rounds have produced no 90% breach.
8. **Death σ scaling 1.12 × cases → 1.14 ×**, because the death level-error rms is 0.145 against 0.065 for cases, the death innovation sd is 0.1433 against 0.1214, and the six death structural growth estimates disagree far more (log-sd 0.0437 vs 0.0311).
9. **Right-skew ratio σ_R/σ_L 1.12 → 1.16**, because `national_suspected_cases_in_isolation` rose ~20% week on week to the three highest readings of the outbreak (§5.3) — a live, asymmetric upside channel with no symmetric counterpart.
10. **Retained judgements.** Sun–Sat alignment; the 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics are gap-immune cumulative differences; the φ shoulder factor and the between-horizon shrink (ρ ≈ 0.85) are unchanged; the three-method death blend (1/1/0.5) is unchanged; **no turning point is imposed beyond what the data show.**

---

## 4. The data window used

**Daily flow, 11-07 → 11-14** (gap-free; curated and parser agree at the anchor):

| date | wkday | cases | Δ | deaths | Δ | isolation |
|---|---|---|---|---|---|---|
| 11-07 | Sat | 10920 | — | 5323 | — | 1010 |
| 11-08 | Sun | 10990 | +70 | 5354 | +31 | 966 |
| 11-09 | Mon | 11042 | +52 | 5387 | +33 | 651 |
| 11-10 | Tue | 11114 | +72 | 5433 | +46 | 981 |
| 11-11 | Wed | 11197 | +83 | 5471 | +38 | 1676 |
| 11-12 | Thu | 11254 | +57 | 5505 | +34 | 1538 |
| 11-13 | Fri | 11316 | +62 | 5532 | +27 | 1055 |
| **11-14** | **Sat** | **11376** | **+60** | **5568** | **+36** | **1681** |

Increment check: cases 70+52+72+83+57+62+60 = **456** = 11376 − 10920 ✔; deaths 31+33+46+38+34+27+36 = **245** = 5568 − 5323 ✔.

**Complete Sun–Sat weekly totals** (exact cumulative differences at Saturday endpoints; Saturday values 08-08 4294/1960, 08-15 4945/2325, 08-22 5514/2642, 08-29 6041/2911, 09-05 6604/3175, 09-12 7200/3475, 09-19 7672/3699, 09-26 8067/3901, 10-03 8544/4114, 10-10 8978/4336, 10-17 9455/4561, 10-24 9964/4841, 10-31 10467/5103, 11-07 10920/5323, **11-14 11376/5568**):

| week (Sun–Sat) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-09 → 08-15 | 651 | — | 365 | — | 0.561 |
| 08-16 → 08-22 | 569 | 0.874 | 317 | 0.868 | 0.557 |
| 08-23 → 08-29 | 527 | 0.926 | 269 | 0.849 | 0.510 |
| 08-30 → 09-05 | 563 | 1.068 | 264 | 0.981 | 0.469 |
| 09-06 → 09-12 | 596 | 1.059 | 300 | 1.136 | 0.503 |
| 09-13 → 09-19 | 472 | 0.792 | 224 | 0.747 | 0.475 |
| 09-20 → 09-26 | 395 | 0.837 | 202 | 0.902 | 0.511 |
| 09-27 → 10-03 | 477 | 1.208 | 213 | 1.054 | 0.447 |
| 10-04 → 10-10 | 434 | 0.910 | 222 | 1.042 | 0.512 |
| 10-11 → 10-17 | 477 | 1.099 | 225 | 1.014 | 0.472 |
| 10-18 → 10-24 | 509 | 1.067 | 280 | 1.244 | 0.550 |
| 10-25 → 10-31 | 503 | 0.988 | 262 | 0.936 | 0.521 |
| 11-01 → 11-07 | 453 | 0.901 | 220 | 0.840 | 0.486 |
| **11-08 → 11-14** | **456** | **1.0066** | **245** | **1.1136** | **0.537** |

Over thirteen week-steps the net case move is 651 → 456: ln(456/651) = ln(0.700461) = −0.356016; /13 = −0.0273858 → e^ = **0.9730/week**. For deaths, 365 → 245: ln(0.671233) = −0.398639; /13 = −0.0306645 → e^ = **0.9698/week**. (The 12-step readings from week 2: cases (456/569)^(1/12): ln(0.801406) = −0.221388, /12 = −0.018449 → **0.9817**; deaths (245/317)^(1/12): ln(0.772871) = −0.257643, /12 = −0.021470 → **0.9788**.)

**Trailing-7-day totals**, V(d) − V(d−7), computed only where both endpoints exist:

| ending | 11-08 | 11-09 | 11-10 | 11-11 | 11-12 | 11-13 | 11-14 |
|---|---|---|---|---|---|---|---|
| cases | 458 | *(11-02 absent)* | 446 | 456 | 451 | 438 | **456** |
| deaths | 228 | *(11-02 absent)* | 235 | 241 | 238 | 230 | **245** |

(e.g. 11-11: 11197 − 10741 = 456 and 5471 − 5230 = 241; 11-14: 11376 − 10920 = 456 and 5568 − 5323 = 245.) **The trace is flat, not falling**: the six available case readings span 438–458, mean (458+446+456+451+438+456)/6 = 2705/6 = **450.8**; the six death readings span 228–245, mean (228+235+241+238+230+245)/6 = 1417/6 = **236.2**. For cases the Sun–Sat figure (456) is now slightly *above* the in-week mean, the reverse of last week — i.e. the Sun–Sat alignment no longer brackets unusual days.

### 4.1 Day-of-week structure

Four weeks 2026-10-18 … 2026-11-14. Weeks 1, 2 and 4 are gap-free; week 3 has the 11-02 gap, so Mon and Tue are kept as a pair.

**Cases**, daily increments by weekday:

| weekday | wk1 (10-18) | wk2 (10-25) | wk3 (11-01) | wk4 (11-08) |
|---|---|---|---|---|
| Sun | 97 | 96 | 65 | **70** |
| Mon | 85 | 81 | *(136 Mon+Tue)* | 52 |
| Tue | 67 | 52 | — | 72 |
| Wed | 61 | 81 | 73 | 83 |
| Thu | 51 | 77 | 62 | 57 |
| Fri | 60 | 63 | 75 | 62 |
| Sat | 88 | 53 | 42 | 60 |
| **total** | **509** | **503** | **453** | **456** |

Totals check: wk4 70+52+72+83+57+62+60 = 456 ✔.

**Sunday-to-week-mean ratios:** 97/(509/7) = 1.3340; 96/(503/7) = 1.3360; 65/(453/7) = 1.0044; **70/(456/7) = 1.0746**. **Two consecutive weak Sundays now, not one.** I weight the two recent weeks 0.35 each and the two older weeks 0.15 each — the older pair predate the 11-02 missing-report episode and look like a different reporting cadence: 0.35 × 1.0746 + 0.35 × 1.0044 + 0.15 × 1.3360 + 0.15 × 1.3340 = 0.37611 + 0.35154 + 0.20040 + 0.20010 = **1.128**. Rounded **down** to **1.12**, because the four-week sequence 1.334, 1.336, 1.004, 1.075 is monotone-ish downward and the two relevant observations average 1.04.

**Consequence for the `+1` window.** 2026-11-15 … 2026-11-22 contains **two Sundays** and one each of Mon–Sat. Expected size = (seven weekday factors summing to 7) + (one extra Sunday = 1.12) = **8.12 day-equivalents**, i.e. 1.5% above the naive 8/7 = 1.1429 scaling (last round: 2.4%; the round before: 4.0%).

**Deaths**, same decomposition:

| weekday | wk1 | wk2 | wk3 | wk4 |
|---|---|---|---|---|
| Sun | 41 | 46 | 23 | **31** |
| Mon | 44 | 41 | *(72 Mon+Tue)* | 33 |
| Tue | 41 | 32 | — | 46 |
| Wed | 40 | 32 | 32 | 38 |
| Thu | 30 | 34 | 37 | 34 |
| Fri | 46 | 32 | 35 | 27 |
| Sat | 38 | 45 | 21 | 36 |
| **total** | **280** | **262** | **220** | **245** |

Checks: 41+44+41+40+30+46+38 = 280 ✔; 46+41+32+32+34+32+45 = 262 ✔; 23+72+32+37+35+21 = 220 ✔; 31+33+46+38+34+27+36 = 245 ✔.
Sunday ratios: 41/40 = 1.025; 46/37.429 = 1.229; 23/31.429 = 0.732; **31/35.000 = 0.886**. Same weights (0.35/0.35/0.15/0.15, newest two first): 0.35 × 0.886 + 0.35 × 0.732 + 0.15 × 1.229 + 0.15 × 1.025 = 0.31010 + 0.25620 + 0.18435 + 0.15375 = **0.904**; the unweighted four-week mean is 0.968. Use **0.95** (between the two, leaning recent but not fully). **+1 death window = 7.95 day-equivalents** — i.e. the two-Sunday window is costed at slightly *less* than eight plain days for deaths.

**Why this is not double-counting the trend.** The weekly totals used for λ₀ and λ_D are whole Sun–Sat weeks, day-of-week balanced by construction; the factor applies *only* to the one window that is not a whole number of weeks.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-11-14)

Endpoint-exact windows ending at the anchor (V(11-14) − V(11-14 − k)); all are whole-week and therefore day-of-week balanced.

| k (days) | window | new cases | per day |
|---|---|---|---|
| **28** | 10-18 → 11-14 | 11376 − 9455 = 1921 | **68.61** |
| **21** | 10-25 → 11-14 | 11376 − 9964 = 1412 | **67.24** |
| **14** | 11-01 → 11-14 | 11376 − 10467 = 909 | **64.93** |
| **7** | 11-08 → 11-14 | 11376 − 10920 = 456 | **65.14** |

The four-window recency-weighted blend (0.35/0.30/0.20/0.15) would give 0.35 × 65.14 + 0.30 × 64.93 + 0.20 × 67.24 + 0.15 × 68.61 = 22.799 + 19.479 + 13.448 + 10.292 = **66.02/day**. I again decline it: its 21- and 28-day windows still straddle the late-October step, and the construction that worked last round (log error +0.005) is the two-reading midpoint.

**λ₀ = 65.0 cases/day = 455.0/week at 2026-11-14.** Construction, two gap-immune readings of the current regime averaged, then averaged again with the two-week rate:

> (i) midpoint of the Sun–Sat anchor week **456** and the in-week trailing-7 mean **450.8** → (456 + 450.8)/2 = **453.4/week** (64.77/day);
> (ii) the 14-day rate, which now covers the whole post-step period: 909/2 = **454.5/week** (64.93/day);
> (i) and (ii) averaged: (453.4 + 454.5)/2 = **454.0/week** (64.85/day). Published **455/week = 65.0/day**, a +0.23% nudge upward.

The nudge is a named judgement call: the 21- and 28-day windows sit at 67.24 and 68.61/day, so a mean-reverting process (r₁ = −0.148, below) pulls the current level marginally *up* toward the longer average rather than down. Cross-check: λ₀ is 0.3% below the last Sun–Sat week, 0.1% above the 14-day rate, and 3.3% below the 21-day rate.

### 5.2 Growth: six structural estimates, plus the long trend

All on the Sun–Sat weekly totals. Natural logs used throughout: ln434 = 6.073045, ln477 = 6.167516, ln509 = 6.232448, ln503 = 6.220590, ln453 = 6.115886, ln456 = ln453 + ln(1.0066225) = 6.115886 + 0.006601 = **6.122487**.

- **6-week log-linear regression** on (434, 477, 509, 503, 453, 456), t = 0…5. Σln = 36.931972, mean = **6.1553287**; Σ(t−2.5)² = 17.5. Deviations −0.082284, +0.012187, +0.077119, +0.065261, −0.039443, −0.032842 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = +0.205709 − 0.018281 − 0.038560 + 0.032631 − 0.059164 − 0.082104 = **+0.040231**; slope = 0.040231/17.5 = **+0.00229891** → **1.0023**/week. *(Last round the same fit read 1.0072.)*
- **5-week regression** (477, 509, 503, 453, 456): mean 6.1717854; Σ(t−2)² = 10; Σ(t−2)·dev = +0.008539 − 0.060663 + 0 − 0.055899 − 0.098597 = −0.206620; slope −0.0206620 → **0.9796**/week.
- **4-week regression** (509, 503, 453, 456): mean 6.1728528; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = −0.089393 − 0.023869 − 0.028483 − 0.075549 = −0.217294; slope −0.0434588 → **0.9575**/week.
- **3-week regression** (503, 453, 456): mean 6.1529877; Σ(t−1)·dev = −0.067602 + 0 − 0.030501 = −0.098103; /2 → slope −0.0490515 → **0.9521**/week.
- **Fortnight blocks.** 10-18 → 10-31 (14 d): 10467 − 9455 = 1012. 11-01 → 11-14 (14 d): 11376 − 10467 = 909. Ratio 0.898221; ln = −0.107340; /2 → **0.9477**/week.
- **Three-week blocks.** 10-04 → 10-24 (21 d): 9964 − 8544 = 1420. 10-25 → 11-14 (21 d): 11376 − 9964 = 1412. Ratio 0.994366; ln = −0.005650; /3 → **0.9981**/week.
- **Four-week blocks.** 09-20 → 10-17 (28 d): 9455 − 7672 = 1783. 10-18 → 11-14 (28 d): 11376 − 9455 = 1921. Ratio 1.077398; ln = 0.074549; /4 → **1.0188**/week.
- **Long endpoint trends.** 13-step **0.9730**/week; 12-step **0.9817**/week.

**Regression residual sd.** Fitted = 6.1553287 + 0.00229891(t − 2.5); residuals −0.076536, +0.015636, +0.078269, +0.064112, −0.042891, −0.038589 (Σ ≈ 0 ✔); Σr² = 0.005858 + 0.000244 + 0.006126 + 0.004110 + 0.001840 + 0.001489 = **0.019667**; /4 = 0.00491684 → **s = 0.0701/week** (0.0663 last round). Slope SE = 0.0701/√17.5 = 0.0701/4.18330 = **0.016757**; t₄ = 2.776 → ±0.046517 → slope CI [−0.044218, +0.048816] → **weekly-ratio 95% CI [0.9567, 1.0500]**, straddling 1.0 as it did last round.

**Noise structure.** The thirteen week-to-week log changes are −0.134604, −0.076680, +0.066078, +0.056961, −0.233262, −0.178093, +0.188631, −0.094473, +0.094473, +0.064932, −0.011858, −0.104699, **+0.006601**. Mean = −0.356018/13 = **−0.0273858** (= the 13-step trend 0.9730 ✔). Σx² = 0.186533; Σ(x − mean)² = 0.186533 − 13 × 0.00074999 = 0.186533 − 0.009750 = **0.176784**; /12 → **innovation sd = 0.1214 per week** (0.1263 last round). Lag-1 autocovariance: Σ(x_t − m)(x_{t+1} − m) over twelve pairs = **−0.024142**; /12 = −0.0020118; variance (Σ(x−m)²/13) = 0.0135987 → **r₁ = −0.148**. Mean reversion is now a little stronger than last round's −0.120 — and the current week is itself the reversion it predicted.

**Synthesis.** Six structurally distinct estimates: 6-week fit 1.0023, 4-week fit 0.9575, 3-week fit 0.9521, fortnight blocks 0.9477, 3-week blocks 0.9981, 4-week blocks 1.0188. Simple mean = 5.8765/6 = **0.9794**; log-sd of the six = **0.0311**. Long trends **0.9730** (13-step) / **0.9817** (12-step). Momentum 456/453 = **1.0066**.

**Central call: 0.995 / 0.990 / 0.985 / 0.980 per week** (product 0.950869; geometric mean **0.9875**/week). Three judgement calls, each named:

1. **The structural estimates understate the forward level because the step is already in λ₀.** The 3- and 4-week fits (0.952, 0.958) and the fortnight blocks (0.948) all measure the one-off transition from the ~505/week late-October plateau to the ~455/week November level. That transition is *already* captured by anchoring λ₀ at 455/week rather than at a fitted average. Applying those slopes forward as well would double-count it. The cleanest read of the post-step regime is the only two post-step weeks — 453 and 456, a ratio of **1.0066**, i.e. flat.
2. **Why not flat, then?** Because both long endpoint trends are below 1 (0.9730 / 0.9817), the six-estimate structural mean is 0.9794, and the autumn as a whole has drifted down from 651 to 456. The geometric midpoints of the structural mean with the long trends are √(0.9794 × 0.9730) = √0.952958 = **0.9762** and √(0.9794 × 0.9817) = √0.961477 = **0.9805**. Those are the "take the backward-looking estimates seriously" corner. The published 0.9875 sits between flat (1.000) and that corner, nearer the middle, which is the honest expression of a series that has just gone flat after stepping down.
3. **Mild steepening across horizons (0.995 → 0.980) rather than a constant ratio.** The autumn trajectory is downward on every multi-week measure, and the further out the horizon the more weight the long trend deserves relative to the two-week flat reading. The steepening is small (the +4 ratio is 1.5 points below the +1 ratio) and strictly inside the slope CI. **No floor, end date, re-acceleration or epidemic end is imposed.**

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak (§1). I therefore cannot attribute the late-October step, the subsequent flattening, or the death rebound to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the level, the ratio path and the death:case ratio, and attributes it to nothing.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — a sharp upward break.** Weekly means (Sun–Sat): 10-18 … 10-24 = **1036.3**; 10-25 … 10-31 = 6070/6 = **1011.7** (10-25 blank); 11-01 … 11-07 = 6089/6 = **1014.8** (11-02 absent); **11-08 … 11-14 = (966 + 651 + 981 + 1676 + 1538 + 1055 + 1681)/7 = 8548/7 = 1221.1** — a gap-free seven-day mean, **+20.3%** on the preceding week and the highest of the outbreak. The last four days alone average (1676 + 1538 + 1055 + 1681)/4 = 5950/4 = **1487.5**, ~47% above the October plateau. Suspects enter isolation before being confirmed, discharged or dying, so **this is a live upside signal for confirmations in the +1/+2 windows** and the main reason I (a) do not project a decline steeper than ~1.25%/week and (b) widen the right tail (σ_R/σ_L 1.12 → 1.16). It is a *directional* input only: the column is visibly noisy (651 on 11-09, the lowest reading since early summer, three days before 1681), so no level is taken from it.

**`national_cumulative_recovered_cases`:** Sun–Sat weekly 10-25 → 10-31 = 2824 − 2670 = **154**; 11-01 → 11-07 = 2940 − 2824 = **116**; 11-08 → 11-14 = 3083 − 2940 = **143**. Recoveries lag confirmation by ~2–3 weeks, so this reflects late-October incidence, not the forecast window. The only forecast quantity derived from it is the resolved-outcome ratio in §6.3.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **102 days stale**. An unresolved investigation pool of that size against 11376 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, latest 2026-10-05 — unchanged for six rounds. This round the curated feed and the SitRep parser **agree** at the anchor (§1.1 note 1), which is the best provenance position of the last several rounds; that is one of the reasons the case base σ is trimmed.

### 5.4 Central path for cases

λ₀ = **65.0 cases/day** at 11-14; window ratios 0.995 (+1), 0.990 (+2), 0.985 (+3), 0.980 (+4) applied cumulatively to the mean daily rate of each window; the +1 window is costed at **8.12 day-equivalents** (§4.1) and +2…+4 at 7 each.

- daily rate +1 = 65.0 × 0.995 = **64.675**; **+1 (8 days, 11-15 … 11-22, two Sundays):** 64.675 × 8.12 = 525.16 → **525**
- daily rate +2 = 64.675 × 0.990 = **64.02825**; **+2 (7 days, 11-23 … 11-29):** 64.02825 × 7 = 448.20 → **448**
- daily rate +3 = 64.02825 × 0.985 = **63.06783**; **+3 (7 days, 11-30 … 12-06):** 63.06783 × 7 = 441.47 → **441**
- daily rate +4 = 63.06783 × 0.980 = **61.80647**; **+4 (7 days, 12-07 … 12-13):** 61.80647 × 7 = 432.65 → **433**

**Case medians (new): 525 / 448 / 441 / 433.** Total over the 29 days = **1847** (mean 63.69/day).
**Case medians (cumulative):** 11376 + 525 = **11901** → **12349** → **12790** → **13223**.

Cross-checks. The +1 median of 525 over 8 days is 65.6/day; its **weekly equivalent is 525 × 7/8.12 = 452.6**, i.e. essentially the last two observed weeks (453, 456) and just above the in-week trailing-7 mean (450.8). The whole 29-day path implies a fall from 453/week to 433/week — a 4.4% decline over four weeks, against a two-week observed move of +0.7%.

**Scenario bracket over the 29-day horizon:**

| scenario | new cases | cumulative at 12-13 |
|---|---|---|
| re-acceleration at the 4-week-block ratio 1.0188/week from λ₀ | ≈ 1960 | ≈ 13336 |
| flat at λ₀ = 65.0/day (DOW-weighted: 8.12 + 21 days) | 1898 | 13274 |
| **this forecast (0.995/0.99/0.985/0.98)** | **1847** | **13223** |
| decline at the 12-step trend 0.9817/week | ≈ 1836 | ≈ 13212 |
| decline at the 13-step trend 0.9730/week | ≈ 1806 | ≈ 13182 |
| the structural-mean/long-trend midpoint 0.9762/week compounded | ≈ 1817 | ≈ 13193 |

The median sits between "flat at λ₀" and the long-trend continuations, nearer the latter.

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone, on the Sun–Sat grid. **Each baseline's +1 value is multiplied by the naive 8/7 = 1.142857**, the convention my day-of-week weighting replaces.

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 12-13 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (456) | 521 | 456 | 456 | 456 | 1889 | 13265 |
| **B2** last week-on-week ratio (1.0066) continued from 456 | 525 | 462 | 465 | 468 | 1920 | 13296 |
| **B3** 6-week log-linear fit continued (fitted 473.9 at t = 5, × 1.0023/wk) | 543 | 476 | 477 | 478 | 1974 | 13350 |
| **B4** 4-week mean held constant (1921/4 = 480.25) | 549 | 480 | 480 | 480 | 1989 | 13365 |
| **this forecast** | **525** | **448** | **441** | **433** | **1847** | **13223** |

B3 arithmetic: fitted at t = 5 is e^(6.1553287 + 0.00229891 × 2.5) = e^6.1610760 = 473.94; one week on, 473.94 × 1.0023 = 475.03, × 8/7 = 542.9; then × 1.0023 successively → 476.12, 477.22, 478.32.

Why the published path should beat all four:

- **B1 is again the strongest baseline and I sit 2.2% below its total.** Its specific defects: (i) its level is a single Sun–Sat week, while λ₀ averages that week with the six in-week trailing-7 readings and the 14-day rate, roughly thirding the level variance; (ii) its +1 uses the naive 8/7 and therefore *over*-weights a window whose two Sundays are now running at ~1.04–1.07 × the week mean, not 1.33 (521 against my 525 — close, because the two corrections nearly cancel this round); (iii) it holds flat for 29 days while both long trends (0.973/0.982), the fortnight blocks (0.948) and the 3-/4-week fits (0.952/0.958) sit below 1.
- **B2** compounds a one-week ratio of 1.0066 — statistically indistinguishable from flat, but with r₁ = −0.148 the newest innovation is more likely to partly revert than to persist, and here reversion means *down*, since the preceding innovation was −0.105. B2 also ignores every multi-week measure below 1.
- **B3** is nearly flat in slope (1.0023) but anchored on a *fitted* 474/week that averages in the pre-step weeks (509, 503); it concedes about a third of the step and ends 127 cases above my path.
- **B4** is worse still: 480.25/week is the four-week mean, which gives the two pre-step weeks equal weight with the two post-step weeks.
- The published forecast is additionally **probabilistic**: all four baselines are points. The interval construction (§7) has contained the outturn in the 90% band fifteen rounds running, and the case median has averaged the 48.7th percentile over fourteen scored rounds.

The same four baselines for deaths are in §6.4.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

### 6.1 Level at the anchor

Windows ending 11-14 (all whole-week, DOW-balanced):

| k | window | new deaths | per day |
|---|---|---|---|
| **28** | 10-18 → 11-14 | 5568 − 4561 = 1007 | **35.96** |
| **21** | 10-25 → 11-14 | 5568 − 4841 = 727 | **34.62** |
| **14** | 11-01 → 11-14 | 5568 − 5103 = 465 | **33.21** |
| **7** | 11-08 → 11-14 | 5568 − 5323 = 245 | **35.00** |

The recency-weighted blend would give 0.35 × 35.00 + 0.30 × 33.21 + 0.20 × 34.62 + 0.15 × 35.96 = 12.250 + 9.963 + 6.924 + 5.394 = **34.53/day**.

**λ_D = 34.4 deaths/day = 240.8/week.** Construction, mirroring the case construction and then nudged up:

> (i) midpoint of the Sun–Sat anchor week **245** and the in-week trailing-7 mean **236.2** → **240.6/week** (34.37/day);
> (ii) the 14-day rate 465/2 = **232.5/week** (33.21/day);
> (i) and (ii) averaged: (240.6 + 232.5)/2 = **236.6/week** (33.79/day). Published **240.8/week = 34.4/day**, a +1.8% nudge upward.

The nudge is larger than the case nudge (+0.23%) and is a named judgement call resting on three things: (a) the 21- and 28-day death rates (34.62, 35.96/day) sit further above the 14-day rate than their case counterparts do; (b) the death series oscillates rather than trends — 280, 262, 220, 245, four-week mean 251.75/week = 35.96/day — so the 14-day rate is depressed by one trough week; (c) **last round's identical construction under-called deaths by +0.078 in logs** by treating a trough as a level (§3). The published 34.4/day is within 0.4% of the four-window blend (34.53), which is a useful independent check, and sits between the 14-day (33.21) and 7-day (35.00) readings.

Internal cross-check: λ_D/λ₀ = 34.4/65.0 = **0.5292**, which sits between the 28-day same-window death:case ratio (0.5242) and the 7-day (0.5373) — consistent by construction with §6.3.

### 6.2 Death growth

Logs used: ln222 = 5.402677, ln225 = 5.416100, ln280 = 5.634790, ln262 = 5.568345, ln220 = 5.393628, ln245 = 5.501258.

- **6-week log-linear regression** on (222, 225, 280, 262, 220, 245): Σ = 32.916798, mean **5.4861330**. Deviations −0.083456, −0.070033, +0.148657, +0.082212, −0.092505, +0.015125 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = +0.208640 + 0.105050 − 0.074329 + 0.041106 − 0.138758 + 0.037813 = **+0.179522**; slope = 0.179522/17.5 = **+0.01025840** → **1.0103**/week. Residuals −0.057810, −0.054645, +0.153786, +0.077083, −0.107893, −0.010521; Σr² = 0.003342 + 0.002986 + 0.023650 + 0.005942 + 0.011641 + 0.000111 = **0.047672**; /4 → **s = 0.1092/week** (0.1125 last round); slope SE = 0.1092/4.18330 = 0.026097, t₄ = 2.776 → ±0.072445 → ratio CI **[0.9397, 1.0873]**.
- **4-week regression** (280, 262, 220, 245): mean 5.5245053; Σ(t−1.5)·dev = −0.165427 − 0.021920 − 0.065439 − 0.034871 = −0.287657; /5 → slope −0.0575313 → **0.9441**/week.
- **3-week regression** (262, 220, 245): mean 5.4877437; Σ(t−1)·dev = −0.080601 + 0 + 0.013514 = −0.067087; /2 → slope −0.0335435 → **0.9670**/week.
- **Fortnight blocks.** 10-18 → 10-31: 5103 − 4561 = 542. 11-01 → 11-14: 5568 − 5103 = 465. Ratio 0.857934; ln = −0.153228; /2 → **0.9263**/week.
- **Three-week blocks.** 10-04 → 10-24: 4841 − 4114 = 727. 10-25 → 11-14: 5568 − 4841 = 727. Ratio exactly 1.000000 → **1.0000**/week.
- **Four-week blocks.** 09-20 → 10-17: 4561 − 3699 = 862. 10-18 → 11-14: 5568 − 4561 = 1007. Ratio 1.168213; ln = 0.155476; /4 → **1.0396**/week.
- **Long endpoint trends.** 13-step **0.9698**/week; 12-step **0.9788**/week.
- **Innovation sd.** The thirteen weekly log changes are −0.140996, −0.164191, −0.018763, +0.127833, −0.292136, −0.103379, +0.053025, +0.041387, +0.013424, +0.218690, −0.066444, −0.174674, **+0.107630**; mean −0.0306645; Σx² = 0.258601, Σ(x−m)² = 0.258601 − 13 × 0.00094031 = **0.246377**, /12 → **sd = 0.1433/week** (vs 0.1214 for cases; ratio **1.180**).

Six-estimate structural mean = (1.0103 + 0.9441 + 0.9670 + 0.9263 + 1.0000 + 1.0396)/6 = 5.8873/6 = **0.9812**; log-sd of the six = **0.0437** (vs 0.0311 for cases — the death estimates still disagree far more).

**Ratio path used for deaths: the same 0.995 / 0.99 / 0.985 / 0.98 as cases.** Named as a judgement call. The structural means are nearly identical (cases 0.9794, deaths 0.9812) and the long trends nearly identical (0.9730/0.9817 vs 0.9698/0.9788), so there is no evidential basis for giving deaths a different trajectory. Geometric midpoints for deaths: √(0.9812 × 0.9698) = √0.951567 = **0.9755**; √(0.9812 × 0.9788) = √0.960519 = **0.9801**. As with cases the published 0.9875 geometric mean sits above both, i.e. on the conservative (less-decline) side, which is the right side given that deaths just rebounded 11.4% and the suspect-isolation pipeline is filling. The death-specific excess volatility enters the **width** instead (§7.2, deaths σ = 1.14 × cases).

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 4841/9964 = 0.48585 (10-24) · 5103/10467 = 0.48753 (10-31) · 5323/10920 = 0.48746 (11-07) · **5568/11376 = 0.48945 (11-14)**. The flat reading of last round did not persist: the CFR resumed rising, +0.0020 this week.

**Same-window death:case ratio (Sun–Sat weeks):** 0.561, 0.557, 0.510, 0.469, 0.503, 0.475, 0.511, 0.447, 0.512, 0.472, 0.550, 0.521, 0.486, **0.537**. Aggregates ending at the anchor: 7-day 245/456 = **0.5373**; 14-day 465/909 = **0.5116**; 21-day 727/1412 = **0.5149**; 28-day 1007/1921 = **0.5242**.

Forward point estimate: the simple average of the four aggregates is (0.5373 + 0.5116 + 0.5149 + 0.5242)/4 = 2.0880/4 = **0.5220**; the λ_D/λ₀ check gives **0.5292**; the last four weekly ratios average (0.550 + 0.521 + 0.486 + 0.537)/4 = **0.5235**. I set the drifting ratio at **0.520 / 0.523 / 0.526 / 0.529**, starting just below the four-aggregate average and rising very gently, because (i) in a flat-to-declining case trend the contemporaneous ratio is mechanically pushed *up* by the case-to-death lag (this week's deaths draw partly on last week's case pool), and (ii) the one-week jump from 0.486 to 0.537 is itself a single noisy observation that should not be taken at face value. Working band [0.45, 0.60].

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.487, 0.473, 0.501, 0.533, 0.376, 0.428, 0.539, 0.465, 0.518, 0.587, 0.515, 0.437, **245/453 = 0.541**. Mean of thirteen = 6.4002/13 = **0.4923**; last five (0.518, 0.587, 0.515, 0.437, 0.541) → mean **0.5196**. Use **0.510** and down-weight it: the lagged series remains far noisier (range 0.376–0.587) than the same-window series (0.447–0.561), which says reported deaths in this series behave close to contemporaneously with confirmations.

**Resolved-outcome CFR (at the anchor):** 5568/(5568 + 3083) = 5568/8651 = **0.6436**. **Unresolved confirmed pool at 11-14 = 11376 − 5568 − 3083 = 2725 cases**, which at that eventual ratio alone owes **≈ 1754 further deaths** (2725 × 0.6436 = 1753.8). This is the capacity argument that keeps the lower bound on deaths well above zero and makes the upper tail physically available: weekly reported deaths are not supplied only by weekly new confirmations.

### 6.4 Central path for deaths — three methods, then a blend

- *(A) Same-window ratio, drifting 0.520 → 0.529, applied to the case medians.* 525 × 0.520 = **273.00**; 448 × 0.523 = **234.30**; 441 × 0.526 = **231.97**; 433 × 0.529 = **229.06**. Total = **968.33**.
- *(B) Direct death-series extrapolation* from λ_D = 34.4/day with the shared ratio path and the death DOW weight of 7.95 at +1. Daily rates 34.228, 33.8857, 33.3774, 32.7099. +1 = 34.228 × 7.95 = **272.11**; +2 = 33.8857 × 7 = **237.20**; +3 = 33.3774 × 7 = **233.64**; +4 = 32.7099 × 7 = **228.97**. Total **971.92**.
- *(C) Lagged ratio 0.510 on the case path shifted back one window.* +1 ← the 8-day case window one week earlier (11-08 … 11-15) = 456 observed + one Sunday at the current rate (64.675 × 1.12 = 72.4) ≈ **528.4** → 269.48; +2 ← the +1 window's weekly equivalent 452.6 → 230.83; +3 ← the +2 case median 448 → 228.48; +4 ← the +3 case median 441 → 224.91. Total **953.70**.

The three bracket 953.7–971.9 (a 1.9% spread). Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment):

+1 = (273.00 + 272.11 + 0.5 × 269.48)/2.5 = (273.00 + 272.11 + 134.74)/2.5 = 679.85/2.5 = **271.94 → 272**
+2 = (234.30 + 237.20 + 0.5 × 230.83)/2.5 = (234.30 + 237.20 + 115.42)/2.5 = 586.92/2.5 = **234.77 → 235**
+3 = (231.97 + 233.64 + 0.5 × 228.48)/2.5 = (231.97 + 233.64 + 114.24)/2.5 = 579.85/2.5 = **231.94 → 232**
+4 = (229.06 + 228.97 + 0.5 × 224.91)/2.5 = (229.06 + 228.97 + 112.46)/2.5 = 570.49/2.5 = **228.19 → 228**

**Death medians (new): 272 / 235 / 232 / 228** (total **967**). **Cumulative:** 5568 → **5840** → **6075** → **6307** → **6535**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 8 (7.95 d-equiv) | **272** | 34.0 | 5840 | 272/525 = 0.5181 | 5840/11901 = 0.4906 |
| +2 | 7 | **235** | 33.6 | 6075 | 235/448 = 0.5246 | 6075/12349 = 0.4919 |
| +3 | 7 | **232** | 33.1 | 6307 | 232/441 = 0.5261 | 6307/12790 = 0.4931 |
| +4 | 7 | **228** | 32.6 | 6535 | 228/433 = 0.5266 | 6535/13223 = 0.4942 |

Implied same-window ratios 0.518–0.527 sit between the 14/21-day aggregates (0.512/0.515) and the newest week (0.537). Implied cumulative CFR drifts from 0.48945 at the anchor to 0.4942 (+0.0012/week, just under the observed +0.0020 this week and above last round's assumed +0.0003) and stays far below the 0.6436 resolved-outcome ratio.

**Floor sanity:** the +1 median needs 34.0 deaths/day, against 35.00 over the last complete week, 33.21 over 14 days, 34.62 over 21 and 35.96 over 28 — i.e. "hold roughly the current level, concede a little". **Capacity sanity:** the whole 29-day median death total (967) is comfortably under the ~1754 owed by the unresolved pool alone (§6.3), so no path here requires newly reported cases to die.

**Death baselines**, with the +1 scaled by the naive × 8/7:

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 12-13 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (245) | 280 | 245 | 245 | 245 | 1015 | 6583 |
| **B2** last week-on-week ratio (1.1136) continued from 245 | 312 | 304 | 338 | 377 | 1331 | 6899 |
| **B3** 6-week fit continued (fitted 247.6 at t = 5, × 1.0103/wk) | 286 | 253 | 255 | 258 | 1052 | 6620 |
| **B4** 4-week mean held constant (1007/4 = 251.75) | 288 | 252 | 252 | 252 | 1044 | 6612 |
| **this forecast** | **272** | **235** | **232** | **228** | **967** | **6535** |

**B2** compounds a single +11.4% week to 377 deaths/week — above every week since mid-August — on one observation from a series with innovation sd 0.143 that has alternated −16%, +11% in consecutive weeks. **B3** continues a +1.0%/week slope whose own CI is [0.940, 1.087] and whose fitted level (248/week) averages in the 280 and 262 weeks. **B4** gives the two pre-step weeks equal weight with the two post-step weeks. **B1** is again the strongest and my total is 4.7% below it; the gap comes from λ_D (240.8/week) sitting below the single newest week (245) because the newest week is a rebound from a trough, plus the mild late fade. I accept a wider gap to B1 on deaths than on cases precisely because the death series oscillates and B1 inherits the full oscillation.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (realised level log errors have run +0.062, +0.099, +0.003, +0.041, −0.100, **+0.005** for cases) and whether the flat two weeks are a new plateau or a pause in a decline (case structural estimates span 0.948–1.019; regression CI [0.957, 1.050]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the window-specific component is large (innovation sd 0.121 cases / 0.143 deaths) and, per §5.2, is *negatively* autocorrelated at lag 1 (r₁ = −0.148), which argues against ρ = 1.

The practical consequence, stated explicitly: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = **1.000000**, √3.7/2 = **0.961769**, √8.1/3 = **0.948683**, √14.2/4 = **0.942072** for h = 1…4. Per-window one-sd spreads are close to equal (cases 525 × 0.165 = 86.6, 448 × 0.180 = 80.6, 441 × 0.197 = 86.9, 433 × 0.218 = 94.4; deaths 51.1, 48.2, 52.2, 56.8), so those four factors are used directly.

Worked example (cases, lo90): per-window deviations from the median are −117, −107, −114, −122; running sums −117, −224, −338, −460; shrunk by 1.000000/0.961769/0.948683/0.942072 → −117, −215.44 → −215, −320.65 → −321, −433.35 → −433; subtracted from the median cumulatives 11901, 12349, 12790, 13223 → **11784, 12134, 12469, 12790**. Every cumulative cell in the CSV is built this way (running sum of deviations, shrunk, rounded to the nearest integer, then applied to the median cumulative).

Worked example (deaths, hi90): deviations +107, +103, +113, +126; running sums +107, +210, +323, +449; shrunk → +107, +202, +306, +423; added to 5840, 6075, 6307, 6535 → **5947, 6277, 6613, 6958**.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations:

- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0701, n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (t = 2.5) to each horizon's window end: 11-22 is 8/7 week past t = 5, so k = 5 + 1.1429 − 2.5 = 3.6429, then 4.6429, 5.6429, 6.6429. √-factors √1.924976 = 1.387435, √2.398445 = 1.548691, √2.986201 = 1.728063, √3.688241 = 1.920479 → **0.0973, 0.1086, 0.1211, 0.1346**.
- *Variance decomposition.* Window-specific noise **0.128** (just above the 13-point estimate 0.1214, for estimation error; reduced to 0.124 at +1 because that window averages 8 days rather than 7); λ₀ level uncertainty **0.070** (realised case level log errors +0.062, +0.099, +0.003, +0.041, −0.100, +0.005 → rms = √(0.025360/6) = 0.0650, rounded up a little; **down from 0.080 last round**, because the level is no longer being re-based across a step and the latest error was +0.005); trend uncertainty **0.030/week** (between the slope SE 0.0168 and the 0.0311 log-sd of the six structural estimates) × weeks from anchor to window mid-point (0.643, 1.714, 2.714, 3.714) = 0.0193, 0.0514, 0.0814, 0.1114. Root-sum-square → √(0.015376 + 0.004900 + 0.000373) = **0.1437**; √(0.016384 + 0.004900 + 0.002642) = **0.1547**; **0.1671**; **0.1836**.

Midpoints 0.1205, 0.1317, 0.1441, 0.1591. I publish **cases base σ = 0.165 / 0.180 / 0.197 / 0.218**, i.e. ~**1.37 ×** the two routes' midpoint (last round 1.40 ×). The multiple is cut because: (i) fifteen rounds have produced **zero** 90%-band breaches against an expected 1.5 (P = 0.9¹⁵ = 0.206), weak but persistent evidence the far tails are generous; (ii) the proportion outside the central 50% band is now 8/14 against an expected 7, so the body no longer looks narrow; (iii) the anchor is corroborated by both the curated feed and the SitRep parser for the first time in several rounds (§1.1 note 1). The multiple is cut only modestly, and not further, because s is still a six-point, four-df estimate that has moved 0.1384 → 0.0863 → 0.0611 → 0.0663 → 0.0701 across five rounds, and because the series has demonstrated that it can move ±10–16% in a week.

**Base σ for deaths = 1.14 × cases: 0.188 / 0.205 / 0.225 / 0.249.** The multiplier rises from 1.12 because:

- the realised death level errors now run +0.219, −0.002, −0.174, **+0.078**, rms **0.1452**, against **0.0650** for cases — the level-uncertainty term for deaths is more than twice the case term;
- the death weekly innovation sd is 0.1433 against 0.1214 (ratio 1.180) and the death series has alternated +24%, −6%, −16%, +11% in four consecutive weeks;
- the six death structural estimates disagree far more than the case ones (log-sd 0.0437 vs 0.0311) and the death slope CI [0.9397, 1.0873] is ~1.6 × the width of the case CI [0.9567, 1.0500].
- Cross-check: route 1 for deaths (s = 0.1092) gives 0.1515/0.1691/0.1887/0.2097 and route 2 (window noise 0.140 at +1 / 0.145 at +2…+4, level uncertainty 0.105, trend 0.035/week) gives √(0.019600 + 0.011025 + 0.000506) = 0.1764, 0.1888, 0.2027, 0.2213. The published 0.188–0.249 sits ~1.07–1.13 × the higher of the two at every horizon — the same relationship last round used, so the step from 1.12 to 1.14 × cases comes from the inputs, not from a changed rule.

**Right skew widened: σ_L = 0.925926 × base, σ_R = 1.074074 × base (σ_R/σ_L = 1.16**, up from 1.12). The reason is specific and new: `national_suspected_cases_in_isolation` rose from a ~1015 weekly mean to **1221**, with the three highest readings of the outbreak in the last four days (§5.3). Suspects in isolation are the proximate feedstock for confirmations, so an occupancy surge is an asymmetric upside channel for the +1/+2 case windows (and, through the ~0.52 ratio, for deaths). It has no symmetric counterpart: there is no mechanism by which occupancy falling would subtract confirmations already made. The 95-day-stale 13,393-case investigation pool and the 07-22 dump precedent point the same way.

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.152778 | 0.177222 | 0.174074 | 0.201926 |
| +2 | 0.166667 | 0.193333 | 0.189815 | 0.220185 |
| +3 | 0.182407 | 0.211593 | 0.208333 | 0.241667 |
| +4 | 0.201852 | 0.234148 | 0.230556 | 0.267444 |

Why these, and why they grow:

1. **Trend direction is genuinely two-sided.** The case slope CI [0.9567, 1.0500] straddles 1.0; two of six structural estimates are above 1 and four below, but the two post-step weeks are flat; isolation occupancy has just broken upward. Whether the November level is a floor, a pause, or the start of a renewed decline is the central open question, and two flat weeks cannot resolve it.
2. **Both tails are open.** Upside: the isolation surge; the 102-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five entries in `outdated_INSP_reports.csv`); the 4-week block estimates above 1 for both metrics; r₁ = −0.148 implying the next innovation leans against the last. Downside: both long trends below 1 for both metrics; the fortnight blocks at 0.948 (cases) / 0.926 (deaths); the 3- and 4-week fits below 1.
3. **Growth with horizon.** Case `new` 90% widths run 295 → 275 → 298 → 325 in absolute counts; the +1 figure exceeds +2 only because its window is 8 days. **As a fraction of the median the sequence is strictly increasing: 0.562 → 0.614 → 0.676 → 0.751.** Death `new` 90% widths: 175 → 166 → 180 → 198; as fractions 0.643 → 0.706 → 0.776 → 0.868, likewise strictly increasing.

Worked example (+1 cases, median 525, σ_L = 0.152778, σ_R = 0.177222): lo90 = 525 × e^(−1.6449 × 0.152778) = 525 × e^(−0.251305) = 525 × 0.777785 = 408.3 → **408**; lo50 = 525 × e^(−0.762185 × 0.152778) = 525 × e^(−0.116445) = 525 × 0.890079 = 467.3 → **467**; hi50 = 525 × e^(+0.762185 × 0.177222) = 525 × e^(0.135078) = 525 × 1.144626 = 600.9 → **601**; hi90 = 525 × e^(1.6449 × 0.177222) = 525 × e^(0.291482) = 525 × 1.338410 = 702.7 → **703**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

Worked example (+1 deaths, median 272, σ_L = 0.174074, σ_R = 0.201926): lo90 = 272 × e^(−0.286335) = 272 × 0.751011 = 204.3 → **204**; median 272; hi90 = 272 × e^(0.331148) = 272 × 1.392566 = 378.8 → **379**.

### 7.3 Reading the bounds

- **+1 cases lo90 = 408** over 8 days = 51.0/day (weekly equivalent 408 × 7/8.12 = 352), 0.78 of λ₀ — below every weekly total since early July. The "the flat fortnight was a pause and the decline resumes hard" corner.
- **+1 cases hi90 = 703** over 8 days = 87.9/day (weekly equivalent 606), +35% on λ₀ and above every week since mid-August — the isolation-surge / backlog-release / report-revision corner, which r₁ = −0.148 and the 1221 occupancy mean both make live.
- **+4 cases lo90 = 311/week = 44.4/day**, −32% on λ₀: a sustained ≈0.91/week decline for four straight weeks.
- **+4 cases hi90 = 636/week = 90.9/day**, +40% on λ₀, above every week since mid-August.
- **+1 deaths lo90 = 204** over 8 days = 25.5/day — below every multi-day death rate since early July, but above the lowest single days (+19 on 09-25, +21 on 10-10 and 11-07). A genuine floor, kept well above zero by the ~1754 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 354/week = 50.6/day**, +47% on λ_D — the "deaths resume the late-October trajectory" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 6958 / hi90 cases 13914 = 0.5001; median 6535/13223 = 0.4942; lo90 6281/12790 = 0.4911. All near the ~0.52 incremental ratio blended with the 0.48945 anchor CFR, and far below the 0.6436 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 6958 − 5568 = **1390**, against ~1754 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 295, 275, 298, 325 · 50%: 134, 124, 134, 147
- cases cumulative — 90%: 295, 548, 824, 1124 · 50%: 134, 248, 372, 508
- deaths new — 90%: 175, 166, 180, 198 · 50%: 79, 75, 81, 89
- deaths cumulative — 90%: 175, 328, 494, 677 · 50%: 79, 148, 223, 305

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms purely because the +1 window is 8 days; per day and as a fraction of the median they increase monotonically (§7.2 point 3). The +4 cumulative 90% width for cases (1124) is below the arithmetic sum of the four `new` 90% widths (295 + 275 + 298 + 325 = 1193), as the ρ = 0.85 shrink requires; for deaths, 677 < 719.

Comparison with last round, like for like: +1 cases `new` 90% width moves 310 → 295 (both 8-day windows), and relative to a slightly smaller median it is 0.584 → 0.562 of the median, a ~4% relative narrowing; +4 cases `new` 90% width moves 327 → 325 in counts and 0.766 → 0.751 of the median. +1 deaths `new` 90% width moves 172 → 175 in counts and 0.659 → 0.643 of the median — the net of a 4% base trim, a σ-scaling step from 1.12× to 1.14×, and a larger median.

---

## 8. Key assumptions and limitations

1. **The central case path is a very mild fade from a level the data say is currently flat: weekly ratios 0.995 / 0.990 / 0.985 / 0.980** (geometric mean 0.9875). Evidence: Sun–Sat weekly case totals 651, 569, 527, 563, 596, 472, 395, 477, 434, 477, 509, 503, 453, **456**; long endpoint trends 0.9730 (13-step) / 0.9817 (12-step); a 6-week log-linear fit of 1.0023 with 95% CI [0.9567, 1.0500]; 4-week fit 0.9575, 3-week fit 0.9521, fortnight blocks 0.9477, 3-week blocks 0.9981, 4-week blocks 1.0188; six-estimate structural mean **0.9794**. The geometric midpoints of the structural mean with the two long trends are 0.9762 and 0.9805; the published 0.9875 deliberately sits between those and flat, because the backward-looking estimates measure a step that λ₀ has already absorbed (§5.2 point 1).
2. **λ₀ = 65.0 cases/day and λ_D = 34.4 deaths/day at 2026-11-14.** Cases: the midpoint of the Sun–Sat week (456) and the in-week trailing-7 mean (450.8) is 453.4/week; the 14-day rate is 454.5/week; their average 454.0 is nudged to 455 (65.0/day). Deaths: the same construction gives 236.6/week, nudged up 1.8% to 240.8/week (34.4/day) because the death 21/28-day rates sit well above the 14-day rate, the series oscillates rather than trends, and the identical construction under-called deaths by +0.078 in logs last round. **The four-window recency-weighted blend is again not used for the level**, but it is reported as a check (66.02 and 34.53/day).
3. **The `+1` bridging window is costed at 8.12 (cases) / 7.95 (deaths) day-equivalents, not 8 and not last round's 8.19/8.05.** 2026-11-15 … 2026-11-22 contains two Sundays. Sunday-to-week-mean ratios over the last four weeks are 1.334, 1.336, 1.004, **1.075** for cases and 1.025, 1.229, 0.732, **0.886** for deaths; weighting the two recent weeks 0.35 each and the two older 0.15 each gives 1.128 and 0.904, published as 1.12 and 0.95. **This remains the judgement most likely to be wrong**, but it is now supported by two consecutive weak Sundays rather than one, and the death factor is below 1 for the first time.
4. **2026-11-02 still has no row**, and 10-03, 10-07, 10-08 remain missing or blank. No value is interpolated across any of them; every weekly and multi-day figure is a gap-immune difference of two *observed* cumulative endpoints. The anchor week 11-08 … 11-14 is itself gap-free.
5. **The prior round scored ≈46th–48th percentile on cases and ≈59th–61st on deaths** (prior +1 target 2026-11-15, 7/8 days observed; observed 11-08 … 11-14 cases 456, deaths 245). Inside the 90% band for the fifteenth round running and inside the central 50% band on both metrics — the best-calibrated round so far. **What changed:** λ_D 32.7 → 34.4 (the main correction); ratio path 0.99/0.985/0.98/0.975 → 0.995/0.99/0.985/0.98; Sunday day-equivalents 8.19/8.05 → 8.12/7.95; death:case ratio 0.492–0.501 → 0.520–0.529; lagged ratio 0.490 → 0.510; case σ trimmed ~4%; death σ scaling 1.12× → 1.14×; skew 1.12 → 1.16. λ₀'s construction, the Sun–Sat alignment, φ, ρ and the three-method death blend are unchanged.
6. **The anti-whipsaw rule is retained and was vindicated.** The weekly case log-innovations have lag-1 autocorrelation **r₁ = −0.148** (thirteen observations), so a dip tends to be followed by a rebound — which is exactly what the 453 → 456 week was. The same logic now cuts the other way for deaths: the +11.4% death week is not extrapolated either, and λ_D sits 1.7% below it. This rests on thirteen data points and could itself be noise; it is applied only to keep the level between the newest week and the multi-week average, to reject momentum as the ratio, and to keep both tails open.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.520 → 0.529 on the case medians → 968.3; (B) direct death-series extrapolation at λ_D = 34.4/day → 971.9; (C) the 1-week-lagged ratio 0.510 on the case path shifted back one window → 953.7. Weighted 1/1/0.5 → **272 / 235 / 232 / 228**.
8. **The same-window death:case ratio rebounded to 0.537 and the cumulative CFR resumed rising** (0.48585 → 0.48753 → 0.48746 → **0.48945**). The forecast sits on 0.5181–0.5266, implying a CFR drift of +0.0012/week. Weekly deaths are not capped by weekly new cases: **2725 confirmed cases were unresolved at 11-14, owing ≈ 1754 further deaths** at the observed 0.6436 resolved-outcome ratio — well above the 967 the whole 29-day median path requires.
9. **Data quality is the best of recent rounds and is priced into width, not level.** The curated GitHub CSVs and the INSP SitRep parser (N°184) both reach 2026-11-14 and agree on cases (11376), deaths (5568), recovered (3083) and isolation (1681); the only `insp_fallback` gaps are the three suspected-case columns, none of which enters this forecast. No new curated-vs-parser conflict has been recorded since 2026-11-06 (a one-case difference).
10. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (1124 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1193) but far wider than a single window's.
11. **The +1 window is 8 days** (2026-11-15 … 2026-11-22) because the anchor is a Saturday; +2/+3/+4 are clean 7-day Mon–Sun weeks. `days_from_anchor` = 8 / 15 / 22 / 29. Every baseline comparison in §5.5 and §6.4 rescales its +1 value by the naive 8/7; my forecast uses the day-of-week weighting instead, and the difference is stated explicitly.
12. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) whether the November plateau is a floor, a pause, or the start of a renewed decline; (b) what drove the ~20% week-on-week jump in suspected cases in isolation, and in particular whether it reflects transmission, active case-finding, or an admission-policy change — the repository contains nothing that can distinguish these, so it is used only directionally and only in the right tail; (c) why Sunday reporting peaks weakened from ~1.33 to ~1.04; (d) why 2026-11-02 has no report; (e) anything about suspected cases or the investigation pool after 2026-08-04; (f) whether the death rebound reflects fatality, cohort timing, or reconciliation.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-11-15 … 2026-11-22) and clean **7-day** weeks at +2/+3/+4 (11-23…11-29, 11-30…12-06, 12-07…12-13); `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 318. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 11376 + (408, 428, 443, 456, 467, 479, 490, 501, 513, 525, 539, 554, 569, 584, 601, 619, 639, 665, 703) = (11784, 11804, 11819, 11832, 11843, 11855, 11866, 11877, 11889, 11901, 11915, 11930, 11945, 11960, 11977, 11995, 12015, 12041, 12079) ✔. Deaths: 5568 + (204, 216, 224, 232, 238, 245, 251, 258, 265, 272, 280, 289, 298, 307, 317, 328, 340, 356, 379) = (5772, 5784, 5792, 5800, 5806, 5813, 5819, 5826, 5833, 5840, 5848, 5857, 5866, 5875, 5885, 5896, 5908, 5924, 5947) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 11784 > 11376; the minimum death cumulative is 5772 > 5568. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 11784 → 12134 → 12469 → 12790; cases median 11901 → 12349 → 12790 → 13223; cases hi90 12079 → 12682 → 13293 → 13914; deaths lo90 5772 → 5949 → 6119 → 6281; deaths median 5840 → 6075 → 6307 → 6535; deaths hi90 5947 → 6277 → 6613 → 6958. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 11376 + 525 + 448 + 441 + 433 = **13223** ✔; deaths 5568 + 272 + 235 + 232 + 228 = **6535** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-22 / 11-29 / 12-06 / 12-13, all strictly after forecast_date 2026-11-17, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-11-10.csv` / `reasoning/2026-11-10_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
