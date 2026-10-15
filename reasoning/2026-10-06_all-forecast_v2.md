# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-10-06 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from
the in-repo files in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits, bin widths) are flagged as
**structural priors**.

**Headline: the decline did not continue — the reported series rebounded, and last run's steep
extrapolation was wrong.** The week to 2026-09-27 published complete at **383 confirmed cases /
192 confirmed deaths** (last run's six-day completion estimate was 380 / 198 — case estimate −0.8%,
death estimate +3.1%, both good). But the current cohort week (w/e 2026-10-04, five of seven days
observed) completes to **~449 cases / ~222 deaths**, a **+17.2% / +15.6%** rebound. On the
truncation-free Mon–Fri footprint the three weeks read **356 → 256 → 326** cases and **166 → 120 → 156**
deaths: the low week was an oscillation, not a new level. The weekly case level now reads 640 (peak,
w/e 08-16) → 563 → 516 → 586 → 572 → 475 → **383** → **~449**, i.e. the series oscillates ±15–20% around
a slow downward trend of roughly **−6 to −9%/week**. The adopted central path is **−7.0%/week** from a
mean-reversion-adjusted base, not last run's "sustained −9% from 380".

**Prior-run calibration check — the first large UNDER-forecast of the run record, and the reason for
the biggest structural change this run.** The 2026-09-29 forecast's +1 (horizon 2026-10-04, 8-day window
09-27 → 10-04, anchor 09-26 = 8067 / 3901) medians were **384** new cases → cumulative 8451,
50% [8397, 8505], 90% [8332, 8597]; and **195** new deaths → cumulative 4096, 50% [4064, 4129],
90% [4027, 4188] (`forecasts/all/numbers/2026-09-29.csv`).

| metric | prior +1 median | realised 09-27→10-02 (6 of 8 days) | + Sat 10-03 & Sun 10-04 (§3.1) | total vs median | position in band |
|---|---|---|---|---|---|
| cases | 384 | 8442 − 8067 = **375** | +123 | **≈ 498** (+29.7%) | between hi80 494 and hi90 530 → ≈ **91st pct** |
| deaths | 195 | 4080 − 3901 = **179** | +66 | **≈ 245** (+25.6%) | between hi60 238 and hi70 249 → ≈ **83rd pct** |

Interpolation for cases: 90 + 5 × (498 − 494)/(530 − 494) = 90 + 0.56 = **90.6th percentile**.
Deaths: 80 + 5 × (245 − 238)/(249 − 238) = 80 + 3.18 = **83.2nd percentile**.
**The run record is now over, under, over, over, UNDER (badly).** The pattern is diagnostic: four runs
damped a fall on the assumption it was oscillation and over-forecast; the fifth retired that argument
and extrapolated the fall, and under-forecast by ~26–30%. Both errors are the *same* error — treating
the single most recent week as the level.
**What changed as a result:**
(i) the base for projection is no longer the latest week alone; it is a **65/35 blend of the completed
current week (449) and the log-linear trend fit at that week (~412)**, i.e. explicit mean reversion
(§3.1); (ii) the central weekly decline is set at **−7.0%/week**, inside the −6 to −9% range given by
the 4-, 5- and 6-week log slopes rather than at either extreme; (iii) the distributions are made
**mildly right-skewed again** (σ_up > σ_dn), reversing last run's left-skew, which was exactly backwards;
(iv) `reacceleration` is **raised** at every horizon (cases 0.19 / 0.14 / 0.10 / 0.09 against last run's
0.20 / 0.13 / 0.09 / 0.07) and `peak_decline` cut at +2…+4; (v) the spillover +4 importation
probabilities are scaled **×1.10** instead of last run's ×0.80.

**Two data-quality events this week, both logged in-repo, and one *resolution* of last run's biggest
unknown.**
1. `outdated_INSP_reports.csv` gained a **fifth** row: at 2026-10-05T00:19Z, `2026-10-01_INSP_report.pdf`
   (SitRep n°140) was superseded by `2026-10-01_n141_INSP_report.pdf`
   (post `…sitrep-n140-mve-bdbv-01-10-2026/`). The value in the series for 10-01 (8376 / 4042) is the
   superseding one. No published cumulative for any *other* date changed.
2. **Last run's single largest "could not assess" is now resolved — against last run's reading.**
   Last run could not tell whether `national_suspected_cases_in_isolation` = 453 / 446 / 474 on
   09-23 / 09-24 / 09-25 was a real halving of the isolation stock or a parse artefact, and treated it
   as neutral. It was an artefact: the *same* grid rows reported `national_cumulative_recovered_cases`
   as **70 / 56 / 43**, and those three numbers are **exactly the daily new confirmed cases** on those
   dates (7890 − 7820 = 70; 7946 − 7890 = 56; 7989 − 7946 = 43) — a column shift. Decisively, the
   isolation series returned to **773, 817, 759, 851, 842, 869, 846** over 09-26 → 10-02. The stock
   never drained; it is flat at ~830. Last run's upward nudge to the reporting rates rested on that
   drain, so it is given back in §6.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-10-02** (134 dated rows). Cases and deaths present and monotone for **41 consecutive days** (08-23 → 10-02), except deaths blank on 09-16. `recovered` and `in_isolation` now present on every day 09-26 → 10-02 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-10-02** for cases **8442**, deaths **4080**, recovered **2213**, in-isolation **846** — matching the CSV's 10-02 row on all four columns. `insp_fallback` for **2026-10-01** (SitRep n°141, `insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`). `suspected_cases` / `…_under_investigation` still stale at **2026-08-04/05** (270; 13393 / 14673); `suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative **20**; last non-zero day **2026-06-21**; 37 consecutive zero days to the feed end |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, current_admissions 0, active_contacts 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 70 days ago"** (was 63 last run), `case_series_end` 2026-07-28, 66 rows → the Uganda feed has not refreshed for **ten weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga **1308**, Mutwanga/Mpondwe **1047**, Mahagi/Goli **593**, Aru/Vurra **566**, Ariwara/Odramacaku **448**, Boga/Ntoroko Main **264**, Binza/Busanza **131**; total **4357/day**, all in **Ituri (4 PoEs) and Nord Kivu (3)**. `flowminder_short_trips` cohort origin zones: **Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri)** and **Beni, Butembo, Katwa (Nord-Kivu)**. Snapshot unchanged since `checked_at` 2026-07-27 |
| `data/processed/outdated_INSP_reports.csv` | Now **5** logged SitRep supersessions; newest moved **2026-10-05** (the 10-01 n°140 → n°141 re-issue) |
| `reasoning/2026-09-29_all-forecast.md` | Prior companion — used as a prior and a calibration check, not copied |
| `forecasts/all/{numbers,spread,underreporting,future_underreporting}/2026-09-29.csv` | Prior quantiles, scored above and in §§4–7 against what has since been published |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts,
isolation occupancy and the investigation backlog are used only as ascertainment/capacity signals and
are never added to the forecast target.

**Authority ordering and disagreements resolved.** INSP SitReps are primary; the GitHub mirror derives
from the same SitReps. This run they **agree exactly wherever both are populated** — the mirror's
`latest_date` is now **2026-10-02** for all four populated columns and equals the CSV's 10-02 row. The
only intra-INSP conflict is the 10-01 report re-issue (superseding n°141 value used). The 09-23/24/25
grid mis-read is now diagnosed (headline item 2) and never touched the forecast target, since the
`recovered` column was correctly left blank for those dates and the confirmed columns are internally
consistent. The `github_parser_conflicts` uniform `github_retained` resolution and the two
`insp_parser_preferred_overrides` (08-08, 08-25) are inherited unchanged. There are no WHO or
aggregator series in the repo.

**Interpolations still required:** one, far from the window — **2026-06-28 has no row**; 06-27
(1274 / 360) and 06-29 (1333 / 399) → 1303.5 / 379.5. Deaths are blank on **2026-09-16** (cases 7475
present); not a Sunday and not inside any forecast interval, so no repair is needed — weekly death
differences are taken Sunday-to-Sunday. The single *estimate* inside the window is the incomplete week
ending Sunday **2026-10-04**, completed from five observed days by the Saturday and Sunday factors in
§3.1 — a completion, not a repair.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-10-06** (pipeline runtime contract); information cutoff **2026-10-06T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday (2024-01-01 Monday; 2024 leap, 366 d → 2025-01-01 Wednesday;
  365 d → 2026-01-01 Thursday). 2026 not a leap year; cumulative day counts through Sep = 273.
  doy(10-06) = 279; (279 − 1) mod 7 = 278 − 273 = 5 → Thu+5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(10-04) = 277; 276 mod 7 = 3 → Thu+3 = **Sunday** ✔.
  doy(10-02) = 275; 274 mod 7 = 1 → **Friday** ✔.
- **Forecast country = DRC only.** Other countries enter only through the spillover deliverable (§5).
- `anchor_date` = **2026-10-02** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths (GitHub mirror and INSP agree). **Anchor: 8442 confirmed cases, 4080 confirmed
  deaths.** Single shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-10-06.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +1 | 2026-10-11 | **9** | 10-03 → 10-11 | **9 days** |
| +2 | 2026-10-18 | **16** | 10-12 → 10-18 | 7 days |
| +3 | 2026-10-25 | **23** | 10-19 → 10-25 | 7 days |
| +4 | 2026-11-01 | **30** | 10-26 → 11-01 | 7 days |

  Day-of-week: doy(10-11) = 284, 283 mod 7 = 3 → Sunday; 10-18 doy 291, 290 mod 7 = 3; 10-25 doy 298,
  297 mod 7 = 3; 11-01 doy 305, 304 mod 7 = 3 — all Sundays ✔.
  days_from_anchor = 284 − 275 = 9; 291 − 275 = 16; 298 − 275 = 23; 305 − 275 = 30 ✔.
  The **+1 bridging interval is 9 days**: the unpublished Saturday 10-03 and Sunday 10-04 (which close
  the cohort week) plus the full calendar week 10-05 → 10-11. None of it is observed.
- `current_week_ending` (late-reporting cohort) = **2026-10-04**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-09-28 → Sun 2026-10-04. **5 of 7 days observed for both metrics**
  (09-28 … 10-02); the two missing days are Saturday and Sunday, worth ~27% of a case week and ~30% of a
  death week. Its horizons +1…+4 end 10-11, 10-18, 10-25, 11-01 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Unchanged from last run. Countries with only isolated imported or medevac
  cases and no DRC land border (e.g. Kenya) are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  slow decline is attributed to non-pharmaceutical response (case finding, isolation, safe burial),
  sustained case-management throughput (§3.1 d) and depletion of the initial chains after 20 weeks.
  The repo gives no quantitative measure of response intensity, so the *size* of the non-pharmaceutical
  effect is inferred only from the observed incidence and death trajectories — stated as a limitation.

---

## 3. Deliverable 1 — Numbers

### 3.1 Weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns. Only 06-28 is interpolated; 10-04 is
completed from five observed days.

**Day-of-week factors (the completion parameters).** Day increment ÷ mean daily rate of the week it
closes. Now computed over **seven** complete weeks (w/e 08-16 … w/e 09-27).

*Cases — Saturday:* 08-15 102/91.43 = 1.116; 08-22 56/80.43 = 0.696; 08-29 96/73.71 = 1.302;
09-05 82/83.71 = 0.980; 09-12 87/81.71 = 1.065; 09-19 58/67.86 = 0.855; **09-26 78/54.71 = 1.426**.
Mean 7.440/7 = **1.063**; last four 4.326/4 = 1.082. **Adopted 1.05.**
*Cases — Sunday:* 0.831, 0.870, 0.800, 0.980, 0.710, 0.899, **0.896**. Mean 5.986/7 = **0.855**;
last four 0.871. **Adopted 0.86.**
*Deaths — Saturday:* 53/52.43 = 1.011; 36/43.14 = 0.834; 49/38.57 = 1.270; 41/39.43 = 1.040;
38/40.57 = 0.937; 23/31.71 = 0.725; **49/27.43 = 1.786**. Mean 7.603/7 = **1.086**. **Adopted 1.08.**
*Deaths — Sunday:* 1.011, 0.881, 1.011, 1.293, 0.863, 1.041, **0.838**. Mean 6.938/7 = **0.991**.
**Adopted 1.00.** The death channel keeps a weekend *surplus* against the case channel's Sunday deficit,
because death registration is less lab-dependent than confirmation.

**Completing the cohort week 2026-10-04 (two days missing, Sat + Sun).**
- Cases: five observed days 09-28 … 10-02 sum to 8442 − 8116 = **326** (55, 53, 76, 76, 66).
  With Sat+Sun = (1.05 + 0.86) × W/7 = 0.272857 W: W(1 − 0.272857) = 326 → 0.727143 W = 326 →
  W = **448.3**.
  *Cross-check by the Mon–Fri share.* Mon–Fri ÷ week for the seven complete weeks: 462/640 = 0.722;
  437/563 = 0.776; 361/516 = 0.700; 422/586 = 0.720; 427/572 = 0.747; 356/475 = 0.749; 256/383 = 0.669.
  Mean 5.083/7 = **0.7261** → W = 326/0.7261 = **449.0**; last four 0.7213 → 452.0.
  **Adopted W = 449**, with Sat ≈ 1.05 × 449/7 = 67 and Sun ≈ 0.86 × 449/7 = 56; 326 + 67 + 56 = 449 ✔.
  Remainder still to be published for that week = **123** cases. cases(10-04) ≈ **8565**.
- Deaths: five observed days sum to 4080 − 3924 = **156** (30, 28, 36, 24, 38).
  With Sat+Sun = (1.08 + 1.00) × W/7 = 0.297143 W: 0.702857 W = 156 → W = **221.9**.
  Cross-check by Mon–Fri share: 261/367 = 0.711; 228/302 = 0.755; 182/270 = 0.674; 184/276 = 0.667;
  211/284 = 0.743; 166/222 = 0.748; 120/192 = 0.625. Mean 4.923/7 = **0.7033** → 156/0.7033 = **221.8**.
  **Adopted W = 222**, Sat ≈ 34, Sun ≈ 32; 156 + 34 + 32 = 222 ✔. Remainder = **66** deaths.
  deaths(10-04) ≈ **4146**.

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-07-26 | 3262 | 839 raw / **548** batch-adj | 1437 | 470 raw / **273** adj | 0.498 adj |
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-08-23 | 5584 | **563** | 2680 | **302** | 0.536 |
| 2026-08-30 | 6100 | **516** | 2950 | **270** | 0.523 |
| 2026-09-06 | 6686 | **586** | 3226 | **276** | 0.471 |
| 2026-09-13 | 7258 | **572** | 3510 | **284** | 0.497 |
| 2026-09-20 | 7733 | **475** | 3732 | **222** | 0.467 |
| 2026-09-27 | 8116 | **383** (est. was 380) | 3924 | **192** (est. was 198) | 0.501 |
| 2026-10-04 | 8565\* | **449\*** | 4146\* | **222\*** | 0.494\* |

\* Sat+Sun-completed from five observed days.

**Daily arithmetic for the cohort week (no batch artefact).**
- Case increments 09-28 … 10-02: **55, 53, 76, 76, 66**; mean 65.2/day; max/mean = 76/65.2 = **1.166**
  (contrast 07-22, where max/mean ≈ 5 — the demonstrated batch-release signature). The smoothest
  five-day run in the recent record.
- Death increments: **30, 28, 36, 24, 38**; mean 31.2/day; max/mean = 38/31.2 = **1.218**. No batch.
- **Mon–Fri totals by week (truncation-free, like-for-like):** cases 356 (w/e 09-13 week → actually
  w/e 09-20) → 256 (w/e 09-27) → **326** (w/e 10-04); ratios 0.719 then **1.273**. Deaths 166 → 120 →
  **156**; ratios 0.723 then **1.300**. **This is the observation that retires last run's "the decline is
  confirmed and steeper than allowed" argument.** The fall and the rebound are of almost identical
  magnitude in both channels, which is the signature of oscillation around a trend, not of a regime
  change in either direction.

**Growth — the central finding.**
- Weekly mean daily case rate: 91.43 (08-16 peak) → 80.43 → 73.71 → 83.71 → 81.71 → 67.86 → **54.71
  (09-27)** → **64.14 (10-04 est)**. Week-on-week ratios 0.880, 0.917, 1.136, 0.976, 0.830, 0.806,
  **1.172**.
- **Rolling 7-day windows aligned to the anchor** (cum(d2) − cum(d1−1)), truncation-free:
  08-29…09-04 = 6522 − 5945 = **577**; 09-05…09-11 = 7113 − 6522 = **591**; 09-12…09-18 = 7614 − 7113 =
  **501**; 09-19…09-25 = 7989 − 7614 = **375**; **09-26…10-02 = 8442 − 7989 = 453**.
  Ratios 1.024, 0.848, 0.749, **1.208**. Log-linear slope on these five = **−0.0939/wk (−9.0%)**
  (Σ(x−x̄)(y−ȳ) = −0.93879, Σ(x−x̄)² = 10).
- **Interpolation-free 14-day comparison.** 09-19→10-02 = 8442 − 7672 = **770** (55.0/day);
  09-05→09-18 = 7614 − 6604 = **1010** (72.1/day); 08-22→09-04 = 6522 − 5458 = **1064** (76.0/day).
  Two-week ratios 0.9492 and 0.7624 → per week √0.9492 = 0.9743 and √0.7624 = 0.8732; mean **0.924 →
  −7.6%/week**.
- **Log-linear regression on the weekly case level** (ln y on x = 0, 1, …):
  - 3 points 475, 383, 449: ȳ = 6.072791; Σ(x−x̄)(y−ȳ) = −0.056292, Σ(x−x̄)² = 2 → **−0.0281/wk = −2.8%**
  - 4 points 572, 475, 383, 449: ȳ = 6.141878; Σ = −0.470814, Σ = 5 → **−0.0942/wk = −9.0%**
  - 5 points 586, 572, 475, 383, 449: ȳ = 6.188166; Σ = −0.933698, Σ = 10 → **−0.0934/wk = −8.9%**
  - 6 points 516, 586, 572, 475, 383, 449: ȳ = 6.197823; Σ = −1.078550, Σ = 17.5 → **−0.0616/wk = −6.0%**
- **Three-week moving averages** (the cleanest de-oscillated view): 573, 555, 558, 544, 477, **436**.
  (436/573)^(1/5): ln 0.7609 = −0.27327, /5 = −0.05465 → **−5.3%/week**; over the last three steps
  (436/558)^(1/3): ln 0.7814 = −0.24665, /3 = −0.08222 → **−7.9%/week**.
- **Rt proxy**, R ≈ exp(2 × weekly log-growth) with a ~2-week EVD generation interval:
  3-wk → exp(−0.0562) = **0.945**; 4-wk → exp(−0.1883) = **0.828**; 5-wk → exp(−0.1867) = **0.830**;
  6-wk → exp(−0.1233) = **0.884**; rolling-7 slope → 0.829. **Adopted read: Rt ≈ 0.83–0.95**
  (last run 0.72–0.85; two runs ago 0.88–0.96). Halving time at the adopted central −7.0%/week =
  ln2/0.0726 = **9.5 weeks**.
- **Deaths.** Weekly level 367 → 302 → 270 → 276 → 284 → 222 → **192** → **~222**; ratios 0.823, 0.894,
  1.022, 1.029, 0.782, 0.865, **1.156**. Rolling 7-day: 08-29…09-04 = **272**; 09-05…09-11 = **262**;
  09-12…09-18 = **239**; 09-19…09-25 = **176**; **09-26…10-02 = 228**; ratios 0.963, 0.912, 0.736,
  **1.295**; log-linear slope on the five = **−0.0751/wk (−7.2%)**.
  Log-linear on weekly levels: 3 points (222, 192, 222) → **0.0%/wk**; 4 points (284, 222, 192, 222) →
  −0.0884/wk (**−8.5%**); 5 points → −0.0827/wk (**−7.9%**); 6 points → −0.0661/wk (**−6.4%**).
  Adopted death regime: **an established decline of −6 to −8.5%/week**, matching the case channel.
- Adopted current level: the completed cohort week, **449 cases / 222 deaths (64.1 / 31.7 per day)**.
  Corroborating case estimates: rolling-7 453 (64.7/day), five-day Mon–Fri 65.2/day, 14-day 55.0/day.

**Interpretation and the counterweights that shape the bands.**
(a) **The rebound is real reported transmission, not a case-side artefact.** Deaths rebounded with cases
    (+15.6% vs +17.2% week-on-week; rolling-7 +29.5% vs +20.8%). A lab backlog or testing surge moves
    cases without moving deaths; these moved together. This is the same symmetry test applied in the
    opposite direction two runs ago, and it is why the rebound is taken at close to face value.
(b) **The isolation-stock signal is now clean, and it is mildly adverse.**
    `national_suspected_cases_in_isolation` weekly means: 855.6 (w/e 09-13, 7 days) → 902.7 (09-20,
    7 days) → **828.5** (09-27, the four trustworthy days 839, 885, 773, 817) → **833.4** (w/e 10-04,
    5 days: 759, 851, 842, 869, 846). The stock is **flat at ~830**, not draining (last run's "it
    halved" reading is now disproved — headline item 2). Suspects held per unit of weekly confirmed
    incidence: 1.50 → 1.90 → 2.16 → **1.86**. Against ~64 confirmations/day that is ~13 days' worth of
    unresolved suspects — a standing releasable pool, and the main reason the **right** tail is fattened
    this run.
(c) The investigation queue's last reading (14673 on 08-05) is **58 days stale**; 14673/8442 = **1.74:1**
    against cumulative confirmations — an apparent improvement that is purely an artefact of a frozen
    numerator. A large releasable pool may remain, with the 07-22 batch as a demonstrated release
    mechanism → **upside batch risk that cannot be ruled out or sized**.
(d) **Case-management throughput is flat.** Cumulative recovered 2070 (09-26) → 2213 (10-02): 143 over
    6 days = **23.8/day**, unchanged from the 23–26/day of the last six weeks. No justification for
    assuming a sharply falling marginal CFR.
(e) **Active-case proxy (cases − deaths − recovered) is edging up again.** 2022 (09-13), 2094 (09-19),
    2090 (09-22), 2096 (09-26), **2149 (10-02)** — +53 over six days ≈ **+2.9%/week**, against +1.9%
    last run. Arithmetic for the current week: 449 new − 222 deaths − ~167 recovered = **+60**. The pool
    is not shrinking; the epidemic is resolving slowly, not collapsing.

**Read adopted:** the reported epidemic peaked in the week to 2026-08-16 (640), and has since fallen on
trend at roughly **−6 to −9%/week** while oscillating ±15–20% week to week; the current level is
**~449 confirmed cases/week (~64/day)** with the death curve at **~222/week**. Rt proxy 0.83–0.95. No
pharmaceutical effect invoked.

**Central path (cases) — explicit mean reversion.** The base for projection is **not** the latest week
alone. Trend-fitted values at w/e 10-04: from the 5-point regression, intercept = 6.188166 + 2 × 0.09337
= 6.374906, at x = 4 → 6.374906 − 0.37348 = 6.001426 → **403.7**; from the 6-point regression,
intercept = 6.197823 + 2.5 × 0.061631 = 6.351901, at x = 5 → 6.351901 − 0.308155 = 6.043746 → **421.2**;
mean **412**. Observed completion **449**. One-week-ahead target =
0.6 × (449 × 0.93 = 417.6) + 0.4 × (412 × 0.93 = 383.2) = 250.6 + 153.3 = 403.9 → **405**.
Thereafter a sustained −7%/week decelerating slightly as the epidemic thins into residual chains (the
standard tail behaviour as Rt approaches 1 from below).

| week ending | weekly level | derivation |
|---|---|---|
| 2026-10-04 | **449** (est) | completed cohort week |
| 2026-10-11 | **405** | mean-reversion blend above (ratio 0.902 on 449) |
| 2026-10-18 | **377** | 405 × 0.93 = 376.7 |
| 2026-10-25 | **354** | 377 × 0.94 = 354.4 |
| 2026-11-01 | **336** | 354 × 0.95 = 336.3 |

Net change at +4: 336/449 = **0.748 → −25.2%**, i.e. **−7.0%/week** on average
(ln 0.74833 = −0.28991, /4 = −0.07248 → ratio 0.9301).
- **+1 (9 days, 10-03 → 10-11):** the unpublished Sat 10-03 (**67**) + Sun 10-04 (**56**) = **123**, plus
  the week ending 10-11 (**405**) = **528**.
- +2: **377**; +3: **354**; +4: **336**.
Cumulative cases = 8442 + 528 = **8970**; +377 = **9347**; +354 = **9701**; +336 = **10037**.
Σ of the four `new` medians = 528 + 377 + 354 + 336 = **1595** = 10037 − 8442 ✔.
Sanity in daily terms: 1595 over 30 days = 53.2/day against the current 64.7/day — the window average
sits 18% below today, as a −7%/week path over 4.3 weeks requires.

**Central path (deaths)**, from a data-estimated marginal CFR applied to the case path. Observed
same-interval reported CFR: 0.573, 0.536, 0.523, 0.471, 0.497, 0.467, **0.501**, **0.494 (10-04 est)**.
Robust four-week (284 + 222 + 192 + 222)/(572 + 475 + 383 + 449) = 920/1879 = **0.4896**;
three-week 636/1307 = **0.4866**; two-week 414/832 = **0.4976**.
Adopted marginal CFR path **0.488, 0.484, 0.480, 0.477** — anchored on the four-week robust 0.4896 and
easing only gently, because the outcome-based CFR is improving ~0.3 pp/week (below) while recoveries are
flat (§3.1 d).
- **+1 (9 days):** the remainder of w/e 10-04 (Sat 34 + Sun 32 = **66**) + 0.488 × 405 = 197.6 →
  66 + 198 = **264**
- **+2:** 0.484 × 377 = 182.5 → **182**  •  **+3:** 0.480 × 354 = 169.9 → **170**  •
  **+4:** 0.477 × 336 = 160.3 → **160**
Cumulative deaths: 4080 + 264 = **4344**; +182 = **4526**; +170 = **4696**; +160 = **4856**.
Σ of the four `new` medians = **776** = 4856 − 4080 ✔. Weekly death levels: 222 (now) → **198**
(w/e 10-11, = 264 − 66) → 182 → 170 → 160; net at +4 = 160/222 = **−27.9%**, slightly steeper than the
case net (−25.2%) because the marginal CFR eases by 1.1 pp over the window.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 4080/8442 = **48.33%**. Recent: 3901/8067 = 48.36%
  (09-26), 3924/8116 = 48.35% (09-27), 4042/8376 = 48.26% (10-01), **48.33%** (10-02) — flat inside a
  48.2–48.4% band for five weeks.
- Outcome-based (resolved only): 4080/(4080 + 2213) = **64.84%** (10-02), from 3901/5971 = 65.33%
  (09-26), 3779/5730 = 65.95% (09-22), 68.08% (08-30) — improving ~0.3 pp/week.
- Forecast marginal CFR on the cumulative increments: +1 264/528 = **0.500**; +2 446/905 = **0.493**;
  +3 616/1259 = **0.489**; +4 776/1595 = **0.487** — all inside the observed same-interval range
  0.467–0.573 ✔, converging on the four-week robust 0.4896.
- Forecast cumulative CFR path: 4344/8970 = 48.43% → 4526/9347 = 48.42% → 4696/9701 = 48.41% →
  4856/10037 = **48.38%** — essentially flat from 48.33% ✔.
- **Band corners stay in band.** Marginal CFR at the +4 cumulative-increment corners:
  lo90 490/1057 = 0.464; lo50 643/1348 = 0.477; median 0.487; hi50 956/1926 = 0.496;
  hi90 1292/2528 = 0.511. At +1: lo90 193/406 = 0.475; hi90 370/704 = 0.526. Only the extreme lo90
  corner (0.464) sits marginally below the observed minimum 0.467, and the corners are not joint draws,
  so this is noted rather than corrected.

### 3.2 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the *cumulative
increment* path. The increment at each horizon is given a two-sided lognormal shape,
quantile = median × exp(σ·z) with **σ_up > σ_dn** — the right tail is the wider one this run, reversing
last run's left skew, because (i) the realised +1 landed at the ~91st percentile of a left-skewed band,
(ii) the suspect pool is flat at ~830 with the 07-22 batch a demonstrated release mechanism (§3.1 b, c),
and (iii) a counting process bounded below by zero is naturally right-skewed. The skew is kept **mild**
(σ_up − σ_dn = 0.015–0.030) because four of the six previous runs over-forecast.
Standard-normal z at the required percentiles: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842,
25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253, 45th −0.126, 50th 0, mirrored above.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1600 / 0.1750 | 0.1950 / 0.2150 | 0.2250 / 0.2500 | 0.2500 / 0.2800 |
| cases, weekly `new` | (= +1 increment) | 0.2150 / 0.2350 | 0.2500 / 0.2750 | 0.2800 / 0.3100 |
| deaths, cumulative increment | 0.1900 / 0.2050 | 0.2250 / 0.2450 | 0.2550 / 0.2800 | 0.2800 / 0.3100 |
| deaths, weekly `new` | (= +1 increment) | 0.2450 / 0.2650 | 0.2800 / 0.3050 | 0.3100 / 0.3400 |

Worked example (cases +1, median 528): lo90 = 528 × exp(−1.645 × 0.16) = 528 × exp(−0.26320) =
528 × 0.76858 = 405.8 → **406**; hi90 = 528 × exp(1.645 × 0.175) = 528 × exp(0.287875) = 528 × 1.33358
= 704.1 → **704**; lo50 = 528 × exp(−0.674 × 0.16) = 528 × 0.89777 = 474.0 → **474**;
hi50 = 528 × exp(0.674 × 0.175) = 528 × 1.12519 = 594.1 → **594**.
Cumulative = 8442 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔.
Direct sanity check on the +1 band: the near-pinned Sat+Sun remainder (123, ±~25%) plus a weekly level
with a 90% range of roughly [300, 560] around 405 gives [~405, ~690]; the adopted [406, 704] matches.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band: −23.1/+33.3% at +1 → −33.7/+58.5% at +4)
   because trend uncertainty compounds: each extra week multiplies an uncertain ratio, and the realised
   ratios over the last five weeks span 0.749–1.208.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −36.9/+66.7% vs +4 cumulative increment −33.7/+58.5%), because a single week's count is noisier than
   a four-week aggregate, in which week-to-week oscillation partly averages out. This run's evidence
   makes that argument stronger than ever: single weeks move ±20%, four-week sums move far less.
3. *Deaths are wider than cases at the same horizon and type* (σ +0.03 at +1, +0.03 at +2/+3, +0.03 at
   +4), because the counts are ~half the size (more Poisson noise) and because retrospective death
   confirmation adds a lumpier arrival process — evidenced by the 49 on 09-26 (1.74× that week's mean)
   and by the 07-22 event's proportionally larger death uplift.
4. The +1 band is **narrower than last run's in relative terms** (−23.1/+33.3% vs −31.0/+38.0%) because
   five of the seven cohort-week days are observed and the completion rests on two well-populated
   day-of-week factors; the +4 band is **comparable** (−33.7/+58.5% vs −40.9/+61.1%) with the mass
   shifted right.

Sanity in daily terms: +4 cumulative increment lo90 1057 over 30 days = 35.2/day (−46% on the current
64.7/day → a sustained ~−17%/week slide) and hi90 2528 = 84.3/day (+30% → the decline stalls and
reverses, or a backlog release lands). +4 weekly-new hi90 560 = 1.25 × the current 449 — a full return
above the August trough level is retained at 5% probability, not excluded.

**Monotonicity checks (all ✔).** Case cumulative increments are non-decreasing across horizons at every
quantile: lo90 406/657/870/1057; lo50 474/794/1082/1348; median 528/905/1259/1595;
hi50 594/1046/1490/1926; hi90 704/1289/1900/2528. Deaths: lo90 193/308/405/490; lo50 232/383/519/643;
median 264/446/616/776; hi50 303/526/744/956; hi90 370/667/976/1292. Cumulative levels therefore exceed
the anchor (8442 / 4080) and are non-decreasing across horizons at every quantile ✔. All values are
non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). The regimes are defined on the new-case
and new-death curves, never on the cumulative series, and each metric's regime is read from its own
series.

### 4.1 Current dynamics (both metrics)

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 10-04) | **449** (5/7 days observed) | **222** (5/7) |
| last two w/w ratios | 0.806, **1.172** | 0.865, **1.156** |
| rolling-7 ratios (last two) | 0.749, **1.208** | 0.736, **1.295** |
| Mon–Fri, truncation-free | 356 → 256 → **326** (0.719, **1.273**) | 166 → 120 → **156** (0.723, **1.300**) |
| 3 / 4 / 5 / 6-wk log slopes | −2.8% / −9.0% / −8.9% / −6.0% per wk | 0.0% / −8.5% / −7.9% / −6.4% |
| 3-week moving average slope | −5.3% (5 steps) / −7.9% (3 steps) | — |
| Rt proxy = exp(2·slope) | **0.83 – 0.95**, adopted central **0.87** | 0.84 – 1.00, adopted central **0.87** |
| halving time at adopted median | 9.5 weeks | 8.5 weeks |
| batch artefact in cohort week? | no (max/mean 1.166) | no (max/mean 1.218) |

`continued_trend` therefore means **"the established decline of roughly −5 to −10%/week persists"**.
This is the sixth re-basing of the term (four runs ago −4 to −6%/wk; three runs ago −1 to −4%; two runs
ago 0 to −3.5%; last run −10 to −20%), stated explicitly so the files are comparable. `peak_decline` =
a materially **steeper** fall than that; `plateau` = the decline **stops** (net change within a small
band around zero); `reacceleration` = a clear net **upward** move.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now (cases 449, deaths 222). The `peak_decline`
boundary is **0.82^k × now** for both metrics — 0.82 is roughly the steepest clean single-week ratio in
the recent record (cases 0.806 at w/e 09-27; deaths 0.782 at w/e 09-20), so the bin means "that steepest
observed weekly fall, sustained for k weeks", which is about double the adopted central rate. The
`plateau` band is **±5 / 9 / 12 / 15%** at +1/+2/+3/+4 — widening with horizon because a larger absolute
net change is needed to count as "substantial" over a longer window (structural prior, unchanged from
previous runs for comparability). `continued_trend` is everything in between.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 368 | 368–427 | 427–472 | 472 | 182 | 182–211 | 211–233 | 233 |
| +2 | 302 | 302–409 | 409–489 | 489 | 149 | 149–202 | 202–242 | 242 |
| +3 | 248 | 248–395 | 395–503 | 503 | 122 | 122–195 | 195–249 | 249 |
| +4 | 203 | 203–382 | 382–516 | 516 | 100 | 100–189 | 189–255 | 255 |

(Arithmetic: 449 × 0.82 = 368.2; × 0.6724 = 301.9; × 0.551368 = 247.6; × 0.45212 = 203.0.
222 × 0.82 = 182.0; × 0.6724 = 149.3; × 0.551368 = 122.4; × 0.45212 = 100.4.
Plateau edges 449 × 0.95/1.05 = 426.6/471.5; × 0.91/1.09 = 408.6/489.4; × 0.88/1.12 = 395.1/502.9;
× 0.85/1.15 = 381.7/516.4. Same for deaths on 222.)

**The probabilities are the Numbers predictive mass in each bin — not free-hand.** For +2…+4 the weekly
`new` quantile ladder from §3.2 *is* the weekly level at the horizon, so the bin probability is read by
linear interpolation between adjacent quantiles. For +1 the weekly level is the 9-day increment minus
its Sat-10-03 + Sun-10-04 component, which scales with the path: weekly level ≈ **0.767 × (+1 new)** for
cases (123/528 = 0.2330) and **0.750 × (+1 new)** for deaths (66/264 = 0.2500).

*Worked example — cases +1.* The +1 new ladder × 0.767 gives levels 311.4, 329.8, 342.8, 353.6, 363.6,
372.8, 381.2, 388.9, 397.3, **405.0**, 414.2, 423.4, 433.4, 444.1, 455.6, 469.4, 485.5, 507.0, 539.9 at
the 5th…95th percentiles.
P(level < 368) = 25 + 5 × (368 − 363.6)/(372.8 − 363.6) = 25 + 2.39 = **27.4%** → `peak_decline` 0.27.
P(level < 427) = 60 + 5 × (427 − 423.4)/(433.4 − 423.4) = 60 + 1.80 = **61.8%** → `continued_trend`
0.618 − 0.274 = 0.344 → **0.35** (rounded up to close the row to 1.00).
P(level < 472) = 80 + 5 × (472 − 469.4)/(485.5 − 469.4) = 80 + 0.81 = **80.8%** → `plateau`
0.808 − 0.618 = **0.19**; `reacceleration` = 1 − 0.808 = **0.19**. Sum 1.00 ✔.

*Worked example — cases +4.* Ladder 212, 235, 251, 265, 278, 290, 302, 313, 324, **336**, 349, 363, 379,
395, 414, 436, 463, 500, 560. The PD boundary 203 lies below the 5th percentile, so it is read off the
lognormal directly: z = ln(203/336)/0.28 = (−0.50384)/0.28 = −1.799 → Φ = **3.6%**.
P(< 382) = 65 + 5 × (382 − 379)/16 = **65.9%**; P(< 516) = 90 + 5 × (516 − 500)/60 = **91.3%**.
→ PD **0.04**, CT 0.659 − 0.036 = **0.62**, PL 0.913 − 0.659 = **0.25**, RA 1 − 0.913 = **0.09**.

*Worked example — deaths +1.* The +1 new ladder × 0.750 gives 144.8, 155.3, 162.8, 168.8, 174.0, 179.3,
183.8, 189.0, 193.5, **198.0**, 203.3, 208.5, 214.5, 220.5, 227.3, 235.5, 244.5, 257.3, 277.5.
P(< 182) = 30 + 5 × (182 − 179.3)/4.5 = **33.0%** → PD 0.33; P(< 211) = 60 + 5 × (211 − 208.5)/6.0 =
**62.1%** → CT **0.29**; P(< 233) = 75 + 5 × (233 − 227.3)/8.2 = **78.5%** → PL **0.16**;
RA = **0.22**. Sum 1.00 ✔.

**DRC cases**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.35 | 0.19 | 0.19 | 0.27 | 0.65 |
| +2 | 0.48 | 0.14 | 0.23 | 0.15 | 0.52 |
| +3 | 0.58 | 0.10 | 0.24 | 0.08 | 0.42 |
| +4 | 0.62 | 0.09 | 0.25 | 0.04 | 0.38 |

**DRC deaths** (same method; +2 P(< 149) = 20.8%, P(< 202) = 65.0%, P(< 242) = 85.6%;
+3 P(< 122) = 11.9%, P(< 195) = 67.5%, P(< 249) = 89.4%; +4 P(< 100) from the lognormal
z = ln(100/160)/0.31 = −1.516 → 6.5%, P(< 189) = 68.9%, P(< 255) = 91.2%)

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.29 | 0.22 | 0.16 | 0.33 | 0.71 |
| +2 | 0.44 | 0.14 | 0.21 | 0.21 | 0.56 |
| +3 | 0.55 | 0.11 | 0.22 | 0.12 | 0.45 |
| +4 | 0.62 | 0.09 | 0.22 | 0.07 | 0.38 |

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. Where the raw interpolated values
summed to 0.99 or 1.01, the single largest rounding residue was adjusted (cases +1 CT 0.344 → 0.35;
cases +2 CT 0.485 → 0.48; deaths +3 CT 0.556 → 0.55; deaths +4 PD 0.065 → 0.07) and the adjustment is
noted here.

**Reading the pattern.**
- `continued_trend` **rises** with horizon (0.35 → 0.62 for cases) and `peak_decline` falls. This is a
  direct arithmetic consequence of the bin construction, not a change of view: at +1 the CT bin spans
  only 368–427 (−18% to −5%), a window that one week's ±20% oscillation easily overshoots, whereas at +4
  it spans 203–382, which covers most of the predictive mass. Point-in-time probabilities need not be
  monotone and here they are strongly non-monotone ✔.
- `reacceleration` is **raised** at every horizon (cases 0.19/0.14/0.10/0.09 against last run's
  0.20/0.13/0.09/0.07; deaths 0.22/0.14/0.11/0.09 against 0.17/0.11/0.07/0.05), because the in-repo
  precedent last run relied on to cut it — "the fall is confirmed by two truncation-free Mon–Sat
  comparisons" — was tested this week and failed: the identical footprint produced a **+27% / +30%
  rebound**. It is not raised further because the 4-, 5- and 6-week slopes all remain clearly negative
  and no week since 08-16 has exceeded the peak.
- `peak_decline` is the **largest bin for deaths at +1 (0.33)** and the second largest for cases (0.27).
  That is the mechanical consequence of a median that applies mean reversion (−9.8% for cases in week 1)
  sitting close to a bin boundary set at the *observed* steepest −18%: a meaningful share of paths simply
  revert further than the median. Reporting artefacts can move these regimes — the regimes are defined on
  the reported series — and a partial backlog release from the ~830 standing suspect pool (§3.1 b) would
  push mass from PD into PL/RA.
- **Death `any` exceeds case `any` at +1…+3** (0.71/0.56/0.45 vs 0.65/0.52/0.42) and ties at +4, because
  the death-side bands are wider (σ +0.03) so more mass falls outside the narrow CT corridor, and
  because the death channel's 3-week slope is exactly 0.0%/week, i.e. its "established trend" is the
  least well identified of the two.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened, repeatedly, and produced onward generations;
   P(onward | importation) is demonstrably not small (5/15 = 0.33 at national level).
2. *Base rate (in-repo).* Across 20.1 weeks (2026-05-14 → 2026-10-02 = 141 days) in which DRC reached
   8442 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the
   first ~6 weeks; Uganda's last case was **2026-06-21**, i.e. **103 days** before the anchor and
   **107 days** before the forecast date. **Eight of the nine neighbours have recorded no case in
   ~20 weeks.** A strong and still-strengthening empirical brake.
3. *Force of infection (in-repo).* DRC weekly incidence is now **~449** against the 380 assumed by the
   prior run (ratio **1.182**), and the four-week post-cutoff forecast increment is **1415** against 1134
   (ratio **1.248**). §3.1 finds the rebound is real reported transmission and §4 moves mass back toward
   persistence. Every per-neighbour +4 importation probability is therefore scaled **×1.10** from the
   2026-09-29 run — **below** both ratios, damped because importation responds sub-linearly to incidence
   at this absolute level, because another case-free week has accrued in the empirical base, and because
   the event window is 26 days against last run's 27.
4. *Corridor geography (partly evidenced in-repo).* `README_bdbv2026_mobility_data.md` records seven
   DRC→Uganda points of entry with **4357 mean daily passengers**, every one in **Ituri** (Ariwara, Aru,
   Mahagi, Boga) or **Nord Kivu** (Kamango, Mutwanga, Binza) — the same two provinces that supply the
   Flowminder short-trip cohort origin zones (Bunia, Mongbwalu, Nyankunde, Rwampara; Beni, Butembo,
   Katwa). Direct in-repo evidence that the epicentre sits on the **Uganda** corridor, with Ituri also
   reaching toward South Sudan/CAR in the north and Nord-Kivu toward Rwanda and Burundi in the south.
5. *Demonstrated interruption (in-repo).* 5465 travellers screened, 594/604 alerts verified (98.3%),
   821/831 contacts completing 21-day follow-up (98.8%), 3525 persons tested — active border/alert
   control is in place regionally and has worked.

**Drivers that could not be assessed.** The repo contains **no sub-national DRC case data**, so the
distance from active transmission to each specific border is inferred only from the mobility layers, not
measured. There is **no neighbour-side surveillance data at all** (no testing volumes, alert counts or
preparedness indices for any of the nine), so the relative detection-capacity ranking and the `f_max`
onward-transmission priors are **structural priors**, not data. The mobility mirror is frozen at
`checked_at` 2026-07-27 and measures only the DRC→Uganda direction; there is no quantified corridor for
any other neighbour. Uganda's own feed is **70 days stale**, so a Uganda event in August or September
would be invisible here.

**Construction.** The event window starts at the information cutoff (2026-10-06T00:00Z), so it spans
**5 / 12 / 19 / 26 days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour,
then scaled back to +1…+3 in proportion to the **cumulative forecast DRC incidence in the event window**.
From §3.1, the anchor→horizon increments are 528/905/1259/1595, of which the pre-cutoff days 10-03 (≈67),
10-04 (≈56) and 10-05 (≈405/7 ≈ 58) — **180** in total — must be removed: **348 / 725 / 1079 / 1415**,
giving fractions 348/1415 = **0.2460**, 725/1415 = **0.5124**, 1079/1415 = **0.7626**, **1.0000**. This
makes the spillover CSV a mechanical function of the numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct
case-arrival days occurred in DRC's outbreak weeks 1–6, then **zero in the following ~15 weeks**; a
Jeffreys-style weekly point estimate is 0.5/15.1 = **0.0331**. Last run's adopted hazard was 0.047/week;
scaling by the incidence ratio (1.182, damped to 1.09) and the 7% lengthening of the case-free base
gives 0.047 × 1.09 × 0.93 = **0.048/week** adopted. Cumulative hazard H = 0.048 × days/7 → 0.0343,
0.0823, 0.1303, 0.1783; P(≥1) = 1 − e^(−H) = **0.034, 0.079, 0.122, 0.163**. The incidence-fraction
route gives 0.166 × 1.10 = 0.183 at +4. The two are reconciled by adopting a +4 of **0.175** (between
them, nearer the hazard model because that model uses Uganda's own 15 case-free weeks), then scaling:
+1 = 0.175 × 0.2460 = **0.043**; +2 = 0.175 × 0.5124 = **0.090**; +3 = 0.175 × 0.7626 = **0.133**. The
two views agree to within 0.011 at every horizon.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation in this outbreak; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 15 weeks case-free with 98.8% contact-tracing completion | **0.175** | 0.30 (evidenced: 5 local / 15 imported = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.063 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.054 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.041 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.028 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.020 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.020 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.018 | 0.30 |
| Angola | south-western DRC border, farthest | 0.013 | 0.30 |

Scaling arithmetic (example, Rwanda): 0.057 (prior +4) × 1.10 = 0.0627 → **0.063**;
+1 = 0.063 × 0.2460 = 0.01550 → **0.016**; +2 = 0.063 × 0.5124 = 0.03228 → **0.032**;
+3 = 0.063 × 0.7626 = 0.04804 → **0.048**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path.
Conditional on that path, the residual cross-border events are treated as **independent**, so
ANY = 1 − ∏(1 − p_i). This is a mild assumption: correlated shocks (a single large cross-border movement
event) would push ANY down toward max_i p_i, and the bound check confirms the result stays well inside
the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.89828 | **0.102** | 0.043 | 0.106 | ✔ |
| +2 | 0.79714 | **0.203** | 0.090 | 0.221 | ✔ |
| +3 | 0.71116 | **0.289** | 0.133 | 0.328 | ✔ |
| +4 | 0.63453 | **0.365** | 0.175 | 0.432 | ✔ |

(+4 product: 0.825 × 0.937 = 0.773025; × 0.946 = 0.731282; × 0.959 = 0.701299; × 0.972 = 0.681663;
× 0.980 = 0.668030; × 0.980 = 0.654669; × 0.982 = 0.642885; × 0.987 = **0.634527**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.40, 0.65, 0.84, 1.00) for the
5/12/19/26-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.133 × 0.30 × 0.84 = 0.033516 → **0.034**; South Sudan +4 =
0.054 × 0.45 × 1.00 = 0.0243 → **0.024**; Angola +1 = 0.003 × 0.30 × 0.40 = 0.00036 → **0.001**
(floored at 0.001 to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 **0.015** (Σ 0.015, max 0.005 ✔), +2 **0.046** (Σ 0.047, max 0.018 ✔),
+3 **0.088** (Σ 0.091, max 0.034 ✔), +4 **0.133** (Σ 0.141, max 0.053 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no
probability is 0.000 or 1.000 (minimum 0.001, maximum 0.365).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-10-02, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: unchanged mildly favourable.** Reported confirmed CFR =
4080/8442 = **48.33%**, inside a 48.2–48.4% band for five weeks. On the resolved cohort
4080/(4080 + 2213) = **64.84%** (10-02), improving ~0.3 pp/week from 65.33% (09-26) and 65.95% (09-22).
Marginal same-interval: 0.471 → 0.497 → 0.467 → 0.501 → **0.494 (10-04 est)**, four-week robust
**0.4896**. The only in-repo counterfactual for a well-ascertained, early-treated BDBV cohort is Uganda:
**2/20 = 10%** (18/20 recovered, all cases detected via screening/contact tracing, **3525 tests for
20 confirmed = 176 tests per case**). The DRC-vs-Uganda gap (0.48 vs 0.10) cannot plausibly be all care
quality — a large part remains selective confirmation of severe/fatal presentations. Both channels
rebounded together this week, so the rebound is not an ascertainment shift in either direction.

**Signal 2 — community deaths / retro-confirmation: unchanged adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred; the 09-26 increment of 49 (1.74× that week's mean) is a smaller
instance. `national_cumulative_suspected_deaths` was last populated 2026-07-11 (value 91) and is in
`missing_columns` for every subsequent INSP fallback — the suspected-death channel has been dark for
**83 days (11.9 weeks)**.

**Signal 3 — testing / lab backlog: could not assess; now 58 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**; the mirror's
latest for that column is 2026-08-04 (13393). Ratio to cumulative confirmations 14673/8442 = **1.74:1**
(was 1.82) — but the numerator is 58 days stale while the denominator grew 4.6% in six days, so the
apparent improvement is an artefact of a frozen numerator and **cannot be read as ascertainment
improving**.

**Signal 4 — care-seeking / isolation access: RESOLVED this run, and mildly adverse.** Last run's
unresolved item is settled (headline item 2): the 09-23/24/25 isolation values were part of a
column-shifted grid and the stock never drained. Clean weekly means of
`national_suspected_cases_in_isolation`: 855.6 (w/e 09-13) → 902.7 (09-20) → **828.5** (09-27, four
trustworthy days) → **833.4** (w/e 10-04, five days). Suspects held per unit of weekly confirmed
incidence: 1.50 → 1.90 → 2.16 → **1.86**. The pool is **flat**, i.e. suspects are being generated about
as fast as they are resolved, which is the opposite of the "capacity freed, ascertainment improving"
reading last run used to nudge the rates up. **That nudge is given back.**

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness
in this feed, whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604
alerts verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: core stable and improving, auxiliary channels wobbly.**
Cases and deaths are monotone across **41 consecutive days** (08-23 → 10-02, deaths blank only on 09-16),
and the GitHub mirror is now current to **2026-10-02 on all four populated columns**, matching the CSV
exactly — the best corroboration state of any run so far. Against that: a **fifth** SitRep supersession
was logged on 2026-10-05, and the 09-23/24/25 column shift is now demonstrated. Mildly adverse for the
auxiliary channels, **favourable** for the forecast target.

**Triangulation → one reporting-rate distribution per metric.** Signal 4 has moved from "neutral" to
mildly adverse (the drain was an artefact), which removes the entire basis for last run's +0.010 / +0.010
nudge. Signal 6 has improved (full mirror corroboration at the anchor date). Signals 1, 2, 3 and 5 are
unchanged. Net: a **small downward revision of about two thirds of last run's nudge** — not the whole of
it, because the mirror corroboration is genuinely better and the series is 41 days monotone.

| metric | reporting_rate median | 50% | 90% | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.458** (was 0.465) | 0.372–0.542 | 0.275–0.688 | **0.542** | **2.18** |
| DRC deaths | **0.620** (was 0.625) | 0.523–0.710 | 0.415–0.830 | **0.380** | **1.61** |

Deaths are better ascertained than cases (fatal cases are conspicuous, and Signal 2 shows they are
eventually retro-confirmed); the 12-week blackout of the suspected-death channel argues for a cut, but it
is priced in the very wide 90% band rather than the median, because the observed death channel is monotone
across 41 days and tracked the case rebound almost exactly.

**Implied true CFR** = reported CFR × (reporting_rate_cases / reporting_rate_deaths) =
0.4833 × (0.458/0.620) = 0.4833 × 0.73871 = **0.35703 → 35.7%**. Prior runs: 36.0%, 35.7%, 35.7%, 35.6%,
34.6%, 34.8% — **stable within 1.4 pp across seven runs** ✔. ~36% for BDBV with saturated care sits
sensibly between Uganda's well-managed 10% and the reported confirmed-cohort 48.3% / 64.8%. This is the
quantitative link to the CFR path in §3.1.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks:
1 − 0.688 = 0.312 ✔; 1 − 0.542 = 0.458 ✔; 1 − 0.275 = 0.725 ✔; 1 − 0.830 = 0.170 ✔; 1 − 0.415 = 0.585 ✔;
1/0.688 = 1.4535 → 1.45 ✔; 1/0.458 = 2.1834 → 2.18 ✔; 1/0.275 = 3.6364 → 3.64 ✔; 1/0.620 = 1.6129 →
1.61 ✔; 1/0.830 = 1.2048 → 1.20 ✔; 1/0.415 = 2.4096 → 2.41 ✔. Medians map to medians; no reporting_rate
reaches 1.000 (maximum 0.830); all three quantities are monotone transforms of the single reporting-rate
distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-10-04)

This is the **recoverable** part of the shortfall; §6 is the permanent part. The two partition the
missing reports: `still_unreported_+4` ≥ the §6 `underreporting_rate` for the same metric, the small
excess being backfill that lands after +4.

**Structural note — the truncation is two days deep this week.** The cohort week is Mon 2026-09-28 →
Sun 2026-10-04; data ends Friday 2026-10-02, so **5 of 7 days are observed for both metrics** and the
missing days are Saturday and Sunday, worth (1.05 + 0.86)/7 = **27.3%** of a case week and
(1.08 + 1.00)/7 = **29.7%** of a death week. Three components remain: a 2-day calendar gap, ordinary
notification/confirmation delay, and an allowance for pipeline instability (§6 Signal 6).
**Right-truncation is therefore twice as deep as last run's one-day gap**, which is the dominant reason
both `unreported_this_week` values rise.

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 09-27) had R_now = 334 of a
now-published calendar-complete **383**, i.e. **12.8%** of the week was missing from the 1-day gap; the
estimated calendar-complete value (380) was **0.8% low**. For deaths, R_now = 169 of a published **192**
→ **12.0%** missing, estimate (198) **3.1% high**. The adopted Sunday factors (0.85 cases / 1.02 deaths)
were close to the realised ones (0.896 and 0.838), the case factor slightly low and the death factor
slightly high — hence the one-sided error. Noted, and the seven-week factor means used this run (0.855
cases / 0.991 deaths for Sunday) incorporate the new observation.

**DRC delay shape (from the data), and what happened this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean
  days ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈ 197 retrospective
  deaths ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally *larger*
  for deaths than for cases — the asymmetry carried below.
- **One retrospective restatement this week** (the 10-01 SitRep re-issue, n°140 → n°141). No other
  published cumulative changed. Because the INSP series is cumulative **by report date**, a case with
  onset in week W confirmed in week W+1 increments W+1's cumulative rather than restating W's, so the
  occurrence-date late attribution is structurally invisible and must be sized indirectly.
- Indirect sizing, and the change this week: ~833 suspects are held in isolation against ~64
  confirmations/day — roughly **13 days' worth** of confirmations unresolved (last run read ~11 from the
  artefactual 619), and the suspects-per-confirmation ratio is 1.86, not the 1.63 last run believed.
  That reverses last run's trim and puts `R_ever` for cases back up from 1.20 to **1.22**; the death
  multiplier is held at **1.30** (the 07-22 asymmetry and the 83-day blackout of the suspected-death
  channel are unchanged).

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 8442 − 8116 = **326** (5 of 7 days).
- Calendar-complete estimate = 326 with Sat+Sun at 1.05/0.86 → 0.727143 W = 326 → W = 448.3; Mon–Fri
  share cross-check 326/0.7261 = 449.0. Adopted **449**.
- R_ever (eventual reported for that occurrence week) = 449 × **1.22** = 547.8 → **548**.
  Counterweights keeping it well below the 07-22 precedent of ×1.53: 41 clean monotone days, full mirror
  corroboration at the anchor date, and an internally smooth cohort week (max/mean 1.166, no batch).
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 548 / 0.458 = 1196.5 →
  **1197**.
- `unreported_this_week` = 1 − R_now/T = 1 − 326/1197 = 1 − 0.27235 = 0.72765 → **0.728**
  (last run 0.660; the rise is overwhelmingly the extra truncated day).
- Permanent shortfall = 1 − 0.458 = **0.542** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.558** (0.016 above the permanent floor = the post-+4 tail; raised from
  0.015 because the suspect stock is flat rather than draining, so slightly more backfill lands late).
- Total recoverable within 4 weeks = 0.728 − 0.558 = **0.170**.
- Split, front-loaded because the +1 window closes the 2-day calendar gap outright and the demonstrated
  backfill latency is ~1 week: **64/22/9/5%** → 0.109, 0.037, 0.015, 0.009 (sum 0.170).
- Recursion: 0.728 − 0.109 = 0.619 → −0.037 = 0.582 → −0.015 = 0.567 → −0.009 = **0.558** ✔
  (≥ 0.542 ✔).

**DRC deaths arithmetic.**
- R_now = 4080 − 3924 = **156** (5 of 7 days).
- Calendar-complete = 0.702857 W = 156 → W = 221.9; Mon–Fri cross-check 156/0.7033 = 221.8. Adopted
  **222**.
- R_ever = 222 × **1.30** = 288.6 → **289** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry and the 12-week suspected-death blackout).
- T = 289 / 0.620 = 466.1 → **466**.
- `unreported_this_week` = 1 − 156/466 = 1 − 0.33476 = 0.66524 → **0.665** (last run 0.589).
- Permanent shortfall = 1 − 0.620 = **0.380**; `still_unreported_+4` = **0.399** (tail 0.019, held).
- Recoverable = 0.665 − 0.399 = **0.266** — still larger than for cases, the correct asymmetry: the
  death channel carries the bigger retrospective-confirmation component *and* the deeper weekend
  truncation (29.7% vs 27.3%).
- Split **58/24/11/7%** → 0.154, 0.064, 0.029, 0.019 (sum 0.266).
- Recursion: 0.665 − 0.154 = 0.511 → −0.064 = 0.447 → −0.029 = 0.418 → −0.019 = **0.399** ✔
  (≥ 0.380 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution,
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The 58-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages (64/22/9/5 and 58/24/11/7) are **structural priors**.

**Quantiles.** They are derived from scenarios that vary (i) the Sat+Sun completion factors (±15%),
(ii) the `R_ever` multiplier (cases 1.10–1.42, deaths 1.15–1.50), (iii) the permanent reporting rate over
its §6 90% range, and (iv) the front-load share (45–75%). Two corner scenarios frame the case 90% range:
*low* (R_ever ×1.10, rr 0.688) → R_ever 494, T 718, unreported = 1 − 326/718 = **0.546**; *high*
(×1.42, rr 0.275) → R_ever 638, T 2320, unreported = 1 − 326/2320 = **0.859**; adopted 90% band
**[0.575, 0.860]** (the low corner is a joint extreme and is not used as the 5th percentile).
Deaths: *low* (×1.15, rr 0.830) → 1 − 156/307 = **0.492**; *high* (×1.50, rr 0.415) → 1 − 156/802 =
**0.805**; adopted **[0.500, 0.805]**. The ladders are then linear in z with
σ_dn = (median − lo90)/1.645 and σ_up = (hi90 − median)/1.645 (cases 0.0930 / 0.0802; deaths
0.1003 / 0.0851).

`late_report_fraction` ladders are lognormal multiples of their medians with a common multiplier set
(lo90 ×0.280, lo80 ×0.371, lo70 ×0.449, lo60 ×0.521, lo50 ×0.594, lo40 ×0.667, lo30 ×0.742, lo20 ×0.822,
lo10 ×0.907, hi10 ×1.066, hi20 ×1.137, hi30 ×1.215, hi40 ×1.304, hi50 ×1.407, hi60 ×1.532, hi70 ×1.690,
hi80 ×1.914, hi90 ×2.300) — the same wide, right-skewed shape as previous runs, reflecting that the
*timing* of backfill is far more uncertain than its total.

`still_unreported_fraction` at quantile q is `unreported(q) − c_k × 0.170 × f(q)` for cases and
`unreported(q) − c_k × 0.266 × f(q)` for deaths, where c_k = (0.6412, 0.8588, 0.9471, 1.0000) for cases
and (0.5789, 0.8195, 0.9286, 1.0000) for deaths are the cumulative shares of the recoverable total, and
f(q) scales the recoverable total across scenarios (larger when the permanent rate is high, i.e. at the
low end of `unreported`): cases f = 1.30, 1.22, 1.16, 1.12, 1.08, 1.05, 1.03, 1.02, 1.01, 1.00, 0.99,
0.98, 0.97, 0.95, 0.93, 0.90, 0.87, 0.83, 0.78 across lo90 → hi90; deaths f = 1.20, 1.15, 1.11, 1.08,
1.06, 1.04, 1.025, 1.015, 1.008, 1.00, 0.992, 0.984, 0.975, 0.962, 0.948, 0.928, 0.906, 0.875, 0.835
(gentler, so that the death lo90 `still_unreported_+4` of 0.181 stays above the §6 death
`underreporting_rate` lo90 of 0.170).
Worked example (cases, median column): still_+1 = 0.728 − 0.6412 × 0.170 × 1.00 = 0.728 − 0.109 =
**0.619**; still_+4 = 0.728 − 0.170 = **0.558** ✔.
Because the quantiles come from scenarios rather than from differencing, the identities hold **exactly
at the medians** and only approximately elsewhere, as the brief allows — but at **every** quantile level
`still_unreported` is non-increasing in k and ≤ `unreported_this_week`, verified row by row (cases lo90:
0.575 ≥ 0.433 > 0.385 > 0.366 > 0.354; cases hi90: 0.860 ≥ 0.775 > 0.746 > 0.734 > 0.727; deaths lo90:
0.500 ≥ 0.315 > 0.238 > 0.204 > 0.181; deaths hi90: 0.805 ≥ 0.676 > 0.623 > 0.599 > 0.583).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (10-11, 10-18, 10-25, 11-01) is identical to the
numbers/turning-points/spread `horizon_date` values at the same +k ✔.

Median identities: cases 0.109 + 0.037 + 0.015 + 0.009 + 0.558 = **0.728** ✔;
deaths 0.154 + 0.064 + 0.029 + 0.019 + 0.399 = **0.665** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's weekly-level quantile ladder through the bin
   boundaries and interpolating — never by classifying the median alone. The median is only one of 19
   ladder points: at +1 the median (405 cases) sits inside `continued_trend`, yet `peak_decline` gets
   0.27 because 27.4% of the ladder lies below 368, and `reacceleration` gets 0.19 because 19.2% lies
   above 472. Every row sums to 1.00 and every `any_substantial_change` is the exact sum of its three
   components ✔. The shift versus last run is driven entirely by the Numbers shift: the median weekly
   path moved from 380 → 338 → 304 → 280 → 260 (−31.6% net) to 449 → 405 → 377 → 354 → 336 (−25.2% net
   from a 18% higher base), and the distribution's skew flipped from σ_dn > σ_up to σ_up > σ_dn, which
   is what pushes mass out of `peak_decline` (cases 0.32/0.23/0.14/0.08 → 0.27/0.15/0.08/0.04) and into
   `plateau` (0.17/0.19/0.19/0.19 → 0.19/0.23/0.24/0.25) and `reacceleration`.
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, which is why the §6 adjustment (0.465 → 0.458
   for cases) shifts the *interpretation* of the counts, not the counts. The case-vs-death ascertainment
   gap (0.458 vs 0.620, ratio 0.739) is exactly what turns the reported CFR of 48.33% into a true CFR of
   **35.7%** — within 1.4 pp of all six previous runs — and the reported death-to-case relationship in
   §3.1 is kept consistent with it: the forecast marginal CFR path (0.500 → 0.487 on the cumulative
   increments) extrapolates the *observed* 0.467–0.501 recent band and the four-week robust 0.4896, not
   an assumed improvement. The one place ascertainment does move the counts is the +1 interval, which
   explicitly contains the cohort-week backfill (§7) — see item 4.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the truncation-inflated total shortfall for the cohort week; the §6
   `underreporting_rate` is the permanent floor; the recoverable backfill is defined as the difference.
   `still_unreported_+4` ≥ `underreporting_rate` in both metrics by a deliberately small tail — cases
   0.558 vs 0.542 (+0.016); deaths 0.399 vs 0.380 (+0.019). Implied share of the cohort's true counts
   reported by +k (assuming the cohort's ascertainment matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.458 | deaths 1 − still_unrep | ÷ 0.620 |
   |---|---|---|---|---|
   | +1 | 0.381 | 83.2% of all reports that will ever arrive | 0.489 | 78.9% |
   | +2 | 0.418 | 91.3% | 0.553 | 89.2% |
   | +3 | 0.433 | 94.5% | 0.582 | 93.9% |
   | +4 | 0.442 | 96.5% | 0.601 | 96.9% |

   Both are plausible: ~83% / ~79% of the eventual reports for a week have landed one week after its
   close (lower than last run's 88% / 83% precisely because this cohort week is two days truncated
   rather than one), and ~97% after four. The brief's literal product
   `reporting_rate × (1 − still_unreported_+k)` gives 0.175/0.191/0.198/0.202 (cases) and
   0.303/0.343/0.361/0.373 (deaths); that product applies the ascertainment discount a second time to a
   fraction already expressed relative to *true* counts, so the direct column above is the coherent
   reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog arrival assumption is shared. The +1 increment of 528 cases
   explicitly contains the cohort-week Saturday and Sunday (123 of the 528, or 23.3%; deaths 66 of 264,
   or 25.0%), and §7's `late_report_+1` of 0.109 of the true cohort (≈ 0.109 × 1197 ≈ 130 cases; deaths
   0.154 × 466 ≈ 72) is the occurrence-date backfill that arrives in the same +1 window — both sit inside
   the same +1 number, and the Sat/Sun completion used in §3.1 (67 + 56 cases, 34 + 32 deaths) is the
   *same* arithmetic as §7's calendar-complete estimate, by construction. The recent *dip* is read in the
   light of §7 exactly as the brief requires, and this run the reading is decisive: the w/e 09-27 dip
   (383) was **not** truncation — it was published complete and it was real — but it was **oscillation**,
   because the following week's truncation-free Mon–Fri footprint rebounded +27%. That is why the +1
   median applies a −9.8% step from a mean-reverted base of 449 rather than carrying either the dip or
   the rebound forward unchanged.
5. **Spillover ↔ the rest.** Same anchor (2026-10-02), same horizon dates (10-11, 10-18, 10-25, 11-01),
   same `days_from_anchor` (9, 16, 23, 30), same hotspot read. The +1…+3 scaling fractions (0.2460,
   0.5124, 0.7626) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.1 propagates mechanically. The **×1.10 scaling** on every +4
   importation probability is the direct consequence of §3.1's four-week post-cutoff increment rising to
   1415 from 1134 (ratio 1.248) and of §4's shift of mass back toward persistence, damped downward
   because importation is sub-linear in incidence and because the neighbour-side case-free base lengthened
   by another week. The DRC trajectory near each border enters each neighbour's number through that
   single shared incidence path: the epicentre is placed on the eastern corridor by the only in-repo
   mobility evidence (all seven DRC→Uganda PoEs, 4357 passengers/day, in **Ituri and Nord Kivu**, the
   provinces supplying the Flowminder cohort origins), so **Uganda (0.175) ≫ Rwanda (0.063) >
   South Sudan (0.054) > Burundi (0.041)** dominate, while the western and southern neighbours (RoC,
   CAR, Zambia, Angola, 0.013–0.020) are farthest from it. Uganda's own hazard model (0.048/week, from
   its ~15 zero weeks) and the incidence scaling agree to within 0.011 at every horizon — one exposure
   parameter, two views. Every non-Uganda per-neighbour 4-week probability stays below 0.07, consistent
   with §4's verdict that DRC transmission, while no longer falling fast, is still net contracting.

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-10-06.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (8442 / 4080) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles; non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-10-06.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived from the Numbers ladder by interpolation; non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-10-06.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior |
| `forecasts/all/underreporting/2026-10-06.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-10-06.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; all fractions in [0,1]; 3 dp |

Shared-frame columns are byte-identical across CSVs: `forecast_date` 2026-10-06; `anchor_date`
2026-10-02; `days_from_anchor` 9/16/23/30; `horizon_date` 2026-10-11 / 10-18 / 10-25 / 11-01;
`current_week_ending` 2026-10-04 with `horizon_week_ending` equal to `horizon_date` at the same +k.
Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its metadata
JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16
(640 cases / 367 deaths) and has since fallen on trend at roughly **−6 to −9%/week while oscillating
±15–20% week to week**: the week to 09-27 published at **383 / 192**, and the current week to 10-04
rebounds to **~449 / ~222** on a truncation-free Mon–Fri basis (326 against 256 cases, 156 against 120
deaths), which falsifies last run's "the decline is confirmed and steeper than allowed" and puts the Rt
proxy back at **0.83–0.95**; the four-week central path is a mean-reversion-adjusted decline of
**−7.0%/week** to ~336 cases and ~160 deaths in the week to 2026-11-01, adding **~1595 cases and
~776 deaths** to reach **~10037 / ~4856**, with `continued_trend` the largest bin from +2 onward and
`reacceleration` raised to 0.09 for both metrics at +4; the reported cumulative CFR is flat at 48.33%
and the marginal CFR path is held near 0.49, so DRC reporting rates are trimmed back to **0.458**
(cases) and **0.620** (deaths) — a true epidemic ~2.18× the reported one with a true CFR near **35.7%**,
stable across seven runs — with the current week ~73% unreported for cases and ~67% for deaths (two days
of weekend truncation, twice last week's), and the four-week chance that at least one of the nine
land-border neighbours records a newly confirmed case put at **~37%**, dominated by Uganda (0.175) on the
Ituri/Nord-Kivu corridor.
