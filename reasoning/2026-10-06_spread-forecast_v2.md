# Cross-border spillover forecast — BDBV 2026 outbreak, source country DRC

- **forecast_date:** 2026-10-06 (Tuesday; supplied by the pipeline runtime contract and independently corroborated in-repo — see §3)
- **Information cutoff:** 2026-10-06T00:00:00Z
- **anchor_date:** 2026-10-02; **anchor:** cumulative confirmed cases **8 442**, cumulative confirmed deaths **4 080**
- **source_countries:** `DRC`
- **Output CSV:** `forecasts/spread/2026-10-06.csv` (80 data rows + header; **no `_v2` suffix** — `forecasts/spread/` contained only 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22 and 09-29 before this run)
- **Prior:** `forecasts/spread/2026-09-29.csv` + `reasoning/2026-09-29_spread-forecast.md`, used as a prior and scored in §2. Not copied.

This file forecasts **spillover risk to DRC's nine land neighbours only**. DRC never appears as a `neighbour_country`.

**Scope note.** Only population-level outbreak-surveillance counts, published epidemiological summaries and aggregate mobility statistics were used. Nothing in this analysis touches laboratory, clinical, sample-handling or other operational-protocol material, and none was read from or reconstructed for any source.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected-in-isolation; daily rows 2026-05-14 → **2026-10-02** (134 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date`/`latest_value` now **2026-10-02** for confirmed (8 442), deaths (4 080), recovered (2 213), in isolation (846); `national_suspected_cases_under_investigation` still frozen at **13 393 (2026-08-04)**; `insp_fallback` for **2026-10-01 (SitRep n.141)**; `parser_preferred_dates` (2026-08-08, 2026-08-25); full `github_parser_conflicts` log, whose last entries now run **2026-09-23 → 2026-10-01** |
| `data/processed/README_bdbv2026_mobility_data.md` | Unchanged since the last two runs (review date 2026-09-17; manifest `checked_at` 2026-07-27). Cross-border PoE passenger volumes DRC→Uganda by health zone; province/health-zone scope of every outbreak-response mobility layer; data-quality caveats. Sole geographic evidence in-repo |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows); cumulative flat at **20** since **2026-06-21** (last new case, +1 that day) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields: imported 15 / local 5, contacts 831 listed / 821 completed / 0 active, alerts 604 / 594 verified, admissions 0, travellers screened 5 465 (inbound 2 105 / outbound 1 714), `total_persons_tested` 2 482 → **3 525**, deaths 2, recoveries 18 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 70 days ago"**, `case_series_end` 2026-07-28, `latest_cumulative_confirmed_cases` **20**, `latest_total_persons_tested` **3 525** |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log; **one new entry this run** (2026-10-05: `2026-10-01_INSP_report.pdf`, n.140, superseded by `2026-10-01_n141_INSP_report.pdf`) |
| `reasoning/2026-09-29_spread-forecast.md`, `forecasts/spread/2026-09-29.csv` | Prior: hazard-model structure (Poisson onset hazard, per-neighbour shares, q vector, F_D, in-flight term), previous λ/Σλ/g/H/f values, and the +1 probabilities scored in §2 |

### 1.1 Authority, source agreement, and the choice of anchor

All DRC figures are **INSP / national MoH**; there is no aggregator anywhere in the chain and therefore no MoH-vs-aggregator conflict. The GitHub per-column mirror has now **fully caught up**: its `latest_date` is **2026-10-02** for confirmed, deaths, recovered and isolation, and it agrees **exactly** with the combined CSV on that date (8 442 / 4 080 / 2 213 / 846). This is the first anchor in this forecast series at which the anchor date itself is doubly sourced (mirror **and** combined CSV) rather than primary-SitRep-only — a strictly better evidential position than any prior run.

**Anchor = 2026-10-02.** It is the latest date on or before the cutoff carrying either cumulative confirmed cases or cumulative confirmed deaths — in fact both. Both values are monotone against every preceding day. `days_from_anchor` to the four horizons = **9 / 16 / 23 / 30**.

**Resolved-conflict status.** `github_parser_conflicts` gained **eight** new entries this run (2026-09-23, 09-24, 09-25, 09-27, 09-28, 09-29, 09-30, 10-01), all resolved `github_retained`:

- **09-23 / 09-24 / 09-25** — the three grids last week's file flagged as corrupted. The conflict log now confirms the diagnosis exactly: parser values `recovered` = 70 / 56 / 43 and `isolation` = 453 / 446 / 474 were rejected in favour of mirror values `recovered` = 1 966 / 2 001 / 2 033 and `isolation` = **893 / 848 / 828**. The CSV now carries the mirror values on all three dates. **The isolation stock did not collapse**; last week's conservative handling was correct (see §2).
- **09-27 … 10-01** — five new conflicts touching **confirmed cases and deaths**, in every case with a nonsensical small parser value (cases 270 / 380 / 328 / 474 / 4; deaths 49 / 55 / 53 / 76 / 2) against a plausible monotone mirror value. All `github_retained`. The retained values are the ones in the CSV and the ones used below.

The older reconciliations stand (2026-08-08 confirmed 4 294 / deaths 1 960 and 2026-08-25 deaths 2 744, both `parser_preferred_override` in favour of the primary SitRep parse); neither is a window endpoint used below.

**Interpretation of the new conflicts.** The parser's grid capture has degraded badly over the past ten days, but the mirror is now fully current, the combiner is choosing correctly, and the resulting series is monotone. I treat the confirmed-case and confirmed-death columns as **clean at every window endpoint used in §4**, while noting (§9) that an upstream parser that is this unreliable is itself a standing risk to the anchor.

### 1.2 Data integrity

Confirmed cases and confirmed deaths are **monotone without exception from 2026-08-06 to the anchor**. The six new confirmed values since the last anchor are 8 116, 8 171, 8 224, 8 300, 8 376, **8 442**; the six new death values are 3 924, 3 954, 3 982, 4 018, 4 042, **4 080**.

Residual defects, none touching the two driver columns:

1. **2026-08-05** still has no usable confirmed value. Cumulative series, clean endpoints ⇒ no bias.
2. **2026-09-16 deaths**, which went blank last run (3 605), is **present again** at 3 605. A silent upstream revision has been reverted. I nonetheless avoid 09-16 as a death-window endpoint, for continuity with last run.
3. **`national_suspected_cases_under_investigation` is frozen at 13 393 (2026-08-04)**, now **59 days** stale, and `insp_fallback` for 2026-10-01 again lists it among `missing_columns`. The alert-pool denominator remains unusable.

### 1.3 Geographic resolution — unchanged from the last two runs

`data/processed/README_bdbv2026_mobility_data.md` is unchanged (review date 2026-09-17; snapshot unchanged since `checked_at` 2026-07-27). A re-read confirms the two facts that drive the per-neighbour ordering:

- **A quantified DRC→Uganda corridor.** `processed/cross_border__poe_passengers__static.csv` (7 rows; Imperial College MRC GIDA report of 18 May 2026): Ariwara/Odramacaku 448 daily · 3 137 weekly; Aru/Vurra 566 · 3 964; Binza/Busanza 131 · 919; Boga/Ntoroko Main 264 · 1 846; Kamango/Busunga 1 308 · 9 158; Mahagi/Goli 593 · 4 150; Mutwanga/Mpondwe 1 047 · 7 326. Hand-summed: 448+566+131+264+1 308+593+1 047 = **4 357 passengers/day**; 3 137+3 964+919+1 846+9 158+4 150+7 326 = **30 500/week**. All seven PoEs are in **Ituri (4) and Nord-Kivu (3)**. The measured direction is *into Uganda*, i.e. outward exportation pressure from the affected provinces.
- **The outbreak's analytical geography is the north-east.** Flowminder short-trip cohort origins are Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri) and Beni, Butembo, Katwa (Nord-Kivu); the March 2026 Flowminder provincial extracts cover Ituri, Nord-Kivu, Haut-Uele and western Tshopo; the IOM DTM 44-zone universe is "Ituri, Nord-Kivu and adjacent", naming the border zones Aru, Ariwara, Adi, Adja, Mahagi, Biringi, Laybo (far north-east Ituri) and Goma, Rutshuru, Beni, Butembo, Oicha (Nord-Kivu). **South Kivu appears in none of the outbreak-scoped layers.**

Limits, restated: the PoE table measures **only** the Uganda border, so relative crossing volumes elsewhere remain a structural prior (**SP**); all layers are pre- or early-outbreak snapshots (IDP series ends 2025-12-22); there is still **no DRC subnational case series**; and the README's own author flags byte-identical March inflow/outflow matrices, non-origin-specific short-trip matrices, and ~24 silently dropped zone labels. I use these data **qualitatively, for ordering only**, never to set the hazard level.

**Still absent from the repository:** any WHO risk assessment, IHR/PoE policy document, vaccination record, or third-country case data. Where the task asks me to weigh "WHO's overall regional risk level" and neighbour preparedness, the only *evidence* is Uganda's screening/testing/alert counters plus the PoE volumes; all further differentiation is labelled **SP**. **Drivers I could not assess from evidence:** border-closure or entry-screening policy in any neighbour; vaccination coverage (ring or PoE-worker) anywhere; displacement flows during 2026; and the current *subnational* location of DRC transmission.

---

## 2. Scoring the prior round (2026-09-29, +1 horizon = 2026-10-04)

The 2026-09-29 forecast's +1 horizon has now passed. Its `imported_case` +1 values were Uganda 0.050, Rwanda 0.013, South Sudan 0.010, Burundi 0.007, RoC 0.006, CAR 0.005, Tanzania 0.003, Zambia 0.003, Angola 0.002, with `ANY_NEIGHBOUR` **0.096**; `local_transmission` +1 was Uganda 0.003 and 0.001 elsewhere, ANY 0.006.

**What the repository now shows for that window.** `data/processed/` still contains exactly one country sub-folder (`uganda/`), whose case series is unchanged (cumulative 20, last new case 2026-06-21) and whose 15-field snapshot is identical for a **seventh** consecutive run. No new `data/processed/<country>/` folder appeared. The pipeline is demonstrably live over the scored window (SitRep n.141 of 2026-10-01 ingested; the mirror advanced 09-21 → 10-02; a supersession logged on 2026-10-05). **No neighbour is recorded as having reported a BDBV case by 2026-10-04.**

**Verdict.** All nine neighbour × event outcomes at +1 resolved "no event", and the prior assigned ≤ 0.050 to each and 0.096 to the aggregate. The forecast was not falsified and remains well calibrated for a null week — the **eleventh consecutive** null week.

**How the prior's pre-registered leading indicators resolved.**

| Prior indicator | Trigger | Realised | Effect this run |
|---|---|---|---|
| #1 DRC weekly confirmed | "below ~340 ⇒ g ≈ 0.84; above ~470 ⇒ g ≈ 0.96" | Week to 10-02 = **453** (after 395, 375) — near the upper trigger | `g` raised sharply, 0.89 → **0.99** |
| #2 Does the isolation column recover? | "~450 confirms a real drop; ~870 confirms corrupted grids" | **Confirmed corrupted**: conflict log shows 09-23/24/25 parser 453/446/474 rejected, mirror **893/848/828** retained | My adopted g = 0.89 last week rested on exactly this call, and it was right. `g_isolation` this run is measured on fully clean data |
| #3 Deaths per day | "a third confirming week would justify g below 0.87" | Weekly deaths **176 → 228**; daily 25.1 → 32.6. **Did not confirm** | `g_deaths` raised to 1.03 |
| #4 `under_investigation` resumes | — | Still frozen at 13 393 (2026-08-04) | Unchanged; in-flight term held high |
| #5 Uganda dashboard advances | "a refresh still showing 20 would cut λ_Uganda toward ~0.029" | **No refresh**; `dashboard_updated_relative` slid 63 → **70 days** | λ_Uganda held at the same 65 %-credit rule; unverified exposure grew one week |
| #7 A new `data/processed/<country>/` folder | — | None | Eight never-affected neighbours still treated as unaffected |

**What I changed as a result.**

1. **`g` raised 0.89 → 0.99 — the largest single change, and it is measured, not judgmental.** Cases, deaths and isolation now give 0.98 / 1.03 / 0.96 (§4.1). The decline that drove last week's file has **stalled**: the rolling 7-day confirmed window ran 375 → 395 → 383 → 398 → 404 → 410 → 430 → **453** across the eight days to the anchor, i.e. eight consecutive windows rising.
2. **Intensity ratio raised 0.973 → 1.033**: current weekly incidence is back above the outbreak's running mean.
3. **In-flight term raised 0.30 → 0.31** on a longer anchor→forecast gap (3 d → 4 d).
4. **The isolation column is used at full weight again**, because the three disputed SitRep grids are now explicitly resolved in the metadata (§1.1, §2 table row #2). No down-weighting was needed.
5. **λ_Uganda essentially held (0.0373 → 0.0380)**: one more week of (unverified) null exposure pushes it down, the higher intensity ratio pushes it up, and the two nearly cancel.
6. **Per-neighbour shares and the q vector unchanged**: no new geographic evidence and no new Uganda data arrived.
7. **Horizon windows lengthened by one day** (9/16/23/30 vs 8/15/22/29), because the anchor advanced 6 days while the horizons advanced 7.

Net effect: this run is **materially higher** than the last at every cell. The comparable expected-onset figure for the eight never-affected neighbours rises 0.130 → **0.166** (§5.4).

---

## 3. Neighbour set and horizons

**Neighbour set (9, per the task specification):** **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia.**

**Exclusions.** DRC itself (source, never a target row). Countries with only isolated imported or medevac cases and no DRC land border (e.g. France, Germany) — excluded by rule; there is in any case no in-repo evidence of any such case. Kenya — no DRC land border. Maritime-only states.

Border adjacency is static geography, used **only** to enumerate the target set; every risk-relevant judgment is separately sourced or labelled **SP**.

**Weekday confirmation (in-repo).** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_text` = "**Tuesday**, 28 July 2026" and `dashboard_updated_relative` = "**Updated 70 days ago**". 2026-07-28 + 70 d = **2026-10-06**, and 70 = 10 × 7, so `forecast_date` is a **Tuesday**, exactly as the runtime contract states. The anchor 2026-10-02 is therefore a **Friday**, and the four horizons below are Sundays.

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-10-02) | weeks from anchor |
|---|---|---|---|---|
| +1 | 2026-10-11 | Sunday | 9 | 1.285714 |
| +2 | 2026-10-18 | Sunday | 16 | 2.285714 |
| +3 | 2026-10-25 | Sunday | 23 | 3.285714 |
| +4 | 2026-11-01 | Sunday | 30 | 4.285714 |

Probabilities are **cumulative**: P(the event is observed at least once after the information cutoff and by `horizon_date`).

---

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-10-02

- Cumulative confirmed cases **8 442**; confirmed deaths **4 080**.
- Crude CFR = 4 080 / 8 442 = **48.33 %**, versus 3 901 / 8 067 = 48.36 % at the prior anchor. Flat, as it has been all outbreak.
- Suspected cases under investigation: last available **13 393 (2026-08-04)** — **59 days** stale.

**The decline has stalled.** Non-overlapping 7-day blocks on the anchor (Friday) phase, all endpoints clean:

| Block | Δ confirmed | per day |
|---|---|---|
| 08-07 (4 209) → 08-14 (4 843) | 634 | 90.57 |
| 08-14 → 08-21 (5 458) | 615 | 87.86 |
| 08-21 → 08-28 (5 945) | 487 | 69.57 |
| 08-28 → 09-04 (6 522) | 577 | 82.43 |
| 09-04 → 09-11 (7 113) | 591 | 84.43 |
| 09-11 → 09-18 (7 614) | 501 | 71.57 |
| 09-18 → 09-25 (7 989) | **375** | 53.57 |
| 09-25 → **10-02 (8 442)** | **453** | 64.71 |

Rolling 7-day windows across the new week (all endpoints clean): 375 (to 09-25), 395, 383, 398, 404, 410, 430, **453** (to 10-02). Against 395 at the previous anchor that is a rise of ~15 %, and it is monotone across the last six windows. Daily increments over the six new days: 49, 55, 53, 76, 76, 66 = **375 / 6 = 62.5 per day**, against 56.6/day the week before.

**Robustness of the trend reading to how the windows are cut** (all by hand):

| Cut | Implied weekly ratio |
|---|---|
| 1-week ratio 453 / 375 | **1.208** |
| 2-week endpoint ratio (501 → 453): (453/501)^(1/2) | **0.951** |
| 14-day block pair: 09-04→09-18 (+1 092) vs 09-18→10-02 (+828): (828/1092)^(1/2) | **0.871** |
| Log-linear regression through 7 Friday-phase weekly totals (615, 487, 577, 591, 501, 375, 453), slope −0.0564681/wk | e^−0.0564681 = **0.945** |
| Log-linear regression through the last four weekly totals (591, 501, 375, 453), slope −0.1087452/wk | **0.897** |
| Geometric mean of the three successive ratios from 591: (453/591)^(1/3) | **0.915** |
| 16-day block pair: 08-31→09-16 (+1 289, 80.56/d) vs 09-16→10-02 (+967, 60.44/d): (967/1289)^(7/16) | **0.882** |
| Log-linear regression through the 8 rolling 7-day windows 09-25…10-02, slope **+**0.0234118/day | e^+0.1638826 = **1.178** |

Unweighted mean of the eight cuts = 7.847 / 8 = **0.981**. The cuts have re-separated (0.871–1.208): every cut that spans two weeks or more still reads below 1, while both short-horizon cuts read well above 1. Adopted **g_cases = 0.98**.

**Deaths (non-overlapping 7-day blocks, Friday phase, clean endpoints):**

| Block | Δ deaths | per day |
|---|---|---|
| 08-07 (1 916) → 08-14 (2 272) | 356 | 50.86 |
| 08-14 → 08-21 (2 606) | 334 | 47.71 |
| 08-21 → 08-28 (2 862) | 256 | 36.57 |
| 08-28 → 09-04 (3 134) | 272 | 38.86 |
| 09-04 → 09-11 (3 437) | 303 | 43.29 |
| 09-11 → 09-18 (3 676) | 239 | 34.14 |
| 09-18 → 09-25 (3 852) | **176** | 25.14 |
| 09-25 → **10-02 (4 080)** | **228** | 32.57 |

Rolling 7-day death windows: 176 (to 09-25), 202, 192, 195, 203, 219, 209, **228**. Cuts: 1-week ratio 228/176 = **1.295**; 2-week endpoint (239 → 228)^(1/2) = **0.977**; 14-day pair 542 vs 404 → **0.863**; regression through the 7 Friday blocks (slope −0.0722907/wk) → **0.930**; regression through the last four (slope −0.115914/wk) → **0.891**; regression through the 8 rolling windows (slope **+**0.0287773/day) → **1.223**. Mean = 6.179 / 6 = **1.030**. Adopted **g_deaths = 1.03**.

**Deaths now mirror cases exactly:** two-week-and-longer cuts below 1, one-week cuts well above 1. The low week 09-18→09-25 (375 cases / 176 deaths) followed by a strong rebound is the signature of a **reporting dip plus catch-up** rather than a genuine two-week swing in transmission; the honest reading of the fortnight is roughly flat (828/2 = 414 cases/week, 404/2 = 202 deaths/week) against 546 and 271/week in the fortnight before — i.e. the level is still below early September, but it is no longer falling week on week.

**Isolation stock — fully clean this run.** The disputed 09-23/24/25 values are resolved (§1.1), so I can use two complete consecutive weeks:

- 09-19 … 09-25: 886, 821, 839, 885, 893, 848, 828 → sum 6 000, mean **857.14** (centre 09-22)
- 09-26 … 10-02: 773, 817, 759, 851, 842, 869, 846 → sum 5 757, mean **822.43** (centre 09-29)

Step over exactly 7 days: 822.43 / 857.14 = **0.9595**. Adopted **g_isolation = 0.96**.

*Retrospective check on last week.* Last week's clean-value-only estimate for the week centred on 09-20.67 was 870.00; the full clean week 09-19…09-25 is 857.14 — a 1.5 % difference. The rejected "collapse" reading (≈ 458) would have been wrong by a factor of ~1.9. The conservative call was correct.

**Setting the hazard growth term g.** Same weights as the prior seven runs (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2 — the weighting is a labelled **SP**, chosen for how directly each column proxies the export hazard):

0.5 × 0.98 + 0.3 × 1.03 + 0.2 × 0.96 = 0.4900 + 0.3090 + 0.1920 = **0.9910**.

I adopt **g = 0.99**. Rounding 0.991 down to 0.99 rather than up to 1.00 is a mild downward lean, justified because every cut spanning two weeks or more remains below 1 and because the two cuts that pull the blend above 1 (the 1-week ratios, 1.208 and 1.295) are both inflated by the anomalously low week ending 09-25. **This revises last week's g = 0.89 sharply upward on measured data, and it is the first run since 2026-09-15 in which the three columns do not all point down.**

### 4.2 Uganda (authoritative: Uganda MoH dashboard) — a forecast target, not a source

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21** (`+1` that day); the daily series is flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-10-02 − 2026-06-21 = **103 days** nominally case-free, of which only **37 days** (to 2026-07-28) are *verified* in this repository.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` **3 525**.
- PoE activity measurable: `travellers_screened` **5 465**; inbound 2 105; outbound 1 714.

**Nothing changed in Uganda's data for a seventh consecutive run** — all 15 snapshot fields identical. `dashboard_as_of_date` remains 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 → 28 → 35 → 42 → 49 → 56 → 63 → 70 days** across ten runs. A new Ugandan case after 2026-07-28 would be **unobservable in this repository**; this is the single largest "absence of evidence" problem in the forecast and it is handled explicitly by the exposure-discount in §5.2.

**Screening covers only a small fraction of the flow.** The dashboard reports 5 465 travellers screened cumulatively; the PoE table puts DRC→Uganda crossings through seven monitored points at ~30 500 **per week**. Even allowing that the counters measure different things, the order-of-magnitude gap says Uganda's 103 case-free days are **not** explained by interdiction at the border — which is evidence that the export-and-establish probability per crossing is genuinely very small, and is the standing basis for the level shade in §5.1.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥ 1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard does not track DRC's burden proportionally.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between ~13 (2026-05-17) and ~1 048 (2026-06-21). The count has since risen **8.06×** (1 048 → 8 442) with **zero** further importations recorded and no other neighbour appearing anywhere in this repository. The single observed country-onset sits at cumulative case ~13 of 8 442 = the first **0.154 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.0015. **The intensity-proportional model demonstrably over-predicts**; the true relationship is strongly saturating.
4. **The eastern flank is the exposed flank** — evidenced, not merely inferred (§1.3): every outbreak-response mobility layer is scoped to Ituri and Nord-Kivu (plus Haut-Uele and western Tshopo), and all seven measured PoEs lie in those two provinces.
5. **South Kivu sits outside that geography**, which keeps Burundi below its pre-09-22 rank (its only DRC frontier is South Kivu, via Uvira–Gatumba).
6. **Uganda's chains were closed and stayed closed** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up, 3 525 tested with cumulative confirmed still 20) — but that observation is now **66 days** older than the anchor.
7. **DRC's epidemic has stopped declining.** Weekly confirmed 501 → 375 → **453**; weekly deaths 239 → 176 → **228**; isolation 857 → 822. The *level* (~430/week) keeps the export hazard non-trivial; the *direction* no longer discounts the far horizons.
8. **The series is cleaner at the anchor than at any prior anchor** (mirror current to 10-02, exact agreement with the combined CSV on all four live columns) — but the parser feeding it is markedly less reliable than before (§1.1).

**Indirect (weak) evidence on the eight never-affected neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live. I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is what licenses treating those eight as "not yet affected" at baseline.

---

## 5. Calibrating the importation hazard (arithmetic by hand)

The nine neighbours split into two evidentially distinct groups, and I calibrate them separately.

### 5.1 The eight never-affected neighbours — country-onset hazard

**Empirical base rate.**
- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-10-02 (anchor). Days = 17 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) + 30 (Sep) + 2 (Oct) = **141 days = 20.142857 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure = 9 × 20.142857 = **181.285713 country-weeks**.
- Naive average onset hazard = 1 / 181.285713 = **0.00551616** per country-week (prior runs: 0.00972 → 0.009044 → 0.008363 → 0.0079365 → 0.0073375 → 0.0068226 → 0.0064279 → 0.0061243 → 0.0057613; the denominator grew 7.7 country-weeks with no new event).

**Recent-period null, as an independent check.** 2026-06-22 → 2026-10-02 = 9 + 31 + 31 + 30 + 2 = 103 days = 14.714286 weeks × 9 = **132.428574 country-weeks with zero onsets**, spanning the outbreak's peak.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 132.428574 = **0.00377562**/country-week.
- Rule-of-three 95 % upper bound: 3 / 132.428574 = **0.02265372**/country-week.
- Consistency of candidate means with the null, P(0 events) = exp(−132.428574 λ̄): at the adopted λ̄ = 0.00461554 → exp(−0.611224) = **0.54** (comfortable); at the unshaded 0.00569819 → exp(−0.754605) = **0.47** (comfortable); at 0.02265372 → exp(−3.0) = **0.05** (unlikely). The adopted level sits comfortably inside the null.

**Scaling to current epidemic intensity.**
Mean weekly confirmed incidence over the whole window = 8 442 / 20.142857 = 8 442 × 7 / 141 = 59 094 / 141 = **419.11/week**.

Current weekly incidence, three cuts at the anchor:
- exact 7-day window 09-25 → 10-02: 8 442 − 7 989 = **453**
- mean of the last three rolling 7-day windows (to 09-30, 10-01, 10-02): (410 + 430 + 453)/3 = 1 293/3 = **431.00**
- 14-day rate 09-18 → 10-02: 828 / 2 = **414.00**

Adopted **433/week** (mean of the three = 1 298/3 = 432.67). Ratio = 433 / 419.11 = **1.033** (prior runs: 1.624 → 1.386 → 1.768 → 1.688 → 1.2608 → 1.4056 → 1.414 → 1.244 → 0.973). **Current incidence is back above the outbreak's running mean after one week below it.**

Hazard ∝ incidence ⇒ current average neighbour onset hazard = 0.00551616 × 1.033 = **0.00569819**/country-week.

**Shade ×0.81, held for a sixth run** → **λ̄ = 0.00461554**/country-week.
- *Why not deeper, despite another 7.7 zero-onset country-weeks:* the accumulating null is **already fully absorbed** by the base rate itself, which fell 0.0057613 → 0.0055162 (−4.3 %) for exactly that reason; tightening the judgmental shade on the same evidence would double-count it. Against tightening: the Uganda dashboard is now 70 days stale and DRC's `under_investigation` 59 days stale, so a third-country event could be unobserved rather than absent; and the parser feeding the anchor produced eight conflicts in ten days (§1.1).
- *Why not shallower:* the timing argument has tightened to **0.154 %** of integrated intensity; an **8.06×** rise in DRC's cumulative burden since the last importation has produced zero further country onsets; and ~30 500 measured weekly crossings with screening covering a small fraction of the flow make the null *more* informative, not less.

**Σλ over the eight never-affected neighbours** = 8 × 0.00461554 = 0.03692432 → **Σλ₈ = 0.03692**.

### 5.2 Uganda — re-importation hazard, derived from Uganda's own data

Uganda is already affected, so the never-affected base rate does not apply. The event for Uganda is *any* new officially confirmed case reported after the cutoff, which is a **re-importation-or-resurgence** hazard. Three candidate estimators, all from in-repo data:

1. **Intensity-proportional from the early cluster (rejected).** 15 importations over 2026-05-15 → 2026-06-21 = 37 days = 5.286 weeks ⇒ 2.838 importation-events/week, while DRC's mean weekly incidence in that window was ≈ (1 048 − 13)/5.286 ≈ 196/week. Scaling to the current 433/week (2.21×) would predict ≈ 6.3 importations/week — contradicted by ≥ 14.7 weeks of zero. This is the same saturation demonstrated in §4.3(3), in its starkest form. **Rejected.**
2. **Null-based, full nominal window.** Zero new confirmed cases over 2026-06-22 → 2026-10-02 = 14.714286 weeks. Jeffreys: 0.5 / 14.714286 = **0.033978**/week.
3. **Null-based, verified window only.** Zero over 2026-06-22 → 2026-07-28 = 37 days = 5.285714 weeks. Jeffreys: 0.5 / 5.285714 = **0.094595**/week.

Estimators 2 and 3 bracket the truth, and the gap between them *is* the dashboard-staleness problem. I resolve it as in the last run by crediting the verified 5.285714 weeks in full and the unverified 9.428572 weeks at **65 %** (**SP**): a new Ugandan case would be a significant regional event likely reported through channels this repository does not mirror, so the unverified period is partial — not zero and not full — evidence of absence.

- Effective exposure = 5.285714 + 0.65 × 9.428572 = 5.285714 + 6.128572 = **11.414286 weeks**.
- Jeffreys: 0.5 / 11.414286 = **0.043805**/week.
- Intensity adjustment: over 2026-06-22 → 2026-10-02 DRC averaged (8 442 − 1 094)/14.714286 = 7 348/14.714286 = **499.38**/week; current is 433/week ⇒ ratio 433/499.38 = **0.8671**. Adjusted: 0.043805 × 0.8671 = 0.037983.

**λ_Uganda = 0.0380 per week** (prior run 0.0373). No further ×0.81 shade is applied: unlike the never-affected neighbours' rate, this estimate is derived *directly* from the null rather than from an intensity-proportional extrapolation, so the shade's correction is already built in; applying it again would double-count.

**Sanity check.** This implies P(Uganda reports ≥ 1 new confirmed case by 2026-11-01) ≈ 0.157 — roughly a one-in-six chance over four-plus weeks, for the one country that has already imported 15 cases, sits across a border carrying ~30 500 measured weekly crossings from the two affected provinces, and would satisfy the event with a single case. Set against 103 days of observed silence spanning the epidemic's peak, and a source epidemic that has stopped declining, ~15–16 % is the level I can defend; the ±1 estimator range above (0.029–0.082/week after the intensity adjustment) would put it anywhere from ~12 % to ~31 %, so this number carries genuine uncertainty and is again the single value most worth revisiting next week.

### 5.3 Per-neighbour weekly hazards λ

**Σλ₈ = 0.03692** is evidence-calibrated in §5.1; **λ_Uganda = 0.0380** in §5.2. Total **Σλ₉ = 0.07492**.

The *relative ordering* among the eight is carried forward from the 2026-09-22 run, which re-ranked them on the mobility evidence in §1.3, and renormalised in the 2026-09-29 run after Kenya's removal. **No new geographic evidence arrived this run**, so the shares hold exactly:

| Neighbour | share (of 8) | λ = share × 0.03692 |
|---|---|---|
| Rwanda | 0.266241 | **0.00983** |
| South Sudan | 0.211928 | **0.00782** |
| Burundi | 0.146965 | **0.00543** |
| Republic of the Congo | 0.115016 | **0.00425** |
| Central African Republic | 0.093717 | **0.00346** |
| Tanzania | 0.067093 | **0.00248** |
| Zambia | 0.057508 | **0.00212** |
| Angola | 0.041534 | **0.00153** |
| — | 1.000000 | Σ = **0.03692** ✓ |
| **Uganda** | derived separately, §5.2 | **0.03800** |
| **Σλ₉** | | **0.07492** |

(Hand check of the share sum: 0.00983 + 0.00782 = 0.01765; + 0.00543 = 0.02308; + 0.00425 = 0.02733; + 0.00346 = 0.03079; + 0.00248 = 0.03327; + 0.00212 = 0.03539; + 0.00153 = **0.03692**. ✓)

Per-neighbour driver assessment (E = evidence-linked, **SP** = structural prior):

| Neighbour | λ /wk | Drivers |
|---|---|---|
| **Uganda** | 0.0380 | **E (up, decisive):** 15 realized importations + 5 local cases — the only demonstrated cross-border transmission in this outbreak. **E (up):** ~30 500 measured weekly crossings from Ituri/Nord-Kivu through 7 monitored PoEs, versus 5 465 travellers screened cumulatively ⇒ screening covers a small fraction of flow. **E (down):** 103 nominal case-free days (37 verified) spanning DRC's peak; 0 active contacts, 0 admissions, 98.8 % of 831 contacts through 21-day follow-up, 3 525 tested, 604 alerts with 98.3 % verified — a proven detection-and-containment system. **E (uncertainty, up):** dashboard 70 days stale, so a post-07-28 case would be invisible here. Highest λ by a factor of ~3.9. |
| **Rwanda** | 0.00983 | **E:** shares DRC's Nord-Kivu border; Goma, Rutshuru, Beni, Butembo and Oicha are in the outbreak-scoped DTM zone universe and Beni/Butembo/Katwa are Flowminder cohort origins. **E:** that same flank exported 15 cases to Uganda; 103 days since its last known export. **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ among the never-affected. |
| **South Sudan** | 0.00782 | **E:** 11 251 of the 30 500 measured weekly crossings run through the Aru/Ariwara/Mahagi tri-border belt (3 137 + 3 964 + 4 150, hand-summed), all DTM-universe zones; Haut-Uele, on the South Sudan border, is one of four provinces in the March Flowminder extracts. **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.00543 | **E (down):** its only DRC frontier is South Kivu, absent from every outbreak-scoped mobility layer. **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.00425 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's case data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank; western Tshopo appears in the March extracts but Tshopo touches no international border. |
| **Central African Republic** | 0.00346 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). **E (weak, up):** Haut-Uele in the March extracts is adjacent to the Bas-Uele/Nord-Ubangi belt fronting CAR. |
| **Tanzania** | 0.00248 | **E (weak, down):** its DRC frontier provinces (South Kivu, Tanganyika) are absent from the outbreak-scoped layers. **SP:** Lake Tanganyika (boat traffic, Kigoma) is a lower-volume, slower corridor than a road border; also borders Uganda, whose chains were extinguished as of the last verified observation. |
| **Zambia** | 0.00212 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul and far from the eastern flank; decent surveillance. |
| **Angola** | 0.00153 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |

### 5.4 Cumulative hazard multiplier by horizon

Windows are 9 / 16 / 23 / 30 days from the anchor (= 1.285714 / 2.285714 / 3.285714 / 4.285714 weeks) and the hazard decays at g = 0.99/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1)/ln g`, with ln 0.99 = −(0.01 + 0.00005 + 0.00000033) = **−0.01005033**.

- t₁ = 1.285714: exponent = −0.01292185 → g^t = 0.98716128 → A₁ = 0.01283872 / 0.01005033 = **1.277442**
- t₂ = 2.285714: exponent = −0.02297218 → g^t = 0.97728967 → A₂ = 0.02271033 / 0.01005033 = **2.259660**
- t₃ = 3.285714: exponent = −0.03302251 → g^t = 0.96751678 → A₃ = 0.03248322 / 0.01005033 = **3.232055**
- t₄ = 4.285714: exponent = −0.04307284 → g^t = 0.95784161 → A₄ = 0.04215839 / 0.01005033 = **4.194727**

(Sanity: with g ≈ 1, A(t) → t. The values sit just below 1.2857 / 2.2857 / 3.2857 / 4.2857 as they must for g < 1.)

Plus a one-off **in-flight term of 0.31** (**SP**) — probability mass from an importation that has already crossed before the cutoff and surfaces inside the horizon: up-to-21-day incubation, a **4-day** anchor→forecast gap (2026-10-02 → 2026-10-06, one day longer than last run), the DRC alert pool unmeasured since 2026-08-04 (59 d), and Uganda's as-of date 70 days stale. Moved 0.30 → 0.31: the longer gap is the dominant mechanical driver; the isolation column is now verified, which pulls the other way, but the worsening staleness terms and the parser instability keep it at 0.31 rather than 0.30.

- H₁ = 0.31 + 1.277442 = **1.587442**
- H₂ = 0.31 + 2.259660 = **2.569660**
- H₃ = 0.31 + 3.232055 = **3.542055**
- H₄ = 0.31 + 4.194727 = **4.504727**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24 (+ x⁵/120, x⁶/720 where they matter at 3 dp).

**Worked examples.**
- **Uganda +4:** x = 4.504727 × 0.0380 = 0.17117963; x²/2 = 0.01465123; x³/6 = 0.00083600; x⁴/24 = 0.00003578; x⁵/120 = 0.00000122; x⁶/720 = 0.00000003. p = 0.17117963 − 0.01465123 + 0.00083600 − 0.00003578 + 0.00000122 − 0.00000003 = 0.15732981 → **0.157**.
- **Rwanda +4:** x = 4.504727 × 0.00983 = 0.04428147; p = 0.04428147 − 0.00098043 + 0.00001447 − 0.00000016 = 0.04331535 → **0.043**.
- **South Sudan +1:** x = 1.587442 × 0.00782 = 0.01241380; p = 0.01241380 − 0.00007705 + 0.00000032 = 0.01233707 → **0.012**.
- **Angola +1:** x = 1.587442 × 0.00153 = 0.00242878; p = 0.00242878 − 0.00000295 = 0.00242583 → **0.002**.

| Neighbour | λ | +1 (unrounded → CSV) | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Uganda | 0.03800 | 0.05853942 → **0.059** | 0.09303104 → **0.093** | 0.12593287 → **0.126** | 0.15732981 → **0.157** |
| Rwanda | 0.00983 | 0.01548343 → **0.015** | 0.02494340 → **0.025** | 0.03421922 → **0.034** | 0.04331535 → **0.043** |
| South Sudan | 0.00782 | 0.01233707 → **0.012** | 0.01989419 → **0.020** | 0.02731878 → **0.027** | 0.03461373 → **0.035** |
| Burundi | 0.00543 | 0.00858277 → **0.009** | 0.01385635 → **0.014** | 0.01904959 → **0.019** | 0.02416394 → **0.024** |
| Republic of the Congo | 0.00425 | 0.00672392 → **0.007** | 0.01086164 → **0.011** | 0.01494099 → **0.015** | 0.01896299 → **0.019** |
| Central African Republic | 0.00346 | 0.00547751 → **0.005** | 0.00885161 → **0.009** | 0.01218072 → **0.012** | 0.01546551 → **0.015** |
| Tanzania | 0.00248 | 0.00392912 → **0.004** | 0.00635248 → **0.006** | 0.00874582 → **0.009** | 0.01110955 → **0.011** |
| Zambia | 0.00212 | 0.00335971 → **0.003** | 0.00543287 → **0.005** | 0.00748104 → **0.007** | 0.00950457 → **0.010** |
| Angola | 0.00153 | 0.00242583 → **0.002** | 0.00392386 → **0.004** | 0.00540469 → **0.005** | 0.00686853 → **0.007** |

**No floor was needed on any `imported_case` cell this run** (smallest = 0.002).

Implied expected number of neighbour events over the four weeks = H₄ · Σλ₉ = 4.504727 × 0.07492 = **0.337**; restricted to the eight never-affected neighbours (comparable with prior runs) = 4.504727 × 0.03692 = **0.166**, versus 0.130 (09-29), 0.240 (09-22), 0.300 (09-15), 0.276 (09-08), 0.245 (09-01), 0.485 (08-25), 0.586 (08-18), 0.417 (08-11), 0.60 (08-04), 1.01 (07-28). On the comparable basis this is a **+28 %** revision, reversing part of last week's −46 % cut — driven almost entirely by `g` (0.89 → 0.99, H₄ 3.59 → 4.19) and the intensity ratio (0.973 → 1.033), with the base rate still falling.

**Revision versus the prior run, itemised:**

| Component | 2026-09-29 run | This run | Why |
|---|---|---|---|
| Anchor | 2026-09-26 (8 067 / 3 901), SitRep-only | **2026-10-02 (8 442 / 4 080)**, mirror **and** CSV | series advanced 6 d; mirror caught up |
| Base-rate hazard (never-affected) | 1 / 173.5714 = 0.0057613 | 1 / 181.2857 = **0.0055162** | +7.7 event-free country-weeks |
| Current / mean intensity ratio | 407 / 418.29 = 0.973 | 433 / 419.11 = **1.033** | incidence rose 395 → 453 while the denominator barely moved |
| Shade | ×0.81 | **×0.81** | held — null already in the base rate; staleness offsets |
| λ̄ (never-affected) | 0.0045407 | **0.0046155** | net +1.6 % |
| Σλ₈ | 0.03630 | **0.03692** | as above |
| λ_Uganda | 0.0373 | **0.0380** | longer null exposure (down) vs higher intensity ratio (up); net +1.9 % |
| Weekly hazard growth g | 0.89 | **0.99** | cases 0.98, deaths 1.03, isolation 0.96 → blend 0.991 |
| In-flight term | 0.30 | **0.31** | anchor→forecast gap 3 d → 4 d |
| Horizon windows (days) | 8 / 15 / 22 / 29 | **9 / 16 / 23 / 30** | anchor moved 6 d, horizons 7 d |
| H₄ | 3.5861 | **4.5047** | weaker decay + longer windows |
| f vector | 0.184 / 0.332 / 0.475 / 0.590 | **0.200 / 0.338 / 0.466 / 0.563** | re-derived at g = 0.99 and the new windows (§6) |
| Isolation column | down-weighted (grids unverifiable) | **used at full weight** | the 09-23/24/25 conflicts are now resolved `github_retained` |
| Per-neighbour ordering (8) and q vector | — | **unchanged** | no new geographic or Uganda evidence |

---

## 6. Local transmission

**Conditional q = P(≥ 1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥ 1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, has been flat at 20 cases since 2026-06-21, and processed 3 525 persons tested without a further case. Uganda contributed no new data for a seventh run, so the q vector is retained exactly (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| **Uganda** | **0.30** | **E:** its own realized 5/15 = 0.333, set marginally lower because those 5 local cases arose during the initial ramp-up, before the contact system reached 0 active contacts / 98.8 % 21-day completion / 0 admissions. A labelled judgment resting on that contrast |
| Rwanda | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = (0.45 + 0.45 + 0.42 + 0.38 + 0.38 + 0.35 + 0.35 + 0.30 + 0.26)/9 = 3.34/9 = 0.371, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k — re-derived this run with the new g and window lengths.** Local transmission by +k requires an importation *plus* a delay D = one serial interval + the second-generation case's incubation and its confirmation. I assume (**SP**; no in-repo data exists to calibrate D; unchanged from the last five runs so they stay comparable) F_D(0) = 0, F_D(1 wk) = 0.20, F_D(2 wk) = 0.55, F_D(3 wk) = 0.80, F_D(4 wk) = 0.92, F_D(5 wk) = 0.96, linearly interpolated. Then

`f_k = [ A_k · R_k + 0.31 · F_D(t_k + 0.5) ] / H_k`, where `R_k = ∫₀^{t_k} g^s F_D(t_k − s) ds / ∫₀^{t_k} g^s ds`

(the second term is the in-flight mass, whose importations are taken to have occurred ~0.5 wk before the anchor→forecast window). Integrals evaluated by midpoint rule on 4/6/6/6 sub-intervals; the midpoint approximation of each denominator reproduced A_k to within 0.002 % (1.277442 / 2.259659 / 3.232051 / 4.194717 against 1.277442 / 2.259660 / 3.232055 / 4.194727), confirming the quadrature.

| k | R_k | F_D(t_k + 0.5) | f_k |
|---|---|---|---|
| +1 | 0.133547 | 0.475000 | (1.277442 × 0.133547 + 0.31 × 0.475000)/1.587442 = 0.31784855/1.587442 = 0.200227 → **0.200** |
| +2 | 0.281772 | 0.746429 | (2.259660 × 0.281772 + 0.31 × 0.746429)/2.569660 = 0.86810176/2.569660 = 0.337827 → **0.338** |
| +3 | 0.425249 | 0.894286 | (3.232055 × 0.425249 + 0.31 × 0.894286)/3.542055 = 1.65165672/3.542055 = 0.466299 → **0.466** |
| +4 | 0.534303 | 0.951429 | (4.194727 × 0.534303 + 0.31 × 0.951429)/4.504727 = 2.53619807/4.504727 = 0.562919 → **0.563** |

Against last run's 0.184 / 0.332 / 0.475 / 0.590: +1 and +2 are *higher* (the windows are one day longer, 9/16 vs 8/15 days), while +3 and +4 are *lower* (with `g` now near 1 the weight `g^s` is almost flat, so importations are spread evenly through the window rather than front-loaded, leaving less time on average for a second generation to appear and be confirmed before the horizon). A no-longer-declining epidemic therefore raises `p_imported` (via H_k) while mildly lowering the *conditional* share of it that can mature into detected local transmission inside the same window.

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported and unrounded f. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.562919 = **0.25331 < 1** guarantees p_local ≤ p_imported at every cell, strictly in the unrounded values.

**Worked examples.**
- **Uganda +4:** 0.15732981 × 0.30 × 0.562919 = 0.15732981 × 0.1688757 = **0.02656919 → 0.027**.
- **South Sudan +4:** 0.03461373 × 0.45 × 0.562919 = 0.03461373 × 0.25331355 = **0.00876812 → 0.009**.
- **Rwanda +4:** 0.04331535 × 0.26 × 0.562919 = 0.04331535 × 0.14635894 = **0.00633959 → 0.006**.
- **Angola +1:** 0.00242583 × 0.38 × 0.200227 = 0.00242583 × 0.07608626 = **0.00018458 → 0.001 (floor)**.

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Uganda | 0.30 | 0.00351636 → **0.004** | 0.00942852 → **0.009** | 0.01761671 → **0.018** | 0.02656919 → **0.027** |
| South Sudan | 0.45 | 0.00111160 → **0.001** | 0.00302436 → **0.003** | 0.00573242 → **0.006** | 0.00876812 → **0.009** |
| Rwanda | 0.26 | 0.00080605 → **0.001** | 0.00219090 → **0.002** | 0.00414867 → **0.004** | 0.00633959 → **0.006** |
| Burundi | 0.42 | 0.00072177 → **0.001** | 0.00196604 → **0.002** | 0.00373078 → **0.004** | 0.00571298 → **0.006** |
| Republic of the Congo | 0.38 | 0.00051160 → **0.001** | 0.00139435 → **0.001** | 0.00264745 → **0.003** | 0.00405636 → **0.004** |
| Central African Republic | 0.45 | 0.00049354 → **0.001\*** | 0.00134564 → **0.001** | 0.00255593 → **0.003** | 0.00391762 → **0.004** |
| Tanzania | 0.35 | 0.00027535 → **0.001\*** | 0.00075111 → **0.001** | 0.00142736 → **0.001** | 0.00218882 → **0.002** |
| Zambia | 0.35 | 0.00023544 → **0.001\*** | 0.00064238 → **0.001** | 0.00122094 → **0.001** | 0.00187261 → **0.002** |
| Angola | 0.38 | 0.00018458 → **0.001\*** | 0.00050372 → **0.001** | 0.00095768 → **0.001** | 0.00146925 → **0.001** |

`*` = **0.001 reporting floor applied** in place of a 3-dp round to 0.000, per the convention used in earlier runs to avoid degenerate zero probabilities. **Four** `local_transmission` cells needed the floor (CAR, Tanzania, Zambia, Angola at +1), against six last week. The unrounded values above are strictly ordered throughout and are the basis for every aggregate.

---

## 7. ANY_NEIGHBOUR aggregate

**Stated dependence assumption: approximate independence across neighbours**, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and rounded only at the end. The justification and its direction of error: the nine risks share one dominant driver (DRC's epidemic intensity and its north-eastern geography), so they are in truth **positively correlated** — a regional surge would raise all of them together. Positive correlation makes the true P(≥ 1) *lower* than the independence product, so these aggregates are, if anything, mildly **upper-biased**. I keep independence because the correlation cannot be quantified from in-repo data and because an upper-biased aggregate is the safer error for a spillover-risk product.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ₉), with Σλ₉ = 0.07492.

- +1: 1.587442 × 0.07492 = 0.11893116; e^−x = 1 − 0.11893116 + 0.00707231 − 0.00028034 + 0.00000833 − 0.00000020 = 0.88786894 → ANY = 0.11213106 → **0.112**
- +2: 2.569660 × 0.07492 = 0.19251892; e^−x = 1 − 0.19251892 + 0.01853177 − 0.00118909 + 0.00005723 − 0.00000220 + 0.00000007 = 0.82487886 → ANY = 0.17512114 → **0.175**
- +3: 3.542055 × 0.07492 = 0.26537076; e^−x = e^−0.25 × e^−0.01537076 = 0.77880078 × 0.98474676 = 0.76692145 → ANY = 0.23307855 → **0.233**
- +4: 4.504727 × 0.07492 = 0.33749414; e^−x = e^−0.30 × e^−0.03749414 = 0.74081822 × 0.96320007 = 0.71355611 → ANY = 0.28644389 → **0.286**

Bounds check against the **reported** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ min(1, Σ) |
|---|---|---|---|---|
| +1 | 0.059 | 0.112 | 0.116 | OK |
| +2 | 0.093 | 0.175 | 0.187 | OK |
| +3 | 0.126 | 0.233 | 0.254 | OK |
| +4 | 0.157 | 0.286 | 0.321 | OK |

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.00785629, Σp²/2 = 0.00000772 → ln ∏ = −0.00786401 → ∏ = 0.99216691 → ANY = 0.00783309 → **0.008**
- +2: Σp = 0.02124702, Σp²/2 = 0.00005585, Σp³/3 = 0.00000032 → ln ∏ = −0.02130319 → ∏ = 0.97892211 → ANY = 0.02107789 → **0.021**
- +3: Σp = 0.04003794, Σp²/2 = 0.00019616, Σp³/3 = 0.00000194 → ln ∏ = −0.04023604 → ∏ = 0.96056268 → ANY = 0.03943732 → **0.039**
- +4: Σp = 0.06089454, Σp²/2 = 0.00044894, Σp³/3 = 0.00000667 → ln ∏ = −0.06135015 → ∏ = 0.94049388 → ANY = 0.05950612 → **0.060**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ min(1, Σ) |
|---|---|---|---|---|
| +1 | 0.004 | 0.008 | 0.012 | OK |
| +2 | 0.009 | 0.021 | 0.021 | OK (equality at 3 dp; strict on unrounded values — 0.021078 < 0.021247) |
| +3 | 0.018 | 0.039 | 0.041 | OK |
| +4 | 0.027 | 0.060 | 0.061 | OK |

ANY(local) ≤ ANY(imported) at every horizon: 0.008 ≤ 0.112; 0.021 ≤ 0.175; 0.039 ≤ 0.233; 0.060 ≤ 0.286. OK.

---

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, rolling 7-day clean-endpoint windows). Now **453** after 375 and 501, with eight consecutive rising windows. A week ending ~2026-10-09 **above ~500** would confirm a genuine re-acceleration, push `g` to ≈ 1.06 and the +4 `ANY_NEIGHBOUR` imported figure toward ~0.31; a fall **below ~380** would restore `g` to ≈ 0.91 and pull the +4 aggregate to ~0.26. This is now the single most consequential number in the forecast.
2. **Whether the 09-18→09-25 dip was a reporting artefact.** If the next two weekly totals sit near 430–460, the fortnight-flat reading is right and `g` ≈ 0.99 is correct; if they resume ~500+, the dip was noise around a flat-or-rising epidemic and `g` should go above 1 for the first time since 2026-09-08.
3. **Deaths per day** (32.6/day over 09-25 → 10-02, up from 25.1/day). Deaths rebounded in step with cases, so the two columns are again agreeing — now on a *flat* reading rather than a declining one. A third rising week would push `g_deaths` above 1.1.
4. **Parser reliability** (`github_parser_conflicts`). Eight new conflicts in ten days, five of them touching confirmed cases **and** deaths, all resolved `github_retained`. If the mirror ever stalls while the parser stays broken, there will be no clean anchor and anchor selection will have to fall back to an earlier date.
5. **`national_suspected_cases_under_investigation`** — frozen at **13 393 (2026-08-04)** for 59 days, and again listed as missing in the 2026-10-01 fallback. Its resumption remains the last clean test of whether the confirmed curve is detection-limited.
6. **Uganda's `dashboard_as_of_date` advancing past 2026-07-28.** Stuck for ten runs while `dashboard_updated_relative` slid 7 → … → **70** days. λ_Uganda = 0.0380 rests directly on how much credit the unverified 9.43 weeks deserve (§5.2). A refresh showing cumulative confirmed still 20 would cut λ_Uganda toward ~0.027 and the +4 Uganda figure toward ~0.12; a refresh showing any new case resolves the highest-probability cell in the table as an event.
7. **Uganda's `total_persons_tested` resuming its rise with cumulative confirmed still 20** (unchanged at 3 525 for seven runs). Each further increment is a dated negative observation justifying a tighter Uganda hazard.
8. **A new `data/processed/<country>/` folder** — the operational signal that a never-affected neighbour has become affected, and the resolution mechanism for those eight `imported_case` events.
9. **Publication of DRC subnational (provincial / health-zone) case counts.** Still the single highest-value missing input: it would convert §5.3's ordering from structural prior to evidence.
10. **Any refresh of `README_bdbv2026_mobility_data.md` or the underlying mirror** (manifest `checked_at` still 2026-07-27). A change in the *provinces* covered would immediately re-rank §5.3.

---

## 9. Key uncertainties

1. **`g` is genuinely ambiguous this week, and it moves every cell.** The eight case cuts span 0.871–1.208 and the six death cuts span 0.863–1.295; the split is systematic (≥ 2-week cuts below 1, 1-week cuts above 1), and the blend 0.991 sits on the knife-edge. At g = 0.89 (last week's value) the +4 `ANY_NEIGHBOUR` imported figure would be ~0.25; at g = 1.08 it would be ~0.31. The whole 0.25–0.31 band is defensible on the current data.
2. **λ_Uganda is the least well-determined single number and it dominates the aggregate.** The two defensible null-based estimators bracket ~0.029–0.082/week after the intensity adjustment; I chose 0.0380 via a 65 % credit to the unverified exposure (**SP**). At the bracket ends, Uganda's +4 imported probability would be ~0.12 or ~0.31 and the +4 `ANY_NEIGHBOUR` imported figure ~0.25 or ~0.40. Everything hinges on how much a 70-day-stale dashboard is worth as evidence of absence.
3. **The upstream parser is now unreliable.** Five of the six days before the anchor required the mirror to override a nonsensical parser value for confirmed cases *and* deaths (§1.1). The combiner resolved all of them correctly and the series is monotone, but the margin for error has narrowed: a single week in which the mirror lags and the parser stays broken would leave no clean anchor.
4. **There is still no subnational DRC case series.** The mobility corpus tells me which provinces the response is *analysing* (Ituri, Nord-Kivu, Haut-Uele, western Tshopo), not where cases are today. If transmission has shifted west (Kinshasa / Kongo Central) or north, RoC, Angola and CAR are materially under-forecast and Rwanda/South Sudan/Uganda over-forecast.
5. **The mobility layers are stale relative to the anchor** (manifest `checked_at` 2026-07-27; PoE table `retrieved_on` 2026-05-18; IDP series ends 2025-12-22; cohort follow-up ends 2026-06-08). They encode connectivity *structure*, which changes slowly, not current transmission.
6. **The PoE table measures only the Uganda border.** Using it to rank Rwanda, South Sudan and Burundi combines its province attribution (evidence) with unmeasured assumptions about crossing volumes elsewhere (**SP**).
7. **Detection is part of the event.** `imported_case` requires official confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection; strong-surveillance neighbours (Rwanda, Uganda) the reverse. Both are folded into a single λ, conflating two distinct processes.
8. **q = 0.333 rests on one country and 15 importations**, all before 2026-06-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
9. **F_D behind the f vector is entirely a structural prior**, as are the 0.5/0.3/0.2 column weights behind `g`, the 0.31 in-flight term, the ×0.81 shade, and the 65 % exposure credit for Uganda. Together these move H₄ by roughly ±10 % and f₄ by roughly ±0.15.
10. **Independence for ANY_NEIGHBOUR is false** (shared driver); the aggregates are mildly upper-biased (§7).
11. **No WHO regional risk assessment, IHR/PoE policy document or vaccination record is in this repository.** The only *evidence* proxies for PoE intensity and preparedness are Uganda's screening/testing/alert counters and the Imperial PoE volumes; all further preparedness differentiation is **SP**, and WHO's stated overall regional risk level could not be used at all.
12. **The weekly case series has swung 577 → 591 → 501 → 375 → 453 within five weeks.** These probabilities are an order of magnitude, not a fine calibration.
13. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and pulls the base rate down slightly.
14. **Four `local_transmission` cells sit at the 0.001 floor**; the unrounded table in §6 is the substantive output for those cells.

---

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 3 dp, none 0.000 or 1.000 (range 0.001–0.286). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs; strict in the unrounded values everywhere, since max q·f = 0.25331 < 1. Tightest reported margins are Angola +1 (0.001 vs 0.002) and Zambia +1 (0.001 vs 0.003). OK
- `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` for both events at all four horizons (§7 tables), checked against reported values and, where equality appears at 3 dp (local +2), against unrounded ones. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC` on every row; `anchor_date` = 2026-10-02 on every row; `days_from_anchor` = 9/16/23/30 matching +1/+2/+3/+4 (horizon_dates 2026-10-11 / 10-18 / 10-25 / 11-01 — the first four Sundays strictly after `forecast_date` 2026-10-06). OK
- **DRC never appears as a `neighbour_country`.** All nine DRC land neighbours appear, including Uganda; Kenya does not. OK
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/README_bdbv2026_mobility_data.md`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP**. OK
- All arithmetic done by hand and shown; no script was written or run to compute any forecast value or intermediate quantity. OK
- Agreement between the GitHub per-column mirror and the combined CSV verified at the anchor date 2026-10-02 on all four live columns (8 442 / 4 080 / 2 213 / 846). The eight new `github_parser_conflicts` (2026-09-23 … 2026-10-01) are all `github_retained` and the retained values are the ones used. OK
- No `forecasts/spread/2026-10-06.csv` existed before this run, so no `_v2` suffix was needed. OK
- Safety boundary observed: only population-level surveillance counts, epidemiological summaries and aggregate mobility statistics were used; no laboratory, clinical, sample-handling or other protocol-level content was read, restated, transformed or inferred. OK
