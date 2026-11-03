# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-11-03 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-11-03T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-11-03.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-10-27.csv` + `reasoning/2026-10-27_numbers-forecast.md` — scored in §3, used as a prior, not copied.

**Headline: the death step of late October has partially unwound and both metrics are now on a clean plateau — and the main methodological change this round is an explicit day-of-week weighting of the 8-day `+1` window.** The file now runs to **2026-10-31**, a Saturday. The last two Sun–Sat weeks are cases 509 → **503** and deaths 280 → **262**: cases flat (ratio 0.988), deaths retracing 6.4% of the +24% step. Last round's biggest call — λ_D = 37.5 deaths/day — verified almost exactly (realised 37.43/day, log error −0.002); the case level was under-called by 4% (λ₀ = 69.0 against a realised 71.86/day). **The corrections this round: λ₀ 69.0 → 71.5 cases/day, λ_D 37.5 → 37.4 deaths/day, the death:case ratio 0.535–0.540 → 0.518–0.523, case widths trimmed a further 5%, deaths σ scaling 1.10 × cases → 1.08 ×, and — new — the `+1` window is costed at 8.321 (cases) / 8.20 (deaths) *day-equivalents* rather than 8 flat days, because 2026-11-01 … 2026-11-08 contains two Sundays and Sunday is reliably the highest-reporting day of the week.**

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-10-31** (163 data rows); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor confirmation (SitRep N°170 for 2026-10-31); curated-vs-parser status; the dropped 2026-10-30 death value; the history of the 10-01 … 10-08 mis-parses |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). **Unchanged for a fourth round** — no new republication. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Re-read. Contains **no case or death counts and no intervention data**. Every layer is static or ends before/early in the outbreak (OSRM static 2026-03; cross-border static 2026-05; IDP weekly ends 2025-12-22; Flowminder OD snapshot 2026-03/04; short-trip cohorts end 2026-06-08). Nothing here can inform the late-October/November trend, so no mobility figure enters the forecast |
| `forecasts/numbers/2026-10-27.csv`, `reasoning/2026-10-27_numbers-forecast.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV and are listed in §1.1.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Only population-level surveillance counts and dates were used. Nothing laboratory-, clinical- or protocol-related was retrieved, restated or reconstructed; where a source could have contained such material (the mobility README, the SitRep provenance records) I used only the high-level count/date/provenance facts.

### 1.1 Data-quality notes taken from the files themselves

1. **The anchor's last two days are parser output; the curated feed again reports `downloaded_this_run: false`.** The metadata shows the curated GitHub CSVs with `latest_date: 2026-10-29` (cases **10351**, deaths **5026**, recovered 2788, isolation 1101) and `downloaded_this_run: false`, `used_local_cache: false` for every GitHub file. The rows for 10-30 and 10-31 come from the INSP SitRep parser: `insp_gap_fallbacks` for 2026-10-30 (SitRep N°169) and both `insp_gap_fallbacks` and `insp_fallback` for 2026-10-31 (SitRep N°170: cases **10467**, deaths **5103**, recovered 2824, isolation 980). Last round the parser supplied three of the anchor's days; this round it supplies two. This is a **width** argument (§7.2), not a level argument.
2. **The parser's 2026-10-30 death value is demonstrably wrong and is correctly blank in the combined CSV.** The metadata's `insp_gap_fallbacks` entry for 10-30 gives `national_cumulative_confirmed_deaths: "5372"`, which is **above** the 10-31 value of 5103 and 346 above 10-29's 5026 — non-monotone and impossible. The combined CSV keeps 10-30's cases (10414) and leaves deaths blank. **I do not repair, interpolate or guess the 10-30 death figure.** Every death rate below is a gap-immune difference of two *observed* cumulative endpoints; the 10-29 → 10-31 step is handled as a two-day block (+77, i.e. 38.5/day). A plausible single-digit mis-read (5072 would fit) is noted and **not** used.
3. **The 10-07 and 10-08 rows remain blank for cases and deaths** (the early-October wrong-grid-cell failure that produced "4"/"2" and was overridden by GitHub on 10-01, 10-04, 10-05, 10-06). No value is interpolated across them. The failure has now not recurred for cases/deaths since 10-08, though note 2 shows the parser can still mis-read a cell.
4. **2026-10-03 still has no row at all.** It is never used as a rate endpoint.
5. **Every Saturday from 2026-08-08 to 2026-10-31 is present** (08-08, 08-15, 08-22, 08-29, 09-05, 09-12, 09-19, 09-26, 10-03, 10-10, 10-17, 10-24, **10-31**), so **Sun–Sat weeks are intact back to 2026-08-09** and every weekly total in §4 is an exact cumulative difference at two Saturday endpoints. The anchor is again a Saturday, so the Sun–Sat grid is retained.
6. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single day in the last 21 is **+96** (Sun 10-25) and the smallest **+52** (Tue 10-27); §4.1 shows these are day-of-week structure, not shocks. The 08-05 row (cases "1", deaths "850") remains a mis-parsed grid and is excluded from every rate window.
7. **Only one new curated-vs-parser conflict since last round**, at 2026-10-27, and it is in `national_suspected_cases_in_isolation` only (github 936 vs parser 36; github retained). No conflict in confirmed cases or deaths.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification (independent, by day-of-year).** 2026 is not a leap year. Cumulative day-of-year at month start: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So Oct d → doy 273 + d; Nov d → doy 304 + d. The fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-31 → doy 304; 304 − 209 = 95; 95 mod 7 = 4 → Tue + 4 = **Saturday** (anchor).
- 2026-11-03 → doy 307; 98 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-11-08 → doy 312; 103 mod 7 = 5 → **Sunday** ✔
- 2026-11-15 → doy 319; 110 mod 7 = 5 → **Sunday** ✔
- 2026-11-22 → doy 326; 117 mod 7 = 5 → **Sunday** ✔
- 2026-11-29 → doy 333; 124 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-08, 11-15, 11-22, 11-29** ✔ (matching the contract, verified independently). 2026-11-01 is a Sunday but is **before** forecast_date, so it drops out of the horizon set; it was last round's +1 and is scored in §3 (it is **not yet in the series** — the file ends 10-31).

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-31** (Sat) | **10467** | **5103** | `DRC_numerical_data_daily.csv` last row; corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-10-31 (SitRep N°170), `values` = cases 10467, deaths 5103, recovered 2824, isolation 980 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both. The curated GitHub series stops at 10-29 (10351 / 5026); the anchor rests on parser output for 10-30 (cases only) and 10-31 (§1.1 notes 1–2).

**`days_from_anchor`** (doy subtraction from 304): 312 − 304 = **8**; 319 − 304 = **15**; 326 − 304 = **22**; 333 − 304 = **29**.

So the **+1 bridging interval is 8 days** (2026-11-01 … 2026-11-08 inclusive) and +2/+3/+4 are clean 7-day Mon–Sun weeks (11-09…11-15, 11-16…11-22, 11-23…11-29). Note the composition: the +1 window is **Sun, Mon, Tue, Wed, Thu, Fri, Sat, Sun — two Sundays and one of everything else**, while +2/+3/+4 are day-of-week balanced. §4.1 shows this matters by ~4%.

---

## 3. Scoring the 2026-10-27 forecast — cases ≈58th–64th percentile, deaths ≈52nd–56th (the best-calibrated round yet)

The prior +1 horizon was **2026-11-01**, over the 8-day window 10-25 … 11-01. **The series ends 10-31, so that window is 7/8 observed**, and the one missing day is a Sunday — the highest-reporting day. I score it two ways and report both.

- **Observed cases, 10-25 … 10-31 (7 days):** 10467 − 9964 = **503** (71.86/day). **Observed deaths:** 5103 − 4841 = **262** (37.43/day).
- **(a) Pro-rated to 8 days** (× 8/7): cases 503 × 1.142857 = **574.9**, deaths 262 × 1.142857 = **299.4**. *(This under-states, because the missing day is a Sunday.)*
- **(b) Sunday-completed** (recent Sunday increments — cases +88 on 10-11, +97 on 10-18, +96 on 10-25 → ≈ 94; deaths +45, +41, +46 → ≈ 44): cases **≈ 597**, deaths **≈ 306**.

| Prior +1 target (2026-11-01) | lo90 | lo50 | median | hi50 | hi90 | est. observed | percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new (8 d) | 423 | 488 | **552** | 634 | 745 | 575 (a) / 597 (b) | ≈ **58th** / ≈ **64th** |
| DRC deaths new (8 d) | 220 | 257 | **295** | 344 | 410 | 299 (a) / 306 (b) | ≈ **52nd** / ≈ **56th** |

Percentile arithmetic (prior-round quantile ladder: hi10 = 55th, hi20 = 60th, hi30 = 65th …).
Cases (a): 574.9 lies between hi10 567 (55th) and hi20 583 (60th); (574.9 − 567)/(583 − 567) = 7.9/16 = 0.494 → 55 + 0.494 × 5 = **57.5th**.
Cases (b): 597 lies between hi20 583 (60th) and hi30 599 (65th); (597 − 583)/16 = 0.875 → 60 + 4.4 = **64.4th**.
Deaths (a): 299.4 lies between median 295 (50th) and hi10 304 (55th); (299.4 − 295)/9 = 0.489 → **52.4th**.
Deaths (b): 306 lies between hi10 304 (55th) and hi20 313 (60th); (306 − 304)/9 = 0.222 → **56.1st**.
Both metrics stayed inside the 90% band — **thirteen rounds running**, and both inside the central 50% band for the first time in several rounds.

**Diagnosis.**

1. **The death level call was essentially exact.** λ_D was set at 37.5/day; realised 262/7 = **37.43/day**; log error ln(37.43/37.5) = ln(0.998133) = **−0.0019**, against +0.219 the round before. Taking ~70% of the observed step as real and allowing 30% reversion was the right call: the week went 280 → 262, i.e. the step retraced by about a third. The published same-window death:case ratio (0.534) was realised at 262/503 = **0.521** — close.
2. **The case level call was ~4% low.** λ₀ was 69.0/day; realised 71.86/day; log error ln(71.86/69.0) = ln(1.041449) = **+0.0406** (previous three rounds: +0.062, +0.099, +0.0025). The case ratio path (flat) was right — the realised week-on-week ratio was 503/509 = 0.988 — but the *level* was set from a four-window blend whose long windows (21-day 67.62, 28-day 67.75) dragged it below the then-current rate. The plateau has in fact been sitting a little higher than the blend said for two rounds now.
3. **The +1 window length was handled only crudely.** Last round I scaled everything by 8/7. In fact the 8-day window 10-25 … 11-01 carried **two** Sundays, and Sundays run ~1.32 × the daily mean (§4.1). Had I weighted the window at 8.32 day-equivalents instead of 8, the published +1 case median would have been 552 × 8.321/8 = 574 instead of 552 — i.e. essentially the (a) estimate and much closer to (b). **This is the single largest systematic improvement available and is adopted this round.**
4. **Width.** Case percentile history over twelve scored rounds: ~87th, ~20th, ~12th, ~84th, ~61st, ~6th, ~11th, ~82nd, ~65th, ~68th, ~55th, **~61st**. Mean = 612/12 = **51.0** — unbiased. Six of twelve outside the central 50% band (expected 6 — exactly nominal, so the *body* is well calibrated). **Zero of thirteen outside the 90% band** (expected ~1.3; P = 0.9¹³ = 0.254 under nominal) — weak evidence the tails are a touch wide. Hence a *modest* 5% trim this round, not a large one, and no change to the shoulder factor φ (which governs the body).

**What I changed as a result.**

1. **New: day-of-week weighting of the `+1` bridging window** (§4.1, §5.4). The 8-day window 11-01 … 11-08 is costed at **8.321 day-equivalents for cases** and **8.20 for deaths**, not 8. Corroborated by the two observed 8-day two-Sunday windows (cases 574 and 605; deaths 266 and 326).
2. **λ₀ 69.0 → 71.5 cases/day** (+3.6%), following the realised 71.86/day and the 14-day reading 72.29/day.
3. **λ_D 37.5 → 37.4 deaths/day** — essentially unchanged. The call verified; the retracement from 280 to 262 and the 14-day reading of 38.71/day roughly cancel.
4. **Death:case ratio path 0.535 → 0.544 (rising steeply) replaced by 0.520 → 0.526 (rising gently)**, tracking the retracement from 0.550 to 0.521 (§6.3).
5. **Lagged death:case ratio 0.520 → 0.515.**
6. **Case base σ trimmed a uniform 5%** (0.172/0.186/0.202/0.222 → **0.163/0.177/0.192/0.211**), on thirteen consecutive 90% hits and a much tighter 6-week regression (s = 0.0611 vs 0.0863) — but only 5%, because the *body* calibration is exactly nominal and because of §1.1 notes 1–2.
7. **Death σ scaling 1.10 × cases → 1.08 × cases**, because the "is the step real?" binary has now been largely resolved by one more week of data (it was ~2/3 real), while the death weekly innovation sd remains above the case one (0.1437 vs 0.1302, ratio 1.104).
8. **Retained judgements.** Ratio path **1.00 / 1.00 / 0.995 / 0.99** for both metrics; Sun–Sat alignment; the 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics are gap-immune cumulative differences; the φ shoulder factor, the right-skew ratio σ_R/σ_L = 1.12 and the between-horizon shrink (ρ ≈ 0.85) are unchanged; **no turning point is imposed.**

---

## 4. The data window used

**Daily flow, 10-24 → 10-31** (curated GitHub through 10-29, parser for 10-30/10-31):

| date | wkday | cases | Δ | deaths | Δ | isolation |
|---|---|---|---|---|---|---|
| 10-24 | Sat | 9964 | — | 4841 | — | 1008 |
| 10-25 | Sun | 10060 | +96 | 4887 | +46 | — |
| 10-26 | Mon | 10141 | +81 | 4928 | +41 | 999 |
| 10-27 | Tue | 10193 | +52 | 4960 | +32 | 936 |
| 10-28 | Wed | 10274 | +81 | 4992 | +32 | 1052 |
| 10-29 | Thu | 10351 | +77 | 5026 | +34 | 1101 |
| 10-30 | Fri | 10414 | +63 | *(blank — §1.1 note 2)* | — | 1002 |
| **10-31** | **Sat** | **10467** | **+53** | **5103** | *(+77 over 10-30+10-31)* | 980 |

Increment check: cases 96+81+52+81+77+63+53 = **503** = 10467 − 9964 ✔; deaths 46+41+32+32+34 = 185, +77 = **262** = 5103 − 4841 ✔.

**Complete Sun–Sat weekly totals** (exact cumulative differences at Saturday endpoints; Saturday values 08-08 4294/1960, 08-15 4945/2325, 08-22 5514/2642, 08-29 6041/2911, 09-05 6604/3175, 09-12 7200/3475, 09-19 7672/3699, 09-26 8067/3901, 10-03 8544/4114, 10-10 8978/4336, 10-17 9455/4561, 10-24 9964/4841, **10-31 10467/5103**):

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
| **10-25 → 10-31** | **503** | **0.988** | **262** | **0.936** | **0.521** |

Over eleven week-steps the net case move is 651 → 503: ln(503/651) = ln(0.772657) = −0.257920; /11 = −0.0234473 → e^ = **0.9768/week**. For deaths, 365 → 262: ln(0.717808) = −0.331553; /11 = −0.0301409 → e^ = **0.9703/week**. (The 10-step readings from week 2: cases (503/569)^(1/10) = e^(−0.0123289) = **0.9878**; deaths (262/317)^(1/10) = e^(−0.0190558) = **0.9811**.)

### 4.1 Day-of-week structure — the methodological change this round

The last three weeks (2026-10-11 Sun … 2026-10-31 Sat) are **21 consecutive days with no gaps**, which lets me decompose the reporting week exactly.

**Cases**, daily increments by weekday over those three weeks:

| weekday | week 1 | week 2 | week 3 | total | mean | factor vs 70.90/day |
|---|---|---|---|---|---|---|
| Sun | 88 | 97 | 96 | 281 | 93.67 | **1.321** |
| Mon | 78 | 85 | 81 | 244 | 81.33 | 1.147 |
| Tue | 68 | 67 | 52 | 187 | 62.33 | 0.879 |
| Wed | 65 | 61 | 81 | 207 | 69.00 | 0.973 |
| Thu | 71 | 51 | 77 | 199 | 66.33 | 0.936 |
| Fri | 67 | 60 | 63 | 190 | 63.33 | 0.893 |
| Sat | 40 | 88 | 53 | 181 | 60.33 | 0.851 |

Totals check: 281+244+187+207+199+190+181 = **1489** = 10467 − 8978 ✔; 1489/21 = **70.90/day**.

**The Sunday effect is the one robust feature.** Sunday was the single highest day in each of the three weeks, and the Sunday-to-week-mean ratio is remarkably stable: 88/(477/7) = 1.292, 97/(509/7) = 1.334, 96/(503/7) = 1.336. Saturday is lowest on average but unstable (40, 88, 53), so I use **only** the Sunday factor and treat the other six days as interchangeable.

**Consequence for the `+1` window.** 2026-11-01 … 2026-11-08 contains **two Sundays** and one each of Mon–Sat. Its expected size is therefore not 8 × λ₀ but

> (sum of the seven weekday factors = 7) + (one extra Sunday = 1.321) = **8.321 day-equivalents**,

i.e. **4.0% more than the naive 8/7 scaling** every previous round used. Two direct observations corroborate this: the observed 8-day two-Sunday windows are V(10-18) − V(10-10) = 9552 − 8978 = **574** and V(10-25) − V(10-17) = 10060 − 9455 = **605** (mean 589.5), against naive-8/7 expectations from their contemporaneous weekly levels of ≈ 560 and ≈ 578.

**Deaths**, same decomposition over 10-11 … 10-31 (total 5103 − 4336 = **767**, 36.52/day):

| weekday | week 1 | week 2 | week 3 | total | mean | factor |
|---|---|---|---|---|---|---|
| Sun | 45 | 41 | 46 | 132 | 44.00 | **1.205** |
| Mon | 29 | 44 | 41 | 114 | 38.00 | 1.040 |
| Tue | 31 | 41 | 32 | 104 | 34.67 | 0.949 |
| Wed | 37 | 40 | 32 | 109 | 36.33 | 0.995 |
| Thu | 32 | 30 | 34 | 96 | 32.00 | 0.876 |
| Fri + Sat | 26+25 | 46+38 | 77 (joint) | 212 | 35.33/day | 0.967 |

Check: 132+114+104+109+96+212 = **767** ✔. (Fri and Sat cannot be separated in week 3 because of the dropped 10-30 value; they are kept as a pair, which is all that is needed.) The Sunday factor is weaker and noisier for deaths (per-week ratios 1.400, 1.025, 1.229) so I damp it: **8.20 day-equivalents** for the `+1` death window, not 8.205+. Corroboration: observed 8-day two-Sunday death windows 4602 − 4336 = **266** and 4887 − 4561 = **326**.

**Why this is not double-counting the trend.** The weekly totals used for λ₀ and λ_D are all whole Sun–Sat weeks, so they are day-of-week balanced by construction; the factor is applied *only* to the one window that is not a whole number of weeks.

**Trailing-7-day totals**, V(d) − V(d−7), computed only where both endpoints exist:

| ending | 10-24 | 10-25 | 10-26 | 10-27 | 10-28 | 10-29 | 10-31 |
|---|---|---|---|---|---|---|---|
| cases | 509 | 508 | 504 | 489 | 509 | 535 | **503** |
| deaths | 280 | 285 | 282 | 273 | 265 | 269 | **262** |

(e.g. 10-29: 10351 − 9816 = 535 and 5026 − 4757 = 269; 10-31: 10467 − 9964 = 503 and 5103 − 4841 = 262.) **The case trace has no trend and stays in 489–535; the death trace drifts down from 285 to 262.** That is the central fact of this round: cases plateaued, deaths easing off the late-October spike.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-10-31)

Endpoint-exact windows, all ending at the anchor (V(10-31) − V(10-31 − k)); every start date below exists in the file. Whole-week windows (k = 7, 14, 21, 28) are day-of-week balanced; the others are not and are shown only for context.

| k (days) | window | new cases | per day | DOW-balanced? |
|---|---|---|---|---|
| **28** | 10-04 → 10-31 | 10467 − 8544 = 1923 | **68.68** | yes |
| **21** | 10-11 → 10-31 | 10467 − 8978 = 1489 | **70.90** | yes |
| **14** | 10-18 → 10-31 | 10467 − 9455 = 1012 | **72.29** | yes |
| **7** | 10-25 → 10-31 | 10467 − 9964 = 503 | **71.86** | yes |
| 10 | 10-22 → 10-31 | 10467 − 9765 = 702 | 70.20 | no (2 Sun) |
| 8 | 10-24 → 10-31 | 10467 − 9876 = 591 | 73.88 | no (1 Sun, 2 Sat) |
| 6 | 10-26 → 10-31 | 10467 − 10060 = 407 | 67.83 | no (**no Sunday**) |
| 5 | 10-27 → 10-31 | 10467 − 10141 = 326 | 65.20 | no (no Sunday) |
| 3 | 10-29 → 10-31 | 10467 − 10274 = 193 | 64.33 | no (Thu/Fri/Sat only) |

**The apparent fade in the last few days (+63, +53) is day-of-week structure, not a decline**: the k = 3, 5, 6 windows all exclude Sunday and consist of the structurally lowest days. Reading them as a turn would be the classic error here.

**λ₀ = 71.5 cases/day = 500.5/week at 2026-10-31.** Construction, weighting the four DOW-balanced windows for recency:

0.35 × 71.86 (7-day) + 0.30 × 72.29 (14-day) + 0.20 × 70.90 (21-day) + 0.15 × 68.68 (28-day)
= 25.1510 + 21.6870 + 14.1800 + 10.3020 = **71.320**

rounded **up** to **71.5**, continuing the correction of the chronic downward shading (realised case log errors +0.062, +0.099, +0.0025, **+0.041**: three of the last four were under-calls). Corroboration: the unweighted mean of the four windows is 283.73/4 = 70.93/day; the last three weekly totals average 1489/21 = 70.90/day; the last two average 1012/14 = 72.29/day. λ₀ = 71.5 sits between the 3-week and 2-week means, as intended.

### 5.2 Growth: six structural estimates, plus the long trend

All on the Sun–Sat weekly totals.

- **6-week log-linear regression** on (395, 477, 434, 477, 509, 503), t = 0…5. ln = 5.978886, 6.167516, 6.073045, 6.167516, 6.232448, 6.220590; Σ = 36.840001, mean = **6.140000**; Σ(t−2.5)² = 17.5. Deviations −0.161114, +0.027516, −0.066955, +0.027516, +0.092448, +0.080590 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.402785 − 0.041274 + 0.033478 + 0.013758 + 0.138672 + 0.201475 = **+0.748894**; slope = 0.748894/17.5 = **+0.0427939** → **1.0437**/week.
- **5-week regression** (477, 434, 477, 509, 503): mean 6.172223; Σ(t−2)² = 10; Σ(t−2)·dev = 0.009414 + 0.099178 + 0 + 0.060225 + 0.096734 = 0.265551; slope +0.0265551 → **1.0269**/week.
- **4-week regression** (434, 477, 509, 503): mean 6.173400; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = 0.150533 + 0.002942 + 0.029524 + 0.070785 = 0.253784; slope +0.0507568 → **1.0521**/week.
- **3-week regression** (477, 509, 503): mean 6.206851; Σ(t−1)·dev = 0.039335 + 0.013739 = 0.053074; /2 → slope +0.026537 → **1.0269**/week.
- **Fortnight blocks.** 10-04 → 10-17 (14 d): 9455 − 8544 = 911 → 65.07/day. 10-18 → 10-31 (14 d): 1012 → 72.29/day. Ratio 1012/911 = 1.110867; ln = 0.105141; /2 = 0.052571 → **1.0540**/week.
- **Three-week blocks.** 09-20 → 10-10 (21 d): 8978 − 7672 = 1306. 10-11 → 10-31 (21 d): 1489. Ratio 1.140123; ln = 0.131136; /3 = 0.043712 → **1.0447**/week.
- **Four-week blocks.** 09-06 → 10-03 (28 d): 8544 − 6604 = 1940. 10-04 → 10-31 (28 d): 1923. Ratio 0.991237; ln = −0.008801; /4 = −0.002200 → **0.9978**/week.
- **Long endpoint trends.** 11-step **0.9768**/week; 10-step **0.9878**/week.

**Regression residual sd.** Fitted = 6.140000 + 0.0427939(t − 2.5); residuals −0.054129, +0.091707, −0.045558, +0.006119, +0.028257, −0.026395 (Σ ≈ 0 ✔); Σr² = 0.00292995 + 0.00841017 + 0.00207553 + 0.00003744 + 0.00079846 + 0.00069670 = **0.01494825**; /4 = 0.00373706 → **s = 0.0611/week** (0.0863 last round — the fit keeps tightening as the plateau persists). Slope SE = 0.0611/√17.5 = 0.0611/4.18330 = **0.014606**; t₄ = 2.776 → ±0.040547 → slope CI [+0.002247, +0.083341] → **weekly-ratio 95% CI [1.0022, 1.0869]**, which now *marginally excludes* 1.0 — but only because t = 0 is the 395 dip week (see the synthesis below).

**Noise structure.** The eleven week-to-week log changes are −0.134629, −0.076680, +0.066078, +0.056961, −0.233262, −0.178093, +0.188631, −0.094473, +0.094473, +0.064932, −0.011858. Mean = −0.257920/11 = **−0.0234473** (= the 11-step trend 0.9768 ✔). Deviations give Σd² = **0.169484**; /10 → **innovation sd = 0.1302 per week** (0.1372 last round). Lag-1 autocovariance = −0.0020861 (Σ over 10 pairs = −0.020861); variance 0.0169484 → **r₁ = −0.123** (was −0.144). Mild mean reversion persists, so the newest week is shrunk toward a longer average rather than extrapolated, and multi-week uncertainty is allowed to grow slower than a random walk.

**Synthesis.** Six structurally distinct estimates: 6-week fit 1.0437, 4-week fit 1.0521, 3-week fit 1.0269, fortnight blocks 1.0540, 3-week blocks 1.0447, 4-week blocks 0.9978. Simple mean = 6.2192/6 = **1.0365**; log-sd of the six = **0.0207**. Long trends **0.9768** (11-step) / **0.9878** (10-step). Momentum 503/509 = **0.9882**.

**Central call: 1.00 / 1.00 / 0.995 / 0.99 per week** (geometric mean (0.98505)^(1/4) = **0.9963**/week). Three judgement calls, each named:

1. **The central ratio is the midpoint of the structural mean and the long trend, which lands essentially on 1.00.** Geometric midpoint with the 11-step trend: √(1.0365 × 0.9768) = √1.012454 = **1.0062**; with the 10-step trend: √(1.0365 × 0.9878) = √1.023856 = **1.0119**; with momentum: √(1.0365 × 0.9882) = √1.024270 = **1.0121**. Against that, the six-week weekly totals 395, 477, 434, 477, 509, 503 and the trailing-7 trace 489–535 are a plateau. **Why not take the structural mean's +3.6%/week at face value?** Because every one of the block/regression estimates compares a window containing the late-September dip (395, 434) with one that does not; the dip is an identified outlier (it broke a run of 472–596) and re-expressing it as "growth" would be an artefact. The honest centre is 1.00.
2. **The tiny easing at +3/+4 is damping, not a turning point.** With r₁ = −0.123 the most recent level is expected to partially revert, one structural estimate (4-week blocks 0.9978) and both long readings (0.9768/0.9878) sit below 1, and momentum is 0.988. Easing to 0.995 then 0.99 moves the path ~1.5% below flat by +4 — inside the noise, and strictly smaller than the move the long trend alone would imply. **No turning point, floor, end date or re-acceleration is imposed.**
3. **Momentum is not extrapolated in either direction.** 0.988 is one draw from a series with innovation sd 0.130; extrapolating it would be the 09-15 → 09-29 whipsaw again.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak (§1). I therefore cannot attribute the case plateau — or the death spike and its partial retracement — to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the level, the ratio path and the death:case ratio, and attributes it to nothing.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — a high plateau, no longer rising.** Weekly means (Sun–Sat): 10-11 … 10-17 = (895 + 899 + 903 + 924 + 916 + 916 + 925)/7 = 6378/7 = **911.1**; 10-18 … 10-24 = (937 + 1029 + 1041 + 1091 + 1130 + 1018 + 1008)/7 = 7254/7 = **1036.3**; 10-25 … 10-31 = (999 + 936 + 1052 + 1101 + 1002 + 980)/6 = 6070/6 = **1011.7** (10-25 is blank in the file; the mean is over the six available days). Occupancy is 2.4% below the prior week but still at the highest sustained level of the outbreak. Suspects enter isolation before being confirmed, discharged or dying, so this argues against a sharp decline in either metric over the next 1–2 weeks and equally against renewed acceleration — i.e. it supports a flat ratio path.

**`national_cumulative_recovered_cases`:** Sun–Sat weekly 10-11 → 10-17 = 2530 − 2356 = **174**; 10-18 → 10-24 = 2670 − 2530 = **140**; 10-25 → 10-31 = 2824 − 2670 = **154**. Recoveries lag confirmation by ~2–3 weeks, so this reflects early/mid-October incidence, not the forecast window. The only forecast quantity derived from it is the resolved-outcome ratio in §6.3.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **88 days stale**. An unresolved investigation pool of that size against 10467 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, latest 2026-10-05 — unchanged for four rounds. The anchor's final two days come from the parser, which produced a demonstrably wrong death value on 10-30 (§1.1 note 2) and nonsense values on six days in early October. Both are width arguments, not level arguments (§7.2).

### 5.4 Central path for cases

λ₀ = **71.5 cases/day** at 10-31; window ratios 1.00 (+1), 1.00 (+2), 0.995 (+3), 0.990 (+4) applied cumulatively to the mean daily rate of each window; the +1 window is costed at **8.321 day-equivalents** (§4.1) and +2…+4 at 7 each. Because the first two window ratios are 1.00, the +1 and +2 daily rates are both λ₀ exactly:

- **+1 (8 days, 11-01 … 11-08, two Sundays):** 71.5 × 8.321 = 594.95 → **595**
- **+2 (7 days, 11-09 … 11-15):** 71.5 × 1.000 × 7 = 500.5 → **501**
- **+3 (7 days, 11-16 … 11-22):** 71.5 × 0.995 = 71.1425/day × 7 = 497.998 → **498**
- **+4 (7 days, 11-23 … 11-29):** 71.1425 × 0.990 = 70.4311/day × 7 = 493.02 → **493**

**Case medians (new): 595 / 501 / 498 / 493.** Total over the 29 days = 2087 (mean 71.97/day, above λ₀ = 71.5 only because the +1 window is Sunday-heavy — in weekly-equivalent terms the path is 500.4 / 501 / 498 / 493, i.e. gently declining ✔).
**Case medians (cumulative):** 10467 + 595 = **11062** → **11563** → **12061** → **12554**.

Cross-checks. The +1 median of 595 over 8 days sits between the two observed 8-day two-Sunday windows (574 on 10-18, 605 on 10-25) — the honest statement of a plateau. Its weekly equivalent is 595 × 7/8.321 = **500.4**, essentially identical to +2 ✔ and 0.5% below the last observed week (503).

**Scenario bracket over the 29-day horizon:**

| scenario | new cases | cumulative at 11-29 |
|---|---|---|
| re-acceleration at the fortnight ratio 1.0540/week | ≈ 2258 | ≈ 12725 |
| growth at the 6-week fit 1.0437/week from λ₀ | ≈ 2225 | ≈ 12692 |
| flat at λ₀ = 71.5/day (DOW-weighted) | 2096 | 12563 |
| **this forecast (1.00/1.00/0.995/0.99)** | **2087** | **12554** |
| decline at the 10-step trend 0.9878/week | ≈ 2053 | ≈ 12520 |
| decline at the 11-step trend 0.9768/week | ≈ 2026 | ≈ 12493 |
| last round's published path (flat at 69.0/day, naive 8/7) | ≈ 2026 | ≈ 12493 |

The median sits just below "flat at λ₀", as intended.

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone, on the Sun–Sat grid. **Each baseline's +1 value is multiplied by the naive 8/7 = 1.142857**, which is precisely the convention my forecast improves on.

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 11-29 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (503) | 575 | 503 | 503 | 503 | 2084 | 12551 |
| **B2** last week-on-week ratio (0.9882) continued from 503 | 568 | 491 | 485 | 480 | 2024 | 12491 |
| **B3** 6-week log-linear fit continued (fitted 516.5 at t = 5, × 1.0437/wk) | 616 | 563 | 587 | 613 | 2379 | 12846 |
| **B4** 4-week mean held constant (1923/4 = 480.75) | 549 | 481 | 481 | 481 | 1992 | 12459 |
| **this forecast** | **595** | **501** | **498** | **493** | **2087** | **12554** |

B3 arithmetic: fitted at t = 5 is e^(6.140000 + 0.0427939 × 2.5) = e^6.246985 = 516.45; one week on, 516.45 × 1.04372 = 539.03, × 8/7 = 616.0; then × 1.04372 successively → 562.6, 587.2, 612.9.

Why the published path should beat all four:

- **B1 is the strongest baseline on a plateau, and my 29-day total (2087) is deliberately close to its 2084** — it would be dishonest to manufacture a difference where the data say "flat". The edge is in the *allocation and the width*, not the total: (i) B1's +1 of 575 ignores the extra Sunday, and the two observed 8-day two-Sunday windows (574, 605) say the right answer is ~4% higher — exactly the error that cost me ~7 percentile points last round; (ii) B1's level is a single week (sd ≈ 0.130 in logs) whereas λ₀ is a four-window recency-weighted blend, roughly halving the level variance; (iii) B1 holds the level flat for 29 days whereas both long trends and r₁ < 0 argue for a slight fade late.
- **B2** compounds a one-week ratio of 0.9882 whose standard error is ~0.13 in logs; with r₁ = −0.123 the newest innovation is more likely to revert than to persist. It is also internally inconsistent: it applies the ratio to the +1 window while using the naive 8/7.
- **B3** continues a +4.4%/week slope that exists only because t = 0 is the 395 dip week; three of the six structural estimates and both long readings contradict it. Compounded over four weeks it adds ~290 cases relative to flat on an artefact. Its 95% slope CI only just excludes zero and would include it if the dip week were dropped.
- **B4** averages in the 434 week and ignores that the last two weeks ran 506/week; its 481/week is 4% below the two-week reading.
- The published forecast is additionally **probabilistic**: all four baselines are points. The interval construction (§7) has contained the outturn in the 90% band thirteen rounds running, and the case median has averaged the 51.0th percentile over twelve scored rounds.

The same four baselines for deaths are in §6.4.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

### 6.1 Level at the anchor — the step has partly unwound

Windows ending 10-31 (whole-week windows are DOW-balanced; the short ones are not):

| k | window | new deaths | per day | DOW-balanced? |
|---|---|---|---|---|
| **28** | 10-04 → 10-31 | 5103 − 4114 = 989 | **35.32** | yes |
| **21** | 10-11 → 10-31 | 5103 − 4336 = 767 | **36.52** | yes |
| **14** | 10-18 → 10-31 | 5103 − 4561 = 542 | **38.71** | yes |
| **7** | 10-25 → 10-31 | 5103 − 4841 = 262 | **37.43** | yes |
| 8 | 10-24 → 10-31 | 5103 − 4803 = 300 | 37.50 | no |
| 6 | 10-26 → 10-31 | 5103 − 4887 = 216 | 36.00 | no (no Sunday) |
| 3 | 10-29 → 10-31 | 5103 − 4992 = 111 | 37.00 | no |
| 2 | 10-30 → 10-31 | 5103 − 5026 = 77 | 38.50 | no (2-day block, §1.1 note 2) |

The picture is no longer monotone in recency: the 14-day reading (38.71) is the peak and the 7-day reading has fallen back to 37.43. That is the 280 → 262 retracement. The level is clearly higher than it was in early October (35.32 over 28 days) and clearly below the late-October spike.

**λ_D = 37.4 deaths/day = 261.8/week.** Construction, the same recency weights as cases:

0.35 × 37.43 + 0.30 × 38.71 + 0.20 × 36.52 + 0.15 × 35.32
= 13.1005 + 11.6130 + 7.3040 + 5.2980 = **37.3155 → 37.4** (rounded up a hair, consistent with the case treatment).

This is 0.3% below last round's λ_D = 37.5, which verified at −0.002 in logs. Internal check: λ_D/λ₀ = 37.4/71.5 = **0.5231**, between the 7-day same-window ratio (0.521) and the 14-day (0.536).

### 6.2 Death growth

- **6-week log-linear regression** on (202, 213, 222, 225, 280, 262): ln = 5.308267, 5.361292, 5.402677, 5.416100, 5.634790, 5.568344; Σ = 32.691470, mean **5.448578**. Deviations −0.140311, −0.087286, −0.045901, −0.032478, +0.186212, +0.119766 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.350778 + 0.130929 + 0.022951 − 0.016239 + 0.279318 + 0.299415 = **+1.067152**; slope = 1.067152/17.5 = **+0.0609801** → **1.0629**/week. Residuals +0.012139, +0.004184, −0.015411, −0.062968, +0.094742, −0.032684; Σr² = **0.01441163**; /4 → **s = 0.0600/week**; slope SE = 0.0600/4.18330 = 0.014343, t₄ = 2.776 → ±0.039816 → ratio CI **[1.0214, 1.1061]**.
- **4-week regression** (222, 225, 280, 262): mean 5.505478; Σ(t−1.5)·dev = 0.154202 + 0.044689 + 0.064656 + 0.094299 = 0.357846; /5 → slope +0.0715692 → **1.0742**/week.
- **3-week regression** (225, 280, 262): mean 5.539745; Σ(t−1)·dev = 0.123645 + 0.028599 = 0.152244; /2 → slope +0.076122 → **1.0791**/week.
- **Fortnight blocks.** 10-04 → 10-17: 4561 − 4114 = 447 → 31.93/day. 10-18 → 10-31: 542 → 38.71/day. Ratio 1.212528; ln = 0.192708; /2 → **1.1012**/week.
- **Three-week blocks.** 09-20 → 10-10: 4336 − 3699 = 637. 10-11 → 10-31: 767. Ratio 1.204082; ln = 0.185718; /3 → **1.0639**/week.
- **Four-week blocks.** 09-06 → 10-03: 4114 − 3175 = 939. 10-04 → 10-31: 989. Ratio 1.053248; ln = 0.051878; /4 → **1.0131**/week.
- **Long endpoint trends.** 11-step (262/365)^(1/11) = **0.9703**/week; 10-step (262/317)^(1/10) = **0.9811**/week.
- **Innovation sd.** The eleven weekly log changes are −0.140996, −0.164191, −0.018763, +0.127833, −0.292136, −0.103379, +0.053025, +0.041387, +0.013424, +0.218690, −0.066444; mean −0.0301409; Σd² = 0.206514, /10 → **sd = 0.1437/week** (vs 0.1302 for cases; ratio **1.104**).

Six-estimate structural mean = (1.0629 + 1.0742 + 1.0791 + 1.1012 + 1.0639 + 1.0131)/6 = 6.3944/6 = **1.0657**; log-sd of the six = **0.0278** (vs 0.0207 for cases).

**Ratio path used for deaths: the same 1.00 / 1.00 / 0.995 / 0.99 as cases.** Named as a judgement call. The structural mean (1.0657) is high for exactly the reason it was high for cases, amplified: every block comparison pits a pre-spike window against a post-spike one. The decisive counter-evidence is the newest observation itself — **momentum 262/280 = 0.936** — plus the long trends (0.970/0.981) and the fact that λ_D already sits at the elevated post-spike level. Geometric midpoints: √(1.0657 × 0.9703) = √1.034049 = **1.0169**; √(1.0657 × 0.9360) = √0.997495 = **0.9987**. The honest centre is 1.00, exactly as for cases. Compounding +6%/week on top of an already-elevated λ_D would produce a +4 week of ~320 deaths that only the artefact-driven regressions support. The death-specific growth evidence instead enters the **width** (§7.2, deaths σ = 1.08 × cases).

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 4561/9455 = 0.4824 (10-17) · 4841/9964 = 0.4859 (10-24) · **5103/10467 = 0.4876 (10-31)** — still inching up, by ~0.0017/week.

**Same-window death:case ratio (Sun–Sat weeks):** 0.561, 0.557, 0.510, 0.469, 0.503, 0.475, 0.511, 0.447, 0.512, 0.472, 0.550, **0.521**. Aggregates ending at the anchor: 7-day 262/503 = **0.521**; 14-day 542/1012 = **0.536**; 21-day 767/1489 = **0.515**; 28-day 989/1923 = **0.514**. The aggregate ratio is now **flat across horizons at ~0.515–0.536**, having been rising sharply last round (0.496 → 0.550) — the spike week has been absorbed.

Forward point estimate: the simple average of the 7-, 14-, 21- and 28-day aggregates is (0.521 + 0.536 + 0.515 + 0.514)/4 = 2.086/4 = **0.5215**; the λ_D/λ₀ check gives 37.4/71.5 = **0.5231**. I set the drifting ratio at **0.520 / 0.522 / 0.524 / 0.526**, rising very gently because (i) the cumulative CFR has risen every week since mid-October and (ii) during a plateau the contemporaneous death:case ratio converges toward the true CFR of confirmed cases, whereas during growth it is depressed by the case-to-death lag. Working band [0.45, 0.58].

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.487, 0.473, 0.501, 0.533, 0.376, 0.428, 0.539, 0.465, 0.518, 0.587, **0.515**. Mean of eleven = 5.422/11 = **0.4929**; last three 0.518, 0.587, 0.515 → mean 0.540. Use **0.515** and down-weight it: the lagged series remains far noisier (range 0.376–0.587) than the same-window series (0.447–0.561), which again says reported deaths in this series behave close to contemporaneously with confirmations.

**Resolved-outcome CFR (at the anchor):** 5103/(5103 + 2824) = 5103/7927 = **0.6437**. **Unresolved confirmed pool at 10-31 = 10467 − 5103 − 2824 = 2540 cases**, which at that eventual ratio alone owes **≈ 1635 further deaths** (2540 × 0.6437 = 1634.9). This is the capacity argument that makes the elevated death level physically available: weekly reported deaths are not bounded by weekly new cases, and there is a large reservoir of already-confirmed cases whose outcome is still pending.

### 6.4 Central path for deaths — three methods, then a blend

- *(A) Same-window ratio, drifting 0.520 → 0.526, applied to the case medians.* 595 × 0.520 = **309.4**; 501 × 0.522 = **261.5**; 498 × 0.524 = **260.9**; 493 × 0.526 = **259.3**. Total 1091.1.
- *(B) Direct death-series extrapolation* from λ_D = 37.4/day with the shared ratio path and the death DOW weight of 8.20 at +1. +1 = 37.4 × 8.20 = **306.7**; +2 = 37.4 × 7 = **261.8**; +3 = 37.4 × 0.995 × 7 = **260.5**; +4 = 37.4 × 0.995 × 0.99 × 7 = **257.9**. Total 1086.9.
- *(C) Lagged ratio 0.515 on the case path shifted back one week.* +1 ← cases over 10-25 … 11-01 = 503 observed + a Sunday ≈ 94 = **597** → 307.5; +2 ← the +1 weekly-equivalent 500 → 257.5; +3 ← the +1 week's case median 501 → 258.0; +4 ← 498 → 256.5. Total 1079.5.

The three bracket 1079–1091. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment here):

+1 = (309.4 + 306.7 + 0.5 × 307.5)/2.5 = (309.4 + 306.7 + 153.75)/2.5 = 769.85/2.5 = **307.9**
+2 = (261.5 + 261.8 + 0.5 × 257.5)/2.5 = (261.5 + 261.8 + 128.75)/2.5 = 652.05/2.5 = **260.8**
+3 = (260.9 + 260.5 + 0.5 × 258.0)/2.5 = (260.9 + 260.5 + 129.0)/2.5 = 650.40/2.5 = **260.2**
+4 = (259.3 + 257.9 + 0.5 × 256.5)/2.5 = (259.3 + 257.9 + 128.25)/2.5 = 645.45/2.5 = **258.2**

**Death medians (new): 308 / 261 / 260 / 258** (total **1087**). **Cumulative:** 5103 → **5411** → **5672** → **5932** → **6190**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 8 (8.20 d-equiv) | **308** | 37.6 | 5411 | 308/595 = 0.518 | 5411/11062 = 0.4892 |
| +2 | 7 | **261** | 37.3 | 5672 | 261/501 = 0.521 | 5672/11563 = 0.4905 |
| +3 | 7 | **260** | 37.1 | 5932 | 260/498 = 0.522 | 5932/12061 = 0.4918 |
| +4 | 7 | **258** | 36.9 | 6190 | 258/493 = 0.523 | 6190/12554 = 0.4931 |

Implied same-window ratios 0.518–0.523 sit between the 21/28-day aggregates (0.514–0.515) and the 14-day (0.536). Implied cumulative CFR drifts from 0.4876 at the anchor to 0.4931 (+0.0014/week, matching the observed +0.0017/week) and stays far below the 0.6437 resolved-outcome ratio.

**Floor sanity:** the +1 median needs 37.6 deaths/day, against 37.43 over the last complete week, 38.71 over 14 days, 36.52 over 21 and 35.32 over 28 — i.e. "hold the current level". **Capacity sanity:** the whole 29-day median death total (1087) is comfortably under the ~1635 owed by the unresolved pool alone (§6.3), so no path here requires newly reported cases to die.

**Death baselines**, with the +1 scaled by the naive × 8/7:

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 11-29 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (262) | 299 | 262 | 262 | 262 | 1085 | 6188 |
| **B2** last week-on-week ratio (0.9357) continued from 262 | 280 | 229 | 215 | 201 | 925 | 6028 |
| **B3** 6-week fit continued (fitted 270.7 at t = 5, × 1.0629/wk) | 329 | 306 | 325 | 345 | 1305 | 6408 |
| **B4** 4-week mean held constant (989/4 = 247.25) | 283 | 247 | 247 | 247 | 1024 | 6127 |
| **this forecast** | **308** | **261** | **260** | **258** | **1087** | **6190** |

**B3** continues a +6.3%/week slope that is an artefact of comparing pre- and post-spike windows, and reaches 345/week — above every death week this outbreak has produced except the 365 of mid-August. **B2** compounds a single retracement to 201/week, below every week since mid-July. **B4** averages in two pre-spike weeks (222, 225) and understates the current level by 6%. **B1** is again the strongest baseline and my total is close to it by design; the differences are the +1 Sunday weighting (+9 deaths), a level drawn from four windows rather than one, and the slight late fade.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (realised level log errors have run +0.062, +0.099, +0.003, +0.041 for cases) and how fast the trend actually runs (case structural estimates span 0.998–1.054; regression CI [1.002, 1.087] vs long trends 0.977–0.988) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the window-specific component is large (innovation sd 0.130 cases / 0.144 deaths) and, per §5.2, is *negatively* autocorrelated at lag 1 (r₁ = −0.123), which argues against ρ = 1.

The practical consequence, stated explicitly: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = **1.000**, √3.7/2 = **0.961769**, √8.1/3 = **0.948683**, √14.2/4 = **0.942072** for h = 1…4. Per-window one-sd spreads here are close to equal (cases 595 × 0.163 = 97.0, 501 × 0.177 = 88.7, 498 × 0.192 = 95.6, 493 × 0.211 = 104.0; deaths 54.2, 49.9, 53.8, 58.8), so those four factors are used directly.

Worked example (cases, lo90): per-window deviations from the median are −133, −121, −129, −138; running sums −133, −254, −383, −521; shrunk by 1.000/0.961769/0.948683/0.942072 → −133, −244, −363, −491; subtracted from the median cumulatives 11062, 11563, 12061, 12554 → **10929, 11319, 11698, 12063**. Every cumulative cell in the CSV is built this way (shrunk deviation rounded to the nearest integer, then applied).

Worked example (deaths, hi90): deviations +110, +103, +113, +126; running sums +110, +213, +326, +452; shrunk → +110, +205, +309, +426; added to 5411, 5672, 5932, 6190 → **5521, 5877, 6241, 6616**.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (introduced five rounds ago, retained unchanged — the body calibration is exactly nominal, so there is no case for touching it) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations:

- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0611, n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (t = 2.5) to each horizon's window end: 11-08 is 8/7 week past t = 5, so k = 5 + 1.143 − 2.5 = 3.643, then 4.643, 5.643, 6.643. √-factors √1.925033 = 1.387456, √2.398518 = 1.548715, √2.986290 = 1.728089, √3.688347 = 1.920507 → **0.0848, 0.0946, 0.1056, 0.1173**.
- *Variance decomposition.* Window-specific noise **0.135** (above the 11-point estimate 0.1302, for estimation error; reduced to 0.130 at +1 because that window averages 8 days rather than 7); λ₀ level uncertainty **0.070**, common to all horizons (realised case log errors +0.062, +0.099, +0.003, +0.041 → rms ≈ 0.065, rounded up); trend uncertainty **0.025/week** (between the slope SE 0.0146 and the 0.0207 log-sd of the six structural estimates) × weeks from anchor to window mid-point (0.643, 1.714, 2.714, 3.714) = 0.0161, 0.0429, 0.0679, 0.0929. Root-sum-square → √(0.016900 + 0.004900 + 0.000259) = **0.1485**; √(0.018225 + 0.004900 + 0.001840) = **0.1580**; **0.1665**; **0.1782**.

Midpoints 0.1167, 0.1263, 0.1361, 0.1478. I publish **cases base σ = 0.163 / 0.177 / 0.192 / 0.211** — a uniform 5% trim on last round (0.172/0.186/0.202/0.222) and ~40% above the two routes' midpoint. I did **not** cut to the midpoints, for four stated reasons: (i) s = 0.0611 is a six-point, four-df estimate that has moved 0.1405 → 0.1384 → 0.0863 → 0.0611 across four rounds, so its tightness is not yet credible; (ii) two of the anchor's days are parser output and the curated GitHub feed was not re-downloaded this run (§1.1 note 1); (iii) the parser produced a flatly impossible death value on 10-30 (§1.1 note 2), which is direct evidence that the input process can still fail; (iv) the death series demonstrated six weeks ago that this reporting process can move 24% in a week, and there is no reason the case series cannot. The trim is only 5% rather than the ~20% the statistics alone would allow because **six of twelve scored case outturns fell outside the central 50% band — exactly nominal — so the body is already right**; the only (weak) evidence for narrowing is in the tails (0 of 13 outside the 90% band, P = 0.254 under nominal).

**Base σ for deaths = 1.08 × cases: 0.176 / 0.191 / 0.207 / 0.228.** The multiplier falls from 1.10 because:

- the realised death level error last round was **−0.002 in logs** — the λ_D construction verified, so the level-uncertainty term that justified the 1.10 has shrunk;
- the "is the step real?" binary that dominated last round's death width has now been largely answered by one more week of data (about two-thirds of the step persisted);
- but deaths remain the noisier series: weekly innovation sd 0.1437 vs 0.1302 (ratio 1.104), and the six-estimate log-sd 0.0278 vs 0.0207 (ratio 1.34). Route 1 for deaths (s = 0.0600) gives 0.0833/0.0929/0.1037/0.1152 and route 2 (window noise 0.145/0.150, level uncertainty 0.085, trend 0.030/week) gives √(0.021025 + 0.007225 + 0.000372) = 0.1692, 0.1834, 0.1940, 0.2080; the published 0.176–0.228 sits at or just above route 2, which is the appropriate treatment of a series that has produced one +24% and one −6.4% week in succession.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12):

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.154035 | 0.172454 | 0.166320 | 0.186208 |
| +2 | 0.167265 | 0.187266 | 0.180495 | 0.202078 |
| +3 | 0.181440 | 0.203136 | 0.195615 | 0.219006 |
| +4 | 0.199395 | 0.223238 | 0.215460 | 0.241224 |

Why these, and why they grow:

1. **Trend direction is two-sided in substance** even though the 6-week case fit's CI ([1.0022, 1.0869]) formally excludes 1.0: that CI rests on a dip week at t = 0, and the long trends (0.977/0.988), momentum (0.988) and the 4-week blocks (0.998) all sit at or below 1.
2. **Both tails are genuinely open.** Upside: the 88-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five entries in `outdated_INSP_reports.csv`); isolation occupancy at an outbreak-high plateau; the structural block estimates all above 1. Downside: five of the last eleven weeks fell 0.79–0.94 on the prior week; the long trends are 0.977 (cases) / 0.970 (deaths); the anchor's last two days are unconfirmed parser output. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon.** Case `new` 90% widths run 328 → 302 → 327 → 357 in absolute counts; the +1 figure exceeds +2 only because its window is 8 days. **As a fraction of the median the sequence is strictly increasing: 0.551 → 0.603 → 0.657 → 0.724.** Death `new` 90% widths: 184 → 170 → 185 → 203; as fractions 0.597 → 0.651 → 0.712 → 0.787, likewise strictly increasing.

Worked example (+1 cases, median 595, σ_L = 0.154035, σ_R = 0.172454): lo90 = 595 × e^(−1.6449 × 0.154035) = 595 × e^(−0.253392) = 595 × 0.776164 = 461.8 → **462**; lo50 = 595 × e^(−0.762185 × 0.154035) = 595 × e^(−0.117404) = 595 × 0.889226 = 529.1 → **529**; hi50 = 595 × e^(+0.762185 × 0.172454) = 595 × e^(0.131444) = 595 × 1.140474 = 678.6 → **679**; hi90 = 595 × e^(1.6449 × 0.172454) = 595 × e^(0.283671) = 595 × 1.327996 = 790.2 → **790**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

Worked example (+1 deaths, median 308, σ_L = 0.166320, σ_R = 0.186208): lo90 = 308 × e^(−0.273583) = 308 × 0.760648 = 234.3 → **234**; median 308; hi90 = 308 × e^(0.306312) = 308 × 1.358406 = 418.4 → **418**.

### 7.3 Reading the bounds

- **+1 cases lo90 = 462** over 8 days = 57.8/day (weekly equivalent 389), 0.81 of λ₀ — below every weekly total since the 395 dip. The "the plateau breaks downward" corner.
- **+1 cases hi90 = 790** over 8 days = 98.8/day (weekly equivalent 664), +38% on λ₀ and above every week this outbreak has produced except the 651 of mid-August — the backlog-release / report-revision / genuine-re-acceleration corner.
- **+4 cases lo90 = 355/week = 50.7/day**, −29% on λ₀: a sustained ≈0.92/week decline for four straight weeks.
- **+4 cases hi90 = 712/week = 101.7/day**, +42% on λ₀, above the 651 peak week. Live, given the series rose 395 → 509 over five weeks this autumn.
- **+1 deaths lo90 = 234** over 8 days = 29.3/day — below every multi-day death rate since early August (lowest 35.3/day over 28 days) but above the lowest single days (+19 on 09-25, +21 on 10-10, +25 on 10-17). This is the "the remaining two-thirds of the step unwinds too" corner. A genuine floor, kept well above zero by the ~1635 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 384/week = 54.9/day**, +47% on λ_D — the "deaths resume the 6-week fit's 6.3%/week while cases stay flat" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 6616 / hi90 cases 13301 = 0.4974; median 6190/12554 = 0.4930; lo90 5917/12063 = 0.4905. All near the ~0.52 incremental ratio blended with the 0.4876 anchor CFR, and far below the 0.6437 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 6616 − 5103 = **1513**, against ~1635 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 328, 302, 327, 357 · 50%: 150, 137, 147, 161
- cases cumulative — 90%: 328, 606, 908, 1238 · 50%: 150, 276, 411, 561
- deaths new — 90%: 184, 170, 185, 203 · 50%: 84, 77, 83, 91
- deaths cumulative — 90%: 184, 341, 511, 699 · 50%: 84, 155, 232, 316

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms purely because the +1 window is 8 days; per day and as a fraction of the median they increase monotonically (§7.2 point 3).

Comparison with last round, like for like: +1 cases `new` 90% width moves 322 → 328 (both 8-day windows), but relative to a larger median it is 0.583 → 0.551 of the median, a 5.5% relative narrowing; +4 cases `new` 90% width moves 363 → 357 (both 7 d), a 1.7% narrowing in counts and 0.763 → 0.724 of the median. +1 deaths `new` 90% width moves 190 → 184, i.e. 0.644 → 0.597 of the median — the deliberate consequence of the σ-scaling step down from 1.10× to 1.08× plus the 5% case trim.

---

## 8. Key assumptions and limitations

1. **The central case path is a flat plateau easing very slightly late: weekly ratios 1.00 / 1.00 / 0.995 / 0.99** (geometric mean 0.9963). Evidence: Sun–Sat weekly case totals 651, 569, 527, 563, 596, 472, 395, 477, 434, 477, 509, **503**; long endpoint trends 0.9768 (11-step) / 0.9878 (10-step); a 6-week log-linear fit of 1.0437 with 95% CI [1.0022, 1.0869]; fortnight blocks 1.0540, 3-week blocks 1.0447, 4-week blocks 0.9978; six-estimate structural mean **1.0365**. The geometric midpoints of the structural mean with the long trends and with momentum land at 1.006–1.012, and the structural estimates are inflated by the late-September dip sitting on the far side of every block comparison, so the honest centre is 1.00.
2. **λ₀ = 71.5 cases/day and λ_D = 37.4 deaths/day at 2026-10-31.** λ₀ = 0.35 × 71.86 (7-day) + 0.30 × 72.29 (14-day) + 0.20 × 70.90 (21-day) + 0.15 × 68.68 (28-day) = 71.32, rounded **up** to 71.5. λ_D = 0.35 × 37.43 + 0.30 × 38.71 + 0.20 × 36.52 + 0.15 × 35.32 = 37.32 → 37.4. All four windows for each metric are whole Sun–Sat weeks and therefore day-of-week balanced.
3. **The `+1` bridging window is costed at 8.321 (cases) / 8.20 (deaths) day-equivalents, not 8.** 2026-11-01 … 2026-11-08 contains two Sundays; over the three complete gap-free weeks 10-11 … 10-31 Sunday was the highest-reporting day every week, at 1.29–1.34 × the weekly mean for cases (pooled 1.321) and 1.03–1.40 × for deaths (pooled 1.205, damped in use). Corroborated by the two observed 8-day two-Sunday windows: cases 574 and 605, deaths 266 and 326. **This is the largest methodological change this round and the one most likely to be wrong if the reporting calendar shifts** (e.g. a holiday week), which is why only the Sunday factor — the one stable feature — is used, and why the other six weekdays are treated as interchangeable.
4. **The late-October death step is now understood as ~2/3 persistent.** Weekly deaths went 225 → 280 → 262; the retracement is 18 of the 55-death step. λ_D is set at the post-retracement level rather than at either extreme. Nothing in the repository distinguishes a true rise in fatality from a cohort of earlier cases reaching outcome or a reporting reconciliation; the width at §7.2 covers all three.
5. **The prior round scored ≈58th–64th percentile on cases and ≈52nd–56th on deaths** (prior +1 target 2026-11-01, 7/8 days observed; observed 10-25 … 10-31 cases 503, deaths 262). Inside the 90% band for the thirteenth round running and inside the 50% band on both metrics. **What changed:** the +1 day-of-week weighting (new); λ₀ 69.0 → 71.5; λ_D 37.5 → 37.4; death:case ratio path 0.535–0.544 → 0.520–0.526; lagged ratio 0.520 → 0.515; case base σ trimmed 5%; death σ scaling 1.10× → 1.08× of cases. The ratio path, Sun–Sat alignment, φ, skew and ρ are unchanged.
6. **The anti-whipsaw rule is retained.** The weekly case log-innovations have lag-1 autocorrelation **r₁ = −0.123** (eleven observations), so a dip tends to be followed by a rebound and vice versa. I therefore do not extrapolate the newest week in either direction. This rests on eleven data points and could itself be noise; it is applied only to shrink the level estimate, to choose a damped ratio over momentum, and to justify the gentle late fade — not to impose any oscillation on the forecast path.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.520 → 0.526 on the case medians → 1091; (B) direct death-series extrapolation at λ_D = 37.4/day → 1087; (C) the 1-week-lagged ratio 0.515 on the case path shifted back one window → 1080. Weighted 1/1/0.5 → **308 / 261 / 260 / 258**.
8. **The same-window death:case ratio is ~0.52 and drifting very gently up; the forecast sits on it (0.518–0.523).** Observed over the last four Sun–Sat weeks: 0.512, 0.472, 0.550, **0.521**; aggregates 0.521 (7 d), 0.536 (14 d), 0.515 (21 d), 0.514 (28 d). Weekly deaths are not capped by weekly new cases: **2540 confirmed cases were unresolved at 10-31, owing ≈ 1635 further deaths** at the observed 0.6437 resolved-outcome ratio — well above the 1087 the whole 29-day median path requires.
9. **Data quality is comparable to last round and is priced into width, not level.** The curated GitHub CSVs reach 2026-10-29 (10351 / 5026) and carry `downloaded_this_run: false`; 10-30 (cases 10414 only) and 10-31 (10467 / 5103) come from the INSP SitRep parser via the metadata's `insp_gap_fallbacks` / `insp_fallback` entries (SitReps N°169, N°170). **The parser's 10-30 death value of 5372 is impossible (it exceeds 10-31's 5103) and is correctly blank in the combined CSV; I did not repair it.** The 10-07/10-08 rows remain blank; 10-03 has no row at all. **No value was interpolated across any gap**; every rate is a gap-immune difference of two observed cumulative endpoints.
10. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (1238 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1314) but far wider than a single window's.
11. **The +1 window is 8 days** (2026-11-01 … 2026-11-08) because the anchor is a Saturday; +2/+3/+4 are clean 7-day Mon–Sun weeks. `days_from_anchor` = 8 / 15 / 22 / 29. Every baseline comparison in §5.5 and §6.4 rescales its +1 value by the naive 8/7; my forecast uses the day-of-week weighting instead, and the difference between the two is stated explicitly.
12. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the six-week case plateau; (b) whether the partially-retraced death step was a true rise in fatality, a cohort reaching outcome, or a reporting reconciliation; (c) the true 10-30 death figure (left blank, not guessed); (d) anything about suspected cases or the investigation pool after 2026-08-04; (e) whether the day-of-week pattern will survive a holiday or staffing change inside the forecast window; (f) whether the unusually tight 6-week case regression (s = 0.0611) is a durable property or the plateau flattering the fit.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-11-01 … 2026-11-08) and clean **7-day** weeks at +2/+3/+4 (11-09…11-15, 11-16…11-22, 11-23…11-29); `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 304. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 10467 + (462, 485, 502, 516, 529, 542, 555, 568, 581, 595, 611, 627, 643, 660, 679, 698, 720, 749, 790) = (10929, 10952, 10969, 10983, 10996, 11009, 11022, 11035, 11048, 11062, 11078, 11094, 11110, 11127, 11146, 11165, 11187, 11216, 11257) ✔. Deaths: 5103 + (234, 247, 256, 264, 271, 279, 286, 293, 300, 308, 317, 326, 335, 345, 355, 366, 379, 395, 418) = (5337, 5350, 5359, 5367, 5374, 5382, 5389, 5396, 5403, 5411, 5420, 5429, 5438, 5448, 5458, 5469, 5482, 5498, 5521) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 10929 > 10467; the minimum death cumulative is 5337 > 5103. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 10929 → 11319 → 11698 → 12063; cases median 11062 → 11563 → 12061 → 12554; cases hi90 11257 → 11925 → 12606 → 13301; deaths lo90 5337 → 5536 → 5730 → 5917; deaths median 5411 → 5672 → 5932 → 6190; deaths hi90 5521 → 5877 → 6241 → 6616. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 10467 + 595 + 501 + 498 + 493 = **12554** ✔; deaths 5103 + 308 + 261 + 260 + 258 = **6190** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-08 / 11-15 / 11-22 / 11-29, all strictly after forecast_date 2026-11-03, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/README_bdbv2026_mobility_data.md`, or the prior forecast files `forecasts/numbers/2026-10-27.csv` / `reasoning/2026-10-27_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
