# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-18 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-08-18.csv`
**Prior companions:** `reasoning/2026-08-11_numbers-forecast.md` + `forecasts/numbers/2026-08-11.csv` (and the 08-04 / 07-28 files). Used as priors and scored in §3 — not copied. **Last week's asserted turning point is refuted by this week's data and is reversed here; see §3 and §5.**

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-08-15** (85 rows); also recovered, suspected (daily), suspected-in-isolation, suspected-under-investigation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Curated INSP CSVs from `INRB-UMIE/BDBV2026-Data` now run to **2026-08-11**: `latest_value` cases **4566**, deaths **2128**, recovered **918**, isolation **570**. Suspected-cases and under-investigation series still stop at 2026-08-04 (270; 13393). `insp_fallback` for **2026-08-15** (SitRep N°93) returned cases **4945**, deaths **2325**, recovered **1040**, `grid_indicators_found` = those three. `insp_gap_fallbacks` supply 08-12 (N°90), 08-13 (N°91), 08-14 (N°92) — **all three with deaths and recovered transposed** (§4) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (unchanged for a third week) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots for 2026-07-21 and 2026-07-28 — still only two rows, still byte-identical in all 16 fields |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `case_series_end = 2026-07-28`, `latest_cumulative_confirmed_cases = 20`, `latest_total_persons_tested = 2482`, and **`dashboard_updated_relative = "Updated 21 days ago"`** (was 10 last week, 7 the week before) |
| `data/processed/outdated_INSP_reports.csv` | Housekeeping only (3 superseded SitRep PDFs); no numbers used |
| `forecasts/numbers/2026-08-11.csv` | Prior forecast, scored in §3 |

Still **no qualitative/narrative sources in this repository** (no WHO bulletins, no situation-report text). Every number below is arithmetic on the two numeric series. Sole authority per country — INSP (DRC national MoH institute) for DRC, Uganda MoH dashboard for Uganda — so there are no cross-source conflicts to reconcile between organisations. The one *within*-INSP conflict this week (curated GitHub series vs direct SitRep scrape on 08-12…08-15) is resolved in §4.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `..._confirmed_deaths` for DRC; `cumulative_confirmed_cases` / `cumulative_deaths` for Uganda). Suspected cases/deaths are **not** included in any forecast figure.

---

## 2. Frame

**Affected countries.** DRC (large, still-growing epidemic) and Uganda (cross-border chain: 15 imported + **5 local** cases per the dashboard, i.e. a genuine transmission chain, not medevac-only; contained-but-not-closed, so it still counts).

**Week-ending verification (independent of last week's arithmetic).** 2000-01-01 was a Saturday. 2000→2026 = 26×365 + 7 leap days (2000, 04, 08, 12, 16, 20, 24) = 9497 days; 9497 mod 7 = 5; Saturday + 5 = **Thursday**, so 2026-01-01 is a Thursday. Day-of-year for a date in August = 31+28+31+30+31+30+31 = 212 plus the day.
- 2026-08-18 → doy 230; (230−1) mod 7 = 229 − 224 = 5 → Thursday+5 = **Tuesday** (forecast_date).
- 2026-08-15 → doy 227; 226 mod 7 = 2 → **Saturday** (DRC anchor).
- 2026-08-23 → doy 235; 234 mod 7 = 3 → **Sunday** ✔
- 2026-09-13 → doy 256; 255 mod 7 = 3 → **Sunday** ✔

So the next four **Sunday** week-endings on/after forecast_date are **2026-08-23, 08-30, 09-06, 09-13**.

**Anchors (+0).**

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-15** | **4945** | **2325** | `DRC_numerical_data_daily.csv` last row = `insp_fallback` scrape of INSP SitRep N°93 (post `sitrep-n093-mvebdb-15-08-2026`); validated in §4 |
| Uganda | **2026-07-28** | **20** | **2** | Uganda snapshot CSV row 2026-07-28 + cases CSV last row + metadata |

`days_from_anchor`: DRC **8 / 15 / 22 / 29** (08-15 is a Saturday, so the **+1 window is 8 days**, 08-16…08-23; +2/+3/+4 are clean 7-day weeks — handled explicitly in every calculation). Uganda **26 / 33 / 40 / 47** (07-28 → 07-31 is 3 days, +23 = 26; then +7 each; 09-06 → 09-13 = 7 ✔).

---

## 3. Scoring the 2026-08-11 forecast — the turning point was wrong

Prior +1 horizon date was **2026-08-16**, one day past the data. Anchoring on 08-15 and adding one day at the trailing rate (§5: ~95 cases/day, ~52 deaths/day):

| Prior +1 target (2026-08-16) | median | hi50 | hi90 | observed 08-15 | 1-day extrapolation to 08-16 |
|---|---|---|---|---|---|
| DRC cases cumulative | 4699 | 4800 | 5110 | **4945** | ~5040 |
| DRC deaths cumulative | 2196 | 2245 | 2415 | **2325** | ~2377 |

Both land **between hi50 and hi90**, around the **~87th percentile** — inside the 90% band, but only because that band was deliberately fat. On the weekly-new metric the miss is stark: prior +1 median 490 cases for an 8-day window vs an actual 7-day count of **736** (08-08→08-15); prior +1 median 280 deaths vs an actual **409**.

**Diagnosis.** Last week I asserted a turning point on the strength of a single weekly ratio (461/548 = 0.841, computed as "−5.0 sd"). That week's low count was a **reporting deficit**, exactly as flagged in that file's own risk (a): 08-05 had no case values, 08-06 was a mis-parse, 08-07 had no row at all, and the very next reported day (08-09) carried **+172 cases / +95 deaths**, roughly double the neighbouring days. The deficit and its catch-up straddled the 08-08 week boundary. Lesson applied here: **weekly ratios computed across a reporting gap are not evidence of a regime change**; only gap-free multi-week blocks are. The 07-22 dump judgement (one-off, excluded from forward rates) survives a 24th day and is retained.

---

## 4. DRC — data integrity, and what is usable

**Curated vs direct-scrape overlap.** The curated GitHub series (the more authoritative pipeline) now ends **2026-08-11**. Rows for 08-12 → 08-15 come from direct INSP SitRep scrapes. Reading the three columns as stored:

| date | source | cases | "deaths" col | "recovered" col |
|---|---|---|---|---|
| 08-11 | curated | 4566 | 2128 | 918 |
| 08-12 | SitRep N°90 | 4665 | **634** | **2184** |
| 08-13 | SitRep N°91 | 4727 | **749** | **2214** |
| 08-14 | SitRep N°92 | 4843 | **777** | **2272** |
| 08-15 | SitRep N°93 | 4945 | 2325 | 1040 |

A cumulative death count cannot fall from 2128 (08-11) to 634 (08-12) and then rise to 2325 (08-15): **08-12/13/14 have deaths and recovered transposed.** The values sitting in the recovered slot (2184, 2214, 2272) form a strictly increasing sequence that interpolates 2128 → 2325 with daily increments +56, +30, +58, +53 — exactly the recent death tempo. The third numbers (634, 749, 777) match no column (recovered was 918 on 08-11 and 1040 on 08-15) and are **discarded as unidentified**.

**Nothing load-bearing depends on that inference.** The anchor and every rate below use only directly-observed, correctly-ordered cumulative endpoints:
- 08-15 (SitRep N°93) is internally coherent: cases 4945 continues the daily run (+102 from 4843); deaths 2325 > recovered 1040; recovered 918 → 1040 is +122 over 4 days = 30.5/day, matching the 828 → 918 rate of 30/day over 08-08 → 08-11. Unlike the 08-06 mis-parse (cases "5"), there is no sign of corruption. **Accepted as the anchor.**
- The freshest rates use 08-09 (curated) → 08-15 (direct) only.

Carried-forward quirks: 08-05 has only `under_investigation`; **08-06 remains discarded** (cases 5 / deaths 53 against 3973 / 1801 two days earlier — a mis-parsed grid); 08-07 has no row; earlier missing dates 06-12, 06-26, 06-28, 07-16, 07-28, 07-29; and `national_cumulative_suspected_cases` is non-monotonic (246 … 1077 … 349 … 270), so it is a **daily new** suspected count, used qualitatively only.

**Daily flow since the anchor week** (all from directly-observed cumulative levels):

| date | cases | Δcases | deaths (usable) | Δdeaths |
|---|---|---|---|---|
| 08-04 | 3973 | +99 | 1801 | +50 |
| **08-08** | **4209** | +236 over 4 d | **1916** | +115 over 4 d |
| 08-09 | 4381 | **+172** | 2011 | **+95** |
| 08-10 | 4449 | +68 | 2061 | +50 |
| 08-11 | 4566 | +117 | 2128 | +67 |
| 08-12 | 4665 | +99 | (2184) | (+56) |
| 08-13 | 4727 | +62 | (2214) | (+30) |
| 08-14 | 4843 | +116 | (2272) | (+58) |
| **08-15** | **4945** | +102 | **2325** | +53 |

**Every Saturday still has a valid row**, so an anchor-aligned, non-overlapping weekly series needs no interpolation:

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
| 08-08 | 4209 | 1916 | 461 (deficit) | 259 (deficit) |
| **08-15** | **4945** | **2325** | **736** (catch-up) | **409** (catch-up) |

---

## 5. DRC cases — level and growth, with arithmetic

### 5.1 The 461/736 pair is one artifact, not two signals

The gap-free **two-week block** 08-01 → 08-15 is immune to how the deficit split across the 08-08 boundary: 4945 − 3748 = **1197 cases**, i.e. 598.5/week average against 548 the week before.

Fitting a constant weekly ratio *r* from 548 through both weeks: 548r + 548r² = 1197 → r² + r − 2.1843 = 0 → r = (−1 + √9.7372)/2 = **1.060/week** (implied weeks 581 and 616).

Catch-up accounting gives a second, independent split. Baseline daily rate after the spike (08-09 → 08-15, 6 days, clean of the 08-09 increment itself): 4945 − 4381 = 564 → **94.0/day**. The 08-09 increment was 172, i.e. **~78 above baseline**; reassigning that excess to the week it belongs to gives corrected weeks **539** (to 08-08) and **658** (to 08-15). Two-week total unchanged at 1197. Average ratio over the two weeks = √(658/548) = √1.2007 = **1.096/week**.

Either way, the epidemic **did not turn**: reported incidence over the last fortnight ran ~600–660/week against 548 the week before.

### 5.2 Level at the anchor

Endpoint-exact sub-windows inside the clean 08-09…08-15 stretch:
- 08-09 → 08-12 (3 d): 4665 − 4381 = 284 → **94.7/day**
- 08-12 → 08-15 (3 d): 4945 − 4665 = 280 → **93.3/day**
- 08-11 → 08-15 (4 d): 4945 − 4566 = 379 → **94.8/day**

Flat at **~94/day** with no within-window trend. Trailing overlapping 7-day windows that span the gap but have solid starts: 08-02→08-09 = 4381 − 3802 = 579; 08-03→08-10 = 575; 08-04→08-11 = 593 — a stable ~580/week around 08-06/08-08, rising to 658–736/week by 08-15.

### 5.3 Growth rate

*Log-linear regression on the last five Saturday weeks* (418, 487, 548, 461, 736 at t = 0…4; ln = 6.035, 6.188, 6.306, 6.133, 6.601; mean ln 6.2526, mean t 2). Σ(t−2)(ln−mean) = (−2)(−0.2176) + (−1)(−0.0646) + 0 + (1)(−0.1196) + (2)(0.3484) = 0.4352 + 0.0646 + 0 − 0.1196 + 0.6968 = **1.077**; Σ(t−2)² = **10** → slope = **0.1077/week → ratio 1.1137**. Fitted level at t = 4: 6.2526 − 2(0.1077) + 4(0.1077) = 6.4680 → **644/week**.
The last-four-week fit gives slope 0.533/5 = 0.1066 → ratio **1.1125**, fitted level **643/week**. The two agree to within 0.2%.

Residual sd about the 5-point fit: fitted ln = 6.0372, 6.1449, 6.2526, 6.3603, 6.4680; residuals −0.002, +0.043, +0.053, −0.227, +0.133; Σr² = 0.07388; /4 → **sd = 0.136/week on the log scale** (dominated by the deficit/catch-up pair). Slope SE = 0.136/√10 = **0.043**, so the 95% CI on the weekly ratio is 1.1137 × exp(±1.96×0.043) = **[1.023, 1.211]** — growth is certain in sign but poorly determined in size. This drives the interval widths (§7).

*Deceleration check.* Regression on the earlier five weeks (06-20 → 07-18: 221, 271, 287, 365, 418; ln devs −0.3208, −0.1168, −0.0598, 0.1812, 0.3162 about mean 5.7188): Σ(t−2)(ln−mean) = 0.6416 + 0.1168 + 0 + 0.1812 + 0.6324 = 1.572; /10 = 0.1572 → ratio **1.170/week**. So over a 4-week shift of the window the growth ratio fell 1.170 → 1.114, i.e. **−0.014/week**. Straight extrapolation of that deceleration would give 1.100 / 1.086 / 1.072 / 1.058 over the horizon.

### 5.4 Corroborating indicators (weaker than usual this week)

- `national_suspected_cases_in_isolation`: 674 (08-04), 595 (08-08), 704, 716, **570 (08-11)** — no newer values (SitReps N°90–93 return only the three confirmed-outcome indicators). Flat-to-noisy around 570–720, versus a 690–775 plateau in late July. Mildly supportive of a plateau in *current* incidence, not of a decline; the 08-08 value of 595 now looks like part of the same reporting deficit.
- `national_cumulative_recovered_cases`: 776 (08-04) → 828 (08-08) → 918 (08-11) → **1040 (08-15)**: +30.0/day then +30.5/day. Steady, no acceleration in resolutions.
- `national_suspected_cases_under_investigation`: last value **13393 (08-04)** — stale by 11 days. An unresolved pool of that size (versus 4945 confirmed cases) remains the mechanism behind batch confirmations; the +369-case dump of 07-22 is the in-repo precedent.
- daily new suspected cases: last value 270 (08-04), also stale.

### 5.5 Central path

Level at the anchor **λ₀ = 95 cases/day** (= 665/week). Justification: the fitted trend level for the week ending 08-15 is 644/week centred on 08-12; carried forward 3 days at 1.1137/week gives 644 × 1.1137^(3/7) = 644 × 1.047 = 674/week = 96.3/day, and the direct 4- and 6-day observations give 94.0–94.8/day. **95/day** splits them. Note 95/day = 665/week sits between the catch-up-corrected week (658) and the raw reported week (736).

Weekly ratios **1.09 / 1.065 / 1.045 / 1.025**. This is continued growth with deceleration somewhat *faster* than the observed −0.014/week (which would give 1.100/1.086/1.072/1.058) — a deliberate damping, justified by (i) the epidemic's consistent deceleration over three months (1.170 → 1.114), (ii) isolation occupancy that has stopped climbing, (iii) resolutions accruing steadily at 30/day. It is **not** a turning point: nothing in the data supports one, and last week's attempt to impose one failed (§3).

Rate at day 7 = 95 × 1.09 = 103.55; day 14 = 110.28; day 21 = 115.24; day 28 = 118.12.

| horizon | window (days) | rate used | × days | median new |
|---|---|---|---|---|
| +1 | 08-16…08-23 (**8**) | days 1–7 avg 95 × e^(0.086178/2) = 99.18 → 694.3; day 8 at 104.02 | 798.3 | **800** |
| +2 | 08-24…08-30 (7) | midpoint t = 12: 103.55 × e^(0.062975×5/7) = 108.31 | 758.2 | **760** |
| +3 | 08-31…09-06 (7) | midpoint t = 19: 110.28 × e^(0.044017×5/7) = 113.80 | 796.6 | **795** |
| +4 | 09-07…09-13 (7) | midpoint t = 26: 115.24 × e^(0.024693×5/7) = 117.29 | 821.0 | **820** |

Cumulative medians: 4945 + 800 = **5745** → **6505** → **7300** → **8120**. Total 29-day new cases **3175**.

Weekly-equivalents: +1 = 800 × 7/8 = **700**, then 760, 795, 820 — monotone. (The raw +1 median of 800 exceeds the +2 median of 760 only because the +1 window is 8 days.)

Scenario bracket: flat at the *corrected* 658/week over 29 days → 2726; flat at the *reported* 736/week → 3049; pure trend continuation at 1.1137/week → ~3500. The median (3175) sits between "reported-rate plateau" and "trend continues", nearer the former.

---

## 6. DRC deaths — CFR read (arithmetic)

**Weekly deaths (Saturday-aligned):** 73, 106, 146, 196, 228, 239 (organic), 252, 259, **409**. Catch-up-corrected for the same artifact (08-09 death increment 95 against a ~52/day baseline → ~42 excess): 252, **301**, **367**.

**Level.** 08-09 → 08-15 = 2325 − 2011 = 314 over 6 days = **52.3/day** (uses only two directly-observed, correctly-ordered levels — independent of the 08-12/13/14 transposition). Log-linear fit to the last five corrected weekly deaths (228, 239, 252, 301, 367; ln 5.4293, 5.4765, 5.5294, 5.7071, 5.9054; mean 5.60954): Σ(t−2)(ln−mean) = 0.36048 + 0.13304 + 0 + 0.09756 + 0.59172 = 1.1828; /10 = **0.11828 → ratio 1.126/week**; fitted level at t = 4 = e^5.846 = **346/week** (centred 08-12), carried to 08-15 → 346 × 1.126^(3/7) = **364/week = 52/day**. The raw (uncorrected) series 228, 239, 252, 259, 409 gives slope 0.12491 → ratio 1.133 and fitted level **347/week** — the same answer. **λ_D = 52.1/day (365/week) at the anchor.**

**Crude cumulative CFR:** 192/808 = 0.238 (06-14) · 967/2423 = 0.399 (07-19) · 1707/3802 = 0.449 (08-02) · 1916/4209 = 0.455 (08-08) · **2325/4945 = 0.4702 (08-15)**.

**Same-window incremental death:case ratio** — the key parameter, and this week it is unusually clean:

| window | Δdeaths | Δcases | ratio |
|---|---|---|---|
| 07-11 → 07-18 | 228 | 418 | 0.545 |
| 07-18 → 07-25 (organic) | 239 | 487 | 0.491 |
| 07-25 → 08-01 | 252 | 548 | 0.460 |
| 08-01 → 08-08 (raw) | 259 | 461 | 0.562 |
| 08-08 → 08-15 (raw) | 409 | 736 | 0.556 |
| 08-01 → 08-08 (corrected) | 301 | 539 | 0.558 |
| 08-08 → 08-15 (corrected) | 367 | 658 | 0.558 |
| **08-01 → 08-15 (2-week block, gap-immune)** | **668** | **1197** | **0.558** |
| 07-25 → 08-15 (3 weeks) | 920 | 1745 | 0.527 |
| 07-18 → 08-15 (4 weeks, organic) | 1159 | 2232 | 0.519 |

The 2-week block ratio of **0.558** is immune to how the deficit split, and the corrected weeks reproduce it exactly. Working band **[0.46, 0.62]**.

**One-week-lagged ratio** (deaths week *w* / cases week *w−1*): 252/487 = 0.517; 301/548 = 0.549; 367/539 = 0.681. Two-week block: deaths 08-01→08-15 (668) / cases 07-18→08-01 organic (1404 − 369 = 1035) = **0.645**. The lagged ratio is drifting up while the same-window ratio is stable, so the same-window construct is the better operational predictor here (post-mortem community-death confirmation puts many cases and their deaths into the count on the same day — the 07-22 batch's own internal ratio was 236/369 = 0.64).

**Resolved-outcome CFR:** 2325/(2325 + 1040) = **0.6909** (08-11: 2128/3046 = 0.6986). Stable. **Unresolved confirmed pool at the anchor = 4945 − 2325 − 1040 = 1580 cases**, which at a 0.69 eventual CFR alone owes ~1090 further deaths — this is why the near-term death floor is sticky and why weekly deaths are not bounded above by weekly new cases.

**Central path — two methods, which agree to 0.1%.**
- *Same-window ratio 0.558 on the case medians:* 0.558 × (800, 760, 795, 820) = 446, 424, 444, 458 → total **1772**.
- *Direct death-series extrapolation* from 52.1/day at 08-15 with weekly ratios **1.10 / 1.075 / 1.05 / 1.03** (deaths lag cases by ~1 week, so they decelerate one step behind the case ratios): rates at day 7/14/21/28 = 57.31 / 61.61 / 64.69 / 66.63. +1 = 7 days at avg 54.64 (382.5) plus day 8 at 57.60 = 440.1; +2 = 7 × 60.35 = 422.5; +3 = 7 × 63.79 = 446.5; +4 = 7 × 66.07 = 462.5 → total **1773**.

Average and round: **440, 425, 445, 460** (total 1770). Cumulative: 2325 → **2765** → **3190** → **3635** → **4095**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **440** | 2765 | 440/800 = 0.550 | 2765/5745 = 0.481 |
| +2 | **425** | 3190 | 425/760 = 0.559 | 3190/6505 = 0.490 |
| +3 | **445** | 3635 | 445/795 = 0.560 | 3635/7300 = 0.498 |
| +4 | **460** | 4095 | 460/820 = 0.561 | 4095/8120 = 0.504 |

All four same-window ratios sit essentially on the observed 0.558 and inside [0.46, 0.62]. Implied lagged ratios (deaths week *w* / case median week *w−1*, with the 8-day +1 window scaled): 440/841 = 0.523, 425/800 = 0.531, 445/760 = 0.586, 460/795 = 0.579 — inside the observed lagged range [0.517, 0.681]. Implied cumulative CFR climbs 0.470 → 0.504, converging toward but staying well below the 0.691 resolved-outcome ratio, which is the expected arithmetic while a large unresolved pool progressively resolves.

---

## 7. DRC intervals

Bands are placed on the **cumulative increment**, so cumulative ≥ anchor by construction. Weekly-new bands are set on the rate; cumulative bands are built by summing the weekly deviations from the median and shrinking the running sum by **1.00 / 0.95 / 0.92 / 0.90** at +1/+2/+3/+4 (trend error dominates and is near-perfectly correlated across weeks, so shrinkage is milder than last week's 1.00/0.93/0.90/0.88).

**Width calibration from the fit.** Extrapolating the 5-point log-linear fit *k* weeks past its centre (t = 2) carries sd = 0.136 × √(1/5 + (k+2)²/10), plus one week's residual noise (0.136) in quadrature:

| k | extrapolation sd | + noise | 90% multiplier | 50% multiplier |
|---|---|---|---|---|
| 1 | 0.150 | 0.203 | ×(0.72, 1.40) | ×(0.87, 1.15) |
| 2 | 0.191 | 0.235 | ×(0.68, 1.47) | ×(0.85, 1.17) |
| 3 | 0.232 | 0.269 | ×(0.64, 1.56) | ×(0.83, 1.20) |
| 4 | 0.274 | 0.306 | ×(0.61, 1.65) | ×(0.81, 1.23) |

These are used roughly as-is on the upside and **stretched downward**, because the log-linear model cannot represent a genuine turning point and one is entirely possible over a 4-week horizon even though nothing yet indicates it. Named upside mechanisms keep the right tail fat: (a) a second batch confirmation out of the ~13,400-case investigation pool (precedent +369 in one day); (b) further extraction failures followed by catch-up landing inside a horizon week (this has now happened twice); (c) genuine re-acceleration, which the slope CI [1.023, 1.211] does not exclude. Downside: a consolidating response, and the reverse artifact — a horizon week truncated by missing SitReps.

Resulting **case** bands (new): +1 520/690/**800**/925/1180 · +2 470/640/**760**/900/1180 · +3 440/655/**795**/960/1300 · +4 400/660/**820**/1020/1410.
- +1 lo90 520 over 8 days = 65/day = 455/week, i.e. a 38% break below the reported 736 — reachable only via a hard turn or another truncated reporting week.
- +4 lo90 400/week implies sustained −14.5%/week compounding from 665; the outbreak has never yet recorded a genuine weekly decline, so this is placed as a floor, not a scenario.
- +4 hi90 1410/week = 201/day, roughly double the current rate — the batch-dump-plus-re-acceleration corner.

**Death** bands are proportionally tighter on the downside (monotone weekly series since May; the 1580-case unresolved pool makes the floor sticky) and slightly tighter on the upside than cases because the same-window ratio is the best-pinned parameter in this dataset (three independent windows all give 0.558): +1 315/390/**440**/495/625 · +2 295/370/**425**/485/630 · +3 285/380/**445**/520/700 · +4 270/385/**460**/550/750.

Widths, all monotonically non-decreasing with horizon:
- cases new — 90%: 660, 710, 860, 1010 · 50%: 235, 260, 305, 360
- cases cumulative — 90%: 660, 1305, 2050, 2915 · 50%: 235, 470, 735, 1040
- deaths new — 90%: 310, 335, 415, 480 · 50%: 105, 115, 140, 165
- deaths cumulative — 90%: 310, 610, 975, 1385 · 50%: 105, 210, 330, 470

**CFR coherence at the bounds (+4):** hi90 deaths 4935 / median cases 8120 = 0.608 and / hi90 cases 9825 = **0.502**; lo90 deaths 3550 / median cases 8120 = 0.437 and / lo90 cases 6910 = **0.514**. All below the 0.691 resolved ceiling and around the 0.558 incremental ratio. **Upper-tail capacity check:** unresolved pool 1580 × 0.69 = 1090 potential deaths, plus hi90 new cases (9825 − 4945 = 4880) × 0.55 = 2684, total ~3774 available against a +4 hi90 death increment of 4935 − 2325 = 2610 — feasible, not arithmetically impossible.

---

## 8. Uganda

**Nothing new arrived for a third consecutive week. `dashboard_updated_relative` has moved 7 → 10 → "Updated 21 days ago" while `dashboard_as_of_date` stays at 2026-07-28, so the dashboard is now demonstrably frozen for three weeks. This remains a hazard-of-reintroduction statement, not a curve extrapolation. Medians are "no change"; the upper tails carry all the content.**

Evidence from `numerical_data_uganda_cases.csv`: cumulative confirmed 1 (05-15) → 19 (06-05) → **20 (06-21)**, then **0 new on every one of the 37 days from 06-22 to 07-28**. From the last confirmed case (06-21) to forecast_date is 9 + 31 + 18 = **58 days**, well beyond the 42-day end-of-outbreak clock — but that clock cannot be run on a frozen dashboard.

Evidence from the 07-28 snapshot: active contacts under follow-up **0**; 821 of 831 listed contacts completed 21-day follow-up; current admissions **0**; 18 recoveries + 2 deaths = 20, so **all known cases are resolved and no deaths are pending**; 15 imported / 5 local; 2482 persons tested; 5465 travellers screened; 604 alerts / 594 verified.

**Caveat that keeps the tail open.** The 07-28 row is byte-identical to 07-21 in all 16 fields — including counters that must mechanically rise in any active response (persons tested, travellers screened, alerts verified). The newest zeros are **absence of reporting, not evidence of absence**, and the observed hazard window has not lengthened for three weeks while the horizons have moved 21 days further out.

**Hazard arithmetic.** 0 detected events in 06-21 → 07-28 = 37 days = **5.286 weeks**. Jeffreys/Gamma(0.5) posterior mean = 0.5/5.286 = **0.0946 events/week** (rule-of-three 95% upper = 3/5.286 = 0.568/week).
- P(≥1 case in any given week) = 1 − e^(−0.0946) = **0.090** ≪ 0.25 → **median = lo50 = 0 new cases and 0 new deaths at every horizon**.
- Expected events from the anchor, μ = 0.0946 × weeks; P(≥1) = 1 − e^(−μ): +1 (26 d = 3.714 wk) μ = 0.351 → **0.296**; +2 (33 d = 4.714 wk) μ = 0.446 → **0.360**; +3 (40 d = 5.714 wk) μ = 0.541 → **0.418**; +4 (47 d = 6.714 wk) μ = 0.635 → **0.470**.
- Because the metric is the **reported** count, multiply by the probability the dashboard resumes publishing by the horizon. After a 21-day freeze I use **0.55 / 0.65 / 0.72 / 0.78** (lower per-week than last week's schedule, since a longer freeze is evidence of a slower publication process): **0.163, 0.234, 0.301, 0.367**. Only +3 and +4 exceed 0.25 → **hi50 cumulative cases 20, 20, 21, 21**.
- **Upper 90% (95th percentile).** Cluster size given detection, from in-repo evidence: the series contains a one-day batch of **+6** (06-02) and 5 local cases arose from 15 importations (secondary ratio 0.33), so mean cluster ~2–3 with a long right tail. Required P(cluster ≥ k | ≥1 event) = 0.05 / P(reported): +1 → 0.307 (k ≈ 4–5); +2 → 0.214 (k ≈ 6); +3 → 0.166 (k ≈ 8); +4 → 0.136 (k ≈ 10). Set **hi90 cumulative cases 25, 27, 29, 31**.
  Against matching dates in last week's file (25 at 08-23, 27 at 08-30, 29 at 09-06) these are **unchanged**. Two effects cancel: the freeze has lengthened (lower P(reported)) but **DRC importation pressure has risen sharply** — the source epidemic recorded 736 confirmed cases in the week to 08-15, its highest ever, against the 461 (and asserted decline) on which last week's 1-case tightening was justified. That justification is withdrawn.
- **Weekly-new hi90 = 5, 5, 6, 6.** At +1, "new" is by definition cumulative − anchor, so the +1 new hi90 must equal 25 − 20 = 5; its window is 26 days from a stale anchor. The 7-day windows at +2…+4 carry 5–6 not because a constant-hazard week's honest 95th percentile is that high (it is ~1–2), but because the dominant scenario is a long-frozen dashboard resuming and publishing several accrued cases at once. Widths 5, 5, 6, 6 are non-decreasing.
- **Deaths.** All 20 cases resolved and 0 current admissions ⇒ no deaths pending among known cases ⇒ median/lo50/hi50 new deaths 0 and cumulative 2 throughout. hi50 stays 2 because P(≥1 death) ≈ 0.367 × ~0.5 = 0.18 < 0.25 even at +4. hi90 new deaths **1, 1, 2, 2**; hi90 cumulative deaths **3, 3, 4, 4** (the +1 pair is consistent by construction: 3 − 2 = 1). Consistency: at +4 that is 2 extra deaths against 11 extra cases = **0.18**, between Uganda's observed 2/20 = 0.10 (early-detected importations) and DRC's ~0.56.

---

## 9. Key assumptions and limitations

1. **Last week's turning point is withdrawn.** The 461-case week to 08-08 was a reporting deficit (no case values on 08-05, mis-parse on 08-06, no row on 08-07) whose catch-up landed on 08-09 (+172 cases / +95 deaths). The gap-immune two-week block 08-01→08-15 gives 1197 cases against 548 the prior week — growth of **+6.0%/week** on a constant-ratio fit, **+9.6%/week** on catch-up-corrected weeks, **+11.1 to +11.4%/week** on the 4- and 5-week log-linear fits. **No decline is present in the data.** The forecast therefore projects continued, decelerating growth.
2. **The central growth path (1.09 / 1.065 / 1.045 / 1.025) is damped relative to pure extrapolation.** The observed deceleration is −0.014/week (1.170 → 1.114 over a 4-week window shift), which would give 1.100/1.086/1.072/1.058 and ~3500 new cases over 29 days. The chosen path gives **3175**. Continuing flat at the reported 736/week would give 3049; flat at the catch-up-corrected 658/week, 2726.
3. **λ₀ = 95 cases/day and 52.1 deaths/day at 2026-08-15**, both from directly-observed cumulative endpoints 08-09 → 08-15 (94.0 and 52.3/day) reconciled with the regression trend (96.3 and 52.0/day). Sub-window rates 94.7 and 93.3/day show no within-week trend, so the level itself carries roughly ±5–10%.
4. **The anchor rests on a single direct SitRep scrape (N°93, 2026-08-15).** It is accepted because it is internally coherent and continues every series smoothly, unlike the 08-06 scrape which is discarded. But the precedent for a bad single scrape exists, and the SitRep format change (post slugs `sitrep-nNNN-mvb_` → `sitrep-nNNN-mvebdb-`, filenames → `SITREP_MVEBDB_…`) has now broken extraction on 08-05, 08-06, 08-07 and mis-mapped columns on 08-12, 08-13, 08-14. This fragility is priced into the interval widths, not the median.
5. **08-12/13/14 have `national_cumulative_confirmed_deaths` and `national_cumulative_recovered_cases` transposed** (deaths recorded as 634/749/777 between 2128 on 08-11 and 2325 on 08-15). The values 2184/2214/2272 in the recovered slot are almost certainly the deaths; 634/749/777 match no column and are discarded. **Nothing in the forecast depends on this inference** — all rates use 08-09 (curated) and 08-15 (direct) only.
6. **The 07-22 dump (+369 cases / +236 deaths) is still treated as a one-off**, retained in the anchor and excluded from forward rates — no recurrence in 24 days. The ~13,400 cases under investigation (last measured 08-04, now 11 days stale) mean a second dump remains live; that is what the fat right tail is for, not the median.
7. **Deaths use a same-window ratio of 0.558**, which is the best-pinned parameter available: the 2-week gap-immune block gives exactly 0.558 and both catch-up-corrected weeks reproduce it. Cross-checked against direct extrapolation of the death series (1772 vs 1773 total deaths — agreement to 0.1%). Weekly deaths are not capped by weekly new cases: 1580 confirmed cases were unresolved at the anchor, owing ~1090 further deaths at the observed 0.691 resolved CFR.
8. **Uganda's anchor is 21 days stale and its dashboard has not refreshed for three weeks.** The Uganda medians assume nothing happened in the unobserved 07-29 → 08-18 window. Its tails were held at last week's levels at matching dates because a longer freeze (less likely to be reported) offsets a materially larger DRC source epidemic (more likely to seed). **These are hazard-of-reintroduction numbers and would not be defensible as a curve forecast.**
9. **Isolation-occupancy and suspected-case corroboration was weaker this week**: SitReps N°90–93 supply only the three confirmed-outcome indicators, so `national_suspected_cases_in_isolation` stops at 08-11 and `..._under_investigation` at 08-04. The plateau/turn assessment therefore rests almost entirely on the confirmed-case series itself, which is one reason the downside tail is stretched below what the log-linear fit alone would give.
10. **No qualitative/narrative source exists in this repository**, so interval widths could not be informed by response-capacity, vaccination, insecurity or data-contestation reporting. This is a pure time-series read; DRC intervals are wide and right-skewed to compensate.
11. **This forecasts reported counts only** — not ascertainment, not curve-shape change, not spillover. Reported confirmed cases are a lower bound on true infections. No forecast is offered for any other country: nothing in the repository documents transmission elsewhere.

## 10. Self-check

- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 32 rows; all values are non-negative integers. ✔
- Interval widths non-decreasing with horizon for every country × metric × type (DRC widths in §7; Uganda cumulative-cases 90% widths 5, 7, 9, 11 and 50% widths 0, 0, 1, 1; Uganda cumulative-deaths 90% widths 1, 1, 2, 2). ✔
- Cumulative ≥ anchor everywhere (DRC cases lo90 min 5465 > 4945; DRC deaths lo90 min 2640 > 2325; Uganda lo90 = 20 and 2 = the anchors). ✔
- Cumulative medians = anchor + running sum of weekly-new medians: DRC cases 4945 + 800 + 760 + 795 + 820 = **8120** ✔; DRC deaths 2325 + 440 + 425 + 445 + 460 = **4095** ✔; Uganda 20 + 0×4 = 20 ✔ and 2 + 0×4 = 2 ✔.
- At +1, cumulative = anchor + new at **every** quantile (DRC cases 4945 + 520/690/800/925/1180 = 5465/5635/5745/5870/6125 ✔; DRC deaths 2325 + 315/390/440/495/625 = 2640/2715/2765/2820/2950 ✔; Uganda 20 + 0/0/0/0/5 = 20/20/20/20/25 ✔ and 2 + 0/0/0/0/1 ✔).
- Implied DRC cumulative CFR 0.481 → 0.504 versus 0.4702 observed at the anchor, bounded above by the 0.691 resolved-outcome ratio; implied same-window death:case ratios 0.550, 0.559, 0.560, 0.561 versus the 2-week block observation of 0.558 and the band [0.46, 0.62]. ✔
- 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 data rows + header; header matches the specified schema exactly. ✔
- Horizon dates are the four Sundays 08-23 / 08-30 / 09-06 / 09-13, all on/after forecast_date, day-of-week verified by day-of-year arithmetic anchored on 2000-01-01 = Saturday; DRC `days_from_anchor` 8/15/22/29 (+1 window is 8 days, handled explicitly in the rate arithmetic), Uganda 26/33/40/47. ✔
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `forecasts/numbers/2026-08-11.csv`. ✔
