# Cross-border spillover forecast — BDBV 2026 outbreak (sources: DRC + Uganda)

- **forecast_date:** 2026-09-15 (supplied by run context; weekday reconciled in §3 — the repo's own data say **Tuesday**, not Monday, but this does not change the horizon set)
- **anchor_date:** 2026-09-12 (latest affected-country date carrying confirmed cases and confirmed deaths; INSP SitRep **n.121**; see §1.1)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-09-15.csv` (80 data rows + header; **no `_v2` suffix** — `forecasts/spread/` contained only 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01 and 09-08 before this run)
- **Prior companion:** `reasoning/2026-09-08_spread-forecast.md` — used as a **prior only**. Its hazard-model *structure* (Poisson onset hazard, per-neighbour shares, q vector, derived f vector) is reused where it was evidence-anchored; its *level* and its hazard-growth term `g` are **re-measured on new data** (§4.1, §5.2). Not copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered, cumulative suspected, suspected in isolation, suspected under investigation; daily rows 2026-05-14 → **2026-09-12** (114 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date`/`latest_value`: confirmed cases **2026-09-10 = 7022**, confirmed deaths **2026-09-10 = 3398**, recovered **2026-09-10 = 1671**, suspected in isolation **2026-09-10 = 837**, cumulative suspected 2026-08-04 = 270, suspected under investigation 2026-08-04 = 13393, suspected deaths 2026-07-11 = 91. Plus `insp_fallback` for **2026-09-12 (SitRep n.121)**, new `insp_gap_fallbacks` for 2026-09-11 (n.120) and 2026-09-12 (n.121), `parser_preferred_dates` (2026-08-08, 2026-08-25) and the full `github_parser_conflicts` log |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows); cumulative flat at **20** since **2026-06-21** (last new case, +1 that day) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields each: imported 15 / local 5, contacts, alerts, admissions, traveller screening, `total_persons_tested` 2482 → **3525** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 49 days ago"**, `case_series_end` 2026-07-28, `latest_cumulative_confirmed_cases` **20**, `latest_total_persons_tested` **3525** |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log (3 rows, unchanged) — evidence the INSP ingestion pipeline actively revises/harmonises the series |
| `reasoning/2026-09-08_spread-forecast.md` | Prior companion: previous λ vector and shares, q vector, F_D assumption, level calibration (λ̄ = 0.0077678, Σλ = 0.0700, g = 0.94, H₄ = 3.9445, expected onsets 0.276) |

### 1.1 Authority / source-agreement check, and the choice of anchor

All DRC figures are **INSP / national MoH** (no aggregator anywhere in the chain), so there is **no MoH-vs-aggregator conflict to reconcile**. The GitHub per-column `latest_value`s agree **exactly** with the combined CSV on their matching date **2026-09-10**: confirmed 7022 / deaths 3398 / recovered 1671 / in isolation 837.

The two most recent rows are **primary-SitRep-only**, from `insp_gap_fallbacks`:

| Date | Source | confirmed | deaths | recovered | in isolation |
|---|---|---|---|---|---|
| 2026-09-10 | GitHub **and** CSV (doubly sourced) | 7022 | 3398 | 1671 | 837 |
| 2026-09-11 | SitRep **n.120** only | 7113 | 3437 | — (not in grid) | — (not in grid) |
| **2026-09-12** | SitRep **n.121** only | **7200** | **3475** | (captured as "7", rejected) | — (not in grid) |

**Anchor = 2026-09-12.** It is the latest date with the two columns this forecast actually uses (confirmed cases, confirmed deaths), and its source is the *primary* INSP SitRep PDF — the most authoritative leg in the chain, not a downstream mirror. Both values are monotone against 09-11 (7113 → 7200; 3437 → 3475) and against 09-10.

**One malformed capture on the anchor date, correctly handled upstream.** The 2026-09-12 fallback records `national_cumulative_recovered_cases: "7"`. Recovered cannot fall from 1671 (09-10) to 7, so this is a grid mis-capture; the combiner **declined to write it** and the CSV carries a blank for recovered on 09-11 and 09-12. I use neither. No column I rely on is affected. This is the same class of artefact the pipeline has repeatedly self-corrected (§1.2).

**No new matching-date disagreements.** `github_parser_conflicts` still ends at **2026-08-25** (deaths: `github_value` 2755 vs `parser_value` 2744, resolved `parser_preferred_override` in favour of the primary SitRep n.103 parse — retained, as reconciled last run). No September conflict exists. The older `parser_preferred_date` 2026-08-08 (confirmed 4294) likewise stands. Neither date is a window endpoint in §4.1, so the reconciliation has **nil** effect at 2 dp.

Uganda's `2026-07-28` snapshot is **unchanged for a fourth consecutive run** (all 15 fields identical, `total_persons_tested = 3525`, corroborated by `latest_total_persons_tested`).

### 1.2 Data integrity

The confirmed-case and confirmed-death columns are **monotone without exception from 2026-08-06 to the anchor**. The full run of new daily values since the last anchor is clean:

6604 → 6686 → 6757 → 6843 → 6942 → 7022 → 7113 → **7200** (confirmed)
3175 → 3226 → 3267 → 3310 → 3349 → 3398 → 3437 → **3475** (deaths)

Every tail artefact flagged in the runs of 08-18 through 09-01 remains resolved. Two incomplete spots persist, neither of which is used as a window endpoint for cases or deaths:

1. **2026-08-05** — still no confirmed value (its gap-fallback captured an evidently malformed grid: confirmed "1", recovered "1", in isolation "10"). Because the series is *cumulative*, a single missing intermediate day does not bias any window whose two endpoints are clean.
2. **2026-09-11 / 2026-09-12** — no `in isolation` value (not present in the n.120 / n.121 grids). This truncates the isolation column at 2026-09-10 and is handled explicitly in §4.1 by using a 5-day mean for the most recent isolation window.

### 1.3 Geographic resolution

I grepped all of `data/` for `Rwanda|Kenya|South Sudan|Burundi|Tanzania|Zambia|Angola|Central African|Brazzaville|Ouganda|Soudan`: **zero matches in zero files**. There is still **no subnational DRC data and no third-country data of any kind** in this repository. Every statement below about *which* border is near active transmission is therefore either (a) inferred from the Uganda importation record, or (b) an explicitly labelled **structural prior (SP)**.

**No WHO risk assessment, IHR/PoE policy document, vaccination record, or mobility/displacement dataset exists in-repo.** Where the task asks me to weigh "WHO's overall regional risk level" and "PoE/border controls and preparedness", the only *evidence* available is Uganda's traveller-screening, testing and alert-verification counters; all further differentiation is **SP**.

## 2. Neighbour set (Step 2)

DRC land neighbours: Republic of the Congo, Central African Republic, South Sudan, Uganda, Rwanda, Burundi, Tanzania, Zambia, Angola.
Uganda land neighbours: DRC, South Sudan, Kenya, Tanzania, Rwanda.
Union minus the affected set {DRC, Uganda} = **9 forecast targets**:

**Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya.**

**Exclusions:**
- **DRC, Uganda** — source (affected) countries. Uganda is a land neighbour of DRC but is itself affected, so it never appears as `neighbour_country`.
- **Non-adjacent countries with only isolated imported / medevac cases** (e.g. France, Germany) — excluded by rule; there is in any case no in-repo evidence of any such case.
- Maritime-only / non-land-adjacent states — excluded.

**Affected-set check.** `data/processed/` still contains exactly one country sub-folder (`uganda/`) plus the DRC national files; no new `data/processed/<country>/` folder appeared this week. The affected set is therefore unchanged at {DRC, Uganda} and the neighbour set is unchanged from the prior run. Border adjacency is static geography used **only** to enumerate the target set, as permitted; every risk-relevant judgment is separately sourced or labelled **SP**.

## 3. Horizons

**Weekday reconciliation.** The run context states 2026-09-15 is a Monday. The repository's own data say otherwise and I follow the data: `numerical_data_uganda_metadata.json` gives `dashboard_as_of_text` = "**Tuesday**, 28 July 2026" and `dashboard_updated_relative` = "**Updated 49 days ago**"; 2026-07-28 + 49 d = **2026-09-15**, and 49 = 7 × 7, so 2026-09-15 is a **Tuesday**. This is independently consistent with the prior six runs' Sunday week-ending convention (2026-09-06 Sunday ⇒ 09-13 Sunday ⇒ 09-15 Tuesday), and it makes the anchor 2026-09-12 a Saturday, exactly as 2026-09-05 was last run.

**This discrepancy does not change the output**: whether 2026-09-15 is a Monday or a Tuesday, the first Sunday on/after it is 2026-09-20. The reporting week ends **Sunday**. The next four week-endings on/after `forecast_date` are:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-09-12) |
|---|---|---|---|
| +1 | 2026-09-20 | Sunday | 8 |
| +2 | 2026-09-27 | Sunday | 15 |
| +3 | 2026-10-04 | Sunday | 22 |
| +4 | 2026-10-11 | Sunday | 29 |

Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-09-12

- Cumulative confirmed cases **7200**; confirmed deaths **3475** (SitRep n.121). Recovered **1671** and in isolation **837** anchor at 2026-09-10 (doubly sourced).
- Crude CFR = 3475 / 7200 = **48.26 %**, versus 3175 / 6604 = 48.08 % at the prior anchor and 48.14 % a fortnight ago. Essentially flat, ticking marginally up.
- Suspected cases under investigation: last available **13 393 (2026-08-04)** — **39 days** stale.

**Key new fact — the rebound flagged last week has held for a second week, and the epidemic has turned from decline to slow growth.** Four consecutive non-overlapping 7-day blocks, all endpoints clean:

| Block | Δ confirmed | per day |
|---|---|---|
| 08-15 (4945) → 08-22 (5514) | **569** | 81.29 |
| 08-22 (5514) → 08-29 (6041) | **527** | 75.29 |
| 08-29 (6041) → 09-05 (6604) | **563** | 80.43 |
| 09-05 (6604) → **09-12 (7200)** | **596** | 85.14 |

The trough was the week to 08-29 (527); incidence has now risen for two consecutive weeks (527 → 563 → 596). Rolling 7-day windows across the whole new week confirm this is not an endpoint artefact — every day of the last week reads 586–600:

| 7-day window ending | Δ confirmed | | 7-day window ending | Δ confirmed |
|---|---|---|---|---|
| 09-06 | 6686 − 6100 = **586** | | 09-10 | 7022 − 6436 = **586** |
| 09-07 | 6757 − 6186 = **571** | | 09-11 | 7113 − 6522 = **591** |
| 09-08 | 6843 − 6250 = **593** | | **09-12** | 7200 − 6604 = **596** |
| 09-09 | 6942 − 6342 = **600** | | | |

**Robustness of the trend reading to how the windows are cut** (all computed by hand):

| Cut | Implied weekly ratio |
|---|---|
| Log-linear regression through the four weekly totals 569 / 527 / 563 / 596 at t = 0,1,2,3 wk (slope +0.0205186/wk) | e^0.0205186 = **1.021** |
| Geometric mean of the three successive ratios (0.9262, 1.0683, 1.0586) | 1.047430^(1/3) = **1.016** |
| 14-day block pair: 08-15→08-29 (+1096) vs 08-29→09-12 (+1159) | 1.057482^(1/2) = **1.028** |
| 16-day block pair: 08-11→08-27 (+1297, 81.06/d) vs 08-27→09-12 (+1337, 83.56/d) | 1.030841^(7/16) = **1.013** |
| 3-week endpoint ratio: 569 (wk to 08-22) vs 596 (wk to 09-12) | 1.047452^(1/3) = **1.016** |
| 2-week endpoint ratio: 527 (wk to 08-29) vs 596 (wk to 09-12) | 1.130930^(1/2) = **1.063** |
| 1-week (most recent) ratio: 563 vs 596 | **1.059** |

All seven cuts are now **≥ 1.013** — unlike last week, there is no cut that still shows decline. The multi-week cuts cluster at 1.013–1.028; the regression through all four weeks gives 1.021. Adopted **g_cases = 1.02**.

**Deaths (four consecutive non-overlapping 7-day blocks, clean endpoints):**

| Block | Δ deaths | per day |
|---|---|---|
| 08-15 (2325) → 08-22 (2642) | **317** | 45.29 |
| 08-22 (2642) → 08-29 (2911) | **269** | 38.43 |
| 08-29 (2911) → 09-05 (3175) | **264** | 37.71 |
| 09-05 (3175) → **09-12 (3475)** | **300** | 42.86 |

Log-linear regression through 317 / 269 / 264 / 300 at t = 0,1,2,3 gives slope **−0.018412/wk** ⇒ **g_deaths = e^−0.018412 = 0.982**. Adopted **g_deaths = 0.98**.

**This is the decisive independent confirmation.** Last run pre-registered (leading indicator #3): *"Because deaths lag cases by 1–2 weeks, the next two weeks of this column are the decisive independent test: continued decline confirms the case decline was genuine and the rebound is noise; a flattening or upturn in late September confirms the rebound is epidemiological and `g` should go above 0.95."* Deaths turned **up** (264 → 300, +13.6 %) exactly one week after the case curve did — the correct lag. The rebound is epidemiological, not a reporting catch-up. `g_deaths` moves 0.89 → 0.98.

**Isolation stock** (7-day means from clean daily values; the most recent window is 5 days because 09-11/09-12 carry no isolation value, §1.2):
- 08-22…08-28 (808, 846, 792, 770, 843, 795, 896) = 5750/7 = **821.43** (centre 08-25)
- 08-30…09-05 (814, 830, 869, 770, 738, 817, 851) = 5689/7 = **812.71** (centre 09-02)
- 09-06…09-10 (819, 813, 833, 823, 837) = 4125/5 = **825.00** (centre 09-08)

Most recent step: 825.00 / 812.71 = 1.015122 over 6 d ⇒ per week **1.018**. Longer baseline: 825.00 / 821.43 = 1.004346 over 14 d ⇒ per week **1.002**. Adopted **g_isolation = 1.01** (mid), unchanged from last run.

**Setting the hazard growth term g.** Same weights as the prior four runs (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2 — the weighting is a labelled **SP**, chosen for how directly each column proxies the export hazard):
0.5 × 1.021 + 0.3 × 0.982 + 0.2 × 1.010 = 0.5105 + 0.2946 + 0.2020 = **1.0071**.

I adopt **g = 1.01**. Unlike the last four runs, the three columns now **agree in direction** — all are flat-to-rising, and the lagging column (deaths) has confirmed the leading one (cases). The internal disagreement that made last week's blend fragile has resolved. **This revises last week's g = 0.94 upward on measured data.**

### 4.2 Uganda (authoritative: Uganda MoH dashboard)

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21** (`+1` that day); daily series flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-09-12 − 2026-06-21 = **83 days** nominally case-free.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` **3525**.
- PoE activity measurable: `travellers_screened` **5465**; `inbound_travellers` 2105; `outbound_travellers` 1714.

**Nothing changed in Uganda's data for a fourth consecutive run** — all 15 snapshot fields identical, `total_persons_tested` still 3525. Uganda contributes **no new information at all** this week.

**And the as-of date is staler than ever.** `dashboard_as_of_date` remains 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 → 28 → 35 → 42 → 49 days** across seven runs. The *case series* is verified only through 2026-07-28, i.e. **46 days before this anchor**; a new Ugandan importation after that date would be unobservable in this repository. Net: I do **not** tighten the Kenya/Tanzania Uganda-mediated discount further.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard is not tracking DRC's burden upward.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1048 (2026-06-21). DRC's cumulative count has since risen **6.87×** (1048 → 7200) with **zero** further importations recorded into Uganda, and no other neighbour appears anywhere in this repository. The single observed country-onset event sits at cumulative case ~13 of 7200 = the first **0.181 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.002. **The intensity-proportional model demonstrably over-predicts**; the true relationship is saturating (index-cluster geography, PoE interdiction, and/or under-detection abroad). This is the standing basis for the level shade (§5.2).
4. **Uganda's chains were closed and stayed closed** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up, 3525 tested with cumulative confirmed still 20) — but that observation is now 46 days old and did not refresh.
5. **DRC's epidemic has resumed slow growth.** Weekly confirmed incidence 569 → 527 → 563 → **596**, with deaths confirming at the correct lag. The *level* (~590/week, 13 % above the 08-29 trough and the highest since the week to 08-20) keeps the export hazard non-trivial; the *direction* is now mildly compounding rather than discounting the far horizons.
6. **The series is clean where it matters.** Confirmed and deaths are monotone end-to-end; the only two incomplete spots (2026-08-05 confirmed; 2026-09-11/12 isolation) are never used as endpoints for the columns that drive `g`.

**Indirect (weak) evidence on the other 9 neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (SitRep n.121 of 2026-09-12 ingested within 3 days). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-09-12 (anchor). Days: 17 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) + 12 (Sep) = **121 days = 17.285714 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 × 17.285714 = **155.571426 country-weeks**.
- Naive average hazard = 1 / 155.571426 = **0.00642790 per country-week** (prior runs: 0.00972 → 0.009044 → 0.008363 → 0.0079365 → 0.0073375 → 0.0068226; the denominator grew 9.0 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-09-12 = 9 + 31 + 31 + 12 = 83 days = 11.857143 weeks × 9 neighbours = **106.714287 country-weeks with zero onsets**, spanning the outbreak's highest-incidence period.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 106.714287 = **0.00468553**/country-week.
- Rule-of-three 95 % upper bound: 3 / 106.714287 = **0.02811318**/country-week.
- Consistency of candidate means with the null, P(0 events) = exp(−106.714287 λ̄): at λ̄ = 0.0073621 (adopted) → exp(−0.785644) = **0.46** (comfortable); at λ̄ = 0.0090891 (unshaded) → exp(−0.969932) = **0.38** (acceptable); at λ̄ = 0.028113 → exp(−3.0) = **0.05** (unlikely).

### 5.2 Scaling to current epidemic intensity

Mean weekly confirmed incidence over the whole window = 7200 / 17.285714 = 7200 × 7 / 121 = 50400 / 121 = **416.53/week**.

Current weekly incidence, from three cuts at the anchor:
- exact 7-day window 09-05 → 09-12: 7200 − 6604 = **596**
- mean of the last three rolling 7-day windows (to 09-10, 09-11, 09-12): (586 + 591 + 596)/3 = **591.0**
- 14-day rate 08-29 → 09-12: 1159 / 2 = **579.5**

Adopted **589/week** (mean of the three = 1766.5/3 = 588.83). Ratio = 589 / 416.53 = **1.414** (prior runs: 1.624 → 1.386 → 1.768 → 1.688 → 1.2608 → 1.4056).

Hazard ∝ incidence ⇒ current average neighbour hazard = 0.00642790 × 1.414 = **0.00908905**/country-week. Σ over 9 neighbours = **0.0818015**.

I apply a **×0.81 shade** → mean **0.00736213**/country-week (Σ = 0.0662592; rounded to per-neighbour 4-dp values that sum to **Σλ = 0.0663**, §5.3), **held at last run's level**.
- *Reasons the shade is not deeper, despite 9.0 further zero-onset country-weeks:* the accumulating null is **already fully absorbed** by the base rate itself, which fell 0.0068226 → 0.0064279 (−5.8 %) for exactly that reason. Tightening the judgmental shade on the same evidence would double-count it. Against that, two things argue the other way this week: DRC's epidemic has **turned from decline to growth** with all three columns agreeing (§4.1), and both staleness counters worsened by 7 days (Uganda as-of **49 days** stale; `under_investigation` **39 days** stale), so a post-2026-07-28 Ugandan or third-country event could be unobserved rather than absent.
- *Reasons the shade is not shallower:* the timing argument has tightened to **0.181 %** of integrated intensity; a **6.87×** rise in DRC's cumulative burden since the last importation has produced zero further country onsets; and the confirmed/deaths series are clean end-to-end, so the measured level is the real level.

**Revision versus the prior run, itemised:**

| Component | 2026-09-08 run | This run | Why |
|---|---|---|---|
| Anchor | 2026-09-05 (6604) | **2026-09-12 (7200)** | series advanced 7 d |
| Base-rate hazard | 1 / 146.5714 = 0.0068226 | 1 / 155.5714 = **0.0064279** | +9.0 event-free country-weeks |
| Current / mean intensity ratio | 570 / 405.51 = 1.4056 | 589 / 416.53 = **1.414** | incidence rose a second week (563 → 596) but the denominator rose too |
| Shade for countervailing evidence | ×0.81 | **×0.81** | held — the accumulating null is already in the base rate; epidemic turned upward; both staleness counters +7 d |
| **λ̄** | 0.0077678 | **0.0073621** | net −5.2 % |
| **Σλ** | 0.0700 | **0.0663** | as above |
| Weekly hazard growth g | 0.94 (slow decline) | **1.01** (slow growth) | cases 1.02, deaths 0.98, isolation 1.01 → blend 1.007; all three columns now agree in direction |
| In-flight term at +1 | 0.29 | **0.30** | anchor→forecast gap unchanged at 3 d, but incidence rising, both staleness counters +7 d, and the isolation column now truncated 2 d early |
| Horizon windows (days) | 8 / 15 / 22 / 29 | **8 / 15 / 22 / 29** | unchanged (anchor and horizons both moved 7 d) |
| **H₄** | 3.9445 | **4.5294** | g ≥ 1 no longer discounts the far horizons at all |
| Expected neighbour onsets over 4 weeks | 0.276 | **0.300** | H₄ · Σλ |

This is a **+8.7 % revision** — the smallest of the seven runs to date, and the second consecutive small, upward move. The two components pull against each other and largely cancel: the hazard *level* fell 5.2 % (the base-rate denominator keeps growing with no new event) while the hazard *trajectory* rose sharply (`g` 0.94 → 1.01, taking H₄ from 3.94 to 4.53, +14.8 %). Last run's pre-registered leading indicator #1 ("a week ending ~2026-09-13 above ~620 would put `g` back at ≈1.00") realised at **596** — just under the trigger — and `g` went to 1.01 rather than higher, as pre-registered.

### 5.3 Per-neighbour weekly hazards λ

The *level* (Σλ = 0.0663) is evidence-calibrated above. The *relative ordering* rests on (a) the evidence-based inference that active transmission has been close enough to DRC's **eastern** border to export 15 cases into Uganda, so other eastern-flank neighbours inherit elevated proximity risk; and (b) **structural priors (SP)** on crossing volumes, border porosity, corridor type and neighbour response capacity. **No new in-repo evidence re-ranks any neighbour this week** (the geography grep is still empty, §1.3), so the prior run's shares are retained exactly and rescaled by 0.0663 / 0.0700 = **0.947143**.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.0157 | E: shares DRC's eastern border — the same flank that exported 15 cases to Uganda; days-since-last-known-export from that flank = 83 (Uganda's 2026-06-21). **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa; dense peri-urban populations both sides. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.0122 | E: borders *both* source countries (DRC's north-east and Uganda). **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.0108 | E: eastern-flank neighbour (South Kivu side). **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.0072 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank the Uganda importations implicate. |
| **Central African Republic** | 0.0056 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). Remote from the eastern flank. |
| **Tanzania** | 0.0045 | E: borders both source countries; the Uganda-mediated route now has 83 case-free days behind it (§4.2), though that observation is 46 d old. **SP:** the DRC frontier is Lake Tanganyika (boat traffic, Kigoma) — a lower-volume, slower corridor than a road border. |
| **Kenya** | 0.0041 | E: no DRC land border; adjacency is via Uganda, whose chains are extinguished (0 active contacts, 0 admissions) — this caps Kenya's land-route hazard, but a 49-day-stale as-of date prevents cutting further. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab capacity means an importation would be detected. |
| **Zambia** | 0.0036 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul, and far from the eastern flank; decent surveillance. |
| **Angola** | 0.0026 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.0663** | mean **0.0073667**/country-week, matching §5.2 to rounding |

### 5.4 Cumulative hazard multiplier by horizon

The horizon windows are 8 / 15 / 22 / 29 days from the anchor (= 1.142857 / 2.142857 / 3.142857 / 4.142857 weeks) and the hazard now *grows* at g = 1.01/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1) / ln g`, with ln 1.01 = 0.01 − 0.00005 + 0.00000033 = **0.00995033**.

- t₁ = 1.142857: exponent 0.01137181 → g^t = 1.01143672 → A₁ = 0.01143672 / 0.00995033 = **1.1494**
- t₂ = 2.142857: exponent 0.02132214 → g^t = 1.02155107 → A₂ = 0.02155107 / 0.00995033 = **2.1659**
- t₃ = 3.142857: exponent 0.03127247 → g^t = 1.03176659 → A₃ = 0.03176659 / 0.00995033 = **3.1925**
- t₄ = 4.142857: exponent 0.04122280 → g^t = 1.04208426 → A₄ = 0.04208426 / 0.00995033 = **4.2294**

Plus a one-off **in-flight term of 0.30** (**SP**) — the probability mass from an importation that has already crossed before `forecast_date` and surfaces inside the horizon: up-to-21-day incubation, a **3-day** anchor→forecast gap (2026-09-12 → 2026-09-15), the DRC alert pool unmeasured since 2026-08-04 (39 d), Uganda's as-of date 49 days stale, and the isolation column truncated at 09-10. Nudged 0.29 → 0.30 because the incidence feeding it rose for a second week and all three staleness/truncation counters worsened.

- H₁ = 0.30 + 1.1494 = **1.4494**
- H₂ = 0.30 + 2.1659 = **2.4659**
- H₃ = 0.30 + 3.1925 = **3.4925**
- H₄ = 0.30 + 4.2294 = **4.5294**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24.

Worked example, **Rwanda +4**: x = 4.5294 × 0.0157 = 0.07111158; p = 0.07111158 − 0.00252843 + 0.00005992 − 0.00000107 = **0.06864200 → 0.07**.
Worked example, **South Sudan +4**: x = 4.5294 × 0.0122 = 0.05525868; p = 0.05525868 − 0.00152676 + 0.00002812 − 0.00000039 = **0.05375965 → 0.05**.
Worked example, **Angola +1**: x = 1.4494 × 0.0026 = 0.00376844; p = 0.00376844 − 0.00000710 + 0.00000001 = **0.00376135 → 0.01 (floor, see below)**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.0157 | 0.02250→**0.02** | 0.03797→**0.04** | 0.05336→**0.05** | 0.06864→**0.07** |
| South Sudan | 0.0122 | 0.01753→**0.02** | 0.02964→**0.03** | 0.04171→**0.04** | 0.05376→**0.05** |
| Burundi | 0.0108 | 0.01553→**0.02** | 0.02628→**0.03** | 0.03702→**0.04** | 0.04774→**0.05** |
| Republic of the Congo | 0.0072 | 0.01038→**0.01** | 0.01760→**0.02** | 0.02483→**0.02** | 0.03209→**0.03** |
| Central African Republic | 0.0056 | 0.00808→**0.01** | 0.01371→**0.01** | 0.01937→**0.02** | 0.02505→**0.03** |
| Tanzania | 0.0045 | 0.00650→**0.01** | 0.01104→**0.01** | 0.01559→**0.02** | 0.02018→**0.02** |
| Kenya | 0.0041 | 0.00592→**0.01** | 0.01006→**0.01** | 0.01422→**0.01** | 0.01840→**0.02** |
| Zambia | 0.0036 | 0.00520→**0.01** | 0.00884→**0.01** | 0.01249→**0.01** | 0.01617→**0.02** |
| Angola | 0.0026 | 0.00376→**0.01*** | 0.00639→**0.01** | 0.00904→**0.01** | 0.01171→**0.01** |

`*` = **0.01 reporting floor applied** in place of a 2-dp round to 0.00, per the instruction to avoid degenerate values. Only one `imported_case` cell (Angola +1) needed the floor, as last week. Note CAR +4 (0.02505) rounds up to 0.03, tying RoC's 0.03 (0.03209) at 2 dp; the unrounded ordering is strict everywhere and is the basis for all aggregates.

Implied expected number of neighbour onsets over the four weeks = H₄ · Σλ = 4.5294 × 0.0663 = **0.300** ("about three-tenths of a neighbour onset expected"), versus 0.276 (09-08), 0.245 (09-01), 0.485 (08-25), 0.586 (08-18), 0.417 (08-11), 0.60 (08-04) and 1.01 (07-28).

## 6. Local transmission

**Conditional q = P(≥1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, has been flat at 20 cases since 2026-06-21, and has processed 3525 persons tested without a further case. The point estimate is unchanged and Uganda contributed no new data for a fourth run, so the prior q vector is retained (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| Rwanda, Kenya | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k — re-derived this run with the new g.** Local transmission by +k requires an importation *plus* a delay D = one serial interval + the second-generation case's incubation and laboratory confirmation. I assume (**SP**, no in-repo data exists to calibrate D; unchanged from the last two runs so they remain comparable) F_D(0) = 0, F_D(1 wk) = 0.20, F_D(2 wk) = 0.55, F_D(3 wk) = 0.80, F_D(4 wk) = 0.92, F_D(5 wk) = 0.96, linearly interpolated. Then

`f_k = [ A_k · R_k  +  0.30 · F_D(t_k + 0.5) ] / H_k`, where `R_k = ∫₀^{t_k} g^s F_D(t_k − s) ds / ∫₀^{t_k} g^s ds`

(the second term is the in-flight mass, whose importations are taken to have occurred ~0.5 wk before the anchor→forecast window). Evaluating the integrals by midpoint rule on 4/6/6/6 sub-intervals (the midpoint approximation of each denominator reproduced A_k to 4 dp — 1.1494 / 2.1659 / 3.1925 / 4.2294 — confirming the quadrature):

| k | R_k | in-flight F_D(t_k+0.5) | f_k |
|---|---|---|---|
| +1 | 0.1141 | 0.4250 | (1.1494×0.1141 + 0.30×0.4250)/1.4494 = 0.25865/1.4494 = **0.178 → 0.18** |
| +2 | 0.2588 | 0.7107 | (2.1659×0.2588 + 0.30×0.7107)/2.4659 = 0.77374/2.4659 = **0.314 → 0.31** |
| +3 | 0.4009 | 0.8771 | (3.1925×0.4009 + 0.30×0.8771)/3.4925 = 1.54300/3.4925 = **0.442 → 0.44** |
| +4 | 0.5129 | 0.9457 | (4.2294×0.5129 + 0.30×0.9457)/4.5294 = 2.45297/4.5294 = **0.542 → 0.54** |

This vector (0.18 / 0.31 / 0.44 / 0.54) is slightly *lower* than last run's 0.18 / 0.32 / 0.46 / 0.57. The mechanism is correct and worth stating: with `g` now above 1, the weight `g^s` **increases** with time-from-anchor, so importations are pushed *later* within each window, leaving less time for a second generation to appear and be confirmed before the horizon. A growing epidemic therefore raises `p_imported` (via H_k) while mildly lowering the *conditional* share of it that can mature into detected local transmission inside the same window.

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.54 = **0.243 < 1** guarantees p_local ≤ p_imported at every cell.

Worked example, **South Sudan +4**: 0.05375965 × 0.45 × 0.54 = 0.05375965 × 0.2430 = **0.01306360 → 0.01**.
Worked example, **Rwanda +4**: 0.06864200 × 0.26 × 0.54 = 0.06864200 × 0.1404 = **0.00963734 → 0.01**.
Worked example, **Angola +1**: 0.00376135 × 0.38 × 0.18 = 0.00376135 × 0.0684 = **0.00025728 → 0.01** (floor).

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.00142 | 0.00413 | 0.00826 | **0.01306** |
| Burundi | 0.42 | 0.00117 | 0.00342 | 0.00684 | **0.01083** |
| Rwanda | 0.26 | 0.00105 | 0.00306 | 0.00610 | **0.00964** |
| Republic of the Congo | 0.38 | 0.00071 | 0.00207 | 0.00415 | **0.00658** |
| Central African Republic | 0.45 | 0.00065 | 0.00191 | 0.00383 | **0.00609** |
| Tanzania | 0.35 | 0.00041 | 0.00120 | 0.00240 | **0.00381** |
| Zambia | 0.35 | 0.00033 | 0.00096 | 0.00192 | **0.00306** |
| Kenya | 0.26 | 0.00028 | 0.00081 | 0.00163 | **0.00258** |
| Angola | 0.38 | 0.00026 | 0.00075 | 0.00151 | **0.00240** |

**Rounding-floor disclosure — important.** The genuine `local_transmission` values span 0.00026–0.01306. At 2 dp, **all 36 neighbour cells report 0.01**: eleven of them (the five ≥ 0.005 at +4, plus South Sudan/Burundi/Rwanda at +3, and the +4 values of RoC and CAR) round there naturally, and the remaining cells sit at the **0.01 floor** per the instruction to avoid degenerate 0.00 values. The reported `local_transmission` block is therefore completely flat and carries **no** information beyond "below 0.015"; the real, strictly ordered values are the table above, and `ANY_NEIGHBOUR` is computed from those unrounded values so the floor does not propagate into the aggregate. This is a resolution artefact of a 2-dp format applied to genuinely rare events, not a claim that the nine neighbours are equally at risk.

## 7. ANY_NEIGHBOUR aggregate

**Stated assumption:** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and then rounded. This is an approximation: the true risks are **positively correlated**, since they share one driver (DRC's epidemic intensity and its geography), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ), Σλ = 0.0663.

- +1: 1.4494 × 0.0663 = 0.09609522; e^−x = 1 − 0.09609522 + 0.00461714 − 0.00014790 + 0.00000355 − 0.00000007 = 0.90837750 → ANY = 0.09162250 → **0.09**
- +2: 2.4659 × 0.0663 = 0.16348917; e^−x = 1 − 0.16348917 + 0.01336436 − 0.00072831 + 0.00002977 − 0.00000097 + 0.00000003 = 0.84917571 → ANY = 0.15082429 → **0.15**
- +3: 3.4925 × 0.0663 = 0.23155275; e^−x = e^−0.2 × e^−0.03155275 = 0.81873075 × 0.96893984 = 0.79330085 → ANY = 0.20669915 → **0.21**
- +4: 4.5294 × 0.0663 = 0.30029922; e^−x = e^−0.3 × e^−0.00029922 = 0.74081822 × 0.99970082 = 0.74059656 → ANY = 0.25940344 → **0.26**

Bounds check against the **reported (rounded/floored)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.02 | 0.09 | 0.12 | OK |
| +2 | 0.04 | 0.15 | 0.17 | OK |
| +3 | 0.05 | 0.21 | 0.22 | OK |
| +4 | 0.07 | 0.26 | 0.30 | OK |

Against unrounded values at +4: Σ = 0.29372945 ≥ ANY 0.25940344 ≥ max 0.06864200. OK.

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.00628373, Σp²/2 = 0.00000293 → ln∏ = −0.00628666 → ∏ = 0.99373306 → ANY = 0.00626694 → **0.01**
- +2: Σp = 0.01832268, Σp²/2 = 0.00002485 → ln∏ = −0.01834753 → ∏ = 0.98181976 → ANY = 0.01818024 → **0.02**
- +3: Σp = 0.03665405, Σp²/2 = 0.00009931, Σp³/3 = 0.00000042 → ln∏ = −0.03675378 → ∏ = 0.96391345 → ANY = 0.03608655 → **0.04**
- +4: Σp = 0.05805420, Σp²/2 = 0.00024875, Σp³/3 = 0.00000167 → ln∏ = −0.05830462 → ∏ = 0.94336255 → ANY = 0.05663745 → **0.06**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.01 | 0.09 | OK |
| +2 | 0.01 | 0.02 | 0.09 | OK |
| +3 | 0.01 | 0.04 | 0.09 | OK |
| +4 | 0.01 | 0.06 | 0.09 | OK |

Against unrounded values at +4: Σ = 0.05805420 ≥ ANY 0.05663745 ≥ max 0.01306360. OK.

ANY(local) ≤ ANY(imported) at every horizon: 0.01 ≤ 0.09; 0.02 ≤ 0.15; 0.04 ≤ 0.21; 0.06 ≤ 0.26. OK.

Note that the `ANY_NEIGHBOUR` rows are the only place in this forecast where the differentiation between neighbours fully survives rounding — the aggregate is built from the unrounded per-neighbour hazards and is the most informative number in the CSV.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, rolling 7-day clean-endpoint windows). Now 596 and rising for a second week. A week ending ~2026-09-19 above **~650** would push `g` to ≈1.06 and the +4 `ANY_NEIGHBOUR` imported figure toward ~0.29; a fall back below **~530** would return `g` to ≈0.95 and the +4 aggregate to ~0.24.
2. **Deaths per day** (42.9/day over 09-05 → 09-12, up from 37.7/day the week before; `g_deaths` 0.89 → 0.98). This column has now confirmed the case rebound at the expected 1-week lag, which is why `g` moved decisively. A *second* rising deaths week would make the case for `g` > 1.05; a renewed fall would suggest the case rebound is a detection effect after all.
3. **Whether the third rising week arrives.** Two consecutive rising weeks (563, 596) off a trough of 527 is a turn, not yet a trend. The single most informative datum next run is the week ending ~2026-09-19.
4. **`national_suspected_cases_under_investigation`** — frozen at **13 393 (2026-08-04)** for 39 days. Its resumption is the last remaining test of whether the confirmed curve is detection-limited. A large jump would argue for pushing `g` above 1.05.
5. **`national_suspected_cases_in_isolation`** (7-day/5-day means 821.4 → 812.7 → 825.0; truncated at 2026-09-10). Watch both its level *and* whether n.122+ restores the column to the grid — two consecutive SitReps have now omitted it.
6. **Uganda's `dashboard_as_of_date` actually advancing past 2026-07-28.** Stuck for seven runs while `dashboard_updated_relative` slid 7 → 10 → 21 → 28 → 35 → 42 → **49** days. Until it moves, the 83-day case-free run is only verified to 2026-07-28, and this is the largest single source of "absence of evidence" in the forecast.
7. **Uganda's `total_persons_tested` resuming its rise with cumulative confirmed still 20** (unchanged at 3525 for four runs). Each further increment would be a dated negative observation justifying a tighter shade; conversely the flat line at 20 cases breaking, or `active_contacts_under_follow_up` returning above 0, would reopen the eastern export corridor and restore Kenya's and Tanzania's Uganda-mediated hazard.
8. **A new `data/processed/<country>/` folder appearing in the pipeline** — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
9. **Publication of DRC subnational (provincial / health-zone) data.** Still the single highest-value missing input; it would convert most of §5.3's ordering from structural prior into evidence.
10. **Further `github_parser_conflicts` on recent dates, and whether the GitHub mirror catches up past 2026-09-10.** The anchor currently rests on a single (primary) leg. A cluster of conflicts on anchor-adjacent dates would reintroduce endpoint uncertainty.

## 9. Key uncertainties

1. **No subnational DRC data exists in this repository.** The entire cross-neighbour *ordering* — which is what separates Rwanda's 0.07 from Angola's 0.01 at +4 — rests on the Uganda-importation inference (eastern flank implicated) plus **structural priors** on crossing volumes and porosity. If DRC's active transmission is in fact concentrated in the west (Kinshasa / Kongo Central) or north, Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/Burundi over-forecast. This remains the dominant uncertainty.
2. **The anchor rests on a single source leg.** 2026-09-12 comes from SitRep n.121 only; the GitHub mirror stops at 2026-09-10. It is the *primary* leg and is monotone against both neighbours, but it has not been cross-validated. Using 2026-09-10 (7022) as the anchor instead would give a 7-day increment of 586 rather than 596 and would move `g_cases` to ≈1.01 and H₄ to ≈4.47 — a ~1.5 % change in the aggregates. Immaterial at 2 dp.
3. **One malformed value sits on the anchor date** (recovered = "7"), correctly rejected by the combiner. It is a reminder that the n.121 grid capture was imperfect; the confirmed/deaths values from the same grid are nevertheless monotone and plausible.
4. **The turn from decline to growth rests on two weeks.** Expected onsets have gone 1.01 → 0.60 → 0.417 → 0.586 → 0.485 → 0.245 → 0.276 → 0.300 across eight runs. The last two moves are small and both upward, which is the most stable the series has been — but the underlying weekly increment has swung 648 → 527 → 596 within four weeks. These probabilities should be read as an order of magnitude, not a fine calibration.
5. **`g` is now above 1, which compounds rather than discounts.** At g = 1.01 the four-week integral H₄ is 14.8 % larger than at g = 0.94. If the rebound reverses, the far horizons are the cells that will be most over-stated. Conversely a reader weighting only the last two weeks (ratio 1.063) would set g ≈ 1.06 and raise the +4 `ANY_NEIGHBOUR` imported figure to ~0.28.
6. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. Both directions are folded into a single λ, conflating two distinct processes.
7. **Uganda contributed no new information for a fourth consecutive run and its as-of date is 49 days stale.** A post-2026-07-28 Ugandan importation, or any third-country event, would be unobservable here. This is the main reason the ×0.81 shade was held rather than tightened.
8. **q = 0.333 rests on one country and 15 importations**, all from before 2026-06-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
9. **The delay distribution F_D behind the f vector is entirely a structural prior**, as is the 0.5 / 0.3 / 0.2 column weighting behind `g` and the 0.30 in-flight term. Together these move H₄ by roughly ±10 % and f₄ by roughly ±0.15. Because F_D is unchanged from the last two runs, the f-vector *change* (0.18/0.32/0.46/0.57 → 0.18/0.31/0.44/0.54) is fully attributable to the measured `g`.
10. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
11. **No WHO regional risk assessment, IHR/PoE policy document, vaccine-deployment record, or mobility/displacement dataset is in this repository.** The only *evidence* proxy for PoE intensity and preparedness is Uganda's screening and testing counters (5465 screened; 2105 inbound / 1714 outbound; 3525 tested); all further preparedness differentiation is a **structural prior**.
12. **The 0.01 reporting floor still swallows the entire `local_transmission` block** (all 36 neighbour cells) though it touches only one `imported_case` cell (Angola +1). The unrounded tables in §5.4 and §6 are the substantive output.
13. **Anchor mismatch between source countries.** The single `anchor_date` 2026-09-12 is DRC's; Uganda's case series is verified only to 2026-07-28, i.e. 46 days older.
14. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and so pulls the base rate down slightly.
15. **The run context's stated weekday for `forecast_date` (Monday) conflicts with the repository's own data (Tuesday).** I followed the data (§3). The horizon set is identical either way, so nothing in the CSV depends on the resolution.

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 2 dp, none 0.00 or 1.00 (range 0.01–0.26). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (equality only where both sit at 0.01; strict in the unrounded values everywhere, since max q·f = 0.243 < 1). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables), checked against rounded and, at +4, unrounded values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC;Uganda` on every row; `anchor_date` = 2026-09-12 on every row; `days_from_anchor` = 8/15/22/29 matching +1/+2/+3/+4 (horizon_dates 2026-09-20 / 09-27 / 10-04 / 10-11, all Sundays on/after `forecast_date` 2026-09-15). OK
- **DRC and Uganda never appear as `neighbour_country`.** OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP / structural prior**. OK
- Matching-date agreement between the GitHub per-column series and the combined CSV verified at 2026-09-10 on all four live columns; no new matching-date disagreement exists (the conflict log still ends at 2026-08-25, previously reconciled in favour of the primary INSP SitRep parse). The one malformed value on the anchor date (recovered = "7") was rejected upstream and is not used. OK
- No `forecasts/spread/2026-09-15.csv` existed before this run, so no `_v2` suffix was needed. OK
