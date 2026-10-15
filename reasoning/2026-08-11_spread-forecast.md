# Cross-border spillover forecast — BDBV 2026 outbreak (sources: DRC + Uganda)

- **forecast_date:** 2026-08-11 (Tuesday; supplied by run context — no clock available)
- **anchor_date:** 2026-08-08 (latest reliable affected-country data point; DRC INSP daily series)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-08-11.csv` (80 data rows + header; no `_v2` suffix — no file existed for this date)
- **Prior companion:** `reasoning/2026-08-04_spread-forecast.md` — used as a **prior only**. Its structure is reused where it was evidence-anchored; its *level* and its hazard-growth term are revised on new measured data, itemised in §5.3. Not copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered, cumulative suspected, suspected in isolation, suspected under investigation; daily rows 2026-05-14 → **2026-08-08** (78 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date` / `latest_value`: confirmed cases **2026-08-08 = 4209**, confirmed deaths **2026-08-08 = 1916**, recovered **2026-08-08 = 828**, suspected in isolation **2026-08-08 = 595**, suspected under investigation **2026-08-04 = 13393**, cumulative suspected 2026-08-04 = 270, suspected deaths 2026-07-11 = 91. Also `insp_fallback` (date 2026-08-07, SitRep **n.85**, `values: {}` — nothing extracted) and `insp_gap_fallbacks` (SitRep n.83 of 2026-08-05 → under-investigation 14673; SitRep n.84 of 2026-08-06 → the five malformed values 5/53/3/4/2) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28**; cumulative flat at **20** since **2026-06-21** (last new case) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields each: imported 15 / local 5, contacts, alerts, admissions, traveller screening |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 10 days ago"** (was "7 days ago" last run), `case_series_end` 2026-07-28, `case_series_rows` 66, latest cumulative confirmed 20, latest persons tested 2482 |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log (3 rows) — evidence the INSP ingestion pipeline actively revises/harmonises the series |
| `reasoning/2026-08-04_spread-forecast.md` | Prior companion: previous λ vector and shares, q vector, lag-attenuation vector f, and the previous level calibration (λ̄ = 0.0144, Σλ = 0.130, g = 1.05, H₄ = 4.610) |

**Authority / source-agreement check.** All DRC figures are INSP / national MoH (no aggregator in the chain), so there is **no MoH-vs-aggregator conflict to reconcile**. The per-column GitHub `latest_value`s in the metadata agree exactly with the last rows of the combined CSV (4209 / 1916 / 828 / 595 on 2026-08-08; 13393 under investigation on 2026-08-04). One **matching-date revision** did occur relative to the prior run: `national_suspected_cases_under_investigation` for 2026-08-02 was **14 466** in last week's ingest and is **14 050** in this week's harmonised series. Both are INSP; the current file is the later, harmonised ingest of the same authority, so I use **14 050** and note the ~3 % downward revision as evidence that the alert counters are revised retrospectively (relevant to §4.1's counter-signal). Uganda has one source (MoH dashboard).

**Two data-integrity findings I act on:**

1. **The 2026-08-06 row of the DRC CSV is malformed and is excluded.** It reads confirmed = 5, deaths = 53, recovered = 3, suspected = 4, in isolation = 2 — a cumulative series cannot fall from 3973 to 5. `insp_gap_fallbacks` shows these came from SitRep n.84 (2026-08-06) with `grid_indicators_found` populated, i.e. the scraper matched the wrong grid cells (these look like daily-new or weekly-summary tiles). I drop the row entirely rather than treat it as a decline.
2. **2026-08-05 and 2026-08-07 carry no confirmed-case value.** 2026-08-05 has only the under-investigation figure; the 2026-08-07 fallback (SitRep n.85) returned `values: {}`. So the confirmed-case series has a **three-day hole (08-05, 08-06, 08-07)** immediately before the anchor. The 2026-08-08 value 4209 is a real INSP cumulative and is the anchor, but any incidence rate measured across that hole is fragile — this is why §5.3 discounts the measured decline rather than adopting it fully.

**Geographic resolution.** I grepped all of `data/` for `Rwanda|Kenya|South Sudan|Burundi|Tanzania|Zambia|Angola|Central African|Republic of the Congo`: **zero matches in zero files**. `data/raw/` does not exist in the working tree (only referenced by metadata paths). There is still **no subnational DRC data and no third-country data of any kind** in this repository. Every statement below about *which* border is near active transmission is therefore either (a) inferred from the Uganda importation record, or (b) an explicitly labelled **structural prior (SP)**.

**No WHO risk assessment, IHR/PoE policy document, vaccination record, or mobility/displacement dataset exists in-repo.** Where the task asks me to weigh "WHO's overall regional risk level" and "PoE/border controls and preparedness", the only *evidence* available is Uganda's traveller-screening and alert-verification counters; all further differentiation is **SP**.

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

Weekday anchor without a clock: `numerical_data_uganda_metadata.json` states 2026-07-28 was a **Tuesday**. Therefore 2026-08-04 and **2026-08-11 = `forecast_date` are Tuesdays**, and the Sundays are 2026-08-02, 08-09, 08-16, 08-23, 08-30, 09-06. The reporting week ends **Sunday** (consistent with the prior two runs, and with the newest DRC data date 2026-08-08 being a Saturday). Sunday 2026-08-09 falls *before* `forecast_date`, so the next four week-endings on/after 2026-08-11 are:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-08-08) |
|---|---|---|---|
| +1 | 2026-08-16 | Sunday | 8 |
| +2 | 2026-08-23 | Sunday | 15 |
| +3 | 2026-08-30 | Sunday | 22 |
| +4 | 2026-09-06 | Sunday | 29 |

Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-08-08

- Cumulative confirmed cases **4209**; confirmed deaths **1916**; recovered **828**. Crude CFR = 1916 / 4209 = **45.5 %**.
- Suspected cases in isolation **595** — down from the series peak **773** (2026-07-25) and from 707 (2026-08-02): −23 % off peak.
- Suspected cases under investigation: 12 010 (07-25) → 13 882 (07-27) → 13 988 (08-01) → 14 050 (08-02) → 14 300 (08-03) → 13 393 (08-04) → **14 673 (08-05, latest available)**.

**Sunday-to-Sunday confirmed-case increments, read off the daily series:**

| Week ending | Cumulative | Weekly increment | per day |
|---|---|---|---|
| 2026-07-05 | 1624 | — | — |
| 2026-07-12 | 1963 | +339 | 48.4 |
| 2026-07-19 | 2423 | +460 | 65.7 |
| 2026-07-26 | 3262 | +839 (batch-inflated) | 119.9 |
| 2026-08-02 | 3802 | +540 | 77.1 |
| **2026-08-08 (Sat, 6 d)** | **4209** | **+407 over 6 d** | **67.8** |

Batch correction carried from the prior run (same arithmetic, same data): the 07-21 → 07-22 jump was +369 confirmed / +236 deaths in one day against flanking clean-day means of ~81 cases and ~39 deaths, so the batch excess ≈ 288 cases / 197 deaths, and the de-batched week to 07-26 ≈ 551 confirmed (78.7/day).

> **Key new fact: DRC's confirmed incidence has turned down.** Daily rate 78.7 (de-batched week to 07-26) → 77.1 (week to 08-02) → **67.8** (6 days to 08-08). Week-on-week ratio **67.8 / 77.1 = 0.879**. The finer split is 3802 → 3973 over 08-02→08-04 = 85.5/day, then 3973 → 4209 over 08-04→08-08 = **59.0/day** — but that second leg spans the three-day reporting hole (§1), so I read the 6-day 67.8/day figure, not the 59.0.

**Independent confirmation on two further columns.**
- **Deaths.** Weekly new confirmed deaths: →07-12 = +198; →07-19 = +248; →07-26 = +470 (de-batched ≈ 273); →08-02 = **+270** (38.6/day); 08-02 → 08-08 = 1916 − 1707 = **+209 over 6 d = 34.8/day**. Ratio **34.8 / 38.6 = 0.903**.
- **Suspected in isolation** (a stock, i.e. a leading indicator of the confirmation pipeline): 773 (07-25) → 707 (08-02) → **595** (08-08). Ratio over the last 6 days **595 / 707 = 0.842**.

Three columns, all declining, ratios 0.879 / 0.903 / 0.842 — mean **0.875/week**. Last week's forecast rested on a *plateau* seen on two columns; this week the same columns show a modest **decline**, and a third (isolation beds) independently agrees.

**Countervailing signal — the alert footprint is still growing, but more slowly.** Under-investigation 12 010 (07-25) → 14 673 (08-05) = ×1.222 in 11 days ≈ **1.14/week**, versus ≈1.17–1.20/week measured last run. Additionally the 2026-08-02 value was revised *down* 14 466 → 14 050 (§1), so part of last week's apparent alert-growth was ingest noise. A large unresolved alert pool (14 673) still means confirmed incidence may be censored by lab/investigation capacity rather than genuinely falling — so I do not adopt the full 0.875 decline.

Blending the four measured weekly ratios (0.879, 0.903, 0.842, 1.14) gives **0.941**; I adopt **g = 0.95** for the hazard growth term, shading the blend slightly toward 1.0 because (i) the 07-22 batch precedent shows retrospective reconciliations can erase an apparent decline, and (ii) the three-day reporting hole sits inside the measurement window.

### 4.2 Uganda (authoritative: Uganda MoH dashboard)

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21**; daily series flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-08-08 − 2026-06-21 = **48 days** nominally case-free.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` 2482.
- PoE activity measurable: `travellers_screened` **5465**; `inbound_travellers` 2105; `outbound_travellers` 1714.

**Staleness now confirmed, not merely suspected (change from last run).** The 2026-07-28 snapshot row remains byte-identical to the 2026-07-21 row on all 15 fields, including strictly monotone counters (`total_persons_tested` 2482, `travellers_screened` 5465, `total_alerts` 604, `contacts_listed_all_time` 831). Decisively, `dashboard_updated_relative` moved from **"Updated 7 days ago"** (2026-08-04 run) to **"Updated 10 days ago"** while `dashboard_as_of_date` stayed at **2026-07-28** — i.e. the dashboard has **not refreshed at all** in the intervening week; both runs point back to the same 2026-07-28 publication, whose content duplicates 2026-07-21. Uganda's last *independently verified* evidence date is therefore **2026-07-21**, now **18 days before the anchor** and **21 days before `forecast_date`**. Consequences: (i) the "48 days case-free" figure is only verified for 30 of those days; (ii) the "chains closed" inference that discounts Kenya's and Tanzania's Uganda-mediated hazard is weaker than it looks; (iii) I therefore do **not** cut Kenya or Tanzania further this week despite the DRC decline.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard is not tracking DRC's burden upward.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1048 (2026-06-21). DRC's cumulative count has since quadrupled (1048 → 4209) with **zero** further importations recorded into Uganda and no other neighbour appearing anywhere in this repository. The single observed country-onset event sits at cumulative case ~13 of 4209 = the first **0.31 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.003. **The intensity-proportional model over-predicts**; the true relationship is saturating (index-cluster geography, PoE interdiction, and/or under-detection abroad). This is the standing basis for shading the level down.
4. **Uganda's chains were closed as of the last verified snapshot** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up) — but that snapshot is 2026-07-21 (§4.2), so the suppression it implies for Kenya/Tanzania is credited only partially.
5. **DRC's epidemic has begun to decline on three independent columns** (§4.1). Lower incidence ⇒ fewer infectious travellers ⇒ lower export hazard, which is the main reason this run's level falls again.

**Indirect (weak) evidence on the other 9 neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (SitRep n.85 of 2026-08-07 attempted this run). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-08-08 (anchor) = **86 days = 12.286 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 × 12.286 = **110.57 country-weeks**.
- Naive average hazard = 1 / 110.57 = **0.009044 per country-week** (prior run: 1 / 102.9 = 0.00972; the denominator grew 7.7 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-08-08 = 47 days = 6.714 weeks × 9 neighbours = **60.43 country-weeks with zero onsets**, spanning the outbreak's highest-incidence period.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 60.43 = **0.00827/country-week**.
- Rule-of-three 95 % upper bound: 3 / 60.43 = **0.0497/country-week**.
- Consistency of candidate means with the null, P(0 events) = exp(−60.43 λ̄): at λ̄ = 0.01156 → exp(−0.6986) = **0.497** (comfortable); at λ̄ = 0.0144 (last run) → exp(−0.870) = **0.419** (still fine); at λ̄ = 0.030 → exp(−1.813) = **0.163** (unlikely).

### 5.2 Scaling to current epidemic intensity

Mean weekly confirmed incidence over the whole window = 4209 / 12.286 = **342.5/week**. Current weekly incidence = the 6-day rate to the anchor scaled to 7 days: 407 / 6 × 7 = **474.8/week**. Ratio = 474.8 / 342.5 = **1.386** (prior run: 540 / 332.6 = 1.624).

Hazard ∝ incidence ⇒ current average neighbour hazard = 0.009044 × 1.386 = **0.012535/country-week**. Σ over 9 neighbours = **0.11282**.

I apply a **×0.92 shade** → **Σλ = 0.104** (mean **0.01156/country-week**).
- *Reasons to shade down:* the timing argument in §4.3.3 (the intensity-proportional model demonstrably over-predicts); 7.7 further zero-onset country-weeks; PoE screening operating at scale (5465 travellers screened) and alert verification at 594 / 604.
- *Reasons the shade is only 8 %:* the alert pool is still 14 673 and still growing ~1.14/week, so confirmed incidence may be lab-censored; Uganda's dashboard is confirmed stale (§4.2) so a recent Ugandan or third-country importation could be unobserved rather than absent; the in-repo underreporting nowcast (`reasoning/2026-08-04_underreporting.md`, in-repo derived, not raw data) puts DRC case reporting at r_c ≈ 0.50, i.e. true incidence possibly ~950/week — but that factor largely cancels in the *ratio* 474.8 / 342.5 because it applies to numerator and denominator alike, so it is used as a direction check only, never as a multiplier.

**Revision versus the prior run, itemised:**

| Component | 2026-08-04 run | This run | Why |
|---|---|---|---|
| Base-rate hazard | 1 / 102.9 = 0.00972 | 1 / 110.57 = **0.009044** | +7.7 event-free country-weeks |
| Current / mean intensity ratio | 540 / 332.6 = 1.624 | 474.8 / 342.5 = **1.386** | measured incidence fell 77.1 → 67.8 cases/day |
| Shade for countervailing evidence | ×0.914 | **×0.92** | shaded marginally *less*: alert pool still 14 673, and the 08-02 alert figure was revised down, showing ingest noise both ways |
| **λ̄** | 0.0144 | **0.01156** | net −20 % |
| **Σλ** | 0.130 | **0.104** | as above |
| Weekly hazard growth g | 1.05 (plateau) | **0.95** (decline) | three columns declining (0.879 / 0.903 / 0.842), one counter-signal at 1.14 → blend 0.941, shaded to 0.95 |
| In-flight term at +1 | 0.30 λ | **0.28 λ** | two more event-free weeks and falling incidence, partly offset by a 3-day anchor→forecast gap and the 08-05…08-07 reporting hole |
| **H₄** | 4.610 | **4.012** | consequence of g and the longer/actual horizon windows |

This is an update on measured facts (a decline on three columns, a lower incidence level, more event-free exposure), not drift. **It reverses if DRC's weekly increment resumes growth** — see §8.

### 5.3 Per-neighbour weekly hazards λ

The *level* (Σλ = 0.104) is evidence-calibrated above. The *relative ordering* rests on (a) the evidence-based inference that active transmission has been close enough to DRC's **eastern** border to export 15 cases into Uganda, so other eastern-flank neighbours inherit elevated proximity risk; and (b) **structural priors (SP)** on crossing volumes, border porosity, corridor type and neighbour response capacity. Nothing in the new data re-ranks any neighbour, so the prior run's shares are retained and rescaled by 0.104 / 0.130 = **0.80** exactly.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.0248 | E: shares DRC's eastern border — the same flank that exported 15 cases to Uganda. **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa; dense peri-urban populations both sides. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.0192 | E: borders *both* source countries (DRC's north-east and Uganda). **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.0168 | E: eastern-flank neighbour (South Kivu side). **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.0112 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank the Uganda importations implicate. |
| **Central African Republic** | 0.0088 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). Remote from the eastern flank. |
| **Tanzania** | 0.0072 | E: borders both source countries. **SP:** the DRC frontier is Lake Tanganyika (boat traffic, Kigoma) — a lower-volume, slower corridor than a road border; the Uganda-mediated route was quiet at last verified snapshot, but that snapshot is 18 days pre-anchor (§4.2), so no further cut. |
| **Kenya** | 0.0064 | E: no DRC land border; adjacency is via Uganda, whose chains were extinguished at the last *verified* snapshot (0 active contacts, 0 admissions) — this caps Kenya's land-route hazard, but staleness prevents cutting further. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab capacity means an importation would be detected. |
| **Zambia** | 0.0056 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul, and far from the eastern flank; decent surveillance. |
| **Angola** | 0.0040 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.1040** | mean **0.01156**/country-week, matching §5.2 |

### 5.4 Cumulative hazard multiplier by horizon

Because the horizon windows are 8/15/22/29 days from the anchor (= 1.1429 / 2.1429 / 3.1429 / 4.1429 weeks) and the hazard now *decays* at g = 0.95/week, I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1) / ln g`, with ln 0.95 = **−0.051293**.

- t₁ = 1.142857: exponent −0.058621 → g^t = 0.943064 → A₁ = (−0.056936)/(−0.051293) = **1.11000**
- t₂ = 2.142857: exponent −0.109914 → g^t = 0.895911 → A₂ = (−0.104089)/(−0.051293) = **2.02926**
- t₃ = 3.142857: exponent −0.161207 → g^t = 0.851116 → A₃ = (−0.148884)/(−0.051293) = **2.90221**
- t₄ = 4.142857: exponent −0.212500 → g^t = 0.808560 → A₄ = (−0.191440)/(−0.051293) = **3.73230**

Plus a one-off **in-flight term of 0.28** (an importation may already have crossed before `forecast_date` and surface in week +1: 21-day incubation, a 3-day anchor→forecast gap, the 08-05…08-07 DRC reporting hole, and 14 673 pending DRC alerts):

- H₁ = 0.28 + 1.11000 = **1.3900**
- H₂ = 0.28 + 2.02926 = **2.3093**
- H₃ = 0.28 + 2.90221 = **3.1822**
- H₄ = 0.28 + 3.73230 = **4.0123**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6.

Worked example, **Rwanda +4**: x = 4.0123 × 0.0248 = 0.099505; p = 0.099505 − 0.004950 + 0.000164 − 0.000004 = **0.094715 → 0.09**.
Worked example, **South Sudan +4**: x = 4.0123 × 0.0192 = 0.077036; p = 0.077036 − 0.002968 + 0.000076 − 0.000002 = **0.074143 → 0.07**.
Worked example, **Angola +1**: x = 1.3900 × 0.0040 = 0.005560; p = 0.005560 − 0.0000155 = **0.005545 → 0.01**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.0248 | 0.03389→**0.03** | 0.05566→**0.06** | 0.07589→**0.08** | 0.09472→**0.09** |
| South Sudan | 0.0192 | 0.02634→**0.03** | 0.04337→**0.04** | 0.05927→**0.06** | 0.07414→**0.07** |
| Burundi | 0.0168 | 0.02308→**0.02** | 0.03805→**0.04** | 0.05206→**0.05** | 0.06519→**0.07** |
| Republic of the Congo | 0.0112 | 0.01545→**0.02** | 0.02553→**0.03** | 0.03501→**0.04** | 0.04394→**0.04** |
| Central African Republic | 0.0088 | 0.01216→**0.01** | 0.02012→**0.02** | 0.02762→**0.03** | 0.03469→**0.03** |
| Tanzania | 0.0072 | 0.00996→**0.01** | 0.01649→**0.02** | 0.02265→**0.02** | 0.02848→**0.03** |
| Kenya | 0.0064 | 0.00886→**0.01** | 0.01467→**0.01** | 0.02016→**0.02** | 0.02535→**0.03** |
| Zambia | 0.0056 | 0.00775→**0.01** | 0.01285→**0.01** | 0.01766→**0.02** | 0.02222→**0.02** |
| Angola | 0.0040 | 0.00555→**0.01** | 0.00919→**0.01** | 0.01265→**0.01** | 0.01592→**0.02** |

Implied expected number of neighbour onsets over the four weeks = H₄ · Σλ = 4.0123 × 0.104 = **0.417** ("about 0.4 neighbour onsets expected"), down from 0.60 last run and 1.01 two runs ago.

## 6. Local transmission

**Conditional q = P(≥1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, and its case series has been flat at 20 since 2026-06-21 — contact tracing *did* terminate the chains. Nothing in the new data moves this estimate, so the prior run's q vector is retained (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| Rwanda, Kenya | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k (SP).** Local transmission requires an importation *plus* roughly one serial interval (~1–2 weeks) *plus* laboratory confirmation of the second-generation case, so local transmission by +k depends on importations that occurred well before +k. This run's windows (8/15/22/29 days) are one day longer than the prior run's (7/14/21/28), giving marginally more time for a second generation to appear and be confirmed, so the prior vector is nudged up by one notch: **f₁ = 0.32, f₂ = 0.51, f₃ = 0.66, f₄ = 0.76.**

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.76 = 0.342 < 1 guarantees p_local ≤ p_imported at every cell.

Worked example, **South Sudan +4**: 0.074143 × 0.45 × 0.76 = 0.074143 × 0.342 = **0.025357 → 0.03**.
Worked example, **Rwanda +4**: 0.094715 × 0.26 × 0.76 = 0.094715 × 0.1976 = **0.018716 → 0.02**.
Worked example, **Kenya +1**: 0.008857 × 0.26 × 0.32 = 0.008857 × 0.0832 = **0.000737 → 0.01** (floor; see disclosure).

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.00379→**0.01** | 0.00995→**0.01** | 0.01760→**0.02** | 0.02536→**0.03** |
| Burundi | 0.42 | 0.00310→**0.01** | 0.00815→**0.01** | 0.01443→**0.01** | 0.02081→**0.02** |
| Rwanda | 0.26 | 0.00282→**0.01** | 0.00738→**0.01** | 0.01302→**0.01** | 0.01872→**0.02** |
| Republic of the Congo | 0.38 | 0.00188→**0.01** | 0.00495→**0.01** | 0.00878→**0.01** | 0.01269→**0.01** |
| Central African Republic | 0.45 | 0.00175→**0.01** | 0.00462→**0.01** | 0.00820→**0.01** | 0.01187→**0.01** |
| Tanzania | 0.35 | 0.00112→**0.01** | 0.00294→**0.01** | 0.00523→**0.01** | 0.00758→**0.01** |
| Zambia | 0.35 | 0.00087→**0.01** | 0.00229→**0.01** | 0.00408→**0.01** | 0.00591→**0.01** |
| Kenya | 0.26 | 0.00074→**0.01** | 0.00195→**0.01** | 0.00346→**0.01** | 0.00501→**0.01** |
| Angola | 0.38 | 0.00067→**0.01** | 0.00178→**0.01** | 0.00317→**0.01** | 0.00460→**0.01** |

**Rounding-floor disclosure.** The genuine `local_transmission` values span 0.0007–0.0254. At 2 dp, 32 of the 36 cells collapse onto a common **0.01 floor**, which overstates the smallest (Angola +1 = 0.00067) by ~15× and erases real differentiation. I report 0.01 rather than 0.00 per the instruction to avoid degenerate values, and `ANY_NEIGHBOUR` is computed from the **unrounded** values so the floor does not propagate into the aggregate. The same applies, less severely, to `imported_case` ties at 2 dp (e.g. Tanzania 0.02848 and Kenya 0.02535 both print 0.03 at +4); the unrounded ordering is strict everywhere.

## 7. ANY_NEIGHBOUR aggregate

**Stated assumption:** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and then rounded. This is an approximation: the true risks are **positively correlated**, since they share one driver (DRC's epidemic intensity and its geography), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ), Σλ = 0.104.

- +1: 1.3900 × 0.104 = 0.144560; e^− = 1 − 0.144560 + 0.010449 − 0.000503 + 0.0000182 − 0.0000005 = 0.865404 → ANY = 0.134596 → **0.13**
- +2: 2.3093 × 0.104 = 0.240167; e^− = e^−0.25 × e^0.009833 = 0.778801 × 1.009881 = 0.786497 → ANY = 0.213503 → **0.21**
- +3: 3.1822 × 0.104 = 0.330949; e^− = e^−0.33 × e^−0.000949 = 0.718924 × 0.999051 = 0.718242 → ANY = 0.281758 → **0.28**
- +4: 4.0123 × 0.104 = 0.417279; e^− = e^−0.4 × e^−0.017279 = 0.670320 × 0.982869 = 0.658836 → ANY = 0.341164 → **0.34**

Bounds check against the **reported (rounded)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.03 | 0.13 | 0.15 | OK |
| +2 | 0.06 | 0.21 | 0.24 | OK |
| +3 | 0.08 | 0.28 | 0.33 | OK |
| +4 | 0.09 | 0.34 | 0.40 | OK |

(+1 also checks against unrounded values: Σ = 0.143021 ≥ ANY 0.134596 ≥ max 0.033885.)

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.016736, Σp² = 0.0000415 → ln∏ = −0.0167568 → ∏ = 0.983383 → ANY = 0.016617 → **0.02**
- +2: Σp = 0.044015, Σp² = 0.00028668 → ln∏ = −0.0441593 → ∏ = 0.956801 → ANY = 0.043199 → **0.04**
- +3: Σp = 0.077983, Σp² = 0.00089810, Σp³/3 = 0.0000041 → ln∏ = −0.0784362 → ∏ = 0.924561 → ANY = 0.075439 → **0.08**
- +4: Σp = 0.112529, Σp² = 0.00186659, Σp³/3 = 0.0000122 → ln∏ = −0.1134745 → ∏ = 0.892727 → ANY = 0.107273 → **0.11**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.02 | 0.09 | OK |
| +2 | 0.01 | 0.04 | 0.09 | OK |
| +3 | 0.02 | 0.08 | 0.10 | OK |
| +4 | 0.03 | 0.11 | 0.13 | OK |

ANY(local) ≤ ANY(imported) at every horizon: 0.02 ≤ 0.13; 0.04 ≤ 0.21; 0.08 ≤ 0.28; 0.11 ≤ 0.34. OK.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, Sunday-to-Sunday, de-batched). The decline (77.1 → 67.8 cases/day) is the single fact that drove this run's cut, and it is measured across a three-day reporting hole. A clean week back above ~600 confirmed would restore g ≥ 1.05 and push the +4 `ANY_NEIGHBOUR` imported figure back toward ~0.45; a second clean declining week would justify moving λ̄ toward the recent-window-only 0.0083.
2. **Repair of the 08-05 / 08-06 / 08-07 gap** — specifically whether SitRep n.83–85 values land as confirmed-case figures and whether the malformed 2026-08-06 row (5 / 53 / 3 / 4 / 2) is corrected. If the repaired series shows the missing days were high, the measured decline evaporates.
3. **`national_suspected_cases_under_investigation`** (14 673 at 2026-08-05, growth slowing to ~1.14/week; the 08-02 value was revised down 14 466 → 14 050). Continued growth alongside falling confirmations means the decline is a lab/investigation ceiling, and the export hazard is being *under*-measured.
4. **`national_suspected_cases_in_isolation`** (595, −23 % off the 773 peak). Sustained decline is the cleanest corroboration of a genuine turn; a renewed rise would reverse this run's cut.
5. **Uganda's dashboard actually refreshing.** `dashboard_as_of_date` has been stuck at 2026-07-28 across two runs while `dashboard_updated_relative` slid 7 → 10 days. Until it refreshes, the 48-day case-free run is verified only to 2026-07-21, and Kenya's/Tanzania's Uganda-mediated discount stays capped.
6. **Uganda's flat line at 20 breaking**, or `active_contacts_under_follow_up` returning above 0 — either would reopen the eastern export corridor and restore Kenya's and Tanzania's Uganda-mediated hazard.
7. **A new `data/processed/<country>/` folder appearing in the pipeline** — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
8. **Publication of DRC subnational (provincial / health-zone) data.** Still the single highest-value missing input; it would convert most of §5.3's ordering from structural prior into evidence.

## 9. Key uncertainties

1. **No subnational DRC data exists in this repository.** The entire cross-neighbour *ordering* — which is what separates Rwanda's 0.09 from Angola's 0.02 at +4 — rests on the Uganda-importation inference (eastern flank implicated) plus **structural priors** on crossing volumes and porosity. If DRC's active transmission is in fact concentrated in the west (Kinshasa / Kongo Central) or north, Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/Burundi over-forecast. This remains the dominant uncertainty.
2. **The measured decline spans a three-day reporting hole** (08-05, 08-06 malformed, 08-07 empty). The 6-day rate 67.8/day could be an artefact of incomplete reporting; the 07-22 batch (+369 cases in one day) is direct in-repo precedent for a retrospective reconciliation erasing an apparent decline. This is the most fragile judgment in this run and the reason g was set to 0.95 rather than the measured 0.875.
3. **Falling confirmations with a still-growing alert pool remains ambiguous** (real turn vs lab ceiling). I split the difference; a reader who believes the ceiling story should scale every λ up by ~1.2–1.4×.
4. **Uganda's dashboard is confirmed stale** (§4.2). Uganda's true state after 2026-07-21 is unverified, so both the zero-further-importation run and the "chains closed" inference (which discounts Kenya and Tanzania) are weaker than they appear, and a Ugandan resurgence could already be unobserved.
5. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. Both directions are folded into a single λ, conflating two distinct processes.
6. **q = 0.333 rests on one country and 15 importations.** The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
7. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
8. **No WHO regional risk assessment, IHR/PoE policy document, vaccine-deployment record, or mobility/displacement dataset is in this repository.** The only *evidence* proxy for PoE intensity and preparedness is Uganda's screening counters (5465 screened; 2105 inbound / 1714 outbound); all further preparedness differentiation is a **structural prior**.
9. **The `local_transmission` 0.01 floor** (§6) means 32 of 36 neighbour cells carry a resolution artefact rather than a meaningful 0.01 estimate.
10. **Anchor mismatch between source countries.** The single `anchor_date` 2026-08-08 is DRC's; Uganda-derived quantities are as of 2026-07-21 (verified) / 2026-07-28 (as-published). Uganda's evidence is therefore up to 18 days older than DRC's.
11. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and so pulls the base rate down slightly.

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly. OK
- All probabilities ∈ [0, 1], reported to 2 dp, none 0.00 or 1.00 (range 0.01–0.34). OK
- Non-decreasing +1 → +4 for all 20 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (ties only where the local value sits at the 0.01 floor against an imported value of 0.01: CAR/Tanzania/Kenya/Zambia/Angola at +1, Kenya/Zambia/Angola at +2, Angola at +3; strict in the unrounded values everywhere). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables), checked against rounded and, at +1/+4, unrounded values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC;Uganda` on every row; `anchor_date` = 2026-08-08 on every row; `days_from_anchor` = 8/15/22/29 matching +1/+2/+3/+4 (horizon_dates 2026-08-16 / 08-23 / 08-30 / 09-06). OK
- **DRC and Uganda never appear as `neighbour_country`.** OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP / structural prior**. OK
- Malformed 2026-08-06 DRC row excluded and documented (§1); matching-date revision of the 2026-08-02 alert count reconciled in favour of the later INSP harmonised value (§1). OK
