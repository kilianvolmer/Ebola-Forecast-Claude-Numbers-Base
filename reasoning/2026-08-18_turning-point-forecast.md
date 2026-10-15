# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-18 (Tuesday; supplied by run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-08-18.csv` (80 data rows + header; 40 rows/country). No `_v2` suffix needed — `Glob forecasts/turning_points/*` returned only `2026-07-28.csv`, `2026-08-04.csv`, `2026-08-11.csv`.
**Prior companion:** `reasoning/2026-08-11_turning-point-forecast.md` — used as a **prior to update, not to copy**.

> **Headline: the prior run's central call is falsified by this week's data.** Last week I reset the DRC reference regime to "flat-to-gently-declining ~60–70 cases/day (r ≈ −0.018/day, Rt ≈ 0.77)" and made `peak_decline` the largest change-regime from +2. Seven new DRC days show that downturn was **right-truncation from a disrupted SitRep run (08-05 partial, 08-06 corrupt, 08-07 absent)**, exactly the failure mode flagged as leading indicator #1. Incidence over 10–15 Aug runs at **94.0 confirmed cases/day — the highest sustained rate of the outbreak**. The reference regime reverts to **slow but persistent growth**, `peak_decline` is cut hard at short horizons, `plateau` becomes the largest single change-regime, and `reacceleration` is marked up. This is a genuine, evidence-driven reversal, and it is documented as such in §6.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

`Glob data/**/*` returns exactly six files; all six were read, plus the three prior reasoning companions located by `Glob reasoning/*turning-point-forecast.md`.

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-deaths / suspects-in-isolation / suspects-under-investigation, daily, 2026-05-14 → **2026-08-15** (85 dated rows; 7 new rows since the prior run) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP/RDC SitReps → INRB-UMIE/BDBV2026-Data mirror). Mirror `latest_date` = **2026-08-11** for cases (**4566**), deaths (**2128**), recovered (**918**), isolation (**570**). Suspected-cases and under-investigation mirrors frozen at **2026-08-04** (270; 13393); suspected-deaths mirror stale at **2026-07-11**. `insp_fallback` + `insp_gap_fallbacks` document direct PDF-grid parses for 08-12 (n°90), 08-13 (n°91), 08-14 (n°92), **08-15 (n°93)** and the earlier 08-05 / 08-06 rows |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) — **byte-unchanged for a third consecutive run** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots, still only **2026-07-21 and 2026-07-28**, identical (cases 20, deaths 2, recoveries 18, admissions 0, active contacts 0, contacts completed 821 / listed 831, imported 15, local 5, alerts verified 594 / total 604, tested 2482, travellers screened 5465, inbound 2105, outbound 1714) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` still **2026-07-28** ("Tuesday, 28 July 2026"), `case_series_end` 2026-07-28, 66 rows, cases 20, tested 2482. `dashboard_updated_relative` has moved "7 days ago" (2026-08-04 run) → "10 days ago" (2026-08-11 run) → **"Updated 21 days ago"** |
| `data/processed/outdated_INSP_reports.csv` | Still 3 superseded SitReps (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), no new entries this week — in-repo proof the series is retrospectively revised |

**Source authority / reconciliation.** DRC has a single authoritative chain (INSP SitReps), reaching me two ways: the maintained INRB-UMIE mirror (through **2026-08-11**) and direct SitRep PDF-grid fallbacks (**08-12 → 08-15**). Where both exist they agree; the mirror's `latest_value`s at 08-11 (4566 / 2128 / 918 / 570) match the CSV row exactly. Uganda has one source (national dashboard). No aggregator is used anywhere, no weekly/daily mixing occurs — **every weekly figure below is a difference of the same daily cumulative column**, and the two countries are never combined.

**Calendar / week-ending verification.** `numerical_data_uganda_metadata.json` states **2026-07-28 = Tuesday**; 2026-08-18 is therefore also a Tuesday (21 days later), consistent with the run context. Sundays are 08-16, **08-23**, 08-30, 09-06, 09-13. The first Sunday week-ending **on/after forecast_date 2026-08-18** is **2026-08-23**.

**Horizons:** +1 = **2026-08-23**, +2 = **2026-08-30**, +3 = **2026-09-06**, +4 = **2026-09-13**.
`days_from_anchor`: DRC (anchor 2026-08-15) = **8 / 15 / 22 / 29**; Uganda (anchor 2026-07-28) = **26 / 33 / 40 / 47**.

---

## 2. Countries included / excluded

**Included — DRC.** Large, active, currently *growing* transmission. **Anchor 2026-08-15: 4945 cumulative confirmed cases, 2325 confirmed deaths, 1040 recovered.**

**Included — Uganda.** **Anchor 2026-07-28: 20 cumulative confirmed cases, 2 deaths.** `local_cases` = 5 documents onward in-country transmission, so this is *not* a single imported/recovered case and is not excludable on that ground. But all 20 are resolved (18 recoveries + 2 deaths), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28. A **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is `reacceleration`.

**Excluded.** No third country appears anywhere under `data/processed/`, so there is no single imported/recovered case elsewhere to exclude on this run. Uganda's own 15 `imported_cases` are importations *into* an included country and are not grounds for exclusion (5 local cases followed them).

---

## 3. DRC — dynamics read, with arithmetic

All figures are differences of cumulative columns in `DRC_numerical_data_daily.csv`. Because the columns are cumulative, calendar gaps lose no counts provided both window endpoints exist.

### 3.0 Rows that must be handled before any arithmetic

1. **The 2026-08-06 row remains corrupt and is excluded.** It reads `5, 53, 3, 4, ·, 2` — cumulative cases cannot fall from 3973 (08-04) to 5. `insp_gap_fallbacks` confirms this is a grid parse of SitRep n°84 that captured non-cumulative cells. **2026-08-05 is partial** (only investigations = 14673) and **2026-08-07 is absent**. I difference *around* all three.
2. **NEW this week: the 08-12 / 08-13 / 08-14 rows have `deaths` and `recovered` transposed by the grid parser.** The CSV (and the matching `insp_gap_fallbacks` blocks) record for 08-12 `deaths = 634, recovered = 2184`; for 08-13 `749 / 2214`; for 08-14 `777 / 2272`. The **2184 / 2214 / 2272** sequence is the only one that interpolates the two independently-sourced flanking death values — mirror **2128 at 08-11** and SitRep n°93 **2325 at 08-15** — monotonically and with plausible daily steps (+56, +30, +58, +53). Meanwhile recovered was **918 at 08-11** and **1040 at 08-15**, so 634 / 749 / 777 cannot be recoveries either; they are an unidentified third indicator picked up by the parser. **I therefore read 2184 / 2214 / 2272 as the death series and discard 634 / 749 / 777 entirely; recoveries for 08-12 → 08-14 are treated as missing.** The death arithmetic below is robust to this choice because the two window endpoints I actually use (08-09 = 2011 from the mirror, 08-15 = 2325 from n°93) are *both* outside the transposed block.
3. **Right-truncation status of the anchor.** 2026-08-15 is 3 days before forecast_date. Unlike last week, the final six days show no truncation signature: increments 68, 117, 99, 62, 116, 102 have no terminal collapse.

Data quality is **better than last week for cases** (a complete 08-09 → 08-15 run, no gaps) and **worse in labelling** (a three-day column transposition). No conclusion below rests on the 08-06, 08-05 or transposed values.

### 3.1 Weekly new confirmed cases, Mon–Sun weeks

| Week (Mon–Sun) | Arithmetic | New confirmed cases | per day |
|---|---|---|---|
| W−5 06–12 Jul | 1963 − 1624 | 339 | 48.4 |
| W−4 13–19 Jul | 2423 − 1963 | 460 | 65.7 |
| W−3 20–26 Jul | 3262 − 2423 | **839 raw** | 119.9 raw; **78.3 excl. 07-22 dump** |
| W−2 27 Jul–02 Aug | 3802 − 3262 | 540 | 77.1 |
| W−1 03–09 Aug | 4381 − 3802 | **579** | **82.7** |
| **W0 10–15 Aug (6 of 7 days)** | 4945 − 4381 | **564** | **94.0** |

Sum check: 460 + 839 + 540 + 579 + 564 = 2982 = 4945 − 1963 ✓
The 2026-07-22 dump (+369 cases, +236 deaths in one day against neighbours of 50–125 and 32–51) is handled as before by working in per-day rates **excluding** that day: non-07-22 increments in W−3 were 50, 63, 68, 102, 125, 62 → 470/6 = **78.3/day**.

**W−1/W0 daily detail (the key new evidence).** 08-08 → 08-09 = **+172** in one day; then 08-09→10 **+68**, 10→11 **+117**, 11→12 **+99**, 12→13 **+62**, 13→14 **+116**, 14→15 **+102**.

- The **+172** on 08-09 is the catch-up for the disrupted 08-05 → 08-07 SitRep run. It sits inside W−1 and I keep it there (it is accrual owed to early August), but I do **not** let it drive the W0 rate.
- The last six days (**08-09 → 08-15, 564 cases, 94.0/day**) contain **no** single dump: max/min = 117/62 = 1.9, ordinary weekday variation. This rate is therefore **genuine, not a backlog artifact** — the single most important finding of this run.

**Direct falsification of the prior run.** Last week's decline rested on 08-04 → 08-08 = 4209 − 3973 = 236 over 4 days = **59.0/day**. The very next day added 172. Averaging across the disruption, 08-04 → 08-11 = 4566 − 3973 = 593 over 7 days = **84.7/day** — i.e. the "−24 % four-day block" was a reporting hole, not an epidemiological turn.

### 3.2 Growth rate, doubling time, Rt proxy — cases (14-day generation time)

- **Latest step (W0 94.0 vs W−1 82.7):** ratio **1.137** → r = ln(1.137)/7 = 0.1284/7 = **+0.0183 /day** → Td = ln2/0.0183 = **37.8 d**; Rt ≈ exp(0.0183 × 14) = **1.29**
- **Artifact-robust two-week comparison** (both windows dump-free after excluding 07-22): 02 Aug → 15 Aug = 4945 − 3802 = 1143 over 13 d = **87.9/day**; 19 Jul → 02 Aug excl. 07-22 = (1379 − 369) = 1010 over 13 d = **77.7/day**. Ratio **1.131** over 14 d → r = 0.1231/14 = **+0.0088 /day** → Td = **78.8 d**; Rt ≈ exp(0.123) = **1.13**
- **Anchor-independent cross-check using only the mirror (08-11, no PDF-grid rows):** 08-04 → 08-11 = 4566 − 3973 = 593/7 = **84.7/day** vs 07-27 → 08-03 = 3874 − 3360 = 514/7 = **73.4/day** → ratio **1.154**, r = **+0.0205 /day**, Rt ≈ 1.33. Same sign and magnitude — **the growth read does not depend on the transposed or PDF-parsed rows.**
- **3-week span (W−3 excl. dump → W0):** 94.0 / 78.3 = 1.200 over 21 d → r = 0.1823/21 = **+0.0087 /day**, Td 79.8 d, Rt ≈ **1.13**
- **4-week span (W−4 → W0):** 94.0 / 65.7 = 1.431 over 28 d → r = 0.3583/28 = **+0.0128 /day**, Td = **54.2 d**, Rt ≈ **1.20**
- **30-day cumulative (2124 on 07-15 → 4945 on 08-15):** ratio 2.328 → r = 0.845/31 = **+0.0273 /day**, Td 25.4 d — retained only as the slowest-moving estimator; a cumulative ratio structurally lags incidence.

**Read: DRC cases are in slow, persistent, currently *re-firming* growth.** The rate sequence is **48.4 → 65.7 → 78.3 → 77.1 → 82.7 → 94.0** cases/day. Every window from 2 to 4 weeks gives Rt ≈ **1.13–1.20**; the latest step gives 1.29. Nothing in the data supports a decline.

**But the *second derivative* still points toward a turn.** Weekly log-ratios: ln(1.358) = **0.306**, ln(1.192) = **0.176**, ln(0.985) = **−0.015**, ln(1.073) = **0.070**, ln(1.137) = **0.128**. Mean of the first two = **0.241/week**; mean of the last three = (−0.015 + 0.070 + 0.128)/3 = **0.061/week**. The growth rate has fallen by roughly a factor of four over five weeks even though incidence keeps rising — the classic sub-exponential/polynomial Ebola signature. Linear extrapolation of that decay reaches a log-ratio of 0 in roughly 3–5 weeks. **This is the main quantitative argument for `plateau` and is why `plateau` rises across horizons even though `peak_decline` at +1 is cut to 0.09.**

### 3.3 Growth rate, doubling time — deaths

| Week (Mon–Sun) | Arithmetic | New confirmed deaths | per day |
|---|---|---|---|
| W−5 06–12 Jul | 719 − 521 | 198 | 28.3 |
| W−4 13–19 Jul | 967 − 719 | 248 | 35.4 |
| W−3 20–26 Jul | 1437 − 967 | 470 raw | **39.0 excl. 07-22** (234/6) |
| W−2 27 Jul–02 Aug | 1707 − 1437 | 270 | 38.6 |
| W−1 03–09 Aug | 2011 − 1707 | **304** | **43.4** |
| **W0 10–15 Aug (6 days)** | 2325 − 2011 | **314** | **52.3** |

W0 daily detail (using the de-transposed series, §3.0.2): +50, +67, +56, +30, +58, +53 = **314** ✓. Note 08-08 → 08-09 = 2011 − 1916 = **+95**, the death-side twin of the case catch-up, kept inside W−1.

- **Latest step:** 52.3 / 43.4 = **1.205** → r = ln(1.205)/7 = **+0.0266 /day** → Td = **26.0 d**; Rt-equivalent ≈ exp(0.373) = **1.45**
- **Artifact-robust two-week:** 02 Aug → 15 Aug = 2325 − 1707 = 618/13 = **47.5/day**; 19 Jul → 02 Aug excl. 07-22 = (740 − 236) = 504/13 = **38.8/day** → ratio 1.224 over 14 d → r = **+0.0144 /day**, Rt-equiv ≈ **1.22**
- **3-week:** 52.3 / 39.0 = 1.341 over 21 d → r = **+0.0140 /day**, Rt-equiv **1.22**
- **4-week:** 52.3 / 35.4 = 1.477 over 28 d → r = 0.3902/28 = **+0.0139 /day**, Td = **49.7 d**, Rt-equiv **1.22**
- **Mirror-only cross-check:** 08-04 → 08-11 = 2128 − 1801 = 327/7 = **46.7/day** vs 07-27 → 08-03 = 1751 − 1487 = 264/7 = **37.7/day** → ratio 1.239, r = **+0.0306 /day**. Same sign as the anchor-based figure.

**Read: deaths are growing at a strikingly stable ~+1.4 %/day (Rt-equiv 1.22) across the 2-, 3- and 4-week windows**, with a steeper latest step (+2.7 %/day) that is partly backfill (see §3.4 CFR). Sequence 28.3 → 35.4 → 39.0 → 38.6 → 43.4 → 52.3. Deaths show **less** deceleration in the second derivative than cases, consistent with the 1–3-week case-to-death lag feeding off the growing unresolved pool.

### 3.4 Corroborating series (semi-independent of the confirmed-case count)

- **Apparent CFR among confirmed:** 1707/3802 = **44.9 %** (08-02) → 1916/4209 = **45.5 %** (08-08) → 2325/4945 = **47.0 %** (08-15). The climb has **re-accelerated to 0.21 pt/day** over 08-08 → 08-15, versus 0.10 pt/day the prior week. Last week I concluded "the death-backfill wave is essentially worked through"; that was premature. A renewed CFR climb of this size, together with the +95 death step on 08-09, means **part of the death-side acceleration is catch-up, not transmission** — the principal reason death `peak_decline` is kept low but death `reacceleration` is kept high (0.16–0.18) at every horizon.
- **Isolation prevalence** (`national_suspected_cases_in_isolation`, a stock and therefore a prevalence proxy; mirror ends 08-11): 773 (07-25), 707 (08-02), 717 (08-03), 674 (08-04), 595 (08-08), **704 (08-09), 716 (08-10), 570 (08-11)**. Last week's headline ("−1.87 %/day, matching the case decline almost exactly") is **destroyed by the next three points** — 595 → 704 → 716 is a 20 % rebound in two days. Using 4-point means to suppress the noise: 07-25 → 08-04 mean = (773+707+717+674)/4 = **717.8**; 08-08 → 08-11 mean = (595+704+716+570)/4 = **646.3**. Ratio 0.900 over ~10 d → r = ln(0.900)/10 = **−0.0105 /day**. So isolation prevalence is *mildly* lower while confirmed incidence is *rising* — a real tension. Most plausible readings: bed/ triage-criteria management, or faster suspect turnover. **I use it only as a weak, ambiguous signal and give it far less weight than last week's run did.**
- **Investigation volume** (`national_suspected_cases_under_investigation`): last values 14050 (08-02), 14300 (08-03), 13393 (08-04), **14673 (08-05)** — mirror frozen at 08-04. **No new data for 10 days**, so the effort/yield decoupling argument that carried substantial weight last week (**+1.8 %/day effort vs −1.8 %/day confirmations**) is **no longer updatable and is retired from this run's evidence base**. What survives is the *level*: a ~14,700-deep backlog remains available for conversion into confirmations (a `reacceleration` artifact channel).
- **Recoveries:** 828 (08-08) → 869, 886, 918 (08-11) → 1040 (08-15) = **+212 over 7 days = 30.3/day**, up sharply from 16.8/day the prior week. Recovered share 1040/4945 = **21.0 %** (was 19.7 %). Faster case resolution is the one clear sign of improving clinical/response capacity.
- **Unresolved pool** (cases − deaths − recovered): 1368 (08-02) → 1465 (08-08) → **1580 (08-15)**. Still growing, at 1580/1465 = 1.078 over 7 d ≈ **+1.1 %/day** — about the same relative pace as the previous 6-day step (1465/1368 = 1.071). At ~47 % apparent CFR this pool guarantees substantial further death accrual regardless of new infections, and is the strongest single argument for death `continued_trend` at +1/+2.
- **Suspected-case columns remain unusable.** `national_cumulative_suspected_cases` is non-monotone (…340 → 275 → 301 → 270) so despite its name it is a periodic count — **no test-positivity series is derivable**. `national_cumulative_suspected_deaths` is stale at 2026-07-11.

### 3.5 Confounder assessment — DRC

1. **The dominant confounder this week is the one that beat me last week: reporting-gap truncation masquerading as a turn.** The 08-05 → 08-07 SitRep disruption produced a 59.0/day four-day block that was fully repaid by a +172 day. **Any apparent turn in this series that coincides with missing/partial SitReps should be presumed artifactual until a complete week is available.** Concretely, this asymmetrically penalises `peak_decline` at +1 (0.09): a decline observed on 2026-08-23 would have to survive the same test that August's did not.
2. **Death backfill is active again.** CFR climbing 0.21 pt/day and a +95 single-day death step mean the death curve's steeper slope (+2.7 %/day latest step vs +1.4 %/day over 2–4 weeks) is partly administrative. This both *lowers* the credibility of a genuine death-side acceleration and *raises* the chance a further reconciliation prints as `reacceleration` with no transmission change.
3. **Column transposition on 08-12 → 08-14** (§3.0.2). Handled by anchoring the death arithmetic on 08-09 (mirror) and 08-15 (SitRep n°93), both outside the block, and by the mirror-only cross-check in §3.3. Residual risk: if 2325 at 08-15 is itself a mis-parse, the death acceleration is overstated. This is a real possibility given the parser's demonstrated failures (08-06, 08-12 → 08-14) and is why death `plateau` is not pushed below 0.16.
4. **A ~14,700-deep investigation backlog remains a live `reacceleration` artifact channel**, and the column that would let me monitor it has been frozen since 08-04. Combined with two demonstrated dumps in four weeks (07-22: +369; 08-09: +172) and three superseded SitReps in `outdated_INSP_reports.csv`, this keeps `reacceleration` at a 0.15–0.19 floor at every horizon — materially above last week's 0.11–0.12.
5. **Isolation prevalence is no longer corroborating evidence in either direction** (§3.4). Losing it, and losing the effort/yield series, means this run has **fewer semi-independent checks** on the confirmed-case curve than the last one. That widens my uncertainty and is one reason `continued_trend` at +1 (0.53) is not higher despite the clean six-day run.
6. **No onset-date curve, no health-zone breakdown, no narrative text, no tests-performed series.** I cannot distinguish intensification in existing zones from extension into new ones, nor convert reporting-date to onset-date counts. Onset curves typically turn 1–2 weeks *before* reporting curves, so a real inflection could already be underway and invisible here — an argument that my +3/+4 `plateau`/`peak_decline` may be too low. Conversely a new-zone extension would be invisible until it prints as `reacceleration`.

### 3.6 Framing: what "now" is, and what therefore counts as change

This is the largest structural choice in the DRC numbers, and it has moved **back** this week. I reset the reference to:

> **Anchor regime = slow, persistent growth at ~90–95 confirmed cases/day, r ≈ +0.009 /day over 2–3 weeks (Rt proxy ≈ 1.13) and +0.018 /day on the latest step (Rt ≈ 1.29), with a growth *rate* that has been decaying steadily (weekly log-ratio 0.24 → 0.06 over five weeks).**

Endpoint bands used to classify each horizon:

| Regime | Operational band at the horizon |
|---|---|
| `continued_trend` | the same slow growth persists — sustained r roughly in (+0.003, +0.028)/day, i.e. weekly ratio ~1.02–1.22; includes further mild firming or mild softening within that band |
| `plateau` | growth **stalls**: r ≈ 0 ± 0.005 /day sustained, incidence pinned near ~90–100/day — a stalled epidemic with persistent chains, a genuine and distinct Ebola state |
| `peak_decline` | clear peak followed by sustained decline, r < ~−0.010 /day, and the decline **survives a complete reporting week** (per confounder 1) |
| `reacceleration` | sustained r > ~+0.030 /day (weekly ratio > ~1.23), whether from renewed transmission, geographic extension, or a backlog conversion printing as a surge |

**Consequence for comparability with the prior run.** Because "gentle decline continues" is no longer inside `continued_trend` — the anchor is growth again — a level-off is once more a *change*. `plateau` mass therefore roughly doubles at the longer horizons versus last week while `peak_decline` collapses at +1. Readers who score the anchor as the steeper latest step (Rt 1.29) rather than the 2–3-week consensus (Rt 1.13) would move ~0.05–0.08 from `continued_trend` into `plateau`/`peak_decline`; readers who treat the whole last two weeks as still-contaminated by catch-up would move ~0.05–0.10 the other way. I state the band rather than bury it.

### 3.7 Balance of forces — DRC

**Toward continued slow growth (`continued_trend`):** six clean, dump-free days at 94.0/day, the outbreak's record rate; Rt ≈ 1.13–1.20 on *every* window from 2 to 4 weeks and 1.29 on the latest step; the mirror-only cross-check (84.7 vs 73.4/day) agrees independently of the PDF-parsed rows; the unresolved pool is still growing at ~+1.1 %/day; and — a qualitative judgement, explicitly **not** an in-repo number — **Bundibugyo virus has no licensed vaccine or licensed therapeutic** (Ervebo and the licensed mAbs are Zaire-specific), so the abrupt ring-vaccination-driven collapses of recent EBOV outbreaks are unavailable. That lengthens expected plateaus and materially lowers the chance of a *fast* sustained decline inside four weeks.

**Toward a stall (`plateau`):** the growth rate has decayed roughly four-fold in five weeks (log-ratio 0.24 → 0.06/week) while incidence rose — sub-exponential growth, whose natural terminus is a plateau, with the extrapolated zero-crossing ~3–5 weeks out, i.e. squarely inside +3/+4; recoveries nearly doubled to 30.3/day, indicating improving case management and turnover; 4945 confirmed cases implies meaningful susceptible depletion and behaviour change in the index health zones; three months of accumulating response effort (~14,700 investigations at last count). Multi-chain Ebola epidemics in insecure, mobile settings characteristically decelerate onto a floor and sit there rather than collapsing.

**Toward `peak_decline`:** essentially only the second-derivative argument running one step further than a plateau, plus the possibility (unverifiable here) that the onset-date curve has already turned 1–2 weeks ahead of the reporting-date curve. Actively *opposed* by confounder 1: a decline printed at +1 would be indistinguishable from another reporting hole. Hence 0.09 at +1, rising only to 0.24 at +4.

**Toward `reacceleration`:** two documented dumps in four weeks (+369, +172) and a ~14,700 convertible backlog whose monitoring column is frozen; demonstrated SitRep supersession; renewed death backfill (CFR +0.21 pt/day); geographic extension the repo cannot rule out; and the plain fact that the latest step is already +13.7 %/week, so only a modest further step-up qualifies.

**Resulting DRC-cases allocation.** `continued_trend` **0.53 → 0.44 → 0.38 → 0.34**: strongly modal at +1 — eight days is barely half a generation interval, and the current regime is freshly and cleanly measured — then eroding as the decaying growth rate must resolve one way or another. `plateau` **0.19 → 0.24 → 0.26 → 0.27**: the largest single change-regime at every horizon, tracking the extrapolated zero-crossing of the weekly log-ratio. `peak_decline` **0.09 → 0.15 → 0.20 → 0.24**: deliberately low at +1 (one week cannot establish a *sustained* post-peak descent, and confounder 1 says an apparent one would probably be a reporting hole), rising as lead time allows a genuine turn to consolidate and survive a complete week. `reacceleration` **0.19 → 0.17 → 0.16 → 0.15**: mildly *decaying* with horizon — its channels are artifactual and geographic and do not strengthen with lead time, while the second-derivative decay increasingly crowds them out.

**DRC deaths** carry uniformly **lower** change probability than cases at the same horizon (**0.40 / 0.49 / 0.56 / 0.61** vs **0.47 / 0.56 / 0.62 / 0.66**), respecting both the required ordering and the mechanism: the **1580**-case unresolved pool plus the 1–3-week case-to-death lag mean deaths at +1/+2 are largely determined by case incidence already banked in W−1/W0, so any case-side turn cannot yet propagate. Death `peak_decline` is pushed later and kept smaller (**0.06 → 0.11 → 0.16 → 0.20**) — a genuine death-curve peak requires the pool to stop growing first, which it has not. Death `continued_trend` starts higher (0.60) because the +1.4 %/day death growth is the most stable number in the whole dataset (identical across 2-, 3- and 4-week windows). Death `reacceleration` is held **level with cases at 0.16–0.18** rather than scaled down, because deaths have their own additional artifact channel (backfill/CFR reconciliation) that cases do not.

---

## 4. Uganda — dynamics read, with arithmetic

### 4.0 A third consecutive run with no new Uganda information

`numerical_data_uganda_cases.csv` still ends 2026-07-28 with 66 rows; the snapshot CSV still holds only 2026-07-21 and 2026-07-28; `dashboard_as_of_date` is still 2026-07-28. The only field that has moved anywhere in the Uganda files is `dashboard_updated_relative`: "7 days ago" → "10 days ago" → **"Updated 21 days ago"**. **The Uganda anchor is 21 days old at forecast_date.** Two readings I cannot separate from the repo: (a) the outbreak is over and the dashboard is frozen; (b) routine dashboard refresh has lapsed. Both mean my quiescence read rests on 2026-07-28 data — but the strongest Uganda argument is *calendar-based* and needs no new data.

### 4.1 Cases

Cumulative = 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on **every** date 2026-06-22 → 2026-07-28 = **37 consecutive zero days** in the series. Weekly new cases: week ending 06-21 = 20 − 19 = **1**; every Mon–Sun week from 22 Jun through 26 Jul = **0**.

r is not estimable from a run of zeros. **Elapsed-time arithmetic, which needs no new data:** last case confirmed **2026-06-21**; forecast_date 2026-08-18 is 9 (remainder of June) + 31 (July) + 18 = **58 days later**. At a ~14-day generation interval that is 58/14 = **4.1 generation intervals** with no descendant, consistent with in-country **Rt ≈ 0**. It is **37 days beyond** the maximum ~21-day incubation period and **16 days past** the 42-day two-incubation-period clock from last confirmation (which expired 2026-08-02).

Corroborating snapshot indicators (2026-07-28): `active_contacts_under_follow_up` = **0**; contacts completed 821 / listed 831 = **98.8 %** cleared; `current_admissions` = **0**; alerts verified 594 / total 604 = **98.3 %** worked; 18 recoveries + 2 deaths = 20 = **all cases resolved**. **Read: quiescent; the chain is interrupted.**

A formal end-of-outbreak declaration inside the window would be **administrative, not a curve-shape change**, and is scored `continued_trend`.

### 4.2 Deaths

`cumulative_deaths` = **2** at both snapshot dates, against 20 cases (CFR 2/20 = **10 %**) and 18 recoveries — **zero unresolved cases** that could yield a further death. A new Uganda death requires a new infection first, then a further ~1–3 weeks. **Read: flat with no pipeline whatsoever.**

### 4.3 Confounders — Uganda

- **A 21-day-stale, information-free anchor, for the third run running.** The 2026-08-11 run set the trigger "if the snapshot stays byte-identical for a third consecutive week, treat the Uganda anchor as effectively unmonitored rather than confirmed-zero, and widen `reacceleration`." **That trigger has now unambiguously fired** and I honour it more firmly than last week — but still moderately, because the 58-day elapsed-time argument is independent of dashboard refresh.
- **Trailing zeros are not proof of absence, and detection sensitivity has fallen.** `total_persons_tested` = 2482 is a modest cumulative frozen for 21+ days; with active contacts wound down to 0 and 98.8 % of contacts discharged, the apparatus that produced June's zeros is materially less active. A low-level missed chain would be harder to see. This is the main reason `reacceleration` is not floored.
- **Importation hazard: level high and now *rising*, reversing last week's read.** 15 of 20 Uganda cases were imported (local:imported = 5:15) and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) shows substantial cross-border movement. Last week I discounted this on the grounds that "the DRC source epidemic is now contracting at ~−1.8 %/day". **That premise is false** (§3.1–3.2): DRC is at a record ~94 cases/day and growing at Rt ≈ 1.13–1.29, and its cumulative burden has grown 4209 → **4945** in one week. Importation pressure through the window is therefore **higher and increasing**, which is why Uganda `reacceleration` is raised from last week's 0.06–0.09 to **0.07–0.11** despite 7 extra days of elapsed quiescence.
- **Definitional care at exactly zero.** `plateau` ("levelled off relative to now") is near-degenerate with `continued_trend` at zero, so I reserve it for a distinct real state: **sporadic low-level non-zero incidence** — an isolated importation or two establishing a flat non-zero floor without sustained onward transmission. `peak_decline` is near-impossible below zero (a small cluster stamped out within the window nets to `plateau` under the endpoint rule), so it is held at a **0.01–0.02** floor rather than 0.00.
- **Anchor staleness in lead terms.** `days_from_anchor` runs **26–47 days** for Uganda versus 8–29 for DRC; a newly detected Uganda case could already exist unpublished at forecast_date.

### 4.4 Balance of forces — Uganda

Quiescence still dominates: 0 active contacts, 0 admissions, all 20 cases resolved, **58 days ≈ 4.1 generation intervals** since the last confirmation, 98.8 % of contacts through 21-day follow-up, and the 42-day clock expired 16 days ago. `continued_trend` is strongly modal at **0.88 / 0.86 / 0.84 / 0.82**. Compared **per unit lead time** with last week (0.90 at lead 19, 0.86 at lead 33) this is slightly *lower* confidence: the extra elapsed quiescence is more than offset by the third consecutive information vacuum and by the reversal of the DRC importation-pressure premise.

The only meaningful change channel is `reacceleration` (**0.07 / 0.08 / 0.09 / 0.11**), and it is almost entirely **exogenous**: re-importation from a *growing*, record-incidence DRC epidemic across a busy border, plus reduced detection sensitivity. It stays modest because importation of a *case* is considerably more likely than **renewed sustained transmission**, and only the latter qualifies. `plateau` gets **0.04–0.05** (the sporadic-importation floor), `peak_decline` **0.01–0.02**.

**Uganda deaths** are held strictly and substantially below cases (**0.04 / 0.06 / 0.07 / 0.09** vs 0.12 / 0.14 / 0.16 / 0.18): with **zero unresolved cases**, a death-curve change needs a new infection *plus* the 1–3-week case-to-death lag, which consumes most of even the 26-day +1 lead. Hence death `reacceleration` starts at 0.01 and reaches only 0.06 by +4.

---

## 5. Leading indicators to watch (would move this forecast most)

1. **Whether a *complete* Mon–Sun week (17–23 Aug) prints without gaps, and at what rate.** This is the decisive test. Sustained daily increments **above ~110/day** for 5+ days ⇒ move mass into `reacceleration`. Increments settling in a **85–100/day band** ⇒ `plateau` firms and should take mass from `continued_trend`. Increments **below ~70/day** ⇒ `peak_decline`, **but only if no SitRep is missing/partial in that window** (per confounder 1). Any single day > ~250 is another reconciliation dump, **not** a turn.
2. **Whether the 08-12 → 08-14 column transposition is repaired**, and whether 2325 deaths at 08-15 survives. If the death series is re-parsed materially lower, the death-side acceleration is overstated and death `reacceleration` should fall while death `plateau` rises.
3. **Apparent CFR (47.0 %, re-accelerating to 0.21 pt/day).** Continued steep climb ⇒ more backfill in the pipe ⇒ discount death-side signals in both directions. Flattening ⇒ the death curve becomes a clean transmission signal again and its ~+1.4 %/day growth should be taken at face value.
4. **Unresolved pool (1580, growing ~+1.1 %/day) and recovered share (21.0 %, recoveries up to 30.3/day).** The pool must **stop growing** before any genuine death-curve inflection is possible. A pool that plateaus at the next run is the single best early warning that a death-side `plateau` is arriving, and would justify raising death `plateau` at +2/+3.
5. **The frozen columns: `national_suspected_cases_under_investigation` (last 14673 at 08-05) and `national_cumulative_suspected_cases` (last 08-04).** If the mirror resumes these, the effort/yield decoupling test — the strongest artifact-vs-reality discriminator available — becomes usable again. A large jump in confirmations *accompanied* by a matching jump in investigations means backlog conversion, not transmission.
6. **Isolation prevalence** (`national_suspected_cases_in_isolation`, 570 at 08-11, very noisy: 595 → 704 → 716 → 570). Only a sustained 5+ day move outside the ~570–780 band it has occupied since late July should be read as signal.
7. **Weekly log-ratio trajectory.** The series 0.306 → 0.176 → −0.015 → 0.070 → 0.128 is my main plateau argument via its downward drift. **A sixth value above ~0.13 would break that argument** and should shift mass from `plateau` to `continued_trend`/`reacceleration`; a value near 0.00–0.05 would confirm it.
8. **Further entries in `outdated_INSP_reports.csv`** (still 3) and any new mirror gaps.
9. **Uganda: any non-zero `new_confirmed_cases`; `active_contacts_under_follow_up` off 0; `total_persons_tested` off 2482; `dashboard_as_of_date` advancing past 2026-07-28.** One new case ⇒ move mass from `continued_trend` to `plateau`; a second-generation *local* case ⇒ move decisively to `reacceleration`. A fourth consecutive frozen snapshot ⇒ widen `reacceleration` further still.

---

## 6. Prior-vs-now delta (what changed and why)

| Cell | Prior (2026-08-11) | Now (2026-08-18) | Driver |
|---|---|---|---|
| DRC anchor regime | "flat-to-gently-declining, ~60–70/day, r −0.018/day, Rt 0.77" | **"slow growth, ~94/day, r +0.009/day (2–3 wk), Rt 1.13–1.29"** | **Falsified.** 08-08 → 08-09 = +172 repaid the 08-05→08-07 reporting hole; six clean days at 94.0/day |
| DRC cases `peak_decline` +1…+4 | 0.23 / 0.31 / 0.37 / 0.41 | **0.09 / 0.15 / 0.20 / 0.24** | The decline it rested on was a reporting artifact; and confounder 1 now demands any new decline survive a complete week |
| DRC cases `plateau` | 0.20 / 0.19 / 0.18 / 0.17 | **0.19 / 0.24 / 0.26 / 0.27** | Reference regime is growth again, so a level-off is once more a change; weekly log-ratio decaying 0.24 → 0.06/wk extrapolates to zero in 3–5 weeks |
| DRC cases `reacceleration` | 0.12 / 0.12 / 0.11 / 0.11 | **0.19 / 0.17 / 0.16 / 0.15** | Latest step already +13.7 %/wk; two dumps in four weeks; the backlog-monitoring column is frozen |
| DRC cases `any_substantial_change` | 0.55 / 0.62 / 0.66 / 0.69 | **0.47 / 0.56 / 0.62 / 0.66** | Net slightly lower at +1 (the current regime is freshly and cleanly measured, so short-horizon persistence is more likely) with a wholesale recomposition |
| DRC deaths `any_substantial_change` | 0.48 / 0.56 / 0.62 / 0.66 | **0.40 / 0.49 / 0.56 / 0.61** | Death growth is the most stable quantity in the data (+1.4 %/day identically across 2/3/4-week windows); unresolved pool up 1465 → 1580 |
| Uganda cases | 0.10 / 0.12 / 0.14 / 0.15 (leads 19–40) | **0.12 / 0.14 / 0.16 / 0.18** (leads 26–47) | Longer leads, third information vacuum, and the reversal of the "DRC source contracting" premise — importation pressure is rising, not easing |
| Uganda deaths | 0.03 / 0.05 / 0.06 / 0.08 | **0.04 / 0.06 / 0.07 / 0.09** | Same drivers; still zero unresolved cases ⇒ no death pipeline at all |

**Lesson carried forward.** Two consecutive runs have now been whipsawed by the same mechanism — a gap in SitRep publication reading as a change in incidence. The operational rule adopted here (a turn is not scored as a turn unless it survives a **complete, gapless** reporting week) is the single most important methodological change in this run and is baked into the low +1 `peak_decline` values for both metrics.

---

## 7. Key uncertainties

- **Whether the 94.0/day rate itself survives.** It rests on 08-09 → 08-15, of which 08-12 → 08-15 come from direct PDF-grid parses by a parser with three documented failures. The mirror-only cross-check (84.7/day over 08-04 → 08-11) is reassuring on sign but 10 % lower on level.
- **How much of the death acceleration is backfill.** CFR climbing 0.21 pt/day says a meaningful fraction. If most of it is administrative, the true death Rt is nearer the case Rt (~1.13) than the 1.45 of the latest step, and death `plateau` at +2/+3 is understated.
- **Which reference regime "now" is.** Scoring the anchor at the 2–3-week consensus (Rt 1.13, my choice, §3.6) versus the latest step (Rt 1.29) moves DRC `any_substantial_change` by roughly ±0.05–0.08 at every horizon. Stated, not buried.
- **`plateau` versus `continued_trend` boundary.** With the anchor growing at only ~+0.9 %/day, "stall" and "slow growth continues" are adjacent states separated by ~0.01/day in r. The split between those two buckets is the least robust part of the DRC allocation; their **sum** (0.72 / 0.68 / 0.64 / 0.61 on cases) is far more robust than either alone.
- **Two semi-independent checks have been lost this week** — effort/yield (column frozen since 08-04) and isolation prevalence (revealed as noise). This run relies more heavily on the confirmed-case curve alone than the last one did, and is correspondingly more exposed to a single-series artifact.
- **No onset-date curve, no geographic granularity, no tests-performed series.** Onset curves typically turn 1–2 weeks before reporting curves, so a real inflection may be further along than measured — my +3/+4 `plateau`/`peak_decline` may be too low. Conversely, extension into a new health zone is invisible here and would surface as `reacceleration`.
- **Uganda's information vacuum, now three runs deep.** A 21-day-stale anchor means this week confirms nothing new about Uganda; only the calendar argument (58 days, 4.1 generations) is load-bearing, and if the dashboard has simply stopped, my 0.82–0.88 `continued_trend` is somewhat overconfident.
- **Uganda's expired 42-day clock.** A formal declaration inside the window may remove Uganda from scope on future runs; that is administrative, not a regime change, and is scored `continued_trend` here.

---

## 8. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 16 cells: DRC cases 0.53+0.47, 0.44+0.56, 0.38+0.62, 0.34+0.66; DRC deaths 0.60+0.40, 0.51+0.49, 0.44+0.56, 0.39+0.61; Uganda cases 0.88+0.12, 0.86+0.14, 0.84+0.16, 0.82+0.18; Uganda deaths 0.96+0.04, 0.94+0.06, 0.93+0.07, 0.91+0.09. **All = 1.00 ✓**
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: DRC cases 0.19+0.09+0.19=0.47, 0.24+0.15+0.17=0.56, 0.26+0.20+0.16=0.62, 0.27+0.24+0.15=0.66 ✓; DRC deaths 0.16+0.06+0.18=0.40, 0.20+0.11+0.18=0.49, 0.23+0.16+0.17=0.56, 0.25+0.20+0.16=0.61 ✓; Uganda cases 0.04+0.01+0.07=0.12, 0.04+0.02+0.08=0.14, 0.05+0.02+0.09=0.16, 0.05+0.02+0.11=0.18 ✓; Uganda deaths 0.02+0.01+0.01=0.04, 0.02+0.01+0.03=0.06, 0.02+0.01+0.04=0.07, 0.02+0.01+0.06=0.09 ✓
- **Deaths change ≤ cases change at each horizon:** DRC 0.40≤0.47, 0.49≤0.56, 0.56≤0.62, 0.61≤0.66 ✓; Uganda 0.04≤0.12, 0.06≤0.14, 0.07≤0.16, 0.09≤0.18 ✓
- All probabilities in [0,1]; **no 0.00 and no 1.00 anywhere** ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; **no monotonicity imposed** — DRC `reacceleration` *declines* across horizons for both cases (0.19→0.15) and deaths (0.18→0.16) while `plateau` and `peak_decline` rise ✓
- Row count: 2 metrics × 5 events × 4 horizons = **40 per country** × 2 countries = **80 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Anchors and leads: DRC **2026-08-15** (4945 cases / 2325 deaths), `days_from_anchor` 8/15/22/29; Uganda **2026-07-28** (20 cases / 2 deaths), 26/33/40/47 ✓
- Horizon week-endings are Sundays (verified from `dashboard_as_of_text` "Tuesday, 28 July 2026" ⇒ 2026-08-18 is a Tuesday): **2026-08-23 / 08-30 / 09-06 / 09-13**, all on/after forecast_date ✓
- **Excluded / corrected rows flagged:** the 2026-08-06 row (5 / 53 / 3 / 4 / 2) is a corrupt grid parse and is excluded from all arithmetic; 2026-08-05 is partial; the 2026-08-12/13/14 deaths↔recovered transposition is corrected per §3.0.2 and cross-checked against a mirror-only computation that touches none of those rows ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `reasoning/2026-08-11_turning-point-forecast.md`. The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §3.7 ✓
