# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-09-29 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from
the in-repo files in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits) are flagged as **structural priors**.

**Headline: the decline is confirmed by a second full week and is steeper than last run allowed.**
The week to 2026-09-20 was published complete at **475 confirmed cases / 222 confirmed deaths** —
*below* last run's Sunday-completed estimate of 486 / 234 (−2.3% / −5.1%). The current cohort week
(w/e 09-27, 6 of 7 days observed) completes to **~380 cases / ~198 deaths**. The weekly case level
therefore reads 640 (peak, w/e 08-16) → 563 → 516 → 586 → 572 → **475** → **~380**: two consecutive
falls of −17.0% and −20.0%, taking the level **40.6% below the August peak** and to its lowest since
the week ending 2026-05-31. The death channel fell with it (367 → 302 → 270 → 276 → 284 → **222** →
**~198**). Last run's single strongest argument against extrapolating the fall — that the Mon–Fri
footprint matched the 08-30 trough week which then rebounded +13.6% — has now been **falsified by
observation**: the level fell again, by a similar proportion. That argument is retired, `reacceleration`
is cut hard (0.20 → 0.13 → 0.09 → 0.07 across horizons for cases), and the adopted median is a
**sustained decline of ~−9%/week** rather than last run's ~−2.9%/week.

**Prior-run calibration check — a fourth over-forecast, and the largest structural change this run.**
The 2026-09-22 forecast's +1 (w/e 2026-09-27, 9-day window 09-19 → 09-27, anchor 09-18 = 7614/3676)
medians were **614** new cases → cumulative 8228, 50% [8149, 8319], 90% [8044, 8449]; and **304** new
deaths → cumulative 3980, 50% [3936, 4031], 90% [3881, 4101] (`forecasts/all/numbers/2026-09-22.csv`).

| metric | prior +1 median | realised to 09-26 (8 of 9 days) | + Sunday completion (§3.1) | total vs median | position in band |
|---|---|---|---|---|---|
| cases | 614 | 8067 − 7614 = **453** | +46 | **≈ 499** (−18.7%) | between lo90 430 and lo50 535 → ≈ **18th pct** |
| deaths | 304 | 3901 − 3676 = **225** | +29 | **≈ 254** (−16.4%) | between lo90 205 and lo50 260 → ≈ **23rd pct** |

Linear interpolation for cases: (499 − 430)/(535 − 430) = 0.657 → 5 + 0.657 × 20 = **18.1th percentile**.
Deaths: (254 − 205)/(260 − 205) = 0.891 → 5 + 0.891 × 20 = **22.8th percentile**.
**The run record is now over, under, over, over.** Three of the last four +1 medians were too high, the
last two by ~17–23%, both times because a fall was damped on the assumption that it was oscillation.
**What changed as a result:** (i) the +1 median is no longer set flat on the cohort level — it applies a
−11% weekly step; (ii) the central weekly decline rate is raised from −2.9%/week to **−9.0%/week**;
(iii) the distributions are shifted left, with the downside tail widened relative to the upside
(σ_down > σ_up at every horizon) rather than the previous up-skew; (iv) `reacceleration` is cut by
~35–55% at every horizon; (v) the spillover +4 importation probabilities are scaled ×0.80.

**Last run's Sunday-completion method over-shot again, but by less, and the error source has moved.**
It estimated w/e 09-20 at 486 cases (published **475**, +2.3%) and 234 deaths (published **222**,
+5.1%). The *Sunday* factors adopted (0.84 cases / 1.01 deaths) were slightly **too low** (realised
0.899 and 1.041); the error came from the *Saturday* factors (adopted 1.03 / 1.02; realised **0.855**
and **0.725**). This run needs **no Saturday factor at all** — Saturday 09-26 is observed — so the
completion rests only on the far more stable Sunday factor (6-week range 0.710–0.980, mean 0.848 for
cases). Truncation is 1 day, not 2.

**Two data-quality events this week, both logged in-repo.**
1. `outdated_INSP_reports.csv` gained a **fourth** row: at 2026-09-26T00:19Z, `2026-09-22_n131_INSP_report.pdf`
   was superseded by a re-issued `2026-09-22_INSP_report.pdf` (post `…sitrep-n131-mve-bdbv-22-09-2026-2/`).
   The two-week zero-restatement streak has ended. The value in the series for 09-22 (7820 / 3779) is
   the superseding one. No published cumulative for any *other* date changed.
2. The INSP grid for **09-23, 09-24 and 09-25** reports `national_cumulative_recovered_cases` as
   **70, 56, 43** — impossible (recovered was 1951 on 09-22), and correctly left blank in the combined
   CSV. The *same* grid rows report `national_suspected_cases_in_isolation` as **453, 446, 474**, down
   from 885 on 09-22, and those values **were** retained. Because they share a mis-parsed grid, the
   apparent halving of the isolation stock **cannot be resolved in-repo** as real de-escalation versus
   a parse artefact. This is the single largest "could not assess" of the run and is handled by treating
   Signal 4 in §6 as *neutral* rather than favourable or adverse.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-09-26** (128 dated rows). Cases and deaths present and monotone for **35 consecutive days** (08-23 → 09-26), except deaths blank on 09-16. Auxiliaries patchy at the tail: `recovered` blank 09-17/18, 09-20, 09-23/24/25, 09-26; `in_isolation` blank 09-17/18, 09-20, 09-26 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-09-21** with cases **7773**, deaths **3759**, recovered **1935**, in-isolation **839** — matching the CSV's 09-21 row exactly. `insp_fallback` for **2026-09-26** (SitRep n°135, `insp.cd/sitrep-n135-mve-bdbv-26-09-2026/`) gives cases **8067**, deaths **3901**; `insp_gap_fallbacks` add 09-22 (n°131: 7820/3779, isolation 885, recovered 1951), 09-23 (n°132: 7890/3799), 09-24 (n°133: 7946/3833), 09-25 (n°134: 7989/3852). `suspected_cases` / `…_under_investigation` still stale at **2026-08-04/05** (270; 13393/14673); `suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative **20**; last non-zero day **2026-06-21**; 37 consecutive zero days to the feed end |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, current_admissions 0, active_contacts 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 63 days ago"** (was 56 last run), `case_series_end` 2026-07-28, 66 rows → the Uganda feed has not refreshed for **nine weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga **1308**, Mutwanga/Mpondwe **1047**, Mahagi/Goli **593**, Aru/Vurra **566**, Ariwara/Odramacaku **448**, Boga/Ntoroko Main **264**, Binza/Busanza **131**; total **4357/day**, all in **Ituri (4 PoEs) and Nord Kivu (3)**. `flowminder_short_trips` cohort origin zones: **Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri)** and **Beni, Butembo, Katwa (Nord-Kivu)**. Snapshot unchanged since `checked_at` 2026-07-27 |
| `data/processed/outdated_INSP_reports.csv` | Now **4** logged SitRep supersessions; newest moved **2026-09-26** (the 09-22 n°131 re-issue) |
| `reasoning/2026-09-22_all-forecast.md` | Prior companion — used as a prior and a calibration check, not copied |
| `forecasts/all/numbers/2026-09-22.csv` | Prior +1 quantiles, scored above against the realised 09-26 observation |

**Basis for all case/death forecasts: reported CONFIRMED counts** (`national_cumulative_confirmed_cases`
/ `national_cumulative_confirmed_deaths`). Suspected counts, isolation occupancy and the investigation
backlog are used only as ascertainment/capacity signals and are never added to the forecast target.

**Authority ordering and disagreements resolved.** INSP SitReps are primary; the GitHub mirror derives
from the same SitReps. They **agree exactly wherever both are populated** (mirror `latest_date` 09-21 =
the CSV's 09-21 row on all four columns). Dates 09-22 → 09-26 exist only in the INSP channel
(SitReps n°131–135), i.e. from the **more authoritative** source, and are accepted. Two intra-INSP
conflicts, both listed in the headline: the 09-22 report re-issue (superseding value used) and the
09-23/24/25 "recovered = 70/56/43" grid mis-read (rejected on monotonicity; the CSV leaves it blank).
Neither touches the forecast target. The `github_parser_conflicts` uniform `github_retained` resolution
and the two `insp_parser_preferred_overrides` (08-08, 08-25) are inherited unchanged. There are no WHO
or aggregator series in the repo.

**Interpolations still required:** one, far from the window — **2026-06-28 has no row**; 06-27 (1274/360)
and 06-29 (1333/399) → 1303.5 / 379.5. Deaths are blank on **2026-09-16** (cases 7475 present); this is
inside the historic window but not on a Sunday and not inside any forecast interval, so no repair is
needed — weekly death differences are taken Sunday-to-Sunday. The single *estimate* in the window is the
incomplete week ending Sunday **2026-09-27**, completed from six observed days by the Sunday factor in
§3.1 — a completion, not a repair.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-09-29** (pipeline runtime contract); information cutoff **2026-09-29T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday (2024-01-01 Monday; 2024 leap, 366 d → 2025-01-01 Wednesday;
  365 d → 2026-01-01 Thursday). 2026 not a leap year; cumulative day counts through Aug = 243,
  through Sep = 273. doy(09-29) = 272; (272−1) mod 7 = 271 mod 7 = 5 → Thu+5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(09-27) = 270; 269 mod 7 = 3 → Thu+3 = **Sunday** ✔.
  doy(09-26) = 269; 268 mod 7 = 2 → **Saturday** ✔. doy(09-20) = 263; 262 mod 7 = 3 → Sunday ✔.
- **Forecast country = DRC only.** Other countries enter only through the spillover deliverable (§5).
- `anchor_date` = **2026-09-26** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths (INSP SitRep n°135; mirror corroborates to 09-21, series monotone through 09-26).
  **Anchor: 8067 confirmed cases, 3901 confirmed deaths.** Single shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-09-29.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +1 | 2026-10-04 | **8** | 09-27 → 10-04 | **8 days** |
| +2 | 2026-10-11 | **15** | 10-05 → 10-11 | 7 days |
| +3 | 2026-10-18 | **22** | 10-12 → 10-18 | 7 days |
| +4 | 2026-10-25 | **29** | 10-19 → 10-25 | 7 days |

  Day-of-week: doy(10-04) = 277, 276 mod 7 = 3 → Sunday; 10-11 doy 284, 283 mod 7 = 3; 10-18 doy 291,
  290 mod 7 = 3; 10-25 doy 298, 297 mod 7 = 3 — all Sundays ✔. days_from_anchor = 277 − 269 = 8;
  284 − 269 = 15; 291 − 269 = 22; 298 − 269 = 29 ✔. The **+1 bridging interval is 8 days**: the
  unpublished Sunday 09-27 (which closes the cohort week) plus the full calendar week 09-28 → 10-04.
  None of it is observed.
- `current_week_ending` (late-reporting cohort) = **2026-09-27**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-09-21 → Sun 2026-09-27. **6 of 7 days observed for both metrics**
  (09-21 … 09-26); the one missing day is Sunday, worth ~12% of a case week and ~15% of a death week.
  Its horizons +1…+4 end 10-04, 10-11, 10-18, 10-25 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. *This differs from the 2026-09-22 file*, which used an "affected set /
  neighbour set" split that placed Uganda in the affected set and Kenya (no DRC land border) in the
  neighbour set. Under this run's definition Uganda **is** a neighbour and Kenya is **not**.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline is attributed to non-pharmaceutical response (case finding, isolation, safe burial), sustained
  case-management throughput (§3.1 d) and exhaustion of the initial chains after 19 weeks. The repo
  gives no quantitative measure of response intensity, so the *size* of the non-pharmaceutical effect is
  inferred only from the observed incidence and death trajectories — stated as a limitation.

---

## 3. Deliverable 1 — Numbers

### 3.1 Weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns. Only 06-28 is interpolated; 09-27 is
completed from six observed days.

**Sunday day-of-week factor (the only completion parameter needed).** Sunday increment ÷ mean daily rate
of the week it closes.

*Cases:* 08-16 76/91.43 = 0.831; 08-23 70/80.43 = 0.870; 08-30 59/73.71 = 0.800; 09-06 82/83.71 = 0.980;
09-13 58/81.71 = 0.710; **09-20 61/67.857 = 0.899**. Six-week mean = 5.090/6 = **0.848**; last four =
3.389/4 = 0.847. **Adopted 0.85.**
*Deaths:* 08-16 53/52.43 = 1.011; 08-23 38/43.14 = 0.881; 08-30 39/38.57 = 1.011; 09-06 51/39.43 = 1.293;
09-13 35/40.57 = 0.863; **09-20 33/31.71 = 1.041**. Mean = 6.100/6 = **1.017 → adopted 1.02.**
The death channel keeps a weekend *surplus* against the case channel's Sunday deficit, because death
registration is less lab-dependent than confirmation.

**Completing the cohort week 2026-09-27.**
- Cases: six observed days 09-21…09-26 sum to 8067 − 7733 = **334** (40, 47, 70, 56, 43, 78).
  With Sun = 0.85 × W/7: W = 334 + 0.85W/7 → W(1 − 0.121429) = 334 → 0.878571 W = 334 → W = **380.2**;
  Sun = 0.85 × 380/7 = **46.2 → 46**; 334 + 46 = **380**, cases(09-27) ≈ **8113**.
- Deaths: six observed days sum to 3901 − 3732 = **169** (27, 20, 20, 34, 19, 49). With Sun = 1.02 × W/7:
  0.854286 W = 169 → W = **197.8**; Sun = 1.02 × 198/7 = **28.9 → 29**; 169 + 29 = **198**,
  deaths(09-27) ≈ **3930**.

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
| 2026-09-20 | 7733 | **475** (est. was 486) | 3732 | **222** (est. was 234) | 0.467 |
| 2026-09-27 | 8113\* | **380\*** | 3930\* | **198\*** | 0.521 |

\* Sunday-completed from six observed days.

**Daily arithmetic for the cohort week (no batch artefact).**
- Case increments 09-21…09-26: **40, 47, 70, 56, 43, 78**; mean 55.67/day; max/mean = 78/55.67 = **1.401**
  (contrast 07-22, where max/mean ≈ 5 — the demonstrated batch-release signature).
- Death increments: **27, 20, 20, 34, 19, 49**; mean 28.17/day; max/mean = 49/28.17 = **1.740**. The 49 on
  Saturday 09-26 is the largest single death day since early September and is 1.74× the week's mean —
  a *partial* retrospective-confirmation signal, but not a batch. It is the reason the death-side
  starting level (198) is treated as slightly inflated in §4.
- Mon–Sat totals by week: 514 (w/e 09-13) → **414** (09-20) → **334** (09-27). Ratios 0.805, 0.807 —
  two essentially identical ~19.5% falls on a truncation-free like-for-like basis. **This is the
  observation that retires last run's oscillation argument.**

**Growth — the central finding.**
- Weekly mean daily case rate: 91.43 (08-16 peak) → 80.43 → 73.71 → 83.71 → 81.71 → **67.86 (09-20)** →
  **54.31 (09-27 est)**. Week-on-week ratios 0.880, 0.917, 1.136, 0.976, **0.830**, **0.800**.
- Rolling 7-day windows aligned to the anchor (cum(d2) − cum(d1−1)):
  08-30…09-05 = 6604 − 6100 = 504 → 72.00/day; 09-06…09-12 = 7200 − 6686 = 514 → 73.43/day;
  09-13…09-19 = 7672 − 7200 = 472 → 67.43/day; **09-20…09-26 = 8067 − 7672 = 395 → 56.43/day**.
  Ratios 1.020, 0.918, **0.837** — two consecutive falls, truncation-free.
- **Interpolation-free two-week comparison.** Cases: 09-13→09-26 = (8067 − 7200)/14 = 867/14 =
  **61.93/day** against 08-30→09-12 = (7200 − 6100)/14 = 1100/14 = **78.57/day**. Ratio 0.7882 over two
  weeks → per week √0.7882 = **0.8878 → −11.2%/week**. Unlike last run, the 14-day view is now clearly
  negative; the two views no longer conflict.
- **Log-linear regression on the weekly case level** (ln y on x = 0,1,…):
  - 3 points 572, 475, 380: ȳ = 6.150873; Σ(x−x̄)(y−ȳ) = −0.40897, Σ(x−x̄)² = 2 → slope **−0.2045/wk = −18.5%**
  - 4 points 586, 572, 475, 380: ȳ = 6.206485; Σ = −0.74264, Σ(x−x̄)² = 5 → **−0.1485/wk = −13.8%**
  - 5 points 516, 586, 572, 475, 380: ȳ = 6.214410; Σ = −0.82189, Σ = 10 → **−0.0822/wk = −7.9%**
  - 6 points 563, 516, 586, 572, 475, 380: ȳ = 6.234222; Σ = −1.11907, Σ = 17.5 → **−0.0639/wk = −6.2%**
- **Rt proxy**, R ≈ exp(2 × weekly log-growth) with a ~2-week EVD generation interval:
  3-wk → exp(−0.409) = **0.664**; 4-wk → exp(−0.297) = **0.743**; 5-wk → exp(−0.164) = **0.848**;
  6-wk → exp(−0.128) = **0.880**; last w/w (0.800) → 0.640; rolling-7 ratio (0.837) → 0.700.
  **Adopted read: Rt ≈ 0.72–0.85** (was 0.88–0.96 last run, 1.02–1.05 two runs ago). Halving time at
  the adopted central −9.0%/week = ln2/0.0943 = **7.3 weeks**; at the observed 4-week slope, 4.7 weeks.
- **Deaths.** Weekly level 367 → 302 → 270 → 276 → 284 → **222** → **198**; ratios 0.823, 0.894, 1.022,
  1.029, **0.782**, **0.892**. Rolling 7-day: 08-30…09-05 = 3175 − 2950 = 225 → 32.14/day;
  09-06…09-12 = 3475 − 3226 = 249 → 35.57; 09-13…09-19 = 3699 − 3475 = 224 → 32.00;
  **09-20…09-26 = 3901 − 3699 = 202 → 28.86/day**; ratios 1.107, 0.897, **0.902**.
  Log-linear: 4 points 276, 284, 222, 198 → Σ = −0.62134/5 = **−0.1243/wk (−11.7%)**; 5 points 270, 276,
  284, 222, 198 → Σ = −0.83802/10 = **−0.0838/wk (−8.0%)**. Adopted death regime: **an established
  decline of −8 to −12%/week**, which is the closest data-anchored estimate of the *sustainable* rate of
  fall and is what the adopted case path is calibrated near.
- Adopted current level: the completed cohort week, **380 cases / 198 deaths (54.3 / 28.3 per day)**.
  Corroborating case estimates: rolling-7 56.43/day, 6-day Mon–Sat 55.67/day, last-4-day
  (8067 − 7820)/4 = 61.75/day, 14-day 61.93/day.

**Interpretation and the counterweights that shape the bands.**
(a) **The fall is real transmission, not an ascertainment artefact.** Deaths fell with cases in both
    weeks (−21.8% then −10.8% week-on-week; rolling-7 −10.2% then −9.8%). Backlog or testing effects
    move cases without moving deaths; these moved together. Applied symmetrically to the rebound test
    used two runs ago.
(b) **The isolation-stock signal has reversed — but is not clean.** `national_suspected_cases_in_isolation`
    calendar-week means: 842.2 (w/e 09-13, 5 of 7 days) → **914.75** (w/e 09-20, 4 days: 938, 930, 905,
    886) → **619.4** (w/e 09-27, 5 days: 839, 885, 453, 446, 474). Suspects held per unit of weekly
    confirmed incidence: 842.2/572 = 1.472 → 914.75/475 = **1.926** → 619.4/380 = **1.630**. The stock
    that was accumulating has drained. If it drained by confirmation we would see a case bump — we do
    not; if it drained by negative discharge, that corroborates a genuine incidence fall. **But** the
    09-23/24/25 isolation values come from the same mis-parsed grid that produced "recovered = 70/56/43",
    so the halving **cannot be verified in-repo**. Treated as neutral, and as the main reason the right
    tail is not collapsed.
(c) The investigation queue's last reading (14673 on 08-05) is **52 days stale**; 14673/8067 = **1.82:1**
    against cumulative confirmations — an apparent improvement that is purely an artefact of a frozen
    numerator. A large releasable pool may remain, with the 07-22 batch as a demonstrated release
    mechanism → **upside batch risk that cannot be ruled out or sized**.
(d) **Case-management throughput is flat.** Cumulative recovered 1726 (09-13) → 1798 (09-16) → 1879
    (09-19) → 1951 (09-22): 225 over 9 days = **25.0/day**, unchanged from the 23–26/day of the last
    five weeks. No justification for assuming a sharply falling marginal CFR.
(e) **Active-case proxy (cases − deaths − recovered) has stopped growing.** 2022 (09-13), 2094 (09-19),
    **2090 (09-22)**; against 2051 on 09-15 → +1.9%/week, down from +6.6% and +7.4% in the two prior
    runs. Arithmetic for the current week: 380 new − 198 deaths − ~175 recovered = **+7**, i.e. the pool
    is turning over. Consistent with incidence past its peak and the epidemic now resolving.

**Read adopted:** the reported epidemic peaked in the week to 2026-08-16 (640), oscillated 516–586 for a
month, and has now fallen for **two consecutive weeks** to ~380 confirmed cases/week (~54/day), with the
death curve following (~198/week). Rt proxy 0.72–0.85. No pharmaceutical effect invoked.

**Central path (cases).** Adopted weekly ratios **0.89, 0.90, 0.92, 0.93** — a sustained decline that
decelerates as the epidemic thins into residual chains (the standard tail behaviour as Rt approaches 1
from below, and the reason the median is not set at the realised −20%/week). The implied average of
**−9.0%/week** sits between the 5-week log-slope (−7.9%) and the 4-week (−13.8%), and inside the death
channel's −8 to −11.7%.

| week ending | weekly level | derivation |
|---|---|---|
| 2026-09-27 | **380** (est) | completed cohort week |
| 2026-10-04 | **338** | 380 × 0.89 = 338.2 |
| 2026-10-11 | **304** | 338 × 0.90 = 304.2 |
| 2026-10-18 | **280** | 304 × 0.92 = 279.7 |
| 2026-10-25 | **260** | 280 × 0.93 = 260.4 |

Net change at +4: 260/380 = **0.684 → −31.6%**.
- **+1 (8 days, 09-27 → 10-04):** the unpublished Sunday 09-27 (**46**) plus the week ending 10-04
  (**338**) = **384**.
- +2: **304**; +3: **280**; +4: **260**.
Cumulative cases = 8067 + 384 = **8451**; +304 = **8755**; +280 = **9035**; +260 = **9295**.
Σ of the four `new` medians = 384+304+280+260 = **1228** = 9295 − 8067 ✔.

**Central path (deaths)**, from a data-estimated marginal CFR applied to the case path. Observed
same-interval reported CFR: 0.498, 0.500, 0.525, **0.573**, 0.536, 0.523, **0.471**, 0.497, **0.467**,
**0.521 (09-27 est)** — a 0.467–0.521 band over the last four weeks. Robust two-week
(222+198)/(475+380) = 420/855 = **0.4912**; three-week (284+222+198)/(572+475+380) = 704/1427 = **0.4933**.
Lagged cross-checks (deaths week k / cases week k−1): 222/572 = 0.388; 198/475 = 0.417 — lower, as
expected while incidence falls. On cumulatives, deaths(09-26)/cases(09-19) = 3901/7672 = 0.5085.
Adopted marginal CFR path **0.492, 0.486, 0.480, 0.476** — anchored on the three-week robust 0.4933 and
easing only gently, because the outcome-based CFR is improving ~0.3–0.4 pp/week (below) and recoveries
are flat (§3.1 d).
- **+1 (8 days):** Sunday 09-27 deaths from the completion (**29**) + 0.492 × 338 = 166.3 → 29 + 166 = **195**
- **+2:** 0.486 × 304 = 147.7 → **148**   •   **+3:** 0.480 × 280 = 134.4 → **134**   •   **+4:** 0.476 × 260 = 123.8 → **124**
Cumulative deaths: 3901 + 195 = **4096**; +148 = **4244**; +134 = **4378**; +124 = **4502**.
Σ of the four `new` medians = **601** = 4502 − 3901 ✔. Weekly death levels: 198 (now) → **166**
(w/e 10-04, = 195 − 29) → 148 → 134 → 124; net at +4 = 124/198 = **−37.4%**, steeper than the case net
(−31.6%) because the current death level (198) sits at a same-week ratio of 0.521, above the 0.493
three-week mean — mean reversion, not an inconsistency (and the 09-26 spike of 49 is the likely reason
the level is high).

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 3901/8067 = **48.36%**. Recent: 3732/7733 = 48.26%
  (09-20), 3779/7820 = 48.32% (09-22), **48.36%** (09-26) — a mild upward drift within a 48.2–48.4% band.
- Outcome-based (resolved only) at the last date with a recovered value: 3779/(3779 + 1951) = **65.95%**
  (09-22), from 66.72% (09-16), 67.04% (09-10), 68.08% (08-30) — improving ~0.3–0.4 pp/week.
- Forecast marginal CFR on the cumulative increments: +1 195/384 = **0.508**; +2 343/688 = **0.499**;
  +3 477/968 = **0.493**; +4 601/1228 = **0.489** — all inside the observed same-interval range
  0.467–0.573 ✔, converging on the three-week robust 0.493.
- Forecast cumulative CFR path: 4096/8451 = 48.47% → 4244/8755 = 48.47% → 4378/9035 = 48.46% →
  4502/9295 = **48.43%** — essentially flat from 48.36%, matching the observed mild drift ✔.
- **Band corners stay in band.** Marginal CFR at the +4 cumulative-increment corners:
  lo90 341/725 = 0.470; lo50 476/990 = 0.481; median 0.489; hi50 743/1493 = 0.498; hi90 1009/1979 = 0.510 —
  all inside 0.467–0.573 ✔. At +1: lo90 126/265 = 0.475; hi90 287/530 = 0.542 ✔.

### 3.2 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the *cumulative
increment* path. The increment at each horizon is given a two-sided lognormal shape,
quantile = median × exp(σ·z) with **σ_down > σ_up** (the left tail is the wider one this run — the
inverse of the last four runs — because three of the last four +1 medians were too high, and because
the two realised weekly ratios, 0.830 and 0.800, sit *below* the adopted 0.89). Standard-normal z at
the required percentiles: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524,
35th −0.385, 40th −0.253, 45th −0.126, 50th 0, mirrored above.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.2256 / 0.1958 | 0.2650 / 0.2350 | 0.2950 / 0.2650 | 0.3200 / 0.2900 |
| cases, weekly `new` | (= +1 increment) | 0.3000 / 0.2750 | 0.3350 / 0.3100 | 0.3650 / 0.3400 |
| deaths, cumulative increment | 0.2650 / 0.2350 | 0.2950 / 0.2650 | 0.3200 / 0.2900 | 0.3450 / 0.3150 |
| deaths, weekly `new` | (= +1 increment) | 0.3350 / 0.3100 | 0.3650 / 0.3400 | 0.3950 / 0.3700 |

Worked example (cases +1, median 384): lo90 = 384 × exp(−1.645 × 0.2256) = 384 × 0.68997 = 264.9 → **265**;
hi90 = 384 × exp(1.645 × 0.1958) = 384 × 1.37993 = 529.9 → **530**; lo50 = 384 × exp(−0.674 × 0.2256) =
384 × 0.85897 = 329.8 → **330**; hi50 = 384 × exp(0.674 × 0.1958) = 384 × 1.14106 = 438.2 → **438**.
Cumulative = 8067 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band: −31.0/+38.0% at +1 → −40.9/+61.1% at +4)
   because trend uncertainty compounds: each extra week multiplies an uncertain ratio.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −45.0/+75.0% vs +4 cumulative increment −40.9/+61.1%), because a single week's count is noisier than
   a four-week aggregate, in which week-to-week noise partly averages out.
3. *Deaths are wider than cases at the same horizon and type* (σ +0.03 to +0.04), because the counts are
   ~half the size (more Poisson noise) and because retrospective death confirmation adds a lumpier
   arrival process — evidenced by the 49 on 09-26 (1.74× the week's mean) and by the 07-22 event's
   proportionally larger death uplift.
4. The bands are **narrower than last run's at +1** (−31.0/+38.0% vs −30.0/+36.0% is comparable, but on a
   base determined from 6 observed days rather than 5, and requiring only the stable Sunday factor) and
   **comparable at +4** (−40.9/+61.1% vs −40.8/+57.2%) — the extra upside reflects (b) and (c).

Sanity in daily terms: +4 cumulative increment lo90 725 over 29 days = 25.0/day (−54% on the current
54.3/day → the −20%/week slide continues) and hi90 1979 = 68.2/day (+26% → the fall stalls and partly
reverses, or a backlog release lands). +4 weekly-new hi90 455 = 1.20 × the current 380 — a full return
above the current level is retained at 5% probability, not excluded.

**Monotonicity checks (all ✔).** Case cumulative increments are non-decreasing across horizons at every
quantile: lo90 265/445/596/725; lo50 330/575/793/990; median 384/688/968/1228; hi50 438/806/1157/1493;
hi90 530/1013/1497/1979. Deaths: lo90 126/211/282/341; lo50 163/281/384/476; median 195/343/477/601;
hi50 228/410/580/743; hi90 287/530/769/1009. Cumulative levels therefore exceed the anchor and are
non-decreasing across horizons at every quantile ✔. All values are non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). The regimes are defined on the new-case
and new-death curves, never on the cumulative series, and each metric's regime is read from its own series.

### 4.1 Current dynamics (both metrics)

| | cases | deaths |
|---|---|---|
| weekly level now | **380** (w/e 09-27, 6/7 days observed) | **198** |
| last two w/w ratios | 0.830, **0.800** | 0.782, **0.892** |
| rolling-7 ratios (last two) | 0.918, **0.837** | 0.897, **0.902** |
| 3 / 4 / 5 / 6-wk log slopes | −18.5% / −13.8% / −7.9% / −6.2% per wk | — / −11.7% / −8.0% / — |
| Rt proxy = exp(2·slope) | **0.66 – 0.88**, adopted **0.72–0.85** | 0.79 – 0.85 |
| halving time at adopted median | 7.3 weeks | 6.1 weeks |
| batch artefact in cohort week? | no (max/mean 1.401) | no, but 09-26 = 49 is 1.74× the mean |

`continued_trend` therefore means **"the established decline of roughly −10 to −20%/week persists"**.
This is the fifth consecutive re-basing of the term (three runs ago −4 to −6%/wk; two runs ago −1 to −4%;
last run 0 to −3.5%; last run's revision −1 to −4%), stated explicitly so the files are comparable.
`peak_decline` = a materially **steeper** fall than that; `plateau` = the decline **stops** (net change
within a small band around zero); `reacceleration` = a clear net **upward** move.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now. The `peak_decline` boundary is the steepest
current weekly ratio compounded k times (cases 0.80^k of 380; deaths 0.80^k of 198 — widened from 0.82
on the death side because the 09-26 spike makes the 198 base likely a little high). The `plateau` band is
±5/9/12/15% at +1/+2/+3/+4 — widening with horizon because a larger absolute net change is needed to
count as "substantial" over a longer window. `continued_trend` is everything in between.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 304 | 304–361 | 361–399 | 399 | 158 | 158–188 | 188–208 | 208 |
| +2 | 243 | 243–346 | 346–414 | 414 | 127 | 127–180 | 180–216 | 216 |
| +3 | 195 | 195–334 | 334–426 | 426 | 101 | 101–174 | 174–222 | 222 |
| +4 | 156 | 156–323 | 323–437 | 437 | 81 | 81–168 | 168–228 | 228 |

**The probabilities are the Numbers predictive mass in each bin — not free-hand.** For +2…+4 the weekly
`new` quantile ladder from §3.2 *is* the weekly level at the horizon, so the bin probability is read by
linear interpolation between adjacent quantiles. For +1 the weekly level is the 8-day increment minus its
Sunday-09-27 component, which scales with the path: weekly level ≈ 0.880 × (+1 new) for cases
(46/384 = 0.1198) and 0.8513 × (+1 new) for deaths (29/195 = 0.1487).

*Worked example — cases +1.* The +1 new ladder ×0.880 gives levels 233, 253, 268, 280, 290, 300, 310,
319, 328, **338**, 347, 355, 364, 374, 385, 399, 414, 435, 466 at the 5th…95th percentiles.
P(level < 304) = 30 + 5 × (304 − 300)/(310 − 300) = 30 + 2.0 = **32.0%** → `peak_decline` 0.32.
P(level < 361) = 60 + 5 × (361 − 355)/(364 − 355) = 60 + 3.33 = **63.3%** → `continued_trend`
0.633 − 0.320 = **0.31**. P(level < 399) = **80.0%** → `plateau` 0.800 − 0.633 = **0.17**;
`reacceleration` = 1 − 0.800 = **0.20**. Sum 1.00 ✔.

*Worked example — cases +4.* Ladder 143, 163, 178, 191, 203, 215, 226, 237, 248, **260**, 271, 283, 296,
311, 327, 346, 370, 402, 455. P(< 156) = 5 + 5 × (156 − 143)/20 = **8.3%**;
P(< 323) = 70 + 5 × (323 − 311)/16 = **73.8%**; P(< 437) = 90 + 5 × (437 − 402)/53 = **93.3%**.
→ PD 0.08, CT 0.738 − 0.083 = **0.66**, PL 0.933 − 0.738 = **0.19**, RA 1 − 0.933 = **0.07**.

**DRC cases**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.31 | 0.20 | 0.17 | 0.32 | 0.69 |
| +2 | 0.45 | 0.13 | 0.19 | 0.23 | 0.55 |
| +3 | 0.58 | 0.09 | 0.19 | 0.14 | 0.42 |
| +4 | 0.66 | 0.07 | 0.19 | 0.08 | 0.34 |

**DRC deaths** (same method; +1 P(< 158) = 40 + 5 × (158 − 155)/6 = 42.5%, P(< 188) = 70.0%,
P(< 208) = 80 + 5 × (208 − 203)/9 = 82.8%)

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.28 | 0.17 | 0.13 | 0.42 | 0.72 |
| +2 | 0.41 | 0.11 | 0.15 | 0.33 | 0.59 |
| +3 | 0.56 | 0.07 | 0.15 | 0.22 | 0.44 |
| +4 | 0.65 | 0.05 | 0.16 | 0.14 | 0.35 |

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔.

**Reading the pattern.**
- `continued_trend` **rises** with horizon (0.31 → 0.66 for cases) and `peak_decline` falls. This is a
  direct arithmetic consequence of the bin construction, not a change of view: at +1 the CT bin spans
  only 304–361 (−20% to −5%), a ±7.5pp window that one week's noise easily overshoots, whereas at +4 it
  spans 156–323, which covers most of the predictive mass. Point-in-time probabilities need not be
  monotone and here they are strongly non-monotone ✔.
- `reacceleration` is **cut hard** at every horizon (cases 0.20 → 0.13 → 0.09 → 0.07 against last run's
  0.20 / 0.18 / 0.17 / 0.16) because the specific in-repo precedent that supported it — the 08-30 trough
  Mon–Fri footprint rebounding +13.6% — was tested this week and failed: the identical footprint produced
  a *second* ~19.5% fall. It is not taken to zero because (i) the 07-22 batch release is still a
  demonstrated mechanism against a 52-day-dark investigation queue of ≥14673, and (ii) the isolation-stock
  halving cannot be verified (§3.1 b).
- `peak_decline` is the **largest bin for deaths at +1 (0.42)** and nearly so for cases (0.32). This is
  the mechanical consequence of a median that decelerates (−11% for cases in week 1) sitting close to the
  bin boundary set at the *observed* −20%: a large share of paths simply keep falling at the realised
  rate. Reporting artefacts can move these regimes — the regimes are defined on the reported series — and
  a partial backlog release would push mass from PD into PL/RA.
- **Death `any` exceeds case `any` at every horizon** (0.72/0.59/0.44/0.35 vs 0.69/0.55/0.42/0.34),
  reversing last run's ordering. The reason is specific and stated: the death-side *current level* (198)
  is inflated relative to the case-implied level by the 09-26 retrospective spike (same-week ratio 0.521
  against a three-week robust 0.493), so more of the death predictive mass lands below the PD boundary
  through mean reversion alone.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened, repeatedly, and produced onward generations;
   P(onward | importation) is demonstrably not small (5/15 = 0.33 at national level).
2. *Base rate (in-repo).* Across 19.1 weeks (2026-05-14 → 2026-09-26 = 135 days) in which DRC reached
   8067 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the
   first ~6 weeks; Uganda's last case was **2026-06-21**, i.e. **97 days** before the anchor and
   **100 days** before the forecast date. **Eight of the nine neighbours have recorded no case in
   ~19 weeks.** A strong and strengthening empirical brake.
3. *Force of infection (in-repo).* DRC weekly incidence is now **~380** against the 486 assumed by the
   prior run (ratio **0.782**), and the four-week cumulative forecast increment is **1228** against 1959
   (ratio **0.627**). §3.1 finds the fall is real transmission and §4 moves mass decisively toward
   decline. Every per-neighbour +4 importation probability is therefore scaled **×0.80** from the
   2026-09-22 run — between the two ratios, damped upward because importation responds sub-linearly to
   incidence at this still-high absolute level and because the neighbour-side blind spots are unquantified.
4. *Corridor geography (partly evidenced in-repo).* `README_bdbv2026_mobility_data.md` records seven
   DRC→Uganda points of entry with **4357 mean daily passengers**, every one in **Ituri** (Ariwara, Aru,
   Mahagi, Boga) or **Nord Kivu** (Kamango, Mutwanga, Binza) — the same two provinces that supply the
   Flowminder short-trip cohort origin zones (Bunia, Mongbwalu, Nyankunde, Rwampara; Beni, Butembo,
   Katwa). Direct in-repo evidence that the epicentre sits on the **Uganda** corridor, with Ituri also
   reaching toward South Sudan/CAR in the north and Nord-Kivu toward Rwanda in the south.
5. *Demonstrated interruption (in-repo).* 5465 travellers screened, 594/604 alerts verified (98.3%),
   821/831 contacts completing 21-day follow-up (98.8%), 3525 persons tested — active border/alert
   control is in place regionally and has worked.

**Drivers that could not be assessed.** The repo contains **no sub-national DRC case data**, so the
distance from active transmission to each specific border is inferred only from the mobility layers, not
measured. There is **no neighbour-side surveillance data at all** (no testing volumes, alert counts or
preparedness indices for any of the nine), so the relative detection capacity ranking and the
`f_max` onward-transmission priors are **structural priors**, not data. The mobility mirror is frozen at
`checked_at` 2026-07-27 and measures only the DRC→Uganda direction; there is no quantified corridor for
any other neighbour. Uganda's own feed is **63 days stale**, so a Uganda event in August or September
would be invisible here.

**Construction.** The event window starts at the information cutoff (2026-09-29T00:00Z), so it spans
**6 / 13 / 20 / 27 days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour,
then scaled back to +1…+3 in proportion to the **cumulative forecast DRC incidence in the event window**.
From §3.1, the anchor→horizon increments are 384/688/968/1228, of which the pre-cutoff days 09-27 (≈46)
and 09-28 (≈338/7 ≈ 48) must be removed: **290 / 594 / 874 / 1134**, giving fractions
290/1134 = **0.2557**, 594/1134 = **0.5238**, 874/1134 = **0.7707**, **1.0000**. This makes the spillover
CSV a mechanical function of the numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in DRC's outbreak weeks 1–6, then **zero in the following fourteen weeks**; a Jeffreys-style
weekly point estimate is 0.5/14 = **0.0357**. Last run's adopted hazard was 0.058/week; scaling by the
incidence ratio (0.782, damped) and the 7% fall in the empirical base gives **0.047/week** adopted.
Cumulative hazard H = 0.047 × days/7 → 0.0403, 0.0873, 0.1343, 0.1813; P(≥1) = 1 − e^(−H) =
**0.039, 0.084, 0.126, 0.166**. The incidence-fraction scaling of the +4 value gives 0.166 × (0.2557,
0.5238, 0.7707) = 0.042, 0.087, 0.128 — within 0.003 of the hazard model at every horizon. The
**incidence-scaled values (0.042, 0.087, 0.128, 0.166) are adopted**, so all nine neighbours are tied to
the same Numbers path.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation in this outbreak; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 14 weeks case-free with 98.8% contact-tracing completion | **0.166** | 0.30 (evidenced: 5 local / 15 imported = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.057 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.049 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.037 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.025 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.018 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.018 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.016 | 0.30 |
| Angola | south-western DRC border, farthest | 0.012 | 0.30 |

Scaling arithmetic (example, Rwanda): 0.071 (prior +4) × 0.80 = 0.0568 → **0.057**; +1 = 0.057 × 0.2557 =
0.01458 → **0.015**; +2 = 0.057 × 0.5238 = 0.02986 → **0.030**; +3 = 0.057 × 0.7707 = 0.04393 → **0.044**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, the residual cross-border events are treated as **independent**, so
ANY = 1 − ∏(1 − p_i). This is a mild assumption: correlated shocks (a single large cross-border movement
event) would push ANY down toward max_i p_i, and the bound check confirms the result stays well inside
the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.90194 | **0.098** | 0.042 | 0.102 | ✔ |
| +2 | 0.80880 | **0.191** | 0.087 | 0.207 | ✔ |
| +3 | 0.72714 | **0.273** | 0.128 | 0.307 | ✔ |
| +4 | 0.65835 | **0.342** | 0.166 | 0.398 | ✔ |

(+4 product: 0.834 × 0.943 = 0.78646; × 0.951 = 0.74792; × 0.963 = 0.72025; × 0.975 = 0.70224;
× 0.982 = 0.68960; × 0.982 = 0.67719; × 0.984 = 0.66635; × 0.988 = **0.65835**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.42, 0.66, 0.85, 1.00) for the
6/13/20/27-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.128 × 0.30 × 0.85 = 0.03264 → **0.033**; South Sudan +4 =
0.049 × 0.45 × 1.00 = 0.02205 → **0.022**; Angola +1 = 0.003 × 0.30 × 0.42 = 0.00038 → **0.001**
(floored at 0.001 to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 0.015 (Σ 0.015, max 0.005 ✔), +2 0.044 (Σ 0.045, max 0.017 ✔), +3 0.083
(Σ 0.086, max 0.033 ✔), +4 0.124 (Σ 0.131, max 0.050 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.342).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-09-26, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: mildly favourable.** Reported confirmed CFR = 3901/8067 = **48.36%**,
drifting up 0.10 pp over the last week and inside a 48.2–48.4% band for four weeks. On the resolved cohort
3779/(3779 + 1951) = **65.95%** (09-22), improving ~0.3–0.4 pp/week from 68.08% (08-30). Marginal
same-interval: 0.523 → 0.471 → 0.497 → **0.467** → **0.521 (09-27 est)**, three-week robust **0.4933**.
The only in-repo counterfactual for a well-ascertained, early-treated BDBV cohort is Uganda: **2/20 = 10%**
(18/20 recovered, all cases detected via screening/contact tracing, **3525 tests for 20 confirmed = 176
tests per case**). The DRC-vs-Uganda gap (0.48 vs 0.10) cannot plausibly be all care quality — a large
part remains selective confirmation of severe/fatal presentations. Both channels fell together over two
weeks, so the fall is not an ascertainment shift in either direction.

**Signal 2 — community deaths / retro-confirmation: unchanged adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred; the 09-26 increment of 49 (1.74× that week's mean) is a smaller instance.
`national_cumulative_suspected_deaths` was last populated 2026-07-11 (value 91) and is in `missing_columns`
for every subsequent INSP fallback — the suspected-death channel has been dark for **77 days (11 weeks)**.

**Signal 3 — testing / lab backlog: could not assess; now 52 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**; the mirror's
latest for that column is 2026-08-04 (13393). Ratio to cumulative confirmations 14673/8067 = **1.82:1**
(was 1.93) — but the numerator is 52 days stale while the denominator grew 5.9% in eight days, so the
apparent improvement is an artefact of a frozen numerator and **cannot be read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: ambiguous, and this run's largest unresolved item.**
Weekly means of `national_suspected_cases_in_isolation`: 842.2 (w/e 09-13) → **914.75** (w/e 09-20) →
**619.4** (w/e 09-27). Suspects per unit of weekly confirmed incidence: 1.472 → **1.926** → **1.630**.
The stock that was accumulating has drained by ~32% in a week. Read one way (negative discharge as
incidence genuinely falls) this is favourable; read another (a reporting/definition change, or a parse
artefact from the same mis-parsed 09-23/24/25 grid that produced "recovered = 70/56/43") it carries no
information. **Cannot be resolved in-repo → treated as neutral**, where last run it was clearly adverse.
The removal of that adverse signal is the main reason the case reporting rate is nudged up.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness
in this feed, whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604
alerts verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: core stable, but the restatement streak broke.** Cases and
deaths are monotone across **35 consecutive days** (08-23 → 09-26, deaths blank only on 09-16), with
mirror corroboration to 09-21. Against that: **one SitRep supersession was logged this week** (the 09-22
n°131 re-issue) and the 09-23/24/25 grids carried an impossible `recovered` value. Mildly adverse for the
auxiliary channels, neutral for the forecast target.

**Triangulation → one reporting-rate distribution per metric.** Signals 1 and (for the target columns) 6
are favourable; Signal 4 has moved from adverse to neutral; Signals 2, 3 and 5 are unchanged-adverse or
unassessable. Net: a **small upward revision**, justified additionally by the mechanical argument that
response capacity per incident case has roughly doubled since mid-August (recoveries flat at ~25/day and
isolation capacity freed while weekly incidence fell 640 → 380), which normally improves ascertainment.
The revision is deliberately small (+2.2% for cases, +1.6% for deaths) because none of the adverse signals
was resolved and three of them are simply invisible.

| metric | reporting_rate median | 50% | 90% | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.465** (was 0.455) | 0.378–0.550 | 0.280–0.695 | **0.535** | **2.15** |
| DRC deaths | **0.625** (was 0.615) | 0.528–0.715 | 0.420–0.835 | **0.375** | **1.60** |

Deaths are better ascertained than cases (fatal cases are conspicuous, and Signal 2 shows they are
eventually retro-confirmed); the 11-week blackout of the suspected-death channel argues for a cut, but it
is priced in the very wide 90% band rather than the median, because the observed death channel has just
registered two clean falls across 35 monotone days.

**Implied true CFR** = reported CFR × (reporting_rate_cases / reporting_rate_deaths) =
0.4836 × (0.465/0.625) = 0.4836 × 0.7440 = **0.3598 → 36.0%**. Prior runs: 35.7%, 35.7%, 35.6%, 34.6%,
34.8% — **stable within 1.4 pp across six runs** ✔. ~36% for BDBV with saturated care sits sensibly
between Uganda's well-managed 10% and the reported confirmed-cohort 48.4% / 66.0%. This is the
quantitative link to the CFR path in §3.1.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks:
1 − 0.695 = 0.305 ✔; 1 − 0.550 = 0.450 ✔; 1 − 0.280 = 0.720 ✔; 1 − 0.835 = 0.165 ✔; 1 − 0.420 = 0.580 ✔;
1/0.695 = 1.4388 → 1.44 ✔; 1/0.465 = 2.1505 → 2.15 ✔; 1/0.280 = 3.5714 → 3.57 ✔; 1/0.625 = 1.60 ✔;
1/0.835 = 1.1976 → 1.20 ✔; 1/0.420 = 2.3810 → 2.38 ✔. Medians map to medians; no reporting_rate reaches
1.000 (maximum 0.835); all three quantities are monotone transforms of the single reporting-rate
distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-09-27)

This is the **recoverable** part of the shortfall; §6 is the permanent part. The two partition the missing
reports: `still_unreported_+4` ≥ the §6 `underreporting_rate` for the same metric, the small excess being
backfill that lands after +4.

**Structural note — the truncation is one day deep this week.** The cohort week is Mon 2026-09-21 →
Sun 2026-09-27; data ends Saturday 2026-09-26, so **6 of 7 days are observed for both metrics** and the
one missing day is Sunday, worth 0.85/7 = **12.1%** of a case week and 1.02/7 = **14.6%** of a death week.
Three components remain: a 1-day calendar gap, ordinary notification/confirmation delay, and an allowance
for pipeline instability (§6 Signal 6). **Right-truncation is therefore roughly half as deep as last run's
two-day gap**, which is the dominant reason both `unreported_this_week` values fall.

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 09-20) had R_now = 356 of a
now-published calendar-complete **475**, i.e. **25.1%** of the week was missing from the 2-day gap; the
estimated calendar-complete value (486) was **2.3%** high. For deaths, R_now = 166 of a published **222**
→ **25.2%** missing, estimate (234) **5.4%** high. Unlike the week before (where the death truncation was
20.8% against the case channel's 10.1% from the same 1-day gap), a **2-day weekend gap truncates both
channels almost identically**, because the Saturday factors are the asymmetric ones. Noted, and it is why
the case/death `unreported_this_week` gap narrows this run (0.660 vs 0.589) relative to last run
(0.727 vs 0.664).

**DRC delay shape (from the data), and what happened this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean days
  ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈ 197 retrospective deaths
  ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally *larger* for
  deaths than for cases — the asymmetry carried below.
- **One retrospective restatement this week** (the 09-22 SitRep re-issue), ending a two-week streak of
  zero. No other published cumulative changed. Because the INSP series is cumulative **by report date**,
  a case with onset in week W confirmed in week W+1 increments W+1's cumulative rather than restating W's,
  so the occurrence-date late attribution is structurally invisible and must be sized indirectly.
- Indirect sizing, and the change this week: ~619 suspects are held in isolation against ~54
  confirmations/day — roughly **11 days' worth** of confirmations unresolved (was ~13 last run), and the
  suspects-per-confirmation ratio fell 1.93 → 1.63. That supports trimming `R_ever` for cases from 1.22
  to **1.20**; the death multiplier is held at **1.30** (the 09-26 spike of 49 is a live demonstration of
  retrospective death confirmation, and the suspected-death channel has been dark 11 weeks).

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 8067 − 7733 = **334** (6 of 7 days).
- Calendar-complete estimate = 334 + Sunday at 0.85 → 0.878571 W = 334 → W = **380**.
- R_ever (eventual reported for that occurrence week) = 380 × **1.20** = **456**. Counterweights keeping
  it well below the 07-22 precedent of ×1.53: 35 clean monotone days, mirror corroboration to 09-21, an
  internally smooth cohort week (max/mean 1.401, no batch), and a draining rather than accumulating
  suspect stock.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 456 / 0.465 = 980.6 → **981**.
- `unreported_this_week` = 1 − R_now/T = 1 − 334/981 = 1 − 0.34047 = 0.65953 → **0.660** (last run 0.727).
- Permanent shortfall = 1 − 0.465 = **0.535** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.550** (0.015 above the permanent floor = the post-+4 tail; trimmed from
  0.017 because the isolation stock is draining, so less backfill should land after +4).
- Total recoverable within 4 weeks = 0.660 − 0.550 = **0.110**.
- Split, front-loaded because the +1 window closes the 1-day calendar gap outright and the demonstrated
  backfill latency is ~1 week: **62/22/10/6%** → 0.068, 0.024, 0.011, 0.007 (sum 0.110).
- Recursion: 0.660 − 0.068 = 0.592 → −0.024 = 0.568 → −0.011 = 0.557 → −0.007 = **0.550** ✔ (≥ 0.535 ✔).

**DRC deaths arithmetic.**
- R_now = 3901 − 3732 = **169** (6 of 7 days).
- Calendar-complete = 169 + Sunday at 1.02 → 0.854286 W = 169 → W = **198**.
- R_ever = 198 × **1.30** = 257.4 → **257** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry and the 11-week suspected-death blackout).
- T = 257 / 0.625 = 411.2 → **411**.
- `unreported_this_week` = 1 − 169/411 = 1 − 0.41119 = 0.58881 → **0.589** (last run 0.664).
- Permanent shortfall = 1 − 0.625 = **0.375**; `still_unreported_+4` = **0.393** (tail 0.018, held).
- Recoverable = 0.589 − 0.393 = **0.196** — still larger than for cases, the correct asymmetry: the death
  channel carries the bigger retrospective-confirmation component.
- Split **56/25/12/7%** → 0.110, 0.049, 0.024, 0.013 (sum 0.196).
- Recursion: 0.589 − 0.110 = 0.479 → −0.049 = 0.430 → −0.024 = 0.406 → −0.013 = **0.393** ✔ (≥ 0.375 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution,
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The 52-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages (62/22/10/6 and 56/25/12/7) are **structural priors**.

**Quantiles.** They are derived from scenarios that vary (i) the Sunday completion factor (±15%),
(ii) the `R_ever` multiplier (cases 1.08–1.40, deaths 1.15–1.50), (iii) the permanent reporting rate over
its §6 90% range, and (iv) the front-load share (45–75%). Two corner scenarios fix the case 90% range:
*low* (R_ever ×1.08, rr 0.60) → R_ever 410, T 684, unreported = 1 − 334/684 = **0.512**; *high*
(×1.40, rr 0.33) → R_ever 532, T 1612, unreported = 1 − 334/1612 = **0.793**; adopted 90% band
**[0.505, 0.802]**. Deaths: *low* (×1.15, rr 0.78) → 1 − 169/292 = **0.421**; *high* (×1.50, rr 0.46) →
1 − 169/646 = **0.738**; adopted **[0.420, 0.744]**. Because the quantiles come from scenarios rather
than from differencing, the identities hold **exactly at the medians** and only approximately elsewhere,
as the brief allows — but at **every** quantile level `still_unreported` is non-increasing in k and
≤ `unreported_this_week`, verified row by row (e.g. cases hi90: 0.802 ≥ 0.748 > 0.730 > 0.722 > 0.717;
lo90: 0.505 ≥ 0.420 > 0.392 > 0.380 > 0.372; deaths hi90: 0.744 ≥ 0.635 > 0.585 > 0.561 > 0.548).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (10-04, 10-11, 10-18, 10-25) is identical to the
numbers/turning-points/spread `horizon_date` values ✔.

Median identities: cases 0.068 + 0.024 + 0.011 + 0.007 + 0.550 = **0.660** ✔;
deaths 0.110 + 0.049 + 0.024 + 0.013 + 0.393 = **0.589** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's weekly-level quantile ladder through the bin
   boundaries and interpolating — never by classifying the median alone. The median is only one of 19
   ladder points: at +1 the median (338 cases) sits inside `continued_trend`, yet `peak_decline` gets the
   *largest* share (0.32) because 32% of the ladder lies below 304, and `reacceleration` still gets 0.20
   because 20% lies above 399. Every row sums to 1.00 and every `any_substantial_change` is the exact sum
   of its three components ✔. The shift versus last run is driven entirely by the Numbers shift: the
   median weekly path moved from 486 → 484 → 465 → 448 → 432 (−11.1% net) to 380 → 338 → 304 → 280 → 260
   (−31.6% net), and the distribution acquired a fatter left tail (σ_dn > σ_up), which is what pushes
   mass out of `reacceleration` (0.20/0.18/0.17/0.16 → 0.20/0.13/0.09/0.07) and into `peak_decline` and
   `continued_trend`.
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, which is why the §6 nudge (0.455 → 0.465 for
   cases) shifts the *interpretation* of the counts, not the counts. The case-vs-death ascertainment gap
   (0.465 vs 0.625, ratio 0.744) is exactly what turns the reported CFR of 48.36% into a true CFR of
   **36.0%** — within 1.4 pp of all six previous runs — and the reported death-to-case relationship in
   §3.1 is kept consistent with it: the forecast marginal CFR path (0.508 → 0.489 on the cumulative
   increments) extrapolates the *observed* 0.467–0.521 band and the three-week robust 0.4933, not an
   assumed improvement. The one place ascertainment does move the counts is the +1 interval, which
   explicitly contains the cohort-week backfill (§7) — see item 4.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the truncation-inflated total shortfall for the cohort week; the §6
   `underreporting_rate` is the permanent floor; the recoverable backfill is defined as the difference.
   `still_unreported_+4` ≥ `underreporting_rate` in both metrics by a deliberately small tail — cases
   0.550 vs 0.535 (+0.015); deaths 0.393 vs 0.375 (+0.018). Implied share of the cohort's true counts
   reported by +k (assuming the cohort's ascertainment matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.465 | deaths 1 − still_unrep | ÷ 0.625 |
   |---|---|---|---|---|
   | +1 | 0.408 | 87.7% of all reports that will ever arrive | 0.521 | 83.4% |
   | +2 | 0.432 | 92.9% | 0.570 | 91.2% |
   | +3 | 0.443 | 95.3% | 0.594 | 95.0% |
   | +4 | 0.450 | 96.8% | 0.607 | 97.1% |

   Both are plausible: ~88% / ~83% of the eventual reports for a week have landed one week after its
   close, ~97% after four. The brief's literal product `reporting_rate × (1 − still_unreported_+k)` gives
   0.190/0.201/0.206/0.209 (cases) and 0.326/0.356/0.371/0.379 (deaths); that product applies the
   ascertainment discount a second time to a fraction already expressed relative to *true* counts, so the
   direct column above is the coherent reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog arrival assumption is shared. The +1 increment of 384 cases
   explicitly contains the cohort-week Sunday (46 of the 384, or 12.0%), and §7's `late_report_+1` of
   0.068 of the true cohort (≈ 0.068 × 981 ≈ 67 cases) is the occurrence-date backfill that arrives in
   the same +1 window — both sit inside the same +1 number. The recent *dip* is read in the light of §7
   exactly as the brief requires, but in the opposite direction from last run: because the truncation is
   only **one** day deep (versus two), the observed 334 over six days is a far more complete picture of
   the cohort week than last run's 356 over five days, so the dip is **not** discounted as truncation —
   which is precisely why the +1 median applies a −11% weekly step instead of last run's flat carry.
   The lesson from the realised cohort is written into the completion: last run's *Saturday* factors were
   the wrong ones (realised 0.855 / 0.725 against adopted 1.03 / 1.02), and this run needs no Saturday
   factor at all, so the completed w/e 09-27 (380 / 198) rests only on the far more stable Sunday factor.
5. **Spillover ↔ the rest.** Same anchor (2026-09-26), same horizon dates (10-04, 10-11, 10-18, 10-25),
   same `days_from_anchor` (8, 15, 22, 29), same hotspot read. The +1…+3 scaling fractions (0.2557,
   0.5238, 0.7707) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.1 propagates mechanically. The **×0.80 scaling** on every +4 importation
   probability is the direct consequence of §3.1's four-week increment falling to 1228 from 1959 (ratio
   0.627) and of §4's shift of mass toward decline, damped upward because importation is sub-linear in
   incidence at this absolute level. The DRC trajectory near each border enters each neighbour's number
   through that single shared incidence path: the epicentre is placed on the eastern corridor by the only
   in-repo mobility evidence (all seven DRC→Uganda PoEs, 4357 passengers/day, in **Ituri and Nord Kivu**,
   the provinces supplying the Flowminder cohort origins), so **Uganda (0.166) ≫ Rwanda (0.057) >
   South Sudan (0.049) > Burundi (0.037)** dominate, while the western and southern neighbours (RoC,
   Zambia, Angola, 0.012–0.018) are farthest from it. Uganda's own hazard model (0.047/week, from its 14
   zero weeks) and the incidence scaling agree to within 0.003 at every horizon — one exposure parameter,
   two views. Every non-Uganda per-neighbour 4-week probability stays below 0.06, consistent with §4's
   verdict that DRC transmission is contracting.

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-09-29.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (8067 / 3901) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles; non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-09-29.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived from the Numbers ladder; non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-09-29.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior |
| `forecasts/all/underreporting/2026-09-29.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-09-29.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; all fractions in [0,1]; 3 dp |

Shared-frame columns are byte-identical across CSVs: `forecast_date` 2026-09-29; `anchor_date`
2026-09-26; `days_from_anchor` 8/15/22/29; `horizon_date` 2026-10-04 / 10-11 / 10-18 / 10-25;
`current_week_ending` 2026-09-27 with `horizon_week_ending` equal to `horizon_date` at the same +k.
Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its metadata
JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16
(640 cases / 367 deaths) and has now fallen for **two consecutive weeks** — 572 → **475** → **~380**
cases and 284 → **222** → **~198** deaths — with the Mon–Sat, truncation-free comparison showing two
near-identical ~19.5% falls, which retires last run's "this is oscillation" argument and puts the Rt
proxy at **0.72–0.85**; the four-week central path is a sustained but decelerating decline of ~−9%/week
to ~260 cases and ~124 deaths in the week to 2026-10-25, adding **~1228 cases and ~601 deaths** to reach
**~9295 / ~4502**, with `continued_trend` the largest bin from +2 onward, `peak_decline` the largest at
+1 (0.32 cases / 0.42 deaths) and `reacceleration` cut to 0.07 / 0.05 at +4; the reported cumulative CFR
is flat at 48.36% and the marginal CFR path is held near 0.49, so DRC reporting rates are nudged up only
slightly to **0.465** (cases) and **0.625** (deaths) — a true epidemic ~2.15× the reported one with a
true CFR near **36.0%**, stable across six runs — with the current week ~66% unreported for cases and
~59% for deaths (only Sunday missing, half last week's truncation), and the four-week chance that at
least one of the nine land-border neighbours records a newly confirmed case put at **~34%**, dominated by
Uganda (0.166) on the Ituri/Nord-Kivu corridor.
