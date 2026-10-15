# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-07-28 (run context; no clock available)
**Type:** present-state nowcast of the *permanent* undercount (cases/deaths never captured), keyed to `anchor_date`.
Explicitly **not** a +1..+4-week forecast of counts, and **not** late-reporting backfill (material that will
eventually appear in the reported series). Where a signal mixes the two, I say so and only carry the
never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-07-28.csv` (12 rows = 2 countries x 2 metrics x 3 quantities)

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative confirmed cases/deaths/recovered, suspected cases, suspected deaths, suspected in isolation, suspected under investigation, 2026-05-14 -> 2026-07-25 (67 rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (DRC MoH) sitreps via `INRB-UMIE/BDBV2026-Data`; `latest_date` 2026-07-25, `latest_value` 3200 cases / 1405 deaths / 571 recovered / 340 suspected / 773 in isolation / 12010 under investigation; suspected-deaths series stops at 2026-07-11 (value 91); per-date sitrep fallbacks for 07-24 (n.72/71), 07-21 (n.68), 07-14 (n.61), 07-12 (n.59) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshot as of 2026-07-21: 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 2482 persons tested, 5465 travellers screened, 2105 inbound / 1714 outbound travellers |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases 2026-05-15 -> 2026-07-21; last new case 2026-06-21 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-21, `dashboard_updated_relative` "Updated 7 days ago", series start/end, latest cumulative cases 20, total tested 2482 |
| `data/processed/outdated_INSP_reports.csv` | Sitrep supersession log (three superseded PDFs) — evidence the DRC series is actively revised/harmonised |
| `.claude/agents/ebola-drc-underreporting-estimator.md` | Task spec only. **Note: it contains no numeric benchmark.** |

**Source-agreement check (authority rule).** The only two in-repo DRC sources are the combined CSV and the
sitrep-scraped values embedded in the metadata; both are INSP (national MoH) and they agree exactly on every
matching date, e.g. 2026-07-21 = 2536/1033/506/306/738/10765 and 2026-07-24 = 3075/1354/556/274/755/11100.
No aggregator-vs-MoH conflict to reconcile. Uganda has a single MoH-dashboard source.

**Benchmark availability.** There is **no external expected-BDBV-CFR band anywhere in this repository**, so
none is used. The only CFR benchmark I apply is derived *inside the repo* — Uganda's fully-resolved cohort
CFR (Section 4.1) — and it is treated as highly uncertain (n = 20).

**Prior.** No `reasoning/` directory existed before this run, so there is no prior companion estimate. This is
a cold start.

---

## 2. Countries in / out

**Included — DRC.** Active, fast-growing transmission: 8 confirmed cases on 2026-05-14 -> 3200 on 2026-07-25.

**Included — Uganda.** 20 confirmed cases, of which **5 locally acquired** (`local_cases` = 5) alongside 15
imported. Locally-acquired cases mean this is *not* a single-imported / medevac-only situation, so Uganda is
in scope per the exclusion rule. Caveat carried into the intervals: Uganda's own transmission looks
**contained or ended** at the anchor — 0 new confirmed cases for the 30 days from 2026-06-21 to 2026-07-21,
`active_contacts_under_follow_up` = 0, `current_admissions` = 0, and all 20 outcomes resolved (2 + 18 = 20).

**Excluded.** None. The repo contains data for no third country, so there is no imported/medevac-only
jurisdiction to drop. (Uganda's 15 imported cases are *within* an included country, not a separate excluded
one.)

**Anchors.** Per-country, carried in the `anchor_date` column of each row:
- **DRC: 2026-07-25** — latest INSP sitrep values (n.72, `insp_fallback.date` = 2026-07-25): **3200 confirmed
  cases, 1405 confirmed deaths** (3 days before `forecast_date`).
- **Uganda: 2026-07-21** — `dashboard_as_of_date`: **20 confirmed cases, 2 deaths** (7 days stale per
  `dashboard_updated_relative`; staleness widens Uganda's intervals, Section 4.4).

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities at the anchor (2026-07-25)

- Confirmed cases C = 3200; confirmed deaths D = 1405; recovered R = 571.
- Crude CFR = 1405 / 3200 = **0.4391** (43.91%).
- Resolved outcomes = D + R = 1405 + 571 = **1976**; unresolved confirmed = 3200 − 1405 − 571 = **1224**.
- Resolved-outcome CFR = 1405 / 1976 = **0.7110** (71.10%).

**Cohort (lag-matched) CFR.** Resolved 1976 sits between cumulative cases on 2026-07-11 (1926) and 2026-07-12
(1963) and below 2026-07-13 (2011) -> mean report-to-resolution lag ~ **12–14 days**. Matching the 1976
resolved outcomes to the case cohort reported by 07-12 (1963):

> **CFR_obs(cohort) = 1405 / 1963 = 0.7157 (71.57%)**

Consistency check on the unresolved pool: at ~120 new confirmed cases/day and a 13-day resolution lag,
expected unresolved ~ 120 x 13 = 1560, vs 1224 observed — same order, so the series is internally coherent
and 1224 is a lag artefact, not evidence of lost cases.

Censoring-inflation factor (crude -> cohort) = 0.7157 / 0.4391 = **1.630**. Used in Section 3.5 to keep the
corrected-total arithmetic consistent.

### 3.1 Signal A — retrospective harmonisation event of 2026-07-22 (direction: reported < true; measured floor)

Daily increments around the jump:

| date | new cases | new deaths | new recovered |
|---|---|---|---|
| 07-18 | +77 | +37 | +54 |
| 07-19 | +79 | +37 | +3 |
| 07-20 | +50 | +32 | +13 |
| 07-21 | +63 | +34 | +24 |
| **07-22** | **+369** | **+236** | **+13** |
| 07-23 | +68 | +40 | +21 |
| 07-24 | +102 | +45 | +16 |
| 07-25 | +125 | +51 | +15 |

Baseline from the 7 flanking days: cases (77+79+50+63+68+102+125) / 7 = 564 / 7 = **80.6/day**;
deaths (37+37+32+34+40+45+51) / 7 = 276 / 7 = **39.4/day**.

- Excess cases on 07-22 = 369 − 81 = **~288**
- Excess deaths on 07-22 = 236 − 39 = **~197**
- As a share of the anchor totals: 288 / 3200 = **9.0%** of cases; 197 / 1405 = **14.0%** of deaths.
- As a share of the pre-event totals: 288 / 2536 = **11.4%**; 197 / 1033 = **19.1%**.
- CFR *inside* the retrospective batch = 197 / 288 = **0.684**, vs 0.4391 crude overall -> the batch was
  **1.56x more death-heavy** than the running series. Recovered rose only +13 that day, so this was not a
  general data migration: it was a retrospective sweep of fatal/community material (or an inclusion of
  previously-excluded probable deaths).

Interpretation: one week before the anchor, the published national count was demonstrably missing >= 11% of
cases and >= 19% of deaths that the system already held somewhere. That is a hard **floor** on the gap, it
was **death-weighted**, and it was corrected reactively rather than continuously — so a similar
not-yet-swept stock almost certainly exists at the anchor. Part of such a stock is late-reporting (will
backfill) and part is never captured; only the latter belongs in this nowcast, which is why I do not simply
carry 11%/19% into the medians but use them to rule out high reporting rates.

### 3.2 Signal B — unclassified suspected deaths (direction: reported < true; deaths only)

The suspected-deaths series stops on 2026-07-11 at 91 (metadata `latest_date` 2026-07-11, `latest_value` 91);
confirmed deaths that day were 702.

> 91 / 702 = **0.1296** — a standing stock of unclassified suspected deaths equal to ~13.0% of confirmed deaths.

This stock is persistent, not transient, across the reported window (share of same-day confirmed deaths):
06-11 64/139 = 46.0%; 06-20 30/254 = 11.8%; 06-25 77/321 = 24.0%; 06-30 90/438 = 20.5%; 07-05 23/521 = 4.4%;
07-11 91/702 = 13.0%. Mean of those six ~ 20%. Deaths in this pool that are buried before a valid swab can
never enter the *confirmed* total — the reported metric is confirmed-only, so probable Ebola deaths are
structurally excluded. If roughly half of a ~13–20% standing pool is truly Ebola and never confirmed, that
alone implies a **6–10% death undercount (r_d ~ 0.90–0.94)** — and it counts only deaths that reached the
alert system at all.

### 3.3 Signal C — investigation/lab backlog and saturated isolation (direction: reported < true; both metrics)

- Suspected cases under investigation at anchor = 12010 vs 3200 confirmed -> **3.75 pending per confirmed case**.
- Backlog is scaling *with* the epidemic, not diverging: 07-13 8382 / 2011 = 4.17 pending per confirmed;
  07-25 12010 / 3200 = 3.75. Backlog grew 12010 / 8382 = 1.433 over 12 days (~1.25x/wk) while confirmed cases
  grew 3200 / 2011 = 1.591 (~1.31x/wk). This is a *stabilising* signal and is the main reason I do not push
  the DRC medians lower.
- **Isolation capacity is saturated.** `suspected_cases_in_isolation`: 680 (07-06) -> 773 (07-25) = **+13.7%**.
  Over the same span weekly new confirmed cases went 375 (7 d to 07-06: 1708 − 1333) -> 856 (7 d to 07-25:
  3200 − 2344), i.e. **2.28x**, or 856 − 288 = 568 -> **1.51x** after removing the 07-22 harmonisation excess.
  Incidence therefore outgrew isolation capacity by **1.3–2.0x**: a rising share of infections is being
  managed in the community, where confirmation of both illness and death is far less likely. Direction:
  worsening ascertainment; magnitude: consistent with tens of percent, not a few percent.
- Sensitivity check: to move case reporting from ~1.0 to ~0.5 requires ~3200 missed cases, i.e. ~27% of the
  12010-deep pending pool would have to be genuine unconfirmed Ebola. That is high for a pool under active
  investigation, but the pool is a *snapshot of pending* alerts (it is non-monotone: 10195 on 07-15, 9886 on
  07-17, 9623 on 07-20), and the largest group of missed cases — mild infections that never generate an alert
  at all — never enters the pool. Not contradictory, but it argues against a median much beyond ~2x.

### 3.4 Signal D — how severity-skewed is case detection? (bounds the CFR-gap method)

Weekly new deaths in the 7 days to 07-25 = 1405 − 930 = 475, against weekly new cases in the 7 days to 07-18
= 2344 − 1926 = 418: **475 / 418 = 1.136 > 1**. Since every confirmed death is also a confirmed case, a
7-day-lagged ratio above 1 means the confirmation-to-death interval is *much shorter* than 7 days — patients
are entering the register at a very late stage of illness.

Quantifying the lag. Mean same-day ratio (new deaths / new cases) over the 12 non-dump July days
(0.459, 0.729, 0.677, 0.627, 0.455, 0.481, 0.468, 0.640, 0.540, 0.588, 0.441, 0.408) = 6.513 / 12 = **0.5428**.
Dump-adjusted weekly growth g = 568 / 418 = **1.359** (ln g = 0.30675). Solving
0.5428 = 0.7157 x g^(−L/7):

> g^(−L/7) = 0.5428 / 0.7157 = 0.7584; (−L/7)(0.30675) = ln 0.7584 = −0.27654; L/7 = 0.9014
> **L ~ 6.3 days from confirmation to death.**

Reading: detection is *late-severe*, not purely post-mortem (a post-mortem-dominated register would give
L ~ 0). So the elevated apparent CFR is not an artefact of a register made entirely of corpses — it is a
register made of people sick enough to reach a facility or an alert. Mild and moderate infections are the
systematically missing stratum. This signal **caps** how much of the CFR gap can be attributed to
ascertainment and pulls the case median up from the most extreme values.

### 3.5 Combining for DRC

**Deaths first** (the metric with direct in-repo signals):

| signal | implied r_d |
|---|---|
| A. 07-22 sweep, death excess 19.1% of pre-event total, reactive & partial; permanent share only | ~0.80–0.88 |
| B. standing unclassified suspected-death pool 13.0% (mean ~20%), confirmed-only metric excludes probable deaths | ~0.90–0.94 |
| C. isolation saturated (+13.7% capacity vs +51% incidence) -> growing community-death share | pushes down, ~0.70–0.80 |
| C'. backlog ratio stable/improving (4.17 -> 3.75 pending per confirmed) | pushes up |
| unmeasured in repo: community-death share, unsafe-burial rate, insecure/M23-zone coverage | widen only |

Signals A and B are *floors* (they see only deaths that reached the system); C says the invisible share is
growing. Centre where a functioning-but-overwhelmed post-mortem-swab system would sit:

> **DRC deaths: r_d median 0.75; 50% [0.68, 0.82]; 90% [0.58, 0.90].**
> Factor: median 1.33, 90% [1.11, 1.72].

**Cases via the CFR-gap identity.** With every confirmed death also a confirmed case,
CFR_obs = D_rep / C_rep = (r_d x D_true) / (r_c x C_true) = p_true x (r_d / r_c), hence

> **r_c = r_d x p_true / CFR_obs(cohort)**, with CFR_obs(cohort) = 0.7157 (Section 3.0).

`p_true` = true CFR among all true DRC cases. Two in-repo anchors bracket it:
- **Lower anchor (in-repo, small-n):** Uganda's fully-resolved cohort CFR = 2 / 20 = **0.100**, exact 90% CI
  **[0.018, 0.283]** (hand-computed, Section 4.1) — same virus, same outbreak, near-complete ascertainment,
  treated, but n = 20 and 75% imported/screened.
- **Upper anchor (in-repo):** DRC's own cohort CFR **0.7157**, which is what `p_true` would equal if cases and
  deaths were ascertained equally well (r_c = r_d).

`p_true` for DRC must exceed the Uganda anchor (worse access, later presentation — Section 3.4 shows patients
are confirmed only ~6 days before death) and fall below 0.7157 (Section 3.4 shows the register is
severity-selected). Interpolating, weighted toward the DRC end:

| p_true | r_c / r_d = p_true / 0.7157 | r_c at r_d = 0.75 | factor |
|---|---|---|---|
| 0.20 | 0.279 | 0.210 | 4.77 |
| 0.30 | 0.419 | 0.315 | 3.18 |
| 0.40 | 0.559 | 0.419 | 2.39 |
| **0.477** | **0.667** | **0.500** | **2.00** |
| 0.55 | 0.768 | 0.576 | 1.74 |
| 0.65 | 0.908 | 0.681 | 1.47 |

Adopted median **r_c = 0.500**, which by the identity implies p_true = 0.7157 x (0.500 / 0.75) = **0.4771**
(47.7%) — i.e. a care/access multiplier of 0.477 / 0.100 = **4.77x** over Uganda's observed CFR, sitting
strictly between the two in-repo anchors. Two counter-signals justify not going lower than 0.500: (i)
`recovered` is plausibly under-recorded (571 recoveries on 3200 cases), which inflates CFR_obs and would
inflate the apparent case gap; (ii) the stable backlog ratio (3.75 pending/confirmed) shows the
investigation machine is keeping pace with growth.

> **DRC cases: r_c median 0.500; 50% [0.420, 0.600]; 90% [0.300, 0.750].**
> Factor: median 2.00, 90% [1.33, 3.33].

Coherence of the tails (pairing like tails of r_c and r_d) gives implied p_true = 0.7157 x (0.300 / 0.58) =
**0.370** at the pessimistic end and 0.7157 x (0.750 / 0.90) = **0.596** at the optimistic end — a 90% band
of true DRC CFR of **37%–60%**, wholly inside the [0.10, 0.72] bracket set by the two in-repo anchors. Good.

**Why cases << deaths for DRC:** the missing cases are overwhelmingly mild/moderate infections that never
seek care, never generate an alert, and survive — invisible by construction. A death, by contrast, produces a
body, a burial, and (in this response) frequently a post-mortem swab; the 07-22 sweep recovering 197 deaths
retrospectively is direct in-repo proof that missed deaths are actively hunted and recovered, while missed
mild cases are not.

### 3.6 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 3200 / 0.500 = **~6400** (90%: 3200 / 0.750 = 4267 to 3200 / 0.300 = 10667)
- Deaths: 1405 / 0.750 = **~1873** (90%: 1405 / 0.900 = 1561 to 1405 / 0.580 = 2422)
- Corrected *crude* CFR = 1873 / 6400 = 0.2927; x censoring inflation 1.630 = **0.477** — matches the p_true
  adopted above, so the corrected totals and the CFR-gap identity are mutually consistent.

---

## 4. Uganda — signals, arithmetic, and combination

### 4.1 The high-ascertainment cohort, and its CFR (also used as DRC's lower anchor)

At the 2026-07-21 anchor: 20 confirmed cases, 2 deaths, 18 recoveries -> 2 + 18 = 20, i.e. **100% of case
outcomes resolved**; 0 current admissions; 0 active contacts.

> Uganda cohort CFR = 2 / 20 = **0.100**

Exact binomial 90% interval, computed by hand:
- Lower: solve P(X >= 2 | n = 20, p) = 0.05. At p = 0.018: (0.982)^20 = e^(20 x −0.018164) = e^−0.36328 = 0.6954;
  20 x 0.018 x (0.982)^19 = 0.36 x e^−0.34512 = 0.36 x 0.7081 = 0.2549; sum = 0.9503 -> P(X >= 2) = 0.0497.
  **p_lo ~ 0.018.**
- Upper: solve P(X <= 2 | n = 20, p) = 0.05. At p = 0.285: (0.715)^20 = e^−6.7094 = 0.00122;
  20 x 0.285 x (0.715)^19 = 5.7 x 0.001708 = 0.00974; 190 x 0.285^2 x (0.715)^18 = 190 x 0.081225 x 0.002382 =
  0.03676; sum = **0.0477.** **p_hi ~ 0.283.**

So **CFR 0.100, 90% CI [0.018, 0.283]** — labelled as an in-repo-derived, small-n benchmark, treated as
uncertain. Supporting statistical argument used in Section 3.5: Uganda's 2/20 is hard to reconcile with a
high true CFR under good ascertainment — P(X <= 2 | n = 20, p = 0.5) = (1 + 20 + 190) / 2^20 = 211 / 1048576 =
**0.0002**; at p = 0.3, 0.000798 + 0.006840 + 0.027856 = **0.0355**; at p = 0.2, 0.011529 + 0.057646 +
0.136909 = **0.206**. Hence a well-ascertained, treated BDBV cohort is consistent with p ~ 0.2 but not with
p >= ~0.3, which is why DRC's 0.7157 cannot plausibly be all "true CFR" and part of it must be
ascertainment — while conversely DRC's p_true must exceed Uganda's 0.10 because care and access differ.

### 4.2 Uganda case-ascertainment signals

| signal | value (arithmetic) | direction |
|---|---|---|
| contact follow-up completion | 821 / 831 = **98.80%**; 831 − 821 − 0 active = **10 contacts (1.20%)** never completed 21 days | tiny gap up |
| active contacts remaining | **0** — no open chains at anchor | supports high r |
| alert verification | 594 / 604 = **98.34%**; 10 alerts (1.66%) unverified | tiny gap |
| testing intensity | 2482 / 20 = **124.1 persons tested per confirmed case** (vs DRC's 3.75 *pending* investigations per confirmed) | strongly supports high r |
| outcome completeness | 2 + 18 = 20 = **100%** resolved; 0 admissions | supports high r |
| time since last case | last new case 2026-06-21 -> anchor 2026-07-21 = **30 days**, i.e. > 2 incubation periods, with 0 active contacts | supports containment |
| imported share | 15 / 20 = **75%** imported; 5 / 20 = 25% local; local-per-import = 5 / 15 = **0.333** | risk down-weighting r: undetected importations from a ~50%-ascertained DRC epidemic could seed unseen chains |
| border traffic | 5465 travellers screened, 2105 inbound / 1714 outbound | continuing importation pressure |
| mild-case blind spot | screening/contact tracing catch mild cases only inside listed chains | modest down-weighting |

Combination: near-complete contact follow-up, ~124 tests per case, full outcome resolution and 30 case-free
days put Uganda far above DRC. The residual gap is (i) the 1.2% follow-up / 1.7% alert shortfall, (ii) mild
community infections outside listed chains, and (iii) unascertained importations. Median ~3–4 missed cases on
top of 20.

> **Uganda cases: r_c median 0.850; 50% [0.780, 0.900]; 90% [0.650, 0.960].**
> Factor: median 1.18, 90% [1.04, 1.54]. (No 1.000 reported: 0.960 upper.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder one, so
death ascertainment must sit above case ascertainment. Positives: 604 alerts investigated at 98.3%
verification; both known deaths captured with full outcome resolution; 0 admissions pending. Negatives:
with only 2 deaths the estimate is granular, and one unascertained community death among an unascertained
case is entirely possible.

> **Uganda deaths: r_d median 0.900; 50% [0.840, 0.950]; 90% [0.720, 0.980].**
> Factor: median 1.11, 90% [1.02, 1.39].

### 4.4 Anchor staleness

`dashboard_updated_relative` = "Updated 7 days ago" -> the Uganda anchor is 2026-07-21, 7 days before
`forecast_date`. A case occurring since would be a *count* change, not an ascertainment change, but the
staleness means the ascertainment machinery (active contacts = 0) may no longer be current; this is
reflected in the wider-than-otherwise 90% intervals above.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.850 = **~23.5** (90%: 20 / 0.960 = 20.8 to 20 / 0.650 = 30.8)
- Deaths: 2 / 0.900 = **~2.2** (90%: 2 / 0.980 = 2.04 to 2 / 0.720 = 2.78)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC worse than Uganda, both metrics.** DRC: 3.75 *pending* investigations per confirmed case, isolation
   capacity +13.7% against +51% incidence, and a 288-case/197-death retrospective sweep one week before the
   anchor. Uganda: 124 tests per confirmed case, 98.8% contact follow-up completion, 0 active contacts, 100%
   outcome resolution, 30 case-free days.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors that generate no
   alert; missing deaths generate a body and, in this response, frequently a post-mortem swab — the 07-22
   sweep (batch CFR 0.684, 1.56x the running crude CFR) is in-repo proof that missed deaths get recovered
   retrospectively while missed mild cases do not.
3. **The metric gap is wider in DRC than Uganda** (r_d − r_c = 0.25 vs 0.05), because DRC's severity-selected
   register (confirmation only ~6.3 days before death; cohort CFR 0.7157 vs Uganda's 0.100) is exactly the
   signature of a large missing mild stratum, whereas Uganda's mild stratum is largely inside traced chains.

---

## 6. Main uncertainties

1. **`p_true` for DRC is the dominant uncertainty.** It is not measurable in-repo; it is interpolated between
   two in-repo anchors (Uganda 0.100 [0.018, 0.283] and DRC's own cohort 0.7157). Everything in the DRC case
   row scales with it: p_true = 0.30 -> factor 3.18; p_true = 0.65 -> factor 1.47. The 90% interval is wide
   for exactly this reason.
2. **Uganda's benchmark is n = 20**, 75% imported/screened, and treated in a national ETU — it is a *floor*
   for DRC's true CFR, not an estimate of it. Labelled as in-repo-derived and uncertain.
3. **Nature of the 07-22 jump is unresolved.** It may be a retrospective community-death sweep or a
   definition change to include probable deaths. If the latter, current deaths already include probable
   deaths and death ascertainment is nearer the 0.90 upper bound.
4. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, or
   insecure/M23-zone coverage.** The task lists these as signals but the repository contains no field for
   any of them; they are handled by widening intervals, not by shifting medians. This is the single biggest
   data gap for the deaths rows.
5. **`recovered` may be under-recorded** (571 on 3200 cases), inflating CFR_obs and therefore the apparent
   case gap — a bias toward *over*stating case underreporting, partly offset by choosing r_c = 0.500 rather
   than the identity's 0.47 at p_true = 0.45.
6. **Suspected-deaths series ends 2026-07-11**, so Signal B is 14 days stale at the DRC anchor.
7. **Permanent vs late-reported split is not directly observable.** The 07-22 sweep proves material moves
   from "missing" to "reported"; the medians here reflect only my judgement of the never-captured residual,
   so they should be read as upper-bounded by the total current gap (of which backfill is the other part).

## 7. Self-check performed

- Every row: `reporting_rate` in (0,1]; `underreporting_rate` in [0,1); `underreporting_factor` >= 1. Pass.
- Coherence per (country, metric) at median and all four bounds: `underreporting_rate = 1 − reporting_rate`
  exactly; `underreporting_factor = 1/reporting_rate` to 2 dp — DRC cases 1/0.750 = 1.33, 1/0.600 = 1.67,
  1/0.500 = 2.00, 1/0.420 = 2.38, 1/0.300 = 3.33; DRC deaths 1/0.900 = 1.11, 1/0.820 = 1.22, 1/0.750 = 1.33,
  1/0.680 = 1.47, 1/0.580 = 1.72; Uganda cases 1/0.960 = 1.04, 1/0.900 = 1.11, 1/0.850 = 1.18,
  1/0.780 = 1.28, 1/0.650 = 1.54; Uganda deaths 1/0.980 = 1.02, 1/0.950 = 1.05, 1/0.900 = 1.11,
  1/0.840 = 1.19, 1/0.720 = 1.39. Pass (tails inverted correctly: the upper tail of `reporting_rate` is the
  lower tail of the other two).
- Ordering `lo90 <= lo50 <= median <= hi50 <= hi90` on all 12 rows. Pass.
- 6 rows per country, 12 total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; no `horizon` column;
  rates to 3 dp, factors to 2 dp. Pass.
- No `reporting_rate` = 1.000 anywhere. Pass.
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`, or
  `data/processed/uganda/numerical_data_uganda_metadata.json`. No external/remembered numbers used. Pass.
