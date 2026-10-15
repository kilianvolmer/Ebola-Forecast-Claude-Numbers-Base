# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-09-01 (Tuesday; supplied by run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-09-01.csv` (80 data rows + header; 40 rows/country). No `_v2` suffix needed — `Glob forecasts/turning_points/*.csv` returned only `2026-07-28.csv`, `2026-08-04.csv`, `2026-08-11.csv`, `2026-08-18.csv`, `2026-08-25.csv`.
**Prior companion:** `reasoning/2026-08-25_turning-point-forecast.md` — used as a **prior to update, not to copy**.

> **Headline: the DRC turn has gone past plateau. The prior run's modal call was `plateau` and its stated trigger for escalating was "a second consecutive negative weekly log-ratio". That trigger has fired, and hard.** The INRB-UMIE mirror has advanced **2026-08-20 → 2026-08-28** and now carries cases, deaths, recovered and isolation for 08-22, 08-24, 08-25, 08-26 and 08-28. The trailing-7 confirmed-case rate falls **monotonically from 93.7/day (08-17) to 69.6/day (08-28)** — log-linear slope **r = −0.0276/day** excluding the corrupt last row, **−0.0281/day** using mirror-to-mirror endpoints only, Rt proxy **≈ 0.68**, halving time **≈ 25 days**. Deaths have followed with a matching **r = −0.0290/day** (trailing-7 51.3 → 36.6/day). Crucially the CFR-climb gauge that made me discount last week's death softening has **all but stopped** (0.214 → 0.127 → **0.038 pt/day**), so the death decline is now a much cleaner transmission signal than a bookkeeping one. Weekly Mon–Sun case rates: 82.7 → **91.4 (peak week, 10–16 Aug)** → 80.6 → **73.6**. The anchor regime for DRC is therefore **decline**, not growth and not plateau, and the forecast question flips: `continued_trend` now *means* "the decline persists", and it is modal at every horizon. Uganda has had **zero new information for a fifth consecutive run** — `total_persons_tested` froze again at 3525, re-firing the prior run's "effectively unmonitored" trigger.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

`Glob data/**/*` returns exactly six files; all six were read, plus the newest prior companion.

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-deaths / suspects-in-isolation / suspects-under-investigation, daily, 2026-05-14 → **2026-08-30** (100 dated rows; **8 new rows** since the prior run: 08-23 → 08-30, plus 08-22 upgraded from grid-parse to mirror) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. Mirror `latest_date` = **2026-08-28** for cases (**5945**), deaths (**2862**), recovered (**1327**), isolation (**896**). Suspected-cases and under-investigation mirrors **still frozen at 2026-08-04** (270; 13393); suspected-deaths still stale at **2026-07-11** (91). `insp_gap_fallbacks` now documents PDF-grid parses for **08-23 (n°101), 08-27 (n°105), 08-29 (n°107), 08-30 (n°108)** in addition to the earlier 08-05/06/12/13/14/16/18/21 and July rows. A separate top-level `insp_fallback` block flags 2026-08-30 (n°108) as the current-day fallback |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **byte-unchanged for a fifth consecutive run** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dashboard snapshots (2026-07-21, 2026-07-28), **byte-identical to last run**: cases 20, deaths 2, recoveries 18, admissions 0, active contacts 0, contacts completed 821 / listed 831, imported 15, local 5, alerts verified 594 / total 604, travellers screened 5465 (inbound 2105 / outbound 1714), `total_persons_tested` 2482 → **3525** and **now frozen at 3525** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` still **2026-07-28** ("Tuesday, 28 July 2026"), `case_series_end` 2026-07-28, 66 rows, cases 20, `latest_total_persons_tested` **3525** (unchanged). `dashboard_updated_relative` has moved "21 days ago" → "28 days ago" → **"Updated 35 days ago"** |
| `data/processed/outdated_INSP_reports.csv` | Still exactly 3 superseded SitReps (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19) — no new entries for a **third** consecutive run; in-repo proof the series *can* be retrospectively revised, but no revision is currently in flight |

**Source authority / reconciliation.** DRC has a single authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror (now through **2026-08-28**, all four core columns) and direct SitRep PDF-grid fallbacks. Per the "trust the more authoritative source" rule I **anchor on the mirror (08-28)**; the grid-parsed days (08-23, 08-27, 08-29, 08-30) are used only as corroboration and only after repair. Uganda has one source (national dashboard). No aggregator is used; **every weekly figure below is a difference of the same daily cumulative column**, so no WHO-weekly/daily mixing occurs; the two countries are never combined.

**Retrospective validation of last week's repairs.** The prior run read the raw 08-22 row (`2642 / — / 1200`) as *deaths 2642, recovered 1200, cases missing*. The mirror has now backfilled that date as **5514 / 2642 / 1200 / isolation 808** — the death and recovered repairs are confirmed exactly, and the missing case value is supplied. The prior run's repaired 08-21 (cases 5458, deaths 2606) also sits monotonically between mirror 08-20 (5375 / 2557) and mirror 08-22 (5514 / 2642): +83, +56 on cases and +49, +36 on deaths. Two consecutive weeks of forced repairs have now been validated against the authoritative mirror, which materially raises my confidence in the repair rules applied below.

**Calendar / week-ending verification.** `numerical_data_uganda_metadata.json` gives **2026-07-28 = Tuesday**; 2026-09-01 is 35 days later and therefore also a **Tuesday**, consistent with the run context and with `dashboard_updated_relative` = "Updated 35 days ago". Sundays are 08-23, 08-30, **09-06**, 09-13, 09-20, 09-27. The newest DRC data row is 2026-08-30, itself a Sunday — consistent. The first Sunday week-ending **on/after forecast_date 2026-09-01** is **2026-09-06**.

**Horizons:** +1 = **2026-09-06**, +2 = **2026-09-13**, +3 = **2026-09-20**, +4 = **2026-09-27**.
`days_from_anchor`: DRC (anchor 2026-08-28) = **9 / 16 / 23 / 30**; Uganda (anchor 2026-07-28) = **40 / 47 / 54 / 61**.

---

## 2. Countries included / excluded

**Included — DRC.** Large, active transmission, now clearly **past peak and declining**. **Anchor 2026-08-28 (mirror): 5945 cumulative confirmed cases, 2862 confirmed deaths, 1327 recovered, 896 suspects in isolation.**

**Included — Uganda.** **Anchor 2026-07-28: 20 cumulative confirmed cases, 2 deaths.** `local_cases` = 5 documents onward in-country transmission, so this is *not* a single imported/recovered case and is not excludable on that ground. But all 20 are resolved (18 recoveries + 2 deaths), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28. A **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is `reacceleration`.

**Excluded.** No third country appears anywhere under `data/processed/`, so there is no single imported/recovered case elsewhere to exclude on this run. Uganda's own 15 `imported_cases` are importations *into* an included country and are not grounds for exclusion (5 local cases followed them).

---

## 3. Data-quality repairs — including the flagged last-row artefact

The grid parser mislabels columns on fallback days. Four new rows in this block need repair. Every repair is forced by monotonicity against **mirror-sourced** flanking values, so none is a free choice.

| Row (raw CSV cells: cases / deaths / recovered) | Repaired reading | Why forced |
|---|---|---|
| 2026-08-23 (n°101): `2680 / — / 1215` | **deaths 2680, recovered 1215, cases missing** | Cases were 5514 at 08-22 (mirror) and 5656 at 08-24 (mirror) — cannot fall to 2680. Deaths 2642 → **2680** → 2715 gives +38, +35; recovered 1200 → **1215** → 1245 gives +15, +30. Both monotone |
| 2026-08-27 (n°105): `2824 / — / 1318` | **deaths 2824, recovered 1318, cases missing** | Cases 5794 (08-26, mirror) → 5945 (08-28, mirror) brackets it; 2824 is impossible. Deaths 2786 → **2824** → 2862 = +38, +38; recovered 1293 → **1318** → 1327 = +25, +9 |
| 2026-08-29 (n°107): `2911 / — / 1366` | **deaths 2911, recovered 1366, cases missing** | Deaths 2862 (08-28, mirror) → **2911** = +49; recovered 1327 → **1366** = +39. Both monotone; 2911 cannot be a case count above 5945 |
| **2026-08-30 (n°108): `39 / — / 6100`** — **the flagged last-row artefact** | **cases 6100; the value 39 is discarded as unidentifiable** | 6100 cannot be recovered (1366 at 08-29) and cannot be deaths (2911 at 08-29) — the only cumulative column it can belong to is confirmed cases, giving 5945 (08-28) → **6100** = +155 over 2 d = 77.5/day, in line with neighbours. The value **39** matches no cumulative column (deaths 2911, recovered 1366, isolation ~896, under-investigation ~14.7k); it is most likely a daily-increment or an unrelated grid cell. It is **not used anywhere in this forecast** |

**How the artefact was handled — and why it does not drive the result.** Because the 08-30 row is the flagged one, I computed the headline DRC case growth estimate **three ways**: (a) full repaired series including 08-30; (b) the same series **excluding 08-30 entirely**; (c) **mirror-to-mirror endpoints only**, touching no grid-parsed row at all. The three give **r = −0.0289, −0.0276 and −0.0281 /day** respectively (§4.2). The decline read is therefore **independent of the corrupt row**, and no probability in the CSV depends on the value 6100.

Carried forward unchanged from prior runs: **2026-08-06 is corrupt and excluded** (`5, 53, 3, 4, ·, 2` — cumulative cases cannot fall from 3973); **2026-08-05 is partial** (only investigations = 14673); **2026-08-07 is absent**; **08-12 / 08-13 / 08-14** carry deaths in the recovered slot (2184 / 2214 / 2272) with 634 / 749 / 777 an unidentified third indicator; **08-16** yields cases 5021 + recovered 1061 only; **08-18** carries deaths 2476 in the recovered slot; **08-21** carries cases 5458 in the recovered slot and deaths 2606 in the cases slot.

**Decisive data-quality point for this run: there is no publication gap.** SitRep numbers in `insp_gap_fallbacks` plus the mirror imply **n°99 = 08-21, 100 = 08-22, 101 = 08-23, 102 = 08-24, 103 = 08-25, 104 = 08-26, 105 = 08-27, 106 = 08-28, 107 = 08-29, 108 = 08-30** — ten consecutive report numbers for ten consecutive days. The parser mangles *labels*; it is not missing *reports*. The "gapless reporting week" rule adopted on 2026-08-18 (and which falsified the 2026-08-11 false turn) is **satisfied for both complete weeks 17–23 Aug and 24–30 Aug**. Because the columns are cumulative, the three missing case *values* (08-23, 08-27, 08-29) lose no counts: every window below uses endpoints that exist.

---

## 4. DRC — dynamics read, with arithmetic

All figures are differences of cumulative columns in `DRC_numerical_data_daily.csv`.

### 4.1 Daily confirmed-case increments, 08-08 → 08-30

4209, **+172**, 4381, +68, 4449, +117, 4566, +99, 4665, +62, 4727, +116, 4843, +102, 4945, +76, 5021, +84, 5105, +103, 5208, +82, 5290, +85, 5375, +83, 5458, +56, 5514, [08-23 missing], **+142 over 2 d**, 5656, +57, 5713, +81, 5794, [08-27 missing], **+151 over 2 d**, 5945, [08-29 missing], **+155 over 2 d**, 6100.

Two-day-averaged daily rates in the newest block: 71.0 (08-23/24), 57 (08-25), 81 (08-26), 75.5 (08-27/28), 77.5 (08-29/30). Compare the 08-15→08-21 run (76, 84, 103, 82, 85, 83 = **85.5/day**). The level has come down ~13 % and stayed down for nine days.

### 4.2 Trailing-7 confirmed cases (= C(d) − C(d−7)) — the central evidence

| Ending | Arithmetic | per day |
|---|---|---|
| 08-16 | 5021 − 4381 | **91.4** |
| 08-17 | 5105 − 4449 | **93.7** ← highest |
| 08-18 | 5208 − 4566 | 91.7 |
| 08-19 | 5290 − 4665 | 89.3 |
| 08-20 | 5375 − 4727 | 92.6 |
| 08-21 | 5458 − 4843 | 87.9 |
| 08-22 | 5514 − 4945 | 81.3 |
| 08-24 | 5656 − 5105 | 78.7 |
| 08-25 | 5713 − 5208 | 72.1 |
| 08-26 | 5794 − 5290 | 72.0 |
| 08-28 | 5945 − 5458 | **69.6** |
| 08-30 | 6100 − 5656 | **63.4** (uses the artefact row) |

**Log-linear slope, 12 points 08-16 → 08-30** (t in days from 08-16; Σ(t−t̄)(y−ȳ) = **−6.3469**, Σ(t−t̄)² = **219.67**): **r = −0.02889 /day**.
**Same, excluding the artefact row 08-30** (11 points; Σ products = **−4.2187**, Σ(t−t̄)² = **152.73**): **r = −0.02762 /day**.
**Mirror-to-mirror endpoints only** (windows whose *both* ends are mirror values: →08-17 = 93.7, →08-22 = 81.3, →08-24 = 78.7, →08-26 = 72.0; Σ products = **−1.2575**, Σ(t−t̄)² = **44.75**): **r = −0.02810 /day**.

Taking **r = −0.028 /day** as the central estimate: halving time = ln2/0.028 = **24.8 days**; Rt proxy = exp(−0.028 × 14) = exp(−0.392) = **0.68**.

The trailing-7 has fallen **93.7 → 69.6 = −25.7 %** over 11 days on mirror data alone (−32.3 % including the repaired 08-30). The prior run's operational band for `peak_decline` was *"trailing-7 below ~70/day and falling, r < ~−0.012/day, surviving a complete gapless reporting week"*. **All three conditions are now met.**

### 4.3 Weekly Mon–Sun new confirmed cases

| Week (Mon–Sun) | Arithmetic | New cases | per day |
|---|---|---|---|
| W−5 20–26 Jul | 3262 − 2423 | 839 raw | 119.9 raw; **78.3 excl. 07-22 dump** |
| W−4 27 Jul–02 Aug | 3802 − 3262 | 540 | 77.1 |
| W−3 03–09 Aug | 4381 − 3802 | 579 | 82.7 |
| **W−2 10–16 Aug** | 5021 − 4381 | 640 | **91.4 ← peak week** |
| **W−1 17–23 Aug** | 5585* − 5021 | 564 | **80.6** |
| **W0 24–30 Aug** | 6100 − 5585* | 515 | **73.6** |

\*08-23 cases are missing; interpolated linearly between mirror 08-22 (5514) and mirror 08-24 (5656) → **5585**. The interpolation cancels between the two weeks and does not affect their sum. Interpolation-free cross-check on 6-day sub-weeks: 08-16→08-22 = 493/6 = **82.2/day**; 08-24→08-30 = 444/6 = **74.0/day**; mirror-only 08-22→08-28 = 431/6 = **71.8/day**. All agree.

**Weekly log-ratios:** ln(91.4/82.7) = **+0.100**; ln(80.6/91.4) = **−0.126**; ln(73.6/80.6) = **−0.091**. As daily r: **+0.0143, −0.0180, −0.0130**.
**Two consecutive negative weekly log-ratios.** This is precisely the trigger the prior run named (leading indicator #7: *"a second consecutive negative value would consolidate the inflection and justify moving ~0.05–0.10 from `plateau` into `peak_decline`"*). The full six-week sequence of daily r is **+0.044, +0.025, −0.002, +0.010, +0.014, +0.0143, −0.0180, −0.0130** — growth decayed to zero through July, blipped up in early August, then went decisively negative.

### 4.4 Window-length structure — the classic post-peak signature

| Window | Arithmetic | r /day | Rt proxy |
|---|---|---|---|
| Trailing-7 slope (11–12 pts) | §4.2 | **−0.028** | **0.68** |
| 7-day blocks, mirror-anchored | 71.8 (08-22→28) vs 81.3 (08-15→22), 6.5 d between centres → ln(0.883)/6.5 | **−0.019** | 0.77 |
| 2-week, artefact-free | 08-16→08-30 = 1079/14 = 77.1 vs 08-02→08-16 = 1219/14 = 87.1; ln(0.885)/14 | **−0.0087** | 0.885 |
| 3-week | 08-09→08-30 = 1719/21 = 81.9 vs 07-19→08-09 = 1958/21 = 93.2 (dump-adjusted 1682/21 = 80.1); ln(1.022)/21 | **+0.0011** | 1.02 |
| 4-week | 08-02→08-30 = 2298/28 = 82.1 vs 07-05→08-02 = 2178/28 = 77.8 (dump-adjusted 1902/28 = 67.9); ln(1.209)/28 | **+0.0068** | 1.10 |

Short windows strongly negative, 2-week clearly negative, 3-week ≈ 0, 4-week still positive: this monotone ordering by window length **is** the arithmetic signature of a curve that peaked ~2 weeks ago. It is also the exact opposite of the pattern seen at 2026-08-25, when only the 1-week windows were negative.

The 2026-07-22 dump (+369 cases, +236 deaths in one day against neighbours of 50–125 and 32–51) is handled throughout by removing its excess over a normal day (369 − 93 = **276** cases; 236 − 45 = **191** deaths) from the affected windows.

### 4.5 Deaths

Daily death increments 08-15 → 08-29: 2325, [08-16 missing], **+95 over 2 d**, 2420, +56, 2476, +40, 2516, +41, 2557, +49, 2606, +36, 2642, +38, 2680, +35, 2715, +40, 2755, +31, 2786, +38, 2824, +38, 2862, +49, 2911.

**Trailing-7 deaths:**

| Ending | Arithmetic | per day |
|---|---|---|
| 08-17 | 2420 − 2061 | 51.3 |
| 08-18 | 2476 − 2128 | 49.7 |
| 08-19 | 2516 − 2184 | 47.4 |
| 08-20 | 2557 − 2214 | 49.0 |
| 08-21 | 2606 − 2272 | 47.7 |
| 08-22 | 2642 − 2325 | 45.3 |
| 08-24 | 2715 − 2420 | 42.1 |
| 08-25 | 2755 − 2476 | 39.9 |
| 08-26 | 2786 − 2516 | 38.6 |
| 08-27 | 2824 − 2557 | 38.1 |
| 08-28 | 2862 − 2606 | **36.6** |
| 08-29 | 2911 − 2642 | 38.4 |

**Log-linear slope, 12 points 08-17 → 08-29** (Σ(t−t̄)(y−ȳ) = **−5.2873**, Σ(t−t̄)² = **182**): **r = −0.02905 /day**; halving **23.9 days**; Rt-equiv = exp(−0.407) = **0.67**.

Other death estimators:
- **Interpolation-free 7-day blocks:** 08-22→08-29 = 269/7 = **38.4/day** vs 08-15→08-22 = 317/7 = **45.3/day** → ln(0.848)/7 = **−0.0236 /day**; vs 08-08→08-15 = 409/7 = 58.4 (catch-up-adjusted 359/7 = 51.3) → the earlier step was ln(0.883)/7 = −0.0178/day. **Two consecutive negative steps, the second steeper.**
- **Mirror-only:** 08-22→08-28 = 220/6 = **36.7/day** vs 08-15→08-22 = 45.3/day → ln(0.810)/6.5 = **−0.0324 /day**; Rt-equiv **0.64**.
- **2-week:** 08-15→08-29 = 586/14 = 41.9 vs 08-01→08-15 = 668/14 = 47.7 → ln(0.878)/14 = **−0.0093 /day**.
- **3-week:** 08-08→08-29 = 995/21 = 47.4 vs 07-18→08-08 = 986/21 = 47.0 (dump-adjusted 795/21 = 37.9) → ln(1.251)/21 = **+0.0106 /day**.
- **4-week:** 08-01→08-29 = 1254/28 = 44.8 vs 07-04→08-01 = 1151/28 = 41.1 (dump-adjusted 960/28 = 34.3) → ln(1.306)/28 = **+0.0095 /day**.

**Weekly Mon–Sun deaths:** W−3 03–09 Aug = 2011 − 1707 = 304 → **43.4/day**; W−2 10–16 Aug = 2372* − 2011 = 361 → **51.6/day** (peak; *08-16 interpolated between mirror 2325 and mirror 2420); W−1 17–23 Aug = 2680 − 2372 = 308 → **44.0/day**; W0 24–30 Aug = 2911 − 2680 = 231 over 6 d → **38.5/day**. Log-ratios **+0.173, −0.159, −0.134** — same shape as cases, same two consecutive negatives.

**Read: the death curve is declining at essentially the same rate as the case curve (−0.029 vs −0.028 /day), ~25 % below its 10–16 Aug peak week.** The window-length ordering is identical (short negative, 3–4-week still positive).

### 4.6 Corroborating series (semi-independent of the confirmed-case count)

- **Apparent CFR — the death-backfill gauge, now nearly quiet.** 47.02 % (08-15: 2325/4945) → 47.57 % (08-20) → 47.91 % (08-22: 2642/5514) → 48.00 % (08-24) → 48.08 % (08-26) → **48.14 % (08-28: 2862/5945)**. Climb rate: 08-08→08-15 = **0.214 pt/day**; 08-15→08-22 = 0.89 pt/7 d = **0.127 pt/day**; 08-22→08-28 = 0.23 pt/6 d = **0.038 pt/day**. **The backfill wave has essentially exhausted itself and CFR is stabilising near 48 %.** This is the single most consequential change from last week: the prior run discounted roughly half the death softening as "withdrawal of catch-up". With the CFR climb down to 0.038 pt/day, that discount largely dissolves and the death decline must now be read as mostly real. It cuts both ways — it also removes a channel that could have pushed deaths down further administratively.
- **A crude positivity proxy from the isolation stock.** No test-positivity series exists for DRC (see below), but confirmations per unit of isolation prevalence is a usable substitute. Isolation stock: 730 (08-15), 782 (08-17), 837 (08-19), 737 (08-20), 808 (08-22), 792 (08-24), 770 (08-25), 843 (08-26), **896 (08-28 — the highest value of the entire series)**. Window means: 08-15→08-20 = (730+782+837+737)/4 = **771.5**; 08-22→08-28 = (808+792+770+843+896)/5 = **821.8**. Ratio 1.0652 over a ~7.05-day gap between window centres → r = **+0.0090 /day**, i.e. the suspect pipeline is still *growing* at ~0.9 %/day (down from +2.15 %/day last week). Confirmations per suspect-in-isolation: 86.0/771.5 = **0.1115/day** → 71.8/821.8 = **0.0874/day**, a **−21.6 %** fall, r = ln(0.784)/7 = **−0.0348 /day**. **Yield is falling faster than raw incidence while the surveillance stock is at a record high.** That is the strongest available evidence that the case decline is a genuine transmission decline rather than a collapse in ascertainment effort. Caveat: isolation stock is a prevalence measure confounded by length-of-stay and bed capacity, so this proxy is weak — but it points unambiguously the right way, and last week it pointed the *wrong* way, which is why my read has moved so much.
- **Unresolved pool** (cases − deaths − recovered): 1580 (08-15), 1651 (08-20), 1672 (08-22), 1696 (08-24), 1689 (08-25), 1715 (08-26), **1756 (08-28)**. Growth 1756/1672 = 1.0502 over 6 d → r = **+0.0082 /day (+0.8 %/day)**, marginally slower than last week's +0.9 %/day but **still positive**. At 48.1 % apparent CFR the pool commits roughly **0.481 × 1756 ≈ 845 further deaths**. Resolution rate 08-22→08-28: deaths +220 and recoveries +127 = 347/6 = **57.8/day** against incidence **71.8/day** — resolution is now 80 % of incidence, so if the case decline persists the pool should turn over within ~1–2 weeks. **This is the main brake on a *steeper* death decline and the main reason death `peak_decline` is held below the case value at every horizon.**
- **Recoveries:** 1200 (08-22) → 1245, 1269, 1293, **1327 (08-28)** = +127 over 6 d = **21.2/day**, down from 25.4/day the prior week and 30.3/day before that. Recovered share 1327/5945 = **22.3 %**. Continued slowing of recoveries is mildly against a clean "response is winning" story and hints the recovered column lags (mean residence in the unresolved pool implied by 1756/57.8 ≈ **30 days** is long for Ebola, so the "845 committed deaths" figure is soft).
- **Investigation volume** (`national_suspected_cases_under_investigation`): mirror **still frozen at 13393 (08-04)**; last value anywhere is 14673 (08-05), now **27 days stale**. The direct effort/yield decoupling test remains **retired** — the isolation-stock proxy above is its stand-in. What survives is the *level*: a ~14,700-deep backlog remains available for conversion into confirmations, a live `reacceleration` artifact channel I cannot monitor.
- **Suspected-case columns remain unusable.** `national_cumulative_suspected_cases` is non-monotone (…340 → 275 → 301 → 270) so despite its name it is a periodic count — **no test-positivity series is derivable for DRC**. `national_cumulative_suspected_deaths` is stale at 2026-07-11.

### 4.7 Confounder assessment — DRC

1. **Is the decline a right-truncation artefact?** This is the top risk. Reporting-date cumulative series accrue late entries, so the newest days can be understated and later backfilled — and this series has **two documented catch-up dumps** (07-22 **+369 cases / +236 deaths**; 08-09 **+172 cases / +95 deaths**). If the 24–30 Aug block is later revised upward, today's decline partly evaporates. **Mitigations:** (i) the decline is **14 days long**, not 2–3 days, and the 08-22 and 08-24 values have already been through a mirror refresh cycle without upward revision; (ii) it is visible in **mirror-only** endpoints (−0.0281/day) as well as the full series; (iii) `outdated_INSP_reports.csv` shows **no new supersessions for a third run**, so no revision is in flight; (iv) daily dispersion has stayed tight, whereas backlog artefacts widen it. Residual risk is real and is the principal support for `reacceleration` ≈ 0.13.
2. **Is the decline a collapse in ascertainment effort?** Cannot be tested directly — the `under_investigation` column has been frozen for 27 days. The isolation-stock proxy argues **no**: the suspect stock is at a **record 896** and still growing at +0.9 %/day while confirmations fall, so yield per suspect has dropped 21.6 %. A pure effort collapse would show the suspect stock falling too. This is the strongest single argument that the turn is genuine.
3. **Death backfill recession — now largely spent, which *strengthens* the death signal.** CFR climb 0.214 → 0.127 → **0.038 pt/day**. Last week I discounted ~half the death softening as bookkeeping; that discount now applies to at most a small residual. The reverse channel stays open: a reconciliation dump would print as death `reacceleration` (two precedents), which is why death `reacceleration` (0.13–0.14) is held marginally *above* the case value.
4. **Persistent column mislabelling** on 08-23 / 08-27 / 08-29 / **08-30** (§3). All repairs forced by monotonicity against mirror flanks; the flagged 08-30 row is excluded from every load-bearing estimate; three of the four "cases" values in the newest week come straight from the mirror.
5. **No publication gap** anywhere in 08-21 → 08-30 (SitReps n°99–108, ten consecutive numbers for ten consecutive days). Both complete Mon–Sun weeks pass the gapless-week test that falsified the 2026-08-11 false turn.
6. **No onset-date curve, no health-zone breakdown, no tests-performed series, no narrative text.** I cannot distinguish intensification in existing zones from extension into new ones, nor convert reporting-date to onset-date counts. Onset curves typically turn 1–2 weeks *before* reporting curves; if so the true onset peak was around **early August** and the epidemic is further into decline than the reporting curve shows. Conversely, extension into a fresh health zone is invisible here until it prints as `reacceleration`.
7. **Anchor lead.** The mirror anchor (08-28) is 4 days behind forecast_date; the newest datum (08-30, repaired) is 2 days behind. This is the **shortest anchor lag of any run in this series** (prior runs: 5, 7, 3 days), so right-truncation bites less than usual.

### 4.8 Framing: what "now" is, and what therefore counts as change

This is the biggest structural decision of the run, and it has **flipped** relative to 2026-08-25.

> **Anchor regime = decline.** Trailing-7 confirmed cases **69.6/day (08-28, mirror)**, down from a peak of 93.7/day on 08-17; **r ≈ −0.028 /day, Rt proxy ≈ 0.68, halving ≈ 25 days**; two consecutive negative weekly log-ratios; deaths matching at **r ≈ −0.029 /day**, trailing-7 **36.6/day** from 51.3.

Last week I explicitly refused to adopt a single negative week as the new baseline, because doing so on thinner evidence is what falsified the 2026-08-11 run. That refusal is no longer available: the negative signal is now **two complete gapless weeks long**, mirror-anchored, reproduced by three independent estimators, corroborated by a falling yield-per-suspect and by a death curve that has turned in step, and the 2-week window (which cannot be dominated by one week's noise) is now clearly negative at −0.0087/day.

Because the anchor is a decline, the meaning of each regime shifts, and I state the operational bands explicitly (trailing-7 daily confirmed-case rate and its slope at the horizon, measured over a gapless week):

| Regime | Operational band at the horizon |
|---|---|
| `continued_trend` | the current decline persists at broadly this pace: sustained r roughly in (−0.045, −0.015)/day; trailing-7 stepping down through ~55 (+1) → ~45 (+2) → ~35 (+3) → ~28 (+4) per day |
| `plateau` | the decline **stalls**: \|r\| ≤ ~0.006 /day sustained, trailing-7 pinned in ~55–70/day — a stalled epidemic on a persistent floor, a genuine and distinct Ebola state |
| `peak_decline` | the decline **steepens decisively** into terminal collapse: r < ~−0.05 /day, trailing-7 below ~30/day at +3/+4 (below ~45/day at +1), surviving a complete gapless week |
| `reacceleration` | the decline **reverses**: sustained r > ~+0.010 /day, trailing-7 back above ~85/day, whether from renewed transmission, geographic extension, or a backlog/reconciliation dump printing as a surge |

**Stated sensitivity, not buried.** A reader could instead argue that, since the curve has *already* peaked and is declining, the regime `peak_decline` ("a clear peak followed by sustained decline") simply **describes the current state**, in which case my `peak_decline` mass (0.10–0.22 on cases) belongs in `continued_trend` and DRC `any_substantial_change` drops by that amount at every horizon. Under the instruction that each horizon is a *net endpoint comparison versus now*, that reading collapses two distinct futures (gradual taper vs terminal collapse) into one, so I reject it — but the reader should know the choice is worth **0.10–0.22** of `any_substantial_change`. The robust quantities are: **P(the decline does not simply continue at its current pace)** = 0.45 / 0.52 / 0.58 / 0.62 on cases, and **P(downward, i.e. `continued_trend` + `peak_decline`)** = 0.65 / 0.63 / 0.61 / 0.60.

### 4.9 Balance of forces — DRC

**Toward the decline continuing (`continued_trend`, modal at every horizon):** a 14-day monotone fall in trailing-7 incidence (93.7 → 69.6/day on mirror data, −25.7 %); three independent slope estimators agreeing at **r = −0.028 ± 0.001 /day** (full series, artefact-excluded, mirror-only); a 2-week artefact-free window at −0.0087/day; two consecutive negative weekly log-ratios on **both** cases and deaths; yield per suspect-in-isolation down 21.6 % while the suspect stock hits a record high — the decline is not an effort collapse; a death curve that has turned in step and whose backfill confounder has faded (CFR climb 0.214 → 0.038 pt/day); ~5,945 confirmed cases implying real susceptible depletion and behaviour change in index health zones; ~3.5 months of accumulated response effort; and the shortest anchor lag of the series (4 days), so less right-truncation than usual. Epidemics with an established Rt ≈ 0.7 and a functioning response usually keep declining over a 1–4 week horizon.

**Toward a stall (`plateau`) — the largest single change-regime:** the 3-week window is still ≈ 0 (+0.0011/day) and the 4-week window still positive (+0.0068/day), so the long-run average is not yet declining; the **suspect pipeline is still expanding** (isolation stock at a record 896, +0.9 %/day) and the ~14,700-deep investigation backlog is unmonitorable; **recoveries are slowing** (30.3 → 25.4 → 21.2/day), suggesting strained clinical capacity rather than a winding-down response; and, decisively for mechanism, **Bundibugyo virus has no licensed vaccine or therapeutic** (Ervebo and the licensed monoclonals are Zaire-specific — a qualitative judgement, explicitly **not** an in-repo number), so the abrupt ring-vaccination-driven collapses seen in recent EBOV outbreaks are unavailable. Multi-chain Ebola epidemics in insecure, mobile settings characteristically decelerate onto a floor of hard-to-reach chains and **sit there**. Hence `plateau` rises across horizons (0.22 → 0.27): the longer the window, the more chance the taper meets its floor.

**Toward a steeper decline (`peak_decline`):** the trailing-7 slope, if simply extrapolated, reaches ~28/day by +4 — the boundary of the band; the onset-date curve probably turned 1–2 weeks before this reporting curve, so the true state may already be steeper than measured; and post-peak Ebola declines are often convex in log space once contact tracing catches up with a shrinking case load. Restrained at +1 (0.10) because 69.6/day must roughly halve within 9 days *and* survive a gapless week to qualify; rising to 0.22 by +4 where the lead time makes it mechanically reachable.

**Toward `reacceleration` (held flat at 0.13):** the right-truncation/backfill channel with two documented dumps in six weeks (+369 on 07-22, +172 on 08-09) is the dominant contributor — a single reconciliation could erase the apparent decline; the ~14,700 convertible investigation backlog whose monitoring column has been frozen 27 days; the record-high and still-growing isolation stock, which under the *pessimistic* reading is a queue of future confirmations rather than evidence of maintained effort; geographic extension invisible in a national-only series; and the possibility of response relaxation once decline is declared. Held flat rather than decaying because the artefactual channels do not weaken with lead time while the genuine-resurgence channel slowly strengthens.

**Resulting DRC-cases allocation.** `continued_trend` **0.55 → 0.48 → 0.42 → 0.38**: modal throughout, and highest at +1 where 9 days of momentum is hard to break. `plateau` **0.22 → 0.24 → 0.26 → 0.27**: the largest change-regime at every horizon, rising as the taper approaches its likely floor. `peak_decline` **0.10 → 0.15 → 0.19 → 0.22**: rising with lead time, restrained at +1. `reacceleration` **0.13** flat: artefact-dominated, lead-insensitive. `any_substantial_change` **0.45 / 0.52 / 0.58 / 0.62`.

**DRC deaths** carry uniformly **lower** change probability than cases at the same horizon (**0.40 / 0.47 / 0.53 / 0.58** vs **0.45 / 0.52 / 0.58 / 0.62**), respecting the case-to-death lag. Specific reasoning: (i) the case decline that began ~08-17 has **not yet propagated** into deaths at 1–3 weeks' lag, so the death curve has a *committed* downward push through mid-September regardless of what transmission does now — that raises death `continued_trend` at +1/+2 relative to cases; (ii) the **1,756-case unresolved pool, still growing at +0.8 %/day and committing ~845 deaths**, mechanically resists a *steeper* death decline, so death `peak_decline` (0.08 → 0.20) sits below the case value at every horizon; (iii) death `plateau` (0.18 → 0.25) is likewise below cases at short horizons because the pool guarantees a continuing stream of deaths rather than an abrupt levelling; (iv) death `reacceleration` is held **slightly above** the case value at +1 (0.14 vs 0.13) because deaths carry an extra artifact channel — backfill/CFR reconciliation dumps, two precedents — that cases do not, while the death *total* stays below the case total at every horizon.

---

## 5. Uganda — dynamics read, with arithmetic

### 5.0 A fifth consecutive run with no new dated data — and the testing counter has re-frozen

`numerical_data_uganda_cases.csv` is byte-unchanged: 66 rows, ending 2026-07-28. `numerical_data_uganda_numerical_values.csv` is **byte-identical to the prior run**, including `total_persons_tested` = **3525**. `dashboard_updated_relative` has moved "28 days ago" → **"Updated 35 days ago"**.

Last week's +1043-test increment (2482 → 3525, positivity falling 0.81 % → 0.57 %) was the first new Uganda evidence in four runs and lowered `reacceleration`. **It has not been followed by a second increment.** The prior run's leading indicator #10 said explicitly: *"tests freezing again at 3525 ⇒ re-fire the 'unmonitored' concern."* That trigger has fired. I therefore do not extend last week's confidence gain, and I let `reacceleration` grow with lead time rather than shrink.

### 5.1 Cases

Cumulative = 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days** in the dated series, and the live cumulative of 20 (re-stamped onto the 07-28 row) implies the zero run continues to ~forecast_date. Weekly new cases: week ending 06-21 = 20 − 19 = **1**; every Mon–Sun week from 22 Jun through 30 Aug = **0**. r is not estimable from a run of zeros.

**Elapsed-time arithmetic, which needs no dashboard refresh:** last case confirmed **2026-06-21**; forecast_date 2026-09-01 is 9 (remainder of June) + 31 (July) + 31 (August) + 1 = **72 days** later. At a ~14-day generation interval that is 72/14 = **5.1 generation intervals** with no descendant, consistent with in-country **Rt ≈ 0**. It is **51 days beyond** the maximum ~21-day incubation period and **30 days past** the 42-day two-incubation-period clock from last confirmation (expired 2026-08-02).

Corroborating snapshot indicators (all unchanged): `active_contacts_under_follow_up` = **0**; contacts completed 821 / listed 831 = **98.8 %** cleared; `current_admissions` = **0**; alerts verified 594 / total 604 = **98.3 %** worked; 18 recoveries + 2 deaths = 20 = **all cases resolved**. Cumulative positivity 20/3525 = **0.57 %**. **Read: quiescent; the chain is interrupted.**

A formal end-of-outbreak declaration inside the window would be **administrative, not a curve-shape change**, and is scored `continued_trend`.

### 5.2 Deaths

`cumulative_deaths` = **2** against 20 cases (CFR 2/20 = **10 %**) and 18 recoveries — **zero unresolved cases** that could yield a further death. A new Uganda death requires a new infection first, then a further ~1–3 weeks. **Read: flat with no pipeline whatsoever.**

### 5.3 Confounders — Uganda

- **The anchor is 40–61 days ahead of the horizons**, versus 9–30 days for DRC. A newly detected Uganda case could already exist unpublished at forecast_date, and the dashboard has not moved in 35 days.
- **Testing counter re-frozen at 3525.** The single piece of live evidence that partly retired the "effectively unmonitored" concern has not repeated. 3525 cumulative tests is a modest denominator, and with active contacts at 0 and 98.8 % of contacts discharged, the contact-tracing apparatus that produced June's zeros is largely stood down. A low-level missed chain would be harder to see now than in June. This is the main reason `reacceleration` is not floored near zero.
- **Importation hazard: still substantial, but now clearly *falling*.** 15 of 20 Uganda cases were imported (local:imported = 5:15) and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) documents heavy cross-border movement. DRC incidence has fallen from **93.7/day (08-17) to 69.6/day (08-28)**, so the per-day importation pressure through the window is roughly **26 % lower** than at the last run and falling further. This is a genuine downward force on Uganda `reacceleration`, offsetting the frozen-testing concern and the 7 extra days of lead.
- **Definitional care at exactly zero.** `plateau` ("levelled off relative to now") is near-degenerate with `continued_trend` at zero, so I reserve it for a distinct real state: **sporadic low-level non-zero incidence** — an isolated importation or two establishing a flat non-zero floor without sustained onward transmission. `peak_decline` is near-impossible below zero (a small cluster stamped out within the window nets to `plateau` under the endpoint rule), so it is held at a **0.01** floor rather than 0.00.

### 5.4 Balance of forces — Uganda

Quiescence is now extremely well established: 0 active contacts, 0 admissions, all 20 cases resolved, **72 days ≈ 5.1 generation intervals** since the last confirmation, 98.8 % of contacts through 21-day follow-up, the 42-day clock expired 30 days ago, cumulative positivity 0.57 %. `continued_trend` is strongly modal at **0.88 / 0.86 / 0.84 / 0.82**.

Compared **per unit lead time** with last week (0.87 at lead 40, 0.85 at lead 47 → now 0.88 at lead 40, 0.86 at lead 47), this is a marginal *increase* in confidence: 7 more days of elapsed quiescence plus a ~26 % fall in DRC importation pressure slightly outweigh the re-frozen testing counter and the 35-day-stale dashboard. The absolute numbers still decay across horizons because the leads are longer (40–61 days).

The only meaningful change channel is `reacceleration` (**0.06 / 0.08 / 0.09 / 0.11**), and it remains almost entirely **exogenous**: re-importation from a still-large (if declining) DRC epidemic across a busy border, plus reduced contact-tracing sensitivity. It stays modest because importation of a *case* is considerably more likely than **renewed sustained transmission**, and only the latter qualifies. `plateau` gets **0.05–0.06** (the sporadic-importation floor), `peak_decline` **0.01**.

**Uganda deaths** are held strictly and substantially below cases (**0.03 / 0.05 / 0.07 / 0.09** vs 0.12 / 0.14 / 0.16 / 0.18): with **zero unresolved cases**, a death-curve change needs a new infection *plus* the 1–3-week case-to-death lag, which consumes most of even the 40-day +1 lead. Death `reacceleration` starts at 0.01 and reaches only 0.06 by +4.

---

## 6. Leading indicators to watch (would move this forecast most)

1. **Whether the complete Mon–Sun week 31 Aug–06 Sep prints gaplessly, and at what rate.** Trailing-7 continuing down through **~55/day** ⇒ decline confirmed; keep or raise `continued_trend`. Stalling in **65–72/day** for 5+ days ⇒ move mass into `plateau`. Below **~45/day** ⇒ move sharply into `peak_decline`. Back above **~85/day** ⇒ the decline was right-truncation; move to `reacceleration`. Any single day > ~250 is a reconciliation dump, **not** a turn.
2. **Whether the mirror backfills case values for 08-23, 08-27, 08-29 and repairs 08-30.** If 08-30 confirms at **6100**, the −0.029/day slope stands as measured. If the backfilled values come in *above* my interpolations, the recent decline is partly right-truncation and `reacceleration`/`plateau` should rise by ~0.05.
3. **Isolation prevalence (`national_suspected_cases_in_isolation`, record 896 at 08-28, +0.9 %/day).** The pivotal ambiguity. Sustained above **~950** with confirmations still falling ⇒ yield is collapsing, decline is genuine, raise `peak_decline`. A fall below **~700** *alongside* falling confirmations ⇒ effort is winding down and the decline is partly artefactual ⇒ raise `plateau`/`reacceleration`.
4. **Apparent CFR (48.14 %, climb down to 0.038 pt/day).** If it flattens to ≈ 0, the death series becomes a clean transmission signal and its −0.029/day can be taken at face value ⇒ death `continued_trend` up. A renewed steep climb ⇒ backfill resumed ⇒ raise death `reacceleration` and discount death signals in both directions.
5. **Unresolved pool (1756 at 08-28, still +0.8 %/day; resolution now 80 % of incidence).** The pool must **stop growing** before a steep death decline is possible. A pool that flattens or falls at the next run would justify raising death `peak_decline` at +2/+3 by ~0.05–0.08 and is the single best early warning on the death side.
6. **The frozen columns: `national_suspected_cases_under_investigation` (13393 at 08-04, now 27 days stale) and `national_cumulative_suspected_cases` (08-04).** If the mirror resumes these, the effort/yield decoupling test — the strongest artifact-vs-reality discriminator available — becomes usable again and would largely settle indicator 3.
7. **Weekly log-ratio trajectory.** Cases **+0.100 → −0.126 → −0.091**; deaths **+0.173 → −0.159 → −0.134**. A **third** consecutive negative on both ⇒ the decline is entrenched; consider moving 0.05 from `plateau` into `continued_trend`/`peak_decline`. A return above **0** ⇒ this was a two-week reporting trough; restore `reacceleration`.
8. **Recoveries (21.2/day, down from 25.4 and 30.3) and recovered share (22.3 %).** Continued slowing argues clinical capacity is strained and supports `plateau` over `peak_decline`.
9. **Further entries in `outdated_INSP_reports.csv`** (still 3 for a third run) — any new supersession means a retrospective revision is in flight and the recent block is unsafe.
10. **Uganda: any non-zero `new_confirmed_cases`; `total_persons_tested` moving off 3525; `active_contacts_under_follow_up` off 0; `dashboard_as_of_date` advancing past 2026-07-28.** One new case ⇒ move mass from `continued_trend` to `plateau`; a second-generation *local* case ⇒ move decisively to `reacceleration`. Tests resuming with cases held at 20 ⇒ lower `reacceleration` by ~0.02; a third consecutive freeze ⇒ raise it by ~0.02.

---

## 7. Prior-vs-now delta (what changed and why)

| Cell | Prior (2026-08-25) | Now (2026-09-01) | Driver |
|---|---|---|---|
| DRC anchor | 2026-08-20, 5375 / 2557 (mirror) | **2026-08-28, 5945 / 2862 (mirror)** | Mirror advanced 8 days and backfilled 08-22 exactly as the prior run's repair predicted |
| DRC case regime | "plateau arriving: ~86–87/day, r −0.008/day over one gapless week" | **"declining: trailing-7 93.7 → 69.6/day, r −0.028/day over two gapless weeks, Rt ≈ 0.68, halving ≈ 25 d"** | Trailing-7 fell monotonically for 14 days; three estimators agree; two consecutive negative weekly log-ratios; 2-week window now −0.0087/day |
| DRC cases `continued_trend` | 0.35 / 0.30 / 0.28 / 0.26 (meaning "slow growth resumes") | **0.55 / 0.48 / 0.42 / 0.38** (meaning "**the decline persists**") | The reference regime itself flipped from growth to decline; the number is not comparable to last week's without that relabelling |
| DRC cases `plateau` | 0.36 / 0.35 / 0.31 / 0.28 | **0.22 / 0.24 / 0.26 / 0.27** | The plateau *happened and was passed*; forward-looking `plateau` now means the decline stalls on a floor, which becomes likelier with lead time (hence the reversed slope) |
| DRC cases `peak_decline` | 0.16 / 0.23 / 0.29 / 0.35 | **0.10 / 0.15 / 0.19 / 0.22** | The prior run's `peak_decline` largely *realised*; the label now denotes a further decisive **steepening** beyond r = −0.028/day, a higher bar |
| DRC cases `reacceleration` | 0.13 / 0.12 / 0.12 / 0.11 | **0.13 flat** | Right-truncation risk on a fresh decline replaces backlog-conversion as the leading channel; net roughly unchanged, no longer decaying |
| DRC cases `any_substantial_change` | 0.65 / 0.70 / 0.72 / 0.74 | **0.45 / 0.52 / 0.58 / 0.62** | Mechanical: the anticipated change has occurred and is now the baseline, so the probability of a *further* change is lower |
| DRC deaths `any_substantial_change` | 0.57 / 0.64 / 0.68 / 0.71 | **0.40 / 0.47 / 0.53 / 0.58** | Same relabelling; plus the CFR climb collapsing 0.127 → 0.038 pt/day removes the backfill discount and makes the death decline a credible persistent regime |
| Uganda cases | 0.11 / 0.13 / 0.15 / 0.17 (leads 33–54) | **0.12 / 0.14 / 0.16 / 0.18** (leads 40–61) | Slightly *lower per unit lead*: +7 days quiescence (72 d ≈ 5.1 generations) and DRC importation pressure down ~26 %, partly offset by testing re-freezing at 3525 |
| Uganda deaths | 0.03 / 0.05 / 0.07 / 0.09 | **0.03 / 0.05 / 0.07 / 0.09** | Unchanged; still zero unresolved cases ⇒ no death pipeline at all |

**Methodological note.** The gapless-week rule adopted at 2026-08-18 is what disciplines this escalation. The 2026-08-11 false turn had a partial, a corrupt and an absent SitRep inside its window. This decline sits on **SitReps n°99–108, ten consecutive numbers for ten consecutive days**, with the majority of governing endpoints from the authoritative mirror, and it is reproduced by an artefact-free 2-week window. The rule is being *applied*, not abandoned.

---

## 8. Key uncertainties

- **Right-truncation is now the dominant risk.** A fresh decline measured on reporting-date data can be partly deferred accrual. Two catch-up dumps are documented in this very series. Mitigated by the 14-day length, mirror sourcing, tight dispersion and no supersessions in flight — but if a dump lands, `reacceleration` at 0.13 will look too low.
- **Effort vs transmission cannot be tested directly.** The `under_investigation` column has been frozen 27 days. My substitute — confirmations per suspect-in-isolation, down 21.6 % against a record-high suspect stock — is a weak proxy confounded by length-of-stay and bed capacity. It is the load-bearing evidence that the decline is real, and it is not strong evidence.
- **My two semi-independent checks now *agree* with the case curve for the first time** (yield falling, CFR climb nearly stopped), whereas last week they disagreed. That agreement is why I moved as far as I did — but it also means a single reversal in either would materially change the picture.
- **The unresolved pool is still growing** (1756, +0.8 %/day, ~845 committed deaths at 48.1 % CFR), and the implied ~30-day mean residence suggests the recovered column lags, so "committed deaths" is soft in both directions. This is the main reason death `peak_decline` is capped below cases.
- **Which reference regime "now" is** (§4.8). Scoring `peak_decline` as *already realised* rather than as a further steepening moves DRC `any_substantial_change` down by 0.10–0.22 at every horizon. This is the largest single judgement in the forecast and is stated rather than buried. The robust quantities are P(not a simple continuation) and P(net downward) = `continued_trend` + `peak_decline` = 0.65 / 0.63 / 0.61 / 0.60 on cases.
- **`plateau` versus `continued_trend` boundary.** With the anchor at r = −0.028/day, "the taper stalls" and "the decline continues" are separated by ~0.02/day — comparable to the measurement spread across my estimators. Their **sum** (0.77 / 0.72 / 0.68 / 0.65 on cases) is far more robust than either alone.
- **The 08-30 row is corrupt** and three case values in the newest week are missing. Every load-bearing estimate was recomputed without them and the answer did not change — but the daily texture of 24–30 Aug is only partly visible.
- **No onset-date curve, no geographic granularity, no tests-performed series, no DRC positivity series.** Onset curves typically turn 1–2 weeks before reporting curves, so the true state may already be steeper than measured and `peak_decline` at +3/+4 may be too low. Conversely, extension into a new health zone is invisible until it prints as `reacceleration`.
- **Uganda's dated series is five runs stale** and the one live field that moved last week has re-frozen. The 0.82–0.88 `continued_trend` rests on elapsed time and resolved-case arithmetic, not on current surveillance output.
- **Uganda's 42-day clock expired 30 days ago.** A formal declaration inside the window may remove Uganda from scope on future runs; that is administrative, not a regime change, and is scored `continued_trend` here.

---

## 9. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 16 cells: DRC cases 0.55+0.45, 0.48+0.52, 0.42+0.58, 0.38+0.62; DRC deaths 0.60+0.40, 0.53+0.47, 0.47+0.53, 0.42+0.58; Uganda cases 0.88+0.12, 0.86+0.14, 0.84+0.16, 0.82+0.18; Uganda deaths 0.97+0.03, 0.95+0.05, 0.93+0.07, 0.91+0.09. **All = 1.00** ✓
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: DRC cases 0.22+0.10+0.13=0.45, 0.24+0.15+0.13=0.52, 0.26+0.19+0.13=0.58, 0.27+0.22+0.13=0.62 ✓; DRC deaths 0.18+0.08+0.14=0.40, 0.22+0.12+0.13=0.47, 0.24+0.16+0.13=0.53, 0.25+0.20+0.13=0.58 ✓; Uganda cases 0.05+0.01+0.06=0.12, 0.05+0.01+0.08=0.14, 0.06+0.01+0.09=0.16, 0.06+0.01+0.11=0.18 ✓; Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.02=0.05, 0.02+0.01+0.04=0.07, 0.02+0.01+0.06=0.09 ✓
- **Deaths change ≤ cases change at each horizon:** DRC 0.40≤0.45, 0.47≤0.52, 0.53≤0.58, 0.58≤0.62 ✓; Uganda 0.03≤0.12, 0.05≤0.14, 0.07≤0.16, 0.09≤0.18 ✓
- All probabilities in [0,1]; **no 0.00 and no 1.00 anywhere** ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; **no monotonicity imposed** — DRC `reacceleration` is flat across horizons for cases and *declines* then flattens for deaths, while `plateau` and `peak_decline` rise; DRC cases `plateau` now *rises* across horizons where last week it fell, because the meaning of the regime changed with the anchor ✓
- Row count: 2 metrics × 5 events × 4 horizons = **40 per country** × 2 countries = **80 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Anchors and leads: DRC **2026-08-28** (5945 cases / 2862 deaths, INRB-UMIE mirror), `days_from_anchor` 9/16/23/30; Uganda **2026-07-28** (20 cases / 2 deaths), 40/47/54/61 ✓
- Horizon week-endings are Sundays (verified from `dashboard_as_of_text` "Tuesday, 28 July 2026" ⇒ 2026-09-01 is a Tuesday, corroborated by `dashboard_updated_relative` "Updated 35 days ago", and by the newest DRC row 2026-08-30 being a Sunday): **2026-09-06 / 09-13 / 09-20 / 09-27**, all on/after forecast_date ✓
- **Excluded / repaired rows flagged (§3):** 2026-08-06 corrupt and excluded; 08-05 partial; 08-07 absent; deaths↔recovered mislabelling repaired on 08-12/13/14 and 08-18; cases↔deaths mislabelling repaired on 08-21; cases missing on 08-23 / 08-27 / 08-29 with deaths+recovered recovered from the mislabelled slots; **08-30 (the flagged last row) read as cases = 6100 with the value 39 discarded, and every headline estimate recomputed both without it and mirror-only** — r = −0.0289 / −0.0276 / −0.0281 per day respectively ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `reasoning/2026-08-25_turning-point-forecast.md`. The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §4.9 ✓
