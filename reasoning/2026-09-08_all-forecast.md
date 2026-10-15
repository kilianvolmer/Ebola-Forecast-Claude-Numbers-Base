# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-09-08

One shared frame, five reconciled deliverables. Every figure is derived by hand from the in-repo
files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits) are explicitly flagged as
**structural priors**.

**Headline change vs the 2026-09-01 prior: the two-week decline has stopped and the reported case
curve has rebounded.** Weekly confirmed cases: 640 (w/e 08-16, the peak) → 563 (08-23) → 516 (08-30)
→ **~574 (09-06, 6 of 7 days observed + Sunday completion)** — a **+11.2%** week-on-week rise. On
rolling 7-day windows aligned to the anchor the same reversal appears: 93.0/day (08-09→08-15) →
81.29 (08-16→08-22) → 75.29 (08-23→08-29) → **80.43/day (08-30→09-05)**, ratio **1.068**. The last
four days (09-02→09-05) ran (6604 − 6250)/4 = **88.5/day**, equal to the highest 4-day rate of the
whole outbreak (08-17→08-20 was also 88.5/day) and only 3% below the peak week's 91.43/day. There is
**no batch artefact**: the six cohort-week case increments are 86, 64, 92, 94, 86, 82 with
max/mean = 94/84.0 = **1.12** (contrast 07-22, where max/mean ≈ 5). Deaths did **not** rebound:
367 (08-16 peak) → 302 → 270 → **~263 (09-06 est)**, week-on-week ratios 0.823, 0.894, **0.974** —
flattening, not turning up. The adopted median is therefore a **high plateau with a mild downward
tilt** (daily case rate 82.0 → 74.1 over four weeks, net −9.4%), replacing last run's moderate
decline; `continued_trend` is re-based to mean *that* gentle glide, `plateau` becomes the largest
single bin at +1 (0.36), and `reacceleration` is lifted from 0.14 to **0.20** at +1.

**Prior-run calibration check.** The 2026-09-01 forecast's +1 (w/e 2026-09-06, 9-day window
08-29→09-06, anchor 08-28 = 5945/2862) medians were **660** new cases → cumulative 6605, 50%
[6520, 6705], 90% [6400, 6935]; and **345** new deaths → cumulative 3207, 50% [3157, 3262], 90%
[3092, 3372] (`forecasts/all/numbers/2026-09-01.csv`). Realised: cases(09-05) = **6604** after 8 of
the 9 days — the median was already met with a day to spare; completing the Sunday at the 0.85
day-of-week factor (§3.1) gives cases(09-06) ≈ **6674** → increment 729 vs median 660, i.e. the
forecast was **9.5% too low**, landing between the median (6605) and `hi50` (6705). Deaths(09-05) =
**3175**; Sunday-completed ≈ **3212** → increment 350 vs median 345, **1.4% too high** and within
0.2% of the median — the best-calibrated point this series has produced. **Three of the previous
four runs over-forecast; this one under-forecast on cases and nailed deaths.** The operational
lesson written into this run: the case series has more upside momentum than a decline
extrapolation allows, so the case median is flattened toward the observed level while the death
median keeps following the lagged-CFR route that just worked.

**The prior run's data repairs were validated.** Every value that the 2026-09-01 run had to
reconstruct by forced monotone bracketing has since been published, and each landed within 1–5 of
the estimate: cases(08-23) estimated 5583 → published **5584**; deaths(08-30) estimated 2946 →
published **2950**; deaths(08-16) interpolated 2373 → published **2378**; deaths(08-23) 2680 and
deaths(08-27) 2824 and deaths(08-29) 2911 all confirmed exactly. That is both a methodological
validation and — see §7 — the strongest direct measurement of the backfill process this repo has
produced.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-09-05** (107 dated rows). **The tail is clean this week**: all four core columns are present and monotone for 14 consecutive days (08-23 → 09-05) — no column-mislabelling repairs were required for the first time in five runs |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-09-05** with `latest_value` cases **6604**, deaths **3175**, recovered **1548**, in-isolation **851** — so the anchor is fully corroborated. `insp_fallback` for 2026-09-05 (SitRep n°114) lists `grid_indicators_found` = the four core columns and `missing_columns` = suspected cases / suspected deaths / under-investigation. `national_cumulative_suspected_cases` and `..._under_investigation` still stale at **2026-08-04** (270; 13393); `national_cumulative_suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative 20; last non-zero day 2026-06-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, inbound 2105 / outbound 1714, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 42 days ago"** (was 35 last run), `case_series_end` 2026-07-28, `case_series_rows` 66, `latest_total_persons_tested` 3525 → the Uganda feed has now not refreshed for **six weeks** |
| `data/processed/outdated_INSP_reports.csv` | 3 logged SitRep supersessions (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), newest moved 2026-07-28, unchanged — retrospective restatement is a documented feature of this series |
| `reasoning/2026-09-01_all-forecast.md` | Prior companion, used as a prior and a calibration check, not copied |
| `forecasts/all/numbers/2026-09-01.csv` | Prior +1 quantiles, scored against the realised 09-05 observation (headline above) |
| `forecasts/all/underreporting/2026-09-01.csv`, `forecasts/all/spread/2026-09-01.csv`, `forecasts/all/future_underreporting/2026-09-01.csv`, `forecasts/all/turning_points/2026-09-01.csv` | Prior nowcast levels, per-neighbour +4 importation probabilities, backfill splits and regime weights — the base this run rescales |

**Basis for all case/death forecasts: reported CONFIRMED counts** (DRC
`national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda `cumulative_confirmed_cases` /
`cumulative_deaths`). Suspected counts, isolation occupancy and the investigation backlog are used
only as ascertainment/capacity signals and are never added to the forecast target.

**Authority ordering and disagreements resolved.** INSP SitReps (national MoH/public-health
institute) are the primary source; the GitHub mirror `INRB-UMIE/BDBV2026-Data` is derived from the
same SitReps. This week the two **agree exactly on the anchor date** (mirror `latest_date` 2026-09-05
with cases 6604 / deaths 3175 / recovered 1548 / isolation 851 = the CSV's 09-05 row), so no
reconciliation was needed. The metadata's `github_parser_conflicts` block records that where the
mirror and the local PDF parser disagreed (2026-05-20, 05-24, 05-27, 05-28, 05-29, 06-05…07-07 etc.)
the resolution was uniformly `github_retained`, and `insp_parser_preferred_overrides` records the two
dates (2026-08-08, 2026-08-25) where the parser was preferred; both conventions are inherited
unchanged. There are no WHO or aggregator series in the repo, so no further authority conflict
arises. Uganda's only source is the MoH dashboard.

### 1.1 Interpolations still required

Only one, and it is far from the forecast window: **2026-06-28 has no row.** Adjacent rows 06-27
(1274 cases / 360 deaths) and 06-29 (1333 / 399) → cases (1274+1333)/2 = **1303.5**, deaths
(360+399)/2 = **379.5**. Nothing in the last ten weeks of the series requires interpolation now that
08-16, 08-23, 08-27, 08-29 and 08-30 have been published in full. The single *estimate* in the
forecast window is the unpublished week-ending Sunday **2026-09-06**, completed from the observed
six days by the day-of-week factors derived in §3.1 — and that is a completion, not a repair.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-09-08** (run context). Date arithmetic: 2024-01-01 was a Monday; 2024 is a
  leap year (366 d) → 2025-01-01 = Wednesday; 2025 has 365 d → **2026-01-01 = Thursday**. 2026 is not
  a leap year; cumulative day counts through July = 212, through August = 243, through September = 273.
  doy(2026-09-08) = 251; (251−1) mod 7 = 250 mod 7 = 5 → Thu+5 = **Tuesday** ✔.
- **Week-ending day = Sunday — verified again.** doy(2026-09-06) = 249; 248 mod 7 = 3 → Thu+3 =
  **Sunday** ✔. doy(2026-09-05) = 248; 247 mod 7 = 2 → **Saturday** ✔. Every Sunday of the INSP
  series from 05-17 onward now carries a usable case *and* death value except 06-28 (no row) and the
  not-yet-published 09-06.
- **Affected countries = DRC, Uganda.** Uganda's chain is contained but not formally closed in any
  repo file, so it stays in the affected set ("a contained-but-not-closed chain still counts").
  Evidence: last new case **2026-06-21**; 37 consecutive `new_confirmed_cases = 0` days to the feed
  end 2026-07-28; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recovered +
  2 deaths = 20 = all cases resolved; 821/831 contacts completed 21-day follow-up. The nominal 42-day
  clock from 2026-06-21 expired 2026-08-02 and **76 days** have now elapsed (to the anchor; 79 to the
  forecast date), but no repo file records a declaration, so Uganda is retained with a
  further-reduced hazard (§3.2). No medevac-only country appears in the data, so none is excluded on
  that ground.
- `anchor_date` = **2026-09-05** — the latest date carrying reliable cumulative confirmed cases *and*
  deaths, and independently corroborated by the GitHub mirror's `latest_date` (single shared value
  across all five CSVs).
  - DRC anchor: **6604 confirmed cases, 3175 confirmed deaths** (INSP SitRep n°114 + mirror,
    2026-09-05).
  - Uganda anchor: **20 confirmed cases, 2 deaths**, carried forward from the 2026-07-28 feed end.
    The 39 days of carry-forward uncertainty is priced into Uganda's `unreported_this_week` (§7 — the
    largest values in that CSV) and its `hi90` bands (§3.2), not hidden.
- Horizons = the next four **Sunday** week-endings on/after 2026-09-08. 2026-09-06 falls *before* the
  forecast date and is therefore not a horizon; it is the late-reporting cohort week instead.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +0 | 2026-09-05 (= anchor) | 0 | — | — |
| +1 | 2026-09-13 | 8 | 09-06 → 09-13 | **8 days** |
| +2 | 2026-09-20 | 15 | 09-14 → 09-20 | 7 days |
| +3 | 2026-09-27 | 22 | 09-21 → 09-27 | 7 days |
| +4 | 2026-10-04 | 29 | 09-28 → 10-04 | 7 days |

  Day-of-week checks: doy(09-13) = 256, 255 mod 7 = 3 → Sunday ✔; doy(09-20) = 263, 262 mod 7 = 3 ✔;
  doy(09-27) = 270, 269 mod 7 = 3 ✔; doy(10-04) = 277, 276 mod 7 = 3 ✔. days_from_anchor =
  256−248 = 8, 263−248 = 15, 270−248 = 22, 277−248 = 29 ✔.
  Because the anchor (Saturday 09-05) is not a week-ending, the **+1 interval is 8 days**: the
  unpublished Sunday 09-06 plus the full calendar week 09-07 → 09-13. Unlike last run, **none of the
  +1 window is yet observed**, which is priced into a relatively wider +1 band (§3.1).
- `current_week_ending` (late-reporting cohort) = **2026-09-06** — the most recent reporting week
  (Mon 2026-08-31 → Sun 2026-09-06). **6 of 7 days are observed for both metrics** (08-31…09-05);
  the week-*ending* Sunday is unpublished for cases and deaths alike. The truncation is therefore
  **symmetric across metrics this week**, in contrast to last run. See §7.
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries: **Republic of the
  Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya**,
  plus the `ANY_NEIGHBOUR` aggregate.
- **No BDBV vaccine or therapeutic efficacy is assumed in-window** (nothing in the repo indicates
  any), so no pharmaceutical-driven decline is built into any median. The gentle decline described
  below is attributed to response scale-up, measurably rising case-management throughput (§3.1d),
  and the natural exhaustion of the initial transmission chains — all evidenced in the repo.

---

## 3. Deliverable 1 — Numbers

### 3.1 DRC: weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns. Only 06-28 is interpolated (§1.1);
09-06 is completed from six observed days.

**Deriving the Sunday day-of-week factor (cases).** For each Sunday with a clean own-increment,
divide it by the mean daily rate of the week it closes: 07-05 63/45.79 = 1.376; 07-12 37/48.43 =
0.764; 07-19 79/65.71 = 1.202; 07-26 62/78.3 = 0.792 (batch-adjusted week); 08-02 54/77.14 = 0.700;
08-09 87/82.71 = 1.052; 08-16 76/91.43 = 0.831; **08-23 70/80.43 = 0.870**; **08-30 59/73.71 =
0.800**. Full-series mean = 8.387/9 = 0.932; the five most recent (08-02 onward) = 4.253/5 = 0.851;
the last three = 2.501/3 = 0.834. **Adopted 0.85** — the recent, mutually consistent readings, which
are the relevant ones for completing 09-06.
Same computation on **deaths**: 07-05 15/20.21 = 0.742; 07-12 17/28.29 = 0.601; 07-19 37/35.43 =
1.044; 07-26 32/39.0 = 0.821 (adj); 08-02 50/38.57 = 1.296; 08-09 51/43.43 = 1.174; 08-16 53/52.43 =
1.011; 08-23 38/43.14 = 0.881; 08-30 39/38.57 = 1.011. Full mean 8.581/9 = 0.953; recent five
5.373/5 = 1.075; last three 0.968. **Adopted 1.00 for deaths** — there is no Sunday deficit in the
death channel (death registration is far less lab-dependent than confirmation).

**Completing the cohort week 2026-09-06.**
- Cases: observed six days 08-31…09-05 sum to 6604 − 6100 = **504** (86, 64, 92, 94, 86, 82).
  With Sunday at 0.85 of the week mean m: 7m = 504 + 0.85m → 6.15m = 504 → m = **81.95/day**, Sunday
  = 0.85 × 81.95 = 69.7 → **+70** → **w/e 09-06 ≈ 574 cases** and cases(09-06) ≈ **6674**.
- Deaths: observed six days sum to 3175 − 2950 = **225** (57, 32, 33, 23, 39, 41). With Sunday at
  1.00: 7m = 225 + m → 6m = 225 → m = **37.5/day**, Sunday +37.5 → **w/e 09-06 ≈ 263 deaths** and
  deaths(09-06) ≈ **3212**.

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | new deaths / new cases |
|---|---|---|---|---|---|
| 2026-05-17 | 13 | 13 | 4 | 4 | — |
| 2026-05-24 | 105 | 92 | 10 | 6 | 0.065 |
| 2026-05-31 | 321 | 216 | 48 | 38 | 0.176 |
| 2026-06-07 | 550 | 229 | 101 | 53 | 0.231 |
| 2026-06-14 | 808 | 258 | 192 | 91 | 0.353 |
| 2026-06-21 | 1048 | 240 | 267 | 75 | 0.313 |
| 2026-06-28 | 1303.5\* | 255.5 | 379.5\* | 112.5 | 0.440 |
| 2026-07-05 | 1624 | 320.5 | 521 | 141.5 | 0.441 |
| 2026-07-12 | 1963 | 339 | 719 | 198 | 0.584 |
| 2026-07-19 | 2423 | 460 | 967 | 248 | 0.539 |
| 2026-07-26 | 3262 | 839 raw / **548** batch-adj | 1437 | 470 raw / **273** adj | 0.498 adj |
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-08-23 | 5584 | **563** | 2680 | **302** | 0.536 |
| 2026-08-30 | 6100 | **516** | 2950 | **270** | 0.523 |
| 2026-09-06 | 6674\*\* | **574\*\*** | 3212\*\* | **263\*\*** | 0.458 |

\* interpolated (no 06-28 row).  \*\* Sunday-completed from six observed days (above).

**Daily arithmetic for the cohort week (the new evidence).**
- Case increments 08-31…09-05: **86, 64, 92, 94, 86, 82**; mean 84.0/day; max/mean = 94/84.0 =
  **1.12** → **not a batch release**, and not a batch-suppressed week either.
- Death increments 08-31…09-05: **57, 32, 33, 23, 39, 41**; mean 37.5/day; max/mean = 57/37.5 = 1.52
  — lumpier, but the 57 on 08-31 is the Monday rebound from the low Sunday (+39 on 08-30), a
  recurring pattern, not a batch.

**Growth — the central finding.**
- Weekly daily case rate: 78.3 (07-26 adj) → 77.14 (08-02) → 82.71 (08-09) → **91.43 (08-16)** →
  80.43 (08-23) → 73.71 (08-30) → **81.95 (09-06 est)**. Week-on-week ratios 0.985, 1.072, 1.105,
  0.880, 0.917, **1.112** — the first ratio above 1 since the peak.
- Rolling 7-day windows aligned to the anchor (increments on days d1…d2 = cum(d2) − cum(d1−1)):
  08-09…08-15 = 4945 − 4294 = 651 → 93.00/day; 08-16…08-22 = 5514 − 4945 = 569 → 81.29/day;
  08-23…08-29 = 6041 − 5514 = 527 → 75.29/day; **08-30…09-05 = 6604 − 6041 = 563 → 80.43/day**.
  Ratios 0.874, 0.926, **1.068**. Both views agree.
- **Interpolation-free two-week comparison.** Cases: 08-23→09-05 = (6604 − 5514)/14 = **77.86/day**
  against 08-09→08-22 = (5514 − 4294)/14 = **87.14/day**. Ratio 0.8935 over two weeks → per week
  √0.8935 = 0.9453 → **−5.5%/week**. But this window straddles the turn and understates the present
  level: the most recent week (80.43/day) is 3.3% *above* the 14-day mean, and the last four days
  (09-02→09-05: (6604 − 6250)/4 = **88.5/day**) are 13.7% above it.
- **Log-linear regression on the weekly case level.** Four points 640, 563, 516, 574 (x = 0…3):
  ln y = 6.4615, 6.3333, 6.2461, 6.3526; ȳ = 6.34838, x̄ = 1.5; Σ(x−x̄)(y−ȳ) = −0.16968 + 0.00754
  − 0.05114 + 0.00633 = −0.20695; Σ(x−x̄)² = 5.0 → slope **−0.0414/week = −4.1%/week** (halving time
  ln2/0.0414 = 16.7 weeks). On the **last three** points 563, 516, 574: ȳ = 6.31067; Σ(x−x̄)(y−ȳ) =
  −0.02263 + 0 + 0.04193 = 0.0193; Σ(x−x̄)² = 2 → slope **+0.0097/week = +0.97%/week**, i.e.
  **flat**.
- **Rt proxy** with a ~2-week EVD generation interval, R ≈ exp(2 × weekly log-growth): cases from the
  flat 3-week slope = exp(2 × 0.00965) = **1.02**; from the 4-week slope = exp(2 × −0.0414) = 0.92;
  from the single most recent rolling ratio 1.068 = **1.14**. Adopted read: **Rt ≈ 1.0, i.e. a high
  plateau** (was 0.885 last run, 1.06–1.12 two runs ago).
- **Deaths did not rebound.** Weekly death level 367 → 302 → 270 → 263; ratios 0.823, 0.894,
  **0.974**. Rolling 7-day: 08-16…08-22 = 2642 − 2325 = 317 → 45.29/day; 08-23…08-29 = 2911 − 2642 =
  269 → 38.43/day; 08-30…09-05 = 3175 − 2911 = 264 → **37.71/day**; ratios 0.848, **0.981**. Deaths
  have **flattened at ~37.5–38.4/day for three straight weeks**. Three-point log-linear slope on
  302, 270, 263 = −0.0691/week (**−6.7%/week**, Rt proxy 0.871), but that is dominated by the drop
  off the 08-16 peak; the most recent week-on-week is only −2.6%. Adopted death regime: **near-flat,
  ~−2 to −3.5%/week**.
- Adopted current daily case rate: blend of 81.95 (implied w/e 09-06 week mean), 80.43 (rolling
  7-day), 84.0 (6-day observed), 88.5 (4-day), 77.86 (14-day) → **82.0/day**. Adopted current daily
  death rate: 37.5 (w/e 09-06 est), corroborated by the rolling 7-day 37.71 → **37.5/day**.

**Interpretation, and the counterweights that shape the bands.**
(a) **Confirmation-ceiling pressure has partly relieved — part of the rebound is ascertainment.**
    `national_suspected_cases_in_isolation` 7-day means: 777.6 (08-16…08-22, from 751, 782, 730, 837,
    737, 798, 808) → 794.4 (08-23…08-29, from 846, 792, 770, 843, 795, 896, 619) → **812.7
    (08-30…09-05, from 814, 830, 869, 770, 738, 817, 851)**. The pool is still growing, but suspects
    held **per unit of weekly confirmed incidence** went 777.6/563 = 1.381 → 794.4/516 = **1.539** →
    812.7/574 = **1.416** — a **−8% fall from last week's record**. Confirmations rose faster than
    the suspect pool: the lab pipeline is converting a backlog. This is the single strongest argument
    that the reported rebound overstates any rebound in *true* incidence, and it is why the case
    median is set *below* a naive extrapolation of the +11% week and why DRC's case reporting rate is
    revised **up** in §6.
(b) The investigation queue's last reading (14673 on 08-05) is now **31 days stale**; 14673/6604 =
    **2.22:1** against cumulative confirmations — the improvement over last run's 2.47 is an artifact
    of a frozen numerator. A large releasable pool remains, with the 07-22 batch as a demonstrated
    release mechanism → upside batch risk that cannot be ruled out or sized.
(c) **Publication pipeline markedly more stable.** Fourteen consecutive days (08-23 → 09-05) carry
    all four core indicators, monotone, with the mirror corroborating 09-05. No repairs were needed.
    Indicator *coverage* is unchanged (suspected cases/deaths and the investigation queue are still
    absent from every grid since 08-04/08-05), but the channel is no longer unstable.
(d) **Case-management throughput is accelerating.** Cumulative recovered: 1061 (08-16) → 1215 (08-23)
    → 1383 (08-30) → 1548 (09-05). Weekly rates 154/7 = **22.0/day** → 168/7 = **24.0/day** →
    165/6 = **27.5/day** — **+25% over two weeks**. This is a real, in-repo improvement and is the
    main evidentiary basis for the gently declining marginal CFR adopted below.
(e) **Active-case proxy (cases − deaths − recovered) is still rising, and faster.** 1582 (08-16),
    1689 (08-23), 1767 (08-30), **1881 (09-05)**. Weekly growth +6.8%, +4.6%, **+7.6%** (114 over
    6 days). Consistent with a plateau in incidence; inconsistent with an established decline.

**Read adopted:** the reported epidemic **peaked in the week to 2026-08-16, declined for two weeks,
and has now returned to a high plateau (~82 confirmed cases/day)**. Part of the rebound is genuine
plateau in transmission (active pool +7.6%/week) and part is backlog conversion (counterweight (a)).
Deaths are flat-to-gently-falling (~37.5/day) with case management measurably improving. No
pharmaceutical effect is invoked. The median therefore declines **very gently** — much more gently
than last run — and the reacceleration mass in §4 is raised.

**Central path (cases), built on daily rates then multiplied by interval length.** Current rate
**82.0/day**; weekly multipliers **0.99, 0.98, 0.97, 0.96** (a −1 to −4%/week glide, averaging
−2.5%/week — the compromise between the flat 3-week slope of +0.97%/week and the −4.1%/week 4-week
slope, tilted downward by the death series' −2.6%/week and by (d)):
- week-1 rate 82.0 × 0.99 = **81.18**; week-2 81.18 × 0.98 = **79.56**; week-3 79.56 × 0.97 =
  **77.17**; week-4 77.17 × 0.96 = **74.08**.
- **+1 (8 days, 09-06 → 09-13).** The unpublished Sunday 09-06 at 0.85 × 81.95 = **70**, plus the
  full calendar week 09-07 → 09-13 at 7 × 81.18 = 568.3. Total 70 + 568 = 638.3 → **638**.
- +2 (7 days at 79.56): 556.9 → **555**
- +3 (7 days at 77.17): 540.2 → **540**
- +4 (7 days at 74.08): 518.6 → **520**
Implied calendar-week levels: 574 (w/e 09-06 est) → 568 → 555 → 540 → 520; ratios 0.990, 0.977,
0.973, 0.963. Net change at +4 vs now: 520/574 = **−9.4%**.
Cumulative cases = anchor + running sum: 6604 + 638 = **7242**; +555 = **7797**; +540 = **8337**;
+520 = **8857**. Sum of the four `new` medians = 638+555+540+520 = **2253** = the +4 cumulative
increment ✔.

*Mixture cross-check against §4 (the explicit numbers↔turning-points link).* Using §4's operational
bins on the weekly level and §4's weights, with bin midpoints: at **+1** the bins are peak_decline
< 522 (mid 475), continued_trend 522–568 (mid 545), plateau 568–603 (mid 585), reacceleration > 603
(mid 640), with weights 0.11 / 0.33 / 0.36 / 0.20. Mixture mean = 0.11×475 + 0.33×545 + 0.36×585 +
0.20×640 = 52.25 + 179.85 + 210.60 + 128.00 = **570.7**, against the adopted +1 weekly level of
**568** — 0.5% above, the small gap being the right skew carried in the bands ✔. At **+4** the bins
are peak_decline < 431 (mid 375), continued_trend 431–551 (mid 491), plateau 551–626 (mid 588),
reacceleration > 626 (mid 700), weights 0.26 / 0.33 / 0.27 / 0.14 → mean = 97.50 + 162.03 + 158.76 +
98.00 = **516.3** and median = 431 + (0.50 − 0.26)/0.33 × 120 = 431 + 87.3 = **518.3**; the adopted
520 sits just above both ✔.

**Central path (deaths).** Deaths lag cases by ~1 week. Observed same-interval marginal reported CFR:
0.498 (w/e 07-26 adj), 0.500 (08-02), 0.525 (08-09), **0.573 (08-16)**, 0.536 (08-23), 0.523 (08-30),
**0.458 (09-06 est)** — a monotone fall of −20% over three weeks. Robust two-week combination
(270 + 263)/(516 + 574) = 533/1090 = **0.489**. Lagged cross-checks (deaths week k / cases week k−1):
302/640 = 0.472, 270/563 = 0.480, 263/516 = 0.510 (mean 0.487); deaths(09-05)/cases(08-29) =
3175/6041 = **0.526** on cumulatives, deaths(08-30)/cases(08-23) = 2950/5584 = 0.528.
Rather than force either route, the death path is built on the **observed daily death rate**, which
has been the single most stable quantity in the series (37.5, 38.43, 37.71/day over three weeks), and
then checked against the CFR:
- Current 37.5/day; weekly multipliers **0.995, 0.985, 0.975, 0.965** (gentler than cases at first,
  because deaths lag the case rebound by ~1 week, then converging):
  week-1 37.31; week-2 36.75; week-3 35.83; week-4 34.58/day.
- **+1 (8 days):** 8 × 37.31 = 298.5 → **300**. Cross-checks: same-interval CFR route 638 × 0.470 =
  300 ✔; pure lagged route 0.49 × (cases 08-29→09-05 = 6604 − 5945 = 659) = 323 — the adopted 300 is
  deliberately below the lagged route because counterweight (a) says part of the case rebound is
  backlog conversion of already-resolved or milder cases, which does not propagate into deaths.
- **+2 (7 days):** 7 × 36.75 = 257.3 → **258**
- **+3 (7 days):** 7 × 35.83 = 250.8 → **250**
- **+4 (7 days):** 7 × 34.58 = 242.1 → **242**
Cumulative deaths: 3175 + 300 = **3475**; +258 = **3733**; +250 = **3983**; +242 = **4225**. Sum of
the four `new` medians = **1050** = the +4 increment ✔. Weekly death levels: 263 (now) → 262.5 (w/e
09-13) → 258 → 250 → 242; net at +4 = 242/263 = **−8.0%**.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 3175/6604 = **48.08%**. History: 44.90% (08-02),
  45.90% (08-09), 47.36% (08-16), 47.99% (08-23), 48.36% (08-30), **48.08% (09-05)** — steps +1.00,
  +1.46, +0.63, +0.37, **−0.28 pp**. The cumulative CFR has **turned down for the first time**.
- Outcome-based (resolved only): 3175/(3175 + 1548) = **67.22%**, down from 68.08% (08-30) and 68.32%
  (08-28) — continuing case-management improvement, consistent with (d).
- Forecast marginal CFR on the increments: 300/638 = **0.470**; 258/555 = **0.465**; 250/540 =
  **0.463**; 242/520 = **0.465** — all inside the observed same-interval range **0.458–0.573** ✔,
  bracketing the most recent observation (0.458) and sitting below the robust two-week estimate
  (0.489), i.e. a gently declining path that extrapolates the observed fall while flattening it.
- Forecast cumulative CFR path: 3475/7242 = 47.98% → 3733/7797 = 47.88% → 3983/8337 = 47.78% →
  4225/8857 = **47.70%**; steps −0.10, −0.10, −0.10, −0.08 pp from 48.08% — a gently *falling*
  cumulative CFR, which is exactly what the observed inflection (−0.28 pp this week) plus rising
  recoveries imply ✔.
- **Band corners stay in band.** Marginal CFR on the cumulative increments: +1 lo90 212/455 = 0.466,
  lo50 260/560 = 0.464, hi50 345/725 = 0.476, hi90 410/855 = 0.479; +2 lo90 378/800 = 0.473, lo50
  475/1015 = 0.468, hi50 645/1385 = 0.466, hi90 770/1650 = 0.467; +3 lo90 512/1085 = 0.472, lo50
  672/1435 = 0.468, hi50 950/2055 = 0.462, hi90 1160/2510 = 0.462; +4 lo90 630/1330 = 0.474, lo50
  855/1815 = 0.471, hi50 1265/2725 = 0.464, hi90 1560/3380 = 0.462 — **all inside 0.458–0.573** ✔.
  Cumulative CFR at the +4 corners: lo90 3805/7934 = 47.96%, lo50 4030/8419 = 47.87%, hi50
  4440/9329 = 47.59%, hi90 4735/9984 = 47.43% ✔.

**Intervals.** Banded on the cumulative **increment**, so cumulative ≥ anchor at every quantile by
construction. Case increment medians 638 / 1193 / 1733 / 2253; death increment medians
300 / 558 / 808 / 1050.
- Case increments: +1 50% [560, 725] (−12.2%/+13.6%), 90% [455, 855] (−28.7%/+34.0%);
  +2 50% [1015, 1385], 90% [800, 1650]; +3 50% [1435, 2055], 90% [1085, 2510];
  +4 50% [1815, 2725] (−19.4%/+20.9%), 90% [1330, 3380] (−41.0%/+50.0%).
- The +1 band is *relatively wider on the upside* than last run's, and no part of it is banked:
  **none of the 09-06 → 09-13 window is observed** (last run had 2 of 9 days already in hand). The
  hi90 of 855 corresponds to 106.9/day (+30% on the adopted 82.0) — the level implied if the last
  four days' 88.5/day continues *and* a partial backlog release lands; the lo90 of 455 is 56.9/day
  (−31%), the level implied if the rebound was pure backlog conversion that now unwinds.
- Weekly-`new` bands are relatively wider than the cumulative-increment bands at later horizons,
  since a single interval's count is noisier than a multi-interval aggregate: +4 new 520
  [390, 665] / [250, 850]. The +4 new `hi90` is 63% above the median and no median is collapsed
  toward zero.
- Sanity in daily terms: +4 lo90 1330 over 29 days = 45.9/day (a 44% fall over the month → an
  established steep decline) and hi90 3380 = 116.6/day (+42% → sustained reacceleration plus a
  batch), against 82.0/day now.
- Increments are non-decreasing across horizons at every quantile: cases lo90 455/800/1085/1330;
  lo50 560/1015/1435/1815; med 638/1193/1733/2253; hi50 725/1385/2055/2725; hi90
  855/1650/2510/3380 ✔ (deaths: 212/378/512/630; 260/475/672/855; 300/558/808/1050;
  345/645/950/1265; 410/770/1160/1560 ✔).

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29 and 06-02/04/05), one further case 2026-06-21, then
**37 consecutive zero days** to the feed end 2026-07-28. Snapshot: imported 15, local 5 (onward
transmission did occur), 0 active contacts, 821/831 contacts completed 21-day follow-up (98.8%),
594/604 alerts verified (98.3%), 0 admissions, 18 recovered + 2 deaths = 20. Uganda CFR = 2/20 =
**10%**; tests per confirmed case = **3525/20 = 176**.

Zero-week count: weeks ending 06-28, 07-05, 07-12, 07-19, 07-26 are *observed* zeros; 08-02, 08-09,
08-16, 08-23, 08-30, 09-06 are carried-forward zeros — **11 consecutive zero weeks**, **76 days**
since the last case (to the anchor; 79 to the forecast date).

**The hazard is set from Uganda's own realised record.** Nine distinct case-arrival days occurred in
DRC's outbreak weeks 1–6, then **zero in the following eleven weeks**. Empirically 0 events in
11 weeks gives a Jeffreys-style weekly point estimate ≈ 0.5/11 = **0.045**. Adopted weekly hazard
**0.068** — barely below last run's 0.070, because two effects nearly cancel: (i) one more zero week
accrued, shifting the empirical base from 0.5/10 = 0.050 to 0.5/11 = 0.045 (−9%), against (ii) DRC's
weekly incidence **rose** from 517 to ~574 (+11.1%) and its regime flipped from declining to flat,
so the force of infection across the border is no longer falling. The uplift above 0.045 prices the
42-day Uganda blind spot and the still-very-high DRC absolute level.
Per-interval hazards: +1 = 0.068 × 8/7 = **0.0777**; +2/+3/+4 = **0.068** each. Cumulative
H = 0.0777, 0.1457, 0.2137, 0.2817 → P(no new case) = exp(−H) = 0.9252, 0.8644, 0.8076, 0.7545 →
**P(≥1 new case by +k) = 0.075, 0.136, 0.192, 0.246** (last run: 0.086, 0.148, 0.206, 0.259).

Detected introductions cluster (index + household); cluster-size distribution {1: 0.50, 2: 0.25,
3: 0.15, ≥4: 0.10}, mean 1.85 — anchored on Uganda's realised 15 imported + 5 local across ~9 arrival
days.

Quantiles of cumulative new cases (smallest x with P(≤x) ≥ q):
- +1: P(≤0) = 0.925 → 25th/50th/75th = 0; P(≤1) = 0.925 + 0.075×0.50 = 0.963 → 95th = 1.
- +2: P(≤0) = 0.864 → 75th = 0; P(≤1) = 0.932; P(≤2) = 0.966 → 95th = 2.
- +3: P(≤0) = 0.808 → 75th = 0; P(≤1) = 0.904; P(≤2) = 0.952 → 95th = 2.
- +4: P(≤0) = 0.7545 ≥ 0.75 → 75th = 0 (a marginal call — last run's 0.7408 gave 75th = 1);
  P(≤1) = 0.877; P(≤2) = 0.939; P(≤3) = 0.976 → 95th = 3.
Adopted cum cases hi50 = **20** at every horizon (following the strict quantile) and hi90 = **22, 22,
23, 23**; weekly-`new` hi90 held at **2** at every horizon (deliberately **not** collapsed to zero).
The +1 hi90 of 22 and +3 hi90 of 23 each exceed the strict quantile by one case because the
dashboard has now not refreshed for **42 days**: an event in August would appear nowhere in the repo
and would surface as a small cluster in a single refresh. Holding the hi90 ladder while trimming the
hazard is the deliberate trade of a marginally lower importation risk against a worsening blind spot.

Deaths: a death can only arise from a new case (all 20 current cases resolved). P(death | new case) ≈
0.10–0.30 (Uganda's own 2/20 = 0.10, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.246 × 0.25 ≈ **0.062**. Median 0 new / 2 cumulative at every horizon;
new-death hi90 = 1 and cum-death hi90 = 3 held at every horizon including +1, justified by the
42-day feed staleness rather than by the importation hazard alone (which gives only 0.019 at +1).

Non-median quantiles for Uganda are **marginal** (per-row) rather than path-additive: e.g. cum cases
hi90 = 23 at +4 while every `new` hi90 = 2, because the events are the same rare event viewed
cumulatively versus per-interval. This is stated rather than forced into false additivity.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k
versus now (endpoint, not the extreme touched; up-then-down → plateau).

**The regime at the anchor, and why the bins are re-based again.** The current case regime is a
**high plateau with a mild downward tilt**: the weekly level went 640 (peak, w/e 08-16) → 563 → 516
→ ~574, the 3-week log-linear slope is **+0.97%/week** (essentially flat), the 4-week slope is
−4.1%/week, and the Rt proxy is **~1.02**. Because `continued_trend` means "the current regime
persists", it now denotes **the gentle −1 to −4%/week glide** that the adopted median describes. The
three change bins are deviations from that: `peak_decline` = a materially **steeper**, established
fall; `plateau` = the glide **stops** and the level goes flat or edges up; `reacceleration` = a clear
net **upward** move. This is the second consecutive re-basing (last run `continued_trend` meant a
−4 to −6%/week decline), and it is stated explicitly so the files are comparable.

Operational bins on the net change in the weekly **case** level at +k versus the ~574/week
(82.0/day) level now, scaled by horizon:

| horizon | peak_decline | continued_trend | plateau | reacceleration |
|---|---|---|---|---|
| +1 | net < −9% (< 522) | −9…−1% (522–568) | −1…+5% (568–603) | > +5% (> 603) |
| +2 | < −15% (< 488) | −15…−2% (488–563) | −2…+6% (563–608) | > +6% (> 608) |
| +3 | < −20% (< 459) | −20…−3% (459–557) | −3…+7% (557–614) | > +7% (> 614) |
| +4 | < −25% (< 431) | −25…−4% (431–551) | −4…+9% (551–626) | > +9% (> 626) |

The adopted numbers medians sit at **568 (−1.0%), 555 (−3.3%), 540 (−5.9%), 520 (−9.4%)** — at the
`continued_trend`/`plateau` boundary at +1 (which is why those two bins share the mass there) and
inside `continued_trend` at +2…+4.

**DRC cases.**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.33 | 0.20 | 0.36 | 0.11 | 0.67 |
| +2 | 0.34 | 0.18 | 0.32 | 0.16 | 0.66 |
| +3 | 0.34 | 0.16 | 0.29 | 0.21 | 0.66 |
| +4 | 0.33 | 0.14 | 0.27 | 0.26 | 0.67 |

Each row sums to 1.00 and `continued_trend + any_substantial_change = 1`.
- `plateau` becomes the **largest single bin at +1 (0.36, up from 0.33)**: the decline demonstrably
  stopped this week (+11.2% w/w; the last four days at 88.5/day match the outbreak's fastest 4-day
  rate), and the active-case pool is growing at +7.6%/week.
- `reacceleration` is lifted sharply, **0.14 → 0.20** at +1 and 0.11 → 0.14 at +4. The direct
  evidence: an above-1 weekly ratio (1.068 rolling / 1.112 calendar), a 31-day-stale investigation
  queue at 2.22× cumulative confirmations with the 07-22 batch as a demonstrated release mechanism,
  and a suspect pool still growing in absolute terms (812.7 7-day mean, a series high).
- `peak_decline` is cut, **0.15 → 0.11** at +1 and 0.31 → 0.26 at +4. A steeper established fall is
  much less credible one week after a rebound; but it still rises steeply with horizon, because a
  month is long enough for the measurable case-management gains (recoveries +25% in two weeks) and
  16 weeks of susceptible depletion in the affected zones to bite.
- `continued_trend` holds at 0.33–0.34 with its meaning flipped from "modest decline" to "very gentle
  glide", and is no longer the largest bin at +1.

**DRC deaths.** Deaths lag cases ~1 week and — crucially this week — the death series did **not**
rebound (ratios 0.823, 0.894, 0.974; three weeks flat at 37.5–38.4/day), so the death-side regime is
more settled. Every death-side `any_substantial_change` is set **strictly below** the case-side value
at the same horizon. Death bins on the net change vs the ~263/week (37.5/day) level now: +1
peak_decline < 242 / continued_trend 242–263 / plateau 263–276 / reaccel > 276; +2 < 229 / 229–260 /
260–279 / > 279; +3 < 216 / 216–258 / 258–281 / > 281; +4 < 205 / 205–255 / 255–284 / > 284. The
adopted death medians (262.5, 258, 250, 242 weekly-equivalent) sit at the top of, then inside,
`continued_trend`.

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.38 | 0.17 | 0.35 | 0.10 | 0.62 |
| +2 | 0.39 | 0.15 | 0.32 | 0.14 | 0.61 |
| +3 | 0.39 | 0.13 | 0.30 | 0.18 | 0.61 |
| +4 | 0.38 | 0.11 | 0.28 | 0.23 | 0.62 |

Death `any` (0.62, 0.61, 0.61, 0.62) < case `any` (0.67, 0.66, 0.66, 0.67) at every horizon ✔.
Two further specific reasons for the extra death-side inertia: deaths already resident in isolation
units at the anchor (active-case proxy 1881, §3.1e) are largely locked in regardless of what
incidence does over the next fortnight; and the case rebound's lagged echo into deaths is muted
because part of it is backlog conversion of milder/already-resolved cases (§3.1a).

**Uganda.** Current regime: zero reported incidence for 11 weeks with a verified-closed chain
(0 active contacts, 98.8% follow-up completion, 20/20 resolved, 76 days since the last case, 176
tests per confirmed case).
- `continued_trend` = containment holds (still zero) — dominant, weakening slightly with horizon.
- `reacceleration` = net upward move off zero (re-importation or a resurfacing chain) — the dominant
  alternative, growing with the horizon as the hazard accumulates.
- `plateau` = a case or two appears and incidence settles at a very low non-zero level.
- `peak_decline` = near-vacuous prospectively for a country already at zero → held at 0.01 (interior,
  not 0.00).

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.94 | 0.03 | 0.02 | 0.01 | 0.06 |
| +2 | 0.89 | 0.07 | 0.03 | 0.01 | 0.11 |
| +3 | 0.84 | 0.11 | 0.04 | 0.01 | 0.16 |
| +4 | 0.79 | 0.15 | 0.05 | 0.01 | 0.21 |

Case-side `any` (0.06, 0.11, 0.16, 0.21) is deliberately just **below** the numbers model's
P(≥1 new case by +k) = 0.075, 0.136, 0.192, 0.246, because a single imported-and-isolated case is a
borderline "substantial change in dynamics". One hazard parameter, two views.

Uganda deaths: `any` = **0.03, 0.05, 0.07, 0.09** (continued_trend 0.97/0.95/0.93/0.91; reaccel
0.01/0.03/0.04/0.06; plateau 0.01/0.01/0.02/0.02; peak_decline 0.01 throughout). All ≤ the case-side
value ✔, and set a little above the pure product P(≥1 case) × P(death|case) = 0.019/0.034/0.048/0.062
to allow for a death hidden by the 42-day-stale feed.

These series are point-in-time, not cumulative, so they need not be monotone. Here DRC `plateau` and
`reacceleration` both fall with horizon while `continued_trend` is flat and `peak_decline` rises
steeply — mass migrating from "flat or up" toward "falling fast" as the horizon lengthens, which the
endpoint definition permits.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` and 5 are
   `local_cases` — cross-border spread from DRC has already happened, repeatedly, and produced onward
   generations. P(onward | importation) is demonstrably not small (5/15 = 0.33 at national level).
2. *Base rate (in-repo):* across 16.3 weeks (2026-05-14 → 2026-09-05 = 114 days) in which DRC reached
   6604 confirmed cases, **exactly one** country outside DRC recorded a case (Uganda), all of those
   importations in the first ~6 weeks (last Uganda case 2026-06-21). **Zero of the nine current
   neighbours has recorded a case in ~16 weeks.** A strong and strengthening empirical brake on
   per-neighbour probabilities.
3. *Force of infection (in-repo):* DRC weekly incidence is now **~574** (w/e 09-06 est), versus 516
   the week before and the 517 assumed by the prior run (ratio 574/517 = **1.110**); §3.1 says
   **plateau** rather than decline, and §4 raises the +1 plateau-or-up mass from 0.47 to **0.56**.
   Every per-neighbour +4 importation probability is therefore scaled **×1.06** from the 2026-09-01
   run — an uplift, but smaller than the full incidence ratio of 1.110, because a further zero week
   has accrued for all nine neighbours (evidence 2) and the screening apparatus (evidence 5) is
   unchanged. (Rwanda 0.077 → 0.082, South Sudan 0.067 → 0.071, ANY 0.304 → 0.318.)
4. *Corridor geography:* inferred from (1) — the DRC epicentre must sit on a corridor with strong
   movement to Uganda. The repo has **no sub-national DRC data**, so the neighbour rank ordering by
   corridor proximity is a **structural prior**, as is relative control/preparedness (Rwanda and
   Kenya rated high-capacity; South Sudan and CAR low-capacity).
5. *Demonstrated interruption (in-repo):* 5465 travellers screened, 604 alerts of which 594 verified
   (98.3%), 831 contacts listed with 821 completing 21-day follow-up (98.8%), and 3525 persons tested
   — active border/alert control is in place regionally and appears to have worked, which is why
   every per-neighbour 4-week importation probability stays below 0.09.

**Construction.** A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the **cumulative forecast DRC incidence** in each window (from §3.1:
638, 1193, 1733, 2253 → fractions 638/2253 = **0.2832**, 1193/2253 = **0.5295**, 1733/2253 =
**0.7692**, **1.0000**). This makes the spillover CSV a mechanical function of the numbers CSV.

| neighbour | rationale (structural prior where noted) | imported +4 | local f_max |
|---|---|---|---|
| Rwanda | direct eastern-DRC border, densest formal cross-border traffic; strong response capacity partly offsets | 0.082 | 0.25 |
| South Sudan | borders NE DRC and N Uganda; weak surveillance, high informal movement | 0.071 | 0.45 |
| Burundi | South Kivu border, dense movement | 0.053 | 0.35 |
| Kenya | no DRC land border; exposure via the Uganda corridor + regional transit hub; strong detection | 0.040 | 0.25 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.035 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.025 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.025 | 0.32 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.023 | 0.30 |
| Angola | south-western DRC border, farthest | 0.018 | 0.30 |

Σ p_i at +4 = 0.082+0.071+0.053+0.040+0.035+0.025+0.025+0.023+0.018 = **0.372**.

`ANY_NEIGHBOUR` imported = 1 − ∏(1−p_i), computed exactly from the rounded per-neighbour values:
- +1: 0.977×0.980×0.985×0.989×0.990×0.993×0.993×0.993×0.995 = 0.899630 → **0.100**
- +2: 0.957×0.962×0.972×0.979×0.981×0.987×0.987×0.988×0.990 = 0.818901 → **0.181**
- +3: 0.937×0.945×0.959×0.969×0.973×0.981×0.981×0.982×0.986 = 0.746024 → **0.254**
- +4: 0.918×0.929×0.947×0.960×0.965×0.975×0.975×0.977×0.982 = 0.682372 → **0.318**
Bounds `max_i p ≤ ANY ≤ Σ_i p` hold at every horizon: +1 0.023 ≤ 0.100 ≤ 0.105;
+2 0.043 ≤ 0.181 ≤ 0.197; +3 0.063 ≤ 0.254 ≤ 0.287; +4 0.082 ≤ 0.318 ≤ 0.372 ✔.

`local_transmission` = imported × f_max × lag_k, where f_max is the structural-prior
P(onward | imported) capacity ranking above and lag_k = (0.45, 0.68, 0.86, 1.00) accounts for the
~1–2 week delay to a second generation. Worked examples: South Sudan +2 = 0.038 × 0.45 × 0.68 =
0.01163 → 0.012; Rwanda +4 = 0.082 × 0.25 × 1.00 = 0.0205 → 0.021; Angola +1 = 0.005 × 0.30 × 0.45 =
0.00068 → 0.001 (floored at 0.001 to stay interior).
`ANY_NEIGHBOUR` local by the same product formula on the rounded locals:
- +1: Σ = 0.016, ∏(1−p) = 0.984109 → **0.016** (bound 0.004 ≤ 0.016 ≤ 0.016 ✔)
- +2: Σ = 0.046, ∏(1−p) = 0.954889 → **0.045** (0.012 ≤ 0.045 ≤ 0.046 ✔)
- +3: Σ = 0.083, ∏(1−p) = 0.919882 → **0.080** (0.021 ≤ 0.080 ≤ 0.083 ✔)
- +4: Σ = 0.125, ∏(1−p) = 0.881454 → **0.119** (0.032 ≤ 0.119 ≤ 0.125 ✔)
`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no
probability is 0.000 or 1.000 (minimum 0.001, maximum 0.318).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-09-05, no horizons)

**Signal 1 — observed-vs-expected CFR, and a genuine inflection.** Reported confirmed CFR =
3175/6604 = **48.08%**, the **first decline** in the series (48.36% on 08-30 → 48.08%); on the
resolved cohort 3175/(3175 + 1548) = **67.22%** (was 68.08% on 08-30, 68.32% on 08-28); marginal
same-interval (w/e 09-06) 263/574 = **45.8%**; robust two-week marginal 533/1090 = **48.9%**. The
only in-repo counterfactual for a well-ascertained, early-treated BDBV cohort is Uganda: 2/20 =
**10%** (18/20 recovered, all cases detected via screening/contact tracing, **3525 tests for 20
confirmed = 176 tests per case**). The DRC-vs-Uganda gap (0.48 vs 0.10) cannot plausibly be all care
quality — a large part is still selective confirmation of severe/fatal presentations. **But the gap
is narrowing**: the marginal CFR has fallen 0.573 → 0.536 → 0.523 → 0.458 over three weeks (−20%)
while cases *rose* and recoveries accelerated 22.0 → 24.0 → **27.5/day** (+25%). Falling CFR with
rising recoveries **and** rising case counts is the signature of **ascertainment broadening** —
milder, survivable cases entering the confirmed denominator. This is the first signal in this series
pointing to *improving* case ascertainment.

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths not
confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and remains in `missing_columns` for every subsequent INSP fallback including 2026-09-05 —
the suspected-death channel has been invisible for **eight weeks (56 days)**. Unchanged and adverse.

**Signal 3 — testing / lab backlog: still unobservable, now 31 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**; the
mirror's `latest_date` for that column is 2026-08-04 (13393). Ratio to cumulative confirmations
14673/6604 = **2.22:1** (was 2.47:1 last run) — but the numerator is 31 days stale while the
denominator kept growing, so the apparent improvement is an artifact of the frozen numerator and
**cannot be read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: the confirmation ceiling has partly relieved.**
`national_suspected_cases_in_isolation` 7-day means: 777.6 (08-16…08-22) → 794.4 (08-23…08-29) →
**812.7 (08-30…09-05)** — the pool is still growing and 851 on 09-05 is near the series maximum of
896 (08-28). But suspects held **per unit of weekly confirmed incidence** went 1.381 → **1.539** →
**1.416**: a **−8% fall from last week's record**, because confirmations rose faster than the pool.
Last run's "confirmation ceiling" — the primary reason DRC's rates were cut three runs in a row — has
therefore **partly cleared**. This is the second signal favouring improved case ascertainment, and it
is the direct evidence that part of the reported case rebound is backlog conversion.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap. Unchanged.

**Signal 6 — publication-pipeline stability: markedly improved.** For the first time in five weeks
the tail of `DRC_numerical_data_daily.csv` is **clean and monotone across all four core columns for
14 consecutive days (08-23 → 09-05)**, and the mirror independently corroborates the anchor (cases
6604, deaths 3175, recovered 1548, isolation 851 at `latest_date` 2026-09-05). Every value the prior
run had to reconstruct has been backfilled with a published figure matching the estimate to within
1–5 (08-23 cases 5583→5584; 08-30 deaths 2946→2950; 08-16 deaths 2373→2378). Pipeline **stability**
is up; indicator **coverage** is unchanged (`insp_fallback.missing_columns` for 2026-09-05 still
lists suspected cases, suspected deaths and the investigation queue).

**Triangulation → one reporting-rate distribution per country × metric.** Signals 1, 4 and 6 all
improved this run; Signals 2, 3 and 5 are unchanged and adverse. DRC's rates are therefore revised
**up for the first time in four runs**, by a modest step, with bands held as wide as before.
- **DRC cases:** reporting_rate median **0.455** (was 0.435; +0.020), 50% 0.370–0.555, 90%
  0.270–0.685 → underreporting_rate 0.545 (0.445–0.630; 0.315–0.730), underreporting_factor
  1/0.455 = **2.20** (50% 1.80–2.70; 90% 1.46–3.70). The +0.020 step is the mirror image of the
  −0.010 cuts of the last three runs and is sized by the two case-specific improvement signals
  (marginal CFR −20% in three weeks; suspects-per-confirmation −8%).
- **DRC deaths:** better ascertained than cases (fatal cases are conspicuous, post-mortem swabbing
  exists, and Signal 2 shows they are eventually retro-confirmed): reporting_rate median **0.615**
  (was 0.605; +0.010 — deliberately a *smaller* step than cases, because Signals 1 and 4 are
  specifically about *case* ascertainment broadening while the suspected-death channel has now been
  invisible for eight weeks) (0.525–0.710; 0.405–0.825) → underreporting_rate 0.385 (0.290–0.475;
  0.175–0.595), factor **1.63** (1.41–1.90; 1.21–2.47).
  Implied true CFR = 0.4808 × (0.455/0.615) = 0.4808 × 0.73984 = **0.3557 → 35.6%**. Prior run 34.6%,
  run before 34.8% — **stable within 1 pp across three runs** ✔, confirming the revisions are
  internally consistent. ~36% for BDBV with saturated care sits sensibly between Uganda's
  well-managed 10% and the reported confirmed-cohort 48.1%/67.2%. This is the quantitative link to
  the CFR path in §3.1.
- **Uganda cases:** reporting_rate median **0.820** (was 0.830) (0.740–0.890; 0.595–0.940) →
  underreporting_rate 0.180, factor **1.22** (1.12–1.35; 1.06–1.68). Nudged *down* again despite the
  extra zero week and 176 tests per confirmed case, because the dashboard has now not refreshed for
  **42 days**: an unrecognised community chain outside the traced network would be invisible for
  longer than at any prior run. The residual undercount reflects that possibility, not missed
  contacts (0 active contacts, 98.8% completion).
- **Uganda deaths:** reporting_rate median **0.905** (was 0.910) (0.855–0.945; 0.730–0.972) →
  underreporting_rate 0.095 (0.055–0.145; 0.028–0.270), factor **1.10** (1.06–1.17; 1.03–1.37).

"Uganda ≤ DRC" is read as **Uganda's underreporting ≤ DRC's underreporting** (equivalently Uganda's
reporting_rate ≥ DRC's). This is the only reading consistent with the data: 0 active contacts, 98.8%
contact follow-up completion, 98.3% alert verification, 176 tests per confirmed case, 20/20 outcomes
resolved and 5465 travellers screened, versus DRC's ≥14673-deep investigation queue, absent
contact-tracing metrics and near-record suspect-isolation occupancy. Holds: 0.180 < 0.545 and
0.095 < 0.385 ✔.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r, hi50_u = 1 − lo50_r, etc.);
`underreporting_factor` quantiles are the inverted-and-mirrored ones (lo50_f = 1/hi50_r,
hi90_f = 1/lo90_r, etc.). Spot checks: 1 − 0.555 = 0.445 ✔; 1 − 0.270 = 0.730 ✔; 1/0.555 = 1.802 →
1.80; 1/0.370 = 2.703 → 2.70; 1/0.685 = 1.460 → 1.46; 1/0.270 = 3.704 → 3.70; 1/0.615 = 1.626 →
1.63; 1/0.905 = 1.105 → 1.10; 1/0.730 = 1.370 → 1.37. No reporting_rate reaches 1.000 (maximum
0.972).

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-09-06)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ (and ≥) the §6 `underreporting_rate` for the same country/metric, the small
excess being backfill that lands after +4.

**Structural note — the truncation is symmetric across metrics this week.** The cohort week is
Mon 2026-08-31 → Sun 2026-09-06. Data ends Saturday 2026-09-05, so **6 of 7 days are observed for
both cases and deaths** and the week-*ending* Sunday is unpublished for both. (Contrast last run,
where cases were calendar-complete and only deaths were truncated — hence the metric asymmetry that
run.) Three components remain: a 1-day calendar gap, ordinary notification/confirmation delay, and a
now-*smaller* allowance for pipeline instability.

**DRC delay shape (from the data), and the decisive new measurement.** Lumpy, not smooth.
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean
  days ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈ 197 retrospective
  deaths ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally
  *larger* for deaths than for cases — the asymmetry carried below.
- **New and decisive this run:** five grid cells that were absent or mislabelled in last week's
  snapshot are now **published in full** — cases(08-23), and deaths(08-16), deaths(08-23),
  deaths(08-27), deaths(08-29), plus the whole 08-30 row — i.e. **the publication channel backfilled
  within ~7 days**, and each published figure landed within 1–5 of the prior run's forced-bracket
  estimate. `outdated_INSP_reports.csv` (3 logged supersessions: 2026-06-01 n°18, 2026-07-02 n°49,
  2026-05-19; newest moved 2026-07-28) confirms that retrospective restatement of already-published
  values also occurs, in batches, mostly within ~1–2 weeks with a thin tail. **This is the strongest
  direct measurement of the backfill process the repo has produced, and it is fast** — which
  materially lowers the DRC `R_ever` uplifts and front-loads the split below.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 6604 − 6100 = **504** (6 of 7 days).
- Calendar-complete estimate = 504 + Sunday at the case factor 0.85 → 6.15m = 504 → m = 81.95,
  Sunday = 69.7 → **574**.
- R_ever (eventual reported for that week) = 574 × **1.20** = 688.8 → **689**. Cut from last run's
  1.28 because (a) the pipeline is now clean and monotone across 14 consecutive days with mirror
  corroboration at the anchor, (b) the suspects-held-per-confirmation ratio *fell* 8% (1.539 →
  1.416), i.e. the confirmable backlog is being worked down rather than accumulating, and (c) the
  cohort week's case column is internally smooth (increments 86, 64, 92, 94, 86, 82; max/mean = 1.12,
  no batch). It stays above 1.00 because the Sunday value is still unpublished and the 07-22 batch
  precedent (×1.53) has not been retired.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 689 / 0.455 = 1514.3 →
  **1514**.
- `unreported_this_week` = 1 − R_now/T = 1 − 504/1514 = 1 − 0.33290 = 0.66710 → adopted **0.667**
  (last run 0.660 — essentially unchanged: the reintroduced 1-day calendar gap almost exactly offsets
  the higher permanent reporting rate).
- Permanent shortfall = 1 − 0.455 = 0.545 (= §6's underreporting_rate).
  `still_unreported_+4` = **0.560** (0.015 above the permanent floor = the post-+4 tail; cut from
  last run's 0.018 because the five observed backfills all landed inside 7 days).
- Total recoverable within 4 weeks = 0.667 − 0.560 = **0.107**.
- Split, **more** front-loaded than last run because the demonstrated backfill latency is ~1 week:
  52/26/14/8% → **0.056, 0.028, 0.015, 0.008** (sum 0.107).
- Recursion: 0.667 − 0.056 = 0.611 → −0.028 = 0.583 → −0.015 = 0.568 → −0.008 = **0.560** ✔
  (≥ 0.545 ✔).

**DRC deaths arithmetic.**
- R_now = 3175 − 2950 = **225** (6 of 7 days).
- Calendar-complete = 225 + Sunday at the death factor 1.00 × 37.5 = 225 + 37.5 = 262.5 → **263**.
- R_ever = 263 × **1.30** = 341.9 → **342** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry above; cut from last run's 1.40 for the same pipeline-stability reasons, but held well
  above 1.00 because the suspected-death channel has been invisible for eight weeks).
- T = 342 / 0.615 = 556.1 → **556**.
- `unreported_this_week` = 1 − 225/556 = 1 − 0.40468 = 0.59532 → adopted **0.595** (last run 0.624).
- Permanent shortfall = 1 − 0.615 = 0.385; `still_unreported_+4` = **0.402** (tail 0.017).
- Recoverable = 0.595 − 0.402 = **0.193** (still larger than for cases, which is the correct
  asymmetry: the death channel carries the bigger retrospective-confirmation component).
- Split 50/27/14/9% → **0.097, 0.052, 0.027, 0.017** (sum 0.193).
- Recursion: 0.595 − 0.097 = 0.498 → −0.052 = 0.446 → −0.027 = 0.419 → −0.017 = **0.402** ✔
  (≥ 0.385 ✔).

**Uganda.** The dominant truncation is *reporting cadence*, not ascertainment. The dashboard is
as-of 2026-07-28 with `dashboard_updated_relative` = **"Updated 42 days ago"**, and the case series
still ends 2026-07-28 at 66 rows — so **0 of the 7 cohort-week days (08-31 → 09-06) are observed**,
and the feed has now demonstrably stalled for six weeks. A Uganda case occurring in that window
would appear nowhere in the repo. Uganda therefore has a **high recoverable fraction and a low
permanent fraction** — the mirror image of DRC.
- Cases: `unreported_this_week` = **0.885** (progression 0.800 → 0.820 → 0.850 → 0.865 → 0.875 →
  0.885 as staleness grew 7 → 10 → 21 → 28 → 35 → 42 days). Permanent shortfall = 0.180;
  `still_unreported_+4` = **0.210** (tail 0.030, up from 0.025 — a sixth stalled week makes a refresh
  within four weeks materially less certain). Recoverable = 0.885 − 0.210 = **0.675**, split
  39/28/20/13% → **0.263, 0.189, 0.135, 0.088** (sum 0.675). The front-load share is cut again
  (45 → 43 → 41 → 39%) for the same reason.
  Recursion: 0.885 − 0.263 = 0.622 → −0.189 = 0.433 → −0.135 = 0.298 → −0.088 = **0.210** ✔
  (≥ 0.180 ✔).
- Deaths: `unreported_this_week` = **0.890** (marginally above cases: a death in a stalled feed is
  equally invisible, and Uganda publishes no separate mortality channel). Permanent = 0.095;
  `still_unreported_+4` = **0.125** (tail 0.030). Recoverable = 0.765, split 41/28/19/12% →
  **0.314, 0.214, 0.145, 0.092** (sum 0.765).
  Recursion: 0.890 − 0.314 = 0.576 → −0.214 = 0.362 → −0.145 = 0.217 → −0.092 = **0.125** ✔
  (≥ 0.095 ✔).

All `still_unreported_fraction` medians are non-increasing in the horizon (DRC cases
0.611 > 0.583 > 0.568 > 0.560; DRC deaths 0.498 > 0.446 > 0.419 > 0.402; Uganda cases
0.622 > 0.433 > 0.298 > 0.210; Uganda deaths 0.576 > 0.362 > 0.217 > 0.125), and so are every one of
the lo90/lo50/hi50/hi90 series; all fractions lie in [0, 1]; the identity
`unreported_this_week = Σ late_report_+k + still_unreported_+4` holds exactly at the median for all
four country × metric combinations. `horizon_week_ending` values (09-13, 09-20, 09-27, 10-04) are
identical to the numbers/turning-points/spread `horizon_date` values ✔.

---

## 8. Cross-deliverable coherence (the point of the combined pass)

1. **Numbers ↔ turning points.** The numbers median is now a **very gentle glide** (weekly level 574
   → 568 → 555 → 540 → 520, net −9.4%), so the turning-point bins are re-based accordingly and the
   mass moves *up*: `plateau` becomes the largest bin at +1 (0.36) and `reacceleration` rises 0.14 →
   **0.20**, while `peak_decline` at +1 is cut 0.15 → **0.11**. This is the direct consequence of the
   +11.2% week-on-week case rebound and the above-1 Rt proxy (~1.02). The explicit four-scenario
   mixture in §3.1 reproduces the adopted medians from exactly those weights: the +1 mixture mean is
   **570.7** against an adopted 568, and the +4 mixture mean 516.3 / median 518.3 bracket the adopted
   520. `plateau + peak_decline` is 0.47 at +1 and 0.53 at +4 — meaningful, as a flattening median
   requires, but no longer dominant, as a *rebounding* series requires. Uganda: numbers
   P(≥1 new case by +k) = 0.075/0.136/0.192/0.246 and turning-point case `any` =
   0.06/0.11/0.16/0.21 come from the same weekly hazard 0.068, the latter shaded down because a
   single isolated importation is a borderline regime change.
2. **Numbers ↔ underreporting.** DRC's reporting rate was revised **up** for the first time in four
   runs (cases 0.435 → 0.455, deaths 0.605 → 0.615) on Signals 1, 4 and 6, and the numbers intervals
   are held **just as wide** rather than narrowed: the +4 case 90% band spans [1330, 3380] =
   [−41%, +50%] (last run [−45%, +75%]). The upside is trimmed and the downside slightly widened,
   which is the correct asymmetry when the median has just been *raised* by 11% and the main residual
   risk has flipped from "the reported fall is a ceiling that will unwind" to "the reported rebound is
   backlog conversion that will fade". The case-vs-death ascertainment gap (0.455 vs 0.615, ratio
   0.740) is exactly what makes the reported CFR of 48.08% imply a true CFR of **35.6%** — within
   1 pp of the last two runs' 34.6%/34.8%, confirming the three revisions are mutually consistent —
   and the forecast marginal CFR path (0.470 → 0.465) sits inside the observed same-interval range
   0.458–0.573, brackets the most recent observation (0.458) and lies below the robust two-week
   observation (0.489), i.e. it extrapolates the *observed* CFR decline. Signal 4's relief is also
   the mechanism that makes a *reported* rebound compatible with a *true* epidemic that is merely
   flat — which is why the case median (−9.4% net) is set below a naive extrapolation of the +11%
   week and why the downside tail of the case bands is generous (lo90 = 45.9/day at +4).
3. **Late-reporting ↔ underreporting.** `still_unreported_+4` ≥ `underreporting_rate` in all four
   country × metric pairs, by a deliberately small tail: DRC cases 0.560 vs 0.545 (+0.015); DRC
   deaths 0.402 vs 0.385 (+0.017); Uganda cases 0.210 vs 0.180 (+0.030); Uganda deaths 0.125 vs 0.095
   (+0.030). Same order of magnitude throughout, and the recoverable backfill (0.107 / 0.193 /
   0.675 / 0.765) is **not** double-counted as permanent undercount — it is defined as the difference
   between the truncation-inflated `unreported_this_week` and the permanent floor from §6. The DRC
   tails were *cut* this run (0.018 → 0.015 for cases; 0.020 → 0.017 for deaths) for a concrete,
   auditable reason: five grid cells the prior run had to reconstruct were published within seven
   days, so the post-+4 residual of the publication channel is demonstrably thinner than assumed.
   The Uganda tails were *raised* (0.025 → 0.030 for both metrics) for the opposite reason: a sixth
   stalled week.
4. **Late-reporting ↔ numbers.** The truncation is symmetric this week (6 of 7 days for both
   metrics), and both metrics' +1 bands are correspondingly and symmetrically wide: cases +1 90% =
   [455, 855] = −29%/+34%, deaths +1 90% = [212, 410] = −29%/+37%. Because **none** of the +1 window
   is observed this run (last run 23% of it was banked), the +1 case band is relatively wider on the
   downside than last run's (−28.7% vs −31% is comparable, but with no banked floor beneath it). The
   recent *rise* is read **cautiously rather than aggressively**, the mirror image of last run's
   treatment of the recent dip: the median glides down at −1 to −4%/week against an observed +11%
   week, precisely because a suspects-held-per-confirmation ratio that fell 8% (1.539 → 1.416) means
   part of the rise is backlog conversion rather than new transmission. Uganda's very large
   `unreported_this_week` (0.885/0.890) is the direct justification for holding cum-case hi90 at 22
   at +1 and 23 at +3 (one above the strict quantile) and new-death hi90 at 1 at every horizon, even
   while the importation hazard was trimmed from 0.070 to 0.068/week.
5. **Spillover ↔ the rest.** Same affected set (DRC; Uganda), same anchor (2026-09-05), same horizon
   dates (09-13, 09-20, 09-27, 10-04), same `days_from_anchor` (8, 15, 22, 29). The +1…+3 scaling
   fractions (0.2832, 0.5295, 0.7692) are the numbers CSV's own cumulative case increments divided by
   the +4 increment, so a change in §3.1 propagates mechanically. The **×1.06 uplift** on every +4
   importation probability is the direct consequence of §3.1's rebound (weekly incidence 517 assumed
   → ~574 realised, ratio 1.110) and §4's shift of mass toward plateau-or-up (0.47 → 0.56 at +1) —
   the first uplift this deliverable has carried in three runs. It is damped below the full incidence
   ratio because a further zero week accrued for all nine neighbours (now ~16 weeks with zero
   neighbour cases) and the screening/alert apparatus is unchanged. Uganda's own re-importation
   hazard in §3.2 moved the other way (0.070 → 0.068) *only* because its 11-week zero record
   dominates its own Jeffreys base; the two are the same exposure parameter viewed from a country
   with 11 weeks of its own evidence versus nine countries with none. The eastern-border neighbours
   (Rwanda 0.082, South Sudan 0.071, Burundi 0.053) remain the highest, and every per-neighbour
   4-week probability stays below 0.09.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16 (640
cases / 367 deaths), fell for two weeks to 516 cases, and has now **rebounded 11% to ~574 in the week
to 2026-09-06** (6 of 7 days observed, no batch artefact, last four days at 88.5/day — the outbreak's
joint-fastest), so the Rt proxy is back to ~1.02 and the four-week central path is a **high plateau
with a gentle glide** to ~520 cases/week, adding ~2253 cases and ~1050 deaths to reach ~8857 / ~4225
by 2026-10-04, with `plateau` now the largest turning-point bin at +1 (0.36) and `reacceleration`
lifted to 0.20; deaths did **not** rebound (~263/week, three weeks flat at ~37.5/day) and the
cumulative CFR has turned down for the first time (48.36% → 48.08%) on recoveries accelerating 25% in
two weeks, so the marginal CFR path eases to ~0.465 and DRC reporting rates are revised **up** for
the first time in four runs to 0.455 (cases) and 0.615 (deaths) — a true epidemic ~2.20× the reported
one with a true CFR near 35.6% — with the current week ~67% unreported for cases and ~60% for deaths
(both 6 of 7 days observed), and the four-week chance that at least one of the nine neighbours records
an imported case rising to ~32%.
