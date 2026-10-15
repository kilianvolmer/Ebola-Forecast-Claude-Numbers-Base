# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-08-25 (Tuesday; from run context — no clock available)
**Type:** present-state nowcast of the **permanent** undercount — confirmed cases and confirmed deaths that are
never captured in the reported series. Keyed to `anchor_date`. Explicitly **not** a +1..+4-week forecast of
counts, regime or spillover, and **not** late-reporting backfill (material that will eventually appear).
Where a signal mixes the two, I say so and carry only the never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-08-25.csv` (12 data rows = 2 countries x 2 metrics x 3 quantities)
**Prior companion:** `reasoning/2026-08-18_underreporting.md` — used as a **prior, not copied**; every number
below is re-derived from the data files. §7 states what moved and why.

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected in isolation, suspected under investigation; 2026-05-14 -> **2026-08-22** (92 dated rows; **7 new rows** this week, 08-16…08-22) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date` **2026-08-20** for **all four** core indicators: cases **5375**, deaths **2557**, recovered **1167**, isolation **737**. Suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `insp_fallback` = sitrep **N°100 of 22-08-2026** with only **two of seven** indicators extracted (`grid_indicators_found` = cases, recovered; deaths in `missing_columns`). `insp_gap_fallbacks` add N°94 (08-16), N°96 (08-18), N°99 (08-21), N°100 (08-22), each with only two indicators found — see §1.1 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28** only (no third row). 15 of 16 fields identical between them; **`total_persons_tested` on the 07-28 row has moved 2482 -> 3525** (the first Uganda field to change in four weeks). Both rows: 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows, unchanged for a **fourth** week); last new case 2026-06-21; every row 06-22…07-28 reads `0,20` |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "**Updated 28 days ago**" (was 21), `case_series_end` 2026-07-28, `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` 20, `latest_total_persons_tested` **3525** (was 2482) |
| `data/processed/outdated_INSP_reports.csv` | Still exactly **3** superseded sitrep PDFs, newest `moved_at` 2026-07-28 -> **no republication event in 28 days**; used qualitatively only |
| `reasoning/2026-08-18_underreporting.md` | Prior (DRC r_c 0.555 / r_d 0.765; Uganda 0.860 / 0.910), its `CFR_obs` = 0.550 de-lagging method (re-derived and extended here in §3.4), its 07-22 dump sizing (289 cases / 196 deaths, re-verified from the CSV in §3.2), and its Uganda binomial benchmark (re-verified by hand in §4.1) |
| `reasoning/2026-08-18_future-underreporting.md` | Companion **backfill** run; read only to keep the permanent/recoverable split explicit (its `still_unreported_fraction` at +4 weeks = DRC cases **0.033**, deaths **0.058**; Uganda cases **0.026**, deaths **0.033** — a *bridge*, not an ascertainment estimate). Also its characterisation of an **08-09 shallow dump** (depth 2.16% cases / 2.68% deaths), used in §3.2 as the alternative sweep-clock reading |

### 1.1 Data-quality events this week (all publication-side; two require a documented reconstruction)

1. **The anchor is the cleanest of any run so far.** The per-indicator mirror CSVs — the authoritative INSP chain —
   now carry **2026-08-20** for cases (5375), deaths (2557), recovered (1167) **and** isolation (737). Last week
   the anchor rested on a single sitrep grid scrape and isolation was 9 days stale. This week all four core
   indicators land on the same date from the mirror. **`anchor_date` = 2026-08-20.**
2. **The two post-anchor rows (08-21, 08-22) are column-mis-mapped, and 08-22 has no case value at all.**
   - `08-21` reads `2606,,5458` (cases, deaths, recovered) and `insp_gap_fallbacks` N°99 carries
     `cases: "2606", recovered: "5458"` with deaths in `missing_columns`. As printed this is impossible: cases
     would fall 5375 -> 2606 and recovered would jump 1167 -> 5458 (+4291 in a day) then fall to 1200. Read with
     the two extracted fields swapped, **cases = 5458 (+83), deaths = 2606 (+49)**, both strictly monotone from
     08-20 and with day ratio 49/83 = **0.590**, on the running 0.48–0.59 band.
   - `08-22` reads `2642,,1200`; N°100 carries `cases: "2642", recovered: "1200"`. 2642 cannot be cases
     (5458 the day before) but fits deaths exactly (2606 -> **2642**, +36); 1200 fits recovered (1167 at 08-20 ->
     **1200**). So 08-22 gives **deaths 2642 and recovered 1200, and no case count**.
   - Same class of defect as last week's 08-12/13/14 swap (which I re-adopt: deaths 2184 / 2214 / 2272). Note
     `08-16` (`5021,,1061`) and `08-18` (`5208,,2476`) also lose deaths from the grid; 08-16's two values are
     correctly placed (cases 5021, recovered 1061), while 08-18's 2476 is **deaths** (2420 -> 2476 -> 2516), not
     recovered (1091 -> 1152). Reconstructed 08-18 deaths increment +56 against +103 cases = 0.544 ✓.
   - **Load-bearing check:** nothing in the headline arithmetic depends on any reconstruction. The anchor
     (08-20) and every 7-day window ending on or before it come from the mirror. The 08-21/08-22 reconstructions
     are used only as *corroborating* de-lagged cohort reads (§3.4) and as the 6-day trend check (§3.1).
   - **Because the deaths column is the one the grid scraper drops (4 of 7 days: 08-16, 08-18, 08-21, 08-22),
     this is a deaths-specific pipeline weakness** and is carried as interval width plus a small refusal to
     improve the deaths median.
3. **The suspected-case and under-investigation channels are dark for 16 days** (`latest_date` 2026-08-04, values
   270 and 13393; 08-04 -> 08-20). Alert inflow and queue depth carry **no new information** for a third
   consecutive week, and the gap has widened 11 -> 16 days. Handled explicitly in §3.5.
4. **`national_cumulative_suspected_deaths` has now been unpublished for 40 days** (last value 91 on 07-11;
   07-11 -> 07-31 = 20 d, + 20 = **40 d**) and is in `missing_columns` for N°94, N°96, N°99, N°100 and every
   earlier fallback.
5. **Isolation capacity is being published again, and it recovered.** The CSV now carries isolation for 08-15
   (**730**, blank last week), 08-17 (**782**), 08-19 (**837**) and 08-20 (**737**), against a single stale
   570 (08-11) last week. This is the biggest substantive change of the week (§3.5).
6. The corrupt **08-06** row (`5,53,3,4,,2,`) and the cumulative-free **08-05** row (investigation stock 14673
   only) are unchanged and remain excluded.
7. **Uganda's testing counter moved.** `total_persons_tested` on the 07-28 row went **2482 -> 3525** (+1043) and
   `latest_total_persons_tested` = 3525, while `cumulative_confirmed_cases` stayed at 20, `cumulative_deaths`
   at 2, and all 14 other fields were byte-identical. First genuine new Uganda information in four weeks (§4.2).

**Source-agreement / authority check.** DRC has one authoritative provenance chain (INSP, the national MoH
institute) reaching the repo two ways: the per-indicator mirror CSVs (through 08-20) and direct sitrep grid
scrapes into the metadata (08-21, 08-22). They do not overlap on any date, so there is no mirror-vs-sitrep
conflict to reconcile; where they would ever disagree, the direct national sitrep read is preferred per the
authority rule, but for the **anchor** the mirror is the only source carrying all four indicators on one date and
is itself an INSP product, so no authority question arises. Uganda has a single national-MoH dashboard source;
its snapshot CSV, case series and metadata agree exactly (20 cases, 2 deaths, 3525 tested, as-of 2026-07-28).
**No aggregator-vs-MoH conflict exists anywhere in the repo.**

**Benchmark availability — stated plainly.** There is **no external expected-BDBV-CFR band anywhere in this
repository.** `Grep` over `data/` for `burial|community_death|abscond|M23|refus|turnaround|distrust|vaccin|insecur`
(case-insensitive) returns **0 matches across 0 files**. The only CFR benchmark applied below is derived
**inside the repo** — Uganda's fully-resolved cohort CFR of 2/20 (§4.1) — and it is labelled and treated as
highly uncertain (n = 20). No remembered or outside number is used anywhere in this file.

---

## 2. Frame

### 2.1 Countries in / out

**Included — DRC.** Large and active transmission: 8 confirmed cases on 2026-05-14 -> **5375** on 2026-08-20;
+430 confirmed cases and +232 confirmed deaths in the 5 days since the prior anchor (08-15).

**Included — Uganda, with the same standing caveat.** `local_cases` = 5 alongside `imported_cases` = 15, i.e.
documented in-country onward transmission, so this is **not** a single-imported / recovered / medevac-only
situation and is not excludable on that ground. But Uganda's own transmission is, on the data, **over or
dormant**: `new_confirmed_cases` = 0 on every one of the **37** consecutive observed days 2026-06-22 -> 2026-07-28,
`active_contacts_under_follow_up` = 0, `current_admissions` = 0, all outcomes resolved (18 + 2 = 20). For a
**fourth** consecutive week the case series received no new days (`case_series_rows` still 66,
`case_series_end` still 07-28). The Uganda rows are therefore a **retrospective ascertainment statement about
the cumulative 20 cases / 2 deaths**, not a statement about an ongoing epidemic.

**Excluded.** None on the medevac/imported rule: no third country appears anywhere in `data/processed/`, so
there is no imported-only or medevac-only jurisdiction in the repo to drop. (Uganda's 15 imported cases sit
*inside* an included country alongside 5 locally acquired ones; they are not a separate excludable jurisdiction.)

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-08-20** — newest reliable counts in the repo: **5375 confirmed cases, 2557
  confirmed deaths**, 1167 recovered, 737 in isolation, all four from the per-indicator INSP mirror with
  `latest_date` = 2026-08-20. **Five** days before `forecast_date`. Monotone from the 08-19 row (5290 / 2516 /
  1152): +85 cases, +41 deaths, +15 recovered.
  I do **not** anchor at 08-22 even though a deaths value exists there (2642), because **no case count exists on
  08-22** and an anchor must carry both metrics; and I do not anchor at 08-21 because both of its values require
  the §1.1.2 swap reconstruction while 08-20 needs none.
  Calendar check: 2026-01-01 is a Thursday; 08-20 = day-of-year 31+28+31+30+31+30+31+20 = 232,
  (232−1) mod 7 = 0 -> **Thursday**; cross-check 2026-08-25 = day 237, (237−1) mod 7 = 5 -> **Tuesday** ✓, and
  2026-07-28 = day 209, (209−1) mod 7 = 5 -> **Tuesday**, matching `dashboard_as_of_text` "Tuesday, 28 July
  2026" ✓.
  Suspected cases / under-investigation are current only to **08-04** and suspected deaths to **07-11**; each
  staleness gap is handled where that indicator is used.
- **Uganda: `anchor_date` = 2026-07-28** — `dashboard_as_of_date` and `case_series_end`: **20 confirmed cases,
  2 deaths**, 18 recoveries, **3525** persons tested. **Twenty-eight** days before `forecast_date`.

**Uganda anchor caveat.** `dashboard_updated_relative` = "Updated 28 days ago" and 07-28 + 28 = **2026-08-25** =
`forecast_date` exactly, so this run's scrape did execute today and found the as-of date still 07-28. The freeze
of the *as-of date* is therefore confirmed and dated at 28 days. **But it is no longer a total freeze:** the
testing counter moved +1043 (§1.1.7), which is direct evidence the surveillance machinery kept operating during
the dark period. That distinction is what turns this week's Uganda move upward rather than downward (§4.2).

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities at the anchor (2026-08-20)

- Confirmed cases C = **5375**; confirmed deaths D = **2557**; recovered R = **1167**; in isolation **737**.
- Crude cumulative CFR = 2557 / 5375 = **0.4757**.
  [check: 5375 x 0.475 = 2553.125; 2557 − 2553.125 = 3.875; 3.875/5375 = 0.000721 -> 0.475721 ✓]
- Resolved outcomes = 2557 + 1167 = **3724**; confirmed cases with no recorded outcome = 5375 − 3724 =
  **1651** = 1651/5375 = **30.72%** [5375 x 0.307 = 1650.1; 0.9/5375 = 0.000167 -> 0.307167 ✓].
- No-outcome share over time: 38.25% (07-25) -> 35.98% (08-02) -> 34.81% (08-08) -> 33.29% (08-11) ->
  31.95% (08-15) -> **30.72%** (08-20). Falling monotonically for seven weeks = outcome recording is genuinely
  and steadily improving.

**Increments since the prior anchor (08-15 -> 08-20, 5 days):** cases **+430** (86.00/day), deaths **+232**
(46.40/day), recovered **+127** (25.40/day). [430/5 = 86.0 ✓; 232/5 = 46.4 ✓; 127/5 = 25.4 ✓]

**Daily increments in the new window** (08-18 deaths and 08-21 both values per the §1.1.2 reconstruction):

| date | Δ cases | Δ deaths | Δ recovered | Δd/Δc |
|---|---|---|---|---|
| 08-16 | +76 | — | +21 | — |
| 08-17 | +84 | +95 (2 d) | +30 | 0.594 (2 d, /160) |
| 08-18 | +103 | +56 | — | 0.544 |
| 08-19 | +82 | +40 | +61 | 0.488 |
| 08-20 | +85 | +41 | +15 | 0.482 |
| **sum 08-15 -> 08-20** | **430** | **232** | **127** | **0.5395** |
| 08-21 (reconstructed) | +83 | +49 | — | 0.590 |
| 08-22 (deaths only) | — | +36 | +33 (2 d) | — |

[76+84+103+82+85 = 430 ✓; 95+56+40+41 = 232 ✓; 21+30+61+15 = 127 ✓. Case increments are strikingly regular —
76, 84, 103, 82, 85, 83 — range 76–103, i.e. **no reconciliation dump in this window** (§3.2).]

### 3.1 Signal A — growth decelerated and the apparent CFR eased with it (direction: reported < true for cases, but by slightly less than last week)

Clean 7-day increments (windows start on/after 07-25 so the 07-22 dump is excluded):

| window | new confirmed cases | /day | new confirmed deaths | /day | incremental CFR |
|---|---|---|---|---|---|
| 07-25 -> 08-01 (7 d) | 3748 − 3200 = **548** | 78.29 | 1657 − 1405 = **252** | 36.00 | 252/548 = **0.4599** |
| 08-01 -> 08-08 (7 d) | 4209 − 3748 = **461** | 65.86 | 1916 − 1657 = **259** | 37.00 | 259/461 = **0.5618** |
| 08-08 -> 08-15 (7 d) | 4945 − 4209 = **736** | 105.14 | 2325 − 1916 = **409** | 58.43 | 409/736 = **0.5557** |
| 08-15 -> 08-20 (5 d) | 5375 − 4945 = **430** | 86.00 | 2557 − 2325 = **232** | 46.40 | 232/430 = **0.5395** |
| 08-15 -> 08-21 (6 d, reconstructed) | 5458 − 4945 = **513** | 85.50 | 2606 − 2325 = **281** | 46.83 | 281/513 = **0.5478** |

[430 x 0.5395 = 231.99 ✓; 513 x 0.5478 = 280.9 ✓.]

Smoothed 13 days 08-08 -> 08-21: cases 5458 − 4209 = **1249** (96.08/day), deaths 2606 − 1916 = **690**
(53.08/day), ratio 690/1249 = **0.5524** [1249 x 0.5524 = 689.9 ✓].

**Last week's surge partially reversed, symmetrically in both metrics.** Case bookings fell 105.14 -> 85.50/day
(85.50/105.14 = 0.8132, **−18.7%**) and death bookings fell 58.43 -> 46.83/day (46.83/58.43 = 0.8015,
**−19.9%**). Because the two decelerated by almost the same amount, the incremental CFR barely moved
(0.5557 -> 0.5478, **−1.4%**).

**The growth-direction argument now cuts the other way.** Last week I argued that under *growth* an incremental
death:case ratio is biased **down** (the death numerator belongs to a smaller, earlier case cohort), so 0.556 was
a floor. This week the series is **decelerating**, so the same mechanic biases the ratio **up**: the death
numerator now belongs to a *larger* earlier cohort. Removing the lag explicitly — deaths accrued 08-15…08-21
(281) against cases accrued in the 6-day window shifted back 6 days, 08-09…08-15 (4945 − 4381 = **564**, i.e.
94.0/day) — gives 281/564 = **0.4982**. That is *below* the contemporaneous 0.5478, confirming the direction of
the bias. (It is itself a lower bound, since some of that cohort dies after 08-21.)

So the honest reading is that the apparent confirmed-case CFR is **plateauing near 0.53**, not still climbing:
0.548 (contemporaneous, upper-biased in decline) and 0.498 (lag-corrected, lower-biased by censoring) bracket it.

Two checks before I lean on it:
1. **Is the deceleration real or a publication artefact?** Real, as far as the repo can say. All seven days
   08-16…08-22 produced a sitrep row, and the five case increments before the anchor (76, 84, 103, 82, 85) are
   the tightest run in the series — no missing days to absorb, no dump. There is no publication hole in this
   window comparable to 08-05…08-07.
2. **Is alert inflow confirming it?** Still **unknown** — the suspected-case channel is dark since 08-04
   (§1.1.3), now 16 days. Last measured, 08-01…08-04 mean alert inflow was (227+275+301+270)/4 = 1073/4 =
   **268.25/day**. I cannot distinguish "transmission slowed" from "case-finding slowed"; the second would push
   r_c *down*, the first is neutral for ascertainment. This remains the single biggest reason DRC's case interval
   stays wide, and it is the reason this week's upward move in r_c is small.

Net: the case row's dominant driver (an elevated and rising apparent CFR) has stopped strengthening. Direction is
still firmly reported < true, but the magnitude eases slightly.

### 3.2 Signal B — count-harmonisation sweeps (direction: reported < true; measured floor, death-weighted)

The 2026-07-22 event, re-checked from the CSV: baseline from the nine non-dump flanking days 07-18…07-21 and
07-23…07-27 = cases (77+79+50+63+68+102+125+62+98)/9 = 724/9 = **80.44/day**; deaths
(37+37+32+34+40+45+51+32+50)/9 = 358/9 = **39.78/day**. Excess booked on 07-22 = 369 − 80 = **289 cases** and
236 − 40 = **196 deaths**.

Two readings of its depth, both showing deaths deeper than cases:
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths ->
  deaths **18.97/11.40 = 1.66x** as deep proportionally.
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR 358/724 =
  **0.4945** -> the sweep was **1.37x** more death-heavy than the running series, and recovered rose only +13
  that day: a retrospective sweep of fatal/community material, not a general data migration.

**This week contains no sweep.** The largest single-day case increment in 08-16…08-21 is +103 (08-18) against a
window mean of 85.5 — a 1.20x day, versus 07-22's 369/80.4 = **4.59x**. Death increments (56, 40, 41, 49, 36)
are equally flat.

**Sweep clock — two readings, both stated.** If the last reconciliation was the large **07-22** event, the clock
reads 07-22 -> 08-20 = **29 days** against the visible inter-sweep cadence (05-28/29, 06-29/30, 07-06, 07-22 ->
gaps 32, 7, 16 days, mean ≈ 18). If the shallow **08-09** event identified in the companion backfill run
(depth 2.16% cases / 2.68% deaths) counts, the clock reads **11 days**. Pro-rating the last full inter-sweep
interval (16 days, which released 11.40% of cases and 18.97% of deaths):

| clock | held-but-unprinted cases | held-but-unprinted deaths |
|---|---|---|
| 29 d (since 07-22) | 29/16 x 11.40% = **20.7%** | 29/16 x 18.97% = **34.4%** |
| 11 d (since 08-09) | 11/16 x 11.40% = **7.8%** | 11/16 x 18.97% = **13.0%** |

[1.8125 x 11.40 = 20.66; 1.8125 x 18.97 = 34.38; 0.6875 x 11.40 = 7.84; 0.6875 x 18.97 = 13.04 ✓]

**Most of that is recoverable backfill, not permanent loss** — the 08-18 companion backfill run puts the
*permanent* residue at **0.033** (cases) / **0.058** (deaths), both **lower** than the 08-11 run's 0.040 / 0.072.
Signal B therefore enters here as (i) a hard floor ruling out high reporting rates and (ii) proof that the gap is
death-weighted, **not** as a median-setter. Compared with last week, its net contribution is slightly *less*
negative: the companion's permanent residue fell, and the 11-day reading is now available as a second clock.

### 3.3 Signal C — the suspected-death channel, now dark for 40 days (direction: reported < true; deaths only; ambiguous magnitude, un-narrowable)

`national_cumulative_suspected_deaths` still stops at **2026-07-11, value 91** — **40 days stale** at the anchor
(was 35) — and the metadata lists it in `missing_columns` for N°94, N°96, N°99, N°100 and every earlier fallback.
Because the reported metric is **confirmed** deaths only, probable Ebola deaths are structurally excluded from
the numerator forever unless a swab is obtained.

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

The two readings straddle **0.69–0.94**; midpoint ~**0.80**, where I centre this channel (unchanged in value).
One mitigating change: the confirmed-death flow it was calibrated against has fallen from 58.4/day (last week) to
**46.4/day**, so the extrapolation stretch is now **46.4/24.0 = 1.93x** rather than 2.4x. Against that, the
channel is 5 days darker. Net: unchanged centre, still the widest single input to the deaths interval.

### 3.4 Signal D — the observed confirmed-case CFR, de-lagged and re-derived

**De-lagged cohort CFRs** (cumulative cases reported by T vs cumulative deaths reported by T+6; under growth this
is a *lower* bound on the cohort's true confirmed-case CFR):

| cohort T | cases by T | deaths by T+6 | CFR |
|---|---|---|---|
| 08-04 | 3973 | 2061 (08-10) | **0.5187** |
| 08-08 | 4209 | 2272 (08-14, reconstructed) | **0.5398** |
| 08-09 | 4381 | 2325 (08-15, direct) | 2325/4381 = **0.5307** |
| 08-11 | 4566 | 2420 (08-17, mirror) | 2420/4566 = **0.5300** [4566 x 0.53 = 2419.98 ✓] |
| 08-12 | 4665 | 2476 (08-18, reconstructed) | 2476/4665 = **0.5308** [4665 x 0.53 = 2472.45; +3.55/4665 ✓] |
| 08-13 | 4727 | 2516 (08-19, mirror) | 2516/4727 = **0.5322** [4727 x 0.532 = 2514.8 ✓] |
| 08-14 | 4843 | 2557 (08-20, mirror) | 2557/4843 = **0.5280** [4843 x 0.528 = 2557.1 ✓] |
| 08-15 | 4945 | 2606 (08-21, reconstructed) | 2606/4945 = **0.5270** [4945 x 0.527 = 2605.0 ✓] |
| 08-16 | 5021 | 2642 (08-22, reconstructed) | 2642/5021 = **0.5262** [5021 x 0.526 = 2641.0 ✓] |

Mean of the six most recent (08-11…08-16) = (0.5300+0.5308+0.5322+0.5280+0.5270+0.5262)/6 = 3.1742/6 =
**0.5290**. **The rise has stopped.** Last week's story was a monotone climb 0.474 -> 0.519 -> 0.531/0.540; this
week six consecutive independent constructions sit in a 0.526–0.532 band with a mild *downward* drift, and three
of the six (08-11, 08-13, 08-14) come straight from the mirror with no reconstruction at all.

**Outcome-resolution reading (post-dump 07-22 cohort).** T = 07-22, cases **2905**. Deaths by 07-28 interpolated
between 07-27 (1487) and 07-30 (1587) = 1487 + 100/3 = **1520.3**. Recoveries by 08-22 (31 days later) =
**1200**. Resolved = **2720.3** = 93.64%; **unaccounted = 184.7 = 6.36%** [184.7/2905 = 0.06358 ✓].
Resolved-outcome CFR = 1520.3/2720.3 = **0.5589**; bounds if all unaccounted survived / died = 1520.3/2905 =
**0.5234** / 1705/2905 = **0.5869**.
Last week the same cohort at 24 days' recovery maturity gave 11.87% unaccounted and a resolved CFR of 0.5938; at
31 days it gives 6.36% and 0.5589. **~5.5 pp of what looked like permanent loss last week resolved into recorded
recoveries** — direct evidence that a substantial part of the "unaccounted" residue was recovery lag, not loss.

*Over-credit caveat:* recoveries at 08-22 may include people confirmed after 07-22, which would inflate the
cohort's apparent resolution. Bracketing: if 5% of the 1200 recoveries are post-cohort, unaccounted =
2905 − 1520 − 1140 = 245 = **8.4%**; if 15%, unaccounted = 2905 − 1520 − 1020 = 365 = **12.6%**.
**Adopted unaccounted range 6.4–12.6%, centre ~9.5%** (last week 11.87%).

(Pooled resolved-outcome CFR at the anchor, the known-biased-up estimator: 2557/3724 = **0.6866**, down from
2325/3365 = **0.6909** at 08-15 as recoveries mature — the bias continues to shrink.)

**Crude CFR climb has halved.** 0.4552 (08-08) -> 0.4661 (08-11) -> 0.4702 (08-15) -> **0.4757** (08-20).
08-15 -> 08-20: (0.47572 − 0.47017)/5 = 0.00555/5 = **0.001110/day**, against last week's **0.00214/day** —
a factor of 0.001110/0.00214 = **0.519**. Extending to 08-21 (2606/5458 = **0.4777** [5458 x 0.4775 = 2605.2 ✓]):
(0.47765 − 0.47017)/6 = **0.001247/day**, still ~58% of last week's rate. Last week's "2.1x re-acceleration" has
reversed.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.540**, plausible range **[0.505, 0.585]**
> (six de-lagged cohorts averaging 0.5290, all lower bounds; lag-corrected incremental 0.4982, also a lower
> bound; contemporaneous incremental 0.5478 / 0.5524, upper-biased under deceleration; post-dump
> resolved-outcome 0.5589 with bounds [0.5234, 0.5869]; crude 0.4757 as a right-censored floor; pooled
> resolved-outcome 0.6866 as an extreme upper). Prior adopted 0.550 — this is a **−1.8%** move, driven by the
> de-lagged series plateauing and the crude climb halving.

**Sub-signal for deaths, from the same arithmetic.** The unaccounted outcomes in the 07-22 cohort (centre 9.5%
of 2905 = **276**) are lost-to-follow-up / abscondment / unrecorded outcomes among people who *are* counted as
confirmed cases. Any who died is a **missed confirmed death** — the one channel of death loss the repo lets me
quantify directly:

| share of the ~276 unaccounted who died | missed deaths | implied r_d within the register |
|---|---|---|
| 20% | 55 | 1520/1575 = **0.965** |
| 33% | 91 | 1520/1611 = **0.944** |
| 50% | 138 | 1520/1658 = **0.917** |

> **r_d given confirmation ("within-register death recording") ≈ 0.92–0.965, centre ~0.94** — up from last
> week's 0.93, on the same cohort observed 7 days more maturely. Corroborated by the no-outcome share at the
> anchor continuing to fall (33.29% -> 31.95% -> **30.72%**, §3.0) and by the pooled resolved-outcome bias
> shrinking (0.6909 -> 0.6866).

### 3.5 Signal E — capacity: isolation per case **recovered sharply**; queue channel still dark (direction: net up, and this is the week's decisive signal)

- **Isolation capacity per case reversed last week's collapse.** `national_suspected_cases_in_isolation`:
  680 (07-06) -> 595 (08-08) -> 570 (08-11) -> **730** (08-15) -> **782** (08-17) -> **837** (08-19) ->
  **737** (08-20, = anchor date, from the mirror). Stock is up 570 -> 737 = **+29.3%** since 08-11.
  Beds per weekly confirmed case (stock at date T ÷ cases booked in the 7 days ending T):

  | date | isolation stock | cases in prior 7 d | beds per weekly case |
  |---|---|---|---|
  | 07-06 | 680 | 1708 − 1333 = 375 | **1.813** |
  | 08-08 | 595 | 4209 − 3748 = 461 | **1.291** |
  | 08-11 | 570 | 4566 − 3973 = 593 | **0.961** |
  | 08-15 | 730 | 4945 − 4209 = 736 | **0.992** |
  | 08-17 | 782 | 5105 − 4449 = 656 | **1.192** |
  | 08-19 | 837 | 5290 − 4665 = 625 | **1.339** |
  | **08-20 (anchor)** | **737** | 5375 − 4727 = **648** | **1.137** |

  [737/648: 648 x 1.1373 = 736.97 ✓. Mean of the three most recent = (1.192+1.339+1.137)/3 = 3.668/3 =
  **1.223**, i.e. **+27.2%** on 08-11's 0.961 (1.223/0.961 = 1.2726) and **+23.3%** on 08-15's 0.992.]
  Stock grew +29.3% while weekly incidence grew only 593 -> 648 = **+9.3%**. **Capacity is outpacing incidence
  for the first time since early July.** Last week this indicator was the single largest reason both medians
  fell; this week it reverses, and it is now measured *on the anchor date itself* rather than 9 days stale.
  Mechanism: more infections and deaths managed inside facilities -> higher probability of laboratory
  confirmation of both, and a post-mortem swab is far likelier for an in-facility death.
- **The investigation queue channel is still dark** (13393 at 08-04, now **16** days stale, §1.1.3). Its last
  contemporaneous reading was 13393/3973 = **3.371** pending per confirmed case. Computing it against the anchor
  gives 13393/5375 = 2.492, an **artefact** of a frozen numerator over a growing denominator, which I do not
  treat as evidence. Last measured queue growth: 12010 (07-25) -> 14673 (08-05) = +2663/11 d = **+242/day**;
  extrapolated 16 days to the anchor gives 13393 + 16 x 242 = **17265** (used only for the feasibility check in
  §3.8, flagged as extrapolation).

### 3.6 Signal F — reporting-system state (direction: mixed; net small positive for the anchor, widen for deaths)

Positives: seven sitrep rows for seven consecutive days 08-16…08-22; the mirror carries **all four** core
indicators at 08-20; isolation is being published again after 9 dark days; the anchor needs **no**
reconstruction. Negatives: the sitrep grid scraper extracted only **2 of 7** indicators on each of 08-16, 08-18,
08-21, 08-22, and the field it dropped every time was **deaths**; 08-22 has no case value at all; two of the
seven rows need a column swap; `outdated_INSP_reports.csv` shows no republication event in **28** days. Extraction
failure is a *pipeline* problem, not by itself an ascertainment loss, so this is carried as interval width plus a
refusal to let the deaths median rise as far as §3.4 and §3.5 alone would justify.

### 3.7 Signal G — not measurable in this repository (widen only, never shift)

`Grep` across `data/` for community-death share, unsafe/secure burial counts, abscondment or refusal counts,
M23 / insecure-zone coverage, lab turnaround and vaccination returns **0 matches in 0 files**. The task lists
these as signals; the repo contains no measurement of any of them. They are handled by widening intervals — they
all point the same way (more loss), which is why both DRC distributions keep a long low tail rather than a
symmetric band.

### 3.8 Combining for DRC

**Deaths.** Channels and their directions:

| channel | in-repo basis | implied factor |
|---|---|---|
| A: deaths of confirmed cases never recorded | ~9.5% unaccounted outcomes in the post-dump 07-22 cohort at 31 d maturity (§3.4) | r_A ≈ 0.92–0.965, centre **0.94** |
| B: deaths of people never confirmed as cases | suspected-death pool, both readings (§3.3) | r_B ≈ 0.69–0.94, centre **0.80** |
| harmonisation sweeps, 29 d (or 11 d) since last | ~34.4% (or 13.0%) death stock held-but-unprinted (§3.2) | floor; rules out high r_d |
| **isolation beds/weekly case 0.961 -> 1.137 (mean 1.223, +27.2%), stock +29.3% vs incidence +9.3%, measured at the anchor (§3.5)** | falling community-death share | **pushes up (decisive)** |
| no-outcome share 31.95% -> **30.72%**; pooled resolved-outcome bias 0.6909 -> 0.6866; ~5.5 pp of last week's "unaccounted" resolved into recoveries (§3.0, §3.4) | outcome recording improving | pushes up |
| suspected-death indicator dark **40 days** (§3.3) | weaker death channel, un-narrowable | pushes down / widen |
| deaths is the column the grid scraper drops (4 of 7 days); 2 of 7 rows need a swap (§3.6, §1.1.2) | deaths-specific pipeline weakness | widen / refuse to raise further |
| community-death share, unsafe burials, insecurity, M23, lab turnaround (§3.7) | **not in repo** | widen only |

Arithmetic: naive independent product of the two measurable channels = 0.94 x 0.80 = **0.7520**. That
double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths (channel A
material). The prior runs credited that overlap at about **+0.045 to +0.050** on the product; I apply **+0.045**
(slightly less than last week's credit, since channel A's loss is smaller this week so there is less overlap to
credit): 0.7520 + 0.045 = **0.7970**. Then net the remaining directional items: sweep 29 days overdue and
death-weighted **−0.010**; suspected-death channel 40 days dark **−0.005**; deaths-column extraction defect
**−0.005**. 0.7970 − 0.020 = **0.7770**.

> **DRC deaths: r_d median 0.780; 50% [0.705, 0.845]; 90% [0.600, 0.915].**
> Factor: median **1.28**, 90% [1.09, 1.67]. (Prior: 0.765 — a **+0.015** move that exactly reverses last week's
> −0.015, driven by the isolation-capacity recovery that was last week's decisive negative, by the
> within-register channel improving 0.93 -> 0.94 as the 07-22 cohort matured, and by an anchor carrying all four
> indicators from the mirror. Held back from a larger move by the 40-day-dark suspected-death channel, the
> 29-day sweep clock and the deaths-specific extraction defect.)

**Cases, via the CFR-gap identity.** Every confirmed death is also a confirmed case, so with
D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.540** (§3.4) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:

- **Lower anchor (in-repo, small-n, labelled uncertain):** Uganda's fully-resolved cohort CFR = 2/20 =
  **0.100**, exact 90% CI **[0.018, 0.285]** (re-verified by hand in §4.1) — same virus, same outbreak,
  near-complete ascertainment, ETU-treated, but n = 20 and 75% imported/screen-detected.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.540**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

`p_true` must exceed the Uganda anchor (far worse access and later presentation in DRC) and fall below 0.540
(the DRC register is severity-selected, so the missing stratum is milder). **I move `p_true` down modestly,
0.399 -> ~0.391**, reversing last week's upward move for exactly the reason that prompted it: isolation beds per
weekly case recovered +27%, so more true infections are now being treated, which genuinely lowers the true CFR
among infections. The move (−2.0%) is close to the move in `CFR_obs` (−1.8%), so the two roughly offset and r_c
moves mainly on r_d.

Sensitivity, holding r_d = 0.780 and CFR_obs = 0.540:

| p_true | r_c/r_d = p_true/0.540 | r_c | factor |
|---|---|---|---|
| 0.30 | 0.5556 | 0.433 | 2.31 |
| 0.35 | 0.6481 | 0.506 | 1.98 |
| **0.391** | **0.7244** | **0.565** | **1.77** |
| 0.45 | 0.8333 | 0.650 | 1.54 |
| 0.50 | 0.9259 | 0.722 | 1.38 |
| 0.540 | 1.0000 | 0.780 | 1.28 |

Adopted median **r_c = 0.565**, which by the identity implies
p_true = 0.540 x (0.565/0.780) = 0.540 x 0.724359 = **0.3912** [0.5 x 0.724359 = 0.3621795;
0.04 x 0.724359 = 0.0289744; sum 0.3911539 ✓] — a care/access multiplier of 0.3912/0.100 = **3.91x** over
Uganda's observed CFR (was 3.99x), and 0.3912/0.540 = **0.724** of DRC's own confirmed-case CFR (was 0.725).
Both sit strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: r_c median 0.565; 50% [0.475, 0.655]; 90% [0.355, 0.770].**
> Factor: median **1.77**, 90% [1.30, 2.82]. (Prior: 0.555; +0.010 on r_d's rise, with CFR_obs and p_true
> almost cancelling.)

**Independent joint-accounting check (does the pair hang together mechanistically?).** Write true deaths =
confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among never-confirmed cases,
p_m x M_c), where M_c = C_rep(1/r_c − 1):

- **At the medians:** C_true = 5375/0.565 = **9513** [0.565 x 9513 = 5374.8 ✓]; M_c = 9513 − 5375 = **4138**.
  D_true = 2557/0.780 = **3278** [0.780 x 3278 = 2556.8 ✓], so missed deaths = 721. With r_A = 0.94 (§3.4),
  U = 2557(1/0.94 − 1) = 2557 x 0.0638298 = **163**, leaving 721 − 163 = 558 deaths among 4138 missed cases ->
  **p_m = 558/4138 = 0.135** [4138 x 0.135 = 558.6 ✓]. A ~13.5% fatality among a never-detected stratum (mostly
  mild survivors plus a minority of unswabbed community deaths) is coherent, and sits just above Uganda's
  observed 0.100 in a treated cohort.
- **At the pessimistic tail** (r_c 0.355, r_d 0.600): C_true = 5375/0.355 = **15141**, M_c = **9766**;
  D_true = 2557/0.600 = **4262**, missed deaths 1705; with r_A = 0.92, U = 2557 x 0.0869565 = 222, leaving
  1483/9766 -> p_m = **0.152**. Still coherent.
- **At the optimistic tail** (r_c 0.770, r_d 0.915): C_true = 5375/0.770 = **6981**, M_c = **1606**;
  D_true = 2557/0.915 = **2794**, missed deaths 237; this requires r_A ≈ 0.965 (U = 2557 x 0.0362694 = 93),
  leaving 144/1606 -> p_m = **0.090** — marginally *below* Uganda's treated-cohort 0.100, i.e. the optimistic
  tail is only reachable under conditions the in-repo benchmark barely permits. Correctly the tight tail.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 3278/9513 = **0.3446** (crude, still
  right-censored); multiplied by the censoring ratio CFR_obs/crude = 0.540/0.47572 = **1.1351** gives
  0.3446 x 1.1351 = **0.3911** = the adopted p_true ✓ [0.3446 + 0.3446 x 0.1351 = 0.3446 + 0.04656 = 0.39116].
  The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 4138 missed cases against the last
  published queue of 13393 (08-04) = **30.9%**; against the extrapolated queue at the anchor (17265, §3.5) =
  **24.0%**. At the 5th percentile (r_c 0.355) it would be 9766/17265 = **56.6%**; at the 95th (r_c 0.770),
  1606/17265 = **9.3%**. A quarter of a pool under active investigation being genuine unconfirmed Ebola is
  plausible; 57% is a stretch, which is why lo90 is set at 0.355 and not lower. The largest group of missed
  cases — mild infections that never generate an alert — never enters the pool at all, which is what makes the
  median feasible.

**Why cases are worse ascertained than deaths in DRC.** The missing cases are overwhelmingly mild-to-moderate
infections that never seek care, never generate an alert, and survive — invisible by construction. A death
produces a body, a burial and, in this response, frequently a post-mortem swab; the 07-22 sweep recovering 196
deaths retrospectively (batch CFR 0.678, 1.37x the running rate; depth 18.97% vs 11.40%) is direct in-repo proof
that missed deaths are actively hunted and recovered, while missed mild cases are not. The gap is essentially
stable this week: r_d − r_c = **0.215** (was 0.210), and the implied ratio r_d/r_c = CFR_obs/p_true =
0.540/0.3912 = **1.380** (was 0.550/0.399 = 1.378) [check: 0.780/0.565 = 1.3805 ✓].

### 3.9 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 5375 / 0.565 = **~9513** (90%: 5375/0.770 = **6981** to 5375/0.355 = **15141**)
- Deaths: 2557 / 0.780 = **~3278** (90%: 2557/0.915 = **2794** to 2557/0.600 = **4262**)
- Implied crude (still right-censored) true CFR = 3278/9513 = **0.3446**; de-censored x1.1351 = **0.391** =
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
while DRC's `p_true` must far exceed 0.10 because care and access differ enormously. That is why `p_true` = 0.391
is placed between the anchors rather than at either one.

### 4.2 Uganda case-ascertainment signals

| signal | value (arithmetic) | direction |
|---|---|---|
| **testing intensity, materially higher** | `total_persons_tested` **3525** (was 2482) / 20 cases = **176.25 persons tested per confirmed case**, up **+42.0%** (176.25/124.1 = 1.4202). And **+1043 persons tested with zero new confirmed cases and zero new deaths** | **pushes r up — the median-moving new signal this week** |
| negative-test bound on the tested pool | if a fraction q of the 1043 newly tested were true-but-missed Ebola, P(0 detected) = (1−q)^1043 ≥ 0.05 requires 1043·ln(1−q) ≥ ln 0.05 = −2.9957 -> ln(1−q) ≥ −0.0028722 -> **q ≤ 0.00287**, i.e. **≤ 3.0 missed confirmable cases among the newly tested** at 95% | caps the missed count near ~3 |
| contact follow-up completion | 821/831 = **98.797%**; 831 − 821 − 0 active = **10 contacts (1.203%)** never completed 21 days and, with 0 active, permanently unresolved | tiny gap down |
| active contacts remaining | **0** — no open chains at the anchor | supports high r |
| alert verification | 594/604 = **98.344%**; 10 alerts (1.656%) never verified | tiny gap down |
| outcome completeness | 18 + 2 = 20 = **100%** resolved; 0 admissions | supports high r |
| case-free interval | last new case 2026-06-21 -> anchor 2026-07-28 = **37 consecutive observed zero days**. **Unchanged for a fourth week — no new days observed** | supports high r, but no *new* support |
| imported share | 15/20 = **75%** imported, 5/20 = 25% local; local-per-import = 5/15 = **0.333** | pushes r down: screening is fever/severity-biased, so *mild* importations from a ~57%-ascertained DRC epidemic are the likeliest misses |
| **importation pressure, now easing** | DRC confirmed incidence was **78.29/day** in the week ending 08-01 (the last week before Uganda's as-of date froze) and is **85.50/day** in 08-15…08-21 = **+9.2%** (85.50/78.29 = 1.0921), **down from +34.3%** last week (when the comparison was 105.14/day) | **relieves last week's one downward driver** |
| as-of date frozen **28 days** | `dashboard_as_of_date` still 07-28; `dashboard_updated_relative` "Updated 28 days ago" and 07-28 + 28 = 08-25 = forecast_date, so the scrape ran today; `case_series_rows` still 66 | no new case-series confirmation -> widen (§4.4) |

Combination: near-complete contact follow-up, **176.25** tests per case, full outcome resolution and 37 case-free
days still put Uganda far above DRC. The residual permanent gap is (i) the 1.203% follow-up / 1.656% alert
shortfall, (ii) mild community infections outside listed chains, and (iii) unascertained mild importations —
but the upstream pressure driving (iii) has fallen from +34.3% to +9.2% above the last-verified baseline, and
1043 additional tests returned nothing. Order of magnitude: **~3 missed cases on top of 20** (20/23 = 0.870,
20/24 = 0.833), and the negative-test bound independently caps the tested-pool misses at ~3.0.

Both new facts this week point up, so I reverse last week's small downward move:

> **Uganda cases: r_c median 0.870; 50% [0.790, 0.920]; 90% [0.640, 0.965].**
> Factor: median **1.15**, 90% [1.04, 1.56]. (Prior: 0.860 — a +0.010 move on +1043 negative tests, testing
> intensity +42.0%, and upstream DRC pressure falling from +34.3% to +9.2%; intervals narrowed slightly, from a
> 90% width of 0.340 to 0.325, because the testing counter's movement is genuine new confirmation that the
> ascertainment machinery kept operating during the dark period. No 1.000 reported.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder,
self-resolving one, so death ascertainment must sit **above** case ascertainment. Positives: 604 alerts worked at
98.344% verification; both known deaths captured; 100% outcome resolution; 0 pending admissions, hence no
pending-death pipeline at all; and **1043 more persons tested with no new death**. Negatives: with only 2 deaths
the estimate is coarse and integer-grained — one unascertained community death among an unascertained importation
would take r_d to 2/3 = **0.667** — and the as-of date leaves 28 days without a new case-series observation.

Probability-weighted: the modal outcome is that no death was missed (r_d = 1); assigning **24%** to "one death
missed" (r_d = 0.667), down from 27% last week on the extra 1043 negative tests and the reduced upstream
pressure, gives 0.76(1.000) + 0.24(0.66667) = 0.760 + 0.160 = **0.920**. Declining to report perfect
ascertainment:

> **Uganda deaths: r_d median 0.920; 50% [0.855, 0.960]; 90% [0.735, 0.982].**
> Factor: median **1.09**, 90% [1.02, 1.36]. (Prior: 0.910; +0.010 on the same reasoning.)

### 4.4 Anchor staleness / partly-frozen dashboard

The as-of date has been stuck at 07-28 for 28 days and the case series has gained no rows for four weeks. But the
freeze is **no longer total**: `total_persons_tested` moved 2482 -> 3525 on the 07-28 row, and
`latest_total_persons_tested` = 3525, so the dashboard's testing counter is live even while the headline as-of
date is not. Read carefully, that is the most informative Uganda datum available: the system tested 1043 more
people and confirmed nothing. A case occurring since would be a *count* change rather than an ascertainment
change. Uganda's 90% interval for cases still runs down to **0.640** because the case series itself is
unobserved for 28 days, but the interval narrows slightly versus last week because one channel of the machinery
is now demonstrably alive.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.870 = **~23.0** (90%: 20/0.965 = **20.7** to 20/0.640 = **31.3**)
- Deaths: 2 / 0.920 = **~2.17** (90%: 2/0.982 = **2.04** to 2/0.735 = **2.72**)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC far worse than Uganda on both metrics.** DRC: 30.72% of confirmed cases with no recorded outcome, a
   sweep clock reading **29 days** (or 11) against an ~18-day cadence, the suspected-death indicator dark
   **40 days**, alert-inflow and queue channels dark **16 days**, four of seven daily sitrep extractions
   dropping the deaths column, one day with no case value at all, and isolation capacity of only **1.14** beds
   per weekly confirmed case even after a 27% recovery. Uganda: **176.25** persons tested per confirmed case,
   98.797% contact follow-up completion, 0 active contacts, 100% outcome resolution, 37 case-free days, and
   1043 consecutive negative tests.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors who generate no
   alert; missing deaths generate a body and often a post-mortem swab. In-repo proof: the 07-22 sweep was
   **1.66x** deeper in deaths than in cases proportionally (18.97% vs 11.40% of pre-event totals) and had an
   internal CFR of 0.678 vs the running 0.4945 — the system retrospectively recovers missed deaths, not missed
   mild cases. The companion backfill run's permanent residues point the same way (deaths 0.058 vs cases 0.033,
   a 1.76x ratio).
3. **The metric gap is stable in DRC** (r_d − r_c = 0.215, was 0.210), because the apparent confirmed-case CFR
   plateaued rather than continuing to climb: six de-lagged cohorts in a 0.526–0.532 band and a crude-CFR climb
   at half last week's rate. Uganda's gap stays narrow (0.050) because its mild stratum sits largely inside
   traced chains with 176 tests per case.
4. **Both countries moved up ~0.01–0.015 this week**, for unrelated reasons — DRC on isolation-capacity recovery
   and cohort maturation, Uganda on testing throughput and reduced upstream pressure. The moves happen to
   coincide; they are not a common adjustment.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured), not backfill. The 08-18 companion backfill run's
  `still_unreported_fraction` at +4 weeks — DRC cases **0.033**, deaths **0.058**; Uganda cases **0.026**,
  deaths **0.033** — is the only bridge between the two, and even it is an upper-bounded bridge.
- Signal B measures the **total current** gap (~20.7% of cases and ~34.4% of deaths on the 29-day clock, or
  ~7.8% / ~13.0% on the 11-day clock), most of which is recoverable. It therefore acts as a **floor** on the
  permanent undercount, never as the estimate.
- Nothing here is a forecast of counts, of the epidemic regime (the −18.7% deceleration in §3.1 is discussed
  only as evidence about *ascertainment*, not as a turning-point or trajectory claim), or of cross-border
  spillover.

---

## 7. What changed versus the 2026-08-18 prior, and why

| quantity | prior (anchor 08-15 / 07-28) | this run (anchor 08-20 / 07-28) | dominant reason |
|---|---|---|---|
| DRC anchor | 08-15, single sitrep grid read, 4945 / 2325, isolation 9 d stale | **08-20, per-indicator mirror, 5375 / 2557 / 1167 / 737 — all four core indicators on one date, no reconstruction needed** | Cleanest anchor of any run. 08-21 rejected (both values need a swap), 08-22 rejected (no case count exists) |
| DRC `CFR_obs` | 0.550 | **0.540** | The de-lagged cohort series **stopped rising**: six consecutive readings 08-11…08-16 average **0.5290** in a 0.526–0.532 band, three of them straight from the mirror. Crude-CFR climb **halved** (0.00214 -> 0.00110/day). Incremental ratio eased 0.5557 -> 0.5478 and, under *deceleration*, is now biased **up** (lag-corrected: 0.4982). Post-dump resolved-outcome reading fell 0.594 -> 0.559 as recoveries matured |
| DRC deaths r_d | 0.765 (1.31) | **0.780 (1.28)** | **Isolation beds per weekly case recovered 0.961 -> 1.137 (recent mean 1.223, +27.2%)**, stock +29.3% against incidence +9.3%, and now measured *on* the anchor date — a direct reversal of last week's decisive negative. Plus within-register recording 0.93 -> 0.94 (07-22 cohort's unaccounted share 11.87% -> ~9.5% at 31 d maturity), no-outcome share 31.95% -> 30.72%, and the companion's permanent death residue 0.072 -> 0.058. Held back by the 40-day-dark suspected-death channel, the 29-day sweep clock and the deaths-column extraction defect |
| DRC cases r_c | 0.555 (1.80) | **0.565 (1.77)** | Identity r_c = r_d·p_true/CFR_obs. CFR_obs −1.8% and p_true −2.0% (0.399 -> 0.391, lowered because the isolation recovery means more true infections are treated) nearly cancel, so r_c moves essentially with r_d. Small move because the check that would settle the deceleration's meaning — alert inflow — is still dark |
| DRC intervals | cases 90% [0.340, 0.760]; deaths [0.580, 0.905] | **cases [0.355, 0.770]; deaths [0.600, 0.915]** | Shifted up with the medians; widths trimmed marginally (cases 0.420 -> 0.415, deaths 0.325 -> 0.315) because the anchor needs no reconstruction and the isolation channel is current. Low tail for cases held at 0.355 by the queue-feasibility check in §3.8 |
| Uganda cases r_c | 0.860 (1.16) | **0.870 (1.15)** | First new Uganda datum in four weeks: `total_persons_tested` **2482 -> 3525** (+1043) with **no** new cases or deaths -> **176.25 tests per case** (+42.0%), and a 95% negative-test bound of ≤3.0 missed cases in the tested pool. Plus the reversal of last week's driver: upstream DRC incidence pressure fell from **+34.3%** to **+9.2%** above the last-verified baseline |
| Uganda deaths r_d | 0.910 (1.10) | **0.920 (1.09)** | Same; "one missed death" weight 27% -> 24% |

Method discipline: the method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check + queue
feasibility) is **unchanged** from the last three runs, so the four runs are directly comparable. Every move this
week is a **data** move. The one methodological refinement is the symmetric application of the growth-direction
argument from §3.1: last week deceleration was absent and the incremental ratio was treated as a floor; this week
the series is decelerating and the same mechanic makes it a ceiling. Applying the rule in both directions is what
keeps the two runs consistent rather than merely reactive.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty.** It is not measurable in-repo; it is interpolated
   between two in-repo anchors (Uganda 0.100 [0.018, 0.285] and DRC's own confirmed-case CFR 0.540).
   Everything in the DRC case row scales with it: p_true = 0.30 -> factor 2.31; p_true = 0.50 -> factor 1.38.
   The implied 90% band on p_true from my paired tails is 0.540 x (0.355/0.600) = **0.320** to
   0.540 x (0.770/0.915) = **0.454**; its lower edge sits above the Uganda benchmark's upper CI bound (0.285),
   so the two in-repo anchors are contiguous but not overlapping — the same mild tension flagged in prior runs.
2. **Is the deceleration transmission slowing or case-finding slowing?** They have opposite implications for
   r_c and the repo cannot separate them: the suspected-case / alert channel is dark since 08-04 (16 days).
   Last measured alert inflow was 268.25/day. If case-finding slowed, r_c is nearer 0.48; if transmission
   slowed, nearer 0.65. This is the single widest driver of the DRC case interval.
3. **Two of seven daily rows require a column reconstruction, and 08-22 has no case value.** The
   reconstructions (08-18 deaths = 2476; 08-21 cases = 5458, deaths = 2606; 08-22 deaths = 2642) are
   corroborated by monotonicity and by increment ratios on the running CFR, and the **anchor does not depend on
   any of them** — but the de-lagged cohorts at T = 08-12, 08-15 and 08-16 do.
4. **`CFR_obs` carries roughly ±8%** (0.505 / 0.540 / 0.585). Sensitivity, holding r_d = 0.780 and
   p_true = 0.391: CFR_obs = 0.505 -> r_c = 0.780 x 0.391/0.505 = 0.30498/0.505 = **0.604** (factor 1.66);
   CFR_obs = 0.585 -> 0.30498/0.585 = **0.521** (factor 1.92).
5. **Two surveillance channels are dark and getting darker.** Alert inflow and the investigation queue stop at
   08-04 (**16** days, was 11); suspected deaths stop at 07-11 (**40** days, was 35). The queue figure used in
   the §3.8 feasibility check (17265) is an extrapolation at +242/day, not an observation.
6. **The isolation-capacity recovery is the load-bearing new fact and it is volatile.** The stock swung
   730 -> 782 -> 837 -> 737 within five days; the anchor value (737) is the lowest of the four. If the true
   level is nearer 737 than the 1.223 three-point mean, the r_d move should have been ~+0.008 rather than
   +0.015. Nothing in the repo distinguishes a genuine capacity expansion from a transient census effect.
7. **Cohort constructions remain approximations.** The 07-22 cohort's recoveries at 08-22 (1200) certainly
   include some post-07-22 confirmations, which is why the unaccounted share is given as a 6.4–12.6% bracket
   rather than the literal 6.36%. No line list, onset dates or discharge dates exist in this repo.
8. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r_d ≈ 0.94
   from that channel; flow reading -> 0.69–0.81. It is the widest single input to the deaths interval, it has
   not been published for 40 days, and the confirmed-death flow it was calibrated against (24.0/day in early
   July) is now 46.4/day (1.93x).
9. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, insecure/M23
   zone coverage, or lab turnaround.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by
   widening intervals, not by shifting medians. This remains the largest structural data gap for the deaths rows.
10. **The sweep clock is ambiguous (11 vs 29 days).** If the 08-09 event was a genuine shallow reconciliation,
    the held-but-unprinted stock is ~7.8% of cases / ~13.0% of deaths; if 07-22 was the last true sweep, it is
    ~20.7% / ~34.4%. That 2.6x spread is why Signal B is used only as a floor.
11. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths into
    the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.92.
12. **Uganda is coarse, partly stale and possibly moot.** n = 20 with 2 deaths makes the death row
    integer-grained; the as-of date has not advanced in 28 days and the case series has gained no rows in four
    weeks; and 37+ consecutive zero-case days with all contacts closed mean Uganda may already have met an
    end-of-outbreak criterion (2 x the in-repo 21-day follow-up period from 2026-06-21 lands on 2026-08-02), in
    which case the whole Uganda block is retrospective rather than wrong. Nothing in the repo confirms a
    declaration. Also, the +1043 tested is a *revision to the 07-28 row*, so its exact accrual period is
    unknown; I treat it as "since 07-21" (149/day) but it could span up to 08-25.
13. **Permanent vs recoverable split is not directly observable.** The 07-22 sweep proves material moves from
    "missing" to "reported"; the 08-18 companion backfill run puts the *permanent* residue of one week's cohort
    at 0.033 (DRC cases) / 0.058 (DRC deaths). My medians reflect only the never-captured residual, so they are
    bounded above by the total current gap, of which backfill is the other part.

---

## 9. Self-check performed

- Every row: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. **Pass**
  (min reporting_rate 0.355, max 0.982; min factor 1.02; max underreporting_rate 0.645).
- Coherence per (country, metric) at the median and all four bounds — `underreporting_rate = 1 −
  reporting_rate` exactly, and `underreporting_factor = 1/reporting_rate` to 2 dp, with tails inverted (the
  upper tail of `reporting_rate` is the lower tail of the other two):
  - DRC cases: 1/0.770 = 1.298701 -> **1.30**; 1/0.655 = 1.526718 -> **1.53**; 1/0.565 = 1.769912 -> **1.77**;
    1/0.475 = 2.105263 -> **2.11**; 1/0.355 = 2.816901 -> **2.82**. Rates: 1−0.770 = 0.230; 1−0.655 = 0.345;
    1−0.565 = 0.435; 1−0.475 = 0.525; 1−0.355 = 0.645 ✓
  - DRC deaths: 1/0.915 = 1.092896 -> **1.09**; 1/0.845 = 1.183432 -> **1.18**; 1/0.780 = 1.282051 -> **1.28**;
    1/0.705 = 1.418440 -> **1.42**; 1/0.600 = 1.666667 -> **1.67**. Rates: 0.085 / 0.155 / 0.220 / 0.295 / 0.400 ✓
  - Uganda cases: 1/0.965 = 1.036269 -> **1.04**; 1/0.920 = 1.086957 -> **1.09**; 1/0.870 = 1.149425 -> **1.15**;
    1/0.790 = 1.265823 -> **1.27**; 1/0.640 = 1.562500 -> **1.56**. Rates: 0.035 / 0.080 / 0.130 / 0.210 / 0.360 ✓
  - Uganda deaths: 1/0.982 = 1.018330 -> **1.02**; 1/0.960 = 1.041667 -> **1.04**; 1/0.920 = 1.086957 -> **1.09**;
    1/0.855 = 1.169591 -> **1.17**; 1/0.735 = 1.360544 -> **1.36**. Rates: 0.018 / 0.040 / 0.080 / 0.145 / 0.265 ✓
  **Pass.**
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 12 rows. **Pass.**
- 6 rows per country (3 quantities x 2 metrics), 12 data rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; **no** `horizon` or
  `days_from_anchor` column; rates to 3 dp, factors to 2 dp. **Pass.**
- No `reporting_rate` = 1.000 anywhere; per-country and per-metric differences justified in §5. **Pass.**
- Country-specific anchors carried per row (DRC 2026-08-20, Uganda 2026-07-28); countries and metrics never
  merged. **Pass.**
- No existing `forecasts/underreporting/2026-08-25.csv` was overwritten (the directory previously held
  2026-07-28, 2026-08-04, 2026-08-11, 2026-08-18 only), so no `_v2` suffix was required. **Pass.**
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, or the two in-repo reasoning files. No external or remembered
  number is used; the only benchmark applied is derived in-repo and labelled in §4.1. **Pass.**
