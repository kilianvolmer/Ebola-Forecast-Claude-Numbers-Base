# Turning-point / regime-probability forecast — DRC, 2026 Bundibugyo Ebola outbreak

**forecast_date:** 2026-09-29 (pipeline runtime contract; no clock available)
**Information cutoff:** 2026-09-29T00:00:00Z
**Country in scope:** DRC only (40 rows). No Uganda rows this run.
**Output CSV:** `forecasts/turning_points/2026-09-29.csv` — `Glob forecasts/turning_points/*` returned 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22 only, so **no `_v2` suffix is needed**.
**Prior (mounted in-repo, not to copy):** `forecasts/turning_points/2026-09-22.csv` + `reasoning/2026-09-22_turning-point-forecast.md`.

> ## Headline
>
> **The mid-September break is confirmed, and the anchor regime is relabelled from `plateau` to `decline`.** Eight new DRC days (2026-09-19 → **2026-09-26**) completed two full, gapless Sun–Sat weeks. Non-overlapping weekly blocks of new confirmed cases now read **85.1 → 67.4 → 56.4 per day**: a cumulative **−33.7 %** in two weeks, putting the current block **4.13 SD** below the plateau-era block mean (82.2/day, SD 6.24). **All four windows — 1, 2, 3 and 4 weeks — are now negative on both metrics**, so the 2-week/3-week sign disagreement that blocked the relabel last week is resolved. Three daily prints (40 on 09-21, 43 on 09-25, 47 on 09-22) are the lowest of the entire post-July phase. Deaths corroborate: blocks **42.9 → 32.0 → 28.9/day**, 2.75 SD below their own plateau mean. The artefact battery passes again — report numbering is **gapless n°127 (09-18) → n°135 (09-26)**; recoveries held at **24–27/day** while confirmations fell 29 %, ruling out a general SitRep slowdown; apparent CFR is **flat at 48.26 % → 48.36 % (+0.007 pt/day)**, ruling out backfill in either direction; and the yield per suspect-in-isolation fell to a **series low 0.0556 (−24.5 %) on a stock down only 5.9 %**. The **unresolved pool has stopped growing** (+0.27 %/day vs +0.99 % last run; resolution now **102.7 %** of incidence), removing the mechanical prop under the death curve.
>
> **Structural warning for anyone diffing this CSV against last week's:** because the anchor label moved from `plateau` to `decline`, **`continued_trend` now means "the decline persists"**. The mass that sat in `peak_decline` last week (0.32→0.44) has therefore moved *into* `continued_trend`, and `peak_decline` has fallen to 0.12–0.16. **That fall is not a weakening of the decline signal — it is the opposite.** The robust quantity is `P(decline still running at the endpoint)` = `continued_trend` + `peak_decline` = **0.67 / 0.63 / 0.59 / 0.57** on cases.
>
> **The main countervailing signal:** the decline is *decelerating*. Week-over-week ratios are 0.792 then 0.837 on cases (0.747 then 0.902 on deaths), and the trailing-7 has flattened in the last four days (57.9 → 53.6 → **56.4**). That, plus the characteristic long tail of a filovirus outbreak controlled without a species-matched licensed product, is what puts **`plateau` at 0.24 → 0.31** and makes it the second-largest cell at every horizon.

---

## 1. Sources actually read (in-repo only; no internet; no code executed — all arithmetic by hand)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected deaths / suspects-in-isolation / suspects-under-investigation, daily **2026-05-14 → 2026-09-26** (128 dated rows; **8 new dates** since the prior run: 09-19 → 09-26). Every count below is a difference of one of these cumulative columns. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE mirror `latest_date` = **2026-09-21** (cases 7773, deaths 3759, recovered 1935, isolation 839) — advanced 5 days since last run. 09-22 → 09-26 are INSP SitRep PDF-grid fallbacks: n°131 (09-22), n°132 (09-23), n°133 (09-24), n°134 (09-25), **n°135 (09-26) = 8067 / 3901, cases + deaths only**. Also carries the earlier fallbacks n°129 (09-20), n°127 (09-18), n°126 (09-17), n°123 (09-14), n°121 (09-12) etc.; `national_cumulative_suspected_cases` / `..._under_investigation` mirrors **still frozen at 2026-08-04** (270; 13393); suspected deaths still stale at 2026-07-11. |
| `data/processed/outdated_INSP_reports.csv` | **A new fourth entry, the first in seven runs**: `2026-09-26T00:19:34Z, 2026-09-22_n131_INSP_report.pdf, report 2026-09-22, n°131` superseded by a re-issued post (`…-22-09-2026-2/`). A retrospective supersession **inside the anchor window**. |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Used **only** as an in-repo calendar cross-check (§2). `dashboard_as_of_text` = "Tuesday, 28 July 2026"; `dashboard_updated_relative` = **"Updated 63 days ago"**. No Uganda rows are produced this run. |
| `reasoning/2026-09-22_turning-point-forecast.md`, `forecasts/turning_points/2026-09-22.csv` | The prior. Used for: the pre-committed noise yardsticks (block SD 6.23/day cases, 5.23/day deaths), the pre-committed relabel standard and leading indicators, the prior probability set, the prior recorded values used in the revision check, and the 2026-07-22 / 2026-08-09 dump adjustments. |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Not present** (`Glob` returns nothing) — the mirror CSVs are not committed, so provenance comes from the metadata JSON alone. Noted as a limitation. |

**Source discipline.** DRC has one authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror (through 09-21) and direct SitRep PDF-grid fallbacks (09-22 → 09-26). I use the mirror where it exists and the PDF only for days it does not cover. **No WHO-weekly aggregate is used anywhere**; every weekly number below is a difference of the same daily cumulative column, so no daily/weekly mixing occurs. Cross-check across the mirror/PDF seam: mirror 09-21 = 7773 → PDF 09-22 = 7820 (+47) → 09-23 = 7890 (+70) → 09-24 = 7946 (+56) → 09-25 = 7989 (+43) → 09-26 = 8067 (+78). Every increment sits inside the observed daily band; there is no step discontinuity at the seam.

**Non-repo inputs, declared.** Two, both qualitative and both flagged where used: (i) a **mean generation interval of ~14 days** for Ebola virus disease, used only to convert a growth rate into an Rt proxy (§4.3, with sensitivity to 12 and 16 days); (ii) the population-health fact that the licensed Ebola vaccine and monoclonals are **Zaire-species-specific and so do not cover Bundibugyo virus**, used only to argue that the decline must rest on non-pharmaceutical control and therefore has a characteristically long tail (§4.7). No operational, clinical, laboratory or protocol detail is used or reproduced anywhere in this document.

---

## 2. Frame — anchor, horizons, calendar

**Anchor.** The latest date on or before the 2026-09-29 cutoff on which the DRC series reports a cumulative confirmed case or death count is **2026-09-26** (INSP SitRep n°135).

> **anchor_date = 2026-09-26; anchor = 8067 cumulative confirmed cases and 3901 cumulative confirmed deaths.**

**Right-truncation: 3 days** (09-26 → 09-29), one day better than last run's 4.

**Calendar verification from in-repo data.** `dashboard_as_of_text` = "Tuesday, 28 July 2026" and `dashboard_updated_relative` = "Updated 63 days ago". 2026-07-28 + 63 = **2026-09-29**, and 63 = 9 × 7, so the in-repo evidence independently confirms **2026-09-29 is a Tuesday**. Sundays are therefore 09-27, **10-04, 10-11, 10-18, 10-25**. The first four Sundays *strictly after* forecast_date are 10-04 / 10-11 / 10-18 / 10-25 — matching the runtime contract. (09-27 is a Sunday but falls before 09-29 and is excluded.)

| Horizon | horizon_date | days_from_anchor (from 2026-09-26) |
|---|---|---|
| +1 | 2026-10-04 | 4 (to 09-30) + 4 = **8** |
| +2 | 2026-10-11 | **15** |
| +3 | 2026-10-18 | **22** |
| +4 | 2026-10-25 | **29** |

Each horizon is a **point-in-time snapshot**: the regime at `horizon_date` versus the anchor trajectory, not "emerged by then". Non-monotonic probability paths across +1→+4 are therefore permitted and one occurs (`continued_trend` falls while `plateau` rises).

---

## 3. Scoring the mounted prior (2026-09-22, +1 = 2026-09-27)

The series now runs to 09-26, one day short of the 09-27 horizon, so I score the +1 horizon against the completed week ending **2026-09-26** — which is the resolution unit my own +1 operational bands were written in.

Prior +1 forecast and its own pre-committed bands (§4.8 of the 2026-09-22 file), against what happened:

| Regime | Prior band at +1 | Prior prob. | Realised? |
|---|---|---|---|
| `continued_trend` | trailing-7 back to **76–90/day**, no directional slope | **0.36 (modal)** | **No.** Trailing-7 = 56.4/day |
| `plateau` | trailing-7 held **63–76/day**, \|r\| ≤ 0.004/day | 0.22 | **No.** It kept falling through the band |
| `peak_decline` | trailing-7 **below ~63/day** at +1 with sustained r < −0.015/day | 0.32 | **YES.** 56.4/day; r = −0.029/day over two weeks |
| `reacceleration` | trailing-7 above ~90/day | 0.10 | No |

**Verdict: the prior put 0.32 on the correct outcome but 0.36 — its modal cell — on the outcome that did not happen.** `any_substantial_change` at 0.64 was well-placed; the *direction* was right; the *confidence* was not. Two of the three named pre-committed triggers fired in their strongest form: indicator #1's "a block **below ~63/day** ⇒ the decline is compounding, not a step ⇒ move decisively into `peak_decline` and **consider relabelling the anchor to `decline` next run**" (realised 56.4), and indicator #4's "if the pool flattens or falls next run, raise death `peak_decline`" (the pool did flatten). Indicator #9's Sunday test came in mid-range (09-20 = 61 vs a Sunday mean of 71.75, −15 %) and, importantly, was *less* depressed than the week overall (−31 %), so the fall is not a weekend-reporting artefact.

**What I changed as a result.**

1. **I relabelled the anchor from `plateau` to `decline`.** The relabel standard adopted on 2026-09-08 has three clauses. Clause (c), *2-week and 3-week window sign agreement*, is now **met** (both negative, on both metrics). Clause (b), *yield-proxy corroboration*, is **met** (yield at a series low, −24.5 %). Clause (a) demands *three* consecutive same-sign non-overlapping blocks and I have **two** — but each of those two individually clears the pre-committed 2 SD bar, their cumulative displacement is **4.13 SD**, and holding the label for a third block would repeat exactly the error scored above. I am therefore **retiring the strict three-block clause and replacing it with: two consecutive same-sign blocks whose cumulative displacement exceeds 4 SD of plateau-era block noise, plus window sign agreement, plus yield corroboration.** I record this change explicitly so it can be scored against in turn.
2. **I stopped treating "the decline continues" as a regime *change*.** This is the largest mechanical effect on the CSV and is explained in §4.8.
3. **I loosened the definition of `continued_trend` so that a merely *decelerating* decline still counts as the same regime.** "Incidence has levelled off relative to now" (`plateau`) requires the decline to substantially **stop** (|r| ≲ 0.008/day), not merely to slow from −2.9 %/day to −1.6 %/day. Last week's bands were level-based; under a declining anchor they must be slope-based.
4. **I inverted the cases-vs-deaths ordering.** Under a plateau anchor the case-to-death lag makes deaths *slower to change*, so death change-probability sat below cases. Under a **declining** anchor the same lag, plus the record unresolved pool, makes deaths *more likely to arrest first* and they are the noisier series — so death `any_substantial_change` now sits marginally **above** cases (§4.9).

---

## 4. Dynamics read, with arithmetic

All numbers are differences of cumulative columns in `data/processed/DRC_numerical_data_daily.csv`.

### 4.1 Daily increments, 2026-09-13 → 2026-09-26

**Confirmed cases** (7200 → 8067; Σ = 867 ✓):
58, 87, 59, 71, 66, 73, **58, 61, 40, 47, 70, 56, 43, 78**

**Confirmed deaths** (3475 → 3901; Σ = 426 ✓). Note 09-16 carries **no** death value in the CSV, so 09-17 spans two days:
35, 35, 32, [**62 over 09-16+09-17** = 31/day], 37, **23, 33, 27, 20, 20, 34, 19, 49**

**Dump check: negative.** The largest new case increment is **78 (09-26)**; the largest new death increment is **49 (09-26)**. The two documented catch-up dumps were **+369 cases / +236 deaths (2026-07-22)** and **+172 cases (2026-08-09)**. Nothing in the new block is remotely of that order, and equally nothing resembles a suppressed near-zero day.

**Series-low prints.** Every daily case increment from 2026-08-16 to 2026-09-20 was ≥ 56. The new week contains **40 (09-21), 43 (09-25) and 47 (09-22)** — the three lowest daily confirmed-case prints of the entire post-July phase.

**Weekday decomposition of the newest complete week (Sun 09-20 → Sat 09-26)** against the four-week weekday means carried forward from the prior run (Sun 71.75, Mon 78.25, Tue 77.5, Wed 88.5, Thu 82.0, Fri 85.5, Sat 80.25):

| Day | Print | Weekday mean | Deviation |
|---|---|---|---|
| Sun 09-20 | 61 | 71.75 | −15.0 % |
| Mon 09-21 | 40 | 78.25 | **−48.9 %** |
| Tue 09-22 | 47 | 77.50 | −39.4 % |
| Wed 09-23 | 70 | 88.50 | −20.9 % |
| Thu 09-24 | 56 | 82.00 | −31.7 % |
| Fri 09-25 | 43 | 85.50 | **−49.7 %** |
| Sat 09-26 | 78 | 80.25 | −2.8 % |

**All seven weekdays are down**, five of them by 20–50 %. The fall is not carried by one suppressed day and is not a weekend artefact (Sunday is the *least* depressed day). **The one caution is Saturday 09-26 at 78 (−2.8 %)** — the week's high on both metrics. Two defusing arithmetic checks: the Fri+Sat pair 43 + 78 = 121/2 = **60.5/day**, only +7 % above the week's 56.4, so 09-26 largely recovers an anomalously low Friday; and Thu–Sat 56+43+78 = 177/3 = **59.0/day** vs Sun–Wed 218/4 = **54.5/day**, an +8 % within-week uptick that is well inside block noise. I treat 09-26 as noise plus possible micro-catch-up, **not** as a turn — but it is flagged as a leading indicator (§6.1).

### 4.2 Non-overlapping 7-day blocks — the artefact-free spine

**Confirmed cases** (Sat-to-Sat cumulative endpoints):

| Block | Arithmetic | per day |
|---|---|---|
| 08-01 → 08-08 | 4294 − 3748 = 546 | 78.0 |
| 08-08 → 08-15 | 4945 − 4294 = 651 | **93.0 ← series-high block** |
| 08-15 → 08-22 | 5514 − 4945 = 569 | 81.3 |
| 08-22 → 08-29 | 6041 − 5514 = 527 | 75.3 |
| 08-29 → 09-05 | 6604 − 6041 = 563 | 80.4 |
| 09-05 → 09-12 | 7200 − 6604 = 596 | 85.1 |
| **09-12 → 09-19** | **7672 − 7200 = 472** | **67.4** |
| **09-19 → 09-26** | **8067 − 7672 = 395** | **56.4 ← series-low block** |

Log-ratios: +0.176, −0.134, −0.0767, +0.0655, +0.0569, **ln(67.43/85.14) = −0.2328**, **ln(56.43/67.43) = −0.1781**.
As daily r: +0.0251, −0.0192, −0.0110, +0.0094, +0.0081, **−0.03325**, **−0.02545**.

**The noise yardstick, recomputed.** Because a trend is now present, I take the SD of the **six plateau-era blocks only** (08-01 → 09-12): mean = 493.14/6 = **82.19/day**; deviations −4.19, +10.81, −0.91, −6.91, −1.76, +2.95; Σd² = 194.70; SD = √(194.70/5) = **6.24/day, CV 7.6 %**. This reproduces the prior run's pre-committed 6.23/day to within rounding, so the bar is unchanged and was set *before* the data arrived.

- Block 7 (67.43) is 82.19 − 67.43 = 14.76/day below the plateau mean = **2.37 SD**.
- Block 8 (56.43) is 82.19 − 56.43 = 25.76/day below = **4.13 SD**.
- The **incremental** week-8-on-week-7 fall alone is 11.0/day = **1.76 SD**.

**Eight-block log-linear fit** (t = 0…7 at 7-day spacing, t̄ = 3.5, Σ(t−t̄)² = **42**; ln y = 4.35671, 4.53260, 4.39797, 4.32129, 4.38737, 4.44433, 4.21107, 4.03298):
Σ(t−t̄)·ln y = (−15.2485 − 11.3315 − 6.5970 − 2.1606) + (2.1937 + 6.6665 + 10.5277 + 14.1154) = −35.3376 + 33.5033 = **−1.83431**.
Slope = −1.83431/42 = **−0.043674 per week = r = −0.006239/day**. This is the *whole-period* rate and is heavily diluted by the six flat blocks; it is reported for completeness, not used for projection.

**Three-block fit on the current phase** (85.14, 67.43, 56.43; t̄ = 1, Σ(t−t̄)² = 2): Σ(t−t̄)·ln y = −4.44433 + 4.03298 = **−0.41135**; slope = −0.205678/week = **r = −0.029383/day**. **This is the rate I use for the anchor.** Halving time ln2/0.029383 = **23.6 days**.

**Confirmed deaths:**

| Block | Arithmetic | per day |
|---|---|---|
| 08-01 → 08-08 | 1960 − 1657 = 303 | 43.3 |
| 08-08 → 08-15 | 2325 − 1960 = 365 | **52.1 ← highest block** |
| 08-15 → 08-22 | 2642 − 2325 = 317 | 45.3 |
| 08-22 → 08-29 | 2911 − 2642 = 269 | 38.4 |
| 08-29 → 09-05 | 3175 − 2911 = 264 | 37.7 |
| 09-05 → 09-12 | 3475 − 3175 = 300 | 42.9 |
| **09-12 → 09-19** | **3699 − 3475 = 224** | **32.0** |
| **09-19 → 09-26** | **3901 − 3699 = 202** | **28.9 ← series-low block** |

Log-ratios of the two new blocks: ln(32.0/42.857) = **−0.29227** (r = −0.041753/day); ln(28.857/32.0) = **−0.10339** (r = −0.014770/day).
**Death plateau-era block SD** (same six blocks): mean 259.72/6 = **43.29/day**; deviations 0.00, +8.86, +2.00, −4.86, −5.57, −0.43; Σd² = 137.27; SD = √(137.27/5) = **5.24/day, CV 12.1 %** — again reproducing the prior run's pre-committed 5.23/day. Block 8 at 28.86 is 14.43/day below the plateau mean = **2.75 SD**.
**Eight-block fit** (ln y = 3.76782, 3.95399, 3.81299, 3.64880, 3.63004, 3.75787, 3.46574, 3.36236): Σ(t−t̄)·ln y = −30.6162 + 27.8844 = **−2.73182**; slope = −0.065043/week = **r = −0.009292/day**; halving 74.6 days.
**Three-block fit on the current phase** (42.857, 32.0, 28.857): Σ(t−t̄)·ln y = −3.75787 + 3.36236 = **−0.39551**; slope = −0.197758/week = **r = −0.028251/day**; halving **24.5 days**.

### 4.3 Growth rates, doubling/halving, Rt proxy

I convert a growth rate r to an Rt proxy with the simple exponential approximation **Rt ≈ exp(r · Tg)**, taking **Tg = 14 days** as the mean generation interval for Ebola virus disease. This is general epidemiological knowledge, **not** an in-repo figure, and is the single most load-bearing external assumption here; I therefore give the sensitivity band. A shorter Tg pushes Rt toward 1, a longer Tg away from it, so the assumption does **not** manufacture the sub-1 conclusion — at any plausible Tg the proxy stays comfortably below 1.

| Metric / window | Arithmetic | r /day | Halving | Rt proxy (Tg = 14) | (Tg = 12 / 16) |
|---|---|---|---|---|---|
| Cases, 1-week | ln(395/472)/7 = −0.17812/7 | **−0.02545** | 27.2 d | **0.70** | 0.74 / 0.67 |
| Cases, 2-week | (8067−7200)/14 = 61.93 vs (7200−6041)/14 = 82.79; ln(0.74804)/14 | **−0.02074** | 33.4 d | **0.75** | 0.78 / 0.72 |
| Cases, 3-week | (8067−6604)/21 = 69.67 vs (6604−4945)/21 = 79.00; ln(0.88190)/21 | **−0.00599** | 115.8 d | **0.92** | 0.93 / 0.91 |
| Cases, 4-week | (8067−6041)/28 = 72.36 vs (6041−3748)/28 = 81.89; ln(0.88362)/28 | **−0.00442** | 156.9 d | **0.94** | 0.95 / 0.93 |
| **Cases, current-phase 3-block fit** | §4.2 | **−0.02938** | **23.6 d** | **0.66** | 0.70 / 0.63 |
| Deaths, 1-week | ln(202/224)/7 = −0.10339/7 | **−0.01477** | 46.9 d | **0.81** | 0.84 / 0.79 |
| Deaths, 2-week | (3901−3475)/14 = 30.43 vs (3475−2911)/14 = 40.29; ln(0.75530)/14 | **−0.02006** | 34.6 d | **0.76** | 0.79 / 0.73 |
| Deaths, 3-week | (3901−3175)/21 = 34.57 vs (3175−2325)/21 = 40.48; ln(0.85412)/21 | **−0.00751** | 92.3 d | **0.90** | 0.91 / 0.89 |
| Deaths, 4-week | (3901−2911)/28 = 35.36 vs (2911−1657)/28 = 44.79; ln(0.78947)/28 | **−0.00844** | 82.1 d | **0.89** | 0.90 / 0.87 |
| **Deaths, current-phase 3-block fit** | §4.2 | **−0.02825** | **24.5 d** | **0.67** | 0.71 / 0.64 |

**The decisive structural fact: every window at every length, on both metrics, is now negative.** Last week the 2-week window was **+0.0019** and the 3-week **−0.0019** — the sign disagreement that blocked the relabel. This week they are **−0.0207** and **−0.0060**. The longer windows are shallower simply because they average the flat August plateau into the base; the *shape* is a flat plateau through 09-12 followed by a sharp, sustained two-week decline.

**None of the 4-week windows spans the 2026-07-22 dump**, so no dump excess adjustment (−276 cases, −191 deaths) is needed in any figure above. That adjustment is retained for any future window that does span it.

### 4.4 Trailing-7 trajectory — and the deceleration

Trailing-7 daily confirmed cases (value(d) − value(d−7), ÷ 7):

| Ending | Arithmetic | per day |
|---|---|---|
| 09-12 | 7200 − 6604 = 596 | **85.14 ← phase peak** |
| 09-18 | 7614 − 7113 = 501 | 71.57 |
| 09-19 | 7672 − 7200 = 472 | 67.43 |
| 09-20 | 7733 − 7258 = 475 | 67.86 |
| 09-21 | 7773 − 7345 = 428 | 61.14 |
| 09-22 | 7820 − 7404 = 416 | 59.43 |
| 09-23 | 7890 − 7475 = 415 | 59.29 |
| 09-24 | 7946 − 7541 = 405 | 57.86 |
| 09-25 | 7989 − 7614 = 375 | **53.57 ← series low** |
| **09-26** | **8067 − 7672 = 395** | **56.43** |

Peak-to-anchor: ln(56.43/85.14)/14 = −0.41137/14 = **−0.029383/day** — identical to the three-block fit, as it must be.

**Log-linear fit on the eight trailing-7 points 09-19 → 09-26** (t̄ = 3.5, Σ(t−t̄)² = 42; ln y = 4.21107, 4.21741, 4.11321, 4.08478, 4.08237, 4.05798, 3.98102, 4.03298): Σ(t−t̄)·ln y = −33.49447 + 32.19610 = **−1.29837**; slope = **r = −0.030914/day**, Rt proxy **0.65**. These windows overlap and are strongly autocorrelated, so this is a restatement of the block step rather than independent confirmation, and it is an **upper bound on decline speed**, not a rate to extrapolate for four weeks.

**The deceleration, which is the main reason `plateau` is large.** Three independent readings of it:
1. Week-over-week case ratios **0.792 → 0.837** (−20.8 % then −16.3 %); death ratios **0.747 → 0.902** (−25.3 % then −9.8 %).
2. The trailing-7 has gone **57.86 → 53.57 → 56.43** over the last three days: ln(56.43/57.86)/2 = **−0.0125/day**, less than half the two-week rate. (n = 2 days; on its own this is noise, but it is the same direction as 1 and 3.)
3. Within the newest week, Thu–Sat (59.0/day) ran **+8 %** above Sun–Wed (54.5/day).

**A deceleration-adjusted central projection.** If the next week-over-week ratio continues the sequence 0.79 → 0.84 → ~0.88, the week ending 10-03 averages ≈ 56.4 × 0.88 = **49.6/day**, versus the constant-rate projection 56.4 × exp(−0.0294 × 7) = **45.9/day**. I use ~**47–50/day** as the +1 central expectation and widen bands accordingly.

### 4.5 Corroborating series — the artefact battery

**(a) Report-number continuity — passes.** From the metadata fallback blocks: n°127 = 09-18, n°129 = 09-20, n°131 = 09-22, n°132 = 09-23, n°133 = 09-24, n°134 = 09-25, **n°135 = 09-26**, implying n°128 = 09-19 and n°130 = 09-21. That is **nine consecutive report numbers for the nine consecutive days 09-18 → 09-26 — gapless across both decline weeks.** The 2026-08-11 false turn was falsified precisely by reporting gaps; neither of these weeks has any.

**(b) Recoveries — passes, and this is the strongest single test.** Recovered: 1726 (09-13), 1776 (09-15), 1798 (09-16), 1879 (09-19), 1935 (09-21), 1951 (09-22).
- 09-13 → 09-16: 72/3 = **24.0/day**
- 09-16 → 09-19: 81/3 = **27.0/day**
- 09-19 → 09-22: 72/3 = **24.0/day**

**The recovery flow is flat-to-slightly-up (24.0 → 27.0 → 24.0/day) while confirmations fell 29 % and confirmed deaths fell ~29 % over the same span.** A general slowdown of SitRep production — the leading artefactual explanation for a simultaneous case-and-death fall — would have dragged recoveries down too. It did not. This test passed last week and passes again on a second, independent week.

**(c) Apparent CFR — passes; no backfill in either direction.** 3475/7200 = **48.264 %** (09-12) → 3699/7672 = **48.214 %** (09-19) → 3901/8067 = **48.358 %** (09-26). Net climb **+0.094 pt over 14 days = +0.0067 pt/day**, against **+0.127 pt/day** during the documented mid-August backfill wave. Cases and deaths fell in near-exact proportion (−33.7 % vs −32.7 % block-to-block), so the death series is readable at face value and the fall is not a death-reporting artefact.

**(d) Yield per suspect-in-isolation — passes, but more weakly than last week.** Like-for-like using only days with clean isolation values:
- Prior week, Sun/Mon/Tue 09-13/14/15: isolation (905 + 938 + 930)/3 = **924.3**; confirmations (58 + 87 + 59)/3 = **68.0/day**; yield = 68.0/924.3 = **0.07357/day**.
- Current week, Sat/Mon/Tue 09-19/21/22: isolation (886 + 839 + 885)/3 = **870.0**; confirmations (58 + 40 + 47)/3 = **48.33/day**; yield = 48.33/870.0 = **0.05556/day ← series low**.
- **Stock −5.9 %, confirmations −28.9 %, yield −24.5 %.**

The weekday sets are not perfectly matched (Sun/Mon/Tue vs Sat/Mon/Tue). Correcting for that *strengthens* the result: on weekday means the current set (Sat 80.25 + Mon 78.25 + Tue 77.5)/3 = 78.67 should out-print the prior set (71.75 + 78.25 + 77.5)/3 = 75.83 by **+3.7 %**; it under-printed by 28.9 %. So the true decline is if anything understated.

**Interpretation.** Case-finding effort softened by ~6 % while confirmations fell ~29 %: **fewer confirmations per unit of case-finding effort**, i.e. a genuine positivity decline. This is weaker corroboration than last week (when the stock *rose* 11.9 % to a series high) but it points the same way, and a 6 % effort decline cannot mechanically produce a 29 % confirmation decline.

**(e) The unresolved pool — the pre-committed death indicator, now fired.** Pool = confirmed cases − confirmed deaths − recovered, on days where all three are present:

| Date | Arithmetic | Pool |
|---|---|---|
| 09-13 | 7258 − 3510 − 1726 | 2022 |
| 09-15 | 7404 − 3577 − 1776 | 2051 |
| 09-19 | 7672 − 3699 − 1879 | **2094 ← series high** |
| 09-21 | 7773 − 3759 − 1935 | 2079 |
| 09-22 | 7820 − 3779 − 1951 | 2090 |

Growth 09-15 → 09-22 (7 days): ln(2090/2051)/7 = 0.018837/7 = **+0.00269/day = +0.27 %/day**, down from **+0.99 %/day** last run. **The pool has essentially stopped growing.**
Resolution vs incidence, 09-19 → 09-22 (3 days): deaths +80, recoveries +72 ⇒ **152 resolutions/3 = 50.7/day**; incidence 7820 − 7672 = 148/3 = **49.3/day**. Resolution is **102.7 % of incidence**, up from **73.7 %** last run — the epidemic is now being drained marginally faster than it is fed, which is exactly why the pool flattened.
Implied mean residence = 2090/50.7 = **41.2 days**. At the 48.36 % apparent CFR, the pool commits roughly 0.4836 × 2090 ≈ **1,010 further deaths**. For scale: a death curve declining from 28.9/day at r = −0.0148/day yields 28.86 × (1 − exp(−0.0148 × 29))/0.0148 ≈ **683 deaths** over the next 29 days — comfortably inside the committed 1,010. **So the pool does not force deaths upward; it sets a floor under them and guarantees they cannot collapse to near-zero within the window.** This is the specific arithmetic behind a high death `plateau`.

**(f) Investigation volume — still dark.** `national_suspected_cases_under_investigation` is frozen at **13393 (2026-08-04)**, now **53 days stale**; the last value anywhere is 14673 (08-05). The direct effort/yield decoupling test remains retired. What survives is the *level*: a ~14,700-deep backlog of investigations remains nominally available for conversion into confirmations — a live `reacceleration` artefact channel I cannot monitor.

**(g) Suspected-case columns remain unusable.** `national_cumulative_suspected_cases` is non-monotone despite its name (a periodic count) and frozen since 08-04; `national_cumulative_suspected_deaths` is stale at 2026-07-11.

### 4.6 Data-quality problems found this run — three of them, all flagged

**(i) A grid-parse shift on 09-23 / 09-24 / 09-25 that corrupts the isolation proxy.** `insp_gap_fallbacks` records `national_cumulative_recovered_cases` = **"70"** (09-23), **"56"** (09-24), **"43"** (09-25). Recovered stood at 1951 on 09-22, so these are impossible as recoveries. **They are exactly the daily new-confirmed-case increments for those three dates (70, 56, 43).** The parser is reading a *"new cases today"* cell into the recovered slot, which means the SitRep grid layout changed at n°132. The combined CSV correctly leaves recovered blank on those days. **The consequence is that the `national_suspected_cases_in_isolation` values printed on the same three days — 453, 446, 474, a >50 % collapse from 885 on 09-22 — are of uncertain provenance and may be a different indicator entirely.** I therefore compute all yield and pool arithmetic to **09-22** only and exclude 09-23 → 09-25 isolation from the effort proxy. Cases and deaths on those days are unaffected (they come from the cases/deaths grid indicators, which parsed cleanly and produce increments in the normal band). **This is a real loss: last week's decisive discriminator is half-blinded this week**, and if that stock collapse is genuine it would mean case-finding effort halved and a material part of the measured decline is falling ascertainment. That possibility is priced into `plateau`, not into `continued_trend`.

**(ii) A retrospective supersession inside the anchor window — the first in seven runs.** `outdated_INSP_reports.csv` gained `2026-09-22_n131_INSP_report.pdf` (moved 2026-09-26, superseded by a re-issued post). The 09-22 values now in the CSV (7820 / 3779) come from the re-issued report. The block endpoints I use are 09-12, 09-19 and 09-26, so **no block boundary sits on 09-22** and the block arithmetic is unaffected — but this is in-repo proof that a revision is in flight in the anchor fortnight, and it cuts confidence in the exact level (not the direction).

**(iii) A retrospective deletion at 09-16.** The prior run recorded 09-16 deaths = 3605; the current CSV has **09-16 deaths blank**. The mirror has since advanced to 09-21, so this is a withdrawal, not an overwrite. It forces 09-17 to span two days in the daily death series (62 over 2 days = 31/day) and it removes 09-16 from the pool table. **None of my block endpoints is 09-16**, so the death block arithmetic is unaffected.

Carried forward unchanged from prior runs: 2026-08-06 corrupt as originally parsed (mirror value 4120 used); 2026-08-05 carries only investigations = 14673; 08-12/08-13/08-14 had deaths in the recovered slot and the CSV carries repaired values; the **2026-07-22 dump** (+369 cases, +236 deaths) is excess-adjusted (−276 / −191) in any window that spans it — none used here does.

### 4.7 Confounder assessment — is the decline real, and how fast is it?

**Tests passed (evidence the decline is genuine):**
1. **Two full, gapless weeks**, not one partial block. Report numbering n°127 → n°135 covers 09-18 → 09-26 with no missing number.
2. **Magnitude: 4.13 SD** below the plateau-era block mean, on a yardstick fixed *before* the data arrived. The incremental second week alone is 1.76 SD.
3. **All four windows negative on both metrics** — the sign-agreement clause that failed last week now passes.
4. **Broad-based:** all seven weekdays down, five by 20–50 %; the three lowest daily prints of the post-July phase all fall in this week.
5. **Not a weekend artefact:** Sunday 09-20 (−15 %) is the *least* depressed day of the week.
6. **Recoveries flat at 24–27/day** while confirmations fell 29 % ⇒ no general SitRep slowdown.
7. **CFR flat (+0.0067 pt/day)** ⇒ no backfill or reverse-backfill distorting either metric.
8. **Yield at a series low (0.0556, −24.5 %) on a stock down only 5.9 %**, and the weekday composition of the comparison biases *against* the finding.
9. **Deaths corroborate independently** on every window, and the unresolved pool has flattened with resolution at 102.7 % of incidence.
10. **Epidemiologically timely.** Month five; **8,067** confirmed cases; a peak block of 93.0/day in mid-August; four months of accumulated response and real susceptible depletion in the index zones.
11. **No dump anywhere in the block** (max 78 cases, 49 deaths vs dump precedents of 369 and 172).

**Tests failed or unresolvable (evidence for caution):**
12. **Two blocks, not three** — my original relabel clause is still not literally met; I replaced it (§3) rather than ignoring it, and record that replacement for scoring.
13. **The decline is decelerating** on three independent readings (§4.4). This is the dominant near-term uncertainty and the direct basis for `plateau` at 0.24–0.31.
14. **The effort proxy is half-blinded** by the 09-23 grid shift (§4.6(i)). If the 453/446/474 isolation values are genuine, effort halved and part of the decline is falling ascertainment.
15. **A supersession is in flight at 09-22** and a deletion occurred at 09-16 — the recent block is not fully settled.
16. **09-26 printed the week's high on both metrics** (78 cases, 49 deaths). Defused arithmetically above, but it is the one day pointing the other way.
17. **Dump channel still live:** two documented dumps in eleven weeks, a ~14,700-deep convertible investigation backlog, and its monitoring column 53 days stale.
18. **Anchor is 3 days stale**, so the +1 horizon is 8 days of pure forecast.
19. **No onset-date curve, no geographic granularity, no tests-performed series, no positivity series.** Onset curves typically turn 1–2 weeks *before* reporting curves, so if this is genuine the true turn is already ~2–3 weeks old; conversely, extension into a fresh health zone is invisible in a national-only series until it prints.

**Intervention effects supportable within the window.** There is **no in-repo series for any intervention** — no vaccination, treatment, bed-capacity, burial or contact-tracing counts appear anywhere under `data/processed/`. The only quantitative proxy for response effort is `national_suspected_cases_in_isolation`, and it is the one this run half-lost. At the population-health level, the licensed Ebola vaccine and monoclonals are Zaire-species-specific and therefore do not cover Bundibugyo virus (declared non-repo qualitative input, §1), so **no pharmaceutical intervention effect is supported by the evidence within the forecast window**. The decline is most consistent with non-pharmaceutical control — case-finding, isolation, contact tracing and safer burial practice — combined with susceptible depletion in the index zones. That matters for the *shape*: outbreaks brought down this way characteristically decelerate onto a long tail of hard-to-reach chains rather than collapsing, which is the principal structural argument for a substantial `plateau` mass.

**Resolution.** Eleven passes against one replaced clause and a set of second-order cautions. **P(the two-week fall reflects a genuine decline in transmission rather than a reporting phenomenon) ≈ 0.85**, up from ≈0.60–0.65 last week — driven by the second confirming week, the all-window sign agreement, the repeat pass of the recoveries and CFR tests, and the pool flattening. **P(the decline continues at roughly the current rate through +1) is a separate and much less certain question**, because of the deceleration (13) and the half-blinded effort proxy (14).

### 4.8 Framing — what "now" is, and what therefore counts as a change

> **Anchor regime (cases) = DECLINE.** Trailing-7 **56.4/day at 2026-09-26**; blocks **85.1 → 67.4 → 56.4**; current-phase r = **−0.0294/day**; Rt proxy **0.66** (Tg = 14 d; 0.63–0.70 over Tg = 12–16); halving **23.6 days**; **4.13 SD** below the plateau-era block mean; all four windows negative; **decelerating** (week ratios 0.79 → 0.84).
>
> **Anchor regime (deaths) = DECLINE.** Blocks **42.9 → 32.0 → 28.9/day**; current-phase r = **−0.0283/day**; Rt-equiv **0.67**; halving 24.5 days; **2.75 SD** below the plateau mean; all four windows negative; **decelerating faster than cases** (week ratios 0.75 → 0.90). Unresolved pool **2,090 and flat**, committing ~1,010 further deaths.

Because the anchor is now a decline, the regimes must be **slope-based**, not level-based. Operationalised on the trailing-7 rate and its slope at the horizon, measured over a gapless week:

| Regime | Operational definition at the horizon | Central band, cases (trailing-7/day) |
|---|---|---|
| `continued_trend` | the decline **persists**, at roughly the current rate or a modestly decelerating version of it: sustained **r between about −0.012 and −0.050/day** | +1 ≈ 40–52; +2 ≈ 29–46; +3 ≈ 21–41; +4 ≈ 15–37 |
| `plateau` | the decline **substantially stops**: \|r\| ≲ 0.008/day sustained, incidence levelled off near the current rate (or at a new shelf reached early in the window and then held). Also the net home of any path that dips and rebounds, or rises and falls back | +1 ≈ 52–66; +2 ≈ 46–62; +3 ≈ 41–60; +4 ≈ 37–58 |
| `peak_decline` | a **clear peak followed by sustained decline** that is a *change* on an already-declining anchor: either the decline **steepens markedly** (sustained r < ~−0.050/day) into an unambiguous collapse, or a fresh local peak forms inside the window and is followed by a decisive fall well below the continued-trend path | +1 ≲ 40; +2 ≲ 29; +3 ≲ 21; +4 ≲ 15 |
| `reacceleration` | the decline **reverses**: sustained r > ~+0.010/day with the trailing-7 back above ~**70/day**, from renewed transmission, geographic extension, or a backlog/reconciliation dump printing as a surge | +1 ≳ 66; +2 ≳ 62; +3 ≳ 60; +4 ≳ 58 |

**Two stated sensitivities, not buried.**
- **`continued_trend` and `peak_decline` are now partially degenerate**, separated only by *how steep* the decline is. Their sum — **P(decline still running at the endpoint) = 0.67 / 0.63 / 0.59 / 0.57** on cases and **0.65 / 0.60 / 0.56 / 0.53** on deaths — is far more robust than either cell alone, and is the number I would quote if asked for one.
- **The `continued_trend` / `plateau` boundary is where nearly all the uncertainty lives.** It turns entirely on whether the observed deceleration (week ratios 0.79 → 0.84; last-3-day slope −0.0125/day) continues to ~0.88 (still `continued_trend`) or to ~0.97 (`plateau`). Eight days of 7.6 %-CV block noise can easily blur that.

### 4.9 Balance of forces and the resulting numbers

#### Cases

**Toward `continued_trend` (0.55 → 0.41)** — the modal cell at every horizon. Two gapless weeks at a cumulative 4.13 SD; all four windows negative; Rt proxy 0.66, well below 1 at any plausible generation interval; the artefact battery (recoveries, CFR, report continuity, weekday breadth, dump check) passing on a **second** independent week; yield at a series low on near-flat effort; the unresolved pool flattening with resolution at 102.7 % of incidence — the epidemic is now draining faster than it is fed. Epidemics at Rt ≈ 0.66 sustained across two generation intervals overwhelmingly keep declining over the following 1–4 weeks. Highest at +1 (**0.55**) where 8 days of momentum is nearly deterministic, decaying to **0.41** at +4 because holding one specific slope band for 29 days is intrinsically less likely than for 8.

**Toward `plateau` (0.24 → 0.31)** — the second-largest cell throughout, and rising. Four distinct supports: (i) the decline is **measurably decelerating** on three independent readings (§4.4), and simple extrapolation of the ratio sequence lands the +1 week at ~49.6/day, near the `continued_trend`/`plateau` boundary; (ii) **no species-matched licensed pharmaceutical is available** for Bundibugyo virus, so control rests on case-finding, isolation and burial practice, which characteristically produce a step down onto a long tail of hard-to-reach chains rather than a collapse — and 56/day is still substantial national incidence with a lot of epidemic left; (iii) the **effort proxy is half-blinded** — if the 09-23 → 09-25 isolation values (453/446/474) are genuine rather than a grid-shift artefact, case-finding effort halved and a meaningful share of the measured decline is falling ascertainment, which resolves as a plateau in true incidence; (iv) a ~14,700-deep investigation backlog and a 2,090-case unresolved pool both argue there is unfinished business keeping incidence pinned well above zero. **Rises across horizons (0.24 → 0.31)** because the longer the lead, the more likely a decelerating decline has run into its floor.

**Toward `peak_decline` (0.12 → 0.16)** — small **because the peak has already happened** (trailing-7 peaked 85.14 on 09-12) and this cell now requires a *further* marked steepening, r < ~−0.050/day, or a fresh peak-and-decisive-fall inside the window. Supported by: resolution exceeding incidence, which if sustained compounds; the possibility that the true (onset-date) turn is 1–2 weeks older than the reported curve shows, so the reported decline may still be steepening toward its true rate; and the historical tendency of well-controlled chains to extinguish in clusters. Countered by the observed deceleration, which points the opposite way. Rises only mildly across horizons (0.12 → 0.16) because distinguishing "steeper" from "same" needs a longer baseline, and because 29 days gives a compounding collapse room to become visible.

**Toward `reacceleration` (0.09 → 0.12)** — floored, not zeroed. Channels: the **dump channel** (two documented catch-up dumps in eleven weeks; a ~14,700-deep convertible investigation backlog whose monitoring column is 53 days stale; a supersession already in flight at 09-22); the possibility that the 09-23 → 09-25 isolation collapse reflects a **results bottleneck** that releases in a burst; **geographic extension** into a fresh health zone, invisible in a national-only series until it prints; and the one contrary datum, **09-26 printing the week's high on both metrics**. Held low because Rt ≈ 0.66 and a flattening pool make genuine resurgence within four weeks unlikely, so this cell is mostly artefactual. Rises gently (0.09 → 0.12) as the genuine-extension channel strengthens with lead time while the artefactual channel stays roughly constant per unit time.

| Cases | +1 (10-04) | +2 (10-11) | +3 (10-18) | +4 (10-25) |
|---|---|---|---|---|
| `continued_trend` | **0.55** | **0.49** | **0.44** | **0.41** |
| `plateau` | 0.24 | 0.27 | 0.30 | 0.31 |
| `peak_decline` | 0.12 | 0.14 | 0.15 | 0.16 |
| `reacceleration` | 0.09 | 0.10 | 0.11 | 0.12 |
| **`any_substantial_change`** | **0.45** | **0.51** | **0.56** | **0.59** |

#### Deaths

The death series is in the same regime with the same sign, and its change probabilities are set **marginally above** cases at every horizon (0.46/0.53/0.58/0.62 vs 0.45/0.51/0.56/0.59) — **an inversion of last week's ordering**, for three specific reasons:

1. **Deaths are the noisier series** (block CV **12.1 %** vs **7.6 %**; SD 5.24 vs 6.24/day on a much smaller mean). Because the regimes are defined on the *reported* series, higher noise genuinely raises the chance that the endpoint reads as a different regime.
2. **The death decline has decelerated far more sharply than the case decline** — week ratios **0.747 → 0.902** (a −9.8 % second week) versus **0.792 → 0.837** for cases. The death curve is already closer to flat, so `plateau` is correspondingly nearer.
3. **The 2,090-case unresolved pool commits ~1,010 further deaths** at a 48.36 % apparent CFR (~35 days of output at the current 28.9/day), setting a hard floor under the death curve. It no longer pushes deaths *up* — the pool has stopped growing (+0.27 %/day) and resolution now exceeds incidence — but it makes a **death plateau more mechanically likely than a case plateau** at every horizon, which is why death `plateau` (0.25 → 0.34) is set above case `plateau` (0.24 → 0.31) and the gap widens with horizon.

Offsetting these, and the reason death `continued_trend` is nearly as high as cases at +1: the case decline through 09-26 is **already in the bank** and, at a measured case-to-death lag of roughly 0–7 days (trailing-7 cases peaked 09-09, deaths 09-12 — a 3-day lag, plausible at ~48 % apparent CFR where many confirmations occur close to death), it mechanically commits a continued death decline into early October regardless of what transmission does now. Death `peak_decline` (0.11 → 0.15) is held just **below** the case value because the committed-death pool arithmetic makes a *steeper* sustained death collapse the hardest of all the outcomes to achieve. Death `reacceleration` (0.10 → 0.13) is set just **above** the case value because deaths carry an extra artefactual channel — reconciliation/backfill of death registrations, with a documented +236 precedent on 2026-07-22 — even though the flat CFR says none is currently in flight.

| Deaths | +1 (10-04) | +2 (10-11) | +3 (10-18) | +4 (10-25) |
|---|---|---|---|---|
| `continued_trend` | **0.54** | **0.47** | **0.42** | **0.38** |
| `plateau` | 0.25 | 0.29 | 0.32 | 0.34 |
| `peak_decline` | 0.11 | 0.13 | 0.14 | 0.15 |
| `reacceleration` | 0.10 | 0.11 | 0.12 | 0.13 |
| **`any_substantial_change`** | **0.46** | **0.53** | **0.58** | **0.62** |

---

## 5. Prior-vs-now delta

| Cell | Prior (2026-09-22) | Now (2026-09-29) | Driver |
|---|---|---|---|
| Anchor | 2026-09-18, 7614 / 3676 | **2026-09-26, 8067 / 3901** | Series advanced 8 days; mirror to 09-21, INSP n°132–n°135 for 09-23 → 09-26 |
| Case regime label | "plateau at ~80/day with a fresh downward break in progress" | **"DECLINE, r = −0.0294/day, Rt ≈ 0.66, trailing-7 56.4/day, decelerating"** | Second gapless confirming week; 4.13 SD; all four windows negative (2-wk/3-wk sign disagreement resolved) |
| Cases `continued_trend` | 0.36 / 0.31 / 0.28 / 0.26 | **0.55 / 0.49 / 0.44 / 0.41** | **Definitional**: the cell now means "the decline persists", which is the modal outcome. Not a reversal of view |
| Cases `peak_decline` | 0.32 / 0.37 / 0.41 / 0.44 | **0.12 / 0.14 / 0.15 / 0.16** | **Definitional**: the peak has already occurred, so this cell now requires a *further* marked steepening. Not a weakening of the decline signal |
| Cases `plateau` | 0.22 / 0.21 / 0.20 / 0.19 | **0.24 / 0.27 / 0.30 / 0.31** | Raised and re-sloped upward: the decline is measurably decelerating, and a non-pharmaceutically controlled filovirus outbreak characteristically settles onto a long tail |
| Cases `reacceleration` | 0.10 / 0.11 / 0.11 / 0.11 | **0.09 / 0.10 / 0.11 / 0.12** | Broadly held; marginally cut at +1/+2 (a second confirming week), marginally raised at +4 (lead time) |
| Cases `any_substantial_change` | 0.64 / 0.69 / 0.72 / 0.74 | **0.45 / 0.51 / 0.56 / 0.59** | Falls **only** because the baseline moved: the change that was being forecast last week has now *occurred* and become the baseline |
| **P(decline still running at endpoint)** = `continued_trend`+`peak_decline` | 0.68 / 0.68 / 0.69 / 0.70 (as then defined, ≈ plateau-persists + decline) | **0.67 / 0.63 / 0.59 / 0.57** | The comparable robust quantity; it is *stable*, confirming that the CSV's apparent swing is definitional, not a change of view |
| Deaths `any_substantial_change` | 0.58 / 0.64 / 0.68 / 0.71 (**below** cases) | **0.46 / 0.53 / 0.58 / 0.62 (above cases)** | Ordering inverted: under a declining anchor the lag + committed-death pool make deaths more likely to *arrest first*, and deaths are the noisier series |
| Data quality | Zero revisions, 3 superseded reports | **One supersession (09-22 n°131), one deletion (09-16 deaths), one grid-parse shift (09-23→25)** | First revisions in flight in three runs; the isolation effort proxy is half-blinded |

---

## 6. Leading indicators (what would move this forecast most)

1. **The complete Sun–Sat week 09-27 → 10-03 against the 56.4/day block.** Below ~**46/day** ⇒ the decline is holding or steepening ⇒ move ~0.05 from `plateau` into `continued_trend`/`peak_decline` and consider a third consecutive negative block as final confirmation. **50–58/day** ⇒ the deceleration has become an arrest ⇒ move ~0.08–0.10 from `continued_trend` into `plateau` at every horizon. Above ~**66/day** ⇒ a genuine reversal ⇒ raise `reacceleration` sharply. Any single day > ~200 is a reconciliation dump, **not** a turn (precedents 07-22 +369, 08-09 +172).
2. **Whether 09-26's 78 was noise or the start of a rebound.** Watch 09-27 → 09-29. Two or more consecutive days ≥ 75 would be the first real evidence for `reacceleration` since mid-September.
3. **`national_suspected_cases_in_isolation` and whether the grid parse repairs itself.** If 09-27+ prints values back near ~850–900, the 453/446/474 run was a parse artefact ⇒ the effort proxy is restored and the decline read strengthens ⇒ cut `plateau` by ~0.04. If they stay near ~450, **case-finding effort really has halved** ⇒ a large share of the measured decline is falling ascertainment ⇒ move ~0.08 from `continued_trend` into `plateau`. Equally diagnostic: whether the `recovered` slot stops carrying the daily new-case number.
4. **Recoveries (24.0/day at 09-19→09-22).** The test that has now separated "real decline" from "SitRep slowdown" twice. If recoveries now collapse alongside cases and deaths, the common-reporting-driver hypothesis revives and `continued_trend` should be cut by ~0.08 in favour of `plateau`.
5. **Unresolved pool (2,090 at 09-22, +0.27 %/day; resolution 102.7 % of incidence).** If it now **falls**, the death floor is lifting ⇒ raise death `continued_trend`/`peak_decline` by ~0.04. If it resumes growing above ~+0.7 %/day, deaths will be held up mechanically ⇒ raise death `plateau`.
6. **Apparent CFR (48.36 %, +0.0067 pt/day).** Holding near 48 % ⇒ the proportional case/death fall is undistorted. A renewed climb > ~0.10 pt/day ⇒ death backfill resumed ⇒ discount any death rebound as artefactual. A fall below ~47.5 % ⇒ deaths under-reported relative to cases ⇒ discount the death decline specifically.
7. **Weekly block log-ratio trajectory.** Cases +0.176 → −0.134 → −0.077 → +0.066 → +0.057 → **−0.233 → −0.178**; deaths +0.185 → −0.140 → −0.165 → −0.018 → +0.129 → **−0.292 → −0.103**. A third consecutive negative case ratio completes even the *original* three-block standard; a ratio above ~−0.02 signals the arrest.
8. **Further entries in `outdated_INSP_reports.csv` (now 4, after the 09-22 n°131 supersession) and whether the mirror advances past 09-21 and confirms or revises the PDF-only days 09-22 → 09-26.** An upward revision to those five days would shrink the measured decline directly. This is where the anchor is most likely to move.
9. **`national_suspected_cases_under_investigation` (13393, 53 days stale).** If it resumes, the direct effort/yield decoupling test becomes usable again and would largely settle indicator 3.
10. **Sundays.** 09-13 = 58, 09-20 = 61 against a Sunday mean of 71.75. A Sunday 09-27 near 45–50 confirms the decline is still compounding; near 60–65 confirms the arrest.

---

## 7. Key uncertainties

- **Whether the decline continues or arrests is now the whole question** — that the fall is genuine is no longer seriously in doubt (P ≈ 0.85), but its *persistence* is, and the deceleration (week ratios 0.79 → 0.84 on cases, 0.75 → 0.90 on deaths; trailing-7 flat over the last three days) is real and measured, not conjectural.
- **The 09-23 → 09-25 grid shift cost me last week's decisive discriminator.** The isolation values 453/446/474 either are a parse artefact (in which case the decline read is unchanged) or represent a halving of case-finding effort (in which case a large share of the measured decline is falling ascertainment and `plateau` is badly under-weighted). The co-occurring corruption of the `recovered` slot — which carries the daily new-case figure on exactly those three dates — makes the artefact reading more likely, but I cannot confirm it, and it is the single largest unpriced risk in this forecast.
- **`continued_trend` and `peak_decline` are partially degenerate** under a declining anchor, separated only by steepness. Their sum (**0.67 / 0.63 / 0.59 / 0.57** on cases) is the robust quantity.
- **`continued_trend` versus `plateau` is where nearly all the probability mass is genuinely uncertain**, and it turns on a distinction (r ≈ −0.016/day vs r ≈ 0/day) that eight days of 7.6 %-CV noise can easily blur.
- **A supersession is in flight at 09-22 and a deletion occurred at 09-16** — the first retrospective changes in three runs. The direction of the read is robust to both (neither sits on a block endpoint), but the exact level is not fully settled.
- **The last five anchor days (09-22 → 09-26) are PDF-grid parses**, from a report series whose grid layout demonstrably changed at n°132. Cases and deaths on those days parsed into the normal increment band, and the earlier PDF islands were later vindicated by the mirror, but this is where the anchor is most likely to move.
- **Dump risk.** Two documented catch-up dumps in eleven weeks and a ~14,700-deep convertible investigation backlog frozen for 53 days. This is essentially the entirety of the 0.09–0.13 `reacceleration` floor.
- **Deaths and cases fell almost in lockstep** (−33.7 % vs −32.7 %, CFR flat). At ~48 % apparent CFR with a short confirmation-to-death interval this is epidemiologically expected, but it is also what a common reporting driver would look like. The recoveries test is what argues against the latter; I leave the residual ambiguity unresolved rather than forcing it.
- **The Rt proxy depends on an assumed 14-day generation interval** (general knowledge, not in-repo). The Tg = 12–16 band gives Rt = 0.63–0.70 — sub-1 throughout, so the qualitative conclusion is not sensitive to the assumption, but the *speed* implied for projection is.
- **No onset-date curve, no geographic granularity, no tests-performed series, no positivity series, and no intervention series of any kind.** If this decline is genuine the true turn is already ~2–3 weeks old and the reported curve is lagging it; conversely, extension into a fresh health zone is invisible until it prints nationally.

---

## 8. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 8 cells: cases 0.55+0.45, 0.49+0.51, 0.44+0.56, 0.41+0.59; deaths 0.54+0.46, 0.47+0.53, 0.42+0.58, 0.38+0.62. **All = 1.00** ✓
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: cases 0.24+0.12+0.09 = 0.45 ✓, 0.27+0.14+0.10 = 0.51 ✓, 0.30+0.15+0.11 = 0.56 ✓, 0.31+0.16+0.12 = 0.59 ✓; deaths 0.25+0.11+0.10 = 0.46 ✓, 0.29+0.13+0.11 = 0.53 ✓, 0.32+0.14+0.12 = 0.58 ✓, 0.34+0.15+0.13 = 0.62 ✓
- All probabilities in **[0,1]**, to 2 decimals; no 0.00 and no 1.00 anywhere ✓
- Each regime read as the **net change in new confirmed cases / new confirmed deaths at the endpoint versus the anchor trajectory** (§4.8), never on the cumulative series; **no monotonicity forced** — `continued_trend` falls while `plateau` and `peak_decline` rise, and death `plateau` overtakes case `plateau` from +1 onward ✓
- **Row count: 2 metrics × 5 events × 4 horizons = 40 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`; `country` = `DRC` on every row ✓
- **Anchor: 2026-09-26 — 8067 cumulative confirmed cases, 3901 cumulative confirmed deaths** (INSP SitRep n°135; mirror corroborating to 09-21 at 7773 / 3759). `days_from_anchor` = **8 / 15 / 22 / 29** ✓
- Horizons are the first four Sundays strictly after forecast_date: **2026-10-04 / 10-11 / 10-18 / 10-25**, verified in-repo via `dashboard_as_of_text` "Tuesday, 28 July 2026" + `dashboard_updated_relative` "Updated 63 days ago" ⇒ 2026-07-28 + 63 = 2026-09-29, 63 = 9 × 7 ⇒ 2026-09-29 is a Tuesday ✓
- **Prior scored** (§3): the 2026-09-22 +1 horizon resolved to `peak_decline` (trailing-7 56.4/day, below the pre-committed ~63/day band, r = −0.029/day), which the prior held at 0.32 against a modal 0.36 on `continued_trend`, which did not occur. Consequences recorded and acted on: the anchor relabelled to `decline`, the three-block relabel clause replaced by a stated 4 SD / two-block criterion, `continued_trend` redefined slope-wise, and the cases-vs-deaths ordering inverted ✓
- **Reporting artefacts assessed, not discounted** (§4.5–4.7): report numbering gapless n°127 → n°135 across both decline weeks; no dump (max +78 cases, +49 deaths vs precedents +369/+236); CFR flat at +0.0067 pt/day ⇒ no backfill; recoveries flat at 24–27/day ⇒ no general SitRep slowdown; three new data-quality defects found and handled — a **grid-parse shift at n°132–n°134** putting the daily new-case figure in the `recovered` slot and casting doubt on the isolation values 453/446/474 (excluded from the proxy, priced into `plateau`), a **supersession of the 09-22 report n°131**, and a **deletion of the 09-16 death value**; none of the three sits on a block endpoint ✓
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json` (calendar only), or `reasoning/2026-09-22_turning-point-forecast.md` / `forecasts/turning_points/2026-09-22.csv` (prior probabilities, pre-committed SDs and thresholds, prior recorded values for the revision check, dump adjustments). The only non-repo inputs are the two declared qualitative ones in §1 ✓
- All arithmetic performed by hand and shown; **no code was written or executed** ✓
