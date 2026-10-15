# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak (DRC, Uganda)

**forecast_date:** 2026-08-04 (run context; no clock available)
**Type:** present-state nowcast of the **permanent** undercount — cases and deaths that are never captured in
the reported *confirmed* series. Keyed to `anchor_date`. Explicitly **not** a +1..+4-week forecast of counts,
and **not** late-reporting backfill (material that will eventually appear in the reported series). Where a
signal mixes the two, I say so and carry only the never-captured share into the medians.
**Output CSV:** `forecasts/underreporting/2026-08-04.csv` (12 rows = 2 countries x 2 metrics x 3 quantities)
**Prior companion:** `reasoning/2026-07-28_underreporting.md` — used as a prior and **materially revised**
(see §6). One of its methods is corrected here; the correction, not the world, drives most of the change.

---

## 1. Sources actually read (all in-repo; no internet, no code execution)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected in isolation, suspected under investigation; 2026-05-14 -> **2026-08-02** (73 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Per-column `latest_date` 2026-08-01 (cases 3748, deaths 1657, recovered 708, suspected 227, isolation 690, investigation 13988); `insp_fallback.date` **2026-08-02**, sitrep **N°80 of 02-08-2026** = 3802 / 1707 / 727 / 275 / 707 / 14466; `national_cumulative_suspected_deaths` `latest_date` **2026-07-11**, `latest_value` **91**, `downloaded_this_run: false`, and listed in `missing_columns` for **every** fallback report (N°59, 68, 71, 80) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots for **2026-07-21 and 2026-07-28**: both rows 20 confirmed cases, 2 deaths, 18 recoveries, 15 imported, 5 local, 0 current admissions, 0 active contacts, 831 contacts listed, 821 completed 21-day follow-up, 604 alerts / 594 verified, 2482 persons tested, 5465 travellers screened, 2105 inbound / 1714 outbound |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new / cumulative confirmed cases 2026-05-15 -> **2026-07-28** (66 rows); last new case 2026-06-21 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` **2026-07-28**, `dashboard_as_of_text` "Tuesday, 28 July 2026", `dashboard_updated_relative` "Updated 7 days ago", `case_series_end` 2026-07-28, `case_series_rows` 66, latest cases 20, latest tested 2482 |
| `data/processed/outdated_INSP_reports.csv` | Three superseded sitrep PDFs (2026-06-01 N°18 and 2026-07-02 N°49 moved 2026-07-24; 2026-05-19 moved 2026-07-28) — used qualitatively only, as evidence the DRC series is actively revised/harmonised |
| `reasoning/2026-07-28_underreporting.md` | Prior estimate (DRC r_c 0.500 / r_d 0.750; Uganda 0.850 / 0.900) and its method, which I re-derive and correct in §3.4 |
| `reasoning/2026-07-28_future-underreporting.md` | Companion **backfill** run; read only to keep the permanent/recoverable split explicit (its `still_unreported_+4` = DRC cases 0.055, deaths 0.080; Uganda 0.022 / 0.027 — a *bridge*, not an ascertainment estimate) |

**Source-agreement / authority check.** The only two DRC chains in the repo are (a) the combined daily CSV built
from the INRB mirror of INSP sitreps and (b) the sitrep values scraped directly into the metadata JSON. Both
are national-MoH-institute (INSP) material, and they agree **exactly** on every matching date: 2026-08-01 =
3748 / 1657 / 708 / 227 / 690 / 13988 and 2026-08-02 = 3802 / 1707 / 727 / 275 / 707 / 14466. The 08-02 row
comes from the primary sitrep scrape (N°80) rather than the mirror, so it is the more authoritative of the two
on that date, and I anchor on it. No aggregator-vs-MoH conflict exists to reconcile. Uganda has a single
national-MoH dashboard source; its snapshot CSV and metadata agree (20 cases, 2482 tested, as-of 2026-07-28).

**Benchmark availability — stated plainly.** There is **no external expected-BDBV-CFR band anywhere in this
repository** (grep over `data/` for community-death / burial / M23 / abscondment / distrust fields returns
nothing; `.claude/agents/ebola-drc-underreporting-estimator.md` carries no numeric benchmark). The only CFR
benchmark applied below is derived **inside the repo** — Uganda's fully-resolved cohort CFR of 2/20 (§4.1) —
and it is labelled and treated as highly uncertain (n = 20). No remembered or outside number is used anywhere
in this file.

---

## 2. Frame

### 2.1 Countries in / out

**Included — DRC.** Large, active transmission: 8 confirmed cases on 2026-05-14 -> **3802** on 2026-08-02;
602 new confirmed cases and 302 new confirmed deaths in the 8 days since the prior run's anchor.

**Included — Uganda, with an explicit caveat.** `local_cases` = 5 alongside `imported_cases` = 15, i.e.
documented in-country onward transmission, so this is **not** a single-imported / recovered / medevac-only
situation and is not excludable on that ground. But Uganda's own transmission is, on the data, **over or
dormant**: `new_confirmed_cases` = 0 on every one of the **37** consecutive days 2026-06-22 -> 2026-07-28
(9 days in June + 28 in July), `active_contacts_under_follow_up` = 0, `current_admissions` = 0, and all
outcomes resolved (18 recovered + 2 deaths = 20). The Uganda rows are therefore best read as a
**retrospective ascertainment statement about the cumulative 20 cases / 2 deaths**, not as a statement about
an ongoing epidemic. That caveat is carried in the intervals, not in the medians.

**Excluded.** None on the medevac/imported rule, because no third country appears anywhere in
`data/processed/` — there is no imported-only or medevac-only jurisdiction in the repo to drop. (Uganda's 15
imported cases sit *inside* an included country alongside 5 locally acquired ones; they are not a separate
excludable jurisdiction.)

### 2.2 Anchors (per country, carried in the `anchor_date` column)

- **DRC: `anchor_date` = 2026-08-02** — INSP sitrep **N°80**: **3802 confirmed cases, 1707 confirmed deaths**,
  727 recovered, 707 suspected in isolation, 14466 suspected under investigation. Two days before
  `forecast_date`.
- **Uganda: `anchor_date` = 2026-07-28** — `dashboard_as_of_date`: **20 confirmed cases, 2 deaths**, 18
  recoveries. Seven days before `forecast_date`.

**Uganda anchor caveat (new this run, and important).** All **16** dashboard fields are byte-identical between
the 2026-07-21 and 2026-07-28 snapshot rows — including `total_persons_tested` (2482) and
`travellers_screened` (5465), quantities that must strictly increase if any testing or screening occurred.
Either activity genuinely stopped, or the page is frozen / carried forward under a new as-of date. The
metadata's `dashboard_updated_relative` is still the same string, "Updated 7 days ago". So the 07-28 anchor
may contain no genuinely new surveillance information. This widens Uganda's intervals (§4.4); it does not
shift the medians, because a frozen dashboard is a publication problem, not by itself an ascertainment loss.

---

## 3. DRC — signals, arithmetic, and combination

### 3.0 Base quantities at the anchor (2026-08-02)

- Confirmed cases C = 3802; confirmed deaths D = 1707; recovered R = 727.
- Crude cumulative CFR = 1707 / 3802 = **0.4490** (44.90%). [check: 3802 x 0.449 = 1707.1]
- Resolved outcomes = 1707 + 727 = **2434**; confirmed cases with no recorded outcome = 3802 − 2434 = **1368**
  (= 36.0% of confirmed cases, mostly recent and unmatured).
- Resolved-outcome CFR = 1707 / 2434 = **0.7013**. *This number is a trap and I do not use it — see §3.4.*

Increments since the prior run's anchor (07-25 -> 08-02, 8 days):
cases +602 (**75.25/day**), deaths +302 (**37.75/day**), recovered +156 (**19.50/day**).
Death-to-case increment ratio over that window = 302 / 602 = **0.5017**.

Daily increments in the new window (from differences of the cumulative columns; 07-28 and 07-29 have no
report, so the 07-30 row spans 3 days):

| date | Δ cases | Δ deaths | Δ recovered |
|---|---|---|---|
| 07-26 | +62 | +32 | +12 |
| 07-27 | +98 | +50 | +14 |
| 07-30 (3 d) | +245 (81.7/d) | +100 (33.3/d) | +54 (18.0/d) |
| 07-31 | +69 | +34 | +15 |
| 08-01 | +74 | +36 | +42 |
| 08-02 | +54 | +50 | +19 |

### 3.1 Signal A — the epidemic has flattened in the reported series (direction: neutral / stabilising)

Weekly increments, with the 2026-07-22 harmonisation dump removed (dump excess derived in §3.2):

| 7-day window ending | new confirmed cases | new confirmed deaths |
|---|---|---|
| 2026-07-18 | 2344 − 1926 = **418** | 930 − 702 = **228** |
| 2026-07-25 (dump-adjusted) | 856 − 289 = **567** | 475 − 196 = **279** |
| 2026-08-02 | 3802 − 3262 = **540** | 1707 − 1437 = **270** |

Week-on-week: cases 567/418 = **1.356**, then 540/567 = **0.952**. Deaths 279/228 = **1.224**, then
270/279 = **0.968**. Reported incidence and reported mortality have both gone flat-to-slightly-declining in
the week to the anchor, after six weeks of 1.2–1.4x weekly growth.

Is that a real plateau or a **detection ceiling** (which would masquerade as a plateau while true incidence
grew)? Three in-repo tests:
1. Alert inflow is flat too — periodic suspected cases 374, 321, 227, 275 on 07-30…08-02, mean 1197/4 =
   **299.3/day**, essentially the 303.9/day of 07-19…07-25. A capacity ceiling on confirmation would show
   alert inflow rising against flat confirmations.
2. The investigation queue is growing at the **same** rate as confirmations, not faster: 12010 -> 14466 over
   8 days = 1.2045 (=**1.177/week** as 1.2045^(7/8)), versus confirmed cases 3200 -> 3802 = 1.188
   (=**1.163/week**). A confirmation bottleneck would make the queue diverge upward.
3. Classification throughput is if anything faster: isolation stock 707 fed at 299.3/day implies a mean
   residence of 707 / 299.3 = **2.36 days** (Little's law), versus 2.5 days at the prior anchor.

Net: the surveillance machine is keeping pace with a flattening reported epidemic. This is a *stabilising*
signal and is the main reason I do not push either DRC median below the prior.

### 3.2 Signal B — count-harmonisation sweeps (direction: reported < true; measured floor, death-weighted)

Re-deriving the 2026-07-22 event with the fuller flanking window now available (07-18…07-21 and 07-23…07-27,
nine non-dump days): baseline cases (77+79+50+63+68+102+125+62+98)/9 = 724/9 = **80.4/day**; baseline deaths
(37+37+32+34+40+45+51+32+50)/9 = 358/9 = **39.8/day**.

- Excess booked on 07-22 = 369 − 80 = **289 cases**; 236 − 40 = **196 deaths**.
- Share of the pre-event cumulative totals: 289 / 2536 = **11.40%** of cases; 196 / 1033 = **18.97%** of
  deaths -> the death backlog was **18.97 / 11.40 = 1.66x** as deep, proportionally.
- CFR *inside* the batch = 196 / 289 = **0.678**, against the contemporaneous non-dump incremental CFR
  358 / 724 = **0.4945** -> the sweep was **1.37x** more death-heavy than the running series. Recovered rose
  only +13 that day, so this was a retrospective sweep of fatal/community material, not a general data
  migration.
- Share of the *anchor* totals: 289 / 3802 = 7.6% of cases, 196 / 1707 = 11.5% of deaths.

At the anchor it is **11 days** since that sweep and no comparable step has occurred (largest new-window
value, +245, is fully explained by the 3-day reporting gap). On the 2–4-week sweep cadence visible in the
series (05-28/29, 06-29/30, 07-06, 07-22), a fresh unswept stock is therefore accumulating: pro-rating the
last inter-sweep interval (07-06 -> 07-22, 16 days) to 11 days gives ~11/16 x 11.4% = **~7.8% of cases** and
~11/16 x 19.0% = **~13.1% of deaths** currently held-but-unprinted. **Most of that is recoverable backfill,
not permanent loss** — the companion backfill run puts the *permanent* residue at 0.055 (cases) / 0.080
(deaths). So Signal B enters here as (i) a hard floor ruling out high reporting rates and (ii) proof that the
gap is death-weighted, not as a median-setter.

One further hint of continuing retrospective death attribution: 08-02 booked +50 deaths on only +54 cases
(ratio 0.926 vs a 0.49 baseline), and 08-01 booked +42 recoveries on +74 cases. The last two reports before
the anchor are doing catch-up on *outcomes* of already-counted cases.

### 3.3 Signal C — the suspected-death channel (direction: reported < true; deaths only; ambiguous magnitude)

`national_cumulative_suspected_deaths` still stops at **2026-07-11, value 91** — now **22 days stale** at the
anchor — and the metadata lists it in `missing_columns` for every fallback sitrep including N°80 (08-02). The
probable/unclassified-death indicator has simply stopped being published. Since the reported metric is
**confirmed** deaths only, probable Ebola deaths are structurally excluded from the numerator forever unless
a swab is obtained.

The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then 64, 49, 54, 35, …),
so despite its name it is a periodic count, and it admits two readings. I carry both:

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths. As a share of same-day confirmed
deaths, the 11 July dates available: 41/452 = 0.0907, 63/473 = 0.1332, 67/492 = 0.1362, 110/506 = 0.2174,
23/521 = 0.0441, 70/580 = 0.1207, 92/600 = 0.1533, 60/625 = 0.0960, 81/648 = 0.1250, 91/672 = 0.1354,
91/702 = 0.1296. Mean = 1.3816/11 = **0.1256**. If roughly half that pool is truly Ebola and never confirmed,
missed deaths ≈ 6% of confirmed -> r_d from this channel ≈ 1/1.06 = **0.94**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July mean =
(41+63+67+110+23+70+92+60+81+91+91)/11 = 789/11 = **71.7 per report**, against new confirmed deaths in
07-01…07-11 of (702 − 438)/11 = **24.0/day**, i.e. a flagged-death flow ~**3x** the confirmed-death flow. If
only 8–15% of that flow is true Ebola never confirmed: 5.7–10.8 missed/day against 24 confirmed/day ->
r_d from this channel ≈ 24/29.7 = **0.808** down to 24/34.8 = **0.690**.

The two readings straddle **0.69–0.94**; their midpoint (~0.80) is where I centre this signal, and the spread
is a genuine reason the deaths interval stays wide on the low side. The prior run used only the stock reading.

### 3.4 Signal D — the observed confirmed-case CFR, correctly de-lagged (**correction of the prior**)

This is the single largest change from `reasoning/2026-07-28_underreporting.md`, so I show the arithmetic in
full. The prior computed a "cohort CFR" by matching *resolved outcomes* (D + R) to the case cohort of the same
size — at its anchor, 1976 resolved matched to 1963 cases reported by 07-12, giving 1405/1963 = **0.7157** —
and used that as `CFR_obs` in the CFR-gap identity.

**That estimator is biased upward**, because deaths and recoveries do not resolve on the same clock. Deaths
resolve fast; recoveries need survival plus discharge plus paperwork. Matching a pooled resolved count to a
single case cohort therefore credits fast-resolving deaths from *recent* cohorts against an *old, smaller*
denominator. Direct demonstration in this dataset: the 1405 deaths reported by 07-25 cannot all belong to the
1963 cases reported by 07-12, because deaths reported by 07-18 (a full 6 days *after* 07-12) were only **930**.

De-lagging each outcome on its own clock instead, on the mature cohort of **1963 cases reported by 07-12**:

- Deaths of that cohort ≈ deaths reported by 07-12 + ~6 d = **930** (07-18). -> 930 / 1963 = **0.4737**
- Recoveries of that cohort ≈ recoveries reported by 07-12 + ~21 d = **727** (08-02). -> 727 / 1963 = **0.3703**
- Recorded outcomes = 930 + 727 = **1657** = 1657 / 1963 = **84.41%**;
  **unaccounted = 306 = 15.59%** of the cohort.
- CFR among cohort members with a recorded outcome = 930 / 1657 = **0.5613**.
- Bounds: if all 306 unaccounted were survivors, CFR = 0.4737; if all had died, (930+306)/1963 = **0.6297**.

Independent estimate that needs no recovery clock at all: because incidence is flat (§3.1), the ratio of
*increments* is an unbiased read of the confirmed-case CFR. New deaths / new cases = 302/602 = **0.5017**
(8-day) and 270/540 = **0.5000** (7-day).

Third check — the crude cumulative CFR is converging, not still climbing steeply:
0.3663 (07-12) -> 0.4391 (07-25) is +0.0728 over 13 days = **0.0056/day**; 0.4391 -> 0.4490 (08-02) is +0.0099
over 8 days = **0.0012/day**, a **4.5x deceleration**. A crude CFR flattening toward ~0.45–0.50 is exactly
what a confirmed-case CFR near 0.50 predicts, and is inconsistent with a true confirmed-case CFR of 0.72.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.500**, plausible range **[0.474, 0.560]**
> (0.4737 lower-bound reading, 0.5000–0.5017 increment reading, 0.5613 recorded-outcome reading), with the
> crude censored 0.4490 as a floor and 0.6297 as an extreme upper. The prior's 0.7157 is **1.43x too high**,
> and since r_c scales linearly with `CFR_obs`, correcting it alone raises DRC case reporting by ~43%.

Sub-signal for **deaths**, extracted from the same arithmetic: those **306 unaccounted outcomes (15.6%)** in a
mature cohort are lost-to-follow-up / abscondment / unrecorded outcomes among people who *are* counted as
confirmed cases. Any of them who died is a **missed confirmed death**, and this is the one channel of death
loss the repo lets me quantify directly:

| share of the 306 unaccounted who died | missed deaths | as % of the cohort's 930 recorded deaths | implied r_d within the register |
|---|---|---|---|
| 20% | 61 | 6.6% | 930/991 = **0.938** |
| 33% | 102 | 11.0% | 930/1032 = **0.901** |
| 50% | 153 | 16.5% | 930/1083 = **0.859** |

> **r_d given confirmation ("within-register death recording") ≈ 0.86–0.94, centre ~0.90.**

### 3.5 Signal E — capacity: investigation queue and isolation (direction: reported < true; both metrics)

- Suspected cases under investigation at the anchor = **14466** (a record) against 3802 confirmed ->
  **3.805 pending investigations per confirmed case**. The ratio is stable, not exploding: 4.17 (07-13),
  4.49 (07-18), 4.25 (07-21), 3.75 (07-25), 4.13 (07-27), 3.81 (08-02). Stability is a *good* sign; the
  absolute depth is not — 14466 unresolved alerts is a large reservoir in which genuine cases can be lost.
- **Isolation capacity has stopped growing and is now shrinking.** `suspected_cases_in_isolation`: 680
  (07-06) -> 773 (07-25) -> **707** (08-02), i.e. +3.97% over 27 days, while weekly new confirmed cases went
  375 (7 d to 07-06: 1708 − 1333) -> 540 (7 d to 08-02) = **+44%**. Isolation beds per weekly case:
  680/375 = **1.813** -> 707/540 = **1.309**, a **−27.8%** decline. A growing share of infections and deaths
  is being managed and occurring in the community, where confirmation of either is much less likely.
  Direction: worsening; magnitude: tens of percent, and it applies to both metrics but bites hardest on
  deaths (community deaths need an active post-mortem swab to be counted).

### 3.6 Signal F — not measurable in this repository (widen only, never shift)

`Grep` across `data/` for community-death share, unsafe/secure burial counts, abscondment or refusal counts,
M23 / insecure-zone coverage, and lab turnaround returns **no matching field in any file**. The task lists
these as signals; the repo simply has no measurement of them. They are handled by widening intervals — they
all point the same way (more loss), which is why both DRC distributions carry a long low tail rather than a
symmetric band.

### 3.7 Combining for DRC

**Deaths.** Two multiplicative channels, both partly measurable:

| channel | in-repo basis | implied factor |
|---|---|---|
| deaths of confirmed cases never recorded | 306/1963 unaccounted outcomes (§3.4) | r ≈ 0.86–0.94, centre **0.90** |
| deaths of people never confirmed as cases | suspected-death pool, both readings (§3.3) | r ≈ 0.69–0.94, centre **0.80** |
| harmonisation sweeps | 18.97% death excess recovered on 07-22 (§3.2) | floor; rules out r_d > ~0.93 |
| isolation beds/case −27.8% (§3.5) | growing community-death share | pushes down |
| plateau, flat alerts, 2.36-day residence, CFR-rise deceleration 4.5x (§3.1, §3.4) | system keeping pace; death backfill largely caught up | pushes up |
| community-death share, unsafe burials, insecurity (§3.6) | **not in repo** | widen only |

Naive product of the two centres: 0.90 x 0.80 = 0.720. That double-counts, because part of the suspected-death
pool consists of already-confirmed cases' deaths. Allowing for the overlap and for the stabilising evidence:

> **DRC deaths: r_d median 0.770; 50% [0.700, 0.840]; 90% [0.600, 0.910].**
> Factor: median **1.30**, 90% [1.10, 1.67]. (Prior: 0.750 — nudged up on §3.1 + §3.4.)

**Cases, via the CFR-gap identity.** Every confirmed death is also a confirmed case, so with
D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.500** (§3.4) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:

- **Lower anchor (in-repo, small-n, labelled uncertain):** Uganda's fully-resolved cohort CFR = 2/20 =
  **0.100**, exact 90% CI **[0.018, 0.284]** (hand-computed in §4.1) — same virus, same outbreak, near-complete
  ascertainment, treated in a national ETU, but n = 20 and 75% imported/screen-detected.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.500**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

`p_true` must exceed the Uganda anchor (far worse access and later presentation in DRC) and fall below 0.500
(the DRC register is severity-selected, so the missing stratum is milder). Interpolating, weighted toward the
DRC end:

| p_true | r_c/r_d = p_true/0.500 | r_c at r_d = 0.770 | factor |
|---|---|---|---|
| 0.25 | 0.500 | 0.385 | 2.60 |
| 0.30 | 0.600 | 0.462 | 2.16 |
| 0.35 | 0.700 | 0.539 | 1.86 |
| **0.403** | **0.805** | **0.620** | **1.61** |
| 0.45 | 0.900 | 0.693 | 1.44 |
| 0.50 | 1.000 | 0.770 | 1.30 |

Adopted median **r_c = 0.620**, which by the identity implies
p_true = 0.500 x (0.620/0.770) = **0.4026 ≈ 0.403** — a care/access multiplier of 0.403/0.100 = **4.03x** over
Uganda's observed CFR, and 0.403/0.500 = **0.806** of DRC's own confirmed-case CFR. Both sit strictly inside
the bracket set by the two in-repo anchors.

> **DRC cases: r_c median 0.620; 50% [0.520, 0.710]; 90% [0.380, 0.820].**
> Factor: median **1.61**, 90% [1.22, 2.63]. (Prior: 0.500; see §6 for why this moved.)

**Independent joint-accounting check (does the pair hang together mechanistically?).** Write
true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among never-confirmed
cases, p_m x M_c), where M_c = C_rep(1/r_c − 1):

- At the medians: M_c = 3802(1/0.620 − 1) = 3802 x 0.6129 = **2330** missed cases; D_true = 1707/0.770 =
  **2217**, so missed deaths = 510. With r_d|confirmed = 0.90 (§3.4), U = 1707(1/0.90 − 1) = **190**, leaving
  510 − 190 = 320 deaths among 2330 missed cases -> **p_m = 0.137**. A ~14% fatality among a never-detected
  stratum (mostly mild survivors plus a minority of unswabbed community deaths) is coherent, and sits just
  above Uganda's observed 0.100 in a treated cohort.
- At the pessimistic tail (r_c 0.380, r_d 0.600): M_c = 6203, D_true = 2845, missed deaths 1138; with
  r_d|confirmed = 0.86, U = 278, leaving 860/6203 -> p_m = **0.139**. Still coherent.
- At the optimistic tail (r_c 0.820, r_d 0.910): M_c = 835, missed deaths 169; this requires
  r_d|confirmed ≈ 0.95 (U ≈ 90) and p_m ≈ 0.095 — i.e. the optimistic tail is only reachable if within-register
  death recording is at the top of its §3.4 range. Consistent, and correctly makes that tail the tight one.
- Feasibility against the pending pool: 2330 missed cases = 2330/14466 = **16.1%** of the investigation queue
  would have to be genuine unconfirmed Ebola (42.9% at the 5th percentile, 5.8% at the 95th). 16% of a pool
  under active investigation is plausible, and the largest group of missed cases — mild infections that never
  generate an alert — never enters the pool at all. This is the main argument against pushing r_c lower.

**Why cases are worse ascertained than deaths in DRC.** The missing cases are overwhelmingly mild-to-moderate
infections that never seek care, never generate an alert, and survive — invisible by construction. A death
produces a body, a burial and, in this response, frequently a post-mortem swab; the 07-22 sweep recovering
196 deaths retrospectively (batch CFR 0.678, 1.37x the running rate) is direct in-repo proof that missed
deaths are actively hunted and recovered, while missed mild cases are not.

### 3.8 Implied corrected DRC totals (context only; the CSV reports rates/factors)

- Cases: 3802 / 0.620 = **~6130** (90%: 3802/0.820 = 4637 to 3802/0.380 = 10005)
- Deaths: 1707 / 0.770 = **~2217** (90%: 1707/0.910 = 1876 to 1707/0.600 = 2845)
- Implied *crude* (still right-censored) true CFR = 2217 / 6130 = **0.3616**; multiplied by the
  crude -> current-increment censoring ratio 0.500/0.4490 = 1.1136 gives 0.3616 x 1.1136 = **0.403** — exactly
  the `p_true` adopted in §3.7, so the corrected totals and the CFR-gap identity are mutually consistent.

---

## 4. Uganda — signals, arithmetic, and combination

### 4.1 The high-ascertainment cohort, and its CFR (also DRC's lower anchor)

At the 2026-07-28 anchor: 20 confirmed cases, 2 deaths, 18 recoveries -> 2 + 18 = 20, i.e. **100% of case
outcomes resolved**; `current_admissions` = 0; `active_contacts_under_follow_up` = 0.

> Uganda cohort CFR = 2 / 20 = **0.100**

Exact binomial 90% interval, computed by hand (independently re-derived this run):
- Lower: solve P(X ≥ 2 | n = 20, p) = 0.05. At p = 0.018, ln(0.982) = −0.018162;
  (0.982)^20 = e^(−0.36324) = 0.69542; (0.982)^19 = e^(−0.345078) = 0.70816;
  P(0) + P(1) = 0.69542 + 20(0.018)(0.70816) = 0.69542 + 0.25494 = 0.95036 -> P(X ≥ 2) = **0.0496**.
  **p_lo ≈ 0.018.**
- Upper: solve P(X ≤ 2 | n = 20, p) = 0.05. At p = 0.283, ln(0.717) = −0.33268;
  q^20 = e^(−6.6536) = 0.0012894, q^19 = e^(−6.32092) = 0.0017981, q^18 = e^(−5.98824) = 0.0025081;
  P(0) = 0.0012894, P(1) = 20(0.283)(0.0017981) = 0.010177,
  P(2) = 190(0.283²)(0.0025081) = 190(0.080089)(0.0025081) = 0.038165; sum = **0.0496**.
  **p_hi ≈ 0.284.**

> **Benchmark label: CFR 0.100, 90% CI [0.018, 0.284] — derived inside this repo from
> `numerical_data_uganda_numerical_values.csv`, n = 20, 75% imported/screen-detected, ETU-treated. Highly
> uncertain; used only as a *floor* for DRC's `p_true`, never as an estimate of it.**

Supporting statistical argument used in §3.7: a well-ascertained treated BDBV cohort of 20 with 2 deaths is
hard to reconcile with a very high true CFR — P(X ≤ 2 | n = 20, p = 0.5) = (1 + 20 + 190)/2^20 =
211/1048576 = **0.0002**; at p = 0.3, 0.000798 + 0.006840 + 0.027856 = **0.0355**; at p = 0.2,
0.011529 + 0.057646 + 0.136909 = **0.206**. So p ≈ 0.2 is consistent with Uganda's data, p ≥ ~0.3 is not —
while conversely DRC's `p_true` must exceed 0.10 because care and access differ enormously. This is precisely
why `p_true` = 0.403 is placed between the anchors rather than at either one.

### 4.2 Uganda case-ascertainment signals

| signal | value (arithmetic) | direction |
|---|---|---|
| contact follow-up completion | 821 / 831 = **98.797%**; 831 − 821 − 0 active = **10 contacts (1.203%)** never completed 21 days, and with 0 active they are permanently unresolved | tiny gap down |
| active contacts remaining | **0** — no open chains at the anchor | supports high r |
| alert verification | 594 / 604 = **98.344%**; 10 alerts (1.656%) never verified | tiny gap down |
| testing intensity | 2482 / 20 = **124.1 persons tested per confirmed case** (against DRC's 3.805 *pending* investigations per confirmed case) | strongly supports high r |
| outcome completeness | 18 + 2 = 20 = **100%** resolved; 0 admissions | supports high r |
| case-free interval | last new case 2026-06-21 -> anchor 2026-07-28 = **37 consecutive zero days** (9 in June + 28 in July), with 0 active contacts and all contacts closed | supports high r — substantial hidden chains would very likely have surfaced as secondary cases by now (up this run from 30 days) |
| imported share | 15/20 = **75%** imported, 5/20 = 25% local; local-per-import = 5/15 = **0.333** | pushes r down: screening is fever/severity-biased, so *mild* importations from a ~62%-ascertained DRC epidemic are the likeliest misses |
| border traffic | 5465 travellers screened (2105 inbound / 1714 outbound; 1646 unclassified) | continuing importation pressure |
| dashboard frozen | all 16 fields identical 07-21 vs 07-28, including `total_persons_tested` 2482 and `travellers_screened` 5465 | no *new* confirmation of ascertainment -> widen (§4.4) |

Combination: near-complete contact follow-up, ~124 tests per case, full outcome resolution and 37 case-free
days put Uganda far above DRC. The residual permanent gap is (i) the 1.2% follow-up / 1.7% alert shortfall,
(ii) mild community infections outside listed chains, and (iii) unascertained mild importations across a border
with 5465 screenings. Order of magnitude: **~2–4 missed cases on top of 20** (20/23 = 0.87, 20/24 = 0.83).

> **Uganda cases: r_c median 0.870; 50% [0.800, 0.920]; 90% [0.680, 0.965].**
> Factor: median **1.15**, 90% [1.04, 1.47]. (Prior: 0.850 — nudged up on 37 vs 30 case-free days with all
> contacts closed. No 1.000 reported.)

### 4.3 Uganda death-ascertainment signals

Missed deaths in Uganda can only occur among missed *cases*, and the missed stratum is the milder,
self-resolving one, so death ascertainment must sit **above** case ascertainment. Positives: 604 alerts worked
at 98.344% verification; both known deaths captured; 100% outcome resolution; 0 pending admissions, hence no
pending-death pipeline at all. Negatives: with only 2 deaths the estimate is coarse and integer-grained — one
unascertained community death among an unascertained importation would take r_d to 2/3 = 0.667; and the frozen
dashboard means the last 7 days are unverified.

Probability-weighted: the modal outcome is that no death was missed (r_d = 1); assigning ~25% to "one death
missed" (r_d = 0.667) gives an expectation of 0.75(1.0) + 0.25(0.667) = **0.917**. Rounding and declining to
report perfect ascertainment:

> **Uganda deaths: r_d median 0.920; 50% [0.860, 0.960]; 90% [0.750, 0.985].**
> Factor: median **1.09**, 90% [1.02, 1.33]. (Prior: 0.900.)

### 4.4 Anchor staleness / frozen dashboard

The 07-28 snapshot repeats 07-21 in all 16 fields, including strictly-increasing quantities
(`total_persons_tested`, `travellers_screened`), and `dashboard_updated_relative` remains "Updated 7 days
ago". So the anchor is 7 days before `forecast_date` and may carry no new information. A case occurring since
would be a *count* change rather than an ascertainment change, but the freeze means the ascertainment
machinery (0 active contacts, 124 tests/case) is unverified for the last week. This is why Uganda's 90%
intervals stay wide (down to 0.680 for cases) despite excellent measured indicators.

### 4.5 Implied corrected Uganda totals (context only)

- Cases: 20 / 0.870 = **~23.0** (90%: 20/0.965 = 20.7 to 20/0.680 = 29.4)
- Deaths: 2 / 0.920 = **~2.2** (90%: 2/0.985 = 2.03 to 2/0.750 = 2.67)

---

## 5. Cross-country and cross-metric ordering (all justified from the data)

1. **DRC worse than Uganda on both metrics.** DRC: 3.805 *pending* investigations per confirmed case
   (14466 open alerts), isolation beds per weekly case −27.8% since 07-06, a 289-case / 196-death
   retrospective sweep 11 days before the anchor, and 15.6% of a mature cohort with no recorded outcome.
   Uganda: 124.1 tests per confirmed case, 98.797% contact follow-up completion, 0 active contacts, 100%
   outcome resolution, 37 case-free days.
2. **Cases worse than deaths in both countries.** Missing cases are mild/moderate survivors who generate no
   alert; missing deaths generate a body and often a post-mortem swab. In-repo proof: the 07-22 sweep was
   1.66x deeper in deaths than in cases proportionally (18.97% vs 11.40% of pre-event totals) and had an
   internal CFR of 0.678 vs the running 0.4945 — the system retrospectively recovers missed deaths, not
   missed mild cases.
3. **The metric gap is wider in DRC than Uganda** (r_d − r_c = 0.150 vs 0.050), because DRC's register is
   severity-selected (confirmed-case CFR 0.500 vs Uganda's fully-resolved 0.100) — the signature of a large
   missing mild stratum — whereas Uganda's mild stratum sits largely inside traced chains with 124 tests per
   case.

---

## 6. What changed versus the 2026-07-28 prior, and why

| quantity | prior (anchor 07-25 / 07-21) | this run (anchor 08-02 / 07-28) | dominant reason |
|---|---|---|---|
| DRC cases r_c | 0.500 (factor 2.00) | **0.620 (1.61)** | **Method correction (§3.4):** the prior's `CFR_obs` = 0.7157 pooled two different resolution clocks; de-lagged, the confirmed-case CFR is 0.500. r_c scales linearly with `CFR_obs`, so this alone is +43%. Corroborated by new data: crude-CFR rise decelerated 4.5x, recovery recording up from 15.0 to 19.5/day |
| DRC deaths r_d | 0.750 (1.33) | **0.770 (1.30)** | New quantified within-register death loss (306/1963 unaccounted outcomes -> r_d|conf ≈ 0.90) plus the plateau/stabilisation signals; partly offset by the suspected-death indicator now 22 days unpublished and isolation beds/case −27.8% |
| Uganda cases r_c | 0.850 (1.18) | **0.870 (1.15)** | 37 (was 30) case-free days with all contacts closed and 0 active; offset by the frozen dashboard |
| Uganda deaths r_d | 0.900 (1.11) | **0.920 (1.09)** | Same, plus no pending-death pipeline |

I want to be explicit: **most of the DRC case movement is a re-derivation, not a change in the world.** Had I
kept the prior's `CFR_obs` = 0.7157 with today's data, the median r_c would have been
0.770 x 0.403 / 0.7157 = 0.434. The correction, not the new week of data, is decisive, and if the prior's
estimator were right my figure would be too optimistic by ~1.4x.

---

## 7. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty.** It is not measurable in-repo; it is interpolated
   between two in-repo anchors (Uganda 0.100 [0.018, 0.284] and DRC's own confirmed-case CFR 0.500).
   Everything in the DRC case row scales with it: p_true = 0.30 -> factor 2.16; p_true = 0.45 -> factor 1.44.
2. **`CFR_obs` itself carries ±10%** (0.474 / 0.500 / 0.561 depending on how the 306 unaccounted outcomes are
   allocated; 0.6297 in the extreme). Combining that with the paired tails, the implied `p_true` 90% band is
   roughly **[0.28, 0.48]** — whose lower edge coincides with the upper 90% bound of the in-repo Uganda
   benchmark, a reassuring consistency.
3. **The recovery lag of ~21 days is an assumption, not an in-repo measurement.** Using 18 days instead
   (recoveries by 07-30 = 651) makes the unaccounted share 382/1963 = 19.5% rather than 15.6%, which would
   lower r_d slightly. No line list, onset dates or discharge dates exist in this repo.
4. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). The stock reading gives
   r_d ≈ 0.94 from that channel, the flow reading 0.69–0.81. This is the widest single input to the deaths
   interval, and the indicator has not been published for 22 days.
5. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals, or
   insecure/M23-zone coverage.** Confirmed by grep across `data/`. Handled by widening intervals, not by
   shifting medians. This remains the largest structural data gap for the deaths rows.
6. **Plateau vs detection ceiling.** §3.1 argues (flat alert inflow, queue growing at the same rate as
   confirmations, 2.36-day isolation residence) that the flattening is not a confirmation bottleneck. But a
   *field-team* ceiling would cap alert inflow too and would look identical in this data; if that is what is
   happening, true incidence is still rising and both DRC medians are too optimistic.
7. **Nature of the 07-22 jump is still unresolved.** If it was a definition change that folded probable deaths
   into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.91.
8. **Uganda is coarse and stale.** n = 20 with 2 deaths makes the death row integer-grained, and the 07-28
   snapshot repeats 07-21 in all 16 fields — the anchor may contain no new information.
9. **Permanent vs recoverable split is not directly observable.** The 07-22 sweep proves material moves from
   "missing" to "reported"; the companion backfill run puts the *permanent* residue of one week's cohort at
   0.055 (DRC cases) / 0.080 (DRC deaths). My medians reflect only the never-captured residual, so they are
   bounded above by the total current gap, of which backfill is the other part.

---

## 8. Self-check performed

- Every row: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. **Pass.**
- Coherence per (country, metric) at median and all four bounds — `underreporting_rate = 1 − reporting_rate`
  exactly, and `underreporting_factor = 1/reporting_rate` to 2 dp, with tails inverted (the upper tail of
  `reporting_rate` is the lower tail of the other two):
  - DRC cases: 1/0.820 = 1.22, 1/0.710 = 1.41, 1/0.620 = 1.61, 1/0.520 = 1.92, 1/0.380 = 2.63
  - DRC deaths: 1/0.910 = 1.10, 1/0.840 = 1.19, 1/0.770 = 1.30, 1/0.700 = 1.43, 1/0.600 = 1.67
  - Uganda cases: 1/0.965 = 1.04, 1/0.920 = 1.09, 1/0.870 = 1.15, 1/0.800 = 1.25, 1/0.680 = 1.47
  - Uganda deaths: 1/0.985 = 1.02, 1/0.960 = 1.04, 1/0.920 = 1.09, 1/0.860 = 1.16, 1/0.750 = 1.33
  **Pass.**
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 12 rows. **Pass.**
- 6 rows per country, 12 data rows total; header exactly
  `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; no `horizon` or
  `days_from_anchor` column; rates to 3 dp, factors to 2 dp. **Pass.**
- No `reporting_rate` = 1.000 anywhere; per-country and per-metric differences justified in §5. **Pass.**
- Every figure traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv`,
  `data/processed/uganda/numerical_data_uganda_cases.csv`,
  `data/processed/uganda/numerical_data_uganda_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`, or the two in-repo reasoning files. No external or remembered
  number is used; the only benchmark applied is derived in-repo and labelled in §4.1. **Pass.**
