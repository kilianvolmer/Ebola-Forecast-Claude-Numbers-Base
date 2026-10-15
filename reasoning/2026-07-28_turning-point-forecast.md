# Turning-point / regime-change forecast — 2026 Bundibugyo Ebola outbreak (DRC + Uganda)

**forecast_date:** 2026-07-28 (Tuesday; from run context — no clock available)
**Output CSV:** `forecasts/turning_points/2026-07-28.csv` (80 rows + header = 40 rows/country)
**Prior companion:** none. `reasoning/` did not exist before this run (`Glob reasoning/**/*` → no files), so this is a cold start with no prior forecast to update.

---

## 1. Sources actually read (in-repo only, no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected-in-isolation / suspected-under-investigation, daily, 2026-05-14 → **2026-07-25** (67 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INRB-UMIE/BDBV2026-Data GitHub mirror of INSP (Institut National de Santé Publique, RDC) SitReps; latest_date 2026-07-25, latest confirmed cases 3200, confirmed deaths 1405, recovered 571, suspected 340, in isolation 773, under investigation 12010; INSP SitRep n°72 of 25-07-2026 used as fallback; gap-fallback values for 2026-07-24 (3075 / 1354), 2026-07-21 (2536 / 1033), 2026-07-14 (2073 / 796), 2026-07-12 (1963 / 719) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new + cumulative confirmed cases, 2026-05-15 → **2026-07-21** (59 rows) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda dashboard snapshot 2026-07-21: cases 20, deaths 2, recoveries 18, current_admissions 0, active_contacts_under_follow_up 0, contacts_completed_21_day_follow_up 821, contacts_listed_all_time 831, imported_cases 15, local_cases 5, alerts_verified 594, total_alerts 604, total_persons_tested 2482, travellers_screened 5465, inbound 2105, outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | dashboard_as_of_date 2026-07-21, dashboard_as_of_text "**Tuesday, 21 July 2026**", case_series 2026-05-15 → 2026-07-21, latest cumulative cases 20, tested 2482, "Updated 7 days ago" |
| `data/processed/outdated_INSP_reports.csv` | Evidence of INSP SitRep **supersession/revision** (3 reports superseded, most recently 2026-07-28T00:26Z for the 2026-05-19 report) — direct in-repo evidence that this series gets retrospectively revised |
| `README.md` | Repo scope (numbers-only, no bash/internet) |

**Source authority / reconciliation.** All DRC figures come from one authoritative chain (INSP SitReps → INRB mirror), and the four gap-fallback values embedded in the metadata JSON (2026-07-24: 3075/1354; 2026-07-21: 2536/1033; 2026-07-14: 2073/796; 2026-07-12: 1963/719) match the daily CSV exactly on those dates — no source disagreement to reconcile. Uganda has one source (national dashboard). I did **not** mix the two countries' series or mix daily with any weekly aggregation.

**Calendar / week-ending verification.** The Uganda metadata states 2026-07-21 = Tuesday. Therefore 2026-07-26 and 2026-08-02 are Sundays, and forecast_date 2026-07-28 is a Tuesday (consistent with the run context). The first Sunday week-ending **on/after** 2026-07-28 is **2026-08-02** (2026-07-26 falls before forecast_date and is excluded). Horizons: +1 = 2026-08-02, +2 = 2026-08-09, +3 = 2026-08-16, +4 = 2026-08-23. Note the in-repo series themselves end on a Saturday (DRC, 07-25) and a Tuesday (Uganda, 07-21), i.e. neither file independently proves a Sunday reporting week-ending; I use the WHO/epi-week Sunday convention specified for this outbreak and record `days_from_anchor` per country so the lead time is explicit.

---

## 2. Countries included / excluded

**Included — DRC.** Active, large, growing transmission. Anchor 2026-07-25: 3200 cumulative confirmed cases, 1405 confirmed deaths.

**Included — Uganda.** 20 cumulative confirmed cases (anchor 2026-07-21), of which `local_cases` = 5, i.e. documented onward in-country transmission — so this is *not* a single imported/recovered case and is not excludable on those grounds. Zero new confirmed cases for 30 consecutive days (2026-06-22 → 2026-07-21), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and 18 recoveries + 2 deaths = 20 cases all resolved. This is a **contained-but-not-formally-closed** chain, which per the framing still counts; the salient regime change for Uganda is therefore `reacceleration`, not plateau/peak.

**Excluded.** No other country appears anywhere in `data/processed/`. No single-imported-case country is present in the repo to exclude; had one been, it would have been dropped and noted here. (Note: Uganda's 15 `imported_cases` are importations *into* an included country, not a reason to exclude Uganda, since 5 local cases followed.)

---

## 3. DRC — dynamics read, with arithmetic

All values are differences of the cumulative columns in `DRC_numerical_data_daily.csv`. Because the columns are cumulative, the missing calendar dates (2026-06-12, 06-26, 06-28, 07-16) do not lose counts as long as the window endpoints exist — they do, for every window below.

### 3.1 Weekly new confirmed cases (windows anchored on 2026-07-25)

| Window | Arithmetic | New confirmed cases |
|---|---|---|
| W−6 07–13 Jun | 782 − 515 | 267 |
| W−5 14–20 Jun | 1003 − 782 | 221 |
| W−4 21–27 Jun | 1274 − 1003 | 271 |
| W−3 28 Jun–04 Jul | 1561 − 1274 | 287 |
| W−2 05–11 Jul | 1926 − 1561 | 365 |
| W−1 12–18 Jul | 2344 − 1926 | 418 |
| **W0 19–25 Jul** | 3200 − 2344 | **856** |

Week-over-week ratios: 221/267 = **0.83**; 271/221 = **1.23**; 287/271 = **1.06**; 365/287 = **1.27**; 418/365 = **1.15**; 856/418 = **2.05**.

### 3.2 The 2026-07-22 reporting artifact (critical)

Daily increments inside W0 (cases): 07-19 **+79** (2423−2344), 07-20 **+50**, 07-21 **+63**, 07-22 **+369** (2905−2536), 07-23 **+68**, 07-24 **+102**, 07-25 **+125**. Sum = 79+50+63+369+68+102+125 = 856 ✓.
Deaths inside W0: 07-19 **+37**, 07-20 **+32**, 07-21 **+34**, 07-22 **+236** (1269−1033), 07-23 **+40**, 07-24 **+45**, 07-25 **+51**. Sum = 475 ✓.

A single day contributing +369 cases (43% of the week) and +236 deaths (50% of the week), against neighbouring days of 50–125 cases and 32–51 deaths, is a **backlog dump / retrospective reconciliation**, not a one-day transmission event. `data/processed/outdated_INSP_reports.csv` independently documents that INSP SitReps get superseded and revised, supporting this read.

De-artifacted W0: median of the six non-07-22 daily case increments (50, 63, 68, 79, 102, 125) = (68+79)/2 = **73.5**, so W0_adj(cases) = 856 − 369 + 74 = **561**; W0_adj/W−1 = 561/418 = **1.34**.
Median of the six non-07-22 daily death increments (32, 34, 37, 40, 45, 51) = (37+40)/2 = **38.5**, so W0_adj(deaths) = 475 − 236 + 39 = **278**; 278/228 = **1.22**.

### 3.3 Growth rate, doubling time, Rt proxy — cases

- 1-week, de-artifacted: r = ln(1.342)/7 = 0.2942/7 = **0.0420 /day** → Td = ln2/r = 0.693/0.0420 = **16.5 d**; Rt ≈ ratio^(14/7) = 1.342² = **1.80**
- 4-week, de-artifacted (W−4 → W0_adj): r = ln(561/271)/28 = ln(2.070)/28 = 0.7276/28 = **0.0260 /day** → Td = **26.7 d**; Rt ≈ exp(0.0260×14) = exp(0.364) = **1.44**
- 30-day cumulative (1203 on 06-25 → 3200 on 07-25): r = ln(2.660)/30 = 0.9783/30 = **0.0326 /day** → Td = **21.3 d**; Rt ≈ exp(0.456) = **1.58**
- Raw last week (not de-artifacted, for contrast): r = ln(2.048)/7 = **0.102 /day**, Td 6.8 d, Rt 4.19 — this is the artifact talking, and I do **not** use it.

**Read: still clearly growing, and mildly accelerating.** Rt proxy ≈ **1.4–1.8**, doubling ≈ **17–27 days**. Even ignoring 07-22 entirely, the last three days (07-23..07-25: 68+102+125 = 295 over 3 d = **98/day**) run above the three days before the dump (79+50+63 = 192 over 3 d = **64/day**), ratio 98/64 = **1.53** — some of this is probably continued post-dump catch-up, but not obviously all of it. There is **no deceleration signal anywhere in the case series.**

### 3.4 Growth rate, doubling time — deaths

| Window | Arithmetic | New confirmed deaths |
|---|---|---|
| W−6 07–13 Jun | 181 − 91 | 90 |
| W−5 14–20 Jun | 254 − 181 | 73 |
| W−4 21–27 Jun | 360 − 254 | 106 |
| W−3 28 Jun–04 Jul | 506 − 360 | 146 |
| W−2 05–11 Jul | 702 − 506 | 196 |
| W−1 12–18 Jul | 930 − 702 | 228 |
| **W0 19–25 Jul** | 1405 − 930 | **475** (adj. **278**) |

Ratios: 73/90 = **0.81**; 106/73 = **1.45**; 146/106 = **1.38**; 196/146 = **1.34**; 228/196 = **1.16**; raw 475/228 = **2.08**, de-artifacted 278/228 = **1.22**.

- 1-week de-artifacted: r = ln(1.219)/7 = 0.1980/7 = **0.0283 /day** → Td = **24.5 d**
- 4-week de-artifacted (106 → 278): r = ln(2.623)/28 = 0.9640/28 = **0.0344 /day** → Td = **20.1 d**; Rt-equivalent exp(0.482) = **1.62**
- 30-day cumulative, de-artifacted (321 on 06-25 → ~1208 on 07-25 after removing ~197 of the 07-22 excess): r = ln(3.763)/30 = 1.3252/30 = **0.0442 /day** → Td = **15.7 d**

**Read: deaths growing at least as fast as cases, with the heaviest artifact load.** Apparent CFR among confirmed is rising monotonically — 321/1203 = **26.7%** (06-25) → 702/1926 = **36.4%** (07-11) → 1033/2536 = **40.7%** (07-21) → 1405/3200 = **43.9%** (07-25). A rising apparent CFR of this shape is the signature of **death backfill** (deaths being matched to already-counted cases) layered on genuine high BDBV lethality, rather than of a change in transmission. Deaths also structurally lag cases by ~1–3 weeks, so the death curve at +1/+2 mostly reflects case incidence already banked in W−2/W−1.

### 3.5 Confounder assessment — DRC

1. **Backlog dump (07-22).** Documented above. Two-sided consequence: (a) the week ending 08-02 will very likely print *below* raw W0 = 856 purely because 07-22 will not repeat, which a naive comparison would read as a **plateau or peak that is not real**; (b) a further reconciliation inside any horizon week would print as **apparent reacceleration** that is also not real. This is the single largest source of spurious regime signal and it is why `plateau` at +1 (0.16) is higher than a pure-transmission read would justify, and why `reacceleration` keeps a floor of ~0.13–0.15 at every horizon.
2. **Surveillance / testing scale-up.** `national_suspected_cases_under_investigation` 8382 (07-13) → 12010 (07-25): ratio 12010/8382 = 1.433, r = ln(1.433)/12 = 0.3597/12 = **0.0300 /day**. De-artifacted confirmed cases over the same 12 days (2011 → ~2905): ratio 1.445, r = ln(1.445)/12 = 0.3679/12 = **0.0307 /day**. These are **nearly identical**, so a meaningful share of measured case growth may be ascertainment expansion rather than pure transmission growth — the true r could be lower than 0.026–0.042. It also means the reported curve is partly a function of investigation capacity, which can bend (up or down) for programmatic reasons alone.
3. **Isolation capacity as a possible ceiling.** `national_suspected_cases_in_isolation` 737 (07-14) → 773 (07-25) = **+4.9% in 11 days**, i.e. essentially flat while investigations grew 43%. If isolation/lab throughput is saturating, confirmations can flatten mechanically — an **artifactual plateau** rather than a transmission plateau. This raises `plateau` and is a reason plateau dominates `peak_decline` at every horizon.
4. **Right-truncation.** The anchor 2026-07-25 is 3 days before forecast_date; the last 1–2 days of any INSP snapshot are typically incomplete, so the final +125 may still grow. This biases *toward* under-reading current growth.
5. **Unresolved-case overhang.** 3200 − 1405 − 571 = **1224** confirmed cases neither dead nor recovered (recovered share 571/3200 = **17.8%**). This large overhang guarantees continued death accrual for weeks regardless of what cases do — a strong argument for `continued_trend` on deaths at short horizons.
6. **Mislabelled column.** `national_cumulative_suspected_cases` is not monotone (246 → 1077 → 349 → 220 → ... → 340), so despite its name it is a periodic, not cumulative, count. I therefore did **not** compute a test-positivity trend from it; the investigation-volume growth in (2) is my positivity/effort proxy instead.

### 3.6 Balance of forces — DRC

**Toward a downward turn (plateau / peak_decline):** the epidemic is already very large (3200 confirmed), so susceptible depletion and behaviour change in the initially affected health zones start to matter; investigation volume up 43% in 12 days implies a rapidly scaling response; flat isolation numbers could cap confirmations; historically filovirus outbreaks do turn once case-finding and isolation catch up.

**Against a downward turn (continued_trend):** Rt proxy has stayed above 1 for six consecutive weeks with the four most recent WoW ratios all ≥1.06 and trending *up* (1.06, 1.27, 1.15, 1.34) — no inflection has begun; 4 weeks is short relative to the observed 17–27-day doubling time; the outbreak is seeding across an international border (Uganda's 15 imported cases), indicating geographic expansion rather than containment; and — a qualitative judgement, not an in-repo number, flagged as such — **Bundibugyo virus has no licensed vaccine or licensed therapeutic** (Ervebo and the licensed mAbs are Zaire-specific), so the sharp response-driven inflections seen in recent EBOV outbreaks are not available here, materially lowering the chance of a fast peak-then-decline.

**Toward reacceleration:** the last-3-day rate (98/day) exceeds the pre-dump rate (64/day); investigation volume still climbing steeply; possible extension into new health zones or a denser urban setting; plus the artifact channel in (1).

Net: `continued_trend` should remain the modal regime throughout, decaying from 0.66 (+1) to 0.50 (+4) as more time allows either a genuine inflection or a genuine acceleration. Within `any_substantial_change`, **plateau ≫ peak_decline** at every horizon (an epidemic at r ≈ +0.03/day reaches a level-off before it reaches sustained decline), and `peak_decline` only becomes non-trivial at +3/+4 (0.08, 0.12). `reacceleration` is held near-flat (0.15 → 0.13) — the upward-artifact and geographic-spread channels do not strengthen much with lead time, and by +4 the mass is better spent on plateau.

**Deaths** get systematically *lower* regime-change probability than cases at the same horizon (0.30/0.34/0.39/0.44 vs 0.34/0.40/0.45/0.50), which respects both the required ordering and the mechanism: the 1224-case unresolved overhang plus the 1–3-week case-to-death lag pin the death curve to already-banked case incidence, so any case-side turn at +1/+2 cannot yet show up in deaths. `peak_decline` on deaths is correspondingly pushed later and smaller (0.02 → 0.08).

---

## 4. Uganda — dynamics read, with arithmetic

### 4.1 Cases

From `numerical_data_uganda_cases.csv`: cumulative 20 from 2026-06-21 onward; `new_confirmed_cases` = 0 on every date from **2026-06-22 through 2026-07-21** inclusive = **30 consecutive zero days**. Weekly new cases: week ending 06-21 = 20 − 19 = **1**; 06-22–06-28 = **0**; 06-29–07-05 = **0**; 07-06–07-12 = **0**; 07-13–07-19 = **0**; 07-20–07-21 (partial) = **0**.

Growth rate: r is not estimable from zeros; the halving time is effectively immediate (incidence went 1 → 0). With a ~14-day generation time, 30 zero days ≈ 30/14 = **2.1 generation intervals** with no descendant of the 2026-06-21 case, which is consistent with an **in-country Rt ≈ 0** and an interrupted chain (30 days also exceeds the maximum ~21-day incubation period).

Corroborating snapshot indicators (2026-07-21): `active_contacts_under_follow_up` = **0**; `contacts_completed_21_day_follow_up` 821 / `contacts_listed_all_time` 831 = **98.8%** cleared; `current_admissions` = **0**; `alerts_verified` 594 / `total_alerts` 604 = **98.3%** worked; recoveries 18 + deaths 2 = 20 = all cases resolved. **Read: declining/quiescent — the chain is contained.**

Timing note: 2026-06-21 + 42 days = **2026-08-02**, so the formal 42-day end-of-outbreak clock could plausibly expire around the +1 horizon (later in practice, since the clock runs from the last case's second negative test or safe burial, not from confirmation). A formal end-of-outbreak declaration is **not** a curve-shape change — it is `continued_trend` under this taxonomy, and I have scored it that way.

### 4.2 Deaths

`cumulative_deaths` = **2** at 2026-07-21, against 20 cases (CFR 2/20 = 10%) and 18 recoveries, i.e. no unresolved cases left that could generate a further death. The death series is therefore flat at 2 with **no pipeline**: a new Uganda death requires a new case first, then a further ~1–3 weeks. **Read: flat/quiescent, structurally lagging cases.**

### 4.3 Confounders — Uganda

- **Single-source, low-frequency dashboard.** The metadata says "Updated 7 days ago" with as-of 2026-07-21 — the anchor is already 7 days stale at forecast_date, so `days_from_anchor` runs 12–33 days, longer than DRC's 8–29. A newly detected case could already exist unpublished.
- **Trailing zeros are not proof of absence.** `total_persons_tested` = 2482 cumulative is modest; with contact follow-up wound down to 0 active contacts, sensitivity to a low-level missed chain is now lower than it was in June. This argues against pushing `reacceleration` to a floor.
- **Importation pressure is rising, not falling.** 15 of 20 Uganda cases were imported (local:imported = 5:15 = 0.33), and `travellers_screened` = 5465 (inbound 2105 / outbound 1714) shows substantial cross-border movement — while the DRC source epidemic is doubling every ~17–27 days. Importation hazard therefore *grows* through the horizon window even though Uganda's own Rt is ~0.
- **Definitional care.** For a series sitting at exactly zero, `plateau` ("levelled off relative to now") is nearly degenerate with `continued_trend`. I reserve `plateau` for a distinct, real state: sporadic low-level non-zero incidence (an isolated importation or two) that establishes a flat non-zero floor without sustained growth — hence small but non-zero (0.04–0.06 cases). `peak_decline` is close to impossible below zero — a small cluster that rises and is stamped out within the window nets to `plateau` under the stated rule — so it is held at a 0.01–0.02 floor rather than 0.00.

### 4.4 Balance of forces — Uganda

Downward/quiescent forces dominate the *in-country* picture (0 active contacts, 0 admissions, all 20 cases resolved, 30 zero days ≈ 2.1 generations, 98.8% contact follow-up completed), so `continued_trend` is strongly modal and rightly high: 0.89 → 0.82. The only meaningful change channel is `reacceleration`, and it is almost entirely **exogenous** — re-importation from an accelerating DRC epidemic across a busy border — which is why it grows with lead time (0.06 → 0.10) while remaining modest: importation of a case is more likely than *renewed sustained transmission*, and only the latter qualifies as `reacceleration`. Deaths are held strictly and substantially below cases (0.05/0.07/0.09/0.10 vs 0.11/0.14/0.16/0.18) because with zero unresolved cases a death change requires a new infection *plus* the 1–3-week lag, which largely exceeds the +1/+2 leads.

---

## 5. Leading indicators to watch (would move this forecast most)

1. **DRC daily case increments for 07-26 → 08-01.** If they settle at 60–80/day, the last-3-day 98/day was post-dump catch-up and `plateau` should rise; if they hold ≥100/day, `continued_trend`/`reacceleration` firm up. Any single day > ~250 is another dump, not a turn.
2. **`national_suspected_cases_under_investigation` vs confirmed growth.** If investigations keep growing at ~0.030/day while confirmations decelerate below that, the deceleration is real (not effort-driven). If they decelerate together, it is ascertainment.
3. **`national_suspected_cases_in_isolation`** (stuck at ~737→773). A break upward means capacity expanded and any apparent plateau was artifactual; continued flatness with rising investigations means confirmations are capacity-capped.
4. **Apparent CFR among confirmed (43.9% and rising).** If it stops climbing, death backfill has been cleared and the death series becomes interpretable as transmission again; further climbing means more backfill in the pipe.
5. **Recovered share (571/3200 = 17.8%) and the 1224 unresolved.** A rising recovered share would signal improving care and would precede any death-curve inflection.
6. **Uganda: any non-zero `new_confirmed_cases`, plus `active_contacts_under_follow_up` moving off 0.** One new case ⇒ shift mass from `continued_trend` to `plateau`; a second-generation local case ⇒ shift decisively to `reacceleration`. Dashboard staleness ("Updated 7 days ago") is itself worth monitoring.

## 6. Key uncertainties

- **Artifact vs. truth in the 07-22 dump.** My de-artefacting (median-imputing 07-22) is a judgement; if the 369/236 were genuinely concentrated incidence, the true Rt proxy is nearer 4 and `reacceleration` is underweighted. If instead the dump also front-loaded cases that would otherwise have been reported in late July, the coming weeks will print low and I will have underweighted `plateau` at +1.
- **How much of measured growth is ascertainment.** Confirmed-case r (0.031/day) ≈ investigation-volume r (0.030/day) makes these nearly inseparable in this dataset; no denominator-clean positivity series exists in the repo (the suspected-cases column is mislabelled/non-monotone).
- **No in-repo qualitative narrative.** There are no situation-report texts, no WHO weekly bulletins, no geographic/health-zone breakdown and no epidemic-curve-by-onset-date in `data/processed/` — so I cannot distinguish growth-by-new-geography from intensification in existing zones, and I cannot correct reporting-date counts to onset dates. Onset-date curves typically turn 1–2 weeks before reporting-date curves, so a real inflection could be underway and invisible here.
- **Uganda's 42-day clock.** If a formal end-of-outbreak declaration lands inside the window, Uganda may drop out of scope for future runs; that is an administrative change, not a regime change, and is deliberately scored as `continued_trend`.
- **Right-truncation** at both anchors (DRC 3 days stale, Uganda 7 days stale) means the current-state read against which "change" is judged is itself provisional.

## 7. Self-check

- `continued_trend + any_substantial_change = 1` at all 16 (country × metric × horizon) cells: DRC cases 0.66+0.34, 0.60+0.40, 0.55+0.45, 0.50+0.50; DRC deaths 0.70+0.30, 0.66+0.34, 0.61+0.39, 0.56+0.44; Uganda cases 0.89+0.11, 0.86+0.14, 0.84+0.16, 0.82+0.18; Uganda deaths 0.95+0.05, 0.93+0.07, 0.91+0.09, 0.90+0.10. **All = 1.00 ✓**
- `any_substantial_change = plateau + peak_decline + reacceleration`: DRC cases 0.16+0.03+0.15=0.34, 0.20+0.05+0.15=0.40, 0.23+0.08+0.14=0.45, 0.25+0.12+0.13=0.50 ✓; DRC deaths 0.15+0.02+0.13=0.30, 0.18+0.03+0.13=0.34, 0.21+0.05+0.13=0.39, 0.24+0.08+0.12=0.44 ✓; Uganda cases 0.04+0.01+0.06=0.11, 0.05+0.01+0.08=0.14, 0.05+0.02+0.09=0.16, 0.06+0.02+0.10=0.18 ✓; Uganda deaths 0.02+0.01+0.02=0.05, 0.02+0.01+0.04=0.07, 0.03+0.01+0.05=0.09, 0.03+0.01+0.06=0.10 ✓
- Deaths regime-change ≤ cases regime-change at each horizon: DRC 0.30≤0.34, 0.34≤0.40, 0.39≤0.45, 0.44≤0.50 ✓; Uganda 0.05≤0.11, 0.07≤0.14, 0.09≤0.16, 0.10≤0.18 ✓
- All probabilities in [0,1]; no 0.00 and no 1.00 anywhere ✓
- Each horizon scored as the **net endpoint state vs. the anchor trajectory**; no monotonicity imposed — DRC `reacceleration` deliberately *declines* 0.15→0.13 across +1→+4 while `plateau` rises ✓
- Row count: 2 metrics × 5 events × 4 horizons = 40 per country × 2 countries = 80 data rows + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability` ✓
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/numerical_data_uganda_cases.csv`, `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json`, or `data/processed/outdated_INSP_reports.csv`. The only non-numerical outside input is the qualitative point that Bundibugyo virus lacks a licensed vaccine/therapeutic, explicitly flagged as a judgement in §3.6 ✓
