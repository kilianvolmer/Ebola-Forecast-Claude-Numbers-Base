# Cross-border spillover forecast — BDBV 2026 outbreak (sources: DRC + Uganda)

- **forecast_date:** 2026-08-25 (Tuesday; supplied by run context — no clock available)
- **anchor_date:** 2026-08-20 (latest *reliable* affected-country data point; see §1.2 for why not 08-21/08-22)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-08-25.csv` (80 data rows + header; **no `_v2` suffix** — `forecasts/spread/` contained only 2026-07-28, 2026-08-04, 2026-08-11 and 2026-08-18 before this run)
- **Prior companion:** `reasoning/2026-08-18_spread-forecast.md` — used as a **prior only**. Its hazard-model *structure* (Poisson onset hazard, per-neighbour shares, q vector, lag attenuation) is reused where it was evidence-anchored; its *level* and its hazard-growth term `g` are **revised down** on new measured data (§5.2, §5.4). Not copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered, cumulative suspected, suspected in isolation, suspected under investigation; daily rows 2026-05-14 → **2026-08-22** (92 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date` / `latest_value`: confirmed cases **2026-08-20 = 5375**, confirmed deaths **2026-08-20 = 2557**, recovered **2026-08-20 = 1167**, suspected in isolation **2026-08-20 = 737**, cumulative suspected **2026-08-04 = 270**, suspected under investigation **2026-08-04 = 13393**, suspected deaths 2026-07-11 = 91. Plus `insp_fallback` for **2026-08-22** (SitRep **n.100**) and `insp_gap_fallbacks` for 2026-08-16 (n.94), 08-18 (n.96), 08-21 (n.99), 08-22 (n.100), and the older 07-12 / 07-14 / 07-21 / 07-24 / 08-05 / 08-06 / 08-12 / 08-13 / 08-14 entries |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28**; cumulative flat at **20** since **2026-06-21** (last new case) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields each: imported 15 / local 5, contacts, alerts, admissions, traveller screening, **`total_persons_tested` 2482 → 3525** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 28 days ago"**, `case_series_end` 2026-07-28, `case_series_rows` 66, `latest_cumulative_confirmed_cases` **20**, `latest_total_persons_tested` **3525** |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log (3 rows, unchanged) — evidence the INSP ingestion pipeline actively revises/harmonises the series |
| `reasoning/2026-08-18_spread-forecast.md` | Prior companion: previous λ vector and shares, q vector, lag-attenuation vector f, previous level calibration (λ̄ = 0.01257, Σλ = 0.1131, g = 1.08, H₄ = 5.179, expected onsets 0.586) |

### 1.1 Authority / source-agreement check

All DRC figures are **INSP / national MoH** (no aggregator anywhere in the chain), so there is **no MoH-vs-aggregator conflict to reconcile**. The GitHub per-column `latest_value`s agree **exactly** with the combined CSV row on the matching date **2026-08-20** (5375 / 2557 / 1167 / 737). Dates 2026-08-21 and 2026-08-22 exist only via the direct-INSP SitRep fallback path (n.99, n.100), which is the same authority but a different (grid-scraping) extraction route — and it is demonstrably mis-parsed on those two days (§1.2).

**One matching-date disagreement was found and reconciled.** Uganda's `2026-07-28` snapshot row read `total_persons_tested = 2482` in last week's ingest and reads **3525** this week. Both are the same authority (Uganda MoH dashboard); the later ingest is corroborated by `numerical_data_uganda_metadata.json` → `latest_total_persons_tested = 3525`, so **3525 is used**. All other 14 fields on that row are unchanged. This is the first content change in Uganda's snapshot since 2026-07-21 and is treated as **new evidence** (§4.2).

### 1.2 Data-integrity findings I act on

1. **The 2026-08-06 row remains malformed and is still excluded** (confirmed = 5, deaths = 53, recovered = 3, suspected = 4, in isolation = 2 — a cumulative series cannot fall from 3973 to 5). `insp_gap_fallbacks` (SitRep n.84) shows the scraper matched the wrong grid cells. Uncorrected for a third consecutive run.
2. **The deaths↔recovered column mis-mapping has recurred on 2026-08-12/13/14 and 2026-08-18.** As ingested, 08-12/13/14 read deaths = 634 / 749 / 777 and recovered = 2184 / 2214 / 2272; 08-18 reads deaths = *blank* and recovered = 2476. The correct reading is deaths = 2184 / 2214 / 2272 / 2476 (each sits monotonically between the clean neighbours 2128 at 08-11, 2325 at 08-15, 2420 at 08-17 and 2516 at 08-19), with recovered missing. The 634 / 749 / 777 values sit inside the recent `suspected_cases_in_isolation` range 570–837 and are most likely that tile.
3. **2026-08-21 and 2026-08-22 are mis-parsed in the *confirmed-case* column** — the first time this has happened to the outbreak's backbone series. 08-21 reads confirmed = **2606**, recovered = **5458**; 08-22 reads confirmed = **2642**, recovered = 1200. A cumulative confirmed count cannot fall from 5375 (08-20) to 2606. The internally consistent reading is 08-21: confirmed 5458 / deaths 2606, and 08-22: deaths 2642 / recovered 1200 / confirmed missing (2606 and 2642 continue the death series 2516 → 2557 → **2606** → **2642**; 5458 continues the confirmed series 5290 → 5375 → **5458**).
   **Because that repair is an inference, the anchor is set at 2026-08-20** — the last date on which every column is unambiguous *and* is independently confirmed by the GitHub per-column `latest_date` / `latest_value` (§1.1). No rate below depends on the 08-21/08-22 repair; where I quote them it is only as a corroborating direction check.
4. **The confirmed-case column is clean and complete for 2026-08-08 → 2026-08-20** — thirteen consecutive strictly-increasing days (4209, 4381, 4449, 4566, 4665, 4727, 4843, 4945, 5021, 5105, 5208, 5290, 5375). This is the longest unbroken stretch of the outbreak and is the backbone of this run's revision.

### 1.3 Geographic resolution

I grepped all of `data/` for `Rwanda|Kenya|South Sudan|Burundi|Tanzania|Zambia|Angola|Central African|Congo-Brazzaville|Soudan`: **zero matches in zero files**. `data/raw/` does not exist in the working tree (only referenced by metadata paths). There is still **no subnational DRC data and no third-country data of any kind** in this repository. Every statement below about *which* border is near active transmission is therefore either (a) inferred from the Uganda importation record, or (b) an explicitly labelled **structural prior (SP)**.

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

Weekday anchor without a clock: `numerical_data_uganda_metadata.json` states 2026-07-28 was a **Tuesday**, and `dashboard_updated_relative` = "Updated 28 days ago" against `dashboard_as_of_date` 2026-07-28 gives 2026-07-28 + 28 d = **2026-08-25**, independently confirming both `forecast_date` and its weekday (Tuesday). The reporting week ends **Sunday** (consistent with all four prior runs and with the Sunday-to-Sunday structure of the DRC series). Sunday 2026-08-23 falls *before* `forecast_date`, so the next four week-endings on/after 2026-08-25 are:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-08-20) |
|---|---|---|---|
| +1 | 2026-08-30 | Sunday | 10 |
| +2 | 2026-09-06 | Sunday | 17 |
| +3 | 2026-09-13 | Sunday | 24 |
| +4 | 2026-09-20 | Sunday | 31 |

(2026-08-25 Tue ⇒ 2026-08-20 = Thursday ⇒ 08-30 − 08-20 = 10 days.) Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-08-20

- Cumulative confirmed cases **5375**; confirmed deaths **2557**; recovered **1167**. Crude CFR = 2557 / 5375 = **47.6 %** (47.0 % at the 08-15 anchor, 45.5 % at 08-08).
- Suspected cases in isolation at the anchor **737**; recent run 730 (08-15), 782 (08-17), 837 (08-19), 737 (08-20) — noisy but clearly **higher** than the 08-08…08-11 run (595 / 704 / 716 / 570).
- Suspected cases under investigation: last available **13 393 (2026-08-04)** — **stale by 16 days** (the 08-05 value 14 673 comes from a gap fallback with only that one indicator). No value since.

**Daily confirmed increments, read off the clean 08-08 → 08-20 stretch:**

| Date | Cum. confirmed | Δ |
|---|---|---|
| 08-08 | 4209 | — |
| 08-09 | 4381 | +172 |
| 08-10 | 4449 | +68 |
| 08-11 | 4566 | +117 |
| 08-12 | 4665 | +99 |
| 08-13 | 4727 | +62 |
| 08-14 | 4843 | +116 |
| 08-15 | 4945 | +102 |
| 08-16 | 5021 | +76 |
| 08-17 | 5105 | +84 |
| 08-18 | 5208 | +103 |
| 08-19 | 5290 | +82 |
| 08-20 | 5375 | +85 |

**Sunday-to-Sunday confirmed-case increments:**

| Week ending | Cumulative | Weekly increment | per day |
|---|---|---|---|
| 2026-07-26 | 3262 | +839 (batch-inflated) | 119.9 |
| 2026-08-02 | 3802 | +540 | 77.1 |
| 2026-08-09 | 4381 | +579 (hole-depressed) | 82.7 |
| 2026-08-16 | 5021 | **+640** | **91.4** |
| 2026-08-23 (partial, 4 d to 08-20) | 5375 | +354 → 7-d equivalent **619.5** | **88.5** |

> **Key new fact — DRC's confirmed incidence has stopped accelerating and has settled onto a high plateau.** Last run measured 94.0 cases/day (08-09 → 08-15) and set the weekly hazard-growth term to g = 1.08. Twelve further clean days give **86.0/day** over 08-15 → 08-20 and **92.6/day** over the full 7-day window 08-13 → 08-20. The record-high weekly total (640, week ending 08-16) has not been exceeded by the following partial week (619.5 equivalent).

**Robustness of the "plateau, not growth" reading to how the windows are cut** (all four cuts computed by hand):

| Cut | Earlier rate | Later rate | Implied weekly ratio |
|---|---|---|---|
| Catch-up-free 5/6-day pair: 08-09→08-14 (462/5 = 92.4) vs 08-15→08-20 (430/5 = 86.0) | 92.4 | 86.0 | 86.0/92.4 = 0.9307 over 6 d ⇒ 0.9307^(7/6) = **0.92** |
| Sunday weeks: 579 (to 08-09) → 640 (to 08-16) → 619.5 (proj. to 08-23) | — | — | 1.106 then 0.968; geometric mean of the two = √1.0706 = **1.035** |
| Sunday weeks with the hole allowed for (the week to 08-09 is depressed by the 08-05…08-07 reporting hole, only partly repaid by the +172 catch-up on 08-09) | ≈630–660 | 640 | ≈ **1.00** |
| Overlapping 7-day windows ending near the anchor: 08-11→08-18 = 642; 08-13→08-20 = 648 | 642 | 648 | **1.01** over 2 d ⇒ ≈1.03/wk |

Reconciling: the apparent 1.106 Sunday-on-Sunday jump is an artefact of comparing against the hole-depressed week to 08-09, and the apparent 0.92 decline is an artefact of comparing against the catch-up-inflated days. The reconciled case-column reading is **g_cases ≈ 1.00** (plateau), bracketed by 0.92 and 1.04.

**Deaths (using only clean or §1.2-repaired endpoints, 7-day windows):**

| Window | Δ deaths | per day |
|---|---|---|
| 08-04 (1801) → 08-11 (2128) | +327 | 46.7 |
| 08-11 (2128) → 08-18 (2476*) | +348 | 49.7 |
| 08-13 (2214*) → 08-20 (2557) | +343 | 49.0 |
| 08-15 (2325) → 08-22 (2642*) | +317 | 45.3 |

(* = §1.2 repair; the two windows that use only unambiguous endpoints, 08-04→08-11 = 46.7/day and 08-11→08-20 = 429/9 = 47.7/day, give ratio 1.021 and carry the same message.) Deaths are a **plateau with a slight late downturn**: 45.3 / 46.7 = 0.9696 across an 11-day centre-to-centre gap ⇒ per week 0.9696^(7/11) = **0.98**. Last run measured death growth at 1.164; that has now clearly resolved.

**Isolation stock — the one column pointing up.** Mean over 08-08…08-11 (595, 704, 716, 570) = 2585/4 = **646.3**; mean over 08-15…08-20 (730, 782, 837, 737) = 3086/4 = **771.5**. Ratio 771.5 / 646.3 = 1.1938 across an ~8-day centre gap ⇒ per week 1.1938^(7/8) = **1.17**. This reverses last week's 0.85 reading and says the suspected-case pipeline is still filling.

**Recovered** also rising: 1040 (08-15) → 1091 (08-17) → 1152 (08-19) → 1167 (08-20).

**Setting the hazard growth term g.** Same weights as the prior run (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2 — the weighting is a labelled **SP**, chosen for how directly each column proxies the export hazard):
0.5 × 1.00 + 0.3 × 0.98 + 0.2 × 1.17 = 0.5000 + 0.2940 + 0.2340 = **1.028**.
The two incidence-like columns alone give (1.00 + 0.98)/2 = 0.99. I adopt **g = 1.01** — essentially a plateau, landing between the case/death reading (0.99) and the three-column blend (1.028). Rationale for not going below 1.00: the isolation stock rose 17 %/week and the alert pool has not been re-measured in 16 days, so the confirmed curve may be capacity-censored on the downside. Rationale for not going to 1.03: the isolation stock is a *stock* with the highest measurement noise of the three columns, and both flow columns say plateau. **This reverses last week's g = 1.08 on measured data.**

### 4.2 Uganda (authoritative: Uganda MoH dashboard)

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21**; daily series flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-08-20 − 2026-06-21 = **60 days** nominally case-free.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %).
- PoE activity measurable: `travellers_screened` **5465**; `inbound_travellers` 2105; `outbound_travellers` 1714.

**New this run — the first content change in Uganda's data since 2026-07-21.** `total_persons_tested` on the 2026-07-28 snapshot has been revised **2482 → 3525** (§1.1), corroborated by `latest_total_persons_tested = 3525` in the metadata. That is **+1043 persons tested (+42 %) with cumulative confirmed still 20, deaths still 2, active contacts still 0 and admissions still 0.** This is a genuine, dated negative observation: Uganda's testing effort expanded substantially and found nothing. It materially strengthens the "no further importations into Uganda" inference that last week had to hold at arm's length.

**But the as-of date is still stale, and by more than ever.** `dashboard_as_of_date` remains 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 → 28 days** across four runs. So: the *case series* is verified only through 2026-07-28 (23 days before the anchor), and a *new* Ugandan importation occurring after that date would be unobservable in this repository. The testing revision tells me the dashboard is alive and being refreshed behind a frozen as-of date, which is a reason to trust the "20 cases, 0 active contacts" state more than last week — but not a reason to treat it as current. Net: I credit the Kenya/Tanzania Uganda-mediated discount slightly more than last run, but still do not cut those two λ below their structural floor.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard is not tracking DRC's burden upward — and the evidence for this has strengthened again.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1048 (2026-06-21). DRC's cumulative count has since risen **5.1×** (1048 → 5375) with **zero** further importations recorded into Uganda — now against a 42 % larger Ugandan testing denominator (§4.2) — and no other neighbour appears anywhere in this repository. The single observed country-onset event sits at cumulative case ~13 of 5375 = the first **0.24 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.0024. **The intensity-proportional model demonstrably over-predicts**; the true relationship is saturating (index-cluster geography, PoE interdiction, and/or under-detection abroad). This is the standing basis for shading the level down (§5.2).
4. **Uganda's chains were closed and have stayed closed under more testing** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up, +1043 tests with 0 new cases).
5. **DRC's epidemic has plateaued at its outbreak-record level.** Incidence is the highest of the outbreak (~640–648 confirmed/week) but is no longer accelerating on either flow column. A high *level* keeps the hazard high; the loss of *growth* removes the compounding that drove last week's H₄.

**Indirect (weak) evidence on the other 9 neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (SitRep n.100 of 2026-08-22 was ingested this run, and Uganda's snapshot was revised). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-08-20 (anchor). Days: 17 (May) + 30 (Jun) + 31 (Jul) + 20 (Aug) = **98 days = exactly 14.0 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 × 14.0 = **126.0 country-weeks**.
- Naive average hazard = 1 / 126.0 = **0.0079365 per country-week** (prior runs: 0.00972 → 0.009044 → 0.008363; the denominator grew 6.4 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-08-20 = 60 days = 8.5714 weeks × 9 neighbours = **77.14 country-weeks with zero onsets**, spanning the outbreak's highest-incidence period.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 77.14 = **0.00648/country-week**.
- Rule-of-three 95 % upper bound: 3 / 77.14 = **0.0389/country-week**.
- Consistency of candidate means with the null, P(0 events) = exp(−77.14 λ̄): at λ̄ = 0.011120 (adopted) → exp(−0.85782) = **0.424** (comfortable); at λ̄ = 0.013397 (unshaded) → exp(−1.03357) = **0.356** (still tolerable); at λ̄ = 0.030 → exp(−2.314) = **0.099** (unlikely).

### 5.2 Scaling to current epidemic intensity

Mean weekly confirmed incidence over the whole window = 5375 / 14.0 = **383.9/week**. Current weekly incidence = the full clean 7-day window ending at the anchor, 08-13 (4727) → 08-20 (5375) = **648/week** (corroborated by 08-11 → 08-18 = 642 and 08-12 → 08-19 = 625; the shorter 5-day rate 86.0 × 7 = 602 is the low end of the range). Ratio = 648 / 383.9 = **1.688** (prior runs: 1.624 → 1.386 → 1.768).

Hazard ∝ incidence ⇒ current average neighbour hazard = 0.0079365 × 1.688 = **0.013397/country-week**. Σ over 9 neighbours = **0.12058**.

I apply a **×0.83 shade** → **Σλ = 0.1001** (mean **0.011120/country-week**), tightened from last run's ×0.85.
- *Reasons to shade down (harder than last week):* **6.4 further zero-onset country-weeks** (recent-window exposure 69.43 → 77.14); the timing argument now sits at **0.24 %** of integrated intensity (was 0.26 %); a **5.1×** rise in DRC's cumulative burden since the last importation has produced zero further country onsets; and, new this week, Uganda tested **+1043** more people (2482 → 3525) and still found **zero** new cases, which converts part of last week's "possibly unobserved" caveat into a measured negative.
- *Reasons the shade is not deeper still:* confirmed incidence is at its outbreak **record level** (648/week) even though it has stopped growing; the isolation stock rose **17 %/week** (646 → 772 mean), so the suspected pipeline is still filling; `under_investigation` has not been re-measured since 2026-08-04 (16 days), so confirmed incidence may be lab-censored; Uganda's dashboard as-of date is **28 days** stale, so a post-07-28 Ugandan or third-country event could be unobserved rather than absent.

Per-neighbour λ (§5.3) rounded to 4 dp sum to **Σλ = 0.1001**, the value used in every aggregate below.

**Revision versus the prior run, itemised:**

| Component | 2026-08-18 run | This run | Why |
|---|---|---|---|
| Base-rate hazard | 1 / 119.57 = 0.008363 | 1 / 126.0 = **0.0079365** | +6.4 event-free country-weeks |
| Current / mean intensity ratio | 658.0 / 372.2 = 1.768 | 648 / 383.9 = **1.688** | weekly incidence flat at ~648 while the whole-window mean rose |
| Shade for countervailing evidence | ×0.85 | **×0.83** | 6.4 more zero-onset country-weeks; Uganda +1043 tests, 0 new cases |
| **λ̄** | 0.01257 | **0.011120** | net −11.5 % |
| **Σλ** | 0.1131 | **0.1001** | as above |
| Weekly hazard growth g | 1.08 (growth) | **1.01** (plateau) | cases ≈1.00, deaths 0.98, isolation stock 1.17 → blend 1.028, set to 1.01 |
| In-flight term at +1 | 0.30 | **0.32** | anchor→forecast gap widened 3 d → **5 d**; alert pool unmeasured 16 d; Uganda as-of 28 d stale |
| Horizon windows (days) | 8 / 15 / 22 / 29 | **10 / 17 / 24 / 31** | anchor moved back to the last fully clean row (§1.2.3) |
| **H₄** | 5.179 | **4.848** | g ≈ 1 removes the compounding, partly offset by the 2-day-longer windows |
| Expected neighbour onsets over 4 weeks | 0.586 | **0.485** | H₄ · Σλ |

This is an update on measured facts (thirteen clean days showing a plateau, corroborated by deaths, plus a genuine new Ugandan negative), not drift. It is precisely the reversal the prior run pre-registered as its leading indicator #1 ("a clean week below ~600 confirmed would pull g back toward 1.0" — the realised clean week was 640 and the following partial week projects to 619.5, so g went to 1.01 rather than below 1).

### 5.3 Per-neighbour weekly hazards λ

The *level* (Σλ = 0.1001) is evidence-calibrated above. The *relative ordering* rests on (a) the evidence-based inference that active transmission has been close enough to DRC's **eastern** border to export 15 cases into Uganda, so other eastern-flank neighbours inherit elevated proximity risk; and (b) **structural priors (SP)** on crossing volumes, border porosity, corridor type and neighbour response capacity. **No new in-repo evidence re-ranks any neighbour this week** (the geography grep is still empty, §1.3), so the prior run's shares are retained exactly and rescaled by 0.1001 / 0.1131 = **0.885058**.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.0238 | E: shares DRC's eastern border — the same flank that exported 15 cases to Uganda; days-since-last-known-export from that flank = 60 (Uganda's 2026-06-21). **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa; dense peri-urban populations both sides. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.0185 | E: borders *both* source countries (DRC's north-east and Uganda). **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.0162 | E: eastern-flank neighbour (South Kivu side). **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.0108 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank the Uganda importations implicate. |
| **Central African Republic** | 0.0085 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). Remote from the eastern flank. |
| **Tanzania** | 0.0069 | E: borders both source countries; the Uganda-mediated route now has 60 case-free days *and* a 42 %-larger testing denominator behind it (§4.2). **SP:** the DRC frontier is Lake Tanganyika (boat traffic, Kigoma) — a lower-volume, slower corridor than a road border. |
| **Kenya** | 0.0062 | E: no DRC land border; adjacency is via Uganda, whose chains are extinguished (0 active contacts, 0 admissions) and have now survived +1043 tests — this caps Kenya's land-route hazard, but a 28-day-stale as-of date prevents cutting further. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab capacity means an importation would be detected. |
| **Zambia** | 0.0054 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul, and far from the eastern flank; decent surveillance. |
| **Angola** | 0.0038 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.1001** | mean **0.011120**/country-week, matching §5.2 |

### 5.4 Cumulative hazard multiplier by horizon

The horizon windows are 10 / 17 / 24 / 31 days from the anchor (= 1.428571 / 2.428571 / 3.428571 / 4.428571 weeks) and the hazard grows at g = 1.01/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1) / ln g`, with ln 1.01 = 0.01 − 0.00005 + 0.00000033 = **0.00995033**.

- t₁ = 1.428571: exponent 0.01421476 → g^t = 1.0143163 → A₁ = 0.0143163 / 0.00995033 = **1.4388**
- t₂ = 2.428571: exponent 0.02416509 → g^t = 1.0244594 → A₂ = 0.0244594 / 0.00995033 = **2.4581**
- t₃ = 3.428571: exponent 0.03411542 → g^t = 1.0347040 → A₃ = 0.0347040 / 0.00995033 = **3.4872**
- t₄ = 4.428571: exponent 0.04406575 → g^t = 1.0450511 → A₄ = 0.0450511 / 0.00995033 = **4.5276**

Plus a one-off **in-flight term of 0.32** — the probability mass from an importation that has already crossed before `forecast_date` and surfaces inside the horizon: up-to-21-day incubation, a **5-day** anchor→forecast gap (2026-08-20 → 2026-08-25, wider than last run's 3 days), the DRC alert pool unmeasured since 2026-08-04, and Uganda's as-of date 28 days stale. Raised from 0.30 **solely** because the anchor→forecast gap widened; the plateau (rather than rising) incidence argues the other way and is why it is not raised further.

- H₁ = 0.32 + 1.4388 = **1.7588**
- H₂ = 0.32 + 2.4581 = **2.7781**
- H₃ = 0.32 + 3.4872 = **3.8072**
- H₄ = 0.32 + 4.5276 = **4.8476**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24 + x⁵/120.

Worked example, **Rwanda +4**: x = 4.8476 × 0.0238 = 0.11537288; p = 0.11537288 − 0.00665545 + 0.00025592 − 0.00000738 + 0.00000017 = **0.10896614 → 0.11**.
Worked example, **South Sudan +4**: x = 4.8476 × 0.0185 = 0.08968060; p = 0.08968060 − 0.00402131 + 0.00012019 − 0.00000269 + 0.00000005 = **0.08577684 → 0.09**.
Worked example, **Angola +1**: x = 1.7588 × 0.0038 = 0.00668344; p = 0.00668344 − 0.00002233 + 0.00000005 = **0.00666116 → 0.01**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.0238 | 0.04100→**0.04** | 0.06398→**0.06** | 0.08663→**0.09** | 0.10897→**0.11** |
| South Sudan | 0.0185 | 0.03201→**0.03** | 0.05010→**0.05** | 0.06801→**0.07** | 0.08578→**0.09** |
| Burundi | 0.0162 | 0.02809→**0.03** | 0.04401→**0.04** | 0.05981→**0.06** | 0.07553→**0.08** |
| Republic of the Congo | 0.0108 | 0.01882→**0.02** | 0.02956→**0.03** | 0.04028→**0.04** | 0.05101→**0.05** |
| Central African Republic | 0.0085 | 0.01484→**0.01** | 0.02334→**0.02** | 0.03184→**0.03** | 0.04037→**0.04** |
| Tanzania | 0.0069 | 0.01206→**0.01** | 0.01899→**0.02** | 0.02593→**0.03** | 0.03290→**0.03** |
| Kenya | 0.0062 | 0.01085→**0.01** | 0.01708→**0.02** | 0.02333→**0.02** | 0.02961→**0.03** |
| Zambia | 0.0054 | 0.00945→**0.01** | 0.01489→**0.01** | 0.02035→**0.02** | 0.02584→**0.03** |
| Angola | 0.0038 | 0.00666→**0.01** | 0.01050→**0.01** | 0.01436→**0.01** | 0.01825→**0.02** |

Implied expected number of neighbour onsets over the four weeks = H₄ · Σλ = 4.8476 × 0.1001 = **0.485** ("about half a neighbour onset expected"), down from 0.586 last run, versus 0.417 (08-11), 0.60 (08-04) and 1.01 (07-28).

## 6. Local transmission

**Conditional q = P(≥1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, has been flat at 20 cases since 2026-06-21, and has now processed **3525** persons tested (up from 2482) without a further case — contact tracing *did* terminate the chains, and the enlarged testing denominator confirms it. The point estimate is unchanged, so the prior run's q vector is retained (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| Rwanda, Kenya | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k (SP).** Local transmission requires an importation *plus* roughly one serial interval (~1–2 weeks) *plus* laboratory confirmation of the second-generation case, so local transmission by +k depends on importations that occurred well before +k. Two changes push f slightly **up** from last week's 0.31 / 0.50 / 0.65 / 0.76: the windows are **2 days longer** at every horizon (10/17/24/31 vs 8/15/22/29), and with g ≈ 1 the importation hazard is now **uniform** within each window rather than back-loaded by growth, so more importation mass falls early enough to produce a confirmed second generation. Adopted: **f₁ = 0.34, f₂ = 0.53, f₃ = 0.67, f₄ = 0.77**.

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.77 = **0.3465 < 1** guarantees p_local ≤ p_imported at every cell.

Worked example, **South Sudan +4**: 0.08577684 × 0.45 × 0.77 = 0.08577684 × 0.3465 = **0.02972167 → 0.03**.
Worked example, **Rwanda +4**: 0.10896614 × 0.26 × 0.77 = 0.10896614 × 0.2002 = **0.02181502 → 0.02**.
Worked example, **Kenya +1**: 0.01084533 × 0.26 × 0.34 = 0.01084533 × 0.0884 = **0.00095873 → 0.01** (floor; see disclosure).

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.00490→**0.01** | 0.01195→**0.01** | 0.02051→**0.02** | 0.02972→**0.03** |
| Burundi | 0.42 | 0.00401→**0.01** | 0.00980→**0.01** | 0.01683→**0.02** | 0.02443→**0.02** |
| Rwanda | 0.26 | 0.00362→**0.01** | 0.00882→**0.01** | 0.01509→**0.02** | 0.02182→**0.02** |
| Republic of the Congo | 0.38 | 0.00243→**0.01** | 0.00595→**0.01** | 0.01026→**0.01** | 0.01492→**0.01** |
| Central African Republic | 0.45 | 0.00227→**0.01** | 0.00557→**0.01** | 0.00960→**0.01** | 0.01399→**0.01** |
| Tanzania | 0.35 | 0.00144→**0.01** | 0.00352→**0.01** | 0.00608→**0.01** | 0.00887→**0.01** |
| Zambia | 0.35 | 0.00112→**0.01** | 0.00276→**0.01** | 0.00477→**0.01** | 0.00696→**0.01** |
| Kenya | 0.26 | 0.00096→**0.01** | 0.00235→**0.01** | 0.00406→**0.01** | 0.00593→**0.01** |
| Angola | 0.38 | 0.00086→**0.01** | 0.00211→**0.01** | 0.00366→**0.01** | 0.00534→**0.01** |

**Rounding-floor disclosure.** The genuine `local_transmission` values span 0.00086–0.0297. At 2 dp, **31 of the 36 cells collapse onto a common 0.01 floor**, which overstates the smallest (Angola +1 = 0.00086) by ~12× and erases real differentiation. I report 0.01 rather than 0.00 per the instruction to avoid degenerate values, and `ANY_NEIGHBOUR` is computed from the **unrounded** values so the floor does not propagate into the aggregate. The same applies, less severely, to `imported_case` ties at 2 dp (e.g. Tanzania 0.03290, Kenya 0.02961 and Zambia 0.02584 all print 0.03 at +4); the unrounded ordering is strict everywhere.

## 7. ANY_NEIGHBOUR aggregate

**Stated assumption:** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and then rounded. This is an approximation: the true risks are **positively correlated**, since they share one driver (DRC's epidemic intensity and its geography), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ), Σλ = 0.1001.

- +1: 1.7588 × 0.1001 = 0.17605588; e^−x = 1 − 0.17605588 + 0.01549784 − 0.00090952 + 0.00004003 − 0.00000141 = 0.83857106 → ANY = 0.16142894 → **0.16**
- +2: 2.7781 × 0.1001 = 0.27808781; e^−x = e^−0.25 × e^−0.02808781 = 0.77880078 × 0.97230296 = 0.75723233 → ANY = 0.24276767 → **0.24**
- +3: 3.8072 × 0.1001 = 0.38110072; e^−x = e^−0.4 × e^0.01889928 = 0.67032005 × 1.01907899 = 0.68310837 → ANY = 0.31689163 → **0.32**
- +4: 4.8476 × 0.1001 = 0.48524476; e^−x = e^−0.5 × e^0.01475524 = 0.60653066 × 1.01486464 = 0.61554444 → ANY = 0.38445556 → **0.38**

Bounds check against the **reported (rounded)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.04 | 0.16 | 0.17 | OK |
| +2 | 0.06 | 0.24 | 0.26 | OK |
| +3 | 0.09 | 0.32 | 0.37 | OK |
| +4 | 0.11 | 0.38 | 0.48 | OK |

(+1 also checks against unrounded values: Σ = 0.17377593 ≥ ANY 0.16142894 ≥ max 0.04099542.)

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.02161441, Σp²/2 = 0.00003463 → ln∏ = −0.02164904 → ∏ = 0.97858361 → ANY = 0.02141639 → **0.02**
- +2: Σp = 0.05283160, Σp²/2 = 0.00020646 → ln∏ = −0.05303806 → ∏ = 0.94834393 → ANY = 0.05165607 → **0.05**
- +3: Σp = 0.09085645, Σp²/2 = 0.00060923, Σp³/3 = 0.00000641 → ln∏ = −0.09147209 → ∏ = 0.91258685 → ANY = 0.08741315 → **0.09**
- +4: Σp = 0.13197454, Σp²/2 = 0.00128253, Σp³/3 = 0.00001955 → ln∏ = −0.13327662 → ∏ = 0.87522291 → ANY = 0.12477709 → **0.12**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.02 | 0.09 | OK |
| +2 | 0.01 | 0.05 | 0.09 | OK |
| +3 | 0.02 | 0.09 | 0.12 | OK |
| +4 | 0.03 | 0.12 | 0.13 | OK |

The +4 bound is tight (0.12 ≤ 0.13) only because the 0.01 rounding floor compresses the six smallest neighbours; against unrounded values the bound is comfortable (Σ = 0.13197 ≥ 0.12478 ≥ 0.02972).

ANY(local) ≤ ANY(imported) at every horizon: 0.02 ≤ 0.16; 0.05 ≤ 0.24; 0.09 ≤ 0.32; 0.12 ≤ 0.38. OK.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, 7-day windows). The plateau at 640–648/week is the single fact that drove this run's reduction. A clean week ending 2026-08-30 above ~720 confirmed (≈103/day) would restore g ≈ 1.10 and push the +4 `ANY_NEIGHBOUR` imported figure back toward ~0.44; below ~560 (80/day) would take g to ~0.90 and the +4 aggregate toward ~0.33.
2. **Repair of the 2026-08-21 / 08-22 confirmed-column mis-parse** (§1.2.3) — this is the first time the outbreak's backbone series has been corrupted, and it is why the anchor sits at 08-20 rather than 08-22. Confirmation that 08-21 confirmed = 5458 would put the following week's increment on track for ~610–650 (plateau confirmed).
3. **`national_suspected_cases_under_investigation`** — frozen at **13 393 (2026-08-04)** for 16 days (the 14 673 at 08-05 is a single-indicator gap fallback). Its resumption is the key test of whether confirmed incidence is capacity-censored. Continued growth alongside a flat confirmed curve would mean the export hazard is being *under*-measured and would argue against the ×0.83 shade.
4. **`national_suspected_cases_in_isolation`** (737 at the anchor; run 730 / 782 / 837 / 737). This is now the only column pointing **up** (+17 %/week). If it keeps climbing while confirmations stay flat, the plateau is a detection ceiling, not an epidemiological turn — and g should go back above 1.
5. **The deaths↔recovered column mis-mapping** (§1.2.2), now recurrent across 08-12/13/14 and 08-18. A repair confirming deaths 2184 / 2214 / 2272 / 2476 would firm up the death-based plateau ratio of 0.98.
6. **Repair of the malformed 2026-08-06 row** (5 / 53 / 3 / 4 / 2) — uncorrected for three runs; it is what forces the awkward window arithmetic in §4.1.
7. **Uganda's `dashboard_as_of_date` actually advancing past 2026-07-28.** It has been stuck for four runs while `dashboard_updated_relative` slid 7 → 10 → 21 → 28 days. Until it moves, the 60-day case-free run is only verified to 2026-07-28.
8. **Uganda's `total_persons_tested` continuing to rise with cumulative confirmed still 20** (now 3525 / 20). Each further increment is a direct, dated negative observation and would justify tightening the shade again. Conversely, the flat line at 20 breaking, or `active_contacts_under_follow_up` returning above 0, would reopen the eastern export corridor and restore Kenya's and Tanzania's Uganda-mediated hazard.
9. **A new `data/processed/<country>/` folder appearing in the pipeline** — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
10. **Publication of DRC subnational (provincial / health-zone) data.** Still the single highest-value missing input; it would convert most of §5.3's ordering from structural prior into evidence.

## 9. Key uncertainties

1. **No subnational DRC data exists in this repository.** The entire cross-neighbour *ordering* — which is what separates Rwanda's 0.11 from Angola's 0.02 at +4 — rests on the Uganda-importation inference (eastern flank implicated) plus **structural priors** on crossing volumes and porosity. If DRC's active transmission is in fact concentrated in the west (Kinshasa / Kongo Central) or north, Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/Burundi over-forecast. This remains the dominant uncertainty.
2. **Week-to-week volatility in the level is itself the second-largest uncertainty.** Expected onsets have gone 1.01 → 0.60 → 0.417 → 0.586 → 0.485 across five runs, driven each time by the same fragile quantity — the weekly confirmed increment — measured across a series with a documented hole (08-05…08-07), a recurrent deaths↔recovered mis-map, and now a confirmed-column mis-parse. These probabilities should be read as an order of magnitude, not a fine calibration.
3. **The 2026-08-21 / 08-22 confirmed-column repair is an inference and is deliberately excluded from the anchor** (§1.2.3). If the true 08-21/08-22 confirmed values are materially different from 5458 / ~5540, the plateau reading could be wrong in either direction.
4. **The plateau reading depends on how the 08-05…08-07 hole and the 08-09 catch-up (+172) are handled.** Cuts of the same data give weekly growth ratios from 0.92 to 1.04 (§4.1). I reconciled to ≈1.00; a reader who trusts the catch-up-free 6-day pair would use 0.92 and every probability here would fall ~5–8 % relative.
5. **The isolation stock (+17 %/week) contradicts the two flow columns.** It carries 20 % weight in g; a reader who trusts it more should push g toward 1.05–1.10 and raise the +4 aggregate toward 0.41–0.44. It is the main upside risk to this forecast.
6. **Uganda's as-of date is 28 days stale even though its testing counter moved.** The `total_persons_tested` revision proves the dashboard is being refreshed behind a frozen as-of date — which is reassuring about the "0 active contacts / 20 cases" state but does **not** make it current. A post-2026-07-28 Ugandan importation, or any third-country event, would be unobservable here. This cuts *against* the ×0.83 shade.
7. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. Both directions are folded into a single λ, conflating two distinct processes.
8. **q = 0.333 rests on one country and 15 importations**, all from before 2026-06-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
9. **The lag-attenuation vector f is entirely a structural prior**, as is the 0.5 / 0.3 / 0.2 column weighting behind g and the 0.32 in-flight term. Together these move H₄ by roughly ±10 %.
10. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
11. **No WHO regional risk assessment, IHR/PoE policy document, vaccine-deployment record, or mobility/displacement dataset is in this repository.** The only *evidence* proxy for PoE intensity and preparedness is Uganda's screening and testing counters (5465 screened; 2105 inbound / 1714 outbound; 3525 tested); all further preparedness differentiation is a **structural prior**.
12. **The `local_transmission` 0.01 floor** (§6) means 31 of 36 neighbour cells carry a resolution artefact rather than a meaningful 0.01 estimate, and it is what makes the +4 `ANY ≤ Σ` bound tight.
13. **Anchor mismatch between source countries.** The single `anchor_date` 2026-08-20 is DRC's; Uganda's case series is verified only to 2026-07-28, i.e. 23 days older.
14. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and so pulls the base rate down slightly.

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 2 dp, none 0.00 or 1.00 (range 0.01–0.38). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (ties only where the local value sits at the 0.01 floor against an imported value of 0.01: CAR/Tanzania/Kenya/Zambia/Angola at +1, Zambia/Angola at +2, Angola at +3; strict in the unrounded values everywhere, since max q·f = 0.3465 < 1). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables), checked against rounded and, at +1 and +4, unrounded values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC;Uganda` on every row; `anchor_date` = 2026-08-20 on every row; `days_from_anchor` = 10/17/24/31 matching +1/+2/+3/+4 (horizon_dates 2026-08-30 / 09-06 / 09-13 / 09-20, all Sundays on/after `forecast_date` 2026-08-25). OK
- **DRC and Uganda never appear as `neighbour_country`.** OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP / structural prior**. OK
- Malformed 2026-08-06 row excluded (§1.2.1); 08-12/13/14/18 deaths↔recovered mis-mapping isolated so that no rate depends on it (§1.2.2); 08-21/08-22 confirmed-column mis-parse excluded from the anchor (§1.2.3); matching-date agreement between the GitHub per-column series and the combined CSV verified at 2026-08-20; the one matching-date disagreement (Uganda `total_persons_tested` on 2026-07-28) reconciled in favour of the later, metadata-corroborated ingest (§1.1). OK
- No `forecasts/spread/2026-08-25.csv` existed before this run, so no `_v2` suffix was needed. OK
