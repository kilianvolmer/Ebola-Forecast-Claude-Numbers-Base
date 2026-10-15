# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-08-11

One shared frame, five reconciled deliverables. Every figure is derived by hand from the in-repo
files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits) are explicitly flagged as
**structural priors**.

**Headline change vs the 2026-07-28 and 2026-08-04 priors: the DRC reported series has now turned
down, and for the first time a turning point is imposed on the central path.** Batch-adjusted weekly
confirmed cases went 460 (w/e 07-19) → ~548 (w/e 07-26) → 540 (w/e 08-02) → **~475** (w/e 08-09,
extrapolated from 6 observed days), and weekly confirmed deaths 248 → ~273 → 270 → **~244**. Four
independent in-repo indicators turned at the same time (daily confirmation rate, suspected-cases in
isolation, daily suspect flow, growth of the investigation queue). The prior run's +1 median of 560
new cases for the week to 08-09 sits **above** the realised ~475: a second consecutive over-forecast,
which is treated as calibration evidence and is why the central path is now a decline rather than a
plateau.

**Prior-run calibration check.** The 2026-08-04 forecast's +1 (w/e 2026-08-09) medians were 560 new
cases → cumulative 4362, and 275 new deaths → cumulative 1982, with 50% bands [4282, 4447] and
[1942, 2027]. The realised 6-of-7-day cumulative at 2026-08-08 is **4209 / 1916**, i.e. below every
quoted cumulative quantile including lo90 (4172 for cases — 4209 is just above it; 1887 for deaths —
1916 is just above it). Adding one day at the observed rate (~68 cases, ~35 deaths) gives ~4277/1951
for a complete week, i.e. right at the prior's lo90–lo50 boundary. Two consecutive runs have
over-forecast; the growth assumption is therefore cut from "+4% then flat" to **−7% to −9% per week**.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus daily suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-08-08** (78 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps via the GitHub mirror `INRB-UMIE/BDBV2026-Data`. `latest_date` **2026-08-08** with `latest_value` 4209 (cases), 1916 (deaths), 828 (recovered), 595 (in isolation); `national_suspected_cases_under_investigation` latest 2026-08-04 = 13393; `national_cumulative_suspected_deaths` still stale at 2026-07-11 = 91. INSP gap-fallbacks logged for 07-12, 07-14, 07-21, 07-24, **08-05** (only `under_investigation` = 14673, SitRep n°83) and **08-06** (SitRep n°84, garbage grid: cases "5", deaths "53", recovered "3"); `insp_fallback` for **08-07** (SitRep n°85) has `values: {}` and `grid_indicators_found: []` — nothing parsed |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative 20 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots @2026-07-21 and @2026-07-28, still **byte-identical**: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, persons tested 2482, travellers screened 5465, inbound 2105 / outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 10 days ago"** (was "7 days ago" last run), `case_series_end` 2026-07-28, `case_series_rows` 66 → the Uganda feed has **not refreshed** since the last run and its content is ~14 days stale relative to 2026-08-11 |
| `data/processed/outdated_INSP_reports.csv` | 3 logged SitRep supersessions (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), newest moved 2026-07-28 — retrospective restatement is a documented feature of this series |
| `reasoning/2026-08-04_all-forecast.md` | Prior companion, used as a prior and a calibration check, not copied |
| `forecasts/all/numbers/2026-08-04.csv` | Prior +1 quantiles, scored against the realised 2026-08-08 observation (headline above) |

**Basis for all case/death forecasts: reported CONFIRMED counts** (DRC
`national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda `cumulative_confirmed_cases` /
`cumulative_deaths`). Suspected counts, isolation occupancy and the investigation backlog are used
only as ascertainment/capacity signals and are never added to the forecast target.

**Authority ordering and disagreements resolved.**
1. The 2026-08-06 row in the combined CSV (`5, 53, 3, 4, …, 2`) is **not usable**: it is the INSP
   gap-fallback for SitRep n°84 and its "cumulative" cases (5) are three orders of magnitude below
   the 08-04 value (3973) and below the 08-08 value (4209). It is a mis-parsed indicator grid and is
   **excluded** from every calculation. Likewise 2026-08-05 carries only
   `national_suspected_cases_under_investigation` = 14673, and 2026-08-07 (SitRep n°85) parsed
   nothing at all. The GitHub-mirrored INRB series (`latest_date` 2026-08-08) is the more
   authoritative source on the overlapping dates and is used for the anchor.
2. The prior run used an INSP-fallback `under_investigation` of 14466 for 2026-08-02; the current
   combined file carries **14050** for 2026-08-02 (mirrored series). The mirrored series is used
   throughout this run for internal consistency of that column, and the 14673 (08-05) fallback value
   is used as the latest available level. This restatement is itself flagged in §6 Signal 3.
3. There are no aggregator series in the repo, so no WHO-vs-aggregator reconciliation is needed;
   INSP/INRB (DRC) and the Uganda MoH dashboard are the only sources.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-08-11** (run context). Day-of-year check: 31+28+31+30+31+30+31 = 212 for
  2026-07-31, so 2026-08-11 = doy 223; 2026-01-01 is a Thursday, (223−1) mod 7 = 222 mod 7 = 5 →
  Thu+5 = **Tuesday**.
- **Week-ending day = Sunday — verified again.** 2026-08-02 = doy 214, (214−1) mod 7 = 3 → Thu+3 =
  Sunday ✔. The INSP series' Sundays 2026-05-17, 05-24, 05-31, 06-07, 06-14, 06-21, 07-05, 07-12,
  07-19, 07-26, 08-02 are all present (only 06-28 missing); 08-09 is the first Sunday not yet in the
  feed.
- **Affected countries = DRC, Uganda.** Uganda's chain is contained but the outbreak is not formally
  closed in any repo file, so it stays in the affected set ("a contained-but-not-closed chain still
  counts"). Evidence for containment: last new case 2026-06-21; 37 consecutive `new_confirmed_cases
  = 0` days to the feed end 2026-07-28; `active_contacts_under_follow_up` = 0; `current_admissions`
  = 0; 18 recovered + 2 deaths = 20 = all cases resolved; 821/831 contacts completed 21-day
  follow-up. The nominal 42-day clock from 2026-06-21 expired 2026-08-02, and 51 days have now
  elapsed — but the clock properly runs from the last case's second negative PCR / safe burial and no
  repo file records a declaration, so Uganda is retained with a much reduced hazard (§3.2). No
  medevac-only country appears in the data, so none is excluded on that ground.
- `anchor_date` = **2026-08-08** — the latest date with reliable cumulative confirmed cases and
  deaths (single shared value across all five CSVs).
  - DRC anchor: **4209 confirmed cases, 1916 confirmed deaths** (INRB/INSP mirror, 2026-08-08;
    also 828 recovered, 595 suspected in isolation).
  - Uganda anchor: **20 confirmed cases, 2 deaths**, carried forward from the 2026-07-28 feed end
    (justification above). The 11 days of carry-forward uncertainty is priced into Uganda's
    `unreported_this_week` (§7 — the largest values in that CSV) and its `hi90` bands (§3.2), not
    hidden.
- Horizons = the next four **Sunday** week-endings on/after 2026-08-11. 2026-08-09 falls *before* the
  forecast date and is therefore not a horizon; it is the late-reporting cohort week instead.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +0 | 2026-08-08 (= anchor) | 0 | — | — |
| +1 | 2026-08-16 | 8 | 08-09 → 08-16 | **8 days** |
| +2 | 2026-08-23 | 15 | 08-17 → 08-23 | 7 days |
| +3 | 2026-08-30 | 22 | 08-24 → 08-30 | 7 days |
| +4 | 2026-09-06 | 29 | 08-31 → 09-06 | 7 days |

  Because the anchor (Saturday 08-08) is not a week-ending, the **+1 interval is 8 days**, and the
  `new` value at +1 is that 8-day increment (it includes the unobserved Sunday 08-09). This is stated
  explicitly so the +1 `new` figure is not mistaken for a 7-day rate; all daily-rate arithmetic below
  is done per day and only then multiplied out.
- `current_week_ending` (late-reporting cohort) = **2026-08-09** — the most recent reporting week
  (Mon 2026-08-03 → Sun 2026-08-09). **6 of its 7 days are observed** (08-03 → 08-08); Sunday 08-09
  is structurally missing from the repo. So unlike the 2026-08-04 run there *is* calendar
  right-truncation again, on top of notification/confirmation delay — see §7.
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries: **Republic of the
  Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya**,
  plus the `ANY_NEIGHBOUR` aggregate.
- **No BDBV vaccine or therapeutic efficacy is assumed in-window** (nothing in the repo indicates
  any), so no pharmaceutical-driven decline is built into any median. The decline in the medians is
  read off observed reported-count behaviour plus observed non-pharmaceutical response indicators
  (falling isolation occupancy, high recovery throughput, decelerating alert queue), not from an
  assumed drug or vaccine effect.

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
| 2026-07-26 | 3262 | **839** (batch) | 1437 | **470** (batch) | 0.560 |
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | *4209 @08-08* | **407 in 6 d** | *1916 @08-08* | **209 in 6 d** | 0.514 |

\* interpolated. Last row is the partial cohort week (see §7).

**The 2026-07-22 reconciliation batch (carried from the prior run, re-verified).** Daily case
increments 07-18 +77, 07-19 +79, 07-20 +50, 07-21 +63, **07-22 +369**, 07-23 +68, 07-24 +102,
07-25 +125, 07-26 +62; deaths +37, +37, +32, +34, **+236**, +40, +45, +51, +32. The 07-22 step is
~5× any adjacent day with a within-batch death:case ratio 236/369 = 0.64, so it is a retrospective
reclassification, independently supported by the three supersessions in `outdated_INSP_reports.csv`.
Batch-adjusted w/e 07-26 = 470 cases over the 6 batch-free days = 78.3/day → **×7 = 548 cases/week**;
deaths 234/6 = 39.0/day → **×7 = 273 deaths/week**.

**Daily arithmetic for the cohort week (the new evidence).**
- 08-03: 3874 (+72 on 3802), deaths 1751 (+44)
- 08-04: 3973 (+99), deaths 1801 (+50)
- 08-05, 08-06, 08-07: no usable national cumulative (see §1) — but the 08-08 cumulative captures them
- 08-08: 4209 (+236 over the 4 days 08-05…08-08 = **59.0/day**), deaths 1916 (+115 over 4 days =
  **28.75/day**)
- First two days of the week: 171 cases / 2 = **85.5/day**; deaths 94/2 = **47.0/day**
- Whole observed 6 days: 407/6 = **67.8/day**; deaths 209/6 = **34.8/day**
- Extrapolating the missing Sunday at the 6-day rate: full-week equivalent **407 × 7/6 = 474.8 ≈ 475
  cases** and **209 × 7/6 = 243.8 ≈ 244 deaths**.

**Growth.**
- Daily confirmation rate by week: 78.3 (w/e 07-26 batch-adj) → 77.1 (w/e 08-02) → **67.8**
  (w/e 08-09, 6 d). Week-on-week ratios **0.985** then **0.879** (−12.1%).
- Deaths: 39.0 → 38.6 → **34.8**. Ratios 0.989 then **0.902** (−9.8%).
- Rt proxy with a ~2-week EVD generation interval, R ≈ (weekly growth)²: cases 0.879² = **0.77**;
  deaths 0.902² = **0.81**. One week ago these were 0.97 and 0.98; four weeks ago ~1.4.
- Longer windows are still positive, which is why the decline is treated as *early* and not certain:
  batch-adjusted 4-week aggregate (460+548+540+475)/(240+256+320+339) = 2023/1155 = 1.7515 →
  1.7515^(1/4) = exp(0.5605/4) = exp(0.1401) = **1.150/week (+15.0%)**; doubling time
  ln2/0.1401 = 4.95 wk. Last-2-weeks vs previous-2-weeks: (540+475)/(548+460) = 1015/1008 =
  **1.007** — flat over a fortnight, falling only in the last week.
- Batch-adjusted peak week = **w/e 07-26 at ~548 cases**; the two subsequent weeks are 540 and ~475.

**Is the fall real, or a reporting artifact? Four capacity/ascertainment signals, all pointing the
same way this week (contrast last week, when they pointed the other way).**
1. `national_suspected_cases_under_investigation`: 12010 (07-25), 12122 (07-26), 13882 (07-27),
   13988 (08-01), 14050 (08-02), 14300 (08-03), 13393 (08-04), **14673 (08-05)**. From 13882 (07-27)
   to 14673 (08-05) is +791 in 9 days = +88/day = **+5.7% over 9 days ≈ +4.4%/week**, against
   +14.8%/week over 07-13→07-20. The queue's growth has **decelerated by roughly 3–4×**. Last week's
   central argument for "flat confirmations = ceiling artifact" (a queue growing 16.5%/week) has
   largely dissolved.
2. `national_suspected_cases_in_isolation`: 733 (07-27), 748 (07-30), 760 (07-31), 690 (08-01),
   707 (08-02), 717 (08-03), 674 (08-04), **595 (08-08)**. Occupancy had been pinned in a 674–780
   band for a full month; it has now **broken below that band by 12%** (595 vs the 674 floor, −16% on
   the 08-02 value of 707). A hard capacity ceiling produces a *pinned* series, not a falling one —
   so falling occupancy alongside falling confirmations is evidence of genuinely reduced pressure.
3. Daily suspected-case flow (the mislabelled `national_cumulative_suspected_cases` column is a daily
   count): w/e 07-26 ≈ 2201/7 = 314/day; 07-30→08-02 (374+321+227+275)/4 = 1197/4 = 299/day;
   08-01→08-04 (227+275+301+270)/4 = 1073/4 = **268/day**. Alert/suspect inflow down ~15% from the
   07-26 week.
4. Recoveries: 571 (07-25) → 727 (08-02) → 776 (08-04) → **828 (08-08)**. 828−727 = 101 over 6 days =
   **16.8/day**, against 19.5/day over 07-25→08-02. Still high absolute throughput; resolved-cohort
   CFR 1916/(1916+828) = **69.8%**.

**Counterweights kept in the intervals, not the median.**
(a) Only 6 of 7 cohort-week days are observed, and the 4-day block 08-05→08-08 rests on a single
    cumulative reading. (b) Three consecutive SitReps (n°83 partial, n°84 garbage grid, n°85 nothing
    parsed) show the publication/parsing pipeline itself degrading in exactly the window that
    produced the low counts — a mechanism that depresses reported counts without any change in
    incidence. (c) The investigation queue is still **14673 : 4209 = 3.49 : 1** against cumulative
    confirmations, a large releasable pool, and the 07-22 batch shows what a release looks like.
    These three are why `reacceleration` is held at 0.18 at +1 (§4) and why the +1 `new` hi90 (790) is
    +56% above the median.

**Read adopted:** reported weekly incidence has **peaked (batch-adjusted ~548 in w/e 07-26) and
entered an early, moderate decline** of order 8–12%/week, with roughly half the confidence in that
turn coming from the corroborating non-case indicators (2)–(4) rather than the case series alone. A
turning point is therefore imposed on the central path — the first time in this forecast series —
and §4 supports it (continued decline + peak_decline carry 0.52 of the mass at +1 rising to 0.69 at
+4). No pharmaceutical effect is invoked.

**Central path (cases), built on daily rates then multiplied by interval length.** Current rate 67.8
cases/day. Weekly multiplier ~0.92 (i.e. −8%/week — shallower than the observed −12.1% single-week
move, because that observation is one noisy 6-day reading and the 07-20/07-21 dip in this same series
reversed within two days):
- +1 (8 days): 63.0/day × 8 = 504 → **505**  (63.0/67.8 = 0.929)
- +2 (7 days): 58.0/day × 7 = 406 → **405**  (58.0/63.0 = 0.921)
- +3 (7 days): 53.0/day × 7 = 371 → **370**  (53.0/58.0 = 0.914)
- +4 (7 days): 48.5/day × 7 = 340 → **340**  (48.5/53.0 = 0.915)
Cumulative decline over the window: 48.5/67.8 = 0.715, i.e. **−28.5% in the daily rate by +4**.
Cumulative cases = anchor + running sum: 4209+505 = **4714**; +405 = **5119**; +370 = **5489**;
+340 = **5829**.

*Mixture cross-check against §4 (the explicit numbers↔turning-points link).* At +1 the scenario daily
rates are peak_decline (steep) 55/day → 440, continued gentle decline 63/day → 505, plateau 68/day →
545, reacceleration 82/day + partial batch → 700, with §4 weights 0.12 / 0.40 / 0.30 / 0.18.
Cumulative mass in that order: 0.12, 0.52, 0.82, 1.00 → the 0.50 quantile lands just inside the
`continued_trend` block → median ≈ 500–505. Adopted **505** ✔. Mean of the mixture =
0.12×440 + 0.40×505 + 0.30×545 + 0.18×700 = 52.8 + 202.0 + 163.5 + 126.0 = **544**, above the
median — which is exactly the upward skew carried in the bands (hi50 590, hi90 790). At +4 the
scenario 7-day values are 200 / 340 / 475 / 760 with weights 0.34 / 0.35 / 0.19 / 0.12 → cumulative
0.34, 0.69, 0.88, 1.00 → the 0.50 quantile falls inside `continued_trend` → median ≈ 340 ✔; the
mixture mean is 0.34×200 + 0.35×340 + 0.19×475 + 0.12×760 = 68 + 119 + 90.3 + 91.2 = **368**, again
above the median, matching the right-skewed band [235, 460] / [145, 780].

**Central path (deaths).** Deaths lag cases by ~1 week, so the death decline should be marginally
later and shallower. Observed same-interval death:case ratio (the marginal reported CFR) is stable:
0.584 (w/e 07-12), 0.539 (07-19), 0.498 (07-26 batch-adj), 0.500 (08-02), **0.514** (08-03→08-08).
In a declining epidemic with a ~1-week death lag this ratio drifts slightly *up* before falling, so:
- +1: 505 × 0.515 = 260.1 → **260**
- +2: 405 × 0.519 = 210.2 → **210**
- +3: 370 × 0.514 = 190.2 → **190**
- +4: 340 × 0.500 = 170.0 → **170**
Cumulative deaths: 1916+260 = **2176**; +210 = **2386**; +190 = **2576**; +170 = **2746**.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 1916/4209 = **45.52%**. History: 36.63% (07-12),
  39.91% (07-19), 44.05% (07-26), 44.90% (08-02), 45.52% (08-08) — still rising but sharply
  decelerating (+3.28, +4.14, +0.85 pp/week, then +0.62 pp over 6 days).
- 7-day-lagged: 1916/3802 = 0.504; 1707/3262 = 0.523; 1437/2423 = 0.593.
- Outcome-based (resolved only): 1916/(1916+828) = **69.8%** — inflated because recoveries lag.
- Forecast marginal CFR on the increments: 0.515, 0.519, 0.514, 0.500 — all inside the observed
  same-interval range 0.498–0.584, at its lower edge ✔.
- Forecast cumulative CFR path: 2176/4714 = 46.16% → 2386/5119 = 46.61% → 2576/5489 = 46.93% →
  2746/5829 = 47.11%, i.e. +0.64, +0.45, +0.32, +0.18 pp per step — a continuation of the observed
  deceleration ✔.
- Band corners at +4 stay in band. Cumulative: lo90 2368/5089 = 46.5%, lo50 2554/5449 = 46.9%,
  hi50 2951/6229 = 47.4%, hi90 3436/7189 = 47.8%. Marginal on the 4-interval increments:
  lo50 638/1240 = 51.5%, hi50 1035/2020 = 51.2%, lo90 452/880 = 51.4%, hi90 1520/2980 = 51.0% — all
  inside the observed 0.498–0.584 same-interval band ✔.

**Intervals.** Banded on the cumulative **increment**, so cumulative ≥ anchor at every quantile by
construction. Case increment medians 505 / 910 / 1280 / 1620; death increment medians
260 / 470 / 660 / 830.
- Case increments: +1 50% [430, 590] (−14.9%/+16.8%), 90% [340, 790] (−32.7%/+56.4%);
  +2 50% [745, 1090], 90% [570, 1520]; +3 50% [1010, 1570], 90% [740, 2280];
  +4 50% [1240, 2020] (−23.5%/+24.7%), 90% [880, 2980] (−45.7%/+84.0%).
- The bands are **upward-skewed** even though the median declines, because the downside is bounded by
  arithmetic (a rate cannot fall below zero; the steep-decline scenario at +4 is 200/week, only −41%
  from the median) while the upside is not (a 07-22-style batch alone was worth +291 cases in a day,
  and 14673 cases sit in the investigation queue). The +1 `new` hi90 of 790 over 8 days = 99/day
  essentially requires another reconciliation batch — a ~5% event.
- Weekly-`new` bands are relatively wider than the cumulative-increment bands at later horizons,
  since a single interval's count is noisier than a multi-interval aggregate: +4 new 340
  [235, 460] / [145, 780].
- The sum of the four `new` medians equals the +4 cumulative increment exactly: 505+405+370+340 =
  1620 ✔ (cases); 260+210+190+170 = 830 ✔ (deaths).

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29 and 06-02/04/05), one further case 2026-06-21, then
**37 consecutive zero days** to the feed end 2026-07-28. Snapshot: imported 15, local 5 (onward
transmission did occur), 0 active contacts, 821/831 contacts completed 21-day follow-up (98.8%),
594/604 alerts verified (98.3%), 0 admissions, 18 recovered + 2 deaths = 20. Uganda CFR = 2/20 =
**10%**; tests per confirmed case = 2482/20 = **124**.

Zero-week count from the data: weeks ending 06-28, 07-05, 07-12, 07-19, 07-26 are observed zeros;
08-02 and 08-09 are carried-forward zeros — **7 consecutive zero weeks**. Against that, DRC's weekly
incidence is now ~475 vs 240 in the week of Uganda's last case (×1.98, down from ×2.25 last run) and
DRC is *declining*, not accelerating (§3.1, §4). Weekly importation hazard therefore lowered again:
**0.085, 0.085, 0.090, 0.090 per interval** (was 0.11–0.12).
Cumulative hazard H = 0.085, 0.170, 0.260, 0.350 → P(no new case by +k) = exp(−H) =
0.9185, 0.8437, 0.7711, 0.7047 → **P(≥1 new case) = 0.081, 0.156, 0.229, 0.295**.

Detected introductions cluster (index + household); cluster-size distribution {1: 0.50, 2: 0.25,
3: 0.15, ≥4: 0.10}, mean 1.85 — anchored on Uganda's realised 15 imported + 5 local.

Quantiles of cumulative new cases (smallest x with P(≤x) ≥ q):
- +1: P(≤0) = 0.9185 → 25th/50th/75th = 0; P(≤1) = 0.9185 + 0.081×0.50 = 0.959.
- +2: P(≤0) = 0.8437 → 75th = 0; P(≤1) = 0.922; P(≤2) = 0.961 → 95th = 2.
- +3: P(≤0) = 0.7711 → 75th = 0 (just); P(≤1) = 0.886; P(≤2) = 0.943; P(≤3) = 0.977 → 95th = 3.
- +4: P(≤0) = 0.7047 < 0.75 → 75th = 1; P(≤1) = 0.852; P(≤2) = 0.926; P(≤3) = 0.971 → 95th = 3.
Adopted cum cases hi50 = 20, 20, 20, 21 and hi90 = 22, 22, 23, 23; weekly-`new` hi90 held at **2** at
every horizon (deliberately **not** collapsed to zero). The +1 hi90 of 2 is above the strict 0.959
quantile boundary because the dashboard has not refreshed for ~14 days: an event in late July or
early August would not be visible anywhere in the repo and could surface inside the +1 window.

Deaths: a death can only arise from a new case (all 20 current cases resolved). P(death | new case) ≈
0.10–0.30 (Uganda's own 2/20 = 0.10, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.295 × 0.25 ≈ **0.074**. Median 0 new / 2 cumulative at every horizon;
new-death hi90 = 1 and cum-death hi90 = 3 held at every horizon including +1, justified by the
14-day feed staleness rather than by the importation hazard alone (which gives only 0.020 at +1).

Non-median quantiles for Uganda are **marginal** (per-row) rather than path-additive: e.g. cum cases
hi50 = 21 at +4 while every `new` hi50 = 0, because P(≥1 in the +4 interval alone) = 1−exp(−0.09) =
0.086 < 0.25. This is stated rather than forced into false additivity.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k
versus now (endpoint, not the extreme touched; up-then-down → plateau).

**Operational bin definitions.** These must be stated because the current regime has itself just
changed: the regime at the anchor is read as **early moderate decline** (daily confirmation rate
78.3 → 77.1 → 67.8; Rt proxy 0.77; corroborated by falling isolation occupancy, falling suspect
inflow, decelerating queue growth). Bins, on net change in the weekly level at +k vs the ~475/week
(67.8/day) level now:
- `continued_trend` — the current moderate decline persists (net roughly −5% to −30% by +k,
  horizon-scaled: −5…−12% at +1, −20…−40% at +4);
- `plateau` — the decline stalls, net near-zero (roughly −5% to +10%);
- `peak_decline` — the turn consolidates into a **decisively steeper, sustained** fall, below the
  gentle corridor (net < ~−20% at +1, < ~−50% at +4) — a rapid burn-out;
- `reacceleration` — a clear net step **up** (backlog/batch release, new geographic extension, or the
  observed dip proving to be a publication artifact that reverses).
The `continued_trend` / `peak_decline` boundary is soft by construction — both point down — which is
why neither bin exceeds 0.40 at any horizon and why the two together (0.52 → 0.69) carry the
downward story that the numbers median encodes.

**DRC cases.**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.40 | 0.18 | 0.30 | 0.12 | 0.60 |
| +2 | 0.40 | 0.15 | 0.24 | 0.21 | 0.60 |
| +3 | 0.38 | 0.13 | 0.21 | 0.28 | 0.62 |
| +4 | 0.35 | 0.12 | 0.19 | 0.34 | 0.65 |

Each row sums to 1.00 and `continued_trend + any_substantial_change = 1`.
- `reacceleration` is **raised to 0.18 at +1** (from 0.10 last run) for three specific in-repo
  reasons: the 08-05/08-06/08-07 SitReps parsed partially or not at all, so the low 4-day block is
  the most artifact-prone reading in the whole series; the missing Sunday 08-09 plus any restatement
  of that block lands precisely inside the +1 window; and 14673 suspects remain under investigation
  (3.49× cumulative confirmations), with the 07-22 batch as a demonstrated release mechanism. It
  falls to 0.12 by +4 as the underlying trend dominates.
- `plateau` is high at +1 (0.30) because a single 6-day observation is a weak basis for a −12% move
  and the same series produced a two-day dip on 07-20/07-21 (+50, +63) that immediately reversed
  (+102, +125). It decays to 0.19 by +4 as mass migrates to `peak_decline`.
- `peak_decline` climbs 0.12 → 0.34: four independent indicators turned together, and once an EVD
  epidemic's reported curve breaks and case-management/isolation pressure eases, the decline
  historically steepens rather than stalls.

**DRC deaths.** Deaths lag cases ~1 week and the death series is later to bend, so every death-side
`any_substantial_change` is set **strictly below** the case-side value at the same horizon.

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.46 | 0.16 | 0.29 | 0.09 | 0.54 |
| +2 | 0.44 | 0.14 | 0.24 | 0.18 | 0.56 |
| +3 | 0.42 | 0.12 | 0.21 | 0.25 | 0.58 |
| +4 | 0.39 | 0.11 | 0.19 | 0.31 | 0.61 |

Death `any` (0.54, 0.56, 0.58, 0.61) < case `any` (0.60, 0.60, 0.62, 0.65) at every horizon ✔.

**Uganda.** Current regime: zero reported incidence for 7 weeks with a verified-closed chain
(0 active contacts, 98.8% follow-up completion, 20/20 resolved, 51 days since the last case).
- `continued_trend` = containment holds (still zero) — dominant and strengthening.
- `reacceleration` = net upward move off zero (re-importation or a resurfacing chain) — the dominant
  alternative, growing with the horizon as the hazard accumulates.
- `plateau` = a case or two appears and incidence settles at a very low non-zero level.
- `peak_decline` = near-vacuous prospectively for a country already at zero → held at 0.01
  (interior, not 0.00).

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.92 | 0.05 | 0.02 | 0.01 | 0.08 |
| +2 | 0.86 | 0.10 | 0.03 | 0.01 | 0.14 |
| +3 | 0.80 | 0.15 | 0.04 | 0.01 | 0.20 |
| +4 | 0.74 | 0.20 | 0.05 | 0.01 | 0.26 |

Case-side `any` (0.08, 0.14, 0.20, 0.26) is deliberately just **below** the numbers model's
P(≥1 new case by +k) = 0.081, 0.156, 0.229, 0.295, because a single imported-and-isolated case is a
borderline "substantial change in dynamics". One hazard parameter, two views.

Uganda deaths: `any` = **0.04, 0.06, 0.09, 0.11** (continued_trend 0.96/0.94/0.91/0.89; reaccel
0.02/0.04/0.06/0.08; plateau 0.01/0.01/0.02/0.02; peak_decline 0.01 throughout). All ≤ the case-side
value ✔, and set a little above the pure product P(≥1 case) × P(death|case) = 0.020/0.039/0.057/0.074
to allow for a death hidden by the ~14-day-stale feed.

These series are point-in-time, not cumulative, so they need not be monotone. Here DRC
`continued_trend` and `plateau` both fall with horizon while `peak_decline` rises, and DRC
`reacceleration` falls — mass migrating from "flat / gently falling" toward "decisively falling" as
the horizon lengthens, which the endpoint definition permits.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` and 5 are
   `local_cases` — cross-border spread from DRC has already happened, repeatedly, and produced onward
   generations. P(onward | importation) is demonstrably not small.
2. *Base rate (in-repo):* across ~12.7 weeks in which DRC reached 4209 confirmed cases, **exactly
   one** country outside DRC recorded a case (Uganda), all of those importations in the first ~5
   weeks (last Uganda case 2026-06-21). **Zero of the nine current neighbours has recorded a case in
   13 weeks.** A strong empirical brake on per-neighbour probabilities.
3. *Force of infection (in-repo):* DRC weekly incidence ~475 vs 240 in the week of Uganda's last case
   (×1.98) — still high in absolute terms, but §3.1 now says **declining** and §4 assigns
   0.52 → 0.69 of the mass to downward regimes. Combined with a thirteenth consecutive
   zero-neighbour week, every per-neighbour +4 importation probability is shaded **down ~10%** from
   the 2026-08-04 run (Rwanda 0.080 → 0.072, South Sudan 0.070 → 0.063, ANY 0.315 → 0.288).
4. *Corridor geography:* inferred from (1) — the DRC epicentre must sit on a corridor with strong
   movement to Uganda. The repo has **no sub-national DRC data**, so the neighbour rank ordering by
   corridor proximity is a **structural prior**, as is relative control/preparedness (Rwanda and
   Kenya rated high-capacity; South Sudan and CAR low-capacity).
5. *Demonstrated interruption (in-repo):* 5465 travellers screened, 604 alerts of which 594 verified
   (98.3%), 831 contacts listed with 821 completing 21-day follow-up (98.8%) — active border/alert
   control is in place regionally and appears to have worked, which is why every per-neighbour 4-week
   importation probability stays below 0.08.

**Construction.** A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the **cumulative forecast DRC incidence** in each window (from §3.1:
505, 910, 1280, 1620 → fractions **0.312, 0.562, 0.790, 1.000**). This makes the spillover CSV a
mechanical function of the numbers CSV. Note the +1 share is *larger* than last run's 0.250 precisely
because the forecast epidemic is now front-loaded (declining), so more of the 4-week hazard falls
early — a direct numbers→spillover transmission.

| neighbour | rationale (structural prior where noted) | imported +4 | local f_max |
|---|---|---|---|
| Rwanda | direct eastern-DRC border, densest formal cross-border traffic; strong response capacity partly offsets | 0.072 | 0.25 |
| South Sudan | borders NE DRC and N Uganda; weak surveillance, high informal movement | 0.063 | 0.45 |
| Burundi | South Kivu border, dense movement | 0.047 | 0.35 |
| Kenya | no DRC land border; exposure via the Uganda corridor + regional transit hub; strong detection | 0.036 | 0.25 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.031 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.023 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.023 | 0.32 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.020 | 0.30 |
| Angola | south-western DRC border, farthest | 0.016 | 0.30 |

Σ p_i at +4 = 0.072+0.063+0.047+0.036+0.031+0.023+0.023+0.020+0.016 = **0.331**.

`ANY_NEIGHBOUR` imported = 1 − ∏(1−p_i), computed exactly from the rounded per-neighbour values:
- +1: 0.978×0.980×0.985×0.989×0.990×0.993×0.993×0.994×0.995 = 0.901275 → **0.099**
- +2: 0.960×0.965×0.974×0.980×0.983×0.987×0.987×0.989×0.991 = 0.829998 → **0.170**
- +3: 0.943×0.950×0.963×0.972×0.976×0.982×0.982×0.984×0.987 = 0.766501 → **0.233**
- +4: 0.928×0.937×0.953×0.964×0.969×0.977×0.977×0.980×0.984 = 0.712417 → **0.288**
Bounds `max_i p ≤ ANY ≤ Σ_i p` hold at every horizon: +1 0.022 ≤ 0.099 ≤ 0.103;
+2 0.040 ≤ 0.170 ≤ 0.184; +3 0.057 ≤ 0.233 ≤ 0.261; +4 0.072 ≤ 0.288 ≤ 0.331 ✔.

`local_transmission` = imported × f_max × lag_k, where f_max is the structural-prior
P(onward | imported) capacity ranking above and lag_k = (0.45, 0.68, 0.86, 1.00) accounts for the
~1–2 week delay to a second generation. Worked examples: South Sudan +2 = 0.035 × 0.45 × 0.68 =
0.0107 → 0.011; Rwanda +4 = 0.072 × 0.25 × 1.00 = 0.018; Angola +1 = 0.005 × 0.30 × 0.45 = 0.0007 →
0.001 (floored at 0.001 to stay interior).
`ANY_NEIGHBOUR` local by the same product formula on the rounded locals:
- +1: Σ = 0.015, ∏(1−p) = 0.985095 → **0.015** (bound 0.004 ≤ 0.015 ≤ 0.015 ✔)
- +2: Σ = 0.042, ∏(1−p) = 0.958743 → **0.041** (0.011 ≤ 0.041 ≤ 0.042 ✔)
- +3: Σ = 0.074, ∏(1−p) = 0.928296 → **0.072** (0.019 ≤ 0.072 ≤ 0.074 ✔)
- +4: Σ = 0.110, ∏(1−p) = 0.895040 → **0.105** (0.028 ≤ 0.105 ≤ 0.110 ✔)
`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no
probability is 0.000 or 1.000 (minimum 0.001, maximum 0.288).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-08-08, no horizons)

**Signal 1 — observed-vs-expected CFR.** Reported confirmed CFR = 1916/4209 = **45.52%**; on the
resolved cohort 1916/(1916+828) = **69.83%**; marginal same-interval 209/407 = **51.4%**. The only
in-repo counterfactual for a well-ascertained, early-treated BDBV cohort is Uganda: 2/20 = **10%**
(18/20 recovered, all cases detected via screening/contact tracing, 2482 tests for 20 confirmed = 124
tests per case). The DRC-vs-Uganda gap (0.51 vs 0.10) cannot plausibly be all care quality; a large
part must be selective confirmation of severe/fatal presentations in DRC.

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) is direct evidence of a standing pool of deaths not
confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and remains in `missing_columns` for every subsequent INSP fallback — the suspected-death
channel is itself invisible.

**Signal 3 — testing / lab backlog: still huge, but no longer worsening fast.**
`national_suspected_cases_under_investigation` 13882 (07-27) → 14300 (08-03) → **14673 (08-05)** =
+791 in 9 days = **+4.4%/week**, against +14.8%/week over 07-13→07-20. Ratio to cumulative
confirmations 14673/4209 = **3.49 : 1** (was 3.8 : 1 last run). Confirmations run at ~68/day. Also
noted: the 2026-08-02 value in the current file (14050) is *lower* than the 14466 that the prior
run's INSP fallback carried — a restatement of the queue itself, which is a mild negative
ascertainment signal (the denominator is not stable).

**Signal 4 — care-seeking / isolation access: improved.** `national_suspected_cases_in_isolation`
had been pinned in 674–780 for a month; it is now **595 (08-08)**, 12% below the previous floor and
16% below the 08-02 value (707). Occupancy falling *below* a month-long band, while confirmations
also fall, indicates genuinely reduced presentation pressure rather than a saturated ceiling. This is
the main reason DRC's reporting rate is nudged **up** this run.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — new this run: publication-pipeline degradation.** Three consecutive INSP SitReps failed
to yield a usable national indicator grid: n°83 (08-05) gave only the investigation count, n°84
(08-06) parsed to nonsense (cases "5", deaths "53"), n°85 (08-07) parsed nothing at all
(`grid_indicators_found: []`). Whatever the cause, the reporting channel through which ascertainment
is measured is presently unstable. This offsets Signals 3–4 and prevents a larger upward revision.

**Triangulation → one reporting-rate distribution per country × metric.** Net of Signals 3–4
(improving) against Signal 6 (deteriorating), DRC's rates are raised only marginally from the
2026-08-04 run, and the bands are kept as wide as before.
- **DRC cases:** reporting_rate median **0.480** (was 0.470), 50% 0.395–0.580, 90% 0.295–0.710 →
  underreporting_rate 0.520 (0.420–0.605; 0.290–0.705), underreporting_factor 1/0.480 = **2.08**
  (50% 1.72–2.53; 90% 1.41–3.39).
- **DRC deaths:** better ascertained than cases (fatal cases are conspicuous, post-mortem swabbing
  exists, and Signal 2 shows they are eventually retro-confirmed): reporting_rate median **0.640**
  (0.550–0.735; 0.430–0.845) → underreporting_rate 0.360 (0.265–0.450; 0.155–0.570), factor **1.56**
  (1.36–1.82; 1.18–2.33).
  Implied true CFR = 0.4552 × (0.480/0.640) = 0.4552 × 0.7500 = **0.3414** — the reported 45.5%
  overstates the true CFR by ~1.33×, and ~34% for BDBV with saturated care sits sensibly between
  Uganda's well-managed 10% and the reported confirmed-cohort 45.5–69.8%. This is the quantitative
  link to the CFR path in §3.1.
- **Uganda cases:** reporting_rate median **0.870** (0.800–0.920; 0.670–0.965) → underreporting_rate
  0.130, factor **1.15** (1.09–1.25; 1.04–1.49). Nudged up from 0.860 because two further zero weeks
  accrued, the nominal 42-day mark (2026-06-21 + 42 = 2026-08-02) passed without resurgence, and
  0 active contacts / 98.8% follow-up completion still hold. The residual undercount reflects the
  possibility of an unrecognised community chain outside the traced network, not of missed contacts.
- **Uganda deaths:** reporting_rate median **0.930** (0.885–0.963; 0.780–0.982) →
  underreporting_rate 0.070, factor **1.08** (1.04–1.13; 1.02–1.28).

"Uganda ≤ DRC" is read as **Uganda's underreporting ≤ DRC's underreporting** (equivalently Uganda's
reporting_rate ≥ DRC's). This is the only reading consistent with the data: 0 active contacts, 98.8%
contact follow-up completion, 98.3% alert verification, 124 tests per confirmed case, 20/20 outcomes
resolved and 5465 travellers screened, versus DRC's 14673-deep investigation queue, absent
contact-tracing metrics and three unparseable SitReps. Holds: 0.130 < 0.520 and 0.070 < 0.360 ✔.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r, hi50_u = 1 − lo50_r, etc.);
`underreporting_factor` quantiles are the inverted-and-mirrored ones (lo50_f = 1/hi50_r,
hi90_f = 1/lo90_r, etc.). No reporting_rate reaches 1.000 (maximum 0.982).

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-08-09)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ (and ≥) the §6 `underreporting_rate` for the same country/metric, the small
excess being backfill that lands after +4.

**Structural note — right-truncation is back.** The cohort week is Mon 2026-08-03 → Sun 2026-08-09.
DRC data covers 08-03 → **08-08** only: **6 of 7 days observed**, with Sunday 08-09 structurally
missing. On top of that, three of the six observed days (08-05, 08-06, 08-07) produced no usable
national grid of their own and are only captured through the single 08-08 cumulative reading, which
may itself be a draft. So there are two distinct components: a ~1-day calendar gap plus ordinary
notification/confirmation delay, with an extra allowance for the unstable publication pipeline.

**DRC delay shape (from the data).** Lumpy, not smooth. The 07-22 event added +369 cases on a clean
base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean days ≈ **0.53 of a clean week**; and +236
deaths on a clean base of ~39/day → ≈ 197 retrospective deaths ≈ 5.1 clean days ≈ **0.72 of a clean
week**. The retrospective uplift is proportionally *larger* for deaths than for cases, and
`outdated_INSP_reports.csv` (3 supersessions, newest moved 2026-07-28) confirms catch-up arrives in
batches, mostly within ~1–2 weeks, with a thin tail.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 4209 − 3802 = **407** (6 of 7 days).
- Calendar-complete estimate = 407 × 7/6 = 474.8 ≈ **475** (adds the missing 08-09 at the observed
  67.8/day).
- R_ever (eventual reported for that week) = 475 × **1.30** = 617.5 ≈ **618**. The 1.30 uplift sits
  between the 07-22 batch's implied ×1.53 and no-further-reconciliation ×1.00; it is a little below
  last run's 1.38 because the investigation queue is now growing at only +4.4%/week (less pent-up
  backlog pressure), and a little above a pure-lab-delay figure because three SitReps in this very
  week failed to publish a usable grid.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 618 / 0.480 = 1287.5 ≈
  **1288**.
- `unreported_this_week` = 1 − R_now/T = 1 − 407/1288 = 1 − 0.3160 = 0.6840 → adopted **0.684**.
- Permanent shortfall = 1 − 0.480 = 0.520 (= §6's underreporting_rate).
  `still_unreported_+4` = **0.538** (0.018 above the permanent floor = the post-+4 tail).
- Total recoverable within 4 weeks = 0.684 − 0.538 = **0.146** (larger than last run's 0.115,
  entirely because of the extra calendar day of truncation).
- Split, front-loaded because the missing 08-09 day arrives with the very next SitRep:
  55/25/12/8% → **0.080, 0.036, 0.018, 0.012** (sum 0.146 exactly).
- Recursion: 0.684 − 0.080 = 0.604 → −0.036 = 0.568 → −0.018 = 0.550 → −0.012 = **0.538** ✔
  (≥ 0.520 ✔).

**DRC deaths arithmetic.**
- R_now = 1916 − 1707 = **209** (6 of 7 days).
- Calendar-complete = 209 × 7/6 = 243.8 ≈ **244**.
- R_ever = 244 × **1.45** = 353.8 ≈ **354** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry above).
- T = 354 / 0.640 = 553.1 ≈ **553**.
- `unreported_this_week` = 1 − 209/553 = 1 − 0.3779 = 0.6221 → adopted **0.622**.
- Permanent shortfall = 1 − 0.640 = 0.360; `still_unreported_+4` = **0.382** (tail 0.022).
- Recoverable = 0.622 − 0.382 = **0.240** (larger than for cases). Split 46/27/16/11% →
  **0.110, 0.065, 0.038, 0.027** (sum 0.240 exactly).
- Recursion: 0.622 − 0.110 = 0.512 → −0.065 = 0.447 → −0.038 = 0.409 → −0.027 = **0.382** ✔
  (≥ 0.360 ✔).

**Uganda.** The dominant truncation is *reporting cadence*, not ascertainment. The dashboard is
as-of 2026-07-28 with `dashboard_updated_relative` = "Updated 10 days ago", the case series still
ends 2026-07-28, and the 07-21 and 07-28 snapshot rows remain byte-identical across all 15 fields —
so **0 of the 7 cohort-week days (08-03 → 08-09) are observed**, and the feed has now demonstrably
stalled for ~14 days. A Uganda case occurring in that window would appear nowhere in the repo.
Uganda therefore has a **high recoverable fraction and a low permanent fraction** — the mirror image
of DRC.
- Cases: `unreported_this_week` = **0.820** (raised from 0.800 last run because the feed has now
  gone two full cycles without refreshing). Permanent floor 0.130 → `still_unreported_+4` =
  **0.160** (tail 0.030); recoverable 0.660, split **62/22/10/6%** → 0.409, 0.145, 0.066, 0.040
  (sum 0.660). Recursion: 0.820 − 0.409 = 0.411 → 0.266 → 0.200 → **0.160** ✔ (≥ 0.130 ✔). Catch-up
  is still front-loaded (a weekly dashboard refresh clears most of it at once) but *less* so than
  last run, because a feed that has already missed two cycles may miss a third.
- Deaths: `unreported_this_week` = **0.780** (deaths slightly more likely to surface through the
  alert channel even without a dashboard refresh). Permanent floor 0.070 → `still_unreported_+4` =
  **0.095** (tail 0.025); recoverable 0.685, split **65/21/9/5%** → 0.445, 0.144, 0.062, 0.034
  (sum 0.685). Recursion: 0.780 − 0.445 = 0.335 → 0.191 → 0.129 → **0.095** ✔ (≥ 0.070 ✔).

Uganda fractions are conditional on the cohort week containing any true case; the *expected count* is
~0 (§3.2), which is why the numbers CSV keeps Uganda medians at 20/2.

All `still_unreported_fraction` series are non-increasing at **every** quantile (median, lo50, hi50,
lo90, hi90). Non-median quantiles are marginal (per-quantity) rather than path-coherent; the identity
`unreported_this_week = Σ late_report_+k + still_unreported_+4` is enforced **exactly at the median**
for all four country×metric pairs, and the recursion is exact at the median.

---

## 8. Cross-deliverable reconciliation (what was actually changed)

1. **Numbers ↔ turning points (DRC) — solved jointly, not sequentially.** §4's weights generate
   §3.1's medians via the mixture cross-check: at +1 the cumulative mass 0.12 / 0.52 / 0.82 / 1.00
   puts the 0.50 quantile just inside `continued_trend` → median 505; at +4 the mass
   0.34 / 0.69 / 0.88 / 1.00 does likewise → median 340. Because the numbers medians now **decline**
   rather than plateau, `peak_decline` was raised from the 2026-08-04 run's 0.12/0.18/0.24/0.29 to
   **0.12/0.21/0.28/0.34**, and the *downward* pair (continued_trend + peak_decline) carries
   0.52 → 0.69 of the mass. Conversely `reacceleration` was *raised* at +1 (0.10 → 0.18) rather than
   cut, and this is exactly why the +1 `new` hi90 (790) sits +56% above the median: both encode the
   same three mechanisms (unparseable SitReps n°83–85, the missing 08-09 day, and a 14673-deep
   releasable queue). The mixture *mean* (544 at +1, 368 at +4) exceeding the median at both ends is
   the formal statement of that right skew.
2. **Numbers ↔ turning points (Uganda).** Uganda's case-side `any_substantial_change`
   (0.08/0.14/0.20/0.26) comes from the *same* hazard model that generates the numbers CSV's Uganda
   quantiles (P(≥1 new case by +k) = 0.081/0.156/0.229/0.295). One parameter, two views. Both were
   lowered from last run (weekly hazard 0.11–0.12 → 0.085–0.090) for two data reasons: DRC's force of
   infection is now falling, and two further zero weeks accrued past the nominal 42-day mark.
3. **Numbers ↔ underreporting.** DRC's wide case reporting-rate band (0.295–0.710, factor 1.41–3.39)
   is why the DRC cumulative-case 90% band at +4 stays wide (5089–7189 around 5829, i.e.
   −12.7%/+23.3%) despite a declining median — an epidemic whose ascertained fraction is known only
   to within a factor of ~2.4 cannot be forecast tightly. The forecast marginal CFR (0.500–0.519) is
   set just *below* the observed 0.514 because §6 says cases are under-ascertained ~2.08× while
   deaths are under-ascertained ~1.56×: as case-finding broadens the reported CFR must drift up ever
   more slowly, and the observed cumulative-CFR rise has indeed decelerated to +0.62 pp over 6 days.
   The implied true CFR 0.4552 × (0.480/0.640) = 0.3414 is the single number linking the two
   deliverables. Uganda's much higher reporting rate is why its bands are narrow (cum cases 20–23).
4. **Underreporting revised by the numbers signal — direction reversed from last run.** Last run cut
   DRC's case reporting rate 0.500 → 0.470 because confirmations were flat while the investigation
   queue grew +16.5%/week. This run that mechanism has weakened (queue +4.4%/week) and isolation
   occupancy has broken *below* its month-long floor (595 vs 674–780), so the rate is nudged back up
   to **0.480**. It was not raised further, because Signal 6 (three unparseable SitReps) is a fresh
   negative. Correspondingly the numbers intervals were kept wide rather than narrowed on the back of
   one quiet week.
5. **Late-reporting ↔ underreporting.** `still_unreported_+4` is pinned just above the §6
   `underreporting_rate` for all four country×metric pairs (0.538 vs 0.520; 0.382 vs 0.360;
   0.160 vs 0.130; 0.095 vs 0.070) — same order of magnitude and ≥ as required, the small excess
   being post-+4 backfill. The recoverable portions (0.146, 0.240, 0.660, 0.685) are **not** counted
   again in §6, whose rates are defined on *eventual* reported / true, so there is no double counting
   in either direction. The one change forced by the calendar is that DRC's recoverable fraction rose
   (0.115 → 0.146 for cases) purely because a day of right-truncation returned — it is recoverable
   delay, not new permanent undercount, and §6's rates moved the *opposite* way (improving).
6. **Late-reporting ↔ numbers — the key tension this run, and how it was resolved.** DRC's
   `unreported_this_week` = 0.684 (cases) means the cohort week's 407 is a heavily truncated reading,
   and the recent dip must be read cautiously. Three concrete consequences: (a) the +1 median daily
   rate (63.0/day) is set **above** the naive continuation of the last four observed days (59.0/day)
   and only slightly below the 6-day average (67.8/day); (b) the whole central path uses a −8%/week
   decline rather than the observed −12.1%, i.e. the observed move is deliberately shrunk toward zero;
   (c) near-term intervals are widened upward (+1 `new` hi90 790 = +56% vs lo90 340 = −33%) and
   `reacceleration` is raised to 0.18 at +1. Symmetrically, the *cumulative* DRC increments were not
   inflated for backfill, because backfill of the cohort week lands as later-interval increments and
   is already inside the forecast interval totals. The intra-week pattern (85.5/day for 2 days, then
   59.0/day for 4) was **not** read as an accelerating collapse, because the identical shape on
   07-20/07-21 (+50, +63) reversed immediately (+102, +125).
7. **Spillover ↔ the rest.** Spillover uses the identical affected set (DRC; Uganda), the identical
   anchor date 2026-08-08, the identical horizon dates, and the *same* forecast DRC incidence path
   from §3.1 (505/910/1280/1620) as the hazard weights scaling +1…+3 from +4 — so importation
   probabilities move mechanically with the numbers. Two consequences of the numbers turning down:
   every per-neighbour +4 probability is shaded ~10% (ANY imported 0.315 → 0.288), *and* the hazard
   is more front-loaded than last run (+1 share 0.312 vs 0.250) because a declining epidemic
   concentrates its remaining force of infection early. Probabilities remain far above the
   backward-looking base rate of zero neighbour importations in 13 weeks precisely because §4 still
   holds 0.11–0.18 reacceleration mass and the absolute burden is up (4209 vs 3802 cases). Uganda's
   contained state is why it is a *source* in `source_countries` but contributes little onward
   hazard: Kenya's and Tanzania's probabilities are driven mainly by the DRC corridor.
8. **Anchor harmonisation.** DRC's latest reliable cumulative is 2026-08-08 and Uganda's feed ends
   2026-07-28, but the shared frame requires one `anchor_date`. Rather than carry two anchors,
   Uganda's 20/2 was carried forward 11 days to 2026-08-08 (justified by 37 zero-days, 0 active
   contacts, 0 admissions, 20/20 resolved) and the resulting nowcast uncertainty was pushed into
   Uganda's `unreported_this_week` (0.820 cases / 0.780 deaths — the highest values in the whole
   late-reporting CSV) and into its `hi90` bands, so no information is discarded.
9. **Bad-row exclusion applied consistently everywhere.** The 2026-08-06 row (cases 5, deaths 53) is
   excluded from the weekly series (§3.1), from the ascertainment signals (§6) and from the cohort
   arithmetic (§7); it is instead used *as evidence* in §6 Signal 6 and in §4's elevated +1
   `reacceleration`. The same applies to the empty 08-07 fallback. No deliverable silently treats
   these as data.
10. **Prior-run calibration.** The 2026-08-04 forecast's +1 cumulative medians (4362 cases /
    1982 deaths at 2026-08-09) sat above the realised 4209/1916 at 08-08 (≈4277/1951 calendar-adjusted
    to a full week) — a second consecutive over-forecast, at the lo90–lo50 boundary. Two changes
    follow: (a) the central growth assumption moves from "+4% then flat" to **−8%/week**; (b) the
    interval skew is retained but rebalanced — the downside is now bounded by the arithmetic of a
    declining rate while the upside remains open, so hi90/median at +4 (1.23 on cumulative) is
    similar to last run while lo90/median (0.87) is tighter. This is the only place a prior forecast,
    as opposed to repo data, influenced a number, and it did so only through the shape of the
    revision.

---

## 9. Self-check

- **Interval ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90`: verified row-by-row in `numbers`
  (32 rows), `underreporting` (12 rows), `future_underreporting` (36 rows) ✔.
- **Numbers**: 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 rows + header ✔.
  DRC cumulative = anchor + running sum of interval-new: 4209+505 = 4714; +405 = 5119; +370 = 5489;
  +340 = 5829 ✔. Deaths 1916+260 = 2176; +210 = 2386; +190 = 2576; +170 = 2746 ✔. Uganda
  20 + 0+0+0+0 = 20 ✔; 2 + 0 = 2 ✔. Every cumulative ≥ anchor at every quantile (min DRC case lo90
  4549 > 4209; min DRC death lo90 2086 > 1916; Uganda lo90 = 20 / 2) ✔. All values non-negative
  integers ✔. Marginal CFR on the median path 0.500–0.519 and 51.0–51.5% at the band corners — inside
  the observed same-interval 0.498–0.584 range ✔. Zero-median rows keep non-zero hi90 (Uganda new
  cases 2/2/2/2; new deaths 1/1/1/1); the declining DRC median never has its upper bound collapsed
  (+4 new hi90 780 > median 340) ✔.
- **Turning points**: 40 rows per country (2 metrics × 4 horizons × 5 events) = 80 rows ✔. Regimes
  sum to 1 at every country×metric×horizon: DRC cases +1 0.40+0.18+0.30+0.12 = 1.00; DRC cases +4
  0.35+0.12+0.19+0.34 = 1.00; DRC deaths +2 0.44+0.14+0.24+0.18 = 1.00; Uganda cases +3
  0.80+0.15+0.04+0.01 = 1.00; Uganda deaths +1 0.96+0.02+0.01+0.01 = 1.00 ✔.
  `any_substantial_change` = plateau + peak_decline + reacceleration and
  `continued_trend + any = 1` at all 16 cells ✔. Death `any` ≤ case `any` at every horizon
  (DRC 0.54/0.56/0.58/0.61 vs 0.60/0.60/0.62/0.65; Uganda 0.04/0.06/0.09/0.11 vs
  0.08/0.14/0.20/0.26) ✔. All probabilities interior (0.01–0.96); DRC `continued_trend`, `plateau`
  and `reacceleration` are all non-monotone-decreasing across horizons while `peak_decline` rises,
  which the point-in-time endpoint definition permits ✔.
- **Spillover**: 8 rows per neighbour × 9 + 8 `ANY_NEIGHBOUR` = 80 rows ✔. Non-decreasing across
  +1…+4 for both events and all 10 entities ✔. `local_transmission ≤ imported_case` everywhere ✔.
  ANY bounds `max_i p ≤ ANY ≤ Σ_i p` satisfied at all four horizons for both events (arithmetic in
  §5) ✔. No 0.000 or 1.000 (min 0.001, max 0.288) ✔.
- **Underreporting**: 6 rows per country (2 metrics × 3 quantities) = 12 rows ✔. Transforms coherent:
  0.520 = 1 − 0.480 and 2.08 = 1/0.480; 0.360 = 1 − 0.640 and 1.56 = 1/0.640; 0.130 = 1 − 0.870 and
  1.15 = 1/0.870; 0.070 = 1 − 0.930 and 1.08 = 1/0.930. Quantile-wise, e.g. DRC cases hi90 factor
  3.39 = 1/0.295 = 1/lo90 reporting_rate; lo50 factor 1.72 = 1/0.580 = 1/hi50 reporting_rate ✔.
  Uganda underreporting ≤ DRC for both metrics (0.130 < 0.520; 0.070 < 0.360) ✔. No reporting_rate =
  1.000 (max 0.982) ✔. Rates 3 dp, factors 2 dp ✔.
- **Late reporting**: 18 rows per country (2 metrics × [1 + 4 + 4]) = 36 rows ✔. Identity at the
  median for all four pairs: 0.080+0.036+0.018+0.012+0.538 = 0.684 ✔;
  0.110+0.065+0.038+0.027+0.382 = 0.622 ✔; 0.409+0.145+0.066+0.040+0.160 = 0.820 ✔;
  0.445+0.144+0.062+0.034+0.095 = 0.780 ✔. Recursion exact at the median for all 16
  still_unreported cells ✔. `still_unreported` non-increasing at all five quantiles for all four
  pairs ✔. All fractions in [0, 1], 3 dp ✔. `still_unreported_+4` ≥ §6 `underreporting_rate` for all
  four pairs ✔.
- **Headers** match the five specified schemas exactly. Shared-frame columns are byte-identical
  across every CSV that carries them: `forecast_date` = 2026-08-11; `anchor_date` = 2026-08-08;
  `days_from_anchor` ∈ {8, 15, 22, 29}; `horizon_date` / `horizon_week_ending` ∈ {2026-08-16,
  2026-08-23, 2026-08-30, 2026-09-06}; `current_week_ending` = 2026-08-09 throughout deliverable 5;
  `source_countries` = `DRC;Uganda` throughout deliverable 3 ✔.
- **Traceability**: every quantitative input is one of — the INSP/INRB daily cumulative confirmed
  cases/deaths/recovered, the daily suspected flow, suspected-in-isolation,
  suspected-under-investigation (DRC csv + metadata, including the 08-05 fallback value 14673 and the
  excluded 08-06/08-07 fallbacks), the Uganda case series, the Uganda dashboard snapshot fields and
  staleness metadata, or the SitRep supersession log. The only non-data inputs are the flagged
  structural priors in §5 (neighbour corridor ranking, relative response capacity, generation-lag
  factors), the cluster-size distribution in §3.2, the retrospective-uplift factors (1.30 cases /
  1.45 deaths) and delay-share splits in §7, and the operational bin boundaries in §4 — each flagged
  where used.
