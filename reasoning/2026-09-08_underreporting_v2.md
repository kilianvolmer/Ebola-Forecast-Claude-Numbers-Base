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
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected in isolation, suspected under investigation; 2026-05-14 -> **2026-09-05** (107 dated rows; new rows 08-31…09-05 plus 08-30, and a **full repair of 08-21…08-30**) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date` **2026-09-05** for **all four** core indicators: cases **6604**, deaths **3175**, recovered **1548**, isolation **851**. Suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `insp_fallback` = sitrep **N°114 of 05-09-2026** (`post_url` .../sitrep-n114-mvebdb-06-09-2026/), `grid_indicators_found` = the **four core indicators**, `missing_columns` = the three suspected/investigation fields. `github_parser_conflicts` + `insp_parser_preferred_overrides` = the source-reconciliation record (§1.2) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28** only (still no third row). **All 16 fields on the 07-28 row are byte-identical to the last two weeks**, including `total_persons_tested` = 3525. Both rows: 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows, unchanged for a **sixth** week); last new case 2026-06-21; every row 06-22…07-28 reads `0,20` |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "**Updated 42 days ago**" (was 35), `case_series_end` 2026-07-28, `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` 20, `latest_total_persons_tested` **3525** (unchanged) |
| `data/processed/outdated_INSP_reports.csv` | Still exactly **3** superseded sitrep PDFs, newest `moved_at` 2026-07-28 -> **no republication event in 42 days**; used qualitatively only |
| `reasoning/2026-09-01_underreporting.md` | Prior (DRC r_c 0.575 / r_d 0.790; Uganda 0.870 / 0.920), its `CFR_obs` = 0.528, its `p_true` = 0.3843, its 07-22 dump sizing (289 cases / 196 deaths), its Uganda binomial benchmark, and — critically — its **five column reconstructions** and its **exclusion of the 08-30 row**, all now checkable against published values (§1.1) |
| `reasoning/2026-09-01_future-underreporting.md` | Companion **backfill** run; read only to keep the permanent/recoverable split explicit (its `still_unreported_fraction` at +4 weeks = DRC cases **0.041** (90% 0.012–0.110), deaths **0.066** (0.020–0.152); Uganda cases **0.035**, deaths **0.045** — a *bridge*, not an ascertainment estimate) |

### 1.1 Data-quality events this week — the column-swap defect is GONE and five reconstructions were validated

**The biggest event of this run is that the DRC pipeline repaired itself completely.** Every row from 08-21 to
09-05 — **16 consecutive days** — now carries all four core indicators (cases, deaths, recovered, isolation)
with no blanks and no column swaps. For the first time in seven runs no reconstruction is needed anywhere in
the recent window.

**All five of the prior run's reconstructions were confirmed exactly by subsequent publication:**

| date | prior run's reconstruction | now published in the CSV | verdict |
|---|---|---|---|
| 08-21 | cases **5458**, deaths **2606** | `5458,2606,1182,,,798,` | **exact** |
| 08-23 | deaths **2680**, recovered **1215**, no case value | `5584,2680,1215,,,846,` | **exact** (case value 5584 now supplied) |
| 08-27 | deaths **2824**, recovered **1318**, no case value | `5863,2824,1318,,,795,` | **exact** |
| 08-29 | deaths **2911**, recovered **1366**, no case value | `6041,2911,1366,,,619,` | **exact** |
| 08-30 | **row excluded as a parsing artefact** (`39` and `6100` in impossible columns); soft, explicitly non-load-bearing note that "6100 is most plausibly cumulative confirmed cases" | `6100,2950,1383,,,814,` | **exclusion was right; the soft reading of 6100 was right; the `39` was spurious and is gone** |

That is 5 for 5 on the monotonicity-forced reconstruction rule plus a correct decision to quarantine the one
genuinely corrupt row — six validations across two runs (08-22 last week, these five this week).
Methodologically this matters here because it is direct in-repo evidence that the historical holes in this
series were **scraper** defects, not surveillance failures — i.e. they were *backfill*, not permanent loss.
That argument is what licenses the upward moves in §3.8.

**One genuine value revision.** 08-25 deaths changed **2755 -> 2744** (−11). Not a scraper artefact but an
explicit source reconciliation, recorded in the metadata (§1.2). The series stays monotone (2715 at 08-24 ->
**2744** -> 2786 at 08-26 ✓). Every de-lagged cohort that used 08-25 deaths is recomputed below with 2744.

**One prior-run arithmetic correction.** The prior's weekly table used "08-08 = 4209"; 4209 is the **08-07**
value. The repo's 08-08 row is `4294,1960,828,1282,,595,` (parser-preferred override, §1.2). All windows below
use 4294 / 1960 for 08-08.

**Dark channels, now darker.**
- `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation`: `latest_date`
  **2026-08-04** (270 and 13393). 08-04 -> 09-05 = **32 days** stale (was 24). Alert inflow and queue depth
  carry no new information for a **fifth** consecutive week.
- `national_cumulative_suspected_deaths`: last value **91 on 2026-07-11**. 07-11 -> 08-11 = 31 d; 08-11 ->
  09-05 = 25 d; total **56 days** stale (was 48), and in `missing_columns` for every fallback since.
- Minor oddity: the `insp_fallback` block for 09-05 lists `grid_indicators_found` = the four core indicators
  but carries an **empty `values` map**. Most plausibly no injection was required because the mirror already
  held 09-05; I do not lean on it either way — the anchor comes from the mirror's per-indicator `latest_date`.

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
- On exactly **two** dates the resolution is `parser_preferred_override`, i.e. the **direct national sitrep
  read wins over the mirror** — `2026-08-08` (cases 4209 -> **4294**, deaths 1916 -> **1960**; sitrep N°86) and
  `2026-08-25` (deaths 2755 -> **2744**; sitrep N°103), both flagged "parser preferred for known GitHub/INSP
  same-date conflict".

This is the authority rule applied inside the repo: where a national-MoH sitrep and an aggregating mirror
disagree on a matching date and the sitrep value is coherent, the sitrep is adopted. **I adopt the repo's
resolutions unchanged** (08-08 = 4294/1960; 08-25 deaths = 2744). The mirror is itself an INSP-sitrep product,
so this is a mirror-vs-source question, not a WHO/MoH-vs-aggregator question. Uganda has a single national-MoH
dashboard source; its snapshot CSV, case series and metadata agree exactly (20 cases, 2 deaths, 3525 tested,
as-of 2026-07-28). **No aggregator-vs-MoH conflict exists anywhere in the repo.**

### 1.3 Benchmark availability — stated plainly

There is **no external expected-BDBV-CFR band anywhere in this repository.** `Grep` over `data/` for
`burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|probable` (case-insensitive)
returns **0 matches across 0 files** — re-run this week, same result. The only CFR benchmark applied below is
derived **inside the repo** — Uganda's fully-resolved cohort CFR of 2/20 (§4.1) — and it is labelled and
treated as highly uncertain (n = 20). No remembered or outside number is used anywhere in this file.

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
received no new days. The Uganda rows are therefore a **retrospective ascertainment statement about the
cumulative 20 cases / 2 deaths as of 2026-07-28**, not a statement about an ongoing epidemic.

**Excluded.** None on the medevac/imported rule: no third country appears anywhere in `data/processed/`, so
there is no imported-only or medevac-only jurisdiction in the repo to drop. (Uganda's 15 imported cases sit
*inside* an included country alongside 5 locally acquired ones; they are not a separate excludable
jurisdiction.) Stated explicitly as instructed.

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-09-05** — newest reliable counts in the repo: **6604 confirmed cases, 3175
  confirmed deaths**, 1548 recovered, 851 in isolation. All four are the mirror's per-indicator `latest_date` =
  2026-09-05 / `latest_value`, and all four are independently listed in `grid_indicators_found` for sitrep
  **N°114 of 05-09-2026** — the anchor is corroborated by both in-repo channels and needs **no**
  reconstruction. **Three** days before `forecast_date`, the closest anchor of any run so far. Monotone from
  08-28 (5945 / 2862 / 1327 / 896).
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
(39.125/day), recovered **+221** (27.625/day). Incremental CFR = 313/659 = **0.4750** [659 x 0.475 = 313.03 ✓].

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

[Case increments 96+59+86+64+92+94+86+82 = **659** = 6604 − 5945 ✓. Death increments 49+39+57+32+33+23+39+41 =
**313** = 3175 − 2862 ✓. Recovered increments 39+17+26+30+36+20+21+32 = **221** = 1548 − 1327 ✓.
Case rates span 59–96 against a window mean of 659/8 = 82.375; largest single day 96/82.375 = **1.166x**.
**No reconciliation dump in this window** — compare 07-22's 4.59x (§3.2).]

### 3.1 Signal A — case bookings re-accelerated while death bookings did not (direction: reported < true for cases; the driver eases again)

Trailing 7-day increments, at every day of the new window (both endpoints published for all of them):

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
- **Cases:** (573 + 577 + 563)/3 = 1713/3 = **571/week = 81.6/day**, vs (487 + 527 + 516)/3 = 1530/3 =
  **510/week = 72.9/day** -> **+12.0%** (571/510 = 1.1196).
- **Deaths:** (271 + 272 + 264)/3 = 807/3 = **269/week = 38.4/day**, vs (256 + 269 + 270)/3 = 795/3 =
  **265/week = 37.9/day** -> **+1.5%**.
- **Incremental CFR:** (0.4730 + 0.4714 + 0.4689)/3 = 1.4133/3 = **0.4711**, vs
  (0.5257 + 0.5104 + 0.5233)/3 = 1.5594/3 = **0.5198** -> **−9.4%** (0.4711/0.5198 = 0.9063).

**So last week's "sustained deceleration" reversed for cases and continued for deaths.** Non-overlapping weeks
agree: 08-15->08-22 = 569 cases / 317 deaths; 08-22->08-29 = 527 / 269; 08-29->09-05 = 563 / 264 — cases
flat-to-up at ~80/day, deaths falling 45.3 -> 38.4 -> 37.7/day.

**Direction-of-bias argument, applied consistently.** Under *acceleration* an incremental death:case ratio is
biased **down** (the death numerator belongs to a *smaller*, earlier case cohort) — the mirror image of last
week's argument. De-lagging explicitly (deaths in a 7-day window vs cases in the same-length window shifted
back 6 days):
- deaths 08-29…09-05 (**264**) vs cases 08-23…08-30 (6100 − 5584 = **516**) -> 264/516 = **0.5116**
  [516 x 0.5116 = 263.99 ✓]
- deaths 08-28…09-04 (**272**) vs cases 08-22…08-29 (6041 − 5514 = **527**) -> 272/527 = **0.5161**
  [527 x 0.5161 = 271.99 ✓]

Mean **0.5139** — far *above* the contemporaneous 0.4711, confirming the direction of the bias. The apparent
confirmed-case CFR is bracketed **[0.471, 0.514]** by this pair (last week the same pair read [0.450, 0.526];
the bracket narrowed and its centre barely moved: 0.4925 vs 0.488).

Two checks before I lean on it:
1. **Is the re-acceleration in cases real, or a publication artefact?** It cannot be hole-filling, because
   there are no holes: 16 consecutive days with all four indicators (§1.1) and a largest day of only 1.166x the
   window mean. It is a real increase in *bookings*.
2. **More transmission, or a wider net?** The discriminating fact is that **deaths did not follow**: over the
   same 8 days the 7-day death total went 256 -> 264 (+3%) while cases went 487 -> 563 (+16%), and deaths
   actually *peaked* mid-window (295 in the window ending 09-01) then fell to 264. With a case->death lag of
   ~6 days (the lag that makes the de-lagged cohort estimator consistent, §3.4), the earlier part of the case
   rise has already had time to appear in deaths and has not. That is more consistent with **detection reaching
   less-severe or earlier-stage infections** than with a purely transmission-driven rise. Corroborating: the
   isolation stock stayed flat (§3.5) while confirmations rose — suspects are being *converted* faster, not
   piling up. Caveat, stated because it cuts the other way: 6 days is short, so a genuine transmission uptick
   would still be only partly visible in deaths. I therefore credit this at **part strength** and treat the
   reading as indirect.

Net: direction still firmly reported < true for cases; the elevated-apparent-CFR driver eases a little further.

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
deaths, all 11 July dates available: 41/452 = 0.090708; 63/473 = 0.133192; 67/492 = 0.136179;
110/506 = 0.217391; 23/521 = 0.044146; 70/580 = 0.120690; 92/600 = 0.153333; 60/625 = 0.096000;
81/648 = 0.125000; 91/672 = 0.135417; 91/702 = 0.129630. Sum = **1.381686**; mean = 1.381686/11 = **0.125608**.
If roughly half that pool is truly Ebola and never confirmed, missed deaths ≈ 6.28% of confirmed -> r from this
channel ≈ 1/1.0628 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum
= 41+63+67+110+23+70+92+60+81+91+91 = **789**; mean **71.727 per report**. New confirmed deaths 07-01…07-11 =
(702 − 438)/11 = **24.0/day**, so the flagged-death flow is **71.727/24.0 = 2.989x** the confirmed-death flow.
If only 8–15% of that flow is true Ebola never confirmed: 0.08 x 71.727 = 5.74/day and 0.15 x 71.727 =
10.76/day missed -> r ≈ 24/29.74 = **0.807** down to 24/34.76 = **0.690**.

The two readings straddle **0.690–0.941**; midpoint (0.690 + 0.941)/2 = **0.8155**. Two offsetting changes this
week: (i) the extrapolation stretch from the July calibration is now 38.4/24.0 = **1.600x** (last week 1.59x,
before that 1.93x and 2.4x) — the current regime remains close to the calibration period; against which
(ii) the channel is 8 days darker still. **Adopted centre 0.805** — a token +0.005 toward the arithmetic
midpoint, effectively held for a fourth run, and still the widest single input to the deaths interval.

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

Last week's six cohorts (08-17…08-22), **recomputed with the corrected 08-25 deaths value 2744**: 0.5250
(2680/5105), 0.5213 (2715/5208), **0.5187** (2744/5290 — was 0.5208 on the superseded 2755), 0.5183
(2786/5375), 0.5174 (2824/5458), 0.5190 (2862/5514). Mean = 3.1197/6 = **0.5200**.

> **The de-lagged cohort CFR is FLAT: 0.5200 -> 0.5225 (+0.5%).** This is the run's key discipline point. Last
> week's narrative of a falling CFR was carried mainly by the *contemporaneous* incremental estimator; that
> estimator has fallen further (0.5198 -> 0.4711) but is now **downward**-biased by re-acceleration (§3.1). The
> lag-corrected estimators — the ones whose bias is small in this regime — say the case-fatality among
> **confirmed** cases has not changed.

*Bias note, stated symmetrically.* Under near-flat incidence and a ~6-day confirmation->death lag, cumulative
deaths by T+6 ≈ CFR x cumulative cases by T, so this estimator is approximately unbiased; if the true mean lag
exceeds 6 days it is biased **down**. The weekly case ratio is 571/510 = **1.120** (near-flat to mildly
rising), so residual bias is small in either direction — which is why this estimator carries the most weight.

**Crude CFR has peaked and turned down.** 0.4552 (08-08) -> 0.4702 (08-15) -> 0.4757 (08-20) -> **0.4814**
(08-28) -> 0.4819 (08-29) -> 0.4836 (08-30) -> **0.4861** (08-31, the maximum) -> 0.4862 (09-01) -> 0.4846
(09-02) -> 0.4809 (09-03) -> 0.4805 (09-04) -> **0.4808** (09-05).
08-28 -> 09-05: (0.480770 − 0.481413)/8 = **−0.00008/day**, against **+0.000712/day** last week and
**+0.001110/day** the week before. **The eight-week climb has stopped**, with a local maximum at 08-31. That
matters: the right-censoring wedge between the crude CFR and the true confirmed-case CFR has stopped widening,
so the upward censoring allowance added on top of the crude reading should shrink.

**Flow resolved-outcome CFR — collapsing toward the de-lagged level.** Deaths ÷ (deaths + recoveries) booked in
the trailing 7 days:
- week ending 08-22: 317 deaths, recovered 1200 − 1061 = 139 -> 317/456 = **0.6952**
- week ending 08-29: 269 deaths, recovered 1366 − 1215 = 151 -> 269/420 = **0.6405**
- week ending 09-05: 264 deaths, recovered 1548 − 1366 = 182 -> 264/446 = **0.5919**
[456 x 0.6952 = 317.01 ✓; 420 x 0.6405 = 269.01 ✓; 446 x 0.5919 = 263.99 ✓]
The known-upward-biased resolved-outcome family is converging down onto ~0.52 from above, from two directions
(pooled 0.6866 -> 0.6832 -> **0.6722**; flow 0.6952 -> 0.6405 -> **0.5919**). Recovery recording is catching up
with death recording.

**14-day smoothed incremental** 08-22 -> 09-05: cases 6604 − 5514 = **1090** (77.86/day), deaths 3175 − 2642 =
**533** (38.07/day), ratio 533/1090 = **0.4890** [1090 x 0.489 = 533.01 ✓].

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.520**, plausible range **[0.490, 0.560]**
> (six de-lagged cohorts averaging **0.5225**, now near-unbiased; de-lagged incremental **0.5139**;
> contemporaneous incremental **0.4711** and 14-day smoothed **0.4890**, both downward-biased under
> re-acceleration; crude **0.4808** as a right-censored floor that has stopped rising; flow resolved-outcome
> **0.5919** and pooled resolved-outcome **0.6722** as falling upper bounds).
> Prior adopted 0.528 — a **−1.5%** move, driven almost entirely by the crude CFR peaking (a smaller censoring
> allowance is now needed on top of the de-lagged reading), **not** by any change in the de-lagged level.

**Sub-signal for deaths — within-register death recording (r_A), on a new method.**

*The prior method has broken and I am retiring it, explicitly.* The 07-22 cohort estimator (cases 2905; deaths
by 07-28 interpolated between 07-27 = 1487 and 07-30 = 1587 as 1487 + 100/3 = **1520.3**) now reads, at **45
days** maturity: literal resolved = 1520.3 + 1548 = **3068.3** = **105.6%** of the 2905-case cohort. Over 100%
is arithmetically impossible for a single cohort, so over-credit from post-07-22 confirmations now dominates.
Sizing it: cases confirmed 07-23…08-15 alone = 4945 − 2905 = **2040**, whose expected survivors at CFR 0.520
are 2040 x 0.48 = **979** — comparable to the entire recorded recovery total of 1548. Under an over-credit
bracket the unaccounted share swings 5.0% (20% post-cohort) / 10.4% (30%) / 15.7% (40%) [credited recoveries
1238.4 / 1083.6 / 928.8; resolved 2758.7 / 2603.9 / 2449.1; unaccounted 146.3 / 301.1 / 455.9; ÷2905 = 5.04% /
10.36% / 15.69%; checks 2905 x 0.0504 = 146.4 ✓, x 0.1036 = 300.96 ✓, x 0.1569 = 455.8 ✓], i.e. the estimator
now spans r_A ≈ 0.90–0.97 and is uninformative. **Demoted.**

*Replacement: a stationary no-outcome-share test on the whole register.* Under perfect outcome recording the
stock of cases with no recorded outcome should equal the cases confirmed within the last ~(mean time from
confirmation to outcome recording) days. Observed stock share = **28.48%**. Cases confirmed in the trailing
window, from the CSV:

| trailing window | cases confirmed | share of 6604 | excess over the observed 28.48% |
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

*Cross-check that the register does not force a loss.* At CFR_obs = 0.520, expected eventual deaths =
6604 x 0.520 = **3434** (recorded 3175 = **92.4%**) and expected eventual recoveries = 6604 x 0.48 = **3170**
(recorded 1548 = **48.8%**); pending 259 deaths + 1622 recoveries = **1881** = exactly the observed no-outcome
stock. Deaths precede recoveries, so the ordering is expected — the point is that the aggregate arithmetic is
fully satisfiable with **no** lost outcomes at all, so within-register loss must be inferred from quality
signals rather than forced.

> **r_d given confirmation ("within-register death recording") ≈ 0.928–0.975, centre ~0.950** — effectively
> **held** at last week's 0.945 rather than raised to the new method's 0.970 centre, because the method itself
> changed and the retired estimator, taken at 30–40% over-credit, would argue for 0.90–0.93. The difference
> between the two methods is carried as interval width, not as a median move. Corroborated by the ninth
> consecutive fall in the no-outcome share (30.72% -> 29.54% -> **28.48%**) and by the pooled and flow
> resolved-outcome biases both shrinking.

### 3.5 Signal E — capacity: isolation stock flat, isolation-per-case retraced (level still favourable, momentum negative)

`national_suspected_cases_in_isolation`, published on **every** day of the window: 896 (08-28), 619 (08-29),
814 (08-30), 830 (08-31), 869 (09-01), 770 (09-02), 738 (09-03), 817 (09-04), **851** (09-05, = the mirror
`latest_value`).

7-day means: 08-30…09-05 = (814+830+869+770+738+817+851)/7 = **5689**/7 = **812.71**; 08-23…08-29 =
(846+792+770+843+795+896+619)/7 = **5561**/7 = **794.43** -> stock **+2.3%**, i.e. flat. (The 619 on 08-29 is a
one-day dip that recovers immediately; treated as noise.)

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
retraced — not because capacity shrank (stock flat at ~813) but because case bookings rose 12%. The *level*
remains historically favourable; the *momentum* is negative. Net: **no upward credit this week, a small debit
for the retrace.**

**Two-sided caveat, restated.** A rising suspected-in-isolation stock can mean a wider net (ascertainment up)
or suspects accumulating because laboratory confirmation is slow (a **backfill** mechanism, not permanent
loss). This week the stock is flat while confirmations rose 12% — throughput up — which is the reading that
favours ascertainment, and which also means part of the extra confirmations are *realised backfill*
(previously-missing cases now captured). Realised backfill **is** an ascertainment improvement for a
present-state nowcast, so it counts here; unrealised backfill does not and belongs to the companion run.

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

### 3.8 Combining for DRC

**Deaths.** Channels and their directions:

| channel / signal | in-repo basis | implied factor or push |
|---|---|---|
| A: deaths of confirmed cases never recorded | stationary no-outcome-share test: 0–7.3% of cases permanently unaccounted, centre 4.5%, x 25–45% dying (§3.4) | r_A ≈ 0.928–0.975, centre **0.950** |
| B: deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.3) | r_B ≈ 0.690–0.941, centre **0.805** |
| **16/16 consecutive complete daily rows; deaths-column defect gone; 5 reconstructions validated exactly; 08-30 published as quarantined-then-vindicated; anchor 3 days old and corroborated by both channels (§1.1, §3.6)** | the historical holes were scraper defects, i.e. recoverable, not permanent loss | **pushes up (decisive) +0.010** |
| no-outcome share 29.54% -> **28.48%** (9th fall); pooled resolved-outcome bias 0.6832 -> **0.6722**; flow resolved-outcome 0.6405 -> **0.5919** (§3.0, §3.4) | outcome recording improving on three independent measures | pushes up **+0.006** |
| isolation per weekly case 1.679 -> **1.405** (−16.3%), stock flat, though level still +23.6% on 08-20 (§3.5) | capacity momentum negative | small down **−0.004** |
| suspected-death indicator dark **56 days** (was 48) (§3.3) | weaker death channel, un-narrowable | down **−0.006** |
| harmonisation sweeps: **45 days** since 07-22; linear model would imply an incredible 53.4% held death stock, so demoted to direction only (§3.2) | direction and metric ordering only | down **−0.004** |
| community-death share, unsafe burials, insecurity/M23, lab turnaround, DRC contact follow-up (§3.7) | **not in repo** | widen only |

Arithmetic: naive independent product of the two measurable channels = 0.950 x 0.805 = **0.764750**. That
double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths (channel A
material). Prior runs credited that overlap at +0.043 to +0.050; channel A's loss is 5.0% this week (vs 5.5%),
so slightly less overlap, but r_B's centre rose a touch — I apply **+0.044**: 0.764750 + 0.044 = **0.808750**.
Then net the directional items: +0.010 (pipeline) + 0.006 (outcome recording) − 0.004 (isolation retrace)
− 0.006 (56-day dark channel) − 0.004 (sweep clock) = **+0.002**.
0.808750 + 0.002 = **0.810750**.

> **DRC deaths: r_d median 0.810; 50% [0.740, 0.870]; 90% [0.645, 0.935].**
> Factor: median **1.23**, 90% [1.07, 1.55]. (Prior: 0.790 — a **+0.020** move, the largest single-week move of
> the series, driven overwhelmingly by the reporting-system result: the deaths column, which the prior
> explicitly flagged as a deaths-specific pipeline weakness dropping 3 of 7 days, is now complete on 16 of 16
> days, and the five reconstructed values were published *exactly* as reconstructed — direct evidence that this
> material was delayed, not lost. Reinforced by a ninth consecutive fall in the no-outcome share and by both
> resolved-outcome estimators converging down onto the de-lagged CFR. Held back by the 56-day-dark
> suspected-death channel and the isolation retrace. Interval widths trimmed again — 50% 0.136 -> **0.130**,
> 90% 0.305 -> **0.290** — because the anchor is reconstruction-free, 3 days old, and corroborated twice; the
> low tail keeps the longer side (0.165 vs 0.125) for the unmeasurable channels of §3.7.)

**Cases, via the CFR-gap identity.** Every confirmed death is also a confirmed case, so with
D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.520** (§3.4) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:

- **Lower anchor (in-repo, small-n, labelled uncertain):** Uganda's fully-resolved cohort CFR = 2/20 =
  **0.100**, exact 90% CI **[0.018, 0.284]** (re-derived by hand in §4.1) — same virus, same outbreak,
  near-complete ascertainment, ETU-treated, but n = 20 and 75% imported/screen-detected.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.520**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

`p_true` must exceed the Uganda anchor (far worse access and later presentation in DRC) and fall below 0.520
(the DRC register is severity-selected, so the missing stratum is milder). I move `p_true` down only in step
with `CFR_obs`: 0.3843 x (0.520/0.528) = 0.3843 x 0.984848 = **0.3785** (−1.4%). No independent case for a
larger move exists this week, since the isolation-capacity argument that drove last week's cut has retraced.

Sensitivity, holding r_d = 0.810 and CFR_obs = 0.520:

| p_true | r_c = 0.810·p_true/0.520 | factor |
|---|---|---|
| 0.30 | 0.2430/0.520 = **0.467** | 2.14 |
| 0.35 | 0.2835/0.520 = **0.545** | 1.83 |
| **0.3788** | **0.590** | **1.69** |
| 0.45 | 0.3645/0.520 = **0.701** | 1.43 |
| 0.520 | **0.810** | 1.23 |

[0.243/0.52 = 0.467308 ✓; 0.2835/0.52 = 0.545192 ✓; 0.3645/0.52 = 0.700962 ✓]

Adopted median **r_c = 0.590**, which by the identity implies
p_true = 0.520 x (0.590/0.810) = 0.520 x 0.728395 = **0.378766**
[0.5 x 0.728395 = 0.364198; 0.02 x 0.728395 = 0.014568; sum = **0.378766** ✓] — a care/access multiplier of
0.3788/0.100 = **3.79x** over Uganda's observed CFR (was 3.84x), and 0.3788/0.520 = **0.7285** of DRC's own
confirmed-case CFR (was 0.728, i.e. unchanged). Both sit strictly inside the bracket set by the two in-repo
anchors.

> **DRC cases: r_c median 0.590; 50% [0.505, 0.675]; 90% [0.395, 0.785].**
> Factor: median **1.69**, 90% [1.27, 2.53]. (Prior: 0.575; **+0.015**, essentially all of it inherited from
> r_d, since CFR_obs and p_true both fell ~1.4–1.5% and cancel in the identity. Interval widths trimmed 50%
> 0.176 -> **0.170** and 90% 0.400 -> **0.390**, symmetric as in prior runs.)

**Independent joint-accounting check (does the pair hang together mechanistically?).** Write true deaths =
confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among never-confirmed cases,
p_m x M_c), where M_c = C_rep(1/r_c − 1):

- **At the medians:** C_true = 6604/0.590 = **11193** [0.590 x 11193 = 6603.9 ✓]; M_c = 11193 − 6604 = **4589**.
  D_true = 3175/0.810 = **3920** [0.810 x 3920 = 3175.2 ✓], so missed deaths = 745. With r_A = 0.950 (§3.4),
  U = 3175(1/0.950 − 1) = 3175 x 0.0526316 = **167**, leaving 745 − 167 = 578 deaths among 4589 missed cases ->
  **p_m = 578/4589 = 0.126** [4589 x 0.126 = 578.2 ✓]. A ~12.6% fatality among a never-detected stratum (mostly
  mild survivors plus a minority of unswabbed community deaths) is coherent and sits just above Uganda's
  observed 0.100 in a treated cohort. Last week 0.135; the small fall is consistent with a wider net having
  pulled in more of the severe end (§3.1).
- **At the pessimistic tail** (r_c 0.395, r_d 0.645): C_true = 6604/0.395 = **16719** [0.395 x 16719 = 6604.0 ✓],
  M_c = **10115**; D_true = 3175/0.645 = **4923** [0.645 x 4923 = 3175.3 ✓], missed deaths 1748; with
  r_A = 0.928, U = 3175 x 0.0775862 = 246, leaving 1502/10115 -> p_m = **0.149** [10115 x 0.1485 = 1502.1 ✓].
  Still coherent.
- **At the optimistic tail** (r_c 0.785, r_d 0.935): C_true = 6604/0.785 = **8413**, M_c = **1809**;
  D_true = 3175/0.935 = **3396** [0.935 x 3396 = 3175.3 ✓], missed deaths 221; this requires r_A ≈ 0.975
  (U = 3175 x 0.0256410 = 81), leaving 140/1809 -> p_m = **0.077** — marginally *below* Uganda's treated-cohort
  0.100, i.e. the optimistic tail is only reachable under conditions the in-repo benchmark barely permits.
  Correctly the tighter tail.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 3920/11193 = **0.3502**
  [11193 x 0.35 = 3917.55; +2.45/11193 = 0.000219 -> 0.350219 ✓]; multiplied by the censoring ratio
  CFR_obs/crude = 0.520/0.480770 = **1.081599** [0.480770 x 1.0816 = 0.520001 ✓] gives
  0.3502 x 1.081599 = **0.37878** = the adopted p_true ✓. The corrected totals and the CFR-gap identity are
  mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 4589 missed cases against the last
  *published* queue of 13393 (08-04) = **34.3%** [4589/13393 = 0.34263 ✓]; against the extrapolated queue at
  the anchor (21140, §3.5) = **21.7%** [21140 x 0.217 = 4587.4 ✓]. At the 5th percentile (r_c 0.395) it would
  be 10115/21140 = **47.9%**; at the 95th (r_c 0.785), 1809/21140 = **8.6%**. Roughly a fifth of a pool under
  active investigation being genuine unconfirmed Ebola is plausible; nearly half is a stretch, which is why
  lo90 sits at 0.395 and not lower. The largest group of missed cases — mild infections that never generate an
  alert — never enters the pool at all, which is what makes the median feasible.

**Why cases are worse ascertained than deaths in DRC.** The missing cases are overwhelmingly mild-to-moderate
infections that never seek care, never generate an alert, and survive — invisible by construction. A death
produces a body, a burial and, in this response, frequently a post-mortem swab; the 07-22 sweep recovering 196
deaths retrospectively (batch CFR 0.678, 1.37x the running rate; depth 18.97% vs 11.40%) is direct in-repo
proof that missed deaths are actively hunted and recovered while missed mild cases are not. The gap is stable:
r_d − r_c = **0.220** (was 0.215), and the implied ratio r_d/r_c = CFR_obs/p_true = 0.520/0.3788 = **1.3727**
[check: 0.810/0.590 = 1.37288 ✓].

### 3.9 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 6604 / 0.590 = **~11193** (90%: 6604/0.785 = **8413** to 6604/0.395 = **16719**)
- Deaths: 3175 / 0.810 = **~3920** (90%: 3175/0.935 = **3396** to 3175/0.645 = **4923**)
- Implied crude (still right-censored) true CFR = 3920/11193 = **0.3502**; de-censored x 1.081599 = **0.3788** =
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
  x20 = −0.3632788; (0.982)^20 = e^(−0.36) x e^(−0.0032788) = 0.697676 x 0.9967266 = **0.695393**;
  (0.982)^19 = 0.695393/0.982 = **0.708139**; P(0)+P(1) = 0.695393 + 20(0.018)(0.708139) =
  0.695393 + 0.254930 = **0.950323** -> P(X ≥ 2) = **0.049677** < 0.05. **p_lo ≈ 0.018.**
- **Upper:** solve P(X ≤ 2 | n = 20, p) = 0.05. At p = 0.284: ln(0.716) = ln(0.7) + ln(1.0228571) =
  −0.3566749 + 0.0225999 = **−0.3340750**; x20 = −6.68150; q^20 = e^(−7) x e^(0.3185) =
  0.000911882 x 1.375095 = **0.00125382**; q^19 = **0.00175115**; q^18 = **0.00244573**.
  P(0) = 0.00125382; P(1) = 20(0.284)(0.00175115) = 5.68 x 0.00175115 = **0.00994653**;
  P(2) = 190(0.080656)(0.00244573) = 15.32464 x 0.00244573 = **0.03747477**; sum = **0.04867512**, just under
  0.05, so the exact limit is a shade below 0.284. **p_hi ≈ 0.284.**

> **Benchmark label: CFR 0.100, exact 90% CI [0.018, 0.284] — derived inside this repo from
> `data/processed/uganda/numerical_data_uganda_numerical_values.csv`; n = 20, 75% imported/screen-detected,
> ETU-treated. Highly uncertain; used only as a *floor* for DRC's `p_true`, never as an estimate of it.**

Supporting statistical argument used in §3.8, all re-computed: P(X ≤ 2 | n = 20, p = 0.5) = (1 + 20 + 190)/2^20
= 211/1048576 = **0.000201**; at p = 0.3 (q^20 = 0.00079791, q^19 = 0.00113988, q^18 = 0.00162840):
0.00079791 + 0.00683928 + 0.02784564 = **0.03548**; at p = 0.2 (0.8^20 = 0.011529, 0.8^19 = 0.0144115,
0.8^18 = 0.0180144): 0.011529 + 0.057646 + 0.136909 = **0.20608**. So p ≈ 0.2 is consistent with Uganda's data
and p ≥ ~0.3 is not, while DRC's `p_true` must far exceed 0.10 because care and access differ enormously. That
is why `p_true` = 0.3788 is placed between the anchors rather than at either one.

### 4.2 Uganda case-ascertainment signals

| signal | value (arithmetic) | direction | change this week |
|---|---|---|---|
| testing intensity | `total_persons_tested` **3525** / 20 cases = **176.25 persons tested per confirmed case** | supports high r | **unchanged** for a third week |
| negative-test bound on the 07-21->07-28 tested pool | 3525 − 2482 = **1043** newly tested with 0 new cases; if a fraction q were true-but-missed Ebola, P(0 detected) = (1−q)^1043 ≥ 0.05 requires 1043·ln(1−q) ≥ ln 0.05 = −2.995732 -> ln(1−q) ≥ −0.00287223 -> 1−q ≥ e^−0.00287223 = 0.9971319 -> **q ≤ 0.0028681**, i.e. ≤ 1043 x 0.0028681 = **2.99 ≈ 3.0 missed confirmable cases** among the newly tested at 95% | caps the missed count near ~3 | unchanged, and **not extendable** (no new tests) |
| contact follow-up completion | 821/831 = **98.797%** [831 x 0.98797 = 821.00 ✓]; 831 − 821 − 0 active = **10 contacts (1.203%)** never completed 21 days and, with 0 active, permanently unresolved | tiny gap down | unchanged |
| active contacts remaining | **0** — no open chains at the anchor | supports high r | unchanged |
| alert verification | 594/604 = **98.344%** [604 x 0.98344 = 593.99 ✓]; 10 alerts (1.656%) never verified | tiny gap down | unchanged |
| outcome completeness | 18 + 2 = 20 = **100%** resolved; 0 admissions | supports high r | unchanged |
| case-free interval | last new case 2026-06-21 -> anchor 2026-07-28 = **37 consecutive observed zero days**; no new days observed for a **sixth** week | supports high r, but no *new* support | unchanged |
| imported share | 15/20 = **75%** imported, 5/20 = 25% local; local-per-import = 5/15 = **0.333** | pushes r down: screening is fever/severity-biased, so *mild* importations from a ~59%-ascertained DRC epidemic are the likeliest misses | unchanged |
| upstream importation pressure | DRC confirmed incidence was **78.29/day** in the week ending 08-01 (3748 − 3200 = 548; the last week before Uganda's as-of date froze) and is **80.43/day** in 08-29…09-05 -> 80.43/78.29 = **1.027**, i.e. **+2.7%**, essentially back to baseline (was −11.1% last week) | mild up — **but weak** | slightly worse |
| as-of date frozen **42 days** | `dashboard_as_of_text` still 07-28; "Updated 42 days ago" and 07-28 + 42 = 09-08 = forecast_date, so the scrape ran today; `case_series_rows` still 66; testing counter static | no new confirmation of any kind -> widen | worse |

**Honest framing of the upstream-pressure signal.** The Uganda anchor is 2026-07-28, so DRC's incidence *after*
that date cannot change the ascertainment of the 20 cases / 2 deaths already counted by 07-28. I use the +2.7%
reading only as a weak environmental tiebreaker, **not** as a median-mover.

**Combination.** Near-complete contact follow-up, 176.25 tests per case, full outcome resolution and 37
case-free days still put Uganda far above DRC. The residual permanent gap is (i) the 1.203% follow-up / 1.656%
alert shortfall, (ii) mild community infections outside listed chains, and (iii) unascertained mild
importations. Order of magnitude: **~3 missed cases on top of 20** (20/23 = 0.870, 20/24 = 0.833), and the
negative-test bound independently caps the tested-pool misses at ~3.0.

**A second consecutive week with zero new Uganda evidence, so I hold the median and widen slightly.** The
07-28 evidence stands; it has simply not been refreshed, and it is now 42 days old. That is a confidence
effect, not a level effect:

> **Uganda cases: r_c median 0.870 (held for a third run); 50% [0.783, 0.920]; 90% [0.620, 0.965].**
> Factor: median **1.15**, 90% [1.04, 1.61]. (Prior: 0.870, 50% [0.786, 0.920], 90% [0.628, 0.965]. Median
> unchanged; the low tail widened 0.628 -> 0.620 and lo50 0.786 -> 0.783 for a sixth dark week. No 1.000
> reported.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder,
self-resolving one, so death ascertainment must sit **above** case ascertainment. Positives: 604 alerts worked
at 98.344% verification; both known deaths captured; 100% outcome resolution; 0 pending admissions, hence no
pending-death pipeline at all; and the 1043 additional persons tested returned no new death. Negatives: with
only 2 deaths the estimate is coarse and integer-grained — one unascertained community death among an
unascertained importation would take r_d to 2/3 = **0.667** — and the as-of date now leaves 42 days without a
new observation of any kind.

Probability-weighted: the modal outcome is that no death was missed (r_d = 1); assigning **24%** to "one death
missed" (r_d = 0.666667) — held, since no evidence arrived either way — gives
0.76(1.000000) + 0.24(0.666667) = 0.760000 + 0.160000 = **0.920000**. Declining to report perfect
ascertainment:

> **Uganda deaths: r_d median 0.920 (held); 50% [0.848, 0.960]; 90% [0.718, 0.982].**
> Factor: median **1.09**, 90% [1.02, 1.39]. (Prior: 0.920, 50% [0.852, 0.960], 90% [0.728, 0.982]; both low
> bounds widened marginally on the same staleness argument.)

### 4.4 Anchor staleness / frozen dashboard

The as-of date has been stuck at 07-28 for **42 days** and the case series has gained no rows for six weeks.
Two readings, and I carry both: (a) the 07-28 snapshot is *final* for a closed cohort with all outcomes
resolved and no active contacts, in which case staleness costs nothing about ascertainment of those 20 cases;
(b) the dashboard has been abandoned and the situation is simply unobserved. Reading (a) is better supported
(0 active contacts, 0 admissions, 37 case-free observed days), which is why the medians hold; reading (b)
cannot be excluded, which is why the low tails widen. Note also that any case occurring *after* 07-28 would be
a **count** change, not an ascertainment change relative to this anchor.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.870 = **~23.0** (90%: 20/0.965 = **20.7** to 20/0.620 = **32.3**)
- Deaths: 2 / 0.920 = **~2.17** (90%: 2/0.982 = **2.04** to 2/0.718 = **2.79**)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC far worse than Uganda on both metrics.** DRC: 28.48% of confirmed cases with no recorded outcome, no
   reconciliation sweep in **45** days, the suspected-death indicator dark **56** days, alert-inflow and queue
   channels dark **32** days, isolation capacity of **1.51** suspects-in-isolation per weekly confirmed case at
   the anchor, and no in-repo measurement of burials, community deaths, insecurity or lab turnaround at all.
   Uganda: **176.25** persons tested per confirmed case, 98.797% contact follow-up completion, 0 active
   contacts, 100% outcome resolution, 37 case-free days, and a negative-test bound capping missed cases at ~3.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors who generate no
   alert; missing deaths generate a body and often a post-mortem swab. In-repo proof: the 07-22 sweep was
   **1.66x** deeper in deaths than in cases proportionally (18.97% vs 11.40% of pre-event totals) and had an
   internal CFR of 0.678 vs the running 0.4945 — the system retrospectively recovers missed deaths, not missed
   mild cases. The companion backfill run's permanent residues point the same way (DRC deaths 0.066 vs cases
   0.041, a 1.61x ratio).
3. **The metric gap is stable in DRC** (r_d − r_c = 0.220, was 0.215), because `CFR_obs` and `p_true` fell by
   almost the same proportion (−1.5% and −1.4%), leaving r_d/r_c = CFR_obs/p_true at 1.3727 (was 1.374).
   Uganda's gap stays narrow (0.050) because its mild stratum sits largely inside traced chains with 176 tests
   per case.
4. **DRC moved up (+0.020 deaths, +0.015 cases); Uganda held.** DRC's move is a *pipeline* move, not an
   epidemiological one: the deaths column went from missing on 3 of 7 days to complete on 16 of 16, and five
   reconstructed values were published exactly as reconstructed. Uganda's hold is the correct response to a
   second consecutive week with no new information.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured), not backfill. The 09-01 companion backfill run's
  `still_unreported_fraction` at +4 weeks — DRC cases **0.041**, deaths **0.066**; Uganda cases **0.035**,
  deaths **0.045** — is the only bridge between the two, and even it is an upper-bounded bridge.
- **This week's validations are a backfill result being read correctly as an ascertainment result.** The five
  holes that were filled were *delayed*, not lost. That is precisely why they raise r_d: they demonstrate that
  the mechanism producing apparent gaps in this series is recoverable, which shrinks the share of the observed
  gap that should be attributed to permanent loss.
- Signal B measures the **total current** gap, most of which is recoverable; it stays demoted to a
  direction-and-ordering signal, because its linear extrapolation (53.4% of the death stock held at 45 days) is
  not credible against 16 consecutive smooth, complete rows (§3.2).
- The isolation stock has a backfill reading (lab bottleneck) and an ascertainment reading (wider net). This
  week the stock is flat while confirmations rose, which is the throughput/ascertainment reading; the retrace
  in the per-case ratio is nonetheless debited (§3.5).
- Nothing here is a forecast of counts, of the epidemic regime (the +12.0% re-acceleration in §3.1 is discussed
  only as evidence about *ascertainment*, not as a trajectory claim), or of cross-border spillover.

---

## 7. What changed versus the 2026-09-01 prior, and why

| quantity | prior (anchor 08-28 / 07-28) | this run (anchor 09-05 / 07-28) | dominant reason |
|---|---|---|---|
| DRC anchor | 08-28, mirror, 5945 / 2862 / 1327 / 896; 08-29 rejected, 08-30 quarantined as corrupt | **09-05, 6604 / 3175 / 1548 / 851 — all four core indicators, corroborated by BOTH the mirror `latest_date` and sitrep N°114's `grid_indicators_found`**, 3 days before forecast_date | Series repaired and extended; 08-30 has since been published cleanly (6100/2950/1383/814), vindicating the quarantine and the soft reading of "6100" |
| Data-quality regime | 3 of 7 days missing the deaths column; 5 reconstructions needed; 1 corrupt row | **16 of 16 consecutive days complete; 0 reconstructions needed; all 5 prior reconstructions validated exactly** | The decisive change of the run (§1.1, §3.6) |
| DRC `CFR_obs` | 0.540 -> 0.528 | **0.520** | The **de-lagged cohort CFR is flat** (0.5200 -> 0.5225 on the recomputed series), so the −1.5% comes almost entirely from the crude CFR **peaking at 0.4861 on 08-31 and turning down** (climb rate +0.000712/day -> **−0.00008/day**), which shrinks the censoring allowance. The contemporaneous incremental fell far more (0.5198 -> 0.4711) but is now **downward**-biased by re-acceleration, so I did not follow it |
| DRC deaths r_d | 0.790 (1.27) | **0.810 (1.23)** | Pipeline: deaths-column defect gone (16/16 complete), five reconstructions validated exactly -> the gaps were delay, not loss (**+0.010**); outcome recording improving on three measures — no-outcome 29.54% -> **28.48%**, pooled resolved 0.6832 -> **0.6722**, flow resolved 0.6405 -> **0.5919** (**+0.006**); minus isolation retrace (−0.004), 56-day-dark suspected deaths (−0.006) and the 45-day sweep clock (−0.004) |
| DRC cases r_c | 0.575 (1.74) | **0.590 (1.69)** | Identity r_c = r_d·p_true/CFR_obs. CFR_obs −1.5% and p_true −1.4% (0.3843 -> **0.3788**) cancel, so r_c moves with r_d |
| DRC r_A method | 07-22 cohort at 37 d, unaccounted centre 8.5% -> r_A 0.945 | **method retired** (literal resolved now 105.6% of the cohort — impossible); replaced by a **stationary no-outcome-share test** giving unaccounted 0–7.3%, centre 4.5% -> r_A **0.950** | Stated as a method change, not a data move; the median is held near the old value rather than moved to the new method's 0.970 centre, and the disagreement is carried as width |
| DRC intervals | cases 90% [0.375, 0.775]; deaths [0.615, 0.920] | **cases [0.395, 0.785]; deaths [0.645, 0.935]** | Shifted up with the medians; widths trimmed again (cases 0.400 -> 0.390, deaths 0.305 -> 0.290) because the anchor is reconstruction-free, 3 days old and doubly corroborated, and the reconstruction rule now has 6 validations |
| Uganda cases r_c | 0.870 (1.15) | **0.870 (1.15), held** | **Zero new Uganda information for a second week**: all 16 snapshot fields byte-identical, tested static at 3525, case series still 66 rows, as-of frozen 42 days. Low tail widened 0.628 -> 0.620 |
| Uganda deaths r_d | 0.920 (1.09) | **0.920 (1.09), held** | Same; "one missed death" weight held at 24%; low tail 0.728 -> 0.718 |
| Source reconciliation | no mirror-vs-sitrep conflict at the anchor | **08-25 deaths revised 2755 -> 2744 (sitrep N°103 preferred over the mirror)**; 08-08 = 4294/1960 (sitrep N°86) | Authority rule applied in-repo (§1.2); also corrects a prior-run window that used 4209 (an 08-07 value) for 08-08 |

Method discipline: the core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check + queue
feasibility) is **unchanged** from the last five runs, so the six runs are directly comparable. Two deliberate
refinements this run, both stated rather than silently applied: (1) the 07-22 cohort estimator of r_A is
**retired** and replaced by the stationary no-outcome-share test, with the median held rather than jumped;
(2) the direction-of-bias argument for the incremental CFR is **flipped** (acceleration, not deceleration),
which is why I did not follow the contemporaneous CFR's −9.4% fall into the medians.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty.** Not measurable in-repo; interpolated between two
   in-repo anchors (Uganda 0.100 [0.018, 0.284] and DRC's own confirmed-case CFR 0.520). Everything in the DRC
   case row scales with it: p_true = 0.30 -> factor 2.14; p_true = 0.45 -> factor 1.43. The implied 90% band on
   p_true from my paired tails is 0.520 x (0.395/0.645) = **0.319** to 0.520 x (0.785/0.935) = **0.437**; its
   lower edge sits above the Uganda benchmark's upper CI bound (0.284), so the two in-repo anchors are
   contiguous but not overlapping — the same mild tension flagged in prior runs.
2. **Is the +12.0% re-acceleration in case bookings a wider net or more transmission?** This is now the widest
   driver of the DRC case interval. The alert channel is dark since 08-04 (32 days) so it cannot be settled
   directly; the fact that deaths did not follow (+1.5%) favours the wider-net reading and is why r_c rose, but
   6 days of lag is short. If it is transmission, r_c is nearer 0.51; if it is detection, nearer 0.68.
3. **r_A rests on an unobserved quantity.** The stationary test needs the mean confirmation->outcome-recording
   lag, which the repo does not report; at 18 days it implies 7.3% unaccounted, at 24 days it implies none.
   That single unknown spans r_A ≈ 0.93–0.99.
4. **`CFR_obs` carries roughly ±7%** (0.490 / 0.520 / 0.560). Sensitivity, holding r_d = 0.810 and
   p_true = 0.3788: CFR_obs = 0.490 -> r_c = 0.810 x 0.3788/0.490 = 0.306828/0.490 = **0.626** (factor 1.60);
   CFR_obs = 0.560 -> 0.306828/0.560 = **0.548** (factor 1.83).
5. **Two surveillance channels are dark and getting darker.** Alert inflow and the investigation queue stop at
   08-04 (**32** days, was 24); suspected deaths stop at 07-11 (**56** days, was 48). The queue figure used in
   the §3.8 feasibility check (21140) is an extrapolation at +242.1/day, not an observation.
6. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r ≈ 0.941;
   flow reading -> 0.690–0.807. It is the widest single input to the deaths interval and has not been published
   for 56 days.
7. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, insecure/M23
   zone coverage, lab turnaround, DRC contact-follow-up completeness, or vaccination.** Confirmed by grep
   across `data/` (0 matches, 0 files). Handled by widening intervals, not by shifting medians. This remains
   the largest structural data gap for the deaths rows, and the reason the DRC deaths low tail is longer than
   its high tail.
8. **The pipeline improvement could be a one-week phenomenon.** The +0.020 on r_d rests substantially on a
   16-day clean run and six validated reconstructions. If the deaths column starts dropping again next week,
   part of that move should be given back. I regard the *validations* as durable evidence (they are facts about
   what happened to material previously thought missing) and the *16-day streak* as provisional.
9. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths into
   the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94.
10. **Permanent vs recoverable split is not directly observable.** The 07-22 sweep and this week's five
    validated fills both prove material moves from "missing" to "reported"; the 09-01 companion backfill run
    puts the *permanent* residue of one week's cohort at 0.041 (DRC cases) / 0.066 (DRC deaths). My medians
    reflect only the never-captured residual.
11. **Uganda is coarse, stale and possibly moot.** n = 20 with 2 deaths makes the death row integer-grained;
    the as-of date has not advanced in 42 days and the case series has gained no rows in six weeks; and 37+
    consecutive zero-case days with all contacts closed mean Uganda may already have met an end-of-outbreak
    criterion (2 x the in-repo 21-day follow-up period from 2026-06-21 lands on 2026-08-02), in which case the
    whole Uganda block is retrospective rather than wrong. Nothing in the repo confirms a declaration.
12. **The 08-25 revision (2755 -> 2744) is small but shows values are not immutable.** One published core value
    changed by −11 this week. Every de-lagged cohort here is recomputed on current values, but a future
    revision would move them again.

---

## 9. Self-check performed

- Every row: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. **Pass**
  (min reporting_rate 0.395, max 0.982; min factor 1.02; max underreporting_rate 0.605).
- Coherence per (country, metric) at the median and all four bounds — `underreporting_rate = 1 −
  reporting_rate` exactly, and `underreporting_factor = 1/reporting_rate` to 2 dp, with tails inverted (the
  upper tail of `reporting_rate` is the lower tail of the other two):
  - **DRC cases:** 1/0.785 = 1.273885 -> **1.27**; 1/0.675 = 1.481481 -> **1.48**; 1/0.590 = 1.694915 ->
    **1.69**; 1/0.505 = 1.980198 -> **1.98**; 1/0.395 = 2.531646 -> **2.53**. Rates: 1−0.785 = 0.215;
    1−0.675 = 0.325; 1−0.590 = 0.410; 1−0.505 = 0.495; 1−0.395 = 0.605 ✓
  - **DRC deaths:** 1/0.935 = 1.069519 -> **1.07**; 1/0.870 = 1.149425 -> **1.15**; 1/0.810 = 1.234568 ->
    **1.23**; 1/0.740 = 1.351351 -> **1.35**; 1/0.645 = 1.550388 -> **1.55**. Rates: 0.065 / 0.130 / 0.190 /
    0.260 / 0.355 ✓
  - **Uganda cases:** 1/0.965 = 1.036269 -> **1.04**; 1/0.920 = 1.086957 -> **1.09**; 1/0.870 = 1.149425 ->
    **1.15**; 1/0.783 = 1.277139 -> **1.28**; 1/0.620 = 1.612903 -> **1.61**. Rates: 0.035 / 0.080 / 0.130 /
    0.217 / 0.380 ✓
  - **Uganda deaths:** 1/0.982 = 1.018330 -> **1.02**; 1/0.960 = 1.041667 -> **1.04**; 1/0.920 = 1.086957 ->
    **1.09**; 1/0.848 = 1.179245 -> **1.18**; 1/0.718 = 1.392758 -> **1.39**. Rates: 0.018 / 0.040 / 0.080 /
    0.152 / 0.282 ✓
  **Pass.**
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 12 rows, in every quantity's own orientation.
  **Pass.**
- 6 rows per country (3 quantities x 2 metrics), 12 data rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; **no** `horizon` or
  `days_from_anchor` column; rates to 3 dp, factors to 2 dp. **Pass.**
- No `reporting_rate` = 1.000 anywhere (max 0.982, an interval bound, not a median); per-country and
  per-metric differences justified in §5. **Pass.**
- Country-specific anchors carried per row (DRC 2026-09-05, Uganda 2026-07-28); countries and metrics never
  merged. **Pass.**
- No existing `forecasts/underreporting/2026-09-08.csv` was overwritten (the directory previously held
  2026-07-28, 08-04, 08-11, 08-18, 08-25 and 09-01 only), so no `_v2` suffix was required. **Pass.**
- The one same-date source conflict in the new window (08-25) was identified and reconciled in favour of the
  national sitrep per the authority rule, and the affected cohort CFR was recomputed. **Pass.**
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, or the two in-repo reasoning files. No external or remembered
  number is used; the only benchmark applied is derived in-repo and labelled in §4.1. **Pass.**
