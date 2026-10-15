# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-08-11 (Tuesday; from run context — no clock available)
**Type:** present-state nowcast of the **permanent** undercount — confirmed cases and confirmed deaths that are
never captured in the reported series. Keyed to `anchor_date`. Explicitly **not** a +1..+4-week forecast of
counts, regime or spillover, and **not** late-reporting backfill (material that will eventually appear).
Where a signal mixes the two, I say so and carry only the never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-08-11.csv` (12 data rows = 2 countries x 2 metrics x 3 quantities)
**Prior companion:** `reasoning/2026-08-04_underreporting.md` — used as a **prior, not copied**; every number
below is re-derived from the data files. §7 states what moved and why.

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected in isolation, suspected under investigation; 2026-05-14 -> **2026-08-08** (78 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator `latest_date` **2026-08-08** for cases (4209), deaths (1916), recovered (828), isolation (595), all `downloaded_this_run: true`; suspected cases `latest_date` 2026-08-04 (270) and under-investigation 2026-08-04 (13393), both `downloaded_this_run: false`; `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**, `downloaded_this_run: false`. `insp_fallback` = sitrep **N°85 of 07-08-2026** with `values: {}` (nothing extracted). `insp_gap_fallbacks` include N°84 (08-06) and N°83 (08-05) — see §1.1 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28** only (no new row this week): both 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 2482 persons tested, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows, unchanged from last week); last new case 2026-06-21 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "**Updated 10 days ago**" (was "7 days ago" last week), `case_series_end` 2026-07-28, `case_series_rows` **66** (unchanged), latest cases 20, latest tested 2482 |
| `data/processed/outdated_INSP_reports.csv` | Still exactly **3** superseded sitrep PDFs, newest `moved_at` 2026-07-28 -> **no republication event in the last 14 days**; used qualitatively only |
| `reasoning/2026-08-04_underreporting.md` | Prior (DRC r_c 0.620 / r_d 0.770; Uganda 0.870 / 0.920), its `CFR_obs` = 0.500 de-lagging method (re-derived and extended here in §3.4), and its 07-22 dump sizing (289 cases / 196–198 deaths), which I re-use as a *dated measurement*, re-checking the arithmetic |
| `reasoning/2026-08-04_future-underreporting.md` | Companion **backfill** run; read only to keep the permanent/recoverable split explicit (its `still_unreported_+4` = DRC cases **0.048**, deaths **0.080**; Uganda 0.020 / 0.026 — a *bridge*, not an ascertainment estimate) |

### 1.1 Data-quality events new this week (they matter, and they are all publication-side)

1. **2026-08-06 row is corrupt and I exclude it.** The combined CSV carries `DRC,2026-08-06,5,53,3,4,,2,` and the
   metadata's gap-fallback for sitrep **N°84** lists exactly those values (cases "5", deaths "53", recovered "3",
   suspected "4", isolation "2"). As *cumulatives* these are impossible: cases would fall 3973 -> 5 (−99.9%) and
   then rise to 4209 two days later. They are also not credible as daily increments (the 08-04 -> 08-08 mean is
   59.0 cases/day). This is a table misparse; it is dropped from every calculation below.
2. **Sitrep N°85 (08-07) yielded nothing:** `insp_fallback.values` = `{}`, `downloaded_report: false`.
3. **2026-08-05 carries only the investigation stock** (14673); no cumulative case/death/recovered value.
4. Consequently there is **no in-repo cumulative case/death publication for 08-05, 08-06 or 08-07**, and the
   08-08 figure spans **4 days** (08-05…08-08).
5. **One stock indicator was revised downward.** Last week's run read sitrep N°80 directly and recorded
   `under_investigation` = **14466** on 2026-08-02; the mirror now gives **14050** for that same date (−416,
   −2.9%). Cases, deaths and recovered are **identical between the two chains on both matching dates**
   (08-01: 3748 / 1657 / 708; 08-02: 3802 / 1707 / 727), so there is no conflict on the metrics being estimated.
   Per the authority rule the *direct* sitrep read (14466) is the more authoritative for 08-02; because the two
   differ by <3% and I use the queue only as a **ratio**, no conclusion below turns on which is used, and I say
   so wherever the queue appears.
6. `national_cumulative_suspected_deaths` has now been unpublished for **28 days** (last value 91 on 07-11) and
   is in `missing_columns` for N°83, N°84, N°85 and every earlier fallback.

Net effect of 1–4: the anchor is **less well corroborated** than last week's (which had a direct sitrep read).
This is a *publication* problem, so it widens intervals rather than shifting medians — except insofar as a
stressed reporting system also loses material permanently, which is argued explicitly in §3.6.

**Source-agreement / authority check.** DRC has one authoritative provenance chain (INSP, the national MoH
institute) reaching the repo two ways: the per-indicator mirror CSVs and direct sitrep scrapes into the metadata.
They agree exactly on cases/deaths/recovered wherever both exist; the single disagreement (08-02 investigation
stock, §1.1.5) is reconciled above. **This week's 08-08 anchor comes from the mirror only** — no direct sitrep
corroboration exists in the repo for that date. Uganda has a single national-MoH dashboard source; its snapshot
CSV, case series and metadata agree (20 cases, 2482 tested, as-of 2026-07-28). No aggregator-vs-MoH conflict
exists anywhere in the repo.

**Benchmark availability — stated plainly.** There is **no external expected-BDBV-CFR band anywhere in this
repository**. `Grep` over `data/` for `burial|community_death|abscond|M23|refus|turnaround|distrust|vaccin`
(case-insensitive) returns **no matches in any file**. The only CFR benchmark applied below is derived **inside
the repo** — Uganda's fully-resolved cohort CFR of 2/20 (§4.1) — and it is labelled and treated as highly
uncertain (n = 20). No remembered or outside number is used anywhere in this file.

---

## 2. Frame

### 2.1 Countries in / out

**Included — DRC.** Large, active transmission: 8 confirmed cases on 2026-05-14 -> **4209** on 2026-08-08;
+407 confirmed cases and +209 confirmed deaths in the 6 days since the prior run's anchor.

**Included — Uganda, with a strengthened caveat.** `local_cases` = 5 alongside `imported_cases` = 15, i.e.
documented in-country onward transmission, so this is **not** a single-imported / recovered / medevac-only
situation and is not excludable on that ground. But Uganda's own transmission is, on the data, **over or
dormant**: `new_confirmed_cases` = 0 on every one of the **37** consecutive observed days 2026-06-22 -> 2026-07-28,
`active_contacts_under_follow_up` = 0, `current_admissions` = 0, all outcomes resolved (18 + 2 = 20). And this
week the repo received **no new Uganda data at all** (same 2 snapshot rows, same 66 case rows, `case_series_end`
still 07-28). The Uganda rows are therefore a **retrospective ascertainment statement about the cumulative 20
cases / 2 deaths**, not a statement about an ongoing epidemic. In-repo context only: the dashboard field name
`contacts_completed_21_day_follow_up` establishes a 21-day follow-up period; two such periods from the last case
(2026-06-21 + 42 d) would fall on 2026-08-02, i.e. before `forecast_date` — but nothing in the repo confirms a
declaration, so this is noted, not used.

**Excluded.** None on the medevac/imported rule: no third country appears anywhere in `data/processed/`, so
there is no imported-only or medevac-only jurisdiction in the repo to drop. (Uganda's 15 imported cases sit
*inside* an included country alongside 5 locally acquired ones; they are not a separate excludable jurisdiction.)

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-08-08** — newest reliable counts in the repo: **4209 confirmed cases, 1916
  confirmed deaths**, 828 recovered, 595 suspected in isolation (mirror `latest_date` 2026-08-08 for all four,
  `downloaded_this_run: true`, monotone from 08-04). Three days before `forecast_date`. Calendar check:
  2026-01-01 is a Thursday, 08-08 = day-of-year 31+28+31+30+31+30+31+8 = 220, (220−1) mod 7 = 2 -> Thursday+2 =
  **Saturday**; independent check 2026-07-28 = day 209, (209−1) mod 7 = 5 -> **Tuesday**, matching
  `dashboard_as_of_text` "Tuesday, 28 July 2026"; and 2026-08-11 = day 223, (223−1) mod 7 = 5 -> **Tuesday** ✓.
  The suspected-case and under-investigation columns are only current to **08-04/08-05**, and the
  suspected-death column to 07-11; those staleness gaps are handled where each is used.
- **Uganda: `anchor_date` = 2026-07-28** — `dashboard_as_of_date` and `case_series_end`: **20 confirmed cases,
  2 deaths**, 18 recoveries. **Fourteen** days before `forecast_date`.

**Uganda anchor caveat (worse than last week).** All 16 dashboard fields remain byte-identical between the
07-21 and 07-28 rows — including `total_persons_tested` (2482) and `travellers_screened` (5465), quantities that
must strictly increase if any testing or screening occurred — and `dashboard_updated_relative` has moved from
"Updated 7 days ago" to "**Updated 10 days ago**" while `dashboard_as_of_date` stayed at 07-28. So the page's own
update stamp has not advanced in ~10 days and no new snapshot was captured this week. Uganda's ascertainment
machinery is therefore **unverified for 14 days**. This widens Uganda's intervals (§4.4); a frozen dashboard is a
publication problem, not by itself an ascertainment loss, so it does not shift the medians.

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities at the anchor (2026-08-08)

- Confirmed cases C = **4209**; confirmed deaths D = **1916**; recovered R = **828**.
- Crude cumulative CFR = 1916 / 4209 = **0.4552**.
  [check: 4209 x 0.4 = 1683.6; x0.05 = 210.45; x0.005 = 21.045; x0.0002 = 0.8418; sum = 1915.94 ≈ 1916 ✓]
- Resolved outcomes = 1916 + 828 = **2744**; confirmed cases with no recorded outcome = 4209 − 2744 = **1465**
  = 1465/4209 = **34.81%** (4209 x 0.348 = 1464.7 ✓).
- No-outcome share over time: 1224/3200 = **38.25%** (07-25) -> 1368/3802 = **35.98%** (08-02) ->
  1396/3973 = **35.14%** (08-04) -> **34.81%** (08-08). Falling steadily = outcome recording is improving.

Increments since the prior anchor (08-02 -> 08-08, 6 days): cases **+407** (67.83/day), deaths **+209**
(34.83/day), recovered **+101** (16.83/day). Death-to-case increment ratio = 209/407 = **0.5135**
[407 x 0.5 = 203.5; 5.5/407 = 0.0135 ✓].

Daily increments in the new window (differences of the cumulative columns; 08-05/08-06/08-07 have no usable
cumulative row, so the 08-08 row spans 4 days):

| date | Δ cases | Δ deaths | Δ recovered |
|---|---|---|---|
| 08-03 | +72 | +44 | +22 |
| 08-04 | +99 | +50 | +27 |
| 08-08 (4 d) | +236 (59.0/d) | +115 (28.75/d) | +52 (13.0/d) |

### 3.1 Signal A — reported cases are now *declining* while reported deaths are flat (direction: reported < true for cases; the key new signal)

Clean 7-day increments (07-22 dump excluded by choosing windows that start on/after 07-25):

| 7-day window | new confirmed cases | /day | new confirmed deaths | /day | incremental CFR |
|---|---|---|---|---|---|
| 07-18 -> 07-25 (dump-adjusted, from prior §3.1) | 567 | 81.0 | 279 | 39.9 | 0.492 |
| 07-25 -> 08-01 | 3748 − 3200 = **548** | 78.3 | 1657 − 1405 = **252** | 36.0 | 252/548 = **0.4599** |
| 08-01 -> 08-08 | 4209 − 3748 = **461** | 65.9 | 1916 − 1657 = **259** | 37.0 | 259/461 = **0.5618** |

[548/7 = 78.2857 ✓; 461/7 = 65.857 ✓; 65.857/78.286 = **0.8412**, i.e. **−15.9%** week-on-week in cases.
252/7 = 36.0 ✓; 259/7 = 37.0 ✓; 37.0/36.0 = **1.0278**, i.e. **+2.8%** in deaths.
252 x 0.46 = 115.9... check instead 548 x 0.46 = 252.08 ✓; 461 x 0.5618 = 258.99 ✓.]

**Cases down 16%, deaths up 3%, apparent CFR up from 0.460 to 0.562 in one week.** That combination is the
classic signature of **eroding case ascertainment** — the mild/moderate end of the spectrum dropping out of the
register while bodies keep being counted — and it is the single reason I move DRC's case median *down* this week.

Three checks before I lean on it:
1. **Is it just the 4-day block?** Partly. The 08-05…08-08 block alone gives 115/236 = **0.487**, *below* the
   week figure, while 08-03 gives 44/72 = 0.611 and 08-04 gives 50/99 = 0.505. Smoothing over 14 days
   07-25 -> 08-08: cases 4209 − 3200 = **1009** (72.07/day), deaths 1916 − 1405 = **511** (36.5/day), ratio
   511/1009 = **0.5064** [1009 x 0.5 = 504.5; 6.5/1009 = 0.0064 ✓]. And 12 days 07-27 -> 08-08: 849 cases,
   429 deaths, ratio **0.5053** [849 x 0.505 = 428.7 ✓]. So the *level* of the confirmed-case CFR is still
   ≈0.50–0.51; the 0.562 is one noisy window. I therefore treat the CFR rise as a **modest** signal, not a step
   change, and adopt `CFR_obs` = 0.505 in §3.4 rather than 0.562.
2. **Is alert inflow falling too (real decline) or holding up (missed cases)?** Periodic
   `national_cumulative_suspected_cases`, 08-01…08-04: 227, 275, 301, 270 -> mean 1073/4 = **268.25/day**,
   against 299.25/day for 07-30…08-02 (374+321+227+275 = 1197, /4) and 303.86/day for 07-19…07-25
   (2127/7). So alert inflow is **−10.4%** on the prior week and **−11.7%** on two weeks ago — falling, but by
   *less* than confirmed cases (−15.9%). The gap between the two declines (16% vs 10%) is small but points the
   same way as the CFR: fewer of the alerts that do arrive are becoming confirmed cases.
3. **Is the confirmation pipeline the bottleneck?** No, and this is the main brake on how far I move.
   Pending investigations per confirmed case: 10517/2344 = **4.49** (07-18), 10765/2536 = **4.25** (07-21),
   12010/3200 = **3.75** (07-25), 13882/3360 = **4.13** (07-27), 13988/3748 = **3.73** (08-01),
   14050/3802 = **3.70** (08-02), 14300/3874 = **3.69** (08-03), 13393/3973 = **3.37** (08-04), and the latest
   queue stock 14673 (08-05) against the anchor's 4209 cases = **3.49**. A clear downward drift: the queue is
   no longer outrunning confirmations. Queue growth has decelerated sharply too: 8382 (07-13) -> 12010 (07-25)
   = +3628/12 d = **+302/day**, versus 12010 -> 14673 (08-05) = +2663/11 d = **+242/day** while confirmations
   ran ~76/day (ratio 3.20, down from the 4.08 the prior run measured). (Using the alternative 08-02 value
   14466 instead of 14050 changes 3.70 to 3.81 and changes nothing qualitative — §1.1.5.)
4. **Fast-lane throughput is stable.** Little's law on non-overlapping windows: mean isolation stock 07-30…08-02
   = (748+760+690+707)/4 = **726.25** against inflow 299.25/day -> residence **2.43 days**; 08-03…08-04 =
   (717+674)/2 = **695.5** against (301+270)/2 = 285.5/day -> **2.44 days**. Unchanged. For a suspect who
   reaches an isolation unit, classification still takes ~2.4 days.

Net: a genuine, modest deterioration in *case* ascertainment on top of a partly-real decline, with the
confirmation pipeline itself in better shape than a week ago. Direction: reported < true, worsening for cases;
magnitude: a few percentage points on r_c, not a regime change.

### 3.2 Signal B — count-harmonisation sweeps, now overdue (direction: reported < true; measured floor, death-weighted)

The 2026-07-22 event, re-checked: baseline from the nine non-dump flanking days 07-18…07-21 and 07-23…07-27 =
cases (77+79+50+63+68+102+125+62+98)/9 = 724/9 = **80.4/day**; deaths (37+37+32+34+40+45+51+32+50)/9 = 358/9 =
**39.8/day**. Excess booked on 07-22 = 369 − 80 = **289 cases** and 236 − 40 = **196 deaths**.

Two readings of its depth, both showing deaths deeper than cases:
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths ->
  deaths **18.97/11.40 = 1.66x** as deep proportionally.
- **Momentary undercount (flow reading):** over 07-07…07-22 total booked cases = 2905 − 1708 = 1197, of which
  289 was backfill -> organic 908, so the momentary case undercount at release was 289/1197 = **24.1%**;
  deaths 1269 − 580 = 689 booked, of which 196 backfill -> 196/689 = **28.4%**. Ratio 28.4/24.1 = **1.18x**.
- **Batch lethality** 196/289 = **0.678**, against the contemporaneous non-dump incremental CFR 358/724 =
  **0.4945** -> the sweep was **1.37x** more death-heavy than the running series, and recovered rose only +13
  that day, so it was a retrospective sweep of fatal/community material, not a general data migration.

**At the anchor it is 17 days since that sweep** (07-22 -> 08-08) and no comparable step has occurred: the
largest new-window daily value is +99 (08-04), and the 4-day block averages 59.0 cases/28.75 deaths per day.
On the sweep cadence visible in the series (05-28/29, 06-29/30, 07-06, 07-22 -> gaps 32, 7, 16 days, mean ≈ 18),
a sweep is now **due/overdue**. Pro-rating the last inter-sweep interval (16 days, which released 11.40% of
cases and 18.97% of deaths) to 17 days gives ~17/16 x 11.40% = **~12.1% of cases** and ~17/16 x 18.97% =
**~20.2% of deaths** currently held-but-unprinted — up from the ~7.8% / ~13.1% at 11 days last week, purely
because more time has elapsed without a reconciliation.

**Most of that is recoverable backfill, not permanent loss** — the companion backfill run puts the *permanent*
residue at 0.048 (cases) / 0.080 (deaths). Signal B therefore enters here as (i) a hard floor ruling out high
reporting rates, and (ii) proof that the gap is death-weighted, not as a median-setter. Its growth from 11 to
17 days since the last sweep is a reason **not** to improve either median much, and specifically not to raise
r_d toward the top of its range.

One further hint of continuing retrospective outcome attribution: 08-03 booked +44 deaths on +72 cases (0.611)
against a ~0.50 baseline, and the last two clean reports before the block (08-03, 08-04) booked +49 recoveries
on +171 cases — catch-up on *outcomes* of already-counted cases.

### 3.3 Signal C — the suspected-death channel (direction: reported < true; deaths only; ambiguous magnitude)

`national_cumulative_suspected_deaths` still stops at **2026-07-11, value 91** — now **28 days stale** at the
anchor (was 22 last week) — and the metadata lists it in `missing_columns` for N°83, N°84, N°85 and every
earlier fallback. The probable/unclassified-death indicator has simply stopped being published. Because the
reported metric is **confirmed** deaths only, probable Ebola deaths are structurally excluded from the numerator
forever unless a swab is obtained.

The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then 64, 49, 54, 35, …), so
despite its name it is a periodic count and admits two readings. I carry both (arithmetic re-done from the CSV):

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths. As a share of same-day confirmed
deaths, all 11 July dates available: 41/452 = 0.0907, 63/473 = 0.1332, 67/492 = 0.1362, 110/506 = 0.2174,
23/521 = 0.0441, 70/580 = 0.1207, 92/600 = 0.1533, 60/625 = 0.0960, 81/648 = 0.1250, 91/672 = 0.1354,
91/702 = 0.1296. Sum = **1.3816**, mean = 1.3816/11 = **0.1256**. If roughly half that pool is truly Ebola and
never confirmed, missed deaths ≈ 6.3% of confirmed -> r_d from this channel ≈ 1/1.063 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum = 41+63+67+110+23+70+92+60+81+91+91
= **789**, mean = 789/11 = **71.7 per report**, against new confirmed deaths 07-01…07-11 of (702 − 438)/11 =
**24.0/day**, i.e. a flagged-death flow ~**3.0x** the confirmed-death flow. If only 8–15% of that flow is true
Ebola never confirmed: 5.7–10.8 missed/day against 24 confirmed/day -> r_d ≈ 24/29.7 = **0.808** down to
24/34.8 = **0.690**.

The two readings straddle **0.69–0.94**; midpoint ~**0.80**, which is where I centre this channel. With the
indicator now dark for 28 days there is no new information to narrow it, so it remains the widest single input
to the deaths interval and keeps the low tail long.

### 3.4 Signal D — the observed confirmed-case CFR, de-lagged (extends and confirms last week's correction)

The prior corrected an upward-biased "pooled resolved outcomes" CFR estimator (which gave 0.7157) by de-lagging
deaths (~6 d) and recoveries (~21 d) on their own clocks. I re-derive that here on the now-more-mature cohorts,
and — new this week — restrict to cohort/outcome windows that both lie **entirely before the 07-22 dump**, so
the dump's retrospective deaths cannot be credited against a pre-dump case denominator:

**Clean de-lagged cohort CFRs (no dump contamination):**
- Cases reported by **07-12** = 1963; deaths of that cohort ≈ deaths reported by 07-18 = **930** ->
  930/1963 = **0.4738** [1963 x 0.4738 = 930.1 ✓]
- Cases reported by **07-15** = 2124; deaths by 07-21 = **1033** -> 1033/2124 = **0.4864**
  [2124 x 0.4864 = 1033.1 ✓]

(Cohorts by 07-18 or 07-21 would need death windows reaching past 07-22 and are excluded: e.g. 1354/2344 =
0.5776 credits the dump's ~196 retrospective deaths — many belonging to the 289 cases booked *after* 07-21 —
against a pre-dump denominator. That is exactly the bias the prior identified.)

**Outcome maturation of the 07-12 cohort, now much better resolved:**
- Deaths 930; recoveries by 08-08 (= 07-12 + 27 d) = **828** -> 828/1963 = **0.4218** [1963 x 0.4218 = 828.0 ✓]
- Recorded outcomes = 930 + 828 = **1758** = 1758/1963 = **89.56%**; **unaccounted = 205 = 10.44%**
  (last week, with recoveries only to 08-02: 727, unaccounted was 306 = 15.59%).
- CFR among cohort members with a recorded outcome = 930/1758 = **0.5290** (was 0.5613).
- Bounds: if all 205 unaccounted survived, CFR = **0.4738**; if all died, 1135/1963 = **0.5782**.
- Same construction on the 07-15 cohort: 1033 + 828 = 1861/2124 = 87.62%, unaccounted 263 = **12.38%**,
  resolved CFR 1033/1861 = **0.5551**.

**Increment reading (unbiased when incidence is not exploding):** 14-day 511/1009 = **0.5064**; 12-day
429/849 = **0.5053**; 6-day 209/407 = **0.5135**; noisy 7-day 259/461 = 0.5618.

**Third check — the crude CFR is converging, not climbing.** 0.3663 (07-12) -> 0.4391 (07-25) = +0.0728/13 d =
**0.0056/day**; -> 0.4490 (08-02) = +0.0099/8 d = **0.00124/day**; -> 0.4552 (08-08) = +0.0062/6 d =
**0.00103/day**. A **5.4x** deceleration from the first leg. A crude CFR flattening toward ~0.46–0.51 is exactly
what a confirmed-case CFR near 0.50 predicts.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.505**, plausible range **[0.474, 0.560]**
> (0.4738/0.4864 clean de-lagged cohorts; 0.5053–0.5135 increment readings; 0.5290–0.5551 recorded-outcome
> readings), with the crude censored 0.4552 as a floor and 0.5782 as an extreme upper. This confirms last
> week's 0.500 out-of-sample (+1%), so **no method correction is needed this run.**

**Sub-signal for deaths, from the same arithmetic.** The **205 unaccounted outcomes (10.44%)** in the mature
07-12 cohort are lost-to-follow-up / abscondment / unrecorded outcomes among people who *are* counted as
confirmed cases. Any who died is a **missed confirmed death** — the one channel of death loss the repo lets me
quantify directly:

| share of the 205 unaccounted who died | missed deaths | as % of the cohort's 930 recorded deaths | implied r_d within the register |
|---|---|---|---|
| 20% | 41 | 4.4% | 930/971 = **0.958** |
| 33% | 68 | 7.3% | 930/998 = **0.932** |
| 50% | 103 | 11.1% | 930/1033 = **0.900** |

> **r_d given confirmation ("within-register death recording") ≈ 0.90–0.96, centre ~0.93** — improved from last
> week's 0.86–0.94 / 0.90, because the unaccounted share of the same cohort fell from 15.59% to 10.44% as
> recoveries matured. Corroborated by the falling no-outcome share at the anchor (38.25% -> 34.81%, §3.0).

### 3.5 Signal E — capacity: investigation queue improving, isolation capacity at a record low (direction: mixed; net down for deaths)

- **Queue: improving** (§3.1 check 3). Pending investigations per confirmed case has drifted 4.49 -> 4.25 ->
  3.75 -> 4.13 -> 3.73 -> 3.70 -> 3.69 -> 3.37, and 14673/4209 = **3.49** at the anchor; queue growth
  decelerated from +302/day to +242/day. Depth is still large (14673 unresolved alerts is a big reservoir in
  which genuine cases can be lost) but the trend is favourable. Pushes r *up*.
- **Isolation capacity keeps shrinking, and is now at a record low per case.**
  `suspected_cases_in_isolation`: 680 (07-06) -> 773 (07-25) -> 707 (08-02) -> 717 (08-03) -> 674 (08-04) ->
  **595** (08-08), i.e. **−23.0%** on 07-25. Beds per weekly confirmed case: 680/375 = **1.813** (07-06;
  375 = 1708 − 1333) -> 707/540 = **1.309** (08-02) -> **595/461 = 1.291** (08-08) [461 x 1.291 = 595.2 ✓], a
  **−28.8%** decline since 07-06. A growing share of infections and deaths is being managed and occurring in
  the community, where confirmation of either is much less likely — and confirmation of a **death** requires an
  active post-mortem swab. Pushes r *down*, hardest on deaths.
  (Caveat: with inflow ~268/day the anchor stock of 595 implies residence 595/268 = 2.22 d, i.e. the drop could
  also be faster throughput rather than lost capacity. Genuinely ambiguous; it widens rather than drives.)

### 3.6 Signal F — reporting-system stress this week (direction: widen; small permanent component)

Three of the four days 08-05…08-08 produced no usable cumulative counts in the repo: sitrep N°83 gave only the
investigation stock, N°84's extraction is corrupt (§1.1.1), N°85's is empty. Most of this is recoverable
publication lag rather than ascertainment loss — the 08-08 mirror values arrived and are monotone. But a
reporting system that misparses or fails to publish for three consecutive days while a sweep is 17 days overdue
is more likely to lose some material permanently, and I cannot distinguish the two from report-date-only data.
Handled as: widen both DRC intervals slightly, and decline to improve the medians as much as §3.4's better
outcome resolution would otherwise justify.

### 3.7 Signal G — not measurable in this repository (widen only, never shift)

`Grep` across `data/` for community-death share, unsafe/secure burial counts, abscondment or refusal counts,
M23 / insecure-zone coverage, lab turnaround and vaccination returns **no matching field in any file**. The task
lists these as signals; the repo has no measurement of them. They are handled by widening intervals — they all
point the same way (more loss), which is why both DRC distributions carry a long low tail rather than a
symmetric band.

### 3.8 Combining for DRC

**Deaths.** Two multiplicative channels, both partly measurable:

| channel | in-repo basis | implied factor |
|---|---|---|
| deaths of confirmed cases never recorded | 205/1963 unaccounted outcomes (§3.4) | r ≈ 0.90–0.96, centre **0.93** |
| deaths of people never confirmed as cases | suspected-death pool, both readings (§3.3) | r ≈ 0.69–0.94, centre **0.80** |
| harmonisation sweeps, 17 days overdue | ~20.2% death stock held-but-unprinted (§3.2) | floor; rules out r_d > ~0.91 |
| isolation beds/case 1.291, −28.8% since 07-06 (§3.5) | rising community-death share | pushes down |
| suspected-death indicator dark 28 days; 3 days of failed publication (§3.3, §3.6) | weaker death channel | pushes down / widen |
| deaths +2.8%/wk while cases −15.9%; no-outcome share 38.25% -> 34.81%; crude-CFR climb decelerated 5.4x; queue ratio 4.08 -> 3.20 (§3.0, §3.1, §3.4) | deaths still being captured; outcome recording improving | pushes up |
| community-death share, unsafe burials, insecurity, M23 (§3.7) | **not in repo** | widen only |

Naive product of the two centres: 0.93 x 0.80 = **0.744**. That double-counts, because part of the
suspected-death pool consists of already-confirmed cases' deaths. Allowing for the overlap (as last week:
0.90 x 0.80 = 0.720 -> 0.770) and netting the improved within-register channel against the overdue sweep, the
dark suspected-death indicator and record-low isolation capacity:

> **DRC deaths: r_d median 0.780; 50% [0.705, 0.845]; 90% [0.600, 0.910].**
> Factor: median **1.28**, 90% [1.10, 1.67]. (Prior: 0.770 — a +0.010 nudge, all of it earned by the
> directly-measured within-register channel; low tail held at 0.600 for the overdue sweep and dark indicator.)

**Cases, via the CFR-gap identity.** Every confirmed death is also a confirmed case, so with
D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.505** (§3.4) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:

- **Lower anchor (in-repo, small-n, labelled uncertain):** Uganda's fully-resolved cohort CFR = 2/20 =
  **0.100**, exact 90% CI **[0.018, 0.285]** (hand-computed in §4.1) — same virus, same outbreak, near-complete
  ascertainment, ETU-treated, but n = 20 and 75% imported/screen-detected.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.505**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

`p_true` must exceed the Uganda anchor (far worse access and later presentation in DRC) and fall below 0.505
(the DRC register is severity-selected, so the missing stratum is milder). With r_d = 0.780:

| p_true | r_c/r_d = p_true/0.505 | r_c | factor |
|---|---|---|---|
| 0.30 | 0.594 | 0.463 | 2.16 |
| 0.35 | 0.693 | 0.541 | 1.85 |
| **0.388** | **0.769** | **0.600** | **1.67** |
| 0.40 | 0.792 | 0.618 | 1.62 |
| 0.45 | 0.891 | 0.695 | 1.44 |
| 0.505 | 1.000 | 0.780 | 1.28 |

Adopted median **r_c = 0.600**, which by the identity implies
p_true = 0.505 x (0.600/0.780) = 0.505 x 0.76923 = **0.3885 ≈ 0.388** [0.5 x 0.76923 = 0.384615;
0.005 x 0.76923 = 0.003846; sum 0.388461 ✓] — a care/access multiplier of 0.388/0.100 = **3.88x** over Uganda's
observed CFR, and 0.388/0.505 = **0.769** of DRC's own confirmed-case CFR. Both sit strictly inside the bracket
set by the two in-repo anchors. The small step down from last week's 0.403 is the mechanical counterpart of
§3.1: if more of the mild stratum is being missed, the missing stratum is milder, so `p_true` falls relative to
`CFR_obs`.

> **DRC cases: r_c median 0.600; 50% [0.500, 0.690]; 90% [0.360, 0.805].**
> Factor: median **1.67**, 90% [1.24, 2.78]. (Prior: 0.620; moved down and widened on §3.1 and §3.6.)

**Independent joint-accounting check (does the pair hang together mechanistically?).** Write true deaths =
confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among never-confirmed cases,
p_m x M_c), where M_c = C_rep(1/r_c − 1):

- **At the medians:** M_c = 4209(1/0.600 − 1) = 4209 x 0.66667 = **2806** missed cases; D_true = 1916/0.780 =
  **2456** [0.78 x 2456 = 1915.7 ✓], so missed deaths = 540. With r_d|confirmed = 0.93 (§3.4),
  U = 1916(1/0.93 − 1) = 1916 x 0.075269 = **144**, leaving 540 − 144 = 396 deaths among 2806 missed cases ->
  **p_m = 396/2806 = 0.141**. A ~14% fatality among a never-detected stratum (mostly mild survivors plus a
  minority of unswabbed community deaths) is coherent, and sits just above Uganda's observed 0.100 in a treated
  cohort.
- **At the pessimistic tail** (r_c 0.360, r_d 0.600): M_c = 4209(1/0.36 − 1) = **7483**; D_true = 1916/0.600 =
  **3193**, missed deaths 1277; with r_d|conf = 0.90, U = 1916 x 0.11111 = 213, leaving 1064/7483 ->
  p_m = **0.142**. Still coherent.
- **At the optimistic tail** (r_c 0.805, r_d 0.910): M_c = 4209(1/0.805 − 1) = **1019**; D_true = 1916/0.910 =
  **2106**, missed deaths 190; this requires r_d|conf ≈ 0.96 (U = 1916 x 0.041667 = 80), leaving 110/1019 ->
  p_m = **0.108** — i.e. the optimistic tail is only reachable if within-register death recording is at the top
  of its §3.4 range. Consistent, and correctly makes that tail the tight one.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 2456/7015 = **0.3501** (crude, still
  right-censored); multiplied by the censoring ratio CFR_obs/crude = 0.505/0.4552 = **1.1094** gives
  0.3501 x 1.1094 = **0.3884** = the adopted p_true 0.388 ✓. The corrected totals and the CFR-gap identity are
  mutually consistent.
- **Feasibility against the pending pool:** 2806 missed cases = 2806/14673 = **19.1%** of the investigation
  queue would have to be genuine unconfirmed Ebola (51.0% at the 5th percentile, 6.9% at the 95th). 19% of a
  pool under active investigation is plausible, and the largest group of missed cases — mild infections that
  never generate an alert — never enters the pool at all. This is the main argument against pushing r_c lower.

**Why cases are worse ascertained than deaths in DRC.** The missing cases are overwhelmingly mild-to-moderate
infections that never seek care, never generate an alert, and survive — invisible by construction. A death
produces a body, a burial and, in this response, frequently a post-mortem swab; the 07-22 sweep recovering 196
deaths retrospectively (batch CFR 0.678, 1.37x the running rate; depth 18.97% vs 11.40%) is direct in-repo proof
that missed deaths are actively hunted and recovered, while missed mild cases are not. This week's divergence
(cases −15.9%, deaths +2.8%) widens that gap rather than narrowing it.

### 3.9 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 4209 / 0.600 = **~7015** (90%: 4209/0.805 = **5228** to 4209/0.360 = **11692**)
- Deaths: 1916 / 0.780 = **~2456** (90%: 1916/0.910 = **2106** to 1916/0.600 = **3193**)
- Implied crude (still right-censored) true CFR = 2456/7015 = **0.3501**; de-censored x1.1094 = **0.388** =
  `p_true` ✓ (§3.8).

---

## 4. Uganda — signals, arithmetic, and combination

### 4.1 The high-ascertainment cohort, and its CFR (also DRC's lower anchor)

At the 2026-07-28 anchor: 20 confirmed cases, 2 deaths, 18 recoveries -> 2 + 18 = 20, i.e. **100% of case
outcomes resolved**; `current_admissions` = 0; `active_contacts_under_follow_up` = 0.

> Uganda cohort CFR = 2 / 20 = **0.100**

Exact binomial 90% interval, re-computed by hand this run:
- Lower: solve P(X ≥ 2 | n = 20, p) = 0.05. At p = 0.018: ln(0.982) ≈ −0.018 − 0.018²/2 − 0.018³/3 =
  **−0.0181639**; x20 = −0.3632788, (0.982)^20 = e^(−0.3632788) = 0.697676 x 0.996727 = **0.695393**;
  (0.982)^19 = 0.695393/0.982 = **0.708139**; P(0)+P(1) = 0.695393 + 20(0.018)(0.708139) =
  0.695393 + 0.254930 = 0.950323 -> P(X ≥ 2) = **0.0497**. **p_lo ≈ 0.018.**
- Upper: solve P(X ≤ 2 | n = 20, p) = 0.05. At p = 0.284: ln(0.716) = −0.356675 + 0.022600 = **−0.334075**;
  q^20 = e^(−6.68150) = **0.0012539**, q^19 = **0.00175126**, q^18 = **0.00244589**;
  P(0) = 0.0012539, P(1) = 20(0.284)(0.00175126) = 0.0099472,
  P(2) = 190(0.080656)(0.00244589) = 0.0374782; sum = **0.0487** -> just under 0.05, so **p_hi ≈ 0.285.**

> **Benchmark label: CFR 0.100, exact 90% CI [0.018, 0.285] — derived inside this repo from
> `numerical_data_uganda_numerical_values.csv`; n = 20, 75% imported/screen-detected, ETU-treated. Highly
> uncertain; used only as a *floor* for DRC's `p_true`, never as an estimate of it.** (Reproduces the prior's
> [0.018, 0.284] to within rounding.)

Supporting statistical argument used in §3.8: a well-ascertained treated BDBV cohort of 20 with 2 deaths is hard
to reconcile with a very high true CFR — P(X ≤ 2 | n = 20, p = 0.5) = (1+20+190)/2^20 = 211/1048576 =
**0.00020**; at p = 0.3, 0.000798 + 0.006839 + 0.027846 = **0.0355**; at p = 0.2,
0.011529 + 0.057646 + 0.136909 = **0.206**. So p ≈ 0.2 is consistent with Uganda's data and p ≥ ~0.3 is not,
while DRC's `p_true` must exceed 0.10 because care and access differ enormously. That is why `p_true` = 0.388 is
placed between the anchors rather than at either one.

### 4.2 Uganda case-ascertainment signals (all from the frozen 07-28 panel)

| signal | value (arithmetic) | direction |
|---|---|---|
| contact follow-up completion | 821/831 = **98.797%**; 831 − 821 − 0 active = **10 contacts (1.203%)** never completed 21 days and, with 0 active, permanently unresolved | tiny gap down |
| active contacts remaining | **0** — no open chains at the anchor | supports high r |
| alert verification | 594/604 = **98.344%**; 10 alerts (1.656%) never verified | tiny gap down |
| testing intensity | 2482/20 = **124.1 persons tested per confirmed case** (against DRC's 3.49 *pending* investigations per confirmed case) | strongly supports high r |
| outcome completeness | 18 + 2 = 20 = **100%** resolved; 0 admissions | supports high r |
| case-free interval | last new case 2026-06-21 -> anchor 2026-07-28 = **37 consecutive observed zero days**, with 0 active contacts and all contacts closed. **Unchanged from last week — no new days observed** | supports high r, but no *new* support |
| imported share | 15/20 = **75%** imported, 5/20 = 25% local; local-per-import = 5/15 = **0.333** | pushes r down: screening is fever/severity-biased, so *mild* importations from a ~60%-ascertained DRC epidemic are the likeliest misses |
| border traffic | 5465 travellers screened (2105 inbound + 1714 outbound = 3819, so 1646 unclassified — I use only the headline) | continuing importation pressure from a DRC epidemic still running ~66 confirmed cases/day |
| dashboard frozen **14 days** | all 16 fields identical 07-21 vs 07-28; no new snapshot row this week; `dashboard_updated_relative` moved 7 -> **10 days ago** with `as_of` stuck at 07-28 | no new confirmation of ascertainment -> widen (§4.4) |

Combination: near-complete contact follow-up, ~124 tests per case, full outcome resolution and 37 case-free days
put Uganda far above DRC. The residual permanent gap is (i) the 1.203% follow-up / 1.656% alert shortfall,
(ii) mild community infections outside listed chains, and (iii) unascertained mild importations across a border
with 5465 screenings. Order of magnitude: **~2–4 missed cases on top of 20** (20/23 = 0.87, 20/24 = 0.83).

There is **no new evidence in either direction this week**, so the median is held, not moved:

> **Uganda cases: r_c median 0.870; 50% [0.790, 0.920]; 90% [0.650, 0.965].**
> Factor: median **1.15**, 90% [1.04, 1.54]. (Prior: 0.870 — median held; 50% and 90% intervals **widened**
> from [0.800, 0.920] / [0.680, 0.965] on 14-day staleness. No 1.000 reported.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder,
self-resolving one, so death ascertainment must sit **above** case ascertainment. Positives: 604 alerts worked
at 98.344% verification; both known deaths captured; 100% outcome resolution; 0 pending admissions, hence no
pending-death pipeline at all. Negatives: with only 2 deaths the estimate is coarse and integer-grained — one
unascertained community death among an unascertained importation would take r_d to 2/3 = **0.667** — and the
frozen dashboard leaves the last 14 days unverified.

Probability-weighted: the modal outcome is that no death was missed (r_d = 1); assigning ~25% to "one death
missed" (r_d = 0.667) gives 0.75(1.000) + 0.25(0.667) = **0.917**. Rounding, and declining to report perfect
ascertainment:

> **Uganda deaths: r_d median 0.920; 50% [0.855, 0.960]; 90% [0.740, 0.985].**
> Factor: median **1.09**, 90% [1.02, 1.35]. (Prior: 0.920 — median held, intervals slightly widened.)

### 4.4 Anchor staleness / frozen dashboard

The 07-28 snapshot repeats 07-21 in all 16 fields, including strictly-increasing quantities
(`total_persons_tested`, `travellers_screened`), no new snapshot arrived this week, `case_series_rows` is still
66, and `dashboard_updated_relative` has moved from "Updated 7 days ago" to "Updated 10 days ago" without the
as-of date advancing. So the anchor is **14** days before `forecast_date` and carries no new information. A case
occurring since would be a *count* change rather than an ascertainment change, but the freeze means the
ascertainment machinery (0 active contacts, 124.1 tests/case) is unverified for two weeks — and an
**undetected** importation is more likely to stay undetected while the surveillance panel is dark. This is why
Uganda's 90% interval for cases now runs down to **0.650** despite excellent measured indicators.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.870 = **~23.0** (90%: 20/0.965 = **20.7** to 20/0.650 = **30.8**)
- Deaths: 2 / 0.920 = **~2.17** (90%: 2/0.985 = **2.03** to 2/0.740 = **2.70**)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC worse than Uganda on both metrics.** DRC: **3.49** *pending* investigations per confirmed case
   (14673 open alerts), isolation beds per weekly case at a record-low **1.291** (−28.8% since 07-06), a sweep
   **17 days** overdue against an ~18-day cadence, 10.44% of a mature cohort with no recorded outcome, the
   suspected-death indicator dark **28 days**, and three consecutive days of failed/corrupt publication.
   Uganda: **124.1** tests per confirmed case, 98.797% contact follow-up completion, 0 active contacts, 100%
   outcome resolution, 37 case-free days.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors who generate no
   alert; missing deaths generate a body and often a post-mortem swab. In-repo proof: the 07-22 sweep was
   **1.66x** deeper in deaths than in cases proportionally (18.97% vs 11.40% of pre-event totals; 1.18x on the
   momentary-flow reading) and had an internal CFR of 0.678 vs the running 0.4945 — the system retrospectively
   recovers missed deaths, not missed mild cases.
3. **The metric gap widened in DRC this week** (r_d − r_c = 0.180, was 0.150), because reported cases fell
   15.9% while reported deaths rose 2.8% and the apparent 7-day CFR rose 0.460 -> 0.562 — the signature of a
   growing missing mild stratum. Uganda's gap stays narrow (0.050) because its mild stratum sits largely inside
   traced chains with 124.1 tests per case.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured), not backfill. The companion backfill run's
  `still_unreported_+4` — DRC cases **0.048**, deaths **0.080**; Uganda 0.020 / 0.026 — is the only bridge
  between the two, and even it is an upper-bounded bridge.
- Signal B measures the **total current** gap (~12.1% of cases, ~20.2% of deaths held-but-unprinted), most of
  which is recoverable. It therefore acts as a **floor** on the permanent undercount, never as the estimate.
- Nothing here is a forecast of counts, of the epidemic regime (the case decline in §3.1 is discussed only as
  evidence about *ascertainment*, not as a turning-point claim), or of cross-border spillover.

---

## 7. What changed versus the 2026-08-04 prior, and why

| quantity | prior (anchor 08-02 / 07-28) | this run (anchor 08-08 / 07-28) | dominant reason |
|---|---|---|---|
| DRC cases r_c | 0.620 (factor 1.61) | **0.600 (1.67)** | **New data, not a method change.** Reported cases −15.9% w/w while deaths +2.8% and the 7-day apparent CFR rose 0.460 -> 0.562; alert inflow fell only 10.4%; isolation beds/weekly case at a record-low 1.291. Eroding mild-case capture -> p_true 0.403 -> 0.388. Partly offset by an improving queue (4.08 -> 3.20) and stable 2.4-day isolation residence, which is why the move is small |
| DRC deaths r_d | 0.770 (1.33) | **0.780 (1.28)** | The one directly-measured channel improved: unaccounted outcomes in the mature 07-12 cohort fell 306 (15.59%) -> 205 (10.44%) as recoveries matured, lifting r_d\|confirmed from ~0.90 to ~0.93; no-outcome share 35.98% -> 34.81%. Offset by a 17-day-overdue sweep, the suspected-death indicator dark 28 days, and isolation capacity −23.0% |
| DRC `CFR_obs` | 0.500 | **0.505** | Last week's de-lagging correction **confirmed out-of-sample** (+1%): clean pre-dump cohorts 0.4738 / 0.4864, increments 0.5053–0.5135, crude-CFR climb decelerated a further 5.4x overall |
| DRC intervals | cases 90% [0.380, 0.820]; deaths [0.600, 0.910] | **cases [0.360, 0.805]; deaths [0.600, 0.910]** | Widened low side for cases on §3.1 + §3.6 (three days of failed/corrupt publication, corrupt N°84 parse, anchor from the mirror only) |
| Uganda cases r_c | 0.870 (1.15) | **0.870 (1.15)**, intervals widened | **No new Uganda data at all** — same 2 snapshot rows, same 66 case rows, as-of still 07-28, now 14 days stale. Nothing justifies moving the median; staleness justifies widening (90% lo 0.680 -> 0.650) |
| Uganda deaths r_d | 0.920 (1.09) | **0.920 (1.09)**, intervals widened | Same |

Explicit note on discipline: last week's large DRC case move was a **method correction**; this week's small move
is a **data** move, and the method (de-lagged `CFR_obs` + CFR-gap identity + joint accounting check) is
unchanged, which is why the two runs are comparable.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty.** It is not measurable in-repo; it is interpolated
   between two in-repo anchors (Uganda 0.100 [0.018, 0.285] and DRC's own confirmed-case CFR 0.505).
   Everything in the DRC case row scales with it: p_true = 0.30 -> factor 2.16; p_true = 0.45 -> factor 1.44.
   The implied 90% band on p_true from my paired tails is 0.505 x (0.360/0.600) = **0.303** to
   0.505 x (0.805/0.910) = **0.447**; its lower edge now sits just *above* the Uganda benchmark's upper CI bound
   (0.285), so the two in-repo anchors are contiguous but no longer overlapping — a mild tension worth flagging.
2. **Is the case decline real or an ascertainment loss?** This is the central new ambiguity. Cases −15.9%,
   deaths +2.8%, apparent CFR 0.460 -> 0.562 in one week reads as lost mild cases; but alert inflow also fell
   (−10.4%), the queue ratio improved (4.08 -> 3.20) and isolation residence is unchanged (2.43 -> 2.44 d),
   which reads as genuine decline with the pipeline keeping up. I split it: a modest downward move in r_c
   (0.620 -> 0.600) plus a wider low tail. If the decline is wholly real, r_c is nearer 0.69; if wholly an
   ascertainment loss, nearer 0.50.
3. **The 4-day reporting block distorts the last window.** 08-05…08-07 have no usable cumulative counts, so the
   461 cases / 259 deaths of the final week are partly an artefact of when reports landed. The 14-day smoothed
   incremental CFR (0.5064) is the figure I actually lean on; the 7-day 0.5618 is used only directionally.
4. **`CFR_obs` carries ±10%** (0.474 / 0.505 / 0.560 depending on how the 205 unaccounted outcomes are
   allocated; 0.578 in the extreme). Sensitivity, holding r_d = 0.780 and p_true = 0.388:
   CFR_obs = 0.474 -> r_c = 0.780 x 0.388/0.474 = **0.639** (factor 1.57); CFR_obs = 0.562 -> r_c =
   0.30264/0.562 = **0.539** (factor 1.86).
5. **The recovery lag of ~21–27 days is an assumption, not an in-repo measurement.** Attributing all 828
   recoveries recorded by 08-08 to the 07-12 cohort over-credits recoveries (some belong to later cohorts), so
   the 10.44% unaccounted share is a *lower* bound and 0.5290 a *lower* bound on the resolved-outcome CFR. Using
   the 07-15 cohort instead gives 12.38% unaccounted. No line list, onset dates or discharge dates exist in this
   repo.
6. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r_d ≈ 0.94
   from that channel; flow reading -> 0.69–0.81. This is the widest single input to the deaths interval, and the
   indicator has now not been published for **28 days**, so it cannot be narrowed.
7. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, insecure/M23
   zone coverage, or lab turnaround.** Confirmed by grep across `data/`. Handled by widening intervals, not by
   shifting medians. This remains the largest structural data gap for the deaths rows.
8. **This week's anchor is corroborated by one chain only.** 08-08 comes from the INRB mirror; no direct sitrep
   read exists in the repo for that date, N°84's extraction is corrupt and N°85's is empty. If the mirror later
   revises 08-08 the anchor shifts. Cases/deaths/recovered agreed exactly on 08-01 and 08-02 between the two
   chains, so a large discrepancy is unlikely; but one stock indicator (08-02 under-investigation) *was* revised
   14466 -> 14050, so revision does happen.
9. **A sweep is overdue.** 17 days since 07-22 against an ~18-day mean cadence. If INSP books a large
   reconciliation batch in the next days, ~12% of cases and ~20% of deaths currently unprinted will move from
   "missing" to "reported" — which is backfill, not a change in the permanent undercount, but it would make both
   my medians look conservative when compared naively against the then-current printed totals.
10. **Nature of the 07-22 jump is still unresolved.** If it was a definition change that folded probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.91.
11. **Uganda is coarse, stale and possibly moot.** n = 20 with 2 deaths makes the death row integer-grained; the
    dashboard has not changed a field in at least 14 days; and 37+ consecutive zero-case days with all contacts
    closed mean Uganda may already have met an end-of-outbreak criterion (2 x the in-repo 21-day follow-up
    period from 2026-06-21 lands on 2026-08-02), in which case the whole Uganda block becomes retrospective
    rather than wrong.
12. **Permanent vs recoverable split is not directly observable.** The 07-22 sweep proves material moves from
    "missing" to "reported"; the companion backfill run puts the *permanent* residue of one week's cohort at
    0.048 (DRC cases) / 0.080 (DRC deaths). My medians reflect only the never-captured residual, so they are
    bounded above by the total current gap, of which backfill is the other part.

---

## 9. Self-check performed

- Every row: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. **Pass**
  (min reporting_rate 0.360, max 0.985; min factor 1.02; max underreporting_rate 0.640).
- Coherence per (country, metric) at the median and all four bounds — `underreporting_rate = 1 −
  reporting_rate` exactly, and `underreporting_factor = 1/reporting_rate` to 2 dp, with tails inverted (the
  upper tail of `reporting_rate` is the lower tail of the other two):
  - DRC cases: 1/0.805 = 1.2422 -> **1.24**; 1/0.690 = 1.4493 -> **1.45**; 1/0.600 = 1.6667 -> **1.67**;
    1/0.500 = **2.00**; 1/0.360 = 2.7778 -> **2.78**. Rates: 1−0.805 = 0.195; 1−0.690 = 0.310; 1−0.600 = 0.400;
    1−0.500 = 0.500; 1−0.360 = 0.640 ✓
  - DRC deaths: 1/0.910 = 1.0989 -> **1.10**; 1/0.845 = 1.1834 -> **1.18**; 1/0.780 = 1.2821 -> **1.28**;
    1/0.705 = 1.4184 -> **1.42**; 1/0.600 = 1.6667 -> **1.67**. Rates: 0.090 / 0.155 / 0.220 / 0.295 / 0.400 ✓
  - Uganda cases: 1/0.965 = 1.0363 -> **1.04**; 1/0.920 = 1.0870 -> **1.09**; 1/0.870 = 1.1494 -> **1.15**;
    1/0.790 = 1.2658 -> **1.27**; 1/0.650 = 1.5385 -> **1.54**. Rates: 0.035 / 0.080 / 0.130 / 0.210 / 0.350 ✓
  - Uganda deaths: 1/0.985 = 1.0152 -> **1.02**; 1/0.960 = 1.0417 -> **1.04**; 1/0.920 = 1.0870 -> **1.09**;
    1/0.855 = 1.1696 -> **1.17**; 1/0.740 = 1.3514 -> **1.35**. Rates: 0.015 / 0.040 / 0.080 / 0.145 / 0.260 ✓
  **Pass.**
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 12 rows. **Pass.**
- 6 rows per country (3 quantities x 2 metrics), 12 data rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; **no** `horizon` or
  `days_from_anchor` column; rates to 3 dp, factors to 2 dp. **Pass.**
- No `reporting_rate` = 1.000 anywhere; per-country and per-metric differences justified in §5. **Pass.**
- Country-specific anchors carried per row (DRC 2026-08-08, Uganda 2026-07-28); countries and metrics never
  merged. **Pass.**
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, or the two in-repo reasoning files. No external or remembered
  number is used; the only benchmark applied is derived in-repo and labelled in §4.1. **Pass.**
