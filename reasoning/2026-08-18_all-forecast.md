# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-08-18

One shared frame, five reconciled deliverables. Every figure is derived by hand from the in-repo
files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits) are explicitly flagged as
**structural priors**.

**Headline change vs the 2026-08-11 prior: the "turn" is retracted. The DRC series did not decline —
it re-accelerated, and the 2026-08-08 reading that drove last week's decline call was a partial /
draft SitRep that was corrected within one day.** Batch-adjusted weekly confirmed cases now read
460 (w/e 07-19) → ~548 (07-26) → 540 (08-02) → **579** (08-09, complete) → **~658** (08-16,
extrapolated from 6 observed days). Weekly confirmed deaths 248 → ~273 → 270 → **304** → **~366**.
The daily confirmation rate went 78.3 → 77.1 → 82.7 → **94.0/day**. The prior run imposed a turning
point on the central path; that turning point is now **removed**, and the central path returns to
continued growth with a decelerating growth rate.

**Prior-run calibration check (the reason for the reversal).** The 2026-08-11 forecast's +1
(w/e 2026-08-16, 8-day interval 08-09→08-16) medians were 505 new cases → cumulative 4714 with
90% band [4549, 4999], and 260 new deaths → cumulative 2176 with 90% band [2086, 2321]
(`forecasts/all/numbers/2026-08-11.csv`). The realised cumulative at 2026-08-15 — with the Sunday
08-16 still to come — is already **4945 / 2325**, i.e. cases are 4945 vs a hi90 of 4999 with one day
left (adding 08-16 at ~94/day gives ~5040, **above hi90**), and deaths 2325 are **already above** the
2321 hi90. Realised +1 new cases ≈ 4945 − 4209 + ~94 ≈ **830** against a median of 505 (+64%). Two
runs over-forecast, then one badly under-forecast after a decline was imposed on a 6-day reading.
The operational lesson written into this run: **a single 6-day partial week is not sufficient
evidence to impose a turning point**, and the intervals must stay wide in both directions.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-08-15** (85 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-08-11** (cases 4566, deaths 2128, recovered 918, in-isolation 570); direct INSP fallback for **2026-08-15** (SitRep n°93) with cases **4945**, deaths **2325**, recovered **1040**. Also documents the gap-fallbacks for 08-12 (n°90), 08-13 (n°91), 08-14 (n°92), 08-05 (n°83), 08-06 (n°84), and the older 07-12/07-14/07-21/07-24 fallbacks; `national_cumulative_suspected_cases` and `..._under_investigation` both stale at 2026-08-04 (270; 13393), `national_cumulative_suspected_deaths` still stale at 2026-07-11 (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative 20 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots @2026-07-21 and @2026-07-28, still **byte-identical**: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, persons tested 2482, travellers screened 5465, inbound 2105 / outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 21 days ago"** (was "10 days ago" last run), `case_series_end` 2026-07-28, `case_series_rows` 66 → the Uganda feed has **not refreshed for three weeks** |
| `data/processed/outdated_INSP_reports.csv` | 3 logged SitRep supersessions (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), newest moved 2026-07-28 — retrospective restatement is a documented feature of this series |
| `reasoning/2026-08-11_all-forecast.md` | Prior companion, used as a prior and a calibration check, not copied |
| `forecasts/all/numbers/2026-08-11.csv` | Prior +1 quantiles, scored against the realised 2026-08-15 observation (headline above) |

**Basis for all case/death forecasts: reported CONFIRMED counts** (DRC
`national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda `cumulative_confirmed_cases` /
`cumulative_deaths`). Suspected counts, isolation occupancy and the investigation backlog are used
only as ascertainment/capacity signals and are never added to the forecast target.

**Authority ordering and disagreements resolved.**
1. **2026-08-12, 08-13, 08-14 rows are column-mislabelled and are used only for cases.** The combined
   CSV carries (cases, deaths, recovered) = (4665, 634, 2184), (4727, 749, 2214), (4843, 777, 2272).
   The metadata confirms the parser assigned `national_cumulative_confirmed_deaths` = 634/749/777 and
   `national_cumulative_recovered_cases` = 2184/2214/2272. Both labellings are impossible against the
   clean bracketing rows: deaths were 2128 on 08-11 and 2325 on 08-15 (so 634 cannot be deaths, and
   2184/2214/2272 sit exactly inside that bracket, monotone); recovered were 918 on 08-11 and 1040 on
   08-15 (so 2184 cannot be recovered, and 634/749/777 are not monotone with 918→1040 either). The
   **case column for those three days is internally consistent** (4566 < 4665 < 4727 < 4843 < 4945)
   and is used; the death/recovered values for those three days are **discarded**, and all death
   arithmetic uses only the clean endpoints 08-11 (2128) and 08-15 (2325).
2. **2026-08-06 remains unusable** (gap-fallback for SitRep n°84: cases "5", deaths "53"), as does
   2026-08-05 (only `under_investigation` = 14673) and 2026-08-07 (nothing parsed). Excluded.
3. **Anchor source: the direct INSP SitRep n°93 (2026-08-15) beats the GitHub mirror (2026-08-11).**
   Both are INSP-derived; the mirror simply lags. The 08-15 fallback grid is internally coherent —
   4945 > 4566 (+379 over 4 d = 94.8/day, matching the 92.5/day observed 08-09→08-11), 2325 > 2128
   (+197 over 4 d = 49.3/day), 1040 > 918 (+122 over 4 d = 30.5/day) — with all three indicators
   found in the grid. Anchor = 2026-08-15.
4. **The 2026-08-08 reading is now judged a partial/draft.** 08-04 = 3973 → 08-08 = 4209 is +236 over
   4 days = 59.0/day, against 85.5/day on 08-03/08-04 either side; then 08-09 alone added **+172**
   cases and **+95** deaths. Re-blocking 08-05→08-09 gives 4381 − 3973 = 408 over 5 days =
   **81.6/day**, entirely consistent with the surrounding rate. Independently, `in_isolation` fell to
   595 on 08-08 (the prior run's Signal 4 "improvement") and rebounded to **704 (08-09) and 716
   (08-10)** within two days — a draft artifact, not a real drop in presentations. Weekly aggregates
   are unaffected by the within-week reattribution, so w/e 08-09 = 579 cases / 304 deaths is solid.
5. There are no aggregator series in the repo, so no WHO-vs-aggregator reconciliation is needed;
   INSP/INRB (DRC) and the Uganda MoH dashboard are the only sources.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-08-18** (run context). Date arithmetic: 2026 is not a leap year and
  2026-01-01 is a **Thursday** (2025-01-01 was a Wednesday, 365 days later). doy(2026-08-18) =
  212 + 18 = 230; (230−1) mod 7 = 229 mod 7 = 5 → Thu+5 = **Tuesday**.
- **Week-ending day = Sunday — verified again.** doy(2026-08-16) = 228; (228−1) mod 7 = 227 mod 7 = 3
  → Thu+3 = **Sunday** ✔. doy(2026-08-15) = 227 → remainder 2 → Saturday ✔. The INSP series' Sundays
  2026-05-17, 05-24, 05-31, 06-07, 06-14, 06-21, 07-05, 07-12, 07-19, 07-26, 08-02, 08-09 are all
  present (only 06-28 missing); 08-16 is the first Sunday not yet in the feed.
- **Affected countries = DRC, Uganda.** Uganda's chain is contained but not formally closed in any
  repo file, so it stays in the affected set ("a contained-but-not-closed chain still counts").
  Evidence: last new case 2026-06-21; 37 consecutive `new_confirmed_cases = 0` days to the feed end
  2026-07-28; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recovered + 2 deaths
  = 20 = all cases resolved; 821/831 contacts completed 21-day follow-up. The nominal 42-day clock
  from 2026-06-21 expired 2026-08-02 and **58 days** have now elapsed, but no repo file records a
  declaration, so Uganda is retained with a much reduced hazard (§3.2). No medevac-only country
  appears in the data, so none is excluded on that ground.
- `anchor_date` = **2026-08-15** — the latest date with reliable cumulative confirmed cases and
  deaths (single shared value across all five CSVs).
  - DRC anchor: **4945 confirmed cases, 2325 confirmed deaths** (INSP SitRep n°93, 2026-08-15; also
    1040 recovered).
  - Uganda anchor: **20 confirmed cases, 2 deaths**, carried forward from the 2026-07-28 feed end
    (justification above). The 18 days of carry-forward uncertainty is priced into Uganda's
    `unreported_this_week` (§7 — the largest values in that CSV) and its `hi90` bands (§3.2), not
    hidden.
- Horizons = the next four **Sunday** week-endings on/after 2026-08-18. 2026-08-16 falls *before* the
  forecast date and is therefore not a horizon; it is the late-reporting cohort week instead.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +0 | 2026-08-15 (= anchor) | 0 | — | — |
| +1 | 2026-08-23 | 8 | 08-16 → 08-23 | **8 days** |
| +2 | 2026-08-30 | 15 | 08-24 → 08-30 | 7 days |
| +3 | 2026-09-06 | 22 | 08-31 → 09-06 | 7 days |
| +4 | 2026-09-13 | 29 | 09-07 → 09-13 | 7 days |

  Because the anchor (Saturday 08-15) is not a week-ending, the **+1 interval is 8 days**, and the
  `new` value at +1 is that 8-day increment (it includes the unobserved Sunday 08-16). All daily-rate
  arithmetic below is done per day and only then multiplied out.
- `current_week_ending` (late-reporting cohort) = **2026-08-16** — the most recent reporting week
  (Mon 2026-08-10 → Sun 2026-08-16). **6 of its 7 days are observed** (08-10 → 08-15); Sunday 08-16 is
  structurally missing. Calendar right-truncation plus notification/confirmation delay — see §7.
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries: **Republic of the
  Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya**,
  plus the `ANY_NEIGHBOUR` aggregate.
- **No BDBV vaccine or therapeutic efficacy is assumed in-window** (nothing in the repo indicates
  any), so no pharmaceutical-driven decline is built into any median.

---

## 3. Deliverable 1 — Numbers

### 3.1 DRC: weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns (2026-06-28 missing → interpolated
as the mean of 06-27 = 1274 and 06-29 = 1333 → 1304 cases; deaths mean of 360 and 399 → 380):

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | new deaths / new cases |
|---|---|---|---|---|---|
| 2026-05-17 | 13 | 13 | 4 | 4 | — |
| 2026-05-24 | 105 | 92 | 10 | 6 | 0.065 |
| 2026-05-31 | 321 | 216 | 48 | 38 | 0.176 |
| 2026-06-07 | 550 | 229 | 101 | 53 | 0.231 |
| 2026-06-14 | 808 | 258 | 192 | 91 | 0.353 |
| 2026-06-21 | 1048 | 240 | 267 | 75 | 0.313 |
| 2026-06-28 | 1304\* | 256 | 380\* | 113 | 0.441 |
| 2026-07-05 | 1624 | 320 | 521 | 141 | 0.441 |
| 2026-07-12 | 1963 | 339 | 719 | 198 | 0.584 |
| 2026-07-19 | 2423 | 460 | 967 | 248 | 0.539 |
| 2026-07-26 | 3262 | **839** raw / ~548 batch-adj | 1437 | **470** raw / ~273 adj | 0.560 / 0.498 |
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| 2026-08-16 | *4945 @08-15* | **564 in 6 d** (→ ~658/wk) | *2325 @08-15* | **314 in 6 d** (→ ~366/wk) | 0.557 |

\* interpolated. Last row is the partial cohort week (see §7).

**The 2026-07-22 reconciliation batch (carried and re-verified).** Daily case increments 07-18 +77,
07-19 +79, 07-20 +50, 07-21 +63, **07-22 +369**, 07-23 +68, 07-24 +102, 07-25 +125, 07-26 +62;
deaths +37, +37, +32, +34, **+236**, +40, +45, +51, +32. The 07-22 step is ~5× any adjacent day with
a within-batch death:case ratio 236/369 = 0.64 → retrospective reclassification, corroborated by the
three supersessions in `outdated_INSP_reports.csv`. Batch-adjusted w/e 07-26 = 470 cases over the 6
batch-free days = 78.3/day → ×7 = **548 cases/week**; deaths 234/6 = 39.0/day → ×7 = **273/week**.

**Daily arithmetic for the cohort week (the new evidence).**
- 08-09: 4381 (+172 on 4209), deaths 2011 (+95) — includes the 08-08 draft correction (see §1.4)
- 08-10: 4449 (+68), deaths 2061 (+50)
- 08-11: 4566 (+117), deaths 2128 (+67)
- 08-12: 4665 (+99), deaths *not usable*
- 08-13: 4727 (+62), deaths *not usable*
- 08-14: 4843 (+116), deaths *not usable*
- 08-15: 4945 (+102), deaths 2325
- Cohort week so far (08-10…08-15, 6 days): cases 4945 − 4381 = **564** → 564/6 = **94.0/day**;
  deaths 2325 − 2011 = **314** → 314/6 = **52.3/day**
- No single-day spike inside the 6 days (68, 117, 99, 62, 116, 102 — max/mean = 1.24) → **this rise is
  not a batch release**, unlike 07-22.
- Extrapolating the missing Sunday at the 6-day rate: **564 × 7/6 = 658 cases** and
  **314 × 7/6 = 366 deaths** for the full week.
- Sunday day-of-week check (does the missing Sunday bias the extrapolation?). Observed Sunday
  increments vs the mean daily rate of the week they close: 07-05 63 vs 45.7 (1.38×), 07-12 37 vs
  48.4 (0.76×), 07-19 79 vs 65.7 (1.20×), 07-26 62 vs 78.3 adj (0.79×), 08-02 54 vs 77.1 (0.70×).
  Mean ratio **0.97** → no material Sunday deficit, so the ×7/6 extrapolation is unbiased; the noise
  it adds is carried in the +1 bands.

**Growth.**
- Daily confirmation rate by week: 78.3 (07-26 adj) → 77.1 (08-02) → 82.7 (08-09) → **94.0** (08-16,
  6 d). Week-on-week ratios 0.985, **1.073**, **1.137**.
- Deaths: 39.0 → 38.6 → 43.4 → **52.3**. Ratios 0.989, 1.124, **1.205**.
- Longer window (6 weeks, 07-05 → 08-16): 658/320 = 2.056 → 2.056^(1/6) = exp(0.7208/6) =
  exp(0.1201) = **1.128/week (+12.8%)**; doubling time ln2/0.1201 = **5.77 weeks**.
- Four-week aggregate: (548+540+579+658)/(256+320+339+460) = 2325/1375 = 1.691 → 1.691^(1/4) =
  exp(0.5254/4) = exp(0.1314) = **1.140/week (+14.0%)**.
- Last-2-weeks vs previous-2-weeks: (579+658)/(548+540) = 1237/1088 = 1.137 over 2 weeks →
  **1.066/week**, i.e. even the most conservative aggregation is positive.
- Rt proxy with a ~2-week EVD generation interval, R ≈ (weekly growth)²: last week 1.137² = **1.29**;
  6-week trend 1.128² = **1.27**; deaths 1.205² = 1.45. A week ago this proxy read 0.77 — it is now
  clear that the 0.77 was computed on the draft 08-08 reading.
- **No peak.** The batch-adjusted maximum is the current week (~658), and every one of the last three
  weeks exceeded the one before.

**Counterweights kept in the intervals, not the median.**
(a) Only 6 of 7 cohort-week days are observed. (b) The pipeline is degrading: three of the last four
    SitReps (n°90/91/92) shipped mislabelled death/recovered columns, and no SitRep since 08-04 has
    carried suspected-case, suspected-death, isolation or investigation indicators — so the
    corroborating ascertainment signals the prior runs relied on are simply **unavailable this week**.
(c) The investigation queue's last reading (14673 on 08-05) is 2.97× cumulative confirmations —
    still a large releasable pool, with the 07-22 batch as a demonstrated release mechanism →
    upside batch risk. (d) Recoveries have accelerated: 828 (08-08) → 918 (08-11) → 1040 (08-15) =
    +122 over 4 days = **30.5/day**, against 16.8/day in early August — genuine case-management
    throughput that could begin to bend the curve within the window. Resolved-cohort CFR
    2325/(2325+1040) = **69.1%**.

**Read adopted:** reported weekly incidence is **still growing**, at roughly +7 to +14%/week
depending on the window, with the growth *rate* itself likely to moderate as response capacity scales
(recovery throughput nearly doubled). **No turning point is imposed** — §4 puts 0.72 of the +1 mass
on continued-growth-or-faster and only 0.09 on peak_decline. No pharmaceutical effect is invoked.

**Central path (cases), built on daily rates then multiplied by interval length.** Current rate
94.0 cases/day. Weekly multipliers **1.08, 1.06, 1.04, 1.01** — starting below the 6-week trend
(+12.8%) and decaying, because (i) response throughput is rising, (ii) every long epidemic curve in
this series has shown a declining growth rate, and (iii) the most recent single-week ratio (1.137) is
the noisiest estimate:
- daily rates: 94.0 → 101.5 → 107.6 → 111.9 → 113.0
- +1 (8 days = Sunday 08-16 at the current 94.0 + 7 days at 101.5): 94.0 + 710.5 = 804.5 → **805**
- +2 (7 days at 107.6): 753.2 → **755**
- +3 (7 days at 111.9): 783.3 → **785**
- +4 (7 days at 113.0): 791.0 → **790**
Cumulative rate change over the window: 113.0/94.0 = 1.202, i.e. **+20% in the daily rate by +4**.
Cumulative cases = anchor + running sum: 4945+805 = **5750**; +755 = **6505**; +785 = **7290**;
+790 = **8080**.

*Mixture cross-check against §4 (the explicit numbers↔turning-points link).* At +1 the scenario
8-day values are peak_decline 600, plateau 740 (≈ the current 94.0/day × 8 minus a small dip),
continued_trend 810, reacceleration 1050, with §4 weights 0.09 / 0.19 / 0.52 / 0.20. Cumulative mass
in that order: 0.09, 0.28, 0.80, 1.00 → the 0.50 quantile lands inside the `continued_trend` block →
median ≈ 800–810. Adopted **805** ✔. Mean = 0.09×600 + 0.19×740 + 0.52×810 + 0.20×1050 =
54 + 140.6 + 421.2 + 210 = **826**, above the median — the upward skew carried in the bands
(hi90 1180 is +375 above the median; lo90 520 is −285 below).
At +4 the scenario 7-day values are peak_decline 480, plateau 658 (= the current weekly level),
continued_trend 830, reacceleration 1350, with weights 0.19 / 0.24 / 0.42 / 0.15 → cumulative
0.19, 0.43, 0.85, 1.00 → the 0.50 quantile falls just inside `continued_trend`, ~17% into a block
running ≈ 700→1000 → median ≈ 750–800. Adopted **790** ✔. Mixture mean =
0.19×480 + 0.24×658 + 0.42×830 + 0.15×1350 = 91.2 + 157.9 + 348.6 + 202.5 = **800**, again just
above the median, matching the right-skewed band [530, 1090] / [265, 1670].

**Central path (deaths).** Deaths lag cases by ~1 week. Observed same-interval death:case ratio (the
marginal reported CFR): 0.584 (w/e 07-12), 0.539 (07-19), 0.498 (07-26 adj), 0.500 (08-02),
**0.525** (08-09), **0.557** (08-10→08-15). Two anchors pull in opposite directions — the ratio has
drifted up for two weeks (death-side catch-up), but in an *accelerating* epidemic with a one-week
death lag it should drift *down*. Adopted marginal CFRs are the compromise **0.547, 0.543, 0.541,
0.540**:
- +1: 805 × 0.547 = 440.3 → **440**
- +2: 755 × 0.543 = 410.0 → **410**
- +3: 785 × 0.541 = 424.7 → **425**
- +4: 790 × 0.540 = 426.6 → **425**
Cumulative deaths: 2325+440 = **2765**; +410 = **3175**; +425 = **3600**; +425 = **4025**.
Implied death daily rates 55.0 (8-day blend), 58.6, 60.7, 62.1 vs 52.3 now — slower growth than
cases, reflecting that part of the 52.3 is death-side backfill (§7).

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 2325/4945 = **47.02%**. History: 44.90% (08-02),
  45.90% (08-09), 46.60% (08-11), 47.02% (08-15) — rising ~+0.4–0.5 pp/week and decelerating.
- 7-day-lagged: 2325/4381 = 53.1%; 2011/3802 = 52.9%; 1707/3262 = 52.3%.
- Outcome-based (resolved only): 2325/(2325+1040) = **69.1%** — inflated because recoveries lag.
- Forecast marginal CFR on the increments: 0.547, 0.543, 0.541, 0.540 — all inside the observed
  same-interval range 0.498–0.584 ✔ (close to the most recent 0.557).
- Forecast cumulative CFR path: 2765/5750 = 48.09% → 3175/6505 = 48.81% → 3600/7290 = 49.38% →
  4025/8080 = 49.81%, i.e. +1.07, +0.72, +0.57, +0.47 pp per step — a decelerating rise, matching the
  observed pattern (the last observed step was 45.90% → 47.02% = +1.12 pp) ✔.
- Band corners at +4 stay in band. Marginal on the 4-interval increments: lo90 995/1840 = **0.541**,
  lo50 1380/2545 = **0.542**, hi50 2060/3800 = **0.542**, hi90 2730/5020 = **0.544** — all inside
  0.498–0.584 ✔. Cumulative: lo90 3320/6785 = 48.9%, lo50 3705/7490 = 49.5%, hi50 4385/8745 = 50.1%,
  hi90 5055/9965 = 50.7% ✔.

**Intervals.** Banded on the cumulative **increment**, so cumulative ≥ anchor at every quantile by
construction. Case increment medians 805 / 1560 / 2345 / 3135; death increment medians
440 / 850 / 1275 / 1700.
- Case increments: +1 50% [680, 940] (−15.5%/+16.8%), 90% [520, 1180] (−35.4%/+46.6%);
  +2 50% [1330, 1810], 90% [1030, 2260]; +3 50% [1950, 2790], 90% [1450, 3620];
  +4 50% [2545, 3800] (−18.8%/+21.2%), 90% [1840, 5020] (−41.3%/+60.1%).
- Weekly-`new` bands are relatively wider than the cumulative-increment bands at later horizons,
  since a single interval's count is noisier than a multi-interval aggregate: +4 new 790
  [530, 1090] / [265, 1670].
- The bands are **wider than last run in both directions** and deliberately so: the prior +1 hi90 was
  only +56% above its median and the outcome still exceeded it. Here +1 hi90 is +46.6% above the
  median on an already-higher median (805 vs 505); the +1 90% band [520, 1180] spans 65–147 cases/day
  against 94.0 observed. The upside is not arithmetically bounded (14673 suspects remain in the
  investigation queue and the 07-22 batch was worth +291 cases in a day); the downside is bounded by
  the fact that a rate cannot fall below zero and that the observed 6-day rate is 94.0/day.
- The sum of the four `new` medians equals the +4 cumulative increment exactly: 805+755+785+790 =
  3135 ✔ (cases); 440+410+425+425 = 1700 ✔ (deaths).

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29 and 06-02/04/05), one further case 2026-06-21, then
**37 consecutive zero days** to the feed end 2026-07-28. Snapshot: imported 15, local 5 (onward
transmission did occur), 0 active contacts, 821/831 contacts completed 21-day follow-up (98.8%),
594/604 alerts verified (98.3%), 0 admissions, 18 recovered + 2 deaths = 20. Uganda CFR = 2/20 =
**10%**; tests per confirmed case = 2482/20 = **124**.

Zero-week count: weeks ending 06-28, 07-05, 07-12, 07-19, 07-26 are *observed* zeros; 08-02, 08-09,
08-16 are carried-forward zeros — **8 consecutive zero weeks**, 58 days since the last case.

**The hazard is set from Uganda's own realised record, not from DRC incidence alone.** Nine distinct
case-arrival days occurred in DRC's outbreak weeks 1–6, then **zero in the following eight weeks**,
while DRC's weekly incidence rose from 240 to 658 (×2.74). That is direct in-repo evidence that
Uganda's border/alert apparatus (5465 travellers screened, 604 alerts / 594 verified) cut the
importation hazard by far more than the force of infection rose. Empirically, 0 events in 8 weeks
gives a Jeffreys-style weekly point estimate ≈ 0.5/8 ≈ 0.06. Set against that, DRC is now
*accelerating* (§3.1, §4) — which is why the hazard is raised slightly from last run's 0.085–0.090
rather than cut:
weekly importation hazard **0.095 (+1, 8-day interval), 0.090, 0.095, 0.100**.
Cumulative hazard H = 0.095, 0.185, 0.280, 0.380 → P(no new case by +k) = exp(−H) =
0.9094, 0.8311, 0.7558, 0.6839 → **P(≥1 new case) = 0.091, 0.169, 0.244, 0.316**.

Detected introductions cluster (index + household); cluster-size distribution {1: 0.50, 2: 0.25,
3: 0.15, ≥4: 0.10}, mean 1.85 — anchored on Uganda's realised 15 imported + 5 local.

Quantiles of cumulative new cases (smallest x with P(≤x) ≥ q):
- +1: P(≤0) = 0.909 → 25th/50th/75th = 0; P(≤1) = 0.909 + 0.091×0.50 = 0.955 → 95th = 1.
- +2: P(≤0) = 0.831 → 75th = 0; P(≤1) = 0.916; P(≤2) = 0.958 → 95th = 2.
- +3: P(≤0) = 0.756 → 75th = 0 (just); P(≤1) = 0.878; P(≤2) = 0.939; P(≤3) = 0.975 → 95th = 3.
- +4: P(≤0) = 0.684 < 0.75 → 75th = 1; P(≤1) = 0.842; P(≤2) = 0.921; P(≤3) = 0.968 → 95th = 3.
Adopted cum cases hi50 = 20, 20, 20, **21** and hi90 = **22, 22, 23, 23**; weekly-`new` hi90 held at
**2** at every horizon (deliberately **not** collapsed to zero). The +1 hi90 of 22 is one above the
strict 0.955 quantile boundary because the dashboard has now not refreshed for **21 days**: an event
in late July or the first half of August would appear nowhere in the repo and could surface inside
the +1 window as a small cluster.

Deaths: a death can only arise from a new case (all 20 current cases resolved). P(death | new case) ≈
0.10–0.30 (Uganda's own 2/20 = 0.10, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.316 × 0.25 ≈ **0.079**. Median 0 new / 2 cumulative at every horizon;
new-death hi90 = 1 and cum-death hi90 = 3 held at every horizon including +1, justified by the
21-day feed staleness rather than by the importation hazard alone (which gives only 0.023 at +1).

Non-median quantiles for Uganda are **marginal** (per-row) rather than path-additive: e.g. cum cases
hi50 = 21 at +4 while every `new` hi50 = 0, because P(≥1 in the +4 interval alone) = 1−exp(−0.100) =
0.095 < 0.25. This is stated rather than forced into false additivity.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k
versus now (endpoint, not the extreme touched; up-then-down → plateau).

**Operational bin definitions.** The regime at the anchor is read as **sustained growth** — daily
confirmation rate 77.1 → 82.7 → 94.0; 6-week trend +12.8%/week; Rt proxy 1.27–1.29. Bins, on net
change in the weekly level at +k vs the ~658/week (94.0/day) level now:
- `continued_trend` — growth continues at broadly the current pace (net ≈ +5…+25% at +1;
  +15…+55% at +4);
- `plateau` — growth stalls, net near-zero (roughly −10…+5% at +1; −15…+15% at +4);
- `peak_decline` — the curve peaks and enters a sustained fall (net < −10% at +1; < −15% at +4);
- `reacceleration` — a clear net step **up** beyond the current corridor (> +25% at +1; > +55% at +4)
  — a 07-22-style batch release, a new geographic extension, or backlog flush from the 14673-deep
  investigation queue.
The `continued_trend` / `reacceleration` boundary is soft by construction — both point up — which is
why neither exceeds 0.52 at any horizon, and why the two together (0.72 at +1, 0.57 at +4) carry the
growing story that the numbers median encodes.

**DRC cases.**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.52 | 0.20 | 0.19 | 0.09 | 0.48 |
| +2 | 0.48 | 0.19 | 0.21 | 0.12 | 0.52 |
| +3 | 0.45 | 0.17 | 0.23 | 0.15 | 0.55 |
| +4 | 0.42 | 0.15 | 0.24 | 0.19 | 0.58 |

Each row sums to 1.00 and `continued_trend + any_substantial_change = 1`.
- `reacceleration` is 0.20 at +1 — the highest it has been in this forecast series — because the
  investigation queue's last reading (14673 on 08-05) is 2.97× cumulative confirmations, the 07-22
  batch demonstrates the release mechanism, and three of the last four SitReps shipped mislabelled
  grids (a restatement of any of those is a plausible upward step landing inside the +1 window). It
  falls to 0.15 by +4 as the assumed growth-rate moderation dominates.
- `peak_decline` is deliberately **low at +1 (0.09)** — the prior run set 0.12 on a decline that
  turned out to be a draft artifact, and there is currently no observed downturn at all. It climbs to
  0.19 at +4 because recovery throughput has nearly doubled (16.8 → 30.5/day) and a genuine turn
  within four weeks is credible.
- `plateau` rises 0.19 → 0.24: the single most likely mechanism for a break in the current path over
  a month is growth stalling near the current level rather than reversing sharply.

**DRC deaths.** Deaths lag cases ~1 week and the death series is later to bend, so every death-side
`any_substantial_change` is set **strictly below** the case-side value at the same horizon.

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.56 | 0.18 | 0.17 | 0.09 | 0.44 |
| +2 | 0.52 | 0.17 | 0.19 | 0.12 | 0.48 |
| +3 | 0.49 | 0.15 | 0.21 | 0.15 | 0.51 |
| +4 | 0.46 | 0.14 | 0.22 | 0.18 | 0.54 |

Death `any` (0.44, 0.48, 0.51, 0.54) < case `any` (0.48, 0.52, 0.55, 0.58) at every horizon ✔.
A further specific reason for the extra death-side inertia: the death column for 08-12/13/14 was
unusable, so the death-side "current regime" rests on two clean endpoints only — less resolution to
detect a bend either way within one week.

**Uganda.** Current regime: zero reported incidence for 8 weeks with a verified-closed chain
(0 active contacts, 98.8% follow-up completion, 20/20 resolved, 58 days since the last case).
- `continued_trend` = containment holds (still zero) — dominant, but weakening slightly with horizon.
- `reacceleration` = net upward move off zero (re-importation or a resurfacing chain) — the dominant
  alternative, growing with the horizon as the hazard accumulates.
- `plateau` = a case or two appears and incidence settles at a very low non-zero level.
- `peak_decline` = near-vacuous prospectively for a country already at zero → held at 0.01
  (interior, not 0.00).

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.92 | 0.05 | 0.02 | 0.01 | 0.08 |
| +2 | 0.85 | 0.11 | 0.03 | 0.01 | 0.15 |
| +3 | 0.78 | 0.17 | 0.04 | 0.01 | 0.22 |
| +4 | 0.72 | 0.22 | 0.05 | 0.01 | 0.28 |

Case-side `any` (0.08, 0.15, 0.22, 0.28) is deliberately just **below** the numbers model's
P(≥1 new case by +k) = 0.091, 0.169, 0.244, 0.316, because a single imported-and-isolated case is a
borderline "substantial change in dynamics". One hazard parameter, two views.

Uganda deaths: `any` = **0.04, 0.06, 0.09, 0.12** (continued_trend 0.96/0.94/0.91/0.88; reaccel
0.02/0.04/0.06/0.09; plateau 0.01/0.01/0.02/0.02; peak_decline 0.01 throughout). All ≤ the case-side
value ✔, and set a little above the pure product P(≥1 case) × P(death|case) = 0.023/0.042/0.061/0.079
to allow for a death hidden by the 21-day-stale feed.

These series are point-in-time, not cumulative, so they need not be monotone. Here DRC
`continued_trend` and `reacceleration` both fall with horizon while `plateau` and `peak_decline`
rise — mass migrating from "growing" toward "flattening/falling" as the horizon lengthens, which the
endpoint definition permits.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` and 5 are
   `local_cases` — cross-border spread from DRC has already happened, repeatedly, and produced onward
   generations. P(onward | importation) is demonstrably not small.
2. *Base rate (in-repo):* across ~13.7 weeks in which DRC reached 4945 confirmed cases, **exactly
   one** country outside DRC recorded a case (Uganda), all of those importations in the first ~6
   weeks (last Uganda case 2026-06-21). **Zero of the nine current neighbours has recorded a case in
   14 weeks.** A strong empirical brake on per-neighbour probabilities.
3. *Force of infection (in-repo):* DRC weekly incidence is now **~658** vs ~475 assumed last run
   (×1.38) and ×2.74 the 240/week that prevailed in the week of Uganda's last importation; §3.1 says
   **growing**, and §4 puts 0.72 of the +1 mass on continued-growth-or-faster. Every per-neighbour
   +4 importation probability is therefore scaled **up ×1.25** from the 2026-08-11 run — less than
   the ×1.38 incidence ratio, because a fourteenth consecutive zero-neighbour week accrued in the
   meantime (Rwanda 0.072 → 0.090, South Sudan 0.063 → 0.079, ANY 0.288 → 0.348).
4. *Corridor geography:* inferred from (1) — the DRC epicentre must sit on a corridor with strong
   movement to Uganda. The repo has **no sub-national DRC data**, so the neighbour rank ordering by
   corridor proximity is a **structural prior**, as is relative control/preparedness (Rwanda and
   Kenya rated high-capacity; South Sudan and CAR low-capacity).
5. *Demonstrated interruption (in-repo):* 5465 travellers screened, 604 alerts of which 594 verified
   (98.3%), 831 contacts listed with 821 completing 21-day follow-up (98.8%) — active border/alert
   control is in place regionally and appears to have worked, which is why every per-neighbour 4-week
   importation probability stays below 0.10.

**Construction.** A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the **cumulative forecast DRC incidence** in each window (from §3.1:
805, 1560, 2345, 3135 → fractions **0.257, 0.498, 0.748, 1.000**). This makes the spillover CSV a
mechanical function of the numbers CSV.

| neighbour | rationale (structural prior where noted) | imported +4 | local f_max |
|---|---|---|---|
| Rwanda | direct eastern-DRC border, densest formal cross-border traffic; strong response capacity partly offsets | 0.090 | 0.25 |
| South Sudan | borders NE DRC and N Uganda; weak surveillance, high informal movement | 0.079 | 0.45 |
| Burundi | South Kivu border, dense movement | 0.059 | 0.35 |
| Kenya | no DRC land border; exposure via the Uganda corridor + regional transit hub; strong detection | 0.045 | 0.25 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.039 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.029 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.029 | 0.32 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.025 | 0.30 |
| Angola | south-western DRC border, farthest | 0.020 | 0.30 |

Σ p_i at +4 = 0.090+0.079+0.059+0.045+0.039+0.029+0.029+0.025+0.020 = **0.415**.

`ANY_NEIGHBOUR` imported = 1 − ∏(1−p_i), computed exactly from the rounded per-neighbour values:
- +1: 0.977×0.980×0.985×0.988×0.990×0.993×0.993×0.994×0.995 = 0.899616 → **0.100**
- +2: 0.955×0.961×0.971×0.978×0.981×0.986×0.986×0.988×0.990 = 0.813112 → **0.187**
- +3: 0.933×0.941×0.956×0.966×0.971×0.978×0.978×0.981×0.985 = 0.727626 → **0.272**
- +4: 0.910×0.921×0.941×0.955×0.961×0.971×0.971×0.975×0.980 = 0.652059 → **0.348**
Bounds `max_i p ≤ ANY ≤ Σ_i p` hold at every horizon: +1 0.023 ≤ 0.100 ≤ 0.105;
+2 0.045 ≤ 0.187 ≤ 0.204; +3 0.067 ≤ 0.272 ≤ 0.311; +4 0.090 ≤ 0.348 ≤ 0.415 ✔.

`local_transmission` = imported × f_max × lag_k, where f_max is the structural-prior
P(onward | imported) capacity ranking above and lag_k = (0.45, 0.68, 0.86, 1.00) accounts for the
~1–2 week delay to a second generation. Worked examples: South Sudan +2 = 0.039 × 0.45 × 0.68 =
0.0119 → 0.012; Rwanda +4 = 0.090 × 0.25 × 1.00 = 0.0225 → 0.023; Angola +1 = 0.005 × 0.30 × 0.45 =
0.0007 → 0.001 (floored at 0.001 to stay interior).
`ANY_NEIGHBOUR` local by the same product formula on the rounded locals:
- +1: Σ = 0.016, ∏(1−p) = 0.984109 → **0.016** (bound 0.004 ≤ 0.016 ≤ 0.016 ✔)
- +2: Σ = 0.047, ∏(1−p) = 0.953928 → **0.046** (0.012 ≤ 0.046 ≤ 0.047 ✔)
- +3: Σ = 0.090, ∏(1−p) = 0.913385 → **0.087** (0.023 ≤ 0.087 ≤ 0.090 ✔)
- +4: Σ = 0.141, ∏(1−p) = 0.867193 → **0.133** (0.036 ≤ 0.133 ≤ 0.141 ✔)
`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no
probability is 0.000 or 1.000 (minimum 0.001, maximum 0.348).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-08-15, no horizons)

**Signal 1 — observed-vs-expected CFR.** Reported confirmed CFR = 2325/4945 = **47.02%**; on the
resolved cohort 2325/(2325+1040) = **69.09%**; marginal same-interval 314/564 = **55.67%**. The only
in-repo counterfactual for a well-ascertained, early-treated BDBV cohort is Uganda: 2/20 = **10%**
(18/20 recovered, all cases detected via screening/contact tracing, 2482 tests for 20 confirmed = 124
tests per case). The DRC-vs-Uganda gap (0.56 vs 0.10) cannot plausibly be all care quality; a large
part must be selective confirmation of severe/fatal presentations in DRC.

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) is direct evidence of a standing pool of deaths not
confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and remains in `missing_columns` for every subsequent INSP fallback — the suspected-death
channel is itself invisible, now for **five weeks**.

**Signal 3 — testing / lab backlog: now unobservable.** `national_suspected_cases_under_investigation`
has no reading after **2026-08-05 (14673)**; the mirror's `latest_date` for that column is 2026-08-04
(13393). Ratio to cumulative confirmations 14673/4945 = **2.97 : 1** (was 3.49 : 1 last run) — but
the numerator is 10 days stale while the denominator kept growing, so this apparent improvement is an
artifact of the stale numerator and **cannot be read as ascertainment improving**. Last run treated a
decelerating queue as evidence for a real turn; that inference is retracted along with the turn.

**Signal 4 — care-seeking / isolation access: the prior run's "improvement" was a draft artifact.**
`national_suspected_cases_in_isolation` read 674 (08-04), **595 (08-08)**, 704 (08-09), 716 (08-10),
570 (08-11), then nothing. The 595 that drove last week's upward revision rebounded to 704/716 within
two days. Occupancy is back inside its month-long 570–780 band, i.e. **pinned**, which is the
signature of a capacity ceiling rather than of reduced pressure. This is the main reason DRC's
reporting rate is revised **down** this run.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — publication-pipeline degradation: worse than last run.** SitReps n°83 (08-05, only the
queue), n°84 (08-06, garbage grid), n°85 (08-07, nothing parsed), and now n°90/91/92 (08-12/13/14)
all shipped mislabelled or implausible death/recovered values (§1.1). Since 2026-08-05 **no** SitRep
has carried suspected-case, suspected-death, isolation or investigation indicators. The channel
through which ascertainment is measured is presently unstable, and the mirror lags the direct SitRep
by four days.

**Triangulation → one reporting-rate distribution per country × metric.** Signals 3 and 4 no longer
support the small upward revision made last run, Signal 6 has deteriorated, and case incidence has
risen ~14% in a week (more incidence chasing the same confirmatory capacity). DRC's rates are
therefore revised **down** from the 2026-08-11 run, with bands as wide as before.
- **DRC cases:** reporting_rate median **0.455** (was 0.480), 50% 0.370–0.555, 90% 0.275–0.685 →
  underreporting_rate 0.545 (0.445–0.630; 0.315–0.725), underreporting_factor 1/0.455 = **2.20**
  (50% 1.80–2.70; 90% 1.46–3.64).
- **DRC deaths:** better ascertained than cases (fatal cases are conspicuous, post-mortem swabbing
  exists, and Signal 2 shows they are eventually retro-confirmed): reporting_rate median **0.620**
  (was 0.640) (0.530–0.715; 0.410–0.830) → underreporting_rate 0.380 (0.285–0.470; 0.170–0.590),
  factor **1.61** (1.40–1.89; 1.20–2.44).
  Implied true CFR = 0.4702 × (0.455/0.620) = 0.4702 × 0.7339 = **0.3451** — the reported 47.0%
  overstates the true CFR by ~1.36×, and ~35% for BDBV with saturated care sits sensibly between
  Uganda's well-managed 10% and the reported confirmed-cohort 47.0–69.1%. This is the quantitative
  link to the CFR path in §3.1.
- **Uganda cases:** reporting_rate median **0.850** (was 0.870) (0.775–0.905; 0.640–0.955) →
  underreporting_rate 0.150, factor **1.18** (1.10–1.29; 1.05–1.56). Nudged *down* despite three more
  zero weeks, because the dashboard has now not refreshed for **21 days**: an unrecognised community
  chain outside the traced network would be invisible for longer than at any prior run. The residual
  undercount reflects that possibility, not missed contacts (0 active contacts, 98.8% completion).
- **Uganda deaths:** reporting_rate median **0.920** (0.870–0.955; 0.760–0.978) →
  underreporting_rate 0.080, factor **1.09** (1.05–1.15; 1.02–1.32).

"Uganda ≤ DRC" is read as **Uganda's underreporting ≤ DRC's underreporting** (equivalently Uganda's
reporting_rate ≥ DRC's). This is the only reading consistent with the data: 0 active contacts, 98.8%
contact follow-up completion, 98.3% alert verification, 124 tests per confirmed case, 20/20 outcomes
resolved and 5465 travellers screened, versus DRC's ≥14673-deep investigation queue, absent
contact-tracing metrics and six unparseable or mislabelled SitReps in eleven days. Holds:
0.150 < 0.545 and 0.080 < 0.380 ✔.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r, hi50_u = 1 − lo50_r, etc.);
`underreporting_factor` quantiles are the inverted-and-mirrored ones (lo50_f = 1/hi50_r,
hi90_f = 1/lo90_r, etc.). No reporting_rate reaches 1.000 (maximum 0.978).

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-08-16)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ (and ≥) the §6 `underreporting_rate` for the same country/metric, the small
excess being backfill that lands after +4.

**Structural note — right-truncation.** The cohort week is Mon 2026-08-10 → Sun 2026-08-16. DRC data
covers 08-10 → **08-15** only: **6 of 7 days observed**, with Sunday 08-16 structurally missing. On
top of that, three of the six observed days (08-12, 08-13, 08-14) shipped mislabelled death/recovered
columns, so for **deaths** only two of the six days are cleanly anchored. Two distinct components: a
1-day calendar gap plus ordinary notification/confirmation delay, with an extra allowance for the
unstable publication pipeline.

**DRC delay shape (from the data).** Lumpy, not smooth. The 07-22 event added +369 cases on a clean
base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean days ≈ **0.53 of a clean week**; and +236
deaths on a clean base of ~39/day → ≈ 197 retrospective deaths ≈ 5.1 clean days ≈ **0.72 of a clean
week**. The retrospective uplift is proportionally *larger* for deaths than for cases. A second,
smaller in-repo example arrived this week: 08-09 added +172 cases against a ~90/day base ≈ **+80
catch-up in one day ≈ 0.12 of a week**, correcting the 08-08 draft — evidence that a meaningful part
of the delay is recovered within 24 hours. `outdated_INSP_reports.csv` (3 supersessions, newest moved
2026-07-28) confirms catch-up arrives in batches, mostly within ~1–2 weeks, with a thin tail.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 4945 − 4381 = **564** (6 of 7 days).
- Calendar-complete estimate = 564 × 7/6 = 658.0 → **658** (adds the missing 08-16 at 94.0/day).
- R_ever (eventual reported for that week) = 658 × **1.32** = 868.6 → **869**. The 1.32 uplift sits
  between the 07-22 batch's implied ×1.53 and no-further-reconciliation ×1.00; it is marginally above
  last run's 1.30 because the pipeline is now worse (three mislabelled grids inside this very week)
  and the investigation queue's growth is unobservable, so less can be ruled out.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 869 / 0.455 = 1909.9 →
  **1910**.
- `unreported_this_week` = 1 − R_now/T = 1 − 564/1910 = 1 − 0.29529 = 0.70471 → adopted **0.705**.
- Permanent shortfall = 1 − 0.455 = 0.545 (= §6's underreporting_rate).
  `still_unreported_+4` = **0.565** (0.020 above the permanent floor = the post-+4 tail).
- Total recoverable within 4 weeks = 0.705 − 0.565 = **0.140**.
- Split, front-loaded because the missing 08-16 day arrives with the very next SitRep and the 08-09
  episode shows same/next-day correction is real: 55/25/12/8% → **0.077, 0.035, 0.017, 0.011**
  (sum 0.140 exactly).
- Recursion: 0.705 − 0.077 = 0.628 → −0.035 = 0.593 → −0.017 = 0.576 → −0.011 = **0.565** ✔
  (≥ 0.545 ✔).

**DRC deaths arithmetic.**
- R_now = 2325 − 2011 = **314** (6 of 7 days).
- Calendar-complete = 314 × 7/6 = 366.3 → **366**.
- R_ever = 366 × **1.46** = 534.4 → **534** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry above, and because four of the seven cohort days carry no usable death reading).
- T = 534 / 0.620 = 861.3 → **861**.
- `unreported_this_week` = 1 − 314/861 = 1 − 0.36470 = 0.63530 → adopted **0.635**.
- Permanent shortfall = 1 − 0.620 = 0.380; `still_unreported_+4` = **0.403** (tail 0.023).
- Recoverable = 0.635 − 0.403 = **0.232** (larger than for cases). Split 46/27/16/11% →
  **0.107, 0.063, 0.037, 0.025** (sum 0.232 exactly).
- Recursion: 0.635 − 0.107 = 0.528 → −0.063 = 0.465 → −0.037 = 0.428 → −0.025 = **0.403** ✔
  (≥ 0.380 ✔).

**Uganda.** The dominant truncation is *reporting cadence*, not ascertainment. The dashboard is
as-of 2026-07-28 with `dashboard_updated_relative` = **"Updated 21 days ago"**, the case series still
ends 2026-07-28, and the 07-21 and 07-28 snapshot rows remain byte-identical across all 15 fields —
so **0 of the 7 cohort-week days (08-10 → 08-16) are observed**, and the feed has now demonstrably
stalled for three weeks. A Uganda case occurring in that window would appear nowhere in the repo.
Uganda therefore has a **high recoverable fraction and a low permanent fraction** — the mirror image
of DRC.
- Cases: `unreported_this_week` = **0.850** (raised from 0.800 → 0.820 → 0.850 as the staleness grew
  from 7 → 10 → 21 days). Permanent shortfall = 0.150; `still_unreported_+4` = **0.170** (tail 0.020,
  reflecting the real possibility that the dashboard stays stalled beyond +4). Recoverable =
  0.850 − 0.170 = **0.680**, split 45/28/17/10% → **0.306, 0.190, 0.116, 0.068** (sum 0.680 exactly).
  Recursion: 0.850 − 0.306 = 0.544 → −0.190 = 0.354 → −0.116 = 0.238 → −0.068 = **0.170** ✔
  (≥ 0.150 ✔).
- Deaths: `unreported_this_week` = **0.860** (marginally above cases: a death in a stalled feed is
  equally invisible, and Uganda publishes no separate mortality channel). Permanent = 0.080;
  `still_unreported_+4` = **0.100** (tail 0.020). Recoverable = 0.760, split 48/28/15/9% →
  **0.365, 0.213, 0.114, 0.068** (sum 0.760 exactly).
  Recursion: 0.860 − 0.365 = 0.495 → −0.213 = 0.282 → −0.114 = 0.168 → −0.068 = **0.100** ✔
  (≥ 0.080 ✔).

All `still_unreported_fraction` medians are non-increasing in the horizon; all fractions lie in
[0, 1]; the identity `unreported_this_week = Σ late_report_+k + still_unreported_+4` holds exactly at
the median for all four country × metric combinations.

---

## 8. Cross-deliverable coherence (the point of the combined pass)

1. **Numbers ↔ turning points.** The numbers median grows throughout (805 → 755 → 785 → 790 per
   interval, i.e. a daily rate rising 94.0 → 113.0), so the turning-point CSV puts
   `continued_trend + reacceleration` = 0.72 at +1 and 0.57 at +4, and holds `peak_decline` at only
   0.09 at +1. The explicit four-scenario mixture in §3.1 reproduces the adopted medians (805 at +1,
   790 at +4) from exactly those weights, and reproduces the upward skew of the bands (mixture mean
   826 > median 805 at +1; 800 > 790 at +4). **No turning point is imposed anywhere**, consistent
   with §4. Uganda: numbers P(≥1 new case by +k) = 0.091/0.169/0.244/0.316 and turning-point case
   `any` = 0.08/0.15/0.22/0.28 come from the same hazard, the latter shaded down because a single
   isolated importation is a borderline regime change.
2. **Numbers ↔ underreporting.** DRC's reporting rate was revised **down** (cases 0.480 → 0.455,
   deaths 0.640 → 0.620) and the numbers intervals were **widened** correspondingly: the +1 case 90%
   band is now [520, 1180] = [−35%, +47%] against last run's [−33%, +56%] on a median 59% higher, and
   the +4 90% band spans 1840–5020 on a 3135 increment. The case-vs-death ascertainment gap
   (0.455 vs 0.620, ratio 0.734) is exactly what makes the reported CFR of 47.0% imply a true CFR of
   34.5%, and the forecast marginal CFR path (0.547 → 0.540) sits inside the observed 0.498–0.584
   band and just below the most recent observation (0.557) — i.e. deaths are forecast to be
   *slightly* better ascertained relative to cases going forward, which is the same statement as the
   0.455/0.620 gap narrowing marginally.
3. **Late-reporting ↔ underreporting.** `still_unreported_+4` ≥ `underreporting_rate` in all four
   country × metric pairs, by a deliberately small tail: DRC cases 0.565 vs 0.545 (+0.020); DRC
   deaths 0.403 vs 0.380 (+0.023); Uganda cases 0.170 vs 0.150 (+0.020); Uganda deaths 0.100 vs 0.080
   (+0.020). Same order of magnitude throughout, and the recoverable backfill (0.140 / 0.232 /
   0.680 / 0.760) is **not** double-counted as permanent undercount — it is defined as the difference
   between the truncation-inflated `unreported_this_week` and the permanent floor.
4. **Late-reporting ↔ numbers.** DRC `unreported_this_week` is large (0.705 cases, 0.635 deaths) and
   the +1 interval contains the still-unobserved Sunday 08-16, so the +1 bands are the widest
   *relative* near-term bands this series has carried (90% = −35%/+47%). Conversely, the lesson from
   the 08-08 draft is written in explicitly: **a low 6-day reading is now treated as truncation until
   proven otherwise**, which is why §3.1 does not read any dip as a turn and why the current
   6-day-based rate of 94.0/day is used at face value rather than shaded down. Uganda's enormous
   `unreported_this_week` (0.850/0.860) is the direct justification for holding cum-case hi90 at 22
   at +1 (one above the strict quantile) and new-death hi90 at 1 at every horizon.
5. **Spillover ↔ the rest.** Same affected set (DRC; Uganda), same anchor (2026-08-15), same horizon
   dates. The +1…+3 scaling fractions (0.257, 0.498, 0.748) are the numbers CSV's own cumulative case
   increments divided by the +4 increment, so a change in §3.1 propagates mechanically. The ×1.25
   uplift on every +4 importation probability is the direct consequence of §3.1's re-acceleration and
   §4's growth-weighted regime mass — rising incidence near the eastern border lifts Rwanda (0.090),
   South Sudan (0.079) and Burundi (0.059) most, and Uganda's own re-importation hazard in §3.2 was
   raised on the same logic (0.085–0.090 → 0.095–0.100 per interval). The 14-week zero-neighbour base
   rate and the demonstrated screening/alert apparatus keep the uplift below the raw incidence ratio.

**One-line story.** Reported confirmed BDBV incidence in DRC is still growing — ~658 cases and ~366
deaths in the week to 2026-08-16, a daily confirmation rate of 94/day and an Rt proxy near 1.27–1.29
— so the four-week central path adds ~3135 cases and ~1700 deaths to reach ~8080 / ~4025 by
2026-09-13, with growth-regime probabilities dominant, DRC reporting rates around 0.46 (cases) and
0.62 (deaths) that make the true epidemic roughly twice the reported one, a heavily truncated current
week that backfills only partially, and a modest but rising ~35% four-week chance that at least one
of the nine neighbours records an imported case.
