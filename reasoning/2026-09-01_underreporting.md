# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-09-01 (Tuesday; from run context — no clock available)
**Type:** present-state nowcast of the **permanent** undercount — confirmed cases and confirmed deaths that are
never captured in the reported series. Keyed to `anchor_date`. Explicitly **not** a +1..+4-week forecast of
counts, regime or spillover, and **not** late-reporting backfill (material that will eventually appear).
Where a signal mixes the two, I say so and carry only the never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-09-01.csv` (12 data rows = 2 countries x 2 metrics x 3 quantities)
**Prior companion:** `reasoning/2026-08-25_underreporting.md` — used as a **prior, not copied**; every number
below is re-derived from the data files. §7 states what moved and why.

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected in isolation, suspected under investigation; 2026-05-14 -> **2026-08-30** (100 dated rows; **8 new rows** this week, 08-23…08-30, plus a **repair of the 08-22 row**) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date` **2026-08-28** for **all four** core indicators: cases **5945**, deaths **2862**, recovered **1327**, isolation **896**. Suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `insp_fallback` = sitrep **N°108 of 30-08-2026** with only **two of seven** indicators extracted and **both values uninterpretable as printed** (see §1.1.2). `insp_gap_fallbacks` add N°101 (08-23), N°105 (08-27), N°107 (08-29), N°108 (08-30), each with only two indicators found |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28** only (still no third row). **All 16 fields on the 07-28 row are byte-identical to last week**, including `total_persons_tested` = 3525 — last week's +1043 move did **not** repeat. Both rows: 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows, unchanged for a **fifth** week); last new case 2026-06-21; every row 06-22…07-28 reads `0,20` |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "**Updated 35 days ago**" (was 28), `case_series_end` 2026-07-28, `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` 20, `latest_total_persons_tested` **3525** (unchanged) |
| `data/processed/outdated_INSP_reports.csv` | Still exactly **3** superseded sitrep PDFs, newest `moved_at` 2026-07-28 -> **no republication event in 35 days**; used qualitatively only |
| `reasoning/2026-08-25_underreporting.md` | Prior (DRC r_c 0.565 / r_d 0.780; Uganda 0.870 / 0.920), its `CFR_obs` = 0.540, its 07-22 dump sizing (289 cases / 196 deaths), its Uganda binomial benchmark, and — critically — its **reconstruction of the 08-22 row** (deaths 2642, recovered 1200), which the mirror has now published in full and which was **exactly right** (§1.1.1) |
| `reasoning/2026-08-25_future-underreporting.md` | Companion **backfill** run; read only to keep the permanent/recoverable split explicit (its `still_unreported_fraction` at +4 weeks = DRC cases **0.035**, deaths **0.060**; Uganda cases **0.028**, deaths **0.036** — a *bridge*, not an ascertainment estimate) |

### 1.1 Data-quality events this week

1. **A reconstruction from last week was validated by publication.** Last week the 08-22 row read `2642,,1200`
   (cases-column 2642, deaths blank, recovered-column 1200) and the prior run reconstructed it as
   **deaths 2642, recovered 1200, no case value**. This week the row reads `5514,2642,1200,,,808,` — i.e. INSP
   published **cases 5514, deaths 2642, recovered 1200, isolation 808**. The reconstructed deaths and recovered
   are confirmed to the unit. This is direct in-repo evidence that (a) the column-swap defect is a **scraper**
   problem and not a data problem, (b) the monotonicity-forced reconstruction rule is reliable, and (c) the
   pipeline self-heals. It is the strongest methodological result of this run and it licenses the three
   reconstructions below.
2. **The final row (2026-08-30) is a parsing artefact and is EXCLUDED — stated explicitly, as instructed.**
   The row reads `DRC,2026-08-30,39,,6100,,,,`. The metadata `insp_fallback` for sitrep N°108 (30-08-2026)
   carries exactly two extracted values: `national_cumulative_confirmed_cases: "39"` and
   `national_cumulative_recovered_cases: "6100"`, with deaths, suspected cases, suspected deaths, isolation and
   under-investigation all in `missing_columns`.
   - **"39" cannot be any cumulative indicator.** Confirmed cases stood at 5945 (08-28), confirmed deaths at
     2911 (08-29), recovered at 1366 (08-29), isolation at 896 (08-28). No cumulative series can fall to 39. It
     is plausibly a daily-increment or a non-national field (e.g. a health-zone or new-death count), but the
     repo contains nothing that lets me identify it, so I **discard it entirely**.
   - **"6100" is most plausibly cumulative confirmed cases** — 5945 (08-28) -> 6100 (08-30) is +155 over 2 days
     = **77.5/day**, squarely inside the current 56–81/day band — but it is *not* labelled as such, its
     placement in the recovered column is wrong under every reading, and it cannot be cross-checked against a
     deaths value on the same date. I therefore **do not use 08-30 for any quantity**, and mention 6100 only as
     a soft, non-load-bearing corroboration that case growth continued at ~75/day past the anchor.
   - **Handling rule adopted:** the 08-30 row is dropped from every cumulative computation, every increment,
     every window and every cohort in this file. **Nothing in the headline arithmetic touches it.** The anchor
     (08-28) is two days earlier and comes from the per-indicator mirror.
3. **Three other new rows carry only two of seven indicators and need the documented column reconstruction.**
   All three are the same defect class as the now-validated 08-22 case, and all three are monotonicity-forced:
   - `08-23` = `2680,,1215`; N°101 gives `cases: "2680", recovered: "1215"`. 2680 cannot be cases (5514 the day
     before) but fits deaths exactly (2642 -> **2680**, +38); 1215 fits recovered (1200 -> **1215**, +15).
     **Read as deaths 2680, recovered 1215, no case value.**
   - `08-27` = `2824,,1318`; N°105 gives `cases: "2824", recovered: "1318"`. Deaths 2786 (08-26) -> **2824**
     (+38); recovered 1293 -> **1318** (+25). **Read as deaths 2824, recovered 1318, no case value.**
   - `08-29` = `2911,,1366`; N°107 gives `cases: "2911", recovered: "1366"`. Deaths 2862 (08-28) -> **2911**
     (+49); recovered 1327 -> **1366** (+39). **Read as deaths 2911, recovered 1366, no case value.**
   I also re-adopt the prior run's earlier reconstructions, all still needed: 08-12/13/14 deaths = 2184 / 2214 /
   2272; 08-18 deaths = 2476; 08-21 cases = 5458 and deaths = 2606. The 08-21 reconstruction is now **bracketed
   on both sides by published values** (cases 5375 at 08-20 and 5514 at 08-22; deaths 2557 and 2642), which it
   satisfies.
   - **Load-bearing check:** the anchor (08-28) and every 7-day window ending on it come from the mirror with
     no reconstruction. The reconstructions enter only the de-lagged cohort table (§3.4) and the daily-increment
     table (§3.0).
   - **The deaths column remains the one the scraper drops** (3 of the 7 days 08-22…08-28, and 08-29 and 08-30
     as well) — a deaths-specific pipeline weakness, carried as interval width. It is nonetheless **milder than
     last week** (3 of 7 rather than 4 of 7, and the 08-22 hole was filled).
4. **The suspected-case and under-investigation channels are dark for 24 days** (`latest_date` 2026-08-04,
   values 270 and 13393; 08-04 -> 08-28). Alert inflow and queue depth carry **no new information** for a
   fourth consecutive week, and the gap has widened 16 -> 24 days. Handled in §3.5.
5. **`national_cumulative_suspected_deaths` has now been unpublished for 48 days** (last value 91 on 07-11;
   07-11 -> 07-31 = 20 d, + 28 = **48 d**) and is in `missing_columns` for every fallback since.
6. **Isolation capacity is being published regularly and is rising fast.** New values: 08-22 **808**, 08-24
   **792**, 08-25 **770**, 08-26 **843**, 08-28 **896** (mirror `latest_value`). This is the substantive signal
   of the week (§3.5).
7. The corrupt **08-06** row (`5,53,3,4,,2,`) and the cumulative-free **08-05** row (investigation stock 14673
   only) are unchanged and remain excluded.
8. **Uganda produced no new information at all.** Every field of the 07-28 snapshot is unchanged, the case
   series gained no rows for a fifth week, and `dashboard_updated_relative` advanced 28 -> **35 days**
   (07-28 + 35 = 2026-09-01 = `forecast_date`, so the scrape ran today and found the as-of date still 07-28).
   Last week's `total_persons_tested` jump (2482 -> 3525) did **not** repeat.

**Source-agreement / authority check.** DRC has one authoritative provenance chain (INSP, the national MoH
institute) reaching the repo two ways: the per-indicator mirror CSVs (through 08-28) and direct sitrep grid
scrapes into the metadata (08-29, 08-30). They do not overlap on any date, so there is no mirror-vs-sitrep
conflict to reconcile. Where the two *would* disagree, the direct national sitrep read is preferred per the
authority rule; but the mirror is itself an INSP product and is the only source carrying all four core
indicators on a single date, so no authority question arises at the anchor. Uganda has a single national-MoH
dashboard source; its snapshot CSV, case series and metadata agree exactly (20 cases, 2 deaths, 3525 tested,
as-of 2026-07-28). **No aggregator-vs-MoH conflict exists anywhere in the repo.**

**Benchmark availability — stated plainly.** There is **no external expected-BDBV-CFR band anywhere in this
repository.** `Grep` over `data/` for `burial|community[_ ]death|abscond|M23|refus|turnaround|distrust|vaccin|insecur`
(case-insensitive) returns **0 matches across 0 files** — re-run this week, same result. The only CFR benchmark
applied below is derived **inside the repo** — Uganda's fully-resolved cohort CFR of 2/20 (§4.1) — and it is
labelled and treated as highly uncertain (n = 20). No remembered or outside number is used anywhere in this file.

---

## 2. Frame

### 2.1 Countries in / out

**Included — DRC.** Large and active transmission: 8 confirmed cases on 2026-05-14 -> **5945** on 2026-08-28;
+570 confirmed cases and +305 confirmed deaths in the 8 days since the prior anchor (08-20).

**Included — Uganda, with the same standing caveat.** `local_cases` = 5 alongside `imported_cases` = 15, i.e.
documented in-country onward transmission, so this is **not** a single-imported / recovered / medevac-only
situation and is not excludable on that ground. But Uganda's own transmission is, on the data, **over or
dormant**: `new_confirmed_cases` = 0 on every one of the **37** consecutive observed days 2026-06-22 ->
2026-07-28, `active_contacts_under_follow_up` = 0, `current_admissions` = 0, all outcomes resolved (18 + 2 = 20).
For a **fifth** consecutive week the case series received no new days (`case_series_rows` still 66,
`case_series_end` still 07-28). The Uganda rows are therefore a **retrospective ascertainment statement about the
cumulative 20 cases / 2 deaths as of 2026-07-28**, not a statement about an ongoing epidemic.

**Excluded.** None on the medevac/imported rule: no third country appears anywhere in `data/processed/`, so there
is no imported-only or medevac-only jurisdiction in the repo to drop. (Uganda's 15 imported cases sit *inside* an
included country alongside 5 locally acquired ones; they are not a separate excludable jurisdiction.)

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-08-28** — newest reliable counts in the repo: **5945 confirmed cases, 2862
  confirmed deaths**, 1327 recovered, 896 in isolation, all four from the per-indicator INSP mirror with
  `latest_date` = 2026-08-28. **Four** days before `forecast_date`, and the second consecutive run with a
  fully clean, reconstruction-free anchor. Monotone from 08-26 (5794 / 2786 / 1293): +151 cases, +76 deaths,
  +34 recovered over two days.
  I do **not** anchor at 08-29 (deaths 2911 and recovered 1366 only, both reconstructed; no case value) and I
  emphatically do **not** anchor at 08-30 (§1.1.2, uninterpretable).
  Calendar check: 2026-01-01 is a Thursday. 08-28 = day-of-year 31+28+31+30+31+30+31+28 = **240**;
  (240−1) mod 7 = 239 − 238 = 1 -> **Friday**. Cross-check 2026-09-01 = day 244; (244−1) mod 7 = 243 − 238 = 5
  -> **Tuesday** ✓ (consistent with the Tuesday cadence of all six runs: 07-28, 08-04, 08-11, 08-18, 08-25,
  09-01). And 2026-07-28 = day 209; (209−1) mod 7 = 208 − 203 = 5 -> **Tuesday**, matching
  `dashboard_as_of_text` "Tuesday, 28 July 2026" ✓.
  Suspected cases / under-investigation are current only to **08-04** and suspected deaths to **07-11**; each
  staleness gap is handled where that indicator is used.
- **Uganda: `anchor_date` = 2026-07-28** — `dashboard_as_of_date` and `case_series_end`: **20 confirmed cases,
  2 deaths**, 18 recoveries, 3525 persons tested. **Thirty-five** days before `forecast_date`, confirmed by
  `dashboard_updated_relative` = "Updated 35 days ago" (07-28 + 35 = 09-01 exactly).

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities at the anchor (2026-08-28)

- Confirmed cases C = **5945**; confirmed deaths D = **2862**; recovered R = **1327**; in isolation **896**.
- Crude cumulative CFR = 2862 / 5945 = **0.4814**.
  [check: 5945 x 0.48 = 2853.6; 2862 − 2853.6 = 8.4; 8.4/5945 = 0.001413 -> **0.481413** ✓]
- Resolved outcomes = 2862 + 1327 = **4189**; confirmed cases with no recorded outcome = 5945 − 4189 =
  **1756** = 1756/5945 = **29.54%** [5945 x 0.295 = 1753.775; 2.225/5945 = 0.000374 -> 0.295374 ✓].
- No-outcome share over time: 38.25% (07-25) -> 35.98% (08-02) -> 34.81% (08-08) -> 33.29% (08-11) ->
  31.95% (08-15) -> 30.72% (08-20) -> **29.54%** (08-28). Falling monotonically for eight weeks = outcome
  recording is genuinely and steadily improving.

**Increments since the prior anchor (08-20 -> 08-28, 8 days):** cases **+570** (71.25/day), deaths **+305**
(38.125/day), recovered **+160** (20.00/day). [570/8 = 71.25 ✓; 305/8 = 38.125 ✓; 160/8 = 20.0 ✓]
Incremental CFR over that span = 305/570 = **0.5351** [570 x 0.535 = 304.95 ✓].

**Daily increments in the new window** (reconstructions per §1.1.3 marked *):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ recovered | isolation |
|---|---|---|---|---|---|---|---|
| 08-21* | 5458 | +83 | 2606 | +49 | — | — | — |
| 08-22 | 5514 | +56 | 2642 | +36 | 1200 | +33 (2 d) | 808 |
| 08-23* | — | — | 2680 | +38 | 1215 | +15 | — |
| 08-24 | 5656 | +142 (2 d) | 2715 | +35 | 1245 | +30 | 792 |
| 08-25 | 5713 | +57 | 2755 | +40 | 1269 | +24 | 770 |
| 08-26 | 5794 | +81 | 2786 | +31 | 1293 | +24 | 843 |
| 08-27* | — | — | 2824 | +38 | 1318 | +25 | — |
| **08-28 (anchor)** | **5945** | **+151 (2 d)** | **2862** | **+38** | **1327** | **+9** | **896** |
| 08-29* | — | — | 2911 | +49 | 1366 | +39 | — |
| 08-30 | **EXCLUDED — parsing artefact (§1.1.2)** | | | | | | |

[Case increments from 5458: 56 + 142 + 57 + 81 + 151 = **487** = 5945 − 5458 ✓.
Death increments from 2606: 36 + 38 + 35 + 40 + 31 + 38 + 38 = **256** = 2862 − 2606 ✓.
Per-day case rate 56, 71, 71, 57, 81, 75.5, 75.5 — range 56–81, largest single day 81 against a window mean of
487/7 = 69.6, i.e. a **1.16x** day. **No reconciliation dump in this window** (§3.2).]

### 3.1 Signal A — a second consecutive week of deceleration, and the apparent CFR is now falling (direction: reported < true for cases, but the driver is weakening)

Clean 7-day increments (windows start on/after 07-25 so the 07-22 dump is excluded):

| window | new confirmed cases | /day | new confirmed deaths | /day | incremental CFR |
|---|---|---|---|---|---|
| 07-25 -> 08-01 | 3748 − 3200 = **548** | 78.29 | 1657 − 1405 = **252** | 36.00 | 252/548 = **0.4599** |
| 08-01 -> 08-08 | 4209 − 3748 = **461** | 65.86 | 1916 − 1657 = **259** | 37.00 | 259/461 = **0.5618** |
| 08-08 -> 08-15 | 4945 − 4209 = **736** | 105.14 | 2325 − 1916 = **409** | 58.43 | 409/736 = **0.5557** |
| 08-15 -> 08-22 | 5514 − 4945 = **569** | 81.29 | 2642 − 2325 = **317** | 45.29 | 317/569 = **0.5571** |
| **08-21 -> 08-28** | 5945 − 5458 = **487** | **69.57** | 2862 − 2606 = **256** | **36.57** | 256/487 = **0.5257** |
| 08-22 -> 08-28 (6 d) | 5945 − 5514 = **431** | 71.83 | 2862 − 2642 = **220** | 36.67 | 220/431 = **0.5104** |

[569 x 0.5571 = 316.99 ✓; 487 x 0.5257 = 256.02 ✓; 431 x 0.51 = 219.8 ✓.]

Smoothed 13 days 08-15 -> 08-28: cases 5945 − 4945 = **1000** (76.92/day), deaths 2862 − 2325 = **537**
(41.31/day), ratio 537/1000 = **0.5370**.

**Deceleration is now sustained, not a one-week wobble.** Case bookings: 105.14 -> 81.29 -> **69.57**/day
(69.57/81.29 = 0.8558, **−14.4%** week-on-week; 69.57/105.14 = 0.6617, **−33.8%** over two weeks). Death
bookings: 58.43 -> 45.29 -> **36.57**/day (36.57/45.29 = 0.8074, **−19.3%**; 36.57/58.43 = 0.6259, **−37.4%**).
Deaths are decelerating slightly faster than cases, which is why the incremental ratio finally moved down
(0.5571 -> 0.5257, **−5.6%**).

**Direction-of-bias argument, applied consistently.** Under *deceleration* an incremental death:case ratio is
biased **up** (the death numerator belongs to a *larger*, earlier case cohort). Removing the lag explicitly:
deaths accrued 08-21…08-28 (**256**) against cases accrued in the same-length window shifted back 6 days,
08-15…08-22 (5514 − 4945 = **569**) gives 256/569 = **0.4499** [569 x 0.45 = 256.05 ✓]. That is far *below*
the contemporaneous 0.5257, confirming the direction. It is itself a lower bound (part of that cohort dies
after 08-28). So the apparent confirmed-case CFR is bracketed **[0.450, 0.526]** by these two estimators, both
of which moved down from last week's [0.498, 0.548].

Two checks before I lean on it:
1. **Is the deceleration real or a publication artefact?** Real, as far as the repo can say. Every day
   08-22…08-30 produced a sitrep row, and the per-day case rates (56, 71, 71, 57, 81, 75.5, 75.5) are tight
   with no missing days to absorb and no dump. There is no publication hole comparable to 08-05…08-07.
2. **Is it transmission slowing or case-finding slowing?** The alert channel is still dark (§1.1.4, 24 days),
   so it cannot answer directly. **But the isolation series now provides a partial answer that was unavailable
   in previous runs:** suspected cases in isolation rose to an **all-time high of 896** (08-28) while weekly
   confirmed incidence *fell* 24.8% (§3.5). If case-finding had collapsed, the suspect stock in isolation would
   fall too; it did the opposite. That is genuine, if indirect, evidence that the deceleration is at least
   partly real transmission decline rather than a detection collapse. (The competing reading — suspects piling
   up because *laboratory confirmation* is slow — is a **backfill** mechanism, not a permanent loss, and
   belongs to the companion backfill run.)

Net: the case row's original dominant driver (an elevated and *rising* apparent CFR) has now not merely stopped
strengthening but is **reversing**. Direction is still firmly reported < true, but the magnitude eases again.

### 3.2 Signal B — count-harmonisation sweeps: the model is now explicitly demoted (direction: reported < true; weak floor, death-weighted)

The 2026-07-22 event, re-checked from the CSV: baseline from the nine non-dump flanking days 07-18…07-21 and
07-23…07-27 = cases (77+79+50+63+68+102+125+62+98)/9 = 724/9 = **80.44/day**; deaths
(37+37+32+34+40+45+51+32+50)/9 = 358/9 = **39.78/day**. Excess booked on 07-22 = 369 − 80 = **289 cases** and
236 − 40 = **196 deaths**.

Two readings of its depth, both showing deaths deeper than cases (**this is the durable content of Signal B**):
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths ->
  deaths **18.97/11.40 = 1.66x** as deep proportionally.
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR 358/724 =
  **0.4945** -> the sweep was **1.37x** more death-heavy than the running series, and recovered rose only +13
  that day: a retrospective sweep of fatal/community material, not a general data migration.

**This week contains no sweep either** — largest day 1.16x the window mean, versus 07-22's 369/80.4 = **4.59x**.

**Sweep-clock reading, and why I now demote it.** 07-22 -> 08-28 = **37 days** against the visible inter-sweep
cadence (05-28/29, 06-29/30, 07-06, 07-22 -> gaps 32, 7, 16 days, mean ≈ 18). Pro-rating the last full
inter-sweep interval (16 days, which released 11.40% of cases and 18.97% of deaths):

| clock | held-but-unprinted cases | held-but-unprinted deaths |
|---|---|---|
| 37 d (since 07-22) | 37/16 x 11.40% = **26.4%** | 37/16 x 18.97% = **43.9%** |
| 19 d (since the shallow 08-09 event) | 19/16 x 11.40% = **13.5%** | 19/16 x 18.97% = **22.5%** |

[2.3125 x 11.40 = 26.36; 2.3125 x 18.97 = 43.87; 1.1875 x 11.40 = 13.54; 1.1875 x 18.97 = 22.53 ✓]

**A 43.9% held death stock is not credible**, and saying so is the honest reading of the data rather than a
convenient one. Reasons, all in-repo: (i) the daily series has been smooth and monotone for 37 days with no
event above 1.20x the local mean; (ii) the 08-22 hole was filled by *ordinary publication*, not by a sweep
(§1.1.1) — i.e. the system now reconciles continuously; (iii) the companion backfill run
(`reasoning/2026-08-25_future-underreporting.md`) puts the *permanent* residue at 0.035 (cases) / 0.060
(deaths). Five-plus weeks without a 07-22-scale event is itself evidence that INSP changed practice after
07-22 and that the linear pro-rating model has expired. **I therefore use Signal B this week only for its
direction and its metric ordering (deaths more under-ascertained than cases, by roughly 1.66x in depth), and
not for any magnitude.** This is a genuine downgrade relative to prior runs, where it acted as a numeric floor.

### 3.3 Signal C — the suspected-death channel, now dark for 48 days (direction: reported < true; deaths only; ambiguous magnitude, un-narrowable)

`national_cumulative_suspected_deaths` still stops at **2026-07-11, value 91** — **48 days stale** at the anchor
(was 40) — and it is in `missing_columns` for every fallback since. Because the reported metric is **confirmed**
deaths only, probable Ebola deaths are structurally excluded from the numerator forever unless a swab is
obtained.

The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then 64, 49, 54, 35, …), so
despite its name it is a periodic count and admits two readings. Both re-computed from the CSV:

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths. As a share of same-day confirmed
deaths, all 11 July dates available: 41/452, 63/473, 67/492, 110/506, 23/521, 70/580, 92/600, 60/625, 81/648,
91/672, 91/702 = 0.0907, 0.1332, 0.1362, 0.2174, 0.0441, 0.1207, 0.1533, 0.0960, 0.1250, 0.1354, 0.1296.
Sum = **1.3816**; mean = 1.3816/11 = **0.1256**. If roughly half that pool is truly Ebola and never confirmed,
missed deaths ≈ 6.28% of confirmed -> r_d from this channel ≈ 1/1.0628 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum = 41+63+67+110+23+70+92+60+81+91+91
= **789**, mean **71.7 per report**, against new confirmed deaths 07-01…07-11 of (702 − 438)/11 = **24.0/day**,
i.e. a flagged-death flow ~**2.99x** the confirmed-death flow. If only 8–15% of that flow is true Ebola never
confirmed: 5.7–10.8 missed/day against 24 confirmed/day -> r_d ≈ 24/29.7 = **0.808** down to 24/34.8 = **0.690**.

The two readings straddle **0.69–0.94**; midpoint ~**0.80**, where I centre this channel (unchanged in value for
a third run). Two offsetting changes this week: (i) the confirmed-death flow it is extrapolated to has fallen
again, 46.4/day -> **38.1/day**, so the extrapolation stretch from the July calibration is now
38.1/24.0 = **1.59x** (was 1.93x, then 2.4x) — the current regime is closer to the calibration period, which is
mildly reassuring; against which (ii) the channel is 8 days darker. **Net: unchanged centre 0.80, still the
widest single input to the deaths interval.**

### 3.4 Signal D — the observed confirmed-case CFR, de-lagged and re-derived

**De-lagged cohort CFRs** (cumulative cases reported by T vs cumulative deaths reported by T+6):

| cohort T | cases by T | deaths by T+6 | CFR | arithmetic check |
|---|---|---|---|---|
| 08-17 | 5105 | 2680 (08-23*) | **0.5250** | 5105 x 0.525 = 2680.1 ✓ |
| 08-18 | 5208 | 2715 (08-24, mirror) | **0.5213** | 5208 x 0.521 = 2713.4; 1.6/5208 = 0.00031 ✓ |
| 08-19 | 5290 | 2755 (08-25, mirror) | **0.5208** | 5290 x 0.52 = 2750.8; 4.2/5290 = 0.00079 ✓ |
| 08-20 | 5375 | 2786 (08-26, mirror) | **0.5183** | 5375 x 0.518 = 2784.25; 1.75/5375 = 0.00033 ✓ |
| 08-21 | 5458* | 2824 (08-27*) | **0.5174** | 5458 x 0.517 = 2821.8; 2.2/5458 = 0.00040 ✓ |
| 08-22 | 5514 | 2862 (08-28, mirror) | **0.5190** | 5514 x 0.519 = 2861.77; 0.23/5514 = 0.00004 ✓ |

Mean of the six = (0.5250 + 0.5213 + 0.5208 + 0.5183 + 0.5174 + 0.5190)/6 = **3.1218**/6 = **0.5203**.
Last week's six (08-11…08-16) averaged **0.5290**; the week before, the series was still climbing
(0.474 -> 0.519 -> 0.531). **The de-lagged cohort CFR has now turned down**: 0.5290 -> 0.5203, a −1.6% move,
with five of the six readings below every reading in last week's table. Four of the six deaths values come
straight from the mirror.

*Bias note, stated symmetrically.* Under strong growth this estimator is biased **down** (cases confirmed by T
who die after T+6 are missed from the numerator; the offsetting inflation from post-T confirmations is small).
As growth slows toward zero the two effects converge, so the estimator becomes **less** downward-biased and its
level should be taken more seriously. Weekly case ratio is now 487/615 = **0.792** (08-21…08-28 vs 08-14…08-21),
i.e. ~−21%/week, so the downward bias is now small. That is why I let the de-lagged reading carry more weight
this week than last.

**Outcome-resolution reading (post-dump 07-22 cohort), now at 37 days' maturity.** T = 07-22, cases **2905**.
Deaths by 07-28 interpolated between 07-27 (1487) and 07-30 (1587) = 1487 + 100/3 = **1520.3**.
Recoveries by 08-28 = **1327**. Literal resolved = 1520.3 + 1327 = **2847.3** = 98.01%; **literal unaccounted =
57.7 = 1.99%** [57.7/2905 = 0.01986 ✓]. Last week at 31 days: 6.36%; at 24 days: 11.87%. The residual has all
but closed — but at 37 days the **over-credit** problem now dominates, because recoveries at 08-28 certainly
include people confirmed after 07-22 (3040 further cases were confirmed 07-23…08-28).

Bracketing the over-credit explicitly:

| assumed post-cohort share of the 1327 recoveries | recoveries credited | resolved | unaccounted | % of 2905 |
|---|---|---|---|---|
| 5% | 1260.65 | 2780.95 | 124.05 | **4.27%** |
| 15% | 1127.95 | 2648.25 | 256.75 | **8.84%** |
| 25% | 995.25 | 2515.55 | 389.45 | **13.41%** |

Sanity check on the cohort's own capacity to supply recoveries: expected survivors of the 07-22 cohort ≈
2905 x (1 − 0.52) = **1394**, and 1520 deaths + 1394 survivors = 2914 ≈ 2905 ✓ — so the cohort *could* account
for all 1327 recoveries, but only if later cohorts contributed none, which is implausible.
**Adopted unaccounted range 4.3–13.4%, centre ~8.5%** (last week 9.5%).

(Pooled resolved-outcome CFR at the anchor, the known-biased-up estimator: 2862/4189 = **0.6832**
[4189 x 0.683 = 2861.1; 0.9/4189 = 0.00021 ✓], down from 0.6866 (08-20) and 0.6909 (08-15) — the bias continues
to shrink as recoveries mature.)

**Crude CFR climb has halved again.** 0.4552 (08-08) -> 0.4661 (08-11) -> 0.4702 (08-15) -> 0.4757 (08-20) ->
0.4791 (08-22) -> 0.4801 (08-24) -> 0.4822 (08-25) -> 0.4809 (08-26) -> **0.4814** (08-28).
08-20 -> 08-28: (0.481413 − 0.475721)/8 = 0.005692/8 = **0.000712/day**, against last week's **0.001110/day**
(ratio 0.641) and the week before's **0.00214/day**. Three successive halvings; the crude CFR is now
essentially flat at ~0.481, and it even ticked *down* on 08-26.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.528**, plausible range **[0.495, 0.575]**
> (six de-lagged cohorts averaging **0.5203**, now only mildly downward-biased; lag-corrected incremental
> **0.4499**, a firm lower bound; contemporaneous incremental **0.5257** and 13-day smoothed **0.5370**, both
> upper-biased under deceleration; post-dump resolved-outcome **0.5340** literal, 0.5467–0.5741 under the
> over-credit bracket; crude **0.4814** as a right-censored floor; pooled resolved-outcome **0.6832** as an
> extreme upper). Prior adopted 0.540 — a **−2.2%** move. **Every single estimator moved down this week**,
> which is why the move is larger than last week's −1.8%.

**Sub-signal for deaths, from the same arithmetic.** The unaccounted outcomes in the 07-22 cohort (centre 8.5%
of 2905 = **247**) are lost-to-follow-up / abscondment / unrecorded outcomes among people who *are* counted as
confirmed cases. Any who died is a **missed confirmed death** — the one channel of death loss the repo lets me
quantify directly:

| share of the ~247 unaccounted who died | missed deaths | implied r_d within the register |
|---|---|---|
| 20% | 49 | 1520/1569 = **0.969** [1569 x 0.9688 = 1520.0 ✓] |
| 33% | 82 | 1520/1602 = **0.949** [1602 x 0.949 = 1520.3 ✓] |
| 50% | 124 | 1520/1644 = **0.925** [1644 x 0.9246 = 1520.0 ✓] |

> **r_d given confirmation ("within-register death recording") ≈ 0.925–0.97, centre ~0.945** — up from last
> week's 0.94, on the same cohort observed 8 days more maturely. Corroborated by the no-outcome share at the
> anchor continuing to fall (31.95% -> 30.72% -> **29.54%**, §3.0) and by the pooled resolved-outcome bias
> shrinking again (0.6909 -> 0.6866 -> **0.6832**).

### 3.5 Signal E — capacity: isolation per case at an all-time high (direction: up; the week's decisive signal, with a stated caveat)

`national_suspected_cases_in_isolation`: 680 (07-06) -> 595 (08-08) -> 570 (08-11) -> 730 (08-15) -> 782 (08-17)
-> 837 (08-19) -> 737 (08-20) -> 808 (08-22) -> 792 (08-24) -> 770 (08-25) -> 843 (08-26) -> **896** (08-28,
= anchor date, from the mirror). The 896 is the **highest value in the entire series**.

Beds per weekly confirmed case (stock at date T ÷ cases booked in the 7 days ending T):

| date | isolation stock | cases in prior 7 d | beds per weekly case | check |
|---|---|---|---|---|
| 08-11 | 570 | 4566 − 3973 = 593 | **0.961** | 593 x 0.961 = 569.9 ✓ |
| 08-20 | 737 | 5375 − 4727 = 648 | **1.137** | 648 x 1.1373 = 736.97 ✓ |
| 08-22 | 808 | 5514 − 4843 = 671 | **1.204** | 671 x 1.204 = 807.9 ✓ |
| 08-24 | 792 | 5656 − 5105 = 551 | **1.437** | 551 x 1.437 = 791.8 ✓ |
| 08-25 | 770 | 5713 − 5208 = 505 | **1.525** | 505 x 1.525 = 770.1 ✓ |
| 08-26 | 843 | 5794 − 5290 = 504 | **1.673** | 504 x 1.673 = 843.2 ✓ |
| **08-28 (anchor)** | **896** | 5945 − 5458 = **487** | **1.840** | 487 x 1.84 = 896.1 ✓ |

Mean of the three most recent = (1.525 + 1.673 + 1.840)/3 = 5.038/3 = **1.679**, i.e. **+37.3%** on last week's
three-point mean of 1.223 (1.679/1.223 = 1.3728) and **+61.8%** on the 08-20 anchor value (1.840/1.137 = 1.618).
Stock alone rose **+21.6%** (737 -> 896) while weekly incidence *fell* **−24.8%** (648 -> 487).

**Mechanism:** more infections and deaths managed inside facilities -> higher probability of laboratory
confirmation of both, and a post-mortem swab is far likelier for an in-facility death. This is the single
largest positive of the week and it applies to both metrics, more strongly to deaths.

**Caveat, stated because it is two-sided.** The indicator counts *suspected cases in isolation*, not beds. A
rising stock could equally mean suspects accumulating because **laboratory confirmation is slow** (a testing
bottleneck), which would mean confirmed counts currently understate. But that is a **backfill** mechanism —
those suspects are inside the system and will be booked — so it belongs to the companion backfill run, not to
the permanent undercount estimated here. For the permanent undercount, a patient in isolation is a patient
whose outcome will be recorded, so the net sign is up. I discount the magnitude for this ambiguity: I take
about half the credit the raw +37.3% would suggest.

**The investigation queue channel is still dark** (13393 at 08-04, now **24** days stale). Its last
contemporaneous reading was 13393/3973 = **3.371** pending per confirmed case. Computing it against the anchor
gives 13393/5945 = 2.253, an **artefact** of a frozen numerator over a growing denominator, which I do not treat
as evidence. Last measured queue growth: 12010 (07-25) -> 14673 (08-05) = +2663/11 d = **+242.1/day**;
extrapolated 24 days to the anchor gives 13393 + 24 x 242 = **19201** (used only for the feasibility check in
§3.8, flagged as extrapolation).

### 3.6 Signal F — reporting-system state (direction: mixed; net positive this week)

Positives: nine consecutive sitrep rows 08-22…08-30; the mirror carries **all four** core indicators at 08-28;
the anchor needs **no** reconstruction for a second week; isolation is published on five of the last seven days;
and, decisively, **last week's reconstruction of 08-22 was confirmed exactly by subsequent publication**
(§1.1.1), which both validates the method and shows the pipeline self-heals. Negatives: the sitrep grid scraper
extracted only **2 of 7** indicators on 08-23, 08-27, 08-29 and 08-30, and the field it dropped every time was
**deaths**; the 08-30 extraction is outright corrupt; `outdated_INSP_reports.csv` shows no republication event in
**35** days. Extraction failure is a *pipeline* problem, not by itself an ascertainment loss, so this is carried
as interval width — but the width can be trimmed slightly versus last week because the defect eased from 4-of-7
to 3-of-7 days and because the reconstruction rule is now empirically validated.

### 3.7 Signal G — not measurable in this repository (widen only, never shift)

`Grep` across `data/` for community-death share, unsafe/secure burial counts, abscondment or refusal counts,
M23 / insecure-zone coverage, lab turnaround and vaccination returns **0 matches in 0 files** (re-run this week).
The task lists these as signals; the repo contains no measurement of any of them. They are handled by widening
intervals — they all point the same way (more loss), which is why both DRC distributions keep a long low tail
rather than a symmetric band.

### 3.8 Combining for DRC

**Deaths.** Channels and their directions:

| channel | in-repo basis | implied factor |
|---|---|---|
| A: deaths of confirmed cases never recorded | ~8.5% unaccounted outcomes in the post-dump 07-22 cohort at 37 d maturity (§3.4) | r_A ≈ 0.925–0.97, centre **0.945** |
| B: deaths of people never confirmed as cases | suspected-death pool, both readings (§3.3) | r_B ≈ 0.69–0.94, centre **0.80** |
| **isolation 1.137 -> 1.840 beds per weekly case (+61.8%; 3-pt mean 1.679, +37.3%), stock +21.6% vs incidence −24.8%, measured at the anchor (§3.5)** | falling community-death share; more in-facility deaths get swabbed | **pushes up (decisive), credited at ~half strength for the lab-backlog ambiguity** |
| no-outcome share 30.72% -> **29.54%**; pooled resolved-outcome bias 0.6866 -> 0.6832; the 07-22 cohort's literal unaccounted share fell 6.36% -> 1.99% (§3.0, §3.4) | outcome recording improving | pushes up |
| 08-22 reconstruction confirmed exactly by publication; hole filled by ordinary reporting (§1.1.1) | pipeline self-heals | pushes up |
| harmonisation sweeps: 37 d since 07-22, and the linear model is demoted (§3.2) | direction and metric-ordering only, no magnitude | small down / widen |
| suspected-death indicator dark **48 days** (§3.3) | weaker death channel, un-narrowable | pushes down / widen |
| deaths is still the column the grid scraper drops (3 of 7 days, was 4 of 7) (§3.6) | deaths-specific pipeline weakness | widen / refuse to raise further |
| community-death share, unsafe burials, insecurity, M23, lab turnaround (§3.7) | **not in repo** | widen only |

Arithmetic: naive independent product of the two measurable channels = 0.945 x 0.80 = **0.7560**. That
double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths (channel A
material). Prior runs credited that overlap at **+0.045 to +0.050**; channel A's loss is smaller again this week
(0.945 vs 0.94), so there is less overlap to credit and I apply **+0.043**: 0.7560 + 0.043 = **0.7990**. Then net
the remaining directional items: sweep clock 37 days with the model demoted **−0.008**; suspected-death channel
48 days dark **−0.006**; deaths-column extraction defect (eased) **−0.004**; isolation capacity at an all-time
high, credited at half strength **+0.006**. 0.7990 − 0.018 + 0.006 = **0.7870**.

> **DRC deaths: r_d median 0.790; 50% [0.717, 0.853]; 90% [0.615, 0.920].**
> Factor: median **1.27**, 90% [1.09, 1.63]. (Prior: 0.780 — a **+0.010** move, driven by isolation capacity per
> weekly case rising 62% to an all-time high while incidence fell a quarter, by within-register recording
> improving 0.94 -> 0.945, by an eighth consecutive fall in the no-outcome share, and by the validated 08-22
> fill. Held back from a larger move by the 48-day-dark suspected-death channel and the surviving
> deaths-column extraction defect. Interval widths trimmed slightly, 50% 0.140 -> 0.136 and 90% 0.315 -> 0.305,
> because the anchor is reconstruction-free and the reconstruction rule is now empirically validated.)

**Cases, via the CFR-gap identity.** Every confirmed death is also a confirmed case, so with
D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.528** (§3.4) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:

- **Lower anchor (in-repo, small-n, labelled uncertain):** Uganda's fully-resolved cohort CFR = 2/20 =
  **0.100**, exact 90% CI **[0.018, 0.284]** (re-verified by hand in §4.1) — same virus, same outbreak,
  near-complete ascertainment, ETU-treated, but n = 20 and 75% imported/screen-detected.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.528**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

`p_true` must exceed the Uganda anchor (far worse access and later presentation in DRC) and fall below 0.528
(the DRC register is severity-selected, so the missing stratum is milder). **I move `p_true` down again,
0.391 -> ~0.384 (−2.3%)**, for the same reason as the observed CFR fell: isolation capacity per weekly case rose
62%, so a larger share of true infections is being treated, which genuinely lowers the true CFR among
infections. The move tracks the −2.2% in `CFR_obs`, so the two roughly cancel and r_c moves mainly on r_d.

Sensitivity, holding r_d = 0.790 and CFR_obs = 0.528:

| p_true | r_c = 0.790·p_true/0.528 | factor |
|---|---|---|
| 0.30 | 0.237/0.528 = **0.449** | 2.23 |
| 0.35 | 0.2765/0.528 = **0.524** | 1.91 |
| **0.3843** | **0.575** | **1.74** |
| 0.45 | 0.3555/0.528 = **0.673** | 1.49 |
| 0.50 | 0.395/0.528 = **0.748** | 1.34 |
| 0.528 | **0.790** | 1.27 |

Adopted median **r_c = 0.575**, which by the identity implies
p_true = 0.528 x (0.575/0.790) = 0.528 x 0.727848 = **0.3843**
[0.5 x 0.727848 = 0.363924; 0.028 x 0.727848 = 0.020380; sum = **0.384304** ✓] — a care/access multiplier of
0.3843/0.100 = **3.84x** over Uganda's observed CFR (was 3.91x), and 0.3843/0.528 = **0.728** of DRC's own
confirmed-case CFR (was 0.724). Both sit strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: r_c median 0.575; 50% [0.487, 0.663]; 90% [0.375, 0.775].**
> Factor: median **1.74**, 90% [1.29, 2.67]. (Prior: 0.565; +0.010 on r_d's rise, with CFR_obs and p_true
> almost cancelling. Interval widths trimmed 50% 0.180 -> 0.176 and 90% 0.415 -> 0.400; the low tail is lifted
> 0.355 -> 0.375 specifically because the record isolation stock argues against the "case-finding collapsed"
> reading of the deceleration, which was the mechanism holding that tail down.)

**Independent joint-accounting check (does the pair hang together mechanistically?).** Write true deaths =
confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among never-confirmed cases, p_m x M_c),
where M_c = C_rep(1/r_c − 1):

- **At the medians:** C_true = 5945/0.575 = **10339** [0.575 x 10339 = 5944.9 ✓]; M_c = 10339 − 5945 = **4394**.
  D_true = 2862/0.790 = **3623** [0.790 x 3623 = 2862.2 ✓], so missed deaths = 761. With r_A = 0.945 (§3.4),
  U = 2862(1/0.945 − 1) = 2862 x 0.0582011 = **167**, leaving 761 − 167 = 594 deaths among 4394 missed cases ->
  **p_m = 594/4394 = 0.135** [4394 x 0.135 = 593.2 ✓]. A ~13.5% fatality among a never-detected stratum (mostly
  mild survivors plus a minority of unswabbed community deaths) is coherent, and sits just above Uganda's
  observed 0.100 in a treated cohort. Identical to last week's 0.135 — the pair moved together correctly.
- **At the pessimistic tail** (r_c 0.375, r_d 0.615): C_true = 5945/0.375 = **15853**, M_c = **9908**;
  D_true = 2862/0.615 = **4654**, missed deaths 1792; with r_A = 0.925, U = 2862 x 0.0810811 = 232, leaving
  1560/9908 -> p_m = **0.157** [9908 x 0.157 = 1555.6 ✓]. Still coherent.
- **At the optimistic tail** (r_c 0.775, r_d 0.920): C_true = 5945/0.775 = **7671**, M_c = **1726**;
  D_true = 2862/0.920 = **3111**, missed deaths 249; this requires r_A ≈ 0.97 (U = 2862 x 0.0309278 = 89),
  leaving 160/1726 -> p_m = **0.093** [1726 x 0.0927 = 160.0 ✓] — marginally *below* Uganda's treated-cohort
  0.100, i.e. the optimistic tail is only reachable under conditions the in-repo benchmark barely permits.
  Correctly the tight tail.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 3623/10339 = **0.3504** (crude, still
  right-censored) [10339 x 0.3504 = 3622.8 ✓]; multiplied by the censoring ratio CFR_obs/crude =
  0.528/0.481413 = **1.09677** [0.481413 x 1.09677 = 0.528000 ✓] gives 0.3504 x 1.09677 = **0.3843** = the
  adopted p_true ✓. The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 4394 missed cases against the last
  *published* queue of 13393 (08-04) = **32.8%** [13393 x 0.328 = 4392.9 ✓]; against the extrapolated queue at
  the anchor (19201, §3.5) = **22.9%** [19201 x 0.229 = 4397 ✓]. At the 5th percentile (r_c 0.375) it would be
  9908/19201 = **51.6%**; at the 95th (r_c 0.775), 1726/19201 = **9.0%**. Roughly a quarter of a pool under
  active investigation being genuine unconfirmed Ebola is plausible; half is a stretch, which is why lo90 sits
  at 0.375 and not lower. The largest group of missed cases — mild infections that never generate an alert —
  never enters the pool at all, which is what makes the median feasible.

**Why cases are worse ascertained than deaths in DRC.** The missing cases are overwhelmingly mild-to-moderate
infections that never seek care, never generate an alert, and survive — invisible by construction. A death
produces a body, a burial and, in this response, frequently a post-mortem swab; the 07-22 sweep recovering 196
deaths retrospectively (batch CFR 0.678, 1.37x the running rate; depth 18.97% vs 11.40%) is direct in-repo
proof that missed deaths are actively hunted and recovered, while missed mild cases are not. The gap is stable:
r_d − r_c = **0.215** (unchanged), and the implied ratio r_d/r_c = CFR_obs/p_true = 0.528/0.3843 = **1.374**
(was 0.540/0.3912 = 1.380) [check: 0.790/0.575 = 1.3739 ✓].

### 3.9 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 5945 / 0.575 = **~10339** (90%: 5945/0.775 = **7671** to 5945/0.375 = **15853**)
- Deaths: 2862 / 0.790 = **~3623** (90%: 2862/0.920 = **3111** to 2862/0.615 = **4654**)
- Implied crude (still right-censored) true CFR = 3623/10339 = **0.3504**; de-censored x1.09677 = **0.384** =
  `p_true` ✓ (§3.8).

---

## 4. Uganda — signals, arithmetic, and combination

### 4.1 The high-ascertainment cohort, and its CFR (also DRC's lower anchor)

At the 2026-07-28 anchor: 20 confirmed cases, 2 deaths, 18 recoveries -> 2 + 18 = 20, i.e. **100% of case
outcomes resolved**; `current_admissions` = 0; `active_contacts_under_follow_up` = 0.

> Uganda cohort CFR = 2 / 20 = **0.100**

Exact binomial 90% interval, re-computed by hand this run (not copied from the prior):
- **Lower:** solve P(X ≥ 2 | n = 20, p) = 0.05. At p = 0.018: ln(0.982) = −(0.018 + 0.000162 + 0.0000019) =
  **−0.0181639**; x20 = −0.3632788; (0.982)^20 = e^(−0.36) x e^(−0.0032788) = 0.697676 x 0.9967266 =
  **0.695393**; (0.982)^19 = 0.695393/0.982 = **0.708139**; P(0)+P(1) = 0.695393 + 20(0.018)(0.708139) =
  0.695393 + 0.254930 = **0.950323** -> P(X ≥ 2) = **0.04968** < 0.05. **p_lo ≈ 0.018.**
- **Upper:** solve P(X ≤ 2 | n = 20, p) = 0.05. At p = 0.284: ln(0.716) = ln(0.7) + ln(1.0228571) =
  −0.356675 + 0.022600 = **−0.334075**; q^20 = e^(−6.68150) = e^(−7) x e^(0.3185) = 0.000911882 x 1.375095 =
  **0.0012539**; q^19 = **0.00175126**; q^18 = **0.00244589**.
  P(0) = 0.0012539; P(1) = 20(0.284)(0.00175126) = **0.0099472**;
  P(2) = 190(0.080656)(0.00244589) = 15.32464 x 0.00244589 = **0.0374825**; sum = **0.0486836**, just under
  0.05, so the exact limit is a shade below 0.284. **p_hi ≈ 0.284.** (The prior run reported 0.285; the
  difference is immaterial and I carry my own re-derivation.)

> **Benchmark label: CFR 0.100, exact 90% CI [0.018, 0.284] — derived inside this repo from
> `data/processed/uganda/numerical_data_uganda_numerical_values.csv`; n = 20, 75% imported/screen-detected,
> ETU-treated. Highly uncertain; used only as a *floor* for DRC's `p_true`, never as an estimate of it.**

Supporting statistical argument used in §3.8, all re-computed: P(X ≤ 2 | n = 20, p = 0.5) = (1 + 20 + 190)/2^20
= 211/1048576 = **0.000201**; at p = 0.3 (q^20 = 0.00079791, q^19 = 0.00113988, q^18 = 0.00162840):
0.00079791 + 0.00683928 + 0.02784564 = **0.03548**; at p = 0.2 (0.8^20 = 0.011529, 0.8^19 = 0.0144115,
0.8^18 = 0.0180144): 0.011529 + 0.057646 + 0.136909 = **0.20608**. So p ≈ 0.2 is consistent with Uganda's data
and p ≥ ~0.3 is not, while DRC's `p_true` must far exceed 0.10 because care and access differ enormously. That
is why `p_true` = 0.384 is placed between the anchors rather than at either one.

### 4.2 Uganda case-ascertainment signals

| signal | value (arithmetic) | direction | change this week |
|---|---|---|---|
| testing intensity | `total_persons_tested` **3525** / 20 cases = **176.25 persons tested per confirmed case** | supports high r | **unchanged** — last week's +1043 did not repeat |
| negative-test bound on last week's tested pool | if a fraction q of the 1043 newly tested were true-but-missed Ebola, P(0 detected) = (1−q)^1043 ≥ 0.05 requires 1043·ln(1−q) ≥ ln 0.05 = −2.9957 -> ln(1−q) ≥ −0.0028722 -> **q ≤ 0.00287**, i.e. **≤ 3.0 missed confirmable cases among the newly tested** at 95% | caps the missed count near ~3 | unchanged, and now not extendable |
| contact follow-up completion | 821/831 = **98.797%**; 831 − 821 − 0 active = **10 contacts (1.203%)** never completed 21 days and, with 0 active, permanently unresolved | tiny gap down | unchanged |
| active contacts remaining | **0** — no open chains at the anchor | supports high r | unchanged |
| alert verification | 594/604 = **98.344%**; 10 alerts (1.656%) never verified | tiny gap down | unchanged |
| outcome completeness | 18 + 2 = 20 = **100%** resolved; 0 admissions | supports high r | unchanged |
| case-free interval | last new case 2026-06-21 -> anchor 2026-07-28 = **37 consecutive observed zero days**; unchanged for a **fifth** week — no new days observed | supports high r, but no *new* support | unchanged |
| imported share | 15/20 = **75%** imported, 5/20 = 25% local; local-per-import = 5/15 = **0.333** | pushes r down: screening is fever/severity-biased, so *mild* importations from a ~58%-ascertained DRC epidemic are the likeliest misses | unchanged |
| upstream importation pressure | DRC confirmed incidence was **78.29/day** in the week ending 08-01 (the last week before Uganda's as-of date froze) and is **69.57/day** in 08-21…08-28 -> 69.57/78.29 = 0.8886, i.e. **−11.1%**, now *below* the baseline (was +9.2% last week, +34.3% the week before) | mild up — **but weak** | improved |
| as-of date frozen **35 days** | `dashboard_as_of_text` still 07-28; `dashboard_updated_relative` "Updated 35 days ago" and 07-28 + 35 = 09-01 = forecast_date, so the scrape ran today; `case_series_rows` still 66; **and the testing counter did not move either** | no new confirmation of any kind -> widen | worse |

**Honest framing of the upstream-pressure signal.** The Uganda anchor is 2026-07-28, so DRC's incidence *after*
that date cannot change the ascertainment of the 20 cases / 2 deaths already counted by 07-28. I therefore use
the −11.1% reading only as a weak environmental tiebreaker, **not** as a median-mover — a correction to how the
prior run leaned on it.

**Combination.** Near-complete contact follow-up, 176.25 tests per case, full outcome resolution and 37
case-free days still put Uganda far above DRC. The residual permanent gap is (i) the 1.203% follow-up / 1.656%
alert shortfall, (ii) mild community infections outside listed chains, and (iii) unascertained mild
importations. Order of magnitude: **~3 missed cases on top of 20** (20/23 = 0.870, 20/24 = 0.833), and the
negative-test bound independently caps the tested-pool misses at ~3.0.

**This week brings zero new Uganda evidence in either direction, so I hold the median and widen slightly.**
Reversing last week's upward move would be wrong — the +1043 negative tests happened and have not been
un-happened; they simply have not repeated. But the confirmatory evidence is now a week older, the as-of date
has been frozen for five weeks, and the testing counter that was "demonstrably alive" last week is static again.
That is a confidence effect, not a level effect:

> **Uganda cases: r_c median 0.870 (held); 50% [0.786, 0.920]; 90% [0.628, 0.965].**
> Factor: median **1.15**, 90% [1.04, 1.59]. (Prior: 0.870, 50% [0.790, 0.920], 90% [0.640, 0.965]. Median
> unchanged; the low tail widened 0.640 -> 0.628 and lo50 0.790 -> 0.786 for a seventh dark day on the case
> series and a testing counter that stopped moving. No 1.000 reported.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder,
self-resolving one, so death ascertainment must sit **above** case ascertainment. Positives: 604 alerts worked
at 98.344% verification; both known deaths captured; 100% outcome resolution; 0 pending admissions, hence no
pending-death pipeline at all; and the 1043 additional persons tested (last week) returned no new death.
Negatives: with only 2 deaths the estimate is coarse and integer-grained — one unascertained community death
among an unascertained importation would take r_d to 2/3 = **0.667** — and the as-of date now leaves 35 days
without a new case-series observation.

Probability-weighted: the modal outcome is that no death was missed (r_d = 1); assigning **24%** to "one death
missed" (r_d = 0.667) — held from last week, since no evidence arrived either way — gives
0.76(1.000) + 0.24(0.66667) = 0.760 + 0.160 = **0.920**. Declining to report perfect ascertainment:

> **Uganda deaths: r_d median 0.920 (held); 50% [0.852, 0.960]; 90% [0.728, 0.982].**
> Factor: median **1.09**, 90% [1.02, 1.37]. (Prior: 0.920, 50% [0.855, 0.960], 90% [0.735, 0.982]; low tail
> widened marginally on the same staleness argument.)

### 4.4 Anchor staleness / frozen dashboard

The as-of date has been stuck at 07-28 for **35 days** and the case series has gained no rows for five weeks.
Last week the freeze was "no longer total" because `total_persons_tested` had moved; this week it is total again
— all 16 fields byte-identical. Two readings, and I carry both: (a) the 07-28 snapshot is *final* for a closed
cohort with all outcomes resolved and no active contacts, in which case staleness costs nothing about
ascertainment of those 20 cases; (b) the dashboard has been abandoned and the situation is simply unobserved.
Reading (a) is better supported (0 active contacts, 0 admissions, 37 case-free observed days), which is why the
medians hold; reading (b) cannot be excluded, which is why the low tails widen. Note also that any case
occurring *after* 07-28 would be a **count** change, not an ascertainment change relative to this anchor.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.870 = **~23.0** (90%: 20/0.965 = **20.7** to 20/0.628 = **31.8**)
- Deaths: 2 / 0.920 = **~2.17** (90%: 2/0.982 = **2.04** to 2/0.728 = **2.75**)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC far worse than Uganda on both metrics.** DRC: 29.54% of confirmed cases with no recorded outcome, no
   reconciliation sweep in **37** days, the suspected-death indicator dark **48** days, alert-inflow and queue
   channels dark **24** days, three of seven daily sitrep extractions dropping the deaths column, one row
   (08-30) outright corrupt, and isolation capacity of **1.84** suspects-in-isolation per weekly confirmed case
   even at an all-time high. Uganda: **176.25** persons tested per confirmed case, 98.797% contact follow-up
   completion, 0 active contacts, 100% outcome resolution, 37 case-free days.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors who generate no
   alert; missing deaths generate a body and often a post-mortem swab. In-repo proof: the 07-22 sweep was
   **1.66x** deeper in deaths than in cases proportionally (18.97% vs 11.40% of pre-event totals) and had an
   internal CFR of 0.678 vs the running 0.4945 — the system retrospectively recovers missed deaths, not missed
   mild cases. The companion backfill run's permanent residues point the same way (DRC deaths 0.060 vs cases
   0.035, a 1.71x ratio).
3. **The metric gap is stable in DRC** (r_d − r_c = 0.215, unchanged), because `CFR_obs` and `p_true` fell by
   almost the same proportion (−2.2% and −2.3%), leaving the ratio r_d/r_c = CFR_obs/p_true at 1.374 (was
   1.380). Uganda's gap stays narrow (0.050) because its mild stratum sits largely inside traced chains with
   176 tests per case.
4. **DRC moved up +0.010 on both metrics; Uganda held.** DRC's move is a data move (isolation capacity at a
   record high, an eighth consecutive fall in the no-outcome share, a validated reconstruction). Uganda's hold
   is the correct response to a week that produced no new information at all.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured), not backfill. The 08-25 companion backfill run's
  `still_unreported_fraction` at +4 weeks — DRC cases **0.035**, deaths **0.060**; Uganda cases **0.028**,
  deaths **0.036** — is the only bridge between the two, and even it is an upper-bounded bridge.
- Signal B measures the **total current** gap, most of which is recoverable; this week I demote it to a
  direction-and-ordering signal only, because its linear extrapolation (43.9% of the death stock held) is not
  credible against a smooth monotone series and the companion's small permanent residues (§3.2).
- The rising isolation stock has a backfill reading (lab bottleneck) and an ascertainment reading (wider net).
  Only the second belongs here; I credit it at about half strength for that reason (§3.5).
- Nothing here is a forecast of counts, of the epidemic regime (the −14.4% deceleration in §3.1 is discussed
  only as evidence about *ascertainment*, not as a turning-point or trajectory claim), or of cross-border
  spillover.

---

## 7. What changed versus the 2026-08-25 prior, and why

| quantity | prior (anchor 08-20 / 07-28) | this run (anchor 08-28 / 07-28) | dominant reason |
|---|---|---|---|
| DRC anchor | 08-20, mirror, 5375 / 2557 / 1167 / 737 | **08-28, mirror, 5945 / 2862 / 1327 / 896 — all four core indicators on one date, no reconstruction needed**, 4 days before forecast_date | Second consecutive clean anchor. 08-29 rejected (deaths/recovered only, both reconstructed, no case value); **08-30 rejected as a parsing artefact** (§1.1.2) |
| DRC `CFR_obs` | 0.540 | **0.528** | **Every estimator moved down.** Six de-lagged cohorts (08-17…08-22) average **0.5203** vs last week's 0.5290, with five of six below every prior reading. Crude-CFR climb halved again (0.001110 -> **0.000712**/day) and ticked *down* on 08-26. Contemporaneous incremental 0.5478 -> **0.5257**; lag-corrected 0.4982 -> **0.4499**; post-dump resolved-outcome literal 0.5589 -> **0.5340**. Also, with growth now ~−21%/week the de-lagged estimator is less downward-biased, so its level counts for more |
| DRC deaths r_d | 0.780 (1.28) | **0.790 (1.27)** | **Isolation per weekly confirmed case 1.137 -> 1.840 (+61.8%; 3-pt mean 1.679, +37.3%)** with stock at an all-time high 896 while weekly incidence fell 24.8% — credited at half strength for the lab-backlog ambiguity. Plus within-register recording 0.94 -> **0.945** (07-22 cohort's unaccounted centre 9.5% -> 8.5% at 37 d), no-outcome share 30.72% -> **29.54%**, pooled resolved-outcome bias 0.6866 -> 0.6832, and the **validated 08-22 reconstruction** showing the pipeline self-heals. Held back by the 48-day-dark suspected-death channel and the surviving deaths-column defect |
| DRC cases r_c | 0.565 (1.77) | **0.575 (1.74)** | Identity r_c = r_d·p_true/CFR_obs. CFR_obs −2.2% and p_true −2.3% (0.391 -> **0.384**, lowered because greater isolation capacity means more true infections are treated) essentially cancel, so r_c moves with r_d |
| DRC intervals | cases 90% [0.355, 0.770]; deaths [0.600, 0.915] | **cases [0.375, 0.775]; deaths [0.615, 0.920]** | Shifted up with the medians; widths trimmed (cases 0.415 -> 0.400, deaths 0.315 -> 0.305) because the anchor is reconstruction-free and the reconstruction rule was empirically validated. The case **low tail is lifted 0.355 -> 0.375** because the record isolation stock argues against the "case-finding collapsed" reading that held it down |
| Uganda cases r_c | 0.870 (1.15) | **0.870 (1.15), held** | **Zero new Uganda information**: all 16 snapshot fields byte-identical, `total_persons_tested` static at 3525, case series still 66 rows, as-of date frozen 35 days. Holding is correct — last week's evidence stands but has not repeated. Low tail widened 0.640 -> 0.628 for the extra staleness |
| Uganda deaths r_d | 0.920 (1.09) | **0.920 (1.09), held** | Same; "one missed death" weight held at 24%; low tail 0.735 -> 0.728 |
| Signal B (sweeps) | numeric floor (20.7% / 34.4% held) | **demoted to direction + metric-ordering only** | Its own extrapolation now reads 26.4% / **43.9%** held at 37 days, which is not credible against a smooth monotone series, a hole filled by ordinary publication, and the companion's 0.035 / 0.060 permanent residues |

Method discipline: the core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check + queue
feasibility) is **unchanged** from the last four runs, so the five runs are directly comparable. Two deliberate
refinements this run, both stated rather than silently applied: (1) Signal B is demoted from a numeric floor to
a direction-only signal, because its extrapolation has outgrown what the rest of the data permits; (2) Uganda's
upstream-pressure signal is demoted to a weak tiebreaker, because DRC incidence *after* Uganda's 07-28 anchor
cannot logically bear on ascertainment of cases counted by 07-28.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty.** It is not measurable in-repo; it is interpolated
   between two in-repo anchors (Uganda 0.100 [0.018, 0.284] and DRC's own confirmed-case CFR 0.528).
   Everything in the DRC case row scales with it: p_true = 0.30 -> factor 2.23; p_true = 0.50 -> factor 1.34.
   The implied 90% band on p_true from my paired tails is 0.528 x (0.375/0.615) = **0.322** to
   0.528 x (0.775/0.920) = **0.445**; its lower edge sits above the Uganda benchmark's upper CI bound (0.284),
   so the two in-repo anchors are contiguous but not overlapping — the same mild tension flagged in prior runs.
2. **The 08-30 row is uninterpretable and was excluded.** "39" matches no cumulative indicator (cases 5945,
   deaths 2911, recovered 1366, isolation 896 all exceed it by orders of magnitude) and "6100" is placed in the
   recovered column where it is impossible. My best reading is that 6100 is cumulative confirmed cases at
   08-30 (+155 in 2 days = 77.5/day, in band) and 39 is some unlabelled increment or sub-national field, but
   nothing in the repo confirms either, so the row contributes **nothing** to any figure above.
3. **Is the deceleration transmission slowing or case-finding slowing?** The alert channel is dark since 08-04
   (24 days), so this cannot be settled directly. The record isolation stock (896 with incidence falling) is
   new, indirect evidence for the first reading and is why the case low tail was lifted — but it is indirect,
   and if case-finding *has* weakened, r_c is nearer 0.49; if transmission has genuinely slowed, nearer 0.66.
   This is still the single widest driver of the DRC case interval.
4. **The isolation indicator is two-sided.** A rising suspected-in-isolation stock could be a wider net
   (ascertainment up) or a laboratory bottleneck (confirmations delayed). The repo cannot separate them; the
   second is a backfill mechanism, which is why I credited only ~half the raw signal. If it is mostly
   bottleneck, this week's +0.010 moves should have been ~+0.005.
5. **`CFR_obs` carries roughly ±9%** (0.495 / 0.528 / 0.575). Sensitivity, holding r_d = 0.790 and
   p_true = 0.384: CFR_obs = 0.495 -> r_c = 0.790 x 0.384/0.495 = 0.30336/0.495 = **0.613** (factor 1.63);
   CFR_obs = 0.575 -> 0.30336/0.575 = **0.528** (factor 1.90).
6. **Two surveillance channels are dark and getting darker.** Alert inflow and the investigation queue stop at
   08-04 (**24** days, was 16); suspected deaths stop at 07-11 (**48** days, was 40). The queue figure used in
   the §3.8 feasibility check (19201) is an extrapolation at +242/day, not an observation.
7. **Three of the seven days ending at the anchor need a column reconstruction** (08-23, 08-27, 08-29), plus
   the earlier ones (08-12/13/14, 08-16, 08-18, 08-21). The method is now empirically validated by the 08-22
   case (§1.1.1), and the **anchor depends on none of them**, but the de-lagged cohorts at T = 08-17 and 08-21
   do.
8. **The 07-22 cohort estimator is degrading with age.** Its literal unaccounted share is now 1.99% at 37 days,
   which is certainly too optimistic because the 1327 recoveries include post-cohort confirmations. I report a
   4.3–13.4% bracket with centre 8.5% instead of the literal figure. No line list, onset dates or discharge
   dates exist in this repo to resolve it.
9. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r_d ≈ 0.94
   from that channel; flow reading -> 0.69–0.81. It is the widest single input to the deaths interval and it
   has not been published for 48 days.
10. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, insecure/M23
    zone coverage, or lab turnaround.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by
    widening intervals, not by shifting medians. This remains the largest structural data gap for the deaths
    rows.
11. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.93.
12. **Uganda is coarse, stale and possibly moot.** n = 20 with 2 deaths makes the death row integer-grained;
    the as-of date has not advanced in 35 days and the case series has gained no rows in five weeks; and 37+
    consecutive zero-case days with all contacts closed mean Uganda may already have met an end-of-outbreak
    criterion (2 x the in-repo 21-day follow-up period from 2026-06-21 lands on 2026-08-02), in which case the
    whole Uganda block is retrospective rather than wrong. Nothing in the repo confirms a declaration.
13. **Permanent vs recoverable split is not directly observable.** The 07-22 sweep proves material moves from
    "missing" to "reported"; the 08-25 companion backfill run puts the *permanent* residue of one week's cohort
    at 0.035 (DRC cases) / 0.060 (DRC deaths). My medians reflect only the never-captured residual, so they are
    bounded above by the total current gap, of which backfill is the other part.

---

## 9. Self-check performed

- Every row: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. **Pass**
  (min reporting_rate 0.375, max 0.982; min factor 1.02; max underreporting_rate 0.625).
- Coherence per (country, metric) at the median and all four bounds — `underreporting_rate = 1 −
  reporting_rate` exactly, and `underreporting_factor = 1/reporting_rate` to 2 dp, with tails inverted (the
  upper tail of `reporting_rate` is the lower tail of the other two):
  - **DRC cases:** 1/0.775 = 1.290323 -> **1.29**; 1/0.663 = 1.508296 -> **1.51**; 1/0.575 = 1.739130 ->
    **1.74**; 1/0.487 = 2.053388 -> **2.05**; 1/0.375 = 2.666667 -> **2.67**. Rates: 1−0.775 = 0.225;
    1−0.663 = 0.337; 1−0.575 = 0.425; 1−0.487 = 0.513; 1−0.375 = 0.625 ✓
  - **DRC deaths:** 1/0.920 = 1.086957 -> **1.09**; 1/0.853 = 1.172333 -> **1.17**; 1/0.790 = 1.265823 ->
    **1.27**; 1/0.717 = 1.394700 -> **1.39**; 1/0.615 = 1.626016 -> **1.63**. Rates: 0.080 / 0.147 / 0.210 /
    0.283 / 0.385 ✓
  - **Uganda cases:** 1/0.965 = 1.036269 -> **1.04**; 1/0.920 = 1.086957 -> **1.09**; 1/0.870 = 1.149425 ->
    **1.15**; 1/0.786 = 1.272265 -> **1.27**; 1/0.628 = 1.592357 -> **1.59**. Rates: 0.035 / 0.080 / 0.130 /
    0.214 / 0.372 ✓
  - **Uganda deaths:** 1/0.982 = 1.018330 -> **1.02**; 1/0.960 = 1.041667 -> **1.04**; 1/0.920 = 1.086957 ->
    **1.09**; 1/0.852 = 1.173709 -> **1.17**; 1/0.728 = 1.373626 -> **1.37**. Rates: 0.018 / 0.040 / 0.080 /
    0.148 / 0.272 ✓
  **Pass.**
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 12 rows. **Pass.**
- 6 rows per country (3 quantities x 2 metrics), 12 data rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; **no** `horizon` or
  `days_from_anchor` column; rates to 3 dp, factors to 2 dp. **Pass.**
- No `reporting_rate` = 1.000 anywhere; per-country and per-metric differences justified in §5. **Pass.**
- Country-specific anchors carried per row (DRC 2026-08-28, Uganda 2026-07-28); countries and metrics never
  merged. **Pass.**
- No existing `forecasts/underreporting/2026-09-01.csv` was overwritten (the directory previously held
  2026-07-28, 2026-08-04, 2026-08-11, 2026-08-18, 2026-08-25 only), so no `_v2` suffix was required. **Pass.**
- The flagged parsing artefact (2026-08-30) was inspected, diagnosed and **excluded**; the anchor and every
  headline figure are independent of it and of every reconstruction. **Pass.**
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, or the two in-repo reasoning files. No external or remembered
  number is used; the only benchmark applied is derived in-repo and labelled in §4.1. **Pass.**
