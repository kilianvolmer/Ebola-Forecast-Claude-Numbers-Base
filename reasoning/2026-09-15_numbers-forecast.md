# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-15 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-09-15.csv`
**Prior companion:** `reasoning/2026-09-08_numbers-forecast.md` + `forecasts/numbers/2026-09-08.csv` (used as a prior and scored in §3, not copied).

**Headline: the DRC plateau has tilted very slightly upward, and deaths have stopped falling.** The series now runs unbroken to **2026-09-12**. Saturday-weekly new confirmed cases over the last four weeks are **569 / 527 / 563 / 596** — the trough (527) is now two weeks behind and the level has drifted up to ~85–87/day. Weekly new deaths went **317 / 269 / 264 → 300**, reversing the four-week decline that drove last week's death path. A six-week log-linear fit on cases gives **0.998/week** (CI [0.960, 1.037]) — statistically indistinguishable from flat — while the last three weeks alone give **1.063/week**. Central path this week: **λ₀ = 86 cases/day** with weekly ratios **1.02 / 1.01 / 0.99 / 0.98**, i.e. an essentially flat curve with a mild near-term tilt up, rolling over gently. No turning point is imposed because nothing in the data supports one.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-09-12** (114 data rows); also recovered and suspected-in-isolation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now run to **2026-09-10** (`downloaded_this_run: false`, `used_local_cache: false`) with `latest_value` cases **7022**, deaths **3398**, recovered **1671**, isolation **837**. Suspected cases / under-investigation still stop at **2026-08-04** (270; 13393); suspected deaths at 2026-07-11 (91). The two freshest combined-CSV rows come from **SitRep parser fallbacks**: `insp_gap_fallbacks` 2026-09-11 (SitRep N°120, cases 7113 / deaths 3437, only two grid indicators) and `insp_fallback` = `insp_gap_fallbacks` 2026-09-12 (SitRep N°121, cases 7200 / deaths 3475 / **recovered "7"**, three grid indicators). `insp_parser_preferred_overrides` still give 08-08 = 4294/1960 and 08-25 = 5713/2744 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows; series end unchanged for a **seventh** week). Last non-zero day = **2026-06-21** (+1 → cumulative 20); all 37 days 06-22 → 07-28 are `0` (read directly, rows 40–67) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and 2026-07-28 — **byte-unchanged for a second week** (still only `total_persons_tested` 2482 → 3525 differing) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_as_of_text = "Tuesday, 28 July 2026"`, `case_series_end = 2026-07-28`, `case_series_rows = 66`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 3525`, **`dashboard_updated_relative = "Updated 49 days ago"`** (42 → 49 since last week) |
| `data/processed/outdated_INSP_reports.csv` | Housekeeping only; no numbers used |
| `forecasts/numbers/2026-09-08.csv` | Prior forecast, scored in §3 |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Absent from the repo**, so the curated series is inspected via the metadata `latest_date`/`latest_value` fields plus the merged combined CSV |

Still **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text). Every number below is arithmetic on the two numeric series. Sole authority per country — INSP (the DRC national MoH institute) for DRC, Uganda MoH dashboard for Uganda — so there are no inter-organisation conflicts to reconcile; the within-INSP conflicts recorded in the metadata (`github_parser_conflicts`, all resolved `github_retained`; `insp_parser_preferred_overrides` for 08-08 and 08-25) are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `..._confirmed_deaths` for DRC; `cumulative_confirmed_cases` / `cumulative_deaths` for Uganda). Suspected cases/deaths are **not** included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large epidemic, reported cases on a flat-to-slightly-rising plateau) and Uganda (cross-border chain: 15 imported + **5 local** cases, i.e. a genuine transmission chain, not medevac-only; contained-but-not-closed, so it still counts).

**Week-ending verification.** 2026 is not a leap year; cumulative day-of-year: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243. So July d = 181 + d, Sept d = 243 + d, Oct d = 273 + d.

The independent weekday fix is `dashboard_as_of_text = "Tuesday, 28 July 2026"` → **doy 209 is a Tuesday**. Everything else follows by doy subtraction mod 7:

- 2026-09-12 → doy 255; 255 − 209 = 46; 46 mod 7 = 4 → Tue + 4 = **Saturday** (DRC anchor).
- 2026-09-15 → doy 258; 49; 49 mod 7 = 0 → **Tuesday**. *(The run context labelled today a Monday; the in-repo weekday evidence makes it a Tuesday. This does not affect the forecast — only the Sunday week-endings matter, and they are unchanged either way.)*
- 2026-09-20 → doy 263; 54; 54 mod 7 = 5 → Tue + 5 = **Sunday** ✔
- 2026-09-27 → doy 270; 61 mod 7 = 5 → **Sunday** ✔
- 2026-10-04 → doy 277; 68 mod 7 = 5 → **Sunday** ✔
- 2026-10-11 → doy 284; 75 mod 7 = 5 → **Sunday** ✔
- 2026-09-13 (doy 256; 47 mod 7 = 5) is also a Sunday but is **before** forecast_date, so it drops out; it was last week's +1 and is scored in §3.

Next four **Sunday** week-endings on/after forecast_date: **2026-09-20, 09-27, 10-04, 10-11**.

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-09-12** | **7200** | **3475** | `DRC_numerical_data_daily.csv` last row = `insp_fallback`/`insp_gap_fallbacks` SitRep N°121 (parser). Cross-checked against the curated GitHub series at 09-10 (7022 / 3398) plus the two parser days: 09-11 +91/+38 and 09-12 +87/+38 — both squarely inside the observed daily range |
| Uganda | **2026-07-28** | **20** | **2** | Uganda snapshot CSV row 2026-07-28 + cases CSV last row + metadata |

**Anchor caveat (new this week).** Unlike last week, the anchor row is **not** covered by the curated series — the curated files stop at 09-10 and were **not re-downloaded this run**. 09-11 and 09-12 come from the SitRep PDF parser, and the 09-12 row carries `national_cumulative_recovered_cases: "7"`, which is plainly a mis-parse (recovered was 1671 on 09-10 and the column is monotone). I keep the 09-12 cases/deaths because (i) their increments are unremarkable, (ii) the historical record in §3 is that parser-fallback cases/deaths values have been **vindicated** by every subsequent curated backfill, and (iii) the same row's mis-parse is in a different indicator. But the recovered mis-parse is direct evidence that the anchor row's grid extraction was imperfect, so the +1 interval is widened for it (§7) and the recovered-based statistics below are computed at **09-10**, not 09-12.

`days_from_anchor` (doy subtraction): DRC 263−255 = **8**, 270−255 = **15**, 277−255 = **22**, 284−255 = **29** (the +1 window is **8 days**, 09-13…09-20; +2/+3/+4 are clean 7-day weeks — handled explicitly in every rate integration). Uganda 263−209 = **54**, **61**, **68**, **75**.

---

## 3. Scoring the 2026-09-08 forecast — the median was ~6% too low on cases, ~13% too low on deaths

Prior +1 horizon was **2026-09-13**, one day past the end of the current file. Best estimate of the outturn:

- **Cases at 09-13.** 7200 (09-12) + one day. 09-13 is a Sunday and Sundays run ~11% below average (§5.4); the four-week Sunday mean is 71.75 and the trailing rate ~85, so take ~**80** → **≈7280**. Increment from the 6604 anchor = **676**.
- **Deaths at 09-13.** 3475 + one day at the trailing 7-day rate of 300/7 = 42.9, shaded for Sunday → ~**40** → **≈3515**. Increment from 3175 = **340**.

| Prior +1 target (2026-09-13) | lo90 | lo50 | median | hi50 | hi90 | best estimate | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases cumulative | 7104 | 7184 | 7249 | 7319 | 7444 | **≈7280** | ~61st |
| DRC deaths cumulative | 3400 | 3440 | 3475 | 3510 | 3570 | **≈3515** | ~77th |

In increment space: cases 676 vs a median of 645 → **4.8% low**, ≈61st percentile (between the 75th at 715 and the 50th at 645, interpolating (676−645)/(715−645) = 0.44 → 50 + 0.44×25 ≈ 61). Deaths 340 vs 300 → **13% low**, just above hi50 (335) → ≈77th percentile. The 90% band contained both outturns again — **six weeks running**.

**Diagnosis.** Case percentile history: ~87th (08-11), ~17–24th (08-18), ~11–13th (08-25), ~84th (09-01), **~61st (09-08)**. Last week's correction (raising λ₀ from 72 to 82 and the ratios from ~0.88 to ~0.96) was the right move and cut the miss from 17% to 5%. Two residual biases remain and are corrected here:

1. **λ₀ is still being set too low.** Last week the six short windows ending 09-05 averaged 84.64/day and I set λ₀ = 82; the realised 7-day rate to 09-12 was **85.14/day**. For the third week running the level came in at or above the top of the short-window evidence. This week λ₀ = **86.0/day**, set *above* the 7-day figure (85.14) and just below the six-window mean (87.28).
2. **The assumed weekly decline (0.97/0.96/0.95/0.94) was not realised.** The observed week-on-week was 596/563 = **1.059**. Ratios move up to 1.02/1.01/0.99/0.98.
3. **Deaths were forecast to keep decaying and did not.** The assumed 0.95/0.94/0.93/0.92 path produced 300 for an 8-day window; the realised 7-day figure was 300 on its own. The four-week fall in the same-window death:case ratio (0.561 → 0.469) reversed to 0.503. The death ratio schedule is flattened this week (1.00/0.99/0.98/0.97) and the ratio point estimate raised from 0.47 to **0.49**.

**Retained judgements.** The **07-22 dump** (+369 cases / +236 deaths in one day) is still a one-off — no recurrence in the 52 days to 09-12 — kept in the anchor, excluded from every forward rate. The **08-05 row** (cases "1", deaths "850", recovered "1") remains a mis-parsed grid and is excluded from every window. The **08-06 row** is left in the cumulative series but not used as a rate endpoint.

---

## 4. DRC — the data window used

**Curated daily flow, 08-15 → 09-12** (08-15…09-10 curated; 09-11/09-12 parser fallback, flagged):

| date | cases | Δ | deaths | Δ | recovered | isolation |
|---|---|---|---|---|---|---|
| 08-15 | 4945 | — | 2325 | — | 1040 | 730 |
| 08-22 | 5514 | (wk +569) | 2642 | (wk +317) | 1200 | 808 |
| 08-29 | 6041 | (wk +527) | 2911 | (wk +269) | 1366 | 619 |
| 08-30 | 6100 | +59 | 2950 | +39 | 1383 | 814 |
| 08-31 | 6186 | +86 | 3007 | +57 | 1409 | 830 |
| 09-01 | 6250 | +64 | 3039 | +32 | 1439 | 869 |
| 09-02 | 6342 | +92 | 3072 | +33 | 1475 | 770 |
| 09-03 | 6436 | +94 | 3095 | +23 | 1495 | 738 |
| 09-04 | 6522 | +86 | 3134 | +39 | 1516 | 817 |
| **09-05** | **6604** | +82 | **3175** | +41 | 1548 | 851 |
| 09-06 | 6686 | +82 | 3226 | **+51** | 1563 | 819 |
| 09-07 | 6757 | +71 | 3267 | +41 | 1590 | 813 |
| 09-08 | 6843 | +86 | 3310 | +43 | 1611 | 833 |
| 09-09 | 6942 | +99 | 3349 | +39 | 1647 | 823 |
| 09-10 | 7022 | +80 | 3398 | +49 | **1671** | **837** |
| 09-11* | 7113 | +91 | 3437 | +39 | — | — |
| **09-12*** | **7200** | **+87** | **3475** | **+38** | *(7 — mis-parse)* | — |

\* parser-fallback rows (SitRep N°120 / N°121); see the anchor caveat in §2.

Increment check: 82+71+86+99+80+91+87 = **596** = 7200 − 6604 ✔. Deaths 51+41+43+39+49+39+38 = **300** = 3475 − 3175 ✔.

**Saturday-aligned weekly series** (no interpolation needed anywhere from 08-01 on):

| Saturday | cases | Δcases | deaths | Δdeaths | Δd/Δc |
|---|---|---|---|---|---|
| 07-25 | 3200 | 856 (incl. 07-22 dump +369) | 1405 | 475 (incl. +236) | 0.555 |
| 08-01 | 3748 | 548 | 1657 | 252 | 0.460 |
| 08-08 | 4294 | 546 | 1960 | 303 | 0.555 |
| 08-15 | 4945 | 651 | 2325 | 365 | 0.561 |
| 08-22 | 5514 | 569 | 2642 | 317 | 0.557 |
| 08-29 | 6041 | 527 | 2911 | 269 | 0.510 |
| 09-05 | 6604 | 563 | 3175 | 264 | 0.469 |
| **09-12** | **7200** | **596** | **3475** | **300** | **0.503** |

---

## 5. DRC cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios

7-day windows compared with the identically-aligned window one week earlier, from cumulative differences (gap-immune):

| ending | window B = V(d) − V(d−7) | one week earlier A = V(d−7) − V(d−14) | ratio B/A |
|---|---|---|---|
| 09-06 | 6686 − 6100 = **586** | 6100 − 5584 = 516 | **1.136** |
| 09-07 | 6757 − 6186 = **571** | 6186 − 5656 = 530 | **1.077** |
| 09-08 | 6843 − 6250 = **593** | 6250 − 5713 = 537 | **1.104** |
| 09-09 | 6942 − 6342 = **600** | 6342 − 5794 = 548 | **1.095** |
| 09-10 | 7022 − 6436 = **586** | 6436 − 5863 = 573 | **1.023** |
| 09-11 | 7113 − 6522 = **591** | 6522 − 5945 = 577 | **1.024** |
| 09-12 | 7200 − 6604 = **596** | 6604 − 6041 = 563 | **1.059** |

Mean of all seven = 7.518/7 = **1.074**; mean of the three freshest (whose denominators no longer sit in the 08-24…08-28 trough) = (1.023 + 1.024 + 1.059)/3 = **1.035**. The honest reading is **mild growth, ~2–4%/week**, not the 7% the full set implies.

**Trailing 7-day case totals:** 563 (to 09-05) · 586 · 571 · 593 · 600 · 586 · 591 · **596 (09-12)**. Level has stepped up from ~563 to a stable ~586–600, i.e. ~84–86/day.

### 5.2 Longer windows and regressions

- **Fortnight blocks (gap-immune).** 08-15 → 08-29 (14 d): 6041 − 4945 = 1096 → 78.29/day, centre 08-22. 08-29 → 09-12 (14 d): 7200 − 6041 = 1159 → 82.79/day, centre 09-05. Ratio 1159/1096 = 1.05748 over 2 weeks → per week √1.05748 = **1.0283**.
  (The previous pair, 08-08→08-22 = 1220 vs 08-22→09-05 = 1090, gave 0.9452/week — the two pairs straddle 1.0, which is the core ambiguity.)
- **Three-week blocks.** 08-01 → 08-22 (21 d): 5514 − 3748 = 1766 → 84.10/day. 08-22 → 09-12 (21 d): 7200 − 5514 = 1686 → 80.29/day. Ratio 1686/1766 = 0.95470 over 3 weeks → e^{ln(0.9547)/3} = e^{−0.015456} = **0.9847**/week.
- **Four-week rate.** 08-15 → 09-12 (28 d): 2255 → **80.54/day** with no trend inside it.
- **6-week log-linear regression** on Δcases (546, 651, 569, 527, 563, 596), t = 0…5. ln = 6.302619, 6.478509, 6.343880, 6.267200, 6.333279, 6.390280; Σ = 38.115767, mean = **6.3526278**; Σ(t−2.5)² = 17.5. Σ(t−2.5)·dev = +0.125023 − 0.188822 + 0.004374 − 0.042714 − 0.029024 + 0.094130 = **−0.037033**; slope = −0.037033/17.5 = **−0.0021162** → weekly ratio e^{−0.0021162} = **0.9979**.
- **Regression residual sd.** Residuals −0.055300, +0.122707, −0.009806, −0.084370, −0.016175, +0.042943; Σr² = 0.027435; /4 → **sd = 0.08282/week**. Slope SE = 0.08282/√17.5 = 0.019797 → 95% CI on slope ±0.038802 → weekly-ratio CI **[0.9599, 1.0374]**.
- **3-week regression** (527, 563, 596): ln 6.267200, 6.333279, 6.390280; mean 6.330253; devs −0.063053, +0.003026, +0.060027; Σ(t−1)² = 2; Σ(t−1)·dev = 0.123080; slope = +0.061540 → **1.0635**/week.

**Synthesis.** 0.9847 (3-week blocks) · 0.9979 (6-week fit) · 1.0283 (fortnight blocks) · 1.035 (freshest matched windows) · 1.0635 (3-week fit). Simple mean of the four independent structural estimates (6-week fit, 3-week fit, fortnight blocks, 3-week blocks) = (0.9979 + 1.0635 + 1.0283 + 0.9847)/4 = 4.0744/4 = **1.019**. The regression CI [0.960, 1.037] contains 1.0 and excludes any decline faster than −4%/week. Central call: **~1.02/week near term, decaying to ~0.98** — a plateau with a mild upward tilt that rolls over. **No turning point is imposed**: there is no downward signal anywhere in the case data.

### 5.3 Level at the anchor (2026-09-12)

Endpoint-exact windows, all ending at the anchor:

- 08-29 → 09-12 (14 d): 1159 → **82.79/day**
- 09-05 → 09-12 (7 d): 596 → **85.14/day**
- 09-06 → 09-12 (6 d): 7200 − 6686 = 514 → **85.67/day**
- 09-07 → 09-12 (5 d): 7200 − 6757 = 443 → **88.60/day**
- 09-08 → 09-12 (4 d): 7200 − 6843 = 357 → **89.25/day**
- 09-09 → 09-12 (3 d): 7200 − 6942 = 258 → **86.00/day**
- 09-10 → 09-12 (2 d): 7200 − 7022 = 178 → **89.00/day**

Mean of the six short windows = 523.66/6 = **87.28/day**. As last week, the rate rises as the window shortens (82.79 → 85.14 → 87.28): a level that is holding and edging up.

**λ₀ = 86 cases/day = 602/week at 2026-09-12.** Above the 7-day window (85.14) because every shorter window reads higher and because λ₀ has been set too low three weeks running (§3); below the six-window mean (87.28) because the two windows pulling that mean up (09-11 and 09-10 endpoints) rest partly on parser-fallback rows.

### 5.4 Corroborating indicators

- **Day-of-week structure (reporting-artefact check), four clean weeks 08-16 → 09-12.** Δcases: Sun 76/70/59/82 (mean **71.75**) · Mon 84/72/86/71 (78.25) · Tue 103/57/64/86 (77.5) · Wed 82/81/92/99 (**88.5**) · Thu 85/69/94/80 (82.0) · Fri 83/82/86/91 (85.5) · Sat 56/96/82/87 (80.25). Overall mean 563.75/7 = **80.54/day**, exactly the 28-day rate (2255/28) ✔. Sundays run ~11% below average; no other weekday effect and **no backlog-dump or testing-scale-up signature**. The +1 window (09-13…09-20) contains two Sundays — a mild downward pull, absorbed by setting λ₀ at 86 rather than 87.3.
- **`national_suspected_cases_in_isolation` — flat.** Weekly means: 08-22…08-28 = 5750/7 = **821.4**; 08-30…09-05 = 5689/7 = **812.7**; 09-06…09-10 (5 days available) = (819+813+833+823+837)/5 = 4125/5 = **825.0**. Occupancy has been ~813–825 for three weeks — consistent with a plateau in transmission pressure, neither confirming a decline nor a surge.
- **`national_cumulative_recovered_cases`:** 1366 (08-29) → 1548 (09-05) → 1671 (09-10). Weekly 182 (26.0/day) then 123 over 5 days (**24.6/day**). Broadly flat; recoveries lag confirmations by ~2–3 weeks, so this reflects the late-August case level and is consistent with a plateau.
- **`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **39 days stale**. An unresolved investigation pool of that size against 7200 confirmed cases keeps batch confirmation live; the 07-22 dump (+369 in one day) is the in-repo precedent. Priced into the right tail, not the median.
- **Daily new suspected cases:** last value 270 (08-04), also stale. Suspected deaths: 91 (07-11), 63 days stale.

### 5.5 Central path

λ₀ = **86.0 cases/day (602/week)** at 09-12. Weekly ratios **1.02 / 1.01 / 0.99 / 0.98** (g_k = ln r_k = +0.0198026, +0.0099503, −0.0100503, −0.0202027). Rates: day 0 = 86.00; day 7 = 87.72; day 14 = 88.597; day 21 = 87.711; day 28 = 85.957.

Piecewise-exponential integration (window integral = rate_start × (7/g)(e^{gΔ/7} − 1)):

- **+1 (days 1–8, 09-13…09-20).** Days 1–7: 86 × (7/0.0198026) × 0.02 = 86 × 7.06978 = **608.00**. Day 8 (in the r₂ regime): rate at day 7 = 87.72; factor = (7/0.0099503)(e^{0.00142148} − 1) = 703.495 × 0.00142248 = 1.000714 → **87.78**. Total **695.78** → **695**.
- **+2 (days 9–15, 09-21…09-27).** Rate at day 8 = 87.72 × 1.0014225 = 87.845. Days 9–14 (6 d at g₂): factor = 703.495 × (e^{0.00852885} − 1) = 703.495 × 0.00856530 = 6.02545 → 87.845 × 6.02545 = 529.31. Rate at day 14 = 88.597; day 15 (1 d at g₃) = 88.597 × 0.99928 = 88.53. Total **617.84** → **615**.
- **+3 (days 16–22, 09-28…10-04).** Rate at day 15 = 88.597 × 0.99856 = 88.470. Days 16–21: factor = (−696.494)(e^{−0.00861458} − 1) = 5.97418 → 88.470 × 5.97418 = 528.53. Rate at day 21 = 87.711; day 22 (at g₄) = 87.711 × 0.998575 = 87.59. Total **616.12** → **610**.
- **+4 (days 23–29, 10-05…10-11).** Rate at day 22 = 87.711 × 0.9971181 = 87.458. Days 23–28: factor = (−346.487)(e^{−0.01731661} − 1) = 5.94836 → 87.458 × 5.94836 = 520.24. Rate at day 28 = 85.957; day 29 = 85.957 × 0.998553 = 85.83. Total **606.07** → **600**.

Medians **695 / 615 / 610 / 600**; total 29-day new cases **2520**.

Cumulative medians: 7200 + 695 = **7895** → **8510** → **9120** → **9720**.

Weekly-equivalents: +1 = 695 × 7/8 = **608.1**, then 615, 610, 600 — a flat ridge with a gentle roll-off, implied ratios 615/608.1 = 1.011, 610/615 = 0.992, 600/610 = 0.984. Mean over four weeks ≈ **0.996/week**, essentially the 6-week regression estimate (0.998), while the near-term level honours the observed 596/week and 85–89/day short-window rates. The +1 weekly-equivalent of 608 sits just above the last observed week (596) and inside the last four (527–596 plus the current 586–600 trailing band).

**Scenario bracket over the 29-day horizon.** Flat at the observed 7-day rate 85.14/day → 2469 (cumulative 9669). Flat at the 14-day rate 82.79/day → 2401 (9601). Flat at λ₀ = 86 → 2494 (9694). Pure 0.95/week from 86/day → 86 × (1 − e^{−0.212501})/0.00732761 = 86 × 26.126 = **2247** (9447). Steeper 0.90/week → 86 × 23.501 = **2021** (9221). Re-acceleration at 1.05/week → 86 × 32.139 = **2764** (9964). At 1.10/week → 86 × 35.559 = **3058** (10258). The median (2520) sits between flat-at-86 and 1.05/week, and well inside the bracket.

---

## 6. DRC deaths — CFR read (arithmetic)

**Level at the anchor.** Windows ending 09-12:
- 08-29 → 09-12 (14 d): 3475 − 2911 = 564 → **40.29/day**
- 09-05 → 09-12 (7 d): 300 → **42.86/day**
- 09-06 → 09-12 (6 d): 3475 − 3226 = 249 → **41.50/day**
- 09-07 → 09-12 (5 d): 3475 − 3267 = 208 → **41.60/day**
- 09-08 → 09-12 (4 d): 3475 − 3310 = 165 → **41.25/day**
- 09-09 → 09-12 (3 d): 3475 − 3349 = 126 → **42.00/day**
- 09-10 → 09-12 (2 d): 3475 − 3398 = 77 → **38.50/day**

Mean of the six short = 247.71/6 = **41.29/day**. The death rate has *risen* from 37.71/day (week to 09-05) to 42.86/day (week to 09-12). **λ_D = 41.0 deaths/day (287/week)** — below the 7-day figure (42.86, which is inflated by the single +51 on 09-06, the largest daily death increment in the series since the 07-22 dump) and just below the six-window mean (41.29), but above the 14-day rate (40.29).

**Death growth — no longer clearly declining.** Weekly deaths 303, 365, 317, 269, 264, **300**.
- **6-week log-linear regression.** ln = 5.713733, 5.899897, 5.758902, 5.594711, 5.575949, 5.703782; Σ = 34.246974, mean = **5.707829**. Σ(t−2.5)·dev = −0.014760 − 0.288102 − 0.025537 − 0.056559 − 0.197820 − 0.010118 = **−0.592896**; slope = −0.592896/17.5 = **−0.0338798** → ratio **0.9667**/week. Residuals −0.078796, +0.141248, +0.034133, −0.096178, −0.081060, +0.080653; Σr² = 0.049651; /4 → **sd = 0.11141/week**; slope SE = 0.026633 → 95% CI on the ratio **[0.9175, 1.0185]**.
- **Fortnight blocks.** 08-15 → 08-29: 2911 − 2325 = 586 → 41.86/day (centre 08-22). 08-29 → 09-12: 564 → 40.29/day (centre 09-05). Ratio 564/586 = 0.96246 over 2 weeks → √ = **0.9811**/week.
- **3-week regression** (269, 264, 300): ln 5.594711, 5.575949, 5.703782; mean 5.624814; Σ(t−1)·dev = 0.030103 + 0.078968 = 0.109071; slope = **+0.0545355** → **1.0561**/week.

Central death growth **≈0.98–1.00/week** — flat, materially higher than last week's 0.93–0.95 assumption.

**Crude cumulative CFR:** 2325/4945 = 0.470 (08-15) · 2862/5945 = 0.4814 (08-28) · 3175/6604 = 0.4808 (09-05) · **3475/7200 = 0.4826 (09-12)** — flat at ~0.48 for a month.

**Same-window incremental death:case ratio — the four-week fall has reversed:**

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 08-01 → 08-08 | 303 | 546 | 0.555 |
| 08-08 → 08-15 | 365 | 651 | 0.561 |
| 08-15 → 08-22 | 317 | 569 | 0.557 |
| 08-22 → 08-29 | 269 | 527 | 0.510 |
| 08-29 → 09-05 | 264 | 563 | 0.469 |
| **09-05 → 09-12** | **300** | **596** | **0.503** |
| 08-29 → 09-12 (14 d) | 564 | 1159 | 0.487 |
| 08-22 → 09-12 (21 d) | 833 | 1686 | 0.494 |
| 08-15 → 09-12 (28 d) | 1150 | 2255 | 0.510 |

Last week's point estimate was 0.47 on the strength of a single 0.469 week; that week is now bracketed by 0.510 before and 0.503 after. **Point estimate 0.49** (the 21-day figure 0.494 and the 14-day 0.487); **working band [0.42, 0.58]**.

**Lagged (1-week) death:case ratio — still the tightest structure, and drifting up:** deaths in the week ending t against cases in the week ending t−7:
- deaths 08-22 (317) / cases 08-15 (651) = **0.487**
- deaths 08-29 (269) / cases 08-22 (569) = **0.473**
- deaths 09-05 (264) / cases 08-29 (527) = **0.501**
- deaths 09-12 (300) / cases 09-05 (563) = **0.533**
Mean of four = 1.994/4 = **0.4985**; last three = 0.502. Spread ±6%, wider than last week's ±3% and now with a visible upward drift. **Use 0.50.**

**Resolved-outcome CFR (computed at 09-10, the last date with a trustworthy recovered value):** 3398/(3398 + 1671) = 3398/5069 = **0.6704**, down from 0.6723 (09-05) and 0.6832 (08-28). **Unresolved confirmed pool at 09-10 = 7022 − 3398 − 1671 = 1953 cases**, which at a 0.670 eventual CFR alone owes **~1309 further deaths**. This is why the near-term death floor is sticky and why weekly deaths are not bounded above by weekly new cases.

**Central path — three independent methods, then a blend.**

- *(A) Same-window ratio, drifting 0.490 → 0.480, applied to the case medians* (695, 615, 610, 600): 340.6, 299.5, 295.2, 288.0. Total **1223**.
- *(B) Direct death-series extrapolation* from λ_D = 41.0/day (287/week) at 09-12 with weekly ratios **1.00 / 0.99 / 0.98 / 0.97**: +1 = 287.0 + 40.97 = **328.0**; +2 = 40.941 × 5.97418 + 40.53 = 244.59 + 40.53 = **285.1**; +3 = 40.473 × 5.94836 + 39.69 = 240.75 + 39.69 = **280.4**; +4 = 39.605 × 5.92243 + 38.50 = 234.56 + 38.50 = **273.1**. Total **1167**.
- *(C) Lagged ratio 0.50 applied to the case path shifted back one week*: +1 ← cases 09-06…09-13 = (7200 − 6686) + ~86 = 600 → 300.0; +2 ← cases 09-14…09-20 = 695 − 86 = 609 → 304.5; +3 ← the +2 case window (615) → 307.5; +4 ← the +3 case window (610) → 305.0. Total **1217**.

The three bracket 1167–1223. Blend with weights 1 / 1 / 0.5 (A and B are the structurally distinct extremes; C shares its case input with A and is down-weighted):
+1 = (340.6 + 328.0 + 150.0)/2.5 = **327.4**; +2 = (299.5 + 285.1 + 152.3)/2.5 = **294.8**; +3 = (295.2 + 280.4 + 153.8)/2.5 = **291.8**; +4 = (288.0 + 273.1 + 152.5)/2.5 = **285.4**.

Rounded: **325 / 295 / 290 / 285** (total **1195**). Cumulative: 3475 → **3800** → **4095** → **4385** → **4670**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied lagged ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 | **325** | 3800 | 325/695 = 0.468 | 325/600 = 0.542 | 3800/7895 = 0.4813 |
| +2 | **295** | 4095 | 295/615 = 0.480 | 295/609 = 0.484 | 4095/8510 = 0.4812 |
| +3 | **290** | 4385 | 290/610 = 0.475 | 290/615 = 0.472 | 4385/9120 = 0.4809 |
| +4 | **285** | 4670 | 285/600 = 0.475 | 285/610 = 0.467 | 4670/9720 = 0.4805 |

All four same-window ratios (0.468–0.480) sit inside the observed 0.469–0.561 range at its recent end and well inside the working band [0.42, 0.58]. Implied lagged ratios (0.467–0.542) straddle the observed 0.473–0.533. Weekly-equivalent new deaths: 325 × 7/8 = 284.4, then 295, 290, 285 → implied weekly ratios 1.037, 0.983, 0.983, straddling the 6-week regression (0.967) and the 3-week fit (1.056). Implied cumulative CFR eases only marginally, 0.4826 → 0.4805, bounded well below the 0.670 resolved-outcome ratio.

Floor sanity: the +1 median needs 325 deaths in 8 days = 40.6/day, against 42.86/day observed over the last 7 days and 40.29/day over the last 14 — i.e. "level, shaded slightly down for the 09-06 spike". Capacity sanity: the whole 29-day death total of 1195 is below the ~1309 owed by the 1953-case unresolved pool alone, so nothing in this path requires new cases to die.

---

## 7. DRC intervals

Bands are placed on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are multipliers on the window total; cumulative bands are built by summing the weekly deviations from the median and shrinking the running sum by **1.00 / 0.95 / 0.92 / 0.90** (trend error dominates and is near-perfectly correlated across weeks).

**Width calibration from the fit.** The 6-week case fit has residual sd **0.08282/week**, n = 6, Σ(t−t̄)² = 17.5, centred at t = 2.5 (the week ending ~08-26). The horizon week-endings sit k = 3.643, 4.643, 5.643, 6.643 weeks past that centre (the +1 window ends 8/7 = 1.143 weeks past the last observation at t = 5). Prediction sd = 0.08282 × √(1 + 1/6 + k²/17.5) = **0.11491, 0.12826, 0.14312, 0.15905**, giving 90% multipliers (× exp(±1.645 sd)) of ×(0.828, 1.208) at +1 rising to ×(0.770, 1.299) at +4, and 50% multipliers of ×(0.925, 1.081) to ×(0.898, 1.113). The death fit sd is 0.11141/week → prediction sd 0.15458, 0.17255, 0.19253, 0.21397 → 90% ×(0.776, 1.290) to ×(0.703, 1.422).

I do **not** pass those widths through unmodified, because the fit cannot see:

1. **Trend-direction uncertainty, genuinely two-sided.** The 6-week regression CI is [0.960, 1.037] and contains 1.0; the 3-week fit says 1.063; the three-week blocks say 0.985; the two successive fortnight-block pairs say 0.945 and 1.028. Both "the plateau finally breaks downward" and "the mild growth continues at 3–6%/week" are live.
2. **Anchor-row extraction fragility — worse than last week.** The curated series stops at 09-10 and was not re-downloaded; 09-11 and 09-12 are SitRep parser fallbacks with only 2–3 grid indicators, and the 09-12 row's `recovered` value is a demonstrable mis-parse (7, against 1671 on 09-10). The historical record is that such cases/deaths values get vindicated, but a 1–2% anchor error would shift the whole path.
3. **Batch confirmation.** 13,393 suspected cases were under investigation at the last measurement (08-04, now **39 days stale**); the 07-22 precedent added +369 cases and +236 deaths in a single day. A repeat would blow through any statistically-derived upper bound.
4. **Right-truncation of the horizon week.** The +1 window ends on a Sunday and Sundays are the lowest-reporting weekday (71.75 vs 80.54 mean).

I therefore inflate the statistical widths by ~1.20× on the log scale for cases and ~1.10× for deaths (deaths remain structurally tighter because the 1953-case unresolved pool makes the floor sticky), and skew them with the right tail fatter than the left. Absolute widths are forced non-decreasing with horizon.

Multipliers used on the window total:

| horizon | cases 50% | cases 90% | deaths 50% | deaths 90% |
|---|---|---|---|---|
| +1 | ×(0.905, 1.105) | ×(0.780, 1.290) | ×(0.890, 1.125) | ×(0.750, 1.330) |
| +2 | ×(0.890, 1.120) | ×(0.755, 1.340) | ×(0.878, 1.140) | ×(0.720, 1.380) |
| +3 | ×(0.875, 1.140) | ×(0.725, 1.400) | ×(0.865, 1.155) | ×(0.695, 1.435) |
| +4 | ×(0.860, 1.165) | ×(0.695, 1.455) | ×(0.850, 1.175) | ×(0.670, 1.495) |

Resulting **case new** bands: +1 540/630/**695**/770/895 · +2 465/545/**615**/690/825 · +3 440/535/**610**/695/855 · +4 415/515/**600**/700/875.
- +1 lo90 540 over 8 days = 67.5/day (weekly-equivalent 472), a 22% break below the anchor rate and below the 527 trough week — a genuine floor requiring a fresh downward break.
- +4 hi90 875/week = 125/day, +45% on the anchor rate — the batch-dump-plus-re-acceleration corner, kept live by the 39-day-stale 13,393-case investigation pool and by matched-window ratios that have been above 1.0 for seven consecutive days.
- +4 lo90 415/week = 59.3/day, −31% on the anchor rate, implying a sustained ~−9%/week decline for four weeks — a fast-burnout floor, roughly the steepest decline the historical fortnight blocks have ever shown.

Resulting **death new** bands: +1 245/290/**325**/365/430 · +2 212/259/**295**/336/407 · +3 202/251/**290**/335/416 · +4 191/242/**285**/335/426.
- +1 lo90 245 over 8 days = 30.6/day, below every 7-day death rate observed since early August (lowest 37.5/day) but above the lowest single-day increment (+23 on 09-03). A floor.
- +4 lo90 191/week = 27.3/day is hard to reconcile with the ~1309 deaths owed by the 1953-case unresolved pool, which is precisely why it is the 5th percentile and not the median.
- +4 hi90 426/week = 60.9/day, above anything yet observed — the "deaths follow a case re-acceleration with a one-week lag, on a rising CFR" corner.

Widths, all monotonically non-decreasing with horizon:
- cases new — 90%: 355, 360, 415, 460 · 50%: 140, 145, 160, 185
- cases cumulative — 90%: 355, 680, 1040, 1431 · 50%: 140, 271, 409, 568
- deaths new — 90%: 185, 195, 214, 235 · 50%: 75, 77, 84, 93
- deaths cumulative — 90%: 185, 361, 547, 747 · 50%: 75, 144, 217, 296

**CFR coherence at the bounds (+4):** hi90 deaths 5106 / median cases 9720 = 0.525 and / hi90 cases 10557 = **0.4837**; lo90 deaths 4359 / median cases 9720 = 0.448 and / lo90 cases 9126 = **0.4776**. All below the 0.670 resolved-outcome ceiling and around the 0.49 incremental ratio. **Upper-tail capacity check:** the +4 hi90 death increment is 5106 − 3475 = 1631, against ~1309 owed by the unresolved pool plus (10557 − 7200) × 0.49 = 1645 from hi90 new cases, i.e. ~2954 available — feasible, not arithmetically impossible.

---

## 8. Uganda

**Seventh consecutive week with no new case data. `dashboard_updated_relative` has moved 7 → 10 → 21 → 28 → 35 → 42 → "Updated 49 days ago" while `dashboard_as_of_date` stays at 2026-07-28, and the snapshot CSV is byte-unchanged for a second week. This remains a hazard-of-reintroduction statement, not a curve extrapolation. Medians are "no change"; the upper tails carry all the content.**

Evidence from `numerical_data_uganda_cases.csv` (66 rows; tail read directly): cumulative confirmed 1 (05-15) → 19 (06-05) → **20 (06-21, +1)**, then **0 new on every one of the 37 days from 06-22 to 07-28**. From the last confirmed case (06-21, doy 172) to forecast_date (09-15, doy 258) is **86 days**, 44 days beyond the 42-day (2 × 21) end-of-outbreak clock — but that clock cannot be run on a dashboard that stopped publishing case data 49 days ago.

Evidence from the 07-28 snapshot: active contacts under follow-up **0**; 821 of 831 listed contacts completed 21-day follow-up; current admissions **0**; 18 recoveries + 2 deaths = 20, so **all known cases are resolved and no deaths are pending**; 15 imported / 5 local; 5465 travellers screened; 604 alerts / 594 verified; total persons tested 3525.

**Case-hazard arithmetic.** 0 detected events in 06-21 → 07-28 = 37 days = **5.286 weeks** (the case-observation window has not lengthened, so the point estimate is unchanged). Jeffreys/Gamma(0.5) posterior mean = 0.5/5.286 = **0.0946 events/week** (rule-of-three 95% upper = 3/5.286 = 0.568/week). P(≥1 case in any single week) = 1 − e^{−0.0946} = **0.090** ≪ 0.25 → **median = lo50 = lo90 = 0 new cases and 0 new deaths at every horizon.**

Expected unobserved events since the anchor, μ = 0.0946 × (days/7); P(≥1) = 1 − e^{−μ}:
+1 (54 d = 7.714 wk) μ = 0.7298 → **0.5181**; +2 (61 d = 8.714 wk) μ = 0.8244 → **0.5615**; +3 (68 d = 9.714 wk) μ = 0.9190 → **0.6011**; +4 (75 d = 10.714 wk) μ = 1.0136 → **0.6371**.

**Publication hazard, conditioned on what has been observed.** Because the metric is the **reported** count, each of the above must be multiplied by P(the dashboard publishes case data by the horizon). 49 days (7.0 weeks) of freeze with no resumption → Jeffreys resumption hazard 0.5/7.0 = **0.0714/week**. The horizons are only **5, 12, 19 and 26 days after forecast_date**, so those are the only windows in which resumption can still occur. P(resumed) = 1 − e^{−0.0714 × wk}: +1 (0.714 wk) 0.050; +2 (1.714) 0.115; +3 (2.714) 0.176; +4 (3.714) 0.233. Inflated ~1.5× (a periodic refresh, a formal end-of-outbreak declaration, or a new detection would each trigger an update, and the scraper is still fetching a live page — `dashboard_updated_relative` advances every run): **P(publish) = 0.075 / 0.17 / 0.26 / 0.35.**

P(≥1 reported) = 0.5181×0.075 = **0.0389**; 0.5615×0.17 = **0.0955**; 0.6011×0.26 = **0.1563**; 0.6371×0.35 = **0.2230**.

- **hi50 (75th pct).** Requires P(≥1) > 0.25. None of the four reaches it (+4 = 0.223 is the closest). → **hi50 cumulative cases = 20 at every horizon**, and hi50 new cases = 0. (Last week +4 cleared the bar at 0.2525; the difference is one more week of observed non-publication, which correctly shrinks the resumption hazard.)
- **hi90 (95th pct).** Required conditional P(cluster ≥ k | ≥1 reported) = 0.05 / P(≥1 reported) = **1.285 (>1, i.e. strictly 0), 0.524, 0.320, 0.224**. Cluster-size distribution from in-repo evidence only: the series contains single-day batches of **+6** (06-02), **+3** (05-24 and 06-05) and **+2** (05-25), and 5 local cases arose from 15 importations (secondary ratio 0.33), so mean cluster ≈ 3 with a long right tail; reading that tail gives P(≥2|≥1) ≈ 0.62, P(≥3|≥1) ≈ 0.44, P(≥4|≥1) ≈ 0.33, P(≥5|≥1) ≈ 0.24, P(≥6|≥1) ≈ 0.18. Matching the four requirements gives k ≈ 0, 3, 4, 5.
  I widen to k = **2, 4, 6, 8** → **hi90 cumulative cases 22, 24, 26, 28**. Three reasons for widening above the arithmetic: (i) the cluster tail rests on four observed batches; (ii) the resumption hazard is lumpy — a single update could dump everything accrued at once; (iii) **DRC importation pressure is higher than a month ago, not lower** — the source epidemic is running at ~85 confirmed cases/day and edging up (§5), so the per-week introduction hazard estimated from the quiet June–July window is, if anything, an underestimate. At matching dates this is still slightly tighter than last week (09-20: 22 vs 24; 09-27: 24 vs 26; 10-04: 26 vs 27), which is the correct direction for a seventh consecutive quiet week, but deliberately not much tighter.
- **hi90 weekly-new cases = 2, 3, 4, 4.** At +1, "new" is by definition cumulative − anchor over the full 54-day window, so it must equal 22 − 20 = 2. At +2…+4 the 7-day increments have P(≥1) ≈ 0.05–0.08, so the arithmetic 95th percentile is 1–2; I carry 3–4 to reflect dump-timing and cluster-tail uncertainty, so the upper bound does not collapse.
- **Deaths.** All 20 cases resolved (18 recoveries + 2 deaths), 0 current admissions, 0 active contacts ⇒ no deaths pending among known cases ⇒ median/lo50/lo90/hi50 new deaths 0 and cumulative 2 throughout. hi50 stays 2 because P(≥1 death reported) ≈ 0.223 × ~0.4 = 0.089 < 0.25 even at +4. hi90 new deaths **1, 1, 1, 2**; hi90 cumulative deaths **3, 3, 3, 4**. At +1 the arithmetic P(≥1 death) ≈ 0.0389 × 0.4 = 0.016 is below 0.05, so hi90 = 3 is a deliberately conservative (wide) rounding rather than a strict quantile — the instruction not to let a near-zero median collapse the upper bound applies here. Consistency check: at +4 that is 2 extra deaths against 8 extra cases = **0.25**, between Uganda's observed 2/20 = 0.10 (early-detected importations) and DRC's ~0.48.

**Where the data were too thin for a defensible forecast.** Uganda's case series has not advanced in seven weeks. The medians are not a curve forecast — they are the statement "the most likely reported count is unchanged, because there is nothing to report and no one reporting." Any Uganda number in this file should be read as a hazard bound, not an epidemic projection.

---

## 9. Key assumptions and limitations

1. **The DRC central path is a flat plateau with a mild near-term upward tilt (weekly ratios 1.02 / 1.01 / 0.99 / 0.98), replacing last week's mild decline (0.97/0.96/0.95/0.94).** The evidence is the Saturday-weekly series 546, 651, 569, 527, 563, **596** and the trailing-7-day totals, which stepped from 563 to a stable 586–600. The 6-week regression gives 0.998/week with CI [0.960, 1.037]; the 3-week regression 1.063; fortnight blocks 1.028; three-week blocks 0.985; the three freshest matched windows 1.035. **No turning point is imposed** — there is no downward signal in the case data.
2. **λ₀ = 86.0 cases/day and 41.0 deaths/day at 2026-09-12.** Cases: seven endpoint-exact windows give 82.79 (14 d), 85.14 (7 d), 85.67, 88.60, 89.25, 86.00, 89.00 (6→2 d); the six short windows average 87.28 and the rate rises as the window shortens, so λ₀ is set **above** the 7-day figure for the first time. Deaths: 40.29 (14 d), 42.86 (7 d), 41.50/41.60/41.25/42.00/38.50 (6→2 d), six-window mean 41.29.
3. **The prior median was ~5% low on cases and ~13% low on deaths.** Percentile history (cases): ~87th (08-11), ~17–24th (08-18), ~11–13th (08-25), ~84th (09-01), **~61st (09-08)**. The 90% band has contained the outturn six weeks running, so the width calibration is roughly right; the persistent direction of the median error is level (λ₀ set too low three times) and an assumed decline that has not materialised. Both are corrected here.
4. **The anchor rests on parser fallbacks for its last two days, and one field in the anchor row is demonstrably mis-parsed.** Curated series end 09-10 (7022 / 3398 / 1671 / 837, not re-downloaded this run); 09-11 (7113 / 3437) and 09-12 (7200 / 3475) come from SitRep N°120 and N°121, and N°121's `recovered` value of "7" is impossible. Cases/deaths on those days are retained because their increments (+91/+38, +87/+38) are unremarkable and because every previous parser-fallback cases/deaths value has been vindicated by the curated backfill. All recovered-based statistics (resolved-outcome CFR, unresolved pool) are computed at **09-10**.
5. **Deaths use a blend of three methods, not a single CFR.** (A) same-window ratio 0.490→0.480 on the case medians → 1223 total; (B) direct death-series extrapolation at 1.00/0.99/0.98/0.97 from 287/week → 1167; (C) the 1-week-**lagged** death:case ratio of **0.50** (observed 0.487, 0.473, 0.501, 0.533) applied to the case path shifted back a week → 1217. Weighted 1/1/0.5 → **325 / 295 / 290 / 285**.
6. **The same-window death:case ratio stopped falling.** Observed 0.555, 0.561, 0.557, 0.510, 0.469, **0.503** over six weeks; 14-day 0.487, 21-day 0.494, 28-day 0.510. Point estimate **0.49** (up from 0.47 last week), band [0.42, 0.58]. Implied forecast ratios 0.468–0.480. Weekly deaths are not capped by weekly new cases: **1953 confirmed cases were unresolved at 09-10, owing ~1309 further deaths** at the observed 0.670 resolved-outcome CFR — more than the 1195 deaths the whole 29-day median path requires.
7. **No reporting artefact is visible in the last four weeks.** Day-of-week means (Sun 71.75, Mon 78.25, Tue 77.5, Wed 88.5, Thu 82.0, Fri 85.5, Sat 80.25; overall 80.54 = the 28-day rate exactly) show a mild Sunday dip and nothing else — no dump, no testing step-change. The 07-22 dump (+369 cases / +236 deaths) remains a one-off, retained in the anchor and excluded from every forward rate; no recurrence in 52 days. The ~13,400 cases under investigation (last measured 08-04, now **39 days stale**) mean a second dump remains live; that is what the fat right tail is for, not the median.
8. **Corroborating DRC indicators are all flat.** Isolation occupancy weekly means 821.4 → 812.7 → 825.0; recovered weekly 182 then 24.6/day over the last five available days (vs 26.0/day); resolved-outcome CFR 0.6832 → 0.6723 → 0.6704; crude cumulative CFR flat at 0.481–0.483. Nothing contradicts a plateau; nothing indicates a turn.
9. **Interval widths were inflated above the statistical fit.** Case residual sd is 0.0829/week and death 0.1114/week, but I applied ~1.20× (cases) and ~1.10× (deaths) log-scale inflation with a right skew, and forced absolute widths non-decreasing with horizon. Reasons in §7: a two-sided trend read (regression CI containing 1.0 while the 3-week fit says +6%/week and the 3-week blocks say −1.5%/week), a parser-derived anchor with one demonstrably mis-parsed field, a 39-day-stale 13,393-case investigation pool with an in-repo dump precedent, and a Sunday-ending +1 window.
10. **Uganda's hi50 collapses to the anchor at every horizon this week.** With 49 days of publication freeze the conditional resumption hazard is low enough that P(≥1 reported case) peaks at 0.223 at +4, below the 0.25 needed to move the 75th percentile. The hi90 cluster exponents were widened above their arithmetic values (k = 2/4/6/8 against 0/3/4/5) partly because DRC importation pressure is *higher* than when the quiet window was observed.
11. **Uganda's hi50 new-cases column is 0 while hi90 cumulative rises to 28.** Both are correct marginal quantiles — of an increment and of a level respectively — and marginal quantiles do not chain into a single path. Stated explicitly rather than smoothed over.
12. **The run context described 2026-09-15 as a Monday; the in-repo weekday evidence makes it a Tuesday** (doy 258; 258 − 209 = 49 ≡ 0 mod 7 from the metadata's "Tuesday, 28 July 2026"). The forecast is unaffected: the reporting week-endings are Sundays either way, and the four horizons 09-20 / 09-27 / 10-04 / 10-11 are the first four Sundays on or after 2026-09-15 under both readings.
13. **No qualitative/narrative source exists in this repository**, so interval widths could not be informed by response-capacity, vaccination-coverage, insecurity or data-contestation reporting. This is a pure time-series read.
14. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover. Reported confirmed cases are a lower bound on true infections. No forecast is offered for any other country: nothing in the repository documents transmission elsewhere.

---

## 10. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths non-decreasing with horizon for every country × metric × type. DRC widths listed in §7. Uganda: cases-cumulative 90% widths 2, 4, 6, 8 and 50% widths 0, 0, 0, 0; cases-new 90% widths 2, 3, 4, 4; deaths-cumulative and deaths-new 90% widths 1, 1, 1, 2. ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 minimum 7740 > 7200; DRC deaths lo90 minimum 3720 > 3475; Uganda lo90 = 20 and 2 = the anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 7200 + 695 + 615 + 610 + 600 = **9720** ✔; DRC deaths 3475 + 325 + 295 + 290 + 285 = **4670** ✔; Uganda 20 + 0×4 = 20 ✔ and 2 + 0×4 = 2 ✔.
- At +1, cumulative = anchor + new at **every** quantile: DRC cases 7200 + 540/630/695/770/895 = 7740/7830/7895/7970/8095 ✔; DRC deaths 3475 + 245/290/325/365/430 = 3720/3765/3800/3840/3905 ✔; Uganda cases 20 + 0/0/0/0/2 = 20/20/20/20/22 ✔; Uganda deaths 2 + 0/0/0/0/1 = 2/2/2/2/3 ✔.
- Implied DRC cumulative CFR eases 0.4826 (anchor) → 0.4813 / 0.4812 / 0.4809 / 0.4805, bounded above by the 0.670 resolved-outcome ratio; implied same-window death:case ratios 0.468, 0.480, 0.475, 0.475 against nine observed windows spanning 0.460–0.561 (most recent 0.503, 21-day 0.494) and a working band [0.42, 0.58]. Bound-level CFRs at +4 range 0.448–0.525, all below the resolved ceiling; the +4 hi90 death increment (1631) is below available capacity (~2954). ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 data rows + header; header matches the specified schema and the row structure of `forecasts/numbers/2026-09-08.csv` exactly. ✔
- Horizon dates are the four Sundays 09-20 / 09-27 / 10-04 / 10-11, all on/after forecast_date 2026-09-15, weekday verified by day-of-year arithmetic anchored on the Uganda metadata string "Tuesday, 28 July 2026" (doy 209); DRC `days_from_anchor` 8/15/22/29 (the +1 window is 8 days, handled explicitly in the rate integration), Uganda 54/61/68/75. ✔
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `forecasts/numbers/2026-09-08.csv`. ✔
