# Cross-border spillover forecast — BDBV 2026 outbreak (sources: DRC + Uganda)

- **forecast_date:** 2026-09-08 (Tuesday; supplied by run context — no clock available, independently corroborated in §3)
- **anchor_date:** 2026-09-05 (latest affected-country date with a complete backbone row, independently confirmed by the GitHub per-column `latest_date`/`latest_value` on all four live columns; see §1.1)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-09-08.csv` (80 data rows + header; **no `_v2` suffix** — `forecasts/spread/` contained only 2026-07-28, 2026-08-04, 2026-08-11, 2026-08-18, 2026-08-25 and 2026-09-01 before this run)
- **Prior companion:** `reasoning/2026-09-01_spread-forecast.md` — used as a **prior only**. Its hazard-model *structure* (Poisson onset hazard, per-neighbour shares, q vector, derived f vector) is reused where it was evidence-anchored; its *level* and its hazard-growth term `g` are **re-measured on new data** (§4.1, §5.2). Not copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered, cumulative suspected, suspected in isolation, suspected under investigation; daily rows 2026-05-14 → **2026-09-05** (107 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date` / `latest_value`: confirmed cases **2026-09-05 = 6604**, confirmed deaths **2026-09-05 = 3175**, recovered **2026-09-05 = 1548**, suspected in isolation **2026-09-05 = 851**, cumulative suspected 2026-08-04 = 270, suspected under investigation 2026-08-04 = 13393, suspected deaths 2026-07-11 = 91. Plus `insp_fallback` for 2026-09-05 (SitRep **n.114**), the `insp_gap_fallbacks` list, `parser_preferred_dates` (2026-08-08, 2026-08-25) and the `github_parser_conflicts` log |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows); cumulative flat at **20** since **2026-06-21** (last new case, +1 that day) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields each: imported 15 / local 5, contacts, alerts, admissions, traveller screening, `total_persons_tested` 2482 → **3525** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 42 days ago"**, `case_series_end` 2026-07-28, `latest_cumulative_confirmed_cases` **20**, `latest_total_persons_tested` **3525** |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log (3 rows, unchanged) — evidence the INSP ingestion pipeline actively revises/harmonises the series |
| `reasoning/2026-09-01_spread-forecast.md` | Prior companion: previous λ vector and shares, q vector, F_D assumption, level calibration (λ̄ = 0.0075889, Σλ = 0.0683, g = 0.88, H₄ = 3.5897, expected onsets 0.245) |

### 1.1 Authority / source-agreement check

All DRC figures are **INSP / national MoH** (no aggregator anywhere in the chain), so there is **no MoH-vs-aggregator conflict to reconcile**. The GitHub per-column `latest_value`s agree **exactly** with the combined CSV row on the matching date **2026-09-05**: confirmed 6604 / deaths 3175 / recovered 1548 / in isolation 851. The anchor is therefore doubly sourced on every column this forecast uses.

**One matching-date disagreement was found and reconciled: 2026-08-25 confirmed deaths.** `github_parser_conflicts` records `github_value = 2755` vs `parser_value = 2744`, resolved `parser_preferred_override` ("parser preferred for known GitHub/INSP same-date conflict"), and 2744 is what the combined CSV carries. Both legs are INSP-authority; the parser reads the primary SitRep n.103 PDF grid directly, whereas the GitHub column is a downstream mirror, so **the more primary source is retained**. Both readings are monotone between the clean neighbours 2715 (08-24) and 2786 (08-26), and substituting 2755 changes the weekly deaths totals used in §4.1 by at most 11 (≈4 %), which does not move `g_deaths` at two decimal places. A second, older `parser_preferred_date` (2026-08-08, confirmed 4294) sits monotone between 4209 and 4381 and is likewise retained.

Uganda's `2026-07-28` snapshot is **unchanged for a third consecutive run** (all 15 fields identical, `total_persons_tested = 3525`, corroborated by the metadata's `latest_total_persons_tested`). No new disagreement on any matching date.

### 1.2 Data-integrity: the tail artefacts of the last three runs are now RESOLVED

The single largest change this week is not epidemiological — it is that **the DRC series has been repaired upstream and is now fully monotone from 2026-08-06 to the anchor**. Every repair the prior runs pre-registered as an inference has been confirmed by the ingested data:

1. **2026-08-30, excluded last run as malformed (39 / 6100), now reads 6100 / 2950 / 1383 / 814.** The prior run's inference — that 6100 was the cumulative *confirmed* count and 39 was not a cumulative indicator — is **confirmed**. 5945 → 6100 → 6186 is monotone.
2. **2026-08-23, 08-27 and 08-29, which last run carried deaths + recovered with confirmed missing, now carry full rows**: 5584 / 2680 / 1215 / 846, 5863 / 2824 / 1318 / 795, 6041 / 2911 / 1366 / 619. The prior run's identification of 2680 / 2824 / 2911 as *deaths* is **confirmed exactly**, and the previously missing confirmed values (5584 / 5863 / 6041) have arrived and are monotone.
3. **2026-08-21** (5458 / 2606) — repair validated a second time.
4. **2026-08-06, excluded for four consecutive runs as malformed (5 / 53 / 3 / 4 / 2), now reads 4120 / 1887**, monotone between 3973 (08-04) and 4209 (08-07). Excluded no longer.
5. **The 08-12 / 08-13 / 08-14 / 08-18 deaths↔recovered mis-map is gone.** Deaths now read 2184 / 2214 / 2272 / 2476 in the combined CSV — exactly the prior runs' inferred values.
6. **Only one hole remains:** 2026-08-05 has no confirmed value (the `insp_gap_fallbacks` entry for that date records `national_cumulative_confirmed_cases: "1"`, `recovered: "1"`, `in_isolation: "10"` — a plainly malformed grid capture that the combiner correctly declined to write into the confirmed/recovered columns). Because the series is *cumulative*, a single missing intermediate day does **not** bias any window whose two endpoints are clean, and no rate below uses 08-05 as an endpoint.

**Consequence for the model.** Every rate in §4.1 is now computed from clean, doubly-sourced, unrepaired endpoints. Three of the prior run's stated uncertainties (the 08-30 repair, the missing confirmed values, the 08-06 hole) are retired, and the "confirmed curve may be lab-capacity-censored by parsing gaps" argument that partly propped up last week's `g` is materially weaker. What survives is `national_suspected_cases_under_investigation`, still frozen at **13 393 (2026-08-04)** — now **32 days** stale.

### 1.3 Geographic resolution

I grepped all of `data/` for `Rwanda|Kenya|South Sudan|Burundi|Tanzania|Zambia|Angola|Central African|Brazzaville|Soudan|Ouganda|Congo-Brazzaville`: **zero matches in zero files**. `data/raw/` does not exist in the working tree (only referenced by metadata paths). There is still **no subnational DRC data and no third-country data of any kind** in this repository. Every statement below about *which* border is near active transmission is therefore either (a) inferred from the Uganda importation record, or (b) an explicitly labelled **structural prior (SP)**.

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

Weekday anchor without a clock: `numerical_data_uganda_metadata.json` states 2026-07-28 was a **Tuesday**, and `dashboard_updated_relative` = "Updated 42 days ago" against `dashboard_as_of_date` 2026-07-28 gives 2026-07-28 + 42 d = **2026-09-08**, independently confirming both `forecast_date` and its weekday (42 = 6 × 7, so also a Tuesday). The reporting week ends **Sunday** (consistent with all six prior runs). Sunday 2026-09-06 falls *before* `forecast_date` 2026-09-08, so the next four week-endings on/after `forecast_date` are:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-09-05) |
|---|---|---|---|
| +1 | 2026-09-13 | Sunday | 8 |
| +2 | 2026-09-20 | Sunday | 15 |
| +3 | 2026-09-27 | Sunday | 22 |
| +4 | 2026-10-04 | Sunday | 29 |

(2026-09-06 Sun ⇒ 2026-09-05 = Saturday ⇒ 09-13 − 09-05 = 8 days.) Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-09-05

- Cumulative confirmed cases **6604**; confirmed deaths **3175**; recovered **1548**; suspected cases in isolation **851**. All four independently confirmed by the GitHub per-column metadata (§1.1).
- Crude CFR = 3175 / 6604 = **48.08 %**, versus 2862 / 5945 = 48.14 % at the prior anchor and 45.5 % at 08-08. **The CFR has stopped creeping up** — it is flat to marginally down for the first time in the series.
- Suspected cases under investigation: last available **13 393 (2026-08-04)** — **stale by 32 days**.

**Key new fact — the confirmed-case decline that drove last week's forecast has bottomed out and partially reversed.** With the series now clean (§1.2) I can compute rolling 7-day confirmed increments for every day, from clean endpoints only:

| 7-day window ending | Δ confirmed | | 7-day window ending | Δ confirmed |
|---|---|---|---|---|
| 08-20 | 5375 − 4727 = **648** | | 08-29 | 6041 − 5514 = **527** |
| 08-22 | 5514 − 4945 = 569 | | 08-30 | 6100 − 5584 = **516** |
| 08-23 | 5584 − 5021 = 563 | | 08-31 | 6186 − 5656 = 530 |
| 08-25 | 5713 − 5208 = 505 | | 09-01 | 6250 − 5713 = 537 |
| 08-26 | 5794 − 5290 = 504 | | 09-02 | 6342 − 5794 = 548 |
| 08-27 | 5863 − 5375 = 488 | | 09-03 | 6436 − 5863 = 573 |
| **08-28** | 5945 − 5458 = **487** | | 09-04 | 6522 − 5945 = 577 |
| | | | **09-05** | 6604 − 6041 = **563** |

The curve fell from a record 648 (week to 08-20) to a **trough of 487 (week to 08-28 — exactly the prior anchor)** and has since risen monotonically back to 563–577. Last week's `g = 0.88` was measured at the trough; that reading was correct on the data then available but is now superseded.

**Four consecutive non-overlapping 7-day blocks, all endpoints clean and doubly-sourced:**

| Block | Δ confirmed | per day |
|---|---|---|
| 08-08 (4294) → 08-15 (4945) | **651** | 93.00 |
| 08-15 (4945) → 08-22 (5514) | **569** | 81.29 |
| 08-22 (5514) → 08-29 (6041) | **527** | 75.29 |
| 08-29 (6041) → **09-05 (6604)** | **563** | 80.43 |

**Robustness of the trend reading to how the windows are cut** (all computed by hand):

| Cut | Earlier | Later | Implied weekly ratio |
|---|---|---|---|
| Log-linear regression through the four weekly totals 651 / 569 / 527 / 563 at t = 0,1,2,3 wk (slope −0.051237/wk) | — | — | e^−0.051237 = **0.950** |
| Geometric mean of the three successive ratios (0.8695, 0.8486, 1.0683) | — | — | 0.864358^(1/3) = **0.953** |
| 14-day block pair: 08-08→08-22 (+1220) vs 08-22→09-05 (+1090) | 1220 | 1090 | 0.89344 over 14 d ⇒ √0.89344 = **0.945** |
| 16-day block pair: 08-04→08-20 (+1402, 87.63/d) vs 08-20→09-05 (+1229, 76.81/d) | 87.63 | 76.81 | 0.87661^(7/16) = **0.944** |
| 3-week endpoint ratio: 651 (wk to 08-15) vs 563 (wk to 09-05) | 651 | 563 | 0.86482^(1/3) = **0.953** |
| 2-week endpoint ratio: 569 (wk to 08-22) vs 563 (wk to 09-05) | 569 | 563 | 0.98946^(1/2) = **0.995** |
| **1-week (most recent) ratio: 487 (wk to 08-28) vs 563 (wk to 09-05)** | 487 | 563 | 1.15606^(7/8) = **1.135** |

Reconciling: the four multi-week cuts cluster tightly at **0.944–0.953**; the two-week cut is flat (0.995); the most recent eight days are **up 13.5 %**. The log-linear regression (0.950) is the cut I weight most because it uses all four weeks, gives no single window undue leverage, and already contains the rebound week. Adopted **g_cases = 0.95**.

**Deaths (four consecutive non-overlapping 7-day blocks, clean endpoints):**

| Block | Δ deaths | per day |
|---|---|---|
| 08-08 (1960) → 08-15 (2325) | **365** | 52.14 |
| 08-15 (2325) → 08-22 (2642) | **317** | 45.29 |
| 08-22 (2642) → 08-29 (2911) | **269** | 38.43 |
| 08-29 (2911) → **09-05 (3175)** | **264** | 37.71 |

Log-linear regression through 365 / 317 / 269 / 264 at t = 0,1,2,3 gives slope **−0.113604/wk** ⇒ **g_deaths = e^−0.113604 = 0.893**. Successive ratios 0.8685 / 0.8486 / 0.9814 — a clear decline that is *decelerating* in exactly the way a lagged mirror of the case curve should: deaths lag cases by roughly 1–2 weeks, so the case trough of 08-28 has not yet fed through, and the case rebound of 08-29→09-05 will not appear here until late September. **Deaths are therefore corroborating evidence for the size of the decline but say nothing yet about the rebound.** Adopted **g_deaths = 0.89**. (Sensitivity to the §1.1 reconciliation: using GitHub's 2755 instead of 2744 on 08-25 leaves all four blocks in the table unchanged, since 08-25 is not an endpoint.)

**Isolation stock — the column that pointed up last week has turned over.** 7-day means from clean daily values:
- 08-15…08-21 (730, 751, 782, 730, 837, 737, 798) = 5365/7 = **766.43** (centre 08-18)
- 08-22…08-28 (808, 846, 792, 770, 843, 795, 896) = 5750/7 = **821.43** (centre 08-25)
- 08-30…09-05 (814, 830, 869, 770, 738, 817, 851) = 5689/7 = **812.71** (centre 09-02)

Most recent 8-day step: 812.71 / 821.43 = 0.98938 over 7.25 d ⇒ per week **0.991**. Longer baseline: 812.71 / 766.43 = 1.06039 over 15 d ⇒ per week **1.028**. Adopted **g_isolation = 1.01** (mid). Last run measured 1.06 on this column; the +6 %/week rise has stopped.

**Setting the hazard growth term g.** Same weights as the prior three runs (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2 — the weighting is a labelled **SP**, chosen for how directly each column proxies the export hazard):
0.5 × 0.95 + 0.3 × 0.89 + 0.2 × 1.01 = 0.4750 + 0.2670 + 0.2020 = **0.9440**.
The two incidence-like flow columns alone give (0.4750 + 0.2670)/0.8 = **0.9275**.

I adopt **g = 0.94**, essentially the three-column blend. Rationale for not going down to 0.93 (flow-only): the isolation stock has stopped falling behind and the *most recent eight days of cases are up 13.5 %*, so the flow-only figure is dominated by the lagging deaths column and understates present momentum. Rationale for not going to 1.00 despite the rebound: four independent multi-week cuts of the case curve all land at 0.944–0.953, deaths are unambiguously declining at 0.89, and one 8-day rebound is exactly as thin a basis for a turn upward as last week's one 8-day fall was for a turn downward. **This revises last week's g = 0.88 upward on measured data.**

### 4.2 Uganda (authoritative: Uganda MoH dashboard)

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21** (`+1` that day); daily series flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-09-05 − 2026-06-21 = **76 days** nominally case-free.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` **3525**.
- PoE activity measurable: `travellers_screened` **5465**; `inbound_travellers` 2105; `outbound_travellers` 1714.

**Nothing changed in Uganda's data for a third consecutive run** — all 15 snapshot fields identical, `total_persons_tested` still 3525. Uganda contributes **no new information at all** this week.

**And the as-of date is staler than ever.** `dashboard_as_of_date` remains 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 → 28 → 35 → 42 days** across six runs. The *case series* is verified only through 2026-07-28, i.e. **39 days before this anchor**; a new Ugandan importation after that date would be unobservable in this repository. Net: I do **not** tighten the Kenya/Tanzania Uganda-mediated discount further, because the underlying Ugandan observation is now 39 days old and has not refreshed.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard is not tracking DRC's burden upward, and the evidence has strengthened again.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1048 (2026-06-21). DRC's cumulative count has since risen **6.30×** (1048 → 6604) with **zero** further importations recorded into Uganda, and no other neighbour appears anywhere in this repository. The single observed country-onset event sits at cumulative case ~13 of 6604 = the first **0.197 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.002. **The intensity-proportional model demonstrably over-predicts**; the true relationship is saturating (index-cluster geography, PoE interdiction, and/or under-detection abroad). This is the standing basis for shading the level down (§5.2).
4. **Uganda's chains were closed and stayed closed** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up, 3525 tested with cumulative confirmed still 20) — but that observation is now 39 days old and did not refresh.
5. **DRC's epidemic is high-plateau-with-slow-decline, not falling fast.** Weekly confirmed incidence: 651 → 569 → 527 → 563, i.e. a ~5 %/week downward drift with the last week up 7 %. The *level* (~563–577/week, 13 % above the trough) keeps the export hazard non-trivial; the *direction* removes upward compounding but no longer discounts the far horizons as heavily as last week's g = 0.88 did.
6. **The data-quality argument has flipped from a source of upside risk to a source of confidence.** Every disputed tail value from the last three runs has been resolved in favour of the prior runs' inferences (§1.2). The confirmed curve is not being depressed by parsing gaps; the measured level is the real level.

**Indirect (weak) evidence on the other 9 neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (SitRep n.114 of 2026-09-05 ingested, and five previously malformed rows repaired). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-09-05 (anchor). Days: 17 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) + 5 (Sep) = **114 days = 16.285714 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 × 16.285714 = **146.571426 country-weeks**.
- Naive average hazard = 1 / 146.571426 = **0.00682261 per country-week** (prior runs: 0.00972 → 0.009044 → 0.008363 → 0.0079365 → 0.0073375; the denominator grew 10.3 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-09-05 = 9 + 31 + 31 + 5 = 76 days = 10.857143 weeks × 9 neighbours = **97.714287 country-weeks with zero onsets**, spanning the outbreak's highest-incidence period.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 97.714287 = **0.00511693**/country-week.
- Rule-of-three 95 % upper bound: 3 / 97.714287 = **0.03070159**/country-week.
- Consistency of candidate means with the null, P(0 events) = exp(−97.714287 λ̄): at λ̄ = 0.0077778 (adopted) → exp(−0.759991) = **0.47** (comfortable); at λ̄ = 0.0095899 (unshaded) → exp(−0.937070) = **0.39** (acceptable); at λ̄ = 0.030 → exp(−2.9314) = **0.053** (unlikely).

### 5.2 Scaling to current epidemic intensity

Mean weekly confirmed incidence over the whole window = 6604 / 16.285714 = 6604 × 7 / 114 = 46228 / 114 = **405.51/week**.

Current weekly incidence, from three cuts at the anchor:
- exact 7-day window 08-29 → 09-05: 6604 − 6041 = **563**
- 8-day clean-endpoint rate 08-28 → 09-05: 659 / 8 × 7 = **576.6**
- mean of the last three rolling 7-day windows (to 09-03, 09-04, 09-05): (573 + 577 + 563)/3 = **571.0**

Adopted **570/week** (mean of the three = 1710.6/3 = 570.2). Ratio = 570 / 405.51 = **1.4056** (prior runs: 1.624 → 1.386 → 1.768 → 1.688 → 1.2608).

Hazard ∝ incidence ⇒ current average neighbour hazard = 0.00682261 × 1.4056 = **0.0095899**/country-week. Σ over 9 neighbours = **0.0863087**.

I apply a **×0.81 shade** → mean **0.0077678**/country-week (Σ = 0.069910; rounded to per-neighbour 4-dp values that sum to **Σλ = 0.0700**, §5.3), tightened marginally from last run's ×0.82.
- *Reasons to shade down (slightly harder than last week):* **10.3 further zero-onset country-weeks** (recent-window exposure 87.43 → 97.71); the timing argument now sits at **0.197 %** of integrated intensity (was 0.22 %); a **6.30×** rise in DRC's cumulative burden since the last importation has produced zero further country onsets; and — new this week — the series is now clean end-to-end (§1.2), which removes the "the confirmed curve may be lab-censored by parsing gaps, so the true hazard is higher than measured" argument that partly held the shade up in the last three runs.
- *Reasons the shade is not deeper:* confirmed incidence is **rising again** off its trough (487 → 563/week over the last 8 days) and remains high in absolute terms; `under_investigation` has not been re-measured in 32 days; and Uganda contributed **no fresh negative observation for a third consecutive run**, with its as-of date now **42 days** stale, so a post-2026-07-28 Ugandan or third-country event could be unobserved rather than absent. The shade therefore moves only 0.01; the level change this week comes from *measured* data, not from a bigger judgmental discount.

**Revision versus the prior run, itemised:**

| Component | 2026-09-01 run | This run | Why |
|---|---|---|---|
| Base-rate hazard | 1 / 136.2857 = 0.0073375 | 1 / 146.5714 = **0.0068226** | +10.3 event-free country-weeks |
| Current / mean intensity ratio | 495 / 392.59 = 1.2608 | 570 / 405.51 = **1.4056** | weekly incidence rebounded 495 → ~570 off its 08-28 trough |
| Shade for countervailing evidence | ×0.82 | **×0.81** | 10.3 more zero-onset country-weeks + series now clean (removes the lab-censoring upside argument); offset by Uganda 42 d stale and the case rebound |
| **λ̄** | 0.0075889 | **0.0077778** | net +2.5 % |
| **Σλ** | 0.0683 | **0.0700** | as above |
| Weekly hazard growth g | 0.88 (decline) | **0.94** (slow decline off a trough) | cases 0.95, deaths 0.89, isolation 1.01 → blend 0.944 |
| In-flight term at +1 | 0.29 | **0.29** | anchor→forecast gap narrowed 4 d → **3 d** (argues down) but incidence now rising and both staleness counters worsened (argue up) — net unchanged |
| Horizon windows (days) | 9 / 16 / 23 / 30 | **8 / 15 / 22 / 29** | anchor moved forward 8 d to 2026-09-05 |
| **H₄** | 3.5897 | **3.9445** | g nearer 1 discounts the far horizons less; windows 1 d shorter |
| Expected neighbour onsets over 4 weeks | 0.245 | **0.276** | H₄ · Σλ |

This is a **+13 % revision** — far more stable than last week's −49 %, and in the opposite direction. It is driven by two measured facts: (a) the case curve bottomed at exactly the prior anchor and has risen 13.5 % since, taking `g` from 0.88 to 0.94 and the intensity ratio from 1.26 to 1.41; and (b) the base-rate denominator grew again with no new event, which pulls the other way. The judgmental shade moved 0.01. Last run's pre-registered leading indicator #1 ("a clean block ending ~2026-09-05 above ~85/day would restore g ≈ 1.00") realised at 82.4/day over 08-28→09-05 — just below that trigger, and `g` went to 0.94 rather than 1.00, as pre-registered.

### 5.3 Per-neighbour weekly hazards λ

The *level* (Σλ = 0.0700) is evidence-calibrated above. The *relative ordering* rests on (a) the evidence-based inference that active transmission has been close enough to DRC's **eastern** border to export 15 cases into Uganda, so other eastern-flank neighbours inherit elevated proximity risk; and (b) **structural priors (SP)** on crossing volumes, border porosity, corridor type and neighbour response capacity. **No new in-repo evidence re-ranks any neighbour this week** (the geography grep is still empty, §1.3), so the prior run's shares are retained exactly and rescaled by 0.0700 / 0.0683 = **1.024890**.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.0166 | E: shares DRC's eastern border — the same flank that exported 15 cases to Uganda; days-since-last-known-export from that flank = 76 (Uganda's 2026-06-21). **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa; dense peri-urban populations both sides. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.0129 | E: borders *both* source countries (DRC's north-east and Uganda). **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.0114 | E: eastern-flank neighbour (South Kivu side). **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.0076 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank the Uganda importations implicate. |
| **Central African Republic** | 0.0059 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). Remote from the eastern flank. |
| **Tanzania** | 0.0048 | E: borders both source countries; the Uganda-mediated route now has 76 case-free days behind it (§4.2), though that observation is 39 d old. **SP:** the DRC frontier is Lake Tanganyika (boat traffic, Kigoma) — a lower-volume, slower corridor than a road border. |
| **Kenya** | 0.0043 | E: no DRC land border; adjacency is via Uganda, whose chains are extinguished (0 active contacts, 0 admissions) — this caps Kenya's land-route hazard, but a 42-day-stale as-of date prevents cutting further. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab capacity means an importation would be detected. |
| **Zambia** | 0.0038 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul, and far from the eastern flank; decent surveillance. |
| **Angola** | 0.0027 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.0700** | mean **0.0077778**/country-week, matching §5.2 to rounding |

### 5.4 Cumulative hazard multiplier by horizon

The horizon windows are 8 / 15 / 22 / 29 days from the anchor (= 1.142857 / 2.142857 / 3.142857 / 4.142857 weeks) and the hazard declines at g = 0.94/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1) / ln g`, with ln 0.94 = −(0.06 + 0.0018 + 0.000072 + 0.00000324 + 0.00000016 + 0.00000001) = **−0.06187541**.

- t₁ = 1.142857: exponent −0.07071475 → g^t = 0.93172763 → A₁ = 0.06827237 / 0.06187541 = **1.1034**
- t₂ = 2.142857: exponent −0.13259016 → g^t = 0.87582397 → A₂ = 0.12417603 / 0.06187541 = **2.0069**
- t₃ = 3.142857: exponent −0.19446557 → g^t = 0.82327449 → A₃ = 0.17672551 / 0.06187541 = **2.8562**
- t₄ = 4.142857: exponent −0.25634098 → g^t = 0.77387812 → A₄ = 0.22612188 / 0.06187541 = **3.6545**

Plus a one-off **in-flight term of 0.29** (**SP**) — the probability mass from an importation that has already crossed before `forecast_date` and surfaces inside the horizon: up-to-21-day incubation, a **3-day** anchor→forecast gap (2026-09-05 → 2026-09-08, narrower than last run's 4 days), the DRC alert pool unmeasured since 2026-08-04 (32 d), and Uganda's as-of date 42 days stale. Held at 0.29 rather than reduced with the gap, because the incidence feeding it has turned up and both staleness counters worsened by 7 days.

- H₁ = 0.29 + 1.1034 = **1.3934**
- H₂ = 0.29 + 2.0069 = **2.2969**
- H₃ = 0.29 + 2.8562 = **3.1462**
- H₄ = 0.29 + 3.6545 = **3.9445**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24.

Worked example, **Rwanda +4**: x = 3.9445 × 0.0166 = 0.06547870; p = 0.06547870 − 0.00214373 + 0.00004679 − 0.00000077 = **0.06338099 → 0.06**.
Worked example, **South Sudan +4**: x = 3.9445 × 0.0129 = 0.05088405; p = 0.05088405 − 0.00129459 + 0.00002195 − 0.00000028 = **0.04961113 → 0.05**.
Worked example, **Angola +1**: x = 1.3934 × 0.0027 = 0.00376218; p = 0.00376218 − 0.00000708 + 0.00000001 = **0.00375511 → 0.01 (floor, see below)**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.0166 | 0.02286→**0.02** | 0.03741→**0.04** | 0.05089→**0.05** | 0.06338→**0.06** |
| South Sudan | 0.0129 | 0.01781→**0.02** | 0.02920→**0.03** | 0.03977→**0.04** | 0.04961→**0.05** |
| Burundi | 0.0114 | 0.01576→**0.02** | 0.02584→**0.03** | 0.03523→**0.04** | 0.04397→**0.04** |
| Republic of the Congo | 0.0076 | 0.01053→**0.01** | 0.01730→**0.02** | 0.02363→**0.02** | 0.02953→**0.03** |
| Central African Republic | 0.0059 | 0.00819→**0.01** | 0.01346→**0.01** | 0.01839→**0.02** | 0.02300→**0.02** |
| Tanzania | 0.0048 | 0.00667→**0.01** | 0.01096→**0.01** | 0.01499→**0.01** | 0.01876→**0.02** |
| Kenya | 0.0043 | 0.00597→**0.01** | 0.00983→**0.01** | 0.01344→**0.01** | 0.01682→**0.02** |
| Zambia | 0.0038 | 0.00528→**0.01** | 0.00869→**0.01** | 0.01188→**0.01** | 0.01488→**0.01** |
| Angola | 0.0027 | 0.00376→**0.01*** | 0.00618→**0.01** | 0.00846→**0.01** | 0.01059→**0.01** |

`*` = **0.01 reporting floor applied** in place of a 2-dp round to 0.00, per the instruction to avoid degenerate values. Only one `imported_case` cell (Angola +1) needed the floor this week, versus six last week — the higher level means the format now represents most cells honestly. The unrounded ordering is strict everywhere and is the basis for all aggregates.

Implied expected number of neighbour onsets over the four weeks = H₄ · Σλ = 3.9445 × 0.0700 = **0.276** ("about a quarter of a neighbour onset expected"), versus 0.245 (09-01), 0.485 (08-25), 0.586 (08-18), 0.417 (08-11), 0.60 (08-04) and 1.01 (07-28).

## 6. Local transmission

**Conditional q = P(≥1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, has been flat at 20 cases since 2026-06-21, and has processed 3525 persons tested without a further case. The point estimate is unchanged and Uganda contributed no new data for a third run, so the prior q vector is retained (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| Rwanda, Kenya | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k — re-derived this run with the new g and horizon windows.** Local transmission by +k requires an importation *plus* a delay D = one serial interval + the second-generation case's incubation and laboratory confirmation. I assume (**SP**, no in-repo data exists to calibrate D; unchanged from last run so the two runs are comparable) F_D(0) = 0, F_D(1 wk) = 0.20, F_D(2 wk) = 0.55, F_D(3 wk) = 0.80, F_D(4 wk) = 0.92, F_D(5 wk) = 0.96, linearly interpolated. Then

`f_k = [ A_k · R_k  +  0.29 · F_D(t_k + 0.5) ] / H_k`, where `R_k = ∫₀^{t_k} g^s F_D(t_k − s) ds / ∫₀^{t_k} g^s ds`

(the second term is the in-flight mass, whose importations are taken to have occurred ~0.5 wk before the anchor→forecast window). Evaluating the integrals by midpoint rule on 3/4/5/6 sub-intervals (the midpoint approximation of each denominator reproduced A_k to 4 dp — 1.1034 / 2.0068 / 2.8555 / 3.6542 — confirming the quadrature):

| k | R_k | in-flight F_D(t_k+0.5) | f_k |
|---|---|---|---|
| +1 | 0.1155 | 0.4250 | (1.1034×0.1155 + 0.29×0.4250)/1.3934 = 0.25069/1.3934 = **0.180 → 0.18** |
| +2 | 0.2661 | 0.7107 | (2.0069×0.2661 + 0.29×0.7107)/2.2969 = 0.74014/2.2969 = **0.322 → 0.32** |
| +3 | 0.4157 | 0.8771 | (2.8562×0.4157 + 0.29×0.8771)/3.1462 = 1.44169/3.1462 = **0.458 → 0.46** |
| +4 | 0.5382 | 0.9457 | (3.6545×0.5382 + 0.29×0.9457)/3.9445 = 2.24098/3.9445 = **0.568 → 0.57** |

This vector (0.18 / 0.32 / 0.46 / 0.57) is slightly *lower* than last run's derived 0.20 / 0.35 / 0.49 / 0.61, for two compounding reasons: the horizon windows are one day shorter, and `g` is nearer 1, which spreads importations more evenly through the window instead of front-loading them, leaving less time for a second generation to appear before the horizon. Both effects are captured correctly by the derivation.

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.57 = **0.2565 < 1** guarantees p_local ≤ p_imported at every cell.

Worked example, **South Sudan +4**: 0.04961113 × 0.45 × 0.57 = 0.04961113 × 0.2565 = **0.01272525 → 0.01**.
Worked example, **Rwanda +4**: 0.06338099 × 0.26 × 0.57 = 0.06338099 × 0.1482 = **0.00939306 → 0.01**.
Worked example, **Angola +1**: 0.00375511 × 0.38 × 0.18 = 0.00375511 × 0.0684 = **0.00025685 → 0.01** (floor).

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.00144 | 0.00420 | 0.00823 | **0.01273** |
| Burundi | 0.42 | 0.00119 | 0.00347 | 0.00681 | **0.01053** |
| Rwanda | 0.26 | 0.00107 | 0.00311 | 0.00609 | **0.00939** |
| Republic of the Congo | 0.38 | 0.00072 | 0.00210 | 0.00413 | **0.00640** |
| Central African Republic | 0.45 | 0.00066 | 0.00194 | 0.00381 | **0.00590** |
| Tanzania | 0.35 | 0.00042 | 0.00123 | 0.00241 | **0.00374** |
| Zambia | 0.35 | 0.00033 | 0.00097 | 0.00191 | **0.00297** |
| Kenya | 0.26 | 0.00028 | 0.00082 | 0.00161 | **0.00249** |
| Angola | 0.38 | 0.00026 | 0.00075 | 0.00148 | **0.00229** |

**Rounding-floor disclosure — important.** The genuine `local_transmission` values span 0.00026–0.01273. At 2 dp, **all 36 neighbour cells report 0.01**: eleven of them (the five ≥ 0.005 at +4, plus South Sudan/Burundi/Rwanda at +3, and the +4 values of RoC and CAR) round there naturally, and the remaining cells sit at the **0.01 floor** per the instruction to avoid degenerate 0.00 values. The reported `local_transmission` block is therefore completely flat and carries **no** information beyond "below 0.015"; the real, strictly ordered values are the table above, and `ANY_NEIGHBOUR` is computed from those unrounded values so the floor does not propagate into the aggregate. This is a resolution artefact of a 2-dp format applied to genuinely rare events, not a claim that the nine neighbours are equally at risk.

## 7. ANY_NEIGHBOUR aggregate

**Stated assumption:** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and then rounded. This is an approximation: the true risks are **positively correlated**, since they share one driver (DRC's epidemic intensity and its geography), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ), Σλ = 0.0700.

- +1: 1.3934 × 0.0700 = 0.09753800; e^−x = 1 − 0.09753800 + 0.00475683 − 0.00015464 + 0.00000377 − 0.00000007 = 0.90706789 → ANY = 0.09293211 → **0.09**
- +2: 2.2969 × 0.0700 = 0.16078300; e^−x = 1 − 0.16078300 + 0.01292559 − 0.00069275 + 0.00002785 − 0.00000090 + 0.00000002 = 0.85147681 → ANY = 0.14852319 → **0.15**
- +3: 3.1462 × 0.0700 = 0.22023400; e^−x = e^−0.2 × e^−0.020234 = 0.81873075 × 0.97996933 = 0.80232709 → ANY = 0.19767291 → **0.20**
- +4: 3.9445 × 0.0700 = 0.27611500; e^−x = e^−0.25 × e^−0.026115 = 0.77880078 × 0.97422303 = 0.75872971 → ANY = 0.24127029 → **0.24**

Bounds check against the **reported (rounded/floored)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.02 | 0.09 | 0.12 | OK |
| +2 | 0.04 | 0.15 | 0.17 | OK |
| +3 | 0.05 | 0.20 | 0.21 | OK |
| +4 | 0.06 | 0.24 | 0.26 | OK |

Against unrounded values at +4: Σ = 0.27054578 ≥ ANY 0.24127029 ≥ max 0.06338099. OK.

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.00637722, Σp²/2 = 0.00000302 → ln∏ = −0.00638024 → ∏ = 0.99364007 → ANY = 0.00635993 → **0.01**
- +2: Σp = 0.01860363, Σp²/2 = 0.00002565 → ln∏ = −0.01862928 → ∏ = 0.98154316 → ANY = 0.01845684 → **0.02**
- +3: Σp = 0.03647509, Σp²/2 = 0.00009848, Σp³/3 = 0.00000042 → ln∏ = −0.03657399 → ∏ = 0.96408676 → ANY = 0.03591324 → **0.04**
- +4: Σp = 0.05643935, Σp²/2 = 0.00023550, Σp³/3 = 0.00000154 → ln∏ = −0.05667639 → ∏ = 0.94489981 → ANY = 0.05510019 → **0.06**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.01 | 0.09 | OK |
| +2 | 0.01 | 0.02 | 0.09 | OK |
| +3 | 0.01 | 0.04 | 0.09 | OK |
| +4 | 0.01 | 0.06 | 0.09 | OK |

Against unrounded values at +4: Σ = 0.05643935 ≥ ANY 0.05510019 ≥ max 0.01272525. OK.

ANY(local) ≤ ANY(imported) at every horizon: 0.01 ≤ 0.09; 0.02 ≤ 0.15; 0.04 ≤ 0.20; 0.06 ≤ 0.24. OK.

Note that the `ANY_NEIGHBOUR` rows are the only place in this forecast where the differentiation between neighbours fully survives rounding — the aggregate is built from the unrounded per-neighbour hazards and is the most informative number in the CSV.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, rolling 7-day clean-endpoint windows). The rebound from a trough of 487 (week to 08-28) to 563–577 (weeks to 09-03…09-05) is the fact that drove this run's upward revision. A week ending ~2026-09-13 above **~620** would put `g` back at ≈1.00 and push the +4 `ANY_NEIGHBOUR` imported figure toward ~0.27; below **~480** would take `g` to ≈0.88 and the +4 aggregate back toward ~0.21.
2. **Whether the rebound is real or a reporting catch-up.** The trough week (to 08-28) was exactly the week in which three SitRep days emitted no confirmed value at all in the then-current ingest (§1.2). Those values have since arrived (5584 / 5863 / 6041) and the repaired 7-day windows around them are 563 / 488 / 487 — so the trough is *not* an artefact of the gap. But a reporting backlog cleared in early September would still inflate the 09-03…09-05 windows. Watch whether 563–577 holds for a second week.
3. **Deaths per day** (37.7/day over 08-29 → 09-05, down from 52.1/day four weeks earlier, `g_deaths` = 0.89). Because deaths lag cases by 1–2 weeks, the *next two weeks* of this column are the decisive independent test: continued decline confirms the case decline was genuine and the rebound is noise; a flattening or upturn in late September confirms the rebound is epidemiological and `g` should go above 0.95.
4. **`national_suspected_cases_under_investigation`** — frozen at **13 393 (2026-08-04)** for 32 days. Its resumption is the last remaining test of whether the confirmed curve is detection-limited. A large jump would argue for pushing `g` above 0.98.
5. **`national_suspected_cases_in_isolation`** (851 at the anchor; 7-day mean 812.7, versus 821.4 the week before). Now **flat**, having risen +6 %/week last run. This column reversing back upward would be the earliest sign of renewed epidemic growth.
6. **Uganda's `dashboard_as_of_date` actually advancing past 2026-07-28.** Stuck for six runs while `dashboard_updated_relative` slid 7 → 10 → 21 → 28 → 35 → **42** days. Until it moves, the 76-day case-free run is only verified to 2026-07-28, and this is the largest single source of "absence of evidence" in the forecast.
7. **Uganda's `total_persons_tested` resuming its rise with cumulative confirmed still 20** (unchanged at 3525 for three runs). Each further increment would be a dated negative observation justifying a tighter shade; conversely the flat line at 20 cases breaking, or `active_contacts_under_follow_up` returning above 0, would reopen the eastern export corridor and restore Kenya's and Tanzania's Uganda-mediated hazard.
8. **A new `data/processed/<country>/` folder appearing in the pipeline** — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
9. **Publication of DRC subnational (provincial / health-zone) data.** Still the single highest-value missing input; it would convert most of §5.3's ordering from structural prior into evidence.
10. **Further `github_parser_conflicts` on recent dates.** One matching-date deaths disagreement (08-25: 2755 vs 2744) was reconciled this run in favour of the primary SitRep parse. A cluster of such conflicts on anchor-adjacent dates would reintroduce the endpoint uncertainty that §1.2 has just retired.

## 9. Key uncertainties

1. **No subnational DRC data exists in this repository.** The entire cross-neighbour *ordering* — which is what separates Rwanda's 0.06 from Angola's 0.01 at +4 — rests on the Uganda-importation inference (eastern flank implicated) plus **structural priors** on crossing volumes and porosity. If DRC's active transmission is in fact concentrated in the west (Kinshasa / Kongo Central) or north, Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/Burundi over-forecast. This remains the dominant uncertainty.
2. **Week-to-week volatility in the level is the second-largest uncertainty, though it has narrowed.** Expected onsets have gone 1.01 → 0.60 → 0.417 → 0.586 → 0.485 → 0.245 → 0.276 across seven runs. This week's ±13 % move is by far the smallest yet and rests on a now-clean series, but the underlying quantity — the weekly confirmed increment — has swung 648 → 487 → 577 within three weeks. These probabilities should be read as an order of magnitude, not a fine calibration.
3. **The direction of the trend depends on which window you privilege.** Four multi-week cuts say 0.944–0.953; the last two weeks say 0.995; the last eight days say 1.135. I chose the four-week log-linear regression (0.950). A reader who weights only the most recent eight days would set `g` ≈ 1.05–1.13 and raise the +4 `ANY_NEIGHBOUR` imported figure to ~0.28–0.31. **This is the main upside risk to the forecast**, and it is the mirror image of last week's, where the isolation stock was the upside risk.
4. **Deaths and cases now disagree in direction** (`g_deaths` 0.89 vs the last-8-days case ratio 1.135). This is expected from the 1–2 week case→death lag, but it means the 0.5/0.3/0.2 blend is averaging a lagging indicator with a leading one, which biases `g` downward if the rebound is real and upward if it is not.
5. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. Both directions are folded into a single λ, conflating two distinct processes.
6. **Uganda contributed no new information for a third consecutive run and its as-of date is 42 days stale.** A post-2026-07-28 Ugandan importation, or any third-country event, would be unobservable here. This cuts *against* the ×0.81 shade and is why the shade moved only 0.01.
7. **q = 0.333 rests on one country and 15 importations**, all from before 2026-06-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
8. **The delay distribution F_D behind the f vector is entirely a structural prior**, as is the 0.5 / 0.3 / 0.2 column weighting behind `g` and the 0.29 in-flight term. Together these move H₄ by roughly ±10 % and f₄ by roughly ±0.15. Because F_D is unchanged from last run, the f-vector *change* (0.20/0.35/0.49/0.61 → 0.18/0.32/0.46/0.57) is fully attributable to the measured `g` and the shorter windows.
9. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
10. **No WHO regional risk assessment, IHR/PoE policy document, vaccine-deployment record, or mobility/displacement dataset is in this repository.** The only *evidence* proxy for PoE intensity and preparedness is Uganda's screening and testing counters (5465 screened; 2105 inbound / 1714 outbound; 3525 tested); all further preparedness differentiation is a **structural prior**.
11. **The 0.01 reporting floor still swallows the entire `local_transmission` block** (all 36 neighbour cells) though it now touches only one `imported_case` cell (Angola +1, down from six last week). The unrounded tables in §5.4 and §6 are the substantive output.
12. **Anchor mismatch between source countries.** The single `anchor_date` 2026-09-05 is DRC's; Uganda's case series is verified only to 2026-07-28, i.e. 39 days older.
13. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and so pulls the base rate down slightly.
14. **One data hole remains** (2026-08-05, no confirmed value; the gap-fallback for that date captured an evidently malformed grid). Because the series is cumulative and 08-05 is never used as a window endpoint, no rate in §4.1 is affected — but it is the one place the series is still incomplete.

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 2 dp, none 0.00 or 1.00 (range 0.01–0.24). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (equality only where both sit at 0.01; strict in the unrounded values everywhere, since max q·f = 0.2565 < 1). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables), checked against rounded and, at +4, unrounded values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC;Uganda` on every row; `anchor_date` = 2026-09-05 on every row; `days_from_anchor` = 8/15/22/29 matching +1/+2/+3/+4 (horizon_dates 2026-09-13 / 09-20 / 09-27 / 10-04, all Sundays on/after `forecast_date` 2026-09-08). OK
- **DRC and Uganda never appear as `neighbour_country`.** OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP / structural prior**. OK
- Matching-date agreement between the GitHub per-column series and the combined CSV verified at 2026-09-05 on all four live columns; the one matching-date disagreement (2026-08-25 deaths, 2755 vs 2744) reconciled in favour of the primary INSP SitRep parse, with the sensitivity shown to be nil at 2 dp (§1.1). All tail artefacts of the last three runs verified resolved upstream (§1.2); only 2026-08-05 remains incomplete and is never used as a window endpoint. OK
- No `forecasts/spread/2026-09-08.csv` existed before this run, so no `_v2` suffix was needed. OK
