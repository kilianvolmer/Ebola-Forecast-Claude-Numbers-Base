# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-11-10 (Tuesday; pipeline runtime contract)
**Information cutoff:** 2026-11-10T05:37:00Z
**Output CSV:** `forecasts/numbers/2026-11-10.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-11-03.csv` + `reasoning/2026-11-03_numbers-forecast.md` — scored in §3, used as a prior, not copied.

**Headline: the plateau has broken downward.** The file now runs to **2026-11-07** (Saturday). The last three Sun–Sat weeks are cases 509 → 503 → **453** and deaths 280 → 262 → **220**. That is a −10.0% case week and a −16.0% death week, the first unambiguous joint step down of the autumn. Last round over-called both (cases ≈ 21st–25th percentile, deaths ≈ 12th), because the recency-weighted level blend and the aggressive Sunday weighting were both built for a plateau. **The corrections this round: λ₀ 71.5 → 65.5 cases/day, λ_D 37.4 → 32.7 deaths/day, the ratio path 1.00/1.00/0.995/0.99 → 0.99/0.985/0.98/0.975, the Sunday day-equivalent weighting cut from 8.321/8.20 to 8.19 (cases) / 8.05 (deaths), the death:case ratio 0.520–0.526 → 0.492–0.501, case base σ widened ~5.5% and deaths σ scaling 1.08 × cases → 1.12 ×.** No turning point is *imposed*: the turn is in the data, and what I project is a damped continuation, not an extrapolation of −10%/week.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-11-07**; also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor confirmation (SitRep N°177, 2026-11-07); curated-vs-parser status and conflicts; confirmation that the former 10-30 death gap is now resolved |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest **2026-10-05**. **Unchanged for a fifth round** — no new republication. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Re-read. Contains **no case or death counts and no intervention data**; every layer is static or ends before/early in the outbreak (OSRM static 2026-03; cross-border static 2026-05; IDP weekly ends 2025-12-22; Flowminder OD 2026-03/04; short-trip cohorts end 2026-06-08). Nothing here can inform the November trend; no mobility figure enters the forecast |
| `forecasts/numbers/2026-11-03.csv`, `reasoning/2026-11-03_numbers-forecast.md` | Prior forecast + method, scored in §3 |

Nothing else is present in `data/processed/` — the directory listing is identical to last round (four files). There are still **no qualitative/narrative sources in this repository**: no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. INSP (the DRC national public-health institute) is the sole authority, so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV and are listed in §1.1.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Only population-level surveillance counts, dates and provenance fields were used. Nothing laboratory-, clinical- or protocol-related was retrieved, restated or reconstructed; where a source could have contained such material (the mobility README, the SitRep provenance records) I used only the high-level count/date/provenance facts.

### 1.1 Data-quality notes taken from the files themselves

1. **The anchor row (2026-11-07) is parser output; the curated feed reaches 2026-11-06.** The metadata shows the curated GitHub CSVs with `latest_date: 2026-11-06` (cases **10878**, deaths **5302**, recovered 2919, isolation 1016) and `downloaded_this_run: true` for the four live indicators. The 11-07 row comes from the INSP SitRep parser (`insp_fallback` and an `insp_gap_fallbacks` entry, SitRep **N°177**, file name `…_final_corrige.pdf`): cases **10920**, deaths **5323**, recovered 2940, isolation 1010. One day of the anchor week is parser-sourced; last round it was two. This is a **width** argument (§7.2), not a level argument.
2. **The 2026-10-30 death value is now resolved.** Last round the parser's 5372 was impossible (above 10-31's 5103) and the cell was blank. The metadata now records a `github_parser_conflicts` entry for 10-30 with `github_value: 5058`, `parser_value: 5372`, `resolution: github_retained`, and the combined CSV carries **5058**. So Fri 10-30 = +32 deaths and Sat 10-31 = +45. This **improves** the death day-of-week decomposition (§4.1) relative to last round and does not change any weekly total (all weekly totals are Saturday-endpoint differences).
3. **2026-11-02 (Monday) has no row at all.** There is no `DRC,2026-11-02,…` line between 11-01 and 11-03. I do **not** interpolate it. The 11-02 + 11-03 pair is handled as a two-day block (+136 cases, +72 deaths). Every weekly and multi-day figure below is a gap-immune difference of two *observed* cumulative endpoints, so the missing row does not bias any level or ratio. The anchor week 11-01 → 11-07 = 10920 − 10467 = 453 cases and 5323 − 5103 = 220 deaths exactly, regardless of the gap.
4. **Earlier gaps unchanged:** 10-07 and 10-08 remain blank for cases and deaths (the early-October wrong-grid-cell failure); 2026-10-03 has no row at all; the 08-05 row (cases "1", deaths "850") remains a mis-parsed grid and is excluded from every rate window. No value is interpolated across any of them.
5. **Every Saturday from 2026-08-08 to 2026-11-07 is present** (…, 10-17, 10-24, 10-31, **11-07**), so Sun–Sat weeks remain intact back to 2026-08-09 and every weekly total in §4 is an exact cumulative difference at two Saturday endpoints. The anchor is again a Saturday, so the Sun–Sat grid is retained.
6. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode. The largest single reading in the last 21 days is the two-day 11-02/11-03 block (136 over two days = 68/day) and the smallest is Sat 11-07 (+42). Nothing resembles a dump.
7. **One new curated-vs-parser conflict since last round**, at 2026-11-06: cases github 10878 vs parser 10879, recovered github 2919 vs parser 2935; `github_retained` in both. A one-case discrepancy is immaterial to anything here.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification (independent, by day-of-year).** 2026 is not a leap year. Cumulative day-of-year at month start: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Nov d → doy 304 + d; Dec d → doy 334 + d. The fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-11-07 → doy 311; 311 − 209 = 102; 102 mod 7 = 4 → Tue + 4 = **Saturday** (anchor) ✔
- 2026-11-10 → doy 314; 105 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract)
- 2026-11-15 → doy 319; 110 mod 7 = 5 → **Sunday** ✔
- 2026-11-22 → doy 326; 117 mod 7 = 5 → **Sunday** ✔
- 2026-11-29 → doy 333; 124 mod 7 = 5 → **Sunday** ✔
- 2026-12-06 → doy 340; 131 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-15, 11-22, 11-29, 12-06** ✔ (matching the contract, verified independently). 2026-11-08 was last round's +1 and is now before forecast_date; it is scored in §3 (it is **not yet in the series** — the file ends 11-07).

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-11-07** (Sat) | **10920** | **5323** | `DRC_numerical_data_daily.csv` last row; corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-11-07 (SitRep N°177), `values` = cases 10920, deaths 5323, recovered 2940, isolation 1010 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both.

**`days_from_anchor`** (doy subtraction from 311): 319 − 311 = **8**; 326 − 311 = **15**; 333 − 311 = **22**; 340 − 311 = **29**.

So the **+1 bridging interval is 8 days** (2026-11-08 … 2026-11-15 inclusive) and +2/+3/+4 are clean 7-day Mon–Sun weeks (11-16…11-22, 11-23…11-29, 11-30…12-06). The +1 window contains **two Sundays** (11-08 and 11-15) and one each of Mon–Sat; §4.1 prices that, but much less aggressively than last round.

---

## 3. Scoring the 2026-11-03 forecast — cases ≈21st–25th percentile, deaths ≈12th

The prior +1 horizon was **2026-11-08**, over the 8-day window 11-01 … 11-08. **The series ends 11-07, so that window is 7/8 observed**, and the missing day is a Sunday. I score it two ways and report both.

- **Observed cases, 11-01 … 11-07 (7 days):** 10920 − 10467 = **453** (64.71/day). **Observed deaths:** 5323 − 5103 = **220** (31.43/day).
- **(a) Pro-rated to 8 days** (× 8/7): cases 453 × 1.142857 = **517.7**, deaths 220 × 1.142857 = **251.4**.
- **(b) Sunday-completed.** The newest Sunday (11-01) was only **+65** cases and **+23** deaths, against 88/97/96 and 45/41/46 on the three preceding Sundays (§4.1). Taking a Sunday at the *current* level, ≈ 75 cases and ≈ 30 deaths: cases **≈ 528**, deaths **≈ 250**.

| Prior +1 target (2026-11-08) | lo90 | lo60 | lo50 | median | hi90 | est. observed | percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new (8 d) | 462 | 516 | 529 | **595** | 790 | 518 (a) / 528 (b) | ≈ **21st** / ≈ **25th** |
| DRC deaths new (8 d) | 234 | 264 | 271 | **308** | 418 | 251 (a) / 250 (b) | ≈ **12th** |

Percentile arithmetic (prior ladder: lo90 = 5th, lo80 = 10th, lo70 = 15th, lo60 = 20th, lo50 = 25th …).
Cases (a): 517.7 lies between lo60 516 (20th) and lo50 529 (25th); (517.7 − 516)/13 = 0.131 → 20 + 0.7 = **20.7th**.
Cases (b): 528 → (528 − 516)/13 = 0.923 → 20 + 4.6 = **24.6th**.
Deaths (a): 251.4 lies between lo80 247 (10th) and lo70 256 (15th); (251.4 − 247)/9 = 0.489 → **12.4th**.
Deaths (b): 250 → (250 − 247)/9 = 0.333 → **11.7th**.
Both metrics stayed inside the 90% band — **fourteen rounds running** — but both fell in the lower quarter, and deaths fell outside the central 50% band.

**Diagnosis.**

1. **The level calls were too high because the series stepped down and the blend lags.** λ₀ was 71.5/day; realised 64.71/day; log error ln(64.71/71.5) = ln(0.905035) = **−0.0998** — the largest case level error of the series so far, and the first large *over*-call (previous four: +0.062, +0.099, +0.003, +0.041). λ_D was 37.4/day; realised 31.43/day; log error ln(31.43/37.4) = ln(0.840374) = **−0.1738**. A four-window recency-weighted blend is an excellent level estimator on a plateau and a poor one across a step — by construction it carries three stale windows.
2. **The Sunday weighting backfired.** Last round's single methodological change priced the 8-day two-Sunday window at 8.321 (cases) / 8.20 (deaths) day-equivalents on the strength of three consecutive weeks in which Sunday was the highest day at 1.29–1.34 × the week mean. The very next Sunday (11-01) came in at **1.004 ×** the week mean for cases and **0.73 ×** for deaths. The effect is real on average but far less stable than three weeks suggested; it is retained in damped form (§4.1) rather than abandoned, because abandoning it would also be an over-reaction to one observation.
3. **Width.** Case percentile history over thirteen scored rounds: ~87, ~20, ~12, ~84, ~61, ~6, ~11, ~82, ~65, ~68, ~55, ~61, **~23**. Mean = 635/13 = **48.8** — still unbiased. **Eight of thirteen outside the central 50% band** (expected 6.5) — mild evidence the *body* is now a touch narrow, reversing last round's reading. **Zero of fourteen outside the 90% band** (expected 1.4; P = 0.9¹⁴ = 0.229) — still weak evidence the far tails are generous. Net: stop trimming, and widen modestly where a regime change has just raised genuine level uncertainty.

**What I changed as a result.**

1. **λ₀ 71.5 → 65.5 cases/day**, set from two direct readings of the *current* week rather than a four-window blend (§5.1).
2. **λ_D 37.4 → 32.7 deaths/day**, same construction (§6.1).
3. **Ratio path 1.00/1.00/0.995/0.99 → 0.99/0.985/0.98/0.975** (geometric mean 0.9825/week), for both metrics.
4. **Sunday day-equivalents cut: 8.321 → 8.19 (cases), 8.20 → 8.05 (deaths)**, using a recency-weighted Sunday factor over four weeks instead of three (§4.1).
5. **Death:case ratio path 0.520–0.526 → 0.492–0.501**, tracking the collapse of the same-window ratio from 0.521 to 0.486 and the flattening of the cumulative CFR.
6. **Lagged death:case ratio 0.515 → 0.490.**
7. **Case base σ widened ~5.5%** (0.163/0.177/0.192/0.211 → **0.172/0.187/0.203/0.223**), because the 6-week regression s loosened from 0.0611 to 0.0663, the realised level error was −0.100, and 8/13 case outturns now fall outside the central 50% band.
8. **Death σ scaling 1.08 × cases → 1.12 ×**, because the death level error was −0.174 and the death 6-week regression s nearly doubled (0.0600 → 0.1125).
9. **Retained judgements.** Sun–Sat alignment; the 07-22 dump stays in the anchor and out of every forward rate; the 08-05 row stays excluded; all rate statistics are gap-immune cumulative differences; the φ shoulder factor, the right-skew ratio σ_R/σ_L = 1.12 and the between-horizon shrink (ρ ≈ 0.85) are unchanged; **no turning point is imposed beyond what the data show.**

---

## 4. The data window used

**Daily flow, 10-31 → 11-07** (curated GitHub through 11-06, parser for 11-07):

| date | wkday | cases | Δ | deaths | Δ | isolation |
|---|---|---|---|---|---|---|
| 10-31 | Sat | 10467 | — | 5103 | — | 980 |
| 11-01 | Sun | 10532 | +65 | 5126 | +23 | 961 |
| 11-02 | Mon | *(no row — §1.1 note 3)* | — | — | — | — |
| 11-03 | Tue | 10668 | *(+136 over 11-02+11-03)* | 5198 | *(+72 over 11-02+11-03)* | 1056 |
| 11-04 | Wed | 10741 | +73 | 5230 | +32 | 1026 |
| 11-05 | Thu | 10803 | +62 | 5267 | +37 | 1020 |
| 11-06 | Fri | 10878 | +75 | 5302 | +35 | 1016 |
| **11-07** | **Sat** | **10920** | **+42** | **5323** | **+21** | 1010 |

Increment check: cases 65+136+73+62+75+42 = **453** = 10920 − 10467 ✔; deaths 23+72+32+37+35+21 = **220** = 5323 − 5103 ✔.

**Complete Sun–Sat weekly totals** (exact cumulative differences at Saturday endpoints; Saturday values 08-08 4294/1960, 08-15 4945/2325, 08-22 5514/2642, 08-29 6041/2911, 09-05 6604/3175, 09-12 7200/3475, 09-19 7672/3699, 09-26 8067/3901, 10-03 8544/4114, 10-10 8978/4336, 10-17 9455/4561, 10-24 9964/4841, 10-31 10467/5103, **11-07 10920/5323**):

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
| **11-01 → 11-07** | **453** | **0.901** | **220** | **0.840** | **0.486** |

Over twelve week-steps the net case move is 651 → 453: ln(453/651) = ln(0.695853) = −0.362617; /12 = −0.0302181 → e^ = **0.9702/week**. For deaths, 365 → 220: ln(0.602740) = −0.506269; /12 = −0.0421891 → e^ = **0.9587/week**. (The 11-step readings from week 2: cases (453/569)^(1/11) = e^(−0.0207262) = **0.9795**; deaths (220/317)^(1/11) = e^(−0.0332068) = **0.9673**.)

**Trailing-7-day totals**, V(d) − V(d−7), computed only where both endpoints exist:

| ending | 10-31 | 11-01 | 11-03 | 11-04 | 11-05 | 11-06 | 11-07 |
|---|---|---|---|---|---|---|---|
| cases | 503 | 472 | 475 | 467 | 452 | 464 | **453** |
| deaths | 262 | 239 | 238 | 238 | 241 | 244 | **220** |

(e.g. 11-05: 10803 − 10351 = 452 and 5267 − 5026 = 241; 11-07: 10920 − 10467 = 453 and 5323 − 5103 = 220. 11-02 is skipped because the row does not exist.) **The step down is broad-based, not a one-day artefact**: every trailing-7 case reading inside the anchor week sits in 452–475, below the 489–535 band of the previous week. The mean of the six available in-week readings is cases (472+475+467+452+464+453)/6 = 2783/6 = **463.8**, deaths (239+238+238+241+244+220)/6 = 1420/6 = **236.7**. Both exceed the Sun–Sat figure (453 / 220) because the Sun–Sat alignment happens to bracket two unusually low days (Sun 11-01 and Sat 11-07). This pair of readings — the Sun–Sat week and the in-week trailing-7 mean — is what sets the level in §5.1/§6.1.

### 4.1 Day-of-week structure — damped, not abandoned

Four weeks 2026-10-11 … 2026-11-07. Weeks 1–3 are gap-free; week 4 has the 11-02 gap, so Mon and Tue are kept as a pair. The 10-30 death value is now available (§1.1 note 2), so week 3's Fri/Sat deaths separate cleanly this round.

**Cases**, daily increments by weekday:

| weekday | wk1 (10-11) | wk2 (10-18) | wk3 (10-25) | wk4 (11-01) |
|---|---|---|---|---|
| Sun | 88 | 97 | 96 | **65** |
| Mon | 78 | 85 | 81 | *(136 Mon+Tue)* |
| Tue | 68 | 67 | 52 | — |
| Wed | 65 | 61 | 81 | 73 |
| Thu | 71 | 51 | 77 | 62 |
| Fri | 67 | 60 | 63 | 75 |
| Sat | 40 | 88 | 53 | 42 |
| **total** | **477** | **509** | **503** | **453** |

Totals check: wk4 65+136+73+62+75+42 = 453 ✔.

**Sunday-to-week-mean ratios:** 88/(477/7) = 1.2914; 97/(509/7) = 1.3340; 96/(503/7) = 1.3360; **65/(453/7) = 1.0044**. The three-week picture used last round (pooled 1.321) does not survive the fourth week. Recency-weighted mean with weights 0.40 on week 4 and 0.20 on each earlier week: 0.40 × 1.0044 + 0.20 × (1.2914 + 1.3340 + 1.3360) = 0.40176 + 0.79228 = **1.194 → use 1.19**.

Was the low Sunday a spillover into the missing Monday? **Probably not.** The Mon+Tue block is 136 in week 4, against 146, 152, 133 in weeks 1–3 — not elevated; as a share of the week it is 136/453 = 0.300, against 0.306, 0.299, 0.264. Meanwhile Sunday's share collapsed from 0.185/0.191/0.191 to **0.144**. The Sunday peak genuinely weakened; it was not displaced.

**Consequence for the `+1` window.** 2026-11-08 … 2026-11-15 contains **two Sundays** and one each of Mon–Sat. Expected size = (seven weekday factors summing to 7) + (one extra Sunday = 1.19) = **8.19 day-equivalents**, i.e. 2.4% above the naive 8/7 = 1.1429 scaling, against the 4.0% used last round.

**Deaths**, same decomposition (week 3 now complete):

| weekday | wk1 | wk2 | wk3 | wk4 |
|---|---|---|---|---|
| Sun | 45 | 41 | 46 | **23** |
| Mon | 29 | 44 | 41 | *(72 Mon+Tue)* |
| Tue | 31 | 41 | 32 | — |
| Wed | 37 | 40 | 32 | 32 |
| Thu | 32 | 30 | 34 | 37 |
| Fri | 26 | 46 | 32 | 35 |
| Sat | 25 | 38 | 45 | 21 |
| **total** | **225** | **280** | **262** | **220** |

Checks: 45+29+31+37+32+26+25 = 225 ✔; 41+44+41+40+30+46+38 = 280 ✔; 46+41+32+32+34+32+45 = 262 ✔; 23+72+32+37+35+21 = 220 ✔.
Sunday ratios: 45/32.143 = 1.400; 41/40 = 1.025; 46/37.429 = 1.229; **23/31.429 = 0.732**. Recency-weighted (0.40/0.20/0.20/0.20): 0.40 × 0.732 + 0.20 × (1.400 + 1.025 + 1.229) = 0.2928 + 0.7308 = **1.024 → use 1.05** (rounded up a hair, since three of four weeks are above 1). **+1 death window = 8.05 day-equivalents.**

**Why this is not double-counting the trend.** The weekly totals used for λ₀ and λ_D are whole Sun–Sat weeks, day-of-week balanced by construction; the factor applies *only* to the one window that is not a whole number of weeks.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-11-07)

Endpoint-exact windows ending at the anchor (V(11-07) − V(11-07 − k)); whole-week windows (k = 7, 14, 21, 28) are day-of-week balanced.

| k (days) | window | new cases | per day |
|---|---|---|---|
| **28** | 10-11 → 11-07 | 10920 − 8978 = 1942 | **69.36** |
| **21** | 10-18 → 11-07 | 10920 − 9455 = 1465 | **69.76** |
| **14** | 10-25 → 11-07 | 10920 − 9964 = 956 | **68.29** |
| **7** | 11-01 → 11-07 | 10920 − 10467 = 453 | **64.71** |

The recency-weighted blend used in every previous round (0.35/0.30/0.20/0.15 on the 7/14/21/28-day readings) gives 0.35 × 64.71 + 0.30 × 68.29 + 0.20 × 69.76 + 0.15 × 69.36 = 22.6485 + 20.4870 + 13.9520 + 10.4040 = **67.49/day**. **I do not use it this round.** Three of its four windows straddle the step down, so on a step it is biased high by construction — which is exactly the error diagnosed in §3.

**λ₀ = 65.5 cases/day = 458.5/week at 2026-11-07.** Construction: the simple midpoint of the two direct readings of the *current* week —

> Sun–Sat week 453 (64.71/day) and the in-week trailing-7 mean 463.8 (66.26/day) → (453 + 463.8)/2 = **458.4 → 458.5/week = 65.5/day**.

Both inputs are gap-immune differences of observed cumulative endpoints (§4). The trailing-7 mean is included because the Sun–Sat alignment this week happens to bracket the two lowest days (Sun +65, Sat +42) and the six in-week windows all read 452–475; using 453 alone would hard-code that alignment artefact. Cross-check: λ₀ is 1.2% above the last Sun–Sat week and 4.1% below the 14-day reading — i.e. it concedes most of the step but not quite all of it, which is what a mean-reverting innovation process (r₁ = −0.12, below) implies.

### 5.2 Growth: six structural estimates, plus the long trend

All on the Sun–Sat weekly totals. Natural logs used throughout: ln477 = 6.167516, ln434 = 6.073045, ln509 = 6.232448, ln503 = 6.220590, ln453 = 6.115886.

- **6-week log-linear regression** on (477, 434, 477, 509, 503, 453), t = 0…5. Σln = 36.977001, mean = **6.1628335**; Σ(t−2.5)² = 17.5. Deviations +0.004682, −0.089789, +0.004682, +0.069614, +0.057756, −0.046948 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.011705 + 0.134684 − 0.002341 + 0.034807 + 0.086634 − 0.117370 = **+0.124709**; slope = 0.124709/17.5 = **+0.00712623** → **1.0072**/week. *(Last round the same fit read 1.0437; the September dip has rolled out and the new low week has rolled in.)*
- **5-week regression** (434, 477, 509, 503, 453): mean 6.161897; Σ(t−2)² = 10; Σ(t−2)·dev = 0.177704 − 0.005619 + 0 + 0.058693 − 0.092022 = 0.138756; slope +0.0138756 → **1.0140**/week.
- **4-week regression** (477, 509, 503, 453): mean 6.184110; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = 0.024891 − 0.024169 + 0.018240 − 0.102336 = −0.083374; slope −0.0166748 → **0.9835**/week.
- **3-week regression** (509, 503, 453): mean 6.189641; Σ(t−1)·dev = −0.042807 + 0 − 0.073755 = −0.116562; /2 → slope −0.058281 → **0.9434**/week.
- **Fortnight blocks.** 10-11 → 10-24 (14 d): 9964 − 8978 = 986. 10-25 → 11-07 (14 d): 956. Ratio 0.969574; ln = −0.030897; /2 → **0.9847**/week.
- **Three-week blocks.** 09-27 → 10-17 (21 d): 9455 − 8067 = 1388. 10-18 → 11-07 (21 d): 1465. Ratio 1.055476; ln = 0.053991; /3 → **1.0182**/week.
- **Four-week blocks.** 09-13 → 10-10 (28 d): 8978 − 7200 = 1778. 10-11 → 11-07 (28 d): 1942. Ratio 1.092239; ln = 0.088222; /4 → **1.0223**/week.
- **Long endpoint trends.** 12-step **0.9702**/week; 11-step **0.9795**/week.

**Regression residual sd.** Fitted = 6.1628335 + 0.00712623(t − 2.5); residuals +0.022498, −0.079100, +0.008245, +0.066051, +0.047067, −0.064764 (Σ ≈ 0 ✔); Σr² = 0.000506 + 0.006257 + 0.000068 + 0.004363 + 0.002215 + 0.004194 = **0.017603**; /4 = 0.00440075 → **s = 0.0663/week** (0.0611 last round — the fit loosened, as a step would do). Slope SE = 0.0663/√17.5 = 0.0663/4.18330 = **0.015849**; t₄ = 2.776 → ±0.043997 → slope CI [−0.036871, +0.051123] → **weekly-ratio 95% CI [0.9638, 1.0525]**, which now comfortably straddles 1.0 (last round it marginally excluded it).

**Noise structure.** The twelve week-to-week log changes are −0.134604, −0.076680, +0.066078, +0.056961, −0.233262, −0.178093, +0.188631, −0.094473, +0.094473, +0.064932, −0.011858, **−0.104699**. Mean = −0.362619/12 = **−0.0302183** (= the 12-step trend 0.9702 ✔). Σ of squared deviations from the mean = **0.175532**; /11 → **innovation sd = 0.1263 per week**. Lag-1 autocovariance = −0.021096/11 = −0.0019178; variance 0.0159575 → **r₁ = −0.120**. Mild mean reversion persists, essentially unchanged, so the newest (−10%) week is shrunk toward a longer average rather than extrapolated.

**Synthesis.** Six structurally distinct estimates: 6-week fit 1.0072, 4-week fit 0.9835, 3-week fit 0.9434, fortnight blocks 0.9847, 3-week blocks 1.0182, 4-week blocks 1.0223. Simple mean = 5.95914/6 = **0.9932**; log-sd of the six = **0.0299**. Long trends **0.9702** (12-step) / **0.9795** (11-step). Momentum 453/503 = **0.9006**.

**Central call: 0.99 / 0.985 / 0.98 / 0.975 per week** (product 0.931756; geometric mean **0.9825**/week). Three judgement calls, each named:

1. **The centre is the geometric midpoint of the structural mean and the long trend.** √(0.9932 × 0.9702) = √0.963643 = **0.9817**; with the 11-step trend √(0.9932 × 0.9795) = √0.972839 = **0.9863**. The published geometric mean of 0.9825 sits between them. **Why not take momentum (0.9006) at face value?** Because it is one draw from a series with innovation sd 0.1263 and lag-1 autocorrelation −0.120, the exact configuration in which a single large innovation is expected to partly revert. Compounding 0.9006 for four weeks (baseline B2, §5.5) reaches 298 cases/week — below every week since mid-July — on the strength of one observation.
2. **Why not flat, as last round?** Because the structural mean has fallen from 1.0365 to 0.9932, the 6-week fit from 1.0437 to 1.0072, the 4-week fit is now below 1, both long trends are below 1, and the trailing-7 trace stepped bodily out of its previous band (§4). Holding flat would now be the stubborn call. The published path is a *damped* continuation: it gives up 1.75%/week, about one-fifth of the observed one-week move.
3. **Mild steepening across horizons (0.99 → 0.975) rather than a constant ratio.** The late-October death step is unwinding and the case plateau has broken; where a sustained decline begins, weekly ratios typically fall further before they stabilise. The steepening is small (the +4 ratio is 1.5 points below the +1 ratio) and strictly inside the slope CI. **No floor, end date, re-acceleration or epidemic end is imposed.**

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak (§1). I therefore cannot attribute the break in the case plateau — or the sharper fall in deaths — to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the level, the ratio path and the death:case ratio, and attributes it to nothing.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — a flat high plateau; it did *not* fall with the counts.** Weekly means (Sun–Sat): 10-18 … 10-24 = 7254/7 = **1036.3**; 10-25 … 10-31 = (999 + 936 + 1052 + 1101 + 1002 + 980)/6 = 6070/6 = **1011.7** (10-25 blank); 11-01 … 11-07 = (961 + 1056 + 1026 + 1020 + 1016 + 1010)/6 = 6089/6 = **1014.8** (11-02 absent). Occupancy is unchanged week on week and still at the highest sustained level of the outbreak. Suspects enter isolation before being confirmed, discharged or dying, so **this is the single strongest argument against projecting the full −10% forward**: the pipeline that generates confirmations is not emptying. It is the main reason the central path concedes only 1.75%/week.

**`national_cumulative_recovered_cases`:** Sun–Sat weekly 10-18 → 10-24 = 2670 − 2530 = **140**; 10-25 → 10-31 = 2824 − 2670 = **154**; 11-01 → 11-07 = 2940 − 2824 = **116**. Recoveries lag confirmation by ~2–3 weeks, so this reflects mid-October incidence, not the forecast window. The only forecast quantity derived from it is the resolved-outcome ratio in §6.3.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **95 days stale**. An unresolved investigation pool of that size against 10920 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, latest 2026-10-05 — unchanged for five rounds. The anchor day comes from the parser (SitRep N°177), and the parser produced an impossible death value as recently as 10-30 (now overridden). Both are width arguments, not level arguments (§7.2).

### 5.4 Central path for cases

λ₀ = **65.5 cases/day** at 11-07; window ratios 0.99 (+1), 0.985 (+2), 0.98 (+3), 0.975 (+4) applied cumulatively to the mean daily rate of each window; the +1 window is costed at **8.19 day-equivalents** (§4.1) and +2…+4 at 7 each.

- daily rate +1 = 65.5 × 0.990 = **64.845**; **+1 (8 days, 11-08 … 11-15, two Sundays):** 64.845 × 8.19 = 531.08 → **531**
- daily rate +2 = 64.845 × 0.985 = **63.872**; **+2 (7 days, 11-16 … 11-22):** 63.872 × 7 = 447.10 → **447**
- daily rate +3 = 63.872 × 0.980 = **62.595**; **+3 (7 days, 11-23 … 11-29):** 62.595 × 7 = 438.17 → **438**
- daily rate +4 = 62.595 × 0.975 = **61.030**; **+4 (7 days, 11-30 … 12-06):** 61.030 × 7 = 427.21 → **427**

**Case medians (new): 531 / 447 / 438 / 427.** Total over the 29 days = **1843** (mean 63.55/day).
**Case medians (cumulative):** 10920 + 531 = **11451** → **11898** → **12336** → **12763**.

Cross-checks. The +1 median of 531 over 8 days is 66.4/day; its **weekly equivalent is 531 × 7/8.19 = 453.9**, i.e. essentially identical to the last observed week (453) and just below the in-week trailing-7 mean (464). The whole 29-day path implies a fall from 453/week to 427/week — a 5.7% decline over four weeks, against a one-week observed move of −10%.

**Scenario bracket over the 29-day horizon:**

| scenario | new cases | cumulative at 12-06 |
|---|---|---|
| re-acceleration at the 4-week-block ratio 1.0223/week from λ₀ | ≈ 1963 | ≈ 12883 |
| flat at λ₀ = 65.5/day (DOW-weighted) | 1912 | 12832 |
| **this forecast (0.99/0.985/0.98/0.975)** | **1843** | **12763** |
| decline at the 11-step trend 0.9795/week | ≈ 1832 | ≈ 12752 |
| decline at the 12-step trend 0.9702/week | ≈ 1800 | ≈ 12720 |
| momentum 0.9006/week compounded | ≈ 1538 | ≈ 12458 |

The median sits between the two long-trend continuations and "flat at λ₀" — closer to the long trends, as intended.

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone, on the Sun–Sat grid. **Each baseline's +1 value is multiplied by the naive 8/7 = 1.142857**, the convention my day-of-week weighting replaces.

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 12-06 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (453) | 518 | 453 | 453 | 453 | 1877 | 12797 |
| **B2** last week-on-week ratio (0.9006) continued from 453 | 466 | 367 | 331 | 298 | 1462 | 12382 |
| **B3** 6-week log-linear fit continued (fitted 483.3 at t = 5, × 1.0072/wk) | 556 | 490 | 494 | 497 | 2037 | 12957 |
| **B4** 4-week mean held constant (1942/4 = 485.5) | 555 | 486 | 486 | 486 | 2013 | 12933 |
| **this forecast** | **531** | **447** | **438** | **427** | **1843** | **12763** |

B3 arithmetic: fitted at t = 5 is e^(6.1628335 + 0.00712623 × 2.5) = e^6.180650 = 483.3; one week on, 483.3 × 1.00715 = 486.8, × 8/7 = 556.3; then × 1.00715 successively → 490.3, 493.8, 497.3.

Why the published path should beat all four:

- **B1 is the strongest baseline and I sit 1.8% below its total.** Its specific defects: (i) its level is a single Sun–Sat week whose alignment brackets the two lowest days of the week, while λ₀ averages that week with the six in-week trailing-7 readings, roughly halving the level variance; (ii) its +1 uses the naive 8/7 and therefore *under*-weights a two-Sunday window (518 against my 531 — note the sign has flipped versus last round, because B1's level is now the low one); (iii) it holds flat for 29 days while both long trends (0.970/0.980), the 4-week fit (0.984) and the fortnight blocks (0.985) sit below 1.
- **B2** compounds a one-week ratio of 0.9006 whose log standard error is ~0.126; with r₁ = −0.120 the newest innovation is more likely to partly revert than to persist. Its +4 week of 298 would be the lowest since mid-July, which nothing except that single week supports — and isolation occupancy (§5.3) flatly contradicts it.
- **B3** is now nearly flat in slope (1.0072) but anchored on a *fitted* 483/week that averages in the pre-step weeks; it concedes essentially none of the step and ends 194 cases above my path.
- **B4** is worse still: 485.5/week ignores that the last two weeks ran 478/week and the last one 453.
- The published forecast is additionally **probabilistic**: all four baselines are points. The interval construction (§7) has contained the outturn in the 90% band fourteen rounds running, and the case median has averaged the 48.8th percentile over thirteen scored rounds.

The same four baselines for deaths are in §6.4.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

### 6.1 Level at the anchor

Windows ending 11-07 (all whole-week, DOW-balanced):

| k | window | new deaths | per day |
|---|---|---|---|
| **28** | 10-11 → 11-07 | 5323 − 4336 = 987 | **35.25** |
| **21** | 10-18 → 11-07 | 5323 − 4561 = 762 | **36.29** |
| **14** | 10-25 → 11-07 | 5323 − 4841 = 482 | **34.43** |
| **7** | 11-01 → 11-07 | 5323 − 5103 = 220 | **31.43** |

The recency-weighted blend would give 0.35 × 31.43 + 0.30 × 34.43 + 0.20 × 36.29 + 0.15 × 35.25 = 11.0005 + 10.3290 + 7.2580 + 5.2875 = **33.88/day**. As with cases, it is rejected for straddling the step.

**λ_D = 32.7 deaths/day = 228.9/week.** Construction, the same two-reading midpoint as cases:

> Sun–Sat week 220 (31.43/day) and the in-week trailing-7 mean 236.7 (33.81/day) → (220 + 236.7)/2 = **228.4 → 228.9/week = 32.7/day**.

Internal cross-check: λ_D/λ₀ = 32.7/65.5 = **0.4992**, which sits between the 7-day same-window death:case ratio (0.486) and the 14-day (0.504) — consistent by construction with §6.3, not an independent coincidence, but it confirms the two levels are mutually coherent.

### 6.2 Death growth

Logs used: ln213 = 5.361292, ln222 = 5.402677, ln225 = 5.416100, ln280 = 5.634790, ln262 = 5.568345, ln220 = 5.393627.

- **6-week log-linear regression** on (213, 222, 225, 280, 262, 220): Σ = 32.776831, mean **5.4628052**. Deviations −0.101513, −0.060128, −0.046705, +0.171985, +0.105540, −0.069178 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.253783 + 0.090192 + 0.023353 + 0.085993 + 0.158310 − 0.172945 = **+0.438686**; slope = 0.438686/17.5 = **+0.0250678** → **1.0254**/week. Residuals −0.038843, −0.022526, −0.034171, +0.159451, +0.067938, −0.131848; Σr² = **0.050609**; /4 → **s = 0.1125/week** (0.0600 last round — the fit nearly doubled in looseness); slope SE = 0.1125/4.18330 = 0.026894, t₄ = 2.776 → ±0.074658 → ratio CI **[0.9517, 1.1049]**.
- **4-week regression** (225, 280, 262, 220): mean 5.5032155; Σ(t−1.5)·dev = 0.130674 − 0.065788 + 0.032565 − 0.164384 = −0.066933; /5 → slope −0.0133866 → **0.9867**/week.
- **3-week regression** (280, 262, 220): mean 5.532254; Σ(t−1)·dev = −0.102536 + 0 − 0.138627 = −0.241163; /2 → slope −0.1205815 → **0.8864**/week.
- **Fortnight blocks.** 10-11 → 10-24: 4841 − 4336 = 505. 10-25 → 11-07: 482. Ratio 0.954455; ln = −0.046611; /2 → **0.9770**/week.
- **Three-week blocks.** 09-27 → 10-17: 4561 − 3901 = 660. 10-18 → 11-07: 762. Ratio 1.154545; ln = 0.143701; /3 → **1.0491**/week.
- **Four-week blocks.** 09-13 → 10-10: 4336 − 3475 = 861. 10-11 → 11-07: 987. Ratio 1.146341; ln = 0.136569; /4 → **1.0347**/week.
- **Long endpoint trends.** 12-step **0.9587**/week; 11-step **0.9673**/week.
- **Innovation sd.** The twelve weekly log changes are −0.140996, −0.164191, −0.018763, +0.127833, −0.292136, −0.103379, +0.053025, +0.041387, +0.013424, +0.218690, −0.066444, **−0.174674**; mean −0.0421856; Σ of squared deviations = 0.225661, /11 → **sd = 0.1432/week** (vs 0.1263 for cases; ratio **1.134**).

Six-estimate structural mean = (1.0254 + 0.9867 + 0.8864 + 0.9770 + 1.0491 + 1.0347)/6 = 5.95925/6 = **0.9932**; log-sd of the six = **0.0615** (vs 0.0299 for cases — the death estimates disagree far more).

**Ratio path used for deaths: the same 0.99 / 0.985 / 0.98 / 0.975 as cases.** Named as a judgement call. The structural means coincide almost exactly (0.9932 for both), which is the primary justification. Where they differ, deaths argue for *more* decline, not less: long trends 0.959/0.967 against 0.970/0.980 for cases, and momentum 0.840 against 0.901. Geometric midpoints for deaths: √(0.9932 × 0.9587) = √0.952190 = **0.9758**; √(0.9932 × 0.9673) = **0.9801**. The published 0.9825 geometric mean sits just above both, which is the deliberately conservative side given that the case series — the upstream driver — is falling more slowly. The death-specific excess volatility enters the **width** instead (§7.2, deaths σ = 1.12 × cases).

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 4841/9964 = 0.4859 (10-24) · 5103/10467 = 0.4876 (10-31) · **5323/10920 = 0.4875 (11-07)**. After rising ~0.0017/week since mid-October, it has **stopped rising** — the first flat reading of the autumn, consistent with deaths falling faster than cases.

**Same-window death:case ratio (Sun–Sat weeks):** 0.561, 0.557, 0.510, 0.469, 0.503, 0.475, 0.511, 0.447, 0.512, 0.472, 0.550, 0.521, **0.486**. Aggregates ending at the anchor: 7-day 220/453 = **0.486**; 14-day 482/956 = **0.504**; 21-day 762/1465 = **0.520**; 28-day 987/1942 = **0.508**.

Forward point estimate: the simple average of the four aggregates is (0.486 + 0.504 + 0.520 + 0.508)/4 = 2.018/4 = **0.5045**; the λ_D/λ₀ check gives **0.4992**. I set the drifting ratio at **0.492 / 0.495 / 0.498 / 0.501**, starting just above the newest 7-day reading and rising very gently, because (i) the longer aggregates are all above it, (ii) in a decline the contemporaneous ratio is mechanically pushed *up* by the case-to-death lag (this week's deaths draw on last week's larger case pool), and (iii) the one-week drop from 0.521 to 0.486 is itself a single noisy observation. Working band [0.42, 0.57].

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.487, 0.473, 0.501, 0.533, 0.376, 0.428, 0.539, 0.465, 0.518, 0.587, 0.515, **220/503 = 0.437**. Mean of twelve = 5.8594/12 = **0.4883**; last three 0.587, 0.515, 0.437 → mean 0.513. Use **0.490** and down-weight it: the lagged series remains far noisier (range 0.376–0.587) than the same-window series (0.447–0.561), which says reported deaths in this series behave close to contemporaneously with confirmations.

**Resolved-outcome CFR (at the anchor):** 5323/(5323 + 2940) = 5323/8263 = **0.6442**. **Unresolved confirmed pool at 11-07 = 10920 − 5323 − 2940 = 2657 cases**, which at that eventual ratio alone owes **≈ 1711 further deaths** (2657 × 0.6442 = 1711.6). This is the capacity argument that keeps the lower bound on deaths well above zero: weekly reported deaths are not supplied only by weekly new confirmations, and a large reservoir of already-confirmed cases still has outcomes pending.

### 6.4 Central path for deaths — three methods, then a blend

- *(A) Same-window ratio, drifting 0.492 → 0.501, applied to the case medians.* 531 × 0.492 = **261.25**; 447 × 0.495 = **221.27**; 438 × 0.498 = **218.12**; 427 × 0.501 = **213.93**. Total = 261.25 + 221.27 + 218.12 + 213.93 = **914.6**.
- *(B) Direct death-series extrapolation* from λ_D = 32.7/day with the shared ratio path and the death DOW weight of 8.05 at +1. Daily rates 32.373, 31.887, 31.249, 30.468. +1 = 32.373 × 8.05 = **260.60**; +2 = 31.887 × 7 = **223.21**; +3 = 31.249 × 7 = **218.74**; +4 = 30.468 × 7 = **213.28**. Total **915.8**.
- *(C) Lagged ratio 0.490 on the case path shifted back one window.* +1 ← the 8-day case window one week earlier (11-01 … 11-08) = 453 observed + one Sunday at the current rate (64.845 × 1.19 ≈ 77) ≈ **530** → 259.7; +2 ← the +1 window's weekly equivalent 454 → 222.5; +3 ← the +2 case median 447 → 219.0; +4 ← the +3 case median 438 → 214.6. Total **915.8**.

The three bracket 914.6–915.8 — unusually tight, because this round all three are anchored on the same ~0.49 ratio. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment here):

+1 = (261.25 + 260.60 + 0.5 × 259.70)/2.5 = (261.25 + 260.60 + 129.85)/2.5 = 651.70/2.5 = **260.68 → 261**
+2 = (221.27 + 223.21 + 0.5 × 222.50)/2.5 = (221.27 + 223.21 + 111.25)/2.5 = 555.73/2.5 = **222.29 → 222**
+3 = (218.12 + 218.74 + 0.5 × 219.00)/2.5 = (218.12 + 218.74 + 109.50)/2.5 = 546.36/2.5 = **218.54 → 219**
+4 = (213.93 + 213.28 + 0.5 × 214.60)/2.5 = (213.93 + 213.28 + 107.30)/2.5 = 534.51/2.5 = **213.80 → 214**

**Death medians (new): 261 / 222 / 219 / 214** (total **916**). **Cumulative:** 5323 → **5584** → **5806** → **6025** → **6239**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 8 (8.05 d-equiv) | **261** | 32.6 | 5584 | 261/531 = 0.4915 | 5584/11451 = 0.4877 |
| +2 | 7 | **222** | 31.7 | 5806 | 222/447 = 0.4966 | 5806/11898 = 0.4880 |
| +3 | 7 | **219** | 31.3 | 6025 | 219/438 = 0.5000 | 6025/12336 = 0.4884 |
| +4 | 7 | **214** | 30.6 | 6239 | 214/427 = 0.5012 | 6239/12763 = 0.4888 |

Implied same-window ratios 0.492–0.501 sit between the 7-day aggregate (0.486) and the 14/28-day (0.504/0.508). Implied cumulative CFR drifts from 0.4875 at the anchor to 0.4888 (+0.0003/week, matching the observed flattening) and stays far below the 0.6442 resolved-outcome ratio.

**Floor sanity:** the +1 median needs 32.6 deaths/day, against 31.43 over the last complete week, 34.43 over 14 days, 36.29 over 21 and 35.25 over 28 — i.e. "hold roughly the current level, concede a little". **Capacity sanity:** the whole 29-day median death total (916) is comfortably under the ~1711 owed by the unresolved pool alone (§6.3), so no path here requires newly reported cases to die.

**Death baselines**, with the +1 scaled by the naive × 8/7:

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 12-06 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (220) | 251 | 220 | 220 | 220 | 911 | 6234 |
| **B2** last week-on-week ratio (0.8397) continued from 220 | 211 | 155 | 130 | 109 | 605 | 5928 |
| **B3** 6-week fit continued (fitted 251.0 at t = 5, × 1.0254/wk) | 294 | 264 | 271 | 277 | 1106 | 6429 |
| **B4** 4-week mean held constant (987/4 = 246.75) | 282 | 247 | 247 | 247 | 1023 | 6346 |
| **this forecast** | **261** | **222** | **219** | **214** | **916** | **6239** |

**B2** compounds a single −16% week to 109 deaths/week — less than half the lowest week this outbreak has produced (202) — on one observation from a series with innovation sd 0.143. **B3** continues a +2.5%/week slope whose own CI is [0.952, 1.105] and whose fitted level (251/week) ignores the step entirely. **B4** averages in two pre-step weeks and over-states the current level by 12%. **B1** is again the strongest and my total is within 0.5% of it; the differences are the +1 Sunday weighting (+10 deaths), a level drawn from seven readings rather than one, and the mild late fade.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is after a step (realised level log errors have run +0.062, +0.099, +0.003, +0.041, **−0.100** for cases) and how fast the decline actually runs (case structural estimates span 0.943–1.022; regression CI [0.964, 1.053]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the window-specific component is large (innovation sd 0.126 cases / 0.143 deaths) and, per §5.2, is *negatively* autocorrelated at lag 1 (r₁ = −0.120), which argues against ρ = 1.

The practical consequence, stated explicitly: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = **1.000000**, √3.7/2 = **0.961769**, √8.1/3 = **0.948683**, √14.2/4 = **0.942072** for h = 1…4. Per-window one-sd spreads are close to equal (cases 531 × 0.172 = 91.3, 447 × 0.187 = 83.6, 438 × 0.203 = 88.9, 427 × 0.223 = 95.2; deaths 50.4, 46.4, 49.7, 53.5), so those four factors are used directly.

Worked example (cases, lo90): per-window deviations from the median are −125, −113, −119, −125; running sums −125, −238, −357, −482; shrunk by 1.000000/0.961769/0.948683/0.942072 → −125, −228.90 → −229, −338.68 → −339, −454.08 → −454; subtracted from the median cumulatives 11451, 11898, 12336, 12763 → **11326, 11669, 11997, 12309**. Every cumulative cell in the CSV is built this way (running sum of deviations, shrunk, rounded to the nearest integer, then applied to the median cumulative).

Worked example (deaths, hi90): deviations +104, +97, +106, +117; running sums +104, +201, +307, +424; shrunk → +104, +193, +291, +399; added to 5584, 5806, 6025, 6239 → **5688, 5999, 6316, 6638**.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations:

- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0663, n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (t = 2.5) to each horizon's window end: 11-15 is 8/7 week past t = 5, so k = 5 + 1.1429 − 2.5 = 3.6429, then 4.6429, 5.6429, 6.6429. √-factors √1.924993 = 1.387441, √2.398467 = 1.548699, √2.986227 = 1.728071, √3.688273 = 1.920488 → **0.0920, 0.1027, 0.1146, 0.1273**.
- *Variance decomposition.* Window-specific noise **0.135** (above the 12-point estimate 0.1263, for estimation error; reduced to 0.130 at +1 because that window averages 8 days rather than 7); λ₀ level uncertainty **0.080** (realised case level log errors +0.062, +0.099, +0.003, +0.041, −0.100 → rms = √(0.025335/5) = 0.0712, rounded **up** because the level has just been re-based across a step and is less certain than usual); trend uncertainty **0.030/week** (between the slope SE 0.0158 and the 0.0299 log-sd of the six structural estimates) × weeks from anchor to window mid-point (0.643, 1.714, 2.714, 3.714) = 0.0193, 0.0514, 0.0814, 0.1114. Root-sum-square → √(0.016900 + 0.006400 + 0.000373) = **0.1539**; √(0.018225 + 0.006400 + 0.002642) = **0.1651**; **0.1768**; **0.1924**.

Midpoints 0.1230, 0.1339, 0.1457, 0.1599. I publish **cases base σ = 0.172 / 0.187 / 0.203 / 0.223**, i.e. ~1.40 × the two routes' midpoint — exactly the same multiple of the midpoint that last round used, so the widening versus last round (0.163/0.177/0.192/0.211, a ~5.5% increase) comes entirely from the inputs having loosened, not from a changed rule. The reasons not to cut to the midpoints are unchanged and now stronger: (i) s is a six-point, four-df estimate that has moved 0.1405 → 0.1384 → 0.0863 → 0.0611 → 0.0663 across five rounds, so neither its tightness nor its looseness is credible; (ii) the anchor day is parser output; (iii) the parser produced a flatly impossible death value as recently as 10-30; (iv) the series has just demonstrated that it can move 10–16% in a week, in both directions within six weeks. The direction of the change (wider, not narrower) rests on **8 of 13 case outturns now falling outside the central 50% band** against a nominal 6.5, and on the largest level error of the series.

**Base σ for deaths = 1.12 × cases: 0.193 / 0.209 / 0.227 / 0.250.** The multiplier rises from 1.08 because:

- the realised death level error was **−0.174 in logs**, the largest of the series (prior rounds +0.219, −0.002), so the level-uncertainty term has grown, not shrunk;
- the death 6-week regression s nearly doubled, 0.0600 → **0.1125**, and its slope CI [0.9517, 1.1049] is roughly twice as wide as the case CI;
- the six death structural estimates disagree far more than the case ones (log-sd 0.0615 vs 0.0299) and the weekly innovation sd remains higher (0.1432 vs 0.1263, ratio 1.134).
- Cross-check: route 1 for deaths (s = 0.1125) gives 0.1561/0.1742/0.1944/0.2161 and route 2 (window noise 0.145/0.150, level uncertainty 0.105, trend 0.035/week) gives √(0.021025 + 0.011025 + 0.000506) = 0.1804, 0.1927, 0.2063, 0.2246. The published 0.193–0.250 sits at or just above the higher of the two at every horizon, which is the appropriate treatment of a series that has produced +24%, −6% and −16% weeks in succession.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12):

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.162540 | 0.181976 | 0.182385 | 0.204194 |
| +2 | 0.176715 | 0.197846 | 0.197505 | 0.221122 |
| +3 | 0.191835 | 0.214774 | 0.214515 | 0.240166 |
| +4 | 0.210735 | 0.235934 | 0.236250 | 0.264500 |

Why these, and why they grow:

1. **Trend direction is genuinely two-sided.** The case slope CI [0.9638, 1.0525] straddles 1.0; three of six structural estimates are above 1 and three below; isolation occupancy is flat at an outbreak high while the counts fell. Whether the step is the start of a decline or a one-week dip is the central open question, and it is not resolvable from one week.
2. **Both tails are open.** Upside: the 95-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five entries in `outdated_INSP_reports.csv`); isolation occupancy at an outbreak-high plateau; the 3- and 4-week block estimates still above 1; r₁ = −0.120 implying a rebound is more likely than a repeat. Downside: the step itself; both long trends below 1 for both metrics; momentum 0.901/0.840. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon.** Case `new` 90% widths run 310 → 285 → 305 → 327 in absolute counts; the +1 figure exceeds +2 only because its window is 8 days. **As a fraction of the median the sequence is strictly increasing: 0.584 → 0.638 → 0.696 → 0.766.** Death `new` 90% widths: 172 → 159 → 171 → 186; as fractions 0.659 → 0.716 → 0.781 → 0.869, likewise strictly increasing.

Worked example (+1 cases, median 531, σ_L = 0.162540, σ_R = 0.181976): lo90 = 531 × e^(−1.6449 × 0.162540) = 531 × e^(−0.267362) = 531 × 0.765396 = 406.4 → **406**; lo50 = 531 × e^(−0.762185 × 0.162540) = 531 × e^(−0.123884) = 531 × 0.883483 = 469.1 → **469**; hi50 = 531 × e^(+0.762185 × 0.181976) = 531 × e^(0.138699) = 531 × 1.148778 = 610.0 → **610**; hi90 = 531 × e^(1.6449 × 0.181976) = 531 × e^(0.299311) = 531 × 1.348929 = 716.3 → **716**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

Worked example (+1 deaths, median 261, σ_L = 0.182385, σ_R = 0.204194): lo90 = 261 × e^(−0.299984) = 261 × 0.740830 = 193.4 → **193**; median 261; hi90 = 261 × e^(0.335879) = 261 × 1.399169 = 365.2 → **365**.

### 7.3 Reading the bounds

- **+1 cases lo90 = 406** over 8 days = 50.8/day (weekly equivalent 347), 0.78 of λ₀ — below every weekly total this outbreak has produced since early July. The "the step is the start of a steep decline" corner.
- **+1 cases hi90 = 716** over 8 days = 89.5/day (weekly equivalent 612), +36% on λ₀ and above every week since mid-August — the backlog-release / report-revision / "the step was a reporting dip" corner, which r₁ = −0.120 and flat isolation occupancy both make live.
- **+4 cases lo90 = 302/week = 43.1/day**, −34% on λ₀: a sustained ≈0.90/week decline for four straight weeks, i.e. momentum sustained.
- **+4 cases hi90 = 629/week = 89.9/day**, +37% on λ₀, above every week since mid-August.
- **+1 deaths lo90 = 193** over 8 days = 24.1/day — below every multi-day death rate since early July, but above the lowest single days (+19 on 09-25, +21 on 10-10 and on 11-07). A genuine floor, kept well above zero by the ~1711 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 331/week = 47.3/day**, +45% on λ_D — the "deaths resume the late-October trajectory" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 6638 / hi90 cases 13465 = 0.4930; median 6239/12763 = 0.4888; lo90 5990/12309 = 0.4866. All near the ~0.49–0.50 incremental ratio blended with the 0.4875 anchor CFR, and far below the 0.6442 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 6638 − 5323 = **1315**, against ~1711 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 310, 285, 305, 327 · 50%: 141, 129, 138, 147
- cases cumulative — 90%: 310, 572, 854, 1156 · 50%: 141, 259, 387, 523
- deaths new — 90%: 172, 159, 171, 186 · 50%: 78, 72, 77, 83
- deaths cumulative — 90%: 172, 318, 476, 648 · 50%: 78, 145, 215, 292

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms purely because the +1 window is 8 days; per day and as a fraction of the median they increase monotonically (§7.2 point 3). The +4 cumulative 90% width for cases (1156) is below the arithmetic sum of the four `new` 90% widths (1227), as the ρ = 0.85 shrink requires.

Comparison with last round, like for like: +1 cases `new` 90% width moves 328 → 310 (both 8-day windows), but relative to a smaller median it is 0.551 → 0.584 of the median, a 6% relative *widening*; +4 cases `new` 90% width moves 357 → 327 in counts but 0.724 → 0.766 of the median. +1 deaths `new` 90% width moves 184 → 172 in counts and 0.597 → 0.659 of the median — the deliberate consequence of the σ-scaling step up from 1.08× to 1.12× plus the 5.5% case widening.

---

## 8. Key assumptions and limitations

1. **The central case path is a damped continuation of a newly-begun decline: weekly ratios 0.99 / 0.985 / 0.98 / 0.975** (geometric mean 0.9825). Evidence: Sun–Sat weekly case totals 651, 569, 527, 563, 596, 472, 395, 477, 434, 477, 509, 503, **453**; long endpoint trends 0.9702 (12-step) / 0.9795 (11-step); a 6-week log-linear fit of 1.0072 with 95% CI [0.9638, 1.0525]; 4-week fit 0.9835, 3-week fit 0.9434, fortnight blocks 0.9847, 3-week blocks 1.0182, 4-week blocks 1.0223; six-estimate structural mean **0.9932**. The geometric midpoints of the structural mean with the two long trends are 0.9817 and 0.9863, bracketing the published 0.9825. Momentum (0.9006) is deliberately **not** extrapolated.
2. **λ₀ = 65.5 cases/day and λ_D = 32.7 deaths/day at 2026-11-07**, each the midpoint of the Sun–Sat anchor week and the mean of the six in-week trailing-7-day readings: cases (64.71 + 66.26)/2 = 65.49; deaths (31.43 + 33.81)/2 = 32.62. **The four-window recency-weighted blend used in every previous round was abandoned this round** because three of its four windows straddle the step down; it would have given 67.49 and 33.88/day, and the identical construction over-called by 0.100 (cases) and 0.174 (deaths) in logs last round.
3. **The `+1` bridging window is costed at 8.19 (cases) / 8.05 (deaths) day-equivalents, not 8 and not last round's 8.321/8.20.** 2026-11-08 … 2026-11-15 contains two Sundays. Sunday-to-week-mean ratios over the last four weeks are 1.291, 1.334, 1.336, **1.004** for cases and 1.400, 1.025, 1.229, **0.732** for deaths; recency-weighted (0.40 on the newest week) these give 1.194 and 1.024, rounded to 1.19 and 1.05. **This is the judgement most likely to be wrong**, in either direction: the effect was strongly present for three weeks and absent in the fourth, and I cannot tell from the repository whether the fourth week reflects a durable change in the reporting calendar or noise. The damped factor is a deliberate compromise between the two readings.
4. **2026-11-02 has no row.** It is never used as a rate endpoint; the 11-02/11-03 pair is read as a two-day block; no value is interpolated. Because every weekly figure is a Saturday-endpoint cumulative difference, the gap biases nothing. Whether the missing report redistributed Sunday 11-01's volume was tested (§4.1) and the Mon+Tue block shows no sign of it, but this cannot be settled from the repository.
5. **The prior round scored ≈21st–25th percentile on cases and ≈12th on deaths** (prior +1 target 2026-11-08, 7/8 days observed; observed 11-01 … 11-07 cases 453, deaths 220). Inside the 90% band for the fourteenth round running; deaths outside the central 50% band. **What changed:** λ₀ 71.5 → 65.5 and λ_D 37.4 → 32.7 with a new construction; ratio path 1.00/1.00/0.995/0.99 → 0.99/0.985/0.98/0.975; Sunday day-equivalents 8.321/8.20 → 8.19/8.05; death:case ratio 0.520–0.526 → 0.492–0.501; lagged ratio 0.515 → 0.490; case σ widened 5.5%; death σ scaling 1.08× → 1.12×. The Sun–Sat alignment, φ, skew, ρ and the three-method death blend are unchanged.
6. **The anti-whipsaw rule is retained.** The weekly case log-innovations have lag-1 autocorrelation **r₁ = −0.120** (twelve observations), so a dip tends to be followed by a rebound. I therefore do not extrapolate the −10% week. This rests on twelve data points and could itself be noise; it is applied only to keep λ₀ slightly above the latest week, to reject momentum as the ratio, and to keep the upper tail open — not to impose an oscillation on the path.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.492 → 0.501 on the case medians → 914.6; (B) direct death-series extrapolation at λ_D = 32.7/day → 915.8; (C) the 1-week-lagged ratio 0.490 on the case path shifted back one window → 915.8. Weighted 1/1/0.5 → **261 / 222 / 219 / 214**.
8. **The same-window death:case ratio has fallen back to ~0.49 and the cumulative CFR has stopped rising** (0.4859 → 0.4876 → 0.4875). The forecast sits on 0.4915–0.5012. Weekly deaths are not capped by weekly new cases: **2657 confirmed cases were unresolved at 11-07, owing ≈ 1711 further deaths** at the observed 0.6442 resolved-outcome ratio — well above the 916 the whole 29-day median path requires.
9. **Data quality is slightly better than last round and is priced into width, not level.** The curated GitHub CSVs now reach 2026-11-06 (10878 / 5302) with `downloaded_this_run: true`; only 11-07 (10920 / 5323) comes from the INSP SitRep parser (SitRep N°177). The previously impossible 10-30 death value is resolved to 5058 via `github_retained`. The 10-07/10-08 rows remain blank; 10-03 and 11-02 have no rows at all. **No value was interpolated across any gap**; every rate is a gap-immune difference of two observed cumulative endpoints.
10. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (1156 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1227) but far wider than a single window's.
11. **The +1 window is 8 days** (2026-11-08 … 2026-11-15) because the anchor is a Saturday; +2/+3/+4 are clean 7-day Mon–Sun weeks. `days_from_anchor` = 8 / 15 / 22 / 29. Every baseline comparison in §5.5 and §6.4 rescales its +1 value by the naive 8/7; my forecast uses the damped day-of-week weighting instead, and the difference between the two is stated explicitly.
12. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) whether the step down is a true turn in transmission, a change in testing/reporting throughput, or a one-week dip; (b) why the Sunday reporting peak weakened in the anchor week; (c) why 2026-11-02 has no report; (d) anything about suspected cases or the investigation pool after 2026-08-04; (e) whether the faster fall in deaths than cases reflects fatality, cohort timing, or reconciliation.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-11-08 … 2026-11-15) and clean **7-day** weeks at +2/+3/+4 (11-16…11-22, 11-23…11-29, 11-30…12-06); `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 311. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 10920 + (406, 428, 443, 457, 469, 481, 493, 506, 518, 531, 546, 561, 576, 593, 610, 628, 650, 677, 716) = (11326, 11348, 11363, 11377, 11389, 11401, 11413, 11426, 11438, 11451, 11466, 11481, 11496, 11513, 11530, 11548, 11570, 11597, 11636) ✔. Deaths: 5323 + (193, 205, 213, 220, 227, 234, 240, 247, 254, 261, 269, 278, 286, 295, 305, 315, 327, 343, 365) = (5516, 5528, 5536, 5543, 5550, 5557, 5563, 5570, 5577, 5584, 5592, 5601, 5609, 5618, 5628, 5638, 5650, 5666, 5688) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 11326 > 10920; the minimum death cumulative is 5516 > 5323. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 11326 → 11669 → 11997 → 12309; cases median 11451 → 11898 → 12336 → 12763; cases hi90 11636 → 12241 → 12851 → 13465; deaths lo90 5516 → 5681 → 5840 → 5990; deaths median 5584 → 5806 → 6025 → 6239; deaths hi90 5688 → 5999 → 6316 → 6638. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 10920 + 531 + 447 + 438 + 427 = **12763** ✔; deaths 5323 + 261 + 222 + 219 + 214 = **6239** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-15 / 11-22 / 11-29 / 12-06, all strictly after forecast_date 2026-11-10, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/README_bdbv2026_mobility_data.md`, or the prior forecast files `forecasts/numbers/2026-11-03.csv` / `reasoning/2026-11-03_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
