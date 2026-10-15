# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-09-22

One shared frame, five reconciled deliverables. Every figure is derived by hand from the in-repo
files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits) are explicitly flagged as
**structural priors**.

**Headline change vs the 2026-09-15 prior: the plateau has broken downward, in both channels at
once.** The week to 2026-09-13 was published in full at **572 confirmed cases / 284 confirmed
deaths** — *below* last run's Sunday-completed estimates of 588 / 293 (−2.8% / −3.2%). The current
cohort week (w/e 09-20, 5 of 7 days observed) completes to **~486 cases / ~234 deaths**. The weekly
case level therefore reads 640 (peak, w/e 08-16) → 563 → 516 → 586 → 572 → **~486**: a −15.0%
week-on-week fall that takes the level **24% below the August peak and 6% below the 08-30 trough**,
i.e. to the lowest weekly incidence since the week ending 2026-08-02 (540). The decisive point is
that **the death channel fell with it, not after it**: weekly deaths went 367 → 302 → 270 → 276 →
284 → **~234** (−17.6%), and the anchor-aligned rolling 7-day death rate dropped **43.29 →
34.14/day (−21.1%)** against a case rate that fell 84.43 → 71.57/day (−15.2%). Last run argued that
the September rebound was real transmission because deaths had followed it up; by exactly the same
test, this week's fall is real too. The adopted median is therefore a **moderate sustained decline**
(net −11.1% at +4) rather than last run's near-flat glide; `peak_decline` is lifted from 0.10 to
**0.18** at +1 and from 0.21 to **0.28** at +4, and `continued_trend` — whose meaning is re-based
again, to "a moderate decline persists" — becomes the largest bin at every horizon.

**Prior-run calibration check (both metrics badly over-forecast — the mirror image of last run).**
The 2026-09-15 forecast's +1 (w/e 2026-09-20, 8-day window 09-13→09-20, anchor 09-12 = 7200/3475)
medians were **669** new cases → cumulative 7869, 50% [7790, 7955], 90% [7685, 8090]; and **336** new
deaths → cumulative 3811, 50% [3770, 3855], 90% [3720, 3920]
(`forecasts/all/numbers/2026-09-15.csv`). Realised: cases(09-18) = **7614** after 6 of the 8 days →
increment 414; adding the weekend completion of §3.1 (130) gives **≈544** against a median of 669,
i.e. the median was **23.0% too high** and the realisation sits between `lo90` (485) and `lo50` (590),
around the 17th percentile. Deaths(09-18) = **3676** → increment 201; + weekend 68 = **≈269** against
336, i.e. **24.9% too high**, again between `lo90` (245) and `lo50` (295).
**The last three runs have now gone: over-forecast, under-forecast, over-forecast.** The operational
lesson written into this run: the series oscillates at roughly two-week period, so neither a single
rebound week nor a single collapse week should be extrapolated at full strength. The adopted +1
median is deliberately set **flat** on the (already low) cohort-week level rather than continuing the
−15% slide, and only from +2 onward does the median glide down at ~−3.5%/week.

**Last run's Sunday-completion method over-shot by 3%, for a traceable reason.** It estimated
w/e 09-13 at 588 cases (published **572**, +2.8%) and 293 deaths (published **284**, +3.2%). Both
errors came from the adopted Sunday day-of-week factors being too high (0.88 for cases, 1.05 for
deaths); the realised 09-13 Sunday factors were **0.710** and **0.863**. The factor set is
re-estimated below from the full five-week history including 09-13 (cases Sat 1.03 / Sun 0.84;
deaths Sat 1.02 / Sun 1.01).

**No retrospective restatement occurred this week either.** Every cumulative published before the
last snapshot is unchanged in this one (08-16 5021/2378; 08-23 5584/2680; 08-30 6100/2950; 09-05
6604/3175; 09-06 6686/3226; 09-11 7113/3437; 09-12 7200/3475). `outdated_INSP_reports.csv` is
unchanged at 3 logged supersessions (newest moved 2026-07-28). Second consecutive zero-restatement
week.

**The one counterweight that stops this being a clean "decline" story.** The suspect-isolation pool
is at a **series high** (938 on 09-14; 3-day mean 924.3 for the cohort week) while weekly
confirmations fell 15%. Suspects held per unit of weekly confirmed incidence therefore jumped
**1.388 → 1.472 → 1.902** over the last three weeks — a stock is accumulating, not converting. That
is the concrete, in-repo reason why `reacceleration` is only trimmed to 0.20 (not cut hard), why the
+1 median is flat rather than falling, why the right tails stay open-ended, and why the DRC case
reporting rate is **not** raised (§6 Signal 4).

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-09-18** (120 dated rows). Cases and deaths are present and monotone for **27 consecutive days** (08-23 → 09-18). Auxiliaries remain patchy at the tail: `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` are blank on 09-11, 09-12, 09-17 and 09-18, but **populated again on 09-13 → 09-16** (recovered 1726/1753/1776/1798; isolation 905/938/930/905) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-09-16** with `latest_value` cases **7475**, deaths **3605**, recovered **1798**, in-isolation **905** — matching the CSV's 09-16 row exactly. `insp_fallback` for **2026-09-18** (SitRep n°127, `insp.cd/sitrep-n127-mvebdb-18-09-2026/`) gives cases **7614**, deaths **3676**; `insp_gap_fallbacks` add **2026-09-17** (SitRep n°126: 7541 / 3639) and **2026-09-14** (SitRep n°123: 7345 / 3545, isolation 938, recovered 1753). The 09-17 fallback again reports `national_cumulative_recovered_cases` = "**7**" — the same grid mis-read as 09-12 (recovered was 1798 the day before), which the combined CSV correctly leaves blank: **the only data repair needed this run**. `national_cumulative_suspected_cases` and `..._under_investigation` still stale at **2026-08-04** (270; 13393); `national_cumulative_suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative 20; last non-zero day 2026-06-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, inbound 2105 / outbound 1714, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 56 days ago"** (was 49 last run), `case_series_end` 2026-07-28, `case_series_rows` 66, `latest_total_persons_tested` 3525 → the Uganda feed has now not refreshed for **eight weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and their mean daily passengers — Kamango/Busunga **1308**, Mutwanga/Mpondwe **1047**, Mahagi/Goli **593**, Aru/Vurra **566**, Ariwara/Odramacaku **448**, Boga/Ntoroko Main **264**, Binza/Busanza **131**; total **4357/day**, all in **Ituri (4 PoEs) and Nord Kivu (3)**. `flowminder_short_trips`: the observed cohort origin zones are **Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri)** and **Beni, Butembo, Katwa (Nord-Kivu)**. Used in §5 to ground the corridor read; the mobility snapshot is itself unchanged since `checked_at` 2026-07-27 |
| `data/processed/outdated_INSP_reports.csv` | 3 logged SitRep supersessions (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), newest moved 2026-07-28, **unchanged** |
| `reasoning/2026-09-15_all-forecast.md` | Prior companion, used as a prior and a calibration check, not copied |
| `forecasts/all/numbers/2026-09-15.csv` | Prior +1 quantiles, scored against the realised 09-18 observation (headline above) |
| `forecasts/all/underreporting/2026-09-15.csv`, `.../spread/2026-09-15.csv`, `.../future_underreporting/2026-09-15.csv`, `.../turning_points/2026-09-15.csv` | Prior nowcast levels, per-neighbour +4 importation probabilities, backfill splits and regime weights — the base this run rescales |

**Basis for all case/death forecasts: reported CONFIRMED counts** (DRC
`national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda `cumulative_confirmed_cases` /
`cumulative_deaths`). Suspected counts, isolation occupancy and the investigation backlog are used
only as ascertainment/capacity signals and are never added to the forecast target.

**Authority ordering and disagreements resolved.** INSP SitReps (national MoH/public-health institute)
are the primary source; the GitHub mirror is derived from the same SitReps. The two **agree exactly
wherever both are populated** (mirror `latest_date` 2026-09-16 with cases 7475 / deaths 3605 /
recovered 1798 / isolation 905 = the CSV's 09-16 row). The anchor dates 09-17 and 09-18 exist only in
the INSP channel (SitReps n°126 and n°127), i.e. they come from the **more authoritative** source and
are accepted. The single conflict is intra-INSP: the 09-17 grid's "recovered = 7", rejected on
monotonicity grounds (1798 the day before) and left blank — it does not touch the forecast target.
The `github_parser_conflicts` block's uniform `github_retained` resolution and the two
`insp_parser_preferred_overrides` (2026-08-08, 2026-08-25) are inherited unchanged. There are no WHO
or aggregator series in the repo. Uganda's only source is the MoH dashboard.

### 1.1 Interpolations still required

Only one, and it is far from the forecast window: **2026-06-28 has no row.** Adjacent rows 06-27
(1274 cases / 360 deaths) and 06-29 (1333 / 399) → cases (1274+1333)/2 = **1303.5**, deaths
(360+399)/2 = **379.5**. Nothing in the last twelve weeks requires interpolation. The single
*estimate* in the forecast window is the incomplete week ending Sunday **2026-09-20**, completed from
its five observed days by the day-of-week factors derived in §3.1 — a completion, not a repair.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-09-22** (run context). Date arithmetic: 2024-01-01 was a Monday; 2024 is a
  leap year (366 d) → 2025-01-01 = Wednesday; 2025 has 365 d → **2026-01-01 = Thursday**. 2026 is not
  a leap year; cumulative day counts through July = 212, through August = 243, through September = 273.
  doy(2026-09-22) = 265; (265−1) mod 7 = 264 mod 7 = 5 → Thu+5 = **Tuesday**.
- **Week-ending day = Sunday — verified again.** doy(2026-09-20) = 263; 262 mod 7 = 3 → Thu+3 =
  **Sunday**. doy(2026-09-18) = 261; 260 mod 7 = 1 → **Friday**. doy(2026-09-13) = 256; 255 mod 7 = 3
  → Sunday (published this week at 7258 / 3510). Every Sunday of the INSP series from 05-17 onward
  now carries a usable case *and* death value except 06-28 (no row) and the not-yet-published 09-20.
- **Affected countries = DRC, Uganda.** Uganda's chain is contained but not formally closed in any
  repo file, so it stays in the affected set ("a contained-but-not-closed chain still counts").
  Evidence: last new case **2026-06-21**; 37 consecutive `new_confirmed_cases = 0` days to the feed
  end 2026-07-28; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recovered +
  2 deaths = 20 = all cases resolved; 821/831 contacts completed 21-day follow-up. The nominal 42-day
  clock from 2026-06-21 expired 2026-08-02 and **89 days** have now elapsed (to the anchor; 93 to the
  forecast date), but no repo file records a declaration, so Uganda is retained with a
  further-reduced hazard (§3.2). No medevac-only country appears in the data, so none is excluded on
  that ground.
- `anchor_date` = **2026-09-18** — the latest date carrying reliable cumulative confirmed cases *and*
  deaths (INSP SitRep n°127; corroborated by the mirror up to 09-16 and monotone through 09-18).
  Single shared value across all five CSVs.
  - DRC anchor: **7614 confirmed cases, 3676 confirmed deaths**.
  - Uganda anchor: **20 confirmed cases, 2 deaths**, carried forward from the 2026-07-28 feed end.
    The 52 days of carry-forward uncertainty is priced into Uganda's `unreported_this_week` (§7 — the
    largest values in that CSV) and its `hi90` bands (§3.2), not hidden.
- Horizons = the next four **Sunday** week-endings on/after 2026-09-22. 2026-09-20 falls *before* the
  forecast date and is therefore not a horizon; it is the late-reporting cohort week instead.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +0 | 2026-09-18 (= anchor) | 0 | — | — |
| +1 | 2026-09-27 | 9 | 09-19 → 09-27 | **9 days** |
| +2 | 2026-10-04 | 16 | 09-28 → 10-04 | 7 days |
| +3 | 2026-10-11 | 23 | 10-05 → 10-11 | 7 days |
| +4 | 2026-10-18 | 30 | 10-12 → 10-18 | 7 days |

  Day-of-week checks: doy(09-27) = 270, 269 mod 7 = 3 → Sunday; doy(10-04) = 277, 276 mod 7 = 3;
  doy(10-11) = 284, 283 mod 7 = 3; doy(10-18) = 291, 290 mod 7 = 3. days_from_anchor =
  270−261 = 9, 277−261 = 16, 284−261 = 23, 291−261 = 30.
  Because the anchor (Friday 09-18) is not a week-ending, the **+1 interval is 9 days**: the
  unpublished Saturday 09-19 and Sunday 09-20 (which close the cohort week) plus the full calendar
  week 09-21 → 09-27. **None of the +1 window is observed**, which is priced into a wide +1 band
  (§3.1).
- `current_week_ending` (late-reporting cohort) = **2026-09-20** — the most recent reporting week
  (Mon 2026-09-14 → Sun 2026-09-20). **5 of 7 days are observed for both metrics** (09-14…09-18);
  the two missing days are **Saturday and Sunday**, which together carry ~27% of a case week and
  ~29% of a death week, so the truncation is symmetric in days but slightly heavier for deaths in
  weight. See §7.
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries: **Republic of the
  Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya**,
  plus the `ANY_NEIGHBOUR` aggregate.
- **No BDBV vaccine or therapeutic efficacy is assumed in-window** (nothing in the repo indicates
  any), so no pharmaceutical-driven decline is built into any median. The decline described below is
  attributed to response scale-up, sustained case-management throughput (§3.1d) and the natural
  exhaustion of the initial transmission chains after 18 weeks — all evidenced in the repo.

---

## 3. Deliverable 1 — Numbers

### 3.1 DRC: weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns. Only 06-28 is interpolated (§1.1);
09-20 is completed from five observed days.

**Re-deriving the weekend day-of-week factors.** For each Sunday/Saturday with a clean own-increment,
divide it by the mean daily rate of the week it closes (weekly total / 7).

*Cases — Saturday.* 08-15 102/91.43 = 1.116; 08-22 56/80.43 = 0.696; 08-29 96/73.71 = 1.302;
09-05 82/83.71 = 0.980; 09-12 87/81.71 = 1.065. Five-week mean = 5.159/5 = **1.032**; last four =
4.043/4 = 1.011. **Adopted 1.03.**
*Cases — Sunday.* 08-16 76/91.43 = 0.831; 08-23 70/80.43 = 0.870; 08-30 59/73.71 = 0.800;
09-06 82/83.71 = 0.980; **09-13 58/81.71 = 0.710**. Five-week mean = 4.191/5 = 0.838; last four =
3.360/4 = 0.840. **Adopted 0.84** (was 0.88 — the realised 09-13 factor of 0.710 is exactly why last
run's completion came in 2.8% high).
*Deaths — Saturday.* 08-15 53/52.43 = 1.011; 08-22 36/43.14 = 0.834; 08-29 49/38.57 = 1.270;
09-05 41/39.43 = 1.040; 09-12 38/40.57 = 0.937. Mean = 5.092/5 = **1.018 → adopted 1.02.**
*Deaths — Sunday.* 08-16 53/52.43 = 1.011; 08-23 38/43.14 = 0.881; 08-30 39/38.57 = 1.011;
09-06 51/39.43 = 1.293; **09-13 35/40.57 = 0.863**. Mean = 5.059/5 = **1.012 → adopted 1.01** (was
1.05). The death channel still carries a weekend *surplus* relative to the case channel's Sunday
deficit, because death registration is far less lab-dependent than confirmation.

**Completing the cohort week 2026-09-20.**
- Cases: observed five days 09-14…09-18 sum to 7614 − 7258 = **356** (87, 59, 71, 66, 73).
  With Sat at 1.03 and Sun at 0.84 of the week mean m: 7m = 356 + 1.87m → 5.13m = 356 →
  m = **69.40/day**; Sat = 1.03 × 69.40 = 71.5, Sun = 0.84 × 69.40 = 58.3 → weekend **≈130** →
  **w/e 09-20 ≈ 486 cases**, cases(09-20) ≈ **7744**.
- Deaths: observed five days sum to 3676 − 3510 = **166** (35, 32, 28, 34, 37). With Sat 1.02 and
  Sun 1.01: 7m = 166 + 2.03m → 4.97m = 166 → m = **33.40/day**; Sat 34.1 + Sun 33.7 = weekend
  **≈68** → **w/e 09-20 ≈ 234 deaths**, deaths(09-20) ≈ **3744**.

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
| 2026-09-06 | 6686 | **586** | 3226 | **276** | 0.471 |
| 2026-09-13 | 7258 | **572** (published; est. was 588) | 3510 | **284** (published; est. was 293) | 0.497 |
| 2026-09-20 | 7744\*\* | **486\*\*** | 3744\*\* | **234\*\*** | 0.481 |

\* interpolated (no 06-28 row).  \*\* weekend-completed from five observed days (above).

**Daily arithmetic for the cohort week (the new evidence).**
- Case increments 09-14…09-18: **87, 59, 71, 66, 73**; mean 71.2/day; max/mean = 87/71.2 = **1.222**
  → no batch release (contrast 07-22, where max/mean ≈ 5).
- Death increments 09-14…09-18: **35, 32, 28, 34, 37**; mean 33.2/day; max/mean = 37/33.2 =
  **1.114** — again no batch.
- Monday-to-Friday means by week: 87.4 (w/e 08-23) → 72.2 (08-30) → 84.4 (09-06) → 85.4 (09-13) →
  **71.2 (09-20)**. The series alternates high/low on roughly a two-week period, and the current
  Mon–Fri total (356) is almost identical to that of the 08-30 trough week (361, which completed to
  516). **This is the single strongest argument against extrapolating the −15% week at full
  strength**, and it is why the +1 median is flat.

**Growth — the central finding.**
- Weekly daily case rate: 91.43 (08-16 peak) → 80.43 (08-23) → 73.71 (08-30) → 83.71 (09-06) →
  81.71 (09-13) → **69.40 (09-20 est)**. Week-on-week ratios 0.880, 0.917, 1.136, 0.976, **0.850**.
- Rolling 7-day windows aligned to the anchor (increments on days d1…d2 = cum(d2) − cum(d1−1)):
  08-22…08-28 = 5945 − 5375 = 570 → 81.43/day; 08-29…09-04 = 6522 − 5945 = 577 → 82.43/day;
  09-05…09-11 = 7113 − 6522 = 591 → 84.43/day; **09-12…09-18 = 7614 − 7113 = 501 → 71.57/day**.
  Ratios 1.012, 1.024, **0.848**. Both views agree: a sharp single-week fall.
- **Interpolation-free two-week comparison.** Cases: 09-05→09-18 = (7614 − 6522)/14 = 1092/14 =
  **78.00/day** against 08-22→09-04 = (6522 − 5458)/14 = 1064/14 = **76.00/day**. Ratio 1.0263 over
  two weeks → per week √1.0263 = 1.0131 → **+1.3%/week**. The 14-day view is still slightly *positive*
  because it is dominated by the strong week to 09-13 — the honest statement of the tension.
- **Log-linear regression on the weekly case level.**
  - Four points 516, 586, 572, 486 (x = 0…3): ln y = 6.24611, 6.37332, 6.34914, 6.18621;
    ȳ = 6.288695, x̄ = 1.5; Σ(x−x̄)(y−ȳ) = +0.06388 − 0.04231 + 0.03022 − 0.15373 = **−0.10194**;
    Σ(x−x̄)² = 5.0 → slope **−0.02039/week = −2.0%/week**.
  - Five points 563, 516, 586, 572, 486 (x = 0…4): ȳ = 6.297612, x̄ = 2;
    Σ(x−x̄)(y−ȳ) = −0.07134 + 0.05150 + 0 + 0.05153 − 0.22280 = **−0.19111**; Σ(x−x̄)² = 10 →
    slope **−0.01911/week = −1.9%/week**.
  - Six points 640, 563, 516, 586, 572, 486 (x = 0…5): ȳ = 6.324922, x̄ = 2.5;
    Σ(x−x̄)(y−ȳ) = **−0.60076**; Σ(x−x̄)² = 17.5 → slope **−0.03433/week = −3.4%/week**.
  - Three points 586, 572, 486: slope **−0.09356/week = −9.4%/week** (dominated by the latest fall).
- **Rt proxy** with a ~2-week EVD generation interval, R ≈ exp(2 × weekly log-growth): 4-week slope →
  exp(2 × −0.02039) = **0.960**; 5-week slope → 0.963; 6-week slope → **0.934**; 3-week slope →
  0.829; last week-on-week (486/572 = 0.850) → 0.723; rolling-7 ratio 0.848 → 0.719.
  Adopted read: **Rt ≈ 0.88–0.96 — a genuine decline off the plateau, but sized well above the
  most aggressive single-week estimate** (was 1.02–1.05 last run, ~1.02 two runs ago).
- **Deaths have turned down in step with cases.** Weekly death level 367 → 302 → 270 → 276 → 284 →
  234; ratios 0.823, 0.894, 1.022, 1.029, **0.824**. Rolling 7-day: 08-22…08-28 = 2862 − 2557 = 305
  → 43.57/day; 08-29…09-04 = 3134 − 2862 = 272 → 38.86; 09-05…09-11 = 3437 − 3134 = 303 → 43.29;
  **09-12…09-18 = 3676 − 3437 = 239 → 34.14/day**; ratios 0.892, 1.114, **0.789**.
  Four-point log-linear on 270, 276, 284, 234 = **−0.0401/week (−4.0%)**; five-point on 302, 270,
  276, 284, 234 = **−0.0460/week (−4.6%)**. Adopted death regime: **moderate decline**, and the
  death-side log-slopes are the closest data-anchored estimate of the *sustainable* rate of fall,
  which is why the adopted case path is calibrated near them rather than near −15%.
- Adopted current level: the calendar-complete cohort week, **486 cases / 234 deaths
  (69.40 / 33.40 per day)**. Corroborating case estimates: rolling-7 71.57/day, 5-day Mon–Fri
  71.20/day, last-4-day (7614 − 7345)/4 = 67.25/day, 14-day 78.00/day.

**Interpretation, and the counterweights that shape the bands.**
(a) **The fall is real transmission, not an ascertainment artefact.** The single test last run used
    to validate the rebound — does the death channel follow? — is applied symmetrically here. Deaths
    fell **−17.6%** week-on-week and **−21.1%** on rolling-7, *more* than cases (−15.0% / −15.2%).
    Backlog or testing effects would move cases without moving deaths; they moved together.
(b) **But the isolation pool is at a series high while confirmations fall.**
    `national_suspected_cases_in_isolation` calendar-week means: 813.43 (w/e 09-06, 7 days) → **842.2**
    (w/e 09-13, 5 of 7 days: 813, 833, 823, 837, 905) → **924.3** (w/e 09-20, 3 of 7 days: 938, 930,
    905; 938 on 09-14 is the highest value in the series). Suspects held **per unit of weekly
    confirmed incidence**: 813.43/586 = **1.388** → 842.2/572 = **1.472** → 924.3/486 = **1.902**.
    A stock is accumulating. Either a confirmation bottleneck is developing (in which case part of
    the fall is truncation that will backfill — §7 raises `R_ever`) or suspect-admission criteria have
    broadened. Either reading argues against treating the drop as fully established, and it is the
    concrete basis for the flat +1 median, the open right tail, and holding the case reporting rate.
(c) The investigation queue's last reading (14673 on 08-05) is now **44 days stale**; 14673/7614 =
    **1.93:1** against cumulative confirmations — an apparent improvement on last run's 2.04 that is
    purely an artefact of a frozen numerator. A large releasable pool remains, with the 07-22 batch as
    a demonstrated release mechanism → **upside batch risk that cannot be ruled out or sized**.
(d) **Case-management throughput is high and still flat.** Cumulative recovered: 1383 (08-30) → 1563
    (09-06) → 1726 (09-13) → 1798 (09-16). Weekly rates 180/7 = 25.7/day → 163/7 = **23.3/day**, then
    72/3 = **24.0/day**. Flat at ~24–26/day for a month — it removes any justification for assuming a
    sharply falling marginal CFR.
(e) **Active-case proxy (cases − deaths − recovered) is still rising, but its growth is halving.**
    1897 (09-06), 1953 (09-10), **2022 (09-13)**, 2072 (09-16). Week-on-week 09-06 → 09-13 =
    **+6.6%** (was +7.4%). The arithmetic: 572 new − 284 deaths − 163 recovered = +125 in the week to
    09-13; the projected w/e 09-20 balance is 486 − 234 − ~168 = **+84**, i.e. the pool is close to
    turning over. Consistent with an incidence peak already passed but an epidemic not yet resolving.

**Read adopted:** the reported epidemic **peaked in the week to 2026-08-16 (640), oscillated between
516 and 586 for a month, and has now fallen to ~486 confirmed cases/week (~69/day) with the death
curve falling harder** — a real turn, but one taken at a moderate rather than a headline rate,
because (i) the identical Mon–Fri footprint preceded the 08-30 trough that then rebounded +13.6%,
(ii) the 4- to 6-week log-slopes are only −2.0% to −3.4%/week, and (iii) the suspect pool is
accumulating. No pharmaceutical effect is invoked.

**Central path (cases), built on the four-regime mixture of §4 rather than a free-hand glide.**
Using §4's operational bins on the weekly level and §4's weights, with bin midpoints
(`reacceleration` given a conditional mean well above its lower edge because the bin is open-ended and
the realised 08-30 → 09-06 rebound was +13.6%):
- **+1** bins peak_decline < 437 (mid 400), continued_trend 437–481 (459), plateau 481–515 (498),
  reacceleration > 515 (565), weights 0.18 / 0.32 / 0.30 / 0.20 → mean = 72.0 + 146.9 + 149.4 +
  113.0 = **481.3**; median sits exactly at the 0.18+0.32 = 0.50 boundary = **481**. Adopted **484**
  (+0.6%, the truncated open tail).
- **+2** bins < 403 (360), 403–476 (440), 476–525 (500), > 525 (580), weights 0.23 / 0.33 / 0.26 /
  0.18 → mean **462.4**, median 403 + (0.27/0.33) × 73 = **462.7**; adopted **465** (+0.5%).
- **+3** bins < 374 (330), 374–471 (423), 471–535 (503), > 535 (595), weights 0.26 / 0.33 / 0.24 /
  0.17 → mean **447.3**, median 374 + (0.24/0.33) × 97 = **444.5**; adopted **448** (+0.8%).
- **+4** bins < 345 (300), 345–467 (406), 467–544 (505), > 544 (610), weights 0.28 / 0.33 / 0.23 /
  0.16 → mean **431.7**, median 345 + (0.22/0.33) × 122 = **426.3**; adopted **432** (+1.3%).

Implied calendar-week case levels: 486 (w/e 09-20 est) → **484** → **465** → **448** → **432**;
ratios 0.996, 0.961, 0.963, 0.964. Net change at +4 vs now: 432/486 = **−11.1%**; average
−2.9%/week — between the 4-week slope (−2.0%) and the 6-week slope (−3.4%) and close to the death
channel's −4.0 to −4.6%.

- **+1 (9 days, 09-19 → 09-27).** The unpublished weekend of the cohort week (Sat 71.5 + Sun 58.3 =
  **130**) plus the full calendar week 09-21 → 09-27 at **484**. Total 130 + 484 = **614**.
- +2: **465**; +3: **448**; +4: **432**.
Cumulative cases = anchor + running sum: 7614 + 614 = **8228**; +465 = **8693**; +448 = **9141**;
+432 = **9573**. Sum of the four `new` medians = 614+465+448+432 = **1959** = the +4 cumulative
increment (9573 − 7614) ✔.

**Central path (deaths), built on a data-estimated marginal CFR applied to the case path.**
Observed same-interval marginal reported CFR: 0.498 (w/e 07-26 adj), 0.500 (08-02), 0.525 (08-09),
**0.573 (08-16)**, 0.536 (08-23), 0.523 (08-30), **0.471 (09-06)**, **0.497 (09-13)**,
**0.481 (09-20 est)** — settling in a 0.47–0.50 band. Robust two-week combination
(284 + 234)/(572 + 486) = 518/1058 = **0.4896**; three-week (276+284+234)/(586+572+486) = 794/1644 =
**0.4830**. Lagged cross-checks (deaths week k / cases week k−1): 284/586 = 0.485; 234/572 = 0.409.
On cumulatives deaths(09-18)/cases(09-11) = 3676/7113 = **0.5168** and deaths(09-11)/cases(09-04) =
3437/6522 = **0.5270**. Adopted marginal CFR path **0.487, 0.483, 0.480, 0.478** — anchored on the
three-week mean 0.483 and the two-week robust 0.490, declining only very gently because the
outcome-based CFR is improving only ~0.3 pp/week (below) and recoveries are not accelerating (§3.1d).
- **+1 (9 days):** weekend deaths from the day-of-week completion (Sat 34.1 + Sun 33.7 = **68**) plus
  0.487 × 484 = 235.7 → 68 + 236 = **304**. Implied marginal CFR on the increment 304/614 = **0.495**.
- **+2:** 0.483 × 465 = 224.6 → **225** (CFR 0.484)
- **+3:** 0.480 × 448 = 215.0 → **215** (CFR 0.480)
- **+4:** 0.478 × 432 = 206.5 → **207** (CFR 0.479)
Cumulative deaths: 3676 + 304 = **3980**; +225 = **4205**; +215 = **4420**; +207 = **4627**. Sum of
the four `new` medians = **951** = the +4 increment (4627 − 3676) ✔. Weekly death levels: 234 (now)
→ 236 (w/e 09-27, = 304 − 68) → 225 → 215 → 207; net at +4 = 207/234 = **−11.5%**, within 0.4 pp of
the case net (−11.1%) — the two channels move together, as a stable CFR requires ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 3676/7614 = **48.28%**. Recent history: 48.26%
  (09-12), 3510/7258 = 48.36% (09-13), 3545/7345 = 48.26%, 3577/7404 = 48.31%, 3605/7475 = 48.23%,
  3639/7541 = 48.26%, **48.28%** (09-18). Flat in a 48.2–48.4% band for three weeks.
- Outcome-based (resolved only), at the last date with a recovered value:
  3605/(3605 + 1798) = **66.72%** (09-16), from 67.04% (09-10), 67.36% (09-06), 68.08% (08-30) —
  improving ~0.3 pp/week, i.e. slowly.
- Forecast marginal CFR on the increments: 304/614 = **0.495**; 225/465 = **0.484**; 215/448 =
  **0.480**; 207/432 = **0.479** — all inside the observed same-interval range **0.471–0.573** ✔ and
  straddling the three-week mean 0.483.
- Forecast cumulative CFR path: 3980/8228 = 48.37% → 4205/8693 = 48.37% → 4420/9141 = 48.35% →
  4627/9573 = **48.33%**; essentially flat from the anchor's 48.28%, matching the observed flat
  cumulative CFR ✔.
- **Band corners stay in band.** Marginal CFR on the cumulative increments:
  +1 lo90 205/430 = 0.477, lo50 260/535 = 0.486, hi50 355/705 = 0.504, hi90 425/835 = 0.509;
  +2 lo90 345/715 = 0.483, lo50 445/915 = 0.486, hi50 620/1265 = 0.490, hi90 760/1560 = 0.487;
  +3 lo90 465/955 = 0.487, lo50 615/1265 = 0.486, hi50 890/1830 = 0.486, hi90 1130/2320 = 0.487;
  +4 lo90 565/1160 = 0.487, lo50 770/1580 = 0.487, hi50 1165/2400 = 0.485, hi90 1495/3080 = 0.485 —
  **all inside 0.471–0.573** ✔. Cumulative CFR at the +4 corners: lo90 4241/8774 = 48.34%, lo50
  4446/9194 = 48.36%, hi50 4841/10014 = 48.34%, hi90 5171/10694 = 48.35% ✔.

**Intervals.** Banded on the cumulative **increment**, so cumulative ≥ anchor at every quantile by
construction. Case increment medians 614 / 1079 / 1527 / 1959; death increment medians
304 / 529 / 744 / 951.
- Case increments: +1 50% [535, 705] (−12.9%/+14.8%), 90% [430, 835] (−30.0%/+36.0%);
  +2 50% [915, 1265], 90% [715, 1560]; +3 50% [1265, 1830], 90% [955, 2320];
  +4 50% [1580, 2400] (−19.3%/+22.5%), 90% [1160, 3080] (−40.8%/+57.2%).
- The bands are **wider than last run's at every horizon** (last run's +4 90% was −39.8%/+49.2%),
  for three stated reasons: the level just moved 15% in a single week; the last three runs have
  alternated over-/under-/over-forecast with errors of 15–25%; and the cohort week is truncated by
  two days with an accumulating suspect stock behind it (§7).
- No part of the +1 window is observed (Sat 09-19 onward is entirely future), so the +1 band stays
  wide. The hi90 of 835 corresponds to 92.8/day (+34% on the adopted 69.4) — the level implied if the
  Mon–Fri dip is another oscillation trough *and* a partial backlog release lands (counterweights (b),
  (c)); the lo90 of 430 is 47.8/day (−31%), the level implied if the −15% slide continues at full
  strength.
- Weekly-`new` bands are relatively wider than the cumulative-increment bands at later horizons,
  since a single interval's count is noisier than a multi-interval aggregate: +4 new 432
  [320, 555] / [210, 720]. The +4 new `hi90` is 67% above the median and no median is collapsed
  toward zero.
- Sanity in daily terms: +4 lo90 1160 over 30 days = 38.7/day (−44% over the month → the steep
  decline continues) and hi90 3080 = 102.7/day (+48% → a full rebound past the September level plus a
  batch), against 69.4/day now.
- Increments are non-decreasing across horizons at every quantile: cases lo90 430/715/955/1160;
  lo50 535/915/1265/1580; med 614/1079/1527/1959; hi50 705/1265/1830/2400; hi90
  835/1560/2320/3080 ✔ (deaths: 205/345/465/565; 260/445/615/770; 304/529/744/951;
  355/620/890/1165; 425/760/1130/1495 ✔).

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29 and 06-02/04/05), one further case 2026-06-21, then
**37 consecutive zero days** to the feed end 2026-07-28. Snapshot: imported 15, local 5 (onward
transmission did occur), 0 active contacts, 821/831 contacts completed 21-day follow-up (98.8%),
594/604 alerts verified (98.3%), 0 admissions, 18 recovered + 2 deaths = 20. Uganda CFR = 2/20 =
**10%**; tests per confirmed case = **3525/20 = 176**.

Zero-week count: weeks ending 06-28, 07-05, 07-12, 07-19, 07-26 are *observed* zeros; 08-02 through
09-20 are carried-forward zeros — **13 consecutive zero weeks**, and **89 days** since the last case
(doy 172 → doy 261; 93 days to the forecast date).

**The hazard is set from Uganda's own realised record.** Nine distinct case-arrival days occurred in
DRC's outbreak weeks 1–6, then **zero in the following thirteen weeks**. Empirically 0 events in
13 weeks gives a Jeffreys-style weekly point estimate ≈ 0.5/13 = **0.0385** (was 0.5/12 = 0.0417).
Adopted weekly hazard **0.058**, down from 0.065 (−10.8%): the empirical base fell 7.7% and DRC's
weekly incidence fell 15% (486 vs the 572 realised and 588 assumed last run), partly offset by the
Uganda blind spot worsening to 56 days and by the still-large absolute exposure — 486 confirmed
cases/week in DRC against **4357 mean daily passengers** crossing into Uganda through the seven
Ituri/Nord-Kivu points of entry (`README_bdbv2026_mobility_data.md`).
Per-interval hazards: +1 = 0.058 × 9/7 = **0.0746**; +2/+3/+4 = **0.058** each. Cumulative
H = 0.0746, 0.1326, 0.1906, 0.2486 → P(no new case) = exp(−H) = 0.9281, 0.8758, 0.8265, 0.7799 →
**P(≥1 new case by +k) = 0.072, 0.124, 0.174, 0.220** (last run: 0.072, 0.130, 0.185, 0.236).

Detected introductions cluster (index + household); cluster-size distribution {1: 0.50, 2: 0.25,
3: 0.15, ≥4: 0.10}, mean 1.85 — anchored on Uganda's realised 15 imported + 5 local across ~9 arrival
days.

Quantiles of cumulative new cases (smallest x with P(≤x) ≥ q):
- +1: P(≤0) = 0.9281 → 25th/50th/75th = 0; P(≤1) = 0.9281 + 0.0719×0.50 = 0.9641 → 95th = 1.
- +2: P(≤0) = 0.8758 → 75th = 0; P(≤1) = 0.9379; P(≤2) = 0.9690 → 95th = 2.
- +3: P(≤0) = 0.8265 → 75th = 0; P(≤1) = 0.9133; P(≤2) = 0.9567 → 95th = 2.
- +4: P(≤0) = 0.7799 ≥ 0.75 → 75th = 0; P(≤1) = 0.8900; P(≤2) = 0.9450; P(≤3) = 0.9780 → 95th = 3.
Adopted cum cases hi50 = **20** at every horizon (following the strict quantile) and hi90 = **22, 22,
23, 23**; weekly-`new` hi90 held at **2** at every horizon (deliberately **not** collapsed to zero).
The +1 and +3 hi90 each exceed the strict quantile by one case because the dashboard has now not
refreshed for **56 days**: an event in August or September would appear nowhere in the repo and would
surface as a small cluster in a single refresh. Holding the hi90 ladder while trimming the hazard is
the deliberate trade of a lower importation risk against a worsening blind spot.

Deaths: a death can only arise from a new case (all 20 current cases resolved). P(death | new case) ≈
0.10–0.30 (Uganda's own 2/20 = 0.10, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.220 × 0.25 ≈ **0.055**. Median 0 new / 2 cumulative at every horizon;
new-death hi90 = 1 and cum-death hi90 = 3 held at every horizon including +1, justified by the
56-day feed staleness rather than by the importation hazard alone (which gives only 0.018 at +1).

Non-median quantiles for Uganda are **marginal** (per-row) rather than path-additive: cum cases
hi90 = 23 at +4 while every `new` hi90 = 2, because the events are the same rare event viewed
cumulatively versus per-interval. This is stated rather than forced into false additivity.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k
versus now (endpoint, not the extreme touched; up-then-down → plateau).

**The regime at the anchor, and why the bins are re-based again.** The current case regime is a
**moderate established decline**: the weekly level went 640 (peak, w/e 08-16) → 563 → 516 → 586 →
572 → ~486, the 4-week log-linear slope is **−2.0%/week**, the 6-week slope −3.4%/week, the last
week-on-week ratio 0.850, and the Rt proxy **0.88–0.96**. Because `continued_trend` means "the current
regime persists", it denotes **the moderate glide (about −1 to −4%/week, net −11% at +4)** that the
adopted median describes. The three change bins are deviations from that: `peak_decline` = a
materially **steeper**, established fall (the −15%/week slide continuing); `plateau` = the glide
**stops** and the level goes flat or edges up; `reacceleration` = a clear net **upward** move — which
has a direct in-repo precedent, the 08-30 trough (516) rebounding +13.6% to 586. This is the fourth
consecutive re-basing (three runs ago `continued_trend` meant −4 to −6%/week; two runs ago
−1 to −4%/week; last run 0 to −3.5%/week), stated explicitly so the files are comparable.

Operational bins on the net change in the weekly **case** level at +k versus the ~486/week
(69.4/day) level now, scaled by horizon:

| horizon | peak_decline | continued_trend | plateau | reacceleration |
|---|---|---|---|---|
| +1 | net < −10% (< 437) | −10…−1% (437–481) | −1…+6% (481–515) | > +6% (> 515) |
| +2 | < −17% (< 403) | −17…−2% (403–476) | −2…+8% (476–525) | > +8% (> 525) |
| +3 | < −23% (< 374) | −23…−3% (374–471) | −3…+10% (471–535) | > +10% (> 535) |
| +4 | < −29% (< 345) | −29…−4% (345–467) | −4…+12% (467–544) | > +12% (> 544) |

The adopted numbers medians sit at **484 (−0.4%), 465 (−4.3%), 448 (−7.8%), 432 (−11.1%)** — just
inside `plateau` at +1 (within 1% of the `continued_trend` boundary, reflecting a genuinely balanced
+1 view) and inside `continued_trend` at +2, +3 and +4.

**DRC cases.**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.32 | 0.20 | 0.30 | 0.18 | 0.68 |
| +2 | 0.33 | 0.18 | 0.26 | 0.23 | 0.67 |
| +3 | 0.33 | 0.17 | 0.24 | 0.26 | 0.67 |
| +4 | 0.33 | 0.16 | 0.23 | 0.28 | 0.67 |

Each row sums to 1.00 and `continued_trend + any_substantial_change = 1`.
- `peak_decline` is lifted sharply, **0.10 → 0.18** at +1 and 0.21 → **0.28** at +4. The direct
  evidence: cases −15.0% and deaths −17.6% week-on-week; rolling-7 −15.2% and −21.1%; a 3-week
  log-slope of −9.4%/week; an Rt proxy as low as 0.72 on the single-week view; and the active-case
  pool's weekly growth halving from +7.4% toward +2–3%.
- `plateau` is cut from last run's 0.38 to **0.30** at +1 and 0.30 → **0.23** at +4 — the level moved
  decisively, so "the glide stops" is a genuine alternative rather than the base case.
- `reacceleration` is only trimmed, **0.22 → 0.20** at +1 and 0.18 → **0.16** at +4, despite the fall.
  Three in-repo reasons: the Mon–Fri footprint of this week (356) is essentially that of the 08-30
  trough week (361) which then rebounded **+13.6%**; the suspect-isolation pool is at a **series
  high** with suspects-per-confirmation up 1.39 → 1.90; and the investigation queue (14673, 44 days
  dark, 1.93× cumulative confirmations) retains the 07-22 batch as a demonstrated release mechanism.
- `continued_trend` becomes the **largest single bin at every horizon** (0.32–0.33) with its meaning
  re-based to "a moderate decline persists" — the direct counterpart of the adopted median.

**DRC deaths.** Deaths lag cases ~1 week and have fallen with them (276 → 284 → ~234; rolling-7
−21.1%), so the death-side regime is *more* settled than last run's. Every death-side
`any_substantial_change` is set **strictly below** the case-side value at the same horizon: deaths
already resident in isolation at the anchor (active-case proxy 2072 on 09-16) are largely locked in
regardless of what incidence does over the next fortnight, and the death count is a lagged, smoothed
function of the case count, so it is mechanically less likely to change regime within any given
window. Death bins on the net change vs the ~234/week (33.4/day) level now: +1 peak_decline < 211 /
continued_trend 211–232 / plateau 232–248 / reaccel > 248; +2 < 194 / 194–229 / 229–253 / > 253;
+3 < 180 / 180–227 / 227–257 / > 257; +4 < 166 / 166–225 / 225–262 / > 262. The adopted death medians
(236, 225, 215, 207 weekly-equivalent) sit inside `plateau` at +1 and inside `continued_trend` at
+2…+4 — the same pattern as the case side, one bin-width tighter.

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.36 | 0.19 | 0.29 | 0.16 | 0.64 |
| +2 | 0.37 | 0.17 | 0.25 | 0.21 | 0.63 |
| +3 | 0.37 | 0.16 | 0.23 | 0.24 | 0.63 |
| +4 | 0.37 | 0.15 | 0.22 | 0.26 | 0.63 |

Death `any` (0.64, 0.63, 0.63, 0.63) < case `any` (0.68, 0.67, 0.67, 0.67) at every horizon ✔.

**Uganda.** Current regime: zero reported incidence for 13 weeks with a verified-closed chain
(0 active contacts, 98.8% follow-up completion, 20/20 resolved, 89 days since the last case, 176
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
| +3 | 0.86 | 0.09 | 0.04 | 0.01 | 0.14 |
| +4 | 0.82 | 0.12 | 0.05 | 0.01 | 0.18 |

Case-side `any` (0.06, 0.10, 0.14, 0.18) is deliberately just **below** the numbers model's
P(≥1 new case by +k) = 0.072, 0.124, 0.174, 0.220, because a single imported-and-isolated case is a
borderline "substantial change in dynamics". One hazard parameter, two views.

Uganda deaths: `any` = **0.03, 0.05, 0.07, 0.09** (continued_trend 0.97/0.95/0.93/0.91; reaccel
0.01/0.03/0.04/0.06; plateau 0.01/0.01/0.02/0.02; peak_decline 0.01 throughout). All ≤ the case-side
value ✔, and set a little above the pure product P(≥1 case) × P(death|case) = 0.018/0.031/0.044/0.055
to allow for a death hidden by the 56-day-stale feed.

These series are point-in-time, not cumulative, so they need not be monotone. Here DRC `plateau` and
`reacceleration` both fall with horizon while `continued_trend` is flat and `peak_decline` rises —
mass migrating from "flat or up" toward "falling harder" as the horizon lengthens, which the endpoint
definition permits.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` and 5 are
   `local_cases` — cross-border spread from DRC has already happened, repeatedly, and produced onward
   generations. P(onward | importation) is demonstrably not small (5/15 = 0.33 at national level).
2. *Base rate (in-repo):* across 18.1 weeks (2026-05-14 → 2026-09-18 = 127 days) in which DRC reached
   7614 confirmed cases, **exactly one** country outside DRC recorded a case (Uganda), all of those
   importations in the first ~6 weeks (last Uganda case 2026-06-21). **Zero of the nine current
   neighbours has recorded a case in ~18 weeks.** A strong and strengthening empirical brake.
3. *Force of infection (in-repo):* DRC weekly incidence is now **~486** (w/e 09-20 est) versus the
   588 assumed by the prior run (ratio 486/588 = **0.827**), and the four-week cumulative forecast
   increment is **1959** against last run's 2392 (ratio **0.819**). §3.1 finds the fall is real
   transmission (deaths fell harder than cases) and §4 moves mass toward decline. Every per-neighbour
   +4 importation probability is therefore scaled **×0.85** from the 2026-09-15 run — close to the
   0.819 incidence ratio, damped slightly upward because importation responds sub-linearly to
   incidence at this still-high absolute level and because the neighbour-side blind spots are
   unquantified. (Rwanda 0.084 → 0.071, South Sudan 0.072 → 0.061, ANY 0.323 → 0.282.)
4. *Corridor geography, now partly evidenced in-repo:*
   `data/processed/README_bdbv2026_mobility_data.md` records seven DRC→Uganda points of entry with
   **4357 mean daily passengers**, every one of them in **Ituri (Ariwara, Aru, Mahagi, Boga) or Nord
   Kivu (Kamango, Mutwanga, Binza)** — the same two provinces that supply the Flowminder short-trip
   cohort origin zones (Bunia, Mongbwalu, Nyankunde, Rwampara; Beni, Butembo, Katwa). That is direct
   in-repo evidence that the epicentre sits on the Uganda corridor, with Ituri also reaching toward
   South Sudan/CAR in the north and Nord-Kivu toward Rwanda in the south. The rank **ordering among
   the nine neighbours** and relative control/preparedness (Rwanda and Kenya high-capacity; South
   Sudan and CAR low-capacity) remain **structural priors** — the repo has no sub-national DRC case
   data and no neighbour-side surveillance data.
5. *Demonstrated interruption (in-repo):* 5465 travellers screened, 604 alerts of which 594 verified
   (98.3%), 831 contacts listed with 821 completing 21-day follow-up (98.8%), and 3525 persons
   tested — active border/alert control is in place regionally and appears to have worked, which is
   why every per-neighbour 4-week importation probability stays below 0.08.

**Construction.** A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the **cumulative forecast DRC incidence** in each window (from §3.1:
614, 1079, 1527, 1959 → fractions 614/1959 = **0.3134**, 1079/1959 = **0.5508**, 1527/1959 =
**0.7795**, **1.0000**). This makes the spillover CSV a mechanical function of the numbers CSV.

| neighbour | rationale (structural prior where noted) | imported +4 | local f_max |
|---|---|---|---|
| Rwanda | direct eastern-DRC (Nord-Kivu/Sud-Kivu) border, densest formal cross-border traffic; strong response capacity partly offsets | 0.071 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele) and N Uganda; weak surveillance, high informal movement | 0.061 | 0.45 |
| Burundi | South Kivu border, dense movement | 0.046 | 0.35 |
| Kenya | no DRC land border; exposure via the Uganda corridor + regional transit hub; strong detection | 0.035 | 0.25 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.031 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.022 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.022 | 0.32 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.020 | 0.30 |
| Angola | south-western DRC border, farthest | 0.015 | 0.30 |

Σ p_i at +4 = 0.071+0.061+0.046+0.035+0.031+0.022+0.022+0.020+0.015 = **0.323**.

`ANY_NEIGHBOUR` imported = 1 − ∏(1−p_i), computed exactly from the rounded per-neighbour values:
- +1: 0.978×0.981×0.986×0.989×0.990×0.993×0.993×0.994×0.995 = 0.903283 → **0.097**
- +2: 0.961×0.966×0.975×0.981×0.983×0.988×0.988×0.989×0.992 = 0.835793 → **0.164**
- +3: 0.945×0.952×0.964×0.973×0.976×0.983×0.983×0.984×0.988 = 0.773691 → **0.226**
- +4: 0.929×0.939×0.954×0.965×0.969×0.978×0.978×0.980×0.985 = 0.718491 → **0.282**
Bounds `max_i p ≤ ANY ≤ Σ_i p` hold at every horizon: +1 0.022 ≤ 0.097 ≤ 0.101;
+2 0.039 ≤ 0.164 ≤ 0.177; +3 0.055 ≤ 0.226 ≤ 0.252; +4 0.071 ≤ 0.282 ≤ 0.323 ✔.

`local_transmission` = imported × f_max × lag_k, where f_max is the structural-prior
P(onward | imported) capacity ranking above and lag_k = (0.45, 0.68, 0.86, 1.00) accounts for the
~1–2 week delay to a second generation. Worked examples: South Sudan +2 = 0.034 × 0.45 × 0.68 =
0.01040 → 0.010; Rwanda +4 = 0.071 × 0.25 × 1.00 = 0.01775 → 0.018; Angola +1 = 0.005 × 0.30 × 0.45 =
0.000675 → 0.001 (floored at 0.001 to stay interior).
`ANY_NEIGHBOUR` local by the same product formula on the rounded locals:
- +1: Σ = 0.015, ∏(1−p) = 0.985096 → **0.015** (bound 0.004 ≤ 0.015 ≤ 0.015 ✔)
- +2: Σ = 0.041, ∏(1−p) = 0.959712 → **0.040** (0.010 ≤ 0.040 ≤ 0.041 ✔)
- +3: Σ = 0.074, ∏(1−p) = 0.928293 → **0.072** (0.019 ≤ 0.072 ≤ 0.074 ✔)
- +4: Σ = 0.109, ∏(1−p) = 0.895949 → **0.104** (0.027 ≤ 0.104 ≤ 0.109 ✔)
`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no
probability is 0.000 or 1.000 (minimum 0.001, maximum 0.282).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-09-18, no horizons)

**Signal 1 — observed-vs-expected CFR: mildly favourable, and confirmed not to be a case-channel
artefact.** Reported confirmed CFR = 3676/7614 = **48.28%**, unchanged from 48.26% at 09-12 and flat
in a 48.2–48.4% band for three weeks. On the resolved cohort 3605/(3605 + 1798) = **66.72%** (09-16),
improving ~0.3 pp/week from 68.08% (08-30). Marginal same-interval: 0.573 → 0.536 → 0.523 → 0.471 →
**0.497** → **0.481 (09-20 est)** — settled in a 0.47–0.50 band, ~8 pp below the mid-August peak.
Robust three-week marginal 794/1644 = **0.483**. The only in-repo counterfactual for a
well-ascertained, early-treated BDBV cohort is Uganda: 2/20 = **10%** (18/20 recovered, all cases
detected via screening/contact tracing, **3525 tests for 20 confirmed = 176 tests per case**). The
DRC-vs-Uganda gap (0.48 vs 0.10) cannot plausibly be all care quality — a large part is still
selective confirmation of severe/fatal presentations. Crucially, this week the **case and death
channels fell together** (cases −15.0% w/w and −15.2% rolling-7; deaths −17.6% and −21.1%), so the
fall is not an ascertainment shift in either direction. **Mildly favourable but not decisive.**

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths not
confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and remains in `missing_columns` for every subsequent INSP fallback including 2026-09-17
and 2026-09-18 — the suspected-death channel has now been invisible for **ten weeks (69 days)**.
Unchanged and adverse.

**Signal 3 — testing / lab backlog: still unobservable, now 44 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**; the
mirror's `latest_date` for that column is 2026-08-04 (13393). Ratio to cumulative confirmations
14673/7614 = **1.93:1** (was 2.04) — but the numerator is 44 days stale while the denominator grew
5.8% in six days, so the apparent improvement is an artefact of the frozen numerator and **cannot be
read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: clearly adverse this week, and the decisive reason for
the hold.** `national_suspected_cases_in_isolation` calendar-week means: 813.43 (w/e 09-06, 7 days) →
**842.2** (w/e 09-13, 5 of 7 days) → **924.3** (w/e 09-20, 3 of 7 days; 938 on 09-14 is a series
high). Suspects held **per unit of weekly confirmed incidence**: 813.43/586 = **1.388** →
842.2/572 = **1.472** → 924.3/486 = **1.902** — a **37% rise in two weeks**. Occupancy is up 9.8%
while confirmations are down 15%. Either a confirmation bottleneck is forming (real cases not yet
confirmed → the reported series understates more than before) or suspect-admission has broadened.
The first reading is adverse for the case reporting rate; the second is neutral. Either way it
forbids raising it.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap. Unchanged.

**Signal 6 — publication-pipeline stability: core stable and improving, auxiliaries still patchy.**
Cases and deaths are clean and monotone across **27 consecutive days** (08-23 → 09-18) with mirror
corroboration to 09-16, and this is the **second consecutive week with zero retrospective
restatement**. `recovered` and `in_isolation` returned for 09-13 → 09-16 after being blank on
09-11/09-12, then went blank again on 09-17/09-18, and the 09-17 grid repeated the "recovered = 7"
mis-read. Favourable for the forecast target, mildly adverse for the auxiliary channels.

**Triangulation → one reporting-rate distribution per country × metric.** Signals 1 and 6 are
favourable this run; Signal 4 has turned clearly adverse; Signals 2, 3 and 5 are unchanged-adverse.
They roughly cancel, so DRC is **held for a second run**, with bands unchanged and wide.
- **DRC cases:** reporting_rate median **0.455** (unchanged), 50% 0.370–0.555, 90% 0.270–0.685 →
  underreporting_rate 0.545 (0.445–0.630; 0.315–0.730), underreporting_factor 1/0.455 = **2.20**
  (50% 1.80–2.70; 90% 1.46–3.70). The accumulating suspect stock (Signal 4) is the specific reason
  the favourable Signals 1 and 6 are *not* converted into an upward revision.
- **DRC deaths:** better ascertained than cases (fatal cases are conspicuous, post-mortem swabbing
  exists, and Signal 2 shows they are eventually retro-confirmed): reporting_rate median **0.615**
  (unchanged) (0.525–0.710; 0.405–0.825) → underreporting_rate 0.385 (0.290–0.475; 0.175–0.595),
  factor **1.63** (1.41–1.90; 1.21–2.47). The tenth consecutive week with the suspected-death channel
  dark argues for a cut, but it is priced in the (unchanged, very wide) 90% band rather than the
  median, because the observed death channel just demonstrated it can register a 21% fall without a
  batch artefact and with 27 clean days behind it.
  Implied true CFR = 0.4828 × (0.455/0.615) = 0.4828 × 0.739837 = **0.3572 → 35.7%**. Prior runs
  35.7%, 35.6%, 34.6%, 34.8% — **stable within 1.1 pp across five runs** ✔ and identical to last run,
  confirming the hold is internally consistent. ~36% for BDBV with saturated care sits sensibly
  between Uganda's well-managed 10% and the reported confirmed-cohort 48.3%/66.7%. This is the
  quantitative link to the CFR path in §3.1.
- **Uganda cases:** reporting_rate median **0.800** (was 0.810) (0.715–0.880; 0.565–0.932) →
  underreporting_rate 0.200 (0.120–0.285; 0.068–0.435), factor **1.25** (1.14–1.40; 1.07–1.77).
  Nudged *down* again despite the extra zero week and 176 tests per confirmed case, because the
  dashboard has now not refreshed for **56 days**: an unrecognised community chain outside the traced
  network would be invisible for longer than at any prior run. The residual undercount reflects that
  possibility, not missed contacts (0 active contacts, 98.8% completion).
- **Uganda deaths:** reporting_rate median **0.895** (was 0.900) (0.845–0.940; 0.710–0.968) →
  underreporting_rate 0.105 (0.060–0.155; 0.032–0.290), factor **1.12** (1.06–1.18; 1.03–1.41).

"Uganda ≤ DRC" is read as **Uganda's underreporting ≤ DRC's underreporting** (equivalently Uganda's
reporting_rate ≥ DRC's). This is the only reading consistent with the data: 0 active contacts, 98.8%
contact follow-up completion, 98.3% alert verification, 176 tests per confirmed case, 20/20 outcomes
resolved and 5465 travellers screened, versus DRC's ≥14673-deep investigation queue, absent
contact-tracing metrics and record suspect-isolation occupancy. Holds: 0.200 < 0.545 and
0.105 < 0.385 ✔.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r, hi50_u = 1 − lo50_r, etc.);
`underreporting_factor` quantiles are the inverted-and-mirrored ones (lo50_f = 1/hi50_r,
hi90_f = 1/lo90_r, etc.). Spot checks: 1 − 0.555 = 0.445 ✔; 1 − 0.270 = 0.730 ✔; 1 − 0.880 = 0.120 ✔;
1 − 0.565 = 0.435 ✔; 1 − 0.940 = 0.060 ✔; 1 − 0.710 = 0.290 ✔; 1/0.555 = 1.802 → 1.80;
1/0.370 = 2.703 → 2.70; 1/0.685 = 1.460 → 1.46; 1/0.270 = 3.704 → 3.70; 1/0.615 = 1.626 → 1.63;
1/0.800 = 1.250 → 1.25; 1/0.880 = 1.136 → 1.14; 1/0.715 = 1.399 → 1.40; 1/0.932 = 1.073 → 1.07;
1/0.565 = 1.770 → 1.77; 1/0.895 = 1.117 → 1.12; 1/0.940 = 1.064 → 1.06; 1/0.845 = 1.183 → 1.18;
1/0.968 = 1.033 → 1.03; 1/0.710 = 1.408 → 1.41. No reporting_rate reaches 1.000 (maximum 0.968).

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-09-20)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ (and ≥) the §6 `underreporting_rate` for the same country/metric, the small
excess being backfill that lands after +4.

**Structural note — the truncation is two days deep this week, and weekend-weighted.** The cohort
week is Mon 2026-09-14 → Sun 2026-09-20. Data ends Friday 2026-09-18, so **5 of 7 days are observed
for both cases and deaths** and the missing days are **Saturday and Sunday** — symmetric in days but
not in weight, since the weekend carries ~26.7% of a case week (Sat 1.03 + Sun 0.84 = 1.87 of 7) and
~29.0% of a death week (1.02 + 1.01 = 2.03 of 7). Three components remain: a 2-day calendar gap,
ordinary notification/confirmation delay, and an allowance for pipeline instability (now concentrated
in the auxiliary columns, §6 Signal 6).

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 09-13) had R_now = 514 of a
now-published calendar-complete **572**, i.e. **10.1%** of the week was missing purely from the 1-day
gap; the estimated calendar-complete value (588) was **2.8% high**. For deaths, R_now = 225 of a
published **284** → **20.8%** missing, estimate (293) **3.2% high**. The death channel's truncation
was again proportionally much larger than the case channel's (20.8% vs 10.1% from the same one-day
gap), exactly as the asymmetric `R_ever` multipliers assume.

**DRC delay shape (from the data), and what did *not* happen this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean
  days ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈ 197 retrospective
  deaths ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally
  *larger* for deaths than for cases — the asymmetry carried below.
- **Second consecutive week with zero retrospective restatement.** Every cumulative published before
  the last snapshot is byte-identical in this one, and `outdated_INSP_reports.csv` is unchanged at 3
  supersessions. Because the INSP series is cumulative **by report date**, a case with onset in week W
  that is confirmed in week W+1 increments W+1's cumulative rather than restating W's — so the
  occurrence-date late attribution is structurally invisible here and must be sized indirectly.
- Indirect sizing of the occurrence-date component, and the change this week: ~924 suspects are held
  in isolation against ~69 confirmations/day — roughly **13 days' worth** of confirmations sitting
  unresolved (was ~10 days last run), and the suspects-per-confirmation ratio rose 1.47 → 1.90. That
  supports nudging `R_ever` for cases from 1.20 to **1.22**; the death multiplier is held at **1.30**.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 7614 − 7258 = **356** (5 of 7 days).
- Calendar-complete estimate = 356 + weekend at the Sat/Sun factors → 5.13m = 356 → m = 69.40,
  Sat 71.5 + Sun 58.3 = 129.8 → **486**.
- R_ever (eventual reported for that week, on an occurrence basis) = 486 × **1.22** = 592.9 →
  **593**. Raised from 1.20: the isolation stock is at a series high against falling confirmations
  (an accumulating, partly-confirmable pool) and the investigation queue is 44 days dark, while the
  07-22 batch precedent (×1.53) has not been retired. Counterweights keeping it well below 1.53: 27
  clean days, mirror corroboration to 09-16, zero restatements, and an internally smooth cohort week
  (increments 87, 59, 71, 66, 73; max/mean = 1.22, no batch).
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 593 / 0.455 = 1303.3 →
  **1303**.
- `unreported_this_week` = 1 − R_now/T = 1 − 356/1303 = 1 − 0.27321 = 0.72679 → adopted **0.727**
  (last run 0.669 — the rise is the 2-day rather than 1-day truncation plus the higher R_ever).
- Permanent shortfall = 1 − 0.455 = 0.545 (= §6's underreporting_rate).
  `still_unreported_+4` = **0.562** (0.017 above the permanent floor = the post-+4 tail; nudged up
  from 0.015 because the growing isolation stock pushes a little more backfill past +4).
- Total recoverable within 4 weeks = 0.727 − 0.562 = **0.165**.
- Split, front-loaded because the +1 window closes the 2-day calendar gap outright and the
  demonstrated backfill latency is ~1 week: 58/24/12/6% → **0.096, 0.040, 0.020, 0.009** (sum 0.165).
- Recursion: 0.727 − 0.096 = 0.631 → −0.040 = 0.591 → −0.020 = 0.571 → −0.009 = **0.562** ✔
  (≥ 0.545 ✔).

**DRC deaths arithmetic.**
- R_now = 3676 − 3510 = **166** (5 of 7 days).
- Calendar-complete = 166 + weekend at the death factors → 4.97m = 166 → m = 33.40; Sat 34.1 +
  Sun 33.7 = 67.8 → **234**.
- R_ever = 234 × **1.30** = 304.2 → **304** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry above and the ten-week blackout of the suspected-death channel).
- T = 304 / 0.615 = 494.3 → **494**.
- `unreported_this_week` = 1 − 166/494 = 1 − 0.33603 = 0.66397 → adopted **0.664** (last run 0.598).
- Permanent shortfall = 1 − 0.615 = 0.385; `still_unreported_+4` = **0.403** (tail 0.018, held).
- Recoverable = 0.664 − 0.403 = **0.261** (still larger than for cases, the correct asymmetry: the
  death channel carries the bigger retrospective-confirmation component, and the realised w/e 09-13
  truncation was 20.8% for deaths vs 10.1% for cases).
- Split 54/26/13/7% → **0.141, 0.068, 0.034, 0.018** (sum 0.261).
- Recursion: 0.664 − 0.141 = 0.523 → −0.068 = 0.455 → −0.034 = 0.421 → −0.018 = **0.403** ✔
  (≥ 0.385 ✔).

**Uganda.** The dominant truncation is *reporting cadence*, not ascertainment. The dashboard is
as-of 2026-07-28 with `dashboard_updated_relative` = **"Updated 56 days ago"**, and the case series
still ends 2026-07-28 at 66 rows — so **0 of the 7 cohort-week days (09-14 → 09-20) are observed**,
and the feed has demonstrably stalled for eight weeks. A Uganda case occurring in that window would
appear nowhere in the repo. Uganda therefore has a **high recoverable fraction and a low permanent
fraction** — the mirror image of DRC.
- Cases: `unreported_this_week` = **0.900** (progression 0.800 → 0.820 → 0.850 → 0.865 → 0.875 →
  0.885 → 0.893 → 0.900 as staleness grew 7 → 10 → 21 → 28 → 35 → 42 → 49 → 56 days). Permanent
  shortfall = 0.200; `still_unreported_+4` = **0.240** (tail 0.040, up from 0.035 — an eighth stalled
  week makes a refresh within four weeks materially less certain). Recoverable = 0.900 − 0.240 =
  **0.660**, split 35/28/22/15% → **0.231, 0.185, 0.145, 0.099** (sum 0.660). The front-load share is
  cut again (45 → 43 → 41 → 39 → 37 → 35%) for the same reason.
  Recursion: 0.900 − 0.231 = 0.669 → −0.185 = 0.484 → −0.145 = 0.339 → −0.099 = **0.240** ✔
  (≥ 0.200 ✔).
- Deaths: `unreported_this_week` = **0.903** (marginally above cases: a death in a stalled feed is
  equally invisible, and Uganda publishes no separate mortality channel). Permanent = 0.105;
  `still_unreported_+4` = **0.145** (tail 0.040). Recoverable = 0.758, split 37/28/21/14% →
  **0.280, 0.212, 0.159, 0.107** (sum 0.758).
  Recursion: 0.903 − 0.280 = 0.623 → −0.212 = 0.411 → −0.159 = 0.252 → −0.107 = **0.145** ✔
  (≥ 0.105 ✔).

All `still_unreported_fraction` medians are non-increasing in the horizon (DRC cases
0.631 > 0.591 > 0.571 > 0.562; DRC deaths 0.523 > 0.455 > 0.421 > 0.403; Uganda cases
0.669 > 0.484 > 0.339 > 0.240; Uganda deaths 0.623 > 0.411 > 0.252 > 0.145), and so are every one of
the lo90/lo50/hi50/hi90 series; all fractions lie in [0, 1]; the identity
`unreported_this_week = Σ late_report_+k + still_unreported_+4` holds exactly at the median for all
four country × metric combinations. `horizon_week_ending` values (09-27, 10-04, 10-11, 10-18) are
identical to the numbers/turning-points/spread `horizon_date` values ✔.

---

## 8. Cross-deliverable coherence (the point of the combined pass)

1. **Numbers ↔ turning points.** The numbers median is a **moderate decline** (weekly level 486 →
   484 → 465 → 448 → 432, net −11.1%), so the turning-point bins are re-based accordingly and the
   mass moves *down*: `peak_decline` rises 0.10 → **0.18** at +1 and 0.21 → **0.28** at +4, `plateau`
   is cut 0.38 → **0.30** at +1, and `continued_trend` (now meaning "a moderate decline persists")
   becomes the largest bin at every horizon. This is the direct consequence of a −15.0% case week
   with a −17.6% death week behind it, 4- to 6-week log-slopes of −2.0% to −3.4%/week, and an Rt proxy
   of 0.88–0.96. The adopted medians are **not** free-hand: they are the mixture medians/means of
   exactly these weights — 481/481.3 (+1), 462.7/462.4 (+2), 444.5/447.3 (+3), 426.3/431.7 (+4)
   against adopted 484 / 465 / 448 / 432, agreement to within 0.5–1.3%, the residual being the
   open-ended `reacceleration` tail that a midpoint reconstruction truncates. `plateau + peak_decline`
   is 0.48 at +1 and 0.51 at +4 — meaningful, as a falling median requires — while `reacceleration`
   is only trimmed to 0.20/0.16 because the repo contains an explicit precedent for a rebound off an
   identical Mon–Fri footprint (08-30: 361 Mon–Fri, 516 week → 586, +13.6%). Uganda: numbers
   P(≥1 new case by +k) = 0.072/0.124/0.174/0.220 and turning-point case `any` = 0.06/0.10/0.14/0.18
   come from the same weekly hazard 0.058, the latter shaded down because a single isolated
   importation is a borderline regime change.
2. **Numbers ↔ underreporting.** DRC's reporting rates are **held** (cases 0.455, deaths 0.615)
   because the favourable signals (case and death channels falling together; 27 clean days; zero
   restatements) are offset by a clearly adverse one (suspects per weekly confirmation up 1.39 → 1.90,
   §6 Signal 4). Consistent with holding a wide reporting-rate distribution, the numbers intervals are
   **widened**, not held: the +4 case 90% band spans [1160, 3080] = [−40.8%, +57.2%] (last run
   [−39.8%, +49.2%]). The case-vs-death ascertainment gap (0.455 vs 0.615, ratio 0.740) is exactly
   what makes the reported CFR of 48.28% imply a true CFR of **35.7%** — identical to last run and
   within 1.1 pp of the last five runs — and the forecast marginal CFR path (0.495 → 0.479) sits
   inside the observed same-interval range 0.471–0.573, straddling the three-week mean 0.483, i.e. it
   extrapolates the *observed* CFR, not an assumed improvement. The same Signal-4 stock that forbids
   raising the case reporting rate is what raises `R_ever` in §7 from 1.20 to 1.22 and what keeps the
   +1 median flat in §3.1 — one fact, three consistent consequences.
3. **Late-reporting ↔ underreporting.** `still_unreported_+4` ≥ `underreporting_rate` in all four
   country × metric pairs, by a deliberately small tail: DRC cases 0.562 vs 0.545 (+0.017); DRC
   deaths 0.403 vs 0.385 (+0.018); Uganda cases 0.240 vs 0.200 (+0.040); Uganda deaths 0.145 vs 0.105
   (+0.040). Same order of magnitude throughout, and the recoverable backfill (0.165 / 0.261 /
   0.660 / 0.758) is **not** double-counted as permanent undercount — it is defined as the difference
   between the truncation-inflated `unreported_this_week` and the permanent floor from §6. The DRC
   tails are nudged up by 0.002/0.001 only, because two consecutive weeks of zero retrospective
   restatement keep the post-+4 residual of the publication channel demonstrably thin. The Uganda
   tails were raised again (0.035 → 0.040 for both metrics) for the opposite reason: an eighth
   stalled week.
4. **Late-reporting ↔ numbers.** The truncation deepened from one day to **two** (both weekend days),
   so `unreported_this_week` rose from 0.669 → **0.727** (cases) and 0.598 → **0.664** (deaths) — and
   the recent *dip* is read cautiously exactly as the brief requires: the +1 weekly median is set
   **flat** at 484 against the completed 486 rather than continuing the −15% slide; the +1 increment
   explicitly contains the cohort-week backfill (130 of the 614 is the unpublished weekend); and the
   +1 band is wide and asymmetric on the up-side (90% [430, 835] = −30.0%/+36.0%, with the hi90 at
   92.8/day). The lesson from the realised cohort is written directly into the completion: last run's
   weekend factors were too high (realised 0.710 for the case Sunday, 0.863 for the death Sunday), so
   they are re-estimated to Sat 1.03 / Sun 0.84 and Sat 1.02 / Sun 1.01, which is why the completed
   w/e 09-20 is 486 / 234 rather than the ~500 / ~241 the old factors would have produced. Uganda's
   very large `unreported_this_week` (0.900/0.903) is the direct justification for holding cum-case
   hi90 at 22 at +1 and 23 at +3 (one above the strict quantile) and new-death hi90 at 1 at every
   horizon, even while the importation hazard was trimmed from 0.065 to 0.058/week.
5. **Spillover ↔ the rest.** Same affected set (DRC; Uganda), same anchor (2026-09-18), same horizon
   dates (09-27, 10-04, 10-11, 10-18), same `days_from_anchor` (9, 16, 23, 30). The +1…+3 scaling
   fractions (0.3134, 0.5508, 0.7795) are the numbers CSV's own cumulative case increments divided by
   the +4 increment, so a change in §3.1 propagates mechanically. The **×0.85 scaling** on every +4
   importation probability is the direct consequence of §3.1's four-week cumulative increment falling
   to 1959 from 2392 (ratio 0.819) and of §4's shift of mass toward decline, damped slightly upward
   because importation is sub-linear in incidence at this absolute level. Uganda's own re-importation
   hazard in §3.2 moved the same way (0.065 → 0.058), driven by its 13th zero week plus the same
   incidence fall; the two are the same exposure parameter viewed from a country with 13 weeks of its
   own evidence versus nine countries with none. The eastern-border neighbours (Rwanda 0.071, South
   Sudan 0.061, Burundi 0.046) remain the highest, now with in-repo support: all seven DRC→Uganda
   points of entry (4357 passengers/day) sit in **Ituri and Nord Kivu**, the provinces supplying the
   Flowminder cohort origin zones, which places the epicentre on the eastern corridor. Every
   per-neighbour 4-week probability stays below 0.08.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16
(640 cases / 367 deaths), oscillated between 516 and 586 for a month, and has now broken downward to
**~486 cases / ~234 deaths** in the week to 09-20 (5 of 7 days observed, no batch artefact) — with
the decisive corroboration that **deaths fell harder than cases** (−17.6% vs −15.0% week-on-week;
rolling-7 −21.1% vs −15.2%), which rules out an ascertainment artefact and puts the Rt proxy at
0.88–0.96; the four-week central path is therefore a **moderate sustained decline** to ~432
cases/week, adding ~1959 cases and ~951 deaths to reach ~9573 / ~4627 by 2026-10-18, with
`continued_trend` the largest turning-point bin everywhere, `peak_decline` lifted to 0.28 at +4 and
`reacceleration` only trimmed to 0.20 because the suspect-isolation pool is at a series high (suspects
per weekly confirmation up 1.39 → 1.90) and an identical Mon–Fri footprint preceded the 08-30 trough
that rebounded +13.6%; the cumulative CFR is flat at 48.28% and the marginal CFR path is held near
0.48, so DRC reporting rates are **held** at 0.455 (cases) and 0.615 (deaths) — a true epidemic
~2.20× the reported one with a true CFR near 35.7%, identical to last run — with the current week
~73% unreported for cases and ~66% for deaths (both 5 of 7 days observed, two weekend days missing),
Uganda now 89 days case-free but with a 56-day-stale feed, and the four-week chance that at least one
of the nine neighbours records an imported case cut to ~28%.
