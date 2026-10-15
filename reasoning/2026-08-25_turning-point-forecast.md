# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-25 (Tuesday; supplied by run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-08-25.csv` (80 data rows + header; 40 rows/country). No `_v2` suffix needed — `Glob forecasts/turning_points/*.csv` returned only `2026-07-28.csv`, `2026-08-04.csv`, `2026-08-11.csv`, `2026-08-18.csv`.
**Prior companion:** `reasoning/2026-08-18_turning-point-forecast.md` — used as a **prior to update, not to copy**.

> **Headline: the plateau the prior run predicted for +3/+4 appears to have arrived at +0 — and this time it survives the test that August's false turn failed.** The DRC case series now has **seven consecutive daily values with no missing SitRep (2026-08-15 → 08-21)**, of which 08-15/17/19/20 come from the authoritative INRB-UMIE mirror rather than a PDF-grid parse. Over that run incidence is **85.5 confirmed cases/day against 94.0/day in the preceding six days**, and the day-of-week-matched Mon–Fri comparison is **87.4 vs 92.4/day (r = −0.0079/day, Rt proxy 0.90)**. Deaths have softened harder (**45.3/day vs an adjusted 51.3/day, r ≈ −0.018/day**), but roughly half of that is the **recession of the death-backfill wave** (CFR climb halving from 0.214 to 0.110 pt/day), not transmission. `plateau` therefore becomes the modal single regime for DRC cases at +1/+2 and `peak_decline` rises steeply to +4. Two indicators cut the other way and keep `continued_trend`/`reacceleration` from collapsing: **isolation prevalence is up ~19 % (r ≈ +0.021/day)** and the **unresolved pool is still growing at +0.9 %/day**. Uganda's evidence base has *improved* for the first time in four runs: `total_persons_tested` moved **2482 → 3525 (+42 %)** with cases still 20 — zero positives on 1043 additional tests.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

`Glob data/**/*` returns exactly six files; all six were read, plus the newest prior companion.

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-deaths / suspects-in-isolation / suspects-under-investigation, daily, 2026-05-14 → **2026-08-22** (92 dated rows; **7 new rows** since the prior run: 08-16 → 08-22) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP/RDC SitReps → INRB-UMIE/BDBV2026-Data mirror). Mirror `latest_date` = **2026-08-20** for cases (**5375**), deaths (**2557**), recovered (**1167**), isolation (**737**). Suspected-cases and under-investigation mirrors still frozen at **2026-08-04** (270; 13393); suspected-deaths mirror still stale at **2026-07-11** (91). `insp_gap_fallbacks` documents direct PDF-grid parses for 08-16 (n°94), 08-18 (n°96), **08-21 (n°99)**, **08-22 (n°100)** plus the earlier 08-05/06/12/13/14 and July rows |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **byte-unchanged for a fourth consecutive run** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dashboard snapshots (2026-07-21, 2026-07-28). **One field has changed since the prior run:** `total_persons_tested` on the 07-28 row moved **2482 → 3525**. Everything else identical (cases 20, deaths 2, recoveries 18, admissions 0, active contacts 0, contacts completed 821 / listed 831, imported 15, local 5, alerts verified 594 / total 604, travellers screened 5465, inbound 2105, outbound 1714) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` still **2026-07-28** ("Tuesday, 28 July 2026"), `case_series_end` 2026-07-28, 66 rows, cases 20, **`latest_total_persons_tested` = 3525**. `dashboard_updated_relative` has moved "7 days ago" → "10 days ago" → "21 days ago" → **"Updated 28 days ago"** |
| `data/processed/outdated_INSP_reports.csv` | Still exactly 3 superseded SitReps (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19) — no new entries for a second consecutive run; in-repo proof the series *can* be retrospectively revised, but no revision is currently in flight |

**Source authority / reconciliation.** DRC has a single authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror (now through **2026-08-20**, all four core columns) and direct SitRep PDF-grid fallbacks. Per the "trust the more authoritative source" rule I **anchor on the mirror (08-20)** and use the two grid-parsed days (08-21, 08-22) only as corroboration. Where both exist they agree: last week's PDF parse of SitRep n°93 (08-15: 4945 / 2325 / 1040) has now been **backfilled by the mirror with identical values** — a clean retrospective validation of the fallback parser on the columns that matter. Uganda has one source (national dashboard). No aggregator is used; no weekly/daily mixing occurs — **every weekly figure below is a difference of the same daily cumulative column**; the two countries are never combined.

**Calendar / week-ending verification.** `numerical_data_uganda_metadata.json` gives **2026-07-28 = Tuesday**; 2026-08-25 is 28 days later and therefore also a **Tuesday**, consistent with the run context and with `dashboard_updated_relative` = "28 days ago". Sundays are 08-23, **08-30**, 09-06, 09-13, 09-20. The first Sunday week-ending **on/after forecast_date 2026-08-25** is **2026-08-30**.

**Horizons:** +1 = **2026-08-30**, +2 = **2026-09-06**, +3 = **2026-09-13**, +4 = **2026-09-20**.
`days_from_anchor`: DRC (anchor 2026-08-20) = **10 / 17 / 24 / 31**; Uganda (anchor 2026-07-28) = **33 / 40 / 47 / 54**.

---

## 2. Countries included / excluded

**Included — DRC.** Large, active transmission, now at/near its peak. **Anchor 2026-08-20 (mirror): 5375 cumulative confirmed cases, 2557 confirmed deaths, 1167 recovered, 737 suspects in isolation.**

**Included — Uganda.** **Anchor 2026-07-28: 20 cumulative confirmed cases, 2 deaths.** `local_cases` = 5 documents onward in-country transmission, so this is *not* a single imported/recovered case and is not excludable on that ground. But all 20 are resolved (18 recoveries + 2 deaths), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28. A **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is `reacceleration`.

**Excluded.** No third country appears anywhere under `data/processed/`, so there is no single imported/recovered case elsewhere to exclude on this run. Uganda's own 15 `imported_cases` are importations *into* an included country and are not grounds for exclusion (5 local cases followed them).

---

## 3. DRC — dynamics read, with arithmetic

All figures are differences of cumulative columns in `DRC_numerical_data_daily.csv`. Because the columns are cumulative, calendar gaps lose no counts provided both window endpoints exist.

### 3.0 Rows that must be repaired before any arithmetic

The grid parser mislabels columns on fallback days. Four rows in the new block need repair; all repairs are forced by monotonicity against **mirror-sourced** flanking values, so none of them is a free choice.

| Row (raw CSV) | Raw cells (cases / deaths / recovered) | Repaired reading | Why forced |
|---|---|---|---|
| 2026-08-16 (n°94) | 5021 / — / 1061 | cases 5021, recovered 1061, deaths missing | Both monotone between mirror 08-15 (4945 / 1040) and mirror 08-17 (5105 / 1091) |
| 2026-08-18 (n°96) | 5208 / — / **2476** | cases 5208, **deaths 2476**, recovered missing | Recovered was 1091 (08-17, mirror) and 1152 (08-19, mirror) — 2476 cannot be a recovery count. It interpolates deaths 2420 (08-17) → 2516 (08-19) exactly: +56, +40 |
| 2026-08-21 (n°99) | **2606** / — / **5458** | **cases 5458, deaths 2606**, recovered missing | Cases were 5375 at 08-20 (mirror) and cannot fall to 2606; 5458 gives +83. Deaths 2557 → 2606 gives +49 |
| 2026-08-22 (n°100) | **2642** / — / 1200 | **deaths 2642**, recovered 1200, **cases missing** | 2642 continues deaths 2606 → 2642 (+36); recovered 1167 (08-20) → 1200 (+33 over 2 d). No plausible reading makes 2642 a case count |

Carried forward unchanged from the prior run: the **2026-08-06 row is corrupt and excluded** (`5, 53, 3, 4, ·, 2` — cumulative cases cannot fall from 3973); **2026-08-05 is partial** (only investigations = 14673); **2026-08-07 is absent**; the **08-12 / 08-13 / 08-14** rows carry deaths in the recovered slot (**2184 / 2214 / 2272**) with 634 / 749 / 777 an unidentified third indicator. The now-available mirror death sequence 2128 (08-11) → 2325 (08-15) → 2420 (08-17) confirms that reading: 2184 / 2214 / 2272 interpolates it monotonically (+56, +30, +58, +53, then +95 over 2 d).

**Decisive data-quality point for this run.** The published SitRep numbers in `insp_gap_fallbacks` run **n°90 (08-12), 91 (08-13), 92 (08-14), 93 (08-15), 94 (08-16), 96 (08-18), 99 (08-21), 100 (08-22)** — implying 97 = 08-19 and 98 = 08-20 (both present via the mirror). **There is no publication gap anywhere in 08-12 → 08-22.** Contrast the 08-05 → 08-07 episode that generated last run's false decline. The parser mangles *labels*; it is not missing *reports*. Right-truncation therefore bites only on 08-22 cases (one day) and 08-16 deaths (one day).

**Anchor choice.** Mirror through **08-20** (cases 5375 / deaths 2557 / recovered 1167 / isolation 737). Every headline estimate below is computed twice — once mirror-only, once including the repaired 08-21/08-22 grid rows — and the two agree in sign and closely in magnitude.

### 3.1 Weekly new confirmed cases, Mon–Sun weeks

| Week (Mon–Sun) | Arithmetic | New confirmed cases | per day |
|---|---|---|---|
| W−6 06–12 Jul | 1963 − 1624 | 339 | 48.4 |
| W−5 13–19 Jul | 2423 − 1963 | 460 | 65.7 |
| W−4 20–26 Jul | 3262 − 2423 | **839 raw** | 119.9 raw; **78.3 excl. 07-22 dump** |
| W−3 27 Jul–02 Aug | 3802 − 3262 | 540 | 77.1 |
| W−2 03–09 Aug | 4381 − 3802 | 579 | 82.7 |
| **W−1 10–16 Aug (complete)** | 5021 − 4381 | **640** | **91.4** |
| **W0 17–21 Aug (Mon–Fri, 5 of 7 d)** | 5458 − 5021 | **437** | **87.4** |

Sum check: 460 + 839 + 540 + 579 + 640 + 437 = 3495 = 5458 − 1963 ✓
The 2026-07-22 dump (+369 cases, +236 deaths in one day against neighbours of 50–125 and 32–51) is handled as before by working in per-day rates **excluding** that day: non-07-22 increments in W−4 were 50, 63, 68, 102, 125, 62 → 470/6 = **78.3/day**.

**The key new evidence — the daily run 08-15 → 08-21, gapless, no dump, no collapse.**
Increments: **+76, +84, +103, +82, +85, +83** = **513 over 6 days = 85.5/day**. max/min = 103/76 = **1.36**, the *tightest* 6-day dispersion of the outbreak. The preceding six days (08-09 → 08-15) were **+68, +117, +99, +62, +116, +102 = 564 = 94.0/day**, dispersion 117/62 = 1.89.

So the level has come off ~9 % *and* the noise has collapsed. That is the signature of a curve settling onto a plateau, not of a reporting artifact (artifacts widen dispersion; this narrowed it).

**Mirror-only version of the same comparison** (touches no PDF-grid row):
08-15 → 08-20 = 5375 − 4945 = **430 over 5 d = 86.0/day**; 08-10 → 08-15 = 4945 − 4449 = **496 over 5 d = 99.2/day**. Ratio 0.867.

### 3.2 Growth rate, doubling/halving time, Rt proxy — cases (14-day generation time)

- **Day-of-week-matched Mon–Fri (my primary estimate; both runs complete and gapless):** 08-17→08-21 = **87.4/day** vs 08-10→08-14 = (68+117+99+62+116)/5 = 462/5 = **92.4/day**. Ratio **0.946** over 7 d → r = ln(0.946)/7 = −0.0555/7 = **−0.0079 /day** → halving time ln2/0.0079 = **87.7 d**; Rt ≈ exp(−0.0079 × 14) = **0.89**
- **Six-day blocks (includes repaired 08-21):** 85.5 / 94.0 = **0.910** over 6 d → r = ln(0.910)/6 = −0.0943/6 = **−0.0157 /day**; halving **44.1 d**; Rt ≈ **0.80**
- **Mirror-only five-day blocks:** 86.0 / 99.2 = **0.867** over 5 d → r = ln(0.867)/5 = −0.1428/5 = **−0.0286 /day**; Rt ≈ **0.67**. Steepest of the three; the shortest window and hence the noisiest, so it sets the pessimistic end of the range, not the central estimate.
- **Trailing-7 series (overlapping windows, cumulative differences):** →08-16 = 640/7 = **91.4**; →08-17 = (5105−4449)/7 = **93.7**; →08-18 = (5208−4566)/7 = **91.7**; →08-19 = (5290−4665)/7 = **89.3**; →08-20 = (5375−4727)/7 = **92.6**; →08-21 = (5458−4843)/7 = **87.9**. Log-linear slope over those six points (Σ(t−t̄)(y−ȳ) = −0.1287, Σ(t−t̄)² = 17.5) = **−0.00735 /day**. Independent confirmation of the primary estimate to within 0.0006/day.
- **Artifact-corrected two-week comparison.** Raw: 08-08→08-21 = 1249/13 = 96.1/day vs 07-26→08-08 = 947/13 = 72.8/day (ratio 1.320, r = +0.0214/day) — but the later block owns the +172 catch-up of 08-09 that is *accrual owed to* the earlier block's 08-05→08-07 hole. Moving the excess over a normal day (172 − 85 = **87**) back: later (1249 − 87)/13 = **89.4/day**, earlier (947 + 87)/13 = **79.5/day** → ratio **1.124** over 13 d → r = 0.1169/13 = **+0.0090 /day**; Td **77.0 d**; Rt ≈ **1.13**
- **3-week span:** W0 87.4 vs W−3 77.1 → ratio 1.134 over 21 d → r = 0.1258/21 = **+0.0060 /day**; Td **115.5 d**; Rt ≈ **1.09**
- **4-week span:** 87.4 vs W−4 excl. dump 78.3 → ratio 1.116 over 28 d → r = 0.1098/28 = **+0.0039 /day**; Td **176.8 d**; Rt ≈ **1.06**
- **30-day cumulative (2536 on 07-21 → 5375 on 08-20):** ratio 2.119 → r = 0.7509/30 = **+0.0250 /day**, Td 27.7 d — retained only as the slowest-moving estimator; a cumulative ratio structurally lags incidence and is the *least* informative about a turn.

**Read: DRC cases have crossed from slow growth into a plateau at ~85–92 confirmed cases/day.** The rate sequence is **48.4 → 65.7 → 78.3 → 77.1 → 82.7 → 91.4 → 87.4**. Windows of 1 week give r between **−0.008 and −0.029 /day** (Rt 0.67–0.89); windows of 2–4 weeks still give **+0.004 to +0.009 /day** (Rt 1.06–1.13). The short and long windows now straddle zero — the definition of an inflection.

**Second-derivative check (the prior run's central argument, now updated).** Weekly log-ratios: ln(1.358) = **0.306**, ln(1.192) = **0.176**, ln(0.985) = **−0.015**, ln(1.073) = **0.070**, ln(1.105) = **0.100**, ln(0.956) = **−0.045**. As daily r: **+0.044, +0.025, −0.002, +0.010, +0.014, −0.006**. The prior run projected the zero-crossing "in roughly 3–5 weeks"; the sixth value is negative, so on this evidence **it arrived immediately**. Two of the last three weekly log-ratios are ≤ 0.10 and the newest is below zero. Caveat kept explicit: a −4.5 % week-over-week step is roughly **1 standard deviation** of this series' weekly noise, so one negative reading is suggestive, not decisive — which is exactly why `continued_trend` stays at 0.35 at +1 rather than collapsing.

### 3.3 Growth rate, doubling/halving time — deaths

| Week (Mon–Sun) | Arithmetic | New confirmed deaths | per day |
|---|---|---|---|
| W−6 06–12 Jul | 719 − 521 | 198 | 28.3 |
| W−5 13–19 Jul | 967 − 719 | 248 | 35.4 |
| W−4 20–26 Jul | 1437 − 967 | 470 raw | **39.0 excl. 07-22** (234/6) |
| W−3 27 Jul–02 Aug | 1707 − 1437 | 270 | 38.6 |
| W−2 03–09 Aug | 2011 − 1707 | 304 | 43.4 |
| **W−1 10–16 Aug** | 2372* − 2011 | **361** | **51.6** |
| **W0 17–22 Aug (6 of 7 d)** | 2642 − 2372* | **270** | **45.0** |

*08-16 deaths are missing (SitRep n°94 yielded only cases + recovered); interpolated from mirror 08-15 = 2325 and mirror 08-17 = 2420 → **2372**. The interpolation is used only for the Mon–Sun table; every estimate below avoids it.

Daily death increments over the new block: 08-15→17 **+95 over 2 d (47.5/day)**, 17→18 **+56**, 18→19 **+40**, 19→20 **+41**, 20→21 **+49**, 21→22 **+36**.

- **Interpolation-free 7-day comparison:** 08-15 → 08-22 = 2642 − 2325 = **317/7 = 45.3/day**; 08-08 → 08-15 = 2325 − 1916 = 409/7 = 58.4/day, but that window owns the +95 death catch-up of 08-09, so remove its excess over a normal day (95 − 45 = **50**): adjusted **359/7 = 51.3/day**. Ratio 45.3/51.3 = **0.883** over 7 d → r = ln(0.883)/7 = −0.1244/7 = **−0.0178 /day**; halving **38.9 d**; Rt-equiv ≈ exp(−0.249) = **0.78**
- **Mirror-only five-day blocks:** 08-15 → 08-20 = 2557 − 2325 = **232/5 = 46.4/day** vs 08-10 → 08-15 = 2325 − 2061 = **264/5 = 52.8/day**. Ratio 0.879 over 5 d → r = **−0.0258 /day**; Rt-equiv **0.70**
- **Trailing-7 death series:** →08-09 = **43.4**; →08-11 = (2128−1801)/7 = **46.7**; →08-17 = (2420−2061)/7 = **51.3**; →08-18 = (2476−2128)/7 = **49.7**; →08-19 = (2516−2184)/7 = **47.4**; →08-20 = (2557−2214)/7 = **49.0**; →08-21 = (2606−2272)/7 = **47.7**; →08-22 = (2642−2325)/7 = **45.3**. Log-linear slope over the last six (Σ products = −0.357, Σ(t−t̄)² = 17.5) = **−0.0204 /day**; halving **34.0 d**; Rt-equiv **0.75**
- **Artifact-corrected 2-week:** 08-08→08-22 = 726/14 = 51.9/day vs 07-25→08-08 = 511/14 = 36.5/day; shifting the 50-death catch-up excess back → later 676/14 = **48.3**, earlier 561/14 = **40.1** → ratio 1.204 over 14 d → r = 0.1857/14 = **+0.0133 /day**; Rt-equiv **1.20**
- **3-week:** 45.0 vs 38.6 → 1.166 over 21 d → r = 0.1535/21 = **+0.0073 /day**; Rt-equiv **1.11**
- **4-week:** 45.0 vs 39.0 → 1.154 over 28 d → r = 0.1432/28 = **+0.0051 /day**; Rt-equiv **1.07**
- **30-day cumulative:** 2557 (08-20) / 1033 (07-21) = 2.475 → r = 0.9064/30 = **+0.0302 /day**

**Read: deaths have softened *harder* than cases in the last week (−0.018 to −0.026 /day vs −0.008 to −0.029 /day for cases) while still showing +0.005 to +0.013 /day over 2–4 weeks.** Sequence 28.3 → 35.4 → 39.0 → 38.6 → 43.4 → 51.6 → 45.0. The prior run's death-side acceleration (+0.173 weekly log-ratio for W−1) was real; it has now reversed to **−0.137**. Whether that reversal is transmission or bookkeeping is the central death-side question, addressed next.

### 3.4 Corroborating series (semi-independent of the confirmed-case count)

- **Apparent CFR among confirmed — the death-backfill gauge.** 1707/3802 = **44.90 %** (08-02) → 1916/4209 = **45.52 %** (08-08) → 2128/4566 = **46.61 %** (08-11) → 2325/4945 = **47.02 %** (08-15) → 2420/5105 = **47.40 %** (08-17) → 2516/5290 = **47.56 %** (08-19) → 2557/5375 = **47.57 %** (08-20) → 2606/5458 = **47.75 %** (08-21). Climb rate: 08-15 → 08-20 = 0.55 pt / 5 d = **0.110 pt/day**, versus 08-08 → 08-15 = 1.50 pt / 7 d = **0.214 pt/day**. **The CFR climb has exactly halved.** Two implications, pulling opposite ways: (i) the backfill wave is receding, so a material part of the death-side "decline" is the *withdrawal of catch-up*, not fewer deaths — an artifact that mimics a turn; (ii) CFR is *still* climbing, so deaths are still outpacing cases proportionally. Quantifying (ii): at a stable 47.57 % CFR, 86.0 cases/day would imply 40.9 deaths/day; observed is **46.4/day**, i.e. **~5.5 deaths/day of residual excess** still in the pipe. More of that can unwind — a further downward push on deaths that is administrative rather than epidemiological.
- **Isolation prevalence** (`national_suspected_cases_in_isolation`; a stock, hence a prevalence proxy; mirror now runs to 08-20): 570 (08-11), **730 (08-15), 782 (08-17), 837 (08-19), 737 (08-20)**. Four-point means to suppress the well-documented noise: 08-08→08-11 = (595+704+716+570)/4 = **646.25**; 08-15→08-20 = (730+782+837+737)/4 = **771.5**. Ratio **1.194** over a ~8.25-day gap between window centres → r = ln(1.194)/8.25 = 0.1773/8.25 = **+0.0215 /day**. **This reverses the prior run's −0.0105/day and cuts directly against a genuine downturn:** the suspect pipeline is *expanding* ~2 %/day while confirmations flatten. Two readings I cannot separate in-repo — genuine ongoing transmission pressure feeding isolation, or lengthening isolation stays / bed expansion. Either way it is the single strongest argument against `peak_decline` at short horizons and is why `reacceleration` holds a 0.11–0.14 floor.
- **Unresolved pool** (cases − deaths − recovered): 1580 (08-15) → 1594 (08-17) → 1622 (08-19) → **1651 (08-20)**. Growth 1651/1580 = 1.0449 over 5 d → r = ln(1.0449)/5 = **+0.0088 /day (+0.9 %/day)**, essentially the same as the prior week's +1.1 %/day. At ~47.6 % apparent CFR this pool implies roughly **0.476 × 1651 ≈ 786 further deaths** already committed regardless of new infections. **Deaths cannot durably decline while this pool grows** unless the CFR falls or the recent dip is administrative. This is the strongest single argument for death `continued_trend` at +1 and for capping death `peak_decline` below the case value.
- **Recoveries:** 1040 (08-15) → 1061, 1091, 1152, **1167 (08-20)** = +127 over 5 d = **25.4/day**, down from 30.3/day the prior week; 1200 at 08-22 gives 160 over 7 d = **22.9/day**. Recovered share 1167/5375 = **21.7 %** (was 21.0 %). Case resolution has slowed slightly — mildly against the "response is winning" story.
- **Investigation volume** (`national_suspected_cases_under_investigation`): mirror still frozen at **13393 (08-04)**; the last observed value anywhere is **14673 (08-05)**, now **20 days stale**. The effort/yield decoupling test remains **retired**. What survives is the *level*: a ~14,700-deep backlog remains available for conversion into confirmations — a live `reacceleration` artifact channel that I cannot monitor.
- **Suspected-case columns remain unusable.** `national_cumulative_suspected_cases` is non-monotone (…340 → 275 → 301 → 270) so despite its name it is a periodic count — **no test-positivity series is derivable for DRC**. `national_cumulative_suspected_deaths` is stale at 2026-07-11.

### 3.5 Confounder assessment — DRC

1. **Does this week's turn fail last week's test? No — and that is the crux.** The rule adopted at 2026-08-18 was: *a turn is not scored as a turn unless it survives a complete, gapless reporting week.* The 08-05→08-07 false decline had a partial SitRep, a corrupt one and an absent one inside the window. This flattening has **SitReps n°90–100 with no number missing**, **seven consecutive daily case values**, and **four of the six governing endpoints (08-15, 08-17, 08-19, 08-20) sourced from the authoritative mirror rather than a grid parse**. It also *narrowed* dispersion (1.36 vs 1.89), whereas reporting artifacts widen it. I therefore accept the inflection as genuine — while noting it is a **plateau at a high level (~86/day, only ~9 % off the peak week)**, not a decline.
2. **Death backfill recession is the dominant death-side confounder.** CFR climb halved (0.214 → 0.110 pt/day) and ~5.5 deaths/day of residual excess remain. Roughly half the death-side softening is plausibly the withdrawal of catch-up. This simultaneously (a) discounts the credibility of a genuine death-curve peak, and (b) means a *further* administrative unwind could print as `plateau`/`peak_decline` with no transmission change. It also leaves the reverse channel open: a reconciliation dump (two precedents — 07-22 **+236**, 08-09 **+95**) would print as `reacceleration`. Hence death `reacceleration` is held at **0.12–0.14**, slightly *above* the case value.
3. **Persistent column mislabelling by the grid parser** — now on 08-06 (corrupt), 08-12/13/14, 08-18, 08-21, 08-22. Every repair in §3.0 is forced by monotonicity against mirror values, and every headline estimate is computed mirror-only as well. Residual risk: 08-22 cases are simply **absent**, so my case anchor cannot be pushed past 08-20 and the newest case datum is 3 days behind a 5-day-old forecast date.
4. **Isolation prevalence has flipped sign and now argues against my central read** (§3.4). I treat this as the principal reason not to push `peak_decline` high at +1 (0.16) and not to let `reacceleration` fall below 0.11. Honest statement: my two remaining semi-independent checks now **disagree** — the unresolved pool and isolation stock both say "not turning", the CFR gauge says "part of the death turn is bookkeeping", and only the case curve itself says "turning".
5. **A ~14,700-deep investigation backlog remains an unmonitorable `reacceleration` channel**, with two demonstrated dumps in five weeks (07-22 +369 cases; 08-09 +172) and three superseded SitReps on file.
6. **No onset-date curve, no health-zone breakdown, no tests-performed series, no narrative text.** I cannot distinguish intensification in existing zones from extension into new ones, nor convert reporting-date to onset-date counts. Onset curves typically turn 1–2 weeks *before* reporting curves, which — if the reporting curve has just turned — means the onset curve may have turned in early August and the true state may already be `peak_decline`. That argues my +3/+4 `peak_decline` (0.29/0.35) could still be too low. Conversely, extension into a new health zone is invisible here until it prints as `reacceleration`.

### 3.6 Framing: what "now" is, and what therefore counts as change

This is the largest structural choice in the DRC numbers and it is finely balanced this week. I set:

> **Anchor regime = the established month-long slow growth, r ≈ +0.004 to +0.009 /day (Rt proxy 1.06–1.13), with the most recent gapless week at ~86–87 cases/day and r ≈ −0.008 /day — i.e. the plateau is arriving but is one week old and not yet confirmed.**

**Why the established multi-week trend, not the newest week, is the reference.** Adopting a fresh one-week signal as the new baseline is precisely the error that falsified the 2026-08-11 run. Treating a 1-sd weekly step as the new regime would (a) make `plateau` definitionally degenerate with `continued_trend`, and (b) invite a second whipsaw. So `continued_trend` means *the slow-growth path of the last month reasserts itself*, and `plateau` means *the flattening consolidates and holds* — a genuine, distinct, and now highly probable change.

Endpoint bands used to classify each horizon (trailing-7 daily confirmed-case rate and its slope, measured over a gapless week):

| Regime | Operational band at the horizon |
|---|---|
| `continued_trend` | the month-long slow growth persists: sustained r roughly in (+0.005, +0.025)/day; trailing-7 creeping up through ~95–130/day; includes the case where this week's flattening proves a blip |
| `plateau` | growth **stalls**: |r| ≤ ~0.006 /day sustained, trailing-7 pinned in ~75–100/day — a stalled epidemic with persistent chains, a genuine and distinct Ebola state |
| `peak_decline` | clear peak passed then sustained decline: trailing-7 below ~70/day and falling, r < ~−0.012 /day, surviving a complete gapless reporting week |
| `reacceleration` | sustained r > ~+0.025 /day (trailing-7 > ~115/day), whether from renewed transmission, geographic extension, or a backlog conversion printing as a surge |

**Stated sensitivity, not buried.** If a reader instead scores the anchor as *already* flat (Rt ≈ 0.89, my primary one-week estimate), then most of my `plateau` mass reclassifies as `continued_trend` and DRC `any_substantial_change` falls by roughly **0.20–0.25** at every horizon. If a reader scores the anchor at the steeper mirror-only one-week estimate (Rt 0.67), `peak_decline` rises by ~0.05–0.10 at the expense of `plateau`. The **sum** `plateau + peak_decline` (0.52 / 0.58 / 0.60 / 0.63 on cases) is far more robust than either component alone, and the split `plateau` vs `continued_trend` is the least robust part of the allocation.

### 3.7 Balance of forces — DRC

**Toward a stall (`plateau`) — the modal call:** a gapless, mirror-anchored, day-of-week-matched week-over-week decline of −5.4 % (87.4 vs 92.4/day, r = −0.0079/day, Rt 0.89); a trailing-7 log-linear slope of −0.0074/day that independently reproduces it; dispersion collapsing to 1.36; six weekly log-ratios decaying 0.306 → 0.176 → −0.015 → 0.070 → 0.100 → **−0.045**, i.e. the growth rate has fallen roughly six-fold in six weeks and has now crossed zero; 5375 confirmed cases implying meaningful susceptible depletion and behaviour change in the index health zones; three months of accumulated response effort. Multi-chain Ebola epidemics in insecure, mobile settings characteristically decelerate onto a floor and *sit there* rather than collapsing — and Bundibugyo virus has **no licensed vaccine or therapeutic** (Ervebo and the licensed mAbs are Zaire-specific; a qualitative judgement, explicitly **not** an in-repo number), so the abrupt ring-vaccination-driven collapses of recent EBOV outbreaks are unavailable. That mechanism lengthens expected plateaus and specifically suppresses *fast* declines.

**Toward continued slow growth (`continued_trend`):** a −4.5 % weekly log-ratio is ~1 sd of this series' noise, so one negative reading may be noise; the 2-, 3- and 4-week windows are all still **positive** (+0.009, +0.006, +0.004/day, Rt 1.06–1.13); the isolation stock has **risen ~19 % (r = +0.021/day)**, indicating an expanding suspect pipeline that historically precedes more confirmations; the unresolved pool is still growing at +0.9 %/day; recoveries have *slowed* (30.3 → 25.4/day); and the newest case datum is 08-20, five days before forecast_date.

**Toward `peak_decline`:** the second-derivative argument run one step further than a plateau; the mirror-only 5-day estimate (r = −0.029/day, Rt 0.67) if taken at face value; and the unverifiable-but-real possibility that the onset-date curve turned in early August, 1–2 weeks ahead of this reporting-date turn. Opposed by the level (86/day is only 9 % off peak — a long way from the <70/day band), by the rising isolation stock, and by the growing unresolved pool. Hence 0.16 at +1 rising to 0.35 at +4, where lead time allows a genuine turn to consolidate and survive a complete week.

**Toward `reacceleration`:** a ~14,700 convertible investigation backlog whose monitoring column has been frozen 20 days; two documented dumps in five weeks; isolation prevalence up 2 %/day; renewed geographic extension that the repo cannot rule out; and, on the death side, an active backfill-reconciliation channel with two precedents.

**Resulting DRC-cases allocation.** `plateau` **0.36 → 0.35 → 0.31 → 0.28`: the modal single regime at +1/+2, because the endpoint state most consistent with a curve that has just crossed r = 0 at a high level is *still being at that level*; it then *decays* across horizons as mass migrates into `peak_decline`, since a plateau held for five straight weeks is less likely than one that resolves. `continued_trend` **0.35 → 0.30 → 0.28 → 0.26**: co-modal at +1, honouring the 1-sd noise caveat, the still-positive 2–4-week windows and the rising isolation stock; eroding with lead time. `peak_decline` **0.16 → 0.23 → 0.29 → 0.35**: the largest change-regime by +4, but deliberately restrained at +1 because 86/day must fall ~20 % to enter the band and must do so through a gapless week. `reacceleration` **0.13 → 0.12 → 0.12 → 0.11**: mildly *decaying* with horizon — its channels are artifactual and geographic and do not strengthen with lead time, while the plateau/decline dynamic increasingly crowds them out. `any_substantial_change` **0.65 / 0.70 / 0.72 / 0.74**.

**DRC deaths** carry uniformly **lower** change probability than cases at the same horizon (**0.57 / 0.64 / 0.68 / 0.71** vs **0.65 / 0.70 / 0.72 / 0.74**). The gap is narrower than in previous runs — normally the case-to-death lag makes the death curve much stickier, but here the death curve has *already* turned, and turned harder. What keeps deaths below cases anyway: (i) the **1651**-case unresolved pool, growing at +0.9 %/day, commits ~786 further deaths and mechanically resists a sustained death decline; (ii) roughly half the observed death softening is the **recession of backfill** rather than transmission, so it is less likely to represent a durable regime; (iii) the 2–4-week death windows remain positive (+0.005 to +0.013/day). Death `peak_decline` is pushed later and kept smaller (**0.13 → 0.19 → 0.25 → 0.31**) — a genuine death-curve peak requires the pool to stop growing first, which it has not. Death `plateau` is *higher* than the case value at +2 (0.32 vs 0.35 — comparable) and peaks mid-horizon, reflecting that a CFR-driven unwind lands the death curve flat rather than falling. Death `reacceleration` is held **slightly above cases at 0.12–0.14** because deaths carry an extra artifact channel (backfill/CFR reconciliation dumps: two precedents) that cases do not — while total death change stays below total case change at every horizon.

---

## 4. Uganda — dynamics read, with arithmetic

### 4.0 The first new Uganda information in four runs

`numerical_data_uganda_cases.csv` still ends 2026-07-28 with 66 rows and the header date is still 2026-07-28 ("Updated **28 days ago**"). But **one field has moved**: `total_persons_tested` on the 07-28 snapshot row went **2482 → 3525** (+**1043**, +42.0 %), and `numerical_data_uganda_metadata.json` carries `latest_total_persons_tested` = **3525**. Since the pipeline re-stamps live API values onto the `dashboard_as_of_date` row, the same row's `cumulative_confirmed_cases` = **20** and `cumulative_deaths` = **2** are also live-ish, i.e. approximately current as of this run rather than 28 days stale.

**This is the single most useful new Uganda datum since 2026-07-28** and it cuts *toward* quiescence:
- **Positivity on the increment: 0 new confirmed / 1043 additional tests = 0.00 %.**
- **Cumulative positivity: 20/3525 = 0.57 %**, down from 20/2482 = **0.81 %** — positivity **falling** while testing volume rises 42 %.

Falling positivity on rising test volume is the signature of a genuinely interrupted chain, not of a detection failure. It substantially weakens (though does not eliminate) the "effectively unmonitored" concern whose trigger fired last week. Caveat retained: I cannot date the +1043 tests, and the possibility that 3525 is a retrospective correction rather than new testing cannot be excluded in-repo.

### 4.1 Cases

Cumulative = 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days** in the dated series, and the live cumulative of 20 implies the zero run continues to ~forecast_date. Weekly new cases: week ending 06-21 = 20 − 19 = **1**; every Mon–Sun week from 22 Jun through 23 Aug = **0**.

r is not estimable from a run of zeros. **Elapsed-time arithmetic, which needs no dashboard refresh:** last case confirmed **2026-06-21**; forecast_date 2026-08-25 is 9 (remainder of June) + 31 (July) + 25 = **65 days** later. At a ~14-day generation interval that is 65/14 = **4.6 generation intervals** with no descendant, consistent with in-country **Rt ≈ 0**. It is **44 days beyond** the maximum ~21-day incubation period and **23 days past** the 42-day two-incubation-period clock from last confirmation (which expired 2026-08-02).

Corroborating snapshot indicators: `active_contacts_under_follow_up` = **0**; contacts completed 821 / listed 831 = **98.8 %** cleared; `current_admissions` = **0**; alerts verified 594 / total 604 = **98.3 %** worked; 18 recoveries + 2 deaths = 20 = **all cases resolved**. **Read: quiescent; the chain is interrupted.**

A formal end-of-outbreak declaration inside the window would be **administrative, not a curve-shape change**, and is scored `continued_trend`.

### 4.2 Deaths

`cumulative_deaths` = **2** against 20 cases (CFR 2/20 = **10 %**) and 18 recoveries — **zero unresolved cases** that could yield a further death. A new Uganda death requires a new infection first, then a further ~1–3 weeks. **Read: flat with no pipeline whatsoever.**

### 4.3 Confounders — Uganda

- **Header date frozen 28 days, but the apparatus is demonstrably not dormant.** The +1043 tests partially retire last week's "treat the anchor as effectively unmonitored" trigger. I therefore do **not** widen `reacceleration` further this week despite the 7 extra days of lead; I widen it only in step with lead time.
- **Trailing zeros are still not proof of absence.** With active contacts wound down to 0 and 98.8 % of contacts discharged, the *contact-tracing* apparatus that produced June's zeros is much less active; 3525 cumulative tests is still a modest denominator. A low-level missed chain would be harder to see than in June. This is the main reason `reacceleration` is not floored near zero.
- **Importation hazard: level high, but no longer *rising*.** 15 of 20 Uganda cases were imported (local:imported = 5:15) and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) shows substantial cross-border movement. DRC's cumulative burden grew 4945 (08-15) → **5375 (08-20)** and is running at ~86 cases/day — high, so importation pressure through the window remains **substantial**, but DRC incidence has **stopped accelerating** (§3.2), so the pressure is roughly **steady** rather than increasing as I judged last week. Net effect on Uganda `reacceleration`: a small step *down* per unit lead time, offset by longer leads (33–54 days vs 26–47).
- **Definitional care at exactly zero.** `plateau` ("levelled off relative to now") is near-degenerate with `continued_trend` at zero, so I reserve it for a distinct real state: **sporadic low-level non-zero incidence** — an isolated importation or two establishing a flat non-zero floor without sustained onward transmission. `peak_decline` is near-impossible below zero (a small cluster stamped out within the window nets to `plateau` under the endpoint rule), so it is held at a **0.01** floor rather than 0.00.
- **Anchor staleness in lead terms.** `days_from_anchor` runs **33–54 days** for Uganda versus 10–31 for DRC; a newly detected Uganda case could already exist unpublished at forecast_date.

### 4.4 Balance of forces — Uganda

Quiescence dominates more firmly than last week: 0 active contacts, 0 admissions, all 20 cases resolved, **65 days ≈ 4.6 generation intervals** since the last confirmation, 98.8 % of contacts through 21-day follow-up, the 42-day clock expired 23 days ago, and now **0 positives on 1043 additional tests with cumulative positivity falling 0.81 % → 0.57 %**. `continued_trend` is strongly modal at **0.89 / 0.87 / 0.85 / 0.83`. Compared **per unit lead time** with last week (0.88 at lead 26, 0.86 at lead 33 → now 0.89 at lead 33, 0.87 at lead 40) this is *higher* confidence: the new negative-test evidence and the 7 extra days of elapsed quiescence together more than offset the longer leads.

The only meaningful change channel is `reacceleration` (**0.06 / 0.07 / 0.09 / 0.10**), and it remains almost entirely **exogenous**: re-importation from a high-incidence DRC epidemic across a busy border, plus reduced contact-tracing sensitivity. It stays modest because importation of a *case* is considerably more likely than **renewed sustained transmission**, and only the latter qualifies. `plateau` gets **0.04–0.06** (the sporadic-importation floor), `peak_decline` **0.01**.

**Uganda deaths** are held strictly and substantially below cases (**0.03 / 0.05 / 0.07 / 0.09** vs 0.11 / 0.13 / 0.15 / 0.17): with **zero unresolved cases**, a death-curve change needs a new infection *plus* the 1–3-week case-to-death lag, which consumes most of even the 33-day +1 lead. Hence death `reacceleration` starts at 0.01 and reaches only 0.06 by +4.

---

## 5. Leading indicators to watch (would move this forecast most)

1. **Whether the complete Mon–Sun week 24–30 Aug prints gaplessly, and at what rate.** This is the decisive test of the plateau call. Trailing-7 settling in the **80–95/day** band ⇒ `plateau` confirmed; shift mass out of `continued_trend`. Below **~70/day** for 5+ days with no missing SitRep ⇒ move decisively to `peak_decline`. Above **~110/day** ⇒ the flattening was noise; return mass to `continued_trend`/`reacceleration`. Any single day > ~250 is a reconciliation dump, **not** a turn.
2. **Whether 08-22 cases are recovered and whether the parser's column mislabelling is repaired.** The case anchor could not be pushed past 08-20 this run. If the mirror backfills 08-21/08-22 and confirms 5458 / ~5540, the plateau read strengthens; if 5458 is a mis-parse, my six-day 85.5/day estimate is unreliable and only the mirror-only 86.0/day survives.
3. **Isolation prevalence (`national_suspected_cases_in_isolation`, 737 at 08-20, now rising at +2.1 %/day).** This is the indicator that most contradicts my central read. A sustained move **above ~850** ⇒ expanding suspect pipeline ⇒ shift mass from `plateau`/`peak_decline` to `continued_trend`/`reacceleration`. A fall back **below ~650** ⇒ the pipeline is draining and `peak_decline` should rise at +2/+3.
4. **Apparent CFR (47.6 %, climb halving to 0.110 pt/day) and the ~5.5 deaths/day residual excess.** Continued flattening of the CFR climb toward 0 ⇒ the backfill wave is finished, the death curve becomes a clean transmission signal, and its −0.018/day should be taken at face value ⇒ raise death `peak_decline`. A renewed steep climb ⇒ more backfill in the pipe ⇒ discount death-side signals in both directions and raise death `reacceleration`.
5. **Unresolved pool (1651, still growing +0.9 %/day).** The pool must **stop growing** before any genuine death-curve peak is possible. A pool that flattens or falls at the next run is the single best early warning and would justify raising death `peak_decline` at +2/+3 by ~0.05–0.08.
6. **The frozen columns: `national_suspected_cases_under_investigation` (last 14673 at 08-05, now 20 days stale) and `national_cumulative_suspected_cases` (last 08-04).** If the mirror resumes these, the effort/yield decoupling test — the strongest artifact-vs-reality discriminator available — becomes usable again. Flattening confirmations *accompanied* by flattening investigations means declining effort, not declining transmission.
7. **Weekly log-ratio trajectory.** The series 0.306 → 0.176 → −0.015 → 0.070 → 0.100 → **−0.045** is my main plateau argument. A **second consecutive negative** value would consolidate the inflection and justify moving ~0.05–0.10 from `plateau` into `peak_decline`. A return above **+0.10** would falsify the turn, as happened to the 2026-08-11 run.
8. **Recoveries (25.4/day, down from 30.3) and recovered share (21.7 %).** Continued slowing argues clinical capacity is strained, mildly against `peak_decline`.
9. **Further entries in `outdated_INSP_reports.csv`** (still 3 for a second run) and any new mirror gaps.
10. **Uganda: any non-zero `new_confirmed_cases`; `total_persons_tested` continuing past 3525; `active_contacts_under_follow_up` off 0; `dashboard_as_of_date` advancing past 2026-07-28.** One new case ⇒ move mass from `continued_trend` to `plateau`; a second-generation *local* case ⇒ move decisively to `reacceleration`. Tests continuing to rise with cases held at 20 ⇒ lower `reacceleration` further; tests freezing again at 3525 ⇒ re-fire the "unmonitored" concern.

---

## 6. Prior-vs-now delta (what changed and why)

| Cell | Prior (2026-08-18) | Now (2026-08-25) | Driver |
|---|---|---|---|
| DRC anchor | 2026-08-15, 4945 / 2325 (grid parse of n°93) | **2026-08-20, 5375 / 2557 (authoritative mirror)** | Mirror advanced 08-11 → 08-20 and backfilled 08-15 with values identical to last week's parse |
| DRC case regime | "slow growth, ~94/day, r +0.009/day (2–3 wk), Rt 1.13–1.29" | **"plateau arriving: ~86–87/day, r −0.008/day over the last gapless week (Rt 0.89), still +0.004 to +0.009/day over 2–4 wk"** | Gapless 08-15→08-21 run at 85.5/day; Mon–Fri-matched 87.4 vs 92.4; trailing-7 slope −0.0074/day; sixth weekly log-ratio negative (−0.045) |
| DRC cases `plateau` | 0.19 / 0.24 / 0.26 / 0.27 | **0.36 / 0.35 / 0.31 / 0.28** | The predicted zero-crossing arrived ~3 weeks early and survives the gapless-week test the August false turn failed; now *decays* across horizons as mass migrates to `peak_decline` |
| DRC cases `peak_decline` | 0.09 / 0.15 / 0.20 / 0.24 | **0.16 / 0.23 / 0.29 / 0.35** | An inflection is now *measured*, not projected; but the level (86/day, 9 % off peak) plus rising isolation stock keep +1 restrained |
| DRC cases `continued_trend` | 0.53 / 0.44 / 0.38 / 0.34 | **0.35 / 0.30 / 0.28 / 0.26** | Growth reference undercut by a gapless mirror-anchored week; floor held by 1-sd weekly noise, still-positive 2–4-week windows and isolation stock +2.1 %/day |
| DRC cases `reacceleration` | 0.19 / 0.17 / 0.16 / 0.15 | **0.13 / 0.12 / 0.12 / 0.11** | Latest step is now *negative*, so a step-up must clear a bigger gap; backlog and geographic channels unchanged |
| DRC cases `any_substantial_change` | 0.47 / 0.56 / 0.62 / 0.66 | **0.65 / 0.70 / 0.72 / 0.74** | Wholesale recomposition plus a genuinely higher level: the curve is visibly at an inflection |
| DRC deaths `any_substantial_change` | 0.40 / 0.49 / 0.56 / 0.61 | **0.57 / 0.64 / 0.68 / 0.71** | Death weekly log-ratio flipped +0.173 → **−0.137**; but ~half is backfill recession (CFR climb 0.214 → 0.110 pt/day) and the pool still grows +0.9 %/day, so it stays below cases |
| Uganda cases | 0.12 / 0.14 / 0.16 / 0.18 (leads 26–47) | **0.11 / 0.13 / 0.15 / 0.17** (leads 33–54) | **Lower per unit lead:** first new Uganda evidence in 4 runs — 0 positives on +1043 tests, positivity 0.81 % → 0.57 %, 65 days ≈ 4.6 generations; DRC importation pressure high but no longer rising |
| Uganda deaths | 0.04 / 0.06 / 0.07 / 0.09 | **0.03 / 0.05 / 0.07 / 0.09** | Same drivers; still zero unresolved cases ⇒ no death pipeline at all |

**Methodological note.** The gapless-week rule adopted last run is what makes this week's call defensible rather than a third whipsaw: the August false turn had a partial, a corrupt and an absent SitRep inside its window; this inflection has an unbroken SitRep run n°90–100 and four of six governing endpoints from the authoritative mirror. The rule is being *applied*, not abandoned.

---

## 7. Key uncertainties

- **Whether one week is enough.** A −4.5 % week-over-week log-ratio is ~1 sd of this series' weekly noise. The 2026-08-11 run was falsified for calling a turn on thinner evidence; this run's evidence is materially better (gapless, mirror-anchored, day-of-week matched, dispersion-narrowing) but a single negative weekly reading can still be noise. This is why `continued_trend` at +1 is 0.35 and not 0.20.
- **My two remaining semi-independent checks disagree with my central read.** Isolation prevalence is up 19 % (r = +0.021/day) and the unresolved pool is up 4.5 % over 5 days — both say "not turning" — while the case curve says "turning". I cannot adjudicate this in-repo. If isolation is the truer signal, `plateau`/`peak_decline` are collectively ~0.10–0.15 too high.
- **How much of the death softening is backfill.** The CFR climb halved but has not stopped, and ~5.5 deaths/day of residual excess remains. If most of the death dip is administrative, the true death Rt is nearer the case Rt and death `peak_decline` is overstated; if the backfill is genuinely finished, death `peak_decline` at +2/+3 is understated.
- **Which reference regime "now" is** (§3.6). Scoring the anchor as the established month-long growth (my choice) versus the newest flat week moves DRC `any_substantial_change` by roughly **0.20–0.25** at every horizon. This is the largest single judgement in the forecast and is stated rather than buried. The `plateau + peak_decline` sum is the robust quantity.
- **`plateau` versus `continued_trend` boundary.** With the anchor straddling r = 0, "stall" and "slow growth continues" are separated by ~0.01/day in r — less than the measurement noise. Their **sum** (0.71 / 0.65 / 0.59 / 0.54 on cases) is far more robust than either alone.
- **The case anchor is 5 days behind forecast_date** because 08-21 needed repair and 08-22 cases are absent entirely. A plateau that has already broken in either direction on 08-22–08-24 would be invisible here.
- **No onset-date curve, no geographic granularity, no tests-performed series, and no DRC positivity series** (the suspected-case column is a non-monotone periodic count). Onset curves typically turn 1–2 weeks before reporting curves, so the true state may already be `peak_decline` and my +3/+4 values too low. Conversely, extension into a new health zone is invisible until it prints as `reacceleration`.
- **Uganda's dated series is four runs stale** even though a live field moved. If the 3525 is a retrospective correction rather than new testing, my confidence gain this week is illusory and 0.83–0.89 `continued_trend` is somewhat overconfident.
- **Uganda's expired 42-day clock.** A formal declaration inside the window may remove Uganda from scope on future runs; that is administrative, not a regime change, and is scored `continued_trend` here.

---

## 8. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 16 cells: DRC cases 0.35+0.65, 0.30+0.70, 0.28+0.72, 0.26+0.74; DRC deaths 0.43+0.57, 0.36+0.64, 0.32+0.68, 0.29+0.71; Uganda cases 0.89+0.11, 0.87+0.13, 0.85+0.15, 0.83+0.17; Uganda deaths 0.97+0.03, 0.95+0.05, 0.93+0.07, 0.91+0.09. **All = 1.00 ✓**
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: DRC cases 0.36+0.16+0.13=0.65, 0.35+0.23+0.12=0.70, 0.31+0.29+0.12=0.72, 0.28+0.35+0.11=0.74 ✓; DRC deaths 0.30+0.13+0.14=0.57, 0.32+0.19+0.13=0.64, 0.30+0.25+0.13=0.68, 0.28+0.31+0.12=0.71 ✓; Uganda cases 0.04+0.01+0.06=0.11, 0.05+0.01+0.07=0.13, 0.05+0.01+0.09=0.15, 0.06+0.01+0.10=0.17 ✓; Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.02=0.05, 0.02+0.01+0.04=0.07, 0.02+0.01+0.06=0.09 ✓
- **Deaths change ≤ cases change at each horizon:** DRC 0.57≤0.65, 0.64≤0.70, 0.68≤0.72, 0.71≤0.74 ✓; Uganda 0.03≤0.11, 0.05≤0.13, 0.07≤0.15, 0.09≤0.17 ✓
- All probabilities in [0,1]; **no 0.00 and no 1.00 anywhere** ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; **no monotonicity imposed** — DRC `plateau` *declines* across horizons for both cases (0.36→0.28) and deaths (peaks at 0.32 at +2 then falls to 0.28), and `reacceleration` declines for both metrics, while `peak_decline` rises ✓
- Row count: 2 metrics × 5 events × 4 horizons = **40 per country** × 2 countries = **80 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Anchors and leads: DRC **2026-08-20** (5375 cases / 2557 deaths, INRB-UMIE mirror), `days_from_anchor` 10/17/24/31; Uganda **2026-07-28** (20 cases / 2 deaths), 33/40/47/54 ✓
- Horizon week-endings are Sundays (verified from `dashboard_as_of_text` "Tuesday, 28 July 2026" ⇒ 2026-08-25 is a Tuesday, corroborated by `dashboard_updated_relative` "Updated 28 days ago"): **2026-08-30 / 09-06 / 09-13 / 09-20**, all on/after forecast_date ✓
- **Excluded / repaired rows flagged (§3.0):** 2026-08-06 corrupt and excluded; 2026-08-05 partial; 2026-08-07 absent; deaths↔recovered mislabelling repaired on 08-12/13/14 and 08-18; cases↔deaths mislabelling repaired on 08-21; 08-22 cases absent. Every headline estimate additionally computed **mirror-only** (08-10/08-11/08-15/08-17/08-19/08-20), which touches none of the repaired rows, and agrees in sign ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `reasoning/2026-08-18_turning-point-forecast.md`. The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §3.7 ✓
