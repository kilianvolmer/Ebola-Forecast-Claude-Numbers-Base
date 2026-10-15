# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-08-04 (Tuesday; from run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-08-04.csv` (80 data rows + header = 40 rows/country; no `_v2` needed — `Glob forecasts/turning_points/*` showed only `2026-07-28.csv`)
**Prior companion:** `reasoning/2026-07-28_turning-point-forecast.md` — used as a **prior to update, not to copy**. Its headline read ("DRC still clearly growing, mildly accelerating; substantial-change 0.34→0.50 on cases") is **materially revised downward on growth / upward on change** by the eight new DRC days now in the repo. See §6 for the explicit prior-vs-now delta.

---

## 1. Sources actually read (in-repo only; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-deaths / suspects-in-isolation / suspects-under-investigation, daily, 2026-05-14 → **2026-08-02** (73 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INRB-UMIE/BDBV2026-Data GitHub mirror of INSP (Institut National de Santé Publique, RDC) SitReps. Mirror `latest_date` = **2026-08-01** (3748 cases / 1657 deaths / 708 recovered / 13988 under investigation / 690 in isolation); `insp_fallback` supplies **2026-08-02** direct from **INSP SitRep n°80 of 02-08-2026** (3802 / 1707 / 727 / 275 suspected / 707 isolation / 14466 investigation). Gap fallbacks recorded for 07-24, 07-21, 07-14, 07-12 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshots for **2026-07-21 and 2026-07-28** — all 16 fields **byte-identical** between the two dates (cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_completed_21_day_follow_up 821, contacts_listed_all_time 831, imported 15, local 5, alerts_verified 594, total_alerts 604, total_persons_tested 2482, travellers_screened 5465, inbound 2105, outbound 1714) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "Updated 7 days ago", case series 2026-05-15 → 2026-07-28 (66 rows), latest cumulative cases 20, tested 2482 |
| `data/processed/outdated_INSP_reports.csv` | 3 INSP SitReps superseded/revised (2026-06-01 n°18 and 2026-07-02 n°49 moved 2026-07-24; 2026-05-19 moved 2026-07-28) — direct in-repo evidence that this series is retrospectively revised |
| `reasoning/2026-07-28_turning-point-forecast.md` | Prior forecast, its de-artefacting method for the 2026-07-22 dump, and its stated leading indicators (which I now score against) |

**Source authority / reconciliation.** DRC has a single authoritative chain (INSP SitReps → INRB-UMIE mirror). The mirror's `latest_value` for 2026-08-01 (3748 cases, 1657 deaths, 708 recovered, 13988 investigations, 690 isolation) matches row `2026-08-01` of the daily CSV exactly, and the `insp_fallback` block for 2026-08-02 (3802 / 1707 / 727 / 707 / 14466) matches the final CSV row exactly. **No disagreement to reconcile.** Uganda has one source (national dashboard). I did not mix countries, and I did not mix daily counts with any weekly aggregation — all weekly figures below are differences of the *same* daily cumulative series.

**Calendar / week-ending verification.** `numerical_data_uganda_metadata.json` states **2026-07-28 = Tuesday** ("Tuesday, 28 July 2026"). Hence 2026-08-02 is a **Sunday**, and forecast_date 2026-08-04 is a Tuesday (consistent with the run context). The DRC series' own last date (2026-08-02) is therefore a Sunday week-ending, which independently corroborates the Sunday convention for this outbreak. The first Sunday week-ending **on/after** 2026-08-04 is **2026-08-09**.

**Horizons:** +1 = **2026-08-09**, +2 = **2026-08-16**, +3 = **2026-08-23**, +4 = **2026-08-30**.
`days_from_anchor`: DRC (anchor 2026-08-02) = **7 / 14 / 21 / 28**; Uganda (anchor 2026-07-28) = **12 / 19 / 26 / 33**.

---

## 2. Countries included / excluded

**Included — DRC.** Active, large transmission. **Anchor 2026-08-02: 3802 cumulative confirmed cases, 1707 confirmed deaths** (INSP SitRep n°80).

**Included — Uganda.** **Anchor 2026-07-28: 20 cumulative confirmed cases, 2 deaths.** `local_cases` = 5 documents onward in-country transmission, so this is **not** a single imported/recovered case and cannot be excluded on that ground. But every case is resolved (18 recoveries + 2 deaths = 20), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and `new_confirmed_cases` = 0 on every date 2026-06-22 → 2026-07-28. This is a **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is `reacceleration`, not plateau/peak.

**Excluded.** No third country appears anywhere in `data/processed/` (`Glob data/processed/**/*.csv` returns only the DRC file, `outdated_INSP_reports.csv`, and the two Uganda files), so there is no single-imported-recovered-case country available to exclude on this run. Uganda's own 15 `imported_cases` are importations *into* an included country, not a reason to exclude it (5 local cases followed).

---

## 3. DRC — dynamics read, with arithmetic

All figures are differences of cumulative columns in `DRC_numerical_data_daily.csv`. Because the columns are cumulative, calendar gaps (06-12, 06-26, 06-28, 07-16, 07-28, 07-29) lose no counts provided the window endpoints exist. Only one endpoint I need is missing (2026-06-28); I linearly interpolate it between 06-27 (1274 cases / 360 deaths) and 06-29 (1333 / 399) → **06-28 ≈ 1303.5 cases / 379.5 deaths**, and flag that the two oldest weekly rows below are therefore approximate.

### 3.1 Weekly new confirmed cases, Mon–Sun weeks ending Sunday (anchored on 2026-08-02)

| Week (Mon–Sun) | Arithmetic | New confirmed cases |
|---|---|---|
| W−5 22–28 Jun | 1303.5 − 1003 | ~300 |
| W−4 29 Jun–05 Jul | 1624 − 1303.5 | ~321 |
| W−3 06–12 Jul | 1963 − 1624 | 339 |
| W−2 13–19 Jul | 2423 − 1963 | 460 |
| W−1 20–26 Jul | 3262 − 2423 | **839 raw** (adj. **536**) |
| **W0 27 Jul–02 Aug** | 3802 − 3262 | **540** |

Sum check 13 Jul–02 Aug: 460 + 839 + 540 = 1839 = 3802 − 1963 ✓

### 3.2 The 2026-07-22 backlog dump, re-derived on Sunday weeks

Daily case increments inside W−1: 07-20 **+50** (2473−2423), 07-21 **+63**, 07-22 **+369** (2905−2536), 07-23 **+68**, 07-24 **+102**, 07-25 **+125**, 07-26 **+62**. Sum = 50+63+369+68+102+125+62 = **839** ✓
Daily death increments inside W−1: 07-20 **+32**, 07-21 **+34**, 07-22 **+236** (1269−1033), 07-23 **+40**, 07-24 **+45**, 07-25 **+51**, 07-26 **+32**. Sum = **470** ✓

One day contributing 369/839 = **44%** of the week's cases and 236/470 = **50%** of its deaths, against neighbours of 50–125 cases and 32–51 deaths, is a **retrospective reconciliation**, not a one-day transmission event; `outdated_INSP_reports.csv` documents that INSP SitReps do get superseded. De-artefacting by median imputation (same method as the prior run, for comparability):

- Non-07-22 case increments 50, 62, 63, 68, 102, 125 → median (63+68)/2 = **65.5** → W−1_adj(cases) = 839 − 369 + 66 = **536**
- Non-07-22 death increments 32, 32, 34, 40, 45, 51 → median (34+40)/2 = **37** → W−1_adj(deaths) = 470 − 236 + 37 = **271**

**W0 has no comparable dump.** The largest single-day print in W0 is 07-27 **+98** (3360−3262); the 3-day block 07-28→07-30 is 3605 − 3360 = **245**, i.e. **81.7/day**, entirely in line with its neighbours; then 07-31 **+69**, 08-01 **+74**, 08-02 **+54**. So W0 = 540 is a clean week.

### 3.3 Growth rate, doubling time, Rt proxy — cases

Week-over-week ratios on the de-artefacted series: 321/300 = **1.07**; 339/321 = **1.06**; 460/339 = **1.36**; 536/460 = **1.17**; **540/536 = 1.007**.

- **Latest week (W0 / W−1_adj):** ratio 1.007 → r = ln(1.007)/7 = 0.0070/7 = **+0.0010 /day**; Td = ln2/r ≈ 700 d (i.e. effectively **no doubling**); Rt ≈ ratio^(14/7) = 1.007² = **1.01**
- **Daily-rate cross-check, artifact-free** (excluding 07-22 entirely): 13–19 Jul = 460/7 = **65.7/day**; 20–26 Jul excl. 07-22 = (50+63+68+102+125+62)/6 = 470/6 = **78.3/day**; 27 Jul–02 Aug = 540/7 = **77.1/day**. Sequence **65.7 → 78.3 → 77.1**: ratio 1.19 then **0.985**. r over the last step = ln(0.985)/7 = **−0.0022 /day**, Rt ≈ exp(−0.0022×14) = **0.97**
- **3-week span (W−2 → W0):** 540/460 = 1.174 over 14 d → r = 0.1604/14 = **+0.0115 /day** → Td = **60 d**; Rt ≈ exp(0.161) = **1.17**
- **4-week span (W−4 → W0):** 540/321 = 1.682 over 28 d → r = 0.5200/28 = **+0.0186 /day** → Td = **37.3 d**; Rt ≈ exp(0.260) = **1.30**
- **30-day cumulative (1528 on 07-03 → 3802 on 08-02):** ratio 2.488 → r = 0.9114/30 = **+0.0304 /day**, Td 22.8 d — retained only as the *slowest-moving* estimator; cumulative-ratio r structurally lags incidence and is the least informative about the current regime.

**Read: DRC cases have gone from clear growth to a nascent plateau.** The multi-week backdrop is still growth (4-week Rt ≈ 1.30, Td ≈ 37 d — already much slower than the 17–27 d the prior run measured), but the last 7–13 days are **flat**: Rt proxy **0.97–1.01**, r ≈ **0.000 ± 0.002 /day**, incidence pinned at **~77–78 cases/day** for two consecutive weeks. Crucially the prior run's own leading indicator #1 — "if daily increments settle at 60–80/day, the last-3-day 98/day was post-dump catch-up and plateau should rise" — has **resolved in favour of the plateau branch**: W0's dailies are 98, ~82, ~82, ~82, 69, 74, 54, mean 77.1, squarely inside that band and with the last three days the lowest of the week.

### 3.4 Growth rate, doubling time — deaths

| Week (Mon–Sun) | Arithmetic | New confirmed deaths |
|---|---|---|
| W−5 22–28 Jun | 379.5 − 254 | ~126 |
| W−4 29 Jun–05 Jul | 521 − 379.5 | ~142 |
| W−3 06–12 Jul | 719 − 521 | 198 |
| W−2 13–19 Jul | 967 − 719 | 248 |
| W−1 20–26 Jul | 1437 − 967 | **470 raw** (adj. **271**) |
| **W0 27 Jul–02 Aug** | 1707 − 1437 | **270** |

Ratios (de-artefacted): 142/126 = **1.13**; 198/142 = **1.39**; 248/198 = **1.25**; 271/248 = **1.09**; **270/271 = 0.996**.

- **Latest week:** r = ln(0.996)/7 = **−0.0005 /day** → flat; Rt-equivalent ≈ **1.00**
- **Daily-rate cross-check:** 13–19 Jul = 248/7 = **35.4/day**; 20–26 Jul excl. 07-22 = (32+34+40+45+51+32)/6 = 234/6 = **39.0/day**; 27 Jul–02 Aug = 270/7 = **38.6/day**. Sequence **35.4 → 39.0 → 38.6**, ratio 1.10 then **0.99** — the same two-week plateau seen in cases. W0 dailies: 07-27 **+50**, 07-28→30 **+100** (33.3/day), 07-31 **+34**, 08-01 **+36**, 08-02 **+50**.
- **4-week span (W−4 → W0):** 270/142 = 1.908 over 28 d → r = 0.6461/28 = **+0.0231 /day** → Td = **30.0 d**; Rt-equiv exp(0.323) = **1.38**

**Read: deaths are plateauing in lockstep with cases, ~1 week behind in level terms.** Apparent CFR among confirmed: 1033/2536 = **40.7%** (07-21) → 1405/3200 = **43.9%** (07-25) → 1707/3802 = **44.9%** (08-02). Note the *rate* of climb has collapsed: +3.2 points over 4 days to 07-25, then only **+1.0 point over 8 days** to 08-02. That is consistent with the 07-22 death backfill having been largely worked through, which makes the death series more interpretable as transmission than it was last week (prior run's leading indicator #4, partially resolved). Recovered share is rising: 571/3200 = **17.8%** (07-25) → 727/3802 = **19.1%** (08-02), with 727 − 571 = **156 recoveries in 8 days = 19.5/day** vs 105 in the 7 days before = 15.0/day (prior indicator #5, resolving favourably).

### 3.5 Confounder assessment — DRC

1. **Right-truncation at the anchor is the single biggest threat to the plateau read.** The anchor 2026-08-02 is only 2 days before forecast_date and comes from `insp_fallback` (SitRep n°80) rather than the mirror, whose own `latest_date` is 2026-08-01. The 08-02 increment of **+54 cases** is the lowest single-day print since 07-20's +50, and 08-01/08-02 (74, 54) sit below the W0 mean of 77.1. If the last 1–2 days are incomplete and get revised up, W0 is understated and the true W0/W−1_adj ratio is >1.0 — i.e. **the flatness is partly manufactured by truncation.** This is why I do **not** score the plateau as already-established fact and keep `continued_trend` as a strong contender at +1.
2. **The de-artefacted W−1 is a construct.** My W0/W−1 = 1.007 depends on median-imputing 07-22 at 66 cases. If the 07-22 dump contained mostly *recent* cases, the true W−1 was higher and DRC is already in **decline** (W0/W−1 < 1) — pushing mass toward `peak_decline`. If it contained mostly *old* cases belonging to June/early-July weeks, the true W−1 was lower and DRC is still in **modest growth** — pushing mass toward `continued_trend`. Reallocating the ~303-case excess evenly over the four weeks before 07-22 gives W−2 ≈ 536, W−1 ≈ 536, W0 = 540, i.e. an even flatter **three-week** plateau; concentrating it all in W−2 gives 763 → 536 → 540, i.e. a peak already past. The plausible band on the last WoW ratio is roughly **0.75–1.25**. This two-sidedness is why `plateau` (net near-zero) carries the largest single change-mass and why `reacceleration` keeps a ~0.11–0.13 floor.
3. **Effort is still rising while yield falls — the deceleration looks real, not effort-driven.** `national_suspected_cases_under_investigation`: 8382 (07-13) → 12010 (07-25) → 13882 (07-27) → 13988 (08-01) → **14466 (08-02)**. Growth 07-25 → 08-02 (8 d): 14466/12010 = 1.2045 → r = ln(1.2045)/8 = 0.1861/8 = **+0.0233 /day**, versus 07-13 → 07-25 (12 d): 12010/8382 = 1.4328 → r = 0.3597/12 = **+0.0300 /day**. So investigation volume is still expanding at **2.3 %/day** while confirmed-case incidence has gone to **~0 %/day**. Last week the two were nearly identical (0.031 vs 0.030 /day) and therefore inseparable; **this week they have decoupled**, which resolves the prior run's leading indicator #2 in favour of a *genuine* deceleration rather than a plateau in ascertainment. Crude yield: W0 confirmed / W0 investigation increment = 540 / (14466 − 12122) = 540/2344 = **23.0%**, versus W−1 de-artefacted 553 / (12010 − 10517) = **37.0%**. Falling yield with rising effort is the strongest pro-inflection signal in this dataset. Caveat: this column is **non-monotone** (10517 on 07-18 → 9623 on 07-20 → 10765 on 07-21), so it is revised and the ratios are noisy; I use the direction, not the level.
4. **Isolation prevalence flat-to-falling — genuinely ambiguous.** `national_suspected_cases_in_isolation`: 773 (07-25) → 723 (07-26) → 733 (07-27) → 748 (07-30) → 760 (07-31) → 690 (08-01) → **707 (08-02)**: −8.5% over 8 days, against +20% in investigations. Either (a) fewer suspects are meeting isolation criteria because incidence really is falling (pro-`peak_decline`), or (b) isolation/lab throughput is **capacity-capped**, mechanically flattening confirmations (an **artifactual plateau**). The prior run flagged exactly this as indicator #3 and it has resolved *downward*, which is the ambiguous direction — it does not discriminate. It is a reason `plateau` outweighs `peak_decline` at short horizons.
5. **Unresolved-case overhang has grown.** 3802 − 1707 − 727 = **1368** confirmed cases neither dead nor recovered (vs 1224 on 07-25). With ~45% apparent CFR, this pool guarantees continued substantial death accrual for weeks irrespective of what new cases do — the strongest single argument for `continued_trend` on **deaths** at +1/+2, and the reason death `peak_decline` is pushed later and smaller than case `peak_decline`.
6. **A 14,466-deep investigation backlog is a live reacceleration-artifact channel.** If lab or field throughput expands, a slice of that backlog can convert to confirmations in a single SitRep — printing as `reacceleration` with no change in transmission. Combined with the demonstrated supersession behaviour in `outdated_INSP_reports.csv`, this keeps `reacceleration` off the floor at every horizon.
7. **Mislabelled column, unchanged from last run.** `national_cumulative_suspected_cases` is non-monotone (246 → 1077 → 349 → 220 → … → 340 → 275), so despite its name it is a periodic count, not a cumulative. I again derive **no** test-positivity series from it; the effort/yield analysis in (3) is my positivity proxy. `national_cumulative_suspected_deaths` is stale (mirror `latest_date` 2026-07-11) and unusable for current dynamics.
8. **Calendar gaps at 07-28 and 07-29.** Handled by cumulative differencing (3605 − 3360 = 245 over 3 days). No count is lost, but I cannot see whether one of those days held a sub-dump; the 3-day mean of 81.7/day bounds any such dump at ≤245.

### 3.6 Balance of forces — DRC

**Toward a downward turn (plateau / peak_decline):** two consecutive flat weeks (78.3 then 77.1 cases/day; 39.0 then 38.6 deaths/day); 4-week doubling time has stretched from the prior run's 17–27 d to **37 d** on cases and **30 d** on deaths; **effort/yield decoupling** (investigations +2.3%/day, confirmations 0%/day, yield 37% → 23%); apparent-CFR climb decelerating from 0.8 pt/day to 0.13 pt/day (backfill clearing); recoveries accelerating (15.0 → 19.5/day); the epidemic is now large (3802 confirmed) so susceptible depletion and behaviour change in the index health zones start to bite.

**Against a downward turn (continued_trend):** one to two weeks of flatness is **≤1 generation interval** at a ~14-day generation time — not yet an established regime; the anchor day itself (+54) is the most truncation-exposed print in the series; the flat comparison rests on a constructed W−1; the 4-week trend is still Rt ≈ 1.30; and — a qualitative judgement, explicitly **not** an in-repo number — **Bundibugyo virus has no licensed vaccine or licensed therapeutic** (Ervebo and the licensed mAbs are Zaire-specific), so the abrupt ring-vaccination-driven collapses seen in recent EBOV outbreaks are unavailable here, which lengthens the expected plateau and lowers the chance of a *fast* sustained decline within 4 weeks.

**Toward reacceleration:** the 14,466-case investigation backlog convertible by a throughput change (confounder 6); demonstrated SitRep supersession (another reconciliation would print as a jump); geographic extension into new or denser health zones, which the repo contains no breakdown to rule out; and the fact that Uganda's 15 importations prove the epidemic has already been exporting.

**Resulting DRC-cases allocation.** `continued_trend` falls from **0.48** (+1) to **0.33** (+4) — no longer modal beyond +1, a substantial revision from the prior run's 0.66 → 0.50, driven entirely by the new W0 data. Within change-mass, `plateau` is the largest single regime at every horizon (**0.33 → 0.28**) because a net-near-zero endpoint is where both the pro-inflection evidence and the two-sided artifact uncertainty land, and because it is the regime that absorbs paths that dip and rebound. `peak_decline` climbs steeply with lead time (**0.06 → 0.28**): at +1 (7 days from anchor) there is barely time to establish *sustained* decline from a standing plateau, but by +3/+4 (21–28 days ≈ 1.5–2 generations) a real turn that began in late July should be unmistakable. `reacceleration` is held near-flat and slightly decaying (**0.13 → 0.11**) — the artifact and geographic-spread channels do not strengthen with lead time, and accumulating plateau evidence progressively crowds them out.

**DRC deaths** are assigned uniformly **lower** change probability than cases at the same horizon (0.45/0.52/0.58/0.63 vs 0.52/0.59/0.64/0.67), which respects the required ordering and the mechanism: the **1368**-case unresolved pool plus the 1–3-week case-to-death lag mean the death curve at +1/+2 is largely determined by case incidence already banked in W−1/W0, so a case-side turn cannot yet propagate. Death `peak_decline` is correspondingly pushed later and kept smaller (**0.03 → 0.23**). Death `plateau` is essentially flat across horizons (0.30/0.31/0.30/0.29) because deaths are *already* flat week-on-week and a level endpoint is the single most likely outcome at every lead — the mass migrating out of `continued_trend` with lead time goes almost entirely into `peak_decline`, not into `plateau`.

**Framing note (material to interpretation).** I score the **reference "current trajectory" as the multi-week growth regime** (4-week Rt ≈ 1.30, Td ≈ 37 d), not as the one-week flat print, because one flat week is under one generation interval and is confounded by the constructed W−1 and by right-truncation at 08-02. A *confirmed* level-off at a horizon therefore counts as `plateau` (a substantial change), not as `continued_trend`. Under the alternative framing — treating the anchor as *already* plateaued — much of my `plateau` mass would reclassify as `continued_trend` and DRC's `any_substantial_change` would drop by roughly 0.25–0.30 at each horizon, with `peak_decline` and `reacceleration` unchanged. This is the single largest structural sensitivity in the DRC numbers and I state it rather than bury it.

---

## 4. Uganda — dynamics read, with arithmetic

### 4.1 Cases

From `numerical_data_uganda_cases.csv`: cumulative = 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on **every** date from **2026-06-22 through 2026-07-28** inclusive = **37 consecutive zero days** (up from 30 at the prior run). Weekly new cases: week ending 06-21 = 20 − 19 = **1**; 06-22–06-28 = **0**; 06-29–07-05 = **0**; 07-06–07-12 = **0**; 07-13–07-19 = **0**; 07-20–07-26 = **0**; 07-27–07-28 (partial) = **0**.

Growth rate: r is not estimable from a run of zeros; incidence went 1 → 0, so the halving time is effectively immediate. With a ~14-day generation interval, 37 zero days = 37/14 = **2.6 generation intervals** with no descendant of the 2026-06-21 case, consistent with **in-country Rt ≈ 0** and an interrupted chain. 37 days also exceeds the maximum ~21-day incubation period by 16 days.

Corroborating snapshot indicators (2026-07-28, identical to 2026-07-21): `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.8%** cleared; `current_admissions` = **0**; `alerts_verified` 594 / `total_alerts` 604 = **98.3%** worked; 18 recoveries + 2 deaths = 20 = **all cases resolved**. **Read: quiescent — the chain is interrupted.**

**42-day clock.** Last case confirmed 2026-06-21; 2026-06-21 + 42 days = **2026-08-02**, which is **already past** at forecast_date (44 days elapsed). The formal clock runs from the last case's second negative test or safe burial rather than from confirmation, so a declaration may land a little later, plausibly inside the +1/+2 window. A formal end-of-outbreak declaration is **not** a curve-shape change — under this taxonomy it is `continued_trend`, and I have scored it that way.

### 4.2 Deaths

`cumulative_deaths` = **2** at both 2026-07-21 and 2026-07-28, against 20 cases (CFR 2/20 = **10%**) and 18 recoveries — i.e. **zero unresolved cases** that could generate a further death. The death series is flat at 2 with **no pipeline whatsoever**: a new Uganda death requires a new infection first, then a further ~1–3 weeks. **Read: flat/quiescent, structurally lagging cases by more than the +1 lead.**

### 4.3 Confounders — Uganda

- **The snapshot is byte-identical across 7 days.** All 16 fields for 2026-07-28 exactly reproduce 2026-07-21, including `total_persons_tested` = 2482 and `travellers_screened` = 5465. Two readings, and I cannot distinguish them from the repo: (a) genuinely nothing happened, or (b) the dashboard header advanced to "Tuesday, 28 July 2026" without the underlying statistics being refreshed. The metadata's `dashboard_updated_relative` = "Updated 7 days ago" is *itself* unchanged from the prior run's snapshot, which mildly favours reading (b) as at least partly true. Either way, the **new information content of this week's Uganda anchor is close to zero** — which is why my Uganda numbers move only slightly from the prior run despite 7 more zero days.
- **Trailing zeros are not proof of absence, and sensitivity is now lower.** `total_persons_tested` = 2482 is a modest cumulative and has not moved in 7 days; with `active_contacts_under_follow_up` wound down to 0 and 98.8% of contacts discharged, the surveillance apparatus that produced the zeros in June is materially less active now. A low-level missed chain would be harder to see. This is the main reason `reacceleration` is not pushed to the floor.
- **Importation hazard: level up, growth down.** 15 of 20 Uganda cases were imported (local:imported = 5:15 = 0.33) and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) shows substantial cross-border movement. The DRC source epidemic is now **larger in level** than at the prior run (3802 vs 3200 confirmed; ~77 cases/day) but is **no longer doubling on a 17–27-day clock** — the 4-week Td has stretched to ~37 d and the last two weeks are flat. So importation pressure through the horizon window is roughly **constant and high** rather than compounding, which supports a *gently* rising `reacceleration` with lead time (simple accumulation of exposure time) rather than the steeper rise a doubling source epidemic would justify.
- **Definitional care for a series sitting at exactly zero.** `plateau` ("levelled off relative to now") is near-degenerate with `continued_trend` at zero. I reserve `plateau` for a distinct real state: **sporadic low-level non-zero incidence** — an isolated importation or two establishing a flat non-zero floor without sustained onward transmission. `peak_decline` is close to impossible below zero (a small cluster that rises and is stamped out within the window nets to `plateau` under the stated endpoint rule), so it is held at a **0.01–0.02** floor rather than 0.00.
- **Anchor staleness.** `days_from_anchor` runs **12–33 days** for Uganda versus 7–28 for DRC. A newly detected Uganda case could already exist unpublished at forecast_date.

### 4.4 Balance of forces — Uganda

The in-country picture is dominated by quiescence: 0 active contacts, 0 admissions, all 20 cases resolved, **37 zero days ≈ 2.6 generation intervals**, 98.8% of contacts through 21-day follow-up, and the 42-day clock from last confirmation **already expired**. `continued_trend` is therefore strongly modal and slightly **higher** than the prior run (0.91/0.89/0.87/0.85 vs 0.89/0.86/0.84/0.82) — seven additional zero days plus clock expiry earn a modest upgrade, deliberately modest because the snapshot carried no new information (confounder 1) and because detection sensitivity has fallen.

The only meaningful change channel is `reacceleration`, and it is almost entirely **exogenous** — re-importation from a still-large DRC epidemic across a busy border. It rises with lead time (**0.05 → 0.09**) purely through accumulated exposure time, and stays modest for two reasons: importation of a *case* is considerably more likely than **renewed sustained transmission**, and only the latter qualifies as `reacceleration`; and the DRC source is flattening rather than compounding. `plateau` gets 0.03–0.04 (the sporadic-importation floor), `peak_decline` 0.01–0.02.

**Uganda deaths** are held strictly and substantially below cases (0.04/0.06/0.07/0.08 vs 0.09/0.11/0.13/0.15) because with **zero unresolved cases** a death-curve change requires a new infection *plus* the 1–3-week case-to-death lag — which exceeds the +1 lead (12 days) outright and most of the +2 lead. Hence death `reacceleration` starts at 0.01 while case `reacceleration` starts at 0.05.

---

## 5. Leading indicators to watch (would move this forecast most)

1. **DRC daily case increments 08-03 → 08-09, and revisions to 08-01/08-02.** If 08-02's +54 is revised up materially, the two-week plateau partly dissolves and mass should return to `continued_trend`. If the dailies stay in the 50–80 band, `plateau` firms and `peak_decline` should be marked up at +2/+3. If they break below ~45/day for 4+ consecutive days, shift decisively to `peak_decline`. Any single day > ~250 is another reconciliation dump, **not** a turn.
2. **Effort/yield decoupling — the single most diagnostic series.** Keep tracking `national_suspected_cases_under_investigation` (14466 at 08-02, +2.3%/day) against confirmed incidence (0%/day). If effort keeps growing while confirmations stay flat or fall, the deceleration is genuine and `peak_decline` deserves more weight. If the two re-converge (both decelerating together), the plateau is ascertainment-driven and `continued_trend` should recover.
3. **`national_suspected_cases_in_isolation`** (773 → 707 over 8 days, while investigations rose 20%). A break **upward** means capacity expanded and any apparent plateau was capacity-capped/artifactual; continued decline alongside rising investigations increasingly favours a real decline in true incidence.
4. **Apparent CFR among confirmed (44.9%, climb decelerating from 0.8 to 0.13 pt/day).** If it plateaus, death backfill is cleared and the death series is trustworthy as transmission signal. If it resumes climbing steeply, more backfill is in the pipe and death-side plateau/decline reads should be discounted.
5. **Unresolved pool (1368) and recovered share (19.1%, recoveries 19.5/day and rising).** A rising recovered share and shrinking unresolved pool would precede any genuine death-curve inflection; a *growing* unresolved pool means the death plateau is temporary and `continued_trend` on deaths should hold at +3/+4.
6. **Whether the DRC mirror catches up.** The mirror's `latest_date` is 2026-08-01 with 07-28 and 07-29 absent and 08-02 supplied only via `insp_fallback`. Persistent gaps and further entries in `outdated_INSP_reports.csv` raise the odds that the *next* observed "turn" in either direction is a reporting artifact.
7. **Uganda: any non-zero `new_confirmed_cases`; `active_contacts_under_follow_up` moving off 0; `total_persons_tested` moving off 2482.** One new case ⇒ shift mass from `continued_trend` to `plateau`; a second-generation *local* case ⇒ shift decisively to `reacceleration`. If the snapshot stays byte-identical for a third consecutive week, treat the Uganda anchor as effectively unmonitored rather than as confirmed-zero, and widen `reacceleration` slightly.

## 6. Prior-vs-now delta (what changed and why)

| Cell | Prior (2026-07-28) `any_substantial_change` | Now (2026-08-04) | Driver |
|---|---|---|---|
| DRC cases +1…+4 | 0.34 / 0.40 / 0.45 / 0.50 | **0.52 / 0.59 / 0.64 / 0.67** | W0 = 540 vs W−1_adj = 536 (ratio 1.007); daily rate 78.3 → 77.1; 4-week Td stretched 17–27 d → 37 d; effort/yield decoupled |
| DRC deaths +1…+4 | 0.30 / 0.34 / 0.39 / 0.44 | **0.45 / 0.52 / 0.58 / 0.63** | W0 = 270 vs W−1_adj = 271 (ratio 0.996); daily 39.0 → 38.6; CFR climb decelerating (backfill clearing) |
| Uganda cases +1…+4 | 0.11 / 0.14 / 0.16 / 0.18 | **0.09 / 0.11 / 0.13 / 0.15** | 7 more zero days (30 → 37 ≈ 2.6 generations); 42-day clock from last confirmation expired 08-02; offset by a byte-identical, information-free snapshot |
| Uganda deaths +1…+4 | 0.05 / 0.07 / 0.09 / 0.10 | **0.04 / 0.06 / 0.07 / 0.08** | Same, plus still zero unresolved cases ⇒ no death pipeline |

The DRC revision is large and deliberate: the prior run explicitly nominated "daily increments settling at 60–80/day" as the decisive test between post-dump catch-up and a real plateau, and the new week (mean 77.1/day, last three days 69/74/54) came in on the plateau side, while the effort/yield decoupling removed the prior run's main reason to distrust any measured deceleration.

## 7. Key uncertainties

- **Right-truncation vs. real turn at the DRC anchor.** The whole plateau read hangs on W0 = 540 being complete. 08-02 came via `insp_fallback` two days before forecast_date and printed the week's lowest increment (+54). If it is revised up, I have over-called the plateau.
- **Artifact vs. truth in the 07-22 dump, still unresolved.** The 0.75–1.25 band on the latest WoW ratio (confounder 2) means the data cannot yet distinguish "flat", "already declining", and "still growing modestly". `plateau` carrying the largest change-mass is the honest expression of that.
- **Which reference regime "now" is.** Scoring the anchor as multi-week growth (Rt ≈ 1.30) versus as an established plateau (Rt ≈ 1.00) moves DRC `any_substantial_change` by ~0.25–0.30 at every horizon. I chose the former and stated it in §3.6; a reader preferring the latter should mentally reclassify most of my `plateau` mass as `continued_trend`.
- **Capacity cap vs. epidemiology.** Falling isolation prevalence (773 → 707) alongside a 14,466-deep investigation backlog is exactly the configuration in which confirmations flatten for logistical reasons. The repo has no lab-throughput or tests-performed series for DRC to settle this.
- **No qualitative or geographic granularity.** `data/processed/` contains no SitRep narrative text, no WHO weekly bulletin, no health-zone breakdown and no epidemic curve by **onset** date. I therefore cannot distinguish intensification in existing zones from extension into new ones, nor convert reporting-date to onset-date counts. Onset curves typically turn 1–2 weeks *before* reporting curves, so a real inflection may be further along than the reporting-date plateau suggests — an argument that my `peak_decline` at +3/+4 could be too low.
- **Uganda's information vacuum.** A byte-identical 7-day snapshot means this week's Uganda anchor confirms almost nothing. If the dashboard is simply not being refreshed, my 0.85–0.91 `continued_trend` is overconfident.
- **Uganda's 42-day clock.** A formal end-of-outbreak declaration inside the window may remove Uganda from scope on future runs; that is administrative, not a regime change, and is scored `continued_trend` here.

## 8. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 16 (country × metric × horizon) cells: DRC cases 0.48+0.52, 0.41+0.59, 0.36+0.64, 0.33+0.67; DRC deaths 0.55+0.45, 0.48+0.52, 0.42+0.58, 0.37+0.63; Uganda cases 0.91+0.09, 0.89+0.11, 0.87+0.13, 0.85+0.15; Uganda deaths 0.96+0.04, 0.94+0.06, 0.93+0.07, 0.92+0.08. **All = 1.00 ✓**
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: DRC cases 0.33+0.06+0.13=0.52, 0.32+0.14+0.13=0.59, 0.29+0.23+0.12=0.64, 0.28+0.28+0.11=0.67 ✓; DRC deaths 0.30+0.03+0.12=0.45, 0.31+0.09+0.12=0.52, 0.30+0.16+0.12=0.58, 0.29+0.23+0.11=0.63 ✓; Uganda cases 0.03+0.01+0.05=0.09, 0.03+0.01+0.07=0.11, 0.04+0.01+0.08=0.13, 0.04+0.02+0.09=0.15 ✓; Uganda deaths 0.02+0.01+0.01=0.04, 0.02+0.01+0.03=0.06, 0.02+0.01+0.04=0.07, 0.02+0.01+0.05=0.08 ✓
- **Deaths change ≤ cases change at each horizon:** DRC 0.45≤0.52, 0.52≤0.59, 0.58≤0.64, 0.63≤0.67 ✓; Uganda 0.04≤0.09, 0.06≤0.11, 0.07≤0.13, 0.08≤0.15 ✓
- All probabilities in [0,1]; **no 0.00 and no 1.00 anywhere** ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; no monotonicity imposed — DRC `reacceleration` deliberately *declines* 0.13→0.11 and DRC-cases `plateau` *declines* 0.33→0.28 across +1→+4 while `peak_decline` rises 0.06→0.28; DRC-deaths `plateau` is non-monotone (0.30, 0.31, 0.30, 0.29) ✓
- Row count: 2 metrics × 5 events × 4 horizons = **40 per country** × 2 countries = **80 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Anchors and lead times: DRC 2026-08-02 (3802 cases / 1707 deaths), `days_from_anchor` 7/14/21/28; Uganda 2026-07-28 (20 cases / 2 deaths), 12/19/26/33 ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or `reasoning/2026-07-28_turning-point-forecast.md`. The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §3.6 ✓
- The 2026-06-28 cumulative value is **interpolated** (1303.5 cases / 379.5 deaths) and the two weekly rows depending on it (W−5, W−4) are marked approximate; no conclusion rests on them alone ✓
