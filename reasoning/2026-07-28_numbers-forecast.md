# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-07-28 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-07-28.csv`
**Prior companion forecast:** none — `reasoning/` did not exist in this repository before this run, so no prior was available to update. This is a cold start from the time series alone.

---

## 1. Sources actually read

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → 2026-07-25 (67 rows); also recovered, suspected, suspected-in-isolation, suspected-under-investigation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (DRC national MoH institute) SitReps via `INRB-UMIE/BDBV2026-Data`; confirms `latest_date = 2026-07-25`, `confirmed_cases = 3200`, `confirmed_deaths = 1405`, `recovered = 571`; latest SitRep = N°72 of 25-07-2026 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → 2026-07-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshot 2026-07-21: cumulative confirmed 20, cumulative deaths 2, recoveries 18, current admissions 0, active contacts under follow-up 0, contacts listed 831 / completed 21-day follow-up 821, imported 15 / local 5, travellers screened 5465 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-21`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 2482` |
| `data/processed/outdated_INSP_reports.csv` | Housekeeping only (superseded SitRep PDFs) — no numbers used |

There are **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text, no scraped summaries). Every number below is arithmetic on the two numeric series above. Sole authority per country: INSP for DRC, Uganda MoH dashboard for Uganda — so there were no cross-source conflicts to reconcile.

**Basis:** reported **confirmed** cases and **confirmed** deaths (the DRC file's `national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda's `cumulative_confirmed_cases` / `cumulative_deaths`). Suspected cases/deaths are *not* included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large, actively growing epidemic) and Uganda (cross-border chain: 15 imported + 5 **local** cases per the 2026-07-21 snapshot — a real transmission chain, not medevac-only, so it counts even though it is currently contained-but-not-closed).

**Week-ending verification.** DRC INSP reports daily, not weekly, so there is no intrinsic weekly cadence in the file; I adopt the Sunday week-ending convention. Verified day-of-week arithmetic: 2026-01-01 is a Thursday; 2026-07-25 is day-of-year 206, and (206−1) mod 7 = 2, so Thursday+2 = **Saturday**. 2026-07-26 is therefore a Sunday, and 2026-07-28 (forecast_date) is a Tuesday. The next four Sunday week-endings **on/after** 2026-07-28 are 2026-08-02, 08-09, 08-16, 08-23.

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source line |
|---|---|---|---|---|
| DRC | 2026-07-25 | **3200** | **1405** | `DRC_numerical_data_daily.csv` last row; corroborated by metadata `latest_value` fields |
| Uganda | 2026-07-21 | **20** | **2** | Uganda snapshot CSV + cases CSV last row |

`days_from_anchor`: DRC 8 / 15 / 22 / 29 (07-25 → 08-02 is 6 days to month-end + 2 = 8). Uganda 12 / 19 / 26 / 33 (07-21 → 07-31 is 10 days, +2 = 12). **Note the DRC +1 window is 8 days long (07-26…08-02), not 7** — this is handled explicitly in the arithmetic below and is why the DRC +1 and +2 weekly-new medians are nearly equal.

---

## 3. DRC — reporting artifact that must be handled first

Daily increments in confirmed cases and deaths, 2026-07-18 → 2026-07-25:

| date | cases | Δcases | deaths | Δdeaths |
|---|---|---|---|---|
| 07-18 | 2344 | +77 | 930 | +37 |
| 07-19 | 2423 | +79 | 967 | +37 |
| 07-20 | 2473 | +50 | 999 | +32 |
| 07-21 | 2536 | +63 | 1033 | +34 |
| **07-22** | **2905** | **+369** | **1269** | **+236** |
| 07-23 | 2973 | +68 | 1309 | +40 |
| 07-24 | 3075 | +102 | 1354 | +45 |
| 07-25 | 3200 | +125 | 1405 | +51 |

2026-07-22 is a **backlog / reclassification dump**: +369 cases and +236 deaths in one day, i.e. ~5x and ~7x the neighbouring daily values, with a batch case-fatality of 236/369 = **0.64** — the signature of retrospective confirmation of previously-suspected community deaths, not of one day's transmission. It stays in the anchor (3200 / 1405 are the reported totals), but it must be stripped out when estimating the *forward* flow.

Two other artifacts noted: 2026-06-12, 06-26, 06-28 and 07-16 are **missing** from the daily file (so 7-day windows must be taken between dates that exist, or interpolated — flagged where done); and the column labelled `national_cumulative_suspected_cases` is **non-monotonic** (246, 516, …, 1077, 906, 349, …, 340), so it is a daily/current count, not a cumulative — I therefore use it only qualitatively.

**Dump-removed ("organic") series**, subtracting 369 cases / 236 deaths from all dates ≥ 07-22:
07-22: 2536 / 1033 · 07-23: 2604 / 1073 · 07-24: 2706 / 1118 · **07-25: 2831 / 1169**

---

## 4. DRC cases — growth read (arithmetic)

Seven-day windows between dates present in the file, expressed as mean new confirmed cases per day:

| 7-day window | cases start → end | Δ | per day |
|---|---|---|---|
| 06-13 → 06-20 | 782 → 1003 | 221 | 31.6 |
| 06-20 → 06-27 | 1003 → 1274 | 271 | 38.7 |
| 06-27 → 07-04 | 1274 → 1561 | 287 | 41.0 |
| 07-04 → 07-11 | 1561 → 1926 | 365 | 52.1 |
| 07-11 → 07-18 | 1926 → 2344 | 418 | 59.7 |
| 07-18 → 07-25 (organic) | 2344 → 2831 | 487 | 69.6 |
| 07-18 → 07-25 (as reported) | 2344 → 3200 | 856 | 122.3 |

Week-over-week ratios on the organic series: 38.7/31.6 = 1.225; 41.0/38.7 = 1.059; 52.1/41.0 = 1.271; 59.7/52.1 = 1.146; 69.6/59.7 = 1.166.
Product = 1.225 × 1.059 × 1.271 × 1.146 × 1.166 = 2.2033; ln = 0.7898; /5 = 0.1580; **geometric-mean weekly growth = e^0.1580 = 1.171 (+17.1%/week)**.

Log-linear check (least squares on ln(per-day) vs week index t = 0…5; ln values 3.453, 3.656, 3.714, 3.953, 4.089, 4.243; mean 3.8513; Σ(t−2.5)² = 17.5; Σ(t−2.5)(y−ȳ) = 2.7443): **slope = 2.7443/17.5 = 0.1568/week → ×1.170/week**, fitted value at t = 5 = e^(3.4593+0.7841) = 69.5/day (observed 69.6). Doubling time = ln2/0.1568 = 4.42 weeks ≈ **31 days**. The five ratios (1.225, 1.059, 1.271, 1.146, 1.166) show **no systematic deceleration** over six weeks.

Independent check on the reported (dump-inclusive) curve: 1624 (07-05) → 3200 (07-25) is ×1.970 in 20 days → doubling 20·ln2/ln1.970 = 20.5 days; organic 1624 → 2831 is ×1.743 → **doubling 24.9 days**.

**Current rate at the anchor (λ₀).** The organic 7-day mean of 69.6/day is centred on ~07-22, so carrying it forward 3 days at 2.3%/day gives 69.6 × 1.023³ = 74.4/day. The trailing three *observed* non-dump days (68, 102, 125 on 07-23/24/25) average 98.3/day, centred on 07-24 → ~100/day at 07-25. Blending 60% trend / 40% trailing: 0.6 × 74.4 + 0.4 × 100 = 44.6 + 40.0 = 84.6 → **λ₀ = 85 new confirmed cases/day (≈595/week)**. The 40% weight on the trailing days is a judgement call: it partially accepts that some of the 07-22 batch reflects a genuine upward level shift in transmission that had been sitting in the suspected pool, without treating the whole +369 as a new baseline.

**Central weekly growth: 1.14, 1.12, 1.10, 1.08 for weeks +1…+4** — a mild deceleration from the fitted 1.17. Rationale (an assumption, not a measurement): (a) the flow of new suspected cases has been flat at roughly 300/day for two weeks (07-19…07-25: 252, 322, 306, 318, 315, 274, 340) and suspected cases in isolation have plateaued at ~720–780 since 07-07, so testing/isolation throughput looks capacity-limited rather than expanding with the epidemic; (b) treating the 07-22 batch as one-off necessarily makes the forward path flatter than the dump-inclusive curve. No turning point (peak/decline) is imposed — the data do not support one.

Cumulative multiplier at day t after the anchor: 1.14^(t/7) for t ≤ 7, then ×1.12^((t−7)/7), etc. Mean daily rate ≈ λ₀ × multiplier at the period midpoint:

| horizon | window (days after anchor) | midpoint | multiplier | mean/day | × days | median new |
|---|---|---|---|---|---|---|
| +1 | 1–8 (8 days) | 4.5 | 1.14^0.643 = 1.088 | 92.5 | ×8 | **740** |
| +2 | 9–15 | 12 | 1.14 × 1.12^0.714 = 1.236 | 105.1 | ×7 | **740** |
| +3 | 16–22 | 19 | 1.2768 × 1.10^0.714 = 1.367 | 116.2 | ×7 | **815** |
| +4 | 23–29 | 26 | 1.4045 × 1.08^0.714 = 1.484 | 126.1 | ×7 | **885** |

Cumulative medians: 3200 + 740 = **3940** → **4680** → **5495** → **6380**. Implied 29-day multiple 6380/3200 = 1.99, i.e. a doubling time of ~29 days versus the ~25-day organic doubling observed — the intended mild slowdown.

---

## 5. DRC deaths — CFR read (arithmetic)

Crude cumulative CFR (confirmed deaths / confirmed cases) is **rising steadily**: 06-14 192/808 = 0.238; 06-21 267/1048 = 0.255; 07-05 521/1624 = 0.321; 07-12 719/1963 = 0.366; 07-19 967/2423 = 0.399; 07-21 1033/2536 = 0.407; **07-25 1405/3200 = 0.439**.

Same-window incremental death:case ratio (7-day windows, from the table in §4):

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 06-13 → 06-20 | 254−181 = 73 | 221 | 0.330 |
| 06-20 → 06-27 | 360−254 = 106 | 271 | 0.391 |
| 06-27 → 07-04 | 506−360 = 146 | 287 | 0.509 |
| 07-04 → 07-11 | 702−506 = 196 | 365 | 0.537 |
| 07-11 → 07-18 | 930−702 = 228 | 418 | 0.545 |
| 07-18 → 07-25 (reported) | 1405−930 = 475 | 856 | 0.555 |
| 07-18 → 07-25 (organic) | 1169−930 = 239 | 487 | 0.491 |

Why I use the **same-window** ratio rather than a lagged CFR: lagging *raises* the ratio implausibly and monotonically with the lag (deaths 07-18→07-25 organic vs cases 07-11→07-18 = 239/418 = 0.572; L = 10 d: 341/500 = 0.682; L = 14 d: 467/652 = 0.716). A fixed-CFR lag model cannot produce that pattern; it is the signature of **community deaths confirmed post-mortem, which enter the case and death counts on the same day**. So in this outbreak deaths are only weakly lagged relative to *confirmed* cases, and the same-window ratio is the right estimator.

The organic 0.491 for the last window is biased low because my dump-removal sets 07-22's new deaths to exactly 0, whereas a normal day would have added ~35; correcting to (239+35)/487 = 274/487 = **0.563**. The same-window ratio has therefore sat at **0.51–0.56 for four consecutive weeks** — a stable plateau, with the crude cumulative CFR (0.439) still climbing toward it. Corroboration from resolved outcomes: 1405/(1405+571) = **0.711** on closed cases, i.e. the true CFR is certainly not below ~0.45 (1224 confirmed cases are still unresolved, so this figure is upward-biased by outcome lag).

**Central assumption: incremental death:case ratio = 0.55, 0.54, 0.53, 0.52** across +1…+4 (a slight decline for treatment/vaccination scale-up; the trailing three-week average is 0.55).

| horizon | ratio × median new cases | median new deaths | cum. deaths | implied cum. CFR |
|---|---|---|---|---|
| +1 | 0.55 × 740 = 407 | **405** | 1810 | 1810/3940 = 0.459 |
| +2 | 0.54 × 740 = 400 | **400** | 2210 | 2210/4680 = 0.472 |
| +3 | 0.53 × 815 = 432 | **430** | 2640 | 2640/5495 = 0.480 |
| +4 | 0.52 × 885 = 460 | **460** | 3100 | 3100/6380 = 0.486 |

The implied cumulative CFR rises 0.439 → 0.486, staying inside the data-supported corridor bounded below by the observed crude CFR (0.439) and above by the incremental (0.55) and resolved-outcome (0.711) ratios.

---

## 6. DRC intervals

Bands are set on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are multiplicative around the median and widen with horizon; cumulative bands are built by summing the weekly bounds and shrinking toward the median by 0.92 / 0.90 / 0.88 at +2 / +3 / +4 — i.e. treating the dominant error (a misjudged growth rate) as **strongly but not perfectly correlated** across weeks.

Calibration anchors for the width:
- **Downside:** if the 07-22 batch was purely catch-up *and* growth flattens, the forward rate is the organic 69.6/day → 487–560 per week. A genuine turn plus a reporting gap (four dates are already missing from the file in six weeks) could take a week to ~50/day. Hence cases +1 lo90 = 430 (≈54/day over 8 days).
- **Upside:** `national_suspected_cases_under_investigation` climbed 9303 (07-14) → 10765 (07-21) → **12010 (07-25)** — a large and still-growing unresolved backlog, and the direct fuel for another 07-22-style batch confirmation. Hence a deliberately fat right tail: cases +1 hi90 = 1180 (≈148/day) and +4 hi90 = 2100.
- Observed week-over-week case-growth ratios spanned 1.06–1.36 organically and 2.05 including the dump — the ±90% growth-rate range embedded in the +4 band (1560 to 6040 new cases over 29 days) spans roughly −6%/week to +33%/week.

Death bands = case bands × a CFR band of roughly 0.42–0.62 (50%) and 0.35–0.68 (90%), then trimmed on the upper side so that the implied cumulative CFR never exceeds the resolved-outcome ceiling: at +4, hi90 deaths 4600 against the median case path 6380 gives 0.721, and against the hi90 case path 9240 gives 0.498 — both defensible. Lower side: 2275/6380 = 0.357, above the ratio last seen in mid-June (0.330).

Interval widths (all monotonically increasing with horizon):
cases new 90%: 750, 1060, 1450, 1830 · 50%: 280, 410, 550, 700
cases cum 90%: 750, 1660, 2940, 4480 · 50%: 280, 635, 1115, 1730
deaths new 90%: 470, 590, 745, 920 · 50%: 170, 220, 275, 330
deaths cum 90%: 465, 975, 1615, 2325 · 50%: 170, 360, 600, 875

---

## 7. Uganda

**Data are thin — 20 cases total — and the forecast is essentially a hazard-of-reintroduction statement, not an epidemic-curve extrapolation. Treat the medians as "no change" and the upper tails as the substantive content.**

Weekly new confirmed cases from `numerical_data_uganda_cases.csv`:

| week ending | new | cumulative |
|---|---|---|
| 05-17 | 1 | 1 |
| 05-24 | 3 | 4 |
| 05-31 | 5 | 9 |
| 06-07 | 10 | 19 |
| 06-14 | 0 | 19 |
| **06-21** | **1** | **20** |
| 06-28 → 07-19 | 0, 0, 0, 0 | 20 |
| 07-20, 07-21 | 0 | 20 |

Last confirmed case **2026-06-21**; **30 consecutive zero days** to the 07-21 series end, and **37 days** to forecast_date — more than 1.7 maximum incubation periods (21 days). The 07-21 snapshot shows the chain closed out operationally: **active contacts under follow-up = 0**, 821 of 831 listed contacts completed 21-day follow-up, **current admissions = 0**, and 18 recoveries + 2 deaths = 20 = all cases resolved (so there are no deaths pending among known cases).

Rate estimate: 1 case in the last 6 weeks → 0.167/week; 0 cases in the last 5 weeks → a rule-of-three 95% upper bound of ~3/5 = 0.6 cases/week. Against that: 15 of the 20 cases were **imported**, the border remains open (2105 inbound / 1714 outbound travellers, 5465 screened as of 07-21), and the DRC source epidemic roughly doubled between 06-21 and 07-25 (1048 → 3200 confirmed) while Uganda recorded zero importations — evidence that screening/response is currently holding, but with a rising force of infection on the other side of the border.

**Median = 0 new cases and 0 new deaths in every week**, cumulative held at 20 / 2. The 50% bands are degenerate at the anchor because P(zero cases in a given week) is comfortably above 0.75 on these data; the cumulative 75th percentile ticks up to 21 at +3/+4 because the hazard accumulates over 3½–5 weeks (1 − e^(−0.28) ≈ 0.24 at a ~0.08/week rate). Upper 90% bounds are set from Uganda's own demonstrated importation-plus-cluster capacity — 19 cases in the five weeks 05-15 → 06-21 — scaled down for the current containment: hi90 new cases 2, 3, 4, 6 and hi90 cumulative 22, 25, 28, 31 (i.e. up to +11 cases over four weeks at the 95th percentile). Death hi90 of 5 cumulative against 31 cumulative cases implies a CFR of 3/11 = 0.27 on new cases, between Uganda's observed 2/20 = 0.10 (imported cases detected early) and DRC's 0.44–0.55.

---

## 8. Key assumptions and limitations

1. **The 2026-07-22 spike (+369 cases / +236 deaths) is a one-off backlog reclassification**, retained in the anchor but excluded from the forward rate — with 40% weight given to the post-dump trailing days as a partial genuine level shift. If instead it marks a true step change in transmission, the median is too low and outcomes will run near the hi50/hi90 band.
2. **Mild deceleration (1.14 → 1.08/week) is imposed on cases** on capacity-plateau grounds (flat suspected-case flow, flat isolation occupancy). The measured six-week growth is a steady 1.17/week with no deceleration signal, so this is the single most consequential judgement in the DRC forecast.
3. **Deaths are modelled by a same-window death:case ratio (0.55 → 0.52), not a lagged CFR**, because in-repo lag arithmetic is internally inconsistent with a lagged model (post-mortem confirmation puts cases and deaths on the same day). A future shift toward earlier, milder case detection would push this ratio down faster than assumed.
4. **Missing dates** (2026-06-12, 06-26, 06-28, 07-16) mean some 7-day windows are between adjacent-but-unequal dates; the 06-28 Sunday value used for orientation was interpolated as (1274+1333)/2 ≈ 1304 cases and (360+399)/2 ≈ 380 deaths. No forecast figure depends on that interpolation.
5. **Uganda's anchor is 7 days staler than DRC's** (2026-07-21 dashboard vs 2026-07-25 SitRep), so `days_from_anchor` differs by country; the Uganda medians already assume nothing happened in the unobserved 07-22 → 07-28 gap, which is itself an assumption.
6. **No qualitative/narrative source exists in this repository**, so interval widths could not be adjusted by response-capacity, insecurity or data-contestation reporting. This is a pure time-series read, and the DRC intervals are deliberately wide (and right-skewed) to compensate.
7. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover to new countries. Reported confirmed cases are certainly a lower bound on true infections (12010 suspected cases under investigation, unquantified in this file).

## 9. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths are monotonically non-decreasing with horizon for every country × metric × type. ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 ≥ 3630 > 3200; DRC deaths lo90 ≥ 1635 > 1405; Uganda lo90 = 20 and 2 = anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 3200+740+740+815+885 = 6380 ✔; DRC deaths 1405+405+400+430+460 = 3100 ✔; Uganda 20+0+0+0+0 = 20 ✔ and 2+0+0+0+0 = 2 ✔.
- Implied cumulative CFR (DRC) 0.459 → 0.486, inside the observed corridor [0.439 crude, 0.55 incremental, 0.711 resolved-outcome]. ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons), 32 data rows + header; header matches the specified schema exactly. ✔
- Every figure traces to `DRC_numerical_data_daily.csv`, the Uganda CSVs, or the two metadata JSONs. ✔
