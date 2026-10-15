# Turning-point / regime-probability forecast — DRC, 2026 Bundibugyo Ebola outbreak

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** 2026-10-06T00:00Z — only in-repo material dated at or before this is used.
**Country in scope:** DRC only (40 rows). No Uganda rows this run.
**Output CSV:** `forecasts/turning_points/2026-10-06.csv` — `Glob forecasts/turning_points/*` returned 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29 only, so **no `_v2` suffix is needed**.
**Prior (in-repo, a prior and not a template):** `forecasts/turning_points/2026-09-29.csv` + `reasoning/2026-09-29_turning-point-forecast.md`.

> ## Headline
>
> **The mid-September decline has stalled, and last week's "steep decline" anchor is downgraded to a *shallow, weakly-established* decline.** Six new DRC days (2026-09-27 → **2026-10-02**) complete a full Sat–Fri week. On a consistent Fri-to-Fri block grid the last four weeks of new confirmed cases read **84.4 → 71.6 → 53.6 → 64.7 per day**: the series-low trough week was followed by a **+20.8 %** rebound. Deaths do the same thing harder: **43.3 → 34.1 → 25.1 → 32.6/day**, a **+29.6 %** rebound. The trailing-7 has risen on **six consecutive days** (54.7 on 09-27 → **64.7** on 10-02) and the last three daily prints — **76, 76, 66** — are the highest three-day run since mid-September.
>
> **The anchor rate therefore moves from r = −0.029/day (Rt proxy 0.66) to r ≈ −0.013/day (Rt proxy ≈ 0.84) on cases**, and from −0.028 to ≈ −0.014/day (Rt-equiv ≈ 0.82) on deaths. All windows of two weeks or longer are still negative on both metrics and the current block still sits **2.25 SD** (cases) / **1.83 SD** (deaths) below the August plateau-block mean, so the step down from August is real and has not been undone — but the *rate* is now shallow enough that `continued_trend` and `plateau` are nearly indistinguishable, and the probability mass is split almost evenly between them.
>
> **Three data-quality defects flagged last run have all resolved cleanly, and they matter.** The GitHub mirror has advanced from 09-21 to **2026-10-02**, so the five PDF-only days 09-22 → 09-26 are now mirror-confirmed **with case and death values unchanged**; the n°132–n°134 grid-parse shift is repaired (recovered 1966/2001/2033 and isolation 893/848/828 replace the impossible 70/56/43 and 453/446/474); and the deleted **09-16 death value is restored (3605)**. The restored effort proxy is decisive: **confirmations per suspect-in-isolation went 0.0778 → 0.0625 → 0.0787**, i.e. the trough week had a depressed yield and the current week's yield is back *above* the level of three weeks ago. Last run's biggest unpriced risk (a halved case-finding effort) is dead, but so is the reading that the mid-September fall was a clean, compounding transmission decline.
>
> **Scoring note:** last week's modal cell (`continued_trend`, 0.55 at +1) is failing for the **second** consecutive round. The realised trailing-7 at 10-02 is 64.7/day, which sits inside last run's pre-committed `plateau` band (52–66) and near its `reacceleration` threshold (66). The repeated error is the same one in both directions: **over-confidence in the persistence of whatever regime I had just labelled, estimated from only two weekly blocks.** I act on it below (§3) by restoring a three-block standard, by never using a two-block fit for the anchor rate, and by raising `any_substantial_change` materially at every horizon.

---

## 1. Sources actually read (in-repo only; no internet; no code executed — all arithmetic by hand)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected deaths / suspects-in-isolation / suspects-under-investigation, daily **2026-05-14 → 2026-10-02** (134 dated rows; **6 new dates** since the prior run: 09-27 → 10-02, plus the restoration of the 09-16 death value and the repair of recovered/isolation on 09-23 → 09-25). Every count in this document is a difference of one of these cumulative columns. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE mirror `latest_date` = **2026-10-02** for cases (8442), deaths (4080), recovered (2213) and isolation (846) — advanced **11 days** since last run, so the whole anchor window is now mirror-sourced. `insp_fallback` for 2026-10-01 carries `"values": {}` (nothing needed, the mirror covers it), `post_url` `…sitrep-n141-mve-bdbv-01-10-2026/`, `report_number` **141**, pdf filename `SitRep_MVEBDB_141_02_10_2026.pdf`. `national_cumulative_suspected_cases` / `…_under_investigation` mirrors **still frozen at 2026-08-04** (270; 13393 — now 59 days stale); suspected deaths still stale at 2026-07-11. |
| `data/processed/outdated_INSP_reports.csv` | **A new fifth entry**: `2026-10-05T00:19:47Z, 2026-10-01_INSP_report.pdf, report 2026-10-01, n°140` superseded by `2026-10-01_n141_INSP_report.pdf`. A retrospective re-issue **inside the anchor week** — the second in three weeks (the 09-22 n°131 supersession is the fourth entry). |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Used **only** as an in-repo calendar cross-check (§2). `dashboard_as_of_text` = "Tuesday, 28 July 2026"; `dashboard_updated_relative` = **"Updated 70 days ago"**. No Uganda rows are produced this run. |
| `data/processed/README_bdbv2026_mobility_data.md` | Read and **not used for any number**. Every mobility layer in the mirror is static or ends before the forecast window (OSRM static 2026-03; cross-border static; IDP ends 2025-12-22; Flowminder April 2026 snapshot; short-trips 2026-04-30 → 06-08). It contributes no temporal signal inside 2026-09-27 → 2026-11-01. Its only relevance here is negative and is recorded as such in §4.7: **there is no in-repo series that would let me see geographic extension into a fresh health zone before it prints nationally.** |
| `reasoning/2026-09-29_turning-point-forecast.md`, `forecasts/turning_points/2026-09-29.csv` | The prior. Used for: the pre-committed +1 operational bands used in the scoring (§3), the prior probability set, the prior-recorded values used in the revision check, the prior's weekday means, the pre-committed leading-indicator triggers, and the 2026-07-22 / 2026-08-09 dump adjustments. |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Still not present** (`Glob data/**/*.csv` returns only the four processed files) — the mirror CSVs are not committed, so file-level provenance comes from the metadata JSON alone. Carried forward as a limitation. |

**Source discipline.** DRC has one authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror and direct SitRep PDF-grid fallbacks. **This run the mirror covers the entire series through the anchor date**, so no PDF-grid value is load-bearing anywhere. **No WHO-weekly aggregate is used**; every weekly number below is a difference of the same daily cumulative column, so no daily/weekly mixing occurs.

**Non-repo inputs, declared.** Two, both qualitative, both population-health level, both flagged where used: (i) a **mean generation interval of ~14 days** for Ebola virus disease, used only to convert a growth rate into an Rt proxy (§4.3, with sensitivity to 12 and 16 days); (ii) the population-health fact that the licensed Ebola vaccine and monoclonals are **Zaire-species-specific and so do not cover Bundibugyo virus**, used only to argue that control must rest on non-pharmaceutical measures and therefore has a characteristically long tail (§4.7). No operational, clinical, laboratory or protocol detail is used or reproduced anywhere in this document.

---

## 2. Frame — anchor, horizons, calendar

**Anchor.** The latest date on or before the 2026-10-06 cutoff on which the DRC series reports a cumulative confirmed case or death count is **2026-10-02**.

> **anchor_date = 2026-10-02; anchor = 8442 cumulative confirmed cases and 4080 cumulative confirmed deaths.**

Both figures are mirror-sourced (`metadata.json` → `latest_date: 2026-10-02`, `latest_value` 8442 / 4080) and reproduced exactly in the combined CSV's final row.

**Right-truncation: 4 days** (10-02 → 10-06), one day worse than last run's 3.

**Calendar verification from in-repo data.** `dashboard_as_of_text` = "Tuesday, 28 July 2026" and `dashboard_updated_relative` = "Updated 70 days ago". 2026-07-28 + 70 = **2026-10-06**, and 70 = 10 × 7, so the in-repo evidence independently confirms **2026-10-06 is a Tuesday**. The first four Sundays strictly after 2026-10-06 are therefore **2026-10-11 / 10-18 / 10-25 / 11-01** — matching the runtime contract. (2026-10-04 is a Sunday but falls before the forecast date and is excluded; it was last run's +1.)

| Horizon | horizon_date | days_from_anchor (from 2026-10-02) |
|---|---|---|
| +1 | 2026-10-11 | 29 Sep…: 10-02 → 10-11 = **9** |
| +2 | 2026-10-18 | **16** |
| +3 | 2026-10-25 | **23** |
| +4 | 2026-11-01 | **30** |

Each horizon is a **point-in-time snapshot**: the regime at `horizon_date` versus the anchor trajectory, not "emerged by then". Non-monotonic probability paths across +1→+4 are therefore permitted; one occurs (`plateau` is flat then falls slightly while `peak_decline` and `reacceleration` rise).

---

## 3. Scoring the prior (2026-09-29; its +1 = 2026-10-04)

The series runs to 10-02, two days short of the prior's +1 horizon date. I score against the completed week ending **2026-10-02**, which is the unit the prior's +1 operational bands were written in (§4.8 of the 2026-09-29 file, bands expressed as trailing-7/day).

| Regime | Prior band at +1 (trailing-7, cases) | Prior prob. | Realised at 10-02? |
|---|---|---|---|
| `continued_trend` (decline persists) | 40–52/day | **0.55 (modal)** | **No.** 64.71/day |
| `plateau` | 52–66/day | 0.24 | **YES.** 64.71/day, near the top of the band |
| `peak_decline` | ≲ 40/day | 0.12 | No |
| `reacceleration` | ≳ 66/day | 0.09 | Not yet — but only 1.3/day short, and the trailing-7 was still rising on the last observed day |

For deaths the prior's anchor rate was −0.028/day, which implies 28.86 × exp(−0.028 × 6) = **24.4/day** at 10-02. Observed: **32.57/day**. Same verdict — the realised death regime is `plateau`-or-above, not `continued_trend`.

**Verdict.** The prior put **0.24** on the outcome that realised and **0.55** on the one that did not. `any_substantial_change` at 0.45 was **too low**: the realised outcome was a substantial change. Two of the prior's own pre-committed triggers fired:

- Indicator #1: *"**50–58/day** ⇒ the deceleration has become an arrest ⇒ move ~0.08–0.10 from `continued_trend` into `plateau`."* The complete week came in at **64.71/day**, i.e. **above** even that arrest band, which under indicator #1's third clause ("above ~66/day ⇒ a genuine reversal ⇒ raise `reacceleration` sharply") is one day's worth short of the reversal trigger.
- Indicator #2: *"Two or more consecutive days ≥ 75 would be the first real evidence for `reacceleration` since mid-September."* **Fired: 09-30 = 76 and 10-01 = 76.**
- Indicator #3: *"If 09-27+ prints [isolation] values back near ~850–900, the 453/446/474 run was a parse artefact ⇒ cut `plateau` by ~0.04."* **Fired in the artefact direction** (the mirror now gives 893/848/828 for 09-23→09-25 and 759–869 for 09-26→10-02), which taken alone argues for *less* `plateau` — but it simultaneously restored the yield proxy, which argues strongly for *more* (§4.5(d)). The second effect dominates.
- Indicator #5: *"If [the pool] resumes growing above ~+0.7 %/day, deaths will be held up mechanically."* Partially fired: the pool grew +2.14 %/week (+0.30 %/day) to a series-high 2149, and resolution fell back to **90.1 %** of incidence from the 102.7 % measured on a 3-day window last run.

**This is the second consecutive round in which my modal `continued_trend` cell failed.** Last run it failed because I under-called a break; this run because I over-called the break's persistence. The common cause is **estimating the anchor rate from two weekly blocks and then treating it as established.**

**What I changed as a result.**

1. **I restored the three-block standard I retired last week, in a stronger form.** The anchor rate is now estimated from **no fewer than three non-overlapping weekly blocks**, and a regime relabel requires **three consecutive same-sign blocks** plus window sign agreement plus an independent corroborator. Last run I replaced that with a "two blocks at cumulative 4 SD" rule; that rule produced exactly the over-call scored above and is **withdrawn**. (Pre-committing this so it can be scored in turn.)
2. **I downgraded the anchor rate from −0.029/day to −0.013/day (cases)** — not by chasing the latest week, but by using the longest defensible window. See §4.2: the three-week endpoint fit, the four-block fit, the two-week-vs-prior-two-week ratio and a trough-excluded three-point fit all land between −0.012 and −0.020; last run's −0.029 came from a two-block fit that is no longer supportable.
3. **I raised `any_substantial_change` at every horizon and cut the modal cell below 0.42 everywhere.** When the anchor rate is shallow and weakly established, `continued_trend` cannot carry 0.55. Cases: 0.45/0.51/0.56/0.59 → **0.59/0.63/0.66/0.68**.
4. **I split the mass between `continued_trend` and `plateau` almost evenly, with `plateau` overtaking from +3.** Under r ≈ −0.013/day these two cells are separated by about 0.007/day, which is well inside one week's reporting noise.
5. **I re-weighted `reacceleration` upward** (cases 0.09→0.12 average, deaths 0.10→0.13) because the live momentum is upward, two ≥75 days printed, and the only monitoring column that would reveal a backlog release is 59 days stale.

---

## 4. Dynamics read, with arithmetic

All numbers are differences of cumulative columns in `data/processed/DRC_numerical_data_daily.csv`.

### 4.1 Daily increments, 2026-09-20 → 2026-10-02

Weekday assignment follows §2 (2026-10-06 is a Tuesday ⇒ 10-02 Fri, 09-26 Sat, 09-20 Sun).

**Confirmed cases** (7733 on 09-20 back to 7672 on 09-19; 7672 → 8442, Σ = 770 over 14 days ✓):

| Sun 09-20 | Mon 09-21 | Tue 09-22 | Wed 09-23 | Thu 09-24 | Fri 09-25 | Sat 09-26 |
|---|---|---|---|---|---|---|
| 61 | 40 | 47 | 70 | 56 | 43 | 78 |

| Sun 09-27 | Mon 09-28 | Tue 09-29 | Wed 09-30 | Thu 10-01 | Fri 10-02 |
|---|---|---|---|---|---|
| **49** | **55** | **53** | **76** | **76** | **66** |

Check: 61+40+47+70+56+43+78 = 395; 49+55+53+76+76+66 = 375; 395 + 375 = 770 = 8442 − 7672 ✓

**Confirmed deaths** (3699 → 4080, Σ = 381 over 14 days ✓): 33, 27, 20, 20, 34, 19, 49 | **23, 30, 28, 36, 24, 38**.
Check: 33+27+20+20+34+19+49 = 202; 23+30+28+36+24+38 = 179; 202+179 = 381 ✓
The 09-16 death value is **restored** (3605), so 09-16 (+28) and 09-17 (+34) are now separate days; last run 09-17 had to span two days. No gap remains anywhere in the death series from 09-12 to 10-02.

**Dump check: negative, on both metrics.** Largest new case increment **76** (09-30, 10-01); largest new death increment **38** (10-02). The two documented catch-up dumps were **+369 cases / +236 deaths (2026-07-22)** and **+172 cases (2026-08-09)**. Nothing in the new block is remotely of that order; equally, no suppressed near-zero day. The rebound is a normal-band rebound, not a reconciliation event. For scale, the series has printed 99 (09-09), 94 (09-03) and 87 (09-14) as ordinary days, so 76 is unremarkable in level — it is only notable as a *change* relative to the trough week.

**Weekday decomposition** against the three-week weekday means for 09-06 → 09-26 (21 days, Σ = 8067 − 6604 = 1463 ✓, mean 69.67/day):

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| 3-week mean | 67.0 | 66.0 | 64.0 | 80.0 | 67.3 | 69.0 | 74.3 |
| Week to 09-25 (Sun–Fri) | 61 (−9 %) | 40 (−39 %) | 47 (−27 %) | 70 (−13 %) | 56 (−17 %) | 43 (−38 %) | — |
| Week to 10-02 (Sun–Fri) | 49 (−27 %) | 55 (−17 %) | 53 (−17 %) | **76 (−5 %)** | **76 (+13 %)** | 66 (−4 %) | — |

Weekday-matched Sun–Fri totals against the baseline sum of 413.3: week to 09-18 = 414 (**+0.2 %**); week to 09-25 = 317 (**−23.3 %**); week to 10-02 = 375 (**−9.3 %**). The three-week baseline itself contains the declining weeks, so these are conservative. **The rebound is concentrated in Wed/Thu/Fri (76, 76, 66) while Sun/Mon/Tue stayed at trough levels (49, 55, 53).** That is the single most important micro-structure in this run: the week is a half-rebound, not a full one.

### 4.2 Non-overlapping 7-day blocks — the artefact-free spine

The anchor is a Friday, so the block grid runs **Fri-to-Fri**. (Last run's grid was Sat-to-Sat; I note below that the grid choice materially changes the apparent August noise, which is itself a finding.)

**Confirmed cases**, cumulative endpoints 08-07 = 4209, 08-14 = 4843, 08-21 = 5458, 08-28 = 5945, 09-04 = 6522, 09-11 = 7113, 09-18 = 7614, 09-25 = 7989, 10-02 = 8442:

| Block | Arithmetic | per day |
|---|---|---|
| 08-07 → 08-14 | 4843 − 4209 = 634 | 90.57 |
| 08-14 → 08-21 | 5458 − 4843 = 615 | 87.86 |
| 08-21 → 08-28 | 5945 − 5458 = 487 | 69.57 ← a one-week August dip |
| 08-28 → 09-04 | 6522 − 5945 = 577 | 82.43 ← and its rebound |
| 09-04 → 09-11 | 7113 − 6522 = 591 | 84.43 |
| 09-11 → 09-18 | 7614 − 7113 = 501 | 71.57 |
| **09-18 → 09-25** | **7989 − 7614 = 375** | **53.57 ← series-low block** |
| **09-25 → 10-02** | **8442 − 7989 = 453** | **64.71 ← +20.8 % rebound** |

Week-over-week log-ratios: −0.0304, −0.2340, +0.1697, +0.0240, −0.1653, **−0.2896, +0.1889**.
As daily r: −0.00434, −0.03343, +0.02424, +0.00343, −0.02361, **−0.04137, +0.02699**.

**Confirmed deaths**, endpoints 1916, 2272, 2606, 2862, 3134, 3437, 3676, 3852, 4080:

| Block | Arithmetic | per day |
|---|---|---|
| 08-07 → 08-14 | 356 | 50.86 |
| 08-14 → 08-21 | 334 | 47.71 |
| 08-21 → 08-28 | 256 | 36.57 |
| 08-28 → 09-04 | 272 | 38.86 |
| 09-04 → 09-11 | 303 | 43.29 |
| 09-11 → 09-18 | 239 | 34.14 |
| **09-18 → 09-25** | **176** | **25.14 ← series-low block** |
| **09-25 → 10-02** | **228** | **32.57 ← +29.6 % rebound** |

**The noise yardstick, recomputed on this grid.** Plateau-era blocks (the five ending 08-14 → 09-11):
*Cases:* mean = 414.86/5 = **82.97/day**; deviations +7.60, +4.89, −13.40, −0.54, +1.46; Σd² = 57.76+23.91+179.56+0.29+2.13 = 263.65; SD = √(263.65/4) = **8.12/day, CV 9.8 %**.
*Deaths:* mean = 217.29/5 = **43.46/day**; deviations +7.40, +4.25, −6.89, −4.60, −0.17; Σd² = 54.76+18.06+47.47+21.16+0.03 = 141.48; SD = √(141.48/4) = **5.95/day, CV 13.7 %**.

> **This is higher than last run's Sat-to-Sat figures (6.24 and 5.24/day) purely because of the grid offset** — the 08-21 → 08-28 dip (69.57) is invisible on a Sat-to-Sat grid. That is itself evidence: **a single-week 16 % dip followed by an 18 % rebound already happened once in this series, inside the August plateau, with no change in the underlying regime.** It is the closest in-repo analogue to what the 09-25/10-02 pair just did, and it is the strongest single argument for not over-reading the trough.

Against the Fri-grid yardstick:
- Trough block (53.57) was 82.97 − 53.57 = 29.40/day below the August mean = **3.62 SD**.
- Current block (64.71) is 82.97 − 64.71 = 18.26/day below = **2.25 SD**.
- Deaths: trough block 18.32 below = **3.08 SD**; current block 10.89 below = **1.83 SD**.

**So the step down from August survives — the current block is still 2.25 SD (cases) / 1.83 SD (deaths) below the plateau mean — but half of the trough's displacement has been given back in one week.**

**Anchor-rate estimation (the thing I got wrong last run).** Four estimators, all on ≥3 weeks:

| Estimator | Cases | Deaths |
|---|---|---|
| 2-week block vs prior 2-week block: cases ln[(8442−7614)/14 ÷ (7614−6522)/14]/14 = ln(59.143/78.000)/14 = −0.27676/14 | **−0.01977** | ln(28.857/38.714)/14 = −0.29397/14 = **−0.02100** |
| 4-block log-linear fit (t = 0…3, t̄ = 1.5, Σ(t−t̄)² = 5). Cases ln y = 4.435938, 4.270676, 3.980990, 4.169916; Σ(t−t̄)·ln y = −6.653907 − 2.135338 + 1.990495 + 6.254874 = −0.543876; slope = −0.108775/wk | **−0.01554** | ln y = 3.767921, 3.530470, 3.224460, 3.483392; Σ(t−t̄)·ln y = −5.651882 − 1.765235 + 1.612230 + 5.225088 = −0.579799; slope = −0.115960/wk → **−0.01657** |
| 3-week endpoint ratio: cases ln(453/591)/21 = ln(0.766497)/21 = −0.265924/21 | **−0.01266** | ln(228/303)/21 = ln(0.752475)/21 = −0.284387/21 = **−0.01354** |
| Trough-excluded 3-point fit (t = 0, 1, 3 weeks on 84.43, 71.57, 64.71; t̄ = 1.3333, Σ(t−t̄)² = 4.6667; Σ(t−t̄)(ln y − ln ȳ) = −0.191653 + 0.007173 − 0.203701 = −0.388181; slope = −0.083182/wk) | **−0.01188** | — |
| *(For reference only — the estimator I am now banning)* 3-block fit on 71.57, 53.57, 64.71: Σ(t−t̄)·ln y = −4.270676 + 4.169916 = −0.100760; slope = −0.050380/wk | −0.00720 | −0.00336 |
| *(Momentum, for reference)* last week alone: cases ln(453/375)/7 | **+0.02699** | ln(228/176)/7 = **+0.03698** |

> **Adopted anchor rate: cases r = −0.013/day; deaths r = −0.014/day.** These are the medians of the four ≥3-week estimators. The honest uncertainty band is **−0.020 to −0.007/day** on cases and **−0.021 to −0.003/day** on deaths — i.e. *the anchor rate is not distinguishable from zero at the low end*, which is precisely why `plateau` is so large this run.

**Overlapping-window momentum, reported with its caveat.** Log-linear fit on the seven trailing-7 points 09-26 → 10-02 (t = 0…6, t̄ = 3, Σ(t−t̄)² = 28): cases Σ(t−t̄)·ln y = −24.14373 + 24.81593 = +0.672203 ⇒ slope **r = +0.02401/day**; deaths Σ(t−t̄)·ln y = −20.03734 + 20.68627 = +0.648932 ⇒ **r = +0.02318/day**. These windows overlap and are strongly autocorrelated — this is a restatement of the week-over-week rebound, not independent evidence — but it confirms the rebound is a **monotone six-day climb**, not one spiky day.

**None of the windows above spans the 2026-07-22 dump**, so no dump excess adjustment (−276 cases, −191 deaths) is needed in any figure here. That adjustment is retained for any future window that spans it.

### 4.3 Growth rates, doubling/halving, Rt proxy

I convert a growth rate r to an Rt proxy with the exponential approximation **Rt ≈ exp(r · Tg)**, taking **Tg = 14 days** as the mean generation interval for Ebola virus disease. This is general epidemiological knowledge, **not** an in-repo figure, and is the single most load-bearing external assumption here, so the sensitivity band is given. A shorter Tg pushes Rt toward 1, a longer Tg away from it, so the assumption does not manufacture the sub-1 conclusion.

| Metric / window | Arithmetic | r /day | Halving | Rt (Tg = 14) | (Tg = 12 / 16) |
|---|---|---|---|---|---|
| Cases, 1-week | ln(453/375)/7 = +0.18893/7 | **+0.02699** | doubling 25.7 d | **1.46** | 1.38 / 1.54 |
| Cases, 2-week | ln(59.143/78.000)/14 | **−0.01977** | 35.1 d | **0.76** | 0.79 / 0.73 |
| Cases, 3-week | (8442−7113)/21 = 63.29 vs (7113−5458)/21 = 78.81; ln(0.80307)/21 = −0.21934/21 | **−0.01044** | 66.4 d | **0.86** | 0.88 / 0.85 |
| Cases, 4-week | (8442−6522)/28 = 68.57 vs (6522−4209)/28 = 82.61; ln(0.82998)/28 = −0.18634/28 | **−0.00666** | 104.1 d | **0.91** | 0.92 / 0.90 |
| **Cases, adopted anchor** | median of §4.2 ≥3-week estimators | **−0.013** | **53.3 d** | **0.834** | **0.856 / 0.812** |
| Deaths, 1-week | ln(228/176)/7 = +0.25884/7 | **+0.03698** | doubling 18.7 d | **1.68** | 1.56 / 1.80 |
| Deaths, 2-week | ln(28.857/38.714)/14 | **−0.02100** | 33.0 d | **0.75** | 0.78 / 0.71 |
| Deaths, 3-week | (4080−3437)/21 = 30.62 vs (3437−2606)/21 = 39.57; ln(0.77378)/21 = −0.25650/21 | **−0.01221** | 56.7 d | **0.84** | 0.86 / 0.82 |
| Deaths, 4-week | (4080−3134)/28 = 33.79 vs (3134−1916)/28 = 43.50; ln(0.77669)/28 = −0.25275/28 | **−0.00903** | 76.8 d | **0.88** | 0.90 / 0.87 |
| **Deaths, adopted anchor** | median of §4.2 ≥3-week estimators | **−0.014** | **49.5 d** | **0.822** | **0.845 / 0.799** |

**The structural change versus last run.** Last run every window at every length was negative on both metrics, which was the basis of the "decline confirmed" call. **This run the 1-week window is strongly positive on both metrics (+0.027 and +0.037/day) while all windows of ≥2 weeks remain negative.** That is sign disagreement again, in the opposite direction from three runs ago. Under my restored standard (§3.1) sign disagreement blocks a relabel in either direction: I do **not** relabel the anchor to "plateau" or "reacceleration" on one week, exactly as I should not have relabelled to "steep decline" on two.

### 4.4 Trailing-7 trajectory — the six-day climb

Trailing-7 daily confirmed cases, value(d) − value(d−7), ÷ 7:

| Ending | Arithmetic | per day |
|---|---|---|
| 09-11 | 7113 − 6522 = 591 | 84.43 ← phase shoulder |
| 09-18 | 7614 − 7113 = 501 | 71.57 |
| 09-25 | 7989 − 7614 = 375 | **53.57 ← series low** |
| 09-26 | 8067 − 7672 = 395 | 56.43 |
| 09-27 | 8116 − 7733 = 383 | 54.71 |
| 09-28 | 8171 − 7773 = 398 | 56.86 |
| 09-29 | 8224 − 7820 = 404 | 57.71 |
| 09-30 | 8300 − 7890 = 410 | 58.57 |
| 10-01 | 8376 − 7946 = 430 | 61.43 |
| **10-02** | **8442 − 7989 = 453** | **64.71 ← anchor** |

Trailing-7 confirmed deaths: 43.29 (09-11), 34.14 (09-18), **25.14 (09-25)**, 28.86, 27.43, 27.86, 29.00, 31.29, 29.86, **32.57 (10-02)**.

Six consecutive rises on cases from the 09-27 local low (54.71 → 64.71, **+18.3 %**), and the same shape on deaths (27.43 → 32.57, **+18.7 %**). Trough-to-anchor on the block measure: cases +20.8 %, deaths +29.6 %.

**Case-to-death lag.** Both trailing-7 series bottom on **2026-09-25** and both rise monotonically thereafter — a **zero-day** measured lag, unchanged in character from last run's 0–3 days and consistent with an apparent CFR near 48 %, where a large share of confirmations occur close to death. **Consequence: the death series carries essentially no independent forward information about transmission beyond what the case series already shows.** It is treated as a correlated, noisier replicate (its block CV is 13.7 % vs 9.8 %), not as a leading or lagging indicator, and its probabilities are set from its own series with that noise premium (§4.9).

### 4.5 Corroborating series — the artefact battery

**(a) Report-number continuity — passes.** n°135 = 09-26 (established last run); the metadata's `insp_fallback` names **n°141** for the 10-01/10-02 report. Seven report numbers (135…141) for the seven days 09-26 → 10-02 — **gapless**. There is a one-day labelling ambiguity (the post is `…-01-10-2026/` while the PDF filename is `…141_02_10_2026.pdf`, and the superseded n°140 is also dated 10-01), but no number is missing and no data value depends on the resolution, because the mirror supplies both days. The 2026-08-11 false turn was falsified by reporting gaps; there are none here.

**(b) Revision check — passes, and this is the key provenance result of the run.** Last run, the five days 09-22 → 09-26 were PDF-grid parses with no mirror coverage, flagged as "where the anchor is most likely to move". The mirror has now advanced to 10-02 and **every case and death value for 09-19 → 09-26 is identical to what the prior run recorded** (7672/3699, 7733/3732, 7773/3759, 7820/3779, 7890/3799, 7946/3833, 7989/3852, 8067/3901). **The trough is therefore not a parsing artefact: the reported case series genuinely dipped to 53.57/day.** What *was* wrong — and is now repaired — is the `recovered` slot (70/56/43 → **1966/2001/2033**) and the `isolation` slot (453/446/474 → **893/848/828**) on 09-23 → 09-25, plus the withdrawn 09-16 death value (now restored to **3605**).

**(c) Recoveries — ambiguous this run, and I downgrade the test.** Recovered endpoints 1692 (09-11), 1864 (09-18), 2033 (09-25), 2213 (10-02):
- 09-11 → 09-18: 172/7 = **24.57/day**
- 09-18 → 09-25: 169/7 = **24.14/day**
- 09-25 → 10-02: 180/7 = **25.71/day**

Recoveries are **flat to within ±3 %** across all three weeks, while confirmations went 71.57 → 53.57 → 64.71 (−25 %, +21 %). Last run I read the flatness as proof that the fall was not a general SitRep slowdown. That inference still holds. **But the symmetric inference also holds: the rebound is confirmation-specific too, and recoveries are not a fast indicator** — they reflect confirmations from roughly 2–3 weeks earlier (late August, when incidence ran ~80/day), so their flatness over this window is what one would expect under *any* of the competing hypotheses. **I therefore stop treating flat recoveries as evidence for a genuine decline.** This is a correction of a over-strong claim in the prior document.

**(d) Yield per suspect-in-isolation — restored, and it is now the decisive test.** Full 7-day means of `national_suspected_cases_in_isolation`, all mirror-sourced:

| Week | Daily values | Mean stock | Confirmations/day | Yield |
|---|---|---|---|---|
| 09-12 → 09-18 | 923, 905, 938, 930, 905, 930, 909 (Σ 6440) | **920.0** | 71.57 | **0.0778** |
| 09-19 → 09-25 | 886, 821, 839, 885, 893, 848, 828 (Σ 6000) | **857.1** | 53.57 | **0.0625** |
| 09-26 → 10-02 | 773, 817, 759, 851, 842, 869, 846 (Σ 5757) | **822.4** | 64.71 | **0.0787** |

**The yield fell 19.7 % in the trough week and has fully recovered to 0.0787 — marginally above the 0.0778 of three weeks ago — on a stock 10.6 % smaller.** Two readings, and the honest answer is that I cannot separate them: either (i) the trough week was a throughput/ascertainment dip in which suspects were not being resolved into confirmations at the usual rate, and the rebound week simply restored normal throughput; or (ii) true incidence dipped and rebounded. Reading (i) is supported by the fact that the trough week coincides with documented reporting turbulence — the 09-22 report n°131 was superseded and re-issued (entry 4 of `outdated_INSP_reports.csv`, moved 2026-09-26) and the SitRep grid layout demonstrably changed at n°132 (09-23), corrupting two columns. Either way, **the yield evidence does not support a compounding transmission decline**, and that is the main reason the anchor rate is halved this run.

**The one clean monotone signal in the whole dataset is the isolation stock itself: 920.0 → 857.1 → 822.4, falling every week with no rebound.** ln(822.4/920.0)/14 = ln(0.893913)/14 = −0.112132/14 = **r = −0.00801/day**. The stock of suspects awaiting resolution is shrinking at about 0.8 %/day. That is a genuine, non-rebounding downward signal — and it sits almost exactly on my `continued_trend`/`plateau` boundary (−0.007/day), which is a further reason those two cells get near-equal mass.

**(e) Apparent CFR — passes; no backfill in either direction.** 3437/7113 = **48.320 %** (09-11) → 3676/7614 = **48.280 %** (09-18) → 3852/7989 = **48.217 %** (09-25) → 4080/8442 = **48.329 %** (10-02). Net over 14 days from 09-18: **+0.049 pt = +0.0035 pt/day**, against **+0.127 pt/day** during the documented mid-August backfill wave. Cases and deaths fell and rose in near-exact proportion (−25.1 %/−26.4 % then +20.8 %/+29.6 %), so neither series is being distorted relative to the other and both can be read at face value.

**(f) The unresolved pool — the pre-committed death indicator, now pointing up.** Pool = confirmed cases − confirmed deaths − recovered:

| Date | Arithmetic | Pool | Weekly growth |
|---|---|---|---|
| 09-11 | 7113 − 3437 − 1692 | 1984 | — |
| 09-18 | 7614 − 3676 − 1864 | 2074 | +4.54 % |
| 09-25 | 7989 − 3852 − 2033 | 2104 | +1.45 % |
| **10-02** | **8442 − 4080 − 2213** | **2149 ← series high** | **+2.14 %** |

ln(2149/2104)/7 = 0.021162/7 = **+0.00302/day (+0.30 %/day)**. Resolution vs incidence over the last week: deaths +228, recoveries +180 ⇒ **408 resolutions = 58.29/day** against incidence **64.71/day** ⇒ **90.1 %**. Over the last two weeks: 753 resolutions against 828 incidence = **90.9 %**. (Prior weeks: 82.0 % then 92.0 %.) **Last run's "102.7 %, the epidemic is draining faster than it is fed" was computed on a 3-day window and did not survive contact with a full week** — another instance of the short-window error, and I record it.

Implied mean residence = 2149/58.29 = **36.9 days**. At the 48.33 % apparent CFR the pool commits roughly 0.4833 × 2149 ≈ **1,040 further deaths**. For scale, a death curve running from 32.57/day at r = −0.014/day yields 32.571 × (1 − e^(−0.42))/0.014 = 32.571 × 24.50 ≈ **798 deaths** over the next 30 days — comfortably inside the committed 1,040. **The pool does not push deaths up; it puts a firm floor under them and makes a death collapse within the window essentially impossible.** This is the specific arithmetic behind a high death `plateau` and a death `peak_decline` set below the case value.

**(g) Investigation volume — still dark.** `national_suspected_cases_under_investigation` frozen at **13393 (2026-08-04)**, now **59 days stale**; the last value anywhere is 14673 (08-05). A ~14,700-deep backlog of investigations remains nominally available for conversion into confirmations — a live `reacceleration` artefact channel I cannot monitor. `national_cumulative_suspected_cases` (frozen 08-04, and non-monotone despite its name) and `national_cumulative_suspected_deaths` (stale 2026-07-11) remain unusable.

### 4.6 Data-quality state this run

**Resolved since last run (all three defects I flagged):**
1. The n°132–n°134 **grid-parse shift** is repaired by the mirror: `recovered` 09-23/24/25 now 1966/2001/2033 (was 70/56/43, which were the daily new-case figures) and `isolation` now 893/848/828 (was 453/446/474). **The effort proxy is fully restored** and the "case-finding effort halved" risk — last run's largest unpriced risk — is dead.
2. The **09-16 death deletion** is reversed (3605 restored).
3. The **09-22 n°131 supersession** changed no case or death value (§4.5(b)).

**New this run:**
4. **A second retrospective re-issue inside the anchor week.** `outdated_INSP_reports.csv` gained `2026-10-01_INSP_report.pdf` (n°140, moved 2026-10-05) superseded by `2026-10-01_n141_INSP_report.pdf`. The mirror supplies 10-01 and 10-02 independently, so no anchor value rests on the superseded file — but **two re-issues in three weeks says the recent window is not settled**, and the 10-01 print (76) is one of the two highest days in the rebound. If the re-issue moved that value, the rebound would shrink. I cannot check this in-repo; it is priced into the `plateau`/`continued_trend` split rather than into `reacceleration`.
5. **The 10-01/10-02 report-date labelling ambiguity** (post `…01-10-2026`, PDF `…141_02_10_2026`). No data consequence; flagged.

Carried forward unchanged: 2026-08-06 corrupt as originally parsed (mirror value 4120 used); 2026-08-05 carries only investigations = 14673; 08-12/08-13/08-14 had deaths in the recovered slot and the CSV carries repaired values; the **2026-07-22 dump** (+369 / +236) is excess-adjusted (−276 / −191) in any window that spans it — none used here does.

### 4.7 Confounder assessment — what is the curve actually doing?

**Evidence that a genuine, shallow decline is still running:**
1. **All windows ≥ 2 weeks are negative on both metrics** (cases −0.0198, −0.0104, −0.0067; deaths −0.0210, −0.0122, −0.0090).
2. **Level:** the current block is **2.25 SD** (cases) / **1.83 SD** (deaths) below the August plateau-block mean, on a yardstick computed from the five pre-break blocks.
3. **The suspect-in-isolation stock has fallen monotonically for two weeks** (920.0 → 857.1 → 822.4, r = −0.0080/day) with **no rebound** — the only clean monotone signal in the data (§4.5(d)).
4. **Rt proxy 0.83–0.84** at the adopted anchor rate, sub-1 across Tg = 12–16 days.
5. **Epidemiologically timely.** Month five; **8,442** confirmed cases; a peak block of 90.6/day in mid-August; four and a half months of accumulated response and real susceptible depletion in the index zones.
6. **CFR flat (+0.0035 pt/day)** ⇒ neither metric is being distorted relative to the other.
7. **No dump** (max +76 cases, +38 deaths vs precedents +369/+236).
8. **Report numbering gapless** n°135 → n°141 across the rebound week.

**Evidence that the decline has stalled, or was overstated:**
9. **The rebound itself:** +20.8 % cases, +29.6 % deaths week-over-week; trailing-7 up on six consecutive days; the last three daily prints (76, 76, 66) are the highest three-day run since 09-09–09-11.
10. **The yield test has gone neutral-to-negative.** Confirmations per suspect-in-isolation are back above their pre-trough level (0.0787 vs 0.0778) on a 10.6 % smaller stock. A compounding transmission decline should show a *falling* yield; it is not falling.
11. **A direct in-series precedent for a one-week dip-and-rebound with no regime change**: 08-21 → 08-28 printed 69.57/day (−21 % on the prior block) and 08-28 → 09-04 rebounded to 82.43 (+18 %), entirely inside the August plateau. The Fri-grid block CV is **9.8 %**, so a ±20 % week is a ~2 SD excursion that this series produces roughly once every six weeks.
12. **The trough week coincided with documented reporting turbulence** — a superseded 09-22 report and a grid-layout change at n°132 that corrupted two columns — which is a mechanism by which the trough could be partly artefactual even though the *case counts themselves* were not revised.
13. **The unresolved pool is at a series high (2149) and growing (+0.30 %/day), with resolution at only 90.1 % of incidence.** The epidemic is still being fed faster than it drains.
14. **Last run's two strongest corroborators have weakened**: flat recoveries are now recognised as uninformative at this lag (§4.5(c)), and "resolution > 100 % of incidence" was a 3-day artefact.
15. **The 3-block fit is only −0.0072/day (cases) and −0.0034/day (deaths)** — statistically indistinguishable from flat.
16. **Two retrospective re-issues in three weeks**, one of them covering 10-01, one of the two highest days of the rebound.
17. **Anchor is 4 days stale**, so the +1 horizon is 9 days of pure forecast.
18. **No onset-date curve, no geographic granularity, no tests-performed series, no positivity series, and no usable in-repo mobility signal inside the window** (§1). Extension into a fresh health zone is invisible in a national-only series until it prints; onset curves typically turn 1–2 weeks before reporting curves, so the reported curve may be lagging the truth in either direction.

**Intervention effects supportable within the window.** There is **no in-repo series for any intervention** — no vaccination, treatment, bed-capacity, burial or contact-tracing counts appear anywhere under `data/processed/`. The only quantitative proxy for response effort is `national_suspected_cases_in_isolation`, restored this run, and it shows effort gently contracting (−0.8 %/day). At the population-health level, the licensed Ebola vaccine and monoclonals are Zaire-species-specific and therefore do not cover Bundibugyo virus (declared non-repo qualitative input, §1), so **no pharmaceutical intervention effect is supported by the evidence within the forecast window**. Control must rest on non-pharmaceutical measures — case-finding, isolation, contact tracing and safer burial practice — combined with susceptible depletion in the index zones. That matters for the *shape*: outbreaks brought down this way characteristically settle onto a long, lumpy tail of hard-to-reach chains rather than collapsing, and they produce exactly the kind of multi-week plateau-with-wobbles the series is now showing. **This is the principal structural argument for the large `plateau` mass.**

**Resolution.** P(the mid-September step down from ~83/day to ~60/day reflects a genuine fall in transmission) ≈ **0.85**, unchanged — the level has not been given back and the isolation stock corroborates. But **P(a decline of the September magnitude, r ≈ −0.029/day, is still running) has collapsed from ~0.65 to ~0.15**. The live question is now whether the curve is on a shallow −0.013/day glide or has flattened at ~60–65/day, and the evidence genuinely does not separate those two.

### 4.8 Framing — what "now" is, and what therefore counts as a change

> **Anchor regime (cases) = SHALLOW, WEAKLY-ESTABLISHED DECLINE.** Trailing-7 **64.71/day at 2026-10-02**; Fri-grid blocks **84.4 → 71.6 → 53.6 → 64.7**; adopted r = **−0.013/day** (defensible range −0.020 to −0.007); Rt proxy **0.83** (Tg = 14 d; 0.81–0.86 over Tg = 12–16); halving **53 days**; **2.25 SD** below the August plateau-block mean; all ≥2-week windows negative but the **1-week window +0.027/day**.
>
> **Anchor regime (deaths) = SHALLOW, WEAKLY-ESTABLISHED DECLINE.** Trailing-7 **32.57/day**; blocks **43.3 → 34.1 → 25.1 → 32.6**; adopted r = **−0.014/day** (range −0.021 to −0.003); Rt-equiv **0.82**; halving 50 days; **1.83 SD** below the August mean; 1-week window **+0.037/day**. Unresolved pool **2,149 and growing**, committing ~1,040 further deaths. Measured case-to-death lag **0 days** (both trailing-7 series bottom on 09-25).

Regimes are scored as the **net change in the trailing-7 from the anchor to the horizon endpoint**, expressed as an average daily rate r̄ = ln(y_horizon / y_anchor) / days_from_anchor. Boundaries, fixed in r̄ and chosen for epidemiological interpretability:

| Regime | Operational definition | r̄ boundary |
|---|---|---|
| `peak_decline` | a **clear peak followed by sustained decline** that is a *change* on an already-declining anchor: the fall must steepen to at least the mid-September break rate | r̄ < **−0.028**/day (cases), **−0.030**/day (deaths) |
| `continued_trend` | the current **shallow decline persists**, at roughly the adopted rate or a modestly faster/slower version | −0.028 ≤ r̄ < **−0.006** (cases); −0.030 ≤ r̄ < **−0.007** (deaths) |
| `plateau` | the decline **substantially stops**; incidence has levelled off relative to now. Also the net home of any path that dips and rebounds, or rises and falls back | −0.006 ≤ r̄ ≤ threshold below (cases); −0.007 ≤ r̄ ≤ threshold (deaths) |
| `reacceleration` | the curve turns back up far enough to re-enter the **lower edge of the August plateau band** (cases ~70–91/day; deaths ~37–51/day) and is rising there | cases r̄ > +0.0179 (+1), +0.0117 (+2), +0.0092 (+3), +0.0079 (+4); deaths r̄ > +0.0200, +0.0128, +0.0100, +0.0085 |

Level equivalents (trailing-7/day at the horizon; anchors 64.71 and 32.57):

| Cases | peak_decline | continued_trend | plateau | reacceleration |
|---|---|---|---|---|
| **+1** 2026-10-11 (9 d) | < **50** | 50 – **61** | 61 – **76** | > 76 |
| **+2** 2026-10-18 (16 d) | < **41** | 41 – **59** | 59 – **78** | > 78 |
| **+3** 2026-10-25 (23 d) | < **34** | 34 – **56** | 56 – **80** | > 80 |
| **+4** 2026-11-01 (30 d) | < **28** | 28 – **54** | 54 – **82** | > 82 |

| Deaths | peak_decline | continued_trend | plateau | reacceleration |
|---|---|---|---|---|
| **+1** (9 d) | < **24.9** | 24.9 – **30.6** | 30.6 – **39** | > 39 |
| **+2** (16 d) | < **20.2** | 20.2 – **29.1** | 29.1 – **40** | > 40 |
| **+3** (23 d) | < **16.3** | 16.3 – **27.7** | 27.7 – **41** | > 41 |
| **+4** (30 d) | < **13.2** | 13.2 – **26.4** | 26.4 – **42** | > 42 |

(Worked example of one boundary: cases +1 `continued_trend`/`plateau` = 64.71 × e^(−0.006 × 9) = 64.71 × e^(−0.054) = 64.71 × 0.94743 = **61.3**. Cases +1 `reacceleration` = 76 ⇒ r̄ = ln(76/64.71)/9 = 0.160812/9 = **+0.01787**.)

**Two stated sensitivities, not buried.**
- **`continued_trend` and `plateau` are separated by only 0.007/day of growth rate**, i.e. about 6 % over the +1 window. Weekly reporting noise in this series has a log SD of **0.19** on the week-over-week ratio (computed below), which is three times that. **Their sum — P(no substantial up- or down-shift) = 0.78 / 0.74 / 0.70 / 0.67 on cases and 0.78 / 0.74 / 0.70 / 0.67 on deaths — is far more robust than either cell alone.**
- **The robust directional quantity is P(decline still running at the endpoint) = `continued_trend` + `peak_decline` = 0.54 / 0.52 / 0.51 / 0.50 on cases and 0.51 / 0.49 / 0.48 / 0.47 on deaths.** Last run that quantity was 0.67 / 0.63 / 0.59 / 0.57 (cases). **The ~0.12 drop is the real content of this update**, and it is not a definitional artefact: the anchor label did not change category this time.

### 4.9 Noise model and the resulting numbers

**The noise scale, measured.** Week-over-week log-ratios of the eight Fri-grid case blocks: −0.0304, −0.2340, +0.1697, +0.0240, −0.1653, −0.2896, +0.1889. Mean = −0.33631/7 = **−0.04804/week**. Deviations +0.01767, −0.18558, +0.21770, +0.07201, −0.11722, −0.24158, +0.23697; Σd² = 0.000312 + 0.034440 + 0.047393 + 0.005185 + 0.013741 + 0.058361 + 0.056155 = 0.215587; SD = √(0.215587/6) = **0.1896 per week-ratio**. If this is first-differenced level noise, the implied level noise is 0.1896/√2 = **σ_L ≈ 0.134 in logs (±13.4 % on any single weekly print)**.
Same computation for deaths: ratios −0.06377, −0.26597, +0.06064, +0.10795, −0.23727, −0.30597, +0.25884; mean −0.44555/7 = −0.06365; Σd² = 0.000000 + 0.040934 + 0.015447 + 0.029447 + 0.030144 + 0.058718 + 0.104001 = 0.278691; SD = √(0.278691/6) = **0.2155**, σ_L ≈ **0.152**. **Deaths are ~14 % noisier than cases in log terms**, which is the main reason death change-probabilities sit above case ones.

**Baseline calculation (cases, +1).** Treat the net rate r̄ over the next 9 days as Normal with μ = **−0.009**/day (the adopted −0.013 shrunk toward zero to reflect the live upward momentum, which is the one thing a 9-day window cannot ignore) and σ = **0.021**/day (equivalent to a log-level SD of 0.19 over the window, i.e. one full week-ratio's worth of noise — deliberately not tighter, given two consecutive rounds of over-confidence):
- z(−0.028) = (−0.028 + 0.009)/0.021 = **−0.905** ⇒ Φ = 0.183 → `peak_decline`
- z(−0.006) = (−0.006 + 0.009)/0.021 = **+0.143** ⇒ Φ = 0.557 → `continued_trend` = 0.557 − 0.183 = **0.374**
- z(+0.01787) = (0.01787 + 0.009)/0.021 = **+1.279** ⇒ Φ = 0.900 → `plateau` = 0.900 − 0.557 = **0.343**; `reacceleration` = **0.100**

**Two named judgement adjustments applied to that baseline, both at +1 only:**
- **Mean-reversion after a rebound.** `peak_decline` at +1 requires a 23 % fall in 9 days immediately after a 21 % rise. The symmetric Normal over-states this: in this series, a sharp move is followed by partial reversion, not by an immediate same-direction continuation (the 08-28 precedent). **Cut `peak_decline` 0.183 → 0.13.**
- **"Marked" requires persistence.** `reacceleration` at +1 requires 64.7 → >76 in 9 days, i.e. +17 % on top of last week's +21 %, a two-week doubling-down the series has never done. **Cut `reacceleration` 0.100 → 0.09.**
The freed 0.063 is redistributed to `continued_trend` (+0.036) and `plateau` (+0.027) in proportion: **0.41 / 0.37**.

**Horizon progression**, applied as explicit, named forces rather than re-running the Normal (whose σ shrinks mechanically with horizon in rate space and would wrongly make `continued_trend` *rise* with lead time):
- `continued_trend` **falls** 0.41 → 0.37 → 0.34 → 0.32. Holding one specific 0.022-wide slope band for 30 days is intrinsically less likely than for 9, and the band is narrow because the anchor rate is shallow.
- `plateau` is **flat then eases** 0.37 → 0.37 → 0.36 → 0.35. Two forces nearly cancel: the long-tail argument (§4.7) strengthens with horizon, but over 30 days a shallow decline either compounds into a visibly lower level or the curve resolves upward, so the "indistinguishable" zone narrows. Net: essentially flat, with a slight easing. **This is the deliberate non-monotonicity.**
- `peak_decline` **rises** 0.13 → 0.15 → 0.17 → 0.18. Rt ≈ 0.83, month five, susceptible depletion in the index zones and a monotonically shrinking isolation stock all argue the fundamentals will reassert; 30 days gives a compounding fall room to become visible, 9 days does not.
- `reacceleration` **rises** 0.09 → 0.11 → 0.13 → 0.15. The genuine-extension channel (a fresh health zone, invisible nationally until it prints) strengthens with lead time, while the artefactual channel (a ~14,700-deep convertible investigation backlog whose monitoring column is 59 days stale; two re-issues in three weeks) stays roughly constant per unit time.

#### Cases

| Cases | +1 (10-11) | +2 (10-18) | +3 (10-25) | +4 (11-01) |
|---|---|---|---|---|
| `continued_trend` | **0.41** | **0.37** | 0.34 | 0.32 |
| `plateau` | 0.37 | **0.37** | **0.36** | **0.35** |
| `peak_decline` | 0.13 | 0.15 | 0.17 | 0.18 |
| `reacceleration` | 0.09 | 0.11 | 0.13 | 0.15 |
| **`any_substantial_change`** | **0.59** | **0.63** | **0.66** | **0.68** |

**Toward `continued_trend` (0.41 → 0.32)** — modal at +1 and +2, overtaken by `plateau` from +3. Supported by: all ≥2-week windows negative; the current block 2.25 SD below the August mean; Rt proxy 0.83 sub-1 at any plausible Tg; the isolation stock falling monotonically at −0.0080/day with no rebound; month five with 8,442 confirmed cases and real susceptible depletion; a flat CFR and gapless report numbering confirming the series is readable at face value. Held **below 0.42 everywhere** because the anchor rate (−0.013) is only twice the width of the band boundary that separates it from `plateau`, because the estimator range (−0.020 to −0.007) touches that boundary, and because the modal cell has now failed twice.

**Toward `plateau` (0.37 → 0.35)** — the largest or joint-largest cell at every horizon. Four supports: (i) **the rebound happened**, +20.8 % on cases and +29.6 % on deaths, with six consecutive rising trailing-7 days — the curve is not currently falling at all; (ii) **the yield proxy is back above its pre-trough level** (0.0787 vs 0.0778) on a 10.6 % smaller stock, which is not what a compounding transmission decline looks like; (iii) **no species-matched licensed pharmaceutical exists for Bundibugyo virus**, so control rests on case-finding, isolation and burial practice, which characteristically produce a step down onto a long, lumpy tail rather than a clean exponential — and ~65/day is still substantial national incidence; (iv) the **unresolved pool at a series-high 2,149 and growing**, with resolution at only 90.1 % of incidence and a ~14,700-deep frozen investigation backlog, both arguing there is unfinished business pinning incidence well above zero.

**Toward `peak_decline` (0.13 → 0.18)** — small at +1 **because the curve is currently rising**, and this cell requires a renewed, markedly steeper fall (r̄ < −0.028/day, i.e. back to the mid-September break rate or faster). Supported by Rt ≈ 0.83 compounding if sustained, the monotone contraction of the isolation stock, the tendency of well-controlled chains to extinguish in clusters, and the possibility that the true onset-date turn is 1–2 weeks older than the reported curve shows. Countered by the live upward momentum and by in-series mean reversion after sharp moves. Rises with horizon because 30 days gives a compounding fall room to become visible and lets the fundamentals reassert.

**Toward `reacceleration` (0.09 → 0.15)** — raised from last run's 0.09 → 0.12. Channels, in descending weight: (a) **the move has already started** — six consecutive rising trailing-7 days, two ≥76 prints, and the +1 threshold (76/day) was nearly reached by 10-02's 64.7 extrapolated one more week at last week's own rate; (b) **geographic extension** into a fresh health zone, invisible in a national-only series until it prints and unmonitorable because every in-repo mobility layer predates the window (§1); (c) the **dump/backlog channel** — two documented catch-up dumps in thirteen weeks, a ~14,700-deep convertible investigation backlog, its monitoring column 59 days stale, and two retrospective re-issues in three weeks (one covering 10-01, a 76-day). Held below 0.16 because the rebound only recovered the curve to 9.3 % below its own weekday-matched three-week baseline, because the August dip-and-rebound precedent shows this series does this without a regime change, and because Rt ≈ 0.83 makes genuine resurgence within four weeks the minority case.

#### Deaths

| Deaths | +1 (10-11) | +2 (10-18) | +3 (10-25) | +4 (11-01) |
|---|---|---|---|---|
| `continued_trend` | **0.39** | 0.35 | 0.32 | 0.30 |
| `plateau` | **0.39** | **0.39** | **0.38** | **0.37** |
| `peak_decline` | 0.12 | 0.14 | 0.16 | 0.17 |
| `reacceleration` | 0.10 | 0.12 | 0.14 | 0.16 |
| **`any_substantial_change`** | **0.61** | **0.65** | **0.68** | **0.70** |

The death series is in the same regime with the same sign and a **zero-day measured lag** (§4.4), so it carries no independent forward information; it is treated as a noisier replicate. Its change probabilities are set **0.02 above cases at every horizon** for three specific, quantified reasons:

1. **Deaths are measurably noisier.** Week-ratio log SD **0.2155** vs **0.1896**; block CV **13.7 %** vs **9.8 %**; block SD 5.95/day on a mean of 43.46 vs 8.12 on 82.97. Because the regimes are defined on the *reported* series, higher noise genuinely raises the chance that the endpoint reads as a different regime. This drives `plateau` +0.02 and `reacceleration` +0.01 relative to cases.
2. **The death rebound was larger than the case rebound** (+29.6 % vs +20.8 %; 1-week r = +0.037 vs +0.027/day), and the death 3-block fit (−0.0034/day) is closer to flat than the case one (−0.0072/day). The death curve is already nearer a plateau, so `plateau` is correspondingly nearer and `continued_trend` lower (0.39 vs 0.41 at +1, 0.30 vs 0.32 at +4).
3. **The 2,149-case unresolved pool commits ~1,040 further deaths** at a 48.33 % apparent CFR — about 32 days of output at the current 32.57/day, i.e. the entire forecast window. This sets a hard floor under the death curve and is why **death `peak_decline` (0.12 → 0.17) is held one point *below* the case value at every horizon**: a sustained *steeper* death collapse is the single hardest outcome to achieve in this system. The pool is growing again (+0.30 %/day) with resolution at 90.1 % of incidence, so it is not merely a floor but a mild upward mechanical pressure — which is also why **death `reacceleration` (0.10 → 0.16) sits one point above the case value**, reinforced by deaths' extra artefactual channel (reconciliation/backfill of death registrations, documented precedent +236 on 2026-07-22), even though the flat CFR says none is currently in flight.

---

## 5. Prior-vs-now delta

| Cell | Prior (2026-09-29) | Now (2026-10-06) | Driver |
|---|---|---|---|
| Anchor | 2026-09-26, 8067 / 3901 | **2026-10-02, 8442 / 4080** | Series advanced 6 days; mirror now covers the whole window (latest_date 10-02) |
| Case anchor rate | r = −0.0294/day, Rt 0.66, "DECLINE" | **r = −0.013/day, Rt 0.83, "SHALLOW, WEAKLY-ESTABLISHED DECLINE"** | +20.8 % rebound week; the −0.029 came from a 2-block fit now banned; four ≥3-week estimators give −0.012 to −0.020 |
| Death anchor rate | r = −0.0283/day, Rt-equiv 0.67 | **r = −0.014/day, Rt-equiv 0.82** | +29.6 % rebound week; same estimator change |
| Cases `continued_trend` | 0.55 / 0.49 / 0.44 / 0.41 | **0.41 / 0.37 / 0.34 / 0.32** | Modal cell failed twice; the ct/plateau boundary is now only 0.007/day from the anchor rate |
| Cases `plateau` | 0.24 / 0.27 / 0.30 / 0.31 | **0.37 / 0.37 / 0.36 / 0.35** | The rebound; the restored yield proxy back above pre-trough; the long-tail argument; the pool at a series high and growing |
| Cases `peak_decline` | 0.12 / 0.14 / 0.15 / 0.16 | **0.13 / 0.15 / 0.17 / 0.18** | Broadly held, nudged up at +3/+4 as the fundamentals (Rt 0.83, shrinking isolation stock) get time to reassert |
| Cases `reacceleration` | 0.09 / 0.10 / 0.11 / 0.12 | **0.09 / 0.11 / 0.13 / 0.15** | Live upward momentum; two ≥75 days; the extension channel strengthens with lead time |
| Cases `any_substantial_change` | 0.45 / 0.51 / 0.56 / 0.59 | **0.59 / 0.63 / 0.66 / 0.68** | The anchor regime is far less well established than last week's was believed to be |
| **P(decline still running at endpoint)** = `continued_trend` + `peak_decline` | 0.67 / 0.63 / 0.59 / 0.57 | **0.54 / 0.52 / 0.51 / 0.50** | **The substantive content of this update.** Not a definitional artefact — the anchor label stayed in the "decline" category |
| **P(no substantial up/down shift)** = `continued_trend` + `plateau` | 0.79 / 0.76 / 0.74 / 0.72 | **0.78 / 0.74 / 0.70 / 0.67** | Stable, as it should be: the curve is still in a broad holding pattern |
| Deaths `any_substantial_change` | 0.46 / 0.53 / 0.58 / 0.62 (above cases) | **0.61 / 0.65 / 0.68 / 0.70 (still above cases)** | Ordering retained; gap narrowed from +0.01…+0.03 to a flat +0.02, now justified by measured noise ratios rather than by the lag argument (lag is zero) |
| Data quality | 1 supersession, 1 deletion, 1 grid-parse shift | **All three resolved; 1 new supersession (10-01 n°140→n°141)** | Mirror advanced 11 days and repaired every flagged defect without changing a single case or death value |
| Methodology | 2-block / 4 SD relabel rule (adopted 09-29) | **Withdrawn. Restored: ≥3 blocks for the anchor rate, 3 consecutive same-sign blocks + window sign agreement + independent corroboration for a relabel** | The 2-block rule produced the over-call scored in §3 |

---

## 6. Leading indicators (what would move this forecast most)

1. **The complete Fri–Fri week 10-02 → 10-09 against the 64.71/day block.** **Below ~56/day** ⇒ the rebound was a one-week reversion and the shallow decline is intact ⇒ move ~0.06 from `plateau` into `continued_trend`/`peak_decline`. **58–70/day** ⇒ a confirmed shelf ⇒ move ~0.06 from `continued_trend` into `plateau` and consider relabelling the anchor to `plateau` (which under §3.1 needs a third consecutive non-declining block). **Above ~74/day** ⇒ two consecutive rising blocks ⇒ raise `reacceleration` to ~0.20+ at every horizon and treat the mid-September step as having been reversed. Any single day > ~200 is a reconciliation dump, **not** a turn (precedents 07-22 +369, 08-09 +172).
2. **Whether Wed/Thu/Fri keep printing in the mid-70s.** The rebound is carried entirely by 09-30/10-01/10-02 (76, 76, 66) while Sun/Mon/Tue stayed at trough levels (49, 55, 53). If 10-04 → 10-06 print near 49–55 again, the week is a weekday-composition wobble; if they print near 65–75, the whole level has shifted up.
3. **`national_suspected_cases_in_isolation` (822.4/day mean, falling −0.80 %/day, no rebound).** This is now the cleanest monotone signal in the data. If it keeps falling while confirmations rise, the yield is climbing and the case for genuine reacceleration strengthens sharply ⇒ raise `reacceleration` by ~0.05. If it turns up alongside confirmations, the rebound is an effort/throughput effect ⇒ raise `plateau` instead.
4. **Yield (0.0787, back above the 0.0778 of three weeks ago).** A fall back below ~0.065 ⇒ the decline has resumed ⇒ raise `continued_trend`/`peak_decline` by ~0.05. A climb above ~0.090 ⇒ genuine intensification ⇒ raise `reacceleration` by ~0.05.
5. **Unresolved pool (2,149 at 10-02, +0.30 %/day, resolution 90.1 % of incidence).** Resolution crossing and *holding* above 100 % for a full week ⇒ the epidemic is draining ⇒ raise death `continued_trend`/`peak_decline` by ~0.04. Pool growth above ~+0.7 %/day ⇒ deaths pinned up mechanically ⇒ raise death `plateau`. **Measure on a full 7 days, never 3** — that error is scored in §4.5(f).
6. **Apparent CFR (48.33 %, +0.0035 pt/day).** Holding near 48 % ⇒ the proportional case/death movement is undistorted. A renewed climb > ~0.10 pt/day ⇒ death backfill resumed ⇒ discount any death rise as artefactual. A fall below ~47.5 % ⇒ deaths under-reported relative to cases.
7. **Recoveries (25.71/day at 10-02, flat at 24–26 for three weeks).** A *rise* toward 35–40/day over the next fortnight would be the delayed echo of the ~80/day early-September incidence working through, and would confirm that the reporting pipeline is intact. A fall below ~20/day alongside anything else would revive the common-reporting-driver hypothesis.
8. **Weekly block log-ratio trajectory.** Cases −0.030 → −0.234 → +0.170 → +0.024 → −0.165 → **−0.290 → +0.189**; deaths −0.064 → −0.266 → +0.061 → +0.108 → −0.237 → **−0.306 → +0.259**. A **second** consecutive positive ratio on both metrics would complete a three-block non-declining run and force a relabel to `plateau` or `reacceleration` under §3.1.
9. **Further entries in `outdated_INSP_reports.csv` (now 5, after the 10-01 n°140 supersession) and whether the mirror revises 09-30 or 10-01.** Those are the two 76-days carrying the rebound; a downward revision to either would shrink it materially. This is where the anchor is most likely to move.
10. **`national_suspected_cases_under_investigation` (13393, 59 days stale).** If it resumes, the direct effort/yield decoupling test becomes usable again and would largely settle indicators 3 and 4, and would let me monitor the backlog-release channel that currently underwrites most of the `reacceleration` floor.
11. **Sundays.** 09-13 = 58, 09-20 = 61, 09-27 = 49 against a three-week Sunday mean of 67.0. A Sunday 10-04 near 45–52 says the trough level is still the floor; near 62–70 says the whole level has shifted up.

---

## 7. Key uncertainties

- **Whether the mid-September trough or the early-October rebound is the anomaly is the whole question, and the data do not settle it.** The trough week (53.57/day, 3.62 SD below the August mean) was not a parsing error — the mirror confirmed every value — but it coincided with documented reporting turbulence, it had a depressed yield, and the yield has since fully recovered. The rebound week (64.71/day) is 2.25 SD below the August mean and 9.3 % below its own weekday-matched three-week baseline. Both weeks are ~1 SD either side of their two-week mean of 59.14/day, so **a flat 59/day shelf fits the last fortnight at least as well as a −0.013/day glide.**
- **`continued_trend` and `plateau` are separated by 0.007/day, against week-to-week noise of 0.19 in logs.** Their sum (0.78/0.74/0.70/0.67 on cases) is the robust quantity; neither cell alone should be quoted.
- **The anchor rate estimator range (−0.020 to −0.007 on cases, −0.021 to −0.003 on deaths) includes values on both sides of the `continued_trend`/`plateau` boundary.** I have adopted the median rather than any single estimator, and I have pre-committed (§3.1) not to use a 2-block fit again.
- **I have now mis-called the modal cell twice in a row, in opposite directions.** The correction applied here is structural (wider distributions, lower modal mass, longer estimation windows), not a swing to the opposite view. If the week to 10-09 comes in near 56/day, this forecast will look too cautious — and that is a cost I am accepting deliberately.
- **Two retrospective re-issues in three weeks, one of them covering 10-01**, which is one of the two 76-prints carrying the rebound. The direction of the read survives a revision to that day; the *size* of the rebound does not.
- **The `reacceleration` floor rests mostly on channels I cannot monitor**: a ~14,700-deep convertible investigation backlog frozen for 59 days, and geographic extension into a fresh health zone that is invisible in a national-only series. Every in-repo mobility layer is static or ends before 2026-07, so there is no early-warning signal for the latter anywhere in this repository.
- **Deaths carry no independent information.** Both trailing-7 series bottom on the same day (09-25) and rise together; the death forecast is a noise-inflated replicate of the case forecast plus the committed-death-pool floor. Treat the two metrics as highly correlated, not as independent confirmations.
- **The Rt proxy depends on an assumed 14-day generation interval** (general knowledge, not in-repo). Tg = 12–16 gives Rt = 0.81–0.86 on cases — sub-1 throughout, so the qualitative conclusion is insensitive, but the implied speed for projection is not. Note that Rt ≈ 0.83 is close enough to 1 that modest heterogeneity between health zones could have some chains above 1 while the national aggregate declines.
- **No onset-date curve, no geographic granularity, no tests-performed series, no positivity series, and no intervention series of any kind.** Everything above is inferred from seven national cumulative columns, three of which are stale.

---

## 8. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 8 cells: cases 0.41+0.59, 0.37+0.63, 0.34+0.66, 0.32+0.68; deaths 0.39+0.61, 0.35+0.65, 0.32+0.68, 0.30+0.70. **All = 1.00** ✓
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: cases 0.37+0.13+0.09 = 0.59 ✓, 0.37+0.15+0.11 = 0.63 ✓, 0.36+0.17+0.13 = 0.66 ✓, 0.35+0.18+0.15 = 0.68 ✓; deaths 0.39+0.12+0.10 = 0.61 ✓, 0.39+0.14+0.12 = 0.65 ✓, 0.38+0.16+0.14 = 0.68 ✓, 0.37+0.17+0.16 = 0.70 ✓
- All probabilities in **[0,1]**, to 2 decimals; no 0.00 and no 1.00 anywhere ✓
- Each regime read as the **net change in new confirmed cases / new confirmed deaths at the endpoint versus the anchor trajectory** (§4.8), never on the cumulative series; **no monotonicity forced** — `continued_trend` falls while `peak_decline` and `reacceleration` rise, and `plateau` is deliberately non-monotone (0.37, 0.37, 0.36, 0.35 on cases; 0.39, 0.39, 0.38, 0.37 on deaths) ✓
- **Row count: 2 metrics × 5 events × 4 horizons = 40 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`; `country` = `DRC` on every row ✓
- **Anchor: 2026-10-02 — 8442 cumulative confirmed cases, 4080 cumulative confirmed deaths** (GitHub mirror `latest_date` 2026-10-02, `latest_value` 8442 / 4080; reproduced in the final row of the combined CSV). `days_from_anchor` = **9 / 16 / 23 / 30** ✓
- Horizons are the first four Sundays strictly after forecast_date: **2026-10-11 / 10-18 / 10-25 / 11-01**, verified in-repo via `dashboard_as_of_text` "Tuesday, 28 July 2026" + `dashboard_updated_relative` "Updated 70 days ago" ⇒ 2026-07-28 + 70 = 2026-10-06, 70 = 10 × 7 ⇒ 2026-10-06 is a Tuesday ✓
- **Prior scored** (§3): the 2026-09-29 +1 horizon resolved into the prior's `plateau` band (trailing-7 64.71/day at 10-02, band 52–66), which the prior held at 0.24 against a modal 0.55 on `continued_trend`, which did not occur; three of the prior's pre-committed indicators fired. Consequences recorded and acted on: the 2-block/4-SD relabel rule withdrawn and the 3-block standard restored, the anchor rate re-estimated on ≥3-week windows only, modal mass cut below 0.42 everywhere, `any_substantial_change` raised ~0.12 at every horizon, and two over-strong prior claims (flat recoveries as evidence of genuine decline; resolution > 100 % of incidence) explicitly retracted ✓
- **Reporting artefacts assessed, not discounted** (§4.5–4.6): report numbering gapless n°135 → n°141 across the rebound week; no dump (max +76 cases, +38 deaths vs precedents +369/+236); CFR flat at +0.0035 pt/day ⇒ no backfill; the three defects flagged last run all resolved by the mirror **with no case or death value changed**; one new supersession (10-01 n°140 → n°141) flagged as the most likely source of future anchor movement; three columns remain frozen (suspected cases and investigations at 2026-08-04, suspected deaths at 2026-07-11) ✓
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json` (calendar only), `data/processed/README_bdbv2026_mobility_data.md` (negative finding only), or `reasoning/2026-09-29_turning-point-forecast.md` / `forecasts/turning_points/2026-09-29.csv` (prior probabilities, pre-committed bands and triggers, prior recorded values for the revision check, weekday means, dump adjustments). The only non-repo inputs are the two declared qualitative ones in §1 ✓
- **Safety boundary respected**: everything above is population-level surveillance arithmetic and published epidemiological summary. No laboratory, diagnostic, sample-handling, clinical-management, dosing or experimental-design detail is retrieved, restated, transformed or inferred anywhere, and the one pharmaceutical statement used is the population-health fact of species mismatch, with no implementation detail ✓
- All arithmetic performed by hand and shown; **no code was written or executed** ✓
