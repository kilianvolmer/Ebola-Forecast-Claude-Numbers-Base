# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-08-18 (Tuesday; from run context — no clock available)
**Type:** present-state nowcast of the **permanent** undercount — confirmed cases and confirmed deaths that are
never captured in the reported series. Keyed to `anchor_date`. Explicitly **not** a +1..+4-week forecast of
counts, regime or spillover, and **not** late-reporting backfill (material that will eventually appear).
Where a signal mixes the two, I say so and carry only the never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-08-18.csv` (12 data rows = 2 countries x 2 metrics x 3 quantities)
**Prior companion:** `reasoning/2026-08-11_underreporting.md` — used as a **prior, not copied**; every number
below is re-derived from the data files. §7 states what moved and why.

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected in isolation, suspected under investigation; 2026-05-14 -> **2026-08-15** (85 dated rows; 7 new rows this week, 08-09…08-15) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date` **2026-08-11** for cases (4566), deaths (2128), recovered (918), isolation (570); suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `insp_fallback` = sitrep **N°93 of 15-08-2026** with `values` = cases **4945**, deaths **2325**, recovered **1040** (three of three core indicators extracted — unlike last week's empty N°85). `insp_gap_fallbacks` add N°90 (08-12), N°91 (08-13), N°92 (08-14), N°93 (08-15) — see §1.1 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28** only (no new row again this week): both 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 2482 persons tested, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows, unchanged for a third week); last new case 2026-06-21; every row 07-16…07-28 reads `0,20` |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "**Updated 21 days ago**" (was "10 days ago" last week), `case_series_end` 2026-07-28, `case_series_rows` **66** (unchanged), latest cases 20, latest tested 2482 |
| `data/processed/outdated_INSP_reports.csv` | Still exactly **3** superseded sitrep PDFs, newest `moved_at` 2026-07-28 -> **no republication event in 21 days**; used qualitatively only |
| `reasoning/2026-08-11_underreporting.md` | Prior (DRC r_c 0.600 / r_d 0.770→0.780; Uganda 0.870 / 0.920), its `CFR_obs` = 0.505 de-lagging method (re-derived and extended here in §3.4), its 07-22 dump sizing (289 cases / 196 deaths), and its Uganda binomial benchmark (re-verified by hand in §4.1) |
| `reasoning/2026-08-11_future-underreporting.md` | Companion **backfill** run; read only to keep the permanent/recoverable split explicit (its `still_unreported_fraction` at +4 weeks = DRC cases **0.040**, deaths **0.072**; Uganda cases **0.022**, deaths **0.028** — a *bridge*, not an ascertainment estimate) |

### 1.1 Data-quality events this week (all publication-side; one requires a documented reconstruction)

1. **Publication regularity is restored.** Last week three of four days (08-05/06/07) produced no usable
   cumulative counts. This week the repo has **seven consecutive daily rows**, 08-09 through 08-15, and the
   anchor date carries a **direct sitrep read** (N°93, `insp_fallback` with all three core indicators
   populated), which last week's anchor did not. That is a material improvement in the reporting channel.
2. **The deaths column is mis-mapped on 2026-08-12, 08-13 and 08-14, and I reconstruct it.** The CSV rows read
   `4665,634,2184`, `4727,749,2214`, `4843,777,2272` (cases, deaths, recovered) and the metadata's
   `insp_gap_fallbacks` for N°90/91/92 carry exactly those label-value pairs. As printed they are impossible:
   deaths would fall 2128 (08-11) -> 634 (08-12) and then rise to 2325 (08-15); recovered would jump
   918 -> 2184 (+1266 in one day) and then fall back to 1040. Read with deaths and the third field swapped, the
   series becomes **2128 -> 2184 -> 2214 -> 2272 -> 2325**: strictly monotone, with daily increments +56, +30,
   +58, +53 against case increments +99, +62, +116, +102, i.e. day-level ratios 0.566 / 0.484 / 0.500 / 0.520 —
   squarely on the running ~0.50–0.56 incremental CFR. **I therefore take cumulative confirmed deaths on
   08-12/13/14 to be 2184 / 2214 / 2272.** The values 634 / 749 / 777 are *not* recovered either (recovered is
   918 on 08-11 and 1040 on 08-15) and cannot be community deaths (634 -> 749 is +115 on a day when total deaths
   rose +30); they are an unidentified grid cell and are **excluded from every calculation below**.
   *Load-bearing check:* the reconstruction is corroborated out-of-sample. The 6-day de-lagged cohort CFR using
   the reconstructed 08-14 value gives 2272/4209 = **0.5398**; the adjacent cohort using the *clean* 08-15
   direct read gives 2325/4381 = **0.5307**. Two independent constructions, 1.7% apart. Nothing in the headline
   arithmetic (the 7-day and 14-day increments, the anchor, the crude CFR) depends on the reconstruction.
3. **The suspected-case and under-investigation channels are dark for 11 days** (`latest_date` 2026-08-04,
   values 270 and 13393). Alert inflow and queue depth therefore carry **no new information** this week, and any
   "pending per confirmed case" ratio computed against the anchor is mechanically deflated by a stale numerator
   over a surging denominator. Handled explicitly in §3.5.
4. **`national_cumulative_suspected_deaths` has now been unpublished for 35 days** (last value 91 on 07-11;
   07-11 -> 07-31 = 20 d, + 15 = **35 d**) and is in `missing_columns` for N°90, N°91, N°92, N°93.
5. The corrupt **08-06** row (`5,53,3,4,,2,`) identified last week is unchanged and remains excluded, as does
   08-05 (investigation stock only, 14673). There is still no cumulative publication for 08-05/06/07, so the
   08-08 value spans four days — relevant only to §3.1's window construction.

**Source-agreement / authority check.** DRC has one authoritative provenance chain (INSP, the national MoH
institute) reaching the repo two ways: the per-indicator mirror CSVs (through 08-11) and direct sitrep grid
scrapes into the metadata (08-12…08-15). They do not overlap on any date this week, so there is no
mirror-vs-sitrep conflict to reconcile; the join at 08-11 -> 08-12 is monotone in cases and (after §1.1.2) in
deaths and is corroborated by the 08-15 direct read. Per the authority rule the direct sitrep read is preferred
where they would ever disagree. Uganda has a single national-MoH dashboard source; its snapshot CSV, case series
and metadata agree exactly (20 cases, 2 deaths, 2482 tested, as-of 2026-07-28). **No aggregator-vs-MoH conflict
exists anywhere in the repo.**

**Benchmark availability — stated plainly.** There is **no external expected-BDBV-CFR band anywhere in this
repository.** `Grep` over `data/` for `burial|community_death|abscond|M23|refus|turnaround|distrust|vaccin|insecur`
(case-insensitive) returns **0 matches across 0 files**. The only CFR benchmark applied below is derived
**inside the repo** — Uganda's fully-resolved cohort CFR of 2/20 (§4.1) — and it is labelled and treated as
highly uncertain (n = 20). No remembered or outside number is used anywhere in this file.

---

## 2. Frame

### 2.1 Countries in / out

**Included — DRC.** Large, active and **re-accelerating** transmission: 8 confirmed cases on 2026-05-14 ->
**4945** on 2026-08-15; +736 confirmed cases and +409 confirmed deaths in the 7 days since the prior anchor.

**Included — Uganda, with a further-strengthened caveat.** `local_cases` = 5 alongside `imported_cases` = 15,
i.e. documented in-country onward transmission, so this is **not** a single-imported / recovered / medevac-only
situation and is not excludable on that ground. But Uganda's own transmission is, on the data, **over or
dormant**: `new_confirmed_cases` = 0 on every one of the **37** consecutive observed days 2026-06-22 -> 2026-07-28,
`active_contacts_under_follow_up` = 0, `current_admissions` = 0, all outcomes resolved (18 + 2 = 20). For a
**third** consecutive week the repo received **no new Uganda data at all** (same 2 snapshot rows, same 66 case
rows, `case_series_end` still 07-28). The Uganda rows are therefore a **retrospective ascertainment statement
about the cumulative 20 cases / 2 deaths**, not a statement about an ongoing epidemic.

**Excluded.** None on the medevac/imported rule: no third country appears anywhere in `data/processed/`, so
there is no imported-only or medevac-only jurisdiction in the repo to drop. (Uganda's 15 imported cases sit
*inside* an included country alongside 5 locally acquired ones; they are not a separate excludable jurisdiction.)

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-08-15** — newest reliable counts in the repo: **4945 confirmed cases, 2325
  confirmed deaths**, 1040 recovered, from sitrep **N°93** (`insp_fallback`, `grid_indicators_found` = all three
  core indicators; the same values appear in `insp_gap_fallbacks` and in the combined CSV row). Monotone from
  the 08-11 mirror values (4566 / 2128 / 918) over four days: +379 cases, +197 deaths, +122 recovered. **Three
  days** before `forecast_date`. Calendar check: 2026-01-01 is a Thursday; 08-15 = day-of-year
  31+28+31+30+31+30+31+15 = 227, (227−1) mod 7 = 2 -> Thursday+2 = **Saturday**; cross-check 2026-08-18 = day
  230, (230−1) mod 7 = 5 -> **Tuesday** ✓, and 2026-07-28 = day 209, (209−1) mod 7 = 5 -> **Tuesday**, matching
  `dashboard_as_of_text` "Tuesday, 28 July 2026" ✓.
  Isolation stock is current only to **08-11** (570), suspected cases / under-investigation to **08-04**, and
  suspected deaths to **07-11**; each staleness gap is handled where that indicator is used.
- **Uganda: `anchor_date` = 2026-07-28** — `dashboard_as_of_date` and `case_series_end`: **20 confirmed cases,
  2 deaths**, 18 recoveries. **Twenty-one** days before `forecast_date`.

**Uganda anchor caveat (worse again).** All 16 dashboard fields remain byte-identical between the 07-21 and
07-28 rows — including `total_persons_tested` (2482) and `travellers_screened` (5465), quantities that must
strictly increase if any testing or screening occurred — and `dashboard_updated_relative` has moved
7 -> 10 -> **21 days ago** across three runs while `dashboard_as_of_date` stayed at 07-28. Uganda's ascertainment
machinery is therefore **unverified for 21 days**. A frozen dashboard is a publication problem, so most of its
effect is on interval width, not the median (§4.4) — but see §4.2 for the one genuine median-moving argument.

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities at the anchor (2026-08-15)

- Confirmed cases C = **4945**; confirmed deaths D = **2325**; recovered R = **1040**.
- Crude cumulative CFR = 2325 / 4945 = **0.4702**.
  [check: 4945 x 0.47 = 2324.15; 2325 − 2324.15 = 0.85; 0.85/4945 = 0.00017 -> 0.47017 ✓]
- Resolved outcomes = 2325 + 1040 = **3365**; confirmed cases with no recorded outcome = 4945 − 3365 =
  **1580** = 1580/4945 = **31.95%** [4945 x 0.3195 = 1579.9 ✓].
- No-outcome share over time: 38.25% (07-25) -> 35.98% (08-02) -> 34.81% (08-08) -> 1520/4566 = **33.29%**
  (08-11) [4566 − (2128+918) = 1520; 4566 x 0.3329 = 1520.0 ✓] -> **31.95%** (08-15). Falling steadily for six
  weeks = outcome recording is genuinely improving.

**Increments since the prior anchor (08-08 -> 08-15, 7 days):** cases **+736** (105.14/day), deaths **+409**
(58.43/day), recovered **+212** (30.29/day). [736/7 = 105.143 ✓; 409/7 = 58.429 ✓; 212/7 = 30.286 ✓]

**Daily increments in the new window** (deaths on 08-12/13/14 per the §1.1.2 reconstruction):

| date | Δ cases | Δ deaths | Δ recovered | Δd/Δc |
|---|---|---|---|---|
| 08-09 | +172 | +95 | +41 | 0.552 |
| 08-10 | +68 | +50 | +17 | 0.735 |
| 08-11 | +117 | +67 | +32 | 0.573 |
| 08-12 | +99 | +56 | — | 0.566 |
| 08-13 | +62 | +30 | — | 0.484 |
| 08-14 | +116 | +58 | — | 0.500 |
| 08-15 | +102 | +53 | +122 (4 d) | 0.520 |
| **sum** | **736** | **409** | **212** | **0.5557** |

[172+68+117+99+62+116+102 = 736 ✓; 95+50+67+56+30+58+53 = 409 ✓ — the reconstructed deaths sum exactly to the
independently-known 08-08 -> 08-15 total, a second corroboration of §1.1.2.]

### 3.1 Signal A — the epidemic re-accelerated **and** the apparent CFR stayed high (direction: reported < true for cases; this week's decisive signal)

Clean 7-day increments (windows chosen to start on/after 07-25 so the 07-22 dump is excluded):

| 7-day window | new confirmed cases | /day | new confirmed deaths | /day | incremental CFR |
|---|---|---|---|---|---|
| 07-25 -> 08-01 | 3748 − 3200 = **548** | 78.29 | 1657 − 1405 = **252** | 36.00 | 252/548 = **0.4599** |
| 08-01 -> 08-08 | 4209 − 3748 = **461** | 65.86 | 1916 − 1657 = **259** | 37.00 | 259/461 = **0.5618** |
| 08-08 -> 08-15 | 4945 − 4209 = **736** | 105.14 | 2325 − 1916 = **409** | 58.43 | 409/736 = **0.5557** |

[736/461 = 1.5965 -> cases **+59.7%** week-on-week; 409/259 = 1.5792 -> deaths **+57.9%**.
548 x 0.46 = 252.1 ✓; 461 x 0.5618 = 259.0 ✓; 736 x 0.5557 = 409.0 ✓.]

Smoothed 14 days 08-01 -> 08-15: cases **1197** (85.50/day), deaths **668** (47.71/day), ratio 668/1197 =
**0.5581** [1197 x 0.558 = 667.9 ✓].

**Last week's ambiguity is now resolved, and it resolved against ascertainment.** Last week reported cases fell
15.9% while deaths rose 2.8% and the 7-day apparent CFR jumped 0.460 -> 0.562; I called that one noisy window
and adopted 0.505. This week cases **rose 59.7%** and the apparent CFR **stayed at 0.556**, with the 14-day
figure at 0.558. That matters for a specific mechanical reason:

> With deaths lagging case reports by roughly a week, an incremental death:case ratio computed on a **growing**
> series is biased **downward** (the death numerator belongs to a smaller, earlier case cohort). Last week the
> series was shrinking, so 0.562 was biased *up* and deserved the discount I gave it. This week the series is
> growing 60% and the ratio is still 0.556 — so 0.556 is now a **lower bound**, not an inflated reading.

Removing the lag crudely: deaths in 08-08…08-15 (409) against cases in 08-02…08-09 (4381 − 3802 = **579**) gives
409/579 = **0.7064**. I do not adopt that (a 6-day shift on a 60%-growing series over-corrects), but it bounds
the direction unambiguously.

Two checks before I lean on it:
1. **Is the surge partly catch-up for the 08-05…08-07 publication hole?** Partly. The 08-08 row spans four days
   at 59.0 cases/day, below the 72 and 99 booked on 08-03 and 08-04, so it under-booked; +172 on 08-09 likely
   absorbs that deficit. Splitting at 08-09 to neutralise it: 08-04 -> 08-09 = 4381 − 3973 = **408** cases over
   5 days = **81.6/day** with 2011 − 1801 = **210** deaths = 42.0/day (ratio 0.5147); 08-09 -> 08-15 =
   4945 − 4381 = **564** cases over 6 days = **94.0/day** with 2325 − 2011 = **314** deaths = 52.33/day (ratio
   **0.5567**). So even after neutralising the catch-up, cases are up **15.2%** (94.0/81.6 = 1.152), deaths up
   **24.6%** (52.33/42.0 = 1.246), and the incremental CFR rose 0.515 -> 0.557. **Deaths are accelerating
   faster than cases.**
2. **Is alert inflow confirming the surge?** Unknown — the suspected-case channel is dark since 08-04 (§1.1.3).
   Last measured, 08-01…08-04 mean alert inflow was (227+275+301+270)/4 = 1073/4 = **268.25/day** against
   confirmations then running ~76/day. I cannot check whether alerts kept pace with a 60% case surge, and that
   is precisely the check that would distinguish "surveillance found more" from "the epidemic outran
   surveillance". This is handled as interval width, and is the single biggest reason DRC's case interval stays
   wide.

Net: reported cases and deaths both surged, but the **death:case ratio held at ~0.556 during growth**, i.e. the
register is becoming more severity-selected. Direction: reported < true, worsening for cases; magnitude: the
CFR-gap identity in §3.8 converts this into a ~4.5-point drop in r_c.

### 3.2 Signal B — count-harmonisation sweeps, now 24 days overdue (direction: reported < true; measured floor, death-weighted)

The 2026-07-22 event, re-checked from the CSV: baseline from the nine non-dump flanking days 07-18…07-21 and
07-23…07-27 = cases (77+79+50+63+68+102+125+62+98)/9 = 724/9 = **80.4/day**; deaths
(37+37+32+34+40+45+51+32+50)/9 = 358/9 = **39.8/day**. Excess booked on 07-22 = 369 − 80 = **289 cases** and
236 − 40 = **196 deaths**.

Two readings of its depth, both showing deaths deeper than cases:
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths ->
  deaths **18.97/11.40 = 1.66x** as deep proportionally.
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR 358/724 =
  **0.4945** -> the sweep was **1.37x** more death-heavy than the running series, and recovered rose only +13
  that day: a retrospective sweep of fatal/community material, not a general data migration.

**At the anchor it is 24 days since that sweep** (07-22 -> 07-31 = 9 d, + 15 = **24 d**) and no comparable step
has occurred: the largest single-day value in the new window is +172 (08-09), whose internal ratio (95/172 =
0.552) matches the running rate rather than a dump's 0.678, and whose recovered increment (+41) is far above the
+13 the 07-22 dump produced. So **this week's surge is not a sweep.** On the sweep cadence visible in the series
(05-28/29, 06-29/30, 07-06, 07-22 -> gaps 32, 7, 16 days, mean ≈ 18), a reconciliation is now clearly overdue.

Pro-rating the last inter-sweep interval (16 days, which released 11.40% of cases and 18.97% of deaths) to
24 days: 24/16 x 11.40% = **~17.1% of cases** and 24/16 x 18.97% = **~28.5% of deaths** currently
held-but-unprinted — up from ~12.1% / ~20.2% at 17 days last week, purely because more time has elapsed.

**Most of that is recoverable backfill, not permanent loss** — the 08-11 companion backfill run puts the
*permanent* residue at 0.040 (cases) / 0.072 (deaths). Signal B therefore enters here as (i) a hard floor ruling
out high reporting rates and (ii) proof that the gap is death-weighted, **not** as a median-setter. Its growth
from 17 to 24 days is a reason not to raise either median, and specifically not to lift r_d.

### 3.3 Signal C — the suspected-death channel, now dark for 35 days (direction: reported < true; deaths only; ambiguous magnitude, un-narrowable)

`national_cumulative_suspected_deaths` still stops at **2026-07-11, value 91** — **35 days stale** at the anchor
(was 28) — and the metadata lists it in `missing_columns` for N°90, N°91, N°92, N°93 and every earlier fallback.
The probable/unclassified-death indicator has simply stopped being published. Because the reported metric is
**confirmed** deaths only, probable Ebola deaths are structurally excluded from the numerator forever unless a
swab is obtained.

The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then 64, 49, 54, 35, …), so
despite its name it is a periodic count and admits two readings. Both re-computed from the CSV:

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths. As a share of same-day confirmed
deaths, all 11 July dates available: 41/452, 63/473, 67/492, 110/506, 23/521, 70/580, 92/600, 60/625, 81/648,
91/672, 91/702 = 0.0907, 0.1332, 0.1362, 0.2174, 0.0441, 0.1207, 0.1533, 0.0960, 0.1250, 0.1354, 0.1296.
Sum = **1.3816**; mean = 1.3816/11 = **0.1256**. If roughly half that pool is truly Ebola and never confirmed,
missed deaths ≈ 6.3% of confirmed -> r_d from this channel ≈ 1/1.063 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum = 41+63+67+110+23+70+92+60+81+91+91
= **789**, mean **71.7 per report**, against new confirmed deaths 07-01…07-11 of (702 − 438)/11 = **24.0/day**,
i.e. a flagged-death flow ~**3.0x** the confirmed-death flow. If only 8–15% of that flow is true Ebola never
confirmed: 5.7–10.8 missed/day against 24 confirmed/day -> r_d ≈ 24/29.7 = **0.808** down to 24/34.8 = **0.690**.

The two readings straddle **0.69–0.94**; midpoint ~**0.80**, where I centre this channel. With the indicator dark
for 35 days and confirmed-death flow now running at 58.4/day (2.4x the July rate on which this channel was
calibrated), there is no way to narrow it and a real risk it is now worse than 0.80. It remains the widest single
input to the deaths interval and keeps the low tail long.

### 3.4 Signal D — the observed confirmed-case CFR, de-lagged and re-derived

**De-lagged cohort CFRs** (cases reported by T vs deaths reported by T+6; under growth this is a *lower* bound
on the cohort's true confirmed-case CFR):

| cohort T | cases by T | deaths by T+6 | CFR |
|---|---|---|---|
| 07-12 | 1963 | 930 (07-18) | 930/1963 = **0.4738** [1963 x 0.4738 = 930.1 ✓] |
| 07-15 | 2124 | 1033 (07-21) | 1033/2124 = **0.4864** [2124 x 0.4864 = 1033.1 ✓] |
| 07-25 | 3200 | 1621 (07-31) | **0.5066** |
| 07-27 | 3360 | 1707 (08-02) | **0.5080** |
| 08-04 | 3973 | 2061 (08-10) | 2061/3973 = **0.5187** [3973 x 0.5187 = 2060.8 ✓] |
| 08-08 | 4209 | 2272 (08-14, reconstructed §1.1.2) | **0.5398** |
| 08-09 | 4381 | 2325 (08-15, direct read) | 2325/4381 = **0.5307** [4381 x 0.5307 = 2325.0 ✓] |

A clean, monotone rise of ~12% from 0.474 to ~0.53 over five weeks, with the last two entries agreeing to 1.7%
across two independent data paths.

**Outcome-resolution reading.** Last week's mature-cohort construction (07-12 cases vs recoveries at 27 days)
has broken down: recoveries by 08-15 (1040) now exceed that cohort's survivors, so it over-credits. Using the
first **post-dump** cohort instead, T = 07-22 (2905 cases): deaths by 07-28 interpolated between 07-27 (1487)
and 07-30 (1587) = 1487 + 100/3 = **1520.3**; recoveries by 08-15 (24 days later) = **1040**. Resolved =
**2560.3** = 88.1%; **unaccounted = 344.7 = 11.87%** [344.67/2905 = 0.11865 ✓]. Resolved-outcome CFR =
1520.3/2560.3 = **0.5938**; bounds if all unaccounted survived / died = 1520.3/2905 = **0.5234** /
1865/2905 = **0.6420**. (Pooled resolved-outcome CFR at the anchor, the known-biased-up estimator:
2325/3365 = **0.6909**, down from 1916/2744 = **0.6983** at 08-08 as recoveries mature — the bias is shrinking,
as expected.)

**Crude CFR is now climbing faster again.** 0.4490 (08-02) -> 0.4552 (08-08) = +0.0062/6 d = **0.00103/day**;
0.4552 -> 0.4661 (08-11, = 2128/4566 [4566 x 0.466 = 2127.8 ✓]) -> **0.4702** (08-15) = +0.0150/7 d =
**0.00214/day**. A **2.1x re-acceleration**, exactly what an incremental CFR of ~0.556 sitting far above a crude
of 0.470 must produce. Last week's "converging toward ~0.46–0.51" reading is superseded.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.550**, plausible range **[0.505, 0.610]**
> (0.5187/0.5307/0.5398 de-lagged cohorts; 0.5557/0.5581 increment readings, themselves lower bounds under
> growth; 0.5938 post-dump resolved-outcome reading; crude 0.4702 as a right-censored floor and 0.6420 as an
> extreme upper). Prior adopted 0.505 — this is a **+8.9%** move, driven by data, not method.

**Sub-signal for deaths, from the same arithmetic.** The **344.7 unaccounted outcomes (11.87%)** in the 07-22
cohort are lost-to-follow-up / abscondment / unrecorded outcomes among people who *are* counted as confirmed
cases. Any who died is a **missed confirmed death** — the one channel of death loss the repo lets me quantify
directly:

| share of the ~345 unaccounted who died | missed deaths | implied r_d within the register |
|---|---|---|
| 20% | 69 | 1520/1589 = **0.957** |
| 33% | 114 | 1520/1634 = **0.930** |
| 50% | 172 | 1520/1692 = **0.898** |

> **r_d given confirmation ("within-register death recording") ≈ 0.90–0.96, centre ~0.93** — essentially
> unchanged from last week's 0.93, on a different and cleaner (post-dump) cohort. Corroborated by the falling
> no-outcome share at the anchor (34.81% -> 33.29% -> 31.95%, §3.0).

### 3.5 Signal E — capacity: isolation beds per case at a new record low; queue channel dark (direction: net down)

- **Isolation capacity per case has collapsed further.** `suspected_cases_in_isolation`: 680 (07-06) -> 773
  (07-25) -> 707 (08-02) -> 595 (08-08) -> 704 (08-09) -> 716 (08-10) -> **570** (08-11, latest published).
  Beds per weekly confirmed case: 680/375 = **1.813** (07-06; 375 = 1708 − 1333) -> 595/461 = **1.291** (08-08)
  -> **570/593 = 0.961** (08-11; 593 = 4566 − 3973 cases in 08-04…08-11) [593 x 0.961 = 569.9 ✓].
  That is **−25.6%** in one week (0.961/1.291 = 0.7444) and **−47.0%** since 07-06 (0.961/1.813 = 0.5301).
  The stock fell while incidence rose 60%. A growing share of infections and deaths is being managed and
  occurring in the community, where confirmation of either is much less likely — and confirmation of a **death**
  requires an active post-mortem swab. This is the strongest capacity signal in the file and it pushes r *down*
  for both metrics, hardest on deaths.
- **The investigation queue channel is dark** (13393 at 08-04, 11 days stale, §1.1.3). Its last contemporaneous
  reading was 13393/3973 = **3.371** pending per confirmed case (08-04), continuing the improving drift
  4.49 -> 4.25 -> 3.75 -> 3.73 -> 3.37. Computing it against the anchor gives 13393/4945 = 2.708, but that is an
  **artefact** of a frozen numerator over a surging denominator and I do not treat it as evidence of further
  improvement. Last measured queue growth: 12010 (07-25) -> 14673 (08-05) = +2663/11 d = **+242/day**.
  Net effect: last week's "improving pipeline" brake on the downward move is **no longer verifiable**, which is
  why r_c moves down further this week than last.

### 3.6 Signal F — reporting-system state (direction: mildly up on regularity; widen on the mis-parse)

Publication regularity improved materially: seven consecutive daily rows and a direct sitrep read at the anchor,
versus three failed/corrupt days and a mirror-only anchor last week. That is a genuine positive and it is why
r_d does not fall further. Against it, three of seven days needed a column reconstruction (§1.1.2) and two
surveillance channels went dark (§1.1.3, §1.1.4). Extraction failures are a *pipeline* problem, not by itself an
ascertainment loss, so this is carried as interval width plus a small refusal to improve medians.

### 3.7 Signal G — not measurable in this repository (widen only, never shift)

`Grep` across `data/` for community-death share, unsafe/secure burial counts, abscondment or refusal counts,
M23 / insecure-zone coverage, lab turnaround and vaccination returns **0 matches in 0 files**. The task lists
these as signals; the repo contains no measurement of any of them. They are handled by widening intervals — they
all point the same way (more loss), which is why both DRC distributions carry a long low tail rather than a
symmetric band.

### 3.8 Combining for DRC

**Deaths.** Channels and their directions:

| channel | in-repo basis | implied factor |
|---|---|---|
| deaths of confirmed cases never recorded | 344.7/2905 unaccounted outcomes in the post-dump 07-22 cohort (§3.4) | r ≈ 0.90–0.96, centre **0.93** |
| deaths of people never confirmed as cases | suspected-death pool, both readings (§3.3) | r ≈ 0.69–0.94, centre **0.80** |
| harmonisation sweeps, 24 days overdue | ~28.5% death stock held-but-unprinted (§3.2) | floor; rules out high r_d |
| isolation beds/weekly case **0.961**, −25.6% in a week, −47.0% since 07-06, during a 60% case surge (§3.5) | rising community-death share | pushes down |
| suspected-death indicator dark **35 days** while confirmed-death flow is 2.4x its calibration period (§3.3) | weaker death channel, un-narrowable | pushes down / widen |
| deaths accelerating faster than cases (+24.6% vs +15.2% catch-up-neutralised); no-outcome share 34.81% -> 31.95%; 7 consecutive daily rows; direct sitrep read at anchor (§3.0, §3.1, §3.6) | deaths still being actively captured; outcome recording improving | pushes up |
| community-death share, unsafe burials, insecurity, M23 (§3.7) | **not in repo** | widen only |

Naive product of the two measurable centres: 0.93 x 0.80 = **0.744**. That double-counts, because part of the
suspected-death pool consists of already-confirmed cases' deaths; allowing for the overlap as in prior runs
(0.90 x 0.80 = 0.720 -> 0.770 after overlap credit) and then netting the improved publication regularity against
the capacity collapse, the 24-day-overdue sweep and the 35-day-dark indicator:

> **DRC deaths: r_d median 0.765; 50% [0.690, 0.830]; 90% [0.580, 0.905].**
> Factor: median **1.31**, 90% [1.10, 1.72]. (Prior: 0.780 — a −0.015 move, driven by isolation capacity per
> case falling 25.6% in a week during a 60% case surge, plus the sweep and suspected-death staleness; the
> within-register channel and restored daily publication are what keep the move small.)

**Cases, via the CFR-gap identity.** Every confirmed death is also a confirmed case, so with
D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.550** (§3.4) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:

- **Lower anchor (in-repo, small-n, labelled uncertain):** Uganda's fully-resolved cohort CFR = 2/20 =
  **0.100**, exact 90% CI **[0.018, 0.285]** (re-verified by hand in §4.1) — same virus, same outbreak,
  near-complete ascertainment, ETU-treated, but n = 20 and 75% imported/screen-detected.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.550**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

`p_true` must exceed the Uganda anchor (far worse access and later presentation in DRC) and fall below 0.550
(the DRC register is severity-selected, so the missing stratum is milder). **I move `p_true` up modestly this
week, 0.388 -> ~0.400**, because isolation beds per weekly case fell 47% since 07-06 (§3.5): more true
infections are going untreated, which genuinely raises the true CFR among infections. That move is deliberately
smaller than the move in `CFR_obs` (+3.1% vs +8.9%), because a severity-selected register's apparent CFR should
rise faster than the population CFR when ascertainment narrows.

Sensitivity, holding r_d = 0.765 and CFR_obs = 0.550:

| p_true | r_c/r_d = p_true/0.550 | r_c | factor |
|---|---|---|---|
| 0.30 | 0.5455 | 0.417 | 2.40 |
| 0.35 | 0.6364 | 0.487 | 2.05 |
| **0.399** | **0.7255** | **0.555** | **1.80** |
| 0.45 | 0.8182 | 0.626 | 1.60 |
| 0.50 | 0.9091 | 0.695 | 1.44 |
| 0.550 | 1.0000 | 0.765 | 1.31 |

Adopted median **r_c = 0.555**, which by the identity implies
p_true = 0.550 x (0.555/0.765) = 0.550 x 0.72549 = **0.3990** [0.5 x 0.72549 = 0.362745;
0.05 x 0.72549 = 0.036275; sum 0.399020 ✓] — a care/access multiplier of 0.399/0.100 = **3.99x** over Uganda's
observed CFR (was 3.88x), and 0.399/0.550 = **0.725** of DRC's own confirmed-case CFR (was 0.769). Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: r_c median 0.555; 50% [0.460, 0.645]; 90% [0.340, 0.760].**
> Factor: median **1.80**, 90% [1.32, 2.94]. (Prior: 0.600; moved down on §3.1 + §3.4 + §3.5.)

**Independent joint-accounting check (does the pair hang together mechanistically?).** Write true deaths =
confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among never-confirmed cases,
p_m x M_c), where M_c = C_rep(1/r_c − 1):

- **At the medians:** M_c = 4945(1/0.555 − 1) = 4945 x 0.801802 = **3965** missed cases [C_true = 4945/0.555 =
  **8910**; 0.555 x 8910 = 4945.05 ✓]. D_true = 2325/0.765 = **3039** [0.765 x 3039 = 2324.8 ✓], so missed
  deaths = 714. With r_d|confirmed = 0.93 (§3.4), U = 2325(1/0.93 − 1) = 2325 x 0.0752688 = **175**, leaving
  714 − 175 = 539 deaths among 3965 missed cases -> **p_m = 539/3965 = 0.136**. A ~13.6% fatality among a
  never-detected stratum (mostly mild survivors plus a minority of unswabbed community deaths) is coherent, and
  sits just above Uganda's observed 0.100 in a treated cohort.
- **At the pessimistic tail** (r_c 0.340, r_d 0.580): M_c = 4945(1/0.34 − 1) = **9599**; D_true = 2325/0.580 =
  **4009**, missed deaths 1684; with r_d|conf = 0.90, U = 2325 x 0.11111 = 258, leaving 1426/9599 ->
  p_m = **0.149**. Still coherent.
- **At the optimistic tail** (r_c 0.760, r_d 0.905): M_c = 4945(1/0.760 − 1) = **1562**; D_true = 2325/0.905 =
  **2569**, missed deaths 244; this requires r_d|conf ≈ 0.96 (U = 2325 x 0.0416667 = 97), leaving 147/1562 ->
  p_m = **0.094** — marginally *below* Uganda's treated-cohort 0.100, i.e. the optimistic tail is only reachable
  under conditions the in-repo benchmark barely permits. Correctly makes that the tight tail.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 3039/8910 = **0.3411** (crude, still
  right-censored); multiplied by the censoring ratio CFR_obs/crude = 0.550/0.4702 = **1.1697** gives
  0.3411 x 1.1697 = **0.3990** = the adopted p_true ✓. The corrected totals and the CFR-gap identity are
  mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 3965 missed cases against the last
  published queue of 13393 (08-04) = **29.6%**; projecting the measured +242/day for the 11 stale days
  (13393 + 2662 = 16055) gives **24.7%**. At the 5th percentile (r_c 0.340) it would be 9599/16055 = **59.8%**
  of the queue; at the 95th (r_c 0.760), 1562/16055 = **9.7%**. A quarter of a pool under active investigation
  being genuine unconfirmed Ebola is plausible; 60% is a stretch, which is why lo90 is set at 0.340 and not
  lower. The largest group of missed cases — mild infections that never generate an alert — never enters the
  pool at all, which is what makes the median feasible.

**Why cases are worse ascertained than deaths in DRC.** The missing cases are overwhelmingly mild-to-moderate
infections that never seek care, never generate an alert, and survive — invisible by construction. A death
produces a body, a burial and, in this response, frequently a post-mortem swab; the 07-22 sweep recovering 196
deaths retrospectively (batch CFR 0.678, 1.37x the running rate; depth 18.97% vs 11.40%) is direct in-repo proof
that missed deaths are actively hunted and recovered, while missed mild cases are not. This week the gap widened
further: r_d − r_c = **0.210** (was 0.180), and the implied ratio r_d/r_c = CFR_obs/p_true = 0.550/0.399 =
**1.378** (was 0.505/0.388 = 1.301).

### 3.9 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 4945 / 0.555 = **~8910** (90%: 4945/0.760 = **6507** to 4945/0.340 = **14544**)
- Deaths: 2325 / 0.765 = **~3039** (90%: 2325/0.905 = **2569** to 2325/0.580 = **4009**)
- Implied crude (still right-censored) true CFR = 3039/8910 = **0.3411**; de-censored x1.1697 = **0.399** =
  `p_true` ✓ (§3.8).

---

## 4. Uganda — signals, arithmetic, and combination

### 4.1 The high-ascertainment cohort, and its CFR (also DRC's lower anchor)

At the 2026-07-28 anchor: 20 confirmed cases, 2 deaths, 18 recoveries -> 2 + 18 = 20, i.e. **100% of case
outcomes resolved**; `current_admissions` = 0; `active_contacts_under_follow_up` = 0.

> Uganda cohort CFR = 2 / 20 = **0.100**

Exact binomial 90% interval, re-computed by hand this run:
- Lower: solve P(X ≥ 2 | n = 20, p) = 0.05. At p = 0.018: ln(0.982) ≈ −(0.018 + 0.000162 + 0.0000019) =
  **−0.0181639**; x20 = −0.3632788; (0.982)^20 = e^(−0.3632788) = 0.697676 x 0.996727 = **0.695393**;
  (0.982)^19 = 0.695393/0.982 = **0.708139**; P(0)+P(1) = 0.695393 + 20(0.018)(0.708139) =
  0.695393 + 0.254930 = 0.950323 -> P(X ≥ 2) = **0.0497**. **p_lo ≈ 0.018.**
- Upper: solve P(X ≤ 2 | n = 20, p) = 0.05. At p = 0.284: ln(0.716) = −0.356675 + 0.022600 = **−0.334075**;
  q^20 = e^(−6.68150) = **0.0012539**, q^19 = **0.00175125**, q^18 = **0.00244588**;
  P(0) = 0.0012539, P(1) = 20(0.284)(0.00175125) = 0.0099471,
  P(2) = 190(0.080656)(0.00244588) = 0.0374820; sum = **0.048683** -> just under 0.05, so **p_hi ≈ 0.285.**

> **Benchmark label: CFR 0.100, exact 90% CI [0.018, 0.285] — derived inside this repo from
> `data/processed/uganda/numerical_data_uganda_numerical_values.csv`; n = 20, 75% imported/screen-detected,
> ETU-treated. Highly uncertain; used only as a *floor* for DRC's `p_true`, never as an estimate of it.**

Supporting statistical argument used in §3.8: a well-ascertained treated BDBV cohort of 20 with 2 deaths is hard
to reconcile with a very high true CFR — P(X ≤ 2 | n = 20, p = 0.5) = (1+20+190)/2^20 = 211/1048576 =
**0.00020**; at p = 0.3, 0.000798 + 0.006839 + 0.027846 = **0.0355**; at p = 0.2,
0.011529 + 0.057646 + 0.136909 = **0.206**. So p ≈ 0.2 is consistent with Uganda's data and p ≥ ~0.3 is not,
while DRC's `p_true` must far exceed 0.10 because care and access differ enormously. That is why `p_true` = 0.399
is placed between the anchors rather than at either one.

### 4.2 Uganda case-ascertainment signals (all from the frozen 07-28 panel)

| signal | value (arithmetic) | direction |
|---|---|---|
| contact follow-up completion | 821/831 = **98.797%**; 831 − 821 − 0 active = **10 contacts (1.203%)** never completed 21 days and, with 0 active, permanently unresolved | tiny gap down |
| active contacts remaining | **0** — no open chains at the anchor | supports high r |
| alert verification | 594/604 = **98.344%**; 10 alerts (1.656%) never verified | tiny gap down |
| testing intensity | 2482/20 = **124.1 persons tested per confirmed case** (against DRC's 3.371 *pending* investigations per confirmed case at its last contemporaneous reading) | strongly supports high r |
| outcome completeness | 18 + 2 = 20 = **100%** resolved; 0 admissions | supports high r |
| case-free interval | last new case 2026-06-21 -> anchor 2026-07-28 = **37 consecutive observed zero days**. **Unchanged for a third week — no new days observed** | supports high r, but no *new* support |
| imported share | 15/20 = **75%** imported, 5/20 = 25% local; local-per-import = 5/15 = **0.333** | pushes r down: screening is fever/severity-biased, so *mild* importations from a ~56%-ascertained DRC epidemic are the likeliest misses |
| **importation pressure, now materially higher** | DRC confirmed incidence has risen from **78.29/day** in the week ending 08-01 (the last week before Uganda's panel went dark) to **105.14/day** in 08-08…08-15 = **+34.3%** (105.14/78.29 = 1.343), across a border with 5465 recorded screenings | pushes r down — **the one median-moving new signal for Uganda** |
| dashboard frozen **21 days** | all 16 fields identical 07-21 vs 07-28; no new snapshot for three runs; `dashboard_updated_relative` 7 -> 10 -> **21 days ago** with `as_of` stuck at 07-28 | no new confirmation of ascertainment -> widen (§4.4) |

Combination: near-complete contact follow-up, ~124 tests per case, full outcome resolution and 37 case-free days
still put Uganda far above DRC. The residual permanent gap is (i) the 1.203% follow-up / 1.656% alert shortfall,
(ii) mild community infections outside listed chains, and (iii) unascertained mild importations across a border
now facing 34% more upstream incidence than when the panel was last verified. Order of magnitude: **~3 missed
cases on top of 20** (20/23 = 0.870, 20/24 = 0.833).

The importation-pressure signal and the 21-day dark panel compound: an *undetected* importation is more likely
to stay undetected while the surveillance panel is dark, and there is now 34% more upstream material to import.
That justifies a small downward move in the median, not merely wider intervals:

> **Uganda cases: r_c median 0.860; 50% [0.775, 0.915]; 90% [0.620, 0.960].**
> Factor: median **1.16**, 90% [1.04, 1.61]. (Prior: 0.870 — a −0.010 move on rising DRC incidence plus 21-day
> panel darkness; intervals widened again. No 1.000 reported.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder,
self-resolving one, so death ascertainment must sit **above** case ascertainment. Positives: 604 alerts worked
at 98.344% verification; both known deaths captured; 100% outcome resolution; 0 pending admissions, hence no
pending-death pipeline at all. Negatives: with only 2 deaths the estimate is coarse and integer-grained — one
unascertained community death among an unascertained importation would take r_d to 2/3 = **0.667** — and the
frozen dashboard leaves 21 days unverified against a 34%-larger upstream epidemic.

Probability-weighted: the modal outcome is that no death was missed (r_d = 1); assigning ~27% to "one death
missed" (r_d = 0.667), up from 25% last week on the higher importation pressure, gives
0.73(1.000) + 0.27(0.667) = 0.730 + 0.180 = **0.910**. Declining to report perfect ascertainment:

> **Uganda deaths: r_d median 0.910; 50% [0.840, 0.955]; 90% [0.715, 0.980].**
> Factor: median **1.10**, 90% [1.02, 1.40]. (Prior: 0.920; −0.010 on the same reasoning, intervals widened.)

### 4.4 Anchor staleness / frozen dashboard

The 07-28 snapshot repeats 07-21 in all 16 fields, including strictly-increasing quantities
(`total_persons_tested`, `travellers_screened`), no new snapshot has arrived in three runs, `case_series_rows` is
still 66, and `dashboard_updated_relative` has moved 7 -> 10 -> 21 days without the as-of date advancing. So the
anchor is **21** days before `forecast_date` and carries no new information. A case occurring since would be a
*count* change rather than an ascertainment change, but the freeze means the ascertainment machinery (0 active
contacts, 124.1 tests/case) is unverified for three weeks. This is why Uganda's 90% interval for cases runs down
to **0.620** despite excellent measured indicators.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.860 = **~23.3** (90%: 20/0.960 = **20.8** to 20/0.620 = **32.3**)
- Deaths: 2 / 0.910 = **~2.20** (90%: 2/0.980 = **2.04** to 2/0.715 = **2.80**)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC far worse than Uganda on both metrics.** DRC: isolation beds per weekly case at a record-low **0.961**
   (−47.0% since 07-06) during a **+59.7%** case surge, a sweep **24 days** overdue against an ~18-day cadence,
   11.87% of a post-dump cohort with no recorded outcome, the suspected-death indicator dark **35 days**, the
   alert-inflow and queue channels dark **11 days**, and three of seven daily rows requiring a column
   reconstruction. Uganda: **124.1** tests per confirmed case, 98.797% contact follow-up completion, 0 active
   contacts, 100% outcome resolution, 37 case-free days.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors who generate no
   alert; missing deaths generate a body and often a post-mortem swab. In-repo proof: the 07-22 sweep was
   **1.66x** deeper in deaths than in cases proportionally (18.97% vs 11.40% of pre-event totals) and had an
   internal CFR of 0.678 vs the running 0.4945 — the system retrospectively recovers missed deaths, not missed
   mild cases.
3. **The metric gap widened again in DRC** (r_d − r_c = 0.210, was 0.180), because the apparent confirmed-case
   CFR held at ~0.556 *while incidence grew 60%* — and under growth that ratio is biased downward, so the true
   severity selection is stronger still. Uganda's gap stays narrow (0.050) because its mild stratum sits largely
   inside traced chains with 124.1 tests per case.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured), not backfill. The 08-11 companion backfill run's
  `still_unreported_fraction` at +4 weeks — DRC cases **0.040**, deaths **0.072**; Uganda cases **0.022**,
  deaths **0.028** — is the only bridge between the two, and even it is an upper-bounded bridge.
- Signal B measures the **total current** gap (~17.1% of cases, ~28.5% of deaths held-but-unprinted), most of
  which is recoverable. It therefore acts as a **floor** on the permanent undercount, never as the estimate.
- Nothing here is a forecast of counts, of the epidemic regime (the +59.7% case surge in §3.1 is discussed only
  as evidence about *ascertainment*, not as a turning-point or trajectory claim), or of cross-border spillover.

---

## 7. What changed versus the 2026-08-11 prior, and why

| quantity | prior (anchor 08-08 / 07-28) | this run (anchor 08-15 / 07-28) | dominant reason |
|---|---|---|---|
| DRC anchor | 08-08, mirror-only, 4209 / 1916 | **08-15, direct sitrep N°93, 4945 / 2325** | Better corroborated anchor; 7 consecutive daily rows |
| DRC `CFR_obs` | 0.505 | **0.550** | Last week's ambiguity resolved *against* ascertainment: the apparent CFR held at 0.556 (7-day) / 0.558 (14-day) while cases grew **+59.7%**, and on a growing series that ratio is biased **down**. De-lagged cohorts rose 0.474 -> 0.519 -> 0.531/0.540; crude-CFR climb **re-accelerated 2.1x** (0.00103 -> 0.00214/day) |
| DRC cases r_c | 0.600 (factor 1.67) | **0.555 (1.80)** | Identity r_c = r_d·p_true/CFR_obs with CFR_obs +8.9% and p_true only +3.1% (0.388 -> 0.399, raised for the isolation-capacity collapse). Also: last week's brake — an improving investigation queue — is **no longer observable** (channel dark 11 days) |
| DRC deaths r_d | 0.780 (1.28) | **0.765 (1.31)** | Isolation beds per weekly case **1.291 -> 0.961** (−25.6% in a week, −47.0% since 07-06) during a 60% surge; sweep 17 -> **24** days overdue; suspected-death indicator 28 -> **35** days dark. Offset (which is why the move is only −0.015) by restored daily publication, a direct-read anchor, no-outcome share 34.81% -> 31.95%, and the within-register channel holding at ~0.93 on a cleaner post-dump cohort |
| DRC intervals | cases 90% [0.360, 0.805]; deaths [0.600, 0.910] | **cases [0.340, 0.760]; deaths [0.580, 0.905]** | Shifted down with the medians; low tail for cases held at 0.340 (not lower) by the queue-feasibility check in §3.8 |
| Uganda cases r_c | 0.870 (1.15) | **0.860 (1.16)** | **No new Uganda data for a third week** (same 2 snapshot rows, 66 case rows, as-of 07-28, now 21 days stale). Small downward move justified by a *DRC-side* fact: upstream incidence **+34.3%** (78.29 -> 105.14/day) since the panel was last verified, raising undetected-importation risk while the panel is dark |
| Uganda deaths r_d | 0.920 (1.09) | **0.910 (1.10)** | Same; "one missed death" weight 25% -> 27% |

Method discipline: the method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check + queue
feasibility) is **unchanged** from the last two runs, so the three runs are directly comparable. Every move this
week is a **data** move. The one new methodological point is the growth-direction argument in §3.1 (an
incremental death:case ratio is biased down under growth and up under decline), which is what allows this run to
treat 0.556 as a floor where last week's 0.562 was discounted.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty.** It is not measurable in-repo; it is interpolated
   between two in-repo anchors (Uganda 0.100 [0.018, 0.285] and DRC's own confirmed-case CFR 0.550).
   Everything in the DRC case row scales with it: p_true = 0.30 -> factor 2.40; p_true = 0.50 -> factor 1.44.
   The implied 90% band on p_true from my paired tails is 0.550 x (0.340/0.580) = **0.322** to
   0.550 x (0.760/0.905) = **0.462**; its lower edge sits above the Uganda benchmark's upper CI bound (0.285),
   so the two in-repo anchors are contiguous but not overlapping — the same mild tension flagged last week, now
   slightly wider.
2. **Is this week's surge real, catch-up, or better case-finding?** All three would raise reported cases, and
   they have opposite implications for r_c. Catch-up-neutralised, cases still rose 15.2% and deaths 24.6%
   (§3.1 check 1), and the incremental CFR rose with them, which is what pins the interpretation to severity
   selection rather than improved case-finding. But **the check that would settle it — whether alert inflow kept
   pace — is unavailable**, because the suspected-case channel is dark since 08-04. If case-finding genuinely
   improved, r_c is nearer 0.65; if surveillance was outrun, nearer 0.46.
3. **Three of seven daily death values are reconstructed** (§1.1.2). The reconstruction is corroborated
   (monotonicity, increment ratios on the running CFR, exact summation to the 08-08 -> 08-15 total, and a
   1.7%-apart cross-check between a reconstructed and a clean de-lagged cohort), and the anchor itself does not
   depend on it. But if the true 08-12/13/14 deaths differ, the intra-week texture changes.
4. **`CFR_obs` carries roughly ±10%** (0.505 / 0.550 / 0.610). Sensitivity, holding r_d = 0.765 and
   p_true = 0.399: CFR_obs = 0.505 -> r_c = 0.765 x 0.399/0.505 = **0.604** (factor 1.65);
   CFR_obs = 0.610 -> r_c = 0.30524/0.610 = **0.500** (factor 2.00).
5. **Two surveillance channels are dark.** Alert inflow and the investigation queue stop at 08-04 (11 days);
   suspected deaths stop at 07-11 (35 days). Last week both the "queue improving" brake on r_c and the
   suspected-death sizing for r_d were live measurements; this week they are extrapolations. This is the single
   largest reason the DRC intervals did not narrow despite a better-corroborated anchor.
6. **The recovery-lag assumption has broken down and was replaced.** Recoveries by 08-15 (1040) exceed the
   07-12 cohort's survivors, so last week's mature-cohort construction over-credits. I switched to the post-dump
   07-22 cohort at 24 days' recovery maturity (11.87% unaccounted). No line list, onset dates or discharge dates
   exist in this repo, so all cohort constructions remain approximations.
7. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r_d ≈ 0.94
   from that channel; flow reading -> 0.69–0.81. It is the widest single input to the deaths interval, it has not
   been published for 35 days, and the confirmed-death flow it was calibrated against (24.0/day in early July)
   has since risen 2.4x to 58.4/day.
8. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, insecure/M23
   zone coverage, or lab turnaround.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening
   intervals, not by shifting medians. This remains the largest structural data gap for the deaths rows.
9. **A sweep is 24 days overdue.** If INSP books a large reconciliation batch in the next days, ~17% of cases and
   ~29% of deaths currently unprinted would move from "missing" to "reported" — backfill, not a change in the
   permanent undercount, but it would make both my medians look conservative against the then-current printed
   totals.
10. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths into
    the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.90.
11. **Uganda is coarse, stale and possibly moot.** n = 20 with 2 deaths makes the death row integer-grained; the
    dashboard has not changed a field in at least 21 days; and 37+ consecutive zero-case days with all contacts
    closed mean Uganda may already have met an end-of-outbreak criterion (2 x the in-repo 21-day follow-up
    period from 2026-06-21 lands on 2026-08-02), in which case the whole Uganda block is retrospective rather
    than wrong. Nothing in the repo confirms a declaration.
12. **Permanent vs recoverable split is not directly observable.** The 07-22 sweep proves material moves from
    "missing" to "reported"; the 08-11 companion backfill run puts the *permanent* residue of one week's cohort
    at 0.040 (DRC cases) / 0.072 (DRC deaths). My medians reflect only the never-captured residual, so they are
    bounded above by the total current gap, of which backfill is the other part.

---

## 9. Self-check performed

- Every row: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. **Pass**
  (min reporting_rate 0.340, max 0.980; min factor 1.02; max underreporting_rate 0.660).
- Coherence per (country, metric) at the median and all four bounds — `underreporting_rate = 1 −
  reporting_rate` exactly, and `underreporting_factor = 1/reporting_rate` to 2 dp, with tails inverted (the
  upper tail of `reporting_rate` is the lower tail of the other two):
  - DRC cases: 1/0.760 = 1.31579 -> **1.32**; 1/0.645 = 1.55039 -> **1.55**; 1/0.555 = 1.80180 -> **1.80**;
    1/0.460 = 2.17391 -> **2.17**; 1/0.340 = 2.94118 -> **2.94**. Rates: 1−0.760 = 0.240; 1−0.645 = 0.355;
    1−0.555 = 0.445; 1−0.460 = 0.540; 1−0.340 = 0.660 ✓
  - DRC deaths: 1/0.905 = 1.10497 -> **1.10**; 1/0.830 = 1.20482 -> **1.20**; 1/0.765 = 1.30719 -> **1.31**;
    1/0.690 = 1.44928 -> **1.45**; 1/0.580 = 1.72414 -> **1.72**. Rates: 0.095 / 0.170 / 0.235 / 0.310 / 0.420 ✓
  - Uganda cases: 1/0.960 = 1.04167 -> **1.04**; 1/0.915 = 1.09290 -> **1.09**; 1/0.860 = 1.16279 -> **1.16**;
    1/0.775 = 1.29032 -> **1.29**; 1/0.620 = 1.61290 -> **1.61**. Rates: 0.040 / 0.085 / 0.140 / 0.225 / 0.380 ✓
  - Uganda deaths: 1/0.980 = 1.02041 -> **1.02**; 1/0.955 = 1.04712 -> **1.05**; 1/0.910 = 1.09890 -> **1.10**;
    1/0.840 = 1.19048 -> **1.19**; 1/0.715 = 1.39860 -> **1.40**. Rates: 0.020 / 0.045 / 0.090 / 0.160 / 0.285 ✓
  **Pass.**
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 12 rows. **Pass.**
- 6 rows per country (3 quantities x 2 metrics), 12 data rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; **no** `horizon` or
  `days_from_anchor` column; rates to 3 dp, factors to 2 dp. **Pass.**
- No `reporting_rate` = 1.000 anywhere; per-country and per-metric differences justified in §5. **Pass.**
- Country-specific anchors carried per row (DRC 2026-08-15, Uganda 2026-07-28); countries and metrics never
  merged. **Pass.**
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, or the two in-repo reasoning files. No external or remembered
  number is used; the only benchmark applied is derived in-repo and labelled in §4.1. **Pass.**
