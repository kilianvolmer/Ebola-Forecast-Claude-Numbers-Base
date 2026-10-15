# Cross-border spillover forecast — BDBV 2026 outbreak (sources: DRC + Uganda)

- **forecast_date:** 2026-09-01 (Tuesday; supplied by run context — no clock available, independently corroborated in §3)
- **anchor_date:** 2026-08-28 (latest affected-country date on which every backbone column is unambiguous *and* is independently confirmed by the GitHub per-column `latest_date`/`latest_value`; see §1.2)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-09-01.csv` (80 data rows + header; **no `_v2` suffix** — `forecasts/spread/` contained only 2026-07-28, 2026-08-04, 2026-08-11, 2026-08-18 and 2026-08-25 before this run)
- **Prior companion:** `reasoning/2026-08-25_spread-forecast.md` — used as a **prior only**. Its hazard-model *structure* (Poisson onset hazard, per-neighbour shares, q vector) is reused where it was evidence-anchored; its *level*, its hazard-growth term `g` and its lag-attenuation vector `f` are **revised on new measured data / an explicit derivation** (§5.2, §4.1, §6). Not copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered, cumulative suspected, suspected in isolation, suspected under investigation; daily rows 2026-05-14 → **2026-08-30** (100 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date` / `latest_value`: confirmed cases **2026-08-28 = 5945**, confirmed deaths **2026-08-28 = 2862**, recovered **2026-08-28 = 1327**, suspected in isolation **2026-08-28 = 896**, cumulative suspected **2026-08-04 = 270**, suspected under investigation **2026-08-04 = 13393**, suspected deaths 2026-07-11 = 91. Plus `insp_fallback` for **2026-08-30** (SitRep n.108) and `insp_gap_fallbacks` for 2026-08-21 (n.99), 08-23 (n.101), 08-27 (n.105), 08-29 (n.107), 08-30 (n.108) and the older 07-12/07-14/07-21/07-24/08-05/08-06/08-12/08-13/08-14/08-16/08-18 entries |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows); cumulative flat at **20** since **2026-06-21** (last new case, +1 that day) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields each: imported 15 / local 5, contacts, alerts, admissions, traveller screening, `total_persons_tested` 2482 → **3525** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 35 days ago"**, `case_series_end` 2026-07-28, `latest_cumulative_confirmed_cases` **20**, `latest_total_persons_tested` **3525** |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log (3 rows, unchanged) — evidence the INSP ingestion pipeline actively revises/harmonises the series |
| `reasoning/2026-08-25_spread-forecast.md` | Prior companion: previous λ vector and shares, q vector, f vector, level calibration (λ̄ = 0.011120, Σλ = 0.1001, g = 1.01, H₄ = 4.8476, expected onsets 0.485) |

### 1.1 Authority / source-agreement check

All DRC figures are **INSP / national MoH** (no aggregator anywhere in the chain), so there is **no MoH-vs-aggregator conflict to reconcile**. The GitHub per-column `latest_value`s agree **exactly** with the combined CSV row on the matching date **2026-08-28** (confirmed 5945 / deaths 2862 / recovered 1327 / in isolation 896). Dates 2026-08-29 and 2026-08-30 exist only via the direct-INSP SitRep grid-scraping fallback path (n.107, n.108) — same authority, different extraction route — and both are mis-parsed (§1.2).

Uganda's `2026-07-28` snapshot is **unchanged this run** (all 15 fields identical to last week, including `total_persons_tested = 3525`, corroborated by the metadata's `latest_total_persons_tested`). Last week's one matching-date disagreement (2482 → 3525) therefore stands resolved in favour of the later, metadata-corroborated ingest; no new disagreement was found on any matching date.

### 1.2 Data-integrity findings I act on (the "parsing artefacts" at the tail of the DRC series)

The two-value SitRep grid fallback emits values under the labels `national_cumulative_confirmed_cases` and `national_cumulative_recovered_cases` regardless of which indicator it actually captured. I identified the true identity of each value by which cumulative series it fits monotonically between clean neighbours.

1. **2026-08-30 is malformed and is EXCLUDED.** As ingested: confirmed = **39**, recovered = **6100**. A cumulative confirmed count cannot fall from 5945 to 39, and recovered cannot jump from 1327 to 6100. The only internally consistent reading is that **6100 is the cumulative *confirmed* count** (5945 at 08-28 → 6100 at 08-30 = +155 over 2 days = 77.5/day, plausible) and **39 is not a cumulative indicator at all** (it fits no series; most likely a daily-new count or an unrelated grid tile). Because that repair is an inference on the single most load-bearing column, **no rate in this forecast depends on 2026-08-30**; it is quoted only once, as a corroborating direction check (§4.1).
2. **2026-08-21 is mis-parsed and is now REPAIRED WITH CONFIRMATION.** As ingested: confirmed = 2606, recovered = 5458. Last week I inferred the true reading was confirmed = 5458, deaths = 2606. **This week's clean 08-22 row (confirmed 5514, deaths 2642, recovered 1200, isolation 808) confirms both legs**: 5375 → **5458** → 5514 and 2557 → **2606** → 2642 are each strictly monotone. The prior run's pre-registered repair has been validated by subsequent data.
3. **2026-08-23, 2026-08-27 and 2026-08-29 carry deaths + recovered, not confirmed.** 08-23 (2680, 1215): 2680 fits deaths (2642 → **2680** → 2715) and 1215 fits recovered (1200 → **1215** → 1245); confirmed is **missing**. 08-27 (2824, 1318): 2824 fits deaths (2786 → **2824** → 2862) and 1318 fits recovered (1293 → **1318** → 1327). 08-29 (2911, 1366): 2911 fits deaths (2862 → **2911**) and 1366 fits recovered (1327 → **1366**). None of these rows can supply a confirmed-case value.
4. **Older, still-uncorrected artefacts.** The **2026-08-06** row remains malformed (5 / 53 / 3 / 4 / 2 — a cumulative series cannot fall from 3973 to 5) and is still excluded, now for a fourth consecutive run. The deaths↔recovered mis-mapping on 08-12/13/14 and 08-18 is unchanged (true deaths = 2184 / 2214 / 2272 / 2476, each monotone between the clean neighbours 2128, 2325, 2420, 2516; the 634/749/777 values sit in the isolation-stock range).
5. **The anchor is set at 2026-08-28**, the last date with a complete four-column row that is *also* independently confirmed by the GitHub per-column `latest_date`/`latest_value` (§1.1). Every rate below uses clean, unambiguous endpoints wherever possible; where a repaired value is used it is marked `*` and a clean-endpoint alternative is given alongside.
6. **Clean confirmed-case endpoints available for rate work:** 4209 (08-08), 4381, 4449, 4566, 4665, 4727, 4843, 4945, 5021, 5105, 5208, 5290, 5375 (08-20), 5458* (08-21), 5514 (08-22), 5656 (08-24), 5713 (08-25), 5794 (08-26), **5945 (08-28)**. Missing on 08-23, 08-27, 08-29. Because the series is *cumulative*, missing intermediate days do **not** bias any window whose two endpoints are clean.

### 1.3 Geographic resolution

I grepped all of `data/` for `Rwanda|Kenya|South Sudan|Burundi|Tanzania|Zambia|Angola|Central African|Brazzaville|Soudan|Ouganda`: **zero matches in zero files**. `data/raw/` does not exist in the working tree (only referenced by metadata paths). There is still **no subnational DRC data and no third-country data of any kind** in this repository. Every statement below about *which* border is near active transmission is therefore either (a) inferred from the Uganda importation record, or (b) an explicitly labelled **structural prior (SP)**.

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

Weekday anchor without a clock: `numerical_data_uganda_metadata.json` states 2026-07-28 was a **Tuesday**, and `dashboard_updated_relative` = "Updated 35 days ago" against `dashboard_as_of_date` 2026-07-28 gives 2026-07-28 + 35 d = **2026-09-01**, independently confirming both `forecast_date` and its weekday (35 = 5 × 7, so also a Tuesday). The reporting week ends **Sunday** (consistent with all five prior runs; 2026-08-30 was the prior run's +1 Sunday). Sunday 2026-08-30 falls *before* `forecast_date`, so the next four week-endings on/after 2026-09-01 are:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-08-28) |
|---|---|---|---|
| +1 | 2026-09-06 | Sunday | 9 |
| +2 | 2026-09-13 | Sunday | 16 |
| +3 | 2026-09-20 | Sunday | 23 |
| +4 | 2026-09-27 | Sunday | 30 |

(2026-08-30 Sun ⇒ 2026-08-28 = Friday ⇒ 09-06 − 08-28 = 3 + 6 = 9 days.) Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-08-28

- Cumulative confirmed cases **5945**; confirmed deaths **2862**; recovered **1327**; suspected cases in isolation **896**. All four independently confirmed by the GitHub per-column metadata (§1.1).
- Crude CFR = 2862 / 5945 = **48.1 %** (47.6 % at the 08-20 anchor, 47.0 % at 08-15, 45.5 % at 08-08) — still creeping up.
- Suspected cases under investigation: last available **13 393 (2026-08-04)** — **stale by 24 days**. No value since (the 14 673 at 08-05 is a single-indicator gap fallback).

**Daily confirmed increments over the anchor fortnight** (clean endpoints only; `*` = §1.2.2 repaired, now confirmed):

| Date | Cum. confirmed | Δ | Δ/day |
|---|---|---|---|
| 08-20 | 5375 | — | — |
| 08-21* | 5458 | +83 | 83 |
| 08-22 | 5514 | +56 | 56 |
| 08-24 | 5656 | +142 (2 d) | 71.0 |
| 08-25 | 5713 | +57 | 57 |
| 08-26 | 5794 | +81 | 81 |
| 08-28 | 5945 | +151 (2 d) | 75.5 |

**Three consecutive non-overlapping 8-day blocks, all four endpoints fully clean and unambiguous:**

| Block | Δ confirmed | per day |
|---|---|---|
| 08-04 (3973) → 08-12 (4665) | +692 | 86.5 |
| 08-12 (4665) → 08-20 (5375) | +710 | **88.75** |
| 08-20 (5375) → **08-28 (5945)** | **+570** | **71.25** |

> **Key new fact — DRC's confirmed incidence has turned down.** Last run measured a plateau at 640–648 confirmed/week and set g = 1.01. The 8-day block ending at this anchor is **71.25/day = 498.75 per 7 days**, a **20 % fall** from the immediately preceding, equally clean 8-day block (88.75/day). Crucially this comparison uses **only unambiguous endpoints and only cumulative differences**, so the three missing confirmed values (08-23, 08-27, 08-29) cannot have depressed it.

**Robustness of the "decline" reading to how the windows are cut** (all computed by hand):

| Cut | Earlier rate | Later rate | Implied weekly ratio |
|---|---|---|---|
| Non-overlapping clean 8-day blocks: 08-12→08-20 (88.75/d) vs 08-20→08-28 (71.25/d) | 88.75 | 71.25 | 0.8028 per 8 d ⇒ 0.8028^(7/8) = **0.825** |
| Catch-up-free block pair: 08-09→08-14 (462/5 = 92.4/d, centre 08-11.5) vs 08-22→08-28 (431/6 = 71.8/d, centre 08-25) | 92.4 | 71.8 | 0.777 over 13.5 d ⇒ e^((7/13.5)·ln 0.777) = **0.877** |
| Sunday weeks: 640 (to 08-16) → 564 (to 08-23, 08-23 interpolated 5585 between 5514 and 5656) → 515 (to 08-30, using the §1.2.1 repair 6100) | — | — | 0.881 then 0.913; geometric mean = **0.897** |
| Overlapping 7-day windows ending at the two anchors: 08-13→08-20 (648) vs 08-21→08-28 (487) | 648 | 487 | 0.7515 over 8 d ⇒ **0.779** |

Reconciling: cut 4 compares against 648, the outbreak's record 7-day window (upward noise), and cut 3 depends on an interpolated 08-23 *and* on the uncertain 08-30 repair, so both are down-weighted. The arithmetic mean of the four cuts is (0.825 + 0.877 + 0.897 + 0.779)/4 = 3.378/4 = **0.845**. Adopted **g_cases = 0.85**.

**Deaths (7-day-equivalent rates; `*` = §1.2 repaired endpoint):**

| Window | Δ deaths | per day |
|---|---|---|
| 08-04 (1801) → 08-11 (2128) | +327 | 46.7 |
| 08-11 (2128) → 08-19 (2516) | +388 (8 d) | 48.5 |
| 08-15 (2325) → 08-22 (2642) | +317 | 45.3 |
| 08-19 (2516) → 08-26 (2786) | +270 | 38.6 |
| **08-20 (2557) → 08-28 (2862)** | **+305 (8 d)** | **38.1** |
| 08-22 (2642) → 08-28 (2862) | +220 (6 d) | 36.7 |

Every endpoint in the two boldest windows is clean. Ratios: 38.1 / 48.5 = 0.7856 over a 9-day centre gap ⇒ per week 0.829; 36.7 / 45.3 = 0.8102 over 6.5 d ⇒ 0.797; 38.1 / 46.7 = 0.8158 over 16.5 d ⇒ 0.917. Mean = **0.848**. Adopted **g_deaths = 0.85**. Deaths lag cases, so an *independent* death-column decline of the same magnitude is strong corroboration that the case decline is epidemiological, not a reporting artefact. (Last run measured deaths at 0.98; before that 1.164.)

**Isolation stock — still the one column pointing up, but far less steeply.** Mean over 08-15…08-20 (730, 782, 837, 737) = 3086/4 = **771.5** (centre ≈ 08-17.75); mean over 08-22…08-28 (808, 792, 770, 843, 896) = 4109/5 = **821.8** (centre ≈ 08-25). Ratio 821.8 / 771.5 = 1.0652 over a 7.25-day gap ⇒ per week **1.06**. (Last run measured 1.17 on this column; against the 08-08…08-11 mean of 646.3 the longer-baseline reading is 1.11.)

**Recovered** rising steadily: 1167 (08-20) → 1200 (08-22) → 1245 (08-24) → 1269 (08-25) → 1293 (08-26) → 1318* (08-27) → 1327 (08-28).

**Setting the hazard growth term g.** Same weights as the prior two runs (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2 — the weighting is a labelled **SP**, chosen for how directly each column proxies the export hazard):
0.5 × 0.85 + 0.3 × 0.85 + 0.2 × 1.06 = 0.4250 + 0.2550 + 0.2120 = **0.892**.
The two incidence-like flow columns alone give **0.85**.
I adopt **g = 0.88**, midway between the flow-only reading (0.85) and the three-column blend (0.892). Rationale for not going down to 0.85: the decline rests on a single 8-day block; the isolation stock is still rising 6 %/week; `under_investigation` has not been re-measured in 24 days, so the confirmed curve may be lab-capacity-censored on the downside; and 3 of the last 8 days carry no confirmed value at all. Rationale for not going above 0.90: two *independent* flow columns (cases and deaths, the latter lagging) both land at 0.85, and the decline survives every window cut in the table above. **This reverses last week's g = 1.01 on measured data.**

Corroborating direction check (not used in any rate, §1.2.1): the 08-30 repair 6100 implies 5945 → 6100 = +155 over 2 days = 77.5/day, i.e. the decline levelling out rather than deepening — consistent with g = 0.88 rather than 0.78.

### 4.2 Uganda (authoritative: Uganda MoH dashboard)

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21** (`+1` that day); daily series flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-08-28 − 2026-06-21 = **68 days** nominally case-free.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` **3525**.
- PoE activity measurable: `travellers_screened` **5465**; `inbound_travellers` 2105; `outbound_travellers` 1714.

**Nothing changed in Uganda's data this run.** All 15 snapshot fields are identical to last week's, including the revised `total_persons_tested = 3525`. So last week's genuine new negative (+1043 tests, 0 new cases) is *not* repeated — this week Uganda contributes **no new information at all**.

**And the as-of date is staler than ever.** `dashboard_as_of_date` remains 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 → 28 → 35 days** across five runs. The *case series* is verified only through 2026-07-28, i.e. **31 days before this anchor**; a new Ugandan importation after that date would be unobservable in this repository. Net: I do **not** tighten the Kenya/Tanzania Uganda-mediated discount further this week, because the underlying Ugandan observation is now a month old and did not refresh.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard is not tracking DRC's burden upward, and the evidence has strengthened again.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1048 (2026-06-21). DRC's cumulative count has since risen **5.67×** (1048 → 5945) with **zero** further importations recorded into Uganda, and no other neighbour appears anywhere in this repository. The single observed country-onset event sits at cumulative case ~13 of 5945 = the first **0.22 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.0022. **The intensity-proportional model demonstrably over-predicts**; the true relationship is saturating (index-cluster geography, PoE interdiction, and/or under-detection abroad). This is the standing basis for shading the level down (§5.2).
4. **Uganda's chains were closed and stayed closed** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up, 3525 tested with cumulative confirmed still 20) — but that observation is now 31 days old and did not refresh this week.
5. **DRC's epidemic has turned down from its record level.** Confirmed incidence fell from ~88.75/day to ~71.25/day across two adjacent clean 8-day blocks, and deaths fell from ~48.5/day to ~38.1/day over the same span. Both the *level* (still ~495–500 confirmed/week) and the *direction* (down) feed the hazard: the level keeps it non-trivial, the direction removes the upward compounding.

**Indirect (weak) evidence on the other 9 neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (SitRep n.108 of 2026-08-30 was ingested this run, and the 08-21 row's repair was validated). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-08-28 (anchor). Days: 17 (May) + 30 (Jun) + 31 (Jul) + 28 (Aug) = **106 days = 15.142857 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 × 15.142857 = **136.2857 country-weeks**.
- Naive average hazard = 1 / 136.2857 = **0.0073375 per country-week** (prior runs: 0.00972 → 0.009044 → 0.008363 → 0.0079365; the denominator grew 10.3 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-08-28 = 9 + 31 + 28 = 68 days = 9.714286 weeks × 9 neighbours = **87.4286 country-weeks with zero onsets**, spanning the outbreak's highest-incidence period.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 87.4286 = **0.005719/country-week**.
- Rule-of-three 95 % upper bound: 3 / 87.4286 = **0.034314/country-week**.
- Consistency of candidate means with the null, P(0 events) = exp(−87.4286 λ̄): at λ̄ = 0.0075889 (adopted) → exp(−0.663526) = **0.515** (very comfortable); at λ̄ = 0.0092511 (unshaded) → exp(−0.808808) = **0.445** (comfortable); at λ̄ = 0.030 → exp(−2.623) = **0.073** (unlikely).

### 5.2 Scaling to current epidemic intensity

Mean weekly confirmed incidence over the whole window = 5945 / 15.142857 = 5945 × 7 / 106 = 41615 / 106 = **392.59/week**.

Current weekly incidence, from three cuts at the anchor:
- 8-day clean-endpoint rate 08-20 → 08-28: 570 / 8 × 7 = **498.75**
- 6-day clean-endpoint rate 08-22 → 08-28: 431 / 6 × 7 = **502.83**
- exact 7-day window 08-21* → 08-28 (uses the validated repair): 5945 − 5458 = **487**

Adopted **495/week** (mid of the three). Ratio = 495 / 392.59 = **1.2608** (prior runs: 1.624 → 1.386 → 1.768 → 1.688).

Hazard ∝ incidence ⇒ current average neighbour hazard = 0.0073375 × 1.2608 = **0.0092511/country-week**. Σ over 9 neighbours = **0.0832601**.

I apply a **×0.82 shade** → **Σλ = 0.0683** (mean **0.0075889/country-week**), tightened marginally from last run's ×0.83.
- *Reasons to shade down (slightly harder than last week):* **10.3 further zero-onset country-weeks** (recent-window exposure 77.14 → 87.43); the timing argument now sits at **0.22 %** of integrated intensity (was 0.24 %); a **5.67×** rise in DRC's cumulative burden since the last importation has produced zero further country onsets.
- *Reasons the shade is not deeper:* confirmed incidence is still high in absolute terms (~495/week); the isolation stock is still rising (+6 %/week); `under_investigation` has not been re-measured in 24 days, so confirmed incidence may be lab-censored; and — new against last week — Uganda contributed **no fresh negative observation at all** this run, with its as-of date now **35 days** stale, so a post-2026-07-28 Ugandan or third-country event could be unobserved rather than absent. The shade is therefore moved only 0.01, not further; most of this week's level reduction comes from *measured* data, not from a bigger judgmental discount.

Per-neighbour λ (§5.3) rounded to 4 dp sum to **Σλ = 0.0683**, the value used in every aggregate below.

**Revision versus the prior run, itemised:**

| Component | 2026-08-25 run | This run | Why |
|---|---|---|---|
| Base-rate hazard | 1 / 126.0 = 0.0079365 | 1 / 136.2857 = **0.0073375** | +10.3 event-free country-weeks |
| Current / mean intensity ratio | 648 / 383.9 = 1.688 | 495 / 392.59 = **1.2608** | weekly incidence fell 648 → ~495 while the whole-window mean rose |
| Shade for countervailing evidence | ×0.83 | **×0.82** | 10.3 more zero-onset country-weeks; offset by Uganda contributing no new negative and being 35 d stale |
| **λ̄** | 0.011120 | **0.0075889** | net −31.7 % |
| **Σλ** | 0.1001 | **0.0683** | as above |
| Weekly hazard growth g | 1.01 (plateau) | **0.88** (decline) | cases 0.85, deaths 0.85, isolation stock 1.06 → blend 0.892, set to 0.88 |
| In-flight term at +1 | 0.32 | **0.29** | anchor→forecast gap narrowed 5 d → **4 d**; declining incidence means less in-flight mass; partly offset by Uganda 35 d stale and alert pool 24 d unmeasured |
| Horizon windows (days) | 10 / 17 / 24 / 31 | **9 / 16 / 23 / 30** | anchor moved forward 8 d to 2026-08-28 |
| **H₄** | 4.8476 | **3.5897** | g < 1 discounts the far horizons; windows 1 d shorter |
| Expected neighbour onsets over 4 weeks | 0.485 | **0.245** | H₄ · Σλ |

This is a **large single-week revision (−49 %)** and I flag it as such. It is driven by measured facts on the two independent flow columns (confirmed incidence −20 % block-on-block with fully clean endpoints; deaths −21 % over the same span), not by a change of judgment: the judgmental shade moved only 0.83 → 0.82. It is the reversal that last run pre-registered as its leading indicator #1 ("below ~560 confirmed/week would take g to ~0.90"): the realised 7-day-equivalent is ~495–499, below that trigger, and g went to 0.88.

### 5.3 Per-neighbour weekly hazards λ

The *level* (Σλ = 0.0683) is evidence-calibrated above. The *relative ordering* rests on (a) the evidence-based inference that active transmission has been close enough to DRC's **eastern** border to export 15 cases into Uganda, so other eastern-flank neighbours inherit elevated proximity risk; and (b) **structural priors (SP)** on crossing volumes, border porosity, corridor type and neighbour response capacity. **No new in-repo evidence re-ranks any neighbour this week** (the geography grep is still empty, §1.3), so the prior run's shares are retained exactly and rescaled by 0.0683 / 0.1001 = **0.682318**.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.0162 | E: shares DRC's eastern border — the same flank that exported 15 cases to Uganda; days-since-last-known-export from that flank = 68 (Uganda's 2026-06-21). **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa; dense peri-urban populations both sides. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.0126 | E: borders *both* source countries (DRC's north-east and Uganda). **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.0111 | E: eastern-flank neighbour (South Kivu side). **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.0074 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank the Uganda importations implicate. |
| **Central African Republic** | 0.0058 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). Remote from the eastern flank. |
| **Tanzania** | 0.0047 | E: borders both source countries; the Uganda-mediated route now has 68 case-free days behind it (§4.2), though that observation is 31 d old. **SP:** the DRC frontier is Lake Tanganyika (boat traffic, Kigoma) — a lower-volume, slower corridor than a road border. |
| **Kenya** | 0.0042 | E: no DRC land border; adjacency is via Uganda, whose chains are extinguished (0 active contacts, 0 admissions) — this caps Kenya's land-route hazard, but a 35-day-stale as-of date prevents cutting further. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab capacity means an importation would be detected. |
| **Zambia** | 0.0037 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul, and far from the eastern flank; decent surveillance. |
| **Angola** | 0.0026 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.0683** | mean **0.0075889**/country-week, matching §5.2 |

### 5.4 Cumulative hazard multiplier by horizon

The horizon windows are 9 / 16 / 23 / 30 days from the anchor (= 1.285714 / 2.285714 / 3.285714 / 4.285714 weeks) and the hazard declines at g = 0.88/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1) / ln g`, with ln 0.88 = −(0.12 + 0.0072 + 0.000576 + 0.00005184 + 0.00000498 + 0.0000005) = **−0.1278333**.

- t₁ = 1.285714: exponent −0.1643571 → g^t = 0.8484391 → A₁ = 0.1515609 / 0.1278333 = **1.1856**
- t₂ = 2.285714: exponent −0.2921904 → g^t = 0.7466263 → A₂ = 0.2533737 / 0.1278333 = **1.9821**
- t₃ = 3.285714: exponent −0.4200237 → g^t = 0.6570314 → A₃ = 0.3429686 / 0.1278333 = **2.6829**
- t₄ = 4.285714: exponent −0.5478570 → g^t = 0.5781876 → A₄ = 0.4218124 / 0.1278333 = **3.2997**

Plus a one-off **in-flight term of 0.29** — the probability mass from an importation that has already crossed before `forecast_date` and surfaces inside the horizon: up-to-21-day incubation, a **4-day** anchor→forecast gap (2026-08-28 → 2026-09-01, narrower than last run's 5 days), the DRC alert pool unmeasured since 2026-08-04 (24 d), and Uganda's as-of date 35 days stale. Lowered from 0.32 because the gap narrowed *and* the incidence feeding it is now falling; not lowered further because the two staleness arguments both worsened.

- H₁ = 0.29 + 1.1856 = **1.4756**
- H₂ = 0.29 + 1.9821 = **2.2721**
- H₃ = 0.29 + 2.6829 = **2.9729**
- H₄ = 0.29 + 3.2997 = **3.5897**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24.

Worked example, **Rwanda +4**: x = 3.5897 × 0.0162 = 0.05815314; p = 0.05815314 − 0.00169089 + 0.00003278 − 0.00000048 = **0.05649455 → 0.06**.
Worked example, **South Sudan +4**: x = 3.5897 × 0.0126 = 0.04523022; p = 0.04523022 − 0.00102289 + 0.00001542 − 0.00000017 = **0.04422258 → 0.04**.
Worked example, **Angola +1**: x = 1.4756 × 0.0026 = 0.00383656; p = 0.00383656 − 0.00000736 + 0.00000001 = **0.00382921 → 0.01 (floor, see below)**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.0162 | 0.02362→**0.02** | 0.03614→**0.04** | 0.04702→**0.05** | 0.05649→**0.06** |
| South Sudan | 0.0126 | 0.01842→**0.02** | 0.02822→**0.03** | 0.03677→**0.04** | 0.04422→**0.04** |
| Burundi | 0.0111 | 0.01625→**0.02** | 0.02490→**0.02** | 0.03246→**0.03** | 0.03906→**0.04** |
| Republic of the Congo | 0.0074 | 0.01086→**0.01** | 0.01667→**0.02** | 0.02176→**0.02** | 0.02621→**0.03** |
| Central African Republic | 0.0058 | 0.00852→**0.01** | 0.01309→**0.01** | 0.01710→**0.02** | 0.02061→**0.02** |
| Tanzania | 0.0047 | 0.00691→**0.01** | 0.01062→**0.01** | 0.01388→**0.01** | 0.01673→**0.02** |
| Kenya | 0.0042 | 0.00618→**0.01** | 0.00950→**0.01** | 0.01241→**0.01** | 0.01496→**0.01** |
| Zambia | 0.0037 | 0.00544→**0.01** | 0.00837→**0.01** | 0.01094→**0.01** | 0.01319→**0.01** |
| Angola | 0.0026 | 0.00383→**0.01*** | 0.00589→**0.01*** | 0.00770→**0.01*** | 0.00929→**0.01*** |

`*` = **0.01 reporting floor applied** in place of a 2-dp round to 0.00, per the instruction to avoid degenerate values. Affected `imported_case` cells: Angola at all four horizons, Zambia/Kenya/Tanzania/CAR/RoC at the earliest horizons where the unrounded value is < 0.005. The unrounded ordering is strict everywhere and is the basis for all aggregates.

Implied expected number of neighbour onsets over the four weeks = H₄ · Σλ = 3.5897 × 0.0683 = **0.245** ("about a quarter of a neighbour onset expected"), versus 0.485 (08-25), 0.586 (08-18), 0.417 (08-11), 0.60 (08-04) and 1.01 (07-28).

## 6. Local transmission

**Conditional q = P(≥1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, has been flat at 20 cases since 2026-06-21, and has processed 3525 persons tested without a further case. The point estimate is unchanged and Uganda contributed no new data this run, so the prior run's q vector is retained (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| Rwanda, Kenya | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k — this run I derive it rather than assert it.** Local transmission by +k requires an importation *plus* a delay D = one serial interval + the second-generation case's incubation and laboratory confirmation. I assume (**SP**, no in-repo data exists to calibrate D) a CDF F_D(0) = 0, F_D(1 wk) = 0.20, F_D(2 wk) = 0.55, F_D(3 wk) = 0.80, F_D(4 wk) = 0.92, F_D(5 wk) = 0.96, linearly interpolated. Then

`f_k = [ A_k · ∫₀^{t_k} g^s F_D(t_k − s) ds / ∫₀^{t_k} g^s ds  +  0.29 · F_D(t_k + 0.5) ] / H_k`

(the second term is the in-flight mass, whose importations are taken to have occurred ~0.5 wk before the anchor→forecast window). Evaluating the integral by midpoint rule on 2/3/4/5 sub-intervals:

| k | hazard-part ratio | in-flight F_D(t_k+0.5) | f_k |
|---|---|---|---|
| +1 | 0.1311 | 0.475 | (1.1856×0.1311 + 0.29×0.475)/1.4756 = 0.29318/1.4756 = **0.199 → 0.20** |
| +2 | 0.2953 | 0.7464 | (1.9821×0.2953 + 0.29×0.7464)/2.2721 = 0.80170/2.2721 = **0.353 → 0.35** |
| +3 | 0.4410 | 0.8943 | (2.6829×0.4410 + 0.29×0.8943)/2.9729 = 1.44262/2.9729 = **0.485 → 0.49** |
| +4 | 0.5810 | 0.9514 | (3.2997×0.5810 + 0.29×0.9514)/3.5897 = 2.19312/3.5897 = **0.611 → 0.61** |

This vector (0.20 / 0.35 / 0.49 / 0.61) is **lower than the prior run's asserted 0.34 / 0.53 / 0.67 / 0.77**. The difference is entirely the F_D assumption, which the prior run never made explicit; I prefer the derived version because it is auditable and because the declining hazard (g = 0.88) front-loads importations, which the derivation captures correctly. Sensitivity: substituting the prior's f vector raises every `local_transmission` value by ~25–70 % in the unrounded values, and changes exactly **one** reported 2-dp cell (South Sudan +4 would print 0.02 instead of 0.01). The forecast is therefore insensitive to this choice at the reported resolution.

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.61 = **0.2745 < 1** guarantees p_local ≤ p_imported at every cell.

Worked example, **South Sudan +4**: 0.04422258 × 0.45 × 0.61 = 0.04422258 × 0.2745 = **0.01213910 → 0.01**.
Worked example, **Rwanda +4**: 0.05649455 × 0.26 × 0.61 = 0.05649455 × 0.1586 = **0.00896004 → 0.01**.
Worked example, **Angola +1**: 0.00382921 × 0.38 × 0.20 = 0.00382921 × 0.076 = **0.00029102 → 0.01** (floor).

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.00166 | 0.00445 | 0.00811 | **0.01214** |
| Burundi | 0.42 | 0.00136 | 0.00366 | 0.00668 | **0.01001** |
| Rwanda | 0.26 | 0.00123 | 0.00329 | 0.00599 | **0.00896** |
| Republic of the Congo | 0.38 | 0.00083 | 0.00222 | 0.00405 | **0.00608** |
| Central African Republic | 0.45 | 0.00077 | 0.00206 | 0.00377 | **0.00566** |
| Tanzania | 0.35 | 0.00048 | 0.00130 | 0.00238 | **0.00357** |
| Zambia | 0.35 | 0.00038 | 0.00103 | 0.00188 | **0.00282** |
| Kenya | 0.26 | 0.00032 | 0.00086 | 0.00158 | **0.00237** |
| Angola | 0.38 | 0.00029 | 0.00078 | 0.00143 | **0.00215** |

**Rounding-floor disclosure — important.** The genuine `local_transmission` values span 0.00029–0.01214. At 2 dp, **all 36 neighbour cells round to 0.00**, so **all 36 are reported at the 0.01 floor** per the instruction to avoid degenerate 0.00 values. The reported `local_transmission` block is therefore completely flat and carries **no** information beyond "below 0.015"; the real, strictly ordered values are the table above, and `ANY_NEIGHBOUR` is computed from those unrounded values so the floor does not propagate into the aggregate. This is a resolution artefact of a 2-dp format applied to genuinely rare events at a declining hazard, not a claim that the nine neighbours are equally at risk. The same floor, less severely, affects the smallest `imported_case` cells (§5.4).

## 7. ANY_NEIGHBOUR aggregate

**Stated assumption:** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and then rounded. This is an approximation: the true risks are **positively correlated**, since they share one driver (DRC's epidemic intensity and its geography), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ), Σλ = 0.0683.

- +1: 1.4756 × 0.0683 = 0.10078348; e^−x = 1 − 0.10078348 + 0.00507866 − 0.00017060 + 0.00000430 − 0.00000009 = 0.90412879 → ANY = 0.09587121 → **0.10**
- +2: 2.2721 × 0.0683 = 0.15518443; e^−x = 1 − 0.15518443 + 0.01204110 − 0.00062282 + 0.00002416 − 0.00000075 = 0.85625726 → ANY = 0.14374274 → **0.14**
- +3: 2.9729 × 0.0683 = 0.20304907; e^−x = e^−0.2 × e^−0.00304907 = 0.81873075 × 0.99695558 = 0.81623814 → ANY = 0.18376186 → **0.18**
- +4: 3.5897 × 0.0683 = 0.24517651; e^−x = e^−0.25 × e^0.00482349 = 0.77880078 × 1.00483512 = 0.78256639 → ANY = 0.21743361 → **0.22**

Bounds check against the **reported (rounded/floored)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.02 | 0.10 | 0.12 | OK |
| +2 | 0.04 | 0.14 | 0.16 | OK |
| +3 | 0.05 | 0.18 | 0.20 | OK |
| +4 | 0.06 | 0.22 | 0.24 | OK |

Against unrounded values at +4: Σ = 0.24077607 ≥ ANY 0.21743361 ≥ max 0.05649455. OK.

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.00732038, Σp²/2 = 0.00000398 → ln∏ = −0.00732436 → ∏ = 0.99270246 → ANY = 0.00729754 → **0.01**
- +2: Σp = 0.01964851, Σp²/2 = 0.00002863 → ln∏ = −0.01967714 → ∏ = 0.98051518 → ANY = 0.01948482 → **0.02**
- +3: Σp = 0.03586885, Σp²/2 = 0.00009530, Σp³/3 = 0.00000025 → ln∏ = −0.03596440 → ∏ = 0.96467464 → ANY = 0.03532536 → **0.04**
- +4: Σp = 0.05375482, Σp²/2 = 0.00021384, Σp³/3 = 0.00000134 → ln∏ = −0.05397000 → ∏ = 0.94746053 → ANY = 0.05253947 → **0.05**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.01 | 0.09 | OK |
| +2 | 0.01 | 0.02 | 0.09 | OK |
| +3 | 0.01 | 0.04 | 0.09 | OK |
| +4 | 0.01 | 0.05 | 0.09 | OK |

Against unrounded values at +4: Σ = 0.05375482 ≥ ANY 0.05253947 ≥ max 0.01213910. OK.

ANY(local) ≤ ANY(imported) at every horizon: 0.01 ≤ 0.10; 0.02 ≤ 0.14; 0.04 ≤ 0.18; 0.05 ≤ 0.22. OK.

Note that the `ANY_NEIGHBOUR` rows are the only place in this forecast where the differentiation between neighbours actually survives rounding — the aggregate is built from the unrounded per-neighbour hazards and is the most informative number in the CSV.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, 8-day clean-endpoint blocks). The drop from 88.75/day to 71.25/day is the single fact that drove this run's halving. A clean block ending ~2026-09-05 above ~85/day (≈595/week) would restore g ≈ 1.00 and push the +4 `ANY_NEIGHBOUR` imported figure back toward ~0.30; below ~58/day (≈405/week) would take g to ~0.78 and the +4 aggregate toward ~0.17.
2. **Repair of the 2026-08-30 row (39 / 6100).** §1.2.1 infers 6100 is the cumulative confirmed count. Confirmation would put the week to 2026-08-30 at ~515 confirmed and settle whether the decline is levelling (g ≈ 0.88, as adopted) or steepening (g ≈ 0.80).
3. **Whether the confirmed column reappears on the odd-numbered SitRep days.** 08-23, 08-27 and 08-29 all carry deaths + recovered only (§1.2.3). Three missing confirmed values in eight days is the worst coverage of the outbreak and is why the incidence estimate needed three separate cuts.
4. **`national_suspected_cases_under_investigation`** — frozen at **13 393 (2026-08-04)** for 24 days. Its resumption is the key test of whether the confirmed decline is real or lab-capacity-censored. A large jump alongside a falling confirmed curve would mean the export hazard is being *under*-measured and would argue for pushing g back above 0.95.
5. **`national_suspected_cases_in_isolation`** (896 at the anchor, an outbreak record; run 808 / 792 / 770 / 843 / 896). Still the only column pointing up (+6 %/week), and it accelerated at the very end of the window. If it keeps climbing while confirmations fall, the decline is a detection ceiling, not an epidemiological turn.
6. **Deaths per day** (38.1/day over 08-20 → 08-28, down from 48.5). Because deaths lag cases, a *further* fall here in the next week is the strongest available confirmation that the case decline is genuine; a rebound would be the earliest sign it was not.
7. **Uganda's `dashboard_as_of_date` actually advancing past 2026-07-28.** Stuck for five runs while `dashboard_updated_relative` slid 7 → 10 → 21 → 28 → **35** days. Until it moves, the 68-day case-free run is only verified to 2026-07-28, and this is now the largest single source of "absence of evidence" in the forecast.
8. **Uganda's `total_persons_tested` resuming its rise with cumulative confirmed still 20.** It did not move this week (3525 both runs). Each further increment would be a dated negative observation justifying a tighter shade; conversely the flat line at 20 cases breaking, or `active_contacts_under_follow_up` returning above 0, would reopen the eastern export corridor and restore Kenya's and Tanzania's Uganda-mediated hazard.
9. **A new `data/processed/<country>/` folder appearing in the pipeline** — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
10. **Publication of DRC subnational (provincial / health-zone) data.** Still the single highest-value missing input; it would convert most of §5.3's ordering from structural prior into evidence.

## 9. Key uncertainties

1. **No subnational DRC data exists in this repository.** The entire cross-neighbour *ordering* — which is what separates Rwanda's 0.06 from Angola's 0.01 at +4 — rests on the Uganda-importation inference (eastern flank implicated) plus **structural priors** on crossing volumes and porosity. If DRC's active transmission is in fact concentrated in the west (Kinshasa / Kongo Central) or north, Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/Burundi over-forecast. This remains the dominant uncertainty.
2. **This is a −49 % single-week revision, and week-to-week volatility in the level is the second-largest uncertainty.** Expected onsets have gone 1.01 → 0.60 → 0.417 → 0.586 → 0.485 → 0.245 across six runs, driven each time by the same fragile quantity — the weekly confirmed increment — measured across a series with a documented hole (08-05…08-07), a recurrent deaths↔recovered mis-map, a confirmed-column mis-parse (08-21, now validated), and three missing confirmed values in the anchor week. These probabilities should be read as an order of magnitude, not a fine calibration.
3. **The decline rests on one clean 8-day block.** 08-20 → 08-28 at 71.25/day follows 08-12 → 08-20 at 88.75/day and 08-04 → 08-12 at 86.5/day. One block is a thin basis for a trend; this is why g was shrunk from the measured 0.85 to 0.88 rather than taken at face value. If the next block returns to ~87/day, this run will look like an over-reaction.
4. **The 2026-08-30 repair (6100) is an inference and is deliberately excluded from every rate** (§1.2.1). If 6100 is not the confirmed count, the one corroborating "decline is levelling" data point disappears.
5. **The isolation stock (+6 %/week, and at an outbreak record 896) contradicts the two flow columns.** It carries 20 % weight in g; a reader who trusts it more should push g toward 0.95–1.00 and raise the +4 `ANY_NEIGHBOUR` imported figure toward 0.24–0.26. It is the main upside risk to this forecast.
6. **Uganda contributed no new information at all this run and its as-of date is 35 days stale.** A post-2026-07-28 Ugandan importation, or any third-country event, would be unobservable here. This cuts *against* the ×0.82 shade and is why the shade moved only 0.01.
7. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. Both directions are folded into a single λ, conflating two distinct processes.
8. **q = 0.333 rests on one country and 15 importations**, all from before 2026-06-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
9. **The delay distribution F_D behind the new f vector is entirely a structural prior**, as is the 0.5 / 0.3 / 0.2 column weighting behind g and the 0.29 in-flight term. Together these move H₄ by roughly ±10 % and f₄ by roughly ±0.15.
10. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
11. **No WHO regional risk assessment, IHR/PoE policy document, vaccine-deployment record, or mobility/displacement dataset is in this repository.** The only *evidence* proxy for PoE intensity and preparedness is Uganda's screening and testing counters (5465 screened; 2105 inbound / 1714 outbound; 3525 tested); all further preparedness differentiation is a **structural prior**.
12. **The 0.01 reporting floor now swallows the entire `local_transmission` block** (all 36 neighbour cells) and several of the smallest `imported_case` cells (§5.4, §6). At this hazard level the 2-dp format cannot represent the differentiation that the model actually produces; the unrounded tables in §5.4 and §6 are the substantive output.
13. **Anchor mismatch between source countries.** The single `anchor_date` 2026-08-28 is DRC's; Uganda's case series is verified only to 2026-07-28, i.e. 31 days older.
14. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and so pulls the base rate down slightly.

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 2 dp, none 0.00 or 1.00 (range 0.01–0.22). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (equality only where both sit at the 0.01 floor; strict in the unrounded values everywhere, since max q·f = 0.2745 < 1). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables), checked against rounded and, at +4, unrounded values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC;Uganda` on every row; `anchor_date` = 2026-08-28 on every row; `days_from_anchor` = 9/16/23/30 matching +1/+2/+3/+4 (horizon_dates 2026-09-06 / 09-13 / 09-20 / 09-27, all Sundays on/after `forecast_date` 2026-09-01). OK
- **DRC and Uganda never appear as `neighbour_country`.** OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP / structural prior**. OK
- Parsing artefacts at the tail handled per §1.2: **2026-08-30 excluded** (39 / 6100 malformed); 08-23 / 08-27 / 08-29 read as deaths + recovered with confirmed **missing**; 08-21 repair from the prior run **validated** by the clean 08-22 row; 2026-08-06 still excluded; 08-12/13/14/18 deaths↔recovered mis-mapping isolated so no rate depends on it. Matching-date agreement between the GitHub per-column series and the combined CSV verified at 2026-08-28 on all four backbone columns. OK
- No `forecasts/spread/2026-09-01.csv` existed before this run, so no `_v2` suffix was needed. OK
