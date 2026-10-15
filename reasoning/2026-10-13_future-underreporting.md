# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-10-13 · **information cutoff** 2026-10-13T00:00:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-10-13.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). Fractions of the cohort, not counts.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series. Runs 2026-05-14 → **2026-10-10** (141 data rows). Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — provenance of the newest points: GitHub mirror (`INRB-UMIE/BDBV2026-Data`) stale at **2026-10-06** (`used_local_cache: true`, `downloaded_this_run: false`); 10-07…10-10 supplied by INSP SitRep fallback (N°146–N°149). For **10-07 and 10-08** the parsed grid returned the defective values cases="4", deaths="2" (same signature as the 10-01/10-04/10-05/10-06 parser conflicts listed under `github_parser_conflicts`), so those two cells are blank in the processed series.
3. `forecasts/future_underreporting/2026-10-06_v2.csv` and `reasoning/2026-10-06_future-underreporting_v2.md` — the prior for this task (scored in §6; its delay-curve tables are reused as the base shape that I stretch, not copied as answers).

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator exists anywhere in `data/processed/`. See §7 for what that forecloses. Nothing outside population-level surveillance aggregates was used, and no operational/clinical/laboratory-method material was read or relied on.

---

## 2. Frame

- **anchor_date = 2026-10-10** — latest date on or before the cutoff with a reported cumulative confirmed figure. **anchors: cases 8978, deaths 4336** (also recovered 2356, suspects in isolation 945).
- **current_week_ending = 2026-10-11** (latest Sunday ≤ forecast_date 2026-10-13). The week runs one day **past** the anchor.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-10-05 … 2026-10-11** that will eventually be reported as confirmed. Index cohort days i = 0 (10-05) … 6 (10-11).
- Horizons: 0 = reported by 10-11; +1 = 2026-10-18, +2 = 2026-10-25, +3 = 2026-11-01, +4 = 2026-11-08.
- **Age geometry.** At the anchor, cohort day i has had age a_i = 10-10 − (10-05+i) = 5,4,3,2,1,0 for i=0…5; day 10-11 has no report yet (F = 0). By the end of week +k, age = 6 + 7k − i.
- **Branch.** Horizon 0 is defined by *reports published up to and including 10-11*, and the series stops at 10-10. SitRep numbering is daily and unbroken through the cohort week (N°143 on 10-04 → N°149 on 10-10), and Sundays are routinely published (09-13, 09-20, 09-27, 10-04 all present), so an N°150 dated 10-11 plausibly exists. Against: the metadata's fallback crawl enumerated 10-07…10-10 and found nothing later, and the mirror is 4 days stale. I take **Branch A (no 10-11 report) at 0.60** and **Branch B (a 10-11 report booked one more day) at 0.40**. This is a genuine judgement call; it moves horizon-0 cases by 0.063 and deaths by 0.041 (§4), and I widen the h0 and +1 tails for it (§5).

---

## 3. Truncation and delay-shape evidence (all arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid

Cumulative confirmed read directly off the CSV; 10-03 is absent from the file, so the w/e 10-04 figures use the *endpoint* 8603/4148 which is exact.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 09-13 | 7258 | 572 | 3510 | 284 |
| 09-20 | 7733 | 475 | 3732 | 222 |
| 09-27 | 8116 | 383 | 3924 | 192 |
| 10-04 | 8603 | **487** | 4148 | **224** |
| **10-11 (current)** | 8978 @ **10-10** | **375 over 6 d** | 4336 @ **10-10** | **188 over 6 d** |

**Weekday correction of the 6-day current week (Mon 10-05 … Sat 10-10).** Two routes:
- *Sunday-share route.* Sunday increments / week total: 09-13 58/572 = 10.1%; 09-20 61/475 = 12.8%; 09-27 49/383 = 12.8% ⇒ mean **11.9%** ⇒ week ≈ 375/0.881 = **426**.
- *Weekday-matched route.* Mon–Sat of w/e 10-04 = C(10-03) − C(09-27); 10-03 missing, interpolate C(10-03) ≈ (8442+8603)/2 = 8522.5 ⇒ 406.5. Ratio 375/406.5 = 0.9225 ⇒ 487 × 0.9225 = **449**.
I adopt **≈ 440 booked cases** for w/e 10-11 (range 426–449). Deaths, same two routes: Sunday shares 12.3/14.9/12.0% ⇒ mean 13.1% ⇒ 188/0.869 = 216; weekday-matched C(10-03) ≈ 4114 ⇒ Mon–Sat 190, 188/190 = 0.9895 × 224 = 222. Adopt **≈ 219 booked deaths** (216–222).

**Booked week-over-week ratio:** cases 440/487 = **0.903**; deaths 219/224 = **0.978**.

**Matched trailing-7-day windows (cases), C(D) − C(D−7):** 10-04 **487** (vs 383 seven days earlier, ratio 1.272); 10-05 **494** (vs 398, 1.241); 10-06 **504** (vs 404, 1.248); 10-09 **472** (vs 496, 0.952); 10-10 **455.5** (interpolated endpoint). The trailing-7 case total **peaked at 504 on 10-06 and fell to ≈456 by 10-10 (−9.5% in four days)**. Deaths trailing-7: 224, 224, 223, 235, 222 — essentially flat.
⇒ **The early-October rebound in bookings crested inside the cohort week and is easing; death bookings are flat.**

**Dumps.** The only step that could look like a backlog dump is 10-06 → 10-09: +186 cases / +110 deaths over **3 days** = **62.0 cases/day, 36.7 deaths/day**, against the surrounding daily run-rate of 62–66 cases (10-05 +62, 10-06 +63, 10-10 +64). That is a proportional catch-up of two unparsed publication days, **not** a reconciliation dump. Days since the last dump in the inherited inventory (08-09): 22 + 30 + 10 = **62 days**, against a maximum precedent inter-dump gap of 32 days — so a late reconciliation batch stays in the right tail, but nothing in the current week is one.

### 3.2 Backlog depth — the suspects-in-isolation stock

7-day means of `national_suspected_cases_in_isolation`, read off the CSV:
- **w/e 09-27**: (839+885+893+848+828+773+817) = 5883/7 = **840.43**
- **w/e 10-04**: six observed (759, 851, 842, 869, 846, 896) = 5063; 10-03 interpolated ≈ (846+896)/2 = 871 ⇒ 5934/7 = **847.71**
- **current week**, six observed (890, **1066**, 980, 950, 946, 945) = 5777/6 = **962.83**. Weekday-matched to the same Mon–Sat of w/e 10-04 (5038/6 = 839.67): ratio 962.83/839.67 = **1.1467** ⇒ 847.71 × 1.1467 = **972**.

Sequence 840 → 848 → **972 (+14.7%)**; the 10-06 value **1066** is the series maximum (previous max 938 on 09-14). The pending-classification stock has jumped to a record while confirmations fell.

**Clearance rate** (confirmations/day ÷ stock): 54.71/840.43 = 0.0651 (w/e 09-27) → (487/7)/847.71 = 69.57/847.71 = **0.0821** → (440/7)/972 = 62.86/972 = **0.0647** (**−21.2%**).
**Implied case residence time** R = stock ÷ confirmations/day: 15.361 → 847.71/69.57 = **12.185** → 972/62.86 = **15.463 d** (**+26.9%**). *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day: 30.64 → 847.71/32.0 = **26.49** → 972/31.286 = **31.07 d** (**+17.3%**).

⇒ **Both pipelines slowed this week, reversing last week's speed-up — cases more than deaths.**

**Is the inflow rising too?** inflow ≈ Δstock/day + confirmations (+ discards): w/e 10-04 (847.71 − 840.43)/7 = +1.04 + 69.57 ≈ **70.6/day**; current (972 − 847.71)/7 = +17.76 + 62.86 ≈ **80.6/day**. Ratio **1.14**. Presentations up 14% while confirmations fell 10% and the stock hit a record: the queue is **widening at both ends**. That is the single most important signal this run and it points to **more** right-truncation of the current cohort than last week's cohort had.

**Outcome-side corroboration.** Recovered throughput: 186/7 = 26.57/day (w/e 09-27) → 147/7 = **21.0** (w/e 10-04) → 121/6 = **20.2/day** (current Mon–Sat) — falling, consistent with a strained processing pipeline rather than an acceleration. Pending-outcome reservoir (cases − deaths − recovered): 2104 (09-27, 25.92%) → 2220 (10-04, 25.81%) → **2286** (10-10, **25.46%**): still growing in level, share still drifting down.
**CFR checks.** Crude: 0.48349 (09-27) → 4148/8603 = 0.48216 → 4336/8978 = **0.48296** — flat, no lethality or case-mix signal. Incremental (weekday-corrected) CFR ÷ cumulative: w/e 10-04 (224/487)/0.48216 = **0.954**; current (219/440)/0.48296 = **1.031** — deaths booked marginally *faster* than cases this week, which argues against widening the case–death curve gap much.

### 3.3 Growth factor for the cohort weights

Four channels for the weekly incidence ratio r: booked ratio **0.903**; trailing-7 cresting (504 → 456, i.e. easing); inflow proxy **+14%** (arguing flat-to-rising true incidence); deaths bookings **0.978**. Because bookings under-state incidence when the delay curve is *lengthening*, I resolve toward flat: **r = 0.98/week**, used both for the weights and for the deficit route in §3.4, 90% range 0.80–1.15.
g = 0.98^(1/7) = exp(−0.0202027/7) = exp(−0.00288610) = **0.9971180**.
Weights w_i = g^i, i = 0…6: 1.000000, 0.997118, 0.994244, 0.991378, 0.988521, 0.985672, 0.982831; **Σw = 6.939764**. (With r ≈ 1 these are nearly flat and do essentially no work — under 0.002 on the headline.)

### 3.4 Delay median m — cases

- *Residence route* (ratio m/R = 0.4677, carried from the 08-25 calibration: median 4.6 d at R = 9.836): R = 15.463 ⇒ m = 0.4677 × 15.463 = **7.232 d**.
- *Deficit route*: at last week's curve (m = 5.90, E[d] = 7.31) and r = 0.98, expected bookings = 487 × 0.98 = 477 against **440** observed ⇒ shortfall **37** at I ≈ 63/day ⇒ ΔE ≈ **+0.59 d** ⇒ E ≈ 7.90; with E/m = 1.2398 ⇒ m ≈ 7.90/1.2398 = **6.37 d**.

I adopt **median 6.80 days** (prior 5.90 d, **+15.3%**) — the straight midpoint of the two routes. *Why not the residence value:* the stock jump is driven partly by one spike day (1066 on 10-06) and the stock is a case-side queue that includes discards. *Why not the deficit value:* it assumes r = 0.98 exactly; on the "incidence genuinely easing" reading there is no shortfall and less lengthening. *Why lengthen at all:* clearance −21%, record stock, inflow +14%, recoveries falling — four independent aggregates agreeing in direction.

**Curve.** F(d) = P(booked within d days). I stretch last run's adopted curve in time by 6.80/5.90 = 1.15254, i.e. F_new(d) = F_old(0.86765 d), asymptote **0.958** (last run 0.960; nudged down for the 4-day-stale mirror and the two unparsed days). Worked example, d = 3: 3 × 0.86765 = 2.60295 ⇒ F_old interpolates .137 + 0.60295 × (.225 − .137) = .137 + .05306 = **.190**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .063 | .119 | .190 | .270 | .354 | .437 |

continuing .515 .585 .645 .698 .743 .780 .810 (d = 7…13); .836 .856 .872 .885 .896 .906 .913 (14…20); .920 .925 .930 .933 .937 .940 .943 (21…27); .945 .946 .948 .948 .949 .950 .952 (28…34); asymptote **0.958**.
Median check: F(6) = .437, F(7) = .515 ⇒ 6 + (0.500 − 0.437)/0.078 = 6 + 0.81 = **6.81 d** ✓. E[d] ≈ 7.31 × (6.80/5.90) = **8.43 d**.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653 from the same 08-25 calibration): R_d = 31.07 ⇒ m_d = 0.3653 × 31.07 = **11.35 d**.
- *Deficit route*: at the prior curve (m_d = 8.80, E_d = 10.6) and r = 0.98, expected 224 × 0.98 = 219.5 against **219** observed ⇒ shortfall ≈ 0.5 at I_d ≈ 31.3/day ⇒ ΔE_d ≈ +0.16 d after rounding to the 224 base ⇒ E_d ≈ 10.76 ⇒ m_d ≈ 10.76/1.2076 = **8.91 d**.

The routes disagree by a factor 1.27. I adopt **median 9.80 days** (prior 8.80, **+11.4%**), *below* the midpoint (10.13). *Why below:* the death channel is the one that did **not** slow on its own evidence — death bookings were flat (ratio 0.978 vs 0.903 for cases) and the incremental CFR ratio moved *up* to 1.031; the residence proxy for deaths borrows a case-side stock and so over-reads the slowdown. *Why above 8.91:* the same queue feeds death confirmation, and 2286 confirmed cases carried no recorded outcome at 10-10.
⇒ **case–death curve gap 9.80 − 6.80 = 3.00 d** (last week 2.90 d). Edging up only because both curves stretched; the *relative* widening is held back deliberately, per the two deaths-side signals above.

F_d(d) = prior F_d stretched by 9.80/8.80 = 1.113636, i.e. F_d_new(d) = F_d_old(0.897959 d), asymptote **0.928** (prior 0.930):
.021 .049 .082 .123 .172 .227 .286 (d = 0…6); .345 .402 .458 .511 .559 .603 .643 (7…13); .679 .712 .740 .765 .786 .804 .818 (14…20); .831 .842 .852 .861 .868 .874 .879 (21…27); .885 .888 .894 .897 .900 .903 .906 (28…34).
Median check: 9 + (0.500 − 0.458)/(0.511 − 0.458) = 9 + 0.79 = **9.79 d** ✓; E_d ≈ 10.6 × (9.80/8.80) = **11.8 d**.

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw. Cumulatives at +k use ages 6 + 7k − i and are **branch-independent** (both branches have reported through 10-18 by the end of week +1).

### Cases
**Branch A** (ages 5,4,3,2,1,0, then 0): .354(1.000000) + .270(0.997118) + .190(0.994244) + .119(0.991378) + .063(0.988521) + .022(0.985672) = 0.354000 + 0.269222 + 0.188906 + 0.117974 + 0.062277 + 0.021685 = **1.014064**; /6.939764 = 0.146124 ⇒ h0 = **0.853876**.
**Branch B** (ages 6…0): .437 + .354(0.997118) + .270(0.994244) + .190(0.991378) + .119(0.988521) + .063(0.985672) + .022(0.982831) = 0.437000 + 0.352980 + 0.268446 + 0.188362 + 0.117634 + 0.062097 + 0.021622 = **1.448141**; /6.939764 = 0.208673 ⇒ h0 = **0.791327**.
**Blend 0.60/0.40: 0.6(0.853876) + 0.4(0.791327) = 0.512326 + 0.316531 = 0.828857 ⇒ `unreported_this_week` = 0.829.**

Weekly cumulative reported shares (Σ w_i F / Σw): **+1** (F = .810 .780 .743 .698 .645 .585 .515) = 4.738829/6.939764 = 0.682852 ⇒ still **0.317148**; **+2** (.913 … .836) = 6.111974/6.939764 = 0.880718 ⇒ still **0.119282**; **+3** (.943 … .920) = 6.472130/6.939764 = 0.932615 ⇒ still **0.067385**; **+4** (.952 … .945) = 6.580766/6.939764 = 0.948241 ⇒ still **0.051759**.

Increments on Branch A: +1 = 0.853876 − 0.317148 = 0.536728; +2 = 0.197866; +3 = 0.051897; +4 = 0.015626; residual 0.051759 (Σ = 0.853876 ✓). Branch B changes only +1 (0.474179). Blended +1 = 0.6(0.536728) + 0.4(0.474179) = **0.511709**; blended Σlate = 0.777098, + residual 0.051759 = 0.828857 ✓.

**Two adopted adjustments.**
1. **Residual 0.048** (curve implies 0.0518; prior adopted 0.042). *Below the curve:* the cumulative series demonstrably self-heals — the 10-07/10-08 publication failure was absorbed into the 10-09 cumulative at exactly the running rate (62.0/day), with no loss. *Above last week:* record stock (972 mean, 1066 peak), throughput −10%, 62 dumpless days of ageing material, mirror 4 days stale, suspect channels dark 67/91 days.
   Rescale Σlate to 0.829 − 0.048 = 0.781: factor 0.781/0.777098 = 1.005021 ⇒ +1 = 0.514278, +2 = 0.198859, +3 = 0.052158, +4 = 0.015704.
2. **Shave +1 by 5.0%** (0.025714), loading +0.014/+0.008/+0.004 onto +2/+3/+4. *For the shave:* curve-based +1 has over-predicted in every prior run; the pipeline is lengthening, not catching up, so near-term arrival is the part most likely to slip. *Bigger than last run's 4.0%:* record queue, stale mirror, two unparsed days inside the cohort window.

| cases | +1 (10-18) | +2 (10-25) | +3 (11-01) | +4 (11-08) |
|---|---|---|---|---|
| `late_report_fraction` | **0.489** | **0.212** | **0.060** | **0.020** |
| `still_unreported_fraction` | **0.340** | **0.128** | **0.068** | **0.048** |

Coherence: 0.489 + 0.212 + 0.060 + 0.020 = 0.781; + 0.048 = **0.829** ✓; cumulative 0.829 − 0.489 = 0.340 → 0.128 → 0.068 → 0.048 ✓ (non-increasing ✓).

### Deaths
**Branch D-A**: .227 + .172(0.997118) + .123(0.994244) + .082(0.991378) + .049(0.988521) + .021(0.985672) = 0.671226; /6.939764 = 0.096722 ⇒ h0 = **0.903278**.
**Branch D-B**: .286 + .227(0.997118) + .172(0.994244) + .123(0.991378) + .082(0.988521) + .049(0.985672) + .021(0.982831) = 0.955291; /6.939764 = 0.137655 ⇒ h0 = **0.862345**.
Same 0.60/0.40 weights (the missing day is missing from both columns): **0.6(0.903278) + 0.4(0.862345) = 0.886905 ⇒ 0.887.**

Cumulatives: **+1** (.643 … .345) = 3.494699/6.939764 = 0.503547 ⇒ still **0.496453**; **+2** (.818 … .679) = 5.260209/6.939764 = 0.757981 ⇒ still **0.242019**; **+3** (.879 … .831) = 5.955851/6.939764 = 0.858192 ⇒ still **0.141808**; **+4** (.906 … .885) = 6.219303/6.939764 = 0.896184 ⇒ still **0.103816**.
D-A increments: +1 = 0.406825, +2 = 0.254434, +3 = 0.100211, +4 = 0.037992; D-B +1 = 0.365892 ⇒ blended +1 = **0.390452**; Σlate = 0.783089 + residual 0.103816 = 0.886905 ✓.

**Residual 0.086.** The curve implies 0.1038 (2.01× the cases curve residual). I set the adopted deaths residual at **1.79×** the adopted cases residual (0.048), unchanged in ratio from last run: the death channel moved in parallel with cases and was the steadier of the two this week, but retrospective attribution keeps the deeper unobserved queue — the suspected-deaths column has been dark since 07-11 (**91 days**) and 2286 confirmed cases had no recorded outcome at 10-10.
Rescale Σlate to 0.887 − 0.086 = 0.801 (factor 0.801/0.783089 = 1.022872): +1 = 0.399383, +2 = 0.260253, +3 = 0.102503, +4 = 0.038861. Shave +1 by the **same relative 5.0%** (0.019969), loading +0.011/+0.006/+0.003.

| deaths | +1 (10-18) | +2 (10-25) | +3 (11-01) | +4 (11-08) |
|---|---|---|---|---|
| `late_report_fraction` | **0.379** | **0.271** | **0.109** | **0.042** |
| `still_unreported_fraction` | **0.508** | **0.237** | **0.128** | **0.086** |

Coherence: 0.379 + 0.271 + 0.109 + 0.042 = 0.801; + 0.086 = **0.887** ✓; cumulative 0.887 − 0.379 = 0.508 → 0.237 → 0.128 → 0.086 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus two weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, comonotone between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the branch** (does a 10-11 SitRep exist). It moves only h0 and, through it, `late_+1`. I treat it as comonotone with m (loaded into the same severity index) and implement it as tail widening on h0 only: ∓0.015 at p05/p95, ∓0.010 at p10/p90, ∓0.0075 at p15/p85, ∓0.005 at p20/p80, tapering to ∓0.001 at p40/p60.
- **Third driver: the asymptote/residual**, weakly correlated with m, used only to widen the **+3/+4** tails (cases ±0.012/±0.018 at p05/p95; deaths ±0.015/±0.022) and, via shave-size uncertainty, the `late_+1` tails (cases ±0.020, deaths ±0.018 at p05/p95).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is non-monotone in m (cases +4, deaths +2, both near saturation), the scenario values are sorted before being assigned to quantile columns — which is what a quantile of a derived variable means.

**Percentile assignment for m (cases):** p05 4.6, p10 5.1, p15 5.5, p20 5.8, p25 6.0, p30 6.2, p35 6.4, p40 6.55, p45 6.7, **p50 6.80**, p55 6.95, p60 7.1, p65 7.3, p70 7.5, p75 7.8, p80 8.2, p85 8.7, p90 9.4, p95 10.8 days (0.68×–1.59× the median). **For m_d (deaths):** 6.4, 7.1, 7.7, 8.2, 8.6, 8.95, 9.25, 9.45, 9.65, **9.80**, 10.0, 10.25, 10.55, 10.9, 11.35, 11.9, 12.7, 13.8, 15.8 (0.65×–1.61×) — a wider relative spread, because the two death routes disagree by 1.27× and the suspected-deaths channel is 91 days dark.

**Evaluation.** Rather than tabulate 19 full curves, each quantity was computed exactly at four (cases) / three (deaths) anchor scales and interpolated piecewise-linearly in m, then offset by the fixed §4 adjustments (which apply identically on every path, preserving the identities):

*Cases anchors* (blend 0.6/0.4, same weights): h0 = 0.737 at m = 4.60, 0.800 at 5.90, **0.829 at 6.80**, 0.867 at 8.50 (slopes 0.0485 → 0.0322 → 0.02235 → ~0.017 per day). still_+1 = 0.1657 / 0.2539 / **0.3171** / 0.4258; still_+2 = 0.0646 / 0.0930 / **0.1193** / 0.1800; still_+3 = 0.0470 / 0.0571 / **0.0674** / 0.0945; still_+4 = 0.0425 / 0.0466 / **0.0518** / 0.0642. Fixed offsets to the adopted medians: still_+1 +0.023, +2 +0.009, +3 +0.001, +4 −0.004.
*Deaths anchors*: h0 = 0.873 at m_d = 8.80, **0.887 at 9.80**, 0.909 at 12.00; still_+1 = 0.4438 / **0.4965** / 0.5908; still_+2 = 0.2041 / **0.2420** / 0.3295; still_+3 = 0.1232 / **0.1418** / 0.1903; still_+4 = 0.0938 / **0.1038** / 0.1311. Offsets: +1 +0.012, +2 −0.005, +3 −0.014, +4 −0.018.

Resulting 90% intervals (lo90–hi90): cases h0 **0.722–0.921**; deaths h0 **0.815–0.954**; cases still_+1 0.189–0.575, still_+4 0.021–0.097; deaths still_+1 0.321–0.736, still_+4 0.035–0.181. Widths are deliberately large on the downside for cases (a fast-catch-up scenario at m = 4.6 is still live if the record stock is a one-week artefact of the 10-06 spike) and on the upside for deaths.

---

## 6. Scoring the prior (`2026-10-06_v2`) and what I changed

The prior forecast the **w/e 10-04 cohort** from an anchor at 10-02. Three of its inputs can now be checked against realised data; its headline (0.879 of that cohort unreported at 10-04) cannot, because no onset-dated series exists — the check is indirect, through the booked increments.

1. **Booked cases for w/e 10-04: prior extrapolated 449, realised 487** (−7.8% error). Its weekday correction from 5 observed days was too conservative.
2. **Isolation stock for w/e 10-04: prior extrapolated 816, realised ≈ 848** (−3.8%). It read the stock as draining faster than it did.
3. **Its `r` call.** The prior resolved the catch-up-vs-re-acceleration question ~55/45 toward catch-up and adopted r = 0.95; the realised Sunday-grid ratio was 487/383 = **1.272**. The rebound was real and larger than it allowed. Its derived residence (12.722 d) was close to the realised 12.185 d, so the *curve* it adopted (m = 5.90) was defensible for that cohort — the miss was in the level of incidence, not the delay shape.
4. **Its branch weighting was vindicated**: it put 0.85 on "no 10-03 figure exists", and the 10-03 row is **still absent** from the refreshed series a week later.

**Changes made as a result.** (i) I no longer discount an observed move in booked increments toward my prior view: this week the evidence points the *other* way (lengthening queue), and I have taken it at close to face value rather than splitting the difference as the prior did — hence m rising 15% rather than being held. (ii) I use **two** explicit weekday-correction routes and adopt a value between them (440) instead of one extrapolation. (iii) Branch weight moved from 0.85/0.15 to **0.60/0.40**, because the unobserved day here is a **Sunday** that has been published in all four preceding weeks, unlike the 10-03 Saturday. (iv) The +1 shave went 4.0% → 5.0% and the residuals 0.042 → 0.048 (cases) and 0.075 → 0.086 (deaths), all in the direction the queue evidence points.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With asymptote 0.958, E[d] = 8.43 d and g = 0.997118, booked ≈ 0.958 × exp(8.43 × 0.0028861) = 0.958 × 1.02463 = 0.9816 × I. *Direct route:* 440/0.9816 ≈ **448**. *Propagated route:* w/e 10-04 booked 487 at the prior curve (factor 0.960 × exp(7.31 × 0.0073276) = 1.01283) ⇒ true ≈ 481; × r = 0.98 ⇒ **471**. Adopt **≈ 460 true cases** in 10-05…10-11 (roughly 390–530). Deaths: direct 219/(0.928 × 1.03464) = 219/0.9602 ≈ 228; propagated 224/1.00512 × 0.98 ≈ 219; adopt **≈ 224** (190–260).
**Implied arrivals (medians × cohort):** cases — not yet reported at 10-11 ≈ 381; arriving in week +1 ≈ 225, +2 ≈ 98, +3 ≈ 28, +4 ≈ 9; still outstanding after four weeks ≈ 22. Deaths — ≈ 199 outstanding at 10-11; +1 ≈ 85, +2 ≈ 61, +3 ≈ 24, +4 ≈ 9; ≈ 19 after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.829) × 460 = **79** cases, so of the ≈440 booked during 10-05…10-11, ≈ **361 (82%) were late reports for earlier cohorts** = 51.6/day. The same statistic for w/e 10-04 (booked 487, true ≈ 481, prior h0 0.879 ⇒ on-time 58) is 61.3/day. **61.3 → 51.6/day: the backfill stream narrowed**, exactly as a lengthening queue predicts, and it is an internal consistency check on the direction of the curve change.

**What the permitted evidence does not let me assess.** (i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field; it is inferred only through the stock/throughput residence proxy, which is an upper bound and borrows a case-side stock for the death metric. (ii) **Testing scale-up cannot be assessed at all** — there is no test-count, lab-capacity or turnaround series anywhere in the repo, so I cannot separate "more testing surfacing older backlog" from "more suspects presenting"; that confounder is precisely what would discriminate between the two readings of the record isolation stock, and its absence is the main reason the cases m interval spans 4.6–10.8 d. (iii) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 62-dumpless-day count. (iv) **The investigation queue is invisible**: `national_suspected_cases_under_investigation` and `national_cumulative_suspected_cases` frozen at 08-04 (67 days), `national_cumulative_suspected_deaths` at 07-11 (91 days). (v) **Anchor fragility**: the 10-09/10-10 points come from the INSP fallback alone, with the GitHub mirror 4 days stale and no cross-check; two cohort-week days (10-07, 10-08) have no cases/deaths cells at all, and 10-03 is still missing, forcing one interpolation in the w/e 10-04 weekday correction. Any disagreement between channels is noted in §1; none of the figures used here conflicts with the reference series.

**Self-check.** All fractions ∈ [0,1]; 18 rows + header matching the required schema; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified at p05, p50, p95 for both metrics); all 19 columns ascending in every row.
