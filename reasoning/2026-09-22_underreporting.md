# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-09-22 (from run context — no clock available)
**Type:** present-state nowcast of the **permanent** undercount — confirmed cases and confirmed deaths that are
never captured in the reported series. Keyed to `anchor_date`. Explicitly **not** a +1..+4-week forecast of
counts, regime or spillover, and **not** late-reporting backfill (material that will eventually appear).
Where a signal mixes the two, I say so and carry only the never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-09-22.csv` (12 data rows = 2 countries x 2 metrics x 3 quantities)
**Prior companion:** `reasoning/2026-09-15_underreporting.md` — used as a **prior, not copied**; every number
below is re-derived from the data files. §7 states what moved and why.

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected-in-isolation, suspected-under-investigation; 2026-05-14 -> **2026-09-18** (120 dated rows; 6 new rows 09-13…09-18) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date` **2026-09-16** for all four core indicators: cases **7475**, deaths **3605**, recovered **1798**, isolation **905**. `insp_fallback` = sitrep **N°127 of 18-09-2026** (cases **7614**, deaths **3676**, `grid_indicators_found` = cases + deaths only); gap fallbacks add sitrep **N°126 of 17-09-2026** (cases **7541**, deaths **3639**, recovered "**7**") and **N°123 of 14-09-2026** (7345 / 3545 / rec 1753 / iso 938). Suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `github_parser_conflicts` gains **two** new entries (09-13, 09-15), both `national_cumulative_recovered_cases`, both `github_retained` |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28** only (still no third row). **All 16 fields on the 07-28 row are byte-identical to the last four weeks**, including `total_persons_tested` = 3525. Both rows: 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows, unchanged for an **eighth** week); last new case 2026-06-21; every row 06-22…07-28 reads `0,20` |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "**Updated 56 days ago**" (was 49), `case_series_end` 2026-07-28, `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` 20, `latest_total_persons_tested` **3525** (unchanged) |
| `data/processed/outdated_INSP_reports.csv` | Still exactly **3** superseded sitrep PDFs, newest `moved_at` 2026-07-28 -> **no republication event in 56 days**; used qualitatively only |
| `reasoning/2026-09-15_underreporting.md` | Prior (DRC r_c 0.590 / r_d 0.810; Uganda 0.870 / 0.920), its `CFR_obs` = 0.522, its `p_true` = 0.3802, its r_A method (stationary no-outcome-share test), its r_B suspected-death readings, its Uganda binomial benchmark, its 07-22 sweep sizing, and its stated uncertainty #2 ("**if the CFR starts rising next week, r_c should fall; if it stays flat, the hold is vindicated**") — which this run can test, with a third outcome the prior did not enumerate: the CFR **fell** (§3.1, §3.4) |

### 1.1 Data-quality events this week — core metrics clean for 29 straight days; a recurring parser defect

**The two metrics I estimate are complete on every one of the 6 new days.** Rows 09-13…09-18 all carry
`national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths`, monotone throughout, with **no
reconstruction needed anywhere**. Counting back to 08-21 that is **29 consecutive calendar days** (08-21…08-31 =
11 days, 09-01…09-18 = 18 days, 11 + 18 = 29 ✓) with both core metrics published.

**The "recovered = 7" parse defect is now confirmed as a recurring bug, not a one-off.** It appeared last week on
sitrep N°121 (09-12); this week it appears on **N°122 (09-13), N°124 (09-15) and N°126 (09-17)** — four sitreps in
six days. The combiner handled it correctly every time:
- On **09-13 and 09-15** the mirror had a value, so `github_parser_conflicts` records the conflict and resolves
  `github_retained` (recovered 1726 and 1776 kept over the parser's "7").
- On **09-17** the mirror had not yet reached that date, so the value was **quarantined**: the CSV row reads
  `DRC,2026-09-17,7541,3639,,,,,`.
- **09-18** (N°127) carries cases + deaths only (`grid_indicators_found` = 2 fields), so recovered is absent
  rather than corrupt.

So: **4/6 new days complete on all four core indicators** (09-13…09-16), 2/6 on two (09-17, 09-18). The defect is
confined to *recovered*; cases and deaths have never once been in conflict between the two channels.

**Dark channels, now darker still.**
- `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation`: `latest_date`
  **2026-08-04** (270 and 13393). 08-04 -> 09-18 = **45 days** stale (08-04 -> 08-31 = 27 d, + 18 = 45; was 39).
  Alert inflow and queue depth carry no new information for a **seventh** consecutive week.
- `national_cumulative_suspected_deaths`: last value **91 on 2026-07-11**. 07-11 -> 07-31 = 20 d; + August 31 d
  = 51; + 09-01…09-18 = 18 d -> total **69 days** stale (was 63), and in `missing_columns` for every fallback
  since.
- No value revisions this week: every previously published figure 08-21…09-16 reads identically to last run
  (including the 08-25 deaths value **2744** adopted under the authority rule, §1.2).

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs (`INRB-UMIE/BDBV2026-Data`) and a direct parse of the INSP sitrep PDF grid. **Both are
the same national source; the "conflicts" are parser-vs-mirror rendering disputes, not WHO/MoH-vs-aggregator
authority disputes.** The metadata records every same-date conflict and its resolution. Two standing resolutions,
re-checked and adopted unchanged:

- On the large majority of conflict dates the **mirror is retained** (`resolution: github_retained`), and
  inspection shows why — the parser values there are obviously corrupt (05-28 recovered `1000001`, 05-29 deaths
  `2026`, 06-10 cases `1`, and now the "7" recovered defect on 09-13 / 09-15).
- On exactly **two** dates the resolution is `parser_preferred_override`, i.e. the **direct national sitrep read
  wins over the mirror** — `2026-08-08` (cases 4209 -> **4294**, deaths 1916 -> **1960**; sitrep N°86) and
  `2026-08-25` (deaths 2755 -> **2744**; sitrep N°103). Neither is disturbed this week.

**At this week's anchor the two channels do not conflict on the estimated metrics; they are staggered.** The
mirror's `latest_date` is 09-16 (all four indicators) and 09-17 / 09-18 come only from the direct sitrep parse
(N°126, N°127). The overlap is clean and monotone: 7475 -> 7541 -> 7614 (+66, +73) and 3605 -> 3639 -> 3676
(+34, +37), squarely inside the recent daily range (§3.0). **National-MoH sitrep over aggregator is the rule
applied at the anchor for cases and deaths, and the mirror corroborates it through 09-16.** The one field where
the sitrep parse is demonstrably wrong (recovered "7") is exactly the field that was overridden or dropped.
Uganda has a single national-MoH dashboard source; its snapshot CSV, case series and metadata agree exactly (20
cases, 2 deaths, 3525 tested, as-of 2026-07-28).

### 1.3 Benchmark availability — stated plainly

There is **no external expected-BDBV-CFR band anywhere in this repository.** `Grep` over `data/` for
`burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|probable|CFR|case.fatality`
(case-insensitive) returns **0 matches across 0 files**, re-run this week with the same pattern as last week.
The only CFR benchmark applied below is derived **inside the repo** — Uganda's fully-resolved cohort CFR of 2/20
(§4.1) — and it is labelled and treated as highly uncertain (n = 20). **No remembered or outside number is used
anywhere in this file.**

### 1.4 Calendar check

`dashboard_as_of_text` = "Tuesday, 28 July 2026" fixes 07-28 = Tuesday; 2026 is not a leap year, so
day-of-year(07-28) = 31+28+31+30+31+30+28 = **209** and day-of-year(09-22) = 31+28+31+30+31+30+31+31+22 =
**265**; 265 − 209 = **56**; 56 mod 7 = **0** -> **Tuesday**, the same weekday cadence as all nine runs
(07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22). Independently corroborated by
`dashboard_updated_relative` = "Updated 56 days ago" (07-28 + 56 = 2026-09-22 exactly, i.e. the scrape ran on
`forecast_date`). Nothing in this nowcast depends on day-of-week, since there are no horizons.

---

## 2. Frame

### 2.1 Countries in / out

**Included — DRC.** Large and active transmission: 8 confirmed cases on 2026-05-14 -> **7614** on 2026-09-18;
**+414** confirmed cases and **+201** confirmed deaths in the 6 days since the prior anchor (09-12).

**Included — Uganda, with the same standing caveat.** `local_cases` = 5 alongside `imported_cases` = 15, i.e.
documented in-country onward transmission, so this is **not** a single-imported / recovered / medevac-only
situation and is not excludable on that ground. But Uganda's own transmission is, on the data, **over or
dormant**: `new_confirmed_cases` = 0 on every one of the **37** consecutive observed days 2026-06-22 ->
2026-07-28 (06-22…06-30 = 9 days, 07-01…07-28 = 28 days, 9 + 28 = 37 ✓), `active_contacts_under_follow_up` = 0,
`current_admissions` = 0, all outcomes resolved (18 + 2 = 20). For an **eighth** consecutive week the case
series received no new days. The Uganda rows are therefore a **retrospective ascertainment statement about the
cumulative 20 cases / 2 deaths as of 2026-07-28**, not a statement about an ongoing epidemic.

**Excluded.** None on the medevac/imported rule: no third country appears anywhere in `data/processed/`
(confirmed by `Glob` — four CSVs plus two metadata JSONs, DRC and Uganda only), so there is no imported-only or
medevac-only jurisdiction in the repo to drop. Uganda's 15 imported cases sit *inside* an included country
alongside 5 locally acquired ones; they are not a separate excludable jurisdiction. Stated explicitly as
instructed.

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-09-18** — newest reliable counts in the repo: **7614 confirmed cases, 3676
  confirmed deaths** (INSP sitrep **N°127**, `insp_fallback` in the metadata, and the last row of the CSV).
  **Four** days before `forecast_date`. Monotone and smooth from the mirror-corroborated 09-16 (7475 / 3605),
  with daily increments (+66, +73 cases; +34, +37 deaths) inside the recent range, so no reconstruction and no
  quarantine is needed for either reported metric. *Recovered and isolation are only current to 2026-09-16*
  (**1798** and **905**, the mirror `latest_value`s); every diagnostic that needs them is computed at 09-16 and
  labelled as such (§3.0, §3.4, §3.5).
- **Uganda: `anchor_date` = 2026-07-28** — `dashboard_as_of_date` and `case_series_end`: **20 confirmed cases,
  2 deaths**, 18 recoveries, 3525 persons tested. **Fifty-six** days before `forecast_date`, confirmed by
  `dashboard_updated_relative` = "Updated 56 days ago".

Suspected cases / under-investigation are current only to **08-04** (45 days) and suspected deaths to **07-11**
(69 days); each staleness gap is handled where that indicator is used.

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities

**At the anchor (2026-09-18):** confirmed cases C = **7614**; confirmed deaths D = **3676**.
- Crude cumulative CFR = 3676 / 7614 = **0.482795**
  [7614 x 0.4827 = 3675.28; 3676 − 3675.28 = 0.72; 0.72/7614 = 0.0000946 -> 0.4827946 ✓]

**At 2026-09-16 (last day with all four indicators):** C = 7475, D = 3605, R = 1798, isolation = 905.
- Resolved outcomes = 3605 + 1798 = **5403**; confirmed cases with no recorded outcome = 7475 − 5403 = **2072**
  = 2072/7475 = **27.72%** [7475 x 0.277 = 2070.58; +1.42/7475 = 0.00019 -> 0.27719 ✓].
- Pooled resolved-outcome CFR (known biased **up**) = 3605/5403 = **0.66722**
  [5403 x 0.667 = 3603.80; +1.20/5403 = 0.000222 -> 0.667222 ✓], down from 0.67035 (09-10) and 0.6722 (09-05).
- Crude CFR at 09-16 = 3605/7475 = **0.48227** [7475 x 0.482 = 3602.95; +2.05/7475 = 0.000274 ✓].

**Increments since the prior anchor (09-12 -> 09-18, 6 days):** cases **+414** (69.00/day), deaths **+201**
(33.50/day), recovered **+127** over the 4 days to 09-16 (31.75/day). Incremental CFR = 201/414 = **0.48551**
[414 x 0.4855 = 200.997 ✓]. *Note the window is 6 days, not 7 — per-day rates are used for all comparisons.*

**Daily increments in the new window** (all values published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec. | isolation |
|---|---|---|---|---|---|---|---|
| 09-12 (prior anchor) | 7200 | — | 3475 | — | — | — | — |
| 09-13 | 7258 | +58 | 3510 | +35 | 1726 | +55 | 905 |
| 09-14 | 7345 | +87 | 3545 | +35 | 1753 | +27 | 938 |
| 09-15 | 7404 | +59 | 3577 | +32 | 1776 | +23 | 930 |
| 09-16 | 7475 | +71 | 3605 | +28 | 1798 | +22 | 905 |
| 09-17 | 7541 | +66 | 3639 | +34 | — | — | — |
| **09-18 (anchor)** | **7614** | **+73** | **3676** | **+37** | — | — | — |

[Case increments 58+87+59+71+66+73 = **414** = 7614 − 7200 ✓. Death increments 35+35+32+28+34+37 = **201** =
3676 − 3475 ✓. Recovered increments 55+27+23+22 = **127** = 1798 − 1671 ✓.
Case rates span 58–87 against a window mean of 414/6 = 69.00; largest single day 87/69.00 = **1.261x**; largest
death day 37/33.50 = **1.104x**. **No reconciliation dump in this window** — compare 07-22's 4.59x (§3.2).]

### 3.1 Signal A — the epidemic decelerated, and deaths decelerated faster than cases

Trailing 7-day increments at every day of the new window:

| 7-day window ending | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|
| 09-12 (prior anchor) | 7200 − 6604 = **596** | 3475 − 3175 = **300** | **0.5034** |
| 09-13 | 7258 − 6686 = **572** | 3510 − 3226 = **284** | 284/572 = **0.4965** |
| 09-14 | 7345 − 6757 = **588** | 3545 − 3267 = **278** | 278/588 = **0.4728** |
| 09-15 | 7404 − 6843 = **561** | 3577 − 3310 = **267** | 267/561 = **0.4759** |
| 09-16 | 7475 − 6942 = **533** | 3605 − 3349 = **256** | 256/533 = **0.4803** |
| 09-17 | 7541 − 7022 = **519** | 3639 − 3398 = **241** | 241/519 = **0.4644** |
| **09-18 (anchor)** | 7614 − 7113 = **501** | 3676 − 3437 = **239** | 239/501 = **0.4770** |

[Checks: 572 x 0.4965 = 284.0 ✓; 588 x 0.4728 = 278.0 ✓; 561 x 0.4759 = 266.98 ✓; 533 x 0.4803 = 256.0 ✓;
519 x 0.46436 = 241.0 ✓; 501 x 0.4770 = 238.98 ✓.]

Three-point means, anchor end vs a week earlier:
- **Cases:** (533 + 519 + 501)/3 = 1553/3 = **517.67/week = 73.95/day**, vs (600 + 586 + 591)/3 = 1777/3 =
  **592.33/week = 84.62/day** -> **−12.6%** (517.67/592.33 = 0.8740).
- **Deaths:** (256 + 241 + 239)/3 = 736/3 = **245.33/week = 35.05/day**, vs (277 + 303 + 303)/3 = 883/3 =
  **294.33/week = 42.05/day** -> **−16.6%** (245.33/294.33 = 0.8335).
- **Incremental CFR:** (0.4803 + 0.4644 + 0.4770)/3 = 1.4217/3 = **0.4739**, vs
  (0.4617 + 0.5171 + 0.5127)/3 = 1.4915/3 = **0.4971** -> **−4.7%** (0.4739/0.4971 = 0.9533).

Non-overlapping periods, per day: 08-29->09-05 = 80.4 cases / 37.7 deaths; 09-05->09-12 = 85.1 / 42.9;
09-12->09-18 (6 d) = **69.0 / 33.5**. **The first clear deceleration of the series in both metrics.**

**What this means for ascertainment, and what it does not.** Deaths fell 16.6% while cases fell 12.6%. Under the
~6-day confirmation->death lag used throughout these runs, this week's deaths should reflect the case cohort of
09-06…09-12, which was **flat at 586–596/week**. Deaths falling 16.6% against a flat source cohort implies the
case-fatality of recently confirmed cases genuinely fell. Three candidate explanations, and I carry all three:
- (a) **Wider detection net** — milder infections entering the confirmed denominator (r_c up);
- (b) **Better/earlier treatment** — lower lethality among the same detected stratum (lowers `p_true` and
  `CFR_obs` roughly together, so near-neutral for r_c);
- (c) **Slower or incomplete death booking** — deaths being recorded late (backfill, not permanent loss) or lost
  (permanent, r_d down).

**Direct in-repo evidence against (c) being a general recording slowdown.** Total resolved outcomes booked per
day: this window 33.50 deaths + 31.75 recoveries = **65.25/day**; last window 42.86 deaths + 24.60 recoveries =
**67.46/day** -> **−3.3%**, essentially flat, against a **−12.6%** fall in confirmations. The register kept
booking outcomes at nearly the same absolute rate; only the *composition* shifted toward recovery. A general
death-booking stall would have depressed total outcome booking as well. This is why the debit I take for (c) is
small (§3.8) rather than large.

**The prior run's explicit test, and its third outcome.** Last week's uncertainty #2 said: "*If the CFR starts
rising next week, r_c should fall; if it stays flat, the hold is vindicated.*" It did neither — it **fell**
(§3.4). A falling apparent CFR is the classic signature of a widening net, which argues r_c **up**; but last
week's own hard-won lesson (a one-week CFR dip read as a wider net had to be withdrawn when deaths caught up at
the lag) argues for restraint. I therefore take a **small** upward nudge on the case/death ascertainment ratio
and **hold r_c**, while letting r_d take the debit for the ambiguity (§3.8).

**Direction-of-bias check, applied consistently.** Incidence is now **falling** (weekly case ratio 517.67/592.33
= **0.874**), which reverses last week's bias situation. Under a lag model the contemporaneous estimator is now
biased **up** and the de-lagged flow estimator biased **down**. De-lagging explicitly (deaths in a 7-day window
vs cases in the same-length window shifted back 6 days):
- deaths 09-11…09-18 (**239**) vs cases 09-05…09-12 (7200 − 6604 = **596**) -> 239/596 = **0.4010**
  [596 x 0.401 = 238.996 ✓]
- deaths 09-10…09-17 (**241**) vs cases 09-04…09-11 (7113 − 6522 = **591**) -> 241/591 = **0.4078**
  [591 x 0.4078 = 241.0 ✓]

Mean **0.4044**. The *current-flow* apparent CFR is bracketed **[0.404, 0.474]** — **a width of 0.070, against
0.014 last week.** The two estimator families have **diverged again** because incidence turned. This is a
genuine *widening* argument for the DRC intervals, and it is the main reason both DRC intervals widen this week
after two weeks of trimming.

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

**Sweep clock: 07-22 -> 09-18 = 58 days** (07-22 -> 07-31 = 9 d; August 31 d; + 18 d = 58) against a visible
inter-sweep cadence of 32 / 7 / 16 days. Pro-rating the last full inter-sweep interval would now imply
58/16 x 11.40% = **41.3%** of cases and 58/16 x 18.97% = **68.8%** of deaths held-but-unprinted
[3.625 x 11.40 = 41.33; 3.625 x 18.97 = 68.77 ✓]. **A 69% held death stock is flatly incredible**, and the
evidence against it strengthens every week: 29 consecutive days with both core metrics published, no daily
event above 1.27x the local mean, and no reconstruction required anywhere since 08-21. **Signal B therefore
contributes direction and metric ordering only (deaths ~1.66x more under-ascertained than cases in depth), and
no magnitude.** A small debit is retained for the lengthening clock (§3.8): the system has now gone 58 days
without a reconciliation event of any kind, and the 07-22 precedent shows that when one comes it is
disproportionately fatal material.

### 3.3 Signal C — the suspected-death channel, dark for 69 days (direction: reported < true; deaths only)

`national_cumulative_suspected_deaths` still stops at **2026-07-11, value 91** — **69 days** stale at the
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

The two readings straddle **0.690–0.941**; midpoint (0.690 + 0.941)/2 = **0.8155**. Two changes this week,
pulling opposite ways:
- *Favourable:* the extrapolation stretch from the July calibration **narrowed** to 33.50/24.0 = **1.396x**
  (last week 1.797x; before that 1.600x), because the current death flow decelerated back toward the flow that
  prevailed when the channel was last published. The July calibration is more applicable now than at any point
  since 08-18.
- *Adverse:* the channel is 6 days darker still (69 days).

**Adopted centre moved 0.805 -> 0.808**, a small step toward the arithmetic midpoint 0.8155, licensed by the
narrowed stretch and held back by the lengthening darkness. It remains the widest single input to the deaths
interval.

### 3.4 Signal D — the observed confirmed-case CFR, de-lagged and re-derived

**De-lagged cohort CFRs** (cumulative cases reported by T vs cumulative deaths reported by T+6; all values
published, none reconstructed):

| cohort T | cases by T | deaths by T+6 | CFR | arithmetic check |
|---|---|---|---|---|
| 09-07 | 6757 | 3510 (09-13) | **0.5195** | 6757 x 0.52 = 3513.64; −3.64/6757 = −0.000539 -> 0.519461 ✓ |
| 09-08 | 6843 | 3545 (09-14) | **0.5180** | 6843 x 0.518 = 3544.67; +0.33/6843 = 0.0000482 -> 0.518048 ✓ |
| 09-09 | 6942 | 3577 (09-15) | **0.5153** | 6942 x 0.515 = 3575.13; +1.87/6942 = 0.000269 -> 0.515269 ✓ |
| 09-10 | 7022 | 3605 (09-16) | **0.5134** | 7022 x 0.5133 = 3604.39; +0.61/7022 = 0.0000869 -> 0.513387 ✓ |
| 09-11 | 7113 | 3639 (09-17) | **0.5116** | 7113 x 0.51 = 3627.63; +11.37/7113 = 0.001598 -> 0.511598 ✓ |
| 09-12 | 7200 | 3676 (09-18) | **0.5106** | 7200 x 0.5105 = 3675.60; +0.40/7200 = 0.0000556 -> 0.510556 ✓ |

Sum = 0.519461 + 0.518048 + 0.515269 + 0.513387 + 0.511598 + 0.510556 = **3.088319**;
mean = 3.088319/6 = **0.514720**.

> **The de-lagged cohort CFR has broken its three-week plateau and turned down: 0.5200 (08-17…08-22) ->
> 0.5225 (08-25…08-30) -> 0.5210 (09-01…09-06) -> **0.5147** (09-07…09-12).** A **−1.2%** move, and the six
> cohorts fall monotonically within the week (0.5195 -> 0.5106). Because this estimator is a *cumulative*
> quantity dominated by five months of history, a −1.2% weekly move requires a substantially lower CFR in the
> recent increments — exactly what the flow estimators show (§3.1).

*Bias note, stated symmetrically.* Under a ~6-day confirmation->death lag, cumulative deaths by T+6 ≈
CFR x cumulative cases by T. With incidence now **falling** (weekly case ratio 0.874) the cumulative estimator
remains close to unbiased (the denominator is a stock, not a flow), which is why I lean on it for the *level*
while using the flow pair (§3.1) only for the *bracket width*.

**Crude CFR — plateau confirmed.** 0.48264 (09-12) -> 0.48360 (09-13) -> 0.48264 (09-14) -> 0.48312 (09-15) ->
**0.48227** (09-16, local min) -> 0.48256 (09-17) -> **0.48279** (09-18).
09-12 -> 09-18: (0.482795 − 0.482639)/6 = +0.000156/6 = **+0.000026/day**, against **+0.000267/day** last week,
**−0.00008/day** before that and **+0.000712/day** before that. The series is oscillating inside a band of width
**0.0013** ([0.48227, 0.48360]). The eight-week climb is definitively over; the right-censoring wedge between
the crude CFR and the true confirmed-case CFR is stable, so the censoring allowance added on top of the crude
reading is held.

**Flow resolved-outcome CFR — flat, with recoveries accelerating.** Deaths ÷ (deaths + recoveries) booked in the
trailing 7 days (needs recovered, hence computed to 09-16):
- week ending 09-10: 303 deaths, recovered 1671 − 1495 = 176 -> 303/479 = **0.6326**
- week ending 09-13: 284 deaths, recovered 1726 − 1563 = 163 -> 284/447 = **0.6353** [447 x 0.6353 = 283.98 ✓]
- week ending 09-14: 278 deaths, recovered 1753 − 1590 = 163 -> 278/441 = **0.6304** [441 x 0.6304 = 278.0 ✓]
- week ending 09-15: 267 deaths, recovered 1776 − 1611 = 165 -> 267/432 = **0.6181** [432 x 0.6181 = 267.0 ✓]
- week ending 09-16: 256 deaths, recovered 1798 − 1647 = 151 -> 256/407 = **0.6290** [407 x 0.6290 = 256.0 ✓]

The pooled family keeps falling (0.6832 -> 0.6722 -> 0.6704 -> **0.6672**); the flow family is flat around
**0.63**. Recovery booking **accelerated to 31.75/day** (127 over 4 days) from 24.6/day, while death booking
fell to 33.5/day — last week's "recovery-recording slowdown" concern (prior uncertainty #7) is **resolved
favourably** and reverses into a small credit.

**14-day smoothed incremental** 09-04 -> 09-18: cases 7614 − 6522 = **1092** (78.00/day), deaths 3676 − 3134 =
**542** (38.71/day), ratio 542/1092 = **0.49634** [1092 x 0.4963 = 541.96 ✓]. The preceding 14 days
(08-21 -> 09-04): cases 6522 − 5458 = **1064**, deaths 3134 − 2606 = **528**, ratio 528/1064 = **0.49624**.
**The 14-day smoothed ratio is essentially identical across the two fortnights**, which is the strongest
argument that the weekly CFR drop in §3.1 is partly noise and should not be over-read.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.515**, plausible range **[0.478, 0.552]**
> (six de-lagged cohorts averaging **0.5147**, the least-biased stock estimator; 14-day smoothed **0.4963**,
> stable across two fortnights; contemporaneous flow **0.4739** and crude **0.4828** as right-censored /
> upward-lag-biased readings; de-lagged flow **0.4044** as the downward-biased extreme under falling incidence;
> flow resolved-outcome **0.6290** and pooled resolved-outcome **0.6672** as upper bounds). Prior adopted 0.522
> — a **−1.3%** move, tracking the cohort estimator exactly.

**Sub-signal for deaths — within-register death recording (r_A), stationary no-outcome-share test.**

Under perfect outcome recording the stock of cases with no recorded outcome should equal the cases confirmed
within the last ~(mean time from confirmation to outcome recording) days. Computed at **09-16** (the last day
with recovered): observed stock share = **27.72%**. Cases confirmed in the trailing window, from the CSV:

| trailing window (to 09-16) | cases confirmed | share of 7475 | excess over the observed 27.72% |
|---|---|---|---|
| 18 d (08-29 -> 09-16) | 7475 − 6041 = 1434 | **19.18%** | 27.72 − 19.18 = **8.54 pp** |
| 21 d (08-26 -> 09-16) | 7475 − 5794 = 1681 | **22.49%** | **5.23 pp** |
| 24 d (08-23 -> 09-16) | 7475 − 5584 = 1891 | **25.30%** | **2.42 pp** |
| 26 d (08-21 -> 09-16) | 7475 − 5458 = 2017 | **26.98%** | **0.74 pp** |
| 27 d (08-20 -> 09-16) | 7475 − 5375 = 2100 | **28.09%** | **−0.37 pp** (none) |

[7475 x 0.1918 = 1433.7 ✓; 7475 x 0.2249 = 1681.1 ✓; 7475 x 0.2530 = 1891.2 ✓; 7475 x 0.2698 = 2016.7 ✓;
7475 x 0.2809 = 2099.7 ✓]

**Important artefact warning, new this week.** The window at which the excess vanishes moved from **25 d** to
**27 d**, and the 21-day excess rose from 4.36 pp to 5.23 pp. This is **mechanically caused by the incidence
decline**, not by deteriorating recording: falling incidence shrinks any fixed trailing-window case count while
the no-outcome stock drains only with a lag. I therefore read the test as **replicating** rather than
worsening: bracket **0–8.5%**, working centre **~4.5%**.

Converting to missed deaths, with the share of the truly-lost who died set at 25% / 33% / 45%:

| unaccounted share | count (of 7475) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 150 | 25% | 37 | 3605/3642 = **0.990** [3642 x 0.98984 = 3605.0 ✓] |
| 4.5% | 336 | 33% | 111 | 3605/3716 = **0.970** [3716 x 0.97013 = 3605.0 ✓] |
| 8.5% | 635 | 45% | 286 | 3605/3891 = **0.926** [3891 x 0.92650 = 3605.0 ✓] |

*Cross-check that the register does not force a loss.* At CFR_obs = 0.515, expected eventual deaths (at 09-16)
= 7475 x 0.515 = **3850** (recorded 3605 = **93.6%**) and expected eventual recoveries = 7475 x 0.485 = **3625**
(recorded 1798 = **49.6%**); pending 245 deaths + 1827 recoveries = **2072** = exactly the observed no-outcome
stock [245 + 1827 = 2072 ✓]. Deaths precede recoveries, so the ordering is expected; the point is that the
aggregate arithmetic is fully satisfiable with **no** lost outcomes at all, so within-register loss must be
inferred from quality signals rather than forced.

> **r_d given confirmation ("within-register death recording") ≈ 0.926–0.990, centre ~0.955 (held).** Held
> rather than moved because the test's apparent deterioration is an incidence artefact (above) while its
> genuine inputs — pooled resolved-outcome CFR still falling, recoveries accelerating, total outcome booking
> flat — are mildly favourable. The low end of the bracket slipped 0.931 -> 0.926, which is carried as interval
> width, not as a median move.

### 3.5 Signal E — capacity: isolation stock up 11% while confirmations fell 13%

`national_suspected_cases_in_isolation`, published 09-13…09-16 (905, 938, 930, 905), **missing 09-17 and
09-18** (§1.1).

Means: 09-13…09-16 = (905+938+930+905)/4 = **3678**/4 = **919.50**; prior 7-day mean 09-04…09-10 =
(817+851+819+813+833+823+837)/7 = 5793/7 = **827.57** -> stock **+11.1%** (919.50/827.57 = 1.1111).
*(Four-day mean vs seven-day mean, because only four days are published; noted as a limitation.)*

Suspects in isolation per weekly confirmed case (stock at T ÷ cases booked in the 7 days ending T):

| date | isolation stock | cases in prior 7 d | per weekly case | check |
|---|---|---|---|---|
| 08-11 | 570 | 593 | **0.961** | 593 x 0.961 = 569.9 ✓ |
| 08-20 | 737 | 648 | **1.137** | 648 x 1.1373 = 736.97 ✓ |
| 08-28 | 896 | 487 | **1.840** (series maximum) | 487 x 1.840 = 896.1 ✓ |
| 09-10 | 837 | 586 | **1.428** | 586 x 1.4283 = 836.98 ✓ |
| 09-13 | 905 | 572 | **1.582** | 572 x 1.582 = 904.9 ✓ |
| 09-14 | 938 | 588 | **1.595** | 588 x 1.595 = 937.9 ✓ |
| 09-15 | 930 | 561 | **1.658** | 561 x 1.658 = 930.1 ✓ |
| **09-16 (last published)** | **905** | **533** | **1.698** | 533 x 1.698 = 905.0 ✓ |

Three-point mean at 09-16 = (1.595 + 1.658 + 1.698)/3 = 4.951/3 = **1.650**, against last week's **1.402** ->
**+17.7%** (1.650/1.402 = 1.1769), and **+45.1%** on the 08-20 reading (1.650/1.137 = 1.451).

**Reading — genuinely two-sided, and this week the two sides point in opposite directions for the two metrics.**
The suspect stock rose 11% while confirmations fell 13%. Either:
- (a) **wider net / more effort per confirmation** — more suspects isolated and worked up per confirmed case,
  which would raise r_c; or
- (b) **confirmation bottleneck** — suspects accumulating because laboratory confirmation is slow. Under (b),
  part of this week's case deceleration is an artefact and the material is **backfill** (recoverable, so not in
  these medians) — *except* for suspects who die before a swab is obtained, who become **permanent** death
  losses and argue r_d **down**.

The repo cannot separate (a) from (b): `national_suspected_cases_under_investigation` is 45 days dark and there
is no turnaround-time field anywhere (§1.3, §3.7). I therefore take a **token credit on the case/death
ascertainment ratio** for (a) and a **small debit on r_d** for (b) (§3.8), and widen both intervals.

**The investigation queue channel is dark for 45 days** (13393 at 08-04). Computing it against the anchor gives
13393/7614 = 1.759, an **artefact** of a frozen numerator over a growing denominator, which I do not treat as
evidence. Last measured queue growth: 12010 (07-25) -> 14673 (08-05) = +2663/11 d = **+242.1/day**;
extrapolated 45 days from 08-04 gives 13393 + 45 x 242.1 = 13393 + 10895 = **24288** (used only for the
feasibility check in §3.8, flagged as extrapolation).

### 3.6 Signal F — reporting-system state (net: solid for the reported metrics, weaker on the auxiliaries)

Positives, all verifiable in-repo:
- **29 consecutive days (08-21…09-18) with both confirmed cases and confirmed deaths published**, monotone,
  with no reconstruction needed anywhere.
- The anchor (09-18) is **4 days** before `forecast_date`, comes from a numbered national sitrep (N°127), and
  is corroborated through 09-16 by the mirror's per-indicator `latest_date` for all four core indicators.
- 09-13…09-16 (4 days) complete on all four core indicators; recovery booking accelerated.
- **Cases and deaths have never conflicted between the two channels** — every recorded conflict is on
  `recovered`, `suspected_cases` or `isolation`.

Negatives:
- **09-17 and 09-18 carry only cases and deaths**, so every outcome-completeness and capacity diagnostic is 2
  days behind the anchor (same as last week).
- **The "recovered = 7" parse defect recurred on four sitreps in six days** (N°121, N°122, N°124, N°126). Two
  were caught by mirror override, one quarantined, one absent. The pipeline is self-correcting but the direct
  parse is demonstrably unreliable on that field.
- Suspected cases and under-investigation dark **45 days**; suspected deaths dark **69 days**.
- `outdated_INSP_reports.csv` shows no republication event in **56 days**.

Net: a competent week for the two metrics I estimate, with an unresolved interpretive question (§3.1, §3.5)
rather than a data-quality failure. This argues for a **small** median move and a **widening**, not narrowing,
of intervals.

### 3.7 Signal G — not measurable in this repository (widen only, never shift)

`Grep` across `data/` for
`burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|probable|CFR|case.fatality`
(case-insensitive) returns **0 matches in 0 files**. The task lists community-death share, unsafe burials,
contact-follow-up gaps (DRC), abscondments, insecure/M23-zone coverage, lab turnaround and care-seeking
barriers as signals; for DRC the repo contains **no measurement of any of them**. They are handled by widening
intervals, and because they all point the same way (more loss) both DRC distributions keep a longer low tail
than high tail on deaths. **Lab turnaround is especially missed this week**, since it is exactly the quantity
that would separate reading (a) from reading (b) in §3.5.

### 3.8 Combining for DRC

**Deaths.** Channels and their directions:

| channel / signal | in-repo basis | implied factor or push |
|---|---|---|
| A: deaths of confirmed cases never recorded | stationary no-outcome-share test, bracket 0–8.5% of cases, working centre 4.5% (incidence-artefact corrected), x 25–45% dying (§3.4) | r_A ≈ 0.926–0.990, centre **0.955** (held) |
| B: deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.3); July calibration stretch narrowed 1.797x -> **1.396x** | r_B ≈ 0.690–0.941, centre **0.808** (was 0.805) |
| **29 consecutive days with cases+deaths published; mirror corroboration to 09-16; anchor 4 days old (§1.1, §3.6)** | reporting of the two estimated metrics is durable | pushes up **+0.003** |
| pooled resolved-outcome 0.6704 -> **0.6672**; recovery booking **accelerated** to 31.75/day; total outcome booking 67.46 -> 65.25/day (−3.3%) against a −12.6% fall in confirmations (§3.4) | outcome recording keeping up; prior uncertainty #7 resolved favourably | pushes up **+0.003** |
| no-outcome share **plateaued** at 27.7–27.9% (27.81 on 09-10 -> 27.86 -> 27.87 -> 27.70 -> **27.72**); the ten-step consecutive decline has ended (§3.0) | no further improvement, but no deterioration | **0.000** (neutral) |
| isolation stock **+11.1%** while weekly confirmations fell **−12.6%**; per-weekly-case ratio **1.650** (+17.7%) (§3.5) | possible confirmation bottleneck; suspects dying before a swab are permanent death losses | down **−0.004** |
| deaths decelerated **−16.6%** vs cases **−12.6%**; current-flow de-lagged CFR fell 0.525 -> **0.404** (§3.1) | part may be slower/incomplete death booking; debit kept small because total outcome booking is flat | down **−0.003** |
| suspected-death indicator dark **69 days** (was 63) (§3.3) | weaker death channel, un-narrowable | down **−0.003** |
| harmonisation sweeps: **58 days** since 07-22; linear model would imply an incredible 68.8% held death stock, so demoted to direction only (§3.2) | direction and metric ordering only | down **−0.004** |
| recurring parser defect (recovered "7" on **four** sitreps); auxiliaries 2 days behind the anchor (§1.1) | direct-parse channel unreliable on one field | down **−0.002** |
| community-death share, unsafe burials, insecurity/M23, lab turnaround, DRC contact follow-up, care-seeking barriers (§3.7) | **not in repo** | widen only |

Arithmetic: naive independent product of the two measurable channels = 0.955 x 0.808 = **0.771640**
[0.955 x 0.8 = 0.764000; 0.955 x 0.008 = 0.007640; sum = 0.771640 ✓]. That double-counts, because part of the
suspected-death pool consists of already-confirmed cases' deaths (channel A material). Prior runs credited that
overlap at +0.042 to +0.050; channel A's loss centre is unchanged at ~4.5%, so I apply **+0.042** again:
0.771640 + 0.042 = **0.813640**.
Then net the directional items: +0.003 (pipeline durability) + 0.003 (outcome/recovery recording) + 0.000
(no-outcome plateau) − 0.004 (possible confirmation bottleneck) − 0.003 (death-deceleration ambiguity)
− 0.003 (69-day dark channel) − 0.004 (sweep clock) − 0.002 (parser defect) = **−0.010**.
0.813640 − 0.010 = **0.803640 ≈ 0.804**.

> **DRC deaths: r_d median 0.804 (−0.006); 50% [0.734, 0.865]; 90% [0.638, 0.929].**
> Factor: median **1.24**, 90% [1.08, 1.57]. (Prior: 0.810, 50% [0.742, 0.870], 90% [0.650, 0.932]. A small
> step down: the durable-pipeline and outcome-recording credits that held the median last week are still there,
> but they are now outweighed by two new adverse readings — an 11% rise in the isolation stock against a 13%
> fall in confirmations, which raises the possibility of unswabbed deaths in a confirmation bottleneck, and a
> death deceleration that outran the case deceleration — plus the usual lengthening of the dark channels.
> Interval widths **widened** for the first time in three runs — 50% 0.128 -> **0.131**, 90% 0.282 -> **0.291** —
> because the flow-CFR estimator bracket blew out from 0.014 to **0.070** when incidence turned (§3.1); the low
> tail keeps the longer side (0.166 vs 0.125) for the unmeasurable channels of §3.7.)

**Cases, via the CFR-gap identity.** Every confirmed death is also a confirmed case, so with
D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.515** (§3.4) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:

- **Lower anchor (in-repo, small-n, labelled uncertain):** Uganda's fully-resolved cohort CFR = 2/20 =
  **0.100**, exact 90% CI **[0.018, 0.284]** (re-derived by hand in §4.1) — same virus, same outbreak,
  near-complete ascertainment, ETU-treated, but n = 20 and 75% imported/screen-detected.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.515**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

`p_true` must exceed the Uganda anchor (far worse access and later presentation in DRC) and fall below 0.515
(the DRC register is severity-selected, so the missing stratum is milder). The operative judgement is the
**ratio** p_true/CFR_obs = r_c/r_d, i.e. how much better cases are ascertained relative to deaths. Arguments
this week:
- *Up on the ratio:* two independent observables both point to a wider net — the apparent confirmed-case CFR
  **fell** for the first time in four weeks (§3.4), and suspects worked per confirmation rose **+17.7%**
  (§3.5). A falling CFR among confirmed cases is the textbook signature of milder infections entering the
  denominator.
- *Down on the ratio, or at least cautionary:* the identical pattern a fortnight ago was read as a wider net
  and had to be **withdrawn** when deaths caught up at the lag; the 14-day smoothed ratio is **unchanged**
  across two fortnights (0.49624 vs 0.49634), which says most of the weekly move is noise; and reading (b) in
  §3.5 (confirmation bottleneck) would, if true, mean cases are *currently* more under-reported, not less.

I therefore take a **deliberately small** upward nudge, 0.7284 -> **0.7338** (+0.7%), giving
p_true = 0.515 x 0.7338 = **0.3779** [0.5 x 0.7338 = 0.366900; 0.015 x 0.7338 = 0.011007; sum = **0.377907** ✓].

Sensitivity, holding r_d = 0.804 and CFR_obs = 0.515:

| p_true | r_c = 0.804·p_true/0.515 | factor |
|---|---|---|
| 0.30 | 0.2412/0.515 = **0.468** | 2.14 |
| 0.35 | 0.2814/0.515 = **0.546** | 1.83 |
| **0.3779** | **0.590** | **1.69** |
| 0.45 | 0.3618/0.515 = **0.703** | 1.42 |
| 0.515 | **0.804** | 1.24 |

[0.2412/0.515 = 0.468350 ✓; 0.2814/0.515 = 0.546408 ✓; 0.3618/0.515 = 0.702524 ✓;
0.804 x 0.3779 = 0.303832; /0.515 = 0.589965 -> **0.590** ✓]

Adopted median **r_c = 0.590** — a care/access multiplier of 0.3779/0.100 = **3.78x** over Uganda's observed
CFR (was 3.80x), and 0.3779/0.515 = **0.7338** of DRC's own confirmed-case CFR. Both sit strictly inside the
bracket set by the two in-repo anchors. **Note the mechanism of the hold:** r_d fell 0.006 and the ratio rose
0.7%; the two almost exactly cancel, so r_c holds at 0.590 for a third consecutive run — but for a different
reason than last week's cancellation.

> **DRC cases: r_c median 0.590 (held); 50% [0.503, 0.676]; 90% [0.392, 0.788].**
> Factor: median **1.69**, 90% [1.27, 2.55]. (Prior: 0.590, 50% [0.508, 0.672], 90% [0.400, 0.782]. Median
> held. Interval widths **widened** 50% 0.164 -> **0.173** and 90% 0.382 -> **0.396**, roughly symmetrically,
> reversing last week's trim: the flow-CFR bracket blew out from 0.014 to **0.070** when incidence turned
> (§3.1), and the wider-net-vs-confirmation-bottleneck ambiguity (§3.5) is a genuinely new and unresolvable
> source of uncertainty in the case row. The alert/queue channel is also 45 days dark.)

**Independent joint-accounting check (does the pair hang together mechanistically?).** Write true deaths =
confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among never-confirmed cases,
p_m x M_c), where M_c = C_rep(1/r_c − 1):

- **At the medians:** C_true = 7614/0.590 = **12905** [0.590 x 12905 = 7613.95 ✓]; M_c = 12905 − 7614 = **5291**.
  D_true = 3676/0.804 = **4572** [0.804 x 4572 = 3675.89 ✓], so missed deaths = 896. With r_A = 0.955 (§3.4),
  U = 3676(1/0.955 − 1) = 3676 x 0.0471204 = **173**, leaving 896 − 173 = 723 deaths among 5291 missed cases ->
  **p_m = 723/5291 = 0.137** [5291 x 0.1366 = 722.7 ✓]. A ~13.7% fatality among a never-detected stratum
  (mostly mild survivors plus a minority of unswabbed community deaths) is coherent and sits above Uganda's
  observed 0.100 in a treated cohort. Last week 0.130.
- **At the pessimistic tail** (r_c 0.392, r_d 0.638): C_true = 7614/0.392 = **19423** [0.392 x 19423 = 7613.8 ✓],
  M_c = **11809**; D_true = 3676/0.638 = **5762** [0.638 x 5762 = 3676.2 ✓], missed deaths 2086; with
  r_A = 0.926, U = 3676 x 0.0799136 = **294**, leaving 1792/11809 -> p_m = **0.152** [11809 x 0.1517 = 1791.4 ✓].
  Still coherent.
- **At the optimistic tail** (r_c 0.788, r_d 0.929): C_true = 7614/0.788 = **9662** [0.788 x 9662 = 7613.7 ✓],
  M_c = **2048**; D_true = 3676/0.929 = **3957** [0.929 x 3957 = 3675.9 ✓], missed deaths 281; this requires
  r_A ≈ 0.990 (U = 3676 x 0.010101 = 37), leaving 244/2048 -> p_m = **0.119** — above Uganda's treated-cohort
  0.100, so the optimistic tail remains permitted by the in-repo benchmark.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 4572/12905 = **0.354281**
  [12905 x 0.3543 = 4572.2 ✓]; multiplied by the censoring ratio
  CFR_obs/crude = 0.515/0.482795 = **1.066704** [0.482795 x 1.06 = 0.511763; 0.515 − 0.511763 = 0.003237;
  /0.482795 = 0.006704 -> 1.066704 ✓] gives 0.354281 x 1.066704 = **0.377913** = the adopted p_true ✓. The
  corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 5291 missed cases against the last
  *published* queue of 13393 (08-04) = **39.5%** [13393 x 0.395 = 5290.2 ✓]; against the extrapolated queue at
  the anchor (24288, §3.5) = **21.8%** [24288 x 0.218 = 5294.8 ✓]. At the 5th percentile (r_c 0.392) it would
  be 11809/24288 = **48.6%**; at the 95th (r_c 0.788), 2048/24288 = **8.4%**. Roughly a fifth of a pool under
  active investigation being genuine unconfirmed Ebola is plausible; nearly half is a stretch, which is why
  lo90 sits at 0.392 and not lower. The largest group of missed cases — mild infections that never generate an
  alert — never enters the pool at all, which is what makes the median feasible.

**Why cases are worse ascertained than deaths in DRC.** The missing cases are overwhelmingly mild-to-moderate
infections that never seek care, never generate an alert, and survive — invisible by construction. A death
produces a body, a burial and, in this response, frequently a post-mortem swab; the 07-22 sweep recovering 196
deaths retrospectively (batch CFR 0.678, 1.37x the running rate; depth 18.97% vs 11.40%) is direct in-repo
proof that missed deaths are actively hunted and recovered while missed mild cases are not. The gap narrowed
marginally this week: r_d − r_c = **0.214** (was 0.220), and the implied ratio r_d/r_c = CFR_obs/p_true =
0.515/0.3779 = **1.3628** [check: 0.804/0.590 = 1.362712 ✓].

### 3.9 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 7614 / 0.590 = **~12905** (90%: 7614/0.788 = **9662** to 7614/0.392 = **19423**)
- Deaths: 3676 / 0.804 = **~4572** (90%: 3676/0.929 = **3957** to 3676/0.638 = **5762**)
- Implied crude (still right-censored) true CFR = 4572/12905 = **0.3543**; de-censored x 1.066704 = **0.3779** =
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
  x20 = −0.36327888; (0.982)^20 = e^(−0.36) x e^(−0.00327888) = 0.6976763 x 0.9967265 = **0.6953930**;
  (0.982)^19 = 0.6953930/0.982 = **0.7081395**; P(0)+P(1) = 0.6953930 + 20(0.018)(0.7081395) =
  0.6953930 + 0.2549302 = **0.9503232** -> P(X ≥ 2) = **0.0496768** < 0.05. **p_lo ≈ 0.018.**
- **Upper:** solve P(X ≤ 2 | n = 20, p) = 0.05. At p = 0.284: ln(0.716) = ln(0.7) + ln(1.0228571) =
  −0.3566749 + 0.0226000 = **−0.3340749**; x20 = −6.6814980; q^20 = e^(−7) x e^(0.318502) =
  0.00091188 x 1.3750945 = **0.00125392**; q^19 = **0.00175129**; q^18 = **0.00244593**.
  P(0) = 0.00125392; P(1) = 20(0.284)(0.00175129) = 5.68 x 0.00175129 = **0.00994733**;
  P(2) = 190(0.080656)(0.00244593) = 15.32464 x 0.00244593 = **0.03748194**; sum = **0.04868319**, just under
  0.05, so the exact limit is a shade below 0.284. **p_hi ≈ 0.284.**

> **Benchmark label: CFR 0.100, exact 90% CI [0.018, 0.284] — derived inside this repo from
> `data/processed/uganda/numerical_data_uganda_numerical_values.csv`; n = 20, 75% imported/screen-detected,
> ETU-treated. Highly uncertain; used only as a *floor* for DRC's `p_true`, never as an estimate of it. No
> external BDBV CFR band exists in this repository (§1.3).**

Supporting statistical argument used in §3.8, all re-computed: P(X ≤ 2 | n = 20, p = 0.5) = (1 + 20 + 190)/2^20
= 211/1048576 = **0.000201**; at p = 0.3 (q^20 = 0.00079792, q^19 = 0.00113989, q^18 = 0.00162841):
0.00079792 + 0.00683934 + 0.02784586 = **0.035483**; at p = 0.2 (0.8^20 = 0.0115292, 0.8^19 = 0.0144115,
0.8^18 = 0.0180144): 0.0115292 + 0.0576460 + 0.1369094 = **0.206085**. So p ≈ 0.2 is consistent with Uganda's
data and p ≥ ~0.3 is not, while DRC's `p_true` must far exceed 0.10 because care and access differ enormously.
That is why `p_true` = 0.3779 is placed between the anchors rather than at either one.

### 4.2 Uganda case-ascertainment signals

| signal | value (arithmetic) | direction | change this week |
|---|---|---|---|
| testing intensity | `total_persons_tested` **3525** / 20 cases = **176.25 persons tested per confirmed case** [20 x 176.25 = 3525 ✓] | supports high r | **unchanged** for a fifth week |
| negative-test bound on the 07-21->07-28 tested pool | 3525 − 2482 = **1043** newly tested with 0 new cases; if a fraction q were true-but-missed Ebola, P(0 detected) = (1−q)^1043 ≥ 0.05 requires 1043·ln(1−q) ≥ ln 0.05 = −2.9957323 -> ln(1−q) ≥ −0.00287223 -> 1−q ≥ e^−0.00287223 = 0.99713189 -> **q ≤ 0.0028681**, i.e. ≤ 1043 x 0.0028681 = **2.99 ≈ 3.0 missed confirmable cases** among the newly tested at 95% | caps the missed count near ~3 | unchanged, and **not extendable** (no new tests) |
| contact follow-up completion | 821/831 = **98.797%** [831 x 0.98797 = 821.00 ✓]; 831 − 821 − 0 active = **10 contacts (1.203%)** never completed 21 days and, with 0 active, permanently unresolved | tiny gap down | unchanged |
| active contacts remaining | **0** — no open chains at the anchor | supports high r | unchanged |
| alert verification | 594/604 = **98.344%** [604 x 0.983444 = 594.00 ✓]; 10 alerts (1.656%) never verified | tiny gap down | unchanged |
| outcome completeness | 18 + 2 = 20 = **100%** resolved; 0 admissions | supports high r | unchanged |
| case-free interval | last new case 2026-06-21 -> anchor 2026-07-28 = **37 consecutive observed zero days**; no new days observed for an **eighth** week | supports high r, but no *new* support | unchanged |
| imported share | 15/20 = **75%** imported, 5/20 = 25% local; local-per-import = 5/15 = **0.333** | pushes r down: screening is fever/severity-biased, so *mild* importations from a ~59%-ascertained DRC epidemic are the likeliest misses | unchanged |
| upstream importation pressure | DRC confirmed incidence was **78.29/day** in the week ending 08-01 (3748 − 3200 = 548; the last week before Uganda's as-of date froze) and is **69.00/day** in 09-12…09-18 -> 69.00/78.29 = **0.8813**, i.e. **−11.9%** (was +8.8% last week) | mild **up** for r (less unobserved importation pressure) — **but weak** | **better** |
| as-of date frozen **56 days** | `dashboard_as_of_text` still 07-28; "Updated 56 days ago" and 07-28 + 56 = 09-22 = forecast_date, so the scrape ran today; `case_series_rows` still 66; testing counter static at 3525 | no new confirmation of any kind -> widen | worse |

**Honest framing of the upstream-pressure signal.** The Uganda anchor is 2026-07-28, so DRC's incidence *after*
that date cannot change the ascertainment of the 20 cases / 2 deaths already counted by 07-28. Falling DRC
incidence lowers the chance that an unascertained importation occurred *after* 07-28, but that would be a
**count** change, not an ascertainment change relative to this anchor. I use the −11.9% reading only as a weak
environmental tiebreaker for the tails, **not** as a median-mover. It is, however, the first week in which this
tiebreaker points *favourably*, which is why the low tails widen by less than they did last week.

**Combination.** Near-complete contact follow-up, 176.25 tests per case, full outcome resolution and 37
case-free days still put Uganda far above DRC. The residual permanent gap is (i) the 1.203% follow-up / 1.656%
alert shortfall, (ii) mild community infections outside listed chains, and (iii) unascertained mild
importations. Order of magnitude: **~3 missed cases on top of 20** (20/23 = 0.870, 20/24 = 0.833), and the
negative-test bound independently caps the tested-pool misses at ~3.0.

**A fourth consecutive week with zero new Uganda evidence, so I hold the median and widen the low tail
slightly.** The 07-28 evidence stands; it has simply not been refreshed, and it is now 56 days old. That is a
confidence effect, not a level effect:

> **Uganda cases: r_c median 0.870 (held for a fifth run); 50% [0.777, 0.920]; 90% [0.605, 0.965].**
> Factor: median **1.15**, 90% [1.04, 1.65]. (Prior: 0.870, 50% [0.780, 0.920], 90% [0.612, 0.965]. Median
> unchanged; the low tail widened 0.612 -> 0.605 and lo50 0.780 -> 0.777 for an eighth dark week — a smaller
> widening than last week's, because the upstream-pressure tiebreaker turned favourable (−11.9%). High tail
> unchanged — staleness cannot make ascertainment *better*. No reporting_rate = 1.000 reported.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder,
self-resolving one, so death ascertainment must sit **above** case ascertainment. Positives: 604 alerts worked
at 98.344% verification; both known deaths captured; 100% outcome resolution; 0 pending admissions, hence no
pending-death pipeline at all; and the 1043 additional persons tested returned no new death. Negatives: with
only 2 deaths the estimate is coarse and integer-grained — one unascertained community death among an
unascertained importation would take r_d to 2/3 = **0.667** — and the as-of date now leaves 56 days without a
new observation of any kind.

Probability-weighted: the modal outcome is that no death was missed (r_d = 1); assigning **24%** to "one death
missed" (r_d = 0.666667) — held, since no evidence arrived either way — gives
0.76(1.000000) + 0.24(0.666667) = 0.760000 + 0.160000 = **0.920000**. Declining to report perfect
ascertainment:

> **Uganda deaths: r_d median 0.920 (held); 50% [0.842, 0.960]; 90% [0.703, 0.982].**
> Factor: median **1.09**, 90% [1.02, 1.42]. (Prior: 0.920, 50% [0.845, 0.960], 90% [0.710, 0.982]; both low
> bounds widened marginally on the same staleness argument.)

### 4.4 Anchor staleness / frozen dashboard

The as-of date has been stuck at 07-28 for **56 days** and the case series has gained no rows for eight weeks.
Two readings, and I carry both: (a) the 07-28 snapshot is *final* for a closed cohort with all outcomes
resolved and no active contacts, in which case staleness costs nothing about ascertainment of those 20 cases;
(b) the dashboard has been abandoned and the situation is simply unobserved. Reading (a) is better supported
(0 active contacts, 0 admissions, 37 case-free observed days), which is why the medians hold; reading (b)
cannot be excluded, which is why the low tails widen. Note also that any case occurring *after* 07-28 would be
a **count** change, not an ascertainment change relative to this anchor.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.870 = **~23.0** (90%: 20/0.965 = **20.7** to 20/0.605 = **33.1**)
- Deaths: 2 / 0.920 = **~2.17** (90%: 2/0.982 = **2.04** to 2/0.703 = **2.84**)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC far worse than Uganda on both metrics.** DRC: 27.72% of confirmed cases with no recorded outcome, no
   reconciliation sweep in **58** days, the suspected-death indicator dark **69** days, alert-inflow and queue
   channels dark **45** days, isolation capacity of **1.65** suspects-in-isolation per weekly confirmed case
   with no way to tell effort from backlog, and no in-repo measurement of burials, community deaths,
   insecurity, care-seeking barriers or lab turnaround at all. Uganda: **176.25** persons tested per confirmed
   case, 98.797% contact follow-up completion, 0 active contacts, 100% outcome resolution, 37 case-free days,
   and a negative-test bound capping missed cases at ~3.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors who generate no
   alert; missing deaths generate a body and often a post-mortem swab. In-repo proof: the 07-22 sweep was
   **1.66x** deeper in deaths than in cases proportionally (18.97% vs 11.40% of pre-event totals) and had an
   internal CFR of 0.678 vs the running 0.4945 — the system retrospectively recovers missed deaths, not missed
   mild cases.
3. **The metric gap narrowed slightly in DRC** (r_d − r_c = **0.214**, was 0.220), because r_d took a −0.006
   debit while the case/death ascertainment ratio rose 0.7% (r_d/r_c = CFR_obs/p_true = **1.3628**, was 1.3729).
4. **DRC deaths moved down; DRC cases and both Uganda rows held; all four intervals widened.** The widening is
   the substantive result: when incidence turned down, the contemporaneous and de-lagged CFR estimators
   diverged from a bracket of 0.014 to **0.070**, and a genuinely new ambiguity appeared (wider net vs
   confirmation bottleneck) that the repo cannot resolve because it has no lab-turnaround field.
5. **The prior run's stated test returned a third answer.** It predicted "CFR rises -> r_c falls; CFR flat ->
   hold vindicated". The CFR **fell**. Taken naively that argues r_c up; but the identical pattern a fortnight
   ago was misread and withdrawn, and the 14-day smoothed ratio is unchanged (0.49624 -> 0.49634). I therefore
   converted the signal into a **+0.7% nudge on the ratio** rather than a median move, which — against a
   −0.006 r_d — leaves r_c exactly where it was.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured), not backfill. The companion `*_future-underreporting`
  runs estimate the recoverable share; nothing from them enters these medians except as a qualitative bound on
  how much of the observed gap is permanent.
- **The recurring "recovered = 7" value is a parse defect, not a data point.** It was overridden by the mirror
  on 09-13 and 09-15 and quarantined on 09-17; it is treated here only as evidence about pipeline quality
  (§1.1, §3.6), never as a count.
- Signal B measures the **total current** gap, most of which is recoverable; it stays demoted to a
  direction-and-ordering signal, because its linear extrapolation (68.8% of the death stock held at 58 days) is
  not credible against 29 consecutive smooth, complete rows (§3.2).
- **The isolation stock is the sharpest backfill/permanent ambiguity in this run.** A rising suspect stock
  against falling confirmations reads either as a wider net (permanent ascertainment up) or as a lab bottleneck
  (mostly backfill, with only the die-before-swab fraction permanent). Both are carried; neither is resolved.
- Nothing here is a forecast of counts, of the epidemic regime (the −12.6% case and −16.6% death deceleration
  in §3.1 are discussed **only** as evidence about *ascertainment*, not as a trajectory claim), or of
  cross-border spillover.

---

## 7. What changed versus the 2026-09-15 prior, and why

| quantity | prior (anchor 09-12 / 07-28) | this run (anchor 09-18 / 07-28) | dominant reason |
|---|---|---|---|
| DRC anchor | 09-12, 7200 / 3475 (sitrep N°121); recovered/isolation to 09-10 | **09-18, 7614 / 3676** (sitrep **N°127**), 4 days before forecast_date; recovered/isolation only to **09-16** (1798 / 905, mirror-corroborated) | Series extended 6 days; the last two days are sitrep-only and carry cases + deaths only |
| Data-quality regime | 23 consecutive days cases+deaths; one corrupt recovered value, quarantined | **29 consecutive days cases+deaths; 4/6 new days complete on all four; the "recovered = 7" defect recurred on four sitreps (N°121, 122, 124, 126)** — two mirror-overridden, one quarantined, one absent | Core metrics solid; the direct parse is unreliable on one auxiliary field |
| Prior's flagged test (its uncertainty #2) | "If the CFR starts rising next week, r_c should fall; if it stays flat, the hold is vindicated" | **Neither — the CFR fell** (de-lagged cohort 0.5210 -> **0.5147**; flow de-lagged 0.525 -> **0.404**) | A third outcome the prior did not enumerate; converted into a +0.7% ratio nudge, not a median move (§3.8) |
| Epidemic regime (ascertainment-relevant only) | cases +3.5%/wk, deaths +12.3%/wk | **cases −12.6%, deaths −16.6%** | First clear deceleration; reverses the direction of the lag bias in every flow estimator |
| DRC `CFR_obs` | 0.522 | **0.515** (−1.3%) | De-lagged cohort CFR broke a three-week plateau and fell; the flow estimators fell further, but the 14-day smoothed ratio is unchanged across two fortnights (0.49624 vs 0.49634), so only the cohort move is carried |
| DRC deaths r_d | 0.810 (1.23) | **0.804 (1.24)** | Base 0.955 x 0.808 + 0.042 = 0.81364; then +0.003 pipeline, +0.003 outcome/recovery recording, 0.000 no-outcome plateau, −0.004 possible confirmation bottleneck, −0.003 death-deceleration ambiguity, −0.003 69-day dark channel, −0.004 sweep clock (58 d), −0.002 parser defect = **−0.010** |
| DRC cases r_c | 0.590 (1.69) | **0.590 (1.69), held** | Identity r_c = r_d·p_true/CFR_obs: r_d −0.006 against a ratio nudge 0.7284 -> **0.7338**; the two cancel. p_true 0.3802 -> **0.3779** |
| DRC r_A | 0.955 | **0.955, held** | The no-outcome-share test's apparent deterioration (21-day excess 4.36 -> 5.23 pp) is an **incidence artefact** — falling incidence shrinks any fixed trailing window while the stock drains with a lag. Bracket low end slipped 0.931 -> 0.926, carried as width |
| DRC r_B | 0.805 | **0.808** | July-calibration stretch **narrowed** 1.797x -> **1.396x** as the death flow decelerated back toward the calibration period, partly offset by 6 more dark days |
| DRC intervals | cases 90% [0.400, 0.782]; deaths [0.650, 0.932] | **cases [0.392, 0.788]; deaths [0.638, 0.929]** | **Widened** (cases 0.382 -> **0.396**, deaths 0.282 -> **0.291**), reversing two weeks of trimming: the flow-CFR bracket blew out 0.014 -> **0.070** when incidence turned, and §3.5's wider-net-vs-bottleneck ambiguity is unresolvable in-repo |
| Uganda cases r_c | 0.870 (1.15) | **0.870 (1.15), held** | **Zero new Uganda information for a fourth week**: all 16 snapshot fields byte-identical, tested static at 3525, case series still 66 rows, as-of frozen **56** days. Low tail widened 0.612 -> **0.605**, less than last week because upstream pressure turned favourable (−11.9%) |
| Uganda deaths r_d | 0.920 (1.09) | **0.920 (1.09), held** | Same; "one missed death" weight held at 24%; low tail 0.710 -> **0.703** |
| Source reconciliation | No new conflict; channels staggered | **Two new conflicts (09-13, 09-15), both `recovered`, both `github_retained`** — parser-vs-mirror on the same INSP source, never on cases or deaths | Authority rule (national sitrep > aggregator) still applies at the anchor for cases/deaths; the mirror corroborates through 09-16 |

Method discipline: the core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check + queue
feasibility) is **unchanged** from the last seven runs, so the nine runs are directly comparable. No method
changes this run. One methodological *caveat* added rather than silently applied: the stationary
no-outcome-share test is now known to be biased by incidence turns, and its raw output this week was corrected
for that before use (§3.4).

---

## 8. Main uncertainties

1. **Wider net or confirmation bottleneck?** This is the dominant new uncertainty and it is **unresolvable in
   this repository**. Isolation stock +11.1% against confirmations −12.6% and a falling apparent CFR are
   jointly consistent with (a) genuinely wider detection (r_c up, r_d up) and with (b) a laboratory bottleneck
   (mostly backfill, but with a permanent r_d cost for suspects who die unswabbed). There is **no
   lab-turnaround field anywhere in `data/`** (§1.3, §3.7). Both readings are carried; the medians take a small
   step in the (b) direction for deaths and none for cases, and both intervals widen.
2. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo; interpolated
   between two in-repo anchors (Uganda 0.100 [0.018, 0.284] and DRC's own confirmed-case CFR 0.515).
   Everything in the DRC case row scales with it: p_true = 0.30 -> factor 2.14; p_true = 0.45 -> factor 1.42.
   The implied 90% band on p_true from my paired tails is 0.515 x (0.392/0.638) = **0.316** to
   0.515 x (0.788/0.929) = **0.437** [0.392/0.638 = 0.614420 ✓; 0.788/0.929 = 0.848224 ✓]; its lower edge sits
   above the Uganda benchmark's upper CI bound (0.284), so the two in-repo anchors are contiguous but not
   overlapping — the same mild tension flagged in prior runs.
3. **The CFR estimator bracket reopened.** Contemporaneous flow 0.4739 vs de-lagged flow 0.4044 — width
   **0.070**, five times last week's 0.014 — purely because incidence turned. `CFR_obs` therefore carries about
   ±7% (0.478 / 0.515 / 0.552). Sensitivity, holding r_d = 0.804 and p_true = 0.3779: CFR_obs = 0.478 ->
   r_c = 0.303832/0.478 = **0.636** (factor 1.57); CFR_obs = 0.552 -> 0.303832/0.552 = **0.550** (factor 1.82).
4. **r_A rests on an unobserved quantity, and its test is now known to be incidence-sensitive.** The stationary
   test needs the mean confirmation->outcome-recording lag, which the repo does not report; at 18 days it
   implies 8.5% unaccounted, at 24 days 2.4%, at 27 days none — and the "none" threshold moved 25 d -> 27 d
   this week purely because incidence fell. That single unknown spans r_A ≈ 0.93–0.99.
5. **Three surveillance channels are dark and getting darker.** Alert inflow and the investigation queue stop
   at 08-04 (**45** days, was 39); suspected deaths stop at 07-11 (**69** days, was 63); and recovered and
   isolation stop at 09-16 (2 days behind the anchor). The queue figure used in the §3.8 feasibility check
   (24288) is an extrapolation at +242.1/day, not an observation.
6. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r ≈ 0.941;
   flow reading -> 0.690–0.807. It is the widest single input to the deaths interval and has not been published
   for 69 days — though for the first time the death regime has drifted **back toward** its July calibration
   (stretch 1.797x -> 1.396x), which is why its centre moved up slightly.
7. **Is the death deceleration real, or is death booking slipping?** Deaths fell 16.6% against a flat source
   cohort. The counter-evidence is strong but indirect: total outcome booking is flat (65.25 vs 67.46/day) and
   recoveries **accelerated**, which a general recording stall would not produce. If next week's deaths jump
   back, part of this week's −0.006 on r_d should be given back; if they stay low, the fall is real and r_d
   should be revised **up** (fewer deaths to miss relative to the register's capacity).
8. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, insecure/M23
   zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or vaccination.**
   Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not by shifting
   medians. This remains the largest structural data gap for the deaths rows, and the reason the DRC deaths low
   tail (0.166) is longer than its high tail (0.125).
9. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths into
   the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94.
10. **Uganda is coarse, stale and possibly moot.** n = 20 with 2 deaths makes the death row integer-grained;
    the as-of date has not advanced in 56 days and the case series has gained no rows in eight weeks; and 37+
    consecutive zero-case days with all contacts closed mean Uganda may already have met an end-of-outbreak
    criterion (2 x the in-repo 21-day follow-up period from 2026-06-21 lands on 2026-08-02), in which case the
    whole Uganda block is retrospective rather than wrong. Nothing in the repo confirms a declaration.
11. **Published values are not immutable.** No core value was revised this week, but every de-lagged cohort
    here is computed on current values and a future revision would move them.
12. **The `recovered` field's parser defect recurred four times in six days.** It has never touched cases or
    deaths, and the combiner caught it every time, but it is a reminder that the direct-parse channel — the
    sole source for the two most recent anchor days — is not error-free.

---

## 9. Self-check performed

- Every row: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. **Pass**
  (min reporting_rate 0.392, max 0.982; min factor 1.02; max underreporting_rate 0.608).
- Coherence per (country, metric) at the median and all four bounds — `underreporting_rate = 1 −
  reporting_rate` exactly, and `underreporting_factor = 1/reporting_rate` to 2 dp, with tails inverted (the
  upper tail of `reporting_rate` is the lower tail of the other two):
  - **DRC cases:** 1/0.788 = 1.269036 -> **1.27**; 1/0.676 = 1.479290 -> **1.48**; 1/0.590 = 1.694915 ->
    **1.69**; 1/0.503 = 1.988072 -> **1.99**; 1/0.392 = 2.551020 -> **2.55**. Rates: 1−0.788 = 0.212;
    1−0.676 = 0.324; 1−0.590 = 0.410; 1−0.503 = 0.497; 1−0.392 = 0.608 ✓
  - **DRC deaths:** 1/0.929 = 1.076426 -> **1.08**; 1/0.865 = 1.156069 -> **1.16**; 1/0.804 = 1.243781 ->
    **1.24**; 1/0.734 = 1.362398 -> **1.36**; 1/0.638 = 1.567398 -> **1.57**. Rates: 0.071 / 0.135 / 0.196 /
    0.266 / 0.362 ✓
  - **Uganda cases:** 1/0.965 = 1.036269 -> **1.04**; 1/0.920 = 1.086957 -> **1.09**; 1/0.870 = 1.149425 ->
    **1.15**; 1/0.777 = 1.287001 -> **1.29**; 1/0.605 = 1.652893 -> **1.65**. Rates: 0.035 / 0.080 / 0.130 /
    0.223 / 0.395 ✓
  - **Uganda deaths:** 1/0.982 = 1.018330 -> **1.02**; 1/0.960 = 1.041667 -> **1.04**; 1/0.920 = 1.086957 ->
    **1.09**; 1/0.842 = 1.187648 -> **1.19**; 1/0.703 = 1.422475 -> **1.42**. Rates: 0.018 / 0.040 / 0.080 /
    0.158 / 0.297 ✓
  **Pass.**
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 12 rows, in every quantity's own orientation.
  **Pass.**
- 6 rows per country (3 quantities x 2 metrics), 12 data rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; **no** `horizon` or
  `days_from_anchor` column; rates to 3 dp, factors to 2 dp. **Pass.**
- No `reporting_rate` = 1.000 anywhere (max 0.982, an interval bound, not a median); per-country differences
  justified in §5.1 and per-metric differences in §5.2–§5.3. **Pass.**
- Country-specific anchors carried per row (DRC 2026-09-18, Uganda 2026-07-28); countries and metrics never
  merged. **Pass.**
- No existing `forecasts/underreporting/2026-09-22.csv` was overwritten (the directory previously held
  2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08 and 09-15 only), so no `_v2` suffix was required;
  likewise no existing `reasoning/2026-09-22_underreporting.md`. **Pass.**
- Source authority applied: at the DRC anchor the national-MoH sitrep (INSP N°127) is used for cases and
  deaths, with the aggregating mirror corroborating through 09-16; the recurring corrupt `recovered` field was
  overridden or quarantined and is never used as a count. No WHO/MoH-vs-aggregator conflict exists in the repo.
  **Pass.**
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, or the in-repo prior reasoning file. No external or remembered
  number is used; the only benchmark applied is derived in-repo and labelled in §4.1. **Pass.**
