# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-04 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-08-04.csv`
**Prior companion forecast:** `reasoning/2026-07-28_numbers-forecast.md` (+ `forecasts/numbers/2026-07-28.csv`) — used as a prior and explicitly scored below, not copied.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-08-02** (73 rows); also recovered, suspected, suspected-in-isolation, suspected-under-investigation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub-curated INSP CSVs run to **2026-08-01** (cases 3748, deaths 1657, recovered 708, under investigation 13988). The **2026-08-02** row came from the `insp_fallback` direct scrape of INSP **SitRep N°80 of 02-08-2026** (`insp.cd/sitrep-n080-mve-b_02-08-2026/`), values cases **3802**, deaths **1707**, recovered **727**, suspected 275, in isolation 707, under investigation 14466. `insp_gap_fallbacks` also documents the 07-12 / 07-14 / 07-21 / 07-24 back-fills |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots for **2026-07-21 and 2026-07-28** (two rows, identical in every field) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_as_of_text = "Tuesday, 28 July 2026"`, `dashboard_updated_relative = "Updated 7 days ago"`, `case_series_end = 2026-07-28`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 2482` |
| `data/processed/outdated_INSP_reports.csv` | Housekeeping only (superseded SitRep PDFs); no numbers used |
| `forecasts/numbers/2026-07-28.csv` | Prior forecast, scored against the newly observed week (§3) |

There are still **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text). Every number below is arithmetic on the two numeric series. Sole authority per country: INSP (DRC national MoH institute) for DRC, Uganda MoH dashboard for Uganda, so there are no cross-source conflicts to reconcile. Where the curated GitHub CSV (through 08-01) and the direct INSP SitRep scrape (08-02) coexist, both are INSP-derived and agree on overlapping dates; the SitRep is the primary document, so the 08-02 row is used as the anchor.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `..._confirmed_deaths` for DRC; `cumulative_confirmed_cases` / `cumulative_deaths` for Uganda). Suspected cases/deaths are **not** included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large, still-growing epidemic) and Uganda (cross-border chain: 15 imported + **5 local** cases per the dashboard, i.e. a real transmission chain, not medevac-only; contained-but-not-closed, so it still counts).

**Week-ending verification.** 2026-01-01 is a Thursday (2024-01-01 was a Monday; 2024 is a leap year → +366 mod 7 = +2 → 2025-01-01 Wednesday; +365 → 2026-01-01 Thursday). Day-of-year for 2026-08-04 = 31+28+31+30+31+30+31 + 4 = **216**; (216−1) mod 7 = 5 → Thursday+5 = **Tuesday**. So forecast_date is a Tuesday and the next four **Sunday** week-endings on/after it are **2026-08-09, 08-16, 08-23, 08-30** (check: 08-09 is day 221, (221−1) mod 7 = 3 → Thursday+3 = Sunday ✔).

Convenient fact: 2026-08-02 is day 214, (214−1) mod 7 = 3 → **Sunday**. The DRC anchor therefore falls exactly on a week-ending, so all four DRC windows are clean 7-day weeks (last week the +1 window was 8 days).

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-02** | **3802** | **1707** | `DRC_numerical_data_daily.csv` last row = INSP SitRep N°80 (metadata `insp_fallback`) |
| Uganda | **2026-07-28** | **20** | **2** | Uganda snapshot CSV row 2026-07-28 + cases CSV last row |

`days_from_anchor`: DRC 7 / 14 / 21 / 28. Uganda 12 / 19 / 26 / 33 (07-28 → 07-31 is 3 days, +9 = 12).

Other DRC data quirks carried forward: dates **06-12, 06-26, 06-28, 07-16, 07-28, 07-29** are missing from the daily file (07-30's entry therefore covers three days); and `national_cumulative_suspected_cases` is **non-monotonic** (246 … 1077 … 349 … 275), so it is a current/daily count, not a cumulative — used qualitatively only.

---

## 3. Scoring last week's forecast (why the method is adjusted)

Prior +1 target was 2026-08-02, DRC cases cumulative: median **3940**, lo50 3810, lo90 3630. **Observed: 3802.** New cases over the prior 8-day window (07-25 → 08-02) = 3802 − 3200 = **602** vs prior median 740 and lo50 610 — i.e. the outcome landed a shade *below* lo50, roughly the ~24th percentile. Deaths cumulative: median 1810, observed **1707** (new 302 vs median 405, lo50 325) — also below lo50.

Diagnosis: the prior blended 60% trend / 40% "trailing three post-dump days" (which then averaged 98/day) and so over-levelled. The **pure organic-trend** projection in the prior file (74.4/day × 8 = 595) predicted 602 almost exactly. **Correction applied this week: the level (λ₀) is taken from the last full clean 7-day window only, with no upweighting of the noisiest trailing days**, and the death path is cross-checked against the death series in its own right rather than derived from cases alone.

---

## 4. DRC — recent daily flow and artifact handling

| date | cases | Δcases | deaths | Δdeaths | days covered |
|---|---|---|---|---|---|
| 07-21 | 2536 | +63 | 1033 | +34 | 1 |
| **07-22** | **2905** | **+369** | **1269** | **+236** | 1 (backlog dump) |
| 07-23 | 2973 | +68 | 1309 | +40 | 1 |
| 07-24 | 3075 | +102 | 1354 | +45 | 1 |
| 07-25 | 3200 | +125 | 1405 | +51 | 1 |
| 07-26 | 3262 | +62 | 1437 | +32 | 1 |
| 07-27 | 3360 | +98 | 1487 | +50 | 1 |
| 07-30 | 3605 | +245 | 1587 | +100 | **3** (81.7 / 33.3 per day) |
| 07-31 | 3674 | +69 | 1621 | +34 | 1 |
| 08-01 | 3748 | +74 | 1657 | +36 | 1 |
| 08-02 | 3802 | +54 | 1707 | +50 | 1 |

Artifacts identified:
1. **2026-07-22 backlog/reclassification dump** (+369 cases, +236 deaths; batch ratio 236/369 = **0.64**) — confirmed again as a one-off: nothing comparable has recurred in the eleven days since. Retained in the anchor, stripped from all forward-rate estimation.
2. **Missing 07-28/07-29** means the 07-30 SitRep carries three days at once. Its 81.7/day is *above* the surrounding run while 07-31 → 08-02 runs at (69+74+54)/3 = **65.7/day** — the classic front-loaded-catch-up-then-light-days pattern. I therefore do **not** treat the last three days as a slowdown signal; I use the whole 6–7-day span (73.7–77.1/day). This is the single methodological choice most likely to be wrong in either direction.
3. **08-02 itself looks mildly artefactual in composition** (+54 cases but +50 deaths, a same-day ratio of 0.93 against a recent run of ~0.5) — another reason to work with weekly aggregates, not daily values.

**Dump-removed ("organic") series** — subtract 369 cases / 236 deaths from every date ≥ 07-22:
07-22 2536/1033 · 07-25 2831/1169 · 07-26 2893/1201 · 07-27 2991/1251 · 07-30 3236/1351 · 07-31 3305/1385 · 08-01 3379/1421 · **08-02 3433/1471**

---

## 5. DRC cases — growth read (arithmetic)

Seven-day organic windows, as mean new confirmed cases per day:

| 7-day window | cases start → end | Δ | per day |
|---|---|---|---|
| 06-13 → 06-20 | 782 → 1003 | 221 | 31.6 |
| 06-20 → 06-27 | 1003 → 1274 | 271 | 38.7 |
| 06-27 → 07-04 | 1274 → 1561 | 287 | 41.0 |
| 07-04 → 07-11 | 1561 → 1926 | 365 | 52.1 |
| 07-11 → 07-18 | 1926 → 2344 | 418 | 59.7 |
| 07-18 → 07-25 (organic) | 2344 → 2831 | 487 | 69.6 |
| **07-26 → 08-02 (clean, no dump either end)** | **3262 → 3802** | **540** | **77.1** |
| 07-25 → 08-01 (organic) | 2831 → 3379 | 548 | 78.3 |

Week-over-week ratios (organic, t = 0…6 using the 78.3 alignment): 38.7/31.6 = 1.225; 41.0/38.7 = 1.059; 52.1/41.0 = 1.271; 59.7/52.1 = 1.146; 69.6/59.7 = 1.166; 78.3/69.6 = **1.125**.
Product = 1.225 × 1.059 × 1.271 × 1.146 × 1.166 × 1.125 = 2.4787; ln = 0.9078; /6 = 0.15130 → **geometric-mean weekly growth = e^0.15130 = 1.163 (+16.3%/week)**.

Log-linear least squares on ln(per-day) vs week index t = 0…6 (ln values 3.4532, 3.6558, 3.7136, 3.9533, 4.0893, 4.2429, 4.3605; mean 3.92409; Σ(t−3)² = 28; Σ(t−3)(y−ȳ) = 4.2718):
**slope = 4.2718/28 = 0.15256/week → ×1.165/week**, doubling time ln2/0.15256 = 4.54 weeks = **31.8 days**. Fitted value at t = 6 = e^(3.46641 + 0.91536) = 80.0/day vs observed 78.3 (residual −2%); residuals across all seven points are within ±0.06 in log space, i.e. no curvature — but the **two most recent ratios are 1.166 then 1.125**, the first hint of flattening.

Alternative window alignment (07-12/19/26/08-02) gives weekly organic increments 460, 470, 540 → ratios 1.022, 1.149; noisy, same central story.

**λ₀ (level at the anchor).** Last clean week 07-26 → 08-02 = 540 new cases = **77.1/day, centred on 07-30**. This is the level carried forward (per §3, no upweighting of 07-31…08-02).

**Central weekly growth: 1.12, 1.10, 1.08, 1.06** for weeks +1…+4, applied from the 07-30-centred baseline to each future week's midpoint (08-06, 08-13, 08-20, 08-27 — exactly 7/14/21/28 days after 07-30, so one growth factor per step):

| horizon | window | rate at midpoint (per day) | × 7 days | median new |
|---|---|---|---|---|
| +1 | 08-03…08-09 | 77.1 × 1.12 = 86.4 | 605 | **600** |
| +2 | 08-10…08-16 | 86.4 × 1.10 = 95.0 | 665 | **660** |
| +3 | 08-17…08-23 | 95.0 × 1.08 = 102.6 | 718 | **715** |
| +4 | 08-24…08-30 | 102.6 × 1.06 = 108.8 | 761 | **760** |

Cumulative medians: 3802 + 600 = **4402** → **5062** → **5777** → **6537**. Implied 28-day multiple 6537/3802 = 1.719 → doubling time 28 × ln2/ln1.719 = 35.8 days versus the ~31.8 days measured — i.e. a deliberate mild deceleration, no turning point.

Why deceleration rather than the measured 1.163–1.165 (which would give 629/733/854/995, total 3211 instead of 2735):
- the most recent measured ratio is **1.125**, below the six-week mean;
- **suspected cases in isolation are flat**: 763, 753, 736, 753, 737, 725, 722, 724, 734, 737, 738, 722, 766, 755, 773, 723, 733, 748, 760, 690, 707 from 07-10 to 08-02 — a four-week plateau at ~690–775, i.e. isolation capacity is not expanding with the epidemic;
- **daily new suspected cases are flat-to-lower**: 340, 326, 321, 374, 321, **227, 275** for 07-25 → 08-02, the last two the lowest since 07-05.
No decline is imposed — the data do not support a turning point. Against deceleration, and the reason the right tail is fat: `national_suspected_cases_under_investigation` keeps climbing, 12010 (07-25) → 13882 (07-27) → 13988 (08-01) → **14466 (08-02)**, i.e. +2456 in 8 days (~307/day) of unresolved backlog — direct fuel for another 07-22-style batch confirmation.

---

## 6. DRC deaths — CFR read (arithmetic)

Crude cumulative CFR (confirmed deaths / confirmed cases): 06-14 192/808 = 0.238; 06-21 267/1048 = 0.255; 07-05 521/1624 = 0.321; 07-12 719/1963 = 0.366; 07-19 967/2423 = 0.399; 07-25 1405/3200 = 0.439; **08-02 1707/3802 = 0.4490** — still creeping up but decelerating (+0.010 this week vs +0.040 last week).

Same-window incremental death:case ratio:

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 06-13 → 06-20 | 73 | 221 | 0.330 |
| 06-20 → 06-27 | 106 | 271 | 0.391 |
| 06-27 → 07-04 | 146 | 287 | 0.509 |
| 07-04 → 07-11 | 196 | 365 | 0.537 |
| 07-11 → 07-18 | 228 | 418 | 0.545 |
| 07-25 → 08-01 (both ends post-dump ⇒ clean) | 252 | 548 | **0.460** |
| **07-26 → 08-02 (clean)** | **270** | **540** | **0.500** |
| 07-19 → 08-02, 14 d, dump subtracted | 1010 cases / 504 deaths | — | **0.499** |

Method note (unchanged from the prior, re-verified): a **same-window** ratio is used rather than a lagged CFR because lagging raises the ratio monotonically and implausibly (07-18→07-25 organic deaths vs 07-11→07-18 cases = 239/418 = 0.572; L = 14 d → 467/652 = 0.716), the signature of **community deaths confirmed post-mortem**, which enter the case and the death count on the same day. The 07-22 batch's own ratio of 0.64 is direct evidence of this mechanism.

So the incremental ratio has drifted **0.545 (mid-July) → ~0.50 (last clean week)**. Two corroborations:
- **Resolved outcomes.** Cumulative 1707/(1707+727) = **0.7013**; but on the last clean week's *flow* it is 270/(270+144) = **0.652** (recoveries 583 → 727 = +144) — falling, consistent with a genuinely declining CFR rather than a data artifact.
- **Unresolved pool.** 3802 − 1707 − 727 = **1368 confirmed cases still unresolved** at the anchor. At a 0.45–0.65 eventual CFR that pool alone owes 615–890 deaths over the coming weeks, which is what makes the near-term death floor sticky (see the interval discussion).

**Central path.** Two independent estimates, then averaged:
- *CFR method*, ratios 0.50 / 0.49 / 0.48 / 0.47 on the case medians: 0.50 × 600 = 300; 0.49 × 660 = 323; 0.48 × 715 = 343; 0.47 × 760 = 357 (total 1323).
- *Death-series method*: baseline 265 deaths/week (mean of the two most recent clean weeks, 252 and 270, centred ~07-30) grown at case-growth-minus-CFR-decline = 1.08 / 1.07 / 1.06 / 1.05: 286, 307, 325, 341 (total 1259). Observed weekly death counts on the clean alignment are 228 → 239 → 252 (ratios 1.048, 1.054), so the death series is growing *more slowly* than cases — exactly the arithmetic of a falling incremental ratio.

Average and round: **295, 315, 335, 350** new deaths (total 1295).

| horizon | new deaths | cum. deaths | implied incremental ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **295** | 2002 | 295/600 = 0.492 | 2002/4402 = 0.455 |
| +2 | **315** | 2317 | 315/660 = 0.477 | 2317/5062 = 0.458 |
| +3 | **335** | 2652 | 335/715 = 0.469 | 2652/5777 = 0.459 |
| +4 | **350** | 3002 | 350/760 = 0.461 | 3002/6537 = 0.459 |

Every incremental ratio sits inside the last-two-weeks observed band [0.460, 0.500], and the implied cumulative CFR rises only 0.449 → 0.459, well inside the corridor bounded below by the crude CFR (0.449) and above by the flow-resolved ratio (0.652) and cumulative resolved ratio (0.701).

---

## 7. DRC intervals

Bands are placed on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are set on the rate, then cumulative bands are built by summing the weekly deviations and shrinking by 1.00 / 0.92 / 0.90 / 0.88 at +1/+2/+3/+4 — i.e. the dominant error (a misjudged growth rate) is treated as strongly but not perfectly correlated across weeks.

Empirical width calibration:
- **Week-to-week growth noise.** sd of the six ln(weekly ratios) (0.2029, 0.0573, 0.2398, 0.1363, 0.1535, 0.1178; mean 0.15127) = **0.064/week**. Combined with ~8% level uncertainty in λ₀ this gives a *pure-trend* 1-week 90% interval of only ×(0.85, 1.18) → 490–687 cases. That is too tight, because it excludes the two artifact modes that actually occurred in this series: a **batch dump** (+369 in one day, once in 11 weeks) and a **reporting gap** (six dates missing in 11 weeks, which pushes counts across week boundaries). The published bands are therefore wider and right-skewed.
- **Cases +1**: lo90 390 ≈ 56/day (plateau/turn plus a gap-truncated week); lo50 505 ≈ 72/day (flat at the current rate, zero growth); hi50 700 ≈ 100/day; hi90 1020 ≈ 146/day (trend growth plus partial reclassification out of the 14,466 under-investigation pool).
- **Cases +4**: lo90 310/week ≈ 44/day implies a sustained −13%/week decline (never yet observed); hi90 1800/week ≈ 257/day implies ~+35%/week, against a maximum observed organic ratio of 1.271 and 2.05 including the dump. Both tails are deliberately generous.
- **Deaths** are the *steadier* series (228, 239, 252, 270 per week — monotone, ratios ~1.05), and the 1368-case unresolved pool makes the near-term floor sticky, so death bands are proportionally **narrower on the downside** than case bands: +1 lo90 195 is still a 28% drop from last week's observed 270. Upside death bands are anchored on the observed batch ratio: 510 deaths at +1 pairs with ~800 cases at a 0.64 batch ratio, inside the case hi50–hi90 range.

Resulting widths (all monotonically increasing with horizon):
- cases new 90%: 630, 910, 1200, 1490 · 50%: 195, 310, 395, 485
- cases cum 90%: 630, 1420, 2465, 3725 · 50%: 195, 465, 810, 1215
- deaths new 90%: 315, 410, 520, 630 · 50%: 130, 155, 190, 225
- deaths cum 90%: 315, 665, 1120, 1650 · 50%: 130, 265, 425, 615

CFR coherence at the bounds: +4 hi90 deaths 4160 / median cases 6537 = 0.636 (< 0.701 resolved ceiling) and / hi90 cases 9095 = 0.457; +4 lo90 deaths 2510 / median cases 6537 = 0.384 (> 0.330, the lowest ratio ever observed) and / lo90 cases 5370 = 0.467. Marginal upper death quantiles exceed the *median* case path only in the sense of unmatched marginals; the scenario that generates them is a high-CFR batch reclassification, which pairs them with the upper case quantiles.

---

## 8. Uganda

**Data are thin (20 cases in total, none for six weeks) and the dashboard now appears frozen. This is a hazard-of-reintroduction statement, not a curve extrapolation: the medians are "no change" and the upper tails carry the content.**

Evidence from `numerical_data_uganda_cases.csv`: cumulative confirmed rose 1 (05-15) → 19 (06-05) → **20 (06-21)**, and every day from **06-22 to 07-28 is 0** — **37 consecutive zero days in the series, 44 days from the last confirmed case to forecast_date** (06-21 → 06-30 = 9 days, + 31 in July, + 4 = 44). That exceeds two maximum incubation periods (21 d) and the 42-day WHO end-of-outbreak clock.

Evidence from the 07-28 snapshot: active contacts under follow-up **0**; 821 of 831 listed contacts completed 21-day follow-up; current admissions **0**; 18 recoveries + 2 deaths = 20, so **all known cases are resolved and no deaths are pending**; 15 imported / 5 local; 5465 travellers screened; 2482 persons tested; 604 alerts / 594 verified.

**Important caveat that keeps the tail open.** The 07-28 snapshot row is **byte-identical to the 07-21 row in all 16 fields**, including counters that must mechanically increase in any active response (travellers screened, persons tested, alerts verified), and the metadata says "Updated 7 days ago". The dashboard is therefore **frozen / not being refreshed**, so the newest zeros (and, by extension, the forward-filled zeros in the case series after ~07-21) are **weak evidence**, not confirmed observations. I tighten the upper tail relative to last week, but only modestly.

Hazard arithmetic: 0 detected introductions in 5.29 weeks (06-21 → 07-28). Jeffreys/Gamma(0.5) posterior mean = 0.5/5.29 = **0.095 events/week**; rule-of-three 95% upper bound = 3/5.29 = 0.57/week.
- P(≥1 case in a given week) = 1 − e^(−0.095) ≈ **0.09** — far below 0.25, so **median = lo50 = hi50 = 0 new cases and 0 new deaths every week**.
- Cumulative: expected events by +1 (12 d = 1.71 wk) 0.163 → P = 0.15; by +2 (2.71 wk) 0.258 → P = 0.23; by +3 (3.71 wk) 0.353 → P = 0.30; by +4 (4.71 wk) 0.448 → P = **0.36**. So the cumulative 75th percentile crosses 1 case at **+3 and +4** → hi50 cumulative cases 20, 20, **21, 21**.
- Upper 90% (95th percentile) for cumulative: needs P(total ≥ x) ≈ 0.05. With cluster size given detection ~2–3 (the series shows a one-day batch of **+6 on 06-02** and 5 local cases from 15 importations), P(total ≥ 6) ≈ 0.36 × ~0.25 ≈ 0.09 and P(total ≥ 9) ≈ 0.05 at +4. Set hi90 cumulative **22, 24, 26, 28** (up to +8 cases at the 95th percentile by 08-30) — tighter than last week's 22/25/28/31 because another week of zeros accrued, but not tighter still, because (a) the dashboard is frozen and (b) the DRC source epidemic grew 3200 → 3802 (+19%) in the same week with a 14,466-strong under-investigation backlog, so importation pressure is rising, not falling.
- Weekly-new hi90 = **2, 3, 3, 4**. Note deliberately: for a *constant-hazard* process the single-week upper tail is horizon-independent (the honest weekly 95th percentile is ~2 every week); the small increase encodes the rising DRC force of infection, and the near-flat step +2 → +3 is intentional rather than an error.
- Deaths: hi90 new 1, 1, 1, 2 and hi90 cumulative 3, 3, 4, 4. Consistency check: at +4 that is 2 extra deaths against 8 extra cases = **0.25**, between Uganda's observed 2/20 = 0.10 (early-detected importations) and DRC's 0.46–0.50. hi50 cumulative deaths stays at 2 because P(≥1 death) ≈ 0.36 × ~0.3 ≈ 0.11 < 0.25.

---

## 9. Key assumptions and limitations

1. **Level from the last clean week only.** λ₀ = 540 cases/week (77.1/day, 07-26 → 08-02) with **no** upweighting of 07-31…08-02 (65.7/day), because 07-30's three-day entry plausibly front-loaded catch-up for the missing 07-28/07-29. If instead 65.7/day is the true current rate, the whole case path is ~15% too high and outcomes will run near lo50.
2. **Mild deceleration (1.12 → 1.06/week) is imposed**, against a measured 1.163–1.165/week with no curvature. Support: the latest ratio is 1.125, isolation occupancy has been flat for four weeks and new-suspect flow is flat-to-lower. This remains the single most consequential judgement; a continuation at 1.165 would put 4-week new cases at ~3210 rather than 2735 (still inside hi50).
3. **The 07-22 dump (+369/+236) is treated as a one-off**, retained in the anchor and excluded from forward rates — vindicated by eleven subsequent days with no recurrence. The 14,466 cases under investigation mean a *second* dump is a live possibility; that is what the fat right tail is for, not the median.
4. **Deaths use a same-window death:case ratio (0.50 → 0.46), cross-checked against direct extrapolation of the death series**, not a lagged CFR — post-mortem confirmation puts cases and deaths on the same day in this outbreak. A shift toward earlier, milder detection would push the ratio down faster than assumed; the 1368 unresolved confirmed cases argue the opposite in the near term.
5. **Anchor provenance asymmetry**: the 08-02 DRC row comes from a direct INSP SitRep scrape (`insp_fallback`, report N°80), one day newer than the curated GitHub CSVs (08-01, cases 3748 / deaths 1657). The two agree in level and trend, and the SitRep is the primary MoH document, so no reconciliation was needed; but the anchor rests on a single scraped grid rather than the curated series.
6. **Uganda's anchor is 5 days staler than DRC's** and its dashboard has stopped updating (identical 07-21 and 07-28 rows). The Uganda medians assume nothing happened in the unobserved 07-29 → 08-04 window; that is an assumption, and it is the reason the Uganda tails were not tightened further.
7. **No qualitative/narrative source exists in this repository**, so interval widths could not be informed by response-capacity, insecurity or data-contestation reporting. This is a pure time-series read; DRC intervals are deliberately wide and right-skewed to compensate.
8. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover to new countries. Reported confirmed cases are a lower bound on true infections (14,466 suspected cases under investigation, unquantified in this file). No forecast is offered for any other country: nothing in the repository documents transmission elsewhere.

## 10. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths are monotonically non-decreasing with horizon for every country × metric × type (DRC widths listed in §7; Uganda cumulative 90% widths 2, 4, 6, 8). ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 ≥ 4190 > 3802; DRC deaths lo90 ≥ 1900 > 1707; Uganda lo90 = 20 and 2 = anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 3802 + 600 + 660 + 715 + 760 = **6537** ✔; DRC deaths 1707 + 295 + 315 + 335 + 350 = **3002** ✔; Uganda 20 + 0×4 = 20 ✔ and 2 + 0×4 = 2 ✔.
- Implied DRC cumulative CFR 0.455 → 0.459, inside the observed corridor [0.449 crude at anchor, 0.460–0.500 recent incremental, 0.652 flow-resolved, 0.701 cumulative-resolved]; implied incremental ratios 0.492 → 0.461 all inside [0.460, 0.500]. ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 data rows + header; header matches the specified schema exactly. ✔
- Horizon dates are the four Sundays 08-09/08-16/08-23/08-30, all on/after forecast_date, day-of-week verified by explicit day-of-year arithmetic. ✔
- Every figure traces to `DRC_numerical_data_daily.csv`, `DRC_numerical_data_daily_metadata.json`, the two Uganda CSVs, `numerical_data_uganda_metadata.json`, or `forecasts/numbers/2026-07-28.csv`. ✔
