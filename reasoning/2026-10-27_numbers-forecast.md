# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-10-27 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-10-27T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-10-27.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-10-20.csv` + `reasoning/2026-10-20_numbers-forecast.md` — scored in §3, used as a prior, not copied.

**Headline: cases held the plateau almost exactly as forecast; deaths stepped up hard and that is the news of this round.** The file now runs to **2026-10-24**, a Saturday. Over the last seven days deaths ran **280** (40.0/day) against **225** (32.1/day) the week before — a 24% week-on-week jump spread across all seven days (41, 44, 41, 40, 30, 46, 38), not a one-day dump — while cases moved only from 477 to 509 and, once the Sat→Sun reporting shift is neutralised, are flat. **The correction this round: λ_D 32.0 → 37.5 deaths/day (+17%, taking ~70% of the observed step as real), λ₀ 68.5 → 69.0 cases/day (the case level call was near-exact), the weekly ratio path 0.99 constant → 1.00/1.00/0.995/0.99, the death:case ratio 0.472–0.475 → 0.534–0.540, and the death σ scaling flipped from 0.95 × cases to 1.10 × cases.** The `+1` window is **8 days** this round because the anchor is a Saturday and the first horizon is a Sunday.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, 2026-05-14 → **2026-10-24** (156 data rows); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor confirmation; curated-vs-fallback status; identification of the 10-07/10-08 mis-parses and of the 10-22/10-23/10-24 fallback rows |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). **Unchanged for a third round** — no new republication. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Read in full again. Contains **no case or death counts and no intervention data**. Every layer is static or ends before/early in the outbreak (OSRM static 2026-03; cross-border static; IDP ends 2025-12-22; Flowminder OD snapshot 2026-03/04; short-trip cohorts end 2026-06-08). Nothing here can inform the late-October trend, so no mobility figure enters the forecast |
| `forecasts/numbers/2026-10-20.csv`, `reasoning/2026-10-20_numbers-forecast.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### 1.1 Data-quality notes taken from the files themselves

1. **The anchor's last three days are parser output, and the curated feed was not re-downloaded.** The metadata shows the curated GitHub CSVs with `latest_date: 2026-10-21` (cases **9765**, deaths **4727**) and — new this round — `downloaded_this_run: false` **and** `used_local_cache: false` for every GitHub file. The three rows after 10-21 come from the INSP SitRep parser: `insp_gap_fallbacks` for 10-22 (SitRep N°161: 9816 / 4757) and 10-23 (N°162: 9876 / 4803), and `insp_fallback` for 10-24 (N°163: 9964 / 4841). Last round the curated series stopped two days short of the anchor; this round it stops **three** days short. All three fallback values are monotone, mutually consistent and give ordinary increments. This is a width argument (§7.2), not a level argument — but it is a slightly stronger one than last round, and it is why I did not trim the intervals as far as the noise statistics alone would allow.
2. **A minor provenance inconsistency in the 10-23 entry, noted and not acted on.** The `insp_gap_fallbacks` record for 2026-10-23 has `report_number: "162"` and a matching `post_url` (`sitrep-n162-…-23-10-2026`), but its `pdf_url` filename reads `SITREP_MVEBDB_163_23_10_2026.pdf` — the "163" that belongs to the 10-24 report. The *values* (9876 / 4803) sit cleanly between 10-22 (9816 / 4757) and 10-24 (9964 / 4841) and give normal increments (+60 / +46 then +88 / +38), so I retain the row as reported and flag the filename mismatch as a provenance nit only.
3. **The 10-07 and 10-08 parser rows remain garbage and remain correctly dropped.** The metadata still records `national_cumulative_confirmed_cases: "4"` and `..._deaths: "2"` for both dates — the wrong-grid-cell failure also logged for 10-01, 10-04, 10-05 and 10-06, where the curated values were retained. The combined CSV leaves cases and deaths **blank** on 10-07 and 10-08 while keeping `recovered` (2292, 2320) and `isolation` (980, 950). **No value is interpolated across these days**; every rate below is a gap-immune difference of two *observed* cumulative endpoints. The failure mode has now not recurred for 16 days.
4. **2026-10-03 still has no row at all.** It is never used as a rate endpoint. The 10-02 → 10-04 step remains a two-day block (cases +161, deaths +68).
5. **Every Saturday from 2026-08-08 to 2026-10-24 is present** (08-08, 08-15, 08-22, 08-29, 09-05, 09-12, 09-19, 09-26, 10-03, 10-10, 10-17, 10-24), so **Sun–Sat weeks are intact back to 2026-08-09** and every weekly total in §4 is an exact cumulative difference at two Saturday endpoints. The anchor is a Saturday, so this round I switch the weekly alignment from Mon–Sun (last round) back to **Sun–Sat** (§4).
6. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single observed day in the last 30 is **+97** (Sun 10-18) and the smallest **+40** (Sat 10-17); those two are discussed as a reporting shift in §4.1. The 08-05 row (cases "1", deaths "850") remains a mis-parsed grid and is excluded from every rate window.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification (independent, by day-of-year).** 2026 is not a leap year. Cumulative day-of-year at month start: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So Oct d → doy 273 + d; Nov d → doy 304 + d. The weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-24 → doy 297; 297 − 209 = 88; 88 mod 7 = 4 → Tue + 4 = **Saturday** (anchor).
- 2026-10-27 → doy 300; 91 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-11-01 → doy 305; 96 mod 7 = 5 → **Sunday** ✔
- 2026-11-08 → doy 312; 103 mod 7 = 5 → **Sunday** ✔
- 2026-11-15 → doy 319; 110 mod 7 = 5 → **Sunday** ✔
- 2026-11-22 → doy 326; 117 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-01, 11-08, 11-15, 11-22** ✔ (matching the contract, verified independently). 2026-10-25 is a Sunday but is **before** forecast_date, so it drops out of the horizon set; it was last round's +1 and is scored in §3 (it is **not yet in the series** — see §3).

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-24** (Sat) | **9964** | **4841** | `DRC_numerical_data_daily.csv` last row; corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-10-24 (SitRep N°163), `values` = cases 9964, deaths 4841, recovered 2670, isolation 1008 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both. The curated GitHub series stops at 10-21 (9765 / 4727); the anchor rests on parser output for 10-22, 10-23 and 10-24 (§1.1 note 1).

**`days_from_anchor`** (doy subtraction from 297): 305 − 297 = **8**; 312 − 297 = **15**; 319 − 297 = **22**; 326 − 297 = **29**.

So the **+1 bridging interval is 8 days** (2026-10-25 … 2026-11-01 inclusive) and +2/+3/+4 are clean 7-day Mon–Sun weeks (11-02…11-08, 11-09…11-15, 11-16…11-22). Any comparison between the +1 `new` figure and +2…+4 therefore needs a 7/8 rescaling; all baselines in §5.6 are rescaled accordingly.

---

## 3. Scoring the 2026-10-20 forecast — cases ≈51st–59th percentile (near-perfect), deaths ≈85th (too low)

The prior +1 horizon was **2026-10-25**, over the 7-day window 10-19 … 10-25. **The series ends 10-24, so that window is 6/7 observed.** I score it two ways and report both rather than pretend it is settled.

- **Observed cases, 10-19 … 10-24 (6 days):** 9964 − 9552 = **412** (68.67/day). **Observed deaths:** 4841 − 4602 = **239** (39.83/day).
- **(a) Pro-rated to 7 days** (× 7/6): cases **480.7**, deaths **278.8**.
- **(b) Sunday-completed** (recent Sundays: cases +88 on 10-11, +97 on 10-18 → ~90; deaths +45, +41 → ~42): cases **≈ 502**, deaths **≈ 281**.

| Prior +1 target (2026-10-25) | lo90 | lo50 | median | hi50 | hi90 | est. observed | percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new (7 d) | 356 | 417 | **477** | 555 | 662 | 481 (a) / 502 (b) | ≈ **51st** / ≈ **59th** |
| DRC deaths new (7 d) | 171 | 199 | **226** | 261 | 308 | 279 (a) / 281 (b) | ≈ **85th** / ≈ **86th** |

Percentile arithmetic. Cases (a): 480.7 lies between median 477 (50th) and hi10 492 (55th); (480.7 − 477)/(492 − 477) = 3.7/15 = 0.245 → 50 + 0.245 × 5 = **51.2nd**. Cases (b): 502 lies between hi10 492 (55th) and hi20 506 (60th); (502 − 492)/14 = 0.714 → **58.6th**. Deaths (a): 278.8 lies between hi70 278 (85th) and hi80 290 (90th); (278.8 − 278)/12 = 0.069 → **85.3rd**. Deaths (b): 281 → (281 − 278)/12 = 0.25 → **86.3rd**. Both metrics stayed inside the 90% band — **twelve rounds running**.

**Diagnosis.**

1. **The case level call was essentially exact.** λ₀ was set at 68.5 cases/day; the realised 6-day rate was 412/6 = **68.67/day**, a log error of ln(68.67/68.5) = ln(1.002482) = **+0.0025** — against +0.0988 the round before and +0.0616 before that. Removing the downward rounding of λ₀, which was last round's headline correction, worked. The case ratio path (0.99/week) is also vindicated so far: the prior forecast implied 68.14/day over the +1 window against 68.67 realised.
2. **The death level call was badly low, for the second round running and much worse.** λ_D was 32.0/day against a realised 239/6 = **39.83/day**: log error ln(39.83/32.0) = ln(1.244688) = **+0.2189** (prior round +0.0383, before that +0.038). This is not a rounding problem; the death process genuinely moved. The same-window death:case ratio I published (0.474) was realised at 239/412 = **0.580**.
3. **Width.** Case percentile history over eleven scored rounds: ~87th, ~20th, ~12th, ~84th, ~61st, ~6th, ~11th, ~82nd, ~65th, ~68th, **~55th**. Mean = 551/11 = **50.1** — unbiased. Six of eleven outside the central 50% band (expected 5.5 — nominal), and **none** of twelve outside the 90% band (expected ~1.2; P = 0.9¹² = 0.28 under nominal). Mild evidence the tails are a touch wide on cases, which supports a modest trim there; no evidence at all that the death tails are too wide — the death outturn used 85% of the distribution.

**What I changed as a result.**

1. **λ_D 32.0 → 37.5 deaths/day** (§6). This is **not** the observed 7-day rate (40.0) — it takes roughly 70% of the step as real and allows 30% mean reversion, because a 7-day step of this size could in part be a reporting reconciliation that later unwinds. It is above the regression-implied current level (36.7) and below the shift-neutral 8-day reading (38.1).
2. **λ₀ 68.5 → 69.0 cases/day** — a 0.7% nudge up, which is all the evidence supports given a 0.25% level error.
3. **Alignment switched back to Sun–Sat**, because the anchor is a Saturday and all twelve Saturday endpoints back to 08-08 are present (§1.1 note 5). The +1 window is consequently **8 days**, and I apply the Sat→Sun shift adjustment of §4.1 before reading any weekly ratio.
4. **Case ratio path 0.99 constant → 1.00 / 1.00 / 0.995 / 0.99** (geometric mean **0.9963**/week). The six-estimate structural mean has moved to **1.030** (1.022 after the shift adjustment) while the 10-week endpoint trend is **0.976**; the midpoint is ≈1.00, so the plateau is carried forward flat and allowed to ease slightly late in the window.
5. **Death:case ratio 0.475 → 0.472 (falling) replaced by 0.535 → 0.544 (rising)**, tracking the observed reversal (§6).
6. **Death σ scaling flipped again: deaths σ 0.95 × cases → 1.10 × cases.** Under Sun–Sat alignment the death weekly innovation sd (0.1510) is **above** the case one (0.1372), the death regression residual sd (0.0882) is above the case one (0.0863), and the persistence-vs-reversion question about the step is a death-specific uncertainty with no case counterpart.
7. **Case widths trimmed ~9%** (base σ 0.188/0.203/0.223/0.246 → **0.172/0.186/0.202/0.222**), on the strength of the much lower measured noise this round and twelve consecutive 90% hits — but not trimmed to what those statistics alone imply (§7.2), because three of the anchor's days are parser output and the curated feed was not re-downloaded.
8. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics are gap-immune cumulative differences; the φ shoulder factor, the right-skew ratio σ_R/σ_L = 1.12, and the between-horizon shrink (ρ ≈ 0.85) are unchanged; no turning point is imposed.

---

## 4. The data window used

**Daily flow, 10-16 → 10-24** (curated GitHub through 10-21, parser for 10-22/23/24):

| date | wkday | cases | Δ | deaths | Δ | isolation |
|---|---|---|---|---|---|---|
| 10-16 | Fri | 9415 | — | 4536 | — | 916 |
| 10-17 | Sat | 9455 | +40 | 4561 | +25 | 925 |
| 10-18 | Sun | 9552 | +97 | 4602 | +41 | 937 |
| 10-19 | Mon | 9637 | +85 | 4646 | +44 | 1029 |
| 10-20 | Tue | 9704 | +67 | 4687 | +41 | 1041 |
| 10-21 | Wed | 9765 | +61 | 4727 | +40 | 1091 |
| 10-22 | Thu | 9816 | +51 | 4757 | +30 | 1130 |
| 10-23 | Fri | 9876 | +60 | 4803 | +46 | 1018 |
| **10-24** | **Sat** | **9964** | **+88** | **4841** | **+38** | **1008** |

Increment check: cases 40+97+85+67+61+51+60+88 = **549** = 9964 − 9415 ✔; deaths 25+41+44+41+30+46+38 = **305** = 4841 − 4536 ✔.

**Complete Sun–Sat weekly totals** (exact cumulative differences at Saturday endpoints; Saturday values 08-08 4294/1960, 08-15 4945/2325, 08-22 5514/2642, 08-29 6041/2911, 09-05 6604/3175, 09-12 7200/3475, 09-19 7672/3699, 09-26 8067/3901, 10-03 8544/4114, 10-10 8978/4336, 10-17 9455/4561, 10-24 9964/4841):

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
| **10-18 → 10-24** | **509** | **1.067** | **280** | **1.244** | **0.550** |

Over ten week-steps the net case move is 651 → 509: ln(509/651) = ln(0.781874) = −0.246061; /10 = −0.0246061 → e^ = **0.9757/week**. For deaths, 365 → 280: ln(0.767123) = −0.265108; /10 → e^ = **0.9738/week**.

### 4.1 The Sat→Sun reporting shift, and why it matters this round

Saturday 10-17 reported **+40** cases and Sunday 10-18 **+97**; together 137 over two days = 68.5/day, exactly the level of every surrounding window. The prior round already identified this pair as a reporting shift rather than signal. Under the **Sun–Sat** grid used this round the shift sits *across* the boundary between the last two weeks, so it inflates the newest week and deflates the one before it. Splitting the two-day total evenly (68.5 each) gives adjusted weeks:

- cases: 10-11 → 10-17 becomes 477 − 40 + 68.5 = **505.5**; 10-18 → 10-24 becomes 509 − 97 + 68.5 = **480.5**. Week-on-week ratio **0.951**, not 1.067.
- deaths (10-17 +25, 10-18 +41, two-day total 66 → 33 each): 225 − 25 + 33 = **233**; 280 − 41 + 33 = **272**. Ratio **1.167**, still a large rise.

Two independent corroborations that cases are flat, not rising 6.7%:

- The **8-day block 10-17 … 10-24** (shift-neutral by construction) is 9964 − 9415 = 549 → **68.63 cases/day**, against the preceding 8-day block 10-09 … 10-16 = 9415 − 8914 = 501 → 62.6/day… and the 14-day 10-11 … 10-24 = 986 → 70.43/day.
- On the **Mon–Sun** grid used last round, the last complete week (10-12 … 10-18) was 486 and the partial current week (10-19 … 10-24, 6 days) is 412, which pro-rates to 412 × 7/6 = **480.7** — flat against 486 and against the three weeks before it (487, 463, 486).

**Conclusion carried into §5: cases are on a five-week plateau at roughly 475–490/week; the "509" is where the Sunday spike happens to fall.** The death step survives every one of these adjustments, so it is treated as real (§6).

**Trailing-7-day totals**, V(d) − V(d−7), computed only where both endpoints exist:

| ending | 10-16 | 10-17 | 10-18 | 10-19 | 10-20 | 10-21 | 10-22 | 10-23 | 10-24 |
|---|---|---|---|---|---|---|---|---|---|
| cases | 501 | 477 | 486 | 493 | 492 | 488 | 468 | 461 | **509** |
| deaths | 221 | 225 | 221 | 236 | 246 | 249 | 247 | 267 | **280** |

(e.g. 10-24: 9964 − 9455 = 509 and 4841 − 4561 = 280; 10-21: 9765 − 9277 = 488 and 4727 − 4478 = 249.) The case trace has no trend and stays in **461–509** (mean of the nine readings 4375/9 = 486.1 = 69.4/day). **The death trace rises monotonically apart from one step, 221 → 280, a +27% move over eight days.** That divergence is the central fact of this round.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-10-24)

Endpoint-exact windows, all ending at the anchor (V(10-24) − V(10-24 − k)); every start date below exists in the file:

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 09-27 → 10-24 | 9964 − 8067 = 1897 | 67.75 |
| 21 | 10-04 → 10-24 | 9964 − 8544 = 1420 | 67.62 |
| 15 | 10-10 → 10-24 | 9964 − 8914 = 1050 | 70.00 |
| 14 | 10-11 → 10-24 | 9964 − 8978 = 986 | 70.43 |
| **8** | **10-17 → 10-24 (shift-neutral)** | **9964 − 9415 = 549** | **68.63** |
| 7 | 10-18 → 10-24 (Sun–Sat) | 509 | 72.71 |
| 6 | 10-19 → 10-24 | 412 | 68.67 |
| 5 | 10-20 → 10-24 | 327 | 65.40 |
| 4 | 10-21 → 10-24 | 260 | 65.00 |
| 3 | 10-22 → 10-24 | 199 | 66.33 |
| 2 | 10-23 → 10-24 | 148 | 74.00 |

The 7-day reading (72.71) is the outlier and is explained entirely by the +97 Sunday at its left edge (§4.1); the 8-day shift-neutral reading is 68.63 and the k = 3…6 windows read 65.0–68.7.

**λ₀ = 69.0 cases/day = 483/week at 2026-10-24.** Construction, weighting shift-immune windows and recency:

0.35 × 68.63 (8-day) + 0.30 × 70.43 (14-day) + 0.20 × 67.62 (21-day) + 0.15 × 67.75 (28-day)
= 24.0205 + 21.1290 + 13.5240 + 10.1625 = **68.836 → 69.0** (rounded **up**, continuing last round's correction of the chronic downward shading).

Corroboration: the unweighted mean of the four windows is 274.43/4 = 68.61; the Mon–Sun pro-rated current week is 68.7/day; the mean of the nine trailing-7 readings is 69.4/day.

### 5.2 Growth: six structural estimates, plus the long trend

- **Fortnight blocks.** 09-27 → 10-10 (14 d): 8978 − 8067 = 911 → 65.07/day. 10-11 → 10-24 (14 d): 986 → 70.43/day. Ratio 986/911 = 1.082327; ln = 0.079114; /2 = 0.039557 → e^ = **1.0404**/week.
- **Three-week blocks.** 09-13 → 10-03 (21 d): 8544 − 7200 = 1344. 10-04 → 10-24 (21 d): 1420. Ratio 1.056548; ln = 0.055007; /3 = 0.018336 → **1.0185**/week.
- **Four-week blocks.** 08-30 → 09-26 (28 d): 8067 − 6041 = 2026. 09-27 → 10-24 (28 d): 1897. Ratio 0.936328; ln = −0.065789; /4 = −0.016447 → **0.9837**/week.
- **6-week log-linear regression** on the Sun–Sat totals (472, 395, 477, 434, 477, 509), t = 0…5. ln = 6.156979, 5.978885, 6.167516, 6.073044, 6.167516, 6.232447; Σ = 36.776387, mean = **6.129398**; Σ(t−2.5)² = 17.5. Deviations +0.027581, −0.150513, +0.038118, −0.056354, +0.038118, +0.103049 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.068953 + 0.225770 − 0.019059 − 0.028177 + 0.057177 + 0.257623 = **+0.424381**; slope = +0.424381/17.5 = **+0.0242503** → **1.0245**/week.
- **5-week regression** (395, 477, 434, 477, 509): mean 6.123882; Σ(t−2)² = 10; Σ(t−2)·dev = +0.289994 − 0.043634 + 0 + 0.043634 + 0.217130 = 0.507124; slope +0.0507124 → **1.0520**/week.
- **4-week regression** (477, 434, 477, 509): mean 6.160131; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = −0.011078 + 0.043544 + 0.003693 + 0.108474 = 0.144633; slope +0.0289266 → **1.0293**/week.
- **3-week regression** (434, 477, 509): mean 6.157669; Σ(t−1)·dev = +0.084625 + 0.074778 = 0.159403; /2 → slope +0.0797015 → **1.0830**/week.
- **10-week endpoint trend.** (509/651)^(1/10) = **0.9757**/week.

**Regression residual sd.** Fitted = 6.129398 + 0.0242503(t − 2.5); residuals +0.088207, −0.114138, +0.050243, −0.068479, +0.001743, +0.042423 (Σ ≈ 0 ✔); Σr² = 0.0077805 + 0.0130275 + 0.0025244 + 0.0046894 + 0.0000030 + 0.0017997 = **0.0298245**; /4 = 0.0074561 → **s = 0.0863/week** (0.1384 last round — the Sun–Sat six-week fit is unusually tight, and I deliberately do not credit all of that; see §7.2). Slope SE = 0.0863/√17.5 = 0.0863/4.18330 = **0.020630**; t₄ = 2.776 → ±0.057269 → slope CI [−0.033019, +0.081519] → **weekly-ratio 95% CI [0.9675, 1.0849]**, comfortably containing 1.0.

**Noise structure.** The ten week-to-week log changes of the Sun–Sat case series are −0.134629, −0.076680, +0.066079, +0.056961, −0.233262, −0.178093, +0.188631, −0.094472, +0.094472, +0.064932. Mean = −0.246061/10 = **−0.0246061** (= the 0.9757/week trend ✔). Deviations give Σd² = **0.169337**; /9 → **innovation sd = 0.1372 per week** (0.1483 under last round's Mon–Sun grid). Lag-1 autocovariance = −0.021874/9 = −0.0024304; variance 0.0169337 → **r₁ = −0.144** (was −0.180). Mild mean reversion persists. Two consequences, both used below: shrink the newest week toward a longer average rather than extrapolate it; and let multi-week uncertainty grow slower than a random walk.

**Shift-adjusted sensitivity (§4.1).** Recomputing the four window-based estimates on the adjusted weekly series (…, 505.5, 480.5) leaves the three block estimates untouched (the shift is internal to each block) and moves the regressions to 6-week **1.0212**, 4-week **1.0176**, 3-week **1.0522**. Six-estimate mean falls from **1.0299** to **1.0223**; the 10-week trend falls from 0.9757 to **0.9701**.

**Synthesis.** Six structurally distinct estimates: 6-week fit 1.0245, 4-week fit 1.0293, 3-week fit 1.0830, fortnight blocks 1.0404, 3-week blocks 1.0185, 4-week blocks 0.9837. Simple mean = 6.1794/6 = **1.0299**; log-sd of the six = **0.0313**. Shift-adjusted mean **1.0223**. 10-week endpoint trend **0.9757** (adjusted 0.9701). Momentum 509/477 = **1.0671** (adjusted **0.9505** — the momentum reading has no stable sign and is therefore discarded this round).

**Central call: 1.00 / 1.00 / 0.995 / 0.99 per week** (geometric mean √√(0.98505) = **0.9963**/week). Three judgement calls, each named:

1. **The central ratio is the midpoint of the structural mean and the long trend, which lands on 1.00.** Geometric midpoint of the unadjusted pair (1.0299, 0.9757) = √1.004873 = **1.0024**; of the adjusted pair (1.0223, 0.9701) = √0.991735 = **0.9959**. The honest centre is 1.00. Five consecutive weekly totals of 477, 434, 477, 509 (adjusted 477, 434, 505.5, 480.5) are a plateau, not a trend in either direction.
2. **The tiny easing at +3/+4 is damping, not a turning point.** With r₁ = −0.144 the most recent uptick is expected to partially unwind, and three of the six structural estimates (4-week blocks 0.984, and the two long readings 0.976/0.970) sit below 1. Easing to 0.995 then 0.99 moves the path ~1.5% below flat by +4 — inside the noise, and strictly smaller than the move the 10-week trend alone would imply. **No turning point, floor, end date or re-acceleration is imposed.**
3. **Momentum is refused in both directions.** 1.067 unadjusted and 0.951 adjusted are the same data read two ways; extrapolating either would be the 09-15 → 09-29 whipsaw again.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak (§1). I therefore cannot attribute the case plateau — or the death step — to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio and the death:case ratio, and attributes it to nothing.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — a clear step up.** Weekly means (Sun–Sat): 10-04 … 10-10 = (890 + 1066 + 980 + 950 + 946 + 945 + 895)/7 = 6672/7 = **953.1**; 10-11 … 10-17 = (899 + 903 + 924 + 916 + 916 + 925 + 925… ) — using the file's values 895 (10-11), 899, 903, 924, 916, 916, 925 = 6378/7 = **911.1**; 10-18 … 10-24 = (937 + 1029 + 1041 + 1091 + 1130 + 1018 + 1008)/7 = 7254/7 = **1036.3**. Occupancy is up **~14%** week-on-week and is at its highest sustained level of the outbreak. Suspects enter isolation before being confirmed, discharged or dying, so this independently argues against a decline in either metric over the next 1–2 weeks and is one reason the case ratio moved from 0.99 to 1.00 and the death step was largely accepted.

**`national_cumulative_recovered_cases`:** Sun–Sat weekly 10-04 → 10-10 = 2356 − 2229 = **127**; 10-11 → 10-17 = 2530 − 2356 = **174**; 10-18 → 10-24 = 2670 − 2530 = **140**. Recoveries lag confirmation by ~2–3 weeks, so this reflects early-October incidence, not the forecast window. The only forecast quantity derived from it is the resolved-outcome ratio in §6.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **81 days stale**. An unresolved investigation pool of that size against 9964 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, latest 2026-10-05 — unchanged for three rounds. The anchor's final three days come from the parser, which failed badly (to "4"/"2") on six days in early October but has produced sensible values on every day since 10-09; the curated feed was not re-downloaded this run (§1.1 note 1). Both are width arguments, not level arguments (§7.2).

### 5.4 Central path for cases

λ₀ = **69.0 cases/day** at 10-24; window ratios 1.00 (+1), 1.00 (+2), 0.995 (+3), 0.990 (+4) applied cumulatively to the mean daily rate of each window. Because the first two window ratios are 1.00, the +1 and +2 rates are both λ₀ exactly:

- **+1 (8 days, 10-25 … 11-01):** 69.0 × 8 = **552.0 → 552**
- **+2 (7 days, 11-02 … 11-08):** 69.0 × 1.000 × 7 = **483.0 → 483**
- **+3 (7 days, 11-09 … 11-15):** 69.0 × 0.995 = 68.655/day × 7 = 480.59 → **481**
- **+4 (7 days, 11-16 … 11-22):** 68.655 × 0.990 = 67.968/day × 7 = 475.78 → **476**

**Case medians (new): 552 / 483 / 481 / 476.** Total over the 29 days = 1992 (mean 68.7/day, against 69.0 at the anchor — consistent ✔).
**Case medians (cumulative):** 9964 + 552 = **10516** → **10999** → **11480** → **11956**.

Cross-checks. The +1 median of 552 over 8 days is a near-exact repeat of the observed last 8 days (549, §5.1) — the honest statement of a plateau. Its weekly equivalent is 552 × 7/8 = **483**, identical to +2 ✔. Against the last observed Sun–Sat week (509) the +1 weekly equivalent is 483/509 = 0.949; against the shift-adjusted last week (480.5) it is 1.005.

**Scenario bracket over the 29-day horizon** (all from λ₀ = 69.0/day unless stated):

| scenario | new cases | cumulative at 11-22 |
|---|---|---|
| re-acceleration at the fortnight ratio 1.0404/week | ≈ 2137 | ≈ 12101 |
| flat at the raw 7-day rate 72.71/day | 2109 | 12073 |
| flat at λ₀ = 69.0/day | 2001 | 11965 |
| **this forecast (1.00/1.00/0.995/0.99)** | **1992** | **11956** |
| decline at the 6-week-regression-implied 0.9837/week (4-week blocks) | ≈ 1960 | ≈ 11924 |
| decline at the 10-week trend 0.9757/week | ≈ 1943 | ≈ 11907 |
| last round's published path (0.99/week from 68.5/day) | ≈ 1965 | ≈ 11929 |

The median sits just below "flat at λ₀", as intended.

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone, on the Sun–Sat grid. **Because the +1 window is 8 days, every baseline's +1 value is multiplied by 8/7.**

| baseline | +1 (8 d) | +2 | +3 | +4 | cum. at 11-22 |
|---|---|---|---|---|---|
| **B1** last weekly increment held constant (509) | 582 | 509 | 509 | 509 | 12073 |
| **B2** last week-on-week ratio (1.0671) continued from 509 | 621 | 580 | 619 | 660 | 12444 |
| **B3** 6-week log-linear fit continued (fitted 487.9 at t = 5, × 1.0245/wk) | 571 | 512 | 525 | 537 | 12109 |
| **B4** 4-week mean held constant (1897/4 = 474.25) | 542 | 474 | 474 | 474 | 11928 |
| **this forecast** | **552** | **483** | **481** | **476** | **11956** |

Why the published path should beat all four:

- **B1** anchors entirely on the one week the Sat→Sun shift inflates (§4.1). Its 509/week is above the trailing-7 mean of 486 and above every shift-neutral reading (8-day 68.63/day = 480/week; Mon–Sun pro-rated 480.7). My λ₀ is a four-window blend (variance roughly quartered relative to a single week) and is shift-immune by construction.
- **B2** compounds a ratio whose sign flips under the shift adjustment (1.067 → 0.951) and reaches 660/week at +4 — above every weekly total since mid-August. With r₁ = −0.144 this is the single most reliably wrong extrapolation available.
- **B3** continues a +2.45%/week slope that three of the six structural estimates and both long readings contradict, and that the adjusted regression puts at +2.12%. Compounded over four weeks it adds ~150 cases relative to flat on the thinnest of evidence.
- **B4** averages in the 395 dip week of 09-20 → 09-26, which the four subsequent weeks (477, 434, 477, 509) have shown to be an outlier; its 474/week is 2% below my λ₀-implied 483 and 8% below the fortnight rate.
- The published forecast is additionally **probabilistic**: all four baselines are points. The interval construction (§7) has contained the outturn in the 90% band twelve rounds running, and the case median has averaged the 50.1st percentile over eleven scored rounds.

The same four baselines for deaths are in §6.4.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

### 6.1 Level at the anchor — a genuine step

Windows ending 10-24:

| k | window | new deaths | per day |
|---|---|---|---|
| 28 | 09-27 → 10-24 | 4841 − 3901 = 940 | 33.57 |
| 21 | 10-04 → 10-24 | 4841 − 4114 = 727 | 34.62 |
| 14 | 10-11 → 10-24 | 4841 − 4336 = 505 | 36.07 |
| **8** | **10-17 → 10-24 (shift-neutral)** | **4841 − 4536 = 305** | **38.13** |
| 7 | 10-18 → 10-24 | 280 | 40.00 |
| 6 | 10-19 → 10-24 | 239 | 39.83 |
| 5 | 10-20 → 10-24 | 195 | 39.00 |
| 4 | 10-21 → 10-24 | 154 | 38.50 |
| 3 | 10-22 → 10-24 | 114 | 38.00 |
| 2 | 10-23 → 10-24 | 84 | 42.00 |

Unlike cases, the death readings are **monotone in recency**: 33.57 → 34.62 → 36.07 → 38.13 → 40.00, and every short window (k = 2…7) reads 38–42/day. The step is spread over seven consecutive days (41, 44, 41, 40, 30, 46, 38) rather than concentrated in one, survives the Sat→Sun adjustment (adjusted weeks 233 → 272, ratio 1.167), and is accompanied by a 14% rise in isolation occupancy. **I treat it as predominantly a real level change in reported deaths, not a one-day dump** — while allowing in both the median and the width that part of it may be a reporting reconciliation that unwinds.

**λ_D = 37.5 deaths/day = 262.5/week.** Construction, naming the three reference points it sits between:
- regression-implied current level: the 6-week fit's value at t = 5 is e^5.528220 = **251.7/week** = 35.96/day, extrapolated half a week to the anchor × 1.0432^0.5 = 1.02137 → 257.1/week = **36.72/day**;
- shift-neutral 8-day reading **38.13/day**;
- raw 7-day reading **40.00/day**.

37.5 is ≈ (40.00 − 36.07) × 0.70 + 36.07 = 38.8 damped once more toward the regression line — in effect **~70% of the observed step accepted**, 30% assumed to revert. Internal check: λ_D/λ₀ = 37.5/69.0 = **0.5435**, between the 7-day same-window ratio (0.550) and the 14-day (0.512).

### 6.2 Death growth

- **6-week log-linear regression** on the Sun–Sat totals (224, 202, 213, 222, 225, 280): ln = 5.411645, 5.308267, 5.361292, 5.402677, 5.416100, 5.634789; Σ = 32.534770, mean **5.422462**. Deviations −0.010817, −0.114195, −0.061170, −0.019785, −0.006362, +0.212327 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = +0.027043 + 0.171293 + 0.030585 − 0.009893 − 0.009543 + 0.530818 = **+0.740303**; slope = +0.0423030 → **1.0432**/week. Residuals +0.094941, −0.050740, −0.040018, −0.040937, −0.069817, +0.106569; Σr² = **0.031097**; /4 → **s = 0.0882/week**; slope SE = 0.0882/4.18330 = 0.021077, t₄ = 2.776 → ±0.058510 → ratio CI **[0.9839, 1.1061]** — only barely containing 1.0.
- **4-week regression** (213, 222, 225, 280): mean 5.453715; Σ(t−1.5)·dev = 0.138635 + 0.025519 − 0.018808 + 0.271611 = 0.416957; /5 → slope +0.0833914 → **1.0870**/week.
- **3-week regression** (222, 225, 280): Σ(t−1)·dev = +0.081845 + 0.150267 = 0.232112; /2 → slope +0.116056 → **1.1231**/week.
- **Fortnight blocks.** 09-27 → 10-10: 4336 − 3901 = 435 → 31.07/day. 10-11 → 10-24: 505 → 36.07/day. Ratio 1.160920; ln = 0.149213; /2 → e^ = **1.0775**/week.
- **Three-week blocks.** 09-13 → 10-03: 4114 − 3475 = 639. 10-04 → 10-24: 727. Ratio 1.137715; ln = 0.129022; /3 → e^ = **1.0439**/week.
- **Four-week blocks.** 08-30 → 09-26: 3901 − 2911 = 990. 09-27 → 10-24: 940. Ratio 0.949495; ln = −0.051825; /4 → e^ = **0.9871**/week.
- **10-week endpoint trend.** (280/365)^(1/10) = **0.9738**/week.
- **Innovation sd.** The ten weekly log changes are −0.140996, −0.164191, −0.018762, +0.127834, −0.292136, −0.103379, +0.053024, +0.041386, +0.013423, +0.218689; mean −0.0265108; Σd² = 0.205065, /9 → **sd = 0.1510/week** (vs 0.1372 for cases; ratio **1.100**).

Six-estimate structural mean = (1.0432 + 1.0870 + 1.1231 + 1.0775 + 1.0439 + 0.9871)/6 = 6.3618/6 = **1.0603** — well above the case structural mean (1.0299).

**Ratio path used for deaths: the same 1.00 / 1.00 / 0.995 / 0.99 as cases.** This is a deliberate damping, named as a judgement call: I have already absorbed most of the acceleration into λ_D (32.0 → 37.5, +17%), and compounding a 4–6%/week death-specific growth rate *on top of* that stepped level would double-count the same seven days of evidence and produce a +4 week of ~310 deaths that nothing but a three-point regression supports. The death-specific growth evidence instead enters the **width** (§7.2, deaths σ = 1.10 × cases) and the **upward drift in the death:case ratio** (§6.3).

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 4336/8978 = 0.4830 (10-10) · 4561/9455 = 0.4824 (10-17) · **4841/9964 = 0.4859 (10-24)** — flat, now inching up.

**Same-window death:case ratio (Sun–Sat weeks):** 0.561, 0.557, 0.510, 0.469, 0.503, 0.475, 0.511, 0.447, 0.512, 0.472, **0.550**. Aggregates ending at the anchor: 7-day 280/509 = **0.550**; 8-day 305/549 = **0.556**; 14-day 505/986 = **0.512**; 21-day 727/1420 = **0.512**; 28-day 940/1897 = **0.496**. The aggregate ratio is **rising monotonically with recency** (0.496 → 0.512 → 0.512 → 0.550), the mirror image of last round, when it was falling.

Forward point estimate: 0.512 (14-day) + 0.70 × (0.550 − 0.512) = 0.512 + 0.0266 = **0.5386** — the same 70%-of-the-step rule used for λ_D, applied independently and landing in the same place (λ_D/λ₀ = 0.5435). I set the drifting ratio at **0.535 / 0.538 / 0.541 / 0.544**, rising gently because (i) the ten-week trajectory is upward over the last four weeks and (ii) during a plateau the contemporaneous death:case ratio converges toward the true CFR of confirmed cases, whereas during growth it is depressed by the case-to-death lag. Working band [0.45, 0.60].

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.487, 0.473, 0.501, 0.533, 0.376, 0.428, 0.539, 0.465, 0.518, **0.587**. Mean of ten = 4.907/10 = **0.491**; last three 0.465, 0.518, 0.587 → mean 0.523. Use **0.520** and down-weight it: the lagged series remains far noisier (range 0.376–0.587) than the same-window series (0.447–0.561), which again says reported deaths in this series behave close to contemporaneously with confirmations.

**Resolved-outcome CFR (at the anchor):** 4841/(4841 + 2670) = 4841/7511 = **0.6445**. **Unresolved confirmed pool at 10-24 = 9964 − 4841 − 2670 = 2453 cases**, which at that eventual ratio alone owes **≈ 1581 further deaths**. This is the capacity argument that makes the stepped death level physically available: weekly reported deaths are not bounded by weekly new cases, and there is a large reservoir of already-confirmed cases whose outcome is still pending.

### 6.4 Central path for deaths — three methods, then a blend

- *(A) Same-window ratio, drifting 0.535 → 0.544, applied to the case medians.* 552 × 0.535 = **295.3**; 483 × 0.538 = **259.9**; 481 × 0.541 = **260.2**; 476 × 0.544 = **258.9**. Total 1074.3.
- *(B) Direct death-series extrapolation* from λ_D = 37.5/day with the shared ratio path. +1 = 37.5 × 8 = **300.0**; +2 = 37.5 × 7 = **262.5**; +3 = 37.5 × 0.995 × 7 = **261.2**; +4 = 37.5 × 0.995 × 0.99 × 7 = **258.6**. Total 1082.3.
- *(C) Lagged ratio 0.520 on the case path shifted back one window.* +1 ← observed cases in the preceding 8 days (10-17 … 10-24 = **549**) → **285.5**; +2 ← the +1 weekly-equivalent 483 → **251.2**; +3 ← 483 → **251.2**; +4 ← 481 → **250.1**. Total 1038.0.

The three bracket 1038–1082. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment here):

+1 = (295.3 + 300.0 + 142.75)/2.5 = 738.05/2.5 = **295.2**
+2 = (259.9 + 262.5 + 125.60)/2.5 = 648.00/2.5 = **259.2**
+3 = (260.2 + 261.2 + 125.60)/2.5 = 647.00/2.5 = **258.8**
+4 = (258.9 + 258.6 + 125.05)/2.5 = 642.55/2.5 = **257.0**

**Death medians (new): 295 / 259 / 259 / 257** (total **1070**). **Cumulative:** 4841 → **5136** → **5395** → **5654** → **5911**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 8 | **295** | 36.9 | 5136 | 295/552 = 0.534 | 5136/10516 = 0.4884 |
| +2 | 7 | **259** | 37.0 | 5395 | 259/483 = 0.536 | 5395/10999 = 0.4905 |
| +3 | 7 | **259** | 37.0 | 5654 | 259/481 = 0.538 | 5654/11480 = 0.4925 |
| +4 | 7 | **257** | 36.7 | 5911 | 257/476 = 0.540 | 5911/11956 = 0.4944 |

Implied same-window ratios 0.534–0.540 sit between the 14-day aggregate (0.512) and the 7-day (0.550). Implied cumulative CFR drifts from 0.4859 at the anchor to 0.4944 and stays far below the 0.6445 resolved-outcome ratio.

**Floor sanity:** the +1 median needs 36.9 deaths/day, against 40.0 over the last complete week, 38.1 over the shift-neutral 8 days, 36.1 over 14 days and 34.6 over 21 — i.e. "hold just below the new level". **Capacity sanity:** the whole 29-day median death total (1070) is comfortably under the ~1581 owed by the unresolved pool alone (§6.3), so no path here requires newly reported cases to die.

**Death baselines**, with the +1 scaled × 8/7:

| baseline | +1 (8 d) | +2 | +3 | +4 | cum. at 11-22 |
|---|---|---|---|---|---|
| **B1** last weekly increment held constant (280) | 320 | 280 | 280 | 280 | 6001 |
| **B2** last week-on-week ratio (1.2444) continued from 280 | 398 | 434 | 539 | 671 | 6883 |
| **B3** 6-week fit continued (fitted 251.7 at t = 5, × 1.0432/wk) | 300 | 274 | 286 | 298 | 5999 |
| **B4** 4-week mean held constant (940/4 = 235) | 269 | 235 | 235 | 235 | 5815 |
| **this forecast** | **295** | **259** | **259** | **257** | **5911** |

**B2** is self-evidently wrong (compounding a 24% jump reaches 671/week, more than twice any death week this outbreak has produced). **B1** and **B3** both take the full step at face value and, in B3's case, continue accelerating. **B4** averages in three pre-step weeks (213, 222, 225) and ignores five consecutive days at 38–42/day. My path sits between B4 and B1/B3 — the only one of the five that explicitly prices partial reversion, which is what a negatively autocorrelated weekly series with one large innovation warrants.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (the realised death level error was +0.219 in logs last round) and how fast the trend actually runs (case structural estimates span 0.984–1.083; regression CI [0.968, 1.085]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the window-specific component is large (innovation sd 0.137 cases / 0.151 deaths) and, per §5.2, is *negatively* autocorrelated at lag 1 (r₁ = −0.144), which argues against ρ = 1.

The practical consequence, stated explicitly: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = **1.000**, √3.7/2 = **0.962**, √8.1/3 = **0.949**, √14.2/4 = **0.942** for h = 1…4. Per-window one-sd spreads here are close to equal (cases 552 × 0.172 = 95, 483 × 0.186 = 90, 481 × 0.202 = 97, 476 × 0.222 = 106; deaths 56, 53, 58, 63), so those four factors are used directly.

Worked example (cases, lo90): per-window deviations from the median are −129, −121, −130, −139; running sums −129, −250, −380, −519; shrunk by 1.000/0.962/0.949/0.942 → −129, −241, −361, −489; subtracted from the median cumulatives 10516, 10999, 11480, 11956 → **10387, 10758, 11119, 11467**. Every cumulative cell in the CSV is built this way (shrunk deviation rounded to the nearest integer, then applied).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (introduced four rounds ago, retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations:

- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0863, n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (t = 2.5, the week ending 10-03) to each horizon's window end: 11-01 is 8/7 week past t = 5, so k = 5 + 1.143 − 2.5 = 3.643, then 4.643, 5.643, 6.643. √-factors √1.92497 = 1.38743, √2.39847 = 1.54870, √2.98627 = 1.72808, √3.68837 = 1.92051 → **0.1197, 0.1337, 0.1491, 0.1657**.
- *Variance decomposition.* Window-specific noise **0.145** (above the Sun–Sat estimate 0.1372, below last round's 0.1483, because these are 10-point estimates; reduced to 0.140 at +1 because that window averages 8 days rather than 7); λ₀ level uncertainty **0.075**, common to all horizons (realised case log errors +0.062, +0.099, +0.0025 in the last three rounds — the sequence is improving, so this falls from 0.09); trend uncertainty **0.028/week** (between the regression slope SE 0.0206 and the 0.0313 log-sd of the six structural estimates) × weeks from anchor to window mid-point (0.643, 1.643, 2.643, 3.643) = 0.018, 0.046, 0.074, 0.102. Root-sum-square → **0.1598, 0.1696, 0.1792, 0.1925**.

Midpoints 0.1398, 0.1516, 0.1642, 0.1791. I publish **cases base σ = 0.172 / 0.186 / 0.202 / 0.222** — above both routes' midpoint by ~20%, and only ~9% below last round (0.188/0.203/0.223/0.246). I did **not** cut to the midpoints, for three stated reasons: (i) s = 0.0863 is a six-point, four-df estimate that happens to be unusually tight and has moved 0.1405 → 0.1384 → 0.0863 across three rounds, so it is not yet credible; (ii) three of the anchor's days are parser output and the curated GitHub feed was not re-downloaded this run (§1.1 note 1); (iii) the death series has just demonstrated that this reporting process can move 24% in a week, and there is no reason the case series cannot.

**Base σ for deaths = 1.10 × cases: 0.189 / 0.205 / 0.222 / 0.244.** Route 1 with s = 0.0882 gives 0.1223, 0.1366, 0.1524, 0.1693; route 2 with window noise 0.150/0.155, **level uncertainty 0.115** and trend uncertainty 0.035/week gives √(0.0225 + 0.013225 + 0.000506) = **0.1903**, **0.2014**, **0.2140**, **0.2313**. I take route 2 essentially as-is, i.e. the upper of the two, because:

- the realised death level error last round was **+0.219 in logs** — a 1.2σ miss even at last round's σ, and the second consecutive under-call;
- the candidate λ_D values are genuinely far apart: ln(40.00/36.07) = 0.1034 between the 7-day and 14-day readings alone, before any trend uncertainty;
- the central question — how much of the 7-day step is permanent — is binary-ish and death-specific. Full reversion to 32/day implies a 7-day total of 224 (224/259 = 0.865, ln = −0.145, 0.71σ below the median at σ = 0.205); full persistence at 40/day implies 280 (ln(280/259) = +0.078, 0.38σ above). Both corners sit inside the central 50% band, which is the correct treatment of a question I cannot resolve from the repository.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12):

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.16254 | 0.18198 | 0.17861 | 0.19996 |
| +2 | 0.17577 | 0.19679 | 0.19373 | 0.21689 |
| +3 | 0.19089 | 0.21372 | 0.20979 | 0.23488 |
| +4 | 0.20979 | 0.23488 | 0.23058 | 0.25815 |

Why these, and why they grow:

1. **Trend direction is two-sided at the 95% level** for cases (CI [0.9675, 1.0849]) and only marginally one-sided for deaths (CI [0.9839, 1.1061]).
2. **Both tails are genuinely open.** Upside: the 81-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five entries in `outdated_INSP_reports.csv`); isolation occupancy at an outbreak high and up 14% in a week; the death series already accelerating. Downside: four of the last eleven weeks fell 0.79–0.91 on the prior week; the 4-week blocks read 0.984 (cases) / 0.987 (deaths) and the 10-week trends 0.976 / 0.974; the anchor's last three days are unconfirmed parser output; and the newest case week is inflated by the Sat→Sun shift. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon.** Case `new` 90% widths run 322 → 306 → 333 → 363 in absolute counts; the +1 figure is larger than +2 only because its window is 8 days, and **as a fraction of the median the sequence is strictly increasing: 0.583 → 0.634 → 0.692 → 0.763**. Death `new` 90% widths: 190 → 182 → 198 → 217; as fractions 0.644 → 0.703 → 0.764 → 0.844, likewise strictly increasing.

Worked example (+1 cases, median 552, σ_L = 0.16254, σ_R = 0.18198): lo90 = 552 × e^(−1.6449 × 0.16254) = 552 × e^(−0.267361) = 552 × 0.765398 = 422.5 → **423**; lo50 = 552 × e^(−0.762185 × 0.16254) = 552 × e^(−0.123885) = 552 × 0.883482 = 487.7 → **488**; hi50 = 552 × e^(+0.762185 × 0.18198) = 552 × e^(0.138701) = 552 × 1.148780 = 634.1 → **634**; hi90 = 552 × e^(1.6449 × 0.18198) = 552 × e^(0.299324) = 552 × 1.348947 = 744.6 → **745**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 423** over 8 days = 52.9/day, 0.77 of the shift-neutral current rate — below every weekly-equivalent total since early June except the 395 dip. The "the plateau breaks downward" corner.
- **+1 cases hi90 = 745** over 8 days = 93.1/day, +35% on the anchor rate and above every weekly-equivalent total this outbreak has produced — the backlog-release / report-revision / genuine-re-acceleration corner.
- **+4 cases lo90 = 337/week = 48.1/day**, −30% on the anchor rate: a sustained ≈0.91/week decline for four straight weeks.
- **+4 cases hi90 = 700/week = 100/day**, +45% on the anchor rate, above the 651 peak week of mid-August. Live, given the series has risen 395 → 509 over five weeks.
- **+1 deaths lo90 = 220** over 8 days = 27.5/day — below every multi-day death rate since early August (lowest 33.57/day over 28 days) but above the lowest single days (+19 on 09-25, +21 on 10-10, +25 on 10-17). This is the "the step was a reconciliation and it fully unwinds, then some" corner. A genuine floor, kept well above zero by the ~1581 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 393/week = 56.1/day**, +40% on the stepped rate — the "deaths keep accelerating at the 6-week fit's 4.3%/week while cases stay flat" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 6367 / hi90 cases 12714 = 0.5008; median 5911/11956 = 0.4944; lo90 5626/11467 = 0.4906. All near the ~0.54 incremental ratio blended with the 0.4859 anchor CFR, and far below the 0.6445 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 6367 − 4841 = **1526**, against ~1581 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 322, 306, 333, 363 · 50%: 146, 139, 150, 163
- cases cumulative — 90%: 322, 605, 912, 1247 · 50%: 146, 274, 413, 563
- deaths new — 90%: 190, 182, 198, 217 · 50%: 87, 83, 89, 97
- deaths cumulative — 90%: 190, 357, 541, 741 · 50%: 87, 163, 246, 335

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms purely because the +1 window is 8 days and the rest are 7; per day and as a fraction of the median they increase monotonically (§7.2 point 3).

Comparison with last round, like for like: +1 cases `new` 90% width moves 306 (7 d) → 322 (8 d), i.e. 43.7 → 40.3 per day — a 7.8% per-day narrowing. +4 cases `new` 90% width moves 394 → 363 (both 7 d), a 7.9% narrowing. +1 deaths `new` 90% width moves 137 → 190 (7 d → 8 d), i.e. 19.6 → 23.8 per day — a 22% per-day **widening**, the deliberate consequence of the σ-scaling flip.

---

## 8. Key assumptions and limitations

1. **The central case path is a flat plateau easing very slightly late: weekly ratios 1.00 / 1.00 / 0.995 / 0.99** (geometric mean 0.9963). Evidence: Sun–Sat weekly case totals 651, 569, 527, 563, 596, 472, 395, 477, 434, 477, **509**; a 10-week endpoint trend of 0.9757/week; a 6-week log-linear fit of 1.0245 with 95% CI [0.9675, 1.0849]; fortnight blocks 1.0404, 3-week blocks 1.0185, 4-week blocks 0.9837; six-estimate structural mean **1.0299** (1.0223 after the Sat→Sun shift adjustment). The geometric midpoint of the structural mean and the long trend is 0.996–1.002, i.e. 1.00.
2. **λ₀ = 69.0 cases/day and λ_D = 37.5 deaths/day at 2026-10-24.** λ₀ = 0.35 × 68.63 (8-day, shift-neutral) + 0.30 × 70.43 (14-day) + 0.20 × 67.62 (21-day) + 0.15 × 67.75 (28-day) = 68.84, rounded **up** to 69.0. λ_D takes ~70% of the observed 7-day step: the 14-day rate 36.07 + 0.70 × (40.00 − 36.07) = 38.8, damped once toward the regression-implied current level (36.72) → 37.5.
3. **The Sat→Sun reporting shift (10-17 +40 / 10-18 +97) is adjusted out before reading any weekly ratio, and the shift-neutral 8-day block is the primary level window.** Without this adjustment the newest case week reads 509 and the momentum ratio 1.067; with it the week reads 480.5 and the ratio 0.951. The sign flip is why momentum is discarded entirely this round. This is a judgement call about allocation, not about the two-day total (137), which is fixed.
4. **The death step is treated as ~70% real and ~30% reverting.** It is accepted largely because it is spread over seven consecutive days (41, 44, 41, 40, 30, 46, 38), survives the shift adjustment (adjusted weeks 233 → 272), appears in every short window (38–42/day at k = 2…7), and is accompanied by a 14% rise in isolation occupancy; it is discounted partly because a single week is one draw from a series with r₁ < 0, and because the repository contains nothing that would let me distinguish a true rise in fatality from a reporting reconciliation of previously unrecorded deaths. **This is the single largest judgement call in this forecast.**
5. **The prior round scored ≈51st–59th percentile on cases and ≈85th on deaths** (prior +1 target 2026-10-25, only 6/7 days observed; observed 10-19 … 10-24 cases 412, deaths 239). Inside the 90% band for the twelfth round running. **What changed:** λ_D 32.0 → 37.5; λ₀ 68.5 → 69.0; alignment Mon–Sun → Sun–Sat (so the +1 window is 8 days); case ratio path 0.99 → 1.00/1.00/0.995/0.99; death:case ratio from falling 0.475 → 0.472 to rising 0.535 → 0.544; death σ scaling 0.95× → 1.10× of cases; case widths trimmed ~9%.
6. **The anti-whipsaw rule is retained.** The weekly case log-innovations have lag-1 autocorrelation **r₁ = −0.144** (ten observations), so a dip tends to be followed by a rebound and vice versa. I therefore do not extrapolate the newest week in either direction. This rests on ten data points and could itself be noise; it is applied only to shrink the level estimate, to choose a damped ratio over momentum, and to justify the 30% reversion allowance on the death step — not to impose any oscillation on the forecast path.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.535 → 0.544 on the case medians → 1074; (B) direct death-series extrapolation at λ_D = 37.5/day → 1082; (C) the 1-week-lagged ratio 0.520 on the case path shifted back one window → 1038. Weighted 1/1/0.5 → **295 / 259 / 259 / 257**.
8. **The same-window death:case ratio is ~0.538 and drifting gently up; the forecast sits on it (0.534–0.540).** Observed over the last four Sun–Sat weeks: 0.447, 0.512, 0.472, **0.550**; aggregates 0.550 (7 d), 0.556 (8 d), 0.512 (14 d), 0.512 (21 d), 0.496 (28 d). Weekly deaths are not capped by weekly new cases: **2453 confirmed cases were unresolved at 10-24, owing ≈ 1581 further deaths** at the observed 0.6445 resolved-outcome ratio — well above the 1070 the whole 29-day median path requires.
9. **Data quality is slightly worse than last round and is priced into width, not level.** The curated GitHub CSVs reach 2026-10-21 (9765 / 4727) and carry `downloaded_this_run: false`; 10-22 (9816 / 4757), 10-23 (9876 / 4803) and 10-24 (9964 / 4841) come from the INSP SitRep parser via the metadata's `insp_gap_fallbacks` / `insp_fallback` entries. The same parser produced the nonsense values "4" and "2" on 10-01 and 10-04 … 10-08 but has not done so since 10-08. The 10-07/10-08 rows remain blank in the combined file; 10-03 has no row at all. **No value was interpolated across any gap**; every rate is a gap-immune difference of two observed cumulative endpoints.
10. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (1247 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1324) but far wider than a single window's.
11. **The +1 window is 8 days** (2026-10-25 … 2026-11-01) because the anchor is a Saturday; +2/+3/+4 are clean 7-day weeks. `days_from_anchor` = 8 / 15 / 22 / 29. Every baseline comparison in §5.5 and §6.4 rescales its +1 value by 8/7, and the +1 width is read per day, not per window, when compared with other horizons.
12. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the five-week case plateau; (b) **whether the 24% death step is a true rise in fatality, a cohort of earlier cases reaching outcome, or a reporting reconciliation** — the repository cannot distinguish these, and the width at §7.2 is set to cover all three; (c) how the 137 cases of 10-17/10-18 should truly be allocated between those two days; (d) anything about suspected cases or the investigation pool after 2026-08-04; (e) whether the unusually tight 6-week case regression (s = 0.0863) is a durable property or one round's luck.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-10-25 … 2026-11-01) and clean **7-day** weeks at +2/+3/+4 (11-02…11-08, 11-09…11-15, 11-16…11-22); `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 297. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 9964 + (423, 444, 461, 475, 488, 500, 513, 526, 539, 552, 567, 583, 599, 616, 634, 653, 675, 704, 745) = (10387, 10408, 10425, 10439, 10452, 10464, 10477, 10490, 10503, 10516, 10531, 10547, 10563, 10580, 10598, 10617, 10639, 10668, 10709) ✔. Deaths: 4841 + (220, 233, 242, 250, 257, 265, 272, 280, 287, 295, 304, 313, 323, 333, 344, 355, 368, 385, 410) = (5061, 5074, 5083, 5091, 5098, 5106, 5113, 5121, 5128, 5136, 5145, 5154, 5164, 5174, 5185, 5196, 5209, 5226, 5251) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 10387 > 9964; the minimum death cumulative is 5061 > 4841. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 10387 → 10758 → 11119 → 11467; cases median 10516 → 10999 → 11480 → 11956; cases hi90 10709 → 11363 → 12031 → 12714; deaths lo90 5061 → 5255 → 5443 → 5626; deaths median 5136 → 5395 → 5654 → 5911; deaths hi90 5251 → 5612 → 5984 → 6367. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 9964 + 552 + 483 + 481 + 476 = **11956** ✔; deaths 4841 + 295 + 259 + 259 + 257 = **5911** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-01 / 11-08 / 11-15 / 11-22, all strictly after forecast_date 2026-10-27, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-10-20.csv` / `reasoning/2026-10-20_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
