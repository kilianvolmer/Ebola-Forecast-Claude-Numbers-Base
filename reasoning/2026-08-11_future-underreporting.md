# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-11 (Tuesday; from run context — no clock available)
**Output CSV:** `forecasts/future_underreporting/2026-08-11.csv` (36 data rows + header; 18 per country). No prior file existed for this date, so no `_v2` suffix.
**Prior companion:** `reasoning/2026-08-04_future-underreporting.md` — used as a **prior to be updated, not copied**. §7 states exactly what the new week of data forced me to change and why, including one figure of the prior that the new data **revised away**.

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we now have, and how fast does it fill in?" It is **not** a four-week count forecast, and it is **not** the permanent undercount (`forecasts/underreporting/`). The only bridge to permanent underreporting is `still_unreported_fraction` at `+4` — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-08-08** (78 dated rows); plus `national_cumulative_recovered_cases`, `national_cumulative_suspected_cases`, `national_cumulative_suspected_deaths`, `national_suspected_cases_in_isolation`, `national_suspected_cases_under_investigation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator `latest_date`: cases **2026-08-08 / 4209**, deaths **2026-08-08 / 1916**, recovered **2026-08-08 / 828**, in-isolation **2026-08-08 / 595** — all four `downloaded_this_run: true`. But `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` are `downloaded_this_run: false` with `latest_date` **2026-08-04** (270 / 13393), and `national_cumulative_suspected_deaths` is still **2026-07-11 / 91**. `insp_fallback` for **2026-08-07** (SitRep N°85, `insp.cd/sitrep-n085-mvebdb-07-08-2026/`) has **`values: {}` — nothing extracted**. `insp_gap_fallbacks` add **2026-08-06** (SitRep N°84) with values cases `"5"`, deaths `"53"`, recovered `"3"`, suspected `"4"`, isolation `"2"` — an **extraction artifact**, and **2026-08-05** (SitRep N°83) with only `national_suspected_cases_under_investigation` = `"14673"` |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **unchanged from last week's read**; `new_confirmed_cases` = 0 on every date from 2026-06-22 to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Still **only two** dashboard snapshots, 2026-07-21 and 2026-07-28, **identical in all 16 fields**: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed_all_time 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, total_persons_tested 2482, travellers_screened 5465, inbound 2105, outbound 1714. **No new snapshot row was added this week** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_as_of_text` = "**Tuesday, 28 July 2026**", `dashboard_updated_relative` = "**Updated 10 days ago**" (was "7 days ago" last week), `case_series_start/end` 2026-05-15 → **2026-07-28**, `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` "20", `latest_total_persons_tested` "2482" |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged for a second week** — still exactly 3 superseded PDFs, newest `moved_at` 2026-07-28. No new supersession/republication event (§6.5) |
| `reasoning/2026-08-04_future-underreporting.md` | Prior. Its dump sizing is re-derived here (§3.2); its `r` = 1.08 and its 08-02 `under_investigation` = 14466 are both **overturned** by the new data (§3.4, §3.3) |
| `reasoning/2026-07-28_future-underreporting.md` | Second-order prior; used only as the structural analogue (its anchor also fell one day *before* the week end, as this week's does) |
| `forecasts/turning_points/2026-08-11.csv` | Calendar cross-check only: same `anchor_date` 2026-08-08 (DRC) / 2026-07-28 (Uganda) and same horizon dates 08-16 / 08-23 / 08-30 / **09-06**. No number below is copied from it |

**Authority / reconciliation.** DRC = INSP via the INRB mirror. Two disagreements had to be reconciled this week, both resolved in favour of the freshly-downloaded mirror series:

1. **2026-08-02 `national_suspected_cases_under_investigation`.** Last week's reasoning recorded **14466**, read from the SitRep N°80 PDF fallback. The combined CSV now carries **14050** for 08-02, sourced from the mirror's per-indicator series. That is a **downward revision of −416 (−2.9%)** on an already-published date. The mirror is the processed INSP series and is the one now in the combined file, so 14050 wins — and the episode is itself evidence (§3.3) that the *investigation-queue* indicator is revisable, unlike the confirmed cumulatives.
2. **2026-08-06.** The gap fallback returned cases 5 / deaths 53 / recovered 3 / isolation 2 — impossible as national cumulatives (deaths > cases; both below the 08-04 values). This is the **first non-monotone row in the whole file** and is plainly a table-parsing failure on SitRep N°84. The row is **excluded from every calculation below**. Excluding it, cases (8 → 4209), deaths (4 → 1916) and recovered (1 → 828) remain monotone non-decreasing over all rows.

Uganda = national MoH dashboard, single source, and this week it supplied **no new information at all**. Countries and metrics are kept strictly separate; no series were merged. **Basis:** confirmed cases and confirmed deaths only; suspected counts are used *as pipeline evidence about delay*, never added to any count.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a Thursday. Day-of-year offsets: Jan 31, Feb 28 (59), Mar 31 (90), Apr 30 (120), May 31 (151), Jun 30 (181), Jul 31 (212).
- **2026-08-08** = day 212 + 8 = **220**; (220 − 1) mod 7 = 219 − 217 = 2 ⇒ Thursday + 2 = **Saturday**.
- **2026-08-09** = day 221; (221 − 1) mod 7 = 220 − 217 = 3 ⇒ **Sunday** ✓ (a valid week-ending).
- **2026-08-11** = day 223; 222 − 217 = 5 ⇒ **Tuesday** ✓ (matches forecast_date being a Tuesday, as the two prior runs were).
- Independent check on the Uganda file: **2026-07-28** = day 209; 208 − 203 = 5 ⇒ **Tuesday**, exactly matching `dashboard_as_of_text` "**Tuesday, 28 July 2026**" ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (same as both priors).

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-08-09** (epi week Mon 2026-08-03 → Sun 2026-08-09). This is the most recent reporting week — the one that has just ended as of forecast_date 08-11 — and the cohort whose completeness is assessed.
- **`anchor_date` = 2026-08-08 for DRC** (newest usable DRC datum: cases 4209 / deaths 1916, mirror-fresh) and **2026-07-28 for Uganda** (`dashboard_as_of_date`; the case series also still ends 07-28). Anchors are country-specific and carried per row, because the two systems now differ by **11 days** in staleness and that difference *is* part of the answer.
- **Structural change from last week, and it dominates the DRC headline.** Last week the DRC anchor (08-02) fell **on** the week end, so all 7 cohort days had ≥ 0 days of observation. This week the anchor (08-08) falls **one day before** the week end (08-09), so the final cohort day has **zero** observation. Cohort-day ages at anchor: 08-03 → 5, 08-04 → 4, 08-05 → 3, 08-06 → 2, 08-07 → 1, 08-08 → 0, **08-09 → unobservable (F = 0)**. This is the same structural position as the 2026-07-28 run, and it mechanically pushes the headline back up (§7).
- **Horizons.** +1 = 2026-08-16, +2 = 2026-08-23, +3 = 2026-08-30, +4 = **2026-09-06** (successive Sundays; 08-09 + 7 = 08-16 ✓, 08-30 + 7 = 09-06 ✓ since August has 31 days). Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition (decisive for the level of the headline)

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 08-03 → 08-09, deaths that **occurred** in 08-03 → 08-09 — not of cases whose lab confirmation happened to be *booked* in that week. That is what makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Sensitivity to this choice, stated explicitly:** if the cohort were instead defined by *confirmation/booking date* ("by how much will the printed week-32 increment be revised?"), the DRC case figure would be ≈ **0.10–0.16**, not 0.750 — driven almost entirely by the single missing 08-09 report-day (1/7 of the week) plus the fact that the confirmed cumulatives are **never revised downward** (§3.6). Note this is *higher* than last week's booking-date sensitivity figure (0.02–0.05) precisely because 08-09 is unobserved. Anyone consuming this CSV as "revision of the printed increment" must use that figure, not the headline. The epidemiologically meaningful backfill question is necessarily occurrence-based.

### 2.4 Countries included / excluded

- **DRC — included.** Large, ongoing transmission: 4209 confirmed cases / 1916 confirmed deaths at 08-08.
- **Uganda — included per run context, with the caveat now stronger than ever.** `local_cases` = 5 alongside `imported_cases` = 15 ⇒ documented in-country onward transmission, so this is **not** a single-imported / medevac-only situation and is not excludable on those grounds. But it is almost certainly over: `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days**, the last case dated **2026-06-21**, which is **49 days** before the cohort week end 08-09 — more than two of the dashboard's own 21-day contact-follow-up periods (`contacts_completed_21_day_follow_up` = 821 of 831 listed = 98.80% closed), with `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and 18 recoveries + 2 deaths = 20 = every case resolved. **The expected true size of Uganda's current-week cohort is ≈ 0, so all Uganda fractions must be read as conditional on a case/death actually having occurred in 08-03 → 08-09.** Implied late counts ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no imported-case-only country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the ISO (Sunday-ending) grid

Cumulative confirmed read off `DRC_numerical_data_daily.csv` at each Sunday. 06-28 is absent from the file → midpoint of 06-27 (1274 / 360) and 06-29 (1333 / 399): cases (1274+1333)/2 = 1303.5 → **1304**; deaths (360+399)/2 = 379.5 → **380**. **08-09 is absent entirely**, so the current week is shown as its 6-day partial (08-03…08-08).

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
| 08-02 | 3802 | **540** | 1707 | **270** |
| **08-09 (current)** | **4209 @ 08-08** | **407 over 6 d** | **1916 @ 08-08** | **209 over 6 d** |

**Rates per day, the only fair comparison given the partial week:**
- cases: w/e 07-26 organic (839 − 296 dump excess, §3.2) = 543 / 7 = **77.6/day**; w/e 08-02 = 540/7 = **77.1/day**; w/e 08-09 (6 d) = 407/6 = **67.8/day**.
- deaths: w/e 07-26 organic (470 − 199) = 271 / 7 = **38.7/day**; w/e 08-02 = 270/7 = **38.6/day**; w/e 08-09 (6 d) = 209/6 = **34.8/day**.

Week-over-week ratios of booked rate: cases 77.1/77.6 = **0.994**, then 67.8/77.1 = **0.879**; deaths 38.6/38.7 = **0.997**, then 34.8/38.6 = **0.902**. **The booked series has moved from plateau to decline (~−12% cases, ~−10% deaths week-over-week).** Against a six-week history whose geometric mean week-over-week case ratio was (460/256)^(1/3) = 1.797^(1/3) = **1.216/week**, this is a decisive break.

**A crucial methodological note on the missing days.** Dates 08-05, 08-06 (artifact) and 08-07 carry no usable confirmed values, so only **3 of the 7 cohort days (43%)** have a usable published confirmed-case value, versus 5 of 7 (71%) for 07-27…08-02 and 30 of 33 (91%) for 07-01…08-02. **But the series is cumulative, so intra-week publication gaps do not destroy bookings** — the 08-08 value of 4209 embeds everything INSP booked through 08-08 regardless of whether 08-05/06/07 were published. The 407 six-day increment is therefore a valid increment; the gaps cost me *observation points*, not *counts*. This is why the cadence degradation enters below as an uncertainty widener and a tail-weight argument, not as a level shift.

### 3.2 The 2026-07-22 dump — re-derived, and no second dump in 17 days

Daily increments (differences of the cumulative columns; blocks spanning missing dates are flagged; the 08-06 artifact row is excluded, so 08-05…08-08 is read as one 4-day block):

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
| 07-30 | +245 over **3 d** (07-28, 07-29 unreported) = **81.7/day** | +100 / 3 d = **33.3/day** |
| 07-31 | +69 | +34 |
| 08-01 | +74 | +36 |
| 08-02 | +54 | +50 |
| 08-03 | +72 | +44 |
| 08-04 | +99 | +50 |
| **08-08** | **+236 over 4 d** (08-05, 08-06, 08-07 unusable) = **59.0/day** | **+115 / 4 d = 28.8/day** |

**Dump excess, re-derived with two weeks of subsequent baseline.** Pre-dump 07-18…07-21 case mean = (77+79+50+63)/4 = 269/4 = **67.3/day**; the two subsequent full weeks give 77.1/day and 67.8/day ⇒ a baseline band of ~67–77, take **73** ⇒ **excess ≈ 369 − 73 = 296 cases**. Deaths: 07-18…07-21 mean = (37+37+32+34)/4 = 138/4 = **34.5/day**; subsequent weeks 38.6 and 34.8 ⇒ baseline **37** ⇒ **excess ≈ 236 − 37 = 199 deaths**. (Last week's figures were 289 / 198 on a slightly different baseline; the sizing is stable to ±3%.)

What the dump measures:
1. **Batch lethality** 199/296 = **0.672**, versus cumulative 1916/4209 = 0.455 and the current week's incremental 209/407 = 0.514 ⇒ the backlog is strongly enriched in fatal / post-mortem-confirmed cases ⇒ **death backfill runs deeper than case backfill.**
2. **Relative depth at release**: 296/2536 = **11.7%** of pre-dump cumulative cases were unbooked, vs 199/1033 = **19.3%** of deaths — deaths carried a backlog **1.65×** as deep proportionally. This ratio anchors the deaths-vs-cases residual gap in §3.7.
3. **No second dump in the 17 days since.** Largest single-day case step after 07-25 is **+99** (08-04); the 4-day 08-05…08-08 block averages **59.0/day**, the *lowest* multi-day rate since early July. Deaths peak at +50. Nothing remotely like +369/+236. So the last week's backfill again arrived as a **trickle, not a batch**.
4. **Dump cadence, for the +1/+2 split.** Elevated joint case+death steps: 05-28/29, 06-29/30, 07-06, 07-22 ⇒ gaps **32, 7, 16 days**, mean **18.3 d**. From 07-22 the next batch was due ≈ **08-09**, with the observed spacing range putting it anywhere from 07-29 to **08-23**. At the anchor, **17 days have elapsed with no batch** — i.e. a reconciliation dump is now at/just past its central due date, which raises the chance it lands inside horizon **+1** (08-10…08-16) rather than +2 (08-17…08-23). This is the main reason I keep a large `late_report_+1` despite slowing it below the raw curve.

### 3.3 Right-truncation / backlog depth at the anchor

- **The investigation queue has stopped exploding — the single biggest change from last week.** `national_suspected_cases_under_investigation`: 12010 (07-25) → 12122 (07-26) → 13882 (07-27) → 13988 (08-01) → **14050 (08-02, revised down from the 14466 in last week's reasoning)** → 14300 (08-03) → **13393 (08-04)** → **14673 (08-05)**; no value after 08-05 (the mirror file is `downloaded_this_run: false`, `latest_date` 2026-08-04). The series is now **noisy and revisable** (±~1000 day-to-day; a −416 revision on an already-published date), so I use block means rather than endpoints: mean(07-25, 07-26, 07-27) = (12010+12122+13882)/3 = 38014/3 = **12671.3** centred ≈ 07-26; mean(08-01…08-05, 5 values) = (13988+14050+14300+13393+14673)/5 = 70404/5 = **14080.8** centred ≈ 08-03. Difference **+1409.5 over 8 days = +176.2/day**. Confirmations over the same 07-26 → 08-03 span: 3874 − 3262 = 612 / 8 = **76.5/day**. **Ratio = 176.2 / 76.5 = 2.30 unresolved-added per case-confirmed**, down from **3.39** on the equivalent 07-25 → 08-02 window recomputed with the revised 14050 ((14050−12010)/8 = 255/day vs 602/8 = 75.3/day). Last week's headline 4.08 was inflated by the since-revised 14466. **The queue ratio has roughly halved** — the strongest single argument this week for a lighter slow tail and a smaller residual.
- **Suspect inflow is falling.** Daily `national_cumulative_suspected_cases` (non-monotone ⇒ a *periodic* count despite the name, §3.6): 08-03 = 301, 08-04 = 270 ⇒ mean **285.5/day**, against the prior week's 07-26…08-02 mean of 1844/6 = **307.3/day** ⇒ **−7.1%**. Only two usable values, so this is weak but directionally consistent with the rest.
- **The fast lane is intact and marginally faster.** `national_suspected_cases_in_isolation`: 707 (08-02) → 717 (08-03) → 674 (08-04) → **595 (08-08)**; mean over the three usable cohort-week values = (717+674+595)/3 = 1986/3 = **662.0**, and the stock has fallen **−15.8%** from 707 in six days and **−23.0%** from 773 (07-25) in 14 days. Little's law with the 285.5/day inflow: mean residence = **662.0 / 285.5 = 2.32 days** (prior week 726.8/307.3 = 2.37 d; the week before 773/303.9 = 2.5 d). So for a suspect who reaches an isolation unit, classification still takes ~2.3 days, improving slightly each week — the 1–2-week fast catch-up component is healthy.
- **Publication / extraction reliability has degraded sharply, and this is the countervailing evidence.** Three separate in-repo signals inside the cohort week: (a) **SitRep N°85 of 2026-08-07 exists** (`post_url`, `pdf_url` both present) but its fallback carries **`values: {}`** — nothing was extracted, and no 08-07 row exists in the combined CSV; (b) **SitRep N°84 of 2026-08-06** produced the impossible 5 / 53 / 3 / 4 / 2 artifact; (c) **SitRep N°83 of 2026-08-05** yielded only the investigation-queue field. Mean days-to-next-usable-publication for the observable cohort days (08-03→0, 08-04→0, 08-05→3, 08-06→2, 08-07→1, 08-08→0) = 6/6 = **1.0 day**, versus **0.43 days** last week; and the seventh day (08-09) has no publication at all. Per §3.1 this does not reduce the cumulative increment, but it does mean the *observed* series is a noisier read of INSP's own booking, and it is why I widen intervals and do not push the residual all the way down to what the queue improvement alone would suggest.
- **Death-reporting channel has degraded further.** `national_cumulative_suspected_deaths` has had **no value since 2026-07-11 (91)** — now **28 days** of non-publication (was 22 last week) — and it appears in `missing_columns` for the 08-05, 08-06 and 08-07 fallbacks. Direct in-repo evidence that death accounting is the weaker, slower channel.
- **Cohort maturation in the crude CFR — still rising, at ~82% of last week's pace.** 1405/3200 = 0.4391 (07-25) → 1707/3802 = 0.4490 (08-02) → 1751/3874 = 0.4520 (08-03) → 1801/3973 = 0.4533 (08-04) → **1916/4209 = 0.4552 (08-08)**. The 07-25 → 08-02 leg: (0.4490/0.4391)^(1/8) − 1 = (1.02255)^(1/8) − 1 = **+0.279%/day relative**. The 08-02 → 08-08 leg: (0.4552/0.4490)^(1/6) − 1 = (1.01381)^(1/6) − 1 = **+0.229%/day**. Deaths are *still* being matched onto already-counted cases at nearly the previous pace ⇒ retrospective death attribution is ongoing, not finished.
- **The current week's bookings are more death-enriched than the stock.** Incremental CFR 209/407 = **0.514** vs cumulative 0.455 and vs last week's incremental 270/540 = 0.500 — i.e. death backfill is still flowing in disproportionately.
- **Pending-outcome reservoir still growing in absolute terms.** Confirmed cases with no recorded outcome = cases − deaths − recovered: 3802 − 1707 − 727 = **1368** (08-02) → 4209 − 1916 − 828 = **1465** (08-08), i.e. **+97 in 6 days (+16.2/day)**; as a share, 36.0% → **34.8%** (falling). Recovered increments: 828 − 727 = 101 over 6 d = **16.8/day**, down from 19.5/day (07-25 → 08-02). So outcome ascertainment continues but has slowed slightly, while the unresolved pool keeps growing — a standing reservoir of deaths yet to be attributed.

### 3.4 Resolving the trend (how much truncation to assign) — `r` now below 1

Two readings of §3.1's newly *declining* booked series, weighed on in-repo evidence only:

| Reading | Supporting evidence | Against |
|---|---|---|
| **Genuine decline** (r ≈ 0.88–0.95) | booked rate 77.1 → 67.8 cases/day and 38.6 → 34.8 deaths/day; isolation stock 707 → 595 (−15.8% in 6 d, −23.0% in 14 d); suspect inflow 307.3 → 285.5/day; investigation-queue ratio halved 3.39 → 2.30; residence improved 2.37 → 2.32 d; no dump needed in 17 days | the decline coincides exactly with the worst publication week of the outbreak (3/7 usable days, one artifact, one empty extraction) |
| **Reporting-side degradation masquerading as decline** (true r ≈ 1.0–1.1) | SitRep N°85 extracted nothing; SitRep N°84 produced an impossible row; suspected-deaths dark 28 days; queue indicators 4 days staler than case indicators; the −416 revision shows the queue field is unreliable | the cumulative series is immune to intra-week gaps (§3.1), so the 407 is a real 6-day increment; and the isolation-stock fall is an independent, mechanically different signal pointing the same way |

I therefore take **`r` = 0.95/week central**, 90% range **0.82–1.12** (daily factor g = 0.95^(1/7) = exp(−0.051293/7) = exp(−0.007328) = **0.99270**). The degradation reading is expressed not as a level shift but as (a) wider intervals, (b) a residual kept above what the queue improvement alone would give, and (c) the upper half of the headline interval (hi90 0.858 for cases).

### 3.5 Daily reporting curve F(d) for DRC cases, and its validation

Let F(d) = P(an occurrence is booked in a SitRep within d days). Calibrated to: isolation residence **2.32 d** + care-seeking + the anchor's 1-day shortfall ⇒ median ≈ **4.5 days**; a slow tail set by the improved **2.30×** investigation-queue ratio; a small permanent residual. Relative to last week's curve this is **marginally faster with a marginally lighter tail** (justification: residence 2.37 → 2.32 d, queue ratio 3.39 → 2.30, no dump in 17 days, isolation stock −23%):

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .028 | .088 | .20 | .34 | .48 | .59 | .68 |

continuing .74 .785 .820 .848 .870 .887 .900 (d = 7…13); .910 .918 .925 .931 .936 .940 .944 (14…20); .947 .950 .952 .954 .956 .957 .958 (21…27); .959 .960 .961 .962 .962 .963 .963 (28…34).

**Growth weights.** Cohort days 08-03 (i = 0) … 08-09 (i = 6), w_i = g^i with g = 0.99270:
w = 1.000000, 0.992700, 0.985453, 0.978260, 0.971120, 0.964031, 0.956994; **Σw = 6.848558**.

**On-time fraction at the actual anchor (08-08).** Ages 5, 4, 3, 2, 1, 0 for 08-03…08-08 and **no observation for 08-09 (F = 0)**:
.59(1) + .48(0.992700) + .34(0.985453) + .20(0.978260) + .088(0.971120) + .028(0.964031) + 0(0.956994)
= 0.590000 + 0.476496 + 0.335054 + 0.195652 + 0.085459 + 0.026993 + 0 = **1.709654**; / 6.848558 = **0.2496**.
⇒ **`unreported_this_week` = 1 − 0.250 = 0.750.**

*Robustness of that level to the curve choice:* re-running the same weights with **last week's** (slightly slower) curve gives numerator 0.58 + 0.466569 + 0.325200 + 0.185869 + 0.077690 + 0.024101 = 1.659429; /6.848558 = 0.2423 ⇒ 0.758. So the 0.750 is driven by the **anchor position**, not by the curve tweak (±0.008).

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4):
- **+1** (F = .900 .887 .870 .848 .820 .785 .740): 0.900000 + 0.880525 + 0.857344 + 0.829564 + 0.796318 + 0.756764 + 0.708176 = **5.728691**; /6.848558 = **0.8365** ⇒ still 0.1635
- **+2** (.944 .940 .936 .931 .925 .918 .910): 0.944000 + 0.933138 + 0.922384 + 0.910760 + 0.898286 + 0.884980 + 0.870864 = **6.364412**; /6.848558 = **0.9294** ⇒ still 0.0706
- **+3** (.958 .957 .956 .954 .952 .950 .947): 0.958000 + 0.950014 + 0.942093 + 0.933260 + 0.924506 + 0.915829 + 0.906273 = **6.529975**; /6.848558 = **0.9536** ⇒ still 0.0464
- **+4** (.963 .963 .962 .962 .961 .960 .959): 0.963000 + 0.955970 + 0.948006 + 0.941086 + 0.933246 + 0.925470 + 0.917757 = **6.584535**; /6.848558 = **0.9615** ⇒ still 0.0386

Pure-curve increments: late +1 = 0.750 − 0.1635 = **0.5865**, +2 = **0.0929**, +3 = **0.0242**, +4 = **0.0078**, residual **0.0386**. (Sum 0.7114 + 0.0386 = 0.750 ✓)

**Validation — decompose the observed 407 and test the prior's +1 prediction.**
With incidence near-flat (r = 0.95) and F(∞) = 0.963, steady-state bookings/day = 0.963 × I. Observed 407/6 = **67.8/day** ⇒ I ≈ 67.8/0.963 = **70.4/day**, referring to incidence centred ~5–6 days before the booking days, i.e. ~07-31. Rolling forward to 08-03 at g per day: I(08-03) ≈ 70.4 × 0.99270^3 = 70.4 × 0.97826 = **68.9/day** ⇒ **true cohort ≈ 68.9 × 6.848558 = 472**. Taking the no-lag-shift variant instead (I(08-03) = 70.4/0.97826 = 71.96) gives 493. **Adopt ≈ 480 true cases** in 08-03…08-09 (range ~470–495 before r uncertainty).
Then on-time-in-report from this cohort = 0.2496 × 480 = **120** cases, so of the **407** booked in 08-03…08-08, ≈ **287 (70.5%) were late reports for earlier cohorts** = **47.8/day of trickle backfill**, and no single day shows a spike (max +99) — the trickle is confirmed quantitatively.
**Testing last week's +1.** The 08-04 run predicted `late_report_+1` = 0.425 of a true w/e 08-02 cohort. Re-estimating that cohort with the *new* r: c = Σ p(k) r^(−k) with p = (0.335, 0.425, 0.140, 0.043, 0.014) and r = 0.95 ⇒ c = 0.335 + 0.425/0.95 + 0.140/0.9025 + 0.043/0.857375 + 0.014/0.814506 = 0.335 + 0.447368 + 0.155125 + 0.050153 + 0.017188 = **1.005** (a value slightly above 1 is expected when incidence declines, because a week's bookings draw on older, larger cohorts) ⇒ true w/e 08-02 cohort ≈ 540/1.005 = **537** (not the 605 the prior stated with r = 1.08). Predicted late cases from that one cohort in 08-03…08-09 = 0.425 × 537 = **228**, against ≈ **287** of total observed backfill from *all* cohorts in the 6 observed days (≈ 335 scaled to 7 days). So one cohort accounts for ~68–80% of observed backfill, leaving a plausible ~20–32% for older cohorts. **Last week's downward revision of +1 (0.505 → 0.425) is validated; it is no longer over-predicting the whole backfill as the 07-28 run did.** But it remains at the fast end, which is why I again shade the raw curve's +1 downward rather than accept 0.5865.

### 3.6 From F to the reported quantities — DRC cases

Two adjustments to the pure curve, each with its cited evidence:

1. **Slow the +1 arrival** from the curve's 0.5865 to **0.530**. Evidence: the §3.5 validation (curve-based +1 values have over-predicted in each of the last two runs); the investigation queue still adding 2.30 unresolved per confirmation, which a 47.8/day trickle cannot clear; and the demonstrated publication fragility inside the cohort week (N°85 empty, N°84 corrupt), which can delay the immediate post-week catch-up.
2. **Move the freed 0.0565 to +2/+3/+4 and keep the residual at the curve's level (0.040 vs curve 0.0386)** — the queue-ratio halving and the 17 dump-free days justify not inflating the tail, while the reporting-side degradation and the persistent insecure-zone drag justify not cutting it below the curve.

| quantity | +1 (08-16) | +2 (08-23) | +3 (08-30) | +4 (09-06) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.530** | **0.130** | **0.037** | **0.013** |
| `still_unreported_fraction` (cumulative) | **0.220** | **0.090** | **0.053** | **0.040** |

Coherence: 0.530 + 0.130 + 0.037 + 0.013 = 0.710; 0.710 + 0.040 = **0.750** = `unreported_this_week` ✓. Cumulative: 0.750 − 0.530 = 0.220; − 0.130 = 0.090; − 0.037 = 0.053; − 0.013 = 0.040 ✓ (non-increasing ✓).

**Intervals on the headline** come from the median onset→booking lag, re-running the §3.5 growth-weighted anchor arithmetic (with 08-09 still at F = 0) on steeper/flatter curves:
- median lag **3 d** (F(0…5) ≈ .05 .14 .29 .50 .63 .72): numerator = 0.720000 + 0.625401 + 0.492727 + 0.283695 + 0.135957 + 0.048202 = 2.305982; /6.848558 = 0.3366 ⇒ unreported **0.663**
- median lag **7 d** (F(0…5) ≈ .015 .05 .12 .21 .31 .42): numerator = 0.420000 + 0.307737 + 0.206945 + 0.117391 + 0.048556 + 0.014460 = 1.115089; /6.848558 = 0.1628 ⇒ unreported **0.837**

⇒ 90% **[0.650, 0.858]** (lo just below the fast case for the "genuine decline + 2.32 d fast lane" reading; hi just above the slow case for the reporting-degradation reading of §3.4), 50% **[0.715, 0.788]**. The +1 interval stays wide (90% [0.350, 0.680]) because whether the overdue reconciliation batch lands by 08-16 or slips to 08-23 is close to a coin flip on the observed 7–32-day dump spacing (17 days elapsed at anchor).

**Note on non-revision (bears on §2.3).** Excluding the 08-06 artifact, cases, deaths and recovered are **monotone non-decreasing over every row** (cases 8 → 4209, deaths 4 → 1916, recovered 1 → 828). INSP never revises a published confirmed cumulative down; all correction arrives as forward additions. The *non-confirmed* fields behave differently: `national_cumulative_suspected_cases` is non-monotone (…301, 270) confirming it is a *periodic* count, and `national_suspected_cases_under_investigation` was **revised down by 416 on 08-02** and swings ±~1000 day-to-day. Those fields are used only as inflow/queue rates, never as counts.

### 3.7 DRC deaths

Same construction with a slower curve F_d (median ≈ **6 days**). Justification, every item from §3.2–§3.3: batch CFR **0.672** inside the 07-22 dump vs 0.455 cumulative; dump depth 19.3% of deaths vs 11.7% of cases (**1.65×**); `national_cumulative_suspected_deaths` unpublished **28 days** and in `missing_columns` for the 08-05/06/07 fallbacks; crude CFR still climbing at +0.229%/day relative; the current week's incremental CFR 0.514 > cumulative 0.455; and **1465** confirmed cases with no recorded outcome at 08-08 (up +97 from 08-02).

F_d: .018 .055 .13 .23 .34 .45 .545 (d = 0…6); .615 .675 .720 .755 .783 .805 .823 (7…13); .838 .850 .861 .870 .878 .885 .891 (14…20); .896 .901 .905 .909 .912 .915 .918 (21…27); .920 .922 .924 .926 .928 .929 .930 (28…34). (Kept at last week's shape: the queue improvement argues for a lighter tail, the 28-day-dark suspected-deaths channel argues against; they offset.)

At the anchor (ages 5…0 plus 08-09 at F = 0, same weights):
.450(1) + .340(0.992700) + .230(0.985453) + .130(0.978260) + .055(0.971120) + .018(0.964031) + 0
= 0.450000 + 0.337518 + 0.226654 + 0.127174 + 0.053412 + 0.017353 = **1.212111**; /6.848558 = **0.1770** ⇒ `unreported_this_week` ≈ **0.823**.

Cumulatives:
- **+1** (F_d = .823 .805 .783 .755 .720 .675 .615): 0.823000 + 0.799124 + 0.771610 + 0.738586 + 0.699206 + 0.650721 + 0.588551 = **5.070798**; /6.848558 = **0.7404** ⇒ still 0.260
- **+2** (.891 .885 .878 .870 .861 .850 .838): 0.891000 + 0.878540 + 0.865228 + 0.851086 + 0.836134 + 0.819426 + 0.802961 = **5.944375**; /6.848558 = **0.8680** ⇒ still 0.132
- **+3** (.918 .915 .912 .909 .905 .901 .896): 0.918000 + 0.908321 + 0.898733 + 0.889238 + 0.878864 + 0.868592 + 0.857467 = **6.219215**; /6.848558 = **0.9081** ⇒ still 0.092
- **+4** (.930 .929 .928 .926 .924 .922 .920): 0.930000 + 0.922218 + 0.914500 + 0.905869 + 0.897315 + 0.888837 + 0.880434 = **6.339173**; /6.848558 = **0.9256** ⇒ still 0.074

Pure-curve increments: +1 = 0.563, +2 = 0.128, +3 = 0.040, +4 = 0.018, residual 0.074.

Slowed for lumpiness and the dark suspected-death channel exactly as in §3.6 (retrospective death attribution is the most batch-driven component in this dataset — **199 of the 236 deaths booked on 07-22 were backfill**), with the residual set to **0.072** so that the deaths:cases residual ratio 0.072/0.040 = **1.80×** sits just above the **1.65×** depth ratio the dump measured directly (the excess reflecting the 28-day-dark suspected-death channel):

| quantity | +1 (08-16) | +2 (08-23) | +3 (08-30) | +4 (09-06) |
|---|---|---|---|---|
| `late_report_fraction` | **0.505** | **0.165** | **0.055** | **0.026** |
| `still_unreported_fraction` | **0.318** | **0.153** | **0.098** | **0.072** |

Coherence: 0.505 + 0.165 + 0.055 + 0.026 = 0.751; + 0.072 = **0.823** ✓; cumulative 0.823 − 0.505 = 0.318 → 0.153 → 0.098 → 0.072 ✓.
Headline interval: the case curve (median 4.5 d) applied to deaths ⇒ 0.750; a median-9-day curve (F_d(0…5) ≈ .010 .035 .085 .15 .23 .31) ⇒ numerator 0.310000 + 0.228321 + 0.147818 + 0.083152 + 0.033989 + 0.009640 = 0.812920; /6.848558 = 0.1187 ⇒ **0.881**. ⇒ 90% **[0.735, 0.895]**, 50% **[0.790, 0.855]**.

Deaths sit **0.073 above cases** at horizon 0 (0.823 vs 0.750) and carry a residual **1.80×** as large — an independent reconstruction of the 1.65× depth the 07-22 dump measured. That near-agreement is not forced and serves as an internal check.

---

## 4. Uganda — truncation and delay-shape evidence

**Uganda contributed no new data this week, and the anchor now precedes the entire cohort week.** `numerical_data_uganda_cases.csv` still ends **2026-07-28** with **66 rows** (identical to last week's read); `numerical_data_uganda_numerical_values.csv` still has only the 07-21 and 07-28 snapshots, **identical in all 16 fields**; `dashboard_as_of_date` is still 2026-07-28. The only field that moved is `dashboard_updated_relative`, from "**Updated 7 days ago**" to "**Updated 10 days ago**" — i.e. the freeze is confirmed and lengthening. (Note the internal tension: 07-28 + 10 = 08-07, so the relative string suggests the Uganda scrape in this run executed around 08-07 rather than on forecast_date 08-11; either way the *content* is unchanged since 07-28, and I take `anchor_date` = **2026-07-28**, the date the data itself supports.)

**Hard structural floor from day-coverage.** Anchor 07-28 vs cohort week 08-03 → 08-09: **all seven cohort days lie after the anchor**, so **0/7 are observable** and the literal value of `unreported_this_week` is **1.000**. Last week 2 of 7 days were covered (floor 5/7 = 0.714); this week the floor is **7/7 = 1.000**. Because the brief requires avoiding the 1.00 extreme — and because there is genuine probability that a dashboard refresh not captured by this run's scrape already holds part of the cohort week (the "10 days ago" string is coarse, and the historical cadence was near-daily: 66 rows over 05-15 → 07-28 = 75 days ⇒ only 9 missing days, all in 05-16…05-23 plus 06-10, with **no gaps at all from 06-11 to 07-28**) — I adopt **0.975** for cases, 90% **[0.910, 0.996]**, 50% **[0.955, 0.988]**. **Read this as "essentially all of it, by construction", not as a fitted estimate.**

**Ascertainment itself is strong, which is why the backfill is fast and the residual small** (all as-of the frozen 07-21/07-28 panel): `total_persons_tested` 2482 for 20 cases = **124.1 tests per confirmed case**; `alerts_verified` 594 / `total_alerts` 604 = **98.34%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%**; `travellers_screened` 5465 ⇒ active point-of-entry detection, consistent with 15 of 20 cases caught as importations. (`inbound` 2105 + `outbound` 1714 = 3819 ≠ 5465, so `travellers_screened` must include other categories; I use only the headline 5465 and do not lean on the split.) The freeze is therefore an interruption in an otherwise reliable system, expected to be made good — hence nearly all of the 0.975 is *recoverable publication lag*, with only 0.022 residual at +4. But the freeze is now 10+ days, the longest interruption in the series, so I push slightly less mass into +1 than last week and raise the residual slightly (0.020 → 0.022).

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.975 | 0.770 | 0.135 | 0.036 | 0.012 | 0.205 | 0.070 | 0.034 | **0.022** |
| deaths | 0.980 | 0.735 | 0.160 | 0.042 | 0.015 | 0.245 | 0.085 | 0.043 | **0.028** |

Coherence: cases 0.770 + 0.135 + 0.036 + 0.012 = 0.953, + 0.022 = **0.975** ✓ (0.975 − 0.770 = 0.205 → 0.070 → 0.034 → 0.022 ✓). Deaths 0.735 + 0.160 + 0.042 + 0.015 = 0.952, + 0.028 = **0.980** ✓ (0.980 − 0.735 = 0.245 → 0.085 → 0.043 → 0.028 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution, and a death must be preceded by a case confirmation). But with `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline in Uganda at all** — the death numbers are, even more than the case numbers, conditional on a new infection occurring first.

**Read the Uganda column with its caveat:** the headline 0.975 is almost entirely *recoverable publication lag* (residual at +4 only 0.022), the opposite composition to DRC's, where a lower headline (0.750) carries a residual **1.8×** as large (0.040).

---

## 5. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 08-03…08-09 ≈ **480** (§3.5; range ~470–495 before r uncertainty, and r ∈ [0.82, 1.12] widens it to roughly 430–540). Applying the adopted profile: ≈ 0.250 × 480 = **120** already in the 08-08 SitRep; **≈ 254** arriving as late reports in week +1 (by 08-16); ≈ **62** at +2; ≈ **18** at +3; ≈ **6** at +4; **≈ 19 still missing at +4**. (120 + 254 + 62 + 18 + 6 + 19 = 479 ≈ 480 ✓)
Cross-check: 120 on-time out of the 407 booked in 08-03…08-08 leaves **287** of backfill for earlier cohorts = **47.8/day**, matching §3.5's independent trickle estimate ✓.

**DRC deaths.** Booked in 08-03…08-08 = **209** over 6 days = 34.8/day; F_d(∞) = 0.930 ⇒ I_d ≈ 34.8/0.930 = **37.4/day** referring to ~07-30 ⇒ I_d(08-03) ≈ 37.4 × 0.99270^4 = 37.4 × 0.97112 = **36.3/day** ⇒ true cohort ≈ 36.3 × 6.848558 = **249**, take **250**. Then ≈ 0.177 × 250 = **44** booked at anchor; **≈ 126** at +1; ≈ **41** at +2; ≈ **14** at +3; ≈ **7** at +4; **≈ 18 still missing at +4**. (44 + 126 + 41 + 14 + 7 + 18 = 250 ✓)
Internal check: implied true death:case ratio 250/480 = **0.521**, against the observed incremental 209/407 = 0.514, the cumulative 0.455 and the dump's 0.672 — sitting sensibly just above the printed increment and well below the backlog's lethality.

**Uganda.** `new_confirmed_cases` = 0 on all 37 days 06-22 → 07-28, last case 06-21 (49 days before the cohort week end), all 20 cases resolved, 0 admissions, 0 active contacts ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements — useful for interpreting any single case that does appear — not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **Is the decline real, or is it the reporting system failing? This is the dominant uncertainty this week and it is genuinely unresolved.** Booked rates fell 77.1 → 67.8 cases/day and 38.6 → 34.8 deaths/day (§3.1) in exactly the week when SitRep N°85 yielded **no extractable values**, SitRep N°84 produced an **impossible row** (5 cases / 53 deaths), and only **3 of 7 days** carried a usable confirmed value. The counter-argument that saves the decline reading is mechanical: the series is *cumulative*, so intra-week gaps cannot suppress the 6-day increment (§3.1), and the isolation stock's independent −23% fall over 14 days points the same way. If instead the decline is a booking slowdown, the headline sits near hi90 0.858 and the true cohort is well above 480. I carry r = 0.95 with a 90% range 0.82–1.12 and let the intervals absorb it.
2. **The 08-06 artifact and the 08-07 extraction failure are a warning about the whole pipeline.** For the first time the combined file contains a row (08-06: 5 / 53 / 3 / 4 / 2) that is arithmetically impossible as a cumulative. I excluded it, and I read 08-05…08-08 as one 4-day block. If similar corruption has silently affected values I *did* use — most plausibly the 08-08 anchor itself — every level below shifts. The 08-08 values are `downloaded_this_run: true` from the mirror, which is the best available assurance, but it is not proof.
3. **The onset→booking lag is still not directly measured anywhere in this repo.** No line list, no onset-date epidemic curve, no lab turnaround field. F(d) is built from (a) isolation stock/flow residence **2.32 d**, (b) the anchor's 1-day shortfall and the cohort week's 1.0-day mean publication delay, and (c) validated *as a result* against the decomposition of the 407 (§3.5). The level of the DRC headline is only as good as that validation — though note the headline is dominated by anchor position, not curve shape (±0.008 between this week's and last week's curves).
4. **The +1/+2 split rests on one dump-spacing sample of three gaps** (32, 7, 16 days, mean 18.3). At the anchor, 17 dump-free days have elapsed, so a reconciliation batch is at/just past its central due date. If INSP reconciles inside 08-10…08-16, `late_report_+1` (0.530) is too low and `still_unreported_+1` (0.220) too high; if it slips past 08-16, the reverse. This drives the wide 90% [0.350, 0.680] on `late_report_+1`.
5. **A revision I discovered rather than predicted: the 08-02 investigation-queue value moved 14466 → 14050 (−416).** Last week's headline "queue growing at 4.08× confirmations" was partly an artefact of the pre-revision figure; recomputed on the revised series the equivalent ratio was 3.39, and this week it is 2.30. That is a large enough correction to have changed my tail weight, and it means the queue indicator should be treated as revisable and read only in block means. Related: the queue and suspected-case mirror files are `downloaded_this_run: false` and stop at **08-04**, four days staler than the case/death files, so the most recent queue evidence is itself lagged.
6. **`outdated_INSP_reports.csv` is unchanged for a second week and I did not lean on it.** Still exactly 3 rows, newest `moved_at` 2026-07-28 ⇒ **no republication event in two weeks**, weakly favouring a small residual. Read literally, the earlier supersession lags (53 d, 22 d, 70 d) would imply a revision tail well beyond four weeks and a larger `still_unreported_+4`, but these `moved_at` events may be scraper filename dedup rather than INSP reissuing revised numbers, so they inform only the *direction* of the residual.
7. **Trickle vs batch may be mis-read.** Seventeen dump-free days could mean the pipeline has caught up (⇒ residual 0.040 too high) or that a *larger* batch is accumulating behind a ~14000-deep queue (⇒ too low). The two are indistinguishable in a report-date-only series.
8. **Testing / surveillance scale cuts both ways, and this week it may be scaling *down*.** Suspect inflow fell 307.3 → 285.5/day and the isolation stock fell 23% in 14 days. Reduced surveillance intensity would both slow catch-up (less capacity to work the queue) and reduce apparent incidence, which my profile cannot separate from genuine epidemic decline or from backfill recovery.
9. **Uganda is quantitatively conditional and its evidence is now entirely stale.** The anchor (07-28) precedes the whole cohort week, so the literal headline is 1.000 and my 0.975 is a deliberate non-extreme encoding, not a fitted value. With an expected cohort of ≈ 0 and a dashboard frozen 10+ days, nothing can be validated. If the next refresh confirms Uganda has passed its end-of-outbreak criterion (last case 06-21, 49 days before the cohort week end; 98.80% of listed contacts have completed 21-day follow-up), the whole Uganda block becomes moot rather than wrong.
10. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed (verified by calendar arithmetic against the Uganda metadata's "Tuesday, 28 July 2026"). `forecasts/turning_points/2026-08-11.csv` uses the same 08-08 / 07-28 anchors and the same horizon Sundays 08-16 / 08-23 / 08-30 / 09-06, so this week's runs are calendar-aligned.
11. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — DRC cases **0.040** (90% 0.012–0.115), DRC deaths **0.072** (0.022–0.165), Uganda cases **0.022** (0.006–0.085), Uganda deaths **0.028** (0.008–0.100) — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment, which must come from `forecasts/underreporting/`.

---

## 7. What changed from the prior (`reasoning/2026-08-04_future-underreporting.md`)

| quantity | prior (w/e 08-02) | now (w/e 08-09) | driver, with evidence |
|---|---|---|---|
| DRC cases `unreported_this_week` | 0.670 | **0.750** | Almost purely **mechanical and reversed from last week**: the anchor moved from *on* the week end (08-02) back to *one day before* it (08-08), so cohort day 08-09 has zero observation (ages 5…0 plus one blind day, vs 6…0 last week). Re-running the *prior's own* F on the new anchor gives 0.758; my marginally faster curve gives **0.750**. Structurally identical to the 07-28 run's 0.740. |
| DRC cases `late_report_+1` | 0.425 | **0.530** | Same mechanics: the mass that would have been booked on 08-09 now arrives in week +1. The raw curve gives 0.5865; I shade it to 0.530 because curve-based +1 values over-predicted in both prior runs (§3.5) and because publication inside the cohort week was demonstrably fragile. |
| DRC cases `still_unreported_+4` | 0.048 | **0.040** | **Investigation-queue ratio roughly halved** (3.39 → 2.30 on comparable windows, §3.3), residence improved 2.37 → 2.32 d, isolation stock −23% in 14 d, 17 dump-free days, no republication event in two weeks. Partly offset by the cohort week's publication failures, so I stop at the raw curve's 0.0386 rather than going lower. |
| DRC deaths `unreported_this_week` | 0.750 | **0.823** | Same anchor-position mechanics; plus the current week's incremental CFR 209/407 = **0.514** exceeds both the cumulative 0.455 and last week's incremental 0.500 ⇒ death backfill is still flowing in disproportionately. |
| DRC deaths `still_unreported_+4` | 0.080 | **0.072** | Small improvement from the queue-ratio halving, deliberately limited: `national_cumulative_suspected_deaths` is now dark **28 days** (was 22) and the no-outcome reservoir grew +97 to **1465**. Set so the deaths:cases residual ratio is **1.80×**, just above the 07-22 dump's directly measured **1.65×** depth ratio. |
| growth factor `r` used for weighting/conversion | 1.08/week (90% 1.00–1.22) | **0.95/week** (90% 0.82–1.12) | Booked rates fell 77.1 → 67.8 cases/day and 38.6 → 34.8 deaths/day; isolation stock 707 → 595; suspect inflow 307.3 → 285.5/day (§3.1, §3.4). The plateau the prior identified has turned into a decline. |
| `c` = booked/true (cases) | 0.893 | **≈ 1.005** for the *prior's* w/e 08-02 cohort re-scored at r = 0.95 | Direct consequence of r < 1: a week's bookings draw on older, larger cohorts, so booked can exceed true-of-week. This revises the prior's estimated w/e 08-02 true cohort from **605 down to ≈ 537** — a correction to the prior, not a new forecast. |
| DRC dump excess (07-22) | 289 cases / 198 deaths | **296 cases / 199 deaths** | Re-derived with a two-week baseline band (67–77 cases/day, 34.5–38.6 deaths/day) rather than a single assumed 80/38. Stable to ±3%; sizing survives a second out-of-sample week. |
| DRC 08-02 `under_investigation` | 14466 (SitRep N°80 PDF fallback) | **14050** (mirror) | **Overturned by a downward revision of −416** now visible in the combined CSV. Cascades into the queue-ratio recomputation (4.08 → 3.39 → 2.30). |
| Uganda cases `unreported_this_week` | 0.890 | **0.975** | Structural: last week 2 of 7 cohort days were covered (floor 0.714); this week the anchor (07-28) precedes the **entire** cohort week ⇒ 0 of 7 covered, literal floor **1.000**. 0.975 is the intentionally non-extreme encoding. |
| Uganda deaths `unreported_this_week` | 0.905 | **0.980** | Same. |
| Uganda `still_unreported_+4` | 0.020 / 0.026 | **0.022 / 0.028** | Nudged *up*, not down: the dashboard freeze has lengthened from 7 to **10+ days** (`dashboard_updated_relative`), the longest interruption in a series that had no gaps at all from 06-11 to 07-28. |

Newly confirmed rather than changed: the trickle-not-batch character of DRC backfill (max single-day step +99 in 17 days; 47.8/day of steady backfill, §3.5), and the prior's downward revision of `late_report_+1` to 0.425, which the new week's backfill volume (≈ 287 observed vs 228 predicted from one cohort) validates as no longer over-predicting.

---

## 8. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓ (min 0.002, max 0.997)
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.530 + 0.130 + 0.037 + 0.013 = 0.710, + 0.040 = **0.750** ✓;
  DRC deaths 0.505 + 0.165 + 0.055 + 0.026 = 0.751, + 0.072 = **0.823** ✓;
  Uganda cases 0.770 + 0.135 + 0.036 + 0.012 = 0.953, + 0.022 = **0.975** ✓;
  Uganda deaths 0.735 + 0.160 + 0.042 + 0.015 = 0.952, + 0.028 = **0.980** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.220 ≥ 0.090 ≥ 0.053 ≥ 0.040 ✓; DRC deaths 0.318 ≥ 0.153 ≥ 0.098 ≥ 0.072 ✓; Uganda cases 0.205 ≥ 0.070 ≥ 0.034 ≥ 0.022 ✓; Uganda deaths 0.245 ≥ 0.085 ≥ 0.043 ≥ 0.028 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = **36 data rows** + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-08-09; +1…+4 → 2026-08-16 / 08-23 / 08-30 / **09-06**, successive Sundays ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-08-08 / 2026-07-28) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, `data/processed/outdated_INSP_reports.csv`, or the two prior reasoning files. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow and cadence arithmetic and validated against the in-repo decomposition of the current week's 407 bookings ✓
- Data-quality exclusions declared: the **2026-08-06** row (5 / 53 / 3 / 4 / 2) is excluded as a parsing artifact; **2026-08-07** has no data (SitRep N°85 fallback `values: {}`); the 08-02 `under_investigation` value is taken as the revised **14050**, not the prior's 14466 ✓
