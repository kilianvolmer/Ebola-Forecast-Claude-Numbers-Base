# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-15 (supplied by run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-09-15.csv` (80 data rows + header; 40 rows/country). No `_v2` suffix needed — `Glob forecasts/turning_points/*.csv` returned only `2026-07-28`, `2026-08-04`, `2026-08-11`, `2026-08-18`, `2026-08-25`, `2026-09-01`, `2026-09-08`.
**Prior companion:** `reasoning/2026-09-08_turning-point-forecast.md` — used as a **prior to update, not to copy**.

> **Headline: the plateau is confirmed, and it has re-established at a slightly *higher* level. The mid-August "peak" is looking less and less like a peak.** A full seven new DRC days (2026-09-06 → **2026-09-12**) arrived with **no revision anywhere in the historical series** — the first fully stable run — and with gapless INSP report numbering n°107 (08-29) → **n°121 (09-12)**. The trailing-7 confirmed-case rate has risen a second consecutive week, **80.4/day (09-05) → 85.1/day (09-12)**, and non-overlapping weekly blocks now read **78.0 → 93.0 → 81.3 → 75.3 → 80.4 → 85.1**. Fitting a log-linear trend through those **six** weekly blocks gives **r = −0.0003/day, Rt proxy ≈ 1.00** with a quantified weekly noise SD of **7.6 %** — an arithmetically textbook plateau at a mean of **82.2 cases/day**. Deaths have followed one week behind: blocks **43.3 → 52.1 → 45.3 → 38.4 → 37.7 → 42.9**, the last week **+13.8 %**, six-block trend **r = −0.0048/day**. The rebound is **organic, not a dump**: the largest daily increment in the new block is 99 (09-09) against a non-dump all-time maximum of 117, and apparent CFR moved only **48.08 % → 48.26 %** (+0.026 pt/day), so the death rise is lagged real mortality, not backfill. But the rebound is also **decelerating**: like-for-like Mon–Sat blocks rose **+10.2 %** last week and only **+2.0 %** this week, and the trailing-7 has sat flat in **81.6–85.7** for the last seven days. Net verdict: **the anchor regime stays `plateau`, now at ~85/day; the downward tilt I carried last week is gone, and the balance of break-risk has flipped from down to up.** Uganda has had **zero new dated information for a seventh consecutive run**; `dashboard_updated_relative` has advanced to **"Updated 49 days ago"** and `total_persons_tested` is frozen at 3525 for a third run.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

`Glob data/**/*` returns exactly six files; all six were consulted (the DRC metadata JSON was Grep'ed for the provenance keys and its head and fallback blocks read in full), plus the newest prior companion and the prior CSV header/format.

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-deaths / suspects-in-isolation / suspects-under-investigation, daily, 2026-05-14 → **2026-09-12** (114 dated rows; **7 new dates** since the prior run: 09-06 → 09-12; **zero revisions** to any earlier row) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE mirror `latest_date` = **2026-09-10** for cases (**7022**), deaths (**3398**), recovered (**1671**), isolation (**837**). 09-11 and 09-12 come from INSP SitRep PDF grid fallbacks: **n°120 = 09-11** (cases 7113, deaths 3437 only) and **n°121 = 09-12** (cases 7200, deaths 3475, plus a corrupt recovered value "7"). Suspected-cases and under-investigation mirrors **still frozen at 2026-08-04** (270; 13393); suspected-deaths still stale at **2026-07-11** (91). `insp_parser_preferred_overrides` unchanged (08-08, 08-25) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **byte-unchanged for a seventh consecutive run**; `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dashboard snapshots (2026-07-21, 2026-07-28), **byte-identical to last run**: cases 20, deaths 2, recoveries 18, admissions 0, active contacts 0, contacts completed 821 / listed 831, imported 15, local 5, alerts verified 594 / total 604, travellers screened 5465 (inbound 2105 / outbound 1714), `total_persons_tested` 2482 → **3525**, still frozen at 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` still **2026-07-28** ("Tuesday, 28 July 2026"), `case_series_end` 2026-07-28, 66 rows, cases 20, `latest_total_persons_tested` **3525**. `dashboard_updated_relative` has moved "42 days ago" → **"Updated 49 days ago"** |
| `data/processed/outdated_INSP_reports.csv` | Still exactly 3 superseded SitReps (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19) — no new entries for a **fifth** consecutive run; in-repo proof the series *can* be retrospectively revised, but no revision is in flight |

**Source authority / reconciliation.** DRC has a single authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror (through **2026-09-10** on all four core columns) and direct SitRep PDF-grid fallbacks (09-11, 09-12). Per the "trust the more authoritative source" rule I use the mirror wherever it exists and the INSP PDF only for the two days beyond it. **The two channels cross-check cleanly at the seam**: mirror 09-10 = 7022, PDF 09-11 = 7113 (+91), PDF 09-12 = 7200 (+87) — both increments sit squarely inside the recent daily band (56–99). Uganda has one source (national dashboard). No aggregator is used; **every weekly figure below is a difference of the same daily cumulative column**, so no WHO-weekly/daily mixing occurs; the two countries are never combined.

**Calendar / week-ending verification — and one discrepancy with the run context, flagged.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_text` = **"Tuesday, 28 July 2026"** and `dashboard_updated_relative` = **"Updated 49 days ago"**. 2026-07-28 + 49 days = **2026-09-15**, and 49 = 7 × 7, so the in-repo evidence makes **2026-09-15 a Tuesday**, not the Monday named in the run context. (The prior run's "42 days ago" → 2026-09-08, also a Tuesday, is the same arithmetic one week earlier.) **This does not change the horizon set**: under either labelling the Sundays are 09-06, 09-13, **09-20**, 09-27, 10-04, 10-11, and 09-13 falls *before* forecast_date 09-15, so the first week-ending on/after forecast_date is **2026-09-20**. Sunday remains confirmed as the systematically low reporting day (§4.1), corroborating the Sunday week-ending convention.

**Horizons:** +1 = **2026-09-20**, +2 = **2026-09-27**, +3 = **2026-10-04**, +4 = **2026-10-11**.
`days_from_anchor`: DRC (anchor 2026-09-12) = **8 / 15 / 22 / 29**; Uganda (anchor 2026-07-28) = **54 / 61 / 68 / 75** (Jul 28 → Sep 20 = 3 + 31 + 20 = 54).

---

## 2. Countries included / excluded

**Included — DRC.** Large, active transmission, on a **high plateau** that has re-established slightly upward. **Anchor 2026-09-12: 7200 cumulative confirmed cases, 3475 confirmed deaths** (INSP SitRep n°121 grid; mirror corroborates through 09-10 at 7022 / 3398), 1671 recovered (09-10), 837 suspects in isolation (09-10).

**Included — Uganda.** **Anchor 2026-07-28: 20 cumulative confirmed cases, 2 deaths.** `local_cases` = 5 documents onward in-country transmission, so this is *not* a single imported/recovered case and is not excludable on that ground. But all 20 are resolved (18 recoveries + 2 deaths), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28. A **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is `reacceleration`.

**Excluded.** No third country appears anywhere under `data/processed/`, so there is no single imported/recovered case elsewhere to exclude on this run. Uganda's own 15 `imported_cases` are importations *into* an included country and are not grounds for exclusion (5 local cases followed them).

---

## 3. Data quality — the most stable run of the series

**Zero revisions.** Every DRC value for 08-22 → 09-05 recorded in the prior companion is **byte-identical** in the current CSV (5514/2642, 5584/2680, 5656/2715, 5713/2744, 5794/2786, 5863/2824, 5945/2862, 6041/2911, 6100/2950, 6186/3007, 6250/3039, 6342/3072, 6436/3095, 6522/3134, 6604/3175). This is the first run in the series with **no** retrospective change of any kind. Consequence for the read: **the September rebound is not an artefact of restated history** — it is new incidence printed on an unchanged base.

**No repairs required for 09-06 → 09-10** (mirror): cases 6686, 6757, 6843, 6942, 7022; deaths 3226, 3267, 3310, 3349, 3398; recovered 1563, 1590, 1611, 1647, 1671; isolation 819, 813, 833, 823, 837 — all four columns present and strictly monotone.

**One corrupt value, correctly discarded.** `insp_fallback` for **2026-09-12** carries `national_cumulative_recovered_cases: "7"`. Recovered stood at 1671 on 09-10; a value of 7 is a grid mis-read. The combined CSV leaves recovered **blank** at 09-11 and 09-12 — the pipeline discarded it correctly and I use no recovered value after 09-10. This affects only the unresolved-pool and recovery arithmetic (§4.6), which I therefore compute to **09-10**, not 09-12. Cases and deaths at 09-12 are unaffected.

**Missing columns on the two PDF days.** 09-11 has cases + deaths only; 09-12 has cases + deaths (+ the corrupt recovered). Isolation stock therefore ends at 09-10, so the yield proxy is computed over windows ending 09-10.

**Gapless publication.** Report numbering runs n°107 = 08-29 … n°114 = 09-05 (prior run) … **n°120 = 09-11, n°121 = 09-12** — 15 consecutive report numbers for 15 consecutive days. The "gapless reporting week" rule adopted on 2026-08-18 (the rule that falsified the 2026-08-11 false turn) is **satisfied for the complete Mon–Sun weeks 31 Aug–06 Sep and 07–13 Sep less its final Sunday**.

Carried forward unchanged: **2026-08-06** corrupt as originally parsed, mirror value 4120 used; **2026-08-05** carries only investigations = 14673; **2026-08-07** is a grid-parse (4209 / 1916); 08-12 / 08-13 / 08-14 had deaths in the recovered slot and the CSV carries the repaired values; the **2026-07-22 dump** (+369 cases, +236 deaths in one day against neighbours of 50–125 and 32–51) is handled by removing its excess over a normal day (369 − 93 = **276** cases; 236 − 45 = **191** deaths) from any window that spans it.

---

## 4. DRC — dynamics read, with arithmetic

All figures are differences of cumulative columns in `DRC_numerical_data_daily.csv`.

### 4.1 Daily confirmed-case increments, 08-16 → 09-12 (no gaps, no interpolation)

76, 84, 103, 82, 85, 83, 56, 70, 72, 57, 81, 69, 82, 96, 59, 86, 64, 92, 94, 86, 82, **82, 71, 86, 99, 80, 91, 87**

**Dump check: negative.** The largest increment in the new block is **99 (09-09)**; the all-time non-dump maximum is 117 (08-11) and the two documented dumps were +369 (07-22) and +172 (08-09). Nothing in the new week approaches a backlog dump. The largest new death increment is 51 (09-06), against a death-dump precedent of +236. **The rebound is organic.**

By weekday over 08-17 → 09-12 (four cycles): Mon 84, 72, 86, 71 → **78.3**; Tue 103, 57, 64, 86 → 77.5; Wed 82, 81, 92, 99 → 88.5; Thu 85, 69, 94, 80 → 82.0; Fri 83, 82, 86, 91 → 85.5; Sat 56, 96, 82, 87 → 80.3; **Sun 70, 59, 82 → 70.3**. Overall mean over those 27 days = (7200 − 5021)/27 = 2179/27 = **80.7/day**. The Sunday deficit is **−13 %**, weaker than the −19 % measured last week, because **09-06 printed 82** — the first Sunday in the series at or near the weekly mean. That is the prior run's leading indicator #9 partially firing on the upside.

### 4.2 Non-overlapping 7-day blocks — the artefact-free spine of the read

| Block (7 days, cumulative endpoints) | Arithmetic | per day |
|---|---|---|
| 08-01 → 08-08 | 4294 − 3748 = 546 | 78.0 |
| 08-08 → 08-15 | 4945 − 4294 = 651 | **93.0 ← highest block** |
| 08-15 → 08-22 | 5514 − 4945 = 569 | 81.3 |
| 08-22 → 08-29 | 6041 − 5514 = 527 | **75.3 ← lowest block** |
| 08-29 → 09-05 | 6604 − 6041 = 563 | 80.4 |
| **09-05 → 09-12** | **7200 − 6604 = 596** | **85.1** |

Log-ratios: ln(93.0/78.0) = **+0.176**; ln(81.3/93.0) = **−0.134**; ln(75.3/81.3) = **−0.0767**; ln(80.4/75.3) = **+0.0655**; ln(85.1/80.4) = **+0.0569**. As daily r: **+0.0251, −0.0192, −0.0110, +0.0094, +0.0081**.

**The central new number: a log-linear fit through all six weekly block rates.** With block index t = 0…5 (7-day spacing), t̄ = 2.5, Σ(t−t̄)² = 17.5, and ln y = 4.3567, 4.5326, 4.3981, 4.3215, 4.3870, 4.4438:
Σ(t−t̄)·ln y = (−10.8918 − 6.7989 − 2.1991) + (+2.1607 + 6.5805 + 11.1096) = −19.8897 + 19.8508 = **−0.0389**.
Slope = −0.0389/17.5 = **−0.00222 per week** = **r = −0.00032 /day**. **Rt proxy = exp(−0.0045) = 1.00.**

**Quantified noise.** Block mean = 493.1/6 = **82.2/day**; deviations −4.2, +10.8, −0.9, −6.9, −1.8, +2.9; Σd² = 194.35; sample SD = √(194.35/5) = **6.23/day**, i.e. **CV = 7.6 %**. A weekly block must move more than ~**15 %** (2 SD) to be distinguishable from reporting noise. This week's move was **+5.9 %** — **0.8 SD**. Last week's was +6.8 % — 0.9 SD. **Neither week, individually, is evidence of a regime change.** Two in a row in the same direction is weak evidence; it is the main reason `reacceleration` rises this run but does not become modal.

### 4.3 Trailing-7 confirmed cases — the shape of the rebound

| Ending | Arithmetic | per day |
|---|---|---|
| 08-17 | 5105 − 4449 = 656 | **93.7 ← series high** |
| 08-28 | 5945 − 5458 = 487 | **69.6 ← trough** |
| 09-05 | 6604 − 6041 = 563 | 80.4 |
| 09-06 | 6686 − 6100 = 586 | 83.7 |
| 09-07 | 6757 − 6186 = 571 | 81.6 |
| 09-08 | 6843 − 6250 = 593 | 84.7 |
| 09-09 | 6942 − 6342 = 600 | **85.7** |
| 09-10 | 7022 − 6436 = 586 | 83.7 |
| 09-11 | 7113 − 6522 = 591 | 84.4 |
| 09-12 | 7200 − 6604 = 596 | **85.1** |

From the trough: 69.6 → 85.1 is **+22.3 % over 15 days**, r = ln(1.2227)/15 = **+0.0134/day**. But the **last seven trailing-7 values are flat**: 83.7, 81.6, 84.7, 85.7, 83.7, 84.4, 85.1 — mean **84.1**, range 81.6–85.7 (±2.4 %). **The catch-up climb ended around 09-08; the curve has been sitting on a new, higher shelf for a week.**

**Log-linear slope, 15 trailing-7 points 08-29 → 09-12** (t̄ = 7, Σ(t−t̄)² = **280**; Σ(t−t̄)·ln y = 124.2081 − 121.3482 = **+2.8599**): **r = +0.0102 /day**, Rt proxy = exp(0.143) = **1.15**, doubling time ln2/0.0102 = **68 days**.
**Same, last 8 points 09-05 → 09-12** (t̄ = 3.5, Σ(t−t̄)² = **42**; Σ(t−t̄)·ln y = 35.5086 − 35.2450 = **+0.2637**): **r = +0.0063 /day**, Rt proxy = **1.09**.
The 8-point slope being **below** the 15-point slope is the arithmetic signature of a **decelerating rebound**. (Both are fits through overlapping, strongly autocorrelated windows and are upper bounds, not growth estimates to extrapolate.)

### 4.4 Window-length structure

| Window | Arithmetic | r /day | Rt proxy |
|---|---|---|---|
| 1-week blocks | 85.1 vs 80.4 → ln(1.0585)/7 | **+0.0081** | 1.12 |
| 2-week | 08-29→09-12 = 1159/14 = 82.8 vs 08-15→08-29 = 1096/14 = 78.3 → ln(1.0575)/14 | **+0.0040** | 1.06 |
| 3-week | 08-22→09-12 = 1686/21 = 80.3 vs 08-01→08-22 = 1766/21 = 84.1 → ln(0.9547)/21 | **−0.0022** | 0.97 |
| 4-week | 08-15→09-12 = 2255/28 = 80.5 vs 07-18→08-15 = 2601/28 = 92.9, **dump-adjusted** 2325/28 = 83.0 → ln(0.9699)/28 | **−0.0011** | 0.98 |
| 6-block log-linear fit (§4.2) | 42 days | **−0.0003** | **1.00** |

**Every window from one to six weeks sits inside |r| < 0.009/day.** The ordering has flipped since last week: short windows are now positive and long windows slightly negative — the signature of a **recent upturn from a trough**, the mirror image of last week's pattern. Because the two are opposite in sign and both tiny, the honest central estimate is the six-block fit: **r ≈ 0, Rt ≈ 1.00**.

**Anchor regime = plateau at ~85 confirmed cases/day (six-week mean 82.2), no residual tilt in either direction, Rt proxy across estimators 0.97–1.15 centred ≈1.00–1.06.** Compared with last week's read, the shallow *downward* tilt I carried (−0.0061/day from the mid-August peak) **is gone**: the current level is only **8.5 %** below the highest block (85.1 vs 93.0), inside one SD of block noise.

### 4.5 Deaths

Daily death increments 08-16 → 09-12: 53, 42, 56, 40, 41, 49, 36, 38, 35, 29, 42, 38, 38, 49, 39, 57, 32, 33, 23, 39, 41, **51, 41, 43, 39, 49, 39, 38**.

**Non-overlapping 7-day death blocks:**

| Block | Arithmetic | per day |
|---|---|---|
| 08-01 → 08-08 | 1960 − 1657 = 303 | 43.3 |
| 08-08 → 08-15 | 2325 − 1960 = 365 | **52.1 ← highest block** |
| 08-15 → 08-22 | 2642 − 2325 = 317 | 45.3 |
| 08-22 → 08-29 | 2911 − 2642 = 269 | 38.4 |
| 08-29 → 09-05 | 3175 − 2911 = 264 | **37.7 ← lowest block** |
| **09-05 → 09-12** | **3475 − 3175 = 300** | **42.9** |

Log-ratios **+0.185, −0.140, −0.165, −0.0184, +0.1292**; as daily r **+0.0264, −0.0200, −0.0236, −0.0026, +0.01845**. The last week is **+13.8 %**.

**Six-block log-linear fit** (same design as §4.2; ln y = 3.7682, 3.9532, 3.8133, 3.6481, 3.6297, 3.7589): Σ(t−t̄)·ln y = 16.6657 − 17.2568 = **−0.5911**; slope = −0.0338/week = **r = −0.00483 /day**; **Rt-equiv = exp(−0.0676) = 0.94**; halving time ln2/0.00483 = **144 days**.
**Death block noise:** mean 43.3/day; deviations 0.0, +8.8, +2.0, −4.9, −5.6, −0.4; Σd² = 136.97; SD = √(136.97/5) = **5.23/day**, **CV = 12.1 %**. The +13.8 % week is **1.1 SD** — *inside* the noise band. Deaths are intrinsically the noisier series.

Other death windows: **2-week** 3475−2911 = 564/14 = 40.3 vs 2911−2325 = 586/14 = 41.9 → ln(0.9625)/14 = **−0.0027/day**; **3-week** 3475−2642 = 833/21 = 39.7 vs 2642−1657 = 985/21 = 46.9 → ln(0.8459)/21 = **−0.0080/day**; **4-week** 3475−2325 = 1150/28 = 41.1 vs 2325−930 = 1395/28 = 49.8 (dump-adjusted 1204/28 = 43.0) → ln(0.9551)/28 = **−0.0016/day**.
**Trailing-7 death slope, 15 points 08-29 → 09-12** (Σ(t−t̄)·ln y = 104.3456 − 103.1747 = **+1.1710**, Σ(t−t̄)² = 280): **r = +0.0042/day**, Rt-equiv **1.06**. **Last 8 points 09-05 → 09-12** (Σ = **+0.9315**, Σ(t−t̄)² = 42): **r = +0.0222/day**, Rt-equiv **1.36** — the steepest short-window death signal in a month, and the main reason death `reacceleration` is raised this run.

**Lag coherence check.** Deaths-to-cases ratio within the same block: 0.555, 0.560, 0.557, 0.510, 0.469, 0.504. With a **one-week lag** (deaths block vs previous cases block): 0.487, 0.472, 0.501, **0.534**. The case rebound printed in the block ending 09-05; the death rebound printed one block later, ending 09-12. **That is exactly the ~1-week lag expected, and it is strong evidence the death rise is real lagged mortality rather than a reporting event.**

**Read: deaths peaked in the week ending 08-15 at 52.1/day, fell 27.6 % to a 37.7/day floor, and have now rebounded 13.8 % to 42.9/day, tracking the case rebound one week behind. Over six blocks the death trend is r = −0.0048/day (Rt ≈ 0.94) — a plateau with a faint residual downslope, not a decline.**

### 4.6 Corroborating series (semi-independent of the confirmed-case count)

- **Apparent CFR — the death-backfill gauge, still quiet.** 47.02 % (08-15) → 47.91 % (08-22) → 48.19 % (08-29) → 48.08 % (09-05) → **48.26 % (09-12: 3475/7200)**. Climb rate over the last week: +0.18 pt / 7 d = **+0.026 pt/day**, against **+0.127 pt/day** during the mid-August backfill wave. **Deaths rose 13.8 % while cases rose 5.9 % and CFR moved only 0.18 pt — far too little for a backfill dump.** The death series remains a clean transmission signal and its rise must be read at face value.
- **Yield per suspect-in-isolation (the DRC positivity substitute; no test-positivity series exists).** Isolation stock 09-06 → 09-10: 819, 813, 833, 823, 837 (ends 09-10; §3). Window means: 08-22→08-28 = 5750/7 = **821.4**; 08-30→09-05 = 5689/7 = **812.7**; 09-04→09-10 = (817+851+819+813+833+823+837)/7 = 5793/7 = **827.6**. Confirmations per suspect-in-isolation per day: week to 08-21 **0.1147** → week to 08-28 **0.0847** → week to 09-05 **0.0989** → **week to 09-10 0.1011**. **The suspect stock is flat across all four windows (766 → 821 → 813 → 828, ±4 %) while yield fell 26 %, rebounded 17 %, and has now moved only +2.2 %.** Interpretation: the late-August trough was a **confirmation-throughput dip**; catch-up restored yield to ~0.10 by early September and **has now stopped**. This is the single most important discriminator this run — it says the current ~85/day is the *true* level rather than a continuing catch-up surge, which argues against extrapolating the rebound into `reacceleration`.
- **Unresolved pool** (cases − deaths − recovered, computed to 09-10 because recovered is unusable after that): 1764 (08-29), 1881 (09-05), **1953 (09-10)**. Growth 09-05 → 09-10: 1953/1881 = 1.0383 → r = ln(1.0383)/5 = **+0.0075 /day**. **Still growing, still a record.** At 48.26 % apparent CFR the pool commits roughly **0.4826 × 1953 ≈ 943 further deaths**. Resolution rate 09-05 → 09-10: deaths +223 and recoveries +123 = 346/5 = **69.2/day** against incidence (7022 − 6604)/5 = **83.6/day** — resolution is **82.8 %** of incidence, up from 79 % and 80 % in the two prior runs. The gap is narrowing but has not closed. **This is the strongest mechanical constraint against a steep death decline and the reason death `peak_decline` is held well below the case value at every horizon.**
- **Recoveries:** 1548 (09-05) → 1671 (09-10) = +123/5 = **24.6/day**, versus 26.0/day the prior week — essentially steady, a marginal slowdown. Recovered share 1671/7022 = **23.8 %** (from 23.4 %). Implied mean residence in the unresolved pool = 1953/69.2 ≈ **28.2 days**, still long for Ebola, so the recovered column probably lags and the "943 committed deaths" figure is soft in both directions.
- **Investigation volume** (`national_suspected_cases_under_investigation`): mirror **still frozen at 13393 (08-04)**; the last value anywhere is 14673 (08-05), now **41 days stale**. The direct effort/yield decoupling test remains **retired**; the isolation-stock proxy above is its stand-in. What survives is the *level*: a ~14,700-deep backlog remains available for conversion into confirmations, a live `reacceleration` artefact channel I cannot monitor.
- **Suspected-case columns remain unusable.** `national_cumulative_suspected_cases` is non-monotone (…340 → 275 → 301 → 270) so despite its name it is a periodic count. `national_cumulative_suspected_deaths` is stale at 2026-07-11 (91).

### 4.7 Confounder assessment — DRC

1. **Is the September rise a backlog/catch-up artefact?** **Partly in the first week, no longer.** The evidence: (i) **no dump day** — maximum increment 99 vs a 117 non-dump ceiling and 369/172 dump precedents; (ii) **yield per suspect has stopped moving** (+2.2 % this week after +16.8 % last week) on a flat suspect stock, so the confirmation pipeline is in steady state, not clearing a queue; (iii) **zero revisions** anywhere in the historical series, so nothing was shifted between periods; (iv) the trailing-7 has been **flat at 84.1 ± 2.4 %** for seven days, which is what a settled level looks like, not what an accelerating catch-up looks like. Conclusion: the late-August trough was throughput, the early-September climb was its catch-up, and the **current ~85/day shelf is the real level**.
2. **Is the rise instead genuine re-acceleration?** Possible but **not established**. Against: the level is still 8.5 % below the highest block (93.0); the 3-week and 4-week windows are still negative; the six-block fit is r = −0.0003/day; the rebound is decelerating (Mon–Sat like-for-like +10.2 % → **+2.0 %**; 15-point trailing-7 slope +0.0102 vs 8-point +0.0063). For: two consecutive positive weekly log-ratios; the Sunday effect broke upward (09-06 = 82 vs a 64.5 Sunday mean); the unresolved pool is at a record and growing; deaths turned up 13.8 % with correct lag. **Net: raise `reacceleration` materially above last week, but keep it well below modal.**
3. **My own pre-committed indicators conflict, and I resolve them explicitly.** Prior-run indicator #1 said a third consecutive weekly block in 75–85/day ⇒ plateau entrenched ⇒ move ~0.05 out of `peak_decline`. Indicator #5 said a second consecutive positive case log-ratio ⇒ genuine re-acceleration. **Both fired** (85.1 is at the top edge of the 75–85 band; the ratio was +0.057). I resolve in favour of #1 on the level test: `reacceleration` was operationalised last week as trailing-7 **above ~95/day**, and 85.1 is not that. So: `peak_decline` down ~0.05–0.08, `reacceleration` up ~0.05–0.08, `continued_trend` up at +1.
4. **Right-truncation of the newest days.** The anchor (09-12) is **3 days** behind forecast_date, equal-shortest in the series. The last two days come from PDF grid parses rather than the mirror, so they are the most likely to be revised; both increments (91, 87) are mid-band, so no large correction is signalled. If anything a later mirror revision would raise them.
5. **Dump risk remains open.** Two documented catch-up dumps in seven weeks and a ~14,700-deep convertible investigation backlog frozen 41 days. A third dump would print as `reacceleration` on both metrics with no transmission change. This is a meaningful share of the 0.20–0.22 `reacceleration` mass and is the main reason that mass does **not** decay with horizon.
6. **Death backfill is spent** (CFR climb +0.127 → +0.040 → −0.016 → **+0.026** pt/day, i.e. oscillating around zero). Deaths readable at face value in both directions. The reverse channel — a reconciliation dump printing as death `reacceleration` — stays open but quiet, so death `reacceleration` is set just **below** the case value.
7. **Day-of-week structure is real but weakening.** Sunday mean 70.3 vs 80.7 overall (−13 %, down from −19 %), driven by 09-06 = 82. All headline estimates use 7-day windows or Mon–Sat like-for-like blocks; the weakening itself is a mild upward signal and is counted in indicator #2.
8. **No onset-date curve, no geographic granularity, no tests-performed series.** I cannot distinguish intensification in existing zones from extension into new ones, nor convert reporting-date to onset-date counts. Onset curves typically turn 1–2 weeks *before* reporting curves; if the reporting curve is flat, the onset curve could already be tilting either way. Extension into a fresh health zone is invisible until it prints as `reacceleration`.

### 4.8 Framing: what "now" is, and what therefore counts as change

> **Anchor regime = plateau at ~85 confirmed cases/day.** Six non-overlapping weekly blocks **78.0, 93.0, 81.3, 75.3, 80.4, 85.1**, mean **82.2**, SD **6.23 (CV 7.6 %)**, log-linear trend **r = −0.0003/day, Rt ≈ 1.00**. Trailing-7 **85.1/day (09-12)**, flat at 84.1 ± 2.4 % for seven days. All windows 1–6 weeks inside **|r| < 0.009/day**. Deaths **42.9/day (09-12)**, six-block trend **r = −0.0048/day (Rt ≈ 0.94)**, last week +13.8 % (1.1 SD).

Because the anchor is a plateau, the four regimes are operationalised on the trailing-7 daily confirmed-case rate and its slope at the horizon, measured over a gapless week:

| Regime | Operational band at the horizon |
|---|---|
| `continued_trend` | the plateau-with-noise persists: trailing-7 in ~**72–95/day** with sustained r in roughly (−0.012, +0.012)/day. Includes the observed ±8–13 % weekly wobble in either direction |
| `plateau` | the wobble **collapses** and the curve pins hard flat: \|r\| ≤ ~0.002/day sustained with trailing-7 held inside a narrow ~**78–90/day** band — a visibly stalled epidemic on a persistent floor, the natural end-state of multi-chain transmission in an insecure setting |
| `peak_decline` | the plateau **breaks downward** into sustained decline: r < ~−0.015/day, trailing-7 below ~**68/day** at +1/+2, ~**60/day** at +3, ~**52/day** at +4, surviving a complete gapless week |
| `reacceleration` | the plateau **breaks upward**: sustained r > ~+0.012/day, trailing-7 back above ~**95/day** (above the highest block of the series), whether from renewed transmission, geographic extension, or a backlog/reconciliation dump printing as a surge |

**Stated sensitivity, not buried.** Under a dead-flat anchor (r = −0.0003/day), `continued_trend` and `plateau` are **near-degenerate** — they are separated only by whether the ±8 % weekly oscillation collapses, which is a property of the reporting process as much as of transmission. Their **sum** (**0.70 / 0.65 / 0.61 / 0.58** on cases) is far more robust than either alone, and a reader who merges them would read DRC `any_substantial_change` as **0.30 / 0.35 / 0.39 / 0.42** on cases. The other robust quantities: **P(clear break, either direction)** = `peak_decline` + `reacceleration` = **0.30 / 0.35 / 0.39 / 0.42**; **P(net upward break)** = 0.20 / 0.21 / 0.22 / 0.22 versus **P(net downward break)** = 0.10 / 0.14 / 0.17 / 0.20. **Upward is now the more likely break at every horizon — a reversal of last week's ordering, where downward overtook from +2.**

### 4.9 Balance of forces — DRC

**Toward the plateau persisting (`continued_trend`, modal at every horizon):** six consecutive weekly blocks inside a 75–93/day band whose log-linear trend is **r = −0.0003/day**; quantified weekly noise of **7.6 % SD**, which means each of the last two "up" weeks (+6.8 %, +5.9 %) is under 1 SD and, under the net-endpoint rule, a wobble that reverts scores as `continued_trend`; the trailing-7 flat at **84.1 ± 2.4 %** for seven days, which is a settled level rather than a trajectory; yield per suspect stabilised at ~0.10 on a flat suspect stock, so the confirmation pipeline is in steady state; zero revisions and gapless report numbering, so the measurement is as good as it has been; a 3-day anchor lag; and the base rate that an epidemic measured at Rt ≈ 1.00 over six weeks most often still reads Rt ≈ 1.00 one to four weeks later.

**Toward a hard floor (`plateau`, 0.13 → 0.17):** **Bundibugyo virus has no licensed vaccine or therapeutic** (Ervebo and the licensed monoclonals are Zaire-specific — a qualitative judgement, explicitly **not** an in-repo number), so the abrupt ring-vaccination-driven collapses of recent EBOV outbreaks are unavailable; control must come from case-finding, isolation and burial practice alone, and such epidemics characteristically settle onto a floor of hard-to-reach chains and sit there for months. The ~14,700-deep investigation backlog and the record 1,953-case unresolved pool both argue there is plenty of unfinished business to keep incidence pinned. **Lowered from last week's 0.18–0.20** because, with the anchor itself now dead flat, `plateau` can only mean the distinct and more demanding state where the ±8 % oscillation *collapses* — a narrower target than when the anchor still carried a downward tilt.

**Toward a downward break (`peak_decline`, 0.10 → 0.20; cut from 0.14 → 0.28):** the case for a turn has weakened for two consecutive weeks — the highest block (93.0) is only 8.5 % above current, the "peak" is within one SD of the present level, and the trough (75.3) proved to be throughput rather than transmission. What survives: the 3-week and 4-week windows are still (barely) negative; the six-block *death* trend is −0.0048/day; ~7,200 confirmed cases imply real susceptible depletion and behaviour change in the index health zones; ~4 months of accumulated response effort; and the invisible onset-date curve typically leads the reporting curve by 1–2 weeks. Held low at +1 (0.10) because 85.1/day must fall below ~68/day within 8 days *and* survive a gapless week — a 3.2 SD move; rising to +4 (0.20) where a 29-day lead makes r ≈ −0.015/day mechanically sufficient and where "flat forever" becomes progressively less plausible.

**Toward an upward break (`reacceleration`, 0.20 → 0.22; raised from 0.15 → 0.14):** two consecutive positive weekly log-ratios (+0.066, +0.057); the trailing-7 up 22.3 % from its trough; the 15-point trailing-7 slope +0.0102/day (Rt 1.15) and the 2-week window +0.0040/day; the Sunday deficit breaking upward (09-06 = 82 against a 64.5 Sunday mean); deaths independently up 13.8 % with a correct one-week lag and no CFR-backfill explanation; the unresolved pool at a record 1,953 and still growing 0.75 %/day; the ~14,700 convertible investigation backlog with its monitoring column frozen 41 days; two documented dump precedents in seven weeks; geographic extension invisible in a national-only series. Held to ~0.21 rather than higher because the rebound is **decelerating** (Mon–Sat like-for-like +10.2 % → +2.0 %; yield +16.8 % → +2.2 %), the level has not exceeded the series-high block, and 95/day is +11.6 % = 1.5 SD away. Kept near-flat across horizons — the artefactual (dump) channel does not weaken with lead time, while the genuine-resurgence channel slowly strengthens, and the current momentum channel decays.

**Resulting DRC-cases allocation.** `continued_trend` **0.57 → 0.50 → 0.45 → 0.41`: modal throughout, highest at +1 where 8 days is short relative to 7.6 % weekly noise and the trailing-7 has been flat for a week. `plateau` **0.13 → 0.15 → 0.16 → 0.17`. `peak_decline` **0.10 → 0.14 → 0.17 → 0.20`. `reacceleration` **0.20 → 0.21 → 0.22 → 0.22`. `any_substantial_change` **0.43 / 0.50 / 0.55 / 0.59** — slightly **below** last week's 0.47 / 0.54 / 0.58 / 0.62, because a six-block plateau with quantified noise, zero revisions and gapless reporting is a better-characterised and more stable reference state than last week's freshly-relabelled one.

**DRC deaths** carry uniformly **lower** change probability than cases at the same horizon (**0.39 / 0.46 / 0.51 / 0.55** vs **0.43 / 0.50 / 0.55 / 0.59**), respecting the case-to-death lag. Specifics: (i) the record 1,953-case unresolved pool, still growing at +0.75 %/day and committing ~943 further deaths at 48.26 % CFR, **guarantees ~69 resolutions/day for weeks** regardless of what transmission does now, which props up death `continued_trend` above the case value at every horizon; (ii) that same pool mechanically resists a *steeper* death decline, so death `peak_decline` (**0.07 → 0.17**) sits well below the case value — this is the largest single gap in the table and the most defensible; (iii) death `plateau` (0.13 → 0.17) matches the case value, since the death series has oscillated inside 37.7–52.1 for six weeks with a faint −0.0048/day tilt; (iv) death `reacceleration` (**0.19 → 0.21**) is set just **below** the case value at each horizon despite the steep 8-point slope (+0.0222/day, Rt-equiv 1.36) and the 13.8 % weekly rise, because the case side leads by 1–3 weeks and because deaths are the noisier series (CV 12.1 % vs 7.6 %), so their rise carries less information per unit magnitude.

---

## 5. Uganda — dynamics read, with arithmetic

### 5.0 A seventh consecutive run with no new dated data

`numerical_data_uganda_cases.csv` is byte-unchanged: 66 rows, ending 2026-07-28. `numerical_data_uganda_numerical_values.csv` is byte-identical to the prior run, including `total_persons_tested` = **3525** — a **third consecutive run at this value**. `dashboard_updated_relative` has moved "42 days ago" → **"Updated 49 days ago"**. The one-off +1043-test increment observed three runs ago (2482 → 3525, cumulative positivity falling 0.81 % → 0.57 %) has not been followed by any further increment. Uganda is **effectively unmonitored** at forecast_date; confidence in its zeros rests on elapsed-time and resolved-case arithmetic rather than on current surveillance output. Prior-run indicator #10 ("a further freeze ⇒ raise `reacceleration` by ~0.02") has fired.

### 5.1 Cases

Cumulative = 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days** in the dated series. Weekly new cases: week ending 06-21 = 20 − 19 = **1**; every Mon–Sun week from 22 Jun through 13 Sep = **0** as far as the series reaches. r is not estimable from a run of zeros.

**Elapsed-time arithmetic, which needs no dashboard refresh:** last case confirmed **2026-06-21**; forecast_date 2026-09-15 is 9 (remainder of June) + 31 (July) + 31 (August) + 15 = **86 days** later. At a ~14-day generation interval that is 86/14 = **6.1 generation intervals** with no descendant, consistent with in-country **Rt ≈ 0**. It is **65 days beyond** the maximum ~21-day incubation period and **44 days past** the 42-day two-incubation-period clock from last confirmation (which expired 2026-08-02).

Corroborating snapshot indicators (all unchanged): `active_contacts_under_follow_up` = **0**; contacts completed 821 / listed 831 = **98.8 %** cleared; `current_admissions` = **0**; alerts verified 594 / total 604 = **98.3 %** worked; 18 recoveries + 2 deaths = 20 = **all cases resolved**. Cumulative positivity 20/3525 = **0.57 %**. **Read: quiescent; the chain is interrupted.**

A formal end-of-outbreak declaration inside the window would be **administrative, not a curve-shape change**, and is scored `continued_trend`.

### 5.2 Deaths

`cumulative_deaths` = **2** against 20 cases (CFR 2/20 = **10 %**) and 18 recoveries — **zero unresolved cases** that could yield a further death. A new Uganda death requires a new infection first, then a further ~1–3 weeks. **Read: flat with no pipeline whatsoever.**

### 5.3 Confounders — Uganda

- **The anchor is 54–75 days ahead of the horizons**, versus 8–29 days for DRC. A newly detected Uganda case could already exist unpublished at forecast_date; the dashboard has not moved in 49 days.
- **Testing counter frozen at 3525 for a third run.** With active contacts at 0 and 98.8 % of contacts discharged, the contact-tracing apparatus that produced June's zeros is largely stood down. A low-level missed chain would be harder to see now than in June. This is the main reason `reacceleration` is not floored near zero.
- **Importation hazard: rising for a second consecutive week.** 15 of 20 Uganda cases were imported (local:imported = 5:15) and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) documents heavy cross-border movement. DRC trailing-7 incidence has moved **69.6/day (08-28) → 80.4/day (09-05) → 85.1/day (09-12)**, i.e. per-day importation pressure is **+5.8 %** on last run and **+22.3 %** over two runs. A genuine, if modest, upward force on Uganda `reacceleration`.
- **Definitional care at exactly zero.** `plateau` ("levelled off relative to now") is near-degenerate with `continued_trend` at zero, so I reserve it for a distinct real state: **sporadic low-level non-zero incidence** — an isolated importation or two establishing a flat non-zero floor without sustained onward transmission. `peak_decline` is near-impossible below zero (a small cluster stamped out within the window nets to `plateau` under the endpoint rule), so it is held at a **0.01** floor rather than 0.00.

### 5.4 Balance of forces — Uganda

Quiescence is now very well established: 0 active contacts, 0 admissions, all 20 cases resolved, **86 days ≈ 6.1 generation intervals** since the last confirmation, 98.8 % of contacts through 21-day follow-up, the 42-day clock expired 44 days ago, cumulative positivity 0.57 %. `continued_trend` is strongly modal at **0.86 / 0.84 / 0.82 / 0.80**.

Compared **per unit lead time** with the prior run (0.85 at lead 54, 0.83 at lead 61 → now 0.86 at lead 54, 0.84 at lead 61), this is a marginal *increase* in confidence: 7 more days of elapsed quiescence slightly outweigh the 5.8 % rise in DRC importation pressure, the third testing freeze and the 49-day-stale dashboard. The absolute numbers still decay across horizons because the leads are longer (54–75 days) — hence `any_substantial_change` **0.14 / 0.16 / 0.18 / 0.20**, above last week's 0.13 / 0.15 / 0.17 / 0.19 purely on lead time.

The only meaningful change channel is `reacceleration` (**0.08 / 0.09 / 0.11 / 0.13**), and it remains almost entirely **exogenous**: re-importation from a large, flat-to-rising DRC epidemic across a busy border, plus reduced contact-tracing sensitivity. It stays modest because importation of a *case* is considerably more likely than **renewed sustained transmission**, and only the latter qualifies. `plateau` gets **0.05–0.06** (the sporadic-importation floor), `peak_decline` **0.01**.

**Uganda deaths** are held strictly and substantially below cases (**0.04 / 0.06 / 0.08 / 0.11** vs 0.14 / 0.16 / 0.18 / 0.20): with **zero unresolved cases**, a death-curve change needs a new infection *plus* the 1–3-week case-to-death lag, which consumes a large fraction of even the 54-day +1 lead. Death `reacceleration` starts at 0.02 and reaches only 0.08 by +4.

---

## 6. Leading indicators to watch (would move this forecast most)

1. **The complete Mon–Sun week 14–20 Sep, and specifically whether the 09-05→09-12 block rate of 85.1/day is confirmed, exceeded, or given back.** A third consecutive weekly block in **80–90/day** ⇒ the higher shelf is entrenched; move ~0.04 from `reacceleration` into `continued_trend`/`plateau`. A block **above ~95/day** (a third consecutive positive log-ratio taking the series past its 93.0 high) ⇒ the upward break has begun; move decisively into `reacceleration`. A block **below ~68/day** ⇒ downward break; move into `peak_decline`. A block back at 78–82 ⇒ pure oscillation, reinforcing `continued_trend`. Any single day > ~200 is a reconciliation dump, **not** a turn (precedents 07-22 +369, 08-09 +172).
2. **Yield per suspect-in-isolation (0.1011/day at 09-10, up only 2.2 %) against the isolation stock (827.6 window mean, flat).** The discriminator that resolved this run. Yield resuming a climb toward ~0.115 on a flat stock ⇒ genuine rising positivity ⇒ raise `reacceleration`. Yield falling back toward ~0.085 ⇒ the taper is resuming ⇒ raise `peak_decline`. Stock falling below ~700 *alongside* falling confirmations ⇒ effort winding down, any decline partly artefactual ⇒ raise `plateau`. **Note the isolation column has no value after 09-10** — if the PDF-only days persist, this proxy goes dark too.
3. **Unresolved pool (1953 at 09-10, +0.75 %/day; resolution 82.8 % of incidence, up from 79 %).** The pool must **stop growing** before a steep death decline is possible; the resolution ratio has now risen two runs running. If the pool flattens or falls next run, raise death `peak_decline` at +2/+3 by ~0.05–0.08. This is the single best early warning on the death side.
4. **Apparent CFR (48.26 %, climb +0.026 pt/day).** Holding near 48 % ⇒ deaths remain a clean transmission signal and the 13.8 % weekly rise is real lagged mortality. A renewed steep climb (> ~0.10 pt/day) ⇒ backfill resumed ⇒ discount the death rise and lower death `reacceleration`.
5. **Weekly block log-ratio trajectory.** Cases **+0.176 → −0.134 → −0.077 → +0.066 → +0.057**; deaths **+0.185 → −0.140 → −0.165 → −0.018 → +0.129**. A **third** consecutive positive case ratio would be the first genuine three-block same-sign run of the series and would satisfy the stricter relabel standard adopted last run; a negative ratio next week confirms oscillation around a flat mean.
6. **Whether the mirror resumes past 09-10 and restores `national_suspected_cases_under_investigation`** (13393 at 08-04, now 41 days stale). If it does, the effort/yield decoupling test becomes usable again and would largely settle indicator 2. If instead the series continues on PDF-only days, expect more missing recovered/isolation values and a degraded read.
7. **Recoveries (24.6/day, from 26.0 and 23.7) and recovered share (23.8 %).** A renewed acceleration argues clinical throughput is improving and supports `peak_decline`; a sustained slowdown supports `plateau` via a saturating response.
8. **Further entries in `outdated_INSP_reports.csv`** (still 3 for a fifth run) — any new supersession means a retrospective revision is in flight and the recent block is unsafe.
9. **Sundays.** 09-06 printed **82**, breaking the pattern (prior Sundays 70, 59; Sunday mean now −13 % vs −19 %). A second Sunday at or above ~85 would confirm the day-of-week effect is dissolving upward and would strengthen `reacceleration`; a Sunday back near 60 restores the old pattern and argues the 09-06 print was noise.
10. **Uganda: any non-zero `new_confirmed_cases`; `total_persons_tested` moving off 3525; `active_contacts_under_follow_up` off 0; `dashboard_as_of_date` advancing past 2026-07-28.** One new case ⇒ move mass from `continued_trend` to `plateau`; a second-generation *local* case ⇒ move decisively to `reacceleration`. Tests resuming with cases held at 20 ⇒ lower `reacceleration` by ~0.02; a fourth freeze ⇒ raise it by ~0.02.

---

## 7. Prior-vs-now delta (what changed and why)

| Cell | Prior (2026-09-08) | Now (2026-09-15) | Driver |
|---|---|---|---|
| DRC anchor | 2026-09-05, 6604 / 3175 (mirror) | **2026-09-12, 7200 / 3475** (mirror to 09-10 = 7022 / 3398; INSP n°120/n°121 for 09-11, 09-12) | Series advanced 7 days; **zero revisions** to any earlier row for the first time |
| DRC case regime | "plateau: trailing-7 80.4/day; blocks 93.0 → 81.3 → 75.3 → 80.4; all windows \|r\| < 0.010/day; Rt ≈ 0.95–1.00; shallow residual **downward** tilt −0.0061/day" | **"plateau: trailing-7 85.1/day; six blocks 78.0/93.0/81.3/75.3/80.4/85.1, mean 82.2, SD 7.6 %; six-block fit r = −0.0003/day; Rt ≈ 1.00–1.06; residual tilt gone"** | A second consecutive up week (+5.9 %) removed the downward tilt; the six-block fit is the new central estimator and reads dead flat |
| DRC cases `continued_trend` | 0.53 / 0.46 / 0.42 / 0.38 | **0.57 / 0.50 / 0.45 / 0.41** | Raised: six blocks, quantified 7.6 % noise, zero revisions, gapless reporting, and a trailing-7 flat at 84.1 ± 2.4 % for seven days make the plateau a better-characterised, more stable reference state |
| DRC cases `plateau` | 0.18 / 0.19 / 0.20 / 0.20 | **0.13 / 0.15 / 0.16 / 0.17** | Lowered: with the anchor itself now dead flat, `plateau` can only mean the narrower state where the ±8 % oscillation collapses |
| DRC cases `peak_decline` | 0.14 / 0.20 / 0.24 / 0.28 | **0.10 / 0.14 / 0.17 / 0.20** | Cut: the decline case has weakened two weeks running; the mid-August "peak" is only 8.5 % (≈1 SD) above current; the 75.3 trough proved to be throughput. Pre-committed indicator #1 fired |
| DRC cases `reacceleration` | 0.15 / 0.15 / 0.14 / 0.14 | **0.20 / 0.21 / 0.22 / 0.22** | Raised: two consecutive positive log-ratios, trailing-7 +22.3 % off the trough, deaths independently +13.8 % with correct lag, Sunday effect breaking upward, record unresolved pool. Capped below modal because the rebound is decelerating and 95/day is still 1.5 SD away |
| DRC cases `any_substantial_change` | 0.47 / 0.54 / 0.58 / 0.62 | **0.43 / 0.50 / 0.55 / 0.59** | Slightly down: mostly **internal reallocation** from `peak_decline` to `reacceleration`, plus a better-measured and hence more stable anchor |
| DRC: which break direction leads | downward overtook from +2 (`peak_decline` 0.20–0.28 vs `reacceleration` 0.14–0.15) | **upward leads at every horizon** (0.20–0.22 vs 0.10–0.20) | The two up weeks; the flat six-block trend; the deceleration of the decline story |
| DRC deaths `any_substantial_change` | 0.42 / 0.49 / 0.54 / 0.59 | **0.39 / 0.46 / 0.51 / 0.55** | Same relabelling; the record 1,953 pool props up death `continued_trend`, and CFR flatness confirms the death rise is lagged mortality rather than a reporting event |
| DRC deaths `peak_decline` | 0.11 / 0.16 / 0.21 / 0.25 | **0.07 / 0.11 / 0.14 / 0.17** | Cut hard: deaths turned **up** 13.8 %, and the pool grew to a record 1,953 committing ~943 further deaths |
| DRC deaths `reacceleration` | 0.14 / 0.14 / 0.13 / 0.13 | **0.19 / 0.20 / 0.21 / 0.21** | Raised: 8-point trailing-7 death slope +0.0222/day (Rt-equiv 1.36) with CFR flat, so the rise is not backfill. Still set just below the case value at each horizon per the lag rule |
| Uganda cases | 0.13 / 0.15 / 0.17 / 0.19 (leads 47–68) | **0.14 / 0.16 / 0.18 / 0.20** (leads 54–75) | Longer leads and +5.8 % DRC importation pressure, partly offset by 7 more days of quiescence (86 d ≈ 6.1 generations); *per unit lead* this is a marginal increase in confidence |
| Uganda deaths | 0.03 / 0.05 / 0.07 / 0.10 | **0.04 / 0.06 / 0.08 / 0.11** | Longer leads only; still zero unresolved cases ⇒ no death pipeline at all |

**Methodological note.** Two weeks ago the run escalated to "decline" on two negative weekly log-ratios and was wrong. Last week the run retreated to "plateau" and adopted a stricter standard: **a regime relabel requires three consecutive same-sign non-overlapping weekly blocks, corroboration from the yield-per-suspect proxy moving the same way, and the 2-week *and* 3-week windows agreeing in sign.** Applied honestly this week to the *upside*: we have **two** consecutive positive blocks (not three); the yield proxy moved the same way but by only **+2.2 %**; and the 2-week (+0.0040) and 3-week (−0.0022) windows **disagree in sign**. **The standard is not met, so `plateau` is retained** — and the probability mass moves only partially toward `reacceleration` rather than relabelling the anchor. This is the standard working as intended in the opposite direction from the one it was written for.

---

## 8. Key uncertainties

- **Whether the September level is a new higher shelf or the start of a genuine second wave is not resolved.** My reading (a shelf) rests on: the trailing-7 flat at 84.1 ± 2.4 % for seven days, the yield proxy stalling at +2.2 %, the deceleration of the Mon–Sat like-for-like rise from +10.2 % to +2.0 %, and the level remaining 8.5 % below the series-high block. If instead the last seven flat days are a pause before a further climb, `reacceleration` at 0.20–0.22 is too low.
- **`continued_trend` versus `plateau` is now almost fully degenerate** — the anchor's own trend is −0.0003/day. Their **sum** (0.70 / 0.65 / 0.61 / 0.58 on cases) is the robust quantity; a reader who merges them reads DRC `any_substantial_change` as 0.30 / 0.35 / 0.39 / 0.42.
- **Effort vs transmission still cannot be tested directly.** `national_suspected_cases_under_investigation` has been frozen 41 days. The isolation-stock yield proxy is confounded by length-of-stay and bed capacity and has pointed in four directions in four weeks (0.1147 → 0.0847 → 0.0989 → 0.1011). It is load-bearing evidence and it is weak evidence — and it may go dark entirely if the mirror does not advance past 09-10.
- **The unresolved pool is at a record 1,953 and still growing** (+0.75 %/day, ~943 committed deaths at 48.26 % CFR), with implied ~28.2-day mean residence suggesting the recovered column lags. This caps death `peak_decline` far below cases at every horizon, but it also means deaths could stay elevated for weeks after transmission falls — a channel that would make deaths read `continued_trend` even during a genuine case decline.
- **Reporting noise is quantified and it is large:** weekly block SD **7.6 %** on cases and **12.1 %** on deaths, plus a (weakening) ~13 % Sunday deficit. Both of the last two weekly moves are under 1 SD. This is the main reason `continued_trend` stays modal at +1 despite two visible up weeks.
- **The last two anchor days are PDF grid parses, not mirror values,** and one of them (09-12) carried a demonstrably corrupt recovered value ("7"). The cases and deaths on those days look clean (+91, +87) and the mirror/PDF seam cross-checks, but a later mirror revision of 09-11/09-12 is the most likely place for the anchor to move.
- **Dump risk.** Two documented catch-up dumps in seven weeks and a ~14,700-deep convertible backlog frozen 41 days. A third dump would print as `reacceleration` on both metrics with no transmission change, and is a material share of the 0.20–0.22 `reacceleration` mass.
- **No onset-date curve, no geographic granularity, no tests-performed series, no DRC positivity series.** Onset curves typically turn 1–2 weeks before reporting curves, so the true state may already be moving in either direction unseen; extension into a new health zone is invisible until it prints as `reacceleration`.
- **Uganda's dated series is seven runs stale** and the one live field that moved three runs ago has stayed frozen. The 0.80–0.86 `continued_trend` rests on elapsed-time and resolved-case arithmetic, not on current surveillance output.
- **Uganda's 42-day clock expired 44 days ago.** A formal declaration inside the window may remove Uganda from scope on future runs; that is administrative, not a regime change, and is scored `continued_trend` here.
- **Calendar discrepancy noted (§1):** the run context calls 2026-09-15 a Monday; in-repo evidence makes it a Tuesday. The horizon set is unaffected either way.

---

## 9. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 16 cells: DRC cases 0.57+0.43, 0.50+0.50, 0.45+0.55, 0.41+0.59; DRC deaths 0.61+0.39, 0.54+0.46, 0.49+0.51, 0.45+0.55; Uganda cases 0.86+0.14, 0.84+0.16, 0.82+0.18, 0.80+0.20; Uganda deaths 0.96+0.04, 0.94+0.06, 0.92+0.08, 0.89+0.11. **All = 1.00** ✓
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: DRC cases 0.13+0.10+0.20=0.43, 0.15+0.14+0.21=0.50, 0.16+0.17+0.22=0.55, 0.17+0.20+0.22=0.59 ✓; DRC deaths 0.13+0.07+0.19=0.39, 0.15+0.11+0.20=0.46, 0.16+0.14+0.21=0.51, 0.17+0.17+0.21=0.55 ✓; Uganda cases 0.05+0.01+0.08=0.14, 0.06+0.01+0.09=0.16, 0.06+0.01+0.11=0.18, 0.06+0.01+0.13=0.20 ✓; Uganda deaths 0.01+0.01+0.02=0.04, 0.02+0.01+0.03=0.06, 0.02+0.01+0.05=0.08, 0.02+0.01+0.08=0.11 ✓
- **Deaths change ≤ cases change at each horizon:** DRC 0.39≤0.43, 0.46≤0.50, 0.51≤0.55, 0.55≤0.59 ✓; Uganda 0.04≤0.14, 0.06≤0.16, 0.08≤0.18, 0.11≤0.20 ✓
- All probabilities in [0,1]; **no 0.00 and no 1.00 anywhere** ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; **no monotonicity imposed** — DRC cases `reacceleration` rises then flattens (0.20, 0.21, 0.22, 0.22) while `peak_decline` rises steadily and `continued_trend` falls; DRC deaths `reacceleration` flattens at +3/+4; Uganda `peak_decline` is flat at its 0.01 floor ✓
- Row count: 2 metrics × 5 events × 4 horizons = **40 per country** × 2 countries = **80 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Anchors and leads: DRC **2026-09-12** (7200 cases / 3475 deaths; INSP SitRep n°121, mirror corroborating to 09-10 at 7022 / 3398), `days_from_anchor` 8/15/22/29; Uganda **2026-07-28** (20 cases / 2 deaths), 54/61/68/75 ✓
- Horizon week-endings are Sundays (verified from `dashboard_as_of_text` "Tuesday, 28 July 2026" plus `dashboard_updated_relative` "Updated 49 days ago" ⇒ 2026-07-28 + 49 = 2026-09-15, 49 = 7×7; corroborated by 08-23, 08-30, 09-06 being the low days of their weeks): **2026-09-20 / 09-27 / 10-04 / 10-11**, all on/after forecast_date (09-13 is the last Sunday *before* it and is excluded) ✓
- **Data-quality status flagged (§3):** **zero revisions** anywhere in the historical series — a first for this series; 09-06 → 09-10 arrive complete and monotone from the mirror; 09-11 (n°120) and 09-12 (n°121) are PDF grid parses carrying cases + deaths only; the 09-12 `recovered` value **"7" is corrupt and was correctly discarded** by the pipeline (blank in the CSV) and is not used — recovered/isolation/pool arithmetic therefore stops at 09-10; report numbering n°107 (08-29) → n°121 (09-12) is gapless; 2026-07-22 remains a dump and is excess-adjusted (−276 cases, −191 deaths) wherever a window spans it ✓
- **Apparent-turn artefact explicitly assessed:** the late-August trough is confirmed as a **confirmation-throughput dip**, and the early-September climb as its catch-up, now **complete** (yield per suspect +16.8 % → +2.2 % on a flat stock). The current 85.1/day is judged the **true level**, not a continuing artefactual surge; conversely the week's +5.9 % (0.8 SD) and the deaths' +13.8 % (1.1 SD) are **both inside the quantified noise band** and are explicitly *not* treated as a regime change — see §4.2, §4.5, §4.7 ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `reasoning/2026-09-08_turning-point-forecast.md` (used only for the prior probability set, the prior-run values used in the revision check, and the 07-22/08-09 dump adjustments). The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §4.9 ✓
