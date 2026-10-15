# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-10-13 (pipeline runtime contract)
**Information cutoff:** 2026-10-13T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true deaths
(by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including* reports
that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to the
late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters only as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-10-13.csv` (6 data rows = 1 country × 2 metrics × 3 quantities,
full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only 2026-07-28,
08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06 and 10-06_v2 (verified by glob).
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-10-06_v2.csv` + `reasoning/2026-10-06_underreporting_v2.md` (the authoritative
version of that round). It is a **prior, not a template**: every number below is re-derived from the data
files. §7 states what changed and scores the prior's four explicit stated tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-10-10** (141 dated rows; 7 new rows 10-04…10-10, **no row at all for 10-03**, and **blank cases + deaths on 10-07 and 10-08**, §1.1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **Mirror `latest_date` has stalled at 2026-10-06** for cases (8728), deaths (4205), recovered (2269) and isolation (1066). 10-07…10-10 come from `insp_gap_fallbacks` (**direct parse only**): 10-09 sitrep **N°148** → 8914/4315/2338/946; 10-10 sitrep **N°149** → 8978/4336/2356/945; 10-07 (N°146) and 10-08 (N°147) returned cases **"4"** / deaths **"2"** — the fragment defect — and were dropped from the combined CSV. `github_parser_conflicts` carries cases **and** deaths conflicts on **10-01, 10-04, 10-05, 10-06**, parser = 4/2 every time, `github_retained` every time. Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91** |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141). **No republication/correction event this week.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of 2026-07-28. Byte-identical to the last seven weeks. Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's**, not DRC's, and is not transferred. |
| `data/processed/README_bdbv2026_mobility_data.md` | Listed, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-10-06_underreporting_v2.md`, `forecasts/underreporting/2026-10-06_v2.csv` | Prior (DRC r_c 0.600 / r_d 0.825), its `CFR_obs` = 0.509, `p_true` = 0.3700, ratio 0.727, r_A 0.960, r_B 0.811, its method, and its **four explicit stated tests** (§8 item 12 a/b/c/d), scored in §7. |

### 1.1 Data-quality events this week — a **corroboration-loss** week

**The anchor is now parser-only.** For the first time since the mirror caught up, the GitHub mirror has
**stalled at 2026-10-06** on *all four* published indicators (cases 8728, deaths 4205, recovered 2269,
isolation 1066). Every value from 10-07 to the anchor 10-10 comes from the **direct INSP sitrep PDF parse**
(`insp_gap_fallbacks`). This exactly reverses last week's headline finding ("the first anchor with no parse
dependence") and triggers the prior's pre-registered widening rule (§7, test c).

**The direct parser is demonstrably unreliable on this sitrep layout.** It returned cases **4** / deaths **2**
— not cumulative totals, evidently grid-cell fragments — on **10-01, 10-04, 10-05, 10-06** (all four recorded
in `github_parser_conflicts`, mirror retained) and again on **10-07 and 10-08**, where no mirror value exists,
so the combiner left cases and deaths **blank**. It nevertheless produced plausible full cumulative values on
**10-09 (8914/4315)** and **10-10 (8978/4336)**. The parser is therefore *intermittently* correct, and the
anchor rests on one of its good days.

*Why I accept the anchor anyway.* Both anchor-adjacent parser values are monotone, smooth and bracketed by
the last mirror-verified point 10-06 = 8728/4205: 10-06 → 10-09 is +186 cases / +110 deaths over 3 days
(62.0 and 36.7 per day) and 10-09 → 10-10 is +64 / +21 — squarely inside the recent daily range (§3.0).
Historically, on every date where both channels produced non-fragment values, mirror and parser agreed on
cases and deaths except for the two standing `parser_preferred_override` dates (2026-08-08 cases
4209→**4294**, deaths 1916→**1960**; 2026-08-25 deaths 2755→**2744**). I carry the lost redundancy as a
**debit and as interval width**, not as a level correction.

**Three days of the series are now missing or incomplete at the primary metrics.**
- **2026-10-03: no row at all.** The previous gap was 2026-07-29, so the unbroken run of dated rows
  07-30 → 10-02 (65 days) is broken.
- **2026-10-07 and 2026-10-08: cases and deaths blank** (parser fragments dropped); `recovered` (2292, 2320)
  and `isolation` (980, 950) were retained from the *same* parse, which is uncomfortable — the same PDF read
  produced garbage in two cells and plausible numbers in two others. I treat those two days' auxiliary values
  as lower-confidence and do not build any diagnostic on them alone.
- Consequence: last week's "**58 consecutive days** carrying both confirmed cases and deaths (08-06 … 10-02)"
  is now **broken at 10-03**, with only 10-04/10-05/10-06 and 10-09/10-10 since.

**No correction event this week.** `outdated_INSP_reports.csv` is unchanged at 5 rows (last entry
2026-10-05). The three retrospective-correction events of the preceding ten days are still real evidence
about the system, but the machinery did not fire again, so the credit they earned is reduced, not renewed.

**Dark channels, darker still.**
- `national_cumulative_suspected_cases` / `..._under_investigation`: `latest_date` **2026-08-04**
  (270, 13393). 08-04 → 10-10 = 27 d (Aug 4–31) + 30 d (Sep) + 10 d (Oct) = **67 days** stale (was 59).
- `national_cumulative_suspected_deaths`: last value **91 on 2026-07-11**. 07-11 → 07-31 = 20 d; + 31 d Aug
  = 51; + 30 d Sep = 81; + 10 d Oct = **91 days** stale (was 83). Eleventh consecutive dark week.
- `recovered` and `isolation` are complete daily 10-04 → 10-10 (no gap other than 10-03), so the
  outcome-completeness and capacity diagnostics are computed **at the anchor 2026-10-10**.

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways:
the per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority
disputes. Standing resolutions re-checked and undisturbed: mirror retained on every conflict date except the
two `parser_preferred_override` dates named in §1.1.

**At this week's anchor there is no conflict — because there is no second channel.** 2026-10-10 has only the
parser value (sitrep N°149, 8978/4336). This is a *resilience* loss, not an accuracy finding: the value is
smooth, monotone and internally consistent with the mirror-verified 10-06. **The DRC series in
`data/processed/` remains the reference for all counts in this file; nothing disagrees with it.**

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches across 0 files**, re-run this
week. **There is no external expected-BDBV-CFR band anywhere in this repository.** The only CFR benchmark
applied below is derived **inside the repo** — the fully-resolved 20-case / 2-death Uganda cohort (§4.2) —
and it is labelled and treated as highly uncertain (n = 20). **No remembered or outside number is used
anywhere in this file.**

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-10-13 cutoff on which the DRC series reports either
cumulative confirmed cases or deaths = **2026-10-10** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-10-10 — confirmed cases C = 8978, confirmed deaths D = 4336.** Three days before
> `forecast_date` — the freshest anchor of the series. Auxiliary indicators are current at the same date:
> `recovered` **2356**, `isolation` **945**. Monotone and smooth; no reconstruction or quarantine needed for
> any of the four. Source channel: direct INSP sitrep parse (N°149); the mirror stops at 10-06 (§1.1).

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04;
suspected deaths at 2026-07-11.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-10-10):**
- Crude cumulative CFR = 4336 / 8978 = **0.482958**
  [8978 × 0.48 = 4309.44; 4336 − 4309.44 = 26.56; 26.56/8978 = 0.002958 → 0.482958 ✓]
  (Prior anchor 10-02: 4080/8442 = 0.483298, so crude slipped **−0.000340** in eight days.)

**Increments since the prior anchor (10-02 → 10-10, 8 days):** cases **+536** (67.000/day), deaths **+256**
(32.000/day). Incremental CFR = 256/536 = **0.477612** [536 × 0.477612 = 256.0 ✓].
Prior window (09-26 → 10-02, 6 d) was 62.500 cases/day and 29.833 deaths/day, so **+7.2% on cases**
(67.000/62.500 = 1.0720) and **+7.3% on deaths** (32.000/29.833 = 1.07264) per day. **The re-acceleration
that began last week continued, at a similar pace on both metrics.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | isolation | channel |
|---|---|---|---|---|---|---|---|
| 10-02 (prior anchor) | 8442 | — | 4080 | — | 2213 | 846 | mirror |
| 10-03 | — | — | — | — | — | — | **no row** |
| 10-04 | 8603 | +161 (2 d) | 4148 | +68 (2 d) | 2235 | 896 | mirror |
| 10-05 | 8665 | +62 | 4178 | +30 | 2259 | 890 | mirror |
| 10-06 | 8728 | +63 | 4205 | +27 | 2269 | **1066** | mirror |
| 10-07 | — | — | — | — | 2292 | 980 | parser (cases/deaths dropped) |
| 10-08 | — | — | — | — | 2320 | 950 | parser (cases/deaths dropped) |
| 10-09 | 8914 | +186 (3 d) | 4315 | +110 (3 d) | 2338 | 946 | **parser only** |
| **10-10 (anchor)** | **8978** | **+64** | **4336** | **+21** | **2356** | **945** | **parser only** |

[Case increments 161+62+63+186+64 = **536** = 8978 − 8442 ✓. Death increments 68+30+27+110+21 = **256**
= 4336 − 4080 ✓.]

**Is there a reconciliation dump in this window?** No. Per-day rates inside the multi-day blocks:
10-02→10-04 = 161/2 = **80.5** cases/day and 68/2 = **34.0** deaths/day; 10-06→10-09 = 186/3 = **62.0**
cases/day and 110/3 = **36.667** deaths/day. Against window means of 67.000 and 32.000, the largest
multiples are **80.5/67.000 = 1.201×** (cases) and **36.667/32.000 = 1.146×** (deaths). Compare 07-22's
**4.59×** (§3.3). The window is smooth; the gaps are *publication* gaps, not booking dumps.

### 3.1 Signal A — incidence still rising, and this week **cases rose much faster than deaths**

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). The 10-10 window needs the
missing 10-03, which I **interpolate linearly** between 10-02 (8442 / 4080) and 10-04 (8603 / 4148):
cases (8442+8603)/2 = 8522.5 → **8523**, deaths (4080+4148)/2 = **4114**. Flagged as interpolated; it is
used for this one window only and never for a level.

| 7-day window ending | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|
| 10-02 (prior anchor) | 8442 − 7989 = **453** | 4080 − 3852 = **228** | 228/453 = **0.50331** |
| 10-04 | 8603 − 8116 = **487** | 4148 − 3924 = **224** | 224/487 = **0.45996** |
| 10-05 | 8665 − 8171 = **494** | 4178 − 3954 = **224** | 224/494 = **0.45344** |
| 10-06 | 8728 − 8224 = **504** | 4205 − 3982 = **223** | 223/504 = **0.44246** |
| 10-09 | 8914 − 8442 = **472** | 4315 − 4080 = **235** | 235/472 = **0.49788** |
| **10-10 (anchor)** | 8978 − 8523* = **455** | 4336 − 4114* = **222** | 222/455 = **0.48791** |

[*interpolated T−7. Checks: 487 × 0.45996 = 224.0 ✓; 494 × 0.45344 = 224.0 ✓; 504 × 0.44246 = 223.0 ✓;
472 × 0.49788 = 235.0 ✓; 455 × 0.48791 = 222.0 ✓.]

Three-point means, anchor end vs a week earlier:
- **Cases:** (504 + 472 + 455)/3 = 1431/3 = **477.00/week = 68.14/day**, vs (410 + 430 + 453)/3 = 1293/3 =
  **431.00/week = 61.57/day** → **+10.7%** (477.00/431.00 = 1.10672) [431.00 × 1.10672 = 476.996 ✓].
- **Deaths:** (223 + 235 + 222)/3 = 680/3 = **226.67/week = 32.38/day**, vs (219 + 209 + 228)/3 = 656/3 =
  **218.67/week = 31.24/day** → **+3.7%** (226.67/218.67 = 1.03659) [218.67 × 1.03659 = 226.67 ✓].
- **Incremental CFR:** (0.44246 + 0.49788 + 0.48791)/3 = 1.42825/3 = **0.47608**, vs
  (0.53415 + 0.48605 + 0.50331)/3 = 1.52351/3 = **0.50784** → **−6.3%** (0.47608/0.50784 = 0.93746)
  [0.50784 × 0.93746 = 0.47607 ✓].

> The 7-day case count rose from **453** (10-02) to a peak **504** (10-06) and sits at **455** at the anchor;
> the 3-point mean is up **+10.7%**. The 7-day death count is flat-to-slightly-up (228 → 222; 3-point
> **+3.7%**). **Cases accelerated roughly three times as fast as deaths — the exact mirror image of last
> week**, and the flow CFR fell 6.3% as a result.

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in the same-length window shifted
back 6 days).** Because 10-03 is missing I use 8- and 9-day spans anchored on published dates only:
- deaths 10-02…10-10 (8 d, **256**) vs cases 09-26…10-04 (8 d, 8603 − 8067 = **536**) → 256/536 =
  **0.477612** [536 × 0.477612 = 256.0 ✓]
- deaths 10-01…10-10 (9 d, 4336 − 4042 = **294**) vs cases 09-25…10-04 (9 d, 8603 − 7989 = **614**) →
  294/614 = **0.478827** [614 × 0.478827 = 294.0 ✓]

Mean **0.478220**. Contemporaneous 3-point **0.47608**; de-lagged **0.47822**; width **0.00214** — the
narrowest bracket of the series (0.0595 last week, 0.088 the week before). Under *steady* growth the two
estimators converge, and they have. **But both now sit ~0.03 below the cohort estimators of §3.2**, which is
the week's central tension and is handled there.

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs:

| lag | cohorts used | values | mean |
|---|---|---|---|
| **L = 6** | T = 09-28, 09-29, 09-30, 10-04 | 4148/8171 = 0.507649; 4178/8224 = 0.508035; 4205/8300 = 0.506627; 4336/8603 = 0.504010 | **0.506580** |
| **L = 7** | T = 09-27, 09-28, 09-29, 10-02 | 4148/8116 = 0.511089; 4178/8171 = 0.511321; 4205/8224 = 0.511304; 4315/8442 = 0.511135 | **0.511212** |
| L = 8 | T = 09-26, 09-27, 09-28, 10-01, 10-02 | 4148/8067 = 0.514194; 4178/8116 = 0.514786; 4205/8171 = 0.514625; 4315/8376 = 0.515162; 4336/8442 = 0.513622 | **0.514478** |

[L=6 sum: 0.507649+0.508035 = 1.015684; +0.506627 = 1.522311; +0.504010 = 2.026321; /4 = 0.506580 ✓.
L=7 sum: 0.511089+0.511321 = 1.022410; +0.511304 = 1.533714; +0.511135 = 2.044849; /4 = 0.511212 ✓ —
the four L=7 cohorts span only **0.00024**, the tightest reading the estimator has ever produced.
L=8 sum: 0.514194+0.514786 = 1.028980; +0.514625 = 1.543605; +0.515162 = 2.058767; +0.513622 = 2.572389;
/5 = 0.514478 ✓. Spot checks: 8171 × 0.507649 = 4148.0 ✓; 8442 × 0.511135 = 4315.0 ✓;
8442 × 0.513622 = 4336.0 ✓.]

> **Week-over-week the whole L-scan drifted up by a near-constant ~+0.0016:** L=6 0.505419 → **0.506580**
> (+0.0012); L=7 0.509306 → **0.511212** (+0.0019); L=8 0.512634 → **0.514478** (+0.0018). The
> **L=6→L=8 spread is 0.514478 − 0.506580 = 0.007898** against the mechanical prediction of two extra days
> of death accrual over the case denominator, 2 × 32.0 / 8400 = **0.007619**. Agreement to 0.0003 —
> **last week's finding that the spread is the estimator's own right-censoring structure, not a change in the
> booking lag, is confirmed a second time.** No lag debit is reinstated.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.482958**; drift since 10-02 = (0.482958 − 0.483298)/8 = **−0.0000425/day**
  (last week −0.0000462/day). A second consecutive week of marginal *downward* drift.
- 8-day incremental **0.477612**; contemporaneous 3-point 7-day flow **0.47608**; de-lagged flow **0.47822**.
- **14-day smoothed** 09-26 → 10-10: cases 8978 − 8067 = **911**, deaths 4336 − 3901 = **435**, ratio
  435/911 = **0.477497** [911 × 0.477497 = 435.0 ✓]. Preceding 14 days (09-12 → 09-26): cases
  8067 − 7200 = 867, deaths 3901 − 3475 = 426, ratio **0.491349** [867 × 0.491349 = 426.0 ✓]. The 14-day
  smoothed ratio **fell −2.8%** within-run, and against last week's current window (0.487923) it fell
  **−2.1%**.
- Flow resolved-outcome CFR 10-02 → 10-10 (8 d): deaths **256**, recoveries 2356 − 2213 = **143** →
  256/399 = **0.641604** [399 × 0.641604 = 256.0 ✓], **up sharply from ~0.547** last week — because
  recovery booking collapsed to 143/8 = **17.9/day** from 25.7/day, while death booking held at
  256/8 = **32.0/day** vs 32.57/day. This is an outcome-register signal (§3.4), not a lethality signal.
- Pooled resolved-outcome CFR at 10-10 (known biased **up**) = 4336/(4336 + 2356) = 4336/6692 =
  **0.647937** [6692 × 0.647937 = 4336.0 ✓]. The monotone fall has essentially **stopped**:
  0.6832 → 0.6722 → 0.6704 → 0.6672 → 0.6595 → 0.6483 → **0.6479** (−0.0004 vs −0.0112 the week before).

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.511**, plausible range **[0.480, 0.544]**.
> Placed by the standing rule — just below the L=7 cohort mean, between L=6 and L=7 (prior: L=6 0.50542,
> L=7 0.50931, adopted 0.509; prior-prior: 0.5045 / 0.5083, adopted 0.508). This week L=6 = 0.50658,
> L=7 = 0.51121 → **0.511**. A **+0.4%** move (0.511/0.509 = 1.00393).
> The crude 0.4830, the 8-day incremental 0.4776, the 14-day smoothed 0.4775 and *both* flow estimators
> (0.4761 / 0.4782) sit **below** it; the resolved-outcome readings (0.6416 / 0.6479) sit far above as
> upward-biased bounds. **The range is held at ±6.3% and not narrowed** despite the flow bracket collapsing
> to 0.0021, because the *flow family as a whole* has diverged ~0.03 **below** the cohort family — a larger
> cross-family gap than last week, and the honest expression of that is width, not confidence.
>
> *Why I keep the cohort estimator as the level.* Case incidence accelerated +10.7% this week. Under
> accelerating incidence the contemporaneous flow CFR is biased **down** (the death numerator reflects a
> smaller earlier cohort), and the de-lagged correction only removes that bias if the lag is right. The
> cohort estimator D(T+L)/C(T) is growth-rate-invariant by construction and is the only estimator whose
> internal scatter is near zero this week (L=7 spans 0.00024). It is the arbiter, exactly as in the ten
> prior runs.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 80 days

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

**Sweep clock: 07-22 → 10-10 = 80 days** (9 d to 07-31 + 31 d Aug + 30 d Sep + 10 d Oct) against a visible
inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would now imply
80/16 × 11.40% = **57.0%** of cases and 80/16 × 18.97% = **94.9%** held-but-unprinted
[5.0 × 11.40 = 57.00; 5.0 × 18.97 = 94.85 ✓]. **A 95% held death stock is absurd** against a window whose
largest booking multiple is 1.15× (§3.0). **Signal C therefore contributes direction and metric ordering only
(deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit for the lengthening
clock is retained at −0.004 (§4.1 item 9); it is no longer offset by fresh correction events, because none
occurred this week.

### 3.4 Signal D — within-register death recording (r_A): the stationary no-outcome-share test

Computed **at the anchor**: C = 8978, D = 4336, R = 2356.
- Resolved outcomes = 4336 + 2356 = **6692**; cases with no recorded outcome = 8978 − 6692 = **2286**;
  share = 2286/8978 = **25.462%** [8978 × 0.25 = 2244.5; 2286 − 2244.5 = 41.5; 41.5/8978 = 0.004623 ✓].
- **The three-week improvement has stalled dead flat:** 27.72% (09-16) → 26.73% (09-22) → 25.98% (09-26) →
  25.456% (10-02) → **25.462% (10-10)**, a change of **+0.006 pp**. The no-outcome stock rose
  2149 → 2286 = **+6.4%** in 8 days while cumulative cases rose 8442 → 8978 = **+6.4%** — exactly
  proportional, which is the arithmetic of a stationary share.

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 10-10:

| trailing window (to 10-10) | cases confirmed | share of 8978 | excess over the observed 25.46% |
|---|---|---|---|
| 18 d (09-22 → 10-10) | 8978 − 7820 = 1158 | **12.90%** | **12.56 pp** |
| 21 d (09-19 → 10-10) | 8978 − 7672 = 1306 | **14.55%** | **10.91 pp** |
| 24 d (09-16 → 10-10) | 8978 − 7475 = 1503 | **16.74%** | **8.72 pp** |
| 28 d (09-12 → 10-10) | 8978 − 7200 = 1778 | **19.80%** | **5.66 pp** |
| 31 d (09-09 → 10-10) | 8978 − 6942 = 2036 | **22.68%** | **2.78 pp** |
| **34 d (09-06 → 10-10)** | 8978 − 6686 = **2292** | **25.53%** | **−0.07 pp** (vanishes) |
| 35 d (09-05 → 10-10) | 8978 − 6604 = 2374 | **26.44%** | −0.98 pp (none) |

[8978 × 0.1290 = 1158.2 ✓; × 0.1455 = 1306.3 ✓; × 0.1674 = 1502.9 ✓; × 0.1980 = 1777.6 ✓;
× 0.2268 = 2036.2 ✓; × 0.2553 = 2292.1 ✓; × 0.2644 = 2373.8 ✓]

**The vanishing window moved 25 → 27 → 28 → ~30.5 → ~34 days.** In the last three runs I attributed this
move entirely to the *shape* of the incidence curve (a fixed stock reaches further back when earlier
incidence was higher). That explanation is weaker this week: incidence **rose** +10.7%, which by itself
shortens the window, yet the window lengthened 3.5 days. Decomposing: the boundary date moved
09-01.5 → 09-06 (+4.5 d) while the anchor moved +8 d; cases in 09-01.5…09-06 ≈ 6686 − 6296 = 390 left the
stock while 536 entered, net +146 ≈ the observed +137 ✓. So the stock *is* growing in absolute terms, and the
share only stays flat because cases grew just as fast.

**Supporting quality signals, now mixed-to-adverse** (reversing last week):
- Total outcome booking 10-02 → 10-10 (8 d): deaths 256 (**32.00/day**) + recoveries 143 (**17.88/day**) =
  399 = **49.875/day**, against 09-25 → 10-02 (7 d) 408 = **58.29/day** → **−14.4%**
  [58.29 × 0.85563 = 49.875 ✓], against a **+10.7%** rise in confirmations. The register is clearing work
  **slower** than new work arrives, reversing two weeks of the opposite.
- **The slowdown is almost entirely on the recovery side**: recovery booking fell 25.71 → 17.88/day
  (**−30.5%**) while death booking held 32.57 → 32.00/day (**−1.8%**). Since r_A is about *deaths of
  confirmed cases being recorded*, the directly relevant channel is only mildly worse.
- Pooled resolved-outcome CFR flat (0.6483 → 0.6479); its six-week monotone fall has stopped.

I therefore take the unaccounted bracket as **0–10.0%** (re-widened from 0–9.5%) with a working centre of
**~4.6%** (up from 4.3%), reflecting the stall plus the recovery-booking slowdown, tempered by the fact that
death booking itself held.

Converting to missed deaths (at 10-10, D = 4336), with the share of the truly-lost who died set at 25/33/45%:

| unaccounted share | count (of 8978) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 180 | 25% | 45 | 4336/4381 = **0.990** [4381 − 45 = 4336 ✓] |
| 4.6% | 413 | 33% | 136 | 4336/4472 = **0.970** [4472 × 0.96959 = 4336.0 ✓] |
| 10.0% | 898 | 45% | 404 | 4336/4740 = **0.915** [4740 × 0.91477 = 4336.0 ✓] |

*Cross-check that the register does not force a loss.* At `CFR_obs` = 0.511, expected eventual deaths among
the 8978 confirmed by 10-10 = 8978 × 0.511 = **4588** [8978 × 0.5 = 4489; 8978 × 0.011 = 98.76; sum
= 4587.76 ✓] (recorded 4336 = 94.51%) and expected eventual recoveries = 8978 − 4588 = **4390** (recorded
2356 = 53.67%); pending 252 deaths + 2034 recoveries = **2286** = exactly the observed no-outcome stock
[(4588 − 4336) + (4390 − 2356) = 252 + 2034 = 2286 ✓]. Deaths precede recoveries, so the ordering is
expected; the point is that the aggregate arithmetic is **fully satisfiable with no lost outcomes**, so
within-register loss must be inferred from quality signals rather than forced. **This is the formal guard
the task requires against reading *delay* as underreporting, and it passes exactly at the anchor.**

> **r_A ("within-register death recording") bracket 0.915–0.990, adopted centre 0.958** (prior 0.960,
> bracket 0.919–0.990). Placement rule unchanged from the prior: ~0.011 below the working point
> (0.970 − 0.011 = 0.959) and ~0.006 above the bracket mid-point ((0.915 + 0.990)/2 = 0.9525;
> 0.9525 + 0.006 = 0.9585) → **0.958**. The centre moves **down 0.002** on the stall in the no-outcome share,
> the −14.4% outcome-booking rate against +10.7% confirmations, the 3.5-day lengthening of the vanishing
> window that incidence cannot explain, and the end of the pooled-CFR decline; it moves down only 0.002
> rather than more because **death** booking itself was essentially flat (−1.8%).

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **91 days**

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
both adverse:
- The extrapolation stretch from the July calibration **widened again** to 32.000/24.0 = **1.333×**
  (1.243× last week; 1.172×, 1.396×, 1.797×, 1.600× before that), because the confirmed-death flow kept
  rising while the calibration is frozen in July.
- The channel is 8 days darker still (**91 days**).

> **r_B adopted centre 0.809** (prior 0.811), a second token step back from the midpoint 0.8155, reflecting
> the re-widened stretch and eight more dark days against **no new information** in the channel itself. It
> remains the **widest single input** to the deaths interval (0.690–0.941, span **0.251**), and the single
> largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: the stock jumped, and the per-case ratio turned up again

`national_suspected_cases_in_isolation`. The 10-06 value **1066 is the highest in the entire series** and is
mirror-sourced; 10-07…10-10 (980, 950, 946, 945) are parser-sourced and carry the §1.1 caveat.

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 09-22 | 885 | 416 | **2.127** | 416 × 2.127 = 884.8 ✓ |
| 10-02 (prior anchor) | 846 | 453 | **1.868** | 453 × 1.868 = 846.2 ✓ |
| 10-06 | **1066** | 504 | **2.115** | 504 × 2.115 = 1066.0 ✓ |
| 10-09 | 946 | 472 | **2.004** | 472 × 2.004 = 945.9 ✓ |
| **10-10 (anchor)** | **945** | **455** | **2.077** | 455 × 2.077 = 945.0 ✓ |

Three-point mean at the anchor (10-06, 10-09, 10-10) = (2.115 + 2.004 + 2.077)/3 = 6.196/3 = **2.065**,
against last week's **1.981** → **+4.2%** [1.981 × 1.0424 = 2.065 ✓]. Absolute stock, three-point
(10-08, 10-09, 10-10) = (950 + 946 + 945)/3 = 2841/3 = **947.00**, against last week's 852.33 → **+11.1%**
[852.33 × 1.111 = 946.9 ✓].

**Reading — the bottleneck hypothesis, retired last week, partially revives.** The stock rose **+11.1%**
while 7-day confirmations rose **+10.7%**, so the per-case ratio rose **+4.2%** rather than staying flat.
That is the weak form of the suspects-piling-up signature (suspects accumulating unswabbed, a minority of
whom die before a swab = **permanent** death loss). Three reasons not to make much of it: (i) the stock level
2.065 is inside the band already seen at 09-22 (2.127) and 09-25 (2.208); (ii) the 11.1% is inflated by the
single 1066 spike on 10-06, after which the stock settled at ~945–950; (iii) two of the three stock days are
parser-sourced. The residual debit goes back from −0.001 to **−0.002**.

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 10-02,
453/846 = **0.53546**; 10-06, 504/1066 = **0.47280** [1066 × 0.47280 = 504.0 ✓]; 10-09, 472/946 = **0.49894**
[946 × 0.49894 = 472.0 ✓]; 10-10, 455/945 = **0.48148** [945 × 0.48148 = 455.0 ✓]. Three-point mean
(0.47280 + 0.49894 + 0.48148)/3 = 1.45322/3 = **0.48441**, against 0.53546 at 10-02 → **−9.5%**
[0.53546 × 0.90467 = 0.48442 ✓]. **Last week's +13.9% throughput gain has been given back and more.** This
was the prior's pre-registered test (b) for *raising* the case ratio; it fails decisively (§7).

**The investigation-queue channel is dark for 67 days** (13393 at 08-04). Computing it against the anchor
gives 13393/8978 = 1.492, an **artefact** of a frozen numerator over a growing denominator, which I do not
treat as evidence. Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**;
extrapolated 67 days from 08-04 gives 13393 + 67 × 242.1 = 13393 + 16221 = **29614** (used only for the
feasibility check in §4.4, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the anchor is only **3 days** old, the freshest of the series; the series extended 8 days;
`recovered` and `isolation` are complete daily 10-04 → 10-10; five dated rows carry both primary metrics
(10-04, 10-05, 10-06, 10-09, 10-10); no value was withdrawn or revised; the anchor values are monotone,
smooth and bracketed by the last mirror-verified point.

Negatives — **this is the mirror image of last week's "strongest week of the series"**: the GitHub mirror has
**stalled at 10-06**, so the anchor rests on the **direct parse alone**; that same parser emitted the 4/2
fragment on **six** dates in this run's window (10-01, 10-04, 10-05, 10-06, 10-07, 10-08); **10-03 has no row
at all** and **10-07/10-08 carry no cases or deaths**, breaking the 58-day unbroken run; **no
republication/correction event** fired this week; `suspected deaths` **91 days** dark; `suspected cases` /
investigation queue **67 days** dark.

Net: **mildly adverse**, versus last week's strongly favourable. This argues for giving back most of last
week's median gain on deaths and for **widening** rather than narrowing both intervals.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**. The task lists
community-death share and unsafe burials, contact-follow-up gaps, suspected cases never tested, and
care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps) among the
signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 67 days stale; used for feasibility (§4.4), not magnitude | widen; caps the case low tail |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**.

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | stationary no-outcome-share test at the anchor, bracket 0–10.0% of cases, working centre 4.6%, × 25–45% dying (§3.4) | r_A ≈ 0.915–0.990, centre **0.958** |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch widened to **1.333×** | r_B ≈ 0.690–0.941, centre **0.809** |
| 1 | anchor only **3 days** old, freshest of the series; series extended 8 days; 5 dated rows with both metrics; no value withdrawn (§1.1, §3.7) | timeliness | **+0.002** |
| 2 | **mirror stalled at 10-06; the anchor is parser-only**, and that parser emitted 4/2 fragments on six dates in the window (§1.1) | redundancy that licensed last week's narrowing is gone; values smooth and bracketed, so no level correction | **−0.004** |
| 3 | **10-03 missing entirely; 10-07 and 10-08 blank on cases and deaths**; the 58-day unbroken run is broken (§1.1) | publication gaps at the primary metrics | **−0.002** |
| 4 | no-outcome share **stalled** at 25.46%; outcome booking **−14.4%** against confirmations **+10.7%**; vanishing window 30.5 → 34 d when rising incidence should have shortened it; pooled resolved-outcome CFR flat. Death booking itself only −1.8% (§3.4) | outcome recording stopped improving; the damage is mostly on the recovery side | **−0.004** (reverses last week's +0.005) |
| 5 | isolation stock **+11.1%**, per-case ratio **+4.2%** (1.981 → 2.065), throughput **−9.5%** (§3.6) | weak-form bottleneck signature revives | **−0.002** (was −0.001) |
| 6 | deaths grew **+3.7%** vs cases **+10.7%**; flow CFR fell −6.3%; de-lagged and contemporaneous flow now coincide (§3.1) | deaths no longer outpacing cases; last week's "deaths booked at least as completely as cases" credit lapses, but nothing adverse is demonstrated (a pure-lag model predicts exactly this under case acceleration) | **0.000** (credit withdrawn) |
| 7 | L-scan drifted up a near-constant +0.0016 at all three lags; L=6→L=8 spread **0.007898** vs mechanical prediction **0.007619** (§3.2) | lag structure stable for a second week; last week's rejection of lag-lengthening re-confirmed | **+0.001** |
| 8 | suspected-death indicator dark **91 days** (was 83); stretch 1.243× → **1.333×** (§3.5) | weaker death channel, un-narrowable | **−0.003** |
| 9 | harmonisation sweeps: **80 days** since 07-22 (was 72); linear model implies an absurd 94.9% held death stock; no dump in the window (max 1.15×) (§3.3) | direction and metric ordering only | **−0.004** |
| 10 | **no new correction event** this week (`outdated_INSP_reports.csv` unchanged); the three events of the preceding ten days still stand as evidence that part of the gap is backfill (§1.1) | credit renewed at a reduced level | **+0.002** (was +0.003) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**Arithmetic.** Naive independent product of the two measurable channels:
0.958 × 0.809 = **0.775022** [0.958 × 0.8 = 0.766400; 0.958 × 0.009 = 0.008622; sum = 0.775022 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The prior credited that overlap at **+0.041** when channel A's loss centre was 4.0%;
this week the loss centre is 1 − 0.958 = **4.2%**, so the overlap scales up: 0.041 × (4.2/4.0) = 0.04305 →
**+0.043**.
0.775022 + 0.043 = **0.818022**.
Net the directional items:
+0.002 − 0.004 − 0.002 − 0.004 − 0.002 + 0.000 + 0.001 − 0.003 − 0.004 + 0.002 = **−0.014**
[running: 0.002 − 0.004 = −0.002; −0.002 = −0.004; −0.004 = −0.008; −0.002 = −0.010; +0.000 = −0.010;
+0.001 = −0.009; −0.003 = −0.012; −0.004 = −0.016; +0.002 = −0.014 ✓].
0.818022 − 0.014 = **0.804022**.

**Rounding judgement (named).** The computed value is 0.804. The prior deliberately rounded *down* by 0.0006
(0.82556 → 0.825) because its week carried the largest favourable move of the series. This week is the mirror
case: most of the swing is the **non-repetition of one-off credits** (a restored value, a rejected
hypothesis, a third correction event), not fresh adverse measurement. I therefore apply the same ±0.001
conservatism in the opposite direction and round **toward the prior**, adopting **0.805**. This is a
judgement call; it changes the deaths factor by 0.002 and no quantile ordering.

> **DRC deaths: reporting rate r_d median 0.805; 90% [0.633, 0.925].** Factor median **1.24**, 90%
> [1.08, 1.58]. (Prior 0.825 / 1.21, 90% [0.660, 0.940].) **−0.020** on the median: r_A −0.002, r_B −0.002
> (product effect −0.0036), overlap +0.002, and the net directional swung from **+0.006 to −0.014** — the
> whole of which is the reversal of last week's favourable items (mirror corroboration at the anchor,
> improving outcome recording, a fresh correction event, deaths outpacing cases) plus two genuinely new
> adverse findings (the 10-03/10-07/10-08 publication gaps and the revived weak-form bottleneck).
> Interval widths **widen**: 90% width 0.280 → **0.292**, with the **low tail 0.172 kept longer than the high
> tail 0.120** for the unmeasurable channels of §3.8. The widening is the prior's own pre-registered
> response (test c, §7) to the parser-vs-mirror conflict persisting — and the situation is worse than that
> test contemplated, because the mirror itself stalled. The high tail is checked against the joint-accounting
> floor in §4.4, where it is **not** binding this week.

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.511** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested). Same virus, same outbreak, near-complete
  ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**, never as an
  estimate.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.511**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d — how much better cases are ascertained
relative to deaths. The prior held it at **0.727** for two runs.

| direction | evidence this week | strength |
|---|---|---|
| **up** (cases better relative to deaths — a *widening* net) | 3-point 7-day flow CFR **−6.3%** (0.50784 → 0.47608); 14-day smoothed **−2.8%** within-run and −2.1% across runs; crude drift negative a second week (−0.0000425/day); cases accelerated **+10.7%** vs deaths **+3.7%**; isolation stock **+11.1%** (more suspects pulled in) | **weak once corrected**: under accelerating case incidence every one of these flow readings is mechanically biased *down*. The acceleration is the cause, not evidence about the net. |
| **down** (cases worse) | the lag-invariant cohort L-scan drifted **up** at all three lags (L=7 0.50931 → **0.51121**, +0.37%), the second consecutive weekly rise; throughput per unit of isolation stock **−9.5%**; suspects per confirmed case **+4.2%**; two days with no case publication at all | **moderate**: the cohort estimator is the only growth-invariant one, and its internal scatter this week is 0.00024 |
| **neutral** | pooled resolved-outcome CFR flat (0.6483 → 0.6479) | no information |

> **Judgement: cut the ratio by one notch, 0.727 → 0.726.** Reasoning, named explicitly:
> (i) **Both of the prior's pre-registered tests failed** (§7): test (a) required the 7-day flow CFR above
> 0.52 — it fell to 0.476; test (b) required throughput above ~0.55 with a flat stock — throughput fell to
> 0.484 and the stock rose 11.1%. Neither licenses a move.
> (ii) But `CFR_obs` itself rose (0.509 → 0.511). `p_true` is a slow-moving population quantity — it can
> drift with treatment access and the infected age/comorbidity mix, but not materially in eight days.
> Holding the **ratio** fixed while CFR_obs rises forces p_true up by the same 0.4%, which is the less
> plausible of the two options; holding **p_true** fixed instead would put the ratio at
> 0.3700/0.511 = **0.724070**.
> (iii) I pass through **half** that move, because `CFR_obs` carries ±6.3% measurement uncertainty and the
> cohort rise (+0.37%) is well inside its own noise: ratio = (0.727 + 0.724)/2 = 0.7255 → **0.726**.
> This is deliberately the smallest non-zero step available at 3 dp. I refuse the much larger move the flow
> CFRs would suggest, for exactly the reason the prior withdrew a nudge two runs ago: a −6.3% flow-CFR move
> in a week when cases accelerated +10.7% is a growth artefact, not an ascertainment finding.

p_true = CFR_obs × ratio = 0.511 × 0.726 = **0.370986 ≈ 0.3710**
[0.5 × 0.726 = 0.363000; 0.011 × 0.726 = 0.007986; sum = 0.370986 ✓]. (Prior 0.3700 — a +0.27% drift over
eight days, which is the point of the half-pass-through rule.)

r_c = r_d × ratio = 0.805 × 0.726 = **0.584430**
[0.8 × 0.726 = 0.580800; 0.005 × 0.726 = 0.003630; sum = 0.584430 ✓].
Equivalently via the identity: r_c = 0.805 × 0.3710 / 0.511 = 0.298655/0.511 = **0.584452**
[0.805 × 0.3710 = 0.298655; 0.511 × 0.584452 = 0.298655 ✓]. Agreement to 4 dp. Adopted **r_c = 0.584**.

Sensitivity to `p_true`, holding r_d = 0.805 and CFR_obs = 0.511:

| p_true | r_c = 0.805·p_true/0.511 | factor |
|---|---|---|
| 0.30 | 0.241500/0.511 = **0.473** | 2.12 |
| 0.35 | 0.281750/0.511 = **0.551** | 1.81 |
| **0.3710** | **0.584** | **1.71** |
| 0.45 | 0.362250/0.511 = **0.709** | 1.41 |
| 0.511 | **0.805** | 1.24 |

[0.511 × 0.4726 = 0.241499 ✓; 0.511 × 0.55137 = 0.281750 ✓; 0.511 × 0.70890 = 0.362248 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.805 and p_true = 0.3710 (numerator 0.298655):
CFR_obs = 0.480 → r_c = 0.298655/0.480 = **0.622** (factor 1.61); CFR_obs = 0.544 → r_c = **0.549**
(factor 1.82). [0.480 × 0.62220 = 0.298656 ✓; 0.544 × 0.54900 = 0.298656 ✓]

Adopted median **r_c = 0.584** — a care/access multiplier of 0.3710/0.100 = **3.71×** over the Uganda
benchmark CFR (was 3.70×), and 0.3710/0.511 = **0.726** of DRC's own confirmed-case CFR. Both sit strictly
inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.584; 90% [0.381, 0.787].** Factor median **1.71**, 90%
> [1.27, 2.62]. (Prior 0.600 / 1.67, 90% [0.403, 0.797].) The **−0.016** on the median is **almost entirely**
> r_d's −0.020 flowing through the ratio (0.805 × 0.726 = 0.5844 vs 0.825 × 0.727 = 0.5998); the ratio's own
> one-notch cut contributes only −0.0008 of it. 90% width 0.394 → **0.406**, kept symmetric: the dominant
> uncertainty — `p_true` between two bracketing in-repo anchors — is roughly symmetric in r_c space; the
> unmeasured downward channels of §3.8 set the *width*, and the low tail is separately capped by the
> queue-feasibility check (§4.4). The widening (+0.012) is slightly larger than the deaths widening (+0.012
> in absolute terms, smaller in relative terms) and is driven by the same corroboration loss plus the fact
> that the flow and cohort CFR families diverged by ~0.03 this week.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy). The system retrospectively recovers missed deaths — three demonstrations in the
ten days before this week — and it does **not** retrospectively recover missed mild cases. Hence r_d > r_c by
a wide margin throughout.

This week: **r_d − r_c = 0.805 − 0.584 = 0.221** (was 0.225), i.e. the metric gap narrowed marginally, and
r_d/r_c = 0.805/0.584 = **1.37843** = CFR_obs/p_true = 0.511/0.3710 = **1.37736** [0.3710 × 1.37736 = 0.51100
✓; the 0.07% discrepancy is the 3-dp rounding of r_c ✓]. The gap narrowed only because the ratio was cut one
notch; essentially the whole of this week's movement is a level shift applied to both metrics.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic, so it is
left-skewed (tails 0.172/0.120); the cases distribution rests on a single unmeasurable parameter (`p_true`)
that is symmetric between its two in-repo anchors, so it is symmetric (tails 0.203/0.203) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 8978, D_rep = 4336.

- **At the medians:** C_true = 8978/0.584 = **15373** [0.584 × 15373 = 8977.8 ✓]; M_c = 15373 − 8978 =
  **6395**. D_true = 4336/0.805 = **5386** [0.805 × 5386 = 4335.7 ✓], missed deaths = 1050. With
  r_A = 0.958, U = 4336(1/0.958 − 1) = 4336 × 0.0438413 = **190** [4336/0.958 = 4526; 4526 − 4336 = 190 ✓],
  leaving 1050 − 190 = 860 deaths among 6395 missed cases → **p_m = 860/6395 = 0.1345**
  [6395 × 0.1345 = 860.1 ✓]. A ~13.5% fatality among a never-detected stratum (mostly mild survivors plus a
  minority of unswabbed community deaths) is coherent and sits above the Uganda treated-cohort 0.100. Prior
  runs: 0.137, 0.130, 0.128, 0.128, 0.1235 — **0.1345 is squarely in family.**
- **At the pessimistic tail** (r_c 0.381, r_d 0.633, r_A 0.915): C_true = 8978/0.381 = **23565**
  [0.381 × 23565 = 8978.3 ✓], M_c = **14587**; D_true = 4336/0.633 = **6850** [0.633 × 6850 = 4336.1 ✓],
  missed deaths 2514; U = 4336 × (0.085/0.915) = 4336 × 0.092896 = **403** [4336/0.915 = 4739;
  4739 − 4336 = 403 ✓], leaving 2111/14587 → p_m = **0.1447** [14587 × 0.1447 = 2110.7 ✓]. Coherent.
- **At the optimistic tail** (r_c 0.787, r_d 0.925, r_A 0.990): C_true = 8978/0.787 = **11408**
  [0.787 × 11408 = 8978.1 ✓], M_c = **2430**; D_true = 4336/0.925 = **4688** [0.925 × 4688 = 4336.4 ✓],
  missed deaths 352; U = 4336 × (0.010/0.990) = 4336 × 0.010101 = **44**, leaving 308/2430 →
  p_m = **0.1268** [2430 × 0.1268 = 308.1 ✓]. **Comfortably above the in-repo floor 0.100.**
  *Where would the floor bind?* At r_d = 0.945 with the same r_c and r_A: D_true = 4336/0.945 = 4588,
  missed 252, minus U 44 = 208, p_m = 208/2430 = **0.0856** — below the floor. At r_d = 0.936:
  D_true = 4632, missed 296, −44 = 252, p_m = 252/2430 = **0.1037** — just above. So the binding point is
  r_d hi90 ≈ **0.936**, and this week's 0.925 sits inside it with margin. **Unlike last week, the floor is
  not what sets the deaths high tail**; the high tail is set by §4.1's evidence directly.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 5386/15373 = **0.350351**
  [15373 × 0.350351 = 5386.0 ✓]; multiplied by the censoring ratio CFR_obs/crude = 0.511/0.482958 =
  **1.058063** [0.482958 × 1.058063 = 0.511000 ✓] gives 0.350351 × 1.058063 = **0.370693**
  [0.350351 + 0.350351×0.058063 = 0.350351 + 0.020341 = 0.370692 ✓] ≈ the adopted p_true **0.3710** (to
  0.0003, the 3-dp rounding of the medians) ✓. The corrected totals and the CFR-gap identity are mutually
  consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 6395 missed cases against the
  last *published* queue of 13393 (08-04) = **47.8%**; against the extrapolated queue at the anchor
  (29614, §3.6) = **21.6%** [29614 × 0.216 = 6396.6 ✓]. At the 5th percentile (r_c 0.381):
  14587/29614 = **49.3%** [29614 × 0.4926 = 14589 ✓]; at the 95th (r_c 0.787): 2430/29614 = **8.2%**.
  Roughly a fifth of a pool under active investigation being genuine unconfirmed Ebola is plausible; **half
  is a real stretch — which is exactly why lo90 sits at 0.381 and not lower**, even in a week when every
  other consideration argued for widening. The largest group of missed cases (mild infections that never
  generate an alert) never enters the pool at all, which is what makes the median feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.805; lower tail 0.172 → σ_L = 0.172/1.6449 = **0.1045657**
[1.6449 × 0.1045657 = 0.172000 ✓]; upper tail 0.120 → σ_U = 0.120/1.6449 = **0.0729529**
[1.6449 × 0.0729529 = 0.120000 ✓].

Lower offsets (subtracted from 0.805), each worked by hand:
- 1.2816 σ_L = 0.1045657 + 0.1045657×0.28 (=0.0292784) + 0.1045657×0.0016 (=0.0001673) = **0.1340114**
  → 0.805 − 0.134011 = 0.670989 → **0.671**
- 1.0364 σ_L = 0.1045657 + 0.1045657×0.0364 (=0.0038062) = **0.1083719** → 0.696628 → **0.697**
- 0.8416 σ_L = 0.0836526 + 0.0041826 + 0.0001673 = **0.0880025** → 0.716997 → **0.717**
- 0.6745 σ_L = 0.0627394 + 0.0073196 + 0.0004705 = **0.0705295** → 0.734470 → **0.734**
- 0.5244 σ_L = 0.0522829 + 0.0020913 + 0.0004183 + 0.0000418 = **0.0548343** → 0.750166 → **0.750**
- 0.3853 σ_L = 0.0397350 + 0.0005542 = **0.0402892** → 0.764711 → **0.765**
- 0.2533 σ_L = 0.0261414 + 0.0003451 = **0.0264865** → 0.778513 → **0.779**
- 0.1257 σ_L = 0.0125479 + 0.0005960 = **0.0131439** → 0.791856 → **0.792**

Upper offsets (added to 0.805):
- 0.1257 σ_U = 0.0087543 + 0.0004158 = **0.0091701** → 0.814170 → **0.814**
- 0.2533 σ_U = 0.0182382 + 0.0002407 = **0.0184789** → 0.823479 → **0.823**
- 0.3853 σ_U = 0.0277221 + 0.0003867 = **0.0281088** → 0.833109 → **0.833**
- 0.5244 σ_U = 0.0364765 + 0.0014591 + 0.0002918 + 0.0000292 = **0.0382566** → 0.843257 → **0.843**
- 0.6745 σ_U = 0.0437717 + 0.0051067 + 0.0003283 = **0.0492067** → 0.854207 → **0.854**
- 0.8416 σ_U = 0.0583623 + 0.0029181 + 0.0001167 = **0.0613971** → 0.866397 → **0.866**
- 1.0364 σ_U = 0.0729529 + 0.0026555 = **0.0756084** → 0.880608 → **0.881**
- 1.2816 σ_U = 0.0729529 + 0.0204268 + 0.0001167 = **0.0934964** → 0.898496 → **0.898**

**Cases:** m = 0.584, symmetric with tail 0.203 → σ = 0.203/1.6449 = **0.1234116**
[1.6449 × 0.1234116 = 0.203000 ✓]. Offsets and the resulting lo/hi pairs:
- 1.2816σ = 0.1234116 + 0.0345552 + 0.0001975 = **0.1581643** → 0.425836 / 0.742164 → **0.426 / 0.742**
- 1.0364σ = 0.1234116 + 0.0044922 = **0.1279038** → 0.456096 / 0.711904 → **0.456 / 0.712**
- 0.8416σ = 0.0987293 + 0.0049365 + 0.0001975 = **0.1038633** → 0.480137 / 0.687863 → **0.480 / 0.688**
- 0.6745σ = 0.0740470 + 0.0086388 + 0.0005554 = **0.0832412** → 0.500759 / 0.667241 → **0.501 / 0.667**
- 0.5244σ = 0.0617058 + 0.0024682 + 0.0004936 + 0.0000494 = **0.0647170** → 0.519283 / 0.648717 →
  **0.519 / 0.649**
- 0.3853σ = 0.0468964 + 0.0006541 = **0.0475505** → 0.536450 / 0.631550 → **0.536 / 0.632**
- 0.2533σ = 0.0308529 + 0.0004073 = **0.0312602** → 0.552740 / 0.615260 → **0.553 / 0.615**
- 0.1257σ = 0.0148094 + 0.0007034 = **0.0155128** → 0.568487 / 0.599513 → **0.568 / 0.600**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.925 = 1.08108 → 1.08; 1/0.898 = 1.11359 →
1.11; 1/0.881 = 1.13507 → 1.14; 1/0.866 = 1.15473 → 1.15; 1/0.854 = 1.17096 → 1.17; 1/0.843 = 1.18624 →
1.19; 1/0.833 = 1.20048 → 1.20; 1/0.823 = 1.21507 → 1.22; 1/0.814 = 1.22850 → 1.23; 1/0.805 = 1.24224 →
1.24; 1/0.792 = 1.26263 → 1.26; 1/0.779 = 1.28370 → 1.28; 1/0.765 = 1.30719 → 1.31; 1/0.750 = 1.33333 →
1.33; 1/0.734 = 1.36240 → 1.36; 1/0.717 = 1.39470 → 1.39; 1/0.697 = 1.43472 → 1.43; 1/0.671 = 1.49031 →
1.49; 1/0.633 = 1.57978 → 1.58.
**Cases**: 1/0.787 = 1.27065 → 1.27; 1/0.742 = 1.34771 → 1.35; 1/0.712 = 1.40449 → 1.40; 1/0.688 = 1.45349
→ 1.45; 1/0.667 = 1.49925 → 1.50; 1/0.649 = 1.54083 → 1.54; 1/0.632 = 1.58228 → 1.58; 1/0.615 = 1.62602 →
1.63; 1/0.600 = 1.66667 → 1.67; 1/0.584 = 1.71233 → 1.71; 1/0.568 = 1.76056 → 1.76; 1/0.553 = 1.80832 →
1.81; 1/0.536 = 1.86567 → 1.87; 1/0.519 = 1.92678 → 1.93; 1/0.501 = 1.99601 → 2.00; 1/0.480 = 2.08333 →
2.08; 1/0.456 = 2.19298 → 2.19; 1/0.426 = 2.34742 → 2.35; 1/0.381 = 2.62467 → 2.62.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 8978 / 0.584 = **~15,373** (90%: 8978/0.787 = **11,408** to 8978/0.381 = **23,565**)
- **Deaths:** 4336 / 0.805 = **~5,386** (90%: 4336/0.925 = **4,688** to 4336/0.633 = **6,850**)
- Implied crude (still right-censored) true CFR = 5386/15373 = **0.3504**; de-censored × 1.058063 =
  **0.3707** ≈ `p_true` **0.3710** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians. The clearest instance this week: the 10-03 missing row and the 10-07/10-08 blanks are
  almost certainly **delay** (the mirror will reach those dates), which is why they earn only a small
  −0.002 pipeline-quality debit here rather than a large one — they are a late-reporting phenomenon.
- **The §3.4 no-outcome stock (2286 cases, 25.46%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (252 deaths + 2034 recoveries), so delay is not read as underreporting anywhere in this file.
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08) are parse fragments, not data points.** They were
  correctly dropped by the combiner; the identical fragment appears on four dates where the mirror
  contradicts it outright (10-01, 10-04, 10-05, 10-06). They are used here only as evidence about pipeline
  quality.
- **The anchor's parser-only provenance is a resilience finding, not an accuracy finding.** The values are
  monotone, smooth and bracketed by the mirror-verified 10-06; they are carried as a −0.004 debit and as
  interval width, not as a level correction.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (94.9% of the death stock held at 80 days) is
  not credible against a window whose largest booking multiple is 1.15×.
- Nothing here is a forecast of counts, of the epidemic regime (the +10.7% case and +3.7% death moves in
  §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-10-06_v2 prior, and why

**Scoring the prior's four explicit stated tests.** The prior's §8 item 12 posed four tests; this week's data
resolves all four.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the cohort L=6 CFR stays in 0.503–0.508 while the 7-day flow CFR stays above 0.52, the 'narrowing net' reading strengthens and the ratio should be cut below 0.727." | **Half-triggered, so not acted on as stated.** L=6 = **0.50658** — inside 0.503–0.508 ✓. But the 7-day flow CFR **fell to 0.47608**, far below the 0.52 threshold ✗. | **Test fails.** No cut on this ground. The one-notch ratio cut I did make (§4.2) rests on a different and explicitly stated argument — holding `p_true` roughly constant against a rising `CFR_obs` — not on this test. |
| **(b)** "If confirmations per unit of isolation stock keeps rising above ~0.55 with a flat stock, the case throughput gain is real and the ratio should be raised instead." | **Decisively fails.** Throughput **fell** 0.53546 → **0.48441** (−9.5%), and the stock **rose +11.1%**, not flat. Last week's +13.9% gain was given back and more. | **No raise.** The prior's own warning that it would not take a single week's throughput gain as licence is vindicated — the gain did not persist. |
| **(c)** "If the parser-vs-mirror conflict on cases/deaths persists into the next sitrep series, treat the fallback channel as dead for the primary metrics and widen both intervals by ~0.005 rather than narrowing further." | **Triggers, and worse than contemplated.** The conflict persisted on **10-01, 10-04, 10-05, 10-06** (parser = 4/2 every time) and recurred unopposed on 10-07/10-08. **And the mirror itself stalled at 10-06**, so the "dead" channel is now the *only* channel at the anchor. | **Intervals widened**, by more than the ~0.005 the test specified: deaths 90% width 0.280 → **0.292**, cases 0.394 → **0.406** (≈0.006 per tail each). A −0.004 median debit is also taken on r_d (§4.1 item 2). |
| **(d)** "If the no-outcome share falls below ~24%, r_A should go to ~0.965." | **Fails — the share did not fall at all** (25.456% → 25.462%, +0.006 pp), and the outcome-booking rate fell −14.4%. | **r_A moved the other way**, 0.960 → **0.958**, with the bracket re-widened to 0.915–0.990. |

**Three of last week's four favourable findings did not survive the week**, and the fourth (the rejected
lag-lengthening hypothesis) was re-confirmed and is now settled. Of last week's +0.006 net directional push,
+0.007 was composed of items that were explicitly one-off resolutions (a restored value, a confirmed parse
artefact, a rejected hypothesis, a third correction event); none recurred.

| quantity | prior (anchor 2026-10-02) | this run (anchor 2026-10-10) | dominant reason |
|---|---|---|---|
| Anchor | 10-02, 8442 / 4080, 4 days old, **fully mirror-corroborated** (all four indicators) | **10-10, 8978 / 4336**, 3 days old, **parser-only** (mirror stalled at 10-06) | Series extended 8 days; corroboration lost at the anchor |
| Data-quality regime | 58 consecutive days cases+deaths; 09-16 restored; 09-23…09-25 repaired; 2 republications in 9 days | **10-03 missing; 10-07/10-08 blank on cases+deaths; mirror stalled; parser fragments on 6 dates; no correction event** | The run is broken; redundancy gone; correction machinery quiet |
| Epidemic regime (as ascertainment evidence only) | cases +8.2%, deaths +16.3% | **cases +10.7%, deaths +3.7%** — cases now lead | Flips which flow estimators are biased which way (§3.1, §4.2) |
| DRC `CFR_obs` | 0.509, range [0.478, 0.542] | **0.511**, range **[0.480, 0.544]** | L-scan drifted up a uniform ~+0.0016 (L=7 0.50931 → **0.51121**, internal scatter only 0.00024); range held at ±6.3%, not narrowed, because the flow family diverged ~0.03 *below* the cohort family |
| Flow-vs-de-lagged bracket | 0.0595, de-lagged above | **0.00214**, the two coincide (0.47608 / 0.47822) | Steady growth collapses the bracket — but both now sit below the cohort estimator |
| DRC r_A | 0.960, bracket 0.919–0.990 | **0.958**, bracket **0.915–0.990** | No-outcome share **stalled** (25.456% → 25.462%); outcome booking −14.4% vs confirmations +10.7%; vanishing window 30.5 → 34 d; pooled resolved-outcome flat. Death booking only −1.8%, which caps the debit |
| DRC r_B | 0.811 | **0.809** | July-calibration stretch widened 1.243× → **1.333×**; 8 more dark days (**91**) |
| Net directional push on r_d | +0.006 | **−0.014** | Last week's one-off credits lapsed; mirror stalled at the anchor; publication gaps; outcome-recording stall; weak-form bottleneck revived |
| DRC deaths r_d | 0.825 (1.21), 90% [0.660, 0.940] | **0.805 (1.24), 90% [0.633, 0.925]** | 0.958 × 0.809 + 0.043 = 0.818022; net directional −0.014 → 0.804022, rounded **up** to 0.805 (§4.1 rounding judgement) |
| DRC cases r_c | 0.600 (1.67), 90% [0.403, 0.797] | **0.584 (1.71), 90% [0.381, 0.787]** | Identity r_c = r_d × ratio with the **ratio cut one notch to 0.726**: −0.020 from r_d, −0.0008 from the ratio. p_true 0.3700 → **0.3710** |
| Metric gap | r_d − r_c = 0.225 | **0.221** (r_d/r_c = **1.378**) | Marginally narrower, from the one-notch ratio cut |
| Intervals | cases 90% width 0.394; deaths 0.280 | **cases 0.406; deaths 0.292** | Pre-registered widening (test c) fired; corroboration lost; CFR families diverged. Deaths high tail 0.120 is **not** floor-bound this week (binding point ≈ 0.936, §4.4) |
| Dark-channel clocks | suspected deaths 83 d; queue 59 d; sweep 72 d | **91 d / 67 d / 80 d** | Eight more days on each |
| p_m (joint-accounting coherence) | 0.1235 | **0.1345** | In family with 0.137, 0.130, 0.128, 0.128 |

**Were the prior's intervals right?** This week's medians sit comfortably inside last week's 90% intervals
(deaths 0.805 ∈ [0.660, 0.940] — roughly the 42nd percentile of the prior distribution; cases
0.584 ∈ [0.403, 0.797] — roughly the 45th). For a nowcast of a slowly-evolving structural quantity that is
the right behaviour: new evidence should move the median within the prior's bulk, not outside it. Note that
last week's medians were likewise at the 54th/53rd percentiles of *their* prior — so the two-week net
movement in r_d is 0.815 → 0.825 → 0.805, i.e. a round trip plus −0.010. That oscillation is itself a
caution: the prior over-moved on one-off credits, and this file's rounding judgement (§4.1) is designed to
damp the correction rather than over-move in the opposite direction.

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the eleven prior runs, so the series
remains directly comparable. One diagnostic was added: the explicit **half-pass-through rule** for
translating a move in `CFR_obs` into a move in the ratio (§4.2), which replaces the previous binary
hold-or-move judgement with a stated, reproducible convention. No diagnostic was removed.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.511).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.12; p_true = 0.45 → factor 1.41. The
   implied 90% band on p_true from my paired tails is 0.511 × (0.381/0.633) = **0.308** to
   0.511 × (0.787/0.925) = **0.435** [0.381/0.633 = 0.601896 ✓; 0.787/0.925 = 0.850811 ✓]; its lower edge
   sits above the Uganda benchmark's plausible upper range, so the two in-repo anchors are contiguous but
   not overlapping — the same mild tension flagged in every prior run.
2. **The anchor has no second channel.** The mirror stalled at 10-06; 8978/4336 rests entirely on the direct
   INSP sitrep parse (N°149), and that same parser produced nonsense (4/2) on six dates in this run's window.
   I accept it because it is monotone, smooth and bracketed by the mirror-verified 10-06, but if the next
   run's mirror reveals a different 10-10, every level in this file shifts. **This is the largest new risk.**
3. **The flow and cohort CFR families diverged by ~0.03 this week** (flow 0.476–0.478 vs cohort
   0.5066–0.5145). I attribute the divergence to the mechanical downward bias of flow estimators under
   +10.7% case acceleration and take the growth-invariant cohort estimator for the level. A reader who
   weights the flow family instead would put `CFR_obs` near 0.48, which via §4.2's sensitivity table raises
   r_c to ~0.622 (factor 1.61) — a materially more optimistic case row. This is the largest *judgement* risk.
4. **The ratio cut is a convention, not a measurement.** The half-pass-through rule (§4.2) is new this week
   and deliberately small (0.727 → 0.726). Full pass-through would give 0.724 (r_c = 0.583); no
   pass-through would give 0.727 (r_c = 0.585). The whole range is within 0.002 of r_c, so this convention
   is not load-bearing — but it will matter if `CFR_obs` keeps drifting up.
5. **r_A rests on an unobserved quantity, and its test is no longer cleanly incidence-corrected.** The
   stationary test needs the mean confirmation→outcome-recording lag, which the repo does not report; at
   18 days it implies 12.6% unaccounted, at 24 days 8.7%, at ~34 days none — and the "none" threshold moved
   25 → 27 → 28 → ~30.5 → **~34** days. The previous four moves were explicable by the incidence curve's
   shape; **this week's +3.5 days is not**, because incidence rose. That single unknown spans
   r_A ≈ 0.915–0.990.
6. **Recovery booking collapsed −30.5% while death booking held −1.8%.** If this is a reporting artefact it
   will reverse; if it is a real register slowdown that spreads to deaths, r_A should fall further next week.
   The repo cannot distinguish the two.
7. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**67** days); suspected deaths stop at 07-11 (**91** days). The queue figure used in §4.4's feasibility
   check (29614) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   49.3% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower.
8. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
   0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251), has
   not been published for 91 days, and its July calibration became *less* applicable again this week as the
   death flow kept rising (stretch 1.243× → 1.333×).
9. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
   insecure/M23-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
   vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
   by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.172)
   is longer than its high tail (0.120).
10. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.93.
11. **The Uganda benchmark is coarse and 77 days stale** (as-of 2026-07-28; 07-28 → 10-13 = 3 + 31 + 30 + 13
    = 77 days). With n = 20 it gives only a floor for `p_true`, and it is derived from a treated,
    15/20-imported/screen-detected cohort, so it understates community lethality by an unknown amount. It is
    **not binding** this run (the deaths high tail would only hit the p_m ≥ 0.100 floor at r_d ≈ 0.936).
12. **Interpolation of 10-03.** One 7-day window (ending 10-10) and one 7-day isolation ratio use a linearly
    interpolated 10-03 (cases 8523, deaths 4114). Nothing structural depends on it; dropping that window
    changes the 3-point case mean from 477.0 to 488.0 and the 3-point flow CFR from 0.4761 to 0.4702, i.e.
    slightly *strengthens* the direction already taken.
13. **Stated tests for next week.** (a) If the mirror catches up and confirms 8978/4336 at 10-10, give back
    ~+0.004 on r_d and narrow the deaths 90% width back toward 0.280; if it contradicts them, re-derive every
    level. (b) If the L=7 cohort CFR rises above ~0.514 while the flow CFR stays below 0.49, two consecutive
    weeks of cohort drift become a trend and the ratio should be cut to ~0.720 (r_c ≈ 0.58·r_d). (c) If the
    no-outcome share rises above ~26% or the outcome-booking rate falls again, r_A should go to ~0.950.
    (d) If the isolation stock stays above ~1000 with the per-case ratio above ~2.2, the bottleneck reading
    is no longer "weak form" and r_d should take a −0.005 debit rather than −0.002.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.381, max 0.925); `underreporting_rate` ∈ [0,1)
  (min 0.075, max 0.619); `underreporting_factor` ≥ 1 (min 1.08, max 2.62). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.787→0.213, 0.742→0.258, 0.712→0.288, 0.688→0.312, 0.667→0.333, 0.649→0.351,
    0.632→0.368, 0.615→0.385, 0.600→0.400, **0.584→0.416**, 0.568→0.432, 0.553→0.447, 0.536→0.464,
    0.519→0.481, 0.501→0.499, 0.480→0.520, 0.456→0.544, 0.426→0.574, 0.381→0.619 ✓
    r → 1/r (2 dp): 1.27, 1.35, 1.40, 1.45, 1.50, 1.54, 1.58, 1.63, 1.67, **1.71**, 1.76, 1.81, 1.87, 1.93,
    2.00, 2.08, 2.19, 2.35, 2.62 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.925→0.075, 0.898→0.102, 0.881→0.119, 0.866→0.134, 0.854→0.146, 0.843→0.157,
    0.833→0.167, 0.823→0.177, 0.814→0.186, **0.805→0.195**, 0.792→0.208, 0.779→0.221, 0.765→0.235,
    0.750→0.250, 0.734→0.266, 0.717→0.283, 0.697→0.303, 0.671→0.329, 0.633→0.367 ✓
    r → 1/r (2 dp): 1.08, 1.11, 1.14, 1.15, 1.17, 1.19, 1.20, 1.22, 1.23, **1.24**, 1.26, 1.28, 1.31, 1.33,
    1.36, 1.39, 1.43, 1.49, 1.58 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and not mild
  cases; missing cases are mild survivors outside every measured channel. r_d − r_c = 0.221; the interval
  *shapes* also differ (deaths left-skewed on two bounded channels, cases symmetric on one unmeasurable
  parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-10-10 on every row; `forecast_date` = 2026-10-13. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; no other source
  disagrees with it. No external or remembered outbreak number is used; the only CFR benchmark is derived
  in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-10-13.csv` and
  `reasoning/2026-10-13_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were
  read; no laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-protocol
  content was sought, used, restated or reconstructed. The one file that could plausibly have contained
  operational detail (`README_bdbv2026_mobility_data.md`) was checked at the descriptive level only and not
  used. **Pass.**
