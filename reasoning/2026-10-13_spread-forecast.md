# Cross-border spillover forecast — BDBV 2026 outbreak, source country DRC

- **forecast_date:** 2026-10-13 (Tuesday; supplied by the pipeline runtime contract and independently corroborated in-repo — see §3)
- **Information cutoff:** 2026-10-13T00:00:00Z
- **anchor_date:** 2026-10-10; **anchor:** cumulative confirmed cases **8 978**, cumulative confirmed deaths **4 336**
- **source_countries:** `DRC`
- **Output CSV:** `forecasts/spread/2026-10-13.csv` (80 data rows + header; **no `_v2` suffix** — `forecasts/spread/` contained only 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06 and 10-06_v2 before this run)
- **Prior:** `forecasts/spread/2026-10-06_v2.csv` + `reasoning/2026-10-06_spread-forecast_v2.md` (the authoritative `_v2` version of that round), used as a prior and scored in §2. Not copied.

This file forecasts **spillover risk to DRC's nine land neighbours only**. DRC never appears as a `neighbour_country`.

**Scope note.** Only population-level outbreak-surveillance counts, published epidemiological summaries and aggregate mobility statistics were used. Nothing in this analysis touches laboratory, clinical, sample-handling or other operational-protocol material, and none was read from or reconstructed for any source.

---

## 1. Sources actually read this run

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected-in-isolation; daily rows 2026-05-14 → **2026-10-10** (141 data rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance (INSP DRC = national MoH, mirrored via GitHub `INRB-UMIE/BDBV2026-Data`); per-column `latest_date`/`latest_value` now **2026-10-06** for confirmed (8 728), deaths (4 205), recovered (2 269), isolation (1 066); `national_suspected_cases_under_investigation` still frozen at **13 393 (2026-08-04)** and `national_cumulative_suspected_cases` at 2026-08-04; `insp_fallback` for **2026-10-10 (SitRep n.149)**; four new `insp_gap_fallbacks` for **2026-10-07 (n.146), 10-08 (n.147), 10-09 (n.148), 10-10 (n.149)**; `parser_preferred_dates` (2026-08-08, 2026-08-25); `github_parser_conflicts` now listing 2026-08-02, 08-08, 08-25, **10-01, 10-04, 10-05, 10-06** |
| `data/processed/README_bdbv2026_mobility_data.md` | Unchanged (review date 2026-09-17; manifest `checked_at` 2026-07-27). Cross-border PoE passenger volumes DRC→Uganda by health zone; province/health-zone scope of every outbreak-response mobility layer; data-quality caveats. Sole geographic evidence in-repo |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows); cumulative flat at **20** since **2026-06-21** (last new case, +1 that day) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Two dated snapshots (2026-07-21, 2026-07-28), 15 fields: imported 15 / local 5, contacts 831 listed / 821 completed / 0 active, alerts 604 / 594 verified, admissions 0, travellers screened 5 465 (inbound 2 105 / outbound 1 714), `total_persons_tested` 2 482 → **3 525**, deaths 2, recoveries 18 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` **"Updated 77 days ago"**, `case_series_end` 2026-07-28, `latest_cumulative_confirmed_cases` **20**, `latest_total_persons_tested` **3 525** |
| `data/processed/outdated_INSP_reports.csv` | SitRep supersession log; **no new entry this run** (last is 2026-10-05) |
| `reasoning/2026-10-06_spread-forecast_v2.md`, `forecasts/spread/2026-10-06_v2.csv` | Prior: hazard-model structure (Poisson onset hazard, per-neighbour shares, q vector, F_D, in-flight term), previous λ / Σλ / g / H / f values, and the +1 probabilities scored in §2 |

### 1.1 Authority, source agreement, and the choice of anchor

All DRC figures are **INSP / national MoH**; there is no aggregator anywhere in the chain and therefore no MoH-vs-aggregator conflict.

**The mirror has stalled; the primary SitRep stream has not.** The GitHub per-column mirror's `latest_date` is **2026-10-06** on all four live columns and agrees exactly with the combined CSV there (8 728 / 4 205 / 2 269 / 1 066). The four days after that (2026-10-07 … 10-10) enter the CSV through `insp_gap_fallbacks`, i.e. direct parses of SitRep n.146–n.149. This reverses last week's position, when the mirror was current to the anchor; the anchor is again **primary-SitRep-only**, as it was before 2026-10-06.

**Anchor = 2026-10-10.** It is the latest date on or before the cutoff carrying either cumulative confirmed cases or cumulative confirmed deaths — in fact both (8 978 / 4 336, SitRep n.149, cross-confirmed in `insp_fallback` and `insp_gap_fallbacks`). Both values are monotone against every preceding non-blank day. `days_from_anchor` to the four horizons = **8 / 15 / 22 / 29**.

**Two days of broken grid capture, correctly suppressed.** `insp_gap_fallbacks` for **2026-10-07 (n.146)** and **2026-10-08 (n.147)** carry `national_cumulative_confirmed_cases = "4"` and `national_cumulative_confirmed_deaths = "2"` — nonsensical against 8 728 on 10-06 and 8 914 on 10-09. The combined CSV correctly leaves both cells **blank** on those two dates while keeping their recovered (2 292 / 2 320) and isolation (980 / 950) values, which are plausible and monotone-ish. **I use neither 10-07 nor 10-08 as a case/death window endpoint anywhere below.** The same `"4"/"2"` pathology appears as a *conflict* (resolved `github_retained`) on 10-01, 10-04, 10-05 and 10-06, where the mirror still had a value to override. On 10-07/10-08 there was no mirror value to fall back on, so the cells were dropped — the right behaviour, but it shows how thin the margin has become.

**2026-10-03 has no row at all** (no SitRep ingested for that date). I therefore avoid any 7-day block whose endpoint is 10-03.

**A provenance-log change worth recording.** Last week's file documented `github_parser_conflicts` entries for 2026-09-23, 09-24, 09-25, 09-27, 09-28, 09-29 and 09-30. Those entries are **no longer present** in the metadata; the log now runs 08-02, 08-08, 08-25, 10-01, 10-04, 10-05, 10-06. The **data did not change**: the CSV values on 09-23/24/25 are still 7 890 / 7 946 / 7 989 confirmed and 893 / 848 / 828 in isolation — exactly the mirror values last week's run said had been retained. So this is a rebuilt/trimmed conflict log, not a revision to the series. I flag it in §9 because it means the metadata can no longer be relied on as a complete audit trail of past reconciliations.

### 1.2 Data integrity

Confirmed cases and confirmed deaths are **monotone without exception across every non-blank row from 2026-08-06 to the anchor**. The new values since the last anchor (2026-10-02 = 8 442 / 4 080) are:

| Date | Confirmed | Deaths | Source |
|---|---|---|---|
| 2026-10-03 | — (no row) | — | — |
| 2026-10-04 | 8 603 | 4 148 | mirror (conflict, `github_retained`) |
| 2026-10-05 | 8 665 | 4 178 | mirror (conflict, `github_retained`) |
| 2026-10-06 | 8 728 | 4 205 | mirror (conflict, `github_retained`) |
| 2026-10-07 | blank | blank | parser gave 4 / 2 → suppressed |
| 2026-10-08 | blank | blank | parser gave 4 / 2 → suppressed |
| 2026-10-09 | 8 914 | 4 315 | SitRep n.148 fallback |
| 2026-10-10 | **8 978** | **4 336** | SitRep n.149 fallback (= anchor) |

Residual defects, none touching a window endpoint used in §4:

1. **2026-08-05** still has no usable confirmed value; 2026-10-03 has no row; 2026-10-07 / 10-08 have no case or death value. Cumulative series with clean endpoints ⇒ no bias in any block I use.
2. **`national_suspected_cases_under_investigation` is frozen at 13 393 (2026-08-04)**, now **67 days** stale, and is again listed among `missing_columns` in the 2026-10-10 fallback. The alert-pool denominator remains unusable.
3. **`national_cumulative_suspected_cases`** likewise frozen since 2026-08-04 (mirror `latest_value` 270).

### 1.3 Geographic resolution — unchanged from the last three runs

`data/processed/README_bdbv2026_mobility_data.md` is unchanged (review date 2026-09-17; snapshot unchanged since `checked_at` 2026-07-27). A re-read confirms the two facts that drive the per-neighbour ordering:

- **A quantified DRC→Uganda corridor.** `processed/cross_border__poe_passengers__static.csv` (7 rows; Imperial College MRC GIDA report of 18 May 2026): Ariwara/Odramacaku 448 daily · 3 137 weekly; Aru/Vurra 566 · 3 964; Binza/Busanza 131 · 919; Boga/Ntoroko Main 264 · 1 846; Kamango/Busunga 1 308 · 9 158; Mahagi/Goli 593 · 4 150; Mutwanga/Mpondwe 1 047 · 7 326. Hand-summed: 448+566 = 1 014; +131 = 1 145; +264 = 1 409; +1 308 = 2 717; +593 = 3 310; +1 047 = **4 357 passengers/day**. Weekly: 3 137+3 964 = 7 101; +919 = 8 020; +1 846 = 9 866; +9 158 = 19 024; +4 150 = 23 174; +7 326 = **30 500/week**. All seven PoEs are in **Ituri (4) and Nord-Kivu (3)**. The measured direction is *into Uganda*, i.e. outward exportation pressure from the affected provinces.
- **The outbreak's analytical geography is the north-east.** Flowminder short-trip cohort origins are Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri) and Beni, Butembo, Katwa (Nord-Kivu); the March 2026 Flowminder provincial extracts cover Ituri, Nord-Kivu, Haut-Uele and western Tshopo; the IOM DTM 44-zone universe is "Ituri, Nord-Kivu and adjacent", naming the border zones Aru, Ariwara, Adi, Adja, Mahagi, Biringi, Laybo (far north-east Ituri) and Goma, Rutshuru, Beni, Butembo, Oicha (Nord-Kivu). **South Kivu appears in none of the outbreak-scoped layers.**

Limits, restated: the PoE table measures **only** the Uganda border, so relative crossing volumes elsewhere remain a structural prior (**SP**); all layers are pre- or early-outbreak snapshots (IDP series ends 2025-12-22; cohort follow-up ends 2026-06-08); there is still **no DRC subnational case series**; and the README's own author flags byte-identical March inflow/outflow matrices, non-origin-specific short-trip matrices, and ~24 silently dropped zone labels. I use these data **qualitatively, for ordering only**, never to set the hazard level.

**Still absent from the repository:** any WHO risk assessment, IHR/PoE policy document, vaccination record, or third-country case data. Where the task asks me to weigh "WHO's overall regional risk level" and neighbour preparedness, the only *evidence* is Uganda's screening/testing/alert counters plus the PoE volumes; all further differentiation is labelled **SP**.

**Drivers I could not assess from evidence:** WHO's stated overall regional risk level (no such document in-repo); border-closure or entry-screening policy in any neighbour; vaccination coverage (ring or PoE-worker) anywhere; 2026 displacement flows; and the current *subnational* location of DRC transmission, i.e. proximity of active transmission to any specific border and days since the last case near it. The last of these is the single biggest evidential hole: "proximity of active transmission to that border" is proxied here entirely by the mobility corpus's province scope, which tells me where the response is *analysing*, not where cases are now.

---

## 2. Scoring the prior round (2026-10-06_v2, +1 horizon = 2026-10-11)

The 2026-10-06 forecast's +1 horizon (2026-10-11) has now passed and lies before this cutoff. Its `imported_case` +1 values were Uganda 0.059, Rwanda 0.015, South Sudan 0.012, Burundi 0.009, RoC 0.007, CAR 0.005, Tanzania 0.004, Zambia 0.003, Angola 0.002, with `ANY_NEIGHBOUR` **0.112**; `local_transmission` +1 was Uganda 0.004 and 0.001 elsewhere, ANY 0.008.

**What the repository now shows for that window.** `data/processed/` still contains exactly one country sub-folder (`uganda/`), whose case series is unchanged (66 rows, ends 2026-07-28, cumulative 20, last new case 2026-06-21) and whose 15-field snapshot is identical for an **eighth** consecutive run. No new `data/processed/<country>/` folder appeared. The pipeline is demonstrably live over the scored window: SitReps n.143 (10-04), n.144 (10-05), n.145 (10-06), n.146 (10-07), n.147 (10-08), n.148 (10-09) and n.149 (10-10) were all ingested, and the DRC series advanced 8 442 → 8 978. **No neighbour is recorded as having reported a BDBV case by 2026-10-11.**

**Verdict.** All nine neighbour × event outcomes at +1 resolved "no event"; the prior assigned ≤ 0.059 to each and 0.112 to the aggregate. The forecast was not falsified and remains well calibrated for a null week — the **twelfth consecutive** null week.

**How the prior's pre-registered leading indicators resolved.**

| Prior indicator | Trigger | Realised | Effect this run |
|---|---|---|---|
| #1 DRC weekly confirmed | "above ~500 ⇒ g ≈ 1.06 and +4 ANY ≈ 0.31; below ~380 ⇒ g ≈ 0.91, ANY ≈ 0.26" | Week 10-02→10-09 = **472**; 8-day rate 10-02→10-10 = 67.0/day (469/wk equivalent). **In between the triggers, nearer the top** | `g` raised 0.99 → **1.04**; +4 ANY = 0.307 |
| #2 Was the 09-18→09-25 dip an artefact? | "two totals near 430–460 ⇒ fortnight-flat, g ≈ 0.99" | 453 then **472** — the upper edge of that band and still rising | Dip confirmed as an artefact; the honest reading is now flat-to-rising, not flat |
| #3 Deaths per day | "a third rising week pushes g_deaths above 1.1" | Weekly deaths 228 → **235**; daily 32.6 → 33.6. **A third rising week, but only just** | `g_deaths` 1.03 → **1.02** (the long cuts pulled it back) |
| #4 Parser reliability | "if the mirror stalls while the parser stays broken there will be no clean anchor" | **This happened.** Mirror stalled at 10-06; parser returned 4 / 2 on 10-07 and 10-08, both suppressed. 10-09 and 10-10 parsed cleanly, so an anchor survived | In-flight term held at 0.31 rather than cut with the shorter gap; flagged in §9 |
| #5 `under_investigation` resumes | — | Still frozen at 13 393 (2026-08-04), now 67 d | Unchanged |
| #6 Uganda dashboard advances | "a refresh still showing 20 would cut λ_Uganda toward ~0.027" | **No refresh**; `dashboard_updated_relative` slid 70 → **77 days** | λ_Uganda held at the same 65 %-credit rule; unverified exposure grew one more week |
| #7 `total_persons_tested` rises | — | Unchanged at 3 525 for an eighth run | No tightening available |
| #8 A new `data/processed/<country>/` folder | — | None | Eight never-affected neighbours still treated as unaffected |

**What I changed as a result.**

1. **`g` raised 0.99 → 1.04 — the first value above 1 in this forecast series.** Cases, deaths and isolation now give 1.01 / 1.02 / 1.14 (§4.1). The isolation stock is the loud signal: its weekly mean jumped 822 → 953 (+16 % over an 8-day centre-to-centre step), including the series' highest-ever daily value (1 066 on 2026-10-06).
2. **Intensity ratio raised 1.033 → 1.110**: current weekly incidence (468) is now 11 % above the outbreak's running mean (421.8).
3. **Anchor moved 8 days (10-02 → 10-10) while the horizons moved 7**, so the windows *shortened* by one day: 8/15/22/29 against 9/16/23/30. This pulls every probability down slightly and is why Uganda's +1 falls (0.059 → 0.056) even though the hazard rose.
4. **In-flight term held at 0.31.** The anchor→forecast gap shortened 4 d → 3 d (down), but the mirror stall, two suppressed case/death days, and 77-/67-day staleness pull up. Net: hold.
5. **λ_Uganda 0.0380 → 0.0387**: one more week of (unverified) null exposure pushes it down, the higher intensity ratio pushes it up; the latter wins narrowly.
6. **Per-neighbour shares and the q vector unchanged**: no new geographic evidence and no new Uganda data arrived.
7. **`f` vector re-derived at g = 1.04 on the shorter windows**: 0.179 / 0.311 / 0.435 / 0.531, down from 0.200 / 0.338 / 0.466 / 0.563 — shorter windows plus a *rising* hazard back-loads importations, leaving less time for a second generation to mature and be confirmed inside the window.

Net effect: this run is **higher than the last at every horizon from +2 onward** and marginally lower at +1 (shorter window). The comparable expected-onset figure for the eight never-affected neighbours rises 0.166 → **0.181** (§5.4).

---

## 3. Neighbour set and horizons

**Neighbour set (9, per the task specification):** **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia.**

**Exclusions.** DRC itself (source, never a target row). Countries with only isolated imported or medevac cases and no DRC land border (e.g. France, Germany) — excluded by rule; there is in any case no in-repo evidence of any such case. Kenya — no DRC land border. Maritime-only states.

Border adjacency is static geography, used **only** to enumerate the target set; every risk-relevant judgment is separately sourced or labelled **SP**.

**Weekday confirmation (in-repo).** `numerical_data_uganda_metadata.json` gives `dashboard_as_of_text` = "**Tuesday**, 28 July 2026" and `dashboard_updated_relative` = "**Updated 77 days ago**". 2026-07-28 + 77 d = **2026-10-13**, and 77 = 11 × 7, so `forecast_date` is a **Tuesday**, exactly as the runtime contract states. The anchor 2026-10-10 is therefore a **Saturday**, and the four horizons below are Sundays.

| Horizon | horizon_date | Weekday | days_from_anchor (from 2026-10-10) | weeks from anchor |
|---|---|---|---|---|
| +1 | 2026-10-18 | Sunday | 8 | 1.142857 |
| +2 | 2026-10-25 | Sunday | 15 | 2.142857 |
| +3 | 2026-11-01 | Sunday | 22 | 3.142857 |
| +4 | 2026-11-08 | Sunday | 29 | 4.142857 |

(Day counts by hand: 10-10 → 10-18 = 8; → 10-25 = 15; October has 31 days so 10-10 → 10-31 = 21 and → 11-01 = 22; → 11-08 = 29.)

Probabilities are **cumulative**: P(the event is observed at least once after the information cutoff and by `horizon_date`).

---

## 4. Evidence at the anchor

### 4.1 DRC (authoritative: INSP / national MoH), as of 2026-10-10

- Cumulative confirmed cases **8 978**; confirmed deaths **4 336**.
- Crude CFR = 4 336 / 8 978 = **48.30 %**, versus 4 080 / 8 442 = 48.33 % at the prior anchor. Flat, as it has been all outbreak.
- Suspected cases under investigation: last available **13 393 (2026-08-04)** — **67 days** stale.

**The decline has reversed into a mild rise.** Non-overlapping 7-day blocks ending on the Friday phase (all endpoints clean; the anchor adds one trailing day):

| Block | Δ confirmed | per day |
|---|---|---|
| 08-28 (5 945) → 09-04 (6 522) | 577 | 82.43 |
| 09-04 → 09-11 (7 113) | 591 | 84.43 |
| 09-11 → 09-18 (7 614) | 501 | 71.57 |
| 09-18 → 09-25 (7 989) | **375** | 53.57 |
| 09-25 → 10-02 (8 442) | 453 | 64.71 |
| 10-02 → 10-09 (8 914) | **472** | 67.43 |
| 10-09 → **10-10 (8 978)** | 64 (1 day) | 64.00 |

Hand check: 472 + 64 = 536 = 8 978 − 8 442 over the 8 days 10-02 → 10-10 ⇒ 67.00/day. ✓

**Robustness of the trend reading to how the windows are cut** (all by hand; weekly totals used are 591, 501, 375, 453, 472 on the Friday phase):

| Cut | Implied weekly ratio |
|---|---|
| 1-week ratio 472 / 453 | **1.042** |
| 2-week endpoint ratio (375 → 472): (472/375)^(1/2) | **1.122** |
| 14-day block pair: 09-11→09-25 (+876) vs 09-25→10-09 (+925): (925/876)^(1/2) | **1.028** |
| Log-linear regression through the 5 Friday-phase weekly totals, slope −0.0550377/wk | e^−0.0550377 = **0.946** |
| Log-linear regression through the last three (375, 453, 472), slope +0.1150290/wk | e^+0.1150290 = **1.122** |
| Geometric mean of the four successive ratios from 591: (472/591)^(1/4) | **0.945** |
| 21-day block pair: 08-28→09-18 (+1 669) vs 09-18→10-09 (+1 300): (1300/1669)^(1/3) | **0.920** |
| 28-day block pair: 08-14→09-11 (+2 270) vs 09-11→10-09 (+1 801): (1801/2270)^(1/4) | **0.944** |

Unweighted mean of the eight cuts: 1.042+1.122 = 2.164; +1.028 = 3.192; +0.946 = 4.138; +1.122 = 5.260; +0.945 = 6.205; +0.920 = 7.125; +0.944 = **8.069**; /8 = **1.0086**. Adopted **g_cases = 1.01**.

The split is the same as last week's — short cuts above 1, cuts spanning three weeks or more below 1 — but the short cuts are no longer inflated by a single anomalous week: 375 is now two weeks back and both subsequent weeks (453, 472) are above it.

**Deaths (non-overlapping 7-day blocks, Friday phase, clean endpoints):**

| Block | Δ deaths | per day |
|---|---|---|
| 08-28 (2 862) → 09-04 (3 134) | 272 | 38.86 |
| 09-04 → 09-11 (3 437) | 303 | 43.29 |
| 09-11 → 09-18 (3 676) | 239 | 34.14 |
| 09-18 → 09-25 (3 852) | **176** | 25.14 |
| 09-25 → 10-02 (4 080) | 228 | 32.57 |
| 10-02 → 10-09 (4 315) | **235** | 33.57 |
| 10-09 → **10-10 (4 336)** | 21 (1 day) | 21.00 |

Weekly totals used: 303, 239, 176, 228, 235. Cuts, by hand:
1-week 235/228 = **1.031**; 2-week endpoint (235/176)^(1/2) = **1.156**; 14-day pair (463/415)^(1/2) = **1.056**; log-linear through the 5 totals, slope −0.0555413/wk → **0.946**; log-linear through the last three, slope +0.1445505/wk → **1.156**; geometric mean (235/303)^(1/4) → **0.938**; 21-day pair (639/814)^(1/3) → **0.922**; 28-day pair (878/1165)^(1/4) → **0.932**.
Sum: 1.031+1.156 = 2.187; +1.056 = 3.243; +0.946 = 4.189; +1.156 = 5.345; +0.938 = 6.283; +0.922 = 7.205; +0.932 = **8.137**; /8 = **1.0171**. Adopted **g_deaths = 1.02**.

**Isolation stock — the strongest signal this week.** Two consecutive 7-value weeks (2026-10-03 has no row, so the second week is 10-04 … 10-10, an 8-day span containing 7 observations):

- 09-26 … 10-02: 773, 817, 759, 851, 842, 869, 846 → sum 5 757, mean **822.43** (centre 09-29)
- 10-04 … 10-10: 896, 890, 1 066, 980, 950, 946, 945 → sum 6 673, mean **953.29** (centre 10-07)

Hand check of the second sum: 896+890 = 1 786; +1 066 = 2 852; +980 = 3 832; +950 = 4 782; +946 = 5 728; +945 = **6 673**; /7 = 953.286.

Step over 8 days (09-29 → 10-07) = 1.142857 weeks. Ratio 953.29 / 822.43 = **1.1591**; per week = 1.1591^(1/1.142857): ln 1.1591 = 0.1476516, /1.142857 = 0.1292202, e^0.1292202 = **1.1379**. Adopted **g_isolation = 1.14**.

*Sensitivity.* The 1 066 on 2026-10-06 is the highest value in the whole series and a 20 % jump on the prior day; it comes from the mirror and is not disputed in any conflict entry, so I keep it. Dropping it gives a 6-day mean of 5 607/6 = 934.5 and a weekly ratio of 1.118 instead of 1.138 — which would move the blended `g` from 1.039 to 1.035 and round to the same 1.04. The adopted value is therefore not sensitive to that one point.

**Setting the hazard growth term g.** Same weights as the prior eight runs (confirmed incidence 0.5, deaths 0.3, isolation stock 0.2 — the weighting is a labelled **SP**, chosen for how directly each column proxies the export hazard):

0.5 × 1.01 + 0.3 × 1.02 + 0.2 × 1.14 = 0.5050 + 0.3060 + 0.2280 = **1.0390**.

I adopt **g = 1.04**. This is the **first g above 1** in this forecast series. The judgment call here is that I did *not* lean it down despite the 21- and 28-day cuts sitting near 0.92–0.94: those long cuts are dominated by the high early-September weeks and are measuring where the epidemic *was*, whereas the question the hazard term answers is where the export pressure is *going* over the next four weeks. Three independent columns now point the same way over the last fortnight, which is the condition under which I am willing to let g exceed 1.

### 4.2 Uganda (authoritative: Uganda MoH dashboard) — a forecast target, not a source

- Cumulative confirmed **20**; deaths **2**; recoveries **18** (2 + 18 = 20 → all outcomes resolved).
- **imported_cases = 15; local_cases = 5** → 75 % of Uganda's cases were importations; **5 / 15 = 0.333 local cases per importation**.
- Last new confirmed case **2026-06-21** (`+1` that day); the daily series is flat at 20 for the 38 rows through 2026-07-28. Anchor 2026-10-10 − 2026-06-21 = **111 days** nominally case-free, of which only **37 days** (to 2026-07-28) are *verified* in this repository.
- `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 (98.8 %); `current_admissions` = **0**.
- Surveillance functioning: `total_alerts` 604, `alerts_verified` 594 (98.3 %); `total_persons_tested` **3 525**.
- PoE activity measurable: `travellers_screened` **5 465**; inbound 2 105; outbound 1 714.

**Nothing changed in Uganda's data for an eighth consecutive run** — all 15 snapshot fields identical. `dashboard_as_of_date` remains 2026-07-28 while `dashboard_updated_relative` has slid **7 → 10 → 21 → 28 → 35 → 42 → 49 → 56 → 63 → 70 → 77 days** across eleven runs. A new Ugandan case after 2026-07-28 would be **unobservable in this repository**; this is the single largest "absence of evidence" problem in the forecast and it is handled explicitly by the exposure-discount in §5.2.

**Screening covers only a small fraction of the flow.** The dashboard reports 5 465 travellers screened cumulatively; the PoE table puts DRC→Uganda crossings through seven monitored points at ~30 500 **per week**. Even allowing that the counters measure different things, the order-of-magnitude gap says Uganda's 111 case-free days are **not** explained by interdiction at the border — which is evidence that the export-and-establish probability per crossing is genuinely very small, and is the standing basis for the level shade in §5.1.

### 4.3 Evidence-based inferences that drive this forecast

1. **Realized importation precedent is strong and remains the hardest fact.** 15 laboratory-confirmed importations into one land neighbour. Cross-border export of BDBV in this outbreak is not hypothetical.
2. **Importation can seed onward generations.** Uganda's 5 local cases prove ≥ 1 onward generation followed importation, so P(local transmission | importation) is not negligible.
3. **The export hazard does not track DRC's burden proportionally.** All 15 Uganda importations occurred while DRC's cumulative confirmed count was between 13 (2026-05-17) and 1 048 (2026-06-21). The count has since risen **8.57×** (1 048 → 8 978) with **zero** further importations recorded and no other neighbour appearing anywhere in this repository. The single observed country-onset sits at cumulative case ~13 of 8 978 = the first **0.145 %** of integrated intensity; under a strict hazard ∝ incidence model, P(the one event lands that early) ≈ 0.0014. **The intensity-proportional model demonstrably over-predicts**; the true relationship is strongly saturating.
4. **The eastern flank is the exposed flank** — evidenced, not merely inferred (§1.3): every outbreak-response mobility layer is scoped to Ituri and Nord-Kivu (plus Haut-Uele and western Tshopo), and all seven measured PoEs lie in those two provinces.
5. **South Kivu sits outside that geography**, which keeps Burundi below its pre-09-22 rank (its only DRC frontier is South Kivu, via Uvira–Gatumba).
6. **Uganda's chains were closed and stayed closed** (0 active contacts, 0 admissions, 98.8 % of contacts through 21-day follow-up, 3 525 tested with cumulative confirmed still 20) — but that observation is now **74 days** older than the anchor.
7. **DRC's epidemic has turned mildly upward.** Weekly confirmed 375 → 453 → **472**; weekly deaths 176 → 228 → **235**; isolation-stock weekly mean 857 → 822 → **953**. Both the *level* (~470/week) and now the *direction* keep the export hazard non-trivial across all four horizons.
8. **The series is less well sourced at this anchor than at the last one**: mirror stalled at 10-06, anchor on primary-SitRep fallback only, two intervening days with unusable case/death grids (§1.1).

**Indirect (weak) evidence on the eight never-affected neighbours.** The pipeline gained a dedicated `data/processed/uganda/` folder when Uganda became affected; no analogous folder exists for any other country at this anchor, and the pipeline is demonstrably live (seven SitReps ingested in the last week). I treat this as **weak, indirect** evidence that no other neighbour has a confirmed BDBV case at the anchor — not positive confirmation, since the pipeline's country-coverage rules are not documented in-repo. This is what licenses treating those eight as "not yet affected" at baseline.

---

## 5. Calibrating the importation hazard (arithmetic by hand)

The nine neighbours split into two evidentially distinct groups, and I calibrate them separately.

### 5.1 The eight never-affected neighbours — country-onset hazard

**Empirical base rate.**
- Window: 2026-05-14 (first DRC row, 8 confirmed) → 2026-10-10 (anchor). Days = 17 (May) + 30 (Jun) + 31 (Jul) + 31 (Aug) + 30 (Sep) + 10 (Oct) = **149 days = 21.285714 weeks**.
- Candidate neighbours of DRC at outbreak start: **9** (including Uganda, then unaffected).
- Country-onsets observed: **1** (Uganda, first confirmed case 2026-05-15).
- Exposure = 9 × 21.285714 = **191.571426 country-weeks**.
- Naive average onset hazard = 1 / 191.571426 = **0.0052200** per country-week.
  *Hand check:* 191.571426 × 0.005 = 0.95785713; × 0.0002 = 0.03831429 (running 0.99617142); × 0.000020 = 0.00383143 → 1.00000285. So 0.00522 is right to 6 dp.
  (Prior runs: 0.00972 → 0.009044 → 0.008363 → 0.0079365 → 0.0073375 → 0.0068226 → 0.0064279 → 0.0061243 → 0.0057613 → 0.0055162; the denominator grew 10.3 country-weeks with no new event.)

**Recent-period null, as an independent check.** 2026-06-22 → 2026-10-10 = 9 + 31 + 31 + 30 + 10 = 111 days = 15.857143 weeks × 9 = **142.714287 country-weeks with zero onsets**, spanning the outbreak's peak.
- Jeffreys-type posterior mean from the recent window alone: 0.5 / 142.714287 = **0.0035035**/country-week.
- Rule-of-three 95 % upper bound: 3 / 142.714287 = **0.0210211**/country-week.
- Consistency of candidate means with the null, P(0 events) = exp(−142.714287 λ̄): at the adopted λ̄ = 0.0046916 → exp(−0.66956) = **0.512** (comfortable); at the unshaded 0.0057921 → exp(−0.82662) = **0.438** (comfortable); at 0.0210211 → exp(−3.0) = **0.050** (unlikely). The adopted level sits comfortably inside the null.

**Scaling to current epidemic intensity.**
Mean weekly confirmed incidence over the whole window = 8 978 × 7 / 149 = 62 846 / 149 = **421.785/week** (149 × 421 = 62 729; remainder 117/149 = 0.785).

Current weekly incidence, three cuts at the anchor:
- exact 7-day window 10-02 → 10-09: **472**
- 8-day window 10-02 → 10-10 rescaled: 536 × 7/8 = **469.00**
- 14-day rate 09-25 → 10-09: 925 / 2 = **462.50**

Mean = (472 + 469.00 + 462.50)/3 = 1 403.50/3 = 467.83. Adopted **468/week**.
Ratio = 468 / 421.785 = **1.1096** (421.785 × 1.1096 = 468.01). Prior runs: 1.624 → 1.386 → 1.768 → 1.688 → 1.2608 → 1.4056 → 1.414 → 1.244 → 0.973 → 1.033 → **1.110**.

Hazard ∝ incidence ⇒ current average neighbour onset hazard = 0.0052200 × 1.1096 = 0.0052200 + 0.00057211 = **0.0057921**/country-week.

**Shade ×0.81, held for a seventh run** → λ̄ = 0.0057921 × 0.81 = 0.00463368 + 0.00005792 = **0.0046916**/country-week.
- *Why not deeper, despite another 10.3 zero-onset country-weeks:* the accumulating null is **already fully absorbed** by the base rate itself, which fell 0.0055162 → 0.0052200 (−5.4 %) for exactly that reason; tightening the judgmental shade on the same evidence would double-count it. Against tightening: the Uganda dashboard is now 77 days stale and DRC's `under_investigation` 67 days stale, so a third-country event could be unobserved rather than absent; the mirror has stalled; and DRC's epidemic has turned upward.
- *Why not shallower:* the timing argument has tightened to **0.145 %** of integrated intensity; an **8.57×** rise in DRC's cumulative burden since the last importation has produced zero further country onsets; and ~30 500 measured weekly crossings with screening covering a small fraction of the flow make the null *more* informative, not less.

**Σλ over the eight never-affected neighbours** = 8 × 0.0046916 = **0.0375328**.

### 5.2 Uganda — re-importation hazard, derived from Uganda's own data

Uganda is already affected, so the never-affected base rate does not apply. The event for Uganda is *any* new officially confirmed case reported after the cutoff, which is a **re-importation-or-resurgence** hazard. Three candidate estimators, all from in-repo data:

1. **Intensity-proportional from the early cluster (rejected).** 15 importations over 2026-05-15 → 2026-06-21 = 37 days = 5.286 weeks ⇒ 2.838 importation-events/week, while DRC's mean weekly incidence in that window was ≈ (1 048 − 13)/5.286 ≈ 196/week. Scaling to the current 468/week (2.39×) would predict ≈ 6.8 importations/week — contradicted by ≥ 15.9 weeks of zero. This is the saturation of §4.3(3) in its starkest form. **Rejected.**
2. **Null-based, full nominal window.** Zero new confirmed cases over 2026-06-22 → 2026-10-10 = 15.857143 weeks. Jeffreys: 0.5 / 15.857143 = **0.0315315**/week.
3. **Null-based, verified window only.** Zero over 2026-06-22 → 2026-07-28 = 37 days = 5.285714 weeks. Jeffreys: 0.5 / 5.285714 = **0.0945946**/week.

Estimators 2 and 3 bracket the truth, and the gap between them *is* the dashboard-staleness problem. I resolve it as in the last three runs by crediting the verified 5.285714 weeks in full and the unverified 10.571429 weeks at **65 %** (**SP**): a new Ugandan case would be a significant regional event likely reported through channels this repository does not mirror, so the unverified period is partial — not zero and not full — evidence of absence.

- Effective exposure = 5.285714 + 0.65 × 10.571429 = 5.285714 + 6.871429 = **12.157143 weeks**.
- Jeffreys: 0.5 / 12.157143 = **0.0411281**/week. (*Check:* 12.157143 × 0.0411 = 0.499658; shortfall 0.000342 / 12.157143 = 0.0000281 ⇒ 0.0411281.)
- Intensity adjustment: over 2026-06-22 → 2026-10-10 DRC averaged (8 978 − 1 094)/15.857143 = 7 884/15.857143 = **497.19**/week; current is 468/week ⇒ ratio 468/497.19 = **0.9413**. Adjusted: 0.0411281 × 0.9413 = 0.03701529 + 0.00164512 + 0.00005347 = **0.0387139**.

**λ_Uganda = 0.03871 per week** (prior run 0.0380). No further ×0.81 shade is applied: unlike the never-affected neighbours' rate, this estimate is derived *directly* from the null rather than from an intensity-proportional extrapolation, so the shade's correction is already built in; applying it again would double-count.

**Sanity check.** This implies P(Uganda reports ≥ 1 new confirmed case by 2026-11-08) ≈ 0.170 — roughly a one-in-six chance over four weeks, for the one country that has already imported 15 cases, sits across a border carrying ~30 500 measured weekly crossings from the two affected provinces, and would satisfy the event with a single case. Set against 111 days of observed silence spanning the epidemic's peak, and a source epidemic that has resumed growing, ~17 % is the level I can defend; the ±1 estimator range above (0.030–0.089/week after the intensity adjustment) would put it anywhere from ~13 % to ~35 %, so this number carries genuine uncertainty and is again the single value most worth revisiting next week.

### 5.3 Per-neighbour weekly hazards λ

**Σλ₈ = 0.037533** is evidence-calibrated in §5.1; **λ_Uganda = 0.038714** in §5.2.

The *relative ordering* among the eight is carried forward from the 2026-09-22 run, which re-ranked them on the mobility evidence in §1.3, and renormalised in the 2026-09-29 run after Kenya's removal. **No new geographic evidence arrived this run**, so the shares hold exactly:

| Neighbour | share (of 8) | λ = share × 0.037533 | adopted (5 dp) |
|---|---|---|---|
| Rwanda | 0.266241 | 0.00999283 | **0.00999** |
| South Sudan | 0.211928 | 0.00795429 | **0.00795** |
| Burundi | 0.146965 | 0.00551604 | **0.00552** |
| Republic of the Congo | 0.115016 | 0.00431690 | **0.00432** |
| Central African Republic | 0.093717 | 0.00351748 | **0.00352** |
| Tanzania | 0.067093 | 0.00251820 | **0.00252** |
| Zambia | 0.057508 | 0.00215845 | **0.00216** |
| Angola | 0.041534 | 0.00155890 | **0.00156** |
| — | 1.000000 | Σ = 0.037533 | Σ₈ = **0.03754** |
| **Uganda** | derived separately, §5.2 | 0.0387139 | **0.03871** |
| **Σλ₉** | | | **0.07625** |

(Hand check of the adopted sum: 0.03871 + 0.00999 = 0.04870; + 0.00795 = 0.05665; + 0.00552 = 0.06217; + 0.00432 = 0.06649; + 0.00352 = 0.07001; + 0.00252 = 0.07253; + 0.00216 = 0.07469; + 0.00156 = **0.07625**. ✓ The 0.00001 gap against 0.037533 is rounding; I use the adopted 5-dp values throughout so that the `ANY_NEIGHBOUR` closed form in §7 is exactly the product of the per-neighbour values.)

Per-neighbour driver assessment (E = evidence-linked, **SP** = structural prior):

| Neighbour | λ /wk | Drivers |
|---|---|---|
| **Uganda** | 0.03871 | **E (up, decisive):** 15 realized importations + 5 local cases — the only demonstrated cross-border transmission in this outbreak. **E (up):** ~30 500 measured weekly crossings from Ituri/Nord-Kivu through 7 monitored PoEs, versus 5 465 travellers screened cumulatively ⇒ screening covers a small fraction of flow. **E (down):** 111 nominal case-free days (37 verified) spanning DRC's peak; 0 active contacts, 0 admissions, 98.8 % of 831 contacts through 21-day follow-up, 3 525 tested, 604 alerts with 98.3 % verified — a proven detection-and-containment system. **E (uncertainty, up):** dashboard 77 days stale, so a post-07-28 case would be invisible here. Highest λ by a factor of ~3.9. |
| **Rwanda** | 0.00999 | **E:** shares DRC's Nord-Kivu border; Goma, Rutshuru, Beni, Butembo and Oicha are in the outbreak-scoped DTM zone universe and Beni/Butembo/Katwa are Flowminder cohort origins. **E:** that same flank exported 15 cases to Uganda; 111 days since its last known export. **SP:** Goma–Gisenyi/Rubavu is among the highest-volume land crossings in Africa. **SP (down):** strong PoE screening, lab capacity and Ebola preparedness — high detection probability but also strong interdiction. Highest λ among the never-affected. |
| **South Sudan** | 0.00795 | **E:** 11 251 of the 30 500 measured weekly crossings run through the Aru/Ariwara/Mahagi tri-border belt (3 137 + 3 964 + 4 150, hand-summed), all DTM-universe zones; Haut-Uele, on the South Sudan border, is one of four provinces in the March Flowminder extracts. **SP:** highly porous border, displacement and informal-trade corridors, weakest health system in the set, low PoE capacity — importation both more likely and more likely to be detected late and large. |
| **Burundi** | 0.00552 | **E (down):** its only DRC frontier is South Kivu, absent from every outbreak-scoped mobility layer. **SP:** Uvira–Gatumba is a dense, high-frequency daily-commerce crossing; small country, limited response depth. |
| **Republic of the Congo** | 0.00432 | **SP:** Brazzaville–Kinshasa (river ferry/pirogue) is the largest bilateral flow with DRC, and DRC's case data are national so capital-region transmission cannot be excluded in-repo. **SP (down):** far from the eastern flank; western Tshopo appears in the March extracts but Tshopo touches no international border. |
| **Central African Republic** | 0.00352 | **SP:** long, unpoliced, riverine border with sparsely populated northern DRC; very weak surveillance (low detection probability, but also low crossing volume). **E (weak, up):** Haut-Uele in the March extracts is adjacent to the Bas-Uele/Nord-Ubangi belt fronting CAR. |
| **Tanzania** | 0.00252 | **E (weak, down):** its DRC frontier provinces (South Kivu, Tanganyika) are absent from the outbreak-scoped layers. **SP:** Lake Tanganyika (boat traffic, Kigoma) is a lower-volume, slower corridor than a road border; also borders Uganda, whose chains were extinguished as of the last verified observation. |
| **Zambia** | 0.00216 | **SP:** Kasumbalesa copper-belt trucking corridor is high-volume but long-haul and far from the eastern flank; decent surveillance. |
| **Angola** | 0.00156 | **SP:** borders DRC's far west/south-west (incl. Cabinda), furthest from the implicated flank; lowest connectivity to active transmission. Lowest λ. |

### 5.4 Cumulative hazard multiplier by horizon

Windows are 8 / 15 / 22 / 29 days from the anchor (= 1.142857 / 2.142857 / 3.142857 / 4.142857 weeks) and the hazard now **grows** at g = 1.04/week, so I integrate rather than sum whole weeks:

`A(t) = ∫₀^t g^s ds = (g^t − 1)/ln g`, with ln 1.04 = 0.04 − 0.0008 + 0.00002133 − 0.00000064 + 0.00000002 = **+0.0392207**.

- t₁ = 1.142857: exponent = 0.04482366 → g^t = 1.04584342 → A₁ = 0.04584342 / 0.0392207 = **1.168858**
- t₂ = 2.142857: exponent = 0.08404436 → g^t = 1.08767714 → A₂ = 0.08767714 / 0.0392207 = **2.235481**
- t₃ = 3.142857: exponent = 0.12326506 → g^t = 1.13118418 → A₃ = 0.13118418 / 0.0392207 = **3.344769**
- t₄ = 4.142857: exponent = 0.16248576 → g^t = 1.17643147 → A₄ = 0.17643147 / 0.0392207 = **4.498427**

(Sanity: with g > 1, A(t) > t. The values sit just above 1.1429 / 2.1429 / 3.1429 / 4.1429 as they must. Each exponentiation was done by the series 1 + x + x²/2 + x³/6 + … to six terms.)

Plus a one-off **in-flight term of 0.31** (**SP**) — probability mass from an importation that has already crossed before the cutoff and surfaces inside the horizon: up-to-21-day incubation, a **3-day** anchor→forecast gap (2026-10-10 → 2026-10-13, one day shorter than last run), the DRC alert pool unmeasured since 2026-08-04 (67 d), Uganda's as-of date 77 days stale, the mirror stalled at 10-06, and two intervening days whose case/death grids had to be suppressed. Held at 0.31: the shorter gap would argue for ~0.29, the four staleness/integrity terms for ~0.33, and I take the midpoint rather than claim precision I do not have.

- H₁ = 0.31 + 1.168858 = **1.478858**
- H₂ = 0.31 + 2.235481 = **2.545481**
- H₃ = 0.31 + 3.344769 = **3.654769**
- H₄ = 0.31 + 4.498427 = **4.808427**

`p_imported(i, k) = 1 − exp(−H_k · λ_i)`, expanded by hand as x − x²/2 + x³/6 − x⁴/24 (+ x⁵/120, x⁶/720 where they matter at 3 dp).

**Worked examples.**
- **Uganda +4:** x = 4.808427 × 0.03871 = 0.14425281 + 0.03846742 + 0.00336590 + 0.00004808 = 0.18613421; x²/2 = 0.01732297; x³/6 = 0.00107479; x⁴/24 = 0.00005001; x⁵/120 = 0.00000186; x⁶/720 = 0.00000006. p = 0.18613421 − 0.01732297 + 0.00107479 − 0.00005001 + 0.00000186 − 0.00000006 = 0.16983782 → **0.170**.
- **Rwanda +4:** x = 4.808427 × 0.00999 = 0.04803619; p = 0.04803619 − 0.00115374 + 0.00001847 − 0.00000022 = 0.04690070 → **0.047**.
- **South Sudan +1:** x = 1.478858 × 0.00795 = 0.01175692; p = 0.01175692 − 0.00006912 + 0.00000027 = 0.01168807 → **0.012**.
- **Angola +1:** x = 1.478858 × 0.00156 = 0.00230702; p = 0.00230702 − 0.00000266 = 0.00230436 → **0.002**.

| Neighbour | λ | +1 (unrounded → CSV) | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Uganda | 0.03871 | 0.05563882 → **0.056** | 0.09383654 → **0.094** | 0.13192409 → **0.132** | 0.16983782 → **0.170** |
| Rwanda | 0.00999 | 0.01466519 → **0.015** | 0.02510877 → **0.025** | 0.03585265 → **0.036** | 0.04690070 → **0.047** |
| South Sudan | 0.00795 | 0.01168807 → **0.012** | 0.02003320 → **0.020** | 0.02863736 → **0.029** | 0.03750557 → **0.038** |
| Burundi | 0.00552 | 0.00813016 → **0.008** | 0.01395280 → **0.014** | 0.01997220 → **0.020** | 0.02619336 → **0.026** |
| Republic of the Congo | 0.00432 | 0.00636835 → **0.006** | 0.01093623 → **0.011** | 0.01566463 → **0.016** | 0.02055815 → **0.021** |
| Central African Republic | 0.00352 | 0.00519208 → **0.005** | 0.00892007 → **0.009** | 0.01278239 → **0.013** | 0.01678323 → **0.017** |
| Tanzania | 0.00252 | 0.00371978 → **0.004** | 0.00639407 → **0.006** | 0.00916774 → **0.009** | 0.01204412 → **0.012** |
| Zambia | 0.00216 | 0.00318924 → **0.003** | 0.00548315 → **0.005** | 0.00786322 → **0.008** | 0.01033245 → **0.010** |
| Angola | 0.00156 | 0.00230436 → **0.002** | 0.00396306 → **0.004** | 0.00568522 → **0.006** | 0.00747309 → **0.007** |

**No floor was needed on any `imported_case` cell this run** (smallest = 0.002).

Implied expected number of neighbour events over the four weeks = H₄ · Σλ₉ = 4.808427 × 0.07625 = **0.367**; restricted to the eight never-affected neighbours (comparable with prior runs) = 4.808427 × 0.03754 = **0.181**, versus 0.166 (10-06), 0.130 (09-29), 0.240 (09-22), 0.300 (09-15), 0.276 (09-08), 0.245 (09-01), 0.485 (08-25), 0.586 (08-18), 0.417 (08-11), 0.60 (08-04), 1.01 (07-28). On the comparable basis this is a **+9 %** revision, a second consecutive increase.

**Revision versus the prior run, itemised:**

| Component | 2026-10-06_v2 run | This run | Why |
|---|---|---|---|
| Anchor | 2026-10-02 (8 442 / 4 080), mirror + CSV | **2026-10-10 (8 978 / 4 336)**, SitRep n.149 fallback only | series advanced 8 d; mirror stalled at 10-06 |
| Base-rate hazard (never-affected) | 1 / 181.2857 = 0.0055162 | 1 / 191.5714 = **0.0052200** | +10.3 event-free country-weeks |
| Current / mean intensity ratio | 433 / 419.11 = 1.033 | 468 / 421.785 = **1.110** | weekly incidence 453 → 472 while the denominator rose only ~2.5 |
| Shade | ×0.81 | **×0.81** | held — null already in the base rate; staleness offsets |
| λ̄ (never-affected) | 0.0046155 | **0.0046916** | net +1.6 % |
| Σλ₈ | 0.03692 | **0.03754** | as above |
| λ_Uganda | 0.0380 | **0.03871** | longer null exposure (down) vs higher intensity ratio (up); net +1.9 % |
| Weekly hazard growth g | 0.99 | **1.04** | cases 1.01, deaths 1.02, isolation 1.14 → blend 1.039 |
| In-flight term | 0.31 | **0.31** | shorter gap (down) vs mirror stall + worse staleness (up) |
| Horizon windows (days) | 9 / 16 / 23 / 30 | **8 / 15 / 22 / 29** | anchor moved 8 d, horizons 7 d |
| H₄ | 4.5047 | **4.8084** | hazard now growing; windows one day shorter |
| f vector | 0.200 / 0.338 / 0.466 / 0.563 | **0.179 / 0.311 / 0.435 / 0.531** | re-derived at g = 1.04 and the new windows (§6) |
| Per-neighbour ordering (8) and q vector | — | **unchanged** | no new geographic or Uganda evidence |

---

## 6. Local transmission

**Conditional q = P(≥ 1 onward generation established *and detected* | importation).**

Evidence anchor: Uganda recorded **5 local cases from 15 importations = 0.333 local cases per importation**. Attributing each local case to a distinct importation (the most generous attribution) gives P(≥ 1 onward case per importation) ≤ **0.333** — the only in-repo estimate of this conditional, and an upper bound per importation. Countervailing evidence that q is not higher: Uganda listed 831 contacts, completed 21-day follow-up on 821, reached 0 active contacts and 0 admissions, has been flat at 20 cases since 2026-06-21, and processed 3 525 persons tested without a further case. Uganda contributed no new data for an eighth run, so the q vector is retained exactly (the ±0.1 modulation for response capacity is **SP**):

| Neighbour | q | Rationale |
|---|---|---|
| South Sudan, Central African Republic | 0.45 | **SP:** weakest tracing/isolation capacity → an importation most likely to seed a detected onward generation |
| Burundi | 0.42 | **SP:** dense border populations, limited response depth |
| Republic of the Congo, Angola | 0.38 | **SP:** moderate capacity |
| Tanzania, Zambia | 0.35 | **SP:** moderate–good capacity |
| **Uganda** | **0.30** | **E:** its own realized 5/15 = 0.333, set marginally lower because those 5 local cases arose during the initial ramp-up, before the contact system reached 0 active contacts / 98.8 % 21-day completion / 0 admissions. A labelled judgment resting on that contrast |
| Rwanda | 0.26 | **SP:** strongest tracing/isolation and PoE capacity → most likely to intercept before a second generation |

Mean q = (0.45 + 0.45 + 0.42 + 0.38 + 0.38 + 0.35 + 0.35 + 0.30 + 0.26)/9 = 3.34/9 = 0.371, consistent with the Uganda-derived 0.333.

**Lag attenuation f_k — re-derived this run with the new g and window lengths.** Local transmission by +k requires an importation *plus* a delay D = one serial interval + the second-generation case's incubation and its confirmation. I assume (**SP**; no in-repo data exists to calibrate D; unchanged from the last six runs so they stay comparable) F_D(0) = 0, F_D(1 wk) = 0.20, F_D(2 wk) = 0.55, F_D(3 wk) = 0.80, F_D(4 wk) = 0.92, F_D(5 wk) = 0.96, linearly interpolated. Then

`f_k = [ A_k · R_k + 0.31 · F_D(t_k + 0.5) ] / H_k`, where `R_k = ∫₀^{t_k} g^s F_D(t_k − s) ds / ∫₀^{t_k} g^s ds`

(the second term is the in-flight mass, whose importations are taken to have occurred ~0.5 wk before the anchor→forecast window). Integrals evaluated by midpoint rule on 4/6/6/6 sub-intervals; the midpoint approximation of each denominator reproduced A_k to within 0.003 % (1.168852 / 2.235463 / 3.344711 / 4.498304 against 1.168858 / 2.235481 / 3.344769 / 4.498427), confirming the quadrature.

F_D(t_k + 0.5), by linear interpolation:
- t₁+0.5 = 1.642857 → 0.20 + 0.642857 × 0.35 = **0.425000**
- t₂+0.5 = 2.642857 → 0.55 + 0.642857 × 0.25 = **0.710714**
- t₃+0.5 = 3.642857 → 0.80 + 0.642857 × 0.12 = **0.877143**
- t₄+0.5 = 4.642857 → 0.92 + 0.642857 × 0.04 = **0.945714**

| k | N_k (numerator integral) | D_k (midpoint denominator) | R_k | f_k |
|---|---|---|---|---|
| +1 | 0.13264750 | 1.16885157 | 0.113485 | (1.168858 × 0.113485 + 0.31 × 0.425000)/1.478858 = (0.13264785 + 0.13175000)/1.478858 = 0.26439785/1.478858 = **0.178785** |
| +2 | 0.57161255 | 2.23546296 | 0.255702 | (2.235481 × 0.255702 + 0.31 × 0.710714)/2.545481 = (0.57161697 + 0.22032134)/2.545481 = 0.79193831/2.545481 = **0.311115** |
| +3 | 1.31863453 | 3.34471090 | 0.394245 | (3.344769 × 0.394245 + 0.31 × 0.877143)/3.654769 = (1.31865846 + 0.27191433)/3.654769 = 1.59057279/3.654769 = **0.435205** |
| +4 | 2.26059969 | 4.49830394 | 0.502545 | (4.498427 × 0.502545 + 0.31 × 0.945714)/4.808427 = (2.26066200 + 0.29317134)/4.808427 = 2.55383334/4.808427 = **0.531116** |

*Worked midpoint example (+1).* h = 1.142857/4 = 0.285714; midpoints s = 0.142857, 0.428571, 0.714286, 1.000000; g^s = 1.00561868, 1.01695093, 1.02841089, 1.04000000; the matching delays u = t₁ − s = 1.000000, 0.714286, 0.428571, 0.142857 give F_D(u) = 0.200000, 0.142857, 0.085714, 0.028571; products 0.20112374 + 0.14527870 + 0.08814951 + 0.02971429 = 0.46426624; × h = **0.13264750**. Denominator: (1.00561868 + 1.01695093 + 1.02841089 + 1.04000000) × h = 4.09098050 × 0.285714 = **1.16885157**, within 0.0000064 of A₁.

Against last run's 0.200 / 0.338 / 0.466 / 0.563, every f_k is **lower**. Two reasons, both mechanical: the windows are one day shorter, and with `g` now above 1 the weight `g^s` is *rising* through the window, so importation mass is back-loaded and has on average less time to mature into a confirmed second generation before the horizon. A re-accelerating epidemic therefore raises `p_imported` (via H_k) while lowering the *conditional* share of it that can show up as detected local transmission inside the same window.

`p_local(i, k) = q_i × f_k × p_imported(i, k)`, using **unrounded** p_imported and unrounded f. Both p_imported and f are non-decreasing in k, so p_local is non-decreasing; and max q·f = 0.45 × 0.531116 = **0.239002 < 1** guarantees p_local ≤ p_imported at every cell, strictly in the unrounded values.

**Worked examples.**
- **Uganda +4:** 0.16983782 × 0.30 × 0.531116 = 0.16983782 × 0.1593348 = **0.02706107 → 0.027**.
- **South Sudan +4:** 0.03750557 × 0.45 × 0.531116 = 0.03750557 × 0.2390022 = **0.00896391 → 0.009**.
- **Rwanda +4:** 0.04690070 × 0.26 × 0.531116 = 0.04690070 × 0.1380902 = **0.00647653 → 0.006**.
- **Angola +1:** 0.00230436 × 0.38 × 0.178785 = 0.00230436 × 0.0679383 = **0.00015656 → 0.001 (floor)**.

| Neighbour | q | +1 | +2 | +3 | +4 |
|---|---|---|---|---|---|
| Uganda | 0.30 | 0.00298421 → **0.003** | 0.00875819 → **0.009** | 0.01722421 → **0.017** | 0.02706107 → **0.027** |
| South Sudan | 0.45 | 0.00094035 → **0.001** | 0.00280469 → **0.003** | 0.00560840 → **0.006** | 0.00896391 → **0.009** |
| Rwanda | 0.26 | 0.00068170 → **0.001** | 0.00203104 → **0.002** | 0.00405684 → **0.004** | 0.00647653 → **0.006** |
| Burundi | 0.42 | 0.00061049 → **0.001** | 0.00182322 → **0.002** | 0.00365046 → **0.004** | 0.00584291 → **0.006** |
| Republic of the Congo | 0.38 | 0.00043265 → **0.001\*** | 0.00129290 → **0.001** | 0.00259057 → **0.003** | 0.00414913 → **0.004** |
| Central African Republic | 0.45 | 0.00041772 → **0.001\*** | 0.00124883 → **0.001** | 0.00250331 → **0.003** | 0.00401123 → **0.004** |
| Tanzania | 0.35 | 0.00023275 → **0.001\*** | 0.00069625 → **0.001** | 0.00139646 → **0.001** | 0.00223889 → **0.002** |
| Zambia | 0.35 | 0.00019956 → **0.001\*** | 0.00059707 → **0.001** | 0.00119773 → **0.001** | 0.00192071 → **0.002** |
| Angola | 0.38 | 0.00015656 → **0.001\*** | 0.00046853 → **0.001\*** | 0.00094020 → **0.001** | 0.00150824 → **0.002** |

`*` = **0.001 reporting floor applied** in place of a 3-dp round to 0.000, per the convention used in earlier runs to avoid degenerate zero probabilities. **Six** `local_transmission` cells needed the floor (RoC, CAR, Tanzania, Zambia, Angola at +1; Angola at +2), against four last week — the shorter windows and lower f vector push more cells under 0.0005. The unrounded values above are strictly ordered throughout and are the basis for every aggregate.

---

## 7. ANY_NEIGHBOUR aggregate

**Stated dependence assumption: approximate independence across neighbours**, `ANY = 1 − ∏_i (1 − p_i)`, computed from **unrounded** per-neighbour values and rounded only at the end. The justification and its direction of error: the nine risks share one dominant driver (DRC's epidemic intensity and its north-eastern geography), so they are in truth **positively correlated** — a regional surge would raise all of them together. Positive correlation makes the true P(≥ 1) *lower* than the independence product, so these aggregates are, if anything, mildly **upper-biased**. I keep independence because the correlation cannot be quantified from in-repo data and because an upper-biased aggregate is the safer error for a spillover-risk product.

**imported_case.** Because every p_i = 1 − exp(−H_k λ_i) shares the same H_k, the product collapses exactly: ∏(1 − p_i) = exp(−H_k · Σλ₉), with Σλ₉ = 0.07625.

- +1: 1.478858 × 0.07625 = 0.11276292; e^−x = 1 − 0.11276292 + 0.00635774 − 0.00023896 + 0.00000674 − 0.00000015 = 0.89336245 → ANY = 0.10663755 → **0.107**
- +2: 2.545481 × 0.07625 = 0.19409293; e^−x = 1 − 0.19409293 + 0.01883603 − 0.00121846 + 0.00005912 − 0.00000230 + 0.00000007 = 0.82358153 → ANY = 0.17641847 → **0.176**
- +3: 3.654769 × 0.07625 = 0.27867613; e^−x = e^−0.25 × e^−0.02867613 = 0.77880078 × 0.97173110 = 0.75678492 → ANY = 0.24321508 → **0.243**
- +4: 4.808427 × 0.07625 = 0.36664256; e^−x = e^−0.35 × e^−0.01664256 = 0.70468809 × 0.98349516 = 0.69305733 → ANY = 0.30694267 → **0.307**

Bounds check against the **reported** per-neighbour values:

| Horizon | max_i p_i | ANY | Σ_i p_i | max ≤ ANY ≤ min(1, Σ) |
|---|---|---|---|---|
| +1 | 0.056 | 0.107 | 0.111 | OK |
| +2 | 0.094 | 0.176 | 0.188 | OK |
| +3 | 0.132 | 0.243 | 0.269 | OK |
| +4 | 0.170 | 0.307 | 0.348 | OK |

**local_transmission** (from unrounded values, via ln ∏(1−p) = −Σp − Σp²/2 − Σp³/3):

- +1: Σp = 0.00665599, Σp²/2 = 0.00000555 → ln ∏ = −0.00666154 → ∏ = 0.99336065 → ANY = 0.00663935 → **0.007**
- +2: Σp = 0.01972072, Σp²/2 = 0.00004815, Σp³/3 = 0.00000022 → ln ∏ = −0.01976909 → ∏ = 0.98042502 → ANY = 0.01957498 → **0.020**
- +3: Σp = 0.03916818, Σp²/2 = 0.00018758, Σp³/3 = 0.00000180 → ln ∏ = −0.03935756 → ∏ = 0.96140689 → ANY = 0.03859311 → **0.039**
- +4: Σp = 0.06217262, Σp²/2 = 0.00046651, Σp³/3 = 0.00000690 → ln ∏ = −0.06264603 → ∏ = 0.93927590 → ANY = 0.06072410 → **0.061**

| Horizon | max_i p_i (reported) | ANY | Σ_i p_i (reported) | max ≤ ANY ≤ min(1, Σ) |
|---|---|---|---|---|
| +1 | 0.003 | 0.007 | 0.011 | OK |
| +2 | 0.009 | 0.020 | 0.021 | OK |
| +3 | 0.017 | 0.039 | 0.040 | OK |
| +4 | 0.027 | 0.061 | 0.062 | OK |

ANY(local) ≤ ANY(imported) at every horizon: 0.007 ≤ 0.107; 0.020 ≤ 0.176; 0.039 ≤ 0.243; 0.061 ≤ 0.307. OK.

---

## 8. Leading indicators to watch

1. **DRC weekly confirmed increment** (`DRC_numerical_data_daily.csv`, clean-endpoint 7-day blocks). Now **472** after 453 and 375, with the 8-day rate at 67.0/day. A week ending ~2026-10-16 **above ~530** would confirm sustained re-acceleration, push `g` toward ≈ 1.10 and the +4 `ANY_NEIGHBOUR` imported figure toward ~0.33; a fall **below ~410** would restore `g` to ≈ 0.98 and pull the +4 aggregate to ~0.28. Still the single most consequential number in the forecast.
2. **Whether the isolation stock stays near ~950.** It jumped from a weekly mean of 822 to 953, including the series record 1 066 on 10-06. If it holds at or above ~950 for a second week, the case rise is real and `g_isolation` stays above 1.1; if it falls back toward ~850, the jump was a one-off catch-up in the suspected-case queue and `g` should return to ≈ 1.00.
3. **Deaths per day** (33.6/day over 10-02 → 10-09, up from 32.6). Deaths are now rising for a second week but far more slowly than cases; a widening gap between the two would suggest the case rise is partly intensified case-finding rather than intensified transmission.
4. **Whether the GitHub mirror resumes past 2026-10-06.** This run's anchor rests on a SitRep parse alone, and two of the four fallback days (10-07, 10-08) had unusable case/death grids. If the mirror stays stalled *and* a further run of SitReps parses as `4 / 2`, the next anchor may have to retreat several days.
5. **`national_suspected_cases_under_investigation`** — frozen at **13 393 (2026-08-04)** for 67 days, again listed as missing in the 2026-10-10 fallback. Its resumption remains the last clean test of whether the confirmed curve is detection-limited.
6. **Uganda's `dashboard_as_of_date` advancing past 2026-07-28.** Stuck for eleven runs while `dashboard_updated_relative` slid 7 → … → **77** days. λ_Uganda = 0.0387 rests directly on how much credit the unverified 10.57 weeks deserve (§5.2). A refresh showing cumulative confirmed still 20 would cut λ_Uganda toward ~0.030 and the +4 Uganda figure toward ~0.13; a refresh showing any new case resolves the highest-probability cell in the table as an event.
7. **Uganda's `total_persons_tested` resuming its rise with cumulative confirmed still 20** (unchanged at 3 525 for eight runs). Each further increment is a dated negative observation justifying a tighter Uganda hazard.
8. **A new `data/processed/<country>/` folder** — the operational signal that a never-affected neighbour has become affected, and the resolution mechanism for those eight `imported_case` events.
9. **Publication of DRC subnational (provincial / health-zone) case counts.** Still the single highest-value missing input: it would convert §5.3's ordering from structural prior to evidence, and would let me assess "proximity of active transmission to each border" directly instead of by proxy.
10. **Any refresh of `README_bdbv2026_mobility_data.md` or the underlying mirror** (manifest `checked_at` still 2026-07-27). A change in the *provinces* covered would immediately re-rank §5.3.

---

## 9. Key uncertainties

1. **`g` crossed 1 this week and that moves every cell.** The eight case cuts span 0.920–1.122 and the eight death cuts 0.922–1.156; the split remains systematic (cuts spanning three weeks or more below 1, one- and two-week cuts above 1). The blend 1.039 is driven partly by the isolation column's +14 %/week. At g = 0.99 (last week's value) the +4 `ANY_NEIGHBOUR` imported figure would be ~0.28; at g = 1.10 it would be ~0.33. The whole 0.28–0.33 band is defensible on the current data.
2. **λ_Uganda is the least well-determined single number and it dominates the aggregate.** The two defensible null-based estimators bracket ~0.030–0.089/week after the intensity adjustment; I chose 0.0387 via a 65 % credit to the unverified exposure (**SP**). At the bracket ends, Uganda's +4 imported probability would be ~0.13 or ~0.35 and the +4 `ANY_NEIGHBOUR` imported figure ~0.27 or ~0.45. Everything hinges on how much a 77-day-stale dashboard is worth as evidence of absence.
3. **The anchor is primary-SitRep-only and the parser is unreliable.** The mirror stalled at 2026-10-06; 10-07 and 10-08 produced `4 / 2` case/death values that had to be suppressed; the same pathology was overridden by the mirror on 10-01, 10-04, 10-05 and 10-06. 10-09 and 10-10 parsed cleanly and are monotone, so I accept them, but a single further bad parse would have left this run without a usable anchor.
4. **The `github_parser_conflicts` log has been rebuilt and no longer records the 2026-09-23 … 09-30 reconciliations** that last week's file documented (§1.1). The underlying series values are unchanged, so no number here is affected, but the metadata is no longer a complete audit trail of past conflict resolutions.
5. **There is still no subnational DRC case series.** The mobility corpus tells me which provinces the response is *analysing* (Ituri, Nord-Kivu, Haut-Uele, western Tshopo), not where cases are today. If transmission has shifted west (Kinshasa / Kongo Central) or north, RoC, Angola and CAR are materially under-forecast and Rwanda/South Sudan/Uganda over-forecast.
6. **The mobility layers are stale relative to the anchor** (manifest `checked_at` 2026-07-27; PoE table `retrieved_on` 2026-05-18; IDP series ends 2025-12-22; cohort follow-up ends 2026-06-08). They encode connectivity *structure*, which changes slowly, not current transmission.
7. **The PoE table measures only the Uganda border.** Using it to rank Rwanda, South Sudan and Burundi combines its province attribution (evidence) with unmeasured assumptions about crossing volumes elsewhere (**SP**).
8. **Detection is part of the event.** `imported_case` requires official confirmation. Weak-surveillance neighbours (South Sudan, CAR) have *higher* importation hazard but *lower and slower* detection; strong-surveillance neighbours (Rwanda, Uganda) the reverse. Both are folded into a single λ, conflating two distinct processes.
9. **q = 0.333 rests on one country and 15 importations**, all before 2026-06-21. The per-importation onward-transmission probability could plausibly lie anywhere in 0.15–0.55.
10. **F_D behind the f vector is entirely a structural prior**, as are the 0.5/0.3/0.2 column weights behind `g`, the 0.31 in-flight term, the ×0.81 shade, and the 65 % exposure credit for Uganda. Together these move H₄ by roughly ±10 % and f₄ by roughly ±0.15.
11. **Independence for ANY_NEIGHBOUR is false** (shared driver); the aggregates are mildly upper-biased (§7).
12. **No WHO regional risk assessment, IHR/PoE policy document or vaccination record is in this repository.** The only *evidence* proxies for PoE intensity and preparedness are Uganda's screening/testing/alert counters and the Imperial PoE volumes; all further preparedness differentiation is **SP**, and WHO's stated overall regional risk level could not be used at all.
13. **The weekly case series has swung 591 → 501 → 375 → 453 → 472 within five weeks.** These probabilities are an order of magnitude, not a fine calibration.
14. **The exposure denominator assumes all 9 neighbours were at risk from 2026-05-14**, which over-credits distant neighbours (Angola, Zambia) with event-free exposure and pulls the base rate down slightly.
15. **Six `local_transmission` cells sit at the 0.001 floor**; the unrounded table in §6 is the substantive output for those cells.

---

## 10. Self-check

- **80 data rows + header:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 `ANY_NEIGHBOUR` rows. **8 rows per neighbour, 8 aggregate rows.** OK
- Header matches the specification exactly: `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. OK
- All probabilities ∈ [0, 1], reported to 3 dp, none 0.000 or 1.000 (range 0.001–0.307). OK
- Non-decreasing +1 → +4 for all 18 neighbour × event series and both aggregate series, verified cell by cell. OK
- `local_transmission ≤ imported_case` at all 9 × 4 = 36 neighbour/horizon pairs; strict in the unrounded values everywhere, since max q·f = 0.239002 < 1. Tightest reported margins are Angola +1 (0.001 vs 0.002), Angola +2 (0.001 vs 0.004) and Zambia +1 (0.001 vs 0.003). OK
- `max_i p_i ≤ ANY ≤ min(1, Σ_i p_i)` for both events at all four horizons (§7 tables), checked against reported values. OK
- `ANY(local) ≤ ANY(imported)` at every horizon. OK
- `source_countries` = `DRC` on every row; `anchor_date` = 2026-10-10 on every row; `days_from_anchor` = 8/15/22/29 matching +1/+2/+3/+4 (horizon_dates 2026-10-18 / 10-25 / 11-01 / 11-08 — the first four Sundays strictly after `forecast_date` 2026-10-13). OK
- **DRC never appears as a `neighbour_country`.** All nine DRC land neighbours appear, including Uganda; Kenya does not. OK
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/README_bdbv2026_mobility_data.md`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. No remembered or external outbreak figures used. All non-traceable judgments labelled **SP**. OK
- All arithmetic done by hand and shown; no script was written or run to compute any forecast value or intermediate quantity. OK
- Source-agreement check: the GitHub per-column mirror (`latest_date` 2026-10-06) agrees exactly with the combined CSV on all four live columns at 2026-10-06 (8 728 / 4 205 / 2 269 / 1 066). The anchor date 2026-10-10 is carried by `insp_fallback` **and** `insp_gap_fallbacks`, which agree (8 978 / 4 336 / 2 356 / 945) and match the CSV. The disagreements at 2026-10-07 and 2026-10-08 (parser `4 / 2`) are recorded in §1.1 and those two dates are excluded from every calculation. OK
- No `forecasts/spread/2026-10-13.csv` existed before this run, so no `_v2` suffix was needed. OK
- Safety boundary observed: only population-level surveillance counts, epidemiological summaries and aggregate mobility statistics were used; no laboratory, clinical, sample-handling or other protocol-level content was read, restated, transformed or inferred. OK
