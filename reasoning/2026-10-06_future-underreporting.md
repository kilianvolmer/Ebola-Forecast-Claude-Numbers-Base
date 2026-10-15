# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC)

**forecast_date:** 2026-10-06 (pipeline runtime contract; no web, no code execution — all arithmetic by hand)
**Information cutoff:** 2026-10-06T00:00:00Z
**Output CSV:** `forecasts/future_underreporting/2026-10-06.csv` (18 data rows + header, DRC only). No prior file for this date ⇒ **no `_v` suffix**.
**Prior scored:** `forecasts/future_underreporting/2026-09-29.csv` + `reasoning/2026-09-29_future-underreporting.md` (in-repo; no `prior_forecasts/` mounted). §6 scores it line by line.

**Two changes dominate this run.**
1. **The prior run's central judgement rested on corrupted data, and the repo has now corrected it.** The 2026-09-23/24/25 isolation values the prior treated as "contested" (453, 446, 474) were **100% parser artefact**; the mirror has since supplied 893, 848, 828. The isolation stock never collapsed. The prior's "~70/30 toward a genuine turn in incidence" call is therefore **withdrawn** and replaced by a plateau reading (`r` = 1.00/week).
2. **The branch framing for horizon 0 is corrected.** Horizon 0 is defined by the task as "reported by `current_week_ending`", which is a property of INSP's reporting, not of our download. The in-repo SitRep numbering is now dense enough (N°135 = 09-26 … N°141 = 10-01, Sundays included) to show INSP almost certainly published on 10-03 and 10-04. The prior's 0.90 weight on "no post-anchor SitRep exists" is replaced by 0.75/0.18/0.07 across three branches. This alone is worth **−0.105** on the cases headline and is decomposed in §3.6.

**What this file is / is not.** A **reporting-delay (backfill) nowcast** for one cohort: cases with symptom onset (deaths with date of death) in **2026-09-28 → 2026-10-04** that will *eventually* be reported as confirmed. It answers "how much of that week is missing from the report held at the week's end, and how fast does it fill in?" It is **not** a four-week count forecast and **not** the permanent undercount (`forecasts/underreporting/…`). The only bridge to permanent underreporting is `still_unreported_fraction` at **+4**, and even that is an upper-bounded bridge, not a never-reported estimate.

---

## 1. Sources actually read (in-repo only)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-10-02** (**6 new dated rows** since the last run: 09-27 … 10-02). Also `national_cumulative_recovered_cases` (now **2213** at 10-02) and `national_suspected_cases_in_isolation` (**846** at 10-02). **Four previously-defective cells were repaired**: the 09-16 deaths cell, blank at the last run, now reads **3605** again; the 09-23/24/25 `recovered` cells, previously blank because the parser emitted "70"/"56"/"43", now read **1966 / 2001 / 2033**; the 09-23/24/25 `isolation` cells now read **893 / 848 / 828** instead of 453/446/474; and 09-20 isolation, previously absent, now reads **821**. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP SitReps via the `INRB-UMIE/BDBV2026-Data` mirror plus an INSP-PDF parser fallback. **All seven mirror files `downloaded_this_run: true`, `used_local_cache: false`** (last run: all cached). Mirror per-indicator `latest_date` **2026-10-02** (cases **8442**, deaths **4080**, recovered **2213**, isolation **846**) — the mirror advanced **11 days** (09-21 → 10-02) and now **reaches the anchor**. The three suspect channels are frozen for an **eighth** consecutive run: `national_cumulative_suspected_cases` **2026-08-04 / 270**, `national_suspected_cases_under_investigation` **2026-08-04 / 13393**, `national_cumulative_suspected_deaths` **2026-07-11 / 91**. `insp_fallback`: date **2026-10-01**, SitRep **N°141**, `values: {}` (empty — the parser extracted nothing usable), `post_url` `insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`. **No `insp_gap_fallbacks` for any September or October date** (the mirror filled every day). **Ten new `github_parser_conflicts`**, listed in §1.1 — the parser is now failing on every head day and the mirror is retained throughout. `parser_preferred_dates` unchanged at `[2026-08-08, 2026-08-25]`. |
| `data/processed/outdated_INSP_reports.csv` | ✗ **No longer unchanged.** Two rows have appeared since the prior run's reading: `moved_at` **2026-09-26T00:19** — 09-22 **N°131** superseded by `2026-09-22_INSP_report.pdf`; and `moved_at` **2026-10-05T00:19** — 10-01 **N°140** superseded by `2026-10-01_n141_INSP_report.pdf`. The first was already in the file at the prior cutoff and the prior run **missed it** (it asserted "unchanged for a ninth week"). Two supersessions in ten days after nine quiet weeks. |
| `reasoning/2026-09-29_future-underreporting.md` | The prior. Its weekday table, branch construction, curve calibration constants (m/R = 0.4677 cases, m_d/R_d = 0.3653 deaths) and cohort estimates are all scored in §6. |
| `forecasts/future_underreporting/2026-09-29.csv` | The prior's published numbers, scored in §6. |

**Scope.** DRC only (`country` = `DRC`), per the task frame; Uganda enters only through the separate spillover forecast and is not in this CSV. I did not need `data/processed/uganda/` for this run.

**Authority / reconciliation.** DRC = INSP, the national authority. Standing reconciliations retained unchanged: **2026-08-25 deaths = 2744** (INSP N°103 preferred over the mirror's 2755) and **2026-08-08 = 4294 / 1960** (parser preferred). For 09-23 … 10-01 the mirror is preferred on every contested cell (see §1.1); that is the pipeline's own resolution and I adopt it.

### 1.1 Data quality in and around the cohort week — the parser has failed, the mirror has rescued it

New `github_parser_conflicts`, all resolved `github_retained`:

| date | column | mirror | parser |
|---|---|---|---|
| 09-23 | recovered / isolation | 1966 / **893** | 70 / **453** |
| 09-24 | recovered / isolation | 2001 / **848** | 56 / **446** |
| 09-25 | recovered / isolation | 2033 / **828** | 43 / **474** |
| 09-27 | cases / deaths | 8116 / 3924 | 270 / 49 |
| 09-28 | cases / deaths | 8171 / 3954 | 380 / 55 |
| 09-29 | cases / deaths | 8224 / 3982 | 328 / 53 |
| 09-30 | cases / deaths | 8300 / 4018 | 474 / 76 |
| 10-01 | cases / deaths | 8376 / 4042 | 4 / 2 |

(Also 09-12, 09-13, 09-15, 09-17 on `recovered` only, parser "7" each time.)

Two things follow. **First, the prior's contested-isolation question is settled against the parser.** The prior weighted the low values 0.35 and the trusted pair 0.65, adopting a weekly mean of 827; the realised mean is **840.43** (§3.3), so the blend erred by only −1.6%, but the *mechanism* was wrong — the low values were not partly real, they were entirely artefact. Everything the prior built on an "isolation inflow collapse" has to be rebuilt.

**Second, the parser's failure mode is now legible and it is not random.** On 09-28/09-29/09-30 the parser's *deaths* value (55, 53, 76) is exactly the mirror's *case* daily increment for that date (8171−8116 = 55; 8224−8171 = 53; 8300−8224 = 76). The parser is reading the "new cases today" cell into the deaths slot. This is a column-registration failure, not a transcription error, and it means **parser-only head values should carry essentially no weight** going forward. This run does not need them: the mirror reaches 10-02.

**Defect rate on cases and deaths in the cohort week: 0/5 = 0%**, and every value comes from the mirror. Cases and deaths are monotone non-decreasing over every used row (08-05 excluded).

**Earlier exclusions retained unchanged:** the 2026-08-05 row (cases "1", deaths "850") is excluded; the 2026-08-06 row's `suspected_cases` = 22 is disregarded. **Basis: confirmed cases and confirmed deaths only.** Suspected counts are used *as pipeline evidence about delay*, never added to any count. Metrics are never merged.

### 1.2 Publication channel

SitRep numbering now visible in-repo: **N°135 = 09-26, N°136 = 09-27, N°137 = 09-28, N°138 = 09-29, N°139 = 09-30, N°140 → N°141 = 10-01**. That is six consecutive report numbers over six consecutive calendar days 09-26 … 10-01, **including Sunday 09-27** (and N°129 covered Sunday 09-20). The one numbering anomaly — two numbers for 10-01 — is explained by the supersession row in `outdated_INSP_reports.csv`: N°140 was withdrawn and replaced by N°141.

**Head lag of the data available to this run = 4 days** (anchor 10-02 vs forecast_date 10-06), against **3, 4, 3, 3, 2** on the five previous runs — the reach **lost a day**. But the *channel quality* improved sharply: the mirror itself now reaches 10-02 (last run 09-21, i.e. forecast_date − 8), so for the first time in several runs no head value depends on the parser. As before, URL slug dates are *report* dates, not posting dates, so the repo still contains **no** measurement of INSP's posting lag — only of our pipeline's reach.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a **Thursday**, so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Days-before-month: Jan 0, … Sep 243, Oct 273, Nov 304.

- **2026-10-06** = 273 + 6 = day **279**; 278 = 7×39 + 5 ⇒ Thursday + 5 = **Tuesday** ✓ (all eleven runs have been Tuesdays).
- **2026-10-04** = day **277**; 276 = 7×39 + 3 ⇒ **Sunday** ✓ → `current_week_ending`.
- **2026-09-28** = 243 + 28 = day **271**; 270 = 7×38 + 4 ⇒ **Monday** ✓ → week start.
- **2026-10-02** = day **275**; 274 = 7×39 + 1 ⇒ **Friday** ✓ → the anchor is a **Friday**, two days short of the week end (last run a Saturday, one day short). **This geometry regression is the largest single upward driver this week, before the branch correction.**
- Horizons: **2026-10-11** = 284, 283 = 7×40 + 3 ⇒ Sunday ✓; **2026-10-18** = 291 ⇒ Sunday ✓; **2026-10-25** = 298 ⇒ Sunday ✓; **2026-11-01** = 304 + 1 = 305, 304 = 7×43 + 3 ⇒ **Sunday** ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (as in all ten priors).

### 2.2 Current week, anchor, horizons

- **`current_week_ending` = 2026-10-04** (epi week Mon 09-28 → Sun 10-04) — the latest Sunday on or before forecast_date 10-06.
- **`anchor_date` = 2026-10-02** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. **`anchor` = 8442 confirmed cases and 4080 confirmed deaths** (mirror, `latest_date` 2026-10-02).
- **Anchor position.** Cohort-day ages at the anchor: 09-28 → 4, 09-29 → 3, 09-30 → 2, 10-01 → 1, 10-02 → 0, **10-03 and 10-04 → beyond our snapshot** ⇒ **5 of 7** days observed in our file, for cases **and** deaths. Coverage is symmetric between metrics, so the whole cases-vs-deaths difference below is **delay shape**, not coverage.
- **Horizons.** +1 = **2026-10-11**, +2 = **2026-10-18**, +3 = **2026-10-25**, +4 = **2026-11-01**. Horizon 0 = as reported by `current_week_ending`.

### 2.3 Cohort definition, and the booking-date variant

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 09-28 → 10-04, deaths that **occurred** in that window — not of cases whose lab confirmation happened to be *booked* that week. That is what makes it a reporting-delay statement, and why the onset→report lag enters directly.

**Weekday factors, refreshed to six complete weeks.** The w/e 09-27 daily increments, now complete, are cases Mon 40, Tue 47, Wed 70, Thu 56, Fri 43, Sat 78, Sun 49 (Σ = 383, mean 54.714) and deaths 27, 20, 20, 34, 19, 49, 23 (Σ = 192, mean 27.429), giving ratios cases 0.7311 / 0.8590 / 1.2794 / 1.0235 / 0.7859 / 1.4256 / 0.8956 and deaths 0.9844 / 0.7292 / 0.7292 / 1.2396 / 0.6927 / 1.7865 / 0.8385. Averaging into the prior five-week table ((5 × old + new)/6):

| weekday | cases (6-week mean) | deaths (6-week mean) |
|---|---|---|
| Mon | 0.9882 | 1.0711 |
| Tue | 0.9335 | 0.9434 |
| Wed | 1.1256 | 0.9044 |
| Thu | 1.0154 | 1.0063 |
| Fri | 1.0243 | 0.9885 |
| Sat | 1.0541 | 1.0988 |
| Sun | 0.8591 | 0.9879 |
| **Σ** | **7.000** ✓ | **7.000** ✓ |

(Worked example, cases Monday: (1.0396 × 5 + 0.7311)/6 = 5.9291/6 = 0.98818.) Sunday remains the low-booking day for cases (0.859); the w/e 09-27 week pushed **Saturday** up on both metrics (cases 1.054, deaths 1.099) — a single large Saturday (+78 cases, +49 deaths on 09-26) is doing most of that, so the Saturday factor is the least stable entry in the table.

**Current week observes Mon–Fri; Saturday 10-03 and Sunday 10-04 are missing from our snapshot.**
Mon–Fri weight: cases 0.9882 + 0.9335 + 1.1256 + 1.0154 + 1.0243 = **5.0870** of 7 (72.67%, vs the naive 71.43%); deaths 1.0711 + 0.9434 + 0.9044 + 1.0063 + 0.9885 = **4.9137** of 7 (70.19%).
Printed 5-day increments: cases 8442 − 8116 = **326**; deaths 4080 − 3924 = **156**.
Weekday-corrected full-week **booking** estimates: cases 326 × 7/5.0870 = 326 × 1.376056 = **449**; deaths 156 × 7/4.9137 = 156 × 1.424583 = **222**.
Cross-checks: the naive 7/5 = 1.4 factor gives 456 / 218; the *prior* five-week table gives 442 / 218. So cases ≈ 442–456 (adopt **449**) and deaths ≈ 218–222 (adopt **222**).
⇒ **booking-date** truncation 1 − 326/449 = **0.274** (cases) and 1 − 156/222 = **0.297** (deaths). Anyone consuming this CSV as "revision of the printed 5-day increment" must use **≈0.27 / ≈0.30**, *not* the 0.778 / 0.866 headlines. The epidemiologically meaningful backfill question is necessarily occurrence-based.

---

## 3. Truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the Sunday grid — the fall reversed

Cumulative confirmed read directly off the CSV; no interpolation needed on any Sunday.

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 08-30 | 6100 | 516 | 2950 | 270 |
| 09-06 | 6686 | 586 | 3226 | 276 |
| 09-13 | 7258 | 572 | 3510 | 284 |
| 09-20 | 7733 | 475 | 3732 | 222 |
| **09-27** | **8116** | **383** | **3924** | **192** |
| **10-04 (current)** | **8442 @ 10-02** | **326 over 5 d → ≈449** | **4080 @ 10-02** | **156 over 5 d → ≈222** |

**Booked rates per day:** cases 83.71 → 81.71 → 67.86 → **54.71** → **64.14** (449/7); deaths 39.43 → 40.57 → 31.71 → **27.43** → **31.71** (222/7).
Week-over-week: cases −17.0%, −19.4%, **+17.2%**; deaths −21.8%, −13.5%, **+15.6%**. The two-week product is cases 449/475 = **0.945** and deaths 222/222 = **1.000**.

**Matched trailing-7-day windows, cases** (C(D) − C(D−7) against the same statistic 7 days earlier; both measured in *this* snapshot, so both are pure report-date increments):

| window end | cases | 7 d earlier | cases | ratio |
|---|---|---|---|---|
| 09-28 | 8171 − 7773 = 398 | 09-21 | 7773 − 7345 = 428 | 0.9299 |
| 09-29 | 8224 − 7820 = 404 | 09-22 | 7820 − 7404 = 416 | 0.9712 |
| 09-30 | 8300 − 7890 = 410 | 09-23 | 7890 − 7475 = 415 | 0.9880 |
| 10-01 | 8376 − 7946 = 430 | 09-24 | 7946 − 7541 = 405 | 1.0617 |
| 10-02 | 8442 − 7989 = 453 | 09-25 | 7989 − 7614 = 375 | 1.2080 |

Σ = 5.1588; mean = **1.0318** (last run 0.7690).

**Matched trailing-7-day windows, deaths** — all **five** usable, because the 09-16 deaths cell has been restored:

| window end | deaths | 7 d earlier | deaths | ratio |
|---|---|---|---|---|
| 09-28 | 3954 − 3759 = 195 | 09-21 | 3759 − 3545 = 214 | 0.9112 |
| 09-29 | 3982 − 3779 = 203 | 09-22 | 3779 − 3577 = 202 | 1.0050 |
| 09-30 | 4018 − 3799 = 219 | 09-23 | 3799 − 3605 = 194 | 1.1289 |
| 10-01 | 4042 − 3833 = 209 | 09-24 | 3833 − 3639 = 194 | 1.0773 |
| 10-02 | 4080 − 3852 = 228 | 09-25 | 3852 − 3676 = 176 | 1.2955 |

Σ = 5.4179; mean = **1.0836** (last run 0.7939).

**Daily increments across the cohort window:** cases 09-28 +55, 09-29 +53, 09-30 +76, 10-01 +76, 10-02 +66 (Σ = 326 ✓); deaths +30, +28, +36, +24, +38 (Σ = 156 ✓). Peak/mean = 76/65.2 = **1.17** (cases) and 38/31.2 = **1.22** (deaths) — the *flattest* cohort week in several runs and far below any dump signature.

### 3.2 The dump regime: 54 dumpless days

Dump inventory unchanged in composition: elevated joint case+death steps on 05-28/29, 06-29/30, 07-06, 07-22, 08-09 ⇒ inter-dump gaps **32, 7, 16, 18** days (mean 18.25, max **32**). At the anchor 10-02, **54 days** have elapsed since 08-09 — **169% of the maximum precedent**, and the cohort week's peak/mean of 1.17 / 1.22 is the lowest yet. The "dump regime has ended, replaced by a distributed trickle" call goes from ~85% to **~88%**. This keeps a large late batch in the *tail* of the scenario family rather than the centre, and it is the reason the +2/+3 upper tails are widened by hand in §3.6.1.

### 3.3 Right-truncation / backlog depth at the anchor — isolation stock, now uncontested

**Isolation-stock weekly means.** With the mirror's repairs, every day of w/e 09-13, 09-20 and 09-27 now has a value, so no chaining is needed for the completed weeks — these are straight 7-day means off the CSV:

- w/e 09-06: (830 + 869 + 770 + 738 + 817 + 851 + 819) = 5694 / 7 = **813.43**
- w/e 09-13: (813 + 833 + 823 + 837 + 855 + 923 + 905) = 5989 / 7 = **855.57**
- w/e 09-20: (938 + 930 + 905 + 930 + 909 + 886 + 821) = 6319 / 7 = **902.71**
- w/e 09-27: (839 + 885 + 893 + 848 + 828 + 773 + 817) = 5883 / 7 = **840.43**
- **current week**, Mon–Fri only: (759 + 851 + 842 + 869 + 846) = 4167 / 5 = 833.40 raw. Weekday-matched scaling against w/e 09-27's Mon–Fri mean (839 + 885 + 893 + 848 + 828)/5 = 858.60 gives ratio 833.40/858.60 = 0.970650 ⇒ 840.43 × 0.970650 = 815.76 ⇒ adopt **816**.

Sequence: 813.43 → 855.57 → **902.71** → 840.43 → **816**. The stock peaked in w/e 09-20 and has eased 9.6% over two weeks — a gentle decline, not the 12.5% one-week collapse the prior reported off corrupted values.

**Clearance rate (case confirmations/day ÷ isolation stock):** 81.71/855.57 = 0.09551 → 67.86/902.71 = 0.07517 → 54.71/840.43 = 0.06510 → 64.14/816 = **0.07861** (**+20.8%**).
**Implied case residence time (stock ÷ confirmation throughput):** 10.470 → 13.303 → 15.360 → 816/64.143 = **12.722** (**−17.2%**). *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy (stock ÷ deaths/day):** 902.71/31.714 = 28.464 → 840.43/27.429 = **30.640** → 816/31.714 = **25.730** (**−16.0%**).

⇒ **Both channels accelerated by ~16–17% in the same week.** That symmetry is the single most important shape fact this run: it is what a *pipeline catch-up* looks like, and it is not what a confirmation bottleneck or a genuine incidence collapse looks like.

**The inflow test**, rebuilt on corrected stock: inflow ≈ Δstock/day + outflow (confirmations + discards).
- w/e 09-20: (902.71 − 855.57)/7 = +6.73/day, plus confirmations 67.86 ⇒ ≈ **74.6/day + discards**
- w/e 09-27: (840.43 − 902.71)/7 = −8.90/day, plus 54.71 ⇒ ≈ **45.8/day + discards** (ratio 0.614)
- current: (816 − 840.43)/7 = −3.49/day, plus 64.14 ⇒ ≈ **60.7/day + discards** (ratio **1.324**)

So the proxy dipped hard in w/e 09-27 and rebounded. Note what this does to the prior: the prior computed this same proxy at **0.460** for w/e 09-27 using the corrupted 453/446/474; on corrected data it is **0.614**, and it is followed by a 1.324. A one-week dip followed by a rebound is **noise around a plateau**, not a turn.

**Corroboration from the outcome side.** `national_cumulative_recovered_cases`: 1902 (09-20) → 2088 (09-27) → 2213 (10-02). Weekly throughput 176 (25.14/day) → 186 (26.57/day) → 125 over 5 days (25.0/day) — flat at ~25–27/day across all three weeks. A genuine post-peak decline would have shown discharges still running high from a *larger* earlier admitted cohort and then falling; a flat discharge rate alongside a rebounding confirmation rate is a plateau signature.

**Pending-outcome reservoir** (cases − deaths − recovered): 7733 − 3732 − 1902 = 2099 (09-20, 27.14%) → 8116 − 3924 − 2088 = **2104** (09-27, 25.93%) → 8442 − 4080 − 2213 = **2149** (10-02, **25.46%**). Absolute growth +0.7/day in w/e 09-27, then **+9.0/day** over 09-27 → 10-02. The *share* falls for a tenth consecutive week, but the absolute reservoir is growing again — outcome attribution is slipping behind the rebound in confirmations. This is a deaths-specific warning and it is why the deaths residual is held high in §3.7.

**Crude CFR is flat.** 3924/8116 = 0.483489 (09-27); 4080/8442 = 0.483298 (10-02) ⇒ ln(0.483298/0.483489)/5 = **−0.0079%/day**. Oscillating around zero, as for eight weeks.
**Incremental (booked, weekday-corrected) CFR:** w/e 09-27 = 192/383 = 0.50131 vs cumulative 0.48349 ⇒ ratio **1.037**; current = 222/449 = 0.49443 vs 0.48330 ⇒ ratio **1.023**. Sequence 0.968 → 1.078 → 1.037 → **1.023**: deaths are still booking slightly faster than the cumulative ratio implies, but the margin is shrinking for a second week.

**What the permitted evidence does not let me assess.** There is still **no line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-count series, no health-zone breakdown and no access/security indicator** anywhere in `data/processed/`. Consequently: (i) the onset-vs-report gap is inferred **only** through the stock/throughput residence proxy, never observed; (ii) **testing scale-up cannot be assessed at all** for DRC — there is no denominator series, so I cannot separate "more capacity surfacing older backlog" (which would produce exactly this week's +17% booking rebound with flat true incidence) from "more true cases"; (iii) **insecure-zone drag cannot be assessed** — no geography; (iv) the investigation queue is invisible, since `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` have been frozen at 08-04 for **59 days** and `national_cumulative_suspected_deaths` at 07-11 for **83 days**. These gaps are the main reason the 90% intervals below are wide, and (ii) in particular is the single largest unresolvable confounder this week.

### 3.4 Resolving the trend — `r` moves from 0.85 back to 1.00

| Reading | Supporting evidence | Against |
|---|---|---|
| **Plateau with large booking noise** (r ≈ 0.97–1.05) | two-week product 449/475 = **0.945** (0.972/week geometric); five matched trailing-7-day case ratios averaging **1.032**, deaths **1.084**; recoveries throughput flat at 25–27/day for three weeks; isolation stock eased only 9.6% over two weeks; the inflow proxy dipped to 0.614 then rebounded to 1.324 | one-week Sunday-grid ratio of 1.172 is well above 1 |
| **Genuine decline continuing** (r ≈ 0.85) | the prior's reading | its primary support — a collapsing isolation stock and an inflow proxy of 0.46 — **was an artefact of mis-parsed values now corrected**; the realised w/e 09-27 was followed by a +17% rebound |
| **Renewed growth** (r ≈ 1.15) | Sunday grid 1.172; inflow proxy 1.324; pending-outcome reservoir growing again at +9.0/day | the two-week product is below 1; a one-week booking surge after a one-week booking deficit is the classic catch-up signature, and §3.5 shows the surge is roughly the size of the preceding deficit |

**Four channels for `r`:** one-week Sunday grid **1.172**; matched windows **1.032**; two-week geometric **0.972**; inflow proxy **1.324** (direction only — it subtracts an unobserved discard stream that scales with throughput). Discarding the inflow proxy's level, the mean of the first three is (1.172 + 1.032 + 0.972)/3 = **1.059**; down-weighting the one-week Sunday grid (it rests on a 5-day Mon–Fri base corrected by a table whose newest week had an extreme Saturday) the mean of the two robust channels is **1.002**.

I adopt **`r` = 1.00/week**, with a 90% range **0.85–1.18**. The resolution is now **~45/55** between "the decline is real and continuing" and "this is a plateau with ±15% weekly booking noise" — i.e. genuinely undecided, which is an honest retreat from the prior's 70/30.

Daily factor **g = 1.00^(1/7) = 1.000000**, so the growth weights w_i = g^i are **all 1.000** for the seven cohort days, **Σw = 7.000000**. *Judgment call, stated plainly:* flat weights are a direct consequence of r = 1 and they simplify every weighted sum below. The sensitivity is small — re-running the Branch-C headline at r = 0.85 (g = 0.97705) gives 0.7587 instead of 0.7557, and at r = 1.18 gives 0.7527, so **±0.003 on the headline across the whole 90% range of r**.

### 3.5 Daily reporting curve F(d) for DRC cases

Let F(d) = P(an occurrence is booked in a SitRep within d days). Scale from the measured case residence, calibrated on the 08-25 run's median 4.6 d at R = 9.836 ⇒ **m/R = 0.4677** (constant retained; the August isolation values it rests on are unchanged in the file).
- *Residence route:* R = 12.722 ⇒ m = 0.4677 × 12.722 = **5.95 d**.
- *Deficit route:* expected bookings at unchanged delay and r = 1.00 are 383 × 1.00 = 383 against **449** observed ⇒ **surplus of +66**. At I ≈ 64/day that is ΔE ≈ −66/64 = **−1.03 d**, i.e. the mean lag *shortened* by about a day. On the prior's E[d] = 8.22 ⇒ E[d] ≈ 7.19; with E[d]/m = 8.22/6.63 = 1.2398 ⇒ m ≈ 7.19/1.2398 = **5.80 d**.

The two routes agree to **2.6%** — the tightest agreement of any run (last week 6.17 vs 7.13, a 15% gap). I adopt **median 5.90 days** (prior 6.63 d, **−11%**), slightly nearer the residence route because the isolation stock is uncontested for the first time in three runs and the residence proxy's out-of-sample record is now −0.8%, −0.8%, −6.0%, +0.45%. Held from going faster by: head lag worsened from 3 to 4 days; the parser is emitting column-registration garbage on every head day; 54 dumpless days of material sits somewhere; two SitRep supersessions in ten days.

**Asymptote 0.965** (residual 0.035), up from 0.960. *For the rise:* the mirror **restored or corrected four previously-defective cells** (09-16 deaths, and recovered + isolation on 09-23/24/25) and filled 09-20 isolation — direct, in-repo demonstration that material which looked permanently lost does in fact arrive; all seven mirror files freshly downloaded; the mirror now reaches the anchor; a defect-free, mirror-sourced cohort week; INSP never revises a published confirmed cumulative down, so all correction is forward addition. *Against a bigger rise:* suspect channels dark 59/83 days; 54 dumpless days; **two supersessions in ten days** show the published record is still moving.

F(d) is the prior's adopted curve compressed in time by 5.90/6.63 = 0.88989 (i.e. F_new(d) = 1.005208 × F_old(1.12374 d)) and rescaled by 0.965/0.960 = 1.005208:

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .069 | .138 | .226 | .323 | .420 | .512 |

continuing .593 .662 .721 .769 .807 .836 .860 (d = 7…13); .879 .894 .905 .915 .923 .930 .935 (14…20); .939 .943 .946 .949 .951 .953 .953 (21…27); .954 .956 .958 .958 .959 .960 .960 (28…34); asymptote **0.965**.
(Worked example, d = 3: argument 3 × 1.12374 = 3.3712; F_old(3.3712) = .193 + 0.3712 × (.278 − .193) = .22455; × 1.005208 = **.226**.)

Median: F(5) = .420, F(6) = .512 ⇒ 5 + (0.500 − 0.420)/(0.512 − 0.420) = 5 + 0.080/0.092 = **5.87 days** ✓ (target 5.90; the 0.03 d slack is interpolation rounding).
Mean lag conditional on ever being reported, E[d] = Σ_{d≥0}(1 − F(d)/0.965) = 6.789638 (d = 0…13) + 0.387563 (14…20) + 0.125388 (21…27) + 0.051813 (28…34) = 7.354402, plus a ≈0.04 tail ⇒ **E[d] ≈ 7.39 days** (prior 8.22 d, **−10%**).

**Validation — decompose the observed 326 / 449.** With r = 1 (g = 1) a week's bookings are drawn from cohorts of the same size, so booked(W) ≈ F(∞) · I(W) = 0.965 · I(W).
- *Naive direct route:* 449/0.965 = **465** true cases.
- *Surplus-corrected direct route:* the week booked +66 more than a stable-delay projection, i.e. ~66 of the 449 are one-off catch-up drawn from older cohorts ⇒ (449 − 66)/0.965 = **397**.
- *Propagated route:* w/e 09-27 booked 383; at the prior's curve (asymptote .960) and g = 1 the factor is 0.960 ⇒ true w/e 09-27 ≈ 383/0.960 = **399**; × r = 1.00 ⇒ **399** for w/e 10-04.
The two unbiased routes agree to 0.5% (397 vs 399). I adopt **≈ 400 true cases** in 09-28…10-04 (roughly **330–490** across r ∈ [0.85, 1.18], ΔE ∈ [−1.6, −0.4] and curve variation).
*Trickle check:* on-time-in-report from the current cohort = (1 − 0.778) × 400 = 0.222 × 400 = **89** cases, so of the ≈ **449** booked in 09-28…10-04, ≈ **360 (80.2%) were late reports for earlier cohorts** = **51.4/day**. The same statistic for w/e 09-27 (booked 383, true ≈ 399, prior h0 0.839 ⇒ on-time 64) is 319/7 = **45.6/day**. Sequence 61.7 → 61.0 → 45.6 → **51.4**/day. The backfill stream dipped and partly recovered — exactly the plateau-plus-noise reading, and a further reason not to carry the prior's turn call forward.

### 3.6 From F to the reported quantities — DRC cases

**Branch structure (corrected this run).** Horizon 0 asks what INSP had reported **by 2026-10-04**, not what our snapshot holds at 10-02. In-repo SitRep numbering (N°135 … N°141, six numbers over six days, Sundays 09-20 and 09-27 both covered with full normal increments — N°136 delivered 8116/3924) makes it very likely that 10-03 and 10-04 SitReps exist. I therefore define:

- **Branch C** — INSP published both a 10-03 and a 10-04 SitRep (cohort ages 6,5,4,3,2,1,0): weight **0.75**
- **Branch B** — a 10-03 SitRep but no 10-04 (ages 5,4,3,2,1,0, then F = 0): weight **0.18**
- **Branch A** — neither (ages 4,3,2,1,0, then F = 0 twice): weight **0.07**

*Why not 0.90 on C:* a SitRep dated D may report counts as of D−1; the N°140 → N°141 supersession on 10-01 shows reports can be withdrawn; weekend consolidation remains possible. *Why not the prior's 0.90 on A:* that weighting was a statement about our download reach, and it has now been falsified three times over — the 09-20, 09-27 and 10-01/02 rows all existed at INSP and all arrived later in our file.

With flat weights (Σw = 7.000):
**Branch C:** .512 + .420 + .323 + .226 + .138 + .069 + .022 = **1.710**; /7 = 0.244286 ⇒ h0 = **0.755714**
**Branch B:** .420 + .323 + .226 + .138 + .069 + .022 = **1.198**; /7 = 0.171143 ⇒ h0 = **0.828857**
**Branch A:** .323 + .226 + .138 + .069 + .022 = **0.778**; /7 = 0.111143 ⇒ h0 = **0.888857**

**`unreported_this_week` (cases) = 0.75 × 0.755714 + 0.18 × 0.828857 + 0.07 × 0.888857 = 0.566786 + 0.149194 + 0.062220 = 0.778200 ⇒ 0.778.**

*Decomposition of the change from last week's 0.839 (−0.061):*
- **anchor geometry + growth weights** (6/7 → 5/7 observed days; head lag 3 → 4; r 0.85 → 1.00): re-running **last week's** curve (m = 6.63, asymptote .962) on this week's ages and flat weights, at **last week's** branch weights (0.90 A / 0.10 B), gives A = 0.674/7 = 0.096286 ⇒ 0.903714 and B = 1.039/7 = 0.148429 ⇒ 0.851571, blend **0.899** ⇒ **+0.060**. Mechanical, and the exact mirror image of last week's −0.070.
- **curve speed-up** (median 6.63 → 5.90 d, asymptote .960 → .965), still at 0.90 A / 0.10 B: 0.899 → 0.90 × 0.888857 + 0.10 × 0.828857 = **0.883** ⇒ **−0.016**
- **branch-framing correction** (0.90 A / 0.10 B → 0.75 C / 0.18 B / 0.07 A): 0.883 → **0.778** ⇒ **−0.105**
Net **−0.061**. A reader who prefers the prior's snapshot-based convention should read **0.883**, not 0.778; both numbers are derived above.

**Weekly cumulatives** (flat weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4 — these do **not** depend on the anchor branch):
- **+1** (F = .860 .836 .807 .769 .721 .662 .593): Σ = **5.248**; /7 = 0.749714 ⇒ still **0.250286**
- **+2** (.935 .930 .923 .915 .905 .894 .879): Σ = **6.381**; /7 = 0.911571 ⇒ still **0.088429**
- **+3** (.953 .953 .951 .949 .946 .943 .939): Σ = **6.634**; /7 = 0.947714 ⇒ still **0.052286**
- **+4** (.960 .960 .959 .958 .958 .956 .954): Σ = **6.705**; /7 = 0.957857 ⇒ still **0.042143**

Pure-curve increments on the Branch-C basis (h0 = 0.755714): +1 = 0.505428, +2 = 0.161857, +3 = 0.036143, +4 = 0.010143, residual 0.042143 (Σ = 0.713571 + 0.042143 = 0.755714 ✓). Branch-blending changes only the +1 increment (the +k cumulatives are anchor-independent): +1 = 0.75 × 0.505428 + 0.18 × (0.828857 − 0.250286) + 0.07 × (0.888857 − 0.250286) = 0.379071 + 0.104143 + 0.044700 = **0.527914**; blended total 0.736057 + 0.042143 = **0.778200** ✓.

**Two adopted adjustments, each with its cited evidence:**

1. **Residual set to 0.035** (curve implies 0.042143; ratio 0.902 — a *smaller* discount than last week's 0.871). *For a discount at all:* the mirror self-healing demonstrates that stale material does arrive, so the curve's tail over-states permanent absence. *For a smaller discount than last week:* two supersessions in ten days and 54 dumpless days argue the record is still moving late. Then Σ late (+1…+4) = 0.778 − 0.035 = **0.743**… adopted as **0.740** after rounding the published medians to 3 dp (see the shave below, which is applied to the rescaled values; the published set sums exactly).

   Rescale the blended increments to Σ late = 0.740 (factor 0.740/0.736057 = 1.005357): +1 = 0.530742, +2 = 0.162724, +3 = 0.036337, +4 = 0.010197.

2. **Shave the +1 arrival by 0.028** (5.3% of the +1 mass; last run's shave was 0.030, 5.5%) and load the freed mass onto +2/+3/+4 (+0.017 / +0.008 / +0.003, exactly offsetting). *For a shave:* curve-based +1 has over-predicted in every prior run; 54 dumpless days; the head lag worsened to 4 days; the parser is unusable at the head so a mirror outage would have nothing to fall back on. *For roughly the same shave as last week:* the mirror now reaches the anchor and was freshly downloaded, and the cadence is unbroken — these offset the reach regression.

| quantity | +1 (10-11) | +2 (10-18) | +3 (10-25) | +4 (11-01) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.503** | **0.180** | **0.044** | **0.013** |
| `still_unreported_fraction` (cumulative) | **0.275** | **0.095** | **0.051** | **0.038** |

Coherence: 0.503 + 0.180 + 0.044 + 0.013 = 0.740; + 0.038 = **0.778** ✓. Cumulative: 0.778 − 0.503 = 0.275; − 0.180 = 0.095; − 0.044 = 0.051; − 0.013 = 0.038 ✓ (non-increasing ✓). The adopted residual lands at 0.038 rather than 0.035 once the rounded increments are subtracted; the difference is third-decimal rounding and is noted here rather than hidden.

### 3.6.1 Intervals — scenario construction and the dependence assumed

**There is no code, so the joint distribution is built from an explicit one-parameter scenario family plus a second, weaker driver.** The dominant latent variable is the **delay scale m** (the median of F), common to horizon 0 and every horizon +k — this is the dependence I assume, and it is strong and positive between `unreported_this_week` and `still_unreported_+k`. The second driver is the **asymptote / residual size**, taken as weakly correlated with m and used only to widen the +3 and +4 tails and the upper tails of `late_+1`/`late_+2` (where it carries the "a reconciliation dump lands in that week" scenario that the m-family cannot generate). `late_+k` is formed as a *difference of adjacent `still` values on each scenario path*, so the identities hold exactly path-by-path; its quantiles are then read off the resulting distribution, not added.

Each scenario rescales the adopted F in time: **F_m(a) = F_ref(a × 5.90/m)**, at fixed asymptote 0.965, re-run through the same three-branch arithmetic and blended 0.75/0.18/0.07. Worked values:

| m (days) | Branch C Σ/7 | h0 (C) | h0 (B) | h0 (A) | **blend** | still_+1 | still_+2 | still_+3 | still_+4 |
|---|---|---|---|---|---|---|---|---|---|
| 3.0 | 3.22108/7 = 0.460154 | 0.539846 | 0.658446 | 0.767164 | **0.577** | 0.0754 | — | — | — |
| 3.9 | 2.60286/7 = 0.371837 | 0.628163 | 0.731691 | 0.821966 | **0.660** | 0.1192 | 0.0495 | 0.0385 | 0.0352 |
| 5.1 | 2.00252/7 = 0.286074 | 0.713926 | 0.797959 | 0.868133 | **0.740** | 0.1952 | 0.0697 | 0.0457 | 0.0386 |
| **5.90** | 1.710/7 = 0.244286 | 0.755714 | 0.828857 | 0.888857 | **0.778** | 0.2503 | 0.0884 | 0.0523 | 0.0421 |
| 7.0 | 1.41549/7 = 0.202213 | 0.797787 | 0.858536 | 0.907644 | **0.816** | 0.3274 | 0.1215 | 0.0654 | 0.0482 |
| 10.5 | 0.89540/7 = 0.127914 | 0.872086 | 0.909513 | 0.939410 | **0.884** | 0.5282 | 0.2586 | 0.1334 | 0.0826 |

(Worked example, m = 7.0: s = 5.90/7.0 = 0.84286; Branch C ages 6,5,4,3,2,1,0 scale to 5.057, 4.214, 3.371, 2.529, 1.686, 0.843, 0; F_ref at those points = .42524, .34376, .26199, .18455, .11633, .06162, .022; Σ = 1.41549.)

**Percentile assignment for m** (the judgement that sets the interval width): **p05 ↔ 3.9 d, p15 ↔ 4.6, p25 ↔ 5.1, p50 ↔ 5.90, p75 ↔ 7.0, p90 ↔ 8.8, p95 ↔ 10.5** (p01 ≈ 3.0, p99 ≈ 13). Relative spread p05/p50 = 0.661 and p95/p50 = 1.780, slightly tighter than last week's 0.634 / 1.885, justified by the two estimation routes agreeing to 2.6% and the isolation stock being uncontested. It is not tightened further because the regime question is wide open: if the week's +17% booking rebound is a one-off backlog release rather than a durable speed-up, m is back near 6.6–7.5; if the acceleration persists, m is near 4.5–5. Intermediate deciles are linear interpolations in percentile (and, between tabulated m values, linear in m), which is why e.g. `lo80` on h0 = 0.684 sits midway between p05 = 0.660 and p15 = 0.707.

Each scenario's `still` values are then shifted by the **same additive adjustment applied to the central case** (+0.024714 on still_+1, +0.006571 on still_+2, −0.001286 on still_+3, −0.004143 on still_+4), which preserves the path identities. The +3 and +4 tails are then widened beyond the m-family (cases +4: lo90 0.012 / hi90 0.098; +3: lo90 0.035 / hi90 0.140) to carry asymptote uncertainty that m alone does not span.

**`late_+1` is non-monotone in m** — it peaks near m ≈ 4.6 at ≈ 0.521 (a faster curve raises the +1 arrival but lowers h0; a slower curve pushes mass past +1) — so its m-family distribution has a hard ceiling at 0.521 and is strongly left-skewed. Values: m = 3.0 → 0.477, 3.9 → 0.516, 4.6 → 0.521, 5.1 → 0.520, 5.90 → 0.503, 7.0 → 0.464, 8.8 → 0.396, 10.5 → 0.331. Inverting, P(late_+1 ≤ v) = P(m ≥ m_high(v)) + P(m ≤ m_low(v)), giving p05 ≈ 0.332, p25 ≈ 0.464, **p50 ≈ 0.503 (matching the adopted central value ✓)**, p75 ≈ 0.516. I then **widen the upper tail by hand to hi50 0.530, hi70 0.555, hi80 0.580, hi90 0.615**, because the m-family cannot generate the "54 dumpless days are released in week +1" scenario, and this week's own +66-case booking surplus is in-repo proof that the pipeline can release material in bursts. `late_+2`'s lower tail is widened for the mirror-image reason (a dump in +1 would deplete +2).

### 3.7 DRC deaths

Same construction with a slower curve F_d.
- *Residence route:* m_d/R_d = 0.3653 (calibrated on the 08-25 run's death median 6.7 d at R_d = 18.34); current R_d = 25.730 ⇒ m_d = 0.3653 × 25.730 = **9.40 d**.
- *Deficit route:* expected death bookings at unchanged delay and r = 1.00 are 192 × 1.00 = 192 against **222** observed ⇒ **surplus of +30**. At I_d ≈ 31.7/day that is ΔE_d ≈ **−0.95 d**; on the prior's E_d = 11.4 ⇒ E_d ≈ 10.45; with E_d/m_d = 11.4/9.44 = 1.2076 ⇒ m_d ≈ **8.65 d**.

I adopt **median 9.20 days** (prior 9.44 d, −2.5%), between the two routes and leaning to the residence route for the same reason as cases — the stock is uncontested for the first time in three runs. The small headline move understates the real acceleration: the prior's residence route used the corrupted stock (827) and the corrupted throughput; **on corrected data the prior week's death residence was 30.640, not 29.233, so the residence route would then have read 0.3653 × 30.640 = 11.19 d**. Against that corrected baseline the death channel has accelerated ~16%, the same as cases.

⇒ **case–death curve gap 9.20 − 5.90 = 3.30 d** (ratio 1.559), **widened** from last week's 2.81 d (ratio 1.424). *For the widening:* the pending-outcome reservoir resumed growing at +9.0/day after +0.7/day; the weekday-corrected incremental CFR ratio fell 1.078 → 1.037 → **1.023**, i.e. deaths' relative booking advantage is shrinking for a second week; the suspected-deaths channel is **83 days** dark and 2149 confirmed cases carried no recorded outcome at 10-02. *Limiting it:* both residence proxies accelerated by the same ~16%, and the restored 09-16 cell was a *deaths* cell, so the mirror's repair work favours the deaths column specifically.

**Asymptote 0.935** (was 0.928), raised on the same self-healing evidence as cases; held well below cases' 0.965 by the 83-day-dark suspected-deaths channel and the growing pending-outcome reservoir.

F_d(d) is the prior's F_d compressed in time by 9.20/9.44 = 0.974576 and rescaled by 0.935/0.928 = 1.007543:
.021 .050 .087 .132 .186 .247 .311 (d = 0…6); .374 .434 .492 .547 .595 .638 .678 (7…13); .713 .743 .770 .792 .811 .826 .839 (14…20); .851 .861 .869 .876 .883 .888 .892 (21…27); .897 .902 .905 .908 .911 .914 .915 (28…34); asymptote **0.935**.
Median = 9 + (0.500 − 0.492)/(0.547 − 0.492) = 9 + 0.008/0.055 = **9.15 d** (target 9.20; interpolation slack) ✓; E_d[d] ≈ 11.4 × (9.15/9.44) = **≈ 11.0 days**.

**Branch D-C (ages 6,5,4,3,2,1,0):** .311 + .247 + .186 + .132 + .087 + .050 + .021 = **1.034**; /7 = 0.147714 ⇒ **0.852286**
**Branch D-B (ages 5,4,3,2,1,0):** .247 + .186 + .132 + .087 + .050 + .021 = **0.723**; /7 = 0.103286 ⇒ **0.896714**
**Branch D-A (ages 4,3,2,1,0):** .186 + .132 + .087 + .050 + .021 = **0.476**; /7 = 0.068000 ⇒ **0.932000**

Weights **0.75 / 0.18 / 0.07**, same as cases, because the missing days are missing from *both* columns.

**`unreported_this_week` (deaths) = 0.75 × 0.852286 + 0.18 × 0.896714 + 0.07 × 0.932000 = 0.639215 + 0.161409 + 0.065240 = 0.865864 ⇒ 0.866.**

Cumulatives (anchor-independent, flat weights):
- **+1** (F_d = .678 .638 .595 .547 .492 .434 .374): Σ = **3.758**; /7 = 0.536857 ⇒ still **0.463143**
- **+2** (.839 .826 .811 .792 .770 .743 .713): Σ = **5.494**; /7 = 0.784857 ⇒ still **0.215143**
- **+3** (.892 .888 .883 .876 .869 .861 .851): Σ = **6.120**; /7 = 0.874286 ⇒ still **0.125714**
- **+4** (.915 .914 .911 .908 .905 .902 .897): Σ = **6.352**; /7 = 0.907429 ⇒ still **0.092571**

Pure-curve increments on the D-C basis (h0 = 0.852286): +1 = 0.389143, +2 = 0.248000, +3 = 0.089429, +4 = 0.033143, residual 0.092571 (Σ = 0.759715 + 0.092571 = 0.852286 ✓). Branch-blended +1 = 0.75 × 0.389143 + 0.18 × 0.433571 + 0.07 × 0.468857 = **0.402720**; blended total 0.773292 + 0.092571 = **0.865863** ✓.

**Residual.** The curve implies 0.0926, a ratio of 0.0926/0.0421 = **2.20×** the cases curve residual. I set the deaths residual to **0.072**, a ratio of **1.89×** the adopted cases residual (0.038) and a 0.778 discount on the curve (last week: 1.80× and a 0.779 discount). *Ratio up from 1.80×:* the suspected-deaths channel is now **83 days** dark against a cases column the mirror covers to the anchor; the pending-outcome reservoir resumed growing at +9.0/day; the incremental CFR ratio slipped to 1.023. *Held below 2.0×:* the mirror's repairs included the **deaths** cell at 09-16, and the death residence proxy accelerated 16%, matching cases.

Rescale the blended increments to Σ late = 0.866 − 0.072 = 0.794 (factor 0.794/0.773292 = 1.026779): +1 = 0.413504, +2 = 0.254641, +3 = 0.091823, +4 = 0.034031. Then shave +1 by **0.022** (5.3% of the +1 mass — the *same relative* shave as cases, since the reach regression and the cadence evidence apply identically to both columns) and load +2/+3/+4 by 0.013 / 0.006 / 0.003.

| quantity | +1 (10-11) | +2 (10-18) | +3 (10-25) | +4 (11-01) |
|---|---|---|---|---|
| `late_report_fraction` | **0.391** | **0.268** | **0.098** | **0.037** |
| `still_unreported_fraction` | **0.475** | **0.207** | **0.109** | **0.072** |

Coherence: 0.391 + 0.268 + 0.098 + 0.037 = 0.794; + 0.072 = **0.866** ✓; cumulative 0.866 − 0.391 = 0.475 → 0.207 → 0.109 → 0.072 ✓.

**Deaths intervals** come from the same scenario machinery, rescaling F_d in time at fixed asymptote 0.935 (F_d,m(a) = F_d,ref(a × 9.20/m_d)):

| m_d (days) | D-C Σ/7 | h0 (D-C) | h0 (D-B) | h0 (D-A) | **blend** | still_+1 | still_+2 | still_+3 | still_+4 |
|---|---|---|---|---|---|---|---|---|---|
| 5.9 | 1.71680/7 = 0.245257 | 0.754743 | 0.827826 | 0.888086 | **0.777** | 0.2600 | 0.1124 | 0.0809 | 0.0722 |
| 7.7 | 1.27331/7 = 0.181901 | 0.818099 | 0.872976 | 0.917167 | **0.835** | 0.3771 | 0.1623 | 0.1011 | 0.0810 |
| **9.20** | 1.034/7 = 0.147714 | 0.852286 | 0.896714 | 0.932000 | **0.866** | 0.4631 | 0.2151 | 0.1257 | 0.0926 |
| 11.2 | 0.83012/7 = 0.118589 | 0.881411 | 0.916079 | 0.943583 | **0.892** | 0.5573 | 0.2946 | 0.1670 | 0.1160 |
| 14.5 | 0.63183/7 = 0.090261 | 0.909739 | 0.934821 | 0.955006 | **0.917** | 0.6683 | 0.4195 | 0.2539 | 0.1665 |

**Percentile assignment for m_d: p05 ↔ 5.9 d, p15 ↔ 6.8, p25 ↔ 7.7, p35 ↔ 8.4, p50 ↔ 9.20, p65 ↔ 10.1, p75 ↔ 11.2, p85 ↔ 12.6, p90 ↔ 13.4, p95 ↔ 14.5** — a wider *relative* spread than cases (p05/p50 = 0.641, p95/p50 = 1.576), because the suspected-deaths channel has been dark for 83 days, the death residence proxy's out-of-sample record is worse than the case one (−4.6% last week, −4.1% before), and the two routes still disagree by 8.7%. Scenario values are shifted by the same adjustments as the central case (+0.011857 on still_+1; −0.008143 on still_+2; −0.016714 on still_+3; −0.020571 on still_+4), and the +3/+4 tails are widened (+4: lo90 0.024 / hi90 0.168; +3: lo90 0.058 / hi90 0.255) for asymptote uncertainty.

**`late_+1` for deaths is monotone *decreasing* in m_d** (0.505 at m_d = 5.9 down to 0.237 at 14.5), unlike cases, because the deaths curve is already past the peak of that difference — so its quantile ladder simply inverts the m_d ladder. **`late_+2` for deaths is weakly non-monotone**, peaking near m_d ≈ 11.2 at 0.282, which gives a hard m-family ceiling; its upper tail is widened by hand (hi50 0.300 … hi90 0.395) to carry the dump scenario, for the same reason as cases.

**Deaths sit 0.088 above cases at horizon 0** (0.866 vs 0.778), wider than last week's 0.054. Coverage is symmetric (5/7 on both metrics), so the whole gap is delay shape: with only ages 0–4 reliably observed, the two curves separate strongly in relative terms (F(4)/F_d(4) = .323/.186 = **1.74**, against .365/.237 = 1.54 at age 5 last week), and the curve gap itself widened to 3.30 d.

---

## 4. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 09-28…10-04 ≈ **400** (§3.5: surplus-corrected direct 397, propagated 399; ~330–490 across the stated ranges). Applying the adopted profile: ≈ 0.222 × 400 = **89** already captured in reports issued by 10-04; **≈ 201** arriving as late reports in week +1 (by 10-11); ≈ **72** at +2; ≈ **18** at +3; ≈ **5** at +4; **≈ 15 still missing at +4**. (89 + 201 + 72 + 18 + 5 + 15 = 400 ✓)
Cross-check: 89 on-time out of the ≈ **449** booked in 09-28…10-04 leaves **360** of backfill for earlier cohorts = **51.4/day**, against 45.6/day on w/e 09-27 and 61.0/day on w/e 09-20 ✓ (§3.5).

**DRC deaths.** Booked 09-28…10-02 = 4080 − 3924 = **156** over 5 days; weekday-corrected full week ≈ **222**. With F_d(∞) = 0.935 and g = 1, booked = 0.935 × I_d(W) ⇒ naive direct route 222/0.935 = **237**; surplus-corrected (222 − 30)/0.935 = **205**. Propagated route: w/e 09-27 booked 192 at the prior's asymptote 0.928 ⇒ true ≈ 207; × r = 1.00 ⇒ **207**. The two unbiased routes agree to 1%; I adopt **≈ 206**. Then ≈ 0.134 × 206 = **28** captured by 10-04; **≈ 81** at +1; ≈ **55** at +2; ≈ **20** at +3; ≈ **8** at +4; **≈ 15 still missing at +4**. (28 + 81 + 55 + 20 + 8 + 15 = 207 ≈ 206 ✓)

**Internal check on the death:case ratio.** Implied true ratio 206/400 = **0.515**, against the weekday-corrected incremental booking 222/449 = 0.494 and the cumulative 0.4833. It sits **above** the cumulative again, restoring the pattern of every run except last week's. Last week's 0.457 was an artefact of r = 0.85 (with incidence falling, the slower death curve draws death bookings from relatively larger older cohorts); with r = 1 that distortion vanishes. Sequence 0.585 → 0.527 → 0.504 → 0.499 → 0.521 → 0.457 → **0.515**.

---

## 5. Main uncertainties

1. **The trend is genuinely undecided, and that is the dominant uncertainty.** Bookings fell 19% then rose 17%; the two-week product is 0.945. I resolve this ~45/55 between "real decline continuing" and "plateau with ±15% booking noise" and set r = 1.00 (90% 0.85–1.18). If the decline is real, the cohort is nearer 340 cases than 400 and m is nearer 6.5 d, putting the cases headline nearer 0.80.
2. **Testing / capacity scale-up is completely unassessable, and it is exactly the confounder that matters this week.** A +17% booking rebound with a −17% residence time is *equally* consistent with more true cases and with more processing capacity surfacing older backlog. There is no test-count, capacity or denominator series anywhere in `data/processed/`, so I cannot separate them. This is a named gap, not an estimate, and it is the main reason the m-intervals are not tightened despite the two routes agreeing to 2.6%.
3. **The branch-framing correction moved the headline by −0.105 and is a methodological choice, not a data finding.** It rests on the in-repo SitRep numbering (N°135 … N°141, Sundays covered) and on the task's definition of horizon 0 as "reported by `current_week_ending`". Under the prior's snapshot-based convention the number is **0.883**. Both are stated in §3.6 so the series can be read either way.
4. **The prior's central judgement was built on corrupted values.** The 09-23/24/25 isolation figures were parser artefacts; the stock never collapsed. The prior's 0.65/0.35 blend happened to land within 1.6% of the truth, but for the wrong reason, and the inflow-proxy collapse it inferred (0.46) was spurious (truth 0.614, followed by 1.324). Any downstream use of last week's "turn" narrative should be revisited.
5. **The parser channel is now failing systematically**, writing the daily *case* increment into the *deaths* field on 09-28/29/30 and emitting single digits on 10-01. The whole head of the series rests on the mirror alone. If the mirror stalls there is no usable fallback, and the next run's reach could regress sharply.
6. **Two SitRep supersessions in ten days** (09-22 N°131; 10-01 N°140 → N°141) after nine quiet weeks. The published record is moving again. The prior run asserted "unchanged for a ninth week" and was wrong — the 09-22 row was already in the file at its cutoff.
7. **The delay scale still rests on a stock/throughput proxy, never on an observed onset→report lag.** Its out-of-sample record is −0.8%, −0.8%, −6.0%, +0.45%. There is no line list, no onset-date curve and no lab-turnaround field anywhere in `data/processed/`.
8. **Geography and access are invisible.** No health-zone breakdown and no security indicator exist in the repo, so the "3–4-week drag from insecure zones" mechanism cannot be evaluated at all; my +3/+4 mass rests only on the aggregate curve shape and the dumpless-day count.
9. **Fifty-four dumpless days is fifty-four days of material somewhere.** The dump-regime-ended call is at ~88%, but if a reconciliation batch lands in +2 or +3 the +2 (0.180 cases / 0.268 deaths) and +3 (0.044 / 0.098) medians are too low and +1 too high. This is precisely what the hand-widened upper tails on `late_+1`/`late_+2` carry.
10. **The investigation queue has been dark for eight runs.** `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` stop at 08-04 (13393 / 270), **59 days** stale; `national_cumulative_suspected_deaths` at 07-11, **83 days** dark. The isolation stock is the only visible queue.
11. **The Saturday weekday factor is the least stable entry in the table.** A single large Saturday (09-26: +78 cases, +49 deaths) pushed the 6-week Saturday factor to 1.054 / 1.099. Because the current week is missing a Saturday, this factor directly scales the 449 / 222 full-week estimates; a reversion to the old ~0.98 Saturday would lower them by ~1%.
12. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Monday–Sunday epi week labelled by its Sunday is a convention I imposed, verified by the day-of-year arithmetic in §2.1.
13. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — cases **0.038** (90% 0.012–0.098), deaths **0.072** (0.024–0.168) — and even that is an upper-bounded bridge: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment.

---

## 6. What changed from the prior (`reasoning/2026-09-29_future-underreporting.md` / `forecasts/future_underreporting/2026-09-29.csv`)

| quantity | prior (w/e 09-27) | now (w/e 10-04) | driver, with evidence |
|---|---|---|---|
| prior's **weekday-corrected full-week case booking 380** | estimate | **realised 383** | ✓ **−0.8%** — the best weekday-correction result of any run. |
| prior's **full-week death booking 198** | estimate | **realised 192** | ✓ **+3.1%** over-estimate. |
| prior's **booking-date variants** (0.121 cases / 0.146 deaths) | quoted | **realised 0.128 / 0.120** | Cases −0.007 (very good); deaths +0.026 (over, as last week). Deaths' weekday profile remains the noisier one. |
| prior's **Branch A at 0.90** | assumed | ✗ **replaced** | The 09-27 row (N°136, 8116/3924) exists and arrived. Branch A was right about *our snapshot* and wrong about *INSP*. Horizon 0 is defined on INSP's reporting, so the weights move to **0.75 C / 0.18 B / 0.07 A**. Worth **−0.105** on the cases headline. |
| prior's **"contested" isolation values** (0.35 on 453/446/474) | judgement | ✗ **100% artefact** | Mirror now gives **893 / 848 / 828**; parser values retained nowhere. The adopted blend (827) was within 1.6% of the truth (840.43) by luck, not mechanism. |
| prior's **"outdated_INSP_reports.csv unchanged for a ninth week"** | asserted | ✗ **wrong** | A 09-22 supersession with `moved_at` **2026-09-26T00:19** was already in the file at the prior's cutoff. A second (10-01 N°140 → N°141) landed 10-05. |
| prior's **09-16 deaths deletion** | recorded as a rewrite | ✓ **restored to 3605** | The deletion was a transient pipeline loss, not a revision. It also restores the fifth matched-window comparison on deaths. |
| prior's **case residence estimate 15.233 d** for w/e 09-27 | 827-stock proxy | **realised 15.360 d** (840.43 / 54.714) | ✓ **−0.8%**, matching its previous best. |
| prior's **death residence estimate 29.233 d** | same construction | **realised 30.640 d** | ✗ **−4.6%** understated, its second consecutive understatement. |
| prior's **`r` = 0.85/week, 90% [0.70, 1.02]** | central judgement | **1.00/week, 90% [0.85, 1.18]** | The realised Sunday-grid ratio for w/e 09-27 was 383/475 = **0.806**, close to the prior's central value ✓ — but the *following* week booked **449**, a +17% rebound, and the matched windows flipped from 0.769 to **1.032**. The prior's supporting inflow-proxy collapse was an artefact. |
| prior's **~70/30 "genuine turn"** | probabilistic | **~45/55, undecided** | Two-week product 0.945; stock eased only 9.6% over two weeks; recoveries flat at 25–27/day; inflow proxy 0.614 then 1.324. |
| prior's **cohort estimate 350 cases / 160 deaths** for w/e 09-27 | estimate | **re-estimated 399 / 207** | ✗ **−12% / −23%** understated, traceable to the r reversal. Smaller than the prior's own −32%/−42% miss. |
| prior's **dump-regime-ended call (~85%)** | probabilistic | **raised to ~88%** | A fourth dumpless week; **54 days** since 08-09 (169% of the 32-day maximum precedent); cohort-week peak/mean **1.17 / 1.22**, the flattest yet. |
| **case delay median** | 6.63 d | **5.90 d** (−11%) | Residence route 5.95 d, deficit route 5.80 d — a 2.6% gap, the tightest yet. E[d] 8.22 → **7.39 d**. |
| **death delay median** | 9.44 d | **9.20 d** (−2.5%) | Residence route 9.40 d, deficit route 8.65 d. Against a *corrected* prior residence baseline (11.19 d, not 29.233-based 10.68) the death channel accelerated ~16%, matching cases. E_d 11.4 → **11.0 d**. |
| **case–death curve gap** | 2.81 d (ratio 1.424) | **3.30 d (ratio 1.559)** | Pending-outcome reservoir back to +9.0/day; incremental CFR ratio 1.078 → 1.037 → **1.023**; suspected-deaths channel 83 days dark. |
| **anchor coverage** | 6 of 7 days (head lag 3 d) | **5 of 7 days (head lag 4 d)** | Our reach lost a day, though the mirror itself gained eleven and now reaches the anchor. Worth **+0.060** on the cases headline on its own. |
| **cases asymptote / deaths asymptote** | 0.960 / 0.928 | **0.965 / 0.935** | The mirror repaired four previously-defective cells and filled a fifth — in-repo proof that apparently-lost material arrives. Held down by two supersessions in ten days and the 59/83-day-dark suspect channels. |
| DRC cases `unreported_this_week` | 0.839 | **0.778** | **−0.061**: +0.060 geometry/weights, −0.016 curve speed-up, **−0.105 branch-framing correction**. Under the prior's convention it would read **0.883**. |
| DRC cases `late_report_+1` | 0.513 | **0.503** | Lower h0 and a faster curve roughly offset; shave 0.030 → 0.028. |
| DRC cases `still_unreported_+4` | 0.044 | **0.038** | Down on the mirror's demonstrated self-healing and a higher asymptote; held above the 0.902-of-curve floor by the two supersessions and 54 dumpless days. |
| DRC deaths `unreported_this_week` | 0.893 | **0.866** | −0.027: the same geometry gain, more than offset by the branch correction and a slightly faster death curve. |
| **deaths-minus-cases gap at h0** | 0.054 | **0.088** | With only ages 0–4 reliably observed, the curves separate more in relative terms (F/F_d at age 4 = 1.74 vs 1.54 at age 5 last week), and the curve gap itself widened to 3.30 d. |
| DRC deaths `still_unreported_+4` | 0.079 (1.80× cases) | **0.072 (1.89× cases)** | Level down with the higher asymptote; **ratio up** because the pending-outcome reservoir resumed growing, the CFR ratio slipped to 1.023, and the suspected-deaths channel passed 80 days dark. |

Newly confirmed rather than changed: INSP's never-revise-down behaviour on *published* confirmed cumulatives (every repair this week was an addition or a restoration, never a reduction); the unbroken daily SitRep cadence, now with Sunday coverage directly evidenced (N°136 = Sun 09-27 carried normal increments); and the withdrawal of "deaths load late in the week" (deaths' six-week weekday spread 0.90–1.10 vs cases' 0.86–1.13).

---

## 7. Self-check

- All 18 × 19 = 342 fractions ∈ [0, 1]; none is 0.000 or 1.000 ✓ (min 0.005, max 0.917)
- Coherence per metric on the medians: cases 0.503 + 0.180 + 0.044 + 0.013 = 0.740, + 0.038 = **0.778** = `unreported_this_week` ✓; deaths 0.391 + 0.268 + 0.098 + 0.037 = 0.794, + 0.072 = **0.866** ✓
- `still_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, both metrics ✓ (term by term in §3.6 and §3.7). The identities hold **exactly on every scenario path** by construction (§3.6.1 forms `late` as a difference of adjacent `still` values on each path) and approximately at the reported quantiles, as required.
- `still_unreported` non-increasing in k **at every one of the 19 quantile levels**, both metrics — verified row by row; e.g. cases lo90 0.660 ≥ 0.144 ≥ 0.056 ≥ 0.035 ≥ 0.012; cases hi90 0.884 ≥ 0.553 ≥ 0.265 ≥ 0.140 ≥ 0.098; deaths lo90 0.777 ≥ 0.272 ≥ 0.104 ≥ 0.058 ≥ 0.024; deaths hi90 0.917 ≥ 0.680 ≥ 0.411 ≥ 0.255 ≥ 0.168 ✓
- `still_unreported_+k` ≤ `unreported_this_week` at every quantile level: cases hi90 0.553 ≤ 0.884; deaths hi90 0.680 ≤ 0.917 ✓
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified in all 18 rows ✓ (ties permitted and present only in `cases / late_report_fraction / +4`)
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 data rows** + header ✓; `country` = `DRC` on every row ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending` = `horizon_date` at the same +k: 0 → 2026-10-04; +1…+4 → 2026-10-11 / 2026-10-18 / 2026-10-25 / **2026-11-01**, successive Sundays, each verified by day-of-year arithmetic (§2.1) ✓
- Calendar: forecast_date 2026-10-06 is a **Tuesday** (day 279), anchor 2026-10-02 a **Friday** (day 275), `current_week_ending` 2026-10-04 a **Sunday** (day 277) ✓
- Anchor definition satisfied: 2026-10-02 is the latest date on or before the cutoff carrying cumulative confirmed cases (**8442**) or deaths (**4080**) ✓
- Metrics never merged; the deaths profile is derived from its own curve F_d, its own residence proxy and its own residual ✓
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `forecasts/future_underreporting/2026-09-29.csv` or `reasoning/2026-09-29_future-underreporting.md`. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence, weekday and clearance-rate arithmetic and validated against the in-repo decomposition of the week's ≈449 bookings ✓
- Source reconciliation declared: **2026-08-25** deaths **2744** (INSP N°103) preferred over the mirror's 2755; **2026-08-08** parser 4294 / 1960 preferred over the mirror's 4209 / 1916. For 09-12 … 10-01 the pipeline's `github_retained` resolution is adopted on all ten new conflicts; the parser's head values are rejected on the documented column-registration failure (§1.1) ✓
- Data-quality exclusions declared: the **2026-08-05** row excluded; the 2026-08-06 `suspected_cases` = 22 disregarded. The prior run's three "contested" isolation values and three junk `recovered` values are now **superseded by mirror values** and the mirror values are used. No cohort-week cases or deaths value required correction ✓
- Scope: this is a **reporting-delay / backfill nowcast among the eventually-reported cases and deaths of week 09-28…10-04**, not a four-week count forecast, and it **excludes never-reported cases and deaths** (those belong to the separate underreporting task) ✓
- Safety scope: only population-level surveillance aggregates (cumulative confirmed cases, deaths, recoveries, isolation stock), publication cadence and pipeline provenance metadata were used. No laboratory, diagnostic, clinical, sample-handling or other operational/protocol-level content was retrieved, restated or inferred; none is present in the files read ✓
