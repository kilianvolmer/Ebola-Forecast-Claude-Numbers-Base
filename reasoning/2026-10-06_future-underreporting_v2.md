# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC)

**forecast_date:** 2026-10-06 (pipeline runtime contract; no clock, no web, no code execution — all arithmetic by hand)
**Information cutoff:** 2026-10-06T00:00:00Z
**Output CSV:** `forecasts/future_underreporting/2026-10-06.csv` (18 data rows + header, DRC only). No pre-existing file for this date ⇒ **no `_v` suffix**.
**Prior round (in-repo; no `prior_forecasts/` mount):** `forecasts/future_underreporting/2026-09-29.csv` + `reasoning/2026-09-29_future-underreporting.md`. §6 scores it line by line.

Two headline developments. (1) A **data-integrity correction event**: four cells that last run flagged as defective or contested have been repaired in place, and the repair **refutes** the contested reading on which part of last run's central judgement rested. (2) The booked case and death rates have **turned back up** after two weeks of double-digit falls; the evidence says most, but not all, of that rebound is the reporting pipeline catching up rather than new incidence.

**What this file is / is not.** A **reporting-delay (backfill) nowcast** for one cohort: cases with symptom onset (deaths with date of death) in **2026-09-28 → 2026-10-04** that will *eventually* be reported as confirmed. It answers "how much of that week is missing from the report we now hold, and how fast does it fill in?" It is **not** a four-week count forecast and **not** the permanent undercount (`forecasts/underreporting/…`). The only bridge to permanent underreporting is `still_unreported_fraction` at **+4**, and even that is an upper-bounded bridge, not a never-reported estimate.

---

## 1. Sources actually read (in-repo only)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily through **2026-10-02** (**6 new dated rows**: 09-27 … 10-02). Also `national_cumulative_recovered_cases` (now to 10-02, 2213) and `national_suspected_cases_in_isolation` (now to 10-02, 846). **Four previously defective cells corrected in place** — §1.1. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror plus an INSP-PDF parser fallback. **All seven mirror files `downloaded_this_run: true`, `used_local_cache: false`** (last run: all seven cached). Mirror `latest_date` now **2026-10-02** for cases (**8442**), deaths (**4080**), recovered (**2213**), isolation (**846**) — the mirror advanced **eleven days** (09-21 → 10-02) and has **caught up to the anchor**. Three suspect channels frozen for an **eighth** run: `national_cumulative_suspected_cases` **2026-08-04 / 270**, `national_suspected_cases_under_investigation` **2026-08-04 / 13393**, `national_cumulative_suspected_deaths` **2026-07-11 / 91**. `insp_fallback`: date **2026-10-01**, SitRep **N°141**, `values: {}` (invoked only for the three missing suspect columns), `post_url` `insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`, `pdf_url` filename `SitRep_MVEBDB_141_02_10_2026.pdf`. **Zero new `insp_gap_fallbacks`** — last run's six parser-sourced rows (09-20 … 09-26) dropped out because the mirror now supplies those dates natively. `parser_preferred_dates` unchanged `[2026-08-08, 2026-08-25]`; no new `github_parser_conflicts`. |
| `data/processed/outdated_INSP_reports.csv` | **No longer unchanged.** Two new supersession rows: `moved_at 2026-09-26` (SitRep **N°131**, report_date 2026-09-22) and `moved_at 2026-10-05` (report_date **2026-10-01**, **N°140 superseded by N°141**). Nine quiet weeks ended; two events in ten days. |
| `reasoning/2026-09-29_future-underreporting.md` | The prior. Its weekday table, branch construction, calibration constants (m/R = 0.4677 cases, m_d/R_d = 0.3653 deaths), adopted curves, isolation-variant call and cohort estimates are scored in §6. |
| `forecasts/future_underreporting/2026-09-29.csv` | The prior's published numbers, scored in §6. |

`data/processed/` holds only these three data artefacts plus `README_bdbv2026_mobility_data.md` (mobility documentation, not a case/death series); directory listing confirmed. No new series appeared.

**Scope.** DRC only (`country` = `DRC`); Uganda enters only through the separate spillover forecast.

### 1.1 The correction event — four defective cells repaired, one contested call refuted

| cell | value at the 2026-09-29 run | value now | reading |
|---|---|---|---|
| `deaths` 2026-09-16 | **blank** (published 3605 deleted) | **3605**, restored | transient pipeline/extraction loss, not a revision. The matched-window comparison it destroyed is restored (§3.1). |
| `recovered` 09-23 / 09-24 / 09-25 | junk `"70"` / `"56"` / `"43"` | **1966 / 2001 / 2033**, monotone against 1951 (09-22) | parser mis-extraction, corrected by the mirror. |
| `isolation` 09-23 / 09-24 / 09-25 | **453 / 446 / 474** — contested, weighted 0.35 | **893 / 848 / 828** | **the low values were parsing artefacts.** Last run's "Variant B" was right; "Variant A" is refuted. |

**Why this matters beyond housekeeping.** Last run adopted an isolation weekly mean of **827** for w/e 09-27 from a 0.65 B / 0.35 A blend over a 742–872 range, and used the resulting "stock ↓ 12.5% while confirmations ↓ 20%" reading to reverse its trend call. The realised w/e 09-27 mean is **840.4** (§3.3) — within 1.6% of 827, so the *level* survives; but the *mechanism* evidence was weaker than stated, because the comparator was also overstated (adopted 945 for w/e 09-20, realised **902.7**). On clean data the stock fell **6.9%**, not 12.5%. The trend conclusion held anyway (§6), but the margin was thinner than claimed, and I widen the trend interval accordingly.

**Cases and deaths were never affected.** Every cases/deaths value for 09-22 … 09-26 that last run took from the PDF parser (7820/3779, 7890/3799, 7946/3833, 7989/3852, 8067/3901) is **reproduced exactly** by the mirror now that it has caught up. That is a clean out-of-sample validation of the parser channel on precisely the two columns this forecast uses, and strong evidence that **INSP does not revise published confirmed cumulatives downward** — the assumption the whole late-arrival framing rests on.

**Defect rate on cases and deaths in the current cohort week (09-28 … 10-02): 0/5 = 0%** — a fifth consecutive clean cohort week. Cases and deaths are monotone non-decreasing over every used row (08-05 excluded).

**Earlier exclusions retained:** the 2026-08-05 row (cases "1", deaths "850") excluded; the 2026-08-06 `suspected_cases` = 22 disregarded. **Basis: confirmed cases and confirmed deaths only.** Suspected counts are used *as pipeline evidence about delay*, never added to any count. Metrics are never merged.

### 1.2 Publication channel: cadence unbroken, mirror restored, two supersessions

SitRep numbering **N°135 = 09-26** (last run's anchor) → **N°141 = 10-01**: 6 numbers over 5 calendar days, i.e. at least one report per day with one number to spare — and `outdated_INSP_reports.csv` explains the spare: the 10-01 report was issued as **N°140** then **superseded by N°141** (moved_at 2026-10-05). Cadence is daily and unbroken; numbering is not strictly one-per-day.

**Head lag of the data available to this run = 4 days** (anchor 10-02 vs forecast_date 10-06), against **2, 3, 3, 4, 3** on the five previous runs — reach **slipped a day**. But the channels converged: the mirror went from forecast_date − 8 to **forecast_date − 4**, freshly downloaded. The series is no longer parser-only; both channels stop at 10-02. URL slug dates are *report* dates, so the repo still contains **no direct** measurement of INSP's posting lag — but the `pdf_url` filename for the 10-01 report, `SitRep_MVEBDB_141_02_10_2026.pdf`, carries a date **one day after** its report date: the first in-repo indication that INSP posts a day in arrears. §2.4 uses that only to set a branch weight.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a **Thursday**, so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Days-before-month: Jan 0, … Aug 212, Sep 243, Oct 273.

- **2026-10-06** = 273 + 6 = day **279**; 278 = 7×39 + 5 ⇒ Thursday + 5 = **Tuesday** ✓ (all eleven runs Tuesdays).
- **2026-10-04** = day **277**; 276 = 7×39 + 3 ⇒ **Sunday** ✓ → `current_week_ending`.
- **2026-09-28** = 243 + 28 = day **271**; 270 = 7×38 + 4 ⇒ **Monday** ✓ → week start.
- **2026-10-02** = day **275**; 274 = 7×39 + 1 ⇒ **Friday** ✓ → the anchor is a **Friday**, two days short of the week end (last run a Saturday, one day short). **This geometry degradation is the largest single driver of this week's headline rise.**
- Horizons: **2026-10-11** = day 284 ⇒ Sunday ✓; **2026-10-18** = 291 ⇒ Sunday ✓; **2026-10-25** = 298 ⇒ Sunday ✓; **2026-11-01** = 273 + 31 + 1 = day **305**, 304 = 7×43 + 3 ⇒ **Sunday** ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (as in all ten priors).

### 2.2 Current week, anchor, horizons

- **`current_week_ending` = 2026-10-04** (epi week Mon 09-28 → Sun 10-04) — latest Sunday on or before forecast_date 10-06.
- **`anchor_date` = 2026-10-02** — latest date on or before cutoff reporting cumulative confirmed cases or deaths. **`anchor` = 8442 confirmed cases, 4080 confirmed deaths**, matching the runtime contract and the mirror's `latest_value` on both indicators.
- **Anchor position.** Cohort-day ages at the anchor: 09-28 → 4, 09-29 → 3, 09-30 → 2, 10-01 → 1, 10-02 → 0, **10-03 → unobserved**, **10-04 → unobserved** ⇒ **5 of 7** days for cases **and** 5 of 7 for deaths (last run 6 of 7). Coverage is symmetric, so the whole cases-vs-deaths difference below is **delay shape**, not coverage.
- **Horizons.** +1 = **2026-10-11**, +2 = **2026-10-18**, +3 = **2026-10-25**, +4 = **2026-11-01**. Horizon 0 = as reported by `current_week_ending`.

### 2.3 Cohort definition, and the booking-date variant

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — onsets in 09-28 → 10-04, deaths occurring in that window — not of cases whose lab confirmation happened to be *booked* that week. That is what makes it a reporting-delay statement, and why the onset→report lag enters directly.

**Weekday factors, refreshed to six complete weeks.** The w/e 09-27 daily increments, now complete, are cases Mon 40, Tue 47, Wed 70, Thu 56, Fri 43, Sat 78, Sun 49 (Σ = **383**, mean 54.714) and deaths 27, 20, 20, 34, 19, 49, 23 (Σ = **192**, mean 27.4286), giving ratios cases 0.7311 / 0.8590 / 1.2794 / 1.0235 / 0.7859 / 1.4256 / 0.8956 (Σ = 7.000 ✓) and deaths 0.9844 / 0.7292 / 0.7292 / 1.2396 / 0.6927 / 1.7865 / 0.8385 (Σ = 7.000 ✓). Averaging in (new = (5 × old + this week)/6):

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

(Worked example, cases Monday: (1.0396 × 5 + 0.7311)/6 = 5.9291/6 = 0.9882.) Sunday remains the low-booking day for cases (0.859). w/e 09-27 was unusually Saturday-heavy on both metrics (1.43 / 1.79), pulling Saturday above 1.0 for the first time; I treat that as noise absorption, not a new regime.

**Current week observes Mon–Fri; Saturday 10-03 and Sunday 10-04 are missing.**
Mon–Fri weight: cases 0.9882 + 0.9335 + 1.1256 + 1.0154 + 1.0243 = **5.0870** of 7 (72.67%, vs the naive 71.43%); deaths 1.0711 + 0.9434 + 0.9044 + 1.0063 + 0.9885 = **4.9137** of 7 (70.20%).
Printed 5-day increments: cases 8442 − 8116 = **326**; deaths 4080 − 3924 = **156**.
Weekday-corrected full-week booking estimates: cases 326 × 7/5.0870 = 326 × 1.376057 = **448.6 ⇒ 449**; deaths 156 × 7/4.9137 = 156 × 1.424532 = **222.2 ⇒ 222**.
⇒ **booking-date** truncation 1 − 326/449 = **0.274** (cases) and 1 − 156/222 = **0.297** (deaths). Anyone consuming this CSV as "revision of the printed increment" must use **≈0.27 / ≈0.30**, *not* the 0.879 / 0.922 headlines.

### 2.4 The two branches, and why Branch B gets more weight this run

Two cohort days (10-03 Sat, 10-04 Sun) are absent from our snapshot. Horizon 0 is "reported by `current_week_ending`", i.e. what the authoritative source had published by end of 2026-10-04 — not identical to what our pipeline holds at a 10-06 cutoff.

- **Branch A** — nothing for 10-03 or 10-04 existed in the authoritative channel by week end (ages 4, 3, 2, 1, 0, —, —).
- **Branch B** — a **10-03** figure existed by week end and our snapshot missed it (ages 5, 4, 3, 2, 1, 0, —). I do **not** carry a branch in which 10-04 is published within 10-04; a same-day cumulative has never appeared in this repo.

Last run used **0.90 A / 0.10 B**, justified purely by pipeline reach history (−2, −3, −3, −4, −3). I move to **0.85 A / 0.15 B**, for two in-repo reasons: (i) the `pdf_url` filename for the 10-01 report is `SitRep_MVEBDB_141_02_10_2026.pdf` — report date 10-01, file date 10-02 — the first direct sign INSP posts one day in arrears, making a 10-03-dated report posted on **10-04** (inside the week) plausible; (ii) the mirror went from eight days behind to four and is freshly downloaded, so the gap between "published" and "in our snapshot" is shrinking. Against going higher: our reach has never beaten −2, **both** channels stop at 10-02, and Branch A has been upheld five runs running. The move is worth only **−0.003** on the cases headline; it is documented because it is a judgement call.

---

## 3. Truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the Sunday grid — the fall halts and reverses

Cumulative confirmed read directly off the CSV; **no interpolation needed on any Sunday**.

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 08-30 | 6100 | 516 | 2950 | 270 |
| 09-06 | 6686 | 586 | 3226 | 276 |
| 09-13 | 7258 | 572 | 3510 | 284 |
| 09-20 | 7733 | 475 | 3732 | 222 |
| **09-27** | **8116** | **383** | **3924** | **192** |
| **10-04 (current)** | **8442 @ 10-02** | **326 over 5 d** | **4080 @ 10-02** | **156 over 5 d** |

**Booked rates per day:** cases 83.71 → 81.71 → 67.86 → **54.71** → **64.14** (449/7); deaths 39.43 → 40.57 → 31.71 → **27.43** → **31.74** (222/7).
Week-over-week: cases −17.0%, −19.4%, **+17.2%**; deaths −21.8%, −13.5%, **+15.7%**.

**Daily increments across the cohort window:** cases 09-28 **+55**, 09-29 **+53**, 09-30 **+76**, 10-01 **+76**, 10-02 **+66** (Σ = 326 ✓); deaths **+30, +28, +36, +24, +38** (Σ = 156 ✓). Peak/mean = 76/65.2 = **1.17** (cases), 38/31.2 = **1.22** (deaths), both *below* last week's 1.40 / 1.74. **The rise is distributed across all five days, not concentrated in one step — it is not a reconciliation dump.**

**Matched trailing-7-day windows, cases** (C(D) − C(D−7) against the same statistic 7 days earlier):

| window end | cases | 7 d earlier | cases | ratio |
|---|---|---|---|---|
| 09-28 | 8171 − 7733 = 438 | 09-21 | 7773 − 7345 = 428 | 1.0234 |
| 09-29 | 8224 − 7773 = 451 | 09-22 | 7820 − 7404 = 416 | 1.0841 |
| 09-30 | 8300 − 7820 = 480 | 09-23 | 7890 − 7475 = 415 | 1.1566 |
| 10-01 | 8376 − 7890 = 486 | 09-24 | 7946 − 7541 = 405 | 1.2000 |
| 10-02 | 8442 − 7946 = 496 | 09-25 | 7989 − 7614 = 375 | 1.3227 |

Σ = 5.7868; mean = **1.1574** (last run 0.7690). The trailing-7-day case total runs **428 → 438 → 451 → 480 → 486 → 496**, rising monotonically.

**Matched trailing-7-day windows, deaths** — **all five usable**, because the 09-16 deaths cell was restored (§1.1):

| window end | deaths | 7 d earlier | deaths | ratio |
|---|---|---|---|---|
| 09-28 | 3954 − 3732 = 222 | 09-21 | 3759 − 3545 = 214 | 1.0374 |
| 09-29 | 3982 − 3759 = 223 | 09-22 | 3779 − 3577 = 202 | 1.1040 |
| 09-30 | 4018 − 3779 = 239 | 09-23 | 3799 − **3605** = 194 | 1.2320 |
| 10-01 | 4042 − 3799 = 243 | 09-24 | 3833 − 3639 = 194 | 1.2526 |
| 10-02 | 4080 − 3833 = 247 | 09-25 | 3852 − 3676 = 176 | 1.4034 |

Σ = 6.0294; mean = **1.2059** (last run 0.7939).

**A 12-day smoother, to damp weekday noise.** Days 09-21 … 10-02: 8442 − 7733 = **709** (59.08/day). The preceding 12 days 09-09 … 09-20: 7733 − 6843 = **890** (74.17/day). Ratio **0.797** over 12 days ⇒ per week 0.797^(7/12) = exp(0.5833 × −0.22692) = exp(−0.13237) = **0.876/week**. On a two-week view the booked series is still **falling**; the rise is confined to the last five days. This tension is the run's central question.

### 3.2 The dump regime: 54 dumpless days

Dump inventory unchanged: elevated joint case+death steps on 05-28/29, 06-29/30, 07-06, 07-22, 08-09 ⇒ inter-dump gaps **32, 7, 16, 18** days (mean 18.25, max **32**). At the anchor 10-02, **54 days** since 08-09 — **169% of the maximum precedent**. The "dump regime has ended, replaced by a distributed trickle" call stays at **~85%** rather than rising: the cohort week's distributed rise (peak/mean 1.17 / 1.22) is itself evidence against a dump this week, but 54 days of ageing material plus the return of SitRep supersessions (§1.2) keep a late reconciliation batch in the right tail. This shapes the +2/+3 loading in §3.6.

### 3.3 Right-truncation / backlog depth at the anchor — on clean data

All isolation values 09-23 … 09-25 are corrected (§1.1), so for the first time in three runs the weekly means need **no variant blending**. Direct 7-day means off the CSV:

- **w/e 09-06** (08-31 … 09-06): (830 + 869 + 770 + 738 + 817 + 851 + 819) = 5694/7 = **813.43**
- **w/e 09-13**: (813 + 833 + 823 + 837 + 855 + 923 + 905) = 5989/7 = **855.57**
- **w/e 09-20**: (938 + 930 + 905 + 930 + 909 + 886 + 821) = 6319/7 = **902.71**
- **w/e 09-27**: (839 + 885 + 893 + 848 + 828 + 773 + 817) = 5883/7 = **840.43**
- **current week (w/e 10-04)**, 5 days: (759 + 851 + 842 + 869 + 846) = 4167/5 = **833.40**. Weekday-matched scaling against the same Mon–Fri in w/e 09-27, (839 + 885 + 893 + 848 + 828)/5 = 858.60: ratio 833.40/858.60 = **0.97064** ⇒ 840.43 × 0.97064 = **815.76 ⇒ 816**.

Sequence: 813.43 → 855.57 → 902.71 → **840.43** → **816**. The stock peaked in w/e 09-20 (938 on 09-14 is the series maximum) and has fallen **6.9%** then **2.9%** — gentler than last run asserted on contested data, and **decelerating**.

**Clearance rate (confirmations/day ÷ stock):** 81.71/855.57 = 0.09551 → 67.86/902.71 = 0.07517 → 54.71/840.43 = 0.06510 → 64.14/816 = **0.07860** (**+20.7%**).
**Implied case residence time (stock ÷ confirmation throughput):** 10.471 → 13.302 → 15.361 → 816/64.14 = **12.722 d** (**−17.2%**). *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy (stock ÷ deaths/day):** 21.09 → 28.47 → 30.64 → 816/31.74 = **25.71** (**−16.1%**).

⇒ **Both pipelines sped up by almost exactly the same proportion, after four weeks of steady deterioration.** This is the clearest delay-shortening signal the series has produced, and because the two channels moved in near-lockstep it is why the case–death curve gap is held roughly constant in §3.7 rather than widened.

**Is the inflow rising too?** inflow ≈ Δstock/day + outflow (confirmations + discards).
- w/e 09-20: (902.71 − 855.57)/7 = +6.73/day, + confirmations 67.86 ⇒ ≈ **74.6/day + discards**
- w/e 09-27: (840.43 − 902.71)/7 = −8.90/day, + 54.71 ⇒ ≈ **45.8/day + discards**
- current: (816 − 840.43)/7 = −3.49/day, + 64.14 ⇒ ≈ **60.6/day + discards**

Ratio current/previous = 60.6/45.8 = **1.32**; current/two-weeks-ago = 60.6/74.6 = **0.81** (⇒ 0.90/week). Presentations rose week-on-week but remain **19% below** the w/e 09-20 level. A pure lab catch-up would drain the stock fast with inflow flat; a pure resurgence would push the stock up. We see a small stock decline (−2.9%) with confirmations up 17% and inflow up 32% from a depressed base — a **mixture**.

**Corroboration from the outcome side.** Recovered: 1902 (09-20) → 2088 (09-27) → 2213 (10-02). Throughput 23.29/day (w/e 09-13) → 25.14 (w/e 09-20) → **26.57** (w/e 09-27) → **25.0**/day (current, 125/5). Essentially **flat**. In a genuine resurgence discharges would keep rising (they lag admissions 2–3 weeks); in a catch-up they are unaffected. Flat recoveries mildly favour catch-up.

**Pending-outcome reservoir** (cases − deaths − recovered): 7733 − 3732 − 1902 = **2099** (09-20, 27.14%) → 8116 − 3924 − 2088 = **2104** (09-27, 25.92%) → 8442 − 4080 − 2213 = **2149** (10-02, **25.46%**). Absolute growth +0.7/day (w/e 09-27) then **+9.0/day**. The reservoir is refilling — exactly what a confirmation catch-up does (cases move from "in isolation" to "confirmed, outcome pending") while the stock drains. The **share** falls for a ninth consecutive week.

**Crude CFR is flat.** 3924/8116 = 0.483489 (09-27) vs 3732/7733 = 0.482606 (09-20) ⇒ ln-ratio/7 = **+0.0261%/day**; 4080/8442 = 0.483298 (10-02) ⇒ ln(0.483298/0.483489)/5 = **−0.0079%/day**. Oscillating around zero, as for eight weeks — no lethality signal and no sign the rebound is a different case mix.
**Incremental (booked, weekday-corrected) CFR:** w/e 09-27 = 192/383 = 0.5013 vs cumulative 0.48349 ⇒ ratio **1.0368**; current = 222/449 = 0.4944 vs 0.48330 ⇒ ratio **1.0230**. Sequence 0.968 → 1.0368 → **1.0230**: deaths still book marginally faster than cases, but the gap is **narrowing toward 1**.

**What the permitted evidence does not let me assess.** Still **no line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-count series, no health-zone breakdown, no access/security indicator** anywhere in `data/processed/`. Consequently: (i) the onset-vs-report gap is inferred **only** through the stock/throughput residence proxy, never observed; (ii) **testing scale-up cannot be assessed at all** — there is no test-count or capacity denominator, so I cannot separate "more testing surfacing older backlog" from "more specimens presenting", and that is precisely the confounder that would settle §3.4; (iii) **insecure-zone drag cannot be assessed** — no geography, so my +3/+4 mass rests only on aggregate curve shape and the dumpless-day count; (iv) the investigation queue is invisible — `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` frozen at 08-04 for **63 days**, `national_cumulative_suspected_deaths` at 07-11 for **87 days**. These gaps are why the 90% intervals are wide and why §3.4 is not resolved more sharply than ~55/45.

### 3.4 Resolving the rebound — `r` moves from 0.85 to 0.95

| Reading | Supporting evidence | Against |
|---|---|---|
| **Pipeline catch-up; incidence roughly flat or still easing** (r ≈ 0.88–0.96) | case residence **−17.2%**, death residence **−16.1%**, reversing four weeks of deterioration; stock **fell** 2.9% while confirmations rose 17%; pending-outcome reservoir refilled from +0.7 to **+9.0/day**; recoveries **flat** (25.0/day); 12-day smoother **0.876/week**; rise distributed over 5 days (peak/mean 1.17) | a catch-up draining the queue should drain the stock faster than 2.9% |
| **Genuine re-acceleration** (r ≈ 1.10–1.20) | matched 7-day ratios **1.157** (cases) / **1.206** (deaths), rising monotonically within the window; inflow proxy up **32%** week-on-week; Sunday-grid raw **449/383 = 1.172** | inflow still **19% below** the w/e 09-20 level; stock not rising; recoveries flat; 12-day smoother below 1 |

**Quantifying the catch-up component.** Residence fell ΔR = 12.722 − 15.361 = **−2.639 d**. Using last run's conversion E[d]/R ≈ 0.5256, ΔE ≈ 0.5256 × (−2.639) = **−1.387 d**. A one-off shortening of the mean lag by ΔE *adds* ≈ I·ΔE bookings to the transition week; at I ≈ 60/day that is ≈ **83 cases**. Removing them: (449 − 83)/383 = **0.956**. Via the curve instead (Δm = 0.4677 × −2.639 = −1.234 d; ΔE = 1.240 × Δm = −1.530 d ⇒ 92 cases): (449 − 92)/383 = **0.932**.

Four channels for `r`: Sunday grid raw **1.172**; matched windows **1.157**; transition-corrected **0.932–0.956**; 12-day smoother **0.876**. I adopt **`r` = 0.95/week**, 90% range **0.80–1.15**, resolving **~55/45 toward catch-up over re-acceleration** — deliberately close to even, because the one thing that would settle it (a testing-volume denominator) does not exist in this repo. Note last run's `r` = 0.85 was **well calibrated** for w/e 09-27 (realised 383/475 = **0.806** cases, 192/222 = **0.865** deaths), so this is a response to new ambiguous data, not a correction of a miss.

Daily factor **g = 0.95^(1/7) = exp(−0.0512933/7) = exp(−0.00732762) = 0.992699** (check: 0.992699⁷ = exp(−0.0512933) = 0.95000 ✓).

**Growth weights.** Cohort days 09-28 (i = 0) … 10-04 (i = 6), w_i = g^i:
w = 1.000000, 0.992699, 0.985452, 0.978256, 0.971113, 0.964023, 0.956984; **Σw = 6.848527**.
(With r only slightly below 1 the weights are nearly flat, so unlike last run they do essentially no work — under 0.002 on the headline.)

### 3.5 Daily reporting curve F(d) for DRC cases

Let F(d) = P(an occurrence is booked in a SitRep within d days).
- *Residence route:* calibrated m/R = 0.4677 (from the 08-25 run: median 4.6 d at R = 9.836). R = 12.722 ⇒ m = 0.4677 × 12.722 = **5.950 d**.
- *Deficit route:* expected bookings at unchanged delay and r = 0.95 are 383 × 0.95 = **363.9** against **449** observed ⇒ a **surplus of +85** at I ≈ 60/day ⇒ ΔE ≈ −1.42 d on E[d] = 8.22 ⇒ E[d] ≈ 6.80; with E[d]/m = 8.22/6.63 = 1.2398 ⇒ m ≈ 6.80/1.2398 = **5.485 d**.

I adopt **median 5.90 days** (prior 6.63 d, **−11%**), a 60/40 lean toward the residence route (0.6 × 5.950 + 0.4 × 5.485 = 5.764, rounded up to 5.90). *Why lean to residence and round up:* the deficit route's surplus is only a *pure* delay-shortening if r is exactly 0.95 — on the re-acceleration branch (r ≈ 1.17) there is no surplus and no curve change at all, so the deficit route over-states the speed-up by construction; and the weekday-corrected 449 is an extrapolation from 5 observed days. *Why shorten at all, by this much:* two independent proxies (case residence −17.2%, death residence −16.1%) agree closely, the mirror reconnected, and four defective cells were repaired within the week.

**Asymptote 0.960** (residual 0.040), unchanged in level from last run. *For a lower residual:* the pipeline demonstrably self-corrected on four cells, and did so on exactly the columns this forecast uses; the mirror independently reproduced every parser cases/deaths value for 09-22 … 09-26, confirming no downward revision. *For a higher one:* two SitRep supersessions in ten days after nine quiet weeks; suspect channels dark 63/87 days; 54 dumpless days. I keep the curve asymptote at 0.960 and set the **adopted** cases residual slightly below the curve's implied value in §3.6.

F(d) is the prior's adopted curve compressed in time by 5.90/6.63 = 0.88989 (i.e. F_new(d) = F_old(1.123729 d)) at unchanged asymptote. Worked example, d = 3: 3 × 1.123729 = 3.37119, and F_old interpolates .193 + 0.37119 × (.278 − .193) = .193 + .03155 = **.225**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .069 | .137 | .225 | .321 | .418 | .509 |

continuing .590 .658 .717 .765 .802 .832 .856 (d = 7…13); .874 .889 .901 .911 .918 .925 .930 (14…20); .934 .938 .942 .944 .946 .948 .948 (21…27); .949 .951 .953 .954 .955 .956 .956 (28…34); asymptote **0.960**.

Median check: F(5) = .418, F(6) = .509 ⇒ 5 + (0.500 − 0.418)/(0.509 − 0.418) = 5 + 0.082/0.091 = **5.90 days** ✓
Mean lag conditional on ever being reported, E[d] = Σ_{d≥0}(1 − F(d)/0.960) ≈ **7.31 days** (prior 8.22 d, **−11%**).

**Branch A — ages 5 days observed (4,3,2,1,0), 10-03/10-04 unobserved (F = 0):**
.321(1.000000) + .225(0.992699) + .137(0.985452) + .069(0.978256) + .022(0.971113)
= 0.321000 + 0.223357 + 0.135007 + 0.067500 + 0.021365 = **0.768229**; /6.848527 = **0.112175**
⇒ `unreported` = 1 − 0.112175 = **0.887825**

**Branch B — a 10-03 figure exists (ages 5,4,3,2,1,0):**
.418(1.000000) + .321(0.992699) + .225(0.985452) + .137(0.978256) + .069(0.971113) + .022(0.964023)
= 0.418000 + 0.318656 + 0.221727 + 0.134021 + 0.067007 + 0.021209 = **1.180620**; /6.848527 = **0.172389** ⇒ **0.827611**

**`unreported_this_week` (cases) = 0.85 × 0.887825 + 0.15 × 0.827611 = 0.754651 + 0.124142 = 0.878793 ⇒ 0.879.**

*Decomposition of the change from last week's 0.839 (+0.040):*
- **anchor geometry + weights + branch** (6/7 → 5/7 observed days; head lag 3 → 4; r 0.85 → 0.95; B 0.10 → 0.15): re-running **last week's** curve (m = 6.63, asymptote .962-rescaled .960) on this week's ages and weights gives A = 0.668876/6.848527 = 0.097666 ⇒ 0.902334, B = 1.028991/6.848527 = 0.150250 ⇒ 0.849750, blend **0.894** ⇒ **+0.055**. Mechanical.
- **curve speed-up** (median 6.63 → 5.90 d): 0.894 → **0.879** ⇒ **−0.015**
Net **+0.040**. **The rise is entirely mechanical — the pipeline itself got faster, pushing the other way.** This is the exact mirror image of last week, where the fall was entirely mechanical and the pipeline was slowing.

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4 — these do **not** depend on the anchor branch):
- **+1** (F = .856 .832 .802 .765 .717 .658 .590): 0.856000 + 0.825926 + 0.790333 + 0.748366 + 0.696288 + 0.634327 + 0.564621 = **5.115861**; /6.848527 = 0.746932 ⇒ still **0.253068**
- **+2** (.930 .925 .918 .911 .901 .889 .874): 0.930000 + 0.918247 + 0.904645 + 0.891191 + 0.874973 + 0.857016 + 0.836404 = **6.212476**; /6.848527 = 0.907125 ⇒ still **0.092875**
- **+3** (.948 .948 .946 .944 .942 .938 .934): 0.948000 + 0.941079 + 0.932238 + 0.923474 + 0.914788 + 0.904254 + 0.893823 = **6.457656**; /6.848527 = 0.942924 ⇒ still **0.057076**
- **+4** (.956 .956 .955 .954 .953 .951 .949): 0.956000 + 0.948820 + 0.941107 + 0.933256 + 0.925471 + 0.916786 + 0.908178 = **6.529618**; /6.848527 = 0.953430 ⇒ still **0.046570**

Pure-curve increments on the Branch-A basis (h0 = 0.887825): +1 = 0.634757, +2 = 0.160193, +3 = 0.035799, +4 = 0.010506, residual 0.046570 (Σ = 0.841255 + 0.046570 = 0.887825 ✓). Branch-blending (the +k cumulatives are anchor-independent, so only +1 changes): +1 = 0.85 × 0.634757 + 0.15 × (0.827611 − 0.253068) = 0.539543 + 0.086181 = **0.625724**; blended total 0.832222 + 0.046570 = **0.878792** ✓.

**Validation — decompose the observed 326 / 449.** With a mildly declining epidemic and a stable curve, booked(W) ≈ F(∞) · I(W) · g^(−E[d]); g^(−7.31) = exp(7.31 × 0.00732762) = exp(0.053565) = **1.05503**, so booked = 0.960 × 1.05503 = **1.01283 × I(W)**.
- *Naive direct route:* 449/1.01283 = **443** true cases.
- *Transition-corrected direct route:* the week booked ≈ 85 extra from the catch-up, so (449 − 85)/1.01283 = **359**.
- *Propagated route:* w/e 09-27 booked 383; at last week's curve (asymptote .960, E[d] = 8.22) and last week's g = 0.977050 the factor is 0.960 × exp(8.22 × 0.023217) = 0.960 × 1.21029 = 1.16188 ⇒ true w/e 09-27 ≈ 383/1.16188 = **330**; × r = 0.95 ⇒ **313** for w/e 10-04.
The two unbiased routes bracket widely (359 vs 313) — a direct consequence of the unresolved §3.4 split. I adopt **≈ 340 true cases** in 09-28…10-04 (roughly **290–450** across r ∈ [0.80, 1.15] and the curve range).
*Trickle check:* on-time-in-report from the current cohort = (1 − 0.879) × 340 = 0.121 × 340 = **41** cases, so of the ≈ **449** booked in 09-28…10-04, ≈ **408 (90.9%) were late reports for earlier cohorts** = **58.3/day**. The same statistic for the completed w/e 09-27 (booked 383, true ≈ 330, prior h0 0.839 ⇒ on-time 53) is 330/7 = **47.1/day**. Sequence 61.7 → 61.0 → 47.1 → **58.3**/day. Coherent with a catch-up: the backfill stream widened again after one contracted week.

### 3.6 From F to the reported quantities — DRC cases

Scale the blended increments to the adopted residual (**0.042**): Σ late = 0.879 − 0.042 = **0.837**; factor 0.837/0.832222 = 1.005741 ⇒ +1 = 0.629316, +2 = 0.161113, +3 = 0.036004, +4 = 0.010566 (Σ = 0.836999 ✓). Then two adjustments, each with its cited evidence:

1. **Residual 0.042** (curve implies 0.0466; prior adopted 0.044). *Below the curve and below last week:* the pipeline repaired four defective cells **within one week**, including the deaths cell it had deleted, and the mirror reproduced every parser cases/deaths value for 09-22 … 09-26 — direct, metric-relevant evidence that material left out of a report does come back. *Not lower still:* two supersessions in ten days, 54 dumpless days, suspect channels dark 63/87 days.
2. **Shave the +1 arrival** from 0.629 to **0.604** (−0.025, i.e. **4.0%** of the +1 mass; last run −0.030 = 5.5%). *For a shave at all:* curve-based +1 has over-predicted in every prior run; 54 dumpless days of material sits somewhere; our own head lag slipped from 3 days to 4. *For a **smaller** shave:* the mirror reconnected and now reaches the anchor date (−4 vs −8 last run), the cadence is unbroken (N°135 → N°141), the four-cell repair landed inside a single week, and the residence proxy shortened 17% on both metrics. **Load the freed mass onto +2/+3/+4** (+0.015 / +0.007 / +0.003, exactly offsetting).

| quantity | +1 (10-11) | +2 (10-18) | +3 (10-25) | +4 (11-01) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.604** | **0.176** | **0.043** | **0.014** |
| `still_unreported_fraction` (cumulative) | **0.275** | **0.099** | **0.056** | **0.042** |

Coherence: 0.604 + 0.176 + 0.043 + 0.014 = 0.837; + 0.042 = **0.879** ✓. Cumulative: 0.879 − 0.604 = 0.275; − 0.176 = 0.099; − 0.043 = 0.056; − 0.014 = 0.042 ✓ (non-increasing ✓).

### 3.6.1 Intervals — scenario construction and the dependence assumed

**There is no code, so the joint distribution is an explicit one-parameter scenario family plus a second, weaker driver.** The dominant latent variable is the **delay scale m** (the median of F), common to horizon 0 and every horizon +k — this is the dependence I assume, and it is strong and positive between `unreported_this_week` and `still_unreported_+k`. The second driver is the **asymptote / residual size**, taken as weakly correlated with m and used only to widen the +4 tails. `late_report_+k` is formed as the **difference of adjacent `still` values on each scenario path**, so the identities hold exactly path-by-path and its quantiles are read off the ordered scenario values, never added.

Each scenario is the adopted F(d) compressed in time to a new median at fixed asymptote 0.960 — i.e. F_m(d) = F_5.90(d × 5.90/m) — then re-run through the same Branch A/B arithmetic and blended 0.85/0.15. Worked h0 values:

| m (days) | Branch A weighted/Σw | h0 (A) | Branch B weighted/Σw | h0 (B) | **blend** |
|---|---|---|---|---|---|
| 3.9 | 1.230870/6.848527 = 0.179727 | 0.820273 | 1.850284/6.848527 = 0.270171 | 0.729829 | **0.807** |
| 4.6 | 1.026693/6.848527 = 0.149915 | 0.850085 | 1.560703/6.848527 = 0.227887 | 0.772113 | **0.838** |
| 5.1 | 0.911663/6.848527 = 0.133119 | 0.866881 | 1.394406/6.848527 = 0.203607 | 0.796393 | **0.856** |
| **5.90** | 0.768229/6.848527 = 0.112175 | 0.887825 | 1.180620/6.848527 = 0.172389 | 0.827611 | **0.879** |
| 6.9 | 0.648443/6.848527 = 0.094684 | 0.905316 | 0.991447/6.848527 = 0.144768 | 0.855232 | **0.898** |
| 8.7 | 0.504614/6.848527 = 0.073682 | 0.926318 | 0.763429/6.848527 = 0.111473 | 0.888527 | **0.921** |
| 10.8 | 0.407111/6.848527 = 0.059445 | 0.940555 | 0.605539/6.848527 = 0.088418 | 0.911582 | **0.936** |

(Worked example, m = 6.9: factor 5.90/6.9 = 0.855072, so F(4) = F_5.90(3.42029) = .225 + 0.42029 × (.321 − .225) = **.2653**, and so on for ages 3, 2, 1, 0.)

**Percentile assignment for m** (the judgement that sets the interval width): **p05 ↔ 3.9 d, p15 ↔ 4.6, p25 ↔ 5.1, p50 ↔ 5.90, p75 ↔ 6.9, p90 ↔ 8.7, p95 ↔ 10.8**. The relative spread is close to last run's (0.66×–1.83× the median vs 0.63×–1.89×), marginally tighter on the low side because the two estimation routes now disagree by only 8.5% (5.485 vs 5.950) against 15.6% last run, and because the residence proxy's inputs are for the first time uncontested. It is **not** tightened further, because §3.4 is unresolved at ~55/45 and a pure re-acceleration reading implies essentially no curve change (m ≈ 6.6), while a pure catch-up reading implies m ≈ 5.3. Intermediate deciles are linear interpolations **in percentile** between the tabulated points, which is the rule by which every unshown value in the CSV follows (e.g. cases h0 p30 = 0.856 + (30−25)/25 × (0.879 − 0.856) = 0.856 + 0.0046 = **0.861** = `lo40`).

The same scenario curves, run at ages 13…7 / 20…14 / 27…21 / 34…28, give the horizon quantities. Worked cumulative values (weighted/Σw ⇒ `still`, before the §3.6 adjustments):

| m | still_+1 | still_+2 | still_+3 | still_+4 |
|---|---|---|---|---|
| 3.9 | 1 − 6.005406/6.848527 = **0.1233** | **0.0543** | **0.0433** | **0.0410** |
| 4.6 | 1 − 5.717466/6.848527 = **0.1652** | **0.0645** | **0.0470** | **0.0420** |
| 5.1 | 1 − 5.489137/6.848527 = **0.1985** | **0.0741** | **0.0505** | **0.0430** |
| **5.90** | **0.2531** | **0.0929** | **0.0571** | **0.0466** |
| 6.9 | 1 − 4.636781/6.848527 = **0.3230** | **0.1223** | **0.0687** | **0.0524** |
| 8.7 | 1 − 3.858650/6.848527 = **0.4366** | **0.1877** | **0.0982** | **0.0664** |
| 10.8 | 1 − 3.132333/6.848527 = **0.5426** | **0.2748** | **0.1450** | **0.0911** |

Each scenario is then shifted by the same adjustment applied to the central case — **+0.022** on still_+1 (the +1 shave plus residual rescale: 0.275 − 0.2531), **+0.006** on still_+2, **×0.981** on still_+3 and **×0.9018** on still_+4 — and the **+4 tails are widened** beyond what m alone spans (`lo90` 0.016, `hi90` 0.108) to carry asymptote uncertainty: if the true asymptote is 0.985 the residual is ≈0.017, if 0.930 it is ≈0.075, and m does not move it.

`late_+k` is then the difference of adjacent `still` values **on each scenario path**. Note the resulting sign structure, which is why the CSV's `late_+1` row is left-skewed while every other `late` row is right-skewed: with 5 of 7 days observed, **late_+1 is monotonically *decreasing* in m** over the whole scenario range (0.662 at m = 3.9 down to 0.371 at m = 10.8), because a slower curve lowers the week-+1 arrival faster than it raises h0. Its percentile index is therefore **100 − (percentile of m)**: `lo90` of late_+1 comes from the m = 10.8 scenario and `hi90` from m = 3.9. `late_+2`, `late_+3` and `late_+4` are all monotonically *increasing* in m, so they index directly. The `late_+2` upper tail is widened by hand from 0.284 to **0.295** at `hi90` (and 0.268 at `hi80`) to carry the ~15% residual probability of a reconciliation batch landing in week +2 after 54 dumpless days (§3.2) — a possibility the m family cannot express.

### 3.7 DRC deaths

Same construction with a slower curve F_d.
- *Residence route:* m_d/R_d = 0.3653 (calibrated on the 08-25 run's death median 6.7 d at R_d = 18.34); current R_d = 25.71 ⇒ m_d = 0.3653 × 25.71 = **9.392 d**.
- *Deficit route:* expected death bookings at unchanged delay and r = 0.95 are 192 × 0.95 = **182.4** against **222** observed ⇒ **surplus +39.6** at I_d ≈ 31.7/day ⇒ ΔE_d ≈ −1.25 d on E_d = 11.4 ⇒ E_d ≈ 10.15; with E_d/m_d = 11.4/9.44 = 1.2076 ⇒ m_d ≈ **8.405 d**.

I adopt **median 8.80 days** (prior 9.44 d, **−6.8%**), essentially the midpoint of the two routes (8.90) nudged down slightly.

⇒ **case–death curve gap 8.80 − 5.90 = 2.90 d**, against last week's 2.81 d — **held near-constant deliberately**, and this is the run's main cross-metric judgement call. *Why not widen it* (a mechanical 60/40 blend on each metric would have given ≈3.2 d): the two residence proxies improved by almost the same proportion (**−17.2%** cases vs **−16.1%** deaths), the two booking surpluses are the same share of bookings (85/449 = 18.9% vs 39.6/222 = 17.8%), the weekday-corrected incremental CFR ratio **narrowed toward 1** (1.0368 → 1.0230), and the one repaired cumulative cell was a **deaths** cell (09-16). *Why not narrow it:* the suspected-deaths channel is **87 days** dark, 2149 confirmed cases carried no recorded outcome at 10-02, and retrospective death attribution structurally has the deeper unobserved queue.

**Asymptote 0.930** (was 0.928), nudged up on the restored 09-16 deaths cell and the mirror's exact reproduction of every parser deaths value; held down by the 87-day-dark suspected-deaths channel and the two supersessions.

F_d(d) is the prior's F_d compressed in time by 8.80/9.44 = 0.93220 and rescaled by 0.930/0.928:
.021 .052 .090 .138 .196 .260 .326 (d = 0…6); .391 .453 .512 .566 .614 .657 .696 (7…13); .729 .758 .783 .803 .819 .833 .845 (14…20); .856 .865 .872 .878 .884 .888 .894 (21…27); .898 .901 .904 .907 .909 .911 .913 (28…34); asymptote **0.930**.
Median check: 8 + (0.500 − 0.453)/(0.512 − 0.453) = 8 + 0.047/0.059 = **8.80 d** ✓; E_d[d] ≈ 11.4 × (8.80/9.44) = **10.6 days**.

**Branch D-A (ages 4,3,2,1,0 then F = 0):**
.196(1.000000) + .138(0.992699) + .090(0.985452) + .052(0.978256) + .021(0.971113)
= 0.196000 + 0.136993 + 0.088691 + 0.050869 + 0.020393 = **0.492946**; /6.848527 = 0.071978 ⇒ **0.928022**

**Branch D-B (ages 5,4,3,2,1,0):**
.260(1.000000) + .196(0.992699) + .138(0.985452) + .090(0.978256) + .052(0.971113) + .021(0.964023)
= 0.260000 + 0.194569 + 0.135992 + 0.088043 + 0.050498 + 0.020244 = **0.749346**; /6.848527 = 0.109417 ⇒ **0.890583**

Weights **0.85 D-A / 0.15 D-B** — same as cases, because the missing days are missing from *both* channels and from both columns.

**`unreported_this_week` (deaths) = 0.85 × 0.928022 + 0.15 × 0.890583 = 0.788819 + 0.133587 = 0.922406 ⇒ 0.922.**

Cumulatives (anchor-independent):
- **+1** (F_d = .696 .657 .614 .566 .512 .453 .391): 0.696000 + 0.652203 + 0.605067 + 0.553693 + 0.497210 + 0.436702 + 0.374181 = **3.815056**; /6.848527 = 0.557065 ⇒ still **0.442935**
- **+2** (.845 .833 .819 .803 .783 .758 .729): 0.845000 + 0.826918 + 0.807085 + 0.785540 + 0.760381 + 0.730730 + 0.697641 = **5.453295**; /6.848527 = 0.796273 ⇒ still **0.203727**
- **+3** (.894 .888 .884 .878 .872 .865 .856): 0.894000 + 0.881517 + 0.871140 + 0.858909 + 0.846810 + 0.833880 + 0.819178 = **6.005434**; /6.848527 = 0.876750 ⇒ still **0.123250**
- **+4** (.913 .911 .909 .907 .904 .901 .898): 0.913000 + 0.904349 + 0.895776 + 0.887278 + 0.877886 + 0.868585 + 0.859372 = **6.206246**; /6.848527 = 0.906217 ⇒ still **0.093783**

Pure-curve increments on the D-A basis (h0 = 0.928022): +1 = 0.485087, +2 = 0.239208, +3 = 0.080477, +4 = 0.029467, residual 0.093783 (Σ = 0.834239 + 0.093783 = 0.928022 ✓). Branch-blended +1 = 0.85 × 0.485087 + 0.15 × (0.890583 − 0.442935) = 0.412324 + 0.067147 = **0.479471**; blended total 0.828623 + 0.093783 = **0.922406** ✓.

**Residual.** The curve implies 0.0938, a ratio of 0.0938/0.0466 = **2.01×** the cases curve residual. I set the deaths residual to **0.075**, a ratio of **1.79×** the adopted cases residual (0.042) — essentially unchanged from last week's 1.80×, because the death channel improved in parallel with cases (restored 09-16 cell, residence −16.1%, CFR ratio narrowing), but still far above 1.0 because the suspected-deaths channel is 87 days dark and 2149 cases carried no recorded outcome at 10-02.

Rescale the blended increments to Σ late = 0.922 − 0.075 = **0.847** (factor 0.847/0.828623 = 1.022178): +1 = 0.490106, +2 = 0.244514, +3 = 0.082262, +4 = 0.030121. Then shave +1 by **0.020** (**4.0%** of the +1 mass — the *same relative* shave as cases, since the mirror reconnection, the four-cell repair and the cadence evidence apply identically to both columns) and load +2/+3/+4 by 0.011 / 0.006 / 0.003.

| quantity | +1 (10-11) | +2 (10-18) | +3 (10-25) | +4 (11-01) |
|---|---|---|---|---|
| `late_report_fraction` | **0.470** | **0.256** | **0.088** | **0.033** |
| `still_unreported_fraction` | **0.452** | **0.196** | **0.108** | **0.075** |

Coherence: 0.470 + 0.256 + 0.088 + 0.033 = 0.847; + 0.075 = **0.922** ✓; cumulative 0.922 − 0.470 = 0.452 → 0.196 → 0.108 → 0.075 ✓.

**Deaths intervals** come from the same scenario machinery, compressing F_d in time at fixed asymptote 0.930, with **percentile assignment p05 ↔ 5.5 d, p15 ↔ 6.5, p25 ↔ 7.3, p50 ↔ 8.80, p75 ↔ 10.5, p90 ↔ 13.4, p95 ↔ 16.7** — a wider *relative* spread than cases (0.63×–1.90× the median), because the death median is bracketed by routes disagreeing by a factor of 1.12 *and* because the suspected-deaths channel has been dark for 87 days, so the death-side queue is the one I can see least of.

| m_d | h0 (blend) | still_+1 | still_+2 | still_+3 | still_+4 |
|---|---|---|---|---|---|
| 5.5 | **0.868** | 0.2366 | 0.1082 | 0.0820 | ≈0.074 |
| 6.5 | **0.891** | 0.3019 | 0.1317 | 0.0906 | ≈0.078 |
| 7.3 | **0.904** | 0.3538 | 0.1539 | 0.1004 | ≈0.082 |
| **8.80** | **0.922** | 0.4429 | 0.2037 | 0.1233 | 0.0938 |
| 10.5 | **0.935** | 0.5285 | 0.2693 | 0.1557 | 0.1119 |
| 13.4 | **0.948** | 0.6375 | 0.3824 | 0.2264 | 0.1522 |
| 16.7 | **0.957** | 0.7204 | 0.4926 | 0.3199 | 0.2124 |

(Worked example, m_d = 10.5: factor 8.80/10.5 = 0.838095; D-A = .1584(1) + .1147(0.992699) + .0777(0.985452) + .0470(0.978256) + .021(0.971113) = 0.415204, /6.848527 = 0.060627 ⇒ 0.939373; D-B = 0.620370/6.848527 = 0.090584 ⇒ 0.909416; blend = 0.85 × 0.939373 + 0.15 × 0.909416 = **0.935**.)

Scenario values are shifted by the same adjustments as the central case (**+0.009** on still_+1, **×0.9621** on still_+2, **×0.8763** on still_+3, **×0.7997** on still_+4), and the +4 tails widened to `lo90` **0.030** / `hi90` **0.195** for asymptote uncertainty. As with cases, deaths' **late_+1 is monotonically decreasing in m_d** (0.622 at 5.5 d down to 0.228 at 16.7 d) so its percentile index is inverted, while late_+2/+3/+4 index directly; deaths' `late_+2` is mildly **non-monotone** in m_d (it peaks near m_d ≈ 10.5–13.4 at 0.278 and falls back to 0.255 at 16.7), so its ladder is built by sorting the scenario values and accumulating their probability masses, then widening the top to `hi90` = 0.322 for the dump tail.

**Deaths sit 0.043 above cases at horizon 0** (0.922 vs 0.879), *narrower* than last week's 0.054 — because with only 5 of 7 days observed the oldest cohort day is age 4, where the two curves have separated less (F(4) = .321 vs F_d(4) = .196) than they had at age 5 last week. Coverage is symmetric (5/7 on both metrics), so the whole gap is delay shape.

---

## 4. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 09-28…10-04 ≈ **340** (§3.5: transition-corrected direct 359, propagated 313; ~290–450 across the stated ranges). Applying the adopted profile: ≈ 0.121 × 340 = **41** already captured in the week's own reports; ≈ **205** arriving as late reports in week +1 (by 10-11); ≈ **60** at +2; ≈ **15** at +3; ≈ **5** at +4; **≈ 14 still missing at +4**. (41 + 205 + 60 + 15 + 5 + 14 = 340 ✓)
Cross-check: 41 on-time out of the ≈ **449** booked in 09-28…10-04 leaves **408** of backfill for earlier cohorts = **58.3/day**, against 47.1/day on the completed prior week ✓ (§3.5).

**DRC deaths.** Booked 09-28…10-02 = 4080 − 3924 = **156** over 5 days; weekday-corrected full week ≈ **222**. With F_d(∞) = 0.930 and E_d ≈ 10.6 d, g^(−10.6) = exp(10.6 × 0.00732762) = exp(0.077673) = 1.08077 ⇒ booked = 0.930 × 1.08077 = **1.00512 × I_d(W)** ⇒ naive direct route 222/1.00512 = **221**; surplus-corrected (222 − 39.6)/1.00512 = **181**. Propagated route: w/e 09-27 booked 192; factor 0.928 × exp(11.4 × 0.023217) = 0.928 × 1.30302 = 1.209203 ⇒ true ≈ **159**; × r = 0.95 ⇒ **151**. The routes bracket widely (181 vs 151), again from the §3.4 split; I adopt **≈ 165**. Then ≈ 0.078 × 165 = **13** captured at anchor; ≈ **78** at +1; ≈ **42** at +2; ≈ **15** at +3; ≈ **5** at +4; **≈ 12 still missing at +4**. (13 + 78 + 42 + 15 + 5 + 12 = 165 ✓)

**Internal check on the death:case ratio.** Implied true ratio 165/340 = **0.485**, against the weekday-corrected incremental 222/449 = 0.494 and the cumulative 4080/8442 = 0.4833. It now sits essentially **on** the cumulative, recovering from last run's anomalous 0.457 — which is exactly what the `r` move predicts: last run's 0.457 was driven by r = 0.85 making the slower death curve draw from relatively larger older cohorts, and with r near 1 that distortion collapses (the two booking factors are now 1.013 and 1.005, against 1.162 and 1.209 last run). The run-to-run sequence 0.527 → 0.504 → 0.499 → 0.521 → 0.457 → **0.485** therefore tracks the `r` assumption, not lethality.

---

## 5. Main uncertainties

1. **The catch-up-vs-re-acceleration split is the dominant uncertainty and I resolve it only ~55/45.** If the rebound is mostly real incidence (r ≈ 1.17), there is no curve shortening, the delay median stays near 6.6 d, the cases headline is nearer **0.894**, and the cohort is nearer 440 than 340. If it is mostly catch-up (r ≈ 0.88), m is nearer 5.3 d and the headline nearer **0.865**. The adopted 0.879 sits between. **The single datum that would settle it — a testing-volume or lab-capacity denominator — does not exist anywhere in `data/processed/`.**
2. **Last run's contested isolation values were artefacts, and that is a warning about the proxy, not just about one week.** The 453/446/474 trio is now 893/848/828 (§1.1). The forecast-relevant conclusion survived, but only because the *level* happened to be right for the wrong reason. The residence proxy is built on a field that has now been demonstrably mis-parsed on at least six days (09-12, 09-17, 09-23, 09-24, 09-25, plus the 08-05 row), and I have no way to audit the current week's five values.
3. **The delay scale still rests on a stock/throughput proxy, never on an observed onset→report lag.** Its out-of-sample record for case residence is now −0.8%, −6.0%, +0.45% and, this run, **+15.5% against the clean recomputation** (last run predicted 13.819 d for w/e 09-20 and asserted 15.361 d realised for w/e 09-27 using contested stock; on clean data w/e 09-20 realised **13.302 d**, so the proxy over-predicted by 3.9%). There is no line list, no onset-date curve and no lab-turnaround field anywhere in the repo.
4. **Testing scale-up is completely unassessable for DRC.** Named gap, not an estimate — and this run it matters more than ever, because "more testing surfacing older backlog" and "more specimens presenting" produce *identical* signatures in every series I can see.
5. **Geography and access are invisible.** No health-zone breakdown, no security indicator, so the "3–4-week drag from insecure zones" mechanism cannot be evaluated at all; the +3/+4 mass rests only on aggregate curve shape and the dumpless-day count.
6. **The anchor geometry did all the headline work again, this time upward.** The +0.040 move decomposes as **+0.055** mechanical (5/7 days observed instead of 6/7; head lag 3 → 4; r 0.85 → 0.95; branch weight 0.10 → 0.15) and **−0.015** pipeline speed-up. If next week's reach returns to 3 days, most of this week's rise unwinds mechanically. **This is the third consecutive run in which the headline change is dominated by anchor geometry rather than by epidemiology**, and readers comparing week to week should subtract that term before drawing any conclusion.
7. **Two SitRep supersessions in ten days end a nine-week quiet period.** N°131 (09-22) on 09-26, and N°140 → N°141 (10-01) on 10-05. Neither changed any confirmed cases or deaths value, so I treat them as republication rather than revision — but if they recur and *do* move a cumulative, the "INSP never revises down, so all correction is forward addition" assumption underlying the whole late-arrival framing weakens.
8. **Fifty-four dumpless days is fifty-four days of material somewhere.** The dump-regime-ended call stays at ~85%; if a reconciliation batch lands in +2 or +3 the +2 (0.176 cases / 0.256 deaths) and +3 (0.043 / 0.088) medians are too low and +1 too high. That is the right tail of the scenario family, explicitly widened at `hi90` on both `late_+2` rows.
9. **The investigation queue has been dark for eight runs.** `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` stop at 08-04 (13393 / 270), **63 days** stale; `national_cumulative_suspected_deaths` at 07-11, **87 days** dark. The isolation stock is the only visible queue, and §5.2 is about its reliability.
10. **Both channels now stop at the same date (10-02).** Last run the parser ran five days ahead of the mirror, which provided a crude cross-check on the head. That cross-check is gone: there is no independent confirmation of the 09-27 … 10-02 values. They are monotone and on-trend, so I accept them, but the anchor rests on a single convergent source.
11. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Monday–Sunday epi week labelled by its Sunday is a convention I imposed, verified by the day-of-year arithmetic in §2.1.
12. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — cases **0.042** (90% 0.016–0.108), deaths **0.075** (0.030–0.195) — and even that is an upper-bounded bridge: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment.

---

## 6. What changed from the prior (`reasoning/2026-09-29_future-underreporting.md` / `forecasts/future_underreporting/2026-09-29.csv`)

| quantity | prior (w/e 09-27) | now (w/e 10-04) | driver, with evidence |
|---|---|---|---|
| prior's **weekday-corrected full-week case booking 380** | estimate | **realised 383** | ✓ **−0.8%**, the best weekday-correction result of any run. |
| prior's **full-week death booking 198** | estimate | **realised 192** | ✓ **+3.1%** over-estimate. |
| prior's **booking-date variants** (0.121 cases / 0.146 deaths) | quoted | **realised 0.128 / 0.188** | Cases −0.007 (very good); deaths −0.042 (under), because Saturday 09-26 booked 49 deaths (1.79× the week mean) and the deaths weekday profile is noisier. |
| prior's **Branch A**, weight 0.90 | assumed | **upheld, fifth run running** | The 09-27 row arrived only after the 09-26 anchor. Weight nevertheless moved to **0.85/0.15** on new posting-lag evidence (§2.4), not on a Branch-A failure. |
| prior's **`r` = 0.85/week, 90% [0.70, 1.02]** | central judgement | **realised Sunday-grid 383/475 = 0.806 (cases), 192/222 = 0.865 (deaths)** | ✓ **Well calibrated** — both realisations inside the 90% interval and close to the point estimate. The prior's trend reversal was correct. |
| prior's **~70/30 "genuine turn"** | probabilistic | **vindicated for w/e 09-27; now superseded** | The turn was real but short-lived: the booked rate rebounded +17.2% / +15.7% in the current week. New call: **~55/45 catch-up over re-acceleration**, `r` = **0.95**. |
| prior's **isolation Variant A (453/446/474) weighted 0.35** | contested, 742–872 range | ✗ **refuted — the values were 893/848/828** | The pipeline corrected them (§1.1). Variant B was right. Realised w/e 09-27 mean **840.4** vs adopted 827 (−1.6%, good); but the w/e 09-20 comparator was adopted at 945 vs realised **902.7** (+4.7%), so the prior's "stock ↓ 12.5%" was really **↓ 6.9%** and the inflow proxy 0.46 was really **0.61**. The conclusion survived; the stated margin did not. |
| prior's **case residence estimate 15.361 d** for w/e 09-27 | 5-day contested stock | **realised 12.722 d for the current week; w/e 09-27 recomputes to 15.361 d on clean data** | The w/e 09-20 figure recomputes from 13.926 to **13.302 d** on clean data, so the proxy's standing calibration shifts slightly; the four-week deterioration is confirmed but was overstated in level. |
| prior's **"zero rewrites broken; 09-16 deaths deleted"** | recorded as a defect | ✓ **reversed — 3605 restored** | Transient loss. Plus three junk `recovered` cells repaired. **Four cells fixed in one week** — the strongest direct evidence yet that omitted material comes back, and the basis for lowering the cases residual to 0.042. |
| prior's **`outdated_INSP_reports.csv` unchanged for a ninth week** | asserted | ✗ **broken twice** | N°131 superseded 09-26; N°140 → N°141 on 10-05. Neither moved a confirmed cumulative. |
| prior's **mirror 8 days behind, parser carrying 5 of 6 head rows** | recorded | **mirror caught up to 10-02; zero new gap fallbacks** | And the mirror **reproduced every parser cases/deaths value** for 09-22 … 09-26 exactly — a clean validation of the parser channel, and of no-downward-revision. |
| **case delay median** | 6.63 d | **5.90 d** (−11%) | Residence route 5.950 d, deficit route 5.485 d. E[d] 8.22 → **7.31 d**. First shortening in four runs. |
| **death delay median** | 9.44 d | **8.80 d** (−6.8%) | Residence route 9.392 d, deficit route 8.405 d. E_d 11.4 → **10.6 d**. |
| **case–death curve gap** | 2.81 d | **2.90 d** | Held near-constant by judgement (§3.7): a mechanical blend would have given ≈3.2 d, but the two residence proxies moved in near-lockstep (−17.2% vs −16.1%), the surplus shares match (18.9% vs 17.8%) and the incremental CFR ratio narrowed (1.0368 → 1.0230). |
| **anchor coverage** | 6 of 7 days (head lag 3 d) | **5 of 7 days (head lag 4 d)** | Our reach slipped a day even though the mirror gained four. Worth **+0.055** of the cases headline on its own. |
| DRC cases `unreported_this_week` | 0.839 | **0.879** | **+0.040**: +0.055 geometry/weights/branch, −0.015 curve speed-up. Entirely mechanical; the pipeline itself got faster. |
| DRC cases `late_report_+1` | 0.513 | **0.604** | Curve value rose (0.543 → 0.629) with the faster curve and higher h0, and the **shave fell** from 0.030 (5.5%) to 0.025 (4.0%) on the mirror reconnection and the four-cell repair. |
| DRC cases `still_unreported_+4` | 0.044 | **0.042** | Down on the demonstrated same-week self-correction of four cells and the mirror's exact reproduction of the parser series; held above a bigger fall by two supersessions, 54 dumpless days and 63/87-day-dark suspect channels. |
| DRC deaths `unreported_this_week` | 0.893 | **0.922** | +0.029, same geometry loss, partly offset by the faster death curve. |
| **deaths-minus-cases gap at h0** | 0.054 | **0.043** | **Narrowed** despite a marginally wider curve gap: with 5 of 7 days observed the oldest cohort day is age 4, where F = .321 and F_d = .196 have separated less than at age 5. |
| DRC deaths `still_unreported_+4` | 0.079 (1.80× cases) | **0.075 (1.79× cases)** | Level down with the restored deaths cell and the parallel improvement; **ratio essentially unchanged** because the 87-day-dark suspected-deaths channel and the retrospective-attribution queue are unchanged. |
| **implied true death:case ratio** | 0.457 (flagged as anomalous) | **0.485** | ✓ The flag resolved exactly as predicted: the anomaly was an artefact of r = 0.85, and it collapses with r near 1. |

Newly confirmed rather than changed: INSP's never-revise-down behaviour on *published* confirmed cumulatives (now independently verified across two channels on five consecutive dates); the unbroken daily SitRep cadence (N°135 → N°141); Branch A as the correct reading of our pipeline's reach, upheld five runs running; and the six-week weekday table, whose case-side correction erred by only 0.8%.

---

## 7. Self-check

- All 18 × 19 = 342 fractions ∈ [0, 1]; none is 0.000 or 1.000 ✓ (min 0.005, max 0.957)
- Coherence per metric on the medians: cases 0.604 + 0.176 + 0.043 + 0.014 = 0.837, + 0.042 = **0.879** = `unreported_this_week` ✓; deaths 0.470 + 0.256 + 0.088 + 0.033 = 0.847, + 0.075 = **0.922** ✓
- `still_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, both metrics ✓ (term by term in §3.6 and §3.7). The identities hold **exactly on every scenario path** by construction (§3.6.1 forms `late` as a difference of adjacent `still` values on each path) and approximately at the reported quantiles, as required.
- `still_unreported` non-increasing in k **at every quantile level**: cases lo90 0.145 ≥ 0.060 ≥ 0.042 ≥ 0.016; cases hi90 0.565 ≥ 0.281 ≥ 0.142 ≥ 0.108; deaths lo90 0.246 ≥ 0.104 ≥ 0.072 ≥ 0.030; deaths hi90 0.729 ≥ 0.474 ≥ 0.280 ≥ 0.195 ✓ (checked at all nineteen levels for both metrics)
- `still_unreported_+k` ≤ `unreported_this_week` at every quantile level: cases hi90 0.565 ≤ 0.936; deaths hi90 0.729 ≤ 0.957 ✓
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all 18 rows ✓ (cases `late_+4` has two adjacent ties at 0.012 and 0.013, which satisfies the non-strict requirement)
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 data rows** + header ✓; `country` = `DRC` on every row ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending` = `horizon_date` at the same +k: 0 → 2026-10-04; +1…+4 → 2026-10-11 / 2026-10-18 / 2026-10-25 / **2026-11-01**, successive Sundays, each verified by day-of-year arithmetic (§2.1) and matching the runtime contract ✓
- Calendar: forecast_date 2026-10-06 is a **Tuesday** (day 279), anchor 2026-10-02 a **Friday** (day 275), `current_week_ending` 2026-10-04 a **Sunday** (day 277) ✓
- Anchor definition satisfied: 2026-10-02 is the latest date on or before the cutoff carrying cumulative confirmed cases (**8442**) or deaths (**4080**), matching the runtime contract ✓
- Metrics never merged; the deaths profile is derived from its own curve F_d, its own residence proxy and its own residual ✓
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `forecasts/future_underreporting/2026-09-29.csv` or `reasoning/2026-09-29_future-underreporting.md`. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence, weekday and clearance-rate arithmetic and validated against the in-repo decomposition of the week's ≈449 bookings ✓
- Source reconciliation declared: **2026-08-25** deaths **2744** (INSP N°103) preferred over the mirror's 2755; **2026-08-08** parser 4294 / 1960 preferred over the mirror's 4209 / 1916. For 09-22 … 10-02 the mirror and parser **agree** on cases and deaths, so no reconciliation was needed this run ✓
- Data-quality exclusions declared: the **2026-08-05** row excluded; the 2026-08-06 `suspected_cases` = 22 disregarded. Last run's three exclusions (09-23/24/25 `recovered`) and one contested set (09-23/24/25 `isolation`) are **withdrawn** because the underlying cells have been corrected and are now used at face value; the 09-16 deaths restoration is recorded and restores one matched-window comparison. No cohort-week cases or deaths value required correction ✓
- Scope: this is a **reporting-delay / backfill nowcast among the eventually-reported cases and deaths of week 09-28…10-04**, not a four-week count forecast, and it **excludes never-reported cases and deaths** (those belong to the separate underreporting task) ✓
- Safety boundary: only population-level surveillance aggregates, publication cadence and reporting-delay reasoning were used. No laboratory, diagnostic, clinical, sample-handling, treatment or other operational/protocol detail was retrieved, restated, inferred or stored; where a source (the SitRep metadata) could contain such material, only the high-level counts, dates, report numbers and channel-status flags were used ✓
