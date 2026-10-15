# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-07-28 (Tuesday; from run context — no clock available)
**Output CSV:** `forecasts/future_underreporting/2026-07-28.csv` (36 data rows + header; 18 per country)
**Prior companion:** none. There was no `reasoning/<date>_future-underreporting.md` in this repository before this run (`Glob reasoning/**/*` returned only today's turning-point and numbers files), so this is a **cold start** with no prior late-reporting estimate to update.

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we have now, and how fast does it fill in?" It is **not** a four-week count forecast (that is `forecasts/numbers/2026-07-28.csv`) and it is **not** the permanent undercount. The only bridge to permanent underreporting is `still_unreported_fraction` at `+4` — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-07-25** (67 dated rows); plus `national_cumulative_recovered_cases`, `national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths`, `national_suspected_cases_in_isolation`, `national_suspected_cases_under_investigation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror; `latest_date` 2026-07-25, cases 3200, deaths 1405, recovered 571, suspected 340, in isolation 773, under investigation 12010; latest SitRep = **N°72 of 25-07-2026**; gap-fallback values for 07-24 (3075/1354), 07-21 (2536/1033), 07-14 (2073/796), 07-12 (1963/719); `missing_columns: national_cumulative_suspected_deaths` for **every** fallback report (N°59, 61, 68, 71, 72) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-21** (59 rows) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshot 2026-07-21: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, total_persons_tested 2482, travellers_screened 5465 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = 2026-07-21, `dashboard_as_of_text` = "**Tuesday, 21 July 2026**", `dashboard_updated_relative` = "**Updated 7 days ago**", `case_series_start/end` 2026-05-15 → 2026-07-21, `case_series_rows` 59 |
| `data/processed/outdated_INSP_reports.csv` | Three SitRep PDFs superseded: 2026-06-01 (N°18) moved 2026-07-24; 2026-07-02 (N°49) moved 2026-07-24; 2026-05-19 moved 2026-07-28. Used only as **weak, ambiguous** evidence (see §6) |
| `reasoning/2026-07-28_numbers-forecast.md`, `reasoning/2026-07-28_turning-point-forecast.md` | Companion runs of *today*, on the same data. Used only to **cross-check** the 07-22 dump identification and calendar arithmetic; no number below is copied from them (they use Sat-ending windows, I use ISO Mon–Sun) |

**Authority / reconciliation.** DRC = INSP (national MoH institute) via the INRB mirror — one authoritative chain, and the four gap-fallback values in the metadata JSON match the daily CSV exactly on 07-12, 07-14, 07-21, 07-24, so there is nothing to reconcile. Uganda = national MoH dashboard, single source. Countries and metrics are kept strictly separate throughout; no series were merged.

**Basis.** Confirmed cases and confirmed deaths only. Suspected counts are used *as pipeline evidence about delay*, never added to any count.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a Thursday. 2026-07-25 is day-of-year 31+28+31+30+31+30+25 = **206**; (206−1) mod 7 = 205 − 203 = 2, so Thursday + 2 = **Saturday**. Independent check: 2026-07-21 is day 202, (202−1) mod 7 = 5, Thursday + 5 = **Tuesday** — exactly matching `dashboard_as_of_text` "Tuesday, 21 July 2026". So **2026-07-26 is a Sunday** and forecast_date 2026-07-28 is a Tuesday.

I use the **ISO/epi week convention, Monday–Sunday, labelled by its Sunday week-ending.**

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-07-26** (epi week Mon 2026-07-20 → Sun 2026-07-26). This is the most recent reporting week: the week that has just ended as of forecast_date, and the cohort whose completeness is assessed. It is deliberately the *right-truncated* week, not the last complete one — right-truncation is the object of interest.
- **`anchor_date` = 2026-07-25 for DRC** (SitRep N°72, the newest DRC data in the repo) and **2026-07-21 for Uganda** (dashboard as-of; metadata says "Updated 7 days ago", i.e. not refreshed since). Anchors are country-specific and carried per row, because the two surveillance systems are 4 days apart in staleness and that difference *is* part of the answer.
- Consequence, stated plainly: **the DRC anchor precedes the week end by 1 day** (no report exists for 07-26 or 07-27; the last SitRep is 3 days old at forecast_date), and the **Uganda anchor precedes the week end by 5 days** (only 07-20 and 07-21 of the cohort week are covered at all). Occurrences on those unobserved days are, by construction, part of `unreported_this_week` and are recoverable at `+1`.
- **Horizons.** +1 = 2026-08-02, +2 = 2026-08-09, +3 = 2026-08-16, +4 = 2026-08-23 (successive Sundays from `current_week_ending`; 07-26 + 7 = 08-02 ✓). Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition (decisive for the level of the headline number)

`unreported_this_week` is a fraction of the week's **TRUE occurrences**, i.e. of cases whose **illness onset** falls in 07-20 → 07-26, and of deaths that **occurred** in 07-20 → 07-26 — not of cases whose lab confirmation happened to be *booked* in that week. This is the definition that makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Sensitivity to this choice, made explicit:** if the cohort were instead defined by *confirmation date* (i.e. "how much will the printed week-30 increment be revised?"), the DRC case figure would be roughly **0.30** rather than 0.740 — because then only the booking/publication lag applies (~0.14 for the unreported 07-26 day plus ~0.15 for 1–2 days of booking lag). The repo series is cumulative-by-report-date, so a printed weekly increment is essentially final once the missing day arrives; the epidemiologically meaningful backfill question is necessarily occurrence-based. Anyone consuming this CSV as "revision of the printed increment" should use the ~0.30 figure, not the headline.

### 2.4 Countries included / excluded

- **DRC — included.** Large, actively growing transmission; 3200 confirmed cases / 1405 confirmed deaths at 07-25.
- **Uganda — included, with a caveat.** `local_cases` = 5 alongside `imported_cases` = 15 (snapshot 07-21) ⇒ documented in-country onward transmission, so this is *not* a single imported / medevac-only case and is not excludable on those grounds. But it is **contained**: `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-21 (**30 consecutive zero days**), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and 18 recoveries + 2 deaths = 20 = all cases resolved. **The expected true size of Uganda's current-week cohort is therefore ~0, and the Uganda fractions must be read as conditional on a case/death actually having occurred in 07-20 → 07-26.** Their implied late counts are ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no single-imported-case country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on my ISO (Sunday-ending) grid

Cumulative confirmed cases / deaths read off `DRC_numerical_data_daily.csv` at each Sunday (06-28 is missing from the file, interpolated as the midpoint of 06-27 and 06-29: cases (1274+1333)/2 = 1303.5 → **1304**, deaths (360+399)/2 = **380**; nothing below depends materially on it):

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
| **07-26 (partial, through 07-25)** | **3200** | **777 in 6 days** | **1405** | **438 in 6 days** |

Week-over-week case ratios on the clean weeks: 320/256 = 1.25, 339/320 = 1.06, 460/339 = 1.36 ⇒ geometric mean (460/256)^(1/3) = 1.797^(1/3) = **1.216/week**. I use **r = 1.22/week** below.

The current partial week is running at 777/6 = **129.5 cases/day** vs 460/7 = **65.7/day** the week before — a ratio of **1.97 in daily rate**, i.e. a doubling in one week, against a six-week history of 1.06–1.36. That is not transmission; it is a booking artifact, identified next.

### 3.2 The 2026-07-22 backlog dump — size, and what it measures

Daily increments (differences of the cumulative columns):

| date | Δ cases | Δ deaths |
|---|---|---|
| 07-17 | +143 (covers 07-16, no report that day) | +65 (2 days) |
| 07-18 | +77 | +37 |
| 07-19 | +79 | +37 |
| 07-20 | +50 | +32 |
| 07-21 | +63 | +34 |
| **07-22** | **+369** | **+236** |
| 07-23 | +68 | +40 |
| 07-24 | +102 | +45 |
| 07-25 | +125 | +51 |

Local baseline around 07-22: single-day cases 07-18…07-21 mean = (77+79+50+63)/4 = 269/4 = **67.3/day**; 07-23…07-25 mean = (68+102+125)/3 = **98.3/day**. Taking a baseline of ~80/day, the **excess booked on 07-22 ≈ 369 − 80 = 289 cases** (range 244–302 for baselines 125…67). Deaths: baseline 07-18…07-21 = (37+37+32+34)/4 = **35/day**, 07-23…07-25 = **45.3/day**; baseline ~40 ⇒ **excess ≈ 236 − 40 = 196 deaths** (range 185–204).

Three things this measures directly:

1. **Batch lethality.** 196/289 = **0.68** case-fatality inside the dump, versus a cumulative 1405/3200 = 0.439 and an incremental ~0.55 in recent weeks. The backlog is strongly enriched in fatal / post-mortem-confirmed cases ⇒ **death backfill is deeper than case backfill.**
2. **Relative depth.** 289/2536 = **11.4%** of the pre-dump cumulative cases were sitting unbooked, versus 196/1033 = **19.0%** of deaths — deaths carried a backlog **1.67×** as deep, proportionally.
3. **It was not a pull-forward.** Post-dump increments *rose* (68 → 102 → 125) instead of falling, so the dump added genuinely missing counts and the pipeline is still catching up.

### 3.3 Turning the dump into a deficit-at-age estimate

The 289 dumped cases belonged to earlier occurrence cohorts. Take the three most recent full weeks before the dump (w/e 07-05, 07-12, 07-19; booked increments 320, 339, 460). Converting booked → true with the stationary factor derived in §3.5 (booked-in-week / true-of-week = 0.82): true ≈ 390, 413, 561, total **1364**. Then

> **289 / 1364 = 21.2%** of those three cohorts was still missing as of 2026-07-21 and was released one day later.

Average cohort age in that window at 07-21 is ~2 weeks (2 days to ~3.5 weeks). So the *cumulative* deficit at roughly +1 to +3 weeks post-occurrence was **≥ 21%** — "≥" because the dump need not have cleared everything, and because it may also have contained cases older than 07-05.

Same arithmetic for deaths, using booked/true = 0.78 (deaths, §3.5): true deaths ≈ 141/0.78 = 181, 198/0.78 = 254, 248/0.78 = 318, total **753**; **196 / 753 = 26.0%** still missing at 07-21. Deaths again ~1.2–1.3× deeper than cases on the same window.

### 3.4 Pipeline evidence on the *shape* of the delay

- **Fast lane — isolation throughput ≈ 2.5 days.** `national_suspected_cases_in_isolation` is essentially flat: 736 (07-12) → 773 (07-25), +37 in 13 days. The daily new-suspected flow over 07-19…07-25 is 252, 322, 306, 318, 315, 274, 340 ⇒ mean = 2127/7 = **303.9/day**. A stock of 773 fed at ~304/day implies a mean residence of **773 / 304 = 2.5 days** before a suspect is resolved (Little's law). So for suspects who reach an isolation unit, classification is quick — this is the 1–2-week fast catch-up component.
- **Slow lane — an exploding investigation queue.** `national_suspected_cases_under_investigation` 8382 (07-13) → 12010 (07-25) = **+3628 in 12 days = +302/day**, i.e. +43%, while confirmations over the same 12 days averaged (3200 − 2011)/12 = 1189/12 = **99/day**. The unresolved queue is growing **three times faster** than confirmations are produced. This is the mechanism for a real 2–4-week drag and for a non-trivial residual.
- **Death-reporting channel has degraded.** `national_cumulative_suspected_deaths` has no value after 2026-07-11 (91), and the metadata lists `national_cumulative_suspected_deaths` in `missing_columns` for **every** fallback report — N°59 (07-12), N°61 (07-14), N°68 (07-21), N°71 (07-24), N°72 (07-25). The probable/suspected-death indicator has simply stopped being published for two weeks. Direct in-repo evidence that death accounting is the weaker, slower channel.
- **Cohort maturation visible in the crude CFR.** 719/1963 = **0.366** (07-12) → 1033/2536 = **0.407** (07-21) → 1405/3200 = **0.439** (07-25): +20% *relative* in 13 days. A monotonically rising crude CFR is the classic signature of deaths being matched onto already-counted cases, i.e. death backfill in progress.
- **Reporting cadence and staleness.** Dates 2026-06-12, 06-26, 06-28 and 07-16 are absent from the daily file (39 of the 42 days 06-14…07-25 present = 93% daily reporting), and there is **no report at all for 07-26 or 07-27** — the newest SitRep is 3 days old at forecast_date. Cadence therefore adds 0–3 days on top of the lab pipeline, and it is why the last cohort day of the current week is structurally invisible.
- **Column-semantics instability (data-quality flag, no number depends on it).** `national_cumulative_suspected_cases` is non-monotone (246 → 1077 → 906 → **349** on 05-28 → … → 340), so despite its name it is a periodic count; the 906 → 349 collapse on 05-28 coincides with a +85 jump in confirmed cases (125 → 210) against a ~15/day baseline, consistent with a suspected→confirmed reclassification batch. Also note 05-27 repeats 05-23's suspected value (906) and 05-24's suspected-death value (223) — a carried-forward/stale row. Both are revision-instability signals, cited qualitatively only.
- **Dumps recur.** Beyond 07-22, elevated joint case+death steps appear at 05-28/05-29 (+85 cases; deaths 17 → 42 = +25), 06-29/06-30 (+73 cases / +39 deaths), 07-06 (+84 cases / +59 deaths vs a ~25/day death baseline). Spacing ≈ **2–4 weeks**, so recovery is lumpy: a cohort that misses one reconciliation window waits for the next. This is why I flatten the fast +1 catch-up implied by a smooth curve (§3.6).

### 3.5 Daily reporting curve F(d), and its validation against the dump

Let F(d) = P(an occurrence is booked in a SitRep within d days). Calibrated to: median lag ≈ 4 days (≈2.5 days isolation residence + care-seeking + 0–3 days cadence), a slow tail from the exploding investigation queue, and a small permanent residual:

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F | .03 | .09 | .21 | .36 | .50 | .61 | .70 | .76 | .80 | .83 | .855 | .875 | .890 | .900 |

continuing .908 .914 .919 .923 .927 .930 .933 (d = 14…20), .936 .938 .940 .942 .943 .945 .946 (d = 21…27), .947 .948 .949 .950 .951 .951 .952 (d = 28…34).

**On-time fraction for a full week** = mean F(0…6) = (.03+.09+.21+.36+.50+.61+.70)/7 = 2.50/7 = **0.357**.

**On-time fraction at the actual anchor.** Cohort days 07-20…07-26 have ages 5, 4, 3, 2, 1, 0 and (unobservable) at anchor 07-25:
mean = (.61+.50+.36+.21+.09+.03+0)/7 = 1.80/7 = **0.257**. Weighting days by growth (daily 1.22^(1/7) = 1.029; weights 1, 1.029, 1.059, 1.090, 1.121, 1.154, 1.187, sum 7.640) gives (0.610+0.5145+0.3812+0.2289+0.1009+0.0346+0)/7.640 = 1.8701/7.640 = **0.245**. So **unreported_this_week ≈ 0.75**; I take **0.740** after allowing for the possibility that the pipeline is slightly faster than this curve.

**Weekly PMF implied by F** (cohort observed at successive Sundays; ages 7…13 at +1, 14…20 at +2, 21…27 at +3, 28…34 at +4):
cum(+1) = mean F(7…13) = 5.910/7 = **0.844**; cum(+2) = 6.454/7 = **0.922**; cum(+3) = 6.590/7 = **0.9414**; cum(+4) = 6.648/7 = **0.9497**.
⇒ p(0) = 0.357, p(1) = 0.487, p(2) = 0.078, p(3) = 0.019, p(4) = 0.008, residual = **0.050**.

**Validation 1 — booked/true and the backfill share.** Under stationary delay and weekly growth r = 1.22, booked-in-a-week / true-of-that-week = Σ p(k)·r^(−k) = 0.357 + 0.487/1.22 + 0.078/1.488 + 0.019/1.816 + 0.008/2.215 = 0.357 + 0.3992 + 0.0524 + 0.0105 + 0.0036 = **0.823** (this is the 0.82 used in §3.3; the death analogue with the slower curve of §3.7 is 0.78). Backfill share of what gets booked in a week = 0.4657/0.823 = **56.6%** ⇒ expected backfill inside the current partial week = 0.566 × 777 = **440 cases**, against the 289 identified in the 07-22 dump; the other 151 would be trickle inside the non-dump days, which is consistent with 07-24/07-25 (+102, +125) running well above the pre-dump 07-20/07-21 (+50, +63).

**Validation 2 — predict the dump.** Deficit at 07-21 predicted by F, cohort by cohort: w/e 07-19 (ages 2–8) = 1 − mean F(2…8) = 1 − 3.94/7 = 0.437; w/e 07-12 (ages 9–15) = 1 − 6.172/7 = 0.118; w/e 07-05 (ages 16–22) = 1 − 6.506/7 = 0.071. Weighted by true cohort size (561, 413, 390): 561(0.437) + 413(0.118) + 390(0.071) = 245.2 + 48.7 + 27.5 = **321 cases missing**, i.e. 321/1364 = 23.6% — against the **289** actually released on 07-22 (ratio 0.90). The curve reproduces the one large observable backfill event in this dataset to within ~10%. That is the main empirical anchor for the level of these estimates.

### 3.6 From F to the reported quantities — DRC cases

The pure F curve gives still_unreported(+1) = 1 − 0.844 = 0.156. I **slow this deliberately to 0.235**, because §3.3 measured a ~21% collective deficit at ~1–3 weeks of age immediately before the dump, and §3.4 shows recovery is lumpy on a 2–4-week reconciliation cadence with an investigation queue growing at +302/day. Mass moves from +1 into +2/+3 and into the residual (0.050 → 0.055):

| quantity | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | 0.505 | 0.120 | 0.040 | 0.020 |
| `still_unreported_fraction` (cumulative) | 0.235 | 0.115 | 0.075 | **0.055** |

Coherence: 0.505 + 0.120 + 0.040 + 0.020 = 0.685; 0.685 + 0.055 = **0.740** = `unreported_this_week` ✓. And 0.740 − 0.505 = 0.235; − 0.120 = 0.115; − 0.040 = 0.075; − 0.020 = 0.055 ✓ (non-increasing ✓).

Intervals on the headline come from the lag: a median onset→booking lag of 3 days gives ~0.62, of 6.5 days gives ~0.85 ⇒ 90% [0.580, 0.870], 50% [0.680, 0.800]. The +1 late-report interval is wide (90% [0.300, 0.660]) because whether the next reconciliation batch lands inside week +1 or slips to +2 is close to a coin flip on the observed 2–4-week dump cadence.

### 3.7 DRC deaths

Same construction with a slower curve F_d (median ≈ 6 days): F_d(0…6) = .02 .06 .14 .25 .37 .48 .57; then .64 .70 .74 .775 .80 .82 .835 (7–13), .848 .858 .867 .874 .880 .886 .891 (14–20), .896 .900 .904 .907 .910 .913 .915 (21–27), .918 .920 .922 .924 .925 .927 .928 (28–34). Justification, all from §3.2–§3.4: batch CFR 0.68 inside the dump; death backlog 19.0% vs 11.4% of cumulative; 26.0% vs 21.2% deficit on the same three-week window; the suspected-death indicator unpublished since 07-11; crude CFR still climbing (0.366 → 0.439 in 13 days); and 3200 − 1405 − 571 = **1224** confirmed cases with no recorded outcome, a standing reservoir of deaths yet to be attributed.

At the anchor: mean = (.48+.37+.25+.14+.06+.02+0)/7 = 1.32/7 = **0.189** ⇒ `unreported_this_week` = **0.820** (growth weighting nudges it up slightly). Curve cumulatives: mean F_d(7…13) = 5.31/7 = 0.759; F_d(14…20) = 6.104/7 = 0.872; F_d(21…27) = 6.345/7 = 0.906; F_d(28…34) = 6.464/7 = 0.923. Slowed for lumpiness and the degraded death channel exactly as in §3.6:

| quantity | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| `late_report_fraction` | 0.520 | 0.140 | 0.055 | 0.025 |
| `still_unreported_fraction` | 0.300 | 0.160 | 0.105 | **0.080** |

Coherence: 0.520 + 0.140 + 0.055 + 0.025 = 0.740; + 0.080 = **0.820** ✓; cumulative check 0.820 − 0.520 = 0.300 → 0.160 → 0.105 → 0.080 ✓.

---

## 4. Uganda — truncation and delay-shape evidence

**The dominant term is publication staleness, not weak surveillance.** The dashboard is as-of 2026-07-21 and "Updated 7 days ago" ⇒ the anchor covers only 07-20 and 07-21 of the seven cohort days; five of seven days of the current week are entirely unobserved, and even the two observed days had ≤1 day to be published. Historical cadence was near-daily — 59 rows spanning 05-15 → 07-21 (68 days) with 9 missing days (05-16…05-23 and 06-10) — so the current 7-day lapse is an interruption, not the norm, and is expected to be made good.

**Ascertainment itself is strong**, which is why the backfill is fast and the residual small: `total_persons_tested` 2482 for 20 cases = **124 tests per confirmed case**; `alerts_verified` 594 / `total_alerts` 604 = **98.3%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.8%**; `travellers_screened` 5465 (inbound 2105 / outbound 1714) ⇒ active point-of-entry detection, consistent with 15 of 20 cases being caught as importations.

Hence a high horizon-0 number that collapses quickly:

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.900 | 0.760 | 0.090 | 0.020 | 0.008 | 0.140 | 0.050 | 0.030 | **0.022** |
| deaths | 0.910 | 0.720 | 0.115 | 0.035 | 0.013 | 0.190 | 0.075 | 0.040 | **0.027** |

Coherence: cases 0.760 + 0.090 + 0.020 + 0.008 = 0.878, + 0.022 = **0.900** ✓ (0.900 − 0.760 = 0.140 → 0.050 → 0.030 → 0.022 ✓). Deaths 0.720 + 0.115 + 0.035 + 0.013 = 0.883, + 0.027 = **0.910** ✓ (0.910 − 0.720 = 0.190 → 0.075 → 0.040 → 0.027 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution), but with `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline** in Uganda at all — the death numbers are, even more than the case numbers, conditional on a new infection occurring first.

**Read the Uganda column with its caveat:** the headline 0.900 is almost entirely *recoverable publication lag* (residual at +4 only 0.022), the opposite composition to DRC's, where a much lower headline (0.740) carries a residual 2.5× as large (0.055).

---

## 5. Implied late counts (context only — not forecasts)

DRC cases: previous full week w/e 07-19 booked 460 ⇒ true ≈ 460/0.823 = **559**; × 1.22 growth ⇒ true onsets in 07-20…07-26 ≈ **680** (wide; 550–900). Applying the profile: ~0.245 × 680 ≈ **165** already in the 07-25 SitRep; **~345** arriving as late reports in week +1; ~82 at +2; ~27 at +3; ~14 at +4; **~37 still missing at +4**.

DRC deaths: w/e 07-19 booked 248 ⇒ true ≈ 248/0.78 = **318**; × ~1.20 ⇒ true deaths in the current week ≈ **380**. Then ~0.18 × 380 ≈ **68** booked at anchor; ~198 at +1; ~53 at +2; ~21 at +3; ~10 at +4; **~30 still missing at +4**.

Uganda: `new_confirmed_cases` = 0 for all 30 days to 07-21 ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements, useful for interpreting any single case that does appear, not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **The onset→booking lag is not directly measured anywhere in this repo.** There is no line list, no onset-date epidemic curve, no lab turnaround field. I built F(d) from (a) the isolation stock/flow residence of 2.5 days, (b) the 0–3-day report cadence including the current 3-day gap, and (c) validated the *result* against the single large observable backfill event (289 predicted-321 vs observed-289, §3.5). The level of the DRC headline is therefore only as good as that one validation; this is the largest single uncertainty and the reason the 90% band spans 0.580–0.870.
2. **The dump-excess baseline is a judgement.** Using 67/day instead of 80/day gives 302 excess cases; 125/day gives 244. The §3.3 deficit therefore ranges ~18%–22% rather than exactly 21.2%.
3. **One dump is a sample of size one.** The 2–4-week reconciliation cadence inferred from the 05-28, 06-30, 07-06 and 07-22 steps determines how much mass sits at +1 versus +2/+3. If INSP reconciles weekly from now on, `late_report_+1` is too low and `still_unreported_+1` too high; if the next batch slips past 08-02, the reverse.
4. **Testing scale-up cuts both ways.** The investigation queue growing at +302/day (3× the confirmation rate) both *accelerates* catch-up (more capacity) and *surfaces older backlog* (more old cases found), and the companion turning-point analysis notes confirmed-case growth (r ≈ 0.031/day) is nearly identical to investigation-volume growth (r ≈ 0.030/day) — so part of what looks like backfill recovery may be ascertainment expansion instead. My profile cannot separate these.
5. **`outdated_INSP_reports.csv` is ambiguous and I did not lean on it.** Superseded-PDF lags are 53 days (06-01 report, moved 07-24), 22 days (07-02 report, moved 07-24) and 70 days (05-19 report, moved 07-28). Read literally that implies a revision tail far beyond four weeks, which would raise `still_unreported_+4`. But these `moved_at` events may simply be the scraper's filename dedup rather than INSP republishing revised numbers, so they inform only the *direction* of the residual, not its size.
6. **Uganda is quantitatively conditional.** With an expected cohort of ~0, the Uganda fractions cannot be validated against anything in the data; they are driven by the observed 7-day publication lapse plus the strong-ascertainment indicators, and their practical implied counts are ≈ 0.
7. **Week convention.** DRC INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed (verified by calendar arithmetic against the Uganda metadata's "Tuesday, 21 July 2026"). The companion `numbers` run uses Saturday-anchored 7-day windows, so its weekly increments (e.g. 418 for 12–18 Jul) legitimately differ from mine (460 for 13–19 Jul); no conclusion here depends on which grid is chosen.
8. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — DRC cases 0.055 (90% 0.018–0.150), DRC deaths 0.080 (0.028–0.190), Uganda cases 0.022, Uganda deaths 0.027 — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment, which must come from `forecasts/underreporting/`.

---

## 7. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.505+0.120+0.040+0.020 = 0.685, +0.055 = **0.740** ✓;
  DRC deaths 0.520+0.140+0.055+0.025 = 0.740, +0.080 = **0.820** ✓;
  Uganda cases 0.760+0.090+0.020+0.008 = 0.878, +0.022 = **0.900** ✓;
  Uganda deaths 0.720+0.115+0.035+0.013 = 0.883, +0.027 = **0.910** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (checked term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.235 ≥ 0.115 ≥ 0.075 ≥ 0.055 ✓; DRC deaths 0.300 ≥ 0.160 ≥ 0.105 ≥ 0.080 ✓; Uganda cases 0.140 ≥ 0.050 ≥ 0.030 ≥ 0.022 ✓; Uganda deaths 0.190 ≥ 0.075 ≥ 0.040 ≥ 0.027 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = 36 data rows + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-07-26; +1…+4 → 2026-08-02 / 08-09 / 08-16 / 08-23, successive Sundays ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-07-25 / 2026-07-21) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, or `data/processed/outdated_INSP_reports.csv`. No remembered or external delay distribution was used; F(d) is constructed in §3.5 from in-repo stock/flow and cadence arithmetic and validated against the in-repo 07-22 dump ✓
