# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-08-25

One shared frame, five reconciled deliverables. Every figure is derived by hand from the in-repo
files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits) are explicitly flagged as
**structural priors**.

**Headline change vs the 2026-08-18 prior: growth has stalled. The central path is now a high
plateau, not continued growth.** Batch-adjusted weekly confirmed cases read 548 (w/e 07-26) → 540
(08-02) → 579 (08-09) → **640 (08-16, now complete)** → **~615 (08-23, from 5 observed days)**. The
daily confirmation rate went 77.1 → 82.7 → **91.4** → **87.9**. Weekly confirmed deaths 273 → 270 →
304 → **362** → **~312**; daily death rate 38.6 → 43.4 → 51.7 → **44.6**. Both series posted their
**first negative week-on-week ratio of the outbreak** (cases 0.962, deaths 0.862). The 3-week case
trend is +4.5%/week and the 4-week trend +2.9%/week, against +12.8%/week last run — an Rt proxy of
~1.06–1.09 versus 1.27 a week ago. This is *not* called as a peak-and-decline: `national_suspected_
cases_in_isolation` hit **837 on 2026-08-19, the highest value in the entire series**, i.e. more
suspects are being held than ever while confirmations flatten — the signature of a confirmation
ceiling rather than of falling transmission. The adopted median is therefore **flat** (daily rate
87.5 → 89.2 over four weeks, +1.9% net), with the turning-point CSV moving mass out of
`continued_trend` into `plateau`/`peak_decline`, and DRC reporting rates revised **down** again.

**Prior-run calibration check.** The 2026-08-18 forecast's +1 (w/e 2026-08-23, 8-day interval
08-16→08-23, anchor 08-15 = 4945/2325) medians were **805** new cases → cumulative 5750, 50%
[5625, 5885], and **440** new deaths → cumulative 2765, 50% [2695, 2840]
(`forecasts/all/numbers/2026-08-18.csv`). Realised: cases 08-16→08-21 = 5458 − 4945 = 513 over
6 days = 85.5/day; adding the two unpublished days at their day-of-week factors (Sat 1.11, Sun 0.94 —
derivation in §3.1) gives ≈ 513 + 95 + 80 = **688** new cases → cumulative ≈ 5633, which lands just
inside `lo50` (5625). Deaths 08-16→08-22 = 2642 − 2325 = 317 over 7 days = 45.3/day; adding Sunday
08-23 at 0.94× gives ≈ **360** → cumulative ≈ 2685, marginally *below* `lo50` (2695) but well inside
the 90% band. So the last run **over-forecast by ~15% on cases and ~18% on deaths**; two of the last
three runs over-forecast growth. The operational lesson written into this run: the +12.8%/week
extrapolation was too aggressive, and the growth-rate decay assumed last run (1.08/1.06/1.04/1.01)
should have started nearer 1.02.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-08-22** (92 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-08-20** for cases (5375), deaths (2557), recovered (1167) and in-isolation (737); direct-INSP gap fallbacks documented for **08-16 (n°94), 08-18 (n°96), 08-21 (n°99), 08-22 (n°100)**, plus the older 08-12/13/14 (n°90/91/92), 08-05 (n°83), 08-06 (n°84) and 07-12/14/21/24 fallbacks. `national_cumulative_suspected_cases` and `..._under_investigation` still stale at **2026-08-04** (270; 13393); `national_cumulative_suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative 20 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, inbound 2105 / outbound 1714. **One field moved between the two snapshots: `total_persons_tested` 2482 → 3525** (+42%) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 28 days ago"** (was 21 last run), `case_series_end` 2026-07-28, `case_series_rows` 66, `latest_total_persons_tested` 3525 → the Uganda feed has now not refreshed for **four weeks** |
| `data/processed/outdated_INSP_reports.csv` | 3 logged SitRep supersessions (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), newest moved 2026-07-28 — retrospective restatement is a documented feature of this series |
| `reasoning/2026-08-18_all-forecast.md` | Prior companion, used as a prior and a calibration check, not copied |
| `forecasts/all/numbers/2026-08-18.csv` | Prior +1 quantiles, scored against the realised 08-21/08-22 observations (headline above) |
| `forecasts/all/underreporting/2026-08-18.csv`, `forecasts/all/spread/2026-08-18.csv` | Prior nowcast levels and prior per-neighbour +4 importation probabilities, used as the base that this run rescales |

**Basis for all case/death forecasts: reported CONFIRMED counts** (DRC
`national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda `cumulative_confirmed_cases` /
`cumulative_deaths`). Suspected counts, isolation occupancy and the investigation backlog are used
only as ascertainment/capacity signals and are never added to the forecast target.

**Authority ordering and disagreements resolved.**

1. **Four of the last seven DRC rows are column-mislabelled or partial; each is repaired by forced
   monotone bracketing against the clean mirror rows (08-17, 08-19, 08-20).** The clean bracket is
   cases 5105 (08-17) < ? < 5290 (08-19) < 5375 (08-20); deaths 2420 (08-17) < ? < 2516 (08-19) <
   2557 (08-20); recovered 1091 (08-17) < ? < 1152 (08-19) < 1167 (08-20).
   - **08-16** (n°94): grid carries cases 5021, recovered 1061, deaths absent. 4945 < 5021 < 5105 ✔
     and 1040 < 1061 < 1091 ✔ → both labels correct; **deaths at 08-16 are missing** and are
     interpolated as 2325 + (2420 − 2325)/2 = 2325 + 47.5 → **2373** for the weekly split only.
   - **08-18** (n°96): grid carries cases 5208 and "recovered" 2476. 2476 cannot be recovered
     (1091 → 1152 brackets it out) but sits exactly inside the death bracket 2420 → 2516, and no
     other candidate exists → **2476 is deaths**. Cases 5105 < 5208 < 5290 ✔.
   - **08-21** (n°99): grid carries "cases" 2606 and "recovered" 5458. 2606 cannot be cases
     (cumulative cannot fall from 5375) and cannot be recovered (1167 → 1200); 5458 cannot be
     recovered and cannot be deaths (2557 → 2642). The **only** consistent assignment is
     **cases = 5458, deaths = 2606** (5375 < 5458; 2557 < 2606 < 2642 ✔).
   - **08-22** (n°100): grid carries "cases" 2642 and recovered 1200. 2642 cannot be cases
     (< 5458) but follows deaths 2606 monotonically; 1200 follows recovered 1167 ✔ → **deaths = 2642,
     recovered = 1200, cases missing.**
   - Consequence: the **last date with BOTH a reliable case and a reliable death count is
     2026-08-21**. The 08-22 death reading (2642) is used in the delay/CFR arithmetic and is noted as
     an already-observed part of the +1 window, but it cannot serve as a shared anchor.
2. The earlier defective rows remain excluded/repaired as in the prior run: **08-12/08-13/08-14**
   cases only (4665/4727/4843; the 634/749/777 "deaths" and 2184/2214/2272 "recovered" are
   discarded); **08-06** unusable (cases "5", deaths "53"); **08-05** carries only the investigation
   queue (14673); **08-08** treated as a partial/draft (its +236-over-4-days is corrected by the
   +172 posted on 08-09).
3. **Anchor source: direct INSP SitRep n°99 (2026-08-21) beats the GitHub mirror (2026-08-20).** Both
   are INSP-derived; the mirror simply lags by one to two days. The 08-21 reassignment is forced (§1.1)
   and is corroborated on both sides by 08-20 and 08-22.
4. There are no aggregator series in the repo, so no WHO-vs-aggregator reconciliation is needed;
   INSP/INRB (DRC) and the Uganda MoH dashboard are the only sources.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-08-25** (run context). Date arithmetic: 2024-01-01 was a Monday; 2024 is a
  leap year (366 d) → 2025-01-01 = Wednesday; 2025 has 365 d → **2026-01-01 = Thursday**.
  doy(2026-08-25) = 212 + 25 = 237; (237−1) mod 7 = 236 mod 7 = 5 → Thu+5 = **Tuesday** ✔ (matches
  the prior run, which had 2026-08-18 as a Tuesday).
- **Week-ending day = Sunday — verified again.** doy(2026-08-23) = 235; 234 mod 7 = 3 → Thu+3 =
  **Sunday** ✔. doy(2026-08-21) = 233; 232 mod 7 = 1 → **Friday** ✔. doy(2026-08-22) = 234 →
  **Saturday** ✔. The INSP series' Sundays 05-17, 05-24, 05-31, 06-07, 06-14, 06-21, 07-05, 07-12,
  07-19, 07-26, 08-02, 08-09, **08-16** are all present (only 06-28 missing); 08-23 is the first
  Sunday not yet in the feed.
- **Affected countries = DRC, Uganda.** Uganda's chain is contained but not formally closed in any
  repo file, so it stays in the affected set ("a contained-but-not-closed chain still counts").
  Evidence: last new case **2026-06-21**; 37 consecutive `new_confirmed_cases = 0` days to the feed
  end 2026-07-28; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recovered +
  2 deaths = 20 = all cases resolved; 821/831 contacts completed 21-day follow-up. The nominal 42-day
  clock from 2026-06-21 expired 2026-08-02 and **65 days** have now elapsed, but no repo file records
  a declaration, so Uganda is retained with a further-reduced hazard (§3.2). No medevac-only country
  appears in the data, so none is excluded on that ground.
- `anchor_date` = **2026-08-21** — the latest date carrying reliable cumulative confirmed cases *and*
  deaths (single shared value across all five CSVs).
  - DRC anchor: **5458 confirmed cases, 2606 confirmed deaths** (INSP SitRep n°99, 2026-08-21, after
    the forced column reassignment of §1.1).
  - Uganda anchor: **20 confirmed cases, 2 deaths**, carried forward from the 2026-07-28 feed end.
    The 24 days of carry-forward uncertainty is priced into Uganda's `unreported_this_week` (§7 — the
    largest values in that CSV) and its `hi90` bands (§3.2), not hidden.
- Horizons = the next four **Sunday** week-endings on/after 2026-08-25. 2026-08-23 falls *before* the
  forecast date and is therefore not a horizon; it is the late-reporting cohort week instead.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +0 | 2026-08-21 (= anchor) | 0 | — | — |
| +1 | 2026-08-30 | 9 | 08-22 → 08-30 | **9 days** |
| +2 | 2026-09-06 | 16 | 08-31 → 09-06 | 7 days |
| +3 | 2026-09-13 | 23 | 09-07 → 09-13 | 7 days |
| +4 | 2026-09-20 | 30 | 09-14 → 09-20 | 7 days |

  Day-of-week checks: doy(08-30) = 242, 241 mod 7 = 3 → Sunday ✔; doy(09-06) = 249, 248 mod 7 = 3 ✔;
  doy(09-13) = 256, 255 mod 7 = 3 ✔; doy(09-20) = 263, 262 mod 7 = 3 ✔. days_from_anchor =
  242−233 = 9, 249−233 = 16, 256−233 = 23, 263−233 = 30 ✔.
  Because the anchor (Friday 08-21) is not a week-ending, the **+1 interval is 9 days** and its `new`
  value is that 9-day increment (it absorbs the two unpublished cohort-week days 08-22 and 08-23).
  All daily-rate arithmetic below is done per day and only then multiplied out.
- `current_week_ending` (late-reporting cohort) = **2026-08-23** — the most recent reporting week
  (Mon 2026-08-17 → Sun 2026-08-23). For **cases 5 of 7 days are observed** (08-17…08-21; 08-22's
  case value is missing from SitRep n°100 and 08-23 is unpublished); for **deaths 6 of 7 days**
  (08-17…08-22). See §7.
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries: **Republic of the
  Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya**,
  plus the `ANY_NEIGHBOUR` aggregate.
- **No BDBV vaccine or therapeutic efficacy is assumed in-window** (nothing in the repo indicates
  any), so no pharmaceutical-driven decline is built into any median. The deceleration described
  below is attributed to response scale-up, case-management throughput and a confirmation ceiling —
  all evidenced in the repo — not to pharmaceuticals.

---

## 3. Deliverable 1 — Numbers

### 3.1 DRC: weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns (06-28 missing → mean of 06-27 = 1274
and 06-29 = 1333 → 1304 cases; deaths mean of 360 and 399 → 380. 08-16 deaths missing → interpolated
2373, §1.1):

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | new deaths / new cases |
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
| 2026-07-26 | 3262 | 839 raw / **548** batch-adj | 1437 | 470 raw / **273** adj | 0.498 adj |
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| 2026-08-16 | 5021 | **640** | 2373\* | **362** | 0.566 |
| 2026-08-23 | *5458 @08-21* | **437 in 5 d → ~615** | *2642 @08-22* | **269 in 6 d → ~312** | 0.507 |

\* interpolated. Last row is the partial cohort week (§7).

**Daily arithmetic for the cohort week (the new evidence).**
- 08-16 +76, 08-17 +84, 08-18 +103, 08-19 +82, 08-20 +85, 08-21 +83 (cases).
- Cohort week so far (08-17…08-21, Mon–Fri): 5458 − 5021 = **437** → 437/5 = **87.4/day**.
- No single-day spike inside those five days (84, 103, 82, 85, 83; max/mean = 1.18) → **this is not a
  batch release**, unlike 07-22 (max/mean ≈ 5).
- Deaths: 08-17 +47, 08-18 +56, 08-19 +40, 08-20 +41, 08-21 +49, 08-22 +36. Cohort so far
  (08-17…08-22, 6 d): 2642 − 2373 = **269** → **44.83/day**; max/mean = 1.25, again no batch.

**Day-of-week factors (derived, used to complete the cohort week).** For each Sunday in the series,
its own increment divided by the mean daily rate of the week it closes: 07-05 63/45.7 = 1.38,
07-12 37/48.4 = 0.76, 07-19 79/65.7 = 1.20, 07-26 62/78.3 = 0.79, 08-02 54/77.1 = 0.70,
08-16 76/91.4 = 0.83 (08-09 excluded — contaminated by the 08-08 draft correction). Mean = 5.66/6 =
**0.94 for Sunday**. Same computation for Saturdays: 07-04 33/45.7 = 0.72, 07-11 53/48.4 = 1.10,
07-18 77/65.7 = 1.17, 07-25 125/78.3 = 1.60, 08-01 74/77.1 = 0.96, 08-15 102/91.4 = 1.12 → mean
6.67/6 = **1.11 for Saturday**.
- Cases, calendar-complete w/e 08-23: the five observed Mon–Fri days carry factor weight
  7 − 1.11 − 0.94 = 4.95 → week mean m = 437/4.95 = 88.3/day → week total 7m = **618**. Simple
  ×7/5 = 612. Adopted **615** (midpoint) → 615/7 = **87.9/day**.
- Deaths, calendar-complete: the six observed days carry weight 7 − 0.94 = 6.06 → m = 269/6.06 =
  44.4/day → week total **311**. Simple ×7/6 = 314. Adopted **312** → **44.6/day**.

**Growth — the central finding.**
- Daily case rate by week: 78.3 (07-26 adj) → 77.14 (08-02) → 82.71 (08-09) → **91.43 (08-16)** →
  **87.9 (08-23)**. Week-on-week ratios 0.985, 1.072, **1.105**, **0.962** — the **first negative
  ratio of the outbreak**.
- Daily death rate: 39.0 → 38.57 → 43.43 → **51.71** → **44.6**. Ratios 0.989, 1.126, 1.191,
  **0.862**.
- 3-week case trend: 87.9/77.14 = 1.1394 → 1.1394^(1/3) = exp(0.1305/3) = exp(0.0435) =
  **1.044/week (+4.4%)**; doubling time ln2/0.0435 = **15.9 weeks**.
- 4-week case trend: 87.9/78.3 = 1.1226 → exp(0.1157/4) = exp(0.0289) = **1.029/week (+2.9%)**.
- Last-2-weeks vs previous-2-weeks (cases): (640+615)/(540+579) = 1255/1119 = 1.1215 over 2 weeks →
  **1.059/week**. Deaths: (362+312)/(270+304) = 674/574 = 1.1742 → **1.084/week**.
- Interpolation-free cross-check (no reliance on the 08-16 death estimate): cases 08-09→08-21 =
  5458 − 4381 = 1077 over 12 d = **89.75/day** vs 07-26→08-09 = 1119 over 14 d = **79.93/day** →
  ratio 1.123 over ~2 weeks → **1.060/week**. Deaths 08-09→08-22 = 631 over 13 d = **48.54/day** vs
  1437→2011 = 574 over 14 d = **41.00/day** → 1.184 → **1.088/week**.
- Rt proxy with a ~2-week EVD generation interval, R ≈ (weekly growth)²: most recent week-on-week
  0.962² = **0.93**; 3-week trend 1.044² = **1.09**; 4-week trend 1.029² = **1.06**; 2-week smoothed
  1.059² = **1.12**. Central read **Rt ≈ 1.0–1.1** (was 1.27–1.29 last run).
- **The peak of the weekly series to date is w/e 08-16 (640 cases / 362 deaths).** The current week is
  the first below its predecessor. One week is not a trend — hence a *plateau*, not a decline.

**Counterweights, kept in the intervals and in the turning-point mass rather than in a declining
median.**
(a) **Isolation occupancy is at a record high.** `national_suspected_cases_in_isolation`:
    674 (08-04), 595 (08-08, draft), 704, 716, 570 (08-11), 730 (08-15), 782 (08-17), **837 (08-19)**,
    737 (08-20). 837 is the **maximum of the whole series** (previous max 780 on 07-09). More suspects
    held than ever, with flat confirmations → a **confirmation/testing ceiling**, not falling
    presentation pressure. This is the single strongest argument against reading the 0.962 ratio as a
    real turn, and it is also why DRC's reporting rate is revised down (§6).
(b) Only **5 of 7** case-days and 6 of 7 death-days of the cohort week are observed, and the week's
    starting death value had to be interpolated.
(c) The investigation queue's last reading (14673 on 08-05) is now **20 days stale**; 14673/5458 =
    **2.69:1** against cumulative confirmations — a large releasable pool with the 07-22 batch as a
    demonstrated release mechanism → upside batch risk that cannot be ruled out or sized.
(d) **Pipeline degradation continues:** four of the last seven days needed INSP gap fallbacks and each
    shipped a partial or mislabelled grid (deaths absent 08-16, deaths mislabelled 08-18, cases and
    recovered swapped 08-21, cases absent 08-22). No SitRep since 08-04/08-05 has carried
    suspected-case, suspected-death or investigation-queue indicators.
(e) **Case-management throughput has slowed, not accelerated:** cumulative recovered 828 (08-08) →
    918 (08-11) → 1040 (08-15) → 1200 (08-22), i.e. 30.0/day, 30.5/day, then 160/7 = **22.9/day**.
    So the flattening of confirmations is *not* accompanied by faster resolution.
(f) Active-case proxy (cases − deaths − recovered): 1465 (08-08), 1520 (08-11), 1580 (08-15),
    1651 (08-20) → +1.08%/day then +0.90%/day. Decelerating but **still rising** — consistent with a
    plateau, inconsistent with an established decline.

**Read adopted:** reported weekly incidence has reached a **high plateau** at ~615 cases and ~312
deaths per week, with residual drift of roughly 0 to +4%/week and genuinely two-sided risk. **No
peak-and-decline is imposed on the median** (§4 puts only 0.14 of the +1 mass on `peak_decline`), and
**no continued exponential growth is imposed either** (§4 cuts `continued_trend` to 0.35 at +1 from
0.52 last run). No pharmaceutical effect is invoked.

**Central path (cases), built on daily rates then multiplied by interval length.** Current-level
estimates of the daily rate: 85.5 (raw last 6 days), 87.1 (the same 6 days day-of-week corrected:
weight 7 − 1.11 = 5.89 → 513/5.89), 87.9 (the w/e 08-23 estimate), 89.75 (last 12 clean days).
Adopted current rate **87.5/day**. Weekly multipliers **1.02, 1.01, 1.00, 0.99** — a near-flat path
with a very slight downward tilt by +4, chosen because (i) the 4-week trend is +2.9%/week and the
3-week trend +4.4%, (ii) the last observed ratio is 0.962, (iii) two of the last three runs
over-forecast growth, and (iv) counterweight (a) forbids assuming a decline:
- daily rates: 87.5 → 89.25 → 90.14 → 90.14 → 89.24
- +1 (9 days = the two remaining cohort-week days at the current rate with their day-of-week factors,
  1.11 + 0.94 = 2.05 day-equivalents → 87.5 × 2.05 = 179.4, plus 7 days at 89.25 = 624.8):
  179.4 + 624.8 = 804.2 → **805**
- +2 (7 days at 90.14): 631.0 → **630**
- +3 (7 days at 90.14): 631.0 → **630**
- +4 (7 days at 89.24): 624.7 → **625**
Net change in the weekly level at +4 vs now: 625/615 = **+1.6%** — a plateau.
Cumulative cases = anchor + running sum: 5458 + 805 = **6263**; +630 = **6893**; +630 = **7523**;
+625 = **8148**. Sum of the four `new` medians = 805+630+630+625 = **2690** = the +4 cumulative
increment ✔.

*Mixture cross-check against §4 (the explicit numbers↔turning-points link).* At +1 the scenario
weekly-level values are peak_decline 540, plateau 605, continued_trend 655, reacceleration 780, with
§4 weights 0.14 / 0.35 / 0.35 / 0.16. Cumulative mass in that order: 0.14, 0.49, 0.84, 1.00 → the
0.50 quantile lands 3% into the `continued_trend` block, i.e. a weekly level of ~625–630 →
scaled to the 9-day +1 window (×9/7 with the day-of-week weighting already applied above) gives
**~805** ✔. Mixture mean of the weekly level = 0.14×540 + 0.35×605 + 0.35×655 + 0.16×780 =
75.6 + 211.8 + 229.3 + 124.8 = **641**, *above* the 625–630 median — the upward skew carried in the
bands (+1 hi90 is +49% above the median, lo90 −37%).
At +4 the scenario weekly levels are peak_decline 430, plateau 610, continued_trend 700,
reacceleration 900, with weights 0.27 / 0.33 / 0.27 / 0.13 → cumulative 0.27, 0.60, 0.87, 1.00 → the
0.50 quantile falls 70% of the way into the `plateau` block (≈ 560→640) → ~615 → adopted **625** ✔
(a shade above, reflecting the residual +1–2%/week drift). Mixture mean = 0.27×430 + 0.33×610 +
0.27×700 + 0.13×900 = 116.1 + 201.3 + 189.0 + 117.0 = **623**, essentially equal to the median with
a right tail — matching the band [260, 1250].

**Central path (deaths).** Deaths lag cases by ~1 week. Observed same-interval death:case ratio (the
marginal reported CFR): 0.584 (w/e 07-12), 0.539 (07-19), 0.498 (07-26 adj), 0.500 (08-02), 0.525
(08-09), 0.566 (08-16), **0.507** (08-23). The 08-16/08-23 split is sensitive to the interpolated
08-16 death value, so the robust reading is the two-week combination
(362+312)/(640+615) = 674/1255 = **0.537**. Lagged cross-checks: deaths(08-21)/cases(08-14) =
2606/4843 = 0.538; deaths(08-22)/cases(08-15) = 2642/4945 = 0.534; deaths(08-16)/cases(08-09) =
2373/4381 = 0.542. Current death daily rate 45.5/day (07-day pair 08-15→08-22 = 317/7 = 45.3;
cohort-week estimate 44.6; 13-day mean 48.5 — the 13-day mean straddles the higher mid-August week).
- +1: the first day of the +1 window is **already observed** — deaths rose +36 on 08-22. Rate route:
  36 + Sunday 08-23 at 0.94 × 45.5 = 42.8 + 7 days at 45.5 × 1.02 = 324.8 → **403.6**. CFR route:
  805 × 0.530 = **426.7**. Adopted blend **415** → implied ratio 415/805 = **0.516**.
- +2: 630 × 0.525 = 330.8 → **330**
- +3: 630 × 0.525 = 330.8 → **330**
- +4: 625 × 0.520 = 325.0 → **325**
Cumulative deaths: 2606 + 415 = **3021**; +330 = **3351**; +330 = **3681**; +325 = **4006**. Sum of
the four `new` medians = 1400 = the +4 increment ✔. Implied death daily rates 46.1 (9-day blend),
47.1, 47.1, 46.4 vs 45.5 now — a mild rise then flat, which is exactly what a one-week death lag
behind a case plateau produces.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 2606/5458 = **47.75%**. History: 44.90% (08-02),
  45.90% (08-09), 47.26% (08-16 = 2373/5021), 47.75% (08-21) — rising ~+0.4 pp/week and decelerating.
- 7-day-lagged: 2606/4843 = **53.8%**; 2642/4945 = 53.4%; 2373/4381 = 54.2%.
- Outcome-based (resolved only), 08-22: 2642/(2642+1200) = **68.77%** — inflated because recoveries
  lag; down from 69.09% on 08-15, a marginal case-management improvement.
- Forecast marginal CFR on the increments: 0.516, 0.524, 0.524, 0.520 — all inside the observed
  same-interval range **0.498–0.584** ✔ and bracketing the robust two-week estimate 0.537 from below,
  which is the correct direction while recoveries are accelerating relative to deaths.
- Forecast cumulative CFR path: 3021/6263 = 48.24% → 3351/6893 = 48.62% → 3681/7523 = 48.93% →
  4006/8148 = 49.17%; steps +0.49, +0.38, +0.31, +0.24 pp — a decelerating rise, matching the observed
  pattern (last observed step 47.26% → 47.75% = +0.49 pp) ✔.
- Band corners stay in band. Marginal CFR on the 4-interval increments: lo90 690/1300 = **0.531**,
  lo50 1055/2020 = **0.522**, hi50 1785/3420 = **0.522**, hi90 2350/4500 = **0.522** — all inside
  0.498–0.584 ✔. At +1: 265/510 = 0.520, 350/685 = 0.511, 485/935 = 0.519, 610/1200 = 0.508 ✔.
  Cumulative CFR at +4 corners: lo90 3296/6758 = 48.8%, lo50 3661/7478 = 49.0%, hi50 4391/8878 =
  49.5%, hi90 4956/9958 = 49.8% ✔.

**Intervals.** Banded on the cumulative **increment**, so cumulative ≥ anchor at every quantile by
construction. Case increment medians 805 / 1435 / 2065 / 2690; death increment medians
415 / 745 / 1075 / 1400.
- Case increments: +1 50% [685, 935] (−14.9%/+16.1%), 90% [510, 1200] (−36.6%/+49.1%);
  +2 50% [1170, 1730], 90% [830, 2200]; +3 50% [1610, 2570], 90% [1090, 3350];
  +4 50% [2020, 3420] (−24.9%/+27.1%), 90% [1300, 4500] (−51.7%/+67.3%).
- Weekly-`new` bands are relatively wider than the cumulative-increment bands at later horizons,
  since a single interval's count is noisier than a multi-interval aggregate: +4 new 625
  [440, 850] / [260, 1250].
- **These bands are wider than last run's in both directions** (+4 90% was −41.3%/+60.1%, now
  −51.7%/+67.3%), deliberately: the regime is genuinely ambiguous (plateau vs. real turn vs. backlog
  release), two of seven case-days are missing this week versus one last week, and the record 837
  isolation occupancy sizes a real upside. Sanity: +1 lo90 510 over 9 days = 56.7/day and hi90 1200 =
  133/day against 87.5 observed; +4 lo90 1300 over 30 days = 43.3/day (a halving) and hi90 4500 =
  150/day (+71%).
- Increments are non-decreasing across horizons at every quantile: lo90 510/830/1090/1300;
  lo50 685/1170/1610/2020; med 805/1435/2065/2690; hi50 935/1730/2570/3420; hi90
  1200/2200/3350/4500 ✔ (deaths: 265/430/575/690; 350/605/840/1055; 415/745/1075/1400;
  485/900/1345/1785; 610/1150/1750/2350 ✔).

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29 and 06-02/04/05), one further case 2026-06-21, then
**37 consecutive zero days** to the feed end 2026-07-28. Snapshot: imported 15, local 5 (onward
transmission did occur), 0 active contacts, 821/831 contacts completed 21-day follow-up (98.8%),
594/604 alerts verified (98.3%), 0 admissions, 18 recovered + 2 deaths = 20. Uganda CFR = 2/20 =
**10%**; tests per confirmed case = **3525/20 = 176** (up from 124 last run — `total_persons_tested`
moved 2482 → 3525 between the two dashboard snapshots, the only field that changed).

Zero-week count: weeks ending 06-28, 07-05, 07-12, 07-19, 07-26 are *observed* zeros; 08-02, 08-09,
08-16, 08-23 are carried-forward zeros — **9 consecutive zero weeks**, **65 days** since the last
case.

**The hazard is set from Uganda's own realised record.** Nine distinct case-arrival days occurred in
DRC's outbreak weeks 1–6, then **zero in the following nine weeks**, while DRC's weekly incidence rose
from 240 to ~615 (×2.56). Empirically 0 events in 9 weeks gives a Jeffreys-style weekly point estimate
≈ 0.5/9 ≈ **0.056**. Against that, DRC's absolute weekly incidence is at its highest sustained level
of the outbreak, and the Uganda feed has a 28-day blind spot. Adopted weekly hazard **0.080** —
*lowered* from last run's 0.095–0.100 because (i) one more zero week accrued and (ii) DRC growth has
stalled (§3.1), so the force of infection is no longer rising.
Per-interval hazards: +1 = 0.080 × 9/7 = **0.103**; +2/+3/+4 = **0.080** each. Cumulative
H = 0.103, 0.183, 0.263, 0.343 → P(no new case) = exp(−H) = 0.9021, 0.8328, 0.7688, 0.7096 →
**P(≥1 new case by +k) = 0.098, 0.167, 0.231, 0.290** (last run: 0.091, 0.169, 0.244, 0.316).

Detected introductions cluster (index + household); cluster-size distribution {1: 0.50, 2: 0.25,
3: 0.15, ≥4: 0.10}, mean 1.85 — anchored on Uganda's realised 15 imported + 5 local across ~9 arrival
days.

Quantiles of cumulative new cases (smallest x with P(≤x) ≥ q):
- +1: P(≤0) = 0.902 → 25th/50th/75th = 0; P(≤1) = 0.902 + 0.098×0.50 = 0.951 → 95th = 1.
- +2: P(≤0) = 0.833 → 75th = 0; P(≤1) = 0.917; P(≤2) = 0.958 → 95th = 2.
- +3: P(≤0) = 0.769 → 75th = 0; P(≤1) = 0.885; P(≤2) = 0.943; P(≤3) = 0.978 → 95th = 3.
- +4: P(≤0) = 0.710 < 0.75 → 75th = 1; P(≤1) = 0.855; P(≤2) = 0.928; P(≤3) = 0.972 → 95th = 3.
Adopted cum cases hi50 = 20, 20, 20, **21** and hi90 = **22, 22, 23, 23**; weekly-`new` hi90 held at
**2** at every horizon (deliberately **not** collapsed to zero). The +1 and +2 hi90 of 22 exceed the
strict quantile boundary by one because the dashboard has now not refreshed for **28 days**: an event
in August would appear nowhere in the repo and could surface inside the +1/+2 windows as a small
cluster.

Deaths: a death can only arise from a new case (all 20 current cases resolved). P(death | new case) ≈
0.10–0.30 (Uganda's own 2/20 = 0.10, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.290 × 0.25 ≈ **0.073**. Median 0 new / 2 cumulative at every horizon;
new-death hi90 = 1 and cum-death hi90 = 3 held at every horizon including +1, justified by the 28-day
feed staleness rather than by the importation hazard alone (which gives only 0.024 at +1).

Non-median quantiles for Uganda are **marginal** (per-row) rather than path-additive: e.g. cum cases
hi50 = 21 at +4 while every `new` hi50 = 0, because P(≥1 in the +4 interval alone) = 1 − exp(−0.080)
= 0.077 < 0.25. This is stated rather than forced into false additivity.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k
versus now (endpoint, not the extreme touched; up-then-down → plateau).

**The regime at the anchor, and why the bins are set as they are.** The current regime is read as
**decelerating growth at a high level**: the weekly level is 540 → 579 → 640 → 615 (i.e. still +14%
over three weeks and +2.9%/week over four), the level itself is at or one step below its all-time
maximum, and the Rt proxy is 1.06–1.09 on trend but 0.93 on the single most recent ratio. The residual
trend that defines `continued_trend` is therefore **+3 to +4.5%/week**, and a genuine flat line is a
*distinct* outcome (`plateau`). The `continued_trend`/`plateau` boundary is soft by construction —
which is why their **sum** (0.70 at +1 falling to 0.60 at +4) is the meaningful "no substantial move
in either direction" mass, and why neither exceeds 0.35 at any horizon.

Operational bins, on the net change in the weekly level at +k vs the ~615/week (87.9/day) level now:

| horizon | peak_decline | plateau | continued_trend | reacceleration |
|---|---|---|---|---|
| +1 | net < −6% (< 578) | −6…+2% (578–627) | +2…+12% (627–689) | > +12% (> 689) |
| +2 | < −8% | −8…+4% | +4…+22% | > +22% |
| +3 | < −10% | −10…+6% | +6…+30% | > +30% |
| +4 | < −12% | −12…+8% | +8…+38% | > +38% |

The adopted numbers medians sit at **625 (+1.6%), 630 (+2.4%), 630 (+2.4%), 625 (+1.6%)** — i.e. right
on the `plateau`/`continued_trend` boundary at every horizon, which is why those two bins carry
comparable mass and why the mixture reconstruction in §3.1 reproduces the medians.

**DRC cases.**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.35 | 0.16 | 0.35 | 0.14 | 0.65 |
| +2 | 0.32 | 0.15 | 0.35 | 0.18 | 0.68 |
| +3 | 0.29 | 0.14 | 0.34 | 0.23 | 0.71 |
| +4 | 0.27 | 0.13 | 0.33 | 0.27 | 0.73 |

Each row sums to 1.00 and `continued_trend + any_substantial_change = 1`.
- `continued_trend` is cut from **0.52 → 0.35** at +1 versus the prior run. That is the direct
  consequence of the first negative week-on-week ratio of the outbreak and of the 3-week trend
  collapsing from +12.8%/week to +4.4%/week.
- `plateau` is raised from 0.19 → **0.35** at +1: the flat median, the record isolation occupancy that
  caps confirmations, and the still-rising active-case proxy together make "growth stops near the
  current level" the single most likely *mechanism* for a break in the trend.
- `peak_decline` rises 0.14 → 0.27. It is deliberately **not** the leading regime at +1: one negative
  weekly ratio computed off five observed days, with suspect-isolation occupancy at a record 837 and
  recovery throughput *slowing* (30.5 → 22.9/day), does not establish a sustained fall. By +4 a real
  turn is credible (0.27) — a month of response scale-up is a plausible bending mechanism, and the
  epidemic has been running 14 weeks.
- `reacceleration` eases 0.20 → **0.16** at +1 and to 0.13 at +4, but stays material: the
  investigation queue's last reading (14673 on 08-05, 2.69× cumulative confirmations) is 20 days
  stale, the 07-22 batch demonstrates the release mechanism, and four of the last seven SitRep grids
  were broken — any restatement is a plausible upward step landing inside the window.

**DRC deaths.** Deaths lag cases ~1 week and the death series is later to bend, so every death-side
`any_substantial_change` is set **strictly below** the case-side value at the same horizon.

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.40 | 0.15 | 0.33 | 0.12 | 0.60 |
| +2 | 0.36 | 0.14 | 0.34 | 0.16 | 0.64 |
| +3 | 0.33 | 0.13 | 0.33 | 0.21 | 0.67 |
| +4 | 0.31 | 0.12 | 0.32 | 0.25 | 0.69 |

Death `any` (0.60, 0.64, 0.67, 0.69) < case `any` (0.65, 0.68, 0.71, 0.73) at every horizon ✔.
Two further specific reasons for the extra death-side inertia: the week-boundary death value at 08-16
had to be interpolated (so the death-side "current regime" is measured with less resolution than the
case-side), and the death series' own last ratio (0.862) is the noisier of the two precisely because
of that interpolation.

**Uganda.** Current regime: zero reported incidence for 9 weeks with a verified-closed chain
(0 active contacts, 98.8% follow-up completion, 20/20 resolved, 65 days since the last case, 176
tests per confirmed case).
- `continued_trend` = containment holds (still zero) — dominant, weakening slightly with horizon.
- `reacceleration` = net upward move off zero (re-importation or a resurfacing chain) — the dominant
  alternative, growing with the horizon as the hazard accumulates.
- `plateau` = a case or two appears and incidence settles at a very low non-zero level.
- `peak_decline` = near-vacuous prospectively for a country already at zero → held at 0.01 (interior,
  not 0.00).

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.92 | 0.05 | 0.02 | 0.01 | 0.08 |
| +2 | 0.86 | 0.10 | 0.03 | 0.01 | 0.14 |
| +3 | 0.80 | 0.15 | 0.04 | 0.01 | 0.20 |
| +4 | 0.74 | 0.20 | 0.05 | 0.01 | 0.26 |

Case-side `any` (0.08, 0.14, 0.20, 0.26) is deliberately just **below** the numbers model's
P(≥1 new case by +k) = 0.098, 0.167, 0.231, 0.290, because a single imported-and-isolated case is a
borderline "substantial change in dynamics". One hazard parameter, two views.

Uganda deaths: `any` = **0.04, 0.06, 0.08, 0.11** (continued_trend 0.96/0.94/0.92/0.89; reaccel
0.02/0.04/0.05/0.08; plateau 0.01/0.01/0.02/0.02; peak_decline 0.01 throughout). All ≤ the case-side
value ✔, and set a little above the pure product P(≥1 case) × P(death|case) = 0.024/0.042/0.058/0.073
to allow for a death hidden by the 28-day-stale feed.

These series are point-in-time, not cumulative, so they need not be monotone. Here DRC
`continued_trend` and `reacceleration` both fall with horizon while `plateau` stays flat and
`peak_decline` rises — mass migrating from "growing" toward "falling" as the horizon lengthens, which
the endpoint definition permits.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` and 5 are
   `local_cases` — cross-border spread from DRC has already happened, repeatedly, and produced onward
   generations. P(onward | importation) is demonstrably not small.
2. *Base rate (in-repo):* across ~14.1 weeks (2026-05-14 → 2026-08-21 = 99 days) in which DRC reached
   5458 confirmed cases, **exactly one** country outside DRC recorded a case (Uganda), all of those
   importations in the first ~6 weeks (last Uganda case 2026-06-21). **Zero of the nine current
   neighbours has recorded a case in ~15 weeks.** A strong empirical brake on per-neighbour
   probabilities.
3. *Force of infection (in-repo):* DRC weekly incidence is now **~615**, versus 640 last week and the
   ~658 assumed by the prior run (ratio 615/658 = **0.935**); §3.1 says **plateau**, and §4 puts only
   0.51 of the +1 mass on continued-growth-or-faster (was 0.72). Every per-neighbour +4 importation
   probability is therefore scaled **×0.94** from the 2026-08-18 run — a small trim rather than the
   full incidence ratio, because the absolute level (~615/week) is the highest sustained level of the
   outbreak and cumulative exposure keeps accruing (Rwanda 0.090 → 0.085, South Sudan 0.079 → 0.074,
   ANY 0.348 → 0.330).
4. *Corridor geography:* inferred from (1) — the DRC epicentre must sit on a corridor with strong
   movement to Uganda. The repo has **no sub-national DRC data**, so the neighbour rank ordering by
   corridor proximity is a **structural prior**, as is relative control/preparedness (Rwanda and
   Kenya rated high-capacity; South Sudan and CAR low-capacity).
5. *Demonstrated interruption (in-repo):* 5465 travellers screened, 604 alerts of which 594 verified
   (98.3%), 831 contacts listed with 821 completing 21-day follow-up (98.8%), and **3525 persons
   tested** (up 42% from 2482) — active border/alert control is in place regionally and appears to
   have worked, which is why every per-neighbour 4-week importation probability stays below 0.10.

**Construction.** A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the **cumulative forecast DRC incidence** in each window (from §3.1:
805, 1435, 2065, 2690 → fractions **0.2993, 0.5335, 0.7677, 1.0000**). This makes the spillover CSV a
mechanical function of the numbers CSV.

| neighbour | rationale (structural prior where noted) | imported +4 | local f_max |
|---|---|---|---|
| Rwanda | direct eastern-DRC border, densest formal cross-border traffic; strong response capacity partly offsets | 0.085 | 0.25 |
| South Sudan | borders NE DRC and N Uganda; weak surveillance, high informal movement | 0.074 | 0.45 |
| Burundi | South Kivu border, dense movement | 0.055 | 0.35 |
| Kenya | no DRC land border; exposure via the Uganda corridor + regional transit hub; strong detection | 0.042 | 0.25 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.037 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.027 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.027 | 0.32 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.024 | 0.30 |
| Angola | south-western DRC border, farthest | 0.019 | 0.30 |

Σ p_i at +4 = 0.085+0.074+0.055+0.042+0.037+0.027+0.027+0.024+0.019 = **0.390**.

`ANY_NEIGHBOUR` imported = 1 − ∏(1−p_i), computed exactly from the rounded per-neighbour values:
- +1: 0.975×0.978×0.984×0.987×0.989×0.992×0.992×0.993×0.994 = 0.888639 → **0.111**
- +2: 0.955×0.961×0.971×0.978×0.980×0.986×0.986×0.987×0.990 = 0.811366 → **0.189**
- +3: 0.935×0.943×0.958×0.968×0.972×0.979×0.979×0.982×0.985 = 0.736790 → **0.263**
- +4: 0.915×0.926×0.945×0.958×0.963×0.973×0.973×0.976×0.981 = 0.669580 → **0.330**
Bounds `max_i p ≤ ANY ≤ Σ_i p` hold at every horizon: +1 0.025 ≤ 0.111 ≤ 0.116;
+2 0.045 ≤ 0.189 ≤ 0.206; +3 0.065 ≤ 0.263 ≤ 0.299; +4 0.085 ≤ 0.330 ≤ 0.390 ✔.

`local_transmission` = imported × f_max × lag_k, where f_max is the structural-prior
P(onward | imported) capacity ranking above and lag_k = (0.45, 0.68, 0.86, 1.00) accounts for the
~1–2 week delay to a second generation. Worked examples: South Sudan +2 = 0.039 × 0.45 × 0.68 =
0.01193 → 0.012; Rwanda +4 = 0.085 × 0.25 × 1.00 = 0.02125 → 0.021; Angola +1 = 0.006 × 0.30 × 0.45 =
0.00081 → 0.001 (floored at 0.001 to stay interior).
`ANY_NEIGHBOUR` local by the same product formula on the rounded locals:
- +1: Σ = 0.018, ∏(1−p) = 0.982139 → **0.018** (bound 0.004 ≤ 0.018 ≤ 0.018 ✔)
- +2: Σ = 0.048, ∏(1−p) = 0.952972 → **0.047** (0.012 ≤ 0.047 ≤ 0.048 ✔)
- +3: Σ = 0.087, ∏(1−p) = 0.916168 → **0.084** (0.022 ≤ 0.084 ≤ 0.087 ✔)
- +4: Σ = 0.131, ∏(1−p) = 0.876108 → **0.124** (0.033 ≤ 0.124 ≤ 0.131 ✔)
`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no
probability is 0.000 or 1.000 (minimum 0.001, maximum 0.330).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-08-21, no horizons)

**Signal 1 — observed-vs-expected CFR.** Reported confirmed CFR = 2606/5458 = **47.75%**; on the
resolved cohort 2642/(2642+1200) = **68.77%**; marginal same-interval (w/e 08-23) 312/615 = **50.7%**;
robust two-week marginal 674/1255 = **53.7%**. The only in-repo counterfactual for a well-ascertained,
early-treated BDBV cohort is Uganda: 2/20 = **10%** (18/20 recovered, all cases detected via
screening/contact tracing, **3525 tests for 20 confirmed = 176 tests per case**). The DRC-vs-Uganda
gap (0.54 vs 0.10) cannot plausibly be all care quality; a large part must be selective confirmation
of severe/fatal presentations in DRC.

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) is direct evidence of a standing pool of deaths not
confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and remains in `missing_columns` for every subsequent INSP fallback — the suspected-death
channel has been invisible for **six weeks**.

**Signal 3 — testing / lab backlog: still unobservable, and now 20 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**; the
mirror's `latest_date` for that column is 2026-08-04 (13393). Ratio to cumulative confirmations
14673/5458 = **2.69:1** (was 2.97:1 last run) — but the numerator is 20 days stale while the
denominator kept growing, so the apparent improvement is an artifact of the stale numerator and
**cannot be read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: at a record high.**
`national_suspected_cases_in_isolation` read 674 (08-04), 595 (08-08, draft), 704, 716, 570 (08-11),
730 (08-15), 782 (08-17), **837 (08-19 — the maximum of the entire series; previous max 780 on
07-09)**, 737 (08-20). Occupancy has broken out *above* its month-long 570–780 band at the same time
as confirmed incidence flattened. Rising suspect throughput with flat confirmations is the signature
of a **confirmation/testing ceiling**, i.e. worsening ascertainment. This is the primary reason DRC's
reporting rate is revised **down** for the second consecutive run.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — publication-pipeline degradation.** In the last seven days, four dates needed direct
INSP gap fallbacks and every one shipped a partial or mislabelled grid: 08-16 (n°94, deaths absent),
08-18 (n°96, deaths mislabelled as recovered), 08-21 (n°99, cases and recovered swapped), 08-22
(n°100, cases absent). The mirror lags by one to two days. No SitRep since 08-04/08-05 has carried
suspected-case, suspected-death or investigation-queue indicators. The channel through which
ascertainment is measured is presently unstable.

**Triangulation → one reporting-rate distribution per country × metric.** Signal 4 has deteriorated
decisively (record occupancy with flat confirmations), Signals 3 and 6 remain unresolved, and case
incidence has plateaued at a level that keeps the same confirmatory capacity saturated. DRC's rates
are therefore revised **down** again from the 2026-08-18 run, with bands as wide as before.
- **DRC cases:** reporting_rate median **0.445** (was 0.455), 50% 0.360–0.545, 90% 0.265–0.675 →
  underreporting_rate 0.555 (0.455–0.640; 0.325–0.735), underreporting_factor 1/0.445 = **2.25**
  (50% 1.83–2.78; 90% 1.48–3.77).
- **DRC deaths:** better ascertained than cases (fatal cases are conspicuous, post-mortem swabbing
  exists, and Signal 2 shows they are eventually retro-confirmed): reporting_rate median **0.610**
  (was 0.620) (0.520–0.705; 0.400–0.820) → underreporting_rate 0.390 (0.295–0.480; 0.180–0.600),
  factor **1.64** (1.42–1.92; 1.22–2.50).
  Implied true CFR = 0.4775 × (0.445/0.610) = 0.4775 × 0.72951 = **0.3483** — the reported 47.8%
  overstates the true CFR by ~1.37×, and ~35% for BDBV with saturated care sits sensibly between
  Uganda's well-managed 10% and the reported confirmed-cohort 47.8–68.8%. This is the quantitative
  link to the CFR path in §3.1.
- **Uganda cases:** reporting_rate median **0.840** (was 0.850) (0.765–0.900; 0.625–0.950) →
  underreporting_rate 0.160, factor **1.19** (1.11–1.31; 1.05–1.60). Nudged *down* despite the extra
  zero week and despite `total_persons_tested` rising 2482 → 3525 (+42%, i.e. 176 tests per confirmed
  case — real active case-finding), because the dashboard has now not refreshed for **28 days**: an
  unrecognised community chain outside the traced network would be invisible for longer than at any
  prior run. The residual undercount reflects that possibility, not missed contacts (0 active
  contacts, 98.8% completion).
- **Uganda deaths:** reporting_rate median **0.915** (was 0.920) (0.865–0.950; 0.750–0.975) →
  underreporting_rate 0.085, factor **1.09** (1.05–1.16; 1.03–1.33).

"Uganda ≤ DRC" is read as **Uganda's underreporting ≤ DRC's underreporting** (equivalently Uganda's
reporting_rate ≥ DRC's). This is the only reading consistent with the data: 0 active contacts, 98.8%
contact follow-up completion, 98.3% alert verification, 176 tests per confirmed case, 20/20 outcomes
resolved and 5465 travellers screened, versus DRC's ≥14673-deep investigation queue, absent
contact-tracing metrics, record suspect-isolation occupancy and four broken SitRep grids in seven
days. Holds: 0.160 < 0.555 and 0.085 < 0.390 ✔.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r, hi50_u = 1 − lo50_r, etc.);
`underreporting_factor` quantiles are the inverted-and-mirrored ones (lo50_f = 1/hi50_r,
hi90_f = 1/lo90_r, etc.). Spot checks: 1/0.545 = 1.835 → 1.83; 1/0.360 = 2.778 → 2.78;
1/0.675 = 1.481 → 1.48; 1/0.265 = 3.774 → 3.77; 1/0.750 = 1.333 → 1.33. No reporting_rate reaches
1.000 (maximum 0.975).

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-08-23)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ (and ≥) the §6 `underreporting_rate` for the same country/metric, the small
excess being backfill that lands after +4.

**Structural note — right-truncation.** The cohort week is Mon 2026-08-17 → Sun 2026-08-23. For
**cases**, DRC data covers 08-17 → 08-21 only: **5 of 7 days observed** (SitRep n°100 for Saturday
08-22 omitted the case value entirely, and Sunday 08-23 is unpublished). For **deaths**, 08-17 → 08-22
is covered: **6 of 7 days**, but the week's *starting* death value (08-16) had to be interpolated
because SitRep n°94 omitted deaths. Three distinct components: a 1–2-day calendar gap, ordinary
notification/confirmation delay, and an extra allowance for the unstable publication pipeline.

**DRC delay shape (from the data).** Lumpy, not smooth. The 07-22 event added +369 cases on a clean
base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean days ≈ **0.53 of a clean week**; and +236
deaths on a clean base of ~39/day → ≈ 197 retrospective deaths ≈ 5.1 clean days ≈ **0.72 of a clean
week**. The retrospective uplift is proportionally *larger* for deaths than for cases. A second,
smaller in-repo example: 08-09 added +172 cases against a ~90/day base ≈ **+80 catch-up in one day ≈
0.12 of a week**, correcting the 08-08 draft — evidence that a meaningful part of the delay is
recovered within 24 hours. `outdated_INSP_reports.csv` (3 supersessions, newest moved 2026-07-28)
confirms catch-up arrives in batches, mostly within ~1–2 weeks, with a thin tail.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 5458 − 5021 = **437** (5 of 7 days).
- Calendar-complete estimate = **615** (day-of-week weighted: 437/4.95 × 7 = 618; simple ×7/5 = 612).
- R_ever (eventual reported for that week) = 615 × **1.30** = 799.5 → **800**. The 1.30 uplift sits
  between the 07-22 batch's implied ×1.53 and no-further-reconciliation ×1.00; marginally below last
  run's 1.32 because the case column for this cohort week is internally clean and steady (84, 103,
  82, 85, 83; max/mean 1.18, no batch), while still elevated by the record 837 isolation occupancy
  (a confirmable backlog) and by the four broken grids.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 800 / 0.445 = 1797.8 →
  **1798**.
- `unreported_this_week` = 1 − R_now/T = 1 − 437/1798 = 1 − 0.24305 = 0.75695 → adopted **0.757**.
- Permanent shortfall = 1 − 0.445 = 0.555 (= §6's underreporting_rate).
  `still_unreported_+4` = **0.575** (0.020 above the permanent floor = the post-+4 tail).
- Total recoverable within 4 weeks = 0.757 − 0.575 = **0.182**.
- Split, front-loaded because two calendar days (08-22 case value, 08-23) arrive with the very next
  SitReps and the 08-09 episode shows same/next-day correction is real: 58/24/11/7% →
  **0.106, 0.044, 0.020, 0.012** (sum 0.182 exactly).
- Recursion: 0.757 − 0.106 = 0.651 → −0.044 = 0.607 → −0.020 = 0.587 → −0.012 = **0.575** ✔
  (≥ 0.555 ✔).

**DRC deaths arithmetic.**
- R_now = 2642 − 2373 = **269** (6 of 7 days, week-start interpolated).
- Calendar-complete = **312** (day-of-week weighted 311; simple ×7/6 = 314).
- R_ever = 312 × **1.42** = 443.0 → **443** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry above, and because the week's starting death anchor is interpolated). Below last run's
  1.46 because 6 of 7 death-days are cleanly observed this week (against 2 of 6 last week).
- T = 443 / 0.610 = 726.2 → **726**.
- `unreported_this_week` = 1 − 269/726 = 1 − 0.37052 = 0.62948 → adopted **0.629**.
- Permanent shortfall = 1 − 0.610 = 0.390; `still_unreported_+4` = **0.412** (tail 0.022).
- Recoverable = 0.629 − 0.412 = **0.217** (larger than for cases). Split 48/27/15/10% →
  **0.104, 0.059, 0.033, 0.021** (sum 0.217 exactly).
- Recursion: 0.629 − 0.104 = 0.525 → −0.059 = 0.466 → −0.033 = 0.433 → −0.021 = **0.412** ✔
  (≥ 0.390 ✔).

**Uganda.** The dominant truncation is *reporting cadence*, not ascertainment. The dashboard is
as-of 2026-07-28 with `dashboard_updated_relative` = **"Updated 28 days ago"**, and the case series
still ends 2026-07-28 at 66 rows — so **0 of the 7 cohort-week days (08-17 → 08-23) are observed**,
and the feed has now demonstrably stalled for four weeks. A Uganda case occurring in that window
would appear nowhere in the repo. Uganda therefore has a **high recoverable fraction and a low
permanent fraction** — the mirror image of DRC.
- Cases: `unreported_this_week` = **0.865** (raised from 0.800 → 0.820 → 0.850 → 0.865 as the
  staleness grew 7 → 10 → 21 → 28 days). Permanent shortfall = 0.160; `still_unreported_+4` =
  **0.180** (tail 0.020, reflecting the real possibility that the dashboard stays stalled beyond +4).
  Recoverable = 0.865 − 0.180 = **0.685**, split 43/28/18/11% → **0.295, 0.192, 0.123, 0.075**
  (sum 0.685 exactly). The front-load share is cut from 45% to 43% because a fourth stalled week
  makes an imminent refresh less certain than last run.
  Recursion: 0.865 − 0.295 = 0.570 → −0.192 = 0.378 → −0.123 = 0.255 → −0.075 = **0.180** ✔
  (≥ 0.160 ✔).
- Deaths: `unreported_this_week` = **0.875** (marginally above cases: a death in a stalled feed is
  equally invisible, and Uganda publishes no separate mortality channel). Permanent = 0.085;
  `still_unreported_+4` = **0.105** (tail 0.020). Recoverable = 0.770, split 45/28/17/10% →
  **0.346, 0.216, 0.131, 0.077** (sum 0.770 exactly).
  Recursion: 0.875 − 0.346 = 0.529 → −0.216 = 0.313 → −0.131 = 0.182 → −0.077 = **0.105** ✔
  (≥ 0.085 ✔).

All `still_unreported_fraction` medians are non-increasing in the horizon (DRC cases
0.651 > 0.607 > 0.587 > 0.575; DRC deaths 0.525 > 0.466 > 0.433 > 0.412; Uganda cases
0.570 > 0.378 > 0.255 > 0.180; Uganda deaths 0.529 > 0.313 > 0.182 > 0.105); all fractions lie in
[0, 1]; the identity `unreported_this_week = Σ late_report_+k + still_unreported_+4` holds exactly at
the median for all four country × metric combinations. `horizon_week_ending` values (08-30, 09-06,
09-13, 09-20) are identical to the numbers/turning-points/spread `horizon_date` values ✔.

---

## 8. Cross-deliverable coherence (the point of the combined pass)

1. **Numbers ↔ turning points.** The numbers median is **flat** (weekly level 615 → 625 → 630 → 630
   → 625; daily rate 87.5 → 89.2, net +1.9% over four weeks), so the turning-point CSV moves mass out
   of `continued_trend` (0.52 → **0.35** at +1) into `plateau` (0.19 → **0.35**) and `peak_decline`
   (0.09 → **0.14** at +1, 0.19 → **0.27** at +4). `plateau + peak_decline` is 0.49 at +1 and 0.60 at
   +4 — "meaningful", as a flattening median requires — while `continued_trend + reacceleration`
   falls to 0.51/0.40. The explicit four-scenario mixture in §3.1 reproduces the adopted medians
   (~625–630 at +1, ~615–625 at +4) from exactly those weights, and reproduces the mild upward skew
   of the bands (mixture mean 641 > median ~627 at +1). No peak-and-decline is imposed on the median,
   consistent with `peak_decline` being only 0.14 at +1. Uganda: numbers
   P(≥1 new case by +k) = 0.098/0.167/0.231/0.290 and turning-point case `any` =
   0.08/0.14/0.20/0.26 come from the same weekly hazard 0.080, the latter shaded down because a single
   isolated importation is a borderline regime change.
2. **Numbers ↔ underreporting.** DRC's reporting rate was revised **down** (cases 0.455 → 0.445,
   deaths 0.620 → 0.610) on the record-isolation-occupancy signal, and the numbers intervals were
   **widened** correspondingly: the +1 case 90% band is now [510, 1200] = [−37%, +49%] against last
   run's [−35%, +47%], and the +4 90% band spans [1300, 4500] = [−52%, +67%] against last run's
   [−41%, +60%]. The case-vs-death ascertainment gap (0.445 vs 0.610, ratio 0.730) is exactly what
   makes the reported CFR of 47.75% imply a true CFR of **34.8%**, and the forecast marginal CFR path
   (0.516 → 0.520) sits inside the observed same-interval range 0.498–0.584 and just below the robust
   two-week observation (0.537) — i.e. deaths are forecast to be *slightly* better ascertained
   relative to cases going forward, which is the same statement as the 0.445/0.610 gap narrowing
   marginally. Signal 4 (a confirmation ceiling) is also the mechanism that makes a *reported* plateau
   compatible with a *true* epidemic that is not yet plateauing — which is why the upside tail of the
   numbers bands is the fatter one.
3. **Late-reporting ↔ underreporting.** `still_unreported_+4` ≥ `underreporting_rate` in all four
   country × metric pairs, by a deliberately small tail: DRC cases 0.575 vs 0.555 (+0.020); DRC
   deaths 0.412 vs 0.390 (+0.022); Uganda cases 0.180 vs 0.160 (+0.020); Uganda deaths 0.105 vs 0.085
   (+0.020). Same order of magnitude throughout, and the recoverable backfill (0.182 / 0.217 /
   0.685 / 0.770) is **not** double-counted as permanent undercount — it is defined as the difference
   between the truncation-inflated `unreported_this_week` and the permanent floor from §6.
4. **Late-reporting ↔ numbers.** DRC `unreported_this_week` is large (0.757 cases, 0.629 deaths) and
   two of the cohort week's seven days are still unpublished for cases, so the +1 window (9 days,
   absorbing 08-22 and 08-23) carries the widest *relative* near-term band this series has issued
   (90% = −37%/+49%). Critically, **the recent dip is read cautiously, not as a turn**: the 0.962
   week-on-week ratio is computed off 5 observed days and the missing days are a Saturday (day-of-week
   factor 1.11, i.e. an above-average day) and a Sunday — so the calendar-completion step *raises* the
   estimate from 612 to 615–618 rather than lowering it, and the median path is held flat instead of
   declining. Uganda's very large `unreported_this_week` (0.865/0.875) is the direct justification for
   holding cum-case hi90 at 22 at +1 and +2 (one above the strict quantile) and new-death hi90 at 1 at
   every horizon.
5. **Spillover ↔ the rest.** Same affected set (DRC; Uganda), same anchor (2026-08-21), same horizon
   dates (08-30, 09-06, 09-13, 09-20), same `days_from_anchor` (9, 16, 23, 30). The +1…+3 scaling
   fractions (0.2993, 0.5335, 0.7677) are the numbers CSV's own cumulative case increments divided by
   the +4 increment, so a change in §3.1 propagates mechanically. The ×0.94 trim on every +4
   importation probability is the direct consequence of §3.1's plateau (weekly incidence 658 assumed
   → 615 realised, ratio 0.935) and §4's shift of mass away from growth (continued_trend +
   reacceleration 0.72 → 0.51 at +1); Uganda's own re-importation hazard in §3.2 was cut on the same
   logic (0.095–0.100 → 0.080 per week). Because the plateau is *level*, not falling, the trim is
   small — the eastern-border neighbours (Rwanda 0.085, South Sudan 0.074, Burundi 0.055) remain the
   highest, and the ~15-week zero-neighbour base rate plus the demonstrated screening/alert apparatus
   (3525 tests, 594/604 alerts verified, 821/831 contacts completed) keep every per-neighbour 4-week
   probability below 0.10.

**One-line story.** Reported confirmed BDBV incidence in DRC has stopped growing — ~615 cases and
~312 deaths in the week to 2026-08-23 against 640/362 the week before, a daily confirmation rate of
~88/day and an Rt proxy near 1.0–1.1 — so the four-week central path is a flat ~625/week that adds
~2690 cases and ~1400 deaths to reach ~8148 / ~4006 by 2026-09-20, with plateau and peak_decline now
carrying half the +1 regime mass; but with suspect-isolation occupancy at a record 837 and the
investigation queue unobservable for 20 days, the flattening is at least partly a confirmation
ceiling, so DRC reporting rates are cut again to 0.445 (cases) and 0.610 (deaths) — a true epidemic
roughly 2.25× the reported one — the current week is ~76% unreported and backfills only ~18 points
within four weeks, and the four-week chance that at least one of the nine neighbours records an
imported case eases slightly to ~33%.
