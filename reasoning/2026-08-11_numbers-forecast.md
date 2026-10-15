# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-11 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-08-11.csv`
**Prior companions:** `reasoning/2026-08-04_numbers-forecast.md` + `forecasts/numbers/2026-08-04.csv`, and `reasoning/2026-07-28_numbers-forecast.md`. Used as priors and scored in §3 — not copied. **The trend direction is changed this week; see §5.**

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-08-08** (78 rows); also recovered, suspected (daily), suspected-in-isolation, suspected-under-investigation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now run to **2026-08-08**: `latest_value` cases **4209**, deaths **1916**, recovered **828**, suspected-in-isolation **595**. Suspected-cases and under-investigation series only to 2026-08-04 (270; 13393). `insp_fallback` for **2026-08-07** (SitRep N°85) returned `values: {}` and `grid_indicators_found: []`. `insp_gap_fallbacks` documents 08-05 (only under-investigation = 14673, SitRep N°83) and **08-06 (SitRep N°84) with a mis-parsed grid**: cases "5", deaths "53", recovered "3", suspected "4", isolation "2" |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged from last week) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots for **2026-07-21 and 2026-07-28** — still only two rows, still byte-identical in all 16 fields |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `case_series_end = 2026-07-28`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 2482`, and **`dashboard_updated_relative = "Updated 10 days ago"`** (was "7 days ago" last week) |
| `data/processed/outdated_INSP_reports.csv` | Housekeeping only (3 superseded SitRep PDFs); no numbers used |
| `forecasts/numbers/2026-08-04.csv` | Prior forecast, scored in §3 |

Still **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text). Every number below is arithmetic on the two numeric series. Sole authority per country — INSP (DRC national MoH institute) for DRC, Uganda MoH dashboard for Uganda — so there are no cross-source conflicts to reconcile. One in-repo revision worth recording: last week's anchor row for 2026-08-02 came from a direct INSP SitRep scrape and carried `under_investigation = 14466`; the curated GitHub series now gives **14050** for that date. Confirmed cases/deaths for 08-02 (3802/1707) are unchanged. The curated INSP pipeline is the more authoritative of the two INSP-derived paths, so its value is used; the discrepancy affects only a qualitative indicator.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `..._confirmed_deaths` for DRC; `cumulative_confirmed_cases` / `cumulative_deaths` for Uganda). Suspected cases/deaths are **not** included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large epidemic, now with its first measured weekly decline) and Uganda (cross-border chain: 15 imported + **5 local** cases per the dashboard, i.e. a genuine transmission chain, not medevac-only; contained-but-not-closed, so it still counts).

**Week-ending verification.** 2026-01-01 is a Thursday (2024-01-01 Monday; 2024 leap → +366 mod 7 = +2 → 2025-01-01 Wednesday; +365 → 2026-01-01 Thursday). Day-of-year 2026-08-11 = 31+28+31+30+31+30+31+11 = **223**; (223−1) mod 7 = 222 mod 7 = 5 → Thursday+5 = **Tuesday**. The next four **Sunday** week-endings on/after forecast_date are **2026-08-16, 08-23, 08-30, 09-06**. Checks: 08-16 = day 228, (227) mod 7 = 3 → Sunday ✔; 09-06 = day 249, (248) mod 7 = 3 → Sunday ✔. Also 08-08 = day 220, (219) mod 7 = 2 → **Saturday**, so the DRC anchor is one day before a week-ending and **the +1 window is 8 days (08-09…08-16)**; +2/+3/+4 are clean 7-day weeks. This is handled explicitly in every calculation below.

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-08** | **4209** | **1916** | `DRC_numerical_data_daily.csv` last row; corroborated by metadata `latest_date`/`latest_value` for both curated series |
| Uganda | **2026-07-28** | **20** | **2** | Uganda snapshot CSV row 2026-07-28 + cases CSV last row + metadata |

`days_from_anchor`: DRC **8 / 15 / 22 / 29**. Uganda **19 / 26 / 33 / 40** (07-28 → 07-31 is 3 days, +16 = 19; then +7 each; 08-30 → 09-06 = 1 + 6 = 7 ✔).

**Rows excluded from the DRC series.**
1. **2026-08-06** — the values in the file (cases 5, deaths 53, recovered 3, isolation 2) are grossly non-monotonic against 08-04 (3973/1801/776/674). The metadata shows these came from a gap-fallback scrape of SitRep N°84 with `grid_indicators_found` listing all five columns, i.e. **the grid was located but mis-read**. Discarded entirely.
2. **2026-08-05** — cases/deaths blank (only `under_investigation = 14673`).
3. **2026-08-07** — no row at all; the fallback for SitRep N°85 returned an empty value dict.
So 08-04 → 08-08 is a **4-day gap with valid endpoints**. Because both endpoints are directly-observed cumulative totals, every interval total quoted below is exact regardless of the gap. The format change visible in the metadata (post/PDF slugs switched from `sitrep-nNNN-mvb_` to `sitrep-nNNN-mvebdb-`, filenames to `SITREP_MVEBDB_…`) is the likely cause of the extraction failures and is a live risk to data continuity — it widens the intervals (§7).

Carried-forward quirks: dates 06-12, 06-26, 06-28, 07-16, 07-28, 07-29 are also missing; and `national_cumulative_suspected_cases` is non-monotonic (246 … 1077 … 349 … 270), so it is a **daily new** suspected count, not a cumulative — used qualitatively only.

---

## 3. Scoring the 2026-08-04 forecast

Prior +1 horizon date was **2026-08-09**, which the data do not reach; the anchor 08-08 is one day short.

| Prior +1 target (2026-08-09) | median | lo50 | lo90 | observed 08-08 | 1-day extrapolation to 08-09 |
|---|---|---|---|---|---|
| DRC cases cumulative | 4402 | 4305 | 4190 | **4209** | ~4268 (at the trailing 4-day rate of 59.0/day) |
| DRC deaths cumulative | 2002 | 1945 | 1900 | **1916** | ~1945 (at 28.8/day) |

So cases landed between lo90 and lo50 (≈15th percentile) and deaths landed almost exactly on lo50. On the weekly-new metric: prior +1 median 600 cases vs an observed 7-day count of **461** (08-01→08-08), below lo50 (505); prior +1 median 295 deaths vs an observed 259, at lo50 (240).

**This is the third consecutive week of over-prediction** (07-28 run: ~24th percentile; 08-04 run: ~15th percentile). Both prior runs assumed continued growth with only mild deceleration (last week: 1.12/1.10/1.08/1.06 per week). The correction applied this week is not another trim of the growth rate: **the latest week is a measured decline, statistically far outside growth-phase noise (§5), so the central path now declines.** The remaining prior-vintage judgement kept is treating the 07-22 batch as a one-off excluded from forward rates (§4) — vindicated for a 17th consecutive day.

---

## 4. DRC — daily flow and artifact handling

| date | cases | Δcases | deaths | Δdeaths | days covered |
|---|---|---|---|---|---|
| 07-21 | 2536 | +63 | 1033 | +34 | 1 |
| **07-22** | **2905** | **+369** | **1269** | **+236** | 1 (backlog dump) |
| 07-25 | 3200 | +125 | 1405 | +51 | 1 |
| 07-27 | 3360 | +98 | 1487 | +50 | 1 |
| 07-30 | 3605 | +245 | 1587 | +100 | **3** |
| 07-31 | 3674 | +69 | 1621 | +34 | 1 |
| 08-01 | 3748 | +74 | 1657 | +36 | 1 |
| 08-02 | 3802 | +54 | 1707 | +50 | 1 |
| 08-03 | 3874 | +72 | 1751 | +44 | 1 |
| 08-04 | 3973 | +99 | 1801 | +50 | 1 |
| **08-08** | **4209** | **+236** | **1916** | **+115** | **4** (59.0 / 28.8 per day) |

**Artifacts.** (i) The 2026-07-22 **dump** (+369 cases / +236 deaths, batch ratio 0.64) remains a one-off — nothing comparable in the 17 days since. Retained in the anchor, stripped from every forward-rate estimate. (ii) The 07-30 three-day entry and the 08-04 → 08-08 four-day gap mean daily values are unusable; all rates below are computed **between directly-observed cumulative endpoints**, which is exact. (iii) The recurring reporting gaps are the main reason the +1 interval is wide in both directions: a gap can pull counts across a week boundary either way.

**Dump-removed ("organic") series** — subtract 369 cases / 236 deaths from every date ≥ 07-22, used only where a window straddles 07-22.

**Every Saturday in the series has a valid row**, so a clean, anchor-aligned, non-overlapping weekly series can be built with no interpolation at all:

| Saturday | cases | deaths | Δcases (week) | Δdeaths (week) |
|---|---|---|---|---|
| 06-13 | 782 | 181 | — | — |
| 06-20 | 1003 | 254 | 221 | 73 |
| 06-27 | 1274 | 360 | 271 | 106 |
| 07-04 | 1561 | 506 | 287 | 146 |
| 07-11 | 1926 | 702 | 365 | 196 |
| 07-18 | 2344 | 930 | 418 | 228 |
| 07-25 | 3200 | 1405 | 856 → **487 organic** | 475 → **239 organic** |
| 08-01 | 3748 | 1657 | 548 | 252 |
| **08-08** | **4209** | **1916** | **461** | **259** |

---

## 5. DRC cases — the turning point, with arithmetic

**Organic weekly new confirmed cases:** 221, 271, 287, 365, 418, 487, 548, **461**.
**Week-over-week ratios:** 271/221 = 1.226; 1.059; 1.272; 1.145; 1.165; 1.125; **461/548 = 0.841**.

Growth-phase summary (first six ratios): product = 1.226 × 1.059 × 1.272 × 1.145 × 1.165 × 1.125 = 2.4783; ln = 0.9077; /6 = 0.15128 → **1.163/week (+16.3%)**, doubling time ln2/0.15128 = 4.58 weeks = 32.1 days.

**Is 0.841 noise?** sd of the six growth-phase ln-ratios (0.20376, 0.05733, 0.24063, 0.13540, 0.15272, 0.11778; mean 0.151277): deviations 0.05248, −0.09395, 0.08935, −0.01588, 0.00144, −0.03350; squares sum 0.020940; /5 = 0.004188 → **sd = 0.0647/week**. The latest ln-ratio is ln 0.841 = **−0.1731**, i.e. (−0.1731 − 0.1513)/0.0647 = **−5.0 sd** below the growth-phase mean. That is far outside week-to-week noise: this is a **regime change, not a fluctuation.** Per the brief, a turning point is imposed only where the data support it — here they do.

**Corroboration from overlapping 7-day totals** (all windows starting ≥ 07-23, so all clean of the 07-22 dump; each is an exact endpoint-to-endpoint count):

| 7-day window | Δcases | per day |
|---|---|---|
| 07-23 → 07-30 | 3605 − 2973 = 632 | 90.3 |
| 07-24 → 07-31 | 3674 − 3075 = 599 | 85.6 |
| 07-25 → 08-01 | 3748 − 3200 = 548 | 78.3 |
| 07-26 → 08-02 | 3802 − 3262 = 540 | 77.1 |
| 07-27 → 08-03 | 3874 − 3360 = 514 | 73.4 |
| **08-01 → 08-08** | **461** | **65.9** |

Six window-ends spanning 9 days, monotonically declining — the peak of reported weekly incidence sat around **07-30 (≈630/week)** and has since fallen ~27%. (The 632/599 windows contain the immediate post-dump days 07-24/07-25 at +102/+125, which were probably still dump spillover, so the true peak is likely nearer 550–580; either way the direction is unambiguous.) Sub-week detail: 08-02→08-04 ran 85.5/day, 08-04→08-08 ran **59.0/day** — the lowest 4-day rate since mid-July.

**Three independent non-case indicators agree.**
- `national_suspected_cases_in_isolation`: 773 (07-25), 723, 733, 748, 760, 690, 707, 717, 674 (08-04), **595 (08-08)** — off a four-week ~690–775 plateau to the lowest value since 06-29 (609), −23% from the 07-31 peak. Isolation occupancy tracks current incidence.
- daily new suspected cases: 340, 326, 321 (07-25→07-27) → 374, 321, 227, 275, 301, **270** (08-04); mean of the last four (227, 275, 301, 270) = **268** vs 329 for 07-25→07-27, −19%.
- weekly deaths growth has collapsed to ~1.03–1.05 (§6), the lagged echo of cases flattening a week earlier.

**Against a clean decline** — and why the right tail stays fat: `national_suspected_cases_under_investigation` is still ~13,400–14,700 (13988 on 08-01, 14050 on 08-02, 14300 on 08-03, 13393 on 08-04, **14673 on 08-05**), an enormous unresolved pool that produced a +369-case batch once already; and the SitRep **format change broke extraction on 08-06 and 08-07**, so part of the apparent 08-04→08-08 slowdown could be a reporting deficit that is made up in the +1 window. Only **one** week of decline has been observed.

**Central path.** Level λ₀ = **461 cases / 7 days = 65.9/day**, centred on 08-04.5 (midpoint of 08-02…08-08). Weekly ratios **0.94 / 0.92 / 0.90 / 0.88** — a decline about half as steep as the single observed 0.841, deliberately conservative because of the reporting-deficit and backlog risks above.

Rates at 7/14/21/28 days past 08-04.5: 65.9 × 0.94 = **61.95**; × 0.92 = **56.99**; × 0.90 = **51.29**; × 0.88 = **45.14** per day. Interpolating exponentially to each window's actual midpoint and multiplying by window length:

| horizon | window (days) | midpoint offset | rate at midpoint | × days | median new |
|---|---|---|---|---|---|
| +1 | 08-09…08-16 (**8**) | 8.0 d | 61.95 × 0.92^(1/7) = 61.22 | 489.8 | **490** |
| +2 | 08-17…08-23 (7) | 15.5 d | 56.99 × 0.90^(1.5/7) = 55.72 | 390.0 | **390** |
| +3 | 08-24…08-30 (7) | 22.5 d | 51.29 × 0.88^(1.5/7) = 49.90 | 349.3 | **350** |
| +4 | 08-31…09-06 (7) | 29.5 d | 45.14 × 0.86^(1.5/7) = 43.70 | 305.9 | **305** |

Cumulative medians: 4209 + 490 = **4699** → **5089** → **5439** → **5744**. Total 29-day new cases 1535.

Implied weekly-equivalent ratios against the observed 461: 490 × 7/8 = 428.7 → 0.930; then 390/428.7 = 0.910; 350/390 = 0.897; 305/350 = 0.871. Four-week decline 305/461 = 0.66, i.e. a halving time of ~6.7 weeks — an early, unconsolidated decline, not epidemic collapse.

Scenario bracket for reference: flat at 461/week → 1910 new over 29 days; continuing at the observed 0.841/week → ~1267; a return to +10%/week → ~2426. The median (1535) sits between "continues declining as observed" and "flat", nearer the former.

---

## 6. DRC deaths — CFR read (arithmetic)

**Weekly deaths (Saturday-aligned):** 73, 106, 146, 196, 228, 239 (organic), 252, **259**. Ratios: 1.452, 1.377, 1.342, 1.163, 1.048, 1.054, **1.028**. Deaths are still rising but essentially flat week-on-week — the expected ~1-week-lagged echo of the case turn.

**Crude cumulative CFR:** 192/808 = 0.238 (06-14) · 521/1624 = 0.321 (07-05) · 967/2423 = 0.399 (07-19) · 1707/3802 = 0.449 (08-02) · **1916/4209 = 0.4552 (08-08)** — the weekly increase is decaying (+0.040 → +0.010 → **+0.006**).

**Same-window incremental death:case ratio**

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 07-04 → 07-11 | 196 | 365 | 0.537 |
| 07-11 → 07-18 | 228 | 418 | 0.545 |
| 07-18 → 07-25 (organic) | 239 | 487 | 0.491 |
| 07-25 → 08-01 | 252 | 548 | 0.460 |
| **08-01 → 08-08** | **259** | **461** | **0.562** |
| 07-25 → 08-08 (14 d) | 511 | 1009 | **0.506** |
| 07-18 → 08-08 (21 d, organic) | 750 | 1496 | 0.501 |

**One-week-lagged ratio** (deaths week w / cases week w−1): 239/418 = 0.572; 252/487 = 0.517; **259/548 = 0.473**. Band [0.473, 0.572].

Method note (unchanged and re-verified): post-mortem community-death confirmation puts many cases and their deaths in the count on the same day (the 07-22 batch's own internal ratio was 0.64), so a **same-window** ratio is the right level construct; but because cases have now turned, the same-window ratio mechanically *rises* while the lagged ratio is the stabler predictor. Both are used.

**Corroborations.** Recovered: 466 (07-18) → 571 → 708 → **828 (08-08)**, i.e. +105, +137, +120 per week. Flow-resolved CFR: week to 08-01 = 252/(252+137) = **0.648**; week to 08-08 = 259/(259+120) = **0.683**. Cumulative resolved = 1916/(1916+828) = **0.6982**. Unresolved confirmed pool at the anchor = 4209 − 1916 − 828 = **1465** cases; at a 0.60–0.70 eventual CFR that pool alone owes ~880–1030 deaths, which is what makes the near-term death floor sticky and is why weekly deaths are **not** bounded above by weekly new cases.

**Central path — two methods, averaged.**
- *Lagged-CFR method* (ρ ≈ 0.50 applied to the preceding, length-matched case window). The 8 days ending 08-08 = 4209 − 3674 = 535 cases → +1 deaths ≈ 0.50 × 535 = 268; then 0.50 × 429 (+1 weekly-equivalent) = 215; 0.50 × 390 = 195; 0.50 × 350 = 175. Total **853**.
- *Death-series method* (direct extrapolation, weekly ratios 0.985 / 0.93 / 0.90 / 0.88 from 259, with the turn one week behind cases): weekly-equivalents 255, 237, 213, 187; the 8-day +1 window = 255 × 8/7 = 291. Total **928**.

Average: (268+291)/2 = 280; (215+237)/2 = 226; (195+213)/2 = 204; (175+187)/2 = 181 → rounded **280, 225, 200, 180** (total 885).

| horizon | new deaths | cum. deaths | implied same-window ratio | implied lagged ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 | **280** | 2196 | 280/490 = 0.571 | 280/535 = 0.523 | 2196/4699 = 0.467 |
| +2 | **225** | 2421 | 225/390 = 0.577 | 225/429 = 0.524 | 2421/5089 = 0.476 |
| +3 | **200** | 2621 | 200/350 = 0.571 | 200/390 = 0.513 | 2621/5439 = 0.482 |
| +4 | **180** | 2801 | 180/305 = 0.590 | 180/350 = 0.514 | 2801/5744 = 0.488 |

All four **lagged** ratios sit inside the observed band [0.473, 0.572]. The same-window ratios sit at/just above the observed range (0.46–0.562) — as they must while incidence falls, since deaths draw on the larger earlier cohorts plus the 1465-case unresolved pool. The implied cumulative CFR climbs 0.455 → 0.488, converging *toward* but staying well below the resolved-outcome ratio of 0.698 — exactly the arithmetic of a declining epidemic in which the unresolved pool progressively resolves.

---

## 7. DRC intervals

Bands are placed on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are set on the rate; cumulative bands are built by summing weekly deviations from the median and shrinking the running sum by **1.00 / 0.93 / 0.90 / 0.88** at +1/+2/+3/+4 (the dominant error — misjudging the trend — is strongly but not perfectly correlated across weeks).

Width calibration. Pure growth-phase noise (sd 0.0647/week) would give a 1-week 90% band of only ×(0.90, 1.11); that is far too tight now, because the dominant uncertainty is no longer noise but **regime**: is the epidemic declining at −16%/week, plateauing, or was 461 a reporting deficit that reverses? Three named upside mechanisms keep the tail fat: (a) catch-up for the 08-05/08-06/08-07 extraction failures; (b) a second batch confirmation out of the ~14,000 cases under investigation (precedent: +369 in one day); (c) a genuine resurgence. On the downside, a consolidating response can compound quickly once a decline starts.

- **Cases +1** (8-day window): lo90 300 ≈ 37.5/day (weekly-equivalent 263, a −43% week — never observed, and only reachable via a truncated reporting week); lo50 405 (weekly-equiv 354, ratio 0.77, i.e. the observed decline continuing and steepening slightly); hi50 590 (weekly-equiv 516, ratio 1.12 — the 461 was a reporting artifact and growth resumed); hi90 900 (weekly-equiv 788 ≈ 112/day, requiring a partial reclassification out of the under-investigation pool).
- **Cases +4**: lo90 100/week ≈ 14/day implies sustained ~−30%/week compounding — aggressive but the plausible floor if control consolidates; hi90 880/week ≈ 126/day exceeds any rate ever observed except the dump week, i.e. full resurgence past the previous peak.
- **Deaths** are the steadier series (73→259 weekly, monotone, latest ratios 1.048/1.054/1.028) and the 1465-case unresolved pool makes the near-term floor sticky, so the downside is proportionally tighter than for cases: +1 lo90 175 (weekly-equiv 153) is still a −41% break from 259. Upside anchored on the observed batch: 500 deaths at +1 corresponds to the 07-22 mechanism (which alone added 236 deaths in a single day) plus the pool.

Resulting widths (all monotonically non-decreasing with horizon):
- cases new — 90%: 600, 630, 710, 780 · 50%: 185, 205, 230, 240
- cases cumulative — 90%: 600, 1145, 1745, 2395 · 50%: 185, 365, 560, 755
- deaths new — 90%: 325, 350, 380, 415 · 50%: 90, 100, 105, 110
- deaths cumulative — 90%: 325, 630, 950, 1290 · 50%: 90, 180, 265, 355

CFR coherence at the bounds: +4 hi90 deaths 3710 / median cases 5744 = 0.646 (below the 0.698 resolved ceiling) and / hi90 cases 7440 = **0.499**; +4 lo90 deaths 2420 / median cases 5744 = 0.421 and / lo90 cases 5045 = **0.480**. Upper-tail long-run capacity check: pool 1465 × 0.70 = 1026 potential deaths plus hi90 new cases 3231 × 0.55 = 1777, total ~2800 available against a +4 hi90 death increment of 1794 — the upper death tail is feasible, not arithmetically impossible.

---

## 8. Uganda

**Nothing new arrived this week. The dashboard is confirmed frozen — `dashboard_updated_relative` moved from "Updated 7 days ago" to "Updated 10 days ago" while `dashboard_as_of_date` stayed at 2026-07-28 — so this remains a hazard-of-reintroduction statement, not a curve extrapolation. Medians are "no change"; the upper tails carry all the content.**

Evidence from `numerical_data_uganda_cases.csv`: cumulative confirmed 1 (05-15) → 19 (06-05) → **20 (06-21)**, then **0 new on every one of the 37 days from 06-22 to 07-28**. From the last confirmed case (06-21) to forecast_date is 9 + 31 + 11 = **51 days**, beyond two maximum incubation periods (21 d) and beyond the 42-day end-of-outbreak clock.

Evidence from the 07-28 snapshot: active contacts under follow-up **0**; 821 of 831 listed contacts completed 21-day follow-up; current admissions **0**; 18 recoveries + 2 deaths = 20, so **all known cases are resolved and no deaths are pending**; 15 imported / 5 local; 2482 persons tested; 5465 travellers screened; 604 alerts / 594 verified.

**Caveat that keeps the tail open.** The 07-28 row is byte-identical to 07-21 in all 16 fields — including counters that must mechanically rise in any active response (persons tested, travellers screened, alerts verified) — and the update string now says 10 days. The newest zeros are therefore **absence of reporting, not evidence of absence**, and the observed hazard window has not lengthened since last week even though the horizons have moved 7 days further out.

**Hazard arithmetic.** 0 detected events in 06-21 → 07-28 = 37 days = **5.286 weeks**. Jeffreys/Gamma(0.5) posterior mean = 0.5/5.286 = **0.0946 events/week**; rule-of-three 95% upper = 3/5.286 = 0.568/week.
- P(≥1 case in any given week) = 1 − e^(−0.0946) = **0.090** ≪ 0.25 → **median = lo50 = hi50 = 0 new cases and 0 new deaths at every horizon**.
- Expected events by horizon (from anchor), = 0.0946 × weeks, then P(≥1) = 1 − e^(−μ): +1 (19 d = 2.714 wk) μ = 0.257 → **0.226**; +2 (26 d = 3.714 wk) μ = 0.351 → **0.296**; +3 (33 d = 4.714 wk) μ = 0.446 → **0.360**; +4 (40 d = 5.714 wk) μ = 0.541 → **0.418**.
- Because the metric is the **reported** count, each of these must be multiplied by the probability that the dashboard resumes publishing by the horizon (taken as 0.65/0.70/0.80/0.85, rising with elapsed time): **0.147, 0.207, 0.288, 0.355**. Only +3 and +4 exceed 0.25 → **hi50 cumulative cases 20, 20, 21, 21**.
- **Upper 90% (95th percentile).** Cluster size given detection, from in-repo evidence: the series contains a one-day batch of **+6** (06-02) and 5 local cases arose from 15 importations (secondary ratio 0.33), so mean cluster ~2–3 with a long right tail. Taking P(cluster ≥ k | ≥1 event) ≈ 0.6/0.45/0.33/… : at +1, P(added ≥ 4) ≈ 0.147 × 0.33 = 0.049 ≈ 0.05 → hi90 = 20 + 3 = **23**; +2, P(added ≥ 5) ≈ 0.207 × 0.25 = 0.052 → **25**; +3, P(added ≥ 7) ≈ 0.288 × 0.16 = 0.046 → **27**; +4, P(added ≥ 9) ≈ 0.355 × 0.14 = 0.050 → **29**.
  Against matching dates in last week's file (24 at 08-16, 26 at 08-23, 28 at 08-30) this is **1 case tighter at every date** — justified by the DRC source epidemic turning down (weekly cases 548 → 461, isolation occupancy −23%), which lowers importation pressure — but not tighter than that, because the dashboard is frozen and the DRC under-investigation backlog is still ~14,000.
- **Weekly-new hi90 = 3, 3, 4, 4.** Stated deliberately: for a constant-hazard process a single 7-day window's honest 95th percentile is ~1–2 and is horizon-independent; the +1 value of 3 reflects that its window is **19 days** (stale anchor), and the step to 4 at +3/+4 encodes the scenario in which a long-frozen dashboard resumes and publishes several accrued cases at once. Widths 3, 3, 4, 4 are non-decreasing.
- **Deaths.** All 20 cases resolved and 0 current admissions ⇒ no deaths pending among known cases ⇒ median/lo50/hi50 new deaths 0 and cumulative 2 throughout. hi90 new deaths **1, 1, 1, 2**; hi90 cumulative deaths **3, 3, 4, 4**. Consistency: at +4 that is 2 extra deaths against 9 extra cases = **0.22**, between Uganda's observed 2/20 = 0.10 (early-detected importations) and DRC's ~0.50. hi50 cumulative deaths stays 2 because P(≥1 death) ≈ 0.355 × ~0.3 = 0.11 < 0.25.

---

## 9. Key assumptions and limitations

1. **A turning point is now asserted for DRC cases.** Justification is quantitative, not narrative: the latest weekly ratio (0.841) is **5.0 sd** below the growth-phase mean; six consecutive overlapping 7-day windows decline monotonically (632 → 461); isolation occupancy is −23% and new suspected cases −19%. This reverses the direction of the two prior forecasts and is the single most consequential judgement in the file. If it is wrong (i.e. the decline is a reporting deficit), outcomes will run near hi50 to hi90.
2. **The decline is deliberately damped** to 0.94/0.92/0.90/0.88 per week rather than the observed 0.841. Reason: only one week of decline is in hand, and the SitRep format change broke extraction on 08-06 and 08-07, so some 08-05…08-08 confirmations may simply not be in the 4209 figure yet and would land in the +1 window. Continuing at 0.841 would give ~1267 new cases over 29 days instead of 1535 (inside lo50); a flat 461/week would give ~1910 (inside hi50).
3. **λ₀ = 461/7 days = 65.9/day** from the last endpoint-valid 7-day window. The freshest 4-day rate is 59.0/day and the trailing 14-day mean is 72.1/day, so the level itself carries roughly ±10%.
4. **08-06 is discarded as a mis-parse** (cases 5, deaths 53 against 3973/1801 two days earlier) and 08-05/08-07 have no case values. All rates are computed between directly observed cumulative endpoints, so the gaps do not bias the totals — but they do mean the anchor rests on a single SitRep reading with no adjacent corroboration, and the ongoing extraction fragility is priced into the interval widths.
5. **The 07-22 dump (+369/+236) is treated as a one-off**, retained in the anchor and excluded from forward rates — vindicated by 17 subsequent days with no recurrence. The ~14,000 cases under investigation mean a second dump remains live; that is what the fat right tail is for, not the median.
6. **Deaths use a one-week-lagged ratio (~0.50) cross-checked against direct extrapolation of the death series.** Because cases have turned, the same-window ratio must rise transiently (0.46 → 0.56 observed already) — the forecast's implied same-window ratios (0.571–0.590) exceed the historical range for exactly this reason and are not an error. Weekly deaths are not capped by weekly new cases: 1465 confirmed cases were unresolved at the anchor.
7. **Uganda's anchor is 14 days stale and its dashboard has not refreshed for at least 10 days.** The Uganda medians assume nothing happened in the unobserved 07-29 → 08-11 window; the observed hazard window did not lengthen this week, which is why the tails were tightened by only one case despite two more weeks of elapsed time.
8. **No qualitative/narrative source exists in this repository**, so interval widths could not be informed by response-capacity, vaccination, insecurity or data-contestation reporting. This is a pure time-series read; DRC intervals are wide and right-skewed to compensate.
9. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover. Reported confirmed cases are a lower bound on true infections (~14,000 suspected under investigation, unquantified here). No forecast is offered for any other country: nothing in the repository documents transmission elsewhere. Uganda's numbers are a reintroduction-hazard statement and would not be defensible as a curve forecast.

## 10. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths non-decreasing with horizon for every country × metric × type (DRC widths in §7; Uganda cumulative-cases 90% widths 3, 5, 7, 9; Uganda cumulative-deaths 90% widths 1, 1, 2, 2). ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 min 4510 > 4209; DRC deaths lo90 min 2090 > 1916; Uganda lo90 = 20 and 2 = the anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 4209 + 490 + 390 + 350 + 305 = **5744** ✔; DRC deaths 1916 + 280 + 225 + 200 + 180 = **2801** ✔; Uganda 20 + 0×4 = 20 ✔ and 2 + 0×4 = 2 ✔.
- Implied DRC cumulative CFR 0.467 → 0.488 versus 0.4552 observed at the anchor, bounded above by the 0.698 cumulative-resolved and 0.683 flow-resolved ratios; implied lagged death:case ratios 0.523, 0.524, 0.513, 0.514 all inside the observed band [0.473, 0.572]. ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 data rows + header; header matches the specified schema exactly. ✔
- Horizon dates are the four Sundays 08-16 / 08-23 / 08-30 / 09-06, all on/after forecast_date, day-of-week verified by explicit day-of-year arithmetic; DRC `days_from_anchor` 8/15/22/29 (+1 window is 8 days, handled in the rate arithmetic), Uganda 19/26/33/40. ✔
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the two Uganda CSVs, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `forecasts/numbers/2026-08-04.csv`. ✔
