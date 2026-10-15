# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-10-13 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from
the in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor
ranking, relative preparedness, generation-lag factors, delay-share splits, bin widths) are flagged as
**structural priors**.

**Headline: the decline has stalled.** The week to 2026-09-27 published at 383 confirmed cases, the week
to 2026-10-04 published at **487** (last run completed it to 449 — a 7.8% under-estimate), and the week
to 2026-10-11, with six of seven days observed, completes to **~431**. The last four weekly case levels
read **475 → 383 → 487 → 431**: a log-linear fit through them gives **−0.5%/week**, i.e. a flat plateau,
against **−5.3%/wk** on five points, **−6.4%** on six and **−4.7%** on seven. Two consecutive rounds
(−9%/wk, then −7%/wk) have now under-forecast. The adopted central path this run is **−3.75%/week**
averaged over the window, from a near-trend base of 430, with the Rt proxy re-read at **0.88–1.00**
(last run 0.83–0.95; two runs ago 0.72–0.85).

**Prior-round calibration — the second consecutive UNDER-forecast, but a much smaller one.**
The 2026-10-06 round (authoritative `_v2` files; anchor 2026-10-02 = 8442 / 4080) put its +1 (horizon
2026-10-11, 9-day window 10-03 → 10-11) at **528** new cases (cumulative 8970) and **264** new deaths
(cumulative 4344).

| metric | prior +1 median | realised 10-03→10-10 (8 of 9 days) | + Sun 10-11 (§3.1) | total vs median | percentile in band |
|---|---|---|---|---|---|
| cases | 528 | 8978 − 8442 = **536** | +56 | **≈ 592** (+12.1%) | between hi40 579 and hi50 594 → **74.3rd** |
| deaths | 264 | 4336 − 4080 = **256** | +30 | **≈ 286** (+8.3%) | between hi30 286 and hi20 278 → **65.0th** |

Interpolation (cases): 70 + 5 × (592 − 579)/(594 − 579) = 70 + 4.33 = **74.3rd percentile**.
Deaths: 286 is exactly hi30 → **65.0th percentile**.
**Run record: over, under, over, over, UNDER (91st/83rd pct), under (74th/65th pct).** The last three
rounds have all under-forecast, and the two most recent were both built on an assumed sustained steep
decline. The decline is real over 6–8 weeks but it is **shallower and noisier** than the last two rounds
priced in.

**What changed as a result of that score:**
(i) the central weekly decline is cut from −7.0% to **−3.75%/wk**, set explicitly between the 4-week fit
(−0.5%) and the 5–7-week fits (−4.7 to −6.4%) rather than at the steep end;
(ii) the projection base is still a mean-reversion blend, but the current week (431) now sits almost
exactly on the trend fit (423.6), so the blend barely moves it (428 → base 430) — unlike last run where
the gap was 449 vs 412;
(iii) the mild right skew (σ_up > σ_dn) is **kept**, because a 74th-percentile outcome is on the same
side again;
(iv) `reacceleration` is raised sharply at every horizon (cases 0.31 / 0.25 / 0.20 / 0.17 against last
run's 0.19 / 0.14 / 0.10 / 0.09) and the `continued_trend` corridor is re-based onto a shallow decline;
(v) the per-neighbour +4 importation probabilities are scaled **×1.02** (last run ×1.10) — the 4-week
forward incidence is 7% higher but another case-free neighbour week has accrued;
(vi) the case reporting rate is cut 0.458 → **0.450** on the new isolation-stock evidence below.

**Three data events this week, all traceable in-repo.**
1. **The standing suspect pool jumped to a record.** `national_suspected_cases_in_isolation` weekly means:
   855.6 (w/e 09-13) → 902.7 (09-20) → 840.4 (09-27) → 843.8 (10-04, 6 days) → **962.8** (10-11, 6 days),
   with a single-day peak of **1066 on 10-06**. That is **+14.1% week on week** and the highest weekly
   mean in the series. Suspects held per unit of weekly confirmed incidence: 1.73 → **2.23**. The pool is
   now *growing*, not flat (last run) and not draining (two runs ago).
2. **Publication state deteriorated.** The GitHub mirror's `latest_date` is **2026-10-06** for all four
   populated columns (8728 / 4205 / 2269 / 1066); 10-07 → 10-10 rest on INSP fallbacks alone, with no
   second source. Within the current cohort week, **10-07 and 10-08 carry no confirmed counts** in the
   CSV because the only available parse returned the sentinel pair `cases="4", deaths="2"` (the same
   sentinel the metadata shows being overridden by the mirror on 10-01, 10-04, 10-05 and 10-06). And
   **2026-10-03 has no row at all** — SitRep n°142 is absent (n°141 = 10-01, n°143 = 10-04). Three of the
   eight days 10-03 → 10-10 therefore carry no confirmed counts. This does **not** damage the forecast
   target, because the series is cumulative: the 10-09 row absorbs 10-07 and 10-08 (8914 − 8728 = 186
   over three days = 62.0/day), and the 10-04 row absorbs 10-03.
3. **Last run's 09-23/24/25 column-shift artefact is corrected in this refresh.** Those dates now read
   isolation 893 / 848 / 828 (they read 453 / 446 / 474 last run) and `recovered` 1966 / 2001 / 2033
   (they read 70 / 56 / 43 — the daily new case counts). Last run diagnosed this correctly; the refreshed
   file confirms the diagnosis and the clean weekly isolation mean for w/e 09-27 is **840.4**, not 828.5.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered, plus suspected flow, suspected-in-isolation and suspected-under-investigation, 2026-05-14 → **2026-10-10** (141 dated rows). Cases and deaths present and monotone wherever populated; blank on **2026-10-07** and **2026-10-08**; no row for **2026-10-03** or **2026-06-28**; deaths blank on 2026-09-16 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP (Institut National de Santé Publique, RDC) SitReps plus the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-10-06** (cases 8728, deaths 4205, recovered 2269, isolation 1066). `insp_fallback` for **2026-10-10**, SitRep **n°149** (`insp.cd/sitrep-n149-mve-bdbv-10-10-2026/`), values 8978 / 4336 / 2356 / 945. `insp_gap_fallbacks` also supply 10-09 (n°148, 8914 / 4315), and for 10-07 (n°146) and 10-08 (n°147) return the sentinel `"4"` / `"2"` for the confirmed columns. `github_parser_conflicts` show the same sentinel resolved `github_retained` on 10-01, 10-04, 10-05, 10-06. `suspected_cases` / `…_under_investigation` still stale at **2026-08-04/05**; `suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28** (66 rows), cumulative **20**; last non-zero day **2026-06-21** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, current_admissions 0, active_contacts 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 77 days ago"** (70 last run), `case_series_end` 2026-07-28 → the Uganda feed has not refreshed for **eleven weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga **1308**, Mutwanga/Mpondwe **1047**, Mahagi/Goli **593**, Aru/Vurra **566**, Ariwara/Odramacaku **448**, Boga/Ntoroko Main **264**, Binza/Busanza **131**; total **4357/day**, all in **Ituri (4 PoEs) and Nord Kivu (3)**. `flowminder_short_trips` cohort origin zones: Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri); Beni, Butembo, Katwa (Nord-Kivu). Snapshot unchanged since `checked_at` **2026-07-27** |
| `data/processed/outdated_INSP_reports.csv` | Still **5** logged SitRep supersessions; newest still 2026-10-05 (the 10-01 n°140 → n°141 re-issue). **No new supersession this week** |
| `reasoning/2026-10-06_all-forecast_v2.md`, `forecasts/all/numbers/2026-10-06_v2.csv` | Prior companion — used as a prior and scored above and in §§3–7, not copied |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts,
isolation occupancy and the investigation backlog are used only as ascertainment/capacity signals and
are never added to the forecast target.

**Authority ordering and disagreements resolved.** INSP SitReps are primary; the mirror derives from the
same SitReps. Where both are populated (through 10-06) they agree exactly. After 10-06 only INSP is
available, so **10-07 → 10-10 are uncorroborated**; this is noted as a weakening of Signal 6 in §6 and
as extra band width at +1 in §3.2, but the values are used as published because the series stays monotone
and the implied daily rate (62.0/day over the three days absorbed into 10-09) is identical to the
observed 10-05/10-06/10-10 rate (62, 63, 64). The `github_parser_conflicts` uniform `github_retained`
resolutions and the two `insp_parser_preferred_overrides` (08-08, 08-25) are inherited unchanged.
There are no WHO or aggregator series in the repo.

**Interpolations required:** none inside the forecast window. 2026-06-28 remains the only absent row far
from the window. The missing 10-03 row and the blank 10-07/10-08 rows need **no repair** because every
weekly difference used here is taken between dates that *are* populated (Sunday-to-Sunday, or
Saturday-to-Saturday for the Mon–Sat footprint). The single *estimate* inside the window is the
incomplete week ending Sunday **2026-10-11**, completed from six observed days by the Sunday factors in
§3.1 — a completion, not a repair.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-10-13** (pipeline runtime contract); information cutoff **2026-10-13T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday; 2026 is not a leap year; cumulative days through September =
  273. doy(10-13) = 286; (286 − 1) mod 7 = 285 − 280 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(10-11) = 284; 283 mod 7 = 3 → Thu + 3 = **Sunday** ✔;
  doy(10-10) = 283 → **Saturday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-10-10** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths. **Anchor: 8978 confirmed cases, 4336 confirmed deaths.** One shared value across
  all five CSVs. (10-11, 10-12 and 10-13 carry no row; 10-07/10-08 carry no confirmed counts.)
- Horizons = the first four Sundays strictly after 2026-10-13.

| horizon | horizon_date | days_from_anchor | interval covered | length |
|---|---|---|---|---|
| +1 | 2026-10-18 | **8** | 10-11 → 10-18 | **8 days** |
| +2 | 2026-10-25 | **15** | 10-19 → 10-25 | 7 days |
| +3 | 2026-11-01 | **22** | 10-26 → 11-01 | 7 days |
| +4 | 2026-11-08 | **29** | 11-02 → 11-08 | 7 days |

  doy: 10-18 = 291, 10-25 = 298, 11-01 = 305, 11-08 = 312; (d − 1) mod 7 = 3 in each case → all Sundays ✔.
  days_from_anchor = 291 − 283 = 8; 298 − 283 = 15; 305 − 283 = 22; 312 − 283 = 29 ✔.
  The **+1 bridging interval is 8 days**: the unpublished Sunday 10-11 (which closes the cohort week)
  plus the full calendar week 10-12 → 10-18. None of it is observed.
- `current_week_ending` (late-reporting cohort) = **2026-10-11**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-10-05 → Sun 2026-10-11. **6 of 7 days observed for both metrics**
  (10-05 … 10-10, with 10-07/10-08 absorbed into the 10-09 cumulative); the one missing day is Sunday,
  worth ~12.9% of a case week and ~14.3% of a death week. Its horizons +1…+4 end 10-18, 10-25, 11-01,
  11-08 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Countries with only isolated imported or medevac cases and no DRC land
  border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline since mid-August is attributed to non-pharmaceutical response (case finding, isolation, safe
  burial) and depletion of the initial chains after 21 weeks. The repo gives no quantitative measure of
  response intensity, so the *size* of that effect is inferred only from the observed incidence and death
  trajectories — stated as a limitation. The one new capacity signal this week (the isolation stock up
  14% to a record 963) points the other way and is priced into the right tail, not the median.

---

## 3. Deliverable 1 — Numbers

### 3.1 Weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns.

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-08-23 | 5584 | **563** | 2680 | **302** | 0.536 |
| 2026-08-30 | 6100 | **516** | 2950 | **270** | 0.523 |
| 2026-09-06 | 6686 | **586** | 3226 | **276** | 0.471 |
| 2026-09-13 | 7258 | **572** | 3510 | **284** | 0.497 |
| 2026-09-20 | 7733 | **475** | 3732 | **222** | 0.467 |
| 2026-09-27 | 8116 | **383** | 3924 | **192** | 0.501 |
| 2026-10-04 | 8603 | **487** (last run estimated 449) | 4148 | **224** (estimated 222) | 0.460 |
| 2026-10-11 | 9034\* | **431\*** | 4366\* | **218\*** | 0.506\* |

\* Sunday-completed from six observed days (10-05 … 10-10).

**Completing the cohort week 2026-10-11 (one day missing, Sunday).**
Observed Mon–Sat = 8978 − 8603 = **375** cases; daily increments 62, 63, [62, 62, 62 as the three-day
10-09 block], 64 — mean 62.5/day, max/mean = 64/62.5 = **1.024**, the smoothest six-day run in the whole
record (contrast 07-22, max/mean ≈ 5 — the demonstrated batch signature). No batch artefact.
Deaths Mon–Sat = 4336 − 4148 = **188**; increments 30, 27, [36.7 × 3], 21.

*Sunday factor (increment ÷ mean daily rate of the week it closes), cases:* w/e 08-16 76/91.43 = 0.831;
08-23 70/80.43 = 0.870; 08-30 59/73.71 = 0.800; 09-06 82/83.71 = 0.980; 09-13 58/81.71 = 0.710;
09-20 61/67.86 = 0.899; 09-27 49/54.71 = 0.896. Mean 5.986/7 = **0.855**; last four 0.871.
For w/e 10-04 only the Sat+Sun pair is separable (8603 − 8442 = **161**; week mean 487/7 = 69.57 →
combined factor **2.314** against the assumed 1.918) — if Saturday took its mean 1.063 the implied Sunday
is **1.251**. Including that as an eighth observation: (5.986 + 1.251)/8 = **0.905**. **Adopted 0.90.**
*Sunday factor, deaths:* 1.011, 0.881, 1.011, 1.293, 0.863, 1.041, 0.838 → mean 6.938/7 = **0.991**;
w/e 10-04 Sat+Sun = 4148 − 4080 = 68, week mean 32.0 → combined 2.125, implied Sunday 1.039 with
Saturday at its mean 1.086. Eight-observation mean **0.997**. **Adopted 1.00.**

- **Cases.** Sunday share = 0.90/7 = 0.12857 → Mon–Sat = 0.87143 W → W = 375/0.87143 = **430.3**.
  Cross-check by the Mon–Sat share of complete weeks: 564/640 = 0.8813; 493/563 = 0.8757;
  457/516 = 0.8857; 504/586 = 0.8601; 514/572 = 0.8986; 414/475 = 0.8716; 334/383 = 0.8721 →
  mean 6.1451/7 = **0.8779** → W = 375/0.8779 = **427.1**; last-four mean 0.8756 → 428.3.
  Cross-check by the Mon–Fri share (Mon–Fri 10-05 … 10-09 = 8914 − 8603 = **311**): shares 0.722, 0.776,
  0.700, 0.720, 0.747, 0.749, 0.669 (w/e 09-27), 0.669 (w/e 10-04, 326/487) → 8-week mean **0.719**,
  last four **0.7085** → W = 311/0.719 = 432.5 and 311/0.7085 = 438.9.
  **Adopted W = 431**, Sunday 10-11 ≈ **56**. Implied Sunday factor 56/61.6 = 0.91 ✔ self-consistent.
  cases(10-11) ≈ 8603 + 431 = **9034**.
- **Deaths.** Sunday share = 1.00/7 = 0.142857 → Mon–Sat = 0.857143 W → W = 188/0.857143 = **219.3**.
  Mon–Sat share of complete weeks: 0.8556, 0.8742, 0.8556, 0.8152, 0.8768, 0.8514, 0.8802 → mean
  **0.8584** → W = **219.0**. The Mon–Fri route (167/0.703) gives **237.6**, but Saturday 10-10's
  increment of 21 is well below any observed Saturday (factor 0.67 vs a 1.086 mean), so the Mon–Fri route
  is over-weighting a distorted within-week attribution (10-07/10-08 blank). The CFR route
  (0.483 × 431) gives **208**. **Adopted W = 218**, Sunday 10-11 ≈ **30**; implied Sunday factor
  30/31.1 = 0.96, right at the 0.991 mean ✔. deaths(10-11) ≈ 4148 + 218 = **4366**.
  Judgement call: 218 is the Mon–Sat-share value nudged 0.5% toward the CFR route; it leaves the week's
  implied CFR at 218/431 = **0.506**, above the four-week robust 0.483 but inside the observed range.

**Growth — the central finding.**
- **Log-linear fits on the weekly case level** (ln y on x = 0, 1, …; slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²):
  - 3 points (383, 487, 431): Σ = +0.11808, Σ(x−x̄)² = 2 → **+0.0590/wk = +5.9%**
  - 4 points (475, 383, 487, 431): Σ = −0.025685, Σ = 5 → **−0.0051/wk = −0.5%**
  - 5 points (572, 475, 383, 487, 431): Σ = −0.54111, Σ = 10 → **−0.0541/wk = −5.3%**
  - 6 points (586, 572, 475, 383, 487, 431): Σ = −1.116985, Σ = 17.5 → **−0.0638/wk = −6.4%**
  - 7 points (516, 586, 572, 475, 383, 487, 431): Σ = −1.31123, Σ = 28 → **−0.0468/wk = −4.7%**
- **Rolling 7-day windows aligned to the anchor** (cum(d2) − cum(d1−1)), truncation-free:
  09-04 = 6522 − 5945 = **577**; 09-11 = 7113 − 6522 = **591**; 09-18 = 7614 − 7113 = **501**;
  09-25 = 7989 − 7614 = **375**; 10-02 = 8442 − 7989 = **453**; 10-09 = 8914 − 8442 = **472**.
  Ratios 1.024, 0.848, 0.749, 1.208, 1.042. Log-linear slope on the six = **−0.0598/wk (−6.0%)**
  (Σ = −1.045885, Σ(x−x̄)² = 17.5); on the **last four** = **+0.0010/wk (+0.1%)** (Σ = +0.005036, Σ = 5).
- **Interpolation-free 14-day blocks.** 09-26→10-09 = 8914 − 7989 = **925** (66.1/day);
  09-12→09-25 = 7989 − 7113 = **876** (62.6/day); 08-29→09-11 = 7113 − 6186 = **927** (66.2/day);
  08-15→08-28 = 5945 − 4843 = **1102** (78.7/day). Successive two-week ratios 0.8412, 0.9450, 1.0559 →
  per-week 0.9172, 0.9721, 1.0276. **The last two blocks average 0.9999 → 0.0%/week.**
- **Three-week moving averages** (de-oscillated): 558, 544.3, 476.7, 448.3, **433.7**.
  (433.7/558)^(1/4): ln 0.7772 = −0.25207, /4 = −0.0630 → **−6.1%/wk**; last two steps
  (433.7/476.7)^(1/2): ln 0.9098 = −0.09452, /2 = −0.04726 → **−4.6%/wk**.
- **Four-week block means.** (475+383+487+431)/4 = **444.0** against (563+516+586+572)/4 = **559.25** four
  weeks earlier: ln(444/559.25) = ln 0.7939 = −0.23077, /4 = −0.05769 → **−5.6%/wk**.
- **Rt proxy**, R ≈ exp(2 × weekly log-growth) with a ~2-week EVD generation interval: 4-wk fit →
  exp(−0.0103) = **0.990**; 5-wk → 0.897; 6-wk → 0.880; 7-wk → 0.911; rolling-7 six-point → 0.887;
  rolling-7 last four → 1.002. **Adopted read: Rt ≈ 0.88–1.00**, central ~0.93.
  Halving time at the adopted central −3.75%/week = ln2/0.03824 = **18.1 weeks**.
- **Deaths.** Weekly level 367 → 302 → 270 → 276 → 284 → 222 → 192 → 224 → **218**; ratios 0.823, 0.894,
  1.022, 1.029, 0.782, 0.865, 1.167, **0.973**. Log-linear fits: 3 points **+6.4%**; 4 points **+1.0%**;
  5 points **−5.2%**; 6 points **−5.8%**; 7 points **−5.2%**. Rolling 7-day deaths: 09-04 **272**;
  09-11 = 3437 − 3134 = **303**; 09-18 = 3676 − 3437 = **239**; 09-25 = 3852 − 3676 = **176**;
  10-02 = 4080 − 3852 = **228**; 10-09 = 4315 − 4080 = **235**; six-point slope = **−0.0540/wk (−5.4%)**.
  Death Rt proxies 0.890–1.020, central ~0.94 — **the same regime as cases**, which is the key symmetry
  check: a lab/testing artefact would move cases without deaths; these move together.
- Adopted current level: **431 cases / 218 deaths per week (61.6 / 31.1 per day)**. Corroborating case
  estimates: rolling-7 to 10-09 = 472 (67.4/day), Mon–Sat 62.5/day, last two 14-day blocks 62.6–66.1/day.

**Counterweights that shape the bands.**
(a) **The plateau is real reported transmission, not a case-side artefact** — deaths plateaued with cases
    (4-week slopes −0.5% cases / +1.0% deaths; 6-week −6.4% / −5.8%).
(b) **The isolation stock is at a record and rising** (weekly mean 843.8 → **962.8**, +14.1%; peak 1066 on
    10-06; 2.23 suspects per unit weekly confirmed incidence, ~15.5 days' worth of confirmations at
    62/day). A growing releasable pool with the 07-22 batch as a demonstrated release mechanism is the
    principal reason the **right** tail stays the wider one.
(c) The investigation queue's last reading (14673 on 08-05) is **66 days stale**; 14673/8978 = 1.63:1 is
    an artefact of a frozen numerator and cannot be read as improvement. Upside batch risk that cannot be
    ruled out or sized.
(d) **Case-management throughput is flat.** Cumulative recovered 2269 (10-06) → 2356 (10-10): 87 over
    4 days = **21.8/day**, against 23–26/day over the last seven weeks — if anything slightly down. No
    basis for assuming a sharply falling marginal CFR.
(e) **Active-case proxy (cases − deaths − recovered) keeps edging up.** 2096 (09-26), 2149 (10-02),
    2254 (10-06), **2286 (10-10)**. Arithmetic for the current week: 431 new − 218 deaths − ~153 recovered
    = **+60**. The pool is not shrinking.

**Read adopted:** the reported epidemic peaked in the week to 2026-08-16 (640 cases / 367 deaths) and has
since fallen at roughly **−5 to −6%/week over 6–8 weeks** but has been **flat for the last four weeks**
(475 / 383 / 487 / 431) while oscillating ±15–25% week to week. Current level ~431 cases and ~218 deaths
per week; Rt proxy 0.88–1.00. No pharmaceutical effect invoked.

**Central path (cases) — mean reversion, then a shallow decline.**
Trend-fitted values at w/e 10-11: 5-point regression — intercept = 6.14297 + 2 × 0.054111 = 6.251192,
at x = 4 → 6.251192 − 0.216444 = 6.034748 → **418.1**; 6-point — 6.181362 + 2.5 × 0.063828 = 6.340932,
at x = 5 → 6.340932 − 0.31914 = 6.021792 → **412.7**; 7-point → **424.6**; 4-point → **439.0**.
Mean of the four = 1694.4/4 = **423.6**. Observed completion **431**.
Blend 0.6 × 431 + 0.4 × 423.6 = 258.6 + 169.4 = 428.0 → **base 430** (the gap is only 1.7%, versus 9% last
run, so mean reversion barely bites this week).
Weekly ratios applied: **0.970, 0.965, 0.960, 0.955** — a mild *steepening*, because the 4-week read
(flat) deserves most weight on the nearest step while the 5–7-week read (−5 to −6%) deserves increasing
weight further out. Net over four weeks: 0.97 × 0.965 × 0.96 × 0.955 = **0.858171**;
ln 0.858171 = −0.152957, /4 = −0.038239 → **−3.75%/week average**.

| week ending | weekly level | derivation |
|---|---|---|
| 2026-10-11 | **431** (est) | completed cohort week; base for projection 430 |
| 2026-10-18 | **417** | 430 × 0.970 = 417.1 |
| 2026-10-25 | **402** | 417 × 0.965 = 402.4 |
| 2026-11-01 | **386** | 402 × 0.960 = 385.9 |
| 2026-11-08 | **369** | 386 × 0.955 = 368.6 |

- **+1 (8 days, 10-11 → 10-18):** the unpublished Sunday 10-11 (**56**) + the week ending 10-18 (**417**)
  = **473**.
- +2 **402**; +3 **386**; +4 **369**.
Cumulative cases = 8978 + 473 = **9451**; +402 = **9853**; +386 = **10239**; +369 = **10608**.
Σ of the four `new` medians = 473 + 402 + 386 + 369 = **1630** = 10608 − 8978 ✔.
Daily sanity: 1630 over 29 days = 56.2/day against the current 62.5/day — 10% below, as a −3.75%/wk path
over ~4.1 weeks requires (mid-window factor 0.9625² = 0.926 → 57.9/day).

**Central path (deaths)**, from a data-estimated marginal CFR applied to the case path. Observed
same-interval reported CFR: 0.573, 0.536, 0.523, 0.471, 0.497, 0.467, 0.501, 0.460, **0.506 (est)**.
Robust four-week (222 + 192 + 224 + 218)/(475 + 383 + 487 + 431) = 858/1776 = **0.4831**;
three-week 636/1301 = **0.4889**; two-week 444/918 = **0.4837**; six-week 1418/2934 = **0.4833**.
Remarkably stable. Adopted marginal CFR path **0.483, 0.481, 0.479, 0.476** — anchored on the four-week
robust 0.4831 and easing only ~0.7 pp over the window, because the outcome-based CFR is now improving
only ~0.1 pp/week (below, versus ~0.3 pp/week last run) and recoveries are flat (§3.1 d).
- **+1 (8 days):** Sunday 10-11 (**30**) + 0.483 × 417 = 201.4 → 30 + 201 = **231**
- **+2:** 0.481 × 402 = 193.4 → **193**  •  **+3:** 0.479 × 386 = 184.9 → **185**  •
  **+4:** 0.476 × 369 = 175.6 → **176**
Cumulative deaths: 4336 + 231 = **4567**; +193 = **4760**; +185 = **4945**; +176 = **5121**.
Σ of the four `new` medians = **785** = 5121 − 4336 ✔. Weekly death levels: 218 (now) → **201**
(w/e 10-18, = 231 − 30) → 193 → 185 → 176; net at +4 = 176/218 = **−19.3%**, steeper than the case net
(369/431 = **−14.4%**) for two reasons that are both arithmetic: the marginal CFR eases 0.7 pp, and the
current death week's implied CFR (0.506) reverts to the four-week robust 0.483 in the first step.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 4336/8978 = **48.30%**. Neighbouring days: 4148/8603 =
  48.22% (10-04), 4205/8728 = 48.18% (10-06), 4315/8914 = 48.41% (10-09) — flat in a 48.2–48.4% band for
  six weeks.
- Outcome-based (resolved only): 4336/(4336 + 2356) = 4336/6692 = **64.79%**, from 64.84% (10-02) and
  65.33% (09-26) — improving only ~0.1 pp/week, slower than last run's 0.3 pp/week.
- Forecast marginal CFR on the cumulative increments: +1 231/473 = **0.488**; +2 424/875 = **0.485**;
  +3 609/1261 = **0.483**; +4 785/1630 = **0.482** — all inside the observed same-interval range
  0.460–0.573 ✔, converging on the four-week robust 0.4831.
- Forecast cumulative CFR path: 4567/9451 = 48.32% → 4760/9853 = 48.31% → 4945/10239 = 48.30% →
  5121/10608 = **48.27%** — essentially flat from 48.30% ✔.
- **Band corners stay in band.** Marginal CFR at the +4 cumulative-increment corners: lo90 499/1089 =
  0.458; lo50 652/1382 = 0.472; median 0.482; hi50 964/1962 = 0.491; hi90 1296/2562 = 0.506. At +1:
  lo90 170/367 = 0.463; hi90 321/626 = 0.513. Only the extreme lo90 corner (0.458) sits marginally below
  the observed minimum 0.460, and the corners are not joint draws, so this is noted, not corrected.

### 3.2 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the *cumulative
increment* path. The increment at each horizon is given a two-sided lognormal shape,
quantile = median × exp(σ·z), with **σ_up > σ_dn** — a mild right skew retained because (i) the realised
+1 landed at the ~74th percentile of a right-skewed band, the third consecutive outcome above the median;
(ii) the suspect pool is at a record 963 and rising, with the 07-22 batch a demonstrated release
mechanism (§3.1 b, c); and (iii) a counting process bounded below by zero is naturally right-skewed.
The skew is kept mild (σ_up − σ_dn = 0.015–0.030) because the *median* has already been raised by cutting
the decline rate almost in half.
Standard-normal z at the required percentiles: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842,
25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253, 45th −0.126, 50th 0, mirrored above.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1550 / 0.1700 | 0.1900 / 0.2100 | 0.2200 / 0.2450 | 0.2450 / 0.2750 |
| cases, weekly `new` | (= +1 increment) | 0.2100 / 0.2300 | 0.2450 / 0.2700 | 0.2750 / 0.3050 |
| deaths, cumulative increment | 0.1850 / 0.2000 | 0.2200 / 0.2400 | 0.2500 / 0.2750 | 0.2750 / 0.3050 |
| deaths, weekly `new` | (= +1 increment) | 0.2400 / 0.2600 | 0.2750 / 0.3000 | 0.3050 / 0.3350 |

Worked example (cases +1, median 473): lo90 = 473 × exp(−1.645 × 0.155) = 473 × exp(−0.254975) =
473 × 0.774936 = 366.5 → **367**; hi90 = 473 × exp(1.645 × 0.170) = 473 × exp(0.279650) = 473 × 1.322667
= 625.6 → **626**; lo50 = 473 × exp(−0.674 × 0.155) = 473 × 0.900801 = 426.1 → **426**;
hi50 = 473 × exp(0.674 × 0.170) = 473 × 1.121402 = 530.4 → **530**.
Cumulative = 8978 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔.
Direct sanity check: the near-pinned Sunday remainder (56, ±~25%) plus a weekly level with a 90% range of
roughly [310, 570] around 417 gives [~320, ~640]; the adopted [367, 626] is slightly tighter on the low
side, which is correct because the 56 is pinned by six observed days.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band: −22.4/+32.3% at +1 → −33.2/+57.2% at +4)
   because trend uncertainty compounds: each extra week multiplies an uncertain ratio, and the realised
   rolling-7 ratios over the last five weeks span 0.749–1.208.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −36.3/+65.0% vs +4 cumulative increment −33.2/+57.2%), because a single week's count is noisier than a
   four-week aggregate in which oscillation partly averages out. This run's record makes that argument
   stronger than ever: single weeks have moved ±27%, four-week sums move far less (the last two four-week
   sums are 1776 and 1917, a 7% difference).
3. *Deaths are wider than cases at the same horizon and type* (σ +0.03 throughout), because the counts are
   ~half the size (more Poisson noise) and because retrospective death confirmation adds a lumpier arrival
   process — evidenced by the 07-22 event's proportionally larger death uplift and by Saturday 10-10's
   death increment of 21 against a 31/day mean.
4. The +1 band is **slightly wider in relative terms than last run's** (−22.4/+32.3% vs −23.1/+33.3% is
   marginally tighter in fact) — the net of two opposing effects: six of seven cohort-week days are
   observed (tightening), but the last four days rest on INSP alone with no mirror corroboration
   (loosening). The two roughly cancel.

Daily-terms sanity: +4 cumulative increment lo90 1089 over 29 days = 37.6/day (−40% on the current
62.5/day → a sustained ~−13%/week slide) and hi90 2562 = 88.3/day (+41% → the plateau breaks upward or a
backlog release lands). +4 weekly-new hi90 609 = 1.41 × the current 431 and only 5% below the all-time
weekly peak of 640 — a return to peak level is retained at ~5% probability, not excluded.

**Monotonicity checks (all ✔).** Case cumulative increments are non-decreasing across horizons at every
quantile: lo90 367/640/878/1089; lo50 426/770/1087/1382; median 473/875/1261/1630;
hi50 530/1008/1487/1962; hi90 626/1236/1887/2562. Deaths: lo90 170/295/404/499; lo50 204/366/515/652;
median 231/424/609/785; hi50 264/498/733/964; hi90 321/629/957/1296. Cumulative levels therefore exceed
the anchor (8978 / 4336) and are non-decreasing across horizons at every quantile ✔. All values are
non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). The regimes are defined on the new-case
and new-death curves, never on the cumulative series, and each metric's regime is read from its own
series.

### 4.1 Current dynamics (both metrics)

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 10-11) | **431** (6/7 days observed) | **218** (6/7) |
| last two w/w ratios | 1.272, **0.885** | 1.167, **0.973** |
| rolling-7 ratios (last two) | 1.208, **1.042** | 1.295, **1.031** |
| 3 / 4 / 5 / 6 / 7-wk log slopes | +5.9% / **−0.5%** / −5.3% / −6.4% / −4.7% per wk | +6.4% / **+1.0%** / −5.2% / −5.8% / −5.2% |
| rolling-7 slope, 6 pts / last 4 pts | −6.0% / **+0.1%** | −5.4% / — |
| 3-week moving-average slope | −6.1% (4 steps) / −4.6% (2 steps) | — |
| Rt proxy = exp(2·slope) | **0.88 – 1.00**, adopted central **0.93** | 0.89 – 1.02, adopted central **0.94** |
| halving time at adopted median | 18.1 weeks | 12.9 weeks |
| batch artefact in cohort week? | no (max/mean 1.024) | no |

`continued_trend` therefore means **"the established shallow decline of roughly −1.5 to −13%/week
persists"**. This is the seventh re-basing of the term (four runs ago −1 to −4%/wk; three ago 0 to −3.5%;
two ago −10 to −20%; last run −5 to −10%), stated explicitly so the files remain comparable.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now (cases 431, deaths 218).

- **`peak_decline` boundary = (steepest sustained three-week fall observed in this outbreak)^k.**
  For cases: w/e 09-06 (586) → w/e 09-27 (383) = 0.6536 over three weeks; ln = −0.42524, /3 = −0.14175 →
  **0.868 → adopted 0.87**. For deaths: w/e 09-06 (276) → w/e 09-27 (192) = 0.6957; ln = −0.36281,
  /3 = −0.12094 → **0.886 → adopted 0.885**. This re-bases the boundary from last run's common 0.82
  (which was tied to the steepest *single* week) onto each metric's own steepest *sustained* three-week
  rate — the right comparator now that the central path is shallow. Judgement call, data-grounded.
- **`continued_trend` / `plateau` boundary = 0.985^k.** With the established regime now a shallow
  decline, "the decline stops" is the substantive plateau event, so the plateau band must straddle zero
  net change rather than straddle the median path. A net decline shallower than **1.5%/week** counts as
  the decline having stopped. This boundary is what keeps the median inside `continued_trend`: at +1 the
  median net ratio is 417/431 = 0.9675 < 0.985 ✔; at +4 it is 369/431 = 0.8562, well inside
  [0.87⁴ = 0.573, 0.985⁴ = 0.941] ✔.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** at +1/+2/+3/+4 —
  a clear net upward move, widening with horizon because a larger absolute net change is needed to count
  as "substantial" over a longer window (structural prior, unchanged from previous runs).

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 375.0 | 375.0–424.5 | 424.5–452.6 | 452.6 | 192.9 | 192.9–214.7 | 214.7–228.9 | 228.9 |
| +2 | 326.2 | 326.2–418.2 | 418.2–469.8 | 469.8 | 170.7 | 170.7–211.5 | 211.5–237.6 | 237.6 |
| +3 | 283.8 | 283.8–411.9 | 411.9–482.7 | 482.7 | 151.1 | 151.1–208.3 | 208.3–244.2 | 244.2 |
| +4 | 246.9 | 246.9–405.7 | 405.7–495.7 | 495.7 | 133.7 | 133.7–205.2 | 205.2–250.7 | 250.7 |

(Arithmetic: 431 × 0.87 = 375.0; × 0.7569 = 326.2; × 0.658503 = 283.8; × 0.57289 = 246.9.
431 × 0.985 = 424.5; × 0.970225 = 418.2; × 0.955672 = 411.9; × 0.941337 = 405.7.
431 × 1.05/1.09/1.12/1.15 = 452.6 / 469.8 / 482.7 / 495.7.
218 × 0.885 = 192.9; × 0.783225 = 170.7; × 0.693154 = 151.1; × 0.613441 = 133.7.
218 × 0.985^k = 214.7 / 211.5 / 208.3 / 205.2. 218 × 1.05/1.09/1.12/1.15 = 228.9 / 237.6 / 244.2 / 250.7.)

**The probabilities are the Numbers predictive mass in each bin — not free-hand.** For +2…+4 the weekly
`new` quantile ladder from §3.2 *is* the weekly level at the horizon, so the bin probability is read by
linear interpolation between adjacent quantiles. For +1 the weekly level is the 8-day increment minus its
Sunday-10-11 component, which scales with the path: weekly level ≈ **0.8816 × (+1 new)** for cases
(1 − 56/473) and **0.8701 × (+1 new)** for deaths (1 − 30/231).

*Worked example — cases +1.* The +1 new ladder × 0.8816 gives levels 323.6, 342.1, 355.3, 365.9, 375.6,
384.4, 393.2, 401.1, 409.1, **417.0**, 425.8, 435.5, 445.2, 455.8, 467.2, 481.3, 497.2, 518.4, 551.9 at
the 5th…95th percentiles.
P(level < 375.0) = 20 + 5 × (375.0 − 365.9)/(375.6 − 365.9) = 20 + 4.69 = **24.7%** → `peak_decline`.
P(level < 424.5) = 50 + 5 × (424.5 − 417.0)/(425.8 − 417.0) = 50 + 4.26 = **54.3%** → `continued_trend`
= 0.543 − 0.247 = **0.296**.
P(level < 452.6) = 65 + 5 × (452.6 − 445.2)/(455.8 − 445.2) = 65 + 3.49 = **68.5%** → `plateau` =
0.685 − 0.543 = **0.142**; `reacceleration` = 1 − 0.685 = **0.315**. Raw sum 1.000 ✔.

*Worked example — cases +4.* Ladder 235, 259, 278, 293, 307, 319, 332, 344, 356, **369**, 383, 399, 415,
433, 453, 477, 506, 546, 609. P(< 246.9) = 5 + 5 × (246.9 − 235)/24 = **7.5%**;
P(< 405.7) = 60 + 5 × (405.7 − 399)/16 = **62.1%**; P(< 495.7) = 80 + 5 × (495.7 − 477)/29 = **83.2%**.
→ PD 0.075, CT 0.546, PL 0.211, RA 0.168.

*Worked example — deaths +1.* The +1 new ladder × 0.8701 gives 147.9, 158.4, 166.2, 172.3, 177.5, 182.7,
187.1, 191.4, 196.6, **201.0**, 206.2, 211.4, 216.7, 223.6, 229.7, 237.5, 247.1, 260.2, 279.3.
P(< 192.9) = 40 + 5 × (192.9 − 191.4)/5.2 = **41.4%**; P(< 214.7) = 60 + 5 × (214.7 − 211.4)/5.3 =
**63.1%**; P(< 228.9) = 70 + 5 × (228.9 − 223.6)/6.1 = **74.3%** → PD 0.414, CT 0.217, PL 0.112,
RA 0.257.

**DRC cases**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.30 | 0.31 | 0.14 | 0.25 | 0.70 |
| +2 | 0.41 | 0.25 | 0.18 | 0.16 | 0.59 |
| +3 | 0.49 | 0.20 | 0.20 | 0.11 | 0.51 |
| +4 | 0.55 | 0.17 | 0.21 | 0.07 | 0.45 |

(Raw: +2 P(<326.2) = 16.1%, P(<418.2) = 56.8%, P(<469.8) = 75.2%; +3 P(<283.8) = 10.5%,
P(<411.9) = 59.6%, P(<482.7) = 79.5%.)

**DRC deaths**

| horizon | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|
| +1 | 0.22 | 0.26 | 0.11 | 0.41 | 0.78 |
| +2 | 0.33 | 0.21 | 0.15 | 0.31 | 0.67 |
| +3 | 0.42 | 0.18 | 0.17 | 0.23 | 0.58 |
| +4 | 0.49 | 0.15 | 0.18 | 0.18 | 0.51 |

(Raw: +2 P(<170.7) = 30.6%, P(<211.5) = 63.9%, P(<237.6) = 78.8%; +3 P(<151.1) = 22.9%,
P(<208.3) = 65.2%, P(<244.2) = 82.2%; +4 P(<133.7) = 18.6%, P(<205.2) = 67.6%, P(<250.7) = 85.4%.)

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. Rounding adjustments, all of 0.01 and
all noted: cases +1 RA 0.315 → 0.31 (not 0.32); cases +3 PD 0.105 → 0.11 and RA 0.205 → 0.20;
cases +4 PD 0.075 → 0.07; deaths +4 PD 0.186 → 0.18.

**Reading the pattern.**
- `continued_trend` **rises** with horizon (0.30 → 0.55 for cases) and `peak_decline` falls. This is an
  arithmetic consequence of the bin construction, not a change of view: at +1 the CT bin spans only
  375.0–424.5 (net −13% to −1.5%), a window a single week's ±20% oscillation easily overshoots, whereas at
  +4 it spans 246.9–405.7, covering most of the predictive mass. Point-in-time probabilities need not be
  monotone and here they are strongly non-monotone ✔.
- `reacceleration` is **sharply raised** at every horizon (cases 0.31/0.25/0.20/0.17 against last run's
  0.19/0.14/0.10/0.09; deaths 0.26/0.21/0.18/0.15 against 0.22/0.14/0.11/0.09). The direct cause is that
  the "now" level (431) sits only 3.3% above the +1 median (417): with the decline nearly stalled, a
  +5% net rise is a short step. The in-repo support is the 4-week fit (−0.5% cases, +1.0% deaths) and the
  w/e 10-04 print of 487, 27% above the preceding week. It is not raised further because no week since
  08-16 has exceeded the peak and the 5–7-week slopes remain clearly negative.
- `peak_decline` is the **largest bin for deaths at +1 (0.41)** and the second largest for cases (0.25).
  For deaths this is the mechanical consequence of a median that reverts the current week's hot CFR
  (0.506 → 0.483, a −7.8% step in the weekly level) sitting only 4.0% above a PD boundary set at the
  metric's own steepest observed sustained fall (−11.5%). A meaningful share of paths simply reverts
  further than the median. **Reporting artefacts can move these regimes** — the regimes are defined on the
  *reported* series — and a partial release from the record ~963 standing suspect pool (§3.1 b) would push
  mass out of PD into PL/RA at every horizon.
- **Death `any` exceeds case `any` at every horizon** (0.78/0.67/0.58/0.51 vs 0.70/0.59/0.51/0.45),
  because the death bands are wider (σ +0.03), because the death PD boundary is shallower (0.885 vs 0.87,
  from its own record), and because the death channel's 3- and 4-week slopes are *positive* (+6.4%,
  +1.0%), i.e. its "established trend" is the less well identified of the two.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened and produced onward generations; P(onward |
   importation) is demonstrably not small (5/15 = 0.33 at national level).
2. *Base rate (in-repo).* Across 20.9 weeks (2026-05-14 → 2026-10-10 = 149 days) in which DRC reached
   8978 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the first
   ~6 weeks; Uganda's last case was **2026-06-21**, i.e. **111 days** before the anchor and **114 days**
   (16.3 weeks) before the cutoff. **Eight of the nine neighbours have recorded no case in ~21 weeks.**
   A strong and still-strengthening empirical brake.
3. *Force of infection (in-repo).* DRC weekly incidence is now **~431** against the 449 last run assumed
   (ratio 0.96), but the **four-week post-cutoff forecast increment is 1514 against 1415** (ratio
   **1.070**) because the decline is shallower. §4 moves mass toward persistence and reacceleration. Each
   per-neighbour +4 importation probability is therefore scaled **×1.02** from the 2026-10-06 run:
   1.070 (forward incidence) × 0.938 (the case-free base lengthening from 15.1 to 16.1 neighbour-weeks)
   = 1.004, rounded up to 1.02 for the §4 shift toward persistence. Far smaller than last run's ×1.10.
4. *Corridor geography (partly evidenced in-repo).* `README_bdbv2026_mobility_data.md` records seven
   DRC→Uganda points of entry with **4357 mean daily passengers**, every one in **Ituri** (Ariwara, Aru,
   Mahagi, Boga) or **Nord Kivu** (Kamango, Mutwanga, Binza) — the same two provinces that supply the
   Flowminder short-trip cohort origin zones. Direct in-repo evidence that the epicentre sits on the
   **Uganda** corridor, with Ituri also reaching toward South Sudan/CAR in the north and Nord-Kivu toward
   Rwanda and Burundi in the south.
5. *Demonstrated interruption (in-repo).* 5465 travellers screened, 594/604 alerts verified (98.3%),
   821/831 contacts completing 21-day follow-up (98.8%), 3525 persons tested — active border/alert control
   is in place regionally and has worked.

**Drivers that could not be assessed.** The repo contains **no sub-national DRC case data**, so the
distance from active transmission to each specific border is inferred only from the mobility layers, not
measured. There is **no neighbour-side surveillance data at all** for any of the nine, so the relative
detection-capacity ranking and the `f_max` onward-transmission priors are **structural priors**, not data.
The mobility mirror is frozen at `checked_at` 2026-07-27 and measures only the DRC→Uganda direction; there
is no quantified corridor for any other neighbour. Uganda's own feed is **77 days stale**, so a Uganda
event in August, September or October would be invisible here — the single largest unquantifiable risk in
this deliverable.

**Construction.** The event window starts at the information cutoff (2026-10-13T00:00Z), so it spans
**5 / 12 / 19 / 26 days** to +1/+2/+3/+4 — the same lengths as last run. A +4 cumulative importation
probability is set per neighbour, then scaled back to +1…+3 in proportion to the **cumulative forecast DRC
incidence inside the event window**. From §3.1 the anchor→horizon increments are 473 / 875 / 1261 / 1630,
of which the two pre-cutoff days 10-11 (≈ 56) and 10-12 (≈ 417/7 ≈ 60) — **116** in total — are removed:
**357 / 759 / 1145 / 1514**, giving fractions 357/1514 = **0.2358**, 759/1514 = **0.5013**,
1145/1514 = **0.7563**, **1.0000**. This makes the spillover CSV a mechanical function of the Numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in DRC's outbreak weeks 1–6, then **zero in the following 16.3 weeks**; a Jeffreys-style
weekly point estimate is 0.5/16.3 = **0.031/week**. Last run's adopted hazard was 0.048/week; scaling by
the forward-incidence ratio and the lengthened case-free base gives 0.048 × 1.07 × (15.1/16.3 = 0.926) =
0.0476 → **0.047/week adopted**. Cumulative hazard H = 0.047 × days/7 → 0.0336, 0.0806, 0.1276, 0.1746;
P(≥1) = 1 − e^(−H) = **0.033, 0.077, 0.120, 0.160**. The incidence-fraction route gives
0.175 × 1.02 = **0.179** at +4. The two are reconciled by adopting **+4 = 0.170** (between them), then
scaling: +1 = 0.170 × 0.2358 = **0.040**; +2 = 0.170 × 0.5013 = **0.085**; +3 = 0.170 × 0.7563 = **0.129**.
The two views agree to within **0.010** at every horizon.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation in this outbreak; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 16 weeks case-free with 98.8% contact-tracing completion | **0.170** | 0.30 (evidenced: 5 local / 15 imported = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.064 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.055 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.042 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.029 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.020 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.020 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.018 | 0.30 |
| Angola | south-western DRC border, farthest | 0.013 | 0.30 |

Scaling arithmetic (example, Rwanda): 0.063 (prior +4) × 1.02 = 0.06426 → **0.064**;
+1 = 0.064 × 0.2358 = 0.01509 → **0.015**; +2 = 0.064 × 0.5013 = 0.03208 → **0.032**;
+3 = 0.064 × 0.7563 = 0.04840 → **0.048**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, the residual cross-border events are treated as **independent**, so ANY = 1 − ∏(1 − p_i).
This is a mild assumption: correlated shocks (one large cross-border movement event) would push ANY down
toward max_i p_i, and the bound check confirms the result stays well inside the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.901861 | **0.098** | 0.040 | 0.102 | ✔ |
| +2 | 0.800710 | **0.199** | 0.085 | 0.217 | ✔ |
| +3 | 0.712229 | **0.288** | 0.129 | 0.327 | ✔ |
| +4 | 0.635700 | **0.364** | 0.170 | 0.431 | ✔ |

(+4 product: 0.830 × 0.936 = 0.776880; × 0.945 = 0.734152; × 0.958 = 0.703318; × 0.971 = 0.682922;
× 0.980 = 0.669264; × 0.980 = 0.655879; × 0.982 = 0.644073; × 0.987 = **0.635700**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.40, 0.65, 0.84, 1.00) for the
5/12/19/26-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.129 × 0.30 × 0.84 = 0.032508 → **0.033**; South Sudan +4 =
0.055 × 0.45 × 1.00 = 0.02475 → **0.025**; Angola +1 = 0.003 × 0.30 × 0.40 = 0.00036 → **0.001**
(floored at 0.001 to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 **0.015** (Σ 0.015, max 0.005 ✔), +2 **0.045** (Σ 0.046, max 0.017 ✔),
+3 **0.088** (Σ 0.091, max 0.033 ✔), +4 **0.133** (Σ 0.141, max 0.051 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.364).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-10-10, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: unchanged, mildly favourable.** Reported confirmed CFR =
4336/8978 = **48.30%**, inside a 48.2–48.4% band for six weeks. On the resolved cohort
4336/(4336 + 2356) = **64.79%**, improving only ~0.1 pp/week. Marginal same-interval 0.467 → 0.501 →
0.460 → **0.506 (est)**; four-week robust **0.4831**, six-week **0.4833**. The only in-repo counterfactual
for a well-ascertained, early-detected BDBV cohort is Uganda: **2/20 = 10%** (18/20 recovered, all cases
detected via screening/contact tracing, **3525 tests for 20 confirmed = 176 tests per case**). The
DRC-vs-Uganda gap (0.48 vs 0.10) cannot plausibly be all care quality — a large part remains selective
confirmation of severe/fatal presentations. Both channels plateaued together, so the plateau is not an
ascertainment shift in either direction.

**Signal 2 — community deaths / retro-confirmation: unchanged, adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and is in `missing_columns` for every subsequent INSP fallback — the suspected-death channel
has now been dark for **91 days (13.0 weeks)**.

**Signal 3 — testing / lab backlog: still cannot assess; now 66 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**. Ratio to
cumulative confirmations 14673/8978 = **1.63:1** (was 1.74) — but the numerator is 66 days stale while the
denominator grew 6.4% in eight days, so the apparent improvement is purely an artefact of a frozen
numerator and **cannot be read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: CLEARLY ADVERSE this run, and the reason for the cut.**
Clean weekly means of `national_suspected_cases_in_isolation`: 855.6 (w/e 09-13, 7 days) → 902.7 (09-20,
7 days) → **840.4** (09-27, 7 days — now clean, since the 09-23/24/25 column shift is corrected in this
refresh) → **843.8** (10-04, 6 days) → **962.8** (10-11, 6 days), with a single-day record of **1066** on
10-06. Suspects held per unit of weekly confirmed incidence: 1.50 → 1.90 → 2.19 → 1.73 → **2.23**. Against
~62 confirmations/day that is **~15.5 days' worth** of unresolved suspects (last run read ~13). The pool
is now **growing by 14% a week**: suspects are being generated materially faster than they are resolved.
That is the opposite of "capacity freed, ascertainment improving", and it is the direct evidence for
cutting the case reporting rate.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness in
this feed, whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: DETERIORATED, after last run's improvement.** The mirror now
stops at **2026-10-06**, so 10-07 → 10-10 are uncorroborated; the parser returned the sentinel
`cases="4", deaths="2"` on 10-07 and 10-08 with no mirror value to override it, leaving both days blank;
and 10-03 has no row (SitRep n°142 absent). Three of the eight days 10-03 → 10-10 carry no confirmed
counts — the weakest publication state since August. Against that: the series remains monotone wherever
populated, the implied rate across the blank days (62.0/day) matches its neighbours exactly, no new SitRep
supersession was logged this week, and last run's 09-23/24/25 column shift has been corrected upstream.
Net: **adverse for band width, mildly adverse for the median**; last run's upgrade on "best corroboration
state of any run" is given back.

**Triangulation → one reporting-rate distribution per metric.** Signal 4 has moved from "flat, mildly
adverse" to "clearly adverse" (a record, rising pool) and Signal 6 from "improving" to "deteriorated".
Signals 1, 2, 3 and 5 are unchanged. Net: a **small downward revision** of both medians, larger for cases
because unresolved suspects are by definition suspected *cases*, and a **widening** of both 90% bands.

| metric | reporting_rate median | 50% band | 90% band | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.450** (was 0.458) | 0.374–0.545 | 0.265–0.682 | **0.550** | **2.22** |
| DRC deaths | **0.615** (was 0.620) | 0.530–0.702 | 0.408–0.828 | **0.385** | **1.63** |

Ladders are linear in z about the median with σ_dn = 0.1125 / σ_up = 0.1410 (cases) and
σ_dn = 0.1258 / σ_up = 0.1295 (deaths); e.g. cases lo90 = 0.450 − 1.645 × 0.1125 = 0.450 − 0.185063 =
**0.265**, hi90 = 0.450 + 1.645 × 0.1410 = 0.450 + 0.231945 = **0.682**; deaths lo90 =
0.615 − 1.645 × 0.1258 = **0.408**, hi90 = 0.615 + 1.645 × 0.1295 = **0.828**.
Deaths remain better ascertained than cases (fatal cases are conspicuous, and Signal 2 shows they are
eventually retro-confirmed); the 13-week blackout of the suspected-death channel argues for a deeper cut,
but it is priced in the wide 90% band rather than the median, because the observed death channel is
monotone and tracked the case channel exactly (six-week marginal CFR flat at 0.483).

**Implied true CFR** = reported CFR × (reporting_rate_cases / reporting_rate_deaths) =
0.4830 × (0.450/0.615) = 0.4830 × 0.731707 = **0.3534 → 35.3%**. Prior runs: 36.0%, 35.7%, 35.7%, 35.6%,
34.6%, 34.8%, 35.7% — now 35.3%, **stable within 1.4 pp across eight runs** ✔. ~35% for BDBV with
saturated care sits sensibly between Uganda's well-managed 10% and the reported confirmed-cohort
48.3% / 64.8%. This is the quantitative link to the CFR path in §3.1.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks: 1 − 0.682 = 0.318 ✔;
1 − 0.450 = 0.550 ✔; 1 − 0.265 = 0.735 ✔; 1 − 0.828 = 0.172 ✔; 1 − 0.408 = 0.592 ✔;
1/0.682 = 1.4663 → 1.47 ✔; 1/0.450 = 2.2222 → 2.22 ✔; 1/0.265 = 3.7736 → 3.77 ✔;
1/0.615 = 1.6260 → 1.63 ✔; 1/0.828 = 1.2077 → 1.21 ✔; 1/0.408 = 2.4510 → 2.45 ✔.
Medians map to medians; no reporting_rate reaches 1.000 (maximum 0.828); all three quantities are monotone
transforms of the single reporting-rate distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-10-11)

This is the **recoverable** part of the shortfall; §6 is the permanent part. The two partition the missing
reports: `still_unreported_+4` ≥ the §6 `underreporting_rate` for the same metric, the small excess being
backfill that lands after +4.

**Structural note — the truncation is one day deep this week.** The cohort week is Mon 2026-10-05 → Sun
2026-10-11; the data end Saturday 2026-10-10, so **6 of 7 days are observed for both metrics** and the one
missing day is Sunday, worth 0.90/7 = **12.9%** of a case week and 1.00/7 = **14.3%** of a death week.
The blanks on 10-07/10-08 do **not** reduce the reported-so-far total, because the 10-09 cumulative
absorbs them. Right-truncation is therefore **half as deep as last run's two-day gap**, which is the
dominant reason both `unreported_this_week` values fall.

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 10-04) had R_now = 326 of a
now-published calendar-complete **487**, i.e. **33.1%** of the week was missing from the 2-day gap; the
estimated calendar-complete value (449) was **7.8% low**. For deaths, R_now = 156 of a published **224** →
**30.4%** missing, estimate (222) **0.9% low**. The adopted combined Sat+Sun factors (cases 1.91, deaths
2.08) versus realised (2.314, 2.125) explain the asymmetry exactly: the case weekend was much heavier than
assumed, the death weekend almost exactly as assumed. The Sunday factors used this run (0.90 cases,
1.00 deaths) incorporate that new observation.

**DRC delay shape (from the data), and what changed this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean days
  ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈ 197 retrospective deaths
  ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally *larger* for
  deaths than for cases — the asymmetry is carried below.
- **No retrospective restatement this week**: `outdated_INSP_reports.csv` is unchanged at 5 rows. Because
  the INSP series is cumulative **by report date**, a case with onset in week W confirmed in week W+1
  increments W+1's cumulative rather than restating W's, so occurrence-date late attribution is
  structurally invisible and must be sized indirectly.
- Indirect sizing, and the change this week: **~963 suspects are held in isolation against ~62
  confirmations/day — roughly 15.5 days' worth** (last run ~13), and the suspects-per-weekly-confirmation
  ratio is **2.23**, up from 1.73. The pool is growing. That raises `R_ever` for cases from 1.22 to
  **1.26**; the death multiplier is held at **1.30** (the 07-22 asymmetry and the 91-day blackout of the
  suspected-death channel are unchanged, and the pool growth is a case-side signal).

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 8978 − 8603 = **375** (6 of 7 days).
- Calendar-complete estimate = **431** (§3.1: Mon–Sat route 430.3; Mon–Sat-share route 427.1;
  Mon–Fri-share route 432.5–438.9). Sunday 10-11 ≈ 56.
- R_ever (eventual reported for that occurrence week) = 431 × **1.26** = 543.1 → **543**.
  Counterweights keeping it well below the 07-22 precedent of ×1.53: an internally smooth cohort week
  (max/mean 1.024, no batch) and a monotone series wherever populated.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 543 / 0.450 = 1206.7 →
  **1207**.
- `unreported_this_week` = 1 − R_now/T = 1 − 375/1207 = 1 − 0.310687 = 0.689313 → **0.689**
  (last run 0.728; the fall is the one-day rather than two-day gap, partly offset by the higher R_ever and
  lower permanent rate).
- Permanent shortfall = 1 − 0.450 = **0.550** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.568** (0.018 above the permanent floor = the post-+4 tail; raised from 0.016
  because the suspect pool is growing, so slightly more backfill lands after four weeks).
- Total recoverable within 4 weeks = 0.689 − 0.568 = **0.121**.
- Split **58/24/11/7%** (structural prior; less front-loaded than last run's 64/22/9/5 because the +1
  window now closes only a 1-day calendar gap, and the dragged tail is heavier with a growing pool):
  0.121 × 0.58 = 0.0702, × 0.24 = 0.0290, × 0.11 = 0.0133, × 0.07 = 0.0085 → rounded
  **0.071, 0.029, 0.013, 0.008** (sum 0.121 exactly after assigning the 0.001 rounding residue to +1).
- Recursion: 0.689 − 0.071 = 0.618 → −0.029 = 0.589 → −0.013 = 0.576 → −0.008 = **0.568** ✔ (≥ 0.550 ✔).

**DRC deaths arithmetic.**
- R_now = 4336 − 4148 = **188** (6 of 7 days).
- Calendar-complete = **218** (§3.1: Mon–Sat route 219.3; Mon–Sat-share route 219.0; CFR route 208).
  Sunday 10-11 ≈ 30.
- R_ever = 218 × **1.30** = 283.4 → **283** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry and the 13-week suspected-death blackout).
- T = 283 / 0.615 = 460.2 → **460**.
- `unreported_this_week` = 1 − 188/460 = 1 − 0.408696 = 0.591304 → **0.591** (last run 0.665).
- Permanent shortfall = 1 − 0.615 = **0.385**; `still_unreported_+4` = **0.404** (tail 0.019, held).
- Recoverable = 0.591 − 0.404 = **0.187** — still much larger than for cases (0.121), the correct
  asymmetry: the death channel carries the bigger retrospective-confirmation component *and* the deeper
  weekend truncation (14.3% vs 12.9%).
- Split **56/25/12/7%** → 0.105, 0.047, 0.022, 0.013 (sum 0.187 exactly).
- Recursion: 0.591 − 0.105 = 0.486 → −0.047 = 0.439 → −0.022 = 0.417 → −0.013 = **0.404** ✔ (≥ 0.385 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution,
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The 66-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages (58/24/11/7 and 56/25/12/7) are **structural priors**. A new,
unquantifiable factor this week is whether the 10-03/10-07/10-08 publication gaps represent pure calendar
absence (recovered in the next cumulative, as the evidence suggests) or a slipping pipeline that will drag
the backlog; the right tail of `unreported_this_week` carries that possibility.

**Quantiles.** They are derived from scenarios that vary (i) the Sunday completion factor (±15%),
(ii) the `R_ever` multiplier (cases 1.12–1.46, deaths 1.15–1.50), (iii) the permanent reporting rate over
its §6 90% range, and (iv) the front-load share (45–72%). Two corner scenarios frame the case 90% range:
*low* (R_ever ×1.12 → 483, rr 0.682 → T 708) → unreported = 1 − 375/708 = **0.470**; *high* (×1.46 → 629,
rr 0.265 → T 2374) → 1 − 375/2374 = **0.842**. Adopted 90% band **[0.515, 0.843]** (the low corner is a
joint extreme and is not used as the 5th percentile). Deaths: *low* (×1.15 → 251, rr 0.828 → T 303) →
1 − 188/303 = **0.380**; *high* (×1.50 → 327, rr 0.408 → T 802) → 1 − 188/802 = **0.766**; adopted
**[0.418, 0.760]**. The ladders are then linear in z with σ_dn = (median − lo90)/1.645 and
σ_up = (hi90 − median)/1.645: cases **0.105775 / 0.093617**; deaths **0.105167 / 0.102736**.

`late_report_fraction` ladders are lognormal multiples of their medians with a common multiplier set
(lo90 ×0.280, lo80 ×0.371, lo70 ×0.449, lo60 ×0.521, lo50 ×0.594, lo40 ×0.667, lo30 ×0.742, lo20 ×0.822,
lo10 ×0.907, hi10 ×1.066, hi20 ×1.137, hi30 ×1.215, hi40 ×1.304, hi50 ×1.407, hi60 ×1.532, hi70 ×1.690,
hi80 ×1.914, hi90 ×2.300) — the same wide, right-skewed shape as previous runs, reflecting that the
*timing* of backfill is far more uncertain than its total. Example (cases +1, median 0.071):
lo90 = 0.071 × 0.280 = 0.0199 → **0.020**; hi90 = 0.071 × 2.300 = 0.1633 → **0.163**.

`still_unreported_fraction` at quantile q is `unreported(q) − c_k × R_tot × f(q)`, where
R_tot = 0.121 (cases) / 0.187 (deaths); c_k = (0.5868, 0.8264, 0.9339, 1.0000) for cases and
(0.5615, 0.8128, 0.9305, 1.0000) for deaths are the cumulative shares of the recoverable total; and f(q)
scales the recoverable total across scenarios (larger when the permanent rate is high, i.e. at the low end
of `unreported`): cases f = 1.30, 1.22, 1.16, 1.12, 1.08, 1.05, 1.03, 1.02, 1.01, 1.00, 0.99, 0.98, 0.97,
0.95, 0.93, 0.90, 0.87, 0.83, 0.78 across lo90 → hi90; deaths f = 1.20, 1.15, 1.11, 1.08, 1.06, 1.04,
1.025, 1.015, 1.008, 1.00, 0.992, 0.984, 0.975, 0.962, 0.948, 0.928, 0.906, 0.875, 0.835 (gentler, so the
death lo90 `still_unreported_+4` of 0.194 stays above the §6 death `underreporting_rate` lo90 of 0.172).
Worked example (cases, median column): still_+1 = 0.689 − 0.5868 × 0.121 × 1.00 = 0.689 − 0.071 =
**0.618**; still_+4 = 0.689 − 0.121 = **0.568** ✔. (Deaths lo90 +1: 0.418 − 0.5615 × 0.187 × 1.20 =
0.418 − 0.126 = **0.292**.)
Because the quantiles come from scenarios rather than from differencing, the identities hold **exactly at
the medians** and only approximately elsewhere, as the brief allows — but at **every** quantile level
`still_unreported` is non-increasing in k and ≤ `unreported_this_week`, verified row by row (cases lo90:
0.515 ≥ 0.423 > 0.385 > 0.368 > 0.358; cases hi90: 0.843 ≥ 0.788 > 0.765 > 0.755 > 0.749; deaths lo90:
0.418 ≥ 0.292 > 0.236 > 0.209 > 0.194; deaths hi90: 0.760 ≥ 0.672 > 0.633 > 0.615 > 0.604).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (10-18, 10-25, 11-01, 11-08) is identical to the
numbers/turning-points/spread `horizon_date` values at the same +k ✔.

Median identities: cases 0.071 + 0.029 + 0.013 + 0.008 + 0.568 = **0.689** ✔;
deaths 0.105 + 0.047 + 0.022 + 0.013 + 0.404 = **0.591** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's weekly-level quantile ladder (19 points) through
   the bin boundaries and interpolating — never by classifying the median alone. At +1 the median
   (417 cases) sits inside `continued_trend`, yet `peak_decline` gets 0.25 because 24.7% of the ladder
   lies below 375.0, and `reacceleration` gets 0.31 because 31.5% lies above 452.6. Every row sums to 1.00
   and every `any_substantial_change` is the exact sum of its three components ✔. The shift versus last
   run is driven entirely by the Numbers shift: the median weekly path moved from 449 → 405 → 377 → 354 →
   336 (−25.2% net) to 431 → 417 → 402 → 386 → 369 (−14.4% net), which is what pushes mass out of
   `peak_decline` (cases 0.27/0.15/0.08/0.04 → 0.25/0.16/0.11/0.07 — note it *rises* at +3/+4 only because
   the PD boundary was simultaneously re-based from 0.82^k to 0.87^k) and into `reacceleration`
   (0.19/0.14/0.10/0.09 → 0.31/0.25/0.20/0.17).
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, which is why the §6 adjustment (0.458 → 0.450
   for cases) shifts the *interpretation* of the counts, not the counts. This is a deliberate judgement
   call: the isolation stock rose 14% this week, and if that pool were released into confirmations the
   reported counts would rise without the true epidemic changing — that possibility is priced into the
   **right tail** of §3.2 (hi90 at +4 = 2562 cases, 41% above today's daily rate), not into the median.
   The case-vs-death ascertainment gap (0.450 vs 0.615, ratio 0.732) is exactly what turns the reported
   CFR of 48.30% into a true CFR of **35.3%** — within 1.4 pp of all seven previous runs — and the
   reported death-to-case relationship in §3.1 is kept consistent with it: the forecast marginal CFR path
   (0.488 → 0.482 on the cumulative increments) extrapolates the *observed* 0.460–0.506 recent band and
   the four-week robust 0.4831, not an assumed improvement. The one place ascertainment does move the
   counts is the +1 interval, which explicitly contains the cohort-week backfill (§7) — see item 4.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the truncation-inflated total shortfall for the cohort week; the §6
   `underreporting_rate` is the permanent floor; the recoverable backfill is the difference.
   `still_unreported_+4` ≥ `underreporting_rate` in both metrics by a deliberately small tail — cases
   0.568 vs 0.550 (+0.018); deaths 0.404 vs 0.385 (+0.019) — and the inequality holds at **every**
   quantile level (cases lo90 0.358 vs 0.318; hi90 0.749 vs 0.735; deaths lo90 0.194 vs 0.172; hi90 0.604
   vs 0.592). Implied share of the cohort's true counts reported by +k (assuming the cohort's ascertainment
   matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.450 | deaths 1 − still_unrep | ÷ 0.615 |
   |---|---|---|---|---|
   | +1 | 0.382 | 84.9% of all reports that will ever arrive | 0.514 | 83.6% |
   | +2 | 0.411 | 91.3% | 0.561 | 91.2% |
   | +3 | 0.424 | 94.2% | 0.583 | 94.8% |
   | +4 | 0.432 | 96.0% | 0.596 | 96.9% |

   Both are plausible: ~85% / ~84% of the eventual reports for a week have landed one week after its close
   (higher than last run's 83% / 79%, correctly, because this cohort week is one day truncated rather than
   two), and ~96–97% after four weeks. The brief's literal product `reporting_rate × (1 − still_unrep_+k)`
   gives 0.172/0.185/0.191/0.194 (cases) and 0.316/0.345/0.359/0.367 (deaths); that product applies the
   ascertainment discount a second time to a fraction already expressed relative to *true* counts, so the
   direct column above is the coherent reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog arrival assumption is shared and the arithmetic is literally
   the same. The +1 increment of 473 cases explicitly contains the cohort-week Sunday (56 of 473, or
   11.8%; deaths 30 of 231, or 13.0%), and §7's `late_report_+1` of 0.071 of the true cohort
   (≈ 0.071 × 1207 ≈ **86 cases**; deaths 0.105 × 460 ≈ **48**) is the occurrence-date backfill that
   arrives inside the same +1 window — both sit inside the same +1 number, and the Sunday completion used
   in §3.1 (56 cases / 30 deaths) *is* §7's calendar-complete estimate, by construction. The recent dip is
   read in light of §7 exactly as the brief requires, and this run the reading is decisive in the opposite
   direction to last run: the w/e 09-27 dip (383) was **not** truncation and **not** the level — the next
   two weeks published at 487 and ~431, averaging 459. That is why the +1 median applies only a −3.0% step
   from a base of 430 instead of carrying either the dip or last run's −9.8% step forward.
5. **Spillover ↔ the rest.** Same anchor (2026-10-10), same horizon dates (10-18, 10-25, 11-01, 11-08),
   same `days_from_anchor` (8, 15, 22, 29), same hotspot read. The +1…+3 scaling fractions (0.2358,
   0.5013, 0.7563) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.1 propagates mechanically. The **×1.02 scaling** on every +4 importation
   probability is the direct consequence of §3.1's four-week post-cutoff increment rising to 1514 from
   1415 (ratio 1.070) and §4's shift of mass toward persistence and reacceleration, damped by the
   neighbour-side case-free base lengthening another week (×0.938). The DRC trajectory near each border
   enters each neighbour's number through that single shared incidence path: the epicentre is placed on
   the eastern corridor by the only in-repo mobility evidence (all seven DRC→Uganda PoEs, 4357
   passengers/day, in **Ituri and Nord Kivu**, the provinces supplying the Flowminder cohort origins), so
   **Uganda (0.170) ≫ Rwanda (0.064) > South Sudan (0.055) > Burundi (0.042)** dominate, while the western
   and southern neighbours (RoC, CAR, Zambia, Angola, 0.013–0.020) are farthest from it. Uganda's own
   hazard model (0.047/week, from its 16.3 zero weeks) and the incidence scaling agree to within 0.010 at
   every horizon — one exposure parameter, two views. Every non-Uganda per-neighbour 4-week probability
   stays below 0.07, consistent with §4's verdict that DRC transmission, although no longer clearly
   contracting, has not resumed growth (no week since 2026-08-16 has exceeded 640, and the 6-week slope
   remains −6.4%).

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-10-13.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (8978 / 4336) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles (8978 + 367 = 9345 … 8978 + 626 = 9604; 4336 + 170 = 4506 … 4336 + 321 = 4657); non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-10-13.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived by interpolation from the Numbers ladder; strongly non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-10-13.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior (0.001–0.364) |
| `forecasts/all/underreporting/2026-10-13.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-10-13.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; `still_+4 ≥ §6 underreporting_rate` at every quantile; all fractions in [0,1]; 3 dp |

Shared-frame columns are identical across CSVs: `forecast_date` **2026-10-13**; `anchor_date`
**2026-10-10**; `days_from_anchor` **8 / 15 / 22 / 29**; `horizon_date` **2026-10-18 / 10-25 / 11-01 /
11-08**; `current_week_ending` **2026-10-11** with `horizon_week_ending` equal to `horizon_date` at the
same +k. Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its
metadata JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16
(640 cases / 367 deaths) and has fallen at roughly −5 to −6%/week over six to eight weeks — but it has
been **flat for the last four** (475 → 383 → **487** → **~431** cases; 222 → 192 → **224** → **~218**
deaths), with 4-week log slopes of −0.5% (cases) and +1.0% (deaths), so the Rt proxy is re-read at
**0.88–1.00** and the four-week central path is cut from last run's −7.0%/week to **−3.75%/week**, to
~369 cases and ~176 deaths in the week to 2026-11-08, adding **~1630 cases and ~785 deaths** to reach
**~10608 / ~5121**; `reacceleration` is consequently raised to 0.31 / 0.25 / 0.20 / 0.17 (cases) and
`peak_decline` is the biggest death bin at +1 (0.41) only because the current death week's CFR of 0.506
reverts to the six-week robust 0.483. The reported cumulative CFR is flat at 48.30% and the suspect pool
in isolation has jumped 14% to a record weekly mean of 963 (2.23 per unit of weekly incidence), so DRC
reporting rates are trimmed to **0.450** (cases) and **0.615** (deaths) — a true epidemic ~2.22× the
reported one with a true CFR near **35.3%**, stable across eight runs — while the current cohort week is
~69% unreported for cases and ~59% for deaths (only one day of weekend truncation, half of last week's),
and the four-week chance that at least one of the nine land-border neighbours records a newly confirmed
case is **~36%**, dominated by Uganda (0.170) on the Ituri/Nord-Kivu corridor.
