# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC)

**forecast_date:** 2026-09-29 (pipeline runtime contract; no clock, no web, no code execution — all arithmetic by hand)
**Information cutoff:** 2026-09-29T00:00:00Z
**Output CSV:** `forecasts/future_underreporting/2026-09-29.csv` (18 data rows + header, DRC only). No prior file for this date ⇒ **no `_v` suffix**.
**Mounted prior:** `forecasts/future_underreporting/2026-09-22.csv` + `reasoning/2026-09-22_future-underreporting.md`. §7 scores it line by line. **The single biggest change this run is a reversal of last week's central judgement**: last week I resolved the booking slowdown ~80/20 toward "confirmation bottleneck, not an epidemic turn" and set `r` = 1.02/week. This week the isolation-stock evidence that carried that call has flipped sign, and I move to `r` = 0.85/week.

**What this file is / is not.** A **reporting-delay (backfill) nowcast** for one cohort: cases with symptom onset (deaths with date of death) in **2026-09-21 → 2026-09-27** that will *eventually* be reported as confirmed. It answers "how much of that week is missing from the report we now hold, and how fast does it fill in?" It is **not** a four-week count forecast and **not** the permanent undercount (`forecasts/underreporting/…`). The only bridge to permanent underreporting is `still_unreported_fraction` at **+4**, and even that is an upper-bounded bridge, not a never-reported estimate.

---

## 1. Sources actually read (in-repo only)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-09-26** (**8 new dated rows** since the last run: 09-19 … 09-26). Also `national_cumulative_recovered_cases` (ends 09-22, 1951) and `national_suspected_cases_in_isolation` (ends 09-25, 474). **One previously published value was removed**: the 09-16 deaths cell, which read **3605** at the last run, is now **blank** (`DRC,2026-09-16,7475,,1798,,,905,`). That is the first row rewrite in three runs and it lands on the deaths column. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror plus an INSP-PDF parser fallback. Mirror per-indicator `latest_date` **2026-09-21** (cases **7773**, deaths **3759**, recovered **1935**, isolation **839**) — the mirror advanced 5 days (09-16 → 09-21); all seven files now `downloaded_this_run: false` **with `used_local_cache: true`** (last run both were false). The three suspect channels are frozen for a **seventh** consecutive run: `national_cumulative_suspected_cases` **2026-08-04 / 270**, `national_suspected_cases_under_investigation` **2026-08-04 / 13393**, `national_cumulative_suspected_deaths` **2026-07-11 / 91**. `insp_fallback`: date **2026-09-26**, SitRep **N°135**, cases **8067**, deaths **3901**, `post_url` `insp.cd/sitrep-n135-mve-bdbv-26-09-2026/`. **Six new `insp_gap_fallbacks`**: 09-20 (N°129: 7733/3732), 09-22 (N°131: 7820/3779, isolation 885, recovered 1951), 09-23 (N°132: 7890/3799, isolation 453, recovered junk **"70"**), 09-24 (N°133: 7946/3833, isolation 446, recovered junk **"56"**), 09-25 (N°134: 7989/3852, isolation 474, recovered junk **"43"**), 09-26 (N°135). `parser_preferred_dates` unchanged at `[2026-08-08, 2026-08-25]`; no new `github_parser_conflicts`. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged for a ninth week** — 3 superseded PDFs, newest `moved_at` 2026-07-28. No republication/supersession event in nine weeks. |
| `reasoning/2026-09-22_future-underreporting.md` | The mounted prior. Its weekday-factor table, branch construction, curve calibration constants (m/R = 0.4677 cases, m_d/R_d = 0.3653 deaths), adopted curves and cohort estimates are all scored in §7. |
| `forecasts/future_underreporting/2026-09-22.csv` | The prior's published numbers, scored in §7. |

**Scope.** This run forecasts **DRC only** (`country` = `DRC`), per the task frame; Uganda enters only through the separate spillover forecast and is not in this CSV.

**Authority / reconciliation.** DRC = INSP, the national authority. Two channels coexist: the **mirror** (ends 09-21) and the **INSP PDF parser** (ends 09-26); the parser is the fresher channel by five days. Standing reconciliations retained unchanged: **2026-08-25 deaths = 2744** (INSP N°103 preferred over the mirror's 2755) and **2026-08-08 = 4294 / 1960** (parser preferred). No *new* same-date disagreement this run.

### 1.1 Data quality in and around the cohort week

| date | cases | deaths | recovered | isolation | channel |
|---|---|---|---|---|---|
| 09-19 | 7672 | 3699 | 1879 | 886 | mirror |
| 09-20 | 7733 | 3732 | — | — | parser N°129 |
| **09-21 (Mon)** | **7773** | **3759** | 1935 | **839** | mirror (head) |
| **09-22 (Tue)** | **7820** | **3779** | 1951 | **885** | parser N°131 |
| **09-23 (Wed)** | **7890** | **3799** | — (junk "70") | **453** | parser N°132 |
| **09-24 (Thu)** | **7946** | **3833** | — (junk "56") | **446** | parser N°133 |
| **09-25 (Fri)** | **7989** | **3852** | — (junk "43") | **474** | parser N°134 |
| **09-26 (Sat)** | **8067** | **3901** | — | — | parser N°135 (anchor) |
| **09-27 (Sun)** | *no row* | *no row* | — | — | — |

**Defect rate on cases and deaths in the cohort week: 0/6 = 0%** — a fourth consecutive clean cohort week on the two forecast metrics. Cases and deaths are monotone non-decreasing over every used row (08-05 excluded).

**But two new data-integrity defects appeared, and both matter below.**
1. **A row rewrite.** The 09-16 deaths value **3605** (present last run, used in last run's arithmetic) has been **deleted**. INSP does not revise a published confirmed cumulative down, so this is a pipeline/extraction loss rather than an epidemiological revision — but it breaks the "zero rewrites" record and it removes one matched-window comparison on deaths (§3.1). It is the reason the deaths asymptote is nudged down in §3.7.
2. **Three consecutive junk `recovered` values** (09-23 "70", 09-24 "56", 09-25 "43"), arithmetically impossible against 1951 on 09-22. The pipeline correctly left them blank in the combined CSV and I disregard them — the same failure mode as 09-12 ("7") and 09-17 ("7"), now fired three days running. **Critically, the `isolation` values on those same three rows (453, 446, 474) are roughly half the 09-21/09-22 level (839, 885)**, so they sit on rows whose sibling field is demonstrably mis-parsed. §3.3 treats them as contested rather than accepting or discarding them.

**Earlier exclusions retained unchanged:** the 2026-08-05 row (cases "1", deaths "850") is excluded; the 2026-08-06 row's `suspected_cases` = 22 is disregarded. **Basis: confirmed cases and confirmed deaths only.** Suspected counts are used *as pipeline evidence about delay*, never added to any count. Metrics are never merged.

### 1.2 Publication channel: cadence still unbroken, our reach improved by a day

SitRep numbering: **N°129 = 09-20 → N°131 = 09-22 → N°132 = 09-23 → N°133 = 09-24 → N°134 = 09-25 → N°135 = 09-26**. 135 − 129 = **6 report numbers over 6 calendar days**, so INSP published on every day 09-21 … 09-26 (N°130 = 09-21) with **no skipped number**, Sunday 09-20 included. Ninth week with `outdated_INSP_reports.csv` unchanged, i.e. no SitRep republished or superseded since 07-28.

**Head lag of the data available to this run = 3 days** (anchor 09-26 vs forecast_date 09-29), against **2, 3, 3, 4** on the four previous runs — the reach **recovered a day**. The mirror's own reach also improved, from forecast_date − 6 to forecast_date − 8… no: mirror head 09-21 vs forecast_date 09-29 = −8 days, against −6 last run, so the **mirror slipped two days while the parser gained one**. The parser is now carrying the series alone for five of the last six days. As before, URL slug dates are *report* dates, not posting dates, so the repo still contains **no** measurement of INSP's posting lag — only of our pipeline's reach.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a **Thursday**, so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Days-before-month: Jan 0, … Aug 212, Sep 243, Oct 273.

- **2026-09-29** = 243 + 29 = day **272**; 271 = 7×38 + 5 ⇒ Thursday + 5 = **Tuesday** ✓ (all ten runs have been Tuesdays).
- **2026-09-27** = day **270**; 269 = 7×38 + 3 ⇒ **Sunday** ✓ → `current_week_ending`.
- **2026-09-21** = day **264**; 263 = 7×37 + 4 ⇒ **Monday** ✓ → week start.
- **2026-09-26** = day **269**; 268 = 7×38 + 2 ⇒ **Saturday** ✓ → the anchor is a **Saturday**, one day short of the week end (last run it was a Friday, two days short). **This geometry improvement is the largest single driver of this week's headline fall.**
- Horizons: **2026-10-04** = 273 + 4 = 277, 276 = 7×39 + 3 ⇒ Sunday ✓; **2026-10-11** = 284 ⇒ Sunday ✓; **2026-10-18** = 291 ⇒ Sunday ✓; **2026-10-25** = 298, 297 = 7×42 + 3 ⇒ Sunday ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (as in all nine priors).

### 2.2 Current week, anchor, horizons

- **`current_week_ending` = 2026-09-27** (epi week Mon 09-21 → Sun 09-27) — the latest Sunday on or before forecast_date 09-29.
- **`anchor_date` = 2026-09-26** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. **`anchor` = 8067 confirmed cases and 3901 confirmed deaths** (INSP SitRep N°135).
- **Anchor position.** Cohort-day ages at the anchor: 09-21 → 5, 09-22 → 4, 09-23 → 3, 09-24 → 2, 09-25 → 1, 09-26 → 0, **09-27 → unobserved (F = 0)** ⇒ **6 of 7** days for cases **and** 6 of 7 for deaths (last run 5 of 7). Coverage is symmetric between metrics, so the whole cases-vs-deaths difference below is **delay shape**, not coverage.
- **Horizons.** +1 = **2026-10-04**, +2 = **2026-10-11**, +3 = **2026-10-18**, +4 = **2026-10-25**. Horizon 0 = as reported by `current_week_ending`, i.e. as of the anchor.

### 2.3 Cohort definition, and the booking-date variant (scored)

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 09-21 → 09-27, deaths that **occurred** in that window — not of cases whose lab confirmation happened to be *booked* that week. That is what makes it a reporting-delay statement, and why the onset→report lag enters directly.

**Weekday factors, refreshed to five complete weeks** (each day's increment as a ratio to its own week's mean; w/e 08-23 … 09-20). The w/e 09-20 daily increments, now complete, are cases Mon 87, Tue 59, Wed 71, Thu 66, Fri 73, Sat 58, Sun 61 (Σ = 475, mean 67.857) and deaths 35, 32, 28, 34, 37, 23, 33 (Σ = 222, mean 31.714), giving ratios cases 1.282 / 0.870 / 1.046 / 0.973 / 1.076 / 0.855 / 0.899 and deaths 1.104 / 1.009 / 0.883 / 1.072 / 1.167 / 0.725 / 1.041. Averaging into the prior four-week table:

| weekday | cases (5-week mean) | deaths (5-week mean) |
|---|---|---|
| Mon | 1.0396 | 1.0884 |
| Tue | 0.9484 | 0.9862 |
| Wed | 1.0948 | 0.9394 |
| Thu | 1.0138 | 0.9596 |
| Fri | 1.0720 | 1.0476 |
| Sat | 0.9798 | 0.9612 |
| Sun | **0.8518** | 1.0178 |
| **Σ** | **7.000** ✓ | **7.000** ✓ |

(Worked example, cases Monday: (0.979 × 4 + 1.282)/5 = 5.198/5 = 1.0396.) Sunday remains the low-booking day for **cases** (0.852) and is unremarkable for **deaths** (1.018) — the prior's withdrawal of "deaths load late in the week" is upheld a second week.

**Current week observes Mon–Sat; only Sunday 09-27 is missing.**
Mon–Sat weight: cases 7.0000 − 0.8518 = **6.1482** of 7 (87.83%, vs the naive 85.71%); deaths 7.0000 − 1.0178 = **5.9822** of 7 (85.46%).
Printed 6-day increments: cases 8067 − 7733 = **334**; deaths 3901 − 3732 = **169**.
Weekday-corrected full-week booking estimates: cases 334 × 7/6.1482 = 334 × 1.138543 = **380**; deaths 169 × 7/5.9822 = 169 × 1.170138 = **198**.
⇒ **booking-date** truncation 1 − 334/380 = **0.121** (cases) and 1 − 169/198 = **0.146** (deaths). Anyone consuming this CSV as "revision of the printed increment" must use **≈0.12 / ≈0.15**, *not* the 0.839 / 0.893 headlines. The epidemiologically meaningful backfill question is necessarily occurrence-based.

---

## 3. Truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the Sunday grid — a second, larger fall

Cumulative confirmed read directly off the CSV; **no interpolation needed on any Sunday** (09-20 and 09-13 both have rows).

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 08-30 | 6100 | 516 | 2950 | 270 |
| 09-06 | 6686 | 586 | 3226 | 276 |
| 09-13 | 7258 | 572 | 3510 | 284 |
| **09-20** | **7733** | **475** | **3732** | **222** |
| **09-27 (current)** | **8067 @ 09-26** | **334 over 6 d** | **3901 @ 09-26** | **169 over 6 d** |

**Booked rates per day:** cases 83.71 → 81.71 → **67.86** → **54.29** (380/7); deaths 39.43 → 40.57 → **31.71** → **28.29** (198/7).
Week-over-week: cases **−17.0%** then **−20.0%**; deaths **−21.8%** then **−10.8%**. Two consecutive double-digit falls on cases.

**Matched trailing-7-day windows, cases** (C(D) − C(D−7) against the same statistic 7 days earlier):

| window end | cases | 7 d earlier | cases | ratio |
|---|---|---|---|---|
| 09-21 | 7773 − 7345 = 428 | 09-14 | 7345 − 6757 = 588 | 0.7279 |
| 09-22 | 7820 − 7404 = 416 | 09-15 | 7404 − 6843 = 561 | 0.7415 |
| 09-23 | 7890 − 7475 = 415 | 09-16 | 7475 − 6942 = 533 | 0.7786 |
| 09-24 | 7946 − 7541 = 405 | 09-17 | 7541 − 7022 = 519 | 0.7803 |
| 09-25 | 7989 − 7614 = 375 | 09-18 | 7614 − 7113 = 501 | 0.7485 |
| 09-26 | 8067 − 7672 = 395 | 09-19 | 7672 − 7200 = 472 | 0.8369 |

Σ = 4.6137; mean = **0.7690** (last run 0.9195).

**Matched trailing-7-day windows, deaths** — only **five** usable, because the 09-16 deaths cell was deleted (§1.1), which kills the 09-23 comparison:

| window end | deaths | 7 d earlier | deaths | ratio |
|---|---|---|---|---|
| 09-21 | 3759 − 3545 = 214 | 09-14 | 3545 − 3267 = 278 | 0.7698 |
| 09-22 | 3779 − 3577 = 202 | 09-15 | 3577 − 3310 = 267 | 0.7566 |
| 09-24 | 3833 − 3639 = 194 | 09-17 | 3639 − 3398 = 241 | 0.8050 |
| 09-25 | 3852 − 3676 = 176 | 09-18 | 3676 − 3437 = 239 | 0.7364 |
| 09-26 | 3901 − 3699 = 202 | 09-19 | 3699 − 3475 = 224 | 0.9018 |

Σ = 3.9696; mean = **0.7939** (last run 0.9126).

**Daily increments across the cohort window:** cases 09-21 +40, 09-22 +47, 09-23 +70, 09-24 +56, 09-25 +43, 09-26 +78 (Σ = 334 ✓); deaths +27, +20, +20, +34, +19, +49 (Σ = 169 ✓). Peak/mean = 78/55.7 = **1.40** (cases) and 49/28.2 = **1.74** (deaths). Both above last week's 1.22 / 1.11 but far below any historical dump: the 09-26 step is a single Saturday, and the weekday table puts Saturday *below* average, so the +78 / +49 is a mild end-of-week catch-up, **not a reconciliation dump**.

### 3.2 The dump regime: 48 dumpless days

Dump inventory unchanged in composition: elevated joint case+death steps on 05-28/29, 06-29/30, 07-06, 07-22, 08-09 ⇒ inter-dump gaps **32, 7, 16, 18** days (mean 18.25, max **32**). At the anchor 09-26, **48 days** have elapsed since 08-09 — **150% of the maximum precedent**. The "dump regime has ended, replaced by a distributed trickle" call, at ~70% two runs ago and ~80% last run, goes to **~85%**. This shapes the +2/+3 loading in §3.6: a large late batch is now the *tail* scenario, not the central one.

### 3.3 Right-truncation / backlog depth at the anchor — and the contested isolation stock

This is where the run's central judgement is made, so the contested values are handled explicitly rather than silently.

**Isolation-stock weekly means, chained by weekday-matched scaling** (each week estimated from the previous week's adopted mean times the ratio over the weekdays present in both):
- w/e 09-06, all 7 days: (830 + 869 + 770 + 738 + 817 + 851 + 819) = 5694/7 = **813.43**
- w/e 09-13, 5 days present: (813 + 833 + 823 + 837 + 905)/5 = 842.20; same 5 weekdays in w/e 09-06 = (830 + 869 + 770 + 738 + 819)/5 = 805.20 ⇒ 813.43 × (842.20/805.20) = 813.43 × 1.045951 = **850.8**
- w/e 09-20, 4 days present (938, 930, 905, 886); common weekdays with data in w/e 09-13 are Mon/Tue/Wed only ⇒ (938 + 930 + 905)/3 = 924.33 vs (813 + 833 + 823)/3 = 823.00, ratio **1.12313** ⇒ 850.8 × 1.12313 = 955.5. The raw 4-day mean is 914.75. I adopt the 0.75/0.25 blend **0.75 × 955.5 + 0.25 × 914.75 = 945.3 ⇒ 945** (the raw mean is informative because Sat 886 is genuinely below the Mon–Wed run).
- **current week**, 5 values present but three contested:
  - *Variant B (trust only 09-21, 09-22):* Mon+Tue = (839 + 885)/2 = 862.0 vs w/e 09-20 Mon+Tue = (938 + 930)/2 = 934.0 ⇒ ratio 0.92291 ⇒ 945 × 0.92291 = **872.2**
  - *Variant A (accept 453 as well):* Mon–Wed = (839 + 885 + 453)/3 = 725.67 vs 924.33 ⇒ ratio 0.78508 ⇒ 945 × 0.78508 = **741.9**
  - **Adopted: 0.65 B / 0.35 A = 0.65 × 872.2 + 0.35 × 741.9 = 566.9 + 259.7 = 826.6 ⇒ 827.** *Judgment call, stated plainly:* the three low values are internally consistent (a flat 453/446/474 plateau, which argues they are real) but they sit on the three rows whose `recovered` field is demonstrably junk (70/56/43), and a halving of the suspected-case stock in one day with **no** corresponding surge in confirmations or discharges is mechanically hard. I therefore lean 65/35 to the parsing-artefact reading, and carry the resulting 742–872 range into the intervals.

Sequence of adopted weekly means: 813.43 → 850.8 → **945** → **827**. The stock peaked in w/e 09-20 (the 938 on 09-14 is the series maximum) and has **fallen 12.5%**.

**Clearance rate (case confirmations/day ÷ isolation stock):** 83.71/813.43 = 0.10292 → 81.71/850.8 = 0.09604 → 67.86/945 = **0.07181** → 54.29/827 = **0.06565** (−8.6%).
**Implied case residence time (stock ÷ confirmation throughput):** 9.717 d → 10.412 d → 945/67.86 = **13.926 d** → 827/54.29 = **15.233 d** (**+9.4%**). *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy (stock ÷ deaths/day):** 20.630 → 20.971 → 945/31.71 = **29.801** → 827/28.29 = **29.233** (**−1.9%**).

⇒ **The two channels have decoupled: the case pipeline slowed a further 9.4%, the death pipeline went flat.** That is the basis for narrowing the case–death curve gap in §3.7.

**The decisive test — is the inflow falling too?** inflow ≈ Δstock/day + outflow (confirmations + discards).
- w/e 09-20: (945 − 850.8)/7 = +13.46/day, plus confirmations 67.86 ⇒ ≈ **81.3/day + discards**
- current: (827 − 945)/7 = **−16.86**/day, plus confirmations 54.29 ⇒ ≈ **37.4/day + discards**
Ratio ignoring discards = 37.4/81.3 = **0.460** (Variant B alone: (872.2 − 945)/7 = −10.4 + 54.29 = 43.9 ⇒ **0.540**; Variant A: 24.9 ⇒ **0.306**).

**This is the reversal.** Last run the same proxy read **0.967** — presentations flat while confirmations fell — which is the signature of a confirmation bottleneck, and I weighted it 80/20 against a genuine turn. This week the stock is *falling* while confirmations are *also* falling, so the proxy reads 0.31–0.54 on every variant. A lab catch-up would drain the stock **and raise** confirmations; confirmations fell 20%. The only reading consistent with stock ↓, confirmations ↓, and matched windows at 0.77 is **falling presentation of suspected cases**, i.e. a real decline in incidence.

**Corroboration from the outcome side.** `national_cumulative_recovered_cases`: 1798 (09-16) → 1879 (09-19) → 1935 (09-21) → **1951 (09-22)**; 09-16 → 09-22 = 153 over 6 days = **25.5/day**, against 23.29/day (w/e 09-13) and ~24.0/day (partial w/e 09-20) — recoveries are **up ~6%** while confirmations fall 20%. That lag pattern (discharges still running at the level set by admissions 2–3 weeks earlier) is what a post-peak week looks like; a confirmation bottleneck would not produce it.

**Pending-outcome reservoir** (cases − deaths − recovered at the latest date carrying recovered): 7258 − 3510 − 1726 = 2022 (09-13, 27.86%) → 7475 − 3605 − 1798 = 2072 (09-16, 27.72%) → 7773 − 3759 − 1935 = **2079** (09-21, 26.75%) → 7820 − 3779 − 1951 = **2090** (09-22, **26.73%**). Absolute rise 09-16 → 09-22 = +18 over 6 d = **+3.0/day**, against +16.7/day the week before — an 82% deceleration; the *share* falls for an eighth consecutive week.

**Crude CFR is flat.** 3510/7258 = 0.483604 (09-13); 3732/7733 = 0.482606 (09-20) ⇒ ln(0.482606/0.483604)/7 = **−0.0295%/day**; 3901/8067 = 0.483574 (09-26) ⇒ ln(0.483574/0.482606)/6 = **+0.0334%/day**. Oscillating around zero, as for seven weeks.
**Incremental (booked, weekday-corrected) CFR:** w/e 09-20 = 222/475 = 0.4674 vs cumulative 0.4826 ⇒ ratio **0.968**; current = 198/380 = 0.5211 vs 0.4836 ⇒ ratio **1.078**. Sequence 1.027 → 0.968 → **1.078**: deaths booked *faster* than cases this week, which is direct evidence for the narrowing curve gap adopted in §3.7.

**What the permitted evidence does not let me assess.** There is still **no line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-count series, no health-zone breakdown and no access/security indicator** anywhere in `data/processed/`. Consequently: (i) the onset-vs-report gap is inferred **only** through the stock/throughput residence proxy, never observed; (ii) **testing scale-up cannot be assessed at all** for DRC — there is no denominator series, so I cannot separate "more tests surfacing older backlog" from "fewer specimens arriving"; (iii) **insecure-zone drag cannot be assessed** — no geography; (iv) the investigation queue is invisible, since `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` have been frozen at 08-04 for **53 days** and `national_cumulative_suspected_deaths` at 07-11 for **77 days**. These gaps are the main reason the 90% intervals below are wide.

### 3.4 Resolving the trend — `r` moves from 1.02 to 0.85

| Reading | Supporting evidence | Against |
|---|---|---|
| **True incidence has turned down** (r ≈ 0.78–0.85) | six matched trailing-7-day case ratios averaging **0.7690**; deaths **0.7939**; Sunday-grid 475/572 = 0.830; **isolation inflow proxy 0.31–0.54**; the isolation stock down 12.5% from its series high; the pending-outcome reservoir's growth down 82%; recoveries throughput up 6% (post-peak discharge lag) | the inflow proxy rests on the contested 09-23/24/25 stock values on one branch |
| **Delay still lengthening, bookings postponed** (r ≈ 1.00) | case residence still rose **+9.4%**, so *some* of the fall is postponement | the rise is a third of last week's +32.7%, and the death-side residence went **flat (−1.9%)**; a bottleneck cannot drain the stock |

**Quantifying the residual delay-lengthening.** With E[d]/R ≈ 7.32/13.926 = 0.5256 (last run's mean lag over the realised residence), ΔR = 15.233 − 13.926 = 1.307 d ⇒ **ΔE ≈ 0.69 d** (last run 1.4 d). A one-off lengthening of the mean lag by ΔE removes ≈ I·ΔE bookings from the transition; at I ≈ 55/day that is ≈ 38 cases. Adding them back: (380 + 38)/475 = **0.880**.

Four channels for `r`: Sunday grid **0.800** (380/475), transition-corrected **0.880**, matched windows **0.769**, inflow proxy **0.460–0.540** (a lower bound, since it subtracts an unobserved discard stream that scales with throughput). Discarding the inflow proxy's level and using only its *direction*, the mean of the first three is (0.800 + 0.880 + 0.769)/3 = **0.816**. I adopt **`r` = 0.85/week**, a shade above that average because the residence proxy is still rising and the parser-only head could itself be running short, with a 90% range **0.70–1.02**. The resolution is now **~70/30 toward a genuine turn** (last run ~80/20 toward a bottleneck).

Daily factor **g = 0.85^(1/7) = exp(−0.162519/7) = exp(−0.0232170) = 0.977050** (check: 0.977050⁷ = exp(−0.162519) = 0.85000 ✓).

### 3.5 Daily reporting curve F(d) for DRC cases

Let F(d) = P(an occurrence is booked in a SitRep within d days). Scale from the measured case residence, calibrated on the 08-25 run's median 4.6 d at R = 9.836 ⇒ **m/R = 0.4677**.
- *Residence route:* R = 15.233 ⇒ m = 0.4677 × 15.233 = **7.13 d**.
- *Deficit route:* expected bookings at unchanged delay and r = 0.85 are 475 × 0.85 = 403.75 against 380 observed ⇒ deficit ≈ 24 at I ≈ 55/day ⇒ ΔE ≈ 0.44 d on E[d] = 7.32 ⇒ E[d] ≈ 7.76; with E[d]/m = 7.32/5.82 = 1.258 ⇒ m ≈ **6.17 d**.

I adopt **median 6.63 days** (prior 5.82 d, **+14%**), between the two routes and below their midpoint of 6.65 only trivially, but deliberately nearer the deficit route than a straight average of days would give, because **the isolation stock underlying the residence route is the most contested it has ever been** (742–872 across variants ⇒ m from 6.39 to 7.51). Held from going slower by: unbroken publication cadence (six SitRep numbers over six days), a fourth consecutive defect-free cohort week on cases and deaths, head lag recovered from 4 to 3 days, and 6 of 7 cohort days observed.

**Asymptote 0.960** (residual 0.040), down from 0.962. *For the fall:* 48 dumpless days of ageing material; suspect channels dark 53/77 days; a **row rewrite** (09-16 deaths) and three junk `recovered` values. *Against a bigger fall:* INSP never revises a published confirmed cumulative down, so all correction is forward addition; no republication in nine weeks; reach improved; and in a **declining** epidemic the upstream queue shrinks, which shortens rather than lengthens ultimate non-reporting.

F(d) is the prior's adopted curve compressed in time by 5.82/6.63 = 0.8818 and rescaled by 0.960/0.962:

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .062 | .119 | .193 | .278 | .365 | .451 |

continuing .529 .599 .659 .712 .757 .792 .821 (d = 7…13); .844 .863 .878 .891 .901 .910 .917 (14…20); .923 .928 .932 .936 .939 .942 .944 (21…27); .946 .948 .948 .949 .950 .952 .953 (28…34); asymptote **0.960**.

Median: F(6) = .451, F(7) = .529 ⇒ 6 + (0.500 − 0.451)/(0.529 − 0.451) = 6 + 0.049/0.078 = **6.63 days** ✓
Mean lag conditional on ever being reported, E[d] = Σ_{d≥0}(1 − F(d)/0.960) = 7.376042 (d = 0…13) + 0.537500 (14…20) + 0.183334 (21…27) + 0.077083 (28…34) = 8.173959, plus a ≈0.05 tail ⇒ **E[d] ≈ 8.22 days** (prior 7.32 d, **+12%**).

**Growth weights.** Cohort days 09-21 (i = 0) … 09-27 (i = 6), w_i = g^i with g = 0.977050:
w = 1.000000, 0.977050, 0.954627, 0.932725, 0.911319, 0.890409, 0.869976; **Σw = 6.536106**.
(Note the sign flip from every prior run: with r < 1 the *later*, less-observed cohort days now carry *less* weight, which lowers the headline by ≈0.006 relative to flat weights.)

**Branch A — no 09-27 value exists in any channel (ages 5,4,3,2,1,0 then F = 0):**
.365(1.000000) + .278(0.977050) + .193(0.954627) + .119(0.932725) + .062(0.911319) + .022(0.890409)
= 0.365000 + 0.271620 + 0.184243 + 0.110994 + 0.056502 + 0.019589 = **1.007948**; /6.536106 = **0.154212**
⇒ `unreported` = 1 − 0.15421 = **0.84579**

**Branch B — a 09-27 figure exists in the authoritative channel that our snapshot missed (ages 6,5,4,3,2,1,0):**
.451(1.000000) + .365(0.977050) + .278(0.954627) + .193(0.932725) + .119(0.911319) + .062(0.890409) + .022(0.869976)
= 0.451000 + 0.356623 + 0.265386 + 0.180016 + 0.108447 + 0.055205 + 0.019139 = **1.435816**; /6.536106 = **0.219665** ⇒ **0.78034**

**Branch weights 0.90 A / 0.10 B — unchanged, and now upheld a fourth time.** Last run's Branch A assumed no 09-19/09-20 values were available at the 09-18 anchor; both rows have since arrived (09-19 with all four indicators from the mirror, 09-20 from parser N°129). Our pipeline's reach has been forecast_date − 2, −3, −3, −4, **−3** across five runs on both channels, so a same-week Sunday value at a Tuesday cutoff would require reach −2, which has happened once. B = **0.10** is the residual probability that N°136 (09-27) was posted and simply not indexed.

**`unreported_this_week` (cases) = 0.90 × 0.84579 + 0.10 × 0.78034 = 0.761211 + 0.078034 = 0.839245 ⇒ 0.839.**

*Decomposition of the change from last week's 0.884 (−0.045):*
- **anchor geometry + growth weights** (5/7 → 6/7 observed days; head lag 4 → 3; r 1.02 → 0.85): re-running **last week's** curve (m = 5.82, asymptote .962) on this week's ages and this week's weights gives A = 1.166807/6.536106 = 0.178520 ⇒ 0.82148, B = 1.650030/6.536106 = 0.252449 ⇒ 0.74755, blend **0.814** ⇒ **−0.070**. Mechanical.
- **curve slowdown** (median 5.82 → 6.63 d, asymptote .962 → .960): 0.814 → **0.839** ⇒ **+0.025**
- **branch weights:** unchanged ⇒ 0.000
Net **−0.045**. So the fall is *entirely* mechanical; the pipeline itself got slower, pushing the other way.

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4 — these do **not** depend on the anchor branch):
- **+1** (F = .821 .792 .757 .712 .659 .599 .529): 0.821000 + 0.773824 + 0.722653 + 0.664100 + 0.600559 + 0.533355 + 0.460217 = **4.575708**; /6.536106 = 0.699912 ⇒ still **0.300088**
- **+2** (.917 .910 .901 .891 .878 .863 .844): 0.917000 + 0.889116 + 0.860119 + 0.831058 + 0.800138 + 0.768423 + 0.734259 = **5.800113**; /6.536106 = 0.887394 ⇒ still **0.112606**
- **+3** (.944 .942 .939 .936 .932 .928 .923): 0.944000 + 0.920381 + 0.896395 + 0.873031 + 0.849349 + 0.826300 + 0.802987 = **6.112443**; /6.536106 = 0.935176 ⇒ still **0.064824**
- **+4** (.953 .952 .950 .949 .948 .948 .946): 0.953000 + 0.930152 + 0.906896 + 0.885156 + 0.863930 + 0.844108 + 0.822996 = **6.206238**; /6.536106 = 0.949526 ⇒ still **0.050474**

Pure-curve increments on the Branch-A basis (h0 = 0.845788): +1 = 0.545700, +2 = 0.187482, +3 = 0.047782, +4 = 0.014350, residual 0.050474 (Σ = 0.795314 + 0.050474 = 0.845788 ✓). Branch-blending (the +k cumulatives are anchor-independent, so only the +1 increment changes): +1 = 0.90 × 0.545700 + 0.10 × (0.780335 − 0.300088) = 0.491130 + 0.048025 = **0.539155**; blended total 0.788769 + 0.050474 = **0.839243** ✓.

**Validation — decompose the observed 334 / 380.** With a *declining* epidemic and a stable curve, booked(W) ≈ F(∞) · I(W) · g^(−E[d]); g^(−8.22) = exp(8.22 × 0.023217) = exp(0.190844) = **1.21029**, so booked = 0.960 × 1.21029 = **1.16188 × I(W)**. (The factor exceeds 1 because, when incidence is falling, a week's bookings are drawn from *larger* earlier cohorts.)
- *Naive direct route:* 380/1.16188 = **327** true cases.
- *Transition-corrected direct route:* adding the ≈38-case ΔE deficit, (380 + 38)/1.16188 = **360**.
- *Propagated route:* w/e 09-20 booked 475; at last week's curve (asymptote .962, E[d] = 7.32) but this week's g, the factor is 0.962 × exp(7.32 × 0.023217) = 0.962 × 1.185245 = 1.140206 ⇒ true w/e 09-20 ≈ 475/1.140206 = **417**; × r = 0.85 ⇒ **354** for w/e 09-27.
The two unbiased routes agree to 1.7% (360 vs 354). I adopt **≈ 350 true cases** in 09-21…09-27 (roughly **280–440** across r ∈ [0.70, 1.02], ΔE ∈ [0.2, 1.2] and curve variation).
*Trickle check:* on-time-in-report from the current cohort = (1 − 0.839) × 350 = 0.161 × 350 = **56** cases, so of the ≈ **380** booked in 09-21…09-27, ≈ **324 (85.3%) were late reports for earlier cohorts** = **46.3/day**. The same statistic for the completed w/e 09-20 (booked 475, true ≈417, prior h0 0.884 ⇒ on-time 48) is 427/7 = **61.0/day**. Sequence 61.3 → 63.4 → 57.7 → 63.9 → 61.7 → 61.0 → **46.3**/day, ratio 0.759. Coherent with a declining epidemic: the backfill stream is finally contracting because the upstream queue it feeds on is smaller.

### 3.6 From F to the reported quantities — DRC cases

Scale the blended increments to the adopted residual (**0.044**): Σ late = 0.839 − 0.044 = 0.795; factor 0.795/0.788769 = 1.007900 ⇒ +1 = 0.543414, +2 = 0.188963, +3 = 0.048159, +4 = 0.014463. Then two adjustments, each with its cited evidence:

1. **Shave the +1 arrival** from 0.543 to **0.513** (−0.030; last run the shave was −0.045). *For a shave at all:* curve-based +1 has over-predicted in every prior run; 48 dumpless days of material sits somewhere; the parser is carrying the head alone and produced junk three days running. *For a **smaller** shave than last week:* our reach recovered from 4 days to 3, so +1 has a full extra day to land in; the cadence is unbroken (N°129 → N°135, six numbers over six days); both of last week's missing days (09-19, 09-20) arrived promptly; the mirror advanced five days; and, decisively, the shave last week was justified by a *worsening* reach and a *lengthening* pipeline, and the reach reversed while the residence rise fell from +32.7% to +9.4%.
2. **Load the freed mass onto +2/+3/+4** (+0.018 / +0.009 / +0.003, exactly offsetting), and set the **residual to 0.044** (curve implies 0.0505; prior adopted 0.040). *Above last week:* the row rewrite, the three junk rows, 48 dumpless days, suspect channels 53/77 days dark. *Not up to the curve's 0.0505:* reach improved, cadence unbroken, nine weeks with no republication, 6 of 7 cohort days observed, and a shrinking queue in a declining epidemic.

| quantity | +1 (10-04) | +2 (10-11) | +3 (10-18) | +4 (10-25) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.513** | **0.207** | **0.057** | **0.018** |
| `still_unreported_fraction` (cumulative) | **0.326** | **0.119** | **0.062** | **0.044** |

Coherence: 0.513 + 0.207 + 0.057 + 0.018 = 0.795; + 0.044 = **0.839** ✓. Cumulative: 0.839 − 0.513 = 0.326; − 0.207 = 0.119; − 0.057 = 0.062; − 0.018 = 0.044 ✓ (non-increasing ✓).

### 3.6.1 Intervals — scenario construction and the dependence assumed

**There is no code, so the joint distribution is built from an explicit one-parameter scenario family plus a second, weaker driver.** The dominant latent variable is the **delay scale m** (the median of F), which is common to horizon 0 and every horizon +k — this is the dependence I assume, and it is strong and positive between `unreported_this_week` and `still_unreported_+k`. The second driver is the **asymptote / residual size**, taken as weakly correlated with m and used only to widen the +4 tails. `late_report_+k` is then a *difference* of two perfectly dependent quantities on each path, so its quantiles are read off the scenario values, not added.

Each scenario is the adopted F(d) compressed in time to a new median at fixed asymptote 0.960, re-run through the same Branch A/B arithmetic and blended 0.90/0.10. Worked values:

| m (days) | Branch A weighted/Σw | h0 (A) | Branch B | h0 (B) | **blend** |
|---|---|---|---|---|---|
| 4.2 | 1.681244/6.536106 = 0.257227 | 0.742773 | 2.326664/6.536106 = 0.355972 | 0.644028 | **0.733** |
| 5.0 | 1.394933/6.536106 = 0.213424 | 0.786576 | 1.958835/6.536106 = 0.299694 | 0.700306 | **0.778** |
| 5.7 | 1.204351/6.536106 = 0.184259 | 0.815741 | 1.704091/6.536106 = 0.260722 | 0.739278 | **0.808** |
| **6.63** | 1.007948/6.536106 = 0.154212 | 0.845788 | 1.435816/6.536106 = 0.219665 | 0.780335 | **0.839** |
| 7.8 | 0.839662/6.536106 = 0.128465 | 0.871535 | 1.193996/6.536106 = 0.182675 | 0.817325 | **0.866** |
| 10.0 | 0.635154/6.536106 = 0.097176 | 0.902824 | 0.896708/6.536106 = 0.137192 | 0.862808 | **0.899** |
| 12.5 | 0.503700/6.536106 = 0.077065 | 0.922935 | 0.700642/6.536106 = 0.107193 | 0.892807 | **0.920** |

Percentile assignment for m (the judgement that sets the interval width): **p05 ↔ 4.2 d, p15 ↔ 5.0, p25 ↔ 5.7, p50 ↔ 6.63, p75 ↔ 7.8, p90 ↔ 10.0, p95 ↔ 12.5**. This spread is set by the genuine range of the two estimation routes (6.17 d deficit, 7.13 d residence), by the isolation-variant range (6.39–7.51 d), by the residence proxy's out-of-sample record (−0.8% this week, −6.0% and +0.45% before), and by the unresolved turn/bottleneck split (a pure bottleneck reading puts m near 8–9 d; a pure turn reading near 5 d). Intermediate deciles are linear interpolations in percentile between the tabulated points, which is why e.g. lo80 = 0.756 sits midway between p05 = 0.733 and p15 = 0.778.

The same scenario curves, run at ages 13…7 / 20…14 / 27…21 / 34…28, give the horizon quantities. Worked cumulative values (weighted/Σw ⇒ `still`):

| m | still_+1 | still_+2 | still_+3 | still_+4 | late_+1 (blended) |
|---|---|---|---|---|---|
| 4.2 | 1 − 5.633073/6.536106 = **0.1382** | 1 − 6.156286/6.536106 = **0.0581** | **0.0452** | **0.0415** | 0.5947 |
| 5.7 | 1 − 4.991347/6.536106 = **0.2363** | 1 − 5.965181/6.536106 = **0.0873** | **0.0551** | **0.0461** | 0.5718 |
| **6.63** | **0.3001** | **0.1126** | **0.0648** | **0.0505** | 0.5392 |
| 7.8 | 1 − 4.066006/6.536106 = **0.3780** | 1 − 5.545406/6.536106 = **0.1516** | **0.0817** | **0.0578** | 0.4881 |
| 12.5 | 1 − 2.571280/6.536106 = **0.6066** | 1 − 4.301141/6.536106 = **0.3419** | **0.1887** | **0.1169** | 0.3133 |

Each scenario's raw values are then shifted by the same adjustment applied to the central case (+0.026 on still_+1 from the +1 shave; ×0.957 on still_+3 and ×0.871 on still_+4 from the residual adoption 0.044 vs curve 0.0505), and the +4 tails are widened (lo90 0.014, hi90 0.115) to carry asymptote uncertainty that m alone does not span. `late_+k` is then formed as the difference of the adjacent `still` values **on each scenario path**, which is why `late_+1` is *non-monotone* in m (it peaks near m ≈ 5–6 d: a faster curve raises the +1 arrival but lowers h0, a slower curve pushes mass past +1) and why its interval is left-skewed while `late_+2`'s is right-skewed.

### 3.7 DRC deaths

Same construction with a slower curve F_d.
- *Residence route:* m_d/R_d = 0.3653 (calibrated on the 08-25 run's death median 6.7 d at R_d = 18.34); current R_d = 29.233 ⇒ m_d = 0.3653 × 29.233 = **10.68 d**.
- *Deficit route:* expected death bookings at unchanged delay and r = 0.85 are 222 × 0.85 = **188.7** against ≈ **198** observed — a **surplus of +9**, not a deficit. At I_d ≈ 30/day that is ΔE_d ≈ **−0.30 d**, i.e. the death channel is if anything *catching up*. Scaling last week's 8.93 d by 29.233/29.801 = 0.981 gives **8.76 d**.

I adopt **median 9.44 days** (prior 8.93 d, **+5.7%**) — up modestly, well below the residence route, because three independent readings say the death channel stopped deteriorating: (i) the death residence proxy went **flat (−1.9%)** while the case proxy rose 9.4%; (ii) deaths booked a **surplus** while cases booked a deficit; (iii) the weekday-corrected incremental CFR ratio is **1.078**, i.e. deaths booked faster relative to cases than the cumulative ratio.

⇒ **case–death curve gap 9.44 − 6.63 = 2.81 d**, **narrowed** from last week's 3.1 d — the first narrowing in four runs, and it rests on the three items above. *Limiting the narrowing:* the suspected-deaths channel is **77 days** dark, 2090 confirmed cases carried no recorded outcome at 09-22, and the one row rewrite this week hit the **deaths** column specifically, so retrospective death attribution still has the deeper unobserved queue.

**Asymptote 0.928** (was 0.930), lowered marginally on the 77-day-dark suspected-deaths channel, the deaths-specific 09-16 deletion and 48 dumpless days; held up by a defect-free deaths column on all six cohort days and the booking surplus.

F_d(d) is the prior's F_d compressed in time by 8.93/9.44 = 0.95 and rescaled by 0.928/0.930:
.021 .049 .084 .127 .178 .237 .299 (d = 0…6); .360 .419 .476 .530 .578 .621 .661 (7…13); .696 .727 .754 .778 .797 .813 .826 (14…20); .839 .849 .858 .866 .872 .878 .883 (21…27); .887 .892 .896 .899 .902 .905 .907 (28…34); asymptote **0.928**.
Median = 9 + (0.500 − 0.476)/(0.530 − 0.476) = 9 + 0.024/0.054 = **9.44 d** ✓; E_d[d] ≈ 10.8 × (9.44/8.93) = **11.4 days**.

**Branch D-A (ages 5,4,3,2,1,0 then F = 0):**
.237(1.000000) + .178(0.977050) + .127(0.954627) + .084(0.932725) + .049(0.911319) + .021(0.890409)
= 0.237000 + 0.173915 + 0.121238 + 0.078349 + 0.044655 + 0.018699 = **0.673856**; /6.536106 = 0.103099 ⇒ **0.896901**

**Branch D-B (ages 6,5,4,3,2,1,0):**
.299(1.000000) + .237(0.977050) + .178(0.954627) + .127(0.932725) + .084(0.911319) + .049(0.890409) + .021(0.869976)
= 0.299000 + 0.231561 + 0.169924 + 0.118456 + 0.076551 + 0.043630 + 0.018269 = **0.957391**; /6.536106 = 0.146476 ⇒ **0.853524**

Weights **0.90 D-A / 0.10 D-B** — same as cases, because the missing day is missing from *both* channels.

**`unreported_this_week` (deaths) = 0.90 × 0.896901 + 0.10 × 0.853524 = 0.807211 + 0.085352 = 0.892563 ⇒ 0.893.**

Cumulatives (anchor-independent):
- **+1** (F_d = .661 .621 .578 .530 .476 .419 .360): 0.661000 + 0.606748 + 0.551774 + 0.494344 + 0.433788 + 0.373081 + 0.313191 = **3.433926**; /6.536106 = 0.525372 ⇒ still **0.474628**
- **+2** (.826 .813 .797 .778 .754 .727 .696): 0.826000 + 0.794242 + 0.760838 + 0.725660 + 0.687134 + 0.647327 + 0.605503 = **5.046704**; /6.536106 = 0.772054 ⇒ still **0.227946**
- **+3** (.883 .878 .872 .866 .858 .849 .839): 0.883000 + 0.857850 + 0.832435 + 0.807740 + 0.781912 + 0.755957 + 0.729909 = **5.648803**; /6.536106 = 0.864252 ⇒ still **0.135748**
- **+4** (.907 .905 .902 .899 .896 .892 .887): 0.907000 + 0.884230 + 0.861074 + 0.838520 + 0.816542 + 0.794245 + 0.771668 = **5.873279**; /6.536106 = 0.898590 ⇒ still **0.101410**

Pure-curve increments on the D-A basis (h0 = 0.896901): +1 = 0.422273, +2 = 0.246682, +3 = 0.092198, +4 = 0.034338, residual 0.101410 (Σ = 0.795491 + 0.101410 = 0.896901 ✓). Branch-blended +1 = 0.90 × 0.422273 + 0.10 × (0.853524 − 0.474628) = 0.380046 + 0.037890 = **0.417936**; blended total 0.791154 + 0.101410 = **0.892564** ✓.

**Residual.** The curve implies 0.1014, a ratio of 0.1014/0.0505 = **2.01×** the cases curve residual. I set the deaths residual to **0.079**, a ratio of **1.80×** the adopted cases residual (0.044) — *below* last week's 1.85× because the death channel stopped decoupling from the case channel this week (flat residence, booking surplus, incremental CFR ratio 1.078, pending-outcome share falling for an eighth week), but still far above 1.0 because the suspected-deaths channel is 77 days dark, 2090 cases carry no recorded outcome, and the week's only row rewrite hit deaths.

Rescale the blended increments to Σ late = 0.893 − 0.079 = 0.814 (factor 0.814/0.791154 = 1.028876): +1 = 0.429006, +2 = 0.253804, +3 = 0.094861, +4 = 0.035330. Then shave +1 by **0.024** (5.6% of the +1 mass — the *same relative* shave as cases, since the reach improvement and the cadence evidence apply identically to both columns) and load +2/+3/+4 by 0.014 / 0.007 / 0.003.

| quantity | +1 (10-04) | +2 (10-11) | +3 (10-18) | +4 (10-25) |
|---|---|---|---|---|
| `late_report_fraction` | **0.405** | **0.268** | **0.102** | **0.039** |
| `still_unreported_fraction` | **0.488** | **0.220** | **0.118** | **0.079** |

Coherence: 0.405 + 0.268 + 0.102 + 0.039 = 0.814; + 0.079 = **0.893** ✓; cumulative 0.893 − 0.405 = 0.488 → 0.220 → 0.118 → 0.079 ✓.

**Deaths intervals** come from the same scenario machinery, compressing F_d in time at fixed asymptote 0.928:

| m_d (days) | D-A weighted | h0 (D-A) | D-B weighted | h0 (D-B) | **blend** | still_+1 | still_+2 | still_+3 | still_+4 |
|---|---|---|---|---|---|---|---|---|---|
| 5.8 | 1.183047 ⇒ 0.180999 | 0.819001 | 1.673229 ⇒ 0.255995 | 0.744005 | **0.812** | 0.2550 | 0.1158 | 0.0868 | 0.0791 |
| 7.4 | 0.893990 ⇒ 0.136777 | 0.863223 | 1.272075 ⇒ 0.194623 | 0.805377 | **0.857** | 0.3580 | 0.1578 | 0.1031 | 0.0860 |
| **9.44** | 0.673856 ⇒ 0.103099 | 0.896901 | 0.957391 ⇒ 0.146476 | 0.853524 | **0.893** | 0.4746 | 0.2279 | 0.1357 | 0.1014 |
| 11.6 | 0.541986 ⇒ 0.082923 | 0.917077 | 0.759634 ⇒ 0.116222 | 0.883778 | **0.914** | 0.5721 | 0.3129 | 0.1814 | 0.1271 |
| 15.0 | 0.422757 ⇒ 0.064680 | 0.935320 | 0.579626 ⇒ 0.088680 | 0.911320 | **0.933** | 0.6805 | 0.4375 | 0.2718 | 0.1808 |

Percentile assignment for m_d: **p05 ↔ 5.8 d, p25 ↔ 7.4, p50 ↔ 9.44, p75 ↔ 11.6, p95 ↔ 15.0** — a wider *relative* spread than cases, because the death median is bracketed by routes that disagree by a factor of 1.22 (8.76 d deficit vs 10.68 d residence) and because the suspected-deaths channel has been dark for 77 days. Scenario values are shifted by the same adjustments as the central case (+0.013 on still_+1; ×0.870 on still_+3 and still_+4 from the residual adoption 0.079 vs curve 0.1014), and the +4 tails widened to lo90 0.026 / hi90 0.160 for asymptote uncertainty.

**Deaths sit 0.054 above cases at horizon 0** (0.893 vs 0.839), wider than last week's 0.044 despite a *narrower* curve gap — because with 6 of 7 days observed the oldest cohort day is age 5, where the two curves have separated (F(5) = .365 vs F_d(5) = .237) far more than they had at age 4 last week (.326 vs .190 on last week's curves, but evaluated over fewer days). Coverage is symmetric (6/7 on both metrics), so the whole gap is delay shape.

---

## 4. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 09-21…09-27 ≈ **350** (§3.5: transition-corrected direct 360, propagated 354; ~280–440 across the stated ranges). Applying the adopted profile: ≈ 0.161 × 350 = **56** already captured in the week's own reports; **≈ 180** arriving as late reports in week +1 (by 10-04); ≈ **72** at +2; ≈ **20** at +3; ≈ **6** at +4; **≈ 15 still missing at +4**. (56 + 180 + 72 + 20 + 6 + 15 = 349 ≈ 350 ✓)
Cross-check: 56 on-time out of the ≈ **380** booked in 09-21…09-27 leaves **324** of backfill for earlier cohorts = **46.3/day**, against 61.0/day on the completed prior week ✓ (§3.5).

**DRC deaths.** Booked 09-21…09-26 = 3901 − 3732 = **169** over 6 days; weekday-corrected full week ≈ **198**. With F_d(∞) = 0.928 and E_d ≈ 11.4 d, g^(−11.4) = exp(11.4 × 0.023217) = exp(0.264674) = 1.30302 ⇒ booked = 0.928 × 1.30302 = **1.20920 × I_d(W)** ⇒ naive direct route 198/1.20920 = **164**; surplus-corrected (198 − 9)/1.20920 = **156**. Propagated route: w/e 09-20 booked 222; factor 0.930 × exp(10.8 × 0.023217) = 0.930 × 1.284994 = 1.195044 ⇒ true ≈ **186**; × r = 0.85 ⇒ **158**. The routes agree to 4%; I adopt **≈ 160**. Then ≈ 0.107 × 160 = **17** captured at anchor; **≈ 65** at +1; ≈ **43** at +2; ≈ **16** at +3; ≈ **6** at +4; **≈ 13 still missing at +4**. (17 + 65 + 43 + 16 + 6 + 13 = 160 ✓)

**Internal check on the death:case ratio, and an honest flag.** Implied true ratio 160/350 = **0.457**, against the weekday-corrected incremental 198/380 = 0.521 and the cumulative 0.4836. It sits **below** the cumulative — the reverse of every prior run — and this is a *direct consequence of r < 1*: with incidence falling, the slower death curve draws death bookings from relatively larger older cohorts, so booked deaths overstate the current week's deaths more than booked cases do (factor 1.209 vs 1.162). The run-to-run sequence 0.585 → 0.527 → 0.504 → 0.499 → 0.521 → **0.457** therefore encodes the r reversal, not a change in lethality. If the turn call is wrong, this ratio is the first thing that breaks.

---

## 5. Main uncertainties

1. **The turn call is the dominant uncertainty and it reverses last week's.** I now resolve the booking fall ~70/30 toward a genuine decline in incidence, on the strength of the isolation stock falling 12.5% *while* confirmations fell 20% (a bottleneck drains nothing; a lab catch-up would raise confirmations). If it is still mostly a bottleneck, the delay median is nearer 8–9 d than 6.63, the cases headline nearer **0.88**, and the cohort nearer 420 than 350.
2. **The stock evidence that drives that call is itself contested.** The 09-23/24/25 isolation values (453, 446, 474) sit on rows whose `recovered` field is demonstrably junk (70, 56, 43). I weight them 0.35 and the trusted 09-21/09-22 pair 0.65, giving a current-week mean of 827 against variants of 742 and 872. On the 872 branch the inflow ratio is 0.540 rather than 0.460 and m is 6.39 d rather than 7.51 d. **This single unresolved parsing question moves the headline by roughly ±0.02.**
3. **The delay scale still rests on a stock/throughput proxy, never on an observed onset→report lag.** Its out-of-sample record is now −0.8% (this week, for w/e 09-20, predicted 13.819 vs realised 13.926), after −6.0% and +0.45%. There is no line list, no onset-date curve and no lab-turnaround field anywhere in `data/processed/`.
4. **Testing scale-up is completely unassessable for DRC.** There is no test-count or testing-capacity series in the repo, so I cannot separate "more testing surfacing older backlog" (which would both accelerate catch-up and inflate current bookings) from "fewer specimens presenting". This is a named gap, not an estimate.
5. **Geography and access are invisible.** No health-zone breakdown and no security indicator exist in the repo, so the "3–4-week drag from insecure zones" mechanism cannot be evaluated at all; my +3/+4 mass rests only on the aggregate curve shape and the dumpless-day count.
6. **The anchor geometry did all the headline work again, in the opposite direction.** The −0.045 move decomposes as −0.070 mechanical (6/7 days observed instead of 5/7; reach 4 → 3 days; r < 1 down-weighting the late days) and +0.025 pipeline slowdown. If next week's reach slips back to 4 days, most of this week's fall unwinds mechanically.
7. **A row rewrite occurred, breaking a two-run clean record.** The 09-16 deaths value 3605 was deleted. It cost one matched-window comparison on deaths and is part of why the deaths asymptote and residual moved. If deletions recur, the "INSP never revises down, so all correction is forward addition" assumption underlying the whole late-arrival framing weakens.
8. **Forty-eight dumpless days is forty-eight days of material somewhere.** The dump-regime-ended call is at ~85%, but if a reconciliation batch lands in +2 or +3 the +2 (0.207 cases / 0.268 deaths) and +3 (0.057 / 0.102) medians are too low and +1 too high. This is exactly the right tail of the scenario family.
9. **The investigation queue has been dark for seven runs.** `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` stop at 08-04 (13393 / 270), **53 days** stale; `national_cumulative_suspected_deaths` at 07-11, **77 days** dark. The isolation stock is the only visible queue, and it is the contested one.
10. **Five of the last six rows come from the PDF parser alone**, a channel with a documented failure mode (the 2026-05/06 `github_parser_conflicts` show parser values of 2, 4, 1000001 against mirror values in the hundreds) that fired three times this very week on `recovered`. Cases 7890/7946/7989/8067 and deaths 3799/3833/3852/3901 are monotone and on-trend, so I accept them; the anchor nevertheless rests on that channel.
11. **`used_local_cache` flipped to `true` on all seven mirror files** while the mirror's `latest_date` nevertheless advanced 09-16 → 09-21. As before the flags do not track content freshness; I use only `latest_date`/`latest_value`, which reconcile exactly with the combined CSV (7773 / 3759 / 1935 / 839 at 09-21).
12. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Monday–Sunday epi week labelled by its Sunday is a convention I imposed, verified by the day-of-year arithmetic in §2.1.
13. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — cases **0.044** (90% 0.014–0.115), deaths **0.079** (0.026–0.160) — and even that is an upper-bounded bridge: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment.

---

## 6. What changed from the prior (`reasoning/2026-09-22_future-underreporting.md` / `forecasts/future_underreporting/2026-09-22.csv`)

| quantity | prior (w/e 09-20) | now (w/e 09-27) | driver, with evidence |
|---|---|---|---|
| prior's **weekday-corrected full-week case booking 484** | estimate | **realised 475** | ✓ **+1.9%** — much better than the prior run's −4.7%. The five-week weekday table works. |
| prior's **full-week death booking 234** | estimate | **realised 222** | ✓ **+5.4%** over-estimate; Saturday 09-19 booked only 23 deaths (0.725× the week mean). |
| prior's **booking-date variants** (0.264 cases / 0.291 deaths) | quoted | **realised 0.2505 / 0.2523** | Cases +0.014 (good); deaths +0.039 (over). Deaths' weekday profile is flatter but noisier. |
| prior's **Branch A**, weight 0.90 | assumed | **upheld, fourth run running** | The 09-19 row (mirror, all four indicators) and 09-20 row (parser N°129) both arrived *after* the 09-18 anchor. Weights kept at **0.90/0.10**. |
| prior's **case residence estimate 13.819 d** for w/e 09-20 | 3-day isolation mean | **realised 13.926 d** | ✓ **−0.8%**, the proxy's best out-of-sample result (after −6.0%, +0.45%). |
| prior's **death residence estimate 28.58 d** | same construction | **realised 29.801 d** | ✗ **−4.1%** understated. |
| prior's **`r` = 1.02/week, 90% [0.88, 1.15]** | central judgement | **0.85/week, 90% [0.70, 1.02]** | ✗ **The realised Sunday-grid ratio 475/572 = 0.830 fell below the prior's 90% lower bound of 0.88.** The prior's supporting evidence — a flat isolation inflow proxy of 0.967 — **reversed to 0.46** as the stock fell 12.5% from its series high while confirmations fell another 20%. This is the run's central change. |
| prior's **80/20 "bottleneck not a turn"** | probabilistic | **~70/30 toward a genuine turn** | Stock ↓ 12.5% + confirmations ↓ 20% + matched windows 0.769/0.794 + pending-outcome growth −82% + recoveries throughput +6% (post-peak discharge lag). A bottleneck cannot drain the stock; a catch-up would raise confirmations. |
| prior's **cohort estimate 610 cases / 318 deaths** for w/e 09-20 | estimate | **re-estimated 417 / 186** | ✗ **−32% / −42%**, almost entirely the `r` reversal (at the prior's own factor the booked 475 implies 504, still −17%). The largest prior miss of any run, and it traces directly to the turn call. |
| prior's **dump-regime-ended call (~80%)** | probabilistic | **raised to ~85%** | A third dumpless week; **48 days** since 08-09, 150% of the 32-day maximum precedent; cohort-week peak/mean 1.40 / 1.74 on a Saturday that the weekday table puts *below* average. |
| prior's **"zero row rewrites, second consecutive run"** | asserted | ✗ **broken** | The 09-16 deaths cell (3605) was **deleted**. First rewrite in three runs, and it hit deaths. |
| **case delay median** | 5.82 d | **6.63 d** (+14%) | Residence route 7.13 d, deficit route 6.17 d. E[d] 7.32 → **8.22 d**. A smaller rise than last week's +26% because the residence rise fell from +32.7% to +9.4%. |
| **death delay median** | 8.93 d | **9.44 d** (+5.7%) | Residence route 10.68 d but deficit route **8.76 d** — deaths booked a *surplus*. E_d 10.8 → **11.4 d**. |
| **case–death curve gap** | 3.1 d | **2.81 d** | **First narrowing in four runs.** Death residence flat (−1.9%) vs cases +9.4%; death booking surplus vs case deficit; weekday-corrected incremental CFR ratio **1.078**. |
| **anchor coverage** | 5 of 7 days (head lag 4 d) | **6 of 7 days (head lag 3 d)** | Our parser reach recovered a day (mirror slipped two, parser gained one). Worth **−0.070** of the cases headline on its own. |
| DRC cases `unreported_this_week` | 0.884 | **0.839** | **−0.045**: −0.070 geometry + growth weights, +0.025 curve slowdown. Entirely mechanical; the pipeline itself got slower. |
| DRC cases `late_report_+1` | 0.594 | **0.513** | Curve value fell (0.639 → 0.543) with the slower curve and lower h0, and the **shave halved** (0.045 → 0.030) because reach improved from 4 days to 3 and the residence rise decelerated. |
| DRC cases `still_unreported_+4` | 0.040 | **0.044** | Up on the row rewrite, three junk `recovered` rows, 48 dumpless days and 53/77-day-dark suspect channels; held below the curve's 0.0505 by the improved reach, unbroken cadence, nine weeks without republication, and a shrinking queue in a declining epidemic. |
| DRC deaths `unreported_this_week` | 0.928 | **0.893** | −0.035, same geometry gain, partly offset by the slower death curve. |
| **deaths-minus-cases gap at h0** | 0.044 | **0.054** | Widened *despite* a narrower curve gap: with 6 of 7 days observed the oldest cohort day is age 5, where F = .365 and F_d = .237 have separated, so the same curve gap buys more headline separation than it did at age 4. |
| DRC deaths `still_unreported_+4` | 0.074 (1.85× cases) | **0.079 (1.80× cases)** | Level up with the longer dark period and the deaths-column deletion; **ratio down** because the death channel stopped decoupling (flat residence, booking surplus, CFR ratio 1.078, pending-outcome share falling an eighth week). |
| **interval reporting** | median + 50% + 90% | **full decile ladder lo90…hi90** | Required by this run's header. The underlying scenario family is the same construction, now read at nine symmetric levels (§3.6.1). |
| **scope** | DRC + Uganda (36 rows) | **DRC only (18 rows)** | Per this run's task frame; Uganda enters only through the spillover forecast. |

Newly confirmed rather than changed: INSP's never-revise-down behaviour on *published* confirmed cumulatives; `outdated_INSP_reports.csv` unchanged for a **ninth** week; the unbroken daily SitRep cadence (N°129 → N°135, six numbers over six days); Branch A as the correct reading of our pipeline's reach, now upheld four runs running; and the withdrawal of "deaths load late in the week" (deaths' five-week weekday spread 0.94–1.09 vs cases' 0.85–1.09).

---

## 7. Self-check

- All 18 × 19 = 342 fractions ∈ [0, 1]; none is 0.000 or 1.000 ✓ (min 0.005, max 0.933)
- Coherence per metric on the medians: cases 0.513 + 0.207 + 0.057 + 0.018 = 0.795, + 0.044 = **0.839** = `unreported_this_week` ✓; deaths 0.405 + 0.268 + 0.102 + 0.039 = 0.814, + 0.079 = **0.893** ✓
- `still_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, both metrics ✓ (term by term in §3.6 and §3.7). The identities hold **exactly on every scenario path** by construction (§3.6.1 forms `late` as a difference of adjacent `still` values on each path) and approximately at the reported quantiles, as required.
- `still_unreported` non-increasing in k **at every quantile level**: e.g. cases lo90 0.150 ≥ 0.062 ≥ 0.043 ≥ 0.014; cases hi90 0.630 ≥ 0.355 ≥ 0.181 ≥ 0.115; deaths lo90 0.268 ≥ 0.109 ≥ 0.076 ≥ 0.026; deaths hi90 0.692 ≥ 0.430 ≥ 0.237 ≥ 0.160 ✓
- `still_unreported_+k` ≤ `unreported_this_week` at every quantile level: cases hi90 0.630 ≤ 0.920; deaths hi90 0.692 ≤ 0.933 ✓
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all 18 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 data rows** + header ✓; `country` = `DRC` on every row ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending` = `horizon_date` at the same +k: 0 → 2026-09-27; +1…+4 → 2026-10-04 / 2026-10-11 / 2026-10-18 / **2026-10-25**, successive Sundays, each verified by day-of-year arithmetic (§2.1) ✓
- Calendar: forecast_date 2026-09-29 is a **Tuesday** (day 272), anchor 2026-09-26 a **Saturday** (day 269), `current_week_ending` 2026-09-27 a **Sunday** (day 270) ✓
- Anchor definition satisfied: 2026-09-26 is the latest date on or before the cutoff carrying cumulative confirmed cases (**8067**) or deaths (**3901**) ✓
- Metrics never merged; the deaths profile is derived from its own curve F_d, its own residence proxy and its own residual ✓
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `forecasts/future_underreporting/2026-09-22.csv` or `reasoning/2026-09-22_future-underreporting.md`. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence, weekday and clearance-rate arithmetic and validated against the in-repo decomposition of the week's ≈380 bookings ✓
- Source reconciliation declared: **2026-08-25** deaths **2744** (INSP N°103) preferred over the mirror's 2755; **2026-08-08** parser 4294 / 1960 preferred over the mirror's 4209 / 1916. For 09-22 … 09-26 the parser is the only channel and its cases/deaths are accepted as authoritative INSP SitRep values ✓
- Data-quality exclusions declared: the **2026-08-05** row excluded; the 2026-08-06 `suspected_cases` = 22 disregarded; the **09-23 / 09-24 / 09-25** `recovered` values ("70", "56", "43") are junk and disregarded, as the pipeline itself did; the **09-16 deaths deletion** is recorded and costs one matched-window comparison; the isolation values on 09-23/24/25 are treated as **contested** and weighted 0.35 (§3.3). No cohort-week cases or deaths value required correction ✓
- Scope: this is a **reporting-delay / backfill nowcast among the eventually-reported cases and deaths of week 09-21…09-27**, not a four-week count forecast, and it **excludes never-reported cases and deaths** (those belong to the separate underreporting task) ✓
