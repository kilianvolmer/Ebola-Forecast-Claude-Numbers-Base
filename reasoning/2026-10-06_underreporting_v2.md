# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-10-06 (pipeline runtime contract; no clock available)
**Information cutoff:** 2026-10-06T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true deaths
(by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including* reports
that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to the
late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters only as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-10-06.csv` (6 data rows = 1 country × 2 metrics × 3 quantities,
full 19-column quantile grid). No `_v2` suffix needed — `forecasts/underreporting/` previously held only
2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22 and 09-29.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-09-29.csv` + `reasoning/2026-09-29_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 states what changed and scores the
prior's three explicit stated tests, all three of which this week's data resolves.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-10-02** (134 dated rows; 6 new rows 09-27…10-02, plus **three repaired rows** and **one restored value**, §1.1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. **Mirror `latest_date` is now 2026-10-02 for cases (8442), deaths (4080), recovered (2213) and isolation (846)** — the first run in which all four reach the anchor date. `insp_fallback` = 2026-10-01, sitrep **N°141**, `values` empty, `grid_indicators_found` = cases + deaths only. Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `github_parser_conflicts` gains **nine** new entries: 09-17, 09-23, 09-24, 09-25 (auxiliary fields) and **09-27, 09-28, 09-29, 09-30, 10-01 on confirmed cases *and* confirmed deaths** (§1.1) |
| `data/processed/outdated_INSP_reports.csv` | **A fifth row appeared**: `moved_at` **2026-10-05T00:19Z**, `2026-10-01_INSP_report.pdf` (report_date 2026-10-01, number **140**) superseded by `2026-10-01_n141_INSP_report.pdf`. Second republication event in **9 days** (previous 2026-09-26). |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of 2026-07-28. Byte-identical to the last six weeks. Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's**, not DRC's, and is not transferred. |
| `data/processed/README_bdbv2026_mobility_data.md` | Checked and **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. It contains no case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-09-29_underreporting.md`, `forecasts/underreporting/2026-09-29.csv` | Prior (DRC r_c 0.592 / r_d 0.815), its `CFR_obs` = 0.508, `p_true` = 0.3693, ratio 0.727, r_A 0.957, r_B 0.812, its method, and its **three explicit stated tests** (§8 item 12 a/b/c) which this run scores (§7). |

### 1.1 Data-quality events this week — a repair week

**Six new dated rows (09-27 … 10-02), all carrying both estimated metrics, and the mirror now reaches the
anchor.** For the first time in the series, `national_cumulative_confirmed_cases`,
`..._confirmed_deaths`, `..._recovered_cases` and `national_suspected_cases_in_isolation` all have mirror
`latest_date` = **2026-10-02** = the anchor. Nothing at the anchor depends on the direct PDF parse.

**The 2026-09-16 deaths value was restored.** Last week the CSV row read `DRC,2026-09-16,7475,,1798,,,905,`
— deaths blank, after the mirror dropped the value on a refresh. It now reads **3605** again, bracketed
cleanly by 3577 (09-15) and 3639 (09-17). **Last week's "withdrawal" was a transient mirror-refresh artefact,
not a de-publication.** Consequence: the run of consecutive dated rows carrying **both** confirmed cases and
confirmed deaths is now **2026-08-06 … 2026-10-02 = 58 days unbroken** (26 Aug days + 30 Sep days + 2 Oct
days), with 2026-08-05 the last gap. Favourable; it also un-does last week's "published values are mutable"
debit, at least in its strong form.

**The 09-23 / 09-24 / 09-25 parse defect was repaired by the mirror — exactly as the prior predicted.**
Those three sitreps (N°132/133/134) reported `recovered` as 70 / 56 / 43 (quarantined last week as
impossible) and `isolation` as 453 / 446 / 474 (retained in the CSV last week, but **excluded** from my
capacity signal as unverified). The mirror has now reached those dates and `github_parser_conflicts` records
`recovered` **1966 / 2001 / 2033** and `isolation` **893 / 848 / 828**, `github_retained` on all six. Both of
last week's judgement calls — quarantine `recovered`, exclude the low `isolation` values — are **confirmed
correct**. The CSV rows now carry the repaired values.

**New and adverse: the direct PDF-grid parser now conflicts with the mirror on the *primary* metrics.** On
**09-27, 09-28, 09-29, 09-30 and 10-01** (sitreps N°136–139 and N°141) the parser returned
cases/deaths of 270/49, 380/55, 328/53, 474/76 and 4/2 against mirror values 8116/3924, 8171/3954,
8224/3982, 8300/4018 and 8376/4042. The parser values are not cumulative totals (they look like daily or
grid-cell fragments) and the mirror was retained on all five. Until this week the standing finding across ten
runs was "**cases and deaths have never once conflicted between the two channels**"; that is no longer true.
There is **no current-accuracy effect** (the mirror reaches the anchor and is the authoritative national
chain), but the redundancy that protected earlier anchors is gone for the new sitrep layout. Carried as a
small debit and as interval width, not as a median move.

**A second republication event in nine days.** `outdated_INSP_reports.csv` gained a row at
2026-10-05T00:19Z: the 2026-10-01 sitrep was re-issued from **N°140 to N°141** under a new URL, and the
combiner's `insp_fallback` points at the superseding `2026-10-01_n141_INSP_report.pdf`. Together with the
09-26 event (N°131) and the 09-23…09-25 repairs, this is three separate demonstrations in ten days that INSP
and the mirror **retrospectively correct the record**. For *this* task that argues a larger share of the
currently visible gap is recoverable backfill rather than permanent loss.

**Dark channels, darker still.**
- `national_cumulative_suspected_cases` / `..._under_investigation`: `latest_date` **2026-08-04**
  (270, 13393). 08-04 → 10-02 = 27 d (Aug 4–31) + 30 d (Sep) + 2 d = **59 days** stale (was 53).
- `national_cumulative_suspected_deaths`: last value **91 on 2026-07-11**. 07-11 → 07-31 = 20 d; + 31 d Aug
  = 51; + 30 d Sep = 81; + 2 d Oct = **83 days** stale (was 77). Tenth consecutive dark week.
- `recovered` and `isolation` are, for the first time since early September, **current to the anchor**, so
  every outcome-completeness and capacity diagnostic below is computed **at 2026-10-02**, not lagged.

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways:
the per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority
disputes. Two standing resolutions, re-checked and undisturbed: mirror retained on the large majority of
conflict dates (parser values there are obviously corrupt — 05-28 recovered `1000001`, 05-29 deaths `2026`,
06-10 cases `1`, the "7" recovered defect on 09-12/13/15/17, the 70/56/43 defect on 09-23/24/25, and now the
fragment values on 09-27…10-01), and `parser_preferred_override` on exactly two dates (2026-08-08 cases
4209→**4294**, deaths 1916→**1960**; 2026-08-25 deaths 2755→**2744**).

**At this week's anchor there is no conflict at all on the estimated metrics**: 2026-10-02 carries no entry
in `github_parser_conflicts`, and the mirror supplies 8442 / 4080 directly. National-MoH sitrep over
aggregator is the rule, and this week the two coincide at the anchor.

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.fatality` (case-insensitive) returns **0 matches across 0 files**, re-run this week with the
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
> `forecast_date`. Auxiliary indicators are current at the same date: `recovered` **2213**, `isolation`
> **846**. Monotone and smooth; no reconstruction and no quarantine needed for any of the four.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04;
suspected deaths at 2026-07-11.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-10-02):**
- Crude cumulative CFR = 4080 / 8442 = **0.483298**
  [8442 × 0.48 = 4052.16; 4080 − 4052.16 = 27.84; 27.84/8442 = 0.003298 → 0.483298 ✓]
  (Prior anchor 09-26: 3901/8067 = 0.483576, so crude slipped **−0.000278** in six days.)

**Increments since the prior anchor (09-26 → 10-02, 6 days):** cases **+375** (62.500/day), deaths **+179**
(29.833/day). Incremental CFR = 179/375 = **0.477333** [375 × 0.4773 = 178.99 ✓].
Prior window (09-18 → 09-26, 8 d) was 56.625 cases/day and 28.125 deaths/day, so **+10.4% on cases and
+6.1% on deaths** per day. **The nine-week deceleration has stopped.**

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

[Case increments 49+55+53+76+76+66 = **375** = 8442 − 8067 ✓. Death increments 23+30+28+36+24+38 = **179**
= 4080 − 3901 ✓. Largest single case day 76/62.500 = **1.216×** the window mean; largest death day
38/29.833 = **1.274×**. **No reconciliation dump in this window** — compare 07-22's 4.59× (§3.3); this is the
smoothest six-day block of the series.]

### 3.1 Signal A — incidence turned back up, and **deaths rose faster than cases**

Trailing 7-day increments (cases(T) − cases(T−7), deaths(T) − deaths(T−7)). The 09-23 death row, blank last
week because its T−7 partner (09-16) had been withdrawn, is now computable again:

| 7-day window ending | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|
| 09-23 | 7890 − 7475 = **415** | 3799 − 3605 = **194** | 194/415 = **0.46747** |
| 09-24 | 7946 − 7541 = **405** | 3833 − 3639 = **194** | 194/405 = **0.47901** |
| 09-25 | 7989 − 7614 = **375** | 3852 − 3676 = **176** | 176/375 = **0.46933** |
| 09-26 (prior anchor) | 8067 − 7672 = **395** | 3901 − 3699 = **202** | 202/395 = **0.51139** |
| 09-27 | 8116 − 7733 = **383** | 3924 − 3732 = **192** | 192/383 = **0.50131** |
| 09-28 | 8171 − 7773 = **398** | 3954 − 3759 = **195** | 195/398 = **0.48995** |
| 09-29 | 8224 − 7820 = **404** | 3982 − 3779 = **203** | 203/404 = **0.50248** |
| 09-30 | 8300 − 7890 = **410** | 4018 − 3799 = **219** | 219/410 = **0.53415** |
| 10-01 | 8376 − 7946 = **430** | 4042 − 3833 = **209** | 209/430 = **0.48605** |
| **10-02 (anchor)** | 8442 − 7989 = **453** | 4080 − 3852 = **228** | 228/453 = **0.50331** |

[Checks: 415 × 0.46747 = 194.0 ✓; 405 × 0.47901 = 194.0 ✓; 375 × 0.46933 = 176.0 ✓; 383 × 0.50131 = 192.0 ✓;
398 × 0.48995 = 195.0 ✓; 404 × 0.50248 = 203.0 ✓; 410 × 0.53415 = 219.0 ✓; 430 × 0.48605 = 209.0 ✓;
453 × 0.50331 = 228.0 ✓.]

Three-point means, anchor end vs a week earlier:
- **Cases:** (410 + 430 + 453)/3 = 1293/3 = **431.00/week = 61.57/day**, vs (415 + 405 + 375)/3 = 1195/3 =
  **398.33/week = 56.90/day** → **+8.2%** (431.00/398.33 = 1.0820) [398.33 × 1.0820 = 431.0 ✓].
- **Deaths:** (219 + 209 + 228)/3 = 656/3 = **218.67/week = 31.24/day**, vs (194 + 194 + 176)/3 = 564/3 =
  **188.00/week = 26.86/day** → **+16.3%** (218.67/188.00 = 1.16312) [188.00 × 1.1631 = 218.66 ✓].
- **Incremental CFR:** (0.53415 + 0.48605 + 0.50331)/3 = 1.52351/3 = **0.50784**, vs
  (0.46747 + 0.47901 + 0.46933)/3 = 1.41581/3 = **0.47194** → **+7.6%** (0.50784/0.47194 = 1.07607)
  [0.47194 × 1.0761 = 0.50784 ✓].

> The 7-day case count bottomed at **375** (09-25) and has risen every window since to **453** at the anchor
> — the highest since 09-20. The 7-day death count bottomed at **176** (09-25) and is **228** at the anchor —
> the highest since 09-17. **Both metrics turned up; deaths turned up roughly twice as fast as cases.**

**Direction-of-bias check (de-lagged flow, deaths in a 7-day window vs cases in the same-length window
shifted back 6 days), now under *re-acceleration*:**
- deaths 09-25…10-02 (**228**) vs cases 09-19…09-26 (8067 − 7672 = **395**) → 228/395 = **0.57722**
  [395 × 0.57722 = 228.0 ✓]
- deaths 09-24…10-01 (**209**) vs cases 09-18…09-25 (7989 − 7614 = **375**) → 209/375 = **0.55733**
  [375 × 0.55733 = 209.0 ✓]

Mean **0.56728**. **The bracket has flipped sides.** Under *decelerating* incidence the contemporaneous
estimator is biased up and the de-lagged flow estimator down (last week: 0.4866 vs 0.3991, de-lagged
*below*). Under *re-accelerating* incidence the signs reverse, and they have: contemporaneous **0.5078**,
de-lagged **0.5673**, de-lagged now *above*. Width **0.0595**, down from 0.088 last week and up from 0.014
three weeks ago. The flip is itself confirmation that the estimator family is behaving as the pure-lag model
predicts, which is mildly reassuring about the *level* estimate in §3.2.

### 3.2 Signal B — the de-lagged cohort CFR, and the **resolution of last week's lag puzzle**

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data:

| lag | cohorts used | values | mean |
|---|---|---|---|
| **L = 6** | T = 09-21…09-26 | 3924/7773 = 0.504824; 3954/7820 = 0.505627; 3982/7890 = 0.504690; 4018/7946 = 0.505664; 4042/7989 = 0.505945; 4080/8067 = 0.505764 | **0.505419** |
| L = 7 | T = 09-21…09-25 | 3954/7773 = 0.508684; 3982/7820 = 0.509207; 4018/7890 = 0.509252; 4042/7946 = 0.508684; 4080/7989 = 0.510702 | **0.509306** |
| L = 8 | T = 09-20…09-24 | 3954/7733 = 0.511315; 3982/7773 = 0.512286; 4018/7820 = 0.513811; 4042/7890 = 0.512294; 4080/7946 = 0.513466 | **0.512634** |

[L=6 sum: 0.504824+0.505627 = 1.010451; +0.504690 = 1.515141; +0.505664 = 2.020805; +0.505945 = 2.526750;
+0.505764 = 3.032514; /6 = 0.505419 ✓.
L=8 sum: 0.511315+0.512286 = 1.023601; +0.513811 = 1.537412; +0.512294 = 2.049706; +0.513466 = 2.563172;
/5 = 0.512634 ✓.
Spot checks: 7773 × 0.504824 = 3924.0 ✓; 8067 × 0.505764 = 4080.0 ✓; 7946 × 0.513466 = 4080.0 ✓.]

> **Week-over-week the whole L-scan barely moved:** L=6 0.50449 → **0.50542** (+0.0009); L=7 0.50826 →
> **0.50931** (+0.0011); L=8 0.51271 → **0.51263** (−0.0001). Last week I flagged the L=6→L=8 spread as
> possible evidence of a **~2-day lengthening of the confirmation→death booking lag** and took a −0.003
> debit on r_d. **That reading is now rejected.** If the lag had genuinely lengthened, this week's L=6 would
> have rebounded toward 0.512; it did not. Instead the spread is **arithmetically mechanical**: two extra
> days of death accrual at ~30 deaths/day over a ~7900-case denominator is 2 × 30 / 7900 = **0.0076**, against
> the observed L=6→L=8 spread of 0.51263 − 0.50542 = **0.00721**. The spread is the estimator's own
> right-censoring structure, not a change in the booking lag. The −0.003 debit is given back (§4.1 item 6).

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.483298**; the crude series 09-26…10-02 reads 0.483575, 0.483490, 0.483906, 0.484193,
  0.484096, 0.482569, **0.483298** — oscillating in a band of width **0.001624**, drift
  (0.483298 − 0.483575)/6 = **−0.0000462/day** (last week +0.0000976/day). Flat with a marginal *downward*
  tilt.
- 6-day incremental **0.477333**; contemporaneous 3-point 7-day flow **0.50784**; de-lagged flow **0.56728**.
- **14-day smoothed** 09-18 → 10-02: cases 8442 − 7614 = **828**, deaths 4080 − 3676 = **404**, ratio
  404/828 = **0.487923** [828 × 0.48792 = 403.99 ✓]. Preceding 14 days (09-04 → 09-18): cases
  7614 − 6522 = 1092, deaths 3676 − 3134 = 542, ratio **0.496337** [1092 × 0.49634 = 542.0 ✓]. The 14-day
  smoothed ratio **fell −1.7%**, and against last week's current window (0.49135) it fell **−0.7%**. This
  points the *opposite* way from §3.1's 3-point flow reading, which is why §4.2 does not act on either alone.
- Flow resolved-outcome CFR (now computable at the anchor): week ending 10-02, deaths 4080 − 3852 = 228,
  recoveries 2213 − 2033 = 180 → 228/408 = **0.558824** [408 × 0.55882 = 228.0 ✓]; week ending 10-01, deaths
  209, recoveries 2182 − 2001 = 181 → 209/390 = **0.535897** [390 × 0.53590 = 209.0 ✓]. Mean ≈ **0.547**,
  up from ~0.538 last week.
- Pooled resolved-outcome CFR at 10-02 (known biased **up**) = 4080/(4080 + 2213) = 4080/6293 = **0.648340**
  [6293 × 0.64834 = 4080.0 ✓], **continuing its monotone fall**: 0.6832 → 0.6722 → 0.6704 → 0.6672 →
  0.6595 → **0.6483**.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.509**, plausible range **[0.478, 0.542]**.
> Placed between the L=6 cohort (0.50542) and the L=7 cohort (0.50931), consistent with the prior run's rule
> (prior adopted 0.508 between its L=6 0.5045 and L=7 0.5083). The crude 0.4833, the 6-day incremental
> 0.4773 and the 14-day smoothed 0.4879 sit below as right-censored/low readings; the contemporaneous flow
> 0.5078 sits essentially on it; the de-lagged flow 0.5673 and the resolved-outcome readings (0.547 / 0.648)
> sit above as upward-biased bounds. **A +0.2% move only** — the cohort estimators are the most stable
> quantity in this run. The range narrows from ±7.5% to ±6.3% because the contemporaneous-vs-de-lagged
> bracket narrowed (0.088 → 0.0595) and the lag ambiguity resolved.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 72 days

The 2026-07-22 event, **re-derived from the CSV this run**. Baseline from the nine non-dump flanking days
07-18…07-21 and 07-23…07-27:
- cases: 77 + 79 + 50 + 63 + 68 + 102 + 125 + 62 + 98 = **724**; 724/9 = **80.44/day**
- deaths: 37 + 37 + 32 + 34 + 40 + 45 + 51 + 32 + 50 = **358**; 358/9 = **39.78/day**

Booked on 07-22: cases 2905 − 2536 = **369**; deaths 1269 − 1033 = **236**. Excess = 369 − 80 = **289 cases**,
236 − 40 = **196 deaths**. Recovered moved only 506 → 519 = **+13** that day.

Two readings of its depth, both showing deaths deeper than cases (**the durable content of this signal**):
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths →
  deaths **18.97/11.40 = 1.66×** as deep proportionally.
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR 358/724 =
  **0.4945** → the sweep was **1.37×** more death-heavy than the running series: a retrospective sweep of
  fatal/community material, not a general data migration.

**Sweep clock: 07-22 → 10-02 = 72 days** (9 d to 07-31 + 31 d Aug + 30 d Sep + 2 d) against a visible
inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would now imply
72/16 × 11.40% = **51.3%** of cases and 72/16 × 18.97% = **85.4%** held-but-unprinted
[4.5 × 11.40 = 51.30; 4.5 × 18.97 = 85.37 ✓]. **An 85% held death stock is flatly incredible** against 58
consecutive smooth, complete days and a largest daily event of only 1.27× the local mean. **Signal C
therefore contributes direction and metric ordering only (deaths ~1.66× more under-ascertained than cases in
depth) and no magnitude.** A small debit is retained for the lengthening clock (§4.1 item 8) — offset by the
three retrospective-correction events of §1.1.

### 3.4 Signal D — within-register death recording (r_A): the stationary no-outcome-share test

Computed **at the anchor** for the first time since early September: C = 8442, D = 4080, R = 2213.
- Resolved outcomes = 4080 + 2213 = **6293**; cases with no recorded outcome = 8442 − 6293 = **2149**;
  share = 2149/8442 = **25.456%** [8442 × 0.25456 = 2149.0 ✓].
- **Third consecutive weekly improvement, and the largest: 27.72% (09-16) → 26.73% (09-22) → 25.98% (09-26)
  → 25.46% (10-02).** [09-26 check: 8067 − 3901 − 2070 = 2096; 2096/8067 = 0.259824 ✓.] The −1.27 pp fall
  from last week's reading is not an artefact of which day is chosen: the same indicator falls at 09-26 too.

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 10-02:

| trailing window (to 10-02) | cases confirmed | share of 8442 | excess over the observed 25.46% |
|---|---|---|---|
| 18 d (09-14 → 10-02) | 8442 − 7345 = 1097 | **12.99%** | **12.47 pp** |
| 21 d (09-11 → 10-02) | 8442 − 7113 = 1329 | **15.74%** | **9.72 pp** |
| 24 d (09-08 → 10-02) | 8442 − 6843 = 1599 | **18.94%** | **6.52 pp** |
| 28 d (09-04 → 10-02) | 8442 − 6522 = 1920 | **22.74%** | **2.72 pp** |
| 30 d (09-02 → 10-02) | 8442 − 6342 = 2100 | **24.88%** | **0.58 pp** |
| 31 d (09-01 → 10-02) | 8442 − 6250 = 2192 | **25.96%** | **−0.50 pp** (none) |

[8442 × 0.1299 = 1096.6 ✓; × 0.1574 = 1328.8 ✓; × 0.1894 = 1598.9 ✓; × 0.2274 = 1919.7 ✓;
× 0.2488 = 2100.4 ✓; × 0.2596 = 2191.6 ✓]

**Incidence-artefact correction, applied as in the last three runs.** The window at which the excess vanishes
moved 25 → 27 → 28 → **~30.5 days**. This is driven by the *shape* of the incidence curve (early September
ran ~80–90 confirmations/day against ~62/day now, so a fixed stock reaches further back), not by
deteriorating recording. The artefact-free reading is the raw no-outcome share, and it **improved for the
third week running**. Supporting evidence that the stock itself is draining: the no-outcome stock rose from
2090 (09-22) to 2149 (10-02), **+2.8% in 10 days**, while cumulative cases rose 7820 → 8442, **+8.0%**.
I take the unaccounted bracket as **0–9.5%** with a working centre of **~4.3%** (both tightened slightly on
the improvement).

Converting to missed deaths (at 10-02, D = 4080), with the share of the truly-lost who died set at 25/33/45%:

| unaccounted share | count (of 8442) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 169 | 25% | 42 | 4080/4122 = **0.990** [4122 − 42 = 4080 ✓] |
| 4.3% | 363 | 33% | 120 | 4080/4200 = **0.971** [4200 × 0.97143 = 4080.0 ✓] |
| 9.5% | 802 | 45% | 361 | 4080/4441 = **0.919** [4441 × 0.91871 = 4080.0 ✓] |

*Cross-check that the register does not force a loss.* At `CFR_obs` = 0.509, expected eventual deaths among
the 8442 confirmed by 10-02 = 8442 × 0.509 = **4297** (recorded 4080 = 94.95%) and expected eventual
recoveries = 8442 × 0.491 = **4145** (recorded 2213 = 53.4%); pending 217 deaths + 1932 recoveries = **2149**
= exactly the observed no-outcome stock [(4297 − 4080) + (4145 − 2213) = 217 + 1932 = 2149 ✓]. Deaths precede
recoveries, so the ordering is expected; the point is that the aggregate arithmetic is **fully satisfiable
with no lost outcomes**, so within-register loss must be inferred from quality signals rather than forced.
This is also the formal guard the task asks for against reading *delay* as underreporting.

**Supporting quality signals, all favourable:**
- Total outcome booking 09-25 → 10-02 (7 d): deaths 228 (32.57/day) + recoveries 180 (25.71/day) = 408 =
  **58.29/day**, against 09-18 → 09-25 (7 d): deaths 176 (25.14/day) + recoveries 2033 − 1864 = 169
  (24.14/day) = 345 = **49.29/day** → **+18.3%** [49.29 × 1.1826 = 58.29 ✓], against a **+8.2%** rise in
  confirmations. The register is clearing work **faster than new work arrives**, for the second week running.
- Pooled resolved-outcome CFR fell again (0.6595 → **0.6483**), the sixth consecutive fall.

> **r_A ("within-register death recording") bracket 0.919–0.990, adopted centre 0.960** (prior 0.957,
> bracket 0.915–0.990). The centre moves up 0.003 on the third consecutive fall in the no-outcome share
> (−1.27 pp, the largest), the +18.3% outcome-booking acceleration, and the sixth fall in the pooled
> resolved-outcome CFR. Placement rule is the same as the prior run's: ~0.011 below the working point
> (0.971) and ~0.006 above the bracket mid-point ((0.919 + 0.990)/2 = 0.9545).

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **83 days**

`national_cumulative_suspected_deaths` stops at **2026-07-11, value 91**. Because the reported metric is
**confirmed** deaths only, probable Ebola deaths are structurally excluded from the numerator forever unless
a swab is obtained. The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then
64, 49, 54, 35, …), so despite its name it is a periodic count and admits two readings. Both re-computed
from the CSV this run:

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths, as a share of same-day confirmed
deaths, all 11 July dates: 41/452 = 0.090708; 63/473 = 0.133192; 67/492 = 0.136179; 110/506 = 0.217391;
23/521 = 0.044146; 70/580 = 0.120690; 92/600 = 0.153333; 60/625 = 0.096000; 81/648 = 0.125000;
91/672 = 0.135417; 91/702 = 0.129630. Sum = **1.381686**; mean = 1.381686/11 = **0.125608**. If roughly half
that pool is truly Ebola and never confirmed, missed deaths ≈ 6.28% of confirmed → r ≈ 1/1.0628 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum
= 41+63+67+110+23+70+92+60+81+91+91 = **789**; mean **71.727 per report**. New confirmed deaths 07-01…07-11
= (702 − 438)/11 = 264/11 = **24.0/day**, so the flagged-death flow was **2.989×** the confirmed-death flow.
If only 8–15% of that flow is true Ebola never confirmed: 0.08 × 71.727 = 5.738/day and
0.15 × 71.727 = 10.759/day missed → r ≈ 24/29.738 = **0.807** down to 24/34.759 = **0.690**.

The two readings straddle **0.690–0.941**; arithmetic midpoint (0.690 + 0.941)/2 = **0.8155**. Two changes,
both mildly adverse:
- The extrapolation stretch from the July calibration **widened back** to 29.833/24.0 = **1.243×**
  (1.172× last week; 1.396×, 1.797×, 1.600× before that), because the confirmed-death flow turned back up.
  Still the second-narrowest stretch since the channel went dark.
- The channel is 6 days darker still (**83 days**).

> **r_B adopted centre 0.811** (prior 0.812), a token step back from the midpoint 0.8155, reflecting the
> re-widened stretch and six more dark days against **no new information** in the channel itself. It remains
> the **widest single input** to the deaths interval (0.690–0.941, a span of 0.251), and the single largest
> reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: stock flat, ratio flat, **bottleneck reading retired**

`national_suspected_cases_in_isolation`, now mirror-verified through the anchor (the 09-23…09-25 values are
the repaired 893 / 848 / 828, not last week's unverified 453 / 446 / 474):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 08-20 | 737 | 648 | **1.137** | 648 × 1.137 = 736.8 ✓ |
| 09-16 | 905 | 533 | **1.698** | 533 × 1.698 = 905.0 ✓ |
| 09-22 | 885 | 416 | **2.127** | 416 × 2.127 = 884.8 ✓ |
| 09-25 | 828 | 375 | **2.208** | 375 × 2.208 = 828.0 ✓ |
| 09-30 | 842 | 410 | **2.054** | 410 × 2.054 = 842.1 ✓ |
| 10-01 | 869 | 430 | **2.021** | 430 × 2.021 = 869.0 ✓ |
| **10-02 (anchor)** | **846** | **453** | **1.868** | 453 × 1.868 = 846.2 ✓ |

Three-point mean at the anchor = (2.054 + 2.021 + 1.868)/3 = 5.943/3 = **1.981**, against last week's
**1.988** → **−0.4%, flat**. Absolute stock, same three days = (842 + 869 + 846)/3 = 2557/3 = **852.33**,
against last week's 870.0 → **−2.0%**.

**Reading — the confirmation-bottleneck hypothesis is now retired.** Three weeks ago the stock rose 11.1% in
absolute terms while confirmations fell — the classic bottleneck signature (suspects piling up unswabbed,
some of whom die before a swab = **permanent** death loss). Two weeks ago it fell 5.4%. This week it is flat
(−2.0%) **while confirmations rose 8.2%**, and the per-case ratio stopped climbing. A flat suspect stock
absorbing a rising confirmation flow is a throughput story, not a bottleneck. The residual debit is cut from
−0.002 to **−0.001**.

**New, directly observed throughput signal:** confirmations per unit of isolation stock,
7-day cases ÷ same-day isolation stock: at 09-22, 416/885 = **0.47006**; at the anchor, 453/846 = **0.53546**
→ **+13.9%** [0.47006 × 1.1391 = 0.53544 ✓]. Last week this quantity was *falling*. This is the one new
in-repo measurement that bears directly on *case* ascertainment effort, and it is used in §4.2.

**The investigation-queue channel is dark for 59 days** (13393 at 08-04). Computing it against the anchor
gives 13393/8442 = 1.586, an **artefact** of a frozen numerator over a growing denominator, which I do not
treat as evidence. Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**;
extrapolated 59 days from 08-04 gives 13393 + 59 × 242.1 = 13393 + 14284 = **27677** (used only for the
feasibility check in §4.4, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives — **the strongest week of the series for the two estimated metrics**: the mirror reaches the
anchor on all four published indicators for the first time, so nothing at 2026-10-02 depends on the direct
parse; the anchor is only **4 days** old; the **58-day** unbroken run of rows carrying both confirmed cases
and deaths (08-06 … 10-02); the **09-16 deaths value was restored**, showing last week's withdrawal was a
transient refresh rather than a de-publication; the 09-23…09-25 `recovered` and `isolation` defects were
**repaired** with plausible mirror values, vindicating last week's quarantine/exclusion; a **second
republication event in nine days** (N°140 → N°141 on 10-05).

Negatives: the direct PDF-grid parser now **conflicts with the mirror on confirmed cases and deaths on five
consecutive days** (09-27 … 10-01) — the first time ever on the primary metrics, so the redundant channel is
unreliable for the current sitrep layout; `suspected deaths` **83 days** dark; `suspected cases` /
investigation queue **59 days** dark.

Net: strongly favourable for the two metrics estimated, with a resilience (not accuracy) concern. This
licenses a real median move on deaths and modestly narrower intervals.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.fatality` (case-insensitive) returns **0 matches in 0 files**. The task lists community-death
share and unsafe burials, contact-follow-up gaps, suspected cases never tested, and care-seeking/access
barriers (distrust, mild presentation, abscondments, insecurity/access gaps) among the signals to
triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 59 days stale; used for feasibility (§4.4), not magnitude | widen; caps the case low tail |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**.

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| channel / signal | in-repo basis | implied factor or push |
|---|---|---|
| **A: deaths of confirmed cases never recorded** | stationary no-outcome-share test at the anchor, bracket 0–9.5% of cases, working centre 4.3%, × 25–45% dying (§3.4) | r_A ≈ 0.919–0.990, centre **0.960** |
| **B: deaths of people never confirmed as cases** | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch re-widened to **1.243×** | r_B ≈ 0.690–0.941, centre **0.811** |
| mirror reaches the anchor on all four indicators (first time); **58 consecutive days** with cases+deaths; anchor only 4 days old (§1.1, §3.7) | best-corroborated anchor of the series | **+0.002** |
| **09-16 deaths value restored** (3605) — last week's withdrawal was a transient refresh, not a de-publication (§1.1) | values are stable after all; last week's mutability debit un-done | **+0.002** |
| no-outcome share fell again 26.73% → **25.46%** (third fall, largest); pooled resolved-outcome 0.6595 → **0.6483**; outcome booking **+18.3%** vs confirmations +8.2% (§3.4) | outcome recording improving, backlog draining | **+0.005** |
| isolation stock flat (−2.0%) and ratio flat (1.981) **while confirmations rose 8.2%** (§3.6) | bottleneck reading retired, but not positively excluded | **−0.001** (was −0.002) |
| deaths re-accelerated **+16.3%** vs cases **+8.2%**; de-lagged flow CFR 0.5673 above contemporaneous 0.5078 (§3.1) | deaths booked at least as completely as cases; consistent with backlog catch-up | **+0.002** (credit) |
| **last week's "lag lengthened ~2 days" is rejected**: the L-scan is stationary week-over-week and the L=6→L=8 spread (0.00721) is explained by 2 days of death accrual (0.0076) (§3.2) | the prior's −0.003 debit rested on an estimator artefact | **+0.003** (give-back) |
| suspected-death indicator dark **83 days** (was 77) (§3.5) | weaker death channel, un-narrowable | **−0.003** |
| harmonisation sweeps: **72 days** since 07-22 (was 66); linear model implies an incredible 85.4% held death stock, so demoted to direction only (§3.3) | direction and metric ordering only | **−0.004** |
| **three retrospective-correction events in ten days**: republication 09-26 (N°131), repair of 09-23…09-25, republication 10-05 (N°140 → N°141) (§1.1) | correction machinery demonstrably alive and fast → more of the gap is backfill, less is permanent | **+0.003** |
| **direct-parse channel now conflicts with the mirror on cases AND deaths**, 09-27…10-01, first time ever (§1.1) | redundancy lost for the current sitrep layout; no current-accuracy effect | **−0.003** |
| community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**Arithmetic.** Naive independent product of the two measurable channels:
0.960 × 0.811 = **0.77856** [0.96 × 0.8 = 0.76800; 0.96 × 0.011 = 0.01056; sum = 0.77856 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). Prior runs credited that overlap at +0.042 to +0.050; channel A's loss centre shrank
slightly (1 − 0.960 = 4.0% vs 4.3% last week), so the overlap shrinks with it: **+0.041**.
0.77856 + 0.041 = **0.81956**.
Net the directional items:
+0.002 + 0.002 + 0.005 − 0.001 + 0.002 + 0.003 − 0.003 − 0.004 + 0.003 − 0.003 = **+0.006**
[running: 0.002 + 0.002 = 0.004; +0.005 = 0.009; −0.001 = 0.008; +0.002 = 0.010; +0.003 = 0.013;
−0.003 = 0.010; −0.004 = 0.006; +0.003 = 0.009; −0.003 = 0.006 ✓].
0.81956 + 0.006 = **0.82556**, which I round **down** to **0.825** — a deliberately conservative rounding
given that this is the largest single-week favourable move of the series.

> **DRC deaths: reporting rate r_d median 0.825; 90% [0.660, 0.940].** Factor median **1.21**, 90%
> [1.06, 1.52]. (Prior 0.815 / 1.23, 90% [0.645, 0.938].) **+0.010** on the median: r_A +0.003, r_B −0.001,
> overlap −0.001, and the net directional swung from −0.004 to **+0.006** because three of last week's
> adverse items were affirmatively resolved in the favourable direction (the withdrawn value came back, the
> isolation parse defect was confirmed an artefact, the lag-lengthening reading was rejected) while a third
> retrospective-correction event arrived.
> Interval widths narrowed modestly: 90% width 0.293 → **0.280**, with the **low tail 0.165 kept longer than
> the high tail 0.115** for the unmeasurable channels of §3.8. The narrowing is licensed by (i) the
> contemporaneous-vs-de-lagged CFR bracket closing 0.088 → 0.0595, (ii) the lag ambiguity resolving, and
> (iii) the r_A bracket tightening 0.915–0.990 → 0.919–0.990; it is held to 0.013 because r_B's 0.251 span
> is unchanged and the §3.8 channels are unchanged. The high tail is held at 0.115 (not 0.120) by the
> joint-accounting floor in §4.4.

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.509** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested). Same virus, same outbreak, near-complete
  ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**, never as an
  estimate.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.509**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d — how much better cases are ascertained
relative to deaths. This week the evidence is **genuinely two-sided**, for the first time in four runs:

| direction | evidence this week | strength |
|---|---|---|
| **down** (cases worse relative to deaths — a *narrowing* net) | 3-point 7-day incremental CFR **+7.6%** (0.47194 → 0.50784); deaths re-accelerated **+16.3%** vs cases **+8.2%**; de-lagged flow CFR 0.5673 above contemporaneous 0.5078 | moderate, but partly explained by the death-side catch-up credited in §4.1 (a numerator effect that says nothing about the case net) |
| **up** (cases better) | 14-day smoothed CFR **−1.7%** within-run and −0.7% across runs; crude drift turned **negative** (−0.0000462/day vs +0.0000976/day); **confirmations per unit of isolation stock +13.9%** (§3.6) — a direct throughput gain with a flat suspect stock | moderate; the throughput figure is the one *new, directly observed* case-ascertainment-effort measurement in the repo |
| **neutral** | cohort CFR L=6 **flat**, +0.18% (0.50449 → 0.50542) — the most method-consistent estimator and the cleanest arbiter | decisive for "no move" |

> **Judgement: hold the ratio at 0.727, unchanged.** The two sides are of comparable strength and the single
> cleanest estimator is flat. I deliberately do **not** act on the +7.6% flow-CFR reading alone: that is the
> same family of evidence on which I took a +0.7% nudge two runs ago and had to withdraw it, and this week
> two other CFR families point the other way. Equally I do not take the throughput gain as a licence to
> raise the ratio, for the symmetric reason. **The week's information was about the death channel and the
> reporting system, not about the case net**, and the case median therefore moves only through r_d.

p_true = CFR_obs × ratio = 0.509 × 0.727 = **0.370043 ≈ 0.3700**
[0.5 × 0.727 = 0.363500; 0.009 × 0.727 = 0.006543; sum = 0.370043 ✓]. (Prior 0.3693.)

r_c = r_d × ratio = 0.825 × 0.727 = **0.599775**
[0.8 × 0.727 = 0.581600; 0.025 × 0.727 = 0.018175; sum = 0.599775 ✓].
Equivalently via the identity: r_c = 0.825 × 0.3700 / 0.509 = 0.305250/0.509 = **0.599705**
[0.825 × 0.37 = 0.305250; 0.509 × 0.5997 = 0.305247 ✓]. Agreement to 4 dp. Adopted **r_c = 0.600**.

Sensitivity to `p_true`, holding r_d = 0.825 and CFR_obs = 0.509:

| p_true | r_c = 0.825·p_true/0.509 | factor |
|---|---|---|
| 0.30 | 0.24750/0.509 = **0.486** | 2.06 |
| 0.35 | 0.28875/0.509 = **0.567** | 1.76 |
| **0.3700** | **0.600** | **1.67** |
| 0.45 | 0.37125/0.509 = **0.729** | 1.37 |
| 0.509 | **0.825** | 1.21 |

[0.509 × 0.4863 = 0.247527 ✓; 0.509 × 0.5673 = 0.288756 ✓; 0.509 × 0.7294 = 0.371265 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.825 and p_true = 0.3700 (numerator 0.305250):
CFR_obs = 0.478 → r_c = 0.305250/0.478 = **0.639** (factor 1.57); CFR_obs = 0.542 → r_c = **0.563**
(factor 1.78). [0.478 × 0.6386 = 0.305251 ✓; 0.542 × 0.5632 = 0.305254 ✓]

Adopted median **r_c = 0.600** — a care/access multiplier of 0.3700/0.100 = **3.70×** over the Uganda
benchmark CFR (was 3.69×), and 0.3700/0.509 = **0.727** of DRC's own confirmed-case CFR. Both sit strictly
inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.600; 90% [0.403, 0.797].** Factor median **1.67**, 90%
> [1.25, 2.48]. (Prior 0.592 / 1.69, 90% [0.390, 0.794].) The **+0.008** on the median is **entirely** r_d's
> +0.010 flowing through a held ratio (0.825 × 0.727 vs 0.815 × 0.727 = 0.5925 → 0.5998). 90% width
> 0.404 → **0.394**, kept symmetric: the dominant uncertainty — `p_true` between two bracketing in-repo
> anchors — is roughly symmetric in r_c space; the unmeasured downward channels of §3.8 set the *width*, and
> the low tail is separately capped by the queue-feasibility check (§4.4). The narrowing (−0.010) is smaller
> than the deaths narrowing (−0.013) because the ratio judgement was genuinely two-sided this week.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy). The system retrospectively recovers missed deaths — three times in the last
ten days (§1.1) — and it does **not** retrospectively recover missed mild cases. Hence r_d > r_c by a wide
margin throughout.

This week: **r_d − r_c = 0.825 − 0.600 = 0.225** (was 0.223), i.e. the metric gap is essentially unchanged,
and r_d/r_c = 0.825/0.600 = **1.375** = CFR_obs/p_true = 0.509/0.3700 = **1.3757** [0.3700 × 1.3757 = 0.50901
✓; agreement to rounding ✓]. The gap is stable because the ratio was held; the whole of this week's movement
is a level shift applied to both metrics.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic, so it is
left-skewed (tails 0.165/0.115); the cases distribution rests on a single unmeasurable parameter (`p_true`)
that is symmetric between its two in-repo anchors, so it is symmetric (tails 0.197/0.197) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 8442, D_rep = 4080.

- **At the medians:** C_true = 8442/0.600 = **14070**; M_c = 14070 − 8442 = **5628**.
  D_true = 4080/0.825 = **4945** [0.825 × 4945 = 4079.6 ✓], missed deaths = 865. With r_A = 0.960,
  U = 4080(1/0.960 − 1) = 4080 × 0.0416667 = **170**, leaving 865 − 170 = 695 deaths among 5628 missed cases
  → **p_m = 695/5628 = 0.1235** [5628 × 0.1235 = 695.1 ✓]. A ~12.4% fatality among a never-detected stratum
  (mostly mild survivors plus a minority of unswabbed community deaths) is coherent and sits above the
  Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128, 0.128.
- **At the pessimistic tail** (r_c 0.403, r_d 0.660, r_A 0.919): C_true = 8442/0.403 = **20948**
  [0.403 × 20948 = 8442.0 ✓], M_c = **12506**; D_true = 4080/0.660 = **6182** [0.660 × 6182 = 4080.1 ✓],
  missed deaths 2102; U = 4080 × 0.0881393 = **360**, leaving 1742/12506 → p_m = **0.139**
  [12506 × 0.1393 = 1742.1 ✓]. Coherent.
- **At the optimistic tail** (r_c 0.797, r_d 0.940, r_A 0.990): C_true = 8442/0.797 = **10592**
  [0.797 × 10592 = 8441.8 ✓], M_c = **2150**; D_true = 4080/0.940 = **4340** [0.940 × 4340 = 4079.6 ✓],
  missed deaths 260; U = 4080 × 0.0101010 = **41**, leaving 219/2150 → p_m = **0.102**
  [2150 × 0.1019 = 219.1 ✓] — only just above the Uganda benchmark 0.100. **This constraint is what set the
  deaths high tail at 0.115 rather than 0.120:** at r_d hi90 = 0.945 the same calculation gives
  237 − 41 = 196 deaths over 2150 missed cases → p_m = 0.091, *below* the in-repo floor. The pair was
  therefore re-tightened until p_m ≥ 0.100 held at the paired 95th percentiles. This is the single largest
  constraint the in-repo evidence imposes on the optimistic end.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 4945/14070 = **0.351457**
  [14070 × 0.351457 = 4945.0 ✓]; multiplied by the censoring ratio CFR_obs/crude = 0.509/0.483298 =
  **1.053177** [0.483298 × 1.053177 = 0.509000 ✓] gives 0.351457 × 1.053177 = **0.370145** ≈ the adopted
  p_true **0.3700** ✓ (agreement to 4 dp). The corrected totals and the CFR-gap identity are mutually
  consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 5628 missed cases against the
  last *published* queue of 13393 (08-04) = **42.0%** [13393 × 0.420 = 5625.1 ✓]; against the extrapolated
  queue at the anchor (27677, §3.6) = **20.3%** [27677 × 0.2033 = 5626.7 ✓]. At the 5th percentile
  (r_c 0.403): 12506/27677 = **45.2%**; at the 95th (r_c 0.797): 2150/27677 = **7.8%**. Roughly a fifth of a
  pool under active investigation being genuine unconfirmed Ebola is plausible; nearly half is a stretch —
  which is why lo90 sits at 0.403 and not lower. The largest group of missed cases (mild infections that
  never generate an alert) never enters the pool at all, which is what makes the median feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

- **Deaths:** m = 0.825; lower tail 0.165 → σ_L = 0.165/1.6449 = **0.100312**
  [1.6449 × 0.100312 = 0.165000 ✓]; upper tail 0.115 → σ_U = 0.115/1.6449 = **0.069913**
  [1.6449 × 0.069913 = 0.115000 ✓].
  Worked offsets (lower, subtracted from 0.825): 1.2816σ_L = 0.128560 → **0.696**;
  1.0364σ_L = 0.103963 → **0.721**; 0.8416σ_L = 0.084423 → **0.741**; 0.6745σ_L = 0.067660 → **0.757**;
  0.5244σ_L = 0.052604 → **0.772**; 0.3853σ_L = 0.038650 → **0.786**; 0.2533σ_L = 0.025409 → **0.800**;
  0.1257σ_L = 0.012609 → **0.812**.
  Upper (added to 0.825): 0.1257σ_U = 0.008788 → **0.834**; 0.2533σ_U = 0.017709 → **0.843**;
  0.3853σ_U = 0.026938 → **0.852**; 0.5244σ_U = 0.036663 → **0.862**; 0.6745σ_U = 0.047157 → **0.872**;
  0.8416σ_U = 0.058839 → **0.884**; 1.0364σ_U = 0.072458 → **0.897**; 1.2816σ_U = 0.089601 → **0.915**.
- **Cases:** m = 0.600, symmetric with tail 0.197 → σ = 0.197/1.6449 = **0.119764**
  [1.6449 × 0.119764 = 0.197000 ✓]. Offsets: 1.2816σ = 0.153490; 1.0364σ = 0.124123; 0.8416σ = 0.100793;
  0.6745σ = 0.080781; 0.5244σ = 0.062804; 0.3853σ = 0.046145; 0.2533σ = 0.030336; 0.1257σ = 0.015054
  → lo/hi pairs 0.447/0.753, 0.476/0.724, 0.499/0.701, 0.519/0.681, 0.537/0.663, 0.554/0.646, 0.570/0.630,
  0.585/0.615.

Factor values, each computed by hand as 1/r — **deaths**: 1/0.940 = 1.06383 → 1.06; 1/0.915 = 1.09290 →
1.09; 1/0.897 = 1.11483 → 1.11; 1/0.884 = 1.13122 → 1.13; 1/0.872 = 1.14679 → 1.15; 1/0.862 = 1.16009 →
1.16; 1/0.852 = 1.17371 → 1.17; 1/0.843 = 1.18624 → 1.19; 1/0.834 = 1.19904 → 1.20; 1/0.825 = 1.21212 →
1.21; 1/0.812 = 1.23153 → 1.23; 1/0.800 = 1.25000 → 1.25; 1/0.786 = 1.27226 → 1.27; 1/0.772 = 1.29534 →
1.30; 1/0.757 = 1.32100 → 1.32; 1/0.741 = 1.34953 → 1.35; 1/0.721 = 1.38696 → 1.39; 1/0.696 = 1.43678 →
1.44; 1/0.660 = 1.51515 → 1.52.
**Cases**: 1/0.797 = 1.25470 → 1.25; 1/0.753 = 1.32802 → 1.33; 1/0.724 = 1.38122 → 1.38; 1/0.701 = 1.42653
→ 1.43; 1/0.681 = 1.46843 → 1.47; 1/0.663 = 1.50830 → 1.51; 1/0.646 = 1.54799 → 1.55; 1/0.630 = 1.58730 →
1.59; 1/0.615 = 1.62602 → 1.63; 1/0.600 = 1.66667 → 1.67; 1/0.585 = 1.70940 → 1.71; 1/0.570 = 1.75439 →
1.75; 1/0.554 = 1.80505 → 1.81; 1/0.537 = 1.86220 → 1.86; 1/0.519 = 1.92678 → 1.93; 1/0.499 = 2.00401 →
2.00; 1/0.476 = 2.10084 → 2.10; 1/0.447 = 2.23714 → 2.24; 1/0.403 = 2.48139 → 2.48.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 8442 / 0.600 = **~14,070** (90%: 8442/0.797 = **10,592** to 8442/0.403 = **20,948**)
- **Deaths:** 4080 / 0.825 = **~4,945** (90%: 4080/0.940 = **4,340** to 4080/0.660 = **6,182**)
- Implied crude (still right-censored) true CFR = 4945/14070 = **0.3515**; de-censored × 1.053177 =
  **0.3701** = `p_true` ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians. The clearest instance this week: the three retrospective-correction events of §1.1
  are evidence that part of the visible gap is **delay**, which is why they earn a **credit** here (+0.003)
  rather than a debit.
- **The §3.4 no-outcome stock (2149 cases, 25.46%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (217 deaths + 1932 recoveries), so delay is not read as underreporting anywhere in this file.
- **The corrupt values on sitreps N°132/133/134 (`recovered` 70/56/43, `isolation` 453/446/474) were parse
  defects, not data points** — now proven: the mirror reports 1966/2001/2033 and 893/848/828 for those days.
  They are used here only as evidence about pipeline quality.
- **The 09-16 deaths "withdrawal" was a transient refresh artefact**, not a de-publication: the value is
  back. Last week's mutability finding is downgraded accordingly.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (85.4% of the death stock held at 72 days) is
  not credible against 58 consecutive smooth rows.
- Nothing here is a forecast of counts, of the epidemic regime (the +8.2% case and +16.3% death
  re-acceleration in §3.1 are discussed **only** as evidence about *ascertainment*), or of cross-border
  spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-09-29 prior, and why

**Scoring the prior's three explicit stated tests.** The prior's §8 item 12 posed three tests; this week's
data resolves all three.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the incremental CFR keeps rising, the net is narrowing and r_c should fall further relative to r_d." | **Mixed, so not acted on.** The 3-point 7-day incremental CFR *did* rise (+7.6%, 0.47194 → 0.50784) — but the 14-day smoothed CFR *fell* (−1.7%), the crude drift turned negative, and confirmations per unit of isolation stock rose **+13.9%**. The cohort L=6 estimator, the cleanest arbiter, is **flat** (+0.18%). | **Ratio held at 0.727.** I explicitly refused to act on one CFR family when two others contradict it — the same discipline that forced the withdrawal of the "+0.7% wider-net nudge" two runs ago. |
| **(b)** "If the L=6 cohort CFR rebounds toward 0.512, the lag-lengthening reading is confirmed and the −0.003 r_d debit should be given back." | **Rejected, for a better reason than anticipated.** L=6 read 0.50542, not 0.512. But the whole L-scan is stationary week-over-week (L=6 +0.0009, L=8 −0.0001), and the L=6→L=8 spread (0.00721) is exactly the arithmetic of 2 extra days of death accrual (2 × 30/7900 = 0.0076). The spread is a property of the estimator, not of the booking lag. | **Debit given back (+0.003).** The lag-lengthening hypothesis is retired as an artefact; it is removed from the uncertainty list. |
| **(c)** "If `isolation` returns to ~850–900 when the mirror reaches 09-23…09-25, the low values were a parse artefact and should stay excluded; if the mirror confirms ~450, §3.6's conclusion should be revisited." | **Confirmed parse artefact.** Mirror: **893 / 848 / 828** (and `recovered` **1966 / 2001 / 2033**). | Last week's exclusion was **correct**; the repaired values are now used directly in §3.6, where they show a flat stock. |

**Unprompted bonus resolution:** the 09-16 deaths value, dropped last week, came back (3605). Last week's
"published values are mutable" finding is downgraded to "the mirror can transiently drop a value on refresh".

| quantity | prior (anchor 2026-09-26) | this run (anchor 2026-10-02) | dominant reason |
|---|---|---|---|
| Anchor | 09-26, 8067 / 3901 (sitrep N°135), 3 days old, direct-parse only | **10-02, 8442 / 4080**, 4 days old, **fully mirror-corroborated** (cases, deaths, recovered, isolation all `latest_date` 10-02) | Series extended 6 days; first anchor with no parse dependence |
| Data-quality regime | 10 consecutive days cases+deaths; 09-16 deaths **withdrawn**; parse defect migrated to `isolation`; 1 republication | **58 consecutive days** cases+deaths; 09-16 **restored**; 09-23…09-25 defects **repaired**; **2 republications in 9 days**; but parser now conflicts with the mirror on **cases and deaths**, 09-27…10-01 (first ever) | Three adverse findings resolved favourably; one new (resilience-only) adverse finding |
| Epidemic regime (as ascertainment evidence only) | cases −21.3%, deaths −18.8% | **cases +8.2%, deaths +16.3%** — the deceleration stopped | Flips the sign of the CFR estimators' bias (§3.1) |
| DRC `CFR_obs` | 0.508, range [0.470, 0.546] | **0.509**, range **[0.478, 0.542]** | Cohort L-scan essentially unchanged (0.50542 / 0.50931 / 0.51263); range narrowed as the estimator bracket closed 0.088 → 0.0595 |
| **Resolved uncertainty** | "Did the CFR fall, or did the booking lag lengthen?" (prior uncertainty #2) | **Lag-lengthening rejected**: the L-spread is mechanical right-censoring, 0.00721 observed vs 0.0076 predicted | Removes the prior's largest *new* uncertainty |
| DRC r_A | 0.957, bracket 0.915–0.990 | **0.960**, bracket **0.919–0.990** | No-outcome share fell a third time, 26.73% → **25.46%** (−1.27 pp, largest); outcome booking **+18.3%** vs confirmations +8.2%; pooled resolved-outcome 0.6595 → 0.6483 |
| DRC r_B | 0.812 | **0.811** | July-calibration stretch re-widened 1.172× → **1.243×** as the death flow turned up; 6 more dark days (**83**) |
| Net directional push on r_d | −0.004 | **+0.006** | Three adverse items reversed (restored value, confirmed parse artefact, rejected lag reading) plus a third correction event; one new −0.003 for the parser conflict on primary metrics |
| DRC deaths r_d | 0.815 (1.23), 90% [0.645, 0.938] | **0.825 (1.21), 90% [0.660, 0.940]** | 0.960 × 0.811 + 0.041 = 0.81956; net directional +0.006 → 0.82556, rounded **down** to 0.825 |
| DRC cases r_c | 0.592 (1.69), 90% [0.390, 0.794] | **0.600 (1.67), 90% [0.403, 0.797]** | Identity r_c = r_d × ratio with the **ratio held at 0.727**: the entire +0.008 is r_d's +0.010 passing through. p_true 0.3693 → **0.3700** |
| Metric gap | r_d − r_c = 0.223 | **0.225** (r_d/r_c = **1.375**) | Essentially unchanged, because the ratio was held |
| Intervals | cases 90% width 0.404; deaths 0.293 | **cases 0.394; deaths 0.280** | CFR estimator bracket closed; lag ambiguity resolved; r_A bracket tightened. Deaths high tail held at **0.115** (not 0.120) by the p_m ≥ 0.100 floor in §4.4 |
| Dark-channel clocks | suspected deaths 77 d; queue 53 d; sweep 66 d | **83 d / 59 d / 72 d** | Six more days on each |

**Were the prior's intervals right?** This week's medians sit comfortably inside last week's 90% intervals
(deaths 0.825 ∈ [0.645, 0.938]; cases 0.600 ∈ [0.390, 0.794]) — at roughly the 54th and 53rd percentiles of
the prior distributions. For a nowcast of a slowly-evolving structural quantity that is the right behaviour:
new evidence should move the median within the prior's bulk, not outside it.

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the ten prior runs, so the series
remains directly comparable. No diagnostic was added or removed this week; one (the L-sensitivity scan,
added last week) was **used to retire its own hypothesis**, which is what it was introduced to test.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.509).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.06; p_true = 0.45 → factor 1.37. The
   implied 90% band on p_true from my paired tails is 0.509 × (0.403/0.660) = **0.311** to
   0.509 × (0.797/0.940) = **0.432** [0.403/0.660 = 0.610606 ✓; 0.797/0.940 = 0.847872 ✓]; its lower edge
   sits above the Uganda benchmark's upper exact-CI bound, so the two in-repo anchors are contiguous but not
   overlapping — the same mild tension flagged in every prior run.
2. **The three CFR estimator families disagreed in *direction* this week** for the first time: the 3-point
   7-day flow rose +7.6%, the 14-day smoothed fell −1.7%, the cohort L=6 was flat +0.18%. I resolved this by
   holding the ratio and taking the cohort reading for the level, but a reader who weights the flow reading
   would cut r_c by ~2–4% relative to r_d. This is now the largest *judgement* risk in the file.
3. **The contemporaneous-vs-de-lagged bracket flipped sides** (contemporaneous 0.5078, de-lagged 0.5673,
   width 0.0595) because incidence turned up. The flip is the predicted behaviour, which is reassuring, but
   it means `CFR_obs` carries about ±6.3% (0.478 / 0.509 / 0.542); sensitivity in §4.2.
4. **The direct-parse channel is now unreliable on the primary metrics** (five consecutive conflicts,
   09-27…10-01). The anchor is unaffected because the mirror reaches it, but if the mirror lags in a future
   run there is no longer a trustworthy fallback for cases and deaths. Carried as a −0.003 debit and as
   interval width, not as a median move.
5. **r_A rests on an unobserved quantity, and its test is incidence-sensitive.** The stationary test needs
   the mean confirmation→outcome-recording lag, which the repo does not report; at 18 days it implies 12.5%
   unaccounted, at 24 days 6.5%, at ~31 days none — and the "none" threshold has moved 25 → 27 → 28 → ~30.5
   days across four runs purely because of the shape of the incidence curve. That single unknown spans
   r_A ≈ 0.919–0.990.
6. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**59** days); suspected deaths stop at 07-11 (**83** days). The queue figure used in §4.4's feasibility
   check (27677) is an **extrapolation** at +242.1/day, not an observation.
7. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
   0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251), has
   not been published for 83 days, and its July calibration became *less* applicable again this week as the
   death flow re-accelerated (stretch 1.172× → 1.243×).
8. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
   insecure/M23-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
   vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
   by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.165)
   is longer than its high tail (0.115).
9. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
   into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94.
10. **The Uganda benchmark is coarse and 70 days stale** (as-of 2026-07-28; 07-28 → 10-06 = 3 + 31 + 30 + 6
    = 70 days). With n = 20 it gives only a floor for `p_true`, and it is derived from a treated,
    15/20-imported/screen-detected cohort, so it understates community lethality by an unknown amount. It is
    nonetheless **binding** this run: it is what held the deaths high tail at 0.115 (§4.4).
11. **Is the resurgence real or a reporting catch-up?** Both metrics turned up in the same week that three
    retrospective corrections landed. If the +8.2%/+16.3% rise is partly re-booked older material, the
    current-flow CFR readings are contaminated and r_d is slightly overstated. The repo has no
    reporting-date field, so this cannot be separated.
12. **Stated tests for next week.** (a) If the cohort L=6 CFR stays in 0.503–0.508 while the 7-day flow CFR
    stays above 0.52, the "narrowing net" reading strengthens and the ratio should be cut below 0.727.
    (b) If confirmations per unit of isolation stock keeps rising above ~0.55 with a flat stock, the case
    throughput gain is real and the ratio should be raised instead. (c) If the parser-vs-mirror conflict on
    cases/deaths persists into the next sitrep series, treat the fallback channel as dead for the primary
    metrics and widen both intervals by ~0.005 rather than narrowing further. (d) If the no-outcome share
    falls below ~24%, r_A should go to ~0.965.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.403, max 0.940); `underreporting_rate` ∈ [0,1)
  (min 0.060, max 0.597); `underreporting_factor` ≥ 1 (min 1.06, max 2.48). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.797→0.203, 0.753→0.247, 0.724→0.276, 0.701→0.299, 0.681→0.319, 0.663→0.337,
    0.646→0.354, 0.630→0.370, 0.615→0.385, **0.600→0.400**, 0.585→0.415, 0.570→0.430, 0.554→0.446,
    0.537→0.463, 0.519→0.481, 0.499→0.501, 0.476→0.524, 0.447→0.553, 0.403→0.597 ✓
    r → 1/r (2 dp): 1.25, 1.33, 1.38, 1.43, 1.47, 1.51, 1.55, 1.59, 1.63, **1.67**, 1.71, 1.75, 1.81, 1.86,
    1.93, 2.00, 2.10, 2.24, 2.48 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.940→0.060, 0.915→0.085, 0.897→0.103, 0.884→0.116, 0.872→0.128, 0.862→0.138,
    0.852→0.148, 0.843→0.157, 0.834→0.166, **0.825→0.175**, 0.812→0.188, 0.800→0.200, 0.786→0.214,
    0.772→0.228, 0.757→0.243, 0.741→0.259, 0.721→0.279, 0.696→0.304, 0.660→0.340 ✓
    r → 1/r (2 dp): 1.06, 1.09, 1.11, 1.13, 1.15, 1.16, 1.17, 1.19, 1.20, **1.21**, 1.23, 1.25, 1.27, 1.30,
    1.32, 1.35, 1.39, 1.44, 1.52 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; three retrospective death-recovering corrections landed
  in ten days; missing cases are mild survivors outside every measured channel. r_d − r_c = 0.225; the
  interval *shapes* also differ (deaths left-skewed on two bounded channels, cases symmetric on one
  unmeasurable parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-10-02 on every row. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. No external or remembered outbreak number is used; the only CFR benchmark is derived
  in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-10-06.csv` and
  `reasoning/2026-10-06_underreporting.md` did not previously exist, so no `_v2` suffix was required. No
  other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were
  read; no laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-protocol
  content was sought, used, restated or reconstructed. **Pass.**
