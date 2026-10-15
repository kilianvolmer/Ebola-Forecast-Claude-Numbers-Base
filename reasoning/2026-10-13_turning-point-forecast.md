# Turning-point / regime-probability forecast — DRC, 2026 Bundibugyo Ebola outbreak

**forecast_date:** 2026-10-13 (pipeline runtime contract)
**Information cutoff:** 2026-10-13T00:00:00Z — only in-repo material dated at or before this is used.
**Country in scope:** DRC only (40 rows). No Uganda rows this run.
**Output CSV:** `forecasts/turning_points/2026-10-13.csv` — `Glob forecasts/turning_points/*` returned 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06 and 10-06_v2 only, so **no `_v2` suffix is needed**.
**Prior (in-repo, a prior and not a template):** `forecasts/turning_points/2026-10-06_v2.csv` + `reasoning/2026-10-06_turning-point-forecast_v2.md` (the authoritative `_v2` version of that round).

> ## Headline
>
> **The decline is over. The third consecutive non-declining weekly block has printed, and I am relabelling the anchor regime from "shallow, weakly-established decline" to "near-flat shelf with a mild upward tilt."** Eight new DRC days (2026-10-04 → **2026-10-10**, with 10-03 absent and 10-07/10-08 blank for cases and deaths) complete the picture. On a clean **8-day non-overlapping block grid anchored on 2026-10-10**, new confirmed cases read **79.0 → 58.9 → 62.0 → 67.0 per day**: one sharp step down around 2026-09-16/17, then **two consecutive rises (+5.3 %, then +8.1 %)**. Deaths do the same: **36.9 → 28.5 → 30.9 → 32.0/day** (+8.3 %, +3.6 %).
>
> **The adopted anchor rate moves from r = −0.013/day (Rt proxy 0.83) to r ≈ +0.002/day (Rt proxy ≈ 1.03) on cases**, and from −0.014 to **+0.004/day (Rt-equiv ≈ 1.05)** on deaths. These are medians of ten estimators each; the estimators split cleanly by window — everything that *starts after* the mid-September step is **+0.007 to +0.021/day**, everything that *spans* the step is **−0.004 to −0.010/day**. There is no longer any window shorter than four weeks that shows a decline. Rt is now a coin flip rather than clearly sub-1.
>
> **The rise is probably not transmission intensification, and that is the single most important judgement in this run.** The suspects-in-isolation stock reversed its monotone fall and jumped **+15.9 % (822.4 → 953.3/day)** while the confirmation yield per suspect-in-isolation *fell* **0.0787 → 0.0703 (−10.7 %)**. More people in the net, proportionally fewer confirmations out of it: that is an effort/ascertainment signature, not an intensification signature. Two of the prior's pre-committed triggers resolved in exactly this direction (indicators #1 and #3).
>
> **Scoring note:** the prior's `continued_trend` cell failed for a **third** consecutive round — but only just, and the prior was far better calibrated than the two before it. The realised week landed in the prior's pre-committed `plateau` band on both metrics (cases 67.43/day vs band 61–76, prior 0.37, nearly modal; deaths 33.57/day vs band 30.6–39, prior 0.39, joint-modal). Raising `any_substantial_change` ~0.12 last run was the right move. I keep that correction, act on the fired triggers, and relabel the anchor rather than making a fourth consecutive bet that a decline persists.

---

## 1. Sources actually read (in-repo only; no internet; no code executed — all arithmetic by hand)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected deaths / suspects-in-isolation / suspects-under-investigation, daily **2026-05-14 → 2026-10-10** (141 dated rows). **Seven new dates** since the prior run: 10-04, 10-05, 10-06, 10-07, 10-08, 10-09, 10-10. **2026-10-03 has no row at all**, and **10-07 / 10-08 carry blank cases and deaths** (recovered and isolation only). Every count in this document is a difference of one of these cumulative columns. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE mirror `latest_date` = **2026-10-06** for cases (8728), deaths (4205), recovered (2269), isolation (1066) — advanced only 4 days, so **the last four days of the series are PDF-grid-parser values with no mirror confirmation**. `insp_fallback` for 2026-10-10 gives 8978 / 4336 / 2356 / 945, `post_url` `…sitrep-n149-mve-bdbv-10-10-2026/`, `report_number` **149**. `insp_gap_fallbacks` additionally supply 10-09 (n°148, 8914/4315/946/2338), 10-08 (n°147 — **cases "4", deaths "2"**, isolation 950, recovered 2320) and 10-07 (n°146 — **cases "4", deaths "2"**, isolation 980, recovered 2292). `github_parser_conflicts` records the identical "4"/"2" pathology on 10-01, 10-04, 10-05 and 10-06, in every case overridden by the mirror. `national_cumulative_suspected_cases` / `…_under_investigation` mirrors **still frozen at 2026-08-04** (270; 13393 — now **67 days stale**); suspected deaths stale at 2026-07-11. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged at five entries** — the newest is still `2026-10-05T00:19:47Z, 2026-10-01_INSP_report.pdf, n°140 → 2026-10-01_n141_INSP_report.pdf`. **No new retrospective re-issue this week.** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Used **only** as an in-repo calendar cross-check (§2). `dashboard_as_of_text` = "Tuesday, 28 July 2026"; `dashboard_updated_relative` = **"Updated 77 days ago"**. No Uganda rows are produced this run. |
| `data/processed/README_bdbv2026_mobility_data.md` | Read in full and **not used for any number**. Every mobility layer is static or ends before the forecast window (OSRM static 2026-03; cross-border static, undated means; IDP weekly ends **2025-12-22**; Flowminder April-2026 snapshot and March-2026 PDF extracts; short-trips annex **2026-04-30 → 05-24** and cohort windows ending **2026-06-08**). It contributes **no temporal signal inside 2026-10-04 → 2026-11-08**. Its only relevance is negative and is recorded as such in §4.7: **there is no in-repo series that would let me see geographic extension into a fresh health zone before it prints nationally.** |
| `reasoning/2026-10-06_turning-point-forecast_v2.md`, `forecasts/turning_points/2026-10-06_v2.csv` | The prior. Used for: the pre-committed +1 operational bands used in the scoring (§3), the prior probability set (read row-by-row from the CSV), the prior-recorded values used in the revision check, the prior's weekday means, the pre-committed leading-indicator triggers, and the 2026-07-22 / 2026-08-09 dump precedents. |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Still not present** — the mirror CSVs are not committed, so file-level provenance comes from the metadata JSON alone. Carried forward as a limitation. |

**Source discipline.** DRC has one authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror and direct SitRep PDF-grid fallbacks. **This run the mirror stops at 10-06, so the anchor and the previous day are PDF-only** — the reverse of last run, and a material provenance downgrade (§4.6). **No WHO-weekly aggregate is used**; every weekly/8-day number below is a difference of the same daily cumulative column, so no daily/weekly mixing occurs.

**Non-repo inputs, declared.** Two, both qualitative, both population-health level, both flagged where used: (i) a **mean generation interval of ~14 days** for Ebola virus disease, used only to convert a growth rate into an Rt proxy (§4.3, with sensitivity to 12 and 16 days); (ii) the population-health fact that the licensed Ebola vaccine and monoclonals are **Zaire-species-specific and so do not cover Bundibugyo virus**, used only to argue that control must rest on non-pharmaceutical measures and therefore has a characteristically long tail (§4.7). No operational, clinical, laboratory or protocol detail is used or reproduced anywhere in this document.

---

## 2. Frame — anchor, horizons, calendar

**Anchor.** The latest date on or before the 2026-10-13 cutoff on which the DRC series reports a cumulative confirmed case or death count is **2026-10-10**. (10-11 and 10-12 have no rows; 10-07 and 10-08 have rows but blank cases/deaths.)

> **anchor_date = 2026-10-10; anchor = 8978 cumulative confirmed cases and 4336 cumulative confirmed deaths.**

Both figures come from the INSP SitRep n°149 grid fallback (`insp_fallback.date` = 2026-10-10, `values` 8978 / 4336) and are reproduced exactly in the final row of the combined CSV.

**Right-truncation: 3 days** (10-10 → 10-13), one day better than last run's 4.

**Calendar verification from in-repo data.** `dashboard_as_of_text` = "Tuesday, 28 July 2026" and `dashboard_updated_relative` = "Updated 77 days ago". 2026-07-28 + 77 = **2026-10-13**, and 77 = 11 × 7, so the in-repo evidence independently confirms **2026-10-13 is a Tuesday**. Hence 2026-10-10 is a **Saturday** and 2026-10-09 a **Friday**. The first four Sundays strictly after 2026-10-13 are therefore **2026-10-18 / 10-25 / 11-01 / 11-08** — matching the runtime contract. (2026-10-11 is a Sunday but falls before the forecast date and is excluded; it was last run's +1.)

| Horizon | horizon_date | days_from_anchor (from 2026-10-10) |
|---|---|---|
| +1 | 2026-10-18 | **8** |
| +2 | 2026-10-25 | **15** |
| +3 | 2026-11-01 | **22** |
| +4 | 2026-11-08 | **29** |

Each horizon is a **point-in-time snapshot**: the regime at `horizon_date` versus the anchor trajectory, not "emerged by then". Non-monotonic probability paths across +1→+4 are therefore permitted; `plateau` on cases is deliberately flat (0.38/0.39/0.39/0.39) and deaths' `reacceleration` is flat-then-easing.

---

## 3. Scoring the prior (2026-10-06_v2; its +1 = 2026-10-11)

The series runs to 10-10, one day short of the prior's +1 horizon date. I score against the completed Fri–Fri week ending **2026-10-09** (the unit the prior's +1 bands were written in — trailing-7/day) and cross-check with the 8-day block to the anchor.

| Regime | Prior band at +1 (trailing-7/day, cases) | Prior prob. | Realised at 10-09 / 10-10? |
|---|---|---|---|
| `continued_trend` (shallow decline persists) | 50 – 61 | **0.41 (modal)** | **No.** 67.43/day (Fri week); 67.00/day (8-day) |
| `plateau` | 61 – 76 | 0.37 | **YES.** 67.43/day, mid-band |
| `peak_decline` | < 50 | 0.13 | No |
| `reacceleration` | > 76 | 0.09 | No — 8.6/day short |

Deaths: prior bands `peak_decline` < 24.9 / `continued_trend` 24.9–30.6 / `plateau` 30.6–39 / `reacceleration` > 39. Realised **33.57/day** (Fri week 10-02→10-09) and **32.00/day** (8-day to 10-10). **`plateau`, which the prior held at 0.39 (joint-modal with `continued_trend` at 0.39).**

**Verdict.** The prior put **0.37 / 0.39** on the outcome that realised and **0.41 / 0.39** on the ones that did not. `any_substantial_change` at 0.59 / 0.61 was, in hindsight, about right or slightly low — the realised outcome *was* a substantial change relative to the declining anchor. **This is the third consecutive round in which my modal `continued_trend` cell failed, but the first in which the realised cell was within 0.04 of modal.** The structural correction applied last run (wider distributions, lower modal mass, ≥3-week estimation windows) worked; I keep it and extend it.

**Pre-committed triggers, resolved:**

- **#1 — "The complete Fri–Fri week 10-02 → 10-09 against the 64.71/day block. 58–70/day ⇒ a confirmed shelf ⇒ move ~0.06 from `continued_trend` into `plateau` and consider relabelling the anchor to `plateau`." FIRED: 67.43/day**, squarely inside the shelf band. Acted on: `continued_trend` cut and the **anchor relabelled** (§4.8).
- **#2 — "If 10-04 → 10-06 print near 49–55 again, weekday wobble; if near 65–75, the level has shifted up." PARTIALLY FIRED toward "level shifted up":** Mon 10-05 = **62**, Tue 10-06 = **63**, against Mon/Tue of 55/53 (rebound week) and 40/47 (trough week). The trough-level Sun/Mon/Tue prints did not return. 10-04 is not separately available (merged with 10-03 into 161).
- **#3 — "`national_suspected_cases_in_isolation` … If it turns up alongside confirmations, the rebound is an effort/throughput effect ⇒ raise `plateau` instead." FIRED decisively:** 822.4 → **953.3/day (+15.9 %)**, reversing a two-week monotone fall. Acted on: `plateau` is the modal or near-modal cell at every horizon and `reacceleration` is held well below what pure momentum would imply.
- **#4 — Yield triggers (fall below ~0.065 ⇒ decline resumed; climb above ~0.090 ⇒ genuine intensification).** **Neither fired: 0.0703.** But the *direction* (down 10.7 % on a 15.9 % larger stock) is the effort reading.
- **#5 — "Pool growth above ~+0.7 %/day ⇒ deaths pinned up mechanically ⇒ raise death `plateau`." FIRED: +0.77 %/day** (2149 → 2286). Acted on: death `plateau` rises to 0.38 by +4 and death `peak_decline` is held below the 4-week drift implied by momentum.
- **#6 — "CFR holding near 48 % ⇒ proportional movement undistorted." HELD: 48.296 %** at 10-10 vs 48.330 % at 10-02 (−0.004 pt/day). No death backfill in flight.
- **#7 — "Recoveries … a fall below ~20/day alongside anything else would revive the common-reporting-driver hypothesis." FIRED: 17.88/day**, down 30 % from 25.71. §4.5(c) argues this is most likely the **lagged echo of the genuine mid-September trough** (~15-day lag), not a reporting failure — which cuts the other way and supports the trough having been real.
- **#8 — "A second consecutive positive block ratio on both metrics would complete a three-block non-declining run and force a relabel." FIRED on both metrics** (cases +0.0411, deaths +0.0302 on the Fri grid). **Relabel executed.**
- **#9 — "Whether the mirror revises 09-30 or 10-01." It did not:** 8300 and 8376 are unchanged, and `outdated_INSP_reports.csv` gained no new entry. The flagged risk did not materialise.
- **#10 — "`…under_investigation` resumes." It did not** (still 13393, 2026-08-04, now 67 days stale). The backlog-release channel remains unmonitorable.
- **#11 — Sundays.** Not evaluable: 10-04 exists only inside the 10-03+10-04 pair sum (161 cases / 68 deaths).

**What I changed as a result.**

1. **The anchor regime is relabelled** from "shallow, weakly-established decline (r = −0.013)" to **"near-flat shelf with a mild upward tilt (r = +0.002 cases, +0.004 deaths)"** — the relabel my own §3.1 rule required once three consecutive non-declining blocks printed with the yield/effort corroborator pointing the same way.
2. **I switched the primary block grid from 7-day Fri-to-Fri to 8-day anchored on 2026-10-10**, because 2026-10-03 has no row and a Sat-to-Sat 7-day grid cannot be split there. The 8-day grid uses only differences of cumulative values at dates that exist, needs no imputation, and yields a markedly cleaner picture (§4.2). I report the Fri grid alongside it and show the conclusions do not depend on the choice. Weekday-composition bias from the 8-day grid is quantified and removed in §4.2; the drift survives.
3. **I estimate the anchor rate from ten estimators per metric and take the median**, rather than four — because the estimators now disagree *systematically by window*, and I want that disagreement visible rather than hidden inside a choice.
4. **I did not swing to `reacceleration`.** Momentum alone would justify 0.20+; the effort/yield evidence says most of the rise is ascertainment. `reacceleration` goes 0.09→**0.11** at +1 and 0.15→**0.13** at +4 on cases, i.e. up at the short end and *down* at the long end relative to the prior.
5. **`peak_decline` rises** (cases 0.13/0.15/0.17/0.18 → **0.13/0.14/0.16/0.18**, essentially held; deaths **0.15/0.15/0.17/0.19**, up) because month-five fundamentals, susceptible depletion and a visibly expanded case-finding effort are the main remaining downward forces, and they need time to show.

---

## 4. Dynamics read, with arithmetic

All numbers are differences of cumulative columns in `data/processed/DRC_numerical_data_daily.csv`.

### 4.1 Daily increments, 2026-09-26 → 2026-10-10

Weekday assignment follows §2 (2026-10-13 is a Tuesday ⇒ 10-10 Sat, 10-09 Fri, 09-26 Sat).

**Confirmed cases** (8067 on 09-26 → 8978 on 10-10, Σ = 911 over 14 days):

| Sat 09-26 | Sun 09-27 | Mon 09-28 | Tue 09-29 | Wed 09-30 | Thu 10-01 | Fri 10-02 |
|---|---|---|---|---|---|---|
| 78 | 49 | 55 | 53 | 76 | 76 | 66 |

| Sat 10-03 + Sun 10-04 | Mon 10-05 | Tue 10-06 | Wed 10-07 + Thu 10-08 + Fri 10-09 | Sat 10-10 |
|---|---|---|---|---|
| **161** (2 days, 80.5/day) | **62** | **63** | **186** (3 days, 62.0/day) | **64** |

Check: 78+49+55+53+76+76+66 = 453; 161+62+63+186+64 = 536; 453 + 536 = 989. Hmm — that spans 09-26…10-10 = 15 days from 7989 (09-25): 8978 − 7989 = 989 ✓. Over the 14 days 09-27…10-10: 989 − 78 = 911 = 8978 − 8067 ✓

**Confirmed deaths** (3901 → 4336, Σ = 435 over 14 days): 49 | 23, 30, 28, 36, 24, 38 | **68** (2 d), **30**, **27**, **110** (3 d), **21**.
Check: 23+30+28+36+24+38 = 179; 68+30+27+110+21 = 256; 179 + 256 = 435 = 4336 − 3901 ✓

**Dump check: negative, on both metrics.** Largest resolvable single-day case increment in the new window is **64** (10-10); the two unresolvable multi-day sums average **80.5/day** and **62.0/day**, both inside the normal daily band (the series has printed 99, 94, 87 and 78 as ordinary days). Largest death increment **38** (10-02); the 3-day sum of 110 averages 36.7/day. The two documented catch-up dumps were **+369 cases / +236 deaths (2026-07-22)** and **+172 cases (2026-08-09)**. Nothing here is of that order, and no suppressed near-zero day appears. **This is not a reconciliation event.**

**Weekday read.** The prior's three-week weekday means (09-06 → 09-26, mean 69.67/day) were Sun 67.0, Mon 66.0, Tue 64.0, Wed 80.0, Thu 67.3, Fri 69.0, Sat 74.3. The two resolvable new weekdays sit almost exactly on baseline: **Mon 10-05 = 62 (−6 %)** and **Tue 10-06 = 63 (−2 %)**, against Mon/Tue of 55/53 a week earlier (−17 %) and 40/47 two weeks earlier (−39 %/−27 %). Sat 10-10 = 64 (−14 % on a Sat baseline of 74.3). **The weekdays that defined the mid-September trough — Sun, Mon, Tue — have climbed back to within a few percent of their pre-trough baseline. That, not the Wed–Fri prints, is where the recovery lives this week.**

### 4.2 Non-overlapping 8-day blocks — the artefact-free spine this run

**Why 8-day.** `2026-10-03` has no row, so a 7-day Sat-to-Sat grid anchored on 10-10 cannot be split (the 09-26→10-10 fortnight totals 911 cases but the Sat-10-03 cut point does not exist, leaving the two halves indeterminate anywhere between 53.6 and 76.6/day). An 8-day grid anchored on 10-10 uses only cut dates that exist (10-10, 10-02, 09-24, 09-16, 09-08, 08-31, 08-23, 08-15, 08-07) and needs no imputation.

**Confirmed cases**, cumulative endpoints 4294 (08-07), 4945 (08-15), 5584 (08-23), 6186 (08-31), 6843 (09-08), 7475 (09-16), 7946 (09-24), 8442 (10-02), 8978 (10-10):

| Block | Arithmetic | per day |
|---|---|---|
| B8 08-08 → 08-15 | 4945 − 4294 = 651 | 81.38 |
| B7 08-16 → 08-23 | 5584 − 4945 = 639 | 79.88 |
| B6 08-24 → 08-31 | 6186 − 5584 = 602 | 75.25 |
| B5 09-01 → 09-08 | 6843 − 6186 = 657 | 82.13 |
| B4 09-09 → 09-16 | 7475 − 6843 = 632 | 79.00 |
| **B3 09-17 → 09-24** | **7946 − 7475 = 471** | **58.88 ← the step down** |
| **B2 09-25 → 10-02** | **8442 − 7946 = 496** | **62.00 ← +5.3 %** |
| **B1 10-03 → 10-10** | **8978 − 8442 = 536** | **67.00 ← +8.1 %, the anchor block** |

**Confirmed deaths**, endpoints 1960, 2325, 2680, 3007, 3310, 3605, 3833, 4080, 4336:

| Block | Arithmetic | per day |
|---|---|---|
| D8 | 2325 − 1960 = 365 | 45.63 |
| D7 | 2680 − 2325 = 355 | 44.38 |
| D6 | 3007 − 2680 = 327 | 40.88 |
| D5 | 3310 − 3007 = 303 | 37.88 |
| D4 | 3605 − 3310 = 295 | 36.88 |
| **D3** | **3833 − 3605 = 228** | **28.50** |
| **D2** | **4080 − 3833 = 247** | **30.88 ← +8.3 %** |
| **D1** | **4336 − 4080 = 256** | **32.00 ← +3.6 %, the anchor block** |

> **This is a far cleaner shape than the 7-day Fri grid produced last run.** August–mid-September was a plateau wobbling between 75 and 82/day on cases, with deaths on a slow regular glide 45.6 → 36.9. Then **one single block stepped down ~25 % on both metrics**, and the three blocks since have gone **up, twice, on both metrics**. There is no compounding decline anywhere in the last 24 days.

**Cross-check on the 7-day Fri grid** (endpoints 6522, 7113, 7614, 7989, 8442, 8914; deaths 3134, 3437, 3676, 3852, 4080, 4315):
cases **84.43 → 71.57 → 53.57 → 64.71 → 67.43**; deaths **43.29 → 34.14 → 25.14 → 32.57 → 33.57**. Same story, noisier: two consecutive positive week-ratios on both metrics (cases ln(453/375) = +0.1889 then ln(472/453) = **+0.0411**; deaths ln(228/176) = +0.2588 then ln(235/228) = **+0.0302**).

**Cross-check on 14-day Sat blocks** (no imputation needed at this resolution): cases **78.29 → 82.79 → 61.93 → 65.07**; deaths **41.86 → 40.29 → 30.43 → 31.07**. The last fortnight is **+5.1 % on cases and +2.1 % on deaths** versus the fortnight before it. Three grids, one conclusion.

**Weekday-composition bias in the 8-day grid, quantified and removed.** An 8-day block contains each weekday once plus one weekday twice; the doubled weekday rotates backwards by one per block. B1 doubles **Sat** (+4.6/day above the 69.67 baseline ⇒ +0.58/day ≈ +0.9 %), B2 doubles **Fri** (−0.67 ⇒ −0.08/day ≈ −0.1 %), B3 doubles **Thu** (−2.4 ⇒ −0.30/day ≈ −0.5 %), B4 doubles **Wed** (+10.3 ⇒ +1.29/day ≈ +1.6 %). De-biased: B1 66.42, B2 62.08, B3 59.18, B4 77.71. Re-fitting B3 → B1: ln(66.42/59.18)/16 = ln(1.122339)/16 = 0.115397/16 = **+0.00721/day**, versus +0.00808/day raw. **The drift is 11 % smaller after de-biasing but does not change sign or magnitude class.**

**The noise yardstick.** Plateau-era 8-day block log-ratios (B8→B4): −0.01861, −0.05963, +0.08743, −0.03879. Mean = −0.02959/4 = −0.00740. Deviations −0.01121, −0.05223, +0.09483, −0.03139; Σd² = 0.000126 + 0.002728 + 0.008993 + 0.000986 = 0.012833; **SD = √(0.012833/3) = 0.0654 per block-ratio**.
The same computation on the 7-day Fri plateau-era blocks (90.57, 87.86, 69.57, 82.43, 84.43) gives ratios −0.03038, −0.23339, +0.16958, +0.02397; mean −0.01755; Σd² = 0.000166 + 0.046608 + 0.035021 + 0.001724 = 0.083519; **SD = 0.1668**. The 7-day grid is 2.5× noisier purely because it happens to cut the 08-21→08-28 dip in half. **I adopt a single-period log-level SD of σ_L = 0.10**, between 0.0654/√2 = 0.046 and 0.1668/√2 = 0.118 and deliberately on the conservative side, given three rounds of modal-cell failure.

Against that yardstick, the two post-step rises sum to ln(67.00/58.88) = **+0.1293** over two block-steps, i.e. **z = 0.1293 / (0.0654 × √2) = 1.40**. **Suggestive, not significant — two rises in a row of this size happen by chance about once in six such pairs.** That is the single most important caveat on the relabel, and it is why `plateau` rather than `reacceleration` carries the mass.

**Anchor-rate estimation — ten estimators per metric, median adopted.**

*Cases:*

| # | Estimator (window) | Arithmetic | r /day |
|---|---|---|---|
| 1 | 4-wk sum vs prior 4-wk sum (56 d) | ln(1778/2255)/28 = ln(0.788470)/28 = −0.237661/28 | **−0.00849** |
| 2 | Fri 5-block log-linear fit (35 d) | slope −0.055038/wk | **−0.00786** |
| 3 | 4 × 8-day block fit (32 d), t = 0…3, Σ(t−t̄)² = 5; Σ(t−t̄)·ln y = −0.221273 | −0.044255 per 8 d | **−0.00553** |
| 4 | B1 vs B4 endpoint (32 d) | ln(536/632)/32 = ln(0.848101)/32 = −0.164763/32 | **−0.00515** |
| 5 | Fri 4-block fit (28 d); Σ(t−t̄)·ln y = +0.005064 | +0.001013/wk | **+0.00014** |
| 6 | Fri 2-wk vs prior 2-wk (28 d) | ln(925/876)/14 = ln(1.055936)/14 = 0.054425/14 | **+0.00389** |
| 7 | 3 × 8-day block fit (24 d); Σ(t−t̄)·ln y = +0.129277 | +0.064639 per 8 d | **+0.00807** |
| 8 | B1 vs B3 endpoint (16 d) | ln(536/471)/16 = ln(1.138004)/16 = 0.129265/16 | **+0.00808** |
| 9 | B1 vs B2 endpoint (8 d) | ln(536/496)/8 = ln(1.080645)/8 = 0.077580/8 | **+0.00970** |
| 10 | Fri 3-block fit (21 d); Σ(t−t̄)·ln y = +0.230068 | +0.115034/wk | **+0.01643** |

Sorted: −0.00849, −0.00786, −0.00553, −0.00515, **+0.00014, +0.00389**, +0.00807, +0.00808, +0.00970, +0.01643.
> **Adopted anchor rate, cases: r = +0.0020/day** (median = (0.00014 + 0.00389)/2 = +0.00202). Defensible range **−0.0085 to +0.0164**.

*Deaths* (same ten constructions): −0.01034 (4-wk vs 4-wk: ln(861/1150)/28 = ln(0.748696)/28 = −0.289423/28), −0.00794 (Fri 5-block, slope −0.055547/wk), −0.00443 (D1 vs D4: ln(256/295)/32 = −0.141781/32), −0.00432 (4 × 8-day fit, Σ = −0.172676, −0.034535 per 8 d), **+0.00298** (Fri 4-block, Σ = +0.104080, +0.020816/wk), **+0.00447** (D1 vs D2: ln(256/247)/8 = 0.035789/8), +0.00724 (D1 vs D3: ln(256/228)/16 = 0.115814/16), +0.00724 (3 × 8-day fit, Σ = +0.115831, +0.057916 per 8 d), +0.00782 (Fri 2-wk vs 2-wk: ln(463/415)/14 = 0.109453/14), +0.02065 (Fri 3-block, Σ = +0.289083, +0.144542/wk).
> **Adopted anchor rate, deaths: r = +0.0037/day** (median = (0.00298 + 0.00447)/2). Defensible range **−0.0103 to +0.0207**.

**The structural fact behind the whole forecast: the estimators split by window, not at random.** Every estimator whose window begins at or after the mid-September step is **+0.007 to +0.021/day**; every estimator whose window spans the step is **−0.004 to −0.010/day**. There is no estimator anywhere between −0.004 and 0 except the two 4-week fits that straddle it. The step is a past event; the present dynamic is flat-to-mildly-up.

### 4.3 Growth rates, doubling/halving, Rt proxy

I convert r to an Rt proxy with the exponential approximation **Rt ≈ exp(r · Tg)**, taking **Tg = 14 days** as the mean generation interval for Ebola virus disease. This is general epidemiological knowledge, **not** an in-repo figure, and is the single most load-bearing external assumption here, so the sensitivity band is given. Because the adopted r is now close to zero, the Tg assumption barely matters: it cannot manufacture either conclusion.

| Metric / window | r /day | Doubling / halving | Rt (Tg = 14) | (Tg = 12 / 16) |
|---|---|---|---|---|
| Cases, 8-day (B1 vs B2) | **+0.00970** | doubling 71.5 d | **1.145** | 1.123 / 1.166 |
| Cases, 16-day (B1 vs B3) | **+0.00808** | doubling 85.8 d | **1.120** | 1.102 / 1.138 |
| Cases, 24-day (3-block fit) | **+0.00807** | doubling 85.9 d | **1.120** | 1.102 / 1.138 |
| Cases, 32-day (B1 vs B4) | **−0.00515** | halving 134.6 d | **0.930** | 0.940 / 0.921 |
| Cases, 56-day | **−0.00849** | halving 81.6 d | **0.888** | 0.903 / 0.873 |
| **Cases, adopted anchor** | **+0.0020** | doubling 344 d | **1.029** | 1.024 / 1.033 |
| Deaths, 8-day (D1 vs D2) | **+0.00447** | doubling 155 d | **1.065** | 1.055 / 1.074 |
| Deaths, 16-day (D1 vs D3) | **+0.00724** | doubling 95.7 d | **1.107** | 1.091 / 1.123 |
| Deaths, 32-day (D1 vs D4) | **−0.00443** | halving 156 d | **0.940** | 0.948 / 0.931 |
| Deaths, 56-day | **−0.01034** | halving 67.0 d | **0.865** | 0.883 / 0.848 |
| **Deaths, adopted anchor** | **+0.0037** | doubling 187 d | **1.054** | 1.045 / 1.061 |

**Rt has crossed 1.** Last run the adopted Rt proxy was 0.83 (cases) / 0.82 (deaths) and every window at every length ≥2 weeks was sub-1. This run the adopted proxies are **1.03 and 1.05**, with the short windows at 1.12–1.15 and only the ≥32-day windows still sub-1 (0.86–0.94). The honest reading is **Rt ≈ 1, indistinguishable from unity in either direction** — which is exactly the condition under which a plateau, not a trend, is the modal forecast.

### 4.4 Trajectory, and the case-to-death lag

Non-overlapping 8-day block means, cases: 81.4, 79.9, 75.3, 82.1, 79.0, **58.9, 62.0, 67.0**. Deaths: 45.6, 44.4, 40.9, 37.9, 36.9, **28.5, 30.9, 32.0**.

**Case-to-death lag.** Both series bottom in the **same block** (B3 / D3, 09-17 → 09-24) and rise together in the two blocks since. On the 7-day Fri grid both bottomed on the same date (09-25) last run. **Measured lag ≈ 0 days**, unchanged, and consistent with an apparent CFR near 48 %, where a large share of confirmations occur close to death. **Consequence: the death series carries essentially no independent forward information about transmission.** It is treated as a correlated, noisier replicate with its own level, its own artefact channels and the committed-death-pool floor (§4.5(f)), not as a leading or lagging indicator; its probabilities are set from its own series.

One asymmetry worth noting: the death rebound is **decelerating** (+8.3 % then +3.6 %) while the case rebound is **accelerating** (+5.3 % then +8.1 %). At a zero lag these should move together, so this is most likely noise (both steps are well inside the 0.065 block-ratio SD), but it is the reason the death anchor rate (+0.0037) now sits above the case anchor rate (+0.0020) on the median while the *latest* death step is the smaller of the two.

### 4.5 Corroborating series — the artefact battery

**(a) Report-number continuity — passes.** The metadata names n°141 (10-01/10-02), n°143 (10-04), n°144 (10-05), n°145 (10-06), n°146 (10-07), n°147 (10-08), n°148 (10-09), n°149 (10-10). **No report number is missing across the anchor fortnight** (n°142 corresponds to 10-03, the one date with no row — i.e. a value-extraction gap, not a missing report). The 2026-08-11 false turn was falsified by reporting gaps; the numbering here is continuous.

**(b) Revision check — passes.** Every case and death value the prior recorded for 09-26 → 10-02 is unchanged (8067/3901, 8116/3924, 8171/3954, 8224/3982, 8300/4018, 8376/4042, 8442/4080). In particular **the two 76-prints (09-30, 10-01) that the prior flagged as the most likely place for the anchor to move were not revised**, and `outdated_INSP_reports.csv` gained no new entry. The prior's largest flagged provenance risk did not materialise. **A new one replaces it (§4.6): the anchor itself is now PDF-only.**

**(c) Recoveries — down sharply, and I read it as the echo of a real trough.** Recovered endpoints 1611 (09-08), 1798 (09-16), 2001 (09-24), 2213 (10-02), 2356 (10-10), on the same 8-day grid:

| Block | Arithmetic | per day |
|---|---|---|
| 09-09 → 09-16 | 1798 − 1611 = 187 | 23.38 |
| 09-17 → 09-24 | 2001 − 1798 = 203 | 25.38 |
| 09-25 → 10-02 | 2213 − 2001 = 212 | 26.50 |
| **10-03 → 10-10** | **2356 − 2213 = 143** | **17.88 ← −32.5 %** |

Recoveries were flat at 23–27/day for three blocks and then fell by a third. Two readings. (i) **Lagged echo:** recoveries reflect confirmations roughly 2–3 weeks earlier; the confirmation trough was B3 (09-17 → 09-24), and the recovery trough is B1 (10-03 → 10-10) — a lag of about **15 days**, squarely in that range. Under this reading the fall is *confirmation* that the mid-September dip was a real fall in incidence rather than a reporting artefact, and recoveries should rebound toward 23–27/day over the next fortnight as the 62–67/day blocks work through. (ii) **Reporting slowdown in the `recovered` column**, which would also depress the pool denominator. I favour (i) — the timing is too good, and the `recovered` column is mirror-sourced through 10-06 and parser-sourced thereafter with no sign of the "4"/"2" pathology (2292, 2320, 2338, 2356 are a smooth monotone run). But (ii) cannot be excluded in-repo, and it is carried as a named uncertainty (§7).

**(d) Yield per suspect-in-isolation — the decisive test, and it points to effort, not transmission.** 7-day means of `national_suspected_cases_in_isolation`:

| Week | Daily values | Mean stock | Confirmations/day | Yield |
|---|---|---|---|---|
| 09-12 → 09-18 | 923, 905, 938, 930, 905, 930, 909 (Σ 6440) | **920.0** | 71.57 | **0.0778** |
| 09-19 → 09-25 | 886, 821, 839, 885, 893, 848, 828 (Σ 6000) | **857.1** | 53.57 | **0.0625** |
| 09-26 → 10-02 | 773, 817, 759, 851, 842, 869, 846 (Σ 5757) | **822.4** | 64.71 | **0.0787** |
| **10-04 → 10-10** | **896, 890, 1066, 980, 950, 946, 945 (Σ 6673)** | **953.3** | **67.00 (B1)** | **0.0703** |

> **The stock reversed a two-week monotone fall and jumped +15.9 % (822.4 → 953.3), while the yield fell 10.7 % (0.0787 → 0.0703). More suspects in the net, proportionally fewer confirmations out of it.** That is the signature of an **expanded case-finding effort**, not of intensifying transmission. Under genuine reacceleration you expect the stock *and* the yield to rise together, or the yield to rise on a flat stock. Neither happened.
>
> Sensitivity: the 10-06 value of **1066** is a one-day spike (+20 % on the previous day's 890, +9 % on the next day's 980) and may be a reporting blip. Excluding it, the mean is **934.5** and the yield **0.0717** — still a +13.6 % stock jump and a −8.9 % yield fall. **The conclusion does not depend on that one value.**
>
> This is the **single strongest argument for `plateau` over `reacceleration`** in this run, and it is why `reacceleration` is held at 0.11–0.13 on cases when raw momentum (two consecutive rises, Rt proxy 1.12 on short windows) would justify 0.20 or more.

**(e) Apparent CFR — passes; no backfill in either direction.** 3605/7475 = **48.227 %** (09-16) → 3833/7946 = **48.226 %** (09-24) → 4080/8442 = **48.330 %** (10-02) → 4336/8978 = **48.296 %** (10-10). Net over the last 8 days: **−0.034 pt = −0.0043 pt/day**, against **+0.127 pt/day** during the documented mid-August backfill wave. Cases and deaths are moving in near-exact proportion, so neither series is being distorted relative to the other and both can be read at face value.

**(f) The unresolved pool — the pre-committed death indicator, now firmly up.** Pool = confirmed cases − confirmed deaths − recovered:

| Date | Arithmetic | Pool |
|---|---|---|
| 09-16 | 7475 − 3605 − 1798 | 2072 |
| 09-24 | 7946 − 3833 − 2001 | 2112 |
| 10-02 | 8442 − 4080 − 2213 | 2149 |
| **10-10** | **8978 − 4336 − 2356** | **2286 ← series high** |

ln(2286/2149)/8 = 0.061800/8 = **+0.00773/day (+0.77 %/day)**, up from ln(2149/2112)/8 = 0.017367/8 = +0.00217/day (+0.22 %/day) in the preceding block. **The prior's +0.7 %/day trigger fired.**
Resolution vs incidence over 10-03 → 10-10: deaths +256, recoveries +143 ⇒ **399 resolutions = 49.88/day** against incidence **67.00/day** ⇒ **74.4 %**, down from 92.5 % in the preceding 8 days. Implied mean residence = 2286/49.88 = **45.8 days** (was 36.9).
At the 48.30 % apparent CFR the pool commits roughly 0.4830 × 2286 ≈ **1,104 further deaths**. For scale, a death curve running from 32.00/day flat for 29 days delivers **928 deaths**, and one declining at r = −0.0114/day delivers 32.00 × (1 − e^(−0.3306))/0.0114 = 32.00 × 24.69 ≈ **790**. Both sit inside the committed 1,104. **The pool is a firm floor under deaths, not a prohibition on a death decline** — the same conclusion as last run, now with a larger floor. It is also a mild *upward* mechanical pressure, since resolution is running at only three-quarters of incidence.

**(g) Investigation volume — still dark.** `national_suspected_cases_under_investigation` frozen at **13393 (2026-08-04)**, now **67 days stale**; the last value anywhere is 14673 (08-05). A ~14,700-deep backlog of investigations remains nominally available for conversion into confirmations — a live `reacceleration` artefact channel I cannot monitor. `national_cumulative_suspected_cases` (frozen 08-04) and `national_cumulative_suspected_deaths` (stale 2026-07-11) remain unusable.

### 4.6 Data-quality state this run

**Resolved / did not materialise:**
1. **No new supersession.** `outdated_INSP_reports.csv` is unchanged at five entries. The prior's indicator #9 risk (a revision to 09-30 or 10-01) did not occur.
2. **No case or death value in 09-26 → 10-02 was revised** (§4.5(b)).

**New this run, and material:**
3. **The anchor is PDF-only.** The GitHub mirror `latest_date` is **2026-10-06**; 10-07 → 10-10 come from SitRep grid fallbacks n°146–149. **The anchor values 8978 / 4336 (10-10) and 8914 / 4315 (10-09) have no independent mirror confirmation.** Plausibility checks pass — report numbers gapless, CFR unchanged at 48.30 %, increments in-family (+186 over 3 days, then +64) — but this is where the series is now most likely to move, exactly reversing last run's provenance position.
4. **A systematic parser failure on the new SitRep layout.** The metadata records cases = **"4"** and deaths = **"2"** for **10-01, 10-04, 10-05, 10-06, 10-07 and 10-08**. For 10-01 and 10-04 → 10-06 the mirror overrode it (`github_parser_conflicts`, `resolution: github_retained`). For **10-07 and 10-08 there was no mirror value, so cases and deaths are blank in the combined CSV.** The parser recovered on 10-09 and 10-10. Net effect on this forecast: the 10-06 → 10-09 case and death totals exist only as a **3-day sum (+186 / +110)**, which is fine for block arithmetic and fatal for daily structure.
5. **2026-10-03 has no row at all** (no `insp_gap_fallback`, no mirror value; report n°142 is unaccounted for in the metadata). 10-03 and 10-04 therefore exist only as a **2-day sum (+161 cases / +68 deaths)**. This is why the 8-day grid replaced the 7-day grid (§4.2).
6. **Three of the last eight days have no individual case/death value** (10-03, 10-07, 10-08). All cumulative-difference arithmetic above is unaffected; all *daily* and weekday-level inference over the anchor week is.
7. **The isolation value 1066 on 10-06** is a one-day spike of uncertain status; sensitivity shown in §4.5(d).

Carried forward unchanged: 2026-08-06 corrupt as originally parsed (mirror value 4120 used); 2026-08-05 carries only investigations = 14673; 08-08 and 08-25 are documented parser-preferred overrides; 08-12/08-13/08-14 had deaths in the recovered slot and the CSV carries repaired values; the **2026-07-22 dump** (+369 / +236) is excess-adjusted (−276 / −191) in any window that spans it — **none used here does** (the longest window starts 08-08).

### 4.7 Confounder assessment — what is the curve actually doing?

**Evidence that incidence is flat or gently rising (the relabel case):**
1. **Three consecutive non-declining 8-day blocks on both metrics**: cases 58.9 → 62.0 → 67.0, deaths 28.5 → 30.9 → 32.0. The prior's own §3.1 relabel rule (three consecutive same-sign blocks + corroboration) is satisfied.
2. **Every estimator with a window starting at or after the step is positive** (+0.007 to +0.021/day), and the two cross-check grids agree: Fri 7-day blocks up twice, 14-day Sat blocks up +5.1 % (cases) / +2.1 % (deaths).
3. **Rt proxy ≈ 1.03–1.05** at the adopted rate, 1.12–1.15 on 8–24 day windows. Not sub-1 anywhere short of 32 days.
4. **The trough-defining weekdays have recovered**: Mon 40 → 55 → **62**, Tue 47 → 53 → **63**, now within 2–6 % of their pre-trough three-week baseline.
5. **The unresolved pool is at a series high (2,286) and growing at +0.77 %/day**, with resolution at only **74.4 %** of incidence and implied residence up to 45.8 days. The epidemic is being fed materially faster than it drains.
6. **Response effort has visibly expanded** (isolation stock +15.9 % to 953.3/day) without a matching confirmation increase — which, read as a *level* statement, means there is more suspected disease in the system than a week ago.

**Evidence that the rise is ascertainment, noise, or both (the "don't call reacceleration" case):**
7. **The yield test went the wrong way for intensification**: 0.0787 → 0.0703 (−10.7 %) on a 15.9 % larger stock (robust to excluding the 10-06 spike). This is the effort signature.
8. **The two post-step rises are only z = 1.40 jointly** against the measured 8-day block-ratio SD of 0.0654. Two same-direction rises of this size occur by chance roughly once in six pairs.
9. **A direct in-series precedent for a dip-and-rebound with no regime change**: on the 7-day Fri grid, 08-21 → 08-28 printed 69.57/day (−21 %) and 08-28 → 09-04 rebounded to 82.43 (+18 %), entirely inside the August plateau.
10. **Recoveries fell 32.5 %**, which at a ~15-day lag is the echo of the genuine mid-September incidence trough — i.e. the trough was real, and what we are watching now is a recovery *from* a real dip, not necessarily growth above the pre-dip shelf. The current block (67.0/day) is still **15.7 % below the B4–B8 plateau mean of 79.53/day** (ln(67/79.53) = −0.1716; the plateau-era block SD is 0.0654, so **2.6 SD below**).
11. **Three of the last eight days have no individual case/death value, and the anchor two days are PDF-only** (§4.6). A right-edge that is this thinly sourced is the classic place for a spurious uptick.
12. **No onset-date curve, no geographic granularity, no tests-performed series, no positivity series, and no usable in-repo mobility signal inside the window** (§1). Extension into a fresh health zone is invisible in a national-only series until it prints; onset curves typically turn 1–2 weeks before reporting curves, so the reported curve may be lagging the truth in either direction.
13. **The 32- and 56-day windows remain negative on both metrics** (−0.005 to −0.010/day). On any view longer than a month the outbreak is still smaller than it was.

**Intervention effects supportable within the window.** There is **no in-repo series for any intervention** — no vaccination, treatment, bed-capacity, burial or contact-tracing counts appear anywhere under `data/processed/`. The only quantitative proxy for response effort is `national_suspected_cases_in_isolation`, and this week it says effort **expanded sharply (+15.9 %)** after two weeks of contraction. At the population-health level, the licensed Ebola vaccine and monoclonals are Zaire-species-specific and therefore do not cover Bundibugyo virus (declared non-repo qualitative input, §1), so **no pharmaceutical intervention effect is supported by the evidence within the forecast window**. Control must rest on non-pharmaceutical public-health measures — case-finding, isolation, contact tracing and safer burial practice — combined with susceptible depletion in the index zones. That matters for the *shape*: outbreaks brought down this way characteristically settle onto a long, lumpy tail of hard-to-reach chains rather than collapsing, and they produce exactly the kind of multi-week shelf-with-wobbles the series is now showing. **This is the principal structural argument for the large `plateau` mass and for the modest `peak_decline` values at short horizons.**

**Resolution.** P(the mid-September step down from ~79/day to ~59/day was a genuine fall in transmission) ≈ **0.85**, unchanged and now independently supported by the lagged recovery trough. But **P(a decline is still running) has collapsed from ~0.50 last run to ~0.20**, and **P(genuine transmission intensification is now under way) is only ~0.25**, held down by the yield/effort evidence. The live reading is: **the outbreak has settled onto a shelf at roughly 62–70 confirmed cases and 30–34 confirmed deaths per day, about 16 % below its August plateau, and the last three weeks have been a partial recovery from an overshoot rather than either a resumed decline or a new epidemic wave.**

### 4.8 Framing — what "now" is, and what therefore counts as a change

> **Anchor regime (cases) = NEAR-FLAT SHELF WITH A MILD UPWARD TILT.** Anchor level **67.00/day** (8-day block 10-03 → 10-10; the Fri trailing-7 at 10-09 is 67.43, so the level is robust to grid choice — a true trailing-7 at 10-10 is not computable because 10-03 has no row). Blocks **79.0 → 58.9 → 62.0 → 67.0**; adopted r = **+0.0020/day** (defensible range −0.0085 to +0.0164); Rt proxy **1.03** (Tg = 14 d; 1.02–1.03 over Tg = 12–16); doubling 344 days, i.e. functionally flat; **2.6 SD below** the August plateau-block mean of 79.53/day; windows ≤24 days positive, windows ≥32 days negative.
>
> **Anchor regime (deaths) = NEAR-FLAT SHELF WITH A MILD UPWARD TILT.** Anchor level **32.00/day**; blocks **36.9 → 28.5 → 30.9 → 32.0**; adopted r = **+0.0037/day** (range −0.0103 to +0.0207); Rt-equiv **1.05**; doubling 187 days. Unresolved pool **2,286 and growing at +0.77 %/day**, committing ~1,104 further deaths, with resolution at 74.4 % of incidence. Measured case-to-death lag **0 days** (both series bottom in the same 8-day block).

Regimes are scored as the **net change in the 7–8-day mean of new confirmed cases (or deaths) from the anchor to the horizon endpoint**, expressed as an average daily rate r̄ = ln(y_horizon / y_anchor) / days_from_anchor.

**An explicit note on the `continued_trend` / `plateau` boundary, because the anchor is near-flat.** When the anchor regime is itself a shelf, these two cells are adjacent and partly degenerate: "the current regime persists" and "incidence has levelled off" describe nearly the same world. I split them at the **flat line**, r̄ = +0.001/day:

- `continued_trend` = **the shelf persists with its mild upward tilt intact** — the curve holds its level or keeps drifting gently up, short of a marked reacceleration.
- `plateau` = **the upward tilt is extinguished** — the curve levels off flat or eases back without breaking into a sustained decline. This is the "soft inflection" the brief describes: relative to an anchor that has been climbing for three weeks, a flat or gently easing endpoint *is* a change of dynamics.

**Their sum — P(no directional break) = 0.76 / 0.75 / 0.72 / 0.69 on cases and 0.70 / 0.70 / 0.69 / 0.67 on deaths — is far more robust than either cell alone, and is the quantity a reader should quote.** The boundary between them is 0.007/day away from the adopted anchor rate, which is well inside one block's reporting noise.

**Boundaries, set on levels (interpretable) with the r̄ equivalents shown.** Anchor levels L₀ = 67.0 (cases), 32.0 (deaths).

| Cases | `peak_decline` (level <) | `plateau` | `continued_trend` | `reacceleration` (level >) |
|---|---|---|---|---|
| **+1** 2026-10-18 (8 d) | **58** | 58 – 67.5 | 67.5 – 78 | **78** |
| **+2** 2026-10-25 (15 d) | **54** | 54 – 68 | 68 – 85 | **85** |
| **+3** 2026-11-01 (22 d) | **51** | 51 – 68.5 | 68.5 – 90 | **90** |
| **+4** 2026-11-08 (29 d) | **48** | 48 – 69 | 69 – 95 | **95** |

| Deaths | `peak_decline` (level <) | `plateau` | `continued_trend` | `reacceleration` (level >) |
|---|---|---|---|---|
| **+1** (8 d) | **28.0** | 28.0 – 32.3 | 32.3 – 37.5 | **37.5** |
| **+2** (15 d) | **26.0** | 26.0 – 32.5 | 32.5 – 40 | **40** |
| **+3** (22 d) | **24.5** | 24.5 – 32.7 | 32.7 – 43 | **43** |
| **+4** (29 d) | **23.0** | 23.0 – 32.9 | 32.9 – 46 | **46** |

**Rationale for the two outer thresholds.**
- `peak_decline` is set at **the mid-September trough block level and below, and falling** (cases 58.9/day, deaths 28.5/day) — i.e. the shelf must break through its own floor and keep going. r̄ equivalents: cases ln(58/67)/8 = −0.144216/8 = **−0.01803** (+1), ln(54/67)/15 = −0.197276/15 = **−0.01315** (+2), ln(51/67)/22 = −0.272859/22 = **−0.01240** (+3), ln(48/67)/29 = −0.333497/29 = **−0.01150** (+4). Deaths: ln(28/32)/8 = **−0.01669**, ln(26/32)/15 = **−0.01384**, ln(24.5/32)/22 = **−0.01214**, ln(23/32)/29 = **−0.01139**.
- `reacceleration` is set at **clearly above the August plateau band and still climbing** (cases 78 → 95/day against an August block mean of 79.5; deaths 37.5 → 46/day against an August block range of 36.9–45.6). r̄ equivalents: cases ln(78/67)/8 = 0.151966/8 = **+0.01900** at +1 — I round the operative threshold to **+0.020** — then ln(85/67)/15 = 0.237977/15 = **+0.01587** (→ +0.016), ln(90/67)/22 = 0.295154/22 = **+0.01342** (→ +0.014), ln(95/67)/29 = 0.349235/29 = **+0.01204** (→ +0.013). Deaths: ln(37.5/32)/8 = **+0.01983**, ln(40/32)/15 = **+0.01488**, ln(43/32)/22 = **+0.01343**, ln(46/32)/29 = **+0.01251**.
- The `plateau`/`continued_trend` boundary is r̄ = **+0.001/day** at every horizon ⇒ levels 67 × e^(0.008) = 67.5, 67 × e^(0.015) = 68.0, 67 × e^(0.022) = 68.5, 67 × e^(0.029) = 69.0 (cases) and 32.3, 32.5, 32.7, 32.9 (deaths).

### 4.9 Noise model and the resulting numbers

**Uncertainty decomposition.** The log-level at the horizon carries three independent sources: single-period observation noise σ_L, drift uncertainty σ_r × h, and a regime-innovation term σ_reg(h) for genuine changes not in the current drift.
- **σ_L = 0.10** (§4.2: between the 8-day estimate 0.046 and the 7-day estimate 0.118, conservative side).
- **σ_r = 0.010/day** (cases), **0.011/day** (deaths) — the adopted-rate ranges are −0.0085…+0.0164 and −0.0103…+0.0207, spans of 0.025 and 0.031, treated as ≈ ±1.3 SD.
- **σ_reg = 0.03 / 0.05 / 0.07 / 0.09** at +1…+4, rising with lead time.

Total log-level SD, then σ_r̄ = σ_total / h:

| h (days) | Cases σ_total | σ_r̄ | Deaths σ_total | σ_r̄ |
|---|---|---|---|---|
| 8 | √(0.0100 + 0.0064 + 0.0009) = √0.01730 = 0.1315 | **0.01644** | √(0.0121 + 0.00774 + 0.0009) = √0.02074 = 0.1440 | **0.01800** |
| 15 | √(0.0100 + 0.0225 + 0.0025) = √0.03500 = 0.1871 | **0.01247** | √(0.0121 + 0.02723 + 0.0025) = √0.04183 = 0.2045 | **0.01363** |
| 22 | √(0.0100 + 0.0484 + 0.0049) = √0.06330 = 0.2516 | **0.01144** | √(0.0121 + 0.05856 + 0.0049) = √0.07556 = 0.2749 | **0.01250** |
| 29 | √(0.0100 + 0.0841 + 0.0081) = √0.10220 = 0.3197 | **0.01102** | √(0.0121 + 0.10176 + 0.0081) = √0.12196 = 0.3492 | **0.01204** |

**Central rate μ.** The adopted anchor rate is +0.0020 (cases) / +0.0037 (deaths), but I do **not** project it forward unchanged, for three named reasons: (i) the two post-step rises are only z = 1.40 and the series has a documented dip-and-rebound precedent with no regime change; (ii) the yield/effort evidence says a material share of the rise is ascertainment, which is self-limiting once the expanded net saturates; (iii) month-five fundamentals — ~9,000 confirmed cases, susceptible depletion in the index zones, Rt proxy ≈ 1 — tilt the longer horizons down. I therefore shrink μ toward and slightly through zero with horizon:

**μ_cases = +0.001 / 0.000 / −0.001 / −0.002**; **μ_deaths = +0.002 / +0.001 / 0.000 / −0.001** (deaths held one notch higher by the pool floor and the 74.4 % resolution ratio).

**Baseline Normal calculation — cases.**

*+1 (h = 8, μ = +0.001, σ = 0.01644):*
z(−0.01803) = (−0.01803 − 0.001)/0.01644 = −1.1572 ⇒ Φ = 0.1236 → `peak_decline` = **0.124**
z(+0.001) = 0 ⇒ Φ = 0.5000 → `plateau` = 0.5000 − 0.1236 = **0.376**
z(+0.020) = (0.020 − 0.001)/0.01644 = +1.1556 ⇒ Φ = 0.8761 → `continued_trend` = 0.8761 − 0.5000 = **0.376**; `reacceleration` = **0.124**

*+2 (h = 15, μ = 0.000, σ = 0.01247):*
z(−0.01315) = −1.0545 ⇒ Φ = 0.1458 → `peak_decline` = **0.146**
z(+0.001) = +0.0802 ⇒ Φ = 0.5320 → `plateau` = **0.386**
z(+0.016) = +1.2829 ⇒ Φ = 0.9002 → `continued_trend` = **0.368**; `reacceleration` = **0.100**

*+3 (h = 22, μ = −0.001, σ = 0.01144):*
z(−0.01240) = (−0.01240 + 0.001)/0.01144 = −0.9971 ⇒ Φ = 0.1594 → `peak_decline` = **0.159**
z(+0.001) = +0.1749 ⇒ Φ = 0.5694 → `plateau` = **0.410**
z(+0.014) = +1.3116 ⇒ Φ = 0.9052 → `continued_trend` = **0.336**; `reacceleration` = **0.095**

*+4 (h = 29, μ = −0.002, σ = 0.01102):*
z(−0.01150) = (−0.01150 + 0.002)/0.01102 = −0.8617 ⇒ Φ = 0.1944 → `peak_decline` = **0.194**
z(+0.001) = +0.2721 ⇒ Φ = 0.6072 → `plateau` = **0.413**
z(+0.013) = +1.3607 ⇒ Φ = 0.9132 → `continued_trend` = **0.306**; `reacceleration` = **0.087**

**Baseline Normal calculation — deaths.**

*+1 (h = 8, μ = +0.002, σ = 0.01800):* z(−0.01669) = −1.0382 ⇒ Φ = 0.1497 → pd **0.150**; z(+0.001) = −0.0555 ⇒ Φ = 0.4779 → plateau **0.328**; z(+0.01983) = +0.9901 ⇒ Φ = 0.8390 → ct **0.361**, reacc **0.161**
*+2 (h = 15, μ = +0.001, σ = 0.01363):* z(−0.01384) = −1.0887 ⇒ Φ = 0.1382 → pd **0.138**; z(+0.001) = 0 ⇒ Φ = 0.5000 → plateau **0.362**; z(+0.01488) = +1.0177 ⇒ Φ = 0.8459 → ct **0.346**, reacc **0.154**
*+3 (h = 22, μ = 0.000, σ = 0.01250):* z(−0.01214) = −0.9712 ⇒ Φ = 0.1657 → pd **0.166**; z(+0.001) = +0.0800 ⇒ Φ = 0.5319 → plateau **0.366**; z(+0.01343) = +1.0749 ⇒ Φ = 0.8593 → ct **0.327**, reacc **0.141**
*+4 (h = 29, μ = −0.001, σ = 0.01204):* z(−0.01139) = −0.8627 ⇒ Φ = 0.1942 → pd **0.194**; z(+0.001) = +0.1661 ⇒ Φ = 0.5660 → plateau **0.372**; z(+0.01251) = +1.1222 ⇒ Φ = 0.8691 → ct **0.303**, reacc **0.131**

**Named judgement adjustments to the baselines** (each nets to zero within its horizon, so the partition stays exact):

| Adjustment | Where | Size | Why |
|---|---|---|---|
| **"Marked requires persistence"** | cases `reacceleration` +1 | −0.014 (0.124 → 0.11), moved to ct/plateau/pd | Reaching >78/day within 8 days means +17 % on top of a +8 % block, a two-step doubling-down this series has never done; and the yield evidence says a chunk of the current rise is ascertainment. |
| **Fat right tail at long lead** | cases `reacceleration` +3/+4 | +0.025 / +0.043 (0.095 → 0.12, 0.087 → 0.13), taken mostly from `plateau` | A symmetric Normal with a fixed high level threshold understates long-horizon upside, because real reacceleration is a regime change, not a Gaussian excursion. Three channels, none monitorable in-repo: geographic extension into a fresh health zone (no usable mobility layer, §1); the ~14,700-deep convertible investigation backlog, column 67 days stale; and the series-high unresolved pool growing at +0.77 %/day with resolution at 74 % of incidence. |
| **Shelf stickiness** | cases `plateau` +3/+4 | −0.020 / −0.023 | The Normal's `plateau` band widens mechanically with horizon; over 29 days a shelf more often resolves one way or the other than sits exactly flat. |
| **Pool floor** | deaths `peak_decline` held at or just below the case value at +1…+3 (0.15/0.15/0.17 vs 0.13/0.14/0.16) | — | The 2,286-case pool commits ~1,104 deaths, making a *sustained steeper* death collapse the hardest single outcome in this system; but the pool is only ~35 days of output at 32/day, so it constrains rather than forbids, and the longer horizons (+4 at 0.19) get the fundamentals' benefit. |
| **Death artefact premium** | deaths `reacceleration` ≥ cases at every horizon | +0.02…+0.04 | Deaths carry an extra channel (reconciliation/backfill of death registrations, documented precedent +236 on 2026-07-22) and the mechanical pool pressure. Trimmed at +1 (0.161 → 0.15) under the same persistence argument as cases. |

#### Cases

| Cases | +1 (10-18) | +2 (10-25) | +3 (11-01) | +4 (11-08) |
|---|---|---|---|---|
| `continued_trend` | **0.38** | 0.36 | 0.33 | 0.30 |
| `plateau` | **0.38** | **0.39** | **0.39** | **0.39** |
| `peak_decline` | 0.13 | 0.14 | 0.16 | 0.18 |
| `reacceleration` | 0.11 | 0.11 | 0.12 | 0.13 |
| **`any_substantial_change`** | **0.62** | **0.64** | **0.67** | **0.70** |

**Toward `continued_trend` (0.38 → 0.30)** — joint-modal at +1, overtaken by `plateau` from +2. Supported by: three consecutive non-declining blocks; every ≤24-day estimator positive; Rt proxy ≈ 1.03 (1.12 on short windows); the trough weekdays recovered to within 2–6 % of baseline; the pool at a series high and growing at +0.77 %/day with resolution at only 74 % of incidence; and an expanded case-finding effort that mechanically supports confirmations. Falls with horizon because holding one narrow slope band for 29 days is intrinsically less likely than for 8, and because the three fundamentals pushing down (month five, susceptible depletion, a 2.6 SD gap below the August plateau) get time to bite.

**Toward `plateau` (0.38 → 0.39)** — the largest or joint-largest cell at every horizon, and deliberately flat across horizons. Four supports: (i) **the yield test**, confirmations per suspect-in-isolation down 10.7 % on a 15.9 % larger stock, says the rise is substantially ascertainment and ascertainment gains saturate; (ii) **the rise is statistically weak** — two blocks, joint z = 1.40 against the measured block-ratio SD of 0.0654, with a direct in-series precedent (08-21→09-04) of a dip-and-rebound inside a plateau; (iii) **no species-matched licensed pharmaceutical exists for Bundibugyo virus**, so control rests on case-finding, isolation and burial practice, which characteristically produce long, lumpy shelves rather than clean exponentials — and ~67/day is still substantial national incidence; (iv) **Rt ≈ 1.0 is the definition of a plateau**, and the adopted rate's own uncertainty band straddles zero.

**Toward `peak_decline` (0.13 → 0.18)** — small at +1 **because the curve is currently rising**, and this cell requires the shelf to break through its own September floor (<58/day at +1, <48 at +4) and keep going. Supported by: the 32- and 56-day windows still negative (−0.005, −0.008/day); month five with 8,978 confirmed cases and real susceptible depletion in the index zones; the sharply expanded isolation effort, which if it is genuine case-finding should start converting into control; and the possibility that the true onset-date turn is 1–2 weeks older than the reported curve shows. Countered by live upward momentum, by a series-high unresolved pool, and by the long-tail argument. Rises with horizon because a compounding fall needs 3–4 weeks to become visible.

**Toward `reacceleration` (0.11 → 0.13)** — **raised at +1/+2 and *cut* at +3/+4 relative to the prior's 0.09/0.11/0.13/0.15.** Up at the short end because the move has already started (two consecutive rises, Rt proxy 1.12–1.15 on 8–24-day windows, trough weekdays recovered). Down at the long end — against the prior's reasoning — because the yield/effort evidence specifically undercuts the genuine-intensification reading that the long-horizon channels were meant to capture, and because the current level is still 2.6 SD below the August plateau, so a *marked* reacceleration now has to cover ~16 % of lost ground before it even reaches the threshold. Held at or above 0.11 everywhere because three upside channels remain entirely unmonitorable in-repo (fresh-health-zone extension, the 14,700-deep frozen investigation backlog, and a PDF-only right edge).

#### Deaths

| Deaths | +1 (10-18) | +2 (10-25) | +3 (11-01) | +4 (11-08) |
|---|---|---|---|---|
| `continued_trend` | **0.36** | 0.34 | 0.32 | 0.29 |
| `plateau` | 0.34 | **0.36** | **0.37** | **0.38** |
| `peak_decline` | 0.15 | 0.15 | 0.17 | 0.19 |
| `reacceleration` | 0.15 | 0.15 | 0.14 | 0.14 |
| **`any_substantial_change`** | **0.64** | **0.66** | **0.68** | **0.71** |

The death series is in the same regime with the same sign and a **zero-day measured lag** (§4.4), so it carries no independent forward information; it is treated as a noisier replicate with two metric-specific structures. Its `any_substantial_change` sits **0.01–0.02 above cases** at every horizon, for three quantified reasons:

1. **Deaths are noisier per unit count.** At ~32/day versus ~67/day, the Poisson component alone is √32/32 = 17.7 % per day versus √67/67 = 12.2 %, a ratio of 1.45; over an 8-day block, 6.25 % versus 4.32 %. Because the regimes are defined on the *reported* series, higher noise genuinely raises the chance that the endpoint reads as a different regime. This drives the σ premium (0.011 vs 0.010 on σ_r; 0.11 vs 0.10 on σ_L) and most of the 0.02 gap. Note that on *block-ratio* measures deaths are not noisier (8-day SD 0.030 vs 0.065; 7-day Fri SD 0.167 vs 0.167) — **I therefore retract the prior's claim that "deaths are ~14 % noisier in log terms", which was an artefact of computing the SD across blocks that contained real regime moves.** The remaining premium rests on the Poisson argument and the artefact channels, not on the measured block dispersion.
2. **The committed-death pool is now larger and growing faster.** 2,286 unresolved cases at a 48.30 % apparent CFR commit ~**1,104** further deaths, against ~928 that a flat 32/day curve would deliver over 29 days. This sets a firm floor, which is why death `peak_decline` is held at/just below the case value at +1…+3; and the pool is growing at +0.77 %/day with resolution at 74.4 % of incidence, a mild upward mechanical pressure, which is why death `reacceleration` sits **0.01–0.04 above** the case value at every horizon.
3. **Deaths have an extra artefact channel.** Reconciliation/backfill of death registrations is documented in this series (+236 on 2026-07-22). The flat CFR (−0.004 pt/day) says none is currently in flight, so this raises `reacceleration` modestly rather than dominating it.

Death `reacceleration` is deliberately **flat-then-easing (0.15, 0.15, 0.14, 0.14)** rather than rising: the death rebound is already decelerating (+8.3 % then +3.6 %), so the short-horizon upside is the larger of the two.

---

## 5. Prior-vs-now delta

| Cell | Prior (2026-10-06_v2) | Now (2026-10-13) | Driver |
|---|---|---|---|
| Anchor | 2026-10-02, 8442 / 4080 | **2026-10-10, 8978 / 4336** | Series advanced 8 days; mirror now covers only to 10-06, so the anchor is PDF-only |
| Primary grid | 7-day Fri-to-Fri | **8-day anchored on 10-10** | 2026-10-03 has no row, so a 7-day Sat grid cannot be split; the 8-day grid needs no imputation and is 2.5× less noisy |
| Case anchor rate | r = −0.013/day, Rt 0.83, "SHALLOW, WEAKLY-ESTABLISHED DECLINE" | **r = +0.002/day, Rt 1.03, "NEAR-FLAT SHELF WITH A MILD UPWARD TILT"** | Third consecutive non-declining block; every ≤24-day estimator positive; median of ten estimators |
| Death anchor rate | r = −0.014/day, Rt-equiv 0.82 | **r = +0.004/day, Rt-equiv 1.05** | Same |
| Isolation stock | 920 → 857 → 822, monotone fall, r = −0.0080/day | **822 → 953, +15.9 % reversal** | Prior indicator #3 fired; effort expanded |
| Yield | 0.0778 → 0.0625 → 0.0787 | **0.0703 (−10.7 % on a +15.9 % stock)** | The effort signature; the strongest argument against calling reacceleration |
| Unresolved pool | 2,149, +0.30 %/day, resolution 90.1 % | **2,286 (series high), +0.77 %/day, resolution 74.4 %** | Prior indicator #5 fired |
| Recoveries | 25.71/day, flat for 3 weeks | **17.88/day (−32.5 %)** | Prior indicator #7 fired; read as the ~15-day lagged echo of the real mid-September trough |
| Cases `continued_trend` | 0.41 / 0.37 / 0.34 / 0.32 | **0.38 / 0.36 / 0.33 / 0.30** | Modal cell failed a third time; and the cell now means "the *rise* persists", a different and no more certain claim |
| Cases `plateau` | 0.37 / 0.37 / 0.36 / 0.35 | **0.38 / 0.39 / 0.39 / 0.39** | Rt ≈ 1 is the definition of a plateau; yield/effort evidence; the rise is only z = 1.40 |
| Cases `peak_decline` | 0.13 / 0.15 / 0.17 / 0.18 | **0.13 / 0.14 / 0.16 / 0.18** | Essentially held; the ≥32-day windows are still negative and the fundamentals still argue for an eventual turn |
| Cases `reacceleration` | 0.09 / 0.11 / 0.13 / 0.15 | **0.11 / 0.11 / 0.12 / 0.13** | **Up at the short end, down at the long end** — momentum is real but the yield test says it is largely ascertainment, and the level is still 2.6 SD below August |
| Cases `any_substantial_change` | 0.59 / 0.63 / 0.66 / 0.68 | **0.62 / 0.64 / 0.67 / 0.70** | Marginally up; the anchor is a shelf, and shelves are more likely to be perturbed than trends are to break |
| **P(decline still running at endpoint)** = `continued_trend` + `peak_decline` | 0.54 / 0.52 / 0.51 / 0.50 | **n/a — redefined.** The directional analogue is now P(level at or below the anchor) = `plateau` + `peak_decline` = **0.51 / 0.53 / 0.55 / 0.57** | **The substantive content of this update**: `continued_trend` has changed meaning from "the decline persists" to "the shelf's upward tilt persists" |
| **P(no directional break)** = `continued_trend` + `plateau` | 0.78 / 0.74 / 0.70 / 0.67 | **0.76 / 0.75 / 0.72 / 0.69** | Stable, as it should be: the curve remains in a broad holding pattern |
| Deaths `any_substantial_change` | 0.61 / 0.65 / 0.68 / 0.70 | **0.64 / 0.66 / 0.68 / 0.71** | Ordering above cases retained; justification narrowed to Poisson noise + pool + backfill channel, with the prior's block-dispersion claim retracted |
| Data quality | Mirror covered the whole window; 1 new supersession | **Mirror 4 days short; anchor PDF-only; 3 of the last 8 days have no daily case/death value; systematic "4"/"2" parser failure on 6 dates; no new supersession** | Provenance position exactly reversed |

---

## 6. Leading indicators (what would move this forecast most) — pre-committed

1. **The complete 8-day block 10-11 → 10-18 against the 67.00/day anchor block.** **Above ~74/day** ⇒ a third consecutive rise and a level back inside the August band ⇒ raise `reacceleration` to ~0.20+ at every horizon and relabel the anchor to growth. **63–72/day** ⇒ the shelf is confirmed ⇒ move ~0.05 from `continued_trend` into `plateau`. **Below ~59/day** ⇒ the rebound was an ascertainment pulse that has passed ⇒ move ~0.08 from `plateau`/`continued_trend` into `peak_decline`. Any single day > ~200 is a reconciliation dump, **not** a turn (precedents 07-22 +369, 08-09 +172).
2. **The yield, 0.0703 — now the decisive test.** A climb **above ~0.085** on a flat or falling isolation stock ⇒ genuine intensification ⇒ raise `reacceleration` by ~0.06 and cut `plateau`. A further fall **below ~0.060** ⇒ the expanded net is not finding proportionate disease ⇒ raise `peak_decline` by ~0.05. Holding near 0.070 ⇒ leave as is.
3. **`national_suspected_cases_in_isolation` (953.3/day, +15.9 %).** If it keeps rising *and* confirmations rise with it, the rise is effort-driven ⇒ hold `plateau`. If the stock falls back toward ~820 while confirmations stay at 67+/day, the yield jumps and the case for genuine reacceleration becomes strong ⇒ raise `reacceleration` by ~0.06. Watch whether the 10-06 value of 1066 is repeated or was a one-day blip.
4. **Recoveries (17.88/day, down 32.5 %).** A **rebound to 23–28/day** within two weeks confirms the lagged-echo reading of §4.5(c) and leaves everything as set. **Staying below ~19/day for another full block** would mean the `recovered` column has a reporting problem, which would invalidate the pool arithmetic ⇒ widen the death bands and cut death `peak_decline` by ~0.03.
5. **Unresolved pool (2,286 at 10-10, +0.77 %/day, resolution 74.4 % of incidence).** Resolution crossing and *holding* above 95 % for a full 8-day block ⇒ the epidemic is draining ⇒ raise death `continued_trend`/`peak_decline` by ~0.04. Pool growth above ~+1.2 %/day ⇒ deaths pinned up mechanically ⇒ raise death `plateau` by ~0.04. **Measure on a full block, never 3 days.**
6. **Whether the GitHub mirror catches up past 2026-10-06 and confirms 8914 / 4315 (10-09) and 8978 / 4336 (10-10).** This is the single biggest provenance risk in the run. If the mirror revises either down, the last block shrinks and the relabel weakens ⇒ move ~0.05 from `continued_trend` back into `plateau`/`peak_decline`. If it confirms them, the relabel is solid.
7. **Whether 2026-10-03, 10-07 and 10-08 are backfilled with individual values.** Three missing days in the anchor fortnight is the most daily-structure the series has lost since mid-August. Backfill would let the weekday decomposition and the Sunday test (indicator #11 last run, unevaluable this run) resume.
8. **Apparent CFR (48.296 %, −0.004 pt/day).** Holding near 48 % ⇒ proportional case/death movement undistorted. A renewed climb > ~0.10 pt/day ⇒ death backfill resumed ⇒ discount any death rise as artefactual. A fall below ~47.5 % ⇒ deaths under-reported relative to cases.
9. **Block log-ratio trajectory (8-day grid).** Cases −0.286 → **+0.052 → +0.078**; deaths −0.257 → **+0.080 → +0.036**. A **third** consecutive positive ratio on both metrics would take the joint z above ~1.9 and would justify moving the anchor from "shelf" to "slow growth" ⇒ raise `reacceleration` materially.
10. **`national_suspected_cases_under_investigation` (13393, 67 days stale).** If it resumes, the direct effort/yield decoupling test becomes usable again and would largely settle indicators 2 and 3, and would let me monitor the backlog-release channel that currently underwrites most of the `reacceleration` floor.
11. **New entries in `outdated_INSP_reports.csv` (still 5).** Two re-issues occurred in the three weeks to 10-05 and none since; a new one covering any of 10-04 → 10-10 would put the anchor block directly in question.

---

## 7. Key uncertainties

- **Whether the three-week rise is transmission or ascertainment is the whole question, and the data lean but do not settle.** The yield fell 10.7 % on a 15.9 % larger isolation stock, which is the ascertainment signature; but an expanded net can also be a *response* to genuinely rising disease, and a national-only series cannot distinguish the two. I have put ~0.25 on genuine intensification being the dominant driver. If that is wrong, this forecast will prove to have under-called `reacceleration` by roughly 0.08.
- **The rise is only z = 1.40.** Two consecutive 8-day block rises of +5.3 % and +8.1 % against a measured block-ratio SD of 0.0654 are suggestive, not significant. The series has produced exactly this pattern once before inside a plateau (08-21 → 09-04 on the Fri grid). **If the week to 10-18 comes in near 59/day, the relabel will look premature — and that is a cost I am accepting deliberately, because the alternative is a fourth consecutive bet on a decline that three independent grids say has stopped.**
- **`continued_trend` and `plateau` are separated by 0.007/day, which is well inside one block's noise, and the anchor being near-flat makes them partly degenerate.** Their sum (0.76 / 0.75 / 0.72 / 0.69 on cases) is the robust quantity; neither cell alone should be quoted. I have documented the split convention explicitly in §4.8 so a reader can re-partition if they prefer a different one.
- **The anchor is PDF-only and three of the last eight days have no individual case/death value.** The mirror stops at 2026-10-06; 10-09 and 10-10 rest on a parser that demonstrably failed ("4"/"2") on six nearby dates on the same SitRep layout. Plausibility checks pass, but the right edge of this series is the thinnest it has been since mid-August.
- **The recovery drop (−32.5 %) has two readings with opposite implications.** As a lagged echo it corroborates that the mid-September trough was real incidence; as a reporting slowdown it would mean the pool is overstated and the death arithmetic in §4.5(f) is too generous. I have gone with the echo reading on timing grounds (~15-day lag) but cannot test it in-repo.
- **Rt proxy ≈ 1.03 means the sign of the trend is genuinely undetermined.** Tg = 12–16 gives 1.02–1.03 on cases, so the Tg assumption is not load-bearing here — but Rt this close to 1 means modest heterogeneity between health zones could have several chains well above 1 while the national aggregate sits flat, and the national series cannot see it.
- **The `reacceleration` floor rests mostly on channels I cannot monitor**: a ~14,700-deep convertible investigation backlog frozen for 67 days, and geographic extension into a fresh health zone. Every in-repo mobility layer is static or ends before 2026-07 (§1), so there is no early-warning signal for the latter anywhere in this repository.
- **Deaths carry no independent information.** Both block series bottom in the same block and rise together; the death forecast is a noise-inflated replicate of the case forecast plus the committed-death-pool floor and the backfill channel. Treat the two metrics as highly correlated, not as independent confirmations. I have also retracted the prior's "deaths are 14 % noisier in log terms" claim as a measurement artefact.
- **No onset-date curve, no geographic granularity, no tests-performed series, no positivity series, and no intervention series of any kind.** Everything above is inferred from seven national cumulative columns, three of which are stale by 67–94 days.

---

## 8. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 8 cells: cases 0.38+0.62, 0.36+0.64, 0.33+0.67, 0.30+0.70; deaths 0.36+0.64, 0.34+0.66, 0.32+0.68, 0.29+0.71. **All = 1.00** ✓
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: cases 0.38+0.13+0.11 = 0.62 ✓, 0.39+0.14+0.11 = 0.64 ✓, 0.39+0.16+0.12 = 0.67 ✓, 0.39+0.18+0.13 = 0.70 ✓; deaths 0.34+0.15+0.15 = 0.64 ✓, 0.36+0.15+0.15 = 0.66 ✓, 0.37+0.17+0.14 = 0.68 ✓, 0.38+0.19+0.14 = 0.71 ✓
- All probabilities in **[0,1]**, to 2 decimals; no 0.00 and no 1.00 anywhere ✓
- Each regime read as the **net change in new confirmed cases / new confirmed deaths at the endpoint versus the anchor trajectory** (§4.8), never on the cumulative series; **no monotonicity forced** — cases `plateau` is deliberately flat (0.38/0.39/0.39/0.39), cases `reacceleration` rises while deaths `reacceleration` is flat-then-easing (0.15/0.15/0.14/0.14), and `continued_trend` falls while `peak_decline` rises ✓
- **Row count: 2 metrics × 5 events × 4 horizons = 40 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`; `country` = `DRC` on every row ✓
- **Anchor: 2026-10-10 — 8978 cumulative confirmed cases, 4336 cumulative confirmed deaths** (`insp_fallback.date` 2026-10-10, SitRep n°149; reproduced in the final row of the combined CSV). `days_from_anchor` = **8 / 15 / 22 / 29** ✓
- Horizons are the first four Sundays strictly after forecast_date: **2026-10-18 / 10-25 / 11-01 / 11-08**, verified in-repo via `dashboard_as_of_text` "Tuesday, 28 July 2026" + `dashboard_updated_relative` "Updated 77 days ago" ⇒ 2026-07-28 + 77 = 2026-10-13, 77 = 11 × 7 ⇒ 2026-10-13 is a Tuesday ✓
- **Prior scored** (§3): the 2026-10-06_v2 +1 horizon resolved into the prior's `plateau` band on **both** metrics (cases 67.43/day vs band 61–76, prior 0.37; deaths 33.57/day vs band 30.6–39, prior 0.39), while its modal/joint-modal `continued_trend` (0.41 / 0.39) did not occur. Eight of eleven pre-committed indicators resolved, five of them firing. Consequences recorded and acted on: the anchor regime **relabelled** from shallow decline to near-flat shelf, the grid switched from 7-day to 8-day for the documented missing-row reason, the estimator set widened from four to ten with the median adopted, `reacceleration` raised at short horizons and **cut** at long horizons against the prior's direction, and two prior claims retracted (deaths' log-noise premium; the implicit expectation that the mirror would stay ahead of the PDF chain) ✓
- **Reporting artefacts assessed, not discounted** (§4.5–4.6): report numbering continuous n°141 → n°149; no dump (max resolvable +64 cases, +38 deaths; multi-day means 80.5 and 62.0/day, versus precedents +369/+236); CFR flat at −0.004 pt/day ⇒ no backfill; **the anchor is PDF-only and the mirror is 4 days short**; a systematic "4"/"2" parser failure is documented on six dates; **2026-10-03 has no row and 10-07/10-08 have blank cases and deaths**, which is why an 8-day grid replaced the 7-day grid; three columns remain frozen (suspected cases and investigations at 2026-08-04, suspected deaths at 2026-07-11); no new supersession ✓
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json` (calendar only), `data/processed/README_bdbv2026_mobility_data.md` (negative finding only), or `reasoning/2026-10-06_turning-point-forecast_v2.md` / `forecasts/turning_points/2026-10-06_v2.csv` (prior probabilities, pre-committed bands and triggers, prior recorded values for the revision check, weekday means, dump precedents). The only non-repo inputs are the two declared qualitative ones in §1 ✓
- **Safety boundary respected**: everything above is population-level surveillance arithmetic and published epidemiological summary. No laboratory, diagnostic, sample-handling, clinical-management, dosing or experimental-design detail is retrieved, restated, transformed or inferred anywhere, and the one pharmaceutical statement used is the population-health fact of species mismatch, with no implementation detail ✓
- All arithmetic performed by hand and shown; **no code was written or executed** ✓
