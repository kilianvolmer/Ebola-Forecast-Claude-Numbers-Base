# Cross-border spillover forecast — BDBV 2026 outbreak (sources: DRC + Uganda)

- **forecast_date:** 2026-09-22 (supplied by run context; independently corroborated as a **Tuesday** by the repo's own data — see §3)
- **anchor_date:** 2026-09-18 (latest affected-country date carrying confirmed cases and confirmed deaths; INSP SitRep **n.127**; see §1.1)
- **source_countries:** `DRC;Uganda`
- **Output CSV:** `forecasts/spread/2026-09-22.csv` (80 data rows + header; **no `_v2` suffix** — `forecasts/spread/` contained only 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08 and 09-15 before this run)
- **Prior companion:** `reasoning/2026-09-15_spread-forecast.md` — used as a **prior only**. Its hazard-model *structure* (Poisson onset hazard, per-neighbour shares, q vector, derived f vector) is reused where it was evidence-anchored; its *level*, its hazard-growth term `g` and — for the first time in this forecast series — its **per-neighbour ordering** are re-measured on new data (§4.1, §4.3, §5.2, §5.3). Not copied.

This file forecasts **spillover risk to neighbours only**. No probability here refers to DRC or Uganda themselves.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered, cumulative suspected, suspected in isolation, suspected under investigation; daily rows 2026-05-14 → **2026-09-18** (120 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date`/`latest_value`: confirmed cases **2026-09-16 = 7475**, confirmed deaths **2026-09-16 = 3605**, recovered **2026-09-16 = 1798**, suspected in isolation **2026-09-16 = 905**, cumulative suspected 2026-08-04 = 270, suspected under investigation 2026-08-04 = 13393, suspected deaths 2026-07-11 = 91. Plus `insp_fallback` for **2026-09-18 (SitRep n.127)**, new `insp_gap_fallbacks` for 2026-09-14 (n.123), 2026-09-17 (n.126) and 2026-09-18 (n.127), `parser_preferred_dates` (2026-08-08, 2026-08-25) and the full `github_parser_conflicts` log, which now runs to **2026-09-15** |
| **`data/processed/README_bdbv2026_mobility_data.md`** | **NEW this run** (review date 2026-09-17). Cross-border PoE passenger volumes DRC→Uganda by health zone; the province/health-zone scope of every outbreak-response mobility layer (Flowminder cohorts, IOM DTM, OSRM); short-trip destination structure; data-quality caveats. This is the **first geographic evidence** in this repository. See §1.3 and §4.3 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows); cumulative flat at **20** since **2026-06-21** (last new case, +1 that day) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields each: imported 15 / local 5, contacts, alerts, admissions, traveller screening, `total_persons_tested` 2482 → **3525** |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 56 days ago"**, `case_series_end` 2026-07-28, `latest_cumulative_confirmed_cases` **20**, `latest_total_persons_tested` **3525** |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log — evidence the INSP ingestion pipeline actively revises/harmonises the series |
| `reasoning/2026-09-15_spread-forecast.md` | Prior companion: previous λ vector and shares, q vector, F_D assumption, level calibration (λ̄ = 0.0073621, Σλ = 0.0663, g = 1.01, H₄ = 4.5294, expected onsets 0.300) |

### 1.1 Authority / source-agreement check, and the choice of anchor

All DRC figures are **INSP / national MoH** (no aggregator anywhere in the chain), so there is **no MoH-vs-aggregator conflict to reconcile**. The GitHub per-column `latest_value`s agree **exactly** with the combined CSV on their matching date **2026-09-16**: confirmed 7475 / deaths 3605 / recovered 1798 / in isolation 905.

The two most recent rows are **primary-SitRep-only**, from `insp_gap_fallbacks` / `insp_fallback`:

| Date | Source | confirmed | deaths | recovered | in isolation |
|---|---|---|---|---|---|
| 2026-09-16 | GitHub **and** CSV (doubly sourced) | 7475 | 3605 | 1798 | 905 |
| 2026-09-17 | SitRep **n.126** only | 7541 | 3639 | (captured as "7", rejected) | — (not in grid) |
| **2026-09-18** | SitRep **n.127** only | **7614** | **3676** | — (not in grid) | — (not in grid) |

**Anchor = 2026-09-18.** It is the latest date with the two columns this forecast actually uses (confirmed cases, confirmed deaths), and its source is the *primary* INSP SitRep PDF (n.127) — the most authoritative leg in the chain, not a downstream mirror. Both values are monotone against 09-17 (7541 → 7614; 3639 → 3676) and against 09-16.

**The "recovered = 7" mis-capture recurs and is correctly handled upstream.** The 2026-09-17 gap-fallback again records `national_cumulative_recovered_cases: "7"`; the combiner declined to write it and the CSV carries a blank for recovered on 09-17 and 09-18. The same artefact appears as a *resolved* conflict on 2026-09-13 and 2026-09-15 (see next paragraph). I use no recovered value. No column I rely on is affected.

**Two new matching-date disagreements, both already reconciled in the repository, both immaterial here.** `github_parser_conflicts` now extends past 2026-08-25 with:

| Date | Column | github_value | parser_value | Resolution |
|---|---|---|---|---|
| 2026-09-13 | `national_cumulative_recovered_cases` | 1726 | 7 | `github_retained` (SitRep n.122) |
| 2026-09-15 | `national_cumulative_recovered_cases` | 1776 | 7 | `github_retained` (SitRep n.124) |

Both are the same grid mis-capture of a recovered value as "7"; the pipeline retained the mirrored INSP series in both cases, which is the correct call (a fall from 1671 to 7 is impossible in a cumulative column). **Neither conflict touches confirmed cases or confirmed deaths**, so the two columns driving this forecast are unaffected at every window endpoint. The older reconciliations stand: 2026-08-25 deaths (`github` 2755 vs `parser` 2744 → `parser_preferred_override` in favour of the primary SitRep n.103 parse) and 2026-08-08 confirmed (4294). Neither is a window endpoint in §4.1, so the reconciliation has **nil** effect at 2 dp.

Uganda's `2026-07-28` snapshot is **unchanged for a fifth consecutive run** (all 15 fields identical, `total_persons_tested = 3525`, corroborated by `latest_total_persons_tested`).

### 1.2 Data integrity

The confirmed-case and confirmed-death columns are **monotone without exception from 2026-08-06 to the anchor**. The full run of new daily values since the last anchor is clean:

7200 → 7258 → 7345 → 7404 → 7475 → 7541 → **7614** (confirmed)
3475 → 3510 → 3545 → 3577 → 3605 → 3639 → **3676** (deaths)

Two incomplete spots persist, neither of which is used as a window endpoint for cases or deaths:

1. **2026-08-05** — still no confirmed value (its gap-fallback captured an evidently malformed grid: confirmed "1", recovered "1", in isolation "10"). Because the series is *cumulative*, a single missing intermediate day does not bias any window whose two endpoints are clean.
2. **2026-09-11 / 09-12 and 09-17 / 09-18** — no `in isolation` value (not present in the n.120 / n.121 / n.126 / n.127 grids). This truncates the isolation column at **2026-09-16** and is handled explicitly in §4.1 by using a 4-day mean for the most recent isolation window.

### 1.3 Geographic resolution — **materially improved this run**

I re-ran the grep of all of `data/` for `Rwanda|Kenya|South Sudan|Burundi|Tanzania|Zambia|Angola|Central African|Brazzaville|Ouganda|Soudan`. Unlike every previous run, this is **no longer empty**: `data/processed/README_bdbv2026_mobility_data.md` (review date 2026-09-17, absent at the 2026-09-15 run — that run explicitly recorded "no mobility/displacement dataset exists in-repo") describes a mirrored mobility corpus and names **Uganda** throughout.

What is now **evidence** rather than inference:

- **A quantified DRC→Uganda cross-border corridor.** `processed/cross_border__poe_passengers__static.csv` (7 data rows, Imperial College MRC GIDA report of 18 May 2026, `retrieved_on: 2026-05-18`): Ariwara/Odramacaku 448 daily · 3,137 weekly; Aru/Vurra 566 · 3,964; Binza/Busanza 131 · 919; Boga/Ntoroko Main 264 · 1,846; Kamango/Busunga 1,308 · 9,158; Mahagi/Goli 593 · 4,150; Mutwanga/Mpondwe 1,047 · 7,326. **Total = 4,357 passengers/day, 30,500/week** (hand-summed) through seven monitored PoEs. The raw file assigns all seven to **Ituri (4 PoEs) and Nord Kivu (3 PoEs)**. Direction measured is *into Uganda*, i.e. this is outward exportation pressure from the affected provinces.
- **The outbreak's spatial focus is the north-east.** Every outbreak-response mobility layer in the mirror is scoped to the same provinces: Flowminder short-trip cohorts have origins **Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri)** and **Beni, Butembo, Katwa (Nord-Kivu)**; the HDX cohort files are named `drc-bvd_{ituri,nk}-…`; the March 2026 Flowminder provincial PDF extracts cover **Ituri, Nord-Kivu, Haut-Uele and western Tshopo**; the IOM DTM matrix universe is 44 health zones described as "**Ituri, Nord-Kivu and adjacent**", listed by name and including the border zones **Aru, Ariwara, Adi, Adja, Mahagi, Biringi, Laybo** (far north-east Ituri) and **Goma, Rutshuru, Beni, Butembo, Oicha** (Nord-Kivu).
- **South Kivu is absent from every outbreak-scoped layer.** It is not among the four provinces of the March extracts, not among the cohort origins, and not in the 44-zone DTM universe. (A handful of South Kivu labels — Bagira, Walungu, Lemera, Itombwe — appear only in `zone_resolution_log.csv` as canonicalisation *drops*, and that log mixes annex destinations with 519-row cohort files, so it cannot be read as an observation. I treat it as no evidence.)

**Limits of the new evidence, stated plainly.** (a) The PoE table measures **only** the Uganda border; there is still no measured crossing volume for Rwanda, Burundi, South Sudan or any other neighbour, so *relative* cross-border volumes outside Uganda remain a **structural prior (SP)**. (b) All mobility layers are pre- or early-outbreak snapshots (`retrieved_on` 2026-01-31 to 2026-07-14; manifest `checked_at` 2026-07-27, unchanged since) and the IDP series **ends 2025-12-22**; they describe connectivity *structure*, not where transmission is today. (c) There is still **no DRC subnational case series** — the mobility corpus tells me which provinces the response is analysing, not how many cases are in each. (d) The README itself flags substantive defects: the March "inflow" matrix is byte-identical to the outflow matrix and is unusable directionally; short-trip matrices are not origin-specific; canonicalisation silently drops Kilo, Rutshuru and ~20 other labels. I therefore use these data **qualitatively, for ordering only**, never to set the hazard level.

**Still absent from the repository:** any WHO risk assessment, IHR/PoE policy document, vaccination record, or third-country case data. Where the task asks me to weigh "WHO's overall regional risk level" and neighbour "preparedness", the only *evidence* is Uganda's traveller-screening, testing and alert-verification counters plus the PoE volumes above; all further differentiation is **SP**.

## 2. Neighbour set (Step 2)

DRC land neighbours: Republic of the Congo, Central African Republic, South Sudan, Uganda, Rwanda, Burundi, Tanzania, Zambia, Angola.
Uganda land neighbours: DRC, South Sudan, Kenya, Tanzania, Rwanda.
Union minus the affected set {DRC, Uganda} = **9 forecast targets**:

**Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya.**

**Exclusions:**
- **DRC, Uganda** — source (affected) countries. Uganda is a land neighbour of DRC but is itself affected, so it never appears as `neighbour_country`.
- **Non-adjacent countries with only isolated imported / medevac cases** (e.g. France, Germany) — excluded by rule; there is in any case no in-repo evidence of any such case.
- Maritime-only / non-land-adjacent states — excluded.

**Affected-set check.** `data/processed/` still contains exactly one country sub-folder (`uganda/`) plus the DRC national files and the new mobility README; no new `data/processed/<country>/` folder appeared this week. The affected set is therefore unchanged at {DRC, Uganda} and the neighbour set is unchanged from the prior run. Border adjacency is static geography used **only** to enumerate the target set, as permitted; every risk-relevant judgment is separately sourced or labelled **SP**.

## 3. Horizons

**Weekday confirmation.** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_text` = "**Tuesday**, 28 July 2026" and `dashboard_updated_relative` = "**Updated 56 days ago**". 2026-07-28 + 56 d = **2026-09-22**, and 56 = 8 × 7, so `forecast_date` is a **Tuesday** — exactly as the run context states, and consistent with the eight prior runs' Sunday week-ending convention. This also makes the anchor 2026-09-18 a **Friday**.

The reporting week ends **Sunday**. The next four week-endings on/after `forecast_date`:

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-09-18) |
|---|---|---|---|
| +1 | 2026-09-27 | Sunday | 9 |
| +2 | 2026-10-04 | Sunday | 16 |
| +3 | 2026-10-11 | Sunday | 23 |
| +4 | 2026-10-18 | Sunday | 30 |

Probabilities are **cumulative**: P(event observed at any time up to and including the week ending `horizon_date`).

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-09-18

- Cumulative confirmed cases **7614**; confirmed deaths **3676** (SitRep n.127). Recovered **1798** and in isolation **905** anchor at 2026-09-16 (doubly sourced).
- Crude CFR = 3676 / 7614 = **48.28 %**, versus 3475 / 7200 = 48.26 % at the prior anchor. Flat.
- Suspected cases under investigation: last available **13 393 (2026-08-04)** — **45 days** stale.

**Key new fact — the two-week rebound has broken. Incidence turned down decisively in the week to the anchor.** Four consecutive non-overlapping 7-day blocks on the anchor (Friday) phase, all endpoints clean:

| Block | Δ confirmed | per day |
|---|---|---|
| 08-21 (5458) → 08-28 (5945) | **487** | 69.57 |
| 08-28 (5945) → 09-04 (6522) | **577** | 82.43 |
| 09-04 (6522) → 09-11 (7113) | **591** | 84.43 |
| 09-11 (7113) → **09-18 (7614)** | **501** | 71.57 |

Rolling 7-day windows across the whole new week show this is **not** an endpoint artefact — they decline essentially monotonically from the previous anchor onward:

| 7-day window ending | Δ confirmed | | 7-day window ending | Δ confirmed |
|---|---|---|---|---|
| 09-12 (prior anchor) | 7200 − 6604 = **596** | | 09-16 | 7475 − 6942 = **533** |
| 09-13 | 7258 − 6686 = **572** | | 09-17 | 7541 − 7022 = **519** |
| 09-14 | 7345 − 6757 = **588** | | **09-18** | 7614 − 7113 = **501** |
| 09-15 | 7404 − 6843 = **561** | | | |

Daily increments over the six new days: 58, 87, 59, 71, 66, 73 = **414 / 6 = 69.0 per day**, against ~85/day the week before.

**Robustness of the trend reading to how the windows are cut** (all computed by hand):

| Cut | Implied weekly ratio |
|---|---|
| Log-linear regression through 7 Friday-phase weekly totals (535, 634, 615, 487, 577, 591, 501), slope −0.0143296/wk | e^−0.0143296 = **0.986** |
| Log-linear regression through the last four weekly totals 487 / 577 / 591 / 501 at t = 0,1,2,3 wk (slope +0.0108998/wk) | **1.011** |
| Geometric mean of the three successive ratios (1.184805, 1.024263, 0.847716) | 1.028763^(1/3) = **1.009** |
| 14-day block pair: 08-21→09-04 (+1064) vs 09-04→09-18 (+1092) | 1.026316^(1/2) = **1.013** |
| 16-day block pair: 08-17→09-02 (+1237, 77.31/d) vs 09-02→09-18 (+1272, 79.50/d) | 1.028295^(7/16) = **1.012** |
| 2-week endpoint ratio: 577 (wk to 09-04) vs 501 (wk to 09-18) | 0.868284^(1/2) = **0.932** |
| 1-week (most recent) ratio: 591 vs 501 | **0.848** |
| Log-linear regression through the six rolling 7-day windows 09-13…09-18 (slope −0.031095/day) | e^−0.217665 = **0.804** |

The cuts now **disagree by construction**: the multi-week cuts (0.986–1.013) average across the late-August trough of 487 and so still read flat, while every cut that isolates the last one-to-two weeks (0.804–0.932) reads a clear decline. Unweighted mean of the eight cuts = 7.615/8 = **0.952**. Adopted **g_cases = 0.96**, i.e. I give real but not exclusive weight to the short cuts, on the grounds that six consecutive declining rolling windows cannot be an endpoint artefact — the mirror image of the argument the prior run used to justify raising `g` above 1.

**Deaths (four consecutive non-overlapping 7-day blocks, clean endpoints):**

| Block | Δ deaths | per day |
|---|---|---|
| 08-21 (2606) → 08-28 (2862) | **256** | 36.57 |
| 08-28 (2862) → 09-04 (3134) | **272** | 38.86 |
| 09-04 (3134) → 09-11 (3437) | **303** | 43.29 |
| 09-11 (3437) → **09-18 (3676)** | **239** | 34.14 |

Rolling 7-day death windows fall monotonically across the whole new week: 300 (to 09-12) → 284 → 278 → 267 → 256 → 241 → **239**. Cuts: regression through 256/272/303/239 gives **0.990**; regression through 7 Friday-phase blocks (295, 356, 334, 256, 272, 303, 239), slope −0.0414024/wk, gives **0.959**; 14-day pair (528 vs 542) gives **1.013**; 2-week endpoint (272 → 239) gives **0.937**; 1-week ratio 239/303 = **0.789**; regression through the seven rolling windows (slope −0.039027/day) gives **0.761**. Mean = 5.449/6 = 0.908. Adopted **g_deaths = 0.92**.

**This is the independent confirmation, and it goes the other way from last week.** The prior run pre-registered (leading indicator #2): *"A second rising deaths week would make the case for g > 1.05; a renewed fall would suggest the case rebound is a detection effect after all."* Deaths fell — hard (303 → 239, −21 %) — in the same week cases fell. Both columns now point down together, which is why `g` moves 1.01 → 0.97 rather than staying put.

**Isolation stock** (means from clean daily values; the most recent window is 4 days because 09-17/09-18 carry no isolation value, §1.2):
- 08-30…09-05 (814, 830, 869, 770, 738, 817, 851) = 5689/7 = **812.71** (centre 09-02)
- 09-06…09-10 (819, 813, 833, 823, 837) = 4125/5 = **825.00** (centre 09-08)
- 09-13…09-16 (905, 938, 930, 905) = 3678/4 = **919.50** (centre 09-14.5)

Most recent step: 919.50 / 825.00 = 1.114545 over 6.5 d ⇒ per week 1.114545^(7/6.5) = e^(0.108447 × 1.076923) = e^0.116789 = **1.124**. Longer baseline: 919.50 / 812.71 = 1.131395 over 12.5 d ⇒ per week 1.131395^0.56 = e^(0.123452 × 0.56) = e^0.069133 = **1.072**. Adopted **g_isolation = 1.09** (mid = 1.098, shaded down marginally toward the longer, less noisy baseline). **This column has broken out of its four-week 738–869 range**: all four new values (905, 938, 930, 905) exceed the previous maximum.

**Setting the hazard growth term g.** Same weights as the prior five runs (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2 — the weighting is a labelled **SP**, chosen for how directly each column proxies the export hazard):
0.5 × 0.96 + 0.3 × 0.92 + 0.2 × 1.09 = 0.4800 + 0.2760 + 0.2180 = **0.9740**.

I adopt **g = 0.97**. The three columns have gone back into **disagreement**: confirmed incidence and deaths are both clearly down, while the suspected-in-isolation stock is up 12 % on its four-week plateau. Two readings of that divergence are available and I cannot distinguish them in-repo — (a) surveillance intensification (more suspects pulled into isolation, which would make the confirmed decline real and better-observed), or (b) a laboratory/confirmation backlog (in which case part of the "decline" is deferred confirmations that will land in the next fortnight). Reading (b) is why I do not take `g` down to 0.92 despite the two leading columns agreeing. **This revises last week's g = 1.01 downward on measured data.**

### 4.2 Uganda (authoritative: Uganda MoH dashboard)

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21** (`+1` that day); daily series flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-09-18 − 2026-06-21 = **89 days** nominally case-free.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` **3525**.
- PoE activity measurable: `travellers_screened` **5465**; `inbound_travellers` 2105; `outbound_travellers` 1714.

**Nothing changed in Uganda's data for a fifth consecutive run** — all 15 snapshot fields identical, `total_persons_tested` still 3525. Uganda contributes **no new case information at all** this week.

**And the as-of date is staler than ever.** `dashboard_as_of_date` remains 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 → 28 → 35 → 42 → 49 → 56 days** across eight runs. The *case series* is verified only through 2026-07-28, i.e. **52 days before this anchor**; a new Ugandan importation after that date would be unobservable in this repository.

**New cross-check on Uganda's own screening numbers.** The dashboard reports 5,465 travellers screened cumulatively. The new PoE table (§1.3) puts DRC→Uganda crossings through seven monitored PoEs at **~30,500 per week**. Even allowing that the two counters measure different things (dashboard screening is presumably targeted/PoE-health-screening, the Imperial figure is total passenger throughput), the order-of-magnitude gap is stark: **screening covers a small fraction of the flow.** This is evidence that Uganda's 89 case-free days are not explained by interdiction at the border, and therefore that the *export-and-establish* probability per crossing is genuinely very small. It is the single strongest new argument for keeping the hazard level shaded (§5.2).

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour of DRC. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard is not tracking DRC's burden upward — and now we can say why.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1048 (2026-06-21). DRC's cumulative count has since risen **7.27×** (1048 → 7614) with **zero** further importations recorded into Uganda, and no other neighbour appears anywhere in this repository. The single observed country-onset event sits at cumulative case ~13 of 7614 = the first **0.171 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.0017. The new PoE evidence sharpens this: ~30,500 measured crossings per week into Uganda for four months with zero onward onsets. **The intensity-proportional model demonstrably over-predicts**; the true relationship is strongly saturating. This is the standing basis for the level shade (§5.2).
4. **The eastern flank is now evidenced, not merely inferred.** Every outbreak-response mobility layer in the mirror is scoped to **Ituri and Nord-Kivu** (plus Haut-Uele and western Tshopo in the March extracts), and all seven measured PoEs lie in those two provinces (§1.3). Previously this was an inference from *where the Uganda importations landed*; it is now corroborated by the response's own analytical geography. This is the largest single change in the evidence base since this forecast series began.
5. **South Kivu is conspicuously outside that geography**, which directly weakens the case for Burundi's previously-high rank (its only DRC frontier is South Kivu, via Uvira–Gatumba).
6. **Uganda's chains were closed and stayed closed** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up, 3525 tested with cumulative confirmed still 20) — but that observation is now 52 days old and did not refresh.
7. **DRC's epidemic has turned back down.** Weekly confirmed incidence 487 → 577 → 591 → **501**, with deaths confirming at the same time (303 → 239). The *level* (~520/week) keeps the export hazard non-trivial; the *direction* now mildly discounts the far horizons again.
8. **The series is clean where it matters.** Confirmed and deaths are monotone end-to-end; the two new matching-date conflicts (09-13, 09-15) touch only the recovered column and were resolved in favour of the mirrored INSP series.

**Indirect (weak) evidence on the other 9 neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (SitRep n.127 of 2026-09-18 ingested within 4 days; the mobility README reviewed 2026-09-17). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is the assumption that lets me treat all 9 neighbours as "not yet affected" at baseline.

## 5. Calibrating the importation hazard (arithmetic by hand)

### 5.1 Empirical base rate from repository data

- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-09-18 (anchor). Days: 17 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) + 18 (Sep) = **127 days = 18.142857 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure ≈ 9 × 18.142857 = **163.285713 country-weeks**.
- Naive average hazard = 1 / 163.285713 = **0.00612426 per country-week** (prior runs: 0.00972 → 0.009044 → 0.008363 → 0.0079365 → 0.0073375 → 0.0068226 → 0.0064279; the denominator grew 7.7 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-09-18 = 9 + 31 + 31 + 18 = 89 days = 12.714286 weeks × 9 neighbours = **114.428574 country-weeks with zero onsets**, spanning the outbreak's highest-incidence period.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 114.428574 = **0.00436956**/country-week.
- Rule-of-three 95 % upper bound: 3 / 114.428574 = **0.02621733**/country-week.
- Consistency of candidate means with the null, P(0 events) = exp(−114.428574 λ̄): at λ̄ = 0.0061667 (adopted) → exp(−0.705651) = **0.49** (comfortable); at λ̄ = 0.0076186 (unshaded) → exp(−0.871719) = **0.42** (comfortable); at λ̄ = 0.026217 → exp(−3.0) = **0.05** (unlikely).

### 5.2 Scaling to current epidemic intensity

Mean weekly confirmed incidence over the whole window = 7614 / 18.142857 = 7614 × 7 / 127 = 53298 / 127 = **419.67/week**.

Current weekly incidence, from three cuts at the anchor:
- exact 7-day window 09-11 → 09-18: 7614 − 7113 = **501**
- mean of the last three rolling 7-day windows (to 09-16, 09-17, 09-18): (533 + 519 + 501)/3 = 1553/3 = **517.67**
- 14-day rate 09-04 → 09-18: 1092 / 2 = **546**

Adopted **522/week** (mean of the three = 1564.67/3 = 521.56). Ratio = 522 / 419.67 = **1.244** (prior runs: 1.624 → 1.386 → 1.768 → 1.688 → 1.2608 → 1.4056 → 1.414).

Hazard ∝ incidence ⇒ current average neighbour hazard = 0.00612426 × 1.244 = **0.00761858**/country-week. Σ over 9 neighbours = **0.0685672**.

I apply a **×0.81 shade** → mean **0.00617105**/country-week (Σ = 0.05553945; rounded to per-neighbour 4-dp values that sum to **Σλ = 0.0555**, §5.3), **held at the level of the last three runs**.
- *Reasons the shade is not deeper, despite 7.7 further zero-onset country-weeks:* the accumulating null is **already fully absorbed** by the base rate itself, which fell 0.0064279 → 0.0061243 (−4.7 %) for exactly that reason. Tightening the judgmental shade on the same evidence would double-count it. Against that, two things argue the other way: the new PoE evidence shows the eastern border carries ~30,500 measured crossings/week from the affected provinces with screening covering a small fraction of the flow (§4.2), and both staleness counters worsened by ~6–7 days (Uganda as-of **56 days** stale; `under_investigation` **45 days** stale), so a post-2026-07-28 Ugandan or third-country event could be unobserved rather than absent.
- *Reasons the shade is not shallower:* the timing argument has tightened to **0.171 %** of integrated intensity; a **7.27×** rise in DRC's cumulative burden since the last importation has produced zero further country onsets; and the new PoE volumes make the null *more* informative, not less — an enormous measured flow with zero onsets is strong evidence of a very small per-crossing export-and-establish probability.
- On balance the new mobility evidence cuts both ways and I judge it **net neutral on the level**. Where it does bite is the **ordering** (§5.3).

**Revision versus the prior run, itemised:**

| Component | 2026-09-15 run | This run | Why |
|---|---|---|---|
| Anchor | 2026-09-12 (7200) | **2026-09-18 (7614)** | series advanced 6 d |
| Base-rate hazard | 1 / 155.5714 = 0.0064279 | 1 / 163.2857 = **0.0061243** | +7.7 event-free country-weeks |
| Current / mean intensity ratio | 589 / 416.53 = 1.414 | 522 / 419.67 = **1.244** | incidence fell (596 → 501) while the denominator rose |
| Shade for countervailing evidence | ×0.81 | **×0.81** | held — the null is already in the base rate; new PoE evidence cuts both ways |
| **λ̄** | 0.0073621 | **0.0061667** | net −16.2 % |
| **Σλ** | 0.0663 | **0.0555** | as above |
| Weekly hazard growth g | 1.01 (slow growth) | **0.97** (slow decline) | cases 0.96, deaths 0.92, isolation 1.09 → blend 0.974; the two leading columns turned down together |
| In-flight term at +1 | 0.30 | **0.31** | anchor→forecast gap widened 3 d → **4 d**; Uganda staleness 49 → 56 d; `under_investigation` 39 → 45 d; isolation truncated 2 d early again. Partly offset by falling incidence |
| Horizon windows (days) | 8 / 15 / 22 / 29 | **9 / 16 / 23 / 30** | anchor moved 6 d while horizons moved 7 d |
| **H₄** | 4.5294 | **4.3278** | g < 1 discounts the far horizons again, partly offset by the longer windows |
| Expected neighbour onsets over 4 weeks | 0.300 | **0.240** | H₄ · Σλ |
| Per-neighbour ordering | shares carried forward unchanged | **re-ranked** (§5.3) | first geographic evidence in-repo (§1.3) |

This is a **−20.0 % revision** on expected onsets — the first material downward move in three runs. Two components compound rather than cancel this week: the hazard *level* fell 16.2 % (incidence down plus a larger event-free denominator) **and** the hazard *trajectory* fell (`g` 1.01 → 0.97, taking H₄ from 4.53 to 4.33 despite one extra day in each window). Last run's pre-registered leading indicator #1 ("a week ending ~2026-09-19 above ~650 would push `g` to ≈1.06 … a fall back below ~530 would return `g` to ≈0.95") realised at **501** — below the lower trigger — and `g` went to 0.97, close to the pre-registered 0.95.

### 5.3 Per-neighbour weekly hazards λ — **re-ranked this run**

The *level* (Σλ = 0.0555) is evidence-calibrated above. The *relative ordering* was, in every previous run, a set of shares carried forward from structural priors. **This run the shares move**, because §1.3 supplies the first in-repo geographic evidence. Changes from the prior shares (Rwanda 0.2368, South Sudan 0.1840, Burundi 0.1629, RoC 0.1086, CAR 0.0845, Tanzania 0.0679, Kenya 0.0618, Zambia 0.0543, Angola 0.0392):

- **Rwanda 0.2368 → 0.250 (up).** Goma, Rutshuru, Beni, Butembo and Oicha are named members of the outbreak-scoped DTM zone universe, and Beni/Butembo/Katwa are Flowminder cohort origins — Nord-Kivu is squarely inside the response's analytical geography, and Rwanda is the only unaffected country bordering it.
- **South Sudan 0.1840 → 0.199 (up).** Three of the seven measured PoEs (Ariwara/Odramacaku 3,137 wk, Aru/Vurra 3,964 wk, Mahagi/Goli 4,150 wk = **11,251 weekly crossings**) sit in far-north-east Ituri, the Aru–Ariwara–Mahagi belt that forms the DRC–Uganda–South Sudan tri-border; those same zones (Aru, Ariwara, Adi, Adja, Mahagi, Biringi, Laybo) are DTM universe members. Haut-Uele, which borders South Sudan directly, is one of the four provinces in the March 2026 Flowminder extracts.
- **Burundi 0.1629 → 0.138 (down).** Its only DRC frontier is South Kivu, which appears in **none** of the outbreak-scoped layers (§1.3). The Uvira–Gatumba volume argument survives as **SP**, but the proximity-to-active-transmission argument does not.
- **CAR 0.0845 → 0.088 (marginally up).** Haut-Uele's inclusion in the March extracts, and western Tshopo/Yakusu indicating reach along the Kisangani axis, weakly extend the implicated geography northward and westward toward Bas-Uele/Nord-Ubangi.
- **Tanzania 0.0679 → 0.063 (marginally down).** Its DRC frontier is Lake Tanganyika (South Kivu / Tanganyika), neither province in the outbreak-scoped layers.
- **RoC 0.1086 → 0.108, Kenya 0.0618 → 0.061, Zambia 0.0543 → 0.054, Angola 0.0392 → 0.039** — held (rounding only); no new evidence bears on them.

Shares sum to 1.000 by construction; λ_i = share × 0.0555.

| Neighbour | λ /wk | Basis (E = evidence-linked, **SP** = structural prior) |
|---|---|---|
| **Rwanda** | 0.0139 | **E:** shares DRC's Nord-Kivu border; Goma, Rutshuru, Beni, Butembo, Oicha are in the outbreak-scoped DTM zone universe and Beni/Butembo/Katwa are Flowminder cohort origins (`README_bdbv2026_mobility_data.md`). **E:** the same eastern flank exported 15 cases to Uganda; days since that flank's last known export = 89. **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ. |
| **South Sudan** | 0.0110 | **E:** borders *both* source countries; 11,251 of the 30,500 measured weekly DRC→Uganda crossings run through the Aru/Ariwara/Mahagi tri-border belt, all DTM-universe zones; Haut-Uele (on the South Sudan border) is one of four provinces in the March Flowminder extracts. **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.0076 | **E (down):** its only DRC frontier is South Kivu, absent from every outbreak-scoped mobility layer. **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. Demoted from 3rd-highest share 0.163 to 0.138. |
| **Republic of the Congo** | 0.0060 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's case data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank; western Tshopo appears in the March extracts but Tshopo touches no international border. |
| **Central African Republic** | 0.0049 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). **E (weak, up):** Haut-Uele in the March extracts is adjacent to the Bas-Uele/Nord-Ubangi belt that fronts CAR. |
| **Tanzania** | 0.0035 | **E:** borders both source countries; the Uganda-mediated route now has 89 case-free days behind it (§4.2), though that observation is 52 d old. **E (weak, down):** its DRC frontier provinces are absent from the outbreak-scoped layers. **SP:** Lake Tanganyika (boat traffic, Kigoma) is a lower-volume, slower corridor than a road border. |
| **Kenya** | 0.0034 | **E:** no DRC land border; adjacency is via Uganda, whose chains are extinguished (0 active contacts, 0 admissions) — this caps Kenya's land-route hazard, but a 56-day-stale as-of date prevents cutting further. **SP:** Busia/Malaba road volumes and the Nairobi air hub keep it non-trivial; strong lab capacity means an importation would be detected. |
| **Zambia** | 0.0030 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul, and far from the eastern flank; decent surveillance. |
| **Angola** | 0.0022 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |
| **Σλ** | **0.0555** | mean **0.0061667**/country-week, matching §5.2 to rounding |

### 5.4 Cumulative hazard multiplier by horizon

The horizon windows are 9 / 16 / 23 / 30 days from the anchor (= 1.285714 / 2.285714 / 3.285714 / 4.285714 weeks) and the hazard now *decays* at g = 0.97/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1) / ln g`, with ln 0.97 = −(0.03 + 0.00045 + 0.000009 + 0.0000002) = **−0.03045921**.

- t₁ = 1.285714: exponent −0.03916184 → g^t = 0.96159508 → A₁ = 0.03840492 / 0.03045921 = **1.2609**
- t₂ = 2.285714: exponent −0.06962105 → g^t = 0.93274724 → A₂ = 0.06725276 / 0.03045921 = **2.2080**
- t₃ = 3.285714: exponent −0.10008026 → g^t = 0.90476479 → A₃ = 0.09523521 / 0.03045921 = **3.1266**
- t₄ = 4.285714: exponent −0.13053947 → g^t = 0.87762172 → A₄ = 0.12237828 / 0.03045921 = **4.0178**

Plus a one-off **in-flight term of 0.31** (**SP**) — the probability mass from an importation that has already crossed before `forecast_date` and surfaces inside the horizon: up-to-21-day incubation, a **4-day** anchor→forecast gap (2026-09-18 → 2026-09-22, one day longer than last run), the DRC alert pool unmeasured since 2026-08-04 (45 d), Uganda's as-of date 56 days stale, and the isolation column truncated at 09-16. Nudged 0.30 → 0.31: the gap widened by a third, partly offset by falling incidence.

- H₁ = 0.31 + 1.2609 = **1.5709**
- H₂ = 0.31 + 2.2080 = **2.5180**
- H₃ = 0.31 + 3.1266 = **3.4366**
- H₄ = 0.31 + 4.0178 = **4.3278**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24.

Worked example, **Rwanda +4**: x = 4.3278 × 0.0139 = 0.06015642; p = 0.06015642 − 0.00180940 + 0.00003628 − 0.00000055 = **0.05838275 → 0.06**.
Worked example, **South Sudan +4**: x = 4.3278 × 0.0110 = 0.04760580; p = 0.04760580 − 0.00113316 + 0.00001798 − 0.00000021 = **0.04649041 → 0.05**.
Worked example, **Zambia +1**: x = 1.5709 × 0.0030 = 0.00471270; p = 0.00471270 − 0.00001111 + 0.00000002 = **0.00470161 → 0.01 (floor, see below)**.

| Neighbour | λ | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Rwanda | 0.0139 | 0.02160→**0.02** | 0.03439→**0.03** | 0.04665→**0.05** | 0.05838→**0.06** |
| South Sudan | 0.0110 | 0.01713→**0.02** | 0.02732→**0.03** | 0.03710→**0.04** | 0.04649→**0.05** |
| Burundi | 0.0076 | 0.01187→**0.01** | 0.01895→**0.02** | 0.02578→**0.03** | 0.03236→**0.03** |
| Republic of the Congo | 0.0060 | 0.00938→**0.01** | 0.01499→**0.01** | 0.02041→**0.02** | 0.02563→**0.03** |
| Central African Republic | 0.0049 | 0.00767→**0.01** | 0.01226→**0.01** | 0.01670→**0.02** | 0.02098→**0.02** |
| Tanzania | 0.0035 | 0.00548→**0.01** | 0.00877→**0.01** | 0.01196→**0.01** | 0.01503→**0.02** |
| Kenya | 0.0034 | 0.00533→**0.01** | 0.00852→**0.01** | 0.01162→**0.01** | 0.01461→**0.01** |
| Zambia | 0.0030 | 0.00470→**0.01*** | 0.00753→**0.01** | 0.01026→**0.01** | 0.01290→**0.01** |
| Angola | 0.0022 | 0.00345→**0.01*** | 0.00552→**0.01** | 0.00753→**0.01** | 0.00948→**0.01** |

`*` = **0.01 reporting floor applied** in place of a 2-dp round to 0.00, per the instruction to avoid degenerate values. Two `imported_case` cells needed the floor this week (Zambia +1, Angola +1), against one last week — a direct consequence of the lower hazard level. The unrounded ordering is strict everywhere and is the basis for all aggregates.

Implied expected number of neighbour onsets over the four weeks = H₄ · Σλ = 4.3278 × 0.0555 = **0.240** ("about a quarter of a neighbour onset expected"), versus 0.300 (09-15), 0.276 (09-08), 0.245 (09-01), 0.485 (08-25), 0.586 (08-18), 0.417 (08-11), 0.60 (08-04) and 1.01 (07-28).

## 6. Local transmission

**Conditional q = P(≥1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, has been flat at 20 cases since 2026-06-21, and has processed 3525 persons tested without a further case. The point estimate is unchanged and Uganda contributed no new data for a fifth run, so the prior q vector is retained (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| Rwanda, Kenya | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = 3.30 / 9 = 0.367, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k — re-derived this run with the new g and the new window lengths.** Local transmission by +k requires an importation *plus* a delay D = one serial interval + the second-generation case's incubation and laboratory confirmation. I assume (**SP**, no in-repo data exists to calibrate D; unchanged from the last three runs so they remain comparable) F_D(0) = 0, F_D(1 wk) = 0.20, F_D(2 wk) = 0.55, F_D(3 wk) = 0.80, F_D(4 wk) = 0.92, F_D(5 wk) = 0.96, linearly interpolated. Then

`f_k = [ A_k · R_k  +  0.31 · F_D(t_k + 0.5) ] / H_k`, where `R_k = ∫₀^{t_k} g^s F_D(t_k − s) ds / ∫₀^{t_k} g^s ds`

(the second term is the in-flight mass, whose importations are taken to have occurred ~0.5 wk before the anchor→forecast window). Evaluating the integrals by midpoint rule on 4/6/6/6 sub-intervals (the midpoint approximation of each denominator reproduced A_k to 4 dp — 1.26086 / 2.20795 / 3.12663 / 4.01769 — confirming the quadrature):

| k | R_k | in-flight F_D(t_k+0.5) | f_k |
|---|---|---|---|
| +1 | 0.1341 | 0.4750 | (1.2609×0.1341 + 0.31×0.4750)/1.5709 = 0.31634/1.5709 = **0.201 → 0.20** |
| +2 | 0.2842 | 0.7464 | (2.2080×0.2842 + 0.31×0.7464)/2.5180 = 0.85891/2.5180 = **0.341 → 0.34** |
| +3 | 0.4303 | 0.8943 | (3.1266×0.4303 + 0.31×0.8943)/3.4366 = 1.62260/3.4366 = **0.472 → 0.47** |
| +4 | 0.5418 | 0.9514 | (4.0178×0.5418 + 0.31×0.9514)/4.3278 = 2.47179/4.3278 = **0.571 → 0.57** |

This vector (0.20 / 0.34 / 0.47 / 0.57) is *higher* than last run's 0.18 / 0.31 / 0.44 / 0.54, and the mechanism is the exact mirror of last week's. With `g` back below 1, the weight `g^s` **decreases** with time-from-anchor, so importations are pulled *earlier* within each window, leaving more time for a second generation to appear and be confirmed before the horizon; the one-day-longer windows and the slightly larger in-flight term add a little more. A declining epidemic therefore lowers `p_imported` (via H_k) while mildly raising the *conditional* share of it that can mature into detected local transmission inside the same window.

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.57 = **0.2565 < 1** guarantees p_local ≤ p_imported at every cell.

Worked example, **South Sudan +4**: 0.04649041 × 0.45 × 0.57 = 0.04649041 × 0.2565 = **0.01192479 → 0.01**.
Worked example, **Rwanda +4**: 0.05838275 × 0.26 × 0.57 = 0.05838275 × 0.1482 = **0.00865232 → 0.01**.
Worked example, **Angola +1**: 0.00345002 × 0.38 × 0.20 = 0.00345002 × 0.076 = **0.00026220 → 0.01** (floor).

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| South Sudan | 0.45 | 0.00154 | 0.00418 | 0.00785 | **0.01192** |
| Rwanda | 0.26 | 0.00112 | 0.00304 | 0.00570 | **0.00865** |
| Burundi | 0.42 | 0.00100 | 0.00271 | 0.00509 | **0.00775** |
| Republic of the Congo | 0.38 | 0.00071 | 0.00194 | 0.00364 | **0.00555** |
| Central African Republic | 0.45 | 0.00069 | 0.00188 | 0.00353 | **0.00538** |
| Tanzania | 0.35 | 0.00038 | 0.00104 | 0.00197 | **0.00300** |
| Zambia | 0.35 | 0.00033 | 0.00090 | 0.00169 | **0.00257** |
| Kenya | 0.26 | 0.00028 | 0.00075 | 0.00142 | **0.00216** |
| Angola | 0.38 | 0.00026 | 0.00071 | 0.00135 | **0.00205** |

Note the ordering change: **Rwanda now ranks 2nd on `local_transmission`** (it was 3rd last run), because its higher importation hazard now outweighs Burundi's higher q. On `imported_case` Rwanda remains 1st and Burundi drops from 3rd to 3rd-but-much-closer-to-RoC.

**Rounding-floor disclosure — important.** The genuine `local_transmission` values span 0.00026–0.01192. At 2 dp, **all 36 neighbour cells report 0.01**: six of them (South Sudan at +3 and +4, and the +4 values of Rwanda, Burundi, RoC and CAR) round there naturally, and the remaining 30 sit at the **0.01 floor** per the instruction to avoid degenerate 0.00 values. The reported `local_transmission` block is therefore completely flat and carries **no** information beyond "below 0.015"; the real, strictly ordered values are the table above, and `ANY_NEIGHBOUR` is computed from those unrounded values so the floor does not propagate into the aggregate. This is a resolution artefact of a 2-dp format applied to genuinely rare events, not a claim that the nine neighbours are equally at risk.

## 7. ANY_NEIGHBOUR aggregate

**Stated assumption:** approximate independence across neighbours, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and then rounded. This is an approximation: the true risks are **positively correlated**, since they share one driver (DRC's epidemic intensity and its geography), so a regional surge would raise all of them together. Positive correlation makes the true P(≥1) *lower* than the independence product, so these aggregates are, if anything, mildly upper-biased.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ), Σλ = 0.0555.

- +1: 1.5709 × 0.0555 = 0.08718495; e^−x = 1 − 0.08718495 + 0.00380061 − 0.00011045 + 0.00000241 − 0.00000004 = 0.91650758 → ANY = 0.08349242 → **0.08**
- +2: 2.5180 × 0.0555 = 0.13974900; e^−x = 1 − 0.13974900 + 0.00976489 − 0.00045488 + 0.00001589 − 0.00000044 = 0.86957646 → ANY = 0.13042354 → **0.13**
- +3: 3.4366 × 0.0555 = 0.19073130; e^−x = e^−0.2 × e^0.00926870 = 0.81873075 × 1.00931178 = 0.82635452 → ANY = 0.17364548 → **0.17**
- +4: 4.3278 × 0.0555 = 0.24019290; e^−x = e^−0.25 × e^0.00980710 = 0.77880078 × 1.00985536 = 0.78647624 → ANY = 0.21352376 → **0.21**

Bounds check against the **reported (rounded/floored)** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.02 | 0.08 | 0.11 | OK |
| +2 | 0.03 | 0.13 | 0.14 | OK |
| +3 | 0.05 | 0.17 | 0.20 | OK |
| +4 | 0.06 | 0.21 | 0.24 | OK |

Against unrounded values at +4: Σ = 0.23586034 ≥ ANY 0.21352376 ≥ max 0.05838275. OK.

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.00631707, Σp²/2 = 0.00000302 → ln∏ = −0.00632009 → ∏ = 0.99369983 → ANY = 0.00630017 → **0.01**
- +2: Σp = 0.01714733, Σp²/2 = 0.00002214 → ln∏ = −0.01716947 → ∏ = 0.98297709 → ANY = 0.01702291 → **0.02**
- +3: Σp = 0.03223054, Σp²/2 = 0.00007813, Σp³/3 = 0.00000030 → ln∏ = −0.03230897 → ∏ = 0.96820740 → ANY = 0.03179260 → **0.03**
- +4: Σp = 0.04904713, Σp²/2 = 0.00018069, Σp³/3 = 0.00000107 → ln∏ = −0.04922889 → ∏ = 0.95196321 → ANY = 0.04803679 → **0.05**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ Σ |
|---|---|---|---|---|
| +1 | 0.01 | 0.01 | 0.09 | OK |
| +2 | 0.01 | 0.02 | 0.09 | OK |
| +3 | 0.01 | 0.03 | 0.09 | OK |
| +4 | 0.01 | 0.05 | 0.09 | OK |

Against unrounded values at +4: Σ = 0.04904713 ≥ ANY 0.04803679 ≥ max 0.01192479. OK.

ANY(local) ≤ ANY(imported) at every horizon: 0.01 ≤ 0.08; 0.02 ≤ 0.13; 0.03 ≤ 0.17; 0.05 ≤ 0.21. OK.

Note that the `ANY_NEIGHBOUR` rows are the only place in this forecast where the differentiation between neighbours fully survives rounding — the aggregate is built from the unrounded per-neighbour hazards and is the most informative number in the CSV.

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, rolling 7-day clean-endpoint windows). Now 501 and falling for six consecutive rolling windows. A week ending ~2026-09-25 below **~450** would push `g` to ≈0.92 and the +4 `ANY_NEIGHBOUR` imported figure toward ~0.19; a rebound above **~570** would restore `g` to ≈1.00 and the +4 aggregate to ~0.23.
2. **Deaths per day** (34.1/day over 09-11 → 09-18, down from 43.3/day the week before; `g_deaths` 0.98 → 0.92). This column confirmed the case decline *synchronously* rather than at the usual 1–2 week lag, which is slightly unusual and worth watching: if deaths were merely reported-late, they will rebound next week.
3. **Whether the decline is confirmed or the rebound resumes.** The weekly series has now swung 487 → 577 → 591 → 501 in four weeks. One down-week after two up-weeks is a turn, not a trend. The single most informative datum next run is the week ending ~2026-09-25.
4. **`national_suspected_cases_in_isolation` — promoted to the top tier of indicators.** It broke out of its 738–869 four-week range to 905/938/930/905 (09-13…09-16) while confirmed incidence fell. If the next SitReps show the isolation stock staying high *and* confirmed incidence recovering, the "lab backlog" reading is right and `g` should go back above 1. If the stock stays high while confirmations keep falling, the "surveillance intensification" reading is right and `g` should go lower still.
5. **`national_suspected_cases_under_investigation`** — frozen at **13 393 (2026-08-04)** for 45 days. Its resumption is the last remaining test of whether the confirmed curve is detection-limited.
6. **Uganda's `dashboard_as_of_date` actually advancing past 2026-07-28.** Stuck for eight runs while `dashboard_updated_relative` slid 7 → 10 → 21 → 28 → 35 → 42 → 49 → **56** days. Until it moves, the 89-day case-free run is only verified to 2026-07-28, and this is the largest single source of "absence of evidence" in the forecast.
7. **Uganda's `total_persons_tested` resuming its rise with cumulative confirmed still 20** (unchanged at 3525 for five runs). Each further increment would be a dated negative observation justifying a tighter shade; conversely the flat line at 20 cases breaking, or `active_contacts_under_follow_up` returning above 0, would reopen the eastern export corridor and restore Kenya's and Tanzania's Uganda-mediated hazard.
8. **Any refresh of `README_bdbv2026_mobility_data.md` or the underlying mirror.** Its manifest `checked_at` is **2026-07-27** and the snapshot is unchanged since; the IDP series ends 2025-12-22 and the Flowminder cohort follow-up ends 2026-06-08. A refreshed cross-border PoE table, or any layer extended into September, would be the highest-value single update available — and a change in the *provinces* covered would immediately re-rank §5.3.
9. **A new `data/processed/<country>/` folder appearing in the pipeline** — the operational signal that a neighbour has become affected, and the resolution mechanism for the `imported_case` events forecast here.
10. **Publication of DRC subnational (provincial / health-zone) case counts.** Still the single highest-value missing input. The mobility corpus now tells me which provinces the response is *analysing*; it does not tell me how many cases are in each, which is what would convert §5.3 fully from structural prior to evidence.
11. **Further `github_parser_conflicts` on recent dates, and whether the GitHub mirror catches up past 2026-09-16.** Two new conflicts appeared this week (09-13, 09-15), both the recurring "recovered = 7" grid mis-capture. If that artefact ever contaminates the confirmed or deaths column, the anchor would need re-selection.

## 9. Key uncertainties

1. **There is still no subnational DRC *case* series.** The new mobility corpus (§1.3) tells me which provinces the outbreak response is analysing — Ituri, Nord-Kivu, Haut-Uele, western Tshopo — which is a genuine and substantial upgrade over the previous eight runs, but it is a statement about analytical scope, not about current case density. If active transmission has since shifted west (Kinshasa / Kongo Central) or north, Republic of the Congo, Angola and CAR are materially under-forecast here and Rwanda/South Sudan over-forecast. This remains the dominant uncertainty, though it is smaller than it was.
2. **The mobility layers are stale relative to the anchor.** Manifest `checked_at` 2026-07-27; PoE table `retrieved_on` 2026-05-18; IDP series ends **2025-12-22**, i.e. before the outbreak; Flowminder cohort follow-up ends 2026-06-08. They encode connectivity *structure*, which changes slowly, not current transmission, which does not.
3. **The PoE table measures only the Uganda border.** Using it to re-rank Rwanda, South Sudan and Burundi required combining its province attribution (evidence) with unmeasured assumptions about crossing volumes elsewhere (**SP**). A comparable table for the Rwanda or Burundi borders could reverse the Burundi demotion.
4. **The three DRC columns now disagree in direction** (cases 0.96, deaths 0.92, isolation stock 1.09). The blended g = 0.97 sits between a "real decline" reading (g ≈ 0.93) and a "confirmation backlog" reading (g ≈ 1.03). At the extremes the +4 `ANY_NEIGHBOUR` imported figure would be ~0.20 or ~0.22 — the 2-dp output is only mildly sensitive, but the *direction* of next week's revision hinges on which reading is right.
5. **The anchor rests on a single source leg.** 2026-09-18 comes from SitRep n.127 only; the GitHub mirror stops at 2026-09-16. It is the *primary* leg and is monotone against both neighbours, but it has not been cross-validated. Using 2026-09-16 (7475) as the anchor instead would give a 7-day increment of 533 rather than 501 and would move `g_cases` to ≈0.99 and H₄ to ≈4.44 — about a 3 % change in the aggregates. Immaterial at 2 dp.
6. **The turn back down rests on one week.** Expected onsets have gone 1.01 → 0.60 → 0.417 → 0.586 → 0.485 → 0.245 → 0.276 → 0.300 → 0.240 across nine runs, while the underlying weekly increment has swung 648 → 487 → 591 → 501 within six weeks. These probabilities should be read as an order of magnitude, not a fine calibration.
7. **Detection is part of the event.** `imported_case` requires laboratory confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection probability; strong-surveillance neighbours (Rwanda, Kenya) the reverse. Both directions are folded into a single λ, conflating two distinct processes.
8. **Uganda contributed no new case information for a fifth consecutive run and its as-of date is 56 days stale.** A post-2026-07-28 Ugandan importation, or any third-country event, would be unobservable here. This is the main reason the ×0.81 shade was held rather than tightened.
9. **q = 0.333 rests on one country and 15 importations**, all from before 2026-06-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
10. **The delay distribution F_D behind the f vector is entirely a structural prior**, as is the 0.5 / 0.3 / 0.2 column weighting behind `g` and the 0.31 in-flight term. Together these move H₄ by roughly ±10 % and f₄ by roughly ±0.15. Because F_D is unchanged from the last three runs, the f-vector *change* (0.18/0.31/0.44/0.54 → 0.20/0.34/0.47/0.57) is fully attributable to the measured `g` and the one-day-longer windows.
11. **Independence for ANY_NEIGHBOUR is false** (shared driver) — the aggregates are mildly upper-biased; see §7.
12. **No WHO regional risk assessment, IHR/PoE policy document or vaccine-deployment record is in this repository.** The only *evidence* proxies for PoE intensity and preparedness are Uganda's screening and testing counters (5465 screened; 2105 inbound / 1714 outbound; 3525 tested) and the Imperial PoE passenger volumes; all further preparedness differentiation is a **structural prior**.
13. **The 0.01 reporting floor still swallows the entire `local_transmission` block** (all 36 neighbour cells) and now touches two `imported_case` cells (Zambia +1, Angola +1), up from one last week. The unrounded tables in §5.4 and §6 are the substantive output.
14. **Anchor mismatch between source countries.** The single `anchor_date` 2026-09-18 is DRC's; Uganda's case series is verified only to 2026-07-28, i.e. 52 days older.
15. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and so pulls the base rate down slightly.
16. **The re-ranking in §5.3 is the first ordering change in nine runs**, and it rests on a single newly-arrived document whose own author flags several defects in the underlying data (byte-identical inflow/outflow matrices, non-origin-specific short-trip matrices, ~24 silently dropped zone labels including Rutshuru and Kilo). I kept the share moves modest (largest single move: Burundi −0.025) for that reason.

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 2 dp, none 0.00 or 1.00 (range 0.01–0.21). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs (equality only where both sit at 0.01; strict in the unrounded values everywhere, since max q·f = 0.2565 < 1). OK
- `max_i p_i ≤ ANY ≤ Σ_i p_i` for both events at all four horizons (§7 tables), checked against rounded and, at +4, unrounded values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC;Uganda` on every row; `anchor_date` = 2026-09-18 on every row; `days_from_anchor` = 9/16/23/30 matching +1/+2/+3/+4 (horizon_dates 2026-09-27 / 10-04 / 10-11 / 10-18, all Sundays on/after `forecast_date` 2026-09-22). OK
- **DRC and Uganda never appear as `neighbour_country`.** OK
- Every epidemiological figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/README_bdbv2026_mobility_data.md`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP / structural prior**. OK
- Matching-date agreement between the GitHub per-column series and the combined CSV verified at 2026-09-16 on all four live columns. Two new matching-date disagreements (2026-09-13, 2026-09-15) exist; both are confined to `national_cumulative_recovered_cases` and were resolved upstream in favour of the mirrored INSP series, which is the authoritative leg — neither touches the confirmed-case or confirmed-death columns used here. Prior reconciliations (2026-08-08, 2026-08-25, in favour of the primary INSP SitRep parse) retained. The recurring "recovered = 7" mis-capture on 2026-09-17 was rejected upstream and is not used. OK
- No `forecasts/spread/2026-09-22.csv` existed before this run, so no `_v2` suffix was needed. OK
