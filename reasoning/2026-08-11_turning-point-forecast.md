# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-11 (Tuesday; supplied by run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-08-11.csv` (80 data rows + header; 40 rows/country. No `_v2` suffix needed — `Glob forecasts/turning_points/*` returned only `2026-07-28.csv` and `2026-08-04.csv`)
**Prior companion:** `reasoning/2026-08-04_turning-point-forecast.md` — used as a **prior to update, not to copy**. Its headline ("two flat weeks; nascent plateau; `plateau` carries the largest change-mass") is now **superseded**: six new DRC days show incidence stepping *down* off that plateau, so the reference regime itself has moved and `peak_decline` becomes the largest single change-regime by +2. See §6 for the explicit delta and §3.6 for the reframing that this forces.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

`Glob data/**/*` returns exactly six files; all six were read.

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-deaths / suspects-in-isolation / suspects-under-investigation, daily, 2026-05-14 → **2026-08-08** (78 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data mirror of INSP/RDC SitReps). Mirror `latest_date` = **2026-08-08** for cases (**4209**), deaths (**1916**), recovered (**828**), isolation (**595**), all with `downloaded_this_run: true`. Suspected-cases and under-investigation mirrors stop at **2026-08-04** (270; 13393); suspected-deaths mirror is stale at **2026-07-11** (91). `insp_fallback` for **2026-08-07** has `values: {}` (parse failed → no 08-07 row). `insp_gap_fallbacks` document the **2026-08-06** and **2026-08-05** rows and the earlier 07-24 / 07-21 / 07-14 / 07-12 fills |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **unchanged from the prior run** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots, still only **2026-07-21 and 2026-07-28**, byte-identical (cases 20, deaths 2, recoveries 18, admissions 0, active contacts 0, contacts completed 821 / listed 831, imported 15, local 5, alerts verified 594 / total 604, tested 2482, travellers screened 5465, inbound 2105, outbound 1714) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` still **2026-07-28**, `case_series_end` 2026-07-28, `case_series_rows` 66, latest cases 20, tested 2482 — but `dashboard_updated_relative` has moved from "Updated 7 days ago" (prior run) to **"Updated 10 days ago"** |
| `data/processed/outdated_INSP_reports.csv` | 3 INSP SitReps superseded (2026-06-01 n°18, 2026-07-02 n°49 moved 2026-07-24; 2026-05-19 moved 2026-07-28) — in-repo proof this series is retrospectively revised |

**Source authority / reconciliation.** DRC has one authoritative chain (INSP SitReps → INRB-UMIE mirror); no aggregator to down-weight. The mirror's `latest_value`s at 2026-08-08 (4209 / 1916 / 828 / 595) match the final CSV row exactly. One genuine **disagreement to reconcile**: the prior run recorded `national_suspected_cases_under_investigation` = **14466** at 2026-08-02 (taken from an INSP PDF-grid fallback); the mirror now carries **14050** for that same date. I take the mirror value (14050) as the more authoritative, maintained INSP-derived series and treat the earlier 14466 as a superseded grid parse — and I log the discrepancy as direct evidence of revision in this column. Uganda has a single source (national dashboard). I did not mix countries, and every weekly figure below is a difference of the *same* daily cumulative series — no weekly/daily mixing.

**Calendar / week-ending verification.** `numerical_data_uganda_metadata.json` states **2026-07-28 = Tuesday**. Therefore 2026-08-02 and 2026-08-09 are Sundays, and forecast_date 2026-08-11 is a Tuesday (consistent with the run context). Sunday week-endings are corroborated by the DRC series' own reporting rhythm. The first Sunday week-ending **on/after 2026-08-11** is **2026-08-16**.

**Horizons:** +1 = **2026-08-16**, +2 = **2026-08-23**, +3 = **2026-08-30**, +4 = **2026-09-06**.
`days_from_anchor`: DRC (anchor 2026-08-08) = **8 / 15 / 22 / 29**; Uganda (anchor 2026-07-28) = **19 / 26 / 33 / 40**.

---

## 2. Countries included / excluded

**Included — DRC.** Active, large transmission. **Anchor 2026-08-08: 4209 cumulative confirmed cases, 1916 confirmed deaths** (mirror latest, corroborated by metadata).

**Included — Uganda.** **Anchor 2026-07-28: 20 cumulative confirmed cases, 2 deaths.** `local_cases` = 5 documents onward in-country transmission, so this is *not* a single imported/recovered case and cannot be excluded on that ground. But all 20 are resolved (18 recoveries + 2 deaths), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28. A **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is `reacceleration`.

**Excluded.** No third country appears anywhere in `data/processed/`, so there is no single-imported-recovered-case country to exclude on this run. Uganda's own 15 `imported_cases` are importations *into* an included country and are not grounds for exclusion (5 local cases followed).

---

## 3. DRC — dynamics read, with arithmetic

All figures are differences of cumulative columns in `DRC_numerical_data_daily.csv`. Because the columns are cumulative, calendar gaps lose no counts provided both window endpoints exist.

### 3.0 Two rows must be handled before any arithmetic

1. **The 2026-08-06 row is corrupt and is excluded.** It reads `5, 53, 3, 4, ·, 2` — cumulative confirmed cases cannot fall from 3973 (08-04) to 5. `insp_gap_fallbacks` in the metadata confirms this row is a grid parse of SitRep n°84 (`SITREP_MVEBDB_084_060826.pdf`) that captured non-cumulative cells. **Any naive daily-difference computation over this row is meaningless**; I difference around it.
2. **2026-08-05 is partial** (only `national_suspected_cases_under_investigation` = 14673, from SitRep n°83) and **2026-08-07 is absent** (`insp_fallback` for 08-07 has `values: {}`). So the last four days of case/death accrual are visible only as a single 08-04 → 08-08 block.

Data quality is therefore **worse this week than last**: one corrupt row, one absent day, one partial day, and one confirmed revision (investigations at 08-02). This materially raises the artifact weight I place on the apparent downturn.

### 3.1 Weekly new confirmed cases, Mon–Sun weeks

| Week (Mon–Sun) | Arithmetic | New confirmed cases | per day |
|---|---|---|---|
| W−4 06–12 Jul | 1963 − 1624 | 339 | 48.4 |
| W−3 13–19 Jul | 2423 − 1963 | 460 | 65.7 |
| W−2 20–26 Jul | 3262 − 2423 | **839 raw** | 119.9 raw; **78.3 excl. 07-22** |
| W−1 27 Jul–02 Aug | 3802 − 3262 | **540** | **77.1** |
| **W0 03–08 Aug (6 of 7 days)** | 4209 − 3802 | **407** | **67.8** |

Sum check: 460 + 839 + 540 + 407 = 2246 = 4209 − 1963 ✓

The 2026-07-22 dump is unchanged from the prior run's diagnosis (+369 cases and +236 deaths in one day against neighbours of 50–125 and 32–51; 44 % of that week's cases, 50 % of its deaths). I again avoid it entirely by working in **per-day rates excluding 07-22** rather than imputing: non-07-22 increments in W−2 were 50, 63, 68, 102, 125, 62 → 470/6 = **78.3/day**.

**W0 daily detail:** 08-03 **+72** (3874−3802), 08-04 **+99** (3973−3874), then 08-04 → 08-08 = 4209 − 3973 = **236 over 4 days = 59.0/day**. Total 72 + 99 + 236 = 407 ✓.

### 3.2 Growth rate, doubling/halving time, Rt proxy — cases

- **Latest step (W0 vs W−1, per-day):** 67.8 / 77.1 = **0.879** → r = ln(0.879)/7 = (−0.1286)/7 = **−0.0184 /day** → halving time ln2/0.0184 = **37.7 d**; Rt ≈ exp(−0.0184 × 14) = **0.77**
- **Sharpest sub-window (most truncation-exposed):** last-4-day block 59.0/day vs W−1 77.1/day → 0.765 over ~7 d → r = **−0.0382 /day**, Rt ≈ exp(−0.535) = **0.59**
- **Two-week artifact-free cross-check:** 20 Jul–02 Aug excluding 07-22 = (839 − 369) + 540 = 1010 over 13 days = **77.7/day**, versus W0 **67.8/day** → ratio **0.873**, same −1.8 %/day signal
- **3-week span (W−3 → W0):** 67.8 / 65.7 = 1.032 over 21 d → r = 0.0315/21 = **+0.0015 /day** → Td ≈ 460 d; Rt ≈ **1.02** (flat)
- **4-week span (W−4 → W0):** 67.8 / 48.4 = 1.401 over 28 d → r = 0.3372/28 = **+0.0120 /day** → Td = **57.6 d**; Rt ≈ exp(0.168) = **1.18**
- **30-day cumulative (1830 on 07-09 → 4209 on 08-08):** ratio 2.300 → r = 0.8329/30 = **+0.0278 /day**, Td 25 d — retained only as the slowest-moving estimator; a cumulative ratio structurally lags incidence and says least about the current regime

**Read: DRC cases have stepped off the plateau into an early, not-yet-established decline.** The rate sequence is **48.4 → 65.7 → 78.3 → 77.1 → 67.8** cases/day. One week flat, then a −12 % week, with the final four days at 59.0/day (−24 % versus the late-July peak rate). Over three weeks the curve is flat (Rt ≈ 1.02); over four weeks it is still mildly growing (Rt ≈ 1.18). The prior run's leading indicator #1 ("if dailies break below ~45/day for 4+ days, shift decisively to `peak_decline`") has **not** been met — 59.0/day is a downtick, not a collapse — so a decisive `peak_decline` call is premature, but its milder branch ("stay in the 50–80 band ⇒ firm the plateau and mark up `peak_decline` at +2/+3") has resolved and is acted on below.

### 3.3 Growth rate, doubling/halving time — deaths

| Week (Mon–Sun) | Arithmetic | New confirmed deaths | per day |
|---|---|---|---|
| W−4 06–12 Jul | 719 − 521 | 198 | 28.3 |
| W−3 13–19 Jul | 967 − 719 | 248 | 35.4 |
| W−2 20–26 Jul | 1437 − 967 | **470 raw** | **39.0 excl. 07-22** (234/6) |
| W−1 27 Jul–02 Aug | 1707 − 1437 | **270** | **38.6** |
| **W0 03–08 Aug (6 days)** | 1916 − 1707 | **209** | **34.8** |

W0 daily detail: 08-03 **+44** (1751−1707), 08-04 **+50** (1801−1751), 08-04 → 08-08 = 1916 − 1801 = **115 over 4 days = 28.75/day**. Total 209 ✓.

- **Latest step:** 34.8 / 38.6 = **0.903** → r = ln(0.903)/7 = **−0.0146 /day** → halving time **47.6 d**; Rt-equivalent ≈ exp(−0.204) = **0.82**
- **3-week span:** 34.8 / 35.4 = 0.983 over 21 d → r = **−0.0008 /day** (flat)
- **4-week span:** 34.8 / 28.3 = 1.230 over 28 d → r = 0.2070/28 = **+0.0074 /day** → Td = **93.7 d**; Rt-equiv **1.11**

**Read: deaths are tracking cases down, ~1 week behind and more gently** (−1.5 %/day versus −1.8 %/day; sequence 28.3 → 35.4 → 39.0 → 38.6 → 34.8). The gentler slope is exactly what the case-to-death lag plus the unresolved pool predict.

### 3.4 Corroborating series (semi-independent of the confirmed-case count)

- **Isolation prevalence** (`national_suspected_cases_in_isolation`, a stock, so a true prevalence proxy): 773 (07-25) → 707 (08-02) → 717 (08-03) → 674 (08-04) → **595 (08-08)**. 595/707 = 0.842 over 6 d → r = **−0.0287 /day**; 595/773 over 14 d → r = ln(0.7697)/14 = **−0.0187 /day**. The 14-day figure (**−1.87 %/day**) matches the confirmed-incidence figure (**−1.84 %/day**) almost exactly — **two semi-independent series declining at the same rate**, which is the strongest pro-turn evidence in this dataset.
- **Investigation volume** (`national_suspected_cases_under_investigation`): 8382 (07-13) → 12010 (07-25) → 14050 (08-02) → 14300 (08-03) → 13393 (08-04) → **14673 (08-05)**. 14673/12010 over 11 d → r = ln(1.2217)/11 = **+0.0182 /day**. So **effort is still expanding at ~+1.8 %/day while confirmations run at −1.8 %/day** — the decoupling the prior run flagged (then +2.3 % vs 0 %) has **widened**. Caveat: this column is non-monotone (14300 → 13393 → 14673) and demonstrably revised (14466 → 14050 at 08-02), so I use its **direction only** and compute **no** yield ratio from its increments.
- **Apparent CFR among confirmed:** 1707/3802 = **44.9 %** (08-02) → 1916/4209 = **45.5 %** (08-08): +0.6 pt in 6 d = **0.10 pt/day**, versus 0.13 pt/day the prior week and 0.8 pt/day in late July. The death-backfill wave from 07-22 is essentially worked through, so the death series is now interpretable as transmission signal.
- **Recoveries:** 727 (08-02) → 828 (08-08) = +101 in 6 d = **16.8/day** (versus 19.5/day over the preceding 8 d). Recovered share 828/4209 = **19.7 %** (was 19.1 %).
- **Unresolved pool:** 4209 − 1916 − 828 = **1465** confirmed cases neither dead nor recovered (1368 at 08-02, 1224 at 07-25) — **still growing**. At ~45 % apparent CFR this pool guarantees substantial further death accrual regardless of new cases, and is the single strongest argument for `continued_trend` on **deaths** at +1/+2.

### 3.5 Confounder assessment — DRC

1. **Right-truncation is the dominant threat to the downturn read, and it is worse than last week.** The whole −12 % week rests on 4209 at 08-08 being complete, and on a *four-day block* (236 cases, 115 deaths) reconstructed across one corrupt row (08-06), one absent day (08-07) and one partial day (08-05). That block prints 59.0 cases/day — precisely where lab-confirmation lag and incomplete SitReps would show up. `outdated_INSP_reports.csv` proves SitReps get superseded, and this run has already caught one revision (investigations at 08-02: 14466 → 14050). **If 08-05 → 08-08 is backfilled upward, the downturn shrinks from −12 % toward zero and W0 is simply a third flat week.** This is why `continued_trend` remains the modal single bucket at +1 and why `peak_decline` is not pushed above ~0.23 at +1.
2. **The 07-22 dump is now upstream of the comparison window, which helps.** Last week's key ratio depended on median-imputing 07-22; this week's key ratio (W0 vs W−1) does **not** touch W−2 at all. The prior run's ±0.75–1.25 band on the latest WoW ratio therefore **narrows** to roughly **0.80–1.00** — the residual uncertainty is truncation, not imputation. This is a real gain in inferential quality and is why change-mass concentrates in `peak_decline` rather than being spread over `plateau` as it was last week.
3. **Effort/yield decoupling argues the deceleration is genuine, not ascertainment-driven.** Investigations +1.8 %/day against confirmations −1.8 %/day (§3.4). If the flattening were a testing/ascertainment ceiling, effort and confirmations would move together; they are moving in opposite directions.
4. **Falling isolation prevalence is now less ambiguous than last week.** 773 → 595 (−23 % in 14 d) *while* investigation volume rose ~22 % is hard to explain as a capacity contraction (a capacity cap would flatten confirmations *and* keep isolation beds full). Read as genuinely fewer suspects meeting isolation criteria — i.e. lower true incidence. Residual risk: a deliberate tightening of isolation criteria or a bed-management change would look identical, and the repo has no lab-throughput or tests-performed series for DRC to settle it.
5. **A ~14,700-deep investigation backlog remains a live reacceleration-artifact channel.** A single throughput expansion or reconciliation SitRep can convert a slice of that backlog into confirmations, printing as `reacceleration` with no transmission change. Combined with demonstrated supersession, this keeps `reacceleration` at a 0.11–0.12 floor at every horizon.
6. **Mislabelled/stale columns, unchanged from prior runs.** `national_cumulative_suspected_cases` is non-monotone (…340 → 275 → 301 → 270), so despite its name it is a periodic count, not a cumulative — I derive **no** test-positivity series from it. `national_cumulative_suspected_deaths` is stale (mirror `latest_date` 2026-07-11) and unusable for current dynamics.
7. **No onset-date curve, no health-zone breakdown, no narrative text.** I cannot distinguish intensification in existing zones from extension into new ones, nor convert reporting-date to onset-date counts. Onset curves typically turn 1–2 weeks *before* reporting curves, so a real inflection may be further along than the reporting-date series shows — an argument that my +3/+4 `peak_decline` could be too low.

### 3.6 Framing: what "now" is, and what therefore counts as change

**This is the single largest structural choice in the DRC numbers, and it moved this week.** Last week I scored "now" as the multi-week growth regime (Rt ≈ 1.30) and therefore counted a confirmed level-off as `plateau` (a change). The new data make that reference indefensible: three consecutive week-equivalents at 78.3 → 77.1 → 67.8/day, a 3-week Rt of 1.02, and an isolation prevalence falling at −1.9 %/day. I therefore reset the reference:

> **Anchor regime = flat-to-gently-declining incidence around 60–70 confirmed cases/day, r ≈ −0.018 /day (Rt proxy ≈ 0.77 on the last step, ≈ 1.02 over three weeks).**

Endpoint bands used to classify each horizon:

| Regime | Operational band at the horizon |
|---|---|
| `continued_trend` | the same slow erosion persists — sustained r roughly in (−0.035, +0.010)/day; no established post-peak descent, no marked re-acceleration |
| `peak_decline` | clearly established sustained decline, r < ~−0.035 /day (halving < ~20 d) — the downturn consolidates |
| `plateau` | the erosion **stalls**: r ≈ 0 ± 0.008 /day sustained, incidence pinned at a level (a stalled epidemic with persistent chains — a genuine and distinct Ebola state) |
| `reacceleration` | sustained r > +0.015 /day (WoW ratio > ~1.11), whether from renewed transmission, geographic extension, or a backlog conversion printing as a surge |

**Consequence for comparability:** because "gentle decline continues" is now inside `continued_trend`, what counted as *change* last week (a level-off) is partly baked into *now*. So `any_substantial_change` for DRC cases moves only modestly (0.52→0.55 at +1), while its **composition** changes a lot: `plateau` mass roughly halves and `peak_decline` roughly quadruples at +1. Readers who prefer to score the anchor as an *established* decline would reclassify some of my `peak_decline` mass into `continued_trend`, lowering DRC `any_substantial_change` by ~0.10–0.15 at each horizon; readers who insist the anchor is still the 4-week growth regime (Rt 1.18) would raise it by a similar amount. I state the band rather than bury it.

### 3.7 Balance of forces — DRC

**Toward a consolidated downward turn (`peak_decline`):** −12 % week on cases and −10 % on deaths; last four days at 59.0 cases/day, the lowest 4-day rate since mid-July; isolation prevalence −1.9 %/day matching the case decline almost exactly; effort/yield decoupled and widening; apparent-CFR climb decelerated to 0.10 pt/day (backfill cleared, so the death signal is now trustworthy); recovered share rising to 19.7 %; the epidemic is now large (4209 confirmed) so susceptible depletion in the index health zones and accumulated behaviour change are beginning to bite; the 07-22 imputation no longer contaminates the comparison window.

**Toward the erosion merely grinding on (`continued_trend`):** one −12 % week is **under one generation interval** at a ~14-day generation time; the decisive test the prior run set (dailies < ~45/day for 4+ days) is **not** met; the anchor block is the most truncation-exposed in the series and sits behind a corrupt row; three weeks of data are collectively *flat* (Rt 1.02) and four weeks still *growing* (Rt 1.18); and — a qualitative judgement, explicitly **not** an in-repo number — **Bundibugyo virus has no licensed vaccine or licensed therapeutic** (Ervebo and the licensed mAbs are Zaire-specific), so the abrupt ring-vaccination-driven collapses of recent EBOV outbreaks are unavailable, which lengthens expected plateaus and lowers the chance of a *fast* sustained decline inside four weeks.

**Toward a stall (`plateau`):** multi-chain Ebola epidemics in insecure, mobile settings characteristically decline to a floor and sit there; a 1465-case unresolved pool and a ~14,700 investigation backlog both supply a persistent stream of confirmations that can hold incidence at a level even as the growth rate goes to zero.

**Toward `reacceleration`:** the convertible investigation backlog (confounder 5); demonstrated SitRep supersession — another reconciliation would print as a jump; geographic extension the repo cannot rule out; and Uganda's 15 importations proving the epidemic already exports.

**Resulting DRC-cases allocation.** `continued_trend` **0.45 → 0.38 → 0.34 → 0.31**: modal at +1 (8 days is not enough to establish a *sustained* descent from a 6-day downtick, and truncation could erase the downtick outright), then eroding as the trajectory must resolve. `peak_decline` **0.23 → 0.31 → 0.37 → 0.41**: becomes the largest single regime from +2 onward, because by +3/+4 (22–29 days ≈ 1.5–2 generations) a real turn begun in early August should be unmistakable, and three independent strands (cases, isolation prevalence, effort/yield) already point that way. `plateau` **0.20 → 0.19 → 0.18 → 0.17**: the stall branch, deliberately smaller than last week because it is no longer where the artifact uncertainty lands (truncation now pushes toward `continued_trend`, not toward a level-off). `reacceleration` **0.12 → 0.12 → 0.11 → 0.11**: near-flat and mildly decaying — its channels are artifactual/geographic and do not strengthen with lead time, while accumulating decline evidence crowds them out.

**DRC deaths** carry uniformly **lower** change probability than cases at the same horizon (**0.48 / 0.56 / 0.62 / 0.66** vs **0.55 / 0.62 / 0.66 / 0.69**), which respects the required ordering and the mechanism: the **1465**-case unresolved pool plus the 1–3-week case-to-death lag mean deaths at +1/+2 are largely determined by case incidence already banked in W−1/W0, so a case-side turn cannot yet propagate. Death `peak_decline` is pushed later and kept smaller (**0.15 → 0.24 → 0.32 → 0.37**); death `continued_trend` starts higher (0.52) and death `plateau` mirrors the case figure one notch up (0.21 → 0.18) because deaths' own last-step slope (−1.5 %/day) is shallower and closer to a stall.

---

## 4. Uganda — dynamics read, with arithmetic

### 4.0 This week contains **no new Uganda information at all**

`numerical_data_uganda_cases.csv` still ends 2026-07-28 with 66 rows; the snapshot CSV still holds only 2026-07-21 and 2026-07-28; `dashboard_as_of_date` is still 2026-07-28. The only field that moved anywhere in the Uganda files is `dashboard_updated_relative`, from "Updated 7 days ago" to **"Updated 10 days ago"** — i.e. the page's own staleness stamp advanced while its as-of date did not. **The Uganda anchor is 14 days old at forecast_date.** Two readings I cannot separate from the repo: (a) the outbreak is over and the dashboard has been frozen; (b) routine dashboard refresh has lapsed. Both mean my quiescence read rests on 2026-07-28 data — but the strongest Uganda argument (elapsed time since the last case) is *calendar-based* and does not require new data.

### 4.1 Cases

Cumulative = 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days** in the series. Weekly new cases: week ending 06-21 = 20 − 19 = **1**; every Mon–Sun week from 22 Jun through 26 Jul = **0**; 27–28 Jul (partial) = **0**.

r is not estimable from a run of zeros (incidence went 1 → 0; halving effectively immediate). **Elapsed-time arithmetic, which needs no new data:** last case confirmed **2026-06-21**; forecast_date 2026-08-11 is 9 (June) + 31 (July) + 11 = **51 days later**. At a ~14-day generation interval that is 51/14 = **3.6 generation intervals** with no descendant, consistent with in-country **Rt ≈ 0**. It is also **30 days beyond** the maximum ~21-day incubation period, and **9 days past** the 42-day two-incubation-period clock from last confirmation (which expired 2026-08-02).

Corroborating snapshot indicators (2026-07-28): `active_contacts_under_follow_up` = **0**; contacts completed 821 / listed 831 = **98.8 %** cleared; `current_admissions` = **0**; alerts verified 594 / total 604 = **98.3 %** worked; 18 recoveries + 2 deaths = 20 = **all cases resolved**. **Read: quiescent; the chain is interrupted.**

A formal end-of-outbreak declaration inside the window would be **administrative, not a curve-shape change**, and is scored `continued_trend`.

### 4.2 Deaths

`cumulative_deaths` = **2** at both snapshot dates, against 20 cases (CFR 2/20 = **10 %**) and 18 recoveries — **zero unresolved cases** that could yield a further death. A new Uganda death requires a new infection first, then a further ~1–3 weeks. **Read: flat with no pipeline whatsoever**, structurally lagging cases by more than the +1 lead in practical terms.

### 4.3 Confounders — Uganda

- **A 14-day-stale, information-free anchor.** As §4.0. The prior run set the trigger: "if the snapshot stays byte-identical for a third consecutive week, treat the Uganda anchor as effectively unmonitored rather than as confirmed-zero, and widen `reacceleration` slightly." That trigger has effectively fired (no third snapshot row appeared at all), and I honour it — but only slightly, because the 51-day elapsed-time argument is independent of dashboard refresh.
- **Trailing zeros are not proof of absence, and detection sensitivity has fallen.** `total_persons_tested` = 2482 is a modest cumulative frozen for 14+ days; with active contacts wound down to 0 and 98.8 % of contacts discharged, the apparatus that produced June's zeros is materially less active. A low-level missed chain would be harder to see. This is the main reason `reacceleration` is not floored.
- **Importation hazard: level still high, growth now negative.** 15 of 20 Uganda cases were imported (local:imported = 5:15) and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) shows substantial cross-border movement. The DRC source epidemic is **larger in level** than at the prior run (4209 vs 3802 confirmed) but is now **contracting** at ~−1.8 %/day rather than merely flat. So importation pressure through the window is high but *easing* — supporting a `reacceleration` that rises only gently with lead time (accumulated exposure time) and, per unit lead time, slightly more slowly than last week.
- **Definitional care at exactly zero.** `plateau` ("levelled off relative to now") is near-degenerate with `continued_trend` at zero, so I reserve it for a distinct real state: **sporadic low-level non-zero incidence** — an isolated importation or two establishing a flat non-zero floor without sustained onward transmission. `peak_decline` is near-impossible below zero (a small cluster stamped out within the window nets to `plateau` under the endpoint rule), so it is held at a **0.01–0.02** floor rather than 0.00.
- **Anchor staleness in lead terms.** `days_from_anchor` runs **19–40 days** for Uganda versus 8–29 for DRC; a newly detected Uganda case could already exist unpublished at forecast_date.

### 4.4 Balance of forces — Uganda

Quiescence dominates: 0 active contacts, 0 admissions, all 20 cases resolved, **51 days ≈ 3.6 generation intervals** since the last confirmation, 98.8 % of contacts through 21-day follow-up, and the 42-day clock expired nine days ago. `continued_trend` is strongly modal at **0.90 / 0.88 / 0.86 / 0.85**. Compared per unit lead time this is very slightly *lower* confidence than the prior run (which had 0.89 at lead 19 vs my 0.90 at lead 19, and 0.85 at lead 33 vs my 0.86 at lead 33) — the extra elapsed time earns a small upgrade, almost entirely cancelled by the 14-day information vacuum.

The only meaningful change channel is `reacceleration` (**0.06 / 0.07 / 0.08 / 0.09**), and it is almost entirely **exogenous**: re-importation from a still-large DRC epidemic across a busy border, plus reduced detection sensitivity. It stays modest because importation of a *case* is considerably more likely than **renewed sustained transmission**, and only the latter qualifies; and because the DRC source is now contracting. `plateau` gets **0.03–0.04** (the sporadic-importation floor), `peak_decline` **0.01–0.02**.

**Uganda deaths** are held strictly and substantially below cases (**0.03 / 0.05 / 0.06 / 0.08** vs 0.10 / 0.12 / 0.14 / 0.15): with **zero unresolved cases**, a death-curve change needs a new infection *plus* the 1–3-week case-to-death lag, which consumes most of even the 19-day +1 lead. Hence death `reacceleration` starts at 0.01 and reaches only 0.05 by +4.

---

## 5. Leading indicators to watch (would move this forecast most)

1. **Whether 2026-08-05 → 08-08 gets backfilled.** The entire downturn is the 4-day block 236 cases / 115 deaths (59.0 and 28.75/day). If later SitReps revise 08-08 upward by ~60+ cases, W0 becomes a third flat week and mass should return from `peak_decline` to `continued_trend`/`plateau`. Watch also for a repaired **2026-08-06** row and an arriving **2026-08-07** row (`insp_fallback` currently `values: {}`).
2. **DRC daily case increments 08-09 → 08-16.** Sustained prints below ~45/day for 4+ consecutive days would confirm a consolidated turn → mark `peak_decline` up decisively at +2/+3. Prints back at 75–85/day would restore `plateau`/`continued_trend`. Any single day > ~250 is another reconciliation dump, **not** a turn.
3. **Isolation prevalence** (`national_suspected_cases_in_isolation`, 595 at 08-08, −1.9 %/day over 14 d). Continued decline in step with confirmations is the cleanest confirmation that true incidence is falling. A sharp **rebound** would indicate the fall was bed-management or criteria-driven, i.e. artifactual.
4. **Effort/yield decoupling** (investigations 14673 at 08-05, +1.8 %/day, versus confirmations −1.8 %/day). If effort keeps rising while confirmations fall, the decline is genuine and `peak_decline` deserves more weight. If both decelerate together, the turn is ascertainment-driven and `continued_trend` should recover. Note this column's demonstrated revision (08-02: 14466 → 14050) — use direction, not level.
5. **Unresolved pool (1465, still growing) and recovered share (19.7 %, recoveries slowed 19.5 → 16.8/day).** The pool must start shrinking before any genuine death-curve inflection. A pool still growing at the next run means the death plateau/decline is provisional and death `continued_trend` should hold up at +3/+4.
6. **Apparent CFR (45.5 %, climbing 0.10 pt/day).** Flattening confirms backfill is cleared and the death series is a clean transmission signal; a renewed steep climb means more backfill in the pipe and death-side decline reads should be discounted.
7. **Further entries in `outdated_INSP_reports.csv`** and persistent mirror gaps. This week produced a corrupt row, a missing row and a confirmed revision; a repeat raises the odds that the *next* apparent turn in either direction is a reporting artifact.
8. **Uganda: any non-zero `new_confirmed_cases`; `active_contacts_under_follow_up` off 0; `total_persons_tested` off 2482; `dashboard_as_of_date` advancing past 2026-07-28.** One new case ⇒ move mass from `continued_trend` to `plateau`; a second-generation *local* case ⇒ move decisively to `reacceleration`. If the dashboard as-of date is still 2026-07-28 at the next run, treat Uganda as unmonitored and widen `reacceleration` further.

---

## 6. Prior-vs-now delta (what changed and why)

| Cell | Prior (2026-08-04) | Now (2026-08-11) | Driver |
|---|---|---|---|
| DRC cases `any_substantial_change` +1…+4 | 0.52 / 0.59 / 0.64 / 0.67 | **0.55 / 0.62 / 0.66 / 0.69** | small net rise, large recomposition — see next two rows |
| DRC cases `peak_decline` | 0.06 / 0.14 / 0.23 / 0.28 | **0.23 / 0.31 / 0.37 / 0.41** | W0 67.8/day vs W−1 77.1 (r −0.018, Rt 0.77); last 4 days 59.0/day; isolation prevalence −1.9 %/day matching; 07-22 dump now outside the comparison window |
| DRC cases `plateau` | 0.33 / 0.32 / 0.29 / 0.28 | **0.20 / 0.19 / 0.18 / 0.17** | reference regime reset to "gently declining", so a level-off is no longer where the artifact uncertainty lands; truncation now pushes toward `continued_trend` |
| DRC deaths `any_substantial_change` | 0.45 / 0.52 / 0.58 / 0.63 | **0.48 / 0.56 / 0.62 / 0.66** | W0 34.8/day vs 38.6 (r −0.015); CFR climb down to 0.10 pt/day (backfill cleared); offset by unresolved pool growing 1368 → 1465 |
| Uganda cases | 0.09 / 0.11 / 0.13 / 0.15 (leads 12–33) | **0.10 / 0.12 / 0.14 / 0.15** (leads 19–40) | leads are 7 days longer, so per-day hazard is slightly *lower*: 51-day clock (3.6 generations) and expired 42-day window, offset by a 14-day information vacuum and easing-but-high DRC importation pressure |
| Uganda deaths | 0.04 / 0.06 / 0.07 / 0.08 | **0.03 / 0.05 / 0.06 / 0.08** | same, plus still zero unresolved cases ⇒ no death pipeline at all |

---

## 7. Key uncertainties

- **Truncation vs. real turn, concentrated in four days.** The downturn is one 4-day block reconstructed across a corrupt row (08-06), an absent day (08-07) and a partial day (08-05). This is the dominant uncertainty and the reason `continued_trend` stays modal at +1.
- **Which reference regime "now" is.** Scoring the anchor as gently declining (my choice, §3.6) versus as an established decline, or as the 4-week growth regime (Rt 1.18), moves DRC `any_substantial_change` by roughly ∓0.10–0.15 at every horizon. Stated, not buried.
- **`plateau` versus `continued_trend` boundary.** With the anchor already near-flat, "stall" and "gentle erosion continues" are adjacent states separated by ~0.01/day in r. The split between those two buckets is the least robust part of the DRC allocation; their **sum** (0.65 / 0.57 / 0.52 / 0.48 on cases) is much more robust than either alone.
- **Criteria change vs. epidemiology in the isolation series.** 773 → 595 is my best corroborating evidence, but a tightening of isolation criteria or a bed-management change would look identical. No lab-throughput or tests-performed series exists in the repo for DRC.
- **No onset-date curve, no geographic granularity.** Onset curves typically turn 1–2 weeks before reporting curves, so the real inflection may be further along than measured — my +3/+4 `peak_decline` may be too low. Conversely, extension into a new health zone is invisible here and would show up as `reacceleration`.
- **Uganda's information vacuum.** A 14-day-stale anchor with no new rows means this week confirms nothing new about Uganda; if the dashboard has simply stopped, my 0.85–0.90 `continued_trend` is somewhat overconfident, and only the calendar argument (51 days, 3.6 generations) is load-bearing.
- **Uganda's expired 42-day clock.** A formal declaration inside the window may remove Uganda from scope on future runs; that is administrative, not a regime change, and is scored `continued_trend` here.

---

## 8. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 16 cells: DRC cases 0.45+0.55, 0.38+0.62, 0.34+0.66, 0.31+0.69; DRC deaths 0.52+0.48, 0.44+0.56, 0.38+0.62, 0.34+0.66; Uganda cases 0.90+0.10, 0.88+0.12, 0.86+0.14, 0.85+0.15; Uganda deaths 0.97+0.03, 0.95+0.05, 0.94+0.06, 0.92+0.08. **All = 1.00 ✓**
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: DRC cases 0.20+0.23+0.12=0.55, 0.19+0.31+0.12=0.62, 0.18+0.37+0.11=0.66, 0.17+0.41+0.11=0.69 ✓; DRC deaths 0.21+0.15+0.12=0.48, 0.20+0.24+0.12=0.56, 0.19+0.32+0.11=0.62, 0.18+0.37+0.11=0.66 ✓; Uganda cases 0.03+0.01+0.06=0.10, 0.04+0.01+0.07=0.12, 0.04+0.02+0.08=0.14, 0.04+0.02+0.09=0.15 ✓; Uganda deaths 0.01+0.01+0.01=0.03, 0.02+0.01+0.02=0.05, 0.02+0.01+0.03=0.06, 0.02+0.01+0.05=0.08 ✓
- **Deaths change ≤ cases change at each horizon:** DRC 0.48≤0.55, 0.56≤0.62, 0.62≤0.66, 0.66≤0.69 ✓; Uganda 0.03≤0.10, 0.05≤0.12, 0.06≤0.14, 0.08≤0.15 ✓
- All probabilities in [0,1]; **no 0.00 and no 1.00 anywhere** ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; no monotonicity imposed — DRC `reacceleration` *declines* 0.12→0.11 and DRC `plateau` *declines* 0.20→0.17 (cases) and 0.21→0.18 (deaths) while `peak_decline` rises; Uganda `peak_decline` is flat-then-stepped ✓
- Row count: 2 metrics × 5 events × 4 horizons = **40 per country** × 2 countries = **80 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Anchors and leads: DRC **2026-08-08** (4209 cases / 1916 deaths), `days_from_anchor` 8/15/22/29; Uganda **2026-07-28** (20 cases / 2 deaths), 19/26/33/40 ✓
- Horizon week-endings are Sundays (verified from `dashboard_as_of_text` "Tuesday, 28 July 2026"): 2026-08-16 / 08-23 / 08-30 / 09-06, all on/after forecast_date 2026-08-11 ✓
- **Excluded rows flagged:** the 2026-08-06 CSV row (5 / 53 / 3 / 4 / 2) is a corrupt grid parse and is excluded from all arithmetic; 2026-08-05 is partial; 2026-08-07 is absent. No conclusion rests on any of the three ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `reasoning/2026-08-04_turning-point-forecast.md`. The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §3.7 ✓
