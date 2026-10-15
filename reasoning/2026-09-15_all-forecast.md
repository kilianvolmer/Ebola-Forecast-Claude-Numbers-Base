# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-09-15

One shared frame, five reconciled deliverables. Every figure is derived by hand from the in-repo
files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits) are explicitly flagged as
**structural priors**.

**Headline change vs the 2026-09-08 prior: the rebound was real, and the death curve has now
followed it up.** The week to 2026-09-06 was published in full at **586 confirmed cases / 276
confirmed deaths** — above last run's Sunday-completed estimates of 574 / 263. The current cohort
week (w/e 09-13, 6 of 7 days observed) completes to **~588 cases / ~293 deaths**. So the weekly case
level reads 640 (peak, w/e 08-16) → 563 → 516 → **586 → ~588**: two consecutive weeks on a high
plateau, ~8% below the peak and 14% above the 08-30 trough. The decisive new fact is on the **death**
side: weekly deaths went 367 → 302 → 270 → **276 → ~293**, i.e. +2.2% then +6.2%, and the
anchor-aligned rolling 7-day death rate jumped **37.71 → 42.86/day (+13.6%)** against a case rate
that rose only 80.43 → 85.14/day (+5.9%). Last run attributed a large share of the case rebound to
**backlog conversion** of already-resolved or milder cases, which by construction should *not*
propagate into deaths. It has propagated into deaths, with exactly the ~1-week lag the series shows
elsewhere (deaths w/e 09-13 ≈ 293 = 0.50 × cases w/e 09-06 = 586). **The backlog-conversion
explanation is therefore substantially retired**: the plateau is a plateau in real transmission. The
adopted median is a **near-flat glide** (−1.1%/week on average, net −5.3% at +4) rather than last
run's −9.4%; `plateau` becomes the largest single bin at +1 (0.38) and `reacceleration` is lifted
again from 0.20 to **0.22**.

**Prior-run calibration check (both metrics under-forecast; deaths badly).** The 2026-09-08 forecast's
+1 (w/e 2026-09-13, 8-day window 09-06→09-13, anchor 09-05 = 6604/3175) medians were **638** new
cases → cumulative 7242, 50% [7164, 7329], 90% [7059, 7459]; and **300** new deaths → cumulative
3475, 50% [3435, 3520], 90% [3387, 3585] (`forecasts/all/numbers/2026-09-08.csv`). Realised:
cases(09-12) = **7200** after 7 of the 8 days; Sunday-completed (§3.1) ≈ **7274** → increment 670 vs
median 638, i.e. **5.0% too low**, landing between median and `hi50`. Deaths(09-12) = **3475** —
precisely the +1 cumulative median, but after only 7 of 8 days; Sunday-completed ≈ **3519** →
increment 344 vs median 300, **14.7% too low**, landing essentially on `hi50` (3520).
**Four of the last six runs over-forecast; the last two have under-forecast, and this one
under-forecast deaths by 15%.** The operational lesson written into this run: stop imposing a
downward tilt on the death channel that the death data does not show. The death median is now built
from a flat ~0.50 marginal CFR applied to the case path, not from an assumed declining daily rate.

**Last run's Sunday-completion method was validated to within 2–5%.** It estimated w/e 09-06 at 574
cases (published **586**, −2.0%) and 263 deaths (published **276**, −4.7%). Both errors were in the
same direction and came from the adopted Sunday day-of-week factors being too low (0.85 for cases,
1.00 for deaths); the realised 09-06 Sunday factors were **0.980** and **1.293**. Those factors are
revised up to 0.88 / 1.05 below.

**No retrospective restatement occurred this week.** Every Sunday cumulative published before the
last snapshot is unchanged in this one (08-16 5021/2378; 08-23 5584/2680; 08-30 6100/2950; 09-05
6604/3175). `outdated_INSP_reports.csv` is unchanged at 3 logged supersessions (newest moved
2026-07-28). So the observable week-to-week movement is pure calendar completion, not restatement —
which is why the late-reporting `R_ever` multipliers are held rather than raised (§7).

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-09-12** (114 dated rows). Cases and deaths are present and monotone for **21 consecutive days** (08-23 → 09-12). The auxiliary columns degrade at the very tail: `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` are blank on 09-11 and 09-12 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-09-10** with `latest_value` cases **7022**, deaths **3398**, recovered **1671**, in-isolation **837** — matching the CSV's 09-10 row exactly. `insp_fallback` for **2026-09-12** (SitRep n°121, `insp.cd/sitrep-n121-mvebdb-12-09-2026/`) gives cases **7200**, deaths **3475**; `insp_gap_fallbacks` for **2026-09-11** (SitRep n°120) gives cases **7113**, deaths **3437**. The 09-12 fallback also reports `national_cumulative_recovered_cases` = "**7**", an obvious grid mis-read (recovered was 1671 on 09-10) which the combined CSV correctly leaves blank — **the only data repair needed this run**. `national_cumulative_suspected_cases` and `..._under_investigation` still stale at **2026-08-04** (270; 13393); `national_cumulative_suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative 20; last non-zero day 2026-06-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, inbound 2105 / outbound 1714, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 49 days ago"** (was 42 last run), `case_series_end` 2026-07-28, `case_series_rows` 66, `latest_total_persons_tested` 3525 → the Uganda feed has now not refreshed for **seven weeks** |
| `data/processed/outdated_INSP_reports.csv` | 3 logged SitRep supersessions (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), newest moved 2026-07-28, **unchanged** — retrospective restatement is a documented but currently dormant feature |
| `reasoning/2026-09-08_all-forecast.md` | Prior companion, used as a prior and a calibration check, not copied |
| `forecasts/all/numbers/2026-09-08.csv` | Prior +1 quantiles, scored against the realised 09-12 observation (headline above) |
| `forecasts/all/underreporting/2026-09-08.csv`, `forecasts/all/spread/2026-09-08.csv`, `forecasts/all/future_underreporting/2026-09-08.csv`, `forecasts/all/turning_points/2026-09-08.csv` | Prior nowcast levels, per-neighbour +4 importation probabilities, backfill splits and regime weights — the base this run rescales |

**Basis for all case/death forecasts: reported CONFIRMED counts** (DRC
`national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda `cumulative_confirmed_cases` /
`cumulative_deaths`). Suspected counts, isolation occupancy and the investigation backlog are used
only as ascertainment/capacity signals and are never added to the forecast target.

**Authority ordering and disagreements resolved.** INSP SitReps (national MoH/public-health institute)
are the primary source; the GitHub mirror `INRB-UMIE/BDBV2026-Data` is derived from the same SitReps.
The two **agree exactly wherever both are populated** (mirror `latest_date` 2026-09-10 with cases 7022
/ deaths 3398 / recovered 1671 / isolation 837 = the CSV's 09-10 row). The anchor dates 09-11 and
09-12 exist only in the INSP channel (SitReps n°120 and n°121), i.e. they come from the **more
authoritative** source and are accepted. The single conflict is intra-INSP: the 09-12 grid's
"recovered = 7", rejected on monotonicity grounds (recovered was 1671 two days earlier) and left
blank — it does not touch the forecast target. The `github_parser_conflicts` block's uniform
`github_retained` resolution and the two `insp_parser_preferred_overrides` (2026-08-08, 2026-08-25)
are inherited unchanged. There are no WHO or aggregator series in the repo. Uganda's only source is
the MoH dashboard.

### 1.1 Interpolations still required

Only one, and it is far from the forecast window: **2026-06-28 has no row.** Adjacent rows 06-27
(1274 cases / 360 deaths) and 06-29 (1333 / 399) → cases (1274+1333)/2 = **1303.5**, deaths
(360+399)/2 = **379.5**. Nothing in the last eleven weeks requires interpolation. The single
*estimate* in the forecast window is the unpublished week-ending Sunday **2026-09-13**, completed
from the observed six days by the day-of-week factors derived in §3.1 — a completion, not a repair.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-09-15** (run context). Date arithmetic: 2024-01-01 was a Monday; 2024 is a
  leap year (366 d) → 2025-01-01 = Wednesday; 2025 has 365 d → **2026-01-01 = Thursday**. 2026 is not
  a leap year; cumulative day counts through July = 212, through August = 243, through September = 273.
  doy(2026-09-15) = 258; (258−1) mod 7 = 257 mod 7 = 5 → Thu+5 = **Tuesday**.
  *(Note: the run context describes 2026-09-15 as a Monday. The repo's own calendar — every verified
  Sunday week-ending in the INSP series — makes it a Tuesday. Nothing downstream depends on the
  weekday of `forecast_date`; what matters is that week-endings are Sundays and that 2026-09-13 falls
  before `forecast_date`, which holds under either reading. The date itself is used exactly as given.)*
- **Week-ending day = Sunday — verified again.** doy(2026-09-13) = 256; 255 mod 7 = 3 → Thu+3 =
  **Sunday**. doy(2026-09-12) = 255; 254 mod 7 = 2 → **Saturday**. Every Sunday of the INSP series
  from 05-17 onward now carries a usable case *and* death value except 06-28 (no row) and the
  not-yet-published 09-13.
- **Affected countries = DRC, Uganda.** Uganda's chain is contained but not formally closed in any
  repo file, so it stays in the affected set ("a contained-but-not-closed chain still counts").
  Evidence: last new case **2026-06-21**; 37 consecutive `new_confirmed_cases = 0` days to the feed
  end 2026-07-28; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recovered +
  2 deaths = 20 = all cases resolved; 821/831 contacts completed 21-day follow-up. The nominal 42-day
  clock from 2026-06-21 expired 2026-08-02 and **83 days** have now elapsed (to the anchor; 86 to the
  forecast date), but no repo file records a declaration, so Uganda is retained with a
  further-reduced hazard (§3.2). No medevac-only country appears in the data, so none is excluded on
  that ground.
- `anchor_date` = **2026-09-12** — the latest date carrying reliable cumulative confirmed cases *and*
  deaths (INSP SitRep n°121; corroborated by the mirror up to 09-10 and monotone through 09-12).
  Single shared value across all five CSVs.
  - DRC anchor: **7200 confirmed cases, 3475 confirmed deaths**.
  - Uganda anchor: **20 confirmed cases, 2 deaths**, carried forward from the 2026-07-28 feed end.
    The 46 days of carry-forward uncertainty is priced into Uganda's `unreported_this_week` (§7 — the
    largest values in that CSV) and its `hi90` bands (§3.2), not hidden.
- Horizons = the next four **Sunday** week-endings on/after 2026-09-15. 2026-09-13 falls *before* the
  forecast date and is therefore not a horizon; it is the late-reporting cohort week instead.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +0 | 2026-09-12 (= anchor) | 0 | — | — |
| +1 | 2026-09-20 | 8 | 09-13 → 09-20 | **8 days** |
| +2 | 2026-09-27 | 15 | 09-21 → 09-27 | 7 days |
| +3 | 2026-10-04 | 22 | 09-28 → 10-04 | 7 days |
| +4 | 2026-10-11 | 29 | 10-05 → 10-11 | 7 days |

  Day-of-week checks: doy(09-20) = 263, 262 mod 7 = 3 → Sunday; doy(09-27) = 270, 269 mod 7 = 3;
  doy(10-04) = 277, 276 mod 7 = 3; doy(10-11) = 284, 283 mod 7 = 3. days_from_anchor =
  263−255 = 8, 270−255 = 15, 277−255 = 22, 284−255 = 29.
  Because the anchor (Saturday 09-12) is not a week-ending, the **+1 interval is 8 days**: the
  unpublished Sunday 09-13 plus the full calendar week 09-14 → 09-20. **None of the +1 window is
  observed**, which is priced into a relatively wide +1 band (§3.1).
- `current_week_ending` (late-reporting cohort) = **2026-09-13** — the most recent reporting week
  (Mon 2026-09-07 → Sun 2026-09-13). **6 of 7 days are observed for both metrics** (09-07…09-12);
  the week-*ending* Sunday is unpublished for cases and deaths alike, so the truncation is
  **symmetric across metrics**, as last week. See §7.
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries: **Republic of the
  Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya**,
  plus the `ANY_NEIGHBOUR` aggregate.
- **No BDBV vaccine or therapeutic efficacy is assumed in-window** (nothing in the repo indicates
  any), so no pharmaceutical-driven decline is built into any median. The very gentle decline
  described below is attributed to response scale-up, sustained case-management throughput (§3.1d)
  and the natural exhaustion of the initial transmission chains — all evidenced in the repo.

---

## 3. Deliverable 1 — Numbers

### 3.1 DRC: weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns. Only 06-28 is interpolated (§1.1);
09-13 is completed from six observed days.

**Deriving the Sunday day-of-week factor (cases)** — for each Sunday with a clean own-increment,
divide it by the mean daily rate of the week it closes:
08-02 54/77.14 = 0.700; 08-09 87/82.71 = 1.052; 08-16 76/91.43 = 0.831; 08-23 70/80.43 = 0.870;
08-30 59/73.71 = 0.800; **09-06 (6686 − 6604) = 82 against 586/7 = 83.71 → 0.980**.
Last three = (0.870 + 0.800 + 0.980)/3 = 2.650/3 = **0.883**; last four = 3.481/4 = **0.870**.
**Adopted 0.88** (was 0.85; the realised 09-06 factor of 0.980 is exactly why last run's completion
came in 2.0% low).
Same computation on **deaths**: 08-16 53/52.43 = 1.011; 08-23 38/43.14 = 0.881; 08-30 39/38.57 =
1.011; **09-06 (3226 − 3175) = 51 against 276/7 = 39.43 → 1.293**. Last three = 3.185/3 = **1.062**;
last four = 4.196/4 = **1.049**. **Adopted 1.05** (was 1.00) — there is a Sunday *surplus* in the
death channel, the opposite of the case channel, because death registration is far less lab-dependent
than confirmation and Sunday catches up the weekend community-death reports.

**Completing the cohort week 2026-09-13.**
- Cases: observed six days 09-07…09-12 sum to 7200 − 6686 = **514** (71, 86, 99, 80, 91, 87).
  With Sunday at 0.88 of the week mean m: 7m = 514 + 0.88m → 6.12m = 514 → m = **83.99/day**,
  Sunday = 0.88 × 83.99 = 73.9 → **+74** → **w/e 09-13 ≈ 588 cases**, cases(09-13) ≈ **7274**.
- Deaths: observed six days sum to 3475 − 3226 = **249** (41, 43, 39, 49, 39, 38). With Sunday at
  1.05: 7m = 249 + 1.05m → 5.95m = 249 → m = **41.85/day**, Sunday = 43.9 → **+44** →
  **w/e 09-13 ≈ 293 deaths**, deaths(09-13) ≈ **3519**.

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
| 2026-08-30 | 6100 | **516 ← trough** | 2950 | **270 ← trough** | 0.523 |
| 2026-09-06 | 6686 | **586** (published; est. was 574) | 3226 | **276** (published; est. was 263) | 0.471 |
| 2026-09-13 | 7274\*\* | **588\*\*** | 3519\*\* | **293\*\*** | 0.498 |

\* interpolated (no 06-28 row).  \*\* Sunday-completed from six observed days (above).

**Daily arithmetic for the cohort week (the new evidence).**
- Case increments 09-07…09-12: **71, 86, 99, 80, 91, 87**; mean 85.67/day; max/mean = 99/85.67 =
  **1.156** → **no batch release** (contrast 07-22, where max/mean ≈ 5).
- Death increments 09-07…09-12: **41, 43, 39, 49, 39, 38**; mean 41.5/day; max/mean = 49/41.5 =
  **1.181** — the flattest death week of the series, no batch.

**Growth — the central finding.**
- Weekly daily case rate: 91.43 (08-16 peak) → 80.43 (08-23) → 73.71 (08-30) → **83.71 (09-06)** →
  **83.99 (09-13 est)**. Week-on-week ratios 0.880, 0.917, **1.136**, **1.003** — one large rebound
  week followed by a flat week.
- Rolling 7-day windows aligned to the anchor (increments on days d1…d2 = cum(d2) − cum(d1−1)):
  08-16…08-22 = 5514 − 4945 = 569 → 81.29/day; 08-23…08-29 = 6041 − 5514 = 527 → 75.29/day;
  08-30…09-05 = 6604 − 6041 = 563 → 80.43/day; **09-06…09-12 = 7200 − 6604 = 596 → 85.14/day**.
  Ratios 0.926, 1.068, **1.059**. Both views agree: two rising weeks.
- **Interpolation-free two-week comparison.** Cases: 08-30→09-12 = (7200 − 6041)/14 = 1159/14 =
  **82.79/day** against 08-16→08-29 = (6041 − 4945)/14 = 1096/14 = **78.29/day**. Ratio 1.0575 over
  two weeks → per week √1.0575 = 1.0283 → **+2.8%/week**.
- **Log-linear regression on the weekly case level.**
  - Four points 563, 516, 586, 588 (x = 0…3): ln y = 6.33328, 6.24611, 6.37332, 6.37673;
    ȳ = 6.33236, x̄ = 1.5; Σ(x−x̄)(y−ȳ) = −0.00138 + 0.04313 + 0.02048 + 0.06656 = **+0.12878**;
    Σ(x−x̄)² = 5.0 → slope **+0.02576/week = +2.6%/week** (doubling time ln2/0.02576 = 26.9 weeks).
  - Five points 640, 563, 516, 586, 588 (x = 0…4): ȳ = 6.358182, x̄ = 2;
    Σ(x−x̄)(y−ȳ) = −0.20658 + 0.02490 + 0 + 0.01514 + 0.03710 = **−0.12944**; Σ(x−x̄)² = 10 →
    slope **−0.01294/week = −1.3%/week**.
  - Three points 516, 586, 588: slope **+0.0653/week = +6.5%/week** (dominated by the jump off the
    trough).
- **Rt proxy** with a ~2-week EVD generation interval, R ≈ exp(2 × weekly log-growth): 4-week slope →
  exp(2 × 0.02576) = **1.053**; 5-week slope → exp(2 × −0.01294) = 0.974; last week-on-week
  (588/586) → 1.007; rolling-7 ratio 1.059 → 1.121. Adopted read: **Rt ≈ 1.02–1.05, a high plateau
  with a slight upward tilt** (was ~1.02 last run, 0.885 two runs ago).
- **Deaths have now turned up.** Weekly death level 367 → 302 → 270 → 276 → 293; ratios 0.823, 0.894,
  **1.022**, **1.062**. Rolling 7-day: 08-16…08-22 = 45.29/day; 08-23…08-29 = 38.43; 08-30…09-05 =
  37.71; **09-06…09-12 = 3475 − 3175 = 300 → 42.86/day**; ratios 0.848, 0.981, **1.136**.
  Four-point log-linear slope on 302, 270, 276, 293 = **−0.0069/week (−0.7%, flat)**; three-point on
  270, 276, 293 = **+0.0409/week (+4.2%)**. Adopted death regime: **flat to gently rising**.
- Adopted current daily case rate: blend of 83.99 (implied w/e 09-13 week mean), 85.14 (rolling
  7-day), 85.67 (6-day observed), 82.79 (14-day), 89.25 (last 4 days, (7200 − 6843)/4) →
  **85.0/day** (was 82.0). Adopted current daily death rate: blend of 41.85 (w/e 09-13 est), 42.86
  (rolling 7-day), 41.5 (6-day observed), 40.29 (14-day), 41.25 (last 4 days, (3475 − 3310)/4) →
  **41.5/day** (was 37.5, +10.7%).

**Interpretation, and the counterweights that shape the bands.**
(a) **The backlog-conversion hypothesis is substantially retired.** Last run's principal argument for
    discounting the case rebound was that suspects held per unit of weekly confirmed incidence had
    fallen 8% (a lab backlog being converted into confirmations without new transmission). Re-derived
    on calendar weeks: isolation 7-day means / weekly confirmed cases = 791.14/563 = **1.405**
    (w/e 08-23) → 789.86/516 = **1.531** (08-30) → 813.43/586 = **1.388** (09-06) → 826.5/588 ≈
    **1.406** (09-13, 4 of 7 days observed). The ratio has been **flat at 1.39–1.41 for two weeks**:
    the pipeline is converting at a steady rate, not drawing down a stock. Decisively, backlog
    conversion of already-resolved or milder cases should *not* raise the death count; deaths rose
    **+13.6% on rolling-7** and land exactly on the 1-week-lagged CFR (0.50 × 586 = 293 = the
    estimated w/e 09-13 deaths). Real transmission, not ascertainment, is doing the work.
(b) The investigation queue's last reading (14673 on 08-05) is now **38 days stale**; 14673/7200 =
    **2.04:1** against cumulative confirmations — an apparent improvement on last run's 2.22 that is
    purely an artefact of a frozen numerator. A large releasable pool remains, with the 07-22 batch
    as a demonstrated release mechanism → **upside batch risk that cannot be ruled out or sized**.
    This is the concrete basis for the open-ended right tail of the case bands and of the
    `reacceleration` bin.
(c) **Publication pipeline: core columns stable, auxiliaries degraded.** Cases and deaths are present
    and monotone for 21 consecutive days (08-23 → 09-12) and the mirror corroborates to 09-10. But
    `recovered` and `in_isolation` are blank on 09-11 and 09-12, and the 09-12 grid mis-read
    `recovered` as "7". Indicator coverage has therefore worsened at the tail even as the target
    columns held.
(d) **Case-management throughput is high but has stopped accelerating.** Cumulative recovered: 1215
    (08-23) → 1383 (08-30) → 1563 (09-06) → 1671 (09-10). Weekly rates 168/7 = **24.0/day** →
    180/7 = **25.7/day**, then 123 over the 5 days 09-06→09-10 = **24.6/day**. Two runs ago this was
    accelerating +25% in a fortnight; it is now flat at ~25/day. Removes part of last run's
    justification for a declining marginal CFR.
(e) **Active-case proxy (cases − deaths − recovered) is still rising.** 1689 (08-23), 1767 (08-30),
    **1897 (09-06)**, 1953 (09-10). Weekly growth +4.6%, **+7.4%**. Consistent with a plateau in
    incidence; inconsistent with an established decline.

**Read adopted:** the reported epidemic **peaked in the week to 2026-08-16 (640), troughed at 516 in
the week to 08-30, and has settled onto a high plateau at ~586–588 confirmed cases/week (~85/day),
now corroborated by a rising death curve**. The median therefore declines **very gently** — a
−1.1%/week average glide, net −5.3% at +4 — and `reacceleration` mass is raised again in §4. No
pharmaceutical effect is invoked.

**Central path (cases), built on daily rates then multiplied by interval length.** Current rate
**85.0/day**; weekly multipliers **1.00, 0.99, 0.98, 0.965** (a 0 to −3.5%/week glide, averaging
−1.1%/week — the compromise between the +2.6%/week 4-week slope, the −1.3%/week 5-week slope, and the
downward pull of 17 weeks of susceptible depletion and sustained response capacity):
- week-1 rate 85.0 × 1.00 = **85.00**; week-2 85.00 × 0.99 = **84.15**; week-3 84.15 × 0.98 =
  **82.47**; week-4 82.47 × 0.965 = **79.58**.
- **+1 (8 days, 09-13 → 09-20).** The unpublished Sunday 09-13 at 0.88 × 83.99 = **74**, plus the
  full calendar week 09-14 → 09-20 at 7 × 85.00 = 595.0. Total 74 + 595 = **669**.
- +2 (7 days at 84.15): 589.1 → **589**
- +3 (7 days at 82.47): 577.3 → **577**
- +4 (7 days at 79.58): 557.1 → **557**
Implied calendar-week levels: 588 (w/e 09-13 est) → 595 → 589 → 577 → 557; ratios 1.012, 0.990,
0.980, 0.965. Net change at +4 vs now: 557/588 = **−5.3%**.
Cumulative cases = anchor + running sum: 7200 + 669 = **7869**; +589 = **8458**; +577 = **9035**;
+557 = **9592**. Sum of the four `new` medians = 669+589+577+557 = **2392** = the +4 cumulative
increment (9592 − 7200) ✔.

*Mixture cross-check against §4 (the explicit numbers↔turning-points link).* Using §4's operational
bins on the weekly level and §4's weights, with bin midpoints (`reacceleration` given a conditional
mean well above its lower edge because the bin is open-ended and the 07-22 precedent added ~291
retrospective cases in one day):
- **+1** bins peak_decline < 541 (mid 495), continued_trend 541–582 (561.5), plateau 582–617 (599.5),
  reacceleration > 617 (670), weights 0.10 / 0.30 / 0.38 / 0.22 → mean = 49.50 + 168.45 + 227.81 +
  147.40 = **593.2**; median = 582 + (0.50 − 0.40)/0.38 × 35 = **591.2**. Adopted 595 sits 0.3–0.6%
  above ✔.
- **+2** bins < 506 (460), 506–576 (541), 576–623 (599.5), > 623 (700), weights 0.15 / 0.31 / 0.33 /
  0.21 → mean **581.6**, median 576 + (0.04/0.33) × 47 = **581.7**; adopted 589 is 1.3% above ✔.
- **+3** bins < 476 (425), 476–570 (523), 570–629 (599.5), > 629 (720), weights 0.19 / 0.31 / 0.31 /
  0.19 → mean **565.5**, median **570.0**; adopted 577 is 1.2% above ✔.
- **+4** bins < 447 (390), 447–564 (505.5), 564–641 (602.5), > 641 (750), weights 0.21 / 0.31 / 0.30 /
  0.18 → mean **554.4**, median 447 + (0.29/0.31) × 117 = **556.5**; adopted 557 is 0.1% above ✔.
The adopted medians reconstruct from the §4 weights to within 0.1–1.3%, the small positive residual
being the open-ended right tail of `reacceleration` that a midpoint reconstruction truncates.

**Central path (deaths), built on a flat marginal CFR rather than an assumed declining daily rate**
— the explicit fix for last run's 14.7% death under-forecast. Observed same-interval marginal reported
CFR: 0.498 (w/e 07-26 adj), 0.500 (08-02), 0.525 (08-09), **0.573 (08-16)**, 0.536 (08-23), 0.523
(08-30), **0.471 (09-06)**, **0.498 (09-13 est)** — the three-week fall to 0.471 **stopped and partly
reversed**. Robust two-week combination (276 + 293)/(586 + 588) = 569/1174 = **0.485**. Lagged
cross-checks (deaths week k / cases week k−1): 276/516 = 0.535, 293/586 = 0.500; on cumulatives
deaths(09-12)/cases(09-05) = 3475/6604 = **0.526** and deaths(09-05)/cases(08-29) = 3175/6041 =
**0.526**. Adopted marginal CFR path **0.502, 0.499, 0.500, 0.499** — between the latest
same-interval observation (0.498), the two-week robust estimate (0.485) and the lagged route
(0.500–0.535), and flat because the observed CFR decline has demonstrably stalled (§3.1d: recoveries
no longer accelerating).
- **+1 (8 days):** 0.502 × 669 = 335.8 → **336**. Cross-check via the daily rate: Sunday 09-13 at
  1.05 × 41.85 = 44, plus 7 days at ~41.9/day = 293 → 337 ✔ (0.3% apart).
- **+2:** 0.499 × 589 = 293.9 → **294**
- **+3:** 0.500 × 577 = 288.5 → **289**
- **+4:** 0.499 × 557 = 277.9 → **278**
Cumulative deaths: 3475 + 336 = **3811**; +294 = **4105**; +289 = **4394**; +278 = **4672**. Sum of
the four `new` medians = **1197** = the +4 increment (4672 − 3475) ✔. Weekly death levels: 293 (now)
→ 292 (w/e 09-20, = 336 − 44) → 294 → 289 → 278; net at +4 = 278/293 = **−5.1%**, within 0.2 pp of
the case net (−5.3%) — the two channels move together, as a stable CFR requires ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 3475/7200 = **48.26%**. History: 44.90% (08-02),
  45.90% (08-09), 47.36% (08-16), 47.99% (08-23), 48.36% (08-30), 48.08% (09-05), 48.25% (09-06),
  48.39% (09-10), **48.26%** (09-12). Last run recorded a first-ever downtick (48.36 → 48.08); it has
  **reverted** — the cumulative CFR is flat in a 48.1–48.4% band, not falling.
- Outcome-based (resolved only), at the last date with a recovered value: 3398/(3398 + 1671) =
  **67.04%** (09-10), from 67.36% (09-06), 67.22% (09-05), 68.08% (08-30) — still gently improving,
  but only ~1 pp in a fortnight.
- Forecast marginal CFR on the increments: 336/669 = **0.502**; 294/589 = **0.499**; 289/577 =
  **0.501**; 278/557 = **0.499** — all inside the observed same-interval range **0.471–0.573** ✔ and
  sitting just above the two-week robust estimate 0.485, which is correct when deaths lag a case
  curve that rose 13.6% two weeks ago.
- Forecast cumulative CFR path: 3811/7869 = 48.43% → 4105/8458 = 48.53% → 4394/9035 = 48.63% →
  4672/9592 = **48.71%**; steps +0.17, +0.10, +0.10, +0.08 pp from 48.26% — a gently *rising*
  cumulative CFR, matching the observed reversal (48.08% → 48.26% over the last week) ✔.
- **Band corners stay in band.** Marginal CFR on the cumulative increments:
  +1 lo90 245/485 = 0.505, lo50 295/590 = 0.500, hi50 380/755 = 0.503, hi90 445/890 = 0.500;
  +2 lo90 435/860 = 0.506, lo50 540/1075 = 0.502, hi50 730/1455 = 0.502, hi90 875/1740 = 0.503;
  +3 lo90 595/1175 = 0.506, lo50 765/1525 = 0.502, hi50 1080/2155 = 0.501, hi90 1320/2640 = 0.500;
  +4 lo90 730/1440 = 0.507, lo50 975/1935 = 0.504, hi50 1435/2870 = 0.500, hi90 1780/3570 = 0.499 —
  **all inside 0.471–0.573** ✔. Cumulative CFR at the +4 corners: lo90 4205/8640 = 48.67%, lo50
  4450/9135 = 48.71%, hi50 4910/10070 = 48.76%, hi90 5255/10770 = 48.79% ✔.

**Intervals.** Banded on the cumulative **increment**, so cumulative ≥ anchor at every quantile by
construction. Case increment medians 669 / 1258 / 1835 / 2392; death increment medians
336 / 630 / 919 / 1197.
- Case increments: +1 50% [590, 755] (−11.8%/+12.9%), 90% [485, 890] (−27.5%/+33.0%);
  +2 50% [1075, 1455], 90% [860, 1740]; +3 50% [1525, 2155], 90% [1175, 2640];
  +4 50% [1935, 2870] (−19.1%/+20.0%), 90% [1440, 3570] (−39.8%/+49.2%).
- No part of the +1 window is observed (the Sunday 09-13 is unpublished and 09-14→09-20 is entirely
  future), so the +1 band stays wide. The hi90 of 890 corresponds to 111.3/day (+31% on the adopted
  85.0) — the level implied if the last four days' 89.25/day accelerates *and* a partial backlog
  release lands (counterweight (b)); the lo90 of 485 is 60.6/day (−29%), the level implied if the
  plateau breaks downward immediately.
- Weekly-`new` bands are relatively wider than the cumulative-increment bands at later horizons,
  since a single interval's count is noisier than a multi-interval aggregate: +4 new 557
  [415, 710] / [285, 900]. The +4 new `hi90` is 62% above the median and no median is collapsed
  toward zero.
- Sanity in daily terms: +4 lo90 1440 over 29 days = 49.7/day (−42% over the month → an established
  steep decline) and hi90 3570 = 123.1/day (+45% → sustained reacceleration plus a batch), against
  85.0/day now.
- Increments are non-decreasing across horizons at every quantile: cases lo90 485/860/1175/1440;
  lo50 590/1075/1525/1935; med 669/1258/1835/2392; hi50 755/1455/2155/2870; hi90
  890/1740/2640/3570 ✔ (deaths: 245/435/595/730; 295/540/765/975; 336/630/919/1197;
  380/730/1080/1435; 445/875/1320/1780 ✔).

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29 and 06-02/04/05), one further case 2026-06-21, then
**37 consecutive zero days** to the feed end 2026-07-28. Snapshot: imported 15, local 5 (onward
transmission did occur), 0 active contacts, 821/831 contacts completed 21-day follow-up (98.8%),
594/604 alerts verified (98.3%), 0 admissions, 18 recovered + 2 deaths = 20. Uganda CFR = 2/20 =
**10%**; tests per confirmed case = **3525/20 = 176**.

Zero-week count: weeks ending 06-28, 07-05, 07-12, 07-19, 07-26 are *observed* zeros; 08-02, 08-09,
08-16, 08-23, 08-30, 09-06, 09-13 are carried-forward zeros — **12 consecutive zero weeks**, and
**83 days** since the last case (doy 172 → doy 255; 86 days to the forecast date).

**The hazard is set from Uganda's own realised record.** Nine distinct case-arrival days occurred in
DRC's outbreak weeks 1–6, then **zero in the following twelve weeks**. Empirically 0 events in
12 weeks gives a Jeffreys-style weekly point estimate ≈ 0.5/12 = **0.0417** (was 0.5/11 = 0.045).
Adopted weekly hazard **0.065**, down from 0.068: the empirical base fell 7%, partly offset by DRC's
weekly incidence coming in *above* the level assumed last run (586 realised vs 574 estimated, and
~588 now) and by the regime read moving from "plateau with a mild downward tilt" to "plateau with a
slight upward tilt". The uplift above 0.0417 prices the 49-day Uganda blind spot and the still very
high DRC absolute level.
Per-interval hazards: +1 = 0.065 × 8/7 = **0.0743**; +2/+3/+4 = **0.065** each. Cumulative
H = 0.0743, 0.1393, 0.2043, 0.2693 → P(no new case) = exp(−H) = 0.9284, 0.8702, 0.8151, 0.7639 →
**P(≥1 new case by +k) = 0.072, 0.130, 0.185, 0.236** (last run: 0.075, 0.136, 0.192, 0.246).

Detected introductions cluster (index + household); cluster-size distribution {1: 0.50, 2: 0.25,
3: 0.15, ≥4: 0.10}, mean 1.85 — anchored on Uganda's realised 15 imported + 5 local across ~9 arrival
days.

Quantiles of cumulative new cases (smallest x with P(≤x) ≥ q):
- +1: P(≤0) = 0.9284 → 25th/50th/75th = 0; P(≤1) = 0.9284 + 0.0716×0.50 = 0.9642 → 95th = 1.
- +2: P(≤0) = 0.8702 → 75th = 0; P(≤1) = 0.9351; P(≤2) = 0.9676 → 95th = 2.
- +3: P(≤0) = 0.8151 → 75th = 0; P(≤1) = 0.9076; P(≤2) = 0.9538 → 95th = 2.
- +4: P(≤0) = 0.7639 ≥ 0.75 → 75th = 0; P(≤1) = 0.8820; P(≤2) = 0.9410; P(≤3) = 0.9764 → 95th = 3.
Adopted cum cases hi50 = **20** at every horizon (following the strict quantile) and hi90 = **22, 22,
23, 23**; weekly-`new` hi90 held at **2** at every horizon (deliberately **not** collapsed to zero).
The +1 and +3 hi90 each exceed the strict quantile by one case because the dashboard has now not
refreshed for **49 days**: an event in August or early September would appear nowhere in the repo and
would surface as a small cluster in a single refresh. Holding the hi90 ladder while trimming the
hazard is the deliberate trade of a marginally lower importation risk against a worsening blind spot.

Deaths: a death can only arise from a new case (all 20 current cases resolved). P(death | new case) ≈
0.10–0.30 (Uganda's own 2/20 = 0.10, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.236 × 0.25 ≈ **0.059**. Median 0 new / 2 cumulative at every horizon;
new-death hi90 = 1 and cum-death hi90 = 3 held at every horizon including +1, justified by the
49-day feed staleness rather than by the importation hazard alone (which gives only 0.018 at +1).

Non-median quantiles for Uganda are **marginal** (per-row) rather than path-additive: cum cases
hi90 = 23 at +4 while every `new` hi90 = 2, because the events are the same rare event viewed
cumulatively versus per-interval. This is stated rather than forced into false additivity.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k
versus now (endpoint, not the extreme touched; up-then-down → plateau).

**The regime at the anchor, and why the bins are re-based again.** The current case regime is a
**high plateau with a slight upward tilt**: the weekly level went 640 (peak, w/e 08-16) → 563 → 516
→ 586 → ~588, the 4-week log-linear slope is **+2.6%/week**, the 5-week slope is −1.3%/week, and the
Rt proxy is **1.02–1.05**. Because `continued_trend` means "the current regime persists", it denotes
**the near-flat glide (0 to −3.5%/week)** that the adopted median describes. The three change bins
are deviations from that: `peak_decline` = a materially **steeper**, established fall; `plateau` = the
glide **stops** and the level goes flat or edges up; `reacceleration` = a clear net **upward** move.
This is the third consecutive re-basing (two runs ago `continued_trend` meant −4 to −6%/week; last
run −1 to −4%/week), stated explicitly so the files are comparable.

Operational bins on the net change in the weekly **case** level at +k versus the ~588/week
(85.0/day) level now, scaled by horizon:

| horizon | peak_decline | continued_trend | plateau | reacceleration |
|---|---|---|---|---|
| +1 | net < −8% (< 541) | −8…−1% (541–582) | −1…+5% (582–617) | > +5% (> 617) |
| +2 | < −14% (< 506) | −14…−2% (506–576) | −2…+6% (576–623) | > +6% (> 623) |
| +3 | < −19% (< 476) | −19…−3% (476–570) | −3…+7% (570–629) | > +7% (> 629) |
| +4 | < −24% (< 447) | −24…−4% (447–564) | −4…+9% (564–641) | > +9% (> 641) |

The adopted numbers medians sit at **595 (+1.2%), 589 (+0.2%), 577 (−1.9%), 557 (−5.3%)** — inside
`plateau` at +1, +2 and +3, and inside `continued_trend` at +4.

**DRC cases.**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.30 | 0.22 | 0.38 | 0.10 | 0.70 |
| +2 | 0.31 | 0.21 | 0.33 | 0.15 | 0.69 |
| +3 | 0.31 | 0.19 | 0.31 | 0.19 | 0.69 |
| +4 | 0.31 | 0.18 | 0.30 | 0.21 | 0.69 |

Each row sums to 1.00 and `continued_trend + any_substantial_change = 1`.
- `plateau` stays the **largest single bin at +1 (0.38, up from 0.36)**: the weekly level has now been
  essentially unchanged for two weeks (586 → 588, +0.3%), the active-case pool is growing +7.4%/week,
  and the suspects-per-confirmation ratio is flat rather than falling.
- `reacceleration` is lifted again, **0.20 → 0.22** at +1 and 0.14 → **0.18** at +4. The direct
  evidence: a 4-week log-linear slope of **+2.6%/week** and an Rt proxy of 1.05; the rolling-7 rate up
  5.9%; the death channel up 13.6% (which no ascertainment story explains); a 38-day-stale
  investigation queue at 2.04× cumulative confirmations with the 07-22 batch as a demonstrated release
  mechanism; and an isolation pool at a series-high ~826/day 4-day mean.
- `peak_decline` is cut again, **0.11 → 0.10** at +1 and 0.26 → **0.21** at +4. A steeper established
  fall is much less credible two weeks into a rebound and with deaths rising; but it still rises with
  horizon, because a month is long enough for sustained case-management capacity (~25 recoveries/day)
  and 17 weeks of susceptible depletion in the affected zones to bite.
- `continued_trend` holds at 0.30–0.31 with its meaning flipped again, from "gentle glide" to "very
  nearly flat", and is no longer the largest bin at any horizon ≤ +3.

**DRC deaths.** Deaths lag cases ~1 week and — the key change this week — the death series has
**turned up** (270 → 276 → 293; rolling-7 +13.6%), so the death-side regime is *less* settled than
last run. Even so, every death-side `any_substantial_change` is set **strictly below** the case-side
value at the same horizon: deaths already resident in isolation at the anchor (active-case proxy
1953 on 09-10) are largely locked in regardless of what incidence does over the next fortnight, and
the death count is a lagged, smoothed function of the case count, so it is mechanically less likely to
change regime within any given window. Death bins on the net change vs the ~293/week (41.5/day) level
now: +1 peak_decline < 269 / continued_trend 269–290 / plateau 290–308 / reaccel > 308; +2 < 252 /
252–287 / 287–311 / > 311; +3 < 237 / 237–284 / 284–314 / > 314; +4 < 223 / 223–281 / 281–320 /
> 320. The adopted death medians (292, 294, 289, 278 weekly-equivalent) sit inside `plateau` at +1…+3
and inside `continued_trend` at +4 — the same pattern as the case side, one bin-width tighter.

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.34 | 0.19 | 0.38 | 0.09 | 0.66 |
| +2 | 0.35 | 0.18 | 0.34 | 0.13 | 0.65 |
| +3 | 0.35 | 0.16 | 0.32 | 0.17 | 0.65 |
| +4 | 0.35 | 0.15 | 0.31 | 0.19 | 0.65 |

Death `any` (0.66, 0.65, 0.65, 0.65) < case `any` (0.70, 0.69, 0.69, 0.69) at every horizon ✔.

**Uganda.** Current regime: zero reported incidence for 12 weeks with a verified-closed chain
(0 active contacts, 98.8% follow-up completion, 20/20 resolved, 83 days since the last case, 176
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
| +2 | 0.90 | 0.06 | 0.03 | 0.01 | 0.10 |
| +3 | 0.85 | 0.10 | 0.04 | 0.01 | 0.15 |
| +4 | 0.80 | 0.14 | 0.05 | 0.01 | 0.20 |

Case-side `any` (0.06, 0.10, 0.15, 0.20) is deliberately just **below** the numbers model's
P(≥1 new case by +k) = 0.072, 0.130, 0.185, 0.236, because a single imported-and-isolated case is a
borderline "substantial change in dynamics". One hazard parameter, two views.

Uganda deaths: `any` = **0.03, 0.05, 0.07, 0.09** (continued_trend 0.97/0.95/0.93/0.91; reaccel
0.01/0.03/0.04/0.06; plateau 0.01/0.01/0.02/0.02; peak_decline 0.01 throughout). All ≤ the case-side
value ✔, and set a little above the pure product P(≥1 case) × P(death|case) = 0.018/0.033/0.046/0.059
to allow for a death hidden by the 49-day-stale feed.

These series are point-in-time, not cumulative, so they need not be monotone. Here DRC `plateau` and
`reacceleration` both fall with horizon while `continued_trend` is flat and `peak_decline` rises —
mass migrating from "flat or up" toward "falling" as the horizon lengthens, which the endpoint
definition permits.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` and 5 are
   `local_cases` — cross-border spread from DRC has already happened, repeatedly, and produced onward
   generations. P(onward | importation) is demonstrably not small (5/15 = 0.33 at national level).
2. *Base rate (in-repo):* across 17.3 weeks (2026-05-14 → 2026-09-12 = 121 days) in which DRC reached
   7200 confirmed cases, **exactly one** country outside DRC recorded a case (Uganda), all of those
   importations in the first ~6 weeks (last Uganda case 2026-06-21). **Zero of the nine current
   neighbours has recorded a case in ~17 weeks.** A strong and strengthening empirical brake.
3. *Force of infection (in-repo):* DRC weekly incidence is **~588** (w/e 09-13 est), versus the 574
   assumed by the prior run (ratio 588/574 = **1.024**); §3.1 says the plateau is real transmission
   (deaths followed) rather than backlog, and §4 raises the +1 plateau-or-up mass from 0.56 to
   **0.60**. Every per-neighbour +4 importation probability is therefore scaled **×1.02** from the
   2026-09-08 run — a smaller uplift than last run's ×1.06, because the incidence ratio is only 1.024
   and a further zero week has accrued for all nine neighbours (evidence 2). (Rwanda 0.082 → 0.084,
   South Sudan 0.071 → 0.072, ANY 0.318 → 0.323.)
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
669, 1258, 1835, 2392 → fractions 669/2392 = **0.2797**, 1258/2392 = **0.5259**, 1835/2392 =
**0.7671**, **1.0000**). This makes the spillover CSV a mechanical function of the numbers CSV.

| neighbour | rationale (structural prior where noted) | imported +4 | local f_max |
|---|---|---|---|
| Rwanda | direct eastern-DRC border, densest formal cross-border traffic; strong response capacity partly offsets | 0.084 | 0.25 |
| South Sudan | borders NE DRC and N Uganda; weak surveillance, high informal movement | 0.072 | 0.45 |
| Burundi | South Kivu border, dense movement | 0.054 | 0.35 |
| Kenya | no DRC land border; exposure via the Uganda corridor + regional transit hub; strong detection | 0.041 | 0.25 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.036 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.026 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.026 | 0.32 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.023 | 0.30 |
| Angola | south-western DRC border, farthest | 0.018 | 0.30 |

Σ p_i at +4 = 0.084+0.072+0.054+0.041+0.036+0.026+0.026+0.023+0.018 = **0.380**.

`ANY_NEIGHBOUR` imported = 1 − ∏(1−p_i), computed exactly from the rounded per-neighbour values:
- +1: 0.977×0.980×0.985×0.989×0.990×0.993×0.993×0.994×0.995 = 0.900543 → **0.099**
- +2: 0.956×0.962×0.972×0.978×0.981×0.986×0.986×0.988×0.991 = 0.816379 → **0.184**
- +3: 0.936×0.945×0.959×0.969×0.972×0.980×0.980×0.982×0.986 = 0.742945 → **0.257**
- +4: 0.916×0.928×0.946×0.959×0.964×0.974×0.974×0.977×0.982 = 0.676634 → **0.323**
Bounds `max_i p ≤ ANY ≤ Σ_i p` hold at every horizon: +1 0.023 ≤ 0.099 ≤ 0.104;
+2 0.044 ≤ 0.184 ≤ 0.200; +3 0.064 ≤ 0.257 ≤ 0.291; +4 0.084 ≤ 0.323 ≤ 0.380 ✔.

`local_transmission` = imported × f_max × lag_k, where f_max is the structural-prior
P(onward | imported) capacity ranking above and lag_k = (0.45, 0.68, 0.86, 1.00) accounts for the
~1–2 week delay to a second generation. Worked examples: South Sudan +2 = 0.038 × 0.45 × 0.68 =
0.01163 → 0.012; Rwanda +4 = 0.084 × 0.25 × 1.00 = 0.021; Angola +1 = 0.005 × 0.30 × 0.45 =
0.00068 → 0.001 (floored at 0.001 to stay interior).
`ANY_NEIGHBOUR` local by the same product formula on the rounded locals:
- +1: Σ = 0.016, ∏(1−p) = 0.984109 → **0.016** (bound 0.004 ≤ 0.016 ≤ 0.016 ✔)
- +2: Σ = 0.046, ∏(1−p) = 0.954696 → **0.045** (0.012 ≤ 0.045 ≤ 0.046 ✔)
- +3: Σ = 0.085, ∏(1−p) = 0.918031 → **0.082** (0.021 ≤ 0.082 ≤ 0.085 ✔)
- +4: Σ = 0.127, ∏(1−p) = 0.879671 → **0.120** (0.032 ≤ 0.120 ≤ 0.127 ✔)
`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no
probability is 0.000 or 1.000 (minimum 0.001, maximum 0.323).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-09-12, no horizons)

**Signal 1 — observed-vs-expected CFR: last run's improvement signal has stalled and partly reversed.**
Reported confirmed CFR = 3475/7200 = **48.26%**, up from 48.08% at 09-05 — last run's first-ever
downtick has reverted, leaving the cumulative CFR flat in a 48.1–48.4% band. On the resolved cohort
3398/(3398 + 1671) = **67.04%** (09-10), improving only ~1 pp in a fortnight (68.08% on 08-30).
Marginal same-interval: 0.573 → 0.536 → 0.523 → **0.471** → **0.498 (09-13 est)** — the three-week
fall stopped and gave back roughly half. Robust two-week marginal 569/1174 = **0.485**. The only
in-repo counterfactual for a well-ascertained, early-treated BDBV cohort is Uganda: 2/20 = **10%**
(18/20 recovered, all cases detected via screening/contact tracing, **3525 tests for 20 confirmed =
176 tests per case**). The DRC-vs-Uganda gap (0.48 vs 0.10) cannot plausibly be all care quality — a
large part is still selective confirmation of severe/fatal presentations. Crucially, the mechanism
last run read as *ascertainment broadening* (falling CFR while cases rose) no longer holds: deaths
rose 13.6% on rolling-7 against cases at 5.9%, so the two channels moved **together**, not apart.
**Neutral-to-mildly-adverse; no further upward revision of the case reporting rate is warranted.**

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths not
confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and remains in `missing_columns` for every subsequent INSP fallback including 2026-09-11
and 2026-09-12 — the suspected-death channel has now been invisible for **nine weeks (63 days)**.
Unchanged and adverse.

**Signal 3 — testing / lab backlog: still unobservable, now 38 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**; the
mirror's `latest_date` for that column is 2026-08-04 (13393). Ratio to cumulative confirmations
14673/7200 = **2.04:1** (was 2.22:1) — but the numerator is 38 days stale while the denominator grew
9.0% in a week, so the apparent improvement is an artefact of the frozen numerator and **cannot be
read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: the relief has stabilised, not continued.**
`national_suspected_cases_in_isolation` calendar-week means: 791.14 (w/e 08-23) → 789.86 (08-30) →
813.43 (09-06) → **826.5 (09-13, 4 of 7 days)**. Suspects held **per unit of weekly confirmed
incidence**: 1.405 → 1.531 → **1.388** → **1.406** — flat at 1.39–1.41 for two weeks after the 08-30
spike. Last run's −8% drawdown is not continuing. Neutral.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap. Unchanged.

**Signal 6 — publication-pipeline stability: core stable, auxiliaries degraded.** Cases and deaths are
clean and monotone across **21 consecutive days** (08-23 → 09-12) with mirror corroboration to 09-10.
But `recovered` and `in_isolation` are blank on 09-11 and 09-12, and the 09-12 grid produced
`national_cumulative_recovered_cases` = "7" (a mis-read; 1671 two days earlier), the only repair this
run. Mildly adverse for the auxiliary channels, neutral for the forecast target.

**Triangulation → one reporting-rate distribution per country × metric.** Last run revised DRC up
(cases 0.435 → 0.455, deaths 0.605 → 0.615) on Signals 1, 4 and 6. This run every one of those three
has stalled or partly reversed, while Signals 2, 3 and 5 remain unchanged-adverse. The correct
response is to **hold, not extend, the revision**, with bands unchanged and wide.
- **DRC cases:** reporting_rate median **0.455** (unchanged), 50% 0.370–0.555, 90% 0.270–0.685 →
  underreporting_rate 0.545 (0.445–0.630; 0.315–0.730), underreporting_factor 1/0.455 = **2.20**
  (50% 1.80–2.70; 90% 1.46–3.70).
- **DRC deaths:** better ascertained than cases (fatal cases are conspicuous, post-mortem swabbing
  exists, and Signal 2 shows they are eventually retro-confirmed): reporting_rate median **0.615**
  (unchanged) (0.525–0.710; 0.405–0.825) → underreporting_rate 0.385 (0.290–0.475; 0.175–0.595),
  factor **1.63** (1.41–1.90; 1.21–2.47). The ninth consecutive week with the suspected-death channel
  dark argues for a cut, but it is priced in the (unchanged, very wide) 90% band rather than the
  median, because the observed death channel just demonstrated it can absorb a 13.6% jump without a
  batch artefact.
  Implied true CFR = 0.4826 × (0.455/0.615) = 0.4826 × 0.73984 = **0.3571 → 35.7%**. Prior runs
  35.6%, 34.6%, 34.8% — **stable within 1.1 pp across four runs** ✔ and within 0.1 pp of last run,
  confirming the hold is internally consistent. ~36% for BDBV with saturated care sits sensibly
  between Uganda's well-managed 10% and the reported confirmed-cohort 48.3%/67.0%. This is the
  quantitative link to the CFR path in §3.1.
- **Uganda cases:** reporting_rate median **0.810** (was 0.820) (0.730–0.885; 0.580–0.935) →
  underreporting_rate 0.190, factor **1.23** (1.13–1.37; 1.07–1.72). Nudged *down* again despite the
  extra zero week and 176 tests per confirmed case, because the dashboard has now not refreshed for
  **49 days**: an unrecognised community chain outside the traced network would be invisible for
  longer than at any prior run. The residual undercount reflects that possibility, not missed
  contacts (0 active contacts, 98.8% completion).
- **Uganda deaths:** reporting_rate median **0.900** (was 0.905) (0.850–0.942; 0.720–0.970) →
  underreporting_rate 0.100 (0.058–0.150; 0.030–0.280), factor **1.11** (1.06–1.18; 1.03–1.39).

"Uganda ≤ DRC" is read as **Uganda's underreporting ≤ DRC's underreporting** (equivalently Uganda's
reporting_rate ≥ DRC's). This is the only reading consistent with the data: 0 active contacts, 98.8%
contact follow-up completion, 98.3% alert verification, 176 tests per confirmed case, 20/20 outcomes
resolved and 5465 travellers screened, versus DRC's ≥14673-deep investigation queue, absent
contact-tracing metrics and record suspect-isolation occupancy. Holds: 0.190 < 0.545 and
0.100 < 0.385 ✔.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r, hi50_u = 1 − lo50_r, etc.);
`underreporting_factor` quantiles are the inverted-and-mirrored ones (lo50_f = 1/hi50_r,
hi90_f = 1/lo90_r, etc.). Spot checks: 1 − 0.555 = 0.445 ✔; 1 − 0.270 = 0.730 ✔; 1/0.555 = 1.802 →
1.80; 1/0.370 = 2.703 → 2.70; 1/0.685 = 1.460 → 1.46; 1/0.270 = 3.704 → 3.70; 1/0.615 = 1.626 →
1.63; 1/0.810 = 1.235 → 1.23; 1/0.885 = 1.130 → 1.13; 1/0.580 = 1.724 → 1.72; 1/0.900 = 1.111 →
1.11; 1/0.720 = 1.389 → 1.39. No reporting_rate reaches 1.000 (maximum 0.970).

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-09-13)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ (and ≥) the §6 `underreporting_rate` for the same country/metric, the small
excess being backfill that lands after +4.

**Structural note — the truncation is symmetric across metrics again.** The cohort week is
Mon 2026-09-07 → Sun 2026-09-13. Data ends Saturday 2026-09-12, so **6 of 7 days are observed for
both cases and deaths** and the week-*ending* Sunday is unpublished for both. Three components
remain: a 1-day calendar gap, ordinary notification/confirmation delay, and an allowance for pipeline
instability (now concentrated in the auxiliary columns, §6 Signal 6).

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 09-06) had R_now = 504 of a
now-published calendar-complete **586**, i.e. **14.0%** of the week was missing purely from the 1-day
gap plus Sunday-factor error; the estimated calendar-complete value (574) was **2.0% low**. For
deaths, R_now = 225 of a published **276** → **18.5%** missing, estimate (263) **4.7% low**. Both
errors were downward and both metrics' truncation was larger than the pure calendar share (1/7 =
14.3%) would suggest for deaths — consistent with the death channel carrying the bigger
retrospective component, exactly as the asymmetric R_ever multipliers assume.

**DRC delay shape (from the data), and what did *not* happen this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean
  days ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈ 197 retrospective
  deaths ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally
  *larger* for deaths than for cases — the asymmetry carried below.
- **New this run: zero retrospective restatement.** Every Sunday cumulative published before the last
  snapshot is byte-identical in this one (08-16 5021/2378; 08-23 5584/2680; 08-30 6100/2950; 09-05
  6604/3175), and `outdated_INSP_reports.csv` is unchanged at 3 supersessions. Because the INSP
  series is cumulative **by report date**, a case with onset in week W that is confirmed in week W+1
  increments W+1's cumulative rather than restating W's — so the occurrence-date late attribution is
  structurally invisible here and must be sized indirectly (below). What the absence of restatements
  *does* establish is that the post-publication tail is thin, which is why the `still_unreported_+4`
  tails above the permanent floor are held small rather than widened.
- Indirect sizing of the occurrence-date component: ~826 suspects are held in isolation at any time
  against ~84 confirmations/day — roughly **10 days' worth** of confirmations sitting unresolved, of
  which a minority convert. Combined with the 07-22 precedent this supports keeping `R_ever` for
  cases at ~1.20 and for deaths at ~1.30, unchanged from last run.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 7200 − 6686 = **514** (6 of 7 days).
- Calendar-complete estimate = 514 + Sunday at the case factor 0.88 → 6.12m = 514 → m = 83.99,
  Sunday = 73.9 → **588**.
- R_ever (eventual reported for that week, on an occurrence basis) = 588 × **1.20** = 705.6 →
  **706**. Held at 1.20: the pipeline's core columns are clean across 21 days, the
  suspects-per-confirmation ratio is flat (no accumulating confirmable backlog), and the cohort week's
  case column is internally smooth (increments 71, 86, 99, 80, 91, 87; max/mean = 1.16, no batch) —
  but the 07-22 batch precedent (×1.53) has not been retired and the investigation queue is 38 days
  dark, so it stays well above 1.00.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 706 / 0.455 = 1551.6 →
  **1552**.
- `unreported_this_week` = 1 − R_now/T = 1 − 514/1552 = 1 − 0.33119 = 0.66881 → adopted **0.669**
  (last run 0.667 — essentially unchanged, as the structure of the truncation is identical).
- Permanent shortfall = 1 − 0.455 = 0.545 (= §6's underreporting_rate).
  `still_unreported_+4` = **0.560** (0.015 above the permanent floor = the post-+4 tail; held,
  supported by the zero observed restatements).
- Total recoverable within 4 weeks = 0.669 − 0.560 = **0.109**.
- Split, front-loaded because the demonstrated backfill latency is ~1 week: 52/26/14/8% →
  **0.057, 0.028, 0.015, 0.009** (sum 0.109).
- Recursion: 0.669 − 0.057 = 0.612 → −0.028 = 0.584 → −0.015 = 0.569 → −0.009 = **0.560** ✔
  (≥ 0.545 ✔).

**DRC deaths arithmetic.**
- R_now = 3475 − 3226 = **249** (6 of 7 days).
- Calendar-complete = 249 + Sunday at the death factor 1.05 × 41.85 = 249 + 43.9 = 292.9 → **293**.
- R_ever = 293 × **1.30** = 380.9 → **381** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry above and the nine-week blackout of the suspected-death channel).
- T = 381 / 0.615 = 619.5 → **620**.
- `unreported_this_week` = 1 − 249/620 = 1 − 0.40161 = 0.59839 → adopted **0.598** (last run 0.595).
- Permanent shortfall = 1 − 0.615 = 0.385; `still_unreported_+4` = **0.402** (tail 0.017, held).
- Recoverable = 0.598 − 0.402 = **0.196** (still larger than for cases, the correct asymmetry: the
  death channel carries the bigger retrospective-confirmation component, and the realised 09-06
  truncation was 18.5% for deaths vs 14.0% for cases).
- Split 50/27/14/9% → **0.098, 0.053, 0.027, 0.018** (sum 0.196).
- Recursion: 0.598 − 0.098 = 0.500 → −0.053 = 0.447 → −0.027 = 0.420 → −0.018 = **0.402** ✔
  (≥ 0.385 ✔).

**Uganda.** The dominant truncation is *reporting cadence*, not ascertainment. The dashboard is
as-of 2026-07-28 with `dashboard_updated_relative` = **"Updated 49 days ago"**, and the case series
still ends 2026-07-28 at 66 rows — so **0 of the 7 cohort-week days (09-07 → 09-13) are observed**,
and the feed has demonstrably stalled for seven weeks. A Uganda case occurring in that window
would appear nowhere in the repo. Uganda therefore has a **high recoverable fraction and a low
permanent fraction** — the mirror image of DRC.
- Cases: `unreported_this_week` = **0.893** (progression 0.800 → 0.820 → 0.850 → 0.865 → 0.875 →
  0.885 → 0.893 as staleness grew 7 → 10 → 21 → 28 → 35 → 42 → 49 days). Permanent shortfall = 0.190;
  `still_unreported_+4` = **0.225** (tail 0.035, up from 0.030 — a seventh stalled week makes a
  refresh within four weeks materially less certain). Recoverable = 0.893 − 0.225 = **0.668**, split
  37/28/21/14% → **0.247, 0.187, 0.140, 0.094** (sum 0.668). The front-load share is cut again
  (45 → 43 → 41 → 39 → 37%) for the same reason.
  Recursion: 0.893 − 0.247 = 0.646 → −0.187 = 0.459 → −0.140 = 0.319 → −0.094 = **0.225** ✔
  (≥ 0.190 ✔).
- Deaths: `unreported_this_week` = **0.897** (marginally above cases: a death in a stalled feed is
  equally invisible, and Uganda publishes no separate mortality channel). Permanent = 0.100;
  `still_unreported_+4` = **0.135** (tail 0.035). Recoverable = 0.762, split 39/28/20/13% →
  **0.297, 0.213, 0.152, 0.100** (sum 0.762).
  Recursion: 0.897 − 0.297 = 0.600 → −0.213 = 0.387 → −0.152 = 0.235 → −0.100 = **0.135** ✔
  (≥ 0.100 ✔).

All `still_unreported_fraction` medians are non-increasing in the horizon (DRC cases
0.612 > 0.584 > 0.569 > 0.560; DRC deaths 0.500 > 0.447 > 0.420 > 0.402; Uganda cases
0.646 > 0.459 > 0.319 > 0.225; Uganda deaths 0.600 > 0.387 > 0.235 > 0.135), and so are every one of
the lo90/lo50/hi50/hi90 series; all fractions lie in [0, 1]; the identity
`unreported_this_week = Σ late_report_+k + still_unreported_+4` holds exactly at the median for all
four country × metric combinations. `horizon_week_ending` values (09-20, 09-27, 10-04, 10-11) are
identical to the numbers/turning-points/spread `horizon_date` values ✔.

---

## 8. Cross-deliverable coherence (the point of the combined pass)

1. **Numbers ↔ turning points.** The numbers median is a **near-flat glide** (weekly level 588 → 595
   → 589 → 577 → 557, net −5.3%), so the turning-point bins are re-based accordingly and the mass
   moves *up* again: `plateau` is the largest bin at +1 (0.38) and `reacceleration` rises 0.20 →
   **0.22** at +1 and 0.14 → **0.18** at +4, while `peak_decline` at +4 is cut 0.26 → **0.21**. This
   is the direct consequence of two consecutive weeks at ~586–588, a +2.6%/week 4-week slope, an Rt
   proxy of 1.02–1.05, and — decisively — deaths turning up 13.6% on rolling-7. The explicit
   four-scenario mixture in §3.1 reproduces the adopted medians from exactly those weights: mixture
   means/medians of 593.2/591.2 (+1), 581.6/581.7 (+2), 565.5/570.0 (+3), 554.4/556.5 (+4) against
   adopted 595 / 589 / 577 / 557 — agreement to within 0.1–1.3%, the residual being the open-ended
   `reacceleration` tail. `plateau + peak_decline` is 0.48 at +1 and 0.51 at +4 — meaningful, as a
   flattening median requires, but not dominant, as a still-plateauing series requires. Uganda:
   numbers P(≥1 new case by +k) = 0.072/0.130/0.185/0.236 and turning-point case `any` =
   0.06/0.10/0.15/0.20 come from the same weekly hazard 0.065, the latter shaded down because a
   single isolated importation is a borderline regime change.
2. **Numbers ↔ underreporting.** DRC's reporting rates are **held** (cases 0.455, deaths 0.615)
   because the three signals that drove last run's upward revision have stalled or reversed
   (§6 Signals 1, 4, 6), and the numbers intervals are held **just as wide**: the +4 case 90% band
   spans [1440, 3570] = [−39.8%, +49.2%] (last run [−41.0%, +50.0%]). The case-vs-death ascertainment
   gap (0.455 vs 0.615, ratio 0.740) is exactly what makes the reported CFR of 48.26% imply a true
   CFR of **35.7%** — within 0.1 pp of last run and within 1.1 pp of the last four runs, confirming
   the hold is mutually consistent — and the forecast marginal CFR path (0.502 → 0.499) sits inside
   the observed same-interval range 0.471–0.573, just above the latest observation (0.498) and above
   the two-week robust estimate (0.485), i.e. it extrapolates the *observed* CFR reversal rather than
   the discarded decline. The retirement of the backlog-conversion story (§3.1a) is what allows the
   case median to be raised toward the observed level (85.0/day vs 82.0 last run) *without* also
   raising the case reporting rate: the extra cases are new transmission, not newly-surfaced old
   cases, so they change the level but not the ascertainment fraction.
3. **Late-reporting ↔ underreporting.** `still_unreported_+4` ≥ `underreporting_rate` in all four
   country × metric pairs, by a deliberately small tail: DRC cases 0.560 vs 0.545 (+0.015); DRC
   deaths 0.402 vs 0.385 (+0.017); Uganda cases 0.225 vs 0.190 (+0.035); Uganda deaths 0.135 vs 0.100
   (+0.035). Same order of magnitude throughout, and the recoverable backfill (0.109 / 0.196 /
   0.668 / 0.762) is **not** double-counted as permanent undercount — it is defined as the difference
   between the truncation-inflated `unreported_this_week` and the permanent floor from §6. The DRC
   tails are held at last run's (already cut) levels for a concrete, auditable reason: **zero
   retrospective restatements occurred this week** across every previously published Sunday, so the
   post-+4 residual of the publication channel remains demonstrably thin. The Uganda tails were
   raised again (0.030 → 0.035 for both metrics) for the opposite reason: a seventh stalled week.
4. **Late-reporting ↔ numbers.** The truncation is symmetric this week (6 of 7 days for both metrics),
   and both metrics' +1 bands are correspondingly and symmetrically wide: cases +1 90% = [485, 890] =
   −27.5%/+33.0%, deaths +1 90% = [245, 445] = −27.1%/+32.4%. **None** of the +1 window is observed,
   so no part of the band is banked. The lesson from the realised cohort is written directly into the
   completion: last run's Sunday factors were both too low (realised 0.980 for cases, 1.293 for
   deaths), so they are revised to 0.88 / 1.05, which is why the completed w/e 09-13 is 588 / 293
   rather than the ~578 / ~279 the old factors would have produced. There is no recent *dip* to read
   cautiously this week — the caution runs the other way: the realised rebound is now read as real
   (deaths followed it), so the case median is raised toward the observed level rather than glided
   down. Uganda's very large `unreported_this_week` (0.893/0.897) is the direct justification for
   holding cum-case hi90 at 22 at +1 and 23 at +3 (one above the strict quantile) and new-death hi90
   at 1 at every horizon, even while the importation hazard was trimmed from 0.068 to 0.065/week.
5. **Spillover ↔ the rest.** Same affected set (DRC; Uganda), same anchor (2026-09-12), same horizon
   dates (09-20, 09-27, 10-04, 10-11), same `days_from_anchor` (8, 15, 22, 29). The +1…+3 scaling
   fractions (0.2797, 0.5259, 0.7671) are the numbers CSV's own cumulative case increments divided by
   the +4 increment, so a change in §3.1 propagates mechanically. The **×1.02 uplift** on every +4
   importation probability is the direct consequence of §3.1's realised incidence coming in above the
   assumed level (586 vs 574; ~588 now, ratio 1.024) and §4's further shift of mass toward
   plateau-or-up (0.56 → 0.60 at +1) — damped well below last run's ×1.06 because a further zero week
   accrued for all nine neighbours (now ~17 weeks with zero neighbour cases) and the screening/alert
   apparatus is unchanged. Uganda's own re-importation hazard in §3.2 moved the other way
   (0.068 → 0.065) *only* because its 12-week zero record dominates its own Jeffreys base; the two are
   the same exposure parameter viewed from a country with 12 weeks of its own evidence versus nine
   countries with none. The eastern-border neighbours (Rwanda 0.084, South Sudan 0.072, Burundi
   0.054) remain the highest, and every per-neighbour 4-week probability stays below 0.09.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16
(640 cases / 367 deaths), troughed at 516 in the week to 08-30, rebounded to a published **586** in
the week to 09-06 and has held at **~588** in the week to 09-13 (6 of 7 days observed, no batch
artefact) — and the decisive new evidence is that **deaths have now followed the rebound up**
(270 → 276 → ~293; rolling-7 death rate +13.6% against cases +5.9%), which retires last run's
backlog-conversion explanation and puts the Rt proxy at 1.02–1.05; the four-week central path is
therefore a **high plateau with only a very gentle glide** to ~557 cases/week, adding ~2392 cases and
~1197 deaths to reach ~9592 / ~4672 by 2026-10-11, with `plateau` the largest turning-point bin at +1
(0.38) and `reacceleration` lifted to 0.22; the cumulative CFR has reverted upward (48.08% → 48.26%)
and the marginal CFR path is held flat at ~0.50, so DRC reporting rates are **held** at 0.455 (cases)
and 0.615 (deaths) — a true epidemic ~2.20× the reported one with a true CFR near 35.7%, within
0.1 pp of last run — with the current week ~67% unreported for cases and ~60% for deaths (both 6 of
7 days observed), Uganda now 83 days case-free but with a 49-day-stale feed, and the four-week chance
that at least one of the nine neighbours records an imported case at ~32%.
