# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-10-06 (pipeline runtime contract; no clock available)
**Information cutoff:** 2026-10-06T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true deaths
(by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including* reports
that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to the
late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-10-06.csv` (6 data rows = 1 country x 2 metrics x 3 quantities,
full 19-column quantile grid). No `_v2` suffix needed — `forecasts/underreporting/` previously held only
2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22 and 09-29; nothing was overwritten.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract I treat
`forecasts/underreporting/2026-09-29.csv` + `reasoning/2026-09-29_underreporting.md` as the prior. It is a
**prior, not a template**: every number below is re-derived from the data files. §7 states what changed and
scores the prior's three explicit stated tests, **all three of which this week's data resolves.**

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (absolute path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected-in-isolation, suspected-under-investigation; 2026-05-14 -> **2026-10-02** (134 dated rows; 6 new rows 09-27…10-02, **plus three repaired rows**, see §1.1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. **Mirror `latest_date` is now 2026-10-02 on *four* indicators simultaneously**: cases **8442**, deaths **4080**, recovered **2213**, isolation **846**. `insp_fallback` = report_date **2026-10-01**, sitrep **N°141**, `values` **empty**, `grid_indicators_found` = cases + deaths. Suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `github_parser_conflicts` gains **eight** new entries: 09-23, 09-24, 09-25 (recovered + isolation) and **09-27, 09-28, 09-29, 09-30, 10-01 on `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths`** — the first ever conflicts on the two estimated metrics (§1.1) |
| `data/processed/outdated_INSP_reports.csv` | **A fifth row appeared**: `moved_at` **2026-10-05**, `2026-10-01_INSP_report.pdf` (report_date 2026-10-01, number **140**) superseded by `2026-10-01_n141_INSP_report.pdf`. **Second republication event in 10 days** (previous 2026-09-26; before that 2026-07-28). |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, as-of 2026-07-28. Byte-identical to the last six weeks. Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2). |
| `reasoning/2026-09-29_underreporting.md` | Prior (DRC r_c 0.592 / r_d 0.815), its `CFR_obs` = 0.508, `p_true` = 0.3693, ratio 0.727, r_A 0.957, r_B 0.812, its method, and its **three explicit stated tests** (§8 items 12a/12b/12c), which this run scores (§7). |

### 1.1 Data-quality events this week — the three biggest are all **repairs**

**(i) The 2026-09-16 deaths value has been RESTORED.** Last week the row read `DRC,2026-09-16,7475,,1798,,,905,`
— deaths blank, a value that had been published and then disappeared on a refresh. This week it reads
`DRC,2026-09-16,7475,3605,1798,,,905,`. The value is back and identical to the one originally published (3605).
Last week I recorded this as a "mutability" finding and debited r_d; **it was a transient refresh artefact, and
the record self-healed.** Consequence: the unbroken run of daily rows carrying **both** confirmed cases and
confirmed deaths now extends **2026-08-06 -> 2026-10-02 = 26 (Aug 6–31) + 30 (Sep) + 2 (Oct) = 58 consecutive
days** with no missing calendar dates. That is by far the longest clean stretch in the series.

**(ii) The 09-23…09-25 `recovered` and `isolation` defects are resolved — in favour of last week's call.** The
mirror has now reached those dates and `github_parser_conflicts` records the resolution explicitly:
09-23 recovered github **1966** vs parser 70; 09-24 **2001** vs 56; 09-25 **2033** vs 43; and 09-23 isolation
github **893** vs parser 453; 09-24 **848** vs 446; 09-25 **828** vs 474 — `github_retained` on all six. Last
week I **excluded** the 453/446/474 isolation values as unverified because they travelled on the same three
sitreps as a demonstrably corrupt `recovered` field. **That judgement is vindicated**: the true values are
~830–890, not ~450. Prior test (c) resolves to "parse artefact, stay excluded" (§7).

**(iii) `recovered` is now current to the anchor.** Mirror `latest_date` 2026-10-02 for recovered (2213) and
isolation (846). For the first time in this task's history **every** diagnostic — no-outcome share, resolved-
outcome CFR, isolation capacity — is computable **at `anchor_date` itself**, not 4–7 days behind it. The
10-02 column set is complete apart from the two long-dark suspected channels.

**(iv) Adverse, and new: the direct sitrep parser has degraded on the PRIMARY metrics.** Five consecutive new
conflicts, all `github_retained`:

| date | mirror cases | parser cases | mirror deaths | parser deaths |
|---|---|---|---|---|
| 09-27 | 8116 | **270** | 3924 | **49** |
| 09-28 | 8171 | **380** | 3954 | **55** |
| 09-29 | 8224 | **328** | 3982 | **53** |
| 09-30 | 8300 | **474** | 4018 | **76** |
| 10-01 | 8376 | **4** | 4042 | **2** |

Last week's file stated "cases and deaths have never once conflicted between the two channels". **That is no
longer true.** Every parser value is obviously corrupt (it is reading some other cell of the sitrep grid), the
combiner resolved all ten differences to the mirror, and the mirror values are smooth and monotone — so the
*anchor itself is sound*. But the **fallback channel is now unreliable for the two metrics this task
estimates**: if the mirror stalls, there is no usable backstop. Corroborating this, `insp_fallback` for
report_date 2026-10-01 (N°141) carries an **empty `values` object**. Carried as a debit in §4.1.

**(v) A second republication event in 10 days.** `outdated_INSP_reports.csv` gained a row on 2026-10-05: the
10-01 sitrep was re-issued as N°141 superseding N°140, and the combiner used the **superseding** file
(`2026-10-01_n141_INSP_report.pdf` is both the `superseded_by_filename` and the `insp_fallback` `filename`).
Together with 2026-09-26 that is **two retrospective corrections in 10 days**, against one in the preceding 60.
For *this* task specifically that is in-repo evidence that the national source actively corrects the record,
which argues that more of the currently visible gap is recoverable (backfill) and less of it is permanent loss.

**Dark channels, darker still.**
- `national_cumulative_suspected_cases` / `..._under_investigation`: `latest_date` **2026-08-04** (270, 13393).
  08-04 -> 10-02 = 27 d (Aug 4–31) + 30 d (Sep) + 2 d = **59 days** stale (was 53). Ninth consecutive dark week.
- `national_cumulative_suspected_deaths`: last value **91 on 2026-07-11**. 07-11 -> 07-31 = 20 d; + 31 (Aug)
  + 30 (Sep) + 2 (Oct) = **83 days** stale (was 77).

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are parser-vs-mirror
rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority disputes. Standing
resolutions re-checked: mirror retained on the large majority of conflict dates (parser values there are
obviously corrupt — 05-28 recovered `1000001`, 05-29 deaths `2026`, 06-10 cases `1`, the "7" recovered defect
on 09-13 / 09-15 / 09-17, the 70/56/43 and 453/446/474 defects on 09-23…09-25, and now the five-day
cases/deaths defect of §1.1(iv)); `parser_preferred_override` on exactly two dates
(2026-08-08 cases 4209->**4294**, deaths 1916->**1960**; 2026-08-25 deaths 2755->**2744**) — unchanged.

**At this week's anchor the mirror is the sole channel and it is complete.** Cases, deaths, recovered and
isolation all carry mirror `latest_date` 2026-10-02. No reconstruction, no gap fallback and no quarantine was
needed on either estimated metric at or near the anchor.

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|CFR|case.fatality` (case-insensitive) returns **0 matches across 0 files**, re-run this week with the
same pattern as the last four weeks. **There is no external expected-BDBV-CFR band anywhere in this
repository.** The only CFR benchmark applied below is derived **inside the repo** — the fully-resolved
20-case / 2-death Uganda cohort (§4.2) — and it is labelled and treated as highly uncertain (n = 20). **No
remembered or outside number is used anywhere in this file.**

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-10-06 cutoff on which the DRC series reports either
cumulative confirmed cases or deaths = **2026-10-02** (last row of
`data/processed/DRC_numerical_data_daily.csv`; mirror `latest_date` for both metrics).

> **Anchor: 2026-10-02 — confirmed cases C = 8442, confirmed deaths D = 4080.** Four days before
> `forecast_date`. Mirror-sourced and mirror-corroborated on all four reported indicators.

Auxiliary indicators **at the same date**: `recovered` **2213**, `isolation` **846**. Only the two suspected
channels lag: suspected cases / under-investigation at 2026-08-04; suspected deaths at 2026-07-11.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-10-02):**
- Crude cumulative CFR = 4080 / 8442 = **0.48330**
  [8442 x 0.48 = 4052.16; 4080 − 4052.16 = 27.84; 27.84/8442 = 0.0032978 -> 0.4832978;
  check 8442 x 0.4833 = 4052.16 + 27.859 = 4080.02 ✓]

**Increments since the prior anchor (09-26 -> 10-02, 6 days):** cases **+375** (62.500/day), deaths **+179**
(29.833/day). Incremental CFR = 179/375 = **0.47733** [375 x 0.47733 = 179.0 ✓].
Prior window (09-18 -> 09-26, 8 d) was 56.625 cases/day and 28.125 deaths/day, so **+10.4% on cases and +6.1%
on deaths** per day. **The deceleration of the last four weeks has paused and reversed.**

**Daily increments in the new window** (all values mirror-published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | isolation |
|---|---|---|---|---|---|---|
| 09-26 (prior anchor) | 8067 | — | 3901 | — | 2070 | 773 |
| 09-27 | 8116 | +49 | 3924 | +23 | 2088 | 817 |
| 09-28 | 8171 | +55 | 3954 | +30 | 2105 | 759 |
| 09-29 | 8224 | +53 | 3982 | +28 | 2121 | 851 |
| 09-30 | 8300 | +76 | 4018 | +36 | 2162 | 842 |
| 10-01 | 8376 | +76 | 4042 | +24 | 2182 | 869 |
| **10-02 (anchor)** | **8442** | **+66** | **4080** | **+38** | **2213** | **846** |

[Case increments 49+55+53+76+76+66 = **375** = 8442 − 8067 ✓. Death increments
23+30+28+36+24+38 = **179** = 4080 − 3901 ✓.
Largest single case day 76/62.500 = **1.216x** the window mean; largest death day 38/29.833 = **1.274x**.
**No reconciliation dump in this window** — compare 07-22's 4.59x (§3.3); the window is the smoothest of any
run so far.]

### 3.1 Signal A — incidence has **re-accelerated**, and deaths re-accelerated **faster than cases**

Trailing 7-day increments (cases(T) − cases(T−7), deaths(T) − deaths(T−7)). With 09-16 deaths restored
(§1.1(i)) the 09-23 row that was blank last week is now computable:

| 7-day window ending | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|
| 09-23 | 7890 − 7475 = **415** | 3799 − **3605** = **194** | 194/415 = **0.46747** |
| 09-24 | 7946 − 7541 = **405** | 3833 − 3639 = **194** | 194/405 = **0.47901** |
| 09-25 | 7989 − 7614 = **375** | 3852 − 3676 = **176** | 176/375 = **0.46933** |
| 09-26 (prior anchor) | 8067 − 7672 = **395** | 3901 − 3699 = **202** | 202/395 = **0.51139** |
| 09-27 | 8116 − 7733 = **383** | 3924 − 3732 = **192** | 192/383 = **0.50131** |
| 09-28 | 8171 − 7773 = **398** | 3954 − 3759 = **195** | 195/398 = **0.48995** |
| 09-29 | 8224 − 7820 = **404** | 3982 − 3779 = **203** | 203/404 = **0.50248** |
| 09-30 | 8300 − 7890 = **410** | 4018 − 3799 = **219** | 219/410 = **0.53415** |
| 10-01 | 8376 − 7946 = **430** | 4042 − 3833 = **209** | 209/430 = **0.48605** |
| **10-02 (anchor)** | 8442 − 7989 = **453** | 4080 − 3852 = **228** | 228/453 = **0.50331** |

[Checks: 415 x 0.46747 = 194.0 ✓; 405 x 0.47901 = 194.0 ✓; 375 x 0.46933 = 176.0 ✓; 383 x 0.50131 = 192.0 ✓;
398 x 0.48995 = 195.0 ✓; 404 x 0.50248 = 203.0 ✓; 410 x 0.53415 = 219.0 ✓; 430 x 0.48605 = 209.0 ✓;
453 x 0.50331 = 228.0 ✓.]

Three-point means, anchor end vs a week earlier:
- **Cases:** (410 + 430 + 453)/3 = 1293/3 = **431.00/week = 61.57/day**, vs (415 + 405 + 375)/3 = 1195/3 =
  **398.33/week = 56.90/day** -> **+8.2%** (431.00/398.33 = 1.0820).
- **Deaths:** (219 + 209 + 228)/3 = 656/3 = **218.67/week = 31.24/day**, vs (194 + 194 + 176)/3 = 564/3 =
  **188.00/week = 26.86/day** -> **+16.3%** (218.67/188.00 = 1.1631).
- **Incremental CFR, 7-point means** (a steadier read than 3-point): last seven windows
  (0.51139+0.50131+0.48995+0.50248+0.53415+0.48605+0.50331)/7 = 3.52864/7 = **0.50409**, vs the preceding seven
  (09-19…09-25: 0.47458+0.46737+0.50000+0.48558+0.46747+0.47901+0.46933)/7 = 3.34334/7 = **0.47762**
  -> **+5.5%** (0.50409/0.47762 = 1.0554).

> **Regime switch, and it matters for the direction of the CFR bias.** Four weeks of deceleration
> (−12.6%, −21.3%) have given way to re-acceleration (+8.2% cases, +16.3% deaths). Under *decelerating*
> incidence the contemporaneous CFR estimator is biased **up**; under *accelerating* incidence it is biased
> **down**. So a +5.5% rise in the contemporaneous estimator *during* a switch into acceleration implies the
> underlying confirmed-case CFR rose by at least that much. Taken alone that argues the case-finding net is
> **narrowing** (milder infections dropping out of the denominator). §3.2 and §3.6 push back, and the net
> judgement is in §4.2.

**Direction-of-bias check (de-lagged flow: deaths in a 7-day window vs cases in the same-length window shifted
back 6 days), now under acceleration:**
- deaths 09-26…10-02 (**228**) vs cases 09-20…09-26 (8067 − 7672 = **395**) -> 228/395 = **0.57722**
  [395 x 0.57722 = 228.0 ✓]
- deaths 09-25…10-01 (**209**) vs cases 09-19…09-25 (7989 − 7614 = **375**) -> 209/375 = **0.55733**
  [375 x 0.55733 = 209.0 ✓]

Mean **0.56728**. **The bracket has flipped sides.** Last week contemporaneous 0.4866 sat *above* de-lagged
flow 0.3991 (deceleration); this week contemporaneous 0.5078 sits *below* de-lagged flow 0.5673
(acceleration). Width 0.0595, down from 0.088. The flip is exactly what the regime switch predicts and is the
cleanest confirmation so far that the flow-estimator spread is an artefact of growth, not of ascertainment —
which is why §3.2's cohort estimator, which is growth-invariant under a pure lag model, carries the level.

### 3.2 Signal B — the cohort CFR is **stable**; last week's "lag lengthening" did not continue

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this identity
holds **independently of the growth rate**. Computed at three lags on the newest data:

| lag | cohorts used | values | mean |
|---|---|---|---|
| **L = 6** | T = 09-21…09-26 | 3924/7773 = 0.50482; 3954/7820 = 0.50563; 3982/7890 = 0.50469; 4018/7946 = 0.50566; 4042/7989 = 0.50594; 4080/8067 = 0.50576 | **0.50542** |
| L = 7 | T = 09-21…09-25 | 3954/7773 = 0.50868; 3982/7820 = 0.50920; 4018/7890 = 0.50925; 4042/7946 = 0.50868; 4080/7989 = 0.51070 | **0.50930** |
| L = 8 | T = 09-20…09-24 | 3954/7733 = 0.51132; 3982/7773 = 0.51229; 4018/7820 = 0.51381; 4042/7890 = 0.51230; 4080/7946 = 0.51347 | **0.51264** |

[L=6 sum: 0.50482+0.50563 = 1.01045; +0.50469 = 1.51514; +0.50566 = 2.02080; +0.50594 = 2.52674;
+0.50576 = 3.03250; /6 = 0.505417 ✓.
L=7 sum: 0.50868+0.50920 = 1.01788; +0.50925 = 1.52713; +0.50868 = 2.03581; +0.51070 = 2.54651; /5 = 0.509302 ✓.
L=8 sum: 0.51132+0.51229 = 1.02361; +0.51381 = 1.53742; +0.51230 = 2.04972; +0.51347 = 2.56319; /5 = 0.512638 ✓.
Spot checks: 7773 x 0.50482 = 3923.96 ✓; 8067 x 0.50576 = 4080.0 ✓; 7946 x 0.51347 = 4080.0 ✓;
7989 x 0.51070 = 4079.98 ✓.]

> **Two findings.** (1) **Level:** L=6 moved only 0.50449 -> **0.50542** (+0.0009) and the six individual
> cohorts span just 0.50469–0.50594 (**width 0.00125**) — the tightest the estimator has ever been. (2)
> **Lag:** the per-day-of-L spread is (0.51264 − 0.50542)/2 = **0.00361/day**, against last week's
> (0.51271 − 0.50449)/2 = **0.00411/day**. Last week I read a rising spread as a ~2-day lengthening of the
> confirmation->death booking lag and debited r_d −0.003. **It did not continue** — the spread *narrowed* and
> the L=6 level did **not** rebound to 0.512. The parsimonious reading now is that the L-spread is a largely
> **mechanical** feature (with cases fixed at T and deaths still accruing, longer L always reads higher) and
> the booking lag is stable. Most of last week's debit is given back (§4.1).

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.48330**; the crude series 09-26…10-02 reads 0.48358, 0.48348, 0.48390, 0.48420, 0.48410,
  0.48258, **0.48330** — a band of width **0.0016**, net drift (0.48330 − 0.48358)/6 = **−0.0000467/day**
  (last week +0.0000976/day). Essentially flat with a marginal downward tilt.
- 6-day incremental **0.47733**; 7-day-incremental 7-point mean **0.50409** (§3.1).
- **14-day smoothed** 09-18 -> 10-02: cases 8442 − 7614 = **828**, deaths 4080 − 3676 = **404**, ratio
  404/828 = **0.48792** [828 x 0.48792 = 404.0 ✓]. Preceding 14 days (09-04 -> 09-18): cases
  7614 − 6522 = 1092, deaths 3676 − 3134 = 542, ratio **0.49634** [1092 x 0.49634 = 542.0 ✓]. The 14-day
  smoothed ratio **fell −1.7%** — the opposite sign to §3.1's 3-point and 7-point weekly readings. **The two
  smoothing scales disagree this week**, which is itself the reason `CFR_obs` is held, not moved.
- Flow resolved-outcome CFR, now computable **at the anchor** (recovered current): week ending 10-02, deaths
  4080 − 3852 = 228, recoveries 2213 − 2033 = 180 -> 228/408 = **0.55882** [408 x 0.55882 = 228.0 ✓]; week
  ending 10-01, deaths 4042 − 3833 = 209, recoveries 2182 − 2001 = 181 -> 209/390 = **0.53590**
  [390 x 0.53590 = 209.0 ✓]. Last week 0.5358 / 0.5404 — **flat**.
- Pooled resolved-outcome CFR at 10-02 (known biased **up**) = 4080/(4080 + 2213) = 4080/6293 = **0.64834**
  [6293 x 0.64834 = 4080.0 ✓], continuing its steady fall: 0.6832 -> 0.6722 -> 0.6704 -> 0.6672 -> 0.6595 ->
  **0.6483**.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.508 — unchanged**, plausible range narrowed to
> **[0.478, 0.538]** (±0.030, from last week's ±0.038). Placed between the L=6 cohort (0.5054) and the L=7
> cohort (0.5093), just above the 7-day-incremental 7-point mean (0.5041), above the 14-day smoothed (0.4879)
> and the 6-day incremental (0.4773), and below the L=8 cohort (0.5126); the crude 0.4833 sits below as a
> right-censored reading, the de-lagged flow 0.5673 above as the upward-biased extreme **under acceleration**,
> and flow/pooled resolved-outcome (0.536–0.559 / 0.648) above as upper bounds. **Holding the level is the
> judgement call**, and it rests on the cohort estimator being the only growth-invariant member of the family
> and being extraordinarily tight this week (six cohorts within 0.00125) and stable across weeks
> (0.50449 -> 0.50542). The range narrows because the two flow families now *bracket* 0.508 from below and
> above rather than both sitting on one side.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; the clock is at 72 days

The 2026-07-22 event, **re-derived from the CSV this run**. Baseline from the nine non-dump flanking days
07-18…07-21 and 07-23…07-27:
- cases: 77 + 79 + 50 + 63 + 68 + 102 + 125 + 62 + 98 = **724**; 724/9 = **80.44/day**
- deaths: 37 + 37 + 32 + 34 + 40 + 45 + 51 + 32 + 50 = **358**; 358/9 = **39.78/day**

Booked on 07-22: cases 2905 − 2536 = **369**; deaths 1269 − 1033 = **236**. Excess = 369 − 80 = **289 cases**,
236 − 40 = **196 deaths**. Recovered moved only 506 -> 519 = **+13** that day.

Two readings of its depth, both showing deaths deeper than cases (**the durable content of this signal**):
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths ->
  deaths **18.97/11.40 = 1.66x** as deep proportionally.
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR 358/724 =
  **0.4945** -> the sweep was **1.37x** more death-heavy than the running series: a retrospective sweep of
  fatal/community material, not a general data migration.

**Sweep clock: 07-22 -> 10-02 = 72 days** (9 d to 07-31 + 31 d Aug + 30 d Sep + 2 d Oct) against a visible
inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would now imply
72/16 x 11.40% = **51.3%** of cases and 72/16 x 18.97% = **85.4%** held-but-unprinted
[4.50 x 11.40 = 51.30; 4.50 x 18.97 = 85.37 ✓]. **An 85% held death stock is not credible** against 58
consecutive smooth, complete days and a largest daily event of only 1.27x the local mean. **Signal C therefore
contributes direction and metric ordering only (deaths ~1.66x more under-ascertained than cases in depth) and
no magnitude.** A small debit is retained for the lengthening clock (§4.1) — **partly offset** by the two
republication events of §1.1(v), which are hard in-repo evidence that retrospective-correction machinery is
running and has in fact become *more* frequent.

### 3.4 Signal D — within-register death recording (r_A), now measured **at the anchor**

Computed at **10-02** (recovered current for the first time): C = 8442, D = 4080, R = 2213.
- Resolved outcomes = 4080 + 2213 = **6293**; cases with no recorded outcome = 8442 − 6293 = **2149**;
  share = 2149/8442 = **25.456%** [8442 x 0.25456 = 2149.0 ✓].
- **Second consecutive weekly improvement, and the largest yet:** 27.72% (09-16) -> 26.73% (09-22) ->
  25.98% (09-26) -> **25.46% (10-02)**. The 09-26 reading (C 8067, D 3901, R 2070; resolved 5971;
  no-outcome 2096; 2096/8067 = **25.983%** [8067 x 0.25983 = 2096.0 ✓]) is itself newly computable because
  recovered now covers 09-23…09-26, so the fall is measured on two independent days, not one.

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last ~(mean
confirmation->outcome-recording lag) days. Cases confirmed in trailing windows to 10-02:

| trailing window (to 10-02) | cases confirmed | share of 8442 | excess over the observed 25.46% |
|---|---|---|---|
| 18 d (09-14 -> 10-02) | 8442 − 7345 = 1097 | **12.995%** | **12.46 pp** |
| 21 d (09-11 -> 10-02) | 8442 − 7113 = 1329 | **15.743%** | **9.71 pp** |
| 24 d (09-08 -> 10-02) | 8442 − 6843 = 1599 | **18.941%** | **6.52 pp** |
| 28 d (09-04 -> 10-02) | 8442 − 6522 = 1920 | **22.743%** | **2.71 pp** |
| 30 d (09-02 -> 10-02) | 8442 − 6342 = 2100 | **24.876%** | **0.58 pp** |
| 31 d (09-01 -> 10-02) | 8442 − 6250 = 2192 | **25.966%** | **−0.51 pp** (none) |

[8442 x 0.12995 = 1097.0 ✓; x 0.15743 = 1329.0 ✓; x 0.18941 = 1599.0 ✓; x 0.22743 = 1920.0 ✓;
x 0.24876 = 2100.0 ✓; x 0.25966 = 2192.1 ✓]

**Incidence-artefact correction, applied as in the last three runs.** The window at which the excess vanishes
moved 25 -> 27 -> 28 -> **~30.5 days**. Over a 4-week scale the artefact still bites: the trailing-28-day case
count fell 2107 (at 09-22) -> 1920 (at 10-02) because early-September incidence (~85/day) exceeded
late-September (~62/day), even though the *last* week ticked up. The artefact-free reading is the raw
no-outcome share, and it **improved for a second week**. Bracket taken as **0–9%** (narrowed from 0–10% on two
consecutive corroborated improvements) with a working centre of **~4.3%**.

Converting to missed deaths (at 10-02, D = 4080), with the share of the truly-lost who died set at 25/33/45%:

| unaccounted share | count (of 8442) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 1.5% | 127 | 25% | 32 | 4080/4112 = **0.992** [4112 x 0.99222 = 4079.9 ✓] |
| 4.3% | 363 | 33% | 120 | 4080/4200 = **0.971** [4200 x 0.97143 = 4080.0 ✓] |
| 9.0% | 760 | 45% | 342 | 4080/4422 = **0.923** [4422 x 0.92266 = 4080.0 ✓] |

*Cross-check that the register does not force a loss.* At `CFR_obs` = 0.508, expected eventual deaths among the
8442 confirmed by 10-02 = 8442 x 0.508 = **4288.5** (recorded 4080 = 95.1%) and expected eventual recoveries =
8442 x 0.492 = **4153.5** (recorded 2213 = **53.3%**, up from 50.7% last week); pending 208.5 deaths + 1940.5
recoveries = **2149** = exactly the observed no-outcome stock [208.5 + 1940.5 = 2149 ✓]. Deaths precede
recoveries, so the ordering is expected; the aggregate arithmetic is fully satisfiable with **no** lost
outcomes, so within-register loss must be inferred from quality signals rather than forced.

**Supporting quality signals, mixed this week — and the tension is stated rather than smoothed over:**
- *Favourable:* recovery booking reached **53.3%** of expected (50.7% last week); pooled resolved-outcome CFR
  fell again 0.6595 -> **0.6483**; the no-outcome **share** fell 0.52 pp in 6 days.
- *Adverse:* the no-outcome **stock** grew 2096 -> 2149 (**+53**), and total outcome booking 09-26 -> 10-02
  (6 d) = deaths 179 (29.83/day) + recoveries 143 (23.83/day) = **53.67/day**, against 09-20 -> 09-26 (6 d) =
  deaths 169 (28.17/day) + recoveries 168 (28.00/day) = **56.17/day** -> **−4.5%**, while confirmations rose
  **+10.4%**. The share fell only because the denominator grew faster than the stock.

> **r_A ("within-register death recording") bracket 0.923–0.992, adopted centre 0.960** (prior 0.957,
> bracket 0.915–0.990). The centre is placed at the same *relative* position between the mid and low table rows
> as last week — last week 0.957 sat (0.968 − 0.957)/(0.968 − 0.915) = **20.8%** of the way from mid to low, so
> this week 0.971 − 0.208 x (0.971 − 0.923) = 0.971 − 0.010 = **0.961**, rounded **down to 0.960** for the
> stock/booking-rate tension above. +0.003 on the prior, with the bracket narrowed on the top-side improvement
> and the bottom end lifted 0.915 -> 0.923.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **83 days**

`national_cumulative_suspected_deaths` stops at **2026-07-11, value 91**. Because the reported metric is
**confirmed** deaths only, probable Ebola deaths are structurally excluded from the numerator forever unless a
swab is obtained. The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then 64,
49, 54, 35, …), so despite its name it is a periodic count and admits two readings. Both recomputed from the
CSV this run:

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths, as a share of same-day confirmed
deaths, all 11 July dates: 41/452 = 0.090708; 63/473 = 0.133192; 67/492 = 0.136179; 110/506 = 0.217391;
23/521 = 0.044146; 70/580 = 0.120690; 92/600 = 0.153333; 60/625 = 0.096000; 81/648 = 0.125000;
91/672 = 0.135417; 91/702 = 0.129630. Sum = **1.381686**; mean = 1.381686/11 = **0.125608**. If roughly half
that pool is truly Ebola and never confirmed, missed deaths ≈ 6.28% of confirmed -> r ≈ 1/1.0628 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum
= 41+63+67+110+23+70+92+60+81+91+91 = **789**; mean **71.727 per report**. New confirmed deaths 07-01…07-11 =
(702 − 438)/11 = 264/11 = **24.0/day**, so the flagged-death flow is **2.989x** the confirmed-death flow. If
only 8–15% of that flow is true Ebola never confirmed: 0.08 x 71.727 = 5.74/day and 0.15 x 71.727 = 10.76/day
missed -> r ≈ 24/29.74 = **0.807** down to 24/34.76 = **0.690**.

The two readings straddle **0.690–0.941**; arithmetic midpoint (0.690 + 0.941)/2 = **0.8155**. Two changes,
both mildly adverse this week:
- The extrapolation stretch from the July calibration **widened** again as the death flow re-accelerated:
  29.833/24.0 = **1.243x** (1.172x last week, 1.396x the week before, 1.797x and 1.600x earlier). Still the
  second-best applicability since the channel went dark, but moving the wrong way.
- The channel is 6 days darker still (**83 days**).

> **r_B adopted centre 0.811** (prior 0.812), a one-step retreat from the midpoint 0.8155. Calibration by
> interpolation on the stretch: stretch 1.396 -> r_B 0.808 (two weeks ago); stretch 1.172 -> 0.812 (last week);
> stretch **1.243 -> 0.811**. It remains the **widest single input** to the deaths interval (0.690–0.941, a
> span of 0.251).

### 3.6 Signal F — capacity / isolation: fully corroborated for the first time, and mildly **favourable**

`national_suspected_cases_in_isolation` is now mirror-corroborated through 10-02, including the three dates
excluded last week (09-23 **893**, 09-24 **848**, 09-25 **828** — not 453/446/474; §1.1(ii)).

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 09-26 | 773 | 395 | **1.957** | 395 x 1.957 = 773.0 ✓ |
| 09-27 | 817 | 383 | **2.133** | 383 x 2.133 = 816.9 ✓ |
| 09-28 | 759 | 398 | **1.907** | 398 x 1.907 = 759.0 ✓ |
| 09-29 | 851 | 404 | **2.106** | 404 x 2.106 = 850.8 ✓ |
| 09-30 | 842 | 410 | **2.054** | 410 x 2.054 = 842.1 ✓ |
| 10-01 | 869 | 430 | **2.021** | 430 x 2.021 = 869.0 ✓ |
| **10-02 (anchor)** | **846** | **453** | **1.868** | 453 x 1.868 = 846.2 ✓ |

Three-point mean at 10-02 = (2.054 + 2.021 + 1.868)/3 = 5.943/3 = **1.981**, against last week's **1.988** ->
**−0.4%, flat**. Seven-day stock means: 09-26…10-02 = (773+817+759+851+842+869+846)/7 = 5757/7 = **822.43**,
against 09-19…09-25 = (886+821+839+885+893+848+828)/7 = 6000/7 = **857.14** -> **−4.05%**.

**Reading — favourable, and for the first time unambiguous.** The absolute suspect stock fell **4.1%** while
confirmations rose **10.4%**: more suspects are being converted per unit of standing stock, i.e. genuine
throughput improvement, not a denominator artefact (last week's weakness). The "confirmation bottleneck"
hypothesis — suspects piling up unswabbed, some dying before a swab, producing **permanent** death loss — is
now **unsupported for a second consecutive week, on fully corroborated data**. The bottleneck debit is reduced
to a token (§4.1), and the throughput improvement is carried as the main *upward* argument on the
case/death ascertainment ratio (§4.2).

**The investigation-queue channel is dark for 59 days** (13393 at 08-04). Computing it against the anchor gives
13393/8442 = 1.586, an **artefact** of a frozen numerator over a growing denominator, which I do not treat as
evidence. Last measured queue growth: 12010 (07-25) -> 14673 (08-05) = +2663/11 d = **+242.1/day**;
extrapolated 59 days from 08-04 gives 13393 + 59 x 242.1 = 13393 + 14284 = **27677** (used only for the
feasibility check in §4.4, flagged as extrapolation, not observation) [59 x 242.1 = 14283.9 ✓].

### 3.7 Signal G — reporting-system state, net

**Positives, and this is the strongest week of the series on the metrics estimated:** the mirror reaches
**2026-10-02 on four indicators simultaneously** (cases, deaths, recovered, isolation), so the anchor *and*
every auxiliary diagnostic are computed at the same date for the first time; the **09-16 deaths value was
restored**, extending the unbroken both-metrics run to **58 consecutive days (08-06 -> 10-02)**; the
09-23…09-25 recovered/isolation defects were **resolved by the mirror in favour of last week's exclusion**;
a **second republication event in 10 days** shows active retrospective correction; the 6-day increment window
is the smoothest yet (largest day 1.22x / 1.27x the mean, no dump).

**Negatives:** the **direct-parse fallback has degraded onto the primary metrics** — five consecutive days of
grossly corrupt cases *and* deaths (09-27…10-01), the first such conflicts in the series, plus an **empty
`values` object** in the 10-01 `insp_fallback`; suspected deaths dark **83 days**; suspected cases / queue dark
**59 days**; the sweep clock at **72 days**.

Net: a clearly better week on observability, with a newly fragile backstop. This licenses a small upward median
move on deaths and a slight narrowing of both intervals.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|CFR|case.fatality` (case-insensitive) returns **0 matches in 0 files**. The task lists community-death
share and unsafe burials, contact-follow-up gaps, suspected cases never tested, and care-seeking/access
barriers (distrust, mild presentation, abscondments, insecurity/access gaps) among the signals to triangulate.
For DRC **this repository contains no measurement of any of them.** They are handled by **widening intervals**,
and because they all point the same way (more loss), the deaths distribution keeps a **longer low tail than
high tail**. **Lab turnaround remains the single most-missed field** — though §3.6 is now informative about it
indirectly, since a falling suspect stock against rising confirmations is what improving turnaround looks like
in aggregate. *Suspected cases never tested* is partially addressable only through the 59-day-stale queue
figure, which I use for feasibility only. *Contact-follow-up completeness* exists in the repo for **Uganda**
only (`contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831 = 98.8%) and is **not**
transferred to DRC — different country, different response, and it is used nowhere in the numbers below.

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| channel / signal | in-repo basis | implied factor or push |
|---|---|---|
| **A: deaths of confirmed cases never recorded** | stationary no-outcome-share test **at the anchor**, bracket 0–9% of cases (incidence-artefact corrected), working centre 4.3%, x 25–45% dying (§3.4) | r_A ≈ 0.923–0.992, centre **0.960** |
| **B: deaths of people never confirmed as cases** | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch widened to **1.243x** | r_B ≈ 0.690–0.941, centre **0.811** |
| mirror reaches **10-02 on four indicators**; every diagnostic computable at the anchor; 6-day window the smoothest yet (§1.1(iii), §3.0) | observability best of the series | **+0.003** |
| **09-16 deaths value RESTORED**; 58-day unbroken both-metrics run; 09-23…09-25 auxiliary defects resolved in favour of last week's exclusion (§1.1(i), §1.1(ii)) | last week's mutability and parse worries **reversed** | **+0.003** |
| no-outcome share fell again 25.98% -> **25.46%**; recovery booking 50.7% -> **53.3%** of expected; pooled resolved-outcome 0.6595 -> **0.6483** (§3.4) | outcome recording improving on three independent reads | **+0.004** |
| but no-outcome **stock** grew +53 and total outcome booking fell **−4.5%** against confirmations **+10.4%** (§3.4) | the improvement is partly a denominator effect | **−0.002** |
| deaths re-accelerated **+16.3%** vs cases **+8.2%**; 7-point incremental CFR **+5.5%** (§3.1) | deaths are being captured at least as well as cases, if anything better | **+0.002** |
| cohort CFR stable at L=6 (0.50449 -> **0.50542**) and the L-spread **narrowed** (0.00411 -> 0.00361 per day of L) — last week's lag-lengthening did **not** continue (§3.2) | booking lag stable; most of last week's −0.003 debit given back | **−0.001** |
| suspected-death indicator dark **83 days** (was 77) and the stretch widened to 1.243x (§3.5) | weaker death channel, un-narrowable | **−0.003** |
| harmonisation sweeps: **72 days** since 07-22 (was 66); linear model implies an incredible 85.4% held death stock, so demoted to direction only (§3.3) | direction and metric ordering only | **−0.004** |
| **two republication events in 10 days** (09-26 N°131; 10-05 N°140 -> N°141); correction cadence has *increased* (§1.1(v)) | more of the gap is backfill, less is permanent | **+0.003** |
| **new adverse:** direct-parse fallback corrupts **cases and deaths** on 5 consecutive days (09-27…10-01) — first ever conflicts on the estimated metrics; `insp_fallback` 10-01 `values` empty (§1.1(iv)) | no usable backstop if the mirror stalls | **−0.003** |
| isolation stock **−4.1%** with a flat per-case ratio while confirmations rose 10.4%; bottleneck unsupported for a 2nd week on corroborated data (§3.6) | token debit only, for the still-dark queue | **−0.001** |
| community-death share, unsafe burials, insecurity/M23, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**Arithmetic.** Naive independent product of the two measurable channels:
0.960 x 0.811 = **0.778560** [0.96 x 0.8 = 0.768000; 0.96 x 0.011 = 0.010560; sum = 0.778560 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). Prior runs credited that overlap at +0.042 to +0.050, scaled to channel A's loss; channel
A's loss centre fell from 4.3% to **4.0%** (1 − 0.960), so the overlap credit is scaled down proportionally:
0.042 x (4.0/4.3) = 0.0391 -> **+0.040**.
0.778560 + 0.040 = **0.818560**.
Net the directional items:
+0.003 + 0.003 + 0.004 − 0.002 + 0.002 − 0.001 − 0.003 − 0.004 + 0.003 − 0.003 − 0.001 = **+0.001**
[running: 0.003; +0.003 = 0.006; +0.004 = 0.010; −0.002 = 0.008; +0.002 = 0.010; −0.001 = 0.009;
−0.003 = 0.006; −0.004 = 0.002; +0.003 = 0.005; −0.003 = 0.002; −0.001 = 0.001 ✓].
0.818560 + 0.001 = **0.819560 ≈ 0.820**.

> **DRC deaths: reporting rate r_d median 0.820; 90% [0.655, 0.942].** Factor median **1.22**, 90%
> [1.06, 1.53]. (Prior 0.815 / 1.23, 90% [0.645, 0.938].) **+0.005** on the median: r_A +0.003, r_B −0.001,
> overlap credit −0.002, and the net directional term turned from −0.004 to **+0.001** because three of last
> week's adverse readings reversed outright (the 09-16 withdrawal, the isolation-value ambiguity, the
> lag-lengthening) while one genuinely new adverse reading appeared (the parser degradation on the primary
> metrics).
> Interval widths narrowed slightly: 90% width 0.293 -> **0.287**, low tail 0.170 -> **0.165**, high tail
> 0.123 -> **0.122**. The **low tail stays much longer than the high tail** for the unmeasurable channels of
> §3.8; the narrowing is licensed by two consecutive corroborated weeks of improving outcome recording and by
> full mirror corroboration at the anchor, and is deliberately small because §3.8 is unchanged.

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  =>  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.508** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18 recoveries,
  all outcomes resolved, 3525 persons tested). Same virus, same outbreak, near-complete ascertainment, treated
  cohort — but n = 20 and 75% imported/screen-detected. Used **only as a floor**, never as an estimate.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.508**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d — how much better cases are ascertained
relative to deaths. Arguments this week are **genuinely two-sided**, unlike last week:
- *Down on the ratio (cases worse relative to deaths):* the weekly-increment CFR family rose **+5.5%**
  (7-point means 0.47762 -> 0.50409), and it did so *while the growth regime switched from deceleration into
  acceleration*, which biases that estimator **down** — so the underlying move is larger than measured.
  Deaths re-accelerated **+16.3%** against cases **+8.2%**. A rising apparent CFR is the textbook signature of
  a **narrowing** net.
- *Up on the ratio (cases better relative to deaths):* **the isolation signal is now a real throughput
  argument, not a denominator artefact** — the suspect stock fell **4.1%** while confirmations rose **10.4%**,
  i.e. roughly 15% more conversion per unit of standing stock, and the data are fully mirror-corroborated for
  the first time (§3.6). Also the **14-day smoothed CFR fell −1.7%** (0.49634 -> 0.48792), and the **L=6 cohort
  CFR was essentially flat** (+0.0009) — the single most stable and growth-invariant estimator says the
  confirmed-case CFR did **not** rise, which directly contradicts the "narrowing net" reading.
- *Neutral:* the crude CFR drift turned marginally negative (−0.0000467/day vs +0.0000976/day last week); the
  flow resolved-outcome CFR was flat (0.536–0.559 vs 0.536–0.540).

**Judgement.** The three estimators that disagree are not of equal quality. The weekly-increment family is the
one most contaminated by the regime switch; the cohort estimator is growth-invariant under a pure lag model and
is this week the tightest it has ever been (six cohorts within 0.00125); and the isolation throughput
improvement is a *direct* observation of case-finding effort, newly corroborated. I therefore take a **small
step up**, the first upward move on this ratio since it was withdrawn two weeks ago, and deliberately smaller
than the +0.7% nudge that had to be withdrawn then: ratio 0.727 -> **0.730 (+0.4%)**.

p_true = 0.508 x 0.730 = **0.37084**
[0.5 x 0.730 = 0.365000; 0.008 x 0.730 = 0.005840; sum = 0.370840 ✓].

r_c = r_d x p_true / CFR_obs = 0.820 x 0.37084 / 0.508:
0.820 x 0.37084 = **0.3040888** [0.8 x 0.37084 = 0.2966720; 0.02 x 0.37084 = 0.0074168; sum = 0.3040888 ✓];
0.3040888 / 0.508 = **0.598600** [0.508 x 0.5986 = 0.3040888 ✓]. Equivalently r_c = r_d x ratio =
0.820 x 0.730 = 0.598600 ✓. Adopted **r_c = 0.599**.

Sensitivity to `p_true`, holding r_d = 0.820 and CFR_obs = 0.508:

| p_true | r_c = 0.820·p_true/0.508 | factor |
|---|---|---|
| 0.30 | 0.24600/0.508 = **0.484** | 2.07 |
| 0.35 | 0.28700/0.508 = **0.565** | 1.77 |
| **0.37084** | **0.599** | **1.67** |
| 0.45 | 0.36900/0.508 = **0.726** | 1.38 |
| 0.508 | **0.820** | 1.22 |

[0.508 x 0.48425 = 0.246000 ✓; 0.508 x 0.56496 = 0.287000 ✓; 0.508 x 0.72638 = 0.369000 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.820 and p_true = 0.37084 (numerator 0.3040888):
CFR_obs = 0.478 -> r_c = **0.636** (factor 1.57); CFR_obs = 0.538 -> r_c = **0.565** (factor 1.77).
[0.478 x 0.63617 = 0.304089 ✓; 0.538 x 0.56523 = 0.304094 ✓]

Adopted median **r_c = 0.599** — a care/access multiplier of 0.37084/0.100 = **3.71x** over the Uganda
benchmark CFR (was 3.69x), and 0.37084/0.508 = **0.730** of DRC's own confirmed-case CFR. Both sit strictly
inside the bracket set by the two in-repo anchors. **Note the mechanism:** r_c rises +0.007 as the product of
r_d +0.005 and ratio +0.4%, which this week reinforce rather than cancel.

> **DRC cases: reporting rate r_c median 0.599; 90% [0.403, 0.795].** Factor median **1.67**, 90%
> [1.26, 2.48]. (Prior 0.592 / 1.69, 90% [0.390, 0.794].) 90% width 0.404 -> **0.392**, kept symmetric: the
> `CFR_obs` range narrowed from ±0.038 to ±0.030 (§3.2) because the two flow families now bracket the adopted
> level from opposite sides instead of both sitting below it, and the cohort estimator is the tightest it has
> been. The narrowing is small because the dominant uncertainty — `p_true`, interpolated between two
> bracketing in-repo anchors — is untouched by anything that happened this week.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures. A
death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof** is
the 07-22 sweep, which recovered material **1.66x deeper in deaths than in cases** proportionally (18.97% vs
11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945 (**1.37x**
more death-heavy). The system retrospectively recovers missed deaths; it does not retrospectively recover
missed mild cases. A second, weaker in-repo pointer in the same direction: both republication events of
§1.1(v) and the restoration of the 09-16 deaths value are *corrections to the death/case ledger*, never to a
mild-case register, because no such register exists in the source. Hence r_d > r_c by a wide margin throughout.

This week: **r_d − r_c = 0.820 − 0.599 = 0.221** (was 0.223), i.e. the metric gap narrowed marginally, and
r_d/r_c = 0.820/0.599 = **1.3689**; the identity requires CFR_obs/p_true = 0.508/0.37084 = **1.3699**
[0.37084 x 1.3699 = 0.50800 ✓] — agreement to 3 dp, the 0.001 residual being the rounding of r_c from 0.5986
to 0.599. ✓

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m x M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 8442, D_rep = 4080.

- **At the medians:** C_true = 8442/0.599 = **14094** [0.599 x 14094 = 8442.31 ✓]; M_c = 14094 − 8442 =
  **5652**. D_true = 4080/0.820 = **4976** [0.820 x 4976 = 4080.3 ✓], missed deaths = 896. With r_A = 0.960,
  U = 4080(1/0.960 − 1) = 4080 x 0.0416667 = **170** [4080/0.96 = 4250; 4250 − 4080 = 170 ✓], leaving
  896 − 170 = 726 deaths among 5652 missed cases -> **p_m = 726/5652 = 0.1285** [5652 x 0.1285 = 726.3 ✓]. A
  ~12.9% fatality among a never-detected stratum (mostly mild survivors plus a minority of unswabbed community
  deaths) is coherent and sits above the Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128.
- **At the pessimistic tail** (r_c 0.403, r_d 0.655): C_true = 8442/0.403 = **20948**
  [0.403 x 20948 = 8442.0 ✓], M_c = **12506**; D_true = 4080/0.655 = **6229** [0.655 x 6229 = 4080.0 ✓],
  missed deaths 2149; with r_A = 0.923, U = 4080/0.923 − 4080 = 4420.4 − 4080 = **340**, leaving
  1809/12506 -> p_m = **0.1446** [12506 x 0.1446 = 1808.4 ✓]. Still coherent.
- **At the optimistic tail** (r_c 0.795, r_d 0.942): C_true = 8442/0.795 = **10619**
  [0.795 x 10619 = 8442.1 ✓], M_c = **2177**; D_true = 4080/0.942 = **4331** [0.942 x 4331 = 4079.8 ✓],
  missed deaths 251; with r_A = 0.992, U = 4080/0.992 − 4080 = 4112.9 − 4080 = **33**, leaving
  218/2177 -> p_m = **0.1001** [2177 x 0.1001 = 217.9 ✓] — sitting exactly on the Uganda benchmark 0.100, i.e.
  the optimistic tail is right at the boundary of what the in-repo benchmark permits. **This is why hi90 is not
  pushed higher**, and it is the same binding constraint as in the last three runs.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 4976/14094 = **0.35306**
  [14094 x 0.35306 = 4976.0 ✓]; multiplied by the censoring ratio CFR_obs/crude = 0.508/0.48330 = **1.05111**
  [0.48330 x 1.05111 = 0.50800 ✓] gives 0.35306 x 1.05111 = **0.37110**
  [0.35306 x 1.05 = 0.370713; 0.35306 x 0.00111 = 0.000392; sum = 0.371105] ≈ the adopted p_true **0.37084** ✓
  (agreement to 3 dp). The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 5652 missed cases against the last
  *published* queue of 13393 (08-04) = **42.2%** [13393 x 0.422 = 5651.8 ✓]; against the extrapolated queue at
  the anchor (27677, §3.6) = **20.4%** [27677 x 0.2042 = 5651.6 ✓]. At the 5th percentile (r_c 0.403):
  12506/27677 = **45.2%** [27677 x 0.452 = 12510 ✓]; at the 95th (r_c 0.795): 2177/27677 = **7.9%**
  [27677 x 0.0787 = 2178 ✓]. Roughly a fifth of a pool under active investigation being genuine unconfirmed
  Ebola is plausible; nearly half is a stretch — which is why lo90 sits at 0.403 and not lower. The largest
  group of missed cases (mild infections that never generate an alert) never enters the pool at all, which is
  what makes the median feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone transforms
(`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its 90%
bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364 (15/85),
0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

- **Deaths:** m = 0.820; lower tail 0.165 -> σ_L = 0.165/1.6449 = **0.100310** [1.6449 x 0.100310 = 0.165000 ✓];
  upper tail 0.122 -> σ_U = 0.122/1.6449 = **0.074168** [1.6449 x 0.074168 = 0.122000 ✓].
  Lower offsets: 1.2816σ_L = 0.128557 -> **0.691**; 1.0364σ_L = 0.103961 -> **0.716**;
  0.8416σ_L = 0.084421 -> **0.736**; 0.6745σ_L = 0.067659 -> **0.752**; 0.5244σ_L = 0.052603 -> **0.767**;
  0.3853σ_L = 0.038649 -> **0.781**; 0.2533σ_L = 0.025409 -> **0.795**; 0.1257σ_L = 0.012609 -> **0.807**.
  Upper offsets: 0.1257σ_U = 0.009323 -> **0.829**; 0.2533σ_U = 0.018787 -> **0.839**;
  0.3853σ_U = 0.028577 -> **0.849**; 0.5244σ_U = 0.038894 -> **0.859**; 0.6745σ_U = 0.050026 -> **0.870**;
  0.8416σ_U = 0.062420 -> **0.882**; 1.0364σ_U = 0.076868 -> **0.897**; 1.2816σ_U = 0.095054 -> **0.915**.
- **Cases:** m = 0.599, symmetric with tail 0.196 -> σ = 0.196/1.6449 = **0.119157**
  [1.6449 x 0.119157 = 0.196001 ✓]. Offsets: 1.2816σ = 0.152712; 1.0364σ = 0.123494; 0.8416σ = 0.100283;
  0.6745σ = 0.080371; 0.5244σ = 0.062486; 0.3853σ = 0.045911; 0.2533σ = 0.030183; 0.1257σ = 0.014978
  -> lo/hi pairs 0.446/0.752, 0.476/0.722, 0.499/0.699, 0.519/0.679, 0.537/0.661, 0.553/0.645, 0.569/0.629,
  0.584/0.614.
  The case row is kept **symmetric** (as in the prior runs) because the dominant uncertainty — `p_true` between
  two bracketing in-repo anchors — is roughly symmetric in r_c space; the unmeasured downward channels of §3.8
  set the *width*, and the low tail is separately capped by the queue-feasibility check (§4.4).

Factor values, each computed by hand as 1/r (deaths, ascending): 1/0.942 = 1.0616 -> 1.06; 1/0.915 = 1.0929 ->
1.09; 1/0.897 = 1.1148 -> 1.11; 1/0.882 = 1.1338 -> 1.13; 1/0.870 = 1.1494 -> 1.15; 1/0.859 = 1.1641 -> 1.16;
1/0.849 = 1.1779 -> 1.18; 1/0.839 = 1.1919 -> 1.19; 1/0.829 = 1.2063 -> 1.21; 1/0.820 = 1.2195 -> 1.22;
1/0.807 = 1.2392 -> 1.24; 1/0.795 = 1.2579 -> 1.26; 1/0.781 = 1.2804 -> 1.28; 1/0.767 = 1.3038 -> 1.30;
1/0.752 = 1.3298 -> 1.33; 1/0.736 = 1.3587 -> 1.36; 1/0.716 = 1.3967 -> 1.40; 1/0.691 = 1.4472 -> 1.45;
1/0.655 = 1.5267 -> 1.53.
(cases, ascending): 1/0.795 = 1.2579 -> 1.26; 1/0.752 = 1.3298 -> 1.33; 1/0.722 = 1.3850 -> 1.39;
1/0.699 = 1.4306 -> 1.43; 1/0.679 = 1.4728 -> 1.47; 1/0.661 = 1.5129 -> 1.51; 1/0.645 = 1.5504 -> 1.55;
1/0.629 = 1.5898 -> 1.59; 1/0.614 = 1.6287 -> 1.63; 1/0.599 = 1.6694 -> 1.67; 1/0.584 = 1.7123 -> 1.71;
1/0.569 = 1.7575 -> 1.76; 1/0.553 = 1.8083 -> 1.81; 1/0.537 = 1.8622 -> 1.86; 1/0.519 = 1.9268 -> 1.93;
1/0.499 = 2.0040 -> 2.00; 1/0.476 = 2.1008 -> 2.10; 1/0.446 = 2.2422 -> 2.24; 1/0.403 = 2.4814 -> 2.48.
[Reciprocals verified by back-multiplication, e.g. 0.820 x 1.2195 = 0.99999; 0.599 x 1.6694 = 0.99997;
0.655 x 1.5267 = 0.99999; 0.403 x 2.4814 = 1.00000; 0.942 x 1.0616 = 1.00003; 0.795 x 1.2579 = 1.00003.]

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 8442 / 0.599 = **~14,094** (90%: 8442/0.795 = **10,619** to 8442/0.403 = **20,948**)
- **Deaths:** 4080 / 0.820 = **~4,976** (90%: 4080/0.942 = **4,331** to 4080/0.655 = **6,229**)
- Implied crude (still right-censored) true CFR = 4976/14094 = **0.3531**; de-censored x 1.05111 = **0.3711**
  ≈ `p_true` **0.3708** ✓ (§4.4).

These are context figures for the reasoning file only; no count is written to the CSV.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians. The clearest instance this week runs the other way from last week: the lag-lengthening
  that was debited in the prior run did not recur (§3.2), so most of that debit is given back.
- **The 09-16 deaths "withdrawal" was a transient refresh artefact, not a de-publication.** It is back, with
  the same value (3605). Last week's adverse mutability finding is reversed, not merely downweighted.
- **The parser values 270/380/328/474/4 (cases) and 49/55/53/76/2 (deaths) on 09-27…10-01, and 70/56/43
  (recovered) and 453/446/474 (isolation) on 09-23…09-25, are parse defects, not data points.** All were
  resolved to the mirror by the combiner. They are used here only as evidence about pipeline quality.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted to
  direction-and-ordering, because its linear extrapolation (85.4% of the death stock held at 72 days) is not
  credible against 58 consecutive smooth rows.
- The re-acceleration in §3.1 is discussed **only** as evidence about *ascertainment* and about the direction
  of bias in CFR estimators. **Nothing here is a forecast of counts, of the epidemic regime, or of cross-border
  spillover.**
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-09-29 prior, and why — including the three stated tests

| quantity | prior (anchor 2026-09-26) | this run (anchor 2026-10-02) | dominant reason |
|---|---|---|---|
| Anchor | 09-26, 8067 / 3901 (sitrep N°135), 3 days old | **10-02, 8442 / 4080** (mirror), 4 days old | Series extended 6 days and three earlier rows repaired |
| Data-quality regime | 10 consecutive both-metrics days; 09-16 deaths **withdrawn**; parse defect on `isolation` retained; 1 republication in 60 d | **58 consecutive both-metrics days (08-06 -> 10-02)**; 09-16 deaths **restored**; 09-23…09-25 auxiliary defects **resolved to the mirror**; **2 republications in 10 d**; **but** the parser now corrupts **cases and deaths** on 5 consecutive days | Observability much improved; backstop newly fragile |
| **Prior test (a)** — "if the incremental CFR keeps rising, the net is narrowing and r_c should fall further relative to r_d" | posed | **Incremental CFR did keep rising (+5.5% on 7-point means)** — *but* the growth regime flipped to acceleration, which biases that estimator **down**, while the growth-invariant cohort estimator stayed flat and the 14-day smoothed **fell** | Test fires, but its premise is contaminated; outweighed by (c). Ratio moved **up** +0.4%, not down |
| **Prior test (b)** — "if the L=6 cohort CFR rebounds toward 0.512, the lag-lengthening reading is confirmed and the −0.003 r_d debit should be given back" | posed | **No rebound: L=6 went 0.50449 -> 0.50542, and the L-spread *narrowed* 0.00411 -> 0.00361 per day of L.** The lag is stable; the L-spread is largely mechanical | Debit reduced −0.003 -> **−0.001** (given back on the "no further lengthening" ground rather than the "rebound" ground) |
| **Prior test (c)** — "if `isolation` returns to ~850–900 when the mirror reaches 09-23…09-25, the low values were a parse artefact" | posed | **Resolved exactly as specified: mirror gives 893 / 848 / 828.** The 453/446/474 values were parse artefacts and the prior's exclusion was correct | Isolation series fully usable; bottleneck debit cut to a token −0.001 |
| DRC `CFR_obs` | 0.508, range ±0.038 | **0.508 unchanged**, range **±0.030** | Cohort estimator tightest ever (6 cohorts within 0.00125) and stable across weeks; the two flow families now bracket 0.508 from opposite sides |
| DRC r_A | 0.957, bracket 0.915–0.990 | **0.960**, bracket **0.923–0.992** | No-outcome share fell a 2nd week (25.98% -> 25.46%), now measured **at the anchor**; recovery booking 50.7% -> 53.3%; tempered because the no-outcome **stock** grew +53 |
| DRC r_B | 0.812 | **0.811** | July-calibration stretch widened 1.172x -> **1.243x** as the death flow re-accelerated; 6 more dark days (**83**) |
| DRC deaths r_d | 0.815 (1.23), 90% [0.645, 0.938] | **0.820 (1.22), 90% [0.655, 0.942]** | Base 0.960 x 0.811 + 0.040 = 0.818560; net directional **+0.001** (vs −0.004) as three prior adverse readings reversed outright and one new adverse reading (parser degradation) appeared |
| DRC `p_true` / ratio | 0.3693 / 0.727 | **0.37084 / 0.730** | First upward step on the ratio since it was withdrawn two weeks ago, taken on the corroborated isolation-throughput improvement and the flat cohort CFR, against the regime-contaminated incremental-CFR rise |
| DRC cases r_c | 0.592 (1.69), 90% [0.390, 0.794] | **0.599 (1.67), 90% [0.403, 0.795]** | Identity r_c = r_d·ratio: r_d **+0.005** and ratio **+0.4%** reinforce this week instead of cancelling |
| Metric gap | r_d − r_c = 0.223 | **0.221** (r_d/r_c = **1.369**) | Marginally narrowed |
| Intervals | cases 90% width 0.404; deaths 0.293 | **cases 0.392; deaths 0.287** | `CFR_obs` range ±0.038 -> ±0.030; two corroborated weeks of improving outcome recording; §3.8 unchanged, so the narrowing is small and the deaths low tail stays long |
| Dark-channel clocks | suspected deaths 77 d; queue 53 d; sweep 66 d | **83 d / 59 d / 72 d** | Six more days on each |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check + queue
feasibility + two-piece-normal quantiles) is **unchanged** from the ten prior runs, so the series remains
directly comparable. The L=6/7/8 lag-sensitivity scan introduced last week is retained and this week **falsified
its own initial reading**, which is the intended use of a diagnostic. No estimator was substituted or dropped.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo; interpolated
   between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.508). Everything in the
   case row scales with it: p_true = 0.30 -> factor 2.07; p_true = 0.45 -> factor 1.38. The implied 90% band on
   p_true from my paired tails is 0.508 x (0.403/0.655) = **0.313** to 0.508 x (0.795/0.942) = **0.429**
   [0.403/0.655 = 0.61527 ✓; 0.795/0.942 = 0.84395 ✓; 0.508 x 0.61527 = 0.31256; 0.508 x 0.84395 = 0.42873];
   its lower edge still sits above the Uganda benchmark's upper exact-CI bound (0.284), so the two in-repo
   anchors remain contiguous but not overlapping — the same mild tension flagged in prior runs.
2. **The smoothing scales disagree on the direction of the apparent CFR.** The 7-day-increment family rose
   +5.5%; the 14-day smoothed fell −1.7%; the L=6 cohort was flat (+0.0009). I resolved this in favour of the
   cohort estimator (growth-invariant, tightest) and held `CFR_obs` at 0.508. If the increment family is right,
   `CFR_obs` is nearer 0.513 and r_c would be ~0.593 rather than 0.599.
3. **The regime switch contaminates every flow estimator, in a newly-reversed direction.** De-lagged flow now
   reads 0.5673 *above* contemporaneous 0.5078; last week it read 0.3991 *below* 0.4866. The sign flip is
   exactly what acceleration predicts, but it means neither flow family can carry the level this week.
4. **r_A rests on an unobserved quantity, and its test is incidence-sensitive.** The stationary test needs the
   mean confirmation->outcome-recording lag, which the repo does not report; at 18 days it implies 13.0%
   unaccounted, at 24 days 6.5%, at ~30.5 days none — and the "none" threshold has moved 25 -> 27 -> 28 ->
   ~30.5 days across four runs largely because 4-week incidence fell. That single unknown spans r_A ≈
   0.923–0.992.
5. **The no-outcome share and the no-outcome stock point opposite ways.** Share 25.98% -> 25.46% (better);
   stock 2096 -> 2149, +53 (worse), with total outcome booking −4.5% against confirmations +10.4%. I used the
   scale-free share and debited −0.002 for the stock. If the stock reading is the right one, r_A is nearer
   0.950 and r_d nearer 0.810.
6. **The direct-parse fallback is now unreliable for the primary metrics** (five consecutive corrupt
   cases/deaths pairs, 09-27…10-01; empty `insp_fallback` values on 10-01). The anchor is sound because the
   mirror is complete, but there is currently **no working backstop**. This is a new, un-quantifiable
   fragility.
7. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**59 days**); suspected deaths stop at 07-11 (**83 days**). The queue figure used in §4.4's feasibility
   check (27677) is an **extrapolation** at +242.1/day, not an observation.
8. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r ≈ 0.941;
   flow reading -> 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and has not
   been published for 83 days; its calibration stretch widened this week to 1.243x.
9. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
   insecure/M23-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
   vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not by
   shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.165) is
   longer than its high tail (0.122).
10. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94.
11. **The Uganda benchmark is coarse and 70 days stale** (as-of 2026-07-28; 07-28 -> 10-06 = 3 + 31 + 30 + 6 =
    70 days). With n = 20 it gives only a floor for `p_true`, and it is derived from a treated,
    75%-imported/screen-detected cohort, so it understates community lethality by an unknown amount.
12. **Stated tests for next week.** (a) If the L=6 cohort CFR stays near 0.505 through another week of
    acceleration, the growth-invariance assumption is validated and `CFR_obs` can be narrowed further; if it
    climbs past 0.512, the net is genuinely narrowing and the ratio step taken this week should be reversed.
    (b) If the isolation stock keeps falling while confirmations rise, the throughput improvement is real and
    the ratio should step up again; if the stock rebounds above ~900, this week's +0.4% should be withdrawn.
    (c) If the mirror stalls while the parser remains corrupt, the anchor will have to come from a degraded
    channel and both intervals should widen materially; if the parser recovers, the −0.003 debit is given back.
    (d) If the no-outcome **stock** keeps growing while the share falls, the share-based r_A reading should be
    discounted toward the stock reading.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.403, max 0.942); `underreporting_rate` ∈ [0,1)
  (min 0.058, max 0.597); `underreporting_factor` ≥ 1 (min 1.06, max 2.48). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at the
  median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 = 1 −
  `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r -> 1−r: 0.795->0.205, 0.752->0.248, 0.722->0.278, 0.699->0.301, 0.679->0.321,
    0.661->0.339, 0.645->0.355, 0.629->0.371, 0.614->0.386, **0.599->0.401**, 0.584->0.416, 0.569->0.431,
    0.553->0.447, 0.537->0.463, 0.519->0.481, 0.499->0.501, 0.476->0.524, 0.446->0.554, 0.403->0.597 ✓
    r -> 1/r (2 dp): 1.26, 1.33, 1.39, 1.43, 1.47, 1.51, 1.55, 1.59, 1.63, **1.67**, 1.71, 1.76, 1.81, 1.86,
    1.93, 2.00, 2.10, 2.24, 2.48 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r -> 1−r: 0.942->0.058, 0.915->0.085, 0.897->0.103, 0.882->0.118, 0.870->0.130,
    0.859->0.141, 0.849->0.151, 0.839->0.161, 0.829->0.171, **0.820->0.180**, 0.807->0.193, 0.795->0.205,
    0.781->0.219, 0.767->0.233, 0.752->0.248, 0.736->0.264, 0.716->0.284, 0.691->0.309, 0.655->0.345 ✓
    r -> 1/r (2 dp): 1.06, 1.09, 1.11, 1.13, 1.15, 1.16, 1.18, 1.19, 1.21, **1.22**, 1.24, 1.26, 1.28, 1.30,
    1.33, 1.36, 1.40, 1.45, 1.53 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66x deeper in deaths than
  cases and 1.37x more death-heavy internally; every correction event in the repo is a correction to the
  death/case ledger; missing cases are mild survivors outside every measured channel. r_d − r_c = 0.221.
  **Pass.**
- **Row count and header.** 6 data rows (1 country x 2 metrics x 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-10-02 on every row. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. No external or remembered outbreak number is used; the only CFR benchmark is derived in-repo
  and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-10-06.csv` and `reasoning/2026-10-06_underreporting.md`
  did not previously exist, so no `_v2` suffix was required, and no dated file was modified. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-protocol content was
  sought, used, restated or reconstructed. **Pass.**
