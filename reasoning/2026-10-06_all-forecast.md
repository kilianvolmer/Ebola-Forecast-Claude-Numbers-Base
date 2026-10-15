# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-10-06 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from
the in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor
ranking, relative preparedness, onward-transmission priors, delay-share splits) are flagged as
**structural priors**.

**Headline: the decline is real but it oscillates, and last run over-fitted two down-weeks.**
The week ending 2026-09-27 published complete at **383 confirmed cases / 192 confirmed deaths** — almost
exactly last run's Sunday-completed estimate (380 / 198). But the *current* week (w/e 2026-10-04, 5 of
7 days observed) completes to **~450 cases / ~222 deaths**, a rebound of **+17.5% / +15.6%**. The weekly
case level now reads 640 (peak, w/e 08-16) → 563 → 516 → 586 → 572 → 475 → **383** → **~450**, and the
death level 367 → 302 → 270 → 276 → 284 → 222 → **192** → **~222**. Over the seven weeks since the peak
the geometric mean weekly ratio is **0.951 (−4.9%/week) for cases** and **0.931 (−6.9%/week) for deaths**,
but the standard deviation of the weekly log-ratio is **0.147 (cases) / 0.142 (deaths)** — i.e. ±15% of
pure week-to-week swing. Last run read two consecutive ~19% falls as a regime change and adopted
−9.0%/week with a fattened *left* tail; the very next week rose 17.5%. **That call is retired.** This run
adopts a moderate **−5.8%/week** central decline, symmetric log-tails, and restores `reacceleration` to
0.29 / 0.31 at +1.

**Prior-run calibration — the first under-forecast after three over-forecasts.**
The 2026-09-29 forecast's +1 (w/e 2026-10-04, 8-day window 09-27 → 10-04, anchor 09-26 = 8067 / 3901)
medians were **384** new cases → cumulative 8451, 90% [8332, 8597]; and **195** new deaths → cumulative
4096, 90% [4027, 4188] (`forecasts/all/numbers/2026-09-29.csv`).

| metric | prior +1 median | realised to 10-02 (6 of 8 days) | + Sat 10-03 & Sun 10-04 (§3.1) | total vs median | position in prior band |
|---|---|---|---|---|---|
| cases | 384 | 8442 − 8067 = **375** | +124 | **≈ 499** (+30.0%) | between hi80 494 and hi90 530 → **90.7th pct** |
| deaths | 195 | 4080 − 3901 = **179** | +66 | **≈ 245** (+25.6%) | between hi60 238 and hi70 249 → **83.2nd pct** |

Linear interpolation, cases: 90 + 5 × (499 − 494)/(530 − 494) = 90 + 0.69 = **90.7**.
Deaths: 80 + 5 × (245 − 238)/(249 − 238) = 80 + 3.18 = **83.2**.
**The run record is now over, under, over, over, under** — and the two most recent +1 misses were −18.7%
and **+30.0%**, i.e. of comparable size but opposite sign. The honest reading is that the one-week-ahead
error is dominated by irreducible oscillation, not by a mis-estimated trend.

Last run's **turning-point** call is scored the same way. Its +1 `reacceleration` bin for cases was
"level above 399 at w/e 10-04", given probability **0.20**; the realised level is ~450, so
**`reacceleration` occurred**. For deaths the +1 `reacceleration` boundary was 208 and the realised level
is ~222 — `reacceleration` again, at a stated probability of **0.17**. Its `peak_decline` bins (0.32 /
0.42, the largest bins) did not occur.

**What changed as a result.**
1. The central weekly decline is moved from **−9.0%/week to −5.8%/week**, set between the 7-week
   geometric mean (−4.9%) and the 4-week log slope (−8.9%), with a sharper first step (0.92) because the
   observed 450 sits ~5.7% above the 8-week fitted trend.
2. The log-tails are made **symmetric** (σ_down = σ_up). Last run skewed down and was wrong; the run
   before skewed up and was wrong. The measured weekly log-ratio sd is near-symmetric.
3. The +1 σ is held at **0.215** rather than narrowed, because four consecutive +1 medians have missed by
   17–30% and the information structure (0 of 9 bridging days observed) is the same as last run.
4. `reacceleration` is **restored** across the board: cases 0.29 / 0.20 / 0.16 / 0.13 (was
   0.20 / 0.13 / 0.09 / 0.07); deaths 0.31 / 0.21 / 0.16 / 0.14 (was 0.17 / 0.11 / 0.07 / 0.05).
5. Spillover importation probabilities are scaled **×1.04** (incidence up 18% week-on-week but the
   neighbour zero-streak lengthened a further week), reversing last run's ×0.80.
6. Underreporting medians are **held** (cases 0.465, deaths 0.625) — see §6 for why the favourable and
   adverse movements cancel.

**Two data-quality events this week, both logged in-repo, and one of them resolves last run's biggest
unknown.**
1. **Last run's largest "could not assess" is now resolved as a parse artefact, and it has been
   corrected.** The 2026-09-29 file recorded `national_suspected_cases_in_isolation` for 09-23/24/25 as
   **453, 446, 474** (an apparent 32% drain) alongside an impossible `national_cumulative_recovered_cases`
   of 70 / 56 / 43. In the current `DRC_numerical_data_daily.csv` those same dates read isolation
   **893, 848, 828** and recovered **1966, 2001, 2033** — monotone and plausible. The isolation stock did
   **not** halve; it is flat. Last run used the apparent drain to trim its `R_ever` multiplier and nudge
   the reporting rate up; that inference is withdrawn here (§6 Signal 4, §7).
2. `outdated_INSP_reports.csv` gained a **fifth** row: at 2026-10-05T00:19Z, `2026-10-01_INSP_report.pdf`
   (n°140) was superseded by `2026-10-01_n141_INSP_report.pdf`
   (post `…sitrep-n141-mve-bdbv-01-10-2026/`). The value in the series for 10-01 (8376 / 4042) is the
   superseding one. No published cumulative for any other date changed.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-10-02** (134 dated rows). Cases and deaths present and monotone for **41 consecutive days** (08-23 → 10-02), except deaths blank on 09-16. `recovered` and `in_isolation` now populated on every day 09-17 → 10-02 (the earlier gaps and the 09-23/24/25 mis-parse have been repaired upstream) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-10-02** with cases **8442**, deaths **4080**, recovered **2213**, in-isolation **846** — matching the CSV's 10-02 row exactly on all four columns. `insp_fallback` for **2026-10-01** (SitRep n°141, `insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`) carries an empty `values` block, so the 10-01 row comes from the mirror. `suspected_cases` / `…_under_investigation` still stale at **2026-08-04** (270 / 13393); `suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative **20**; last non-zero day **2026-06-21** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, current_admissions 0, active_contacts 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 70 days ago"** (was 63 last run), `case_series_end` 2026-07-28, 66 rows → the Uganda feed has not refreshed for **ten weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga **1308**, Mutwanga/Mpondwe **1047**, Mahagi/Goli **593**, Aru/Vurra **566**, Ariwara/Odramacaku **448**, Boga/Ntoroko Main **264**, Binza/Busanza **131**; total **4357/day**, all in **Ituri (4 PoEs) and Nord Kivu (3)**. `flowminder_short_trips` cohort origin zones: **Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri)** and **Beni, Butembo, Katwa (Nord-Kivu)**. Snapshot unchanged since `checked_at` 2026-07-27 |
| `data/processed/outdated_INSP_reports.csv` | Now **5** logged SitRep supersessions; newest moved **2026-10-05** (the 10-01 n°140 → n°141 re-issue) |
| `reasoning/2026-09-29_all-forecast.md` | Prior companion — used as a prior and a calibration check, not copied |
| `forecasts/all/{numbers,turning_points}/2026-09-29.csv` | Prior +1 quantiles and regime probabilities, scored above against the realised 10-02 observation |

**Basis for all case/death forecasts: reported CONFIRMED counts** (`national_cumulative_confirmed_cases`
/ `national_cumulative_confirmed_deaths`). Suspected counts, isolation occupancy and the investigation
backlog are used only as ascertainment / capacity signals and are never added to the forecast target.

**Authority ordering and disagreements resolved.** INSP SitReps are primary; the GitHub mirror derives
from the same SitReps. This week they **agree exactly on every populated column right up to the anchor**
(mirror `latest_date` 2026-10-02 = the CSV's 10-02 row for cases 8442, deaths 4080, recovered 2213,
isolation 846). This is the strongest corroboration in several runs: unlike the 2026-09-29 run, there is
**no INSP-only tail** to accept on faith. One intra-INSP conflict is logged (the 10-01 n°140 → n°141
re-issue; the superseding value is in the series) and it does not change any other date. The
`github_parser_conflicts` uniform `github_retained` resolution and the two `insp_parser_preferred_overrides`
(08-08, 08-25) are inherited unchanged. There are no WHO or aggregator series in the repo.

**Interpolations still required:** one, far from the window — **2026-06-28 has no row**; 06-27 (1274/360)
and 06-29 (1333/399) → 1303.5 / 379.5. Deaths are blank on **2026-09-16** (cases 7475 present); not a
Sunday and not inside any forecast interval, so no repair is needed — weekly death differences are taken
Sunday-to-Sunday. The single *estimate* in the window is the incomplete week ending Sunday **2026-10-04**,
completed from five observed days by the Mon–Fri share in §3.1 — a completion, not a repair.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-10-06** (pipeline runtime contract); information cutoff **2026-10-06T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday (2024-01-01 Monday; 2024 leap, 366 d → 2025-01-01 Wednesday;
  365 d → 2026-01-01 Thursday). 2026 is not a leap year; cumulative day counts through Sep = 273.
  doy(10-06) = 279; (279 − 1) mod 7 = 278 mod 7 = 5 → Thu+5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(10-04) = 277; 276 mod 7 = 3 → Thu+3 = **Sunday** ✔.
  doy(10-02) = 275; 274 mod 7 = 1 → **Friday** ✔. doy(09-27) = 270; 269 mod 7 = 3 → Sunday ✔.
- **Forecast country = DRC only.** Other countries enter only through the spillover deliverable (§5).
- `anchor_date` = **2026-10-02** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, corroborated by both the INSP channel and the GitHub mirror.
  **Anchor: 8442 confirmed cases, 4080 confirmed deaths.** Single shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-10-06.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +1 | 2026-10-11 | **9** | 10-03 → 10-11 | **9 days** |
| +2 | 2026-10-18 | **16** | 10-12 → 10-18 | 7 days |
| +3 | 2026-10-25 | **23** | 10-19 → 10-25 | 7 days |
| +4 | 2026-11-01 | **30** | 10-26 → 11-01 | 7 days |

  Day-of-week: doy(10-11) = 284, 283 mod 7 = 3 → Sunday; 10-18 doy 291, 290 mod 7 = 3; 10-25 doy 298,
  297 mod 7 = 3; 11-01 doy 305, 304 mod 7 = 3 — all Sundays ✔. days_from_anchor = 284 − 275 = 9;
  291 − 275 = 16; 298 − 275 = 23; 305 − 275 = 30 ✔. The **+1 bridging interval is 9 days**: the
  unpublished Saturday 10-03 and Sunday 10-04 (which close the cohort week) plus the full calendar week
  10-05 → 10-11. **None of it is observed.**
- `current_week_ending` (late-reporting cohort) = **2026-10-04**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-09-28 → Sun 2026-10-04. **5 of 7 days observed for both metrics**
  (09-28 … 10-02); the two missing days are Sat + Sun, worth ~27.4% of a case week and ~29.7% of a death
  week. Its horizons +1…+4 end 10-11, 10-18, 10-25, 11-01 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Kenya has no DRC land border and is excluded; Uganda **is** a neighbour.
  Identical to the 2026-09-29 set.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline since mid-August is attributed to non-pharmaceutical response (case finding, isolation, safe
  burial), sustained case-management throughput (§3.1 d) and exhaustion of the earliest chains after
  20 weeks. The repo gives no quantitative measure of response intensity, so the *size* of the
  non-pharmaceutical effect is inferred only from the observed incidence and death trajectories — stated
  as a limitation. The fact that the system confirmed 450 cases in the week after confirming 383 shows
  the weekly confirmation throughput is **not** capacity-limited at this level.

---

## 3. Deliverable 1 — Numbers

### 3.1 Weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns. Only 06-28 is interpolated; 10-04 is
completed from five observed days.

**Mon–Fri share (the only completion parameter needed this week).** Mon–Fri increment ÷ the full
Sunday-to-Sunday week it sits in. Computed from the cumulative series:

*Cases:* w/e 08-16 462/640 = 0.7219; 08-23 437/563 = 0.7762; 08-30 361/516 = 0.6996; 09-06 422/586 =
0.7201; 09-13 427/572 = 0.7465; 09-20 356/475 = 0.7495; 09-27 256/383 = 0.6684.
Seven-week mean = 5.0822/7 = **0.7260**; last four = 2.8845/4 = 0.7211; last three = 0.7215.
**Adopted 0.726.** (Equivalently Sat + Sun = 0.274 of a case week.)
*Deaths:* 08-16 261/367 = 0.7112; 08-23 228/302 = 0.7550; 08-30 182/270 = 0.6741; 09-06 184/276 = 0.6667;
09-13 211/284 = 0.7430; 09-20 166/222 = 0.7477; 09-27 120/192 = 0.6250.
Mean = 4.9227/7 = **0.7032 → adopted 0.703** (Sat + Sun = 0.297 of a death week). The death channel
carries a larger weekend share than the case channel, because death registration is less dependent on
laboratory confirmation turnaround.

**Completing the cohort week 2026-10-04.**
- Cases: five observed days 09-28…10-02 sum to 8442 − 8116 = **326** (55, 53, 76, 76, 66).
  W = 326 / 0.726 = 449.0 → **450**; Sat 10-03 + Sun 10-04 = 450 − 326 = **124**; cases(10-04) ≈ **8566**.
- Deaths: five observed days sum to 4080 − 3924 = **156** (30, 28, 36, 24, 38).
  W = 156 / 0.703 = 221.9 → **222**; Sat + Sun = 222 − 156 = **66**; deaths(10-04) ≈ **4146**.

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-08-23 | 5584 | **563** | 2680 | **302** | 0.536 |
| 2026-08-30 | 6100 | **516** | 2950 | **270** | 0.523 |
| 2026-09-06 | 6686 | **586** | 3226 | **276** | 0.471 |
| 2026-09-13 | 7258 | **572** | 3510 | **284** | 0.497 |
| 2026-09-20 | 7733 | **475** | 3732 | **222** | 0.467 |
| 2026-09-27 | 8116 | **383** (est. was 380) | 3924 | **192** (est. was 198) | 0.501 |
| 2026-10-04 | 8566\* | **450\*** | 4146\* | **222\*** | 0.493 |

\* Mon–Fri-completed from five observed days. The 2026-09-29 run's estimates for w/e 09-27 were **380**
cases (published **383**, −0.8%) and **198** deaths (published **192**, +3.1%) — the Sunday-factor
completion method validated well; the error was in the *trend*, not the completion.

**Daily arithmetic for the cohort week (no batch artefact).**
- Case increments 09-28…10-02: **55, 53, 76, 76, 66**; mean 65.2/day; max/mean = 76/65.2 = **1.166**
  (contrast 07-22, where max/mean ≈ 5 — the demonstrated batch-release signature). The elevation is
  spread over Wed–Fri, not concentrated in one day.
- Death increments: **30, 28, 36, 24, 38**; mean 31.2/day; max/mean = 38/31.2 = **1.218**. Smoother than
  last week (when 09-26 = 49 was 1.74× the mean). No retrospective spike this week.
- **Mon–Fri totals by week, the truncation-free like-for-like comparison:** 427 (w/e 09-13) → 356
  (09-20) → 256 (09-27) → **326** (10-04). Ratios 0.834, 0.719, **1.273**. The rebound is visible in the
  footprint last run used to argue the opposite way, so it is not a weekend/Sunday artefact.

**Growth — the central finding.**
- Weekly mean daily case rate: 91.43 (08-16 peak) → 80.43 → 73.71 → 83.71 → 81.71 → 67.86 → **54.71
  (09-27)** → **64.29 (10-04 est)**. Week-on-week ratios 0.880, 0.917, 1.136, 0.976, 0.830, 0.807,
  **1.175**.
- **Rolling 7-day windows aligned to the anchor (Friday-ending), fully observed, no completion needed:**
  09-05…09-11 = 7113 − 6522 = 591 → 84.43/day; 09-12…09-18 = 7614 − 7113 = 501 → 71.57/day;
  09-19…09-25 = 7989 − 7614 = 375 → 53.57/day; **09-26…10-02 = 8442 − 7989 = 453 → 64.71/day**.
  Ratios 0.848, 0.749, **1.208**. Deaths: 3437 − 3134 = 303 → 43.29; 3676 − 3437 = 239 → 34.14;
  3852 − 3676 = 176 → 25.14; **4080 − 3852 = 228 → 32.57/day**; ratios 0.789, 0.736, **1.295**.
  Both channels rebounded together, on a completion-free basis.
- **Interpolation-free two-week comparison.** Cases: 09-19→10-02 = (8442 − 7614)/14 = 828/14 =
  **59.14/day** against 09-05→09-18 = (7614 − 6522)/14 = 1092/14 = **78.00/day**. Ratio 0.7582 over two
  weeks → per week √0.7582 = 0.8708 → **−12.9%/week**. The previous fortnight pair was 1064 → 1092
  (+2.6%), so the fortnightly view confirms a genuine decline but with the same large swings.
- **Log-linear regression on the weekly case level** (ln y on x = 0,1,…; weekly levels as tabulated):
  - 3 points 475, 383, 450: slope Σ(x−x̄)(y−ȳ)/Σ(x−x̄)² = −0.05406/2 = **−0.0270/wk = −2.7%**
  - 4 points 572, 475, 383, 450: −0.46746/5 = **−0.0935/wk = −8.9%**
  - 5 points 586, 572, 475, 383, 450: −0.92923/10 = **−0.0929/wk = −8.9%**
  - 6 points 516, 586, 572, 475, 383, 450: −1.07298/17.5 = **−0.0613/wk = −5.9%**
  - 8 points 640, 563, 516, 586, 572, 475, 383, 450: −2.33216/42 = **−0.0555/wk = −5.4%**
  - Geometric mean over all 7 ratios: (450/640)^(1/7) = exp(ln 0.70313/7) = exp(−0.050316) = 0.9509 →
    **−4.9%/week**
- **Measured weekly noise.** The seven case log-ratios are −0.12783, −0.08664, +0.12750, −0.02418,
  −0.18633, −0.21443, +0.16127; mean −0.05009; deviations squared sum to 0.129831; variance (n−1 = 6)
  = 0.021639 → **sd = 0.1471**. Deaths: ratios ln −0.19493, −0.11205, +0.02196, +0.02859, −0.24627,
  −0.14506, +0.14968; mean −0.07115; squared deviations sum 0.120508 → variance 0.020085 → **sd =
  0.1417**. This is the single most important new quantity this run: **a ±15% one-week swing is normal**,
  so neither the 383 nor the 450 should be read as a regime.
- **Rt proxy**, R ≈ exp(2 × weekly log-growth) with a ~2-week EVD generation interval:
  8-wk slope → exp(−0.1111) = **0.895**; 6-wk → exp(−0.1226) = **0.885**; 5-wk and 4-wk → exp(−0.1870) =
  **0.829**; 7-week geometric mean → exp(−0.1006) = **0.904**. **Adopted read: Rt ≈ 0.83–0.92** (last run
  0.72–0.85; two runs ago 0.88–0.96). Halving time at the adopted central −5.8%/week = ln2/0.05975 =
  **11.6 weeks**.
- **Deaths.** Weekly level 367 → 302 → 270 → 276 → 284 → 222 → 192 → **222**; log slopes: 4 points
  (284, 222, 192, 223-rounded-222) −0.4353/5 = **−0.0871/wk (−8.3%)**; 5 points −0.8179/10 = **−0.0818/wk
  (−7.9%)**; 7-ratio geometric mean **−6.9%/week**. Adopted death regime: an established decline of
  **−6 to −9%/week** with the same ±14% weekly noise.
- Adopted current level: the completed cohort week, **450 cases / 222 deaths (64.3 / 31.7 per day)**.
  Corroborating case estimates: rolling-7 to 10-02 = 453 (64.71/day, fully observed); 5-day Mon–Fri
  65.2/day; two-week mean level (383 + 450)/2 = 416.5; 8-week fitted trend value at w/e 10-04 = **425.6**
  (so 450 is 5.7% above trend).

**Interpretation and the counterweights that shape the bands.**
(a) **The rebound is real reported transmission, not an ascertainment artefact.** Cases and deaths rose
    together on the completion-free rolling-7 basis (+20.8% and +29.5%), and the cohort week contains no
    batch signature (max/mean 1.17 and 1.22). Backlog or testing effects move cases without moving
    deaths; these moved together. This is the same symmetry test applied to the fall two runs ago.
(b) **The isolation stock is flat, not draining.** Weekly means of
    `national_suspected_cases_in_isolation`: 902.7 (w/e 09-20: 938, 930, 905, 930, 909, 886, 821) →
    840.4 (w/e 09-27: 839, 885, 893, 848, 828, 773, 817) → **833.4** (w/e 10-04, 5 days: 759, 851, 842,
    869, 846). Suspects held per unit of weekly confirmed incidence: 902.7/475 = 1.90 → 840.4/383 =
    **2.19** → 833.4/450 = **1.85**. The corrected series shows a steady holding stock of ~835 suspects —
    i.e. a standing reservoir of ~13 days of confirmations, which is a live upside channel.
(c) The investigation queue's last reading (14673 on 08-05) is **58 days stale**; 14673/8442 = **1.74:1**
    against cumulative confirmations — an apparent improvement that is purely an artefact of a frozen
    numerator. A large releasable pool may remain, with 07-22 as a demonstrated release mechanism →
    **upside batch risk that cannot be ruled out or sized**.
(d) **Case-management throughput is flat.** Cumulative recovered 2088 (09-27) → 2213 (10-02): 125 over
    5 days = **25.0/day**, unchanged from the 23–26/day of the last seven weeks. No justification for
    assuming a sharply falling marginal CFR.
(e) **Active-case proxy (cases − deaths − recovered) is still edging up.** 2022 (09-13) → 2099 (09-20) →
    2104 (09-27) → **2149 (10-02)**. +2.1% over the last week. The pool is not yet shrinking, which is
    consistent with incidence past its peak but still well above the clearance rate, and is the main
    structural reason the median is a *moderate* rather than steep decline.

**Read adopted:** reported incidence peaked in the week to 2026-08-16 (640 / 367) and has fallen at a
noisy ~−5 to −7%/week since, with ±15% weekly oscillation; the current level is ~450 cases / ~222 deaths
per week. Rt proxy 0.83–0.92. No pharmaceutical effect invoked.

**Central path (cases).** Adopted weekly ratios **0.92, 0.945, 0.95, 0.955** — a first step slightly
sharper than the trend (because 450 sits 5.7% above the 8-week fitted value, so a little mean reversion
is expected), then a decline that decelerates as the epidemic thins into residual chains. The implied
average is **−5.8%/week**, between the 7-week geometric mean (−4.9%) and the 4-week log slope (−8.9%),
and inside the death channel's −6 to −9%.

| week ending | weekly level | derivation |
|---|---|---|
| 2026-10-04 | **450** (est) | completed cohort week |
| 2026-10-11 | **414** | 450 × 0.92 = 414.0 |
| 2026-10-18 | **391** | 414 × 0.945 = 391.2 |
| 2026-10-25 | **371** | 391 × 0.95 = 371.5 |
| 2026-11-01 | **354** | 371 × 0.955 = 354.3 |

Net change at +4: 354/450 = **0.787 → −21.3%**.
- **+1 (9 days, 10-03 → 10-11):** the unpublished Sat 10-03 + Sun 10-04 (**124**) plus the week ending
  10-11 (**414**) = **538**.
- +2: **391**; +3: **371**; +4: **354**.
Cumulative cases = 8442 + 538 = **8980**; +391 = **9371**; +371 = **9742**; +354 = **10096**.
Σ of the four `new` medians = 538 + 391 + 371 + 354 = **1654** = 10096 − 8442 ✔.

**Central path (deaths)**, from a data-estimated marginal CFR applied to the case path. Observed
same-interval reported CFR: 0.573, 0.536, 0.523, 0.471, 0.497, 0.467, **0.501**, **0.493 (10-04 est)**.
Robust two-week (192 + 222)/(383 + 450) = 414/833 = **0.4970**; three-week (222 + 192 + 222)/(475 + 383 +
450) = 636/1308 = **0.4862**; four-week 920/1880 = **0.4894**. Lagged cross-checks (deaths week k / cases
week k−1): 192/475 = 0.404; 222/383 = 0.580 — the lagged ratio is unstable precisely because the case
denominator oscillates, which is why the same-week ratio is used. On cumulatives,
deaths(10-02)/cases(09-25) = 4080/7989 = 0.5107.
Adopted marginal CFR path **0.487, 0.483, 0.479, 0.476** — anchored on the three-week robust 0.4862 and
easing only gently, because the outcome-based CFR is improving ~0.3 pp/week (below) and recoveries are
flat (§3.1 d).
- **+1 (9 days):** Sat + Sun deaths from the completion (**66**) + 0.487 × 414 = 201.6 → 66 + 202 = **268**
- **+2:** 0.483 × 391 = 188.8 → **189**  •  **+3:** 0.479 × 371 = 177.7 → **178**  •  **+4:** 0.476 × 354 = 168.5 → **168**
Cumulative deaths: 4080 + 268 = **4348**; +189 = **4537**; +178 = **4715**; +168 = **4883**.
Σ of the four `new` medians = **803** = 4883 − 4080 ✔. Weekly death levels: 222 (now) → **202**
(w/e 10-11, = 268 − 66) → 189 → 178 → 168; net at +4 = 168/222 = **−24.3%**, slightly steeper than the
case net (−21.3%) because the marginal CFR path eases from 0.487 to 0.476.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 4080/8442 = **48.33%**. Recent: 3732/7733 = 48.26%
  (09-20), 3924/8116 = 48.35% (09-27), **48.33%** (10-02) — flat inside a 48.2–48.4% band for six weeks.
- Outcome-based (resolved only): 3779/(3779 + 1951) = 65.95% (09-22); 3924/(3924 + 2088) = **65.27%**
  (09-27); 4080/(4080 + 2213) = 4080/6293 = **64.83%** (10-02) — improving ~0.3 pp/week, unchanged pace.
- Forecast marginal CFR on the cumulative increments: +1 268/538 = **0.498**; +2 457/929 = **0.492**;
  +3 635/1300 = **0.488**; +4 803/1654 = **0.486** — all inside the observed same-interval range
  0.467–0.573 ✔, converging on the three-week robust 0.486.
- Forecast cumulative CFR path: 4348/8980 = 48.42% → 4537/9371 = 48.42% → 4715/9742 = 48.40% →
  4883/10096 = **48.37%** — essentially flat from 48.33% ✔.
- **Band corners stay in band.** Marginal CFR at the +4 cumulative-increment corners:
  lo90 463/1001 = 0.463; lo50 641/1347 = 0.476; median 0.486; hi50 1006/2031 = 0.495; hi90 1393/2732 =
  0.510 — all inside or within 0.004 of the observed range 0.467–0.573 ✔. At +1: lo90 179/378 = 0.474;
  hi90 401/766 = 0.524 ✔.

### 3.2 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the *cumulative
increment* path. The increment at each horizon is given a lognormal shape, quantile = median × exp(σ·z),
with **σ_down = σ_up** this run (symmetric in log space). Last run skewed the left tail and the outcome
landed at the 91st percentile; the run before skewed right and the outcome landed at the 18th; the
measured weekly log-ratio distribution is near-symmetric (mean −0.050, sd 0.147, with the largest
positive and negative deviations of similar size: +0.211 and −0.164). Standard-normal z at the required
percentiles: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385,
40th −0.253, 45th −0.126, 50th 0, mirrored above.

| target | +1 σ | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.215 | 0.250 | 0.280 | 0.305 |
| cases, weekly `new` | (= +1 increment) | 0.275 | 0.310 | 0.340 |
| deaths, cumulative increment | 0.245 | 0.280 | 0.310 | 0.335 |
| deaths, weekly `new` | (= +1 increment) | 0.310 | 0.345 | 0.375 |

**Why σ_+1 = 0.215 and not less.** A pure noise decomposition of the 9-day bridging interval gives less:
the Sat + Sun piece (124, weight 0.230) has sd ≈ 0.12 (the Sat + Sun share ranged 0.224–0.332 over seven
weeks) and the forward week (414, weight 0.770) sd ≈ 0.16; with ρ = 0.5,
σ ≈ √(0.0276² + 0.1232² + 2 × 0.5 × 0.0276 × 0.1232) = √0.019341 = **0.139**. But that ignores trend
misspecification, which has been the dominant error source: the last four +1 medians missed by −17%,
−19%, +30% and (two runs before) ~+17%. An 80% interval consistent with that record needs σ ≈ 0.20–0.23.
**0.215 is adopted**, i.e. the empirical calibration is allowed to override the noise decomposition.

Worked example (cases +1, median 538): lo90 = 538 × exp(−1.645 × 0.215) = 538 × exp(−0.353675) =
538 × 0.702103 = 377.7 → **378**; hi90 = 538 × exp(+0.353675) = 538 × 1.424292 = 766.3 → **766**;
lo50 = 538 × exp(−0.674 × 0.215) = 538 × 0.865100 = 465.4 → **465**; hi50 = 538 × 1.155935 = 621.9 →
**622**. Cumulative = 8442 + each, so **+1 cumulative = anchor + +1 new at every quantile** by
construction ✔.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band: −29.7/+42.4% at +1 → −39.5/+65.2% at +4)
   because trend uncertainty compounds: each extra week multiplies an uncertain ratio.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 weekly new
   90%: −42.9/+74.9% vs +4 cumulative increment −39.5/+65.2%), because a single week's count carries the
   full ±15% oscillation, whereas in a four-week aggregate the oscillation partly averages out.
3. *Deaths are wider than cases at the same horizon and type* (σ +0.03 each), because the counts are
   ~half the size (more Poisson noise) and because retrospective death confirmation adds a lumpier
   arrival process — evidenced by the 07-22 event's proportionally larger death uplift (0.72 vs 0.53 of a
   clean week, §7) and by the isolated 49-death day on 09-26.
4. The bands are **wider than last run's at +1** in total span (−29.7/+42.4% vs −31.0/+38.0%, i.e. more
   upside) and **comparable at +4**, which is the direct consequence of the +30% miss and of restoring
   symmetry.

Sanity in daily terms: +4 cumulative increment lo90 1001 over 30 days = 33.4/day (−48% on the current
64.3/day → the decline steepens to ~−17%/week and holds) and hi90 2732 = 91.1/day (+42% → a return to
the August peak rate, which would require either a genuine resurgence or a backlog release from the
~835-suspect standing stock). Both are retained at 5%.

**Monotonicity checks (all ✔).** Case cumulative increments are non-decreasing across horizons at every
quantile: lo90 378/616/820/1001; lo50 465/785/1076/1347; median 538/929/1300/1654; hi50 622/1099/1570/2031;
hi90 766/1402/2061/2732. Deaths: lo90 179/288/381/463; lo50 227/378/515/641; median 268/457/635/803;
hi50 316/552/783/1006; hi90 401/724/1057/1393. Cumulative levels therefore exceed the anchor and are
non-decreasing across horizons at every quantile ✔. All values are non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). The regimes are defined on the new-case
and new-death curves, never on the cumulative series, and each metric's regime is read from its own
series.

### 4.1 Current dynamics (both metrics)

| | cases | deaths |
|---|---|---|
| weekly level now | **450** (w/e 10-04, 5/7 days observed) | **222** |
| last two w/w ratios | 0.807, **1.175** | 0.865, **1.156** |
| rolling-7 ratios (last two, completion-free) | 0.749, **1.208** | 0.736, **1.295** |
| 3 / 4 / 6 / 8-wk log slopes | −2.7% / −8.9% / −5.9% / −5.4% per wk | — / −8.3% / −6.9% (7-ratio GM) / — |
| 7-ratio geometric mean | **−4.9%/wk** | **−6.9%/wk** |
| weekly log-ratio sd | **0.147** | **0.142** |
| Rt proxy = exp(2·slope) | **0.83 – 0.90**, adopted **0.83–0.92** | 0.83 – 0.88 |
| halving time at adopted median | 11.6 weeks | 10.2 weeks |
| batch artefact in cohort week? | no (max/mean 1.166) | no (max/mean 1.218) |

`continued_trend` therefore means **"the established moderate decline of roughly −4 to −9%/week
persists"**. This is the sixth re-basing of the term (four runs ago −4 to −6%/wk; three runs ago −1 to
−4%; two runs ago 0 to −3.5%; last run −10 to −20%), stated explicitly so the files are comparable. Note
that last run's definition was the outlier, and its over-steep basing is exactly why its `peak_decline`
bin took so much mass. `peak_decline` = a materially **steeper** fall than the established trend;
`plateau` = the decline **stops** (net change within a small band around zero); `reacceleration` = a
clear net **upward** move.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now. The `peak_decline` boundary is a sustained
steep weekly ratio compounded k times: **0.82^k** of the current level (0.82 is the sustained rate
actually achieved during the 09-13 → 09-27 fall: ratios 0.830 and 0.807). The `plateau` band is
±5/9/12/15% at +1/+2/+3/+4 — widening with horizon because a larger absolute net change is needed to
count as "substantial" over a longer window. `continued_trend` is everything in between.

0.82^1 = 0.82; 0.82^2 = 0.6724; 0.82^3 = 0.551368; 0.82^4 = 0.452122.

| horizon | cases (now 450): PD < | CT | PL | RA > | deaths (now 222): PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 369 | 369–428 | 428–473 | 473 | 182 | 182–211 | 211–233 | 233 |
| +2 | 303 | 303–410 | 410–491 | 491 | 149 | 149–202 | 202–242 | 242 |
| +3 | 248 | 248–396 | 396–504 | 504 | 122 | 122–195 | 195–249 | 249 |
| +4 | 204 | 204–383 | 383–518 | 518 | 100 | 100–189 | 189–255 | 255 |

**The probabilities are the Numbers predictive mass in each bin — not free-hand.** For +2…+4 the weekly
`new` quantile ladder from §3.2 *is* the weekly level at the horizon, so the bin probability is read by
linear interpolation between adjacent quantiles. For +1 the weekly level is the 9-day increment minus its
Sat 10-03 + Sun 10-04 component, and that component can be treated two ways: as **fixed at 124** (its
Mon–Fri base is observed, so only the weekend day-of-week factor is uncertain) or as **scaling with the
path** (×414/538 = 0.7695). The truth is between; both readings are computed and **averaged**.

*Worked example — cases +1.*
Fixed-offset ladder (+1 new − 124): 254, 284, 307, 325, 341, 357, 371, 386, 400, **414**, 429, 444, 460,
478, 498, 521, 548, 585, 642 at the 5th…95th percentiles.
P(level < 369) = 30 + 5 × (369 − 357)/(371 − 357) = 30 + 4.29 = **34.29%**;
P(< 428) = 50 + 5 × (428 − 414)/(429 − 414) = **54.67%**; P(< 473) = 65 + 5 × (473 − 460)/18 = **68.61%**.
→ PD 0.3429, CT 0.2038, PL 0.1394, RA 0.3139.
Proportional ladder (×0.7695): 291, 314, 332, 346, 358, 370, 381, 392, 403, **414**, 426, 437, 449, 463,
479, 496, 517, 546, 589.
P(< 369) = 25 + 5 × (369 − 358)/12 = **29.58%**; P(< 428) = 55 + 5 × (428 − 426)/11 = **55.91%**;
P(< 473) = 70 + 5 × (473 − 463)/16 = **73.13%**.
→ PD 0.2958, CT 0.2633, PL 0.1722, RA 0.2687.
Average → PD **0.32**, CT **0.23**, PL **0.16**, RA **0.29**. Sum 1.00 ✔.

*Worked example — cases +4.* Ladder (weekly new +4) 202, 229, 249, 266, 282, 296, 311, 325, 339, **354**,
370, 386, 403, 423, 445, 471, 504, 547, 619.
P(< 204) = 5 + 5 × (204 − 202)/27 = **5.37%**; P(< 383) = 55 + 5 × (383 − 370)/16 = **59.06%**;
P(< 518) = 85 + 5 × (518 − 504)/43 = **86.63%**.
→ PD 0.05, CT 0.5906 − 0.0537 = **0.54**, PL 0.8663 − 0.5906 = **0.28**, RA 1 − 0.8663 = **0.13**.

**DRC cases**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.23 | 0.29 | 0.16 | 0.32 | 0.77 |
| +2 | 0.39 | 0.20 | 0.23 | 0.18 | 0.61 |
| +3 | 0.49 | 0.16 | 0.25 | 0.10 | 0.51 |
| +4 | 0.54 | 0.13 | 0.28 | 0.05 | 0.46 |

**DRC deaths** (same two-reading average at +1; fixed offset 66, proportional factor 202/268 = 0.7537.
Fixed: P(<182) = 37.50%, P(<211) = 55.56%, P(<233) = 67.27%. Proportional: 33.33%, 57.14%, 71.88%.
+2…+4 read directly off the deaths weekly-`new` ladders.)

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.21 | 0.31 | 0.13 | 0.35 | 0.79 |
| +2 | 0.37 | 0.21 | 0.20 | 0.22 | 0.63 |
| +3 | 0.47 | 0.16 | 0.23 | 0.14 | 0.53 |
| +4 | 0.54 | 0.14 | 0.24 | 0.08 | 0.46 |

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. (Rounding to 2 dp was resolved each
time by moving the single component with the smallest rounding residual, so no displayed value is more
than 0.006 from its computed value.)

**Reading the pattern.**
- `continued_trend` **rises** with horizon (0.23 → 0.54 for cases) and `peak_decline` falls. This is a
  direct arithmetic consequence of the bin construction, not a change of view: at +1 the CT bin spans
  only 369–428 (−18% to −5%), a window that one week's ±15% noise easily overshoots in either direction,
  whereas at +4 it spans 204–383 and covers most of the predictive mass. Point-in-time probabilities need
  not be monotone, and here they are strongly non-monotone ✔.
- `reacceleration` is **restored** at every horizon (cases 0.29 / 0.20 / 0.16 / 0.13 against last run's
  0.20 / 0.13 / 0.09 / 0.07) for a specific, observed reason: last run cut it on the argument that the
  08-30-trough-rebound precedent had been "falsified by observation", and then the very next week
  reaccelerated by +17.5%, landing in the 0.20-probability bin. Two of the last five weeks have been
  net-up weeks; the empirical frequency of a net-up week is 2/7 = 0.286, which is almost exactly the +1
  value now adopted.
- `peak_decline` is still the largest single bin at +1 (0.32 cases / 0.35 deaths) even though the median
  path is a modest decline, because the PD boundary (0.82× the current level) is close to the median
  (0.92×) in a distribution with σ ≈ 0.28 on the weekly level. It falls away quickly with horizon because
  0.82^4 = 0.452 is a demanding sustained rate.
- **Death `any` exceeds case `any` at +1…+3** (0.79 / 0.63 / 0.53 vs 0.77 / 0.61 / 0.51) and ties at +4.
  The reason is the wider death σ at every horizon (§3.2 point 3), which pushes mass out of the narrow
  central CT bin into both tails.
- Reporting artefacts can move these regimes — the regimes are defined on the *reported* series — and a
  partial release from the ~835-suspect standing isolation stock or from the 58-day-dark investigation
  queue would push mass from PD and CT into PL and RA.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened, repeatedly, and produced onward generations;
   P(onward | importation) is demonstrably not small (5/15 = 0.33 at national level).
2. *Base rate (in-repo).* Across 20.1 weeks (2026-05-14 → 2026-10-02 = 141 days) in which DRC reached
   8442 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the
   first ~6 weeks; Uganda's last case was **2026-06-21**, i.e. **103 days** before the anchor and
   **107 days (15.3 weeks)** before the forecast date. **Eight of the nine neighbours have recorded no
   case in ~20 weeks.** A strong and still-strengthening empirical brake.
3. *Force of infection (in-repo).* DRC weekly incidence is now **~450** against the 380 assumed by the
   prior run (ratio **1.184**), and the four-week cumulative forecast increment is **1654** against 1228
   (ratio **1.347**). §3.1 finds the rebound is real reported transmission and §4 moves mass back toward
   the middle of the distribution. Per-neighbour +4 importation probabilities are therefore scaled
   **×1.04** from the 2026-09-29 run: the sub-linear incidence response 1.184^0.7 = **1.126** multiplied
   by the decay in the empirical base rate as the zero-streak lengthens from 14 to 15.3 weeks
   (14/15.3 = **0.93**) → 1.126 × 0.93 = 1.047.
4. *Corridor geography (partly evidenced in-repo).* `README_bdbv2026_mobility_data.md` records seven
   DRC→Uganda points of entry with **4357 mean daily passengers**, every one in **Ituri** (Ariwara, Aru,
   Mahagi, Boga) or **Nord Kivu** (Kamango, Mutwanga, Binza) — the same two provinces that supply the
   Flowminder short-trip cohort origin zones (Bunia, Mongbwalu, Nyankunde, Rwampara; Beni, Butembo,
   Katwa). Direct in-repo evidence that the epicentre sits on the **Uganda** corridor, with Ituri also
   reaching toward South Sudan / CAR in the north and Nord-Kivu toward Rwanda in the south.
5. *Demonstrated interruption (in-repo).* 5465 travellers screened, 594/604 alerts verified (98.3%),
   821/831 contacts completing 21-day follow-up (98.8%), 3525 persons tested — active border/alert
   control is in place regionally and has worked.

**Drivers that could not be assessed.** The repo contains **no sub-national DRC case data**, so the
distance from active transmission to each specific border is inferred only from the mobility layers, not
measured. There is **no neighbour-side surveillance data at all** (no testing volumes, alert counts or
preparedness indices for any of the nine), so the relative detection-capacity ranking and the
`f_max` onward-transmission priors are **structural priors**, not data. The mobility mirror is frozen at
`checked_at` 2026-07-27 and measures only the DRC→Uganda direction; there is no quantified corridor for
any other neighbour. Uganda's own feed is **70 days stale**, so a Uganda event in August or September
would be invisible here.

**Construction.** The event window starts at the information cutoff (2026-10-06T00:00Z), so it spans
**6 / 13 / 20 / 27 days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour,
then scaled back to +1…+3 in proportion to the **cumulative forecast DRC incidence in the event window**.
From §3.1, the anchor→horizon increments are 538 / 929 / 1300 / 1654, of which the pre-cutoff days 10-03
and 10-04 (≈124 together) and 10-05 (≈414/7 ≈ 59) must be removed — **183 in total**:
355 / 746 / 1117 / 1471, giving fractions 355/1471 = **0.2413**, 746/1471 = **0.5071**,
1117/1471 = **0.7594**, **1.0000**. This makes the spillover CSV a mechanical function of the numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in DRC's outbreak weeks 1–6, then **zero in the following 15.3 weeks**; a Jeffreys-style
weekly point estimate is 0.5/15.3 = **0.0327**. Last run's adopted hazard was 0.047/week; applying the
×1.047 factor of point 3 gives **0.049/week** adopted. Cumulative hazard H = 0.049 × days/7 → 0.0420,
0.0910, 0.1400, 0.1890; P(≥1) = 1 − e^(−H) = **0.041, 0.087, 0.131, 0.172**. The incidence-fraction
scaling of the +4 value gives 0.172 × (0.2413, 0.5071, 0.7594) = 0.0415, 0.0872, 0.1306 — within 0.001 of
the hazard model at every horizon. The **incidence-scaled values (0.042, 0.087, 0.131, 0.172)** are
adopted, so all nine neighbours are tied to the same Numbers path.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation in this outbreak; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 15.3 weeks case-free with 98.8% contact-tracing completion | **0.172** | 0.30 (evidenced: 5 local / 15 imported = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu / Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.059 | 0.25 |
| South Sudan | borders NE DRC (Ituri / Haut-Uele); weak surveillance, high informal movement | 0.051 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.038 | 0.35 |
| Tanzania | lake / land border, lower-volume corridors | 0.026 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.019 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.019 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.017 | 0.30 |
| Angola | south-western DRC border, farthest | 0.012 | 0.30 |

Scaling arithmetic (example, Rwanda): 0.057 (prior +4) × 1.04 = 0.0593 → **0.059**; +1 = 0.059 × 0.2413 =
0.01424 → **0.014**; +2 = 0.059 × 0.5071 = 0.02992 → **0.030**; +3 = 0.059 × 0.7594 = 0.04480 → **0.045**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, the residual cross-border events are treated as **independent**, so
ANY = 1 − ∏(1 − p_i). This is a mild assumption: correlated shocks (a single large cross-border movement
event) would push ANY down toward max_i p_i, and the bound check confirms the result stays well inside
the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.90378 | **0.096** | 0.042 | 0.100 | ✔ |
| +2 | 0.80634 | **0.194** | 0.087 | 0.210 | ✔ |
| +3 | 0.72167 | **0.278** | 0.131 | 0.314 | ✔ |
| +4 | 0.64754 | **0.352** | 0.172 | 0.413 | ✔ |

(+4 product, in the file's row order: 0.988 × 0.962 = 0.950456; × 0.981 = 0.932397; × 0.981 = 0.914682;
× 0.941 = 0.860716; × 0.949 = 0.816819; × 0.974 = 0.795582; × 0.828 = 0.658742; × 0.983 = **0.647543**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.42, 0.66, 0.85, 1.00) for the
6/13/20/27-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.131 × 0.30 × 0.85 = 0.03341 → **0.033**; South Sudan +4 =
0.051 × 0.45 × 1.00 = 0.02295 → **0.023**; Angola +1 = 0.003 × 0.30 × 0.42 = 0.00038 → **0.001**
(floored at 0.001 to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 **0.014** (Σ 0.014, max 0.005 ✔), +2 **0.044** (Σ 0.045, max 0.017 ✔),
+3 **0.084** (Σ 0.087, max 0.033 ✔), +4 **0.129** (Σ 0.136, max 0.052 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.352).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-10-02, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: mildly favourable, unchanged.** Reported confirmed CFR =
4080/8442 = **48.33%**, flat inside a 48.2–48.4% band for six weeks. On the resolved cohort
4080/(4080 + 2213) = **64.83%** (10-02), improving ~0.3 pp/week from 65.95% (09-22) and 65.27% (09-27).
Marginal same-interval: 0.497 → 0.467 → **0.501** → **0.493 (10-04 est)**; three-week robust **0.4862**.
The only in-repo counterfactual for a well-ascertained, early-treated BDBV cohort is Uganda: **2/20 =
10%** (18/20 recovered, all cases detected via screening / contact tracing, **3525 tests for 20 confirmed
= 176 tests per case**). The DRC-vs-Uganda gap (0.48 vs 0.10) cannot plausibly be all care quality — a
large part remains selective confirmation of severe / fatal presentations. Both channels rose together
this week, so the rebound is not an ascertainment shift in either direction.

**Signal 2 — community deaths / retrospective confirmation: unchanged adverse.** The single-day +236
confirmed deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool
of deaths not confirmed when they occurred. No comparable event this week (cohort-week max/mean 1.218).
`national_cumulative_suspected_deaths` was last populated 2026-07-11 (value 91) and is in
`missing_columns` for every subsequent INSP fallback — the suspected-death channel has been dark for
**83 days (12 weeks)**.

**Signal 3 — testing / lab backlog: could not assess; now 58 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**; the mirror's
latest for that column is 2026-08-04 (13393). Ratio to cumulative confirmations 14673/8442 = **1.74:1**
(was 1.82) — but the numerator is 58 days stale while the denominator grew 4.6% in six days, so the
apparent improvement is an artefact of a frozen numerator and **cannot be read as ascertainment
improving**.

**Signal 4 — care-seeking / isolation access: NOW RESOLVED, and neutral.** Last run's largest unresolved
item was an apparent 32% drain in `national_suspected_cases_in_isolation` on 09-23/24/25 (453, 446, 474)
which shared a grid with an impossible `recovered` of 70/56/43. **In this week's series those values read
893, 848, 828 and recovered 1966, 2001, 2033** — the mis-parse has been corrected upstream. Corrected
weekly means: 902.7 (w/e 09-20) → 840.4 (09-27) → **833.4** (10-04, 5 days). The stock is **flat**, not
draining. Suspects per unit weekly confirmed incidence 1.90 → 2.19 → 1.85. Read as **neutral**: a steady
holding reservoir of ~835 suspects implies neither improving nor deteriorating access. Last run's
favourable reading of this signal is **withdrawn**.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness
in this feed, whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604
alerts verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: clearly favourable this week.** Cases and deaths are
monotone across **41 consecutive days** (08-23 → 10-02, deaths blank only on 09-16), and — unusually —
the **GitHub mirror corroborates every column right up to the anchor date** (`latest_date` 2026-10-02 for
cases, deaths, recovered and isolation). Last run had to accept a five-day INSP-only tail; this run has
none. Against that: one SitRep supersession was logged (10-01 n°140 → n°141). Net favourable.

**Triangulation → one reporting-rate distribution per metric.** The movements this week largely cancel:
- *Favourable:* Signal 6 is materially stronger (mirror corroboration to the anchor; 41 monotone days);
  the week-on-week throughput jump from 383 to 450 confirmations shows the confirmation pipeline is not
  capacity-limited, which normally supports ascertainment.
- *Adverse:* Signal 4's favourable reading is withdrawn (the isolation stock is flat, not draining —
  removing the single argument that produced last run's upward nudge); Signal 3's blackout lengthened to
  58 days; Signal 2's suspected-death blackout lengthened to 12 weeks; and the "response capacity per
  incident case is rising" argument weakens when incidence rebounds 18%.
- *Unchanged:* Signals 1 and 5.

Net: **the medians are held exactly at last run's values.**

| metric | reporting_rate median | 50% | 90% | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.465** (held) | 0.376–0.550 | 0.275–0.695 | **0.535** | **2.15** |
| DRC deaths | **0.625** (held) | 0.526–0.715 | 0.415–0.835 | **0.375** | **1.60** |

The only change to the distributions is a small **widening of the low (worse-ascertainment) tail**:
cases lo90 0.280 → **0.275**, lo80 0.310 → **0.306**, lo70 0.335 → **0.332**, lo60 0.355 → **0.353**,
lo50 0.378 → **0.376**, lo40 0.398 → **0.397**, lo30 0.417 → **0.416**, lo20 0.435 → **0.434**; deaths
lo90 0.420 → **0.415**, lo80 0.455 → **0.451**, lo70 0.482 → **0.479**, lo60 0.505 → **0.503**,
lo50 0.528 → **0.526**, lo40 0.548 → **0.547**, lo30 0.566 → **0.565**, lo20 0.585 → **0.584**. This
prices the withdrawal of the drainage evidence and the two lengthening blackouts without moving the
central estimate. Upper tails are unchanged.

Deaths remain better ascertained than cases (fatal cases are conspicuous, and Signal 2 shows they are
eventually retro-confirmed); the 12-week blackout of the suspected-death channel argues for a cut, but it
is priced in the very wide 90% band rather than the median, because the observed death channel has 41
monotone days with full mirror corroboration.

**Implied true CFR** = reported CFR × (reporting_rate_cases / reporting_rate_deaths) =
0.4833 × (0.465/0.625) = 0.4833 × 0.7440 = **0.35958 → 36.0%**. Prior runs: 36.0%, 35.7%, 35.7%, 35.6%,
34.6%, 34.8% — **stable within 1.4 pp across seven runs** ✔. ~36% for BDBV with saturated care sits
sensibly between Uganda's well-managed 10% and the reported confirmed-cohort 48.3% / 64.8%. This is the
quantitative link to the CFR path in §3.1.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks:
1 − 0.695 = 0.305 ✔; 1 − 0.550 = 0.450 ✔; 1 − 0.275 = 0.725 ✔; 1 − 0.835 = 0.165 ✔; 1 − 0.415 = 0.585 ✔;
1/0.695 = 1.4388 → 1.44 ✔; 1/0.465 = 2.1505 → 2.15 ✔; 1/0.275 = 3.6364 → 3.64 ✔; 1/0.625 = 1.60 ✔;
1/0.835 = 1.1976 → 1.20 ✔; 1/0.415 = 2.4096 → 2.41 ✔. Medians map to medians; no reporting_rate reaches
1.000 (maximum 0.835); all three quantities are monotone transforms of the single reporting-rate
distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-10-04)

This is the **recoverable** part of the shortfall; §6 is the permanent part. The two partition the
missing reports: `still_unreported_+4` ≥ the §6 `underreporting_rate` for the same metric, the small
excess being backfill that lands after +4.

**Structural note — the truncation is two days deep this week.** The cohort week is Mon 2026-09-28 →
Sun 2026-10-04; data ends Friday 2026-10-02, so **5 of 7 days are observed for both metrics** and the two
missing days are Sat + Sun, worth 0.274 = **27.4%** of a case week and 0.297 = **29.7%** of a death week.
Three components remain: a 2-day calendar gap, ordinary notification / confirmation delay, and an
allowance for pipeline instability (§6 Signal 6). **Right-truncation is therefore roughly twice as deep
as last run's one-day gap**, which is the dominant reason both `unreported_this_week` values rise.

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 09-27) had R_now = 334 of a
now-published calendar-complete **383**, i.e. **12.8%** of the week was missing from the 1-day gap; the
estimated calendar-complete value (380) was **0.8% low**. For deaths, R_now = 169 of a published **192**
→ **12.0%** missing, estimate (198) **3.1% high**. The 1-day Sunday gap truncated both channels almost
identically, in line with the Sunday factors used. The method is working; the inputs this run are a
2-day gap and the corrected (flat, not draining) isolation stock.

**DRC delay shape (from the data), and what changed this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean
  days ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈ 197 retrospective
  deaths ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally *larger*
  for deaths than for cases — the asymmetry carried below.
- **One retrospective restatement this week** (the 10-01 SitRep re-issue). No other published cumulative
  changed. Because the INSP series is cumulative **by report date**, a case with onset in week W confirmed
  in week W+1 increments W+1's cumulative rather than restating W's, so the occurrence-date late
  attribution is structurally invisible and must be sized indirectly.
- Indirect sizing, and the change this week: ~833 suspects are held in isolation against ~64
  confirmations/day — roughly **13 days' worth** of confirmations unresolved, with the stock **flat**
  rather than draining (the drain was a parse artefact, §6 Signal 4). Last run trimmed the case `R_ever`
  multiplier from 1.22 to 1.20 explicitly because the stock appeared to be draining; that trim is
  **reversed**, restoring **1.22**. The death multiplier is held at **1.30** (the 07-22 asymmetry and the
  12-week-dark suspected-death channel).

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 8442 − 8116 = **326** (5 of 7 days).
- Calendar-complete estimate = 326 / 0.726 = 449.0 → **450**.
- R_ever (eventual reported for that occurrence week) = 450 × **1.22** = 549.0 → **549**. Counterweights
  keeping it well below the 07-22 precedent of ×1.53: 41 clean monotone days, full mirror corroboration
  to the anchor, and an internally smooth cohort week (max/mean 1.166, no batch).
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 549 / 0.465 = 1180.6 →
  **1181**.
- `unreported_this_week` = 1 − R_now/T = 1 − 326/1181 = 1 − 0.27604 = 0.72396 → **0.724** (last run
  0.660, with half the calendar gap).
- Permanent shortfall = 1 − 0.465 = **0.535** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.552** (0.017 above the permanent floor = the post-+4 tail; raised from
  0.015 because the isolation stock is flat rather than draining, so slightly more backfill should land
  after +4).
- Total recoverable within 4 weeks = 0.724 − 0.552 = **0.172**.
- Split, front-loaded because the +1 window closes the 2-day calendar gap outright and the demonstrated
  backfill latency is ~1 week: **64/21/9/6%** → 0.110, 0.036, 0.016, 0.010 (sum 0.172).
- Recursion: 0.724 − 0.110 = 0.614 → −0.036 = 0.578 → −0.016 = 0.562 → −0.010 = **0.552** ✔
  (≥ 0.535 ✔).

**DRC deaths arithmetic.**
- R_now = 4080 − 3924 = **156** (5 of 7 days).
- Calendar-complete = 156 / 0.703 = 221.9 → **222**.
- R_ever = 222 × **1.30** = 288.6 → **289** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry and the 12-week suspected-death blackout).
- T = 289 / 0.625 = 462.4 → **462**.
- `unreported_this_week` = 1 − 156/462 = 1 − 0.33766 = 0.66234 → **0.662** (last run 0.589).
- Permanent shortfall = 1 − 0.625 = **0.375**; `still_unreported_+4` = **0.394** (tail 0.019).
- Recoverable = 0.662 − 0.394 = **0.268** — still larger than for cases, the correct asymmetry: the death
  channel carries the bigger retrospective-confirmation component.
- Split **58/24/11/7%** → 0.155, 0.064, 0.030, 0.019 (sum 0.268).
- Recursion: 0.662 − 0.155 = 0.507 → −0.064 = 0.443 → −0.030 = 0.413 → −0.019 = **0.394** ✔
  (≥ 0.375 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution,
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The 58-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages (64/21/9/6 and 58/24/11/7) are **structural priors**.

**Quantiles.** They are derived from scenarios that vary (i) the Mon–Fri completion share over its
realised 7-week range (cases 0.63–0.78, deaths 0.62–0.76), (ii) the `R_ever` multiplier (cases 1.10–1.42,
deaths 1.15–1.52), (iii) the permanent reporting rate over its §6 90% range, and (iv) the front-load
share (45–75%). Two corner scenarios fix the case 90% range:
*low* (Mon–Fri 0.78 → W = 418, R_ever ×1.10 = 460, rr 0.60) → T = 767, unreported = 1 − 326/767 =
**0.575**; *high* (Mon–Fri 0.63 → W = 517, ×1.42 = 734, rr 0.33) → T = 2224, unreported = 1 − 326/2224 =
**0.853**; adopted 90% band **[0.572, 0.848]**. Deaths: *low* (0.76 → 205, ×1.15 = 236, rr 0.78) →
T = 303, 1 − 156/303 = **0.485**; *high* (0.62 → 252, ×1.52 = 383, rr 0.46) → T = 833, 1 − 156/833 =
**0.813**; adopted **[0.487, 0.810]**.

`still_unreported_+k` ladders are built scenario-consistently: at every quantile level q,
`still_+4(q)` = P(q) + 0.017 × P(q)/0.535 for cases (and + 0.019 × P(q)/0.375 for deaths), where P(q) is
the §6 `underreporting_rate` at the same quantile level; the recoverable pool is
R(q) = `unreported_this_week`(q) − `still_+4`(q); and `still_+k`(q) = `unreported_this_week`(q) −
c_k × R(q) with c_k = (0.64, 0.85, 0.94, 1.00) for cases and (0.58, 0.82, 0.93, 1.00) for deaths.
`late_report_fraction` ladders are the **marginal** distributions of the incremental backfill (median
0.110 / 0.036 / 0.016 / 0.010 for cases; 0.155 / 0.064 / 0.030 / 0.019 for deaths), given two-sided
lognormal shapes that widen with horizon (cases σ_dn/σ_up = 0.55/0.40, 0.60/0.45, 0.65/0.50, 0.70/0.55;
deaths 0.50/0.38, 0.55/0.42, 0.60/0.47, 0.65/0.52), because the front-load share is the dominant driver
and it is only weakly constrained. Because the quantiles come from scenarios and marginals rather than
from differencing, the identities hold **exactly at the medians** and only approximately elsewhere, as
the brief allows — but at **every** quantile level `still_unreported` is non-increasing in k and
≤ `unreported_this_week`, verified row by row (e.g. cases hi90: 0.848 ≥ 0.784 > 0.763 > 0.754 > 0.748;
lo90: 0.572 ≥ 0.408 > 0.354 > 0.330 > 0.315; deaths hi90: 0.810 ≥ 0.697 > 0.650 > 0.629 > 0.615;
deaths lo90: 0.487 ≥ 0.305 > 0.230 > 0.195 > 0.173). All fractions lie in [0, 1] ✔.
`horizon_week_ending` (10-11, 10-18, 10-25, 11-01) is identical to the numbers / turning-points / spread
`horizon_date` values ✔.

Median identities: cases 0.110 + 0.036 + 0.016 + 0.010 + 0.552 = **0.724** ✔;
deaths 0.155 + 0.064 + 0.030 + 0.019 + 0.394 = **0.662** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's weekly-level quantile ladder through the bin
   boundaries and interpolating — never by classifying the median alone. The median is only one of 19
   ladder points: at +1 the median weekly level (414 cases) sits inside `continued_trend`, yet
   `peak_decline` gets the largest share (0.32) because ~32% of the ladder lies below 369, and
   `reacceleration` gets 0.29 because ~29% lies above 473. Every row sums to 1.00 and every
   `any_substantial_change` is the exact sum of its three components ✔. The shift versus last run is
   driven entirely by the Numbers shift: the median weekly path moved from 380 → 338 → 304 → 280 → 260
   (−31.6% net) to 450 → 414 → 391 → 371 → 354 (−21.3% net), and the distribution lost its fat left tail
   (σ_dn = σ_up), which is what pushes mass out of `peak_decline` (cases 0.32/0.23/0.14/0.08 →
   0.32/0.18/0.10/0.05) and into `reacceleration` and `plateau`.
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, which is why the §6 hold (0.465 / 0.625) shifts
   nothing in §3.1. The case-vs-death ascertainment gap (0.465 vs 0.625, ratio 0.744) is exactly what
   turns the reported CFR of 48.33% into a true CFR of **36.0%** — within 1.4 pp of all six previous runs
   — and the reported death-to-case relationship in §3.1 is kept consistent with it: the forecast
   marginal CFR path (0.498 → 0.486 on the cumulative increments) extrapolates the *observed* 0.467–0.573
   band and the three-week robust 0.4862, not an assumed improvement. The one place ascertainment does
   move the counts is the +1 interval, which explicitly contains the cohort-week backfill (§7) — item 4.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the truncation-inflated total shortfall for the cohort week; the §6
   `underreporting_rate` is the permanent floor; the recoverable backfill is defined as the difference.
   `still_unreported_+4` ≥ `underreporting_rate` in both metrics by a deliberately small tail — cases
   0.552 vs 0.535 (+0.017); deaths 0.394 vs 0.375 (+0.019). Implied share of the cohort's true counts
   reported by +k (assuming the cohort's ascertainment matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.465 | deaths 1 − still_unrep | ÷ 0.625 |
   |---|---|---|---|---|
   | +1 | 0.386 | 83.0% of all reports that will ever arrive | 0.493 | 78.9% |
   | +2 | 0.422 | 90.8% | 0.558 | 89.3% |
   | +3 | 0.438 | 94.2% | 0.587 | 93.9% |
   | +4 | 0.448 | 96.3% | 0.606 | 97.0% |

   Both are plausible, and both are a few points *lower* at +1 than last run (87.7% / 83.4%), which is
   the correct consequence of a 2-day rather than 1-day calendar gap: more of the cohort week is still
   unpublished at the time of the forecast, so proportionally more of the eventual reports arrive in the
   +1 window. The brief's literal product `reporting_rate × (1 − still_unreported_+k)` gives
   0.180 / 0.196 / 0.204 / 0.208 (cases) and 0.308 / 0.349 / 0.367 / 0.379 (deaths); that product applies
   the ascertainment discount a second time to a fraction already expressed relative to *true* counts, so
   the direct column above is the coherent reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog arrival assumption is shared. The +1 increment of 538 cases
   explicitly contains the cohort-week Sat + Sun (124 of the 538, or 23.0%; deaths 66 of 268, or 24.6%),
   and §7's `late_report_+1` of 0.110 of the true cohort (≈ 0.110 × 1181 ≈ 130 cases; deaths
   0.155 × 462 ≈ 72) is the occurrence-date backfill that arrives in the same +1 window — both sit inside
   the same +1 number, built from the same Mon–Fri share (0.726 / 0.703) and the same completed cohort
   week (450 / 222). The recent *dip* (the 383-case week) is read in the light of §7 and of the measured
   ±15% weekly noise: it is **not** treated as the start of a steeper regime, which is precisely the
   correction this run makes to last run's reading. Equally, the current *rise* is not treated as a new
   upward regime — the median applies a 0.92 step down from 450 rather than carrying it forward.
5. **Spillover ↔ the rest.** Same anchor (2026-10-02), same horizon dates (10-11, 10-18, 10-25, 11-01),
   same `days_from_anchor` (9, 16, 23, 30), same hotspot read. The +1…+3 scaling fractions (0.2413,
   0.5071, 0.7594) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.1 propagates mechanically. The **×1.04 scaling** on every +4
   importation probability is the direct consequence of §3.1's weekly level rising to 450 from 380
   (sub-linear factor 1.126) offset by the lengthening neighbour zero-streak (0.93), and of §4's shift of
   mass back toward the middle. The DRC trajectory near each border enters each neighbour's number
   through that single shared incidence path: the epicentre is placed on the eastern corridor by the only
   in-repo mobility evidence (all seven DRC→Uganda PoEs, 4357 passengers/day, in **Ituri and Nord Kivu**,
   the provinces supplying the Flowminder cohort origins), so **Uganda (0.172) ≫ Rwanda (0.059) >
   South Sudan (0.051) > Burundi (0.038)** dominate, while the western and southern neighbours (RoC,
   Zambia, Angola, 0.012–0.019) are farthest from it. Uganda's own hazard model (0.049/week, from its
   15.3 zero weeks) and the incidence scaling agree to within 0.001 at every horizon — one exposure
   parameter, two views. Every non-Uganda per-neighbour 4-week probability stays below 0.06, consistent
   with §4's verdict that DRC transmission is contracting on average even though it oscillates.

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-10-06.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (8442 / 4080) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles; non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-10-06.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived from the Numbers ladder by interpolation; non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-10-06.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior |
| `forecasts/all/underreporting/2026-10-06.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-10-06.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; all fractions in [0,1]; 3 dp |

Shared-frame columns are identical across CSVs: `forecast_date` 2026-10-06; `anchor_date` 2026-10-02;
`days_from_anchor` 9/16/23/30; `horizon_date` 2026-10-11 / 10-18 / 10-25 / 11-01; `current_week_ending`
2026-10-04 with `horizon_week_ending` equal to `horizon_date` at the same +k.
Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its metadata
JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16
(640 cases / 367 deaths), fell to a low of **383 / 192** in the week to 09-27, and has **rebounded to
~450 / ~222** in the week to 10-04 — a +17.5% / +15.6% swing that is well inside the measured weekly
log-ratio noise (sd 0.147 / 0.142) and that falsifies last run's −9%/week regime call, leaving a
seven-week geometric-mean decline of **−4.9%/week (cases)** and **−6.9%/week (deaths)** and an Rt proxy of
**0.83–0.92**; the four-week central path is a moderate, decelerating decline of ~−5.8%/week to ~354
cases and ~168 deaths in the week to 2026-11-01, adding **~1654 cases and ~803 deaths** to reach
**~10096 / ~4883**, with `continued_trend` the largest bin from +2 onward, `peak_decline` the largest at
+1 (0.32 cases / 0.35 deaths) and `reacceleration` restored to 0.29 / 0.31 at +1 after last run cut it to
0.20 / 0.17 and the event promptly occurred; the reported cumulative CFR is flat at 48.33% and the
marginal CFR path is held near 0.486, so DRC reporting rates are **held** at **0.465** (cases) and
**0.625** (deaths) — a true epidemic ~2.15× the reported one with a true CFR near **36.0%**, stable across
seven runs — with the current week ~72% unreported for cases and ~66% for deaths (a 2-day calendar gap,
twice last week's), and the four-week chance that at least one of the nine land-border neighbours records
a newly confirmed case put at **~35%**, dominated by Uganda (0.172) on the Ituri / Nord-Kivu corridor.
