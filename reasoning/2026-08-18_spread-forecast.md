# Cross-border spillover forecast — BDBV 2026 outbreak (sources: DRC + Uganda)

- **forecast_date:** 2026-08-18 (Tuesday; supplied by run context — no clock available)
- **anchor_date:** 2026-08-15 (latest reliable affected-country data point; DRC INSP daily series, SitRep n.93)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-08-18.csv` (80 data rows + header; no `_v2` suffix — `forecasts/spread/` contained only 2026-07-28, 2026-08-04 and 2026-08-11 before this run)
- **Prior companion:** `reasoning/2026-08-11_spread-forecast.md` — used as a **prior only**. Its structure (hazard model, per-neighbour shares, q vector) is reused where it was evidence-anchored; its *level* and its hazard-growth term are **reversed** on new measured data, itemised in §5.3. Not copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered, cumulative suspected, suspected in isolation, suspected under investigation; daily rows 2026-05-14 → **2026-08-15** (85 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date` / `latest_value`: confirmed cases **2026-08-11 = 4566**, confirmed deaths **2026-08-11 = 2128**, recovered **2026-08-11 = 918**, suspected in isolation **2026-08-11 = 570**, cumulative suspected **2026-08-04 = 270**, suspected under investigation **2026-08-04 = 13393**, suspected deaths 2026-07-11 = 91. Plus `insp_fallback` for **2026-08-15** (SitRep **n.93**, confirmed 4945 / deaths 2325 / recovered 1040) and `insp_gap_fallbacks` for 2026-08-12 (n.90), 2026-08-13 (n.91), 2026-08-14 (n.92), 2026-08-15 (n.93), and the older 07-12 / 07-14 / 07-21 / 07-24 / 08-05 / 08-06 entries |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28**; cumulative flat at **20** since **2026-06-21** (last new case) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields each: imported 15 / local 5, contacts, alerts, admissions, traveller screening |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 21 days ago"** (was "10 days ago" last run, "7 days ago" the run before), `case_series_end` 2026-07-28, `case_series_rows` 66, latest cumulative confirmed 20, latest persons tested 2482 |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log (3 rows, unchanged) — evidence the INSP ingestion pipeline actively revises/harmonises the series |
| `reasoning/2026-08-11_spread-forecast.md` | Prior companion: previous λ vector and shares, q vector, lag-attenuation vector f, and the previous level calibration (λ̄ = 0.01156, Σλ = 0.104, g = 0.95, H₄ = 4.012) |

**Authority / source-agreement check.** All DRC figures are INSP / national MoH (no aggregator anywhere in the chain), so there is **no MoH-vs-aggregator conflict to reconcile**. The GitHub per-column `latest_value`s agree exactly with the CSV rows on the matching date 2026-08-11 (4566 / 2128 / 918 / 570). Days 2026-08-12 → 2026-08-15 come from the direct-INSP SitRep fallback path (n.90–n.93) rather than the GitHub mirror; both are the same authority (INSP), and the fallback is the later publication, so it is used. I checked the earlier matching dates against last week's file: the 2026-08-02 `under_investigation` value is **14 050** in both this and the previous harmonised ingest — last week's 14 466 → 14 050 revision has now settled. No new matching-date disagreement was found.

**Three data-integrity findings I act on:**

1. **The 2026-08-06 row is still malformed and is still excluded.** It reads confirmed = 5, deaths = 53, recovered = 3, suspected = 4, in isolation = 2 — a cumulative series cannot fall from 3973 to 5. `insp_gap_fallbacks` (SitRep n.84) shows the scraper matched the wrong grid cells. The row was **not** repaired this week, so leading indicator §8.2 of the prior run remains open.
2. **The 2026-08-12 / 08-13 / 08-14 rows carry a column mis-mapping in the deaths/recovered pair.** As ingested they read deaths = 634 / 749 / 777 and recovered = 2184 / 2214 / 2272. Deaths cannot fall from 2128 (08-11) to 634 and then return to 2325 (08-15); whereas 2184 / 2214 / 2272 sit **monotonically between** the two clean endpoints 2128 (08-11) and 2325 (08-15). I therefore read those three rows as deaths = 2184 / 2214 / 2272 with recovered missing (the 634 / 749 / 777 values fall squarely inside the recent `suspected_cases_in_isolation` range 570–716 and are most likely that tile). **Because this is an inference, I do not use those three days directly**: every death-based rate below is computed between the two clean, unambiguous endpoints 2026-08-11 (2128) and 2026-08-15 (2325), plus 2026-08-09 (2011), so no conclusion depends on resolving the mis-mapping.
3. **The confirmed-case column is clean and complete for 2026-08-08 → 2026-08-15** (4209, 4381, 4449, 4566, 4665, 4727, 4843, 4945 — strictly increasing, eight consecutive days). This is the first fully unbroken week in the series since mid-July and is the backbone of this run's revision.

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

Weekday anchor without a clock: `numerical_data_uganda_metadata.json` states 2026-07-28 was a **Tuesday**, so 08-04, 08-11 and **08-18 = `forecast_date`** are Tuesdays, and the Sundays are 08-02, 08-09, 08-16, 08-23, 08-30, 09-06, 09-13. This is corroborated internally: `dashboard_updated_relative` = "Updated 21 days ago" against `dashboard_as_of_date` 2026-07-28 gives exactly 2026-07-28 + 21 d = **2026-08-18**, confirming the forecast date and the calendar. The reporting week ends **Sunday** (consistent with the three prior runs). Sunday 2026-08-16 falls *before* `forecast_date`, so the next four week-endings on/after 2026-08-18 are:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-08-15) |
|---|---|---|---|
| +1 | 2026-08-23 | Sunday | 8 |
| +2 | 2026-08-30 | Sunday | 15 |
| +3 | 2026-09-06 | Sunday | 22 |
| +4 | 2026-09-13 | Sunday | 29 |

Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-08-15

- Cumulative confirmed cases **4945**; confirmed deaths **2325**; recovered **1040**. Crude CFR = 2325 / 4945 = **47.0 %** (was 45.5 % at the 08-08 anchor).
- Suspected cases in isolation, last available 2026-08-11 = **570**; recent run 595 (08-08), 704 (08-09), 716 (08-10), 570 (08-11) — **noisy, no clear direction**. Last week's reading of a "−23 % decline off the 773 peak" does not survive the extra data points.
- Suspected cases under investigation: last available **14 673 (2026-08-05)** — **stale by 10 days**; no value has been ingested since.

**Sunday-to-Sunday confirmed-case increments, read off the daily series:**

| Week ending | Cumulative | Weekly increment | per day |
|---|---|---|---|
| 2026-07-05 | 1624 | — | — |
| 2026-07-12 | 1963 | +339 | 48.4 |
| 2026-07-19 | 2423 | +460 | 65.7 |
| 2026-07-26 | 3262 | +839 (batch-inflated; de-batched ≈ 551) | 119.9 (de-batched 78.7) |
| 2026-08-02 | 3802 | +540 | 77.1 |
| 2026-08-09 | 4381 | +579 | 82.7 |
| **2026-08-15 (Sat, 6 d)** | **4945** | **+564 over 6 d** | **94.0** |

> **Key new fact — last week's "turn" was a reporting artefact; DRC's confirmed incidence has resumed growth and is now at its outbreak record.** Last run measured 67.8 cases/day over 08-02 → 08-08 and cut the hazard on that basis, explicitly flagging (its §8.2, §9.2) that the 08-05 / 08-06 / 08-07 reporting hole could be hiding cases. It was: 08-08 → 08-09 jumped **+172** in one day, the largest single-day increment outside the 07-22 batch. The now-complete series gives **77.1 → 82.7 → 94.0 cases/day** over the last three weekly windows.

**Robustness of the rebound to how the hole is treated.** Because the +172 catch-up on 08-09 *raises* the starting point of the final window, the 94.0/day figure is if anything conservative. Two independent re-cuts confirm the direction:
- Ignoring 08-08 entirely: 08-04 (3973) → 08-09 (4381) = 408 / 5 d = **81.6/day**; 08-09 → 08-15 = **94.0/day**. Ratio **1.152**.
- Using only fully clean days: 08-11 (4566) → 08-15 (4945) = 379 / 4 d = **94.75/day**, matching the 6-day figure.
- Longer pre-hole baseline: 07-27 (3360) → 08-04 (3973) = 613 / 8 d = **76.6/day**.

So the sequence 76.6 → 81.6 → 94.0 holds however the hole is handled. Week-on-week ratios from the Sunday table: 82.7 / 77.1 = **1.073** and 94.0 / 82.7 = **1.137**; geometric mean over the two steps = (94.0 / 77.1)^0.5 = (1.2192)^0.5 = **1.104**.

**Independent confirmation on deaths (using only unambiguous endpoints, §1.2).** Weekly new confirmed deaths: → 08-02 = 1707 − 1437 = **+270** (38.6/day); → 08-09 = 2011 − 1707 = **+304** (43.4/day); 08-09 → 08-15 = 2325 − 2011 = **+314 over 6 d = 52.3/day**. Ratios **1.124** then **1.205**; geometric mean = (52.3 / 38.6)^0.5 = (1.3549)^0.5 = **1.164**. Deaths are accelerating faster than confirmations, which is the expected signature of a lagging indicator catching up to a rising incidence curve (and is inconsistent with a genuine epidemic turn).

**Recovered** also rising: 727 (08-02) → 869 (08-09) → 1040 (08-15), i.e. +142 then +171 over 6 d.

**Countervailing signal — the isolation stock.** `suspected_cases_in_isolation` 707 (08-02) → 570 (08-11) = ratio 0.806 over 9 days ≈ **0.85/week**. This is the one column pointing down, but the intervening values (595 / 704 / 716 / 570) are visibly noisy and no value exists at the anchor.

**Setting the hazard growth term g.** Weighting the three measured columns by how directly they proxy the export hazard (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2):
0.5 × 1.104 + 0.3 × 1.164 + 0.2 × 0.85 = 0.5520 + 0.3492 + 0.1700 = **1.071**.
I adopt **g = 1.08**, between the blend (1.071) and the case-only figure (1.104), and well below the death-based 1.164. Rationale for landing above the blend: the isolation stock is a *stock* with no anchor-date value and the highest measurement noise of the three; rationale for landing below the case-only figure: some of the measured acceleration is the 08-09 catch-up redistributing cases out of the hole. **This reverses last week's g = 0.95 on measured data, exactly as that run's §8.1 said it would.**

### 4.2 Uganda (authoritative: Uganda MoH dashboard)

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21**; daily series flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-08-15 − 2026-06-21 = **55 days** nominally case-free.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` 2482.
- PoE activity measurable: `travellers_screened` **5465**; `inbound_travellers` 2105; `outbound_travellers` 1714.

**Staleness has now worsened for a third consecutive run.** `dashboard_as_of_date` is still 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 days**. The 2026-07-28 snapshot remains byte-identical to the 2026-07-21 snapshot on all 15 fields, including strictly monotone counters (`total_persons_tested` 2482, `travellers_screened` 5465, `total_alerts` 604, `contacts_listed_all_time` 831), so Uganda's last *independently changing* evidence date is **2026-07-21 — now 25 days before the anchor and 28 days before `forecast_date`**. Consequences: (i) of the nominal 55 case-free days only 30 are content-verified; (ii) the "chains closed" inference that discounts Kenya's and Tanzania's Uganda-mediated hazard is weaker than ever; (iii) a *new* Ugandan importation or a third-country event occurring after 2026-07-21 would be **unobservable in this repository**. I therefore do not cut Kenya or Tanzania, and I count this staleness as a reason not to shade the overall level down further than §5.2 does.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard is not tracking DRC's burden upward — and the evidence for this has strengthened again.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1048 (2026-06-21). DRC's cumulative count has since risen **4.7×** (1048 → 4945) with **zero** further importations recorded into Uganda and no other neighbour appearing anywhere in this repository. The single observed country-onset event sits at cumulative case ~13 of 4945 = the first **0.26 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.0026. **The intensity-proportional model demonstrably over-predicts**; the true relationship is saturating (index-cluster geography, PoE interdiction, and/or under-detection abroad). This is the standing basis for shading the level down, and it justifies shading *harder* precisely when the intensity ratio rises (§5.2).
4. **Uganda's chains were closed as of the last content-changing snapshot** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up) — but that snapshot is 2026-07-21 (§4.2), so the suppression it implies for Kenya/Tanzania is credited only partially.
5. **DRC's epidemic is growing again on two of three columns**, at the highest confirmed incidence of the outbreak (§4.1). Higher incidence ⇒ more infectious travellers ⇒ higher export hazard. This is the main reason this run's level and growth term both rise.

**Indirect (weak) evidence on the other 9 neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (SitRep n.93 of 2026-08-15 was ingested this run). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-08-15 (anchor). Days: 17 (May) + 30 (Jun) + 31 (Jul) + 15 (Aug) = **93 days = 13.2857 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 × 13.2857 = **119.57 country-weeks**.
- Naive average hazard = 1 / 119.57 = **0.008363 per country-week** (prior runs: 0.00972, then 0.009044; the denominator grew 9.0 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-08-15 = 54 days = 7.714 weeks × 9 neighbours = **69.43 country-weeks with zero onsets**, spanning the outbreak's highest-incidence period.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 69.43 = **0.00720/country-week**.
- Rule-of-three 95 % upper bound: 3 / 69.43 = **0.0432/country-week**.
- Consistency of candidate means with the null, P(0 events) = exp(−69.43 λ̄): at λ̄ = 0.01257 (adopted) → exp(−0.8725) = **0.418** (comfortable); at λ̄ = 0.0148 (unshaded) → exp(−1.028) = **0.358** (still tolerable); at λ̄ = 0.030 → exp(−2.083) = **0.125** (unlikely).

### 5.2 Scaling to current epidemic intensity

Mean weekly confirmed incidence over the whole window = 4945 / 13.2857 = **372.2/week**. Current weekly incidence = the clean 6-day rate to the anchor scaled to 7 days: 564 / 6 × 7 = 94.0 × 7 = **658.0/week** (corroborated by the 4-day clean rate 379 / 4 × 7 = 663.3). Ratio = 658.0 / 372.2 = **1.768** (prior runs: 1.624, then 1.386).

Hazard ∝ incidence ⇒ current average neighbour hazard = 0.008363 × 1.768 = **0.014786/country-week**. Σ over 9 neighbours = **0.13307**.

I apply a **×0.85 shade** → **Σλ = 0.113** (mean **0.01257/country-week**). The shade is tightened from last run's ×0.92 on an explicit, coherent rule: **as the intensity ratio rises, the shade must tighten**, because each additional event-free week at higher incidence is direct evidence against the intensity-proportional scaling (§4.3.3).
- *Reasons to shade down (harder than last week):* the timing argument now sits at 0.26 % of integrated intensity (was 0.31 %); a 4.7× rise in DRC's cumulative burden has produced zero further country onsets; 9.0 further zero-onset country-weeks (recent-window exposure 60.43 → 69.43); PoE screening operating at scale (5465 travellers screened) and alert verification at 594 / 604.
- *Reasons the shade is not deeper still:* confirmed incidence is at its outbreak **record** and rising; Uganda's dashboard is 21 days stale so a recent Ugandan or third-country importation could be unobserved rather than absent (§4.2); the alert pool was 14 673 at 08-05 and has not been re-measured since, so confirmed incidence may additionally be lab-censored; the in-repo underreporting nowcast (`reasoning/2026-08-11_underreporting.md`, in-repo *derived*, not raw data) is used only as a direction check — a constant reporting fraction largely cancels in the **ratio** 658.0 / 372.2 and is never applied as a multiplier.

Per-neighbour λ (§5.3) rounded to 4 dp sum to **Σλ = 0.1131**, which is the value used in every aggregate below.

**Revision versus the prior run, itemised:**

| Component | 2026-08-11 run | This run | Why |
|---|---|---|---|
| Base-rate hazard | 1 / 110.57 = 0.009044 | 1 / 119.57 = **0.008363** | +9.0 event-free country-weeks |
| Current / mean intensity ratio | 474.8 / 342.5 = 1.386 | 658.0 / 372.2 = **1.768** | measured incidence rose 67.8 → 94.0 cases/day; the 67.8 was a hole artefact |
| Shade for countervailing evidence | ×0.92 | **×0.85** | tightened per the rule above: a higher intensity ratio with still-zero onsets means more saturation |
| **λ̄** | 0.01156 | **0.01257** | net +8.7 % |
| **Σλ** | 0.104 | **0.1131** | as above |
| Weekly hazard growth g | 0.95 (apparent decline) | **1.08** (growth resumed) | cases 1.104, deaths 1.164, isolation stock 0.85 → weighted blend 1.071, set to 1.08 |
| In-flight term at +1 | 0.28 | **0.30** | rising incidence raises the pre-anchor crossing hazard; 3-day anchor→forecast gap; 21-day incubation; Uganda dashboard 21 d stale; alert pool unmeasured since 08-05 |
| **H₄** | 4.012 | **5.179** | consequence of g > 1 |
| Expected neighbour onsets over 4 weeks | 0.417 | **0.586** | H₄ · Σλ |

This is an update on measured facts (a fully clean 8-day confirmed-case run showing renewed growth, corroborated by deaths), not drift. It is the *reversal* the prior run explicitly pre-registered as its leading indicator #1. **It would reverse again if the next clean week falls back below ~600 confirmed** — see §8.

### 5.3 Per-neighbour weekly hazards λ

The *level* (Σλ = 0.1131) is evidence-calibrated above. The *relative ordering* rests on (a) the evidence-based inference that active transmission has been close enough to DRC's **eastern** border to export 15 cases into Uganda, so other eastern-flank neighbours inherit elevated proximity risk; and (b) **structural priors (SP)** on crossing volumes, border porosity, corridor type and neighbour response capacity. **No new in-repo evidence re-ranks any neighbour this week** (the geography grep is still empty), so the prior run's shares are retained exactly and rescaled by 0.113 / 0.104 = **1.0865**.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.0269 | E: shares DRC's eastern border — the same flank that exported 15 cases to Uganda. **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa; dense peri-urban populations both sides. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.0209 | E: borders *both* source countries (DRC's north-east and Uganda). **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.0183 | E: eastern-flank neighbour (South Kivu side). **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.0122 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank the Uganda importations implicate. |
| **Central African Republic** | 0.0096 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). Remote from the eastern flank. |
| **Tanzania** | 0.0078 | E: borders both source countries. **SP:** the DRC frontier is Lake Tanganyika (boat traffic, Kigoma) — a lower-volume, slower corridor than a road border; the Uganda-mediated route was quiet at last verified snapshot, but that snapshot is now 25 days pre-anchor (§4.2), so no cut. |
| **Kenya** | 0.0070 | E: no DRC land border; adjacency is via Uganda, whose chains were extinguished at the last *content-changing* snapshot (0 active contacts, 0 admissions) — this caps Kenya's land-route hazard, but 25-day staleness prevents cutting further. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab capacity means an importation would be detected. |
| **Zambia** | 0.0061 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul, and far from the eastern flank; decent surveillance. |
| **Angola** | 0.0043 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.1131** | mean **0.01257**/country-week, matching §5.2 |

### 5.4 Cumulative hazard multiplier by horizon

The horizon windows are 8 / 15 / 22 / 29 days from the anchor (= 1.142857 / 2.142857 / 3.142857 / 4.142857 weeks) and the hazard now *grows* at g = 1.08/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1) / ln g`, with ln 1.08 = 0.08 − 0.0032 + 0.00017067 − 0.00001024 + … = **0.0769610**.

- t₁ = 1.142857: exponent 0.0879554 → g^t = 1.0919394 → A₁ = 0.0919394 / 0.0769610 = **1.19462**
- t₂ = 2.142857: exponent 0.1649164 → g^t = 1.1792944 → A₂ = 0.1792944 / 0.0769610 = **2.32961**
- t₃ = 3.142857: exponent 0.2418774 → g^t = 1.2736381 → A₃ = 0.2736381 / 0.0769610 = **3.55558**
- t₄ = 4.142857: exponent 0.3188384 → g^t = 1.3755289 → A₄ = 0.3755289 / 0.0769610 = **4.87947**

Plus a one-off **in-flight term of 0.30** (an importation may already have crossed before `forecast_date` and surface in week +1: up-to-21-day incubation, a 3-day anchor→forecast gap, the still-unmeasured DRC alert pool since 08-05, and Uganda's 21-day-stale dashboard). Raised from 0.28 because a *rising* incidence curve puts more infectious-traveller mass immediately before the anchor than a falling one:

- H₁ = 0.30 + 1.19462 = **1.49462**
- H₂ = 0.30 + 2.32961 = **2.62961**
- H₃ = 0.30 + 3.55558 = **3.85558**
- H₄ = 0.30 + 4.87947 = **5.17947**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24.

Worked example, **Rwanda +4**: x = 5.17947 × 0.0269 = 0.1393277; p = 0.1393277 − 0.0097061 + 0.0004508 − 0.0000157 + 0.0000004 = **0.1300571 → 0.13**.
Worked example, **South Sudan +4**: x = 5.17947 × 0.0209 = 0.1082509; p = 0.1082509 − 0.0058591 + 0.0002114 − 0.0000057 + 0.0000001 = **0.1025976 → 0.10**.
Worked example, **Angola +1**: x = 1.49462 × 0.0043 = 0.0064269; p = 0.0064269 − 0.0000207 = **0.0064062 → 0.01**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.0269 | 0.03941→**0.04** | 0.06829→**0.07** | 0.09852→**0.10** | 0.13006→**0.13** |
| South Sudan | 0.0209 | 0.03075→**0.03** | 0.05348→**0.05** | 0.07742→**0.08** | 0.10260→**0.10** |
| Burundi | 0.0183 | 0.02698→**0.03** | 0.04698→**0.05** | 0.06813→**0.07** | 0.09043→**0.09** |
| Republic of the Congo | 0.0122 | 0.01807→**0.02** | 0.03157→**0.03** | 0.04595→**0.05** | 0.06123→**0.06** |
| Central African Republic | 0.0096 | 0.01425→**0.01** | 0.02493→**0.02** | 0.03634→**0.04** | 0.04851→**0.05** |
| Tanzania | 0.0078 | 0.01159→**0.01** | 0.02030→**0.02** | 0.02963→**0.03** | 0.03959→**0.04** |
| Kenya | 0.0070 | 0.01041→**0.01** | 0.01824→**0.02** | 0.02663→**0.03** | 0.03561→**0.04** |
| Zambia | 0.0061 | 0.00908→**0.01** | 0.01591→**0.02** | 0.02324→**0.02** | 0.03110→**0.03** |
| Angola | 0.0043 | 0.00641→**0.01** | 0.01124→**0.01** | 0.01644→**0.02** | 0.02203→**0.02** |

Implied expected number of neighbour onsets over the four weeks = H₄ · Σλ = 5.17947 × 0.1131 = **0.586** ("about 0.6 neighbour onsets expected"), up from 0.417 last run, level with the 0.60 of 2026-08-04, still below the 1.01 of 2026-07-28.

## 6. Local transmission

**Conditional q = P(≥1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, and its case series has been flat at 20 since 2026-06-21 — contact tracing *did* terminate the chains. Nothing in the new data moves this estimate (Uganda's snapshot has not changed since 2026-07-21), so the prior run's q vector is retained (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| Rwanda, Kenya | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k (SP).** Local transmission requires an importation *plus* roughly one serial interval (~1–2 weeks) *plus* laboratory confirmation of the second-generation case, so local transmission by +k depends on importations that occurred well before +k. The windows are the same length as last week (8/15/22/29 days), but the hazard now **grows** rather than decays, which shifts importation mass *later* inside each window and leaves less time for a second generation to appear and be confirmed. I therefore nudge the prior vector down one notch: **f₁ = 0.31, f₂ = 0.50, f₃ = 0.65, f₄ = 0.75** (prior run: 0.32 / 0.51 / 0.66 / 0.76).

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.75 = 0.3375 < 1 guarantees p_local ≤ p_imported at every cell.

Worked example, **South Sudan +4**: 0.1025976 × 0.45 × 0.75 = 0.1025976 × 0.3375 = **0.0346267 → 0.03**.
Worked example, **Rwanda +4**: 0.1300571 × 0.26 × 0.75 = 0.1300571 × 0.195 = **0.0253611 → 0.03**.
Worked example, **Kenya +1**: 0.0104078 × 0.26 × 0.31 = 0.0104078 × 0.0806 = **0.0008389 → 0.01** (floor; see disclosure).

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.00429→**0.01** | 0.01203→**0.01** | 0.02265→**0.02** | 0.03463→**0.03** |
| Burundi | 0.42 | 0.00351→**0.01** | 0.00987→**0.01** | 0.01860→**0.02** | 0.02849→**0.03** |
| Rwanda | 0.26 | 0.00318→**0.01** | 0.00888→**0.01** | 0.01665→**0.02** | 0.02536→**0.03** |
| Republic of the Congo | 0.38 | 0.00213→**0.01** | 0.00600→**0.01** | 0.01135→**0.01** | 0.01745→**0.02** |
| Central African Republic | 0.45 | 0.00199→**0.01** | 0.00561→**0.01** | 0.01063→**0.01** | 0.01637→**0.02** |
| Tanzania | 0.35 | 0.00126→**0.01** | 0.00355→**0.01** | 0.00674→**0.01** | 0.01039→**0.01** |
| Zambia | 0.35 | 0.00098→**0.01** | 0.00278→**0.01** | 0.00529→**0.01** | 0.00816→**0.01** |
| Kenya | 0.26 | 0.00084→**0.01** | 0.00237→**0.01** | 0.00450→**0.01** | 0.00694→**0.01** |
| Angola | 0.38 | 0.00075→**0.01** | 0.00214→**0.01** | 0.00406→**0.01** | 0.00628→**0.01** |

**Rounding-floor disclosure.** The genuine `local_transmission` values span 0.00075–0.0346. At 2 dp, 26 of the 36 cells collapse onto a common **0.01 floor**, which overstates the smallest (Angola +1 = 0.00075) by ~13× and erases real differentiation. I report 0.01 rather than 0.00 per the instruction to avoid degenerate values, and `ANY_NEIGHBOUR` is computed from the **unrounded** values so the floor does not propagate into the aggregate. The same applies, less severely, to `imported_case` ties at 2 dp (e.g. Tanzania 0.03959 and Kenya 0.03561 both print 0.04 at +4); the unrounded ordering is strict everywhere.

## 7. ANY_NEIGHBOUR aggregate

**Stated assumption:** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and then rounded. This is an approximation: the true risks are **positively correlated**, since they share one driver (DRC's epidemic intensity and its geography), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ), Σλ = 0.1131.

- +1: 1.49462 × 0.1131 = 0.1690416; e^− = 1 − 0.1690416 + 0.0142875 − 0.0008049 + 0.0000340 − 0.0000011 = 0.8444739 → ANY = 0.1555261 → **0.16**
- +2: 2.62961 × 0.1131 = 0.2974089; e^− = e^−0.3 × e^0.0025911 = 0.7408182 × 1.0025945 = 0.7427402 → ANY = 0.2572598 → **0.26**
- +3: 3.85558 × 0.1131 = 0.4360661; e^− = e^−0.4 × e^−0.0360661 = 0.6703200 × 0.9645765 = 0.6465751 → ANY = 0.3534249 → **0.35**
- +4: 5.17947 × 0.1131 = 0.5857980; e^− = e^−0.6 × e^0.014202 = 0.5488116 × 1.0143033 = 0.5566615 → ANY = 0.4433385 → **0.44**

Bounds check against the **reported (rounded)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.04 | 0.16 | 0.17 | OK |
| +2 | 0.07 | 0.26 | 0.29 | OK |
| +3 | 0.10 | 0.35 | 0.44 | OK |
| +4 | 0.13 | 0.44 | 0.56 | OK |

(+1 also checks against unrounded values: Σ = 0.1669388 ≥ ANY 0.1555261 ≥ max 0.0394079.)

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.0189313, Σp²/2 = 0.0000268 → ln∏ = −0.0189581 → ∏ = 0.9812205 → ANY = 0.0187795 → **0.02**
- +2: Σp = 0.0532291, Σp²/2 = 0.0002095 → ln∏ = −0.0534386 → ∏ = 0.9479641 → ANY = 0.0520359 → **0.05**
- +3: Σp = 0.1004608, Σp²/2 = 0.0007440, Σp³/3 = 0.0000090 → ln∏ = −0.1012138 → ∏ = 0.9037399 → ANY = 0.0962601 → **0.10**
- +4: Σp = 0.1540746, Σp²/2 = 0.0017443, Σp³/3 = 0.0000310 → ln∏ = −0.1558499 → ∏ = 0.8556876 → ANY = 0.1443124 → **0.14**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.02 | 0.09 | OK |
| +2 | 0.01 | 0.05 | 0.09 | OK |
| +3 | 0.02 | 0.10 | 0.12 | OK |
| +4 | 0.03 | 0.14 | 0.17 | OK |

ANY(local) ≤ ANY(imported) at every horizon: 0.02 ≤ 0.16; 0.05 ≤ 0.26; 0.10 ≤ 0.35; 0.14 ≤ 0.44. OK.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, Sunday-to-Sunday). The rebound to 94.0 cases/day is the single fact that drove this run's increase. A clean week ending 2026-08-23 below ~600 confirmed (≈ 86/day) would pull g back toward 1.0; below ~560 (80/day) it would restore a plateau reading and cut the +4 `ANY_NEIGHBOUR` imported figure back toward ~0.35. A week above ~700 would push g toward 1.15 and the +4 aggregate toward ~0.50.
2. **Whether the confirmed-case series stays hole-free.** The 08-08 → 08-15 stretch is the first fully complete week since mid-July, and it is what falsified last week's apparent decline. Any new gap should trigger the same scepticism about a measured turn.
3. **Repair of the malformed 2026-08-06 row** (5 / 53 / 3 / 4 / 2, still uncorrected) **and of the 08-12 / 08-13 / 08-14 deaths↔recovered mis-mapping** (§1.2). Confirmation that deaths were 2184 / 2214 / 2272 would firm up the death-based growth ratio of 1.164; a different repair could move g.
4. **`national_suspected_cases_under_investigation`** — frozen at **14 673 (2026-08-05)** for 10 days. Its resumption is the key test of whether confirmed incidence is capacity-censored. Continued growth alongside rising confirmations means the export hazard is being *under*-measured.
5. **`national_suspected_cases_in_isolation`** (570 at 08-11, noisy 570–716). This is the only column currently pointing down; a sustained fall would be the first real evidence of a turn, and would cut g.
6. **Uganda's dashboard actually refreshing.** `dashboard_as_of_date` has been stuck at 2026-07-28 across three runs while `dashboard_updated_relative` slid 7 → 10 → 21 days. Until it refreshes, the 55-day case-free run is content-verified only to 2026-07-21, and Kenya's/Tanzania's Uganda-mediated discount stays capped.
7. **Uganda's flat line at 20 breaking**, or `active_contacts_under_follow_up` returning above 0 — either would reopen the eastern export corridor and restore Kenya's and Tanzania's Uganda-mediated hazard.
8. **A new `data/processed/<country>/` folder appearing in the pipeline** — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
9. **Publication of DRC subnational (provincial / health-zone) data.** Still the single highest-value missing input; it would convert most of §5.3's ordering from structural prior into evidence.

## 9. Key uncertainties

1. **No subnational DRC data exists in this repository.** The entire cross-neighbour *ordering* — which is what separates Rwanda's 0.13 from Angola's 0.02 at +4 — rests on the Uganda-importation inference (eastern flank implicated) plus **structural priors** on crossing volumes and porosity. If DRC's active transmission is in fact concentrated in the west (Kinshasa / Kongo Central) or north, Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/Burundi over-forecast. This remains the dominant uncertainty.
2. **Week-to-week reversal risk in the level.** This run raises the hazard by 40 % (expected onsets 0.417 → 0.586) after last run cut it by 31 %. Both moves were driven by the same fragile quantity — the weekly confirmed increment — measured across a reporting series with a documented hole and two documented mis-parses. The current reading rests on a clean 8-day run and is corroborated by deaths, so I regard it as the better-supported of the two; but the volatility of this input is itself a standing uncertainty, and it argues for reading these probabilities as an order of magnitude, not a fine calibration.
3. **The 08-09 catch-up (+172) is attributed to the 08-05…08-07 hole, but that attribution is an inference.** If instead it reflects a genuine one-day surge, the underlying trend is steeper than g = 1.08.
4. **Deaths growing faster than cases (1.164 vs 1.104) is ambiguous.** It is consistent with a lagging indicator catching up to rising incidence (my reading), but also with a shift in ascertainment toward severe/fatal cases, which would mean confirmed incidence understates true incidence and every λ should be higher.
5. **Falling isolation stock against rising confirmations is unresolved.** One column (570 at 08-11) disagrees with the other three. It carries 20 % weight in g; a reader who trusts it more should scale g toward 1.0 and every λ down by ~10 %.
6. **Uganda's dashboard is 21 days stale and its content unchanged for 28 days** (§4.2). Uganda's true state after 2026-07-21 is unverified, so both the zero-further-importation run and the "chains closed" inference (which discounts Kenya and Tanzania) are weaker than they appear, and a Ugandan resurgence — or indeed a third-country event — could already have occurred unobserved. This cuts *against* the shade in §5.2.
7. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. Both directions are folded into a single λ, conflating two distinct processes.
8. **q = 0.333 rests on one country and 15 importations**, and has not been updated since 2026-07-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
9. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
10. **No WHO regional risk assessment, IHR/PoE policy document, vaccine-deployment record, or mobility/displacement dataset is in this repository.** The only *evidence* proxy for PoE intensity and preparedness is Uganda's screening counters (5465 screened; 2105 inbound / 1714 outbound), themselves frozen since 2026-07-21; all further preparedness differentiation is a **structural prior**.
11. **The `local_transmission` 0.01 floor** (§6) means 26 of 36 neighbour cells carry a resolution artefact rather than a meaningful 0.01 estimate.
12. **Anchor mismatch between source countries.** The single `anchor_date` 2026-08-15 is DRC's; Uganda-derived quantities are as of 2026-07-21 (content-verified) / 2026-07-28 (as-published). Uganda's evidence is therefore up to 25 days older than DRC's.
13. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and so pulls the base rate down slightly.

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 2 dp, none 0.00 or 1.00 (range 0.01–0.44). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (ties only where the local value sits at the 0.01 floor against an imported value of 0.01: CAR/Tanzania/Kenya/Zambia/Angola at +1, Angola at +2; strict in the unrounded values everywhere, since max q·f = 0.3375 < 1). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables), checked against rounded and, at +1, unrounded values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC;Uganda` on every row; `anchor_date` = 2026-08-15 on every row; `days_from_anchor` = 8/15/22/29 matching +1/+2/+3/+4 (horizon_dates 2026-08-23 / 08-30 / 09-06 / 09-13, all Sundays on/after `forecast_date` 2026-08-18). OK
- **DRC and Uganda never appear as `neighbour_country`.** OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP / structural prior**. OK
- Malformed 2026-08-06 row excluded (§1.1); 08-12/13/14 deaths↔recovered mis-mapping isolated so that no rate depends on it (§1.2); matching-date agreement between the GitHub per-column series and the combined CSV verified at 2026-08-11 (§1). OK
