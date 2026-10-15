# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-22 (supplied by run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-09-22.csv` (80 data rows + header; 40 rows/country). No `_v2` suffix needed — `Glob forecasts/turning_points/*.csv` returned only `2026-07-28`, `2026-08-04`, `2026-08-11`, `2026-08-18`, `2026-08-25`, `2026-09-01`, `2026-09-08`, `2026-09-15`.
**Prior companion:** `reasoning/2026-09-15_turning-point-forecast.md` — used as a **prior to update, not to copy**.

> **Headline: the plateau has broken — downward — and this is the first downward break in the series that survives every artefact test I have.** Six new DRC days (2026-09-13 → **2026-09-18**) arrived with **no revision anywhere in the historical series** (a second consecutive fully stable run) and with gapless INSP report numbering n°121 (09-12) → **n°127 (09-18)**. The trailing-7 confirmed-case rate has fallen on six consecutive days, **85.1/day (09-12) → 71.6/day (09-18)**, a **−15.9 %** slide; the like-for-like Sun–Fri block fell **509 → 414 (−18.7 %)**, and the current 6-day block rate of **69.0/day** is the lowest weekly-equivalent rate since mid-July. Measured against the noise yardstick I pre-committed to last week (block SD 6.23/day, "a block must move > ~15 % ≈ 2 SD to beat reporting noise"), this move is **−18.9 % = 2.6 SD** — **the first ≥2 SD weekly move of the entire series in either direction.** Deaths corroborate independently: trailing-7 **42.9 → 34.1/day (−20.5 %)**, Sun–Fri block **262 → 201 (−23.3 %)**, and the apparent CFR is **dead flat at 48.26 % → 48.28 % (+0.004 pt/day)**, so this is neither a death backfill nor a reverse-backfill. **The decisive discriminator is the effort proxy, and it points the opposite way from an artefact:** suspects-in-isolation **rose 11.9 %** to a **series high of 938 (09-14)** while confirmations fell 19 %, so yield per suspect-in-isolation collapsed **0.1028 → 0.0748 per day (−27.2 %)**. Falling confirmations on *rising* case-finding effort is a genuine positivity decline, not a throughput dip — the exact opposite of the late-August episode (flat stock, falling yield), which I correctly diagnosed as throughput and which duly rebounded. **But it is still only one week.** My own pre-committed relabel standard requires *three* consecutive same-sign blocks and 2-week/3-week window sign agreement; I have one block, and the 2-week (+0.0019/day) and 3-week (−0.0019/day) windows still disagree. **So the anchor label stays `plateau`, and the probability mass — not the label — moves hard toward `peak_decline`: DRC cases 0.10 → 0.32 at +1 and 0.20 → 0.44 at +4, with `reacceleration` roughly halved from 0.20–0.22 to 0.10–0.11.** Uganda has had **zero new dated information for an eighth consecutive run**; `dashboard_updated_relative` has advanced to **"Updated 56 days ago"** and `total_persons_tested` is frozen at 3525 for a fourth run.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

`Glob data/processed/**/*` returns exactly six files; all six were consulted (the DRC metadata JSON was Grep'ed for the provenance keys and its head and the recent fallback blocks read in full), plus the newest prior companion and the prior CSV for format and prior values.

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-deaths / suspects-in-isolation / suspects-under-investigation, daily, 2026-05-14 → **2026-09-18** (120 dated rows; **6 new dates** since the prior run: 09-13 → 09-18; **zero revisions** to any earlier row) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE mirror `latest_date` = **2026-09-16** for cases (**7475**), deaths (**3605**), recovered (**1798**), isolation (**905**). The mirror still has holes at 09-11, 09-12 and 09-14, filled from INSP SitRep PDF grids (n°120, n°121, **n°123 = 09-14: 7345 / 3545 / 1753 / 938**); 09-17 and 09-18 are PDF-only: **n°126 = 09-17** (7541 / 3639, plus a corrupt recovered value "7") and **n°127 = 09-18** (7614 / 3676, cases + deaths only). Suspected-cases and under-investigation mirrors **still frozen at 2026-08-04** (270; 13393); suspected-deaths still stale at **2026-07-11** (91). `insp_parser_preferred_overrides` unchanged (08-08, 08-25) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **byte-unchanged for an eighth consecutive run**; `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dashboard snapshots (2026-07-21, 2026-07-28), **byte-identical to last run**: cases 20, deaths 2, recoveries 18, admissions 0, active contacts 0, contacts completed 821 / listed 831, imported 15, local 5, alerts verified 594 / total 604, travellers screened 5465 (inbound 2105 / outbound 1714), `total_persons_tested` 2482 → **3525**, still frozen at 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` still **2026-07-28** ("Tuesday, 28 July 2026"), `case_series_end` 2026-07-28, 66 rows, cases 20, `latest_total_persons_tested` **3525**. `dashboard_updated_relative` has moved "49 days ago" → **"Updated 56 days ago"** |
| `data/processed/outdated_INSP_reports.csv` | Still exactly 3 superseded SitReps (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19) — no new entries for a **sixth** consecutive run; in-repo proof the series *can* be retrospectively revised, but no revision is in flight |

**Source authority / reconciliation.** DRC has a single authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror (through **2026-09-16**, with holes at 09-11/09-12/09-14) and direct SitRep PDF-grid fallbacks. Per the "trust the more authoritative source" rule I use the mirror wherever it exists and the INSP PDF only for the days it does not cover. **The two channels cross-check cleanly across the PDF islands**: mirror 09-10 = 7022 → PDF 09-11 = 7113 (+91) → PDF 09-12 = 7200 (+87) → **mirror 09-13 = 7258 (+58)** → PDF 09-14 = 7345 (+87) → **mirror 09-15 = 7404 (+59)**. Every increment sits inside the observed daily band (56–103), and the mirror's later arrival at 09-13/09-15/09-16 did **not** overwrite or contradict the surrounding PDF values — the strongest corroboration of the PDF channel the series has produced. Uganda has one source (national dashboard). No aggregator is used; **every weekly figure below is a difference of the same daily cumulative column**, so no WHO-weekly/daily mixing occurs; the two countries are never combined.

**Calendar / week-ending verification.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_text` = **"Tuesday, 28 July 2026"** and `dashboard_updated_relative` = **"Updated 56 days ago"**. 2026-07-28 + 56 = **2026-09-22**, and 56 = 8 × 7, so the in-repo evidence makes **2026-09-22 a Tuesday** — consistent with the run context and with last week's "49 days ago" ⇒ 2026-09-15 Tuesday. Sundays are therefore 09-13, **09-20**, 09-27, 10-04, 10-11, 10-18. 09-20 falls *before* forecast_date 09-22, so the first week-ending on/after forecast_date is **2026-09-27**. Sunday remains the systematically low reporting day (§4.1: Sunday mean 71.75 vs 80.54 overall), corroborating the Sunday week-ending convention.

**Horizons:** +1 = **2026-09-27**, +2 = **2026-10-04**, +3 = **2026-10-11**, +4 = **2026-10-18**.
`days_from_anchor`: DRC (anchor 2026-09-18) = **9 / 16 / 23 / 30**; Uganda (anchor 2026-07-28) = **61 / 68 / 75 / 82** (Jul 28 → Sep 27 = 3 + 31 + 27 = 61).

---

## 2. Countries included / excluded

**Included — DRC.** Large, active transmission, on a high plateau that has just broken downward. **Anchor 2026-09-18: 7614 cumulative confirmed cases, 3676 confirmed deaths** (INSP SitRep n°127 grid; mirror corroborates through 09-16 at 7475 / 3605 / 1798 recovered / 905 in isolation).

**Included — Uganda.** **Anchor 2026-07-28: 20 cumulative confirmed cases, 2 deaths.** `local_cases` = 5 documents onward in-country transmission, so this is *not* a single imported/recovered case and is not excludable on that ground. But all 20 are resolved (18 recoveries + 2 deaths), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28. A **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is `reacceleration`.

**Excluded.** No third country appears anywhere under `data/processed/`, so there is no single imported/recovered case elsewhere to exclude on this run. Uganda's own 15 `imported_cases` are importations *into* an included country and are not grounds for exclusion (5 local cases followed them).

---

## 3. Data quality — a second consecutive zero-revision run

**Zero revisions.** Every DRC value for 08-22 → 09-12 recorded in the prior companion is **byte-identical** in the current CSV (5514/2642, 5584/2680, 5656/2715, 5713/2744, 5794/2786, 5863/2824, 5945/2862, 6041/2911, 6100/2950, 6186/3007, 6250/3039, 6342/3072, 6436/3095, 6522/3134, 6604/3175, 6686/3226, 6757/3267, 6843/3310, 6942/3349, 7022/3398, 7113/3437, 7200/3475). Two consecutive runs with **no** retrospective change of any kind. Consequence for the read: **the mid-September fall is not an artefact of restated history** — it is new, lower incidence printed on an unchanged base. Crucially, the two PDF-only days of the *prior* anchor (09-11 = 7113, 09-12 = 7200) survived the mirror's advance to 09-16 unchanged, which retires much of last week's worry about the PDF channel.

**New rows 09-13 → 09-16 are complete** (mirror, plus PDF for 09-14): cases 7258, 7345, 7404, 7475; deaths 3510, 3545, 3577, 3605; recovered 1726, 1753, 1776, 1798; isolation 905, 938, 930, 905 — all four columns present and strictly monotone where monotonicity applies.

**One corrupt value, correctly discarded — the same failure mode as 09-12.** `insp_gap_fallbacks` for **2026-09-17** carries `national_cumulative_recovered_cases: "7"`. Recovered stood at 1798 on 09-16; a value of 7 is a grid mis-read, identical in kind to the 09-12 "7". The combined CSV leaves recovered **blank** at 09-17 and 09-18 — the pipeline discarded it correctly and I use no recovered value after 09-16. This affects only the unresolved-pool, recovery and yield arithmetic (§4.6), which I therefore compute to **09-16**, not 09-18. Cases and deaths at 09-17/09-18 are unaffected. **I do note, as a downweighting factor, that the grid parse for n°126 is demonstrably imperfect**, which is one reason I do not treat 09-17/09-18 as definitive.

**Missing columns on the two newest days.** 09-17 has cases + deaths (+ the corrupt recovered); 09-18 has cases + deaths only. Isolation stock therefore ends at 09-16, so the yield proxy is computed over windows ending 09-16.

**Gapless publication — and this matters.** Report numbering runs n°121 = 09-12, n°123 = 09-14, n°126 = 09-17, n°127 = 09-18, implying n°122 = 09-13, n°124 = 09-15, n°125 = 09-16: **seven consecutive report numbers for the seven consecutive days 09-12 → 09-18**. The "gapless reporting week" rule adopted on 2026-08-18 — the rule that *falsified* the 2026-08-11 false turn — is **satisfied in full for the week that contains the downward break**. That is the single most important data-quality fact of this run: the last time the series printed a "turn", the week that produced it had reporting gaps; this one does not.

Carried forward unchanged: **2026-08-06** corrupt as originally parsed, mirror value 4120 used; **2026-08-05** carries only investigations = 14673; **2026-08-07** is a grid-parse (4209 / 1916); 08-12 / 08-13 / 08-14 had deaths in the recovered slot and the CSV carries the repaired values; the **2026-07-22 dump** (+369 cases, +236 deaths in one day against neighbours of 50–125 and 32–51) is handled by removing its excess over a normal day (369 − 93 = **276** cases; 236 − 45 = **191** deaths) from any window that spans it. No window used below spans 07-22 except the 4-week comparison base, which is noted where it applies.

---

## 4. DRC — dynamics read, with arithmetic

All figures are differences of cumulative columns in `DRC_numerical_data_daily.csv`.

### 4.1 Daily confirmed-case increments, 08-16 → 09-18 (no gaps, no interpolation)

76, 84, 103, 82, 85, 83, 56, 70, 72, 57, 81, 69, 82, 96, 59, 86, 64, 92, 94, 86, 82, 82, 71, 86, 99, 80, 91, 87, **58, 87, 59, 71, 66, 73**

**Dump check: negative.** The largest increment in the new block is **87 (09-14)**; the all-time non-dump maximum is 117 (08-11) and the two documented dumps were +369 (07-22) and +172 (08-09). The largest new death increment is 37 (09-18), against a death-dump precedent of +236. **Nothing resembling a backlog dump — and, symmetrically, nothing resembling a suppressed near-zero day either.**

**Weekday means over the four complete Sun–Sat weeks 08-16 → 09-12** (28 days; total 7200 − 4945 = **2255**, mean **80.54/day**):
Sun 76, 70, 59, 82 → **71.75**; Mon 84, 72, 86, 71 → 78.25; Tue 103, 57, 64, 86 → 77.5; Wed 82, 81, 92, 99 → 88.5; Thu 85, 69, 94, 80 → 82.0; Fri 83, 82, 86, 91 → 85.5; Sat 56, 96, 82, 87 → 80.25.

**Critical bias check for the partial current block.** The anchor week is the 6 days Sun 09-13 → Fri 09-18 (Saturday 09-19 is not yet reported). Summing the weekday means for Sun–Fri gives 2255 − 321 (Sat) = **1934 over 24 days = 80.58/day**, versus the full-week mean of **80.54/day** — a bias of **+0.05 %**. **The Sun–Fri 6-day window is therefore essentially unbiased, and its rate can be compared like-for-like with full-week block rates without adjustment.** This is the arithmetic that makes the partial block usable.

**Per-weekday deviation of the new week from the 4-week weekday means:** Sun 58 vs 71.75 = **−19.2 %**; Mon 87 vs 78.25 = **+11.2 %**; Tue 59 vs 77.5 = **−23.9 %**; Wed 71 vs 88.5 = **−19.8 %**; Thu 66 vs 82.0 = **−19.5 %**; Fri 73 vs 85.5 = **−14.6 %**. **Five of six weekdays down 15–24 %, one up.** The fall is broad-based, not one anomalous print.

### 4.2 Non-overlapping 7-day blocks — the artefact-free spine of the read

| Block (cumulative endpoints) | Arithmetic | per day |
|---|---|---|
| 08-01 → 08-08 | 4294 − 3748 = 546 | 78.0 |
| 08-08 → 08-15 | 4945 − 4294 = 651 | **93.0 ← highest block** |
| 08-15 → 08-22 | 5514 − 4945 = 569 | 81.3 |
| 08-22 → 08-29 | 6041 − 5514 = 527 | 75.3 |
| 08-29 → 09-05 | 6604 − 6041 = 563 | 80.4 |
| 09-05 → 09-12 | 7200 − 6604 = 596 | 85.1 |
| **09-12 → 09-18 (6 d, Sun–Fri, unbiased per §4.1)** | **7614 − 7200 = 414** | **69.0 ← lowest block since mid-July** |

Log-ratios: +0.176, −0.134, −0.0767, +0.0655, +0.0569, **ln(69.0/85.1) = −0.2097**. As daily r: +0.0251, −0.0192, −0.0110, +0.0094, +0.0081, **−0.02996**.

**The ≥2 SD test — the one I pre-committed to last week, now applied to a downward move.** Last week's six-block SD was **6.23/day (CV 7.6 %)** and I wrote: *"A weekly block must move more than ~15 % (2 SD) to be distinguishable from reporting noise."* This week's move is 85.1 → 69.0 = **−16.1/day = 2.58 SD = −18.9 %**; against the six-block *mean* of 82.2 it is −13.2/day = **2.12 SD**. **Both clear the threshold. This is the first block move of the entire series, in either direction, that does so** (the previous largest were +0.176 and −0.165 in log terms but on smaller estimated noise bases; the two "up" weeks I declined to relabel on last week were 0.9 and 0.8 SD).

**Seven-block log-linear fit** (t = 0…6 at 7-day spacing, t̄ = 3, Σ(t−t̄)² = **28**; ln y = 4.3567, 4.5326, 4.3981, 4.3215, 4.3870, 4.4438, **4.2341**):
Σ(t−t̄)·ln y = (−13.0701 − 9.0652 − 4.3981) + (4.3870 + 8.8876 + 12.7023) = −26.5334 + 25.9769 = **−0.5565**.
Slope = −0.5565/28 = **−0.01988 per week** = **r = −0.00284 /day**. **Rt proxy = exp(−0.0398) = 0.96**; halving time ln2/0.00284 = **244 days**.
Updated seven-block noise: mean 562.1/7 = **80.3/day**; deviations −2.3, +12.7, +1.0, −5.0, +0.1, +4.8, −11.3; Σd² = 343.32; SD = √(343.32/6) = **7.56/day, CV 9.4 %**.

### 4.3 Trailing-7 confirmed cases — the shape of the break

| Ending | Arithmetic | per day |
|---|---|---|
| 08-17 | 5105 − 4449 = 656 | **93.7 ← series high** |
| 08-28 | 5945 − 5458 = 487 | 69.6 |
| 09-09 | 6942 − 6342 = 600 | **85.7 ← September high** |
| 09-12 | 7200 − 6604 = 596 | 85.1 |
| 09-13 | 7258 − 6686 = 572 | 81.7 |
| 09-14 | 7345 − 6757 = 588 | 84.0 |
| 09-15 | 7404 − 6843 = 561 | 80.1 |
| 09-16 | 7475 − 6942 = 533 | 76.1 |
| 09-17 | 7541 − 7022 = 519 | 74.1 |
| **09-18** | **7614 − 7113 = 501** | **71.6** |

**Six consecutive daily declines** (85.1 → 81.7 → 84.0 → 80.1 → 76.1 → 74.1 → 71.6; the 09-14 tick up is the Monday effect). Total **−15.9 %** in six days: r = ln(71.6/85.1)/6 = −0.1727/6 = **−0.0288/day**.

**Log-linear slope, 7 trailing-7 points 09-12 → 09-18** (t̄ = 3, Σ(t−t̄)² = **28**; ln y = 4.4438, 4.4031, 4.4308, 4.3833, 4.3320, 4.3054, 4.2711; Σ(t−t̄)·ln y = −26.5684 + 25.7561 = **−0.8123**): **r = −0.02901 /day**, **Rt proxy = exp(−0.406) = 0.67**, halving time **24 days**. (Overlapping, strongly autocorrelated windows: this is essentially a restatement of the week-over-week step and is an **upper bound** on decline speed, not a rate to extrapolate for four weeks.)

**Like-for-like Sun–Fri blocks** (the cleanest non-overlapping comparison, and the one that removes the Saturday gap entirely): 08-30→09-04 = 59+86+64+92+94+86 = **481**; 09-06→09-11 = 82+71+86+99+80+91 = **509**; 09-13→09-18 = 58+87+59+71+66+73 = **414**. Trajectory **481 → 509 (+5.8 %) → 414 (−18.7 %)**. r = ln(414/509)/7 = −0.2065/7 = **−0.0295/day**, **Rt proxy 0.66**.

### 4.4 Window-length structure — cases

| Window | Arithmetic | r /day | Rt proxy |
|---|---|---|---|
| 1-week (Sun–Fri like-for-like) | 414 vs 509 → ln(0.8134)/7 | **−0.0295** | 0.66 |
| 2-week | 09-04→09-18 = 1092/14 = 78.0 vs 08-21→09-04 = 1064/14 = 76.0 → ln(1.0263)/14 | **+0.0019** | 1.03 |
| 3-week | 08-28→09-18 = 1669/21 = 79.5 vs 08-07→08-28 = 1736/21 = 82.7 → ln(0.9612)/21 | **−0.0019** | 0.97 |
| 4-week | 08-21→09-18 = 2156/28 = 77.0 vs 07-24→08-21 = 2383/28 = 85.1 → ln(0.9047)/28 | **−0.0036** | 0.95 |
| 7-block log-linear fit (§4.2) | 49 days | **−0.0028** | **0.96** |

**Reading the structure honestly.** The 1-week window is sharply negative; the 2-week is *slightly positive* (it pairs the high early-September week with the low mid-September week against a base that contained the late-August trough); the 3-week, 4-week and 7-block fits are all mildly negative. **The signature is a flat background with a very recent, very sharp downward step** — which is precisely why one week of data cannot settle whether the step is the start of a decline or another oscillation. **The 2-week/3-week sign disagreement (+0.0019 vs −0.0019) is the specific pre-committed test that this move fails.**

**Anchor regime = plateau at ~80 confirmed cases/day (seven-block mean 80.3, seven-block trend r = −0.0028/day, Rt ≈ 0.96) with a fresh, unconfirmed downward break in progress; trailing-7 71.6/day at 09-18.**

### 4.5 Deaths

Daily death increments 08-16 → 09-18: 53, 42, 56, 40, 41, 49, 36, 38, 35, 29, 42, 38, 38, 49, 39, 57, 32, 33, 23, 39, 41, 51, 41, 43, 39, 49, 39, 38, **35, 35, 32, 28, 34, 37**.

**Weekday bias check for deaths.** Over the same four complete weeks 08-16 → 09-12: total 3475 − 2325 = **1150**, mean **41.07/day**; Saturdays 36, 49, 41, 38 = 164, mean **41.0** — exactly at the overall mean, so the Sun–Fri 6-day death window is **unbiased** too (Sun–Fri = 986/24 = **41.08/day**).

**Non-overlapping 7-day death blocks:**

| Block | Arithmetic | per day |
|---|---|---|
| 08-01 → 08-08 | 1960 − 1657 = 303 | 43.3 |
| 08-08 → 08-15 | 2325 − 1960 = 365 | **52.1 ← highest block** |
| 08-15 → 08-22 | 2642 − 2325 = 317 | 45.3 |
| 08-22 → 08-29 | 2911 − 2642 = 269 | 38.4 |
| 08-29 → 09-05 | 3175 − 2911 = 264 | 37.7 |
| 09-05 → 09-12 | 3475 − 3175 = 300 | 42.9 |
| **09-12 → 09-18 (6 d, Sun–Fri)** | **3676 − 3475 = 201** | **33.5 ← lowest block of the series** |

Log-ratios +0.185, −0.140, −0.165, −0.0184, +0.1292, **ln(33.5/42.9) = −0.2474**; as daily r **+0.0264, −0.0200, −0.0236, −0.0026, +0.01845, −0.03534**. The last week is **−21.9 %**; the Sun–Fri like-for-like is 262 → 201 = **−23.3 %**.

**Seven-block log-linear fit** (same design; ln y = 3.7682, 3.9532, 3.8133, 3.6481, 3.6297, 3.7589, **3.5115**): Σ(t−t̄)·ln y = −23.0243 + 21.6820 = **−1.3423**; slope = −0.04794/week = **r = −0.00685 /day**; **Rt-equiv = exp(−0.0959) = 0.91**; halving time **101 days**.
**Death block noise (7 blocks):** mean 293.2/7 = **41.9/day**; deviations +1.4, +10.2, +3.4, −3.5, −4.2, +1.0, −8.4; Σd² = 219.01; SD = √(219.01/6) = **6.04/day, CV 14.4 %**. Against last week's pre-committed death SD of **5.23/day**, the 9.4/day fall is **1.80 SD** — large, but **short of the 2 SD bar that the case move cleared**. Deaths remain the noisier series and carry less information per unit magnitude.

**Trailing-7 deaths:** 42.9 (09-12), 40.6, 39.7, 38.1, 36.6, 34.4, **34.1 (09-18)** — seven consecutive declines, **−20.5 %** in six days. Log-linear slope over those 7 points (Σ(t−t̄)·ln y = −22.3654 + 21.2636 = **−1.1018**, Σ(t−t̄)² = 28): **r = −0.0394/day**, Rt-equiv **0.58** — again an upper bound on speed, not a four-week extrapolation.

**Other death windows:** **2-week** 3676 − 3134 = 542/14 = 38.7 vs 3134 − 2557 = 577/14 = 41.2 → ln(0.9393)/14 = **−0.0045/day**; **3-week** 3676 − 2824 = 852/21 = 40.6 vs 2824 − 1916 = 908/21 = 43.2 → ln(0.9383)/21 = **−0.0030/day**; **4-week** 3676 − 2557 = 1119/28 = 40.0 vs 2557 − 1354 = 1203/28 = 43.0 (this base window does **not** span 07-22, so no dump adjustment is needed) → ln(0.9302)/28 = **−0.0026/day**. **Unlike cases, every death window from one to seven weeks is negative** — the death series has no sign disagreement at all.

**Lag coherence check.** Trailing-7 cases peaked at 85.7 on **09-09**; trailing-7 deaths peaked at 42.9 on **09-12** — a **3-day** lag, shorter than the ~1-week block lag measured last run. For Bundibugyo with an apparent CFR near 48 %, a short confirmation-to-death interval is expected (many confirmations occur close to or after death), so a 3-day lag is epidemiologically plausible. But a *near-simultaneous* fall in cases and deaths is also the signature of a common reporting driver, and I treat it as a genuine ambiguity rather than resolving it (§4.7).

**Read: deaths peaked in the week ending 08-15 at 52.1/day, and after a six-week oscillation have fallen to a series-low 33.5/day. Seven-block trend r = −0.00685/day (Rt ≈ 0.91); every window 1–7 weeks negative; the last week is −21.9 % (1.80 SD).**

### 4.6 Corroborating series (semi-independent of the confirmed-case count)

- **Yield per suspect-in-isolation — the decisive discriminator this run, and it argues *against* an artefact.** Isolation stock 09-13 → 09-16: **905, 938, 930, 905** (ends 09-16; §3). **938 on 09-14 is the highest value in the entire series** (previous maximum 896 on 08-28). Exact Sun–Wed like-for-like:
  - Prior week 09-06→09-09: isolation mean (819+813+833+823)/4 = 3288/4 = **822.0**; confirmations 82+71+86+99 = 338/4 = **84.5/day**; yield = 84.5/822.0 = **0.1028/day**.
  - Current week 09-13→09-16: isolation mean (905+938+930+905)/4 = 3678/4 = **919.5**; confirmations 58+87+59+71 = 275/4 = **68.75/day**; yield = 68.75/919.5 = **0.0748/day**.
  - **Stock +11.9 %, confirmations −18.6 %, yield −27.2 %.** Series trajectory of the yield proxy: week to 08-21 **0.1147** → week to 08-28 **0.0847** → week to 09-05 **0.0989** → week to 09-10 **0.1011** → **09-13→09-16 0.0748 ← series low**.
  - **Why this matters.** In the late-August episode the stock was *flat* (766 → 821 → 813 → 828, ±4 %) while yield fell — the signature of a **confirmation-throughput dip**, which I diagnosed correctly and which duly rebounded. This time the stock **rose to a series high** while yield collapsed. Case-finding effort is not falling; it is at its most intense. **Fewer confirmations on more effort is a genuine positivity decline.**
  - **The honest counter-argument, which I do not dismiss.** A rising isolation stock is *also* what a **laboratory-result bottleneck** looks like: suspects accumulate in isolation precisely because their results are pending, confirmations fall now, and a catch-up dump follows. Both readings fit a 4-day window. The tie-breaker below is recoveries.
- **Recoveries — the test that separates "lab bottleneck" from "real decline".** If the whole SitRep production chain had slowed, *every* flow would fall together. Recovered: 1548 (09-05) → 1647 (09-09) = 99/4 = **24.75/day**; 1671 (09-10) → 1798 (09-16) = 127/6 = **21.2/day**; and the clean in-week stretch 1726 (09-13) → 1798 (09-16) = 72/3 = **24.0/day**. **The recovery flow is essentially unchanged (24.75 → 24.0/day, −3 %) while confirmations fell 19 % and confirmed deaths fell 22 %.** A general reporting/throughput failure would have dragged recoveries down too. It did not. **This materially weakens — though it does not eliminate — the common-reporting-driver hypothesis.**
- **Apparent CFR — the backfill gauge, dead flat.** 48.08 % (09-05) → 48.26 % (09-12: 3475/7200) → **48.28 % (09-18: 3676/7614)**. Climb over the last six days: **+0.02 pt / 6 d = +0.004 pt/day**, against **+0.127 pt/day** during the mid-August backfill wave. Deaths and cases fell in almost exact proportion, so there is **neither a death backfill inflating deaths nor a reverse-backfill deflating them**. The death series is readable at face value.
- **Unresolved pool — the strongest constraint against a steep *death* decline, and it is at a record.** Pool = cases − deaths − recovered, computed to 09-16 (recovered unusable after): 1881 (09-05), 1953 (09-10), 2022 (09-13), **2072 (09-16)**. Growth 09-10 → 09-16: 2072/1953 = 1.0609 → r = ln(1.0609)/6 = **+0.0099/day** — *faster* than last week's +0.0075/day. At 48.28 % apparent CFR the pool commits roughly **0.4828 × 2072 ≈ 1000 further deaths**. Resolution rate 09-10 → 09-16: deaths +207 and recoveries +127 = 334/6 = **55.7/day** against incidence (7475 − 7022)/6 = **75.5/day** — resolution is **73.7 %** of incidence, **down** from 82.8 % last run. Implied mean residence in the unresolved pool = 2072/55.7 = **37.2 days** (up from 28.2), long enough that the recovered column is probably lagging.
  **Interpretation, carefully.** The pool grew faster because resolutions fell (deaths −22 %, recoveries −3 %) roughly in step with incidence (−19 %). A record, accelerating pool of ~2,072 unresolved confirmed cases **mechanically guarantees continued death output for weeks** whatever transmission does now, and is the main reason death `peak_decline` is held below the case value at every horizon and death `continued_trend`/`plateau` are propped up.
- **Investigation volume** (`national_suspected_cases_under_investigation`): mirror **still frozen at 13393 (08-04)**; the last value anywhere is 14673 (08-05), now **47 days stale**. The direct effort/yield decoupling test remains **retired**; the isolation-stock proxy above is its stand-in. What survives is the *level*: a ~14,700-deep backlog remains available for conversion into confirmations, a live `reacceleration` artefact channel I cannot monitor.
- **Suspected-case columns remain unusable.** `national_cumulative_suspected_cases` is non-monotone (…340 → 275 → 301 → 270) so despite its name it is a periodic count. `national_cumulative_suspected_deaths` is stale at 2026-07-11 (91).

### 4.7 Confounder assessment — DRC: is the mid-September fall real?

**Tests the fall PASSES (evidence it is a genuine downturn):**

1. **Magnitude beats quantified noise, for the first time in the series.** −18.9 % = **2.58 SD** on last week's pre-committed block SD; 2.12 SD against the six-block mean. The bar I set was 2 SD / ~15 %.
2. **Gapless reporting week.** n°121 → n°127 covers 09-12 → 09-18 with no missing report number. The 2026-08-11 false turn was falsified precisely by reporting gaps; this week has none.
3. **Broad-based across weekdays.** Five of six weekdays down 15–24 % against their own 4-week weekday means; no single suppressed day is carrying the result; the Sun–Fri window is arithmetically unbiased (+0.05 %, §4.1).
4. **Effort proxy moved the *opposite* way from an artefact.** Suspects-in-isolation **+11.9 % to a series high of 938** while confirmations fell 19 % ⇒ yield **−27.2 % to a series low**. Falling confirmations on rising case-finding effort is genuine falling positivity. This is the mirror image of the late-August throughput dip and is the single strongest piece of evidence this run.
5. **Recoveries did not fall** (24.75 → 24.0/day, −3 %), so the SitRep production chain as a whole did not slow — only the two confirmation-dependent flows did.
6. **CFR dead flat** (+0.004 pt/day): no backfill in either direction distorting the comparison.
7. **Zero revisions** for a second consecutive run, and the previous anchor's PDF-only days (09-11, 09-12) survived the mirror's advance unchanged.
8. **Deaths corroborate independently**, with every window 1–7 weeks negative and a −21.9 % week.
9. **Epidemiologically timely.** ~4 months in, 7,614 confirmed cases, a peak block of 93.0/day in mid-August, four months of accumulated response effort and real susceptible depletion/behaviour change in the index zones. A turn is due.

**Tests the fall FAILS, or cannot pass yet (evidence for caution):**

10. **It is ONE block.** My pre-committed relabel standard (adopted 2026-09-08, applied to the upside on 2026-09-15) requires **three consecutive same-sign non-overlapping weekly blocks**. I have one.
11. **The 2-week (+0.0019/day) and 3-week (−0.0019/day) windows disagree in sign** — the second explicit clause of that standard, also failed.
12. **The series has a documented false-turn base rate.** The 2026-08-11 run called a turn and was wrong (gaps); the 2026-09-01 run escalated to "decline" on two negative log-ratios and was wrong (the 75.3 trough rebounded to 85.1). **Two false downward turns in seven weeks is a strong prior against a third.** The present move is larger and better-corroborated than either, which is why I move a lot of mass — but not the label.
13. **The rising isolation stock is genuinely two-sided.** It supports "real positivity decline" *and* "pending-results backlog building toward a dump". Two documented dumps in nine weeks (07-22 +369, 08-09 +172) plus a ~14,700-deep frozen investigation backlog keep the dump channel live; a dump would print as `reacceleration` on both metrics with no transmission change.
14. **The last two anchor days are PDF-grid-only**, and n°126 (09-17) carried a **demonstrably corrupt** recovered value ("7") — the same failure mode as n°121. Cases/deaths on those days look clean (+66, +73 and +34, +37) and the earlier PDF island was later vindicated, but 09-17/09-18 are the most likely place for the anchor to move.
15. **Right-truncation.** The anchor (09-18) is **4 days** behind forecast_date, one day worse than last run.
16. **Deaths fell essentially simultaneously with cases** (3-day trailing-7 peak lag), which is consistent with a short confirmation-to-death interval at 48 % CFR but is *also* the signature of a common reporting driver. Ambiguous, and left ambiguous.
17. **The unresolved pool is at a record 2,072 and accelerating** (+0.99 %/day, ~1,000 committed deaths). This caps how far and how fast deaths can fall and makes a *sustained* steep death decline mechanically difficult over the next 2–4 weeks.
18. **No onset-date curve, no geographic granularity, no tests-performed series, no DRC positivity series.** Onset curves typically turn 1–2 weeks *before* reporting curves, so if this is real the true turn is already 1–2 weeks old; conversely, extension into a fresh health zone is invisible until it prints.

**Resolution.** Nine tests passed, and the two that failed (10, 11) are *time* tests that no single week could pass. My judgement: **P(the mid-September fall reflects a genuine decline in transmission rather than a reporting phenomenon) ≈ 0.60–0.65** — driven mostly by the effort-proxy inversion (4) and the recoveries test (5), discounted by the false-turn base rate (12) and the dump ambiguity (13). **The anchor label stays `plateau`, and the probability mass moves hard toward `peak_decline`.**

### 4.8 Framing: what "now" is, and what therefore counts as change

> **Anchor regime = plateau at ~80 confirmed cases/day with a fresh downward break in progress.** Seven non-overlapping weekly blocks **78.0, 93.0, 81.3, 75.3, 80.4, 85.1, 69.0**, mean **80.3**, SD **7.56 (CV 9.4 %)**, log-linear trend **r = −0.0028/day, Rt ≈ 0.96**. Trailing-7 **71.6/day (09-18)**, six consecutive daily declines, −15.9 % in six days. 2-week window +0.0019, 3-week −0.0019, 4-week −0.0036. Deaths **33.5/day** (series-low block), seven-block trend **r = −0.0069/day (Rt ≈ 0.91)**, every window negative, last week −21.9 % (1.80 SD).

Because the anchor is a plateau that has just stepped down, the four regimes are operationalised on the trailing-7 daily confirmed-case rate and its slope at the horizon, measured over a **gapless** week:

| Regime | Operational band at the horizon |
|---|---|
| `continued_trend` | the ~80/day plateau **reasserts**: trailing-7 back in roughly **76–90/day** with no sustained directional slope (\|r\| < ~0.006/day). This is the "mid-September dip was another oscillation, like late August" outcome |
| `plateau` | the curve **stops at the new lower level**: trailing-7 held inside roughly **63–76/day** with \|r\| ≤ ~0.004/day sustained — a one-step shift to a lower shelf and then flat, the classic behaviour of a multi-chain epidemic as individual chains extinguish |
| `peak_decline` | the break is **confirmed and continues**: sustained r < ~−0.015/day with trailing-7 below ~**63/day** at +1, ~**56/day** at +2, ~**51/day** at +3, ~**46/day** at +4 (these are 71.6 × exp(−0.015 × days_from_anchor)), surviving a complete gapless week |
| `reacceleration` | the curve **breaks upward**: sustained r > ~+0.012/day with trailing-7 back above ~**90/day** (near the series-high block of 93.0), whether from renewed transmission, geographic extension, or a backlog/reconciliation dump printing as a surge |

**Stated sensitivity, not buried.** `continued_trend` and `plateau` are again partly degenerate — they are separated only by *where* the curve flattens (the old ~80/day shelf versus the new ~70/day shelf), a distinction that a 7.6–9.4 % weekly noise band can easily blur. Their **sum** (**0.58 / 0.52 / 0.48 / 0.45** on cases) is more robust than either alone. The other robust quantities: **P(clear break, either direction)** = `peak_decline` + `reacceleration` = **0.42 / 0.48 / 0.52 / 0.55**; **P(net downward break)** = 0.32 / 0.37 / 0.41 / 0.44 versus **P(net upward break)** = 0.10 / 0.11 / 0.11 / 0.11. **Downward now leads upward by roughly 3–4× at every horizon — a complete reversal of last week's ordering.**

### 4.9 Balance of forces — DRC

**Toward a downward break (`peak_decline`, 0.32 → 0.44; raised sharply from 0.10 → 0.20):** the first ≥2 SD weekly move of the series (−18.9 %, 2.58 SD) in a **gapless** reporting week with **zero revisions**; six consecutive daily declines in the trailing-7 (85.1 → 71.6, −15.9 %); the fall broad-based across five of six weekdays; the effort proxy **inverted** — suspects-in-isolation at a **series high of 938 (+11.9 %)** while yield fell to a **series low of 0.0748 (−27.2 %)**, i.e. fewer confirmations on *more* case-finding; recoveries essentially unchanged (−3 %), ruling out a general SitRep slowdown; CFR dead flat (+0.004 pt/day), ruling out backfill distortion; deaths corroborating with **every** window 1–7 weeks negative and a −21.9 % week; the seven-block fit now clearly negative (r = −0.0028/day, Rt 0.96) where it read −0.0003 last week; and the plain epidemiology of month four with ~7,600 cases, real susceptible depletion in the index zones and four months of response. Rising with horizon because a genuine turn, once begun, tends to be sustained, and because the thresholds (§4.8) relax with lead time — reaching 0.44 at +4, where 30 days makes r ≈ −0.015/day mechanically sufficient.

**Toward the old plateau reasserting (`continued_trend`, 0.36 → 0.26; cut from 0.57 → 0.41):** the pre-committed relabel standard is **not met** — one negative block, not three, and the 2-week (+0.0019) and 3-week (−0.0019) windows disagree in sign; the series has produced **two false downward turns in nine weeks** (2026-08-11 on gaps, 2026-09-01 on the 75.3 trough that rebounded to 85.1), so the base rate against a third is real; the late-August precedent shows a −7.4 % block fully reversing within two weeks, and pure weekly noise (SD 9.4 %) can take 69.0 back above 76 in a single week; the two newest days are PDF-grid parses from a report (n°126) whose grid parse is demonstrably imperfect; the anchor is 4 days stale; and the ~14,700-deep investigation backlog plus the possibility that the rising isolation stock reflects **pending lab results** could release confirmations back into the series. Still the largest single cell at +1 (0.36) because 9 days is short relative to the noise, but no longer modal beyond +1 once `peak_decline` overtakes it at +2.

**Toward a new lower shelf (`plateau`, 0.22 → 0.19; raised from 0.13 → 0.17):** this cell rises this week for a specific structural reason — last week the anchor was *already* flat, so `plateau` could only mean the demanding state where the ±8 % oscillation collapses; **this week the curve has visibly moved**, so "it stops here at ~70/day" is a genuinely distinct and quite likely outcome. **Bundibugyo virus has no licensed vaccine or therapeutic** (Ervebo and the licensed monoclonals are Zaire-specific — a qualitative judgement, explicitly **not** an in-repo number), so the abrupt ring-vaccination-driven collapses of recent EBOV outbreaks are unavailable; control must come from case-finding, isolation and burial practice alone, and such epidemics characteristically step down onto a floor of hard-to-reach chains and sit there for months. The record 2,072-case unresolved pool and the ~14,700-deep investigation backlog both argue there is plenty of unfinished business to keep incidence pinned above zero. Drifting gently *down* across horizons (0.22 → 0.19) because the longer the lead, the more likely a curve that has started moving keeps moving into `peak_decline` rather than arresting.

**Toward an upward break (`reacceleration`, 0.10 → 0.11; roughly halved from 0.20 → 0.22):** cut because the momentum channel has reversed outright — the two consecutive positive log-ratios that drove last week's elevation were followed by a −0.210 ratio; the up-break threshold (~90/day) is now **+26 %** away from 71.6 versus +12 % last week; and the death series turned down on every window. What keeps it at a floor of 0.10–0.11 rather than lower: the **dump channel is arguably stronger than last week**, because the isolation stock at a series high may represent **pending results** that release in one print (precedents 07-22 +369, 08-09 +172), the ~14,700-deep investigation backlog is still convertible and its monitoring column is 47 days stale, the unresolved pool is at a record and accelerating, and geographic extension into a new health zone is invisible in a national-only series until it prints. Held near-flat across horizons — the artefactual channel does not weaken with lead time while the genuine-resurgence channel slowly strengthens.

**Resulting DRC-cases allocation.** `continued_trend` **0.36 → 0.31 → 0.28 → 0.26**; `plateau` **0.22 → 0.21 → 0.20 → 0.19**; `peak_decline` **0.32 → 0.37 → 0.41 → 0.44**; `reacceleration` **0.10 → 0.11 → 0.11 → 0.11**. `any_substantial_change` **0.64 / 0.69 / 0.72 / 0.74** — well above last week's 0.43 / 0.50 / 0.55 / 0.59, and the largest single-run move of the series, justified by the first ≥2 SD block move the series has produced and by the effort-proxy inversion that distinguishes it from the two previous false turns.

**DRC deaths** carry uniformly **lower** change probability than cases at the same horizon (**0.58 / 0.64 / 0.68 / 0.71** vs **0.64 / 0.69 / 0.72 / 0.74**), respecting the case-to-death lag. Specifics: (i) the record **2,072**-case unresolved pool, growing at **+0.99 %/day** and committing **~1,000 further deaths** at 48.28 % CFR, **guarantees roughly 56 resolutions/day for weeks** regardless of what transmission does now, which props up death `continued_trend` and `plateau` above the case values; (ii) that same pool mechanically resists a *steeper sustained* death decline, so death `peak_decline` (**0.26 → 0.40**) sits below the case value at every horizon — the largest and most defensible gap in the table; (iii) death `plateau` (**0.23 → 0.21**) is set slightly above the case value, because a death curve pinned at ~34/day by pool drainage is the single most mechanically likely death outcome; (iv) death `reacceleration` (**0.09 → 0.10**) is set just **below** the case value at each horizon, since the case side leads by 0.5–1 week here and deaths are the noisier series (CV 14.4 % vs 9.4 %), so their −21.9 % week is only 1.80 SD and carries less information per unit magnitude; a pool-drainage rebound in deaths is also possible without any transmission change.

---

## 5. Uganda — dynamics read, with arithmetic

### 5.0 An eighth consecutive run with no new dated data

`numerical_data_uganda_cases.csv` is byte-unchanged: 66 rows, ending 2026-07-28, `new_confirmed_cases` = 0 throughout 06-22 → 07-28. `numerical_data_uganda_numerical_values.csv` is byte-identical to the prior run, including `total_persons_tested` = **3525** — a **fourth consecutive run at this value**. `dashboard_updated_relative` has moved "49 days ago" → **"Updated 56 days ago"**. Uganda is **effectively unmonitored** at forecast_date; confidence in its zeros rests on elapsed-time and resolved-case arithmetic rather than on current surveillance output. Prior-run indicator #10 ("a fourth freeze ⇒ raise `reacceleration` by ~0.02") has fired — and is offset this run by falling DRC importation pressure (§5.3).

### 5.1 Cases

Cumulative = 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days** in the dated series. Weekly new cases: week ending 06-21 = 20 − 19 = **1**; every Mon–Sun week from 22 Jun through 20 Sep = **0** as far as the series reaches. r is not estimable from a run of zeros.

**Elapsed-time arithmetic, which needs no dashboard refresh:** last case confirmed **2026-06-21**; forecast_date 2026-09-22 is 9 (remainder of June) + 31 (July) + 31 (August) + 22 = **93 days** later. At a ~14-day generation interval that is 93/14 = **6.6 generation intervals** with no descendant, consistent with in-country **Rt ≈ 0**. It is **72 days beyond** the maximum ~21-day incubation period and **51 days past** the 42-day two-incubation-period clock from last confirmation (which expired 2026-08-02).

Corroborating snapshot indicators (all unchanged): `active_contacts_under_follow_up` = **0**; contacts completed 821 / listed 831 = **98.8 %** cleared; `current_admissions` = **0**; alerts verified 594 / total 604 = **98.3 %** worked; 18 recoveries + 2 deaths = 20 = **all cases resolved**. Cumulative positivity 20/3525 = **0.57 %**. **Read: quiescent; the chain is interrupted.**

A formal end-of-outbreak declaration inside the window would be **administrative, not a curve-shape change**, and is scored `continued_trend`.

### 5.2 Deaths

`cumulative_deaths` = **2** against 20 cases (CFR 2/20 = **10 %**) and 18 recoveries — **zero unresolved cases** that could yield a further death. A new Uganda death requires a new infection first, then a further ~1–3 weeks. **Read: flat with no pipeline whatsoever.**

### 5.3 Confounders — Uganda

- **The anchor is 61–82 days ahead of the horizons**, versus 9–30 days for DRC. A newly detected Uganda case could already exist unpublished at forecast_date; the dashboard has not moved in 56 days.
- **Testing counter frozen at 3525 for a fourth run.** With active contacts at 0 and 98.8 % of contacts discharged, the contact-tracing apparatus that produced June's zeros is largely stood down. A low-level missed chain would be harder to see now than in June. This is the main reason `reacceleration` is not floored near zero.
- **Importation hazard: falling for the first time in three runs.** 15 of 20 Uganda cases were imported (local:imported = 5:15) and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) documents heavy cross-border movement. DRC trailing-7 incidence has moved **80.4/day (09-05) → 85.1/day (09-12) → 71.6/day (09-18)**, i.e. per-day importation pressure is **−15.9 %** on last run. A genuine, if modest, *downward* force on Uganda `reacceleration` — which roughly cancels the upward force from the fourth testing freeze.
- **Definitional care at exactly zero.** `plateau` ("levelled off relative to now") is near-degenerate with `continued_trend` at zero, so I reserve it for a distinct real state: **sporadic low-level non-zero incidence** — an isolated importation or two establishing a flat non-zero floor without sustained onward transmission. `peak_decline` is near-impossible below zero (a small cluster stamped out within the window nets to `plateau` under the endpoint rule), so it is held at a **0.01** floor rather than 0.00.

### 5.4 Balance of forces — Uganda

Quiescence is now very well established: 0 active contacts, 0 admissions, all 20 cases resolved, **93 days ≈ 6.6 generation intervals** since the last confirmation, 98.8 % of contacts through 21-day follow-up, the 42-day clock expired 51 days ago, cumulative positivity 0.57 %. `continued_trend` is strongly modal at **0.85 / 0.83 / 0.81 / 0.79**.

Compared **per unit lead time** with the prior run (0.84 at lead 61, 0.82 at lead 68, 0.80 at lead 75 → now 0.85 at lead 61, 0.83 at lead 68, 0.81 at lead 75), this is a marginal *increase* in confidence at each matched lead: 7 more days of elapsed quiescence plus a **−15.9 %** fall in DRC importation pressure slightly outweigh the fourth testing freeze and the 56-day-stale dashboard. The absolute numbers still decay across horizons because the leads are longer (61–82 days) — hence `any_substantial_change` **0.15 / 0.17 / 0.19 / 0.21**, marginally above last week's 0.14 / 0.16 / 0.18 / 0.20 purely on lead time.

The only meaningful change channel is `reacceleration` (**0.09 / 0.10 / 0.12 / 0.13**), and it remains almost entirely **exogenous**: re-importation from a large DRC epidemic across a busy border, plus reduced contact-tracing sensitivity. It stays modest because importation of a *case* is considerably more likely than **renewed sustained transmission**, and only the latter qualifies. `plateau` gets **0.05–0.07** (the sporadic-importation floor), `peak_decline` **0.01**.

**Uganda deaths** are held strictly and substantially below cases (**0.05 / 0.07 / 0.09 / 0.12** vs 0.15 / 0.17 / 0.19 / 0.21): with **zero unresolved cases**, a death-curve change needs a new infection *plus* the 1–3-week case-to-death lag, which consumes a large fraction of even the 61-day +1 lead. Death `reacceleration` starts at 0.03 and reaches only 0.09 by +4.

---

## 6. Leading indicators to watch (would move this forecast most)

1. **The complete Mon–Sun week 21–27 Sep, and specifically the block ending 09-26 against 69.0/day.** A **second** consecutive block below ~72/day ⇒ two same-sign blocks, one short of the relabel standard ⇒ move a further ~0.05–0.08 into `peak_decline`. A block **below ~63/day** ⇒ the decline is compounding, not a step ⇒ move decisively into `peak_decline` and consider relabelling the anchor to `decline` next run. A block back at **78–85/day** ⇒ the mid-September fall was another oscillation like late August ⇒ revert `continued_trend` toward 0.50 and cut `peak_decline` back below 0.20. A block flat at **66–72/day** ⇒ new shelf ⇒ move into `plateau`. Any single day > ~200 is a reconciliation dump, **not** a turn (precedents 07-22 +369, 08-09 +172).
2. **Suspects-in-isolation (905 at 09-16, series-high 938 on 09-14) against yield (0.0748/day, series low).** The decisive discriminator this run. **Stock staying high or rising while yield stays near 0.075** ⇒ genuine falling positivity ⇒ raise `peak_decline` further. **Stock falling sharply back toward ~800 while confirmations stay low** ⇒ effort is winding down and part of the decline is artefactual ⇒ move mass from `peak_decline` into `plateau`. **A burst of confirmations that draws the stock down fast** ⇒ the stock rise was pending lab results ⇒ the fall was a bottleneck ⇒ raise `reacceleration` and `continued_trend`. **Note the isolation column has no value after 09-16** — if PDF-only days persist, this proxy goes dark.
3. **Recoveries (24.0/day over 09-13→09-16, essentially unchanged).** This is the test that separated "real decline" from "SitRep slowdown" this run. If recoveries now collapse alongside cases and deaths, the common-reporting-driver hypothesis revives and `peak_decline` should be cut by ~0.08.
4. **Unresolved pool (2072 at 09-16, +0.99 %/day; resolution 73.7 % of incidence, down from 82.8 %).** The pool must **stop growing** before a steep, sustained death decline is possible. If the pool flattens or falls next run, raise death `peak_decline` at +2/+3 by ~0.05–0.08. If it keeps accelerating, deaths will be held up mechanically and death `continued_trend`/`plateau` should rise.
5. **Apparent CFR (48.28 %, climb +0.004 pt/day).** Holding near 48 % ⇒ the proportional case/death fall is undistorted. A renewed steep climb (> ~0.10 pt/day) ⇒ death backfill resumed ⇒ discount any death rebound. A *fall* below ~47.5 % ⇒ deaths are being under-reported relative to cases ⇒ discount the death decline specifically.
6. **Weekly block log-ratio trajectory.** Cases **+0.176 → −0.134 → −0.077 → +0.066 → +0.057 → −0.210**; deaths **+0.185 → −0.140 → −0.165 → −0.018 → +0.129 → −0.247**. A **second** consecutive negative case ratio takes the series to two of the three blocks required to relabel; a positive ratio next week confirms oscillation around a flat mean and would be the third false turn.
7. **Whether the mirror advances past 09-16 and fills its holes at 09-11/09-12/09-14, and whether `national_suspected_cases_under_investigation` (13393 at 08-04, now 47 days stale) resumes.** If investigations resume, the effort/yield decoupling test becomes usable again and would largely settle indicator 2. Also watch whether the mirror revises the PDF-only 09-17/09-18 values — an upward revision would shrink the measured fall.
8. **Further entries in `outdated_INSP_reports.csv`** (still 3 for a sixth run) — any new supersession means a retrospective revision is in flight and the recent block is unsafe.
9. **Sundays.** 09-13 printed **58** against a Sunday mean of 71.75 (−19 %), restoring the classic Sunday deficit after 09-06's anomalous 82. Watch 09-20: a Sunday near 70+ would argue the mid-September fall is partly a weekend-reporting artefact reasserting; a Sunday near 50 confirms the lower level.
10. **Uganda: any non-zero `new_confirmed_cases`; `total_persons_tested` moving off 3525; `active_contacts_under_follow_up` off 0; `dashboard_as_of_date` advancing past 2026-07-28.** One new case ⇒ move mass from `continued_trend` to `plateau`; a second-generation *local* case ⇒ move decisively to `reacceleration`. Tests resuming with cases held at 20 ⇒ lower `reacceleration` by ~0.02; a fifth freeze ⇒ raise it by ~0.02.

---

## 7. Prior-vs-now delta (what changed and why)

| Cell | Prior (2026-09-15) | Now (2026-09-22) | Driver |
|---|---|---|---|
| DRC anchor | 2026-09-12, 7200 / 3475 | **2026-09-18, 7614 / 3676** (mirror to 09-16 = 7475 / 3605; INSP n°126/n°127 for 09-17, 09-18) | Series advanced 6 days; **zero revisions** for a second consecutive run; the prior anchor's PDF-only days survived the mirror's advance unchanged |
| DRC case regime | "plateau: trailing-7 85.1/day; six blocks mean 82.2, SD 7.6 %; six-block fit r = −0.0003/day; Rt ≈ 1.00; residual tilt gone" | **"plateau at ~80/day with a fresh downward break in progress: trailing-7 71.6/day; seven blocks 78.0/93.0/81.3/75.3/80.4/85.1/69.0, mean 80.3, SD 9.4 %; seven-block fit r = −0.0028/day, Rt 0.96; last block −18.9 % = 2.58 SD"** | The first ≥2 SD weekly move of the series, in a gapless reporting week, with the effort proxy inverted |
| DRC cases `continued_trend` | 0.57 / 0.50 / 0.45 / 0.41 | **0.36 / 0.31 / 0.28 / 0.26** | Cut hard: six consecutive daily trailing-7 declines, broad-based across five of six weekdays, with independent death corroboration |
| DRC cases `plateau` | 0.13 / 0.15 / 0.16 / 0.17 | **0.22 / 0.21 / 0.20 / 0.19** | Raised: the curve has now *moved*, so "it stops here at ~70/day" is a distinct, likely state rather than the near-degenerate "oscillation collapses" it was last week |
| DRC cases `peak_decline` | 0.10 / 0.14 / 0.17 / 0.20 | **0.32 / 0.37 / 0.41 / 0.44** | The headline move. Pre-committed indicator #1 fired (block at the ~68–69/day threshold), indicator #2 fired in the strongest possible form (yield −27.2 % on stock **+11.9 %** to a series high), indicator #5 unchanged (CFR flat), gapless week, zero revisions, deaths negative on every window |
| DRC cases `reacceleration` | 0.20 / 0.21 / 0.22 / 0.22 | **0.10 / 0.11 / 0.11 / 0.11** | Roughly halved: the momentum that justified last week's elevation reversed outright (+0.057 → −0.210); the ~90/day threshold is now +26 % away. Floored at 0.10 by the dump channel, which the series-high isolation stock arguably *strengthens* |
| DRC cases `any_substantial_change` | 0.43 / 0.50 / 0.55 / 0.59 | **0.64 / 0.69 / 0.72 / 0.74** | Largest single-run move of the series; justified by the first ≥2 SD block move and by the artefact tests that distinguish it from the two previous false turns |
| DRC: which break direction leads | upward at every horizon (0.20–0.22 vs 0.10–0.20) | **downward by 3–4× at every horizon** (0.32–0.44 vs 0.10–0.11) | Complete reversal on one week of data — warranted only because that week is the first to clear the pre-committed noise bar and the artefact battery |
| DRC deaths `any_substantial_change` | 0.39 / 0.46 / 0.51 / 0.55 | **0.58 / 0.64 / 0.68 / 0.71** | Deaths fell 21.9 % with every window 1–7 weeks negative and CFR flat; held below cases per the lag rule |
| DRC deaths `peak_decline` | 0.07 / 0.11 / 0.14 / 0.17 | **0.26 / 0.31 / 0.36 / 0.40** | Raised, but kept below the case value: the record **2,072** pool growing at +0.99 %/day and committing ~1,000 deaths mechanically resists a steep sustained death decline |
| DRC deaths `reacceleration` | 0.19 / 0.20 / 0.21 / 0.21 | **0.09 / 0.10 / 0.10 / 0.10** | The +0.0222/day short-window death slope that drove last week's elevation has inverted to −0.0394/day |
| Uganda cases | 0.14 / 0.16 / 0.18 / 0.20 (leads 54–75) | **0.15 / 0.17 / 0.19 / 0.21** (leads 61–82) | Longer leads only; *per matched lead* a marginal increase in confidence (7 more days of quiescence, 93 d ≈ 6.6 generations, DRC importation pressure **down** 15.9 %, offset by a fourth testing freeze) |
| Uganda deaths | 0.04 / 0.06 / 0.08 / 0.11 | **0.05 / 0.07 / 0.09 / 0.12** | Longer leads only; still zero unresolved cases ⇒ no death pipeline at all |

**Methodological note — the standard, applied honestly for a third time.** The relabel standard adopted on 2026-09-08 requires **three consecutive same-sign non-overlapping weekly blocks, corroboration from the yield-per-suspect proxy moving the same way, and 2-week and 3-week window sign agreement**. This week: **one** negative block (not three); the yield proxy corroborates **emphatically** (−27.2 % on a stock that rose 11.9 % to a series high — the strongest corroboration the proxy has ever given); and the 2-week (+0.0019) and 3-week (−0.0019) windows **disagree in sign**. **The standard is not met, so the anchor label stays `plateau`** — but unlike the two up-weeks of last run (0.9 and 0.8 SD), this move clears the 2 SD noise bar at **2.58 SD**, so the probability mass moves much further than the label does. That asymmetry — a conservative label with an aggressively updated distribution — is the intended behaviour of the standard, and it is what keeps a fourth false turn from being written into the anchor.

---

## 8. Key uncertainties

- **Whether the mid-September fall is a genuine turn or the third false turn of this series is the central unresolved question,** and one week cannot settle it. My read (≈0.60–0.65 genuine) rests almost entirely on two pieces of evidence: the **effort-proxy inversion** (suspects-in-isolation at a series high of 938, +11.9 %, while yield fell 27.2 % to a series low) and the **recoveries test** (24.75 → 24.0/day, −3 %, ruling out a general SitRep slowdown). If either turns out to be a coincidence — for instance if the isolation stock rose because *lab results were pending* rather than because case-finding intensified — then `peak_decline` at 0.32–0.44 is far too high.
- **The rising isolation stock is the single most two-sided number in the dataset.** It supports "real positivity decline" and "pending-results backlog building toward a dump" equally well on four days of data. A catch-up dump next week would print as `reacceleration` on both metrics with no transmission change, and would invalidate most of this run's move.
- **`continued_trend` versus `plateau` is again partly degenerate** — they differ only in *where* the curve flattens (~80/day versus ~70/day), a gap of about 1.3 block SDs. Their **sum** (0.58 / 0.52 / 0.48 / 0.45 on cases) is the robust quantity.
- **The unresolved pool is at a record 2,072 and accelerating** (+0.99 %/day, ~1,000 committed deaths at 48.28 % CFR, implied ~37.2-day mean residence), and the resolution-to-incidence ratio *fell* from 82.8 % to 73.7 %. This caps death `peak_decline` below the case value at every horizon, and it means deaths could stay elevated — or rebound mechanically — for weeks even during a genuine case decline.
- **Deaths and cases fell almost simultaneously** (trailing-7 peaks 3 days apart). At 48 % apparent CFR a short confirmation-to-death interval makes this plausible, but it is also exactly what a common reporting driver looks like. I have left this ambiguity unresolved rather than forcing it.
- **Reporting noise is large and now larger:** seven-block SD **9.4 %** on cases and **14.4 %** on deaths, plus a ~19 % Sunday deficit that reasserted on 09-13 (58) after 09-06's anomalous 82. The death move (1.80 SD) does **not** clear the 2 SD bar that the case move (2.58 SD) does.
- **The last two anchor days are PDF grid parses**, and 09-17 (n°126) carried a demonstrably corrupt recovered value ("7") — the identical failure mode as 09-12 (n°121). The cases/deaths on those days look clean (+66, +73; +34, +37) and the earlier PDF island was later vindicated by the mirror, but 09-17/09-18 are where the anchor is most likely to move, and an upward revision would shrink the measured fall.
- **Dump risk.** Two documented catch-up dumps in nine weeks and a ~14,700-deep convertible investigation backlog frozen 47 days. This is the entirety of the 0.10–0.11 `reacceleration` floor.
- **No onset-date curve, no geographic granularity, no tests-performed series, no DRC positivity series.** Onset curves typically turn 1–2 weeks before reporting curves, so if this turn is real the true turn is already 1–2 weeks old and the decline may be steeper than 71.6/day suggests; conversely, extension into a fresh health zone is invisible until it prints.
- **Uganda's dated series is eight runs stale** and the one live field that moved four runs ago has stayed frozen. The 0.79–0.85 `continued_trend` rests on elapsed-time and resolved-case arithmetic, not on current surveillance output.
- **Uganda's 42-day clock expired 51 days ago.** A formal declaration inside the window may remove Uganda from scope on future runs; that is administrative, not a regime change, and is scored `continued_trend` here.

---

## 9. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 16 cells: DRC cases 0.36+0.64, 0.31+0.69, 0.28+0.72, 0.26+0.74; DRC deaths 0.42+0.58, 0.36+0.64, 0.32+0.68, 0.29+0.71; Uganda cases 0.85+0.15, 0.83+0.17, 0.81+0.19, 0.79+0.21; Uganda deaths 0.95+0.05, 0.93+0.07, 0.91+0.09, 0.88+0.12. **All = 1.00** ✓
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: DRC cases 0.22+0.32+0.10=0.64, 0.21+0.37+0.11=0.69, 0.20+0.41+0.11=0.72, 0.19+0.44+0.11=0.74 ✓; DRC deaths 0.23+0.26+0.09=0.58, 0.23+0.31+0.10=0.64, 0.22+0.36+0.10=0.68, 0.21+0.40+0.10=0.71 ✓; Uganda cases 0.05+0.01+0.09=0.15, 0.06+0.01+0.10=0.17, 0.06+0.01+0.12=0.19, 0.07+0.01+0.13=0.21 ✓; Uganda deaths 0.01+0.01+0.03=0.05, 0.02+0.01+0.04=0.07, 0.02+0.01+0.06=0.09, 0.02+0.01+0.09=0.12 ✓
- **Deaths change ≤ cases change at each horizon:** DRC 0.58≤0.64, 0.64≤0.69, 0.68≤0.72, 0.71≤0.74 ✓; Uganda 0.05≤0.15, 0.07≤0.17, 0.09≤0.19, 0.12≤0.21 ✓
- All probabilities in [0,1]; **no 0.00 and no 1.00 anywhere** ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; **no monotonicity imposed** — DRC cases `plateau` *falls* across horizons (0.22, 0.21, 0.20, 0.19) while `peak_decline` rises and `continued_trend` falls; DRC deaths `plateau` is flat then falls (0.23, 0.23, 0.22, 0.21) and `reacceleration` flattens at +2–+4; Uganda `peak_decline` is flat at its 0.01 floor ✓
- Row count: 2 metrics × 5 events × 4 horizons = **40 per country** × 2 countries = **80 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Anchors and leads: DRC **2026-09-18** (7614 cases / 3676 deaths; INSP SitRep n°127, mirror corroborating to 09-16 at 7475 / 3605), `days_from_anchor` 9/16/23/30; Uganda **2026-07-28** (20 cases / 2 deaths), 61/68/75/82 ✓
- Horizon week-endings are Sundays (verified from `dashboard_as_of_text` "Tuesday, 28 July 2026" plus `dashboard_updated_relative` "Updated 56 days ago" ⇒ 2026-07-28 + 56 = 2026-09-22, 56 = 8×7 ⇒ 2026-09-22 is a Tuesday ⇒ 09-20 and 09-27 are Sundays; corroborated by 08-23, 08-30 and 09-13 being low days of their weeks): **2026-09-27 / 10-04 / 10-11 / 10-18**, all on/after forecast_date (09-20 is the last Sunday *before* it and is excluded) ✓
- **Data-quality status flagged (§3):** **zero revisions** anywhere in the historical series for a second consecutive run; 09-13, 09-15, 09-16 arrive complete from the mirror and 09-14 from INSP n°123; 09-17 (n°126) and 09-18 (n°127) are PDF grid parses carrying cases + deaths only; the 09-17 `recovered` value **"7" is corrupt and was correctly discarded** by the pipeline (blank in the CSV) and is not used — recovered/isolation/pool arithmetic therefore stops at 09-16; report numbering n°121 (09-12) → n°127 (09-18) is **gapless across the entire break week**; 2026-07-22 remains a dump and is excess-adjusted (−276 cases, −191 deaths) wherever a window spans it ✓
- **Apparent-turn artefact explicitly assessed (§4.7, nine passes / two time-tests failed / seven cautions):** the mid-September fall is judged **more likely genuine than artefactual (≈0.60–0.65)** on the strength of the effort-proxy inversion (isolation stock **+11.9 % to a series high 938** while yield fell **−27.2 % to a series low 0.0748**), the recoveries test (−3 %, ruling out a general SitRep slowdown), the flat CFR (+0.004 pt/day, ruling out backfill), the gapless reporting week and zero revisions — but it is **one block**, the 2-week/3-week windows **disagree in sign**, and the series has produced **two prior false downward turns**, so the anchor label is **not** changed and 0.36/0.31/0.28/0.26 is retained for `continued_trend`. The rising isolation stock is explicitly flagged as the one number that could equally indicate a **pending-results backlog** and hence a coming dump ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `reasoning/2026-09-15_turning-point-forecast.md` (used only for the prior probability set, the prior-run values used in the revision check, the pre-committed noise SDs and thresholds, and the 07-22/08-09 dump adjustments). The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §4.9 ✓
