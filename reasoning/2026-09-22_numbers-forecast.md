# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-22 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-09-22.csv`
**Prior companion:** `reasoning/2026-09-15_numbers-forecast.md` + `forecasts/numbers/2026-09-15.csv` (used as a prior and scored in §3, not copied).

**Headline: the DRC plateau has broken downward — the first genuine decline signal in the series.** The file now runs unbroken to **2026-09-18**. The trailing-7-day confirmed-case total fell for four consecutive days from its 09-12 level: **596 → 572 → 588 → 561 → 533 → 519 → 501**. Deaths fell in lockstep: **300 → 284 → 278 → 267 → 256 → 241 → 239**. The fall survives a day-of-week check (five of six weekdays in the last partial week ran 15–24% below their four-week weekday means), it appears in **curated** GitHub rows (09-15, 09-16) and not only in the two parser-fallback days, and it is corroborated by the death series. But the same file shows a trailing-7 trough of **487** on 08-28 that promptly rebounded to **600** by 09-09, so the series demonstrably oscillates ±10% on a 2–3 week cycle, and my own median has alternated high/low for six weeks. Central path: **λ₀ = 72 cases/day** (only marginally above the last complete week's 71.6/day, i.e. deliberately shrunk *back up* toward the 14-day rate of 78.0) with weekly ratios **0.98 / 0.97 / 0.96 / 0.95** — a real but heavily damped decline, geometric mean 0.969/week, which is exactly the six-week regression estimate. Intervals are widened: the regression residual sd rose from 0.083 to 0.102/week, and one indicator (isolation occupancy, **up 11.5%**) actively contradicts the decline.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-09-18** (120 data rows); also recovered and suspected-in-isolation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now run to **2026-09-16** (`downloaded_this_run: false`, `used_local_cache: false`) with `latest_value` cases **7475**, deaths **3605**, recovered **1798**, isolation **905**. Suspected cases / under-investigation still stop at **2026-08-04** (270; 13393); suspected deaths at 2026-07-11 (91). `insp_fallback` = 2026-09-18 (SitRep N°127, cases 7614 / deaths 3676, **two** grid indicators). New `insp_gap_fallbacks` this run: 2026-09-14 (SitRep N°123, 7345 / 3545 / recovered 1753 / isolation 938, four indicators) and 2026-09-17 (SitRep N°126, 7541 / 3639, with `recovered` again "**7**" — the same mis-parse seen on 09-12). Older fallbacks (09-11 7113/3437, 09-12 7200/3475) are unchanged. `insp_parser_preferred_overrides` still give 08-08 = 4294/1960 and 08-25 = 5713/2744 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows; series end unchanged for an **eighth** week). Last non-zero day = **2026-06-21** (+1 → cumulative 20); all 37 days 06-22 → 07-28 are `0` (read directly, rows 31–67) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots 2026-07-21 and 2026-07-28 — **byte-unchanged for a third week** (still only `total_persons_tested` 2482 → 3525 differing) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_as_of_text = "Tuesday, 28 July 2026"`, `case_series_end = 2026-07-28`, `case_series_rows = 66`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 3525`, **`dashboard_updated_relative = "Updated 56 days ago"`** (49 → 56 since last week) |
| `forecasts/numbers/2026-09-15.csv` | Prior forecast, scored in §3 |
| `data/processed/outdated_INSP_reports.csv` | Located but no numbers used (housekeeping) |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Absent from the repo**, so the curated series is inspected via the metadata `latest_date`/`latest_value` fields plus the merged combined CSV |

Still **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text). Every number below is arithmetic on the two numeric series. Sole authority per country — INSP (the DRC national MoH institute) for DRC, Uganda MoH dashboard for Uganda — so there are no inter-organisation conflicts to reconcile; the within-INSP conflicts recorded in the metadata (`github_parser_conflicts`, all resolved `github_retained`; `insp_parser_preferred_overrides` for 08-08 and 08-25) are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `..._confirmed_deaths` for DRC; `cumulative_confirmed_cases` / `cumulative_deaths` for Uganda). Suspected cases/deaths are **not** included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large epidemic, reported cases now declining off a two-month plateau) and Uganda (cross-border chain: 15 imported + **5 local** cases, i.e. a genuine transmission chain, not medevac-only; contained-but-not-closed, so it still counts).

**Week-ending verification.** 2026 is not a leap year; cumulative day-of-year: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273. So July d = 181 + d, Sept d = 243 + d, Oct d = 273 + d.

The independent weekday fix is `dashboard_as_of_text = "Tuesday, 28 July 2026"` → **doy 209 is a Tuesday**. Everything else follows by doy subtraction mod 7:

- 2026-09-18 → doy 261; 261 − 209 = 52; 52 mod 7 = 3 → Tue + 3 = **Friday** (DRC anchor).
- 2026-09-22 → doy 265; 56 mod 7 = 0 → **Tuesday** (forecast_date).
- 2026-09-27 → doy 270; 61 mod 7 = 5 → Tue + 5 = **Sunday** ✔
- 2026-10-04 → doy 277; 68 mod 7 = 5 → **Sunday** ✔
- 2026-10-11 → doy 284; 75 mod 7 = 5 → **Sunday** ✔
- 2026-10-18 → doy 291; 82 mod 7 = 5 → **Sunday** ✔
- 2026-09-20 (doy 263; 54 mod 7 = 5) is also a Sunday but is **before** forecast_date, so it drops out; it was last week's +1 and is scored in §3.

Next four **Sunday** week-endings on/after forecast_date: **2026-09-27, 10-04, 10-11, 10-18.**

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-09-18** | **7614** | **3676** | `DRC_numerical_data_daily.csv` last row = `insp_fallback` SitRep N°127 (parser). Cross-checked against the curated GitHub series at 09-16 (7475 / 3605) plus the two parser days: 09-17 +66/+34 and 09-18 +73/+37 — both squarely inside the observed daily range and in line with the curated 09-16 (+71/+28) |
| Uganda | **2026-07-28** | **20** | **2** | Uganda snapshot CSV row 2026-07-28 + cases CSV last row + metadata |

**Anchor caveat.** As last week, the last two rows are **SitRep parser fallbacks** (09-17, 09-18) and the curated files were not re-downloaded this run. The 09-17 row again carries `national_cumulative_recovered_cases: "7"`, an impossible value against 1798 on 09-16 — the identical mis-parse seen on 09-12, and direct evidence that the fallback grid extraction is imperfect. Cases/deaths are retained because (i) their increments are unremarkable, (ii) **last week's fallback rows were vindicated**: 09-11 (7113/3437) and 09-12 (7200/3475) still stand unchanged now that the curated series has advanced past them, and the curated 09-13/09-15/09-16 rows fit the fallback-implied trajectory smoothly, and (iii) the mis-parse is in a different indicator. All **recovered-based** statistics below are computed at **2026-09-16**, the last curated date, not at the anchor.

`days_from_anchor` (doy subtraction): DRC 270−261 = **9**, 277−261 = **16**, 284−261 = **23**, 291−261 = **30** (the +1 window is **9 days**, 09-19…09-27; +2/+3/+4 are clean 7-day weeks — handled explicitly in every rate integration). Uganda 270−209 = **61**, **68**, **75**, **82**.

---

## 3. Scoring the 2026-09-15 forecast — the median was ~27% too HIGH on cases, ~21% too high on deaths

Prior +1 horizon was **2026-09-20**, two days past the end of the current file. Best estimate of the outturn:

- **Cases at 09-20.** 7614 (09-18, Friday) + Sat 09-19 + Sun 09-20. Current level ≈ 70/day (§5.3); weekday factors from the five-week table in §5.4 (overall daily mean 549.85/7 = 78.55): Sat 80.25/78.55 = 1.022 → ≈ 71.5; Sun 69.0/78.55 = 0.878 → ≈ 61.5. Total +133 → **≈ 7747**. Increment from the 7200 anchor = **547**.
- **Deaths at 09-20.** 3676 + two days at the trailing 7-day rate of 239/7 = 34.1/day → +68 → **≈ 3744**. Increment from 3475 = **269**.

| Prior +1 target (2026-09-20) | lo90 | lo50 | median | hi50 | hi90 | best estimate | approx. percentile |
|---|---|---|---|---|---|---|---|
| DRC cases cumulative | 7740 | 7830 | 7895 | 7970 | 8095 | **≈7747** | ~**6th** |
| DRC deaths cumulative | 3720 | 3765 | 3800 | 3840 | 3905 | **≈3744** | ~**12th** |

In increment space: cases 547 against a median of 695 → the median was **27% too high**; the outturn sits a hair above lo90 (540), ≈ 6th percentile. Deaths 269 against 325 → **21% too high**, between lo90 (245) and lo50 (290) → ≈ 12th percentile. The 90% band contained both outturns — **seven weeks running** — but only just.

**Diagnosis — I am chasing the last observed week.** Case percentile history: ~87th (08-11), ~17–24th (08-18), ~11–13th (08-25), ~84th (09-01), ~61st (09-08), **~6th (09-15)**. That alternating pattern is not random error around a smooth trend; it is the signature of a series that oscillates and a forecaster who sets λ₀ from the freshest week. Last week I raised λ₀ to 86/day *above* the 7-day rate (85.14) explicitly because the level had "come in at or above the top of the short-window evidence three weeks running" — and the level immediately fell to 71.6/day. Corrections applied this week:

1. **λ₀ is shrunk back toward the longer window, not set at the freshest reading.** The last complete week reads 71.57/day, the endpoint-exact short windows 67–71.6/day, the 14-day 78.00/day, the 28-day 77.00/day. I take **λ₀ = 72.0**, i.e. essentially the complete-week figure and *above* every short window, deliberately refusing to extrapolate the within-week downward drift to its endpoint.
2. **The trend ratio is damped hard.** The three freshest matched windows say 0.874/week; I use a first-step ratio of 0.98 and a four-week geometric mean of **0.969**, which is the six-week regression central estimate, not the momentum estimate.
3. **Intervals are widened.** The six-week case residual sd rose from 0.0829 to **0.1016**/week and the death sd from 0.1114 to **0.1122**/week, purely from the data. I pass those through with only a small further adjustment and a right skew, rather than last week's 1.20× blanket inflation — the fit is now wide enough on its own.

**Retained judgements.** The **07-22 dump** (+369 cases / +236 deaths in one day) is still a one-off — no recurrence in the 58 days to 09-18 — kept in the anchor, excluded from every forward rate. The **08-05 row** (cases "1", deaths "850", recovered "1") remains a mis-parsed grid and is excluded from every window. The **08-06 row** is left in the cumulative series but not used as a rate endpoint.

---

## 4. DRC — the data window used

**Daily flow, 09-05 → 09-18** (curated except where flagged):

| date | wkday | cases | Δ | deaths | Δ | recovered | isolation |
|---|---|---|---|---|---|---|---|
| **09-05** | Sat | **6604** | +82 | **3175** | +41 | 1548 | 851 |
| 09-06 | Sun | 6686 | +82 | 3226 | +51 | 1563 | 819 |
| 09-07 | Mon | 6757 | +71 | 3267 | +41 | 1590 | 813 |
| 09-08 | Tue | 6843 | +86 | 3310 | +43 | 1611 | 833 |
| 09-09 | Wed | 6942 | +99 | 3349 | +39 | 1647 | 823 |
| 09-10 | Thu | 7022 | +80 | 3398 | +49 | 1671 | 837 |
| 09-11\* | Fri | 7113 | +91 | 3437 | +39 | — | — |
| **09-12\*** | Sat | **7200** | +87 | **3475** | +38 | *(7 — mis-parse)* | — |
| 09-13 | Sun | 7258 | **+58** | 3510 | +35 | 1726 | 905 |
| 09-14\* | Mon | 7345 | +87 | 3545 | +35 | 1753 | **938** |
| 09-15 | Tue | 7404 | **+59** | 3577 | +32 | 1776 | 930 |
| 09-16 | Wed | 7475 | +71 | 3605 | **+28** | **1798** | 905 |
| 09-17\* | Thu | 7541 | +66 | 3639 | +34 | *(7 — mis-parse)* | — |
| **09-18\*** | Fri | **7614** | **+73** | **3676** | +37 | — | — |

\* parser-fallback rows (SitRep N°120 / 121 / 123 / 126 / 127); see the anchor caveat in §2.

Increment check: 58+87+59+71+66+73 = **414** = 7614 − 7200 ✔. Deaths 35+35+32+28+34+37 = **201** = 3676 − 3475 ✔.

**Trailing-7-day case totals, V(d) − V(d−7), over the last month** (gap-immune, no interpolation):

| ending | 08-22 | 08-25 | 08-28 | 08-31 | 09-03 | 09-05 | 09-09 | 09-12 | 09-14 | 09-16 | 09-18 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cases | 569 | 505 | **487** | 530 | 573 | 563 | **600** | 596 | 588 | 533 | **501** |

The full daily sequence 08-22 → 09-18 is 569, 563, 551, 505, 504, 488, 487, 527, 516, 530, 537, 548, 573, 577, 563, 586, 571, 593, 600, 586, 591, 596, 572, 588, 561, 533, 519, 501. **Mean = 15435/28 = 551.25.** This is the single most important fact in the file: the level troughed at 487 on 08-28, peaked at 600 on 09-09, and is now back at 501. The current reading is **at the previous trough, not below it**.

**Friday-aligned weekly series** (aligned on the anchor weekday, complete weeks, no interpolation):

| Friday | cases | Δcases | deaths | Δdeaths | Δd/Δc |
|---|---|---|---|---|---|
| 08-07 | 4209 | — | 1916 | — | — |
| 08-14 | 4843 | 634 | 2272 | 356 | 0.5615 |
| 08-21 | 5458 | 615 | 2606 | 334 | 0.5431 |
| 08-28 | 5945 | 487 | 2862 | 256 | 0.5257 |
| 09-04 | 6522 | 577 | 3134 | 272 | 0.4714 |
| 09-11 | 7113 | 591 | 3437 | 303 | 0.5127 |
| **09-18** | **7614** | **501** | **3676** | **239** | **0.4770** |

---

## 5. DRC cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios

7-day windows compared with the identically-aligned window one week earlier, from cumulative differences (gap-immune):

| ending | window B = V(d) − V(d−7) | one week earlier A = V(d−7) − V(d−14) | ratio B/A |
|---|---|---|---|
| 09-13 | 7258 − 6686 = **572** | 6686 − 6100 = 586 | **0.9761** |
| 09-14 | 7345 − 6757 = **588** | 6757 − 6186 = 571 | **1.0298** |
| 09-15 | 7404 − 6843 = **561** | 6843 − 6250 = 593 | **0.9460** |
| 09-16 | 7475 − 6942 = **533** | 6942 − 6342 = 600 | **0.8883** |
| 09-17 | 7541 − 7022 = **519** | 7022 − 6436 = 586 | **0.8857** |
| 09-18 | 7614 − 7113 = **501** | 7113 − 6522 = 591 | **0.8477** |

Mean of all six = 5.5736/6 = **0.9289**; mean of the three freshest = 2.6217/3 = **0.8739**. Every reading is below 1.0 except one, and they steepen monotonically after 09-14. This is the first time in this forecast series that the matched windows have been essentially uniformly below 1.0.

### 5.2 Longer windows and regressions

- **Fortnight blocks (gap-immune).** 08-21 → 09-04 (14 d): 6522 − 5458 = 1064 → 76.00/day, centre 08-28. 09-04 → 09-18 (14 d): 7614 − 6522 = 1092 → 78.00/day, centre 09-11. Ratio 1092/1064 = 1.02632 over 2 weeks → per week √1.02632 = **1.0131**. *This says mild growth* — because the earlier block contains the 08-28 trough. It is the main counterweight to the matched windows and the reason the decline is damped rather than extrapolated.
- **Three-week blocks.** 08-07 → 08-28 (21 d): 5945 − 4209 = 1736 → 82.67/day. 08-28 → 09-18 (21 d): 7614 − 5945 = 1669 → 79.48/day. Ratio 1669/1736 = 0.96140 over 3 weeks → e^{ln(0.9614)/3} = e^{−0.0131193} = **0.9870**/week.
- **Four-week rate.** 08-21 → 09-18 (28 d): 2156 → **77.00/day**. First fortnight 76.00/day, second 78.00/day.
- **6-week log-linear regression** on Friday-aligned Δcases (634, 615, 487, 577, 591, 501), t = 0…5. ln = 6.452046, 6.421623, 6.188266, 6.357845, 6.381817, 6.216606; Σ = 38.018203, mean = **6.3363672**; Σ(t−2.5)² = 17.5. Σ(t−2.5)·dev = −0.289198 − 0.127884 + 0.074051 + 0.010739 + 0.068175 − 0.299403 = **−0.563520**; slope = −0.563520/17.5 = **−0.0321954** → weekly ratio e^{−0.0321954} = **0.9683**.
- **Regression residual sd.** Residuals +0.035190, +0.036963, −0.164199, +0.037576, +0.093743, −0.039272; Σr² = 0.0413080; /4 → **sd = 0.101622/week** (up from 0.08282 last week). Slope SE = 0.101622/√17.5 = 0.0242925; t₄ = 2.776 → 95% CI on slope ±0.067436 → weekly-ratio CI **[0.9052, 1.0359]**. The CI still contains 1.0.
- **3-week regression** (577, 591, 501): ln 6.357845, 6.381817, 6.216606; mean 6.318756; devs +0.039089, +0.063061, −0.102150; Σ(t−1)² = 2; Σ(t−1)·dev = −0.141239; slope = **−0.0706195** → **0.9318**/week.

**Synthesis.** 1.0131 (fortnight blocks) · 0.9870 (3-week blocks) · 0.9683 (6-week fit) · 0.9318 (3-week fit) · 0.8739 (freshest matched windows). Simple mean of the four independent structural estimates (6-week fit, 3-week fit, fortnight blocks, 3-week blocks) = (0.9683 + 0.9318 + 1.0131 + 0.9870)/4 = 3.9002/4 = **0.975**. Central call: **~0.98/week immediately, steepening to ~0.95** — a real turn, but explicitly *not* the 0.87/week the momentum implies, because the same file shows a 487 → 600 rebound three weeks ago and my median has alternated sides for six weeks (§3).

**A turning point is therefore recognised, not imposed.** Four independent lines support it: matched-window ratios below 1.0 and steepening; a weekday-adjusted 14% drop (§5.4); the death series falling in parallel (§6); and the change being visible in *curated* rows (09-15, 09-16), not only the fallbacks.

### 5.3 Level at the anchor (2026-09-18)

Endpoint-exact windows, all ending at the anchor:

- 09-04 → 09-18 (14 d): 1092 → **78.00/day**
- 09-11 → 09-18 (7 d): 501 → **71.57/day** *(a complete Sat–Fri week — no weekday-composition bias)*
- 09-12 → 09-18 (6 d): 7614 − 7200 = 414 → **69.00/day**
- 09-13 → 09-18 (5 d): 7614 − 7258 = 356 → **71.20/day**
- 09-14 → 09-18 (4 d): 7614 − 7345 = 269 → **67.25/day**
- 09-15 → 09-18 (3 d): 7614 − 7404 = 210 → **70.00/day**
- 09-16 → 09-18 (2 d): 7614 − 7475 = 139 → **69.50/day**

Mean of the six short windows = 418.52/6 = **69.75/day**. The pattern of the last three weeks has **inverted**: the rate no longer rises as the window shortens (82.79 → 85.14 → 87.28 a week ago), it now falls and then flattens (78.00 → 71.57 → ~69.75). The level has genuinely stepped down.

The 2–6 day windows exclude Saturday (weekday mean 80.25, above average), so they are composition-depressed by roughly 1.5/day; adjusting lifts them to ~68.5–72.5/day. The 3-day window 09-16…09-18 covers Wed/Thu/Fri, whose 5-week means (85.0/78.8/83.0, average 82.27) sit *above* the overall daily mean of 78.55 — so its raw 70.00/day corresponds to a weekday-adjusted **≈66.8/day**, the lowest read in the file.

**λ₀ = 72.0 cases/day = 504/week at 2026-09-18.** Set at the complete-week figure (71.57), *above* every short window and every weekday adjustment, and shrunk part-way toward the 14-day rate (78.00). This is a deliberate refusal to extrapolate the within-week drift, given §3.

### 5.4 Corroborating indicators — and one that disagrees

- **Day-of-week structure (reporting-artefact check).** Δcases by weekday over the last five weeks (weeks 1–4 complete, week 5 = 09-13…09-18, Sun–Fri only):

  | | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
  |---|---|---|---|---|---|---|---|
  | wk1 (08-16→08-22) | 76 | 84 | 103 | 82 | 85 | 83 | 56 |
  | wk2 (08-23→08-29) | 70 | 72 | 57 | 81 | 69 | 82 | 96 |
  | wk3 (08-30→09-05) | 59 | 86 | 64 | 92 | 94 | 86 | 82 |
  | wk4 (09-06→09-12) | 82 | 71 | 86 | 99 | 80 | 91 | 87 |
  | **wk5 (09-13→09-18)** | **58** | **87** | **59** | **71** | **66** | **73** | — |
  | mean wk1–4 | 71.75 | 78.25 | 77.5 | 88.5 | 82.0 | 85.5 | 80.25 |
  | **wk5 / mean wk1–4** | **0.808** | 1.112 | **0.761** | **0.802** | **0.805** | **0.854** | — |

  Five of the six week-5 weekdays run 15–24% below their own four-week mean; only Monday is up. Sum-based: week 5 Sun–Fri = 414 against the four-week Sun–Fri mean of 483.5 → **0.856**. **The decline is not a weekday-composition artefact.** Scaling the 6-day total to a full Sun–Sat week (Sun–Fri is 483.5/563.75 = 0.8578 of a week) gives an implied 09-13→09-19 week of **414/0.8578 = 483** against 596 the week before — ratio 0.810, consistent with the Friday-aligned 501/591 = 0.848. No backlog-dump and no testing-step signature anywhere in the table. Five-week weekday means (Sun 69.0, Mon 80.0, Tue 73.8, Wed 85.0, Thu 78.8, Fri 83.0, Sat 80.25; overall daily mean 549.85/7 = 78.55) are the factors used for the 09-19/09-20 back-cast in §3.

- **`national_suspected_cases_in_isolation` — UP 11.5%, and this contradicts the decline.** Weekly means: 08-30…09-05 = 5689/7 = **812.7**; 09-06…09-10 (5 available) = 4125/5 = **825.0**; **09-13…09-16 (4 available) = (905+938+930+905)/4 = 3678/4 = 919.5**. Occupancy had been pinned at 813–825 for three weeks and has now jumped to ~920, including the series maximum (938 on 09-14). More suspected cases are being held while *fewer* are being confirmed. Two readings: (a) laboratory/confirmation throughput has fallen behind, in which case part of the case decline is a reporting artefact and a backlog is accumulating; or (b) case-finding has widened. Either way this is a material **upside** risk and is the main reason the right tails below are fat.
- **`national_cumulative_recovered_cases`** (curated to 09-16): 1671 (09-10) → 1726 (09-13) → 1753 → 1776 → **1798 (09-16)**. Over 09-11…09-16, 127 recoveries in 6 days = **21.2/day**, down from 24.6/day the week before and 26.0/day before that. Recoveries lag confirmations by ~2–3 weeks, so this reflects the late-August/early-September case level and is mildly confirmatory of a plateau rolling over, not of a sharp break.
- **`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **45 days stale**. An unresolved investigation pool of that size against 7614 confirmed cases keeps batch confirmation live; the 07-22 dump (+369 in one day) is the in-repo precedent. Priced into the right tail, not the median.
- **Daily new suspected cases:** last value 270 (08-04), also stale. Suspected deaths: 91 (07-11), 69 days stale.

### 5.5 Central path

λ₀ = **72.0 cases/day (504/week)** at 09-18. Weekly ratios **0.98 / 0.97 / 0.96 / 0.95** (g_k = ln r_k = −0.0202027, −0.0304592, −0.0408220, −0.0512933). Rates: day 0 = 72.000; day 7 = 70.560; day 14 = 68.443; day 21 = 65.705; day 28 = 62.420.

Piecewise-exponential integration (window integral = rate_start × (7/g)(e^{gΔ/7} − 1)):

- **+1 (days 1–9, 09-19…09-27; 9 days).** Days 1–7 at g₁: 72 × (7/−0.0202027)(−0.02) = 72 × 6.929748 = **498.94**. Rate at day 7 = 70.560; days 8–9 at g₂ (Δ=2): factor = (−229.8228)(e^{−0.0087026} − 1) = (−229.8228)(−0.0086648) = 1.991345 → 70.560 × 1.991345 = **140.51**. Total **639.45** → **640**.
- **+2 (days 10–16, 09-28…10-04).** Rate at day 9 = 70.560 × 0.9913352 = 69.949. Days 10–14 (5 d at g₂): factor = (−229.8228)(e^{−0.0217566} − 1) = 4.946086 → 69.949 × 4.946086 = 345.98. Rate at day 14 = 68.443; days 15–16 (2 d at g₃): factor = (−171.4757)(e^{−0.0116634} − 1) = 1.988148 → 68.443 × 1.988148 = 136.08. Total **482.06** → **482**.
- **+3 (days 17–23, 10-05…10-11).** Rate at day 16 = 68.443 × 0.9884044 = 67.649. Days 17–21 (5 d at g₃): factor = (−171.4757)(e^{−0.0291586} − 1) = 4.927530 → 67.649 × 4.927530 = 333.34. Rate at day 21 = 65.705; days 22–23 (2 d at g₄): factor = (−136.4696)(e^{−0.0146552} − 1) = 1.985397 → 65.705 × 1.985397 = 130.45. Total **463.79** → **464**.
- **+4 (days 24–30, 10-12…10-18).** Rate at day 23 = 65.705 × 0.9854517 = 64.749. Days 24–28 (5 d at g₄): factor = (−136.4696)(e^{−0.0366381} − 1) = 4.909049 → 64.749 × 4.909049 = 317.86. Rate at day 28 = 62.420; days 29–30: 62.420 × 1.985397 = 123.93. Total **441.79** → **442**.

Medians **640 / 482 / 464 / 442**; total 30-day new cases **2028**.

Cumulative medians: 7614 + 640 = **8254** → **8736** → **9200** → **9642**.

Weekly-equivalents: +1 = 640 × 7/9 = **497.8**, then 482, 464, 442 — implied ratios 482/497.8 = 0.968, 464/482 = 0.963, 442/464 = 0.953, and 497.8/501 = 0.994 for the first step against the last observed week. Geometric mean over the four weeks = (442/501)^{1/4} = e^{−0.125337/4} = **0.9692/week**, i.e. essentially the six-week regression estimate (0.9683) and well above the 3-week fit (0.9318) and the freshest matched windows (0.8739). The +1 weekly-equivalent of 498 sits just below the last observed week (501) and above the 08-28 trough (487).

**Scenario bracket over the 30-day horizon.** Flat at the complete-week rate 71.57/day → 2147 (cumulative 9761). Flat at the 14-day rate 78.00/day → 2340 (9954). Flat at the 28-day rate 77.00/day → 2310 (9924). Flat at λ₀ = 72 → 2160 (9774). Decline at 0.97/week from 72/day → 72 × 229.8228 × (1 − e^{−0.1305396}) = 72 × 28.1255 = **2025** (9639) — essentially the median. At 0.93/week → 72 × 96.4576 × 0.267375 = 72 × 25.7899 = **1857** (9471). At 0.87/week (momentum sustained) → 72 × 50.2649 × 0.449387 = 72 × 22.5883 = **1626** (9240). Re-acceleration at 1.05/week from 78/day → 78 × 143.4715 × 0.2325661 = 78 × 33.3652 = **2602** (10216). The median (2028) sits between "flat at λ₀" and "0.93/week", well inside the bracket.

---

## 6. DRC deaths — CFR read (arithmetic)

**Level at the anchor.** Windows ending 09-18:
- 09-04 → 09-18 (14 d): 3676 − 3134 = 542 → **38.71/day**
- 09-11 → 09-18 (7 d): 239 → **34.14/day**
- 09-12 → 09-18 (6 d): 3676 − 3475 = 201 → **33.50/day**
- 09-13 → 09-18 (5 d): 3676 − 3510 = 166 → **33.20/day**
- 09-14 → 09-18 (4 d): 3676 − 3545 = 131 → **32.75/day**
- 09-15 → 09-18 (3 d): 3676 − 3577 = 99 → **33.00/day**
- 09-16 → 09-18 (2 d): 3676 − 3605 = 71 → **35.50/day**

Mean of the six short = 202.09/6 = **33.68/day**. The death rate has fallen from 42.86/day (week to 09-12) to 34.14/day (week to 09-18), a −20% move that mirrors the case move. **λ_D = 34.0 deaths/day (238/week)** — the complete-week figure, just above the six-window mean (33.68), well below the 14-day rate (38.71). Trailing-7 death totals over the last week: 300 (09-12), 284, 278, 267, 256, 241, **239 (09-18)** — a monotone six-day fall.

**Death growth.** Friday-aligned weekly deaths 356, 334, 256, 272, 303, **239**.
- **6-week log-linear regression.** ln = 5.874930, 5.811140, 5.545177, 5.605802, 5.713732, 5.476464; Σ = 34.027245, mean = **5.6712075**. Σ(t−2.5)·dev = −0.509308 − 0.209900 + 0.063016 − 0.032703 + 0.063788 − 0.486860 = **−1.111967**; slope = −1.111967/17.5 = **−0.0635410** → ratio **0.9384**/week. Residuals +0.044869, +0.044620, −0.157802, −0.033635, +0.137836, −0.035891; Σr² = 0.0503238; /4 → **sd = 0.112165/week**; slope SE = 0.026813; t₄ = 2.776 → ±0.074433 → 95% CI on the ratio **[0.8711, 1.0110]**.
- **Fortnight blocks.** 08-21 → 09-04: 3134 − 2606 = 528 → 37.71/day (centre 08-28). 09-04 → 09-18: 542 → 38.71/day (centre 09-11). Ratio 542/528 = 1.02652 over 2 weeks → √ = **1.0132**/week — the same "blocks say up, weeks say down" tension as the cases.
- **Three-week blocks.** 08-07 → 08-28: 2862 − 1916 = 946. 08-28 → 09-18: 3676 − 2862 = 814. Ratio 814/946 = 0.86047 over 3 weeks → e^{−0.150257/3} = **0.9512**/week.
- **3-week regression** (272, 303, 239): ln 5.605802, 5.713732, 5.476464; mean 5.598666; Σ(t−1)·dev = −0.007136 − 0.122202 = −0.129338; slope = **−0.0646690** → **0.9374**/week.
- **Matched death windows** (7-day vs prior 7-day): 09-13 284/276 = 1.029; 09-14 278/260 = 1.069; 09-15 267/271 = 0.985; 09-16 256/277 = 0.924; 09-17 241/303 = 0.795; 09-18 239/303 = 0.789. Mean 0.9318; freshest three 0.836.

Central death growth **≈0.95–0.97/week**, a genuine decline, materially below last week's 0.98–1.00 read.

**Crude cumulative CFR:** 2325/4945 = 0.470 (08-15) · 3175/6604 = 0.4808 (09-05) · 3475/7200 = 0.4826 (09-12) · **3676/7614 = 0.4828 (09-18)** — flat at ~0.48 for five weeks.

**Same-window incremental death:case ratio (Friday-aligned):**

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 08-07 → 08-14 | 356 | 634 | 0.5615 |
| 08-14 → 08-21 | 334 | 615 | 0.5431 |
| 08-21 → 08-28 | 256 | 487 | 0.5257 |
| 08-28 → 09-04 | 272 | 577 | 0.4714 |
| 09-04 → 09-11 | 303 | 591 | 0.5127 |
| **09-11 → 09-18** | **239** | **501** | **0.4770** |
| 09-04 → 09-18 (14 d) | 542 | 1092 | 0.4963 |
| 08-28 → 09-18 (21 d) | 814 | 1669 | 0.4877 |
| 08-21 → 09-18 (28 d) | 1070 | 2156 | 0.4963 |

**Point estimate 0.49** (the 14-day 0.4963, the 21-day 0.4877 and the 28-day 0.4963 all cluster there); **working band [0.42, 0.58]**.

**Lagged (1-week) death:case ratio** — deaths in the week ending t against cases in the week ending t−7:
- deaths 08-21 (334) / cases 08-14 (634) = **0.527**
- deaths 08-28 (256) / cases 08-21 (615) = **0.416**
- deaths 09-04 (272) / cases 08-28 (487) = **0.559**
- deaths 09-11 (303) / cases 09-04 (577) = **0.525**
- deaths 09-18 (239) / cases 09-11 (591) = **0.404**
Mean of five = 2.4311/5 = **0.4862**; last three = 0.496. On the Friday alignment this ratio is noisier (0.40–0.56) than it was on the Saturday alignment last week (±6%), so it is down-weighted in the blend. **Use 0.49.**

**Resolved-outcome CFR (computed at 09-16, the last curated date):** 3605/(3605 + 1798) = 3605/5403 = **0.6672**, down from 0.6704 (09-10) and 0.6723 (09-05). **Unresolved confirmed pool at 09-16 = 7475 − 3605 − 1798 = 2072 cases**, which at a 0.667 eventual CFR alone owes **~1382 further deaths**. This is why the near-term death floor is sticky and why weekly deaths are not bounded above by weekly new cases.

**Central path — three independent methods, then a blend.**

- *(A) Same-window ratio, drifting 0.490 → 0.485, applied to the case medians.* 640 × 0.490 = 313.6; 482 × 0.488 = 235.2; 464 × 0.487 = 225.9; 442 × 0.485 = 214.4. Total **989.1**.
- *(B) Direct death-series extrapolation* from λ_D = 34.0/day (238/week) at 09-18 with weekly ratios **0.97 / 0.96 / 0.96 / 0.95**: +1 = 34.0 × 6.894684 + (34.0 × 0.97) × 1.988148 = 234.42 + 65.57 = **300.0**; +2 = 32.598 × 4.927530 + 31.661 × 1.988148 = 160.63 + 62.95 = **223.6**; +3 = 31.294 × 4.927530 + 30.395 × 1.985397 = 154.20 + 60.34 = **214.5**; +4 = 29.953 × 4.909049 + 28.875 × 1.985397 = 147.03 + 57.33 = **204.4**. Total **942.5**.
- *(C) Lagged ratio 0.49 applied to the case path shifted back one week*: +1 ← cases 09-10…09-18 (9 d) = 7614 − 7022 = 592 → 290.1; +2 ← cases days 1–7 = 498.94 → 244.5; +3 ← cases days 8–14 = 140.51 + 345.98 = 486.49 → 238.4; +4 ← cases days 15–21 = 136.08 + 333.34 = 469.42 → 230.0. Total **1003.0**.

The three bracket 943–1003. Blend with weights 1 / 1 / 0.5 (A and B are the structurally distinct extremes; C shares its case input with A and is noisier on this alignment):
+1 = (313.6 + 300.0 + 145.05)/2.5 = **303.5**; +2 = (235.2 + 223.6 + 122.25)/2.5 = **232.4**; +3 = (225.9 + 214.5 + 119.20)/2.5 = **223.8**; +4 = (214.4 + 204.4 + 115.00)/2.5 = **213.5**.

Rounded: **305 / 232 / 224 / 214** (total **975**). Cumulative: 3676 → **3981** → **4213** → **4437** → **4651**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied lagged ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 | **305** | 3981 | 305/640 = 0.477 | 305/592 = 0.515 | 3981/8254 = 0.4823 |
| +2 | **232** | 4213 | 232/482 = 0.481 | 232/499 = 0.465 | 4213/8736 = 0.4823 |
| +3 | **224** | 4437 | 224/464 = 0.483 | 224/486 = 0.460 | 4437/9200 = 0.4823 |
| +4 | **214** | 4651 | 214/442 = 0.484 | 214/469 = 0.456 | 4651/9642 = 0.4824 |

All four same-window ratios (0.477–0.484) sit inside the observed 0.471–0.562 range at its recent end and well inside the working band [0.42, 0.58]. Implied lagged ratios (0.456–0.515) sit inside the observed 0.404–0.559. Weekly-equivalent new deaths: 305 × 7/9 = 237.2 (vs 239 observed), then 232, 224, 214 → implied weekly ratios 0.992, 0.978, 0.966, 0.955, straddled by the 6-week regression (0.938), the 3-week fit (0.937) and the fortnight blocks (1.013). Implied cumulative CFR is flat at 0.482, bounded well below the 0.667 resolved-outcome ratio.

Floor sanity: the +1 median needs 305 deaths in 9 days = 33.9/day, against 34.14/day observed over the last 7 days and 38.71/day over the last 14 — i.e. "hold at the current level for a week, then decline with the cases". Capacity sanity: the whole 30-day death total of 975 is below the ~1382 owed by the 2072-case unresolved pool alone, so nothing in this path requires newly reported cases to die.

---

## 7. DRC intervals

Bands are placed on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are multipliers on the window total; cumulative bands are built by summing the weekly deviations from the median and shrinking the running sum by **1.00 / 0.95 / 0.92 / 0.90** (trend error dominates and is near-perfectly correlated across weeks).

**Width calibration from the fit.** The 6-week case fit has residual sd **0.101622/week**, n = 6, Σ(t−t̄)² = 17.5, centred at t = 2.5 (the week ending 08-28). The horizon week-endings sit k = 6.286, 7.286, 8.286, 9.286 weeks past that centre (the +1 window ends 9/7 = 1.286 weeks past the last observation at t = 5). Prediction sd = 0.101622 × √(1 + 1/6 + k²/17.5) = **0.18805, 0.20826, 0.22926, 0.25086**, giving 90% multipliers (× exp(±1.645 sd)) of ×(0.734, 1.363) at +1 rising to ×(0.662, 1.511) at +4, and 50% multipliers (±0.6745 sd) of ×(0.881, 1.135) to ×(0.844, 1.184). The death fit sd is 0.112165/week → prediction sd 0.20756, 0.22987, 0.25305, 0.27689 → 90% ×(0.711, 1.407) to ×(0.634, 1.577).

Unlike last week I do **not** apply a large blanket inflation: the residual sd has itself risen from 0.0829 to 0.1016 (cases), so the fit now carries much of the uncertainty that had to be added by hand before. I use widths within a few percent of the statistical values for cases, and compress deaths slightly (~0.95× log-width, because the 2072-case unresolved pool makes the death floor sticky), with the right tail fatter than the left. The structural reasons for keeping the right tail fat, and for not narrowing despite a clear trend signal, are:

1. **Trend-direction uncertainty is still genuinely two-sided.** The 6-week regression CI is [0.905, 1.036] and contains 1.0; the fortnight blocks say **+1.3%/week**; the 3-week blocks −1.3%; the 3-week fit −6.8%; the freshest matched windows −12.6%. And the file records a 487 → 600 → 501 oscillation in four weeks.
2. **Isolation occupancy jumped 11.5%** (825.0 → 919.5, series max 938 on 09-14) while confirmations fell. If confirmation throughput is the binding constraint, a catch-up release would land inside the horizon. This is the strongest single upside argument and it is new this week.
3. **Anchor-row extraction fragility.** The curated series stops at 09-16 and was not re-downloaded; 09-17 and 09-18 are SitRep parser fallbacks with only 2–3 grid indicators, and the 09-17 row's `recovered` value is a demonstrable mis-parse ("7" against 1798 on 09-16). Last week's equivalent fallbacks were vindicated, but a 1–2% anchor error would shift the whole path.
4. **Batch confirmation.** 13,393 suspected cases were under investigation at the last measurement (08-04, now **45 days stale**); the 07-22 precedent added +369 cases and +236 deaths in a single day. A repeat would blow through any statistically-derived upper bound.
5. **Forecaster bias.** My median has alternated ~84th / ~61st / ~6th percentile over three weeks. The band must be wide enough to absorb the fact that I am systematically chasing the last week.

Multipliers implied by the published numbers, on the window total:

| horizon | cases 50% | cases 90% | deaths 50% | deaths 90% |
|---|---|---|---|---|
| +1 | ×(0.891, 1.133) | ×(0.750, 1.344) | ×(0.902, 1.115) | ×(0.787, 1.328) |
| +2 | ×(0.840, 1.172) | ×(0.685, 1.494) | ×(0.862, 1.164) | ×(0.690, 1.444) |
| +3 | ×(0.830, 1.185) | ×(0.668, 1.530) | ×(0.848, 1.183) | ×(0.665, 1.509) |
| +4 | ×(0.814, 1.199) | ×(0.633, 1.584) | ×(0.836, 1.201) | ×(0.640, 1.589) |

Resulting **case new** bands: +1 480/570/**640**/725/860 · +2 330/405/**482**/565/720 · +3 310/385/**464**/550/710 · +4 280/360/**442**/530/700.
- +1 lo90 480 over 9 days = 53.3/day (weekly-equivalent 373), a 26% break below the anchor rate and far below the 487 trough week — this is the "decline accelerates to ~0.85/week" floor.
- +1 hi90 860 over 9 days = 95.6/day (weekly-equivalent 669) — above the highest trailing-7 ever recorded (600, on 09-09). This is the backlog-release / isolation-pool-confirmation corner, kept live by the 11.5% jump in isolation occupancy and the 45-day-stale 13,393-case investigation pool.
- +4 hi90 700/week = 100/day, +39% on the anchor rate — full re-acceleration, the mirror of the 487 → 600 rebound observed three weeks ago.
- +4 lo90 280/week = 40/day, −44% on the anchor rate, implying a sustained ~0.86/week decline for four weeks — i.e. the current momentum ratio (0.848) simply continuing.

Resulting **death new** bands: +1 240/275/**305**/340/405 · +2 160/200/**232**/270/335 · +3 149/190/**224**/265/338 · +4 137/179/**214**/257/340.
- +1 lo90 240 over 9 days = 26.7/day, below every 7-day death rate observed since early August (lowest 34.1/day) but above the lowest single-day increment (+23 on 09-03). A genuine floor.
- +4 lo90 137/week = 19.6/day is hard to reconcile with the ~1382 deaths owed by the 2072-case unresolved pool, which is precisely why it is the 5th percentile and not the median.
- +4 hi90 340/week = 48.6/day, above anything yet observed on a sustained basis — the "deaths follow a case re-acceleration with a one-week lag, on a rising CFR" corner.

Widths:
- cases new — 90%: 380, 390, 400, 420 · 50%: 155, 160, 165, 170
- cases cumulative — 90%: 380, 731, 1077, 1431 · 50%: 155, 300, 442, 585
- deaths new — 90%: 165, 175, 189, 203 · 50%: 65, 70, 75, 78
- deaths cumulative — 90%: 165, 323, 487, 659 · 50%: 65, 128, 193, 259

All eight sequences are strictly increasing with horizon. Note that the +1 `new` window is **9 days** against 7 for the others, so its width is the least comparable; on a per-day basis the case-new 90% widths are 42.2, 55.7, 57.1, 60.0 — also strictly increasing.

**CFR coherence at the bounds (+4):** hi90 deaths 5050 / median cases 9642 = 0.524 and / hi90 cases 10508 = **0.4806**; lo90 deaths 4391 / median cases 9642 = 0.455 and / lo90 cases 9077 = **0.4838**. All below the 0.667 resolved-outcome ceiling and around the 0.49 incremental ratio. **Upper-tail capacity check:** the +4 hi90 death increment is 5050 − 3676 = 1374, against ~1382 owed by the unresolved pool plus (10508 − 7614) × 0.49 = 1418 from hi90 new cases, i.e. ~2800 available — feasible, not arithmetically impossible.

---

## 8. Uganda

**Eighth consecutive week with no new case data. `dashboard_updated_relative` has moved 7 → 10 → 21 → 28 → 35 → 42 → 49 → "Updated 56 days ago" while `dashboard_as_of_date` stays at 2026-07-28, and the snapshot CSV is byte-unchanged for a third week. This remains a hazard-of-reintroduction statement, not a curve extrapolation. Medians are "no change"; the upper tails carry all the content.**

Evidence from `numerical_data_uganda_cases.csv` (66 rows, read in full): cumulative confirmed 1 (05-15) → 19 (06-05) → **20 (06-21, +1)**, then **0 new on every one of the 37 days from 06-22 to 07-28**. From the last confirmed case (06-21, doy 172) to forecast_date (09-22, doy 265) is **93 days**, 51 days beyond the 42-day (2 × 21) end-of-outbreak clock — but that clock cannot be run on a dashboard that stopped publishing case data 56 days ago.

Evidence from the 07-28 snapshot: active contacts under follow-up **0**; 821 of 831 listed contacts completed 21-day follow-up; current admissions **0**; 18 recoveries + 2 deaths = 20, so **all known cases are resolved and no deaths are pending**; 15 imported / 5 local; 5465 travellers screened; 604 alerts / 594 verified; total persons tested 3525.

**Case-hazard arithmetic.** 0 detected events in 06-21 → 07-28 = 37 days = **5.286 weeks** (the case-observation window has not lengthened, so the point estimate is unchanged for an eighth week). Jeffreys/Gamma(0.5) posterior mean = 0.5/5.286 = **0.0946 events/week** (rule-of-three 95% upper = 3/5.286 = 0.568/week). P(≥1 case in any single week) = 1 − e^{−0.0946} = **0.090** ≪ 0.25 → **median = lo50 = lo90 = 0 new cases and 0 new deaths at every horizon.**

Expected unobserved events since the anchor, μ = 0.0946 × (days/7); P(≥1) = 1 − e^{−μ}:
+1 (61 d = 8.714 wk) μ = 0.8244 → **0.5615**; +2 (68 d = 9.714 wk) μ = 0.9190 → **0.6011**; +3 (75 d = 10.714 wk) μ = 1.0136 → **0.6371**; +4 (82 d = 11.714 wk) μ = 1.1082 → **0.6699**.

**Publication hazard, conditioned on what has been observed.** Because the metric is the **reported** count, each of the above must be multiplied by P(the dashboard publishes case data by the horizon). 56 days (8.0 weeks) of freeze with no resumption → Jeffreys resumption hazard 0.5/8.0 = **0.0625/week** (down from 0.0714 last week — another quiet week correctly shrinks it). The horizons are only **5, 12, 19 and 26 days after forecast_date**, so those are the only windows in which resumption can still occur. P(resumed) = 1 − e^{−0.0625 × wk}: +1 (0.714 wk) 0.0436; +2 (1.714) 0.1016; +3 (2.714) 0.1560; +4 (3.714) 0.2072. Inflated ~1.5× (a periodic refresh, a formal end-of-outbreak declaration, or a new detection would each trigger an update, and the scraper is still fetching a live page — `dashboard_updated_relative` advances every run): **P(publish) = 0.065 / 0.152 / 0.234 / 0.311.**

P(≥1 reported) = 0.5615 × 0.065 = **0.0365**; 0.6011 × 0.152 = **0.0914**; 0.6371 × 0.234 = **0.1491**; 0.6699 × 0.311 = **0.2083**.

- **hi50 (75th pct).** Requires P(≥1) > 0.25. None of the four reaches it (+4 = 0.208 is the closest). → **hi50 cumulative cases = 20 at every horizon**, and hi50 new cases = 0.
- **hi90 (95th pct).** Required conditional P(cluster ≥ k | ≥1 reported) = 0.05 / P(≥1 reported) = **1.370 (>1, i.e. strictly 0), 0.547, 0.335, 0.240**. Cluster-size distribution from in-repo evidence only: the case series contains single-day batches of **+6** (06-02), **+3** (05-24 and 06-05) and **+2** (05-25), and 5 local cases arose from 15 importations (secondary ratio 0.33), so mean cluster ≈ 3 with a long right tail; reading that tail gives P(≥2|≥1) ≈ 0.62, P(≥3|≥1) ≈ 0.44, P(≥4|≥1) ≈ 0.33, P(≥5|≥1) ≈ 0.24, P(≥6|≥1) ≈ 0.18. Matching the four requirements gives k ≈ 0, 2, 4, 5.
  I widen to k = **2, 4, 6, 8** → **hi90 cumulative cases 22, 24, 26, 28**. Two reasons for widening above the arithmetic: (i) the cluster tail rests on four observed batches; (ii) the resumption hazard is lumpy — a single update could dump everything accrued at once. Unlike last week, DRC importation pressure is now a *mitigating* factor rather than an aggravating one (the source epidemic fell ~15% this week, §5), which is why at **matching dates** this week's tails are one case tighter than last week's: 09-27 22 (vs 24), 10-04 24 (vs 26), 10-11 26 (vs 28).
- **hi90 weekly-new cases = 2, 3, 4, 4.** At +1, "new" is by definition cumulative − anchor over the full 61-day window, so it must equal 22 − 20 = 2. At +2…+4 the 7-day increments have P(≥1) ≈ 0.05–0.08, so the arithmetic 95th percentile is 1–2; I carry 3–4 to reflect dump-timing and cluster-tail uncertainty, so the upper bound does not collapse.
- **Deaths.** All 20 cases resolved (18 recoveries + 2 deaths), 0 current admissions, 0 active contacts ⇒ no deaths pending among known cases ⇒ median/lo50/lo90/hi50 new deaths 0 and cumulative 2 throughout. hi50 stays 2 because P(≥1 death reported) ≈ 0.208 × ~0.4 = 0.083 < 0.25 even at +4. hi90 new deaths **1, 1, 1, 2**; hi90 cumulative deaths **3, 3, 3, 4**. At +1 the arithmetic P(≥1 death) ≈ 0.0365 × 0.4 = 0.015 is below 0.05, so hi90 = 3 is a deliberately conservative (wide) rounding rather than a strict quantile — the instruction not to let a near-zero median collapse the upper bound applies here. Consistency check: at +4 that is 2 extra deaths against 8 extra cases = **0.25**, between Uganda's observed 2/20 = 0.10 (early-detected importations) and DRC's ~0.48.

**Where the data were too thin for a defensible forecast.** Uganda's case series has not advanced in eight weeks. The medians are not a curve forecast — they are the statement "the most likely reported count is unchanged, because there is nothing to report and no one reporting." Any Uganda number in this file should be read as a hazard bound, not an epidemic projection.

---

## 9. Key assumptions and limitations

1. **The DRC central path is now a genuine but heavily damped decline (weekly ratios 0.98 / 0.97 / 0.96 / 0.95, geometric mean 0.969/week), replacing last week's flat-with-upward-tilt.** The evidence is the trailing-7 case series falling 596 → 572 → 588 → 561 → 533 → 519 → **501** over six days, six matched-window ratios essentially all at or below 1.0 (0.976, 1.030, 0.946, 0.888, 0.886, 0.848), a weekday-adjusted drop of ~14% that survives composition checks, and a parallel −20% move in deaths. **The turning point is recognised, not imposed** — but it is damped to roughly the six-week regression rate (0.968) rather than the momentum rate (0.874), because the same file shows a 487 → 600 rebound in the preceding three weeks and the fortnight blocks still read **+1.3%/week**.
2. **λ₀ = 72.0 cases/day and 34.0 deaths/day at 2026-09-18.** Cases: seven endpoint-exact windows give 78.00 (14 d), 71.57 (7 d, a complete Sat–Fri week), 69.00, 71.20, 67.25, 70.00, 69.50 (6→2 d); the six short windows average 69.75 and the rate now *falls* as the window shortens — the inverse of the last three weeks. λ₀ is set at the complete-week figure, above every short window, and shrunk part-way toward the 14-day rate. Deaths: 38.71 (14 d), 34.14 (7 d), 33.50/33.20/32.75/33.00/35.50 (6→2 d), six-window mean 33.68.
3. **The prior median was ~27% too high on cases and ~21% too high on deaths** (best estimates at 09-20: cases ≈7747 vs a median of 7895, ≈6th percentile; deaths ≈3744 vs 3800, ≈12th percentile). Percentile history (cases): ~87th (08-11), ~17–24th (08-18), ~11–13th (08-25), ~84th (09-01), ~61st (09-08), **~6th (09-15)**. The 90% band has contained the outturn seven weeks running, so width calibration is sound; the median error alternates sides because I set λ₀ from the freshest week in an oscillating series. This week's correction is explicit shrinkage of both level and trend toward the multi-week estimates.
4. **The anchor rests on parser fallbacks for its last two days, and one field in a fallback row is demonstrably mis-parsed.** Curated series end 09-16 (7475 / 3605 / 1798 / 905, not re-downloaded this run); 09-17 (7541 / 3639) and 09-18 (7614 / 3676) come from SitRep N°126 and N°127, and N°126's `recovered` value of "7" is impossible. Cases/deaths are retained because their increments (+66/+34, +73/+37) are unremarkable and because **last week's fallback rows 09-11 and 09-12 have now been vindicated** by the curated series advancing past them unchanged. All recovered-based statistics are computed at **09-16**.
5. **Deaths use a blend of three methods, not a single CFR.** (A) same-window ratio 0.490→0.485 on the case medians → 989 total; (B) direct death-series extrapolation at 0.97/0.96/0.96/0.95 from 238/week → 943; (C) the 1-week-**lagged** death:case ratio of **0.49** (observed 0.527, 0.416, 0.559, 0.525, 0.404) applied to the case path shifted back a week → 1003. Weighted 1/1/0.5 → **305 / 232 / 224 / 214**.
6. **The same-window death:case ratio is stable at ~0.49.** Observed 0.562, 0.543, 0.526, 0.471, 0.513, **0.477** over six Friday-aligned weeks; 14-day 0.496, 21-day 0.488, 28-day 0.496. Point estimate **0.49**, band [0.42, 0.58]. Implied forecast ratios 0.477–0.484. Weekly deaths are not capped by weekly new cases: **2072 confirmed cases were unresolved at 09-16, owing ~1382 further deaths** at the observed 0.667 resolved-outcome CFR — more than the 975 deaths the whole 30-day median path requires.
7. **One indicator actively contradicts the decline: isolation occupancy is up 11.5%.** `national_suspected_cases_in_isolation` weekly means went 812.7 (08-30…09-05) → 825.0 (09-06…09-10) → **919.5 (09-13…09-16)**, including the series maximum 938 on 09-14. More suspected cases held, fewer confirmed, is consistent with a confirmation-throughput bottleneck building a backlog. This is the principal reason the upper tails are fat and the bands were not narrowed despite a clearer trend signal. The 07-22 dump (+369 cases / +236 deaths) remains the in-repo precedent for what a backlog release looks like; no recurrence in 58 days.
8. **No weekday reporting artefact explains the decline.** The five-week day-of-week table (§5.4) shows five of six week-5 weekdays running 0.76–0.85 of their own four-week mean, with only Monday above. Sum-based, week 5's Sun–Fri is 0.856 of the four-week Sun–Fri baseline. The decline is in the data, not in the calendar.
9. **Interval widths are close to the statistical fit this week, not heavily inflated.** The case residual sd rose from 0.0829 to **0.1016**/week and the death sd from 0.1114 to **0.1122**/week, so the fit now carries most of the uncertainty by itself; I applied only a small adjustment with a right skew, and forced widths strictly increasing with horizon. Reasons for keeping the right tail fat are in §7: a regression CI [0.905, 1.036] containing 1.0 against fortnight blocks at +1.3%/week, the isolation-occupancy jump, a parser-derived anchor, a 45-day-stale 13,393-case investigation pool, and my own alternating median bias.
10. **Uganda's hi50 collapses to the anchor at every horizon for a second week.** With 56 days of publication freeze the conditional resumption hazard falls to 0.0625/week and P(≥1 reported case) peaks at 0.208 at +4, below the 0.25 needed to move the 75th percentile. The hi90 cluster exponents were widened above their arithmetic values (k = 2/4/6/8 against 0/2/4/5) for cluster-tail thinness and lumpy publication, but at matching dates they are one case tighter than last week — an eighth quiet week plus a source epidemic that is now shrinking rather than growing.
11. **Uganda's hi50 new-cases column is 0 while hi90 cumulative rises to 28.** Both are correct marginal quantiles — of an increment and of a level respectively — and marginal quantiles do not chain into a single path. Stated explicitly rather than smoothed over.
12. **The +1 window is 9 days (2026-09-19 … 2026-09-27), not 7.** This is handled explicitly in every rate integration (§5.5, §6) and means the +1 `new` figures are not directly comparable with +2…+4; the weekly-equivalent of the +1 case median is 640 × 7/9 = 498 and of the +1 death median 305 × 7/9 = 237. Absolute interval widths are still strictly increasing with horizon, and so are the per-day widths.
13. **No qualitative/narrative source exists in this repository**, so interval widths could not be informed by response-capacity, vaccination-coverage, insecurity or data-contestation reporting. This is a pure time-series read. In particular, nothing in the repo explains *why* confirmations fell while isolation occupancy rose.
14. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover. Reported confirmed cases are a lower bound on true infections. No forecast is offered for any other country: nothing in the repository documents transmission elsewhere.

---

## 10. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths strictly increasing with horizon for every country × metric × type. DRC widths listed in §7 (cases new 90%: 380, 390, 400, 420; cases cumulative 90%: 380, 731, 1077, 1431; deaths new 90%: 165, 175, 189, 203; deaths cumulative 90%: 165, 323, 487, 659; 50% widths likewise). Uganda: cases-cumulative 90% widths 2, 4, 6, 8 and 50% widths 0, 0, 0, 0; cases-new 90% widths 2, 3, 4, 4; deaths-cumulative and deaths-new 90% widths 1, 1, 1, 2. ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 minimum 8094 > 7614; DRC deaths lo90 minimum 3916 > 3676; Uganda lo90 = 20 and 2 = the anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 7614 + 640 + 482 + 464 + 442 = **9642** ✔; DRC deaths 3676 + 305 + 232 + 224 + 214 = **4651** ✔; Uganda 20 + 0×4 = 20 ✔ and 2 + 0×4 = 2 ✔.
- At +1, cumulative = anchor + new at **every** quantile: DRC cases 7614 + 480/570/640/725/860 = 8094/8184/8254/8339/8474 ✔; DRC deaths 3676 + 240/275/305/340/405 = 3916/3951/3981/4016/4081 ✔; Uganda cases 20 + 0/0/0/0/2 = 20/20/20/20/22 ✔; Uganda deaths 2 + 0/0/0/0/1 = 2/2/2/2/3 ✔.
- Implied DRC cumulative CFR is flat at 0.4823 / 0.4823 / 0.4823 / 0.4824 against an anchor of 0.4828, bounded above by the 0.667 resolved-outcome ratio; implied same-window death:case ratios 0.477, 0.481, 0.483, 0.484 against nine observed windows spanning 0.471–0.562 (most recent 0.477, 14-day 0.496, 21-day 0.488) and a working band [0.42, 0.58]. Bound-level CFRs at +4 range 0.455–0.524, all below the resolved ceiling; the +4 hi90 death increment (1374) is below available capacity (~2800). ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 data rows + header; header matches the specified schema and the row structure of `forecasts/numbers/2026-09-15.csv` exactly. ✔
- Horizon dates are the four Sundays 09-27 / 10-04 / 10-11 / 10-18, all on/after forecast_date 2026-09-22, weekday verified by day-of-year arithmetic anchored on the Uganda metadata string "Tuesday, 28 July 2026" (doy 209); DRC `days_from_anchor` 9/16/23/30 (the +1 window is 9 days, handled explicitly in the rate integration), Uganda 61/68/75/82. ✔
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `forecasts/numbers/2026-09-15.csv`. ✔
