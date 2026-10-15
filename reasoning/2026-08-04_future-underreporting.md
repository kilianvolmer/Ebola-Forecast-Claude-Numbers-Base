# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-04 (Tuesday; from run context — no clock available)
**Output CSV:** `forecasts/future_underreporting/2026-08-04.csv` (36 data rows + header; 18 per country)
**Prior companion:** `reasoning/2026-07-28_future-underreporting.md` — used as a **prior to be updated, not copied**. §7 below states exactly what the new week of data forced me to change and why.

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we have now, and how fast does it fill in?" It is **not** a four-week count forecast (that is `forecasts/numbers/2026-08-04.csv`) and it is **not** the permanent undercount (`forecasts/underreporting/`). The only bridge to permanent underreporting is `still_unreported_fraction` at `+4` — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-08-02** (73 dated rows); plus `national_cumulative_recovered_cases`, `national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths`, `national_suspected_cases_in_isolation`, `national_suspected_cases_under_investigation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror. GitHub per-indicator `latest_date` = **2026-08-01**; the **2026-08-02** row comes from `insp_fallback` = **SitRep N°80 of 02-08-2026** (`post_url` `insp.cd/sitrep-n080-mve-b_02-08-2026/`) with values cases 3802 / deaths 1707 / recovered 727 / suspected 275 / in-isolation 707 / under-investigation 14466. `missing_columns: ["national_cumulative_suspected_deaths"]` for N°80 **and** for every earlier gap-fallback (N°59, 61, 68, 71). `insp_sitrep__national_cumulative_suspected_deaths__daily.csv` still has `latest_date: 2026-07-11`, `latest_value: 91`, `downloaded_this_run: false` |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | **Two** dashboard snapshots, 2026-07-21 and 2026-07-28, **identical in all 16 fields**: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed_all_time 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, total_persons_tested 2482, travellers_screened 5465, inbound 2105, outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_as_of_text` = "**Tuesday, 28 July 2026**", `dashboard_updated_relative` = "**Updated 7 days ago**", `case_series_start/end` 2026-05-15 → 2026-07-28, `case_series_rows` **66** |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged from last week** — still exactly 3 superseded PDFs, newest `moved_at` = 2026-07-28. No new supersession/republication event in the past week (§6.5) |
| `reasoning/2026-07-28_future-underreporting.md` | Prior. Its 07-22 dump excess (289 cases / ~196 deaths) is **re-derived and confirmed** here in §3.2 against the now-observed following week; its `late_report_+1` level is **revised down** in §7 |
| `forecasts/numbers/2026-08-04.csv` | Cross-check of calendar only: same `anchor_date` 2026-08-02 and same horizon dates 08-09 / 08-16 / 08-23 / 08-30. No number below is copied from it |

**Authority / reconciliation.** DRC = INSP (national MoH institute) via the INRB mirror — one authoritative chain. The one point needing reconciliation: the per-indicator GitHub CSVs stop at **2026-08-01** (cases 3748, deaths 1657) while the combined CSV carries a **2026-08-02** row (3802 / 1707). The metadata shows 08-02 is the INSP SitRep N°80 fallback, i.e. read directly from the national institute's own PDF rather than from the aggregating mirror — so the **more authoritative** value wins and I anchor on 2026-08-02. The two agree perfectly on 08-01 (3748 / 1657 in both), so there is no conflict, only a one-day lead. Uganda = national MoH dashboard, single source. Countries and metrics are kept strictly separate; no series were merged.

**Basis.** Confirmed cases and confirmed deaths only. Suspected counts are used *as pipeline evidence about delay*, never added to any count.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a Thursday. **2026-08-02** = day-of-year 31+28+31+30+31+30+31+2 = **214**; (214−1) mod 7 = 213 − 210 = 3 ⇒ Thursday + 3 = **Sunday**. Independent check: **2026-07-28** = day 209; (209−1) mod 7 = 208 − 203 = 5 ⇒ Thursday + 5 = **Tuesday** — exactly matching `dashboard_as_of_text` "**Tuesday, 28 July 2026**". And **2026-08-04** = day 216; (216−1) mod 7 = 215 − 210 = 5 ⇒ **Tuesday** ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending.**

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-08-02** (epi week Mon 2026-07-27 → Sun 2026-08-02). This is the most recent reporting week — the week that has just ended as of forecast_date — and the cohort whose completeness is assessed.
- **`anchor_date` = 2026-08-02 for DRC** (SitRep N°80, newest DRC datum in the repo) and **2026-07-28 for Uganda** (`dashboard_as_of_date`; case series also ends 07-28). Anchors are country-specific and carried per row, because the two systems differ by 5 days in staleness and that difference *is* part of the answer.
- **Structural change from last week, and it matters.** Last week the DRC anchor (07-25) fell **one day before** the week end (07-26), so the final cohort day had *zero* observation. This week the DRC anchor **coincides with the week end**: all seven cohort days 07-27…08-02 have ages 6,5,4,3,2,1,0 at anchor. On the prior's own reporting curve that mechanical improvement alone is worth ≈ 0.07 off the headline (§7). The **Uganda anchor precedes the week end by 5 days** — only 07-27 and 07-28 of the seven cohort days are covered at all, the same position as last week.
- **Horizons.** +1 = 2026-08-09, +2 = 2026-08-16, +3 = 2026-08-23, +4 = 2026-08-30 (successive Sundays; 08-02 + 7 = 08-09 ✓). Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition (decisive for the level of the headline)

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 07-27 → 08-02, deaths that **occurred** in 07-27 → 08-02 — not of cases whose lab confirmation happened to be *booked* in that week. That is what makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Sensitivity to this choice, stated explicitly:** if the cohort were instead defined by *confirmation/booking date* ("by how much will the printed week-31 increment of 540 be revised?"), the DRC case figure would be ≈ **0.02–0.05**, not 0.670 — because the DRC cumulative series is **never revised downward** (§3.6) and every date 07-27…08-02 except 07-28/07-29 already has a published report, so the printed increment is essentially final. Anyone consuming this CSV as "revision of the printed increment" must use that near-zero figure, not the headline. The epidemiologically meaningful backfill question is necessarily occurrence-based.

### 2.4 Countries included / excluded

- **DRC — included.** Large, ongoing transmission: 3802 confirmed cases / 1707 confirmed deaths at 08-02.
- **Uganda — included per run context, with a strengthened caveat.** `local_cases` = 5 alongside `imported_cases` = 15 ⇒ documented in-country onward transmission, so this is **not** a single-imported / medevac-only situation and is not excludable on those grounds. But it is now **almost certainly over**: `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days** (9 days in June + 28 in July), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and 18 recoveries + 2 deaths = 20 = every case resolved. **The expected true size of Uganda's current-week cohort is ≈ 0, so all Uganda fractions must be read as conditional on a case/death actually having occurred in 07-27 → 08-02.** Implied late counts ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no imported-case-only country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the ISO (Sunday-ending) grid

Cumulative confirmed read off `DRC_numerical_data_daily.csv` at each Sunday (06-28 absent from the file → midpoint of 06-27 and 06-29: cases (1274+1333)/2 = 1303.5 → **1304**; deaths (360+399)/2 = 379.5 → **380**; nothing below depends materially on it):

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 05-17 | 13 | — | 4 | — |
| 05-24 | 105 | 92 | 10 | 6 |
| 05-31 | 321 | 216 | 48 | 38 |
| 06-07 | 550 | 229 | 101 | 53 |
| 06-14 | 808 | 258 | 192 | 91 |
| 06-21 | 1048 | 240 | 267 | 75 |
| 06-28 (interp) | 1304 | 256 | 380 | 113 |
| 07-05 | 1624 | 320 | 521 | 141 |
| 07-12 | 1963 | 339 | 719 | 198 |
| 07-19 | 2423 | 460 | 967 | 248 |
| 07-26 | 3262 | **839** | 1437 | **470** |
| **08-02 (current)** | **3802** | **540** | **1707** | **270** |

**The single most important new fact.** Week w/e 07-26 booked 839 cases, of which the 2026-07-22 backlog dump contributed ≈ 289 of excess (§3.2) ⇒ **organic ≈ 839 − 289 = 550**. The current week booked **540**. So organic booked incidence is **540/550 = 0.98 — flat week-over-week.** Deaths identically: 470 − 198 = **272** organic vs **270** now ⇒ **0.99, flat.** Against a six-week history of week-over-week case ratios 1.25, 1.06, 1.36 (geometric mean (460/256)^(1/3) = 1.797^(1/3) = **1.216/week**), the booked series has abruptly **plateaued**.

That plateau is the central ambiguity of this run and I resolve it in §3.4: partly genuine deceleration, partly a **booking-capacity ceiling**, which is why I carry `r` = 1.08/week (range 1.00–1.22) rather than the prior's 1.22.

### 3.2 The 2026-07-22 dump — now confirmed by the following week, and no second dump since

Daily increments (differences of the cumulative columns; a value spanning a missing date is flagged):

| date | Δ cases | Δ deaths |
|---|---|---|
| 07-18 | +77 | +37 |
| 07-19 | +79 | +37 |
| 07-20 | +50 | +32 |
| 07-21 | +63 | +34 |
| **07-22** | **+369** | **+236** |
| 07-23 | +68 | +40 |
| 07-24 | +102 | +45 |
| 07-25 | +125 | +51 |
| 07-26 | +62 | +32 |
| 07-27 | +98 | +50 |
| 07-30 | +245 over **3 days** (07-28, 07-29 unreported) = **81.7/day** | +100 / 3 d = **33.3/day** |
| 07-31 | +69 | +34 |
| 08-01 | +74 | +36 |
| 08-02 | +54 | +50 |

**Dump excess, re-derived with the baseline the new week supplies.** Pre-dump 07-18…07-21 mean = (77+79+50+63)/4 = 269/4 = **67.3 cases/day**; post-dump 07-23…07-25 = (68+102+125)/3 = **98.3/day**; the *full following week* 540/7 = **77.1/day**. A baseline of ~80/day is therefore now empirically supported rather than assumed ⇒ **excess ≈ 369 − 80 = 289 cases**. Deaths: 07-18…07-21 mean = (37+37+32+34)/4 = **35/day**; following week 270/7 = **38.6/day** ⇒ baseline ~38 ⇒ **excess ≈ 236 − 38 = 198 deaths**. Both reproduce the prior's 289 / ~196 — the prior's dump sizing survives out-of-sample.

What the dump measures:
1. **Batch lethality** 198/289 = **0.685**, versus cumulative 1707/3802 = 0.449 and incremental 270/540 = 0.500 ⇒ the backlog is strongly enriched in fatal / post-mortem-confirmed cases ⇒ **death backfill runs deeper than case backfill.**
2. **Relative depth at release**: 289/2536 = **11.4%** of the pre-dump cumulative cases were unbooked, vs 198/1033 = **19.2%** of deaths — deaths carried a backlog **1.68×** as deep proportionally.
3. **No second dump in the 11 days since.** Largest single-day case step in 07-26…08-02 is +98 (07-27); the 3-day 07-30 block averages 81.7/day; deaths peak at +50. Nothing remotely like +369/+236. So the backfill of the last week arrived as a **trickle, not a batch** (§3.5) — a direct, dated observation about the *shape* of the delay, and the main reason I keep substantial mass at +1 rather than pushing it all to +2 on lumpiness grounds.
4. **Dump cadence, for the +1/+2 split.** Elevated joint case+death steps: 05-28/29, 06-29/30, 07-06, 07-22. Gaps = 32, 7, 16 days ⇒ mean ≈ 18 d, range 7–32 d. From 07-22 the next batch is due **07-29 → 08-23, centred ≈ 08-09** — i.e. straddling horizon +1 (08-03…08-09) and +2 (08-10…08-16). That is close to a coin flip and is what widens the +1 interval.

### 3.3 Right-truncation / backlog depth at the anchor

- **Investigation queue is deepening, not draining.** `national_suspected_cases_under_investigation`: 12010 (07-25) → 12122 (07-26) → 13882 (07-27) → [07-30, 07-31 blank] → 13988 (08-01) → **14466 (08-02)**. Growth **+2456 over 8 days = +307/day**. Confirmations over the same 8 days: 3802 − 3200 = 602 = **75.3/day**. Ratio **307/75.3 = 4.08 unresolved-added per case-confirmed**, worsened from the ~3.0 the prior measured for 07-13…07-25 (8382 → 12010 = +302/day vs 99/day). Over the longer 12-day window 07-21 → 08-02: 10765 → 14466 = +3701 = **+308/day**, versus organic confirmations (1266 − 289)/12 = **81.4/day**. The unresolved-investigation stock is growing ~4× faster than confirmations are produced. **This is the mechanism for a real 2–4-week drag and a non-trivial residual, and it is the strongest argument that the §3.1 plateau is partly a capacity ceiling.**
- **Suspect inflow is steady, so the queue growth is not an inflow surge.** Daily `national_cumulative_suspected_cases` (non-monotone ⇒ a *periodic* count despite the name, §3.6) for 07-26…08-02: 326, 321, 374, 321, 227, 275 ⇒ mean = 1844/6 = **307.3/day**, essentially identical to the prior week's 303.9/day. Note the +307/day queue growth ≈ the 307/day suspect inflow: to first order the investigation channel is absorbing its entire daily inflow with little net outflow.
- **The fast lane is fine, and marginally faster.** `national_suspected_cases_in_isolation`: 723, 733, 748, 760, 690, 707 over 07-26…08-02 ⇒ mean stock = 4361/6 = **726.8**, and the stock *fell* from 773 (07-25) to 707 (08-02). Little's law with the 307.3/day inflow: mean residence = **726.8 / 307.3 = 2.37 days** (prior week: 773/303.9 = 2.5 d). So for a suspect who reaches an isolation unit, classification takes ~2.4 days — the 1–2-week fast catch-up component is intact.
- **Publication cadence.** Dates **07-28 and 07-29 are absent** from the daily file (the 07-30 report covers 3 days); over the 8 days 07-26…08-02, 6 of 8 are present = 75%; over 07-01…08-02, 30 of 33 = 91% (missing 07-16, 07-28, 07-29). Mean cadence delay for the cohort week, computed by hand as days-to-next-publication for each cohort day (07-27→0, 07-28→2, 07-29→1, 07-30→0, 07-31→0, 08-01→0, 08-02→0) = **3/7 = 0.43 days**. Small, and much better than last week's situation where no report existed for the final cohort day.
- **Death-reporting channel has degraded further.** `national_cumulative_suspected_deaths` has had **no value since 2026-07-11 (91)** — that is now **22 days** of non-publication — and the metadata lists it in `missing_columns` for N°80 (08-02) as it did for N°59/61/68/71. Direct in-repo evidence that death accounting is the weaker, slower channel.
- **Cohort maturation in the crude CFR — still rising, but decelerating.** 719/1963 = 0.3663 (07-12) → 967/2423 = 0.3991 (07-19) → 1405/3200 = 0.4391 (07-25) → 1437/3262 = 0.4406 (07-26) → **1707/3802 = 0.4490 (08-02)**. The 07-12 → 07-25 leg was +0.0728 absolute / **+19.9% relative in 13 days** (dump-driven); the 07-25 → 08-02 leg is +0.0099 / **+2.3% relative in 8 days**. Deaths are *still* being matched onto already-counted cases, but the rate of retrospective attribution has fallen ~4-fold since the dump — consistent with "one batch cleared, next batch pending".
- **Pending-outcome reservoir is growing in absolute terms.** Confirmed cases with no recorded outcome = cases − deaths − recovered: 3200 − 1405 − 571 = **1224** (07-25) → 3802 − 1707 − 727 = **1368** (08-02), i.e. **+144**; as a share, 38.3% → 36.0%. Recovered increments have accelerated (07-19→07-25: 571 − 469 = 102 over 6 d = 17.0/day; 07-25→08-02: 727 − 571 = 156 over 8 d = **19.5/day**), so outcome ascertainment is working, yet the unresolved pool still grew — a standing reservoir of deaths yet to be attributed.

### 3.4 Resolving the plateau (how much truncation to assign)

Two readings of §3.1's flat booked series, weighed on in-repo evidence only:

| Reading | Supporting evidence | Against |
|---|---|---|
| **Genuine deceleration** (r ≈ 1.00) | isolation residence *fell* 2.5 → 2.37 d; isolation stock fell 773 → 707; recovered increments accelerated 17.0 → 19.5/day; no dump needed in 11 days | booked plateau at exactly the pre-dump ~77–80/day baseline is suspiciously coincidental |
| **Booking-capacity ceiling** (true r still > 1) | investigation queue +307/day vs 75/day confirmed (4.08×, worsened from 3.0×); queue growth ≈ full suspect inflow ⇒ near-zero net resolution; suspected-death indicator dark 22 days; unresolved-outcome pool +144 | a ceiling should also have shown as a *rising* isolation stock, and it fell |

I therefore take a **mixture**: `r` = **1.08/week** central (daily 1.08^(1/7) = **1.0110**), 90% range 1.00–1.22, and I do **not** inflate the headline above what the reporting curve gives. The ceiling reading is instead expressed as (a) a heavier slow tail and residual, and (b) the upper half of the headline interval (hi90 0.800 for cases).

### 3.5 Daily reporting curve F(d) for DRC cases, and its validation

Let F(d) = P(an occurrence is booked in a SitRep within d days). Calibrated to: isolation residence **2.37 d** + care-seeking + **0.43 d** cadence ⇒ median ≈ **4.5 days**; a slow tail set by the 4.08× investigation-queue ratio; a small permanent residual.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .025 | .080 | .19 | .33 | .47 | .58 | .67 |

continuing .73 .775 .81 .838 .860 .877 .890 (d = 7…13); .900 .908 .915 .921 .926 .930 .934 (14…20); .937 .940 .943 .945 .947 .949 .950 (21…27); .951 .952 .953 .954 .955 .956 .956 (28…34).

**On-time fraction at the actual anchor.** Cohort days 07-27…08-02 have ages 6,5,4,3,2,1,0 at anchor 08-02. Unweighted mean F(0…6) = (.67+.58+.47+.33+.19+.08+.025)/7 = 2.345/7 = **0.335**. Growth-weighting by 1.0110/day (weights 1, 1.0110, 1.0221, 1.0334, 1.0448, 1.0563, 1.0680; Σ = 7.2456):
.670(1) + .58(1.0110) + .47(1.0221) + .33(1.0334) + .19(1.0448) + .08(1.0563) + .025(1.0680)
= .670000 + .586380 + .480387 + .341022 + .198512 + .084504 + .026700 = **2.387905**; /7.2456 = **0.3296**.
⇒ **`unreported_this_week` = 1 − 0.330 = 0.670.**

**Weekly cumulatives** (same growth weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4):
- +1: (.890·1 + .877·1.0110 + .860·1.0221 + .838·1.0334 + .810·1.0448 + .775·1.0563 + .730·1.0680) = .890000+.886647+.879006+.865989+.846288+.818633+.779640 = **5.966203**; /7.2456 = **0.8234** ⇒ still 0.1766
- +2: .934000+.940230+.946465+.951761+.955992+.959120+.961200 = **6.648768**; /7.2456 = **0.9176** ⇒ still 0.0824
- +3: .950000+.959439+.967929+.976563+.987246+.992922+1.000716 = **6.834815**; /7.2456 = **0.9433** ⇒ still 0.0567
- +4: .956000+.966516+.976106+.985864+.995694+1.005598+1.015668 = **6.901446**; /7.2456 = **0.9525** ⇒ still 0.0475

Pure-curve increments: late +1 = 0.670 − 0.177 = 0.493, +2 = 0.094, +3 = 0.025, +4 = 0.010, residual 0.048.

**Validation — decompose the observed 540 and test the prior's +1 prediction.** Under stationary delay and weekly growth r, booked-in-week / true-of-week = c = Σ p(k)·r^(−k). With the adopted PMF (§3.6) and r = 1.08:
c = 0.335 + 0.425/1.08 + 0.140/1.1664 + 0.043/1.2597 + 0.014/1.3605 = 0.335 + 0.393519 + 0.120027 + 0.034135 + 0.010290 = **0.893**.
Backfill share of a week's bookings = 1 − p(0)/c = 1 − 0.335/0.893 = **0.625** ⇒ of the **540** cases booked in 07-27…08-02, ≈ **0.625 × 540 = 337** were **late reports for earlier cohorts** and ≈ 203 were the current cohort's own on-time bookings.
Now the prior (2026-07-28) predicted `late_report_+1` = 0.505 of a true w/e 07-26 cohort of ~680 ⇒ ≈ **345 late cases arriving in exactly this window** — for that one cohort alone, before any older-cohort trickle. Observed total backfill in the window ≈ **337**. So the prior's +1 volume was **at or slightly above the entire observed backfill**, i.e. **too fast**. That is a genuine out-of-sample miss and it is the arithmetic reason I cut `late_report_+1` from 0.505 to **0.425** (§7).
Consistency of the trickle: 337 backfill spread over the 6 published report-days = **56/day**, plus 203/7 = 29/day of on-time ⇒ ~85/day expected against 540/6 = 90/day actually printed per report-day. Agreement to ~6%, with **no spike** — confirming §3.2.4's "trickle, not batch" for the last week.

### 3.6 From F to the reported quantities — DRC cases

Two adjustments to the pure curve, each with its cited evidence:

1. **Slow the +1 arrival** from the curve's 0.493 to **0.425**. Evidence: the §3.5 validation (prior's 0.505 exceeded the whole observed backfill of 337); the investigation queue at 4.08× confirmations, which a 56/day trickle cannot clear; and the 07-29→08-23 window for the next reconciliation batch, which may fall in +2 rather than +1.
2. **Move the freed mass to +2/+3 and keep the residual at the curve's level**, since the queue is deeper than when the curve's tail was set but the fast lane (2.37 d) is not degrading.

| quantity | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.425** | **0.140** | **0.043** | **0.014** |
| `still_unreported_fraction` (cumulative) | **0.245** | **0.105** | **0.062** | **0.048** |

Coherence: 0.425 + 0.140 + 0.043 + 0.014 = 0.622; 0.622 + 0.048 = **0.670** = `unreported_this_week` ✓. Cumulative: 0.670 − 0.425 = 0.245; − 0.140 = 0.105; − 0.043 = 0.062; − 0.014 = 0.048 ✓ (non-increasing ✓).

**Intervals on the headline** come from the median onset→booking lag, computed by re-running the §3.5 growth-weighted anchor arithmetic on steeper/flatter curves:
- median lag **3 d** (F(0…6) ≈ .05 .14 .29 .50 .63 .72 .79): weighted numerator .790+.727920+.643923+.516700+.302992+.147882+.053400 = 3.182817; /7.2456 = 0.4393 ⇒ unreported **0.561**
- median lag **7 d** (F(0…6) ≈ .015 .05 .12 .21 .31 .42 .50): .500000+.424620+.316851+.217014+.125376+.052815+.016020 = 1.652696; /7.2456 = 0.2281 ⇒ unreported **0.772**

⇒ 90% **[0.545, 0.800]** (lo extended marginally below 0.561 for the "genuine deceleration + fast lane at 2.37 d" reading; hi extended above 0.772 for the capacity-ceiling reading of §3.4), 50% **[0.630, 0.715]**. The +1 interval stays wide (90% [0.250, 0.600]) because whether the next reconciliation batch lands by 08-09 or slips to 08-16 is near a coin flip on the observed 7–32-day dump spacing.

**Note on non-revision (bears on §2.3).** Cases, deaths and recovered are **monotone non-decreasing over all 73 rows** (cases 8 → 3802, deaths 4 → 1707, recovered 1 → 727; no step is negative). INSP never revises a published cumulative down: all correction arrives as forward additions. `national_cumulative_suspected_cases`, by contrast, is non-monotone (…326, 321, 374, 321, 227, 275) confirming it is a *periodic* count, and the earlier 906 → 349 collapse on 05-28 coincided with a +85 confirmed-case jump against a ~15/day baseline (suspected→confirmed reclassification batch). The suspected column's instability is cited qualitatively only; no number above depends on it beyond its use as an inflow rate.

### 3.7 DRC deaths

Same construction with a slower curve F_d (median ≈ **6 days**). Justification, every item from §3.2–§3.3: batch CFR **0.685** inside the dump vs 0.449 cumulative; dump depth 19.2% of deaths vs 11.4% of cases (1.68×); `national_cumulative_suspected_deaths` unpublished **22 days** and still in `missing_columns` for N°80; crude CFR still climbing (0.4391 → 0.4490 in 8 d); and **1368** confirmed cases with no recorded outcome at 08-02 (up +144 from 07-25).

F_d: .018 .055 .13 .23 .34 .45 .545 (d = 0…6); .615 .675 .720 .755 .783 .805 .823 (7…13); .838 .850 .861 .870 .878 .885 .891 (14…20); .896 .901 .905 .909 .912 .915 .918 (21…27); .920 .922 .924 .926 .928 .929 .930 (28…34).

At the anchor (ages 6…0, same weights):
.545000 + .450·1.0110 = .454950 + .340·1.0221 = .347514 + .230·1.0334 = .237682 + .130·1.0448 = .135824 + .055·1.0563 = .058097 + .018·1.0680 = .019224 ⇒ Σ = **1.798291**; /7.2456 = **0.2482** ⇒ `unreported_this_week` ≈ **0.750** (unweighted mean F_d(0…6) = 1.768/7 = 0.253, essentially the same).
Cumulatives: +1 Σ = 5.339455 /7.2456 = **0.7369** (still 0.263); +2 Σ = 6.274609 /7.2456 = **0.8660** (still 0.134); +3 Σ = 6.568779 /7.2456 = **0.9066** (still 0.093); +4 Σ = 6.696520 /7.2456 = **0.9242** (still 0.076).

Slowed for lumpiness and the dark suspected-death channel exactly as in §3.6 (retrospective death attribution is the most batch-driven component in this dataset — 198 of the 236 deaths booked on 07-22 were backfill):

| quantity | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| `late_report_fraction` | **0.415** | **0.172** | **0.058** | **0.025** |
| `still_unreported_fraction` | **0.335** | **0.163** | **0.105** | **0.080** |

Coherence: 0.415 + 0.172 + 0.058 + 0.025 = 0.670; + 0.080 = **0.750** ✓; cumulative 0.750 − 0.415 = 0.335 → 0.163 → 0.105 → 0.080 ✓.
Headline interval: median lag 4.5 d ⇒ ≈ 0.67; median lag 9 d ⇒ ≈ 0.83 ⇒ 90% **[0.630, 0.870]**, 50% **[0.710, 0.795]**.

Deaths sit **0.080 above cases** at horizon 0 and carry a residual **1.67× larger** (0.080 vs 0.048) — the same 1.68× depth ratio the 07-22 dump measured directly (19.2% / 11.4%). That coincidence is not forced; it is a reassuring internal check.

---

## 4. Uganda — truncation and delay-shape evidence

**The dominant term is publication staleness, and it is now a *frozen* dashboard, not merely a lagged one.** The two snapshot rows in `numerical_data_uganda_numerical_values.csv` (2026-07-21 and 2026-07-28) are **identical in all 16 fields** — even `total_persons_tested` (2482), `total_alerts` (604) and `contacts_listed_all_time` (831) did not move in seven days — matching `dashboard_updated_relative` = "Updated 7 days ago". So the *aggregate* panel carries no new information for the cohort week. The *daily case series*, by contrast, **is** current: `numerical_data_uganda_cases.csv` has rows for 07-22 … 07-28 (all `new_confirmed_cases` = 0) and `case_series_rows` grew 59 → 66 exactly with the calendar, so the zero-reporting channel is live.

**Hard floor from day-coverage.** Anchor 07-28 vs week end 08-02: cohort days 07-29, 07-30, 07-31, 08-01, 08-02 lie *after* the anchor and are structurally unobservable ⇒ **5/7 = 0.714 is a lower bound on `unreported_this_week`** before any lag on the two covered days. Adding the covered days: 0.714 + (2/7)·(1 − mean F over ages 0,1) gives
- fast (F(0) = .55, F(1) = .80): 0.714 + 0.2857(0.325) = **0.807**
- medium (F(0) = .35, F(1) = .60): 0.714 + 0.2857(0.525) = **0.864**
- slow (F(0) = .15, F(1) = .40): 0.714 + 0.2857(0.725) = **0.921**

I adopt **0.890** for cases — between medium and slow: pushed *down* from the prior's 0.900 because the daily series is demonstrably current to the anchor, pushed *up* because the aggregate panel is frozen and the seven-day content freeze could repeat. 90% **[0.735, 0.958]** (lo90 just above the 0.714 structural floor), 50% **[0.840, 0.925]**.

**Ascertainment itself is strong, which is why backfill is fast and the residual small** (all as-of the frozen ~07-21/07-28 panel): `total_persons_tested` 2482 for 20 cases = **124.1 tests per confirmed case**; `alerts_verified` 594 / `total_alerts` 604 = **98.34%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%**; `travellers_screened` 5465 ⇒ active point-of-entry detection, consistent with 15 of 20 cases caught as importations. (Note `inbound` 2105 + `outbound` 1714 = 3819 ≠ 5465, so `travellers_screened` must include other categories; I use only the headline 5465 and do not lean on the split.) Historical cadence was near-daily — 66 rows over 05-15 → 07-28 (75 days) ⇒ 9 missing days (05-16…05-23 and 06-10), and **no gaps at all since 06-11** — so the aggregate freeze is an interruption expected to be made good, not the norm.

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.890 | 0.750 | 0.090 | 0.022 | 0.008 | 0.140 | 0.050 | 0.028 | **0.020** |
| deaths | 0.905 | 0.715 | 0.115 | 0.035 | 0.014 | 0.190 | 0.075 | 0.040 | **0.026** |

Coherence: cases 0.750+0.090+0.022+0.008 = 0.870, + 0.020 = **0.890** ✓ (0.890 − 0.750 = 0.140 → 0.050 → 0.028 → 0.020 ✓). Deaths 0.715+0.115+0.035+0.014 = 0.879, + 0.026 = **0.905** ✓ (0.905 − 0.715 = 0.190 → 0.075 → 0.040 → 0.026 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution, and a death must be preceded by a case confirmation). But with `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline in Uganda at all** — the death numbers are, even more than the case numbers, conditional on a new infection occurring first.

**Read the Uganda column with its caveat:** the headline 0.890 is almost entirely *recoverable publication lag* (residual at +4 only 0.020), the opposite composition to DRC's, where a much lower headline (0.670) carries a residual **2.4×** as large (0.048).

---

## 5. Implied late counts (context only — not forecasts)

**DRC cases.** Booked in w/e 08-02 = **540**; c = **0.893** (§3.5) ⇒ true onsets in 07-27…08-02 ≈ 540/0.893 = **605** (wide; ~520–780, driven mostly by r ∈ [1.00, 1.22]: r = 1.00 ⇒ c = 0.957 ⇒ 564; r = 1.22 ⇒ c = 0.828 ⇒ 652; the capacity-ceiling reading pushes higher still). Applying the profile: ≈ 0.330 × 605 = **200** already in the 08-02 SitRep; **≈ 257** arriving as late reports in week +1; ≈ 85 at +2; ≈ 26 at +3; ≈ 8 at +4; **≈ 29 still missing at +4**. (200+257+85+26+8+29 = 605 ✓)

**DRC deaths.** Booked in w/e 08-02 = **270**; c_d = 0.253 + 0.415/1.08 + 0.172/1.1664 + 0.058/1.2597 + 0.025/1.3605 = 0.253 + 0.384259 + 0.147462 + 0.046043 + 0.018376 = **0.849** ⇒ true deaths in the cohort week ≈ 270/0.849 = **318**. Then ≈ 0.248 × 318 = **79** booked at anchor; **≈ 132** at +1; ≈ 55 at +2; ≈ 18 at +3; ≈ 8 at +4; **≈ 25 still missing at +4**. (79+132+55+18+8+25 = 317 ≈ 318 ✓)
Internal check: implied true death:case ratio 318/605 = **0.526**, against the observed incremental 270/540 = **0.500** and the dump's 0.685 — sitting sensibly between the printed increment and the backlog's lethality.

**Uganda.** `new_confirmed_cases` = 0 on all 37 days 06-22 → 07-28, all 20 cases resolved, 0 admissions, 0 active contacts ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements — useful for interpreting any single case that does appear — not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **The plateau is genuinely ambiguous and it is the biggest single uncertainty this week.** Organic booked cases went 550 → 540 and deaths 272 → 270 (§3.1). If that is real deceleration, `unreported_this_week` for DRC cases is near the low end (~0.56–0.63) and true cohort ≈ 564. If it is a booking-capacity ceiling — which the investigation queue at **4.08× confirmations** (worsened from 3.0×) supports — then true incidence kept rising while bookings flatlined, the headline is near hi90 0.800, and the true cohort is well above 605. The falling isolation stock (773 → 707) and faster residence (2.5 → 2.37 d) argue against a pure ceiling; I split the difference at r = 1.08 and let the interval carry it.
2. **The onset→booking lag is still not directly measured anywhere in this repo.** No line list, no onset-date epidemic curve, no lab turnaround field. F(d) is built from (a) isolation stock/flow residence 2.37 d, (b) the 0.43-day mean cadence delay, and (c) validated *as a result* against the decomposition of the 540 (§3.5). The level of the DRC headline is only as good as that validation.
3. **The +1/+2 split rests on one dump-spacing sample.** Gaps 32, 7, 16 days ⇒ next batch due 07-29…08-23. If INSP reconciles inside week +1, `late_report_+1` (0.425) is too low and `still_unreported_+1` (0.245) too high; if it slips past 08-09, the reverse. This drives the wide 90% [0.250, 0.600] on `late_report_+1`.
4. **Trickle vs batch may be mis-read.** The 11 dump-free days could mean the pipeline caught up (⇒ my residual 0.048 is too high) or that a *larger* batch is accumulating behind the 14466-deep queue (⇒ too low). The two are indistinguishable in a report-date-only series.
5. **`outdated_INSP_reports.csv` is unchanged and I did not lean on it.** Still exactly 3 rows, newest `moved_at` 2026-07-28 — i.e. **no republication event in the past week**, weakly favouring a small residual. Read literally, the earlier supersession lags (53 d, 22 d, 70 d) would imply a revision tail well beyond four weeks and a larger `still_unreported_+4`, but these `moved_at` events may be scraper filename dedup rather than INSP reissuing revised numbers, so they inform only the *direction* of the residual.
6. **Testing scale-up cuts both ways.** Suspect inflow steady at ~307/day and a queue growing at the same rate both *accelerate* catch-up (capacity) and *surface older backlog* (more old cases found). My profile cannot separate ascertainment expansion from backfill recovery.
7. **Uganda is quantitatively conditional and its evidence is frozen.** With an expected cohort of ≈ 0 and an aggregate panel that has not changed a single field in seven days, the Uganda fractions cannot be validated against anything; they are driven by the 5/7 = 0.714 day-coverage floor plus the (stale) strong-ascertainment indicators. Also note 37 consecutive zero-case days means Uganda is close to meeting an end-of-outbreak criterion; if the dashboard's next refresh confirms that, the whole Uganda block becomes moot rather than wrong.
8. **DRC 08-01 vs 08-02 provenance.** The 08-02 anchor comes from the INSP SitRep N°80 fallback, not from the mirror CSVs (which stop at 08-01). If the mirror later revises 08-02 the anchor shifts, though the two agree exactly on 08-01 so a large discrepancy is unlikely.
9. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed (verified by calendar arithmetic against the Uganda metadata's "Tuesday, 28 July 2026"). `forecasts/numbers/2026-08-04.csv` uses the same 08-02 anchor and the same horizon Sundays, so the two runs are calendar-aligned this week.
10. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — DRC cases **0.048** (90% 0.014–0.135), DRC deaths **0.080** (0.026–0.195), Uganda cases **0.020**, Uganda deaths **0.026** — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment, which must come from `forecasts/underreporting/`.

---

## 7. What changed from the prior (`reasoning/2026-07-28_future-underreporting.md`)

| quantity | prior (w/e 07-26) | now (w/e 08-02) | driver, with evidence |
|---|---|---|---|
| DRC cases `unreported_this_week` | 0.740 | **0.670** | Mostly **mechanical**: the anchor moved from 1 day *before* the week end to *on* it, so all 7 cohort days are now covered (ages 6…0 instead of 5…0 plus one blind day). Re-running the prior's own F on the new anchor gives 0.649; my slightly slower curve gives 0.670. |
| DRC cases `late_report_+1` | 0.505 | **0.425** | **Out-of-sample miss.** The prior's 0.505 implied ≈ 345 late cases in 07-27…08-02 for the w/e 07-26 cohort alone; decomposing the 540 actually booked gives ≈ **337 of total backfill** from *all* cohorts (§3.5). The prior's +1 was too fast. |
| DRC cases `still_unreported_+4` | 0.055 | **0.048** | No republication event, no second dump, isolation residence improved 2.5 → 2.37 d, recovered increments up 17.0 → 19.5/day — partly offset by the queue ratio worsening 3.0× → 4.08×. |
| DRC deaths `unreported_this_week` | 0.820 | **0.750** | Same anchor-position mechanics; plus the crude-CFR climb decelerated 4-fold (+19.9% relative over 13 d → +2.3% over 8 d), i.e. one attribution batch has cleared. |
| DRC deaths `still_unreported_+4` | 0.080 | **0.080** | Unchanged: the suspected-death channel is now dark for **22 days** (was ~14) and the no-outcome reservoir grew +144 to 1368 — these offset the general improvement. |
| growth factor `r` used for weighting/conversion | 1.22/week | **1.08/week** (90% 1.00–1.22) | Organic booked increments plateaued (cases 550 → 540; deaths 272 → 270), §3.1/§3.4. |
| `c` = booked/true (cases) | 0.823 | **0.893** | Direct consequence of the lower r. |
| Uganda cases `unreported_this_week` | 0.900 | **0.890** | Structurally identical (2 of 7 cohort days covered), net of: daily case series demonstrably current to the anchor (down) vs a *frozen* 16-field aggregate panel (up). |
| Uganda deaths `unreported_this_week` | 0.910 | **0.905** | Same. |
| Uganda `still_unreported_+4` | 0.022 / 0.027 | **0.020 / 0.026** | 37 consecutive zero-case days and all cases resolved ⇒ nothing left to recover. |

Also newly confirmed rather than changed: the prior's **289 cases / ~196 deaths** dump-excess sizing was re-derived here (§3.2) using a baseline the *following* week supplies (77.1 cases/day, 38.6 deaths/day) and reproduces to 289 / 198.

---

## 8. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓ (min 0.002, max 0.968)
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.425+0.140+0.043+0.014 = 0.622, +0.048 = **0.670** ✓;
  DRC deaths 0.415+0.172+0.058+0.025 = 0.670, +0.080 = **0.750** ✓;
  Uganda cases 0.750+0.090+0.022+0.008 = 0.870, +0.020 = **0.890** ✓;
  Uganda deaths 0.715+0.115+0.035+0.014 = 0.879, +0.026 = **0.905** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.245 ≥ 0.105 ≥ 0.062 ≥ 0.048 ✓; DRC deaths 0.335 ≥ 0.163 ≥ 0.105 ≥ 0.080 ✓; Uganda cases 0.140 ≥ 0.050 ≥ 0.028 ≥ 0.020 ✓; Uganda deaths 0.190 ≥ 0.075 ≥ 0.040 ≥ 0.026 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = **36 data rows** + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-08-02; +1…+4 → 2026-08-09 / 08-16 / 08-23 / 08-30, successive Sundays ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-08-02 / 2026-07-28) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, or `data/processed/outdated_INSP_reports.csv`. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow and cadence arithmetic and validated against the in-repo decomposition of the 08-02 week's 540 bookings ✓
