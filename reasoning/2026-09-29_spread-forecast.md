# Cross-border spillover forecast — BDBV 2026 outbreak, source country DRC

- **forecast_date:** 2026-09-29 (Tuesday; supplied by the pipeline runtime contract and independently corroborated in-repo — see §3)
- **Information cutoff:** 2026-09-29T00:00:00Z
- **anchor_date:** 2026-09-26; **anchor:** cumulative confirmed cases **8 067**, cumulative confirmed deaths **3 901** (INSP SitRep **n.135**)
- **source_countries:** `DRC`
- **Output CSV:** `forecasts/spread/2026-09-29.csv` (80 data rows + header; **no `_v2` suffix** — `forecasts/spread/` contained 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15 and 09-22 only before this run)
- **Prior:** `forecasts/spread/2026-09-22.csv` + `reasoning/2026-09-22_spread-forecast.md`, used as a prior and scored in §2. Not copied.

This file forecasts **spillover risk to DRC's nine land neighbours only**. DRC never appears as a `neighbour_country`.

**Scope note.** Only population-level outbreak-surveillance counts, published epidemiological summaries and aggregate mobility statistics were used. Nothing in this analysis touches laboratory, clinical, sample-handling or other operational-protocol material, and none was read from or reconstructed for any source.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected-in-isolation / suspected-under-investigation; daily rows 2026-05-14 → **2026-09-26** (128 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date`/`latest_value` now **2026-09-21** for confirmed (7 773), deaths (3 759), recovered (1 935), in isolation (839); `insp_fallback` for **2026-09-26 (SitRep n.135)**; new `insp_gap_fallbacks` for 2026-09-20 (n.129), 09-22 (n.131), 09-23 (n.132), 09-24 (n.133), 09-25 (n.134), 09-26 (n.135); `parser_preferred_dates` (2026-08-08, 2026-08-25); full `github_parser_conflicts` log, whose **last entry is still 2026-09-15** |
| `data/processed/README_bdbv2026_mobility_data.md` | Unchanged since last run (review date 2026-09-17; manifest `checked_at` 2026-07-27). Cross-border PoE passenger volumes DRC→Uganda by health zone; province/health-zone scope of every outbreak-response mobility layer; data-quality caveats. Sole geographic evidence in-repo |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows); cumulative flat at **20** since **2026-06-21** (last new case, +1 that day) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields: imported 15 / local 5, contacts 831 listed / 821 completed / 0 active, alerts 604 / 594 verified, admissions 0, travellers screened 5 465 (inbound 2 105 / outbound 1 714), `total_persons_tested` 2 482 → **3 525**, deaths 2, recoveries 18 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 63 days ago"**, `case_series_end` 2026-07-28, `latest_cumulative_confirmed_cases` **20**, `latest_total_persons_tested` **3 525** |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log; **one new entry this run** (2026-09-26: `2026-09-22_n131_INSP_report.pdf` superseded by a revised repost of n.131) |
| `reasoning/2026-09-22_spread-forecast.md`, `forecasts/spread/2026-09-22.csv` | Prior: hazard-model structure (Poisson onset hazard, per-neighbour shares, q vector, F_D, in-flight term), previous λ/Σλ/g/H/f values, and the +1 probabilities scored in §2 |

### 1.1 Authority, source agreement, and the choice of anchor

All DRC figures are **INSP / national MoH**; there is no aggregator anywhere in the chain and therefore no MoH-vs-aggregator conflict. The GitHub per-column mirror has **caught up substantially** this week — its `latest_date` moved 2026-09-16 → **2026-09-21** — and it agrees **exactly** with the combined CSV on that matching date: confirmed 7 773 / deaths 3 759 / recovered 1 935 / in isolation 839. That is the strongest cross-validation of the recent series since this forecast series began.

The five most recent rows (09-22 … 09-26) are **primary-SitRep-only**, from `insp_gap_fallbacks` / `insp_fallback`:

| Date | Source | confirmed | deaths |
|---|---|---|---|
| 2026-09-21 | GitHub **and** CSV (doubly sourced) | 7 773 | 3 759 |
| 2026-09-22 | SitRep n.131 | 7 820 | 3 779 |
| 2026-09-23 | SitRep n.132 | 7 890 | 3 799 |
| 2026-09-24 | SitRep n.133 | 7 946 | 3 833 |
| 2026-09-25 | SitRep n.134 | 7 989 | 3 852 |
| **2026-09-26** | SitRep **n.135** | **8 067** | **3 901** |

**Anchor = 2026-09-26.** It is the latest date on or before the cutoff carrying either cumulative confirmed cases or cumulative confirmed deaths — in fact both — and its source is the *primary* INSP SitRep PDF (n.135), the most authoritative leg in the chain. Both values are monotone against every preceding day. `days_from_anchor` to the four horizons = **8 / 15 / 22 / 29**.

**Resolved-conflict status.** `github_parser_conflicts` gained **no new entries** this run; its last two remain 2026-09-13 and 2026-09-15, both the recurring mis-capture of `national_cumulative_recovered_cases` as "7", both resolved `github_retained`. Neither touches confirmed cases or confirmed deaths. The older reconciliations stand (2026-08-08 confirmed 4 294 / deaths 1 960 and 2026-08-25 deaths 2 744, both `parser_preferred_override` in favour of the primary SitRep parse); neither is a window endpoint below, so they have nil effect at 3 dp.

### 1.2 Data integrity — one new, material problem

Confirmed cases and confirmed deaths are **monotone without exception from 2026-08-06 to the anchor**. The eight new confirmed values since the last anchor are 7 672, 7 733, 7 773, 7 820, 7 890, 7 946, 7 989, **8 067**; the eight new death values are 3 699, 3 732, 3 759, 3 779, 3 799, 3 833, 3 852, **3 901**. Both columns are clean at every window endpoint used in §4.

Three defects, none of which touches the two columns that drive this forecast:

1. **2026-09-16 deaths is now blank** in the CSV (it carried 3 605 at the previous anchor). This is a silent upstream revision. I avoid 09-16 as a death-window endpoint; the confirmed value 7 475 on that date is still present and still agrees with the mirror.
2. **2026-08-05** still has no confirmed value (its gap-fallback captured a malformed grid). Cumulative series, clean endpoints ⇒ no bias.
3. **SitRep grids n.132 / n.133 / n.134 (2026-09-23 / 24 / 25) are partially corrupted.** Each records `national_cumulative_recovered_cases` as **70 / 56 / 43** — impossible for a column that stood at 1 951 on 2026-09-22. The combiner correctly refused all three (the CSV carries blanks). **This matters because the same three grids are the only source of the `national_suspected_cases_in_isolation` values 453 / 446 / 474**, which would otherwise read as a ~49 % collapse from 885 on 09-22. I therefore treat those three isolation values as **suspect** and exclude them from the isolation trend in §4.1. See §4.1 for the sensitivity.

### 1.3 Geographic resolution — unchanged from last run

`data/processed/README_bdbv2026_mobility_data.md` is unchanged (review date 2026-09-17; snapshot unchanged since `checked_at` 2026-07-27). A re-read confirms the two facts that drive the per-neighbour ordering:

- **A quantified DRC→Uganda corridor.** `processed/cross_border__poe_passengers__static.csv` (7 rows; Imperial College MRC GIDA report of 18 May 2026): Ariwara/Odramacaku 448 daily · 3 137 weekly; Aru/Vurra 566 · 3 964; Binza/Busanza 131 · 919; Boga/Ntoroko Main 264 · 1 846; Kamango/Busunga 1 308 · 9 158; Mahagi/Goli 593 · 4 150; Mutwanga/Mpondwe 1 047 · 7 326. Hand-summed total = **4 357 passengers/day, 30 500/week**, all seven PoEs in **Ituri (4) and Nord-Kivu (3)**. Direction measured is *into Uganda*, i.e. outward exportation pressure from the affected provinces.
- **The outbreak's analytical geography is the north-east.** Flowminder short-trip cohort origins are Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri) and Beni, Butembo, Katwa (Nord-Kivu); the March 2026 Flowminder provincial extracts cover Ituri, Nord-Kivu, Haut-Uele and western Tshopo; the IOM DTM 44-zone universe is "Ituri, Nord-Kivu and adjacent", naming the border zones Aru, Ariwara, Adi, Adja, Mahagi, Biringi, Laybo (far north-east Ituri) and Goma, Rutshuru, Beni, Butembo, Oicha (Nord-Kivu). **South Kivu appears in none of the outbreak-scoped layers.**

Limits, restated: the PoE table measures **only** the Uganda border, so relative crossing volumes elsewhere remain a structural prior (**SP**); all layers are pre- or early-outbreak snapshots (IDP series ends 2025-12-22); there is still **no DRC subnational case series**; and the README's own author flags byte-identical March inflow/outflow matrices, non-origin-specific short-trip matrices, and ~24 silently dropped zone labels. I use these data **qualitatively, for ordering only**, never to set the hazard level.

**Still absent from the repository:** any WHO risk assessment, IHR/PoE policy document, vaccination record, or third-country case data. Where the task asks me to weigh "WHO's overall regional risk level" and neighbour preparedness, the only *evidence* is Uganda's screening/testing/alert counters plus the PoE volumes; all further differentiation is labelled **SP**. **Drivers I could not assess from evidence:** border-closure or entry-screening policy in any neighbour; vaccination coverage (ring or PoE-worker) anywhere; displacement flows during 2026; and the current *subnational* location of DRC transmission.

---

## 2. Scoring the mounted prior (2026-09-22, +1 horizon = 2026-09-27)

The 2026-09-22 forecast's +1 horizon has now passed. Its `imported_case` values were 0.02 (Rwanda, South Sudan), 0.01 (Burundi, RoC, CAR, Tanzania, Kenya, Zambia, Angola) and **0.08** for `ANY_NEIGHBOUR`; `local_transmission` was 0.01 everywhere (floored) with ANY 0.01.

**What the repository now shows for that window.** `data/processed/` still contains exactly one country sub-folder (`uganda/`), whose case series is unchanged (cumulative 20, last new case 2026-06-21) and whose 15-field snapshot is identical for a **sixth** consecutive run. No new `data/processed/<country>/` folder appeared. The pipeline is demonstrably live over the scored window (SitRep n.135 of 2026-09-26 ingested; the GitHub mirror advanced to 09-21; a supersession logged on 2026-09-26). **No neighbour is recorded as having reported a BDBV case by 2026-09-27.**

**Verdict.** All nine neighbour × event outcomes at +1 resolved "no event", and the prior assigned ≤ 0.02 to each and 0.08 to the aggregate. The forecast was not falsified and was well calibrated for a null week — this is now the **tenth consecutive** null week. Its pre-registered leading indicator #1 ("a week ending ~2026-09-25 below ~450 would push `g` to ≈ 0.92") realised at **395–405** (§4.1), i.e. below the trigger, and `g` duly moved further down.

**What I changed as a result.**

1. **Framing (largest change, and it is imposed by this run's task specification, not by new evidence).** The neighbour set is now DRC's **nine land neighbours including Uganda** and **excluding Kenya**; `source_countries` = `DRC` alone; probabilities report to **3 dp**. The prior run treated Uganda as a second source country and Kenya as a target. Uganda therefore enters as a forecast target for the first time, and — because the event counts a case of any origin, "also in countries that have had cases before" — it is by a wide margin the highest-risk cell in the table. Uganda's hazard is derived from its **own** data (§5.2), not from the never-affected-country base rate.
2. **`g` cut 0.97 → 0.89** on measured data: every one of eight case cuts and six death cuts now reads below 1, most below 0.90 (§4.1).
3. **Intensity ratio cut 1.244 → 0.973**: current weekly incidence has fallen below the outbreak's running mean for the first time in this series.
4. **In-flight term cut 0.31 → 0.30** on a shorter anchor→forecast gap (4 d → 3 d).
5. **The isolation column was down-weighted, not read as collapsing**, because the three SitReps supplying the low values also carry a demonstrably impossible recovered value (§1.2, §4.1).
6. **Per-neighbour shares unchanged** (renormalised after Kenya's removal): no new geographic evidence arrived.

---

## 3. Neighbour set and horizons

**Neighbour set (9, per the task specification):** **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia.**

**Exclusions.** DRC itself (source, never a target row). Countries with only isolated imported or medevac cases and no DRC land border (e.g. France, Germany) — excluded by rule; there is in any case no in-repo evidence of any such case. Kenya — no DRC land border, so out of scope this run despite appearing in earlier runs under a different framing. Maritime-only states.

Border adjacency is static geography, used **only** to enumerate the target set; every risk-relevant judgment is separately sourced or labelled **SP**.

**Weekday confirmation (in-repo).** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_text` = "**Tuesday**, 28 July 2026" and `dashboard_updated_relative` = "**Updated 63 days ago**". 2026-07-28 + 63 d = **2026-09-29**, and 63 = 9 × 7, so `forecast_date` is a **Tuesday**, exactly as the runtime contract states. The anchor 2026-09-26 is therefore a **Saturday**, and the four horizons are Sundays.

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-09-26) | weeks from anchor |
|---|---|---|---|---|
| +1 | 2026-10-04 | Sunday | 8 | 1.142857 |
| +2 | 2026-10-11 | Sunday | 15 | 2.142857 |
| +3 | 2026-10-18 | Sunday | 22 | 3.142857 |
| +4 | 2026-10-25 | Sunday | 29 | 4.142857 |

Probabilities are **cumulative**: P(the event is observed at least once after the information cutoff and by `horizon_date`).

---

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-09-26

- Cumulative confirmed cases **8 067**; confirmed deaths **3 901** (SitRep n.135).
- Crude CFR = 3 901 / 8 067 = **48.36 %**, versus 3 676 / 7 614 = 48.28 % at the prior anchor. Flat, as it has been all outbreak.
- Suspected cases under investigation: last available **13 393 (2026-08-04)** — **53 days** stale.

**The decline that began last week has broadened and deepened.** Non-overlapping 7-day blocks on the anchor (Saturday) phase, all endpoints clean:

| Block | Δ confirmed | per day |
|---|---|---|
| 08-08 (4 294) → 08-15 (4 945) | 651 | 93.00 |
| 08-15 → 08-22 (5 514) | 569 | 81.29 |
| 08-22 → 08-29 (6 041) | 527 | 75.29 |
| 08-29 → 09-05 (6 604) | 563 | 80.43 |
| 09-05 → 09-12 (7 200) | 596 | 85.14 |
| 09-12 → 09-19 (7 672) | **472** | 67.43 |
| 09-19 → **09-26 (8 067)** | **395** | 56.43 |

Rolling 7-day windows across the new week (all endpoints clean): 472 (to 09-19), 475, 428, 416, 415, 405, 375, **395** (to 09-26). Against 501 at the previous anchor, that is a fall of ~21 % in two weeks and it is not an endpoint artefact — eight consecutive windows sit below the previous anchor value. Daily increments over the eight new days: 58, 61, 40, 47, 70, 56, 43, 78 = **453 / 8 = 56.6 per day**, against 69.0/day the week before and ~85/day the week before that.

**Robustness of the trend reading to how the windows are cut** (all by hand):

| Cut | Implied weekly ratio |
|---|---|
| 1-week ratio 395 / 472 | **0.837** |
| 2-week endpoint ratio (596 → 395): (395/596)^(1/2) | **0.814** |
| 14-day block pair: 08-29→09-12 (+1 159) vs 09-12→09-26 (+867): (867/1159)^(1/2) | **0.865** |
| Log-linear regression through 7 Saturday-phase weekly totals (651, 569, 527, 563, 596, 472, 395), slope −0.0624868/wk | e^−0.0624868 = **0.939** |
| Log-linear regression through the last four weekly totals (563, 596, 472, 395), slope −0.1095184/wk | **0.896** |
| Geometric mean of the three successive ratios from 563: (395/563)^(1/3) | **0.889** |
| 16-day block pair: 08-25→09-10 (+1 309, 81.81/d) vs 09-10→09-26 (+1 045, 65.31/d): (1045/1309)^(7/16) | **0.906** |
| Log-linear regression through the 8 rolling 7-day windows 09-19…09-26, slope −0.0309131/day | e^−0.2163917 = **0.805** |

Unweighted mean of the eight cuts = 6.933 / 8 = **0.867**. Unlike last week, **the cuts now agree**: the widest spread is 0.805–0.939 and every single cut is below 1. Adopted **g_cases = 0.87**.

**Deaths (non-overlapping 7-day blocks, Saturday phase, clean endpoints):**

| Block | Δ deaths | per day |
|---|---|---|
| 08-08 (1 960) → 08-15 (2 325) | 365 | 52.14 |
| 08-15 → 08-22 (2 642) | 317 | 45.29 |
| 08-22 → 08-29 (2 911) | 269 | 38.43 |
| 08-29 → 09-05 (3 175) | 264 | 37.71 |
| 09-05 → 09-12 (3 475) | 300 | 42.86 |
| 09-12 → 09-19 (3 699) | **224** | 32.00 |
| 09-19 → **09-26 (3 901)** | **202** | 28.86 |

Rolling 7-day death windows: 224 (to 09-19), 222, 214, 202, [09-23 unavailable — 09-16 deaths blank, §1.2], 194, 176, **202**. Cuts: 1-week ratio 202/224 = **0.902**; 2-week endpoint (300 → 202)^(1/2) = **0.821**; 14-day pair 564 vs 426 → **0.869**; regression through the 7 Saturday blocks (slope −0.0842973/wk) → **0.919**; regression through the last four (slope −0.1095184/wk) → **0.896**; regression through the 7 available rolling windows (slope −0.0259855/day) → **0.834**. Mean = 5.241 / 6 = **0.874**. Adopted **g_deaths = 0.87**.

**Deaths now confirm the case decline for a second consecutive week**, which is the independent corroboration last week's file asked for: its leading indicator #2 warned that "if deaths were merely reported-late, they will rebound next week." They did not (239 → 224 → 202 on the two phases used). The two leading columns agree, and they agree on a materially lower level than a fortnight ago.

**Isolation stock — handled with care this run.** Clean values only (excluding the suspect n.132/133/134 grids, §1.2):
- 09-13…09-16 (905, 938, 930, 905) = 3 678 / 4 = **919.50** (centre 09-14.5)
- 09-19, 09-21, 09-22 (886, 839, 885) = 2 610 / 3 = **870.00** (centre 09-20.67)

Step: 870.00 / 919.50 = 0.946166 over 6.167 d ⇒ per week 0.946166^(7/6.167) = e^(−0.055338 × 1.135) = e^−0.062809 = **0.939**. Adopted **g_isolation = 0.94**.

*Sensitivity, stated plainly.* Including the suspect 09-23/24/25 mean (1 373 / 3 = 457.67) would give 457.67 / 870.00 = 0.526057 over 3.33 d ⇒ a weekly ratio of **0.26**, which is not credible as a hazard multiplier and which I reject. Because the rejected reading would push `g` **down**, my choice of 0.94 is **conservative in the direction of a higher hazard**. If SitReps n.136+ confirm an isolation stock near 450, the true `g` is lower than adopted here and next week's forecast should fall further.

**Setting the hazard growth term g.** Same weights as the prior six runs (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2 — the weighting is a labelled **SP**, chosen for how directly each column proxies the export hazard):

0.5 × 0.87 + 0.3 × 0.87 + 0.2 × 0.94 = 0.4350 + 0.2610 + 0.1880 = **0.8840**.

I adopt **g = 0.89**, rounded marginally up from 0.884 for the same asymmetric caution used in earlier runs: a confirmation backlog would deliver deferred cases inside the horizon, and the isolation column is the one column I could not verify this week. **This revises last week's g = 0.97 sharply downward on measured data, and it is the first run in which all three columns point the same way.**

### 4.2 Uganda (authoritative: Uganda MoH dashboard) — now a forecast target, not a source

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21** (`+1` that day); the daily series is flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-09-26 − 2026-06-21 = **97 days** nominally case-free, of which only **37 days** (to 2026-07-28) are *verified* in this repository.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` **3 525**.
- PoE activity measurable: `travellers_screened` **5 465**; inbound 2 105; outbound 1 714.

**Nothing changed in Uganda's data for a sixth consecutive run** — all 15 snapshot fields identical. `dashboard_as_of_date` remains 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 → 28 → 35 → 42 → 49 → 56 → 63 days** across nine runs. A new Ugandan case after 2026-07-28 would be **unobservable in this repository**; this is the single largest "absence of evidence" problem in the forecast and it is handled explicitly by the exposure-discount in §5.2.

**Screening covers only a small fraction of the flow.** The dashboard reports 5 465 travellers screened cumulatively; the PoE table puts DRC→Uganda crossings through seven monitored points at ~30 500 **per week**. Even allowing that the counters measure different things, the order-of-magnitude gap says Uganda's 97 case-free days are **not** explained by interdiction at the border — which is evidence that the export-and-establish probability per crossing is genuinely very small, and is the standing basis for the level shade in §5.1.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥ 1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard does not track DRC's burden proportionally.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1 048 (2026-06-21). The count has since risen **7.70×** (1 048 → 8 067) with **zero** further importations recorded and no other neighbour appearing anywhere in this repository. The single observed country-onset sits at cumulative case ~13 of 8 067 = the first **0.161 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.0016. **The intensity-proportional model demonstrably over-predicts**; the true relationship is strongly saturating.
4. **The eastern flank is the exposed flank** — evidenced, not merely inferred (§1.3): every outbreak-response mobility layer is scoped to Ituri and Nord-Kivu (plus Haut-Uele and western Tshopo), and all seven measured PoEs lie in those two provinces.
5. **South Kivu sits outside that geography**, which keeps Burundi below its pre-09-22 rank (its only DRC frontier is South Kivu, via Uvira–Gatumba).
6. **Uganda's chains were closed and stayed closed** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up, 3 525 tested with cumulative confirmed still 20) — but that observation is now **60 days** older than the anchor.
7. **DRC's epidemic is declining, and for the first time all three columns agree.** Weekly confirmed 596 → 472 → **395**; weekly deaths 300 → 224 → **202**; clean-window isolation 919.5 → 870.0. The *level* (~400/week) keeps the export hazard non-trivial; the *direction* now discounts the far horizons meaningfully.
8. **The series is clean where it matters**, and better cross-validated than at any prior anchor (mirror now to 09-21, exact agreement on all four live columns).

**Indirect (weak) evidence on the eight never-affected neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live. I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is what licenses treating those eight as "not yet affected" at baseline.

---

## 5. Calibrating the importation hazard (arithmetic by hand)

The nine neighbours split into two evidentially distinct groups, and I calibrate them separately.

### 5.1 The eight never-affected neighbours — country-onset hazard

**Empirical base rate.**
- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-09-26 (anchor). Days = 17 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) + 26 (Sep) = **135 days = 19.285714 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure = 9 × 19.285714 = **173.571426 country-weeks**.
- Naive average onset hazard = 1 / 173.571426 = **0.00576133 per country-week** (prior runs: 0.00972 → 0.009044 → 0.008363 → 0.0079365 → 0.0073375 → 0.0068226 → 0.0064279 → 0.0061243; the denominator grew 10.3 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-09-26 = 9 + 31 + 31 + 26 = 97 days = 13.857143 weeks × 9 = **124.714287 country-weeks with zero onsets**, spanning the outbreak's peak.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 124.714287 = **0.00400917**/country-week.
- Rule-of-three 95 % upper bound: 3 / 124.714287 = **0.02405502**/country-week.
- Consistency of candidate means with the null, P(0 events) = exp(−124.714287 λ̄): at the adopted λ̄ = 0.00454067 → exp(−0.566262) = **0.57** (comfortable); at the unshaded 0.00560577 → exp(−0.699107) = **0.50** (comfortable); at 0.024055 → exp(−3.0) = **0.05** (unlikely). The adopted level sits comfortably inside the null.

**Scaling to current epidemic intensity.**
Mean weekly confirmed incidence over the whole window = 8 067 / 19.285714 = 8 067 × 7 / 135 = 56 469 / 135 = **418.29/week**.

Current weekly incidence, three cuts at the anchor:
- exact 7-day window 09-19 → 09-26: 8 067 − 7 672 = **395**
- mean of the last three rolling 7-day windows (to 09-24, 09-25, 09-26): (405 + 375 + 395)/3 = 1 175/3 = **391.67**
- 14-day rate 09-12 → 09-26: 867 / 2 = **433.50**

Adopted **407/week** (mean of the three = 1 220.17/3 = 406.72). Ratio = 407 / 418.29 = **0.973** (prior runs: 1.624 → 1.386 → 1.768 → 1.688 → 1.2608 → 1.4056 → 1.414 → 1.244). **This is the first anchor at which current incidence sits below the outbreak's running mean.**

Hazard ∝ incidence ⇒ current average neighbour onset hazard = 0.00576133 × 0.973 = **0.00560577**/country-week.

**Shade ×0.81, held for a fifth run** → **λ̄ = 0.00454067**/country-week.
- *Why not deeper, despite another 10.3 zero-onset country-weeks:* the accumulating null is **already fully absorbed** by the base rate itself, which fell 0.0061243 → 0.0057613 (−5.9 %) for exactly that reason; tightening the judgmental shade on the same evidence would double-count it. Against tightening: the Uganda dashboard is now 63 days stale and DRC's `under_investigation` 53 days stale, so a third-country event could be unobserved rather than absent; and the n.132–134 grid corruption (§1.2) means I could not verify one of the three trend columns.
- *Why not shallower:* the timing argument has tightened to **0.161 %** of integrated intensity; a **7.70×** rise in DRC's cumulative burden since the last importation has produced zero further country onsets; and ~30 500 measured weekly crossings with screening covering a small fraction of the flow make the null *more* informative, not less.

**Σλ over the eight never-affected neighbours** = 8 × 0.00454067 = 0.03632536 → **Σλ₈ = 0.0363**.

### 5.2 Uganda — re-importation hazard, derived from Uganda's own data

Uganda is already affected, so the never-affected base rate does not apply. The event for Uganda is *any* new officially confirmed case reported after the cutoff, which is a **re-importation-or-resurgence** hazard. Three candidate estimators, all from in-repo data:

1. **Intensity-proportional from the early cluster (rejected).** 15 importations over 2026-05-15 → 2026-06-21 = 37 days = 5.286 weeks ⇒ 2.838 importation-events/week, while DRC's mean weekly incidence in that window was ≈ (1 048 − 13)/5.286 ≈ 196/week. Scaling to the current 407/week (2.08×) would predict ≈ 5.9 importations/week — contradicted by ≥ 13.9 weeks of zero. This is the same saturation demonstrated in §4.3(3), in its starkest form. **Rejected.**
2. **Null-based, full nominal window.** Zero new confirmed cases over 2026-06-22 → 2026-09-26 = 13.857 weeks. Jeffreys: 0.5 / 13.857 = **0.03609**/week.
3. **Null-based, verified window only.** Zero over 2026-06-22 → 2026-07-28 = 37 days = 5.286 weeks. Jeffreys: 0.5 / 5.286 = **0.09459**/week.

Estimators 2 and 3 bracket the truth, and the gap between them *is* the dashboard-staleness problem. I resolve it by crediting the verified 5.286 weeks in full and the unverified 8.571 weeks at **65 %** (**SP**): a new Ugandan case would be a significant regional event likely reported through channels this repository does not mirror, so the unverified period is partial — not zero and not full — evidence of absence.

- Effective exposure = 5.286 + 0.65 × 8.571 = 5.286 + 5.571 = **10.857 weeks**.
- Jeffreys: 0.5 / 10.857 = **0.046053**/week.
- Intensity adjustment: over 2026-06-22 → 2026-09-26 DRC averaged (8 067 − 1 094)/13.857 = 6 973/13.857 = **503.2**/week; current is 407/week ⇒ ratio 407/503.2 = **0.809**. Adjusted: 0.046053 × 0.809 = 0.037257.

**λ_Uganda = 0.0373 per week.** No further ×0.81 shade is applied: unlike the never-affected neighbours' rate, this estimate is derived *directly* from the null rather than from an intensity-proportional extrapolation, so the shade's correction is already built in; applying it again would double-count.

**Sanity check.** This implies P(Uganda reports ≥ 1 new confirmed case by 2026-10-25) ≈ 0.125 — roughly a one-in-eight chance over four weeks, for the one country that has already imported 15 cases, sits across a border carrying ~30 500 measured weekly crossings from the two affected provinces, and would satisfy the event with a single case. Set against 97 days of observed silence spanning the epidemic's peak, and a declining source epidemic, ~12–13 % is the level I can defend; the ±1 estimator range above (0.029–0.077/week) would put it anywhere from ~10 % to ~24 %, so this number carries genuine uncertainty and is the single value most worth revisiting next week.

### 5.3 Per-neighbour weekly hazards λ

**Σλ₈ = 0.0363** is evidence-calibrated in §5.1; **λ_Uganda = 0.0373** in §5.2. Total **Σλ₉ = 0.0736**.

The *relative ordering* among the eight is carried forward from the 2026-09-22 run, which re-ranked them on the mobility evidence in §1.3. **No new geographic evidence arrived this run**, so the shares hold; they are renormalised after removing Kenya (share 0.061, remaining sum 0.939):

| Neighbour | prior share (of 9) | renormalised (of 8) | λ = share × 0.0363 |
|---|---|---|---|
| Rwanda | 0.250 | 0.250/0.939 = 0.266241 | **0.00966** |
| South Sudan | 0.199 | 0.211928 | **0.00769** |
| Burundi | 0.138 | 0.146965 | **0.00533** |
| Republic of the Congo | 0.108 | 0.115016 | **0.00418** |
| Central African Republic | 0.088 | 0.093717 | **0.00340** |
| Tanzania | 0.063 | 0.067093 | **0.00244** |
| Zambia | 0.054 | 0.057508 | **0.00209** |
| Angola | 0.039 | 0.041534 | **0.00151** |
| — | 0.939 | 1.000 | Σ = **0.03630** ✓ |
| **Uganda** | (was a source) | derived separately, §5.2 | **0.03730** |
| **Σλ₉** | | | **0.0736** |

Per-neighbour driver assessment (E = evidence-linked, **SP** = structural prior):

| Neighbour | λ /wk | Drivers |
|---|---|---|
| **Uganda** | 0.0373 | **E (up, decisive):** 15 realized importations + 5 local cases — the only demonstrated cross-border transmission in this outbreak. **E (up):** ~30 500 measured weekly crossings from Ituri/Nord-Kivu through 7 monitored PoEs, versus 5 465 travellers screened cumulatively ⇒ screening covers a small fraction of flow. **E (down):** 97 nominal case-free days (37 verified) spanning DRC's peak; 0 active contacts, 0 admissions, 98.8 % of 831 contacts through 21-day follow-up, 3 525 tested, 604 alerts with 98.3 % verified — a proven detection-and-containment system. **E (uncertainty, up):** dashboard 63 days stale, so a post-07-28 case would be invisible here. Highest λ by a factor of ~4. |
| **Rwanda** | 0.00966 | **E:** shares DRC's Nord-Kivu border; Goma, Rutshuru, Beni, Butembo and Oicha are in the outbreak-scoped DTM zone universe and Beni/Butembo/Katwa are Flowminder cohort origins. **E:** that same flank exported 15 cases to Uganda; 97 days since its last known export. **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ among the never-affected. |
| **South Sudan** | 0.00769 | **E:** 11 251 of the 30 500 measured weekly crossings run through the Aru/Ariwara/Mahagi tri-border belt (3 137 + 3 964 + 4 150, hand-summed), all DTM-universe zones; Haut-Uele, on the South Sudan border, is one of four provinces in the March Flowminder extracts. **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.00533 | **E (down):** its only DRC frontier is South Kivu, absent from every outbreak-scoped mobility layer. **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.00418 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's case data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank; western Tshopo appears in the March extracts but Tshopo touches no international border. |
| **Central African Republic** | 0.00340 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). **E (weak, up):** Haut-Uele in the March extracts is adjacent to the Bas-Uele/Nord-Ubangi belt fronting CAR. |
| **Tanzania** | 0.00244 | **E (weak, down):** its DRC frontier provinces (South Kivu, Tanganyika) are absent from the outbreak-scoped layers. **SP:** Lake Tanganyika (boat traffic, Kigoma) is a lower-volume, slower corridor than a road border; also borders Uganda, whose chains were extinguished as of the last verified observation. |
| **Zambia** | 0.00209 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul and far from the eastern flank; decent surveillance. |
| **Angola** | 0.00151 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |

### 5.4 Cumulative hazard multiplier by horizon

Windows are 8 / 15 / 22 / 29 days from the anchor (= 1.142857 / 2.142857 / 3.142857 / 4.142857 weeks) and the hazard decays at g = 0.89/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1)/ln g`, with ln 0.89 = −(0.11 + 0.00605 + 0.00044367 + 0.00003660 + 0.00000322 + 0.00000030) = **−0.11653347** (cross-checked as ln 89 − ln 100 = 4.488636 − 4.605170).

- t₁ = 1.142857: exponent = −0.13318111 → g^t = 0.87530658 → A₁ = 0.12469342 / 0.11653347 = **1.07002**
- t₂ = 2.142857: exponent = −0.24971458 → g^t = 0.77902306 → A₂ = 0.22097694 / 0.11653347 = **1.89625**
- t₃ = 3.142857: exponent = −0.36624805 → g^t = 0.69333183 → A₃ = 0.30666817 / 0.11653347 = **2.63159**
- t₄ = 4.142857: exponent = −0.48278152 → g^t = 0.61706414 → A₄ = 0.38293586 / 0.11653347 = **3.28606**

Plus a one-off **in-flight term of 0.30** (**SP**) — probability mass from an importation that has already crossed before the cutoff and surfaces inside the horizon: up-to-21-day incubation, a **3-day** anchor→forecast gap (2026-09-26 → 2026-09-29, one day shorter than last run), the DRC alert pool unmeasured since 2026-08-04 (53 d), Uganda's as-of date 63 days stale, and the isolation column unverifiable from 09-23. Moved 0.31 → 0.30: the shorter gap is the dominant mechanical driver; the worsening staleness terms keep it from falling to the ~0.28 a purely mechanical adjustment would imply.

- H₁ = 0.30 + 1.07002 = **1.37002**
- H₂ = 0.30 + 1.89625 = **2.19625**
- H₃ = 0.30 + 2.63159 = **2.93159**
- H₄ = 0.30 + 3.28606 = **3.58606**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24 (+ x⁵/120 where it matters at 3 dp).

**Worked examples.**
- **Uganda +4:** x = 3.58606 × 0.0373 = 0.13376004; x²/2 = 0.00894588; x³/6 = 0.00039886; x⁴/24 = 0.00001334; x⁵/120 = 0.00000036. p = 0.13376004 − 0.00894588 + 0.00039886 − 0.00001334 + 0.00000036 = 0.12520004 → **0.125**.
- **Rwanda +4:** x = 3.58606 × 0.00966 = 0.03464134; p = 0.03464134 − 0.00060001 + 0.00000693 − 0.00000006 = 0.03404820 → **0.034**.
- **South Sudan +1:** x = 1.37002 × 0.00769 = 0.01053545; p = 0.01053545 − 0.00005550 + 0.00000019 = 0.01048014 → **0.010**.
- **Angola +1:** x = 1.37002 × 0.00151 = 0.00206873; p = 0.00206873 − 0.00000214 = 0.00206659 → **0.002**.

| Neighbour | λ | +1 (unrounded → CSV) | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Uganda | 0.03730 | 0.04981801 → **0.050** | 0.07865442 → **0.079** | 0.10358173 → **0.104** | 0.12520004 → **0.125** |
| Rwanda | 0.00966 | 0.01314721 → **0.013** | 0.02099232 → **0.021** | 0.02792195 → **0.028** | 0.03404820 → **0.034** |
| South Sudan | 0.00769 | 0.01048014 → **0.010** | 0.01674734 → **0.017** | 0.02229173 → **0.022** | 0.02720004 → **0.027** |
| Burundi | 0.00533 | 0.00727561 → **0.007** | 0.01163776 → **0.012** | 0.01550393 → **0.016** | 0.01893219 → **0.019** |
| Republic of the Congo | 0.00418 | 0.00571031 → **0.006** | 0.00913832 → **0.009** | 0.01217928 → **0.012** | 0.01487794 → **0.015** |
| Central African Republic | 0.00340 | 0.00464724 → **0.005** | 0.00743944 → **0.007** | 0.00991791 → **0.010** | 0.01211857 → **0.012** |
| Tanzania | 0.00244 | 0.00333726 → **0.003** | 0.00534452 → **0.005** | 0.00712756 → **0.007** | 0.00871181 → **0.009** |
| Zambia | 0.00209 | 0.00285924 → **0.003** | 0.00457964 → **0.005** | 0.00610829 → **0.006** | 0.00746685 → **0.007** |
| Angola | 0.00151 | 0.00206659 → **0.002** | 0.00331085 → **0.003** | 0.00441691 → **0.004** | 0.00540032 → **0.005** |

**No floor was needed on any `imported_case` cell this run** — the move to 3 dp resolves every value naturally (smallest = 0.002).

Implied expected number of neighbour events over the four weeks = H₄ · Σλ₉ = 3.58606 × 0.0736 = **0.264**; restricted to the eight never-affected neighbours (comparable with prior runs) = 3.58606 × 0.0363 = **0.130**, versus 0.240 (09-22), 0.300 (09-15), 0.276 (09-08), 0.245 (09-01), 0.485 (08-25), 0.586 (08-18), 0.417 (08-11), 0.60 (08-04), 1.01 (07-28). On the comparable basis this is a **−46 %** revision, the largest single-week fall in the series — a joint consequence of the level (λ̄ down 26 %) and the trajectory (`g` 0.97 → 0.89, H₄ 4.33 → 3.29).

**Revision versus the prior run, itemised:**

| Component | 2026-09-22 run | This run | Why |
|---|---|---|---|
| Neighbour set | 9 = DRC∪Uganda neighbours minus {DRC, Uganda}, incl. Kenya | **9 = DRC land neighbours, incl. Uganda, excl. Kenya** | task specification for this run |
| `source_countries` | `DRC;Uganda` | **`DRC`** | as above |
| Reporting precision | 2 dp | **3 dp** | as above; removes all `imported_case` floors |
| Anchor | 2026-09-18 (7 614 / 3 676) | **2026-09-26 (8 067 / 3 901)** | series advanced 8 d |
| Base-rate hazard (never-affected) | 1 / 163.2857 = 0.0061243 | 1 / 173.5714 = **0.0057613** | +10.3 event-free country-weeks |
| Current / mean intensity ratio | 522 / 419.67 = 1.244 | 407 / 418.29 = **0.973** | incidence fell 501 → 395 while the denominator held |
| Shade | ×0.81 | **×0.81** | held — null already in the base rate; staleness offsets |
| λ̄ (never-affected) | 0.0061667 | **0.0045407** | net −26.4 % |
| Σλ (never-affected) | 0.0555 (9 countries) | **0.0363** (8 countries) | as above |
| λ_Uganda | n/a (source country) | **0.0373** | derived in §5.2 |
| Weekly hazard growth g | 1.01 → 0.97 | **0.89** | cases 0.87, deaths 0.87, isolation 0.94 → blend 0.884 |
| In-flight term | 0.31 | **0.30** | anchor→forecast gap 4 d → 3 d |
| Horizon windows (days) | 9 / 16 / 23 / 30 | **8 / 15 / 22 / 29** | anchor moved 8 d, horizons 7 d |
| H₄ | 4.3278 | **3.5861** | stronger decay + shorter windows |
| f vector | 0.20 / 0.34 / 0.47 / 0.57 | **0.184 / 0.332 / 0.475 / 0.590** | re-derived at g = 0.89 and the new windows (§6) |
| Per-neighbour ordering (8) | re-ranked on mobility evidence | **unchanged**, renormalised after Kenya's removal | no new geographic evidence |

---

## 6. Local transmission

**Conditional q = P(≥ 1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥ 1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, has been flat at 20 cases since 2026-06-21, and processed 3 525 persons tested without a further case. Uganda contributed no new data for a sixth run, so the q vector is retained (the ±0.1 modulation for response capacity is **SP**), with Uganda itself added:

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| **Uganda** | **0.30** | **E:** its own realized 5/15 = 0.333, set marginally lower because those 5 local cases arose during the initial ramp-up, before the contact system reached 0 active contacts / 98.8 % 21-day completion / 0 admissions. A labelled judgment resting on that contrast |
| Rwanda | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = (0.45 + 0.45 + 0.42 + 0.38 + 0.38 + 0.35 + 0.35 + 0.30 + 0.26)/9 = 3.34/9 = 0.371, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k — re-derived this run with the new g and window lengths.** Local transmission by +k requires an importation *plus* a delay D = one serial interval + the second-generation case's incubation and its confirmation. I assume (**SP**; no in-repo data exists to calibrate D; unchanged from the last four runs so they stay comparable) F_D(0) = 0, F_D(1 wk) = 0.20, F_D(2 wk) = 0.55, F_D(3 wk) = 0.80, F_D(4 wk) = 0.92, F_D(5 wk) = 0.96, linearly interpolated. Then

`f_k = [ A_k · R_k + 0.30 · F_D(t_k + 0.5) ] / H_k`, where `R_k = ∫₀^{t_k} g^s F_D(t_k − s) ds / ∫₀^{t_k} g^s ds`

(the second term is the in-flight mass, whose importations are taken to have occurred ~0.5 wk before the anchor→forecast window). Integrals evaluated by midpoint rule on 4/6/6/6 sub-intervals; the midpoint approximation of each denominator reproduced A_k to within 0.03 % (1.06997 / 1.89612 / 2.63119 / 3.28515 against 1.07002 / 1.89625 / 2.63159 / 3.28606), confirming the quadrature.

| k | R_k | F_D(t_k + 0.5) | f_k |
|---|---|---|---|
| +1 | 0.11666 | 0.425000 | (1.07002 × 0.11666 + 0.30 × 0.425000)/1.37002 = 0.25232653/1.37002 = 0.18418 → **0.184** |
| +2 | 0.27211 | 0.710714 | (1.89625 × 0.27211 + 0.30 × 0.710714)/2.19625 = 0.72920279/2.19625 = 0.33202 → **0.332** |
| +3 | 0.42968 | 0.877143 | (2.63159 × 0.42968 + 0.30 × 0.877143)/2.93159 = 1.39388449/2.93159 = 0.47547 → **0.475** |
| +4 | 0.55715 | 0.945714 | (3.28606 × 0.55715 + 0.30 × 0.945714)/3.58606 = 2.11454253/3.58606 = 0.58966 → **0.590** |

Against last run's 0.20 / 0.34 / 0.47 / 0.57: +1 and +2 are slightly *lower* (the windows are one day shorter, 8/15 vs 9/16 days), while +3 and +4 are *higher* (with `g` further below 1 the weight `g^s` falls faster with time-from-anchor, pulling importations earlier within each window and leaving more time for a second generation to appear and be confirmed before the horizon). A faster-declining epidemic therefore lowers `p_imported` (via H_k) while mildly raising the *conditional* share of it that can mature into detected local transmission inside the same window.

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.590 = **0.2655 < 1** guarantees p_local ≤ p_imported at every cell, strictly in the unrounded values.

**Worked examples.**
- **Uganda +4:** 0.12520004 × 0.30 × 0.590 = 0.12520004 × 0.177 = **0.02216041 → 0.022**.
- **South Sudan +4:** 0.02720004 × 0.45 × 0.590 = 0.02720004 × 0.2655 = **0.00722161 → 0.007**.
- **Rwanda +4:** 0.03404820 × 0.26 × 0.590 = 0.03404820 × 0.1534 = **0.00522299 → 0.005**.
- **Angola +1:** 0.00206659 × 0.38 × 0.184 = 0.00206659 × 0.06992 = **0.00014450 → 0.001 (floor)**.

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Uganda | 0.30 | 0.00274995 → **0.003** | 0.00783398 → **0.008** | 0.01476040 → **0.015** | 0.02216041 → **0.022** |
| South Sudan | 0.45 | 0.00086776 → **0.001** | 0.00250205 → **0.003** | 0.00476486 → **0.005** | 0.00722161 → **0.007** |
| Rwanda | 0.26 | 0.00062896 → **0.001** | 0.00181206 → **0.002** | 0.00344836 → **0.003** | 0.00522299 → **0.005** |
| Burundi | 0.42 | 0.00056226 → **0.001** | 0.00162277 → **0.002** | 0.00309303 → **0.003** | 0.00469140 → **0.005** |
| Republic of the Congo | 0.38 | 0.00039926 → **0.001\*** | 0.00115289 → **0.001** | 0.00219835 → **0.002** | 0.00333563 → **0.003** |
| Central African Republic | 0.45 | 0.00038479 → **0.001\*** | 0.00111145 → **0.001** | 0.00211995 → **0.002** | 0.00321748 → **0.003** |
| Tanzania | 0.35 | 0.00021492 → **0.001\*** | 0.00062103 → **0.001** | 0.00118496 → **0.001** | 0.00179899 → **0.002** |
| Zambia | 0.35 | 0.00018413 → **0.001\*** | 0.00053215 → **0.001** | 0.00101551 → **0.001** | 0.00154190 → **0.002** |
| Angola | 0.38 | 0.00014450 → **0.001\*** | 0.00041770 → **0.001\*** | 0.00079725 → **0.001** | 0.00121075 → **0.001** |

`*` = **0.001 reporting floor applied** in place of a 3-dp round to 0.000, per the convention used in earlier runs to avoid degenerate zero probabilities. Six `local_transmission` cells needed the floor (RoC, CAR, Tanzania, Zambia and Angola at +1; Angola at +2), against 30 of 36 last week — the move to 3 dp restores nearly all the differentiation the 2-dp format had destroyed. The unrounded values above are strictly ordered throughout and are the basis for every aggregate.

---

## 7. ANY_NEIGHBOUR aggregate

**Stated dependence assumption: approximate independence across neighbours**, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and rounded only at the end. The justification and its direction of error: the nine risks share one dominant driver (DRC's epidemic intensity and its north-eastern geography), so they are in truth **positively correlated** — a regional surge would raise all of them together. Positive correlation makes the true P(≥ 1) *lower* than the independence product, so these aggregates are, if anything, mildly **upper-biased**. I keep independence because the correlation cannot be quantified from in-repo data and because an upper-biased aggregate is the safer error for a spillover-risk product.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ₉), with Σλ₉ = 0.0736.

- +1: 1.37002 × 0.0736 = 0.10083347; e^−x = 1 − 0.10083347 + 0.00508370 − 0.00017087 + 0.00000431 − 0.00000009 = 0.90408358 → ANY = 0.09591642 → **0.096**
- +2: 2.19625 × 0.0736 = 0.16164400; e^−x = 1 − 0.16164400 + 0.01306439 − 0.00070391 + 0.00002845 − 0.00000092 = 0.85074401 → ANY = 0.14925599 → **0.149**
- +3: 2.93159 × 0.0736 = 0.21576502; e^−x = 1 − 0.21576502 + 0.02327727 − 0.00167409 + 0.00009030 − 0.00000390 + 0.00000014 = 0.80592470 → ANY = 0.19407530 → **0.194**
- +4: 3.58606 × 0.0736 = 0.26393402; e^−x = e^−0.25 × e^−0.01393402 = 0.77880078 × 0.98616261 = 0.76802526 → ANY = 0.23197474 → **0.232**

Bounds check against the **reported** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ min(1, Σ) |
|---|---|---|---|---|
| +1 | 0.050 | 0.096 | 0.099 | OK |
| +2 | 0.079 | 0.149 | 0.158 | OK |
| +3 | 0.104 | 0.194 | 0.209 | OK |
| +4 | 0.125 | 0.232 | 0.253 | OK |

(Unrounded at +4: Σ = 0.25243 ≥ ANY 0.23197 ≥ max 0.12520. OK.)

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.00613653, Σp²/2 = 0.00000472 → ln ∏ = −0.00614125 → ∏ = 0.99387761 → ANY = 0.00612239 → **0.006**
- +2: Σp = 0.01760608, Σp²/2 = 0.00003860 → ln ∏ = −0.01764468 → ∏ = 0.98251007 → ANY = 0.01748993 → **0.017**
- +3: Σp = 0.03338267, Σp²/2 = 0.00013731, Σp³/3 = 0.00000120 → ln ∏ = −0.03352118 → ∏ = 0.96703442 → ANY = 0.03296558 → **0.033**
- +4: Σp = 0.05040116, Σp²/2 = 0.00031059, Σp³/3 = 0.00000390 → ln ∏ = −0.05071565 → ∏ = 0.95054893 → ANY = 0.04945107 → **0.049**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ min(1, Σ) |
|---|---|---|---|---|
| +1 | 0.003 | 0.006 | 0.011 | OK |
| +2 | 0.008 | 0.017 | 0.020 | OK |
| +3 | 0.015 | 0.033 | 0.033 | OK (equality; strict on unrounded values — 0.03297 < 0.03338 — the floors inflate the reported Σ) |
| +4 | 0.022 | 0.049 | 0.050 | OK |

ANY(local) ≤ ANY(imported) at every horizon: 0.006 ≤ 0.096; 0.017 ≤ 0.149; 0.033 ≤ 0.194; 0.049 ≤ 0.232. OK.

---

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, rolling 7-day clean-endpoint windows). Now **395** after 472 and 596, with eight consecutive windows below the last anchor. A week ending ~2026-10-03 **below ~340** would push `g` to ≈ 0.84 and the +4 `ANY_NEIGHBOUR` imported figure toward ~0.21; a rebound **above ~470** would restore `g` to ≈ 0.96 and push the +4 aggregate to ~0.25.
2. **Whether the isolation column recovers.** The single highest-value data question this week: do SitReps n.136+ report an isolation stock near **450** (confirming a genuine ~49 % drop and a materially lower `g`) or back near **870** (confirming that n.132–134 carried a corrupted grid, as their impossible recovered values of 70/56/43 suggest)? My adopted g = 0.89 assumes the latter and is therefore **conservative**.
3. **Deaths per day** (28.9/day over 09-19 → 09-26, from 34.1/day and 43.3/day in the two preceding weeks). Two consecutive confirming weeks; a third would justify taking `g` below 0.87 without reservation.
4. **`national_suspected_cases_under_investigation`** — frozen at **13 393 (2026-08-04)** for 53 days. Its resumption remains the last clean test of whether the confirmed curve is detection-limited rather than genuinely falling.
5. **Uganda's `dashboard_as_of_date` advancing past 2026-07-28.** Stuck for nine runs while `dashboard_updated_relative` slid 7 → … → **63** days. This now matters far more than before, because Uganda is a forecast target and its λ = 0.0373 rests directly on how much credit the unverified 8.571 weeks deserve (§5.2). A dashboard refresh showing cumulative confirmed still 20 would cut λ_Uganda toward ~0.029 and the +4 Uganda figure toward ~0.10; a refresh showing any new case resolves the highest-probability cell in the table as an event.
6. **Uganda's `total_persons_tested` resuming its rise with cumulative confirmed still 20** (unchanged at 3 525 for six runs). Each further increment is a dated negative observation justifying a tighter Uganda hazard.
7. **A new `data/processed/<country>/` folder** — the operational signal that a never-affected neighbour has become affected, and the resolution mechanism for those eight `imported_case` events.
8. **Publication of DRC subnational (provincial / health-zone) case counts.** Still the single highest-value missing input: it would convert §5.3's ordering from structural prior to evidence.
9. **Any refresh of `README_bdbv2026_mobility_data.md` or the underlying mirror** (manifest `checked_at` still 2026-07-27). A change in the *provinces* covered would immediately re-rank §5.3.
10. **Further `github_parser_conflicts`, and whether the mirror keeps pace.** It advanced 09-16 → 09-21 this week with exact agreement on all four live columns; a stall, or any conflict touching confirmed cases or deaths, would force anchor re-selection.

---

## 9. Key uncertainties

1. **λ_Uganda is the least well-determined number in this forecast, and it dominates the aggregate.** The two defensible null-based estimators bracket 0.029–0.077/week; I chose 0.0373 via a 65 % credit to the unverified exposure (**SP**). At the bracket ends, Uganda's +4 imported probability would be ~0.10 or ~0.24 and the +4 `ANY_NEIGHBOUR` imported figure ~0.21 or ~0.33. Everything hinges on how much a 63-day-stale dashboard is worth as evidence of absence.
2. **The neighbour set changed this run.** Uganda enters as a target and Kenya leaves. Week-on-week comparisons of `ANY_NEIGHBOUR` are therefore **not** like-for-like; the comparable series is the never-affected-eight expected-onset figure (0.130, §5.4).
3. **There is still no subnational DRC case series.** The mobility corpus tells me which provinces the response is *analysing* (Ituri, Nord-Kivu, Haut-Uele, western Tshopo), not where cases are today. If transmission has shifted west (Kinshasa / Kongo Central) or north, RoC, Angola and CAR are materially under-forecast and Rwanda/South Sudan/Uganda over-forecast.
4. **The isolation column could not be verified** (§1.2, §4.1). The three SitReps carrying the low values also carry impossible recovered values. My handling is conservative (holds the hazard higher), but if the drop is real, `g` should be ≈ 0.84 and every figure here is ~8 % too high at +4.
5. **The mobility layers are stale relative to the anchor** (manifest `checked_at` 2026-07-27; PoE table `retrieved_on` 2026-05-18; IDP series ends 2025-12-22; cohort follow-up ends 2026-06-08). They encode connectivity *structure*, which changes slowly, not current transmission.
6. **The PoE table measures only the Uganda border.** Using it to rank Rwanda, South Sudan and Burundi combines its province attribution (evidence) with unmeasured assumptions about crossing volumes elsewhere (**SP**).
7. **Detection is part of the event.** `imported_case` requires official confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection; strong-surveillance neighbours (Rwanda, Uganda) the reverse. Both are folded into a single λ, conflating two distinct processes.
8. **q = 0.333 rests on one country and 15 importations**, all before 2026-06-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
9. **F_D behind the f vector is entirely a structural prior**, as are the 0.5/0.3/0.2 column weights behind `g`, the 0.30 in-flight term, and the 65 % exposure credit for Uganda. Together these move H₄ by roughly ±10 % and f₄ by roughly ±0.15.
10. **Independence for ANY_NEIGHBOUR is false** (shared driver); the aggregates are mildly upper-biased (§7).
11. **No WHO regional risk assessment, IHR/PoE policy document or vaccination record is in this repository.** The only *evidence* proxies for PoE intensity and preparedness are Uganda's screening/testing/alert counters and the Imperial PoE volumes; all further preparedness differentiation is **SP**, and WHO's stated overall regional risk level could not be used at all.
12. **The decline now rests on two weeks**, but the weekly series has swung 487 → 577 → 591 → 501 → 472 → 395 within six weeks. These probabilities are an order of magnitude, not a fine calibration.
13. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and pulls the base rate down slightly.
14. **Six `local_transmission` cells sit at the 0.001 floor**; the unrounded table in §6 is the substantive output for those cells.

---

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 3 dp, none 0.000 or 1.000 (range 0.001–0.232). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs; strict in the unrounded values everywhere, since max q·f = 0.2655 < 1. Tightest reported margins are Angola +1 (0.001 vs 0.002) and Zambia/Tanzania +1 (0.001 vs 0.003). OK
- `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` for both events at all four horizons (§7 tables), checked against reported and, at +4, unrounded values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC` on every row; `anchor_date` = 2026-09-26 on every row; `days_from_anchor` = 8/15/22/29 matching +1/+2/+3/+4 (horizon_dates 2026-10-04 / 10-11 / 10-18 / 10-25 — the first four Sundays strictly after `forecast_date` 2026-09-29). OK
- **DRC never appears as a `neighbour_country`.** All nine DRC land neighbours appear, including Uganda; Kenya does not. OK
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/README_bdbv2026_mobility_data.md`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP**. OK
- All arithmetic done by hand and shown; no script was written or run to compute any forecast value or intermediate quantity. OK
- Matching-date agreement between the GitHub per-column mirror and the combined CSV verified at 2026-09-21 on all four live columns. No new `github_parser_conflicts`; the two most recent (09-13, 09-15) touch only the recovered column. The n.132–134 grid corruption is confined to the recovered and isolation columns and is excluded from the trend (§1.2, §4.1). OK
- No `forecasts/spread/2026-09-29.csv` existed before this run, so no `_v2` suffix was needed. OK
- Safety boundary observed: only population-level surveillance counts, epidemiological summaries and aggregate mobility statistics were used; no laboratory, clinical, sample-handling or other protocol-level content was read, restated, transformed or inferred. OK
