# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-07-28

One shared frame, five reconciled deliverables. All figures below are derived by hand from the
in-repo files listed in §1; no outside or remembered numbers are used as data. Where a judgement
cannot be traced to a repo file (e.g. relative neighbour preparedness) it is explicitly flagged as
a **structural prior**.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases/deaths, recovered, suspected, suspected-in-isolation, suspected-under-investigation, 2026-05-14 → **2026-07-25** (67 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps, latest = **SitRep n°72, 2026-07-25**; confirms latest_value cases 3200, deaths 1405, recovered 571, suspected-under-investigation 12010; suspected-deaths column stale since 2026-07-11 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-21** (59 rows) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshot @2026-07-21: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, persons tested 2482, travellers screened 5465, inbound 2105 / outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of 2026-07-21, "Updated 7 days ago" → Uganda feed is ~7 days stale at forecast_date |
| `data/processed/outdated_INSP_reports.csv` | Evidence that INSP SitReps are **revised/superseded** (3 supersessions logged, incl. one on 2026-07-28) → retrospective restatement is a documented feature of this series |
| `README.md` | Repo scope (numbers-only, no bash/internet) |

Prior companion `reasoning/<date>_all-forecast.md`: **none exists** in this repo, so this pass has no
prior forecast to update from (confirmed by glob of `reasoning/**/*`).

Basis for all case/death forecasts: **reported CONFIRMED** cases and deaths (DRC:
`national_cumulative_confirmed_*`; Uganda: `cumulative_confirmed_cases` / `cumulative_deaths`).
Suspected counts are used only as ascertainment/backlog signals, never added to the forecast target.

Authority ordering applied: INSP (DRC national MoH institute) and Uganda MoH dashboard are the only
sources; there are no aggregator series to conflict with. Where a Sunday is missing from the INSP
series I interpolate between the two adjacent INSP days and say so.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-07-28** (run context; Tuesday — 2026-01-01 is a Thursday, day-of-year 209, (209−1) mod 7 = 5 → Tue).
- Affected countries (active or contained-but-not-closed chain): **DRC, Uganda**. Uganda's chain is
  contained (0 active contacts, 0 admissions, all 20 cases resolved) but the outbreak is not closed
  (last case 2026-06-21 → 42-day clock not yet run out), so it stays in the affected set.
- `anchor_date` = **2026-07-25** for both countries (single shared value, as required).
  - DRC anchor: **3200 confirmed cases, 1405 confirmed deaths** (INSP SitRep n°72, 2026-07-25).
  - Uganda anchor: **20 confirmed cases, 2 deaths**. Uganda's own feed is current only to 2026-07-21;
    it is carried forward to 2026-07-25 unchanged. Justification from the data: 30 consecutive days
    of `new_confirmed_cases = 0` (2026-06-21 → 2026-07-21), `active_contacts_under_follow_up = 0`,
    `current_admissions = 0`, and 18 recoveries + 2 deaths = 20 = all cases resolved. The residual
    risk that this carry-forward is wrong is priced into the Uganda `unreported_this_week` (§7) and
    the Uganda `hi90` bands (§3).
- Week-ending day: **Sunday** — verified against the data. The INSP series' Sundays are
  2026-05-17, 05-24, 05-31, 06-07, 06-14, 06-21, (06-28 missing), 07-05, 07-12, 07-19, (07-26 not
  yet reported); 2026-07-26 is day-of-year 207 → (207−1) mod 7 = 3 → Thursday+3 = **Sunday**.
- Horizons (next four Sunday week-endings on/after 2026-07-28), with `days_from_anchor` from
  2026-07-25:

| horizon | horizon_date | days_from_anchor | interval length |
|---|---|---|---|
| +0 | 2026-07-25 (= anchor) | 0 | — |
| +1 | 2026-08-02 | 8 | 8 days (07-26 → 08-02) |
| +2 | 2026-08-09 | 15 | 7 days |
| +3 | 2026-08-16 | 22 | 7 days |
| +4 | 2026-08-23 | 29 | 7 days |

  Note the **+1 increment spans 8 days**, not 7, because the anchor is a Saturday. This is why
  `new(+1)` ≈ `new(+2)` in the numbers CSV despite the underlying weekly rate still rising.
- `current_week_ending` (late-reporting cohort) = **2026-07-26** — the most recent reporting week
  (Mon 2026-07-20 → Sun 2026-07-26). It is observed for only 6 of 7 days in the DRC feed
  (through 07-25) and 2 of 7 days in the Uganda feed (through 07-21).
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries:
  **Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania,
  Zambia, Angola, Kenya** — plus the `ANY_NEIGHBOUR` aggregate.
- No BDBV-specific vaccine or therapeutic efficacy is assumed in-window (nothing in the repo data
  indicates any), so no pharmaceutical-driven decline is built into any median.

---

## 3. Deliverable 1 — Numbers

### 3.1 DRC: weekly-new series reconstructed from the daily cumulative

Sunday-to-Sunday differences of `national_cumulative_confirmed_cases` (interpolating the missing
2026-06-28 as the mean of 06-27 = 1274 and 06-29 = 1333 → 1304; deaths mean of 360 and 399 → 380):

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths |
|---|---|---|---|---|
| 2026-05-17 | 13 | 13 | 4 | 4 |
| 2026-05-24 | 105 | 92 | 10 | 6 |
| 2026-05-31 | 321 | 216 | 48 | 38 |
| 2026-06-07 | 550 | 229 | 101 | 53 |
| 2026-06-14 | 808 | 258 | 192 | 91 |
| 2026-06-21 | 1048 | 240 | 267 | 75 |
| 2026-06-28 | 1304* | 256 | 380* | 113 |
| 2026-07-05 | 1624 | 320 | 521 | 141 |
| 2026-07-12 | 1963 | 339 | 719 | 198 |
| 2026-07-19 | 2423 | 460 | 967 | 248 |
| 2026-07-26 | (3200 @07-25) | 777 in 6 d (raw) | (1405 @07-25) | 438 in 6 d (raw) |

\* interpolated.

**Growth (cases).**
- 7-week: 460/216 = 2.130 → 2.130^(1/7) = exp(0.7561/7) = exp(0.1080) = **1.114/week (+11.4%)**;
  doubling time = ln2/0.1080 = 6.42 weeks ≈ 45 d.
- 4-week: 460/240 = 1.917 → 1.917^(1/4) = exp(0.6510/4) = **1.177/week (+17.7%)**; doubling 4.26 wk ≈ 30 d.
- 3-week: 460/256 = 1.797 → 1.797^(1/3) = exp(0.5862/3) = **1.216/week (+21.6%)**; doubling 3.55 wk ≈ 25 d.
- **Growth is accelerating**, from ~11%/wk over the whole series to ~22%/wk over the last three weeks.
- Rt proxy: with a ~2-week EVD generation interval, R ≈ (weekly growth)² = 1.177² = **1.39** (range
  1.24 at 11.4%/wk to 1.48 at 21.6%/wk). Firmly > 1.

**Reporting-artifact separation.** Daily increments over the last stretch:
cases 07-18 +77, 07-19 +79, 07-20 +50, 07-21 +63, **07-22 +369**, 07-23 +68, 07-24 +102, 07-25 +125.
Deaths: +37, +37, +32, +34, **+236**, +40, +45, +51.
The 2026-07-22 step (+369 cases / +236 deaths in one day, ratio 236/369 = 0.64) is ~5× any adjacent
day and carries an implausibly high per-batch CFR → it is a **retrospective reclassification /
backlog reconciliation**, not a one-day epidemic surge. `outdated_INSP_reports.csv` independently
documents that INSP SitReps get superseded, supporting this read. Similar smaller steps occur at
05-28 (125→210, +85) and 06-13 (+93 over 2 d).

Underlying (batch-excluded) current rate:
- Mean of the 7 non-batch days 07-18…07-25 = (77+79+50+63+68+102+125)/7 = 564/7 = **80.6/day**.
- Last three days 07-23/24/25 = (68+102+125)/3 = **98.3/day** (still rising).
- 13-day average including the batch = (3200−1963)/13 = 1237/13 = **95.2/day**; projected forward
  6.5 d at 15%/wk (0.0201/day): 95.2 × exp(0.131) = 108/day.
Anchor daily rate adopted: **r0 = 95/day → W0 = 665 cases/week** for the week ending 2026-07-26.

**Capacity / ceiling signals (used to justify mild deceleration, not a turn).**
- `national_suspected_cases_in_isolation` is essentially flat since 2026-07-06: 680, 750, 764, 780,
  763, 753, 736, 753, 737, 725, 722, 724, 734, 737, 738, 722, 766, 755, 773 — while weekly confirmed
  cases roughly doubled (320 → ~665). Isolation capacity is saturated at ~720–780.
- `national_suspected_cases_under_investigation` 8382 (07-13) → 12010 (07-25) = **+43% in 12 days**
  (+302/day); confirmed cases over the same span 2011 → 3200 = +59%. The investigation backlog is
  growing almost as fast as confirmation → detection/lab throughput is a binding constraint.
Both push reported counts toward a slower rise than true incidence, without evidence of a real peak.

**Central path.** Weekly growth tapered 1.14 → 1.12 → 1.09 → 1.07 (deceleration from the observed
~1.18–1.22 to reflect response scale-up and reporting/lab saturation; no pharmaceutical effect
assumed). 7-day-equivalent weekly new cases: 665×1.14 = 758; ×1.12 = 849; ×1.09 = 925; ×1.07 = 990.
+1 is scaled ×8/7 (8-day span): 758 × 8/7 = 866.
Rounded medians (smoothed): **new cases 870, 860, 930, 1000**; cumulative
3200+870 = **4070**, +860 = **4930**, +930 = **5860**, +1000 = **6860**.

Sanity band on the endpoint: a constant-22%/wk continuation gives ≈ 6940–7400 cumulative at +4;
naive extrapolation of the current *cumulative* doubling time (3200/1963 over 13 d → 18.4 d) would
give 3200 × 2^(29/18.4) = 9500 — that scenario is placed at the **hi90** of cum(+4) = 9400.

**Deaths.** Weekly new deaths (batch-excluded daily rate): 07-23/24/25 = (40+45+51)/3 = **45/day →
D0 = 315/week**. Death growth has run ahead of case growth (248/198 = 1.25; 300/248 ≈ 1.21;
4-week 300/113 = 2.65 → 1.28/wk) because the reported CFR is still rising; it is tapered toward the
case growth: 1.16 → 1.13 → 1.10 → 1.08.
315×1.16 = 365 (×8/7 = 418 → **420**); ×1.13 = 413 → **415**; ×1.10 = 454 → **455**; ×1.08 = 491 → **490**.
Cumulative: 1405+420 = **1825**, +415 = **2240**, +455 = **2695**, +490 = **3185**.

**CFR coherence (data-estimated).**
- Reported cumulative confirmed CFR at anchor: 1405/3200 = **43.9%** (was 39.9% @07-19, 36.6% @07-12,
  32.1% @07-05, 25.5% @06-21 → rising).
- Same-week marginal deaths/cases: 198/339 = 0.58 (w 07-12), 248/460 = 0.54 (w 07-19), ≈0.50 (w 07-26 clean).
- 7-day-lagged: 1405/2344 = 0.60, 967/1963 = 0.49, 719/1624 = 0.44.
- Outcome-based (resolved only): 1405/(1405+571) = **71.1%** — inflated because recoveries lag.
- Forecast marginal CFR: 420/870 = 0.483; 415/860 = 0.483; 455/930 = 0.489; 490/1000 = 0.490 →
  **inside the observed 0.48–0.58 same-week band**, at its lower edge to reflect gradually broadening
  case-finding.
- Forecast cumulative CFR path: 44.8% → 45.4% → 46.0% → 46.4% — a gentle continuation of the
  observed rise, and the tail corners stay in band (hi90 4355/9400 = 46.3%; lo90 2385/5180 = 46.0%).

**Intervals.** Banded on the cumulative *increment* (so cumulative ≥ anchor by construction), 50% at
roughly ±15% (+1) widening to −20%/+25% (+4) of the increment, 90% at −32%/+50% (+1) widening to
−46%/+70% (+4), **skewed upward** to carry (a) further acceleration and (b) another 07-22-style
reconciliation batch. Death bands are relatively tighter at +1 (many of those deaths are already
among currently-confirmed cases) and widen similarly thereafter.

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29, 06-02/04/05), one further case 2026-06-21, then
**30 consecutive zero days**. Snapshot: imported 15, local 5 (so onward transmission did occur, but
the chain is closed: 0 active contacts, 821/831 contacts completed 21-day follow-up = 98.8%,
0 admissions, 18 recovered + 2 deaths = 20). Uganda CFR = 2/20 = **10%**.

Weekly hazard of a *new* reported case, from the data: 5 consecutive zero weeks after the burst,
against a rising DRC force of infection (DRC weekly incidence went 240 → ~665, ×2.8, since the last
Uganda case). Adopted hazard **0.13, 0.14, 0.15, 0.16 per week** (0.15 for the 8-day +1 window),
i.e. cumulative hazard H = 0.15, 0.29, 0.44, 0.60 → P(no new case by +k) = exp(−H) =
**0.861, 0.748, 0.644, 0.549**. Detected introductions cluster (index + household), modelled as
cluster size {1:0.50, 2:0.25, 3:0.15, 4:0.10}, mean 1.85.

Resulting quantiles: median new = 0 at every horizon; 75th percentile of cumulative new = 0, 1, 1, 2
→ cum-case hi50 = 20, 21, 21, 22; 95th percentile computed as
P(≤0)=0.549, P(≤1)=0.714, P(≤2)=0.821, P(≤3)=0.895, P(≤4)=0.952 at +4 → 4 new, lifted to 7 to admit
a small probability that an undetected chain ignites → cum-case hi90 = 22, 23, 25, **27**.
Weekly-new hi90 = 2, 2, 3, 3 (upper bounds deliberately **not** collapsed to zero).

Deaths: a death can only arise from a new case (all current cases resolved). P(death | new case)
≈ 0.10–0.30 (Uganda's own 2/20, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.45 × 0.25 ≈ 0.11. Median 0 at all horizons; hi90 = 1 new / cum 3, held at
1/3 for +1 as well because the Uganda feed is 7 days stale and a 07-22…07-28 event would not yet be
visible.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change at the end of +k versus now (endpoint, not extreme).

**DRC — current regime read:** exponential growth, +17.7%/wk (4-week) accelerating to +21.6%/wk
(3-week), Rt proxy ≈ 1.4, doubling time 25–30 days on weekly incidence. Nothing in the series shows
a turn: every 3-week window since 05-31 has positive growth. Against that: isolation saturation and
lab backlog (§3.1) make a *reported*-count plateau plausible without a real turn, and a response
that is 72 SitReps deep can plausibly bend transmission on a 3–4 week timescale.

At +1 (8 days) the outcome is largely pre-determined — infections that will be reported by 08-02 have
mostly already occurred (EVD incubation ~8–10 d plus confirmation delay) — so `continued_trend` is
high; probability mass shifts into `plateau`/`peak_decline` as the horizon lengthens.
`reacceleration` is held at a steady ~0.10–0.11 because the recent trend is *already* accelerating,
so a further step up (new geographic extension, another reconciliation batch on top of real growth)
is a live but not dominant possibility.

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.74 | 0.10 | 0.13 | 0.03 | 0.26 |
| +2 | 0.64 | 0.11 | 0.18 | 0.07 | 0.36 |
| +3 | 0.56 | 0.11 | 0.21 | 0.12 | 0.44 |
| +4 | 0.50 | 0.11 | 0.23 | 0.16 | 0.50 |

DRC deaths lag cases by ~1 week and the death series' growth is *later* to bend, so every
death-side `any_substantial_change` is set strictly below the case-side value at the same horizon
(0.20 < 0.26; 0.30 < 0.36; 0.38 < 0.44; 0.45 < 0.50).

**Uganda — current regime read:** zero reported incidence for 5 weeks with a verified-closed chain.
`continued_trend` = containment holds (still zero). `reacceleration` = net upward move off zero
(re-importation or a resurfacing chain) — this is the dominant alternative and it grows with the
horizon as the hazard accumulates. `plateau` is reserved for "a case or two appears and incidence
settles at a very low non-zero level" (a regime shift off zero with near-zero net change).
`peak_decline` is near-vacuous prospectively for a country already at zero → 0.01–0.04.
Case-side `any_substantial_change` = 0.13, 0.24, 0.32, 0.42, deliberately aligned with the numbers
model's P(≥1 new case by +k) = 0.139, 0.252, 0.356, 0.451 (slightly below it, because a single
imported-and-isolated case is a borderline "substantial change in dynamics").
Uganda death-side any = 0.06, 0.11, 0.15, 0.20 — all ≤ the case-side value, and consistent with
P(≥1 new death) ≈ P(≥1 case) × 0.25.

These series are point-in-time, not cumulative, so they are not required to be monotone; here they
happen to rise with horizon because the classification compares the *endpoint* of +k with now.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realized precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` — cross-border
   spread from DRC has already happened, repeatedly, and produced 5 `local_cases`. So
   P(onward | importation) is demonstrably not small once importation happens.
2. *Base rate (in-repo):* across ~11 weeks in which DRC reached 3200 confirmed cases, **exactly one**
   country outside DRC recorded a case (Uganda), and all of those importations were in the first
   ~3 weeks. Zero of the nine current neighbours has recorded a case. That is a strong empirical
   brake on per-neighbour probabilities.
3. *Rising force of infection (in-repo):* DRC weekly incidence is up ~2.8× since Uganda's last case
   and is forecast to rise further (§3.1), so forward hazard exceeds the backward-looking average.
4. *Corridor geography:* inferred from (1) — the DRC epicentre must sit on a corridor with strong
   movement to Uganda. The repo has **no sub-national DRC data**, so the resulting rank ordering of
   neighbours by corridor proximity is **flagged as a structural prior**, as is relative
   control/preparedness (Rwanda and Kenya rated high-capacity; South Sudan and CAR low-capacity).
5. *Interruption of Uganda importations:* 5465 travellers screened, 604 alerts (594 verified) →
   active border/alert control is in place and appears to have worked, which is why per-neighbour
   4-week importation probabilities are kept below 0.10.

**Construction.** A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the cumulative forecast DRC incidence in each window (from §3.1:
870, 1730, 2660, 3660 → fractions **0.238, 0.473, 0.727, 1.000**).

| neighbour | rationale (structural prior where noted) | imported +4 |
|---|---|---|
| Rwanda | direct eastern-DRC border, densest formal cross-border traffic; strong response capacity partly offsets | 0.090 |
| South Sudan | borders NE DRC and N Uganda, weak surveillance, high informal movement | 0.080 |
| Burundi | South Kivu border, dense movement | 0.060 |
| Kenya | no DRC land border; exposure via Uganda corridor + regional transit hub; strong detection | 0.045 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.040 |
| Central African Rep. | northern DRC border, remote, weak capacity | 0.030 |
| Rep. of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.030 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.025 |
| Angola | south-western DRC border, farthest | 0.020 |

`ANY_NEIGHBOUR` = 1 − ∏(1−p_i), computed exactly:
+4: 0.980×0.940×0.970×0.955×0.970×0.910×0.920×0.960×0.975 = 0.6486 → **0.351**
(+3 → 0.269, +2 → 0.182, +1 → 0.096).
Bounds hold: max_i p = 0.090 ≤ 0.351 ≤ Σ_i p = 0.420 (and at +1: 0.021 ≤ 0.096 ≤ 0.100).

`local_transmission` = imported × f, where f combines P(onward | imported) with the ~1–2 week lag for
a second generation: f_max = 0.45 (South Sudan, CAR), 0.35 (Burundi, Tanzania), 0.32 (Rep. Congo),
0.30 (Zambia, Angola), 0.25 (Rwanda, Kenya) — a **structural-prior** capacity ranking — scaled by
(0.45, 0.68, 0.86, 1.00) across +1…+4. ANY_NEIGHBOUR local = 0.015, 0.045, 0.086, **0.134**
(computed by the same product formula; bounds at +4: 0.036 ≤ 0.134 ≤ 0.143).
`local ≤ imported` and non-decreasing hold for every neighbour at every horizon.

---

## 6. Deliverable 4 — Underreporting (nowcast at 2026-07-25)

**Signal 1 — observed-vs-expected CFR.** Reported confirmed CFR = 1405/3200 = 43.9%; on the resolved
cohort 1405/(1405+571) = 71.1%; marginal same-week ≈ 0.50–0.58. The only in-repo counterfactual for a
*well-ascertained, early-treated* BDBV cohort is Uganda: 2/20 = **10%** (18/20 recovered, all cases
detected via screening/contact tracing, 2482 tests for 20 cases = 124 tests per confirmed case).
The DRC-vs-Uganda CFR gap (≈0.50 vs 0.10) cannot plausibly be all care quality; a large part must be
selective confirmation of severe/fatal presentations in DRC.

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) is direct evidence of a standing pool of deaths that were
*not* confirmed when they occurred. `national_cumulative_suspected_deaths` was still being reported
through 2026-07-11 (91) and has since stopped being populated (metadata lists it as the one missing
column in every recent SitRep fallback) — the suspected-death channel is itself no longer visible.

**Signal 3 — testing / lab backlog.** `national_suspected_cases_under_investigation` 8382 → 12010 in
12 days (+43%, +302/day) versus 3200 cumulative confirmations in 72 days (44/day). Even at a modest
positivity, a 12010 backlog implies a large unconfirmed reservoir.

**Signal 4 — care-seeking / isolation access.** `national_suspected_cases_in_isolation` pinned at
720–780 since 2026-07-06 while weekly confirmed cases doubled → an increasing share of cases is
necessarily managed (and dying) outside isolation, hence unswabbed.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Triangulation.** DRC cases: reporting_rate median **0.500** (50% band 0.420–0.600, 90% band
0.320–0.720) → factor 2.00 (1.39–3.13). DRC deaths are better ascertained than cases (fatal cases are
conspicuous, post-mortem swabbing exists, and Signal 2 shows they are eventually retro-confirmed):
reporting_rate median **0.650** (0.560–0.740; 0.440–0.850) → factor 1.54.
Implied true CFR = 0.439 × (0.500/0.650) = **0.338** — i.e. the reported 43.9% overstates the true
CFR by ~1.30×, and a true CFR of ~34% for BDBV with saturated care sits sensibly between Uganda's
well-managed 10% and the reported confirmed-cohort 50–70%. This is the quantitative link between
this deliverable and the CFR path in §3.1.

**Uganda.** I read the instruction "Uganda ≤ DRC" as **Uganda's underreporting ≤ DRC's underreporting**
(equivalently Uganda reporting_rate ≥ DRC reporting_rate). This is the only reading consistent with
the data: 0 active contacts, 98.8% contact follow-up completion, 98.3% alert verification, 124 tests
per confirmed case, 20/20 outcomes resolved, and a documented traveller-screening system (5465
screened) versus DRC's saturated isolation capacity and 12010-deep investigation backlog. The
opposite reading (Uganda reporting_rate ≤ DRC's) would contradict every in-repo ascertainment metric.
Uganda cases reporting_rate median **0.850** (0.780–0.910; 0.650–0.960) → factor 1.18; Uganda deaths
**0.920** (0.870–0.960; 0.760–0.980) → factor 1.09. The residual Uganda undercount reflects the
possibility of an unrecognised community chain outside the traced network, not of missed contacts.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r etc.), `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo50_f = 1/hi50_r etc.). No reporting_rate reaches 1.000.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-07-26)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ the §6 `underreporting_rate` for the same country/metric.

**DRC right-truncation magnitude.** The cohort week is 2026-07-20 → 07-26; the INSP series ends
2026-07-25, so **1 of 7 days (14%) is structurally missing**, plus lab/validation turnaround on the
6 observed days. Delay shape is **lumpy, not smooth**: the 07-22 event (+369 cases, +236 deaths in a
day) and the three logged SitRep supersessions in `outdated_INSP_reports.csv` show catch-up arrives
in batches, mostly within ~1–2 weeks, with a thin tail.

Arithmetic for DRC cases: clean reported-so-far for the cohort week ≈ 6 days × ~85/day ≈ 510;
eventual reported for the week ≈ 510 + one missing day (~95) + lab catch-up (~95) ≈ 700; with a
steady-state reported share of 0.48 of truth (§6), the week's true cases ≈ 700/0.48 ≈ 1458. Hence
reported-now / true ≈ 510/1458 = 0.35 → `unreported_this_week` ≈ 0.65, and permanent residual
≈ 1 − 700/1458 = 0.52. Adopted: `unreported_this_week` = **0.680**, `still_unreported_+4` = **0.520**,
total recoverable = **0.160**, split 55%/25%/12%/8% across +1…+4 →
0.088, 0.040, 0.019, 0.013 (sum 0.160 exactly).
Recursion: 0.680 − 0.088 = 0.592 → −0.040 = 0.552 → −0.019 = 0.533 → −0.013 = **0.520** ✔.

DRC deaths: better ascertained overall (§6: 0.350 permanent) but with a *longer and lumpier*
notification path (post-mortem swab → lab → validation), evidenced by the +236 single-day death
batch. Recoverable = 0.200 (larger than for cases), split 45/27/16/12% → 0.090, 0.054, 0.032, 0.024;
`unreported_this_week` = **0.570**; residual 0.570 − 0.200 = **0.370** ✔ (≥ 0.350).

**Uganda.** The dominant truncation here is *reporting cadence*, not ascertainment: the dashboard is
as-of 2026-07-21 and "Updated 7 days ago", so only 2 of 7 cohort-week days are observed and a case
occurring 07-22…07-26 would not yet appear anywhere in the feed. So Uganda has a **high recoverable
fraction and a low permanent fraction** — the mirror image of DRC.
Cases: `unreported_this_week` = **0.750**, recoverable 0.570 split 70/18/8/4% →
0.399, 0.103, 0.046, 0.022 → residual **0.180** (≥ §6's 0.150) ✔.
Deaths: `unreported_this_week` = **0.700**, recoverable 0.600 split 74/16/6/4% →
0.444, 0.096, 0.036, 0.024 → residual **0.100** (≥ §6's 0.080) ✔.
Uganda fractions are conditional on the cohort week containing any true case; the *expected count*
is ~0 (§3.2), which is why the numbers CSV keeps Uganda medians at 20/2.

All `still_unreported_fraction` series are non-increasing at **every** quantile (median, lo50, hi50,
lo90, hi90). Non-median quantiles are marginal (per-quantity) rather than path-coherent; the
identity `unreported_this_week = Σ late_report_+k + still_unreported_+4` is enforced **exactly at the
median** for all four country×metric combinations, and the recursion is exact at the median.

---

## 8. Cross-deliverable reconciliation (what was actually changed)

1. **Numbers ↔ turning points.** First draft of §4 had DRC `continued_trend` at 0.70/0.60/0.52/0.45
   against a numbers path that still grows at every horizon. Because the numbers medians grow
   monotonically (weekly new 758 → 849 → 925 → 990 on a 7-day basis) with only *decelerating* growth,
   `continued_trend` was raised to 0.74/0.64/0.56/0.50 and `peak_decline` capped at 0.16 by +4.
   Conversely, the medians were tapered (1.14 → 1.07 weekly growth rather than a flat 1.18) precisely
   because §4 assigns 0.23 + 0.16 = 0.39 combined plateau+peak_decline mass by +4 — the median is the
   probability-weighted blend, not the pure continuation.
2. **Numbers ↔ turning points (Uganda).** Uganda's `any_substantial_change` (0.13/0.24/0.32/0.42) was
   set from the *same* hazard model that produces the numbers CSV's Uganda quantiles
   (P(≥1 new case by +k) = 0.139/0.252/0.356/0.451). They are two views of one parameter.
3. **Numbers ↔ underreporting.** DRC's wide case reporting-rate band (0.32–0.72, factor 1.39–3.13)
   is why the DRC cumulative-case 90% band at +4 is wide and upward-skewed (5180–9400 around 6860).
   The forecast marginal CFR (0.483–0.490) is deliberately just below the observed same-week
   0.50–0.58 because §6 says cases are under-ascertained ~2× while deaths are under-ascertained
   ~1.5× — as case-finding broadens, the *reported* CFR must drift up more slowly than the
   0.54 → 0.58 of recent weeks. Uganda's much higher reporting rate is why its bands are narrow
   (cum cases 20–27 at +4).
4. **Late-reporting ↔ underreporting.** `still_unreported_+4` is pinned just above the §6
   `underreporting_rate` for each of the four country×metric pairs (0.520 vs 0.500; 0.370 vs 0.350;
   0.180 vs 0.150; 0.100 vs 0.080) — same order of magnitude, and ≥ as required, with the small excess
   representing cases in the newest cohort that will never be swabbed at all. The recoverable
   portions (0.160, 0.200, 0.570, 0.600) are **not** counted again in §6.
5. **Late-reporting ↔ numbers.** DRC `unreported_this_week` = 0.68 for cases is large, so
   (a) near-term bands were widened upward rather than symmetrically — cum-case hi90 at +1 is 4500
   (+300 over the median) versus lo90 3775 (−295), and the skew grows with horizon; and (b) the
   apparent dip in raw daily counts on 07-20/07-21 (+50, +63) was **not** read as a slowdown — it is
   followed by +68/+102/+125, and the anchor rate was set from the last three days (98/day) blended
   with the 13-day average (95/day), not from the dip.
6. **Spillover ↔ the rest.** Spillover uses the identical affected set (DRC; Uganda), identical
   anchor date, and the *same* forecast DRC incidence path from §3.1 (870/1730/2660/3660) as the
   hazard weights that set +1…+3 from +4 — so if the numbers rise, so do the importation
   probabilities, automatically. DRC's `reacceleration` mass (0.10–0.11, §4) and rising median are why
   the +4 `ANY_NEIGHBOUR` importation probability (0.351) sits well above the backward-looking base
   rate of zero neighbour importations in 11 weeks. Uganda's contained state is why Uganda is a
   *source* in `source_countries` but contributes little onward hazard: Kenya's and Tanzania's
   probabilities are driven mainly by the DRC corridor, not by Uganda.
7. **Anchor harmonisation.** Uganda's feed ends 2026-07-21 but the shared frame requires one
   `anchor_date`. Rather than carry two anchors, Uganda's 20/2 was carried forward to 2026-07-25
   (justified by 30 zero-days and 0 active contacts) and the resulting nowcast uncertainty was
   pushed into Uganda's `unreported_this_week` (0.750 cases / 0.700 deaths) and its `hi90` bands,
   so no information is lost.

---

## 9. Self-check

- **Interval ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90`: verified row-by-row in all of
  `numbers` (32 rows), `underreporting` (12 rows), `future_underreporting` (36 rows).
- **Numbers**: 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 rows + header.
  DRC cumulative = anchor + running sum of weekly-new: 3200+870 = 4070; +860 = 4930; +930 = 5860;
  +1000 = 6860 ✔. Deaths 1405+420 = 1825; +415 = 2240; +455 = 2695; +490 = 3185 ✔. Uganda
  20 + 0+0+0+0 = 20 ✔, 2 + 0 = 2 ✔. Every cumulative ≥ anchor at every quantile ✔.
  All values non-negative integers ✔. Marginal CFR 0.483–0.490 within the observed 0.48–0.58 band ✔.
  Zero-median rows keep non-zero hi90 (Uganda new cases 2/2/3/3; new deaths 1) ✔.
- **Turning points**: 40 rows per country (2 metrics × 4 horizons × 5 events) = 80 rows.
  Regimes sum to 1 at every country×metric×horizon: e.g. DRC cases +4: 0.50+0.11+0.23+0.16 = 1.00;
  DRC deaths +2: 0.70+0.09+0.15+0.06 = 1.00; Uganda cases +3: 0.68+0.19+0.10+0.03 = 1.00; Uganda
  deaths +1: 0.94+0.04+0.01+0.01 = 1.00 ✔. `any_substantial_change` = sum of the three change
  regimes and `continued_trend + any = 1` at all 16 country×metric×horizon cells ✔.
  Death `any` ≤ case `any` at every horizon (DRC 0.20/0.30/0.38/0.45 vs 0.26/0.36/0.44/0.50;
  Uganda 0.06/0.11/0.15/0.20 vs 0.13/0.24/0.32/0.42) ✔. All probabilities interior (0.01–0.94) ✔.
- **Spillover**: 8 rows per neighbour × 9 + 8 `ANY_NEIGHBOUR` = 80 rows. Non-decreasing across
  +1…+4 for both events and all 10 entities ✔. `local_transmission ≤ imported_case` everywhere ✔.
  ANY bounds satisfied at all four horizons for both events (checked above) ✔. No 0.000 or 1.000 ✔.
- **Underreporting**: 6 rows per country (2 metrics × 3 quantities) = 12 rows.
  Transforms coherent: 0.500 = 1 − 0.500, 2.00 = 1/0.500; 0.350 = 1 − 0.650, 1.54 = 1/0.650;
  0.150 = 1 − 0.850, 1.18 = 1/0.850; 0.080 = 1 − 0.920, 1.09 = 1/0.920; and quantile-wise
  (e.g. DRC cases hi90 factor 3.13 = 1/0.320 = 1/lo90 reporting_rate) ✔.
  Uganda underreporting ≤ DRC underreporting for both metrics (0.150 < 0.500; 0.080 < 0.350) ✔.
  No `reporting_rate` = 1.000 (max 0.980) ✔. Rates at 3 dp, factors at 2 dp ✔.
- **Late reporting**: 18 rows per country (2 metrics × [1 + 4 + 4]) = 36 rows.
  Identity at the median for all four pairs: 0.088+0.040+0.019+0.013+0.520 = 0.680 ✔;
  0.090+0.054+0.032+0.024+0.370 = 0.570 ✔; 0.399+0.103+0.046+0.022+0.180 = 0.750 ✔;
  0.444+0.096+0.036+0.024+0.100 = 0.700 ✔. Recursion exact at the median for all 16
  still_unreported cells ✔. `still_unreported` non-increasing at all five quantiles for all four
  pairs ✔. All fractions in [0,1] ✔, 3 dp ✔.
- **Headers** match the five specified schemas exactly; shared-frame columns
  (`forecast_date` = 2026-07-28, `anchor_date` = 2026-07-25, `days_from_anchor` ∈ {8,15,22,29},
  `horizon_date`/`horizon_week_ending` ∈ {2026-08-02, 08-09, 08-16, 08-23}) are byte-identical
  across every CSV that carries them; `current_week_ending` = 2026-07-26 throughout deliverable 5 ✔.
- **Traceability**: every quantitative input is one of — INSP daily cumulative confirmed
  cases/deaths/recovered/suspected/isolation/under-investigation (DRC csv + metadata), the Uganda
  case series, the Uganda dashboard snapshot fields, or the SitRep supersession log. The only
  non-data inputs are the flagged structural priors in §5 (neighbour corridor ranking and relative
  response capacity) and the delay-share splits in §7.
