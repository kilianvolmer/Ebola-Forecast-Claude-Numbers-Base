# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-01 (Tuesday; from run context — no clock, no web, no code execution)
**Output CSV:** `forecasts/future_underreporting/2026-09-01.csv` (36 data rows + header; 18 per country). No prior file existed for this date, so **no `_v2` suffix**.
**Prior companion:** `reasoning/2026-08-25_future-underreporting.md` — used as a **prior to be updated, not copied**. §7 lists what the new week forced me to change, including **four figures of the prior that the new data revised away** (the 60/40 branch weight on the 08-22 case value, r = 1.02, the "dump due 08-27, inside +1" call, and the Uganda "refresh imminent" +1 loading).

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we now have, and how fast does it fill in?" It is **not** a four-week count forecast, and it is **not** the permanent undercount (`forecasts/underreporting/…`). The only bridge to permanent underreporting is `still_unreported_fraction` at **+4** — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-08-30** (100 dated rows; **8 new rows** since last run: 08-23…08-30, **plus a rewritten 08-22 row**); also `national_cumulative_recovered_cases`, `national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths`, `national_suspected_cases_in_isolation`, `national_suspected_cases_under_investigation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date`: cases **2026-08-28 / 5945**, deaths **2026-08-28 / 2862**, recovered **2026-08-28 / 1327**, isolation **2026-08-28 / 896** — and these four are **`downloaded_this_run: true`** after two consecutive stale runs. `national_cumulative_suspected_cases` still **2026-08-04 / 270**, `national_suspected_cases_under_investigation` still **2026-08-04 / 13393**, `national_cumulative_suspected_deaths` still **2026-07-11 / 91**, all three `downloaded_this_run: false`. `insp_fallback` = **2026-08-30**, SitRep **N°108** (`insp.cd/sitrep-n108-mvebdb-30-08-2026/`, `SitRep_MVEBDB_108_30_08_2026.pdf`), `grid_indicators_found` = only `[cases, recovered]` with values **"39"** and **"6100"**. New `insp_gap_fallbacks` this run: **08-27** (N°105; 2824 / 1318), **08-29** (N°107; 2911 / 1366), **08-30** (N°108; 39 / 6100) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **unchanged for a fifth consecutive week**; `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28 (37 days); last case **2026-06-21** (value 1, cumulative 20) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Still only two snapshots, 2026-07-21 and 2026-07-28. `total_persons_tested` **2482 (07-21) vs 3525 (07-28)** — **unchanged from last week**, i.e. the +1043 revision recorded last run has *not* been followed by another. All 15 other fields identical on both rows: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed_all_time 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, travellers_screened 5465, inbound 2105, outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_as_of_text` = "Tuesday, 28 July 2026", `dashboard_updated_relative` = "**Updated 35 days ago**" (28 → 35), `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` "20", `latest_total_persons_tested` "3525" (unchanged) |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged for a fifth week** — still exactly 3 superseded PDFs, newest `moved_at` 2026-07-28. **No republication/supersession event in five weeks** |
| `reasoning/2026-08-25_future-underreporting.md` | Prior. Its 60/40 branch weight, r = 1.02, dump-due-08-27 call, booking-date variant ≈0.30 and Uganda +1 = 0.640 are all scored below (§2.3, §3.2, §3.4, §4, §7) |
| `reasoning/2026-08-18_future-underreporting.md` | Second-order prior; used only for the dump-spacing history that §3.2 re-derives |
| `forecasts/future_underreporting/2026-08-25.csv` | The prior's published numbers, scored in §7 |

**Authority / reconciliation.** DRC = INSP (national MoH institute), the authoritative source; no aggregator is used, so no cross-source date reconciliation is needed. Two channels coexist and must be reconciled: the processed **mirror** (clean, full rows, now through **08-28**) and direct **INSP PDF fallbacks** (two grid indicators each, for **08-23, 08-27, 08-29, 08-30**, and historically 08-16/18/21). The mirror is the more authoritative and I use it wherever it exists; the fallbacks supply only the days beyond it, each flagged.

### 1.1 Parsing artefacts in the last rows of `DRC_numerical_data_daily.csv` — how I handled them

The scraper writes whatever numbers it finds into fixed column slots, so on fallback-only days the **column assignment is positional and wrong**. Read literally, the tail of the file says cumulative confirmed cases run 5945 (08-28) → 2911 (08-29) → **39** (08-30), and cumulative recovered run 1327 → 1366 → **6100**. Both are impossible for cumulative series that INSP never revises down. Monotonicity, bracketed by the clean mirror row at **08-28 (5945 / 2862 / 1327 / isolation 896)**, forces a unique reconstruction:

| date | cases | deaths | recovered | isolation | source / correction applied |
|---|---|---|---|---|---|
| 08-22 | **5514** | **2642** | **1200** | 808 | mirror, **clean — new this run** (last week this date had *no* usable case value; see §2.3) |
| 08-23 | *unpublished/unextracted* | **2680** | **1215** | — | N°101: `cases` slot = **deaths** (2680 ∈ (2642, 2715) ✓); `recovered` slot = recovered (1215 ∈ (1200, 1245) ✓). **No cases value; no mirror row for 08-23 at all** |
| 08-24 | 5656 | 2715 | 1245 | 792 | mirror (clean) |
| 08-25 | 5713 | 2755 | 1269 | 770 | mirror (clean) |
| 08-26 | 5794 | 2786 | 1293 | 843 | mirror (clean) |
| 08-27 | *unextracted* | **2824** | **1318** | — | N°105: `cases` slot = **deaths** (2824 ∈ (2786, 2862) ✓); `recovered` slot = recovered (1318 ∈ (1293, 1327) ✓) |
| 08-28 | 5945 | 2862 | 1327 | 896 | mirror (clean, `latest_date`) |
| 08-29 | *unextracted* | **2911** | **1366** | — | N°107: `cases` slot = **deaths** (2911 > 2862 ✓, +49/day in range); `recovered` slot = recovered (1366 > 1327 ✓) |
| 08-30 | **6100** | *unextracted* | *unusable* | — | N°108: `recovered` slot = **cases** (6100 > 5945; +155 over 2 d = **77.5/day**, inside the recent 69.6–78.7/day trailing range ✓; 6100 cannot be deaths — that would double 2911 in one day — nor recovered, which was 1366 the day before). `cases` slot = **"39"** = **junk, excluded** |

**The "39" on 08-30.** It is not a national cumulative of anything (cases 5945, deaths 2911, recovered 1366 all far exceed it). Its most plausible identity is a *daily* new-deaths figure: the observed daily death increments 08-24…08-29 are +35, +40, +31, +38, +38, +49, so 2911 + 39 = 2950 would be a perfectly ordinary next step. That is a hypothesis, not a measurement, so **I do not use 39 as a count anywhere**; it enters only as a 25%-weight branch on whether the 08-30 SitRep did print a deaths figure (§3.7).

**Earlier artefacts retained unchanged** from previous runs: the **2026-08-06** row (5 / 53 / 3 / 4 / 2) **excluded** as arithmetically impossible national cumulatives; **08-12/13/14** deaths taken as **2184 / 2214 / 2272** (the `deaths`-slot values 634 / 749 / 777 discarded — they are most consistent with isolation counts); **08-18** deaths = **2476** (`recovered` slot); **08-21** deaths = **2606** (`cases` slot) and cases = **5458** (`recovered` slot); **08-16 deaths genuinely absent** and *still* absent after a mirror refresh, which is direct evidence that INSP does sometimes omit the deaths cell.

**Defect rate.** Of the 7 cohort-week rows (08-24…08-30), **3 are slot-defective** (08-27, 08-29, 08-30) ⇒ **43%**, down from 4/7 = 57% last week. With the corrections applied, cases (8 → 6100), deaths (4 → 2911) and recovered (1 → 1366) are **monotone non-decreasing over every used row**.

**The single most consequential new fact.** Last week's run declared the 08-22 confirmed-case value unrecoverable and carried a 60/40 branch blend to price that in. This week the refreshed mirror supplies **08-22 cases = 5514**. So a value declared lost at one anchor was **recovered exactly 7 days later**, i.e. within horizon +1. That is the only direct in-repo measurement of an *extraction-loss recovery lag* anywhere in the repo, and it is used twice below: to reweight this week's branches toward "the value exists" (§3.5) and to keep the +1 late-report mass substantial despite an overdue reconciliation dump (§3.6).

Uganda = national MoH dashboard, single source. Countries and metrics kept strictly separate; no series merged. **Basis:** confirmed cases and confirmed deaths only; suspected counts are used *as pipeline evidence about delay*, never added to any count.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a Thursday, so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Month offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243.
- **2026-09-01** = 243 + 1 = day **244**; (244 − 1) mod 7: 243 = 7×34 + 5 ⇒ 5 ⇒ Thursday + 5 = **Tuesday** ✓ (all five prior runs were Tuesdays).
- **2026-08-30** = 212 + 30 = day **242**; 241 = 7×34 + 3 ⇒ 3 ⇒ **Sunday** ✓ (valid week-ending).
- **2026-08-24** = day **236**; 235 = 7×33 + 4 ⇒ 4 ⇒ **Monday** ✓ (valid week-start).
- **2026-09-27** = 243 + 27 = day **270**; 269 = 7×38 + 3 ⇒ 3 ⇒ **Sunday** ✓ (horizon +4).
- Independent check: Uganda metadata says "Tuesday, 28 July 2026" and `dashboard_updated_relative` = "Updated **35** days ago"; **07-28 + 35 = 2026-09-01** = forecast_date ⇒ the Uganda scrape **did** run today and the calendar is consistent ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (same as all five priors).

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-08-30** (epi week Mon 2026-08-24 → Sun 2026-08-30) — the most recent reporting week, just ended as of forecast_date 09-01, and the cohort whose completeness is assessed.
- **`anchor_date` = 2026-08-30 for DRC** (newest usable datum: cases 6100, SitRep N°108) and **2026-07-28 for Uganda** (`dashboard_as_of_date`; the case series also still ends 07-28). Anchors are country-specific and carried per row: the two systems now differ by **33 days** in staleness, and that difference *is* part of the answer.
- **Anchor position is structurally different from every prior run.** For the first time the DRC case anchor **lands on the week-ending day itself**, so the cumulative bracket [08-23, 08-30] spans the whole cohort week and the un-extracted interior days (08-27, 08-29) do **not** matter — the 08-30 cumulative already contains everything booked through 08-30.
  - **cases** cohort-day ages at anchor: 08-24 → 6, 08-25 → 5, 08-26 → 4, 08-27 → 3, 08-28 → 2, 08-29 → 1, **08-30 → 0** ⇒ **7 of 7** days covered, **zero blind tail** (last week: a 2-day blind tail).
  - **deaths** ages: 08-24 → 5, … 08-29 → 0, **08-30 → unobserved (F = 0)** ⇒ **6 of 7** days.
  This reverses last week's anomaly (deaths better observed than cases) and is the dominant driver of the fall in the cases headline.
- **Horizons.** +1 = **2026-09-06**, +2 = **2026-09-13**, +3 = **2026-09-20**, +4 = **2026-09-27** (successive Sundays: 08-30 + 7 = 09-06 ✓ since August has 31 days; +7 = 09-13 ✓; +7 = 09-20 ✓; +7 = 09-27 ✓). Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition, and the booking-date variant scored

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 08-24 → 08-30, deaths that **occurred** in that window — not of cases whose lab confirmation happened to be *booked* in that week. That is what makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Scoring last week's booking-date figure.** Last week I quoted ≈ **0.30 (range 0.25–0.40)** for "by how much will the printed w/e 08-23 increment be revised?", from a 5-day partial of 437 with a full-week expectation of 611. The completed week now reads: 08-16 = 5021 → 08-23 ≈ **5585** (midpoint of the clean 08-22 = 5514 and 08-24 = 5656; +142 over 2 days = 71/day) ⇒ increment **564**. So the realised booking-date truncation was

**1 − 437/564 = 0.2252 ≈ 0.225** — **below** my quoted lower bound of 0.25. The miss is not in the truncation model but in the growth assumption: the week's true increment came in at 564, not the 611 expected under r = 1.02, because the booked series decelerated to r ≈ 0.86 (§3.4). Deaths: last week's 6-day partial 269 against a completed 307 ⇒ 1 − 269/307 = **0.124**.

**For the current week the booking-date variant is near zero for cases**, because the anchor sits on the week-ending day: the printed increment 6100 − 5585 = **515** is already the full week. The only revision risk is that 6100 is misassigned, so I quote **≈ 0.03 (range 0.00–0.12)**. For deaths the printed 6-day partial is 2911 − 2680 = 231 against a full-week estimate of ≈ 269 (the trailing 08-22→08-29 rate) ⇒ **1 − 231/269 = 0.141**. Anyone consuming this CSV as "revision of the printed increment" must use those figures, **not** the 0.755 / 0.834 headlines. The epidemiologically meaningful backfill question is necessarily occurrence-based, and the gulf between 0.03 and 0.755 this week is the clearest illustration of that distinction in any run so far.

### 2.4 Countries included / excluded

- **DRC — included.** Large, ongoing transmission: 6100 confirmed cases (08-30) / 2911 confirmed deaths (08-29).
- **Uganda — included per run context, with the caveat now at its strongest.** `local_cases` = 5 alongside `imported_cases` = 15 ⇒ documented in-country onward transmission, so this is **not** a single-imported / medevac-only situation and is not excludable on those grounds. But it is almost certainly over: `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days**; last case **2026-06-21**, which is **70 days** before the cohort week end 08-30 = **3.3 full 21-day follow-up periods**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%** closed; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recoveries + 2 deaths = 20 = every case resolved; and the one observed revision added **1043 tests with zero positives** (176.3 tests per confirmed case). **The expected true size of Uganda's current-week cohort is ≈ 0, so all Uganda fractions must be read as conditional on a case/death actually having occurred in 08-24 → 08-30.** Implied late counts ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no imported-case-only or medevac-only country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the ISO (Sunday-ending) grid

Cumulative confirmed read off `DRC_numerical_data_daily.csv` at each Sunday, using the §1.1 corrections. **08-16 deaths are unpublished** → midpoint of 08-15 (2325) and 08-17 (2420) = **2373**. **08-23 cases are unextracted** → midpoint of 08-22 (5514) and 08-24 (5656) = **5585**. **08-30 deaths are unextracted**, so the current week is a 6-day partial for deaths and complete for cases.

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 07-05 | 1624 | 320 | 521 | 141 |
| 07-12 | 1963 | 339 | 719 | 198 |
| 07-19 | 2423 | 460 | 967 | 248 |
| 07-26 | 3262 | **839** | 1437 | **470** |
| 08-02 | 3802 | 540 | 1707 | 270 |
| 08-09 | 4381 | 579 | 2011 | 304 |
| 08-16 | 5021 | 640 | 2373 (interp) | 362 |
| 08-23 | 5585 (interp) | **564** | 2680 | **307** |
| **08-30 (current)** | **6100** | **515** | **2911 @ 08-29** | **231 over 6 d** |

**Booked rates per day:** cases 91.4 (w/e 08-16) → 80.6 (08-23) → **73.6** (08-30); deaths 51.7 → 43.9 → **38.5** (6-day).

**Matched trailing-7-day windows on cases** (no interpolation except where noted):
| window end | cases/day | window end 7 d earlier | cases/day | ratio |
|---|---|---|---|---|
| 08-24 (5656 − 5105) = 551 | 78.7 | 08-17 (5105 − 4449) = 656 | 93.7 | **0.840** |
| 08-25 (5713 − 5208) = 505 | 72.1 | 08-18 (5208 − 4566) = 642 | 91.7 | **0.786** |
| 08-26 (5794 − 5290) = 504 | 72.0 | 08-19 (5290 − 4665) = 625 | 89.3 | **0.806** |
| 08-28 (5945 − 5458) = 487 | 69.6 | 08-21 (5458 − 4843) = 615 | 87.9 | **0.792** |

Mean of the four clean ratios = 3.224/4 = **0.806**.

**Matched trailing-7-day windows on deaths:**
| window end | deaths/day | 7 d earlier | deaths/day | ratio |
|---|---|---|---|---|
| 08-24 (2715 − 2420) = 295 | 42.1 | 08-17 (2420 − 2061) = 359 | 51.3 | 0.821 |
| 08-25 (2755 − 2476) = 279 | 39.9 | 08-18 (2476 − 2128) = 348 | 49.7 | 0.803 |
| 08-26 (2786 − 2516) = 270 | 38.6 | 08-19 (2516 − 2184) = 332 | 47.4 | 0.814 |
| 08-27 (2824 − 2557) = 267 | 38.1 | 08-20 (2557 − 2214) = 343 | 49.0 | 0.778 |
| 08-28 (2862 − 2606) = 256 | 36.6 | 08-21 (2606 − 2272) = 334 | 47.7 | 0.767 |
| 08-29 (2911 − 2642) = 269 | 38.4 | 08-22 (2642 − 2325) = 317 | 45.3 | 0.848 |

Mean = 4.831/6 = **0.805** — essentially identical to cases. ⇒ **The booked series has fallen ~19.5% week-over-week on both metrics**, deepening last week's −5% to −9%.

**Publication cadence inside the cohort week 08-24…08-30.** All 7 dates have a row. Usable **cases** values: 08-24 ✓, 08-25 ✓, 08-26 ✓, 08-27 ✗, 08-28 ✓, 08-29 ✗, **08-30 ✓** ⇒ 5/7 = 71%, **but including the final day**, which is what matters for a cumulative series. Usable **deaths**: 08-24…08-29 all ✓ (two by slot-correction), 08-30 ✗ ⇒ **6/7 = 86%**. Defect rate 3/7 = **43%** (was 57%). And the mirror is `downloaded_this_run: true` for the four core indicators after two stale runs.

### 3.2 Twenty-one days without a dump — the prior's +1 call missed

Daily increments over the cohort window (§1.1 corrections applied):

| date | Δ cases | Δ deaths |
|---|---|---|
| 08-22 | +56 | +36 |
| 08-23 | — | +38 |
| 08-24 | +142 over 2 d = 71/d | +35 |
| 08-25 | +57 | +40 |
| 08-26 | +81 | +31 |
| 08-27 | +151 over 2 d = 75.5/d | +38 |
| 08-28 | (as above) | +38 |
| 08-29 | +155 over 2 d = 77.5/d | +49 |
| 08-30 | (as above) | — |

Largest single-day case step since 08-09 is **+103** (08-18) against a 73.6/day week mean; largest death step **+56** (08-18). Nothing remotely like the 07-22 (+369 / +236) or 08-09 (+172 / +95) batches. ⇒ **No reconciliation dump has occurred since 2026-08-09**; at the anchor 08-30, **21 days** have elapsed.

**Dump inventory (unchanged in composition).** Elevated joint case+death steps: 05-28/29, 06-29/30, 07-06, 07-22, 08-09 ⇒ gaps **32, 7, 16, 18** days; mean 18.25 d. The prior conditioned on "no dump in 13 days", got a median due date of **08-27, inside horizon +1**, and on that basis *reduced* its +1 shave. **No dump arrived.** That is a clean scoring miss of the dump-spacing heuristic.

**Re-conditioning on "no dump within 21 days":** the only observed gap exceeding 21 days is **32** ⇒ due ≈ 08-09 + 32 = **2026-09-10**, which lands in horizon **+2** (Mon 09-07 → Sun 09-13). With one precedent this is weak, but it points the opposite way to last week: **mass moves from +1 to +2/+3 this week.** The 21-day interval is the second-longest on record and the longest since May; the offsetting consideration is that an ageing, unreleased backlog is exactly the kind that partly never surfaces, which is why the residual goes **up** rather than down (§3.6).

**Measured dump properties, carried forward unchanged** (re-derived in the 08-25 and 08-18 runs from this same file): 07-22 excess ≈ **296 cases / 199 deaths** (batch lethality 0.672; depth 11.7% of cases vs 19.3% of deaths = **1.65×**); 08-09 excess ≈ **91 cases / 51 deaths** (lethality 0.564; depth 2.16% vs 2.68% = **1.24×**). Both lethalities exceed the cumulative CFR (**0.481** now) ⇒ backlog is persistently enriched in fatal / post-mortem-confirmed cases ⇒ **death backfill runs deeper than case backfill**.

### 3.3 Right-truncation / backlog depth at the anchor

- **Suspect stock in isolation still rising, but the rise has almost stopped.** Values in the cohort week: 792 (08-24), 770 (08-25), 843 (08-26), **896 (08-28, series maximum)**. Week means: w/e 08-16 = (716+570+730)/3 = **672.0**; w/e 08-23 = (782+837+737+808)/4 = 3164/4 = **791.0**; w/e 08-30 = (792+770+843+896)/4 = 3301/4 = **825.25** ⇒ **+4.33%** on the previous week, against **+17.7%** the week before.
- **Clearance rate (confirmations/day ÷ isolation stock) still falling, but decelerating.**
  - w/e 08-16: 91.4 / 672.0 = **0.1360**/day
  - w/e 08-23: 80.6 / 791.0 = **0.1019**/day
  - w/e 08-30: 73.6 / 825.25 = **0.0892**/day
  ⇒ **−12.5%** this week, after **−25.1%** last week. (The prior computed w/e 08-23 as 0.1113 from a 5-day partial; the completed week gives 0.1019, so the prior's own base was ~9% optimistic.)
- **Implied residence time (stock ÷ confirmation throughput) up 14.3%.** 791.0/80.6 = **9.81 d** → 825.25/73.6 = **11.21 d** ⇒ **+14.3%**, after +33.5% the week before. (An upper bound on true residence, since discharges also include discards; used only as a ratio.)
- **Outcome ascertainment has stabilised.** `national_cumulative_recovered_cases`: 1040 (08-15) → 1200 (08-22) = 160/7 = **22.86/day**; 1200 (08-22) → 1366 (08-29) = 166/7 = **23.71/day** ⇒ **+3.7%**, ending last week's −24.4% collapse. Both endpoint pairs are clean (mirror at 08-15 and 08-22; N°107 at 08-29).
- **Inflow arithmetic now agrees with the booked series, unlike last week.** inflow ≈ Δstock/day + outflow. This week: (825.25 − 791.0)/7 = **+4.89/day** plus confirmations 73.6 ⇒ ≈ **78.5/day + discards**. Last week: (791.0 − 672.0)/7 = **+17.0/day** plus 80.6 ⇒ ≈ **97.6/day + discards**. Ignoring discards the inflow ratio is **0.804**; if discards run at ~1× confirmations and scale with stock, the ratio softens to ≈ **0.90**. Either way the queue no longer contradicts the booked series (last week it said 1.13 against a booked 0.94).
- **The queue evidence has gone darker still.** `national_suspected_cases_under_investigation` has no value after **08-05 (14673)**; the mirror's `latest_date` is **08-04 (13393)**; `national_cumulative_suspected_cases` likewise stops at **08-04 (270)**. Both are now **25–26 days stale** at the anchor (was 17–18). All three suspect-channel files are `downloaded_this_run: false` for a third consecutive run — the core channel healed, the queue channel did not.
- **Death-reporting channel still the weaker one.** `national_cumulative_suspected_deaths` has had **no value since 2026-07-11 (91)** — now **50 days** dark — and the deaths cell was again the one lost on 08-30 (and permanently on 08-16, still missing after a mirror refresh).
- **Cohort maturation in the crude CFR has nearly flattened.** 2642/5514 = 0.479144 (08-22) → 2862/5945 = **0.481413** (08-28).
  - 08-22 → 08-28 (6 d): 0.481413/0.479144 = 1.0047355; ln = 0.00472434; /6 = 0.00078739 ⇒ **+0.0787%/day**.
  - Prior weeks: **+0.463%/day** (08-08→08-15), **+0.257%/day** (08-15→08-21). ⇒ The climb has fallen by another ~69%.
- **Incremental (booked) CFR converging on the cumulative.** 08-22 → 08-28: deaths 220 / cases 431 = **0.5104**, against a cumulative **0.4814** ⇒ ratio **1.060**, versus 1.12 last week and 1.19 the week before. Bookings remain death-enriched, but markedly less so — the clearest in-repo signal yet that the *death* backlog is draining relative to the case backlog.
- **Pending-outcome reservoir.** cases − deaths − recovered: 5514 − 2642 − 1200 = **1672** (08-22) → 5945 − 2862 − 1327 = **1756** (08-28), i.e. **+84 in 6 days (+14.0/day**, vs +14.2/day last week); as a share of cases 30.32% → **29.54%** (still falling; 34.8% → 31.9% → 30.7% → 29.5% over four weeks).

### 3.4 Resolving the trend — `r` falls to ~0.86

| Reading | Supporting evidence | Against |
|---|---|---|
| **Genuine decline** (r ≈ 0.80–0.85) | four matched trailing-7-day case ratios averaging **0.806**; six matched death ratios averaging **0.805**; Sunday-grid 515/564 = **0.913**; implied suspect inflow ratio **0.804**; crude-CFR climb flattened to +0.079%/day; incremental CFR ratio 1.19 → 1.12 → **1.06**; pending-outcome share still falling | most of these are outputs of the same clerical pipeline, which independently slowed again (clearance −12.5%) |
| **Flat-to-mild-decline masked by a lengthening delay** (r ≈ 0.90–0.97) | residence time rose **+14.3%**, i.e. E[d] rose ≈ **0.72 d** (§3.5); a one-off stretch of the delay curve costs roughly F(∞) × I × ΔE ≈ 1 × 80 × 0.72 ≈ **58 cases**, ≈ **10.3%** of a 564-case week, purely as an artefact; isolation stock still at a series maximum (896 on 08-28); with discards ~1× confirmations the inflow ratio softens to ≈0.90 | the same stretch happened last week (ΔE ≈ 0.65 d), so the deficits largely **cancel in a week-over-week ratio** — the artefact cannot explain the whole 19.5% |

Booked and queue evidence now **agree** at ≈0.80–0.81; the delay-stretch correction argues the underlying figure is a little milder. Last week I split the difference between disagreeing blocks and landed on 1.02 when the realised value was ≈0.86, i.e. **the booked block was the better guide and I under-weighted it**. Applying that lesson, I take **`r` = 0.86/week central**, 90% range **0.72–1.02** — shaded above the raw 0.806 for the delay-stretch artefact, but not far above it.

Daily factor g = 0.86^(1/7) = exp(−0.150823/7) = exp(−0.0215461) = **0.978684**.

### 3.5 Daily reporting curve F(d) for DRC cases, and its validation

Let F(d) = P(an occurrence is booked in a SitRep within d days). Last week's curve had median **4.6 d**, asymptote **0.962**, E[d] = 5.86 d. I scale the median by the measured residence-time increase, **11.21/9.81 = 1.143** ⇒ 4.6 × 1.143 = 5.26, and adopt **median 5.2 days** (a touch below the full scaling, because the clearance deterioration halved, recovered throughput turned +3.7%, and the mirror channel healed). Asymptote **0.960** (residual 0.040 vs 0.038): down slightly because 21 days have passed with no backlog release while the suspect stock sits at a series maximum and the queue channel is 25–26 days stale; held from falling further because the mirror **recovered** a value previously declared lost, no republication event has occurred in five weeks, and the pending-outcome share keeps falling.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .068 | .148 | .258 | .372 | .482 | .575 |

continuing .655 .722 .775 .815 .845 .868 .885 (d = 7…13); .899 .910 .919 .926 .932 .937 .941 (14…20); .944 .947 .949 .951 .952 .953 .954 (21…27); .955 .956 .956 .957 .957 .958 .958 (28…34); asymptote 0.960.

Median: F(5) = .482, F(6) = .575 ⇒ 5 + (0.500 − 0.482)/(0.575 − 0.482) = 5 + 0.018/0.093 = **5.19 ≈ 5.2 days**. Mean lag conditional on ever being reported, E[d] = Σ_{d=0}^{34}(1 − F(d)/0.960) = 4.99479 + 1.20313 + 0.26667 + 0.07292 + 0.02397 = 6.56148, plus a ~0.02 tail ⇒ **6.58 days** (last week 5.86 d, **+12.3%**, consistent with the +14.3% residence rise).

**Growth weights.** Cohort days 08-24 (i = 0) … 08-30 (i = 6), w_i = g^i with g = 0.978684:
w = 1.000000, 0.978684, 0.957822, 0.937406, 0.917425, 0.897872, 0.878735; **Σw = 6.567944**.

**On-time fraction at the anchor — Branch A (08-30 cases = 6100, ages 6…0):**
.575(1.000000) + .482(0.978684) + .372(0.957822) + .258(0.937406) + .148(0.917425) + .068(0.897872) + .022(0.878735)
= 0.575000 + 0.471726 + 0.356310 + 0.241851 + 0.135779 + 0.061055 + 0.019332 = **1.861053**; / 6.567944 = **0.28336**
⇒ `unreported_this_week` = 1 − 0.283 = **0.717**.

**Branch B (6100 is not a case value; last usable is 08-28, ages 4…0, F = 0 on 08-29/08-30):**
.372(1.000000) + .258(0.978684) + .148(0.957822) + .068(0.937406) + .022(0.917425)
= 0.372000 + 0.252500 + 0.141758 + 0.063744 + 0.020183 = **0.850185**; / 6.567944 = **0.12945** ⇒ **0.871**.

**Branch weights 0.75 A / 0.25 B.** For A: 6100 is the *only* assignment consistent with monotonicity of all three cumulatives; the implied +155 over 2 days (77.5/day) sits inside the recent 69.6–78.7/day trailing range; and the identical "recovered-slot holds cases" defect was already observed on **08-21 (5458)** and later validated by the mirror bracket 5375 < 5458 < 5514. For B: 6100 is a suspiciously round number, its companion "39" is demonstrably junk, and the mirror stops at 08-28 so 6100 has no independent cross-check. Last week's lesson — the "value exists" branch (B then) turned out right and I had weighted it only 0.40 — argues for the higher weight now.

**`unreported_this_week` = 0.75 × 0.717 + 0.25 × 0.871 = 0.53775 + 0.21775 = 0.7555 ⇒ 0.755.**

*Decomposition of the change from last week's 0.821:*
- **anchor improvement** (prior median-4.6 curve, but 7/7 coverage instead of last week's 5/6-day blend): numerator .635 + .545(0.978684) + .435(0.957822) + .310(0.937406) + .182(0.917425) + .085(0.897872) + .028(0.878735) = 2.143527; /6.567944 = 0.32636 ⇒ 0.674 ⇒ **−0.147**
- **curve slowdown** (median 4.6 → 5.2 d): 0.674 → **0.717** ⇒ **+0.043**
- **branch-B measurement weight** (0.25 on 6100 being junk): 0.717 → **0.755** ⇒ **+0.038**
Net **−0.066**. Unlike last week, the dominant term is a genuine improvement in observation coverage, not a pipeline defect.

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4 — these do **not** depend on the anchor branch):
- **+1** (F = .885 .868 .845 .815 .775 .722 .655): 0.885000 + 0.849498 + 0.809360 + 0.763986 + 0.711004 + 0.648264 + 0.575571 = **5.242683**; /6.567944 = **0.79822** ⇒ still **0.2018**
- **+2** (.941 .937 .932 .926 .919 .910 .899): 0.941000 + 0.917027 + 0.892690 + 0.868038 + 0.843114 + 0.817064 + 0.789983 = **6.068916**; /6.567944 = **0.92401** ⇒ still **0.0760**
- **+3** (.954 .953 .952 .951 .949 .947 .944): 0.954000 + 0.932686 + 0.911846 + 0.891473 + 0.870636 + 0.850285 + 0.829526 = **6.240452**; /6.567944 = **0.95015** ⇒ still **0.0499**
- **+4** (.958 .958 .957 .957 .956 .956 .955): 0.958000 + 0.937579 + 0.916636 + 0.897097 + 0.877058 + 0.858366 + 0.839192 = **6.283928**; /6.567944 = **0.95677** ⇒ still **0.0432**

Pure-curve increments on the branch-A basis (h0 = 0.717): +1 = 0.5152, +2 = 0.1258, +3 = 0.0261, +4 = 0.0067, residual 0.0432 (sum 0.6738 + 0.0432 = 0.717 ✓). The branch-B measurement mass of **0.038** is assigned entirely to **+1**, because the one measured extraction-loss recovery in this repo (08-22 cases, §1.1) took exactly **7 days** ⇒ raw +1 = **0.553**.

**Validation — decompose the observed 515.**
With a declining epidemic, booked(W) ≈ F(∞) · I(W) · g^(−E[d]); g^(−6.58) = exp(6.58 × 0.0215461) = exp(0.141773) = **1.15232**, so booked = 0.960 × 1.15232 × I(W) = **1.10623 × I(W)**.
- *Current week:* booked 515 ⇒ true cohort ≈ 515/1.10623 = **466**.
- *Previous week:* booked 564 ⇒ true ≈ 564/1.10623 = **510**; propagating by r = 0.86 gives 510 × 0.86 = **439** for w/e 08-30.
The 466 (direct) vs 439 (propagated) gap is 6%; I adopt **≈ 455 true cases** in 08-24…08-30 (roughly 380–540 across r ∈ [0.72, 1.02] and curve variation).
*Trickle check:* on-time-in-report from the current cohort = (1 − 0.755) × 455 = 0.245 × 455 = **111** cases, so of the **515** booked in 08-24…08-30, ≈ **404 (78.4%) were late reports for earlier cohorts** = **57.7/day** of trickle backfill, against last week's **63.4/day** and the week before's 61.3/day ⇒ ratio **0.910**. That is coherent: total bookings fell 8.7% on the Sunday grid while clearance per unit of queue fell 12.5%, so the catch-up stream should fall a little less than throughput. This coincidence is not forced and is my main internal check.
*Scoring last week's cohort estimate:* the 08-25 run put the true w/e 08-23 cohort at **670**; the completed-week re-estimate is **510** (**−24%**), driven entirely by r falling 1.02 → 0.86 and by the week booking 564 rather than the expected 611.

### 3.6 From F to the reported quantities — DRC cases

Two adjustments to the raw profile (0.553 / 0.126 / 0.026 / 0.007, residual 0.043), each with its cited evidence:

1. **Shave the +1 arrival** from 0.553 to **0.500** (−0.053). *For shaving:* the prior explicitly forecast a reconciliation dump inside +1 (due 08-27) and **it did not arrive**; conditioning now on 21 dumpless days leaves only the 32-day precedent, putting the central due date at **≈ 09-10, inside +2**; clearance fell a further 12.5% and residence rose 14.3%, which is exactly the mechanism that pushes arrivals from +1 into +2; curve-based +1 values have over-predicted in every prior run. *Against shaving harder:* the one measured extraction-loss recovery (08-22 cases) took **7 days**, i.e. +1, and the mirror refreshed this run, so the measurement component of the gap really does clear fast.
2. **Load the freed mass onto +2/+3** (+2 0.126 → **0.165**, +3 0.026 → **0.037**, +4 0.007 → **0.012**), and set the **residual to 0.041** (curve 0.0432). *Above last week's 0.035:* 21 days of unreleased, ageing backlog with the suspect stock at a series maximum (896) and both queue channels 25–26 days stale; the suspected-deaths channel 50 days dark. *Not higher:* the mirror demonstrably **recovers** lost values, `outdated_INSP_reports.csv` is unchanged for a **fifth** week (no republication event), the pending-outcome share keeps falling (30.3% → 29.5%), and the incremental CFR converged to 1.06× the cumulative.

| quantity | +1 (09-06) | +2 (09-13) | +3 (09-20) | +4 (09-27) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.500** | **0.165** | **0.037** | **0.012** |
| `still_unreported_fraction` (cumulative) | **0.255** | **0.090** | **0.053** | **0.041** |

Coherence: 0.500 + 0.165 + 0.037 + 0.012 = 0.714; 0.714 + 0.041 = **0.755** = `unreported_this_week` ✓. Cumulative: 0.755 − 0.500 = 0.255; − 0.165 = 0.090; − 0.037 = 0.053; − 0.012 = 0.041 ✓ (non-increasing ✓).

**Intervals on the headline** come from re-running the §3.5 growth-weighted anchor arithmetic on steeper/flatter curves in **both** branches and blending 75/25:
- median lag **3.2 d** (F(0…6) ≈ .045 .125 .255 .410 .545 .650 .735): branch A numerator = 0.735000 + 0.636145 + 0.522013 + 0.384336 + 0.233943 + 0.112234 + 0.039543 = 2.663214 ⇒ /6.567944 = 0.40549 ⇒ 0.595; branch B = 0.545000 + 0.401260 + 0.244245 + 0.117176 + 0.041284 = 1.348965 ⇒ 0.20539 ⇒ 0.795; blend ⇒ **0.645**
- median lag **8.5 d** (F(0…6) ≈ .010 .034 .080 .142 .212 .285 .355): branch A = 0.355000 + 0.278925 + 0.203058 + 0.133112 + 0.073394 + 0.030528 + 0.008787 = 1.082804 ⇒ 0.16487 ⇒ 0.835; branch B = 0.212000 + 0.138973 + 0.076626 + 0.031872 + 0.009174 = 0.468645 ⇒ 0.07135 ⇒ 0.929; blend ⇒ **0.859**
- interior anchors for the 50% band: median 4.2 d ⇒ blend 0.705; median 6.6 d ⇒ blend 0.815; interpolating to a 4.5 d / 6.1 d quartile range ⇒ **0.720 / 0.794**

⇒ 90% **[0.645, 0.858]**, 50% **[0.720, 0.794]**. The band is **wider than last week's [0.730, 0.905]** for a real reason: with the anchor sitting on the week-ending day, the headline is dominated by the *fast* part of F(d) (F(0), F(1), F(2)), which is precisely the least-observed part of the curve. The +1 interval stays wide (90% [0.300, 0.700]) because the overdue dump's arrival week is now a one-observation conditional, and the +2 interval is right-skewed (90% hi 0.340) because that batch most likely lands there.

**Note on non-revision.** With the 08-06 artefact excluded and the §1.1 slot corrections applied, cases, deaths and recovered are **monotone non-decreasing over every used row** (cases 8 → 6100, deaths 4 → 2911, recovered 1 → 1366). INSP never revises a published confirmed cumulative *down*; all correction arrives as forward additions — which is why the whole backfill is modelled as late arrivals rather than as revisions. The *non-confirmed* fields behave differently (`national_cumulative_suspected_cases` is non-monotone, `national_suspected_cases_under_investigation` swings ±~1000 day-to-day), so those are used only as inflow/queue rates, never as counts.

### 3.7 DRC deaths

Same construction with a slower curve F_d (median **7.0 days**, versus 5.2 d for cases). The general slowdown (+14.3% residence) would give 6.7 × 1.143 = 7.66 d; I stop at **7.0** because the death-specific evidence now points toward convergence: the incremental CFR ratio to the cumulative fell **1.19 → 1.12 → 1.060**, and the crude-CFR climb flattened from +0.463 → +0.257 → **+0.0787%/day**. So the case–death curve gap narrows from 2.1 d to **1.8 d**. Against faster convergence: `national_cumulative_suspected_deaths` unpublished for **50 days**; the deaths cell was again the one lost (08-30) and is **permanently** absent on 08-16 even after a mirror refresh; batch lethality 0.564 (08-09) and 0.672 (07-22) against a cumulative 0.481; **1756** confirmed cases with no recorded outcome at 08-28. Asymptote **0.928** (was 0.930).

F_d: .016 .050 .112 .192 .278 .362 .436 (d = 0…6); .503 .565 .620 .668 .710 .746 .777 (7…13); .803 .824 .842 .857 .869 .879 .887 (14…20); .894 .900 .905 .909 .912 .915 .917 (21…27); .919 .921 .922 .923 .924 .925 .926 (28…34). Median = 6 + (0.500 − 0.436)/(0.503 − 0.436) = 6 + 0.955 = **6.96 ≈ 7.0 d**; E_d[d] = Σ(1 − F_d/0.928) = 5.441810 + 2.054988 + 0.576509 + 0.155171 + 0.038793 = 8.267271, plus ~0.02 tail ⇒ **8.29 days** (last week 8.04 d).

**Branch D-A — deaths not available on 08-30** (ages 5…0 for 08-24…08-29, F = 0 on 08-30):
.362(1.000000) + .278(0.978684) + .192(0.957822) + .112(0.937406) + .050(0.917425) + .016(0.897872) + 0
= 0.362000 + 0.272074 + 0.183902 + 0.104989 + 0.045871 + 0.014366 = **0.983202**; /6.567944 = **0.14970** ⇒ **0.850**

**Branch D-B — SitRep N°108 did print a deaths figure, we merely failed to extract it** (ages 6…0):
.436(1.000000) + .362(0.978684) + .278(0.957822) + .192(0.937406) + .112(0.917425) + .050(0.897872) + .016(0.878735)
= 0.436000 + 0.354284 + 0.266275 + 0.179982 + 0.102752 + 0.044894 + 0.014060 = **1.398247**; /6.567944 = **0.21289** ⇒ **0.787**

Weights **0.75 D-A / 0.25 D-B**. Lower than the cases branch weight in the corresponding direction because, unlike cases, **no deaths number is recoverable at all** for 08-30, and there is a direct in-repo precedent for INSP genuinely omitting the deaths cell (**08-16**, still absent after a mirror refresh). The 25% acknowledges that N°108's extractor found only 2 of 7 grid indicators and mislabelled both, and that "39" would be an unremarkable daily-deaths increment (2911 + 39 = 2950).

**`unreported_this_week` = 0.75 × 0.850 + 0.25 × 0.787 = 0.6375 + 0.19675 = 0.83425 ⇒ 0.834.**

Cumulatives (anchor-independent):
- **+1** (F_d = .777 .746 .710 .668 .620 .565 .503): 0.777000 + 0.730098 + 0.680054 + 0.626187 + 0.568804 + 0.507298 + 0.442004 = **4.331445**; /6.567944 = **0.65948** ⇒ still **0.3405**
- **+2** (.887 .879 .869 .857 .842 .824 .803): 0.887000 + 0.860263 + 0.832347 + 0.803357 + 0.772472 + 0.739847 + 0.705624 = **5.600910**; /6.567944 = **0.85276** ⇒ still **0.1472**
- **+3** (.917 .915 .912 .909 .905 .900 .894): 0.917000 + 0.895496 + 0.873534 + 0.852102 + 0.830270 + 0.808085 + 0.785589 = **5.962076**; /6.567944 = **0.90775** ⇒ still **0.0923**
- **+4** (.926 .925 .924 .923 .922 .921 .919): 0.926000 + 0.905283 + 0.885028 + 0.865226 + 0.845866 + 0.826940 + 0.807557 = **6.061900**; /6.567944 = **0.92295** ⇒ still **0.0771**

Pure-curve increments on the D-A basis (h0 = 0.850): +1 = 0.5095, +2 = 0.1933, +3 = 0.0549, +4 = 0.0152, residual 0.0771. The D-B measurement weight lowers h0 by 0.016, taken off **+1** (that value, if printed, was already in the week's own report) ⇒ raw +1 = **0.4935**.

Adjusted exactly as in §3.6 (shave +1 by 0.053 because the overdue dump's conditional due date is ≈09-10, in +2, and death backfill is the more batch-driven channel; load +2/+3), with the **residual set to 0.066** so that the deaths:cases residual ratio is 0.066/0.041 = **1.61×** — down from last week's 1.71×, sitting just under the 07-22 dump's directly measured **1.65×** depth ratio and above the 08-09 dump's **1.24×**, and narrowed because the incremental CFR converged to **1.06×** the cumulative and the CFR climb flattened to +0.0787%/day. Held above 1.24× because the suspected-deaths channel is 50 days dark and the deaths cell is the one the extractor keeps losing.

| quantity | +1 (09-06) | +2 (09-13) | +3 (09-20) | +4 (09-27) |
|---|---|---|---|---|
| `late_report_fraction` | **0.440** | **0.236** | **0.070** | **0.022** |
| `still_unreported_fraction` | **0.394** | **0.158** | **0.088** | **0.066** |

Coherence: 0.440 + 0.236 + 0.070 + 0.022 = 0.768; + 0.066 = **0.834** ✓; cumulative 0.834 − 0.440 = 0.394 → 0.158 → 0.088 → 0.066 ✓.

Headline interval: the **case** curve (median 5.2 d) applied to deaths ⇒ D-A numerator 0.482000 + 0.364070 + 0.247118 + 0.138736 + 0.062385 + 0.019753 = 1.314062 ⇒ /6.567944 = 0.20007 ⇒ 0.800, D-B ⇒ 0.717, blend **0.779**; a **median-10.5-day** curve (F_d(0…6) ≈ .007 .023 .055 .098 .148 .202 .258) ⇒ D-A numerator 0.202000 + 0.144845 + 0.093867 + 0.051557 + 0.021101 + 0.006285 = 0.519655 ⇒ 0.07912 ⇒ 0.921, D-B = 0.766578 ⇒ 0.11672 ⇒ 0.883, blend **0.912**. ⇒ 90% **[0.779, 0.912]**, 50% **[0.806, 0.864]**.

Deaths sit **0.079 above cases** at horizon 0 (0.834 vs 0.755) — a wider gap than last week's 0.028 and closer to the 08-18 run's 0.084 — because cases regained a 7th observable cohort day while deaths kept 6, and because the death curve remains 1.8 d slower. The residual ratio is **1.61×**, its narrowest yet.

---

## 4. Uganda — truncation and delay-shape evidence

**Nothing new arrived this week except the freeze getting longer, and that is itself the evidence.** `dashboard_as_of_date` is still **2026-07-28**; `dashboard_updated_relative` moved 28 → "**Updated 35 days ago**", and 07-28 + 35 = **2026-09-01** = forecast_date exactly, so this run's scrape *did* execute today and found the headline as-of date unchanged. `numerical_data_uganda_cases.csv` still ends 07-28 with **66 rows**; the snapshot CSV still has exactly two rows with `total_persons_tested` 2482 (07-21) / 3525 (07-28) — **the +1043 revision recorded last week has not been followed by another**. The freeze is now **35 days** long, against a series that had essentially no gaps from 2026-06-11 to 2026-07-28 (66 rows over the 75 days 05-15 → 07-28 ⇒ only 9 missing days).

**This scores last week's Uganda profile as a miss in the same direction as DRC's dump call.** The 08-25 run put `late_report_+1` at **0.640**, i.e. it assigned 64% of the missing cohort to a refresh landing in the week 08-24…08-30. No refresh landed. Combined with the one measured revision lag of **28 days**, the evidence now says Uganda's dashboard refreshes on a multi-week, irregular cadence, so I flatten and delay the profile again.

**Hard structural floor from day-coverage.** Anchor 07-28 vs cohort week 08-24 → 08-30: **all seven cohort days lie after the anchor**, by **27 to 33 days** (last week 20–26). So **0/7 are observable** and the literal value of `unreported_this_week` is **1.000**. Because the brief requires avoiding the 1.00 extreme — and because a dashboard refresh could still deliver the whole cohort week at once — I adopt **0.988** for cases, 90% **[0.940, 0.998]**, 50% **[0.974, 0.995]**, a small increase on last week's 0.985 to reflect the wider gap. **Read this as "essentially all of it, by construction", not as a fitted estimate.**

**Ascertainment itself is strong, which is why the backfill would be near-complete and the residual small** (all as-of the 07-21/07-28 panel): `total_persons_tested` **3525** for 20 cases = **176.3 tests per confirmed case**; `alerts_verified` 594 / `total_alerts` 604 = **98.34%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%**; `travellers_screened` 5465 ⇒ active point-of-entry detection, consistent with 15 of 20 cases caught as importations. (`inbound` 2105 + `outbound` 1714 = 3819 ≠ 5465, so `travellers_screened` must include other categories; I use only the headline 5465.) The freeze is therefore an interruption in an otherwise reliable system, and nearly all of the 0.988 is *recoverable publication lag*.

**Reprofiling on 35 dumpless days plus the one measured 28-day revision lag** — mass moves further from +1 into +2/+3 relative to last week:

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.988 | 0.520 | 0.290 | 0.105 | 0.038 | 0.468 | 0.178 | 0.073 | **0.035** |
| deaths | 0.991 | 0.495 | 0.298 | 0.110 | 0.043 | 0.496 | 0.198 | 0.088 | **0.045** |

(Last week: cases 0.640 / 0.235 / 0.062 / 0.020, residual 0.028; deaths 0.605 / 0.255 / 0.068 / 0.024, residual 0.036.)

Coherence: cases 0.520 + 0.290 + 0.105 + 0.038 = 0.953, + 0.035 = **0.988** ✓ (0.988 − 0.520 = 0.468 → 0.178 → 0.073 → 0.035 ✓). Deaths 0.495 + 0.298 + 0.110 + 0.043 = 0.946, + 0.045 = **0.991** ✓ (0.991 − 0.495 = 0.496 → 0.198 → 0.088 → 0.045 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution, and a death must be preceded by a case confirmation); the deaths:cases residual ratio 0.045/0.035 = **1.29×** is deliberately much smaller than DRC's 1.61× because Uganda's gap is publication lag, not investigative backlog. With `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline in Uganda at all**.

**Read the Uganda column with its caveat:** the headline 0.988 is almost entirely *recoverable publication lag* (residual at +4 only 0.035), the opposite composition to DRC's, where a much lower headline (0.755) carries a residual of comparable size (0.041) built out of genuine investigative backlog, an overdue reconciliation batch and a lengthening lab pipeline.

---

## 5. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 08-24…08-30 ≈ **455** (§3.5; direct route 466, propagated route 439; ~380–540 across r ∈ [0.72, 1.02]). Applying the adopted profile: ≈ 0.245 × 455 = **111** already captured in the week's own reports; **≈ 228** arriving as late reports in week +1 (by 09-06); ≈ **75** at +2; ≈ **17** at +3; ≈ **5** at +4; **≈ 19 still missing at +4**. (111 + 228 + 75 + 17 + 5 + 19 = 455 ✓)
Cross-check: 111 on-time out of the **515** booked in 08-24…08-30 leaves **404** of backfill for earlier cohorts = **57.7/day**, against last week's 63.4/day and the week before's 61.3/day ✓ (§3.5).

**DRC deaths.** Booked in 08-24…08-29 = 2911 − 2680 = **231** over 6 days = 38.5/day; full-week booked ≈ **269** (equal to the clean trailing 08-22→08-29 window). With F_d(∞) = 0.928 and E_d = 8.29 d, g^(−8.29) = exp(8.29 × 0.0215461) = exp(0.178617) = 1.195561 ⇒ booked = 0.928 × 1.195561 = **1.10948 × I_d(W)** ⇒ direct-route true cohort ≈ 269/1.10948 = **242**. Propagated route: previous week booked 307 ⇒ true ≈ 307/1.10948 = 277, × 0.86 = **238**. The two routes agree to 2%; I adopt **≈ 240**. Then ≈ 0.166 × 240 = **40** captured at anchor; **≈ 106** at +1; ≈ **57** at +2; ≈ **17** at +3; ≈ **5** at +4; **≈ 16 still missing at +4**. (40 + 106 + 57 + 17 + 5 + 16 = 241 ≈ 240 ✓)
Internal check: implied true death:case ratio 240/455 = **0.527**, against the observed incremental 220/431 = 0.510, the cumulative 0.481, and the two dumps' 0.672 / 0.564. It sits just above the printed increment, as it must when the death curve is slower than the case curve, and it is **materially more plausible than last week's implied 0.585** — the two routes now agree to 2% for deaths (346 vs 406 last week) as well as 6% for cases.

**Uganda.** `new_confirmed_cases` = 0 on all 37 days 06-22 → 07-28, last case 06-21 (**70 days** before the cohort week end 08-30 = 3.3 full 21-day follow-up periods), all 20 cases resolved, 0 admissions, 0 active contacts, 176.3 tests per confirmed case ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements — useful for interpreting any single case that does appear — not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **The entire DRC cases headline pivots on one slot-corrected number, 6100.** If 6100 is genuinely the 08-30 cumulative case count, the cohort week is fully covered and the headline is **0.717**; if it is junk (like its companion "39"), the last usable value is 08-28 and the headline is **0.871**. That is a 0.154 spread, priced at 75/25, and it is the single largest sensitivity in this file — a **measurement** uncertainty, not a delay uncertainty. It is also why lo90 sits at 0.645 and hi90 at 0.858.
2. **The column-slot defect persists, though it has improved.** 3 of 7 cohort rows are mis-parsed (08-27, 08-29, 08-30) against 4 of 7 last week, and 08-30 additionally produced a junk value. Monotonicity, bracketed by the clean mirror value at 08-28, forces each correction, and the corrected series interleave the mirror exactly — so I am confident in the *deaths* reconstruction for 08-27 and 08-29. The genuinely irrecoverable losses are the 08-30 deaths cell and the 08-16 deaths cell (the latter now permanent).
3. **The trend reversed again, and I have now been wrong in both directions.** Last week I set r = 1.02 against a booked reading of 0.94; the realised value was ≈0.81. This week both evidence blocks agree at ≈0.80–0.81, and I set r = 0.86 only after crediting the delay-stretch artefact (~10% of a week, §3.4). If the artefact correction is too generous, the implied cohort (455) is a few percent too high; if the decline is real and accelerating, every implied count is too high by more.
4. **Part of the observed 19.5% booked decline is mechanical.** A delay curve whose mean lengthens by 0.72 days over one week mechanically withholds ≈ F(∞) × I × ΔE ≈ 58 cases ≈ 10.3% of a 564-case week. I argued the same stretch happened last week so the deficits largely cancel in the ratio — but the stretches are estimated from the isolation-stock/throughput proxy, not measured, so this cancellation is an assumption.
5. **The dump-spacing heuristic just failed a clean out-of-sample test.** The prior predicted a reconciliation batch inside 08-24…08-30 (central due date 08-27) and none arrived. Re-conditioning on 21 dumpless days leaves a **single** precedent (the 32-day gap) pointing at ≈09-10, in +2. One observation is one observation. If the batch instead lands early in +1, `late_report_+1` (0.500) is too low and `+2` (0.165) too high; if it slips past +2, the reverse. This drives the wide 90% [0.300, 0.700] on `late_report_+1` and the right-skewed [0.062, 0.340] on `+2`.
6. **The investigation-queue evidence has now been dark for three weeks running.** `national_suspected_cases_under_investigation` stops at 08-05 (14673) / 08-04 (13393) and `national_cumulative_suspected_cases` at 08-04 (270) — **25–26 days stale**, all `downloaded_this_run: false` for a third run. I substituted a stock/throughput clearance proxy and an inflow bound, both built from `isolation` (4 points this week: 792, 770, 843, 896). If the investigation queue has resumed growing faster than the isolation stock suggests, the residual (cases 0.041, deaths 0.066) is too low.
7. **The discard flow is unobserved, so the inflow ratio is a bound, not a measurement.** With discards ignored the inflow ratio is 0.804; with discards at ~1× confirmations and scaling with stock it softens to ≈0.90. That single unobserved quantity is the difference between "the epidemic is falling 20% a week" and "it is roughly flat and the pipeline is the constraint."
8. **The death-vs-case gap is narrowing on three independent measures and I have only partly followed it.** Incremental CFR ratio 1.19 → 1.12 → **1.06**; CFR climb +0.463 → +0.257 → **+0.079%/day**; the 08-09 dump's depth ratio 1.24×. I still hold the residual ratio at 1.61× and the curve gap at 1.8 days, on the strength of the 50-day-dark suspected-deaths channel and the 07-22 dump's 1.65×. If convergence is real, the deaths headline (0.834) and residual (0.066) are both a little high.
9. **The onset→booking lag is still not directly measured anywhere in this repo.** No line list, no onset-date epidemic curve, no lab-turnaround field. F(d) is built from (a) the isolation stock/throughput residence ratio and its 14.3% rise, (b) the anchor's day-coverage, and (c) validation against the decomposition of the 515 bookings (§3.5). The *shape* — hence the whole +1…+4 profile — is not independently observed, only the aggregate lag scale is.
10. **Uganda is quantitatively conditional and now has 35 days of nothing.** The anchor (07-28) precedes the whole cohort week by 27–33 days, so the literal headline is 1.000 and my 0.988 is a deliberate non-extreme encoding, not a fitted value. Its profile rests on exactly one measured revision (the 2482 → 3525 tests figure, visible 28 days late) plus the accumulating evidence that no refresh has followed. If the next refresh confirms Uganda has passed its end-of-outbreak criterion (last case 06-21, **70 days** before the cohort week end), the whole Uganda block becomes moot rather than wrong.
11. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed, verified by calendar arithmetic (§2.1) and cross-checked against the Uganda metadata's "Tuesday, 28 July 2026" plus 07-28 + 35 = 2026-09-01.
12. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — DRC cases **0.041** (90% 0.012–0.110), DRC deaths **0.066** (0.020–0.152), Uganda cases **0.035** (0.010–0.115), Uganda deaths **0.045** (0.013–0.140) — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment.

---

## 7. What changed from the prior (`reasoning/2026-08-25_future-underreporting.md`)

| quantity | prior (w/e 08-23) | now (w/e 08-30) | driver, with evidence |
|---|---|---|---|
| prior's **60/40 branch weight on the 08-22 case value** | branch A 0.852 (value lost) at 60% | **revised away — the value is 5514** | The refreshed mirror (`downloaded_this_run: true`) now carries 08-22 cases = **5514**. Branch B was correct, so the prior's own-curve-consistent headline should have been **0.775**, not 0.821 (+0.046 error, entirely the weighting). Lesson applied: the "value exists" branch gets **0.75** this week. |
| **growth factor `r`** | 1.02/week (90% 0.88–1.18) | **0.86/week** (90% 0.72–1.02) | **Revised away.** Four matched trailing-7-day case ratios average **0.806**; six death ratios average **0.805**; the queue now agrees (implied inflow ratio 0.804, vs 1.13 last week). Shaded up from 0.806 only for the delay-stretch artefact (§3.4). |
| prior's **dump due 08-27, inside +1** | reduced the +1 shave on that basis | **no dump arrived; 21 dumpless days** | **Scored as a miss.** Max single-day case step since 08-09 is +103 against a 73.6/day mean. Re-conditioning on gaps >21 d leaves only {32} ⇒ due ≈ **09-10, inside +2**. Mass moves back out of +1. |
| prior's **booking-date variant** | ≈0.30 (range 0.25–0.40) | **realised 0.225**; now ≈**0.03** (0.00–0.12) for cases | **Scored, and outside the range on the low side.** 1 − 437/564 = 0.225; the miss is a growth miss, not a truncation miss (the week booked 564, not the expected 611). The new variant is near zero because the anchor sits on the week-ending day. |
| DRC cases `unreported_this_week` | 0.821 | **0.755** | −0.066, decomposing as **−0.147** from full 7/7 cohort-day coverage (the case anchor lands on the week end for the first time), **+0.043** curve slowdown (median 4.6 → **5.2 d**, from residence **+14.3%**), **+0.038** from the 25% branch weight on 6100 being junk. Unlike last week, the dominant term is a genuine coverage gain. |
| DRC cases `late_report_+1` | 0.615 | **0.500** | Shaved by 0.053 from a raw 0.553 because the predicted +1 dump failed to arrive and the conditional now points at 09-10 (in +2); held up by the measured **7-day** recovery of the 08-22 extraction loss. |
| DRC cases `late_report_+2` | 0.135 | **0.165** | The overdue batch's central due date moved into +2, and clearance fell a further 12.5% while residence rose 14.3%. |
| DRC cases `still_unreported_+4` | 0.035 | **0.041** | Up. Against a cut: **21 days** of unreleased, ageing backlog; isolation stock at a series maximum (896); queue channel **25–26 days** stale; suspected-deaths **50 days** dark. For a cut: the mirror demonstrably recovers lost values; no republication event in **five** weeks; pending-outcome share still falling (30.3% → 29.5%). |
| DRC deaths `unreported_this_week` | 0.849 | **0.834** | Curve slowed less than proportionally (median 6.7 → **7.0 d**, not 7.66) because the incremental CFR converged to **1.06×** the cumulative and the CFR climb flattened to **+0.0787%/day**; deaths lost their 7th day (08-30) while cases gained theirs. |
| **deaths-minus-cases gap at h0** | 0.028 | **0.079** | Widened back out, again for coverage reasons: cases now have 7/7 days, deaths 6/7. The genuine delay difference (curve gap 1.8 d, profile 0.440/0.236 vs 0.500/0.165) is *smaller* than last week's, not larger. |
| DRC deaths `still_unreported_+4` | 0.060 | **0.066** | Ratio to cases cut to **1.61×** (was 1.71×) on the CFR convergence, but the absolute level rises with the cases residual. |
| DRC true cohort estimate for **w/e 08-23** | 670 cases / 375 deaths | **510 cases / 277 deaths** | A correction to the prior, not a new forecast: the completed week booked **564** cases and **307** deaths, and r fell 1.02 → 0.86. **−24% on cases.** The implied death:case ratio drops 0.585 → **0.527**, which resolves most of the prior's §6.6 discomfort. |
| DRC data-quality defect of the week | slot defects on 08-16/18/21/22, 08-22 cases lost | **slot defects on 08-23, 08-27, 08-29, 08-30; a junk value ("39"); 08-22 recovered** | Defect rate 57% → **43%**, mirror refreshed, one previously-lost value restored — but the newest row is the worst-parsed yet (one junk value plus one slot-shifted value). |
| Uganda `late_report_+1` | 0.640 | **0.520** | **Scored as a miss** — no refresh landed in 08-24…08-30. Freeze now **35 days** (`dashboard_updated_relative`; 07-28 + 35 = forecast_date exactly). Mass moves into +2 (0.235 → **0.290**) and +3 (0.062 → **0.105**). |
| Uganda `unreported_this_week` | 0.985 / 0.988 | **0.988 / 0.991** | Structural: anchor 07-28 now precedes cohort days by **27–33 days** (was 20–26). Still 0/7 days covered, literal floor 1.000; these are the intentionally non-extreme encodings. |
| Uganda `still_unreported_+4` | 0.028 / 0.036 | **0.035 / 0.045** | Nudged up with the longer freeze and the absence of a second refresh; held small because ascertainment quality is well evidenced (176.3 tests/case, 98.34% alerts verified, 98.80% contacts closed). |
| Uganda snapshot | `total_persons_tested` revised 2482 → 3525 | **unchanged at 3525** | The one measured revision has **not** been followed by another in seven days — which is the evidence for flattening the profile rather than pulling it forward. |

Newly confirmed rather than changed: the trickle-between-dumps character of DRC backfill (max single-day case step +103 since 08-09; trickle volume 61.3 → 63.4 → **57.7**/day); INSP's never-revise-down behaviour, so all correction arrives as forward additions; and the value of the isolation stock/throughput ratio as the only available proxy for the delay scale.

---

## 8. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓ (min 0.003, max 0.998)
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.500 + 0.165 + 0.037 + 0.012 = 0.714, + 0.041 = **0.755** ✓;
  DRC deaths 0.440 + 0.236 + 0.070 + 0.022 = 0.768, + 0.066 = **0.834** ✓;
  Uganda cases 0.520 + 0.290 + 0.105 + 0.038 = 0.953, + 0.035 = **0.988** ✓;
  Uganda deaths 0.495 + 0.298 + 0.110 + 0.043 = 0.946, + 0.045 = **0.991** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.255 ≥ 0.090 ≥ 0.053 ≥ 0.041 ✓; DRC deaths 0.394 ≥ 0.158 ≥ 0.088 ≥ 0.066 ✓; Uganda cases 0.468 ≥ 0.178 ≥ 0.073 ≥ 0.035 ✓; Uganda deaths 0.496 ≥ 0.198 ≥ 0.088 ≥ 0.045 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = **36 data rows** + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-08-30; +1…+4 → 2026-09-06 / 09-13 / 09-20 / **09-27**, successive Sundays, each verified by day-of-year arithmetic (§2.1) ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-08-30 / 2026-07-28) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, `data/processed/outdated_INSP_reports.csv`, `forecasts/future_underreporting/2026-08-25.csv`, or the two prior reasoning files. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence and clearance-rate arithmetic and validated against the in-repo decomposition of the current week's 515 bookings ✓
- Data-quality exclusions and corrections declared in §1.1: the **2026-08-06** row and the **"39" on 2026-08-30** excluded as parsing artefacts; **08-30 cases = 6100** taken from the `recovered` slot; **08-23 / 08-27 / 08-29 deaths = 2680 / 2824 / 2911** taken from the `cases` slot with `recovered` = 1215 / 1318 / 1366; **08-23 cases interpolated as 5585** and **08-16 deaths as 2373** for the Sunday-grid increments only; earlier corrections (08-12/13/14, 08-18, 08-21) retained unchanged ✓
