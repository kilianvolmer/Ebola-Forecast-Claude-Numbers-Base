# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-09-01

One shared frame, five reconciled deliverables. Every figure is derived by hand from the in-repo
files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-share splits) are explicitly flagged as
**structural priors**.

**Headline change vs the 2026-08-25 prior: the plateau has broken downward. The peak of the reported
series was the week ending 2026-08-16, and two consecutive weekly declines are now in hand.**
Weekly confirmed cases: 548 (w/e 07-26, batch-adj) → 540 (08-02) → 579 (08-09) → **640 (08-16, the
peak)** → **562 (08-23)** → **517 (08-30, calendar-complete)**. Weekly confirmed deaths: 273 → 270 →
304 → **362 (08-16, the peak)** → **307 (08-23)** → **~266 (08-30)**. The interpolation-free two-week
rate comparison — cases 08-17→08-30 = (6100 − 5021)/14 = **77.07/day** against 08-03→08-16 =
(5021 − 3802)/14 = **87.07/day** — gives a ratio of 0.885 over two weeks, i.e. **−5.9%/week**, and an
Rt proxy of **0.885**. The equivalent death comparison (2911 − 2325)/14 = 41.86/day against
(2325 − 1657)/14 = 47.71/day gives 0.877 → **−6.3%/week**, Rt proxy 0.877. The adopted median is
therefore a **moderate decline** (daily case rate 75 → 62 over four weeks, −16% net), the first
declining central path this series has issued, with the turning-point CSV re-based so that
`continued_trend` now *means* "the modest decline persists" and `peak_decline` means a materially
steeper, established fall. Two counterweights are priced into the bands rather than the median:
`national_suspected_cases_in_isolation` hit **896 on 2026-08-28 — a new maximum for the whole
series** (previous max 837 on 08-19) while confirmations fell 8%, and the investigation queue has been
unobservable since 2026-08-05. Both say part of the observed fall is a confirmation ceiling.

**Prior-run calibration check.** The 2026-08-25 forecast's +1 (w/e 2026-08-30, 9-day interval
08-22→08-30, anchor 08-21 = 5458/2606) medians were **805** new cases → cumulative 6263, 50%
[6143, 6393], 90% [5968, 6658]; and **415** new deaths → cumulative 3021, 50% [2956, 3091], 90%
[2871, 3216] (`forecasts/all/numbers/2026-08-25.csv`). Realised: cases(08-30) = **6100** (§1.1) →
increment 642 versus a median of 805, i.e. the forecast was **+25% too high**; 6100 lands between
`lo90` (5968) and `lo50` (6143), inside the 90% band but below the 25th percentile. Deaths(08-30)
≈ **2946** (§3.1) → increment 340 versus a median of 415, **+22% too high**; 2946 sits just below
`lo50` (2956) and above `lo90` (2871). **Three of the last four runs have over-forecast**, always by
assuming more momentum than materialised. The operational lesson written into this run: take the
observed decline at close to face value rather than discounting it back toward flat, and keep the
downside of the bands generous.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-08-30** (100 dated rows) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-08-28** with `latest_value` cases **5945**, deaths **2862**, recovered **1327**, in-isolation **896**. Direct-INSP gap fallbacks documented for **08-27 (n°105), 08-29 (n°107), 08-30 (n°108)** plus the older 08-23 (n°101), 08-21 (n°99), 08-18 (n°96), 08-16 (n°94), 08-12/13/14 (n°90/91/92), 08-05 (n°83), 08-06 (n°84), 07-12/14/21/24. `national_cumulative_suspected_cases` and `..._under_investigation` still stale at **2026-08-04** (270; 13393); `national_cumulative_suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative 20; last non-zero day 2026-06-21 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard snapshots @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, imported 15, local 5, current_admissions 0, active_contacts_under_follow_up 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, inbound 2105 / outbound 1714, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 35 days ago"** (was 28 last run), `case_series_end` 2026-07-28, `case_series_rows` 66, `latest_total_persons_tested` 3525 → the Uganda feed has now not refreshed for **five weeks** |
| `data/processed/outdated_INSP_reports.csv` | 3 logged SitRep supersessions (2026-06-01 n°18, 2026-07-02 n°49, 2026-05-19), newest moved 2026-07-28, unchanged from last run — retrospective restatement is a documented feature of this series |
| `reasoning/2026-08-25_all-forecast.md` | Prior companion, used as a prior and a calibration check, not copied |
| `forecasts/all/numbers/2026-08-25.csv` | Prior +1 quantiles, scored against the realised 08-28/08-30 observations (headline above) |
| `forecasts/all/underreporting/2026-08-25.csv`, `forecasts/all/spread/2026-08-25.csv` | Prior nowcast levels and prior per-neighbour +4 importation probabilities, used as the base that this run rescales |

**Basis for all case/death forecasts: reported CONFIRMED counts** (DRC
`national_cumulative_confirmed_cases` / `..._confirmed_deaths`; Uganda `cumulative_confirmed_cases` /
`cumulative_deaths`). Suspected counts, isolation occupancy and the investigation backlog are used
only as ascertainment/capacity signals and are never added to the forecast target.

### 1.1 Parsing artefacts in the tail of `DRC_numerical_data_daily.csv`, and how they were handled

The task flags the last rows as possibly corrupt. They are. **Four of the last eight rows are
column-mislabelled or partial.** Each is repaired by forced monotone bracketing against the clean,
mirror-corroborated rows (08-24, 08-25, 08-26, 08-28). The clean bracket is: cases 5656 (08-24) <
5713 (08-25) < 5794 (08-26) < 5945 (08-28); deaths 2715 < 2755 < 2786 < 2862; recovered 1245 < 1269 <
1293 < 1327. The mirror metadata independently fixes 08-28 at cases 5945 / deaths 2862 / recovered
1327 / isolation 896, so 08-28 is the last fully corroborated row.

- **2026-08-23 (n°101)** — grid carries "cases" 2680 and "recovered" 1215, deaths absent. 2680 cannot
  be cases (cumulative cannot fall from 5514 on 08-22) but sits exactly inside the death bracket
  2642 (08-22) → 2715 (08-24); 1215 sits inside the recovered bracket 1200 → 1245. →
  **deaths(08-23) = 2680, recovered(08-23) = 1215, cases(08-23) missing.**
- **2026-08-27 (n°105)** — grid carries "cases" 2824 and "recovered" 1318. 2824 cannot be cases
  (5794 on 08-26) but fits the death bracket 2786 → 2862; 1318 fits recovered 1293 → 1327. →
  **deaths(08-27) = 2824, recovered(08-27) = 1318, cases(08-27) missing.**
- **2026-08-29 (n°107)** — grid carries "cases" 2911 and "recovered" 1366. 2911 cannot be cases
  (5945 on 08-28) but follows deaths 2862 monotonically; 1366 follows recovered 1327. →
  **deaths(08-29) = 2911, recovered(08-29) = 1366, cases(08-29) missing.**
- **2026-08-30 (n°108) — the worst row.** Grid carries "cases" **39** and "recovered" **6100**.
  6100 cannot be recovered (1366 on 08-29 → a jump of 4734 is impossible) and cannot be deaths
  (2911 on 08-29); it *can* be cases: 5945 (08-28) + two days at the prevailing ~77/day ≈ 6099, so
  **cases(08-30) = 6100** is not merely the only consistent slot, it is the *expected* value to
  within 1 case. The value **39 is discarded as unusable**: it is too small to be any cumulative
  indicator in this series. (Noted but *not used*: 39 is exactly the size of a recent single-day
  death increment — the observed daily death steps over 08-24…08-29 are 35, 40, 31, 38, 38, 49 — so
  the most likely explanation is that the parser lifted a daily-new cell instead of a cumulative one.
  If that reading were correct, deaths(08-30) = 2911 + 39 = 2950, within 4 of the 2946 that §3.1
  derives independently by day-of-week completion. It is reported as corroboration only; no forecast
  figure depends on it.)
- Earlier defective rows remain excluded/repaired exactly as in prior runs: **08-21** (n°99) →
  cases = 5458, deaths = 2606; **08-18** (n°96) → 2476 is deaths, not recovered; **08-16** (n°94) →
  cases 5021 and recovered 1061 are correct, **deaths are absent and are interpolated** as
  (2325 + 2420)/2 = **2373**; **08-12/13/14** cases only (4665/4727/4843; the 634/749/777 "deaths" and
  2184/2214/2272 "recovered" are discarded); **08-06** unusable (cases "5", deaths "53"); **08-05**
  carries only the investigation queue (14673); **08-08** treated as a partial/draft.
- **Restatement noticed:** the 2026-08-22 row now reads cases 5514 / deaths 2642 / recovered 1200,
  whereas last week's snapshot of the same date carried only "cases" 2642 and "recovered" 1200 with
  the case value missing. The 08-22 case value has since been supplied and is monotone
  (5458 < 5514 < 5656). This is direct in-repo evidence that broken grids do get backfilled — it is
  the empirical basis for the late-reporting deliverable (§7).

**Authority ordering and disagreements resolved.** INSP SitReps (national MoH/public-health
institute) are the primary source; the GitHub mirror `INRB-UMIE/BDBV2026-Data` is derived from the
same SitReps and lags by up to two days, so where both exist they agree by construction and the
direct SitRep wins on recency. There are no WHO or aggregator series in the repo, so no
authority conflict arises. Uganda's only source is the MoH dashboard.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-09-01** (run context). Date arithmetic: 2024-01-01 was a Monday; 2024 is a
  leap year (366 d) → 2025-01-01 = Wednesday; 2025 has 365 d → **2026-01-01 = Thursday**. 2026 is not
  a leap year; cumulative day counts through July = 212 and through August = 243.
  doy(2026-09-01) = 244; (244−1) mod 7 = 243 mod 7 = 5 → Thu+5 = **Tuesday** ✔.
- **Week-ending day = Sunday — verified again.** doy(2026-08-30) = 242; 241 mod 7 = 3 → Thu+3 =
  **Sunday** ✔. doy(2026-08-28) = 240; 239 mod 7 = 1 → **Friday** ✔. The INSP series' Sundays
  05-17, 05-24, 05-31, 06-07, 06-14, 06-21, 07-05, 07-12, 07-19, 07-26, 08-02, 08-09, 08-16 and now
  **08-30** are all present with a usable case value (06-28 and 08-23 are the only Sundays missing
  a case value; both are interpolated where needed).
- **Affected countries = DRC, Uganda.** Uganda's chain is contained but not formally closed in any
  repo file, so it stays in the affected set ("a contained-but-not-closed chain still counts").
  Evidence: last new case **2026-06-21**; 37 consecutive `new_confirmed_cases = 0` days to the feed
  end 2026-07-28; `active_contacts_under_follow_up` = 0; `current_admissions` = 0; 18 recovered +
  2 deaths = 20 = all cases resolved; 821/831 contacts completed 21-day follow-up. The nominal 42-day
  clock from 2026-06-21 expired 2026-08-02 and **72 days** have now elapsed, but no repo file records
  a declaration, so Uganda is retained with a further-reduced hazard (§3.2). No medevac-only country
  appears in the data, so none is excluded on that ground.
- `anchor_date` = **2026-08-28** — the latest date carrying reliable cumulative confirmed cases *and*
  deaths, and the last date corroborated by the GitHub mirror (single shared value across all five
  CSVs). 08-29 has deaths but no cases; 08-30 has cases but no deaths.
  - DRC anchor: **5945 confirmed cases, 2862 confirmed deaths** (INSP + mirror, 2026-08-28).
  - Uganda anchor: **20 confirmed cases, 2 deaths**, carried forward from the 2026-07-28 feed end.
    The 31 days of carry-forward uncertainty is priced into Uganda's `unreported_this_week` (§7 — the
    largest values in that CSV) and its `hi90` bands (§3.2), not hidden.
- Horizons = the next four **Sunday** week-endings on/after 2026-09-01. 2026-08-30 falls *before* the
  forecast date and is therefore not a horizon; it is the late-reporting cohort week instead.

| horizon | horizon_date | days_from_anchor | interval covered | interval length |
|---|---|---|---|---|
| +0 | 2026-08-28 (= anchor) | 0 | — | — |
| +1 | 2026-09-06 | 9 | 08-29 → 09-06 | **9 days** |
| +2 | 2026-09-13 | 16 | 09-07 → 09-13 | 7 days |
| +3 | 2026-09-20 | 23 | 09-14 → 09-20 | 7 days |
| +4 | 2026-09-27 | 30 | 09-21 → 09-27 | 7 days |

  Day-of-week checks: doy(09-06) = 249, 248 mod 7 = 3 → Sunday ✔; doy(09-13) = 256, 255 mod 7 = 3 ✔;
  doy(09-20) = 263, 262 mod 7 = 3 ✔; doy(09-27) = 270, 269 mod 7 = 3 ✔. days_from_anchor =
  249−240 = 9, 256−240 = 16, 263−240 = 23, 270−240 = 30 ✔.
  Because the anchor (Friday 08-28) is not a week-ending, the **+1 interval is 9 days**. Two of those
  nine days (08-29, 08-30) are **already partly observed**: cases rose 5945 → 6100 (+155) and deaths
  rose 2862 → 2911 (+49 on 08-29, with 08-30 unpublished). All daily-rate arithmetic below is done per
  day and only then multiplied out.
- `current_week_ending` (late-reporting cohort) = **2026-08-30** — the most recent reporting week
  (Mon 2026-08-24 → Sun 2026-08-30). For **cases** the week is calendar-complete at the endpoints
  (08-30 = 6100 observed) but the *starting* value 08-23 is missing and interpolated; for **deaths**
  6 of 7 days are observed (08-24…08-29) with the week-*ending* value 08-30 missing. See §7.
- Neighbour set (DRC + Uganda land borders minus the affected set), 9 countries: **Republic of the
  Congo, Central African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya**,
  plus the `ANY_NEIGHBOUR` aggregate.
- **No BDBV vaccine or therapeutic efficacy is assumed in-window** (nothing in the repo indicates
  any), so no pharmaceutical-driven decline is built into any median. The decline described below is
  attributed to response scale-up, case-management throughput, the natural exhaustion of the initial
  transmission chains and — in part — a confirmation ceiling, all evidenced in the repo.

---

## 3. Deliverable 1 — Numbers

### 3.1 DRC: weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns after the §1.1 repairs. Two
interpolations are required: cases at 2026-06-28 (missing) → (1274 + 1333)/2 = 1303.5; deaths at
2026-08-16 (missing) → (2325 + 2420)/2 = 2373. One further interpolation is required for the current
week boundary, derived here:

**Interpolating cases at 2026-08-23.** Observed: cases(08-22) = 5514, cases(08-24) = 5656 → the two
days 08-23 (Sunday) + 08-24 (Monday) together added **142**. The Sunday day-of-week factor derived
below is 0.94 and Monday runs near 1.00, so the Sunday share is 142 × 0.94/(0.94 + 1.00) = 142 ×
0.4845 = 68.8 → **+69** → **cases(08-23) ≈ 5583**. Sensitivity: a 50/50 split gives 5585 and a
0.85/1.05 split gives 5579, so the w/e 08-23 total is 558–564 and the w/e 08-30 total is 515–521
either way — neither conclusion below depends on the split.

**Deriving the Sunday day-of-week factor (cases).** For each Sunday with a clean own-increment,
divide it by the mean daily rate of the week it closes: 07-05 63/45.8 = 1.376; 07-12 37/48.4 = 0.764;
07-19 79/65.7 = 1.202; 07-26 62/78.3 = 0.792 (batch-adjusted week); 08-02 54/77.1 = 0.700;
08-16 76/91.4 = 0.831. (08-09 excluded — contaminated by the 08-08 draft correction; 08-23 and 08-30
excluded — their own increments are not separately observed.) Mean = 5.665/6 = **0.944 → 0.94**.
Same computation on **deaths**: 07-05 15/20.1 = 0.75; 07-12 17/28.3 = 0.60; 07-19 37/35.4 = 1.04;
08-02 50/38.6 = 1.30; 08-23 38/43.9 = 0.87 → mean 4.56/5 = **0.912**. Adopted **0.92 for deaths**.

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | new deaths / new cases |
|---|---|---|---|---|---|
| 2026-05-17 | 13 | 13 | 4 | 4 | — |
| 2026-05-24 | 105 | 92 | 10 | 6 | 0.065 |
| 2026-05-31 | 321 | 216 | 48 | 38 | 0.176 |
| 2026-06-07 | 550 | 229 | 101 | 53 | 0.231 |
| 2026-06-14 | 808 | 258 | 192 | 91 | 0.353 |
| 2026-06-21 | 1048 | 240 | 267 | 75 | 0.313 |
| 2026-06-28 | 1303.5\* | 255.5 | 380\* | 113 | 0.442 |
| 2026-07-05 | 1624 | 320.5 | 521 | 141 | 0.440 |
| 2026-07-12 | 1963 | 339 | 719 | 198 | 0.584 |
| 2026-07-19 | 2423 | 460 | 967 | 248 | 0.539 |
| 2026-07-26 | 3262 | 839 raw / **548** batch-adj | 1437 | 470 raw / **273** adj | 0.498 adj |
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| 2026-08-16 | 5021 | **640 ← peak** | 2373\* | **362 ← peak** | 0.566 |
| 2026-08-23 | 5583\* | **562** | 2680 | **307** | 0.546 |
| 2026-08-30 | **6100** | **517** | 2946\* | **266** | 0.515 |

\* interpolated (06-28 cases/deaths, 08-16 deaths, 08-23 cases, 08-30 deaths).

**Deaths at 2026-08-30.** Observed deaths(08-29) = 2911; the six observed cohort days 08-24…08-29 add
2911 − 2680 = **231** → 38.5/day. Adding Sunday 08-30 at the death factor 0.92 → 38.5 × 0.92 = 35.4 →
**+35**, so deaths(08-30) ≈ **2946** and the week totals **266**. (The discarded "39" artefact would
give 2950 / 270 — a 1.5% difference, immaterial.)

**Daily arithmetic for the cohort week (the new evidence).**
- Case increments: 08-24 +73 (from the interpolated 5583), 08-25 +57, 08-26 +81, 08-27+08-28 +151
  over 2 days (75.5/day), 08-29+08-30 +155 over 2 days (77.5/day).
- No single-day spike: max/mean = 81/73.9 = **1.10** → **this is not a batch release** and it is not a
  batch-suppressed week either (contrast 07-22, where max/mean ≈ 5).
- Death increments: 08-24 +35, 08-25 +40, 08-26 +31, 08-27 +38, 08-28 +38, 08-29 +49. max/mean =
  49/38.5 = 1.27, again no batch.

**Growth — the central finding.**
- Daily case rate by week: 78.3 (07-26 adj) → 77.14 (08-02) → 82.71 (08-09) → **91.43 (08-16)** →
  **80.29 (08-23)** → **73.86 (08-30)**. Week-on-week ratios 0.985, 1.072, 1.105, **0.878**,
  **0.920** — the **second and third consecutive readings at or below 1**, and the first *pair* of
  declines in the outbreak.
- Daily death rate: 39.0 → 38.57 → 43.43 → **51.71** → **43.86** → **38.00**. Ratios 0.989, 1.126,
  1.191, **0.848**, **0.866**.
- **Interpolation-free two-week comparison (the primary estimate — it touches no interpolated
  value).** Cases: 08-17→08-30 = (6100 − 5021)/14 = **77.07/day**; 08-03→08-16 = (5021 − 3802)/14 =
  **87.07/day**. Ratio 0.8851 over two weeks → per week √0.8851 = **0.9408 → −5.9%/week**; halving
  time ln2/0.0610 = 11.4 weeks. Deaths: 08-16→08-29 = (2911 − 2325)/14 = **41.86/day**;
  08-02→08-15 = (2325 − 1657)/14 = **47.71/day**. Ratio 0.8774 → √ = **0.9367 → −6.3%/week**.
- Rt proxy with a ~2-week EVD generation interval, R ≈ (weekly growth)²: cases 0.9408² = **0.885**;
  deaths 0.9367² = **0.877**. Both clearly below 1 (was 1.06–1.12 last run, 1.27 two runs ago).
- **But the decline is a step, not a slide.** The daily rate ran ~85/day over 08-17…08-21, dropped to
  +56 on 08-22, and has since been **flat at 73–78/day for nine days**: 69 (08-23 est), 73, 57, 81,
  75.5, 75.5, 77.5, 77.5. The last four days (08-27→08-30) average (6100 − 5794)/4 = **76.5/day**,
  *above* the 8-day mean of (6100 − 5514)/8 = **73.25/day**. So the level has stepped down ~13% and
  then stabilised; it is not currently accelerating downward.
- Adopted current daily case rate: blend of 73.86 (w/e 08-30), 73.25 (8-day), 76.5 (4-day),
  77.07 (14-day) → **75.0/day**. Adopted current daily death rate: blend of 38.0 (w/e 08-30 est),
  38.43 (08-22→08-29 7-day), 41.86 (14-day) → **38.0/day**.

**Counterweights, kept in the intervals and in the turning-point mass rather than in a steeper
declining median.**
(a) **Isolation occupancy has set a new record.** `national_suspected_cases_in_isolation`: 808
    (08-22), 792 (08-24), 770 (08-25), 843 (08-26), **896 (08-28)** — the **maximum of the entire
    series** (previous max 837 on 08-19; the month-long band before that was 570–780). Suspects held
    per unit of confirmed incidence: 730/640 = 1.14 (08-15 vs w/e 08-16), 837/562 = 1.49 (08-19 vs
    w/e 08-23), **896/517 = 1.73** (08-28 vs w/e 08-30) — a **+52% rise in two weeks**. More suspects
    are being held than ever while confirmations fall: the signature of a **confirmation/testing
    ceiling** on top of whatever real decline exists. This is the single strongest argument against
    a steeper median, and it is why DRC reporting rates are cut again (§6).
(b) The investigation queue's last reading (14673 on 08-05) is now **27 days stale**; 14673/5945 =
    **2.47:1** against cumulative confirmations — a large releasable pool with the 07-22 batch as a
    demonstrated release mechanism → upside batch risk that cannot be ruled out or sized.
(c) **Pipeline degradation continues:** four of the last eight days needed INSP gap fallbacks and
    each shipped a partial or mislabelled grid (§1.1), including the unusable "39" on 08-30. No
    SitRep since 08-04/08-05 has carried suspected-case, suspected-death or investigation-queue
    indicators.
(d) **Case-management throughput is flat, not accelerating:** cumulative recovered 1200 (08-22) →
    1366 (08-29) = 166 over 7 days = **23.7/day**, against 1061 (08-16) → 1200 (08-22) = 139 over
    6 days = **23.2/day**. So the fall in confirmations is *not* accompanied by faster resolution.
(e) **Active-case proxy (cases − deaths − recovered) is still rising:** 1672 (08-22), 1696 (08-24),
    1715 (08-26), **1756 (08-28)** → +84 over six days = +14.0/day = **+0.84%/day** (was +0.90%/day
    last run). Decelerating but still positive — consistent with an early, shallow decline in
    incidence, inconsistent with a collapse.

**Read adopted:** the reported epidemic **peaked in the week to 2026-08-16 and is now in a modest,
early decline** of roughly −4 to −6%/week, on a level that remains very high (~75 confirmed cases and
~38 confirmed deaths per day). No pharmaceutical effect is invoked. The median declines but at a rate
slightly *gentler* than the raw two-week trend, because the last nine days show no further fall and
because counterweight (a) says part of the observed fall is a confirmation ceiling that could unwind.

**Central path (cases), built on daily rates then multiplied by interval length.** Current rate
**75.0/day**; weekly multipliers **0.960, 0.955, 0.950, 0.945** (a −4 to −5.5%/week decline, gently
steepening as a month of response scale-up compounds):
- week-1 rate 75.0 × 0.960 = **72.0**; week-2 72.0 × 0.955 = **68.8**; week-3 68.8 × 0.950 = **65.3**;
  week-4 65.3 × 0.945 = **61.7**.
- **+1 (9 days, 08-29 → 09-06).** Two days are already observed: cases 5945 → 6100 = **+155**. The
  remaining 7 days (08-31 → 09-06) at 72.0/day = 504.0. Total 155 + 504 = 659 → **660**.
- +2 (7 days at 68.8): 481.6 → **480**
- +3 (7 days at 65.3): 457.1 → **455**
- +4 (7 days at 61.7): 431.9 → **430**
Implied calendar-week levels: 517 (w/e 08-30, observed) → 504 → 480 → 455 → 430; ratios 0.975, 0.952,
0.948, 0.945. Net change at +4 vs now: 430/517 = **−16.8%**.
Cumulative cases = anchor + running sum: 5945 + 660 = **6605**; +480 = **7085**; +455 = **7540**;
+430 = **7970**. Sum of the four `new` medians = 660+480+455+430 = **2025** = the +4 cumulative
increment ✔.

*Mixture cross-check against §4 (the explicit numbers↔turning-points link).* Using §4's operational
bins on the weekly level and §4's weights, with bin midpoints: at **+1** the bins are peak_decline
< 476 (mid 435), continued_trend 460–502 (mid 481), plateau 502–548 (mid 525), reacceleration > 548
(mid 590), with weights 0.15 / 0.38 / 0.33 / 0.14. Mixture mean = 0.15×435 + 0.38×481 + 0.33×525 +
0.14×590 = 65.3 + 182.8 + 173.3 + 82.6 = **503.9**, i.e. **504** — exactly the adopted +1 weekly
level ✔. The mixture *median*, taken from the cumulative weights at the bin edges (0.15 at 460, 0.53
at 502), falls at 460 + (0.50−0.15)/0.38 × 42 = **499**, 1% below the adopted 504 — the small gap is
the already-observed hot pair 08-29/08-30 (77.5/day). At **+4** the bins are peak_decline < 362
(mid 320), continued_trend 362–476 (mid 419), plateau 476–579 (mid 527), reacceleration > 579
(mid 650), weights 0.31 / 0.34 / 0.24 / 0.11 → mean = 99.2 + 142.5 + 126.5 + 71.5 = **439.7** and
median = 362 + (0.50−0.31)/0.34 × 114 = **425.7**; the adopted 430 sits between them, with mean >
median confirming the **right skew** carried in the bands (+4 new: lo90 190 = −56%, hi90 830 = +93%).

**Central path (deaths).** Deaths lag cases by ~1 week, so they bend later. Observed same-interval
death:case ratio (the marginal reported CFR): 0.498 (w/e 07-26 adj), 0.500 (08-02), 0.525 (08-09),
0.566 (08-16), 0.546 (08-23), **0.515** (08-30). Robust two-week combination
(307 + 266)/(562 + 517) = 573/1079 = **0.531**. Lagged cross-checks: deaths(08-28)/cases(08-21) =
2862/5458 = 0.524; deaths(08-29)/cases(08-22) = 2911/5514 = 0.528; deaths(08-30)/cases(08-23) =
2946/5583 = 0.528.
- **+1:** 08-29 is already observed at **+49**; 08-30 estimated at +35 (Sunday factor 0.92). The
  remaining 7 days at the lagged rate (deaths in 08-31→09-06 track cases from ~08-24→08-30, i.e.
  ~74/day × 0.53 ≈ 39/day, decaying) → 7 × 37.3 = 261. Rate route 49 + 35 + 261 = **345**. CFR route
  660 × 0.525 = **347**. Adopted **345** → implied same-interval ratio 345/660 = **0.523**.
- **+2:** lag route 0.53 × (w/e 09-06 level 504) = 267; same-interval route 0.53 × 480 = 254 →
  adopted **260** (ratio 0.542).
- **+3:** lag route 0.53 × 480 = 254; same-interval 0.53 × 455 = 241 → adopted **245** (ratio 0.538).
- **+4:** lag route 0.53 × 455 = 241; same-interval 0.53 × 430 = 228 → adopted **230** (ratio 0.535).
Cumulative deaths: 2862 + 345 = **3207**; +260 = **3467**; +245 = **3712**; +230 = **3942**. Sum of
the four `new` medians = **1080** = the +4 increment ✔. Implied death daily rates 38.3 (9-day),
37.1, 35.0, 32.9 against 38.0 now — flat for one interval then declining, which is exactly what a
one-week death lag behind a case peak produces.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 2862/5945 = **48.14%**. History: 44.90% (08-02),
  45.90% (08-09), 47.26% (08-16 = 2373/5021), 47.99% (08-23 = 2680/5583), 48.14% (08-28) — rising but
  the weekly step has decayed from +1.36 pp to +0.73 pp to +0.15 pp (over 5 days).
- 7-day-lagged: 2862/5458 = **52.4%**; 2911/5514 = 52.8%; 2946/5583 = 52.8%.
- Outcome-based (resolved only), 08-28: 2862/(2862 + 1327) = **68.32%** — inflated because recoveries
  lag; down from 68.77% on 08-22, a continuing marginal case-management improvement.
- Forecast marginal CFR on the increments: 0.523, 0.542, 0.538, 0.535 — all inside the observed
  same-interval range **0.498–0.566** ✔ and straddling the robust two-week estimate 0.531.
- Forecast cumulative CFR path: 3207/6605 = 48.55% → 3467/7085 = 48.94% → 3712/7540 = 49.23% →
  3942/7970 = 49.46%; steps +0.41, +0.39, +0.29, +0.23 pp — a decelerating rise matching the observed
  pattern ✔.
- **Band corners stay in band.** Marginal CFR on the cumulative increments: +1 lo90 230/455 = 0.505,
  lo50 295/575 = 0.513, hi50 400/760 = 0.526, hi90 510/990 = 0.515 ✔; +4 lo90 590/1120 = 0.527,
  lo50 845/1580 = 0.535, hi50 1350/2560 = 0.527, hi90 1810/3550 = 0.510 ✔ — all inside 0.498–0.566.
  Cumulative CFR at the +4 corners: lo90 3452/7065 = 48.9%, lo50 3707/7525 = 49.3%, hi50 4212/8505 =
  49.5%, hi90 4672/9495 = 49.2% ✔.

**Intervals.** Banded on the cumulative **increment**, so cumulative ≥ anchor at every quantile by
construction. Case increment medians 660 / 1140 / 1595 / 2025; death increment medians
345 / 605 / 850 / 1080.
- Case increments: +1 50% [575, 760] (−12.9%/+15.2%), 90% [455, 990] (−31.1%/+50.0%);
  +2 50% [960, 1360], 90% [750, 1780]; +3 50% [1290, 1960], 90% [950, 2660];
  +4 50% [1580, 2560] (−22.0%/+26.4%), 90% [1120, 3550] (−44.7%/+75.3%).
- The +1 band is *relatively* tighter than last run's on the downside (−31% vs −37%) because
  **155 of the 660-case median is already banked** (23% of the window is observed); the upside is
  held at +50% because counterweight (b) sizes an unquantifiable batch.
- Weekly-`new` bands are relatively wider than the cumulative-increment bands at later horizons,
  since a single interval's count is noisier than a multi-interval aggregate: +4 new 430
  [305, 580] / [190, 830]. The +4 new `hi90` is 93% above the median: a batch release or a stalled
  decline would land there, and no median is collapsed toward zero.
- Sanity in daily terms: +1 lo90 455 over 9 days = 50.6/day (remaining 7 days at 42.9/day, a 43%
  drop) and hi90 990 = 110/day (remaining 7 days at 119/day, +59%), against 75/day observed;
  +4 lo90 1120 over 30 days = 37.3/day (a halving over the month) and hi90 3550 = 118/day (+58%).
- Increments are non-decreasing across horizons at every quantile: cases lo90 455/750/950/1120;
  lo50 575/960/1290/1580; med 660/1140/1595/2025; hi50 760/1360/1960/2560; hi90 990/1780/2660/3550 ✔
  (deaths: 230/380/500/590; 295/505/685/845; 345/605/850/1080; 400/720/1035/1350;
  510/920/1360/1810 ✔).

### 3.2 Uganda

`numerical_data_uganda_cases.csv`: 15 of 20 cases arrived 2026-05-15 → 2026-06-05 in a burst
(1, 3, 2, 1, 2, 6, 1, 3 on 05-15/24/25/26/29 and 06-02/04/05), one further case 2026-06-21, then
**37 consecutive zero days** to the feed end 2026-07-28. Snapshot: imported 15, local 5 (onward
transmission did occur), 0 active contacts, 821/831 contacts completed 21-day follow-up (98.8%),
594/604 alerts verified (98.3%), 0 admissions, 18 recovered + 2 deaths = 20. Uganda CFR = 2/20 =
**10%**; tests per confirmed case = **3525/20 = 176**.

Zero-week count: weeks ending 06-28, 07-05, 07-12, 07-19, 07-26 are *observed* zeros; 08-02, 08-09,
08-16, 08-23, 08-30 are carried-forward zeros — **10 consecutive zero weeks**, **72 days** since the
last case.

**The hazard is set from Uganda's own realised record.** Nine distinct case-arrival days occurred in
DRC's outbreak weeks 1–6, then **zero in the following ten weeks**. Empirically 0 events in 10 weeks
gives a Jeffreys-style weekly point estimate ≈ 0.5/10 = **0.050**. Adopted weekly hazard **0.070** —
*lowered* from last run's 0.080 because (i) one more zero week accrued and (ii) DRC's weekly incidence
has fallen from ~615 to ~517 (§3.1), so the force of infection across the border is now declining;
the uplift above 0.050 prices the 35-day Uganda blind spot and the still-very-high DRC absolute level.
Per-interval hazards: +1 = 0.070 × 9/7 = **0.090**; +2/+3/+4 = **0.070** each. Cumulative
H = 0.090, 0.160, 0.230, 0.300 → P(no new case) = exp(−H) = 0.9139, 0.8521, 0.7945, 0.7408 →
**P(≥1 new case by +k) = 0.086, 0.148, 0.206, 0.259** (last run: 0.098, 0.167, 0.231, 0.290).

Detected introductions cluster (index + household); cluster-size distribution {1: 0.50, 2: 0.25,
3: 0.15, ≥4: 0.10}, mean 1.85 — anchored on Uganda's realised 15 imported + 5 local across ~9 arrival
days.

Quantiles of cumulative new cases (smallest x with P(≤x) ≥ q):
- +1: P(≤0) = 0.914 → 25th/50th/75th = 0; P(≤1) = 0.914 + 0.086×0.50 = 0.957 → 95th = 1.
- +2: P(≤0) = 0.852 → 75th = 0; P(≤1) = 0.926; P(≤2) = 0.963 → 95th = 2.
- +3: P(≤0) = 0.795 → 75th = 0; P(≤1) = 0.898; P(≤2) = 0.949; P(≤3) = 0.980 → 95th = 3.
- +4: P(≤0) = 0.741 < 0.75 → 75th = 1; P(≤1) = 0.870; P(≤2) = 0.935; P(≤3) = 0.974 → 95th = 3.
Adopted cum cases hi50 = 20, 20, 20, **21** and hi90 = **22, 22, 23, 23**; weekly-`new` hi90 held at
**2** at every horizon (deliberately **not** collapsed to zero). The +1/+2 hi90 of 22 exceeds the
strict quantile by one because the dashboard has now not refreshed for **35 days**: an event in
August would appear nowhere in the repo and would surface as a small cluster in a single refresh.
Holding hi90 at last run's level while cutting the hazard is the deliberate trade of a falling
importation risk against a worsening blind spot.

Deaths: a death can only arise from a new case (all 20 current cases resolved). P(death | new case) ≈
0.10–0.30 (Uganda's own 2/20 = 0.10, widened upward for a possible community-onset importation) →
P(≥1 new death by +4) ≈ 0.259 × 0.25 ≈ **0.065**. Median 0 new / 2 cumulative at every horizon;
new-death hi90 = 1 and cum-death hi90 = 3 held at every horizon including +1, justified by the 35-day
feed staleness rather than by the importation hazard alone (which gives only 0.022 at +1).

Non-median quantiles for Uganda are **marginal** (per-row) rather than path-additive: e.g. cum cases
hi50 = 21 at +4 while every `new` hi50 = 0, because P(≥1 in the +4 interval alone) = 1 − exp(−0.070)
= 0.068 < 0.25. This is stated rather than forced into false additivity.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k
versus now (endpoint, not the extreme touched; up-then-down → plateau).

**The regime at the anchor, and why the bins are re-based this run.** The current regime is now
**early, modest decline from a high peak**: the weekly case level went 640 (peak, w/e 08-16) → 562 →
517, the interpolation-free two-week trend is **−5.9%/week**, and the Rt proxy is **0.885**. Because
`continued_trend` means "the current regime persists", it now denotes **the modest decline
continuing** — roughly −4 to −6%/week compounding — not continued growth. The three change bins are
deviations from that: `peak_decline` = a materially **steeper**, established fall (the decline
accelerates); `plateau` = the decline **stops** and the level goes flat; `reacceleration` = a net
**upward** move. This re-basing is the single biggest structural change from the 2026-08-25 run and
is stated explicitly so the two files are comparable.

Operational bins on the net change in the weekly level at +k versus the ~517/week (73.9/day) level
now, scaled by horizon:

| horizon | peak_decline | continued_trend | plateau | reacceleration |
|---|---|---|---|---|
| +1 | net < −11% (< 460) | −11…−3% (460–502) | −3…+6% (502–548) | > +6% (> 548) |
| +2 | < −18% (< 424) | −18…−6% (424–486) | −6…+8% (486–558) | > +8% (> 558) |
| +3 | < −25% (< 388) | −25…−8% (388–476) | −8…+10% (476–569) | > +10% (> 569) |
| +4 | < −30% (< 362) | −30…−8% (362–476) | −8…+12% (476–579) | > +12% (> 579) |

The adopted numbers medians sit at **504 (−2.5%), 480 (−7.2%), 455 (−12.0%), 430 (−16.8%)** — on the
`continued_trend`/`plateau` boundary at +1 (which is why those two bins carry the most mass there),
and squarely inside `continued_trend` at +2…+4.

**DRC cases.**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.38 | 0.14 | 0.33 | 0.15 | 0.62 |
| +2 | 0.37 | 0.13 | 0.29 | 0.21 | 0.63 |
| +3 | 0.36 | 0.12 | 0.26 | 0.26 | 0.64 |
| +4 | 0.34 | 0.11 | 0.24 | 0.31 | 0.66 |

Each row sums to 1.00 and `continued_trend + any_substantial_change = 1`.
- `continued_trend` (0.38 → 0.34) is now the largest single bin at +2…+4 and rises marginally against
  the prior run's 0.35 at +1, but its **meaning has flipped from mild growth to mild decline** — the
  direct consequence of a second and third consecutive sub-1 weekly ratio and an Rt proxy of 0.885.
- `plateau` falls from 0.35 → **0.33/0.29/0.26/0.24**: with the level now clearly off its peak, the
  scenario "the fall simply stops" remains very live at +1 (the last nine days really have been flat
  at 73–78/day) but becomes progressively less likely as the epidemic's own control measures compound.
- `peak_decline` rises 0.15 → **0.31**, up from 0.14 → 0.27 last run. A month is long enough for a
  shallow decline to become a steep one once transmission chains are being closed, and 15 weeks of
  epidemic plus a saturating susceptible pool in the affected zones make acceleration credible. It is
  deliberately **not** the leading bin at +1: two weekly declines with record isolation occupancy and
  flat recovery throughput do not yet establish a steep fall.
- `reacceleration` eases 0.16 → **0.14** at +1 and to 0.11 at +4, but stays material and interior:
  the investigation queue's last reading (14673 on 08-05, 2.47× cumulative confirmations) is 27 days
  stale, the 07-22 batch demonstrates the release mechanism, four of the last eight SitRep grids were
  broken, and the record 896 isolation occupancy is a directly confirmable backlog that would appear
  as an upward step if lab capacity is added.

**DRC deaths.** Deaths lag cases ~1 week and the death series is later to bend, so every death-side
`any_substantial_change` is set **strictly below** the case-side value at the same horizon.

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.42 | 0.13 | 0.32 | 0.13 | 0.58 |
| +2 | 0.41 | 0.12 | 0.29 | 0.18 | 0.59 |
| +3 | 0.39 | 0.11 | 0.27 | 0.23 | 0.61 |
| +4 | 0.37 | 0.10 | 0.25 | 0.28 | 0.63 |

Death `any` (0.58, 0.59, 0.61, 0.63) < case `any` (0.62, 0.63, 0.64, 0.66) at every horizon ✔.
Two further specific reasons for the extra death-side inertia: the week-boundary death values at
08-16 and 08-30 are both interpolated (so the death-side "current regime" is measured with less
resolution), and deaths already resident in isolation units on 08-28 (active-case proxy 1756, §3.1e)
are largely locked in regardless of what incidence does over the next fortnight.

**Uganda.** Current regime: zero reported incidence for 10 weeks with a verified-closed chain
(0 active contacts, 98.8% follow-up completion, 20/20 resolved, 72 days since the last case, 176
tests per confirmed case).
- `continued_trend` = containment holds (still zero) — dominant, weakening slightly with horizon.
- `reacceleration` = net upward move off zero (re-importation or a resurfacing chain) — the dominant
  alternative, growing with the horizon as the hazard accumulates.
- `plateau` = a case or two appears and incidence settles at a very low non-zero level.
- `peak_decline` = near-vacuous prospectively for a country already at zero → held at 0.01 (interior,
  not 0.00).

| horizon | continued_trend | reacceleration | plateau | peak_decline | any |
|---|---|---|---|---|---|
| +1 | 0.93 | 0.04 | 0.02 | 0.01 | 0.07 |
| +2 | 0.88 | 0.08 | 0.03 | 0.01 | 0.12 |
| +3 | 0.83 | 0.12 | 0.04 | 0.01 | 0.17 |
| +4 | 0.78 | 0.16 | 0.05 | 0.01 | 0.22 |

Case-side `any` (0.07, 0.12, 0.17, 0.22) is deliberately just **below** the numbers model's
P(≥1 new case by +k) = 0.086, 0.148, 0.206, 0.259, because a single imported-and-isolated case is a
borderline "substantial change in dynamics". One hazard parameter, two views.

Uganda deaths: `any` = **0.04, 0.05, 0.07, 0.09** (continued_trend 0.96/0.95/0.93/0.91; reaccel
0.02/0.03/0.04/0.06; plateau 0.01/0.01/0.02/0.02; peak_decline 0.01 throughout). All ≤ the case-side
value ✔, and set a little above the pure product P(≥1 case) × P(death|case) = 0.022/0.037/0.052/0.065
to allow for a death hidden by the 35-day-stale feed.

These series are point-in-time, not cumulative, so they need not be monotone. Here DRC `plateau` and
`reacceleration` both fall with horizon while `continued_trend` drifts down slightly and
`peak_decline` rises steeply — mass migrating from "flat or up" toward "falling fast" as the horizon
lengthens, which the endpoint definition permits.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo):* 15 of Uganda's 20 cases are `imported_cases` and 5 are
   `local_cases` — cross-border spread from DRC has already happened, repeatedly, and produced onward
   generations. P(onward | importation) is demonstrably not small.
2. *Base rate (in-repo):* across 15.1 weeks (2026-05-14 → 2026-08-28 = 106 days) in which DRC reached
   5945 confirmed cases, **exactly one** country outside DRC recorded a case (Uganda), all of those
   importations in the first ~6 weeks (last Uganda case 2026-06-21). **Zero of the nine current
   neighbours has recorded a case in ~16 weeks.** A strong empirical brake on per-neighbour
   probabilities.
3. *Force of infection (in-repo):* DRC weekly incidence is now **517** (w/e 08-30), versus 562 the
   week before, the 640 peak, and the ~615 assumed by the prior run (ratio 517/615 = **0.841**);
   §3.1 says **decline**, and §4 puts only 0.47 of the +1 mass on plateau-or-up (was 0.51). Every
   per-neighbour +4 importation probability is therefore scaled **×0.90** from the 2026-08-25 run — a
   trim, but smaller than the full incidence ratio of 0.841, because the absolute level (~74
   cases/day) is still among the highest of the outbreak and cumulative exposure keeps accruing
   (Rwanda 0.085 → 0.077, South Sudan 0.074 → 0.067, ANY 0.330 → 0.304).
4. *Corridor geography:* inferred from (1) — the DRC epicentre must sit on a corridor with strong
   movement to Uganda. The repo has **no sub-national DRC data**, so the neighbour rank ordering by
   corridor proximity is a **structural prior**, as is relative control/preparedness (Rwanda and
   Kenya rated high-capacity; South Sudan and CAR low-capacity).
5. *Demonstrated interruption (in-repo):* 5465 travellers screened, 604 alerts of which 594 verified
   (98.3%), 831 contacts listed with 821 completing 21-day follow-up (98.8%), and 3525 persons tested
   — active border/alert control is in place regionally and appears to have worked, which is why
   every per-neighbour 4-week importation probability stays below 0.08.

**Construction.** A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the **cumulative forecast DRC incidence** in each window (from §3.1:
660, 1140, 1595, 2025 → fractions **0.3259, 0.5630, 0.7877, 1.0000**). This makes the spillover CSV a
mechanical function of the numbers CSV.

| neighbour | rationale (structural prior where noted) | imported +4 | local f_max |
|---|---|---|---|
| Rwanda | direct eastern-DRC border, densest formal cross-border traffic; strong response capacity partly offsets | 0.077 | 0.25 |
| South Sudan | borders NE DRC and N Uganda; weak surveillance, high informal movement | 0.067 | 0.45 |
| Burundi | South Kivu border, dense movement | 0.050 | 0.35 |
| Kenya | no DRC land border; exposure via the Uganda corridor + regional transit hub; strong detection | 0.038 | 0.25 |
| Tanzania | lake/land border with DRC and Uganda, lower-volume corridors | 0.033 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.024 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.024 | 0.32 |
| Zambia | southern DRC border, far from the inferred epicentre | 0.022 | 0.30 |
| Angola | south-western DRC border, farthest | 0.017 | 0.30 |

Σ p_i at +4 = 0.077+0.067+0.050+0.038+0.033+0.024+0.024+0.022+0.017 = **0.352**.

`ANY_NEIGHBOUR` imported = 1 − ∏(1−p_i), computed exactly from the rounded per-neighbour values:
- +1: 0.975×0.978×0.984×0.988×0.989×0.992×0.992×0.993×0.994 = 0.890380 → **0.110**
- +2: 0.957×0.962×0.972×0.979×0.981×0.986×0.986×0.988×0.990 = 0.817243 → **0.183**
- +3: 0.939×0.947×0.961×0.970×0.974×0.981×0.981×0.983×0.987 = 0.753838 → **0.246**
- +4: 0.923×0.933×0.950×0.962×0.967×0.976×0.976×0.978×0.983 = 0.696033 → **0.304**
Bounds `max_i p ≤ ANY ≤ Σ_i p` hold at every horizon: +1 0.025 ≤ 0.110 ≤ 0.115;
+2 0.043 ≤ 0.183 ≤ 0.199; +3 0.061 ≤ 0.246 ≤ 0.277; +4 0.077 ≤ 0.304 ≤ 0.352 ✔.

`local_transmission` = imported × f_max × lag_k, where f_max is the structural-prior
P(onward | imported) capacity ranking above and lag_k = (0.45, 0.68, 0.86, 1.00) accounts for the
~1–2 week delay to a second generation. Worked examples: South Sudan +2 = 0.038 × 0.45 × 0.68 =
0.01163 → 0.012; Rwanda +4 = 0.077 × 0.25 × 1.00 = 0.01925 → 0.019; Angola +1 = 0.006 × 0.30 × 0.45 =
0.00081 → 0.001 (floored at 0.001 to stay interior).
`ANY_NEIGHBOUR` local by the same product formula on the rounded locals:
- +1: Σ = 0.018, ∏(1−p) = 0.982139 → **0.018** (bound 0.004 ≤ 0.018 ≤ 0.018 ✔)
- +2: Σ = 0.046, ∏(1−p) = 0.954890 → **0.045** (0.012 ≤ 0.045 ≤ 0.046 ✔)
- +3: Σ = 0.079, ∏(1−p) = 0.923694 → **0.076** (0.021 ≤ 0.076 ≤ 0.079 ✔)
- +4: Σ = 0.120, ∏(1−p) = 0.885983 → **0.114** (0.030 ≤ 0.114 ≤ 0.120 ✔)
`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no
probability is 0.000 or 1.000 (minimum 0.001, maximum 0.304).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-08-28, no horizons)

**Signal 1 — observed-vs-expected CFR.** Reported confirmed CFR = 2862/5945 = **48.14%**; on the
resolved cohort 2862/(2862 + 1327) = **68.32%**; marginal same-interval (w/e 08-30) 266/517 =
**51.5%**; robust two-week marginal 573/1079 = **53.1%**. The only in-repo counterfactual for a
well-ascertained, early-treated BDBV cohort is Uganda: 2/20 = **10%** (18/20 recovered, all cases
detected via screening/contact tracing, **3525 tests for 20 confirmed = 176 tests per case**). The
DRC-vs-Uganda gap (0.53 vs 0.10) cannot plausibly be all care quality; a large part must be selective
confirmation of severe/fatal presentations in DRC.

**Signal 2 — community deaths / retro-confirmation.** The single-day +236 confirmed deaths on
2026-07-22 (64% of that day's +369 cases) is direct evidence of a standing pool of deaths not
confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and remains in `missing_columns` for every subsequent INSP fallback — the suspected-death
channel has been invisible for **seven weeks**.

**Signal 3 — testing / lab backlog: still unobservable, and now 27 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**; the
mirror's `latest_date` for that column is 2026-08-04 (13393). Ratio to cumulative confirmations
14673/5945 = **2.47:1** (was 2.69:1 last run) — but the numerator is 27 days stale while the
denominator kept growing, so the apparent improvement is an artifact of the frozen numerator and
**cannot be read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: a new record, against falling confirmations.**
`national_suspected_cases_in_isolation` read 808 (08-22), 792 (08-24), 770 (08-25), 843 (08-26),
**896 (08-28 — the maximum of the entire series; previous max 837 on 08-19)**. Suspects held per unit
of weekly confirmed incidence: 1.14 → 1.49 → **1.73** over three weeks (+52%). Rising suspect
throughput while confirmed incidence falls 8%/week is the signature of a **confirmation/testing
ceiling**, i.e. worsening case ascertainment at exactly the moment the reported curve turns down.
This is the primary reason DRC's reporting rate is revised **down** for a third consecutive run, and
the primary reason the numbers medians are not steeper.

**Signal 5 — contact follow-up.** DRC reports no contact-tracing completeness at all in this feed,
whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — publication-pipeline degradation.** In the last eight days, four dates needed direct
INSP gap fallbacks and every one shipped a partial or mislabelled grid: 08-23 (n°101, deaths in the
case column), 08-27 (n°105, same), 08-29 (n°107, same), 08-30 (n°108, cases in the recovered column
plus an unusable "39"). The mirror lags two days. No SitRep since 08-04/08-05 has carried
suspected-case, suspected-death or investigation-queue indicators. The channel through which
ascertainment is measured is presently unstable.

**Triangulation → one reporting-rate distribution per country × metric.** Signal 4 deteriorated
further (a *new* record occupancy against a *falling* confirmed curve), Signals 3 and 6 remain
unresolved. But Signal 1's cumulative-CFR *step* has decelerated sharply (+1.36 → +0.73 → +0.15 pp)
and the death series is falling in step with cases, both of which argue that the decline is at least
partly real rather than wholly a ceiling. DRC's rates are therefore revised down again, but by a
**smaller step** than last run (−0.010 on cases against −0.010, and −0.005 on deaths against −0.010),
with bands as wide as before.
- **DRC cases:** reporting_rate median **0.435** (was 0.445), 50% 0.350–0.535, 90% 0.255–0.665 →
  underreporting_rate 0.565 (0.465–0.650; 0.335–0.745), underreporting_factor 1/0.435 = **2.30**
  (50% 1.87–2.86; 90% 1.50–3.92).
- **DRC deaths:** better ascertained than cases (fatal cases are conspicuous, post-mortem swabbing
  exists, and Signal 2 shows they are eventually retro-confirmed): reporting_rate median **0.605**
  (was 0.610) (0.515–0.700; 0.395–0.815) → underreporting_rate 0.395 (0.300–0.485; 0.185–0.605),
  factor **1.65** (1.43–1.94; 1.23–2.53).
  Implied true CFR = 0.4814 × (0.435/0.605) = 0.4814 × 0.71901 = **0.3461** — the reported 48.1%
  overstates the true CFR by ~1.39×, and ~35% for BDBV with saturated care sits sensibly between
  Uganda's well-managed 10% and the reported confirmed-cohort 48.1–68.3%. Essentially unchanged from
  last run's 34.8%, i.e. the two revisions are internally consistent. This is the quantitative link
  to the CFR path in §3.1.
- **Uganda cases:** reporting_rate median **0.830** (was 0.840) (0.750–0.895; 0.610–0.945) →
  underreporting_rate 0.170, factor **1.20** (1.12–1.33; 1.06–1.64). Nudged *down* despite the extra
  zero week and despite 176 tests per confirmed case, because the dashboard has now not refreshed for
  **35 days**: an unrecognised community chain outside the traced network would be invisible for
  longer than at any prior run. The residual undercount reflects that possibility, not missed contacts
  (0 active contacts, 98.8% completion).
- **Uganda deaths:** reporting_rate median **0.910** (was 0.915) (0.860–0.948; 0.740–0.973) →
  underreporting_rate 0.090, factor **1.10** (1.05–1.16; 1.03–1.35).

"Uganda ≤ DRC" is read as **Uganda's underreporting ≤ DRC's underreporting** (equivalently Uganda's
reporting_rate ≥ DRC's). This is the only reading consistent with the data: 0 active contacts, 98.8%
contact follow-up completion, 98.3% alert verification, 176 tests per confirmed case, 20/20 outcomes
resolved and 5465 travellers screened, versus DRC's ≥14673-deep investigation queue, absent
contact-tracing metrics, record suspect-isolation occupancy and four broken SitRep grids in eight
days. Holds: 0.170 < 0.565 and 0.090 < 0.395 ✔.

Transforms are exact and quantile-consistent: `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo50_u = 1 − hi50_r, hi50_u = 1 − lo50_r, etc.);
`underreporting_factor` quantiles are the inverted-and-mirrored ones (lo50_f = 1/hi50_r,
hi90_f = 1/lo90_r, etc.). Spot checks: 1/0.535 = 1.869 → 1.87; 1/0.350 = 2.857 → 2.86;
1/0.665 = 1.504 → 1.50; 1/0.255 = 3.922 → 3.92; 1/0.740 = 1.351 → 1.35. No reporting_rate reaches
1.000 (maximum 0.973).

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-08-30)

This is the **recoverable** part of the shortfall; §6 is the permanent part. By construction
`still_unreported_+4` ≈ (and ≥) the §6 `underreporting_rate` for the same country/metric, the small
excess being backfill that lands after +4.

**Structural note — right-truncation is different this week for the two metrics.** The cohort week is
Mon 2026-08-24 → Sun 2026-08-30.
- For **cases**, the week is **calendar-complete**: cases(08-30) = 6100 is published (after the §1.1
  column repair). Only the *starting* value (08-23) is missing and is interpolated at 5583. This is a
  material improvement on the last two cohort weeks, where 2 of 7 case-days were unpublished at
  forecast time — and it directly lowers DRC's case-side `unreported_this_week`.
- For **deaths**, 6 of 7 days are observed (08-24…08-29) with the week-*ending* value (08-30)
  missing — the mirror image.
Three components remain: a ≤1-day calendar gap, ordinary notification/confirmation delay, and an
extra allowance for the unstable publication pipeline.

**DRC delay shape (from the data).** Lumpy, not smooth. The 07-22 event added +369 cases on a clean
base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean days ≈ **0.53 of a clean week**; and +236
deaths on a clean base of ~39/day → ≈ 197 retrospective deaths ≈ 5.1 clean days ≈ **0.72 of a clean
week**. The retrospective uplift is proportionally *larger* for deaths than for cases. Two smaller
in-repo examples: 08-09 added +172 cases against a ~90/day base ≈ **+80 catch-up in one day ≈ 0.12 of
a week**; and — new this run — **the 2026-08-22 case value (5514) was absent from last week's
snapshot of the same file and is present now**, i.e. a missing grid cell was backfilled within
~7 days (§1.1). `outdated_INSP_reports.csv` (3 supersessions, newest moved 2026-07-28) confirms
catch-up arrives in batches, mostly within ~1–2 weeks, with a thin tail.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 6100 − 5583 = **517** (calendar-complete, one
  interpolated endpoint).
- Calendar-complete estimate = **517** (no completion step needed this week).
- R_ever (eventual reported for that week) = 517 × **1.28** = 661.8 → **662**. The 1.28 uplift sits
  between the 07-22 batch's implied ×1.53 and no-further-reconciliation ×1.00; marginally below last
  run's 1.30 because the calendar is complete and the case column for this week is internally clean
  (increments 73, 57, 81, 75.5, 75.5, 77.5, 77.5; max/mean 1.10, no batch), while still elevated by
  the record 896 isolation occupancy (a confirmable backlog) and by four broken grids in eight days.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 662 / 0.435 = 1521.8 →
  **1522**.
- `unreported_this_week` = 1 − R_now/T = 1 − 517/1522 = 1 − 0.33968 = 0.66032 → adopted **0.660**
  (down from 0.757 last run — the fall is almost entirely the disappearance of the 2-day calendar
  gap, partly offset by the lower permanent reporting rate).
- Permanent shortfall = 1 − 0.435 = 0.565 (= §6's underreporting_rate).
  `still_unreported_+4` = **0.583** (0.018 above the permanent floor = the post-+4 tail).
- Total recoverable within 4 weeks = 0.660 − 0.583 = **0.077**.
- Split, *less* front-loaded than last run because the backfill is now pure confirmation catch-up
  rather than calendar gap-filling: 45/28/17/10% → **0.035, 0.022, 0.013, 0.007** (sum 0.077).
- Recursion: 0.660 − 0.035 = 0.625 → −0.022 = 0.603 → −0.013 = 0.590 → −0.007 = **0.583** ✔
  (≥ 0.565 ✔).

**DRC deaths arithmetic.**
- R_now = 2911 − 2680 = **231** (6 of 7 days, both week boundaries observed).
- Calendar-complete = 231 + Sunday at 0.92 × 38.5 = 231 + 35 = **266**.
- R_ever = 266 × **1.40** = 372.4 → **372** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry above, and because one calendar day is still missing). Marginally below last run's 1.42.
- T = 372 / 0.605 = 614.9 → **615**.
- `unreported_this_week` = 1 − 231/615 = 1 − 0.37561 = 0.62439 → adopted **0.624**.
- Permanent shortfall = 1 − 0.605 = 0.395; `still_unreported_+4` = **0.415** (tail 0.020).
- Recoverable = 0.624 − 0.415 = **0.209** (much larger than for cases — the correct asymmetry this
  week, since the death metric is the truncated one). Split 48/27/15/10% →
  **0.100, 0.056, 0.032, 0.021** (sum 0.209).
- Recursion: 0.624 − 0.100 = 0.524 → −0.056 = 0.468 → −0.032 = 0.436 → −0.021 = **0.415** ✔
  (≥ 0.395 ✔).

**Uganda.** The dominant truncation is *reporting cadence*, not ascertainment. The dashboard is
as-of 2026-07-28 with `dashboard_updated_relative` = **"Updated 35 days ago"**, and the case series
still ends 2026-07-28 at 66 rows — so **0 of the 7 cohort-week days (08-24 → 08-30) are observed**,
and the feed has now demonstrably stalled for five weeks. A Uganda case occurring in that window
would appear nowhere in the repo. Uganda therefore has a **high recoverable fraction and a low
permanent fraction** — the mirror image of DRC.
- Cases: `unreported_this_week` = **0.875** (raised from 0.800 → 0.820 → 0.850 → 0.865 → 0.875 as
  the staleness grew 7 → 10 → 21 → 28 → 35 days). Permanent shortfall = 0.170;
  `still_unreported_+4` = **0.195** (tail 0.025, up from 0.020 — a fifth stalled week makes a refresh
  within four weeks materially less certain). Recoverable = 0.875 − 0.195 = **0.680**, split
  41/28/19/12% → **0.279, 0.190, 0.129, 0.082** (sum 0.680). The front-load share is cut again
  (45% → 43% → 41%) for the same reason.
  Recursion: 0.875 − 0.279 = 0.596 → −0.190 = 0.406 → −0.129 = 0.277 → −0.082 = **0.195** ✔
  (≥ 0.170 ✔).
- Deaths: `unreported_this_week` = **0.882** (marginally above cases: a death in a stalled feed is
  equally invisible, and Uganda publishes no separate mortality channel). Permanent = 0.090;
  `still_unreported_+4` = **0.115** (tail 0.025). Recoverable = 0.767, split 43/28/18/11% →
  **0.330, 0.215, 0.138, 0.084** (sum 0.767).
  Recursion: 0.882 − 0.330 = 0.552 → −0.215 = 0.337 → −0.138 = 0.199 → −0.084 = **0.115** ✔
  (≥ 0.090 ✔).

All `still_unreported_fraction` medians are non-increasing in the horizon (DRC cases
0.625 > 0.603 > 0.590 > 0.583; DRC deaths 0.524 > 0.468 > 0.436 > 0.415; Uganda cases
0.596 > 0.406 > 0.277 > 0.195; Uganda deaths 0.552 > 0.337 > 0.199 > 0.115), and so are every one of
the lo90/lo50/hi50/hi90 series; all fractions lie in [0, 1]; the identity
`unreported_this_week = Σ late_report_+k + still_unreported_+4` holds exactly at the median for all
four country × metric combinations. `horizon_week_ending` values (09-06, 09-13, 09-20, 09-27) are
identical to the numbers/turning-points/spread `horizon_date` values ✔.

---

## 8. Cross-deliverable coherence (the point of the combined pass)

1. **Numbers ↔ turning points.** The numbers median now **declines** (weekly level 517 → 504 → 480 →
   455 → 430, net −16.8%), so the turning-point bins are re-based: `continued_trend` now *means* the
   modest decline persisting and is the largest bin at +2…+4 (0.37/0.36/0.34), while `peak_decline`
   — a materially steeper fall — climbs from 0.15 to **0.31**, and `reacceleration` is trimmed to
   0.14 → 0.11 because a declining median cannot coexist with heavy upward mass. The explicit
   four-scenario mixture in §3.1 reproduces the adopted medians from exactly those weights: the +1
   mixture mean is **503.9** against an adopted 504, and the +4 mixture mean 439.7 / median 425.7
   brackets the adopted 430, with mean > median confirming the right skew in the bands. `plateau +
   peak_decline` is 0.48 at +1 and 0.55 at +4 — meaningful, as a flattening/turning median requires.
   Uganda: numbers P(≥1 new case by +k) = 0.086/0.148/0.206/0.259 and turning-point case `any` =
   0.07/0.12/0.17/0.22 come from the same weekly hazard 0.070, the latter shaded down because a single
   isolated importation is a borderline regime change.
2. **Numbers ↔ underreporting.** DRC's reporting rate was revised **down** again (cases 0.445 →
   0.435, deaths 0.610 → 0.605) on the new-record isolation-occupancy signal, and the numbers
   intervals stay correspondingly wide: the +4 case 90% band spans [1120, 3550] = [−45%, +75%]
   (last run [−52%, +67%]) — the *upside* is wider this run and the downside slightly narrower,
   which is the correct asymmetry when the median has just been cut by 25% and the main residual risk
   is that the observed fall is a confirmation ceiling that unwinds. The case-vs-death ascertainment
   gap (0.435 vs 0.605, ratio 0.719) is exactly what makes the reported CFR of 48.14% imply a true
   CFR of **34.6%** — unchanged from last run's 34.8%, confirming the two revisions are mutually
   consistent — and the forecast marginal CFR path (0.523 → 0.535) sits inside the observed
   same-interval range 0.498–0.566 and straddles the robust two-week observation (0.531). Signal 4
   is also the mechanism that makes a *reported* decline compatible with a *true* epidemic that may
   be declining more slowly, which is why the upside tail of the numbers bands is the fatter one.
3. **Late-reporting ↔ underreporting.** `still_unreported_+4` ≥ `underreporting_rate` in all four
   country × metric pairs, by a deliberately small tail: DRC cases 0.583 vs 0.565 (+0.018); DRC
   deaths 0.415 vs 0.395 (+0.020); Uganda cases 0.195 vs 0.170 (+0.025); Uganda deaths 0.115 vs 0.090
   (+0.025). Same order of magnitude throughout, and the recoverable backfill (0.077 / 0.209 /
   0.680 / 0.767) is **not** double-counted as permanent undercount — it is defined as the difference
   between the truncation-inflated `unreported_this_week` and the permanent floor from §6. The
   DRC case-side recoverable collapsed from 0.182 to 0.077 this run for a concrete, auditable reason:
   the cohort week's calendar is complete for cases, so there is almost nothing left to *recover*.
4. **Late-reporting ↔ numbers.** The metric-level asymmetry is carried through consistently. For
   **cases**, `unreported_this_week` fell to 0.660 and the cohort week is calendar-complete, so the
   observed 517 is taken close to face value and the +1 case band is *relatively tighter on the
   downside* (−31% vs −37% last run) — 155 of the 660-case median is already banked. For **deaths**,
   the week-ending value is missing and `unreported_this_week` stays high at 0.624 with a large
   recoverable 0.209, so the +1 death median is built on a Sunday-completed estimate and the death
   bands are held wide (+1 90% = [230, 510] = −33%/+48%). The recent dip is nonetheless read
   **cautiously rather than aggressively**: the median declines at −4 to −5.5%/week against an
   observed two-week trend of −5.9%/week, precisely because a 1.73 suspects-held-per-confirmation
   ratio (up 52% in two weeks) means part of the dip is a confirmation ceiling. Uganda's very large
   `unreported_this_week` (0.875/0.882) is the direct justification for holding cum-case hi90 at 22 at
   +1 and +2 (one above the strict quantile) and new-death hi90 at 1 at every horizon, even while the
   importation hazard was cut from 0.080 to 0.070/week.
5. **Spillover ↔ the rest.** Same affected set (DRC; Uganda), same anchor (2026-08-28), same horizon
   dates (09-06, 09-13, 09-20, 09-27), same `days_from_anchor` (9, 16, 23, 30). The +1…+3 scaling
   fractions (0.3259, 0.5630, 0.7877) are the numbers CSV's own cumulative case increments divided by
   the +4 increment, so a change in §3.1 propagates mechanically. The ×0.90 trim on every +4
   importation probability is the direct consequence of §3.1's decline (weekly incidence 615 assumed
   → 517 realised, ratio 0.841) and §4's shift of mass away from growth; Uganda's own re-importation
   hazard in §3.2 was cut on the same logic (0.080 → 0.070 per week), and the two are the same
   parameter viewed from two sides. Because the decline is shallow and the absolute level still high,
   the trim is modest — the eastern-border neighbours (Rwanda 0.077, South Sudan 0.067, Burundi
   0.050) remain the highest, and the ~16-week zero-neighbour base rate plus the demonstrated
   screening/alert apparatus keep every per-neighbour 4-week probability below 0.08.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16 (640
cases / 362 deaths) and has now fallen for two consecutive weeks to ~517 cases and ~266 deaths in the
week to 2026-08-30 — an interpolation-free −5.9%/week and an Rt proxy of 0.885 — so the four-week
central path declines to ~430 cases/week, adding ~2025 cases and ~1080 deaths to reach ~7970 / ~3942
by 2026-09-27, with `continued_trend` now meaning *continued decline* and `peak_decline` (a steeper
fall) climbing to 0.31 by +4; but with suspect-isolation occupancy at a record 896 — 1.73 suspects
held per weekly confirmation, up 52% in two weeks — part of the fall is a confirmation ceiling, so
DRC reporting rates are cut again to 0.435 (cases) and 0.605 (deaths), a true epidemic ~2.30× the
reported one with a true CFR near 34.6%; the current week is ~66% unreported for cases (down sharply,
because its calendar is complete for the first time in three weeks) and ~62% for deaths, and the
four-week chance that at least one of the nine neighbours records an imported case eases to ~30%.
