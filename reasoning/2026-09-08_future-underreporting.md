# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-08 (Tuesday; from run context — no clock, no web, no code execution)
**Output CSV:** `forecasts/future_underreporting/2026-09-08.csv` (36 data rows + header; 18 per country). No prior file existed for this date, so **no `_v2` suffix**.
**Prior companion:** `reasoning/2026-09-01_future-underreporting.md` — used as a **prior to be updated, not copied**. §7 scores it item by item. This week is unusual: the prior's *reconstructions* were almost all validated, but its *trend* call (r = 0.86) was revised away by the new data.

**What this file is / is not.** This is a **reporting-delay (backfill) nowcast** for one cohort: the cases and deaths that *truly occurred* in the most recent reporting week. It answers "how much of that week is missing from the report we now have, and how fast does it fill in?" It is **not** a four-week count forecast, and it is **not** the permanent undercount (`forecasts/underreporting/…`). The only bridge to permanent underreporting is `still_unreported_fraction` at **+4** — the share expected to be *still* missing four weeks on.

---

## 1. Sources actually read (in-repo only)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily 2026-05-14 → **2026-09-05** (107 dated rows; **6 new rows** since last run: 08-31…09-05, **plus rewritten/filled rows for 08-16, 08-23, 08-25, 08-27, 08-29, 08-30**); also `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`, and the (stale) suspected-case/death/investigation columns |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) SitReps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-indicator mirror `latest_date` **2026-09-05** for all four core indicators — cases **6604**, deaths **3175**, recovered **1548**, isolation **851** — and all four `downloaded_this_run: true` (second consecutive healthy run). `national_cumulative_suspected_cases` still **2026-08-04 / 270**, `national_suspected_cases_under_investigation` still **2026-08-04 / 13393**, `national_cumulative_suspected_deaths` still **2026-07-11 / 91**, all three `downloaded_this_run: false` for a **fourth** consecutive run. `insp_fallback`: date **2026-09-05**, SitRep **N°114**, `values: {}` (not needed — the mirror had everything), `missing_columns` = the three suspect channels, `post_url` = `insp.cd/sitrep-n114-mvebdb-06-09-2026/`, `pdf_url` = `SitRep_MVEBDB_114_05_09_2026.pdf`. **No new `insp_gap_fallbacks` this run** (the newest remains 08-29 / N°107). New `parser_preferred_dates` = **[2026-08-08, 2026-08-25]** with a new `github_parser_conflicts` entry for **2026-08-25**: mirror deaths **2755** vs INSP-PDF deaths **2744**, resolved `parser_preferred_override` |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **unchanged for a sixth consecutive week**; `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28 (37 days); last case **2026-06-21** (value 1, cumulative 20) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Still only two snapshots, 2026-07-21 and 2026-07-28. `total_persons_tested` **2482 (07-21) / 3525 (07-28)** — **unchanged for a second consecutive week**, i.e. the one measured revision has not been followed by another in 14 days. All 15 other fields identical on both rows: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed_all_time 831, contacts_completed_21_day_follow_up 821, imported 15, local 5, total_alerts 604, alerts_verified 594, travellers_screened 5465, inbound 2105, outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` = **2026-07-28**, `dashboard_as_of_text` = "Tuesday, 28 July 2026", `dashboard_updated_relative` = "**Updated 42 days ago**" (35 → 42), `case_series_rows` **66** (unchanged), `latest_cumulative_confirmed_cases` "20", `latest_total_persons_tested` "3525" |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged for a sixth week** — still exactly 3 superseded PDFs, newest `moved_at` 2026-07-28. **No republication/supersession event in six weeks** |
| `reasoning/2026-09-01_future-underreporting.md` | Prior. Its branch weights, r = 0.86, dump-due-09-10 call, booking-date variants and Uganda +1 = 0.520 are all scored in §7 |
| `forecasts/future_underreporting/2026-09-01.csv` | The prior's published numbers, scored in §7 |

**Authority / reconciliation.** DRC = INSP (national MoH institute), the authoritative source; Uganda = national MoH dashboard, single source. No aggregator is used for either. Two DRC channels coexist: the processed **mirror** (`INRB-UMIE/BDBV2026-Data`) and the **INSP PDF parser**. This run gives the first documented case where the parser (i.e. the authority itself) is *preferred over* the mirror: **2026-08-25 deaths, mirror 2755 vs INSP N°103 2744**, resolution `parser_preferred_override`. That is the correct direction of authority (national MoH PDF > mirror) and I adopt **2744**. Magnitude of the disagreement: **11 deaths = 0.40%** of the cumulative and **4.1%** of that week's death increment (270) — the only directly measured source-discrepancy scale in the repo, and I use it in §3.7 to keep the death intervals from narrowing further.

### 1.1 Data quality: the cohort week is clean for the first time

**Zero slot defects in the cohort week.** All seven rows 08-31 … 09-06 that exist (six: 08-31 … 09-05) carry sensible values in all four core columns, and every column is monotone non-decreasing:

| date | cases | deaths | recovered | isolation |
|---|---|---|---|---|
| 08-31 | 6186 | 3007 | 1409 | 830 |
| 09-01 | 6250 | 3039 | 1439 | 869 |
| 09-02 | 6342 | 3072 | 1475 | 770 |
| 09-03 | 6436 | 3095 | 1495 | 738 |
| 09-04 | 6522 | 3134 | 1516 | 817 |
| 09-05 | 6604 | 3175 | 1548 | 851 |
| **09-06** | *no row* | *no row* | *no row* | *no row* |

Defect rate **0/6 = 0%**, against 3/7 = 43% last week and 4/7 = 57% the week before. The series now has **38 consecutive complete daily rows** (07-30 → 09-05, no gaps).

**Last week's reconstructions were validated, and one hypothesis was confirmed exactly.**

| what the prior did | what the refreshed data says | verdict |
|---|---|---|
| 08-30 cases = **6100**, taken from the `recovered` slot at 75% weight | **6100** | ✓ correct; the 75/25 branch weight was the right call |
| 08-30 deaths declared **unrecoverable**; the stray "**39**" hypothesised to be a *daily* new-deaths figure such that 2911 + 39 = 2950 | 08-30 deaths = **2950** | ✓ exactly; the hypothesis was right (it was correctly *not* used as a count) |
| 08-23 cases **interpolated** as 5585 | actual **5584** | ✓ error 1 |
| 08-16 deaths **interpolated** as 2373 and declared "permanently absent" | actual **2378** | ✓ error 5; and the value was **recovered**, refuting "permanent" |
| 08-27 deaths 2824, 08-29 deaths 2911 (slot-corrected) | **2824**, **2911** | ✓ both |
| 08-25 deaths 2755 (mirror) | **2744** (INSP N°103 preferred) | ✗ −11; a source reconciliation, not an INSP revision |

**Extraction-loss recovery lag — now three measurements, not one.** 08-22 cases recovered in **7 days** (measured last run); 08-23 cases and 08-27 / 08-29 / 08-30 values all recovered by **09-08**, i.e. within **9–16 days**; 08-16 deaths recovered by 09-08, i.e. within **23 days** having been absent at both the 08-25 and 09-01 anchors. So the recovery channel is real, mostly fast, with a tail out to ~3 weeks. This is the only in-repo measurement of the *measurement*-component of the delay and it is used in §3.6 to keep +1 heavily loaded.

**Earlier exclusions retained unchanged:** the **2026-08-06** row (4120 / 1887 / — / 22) is retained by the pipeline but its `national_cumulative_suspected_cases` = 22 is junk; the **2026-08-05** row (cases "1", deaths "850", recovered "1", isolation "10") is arithmetically impossible as national cumulatives and is **excluded**, exactly as in prior runs. Neither affects any figure below. **Basis:** confirmed cases and confirmed deaths only; suspected counts are used *as pipeline evidence about delay*, never added to any count. Countries and metrics kept strictly separate; no series merged.

**Head-of-series lag, newly measurable.** SitRep **N°114** carries data as of **09-05** but its post URL is dated **06-09-2026** ⇒ a **1-day publish lag** on the SitRep itself. The mirror's `latest_date` is 09-05 for all four core indicators at a scrape run on **09-08** (confirmed by Uganda's "42 days ago", §2.1) ⇒ a **3-day head lag** in the data available to this run, and the `insp_fallback` search found N°114 as the newest post, so **no 09-06 figure has been published at all**. That 3-day head lag is precisely why the cohort week loses its final day and is the single largest driver of this week's headline.

---

## 2. Frame

### 2.1 Calendar (verified by hand)

2026-01-01 is a Thursday, so day-of-year *d* has weekday Thursday + (d − 1) mod 7. Days-before-month: Jan 0, Feb 31, Mar 59, Apr 90, May 120, Jun 151, Jul 181, Aug 212, Sep 243, Oct 273.
- **2026-09-08** = 243 + 8 = day **251**; 250 = 7×35 + 5 ⇒ 5 ⇒ Thursday + 5 = **Tuesday** ✓ (all six prior runs were Tuesdays).
- **2026-09-05** = day **248**; 247 = 7×35 + 2 ⇒ **Saturday** ✓ (anchor is a Saturday, one day short of the week end).
- **2026-09-06** = day **249**; 248 = 7×35 + 3 ⇒ **Sunday** ✓ (valid week-ending).
- **2026-08-31** = 212 + 31 = day **243**; 242 = 7×34 + 4 ⇒ **Monday** ✓ (valid week-start).
- **2026-10-04** = 273 + 4 = day **277**; 276 = 7×39 + 3 ⇒ **Sunday** ✓ (horizon +4).
- Independent check: Uganda metadata says "Tuesday, 28 July 2026" and `dashboard_updated_relative` = "Updated **42** days ago"; 07-28 = day 209, 209 + 42 = **251 = 2026-09-08** = forecast_date ⇒ the Uganda scrape **did** run today and the calendar is consistent ✓.

Convention: **ISO/epi week, Monday–Sunday, labelled by its Sunday week-ending** (same as all six priors).

### 2.2 Current week, anchors, horizons

- **`current_week_ending` = 2026-09-06** (epi week Mon 2026-08-31 → Sun 2026-09-06) — the most recent *completed* reporting week as of forecast_date 09-08, and the cohort whose completeness is assessed.
- **`anchor_date` = 2026-09-05 for DRC** (mirror `latest_date` for all four core indicators; also the data date of SitRep N°114) and **2026-07-28 for Uganda** (`dashboard_as_of_date`; the case series also still ends 07-28). Anchors are country-specific and carried per row: the two systems now differ by **39 days** in staleness, and that difference *is* part of the answer.
- **Anchor position.** Unlike last week (when the DRC case anchor landed exactly on the week-ending day), the anchor now sits **one day short** of the week end for **both** metrics:
  - cohort-day ages at anchor: 08-31 → 5, 09-01 → 4, 09-02 → 3, 09-03 → 2, 09-04 → 1, 09-05 → 0, **09-06 → unobserved (F = 0)** ⇒ **6 of 7** days for cases **and** 6 of 7 for deaths. The metrics are symmetric in coverage this week; the difference between them is now purely a *delay-shape* difference, not a coverage artefact.
- **Horizons.** +1 = **2026-09-13**, +2 = **2026-09-20**, +3 = **2026-09-27**, +4 = **2026-10-04** (successive Sundays: 09-06 + 7 = 09-13 ✓; +7 = 09-20 ✓; +7 = 09-27 ✓; 09-27 + 7 = 10-04 ✓ since September has 30 days). Horizon 0 = "as reported in the current week itself" = as of the anchor.

### 2.3 Cohort definition, and the booking-date variant scored

`unreported_this_week` is a fraction of the week's **TRUE occurrences** — cases whose **illness onset** falls in 08-31 → 09-06, deaths that **occurred** in that window — not of cases whose lab confirmation happened to be *booked* in that week. That is what makes the quantity a reporting-delay statement, and it is why the onset→report lag enters directly.

**Scoring last week's booking-date figures.**
- *Cases.* The prior quoted ≈ **0.03 (range 0.00–0.12)** for the revision of the printed w/e 08-30 increment (6100 − 5585 = 515). The completed week reads 6100 − 5584 = **516** ⇒ realised revision **1 − 515/516 = 0.0019 ≈ 0.002**. Inside the range, at its very bottom. ✓
- *Deaths.* The prior quoted **0.141** from a 6-day partial of 231 against an expected full week of ≈269. The completed week reads 2950 − 2680 = **270** ⇒ realised **1 − 231/270 = 0.1444**. Error **0.004**. ✓ Best-calibrated figure in six runs.

**For the current week the booking-date variant is 6/7-day truncation on both metrics.** Printed 6-day increments: cases 6604 − 6100 = **504**; deaths 3175 − 2950 = **225**. Full-week estimates at the observed flat daily rates: cases 504 × 7/6 = **588**, deaths 225 × 7/6 = **262.5 ≈ 263**. ⇒ booking-date truncation **1 − 504/588 = 0.143** for cases and **1 − 225/262.5 = 0.143** for deaths (identical by construction of the 6/7 partial). Anyone consuming this CSV as "revision of the printed increment" must use **0.143**, **not** the 0.776 / 0.871 headlines. The epidemiologically meaningful backfill question is necessarily occurrence-based.

### 2.4 Countries included / excluded

- **DRC — included.** Large, ongoing transmission: 6604 confirmed cases / 3175 confirmed deaths at 09-05.
- **Uganda — included per run context, with the caveat now at its strongest yet.** `local_cases` = 5 alongside `imported_cases` = 15 ⇒ documented in-country onward transmission, so this is **not** a single-imported / medevac-only situation and is not excludable on those grounds. But it is almost certainly over: `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days**; last case **2026-06-21** (day 172), which is **77 days** before the cohort week end 09-06 (day 249) = **3.67 full 21-day follow-up periods**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%** closed; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recoveries + 2 deaths = 20 = every case resolved; `total_persons_tested` 3525 for 20 cases = **176.25 tests per confirmed case**. **The expected true size of Uganda's current-week cohort is ≈ 0, so all Uganda fractions must be read as conditional on a case/death actually having occurred in 08-31 → 09-06.** Implied late counts ≈ 0 (§5).
- **Excluded.** No other country appears anywhere in `data/processed/`; there is no imported-case-only or medevac-only country in the repo to drop.

---

## 3. DRC — truncation and delay-shape evidence, with arithmetic

### 3.1 Weekly increments on the ISO (Sunday-ending) grid

Cumulative confirmed read directly off `DRC_numerical_data_daily.csv` — **for the first time no interpolation is needed on any Sunday** (08-16 = 2378 and 08-23 = 5584 are now real values, not the prior's 2373 / 5585 estimates). The current week is a 6-day partial for both metrics (no 09-06 row).

| week ending (Sun) | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 07-05 | 1624 | 320 | 521 | 141 |
| 07-12 | 1963 | 339 | 719 | 198 |
| 07-19 | 2423 | 460 | 967 | 248 |
| 07-26 | 3262 | **839** | 1437 | **470** |
| 08-02 | 3802 | 540 | 1707 | 270 |
| 08-09 | 4381 | 579 | 2011 | 304 |
| 08-16 | 5021 | 640 | **2378** | 367 |
| 08-23 | **5584** | 563 | 2680 | 302 |
| 08-30 | 6100 | 516 | 2950 | 270 |
| **09-06 (current)** | **6604 @ 09-05** | **504 over 6 d** | **3175 @ 09-05** | **225 over 6 d** |

**Booked rates per day:** cases 91.4 (w/e 08-16) → 80.4 (08-23) → 73.7 (08-30) → **84.0** (current, 6-day); deaths 52.4 → 43.1 → 38.6 → **37.5**.

**⇒ The case booking rate turned sharply UP (+14.0%) while the death booking rate kept falling (−2.8%).** That divergence is the central new fact of this run and drives almost everything below.

**Matched trailing-7-day windows on cases** (no interpolation anywhere; C(D) − C(D−7)):

| window end | cases | /day | window 7 d earlier | cases | /day | ratio |
|---|---|---|---|---|---|---|
| 08-31 | 6186 − 5656 = 530 | 75.7 | 08-24 | 5656 − 5105 = 551 | 78.7 | 0.9619 |
| 09-01 | 6250 − 5713 = 537 | 76.7 | 08-25 | 5713 − 5208 = 505 | 72.1 | 1.0634 |
| 09-02 | 6342 − 5794 = 548 | 78.3 | 08-26 | 5794 − 5290 = 504 | 72.0 | 1.0873 |
| 09-03 | 6436 − 5863 = 573 | 81.9 | 08-27 | 5863 − 5375 = 488 | 69.7 | 1.1742 |
| 09-04 | 6522 − 5945 = 577 | 82.4 | 08-28 | 5945 − 5458 = 487 | 69.6 | 1.1848 |
| 09-05 | 6604 − 6041 = 563 | 80.4 | 08-29 | 6041 − 5514 = 527 | 75.3 | 1.0683 |

Sum = 0.9619 + 1.0634 + 1.0873 + 1.1742 + 1.1848 + 1.0683 = 6.5399; mean = **1.0900**. (Dropping the anomalous first window, the other five average 5.5780/5 = **1.1156**.)

**Matched trailing-7-day windows on deaths:**

| window end | deaths | 7 d earlier | deaths | ratio |
|---|---|---|---|---|
| 08-31 | 3007 − 2715 = 292 | 08-24 | 2715 − 2420 = 295 | 0.9898 |
| 09-01 | 3039 − 2744 = 295 | 08-25 | 2744 − 2476 = 268 | 1.1007 |
| 09-02 | 3072 − 2786 = 286 | 08-26 | 2786 − 2516 = 270 | 1.0593 |
| 09-03 | 3095 − 2824 = 271 | 08-27 | 2824 − 2557 = 267 | 1.0150 |
| 09-04 | 3134 − 2862 = 272 | 08-28 | 2862 − 2606 = 256 | 1.0625 |
| 09-05 | 3175 − 2911 = 264 | 08-29 | 2911 − 2642 = 269 | 0.9814 |

Sum = 6.2087; mean = **1.0348**. ⇒ **cases +9.0%/week, deaths +3.5%/week** on matched windows. Sunday-grid check: cases 588/516 = **1.140**; deaths 262.5/270 = **0.972**.

**Publication cadence inside the cohort week 08-31…09-06.** Six of seven dates have a row, all clean, all four core indicators present; **09-06 has no row and no published SitRep** (newest post = N°114, data 09-05). Usable cases 6/7 = 86%; usable deaths 6/7 = 86%; defect rate **0/6 = 0%**.

### 3.2 Twenty-seven days without a dump — but the catch-up came anyway, as a week-long trickle

Daily increments across the cohort window:

| date | Δ cases | Δ deaths |
|---|---|---|
| 08-30 | +59 | +39 |
| 08-31 | +86 | +57 |
| 09-01 | +64 | +32 |
| 09-02 | +92 | +33 |
| 09-03 | +94 | +23 |
| 09-04 | +86 | +39 |
| 09-05 | +82 | +41 |

Over the whole span 08-10 → 09-05 (27 days) the largest single-day case step is **+117** (08-11) and the largest death step **+67** (08-11); inside the cohort week the maxima are **+94** and **+57** against week means of 84.0 and 37.5. Nothing remotely like the 07-22 (+369 / +236) or 08-09 (+172 / +95) batches. ⇒ **No reconciliation dump since 2026-08-09**; at the anchor 09-05, **27 days** have elapsed (Aug 9 → Aug 31 = 22, + 5 = 27).

**Dump inventory (unchanged in composition).** Elevated joint case+death steps: 05-28/29, 06-29/30, 07-06, 07-22, 08-09 ⇒ gaps **32, 7, 16, 18** days; mean 18.25 d. **Re-conditioning on "no dump within 27 days":** the only observed gap exceeding 27 is **32** ⇒ due ≈ 08-09 + 32 = **2026-09-10**, which now lands in horizon **+1** (Mon 09-07 → Sun 09-13). Last week the same single precedent pointed at the same date, which then sat in +2; the calendar has rolled it into +1. One observation is one observation, and I give ~40% weight to a competing reading: **the dump regime has ended and been replaced by a distributed trickle** (27 days of remarkably regular daily case increments, 56–117, with a healthy daily mirror).

**The catch-up this week was distributed, and it was case-only.** Counterfactual: had the booking rate held at the previous week's 73.71/day, the week would have booked 516 cases. It booked ≈ **588** ⇒ excess ≈ **72 cases = 12.2%** of the week's bookings. Compare the two directly measured dumps: 07-22 excess ≈ **296 cases / 199 deaths** (batch lethality 0.672; depth 11.7% of cases vs 19.3% of deaths = **1.65×** death-enriched); 08-09 excess ≈ **91 cases / 51 deaths** (lethality 0.564; depth 2.16% vs 2.68% = **1.24×**). This week's deaths excess is **negative**: expected 270, realised 262.5 ⇒ **−7.5**. So the depth ratio deaths:cases is ≈ **0**, not 1.24–1.65×.

⇒ **This is not a reconciliation dump.** A reconciliation dump is death-enriched; this event is case-only. Its signature is **confirmation / lab throughput scale-up on the live suspect queue** (§3.3), which speeds the case delay curve and simultaneously surfaces older-onset suspects, while leaving death attribution untouched. That is the single most consequential inference in this run.

### 3.3 Right-truncation / backlog depth at the anchor

Isolation-stock weekly means (complete 7-day means now that 08-27/08-29/08-30 are filled — last week's mean was computed from only 4 of 7 days and was therefore biased high):
- w/e 08-16: (716+570+634+749+777+730+751)/7 = 4927/7 = **703.86**
- w/e 08-23: (782+730+837+737+798+808+846)/7 = 5538/7 = **791.14**
- w/e 08-30: (792+770+843+795+896+619+814)/7 = 5529/7 = **789.86**  *(the prior's 4-day figure was 825.25 — an 4.5% upward bias)*
- current (08-31…09-05, 6 d): (830+869+770+738+817+851)/6 = 4875/6 = **812.50** ⇒ **+2.9%**

**Clearance rate (case confirmations/day ÷ isolation stock):**
- w/e 08-16: 91.43 / 703.86 = **0.12990**/day
- w/e 08-23: 80.43 / 791.14 = **0.10166**/day
- w/e 08-30: 73.71 / 789.86 = **0.09332**/day
- current: 84.00 / 812.50 = **0.10338**/day ⇒ **+10.8%**, reversing three consecutive weeks of decline (−21.7%, −8.2%).

**Implied case residence time (stock ÷ confirmation throughput) fell 9.7%:**
791.14/80.43 = **9.836 d** (08-23) → 789.86/73.71 = **10.716 d** (08-30) → 812.50/84.00 = **9.673 d** (current) ⇒ **−9.7%** week-over-week and −1.7% against two weeks ago. *(An upper bound on true residence, since discharges include discards; used only as a ratio.)* Note this is **not** circular with the throughput rise: if capacity were fixed and only inflow rose, the stock would have to rise proportionally; the stock rose only 2.9% while throughput rose 14.0%, so clearance **capacity** genuinely expanded.

**Death-side residence proxy moved the OTHER way, +5.8%:** stock ÷ death bookings/day = 791.14/43.14 = **18.34 d** (08-23) → 789.86/38.57 = **20.48 d** (08-30) → 812.50/37.50 = **21.67 d** (current). ⇒ the case–death delay gap widened.

**Outcome ascertainment accelerated.** `national_cumulative_recovered_cases` throughput: 1215 − 1061 = 154/7 = **22.00**/day (w/e 08-23) → 1383 − 1215 = 168/7 = **24.00**/day (08-30) → 1548 − 1383 = 165/6 = **27.50**/day (current) ⇒ **+14.6%**, matching the case-confirmation acceleration almost exactly.

**Inflow arithmetic agrees, and more strongly.** inflow ≈ Δstock/day + outflow.
- Current: (812.50 − 789.86)/6 = +3.77/day, plus confirmations 84.00 ⇒ ≈ **87.8/day + discards**.
- Prior week: (789.86 − 791.14)/7 = −0.18/day, plus 73.71 ⇒ ≈ **73.5/day + discards**.
Ratio ignoring discards = 87.8/73.5 = **1.194**.

**The queue evidence remains dark.** `national_suspected_cases_under_investigation` has no value after **08-05 (14673)**; the mirror's `latest_date` is **08-04 (13393)**; `national_cumulative_suspected_cases` likewise stops at **08-04 (270)**. Both are now **32 days** stale at the anchor (was 25–26). `national_cumulative_suspected_deaths` has had **no value since 2026-07-11 (91)** — now **56 days** dark. All three `downloaded_this_run: false` for a **fourth** consecutive run: the core channel healed completely, the queue channel did not heal at all.

**Crude CFR has turned over — the first decline of the outbreak.**
- 08-23: 2680/5584 = **0.479943**
- 08-30: 2950/6100 = **0.483607** ⇒ ln(0.483607/0.479943)/7 = ln(1.007634)/7 = 0.0076049/7 = **+0.1086%/day**
- 09-05: 3175/6604 = **0.480769** ⇒ ln(0.480769/0.483607)/6 = ln(0.994131)/6 = −0.005886/6 = **−0.0981%/day**
Sequence: +0.463 → +0.257 → +0.109 → **−0.098** %/day. A falling crude CFR means cases are being added faster than deaths — exactly what a faster *case* pipeline produces while death attribution lags.

**Incremental (booked) CFR crossed below the cumulative for the first time.**
- 08-16 → 08-23: 302/563 = 0.5364 vs cumulative 0.4799 ⇒ ratio **1.118**
- 08-23 → 08-30: 270/516 = 0.5233 vs 0.4836 ⇒ ratio **1.082**
- 08-30 → 09-05: 225/504 = 0.4464 vs 0.4808 ⇒ ratio **0.928**
⇒ Bookings are now **case-enriched**, not death-enriched. Three independent measures (this, the CFR turn, the divergent residence proxies) all say the same thing: the case backlog is draining faster than the death backlog, so the death curve is now relatively *slower* than a week ago.

**Pending-outcome reservoir** (cases − deaths − recovered): 5584 − 2680 − 1215 = **1689** (08-23, 30.25% of cases) → 6100 − 2950 − 1383 = **1767** (08-30, 28.97%) → 6604 − 3175 − 1548 = **1881** (09-05, **28.48%**). Absolute rise +114 in 6 d = **+19.0/day** (vs +11.1/day the prior week) with the *share* still falling — the rise is the case surge, not a stall in outcome ascertainment.

### 3.4 Resolving the trend — `r` rises to ~1.04

| Reading | Supporting evidence | Against |
|---|---|---|
| **Genuine uptick** (r ≈ 1.05–1.20) | six matched trailing-7-day case ratios averaging **1.090** (five of six ≥ 1.06); implied suspect **inflow ratio 1.194**; Sunday-grid 588/516 = **1.140**; isolation stock up 2.9% *despite* a 14% throughput rise, i.e. inflow outran capacity; pending reservoir +19.0/day | deaths, which lag cases by ~1 week, show only **1.035**; part of the case rise is mechanical (delay shortening, below) |
| **Flat, with the rise a delay-shortening artefact** (r ≈ 0.95–1.02) | case residence fell **−9.7%**, so E[d] shortened ≈ **0.62 d** (§3.5); a one-off compression of the delay curve mechanically *adds* about F(∞) × I × ΔE ≈ 0.96 × 84 × 0.62 ≈ **50 cases**, ≈ **8.5%** of a 588-case week; deaths (whose curve did not compress) grew only 3.5%, consistent with the underlying epidemic being near-flat | the queue **inflow** ratio (1.194) also rises and its Δstock component is delay-insensitive; correcting only the confirmations term still leaves (3.77 + 84.00/1.085)/73.53 = 81.19/73.53 = **1.104** |

Artefact-corrected estimates: booked cases 1.090/1.085 = **1.005**; queue inflow **1.104**; deaths **1.035**. Mean ≈ 1.048. Applying last week's hard-won lesson (weight the booked block, but do not over-trust a single block), I take **`r` = 1.04/week central**, 90% range **0.90–1.20**.

Daily factor g = 1.04^(1/7) = exp(0.0392207/7) = exp(0.00560296) = **1.005619** (check: 1.005619^7 = 1.04000 ✓).

### 3.5 Daily reporting curve F(d) for DRC cases, and its validation

Let F(d) = P(an occurrence is booked in a SitRep within d days). The scale is set by the measured case residence time, calibrated against the 08-25 run's median of 4.6 d at R = 9.836 d ⇒ m/R = **0.4677**. Applying that ratio:
- w/e 08-30: R = 10.716 ⇒ m = **5.01 d** (the prior adopted 5.2 using its biased R = 11.21 — see §3.3)
- current week: R = 9.673 ⇒ m = **4.52 d**

I adopt **median 4.7 days**, shaded a little above the pure scaling because (a) the last cohort day (09-06) is entirely unpublished, so there is no direct read on the freshest bookings; (b) the queue inflow ratio (1.194) exceeds the booking ratio (1.090), the signature of a queue still filling slightly faster than it clears; (c) 27 dumpless days means an aged component is still sitting somewhere. Held below 5.0 because clearance rose 10.8%, recovered throughput rose 14.6%, residence fell 9.7%, and the incremental CFR ratio fell below 1.

**Asymptote 0.964** (residual 0.036), up from 0.960. For the rise: **zero slot defects** in the cohort week (0/6 vs 3/7); **38 consecutive complete daily rows**; two values the prior declared lost or permanently absent (**08-23 cases 5584**, **08-16 deaths 2378**) were both **recovered**; no republication event in **six** weeks; pending-outcome share still falling. Against a bigger rise: 27 dumpless days; the queue channels 32 / 56 days stale for a fourth run; a newly documented mirror-vs-authority discrepancy (08-25 deaths, 11 = 0.40%).

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .077 | .172 | .296 | .421 | .534 | .629 |

continuing .708 .770 .817 .850 .874 .893 .907 (d = 7…13); .918 .927 .934 .940 .944 .947 .950 (14…20); .952 .954 .955 .956 .957 .958 .959 (21…27); .960 .960 .961 .961 .962 .962 .963 (28…34); asymptote **0.964**.

Median: F(4) = .421, F(5) = .534 ⇒ 4 + (0.500 − 0.421)/(0.534 − 0.421) = 4 + 0.079/0.113 = **4.70 days** ✓
Mean lag conditional on ever being reported, E[d] = Σ_{d=0}^{34}(1 − F(d)/0.964) = 4.768671 + 0.963693 + 0.195021 + 0.059128 + 0.019709 = 6.006222, plus a ~0.01 tail ⇒ **6.02 days** (prior 6.58 d, **−8.5%** — matching the independently derived delay-shortening artefact of 8.5% in §3.4, which is a genuine internal consistency check, not an assumption).

**Growth weights.** Cohort days 08-31 (i = 0) … 09-06 (i = 6), w_i = g^i with g = 1.005619:
w = 1.000000, 1.005619, 1.011270, 1.016953, 1.022667, 1.028414, 1.034193; **Σw = 7.119116**.

**On-time fraction at the anchor — Branch A (no 09-06 value; ages 5,4,3,2,1,0, then F = 0):**
.534(1.000000) + .421(1.005619) + .296(1.011270) + .172(1.016953) + .077(1.022667) + .022(1.028414) + 0
= 0.534000 + 0.423366 + 0.299336 + 0.174916 + 0.078745 + 0.022625 = **1.532988**; / 7.119116 = **0.21534**
⇒ `unreported_this_week` = 1 − 0.2153 = **0.7847**

**Branch B (a 09-06 figure exists in the authoritative channel that our snapshot missed; ages 6…0):**
.629(1.000000) + .534(1.005619) + .421(1.011270) + .296(1.016953) + .172(1.022667) + .077(1.028414) + .022(1.034193)
= 0.629000 + 0.537001 + 0.425745 + 0.301018 + 0.175899 + 0.079188 + 0.022752 = **2.170603**; / 7.119116 = **0.30489** ⇒ **0.6951**

**Branch weights 0.90 A / 0.10 B.** Branch B is weighted *low* — much lower than last week's 0.25 measurement branch — because the evidence against a 09-06 figure is direct: the `insp_fallback` search returned **N°114 (data 09-05, posted 09-06)** as the newest INSP post at a 09-08 scrape, and the mirror's `latest_date` is 09-05 for all four core indicators. The 0.10 covers the possibility that N°115 exists but was not indexed.

**`unreported_this_week` = 0.90 × 0.7847 + 0.10 × 0.6951 = 0.70623 + 0.06951 = 0.77574 ⇒ 0.776.**

*Decomposition of the change from last week's 0.755:*
- **anchor loss of the 7th day** (prior median-5.2 curve, 6/7 coverage instead of 7/7): numerator .482 + .372(1.005619) + .258(1.011270) + .148(1.016953) + .068(1.022667) + .022(1.028414) = 0.482000 + 0.374090 + 0.260908 + 0.150509 + 0.069541 + 0.022625 = 1.359673; /7.119116 = 0.19096 ⇒ 0.809 ⇒ **+0.054**
- **curve speed-up** (median 5.2 → 4.7 d, from residence −9.7%): 0.809 → **0.785** ⇒ **−0.024**
- **measurement branch** (0.10 on a missed 09-06 value, vs 0.25 last week on a junk 6100): 0.785 → **0.776** ⇒ **−0.009**
Net **+0.021**. The headline rose *despite* a materially faster pipeline, purely because the anchor slipped one day behind the week end.

**Weekly cumulatives** (same weights; ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4 — these do **not** depend on the anchor branch):
- **+1** (F = .907 .893 .874 .850 .817 .770 .708): 0.907000 + 0.898018 + 0.883850 + 0.864410 + 0.835519 + 0.791879 + 0.732209 = **5.912885**; /7.119116 = **0.83056** ⇒ still **0.1694**
- **+2** (.950 .947 .944 .940 .934 .927 .918): 0.950000 + 0.952321 + 0.954639 + 0.955936 + 0.955171 + 0.953340 + 0.949389 = **6.670796**; /7.119116 = **0.93705** ⇒ still **0.0630**
- **+3** (.959 .958 .957 .956 .955 .954 .952): 0.959000 + 0.963383 + 0.967785 + 0.972207 + 0.976647 + 0.981107 + 0.984552 = **6.804681**; /7.119116 = **0.95583** ⇒ still **0.0442**
- **+4** (.963 .962 .962 .961 .961 .960 .960): 0.963000 + 0.967405 + 0.972841 + 0.977292 + 0.982783 + 0.987277 + 0.992825 = **6.843423**; /7.119116 = **0.96127** ⇒ still **0.0387**

Pure-curve increments on the branch-A basis (h0 = 0.7847): +1 = 0.6153, +2 = 0.1064, +3 = 0.0188, +4 = 0.0055, residual 0.0387 (sum 0.7460 + 0.0387 = 0.7847 ✓). Branch-blending (the +k cumulatives are anchor-independent, so only the +1 increment changes): +1 = 0.90 × 0.6153 + 0.10 × (0.6951 − 0.1694) = 0.55377 + 0.05257 = **0.6063**; blended sum 0.6063 + 0.1064 + 0.0188 + 0.0055 = 0.7370, + 0.0387 = **0.7757** ✓.

**Validation — decompose the observed 504 / 588.**
With a growing epidemic, booked(W) ≈ F(∞) · I(W) · g^(−E[d]); g^(−6.02) = exp(−6.02 × 0.00560296) = exp(−0.033730) = **0.966832**, so booked = 0.964 × 0.966832 × I(W) = **0.932027 × I(W)**.
- *Current week:* booked ≈ 588 (6-day 504 scaled 7/6; the 7th day would book ≈ 84 × 1.0056 ≈ 84.5, giving 588.5) ⇒ true cohort ≈ 588/0.932027 = **631**.
- *Previous week:* booked 516 ⇒ true ≈ 516/0.932027 = **554**; propagating by r = 1.04 gives 554 × 1.04 = **576** for w/e 09-06.
The 631 (direct) vs 576 (propagated) gap is 9%; I adopt **≈ 605 true cases** in 08-31…09-06 (roughly 500–720 across r ∈ [0.90, 1.20] and curve variation).
*Trickle check:* on-time-in-report from the current cohort = (1 − 0.776) × 605 = 0.224 × 605 = **136** cases, so of the ≈ **588** booked in 08-31…09-06, ≈ **452 (76.9%) were late reports for earlier cohorts** = **64.6/day** of trickle backfill, against last week's **57.7/day** and 63.4/day before ⇒ ratio **1.120**. Coherent: total bookings rose 14.0% while the pipeline sped up, so the catch-up stream should rise a little less than throughput (1.120 < 1.140). This coincidence is not forced and is my main internal check.
*Scoring last week's cohort estimate:* the 09-01 run put the true w/e 08-30 cohort at **455**; the completed-week re-estimate is **554** (**+22%**), driven entirely by r rising 0.86 → 1.04 and by E[d] shortening.

### 3.6 From F to the reported quantities — DRC cases

Scale the blended curve increments to the adopted residual (0.038, slightly below the curve's 0.0387): Σ late = 0.776 − 0.038 = 0.738; scaling factor 0.738/0.7370 = 1.001357 ⇒ +1 = 0.6071, +2 = 0.1065, +3 = 0.0188, +4 = 0.0055. Then two adjustments, each with its cited evidence:

1. **Shave the +1 arrival** from 0.607 to **0.585** (−0.021). *Against a bigger shave — and this is the week where +1 evidence is strongest:* the head lag is a mechanical **3 days** on a series with **38 consecutive complete daily rows**, so the 09-06 and 09-07 SitReps are very likely mirrored inside +1; three measured extraction-loss recoveries now exist (08-22 cases in **7 days**; 08-23/08-27/08-29/08-30 within **9–16 days**; 08-16 deaths within **23 days**); clearance +10.8%, confirmations +14.0%, recovered throughput +14.6%; and the dump conditional (32-day precedent ⇒ **≈09-10**) now lands **inside +1**. *For the shave:* curve-based +1 has over-predicted in every prior run, and 27 days of unreleased backlog will not all clear in seven days.
2. **Load the freed mass onto +2/+3/+4** (+2 0.1065 → **0.120**, +3 0.0188 → **0.024**, +4 0.0055 → **0.009**; added 0.0135 + 0.0052 + 0.0035 = 0.0222, offsetting the shave to within rounding), and set the **residual to 0.038** (curve 0.0387, prior adopted 0.041). *Below last week:* 0/6 slot defects, 38 consecutive clean rows, two "lost" values recovered, no republication event in six weeks, pending-outcome share falling for a fifth week. *Not lower:* 27 days of ageing unreleased backlog; queue channels 32 / 56 days stale for a fourth run; the 08-25 mirror-vs-authority discrepancy proves the two channels can differ.

| quantity | +1 (09-13) | +2 (09-20) | +3 (09-27) | +4 (10-04) |
|---|---|---|---|---|
| `late_report_fraction` (incremental) | **0.585** | **0.120** | **0.024** | **0.009** |
| `still_unreported_fraction` (cumulative) | **0.191** | **0.071** | **0.047** | **0.038** |

Coherence: 0.585 + 0.120 + 0.024 + 0.009 = 0.738; 0.738 + 0.038 = **0.776** = `unreported_this_week` ✓. Cumulative: 0.776 − 0.585 = 0.191; − 0.120 = 0.071; − 0.024 = 0.047; − 0.009 = 0.038 ✓ (non-increasing ✓).

**Intervals on the headline** come from re-running the §3.5 growth-weighted anchor arithmetic on faster/slower curves in **both** branches and blending 90/10. Curves are generated by compressing/stretching the adopted F(d) in time at fixed asymptote 0.964:
- **median 3.0 d** (F(0…6) = .022 .131 .313 .500 .650 .760 .830): branch A numerator = 0.760000 + 0.653652 + 0.505635 + 0.318306 + 0.133969 + 0.022625 = 2.394187 ⇒ /7.119116 = 0.33630 ⇒ 0.6637; branch B = 3.237642 ⇒ 0.45478 ⇒ 0.5452; blend ⇒ **0.652**
- **median 3.9 d** (.022 .096 .223 .373 .514 .631 .722): A = 1.872674 ⇒ 0.26305 ⇒ 0.7370; B = 2.605197 ⇒ 0.36595 ⇒ 0.6341; blend ⇒ **0.727**
- **median 5.8 d** (.022 .067 .136 .225 .326 .427 .518): A = 1.211818 ⇒ 0.17022 ⇒ 0.8298; B = 1.736626 ⇒ 0.24394 ⇒ 0.7561; blend ⇒ **0.822**
- **median 8.0 d** (.022 .054 .094 .149 .215 .288 .362): A = 0.828330 ⇒ 0.11635 ⇒ 0.8837; B = 1.194984 ⇒ 0.16785 ⇒ 0.8322; blend ⇒ **0.879**
Interpolating for a 4.0 d / 5.6 d quartile range: 0.727 + (0.1/0.8)(0.776 − 0.727) = **0.733** and 0.776 + (0.9/1.1)(0.822 − 0.776) = **0.814**.

⇒ 90% **[0.652, 0.879]**, 50% **[0.735, 0.812]**. The band is slightly **wider than last week's [0.645, 0.858]** because, with the anchor one day short of the week end, the headline is dominated by the *fast* part of F(d) (F(0)…F(5)) — precisely the least directly observed part of the curve. The +1 interval stays wide (90% [0.400, 0.740]) because the overdue-dump arrival week remains a one-observation conditional and because whether the 09-06/09-07 rows mirror inside seven days is a discrete event.

**Note on revision behaviour.** With the 08-05 row excluded, cases, deaths and recovered are **monotone non-decreasing over every used row** (cases 8 → 6604, deaths 4 → 3175, recovered 1 → 1548). INSP does not revise a published confirmed cumulative down, so all correction arrives as forward additions — which is why the whole backfill is modelled as late arrivals. **New qualification this week:** the *mirror* can be corrected downward when reconciled to the authority (08-25 deaths 2755 → **2744**, `parser_preferred_override`), a −11 (0.40%) move. That is a source-reconciliation, not a surveillance revision, but it is a real 4.1%-of-a-weekly-increment uncertainty on the death series and it is why I do not narrow the death intervals below.

### 3.7 DRC deaths

Same construction with a slower curve F_d. The death-side residence proxy **rose 5.8%** (20.48 → 21.67 d) while the case-side fell 9.7%; calibrating on the 08-25 run's death median 6.7 d at R_d = 18.34 (m/R = 0.3653) gives 0.3653 × 21.67 = **7.92 d**. I adopt **median 7.6 days**, shaded down because overall outcome-ascertainment capacity expanded (recovered throughput +14.6%, and the previously "permanently absent" 08-16 deaths value was recovered). ⇒ **case–death curve gap 7.6 − 4.7 = 2.9 d**, widened from last week's 1.8 d.

Three independent measures force that widening: (i) the incremental CFR ratio to the cumulative fell **1.118 → 1.082 → 0.928**, crossing below 1 for the first time; (ii) the crude-CFR climb turned negative, **+0.109 → −0.098 %/day**; (iii) this week's catch-up excess was **case-only** (+72 cases, −7.5 deaths), depth ratio ≈ 0 versus the two historical dumps' 1.65× and 1.24× death-enrichment. Further death-specific drag: `national_cumulative_suspected_deaths` unpublished for **56 days**; **1881** confirmed cases with no recorded outcome at 09-05; the one documented mirror-vs-authority discrepancy is on **deaths**.

Asymptote **0.932** (was 0.928): raised only slightly, because the 08-16 deaths value was recovered and there were no slot defects, but held down by the 56-day-dark suspected-deaths channel.

F_d: .021 .055 .100 .158 .233 .309 .386 (d = 0…6); .458 .526 .585 .637 .686 .724 .758 (7…13); .787 .808 .827 .841 .854 .865 .874 (14…20); .881 .888 .893 .898 .903 .906 .910 (21…27); .912 .914 .916 .918 .919 .920 .922 (28…34); asymptote **0.932**.
Median = 7 + (0.500 − 0.458)/(0.526 − 0.458) = 7 + 0.042/0.068 = **7.62 d** ✓; E_d[d] = Σ(1 − F_d/0.932) = 5.645923 + 2.306953 + 0.716737 + 0.262875 + 0.110514 = 9.043002, plus a ~0.08 tail ⇒ **9.12 days** (prior 8.29 d, **+10.0%**).

**Branch D-A — no 09-06 deaths value** (ages 5…0, F = 0 on 09-06):
.309(1.000000) + .233(1.005619) + .158(1.011270) + .100(1.016953) + .055(1.022667) + .021(1.028414)
= 0.309000 + 0.234309 + 0.159781 + 0.101695 + 0.056247 + 0.021597 = **0.882629**; /7.119116 = **0.12398** ⇒ **0.8760**

**Branch D-B — a 09-06 SitRep exists that we did not index** (ages 6…0):
.386(1.000000) + .309(1.005619) + .233(1.011270) + .158(1.016953) + .100(1.022667) + .055(1.028414) + .021(1.034193)
= 0.386000 + 0.310736 + 0.235626 + 0.160679 + 0.102267 + 0.056563 + 0.021718 = **1.273589**; /7.119116 = **0.17889** ⇒ **0.8211**

Weights **0.90 D-A / 0.10 D-B** — same as cases this week, because the reason for the missing day is identical (no 09-06 SitRep published at all) and, unlike previous runs, there is no deaths-specific extraction failure to price in: the deaths cell was present and clean on all six available cohort days.

**`unreported_this_week` = 0.90 × 0.8760 + 0.10 × 0.8211 = 0.78840 + 0.08211 = 0.87051 ⇒ 0.871.**

Cumulatives (anchor-independent):
- **+1** (F_d = .758 .724 .686 .637 .585 .526 .458): 0.758000 + 0.728068 + 0.693731 + 0.647799 + 0.598260 + 0.540946 + 0.473660 = **4.440464**; /7.119116 = **0.62374** ⇒ still **0.3763**
- **+2** (.874 .865 .854 .841 .827 .808 .787): 0.874000 + 0.869860 + 0.863624 + 0.855257 + 0.845746 + 0.830959 + 0.813910 = **5.953356**; /7.119116 = **0.83625** ⇒ still **0.1638**
- **+3** (.910 .906 .903 .898 .893 .888 .881): 0.910000 + 0.911091 + 0.913177 + 0.913224 + 0.913242 + 0.913232 + 0.911124 = **6.385090**; /7.119116 = **0.89675** ⇒ still **0.1033**
- **+4** (.922 .920 .919 .918 .916 .914 .912): 0.922000 + 0.925169 + 0.929357 + 0.933363 + 0.936763 + 0.939970 + 0.943184 = **6.529806**; /7.119116 = **0.91738** ⇒ still **0.0826**

Pure-curve increments on the D-A basis (h0 = 0.8760): +1 = 0.4997, +2 = 0.2125, +3 = 0.0605, +4 = 0.0207, residual 0.0826. Branch-blended +1 = 0.90 × 0.4997 + 0.10 × (0.8211 − 0.3763) = 0.44973 + 0.04448 = **0.4942**.

**Residual.** The curve implies 0.0826, a ratio of 0.0826/0.038 = **2.17×** the cases residual — above anything measured. I set the deaths residual to **0.070**, a ratio of **1.84×**: above the 07-22 dump's directly measured **1.65×** depth ratio (justified by the widened 2.9-day curve gap, the 56-day-dark suspected-deaths channel and the 1881 pending outcomes) but well below the raw curve implication, and far above the 08-09 dump's 1.24×.

Rescale the blended increments to Σ late = 0.871 − 0.070 = 0.801 (factor 0.801/0.7877 = 1.01689): +1 = 0.502, +2 = 0.216, +3 = 0.062, +4 = 0.021. Then shave +1 by 0.024 and load +2/+3/+4 — a *larger* shave than for cases, because the death channel is the one that slowed this week (residence +5.8%), death attribution is the more batch-driven / retrospective channel, and the suspected-deaths feed has been dark for 56 days; partly offset by the fact that any reconciliation batch landing ≈09-10 (in +1) would be death-enriched.

| quantity | +1 (09-13) | +2 (09-20) | +3 (09-27) | +4 (10-04) |
|---|---|---|---|---|
| `late_report_fraction` | **0.478** | **0.231** | **0.068** | **0.024** |
| `still_unreported_fraction` | **0.393** | **0.162** | **0.094** | **0.070** |

Coherence: 0.478 + 0.231 + 0.068 + 0.024 = 0.801; + 0.070 = **0.871** ✓; cumulative 0.871 − 0.478 = 0.393 → 0.162 → 0.094 → 0.070 ✓.

Headline interval, from the same branch-blended arithmetic on death curves of median 5.0 / 6.0 / 11.5 / 14.0 days (time-compressions of F at fixed asymptote 0.932):
- **m = 5.0 d** (.021 .073 .161 .275 .393 .500 .592): D-A = 1.433288 ⇒ 0.20133 ⇒ 0.7987; D-B = 2.033342 ⇒ 0.28561 ⇒ 0.7144; blend **0.790**
- **m = 6.0 d** (.021 .064 .131 .217 .314 .412 .500): D-A = 1.167479 ⇒ 0.16399 ⇒ 0.8360; D-B = 1.674038 ⇒ 0.23515 ⇒ 0.7649; blend **0.829**
- **m = 11.5 d** (.021 .044 .066 .099 .138 .179 .230): D-A = 0.551604 ⇒ 0.07748 ⇒ 0.9225; D-B = 0.784703 ⇒ 0.11022 ⇒ 0.8898; blend **0.919**
- **m = 14.0 d** (.021 .040 .058 .078 .110 .142 .176): D-A = 0.452984 ⇒ 0.06363 ⇒ 0.9364; D-B = 0.631530 ⇒ 0.08871 ⇒ 0.9113; blend **0.934**
Interpolating the 50% band at m ≈ 6.6 d and 9.0 d: 0.829 + (0.6/1.6)(0.871 − 0.829) = **0.845**; 0.871 + (1.4/3.9)(0.919 − 0.871) = **0.888**.
⇒ 90% **[0.790, 0.934]**, 50% **[0.845, 0.888]**.

Deaths sit **0.095 above cases** at horizon 0 (0.871 vs 0.776) — the widest gap in any run (last week 0.079, the 08-18 run 0.084). Crucially, this week that gap is **entirely a delay-shape difference**, not a coverage artefact: both metrics have identical 6/7-day anchor coverage. The gap is the 2.9-day curve difference, and it is supported by three independent measurements (§3.7 opening).

---

## 4. Uganda — truncation and delay-shape evidence

**Nothing new arrived this week except the freeze getting longer, and that is itself the evidence.** `dashboard_as_of_date` is still **2026-07-28**; `dashboard_updated_relative` moved 35 → "**Updated 42 days ago**", and 07-28 + 42 = **2026-09-08** = forecast_date exactly, so this run's scrape *did* execute today and found the headline as-of date unchanged. `numerical_data_uganda_cases.csv` still ends 07-28 with **66 rows**; the snapshot CSV still has exactly two rows with `total_persons_tested` 2482 (07-21) / 3525 (07-28) — **the one measured revision has now gone 14 days without a successor**. The freeze is **42 days** long, against a series that had essentially no gaps from 2026-06-11 to 2026-07-28 (66 rows over the 75 days 05-15 → 07-28 ⇒ only 9 missing days).

**This scores last week's Uganda profile as a second consecutive miss in the same direction.** The 09-01 run put `late_report_+1` at **0.520**, i.e. it assigned 52% of the missing cohort to a refresh landing in 08-31…09-06. No refresh landed (the 08-25 run's 0.640 for the previous week likewise did not land). Two consecutive misses, against exactly **one** measured revision lag of **28 days**, say the dashboard refreshes on a multi-week, irregular cadence. I flatten and delay the profile again.

**Hard structural floor from day-coverage.** Anchor 07-28 vs cohort week 08-31 → 09-06: **all seven cohort days lie after the anchor**, by **34 to 40 days** (last week 27–33). So **0/7 are observable** and the literal value of `unreported_this_week` is **1.000**. Because the brief requires avoiding the 1.00 extreme — and because a dashboard refresh could still deliver the whole cohort week at once — I adopt **0.990** for cases, 90% **[0.945, 0.998]**, 50% **[0.977, 0.996]**, a small increase on last week's 0.988 to reflect the wider gap. **Read this as "essentially all of it, by construction", not as a fitted estimate.**

**Ascertainment itself is strong, which is why the backfill would be near-complete and the residual small** (all as-of the 07-21/07-28 panel): `total_persons_tested` **3525** for 20 cases = **176.25 tests per confirmed case**; `alerts_verified` 594 / `total_alerts` 604 = **98.34%** of alerts worked; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.80%**; `travellers_screened` 5465 ⇒ active point-of-entry detection, consistent with 15 of 20 cases caught as importations. (`inbound` 2105 + `outbound` 1714 = 3819 ≠ 5465, so `travellers_screened` must include other categories; I use only the headline 5465.) The freeze is therefore an interruption in an otherwise reliable system, and nearly all of the 0.990 is *recoverable publication lag*.

**Reprofiling on 42 dumpless days plus the single measured 28-day revision lag** — mass moves further from +1 into +2/+3/+4:

| metric | h0 | late +1 | +2 | +3 | +4 | still +1 | +2 | +3 | **+4** |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.990 | 0.430 | 0.320 | 0.145 | 0.055 | 0.560 | 0.240 | 0.095 | **0.040** |
| deaths | 0.992 | 0.405 | 0.325 | 0.152 | 0.060 | 0.587 | 0.262 | 0.110 | **0.050** |

(Last week: cases 0.520 / 0.290 / 0.105 / 0.038, residual 0.035; deaths 0.495 / 0.298 / 0.110 / 0.043, residual 0.045.)

Coherence: cases 0.430 + 0.320 + 0.145 + 0.055 = 0.950, + 0.040 = **0.990** ✓ (0.990 − 0.430 = 0.560 → 0.240 → 0.095 → 0.040 ✓). Deaths 0.405 + 0.325 + 0.152 + 0.060 = 0.942, + 0.050 = **0.992** ✓ (0.992 − 0.405 = 0.587 → 0.262 → 0.110 → 0.050 ✓).

Deaths sit marginally above cases at horizon 0 and backfill marginally slower (post-mortem confirmation / retrospective attribution, and a death must be preceded by a case confirmation); the deaths:cases residual ratio 0.050/0.040 = **1.25×** is deliberately far smaller than DRC's 1.84× because Uganda's gap is publication lag, not investigative backlog. With `current_admissions` = 0 and all 20 known cases resolved (18 recovered + 2 deaths), there is **no pending-death pipeline in Uganda at all**.

**Read the Uganda column with its caveat:** the headline 0.990 is almost entirely *recoverable publication lag* (residual at +4 only 0.040), the opposite composition to DRC's, where a much lower headline (0.776) carries a residual of comparable size (0.038) built out of genuine investigative backlog, an overdue reconciliation batch and a 3-day head lag.

---

## 5. Implied late counts (context only — not forecasts)

**DRC cases.** True cohort 08-31…09-06 ≈ **605** (§3.5; direct route 631, propagated route 576; ~500–720 across r ∈ [0.90, 1.20]). Applying the adopted profile: ≈ 0.224 × 605 = **136** already captured in the week's own reports; **≈ 354** arriving as late reports in week +1 (by 09-13); ≈ **73** at +2; ≈ **15** at +3; ≈ **5** at +4; **≈ 23 still missing at +4**. (136 + 354 + 73 + 15 + 5 + 23 = 606 ≈ 605 ✓)
Cross-check: 136 on-time out of the ≈ **588** booked in 08-31…09-06 leaves **452** of backfill for earlier cohorts = **64.6/day**, against last week's 57.7/day and 63.4/day before ✓ (§3.5).

**DRC deaths.** Booked in 08-31…09-05 = 3175 − 2950 = **225** over 6 days = 37.5/day; full-week booked ≈ **263**. With F_d(∞) = 0.932 and E_d = 9.12 d, g^(−9.12) = exp(−9.12 × 0.00560296) = exp(−0.051099) = 0.950185 ⇒ booked = 0.932 × 0.950185 = **0.885572 × I_d(W)** ⇒ direct-route true cohort ≈ 263/0.885572 = **297**. Propagated route: previous week booked 270 ⇒ true ≈ 270/0.885572 = 305, × the deaths' own 1.035 = **316**. The two routes agree to 6%; I adopt **≈ 305**. Then ≈ 0.129 × 305 = **39** captured at anchor; **≈ 146** at +1; ≈ **70** at +2; ≈ **21** at +3; ≈ **7** at +4; **≈ 21 still missing at +4**. (39 + 146 + 70 + 21 + 7 + 21 = 304 ≈ 305 ✓)
Internal check: implied true death:case ratio 305/605 = **0.504**, against the observed incremental 225/504 = 0.446, the cumulative 0.481, and the two dumps' 0.672 / 0.564. It sits above the printed increment, as it must when the death curve is slower than the case curve, and just above the cumulative — more plausible than the 09-01 run's 0.527 and much more so than the 08-25 run's 0.585.

**Uganda.** `new_confirmed_cases` = 0 on all 37 days 06-22 → 07-28, last case 06-21 (**77 days** before the cohort week end 09-06 = 3.67 full 21-day follow-up periods), all 20 cases resolved, 0 admissions, 0 active contacts, 176.25 tests per confirmed case ⇒ expected cohort ≈ 0 ⇒ **implied late cases and deaths ≈ 0**. The fractions are conditional-on-occurrence completeness statements — useful for interpreting any single case that does appear — not a prediction that late cases exist.

---

## 6. Main uncertainties

1. **The trend reversed again, and I have now been wrong in both directions twice.** The 08-25 run set r = 1.02 against a booked reading of 0.94 and the realised value was ≈0.81; the 09-01 run set r = 0.86 and the realised value is ≈1.04–1.09. Both misses came from over-weighting one evidence block. This week the blocks agree in direction (booked 1.090, queue inflow 1.194, Sunday-grid 1.140, deaths 1.035) and I set r = 1.04 only after applying the 8.5% delay-shortening correction. If the correction is too generous, the implied cohort (605) is a few percent too low; if the "uptick" is entirely artefact, it is too high.
2. **Part of the observed 9–14% booked case rise is mechanical.** A delay curve whose mean shortens by 0.62 days over one week mechanically *adds* ≈ F(∞) × I × ΔE ≈ 50 cases ≈ 8.5% of a 588-case week. The independent derivation of E[d] from the constructed F(d) (6.58 → 6.02 d, −8.5%) matches this, which is reassuring — but both rest on the isolation-stock/throughput residence proxy, which is not a measurement of the onset→report lag.
3. **The discard flow is unobserved, so the inflow ratio is a bound, not a measurement.** With discards ignored the inflow ratio is 1.194; the Δstock component (+3.77/day) is small, so almost all of it is the confirmations term, which carries the artefact. That single unobserved quantity is the difference between "the epidemic ticked up ~10%" and "it is flat and the lab simply got faster."
4. **The 27-day dumpless run is the second-longest on record and the interpretation is genuinely ambiguous.** Either (a) a batch is overdue and lands ≈09-10 (in +1, the single 32-day precedent), or (b) the batch regime has ended and been replaced by the distributed trickle now visible (27 days of case increments in 56–117 with no value ≥ 150). I weight (b) ~40%. Both readings load +1 heavily, which is why `late_report_+1` = 0.585 for cases despite the historical over-prediction of +1; but if the batch slips past +2, the +2 (0.120) and +3 (0.024) values are too low.
5. **This week's catch-up was case-only, and that inference drives the whole cases-vs-deaths split.** Excess bookings: +72 cases (12.2% of the week) but **−7.5 deaths**. Both historical dumps were death-enriched (1.65×, 1.24×). If the correct reading is instead that a death batch is simply pending and will arrive shortly, the deaths headline (0.871) and residual (0.070) are too high and the case–death curve gap (2.9 d) too wide.
6. **The investigation-queue evidence has now been dark for four weeks running.** `national_suspected_cases_under_investigation` stops at 08-05 (14673) / 08-04 (13393) and `national_cumulative_suspected_cases` at 08-04 (270) — **32 days** stale — while `national_cumulative_suspected_deaths` is **56 days** dark. All three `downloaded_this_run: false` for a fourth run. I substituted a stock/throughput clearance proxy and an inflow bound, both built from `isolation` (six clean points this week: 830, 869, 770, 738, 817, 851). If the investigation queue has resumed growing faster than the isolation stock suggests, both residuals are too low.
7. **The onset→booking lag is still not directly measured anywhere in this repo.** No line list, no onset-date epidemic curve, no lab-turnaround field. F(d) and F_d(d) are built from (a) the isolation stock/throughput residence ratios and their −9.7% / +5.8% moves, (b) the anchor's day-coverage, and (c) validation against the decomposition of the week's ≈588 bookings. The *shape* — hence the whole +1…+4 profile — is not independently observed, only the aggregate lag scale is.
8. **A new source-discrepancy channel is now documented and only crudely priced.** The 08-25 mirror-vs-authority disagreement on deaths (2755 vs 2744, `parser_preferred_override`) is **11 deaths = 0.40%** of the cumulative and **4.1%** of that week's increment. One observation; it could be systematic (the mirror running slightly ahead of the PDFs on deaths) or a one-off OCR slip. It is the reason the death 90% interval was not narrowed despite the cohort week being defect-free.
9. **The head lag is the biggest single driver of the headline and it is only three observations long.** The cohort week loses its last day purely because the newest published SitRep (N°114) carries data as of 09-05 while the run is dated 09-08. Measured head lags: 2 days (09-01 run), 2–3 days (08-25 run), **3 days** (this run). If INSP publishes 09-06 and 09-07 promptly, the cases headline falls toward the Branch-B value 0.695; if the head lag lengthens, it rises toward 0.785+.
10. **Uganda is quantitatively conditional and now has 42 days of nothing.** The anchor (07-28) precedes the whole cohort week by 34–40 days, so the literal headline is 1.000 and my 0.990 is a deliberate non-extreme encoding, not a fitted value. Its profile rests on exactly one measured revision (the 2482 → 3525 tests figure, visible 28 days late) plus two consecutive weeks of no refresh. If the next refresh confirms Uganda has passed its end-of-outbreak criterion (last case 06-21, **77 days** before the cohort week end), the whole Uganda block becomes moot rather than wrong.
11. **Week convention.** INSP publishes daily, not weekly, so no weekly cadence is intrinsic to the file; the Sunday week-ending is a convention I imposed, verified by day-of-year arithmetic (§2.1) and cross-checked against the Uganda metadata's "Tuesday, 28 July 2026" plus 07-28 + 42 = 2026-09-08.
12. **Distinct from permanent undercount.** Everything above is *recoverable* delay. The only overlap with the separately-estimated permanent undercount is `still_unreported_fraction` at **+4** — DRC cases **0.038** (90% 0.011–0.098), DRC deaths **0.070** (0.022–0.155), Uganda cases **0.040** (0.011–0.130), Uganda deaths **0.050** (0.014–0.155) — and even that is an upper-bounded *bridge*: some of it would still arrive after four weeks. It is **not** an estimate of total ascertainment.

---

## 7. What changed from the prior (`reasoning/2026-09-01_future-underreporting.md`)

| quantity | prior (w/e 08-30) | now (w/e 09-06) | driver, with evidence |
|---|---|---|---|
| prior's **08-30 cases = 6100** at 75% weight | branch A (value real) | **confirmed: 6100** | ✓ The mirror now carries 6100 as a clean row. The 75/25 weighting was correct; had it been 100/0 the prior headline would have been 0.717 rather than 0.755 (a 0.038 over-statement). |
| prior's **"39" = daily new deaths** hypothesis (2911 + 39 = 2950) | not used as a count; 25% branch | **08-30 deaths = 2950 exactly** | ✓ Confirmed to the unit. Correctly excluded as a count, correctly used as a branch. |
| prior's **08-23 cases interpolated 5585**, **08-16 deaths interpolated 2373** | estimates | **5584** and **2378** | ✓ Errors of 1 and 5. Both are now real values; no Sunday on the grid requires interpolation any more. |
| prior's **"08-16 deaths permanently absent"** | declared permanent | **recovered: 2378** | ✗ **Revised away.** A third measured extraction-loss recovery, this one at ≤23 days. Lesson: nothing in this pipeline is permanently lost, which is why the case asymptote rose 0.960 → 0.964. |
| **08-25 deaths** | 2755 (mirror) | **2744** (INSP N°103 preferred) | New `github_parser_conflicts` entry, `parser_preferred_override`. −11 (0.40%); the first documented mirror-vs-authority discrepancy, and it is on deaths. |
| **growth factor `r`** | 0.86/week (90% 0.72–1.02) | **1.04/week** (90% 0.90–1.20) | **Revised away.** Six matched trailing-7-day case ratios average **1.090**; queue inflow ratio **1.194**; Sunday-grid 588/516 = 1.140. Discounted from 1.09 for the 8.5% delay-shortening artefact, shaded up for the delay-insensitive queue signal. |
| prior's **dump due ≈09-10, inside +2** | mass moved from +1 to +2 | **still no dump; 27 dumpless days; ≈09-10 now falls in +1** | Same single 32-day precedent, but the calendar rolled the due date into +1. Mass moves **back** into +1. |
| prior's **booking-date variants** (cases ≈0.03, deaths 0.141) | quoted | **realised 0.002 and 0.144** | ✓ Both inside range; the deaths figure is accurate to 0.004 — the best-calibrated number in six runs. New variant: **0.143** for both metrics (6/7-day partial). |
| prior's **isolation week-mean for w/e 08-30** | 825.25 (4 of 7 days) | **789.86** (all 7) | −4.5%. The prior's residence estimate 11.21 d was therefore biased; the corrected value is **10.716 d**, so the prior's "+14.3% residence rise" was really +8.9%, and its median-5.2-day curve was ~4% too slow. |
| **case delay median** | 5.2 d | **4.7 d** | Residence fell **−9.7%** (10.716 → 9.673 d); clearance **+10.8%**; confirmations **+14.0%**; recovered throughput **+14.6%**. E[d] 6.58 → **6.02 d**. |
| **death delay median** | 7.0 d | **7.6 d** | Death-side residence proxy **+5.8%** (20.48 → 21.67 d); incremental CFR ratio crossed below 1 (1.082 → **0.928**); crude CFR turned negative (**−0.098%/day**); this week's catch-up was **case-only** (+72 cases, −7.5 deaths). E_d 8.29 → **9.12 d**. |
| **case–death curve gap** | 1.8 d | **2.9 d** | Widened on three independent measures (above). Last week I flagged in §6.8 that I was under-following a *narrowing*; the data reversed and now demand a widening. |
| DRC cases `unreported_this_week` | 0.755 | **0.776** | +0.021, decomposing as **+0.054** from losing the 7th cohort day (anchor 09-05 is one day short of week-end 09-06, vs last week's anchor landing exactly on it), **−0.024** curve speed-up, **−0.009** smaller measurement branch (0.10 vs 0.25). The headline rose *despite* a faster pipeline — a pure anchor-position effect. |
| DRC cases `late_report_+1` | 0.500 | **0.585** | Raised sharply: 3-day head lag on a series with **38 consecutive complete daily rows**; three measured extraction-loss recoveries (7 d, 9–16 d, ≤23 d); clearance/throughput both up double digits; and the dump conditional now lands in +1. |
| DRC cases `still_unreported_+4` | 0.041 | **0.038** | Down: 0/6 slot defects (was 3/7), two "lost" values recovered, six weeks with no republication event, pending-outcome share falling for a fifth week. Held up by 27 days of ageing backlog and the 32/56-day-stale queue channels. |
| DRC deaths `unreported_this_week` | 0.834 | **0.871** | +0.037 from the slower death curve (7.0 → 7.6 d) plus the smaller measurement branch; unlike last week the coverage is symmetric (6/7 for both metrics), so the whole cases-deaths gap is now delay-shape. |
| **deaths-minus-cases gap at h0** | 0.079 (mostly coverage) | **0.095 (all delay-shape)** | Widest in any run, and for the first time attributable entirely to the delay difference rather than to asymmetric anchor coverage. |
| DRC deaths `still_unreported_+4` | 0.066 (1.61× cases) | **0.070 (1.84× cases)** | Ratio raised above the 07-22 dump's measured 1.65× because the case-only catch-up, the CFR turn and the divergent residence proxies all widened the gap; capped well below the raw curve implication of 2.17×. |
| DRC true cohort estimate for **w/e 08-30** | 455 cases / 240 deaths | **554 cases / 305 deaths** | A correction to the prior, not a new forecast: the completed week booked **516** cases and **270** deaths, and r rose 0.86 → 1.04. **+22% on cases.** Implied death:case ratio 0.527 → **0.504**. |
| DRC data-quality defect of the week | slot defects on 08-23/27/29/30 plus a junk "39" | **none — 0/6 clean rows** | Defect rate 43% → **0%**. First fully clean cohort week of the outbreak. The remaining data problem is entirely the **3-day head lag**, not parsing. |
| Uganda `late_report_+1` | 0.520 | **0.430** | **Scored as a second consecutive miss** — no refresh landed in 08-31…09-06 either. Freeze now **42 days** (`dashboard_updated_relative`; 07-28 + 42 = forecast_date exactly). Mass moves into +2 (0.290 → **0.320**), +3 (0.105 → **0.145**) and +4 (0.038 → **0.055**). |
| Uganda `unreported_this_week` | 0.988 / 0.991 | **0.990 / 0.992** | Structural: anchor 07-28 now precedes cohort days by **34–40 days** (was 27–33). Still 0/7 days covered, literal floor 1.000; these are the intentionally non-extreme encodings. |
| Uganda `still_unreported_+4` | 0.035 / 0.045 | **0.040 / 0.050** | Nudged up with the longer freeze and a second week without a successor revision; held small because ascertainment quality is well evidenced (176.25 tests/case, 98.34% alerts verified, 98.80% contacts closed). |
| Uganda snapshot | `total_persons_tested` 3525 (revised once) | **still 3525, second week unchanged** | The one measured revision has now gone **14 days** without a successor — the evidence for flattening the profile rather than pulling it forward. |

Newly confirmed rather than changed: INSP's never-revise-down behaviour on *published* confirmed cumulatives (all correction arrives as forward additions); the trickle-between-dumps character of DRC backfill (trickle volume 61.3 → 63.4 → 57.7 → **64.6**/day); `outdated_INSP_reports.csv` unchanged for a **sixth** week; and the value of the isolation stock/throughput ratio as the only available proxy for the delay scale — now demonstrably informative in *both* directions, having correctly flagged a slowdown last week and a speed-up this week.

---

## 8. Self-check

- All 36 fractions ∈ [0, 1]; no value is 0.000 or 1.000 ✓ (min 0.002, max 0.998)
- Coherence, per (country, metric): Σ late(+1…+4) + still(+4) = `unreported_this_week` —
  DRC cases 0.585 + 0.120 + 0.024 + 0.009 = 0.738, + 0.038 = **0.776** ✓;
  DRC deaths 0.478 + 0.231 + 0.068 + 0.024 = 0.801, + 0.070 = **0.871** ✓;
  Uganda cases 0.430 + 0.320 + 0.145 + 0.055 = 0.950, + 0.040 = **0.990** ✓;
  Uganda deaths 0.405 + 0.325 + 0.152 + 0.060 = 0.942, + 0.050 = **0.992** ✓
- `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} late_+j at every k, all four series ✓ (term by term in §3.6, §3.7, §4)
- `still_unreported` non-increasing in k: DRC cases 0.191 ≥ 0.071 ≥ 0.047 ≥ 0.038 ✓; DRC deaths 0.393 ≥ 0.162 ≥ 0.094 ≥ 0.070 ✓; Uganda cases 0.560 ≥ 0.240 ≥ 0.095 ≥ 0.040 ✓; Uganda deaths 0.587 ≥ 0.262 ≥ 0.110 ≥ 0.050 ✓
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` holds in all 36 rows ✓
- Row count: 9 rows per metric (1 + 4 + 4) × 2 metrics = **18 per country** × 2 countries = **36 data rows** + header ✓
- Header exactly `forecast_date,anchor_date,current_week_ending,country,metric,quantity,horizon,horizon_week_ending,median,lo50,hi50,lo90,hi90` ✓; `horizon` = `0` for `unreported_this_week` and `+1`…`+4` otherwise ✓; fractions to 3 dp ✓
- `horizon_week_ending`: 0 → 2026-09-06; +1…+4 → 2026-09-13 / 09-20 / 09-27 / **2026-10-04**, successive Sundays, each verified by day-of-year arithmetic (§2.1) ✓
- Countries never merged; metrics never merged; DRC and Uganda carry their own `anchor_date` (2026-09-05 / 2026-07-28) ✓
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, the three Uganda files, `data/processed/outdated_INSP_reports.csv`, `forecasts/future_underreporting/2026-09-01.csv`, or `reasoning/2026-09-01_future-underreporting.md`. No remembered or external delay distribution was used; F(d) and F_d(d) are constructed in §3.5/§3.7 from in-repo stock/flow, cadence and clearance-rate arithmetic and validated against the in-repo decomposition of the current week's ≈588 bookings ✓
- Source reconciliation declared: on **2026-08-25** the authoritative INSP PDF (N°103) value **2744** is used for deaths in preference to the mirror's 2755 (`parser_preferred_override`); on **2026-08-08** the parser values 4294 / 1960 are used in preference to the mirror's 4209 / 1916 ✓
- Data-quality exclusion declared: the **2026-08-05** row (cases "1", deaths "850", recovered "1", isolation "10") is excluded as arithmetically impossible national cumulatives; the **2026-08-06** row's `national_cumulative_suspected_cases` = 22 is disregarded. Neither affects any figure above. **No slot corrections were required for any cohort-week row this week** — a first ✓
