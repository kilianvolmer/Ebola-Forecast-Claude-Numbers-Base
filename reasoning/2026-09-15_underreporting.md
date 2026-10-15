# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-09-15 (from run context — no clock available)
**Type:** present-state nowcast of the **permanent** undercount — confirmed cases and confirmed deaths that are
never captured in the reported series. Keyed to `anchor_date`. Explicitly **not** a +1..+4-week forecast of
counts, regime or spillover, and **not** late-reporting backfill (material that will eventually appear).
Where a signal mixes the two, I say so and carry only the never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-09-15.csv` (12 data rows = 2 countries x 2 metrics x 3 quantities)
**Prior companion:** `reasoning/2026-09-08_underreporting_v2.md` — used as a **prior, not copied**; every number
below is re-derived from the data files. §7 states what moved and why.

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected-in-isolation, suspected-under-investigation; 2026-05-14 -> **2026-09-12** (114 dated rows; 7 new rows 09-06…09-12) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date` **2026-09-10** for all four core indicators: cases **7022**, deaths **3398**, recovered **1671**, isolation **837**. `insp_fallback` = sitrep **N°121 of 12-09-2026** (cases **7200**, deaths **3475**, recovered "**7**"); a second gap fallback = sitrep **N°120 of 11-09-2026** (cases **7113**, deaths **3437**, `grid_indicators_found` = cases + deaths only). Suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `github_parser_conflicts` + `insp_parser_preferred_overrides` = the source-reconciliation record (§1.2) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28** only (still no third row). **All 16 fields on the 07-28 row are byte-identical to the last three weeks**, including `total_persons_tested` = 3525. Both rows: 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows, unchanged for a **seventh** week); last new case 2026-06-21; every row 06-22…07-28 reads `0,20` |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "**Updated 49 days ago**" (was 42), `case_series_end` 2026-07-28, `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` 20, `latest_total_persons_tested` **3525** (unchanged) |
| `data/processed/outdated_INSP_reports.csv` | Still exactly **3** superseded sitrep PDFs, newest `moved_at` 2026-07-28 -> **no republication event in 49 days**; used qualitatively only |
| `reasoning/2026-09-08_underreporting_v2.md` | Prior (DRC r_c 0.590 / r_d 0.810; Uganda 0.870 / 0.920), its `CFR_obs` = 0.520, its `p_true` = 0.3788, its stationary no-outcome-share test for r_A, its Uganda binomial benchmark, its 07-22 sweep sizing, and — critically — its **stated downside risk** that "the pipeline improvement could be a one-week phenomenon… if the deaths column starts dropping again next week, part of that move should be given back" (its uncertainty #8), which this run can now test (§1.1, §3.6) |

### 1.1 Data-quality events this week — cases/deaths clean for 23 straight days; auxiliary indicators regressed

**The two metrics I estimate are complete on every one of the 7 new days.** Rows 09-06…09-12 all carry
`national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths`, monotone throughout, with **no
reconstruction needed anywhere**. Counting back to 08-21 that is **23 consecutive days** with both core metrics
published. The prior run's explicit downside risk — that the deaths column would start dropping again — **did
not materialise**, so its +0.020 move on r_d is confirmed rather than given back (§7).

**But the auxiliary indicators regressed on the last two days, and one sitrep parse was corrupt.**
- **09-11** (sitrep **N°120**): `grid_indicators_found` = cases + deaths **only**. CSV row
  `DRC,2026-09-11,7113,3437,,,,,` — recovered and isolation blank.
- **09-12** (sitrep **N°121**): `grid_indicators_found` = cases, deaths **and recovered**, but the parsed
  recovered value is "**7**" — arithmetically impossible against 1671 on 09-10 (recovered is strictly monotone
  in this series). The combiner **correctly quarantined it**: the CSV row is
  `DRC,2026-09-12,7200,3475,,,,,` with recovered blank. This is the same pattern as the prior run's 08-30
  quarantine, which was later vindicated by clean publication.

So the pipeline is **not** uniformly better than last week: last week delivered 16/16 days complete on all four
core indicators; this week delivers 5/7 (09-06…09-10) complete on four and 2/7 on two. The regression is
confined to *recovered* and *isolation*, i.e. to the inputs of the outcome-completeness diagnostics (§3.4,
§3.5), not to the reported metrics themselves. I debit for this (§3.8) but do not let it touch the case/death
anchor, which is clean.

**Dark channels, now darker still.**
- `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation`: `latest_date`
  **2026-08-04** (270 and 13393). 08-04 -> 09-12 = **39 days** stale (was 32). Alert inflow and queue depth
  carry no new information for a **sixth** consecutive week.
- `national_cumulative_suspected_deaths`: last value **91 on 2026-07-11**. 07-11 -> 07-31 = 20 d; + August 31 d
  = 51; + 09-01…09-12 = 12 d -> total **63 days** stale (was 56), and in `missing_columns` for every fallback
  since.
- No value revisions this week: every previously published figure 08-21…09-10 reads identically to last run
  (including the 08-25 deaths value **2744** adopted last week under the authority rule, §1.2).

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs (`INRB-UMIE/BDBV2026-Data`) and a direct parse of the INSP sitrep PDF grid. The
metadata records every same-date conflict and its resolution. Two standing resolutions, both re-checked and
adopted unchanged:

- On the large majority of conflict dates the **mirror is retained** (`resolution: github_retained`), and
  inspection shows why — the parser values there are obviously corrupt (05-28 recovered `1000001`, 05-29 deaths
  `2026`, 06-10 cases `1`, etc.).
- On exactly **two** dates the resolution is `parser_preferred_override`, i.e. the **direct national sitrep read
  wins over the mirror** — `2026-08-08` (cases 4209 -> **4294**, deaths 1916 -> **1960**; sitrep N°86) and
  `2026-08-25` (deaths 2755 -> **2744**; sitrep N°103).

**At this week's anchor the two channels do not conflict; they are staggered.** The mirror's `latest_date` is
09-10 (all four indicators) and 09-11 / 09-12 come only from the direct sitrep parse (N°120, N°121). The two
overlap cleanly and monotonically: 7022 -> 7113 -> 7200 (+91, +87) and 3398 -> 3437 -> 3475 (+39, +38), both
squarely inside the recent daily range (§3.0). The one place the sitrep parse *is* wrong (recovered "7" on
09-12) is precisely the field the combiner dropped. **National-MoH sitrep over aggregator is therefore the rule
applied at the anchor, and the mirror corroborates it through 09-10.** Uganda has a single national-MoH
dashboard source; its snapshot CSV, case series and metadata agree exactly (20 cases, 2 deaths, 3525 tested,
as-of 2026-07-28). **No WHO/MoH-vs-aggregator conflict exists anywhere in the repo.**

### 1.3 Benchmark availability — stated plainly

There is **no external expected-BDBV-CFR band anywhere in this repository.** `Grep` over `data/` for
`burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|probable|CFR|case.fatality`
(case-insensitive) returns **0 matches across 0 files** — re-run this week with `CFR` and `case-fatality` added
to the prior run's pattern, same result. The only CFR benchmark applied below is derived **inside the repo** —
Uganda's fully-resolved cohort CFR of 2/20 (§4.1) — and it is labelled and treated as highly uncertain (n = 20).
**No remembered or outside number is used anywhere in this file.**

### 1.4 One calendar discrepancy, recorded and immaterial

The run context describes 2026-09-15 as "a Monday" with "week-endings of Sunday". The **in-repo** calendar
string disagrees: `dashboard_as_of_text` = "Tuesday, 28 July 2026" fixes 07-28 = Tuesday; 2026 is not a leap
year (2026/4 = 506.5), so day-of-year(07-28) = 31+28+31+30+31+30+28 = **209** and day-of-year(09-15) =
31+28+31+30+31+30+31+31+15 = **258**; 258 − 209 = 49; 49 mod 7 = **0** -> **Tuesday**. This is independently
corroborated by `dashboard_updated_relative` = "Updated 49 days ago" (07-28 + 49 = 2026-09-15 exactly, i.e. the
scrape ran on `forecast_date`), and by the Tuesday cadence of all eight runs (07-28, 08-04, 08-11, 08-18,
08-25, 09-01, 09-08, 09-15). Nor does DRC report on Sunday week-endings — INSP publishes a numbered sitrep
essentially daily (N°120 on 09-11, N°121 on 09-12). **I use 2026-09-15 as `forecast_date` as instructed;
nothing in this nowcast depends on the day-of-week, since there are no horizons.**

---

## 2. Frame

### 2.1 Countries in / out

**Included — DRC.** Large and active transmission: 8 confirmed cases on 2026-05-14 -> **7200** on 2026-09-12;
**+596** confirmed cases and **+300** confirmed deaths in the 7 days since the prior anchor (09-05).

**Included — Uganda, with the same standing caveat.** `local_cases` = 5 alongside `imported_cases` = 15, i.e.
documented in-country onward transmission, so this is **not** a single-imported / recovered / medevac-only
situation and is not excludable on that ground. But Uganda's own transmission is, on the data, **over or
dormant**: `new_confirmed_cases` = 0 on every one of the **37** consecutive observed days 2026-06-22 ->
2026-07-28 (06-22…06-30 = 9 days, 07-01…07-28 = 28 days, 9 + 28 = 37 ✓), `active_contacts_under_follow_up` = 0,
`current_admissions` = 0, all outcomes resolved (18 + 2 = 20). For a **seventh** consecutive week the case
series received no new days. The Uganda rows are therefore a **retrospective ascertainment statement about the
cumulative 20 cases / 2 deaths as of 2026-07-28**, not a statement about an ongoing epidemic.

**Excluded.** None on the medevac/imported rule: no third country appears anywhere in `data/processed/`
(confirmed by `Glob` — six files, DRC and Uganda only), so there is no imported-only or medevac-only
jurisdiction in the repo to drop. Uganda's 15 imported cases sit *inside* an included country alongside 5
locally acquired ones; they are not a separate excludable jurisdiction. Stated explicitly as instructed.

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-09-12** — newest reliable counts in the repo: **7200 confirmed cases, 3475
  confirmed deaths** (INSP sitrep **N°121**, `insp_fallback` in the metadata, and the last row of the CSV).
  **Three** days before `forecast_date`. Monotone and smooth from the mirror-corroborated 09-10 (7022 / 3398),
  with daily increments (+91, +87 cases; +39, +38 deaths) inside the recent range, so no reconstruction and no
  quarantine is needed for either reported metric. *Recovered and isolation are only current to 2026-09-10*
  (**1671** and **837**, the mirror `latest_value`s); every diagnostic that needs them is computed at 09-10 and
  labelled as such (§3.0, §3.4, §3.5).
- **Uganda: `anchor_date` = 2026-07-28** — `dashboard_as_of_date` and `case_series_end`: **20 confirmed cases,
  2 deaths**, 18 recoveries, 3525 persons tested. **Forty-nine** days before `forecast_date`, confirmed by
  `dashboard_updated_relative` = "Updated 49 days ago".

Suspected cases / under-investigation are current only to **08-04** (39 days) and suspected deaths to **07-11**
(63 days); each staleness gap is handled where that indicator is used.

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities

**At the anchor (2026-09-12):** confirmed cases C = **7200**; confirmed deaths D = **3475**.
- Crude cumulative CFR = 3475 / 7200 = **0.482639**
  [7200 x 0.48 = 3456; 3475 − 3456 = 19; 19/7200 = 0.0026389 -> 0.4826389 ✓]

**At 2026-09-10 (last day with all four indicators):** C = 7022, D = 3398, R = 1671, isolation = 837.
- Resolved outcomes = 3398 + 1671 = **5069**; confirmed cases with no recorded outcome = 7022 − 5069 = **1953**
  = 1953/7022 = **27.81%** [7022 x 0.278 = 1952.1; +0.9/7022 = 0.000128 -> 0.278128 ✓].
- No-outcome share over time: 38.25% (07-25) -> 33.29% (08-11) -> 31.95% (08-15) -> 30.72% (08-20) -> 29.54%
  (08-28) -> 28.48% (09-05) -> **27.81%** (09-10). **Tenth consecutive fall.**
- Pooled resolved-outcome CFR (known biased **up**) = 3398/5069 = **0.67035**
  [5069 x 0.67 = 3396.23; +1.77/5069 = 0.000349 -> 0.670349 ✓], down from 0.6722 (09-05) and 0.6832 (08-28).
- Crude CFR at 09-10 = 3398/7022 = **0.48391** [7022 x 0.48 = 3370.56; 7022 x 0.0039 = 27.39; sum 3397.95 ✓].

**Increments since the prior anchor (09-05 -> 09-12, 7 days):** cases **+596** (85.14/day), deaths **+300**
(42.86/day), recovered **+123** over the 5 days to 09-10 (24.6/day). Incremental CFR = 300/596 = **0.50336**
[596 x 0.5034 = 300.03 ✓].

**Daily increments in the new window** (all values published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec. | isolation |
|---|---|---|---|---|---|---|---|
| 09-05 (prior anchor) | 6604 | — | 3175 | — | 1548 | — | 851 |
| 09-06 | 6686 | +82 | 3226 | +51 | 1563 | +15 | 819 |
| 09-07 | 6757 | +71 | 3267 | +41 | 1590 | +27 | 813 |
| 09-08 | 6843 | +86 | 3310 | +43 | 1611 | +21 | 833 |
| 09-09 | 6942 | +99 | 3349 | +39 | 1647 | +36 | 823 |
| 09-10 | 7022 | +80 | 3398 | +49 | 1671 | +24 | 837 |
| 09-11 | 7113 | +91 | 3437 | +39 | — | — | — |
| **09-12 (anchor)** | **7200** | **+87** | **3475** | **+38** | — | — | — |

[Case increments 82+71+86+99+80+91+87 = **596** = 7200 − 6604 ✓. Death increments 51+41+43+39+49+39+38 =
**300** = 3475 − 3175 ✓. Recovered increments 15+27+21+36+24 = **123** = 1671 − 1548 ✓.
Case rates span 71–99 against a window mean of 596/7 = 85.14; largest single day 99/85.14 = **1.163x**.
**No reconciliation dump in this window** — compare 07-22's 4.59x (§3.2).]

### 3.1 Signal A — deaths caught up with the case rise at the expected lag (this partly falsifies last week's "wider net" reading)

Trailing 7-day increments at every day of the new window:

| 7-day window ending | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|
| 09-05 (prior anchor) | 6604 − 6041 = **563** | 3175 − 2911 = **264** | **0.4689** |
| 09-06 | 6686 − 6100 = **586** | 3226 − 2950 = **276** | 276/586 = **0.4710** |
| 09-07 | 6757 − 6186 = **571** | 3267 − 3007 = **260** | 260/571 = **0.4553** |
| 09-08 | 6843 − 6250 = **593** | 3310 − 3039 = **271** | 271/593 = **0.4570** |
| 09-09 | 6942 − 6342 = **600** | 3349 − 3072 = **277** | 277/600 = **0.4617** |
| 09-10 | 7022 − 6436 = **586** | 3398 − 3095 = **303** | 303/586 = **0.5171** |
| 09-11 | 7113 − 6522 = **591** | 3437 − 3134 = **303** | 303/591 = **0.5127** |
| **09-12 (anchor)** | 7200 − 6604 = **596** | 3475 − 3175 = **300** | 300/596 = **0.5034** |

[Checks: 586 x 0.5171 = 303.02 ✓; 591 x 0.5127 = 303.01 ✓; 596 x 0.5034 = 300.03 ✓; 571 x 0.4553 = 259.98 ✓.]

Three-point means, anchor end vs a week earlier:
- **Cases:** (586 + 591 + 596)/3 = 1773/3 = **591/week = 84.4/day**, vs (573 + 577 + 563)/3 = 1713/3 =
  **571/week = 81.6/day** -> **+3.5%** (591/571 = 1.0350).
- **Deaths:** (303 + 303 + 300)/3 = 906/3 = **302/week = 43.1/day**, vs (271 + 272 + 264)/3 = 807/3 =
  **269/week = 38.4/day** -> **+12.3%** (302/269 = 1.1227).
- **Incremental CFR:** (0.5171 + 0.5127 + 0.5034)/3 = 1.5332/3 = **0.5111**, vs
  (0.4730 + 0.4714 + 0.4689)/3 = 1.4133/3 = **0.4711** -> **+8.5%** (0.5111/0.4711 = 1.0849).

Non-overlapping weeks: 08-22->08-29 = 527 cases / 269 deaths (75.3 / 38.4 per day); 08-29->09-05 = 563 / 264
(80.4 / 37.7); 09-05->09-12 = **596 / 300** (85.1 / 42.9). Cases rising steadily ~5–7% a week; deaths flat for
two weeks then **+12.3%**.

**What this does to last week's argument.** The prior run observed a +12.0% jump in case bookings that deaths
did **not** follow, and read that (at part strength, explicitly flagged as indirect) as evidence of a *wider
detection net* reaching less-severe infections. One 6-day lag later, **deaths did follow, by +12.3%** — almost
exactly the same proportion. The clean reading is that the case rise was **transmission**, not detection, and
that the apparent CFR dip was the lag artefact the prior run's own bias argument predicted. I therefore
**withdraw the wider-net reading** and take no ascertainment credit from the case re-acceleration this week.
That is the main reason r_c does not rise further (§3.8).

**Direction-of-bias check, applied consistently.** Incidence is now near-flat (weekly case ratio 591/571 =
**1.035**), so the contemporaneous estimator's lag bias is small. De-lagging explicitly (deaths in a 7-day
window vs cases in the same-length window shifted back 6 days):
- deaths 09-05…09-12 (**300**) vs cases 08-30…09-06 (6686 − 6100 = **586**) -> 300/586 = **0.5120**
  [586 x 0.512 = 300.03 ✓]
- deaths 09-04…09-11 (**303**) vs cases 08-29…09-05 (6604 − 6041 = **563**) -> 303/563 = **0.5382**
  [563 x 0.5382 = 303.01 ✓]

Mean **0.5251**. The apparent confirmed-case CFR is bracketed **[0.511, 0.525]** by contemporaneous and
de-lagged estimators — **a width of 0.014, against 0.043 last week and 0.076 the week before.** With incidence
near-flat, the two families have converged, which is exactly when `CFR_obs` is best identified. This is a
genuine narrowing argument for the DRC intervals.

### 3.2 Signal B — count-harmonisation sweeps: still direction + metric-ordering only

The 2026-07-22 event, **re-derived from the CSV this run** (not copied). Baseline from the nine non-dump
flanking days 07-18…07-21 and 07-23…07-27:
- cases: 77 + 79 + 50 + 63 + 68 + 102 + 125 + 62 + 98 = **724**; 724/9 = **80.44/day**
- deaths: 37 + 37 + 32 + 34 + 40 + 45 + 51 + 32 + 50 = **358**; 358/9 = **39.78/day**

Booked on 07-22: cases 2905 − 2536 = **369**; deaths 1269 − 1033 = **236**. Excess = 369 − 80 = **289 cases**
and 236 − 40 = **196 deaths**. Recovered moved only 506 -> 519 = **+13** that day.

Two readings of its depth, both showing deaths deeper than cases (**the durable content of Signal B**):
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths ->
  deaths **18.97/11.40 = 1.66x** as deep proportionally.
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR 358/724 =
  **0.4945** -> the sweep was **1.37x** more death-heavy than the running series. A retrospective sweep of
  fatal/community material, not a general data migration.

**Sweep clock: 07-22 -> 09-12 = 52 days** (07-22 -> 08-22 = 31 d; 08-22 -> 09-12 = 21 d) against a visible
inter-sweep cadence of 32 / 7 / 16 days. Pro-rating the last full inter-sweep interval would now imply
52/16 x 11.40% = **37.1%** of cases and 52/16 x 18.97% = **61.7%** of deaths held-but-unprinted
[3.25 x 11.40 = 37.05; 3.25 x 18.97 = 61.65 ✓]. **A 62% held death stock is flatly incredible**, and the
evidence against it strengthens every week: 23 consecutive days with both core metrics published, no daily
event above 1.17x the local mean, and six reconstruction validations across the prior two runs. **Signal B
therefore contributes direction and metric ordering only (deaths ~1.66x more under-ascertained than cases in
depth), and no magnitude.** A small debit is retained for the lengthening clock (§3.8), because the system has
now gone 52 days without a reconciliation event of any kind.

### 3.3 Signal C — the suspected-death channel, dark for 63 days (direction: reported < true; deaths only)

`national_cumulative_suspected_deaths` still stops at **2026-07-11, value 91** — **63 days** stale at the
anchor. Because the reported metric is **confirmed** deaths only, probable Ebola deaths are structurally
excluded from the numerator forever unless a swab is obtained.

The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then 64, 49, 54, 35, …), so
despite its name it is a periodic count and admits two readings. Both re-computed from the CSV this run:

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths. As a share of same-day confirmed
deaths, all 11 July dates available: 41/452 = 0.0907080; 63/473 = 0.1331924; 67/492 = 0.1361789;
110/506 = 0.2173913; 23/521 = 0.0441459; 70/580 = 0.1206897; 92/600 = 0.1533333; 60/625 = 0.0960000;
81/648 = 0.1250000; 91/672 = 0.1354167; 91/702 = 0.1296296. Sum = **1.3816858**; mean = 1.3816858/11 =
**0.1256078**. If roughly half that pool is truly Ebola and never confirmed, missed deaths ≈ 6.28% of confirmed
-> r from this channel ≈ 1/1.0628 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum
= 41+63+67+110+23+70+92+60+81+91+91 = **789**; mean **71.727 per report**. New confirmed deaths 07-01…07-11 =
(702 − 438)/11 = 264/11 = **24.0/day**, so the flagged-death flow is **71.727/24.0 = 2.989x** the
confirmed-death flow. If only 8–15% of that flow is true Ebola never confirmed: 0.08 x 71.727 = 5.74/day and
0.15 x 71.727 = 10.76/day missed -> r ≈ 24/29.74 = **0.807** down to 24/34.76 = **0.690**.

The two readings straddle **0.690–0.941**; midpoint (0.690 + 0.941)/2 = **0.8155**. Two changes this week, both
adverse: (i) the extrapolation stretch from the July calibration widened to 43.1/24.0 = **1.797x** (last week
1.600x; before that 1.59x and 1.93x) — the current death regime has moved further from the calibration period;
(ii) the channel is 7 days darker still. **Adopted centre held at 0.805** (no move toward the arithmetic
midpoint this week, given the widened stretch), and it remains the widest single input to the deaths interval.

### 3.4 Signal D — the observed confirmed-case CFR, de-lagged and re-derived

**De-lagged cohort CFRs** (cumulative cases reported by T vs cumulative deaths reported by T+6; all values
published, none reconstructed):

| cohort T | cases by T | deaths by T+6 | CFR | arithmetic check |
|---|---|---|---|---|
| 09-01 | 6250 | 3267 (09-07) | **0.5227** | 6250 x 0.5227 = 3266.88; +0.12/6250 = 0.00002 -> 0.52272 ✓ |
| 09-02 | 6342 | 3310 (09-08) | **0.5219** | 6342 x 0.5219 = 3309.89; +0.11/6342 = 0.00002 -> 0.52192 ✓ |
| 09-03 | 6436 | 3349 (09-09) | **0.5204** | 6436 x 0.52 = 3346.72; +2.28/6436 = 0.000354 -> 0.520354 ✓ |
| 09-04 | 6522 | 3398 (09-10) | **0.5210** | 6522 x 0.521 = 3397.96 ✓ |
| 09-05 | 6604 | 3437 (09-11) | **0.5204** | 6604 x 0.52 = 3434.08; +2.92/6604 = 0.000442 -> 0.520442 ✓ |
| 09-06 | 6686 | 3475 (09-12) | **0.5197** | 6686 x 0.5197 = 3474.71; +0.29/6686 = 0.0000434 -> 0.519743 ✓ |

Sum = 0.52272 + 0.52192 + 0.52035 + 0.52101 + 0.52044 + 0.51974 = **3.12618**; mean = 3.12618/6 = **0.52103**.

> **The de-lagged cohort CFR is flat for a third consecutive week: 0.5200 (08-17…08-22) -> 0.5225 (08-25…08-30)
> -> 0.5210 (09-01…09-06).** Three weeks inside a ±0.5% band. This is the run's key discipline point, and it
> carries a strong corollary for cases: **if the detection net had genuinely widened to catch milder
> infections, the case-fatality among confirmed cases would have fallen.** It has not. The severity mix of the
> detected stratum is stable, so the detected *fraction* is stable — which, with §3.1, is why r_c is held
> rather than raised.

*Bias note, stated symmetrically.* Under near-flat incidence and a ~6-day confirmation->death lag, cumulative
deaths by T+6 ≈ CFR x cumulative cases by T, so this estimator is approximately unbiased; if the true mean lag
exceeds 6 days it is biased **down**. The weekly case ratio is 591/571 = **1.035** (near-flat), so residual bias
is smaller this week than in any prior run — which is why this estimator carries the most weight.

**Crude CFR — plateaued in a narrow band.** 0.48077 (09-05) -> 0.48249 (09-06) -> 0.48350 (09-07) -> 0.48371
(09-08) -> 0.48242 (09-09) -> **0.48391** (09-10, local max) -> 0.48320 (09-11) -> **0.48264** (09-12).
09-05 -> 09-12: (0.482639 − 0.480770)/7 = +0.001869/7 = **+0.000267/day**, against **−0.00008/day** last week,
**+0.000712/day** the week before and **+0.001110/day** before that. So the eight-week climb has not resumed —
the series is oscillating in **[0.4824, 0.4839]** — but it has not turned down either. The right-censoring
wedge between the crude CFR and the true confirmed-case CFR is stable, so the censoring allowance added on top
of the crude reading should be held, not shrunk further.

**Flow resolved-outcome CFR — turned back up (deaths accelerated, recoveries did not).** Deaths ÷ (deaths +
recoveries) booked in the trailing 7 days (needs recovered, hence computed to 09-10):
- week ending 08-29: 269 deaths, recovered 1366 − 1215 = 151 -> 269/420 = **0.6405**
- week ending 09-05: 264 deaths, recovered 1548 − 1366 = 182 -> 264/446 = **0.5919**
- week ending 09-08: 271 deaths, recovered 1611 − 1439 = 172 -> 271/443 = **0.6117** [443 x 0.6117 = 270.98 ✓]
- week ending 09-10: 303 deaths, recovered 1671 − 1495 = 176 -> 303/479 = **0.6326** [479 x 0.6326 = 303.02 ✓]

The pooled family keeps falling (0.6866 -> 0.6832 -> 0.6722 -> **0.6704**), but the flow family reversed
(0.5919 -> **0.6326**). Recovery booking slowed to **24.6/day** (123 over 5 days) from 27.6/day, while death
booking rose to 42.9/day. Two readings: (a) genuine severity/mortality rise; (b) recovery *recording* falling
behind while death recording keeps up. (b) is the ascertainment-relevant one and it is mildly adverse for the
outcome-completeness diagnostic — though it cuts the *other* way for r_d specifically (a register that keeps
booking deaths promptly is the direct observable for within-register death recording).

**14-day smoothed incremental** 08-29 -> 09-12: cases 7200 − 6041 = **1159** (82.79/day), deaths 3475 − 2911 =
**564** (40.29/day), ratio 564/1159 = **0.48663** [1159 x 0.4866 = 563.97 ✓].

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.522**, plausible range **[0.490, 0.560]**
> (six de-lagged cohorts averaging **0.5210**, now the least-biased estimator of the series; de-lagged
> incremental **0.5251**; contemporaneous incremental **0.5111**, now near-unbiased under flat incidence;
> 14-day smoothed **0.4866** and crude **0.4826** as right-censored floors; flow resolved-outcome **0.6326**
> and pooled resolved-outcome **0.6704** as upper bounds). Prior adopted 0.520 — a **+0.4%** move, essentially
> a hold, reflecting that the de-lagged level is unchanged while the contemporaneous estimator has come back up
> to meet it.

**Sub-signal for deaths — within-register death recording (r_A), stationary no-outcome-share test.**

Under perfect outcome recording the stock of cases with no recorded outcome should equal the cases confirmed
within the last ~(mean time from confirmation to outcome recording) days. Computed at **09-10** (the last day
with recovered): observed stock share = **27.81%**. Cases confirmed in the trailing window, from the CSV:

| trailing window (to 09-10) | cases confirmed | share of 7022 | excess over the observed 27.81% |
|---|---|---|---|
| 18 d (08-23 -> 09-10) | 7022 − 5584 = 1438 | **20.48%** | 27.81 − 20.48 = **7.33 pp** |
| 21 d (08-20 -> 09-10) | 7022 − 5375 = 1647 | **23.45%** | **4.36 pp** |
| 24 d (08-17 -> 09-10) | 7022 − 5105 = 1917 | **27.30%** | **0.51 pp** |
| 25 d (08-16 -> 09-10) | 7022 − 5021 = 2001 | **28.50%** | **−0.69 pp** (none) |

[7022 x 0.2048 = 1438.1 ✓; 7022 x 0.2345 = 1646.7 ✓; 7022 x 0.2730 = 1917.0 ✓; 7022 x 0.2850 = 2001.3 ✓]

So the **permanently unaccounted** share of confirmed cases is bracketed **0–7.3%, centre ~4.4%** — a near-exact
replication of last week's 0–7.3% / 4.5%, which is reassuring about the method's stability (though not about
its correctness; it still depends on an unobserved mean time-to-outcome-recording). Converting to missed deaths,
with the share of the truly-lost who died set at 25% / 33% / 45%:

| unaccounted share | count (of 7022) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 140 | 25% | 35 | 3398/3433 = **0.990** [3433 x 0.98980 = 3397.99 ✓] |
| 4.4% | 309 | 33% | 102 | 3398/3500 = **0.971** [3500 x 0.97086 = 3398.01 ✓] |
| 8.0% | 562 | 45% | 253 | 3398/3651 = **0.931** [3651 x 0.93071 = 3398.02 ✓] |

*Cross-check that the register does not force a loss.* At CFR_obs = 0.522, expected eventual deaths (at 09-10)
= 7022 x 0.522 = **3665** (recorded 3398 = **92.7%**) and expected eventual recoveries = 7022 x 0.478 = **3357**
(recorded 1671 = **49.8%**); pending 267 deaths + 1686 recoveries = **1953** = exactly the observed no-outcome
stock. Deaths precede recoveries, so the ordering is expected; the point is that the aggregate arithmetic is
fully satisfiable with **no** lost outcomes at all, so within-register loss must be inferred from quality
signals rather than forced.

> **r_d given confirmation ("within-register death recording") ≈ 0.931–0.990, centre ~0.955** — a **+0.005**
> move on last week's 0.950, not the full move to the method's own 0.971 centre. The small move is licensed by
> (i) the exact replication of the bracket, (ii) the tenth consecutive fall in the no-outcome share, and
> (iii) the death register keeping pace with a +12.3% death flow with no visible delay. It is held back from
> 0.971 because the retired 07-22-cohort estimator, taken at 30–40% over-credit, argued for 0.90–0.93; that
> disagreement is carried as interval width, not as a median move.

### 3.5 Signal E — capacity: isolation stock up, per-case ratio flat after last week's retrace

`national_suspected_cases_in_isolation`, published 09-06…09-10 (819, 813, 833, 823, 837), **missing 09-11 and
09-12** (§1.1).

7-day means: 09-04…09-10 = (817+851+819+813+833+823+837)/7 = **5793**/7 = **827.57**; 08-28…09-03 =
(896+619+814+830+869+770+738)/7 = **5536**/7 = **790.86** -> stock **+4.6%** (827.57/790.86 = 1.0464).

Suspects in isolation per weekly confirmed case (stock at T ÷ cases booked in the 7 days ending T):

| date | isolation stock | cases in prior 7 d | per weekly case | check |
|---|---|---|---|---|
| 08-11 | 570 | 4566 − 3973 = 593 | **0.961** | 593 x 0.961 = 569.9 ✓ |
| 08-20 | 737 | 5375 − 4727 = 648 | **1.137** | 648 x 1.1373 = 736.97 ✓ |
| 08-28 | 896 | 487 | **1.840** (series maximum) | 487 x 1.840 = 896.1 ✓ |
| 09-05 | 851 | 563 | **1.512** | 563 x 1.512 = 851.3 ✓ |
| 09-08 | 833 | 593 | **1.405** | 593 x 1.4047 = 832.99 ✓ |
| 09-09 | 823 | 600 | **1.372** | 600 x 1.3717 = 823.02 ✓ |
| **09-10 (last published)** | **837** | **586** | **1.428** | 586 x 1.4283 = 836.98 ✓ |

Three-point mean at 09-10 = (1.405 + 1.372 + 1.428)/3 = 4.205/3 = **1.402**, against last week's **1.405** ->
**−0.2%, i.e. flat**. Still **+23.3%** on the 08-20 reading (1.402/1.137 = 1.233) and **+45.9%** on 08-11
(1.402/0.961 = 1.459).

**Reading.** Last week's 16.3% retrace has **stopped**: the stock rose 4.6% while confirmations rose ~3.5%, so
capacity and throughput are growing together and the per-case ratio is stable at a historically favourable
level. This converts last week's small debit into a small credit.

**Two-sided caveat, restated.** A rising suspected-in-isolation stock can mean a wider net (ascertainment up) or
suspects accumulating because laboratory confirmation is slow (a **backfill** mechanism, not permanent loss).
This week stock and confirmations rose together at similar rates, which is the throughput reading and is
neutral-to-mildly-positive on either interpretation.

**The investigation queue channel is dark for 39 days** (13393 at 08-04). Computing it against the anchor gives
13393/7200 = 1.860, an **artefact** of a frozen numerator over a growing denominator, which I do not treat as
evidence. Last measured queue growth: 12010 (07-25) -> 14673 (08-05) = +2663/11 d = **+242.1/day**;
extrapolated 39 days from 08-04 gives 13393 + 39 x 242.1 = 13393 + 9442 = **22835** (used only for the
feasibility check in §3.8, flagged as extrapolation).

### 3.6 Signal F — reporting-system state (net: mildly positive for the reported metrics, mildly negative for the auxiliaries)

Positives, all verifiable in-repo:
- **23 consecutive days (08-21…09-12) with both confirmed cases and confirmed deaths published**, monotone,
  with no reconstruction needed. **The prior run's stated downside risk — a relapse of the deaths column — did
  not occur.** That is the single most decision-relevant fact of this run, because last week's +0.020 on r_d
  was explicitly provisional on it.
- The anchor (09-12) is **3 days** before `forecast_date`, comes from a numbered national sitrep (N°121), and
  is corroborated through 09-10 by the mirror's per-indicator `latest_date` for all four core indicators.
- 09-06…09-10 (5 days) complete on all four core indicators.

Negatives:
- **09-11 and 09-12 carry only cases and deaths**; recovered and isolation are absent, so every
  outcome-completeness and capacity diagnostic is 2 days behind the anchor.
- **The 09-12 sitrep parse produced a corrupt recovered value ("7"), correctly quarantined by the combiner.**
  Direct evidence that the direct-parse channel is not clean, even when the mirror has not yet caught up.
- Suspected cases and under-investigation dark **39 days**; suspected deaths dark **63 days**.
- `outdated_INSP_reports.csv` shows no republication event in **49 days**.

Net: a good but not perfect week — strong where it matters for the reported metrics, weaker on the auxiliaries.
This **confirms** last week's median rather than extending it, and the interval narrowing is modest.

### 3.7 Signal G — not measurable in this repository (widen only, never shift)

`Grep` across `data/` for
`burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|probable|CFR|case.fatality`
(case-insensitive) returns **0 matches in 0 files**. The task lists community-death share, unsafe burials,
contact-follow-up gaps (DRC), abscondments, insecure/M23-zone coverage, lab turnaround and care-seeking
barriers as signals; for DRC the repo contains **no measurement of any of them**. They are handled by widening
intervals, and because they all point the same way (more loss) both DRC distributions keep a longer low tail
than high tail on deaths.

### 3.8 Combining for DRC

**Deaths.** Channels and their directions:

| channel / signal | in-repo basis | implied factor or push |
|---|---|---|
| A: deaths of confirmed cases never recorded | stationary no-outcome-share test replicated: 0–7.3% of cases permanently unaccounted, centre 4.4%, x 25–45% dying (§3.4) | r_A ≈ 0.931–0.990, centre **0.955** |
| B: deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.3) | r_B ≈ 0.690–0.941, centre **0.805** |
| **23 consecutive days with cases+deaths published; the prior run's flagged relapse risk did not occur (§1.1, §3.6)** | the deaths-column improvement is durable, not a one-week artefact | pushes up **+0.004** |
| no-outcome share 28.48% -> **27.81%** (10th fall); pooled resolved-outcome 0.6722 -> **0.6704**; death register absorbed a +12.3% flow with no visible delay (§3.0, §3.4) | outcome and death recording still improving | pushes up **+0.006** |
| isolation per weekly case **1.402** (was 1.405), stock **+4.6%**; retrace halted, level still +23.3% on 08-20 (§3.5) | capacity stabilised | up **+0.002** |
| recovered/isolation absent on 09-11 and 09-12; sitrep N°121 emitted a corrupt recovered value ("7"), quarantined (§1.1) | direct-parse channel demonstrably imperfect; diagnostics 2 days stale | down **−0.003** |
| suspected-death indicator dark **63 days** (was 56) and the extrapolation stretch widened to **1.797x** (was 1.600x) (§3.3) | weaker death channel, un-narrowable | down **−0.006** |
| harmonisation sweeps: **52 days** since 07-22; linear model would imply an incredible 61.7% held death stock, so demoted to direction only (§3.2) | direction and metric ordering only | down **−0.004** |
| community-death share, unsafe burials, insecurity/M23, lab turnaround, DRC contact follow-up, care-seeking barriers (§3.7) | **not in repo** | widen only |

Arithmetic: naive independent product of the two measurable channels = 0.955 x 0.805 = **0.768775**
[0.955 x 0.8 = 0.764; 0.955 x 0.005 = 0.004775; sum = 0.768775 ✓]. That double-counts, because part of the
suspected-death pool consists of already-confirmed cases' deaths (channel A material). Prior runs credited that
overlap at +0.043 to +0.050, and last run at +0.044; channel A's loss is now 4.5% (vs 5.0%), so slightly less
overlap — I apply **+0.042**: 0.768775 + 0.042 = **0.810775**.
Then net the directional items: +0.004 (pipeline durability) + 0.006 (outcome/death recording) + 0.002
(capacity) − 0.003 (auxiliary regression) − 0.006 (63-day dark channel) − 0.004 (sweep clock) = **−0.001**.
0.810775 − 0.001 = **0.809775 ≈ 0.810**.

> **DRC deaths: r_d median 0.810 (held); 50% [0.742, 0.870]; 90% [0.650, 0.932].**
> Factor: median **1.23**, 90% [1.07, 1.54]. (Prior: 0.810, 50% [0.740, 0.870], 90% [0.645, 0.935]. The median
> is **held**, which is the substantive result: last week's large +0.020 move was provisional on the pipeline
> improvement persisting, and it did — but the gains (durable deaths column, 10th fall in the no-outcome share,
> capacity stabilised) are almost exactly offset by the darker suspected-death channel, the widened
> July-calibration stretch, the auxiliary-indicator regression and the 52-day sweep clock. Interval widths
> trimmed marginally — 50% 0.130 -> **0.128**, 90% 0.290 -> **0.282** — on the strength of a reconstruction-free
> 3-day-old anchor and a third flat week of the de-lagged CFR; the low tail keeps the longer side (0.160 vs
> 0.122) for the unmeasurable channels of §3.7.)

**Cases, via the CFR-gap identity.** Every confirmed death is also a confirmed case, so with
D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.522** (§3.4) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:

- **Lower anchor (in-repo, small-n, labelled uncertain):** Uganda's fully-resolved cohort CFR = 2/20 =
  **0.100**, exact 90% CI **[0.018, 0.284]** (re-derived by hand in §4.1) — same virus, same outbreak,
  near-complete ascertainment, ETU-treated, but n = 20 and 75% imported/screen-detected.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.522**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

`p_true` must exceed the Uganda anchor (far worse access and later presentation in DRC) and fall below 0.522
(the DRC register is severity-selected, so the missing stratum is milder). **Two arguments this week, pulling
opposite ways, and they cancel:**
- *Down on r_c:* the wider-net reading is withdrawn (§3.1) — the case re-acceleration was transmission, and a
  rising true incidence against fixed detection capacity normally lowers the detected fraction.
- *Up on r_c (or at least neutral):* the de-lagged cohort CFR has been flat for three weeks (0.5200 / 0.5225 /
  0.5210) — if the detected fraction were falling, the severity mix of confirmed cases would be hardening and
  that CFR would be **rising**. It is not. And capacity per weekly case has stopped retracing (§3.5).

I therefore hold the `p_true`/`CFR_obs` ratio at last week's **0.7284**, giving
p_true = 0.522 x 0.7284 = **0.3802** [0.5 x 0.7284 = 0.36420; 0.022 x 0.7284 = 0.016025; sum = **0.380225** ✓].

Sensitivity, holding r_d = 0.810 and CFR_obs = 0.522:

| p_true | r_c = 0.810·p_true/0.522 | factor |
|---|---|---|
| 0.30 | 0.2430/0.522 = **0.466** | 2.15 |
| 0.35 | 0.2835/0.522 = **0.543** | 1.84 |
| **0.3802** | **0.590** | **1.69** |
| 0.45 | 0.3645/0.522 = **0.698** | 1.43 |
| 0.522 | **0.810** | 1.23 |

[0.243/0.522 = 0.465517 ✓; 0.2835/0.522 = 0.543103 ✓; 0.3645/0.522 = 0.698276 ✓;
0.810 x 0.3802 = 0.307962; /0.522 = 0.589966 -> **0.590** ✓]

Adopted median **r_c = 0.590** — a care/access multiplier of 0.3802/0.100 = **3.80x** over Uganda's observed
CFR (was 3.79x), and 0.3802/0.522 = **0.7284** of DRC's own confirmed-case CFR (unchanged). Both sit strictly
inside the bracket set by the two in-repo anchors.

> **DRC cases: r_c median 0.590 (held); 50% [0.508, 0.672]; 90% [0.400, 0.782].**
> Factor: median **1.69**, 90% [1.28, 2.50]. (Prior: 0.590, 50% [0.505, 0.675], 90% [0.395, 0.785]. Median
> held — every input to the identity is flat. Interval widths trimmed 50% 0.170 -> **0.164** and 90% 0.390 ->
> **0.382**, roughly symmetric, because the contemporaneous/de-lagged CFR bracket narrowed from 0.043 to
> **0.014** under flat incidence (§3.1) and the "wider net vs transmission" ambiguity that dominated last
> week's case interval has been resolved (§3.1). Offsetting, the alert/queue channel is 39 days dark, so the
> trim is modest.)

**Independent joint-accounting check (does the pair hang together mechanistically?).** Write true deaths =
confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among never-confirmed cases,
p_m x M_c), where M_c = C_rep(1/r_c − 1):

- **At the medians:** C_true = 7200/0.590 = **12203** [0.590 x 12203 = 7199.8 ✓]; M_c = 12203 − 7200 = **5003**.
  D_true = 3475/0.810 = **4290** [0.810 x 4290 = 3474.9 ✓], so missed deaths = 815. With r_A = 0.955 (§3.4),
  U = 3475(1/0.955 − 1) = 3475 x 0.0471204 = **164**, leaving 815 − 164 = 651 deaths among 5003 missed cases ->
  **p_m = 651/5003 = 0.130** [5003 x 0.130 = 650.4 ✓]. A ~13.0% fatality among a never-detected stratum (mostly
  mild survivors plus a minority of unswabbed community deaths) is coherent and sits just above Uganda's
  observed 0.100 in a treated cohort. Last week 0.126; the small rise is consistent with the net *not* having
  widened this week (§3.1).
- **At the pessimistic tail** (r_c 0.400, r_d 0.650): C_true = 7200/0.400 = **18000**, M_c = **10800**;
  D_true = 3475/0.650 = **5346** [0.650 x 5346 = 3474.9 ✓], missed deaths 1871; with r_A = 0.931,
  U = 3475 x 0.0741139 = **258**, leaving 1613/10800 -> p_m = **0.149** [10800 x 0.1494 = 1613.5 ✓].
  Still coherent.
- **At the optimistic tail** (r_c 0.782, r_d 0.932): C_true = 7200/0.782 = **9207** [0.782 x 9207 = 7199.9 ✓],
  M_c = **2007**; D_true = 3475/0.932 = **3729** [0.932 x 3729 = 3475.4 ✓], missed deaths 254; this requires
  r_A ≈ 0.990 (U = 3475 x 0.010101 = 35), leaving 219/2007 -> p_m = **0.109** — just above Uganda's
  treated-cohort 0.100, so the optimistic tail is now (barely) permitted by the in-repo benchmark, where last
  week it implied 0.077, marginally *below* it. Correctly still the tighter tail.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 4290/12203 = **0.35155**
  [12203 x 0.3515 = 4289.4; +0.6/12203 = 0.00005 -> 0.351550 ✓]; multiplied by the censoring ratio
  CFR_obs/crude = 0.522/0.482639 = **1.081554** [0.482639 x 1.08 = 0.521250; 0.522 − 0.521250 = 0.000750;
  /0.482639 = 0.001554 -> 1.081554 ✓] gives 0.35155 x 1.081554 = **0.38022** = the adopted p_true ✓. The
  corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 5003 missed cases against the last
  *published* queue of 13393 (08-04) = **37.4%** [13393 x 0.3736 = 5003.6 ✓]; against the extrapolated queue at
  the anchor (22835, §3.5) = **21.9%** [22835 x 0.219 = 5000.9 ✓]. At the 5th percentile (r_c 0.400) it would
  be 10800/22835 = **47.3%**; at the 95th (r_c 0.782), 2007/22835 = **8.8%**. Roughly a fifth of a pool under
  active investigation being genuine unconfirmed Ebola is plausible; nearly half is a stretch, which is why
  lo90 sits at 0.400 and not lower. The largest group of missed cases — mild infections that never generate an
  alert — never enters the pool at all, which is what makes the median feasible.

**Why cases are worse ascertained than deaths in DRC.** The missing cases are overwhelmingly mild-to-moderate
infections that never seek care, never generate an alert, and survive — invisible by construction. A death
produces a body, a burial and, in this response, frequently a post-mortem swab; the 07-22 sweep recovering 196
deaths retrospectively (batch CFR 0.678, 1.37x the running rate; depth 18.97% vs 11.40%) is direct in-repo
proof that missed deaths are actively hunted and recovered while missed mild cases are not. The gap is stable:
r_d − r_c = **0.220** (unchanged), and the implied ratio r_d/r_c = CFR_obs/p_true = 0.522/0.3802 = **1.3729**
[check: 0.810/0.590 = 1.372881 ✓].

### 3.9 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 7200 / 0.590 = **~12203** (90%: 7200/0.782 = **9207** to 7200/0.400 = **18000**)
- Deaths: 3475 / 0.810 = **~4290** (90%: 3475/0.932 = **3729** to 3475/0.650 = **5346**)
- Implied crude (still right-censored) true CFR = 4290/12203 = **0.3516**; de-censored x 1.081554 = **0.3802** =
  `p_true` ✓ (§3.8).

---

## 4. Uganda — signals, arithmetic, and combination

### 4.1 The high-ascertainment cohort, and its CFR (also DRC's lower anchor)

At the 2026-07-28 anchor: 20 confirmed cases, 2 deaths, 18 recoveries -> 2 + 18 = 20, i.e. **100% of case
outcomes resolved**; `current_admissions` = 0; `active_contacts_under_follow_up` = 0.

> Uganda cohort CFR = 2 / 20 = **0.100**

Exact binomial 90% interval, re-computed by hand this run (not copied from the prior):
- **Lower:** solve P(X ≥ 2 | n = 20, p) = 0.05. At p = 0.018, using
  ln(1−x) = −x − x²/2 − x³/3 with x = 0.018: ln(0.982) = −(0.018 + 0.000162 + 0.00000194) = **−0.01816394**;
  x20 = −0.36327888; (0.982)^20 = e^(−0.36) x e^(−0.00327888) = 0.6976763 x 0.9967265 = **0.6953924**;
  (0.982)^19 = 0.6953924/0.982 = **0.7081389**; P(0)+P(1) = 0.6953924 + 20(0.018)(0.7081389) =
  0.6953924 + 0.2549300 = **0.9503224** -> P(X ≥ 2) = **0.0496776** < 0.05. **p_lo ≈ 0.018.**
- **Upper:** solve P(X ≤ 2 | n = 20, p) = 0.05. At p = 0.284: ln(0.716) = ln(0.7) + ln(1.0228571) =
  −0.3566749 + 0.0225999 = **−0.3340750**; x20 = −6.68150; q^20 = e^(−7) x e^(0.3185) =
  0.00091188 x 1.375094 = **0.00125392**; q^19 = **0.00175128**; q^18 = **0.00244592**.
  P(0) = 0.00125392; P(1) = 20(0.284)(0.00175128) = 5.68 x 0.00175128 = **0.00994727**;
  P(2) = 190(0.080656)(0.00244592) = 15.32464 x 0.00244592 = **0.03747778**; sum = **0.04867897**, just under
  0.05, so the exact limit is a shade below 0.284. **p_hi ≈ 0.284.**

> **Benchmark label: CFR 0.100, exact 90% CI [0.018, 0.284] — derived inside this repo from
> `data/processed/uganda/numerical_data_uganda_numerical_values.csv`; n = 20, 75% imported/screen-detected,
> ETU-treated. Highly uncertain; used only as a *floor* for DRC's `p_true`, never as an estimate of it. No
> external BDBV CFR band exists in this repository (§1.3).**

Supporting statistical argument used in §3.8, all re-computed: P(X ≤ 2 | n = 20, p = 0.5) = (1 + 20 + 190)/2^20
= 211/1048576 = **0.000201**; at p = 0.3 (q^20 = 0.00079792, q^19 = 0.00113989, q^18 = 0.00162841):
0.00079792 + 0.00683934 + 0.02784581 = **0.03548**; at p = 0.2 (0.8^20 = 0.0115292, 0.8^19 = 0.0144115,
0.8^18 = 0.0180144): 0.0115292 + 0.0576460 + 0.1369094 = **0.20608**. So p ≈ 0.2 is consistent with Uganda's
data and p ≥ ~0.3 is not, while DRC's `p_true` must far exceed 0.10 because care and access differ enormously.
That is why `p_true` = 0.3802 is placed between the anchors rather than at either one.

### 4.2 Uganda case-ascertainment signals

| signal | value (arithmetic) | direction | change this week |
|---|---|---|---|
| testing intensity | `total_persons_tested` **3525** / 20 cases = **176.25 persons tested per confirmed case** [20 x 176.25 = 3525 ✓] | supports high r | **unchanged** for a fourth week |
| negative-test bound on the 07-21->07-28 tested pool | 3525 − 2482 = **1043** newly tested with 0 new cases; if a fraction q were true-but-missed Ebola, P(0 detected) = (1−q)^1043 ≥ 0.05 requires 1043·ln(1−q) ≥ ln 0.05 = −2.9957323 -> ln(1−q) ≥ −0.00287223 -> 1−q ≥ e^−0.00287223 = 0.99713189 -> **q ≤ 0.0028681**, i.e. ≤ 1043 x 0.0028681 = **2.99 ≈ 3.0 missed confirmable cases** among the newly tested at 95% | caps the missed count near ~3 | unchanged, and **not extendable** (no new tests) |
| contact follow-up completion | 821/831 = **98.797%** [831 x 0.98797 = 821.00 ✓]; 831 − 821 − 0 active = **10 contacts (1.203%)** never completed 21 days and, with 0 active, permanently unresolved | tiny gap down | unchanged |
| active contacts remaining | **0** — no open chains at the anchor | supports high r | unchanged |
| alert verification | 594/604 = **98.344%** [604 x 0.983444 = 594.00 ✓]; 10 alerts (1.656%) never verified | tiny gap down | unchanged |
| outcome completeness | 18 + 2 = 20 = **100%** resolved; 0 admissions | supports high r | unchanged |
| case-free interval | last new case 2026-06-21 -> anchor 2026-07-28 = **37 consecutive observed zero days**; no new days observed for a **seventh** week | supports high r, but no *new* support | unchanged |
| imported share | 15/20 = **75%** imported, 5/20 = 25% local; local-per-import = 5/15 = **0.333** | pushes r down: screening is fever/severity-biased, so *mild* importations from a ~59%-ascertained DRC epidemic are the likeliest misses | unchanged |
| upstream importation pressure | DRC confirmed incidence was **78.29/day** in the week ending 08-01 (3748 − 3200 = 548; the last week before Uganda's as-of date froze) and is **85.14/day** in 09-05…09-12 -> 85.14/78.29 = **1.0875**, i.e. **+8.8%** (was +2.7% last week) | mild up — **but weak** | worse |
| as-of date frozen **49 days** | `dashboard_as_of_text` still 07-28; "Updated 49 days ago" and 07-28 + 49 = 09-15 = forecast_date, so the scrape ran today; `case_series_rows` still 66; testing counter static at 3525 | no new confirmation of any kind -> widen | worse |

**Honest framing of the upstream-pressure signal.** The Uganda anchor is 2026-07-28, so DRC's incidence *after*
that date cannot change the ascertainment of the 20 cases / 2 deaths already counted by 07-28. Rising DRC
incidence raises the chance that an unascertained importation occurred *after* 07-28, but that would be a
**count** change, not an ascertainment change relative to this anchor. I use the +8.8% reading only as a weak
environmental tiebreaker for the tails, **not** as a median-mover.

**Combination.** Near-complete contact follow-up, 176.25 tests per case, full outcome resolution and 37
case-free days still put Uganda far above DRC. The residual permanent gap is (i) the 1.203% follow-up / 1.656%
alert shortfall, (ii) mild community infections outside listed chains, and (iii) unascertained mild
importations. Order of magnitude: **~3 missed cases on top of 20** (20/23 = 0.870, 20/24 = 0.833), and the
negative-test bound independently caps the tested-pool misses at ~3.0.

**A third consecutive week with zero new Uganda evidence, so I hold the median and widen the low tail
slightly.** The 07-28 evidence stands; it has simply not been refreshed, and it is now 49 days old. That is a
confidence effect, not a level effect:

> **Uganda cases: r_c median 0.870 (held for a fourth run); 50% [0.780, 0.920]; 90% [0.612, 0.965].**
> Factor: median **1.15**, 90% [1.04, 1.63]. (Prior: 0.870, 50% [0.783, 0.920], 90% [0.620, 0.965]. Median
> unchanged; the low tail widened 0.620 -> 0.612 and lo50 0.783 -> 0.780 for a seventh dark week, reinforced by
> the +8.8% upstream pressure. High tail unchanged — staleness cannot make ascertainment *better*. No
> reporting_rate = 1.000 reported.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder,
self-resolving one, so death ascertainment must sit **above** case ascertainment. Positives: 604 alerts worked
at 98.344% verification; both known deaths captured; 100% outcome resolution; 0 pending admissions, hence no
pending-death pipeline at all; and the 1043 additional persons tested returned no new death. Negatives: with
only 2 deaths the estimate is coarse and integer-grained — one unascertained community death among an
unascertained importation would take r_d to 2/3 = **0.667** — and the as-of date now leaves 49 days without a
new observation of any kind.

Probability-weighted: the modal outcome is that no death was missed (r_d = 1); assigning **24%** to "one death
missed" (r_d = 0.666667) — held, since no evidence arrived either way — gives
0.76(1.000000) + 0.24(0.666667) = 0.760000 + 0.160000 = **0.920000**. Declining to report perfect
ascertainment:

> **Uganda deaths: r_d median 0.920 (held); 50% [0.845, 0.960]; 90% [0.710, 0.982].**
> Factor: median **1.09**, 90% [1.02, 1.41]. (Prior: 0.920, 50% [0.848, 0.960], 90% [0.718, 0.982]; both low
> bounds widened marginally on the same staleness argument.)

### 4.4 Anchor staleness / frozen dashboard

The as-of date has been stuck at 07-28 for **49 days** and the case series has gained no rows for seven weeks.
Two readings, and I carry both: (a) the 07-28 snapshot is *final* for a closed cohort with all outcomes
resolved and no active contacts, in which case staleness costs nothing about ascertainment of those 20 cases;
(b) the dashboard has been abandoned and the situation is simply unobserved. Reading (a) is better supported
(0 active contacts, 0 admissions, 37 case-free observed days), which is why the medians hold; reading (b)
cannot be excluded, which is why the low tails widen. Note also that any case occurring *after* 07-28 would be
a **count** change, not an ascertainment change relative to this anchor.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.870 = **~23.0** (90%: 20/0.965 = **20.7** to 20/0.612 = **32.7**)
- Deaths: 2 / 0.920 = **~2.17** (90%: 2/0.982 = **2.04** to 2/0.710 = **2.82**)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC far worse than Uganda on both metrics.** DRC: 27.81% of confirmed cases with no recorded outcome, no
   reconciliation sweep in **52** days, the suspected-death indicator dark **63** days, alert-inflow and queue
   channels dark **39** days, isolation capacity of **1.40** suspects-in-isolation per weekly confirmed case,
   and no in-repo measurement of burials, community deaths, insecurity, care-seeking barriers or lab turnaround
   at all. Uganda: **176.25** persons tested per confirmed case, 98.797% contact follow-up completion, 0 active
   contacts, 100% outcome resolution, 37 case-free days, and a negative-test bound capping missed cases at ~3.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors who generate no
   alert; missing deaths generate a body and often a post-mortem swab. In-repo proof: the 07-22 sweep was
   **1.66x** deeper in deaths than in cases proportionally (18.97% vs 11.40% of pre-event totals) and had an
   internal CFR of 0.678 vs the running 0.4945 — the system retrospectively recovers missed deaths, not missed
   mild cases.
3. **The metric gap is stable in DRC** (r_d − r_c = **0.220**, unchanged), because `CFR_obs` and `p_true` moved
   by the same +0.4%, leaving r_d/r_c = CFR_obs/p_true at **1.3729** (was 1.3727).
4. **Both countries held this week.** DRC's hold is the substantive finding: the prior run's provisional
   +0.020 on r_d survived its stated test (the deaths column did not relapse — 23 consecutive clean days), but
   the resulting credit is offset by a 63-day-dark suspected-death channel, a widened calibration stretch, and
   a genuine regression in the auxiliary indicators. Uganda's hold is the correct response to a third
   consecutive week with no new information.
5. **The most important *directional* update is negative for cases and was absorbed without a median move.**
   Last week's "wider net" reading of the case re-acceleration is withdrawn: deaths caught up at the expected
   6-day lag (+12.3%), so the rise was transmission. That removes an upward argument for r_c — but the
   three-week-flat de-lagged CFR removes the corresponding downward argument too (a shrinking detected fraction
   would have raised it). The two cancel, which is why r_c holds at 0.590 rather than drifting.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured), not backfill. The companion `*_future-underreporting`
  runs estimate the recoverable share; nothing from them enters these medians except as a qualitative bound on
  how much of the observed gap is permanent.
- **The 09-12 recovered value "7" is a parse defect, not a data point.** It was quarantined by the combiner and
  is treated here only as evidence about pipeline quality (§1.1, §3.6), never as a count.
- Signal B measures the **total current** gap, most of which is recoverable; it stays demoted to a
  direction-and-ordering signal, because its linear extrapolation (61.7% of the death stock held at 52 days) is
  not credible against 23 consecutive smooth, complete rows (§3.2).
- The isolation stock has a backfill reading (lab bottleneck) and an ascertainment reading (wider net). This
  week stock and confirmations rose together, which is the throughput reading; the per-case ratio is flat, so
  only a token credit is taken (§3.5).
- Nothing here is a forecast of counts, of the epidemic regime (the +12.3% death acceleration and +3.5% case
  rise in §3.1 are discussed **only** as evidence about *ascertainment*, not as a trajectory claim), or of
  cross-border spillover.

---

## 7. What changed versus the 2026-09-08 prior, and why

| quantity | prior (anchor 09-05 / 07-28) | this run (anchor 09-12 / 07-28) | dominant reason |
|---|---|---|---|
| DRC anchor | 09-05, 6604 / 3175 / 1548 / 851, all four indicators, mirror + sitrep N°114 | **09-12, 7200 / 3475** (sitrep **N°121**), 3 days before forecast_date; recovered/isolation only to **09-10** (1671 / 837, mirror-corroborated) | Series extended 7 days; the last two days are sitrep-only and carry cases + deaths only |
| Data-quality regime | 16/16 consecutive days complete on all four indicators; 0 reconstructions | **23 consecutive days with cases+deaths complete; 5/7 new days complete on all four; sitrep N°121 emitted a corrupt recovered value ("7"), quarantined** | Strong where it matters (reported metrics), a genuine regression on the auxiliaries |
| Prior's flagged relapse risk (its uncertainty #8) | "If the deaths column starts dropping again next week, part of that move should be given back" | **Resolved favourably — it did not drop** | This is what licenses holding r_d at 0.810 rather than giving back part of last week's +0.020 |
| DRC `CFR_obs` | 0.520 | **0.522** (+0.4%) | De-lagged cohort CFR flat for a **third** week (0.5200 -> 0.5225 -> **0.5210**); the contemporaneous estimator came back **up** (0.4711 -> **0.5111**) to meet it as incidence flattened, so the two families now bracket a width of only **0.014** |
| DRC deaths r_d | 0.810 (1.23) | **0.810 (1.23), held** | +0.004 pipeline durability, +0.006 outcome/death recording (10th fall in no-outcome share; pooled resolved 0.6722 -> 0.6704), +0.002 capacity stabilised, against −0.003 auxiliary regression, −0.006 for a 63-day-dark suspected-death channel with a stretch widened to 1.797x, −0.004 sweep clock (52 d). Net −0.001 on a base of 0.810775 |
| DRC cases r_c | 0.590 (1.69) | **0.590 (1.69), held** | Identity r_c = r_d·p_true/CFR_obs with r_d held and CFR_obs and p_true both +0.4% (0.3788 -> **0.3802**), so they cancel. The **withdrawal of the wider-net reading** (§3.1) and the **three-week-flat de-lagged CFR** (§3.4) are equal-and-opposite arguments |
| DRC r_A | 0.950 (method newly introduced, held back) | **0.955** | The stationary no-outcome-share test **replicated exactly** (bracket 0–7.3%, centre 4.4% vs 4.5%); a +0.005 step toward its own 0.971 centre, with the residual disagreement against the retired estimator carried as width |
| DRC intervals | cases 90% [0.395, 0.785]; deaths [0.645, 0.935] | **cases [0.400, 0.782]; deaths [0.650, 0.932]** | Trimmed modestly (cases 0.390 -> **0.382**, deaths 0.290 -> **0.282**): the CFR bracket narrowed from 0.043 to 0.014 and the wider-net-vs-transmission ambiguity resolved, offset by two channels going darker |
| Uganda cases r_c | 0.870 (1.15) | **0.870 (1.15), held** | **Zero new Uganda information for a third week**: all 16 snapshot fields byte-identical, tested static at 3525, case series still 66 rows, as-of frozen **49** days. Low tail widened 0.620 -> **0.612** |
| Uganda deaths r_d | 0.920 (1.09) | **0.920 (1.09), held** | Same; "one missed death" weight held at 24%; low tail 0.718 -> **0.710** |
| Source reconciliation | 08-25 deaths 2755 -> 2744 (sitrep N°103 preferred over mirror) | **No new conflict; channels are staggered, not conflicting** (mirror to 09-10, sitrep for 09-11/09-12, overlapping monotonically) | Authority rule (national sitrep > aggregator) applies at the anchor; mirror corroborates through 09-10 |

Method discipline: the core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check + queue
feasibility) is **unchanged** from the last six runs, so the eight runs are directly comparable. No method
changes this run. One substantive interpretive reversal, stated rather than silently applied: the prior run's
**wider-net reading of the case re-acceleration is withdrawn** (§3.1), because the deaths it predicted would
*not* appear did appear, at the expected lag.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty.** Not measurable in-repo; interpolated between two
   in-repo anchors (Uganda 0.100 [0.018, 0.284] and DRC's own confirmed-case CFR 0.522). Everything in the DRC
   case row scales with it: p_true = 0.30 -> factor 2.15; p_true = 0.45 -> factor 1.43. The implied 90% band on
   p_true from my paired tails is 0.522 x (0.400/0.650) = **0.321** to 0.522 x (0.782/0.932) = **0.438**; its
   lower edge sits above the Uganda benchmark's upper CI bound (0.284), so the two in-repo anchors are
   contiguous but not overlapping — the same mild tension flagged in prior runs.
2. **Is DRC's rising incidence eroding the detected fraction?** This is now the widest driver of the case
   interval, and it replaces last week's wider-net question. Cases are up 13% over two weeks while isolation
   capacity is up ~5%; that would normally lower r_c. The only direct counter-evidence is the flat de-lagged
   CFR (a falling detected fraction should harden the severity mix and *raise* it). If the CFR starts rising
   next week, r_c should fall; if it stays flat, the hold is vindicated.
3. **r_A rests on an unobserved quantity.** The stationary test needs the mean confirmation->outcome-recording
   lag, which the repo does not report; at 18 days it implies 7.3% unaccounted, at 24 days ~0.5%, at 25 days
   none. That single unknown spans r_A ≈ 0.93–0.99.
4. **`CFR_obs` carries roughly ±7%** (0.490 / 0.522 / 0.560). Sensitivity, holding r_d = 0.810 and
   p_true = 0.3802: CFR_obs = 0.490 -> r_c = 0.810 x 0.3802/0.490 = 0.307962/0.490 = **0.629** (factor 1.59);
   CFR_obs = 0.560 -> 0.307962/0.560 = **0.550** (factor 1.82).
5. **Three surveillance channels are dark and getting darker.** Alert inflow and the investigation queue stop
   at 08-04 (**39** days, was 32); suspected deaths stop at 07-11 (**63** days, was 56); and now recovered and
   isolation stop at 09-10 (2 days behind the anchor). The queue figure used in the §3.8 feasibility check
   (22835) is an extrapolation at +242.1/day, not an observation.
6. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r ≈ 0.941;
   flow reading -> 0.690–0.807. It is the widest single input to the deaths interval, has not been published
   for 63 days, and the death regime has drifted **1.797x** away from its July calibration.
7. **The recovery-recording slowdown is unexplained.** Recoveries booked fell to 24.6/day from 27.6/day while
   deaths rose to 42.9/day, pushing the flow resolved-outcome CFR back up 0.5919 -> 0.6326. If that is a
   recording lag it is benign; if recoveries are genuinely being lost from the register it would argue for a
   lower r_A than the no-outcome-share test suggests. Two days of missing `recovered` at the anchor make this
   un-narrowable this week.
8. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, insecure/M23
   zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or vaccination.**
   Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not by shifting
   medians. This remains the largest structural data gap for the deaths rows, and the reason the DRC deaths low
   tail (0.160) is longer than its high tail (0.122).
9. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths into
   the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94.
10. **Uganda is coarse, stale and possibly moot.** n = 20 with 2 deaths makes the death row integer-grained;
    the as-of date has not advanced in 49 days and the case series has gained no rows in seven weeks; and 37+
    consecutive zero-case days with all contacts closed mean Uganda may already have met an end-of-outbreak
    criterion (2 x the in-repo 21-day follow-up period from 2026-06-21 lands on 2026-08-02), in which case the
    whole Uganda block is retrospective rather than wrong. Nothing in the repo confirms a declaration.
11. **Published values are not immutable.** Last run saw one core value revised (08-25 deaths, −11). None was
    revised this week, but every de-lagged cohort here is computed on current values and a future revision
    would move them.
12. **The run context's day-of-week conflicts with the repo's own calendar string** (§1.4). Immaterial — no
    quantity depends on it — but recorded so the reader can see which source was preferred (the repo's).

---

## 9. Self-check performed

- Every row: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. **Pass**
  (min reporting_rate 0.400, max 0.982; min factor 1.02; max underreporting_rate 0.600).
- Coherence per (country, metric) at the median and all four bounds — `underreporting_rate = 1 −
  reporting_rate` exactly, and `underreporting_factor = 1/reporting_rate` to 2 dp, with tails inverted (the
  upper tail of `reporting_rate` is the lower tail of the other two):
  - **DRC cases:** 1/0.782 = 1.278772 -> **1.28**; 1/0.672 = 1.488095 -> **1.49**; 1/0.590 = 1.694915 ->
    **1.69**; 1/0.508 = 1.968504 -> **1.97**; 1/0.400 = 2.500000 -> **2.50**. Rates: 1−0.782 = 0.218;
    1−0.672 = 0.328; 1−0.590 = 0.410; 1−0.508 = 0.492; 1−0.400 = 0.600 ✓
  - **DRC deaths:** 1/0.932 = 1.072961 -> **1.07**; 1/0.870 = 1.149425 -> **1.15**; 1/0.810 = 1.234568 ->
    **1.23**; 1/0.742 = 1.347709 -> **1.35**; 1/0.650 = 1.538462 -> **1.54**. Rates: 0.068 / 0.130 / 0.190 /
    0.258 / 0.350 ✓
  - **Uganda cases:** 1/0.965 = 1.036269 -> **1.04**; 1/0.920 = 1.086957 -> **1.09**; 1/0.870 = 1.149425 ->
    **1.15**; 1/0.780 = 1.282051 -> **1.28**; 1/0.612 = 1.633987 -> **1.63**. Rates: 0.035 / 0.080 / 0.130 /
    0.220 / 0.388 ✓
  - **Uganda deaths:** 1/0.982 = 1.018330 -> **1.02**; 1/0.960 = 1.041667 -> **1.04**; 1/0.920 = 1.086957 ->
    **1.09**; 1/0.845 = 1.183432 -> **1.18**; 1/0.710 = 1.408451 -> **1.41**. Rates: 0.018 / 0.040 / 0.080 /
    0.155 / 0.290 ✓
  **Pass.**
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 12 rows, in every quantity's own orientation.
  **Pass.**
- 6 rows per country (3 quantities x 2 metrics), 12 data rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; **no** `horizon` or
  `days_from_anchor` column; rates to 3 dp, factors to 2 dp. **Pass.**
- No `reporting_rate` = 1.000 anywhere (max 0.982, an interval bound, not a median); per-country differences
  justified in §5.1 and per-metric differences in §5.2–§5.3. **Pass.**
- Country-specific anchors carried per row (DRC 2026-09-12, Uganda 2026-07-28); countries and metrics never
  merged. **Pass.**
- No existing `forecasts/underreporting/2026-09-15.csv` was overwritten (the directory previously held
  2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01 and 09-08 only), so no `_v2` suffix was required; likewise no
  existing `reasoning/2026-09-15_underreporting.md`. **Pass.**
- Source authority applied: at the DRC anchor the national-MoH sitrep (INSP N°121) is used for cases and
  deaths, with the aggregating mirror corroborating through 09-10; the one corrupt sitrep field (recovered "7")
  was quarantined and is not used as a count. No WHO/MoH-vs-aggregator conflict exists in the repo. **Pass.**
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, or the in-repo prior reasoning file. No external or remembered
  number is used; the only benchmark applied is derived in-repo and labelled in §4.1. **Pass.**
