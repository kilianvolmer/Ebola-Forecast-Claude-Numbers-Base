# Cross-border spillover forecast — BDBV 2026 outbreak (DRC + Uganda)

- **forecast_date:** 2026-07-28 (Tuesday; from run context — no clock available)
- **anchor_date:** 2026-07-25 (latest reliable affected-country data point)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-07-28.csv`
- **Prior companion file:** none. `reasoning/` did not exist in this repository before this run, so no prior spread forecast was used or copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases/deaths/recovered, suspected cases, suspected in isolation, suspected under investigation; daily, 2026-05-14 → 2026-07-25 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INRB-UMIE/BDBV2026-Data GitHub mirror of INSP DRC SitReps); confirms latest date 2026-07-25, latest confirmed 3200, deaths 1405; INSP SitRep No. 72 of 25-07-2026 is the source document |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → 2026-07-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21: imported vs local case split, contacts, alerts, admissions, traveller screening volumes |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Uganda dashboard as-of date 2026-07-21 ("Tuesday, 21 July 2026"), series span, latest cumulative confirmed = 20 |
| `data/processed/outdated_INSP_reports.csv` | Confirms the INSP SitRep ingestion pipeline is live through 2026-07-28 (superseded-report log entry dated 2026-07-28) — i.e. the absence of newer affected-country data is not a stale-pipeline artefact |
| `README.md` | Repository scope (no internet / no bash forecasts) |

Searched with `Glob`/`Grep` for any subnational, provincial, health-zone, or third-country data (`data/**/*`, and a grep for `border|province|zone|Rwanda|Kenya|South Sudan|imported`). **None exists.** The only geographic resolution available in this repository is *national* for DRC and *national* for Uganda. Every statement below about *which* border is near active transmission is therefore either (a) inferred from the Uganda importation record, or (b) an explicitly labelled **structural prior**.

## 2. Anchor and evidence base

**DRC (authoritative: INSP DRC SitRep series, national MoH) — as of 2026-07-25:**

- Cumulative confirmed cases **3200**; confirmed deaths **1405** (cumulative CFR among confirmed = 1405/3200 = **43.9 %**).
- Suspected cases under investigation **12 010** (up from 8382 on 2026-07-13, i.e. **+43 %** in 12 days) — a rapidly widening alert/investigation footprint.
- Suspected cases in isolation **773** (736 on 2026-07-12) — isolation capacity fully loaded.

Weekly increments in cumulative confirmed cases (read directly off the daily series):

| Week ending | Cumulative | Weekly increment |
|---|---|---|
| 2026-06-13 | 782 | — |
| 2026-06-20 | 1003 | +221 |
| 2026-06-27 | 1274 | +271 |
| 2026-07-04 | 1561 | +287 |
| 2026-07-11 | 1926 | +365 |
| 2026-07-18 | 2344 | +418 |
| 2026-07-25 | 3200 | **+856** |

**Batch caveat:** 2026-07-21 → 2026-07-22 jumps +369 confirmed (2536 → 2905) *and* +236 deaths (1033 → 1269) in a single day. That is a reconciliation/reclassification batch, not one day of incidence. The three clean days that follow (2026-07-23/24/25: +68, +102, +125) average **~98 confirmed/day ≈ 685/week**, versus ~60/day (≈420/week) in the preceding week. So the underlying acceleration factor is **~1.6×/week**, not the ~2.0× the raw +856 implies. I use the conservative 1.6× reading.

**Uganda (authoritative: Uganda MoH dashboard) — as of 2026-07-21:**

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → every case resolved).
- **imported_cases = 15; local_cases = 5.** → 75 % of Uganda's cases were importations; **0.33 local cases per importation**.
- Last new confirmed case **2026-06-21** (cumulative flat at 20 for 30 consecutive daily rows to 2026-07-21; 37 days before forecast_date).
- `active_contacts_under_follow_up = 0`; `contacts_completed_21_day_follow_up = 821` of `contacts_listed_all_time = 831`; `current_admissions = 0`.
- Surveillance functioning: `total_alerts = 604`, `alerts_verified = 594` (98.3 % verification); `total_persons_tested = 2482`.
- **Border/PoE activity is real and measurable:** `travellers_screened = 5465`; `inbound_travellers = 2105`; `outbound_travellers = 1714`.

**Three evidence-based inferences that drive this forecast:**

1. **Realized importation precedent is strong.** 15 laboratory-confirmed importations into a single land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical — it has happened 15 times, and it happened while DRC's cumulative confirmed count was still between ~13 (2026-05-17) and ~1048 (2026-06-21), i.e. at *one third* of today's burden.
2. **Importation can seed onward generations.** Uganda's 5 local cases mean ≥1 onward generation was established after importation. So the conditional probability of local transmission given importation is not negligible.
3. **But the recent importation hazard is lower than a naive extrapolation implies.** In the 5 weeks 2026-06-21 → 2026-07-25, DRC's weekly incidence roughly tripled (221 → ~685–856) yet Uganda recorded **zero** further importations, and no other neighbour appears anywhere in this repository. Something is damping export detection: either the DRC epicentre has shifted away from the Uganda border, or PoE screening (5465 screened) plus heightened preparedness is suppressing/absorbing importations, or Uganda's 15 importations were one travel-linked cluster rather than a steady stream. This caps upward extrapolation.

**Indirect (weak) evidence on the other 9 neighbours:** this repository's ingestion pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected. No analogous folder exists for any other country as of 2026-07-28 (pipeline confirmed live to 2026-07-28 via `outdated_INSP_reports.csv`). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not as positive confirmation, since the pipeline's country coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 3. Neighbour set (Step 2)

DRC land neighbours: Republic of the Congo, Central African Republic, South Sudan, Uganda, Rwanda, Burundi, Tanzania, Zambia, Angola.
Uganda land neighbours: DRC, South Sudan, Kenya, Tanzania, Rwanda.
Union minus the affected set {DRC, Uganda} = **9 targets**:

**Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya.**

**Exclusions:**
- **DRC and Uganda** — source (affected) countries, not forecast targets. Uganda is a land neighbour of DRC but is itself affected, so it is excluded from `neighbour_country`.
- **Non-adjacent countries with only isolated imported/medevac cases** (e.g. France, Germany) — excluded by rule; there is in any case *no* in-repo evidence of any such case.
- Maritime-only / non-land-adjacent states — excluded.

Border adjacency above is static geography used only to enumerate the target set, as permitted.

## 4. Horizons

`forecast_date` = 2026-07-28 is a Tuesday (cross-checked: `numerical_data_uganda_metadata.json` labels 2026-07-21 "Tuesday, 21 July 2026", and 2026-07-28 is exactly 7 days later). Week-endings are Sundays; the anchor 2026-07-25 is a Saturday and 2026-07-26 the Sunday just before forecast_date, so the next four week-endings on/after forecast_date are:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-07-25) |
|---|---|---|---|
| +1 | 2026-08-02 | Sunday | 8 |
| +2 | 2026-08-09 | Sunday | 15 |
| +3 | 2026-08-16 | Sunday | 22 |
| +4 | 2026-08-23 | Sunday | 29 |

Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

Country-onset events among DRC/Uganda's land neighbours since outbreak start:

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-07-25 (anchor) = **72 days ≈ 10.3 weeks**.
- Candidate neighbours of DRC at outbreak start: 9 (including Uganda).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 countries × 10.3 weeks ≈ **93 country-weeks**.
- Naive average hazard = 1 / 93 = **0.0108 per country-week**.

Second, independent check on the *recent* period: 2026-06-21 → 2026-07-25 = 5 weeks, 9 neighbours (current set), **0** onsets → 45 country-weeks with zero events. A hazard of 0.021/country-week would predict 45 × 0.021 = 0.95 expected events; P(0 | 0.95) = e^−0.95 = **0.39**. So an average hazard around 0.02/country-week is *not* contradicted by the recent zero run (it is a small sample), but a hazard much above that would be.

### 5.2 Scaling the base rate to current epidemic intensity

Mean weekly incidence over the whole 10.3-week window = 3200 / 10.3 ≈ **311 confirmed/week**. Current clean-day incidence ≈ **685/week** (§2). Ratio = 685 / 311 = **2.2×**.

Taking hazard ∝ incidence gives a current *average* neighbour hazard of 0.0108 × 2.2 = **0.024/country-week**. I shade this down to a target mean of **~0.021/country-week** to credit the countervailing evidence: functioning PoE screening at scale (5465 travellers screened), functioning alert verification (594/604), and the observed 5-week absence of further importations into Uganda.

### 5.3 Per-neighbour weekly hazards λ (per week)

The *level* (mean ≈ 0.021/wk) is evidence-calibrated as above. The *relative ordering* across neighbours rests on two things: (a) the evidence-based inference that active transmission has been close enough to DRC's **eastern** border to export 15 cases into Uganda, so other eastern-border neighbours inherit elevated proximity risk; and (b) **structural priors** (labelled as such) on border porosity, crossing volumes, corridor type and neighbour preparedness. Σλ is held to 9 × 0.021 = 0.189.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.045 | E: shares DRC's eastern border, the same flank that exported 15 cases to Uganda. **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa; dense peri-urban populations on both sides. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.035 | E: borders both source countries (DRC's north-east and Uganda). **SP:** highly porous border, displacement and informal trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late/large. |
| **Burundi** | 0.030 | E: eastern-flank neighbour (South Kivu side). **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.020 | **SP:** Brazzaville–Kinshasa is the largest bilateral flow with DRC (river ferry/pirogue) and DRC's data are national, so capital-region transmission cannot be excluded from this repository. **SP (down):** far from the eastern flank the Uganda importations implicate. |
| **Central African Republic** | 0.016 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability but also low importation volume). Remote from the eastern flank. |
| **Tanzania** | 0.014 | E: borders both source countries. **SP:** DRC border is Lake Tanganyika (boat traffic, Kigoma) rather than a road frontier — lower-volume, slower corridor. |
| **Kenya** | 0.012 | E: no DRC land border; adjacency is via Uganda, whose chains are extinguished at the anchor (0 active contacts, 0 admissions, last case 2026-06-21) — this materially cuts Kenya's land-route hazard. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab/surveillance means an importation would be detected. |
| **Zambia** | 0.010 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul and far from the eastern flank; decent surveillance. |
| **Angola** | 0.007 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.189** | mean 0.021/country-week, matching §5.2 |

### 5.4 Cumulative hazard by horizon

Two adjustments:
- **Hazard growth** g = 1.15/week, reflecting DRC's ~1.6×/week incidence acceleration heavily damped (I do not extrapolate 1.6× compounding for four weeks; that would be reckless given the outbreak may also inflect).
- **In-flight term** = 0.35 λ added once at +1: with a 21-day incubation and 12 010 DRC cases under investigation, an undetected importation may already have crossed a border before forecast_date and would surface in week +1.

H_k = 0.35 + Σ_{j=1..k} 1.15^(j−1):

- H₁ = 0.35 + 1.000 = **1.35**
- H₂ = 1.35 + 1.150 = **2.50**
- H₃ = 2.50 + 1.3225 = **3.82**
- H₄ = 3.82 + 1.5209 = **5.34**

p_imported(i, k) = 1 − exp(−H_k · λ_i).

Worked example, **Rwanda**: H₄λ = 5.34 × 0.045 = 0.2403; e^−0.2403 = 0.7864; p = 1 − 0.7864 = 0.2136 → **0.21**.
Worked example, **Angola**: H₄λ = 5.34 × 0.007 = 0.03738; e^−0.03738 = 0.96331; p = 0.03669 → **0.04**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.045 | 0.059→**0.06** | 0.106→**0.11** | 0.158→**0.16** | 0.214→**0.21** |
| South Sudan | 0.035 | 0.046→**0.05** | 0.084→**0.08** | 0.125→**0.13** | 0.170→**0.17** |
| Burundi | 0.030 | 0.040→**0.04** | 0.072→**0.07** | 0.108→**0.11** | 0.148→**0.15** |
| Republic of the Congo | 0.020 | 0.027→**0.03** | 0.049→**0.05** | 0.074→**0.07** | 0.101→**0.10** |
| Central African Republic | 0.016 | 0.021→**0.02** | 0.039→**0.04** | 0.059→**0.06** | 0.082→**0.08** |
| Tanzania | 0.014 | 0.019→**0.02** | 0.034→**0.03** | 0.052→**0.05** | 0.072→**0.07** |
| Kenya | 0.012 | 0.016→**0.02** | 0.030→**0.03** | 0.045→**0.04** | 0.062→**0.06** |
| Zambia | 0.010 | 0.013→**0.01** | 0.025→**0.02** | 0.037→**0.04** | 0.052→**0.05** |
| Angola | 0.007 | 0.009→**0.01** | 0.017→**0.02** | 0.026→**0.03** | 0.037→**0.04** |

## 6. Local transmission

**Conditional probability q = P(≥1 onward generation established and detected | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations** = 0.33 local cases per importation. If each local case is attributed to a distinct importation (the most generous attribution), P(≥1 onward case per importation) ≤ **0.33**. This is the only in-repo estimate of the conditional, and it is an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, and reached 0 active contacts / 0 admissions — i.e. contact tracing *did* terminate the chains.

I therefore centre q on ~0.33 and modulate ±0.1 for response capacity (modulation = **structural prior**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | weakest tracing/isolation capacity → an importation is most likely to seed a detected onward generation |
| Burundi | 0.42 | dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | moderate capacity |
| Tanzania, Zambia | 0.35 | moderate–good capacity |
| Rwanda, Kenya | 0.26 | strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.33.

**Lag attenuation f_k.** Local transmission needs an importation *plus* roughly one serial interval (~1–2 weeks, **structural prior**) *plus* confirmation of the second-generation case. So local transmission by +k depends on importations that occurred well before +k:

f₁ = 0.30, f₂ = 0.50, f₃ = 0.65, f₄ = 0.75.

p_local(i, k) = q_i × f_k × p_imported(i, k). Both p_imported and f increase in k, so p_local is non-decreasing, and q·f ≤ 0.34 < 1 guarantees p_local ≤ p_imported everywhere.

Worked example, **South Sudan +4**: 0.17047 × 0.45 × 0.75 = 0.0575 → **0.06**.
Worked example, **Rwanda +3**: 0.1580 × 0.26 × 0.65 = 0.0267 → **0.03**.

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.006→**0.01** | 0.019→**0.02** | 0.037→**0.04** | 0.058→**0.06** |
| Burundi | 0.42 | 0.005→**0.01** | 0.015→**0.02** | 0.030→**0.03** | 0.047→**0.05** |
| Rwanda | 0.26 | 0.005→**0.01** | 0.015→**0.01** | 0.029→**0.03** | 0.045→**0.04** |
| Republic of the Congo | 0.38 | 0.003→**0.01** | 0.009→**0.01** | 0.018→**0.02** | 0.029→**0.03** |
| Central African Republic | 0.45 | 0.003→**0.01** | 0.009→**0.01** | 0.017→**0.02** | 0.028→**0.03** |
| Tanzania | 0.35 | 0.002→**0.01** | 0.006→**0.01** | 0.012→**0.01** | 0.019→**0.02** |
| Zambia | 0.35 | 0.001→**0.01** | 0.004→**0.01** | 0.009→**0.01** | 0.014→**0.01** |
| Kenya | 0.26 | 0.001→**0.01** | 0.004→**0.01** | 0.008→**0.01** | 0.012→**0.01** |
| Angola | 0.38 | 0.001→**0.01** | 0.003→**0.01** | 0.007→**0.01** | 0.010→**0.01** |

**Rounding-floor disclosure:** the +1 local-transmission values are genuinely in the range 0.001–0.006 and the low-connectivity countries' +2/+3 values in the range 0.003–0.009. Reporting them at 2 dp forces them to a common **0.01 floor**, which overstates the smallest by up to ~10× and erases real differentiation. I use 0.01 rather than 0.00 per the instruction to avoid degenerate 0.00 values, and the `ANY_NEIGHBOUR` aggregate is computed from the **unrounded** values so the floor does not propagate into the aggregate.

## 7. ANY_NEIGHBOUR aggregate

**Assumption (stated):** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`. This is an approximation. The true risks are **positively correlated** — they share a single driver (DRC's epidemic intensity), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased. They are computed from the unrounded per-neighbour values (§5.4, §6) and then rounded.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly:
∏(1 − p_i) = exp(−H_k · Σλ), with Σλ = 0.189.

- +1: H₁·Σλ = 1.35 × 0.189 = 0.25515; e^−0.25515 = 0.77480 → ANY = 0.2252 → **0.23**
- +2: 2.50 × 0.189 = 0.47250; e^−0.47250 = 0.62344 → ANY = 0.3766 → **0.38**
- +3: 3.82 × 0.189 = 0.72245; e^−0.72245 = 0.48556 → ANY = 0.5144 → **0.51**
- +4: 5.34 × 0.189 = 1.00990; e^−1.00990 = 0.36425 → ANY = 0.6357 → **0.64**

Bounds check against the **reported (rounded)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.06 | 0.23 | 0.26 | OK |
| +2 | 0.11 | 0.38 | 0.45 | OK |
| +3 | 0.16 | 0.51 | 0.69 | OK |
| +4 | 0.21 | 0.64 | 0.93 | OK |

Sanity check on the ANY+4 = 0.64: expected number of neighbour onsets over the four weeks = H₄ · Σλ = 1.01, i.e. "about one neighbour onset expected". That is exactly what §5.1–5.2 calibrates to — one onset per ~93 country-weeks, scaled 2.2× for current incidence, times 9 neighbours × ~5.3 hazard-weeks — so the aggregate is a direct consequence of the observed Uganda onset plus DRC's measured acceleration, not an added judgment.

**local_transmission** (products of unrounded values, long-hand):

- +1: values 0.00495, 0.00623, 0.00500, 0.00304, 0.00289, 0.00197, 0.00125, 0.00141, 0.00107; Σ = 0.02781; second-order correction −0.00036 → ANY = 0.0275 → **0.03**
- +2: Σ = 0.08449; correction −(Σ² − Σp²)/2 = −0.00304 → ANY = 0.0815 → **0.08**
- +3: sequential product ∏(1−p_i) = 0.84624 → ANY = 0.1538 → **0.15**
- +4: sequential product ∏(1−p_i) = 0.76662 → ANY = 0.2334 → **0.23**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.03 | 0.09 | OK |
| +2 | 0.02 | 0.08 | 0.11 | OK |
| +3 | 0.04 | 0.15 | 0.18 | OK |
| +4 | 0.06 | 0.23 | 0.26 | OK |

ANY(local) ≤ ANY(imported) at every horizon: 0.03≤0.23, 0.08≤0.38, 0.15≤0.51, 0.23≤0.64. OK.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** in `DRC_numerical_data_daily.csv`, read on clean (non-batch) days. A sustained fall below ~400/week would cut every λ roughly proportionally; a clean week above ~1000 would raise the +4 aggregate above ~0.75.
2. **`national_suspected_cases_under_investigation`** (12 010 and rising 43 %/12 days). This is the best available in-repo proxy for geographic spread of the alert footprint; continued steep growth implies transmission reaching new (possibly border) territory.
3. **Any new `data/processed/<country>/` folder** appearing in the pipeline — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
4. **Uganda's flat line at 20 breaking** (`numerical_data_uganda_cases.csv`). A new Ugandan case would simultaneously (a) reopen the eastern export corridor and (b) restore Kenya's and Tanzania's Uganda-mediated hazard, which I currently discount because Uganda's chains are extinguished.
5. **Uganda `travellers_screened` / `inbound_travellers` trend** — the only quantitative in-repo handle on cross-border movement volume and PoE intensity in the region.
6. **Uganda `active_contacts_under_follow_up` returning above 0** — earliest sign the regional chain is not closed.
7. **Publication of DRC subnational (provincial / health-zone) data.** This is the single highest-value missing input; it would convert most of §5.3's relative ordering from structural prior to evidence.

## 9. Key uncertainties

1. **No subnational DRC data exists in this repository.** The entire cross-neighbour *ordering* — which is what differentiates Rwanda's 0.21 from Angola's 0.04 at +4 — rests on the Uganda-importation inference (eastern flank implicated) plus **structural priors** on crossing volumes and porosity. If DRC's active transmission is in fact concentrated in the west (Kinshasa/Kongo Central) or north, then Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/Burundi over-forecast. This is the dominant uncertainty.
2. **The 2026-07-22 batch (+369 cases, +236 deaths in one day)** shows the DRC series is subject to reconciliation jumps. My 1.6×/week acceleration estimate uses only three clean days and is fragile.
3. **Uganda's 5-week zero-importation run is ambiguous** — epicentre shift, effective PoE interdiction, or a single travel cluster. These have different implications: interdiction implies the hazard is genuinely suppressed everywhere; epicentre shift implies the hazard has *moved* to a different border rather than fallen.
4. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. I have folded both directions into a single λ, which conflates two distinct processes and is a simplification.
5. **q = 0.33 rests on one country and 15 importations.** The per-importation onward-transmission probability could plausibly be anywhere in 0.15–0.55.
6. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
7. **No WHO regional risk assessment, IHR/PoE policy document, EVD vaccine-deployment record, or displacement/mobility dataset is in this repository.** Where the task asks me to weigh "WHO's overall regional risk level" and "PoE/border controls and neighbour preparedness", I could only use the Uganda dashboard's screening counts (5465 screened) as an evidence proxy; all further preparedness differentiation is a **structural prior**.
8. **The `local_transmission` +1/+2 rounding floor** (§6) means those cells carry a resolution artefact rather than a meaningful 0.01 estimate.
9. **The 2026-07-25 vs 2026-07-21 anchor mismatch**: Uganda's data are 4 days older than DRC's. The single `anchor_date` of 2026-07-25 is DRC's; Uganda-derived quantities are as of 2026-07-21.

## 10. Self-check

- 80 data rows + header: 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly. OK
- All probabilities ∈ [0, 1], 2 dp, none 0.00 or 1.00. OK
- Non-decreasing +1→+4 for all 20 neighbour×event series (verified row by row). OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (ties only where both sit at the 0.01 floor for Zambia/Angola at +1). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables). OK
- `source_countries` = `DRC;Uganda` on every row; DRC and Uganda never appear as `neighbour_country`. OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/uganda/*`, or `data/processed/outdated_INSP_reports.csv`; all non-traceable judgments labelled **SP / structural prior**. OK
