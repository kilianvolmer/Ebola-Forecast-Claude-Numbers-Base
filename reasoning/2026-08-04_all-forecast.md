# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-08-04

One shared frame, five reconciled deliverables. Every figure below is derived by hand from the
in-repo files listed in §1; no outside or remembered numbers are used as data. Judgements that
cannot be traced to a repo file (e.g. relative neighbour preparedness) are explicitly flagged as
**structural priors**.

**Headline change vs the 2026-07-28 prior:** the DRC *reported* series has flattened. Batch-adjusted
weekly confirmed cases went 460 (w/e 07-19) → ~548 (w/e 07-26) → 540 (w/e 08-02) and weekly confirmed
deaths 248 → ~273 → 270. The prior forecast a +1 median of 870 new cases / 420 new deaths for the
8 days to 2026-08-02; the realised values were 602 / 302 — inside the prior's 90% band but below its
lo50 (735 / 355). That miss is treated as calibration evidence and the central path is flattened
accordingly, while the *cause* of the flattening (real turn vs lab/isolation ceiling) is left
genuinely uncertain and carried in §4's regime probabilities and in a lowered §6 reporting rate.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases/deaths, recovered, suspected (daily flow), suspected-deaths, suspected-in-isolation, suspected-under-investigation, 2026-05-14 → **2026-08-02** (73 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps; GitHub mirror `INRB-UMIE/BDBV2026-Data` latest_date 2026-08-01; INSP fallback for **2026-08-02 = SitRep n°80** (cases 3802, deaths 1707, recovered 727, suspected 275, in-isolation 707, under-investigation 14466); `national_cumulative_suspected_deaths` stale since 2026-07-11 (latest_value 91) and listed in `missing_columns` for every recent fallback; gap-fallbacks logged for 07-12, 07-14, 07-21, 07-24, 08-02 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots @2026-07-21 **and @2026-07-28 — byte-identical**: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, persons tested 2482, travellers screened 5465, inbound 2105 / outbound 1714 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` "Updated 7 days ago" → the Uganda feed's *content* is effectively as-of ~2026-07-21 |
| `data/processed/outdated_INSP_reports.csv` | 3 logged SitRep supersessions (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), the newest moved 2026-07-28 → retrospective restatement is a documented feature of this series |
| `reasoning/2026-07-28_all-forecast.md` | Prior companion (used as a prior and as a calibration check, not copied) |
| `forecasts/all/numbers/2026-07-28.csv` | Prior +1 quantiles, scored against the realised 2026-08-02 anchor (see headline above) |

Basis for all case/death forecasts: **reported CONFIRMED** cases and deaths (DRC:
`national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda: `cumulative_confirmed_cases`
/ `cumulative_deaths`). Suspected counts, isolation occupancy and the investigation backlog are used
only as ascertainment/capacity signals and are never added to the forecast target.

Authority ordering: INSP (DRC national MoH institute) and the Uganda MoH dashboard are the only
sources; there are no aggregator series to conflict with, so no reconciliation-on-matching-dates was
needed. The one internal disagreement is metadata `latest_date` 2026-08-01 (value 3748) for the
GitHub-mirrored columns versus the INSP-fallback row for 2026-08-02 (3802). The INSP SitRep n°80 row
is the more authoritative/later observation and is used as the anchor. Where a Sunday is missing from
the INSP series I interpolate between the two adjacent INSP days and say so.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-08-04** (run context). Day-of-year: 31+28+31+30+31+30+31 = 212 for
  2026-07-31, so 2026-08-04 = doy 216; 2026-01-01 is a Thursday, (216−1) mod 7 = 5 → Thu+5 =
  **Tuesday**.
- Affected countries (active or contained-but-not-closed chain): **DRC, Uganda**. Uganda's chain is
  contained (0 active contacts, 0 admissions, 18 recovered + 2 deaths = all 20 cases resolved) but
  the outbreak is not formally closed — the last Uganda case was 2026-06-21, and 42 days after that
  is exactly 2026-08-02; the 42-day clock properly runs from the last case's second negative PCR /
  safe burial, so it has not yet expired. Uganda therefore stays in the affected set. No
  medevac-only country is included (none appears in the data).
- `anchor_date` = **2026-08-02** for both countries (single shared value, and a Sunday
  week-ending — doy 214, (214−1) mod 7 = 3 → Thu+3 = **Sunday**).
  - DRC anchor: **3802 confirmed cases, 1707 confirmed deaths** (INSP SitRep n°80, 2026-08-02).
  - Uganda anchor: **20 confirmed cases, 2 deaths**. Uganda's case series runs to 2026-07-28 and its
    dashboard content to ~2026-07-21; 20/2 is carried forward to 2026-08-02 unchanged. Justification
    from the data: 37 consecutive days of `new_confirmed_cases = 0` (2026-06-22 → 2026-07-28),
    `active_contacts_under_follow_up = 0`, `current_admissions = 0`, 821/831 contacts completed
    21-day follow-up, and 18 + 2 = 20 = all cases resolved. The residual risk in this carry-forward
    is priced into Uganda's `unreported_this_week` (§7) and its `hi90` bands (§3.2).
- Week-ending day: **Sunday** — verified. The INSP series' Sundays are 2026-05-17, 05-24, 05-31,
  06-07, 06-14, 06-21, (06-28 missing), 07-05, 07-12, 07-19, 07-26, 08-02, all present except 06-28.
- Horizons = the next four Sunday week-endings **on/after** 2026-08-04. Because 2026-08-02 (the
  anchor, and the last completed week-ending) falls *before* the forecast date, +1 is 2026-08-09.
  Unlike last week, the anchor is itself a Sunday, so **every increment is a clean 7 days** and there
  is no 8-day +1 artifact.

| horizon | horizon_date | days_from_anchor | interval covered |
|---|---|---|---|
| +0 | 2026-08-02 (= anchor) | 0 | — |
| +1 | 2026-08-09 | 7 | 08-03 → 08-09 |
| +2 | 2026-08-16 | 14 | 08-10 → 08-16 |
| +3 | 2026-08-23 | 21 | 08-17 → 08-23 |
| +4 | 2026-08-30 | 28 | 08-24 → 08-30 |

- `current_week_ending` (late-reporting cohort) = **2026-08-02** — the most recent completed
  reporting week (Mon 2026-07-27 → Sun 2026-08-02). Note this coincides with `anchor_date`: the
  cohort week is *fully covered* by the 08-02 cumulative snapshot, so unlike the 2026-07-28 run there
  is **no calendar right-truncation** (last run 1 of 7 DRC days was structurally missing). What
  remains is pure notification/confirmation delay — see §7.
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries:
  **Republic of the Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania,
  Zambia, Angola, Kenya** — plus the `ANY_NEIGHBOUR` aggregate.
- No BDBV-specific vaccine or therapeutic efficacy is assumed in-window (nothing in the repo data
  indicates any), so **no pharmaceutical-driven decline** is built into any median. The modest
  flattening in the medians comes from observed reported-count behaviour plus documented capacity
  ceilings, not from an assumed intervention effect.

---

## 3. Deliverable 1 — Numbers

### 3.1 DRC: weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns (2026-06-28 missing → interpolated
as the mean of 06-27 = 1274 and 06-29 = 1333 → 1304 cases; deaths mean of 360 and 399 → 380):

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | same-week deaths/cases |
|---|---|---|---|---|---|
| 2026-05-17 | 13 | 13 | 4 | 4 | — |
| 2026-05-24 | 105 | 92 | 10 | 6 | 0.065 |
| 2026-05-31 | 321 | 216 | 48 | 38 | 0.176 |
| 2026-06-07 | 550 | 229 | 101 | 53 | 0.231 |
| 2026-06-14 | 808 | 258 | 192 | 91 | 0.353 |
| 2026-06-21 | 1048 | 240 | 267 | 75 | 0.313 |
| 2026-06-28 | 1304\* | 256 | 380\* | 113 | 0.441 |
| 2026-07-05 | 1624 | 320 | 521 | 141 | 0.441 |
| 2026-07-12 | 1963 | 339 | 719 | 198 | 0.584 |
| 2026-07-19 | 2423 | 460 | 967 | 248 | 0.539 |
| 2026-07-26 | 3262 | **839** | 1437 | **470** | 0.560 |
| 2026-08-02 | **3802** | **540** | **1707** | **270** | 0.500 |

\* interpolated.

**The 2026-07-22 reconciliation batch, and its effect on the last two weeks.** Daily case increments
07-18 +77, 07-19 +79, 07-20 +50, 07-21 +63, **07-22 +369**, 07-23 +68, 07-24 +102, 07-25 +125,
07-26 +62, 07-27 +98, [07-28/29 missing] 07-30 +245 over 3 d = 81.7/d, 07-31 +69, 08-01 +74,
08-02 +54. Deaths: +37, +37, +32, +34, **+236**, +40, +45, +51, +32, +50, +33.3/d, +34, +36, +50.
The 07-22 step is ~5× any adjacent day with a per-batch ratio 236/369 = 0.64, so it is a
**retrospective reclassification / backlog reconciliation**, independently supported by the three
supersessions in `outdated_INSP_reports.csv` (newest moved 2026-07-28).

Batch-excluded weekly rates:
- w/e 07-19 = 460 cases (no batch) → 65.7/day; deaths 248 → 35.4/day.
- w/e 07-26, batch-free days only (07-20 +50, 07-21 +63, 07-23 +68, 07-24 +102, 07-25 +125,
  07-26 +62) = 470 over 6 days = 78.3/day → **×7 = 548 cases/week**; deaths (32+34+40+45+51+32) =
  234 over 6 days = 39.0/day → **×7 = 273 deaths/week**.
- w/e 08-02 = 540 cases (77.1/day), 270 deaths (38.6/day) — no batch in the window.

**Growth.**
- 4-week aggregate ratio (weeks ending 07-12…08-02 vs 06-14…07-05):
  cases (339+460+839+540)/(258+240+256+320) = 2178/1074 = 2.028 → 2.028^(1/4) =
  exp(0.7072/4) = exp(0.1768) = **1.193/week (+19.3%)**; doubling ln2/0.1768 = 3.92 wk ≈ 27 d.
  deaths (198+248+470+270)/(91+75+113+141) = 1186/420 = 2.824 → exp(1.0383/4) = **1.296/week**.
  Both 4-week figures are inflated by the 07-22 batch sitting inside the numerator.
- Batch-adjusted week-on-week: cases 548/460 = **1.191** (w/e 07-26), then 540/548 = **0.985**
  (w/e 08-02). Deaths 273/248 = **1.101**, then 270/273 = **0.989**.
- Rt proxy with a ~2-week EVD generation interval, R ≈ (weekly growth)²:
  R ≈ 1.193² = **1.42** on the 4-week view, but R ≈ 0.985² = **0.97** on the most recent week
  (deaths 0.989² = 0.98). The proxy has fallen from ~1.4 to ~1.0 in one week.
- Sub-weekly texture inside w/e 08-02: 7-day rate 540/7 = 77.1/d, 6-day (07-28→08-02) 442/6 =
  73.7/d, last three reported days (07-31, 08-01, 08-02) 197/3 = 65.7/d — a mild further drift down,
  but no larger than the 07-20/07-21 dip (+50, +63) that was immediately followed by +102/+125, so it
  is not over-read.

**Is the flattening real or a reporting ceiling? (capacity signals)**
1. `national_suspected_cases_under_investigation`: 8382 (07-13) → 12010 (07-25) → **14466 (08-02)**.
   That is +2456 in 8 days = **+307/day**, i.e. +20.4% in 8 days ≈ **+16.5%/week**, on top of
   +14.2%/week the week before. Confirmations run at 77/day. Backlog:cumulative-confirmed = 14466 :
   3802 = **3.8 : 1**. The investigation queue is still growing at four times the confirmation rate.
2. `national_suspected_cases_in_isolation` has been pinned in 680–780 for a full month (07-06 = 680
   … 08-01 = 690, 08-02 = 707) while weekly confirmed cases rose from 320 to 540 (×1.69).
   Isolation capacity is a hard ceiling.
3. The daily suspected-case flow (the mislabelled `national_cumulative_suspected_cases` column is a
   daily count) is flat: w/e 07-19 ≈ 292/day (6 observed days), w/e 07-26 = 2201/7 = 314/day,
   w/e 08-02 = 1518/5 = 304/day. Alert investigation is also at a plateau — consistent with a fixed
   surveillance throughput rather than a demonstrated fall in true incidence.
4. Recoveries are accelerating: 571 (07-25) → 727 (08-02) = +156 in 8 days (19.5/day) vs +65 in the
   4 days to 07-25 (16.3/day). Treatment throughput is expanding, which supports a genuine partial
   response effect alongside the ceiling.

**Read adopted:** reported weekly incidence has entered a **plateau at ~540 cases / ~270 deaths per
week**, and that plateau is *at least half a reporting/lab/isolation ceiling artifact* rather than a
demonstrated epidemiological peak. Concretely: confirmations flat while the investigation queue grows
16%/week means the ascertained fraction is falling (this is exactly why §6's DRC case reporting rate
is cut from 0.500 to 0.470). No pharmaceutical effect is invoked.

**Central path (cases).** Anchor W0 = 540/week. Path: +4%, +1%, 0%, −3% week-on-week — a
near-plateau with a small hump, balancing (i) upside from a 14466-deep queue that can be released
into confirmations and from another 07-22-style batch, (ii) flat from the capacity ceiling, (iii)
downside from a genuine turn.
- +1: 540 × 1.04 = 561.6 → **560**
- +2: 560 × 1.01 = 565.6 → **565**
- +3: 565 × 1.00 = 565 → **565**
- +4: 565 × 0.973 = 550 → **550**
Cumulative = anchor + running sum: 3802+560 = **4362**; +565 = **4927**; +565 = **5492**;
+550 = **6042**.

Mixture cross-check (this is the explicit numbers↔turning-points link, §4). Scenario weekly values
at +1: peak_decline −10% = 486, plateau 0% = 540, continued decelerating growth +8% = 583,
reacceleration +20% = 648, with §4 weights 0.12 / 0.34 / 0.44 / 0.10 → mean = 0.12×486 + 0.34×540 +
0.44×583 + 0.10×648 = 58.3 + 183.6 + 256.5 + 64.8 = **563**; the *median* of that mixture sits at the
0.50 quantile, which falls just inside the continued_trend block (cumulative 0.12, 0.46, 0.90, 1.00)
→ ~560–567. Adopted 560 ✔. At +4 the scenario values are 378 / 540 / 662 / 1047 with weights
0.29 / 0.28 / 0.31 / 0.12 → cumulative 0.29, 0.57, 0.88, 1.00, so the 0.50 quantile falls inside the
**plateau** block → median ≈ 540–560, mean = 602. Adopted 550 with an upward-skewed band ✔.

**Central path (deaths).** Anchor D0 = 270/week; batch-adjusted previous week 273 — flat. Deaths lag
cases ~1 week, so the death plateau should be marginally later and marginally firmer at +1. Applying
a marginal CFR just below the observed same-week 0.500 (because §6 says cases are under-ascertained
~2.1× vs deaths ~1.6×, so broadening case-finding must push the *reported* CFR down slowly):
- +1: 275 (275/560 = 0.491)
- +2: 272 (272/565 = 0.481)
- +3: 270 (270/565 = 0.478)
- +4: 265 (265/550 = 0.482)
Cumulative: 1707+275 = **1982**; +272 = **2254**; +270 = **2524**; +265 = **2789**.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 1707/3802 = **44.90%**. History: 36.63% (07-12),
  39.91% (07-19), 44.05% (07-26), 44.90% (08-02) — still rising but sharply decelerating
  (+3.28, +4.14, +0.85 pp/week).
- Same-week marginal: 0.584 (w/e 07-12), 0.539 (07-19), 0.560 (07-26 raw) / 0.498 (07-26
  batch-adjusted 273/548), **0.500** (08-02). Adopted forecast band 0.478–0.491 → inside the observed
  0.48–0.58 range, at its lower edge.
- 7-day-lagged: 1707/3262 = 0.523; 1437/2423 = 0.593; 967/1963 = 0.493.
- Outcome-based (resolved only): 1707/(1707+727) = **70.1%** — inflated because recoveries lag.
- Forecast cumulative CFR path: 1982/4362 = 45.44% → 2254/4927 = 45.75% → 2524/5492 = 45.96% →
  2789/6042 = 46.16%, i.e. +0.54, +0.31, +0.21, +0.20 pp/week — a continuation of the observed
  deceleration. Band corners stay in band: lo90 2287/4952 = 46.2%, hi90 3487/7652 = 45.6%,
  lo50 2562/5552 = 46.1%, hi50 3037/6602 = 46.0%. Marginal CFR on the +4 increments:
  lo50 855/1750 = 48.9%, hi50 1330/2800 = 47.5%, lo90 580/1150 = 50.4%, hi90 1780/3850 = 46.2% —
  all inside the observed same-week band ✔.

**Intervals.** Banded on the cumulative **increment**, so cumulative ≥ anchor by construction at
every quantile. Increment medians 560 / 1125 / 1690 / 2240 (cases) and 275 / 547 / 817 / 1082
(deaths). Case increment bands: +1 50% [480, 645] (−14.3%/+15.2%), 90% [370, 800] (−33.9%/+42.9%);
+4 50% [1750, 2800] (−21.9%/+25.0%), 90% [1150, 3850] (−48.7%/+71.9%). Skew is **upward but much less
extreme than the 2026-07-28 run**, because that run's aggressive-growth central path was falsified;
the downside (a genuine sustained decline) is now given comparable weight. Weekly-new bands are
relatively wider than the 4-week-sum bands at later horizons, since a single week's count is noisier
than a multi-week aggregate; the +1 new-case hi90 of 800 essentially requires another 07-22-style
batch (observed maximum weekly = 839, that batch week).

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29, 06-02/04/05), one further case 2026-06-21, then
**37 consecutive zero days** to the feed end 2026-07-28. Snapshot: imported 15, local 5 (so onward
transmission did occur, but the chain is closed: 0 active contacts, 821/831 contacts completed 21-day
follow-up = 98.8%, 594/604 alerts verified = 98.3%, 0 admissions, 18 recovered + 2 deaths = 20).
Uganda CFR = 2/20 = **10%**. Tests per confirmed case = 2482/20 = **124**.

Weekly hazard of a *new* reported Uganda case, from the data: **6** consecutive zero weeks after the
burst (weeks ending 06-28 → 08-02). Against that, DRC's weekly incidence is 540 now vs 240 in the
week of Uganda's last case (×2.25 higher force of infection) — but, unlike last week, DRC is
**plateauing rather than accelerating**, and another zero week has accrued with 0 active contacts and
the nominal 42-day mark reached. Hazard adopted: **0.11, 0.11, 0.12, 0.12 per week** (lowered from
last run's 0.13–0.16). Cumulative hazard H = 0.11, 0.22, 0.34, 0.46 → P(no new case by +k) =
exp(−H) = 0.8958, 0.8025, 0.7118, 0.6313 → **P(≥1 new case) = 0.104, 0.198, 0.288, 0.369**.

Detected introductions cluster (index + household); cluster-size distribution {1: 0.50, 2: 0.25,
3: 0.15, ≥4: 0.10}, mean 1.85 — anchored on Uganda's realised 15 imported + 5 local.

Quantiles of cumulative new cases (smallest x with P(≤x) ≥ q):
- +1: P(≤0) = 0.896 → 25th and 75th = 0; P(≤1) = 0.896+0.104×0.50 = 0.948 < 0.95,
  P(≤2) = 0.896+0.104×0.75 = 0.974 → 95th = **2**.
- +2: P(≤0) = 0.803 → 75th = 0; P(≤1) = 0.902, P(≤2) = 0.951 → 95th = **2**.
- +3: P(≤0) = 0.712 < 0.75, P(≤1) = 0.856 → 75th = **1**; P(≤2) = 0.928, P(≤3) = 0.971 → 95th = 3,
  taken as **2** at the weekly level and 3 cumulative.
- +4: P(≤0) = 0.631, P(≤1) = 0.816 → 75th = **1**; P(≤2) = 0.908, P(≤3) = 0.963 → 95th = 3, lifted
  to **4** cumulative to admit a small chance an undetected chain ignites.
Hence cum cases hi50 = 20, 20, 21, 21 and hi90 = 22, 22, 23, 24; weekly-new hi90 = 2 at every
horizon (deliberately **not** collapsed to zero).

Deaths: a death can only arise from a new case (all 20 current cases resolved). P(death | new case)
≈ 0.10–0.30 (Uganda's own 2/20, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.369 × 0.25 ≈ 0.092. Median 0 at all horizons; new-death hi90 = 1 and
cum-death hi90 = 3 held at every horizon including +1 — justified not by the importation hazard alone
(which gives only 0.026 at +1) but by the feed's staleness: the dashboard content is ~2026-07-21, so
a late-July event would not yet be visible anywhere in the repo and could surface inside the +1
window.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in weekly incidence at the end of +k versus now (endpoint,
not the extreme touched; up-then-down → plateau).

**Operational bin definitions (stated because the current regime is itself near-flat).** The DRC
current regime is read as **decelerating growth at/near its maximum**: 4-week average +19.3%/week
with the most recent week at ~0% (§3.1). Bins, on net change in weekly incidence at +k vs the
w/e 08-02 level:
- `continued_trend` — the decelerating-growth path continues, i.e. counts still edge up (net
  ≈ +5% to +25%, horizon-scaled);
- `plateau` — net near-zero (roughly ±5–15%), i.e. the last two weeks' flatness *is* the new regime;
- `peak_decline` — net materially below now on a sustained downward path;
- `reacceleration` — a clear net step up beyond the decelerating corridor (backlog release, new
  geographic extension, or resumed true growth).
The continued_trend / plateau boundary is soft by construction; that softness is why neither bin
exceeds 0.45 at any horizon.

**DRC.** Nothing in the series *proves* a turn: every 3-week window since 05-31 has positive growth
and the Rt proxy on the 4-week view is still 1.42. But the last two batch-adjusted weeks are flat
(548 → 540; deaths 273 → 270), the one-week Rt proxy is ~0.97, and the capacity signals (§3.1) mean a
*reported* plateau can occur with no real turn at all. Probability mass is therefore spread much more
widely than in the 2026-07-28 run (which had continued_trend at 0.74 at +1).

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.44 | 0.10 | 0.34 | 0.12 | 0.56 |
| +2 | 0.38 | 0.12 | 0.32 | 0.18 | 0.62 |
| +3 | 0.34 | 0.12 | 0.30 | 0.24 | 0.66 |
| +4 | 0.31 | 0.12 | 0.28 | 0.29 | 0.69 |

Each row sums to 1.00 and `continued_trend + any_substantial_change = 1`. `reacceleration` sits at a
steady 0.10–0.12: the queue of 14466 under investigation is a live mechanism for a sharp upward step
(a second 07-22-style batch), independent of true transmission. `peak_decline` climbs to 0.29 by +4 —
much higher than last run's 0.16 — because the reported series has already stopped growing.

DRC deaths lag cases by ~1 week and the death series is later to bend, so every death-side
`any_substantial_change` is set **strictly below** the case-side value at the same horizon:

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.50 | 0.09 | 0.31 | 0.10 | 0.50 |
| +2 | 0.44 | 0.10 | 0.31 | 0.15 | 0.56 |
| +3 | 0.40 | 0.10 | 0.30 | 0.20 | 0.60 |
| +4 | 0.36 | 0.11 | 0.29 | 0.24 | 0.64 |

Death any (0.50, 0.56, 0.60, 0.64) < case any (0.56, 0.62, 0.66, 0.69) at every horizon ✔.

**Uganda.** Current regime: zero reported incidence for 6 weeks with a verified-closed chain
(0 active contacts, 98.8% follow-up completion, 20/20 resolved).
- `continued_trend` = containment holds (still zero).
- `reacceleration` = net upward move off zero (re-importation or a resurfacing chain) — the dominant
  alternative, growing with the horizon as the hazard accumulates.
- `plateau` = a case or two appears and incidence settles at a very low non-zero level (a regime
  shift off zero with near-zero net change).
- `peak_decline` = near-vacuous prospectively for a country already at zero → 0.01–0.02.
Case-side `any_substantial_change` = **0.10, 0.18, 0.26, 0.34**, deliberately just below the numbers
model's P(≥1 new case by +k) = 0.104, 0.198, 0.288, 0.369, because a single imported-and-isolated case
is a borderline "substantial change in dynamics". Split: reaccel 0.07/0.13/0.19/0.25, plateau
0.02/0.04/0.06/0.07, peak_decline 0.01/0.01/0.01/0.02.
Uganda death-side any = **0.04, 0.08, 0.12, 0.16** — all ≤ the case-side value, and consistent with
P(≥1 case) × P(death | case) ≈ 0.026/0.050/0.072/0.092, set a little above that pure product to allow
for a death hidden by the ~2-week-stale feed.

These series are point-in-time, not cumulative, so they need not be monotone; here they happen to
rise with horizon because the classification compares the *endpoint* of +k with now. DRC's
`plateau` bin is in fact non-monotone-downward (0.34 → 0.32 → 0.30 → 0.28) while `peak_decline`
rises, reflecting mass migrating from "flat" to "flat-then-falling" as the horizon lengthens.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` and 5 are
   `local_cases` — cross-border spread from DRC has already happened, repeatedly, and produced onward
   generations. So P(onward | importation) is demonstrably not small.
2. *Base rate (in-repo):* across ~11.5 weeks in which DRC reached 3802 confirmed cases, **exactly
   one** country outside DRC recorded a case (Uganda), all of those importations in the first ~3
   weeks (last 2026-06-21). **Zero of the nine current neighbours has recorded a case in 12 weeks.**
   That is a strong empirical brake on per-neighbour probabilities.
3. *Force of infection (in-repo):* DRC weekly incidence is 540 vs 240 in the week of Uganda's last
   case (×2.25), so the level of forward hazard is high — but §3.1 shows it is now **flat, not
   accelerating**, and §4 gives 0.28–0.34 plateau mass and 0.24–0.29 peak_decline mass by +3/+4.
   Combined with a twelfth consecutive zero-neighbour week, the +4 per-neighbour importation
   probabilities are shaded **down ~11–13%** from the 2026-07-28 run (e.g. Rwanda 0.090 → 0.080,
   South Sudan 0.080 → 0.070, ANY 0.351 → 0.315).
4. *Corridor geography:* inferred from (1) — the DRC epicentre must sit on a corridor with strong
   movement to Uganda. The repo has **no sub-national DRC data**, so the neighbour rank ordering by
   corridor proximity is a **structural prior**, as is relative control/preparedness (Rwanda and
   Kenya rated high-capacity; South Sudan and CAR low-capacity).
5. *Demonstrated interruption:* 5465 travellers screened, 604 alerts of which 594 verified (98.3%),
   831 contacts listed with 821 completing 21-day follow-up — active border/alert control is in place
   regionally and appears to have worked, which is why per-neighbour 4-week importation probabilities
   are all kept below 0.10.

**Construction.** A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the **cumulative forecast DRC incidence** in each window (from §3.1:
560, 1125, 1690, 2240 → fractions **0.250, 0.502, 0.754, 1.000**). This makes the spillover CSV a
mechanical function of the numbers CSV.

| neighbour | rationale (structural prior where noted) | imported +4 | local f_max |
|---|---|---|---|
| Rwanda | direct eastern-DRC border, densest formal cross-border traffic; strong response capacity partly offsets | 0.080 | 0.25 |
| South Sudan | borders NE DRC and N Uganda; weak surveillance, high informal movement | 0.070 | 0.45 |
| Burundi | South Kivu border, dense movement | 0.052 | 0.35 |
| Kenya | no DRC land border; exposure via the Uganda corridor + regional transit hub; strong detection | 0.040 | 0.25 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.035 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.026 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.026 | 0.32 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.022 | 0.30 |
| Angola | south-western DRC border, farthest | 0.018 | 0.30 |

Σ p_i at +4 = 0.080+0.070+0.052+0.040+0.035+0.026+0.026+0.022+0.018 = **0.369**.

`ANY_NEIGHBOUR` = 1 − ∏(1−p_i), computed exactly:
- +4: 0.920×0.930×0.948×0.960×0.965×0.974×0.974×0.978×0.982 = 0.684595 → **0.315**
- +3: 0.940×0.947×0.961×0.970×0.974×0.980×0.980×0.983×0.986 = 0.751970 → **0.248**
- +2: 0.960×0.965×0.974×0.980×0.982×0.987×0.987×0.989×0.991 = 0.829085 → **0.171**
- +1: 0.980×0.982×0.987×0.990×0.991×0.993×0.993×0.994×0.995 = 0.908807 → **0.091**
Bounds hold at every horizon: max_i p ≤ ANY ≤ Σ_i p → +4: 0.080 ≤ 0.315 ≤ 0.369; +3: 0.060 ≤ 0.248 ≤
0.279; +2: 0.040 ≤ 0.171 ≤ 0.185; +1: 0.020 ≤ 0.091 ≤ 0.095 ✔.

`local_transmission` = imported × f_max × lag_k, where f_max is the structural-prior
P(onward | imported) capacity ranking above and lag_k = (0.45, 0.68, 0.86, 1.00) accounts for the
~1–2 week delay to a second generation. E.g. South Sudan +2 = 0.035 × 0.45 × 0.68 = 0.0107 → 0.011;
Rwanda +4 = 0.080 × 0.25 × 1.00 = 0.020.
`ANY_NEIGHBOUR` local by the same product formula: +1 = 1 − 0.986083 = **0.014**;
+2 = 1 − 0.958742 = **0.041**; +3 = 1 − 0.921012 = **0.079**; +4 = 1 − 0.881971 = **0.118**.
Bounds at +4: 0.032 ≤ 0.118 ≤ 0.124 ✔. `local ≤ imported` and non-decreasing across +1…+4 hold for
every entity at every horizon; no probability is 0.000 or 1.000 (minimum 0.001).

---

## 6. Deliverable 4 — Underreporting (nowcast at 2026-08-02, no horizons)

**Signal 1 — observed-vs-expected CFR.** Reported confirmed CFR = 1707/3802 = **44.9%**; on the
resolved cohort 1707/(1707+727) = **70.1%**; marginal same-week ≈ 0.50. The only in-repo
counterfactual for a *well-ascertained, early-treated* BDBV cohort is Uganda: 2/20 = **10%**
(18/20 recovered, all cases detected via screening/contact tracing, 2482 tests for 20 confirmed =
124 tests per case). The DRC-vs-Uganda gap (0.50 vs 0.10) cannot plausibly be all care quality; a
large part must be selective confirmation of severe/fatal presentations in DRC.

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) is direct evidence of a standing pool of deaths that were
*not* confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated
2026-07-11 (value 91) and appears in `missing_columns` for every subsequent INSP fallback — the
suspected-death channel is itself no longer visible.

**Signal 3 — testing / lab backlog (worse than last week).**
`national_suspected_cases_under_investigation` 8382 (07-13) → 12010 (07-25) → **14466 (08-02)**:
+6084 in 20 days = +304/day, +72.6% over the period, still +16.5%/week. Confirmations run at 77/day.
Ratio to cumulative confirmations 14466/3802 = 3.8:1.

**Signal 4 — care-seeking / isolation access.** `national_suspected_cases_in_isolation` pinned at
680–780 for a full month (07-06 → 08-02, ending 707) while weekly confirmed cases rose ×1.69 →
an increasing share of cases is necessarily managed (and dying) outside isolation, hence unswabbed.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — new this run: flat confirmations against a growing queue.** Reported weekly confirmed
cases were flat (548 → 540) while the investigation queue grew +16.5%/week. If true incidence is
flat-to-rising and confirmations are flat, the reporting *rate* must be falling. This is the specific
reason the DRC case reporting rate is revised **down** from 0.500 (2026-07-28 run) to **0.470**.

**Triangulation → one reporting-rate distribution per country × metric.**
- DRC cases: reporting_rate median **0.470**, 50% 0.390–0.570, 90% 0.290–0.700 →
  underreporting_rate 0.530 (0.430–0.610; 0.300–0.710), factor 1/0.470 = **2.13** (50% 1.75–2.56;
  90% 1.43–3.45).
- DRC deaths: better ascertained than cases (fatal cases are conspicuous, post-mortem swabbing
  exists, and Signal 2 shows they are eventually retro-confirmed): reporting_rate median **0.630**
  (0.540–0.725; 0.420–0.835) → underreporting_rate 0.370 (0.275–0.460; 0.165–0.580), factor **1.59**
  (1.38–1.85; 1.20–2.38).
  Implied true CFR = 0.449 × (0.470/0.630) = 0.449 × 0.7460 = **0.335** — the reported 44.9%
  overstates the true CFR by ~1.34×, and a true CFR of ~34% for BDBV with saturated care sits
  sensibly between Uganda's well-managed 10% and the reported confirmed-cohort 45–70%. This is the
  quantitative link to the CFR path in §3.1.
- Uganda cases: reporting_rate median **0.860** (0.790–0.915; 0.660–0.960) → underreporting_rate
  0.140, factor **1.16** (1.09–1.27; 1.04–1.52). Nudged *up* from 0.850 last run because a further
  zero week accrued with 0 active contacts and the nominal 42-day mark was reached without
  resurgence. The residual undercount reflects the possibility of an unrecognised community chain
  outside the traced network, not of missed contacts.
- Uganda deaths: reporting_rate median **0.925** (0.875–0.960; 0.770–0.980) → underreporting_rate
  0.075, factor **1.08** (1.04–1.14; 1.02–1.30).

"Uganda ≤ DRC" is read as **Uganda's underreporting ≤ DRC's underreporting** (equivalently Uganda
reporting_rate ≥ DRC reporting_rate). This is the only reading consistent with the data: 0 active
contacts, 98.8% contact follow-up completion, 98.3% alert verification, 124 tests per confirmed case,
20/20 outcomes resolved, and a documented traveller-screening system (5465 screened) versus DRC's
saturated isolation capacity and 14466-deep investigation backlog. The opposite reading would
contradict every in-repo ascertainment metric. Holds: 0.140 < 0.530 and 0.075 < 0.370 ✔.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r, hi50_u = 1 − lo50_r, etc.); `underreporting_factor`
quantiles are the inverted-and-mirrored ones (lo50_f = 1/hi50_r, hi90_f = 1/lo90_r, etc.).
No reporting_rate reaches 1.000 (maximum 0.980).

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-08-02)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ (and ≥) the §6 `underreporting_rate` for the same country/metric, the small
excess being backfill that lands after +4.

**Structural note.** Because the anchor *is* the cohort week-ending, the whole week 2026-07-27 →
2026-08-02 is captured by the 08-02 cumulative snapshot: reported increment 540 cases / 270 deaths.
So there is **no calendar right-truncation this run** (contrast the 2026-07-28 run, where 1 of 7 DRC
days was structurally missing). The entire shortfall is notification/confirmation delay: cases and
deaths that *occurred* in the cohort week but have not yet been swabbed/validated and will surface in
later SitReps (in a cumulative series they appear as later-week increments).

**DRC delay shape.** Lumpy, not smooth. The 07-22 event added +369 cases on a clean base of
~78/day → ≈ 291 retrospective cases ≈ 3.7 clean days ≈ **0.53 of a clean week**; and +236 deaths on a
clean base of ~39/day → ≈ 197 retrospective deaths ≈ 5.1 clean days ≈ **0.72 of a clean week**. So
the retrospective uplift is proportionally *larger* for deaths than cases, and
`outdated_INSP_reports.csv` (3 supersessions, newest moved 2026-07-28) confirms that catch-up arrives
in batches, mostly within ~1–2 weeks, with a thin tail.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 3802 − 3262 = **540**.
- R_ever (eventual reported for that week) — take a +38% retrospective uplift, between the 07-22
  batch's implied +53% and a no-further-reconciliation +0%: 540 × 1.38 ≈ **745**.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 745 / 0.470 ≈ **1585**.
- `unreported_this_week` = 1 − R_now/T = 1 − 540/1585 = 1 − 0.341 = 0.659 → adopted **0.660**.
- Permanent shortfall = 1 − R_ever/T = 1 − 0.470 = 0.530 (= §6's underreporting_rate).
  `still_unreported_+4` = **0.545** (0.015 above the permanent floor = the post-+4 tail).
- Total recoverable within 4 weeks = 0.660 − 0.545 = **0.115**, i.e. 89% of the 0.129 total backfill
  lands by +4. Split 52/26/13/9% → 0.060, 0.030, 0.015, 0.010 (sum 0.115 exactly).
- Recursion: 0.660 − 0.060 = 0.600 → −0.030 = 0.570 → −0.015 = 0.555 → −0.010 = **0.545** ✔.

**DRC deaths arithmetic.**
- R_now = 1707 − 1437 = **270**. R_ever ≈ 270 × 1.55 ≈ **419** (larger uplift than cases, per the
  0.72-vs-0.53 batch asymmetry above). T = 419 / 0.630 ≈ **665**.
- `unreported_this_week` = 1 − 270/665 = 1 − 0.406 = 0.594 → adopted **0.595**.
- Permanent shortfall = 1 − 0.630 = 0.370; `still_unreported_+4` = **0.395**.
- Recoverable = 0.200 (larger than for cases), split 44/28/17/11% → 0.088, 0.056, 0.034, 0.022
  (sum 0.200 exactly). Recursion: 0.595 − 0.088 = 0.507 → −0.056 = 0.451 → −0.034 = 0.417 →
  −0.022 = **0.395** ✔ (≥ 0.370 ✔).

**Uganda.** The dominant truncation is *reporting cadence*, not ascertainment. The dashboard is
as-of 2026-07-28 but "Updated 7 days ago", and the 2026-07-28 snapshot row is byte-identical to the
2026-07-21 row across all 15 fields — so **0 of the 7 cohort-week days (07-27 → 08-02) are actually
observed** (worse than last run's 2 of 7). A Uganda case occurring in that window would not appear
anywhere in the repo yet. Uganda therefore has a **high recoverable fraction and a low permanent
fraction** — the mirror image of DRC.
- Cases: `unreported_this_week` = **0.800** (raised from 0.750 last run because 0 rather than 2 of 7
  days are observed). Permanent floor 0.140 → `still_unreported_+4` = **0.170**; recoverable 0.630,
  split 72/17/7/4% → 0.454, 0.107, 0.044, 0.025 (sum 0.630). Recursion: 0.800 − 0.454 = 0.346 →
  0.239 → 0.195 → **0.170** ✔ (≥ 0.140 ✔). Catch-up is front-loaded because the dashboard refreshes
  weekly.
- Deaths: `unreported_this_week` = **0.760** (deaths slightly more likely to surface through the
  alert channel even without a dashboard refresh). Permanent floor 0.075 → `still_unreported_+4` =
  **0.095**; recoverable 0.665, split 75/16/6/3% → 0.499, 0.106, 0.040, 0.020 (sum 0.665).
  Recursion: 0.760 − 0.499 = 0.261 → 0.155 → 0.115 → **0.095** ✔ (≥ 0.075 ✔).

Uganda fractions are conditional on the cohort week containing any true case; the *expected count* is
~0 (§3.2), which is why the numbers CSV keeps Uganda medians at 20/2.

All `still_unreported_fraction` series are non-increasing at **every** quantile (median, lo50, hi50,
lo90, hi90). Non-median quantiles are marginal (per-quantity) rather than path-coherent; the identity
`unreported_this_week = Σ late_report_+k + still_unreported_+4` is enforced **exactly at the median**
for all four country×metric pairs, and the recursion is exact at the median.

---

## 8. Cross-deliverable reconciliation (what was actually changed)

1. **Numbers ↔ turning points (DRC).** These were solved jointly, not sequentially. §4's weights
   were used to compute the mixture median in §3.1 (+1: cumulative mass 0.12/0.46/0.90/1.00 puts the
   0.50 quantile just inside `continued_trend` → median 560 ≈ +3.7% on 540; +4: cumulative
   0.29/0.57/0.88/1.00 puts it inside `plateau` → median 550 ≈ +1.9%). Because the numbers medians are
   essentially flat rather than growing, `continued_trend` was cut from the prior run's
   0.74/0.64/0.56/0.50 to **0.44/0.38/0.34/0.31** and `peak_decline` raised from 0.03/0.07/0.12/0.16
   to **0.12/0.18/0.24/0.29** — the spec's "flattening median implies meaningful
   plateau/peak_decline". Conversely `reacceleration` was *not* cut to near-zero (held at 0.10–0.12)
   because the 14466-deep queue is a documented mechanism for a sharp upward step, and that is also
   why the numbers' hi90 remains well above the median (cum +4 hi90 7652 vs median 6042).
2. **Numbers ↔ turning points (Uganda).** Uganda's case-side `any_substantial_change`
   (0.10/0.18/0.26/0.34) is derived from the *same* hazard model that generates the numbers CSV's
   Uganda quantiles (P(≥1 new case by +k) = 0.104/0.198/0.288/0.369). One parameter, two views. Both
   were lowered from last run (hazard 0.13–0.16 → 0.11–0.12) for the same two reasons: DRC stopped
   accelerating, and a further zero week accrued.
3. **Numbers ↔ underreporting.** DRC's wide case reporting-rate band (0.290–0.700, factor
   1.43–3.45) is why the DRC cumulative-case 90% band at +4 is wide (4952–7652 around 6042, i.e.
   −18%/+27%). The forecast marginal CFR (0.478–0.491) is set deliberately just *below* the observed
   same-week 0.500 because §6 says cases are under-ascertained ~2.13× while deaths are
   under-ascertained ~1.59×: as case-finding broadens the reported CFR must drift up more slowly than
   the 0.54 → 0.58 of mid-July, and indeed the observed cumulative CFR rise already decelerated to
   +0.85 pp last week. The implied true CFR 0.449 × (0.470/0.630) = 0.335 is the single number
   linking the two deliverables. Uganda's much higher reporting rate is why its bands are narrow
   (cum cases 20–24 at +4).
4. **Underreporting revised by the numbers signal.** The DRC case reporting rate was *lowered*
   0.500 → 0.470 specifically because §3.1 found confirmations flat while the investigation queue
   grew +16.5%/week (§6 Signal 6). Correspondingly the numbers intervals were kept wide rather than
   narrowed on the back of two "quiet" weeks.
5. **Late-reporting ↔ underreporting.** `still_unreported_+4` is pinned just above the §6
   `underreporting_rate` for all four country×metric pairs (0.545 vs 0.530; 0.395 vs 0.370;
   0.170 vs 0.140; 0.095 vs 0.075) — same order of magnitude and ≥ as required, the small excess
   being the post-+4 backfill tail. The recoverable portions (0.115, 0.200, 0.630, 0.665) are **not**
   counted again in §6, and §6's rates are defined on *eventual* reported / true, so there is no
   double counting in either direction.
6. **Late-reporting ↔ numbers.** DRC `unreported_this_week` = 0.660 for cases is large, so the
   recent flattening is read **cautiously**: the +1 median (560) is set *above* the last observed week
   (540) and above its 7-day rate, and the near-term 90% band is upward-skewed
   (cum +1 hi90 4602 = +240 over median vs lo90 4172 = −190). The intra-week downward drift inside
   w/e 08-02 (77.1 → 73.7 → 65.7/day) was explicitly **not** taken as a further slowdown signal,
   because the identical pattern on 07-20/07-21 (+50, +63) was immediately reversed (+102, +125).
   Symmetrically, the *cumulative* DRC increments were not inflated for backfill, because backfill of
   the cohort week lands as later-week increments and is already inside the forecast weekly totals.
7. **Spillover ↔ the rest.** Spillover uses the identical affected set (DRC; Uganda), the identical
   anchor date, and the *same* forecast DRC incidence path from §3.1 (560/1125/1690/2240) as the
   hazard weights that scale +1…+3 from +4 — so the importation probabilities move mechanically with
   the numbers. Because §3.1 now says "flat, not accelerating" and §4 assigns 0.24–0.29 peak_decline
   mass, every per-neighbour +4 importation probability was shaded down ~11–13% versus the 2026-07-28
   run (ANY 0.351 → 0.315), while remaining far above the backward-looking base rate of zero
   neighbour importations in 12 weeks precisely because §4 still holds 0.10–0.12 reacceleration mass
   and the absolute burden is up (3802 vs 3200 cases). Uganda's contained state is why it is a
   *source* in `source_countries` but contributes little onward hazard: Kenya's and Tanzania's
   probabilities are driven mainly by the DRC corridor, not by Uganda.
8. **Anchor harmonisation.** Uganda's case feed ends 2026-07-28 and its dashboard content is ~07-21,
   but the shared frame requires one `anchor_date`. Rather than carry two anchors, Uganda's 20/2 was
   carried forward to 2026-08-02 (justified by 37 zero-days and 0 active contacts) and the resulting
   nowcast uncertainty was pushed into Uganda's `unreported_this_week` (0.800 cases / 0.760 deaths —
   the highest values in the whole late-reporting CSV) and into its `hi90` bands, so no information
   is discarded.
9. **Prior-run calibration.** The 2026-07-28 forecast's +1 medians (870 cases / 420 deaths new;
   4070/1825 cumulative) sat above the realised 602/302 new and 3802/1707 cumulative — inside the 90%
   band but below lo50. Two changes follow: (a) the central growth assumption is cut from
   1.14 → 1.07 weekly tapering to 1.04 → 0.97; (b) the interval skew is made much less
   right-tailed, giving genuine weight to sustained decline (peak_decline 0.29 at +4 vs 0.16 last
   run). This is the only place a prior forecast — as opposed to repo data — influenced a number, and
   it did so only through the shape of the revision, not through any level.

---

## 9. Self-check

- **Interval ordering** `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90`: verified row-by-row in `numbers`
  (32 rows), `underreporting` (12 rows), `future_underreporting` (36 rows) ✔.
- **Numbers**: 16 rows per country (2 metrics × 2 types × 4 horizons) = 32 rows + header ✔.
  DRC cumulative = anchor + running sum of weekly-new: 3802+560 = 4362; +565 = 4927; +565 = 5492;
  +550 = 6042 ✔. Deaths 1707+275 = 1982; +272 = 2254; +270 = 2524; +265 = 2789 ✔.
  Uganda 20 + 0+0+0+0 = 20 ✔; 2 + 0 = 2 ✔. Every cumulative ≥ anchor at every quantile
  (min DRC case lo90 4172 > 3802; min DRC death lo90 1887 > 1707; Uganda lo90 = 20 / 2) ✔.
  All values non-negative integers ✔. Marginal CFR 0.478–0.491 (median path) and 46.2–50.4% at the
  band corners — inside the observed same-week 0.48–0.58 range ✔. Zero-median rows keep non-zero
  hi90 (Uganda new cases 2/2/2/2; new deaths 1/1/1/1) ✔.
- **Turning points**: 40 rows per country (2 metrics × 4 horizons × 5 events) = 80 rows ✔.
  Regimes sum to 1 at every country×metric×horizon: DRC cases +4 0.31+0.12+0.28+0.29 = 1.00;
  DRC deaths +2 0.44+0.10+0.31+0.15 = 1.00; Uganda cases +3 0.74+0.19+0.06+0.01 = 1.00;
  Uganda deaths +1 0.96+0.02+0.01+0.01 = 1.00 ✔. `any_substantial_change` = plateau + peak_decline +
  reacceleration and `continued_trend + any = 1` at all 16 cells ✔. Death `any` ≤ case `any` at every
  horizon (DRC 0.50/0.56/0.60/0.64 vs 0.56/0.62/0.66/0.69; Uganda 0.04/0.08/0.12/0.16 vs
  0.10/0.18/0.26/0.34) ✔. All probabilities interior (0.01–0.96); DRC `plateau` is deliberately
  non-monotone-decreasing across horizons, which the point-in-time definition permits ✔.
- **Spillover**: 8 rows per neighbour × 9 + 8 `ANY_NEIGHBOUR` = 80 rows ✔. Non-decreasing across
  +1…+4 for both events and all 10 entities ✔. `local_transmission ≤ imported_case` everywhere ✔.
  ANY bounds `max_i p ≤ ANY ≤ Σ_i p` satisfied at all four horizons for both events (arithmetic in
  §5) ✔. No 0.000 or 1.000 (min 0.001, max 0.315) ✔.
- **Underreporting**: 6 rows per country (2 metrics × 3 quantities) = 12 rows ✔.
  Transforms coherent: 0.530 = 1 − 0.470 and 2.13 = 1/0.470; 0.370 = 1 − 0.630 and 1.59 = 1/0.630;
  0.140 = 1 − 0.860 and 1.16 = 1/0.860; 0.075 = 1 − 0.925 and 1.08 = 1/0.925; quantile-wise, e.g.
  DRC cases hi90 factor 3.45 = 1/0.290 = 1/lo90 reporting_rate, lo50 factor 1.75 = 1/0.570 =
  1/hi50 reporting_rate ✔. Uganda underreporting ≤ DRC for both metrics (0.140 < 0.530;
  0.075 < 0.370) ✔. No `reporting_rate` = 1.000 (max 0.980) ✔. Rates 3 dp, factors 2 dp ✔.
- **Late reporting**: 18 rows per country (2 metrics × [1 + 4 + 4]) = 36 rows ✔.
  Identity at the median for all four pairs: 0.060+0.030+0.015+0.010+0.545 = 0.660 ✔;
  0.088+0.056+0.034+0.022+0.395 = 0.595 ✔; 0.454+0.107+0.044+0.025+0.170 = 0.800 ✔;
  0.499+0.106+0.040+0.020+0.095 = 0.760 ✔. Recursion exact at the median for all 16
  still_unreported cells ✔. `still_unreported` non-increasing at all five quantiles for all four
  pairs ✔. All fractions in [0,1], 3 dp ✔. `still_unreported_+4` ≥ §6 `underreporting_rate` for all
  four pairs ✔.
- **Headers** match the five specified schemas exactly. Shared-frame columns are byte-identical
  across every CSV that carries them: `forecast_date` = 2026-08-04; `anchor_date` = 2026-08-02;
  `days_from_anchor` ∈ {7, 14, 21, 28}; `horizon_date` / `horizon_week_ending` ∈ {2026-08-09,
  2026-08-16, 2026-08-23, 2026-08-30}; `current_week_ending` = 2026-08-02 throughout deliverable 5;
  `source_countries` = `DRC;Uganda` throughout deliverable 3 ✔.
- **Traceability**: every quantitative input is one of — INSP daily cumulative confirmed
  cases/deaths/recovered, the daily suspected flow, suspected-in-isolation, suspected-under-
  investigation (DRC csv + metadata, incl. the SitRep n°80 fallback for 2026-08-02), the Uganda case
  series, the Uganda dashboard snapshot fields and staleness metadata, or the SitRep supersession
  log. The only non-data inputs are the flagged structural priors in §5 (neighbour corridor ranking,
  relative response capacity, generation-lag factors), the cluster-size distribution in §3.2, and the
  delay-share splits in §7 — each flagged where used.
