# Cross-border spillover forecast — BDBV 2026 outbreak (DRC + Uganda)

- **forecast_date:** 2026-08-04 (Tuesday; supplied by run context — no clock available)
- **anchor_date:** 2026-08-02 (latest reliable affected-country data point; DRC INSP SitRep n.80)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-08-04.csv` (80 data rows + header; no `_v2` needed — no file existed for this date)
- **Prior companion:** `reasoning/2026-07-28_spread-forecast.md` — used as a **prior only**. Its structure is reused where it was evidence-anchored; its *level* is materially revised downward, and the reason for the revision is documented in §5. Not copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases/deaths/recovered, suspected cases, suspected in isolation, suspected under investigation; daily, 2026-05-14 → **2026-08-02** (73 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via `INRB-UMIE/BDBV2026-Data`); `insp_fallback.date` = **2026-08-02**, SitRep **n.80** (`https://insp.cd/sitrep-n080-mve-b_02-08-2026/`), values 3802 / 1707 / 727 / 275 / 707 / 14466; GitHub series `latest_date` 2026-08-01 (3748 / 1657) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28**; last new case **2026-06-21** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21 and 2026-07-28): imported vs local split, contacts, alerts, admissions, traveller-screening volumes |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "Updated 7 days ago", `case_series_end` 2026-07-28, latest cumulative confirmed 20 |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log — evidence the INSP ingestion pipeline is live and the series is actively revised/harmonised |
| `reasoning/2026-07-28_spread-forecast.md` | Prior companion: previous λ vector, q vector, lag-attenuation vector, and the previous level calibration (λ̄ = 0.021/country-week, H₄ = 5.34) |
| `reasoning/2026-07-28_underreporting.md` | In-repo derived (not data): DRC case reporting rate r_c ≈ 0.50, death reporting r_d ≈ 0.75; Uganda r_c ≈ 0.85 — used only as a *direction* check in §5.2, not as a multiplier |
| `README.md` | Repository scope (no internet, no code execution) |

**Authority / source-agreement check.** Both DRC series (the combined CSV and the SitRep-scraped values in the metadata) are INSP / national MoH and agree exactly on every matching date (2026-08-01 = 3748 / 1657 / 708 / 227 / 690 / 13988; 2026-08-02 = 3802 / 1707 / 727 / 275 / 707 / 14466). Uganda has one source, the MoH dashboard. **No aggregator-vs-MoH conflict exists to reconcile.**

**Geographic resolution.** I searched `data/**/*` with `Glob` and grepped for `Rwanda|Kenya|South Sudan|Burundi|Tanzania|Zambia|Angola|Central African`: **zero matches anywhere in `data/`**. `data/raw/` does not exist in the working tree. There is still **no subnational DRC data and no third-country data of any kind** in this repository. Every statement below about *which* border is near active transmission is therefore either (a) inferred from the Uganda importation record, or (b) an explicitly labelled **structural prior (SP)**.

**No WHO risk assessment, IHR/PoE policy document, vaccination record, or mobility/displacement dataset exists in-repo.** Where the task asks me to weigh "WHO's overall regional risk level" and "PoE/border controls and preparedness", the only *evidence* available is Uganda's traveller-screening counters; all further differentiation is **SP**.

## 2. Neighbour set (Step 2)

DRC land neighbours: Republic of the Congo, Central African Republic, South Sudan, Uganda, Rwanda, Burundi, Tanzania, Zambia, Angola.
Uganda land neighbours: DRC, South Sudan, Kenya, Tanzania, Rwanda.
Union minus the affected set {DRC, Uganda} = **9 forecast targets**:

**Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya.**

**Exclusions:**
- **DRC, Uganda** — source (affected) countries, not forecast targets. Uganda is a land neighbour of DRC but is itself affected, so it never appears as `neighbour_country`.
- **Non-adjacent countries with only isolated imported / medevac cases** (e.g. France, Germany) — excluded by rule. There is in any case no in-repo evidence of any such case.
- Maritime-only / non-land-adjacent states — excluded.

The affected set is unchanged from the prior run (no new `data/processed/<country>/` folder appeared; DRC and Uganda remain the only two countries in the pipeline), so the neighbour set is unchanged. Border adjacency is static geography used **only** to enumerate the target set, as permitted.

## 3. Horizons

Weekday check without a clock: `numerical_data_uganda_metadata.json` labels 2026-07-28 "Tuesday, 28 July 2026"; `forecast_date` 2026-08-04 = 2026-07-28 + 7 → **Tuesday**. Hence Sundays are 2026-08-02, 08-09, 08-16, 08-23, 08-30. This outbreak's reporting week therefore ends **Sunday**, and the anchor 2026-08-02 is itself a Sunday week-ending (a clean +0 reference). The Sunday 2026-08-02 precedes `forecast_date`, so the next four week-endings on/after 2026-08-04 are:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-08-02) |
|---|---|---|---|
| +1 | 2026-08-09 | Sunday | 7 |
| +2 | 2026-08-16 | Sunday | 14 |
| +3 | 2026-08-23 | Sunday | 21 |
| +4 | 2026-08-30 | Sunday | 28 |

Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-08-02

- Cumulative confirmed cases **3802**; confirmed deaths **1707**; recovered **727**. Crude CFR = 1707 / 3802 = **44.9 %**.
- Suspected cases under investigation **14 466** (12 010 on 2026-07-25; 13 882 on 2026-07-27; 13 988 on 2026-08-01).
- Suspected cases in isolation **707** (773 on 2026-07-25) — flat to slightly down.

**Sunday-to-Sunday confirmed-case increments, read directly off the daily series:**

| Week ending (Sunday) | Cumulative | Weekly increment | per day |
|---|---|---|---|
| 2026-06-21 | 1048 | — | — |
| 2026-07-05 | 1624 | +576 over 14 d | 41.1 |
| 2026-07-12 | 1963 | +339 | 48.4 |
| 2026-07-19 | 2423 | +460 | 65.7 |
| 2026-07-26 | 3262 | +839 (batch-inflated) | 119.9 |
| **2026-08-02** | **3802** | **+540** | **77.1** |

**Batch correction.** 2026-07-21 → 2026-07-22 jumped +369 confirmed and +236 deaths in one day; flanking clean days (07-18…07-25 excluding 07-22) averaged ~81 cases/day and ~39 deaths/day, so the batch excess was ≈ 369 − 81 = **288 cases** and 236 − 39 = **197 deaths** of retrospective material. De-batching the week ending 2026-07-26: 839 − 288 = **≈551 confirmed**, i.e. ~78.7/day.

> **Key new fact: DRC's confirmed incidence has plateaued.** De-batched week to 2026-07-26 ≈ **551**; measured week to 2026-08-02 = **540**. Ratio **540 / 551 = 0.98/week** — the first non-accelerating week of this outbreak. The four-week trajectory 41.1 → 48.4 → 65.7 → 78.7 → 77.1 cases/day gives an average of (77.1 / 41.1)^(1/4) = 1.876^0.25 = **1.17×/week**, but all of that growth is in the first three of the four weeks.

**Independent confirmation from a second column (deaths).** Weekly new confirmed deaths: 07-05→07-12 = 719 − 521 = **+198**; →07-19 = 967 − 719 = **+248**; →07-26 = 1437 − 967 = +470, de-batched 470 − 197 = **≈273**; →08-02 = 1707 − 1437 = **+270**. Deaths plateau identically (273 → 270, ratio 0.99). Two independent columns agreeing removes the main fragility flagged in the prior run (which had to rely on three clean days).

**Countervailing signal — the alert footprint is still widening.** `national_suspected_cases_under_investigation` 12 010 (07-25) → 14 466 (08-02) = **×1.205 in 8 days ≈ 1.17/week**; from 8382 on 07-13 that is ×1.726 in 20 days (≈1.20/week). Confirmations flat while alerts grow 17 %/week is consistent with either (i) a lab/investigation bottleneck (so true incidence is *not* flat and the plateau is a ceiling artefact) or (ii) a genuinely broader, more sensitive alert net reaching new territory. Either reading argues against reducing the export hazard as far as the flat confirmations alone would suggest. This is the main reason the downward revision in §5.2 is shaded only 9 %, not more.

### 4.2 Uganda (authoritative: Uganda MoH dashboard)

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21**; the daily series is flat at 20 for the 37 rows through 2026-07-28. Anchor 2026-08-02 − 2026-06-21 = **42 days** (6 weeks) with no new Ugandan case.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` = 821 of `contacts_listed_all_time` = 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` 2482.
- Border/PoE activity measurable: `travellers_screened` **5465**; `inbound_travellers` 2105; `outbound_travellers` 1714.

**Staleness caveat (important, and new this run).** The 2026-07-28 snapshot row is **byte-identical** to the 2026-07-21 row on all 15 fields — including counters that can only be monotone if the dashboard is live (`total_persons_tested` 2482, `travellers_screened` 5465, `total_alerts` 604, `contacts_listed_all_time` 831). Combined with `dashboard_updated_relative` = "Updated 7 days ago", the most likely reading is that the dashboard **re-published the 2026-07-21 figures under a 2026-07-28 banner** rather than refreshing them. I therefore treat Uganda's last *verified* evidence date as **2026-07-21** (14 days before `forecast_date`), and the "zero new Ugandan cases through 07-28" signal as weaker than a live series would be. Consequence: I credit the zero-importation run only partially (§5.2).

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the single hardest fact.** 15 laboratory-confirmed importations into one land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **But the export hazard is not tracking DRC's burden upward.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1048 (2026-06-21). Since then DRC's cumulative count has more than tripled (1048 → 3802) and **zero** further importations have been recorded into Uganda, and no other neighbour has appeared anywhere in this repository. Formally: the single observed country-onset event sits at cumulative case 13 of 3802, i.e. in the first **0.34 %** of the outbreak's integrated intensity. Under a strict hazard ∝ incidence model, the probability of the one observed event landing that early is ~0.003. **The intensity-proportional model is therefore over-predicting**; the true relationship is saturating (index-cluster geography, and/or PoE interdiction, and/or under-detection in neighbours). This is the quantitative basis for the downward revision in §5.2.
4. **Uganda's chains are closed at the anchor** (0 active contacts, 0 admissions, 42 days since last case, 98.8 % of contacts through 21-day follow-up). This continues to suppress Uganda-mediated hazard for Kenya and (partly) Tanzania.

**Indirect (weak) evidence on the other 9 neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (SitRep n.80 of 2026-08-02 ingested). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

Country-onset events among DRC/Uganda's land neighbours since outbreak start:

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-08-02 (anchor) = **80 days = 11.43 weeks**.
- Candidate neighbours of DRC at outbreak start: 9 (including Uganda, which was then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 × 11.43 = **102.9 country-weeks**.
- Naive average hazard = 1 / 102.9 = **0.00972 per country-week** (last run: 1 / 93 = 0.0108 — the denominator grew by 9.9 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-08-02 = **6 weeks** × 9 neighbours = **54 country-weeks with zero onsets**, spanning the outbreak's highest-incidence period.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 54 = **0.0093/country-week**.
- Rule-of-three 95 % upper bound: 3 / 54 = **0.056/country-week**.
- Consistency of candidate means with the null: P(0 events) = exp(−54 λ̄). At λ̄ = 0.0144 → exp(−0.778) = **0.46** (comfortable). At λ̄ = 0.021 (last run's level) → exp(−1.134) = **0.32** (tolerable but strained). At λ̄ = 0.040 → exp(−2.16) = **0.12** (unlikely).

### 5.2 Scaling to current epidemic intensity, and the downward revision

Mean weekly confirmed incidence over the whole window = 3802 / 11.43 = **332.6/week**. Current measured weekly incidence (week to 2026-08-02) = **540/week**. Ratio = 540 / 332.6 = **1.624**.

Hazard ∝ incidence ⇒ current average neighbour hazard = 0.00972 × 1.624 = **0.01578/country-week**. Σ over 9 neighbours = **0.1422**.

I adopt **Σλ = 0.130** (mean **0.01444/country-week**), i.e. a modest **9 % downward shade** (0.130 / 0.1422 = 0.914) of the intensity-scaled figure. Rationale for shading *down* at all: the timing argument in §4.3.3 (the model over-predicts), the six additional zero-onset country-weeks, functioning PoE screening at scale (5465 travellers screened) and functioning alert verification (594 / 604). Rationale for shading *only* 9 % rather than more: the alert footprint is still growing 17 %/week (§4.1), Uganda's snapshot may be stale (§4.2), and the in-repo underreporting nowcast puts DRC case reporting at r_c ≈ 0.50 — so true current incidence may be ~1080/week rather than 540. (That factor largely cancels in the *ratio* 540 / 332.6 since it applies to both numerator and denominator, which is why it is used as a direction check only, not a multiplier.)

**Revision versus the prior run, itemised** (the prior is a prior, and this is where it moves):

| Component | 2026-07-28 run | This run | Why |
|---|---|---|---|
| Base-rate hazard | 1 / 93 = 0.0108 | 1 / 102.9 = **0.00972** | +9.9 event-free country-weeks |
| Current / mean intensity ratio | 685 / 311 = 2.20 | 540 / 332.6 = **1.624** | prior used a 3-clean-day estimate of 98/day → 685/wk; the *full measured* week is 540, so 685 was a ~25 % overshoot |
| Shade for countervailing evidence | ×0.875 | **×0.914** | shaded *less* this run, because the still-growing alert footprint and Uganda's stale snapshot argue against a deep cut |
| **λ̄** | 0.021 | **0.0144** | net −31 % |
| Weekly hazard growth g | 1.15 | **1.05** | incidence plateau confirmed on two independent columns |
| In-flight term at +1 | 0.35 λ | **0.30 λ** | fresher anchor (2 days vs 3 to forecast_date) and the accumulating null make a large undetected in-flight stock less likely |
| **H₄** | 5.34 | **4.610** | consequence of g |

This is a real update on measured facts (an incidence plateau on two columns, a corrected incidence level, six more event-free country-weeks), not drift. **It reverses if DRC's weekly increment resumes growth** — see §8.

### 5.3 Per-neighbour weekly hazards λ

The *level* (Σλ = 0.130) is evidence-calibrated above. The *relative ordering* rests on (a) the evidence-based inference that active transmission has been close enough to DRC's **eastern** border to export 15 cases into Uganda, so other eastern-flank neighbours inherit elevated proximity risk; and (b) **structural priors (SP)** on crossing volumes, border porosity, corridor type and neighbour preparedness. The relative shares are carried over from the prior run (nothing in the new data re-ranks any neighbour) and rescaled by 0.130 / 0.189 = 0.690, with Tanzania nudged from 0.0097 to 0.009 to preserve visible separation from CAR at 2 dp.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.031 | E: shares DRC's eastern border — the same flank that exported 15 cases to Uganda. **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa; dense peri-urban populations both sides. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.024 | E: borders *both* source countries (DRC's north-east and Uganda). **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.021 | E: eastern-flank neighbour (South Kivu side). **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.014 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank the Uganda importations implicate. |
| **Central African Republic** | 0.011 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability but also low importation volume). Remote from the eastern flank. |
| **Tanzania** | 0.009 | E: borders both source countries. **SP:** the DRC frontier is Lake Tanganyika (boat traffic, Kigoma), a lower-volume slower corridor than a road border; Uganda-mediated route is currently quiet (Uganda's chains closed 42 days). |
| **Kenya** | 0.008 | E: no DRC land border; adjacency is via Uganda, whose chains are extinguished at the anchor (0 active contacts, 0 admissions, 42 days since last case) — this materially cuts Kenya's land-route hazard. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab capacity means an importation would be detected. |
| **Zambia** | 0.007 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul, and far from the eastern flank; decent surveillance. |
| **Angola** | 0.005 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.130** | mean **0.0144**/country-week, matching §5.2 |

### 5.4 Cumulative hazard multiplier by horizon

`H_k = 0.30 + Σ_{j=1..k} 1.05^(j−1)` — one week of hazard per horizon (days_from_anchor 7/14/21/28), growing at g = 1.05/week, plus a one-off 0.30 in-flight term at +1 (an importation may already have crossed before `forecast_date` and would surface in week +1; 21-day incubation, 14 466 DRC alerts pending).

1.05⁰ = 1.000; 1.05¹ = 1.050; 1.05² = 1.1025; 1.05³ = 1.157625.

- H₁ = 0.30 + 1.000 = **1.300**
- H₂ = 1.300 + 1.050 = **2.350**
- H₃ = 2.350 + 1.1025 = **3.4525**
- H₄ = 3.4525 + 1.157625 = **4.610**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`.

Worked example, **Rwanda +4**: H₄λ = 4.610 × 0.031 = 0.14291; e^−0.14291 = 1 − 0.14291 + 0.010212 − 0.000486 + 0.000017 = 0.866833; p = **0.13317 → 0.13**.
Worked example, **South Sudan +4**: 4.610 × 0.024 = 0.110643; e^− = 1 − 0.110643 + 0.006121 − 0.000226 + 0.000006 = 0.895258; p = **0.10474 → 0.10**.
Worked example, **Angola +1**: 1.300 × 0.005 = 0.0065; e^− = 1 − 0.0065 + 0.0000211 = 0.993521; p = **0.00648 → 0.01**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.031 | 0.0395→**0.04** | 0.0703→**0.07** | 0.1015→**0.10** | 0.1332→**0.13** |
| South Sudan | 0.024 | 0.0307→**0.03** | 0.0548→**0.05** | 0.0795→**0.08** | 0.1047→**0.10** |
| Burundi | 0.021 | 0.0269→**0.03** | 0.0482→**0.05** | 0.0699→**0.07** | 0.0923→**0.09** |
| Republic of the Congo | 0.014 | 0.0180→**0.02** | 0.0324→**0.03** | 0.0472→**0.05** | 0.0625→**0.06** |
| Central African Republic | 0.011 | 0.0142→**0.01** | 0.0255→**0.03** | 0.0373→**0.04** | 0.0494→**0.05** |
| Tanzania | 0.009 | 0.0116→**0.01** | 0.0209→**0.02** | 0.0306→**0.03** | 0.0406→**0.04** |
| Kenya | 0.008 | 0.0103→**0.01** | 0.0186→**0.02** | 0.0272→**0.03** | 0.0362→**0.04** |
| Zambia | 0.007 | 0.0091→**0.01** | 0.0163→**0.02** | 0.0239→**0.02** | 0.0318→**0.03** |
| Angola | 0.005 | 0.0065→**0.01** | 0.0117→**0.01** | 0.0171→**0.02** | 0.0228→**0.02** |

Implied expected number of neighbour onsets over the four weeks = H₄ · Σλ = 4.610 × 0.130 = **0.60** ("about 0.6 neighbour onsets expected"), down from 1.01 in the prior run.

## 6. Local transmission

**Conditional probability q = P(≥1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, and has now gone 42 days with no new case — contact tracing *did* terminate the chains. Nothing in the new data moves this estimate, so the prior run's q vector is retained (the ±0.1 modulation for response capacity is a **structural prior**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| Rwanda, Kenya | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k.** Local transmission requires an importation *plus* roughly one serial interval (~1–2 weeks, **SP**) *plus* laboratory confirmation of the second-generation case, so local transmission by +k depends on importations that occurred well before +k. Horizon windows are 7/14/21/28 days from anchor, essentially identical to the prior run's 8/15/22/29, so the same vector is used: **f₁ = 0.30, f₂ = 0.50, f₃ = 0.65, f₄ = 0.75.**

`p_local(i, k) = q_i × f_k × p_imported(i, k)` (using **unrounded** p_imported). Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and q·f ≤ 0.45 × 0.75 = 0.3375 < 1 guarantees p_local ≤ p_imported at every cell.

Worked example, **South Sudan +4**: 0.10474 × 0.45 × 0.75 = 0.10474 × 0.3375 = **0.03535 → 0.04**.
Worked example, **Rwanda +3**: 0.10150 × 0.26 × 0.65 = 0.10150 × 0.169 = **0.01715 → 0.02**.
Worked example, **Kenya +1**: 0.01035 × 0.26 × 0.30 = 0.01035 × 0.078 = **0.00081 → 0.01** (floor; see disclosure).

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.00415→**0.01** | 0.01234→**0.01** | 0.02327→**0.02** | 0.03535→**0.04** |
| Rwanda | 0.26 | 0.00308→**0.01** | 0.00913→**0.01** | 0.01715→**0.02** | 0.02597→**0.03** |
| Burundi | 0.42 | 0.00339→**0.01** | 0.01011→**0.01** | 0.01909→**0.02** | 0.02907→**0.03** |
| Republic of the Congo | 0.38 | 0.00206→**0.01** | 0.00615→**0.01** | 0.01166→**0.01** | 0.01781→**0.02** |
| Central African Republic | 0.45 | 0.00192→**0.01** | 0.00574→**0.01** | 0.01090→**0.01** | 0.01669→**0.02** |
| Tanzania | 0.35 | 0.00122→**0.01** | 0.00366→**0.01** | 0.00696→**0.01** | 0.01067→**0.01** |
| Zambia | 0.35 | 0.00095→**0.01** | 0.00286→**0.01** | 0.00543→**0.01** | 0.00834→**0.01** |
| Kenya | 0.26 | 0.00081→**0.01** | 0.00242→**0.01** | 0.00460→**0.01** | 0.00706→**0.01** |
| Angola | 0.38 | 0.00074→**0.01** | 0.00222→**0.01** | 0.00423→**0.01** | 0.00649→**0.01** |

**Rounding-floor disclosure.** The +1 local-transmission values genuinely lie in 0.0007–0.0042, and the low-connectivity countries' +2/+3 values in 0.002–0.007. Reporting at 2 dp forces them all to a common **0.01 floor**, which overstates the smallest by up to ~13× and erases real differentiation. I use 0.01 rather than 0.00 per the instruction to avoid degenerate values, and the `ANY_NEIGHBOUR` aggregate is computed from the **unrounded** values so the floor does not propagate into the aggregate. The same applies, less severely, to the imported-case ties at 2 dp (Tanzania 0.0406 vs Kenya 0.0362 both print 0.04 at +4; the unrounded ordering is strict everywhere).

## 7. ANY_NEIGHBOUR aggregate

**Stated assumption:** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and then rounded. This is an approximation: the true risks are **positively correlated**, since they share one driver (DRC's epidemic intensity and its geography), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ), with Σλ = 0.130.

- +1: 1.300 × 0.130 = 0.16900; e^−0.169 = 1 − 0.169 + 0.0142805 − 0.0008045 + 0.0000340 − 0.0000011 = 0.84451 → ANY = 0.15549 → **0.16**
- +2: 2.350 × 0.130 = 0.30550; e^−0.3055 = e^−0.3 × e^−0.0055 = 0.740818 × 0.994515 = 0.736754 → ANY = 0.26325 → **0.26**
- +3: 3.4525 × 0.130 = 0.448825; e^− = e^−0.4 × e^−0.048825 = 0.670320 × 0.952348 = 0.638378 → ANY = 0.36162 → **0.36**
- +4: 4.610 × 0.130 = 0.599316; e^− = e^−0.6 × e^0.000684 = 0.548812 × 1.000684 = 0.549187 → ANY = 0.45081 → **0.45**

Bounds check against the **reported (rounded)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.04 | 0.16 | 0.17 | OK |
| +2 | 0.07 | 0.26 | 0.30 | OK |
| +3 | 0.10 | 0.36 | 0.44 | OK |
| +4 | 0.13 | 0.45 | 0.56 | OK |

(+1 also checks against the unrounded sum Σ = 0.16690 ≥ ANY 0.15549 ≥ max 0.03950.)

**local_transmission** (products/sums of unrounded values, long-hand):

- +1: Σ = 0.018312; Σp² = 0.0000497; second-order correction −(Σ² − Σp²)/2 = −(0.00033533 − 0.0000497)/2 = −0.00014282 → ANY = 0.018169 → **0.02**
- +2: Σ = 0.054633; Σp² = 0.00044105; correction −0.00127186; third-order +0.0000272 → ANY = 0.053388 → **0.05**
- +3: sequential product ∏(1 − p_i) = 0.982847 → 0.959979 → 0.941654 → 0.930679 → 0.920535 → 0.914128 → 0.909919 → 0.904976 → **0.901151** → ANY = 0.098849 → **0.10**
- +4: sequential product = 0.974032 → 0.939600 → 0.912286 → 0.896038 → 0.881085 → 0.871685 → 0.865530 → 0.858315 → **0.852741** → ANY = 0.147259 → **0.15**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.02 | 0.09 | OK |
| +2 | 0.01 | 0.05 | 0.09 | OK |
| +3 | 0.02 | 0.10 | 0.12 | OK |
| +4 | 0.04 | 0.15 | 0.18 | OK |

ANY(local) ≤ ANY(imported) at every horizon: 0.02 ≤ 0.16; 0.05 ≤ 0.26; 0.10 ≤ 0.36; 0.15 ≤ 0.45. OK.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, Sunday-to-Sunday, de-batched). The plateau (551 → 540) is the single fact that drove this run's downward revision, and it rests on one week. A clean week back above ~700 would restore g ≈ 1.15 and push the +4 `ANY_NEIGHBOUR` imported figure back toward ~0.60; a second flat-or-falling week would justify cutting λ̄ further toward the recent-window-only estimate of 0.0093.
2. **`national_suspected_cases_under_investigation`** (14 466, +17 %/week). If this keeps climbing while confirmations stay flat, the plateau is a lab/investigation ceiling rather than a real turn, and the export hazard is being *under*-measured — the main reason not to cut λ further.
3. **`national_suspected_cases_in_isolation`** (707, down from 773). A renewed rise alongside flat confirmations would point the same way.
4. **A new `data/processed/<country>/` folder appearing in the pipeline** — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
5. **Uganda's dashboard actually refreshing.** The frozen counters (`total_persons_tested` 2482, `travellers_screened` 5465 identical across the 07-21 and 07-28 snapshots) mean the "no new Ugandan case" signal is currently unverified past 2026-07-21. A live refresh is needed before the 42-day case-free run can be fully credited.
6. **Uganda's flat line at 20 breaking**, or `active_contacts_under_follow_up` returning above 0. Either would simultaneously reopen the eastern export corridor and restore Kenya's and Tanzania's Uganda-mediated hazard, which is currently discounted.
7. **Publication of DRC subnational (provincial / health-zone) data.** Still the single highest-value missing input; it would convert most of §5.3's ordering from structural prior into evidence.

## 9. Key uncertainties

1. **No subnational DRC data exists in this repository.** The entire cross-neighbour *ordering* — which is what separates Rwanda's 0.13 from Angola's 0.02 at +4 — rests on the Uganda-importation inference (eastern flank implicated) plus **structural priors** on crossing volumes and porosity. If DRC's active transmission is in fact concentrated in the west (Kinshasa / Kongo Central) or north, Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/Burundi over-forecast. This remains the dominant uncertainty.
2. **The plateau is one week old.** 540 vs a de-batched 551 is a 2 % decline — statistically it is a plateau, not a decline, and a single reconciliation batch of the kind seen on 2026-07-22 would erase it retrospectively. The downward revision in §5.2 is the most fragile judgment in this run.
3. **Confirmations flat while alerts grow 17 %/week is genuinely ambiguous** (real turn vs lab ceiling). I split the difference by shading only 9 %; a reader who believes the ceiling story should scale every λ up by ~1.3–1.5×.
4. **Uganda's dashboard may be stale** (§4.2): identical monotone counters across two weekly snapshots. Uganda's true state after 2026-07-21 is unverified, so both the zero-importation run and the "chains closed" inference (which discounts Kenya and Tanzania) are weaker than they appear.
5. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. Both directions are folded into a single λ, which conflates two distinct processes.
6. **q = 0.333 rests on one country and 15 importations.** The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
7. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
8. **No WHO regional risk assessment, IHR/PoE policy document, vaccine-deployment record, or mobility/displacement dataset is in this repository.** The only *evidence* proxy for PoE intensity and preparedness is Uganda's screening counters (5465 screened, 2105 inbound / 1714 outbound); all further preparedness differentiation is a **structural prior**.
9. **The `local_transmission` 0.01 floor** (§6) means the +1 column, and the low-connectivity countries at +2/+3, carry a resolution artefact rather than a meaningful 0.01 estimate.
10. **Anchor mismatch between source countries.** The single `anchor_date` 2026-08-02 is DRC's; Uganda-derived quantities are as of 2026-07-21 (verified) / 2026-07-28 (as-published). Uganda's evidence is therefore up to 12 days older than DRC's.

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly. OK
- All probabilities ∈ [0, 1], reported to 2 dp, none 0.00 or 1.00 (range 0.01–0.45). OK
- Non-decreasing +1 → +4 for all 20 neighbour × event series, verified row by row. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (ties only where both sit at the 0.01 floor: CAR/Tanzania/Zambia/Kenya at +1, Angola at +1 and +2; strict in the unrounded values everywhere). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables). OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC;Uganda` on every row; `anchor_date` = 2026-08-02 on every row; `days_from_anchor` = 7/14/21/28 matching +1/+2/+3/+4. OK
- **DRC and Uganda never appear as `neighbour_country`.** OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP / structural prior**. OK
