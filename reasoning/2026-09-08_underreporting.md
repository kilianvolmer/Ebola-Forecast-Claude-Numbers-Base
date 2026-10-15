# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-09-08 (Tuesday; from run context — no clock available)
**Type:** present-state nowcast of the **permanent** undercount — confirmed cases and confirmed deaths that are
never captured in the reported series. Keyed to `anchor_date`. Explicitly **not** a +1..+4-week forecast of
counts, regime or spillover, and **not** late-reporting backfill (material that will eventually appear).
Where a signal mixes the two, I say so and carry only the never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-09-08.csv` (12 data rows = 2 countries x 2 metrics x 3 quantities)
**Prior companion:** `reasoning/2026-09-01_underreporting.md` — used as a **prior, not copied**; every number
below is re-derived from the data files. §7 states what moved and why.

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected in isolation, suspected under investigation; 2026-05-14 -> **2026-09-05** (107 dated rows; **7 new rows** 08-31…09-05 plus 08-30, and a **full repair of 08-21…08-30**) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date` **2026-09-05** for **all four** core indicators: cases **6604**, deaths **3175**, recovered **1548**, isolation **851**. Suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `insp_fallback` = sitrep **N°114 of 05-09-2026** (`post_url` .../sitrep-n114-mvebdb-06-09-2026/), `grid_indicators_found` = the **four core indicators**, `missing_columns` = the three suspected/investigation fields. `github_parser_conflicts` + `insp_parser_preferred_overrides` = the source-reconciliation record (§1.2) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28** only (still no third row). **All 16 fields on the 07-28 row are byte-identical to the last two weeks**, including `total_persons_tested` = 3525. Both rows: 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows, unchanged for a **sixth** week); last new case 2026-06-21; every row 06-22…07-28 reads `0,20` |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "**Updated 42 days ago**" (was 35), `case_series_end` 2026-07-28, `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` 20, `latest_total_persons_tested` **3525** (unchanged) |
| `data/processed/outdated_INSP_reports.csv` | Still exactly **3** superseded sitrep PDFs, newest `moved_at` 2026-07-28 -> **no republication event in 42 days**; used qualitatively only |
| `reasoning/2026-09-01_underreporting.md` | Prior (DRC r_c 0.575 / r_d 0.790; Uganda 0.870 / 0.920), its `CFR_obs` = 0.528, its `p_true` = 0.3843, its 07-22 dump sizing (289 cases / 196 deaths), its Uganda binomial benchmark, and — critically — its **five column reconstructions** and its **exclusion of the 08-30 row**, all of which can now be checked against published values (§1.1) |
| `reasoning/2026-09-01_future-underreporting.md` | Companion **backfill** run; read only to keep the permanent/recoverable split explicit (its `still_unreported_fraction` at +4 weeks = DRC cases **0.041** (90% 0.012–0.110), deaths **0.066** (0.020–0.152); Uganda cases **0.035**, deaths **0.045** — a *bridge*, not an ascertainment estimate) |

### 1.1 Data-quality events this week — the column-swap defect is GONE and five reconstructions were validated

**The single biggest event of this run is that the DRC pipeline repaired itself completely.** Every row from
08-21 to 09-05 — **16 consecutive days** — now carries all four core indicators (cases, deaths, recovered,
isolation) with no blanks and no column swaps. For the first time in seven runs no reconstruction is needed
anywhere in the recent window.

**All five of the prior run's reconstructions were confirmed exactly by subsequent publication:**

| date | prior run's reconstruction | now published in the CSV | verdict |
|---|---|---|---|
| 08-21 | cases **5458**, deaths **2606** | `5458,2606,1182,,,798,` | **exact** |
| 08-23 | deaths **2680**, recovered **1215**, no case value | `5584,2680,1215,,,846,` | **exact** (case value 5584 now supplied) |
| 08-27 | deaths **2824**, recovered **1318**, no case value | `5863,2824,1318,,,795,` | **exact** |
| 08-29 | deaths **2911**, recovered **1366**, no case value | `6041,2911,1366,,,619,` | **exact** |
| 08-30 | **row excluded as a parsing artefact** (`39` and `6100` in impossible columns); soft, explicitly non-load-bearing note that "6100 is most plausibly cumulative confirmed cases" | `6100,2950,1383,,,814,` | **exclusion was right; the soft reading of 6100 was right; the `39` was spurious and is gone** |

That is 5 for 5 on the monotonicity-forced reconstruction rule and a correct decision to quarantine the one
genuinely corrupt row. The rule is now validated on **six** occasions across two runs (08-22 last week, these
five this week). Methodologically this matters here because it is direct in-repo evidence that the historical
holes in this series were **scraper** defects, not surveillance failures — i.e. they were *backfill*, not
permanent loss. That argument is what licenses the upward moves in §3.8.

**One genuine value revision.** 08-25 deaths changed **2755 -> 2744** (−11). This is not a scraper artefact but
an explicit source reconciliation, recorded in the metadata (§1.2). The series remains monotone
(2715 at 08-24 -> **2744** -> 2786 at 08-26 ✓). Every de-lagged cohort that used 08-25 deaths is recomputed
below with 2744.

**One prior-run arithmetic correction.** The prior's weekly table used "08-08 = 4209" for cases; 4209 is the
**08-07** value. The repo's 08-08 row is `4294,1960,828,1282,,595,` (parser-preferred override, §1.2).
All windows below use 4294 / 1960 for 08-08.

**Dark channels, now darker.**
- `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation`: `latest_date`
  **2026-08-04** (270 and 13393). 08-04 -> 09-05 = **32 days** stale (was 24). Alert inflow and queue depth
  carry no new information for a **fifth** consecutive week.
- `national_cumulative_suspected_deaths`: last value **91 on 2026-07-11**. 07-11 -> 08-11 = 31 d; 08-11 -> 09-05
  = 25 d; total **56 days** stale (was 48), and in `missing_columns` for every fallback since.
- Minor oddity: the `insp_fallback` block for 09-05 lists `grid_indicators_found` = the four core indicators but
  carries an **empty `values` map**. Most plausibly no injection was required because the mirror already held
  09-05; I do not lean on it either way — the anchor comes from the mirror's per-indicator `latest_date`.

**Uganda produced no new information at all, for a second consecutive week.** All 16 snapshot fields
byte-identical; case series still 66 rows ending 07-28; `dashboard_updated_relative` advanced 35 -> **42 days**
(07-28 + 42 = 2026-09-08 = `forecast_date`, so the scrape ran today and still found the as-of date at 07-28).

### 1.2 Source-agreement / authority check — an explicit reconciliation this week

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs (`INRB-UMIE/BDBV2026-Data`) and a direct parse of the INSP sitrep PDF grid. The
metadata records every same-date conflict and its resolution:

- On the large majority of conflict dates the **mirror is retained**, and inspection shows why: the parser
  values there are obviously corrupt (e.g. 05-28 recovered `1000001`, 05-29 deaths `2026`, 07-27 deaths `3360`
  = that date's *case* count, 08-15 isolation `4`). `resolution: github_retained` is correct on all of these.
- On exactly **two** dates the resolution is `parser_preferred_override`, i.e. the **direct national sitrep read
  wins over the mirror** — `2026-08-08` (cases 4209 -> **4294**, deaths 1916 -> **1960**; sitrep N°86) and
  `2026-08-25` (deaths 2755 -> **2744**; sitrep N°103), both flagged "parser preferred for known GitHub/INSP
  same-date conflict".

This is the authority rule applied inside the repo: where a national-MoH sitrep and an aggregating mirror
disagree on a matching date and the sitrep value is coherent, the sitrep is adopted. **I adopt the repo's
resolutions unchanged** (08-08 = 4294/1960; 08-25 deaths = 2744). Note the mirror is itself an INSP-sitrep
product, so this is a mirror-vs-source question, not a WHO/MoH-vs-aggregator question. Uganda has a single
national-MoH dashboard source; its snapshot CSV, case series and metadata agree exactly (20 cases, 2 deaths,
3525 tested, as-of 2026-07-28). **No aggregator-vs-MoH conflict exists anywhere in the repo.**

### 1.3 Benchmark availability — stated plainly

There is **no external expected-BDBV-CFR band anywhere in this repository.** `Grep` over `data/` for
`burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|probable` (case-insensitive)
returns **0 matches across 0 files** — re-run this week, same result. The only CFR benchmark applied below is
derived **inside the repo** — Uganda's fully-resolved cohort CFR of 2/20 (§4.1) — and it is labelled and treated
as highly uncertain (n = 20). No remembered or outside number is used anywhere in this file.

---

## 2. Frame

### 2.1 Countries in / out

**Included — DRC.** Large and active transmission: 8 confirmed cases on 2026-05-14 -> **6604** on 2026-09-05;
**+659** confirmed cases and **+313** confirmed deaths in the 8 days since the prior anchor (08-28).

**Included — Uganda, with the same standing caveat.** `local_cases` = 5 alongside `imported_cases` = 15, i.e.
documented in-country onward transmission, so this is **not** a single-imported / recovered / medevac-only
situation and is not excludable on that ground. But Uganda's own transmission is, on the data, **over or
dormant**: `new_confirmed_cases` = 0 on every one of the **37** consecutive observed days 2026-06-22 ->
2026-07-28 (06-22…06-30 = 9 days, 07-01…07-28 = 28 days, 9 + 28 = 37 ✓), `active_contacts_under_follow_up` = 0,
`current_admissions` = 0, all outcomes resolved (18 + 2 = 20). For a **sixth** consecutive week the case series
received no new days (`case_series_rows` still 66, `case_series_end` still 07-28). The Uganda rows are therefore
a **retrospective ascertainment statement about the cumulative 20 cases / 2 deaths as of 2026-07-28**, not a
statement about an ongoing epidemic.

**Excluded.** None on the medevac/imported rule: no third country appears anywhere in `data/processed/`, so
there is no imported-only or medevac-only jurisdiction in the repo to drop. (Uganda's 15 imported cases sit
*inside* an included country alongside 5 locally acquired ones; they are not a separate excludable
jurisdiction.) Stated explicitly as instructed.

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-09-05** — newest reliable counts in the repo: **6604 confirmed cases, 3175
  confirmed deaths**, 1548 recovered, 851 in isolation. All four are the mirror's per-indicator `latest_date` =
  2026-09-05 / `latest_value`, and all four are independently listed in `grid_indicators_found` for sitrep
  **N°114 of 05-09-2026** — i.e. the anchor is corroborated by both in-repo channels and needs **no**
  reconstruction. **Three** days before `forecast_date`, the closest anchor of any run so far.
  Monotone from 08-28 (5945 / 2862 / 1327 / 896).
- **Uganda: `anchor_date` = 2026-07-28** — `dashboard_as_of_date` and `case_series_end`: **20 confirmed cases,
  2 deaths**, 18 recoveries, 3525 persons tested. **Forty-two** days before `forecast_date`, confirmed by
  `dashboard_updated_relative` = "Updated 42 days ago" (07-28 + 42 = 09-08 exactly).

**Calendar check, anchored on an in-repo string.** `dashboard_as_of_text` = "Tuesday, 28 July 2026" fixes
07-28 = Tuesday. 2026 is not a leap year (2026/4 = 506.5), so day-of-year(07-28) = 31+28+31+30+31+30+28 = 209.
day-of-year(09-05) = 31+28+31+30+31+30+31+31+5 = **248**; 248 − 209 = 39; 39 mod 7 = 4; Tuesday + 4 =
**Saturday** -> 2026-09-05 is a Saturday. day-of-year(09-08) = 251; 251 − 209 = 42; 42 mod 7 = **0** ->
**Tuesday** ✓, consistent with the Tuesday cadence of all seven runs (07-28, 08-04, 08-11, 08-18, 08-25,
09-01, 09-08). Back-solving: 209 − 1 = 208; 208 mod 7 = 5; Tuesday − 5 = **Thursday** = 2026-01-01 ✓.

Suspected cases / under-investigation are current only to **08-04** and suspected deaths to **07-11**; each
staleness gap is handled where that indicator is used.

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities at the anchor (2026-09-05)

- Confirmed cases C = **6604**; confirmed deaths D = **3175**; recovered R = **1548**; in isolation **851**.
- Crude cumulative CFR = 3175 / 6604 = **0.480770**
  [6604 x 0.48 = 3169.92; 6604 x 0.0007 = 4.6228; 6604 x 0.00007 = 0.46228; sum = 3175.005 ✓]
- Resolved outcomes = 3175 + 1548 = **4723**; confirmed cases with no recorded outcome = 6604 − 4723 = **1881**
  = 1881/6604 = **28.48%** [6604 x 0.2848 = 1880.82; +0.18/6604 = 0.000027 -> 0.284827 ✓].
- No-outcome share over time: 38.25% (07-25) -> 33.29% (08-11) -> 31.95% (08-15) -> **30.72%** (08-20, =
  1651/5375) -> **29.54%** (08-28, = 1756/5945) -> **28.48%** (09-05). **Ninth consecutive fall** — outcome
  recording is genuinely and steadily improving.
- Pooled resolved-outcome CFR (known biased **up**) = 3175/4723 = **0.6722**
  [4723 x 0.672 = 3173.86; +1.14/4723 = 0.000241 -> 0.672241 ✓], down from 0.6832 (08-28) and 0.6866 (08-20).

**Increments since the prior anchor (08-28 -> 09-05, 8 days):** cases **+659** (82.375/day), deaths **+313**
(39.125/day), recovered **+221** (27.625/day). [659/8 = 82.375 ✓; 313/8 = 39.125 ✓; 221/8 = 27.625 ✓]
Incremental CFR over that span = 313/659 = **0.4750** [659 x 0.475 = 313.03 ✓].

**Daily increments in the new window** (no reconstructions needed anywhere — all values published):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ recovered | isolation |
|---|---|---|---|---|---|---|---|
| 08-28 (prior anchor) | 5945 | — | 2862 | — | 1327 | — | 896 |
| 08-29 | 6041 | +96 | 2911 | +49 | 1366 | +39 | 619 |
| 08-30 | 6100 | +59 | 2950 | +39 | 1383 | +17 | 814 |
| 08-31 | 6186 | +86 | 3007 | +57 | 1409 | +26 | 830 |
| 09-01 | 6250 | +64 | 3039 | +32 | 1439 | +30 | 869 |
| 09-02 | 6342 | +92 | 3072 | +33 | 1475 | +36 | 770 |
| 09-03 | 6436 | +94 | 3095 | +23 | 1495 | +20 | 738 |
| 09-04 | 6522 | +86 | 3134 | +39 | 1516 | +21 | 817 |
| **09-05 (anchor)** | **6604** | **+82** | **3175** | **+41** | **1548** | **+32** | **851** |

[Case increments: 96+59+86+64+92+94+86+82 = **659** = 6604 − 5945 ✓.
Death increments: 49+39+57+32+33+23+39+41 = **313** = 3175 − 2862 ✓.
Recovered increments: 39+17+26+30+36+20+21+32 = **221** = 1548 − 1327 ✓.
Case rates span 59–96 against a window mean of 659/8 = 82.375; largest single day 96/82.375 = **1.166x**.
**No reconciliation dump in this window** — compare 07-22's 4.59x (§3.2).]

### 3.1 Signal A — case bookings re-accelerated while death bookings did not (direction: reported < true for cases; the driver eases again)

Trailing 7-day increments, computed at every day of the new window (both endpoints published for all of them):

| 7-day window ending | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|
| 08-28 | 5945 − 5458 = **487** | 2862 − 2606 = **256** | 256/487 = **0.5257** |
| 08-29 | 6041 − 5514 = **527** | 2911 − 2642 = **269** | 269/527 = **0.5104** |
| 08-30 | 6100 − 5584 = **516** | 2950 − 2680 = **270** | 270/516 = **0.5233** |
| 08-31 | 6186 − 5656 = **530** | 3007 − 2715 = **292** | **0.5509** |
| 09-01 | 6250 − 5713 = **537** | 3039 − 2744 = **295** | **0.5493** |
| 09-02 | 6342 − 5794 = **548** | 3072 − 2786 = **286** | **0.5219** |
| 09-03 | 6436 − 5863 = **573** | 3095 − 2824 = **271** | 271/573 = **0.4730** |
| 09-04 | 6522 − 5945 = **577** | 3134 − 2862 = **272** | 272/577 = **0.4714** |
| **09-05 (anchor)** | 6604 − 6041 = **563** | 3175 − 2911 = **264** | 264/563 = **0.4689** |

[Checks: 573 x 0.4730 = 271.03 ✓; 577 x 0.4714 = 272.00 ✓; 563 x 0.4689 = 264.00 ✓; 516 x 0.5233 = 270.02 ✓.]

Three-point means, anchor end vs a week earlier:
- **Cases:** (573 + 577 + 563)/3 = 1713/3 = **571/week = 81.6/day**, against (487 + 527 + 516)/3 = 1530/3 =
  **510/week = 72.9/day** -> **+12.0%** (571/510 = 1.1196).
- **Deaths:** (271 + 272 + 264)/3 = 807/3 = **269/week = 38.4/day**, against (256 + 269 + 270)/3 = 795/3 =
  **265/week = 37.9/day** -> **+1.5%**.
- **Incremental CFR:** (0.4730 + 0.4714 + 0.4689)/3 = 1.4133/3 = **0.4711**, against
  (0.5257 + 0.5104 + 0.5233)/3 = 1.5594/3 = **0.5198** -> **−9.4%** (0.4711/0.5198 = 0.9063).

**So last week's "sustained deceleration" has reversed for cases and continued for deaths.** Case bookings went
72.9 -> 81.6/day; death bookings 37.9 -> 38.4/day. Non-overlapping weeks tell the same story: 08-15->08-22
569 cases / 317 deaths; 08-22->08-29 527 / 269; 08-29->09-05 563 / 264 — cases flat-to-up at ~80/day, deaths
falling 45.3 -> 38.4 -> 37.7/day.

**Direction-of-bias argument, applied consistently.** Under *acceleration* an incremental death:case ratio is
biased **down** (the death numerator belongs to a *smaller*, earlier case cohort) — the mirror image of last
week's argument. De-lagging explicitly (deaths in a 7-day window vs cases in the same-length window shifted
back 6 days):
- deaths 08-29…09-05 (**264**) vs cases 08-23…08-30 (6100 − 5584 = **516**) -> 264/516 = **0.5116**
  [516 x 0.5116 = 263.99 ✓]
- deaths 08-28…09-04 (**272**) vs cases 08-22…08-29 (6041 − 5514 = **527**) -> 272/527 = **0.5161**
  [527 x 0.5161 = 271.99 ✓]

Mean **0.5139** — far *above* the contemporaneous 0.4711, confirming the direction of the bias. So the apparent
confirmed-case CFR is bracketed **[0.471, 0.514]** by these two estimators (last week the same pair read
[0.450, 0.526]; the bracket has narrowed and its centre barely moved: 0.4925 vs 0.488).

Two checks before I lean on it:
1. **Is the re-acceleration in cases real, or a publication artefact?** It cannot be a *hole-filling* artefact,
   because there are no holes: 16 consecutive days with all four indicators (§1.1) and case rates 59–96 with
   largest day only 1.166x the mean. It is a real increase in *bookings*.
2. **Is it more transmission, or a wider net?** The discriminating fact is that **deaths did not follow**:
   over the same 8 days the 7-day death total went 256 -> 264 (+3%) while cases went 487 -> 563 (+16%), and the
   death series actually *peaked* mid-window (295 in the window ending 09-01) and then fell to 264. With a
   case->death lag of ~6 days (the lag that makes the de-lagged cohort estimator consistent, §3.4), the earlier
   part of the case rise has already had time to show up in deaths and has not. That pattern is more consistent
   with **detection reaching less-severe or earlier-stage infections** than with a purely transmission-driven
   rise. Corroborating: the isolation stock stayed flat (§3.5) while confirmations rose — suspects are being
   *converted* faster, not piling up.
   Caveat, stated because it cuts the other way: 6 days is short, so a genuine transmission uptick would still
   be only partly visible in deaths. I therefore credit this at **part strength** and treat the reading as
   indirect.

Net: direction is still firmly reported < true for cases, and the elevated-apparent-CFR driver eases a little
further.

### 3.2 Signal B — count-harmonisation sweeps: kept demoted to direction + metric-ordering only

The 2026-07-22 event, re-derived from the CSV. Baseline from the nine non-dump flanking days 07-18…07-21 and
07-23…07-27:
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

**Sweep clock: 07-22 -> 09-05 = 45 days** (07-22 -> 08-22 = 31 d; 08-22 -> 09-05 = 14 d) against a visible
inter-sweep cadence of 32 / 7 / 16 days (mean ≈ 18). Pro-rating the last full inter-sweep interval would now
imply 45/16 x 11.40% = **32.1%** of cases and 45/16 x 18.97% = **53.4%** of deaths held-but-unprinted
[2.8125 x 11.40 = 32.06; 2.8125 x 18.97 = 53.35 ✓]. **A 53% held death stock is not credible**, and this week
the evidence against it is stronger than last week's: (i) 16 consecutive fully-populated daily rows with no
event above 1.17x the local mean; (ii) **five separate holes were filled by ordinary publication**, exactly as
reconstructed (§1.1) — the system reconciles continuously rather than in sweeps; (iii) the companion backfill
run puts the *permanent* residue at 0.041 (cases) / 0.066 (deaths). **Signal B therefore contributes direction
and metric ordering only (deaths ~1.66x more under-ascertained than cases in depth), and no magnitude.**

### 3.3 Signal C — the suspected-death channel, now dark for 56 days (direction: reported < true; deaths only; ambiguous magnitude, un-narrowable)

`national_cumulative_suspected_deaths` still stops at **2026-07-11, value 91** — **56 days** stale at the
anchor. Because the reported metric is **confirmed** deaths only, probable Ebola deaths are structurally
excluded from the numerator forever unless a swab is obtained.

The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then 64, 49, 54, 35, …), so
despite its name it is a periodic count and admits two readings. Both re-computed from the CSV:

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths. As a share of same-day confirmed
deaths, all 11 July dates available:
41/452 = 0.090708; 63/473 = 0.133192; 67/492 = 0.136179; 110/506 = 0.217391; 23/521 = 0.044146;
70/580 = 0.120690; 92/600 = 0.153333; 60/625 = 0.096000; 81/648 = 0.125000; 91/672 = 0.135417;
91/702 = 0.129630. Sum = **1.381686**; mean = 1.381686/11 = **0.125608**.
If roughly half that pool is truly Ebola and never confirmed, missed deaths ≈ 6.28% of confirmed ->
r from this channel ≈ 1/1.0628 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum
= 41+63+67+110+23+70+92+60+81+91+91 = **789**; mean **71.727 per report**. New confirmed deaths 07-01…07-11 =
(702 − 438)/11 = **24.0/day**, so the flagged-death flow is **71.727/24.0 = 2.989x** the confirmed-death flow.
If only 8–15% of that flow is true Ebola never confirmed: 0.08 x 71.727 = 5.74/day and 0.15 x 71.727 =
10.76/day missed -> r ≈ 24/29.74 = **0.807** down to 24/34.76 = **0.690**.

The two readings straddle **0.690–0.941**; midpoint (0.690 + 0.941)/2 = **0.8155**.

Two offsetting changes this week: (i) the extrapolation stretch from the July calibration is
38.4/24.0 = **1.600x** (last week 1.59x, before that 1.93x and 2.4x) — the current regime remains close to the
calibration period; against which (ii) the channel is 8 days darker still. **Adopted centre 0.805** — a token
+0.005 toward the arithmetic midpoint, effectively held for a fourth run, and still the widest single input to
the deaths interval.

### 3.4 Signal D — the observed confirmed-case CFR, de-lagged and re-derived

**De-lagged cohort CFRs** (cumulative cases reported by T vs cumulative deaths reported by T+6; all values
published, none reconstructed):

| cohort T | cases by T | deaths by T+6 | CFR | arithmetic check |
|---|---|---|---|---|
| 08-25 | 5713 | 3007 (08-31) | **0.5264** | 5713 x 0.526 = 3005.04; +2.0/5713 = 0.00035 -> 0.52635 ✓ |
| 08-26 | 5794 | 3039 (09-01) | **0.5245** | 5794 x 0.524 = 3036.06; +2.94/5794 = 0.00051 -> 0.52451 ✓ |
| 08-27 | 5863 | 3072 (09-02) | **0.5240** | 5863 x 0.5239 = 3071.63; +0.37/5863 = 0.00006 -> 0.52396 ✓ |
| 08-28 | 5945 | 3095 (09-03) | **0.5206** | 5945 x 0.52 = 3091.40; +3.6/5945 = 0.00061 -> 0.52061 ✓ |
| 08-29 | 6041 | 3134 (09-04) | **0.5188** | 6041 x 0.5188 = 3134.07 ✓ |
| 08-30 | 6100 | 3175 (09-05) | **0.5205** | 6100 x 0.5205 = 3175.05 ✓ |

Mean = (0.5264 + 0.5245 + 0.5240 + 0.5206 + 0.5188 + 0.5205)/6 = **3.1348**/6 = **0.5225**.

Last week's six cohorts (08-17…08-22), **recomputed with the corrected 08-25 deaths value 2744**:
0.5250 (2680/5105), 0.5213 (2715/5208), **0.5187** (2744/5290 — was 0.5208 on the superseded 2755), 0.5183
(2786/5375), 0.5174 (2824/5458), 0.5190 (2862/5514). Mean = 3.1197/6 = **0.5200**.

> **The de-lagged cohort CFR is FLAT: 0.5200 -> 0.5225 (+0.5%).** This is the run's most important
> discipline point. Last week's narrative of a falling CFR was carried mainly by the *contemporaneous*
> incremental estimator; that estimator has fallen further (0.5198 -> 0.4711) but is now **downward**-biased by
> re-acceleration (§3.1). The lag-corrected estimators — the ones whose bias is small in this regime — say the
> case-fatality among **confirmed** cases has not changed.

*Bias note, stated symmetrically.* Under near-flat incidence and a ~6-day confirmation->death lag, cumulative
deaths by T+6 ≈ CFR x cumulative cases by T, so this estimator is approximately unbiased; if the true mean lag
is longer than 6 days it is biased **down**. The weekly case ratio is now 571/510 = **1.120** (roughly +12%/week,
i.e. near-flat to mildly rising), so the residual bias is small in either direction — which is why I let this
estimator carry the most weight.

**Crude CFR has peaked and turned down.** 0.4552 (08-08) -> 0.4702 (08-15) -> 0.4757 (08-20) -> **0.4814**
(08-28) -> 0.4819 (08-29) -> 0.4836 (08-30) -> **0.4861** (08-31, the maximum) -> 0.4862 (09-01) -> 0.4846
(09-02) -> 0.4809 (09-03) -> 0.4805 (09-04) -> **0.4808** (09-05).
08-28 -> 09-05: (0.480770 − 0.481413)/8 = **−0.00008/day**, against **+0.000712/day** last week and
**+0.001110/day** the week before. **The eight-week climb has stopped**; the cumulative crude CFR is flat with a
local maximum at 08-31. That matters because it means the right-censoring wedge between the crude CFR and the
true confirmed-case CFR has stopped widening — so the upward censoring allowance I add to the crude reading
should shrink.

**Flow resolved-outcome CFR — collapsing toward the de-lagged level.** Deaths ÷ (deaths + recoveries) booked in
the trailing 7 days:
- week ending 08-22: 317 deaths, recovered 1200 − 1061 = 139 -> 317/456 = **0.6952**
- week ending 08-29: 269 deaths, recovered 1366 − 1215 = 151 -> 269/420 = **0.6405**
- week ending 09-05: 264 deaths, recovered 1548 − 1366 = 182 -> 264/446 = **0.5919**
[456 x 0.6952 = 317.01 ✓; 420 x 0.6405 = 269.01 ✓; 446 x 0.5919 = 263.99 ✓]
The known-upward-biased resolved-outcome family is converging down onto ~0.52 from above, from three different
directions (pooled 0.6866 -> 0.6832 -> **0.6722**; flow 0.6952 -> 0.6405 -> **0.5919**). Recovery recording is
catching up with death recording.

**14-day smoothed incremental** 08-22 -> 09-05: cases 6604 − 5514 = **1090** (77.86/day), deaths 3175 − 2642 =
**533** (38.07/day), ratio 533/1090 = **0.4890** [1090 x 0.489 = 533.01 ✓].

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.520**, plausible range **[0.490, 0.560]**
> (six de-lagged cohorts averaging **0.5225**, now near-unbiased; de-lagged incremental **0.5139**;
> contemporaneous incremental **0.4711** and 14-day smoothed **0.4890**, both downward-biased under
> re-acceleration; crude **0.4808** as a right-censored floor that has stopped rising; flow resolved-outcome
> **0.5919** and pooled resolved-outcome **0.6722** as falling upper bounds).
> Prior adopted 0.528 — a **−1.5%** move, driven almost entirely by the crude CFR peaking (a smaller censoring
> allowance is now needed on top of the de-lagged reading), **not** by any change in the de-lagged level, which
> is flat.

**Sub-signal for deaths — within-register death recording (r_A), on a new method.**

*The prior method has broken and I am retiring it, explicitly.* The 07-22 cohort estimator (cases 2905; deaths
by 07-28 interpolated between 07-27 = 1487 and 07-30 = 1587 as 1487 + 100/3 = **1520.3**) now reads, at **45
days** maturity: literal resolved = 1520.3 + 1548 = **3068.3** = **105.6%** of the 2905-case cohort. Over 100%
is arithmetically impossible for a single cohort, so the over-credit from post-07-22 confirmations now dominates
completely. Sizing it: cases confirmed 07-23…08-15 alone = 4945 − 2905 = **2040**, whose expected survivors at
CFR 0.520 are 2040 x 0.48 = **979** — comparable to the entire recorded recovery total of 1548. Under an
over-credit bracket the unaccounted share swings 5.0% (at 20% post-cohort) / 10.4% (30%) / 15.7% (40%)
[credited recoveries 1238.4 / 1083.6 / 928.8; resolved 2758.7 / 2603.9 / 2449.1; unaccounted 146.3 / 301.1 /
455.9; ÷2905 = 5.04% / 10.36% / 15.69%; checks 2905 x 0.0504 = 146.4 ✓, x 0.1036 = 300.96 ✓, x 0.1569 = 455.8 ✓],
i.e. the estimator now spans r_A ≈ 0.90–0.97 and is uninformative. **Demoted.**

*Replacement: a stationary no-outcome-share test on the whole register.* Under perfect outcome recording, the
stock of cases with no recorded outcome should equal the cases confirmed within the last ~(mean time from
confirmation to outcome recording) days. Observed stock share = **28.48%**. Cases confirmed in the trailing
window, from the CSV:

| trailing window | cases confirmed | share of 6604 | implied excess over the observed 28.48% |
|---|---|---|---|
| 18 d (08-18 -> 09-05) | 6604 − 5208 = 1396 | **21.14%** | 28.48 − 21.14 = **7.34 pp** |
| 21 d (08-15 -> 09-05) | 6604 − 4945 = 1659 | **25.12%** | **3.36 pp** |
| 24 d (08-12 -> 09-05) | 6604 − 4665 = 1939 | **29.36%** | **−0.88 pp** (none) |

[6604 x 0.2114 = 1396.1 ✓; 6604 x 0.2512 = 1658.9 ✓; 6604 x 0.2936 = 1938.9 ✓]

So the **permanently unaccounted** share of confirmed cases is bracketed **0–7.3%, centre ~4.5%**, depending on
the true mean time-to-outcome-recording, which the repo does not report. Converting to missed deaths, with the
share of the truly-lost who died set at 25% / 33% / 45% (abscondment and community death skew this up; many
"lost" are simply survivors whose discharge was never recorded):

| unaccounted share | count | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 132 | 25% | 33 | 3175/3208 = **0.990** [3208 x 0.9897 = 3175.0 ✓] |
| 4.5% | 297 | 33% | 98 | 3175/3273 = **0.970** [3273 x 0.97006 = 3175.0 ✓] |
| 8.0% | 528 | 45% | 238 | 3175/3413 = **0.930** [3413 x 0.9303 = 3175.1 ✓] |

*Consistency cross-check that the register does not force a loss.* At CFR_obs = 0.520, expected eventual deaths
= 6604 x 0.520 = **3434** (recorded 3175 = **92.4%**) and expected eventual recoveries = 6604 x 0.48 = **3170**
(recorded 1548 = **48.8%**); pending 259 deaths + 1622 recoveries = **1881** = exactly the observed no-outcome
stock. Deaths precede recoveries, so this ordering is expected — the point is that the aggregate arithmetic is
fully satisfiable with **no** lost outcomes at all, so within-register loss must be inferred from quality
signals rather than forced.

> **r_d given confirmation ("within-register death recording") ≈ 0.928–0.975, centre ~0.950** — effectively
> **held** at last week's 0.945–0.950 rather than raised to the new method's 0.970 centre, because the method
> itself changed and the retired estimator, taken at 30–40% over-credit, would argue for 0.90–0.93. The
> difference between the two methods is carried as interval width, not as a median move. Corroborated by the
> ninth consecutive fall in the no-outcome share (30.72% -> 29.54% -> **28.48%**) and by the pooled and flow
> resolved-outcome biases both shrinking (§3.4).

### 3.5 Signal E — capacity: isolation stock flat, isolation-per-case retraced (direction: level still favourable, momentum negative)

`national_suspected_cases_in_isolation`, published on **every** day of the window: 896 (08-28), 619 (08-29),
814 (08-30), 830 (08-31), 869 (09-01), 770 (09-02), 738 (09-03), 817 (09-04), **851** (09-05, = the mirror
`latest_value`).

7-day means: 08-30…09-05 = (814+830+869+770+738+817+851)/7 = **5689**/7 = **812.71**; 08-23…08-29 =
(846+792+770+843+795+896+619)/7 = **5561**/7 = **794.43** -> stock **+2.3%**, i.e. flat.
(The 619 on 08-29 is a one-day dip that recovers immediately; treated as noise.)

Suspects in isolation per weekly confirmed case (stock at T ÷ cases booked in the 7 days ending T):

| date | isolation stock | cases in prior 7 d | per weekly case | check |
|---|---|---|---|---|
| 08-11 | 570 | 4566 − 3973 = 593 | **0.961** | 593 x 0.961 = 569.9 ✓ |
| 08-20 | 737 | 5375 − 4727 = 648 | **1.137** | 648 x 1.1373 = 736.97 ✓ |
| 08-25 | 770 | 5713 − 5208 = 505 | **1.525** | 505 x 1.525 = 770.1 ✓ |
| 08-26 | 843 | 5794 − 5290 = 504 | **1.673** | 504 x 1.673 = 843.2 ✓ |
| 08-28 | 896 | 487 | **1.840** (series maximum) | 487 x 1.840 = 896.1 ✓ |
| 09-03 | 738 | 573 | **1.288** | 573 x 1.288 = 737.8 ✓ |
| 09-04 | 817 | 577 | **1.416** | 577 x 1.416 = 817.0 ✓ |
| **09-05 (anchor)** | **851** | **563** | **1.512** | 563 x 1.512 = 851.3 ✓ |

Three-point mean at the anchor = (1.288 + 1.416 + 1.512)/3 = 4.216/3 = **1.405**, against last week's
**1.679** -> **−16.3%** (1.405/1.679 = 0.8368). But still **+23.6%** on the 08-20 reading (1.405/1.137 = 1.236)
and **+46.2%** on 08-11 (1.405/0.961 = 1.462).

**Reading.** Last week this was the decisive positive (a record 1.840 while incidence fell). It has partially
retraced — not because capacity shrank (the stock is flat at ~813) but because case bookings rose 12%. The
*level* remains historically favourable; the *momentum* is negative. Net: **no upward credit this week, a small
debit for the retrace.**

**Two-sided caveat, restated.** A rising suspected-in-isolation stock can mean a wider net (ascertainment up)
or suspects accumulating because laboratory confirmation is slow (a **backfill** mechanism, not permanent
loss). This week the stock is flat while confirmations rose 12% — i.e. throughput up — which is the reading
that favours ascertainment, and which also means part of the extra confirmations are *realised backfill*
(previously-missing cases now captured). Realised backfill **is** an ascertainment improvement for a
present-state nowcast, so it counts here; unrealised backfill does not, and belongs to the companion run.

**The investigation queue channel is dark for 32 days** (13393 at 08-04). Its last contemporaneous reading was
13393/3973 = **3.371** pending per confirmed case. Computing it against the anchor gives 13393/6604 = 2.028, an
**artefact** of a frozen numerator over a growing denominator, which I do not treat as evidence. Last measured
queue growth: 12010 (07-25) -> 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 32 days from 08-04
gives 13393 + 32 x 242.1 = 13393 + 7747 = **21140** (used only for the feasibility check in §3.8, flagged as
extrapolation).

### 3.6 Signal F — reporting-system state (direction: strongly positive; the week's decisive signal)

Positives, all verifiable in-repo:
- **16 consecutive daily rows (08-21…09-05) with all four core indicators complete.** The deaths-column drop
  defect that afflicted 3 of 7 days last week and 4 of 7 the week before is **gone**.
- **Five reconstructions validated exactly** and the one quarantined row (08-30) published cleanly, vindicating
  both the reconstruction rule and the decision to exclude (§1.1). Six validations across two runs.
- The anchor (09-05) is **3 days** before `forecast_date`, needs no reconstruction, and is **corroborated by
  both in-repo channels** (mirror `latest_date` for all four indicators; sitrep N°114 `grid_indicators_found`).
- A same-date source conflict (08-25) was **explicitly reconciled in favour of the national sitrep** (§1.2).

Negatives: suspected cases and under-investigation dark **32 days**; suspected deaths dark **56 days**; the
09-05 `insp_fallback` `values` map is empty despite four `grid_indicators_found` (minor, no impact);
`outdated_INSP_reports.csv` shows no republication event in **42 days**.

Net: the strongest reporting-system week of the series. This both **raises** the medians (a pipeline that
publishes all four indicators daily for 16 days and demonstrably self-heals loses less material permanently)
and **narrows** the intervals.

### 3.7 Signal G — not measurable in this repository (widen only, never shift)

`Grep` across `data/` for
`burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|probable` (case-insensitive)
returns **0 matches in 0 files** — re-run this week, same result. The task lists community-death share, unsafe
burials, contact-follow-up gaps (DRC), abscondments, insecure/M23-zone coverage, lab turnaround and vaccination
as signals; for DRC the repo contains **no measurement of any of them**. They are handled by widening
intervals, and because they all point the same way (more loss) both DRC distributions keep a longer low tail
than high tail on deaths.
