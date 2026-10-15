# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-09-29 (pipeline runtime contract; no clock available)
**Information cutoff:** 2026-09-29T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true deaths
(by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including* reports
that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to the
late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only, per this run's instruction. Uganda enters only as an in-repo
*benchmark* for the true-infection CFR (§3.6); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-09-29.csv` (6 data rows = 1 country x 2 metrics x 3 quantities,
full 19-column quantile grid). No `_v2` suffix needed — `forecasts/underreporting/` previously held only
2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15 and 09-22.
**Mounted prior:** none under `prior_forecasts/` this run; per the runtime contract I treat
`forecasts/underreporting/2026-09-22.csv` + `reasoning/2026-09-22_underreporting.md` as the prior. It is a
**prior, not a template**: every number below is re-derived from the data files. §7 states what changed.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (absolute path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus periodic suspected cases, suspected deaths, suspected-in-isolation, suspected-under-investigation; 2026-05-14 -> **2026-09-26** (128 dated rows; 8 new rows 09-19…09-26) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror. Mirror `latest_date` **2026-09-21** for cases **7773**, deaths **3759**, recovered **1935**, isolation **839**. `insp_fallback` = sitrep **N°135 of 26-09-2026** (cases **8067**, deaths **3901**; `grid_indicators_found` = cases + deaths only). New gap fallbacks: **N°129 (09-20)** 7733/3732; **N°131 (09-22)** 7820/3779, recovered 1951, isolation 885; **N°132 (09-23)** 7890/3799, recovered "70", isolation 453; **N°133 (09-24)** 7946/3833, recovered "56", isolation 446; **N°134 (09-25)** 7989/3852, recovered "43", isolation 474. Suspected cases and under-investigation still `latest_date` **2026-08-04** (270 and 13393); `national_cumulative_suspected_deaths` still `latest_date` **2026-07-11**, `latest_value` **91**. `github_parser_conflicts` gains **no** new entry after 2026-09-15 |
| `data/processed/outdated_INSP_reports.csv` | **A fourth row appeared**: `moved_at` **2026-09-26**, `2026-09-22_n131_INSP_report.pdf` (report_date 2026-09-22, number 131) superseded by `2026-09-22_INSP_report.pdf`, new post_url `.../sitrep-n131-mve-bdbv-22-09-2026-2/`. **First republication event in 60 days** (previous newest `moved_at` 2026-07-28). |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, as-of 2026-07-28. Byte-identical to the last five weeks. Used **solely** as the in-repo floor for DRC's true-infection CFR (§3.6). |
| `reasoning/2026-09-22_underreporting.md` | Prior (DRC r_c 0.590 / r_d 0.804), its `CFR_obs` = 0.515, `p_true` = 0.3779, r_A 0.955, r_B 0.808, its method (de-lagged CFR + CFR-gap identity + joint-accounting + queue feasibility), and its **explicit stated tests** (uncertainties #1, #7) which this run can score (§7). |

### 1.1 Data-quality events this week

**Eight new dated rows (09-19 … 09-26), all carrying both estimated metrics.** Current unbroken streak of days
with **both** `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` published:
**09-17 … 09-26 = 10 days**. The anchor is **3 days** before `forecast_date` — the freshest anchor of any run.

**A previously published value was withdrawn.** Last week `2026-09-16` carried deaths **3605** (mirror
`latest_value`). This week the CSV row reads `DRC,2026-09-16,7475,,1798,,,905,` — **deaths blank**. The mirror's
deaths series now has `latest_date` 2026-09-21 and no 09-16 entry, and no sitrep gap-fallback covers 09-16. The
value was neither implausible (3577 on 09-15, 3639 on 09-17 bracket it cleanly) nor in conflict; it simply
disappeared on a refresh. This **breaks the 26-day cases+deaths streak** (08-21…09-15) that ran into last week's
run, and it is direct evidence that published values are not immutable. Adverse, carried in §3.8.

**The `recovered` parse defect migrated and worsened.** Sitreps **N°132 (09-23), N°133 (09-24), N°134 (09-25)**
reported `national_cumulative_recovered_cases` as **70, 56, 43** — impossible against 1951 on 09-22. The
combiner **quarantined** all three (blank in the CSV), correctly. But the *same three sitreps* also reported
`national_suspected_cases_in_isolation` as **453, 446, 474** — roughly half the 885 reported on 09-22 — and
those **were retained** in the CSV, because they are individually plausible values. The mirror has not reached
those dates (isolation `latest_date` 09-21 = 839), so there is **no corroboration**. I therefore treat the
09-23…09-25 isolation values as **unverified** and exclude them from the capacity signal (§3.5), noting the
association with a demonstrably corrupt neighbour field on the same three documents.

**A republication event, the first in 60 days.** `outdated_INSP_reports.csv` gained a row on 2026-09-26: INSP
republished the 09-22 sitrep (N°131) under a new URL. The combiner used the **superseding** file (the gap
fallback's `filename` is `2026-09-22_INSP_report.pdf`, which is the `superseded_by_filename`), so the 09-22
values in the CSV (7820 / 3779 / rec 1951 / iso 885) are the corrected ones. 07-28 -> 09-26 = 3 + 31 + 26 =
**60 days** since the previous republication. This matters for *this* task specifically: it is in-repo evidence
that the national source **does** retrospectively correct the record, which argues that some of the currently
visible gap is recoverable (backfill) rather than permanently lost.

**Dark channels, darker still.**
- `national_cumulative_suspected_cases` / `..._under_investigation`: `latest_date` **2026-08-04** (270, 13393).
  08-04 -> 09-26 = 27 d (Aug 4–31) + 26 d = **53 days** stale (was 45). Eighth consecutive dark week.
- `national_cumulative_suspected_deaths`: last value **91 on 2026-07-11**. 07-11 -> 07-31 = 20 d; + Aug 31 d =
  51; + 09-01…09-26 = 26 d -> **77 days** stale (was 69).
- `recovered` last published **09-22** (1951); `isolation` last *corroborated* **09-21** (839). Every
  outcome-completeness and capacity diagnostic is therefore computed at **09-22**, four days behind the anchor,
  and labelled as such.

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are parser-vs-mirror
rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority disputes. Two standing
resolutions, re-checked and undisturbed: mirror retained on the large majority of conflict dates (parser values
there are obviously corrupt — 05-28 recovered `1000001`, 05-29 deaths `2026`, 06-10 cases `1`, the "7"
recovered defect on 09-13 / 09-15), and `parser_preferred_override` on exactly two dates (2026-08-08 cases
4209->**4294**, deaths 1916->**1960**; 2026-08-25 deaths 2755->**2744**).

**At this week's anchor the two channels do not conflict on the estimated metrics; they are staggered.** The
mirror corroborates cases and deaths through **09-21** (7773 / 3759, identical to the CSV); 09-22…09-26 come
only from the direct sitrep parse (N°131, 132, 133, 134, 135). The overlap is clean and monotone. **Cases and
deaths have never once conflicted between the two channels** — every recorded conflict is on `recovered`,
`suspected_cases` or `isolation`. National-MoH sitrep over aggregator is the rule applied at the anchor.

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|CFR|case.fatality` (case-insensitive) returns **0 matches across 0 files**, re-run this week with the
same pattern as the last three weeks. **There is no external expected-BDBV-CFR band anywhere in this
repository.** The only CFR benchmark applied below is derived **inside the repo** — the fully-resolved
20-case / 2-death Uganda cohort (§3.6) — and it is labelled and treated as highly uncertain (n = 20). **No
remembered or outside number is used anywhere in this file.**

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-09-29 cutoff on which the DRC series reports either
cumulative confirmed cases or deaths = **2026-09-26** (last row of
`data/processed/DRC_numerical_data_daily.csv`; INSP sitrep **N°135**, `insp_fallback` in the metadata).

> **Anchor: 2026-09-26 — confirmed cases C = 8067, confirmed deaths D = 3901.** Three days before
> `forecast_date`. Monotone and smooth from the mirror-corroborated 09-21 (7773 / 3759); no reconstruction and
> no quarantine needed for either estimated metric.

Auxiliary indicators are older and are used only where labelled: `recovered` **1951** and `isolation` **885** at
**2026-09-22**; suspected cases / under-investigation at 2026-08-04; suspected deaths at 2026-07-11.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-09-26):**
- Crude cumulative CFR = 3901 / 8067 = **0.483576**
  [8067 x 0.4835 = 3900.39; 3901 − 3900.39 = 0.61; 0.61/8067 = 0.0000756 -> 0.4835756 ✓]

**Increments since the prior anchor (09-18 -> 09-26, 8 days):** cases **+453** (56.625/day), deaths **+225**
(28.125/day). Incremental CFR = 225/453 = **0.49669** [453 x 0.4967 = 225.0 ✓].
Prior window (09-12 -> 09-18, 6 d) was 69.00 cases/day and 33.50 deaths/day, so **−17.9% on cases and −16.0% on
deaths** per day.

**Daily increments in the new window** (all values published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | isolation |
|---|---|---|---|---|---|---|
| 09-18 (prior anchor) | 7614 | — | 3676 | — | — | — |
| 09-19 | 7672 | +58 | 3699 | +23 | 1879 | 886 |
| 09-20 | 7733 | +61 | 3732 | +33 | — | — |
| 09-21 | 7773 | +40 | 3759 | +27 | 1935 | 839 |
| 09-22 | 7820 | +47 | 3779 | +20 | 1951 | 885 |
| 09-23 | 7890 | +70 | 3799 | +20 | — | *453 (unverified)* |
| 09-24 | 7946 | +56 | 3833 | +34 | — | *446 (unverified)* |
| 09-25 | 7989 | +43 | 3852 | +19 | — | *474 (unverified)* |
| **09-26 (anchor)** | **8067** | **+78** | **3901** | **+49** | — | — |

[Case increments 58+61+40+47+70+56+43+78 = **453** = 8067 − 7614 ✓. Death increments
23+33+27+20+20+34+19+49 = **225** = 3901 − 3676 ✓.
Largest single case day 78/56.625 = **1.377x** the window mean; largest death day 49/28.125 = **1.742x**.
**No reconciliation dump in this window** — compare 07-22's 4.59x (§3.3).]

### 3.1 Signal A — the deceleration continued, and this week **cases fell faster than deaths**

Trailing 7-day increments (cases(T) − cases(T−7), deaths(T) − deaths(T−7)):

| 7-day window ending | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|
| 09-17 | 7541 − 7022 = **519** | 3639 − 3398 = **241** | **0.4644** |
| 09-18 (prior anchor) | 7614 − 7113 = **501** | 3676 − 3437 = **239** | **0.4770** |
| 09-19 | 7672 − 7200 = **472** | 3699 − 3475 = **224** | 224/472 = **0.4746** |
| 09-20 | 7733 − 7258 = **475** | 3732 − 3510 = **222** | 222/475 = **0.4674** |
| 09-21 | 7773 − 7345 = **428** | 3759 − 3545 = **214** | 214/428 = **0.5000** |
| 09-22 | 7820 − 7404 = **416** | 3779 − 3577 = **202** | 202/416 = **0.4856** |
| 09-23 | 7890 − 7475 = **415** | *(09-16 deaths withdrawn)* | — |
| 09-24 | 7946 − 7541 = **405** | 3833 − 3639 = **194** | 194/405 = **0.4790** |
| 09-25 | 7989 − 7614 = **375** | 3852 − 3676 = **176** | 176/375 = **0.4693** |
| **09-26 (anchor)** | 8067 − 7672 = **395** | 3901 − 3699 = **202** | 202/395 = **0.5114** |

[Checks: 472 x 0.4746 = 224.01 ✓; 475 x 0.4674 = 222.0 ✓; 428 x 0.5 = 214 ✓; 416 x 0.4856 = 202.0 ✓;
405 x 0.4790 = 194.0 ✓; 375 x 0.4693 = 175.99 ✓; 395 x 0.5114 = 202.0 ✓. The 09-23 death column is blank
because its T−7 partner is the withdrawn 09-16 value (§1.1) — it is left out rather than reconstructed.]

Three-point means, anchor end vs a week earlier:
- **Cases:** (405 + 375 + 395)/3 = 1175/3 = **391.67/week = 55.95/day**, vs (519 + 501 + 472)/3 = 1492/3 =
  **497.33/week = 71.05/day** -> **−21.3%** (391.67/497.33 = 0.7875).
- **Deaths:** (194 + 176 + 202)/3 = 572/3 = **190.67/week = 27.24/day**, vs (241 + 239 + 224)/3 = 704/3 =
  **234.67/week = 33.52/day** -> **−18.8%** (190.67/234.67 = 0.8125).
- **Incremental CFR:** (0.4790 + 0.4693 + 0.5114)/3 = 1.4597/3 = **0.4866**, vs
  (0.4644 + 0.4770 + 0.4746)/3 = 1.4160/3 = **0.4720** -> **+3.1%** (0.4866/0.4720 = 1.0309).

> **This reverses last week's ordering.** Last week deaths fell 16.6% against cases 12.6% and the apparent CFR
> *fell*; I read that as a possible widening net and nudged the case/death ascertainment ratio **up 0.7%**. This
> week cases fell **21.3%** against deaths **18.8%** and the apparent CFR turned back **up 3.1%**. The
> wider-net hypothesis has now been raised and falsified twice in three weeks (once a fortnight ago, once now).
> That is real information, and it is the main reason the case/death ratio comes back down this week (§3.6).

**Direction-of-bias check (de-lagged flow, deaths in a 7-day window vs cases in the same-length window shifted
back 6 days), under continuing deceleration:**
- deaths 09-19…09-26 (**202**) vs cases 09-13…09-20 (7733 − 7258 = **475**) -> 202/475 = **0.4253**
  [475 x 0.4253 = 202.0 ✓]
- deaths 09-18…09-25 (**176**) vs cases 09-12…09-19 (7672 − 7200 = **472**) -> 176/472 = **0.3729**
  [472 x 0.3729 = 176.0 ✓]

Mean **0.3991**. The *current-flow* apparent CFR is bracketed **[0.399, 0.487]** — a width of **0.088**, against
0.070 last week and 0.014 the week before. Under decelerating incidence the contemporaneous estimator is biased
**up** and the de-lagged flow estimator **down**, and the gap between the two families **widened again**. This
is the single strongest argument for keeping both intervals wide.

### 3.2 Signal B — the confirmation->death-recording **lag appears to have lengthened ~2 days**

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this identity
holds **independently of the growth rate**, which is why prior runs used it for the *level*. Computed at three
lags on the newest data:

| lag | cohorts used | values | mean |
|---|---|---|---|
| **L = 6** | T = 09-15…09-20 | 3759/7404 = 0.50770; 3779/7475 = 0.50555; 3799/7541 = 0.50378; 3833/7614 = 0.50339; 3852/7672 = 0.50209; 3901/7733 = 0.50446 | **0.50449** |
| L = 7 | T = 09-15…09-19 | 3779/7404 = 0.51040; 3799/7475 = 0.50823; 3833/7541 = 0.50829; 3852/7614 = 0.50591; 3901/7672 = 0.50848 | **0.50826** |
| L = 8 | T = 09-14…09-18 | 3779/7345 = 0.51451; 3799/7404 = 0.51310; 3833/7475 = 0.51278; 3852/7541 = 0.51081; 3901/7614 = 0.51235 | **0.51271** |

[L=6 sum: 0.50770+0.50555 = 1.01325; +0.50378 = 1.51703; +0.50339 = 2.02042; +0.50209 = 2.52251;
+0.50446 = 3.02697; /6 = 0.504495 ✓.
L=8 sum: 0.51451+0.51310 = 1.02761; +0.51278 = 1.54039; +0.51081 = 2.05120; +0.51235 = 2.56355; /5 = 0.512710 ✓.
Spot checks: 7404 x 0.5077 = 3759.01 ✓; 7733 x 0.50446 = 3901.0 ✓; 7345 x 0.51451 = 3779.1 ✓.]

> **Method-consistent reading (L = 6, as in all nine prior runs): 0.5045, down −2.0% from last week's 0.5147.
> But at L = 8 the same estimator reads 0.5127 — essentially last week's L = 6 value.** The most parsimonious
> explanation is not a 2% fall in the confirmed-case CFR but a **~2-day lengthening of the confirmation->death
> booking lag**. This is a *new* diagnostic, and it matters for the split this task must make: a longer booking
> lag is primarily a **delay** phenomenon (the late-reporting task's territory, recoverable), not permanent
> loss — but longer lags do raise the chance that some deaths are never booked at all, so it earns a small
> debit on r_d, not a large one (§3.8).

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.48358**; the crude series 09-18…09-26 reads 0.48280, 0.48214, 0.48261, 0.48360, 0.48325,
  0.48153, 0.48238, 0.48217, **0.48358** — oscillating in a band of width **0.0021**, drift
  (0.483576 − 0.482795)/8 = **+0.0000976/day** (last week +0.000026/day). Flat with a marginal upward tilt.
- 8-day incremental **0.49669**.
- **14-day smoothed** 09-12 -> 09-26: cases 8067 − 7200 = **867**, deaths 3901 − 3475 = **426**, ratio
  426/867 = **0.49135** [867 x 0.49135 = 425.90 ✓]. Preceding 14 days (08-29 -> 09-12): cases
  7200 − 6041 = 1159, deaths 3475 − 2911 = 564, ratio **0.48663** [1159 x 0.48663 = 564.0 ✓]. The 14-day
  smoothed ratio **rose +1.0%**, consistent with §3.1's flow reading and *inconsistent* with a genuine CFR fall.
- Flow resolved-outcome CFR (needs `recovered`, so computed to 09-22): week ending 09-22, deaths
  3779 − 3577 = 202, recoveries 1951 − 1776 = 175 -> 202/377 = **0.5358** [377 x 0.5358 = 201.99 ✓]; week
  ending 09-21, deaths 3759 − 3545 = 214, recoveries 1935 − 1753 = 182 -> 214/396 = **0.5404**
  [396 x 0.5404 = 214.0 ✓]. **Down sharply from ~0.63 last week** — recoveries are being booked much faster
  relative to deaths.
- Pooled resolved-outcome CFR at 09-22 (known biased **up**) = 3779/(3779 + 1951) = 3779/5730 = **0.65951**
  [5730 x 0.65951 = 3779.0 ✓], continuing to fall: 0.6832 -> 0.6722 -> 0.6704 -> 0.6672 -> **0.6595**.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.508**, plausible range **[0.470, 0.546]**.
> Placed between the L=6 cohort (0.5045) and the L=7 cohort (0.5083), just above the 8-day incremental
> (0.4967) and the 14-day smoothed (0.4914), and below the L=8 cohort (0.5127); the crude 0.4836 and
> contemporaneous flow 0.4866 sit below as right-censored readings, the de-lagged flow 0.3991 far below as the
> downward-biased extreme under deceleration, and flow/pooled resolved-outcome (0.536 / 0.660) above as upper
> bounds. Prior adopted 0.515 — a **−1.4%** move, deliberately smaller than the raw L=6 move because §3.2
> shows most of that move is lag, not lethality.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only, and the clock is at 66 days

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

**Sweep clock: 07-22 -> 09-26 = 66 days** (9 d to 07-31 + 31 d Aug + 26 d) against a visible inter-sweep
cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would now imply 66/16 x 11.40% =
**47.0%** of cases and 66/16 x 18.97% = **78.3%** held-but-unprinted [4.125 x 11.40 = 47.03;
4.125 x 18.97 = 78.25 ✓]. **A 78% held death stock is flatly incredible** against 10 consecutive smooth,
complete days and a largest daily event of only 1.74x the local mean. **Signal C therefore contributes
direction and metric ordering only (deaths ~1.66x more under-ascertained than cases in depth) and no
magnitude.** A small debit is retained for the lengthening clock (§3.8) — and this week it is **partly offset**
by the republication event (§1.1), which is the first hard in-repo evidence in 60 days that retrospective
correction machinery is still running.

### 3.4 Signal D — within-register death recording (r_A): the stationary no-outcome-share test

Computed at **09-22** (last day with `recovered`): C = 7820, D = 3779, R = 1951.
- Resolved outcomes = 3779 + 1951 = **5730**; cases with no recorded outcome = 7820 − 5730 = **2090**;
  share = 2090/7820 = **26.726%** [7820 x 0.26726 = 2090.0 ✓].
- **This is the headline improvement of the week: 27.72% (09-16) -> 26.73% (09-22), a fall of 0.98 pp.** The
  comparable same-indicator reading at 09-15 was (7404 − 3577 − 1776)/7404 = 2051/7404 = **27.70%**, so the
  fall is not an artefact of which day is chosen.

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last ~(mean
confirmation->outcome-recording lag) days. Cases confirmed in trailing windows to 09-22:

| trailing window (to 09-22) | cases confirmed | share of 7820 | excess over the observed 26.73% |
|---|---|---|---|
| 18 d (09-04 -> 09-22) | 7820 − 6522 = 1298 | **16.60%** | **10.13 pp** |
| 21 d (09-01 -> 09-22) | 7820 − 6250 = 1570 | **20.08%** | **6.65 pp** |
| 24 d (08-29 -> 09-22) | 7820 − 6041 = 1779 | **22.75%** | **3.98 pp** |
| 27 d (08-26 -> 09-22) | 7820 − 5794 = 2026 | **25.91%** | **0.82 pp** |
| 28 d (08-25 -> 09-22) | 7820 − 5713 = 2107 | **26.94%** | **−0.21 pp** (none) |

[7820 x 0.1660 = 1298.1 ✓; x 0.2008 = 1570.3 ✓; x 0.2275 = 1779.1 ✓; x 0.2591 = 2026.2 ✓; x 0.2694 = 2106.7 ✓]

**Incidence-artefact correction, applied as last week.** The window at which the excess vanishes moved 25 d ->
27 d -> **28 d** across three runs, and the 21-day excess rose 4.36 -> 5.23 -> **6.65 pp**. This is
**mechanically caused by the incidence decline** — falling incidence shrinks any fixed trailing-window case
count while the no-outcome stock drains only with a lag — not by deteriorating recording. The artefact-free
reading is the raw no-outcome share, and it **improved**. I therefore take the bracket as **0–10%** (widened on
the low side by the artefact) with a working centre of **~4.8%**.

Converting to missed deaths (at 09-22, D = 3779), with the share of the truly-lost who died set at 25/33/45%:

| unaccounted share | count (of 7820) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 156 | 25% | 39 | 3779/3818 = **0.990** [3818 x 0.98978 = 3779.1 ✓] |
| 4.8% | 375 | 33% | 124 | 3779/3903 = **0.968** [3903 x 0.96823 = 3779.0 ✓] |
| 10.0% | 782 | 45% | 352 | 3779/4131 = **0.915** [4131 x 0.91479 = 3779.0 ✓] |

*Cross-check that the register does not force a loss.* At `CFR_obs` = 0.508, expected eventual deaths among the
7820 confirmed by 09-22 = 7820 x 0.508 = **3973** (recorded 3779 = 95.1%) and expected eventual recoveries =
7820 x 0.492 = **3847** (recorded 1951 = 50.7%); pending 194 deaths + 1896 recoveries = **2090** = exactly the
observed no-outcome stock [194 + 1896 = 2090 ✓]. Deaths precede recoveries, so the ordering is expected; the
point is that the aggregate arithmetic is fully satisfiable with **no** lost outcomes, so within-register loss
must be inferred from quality signals rather than forced.

**Supporting quality signals, all favourable this week:**
- Total outcome booking 09-15 -> 09-22 (7 d): deaths 202 (28.86/day) + recoveries 175 (25.00/day) =
  **53.86/day**, against 09-08 -> 09-15 (7 d): deaths 267 (38.14/day) + recoveries 165 (23.57/day) =
  **61.71/day** -> **−12.7%**, against a **−21.3%** fall in confirmations. The register is draining backlog
  faster than new work arrives.
- Pooled resolved-outcome CFR fell again (0.6672 -> **0.6595**); the flow resolved-outcome CFR fell hard
  (~0.63 -> **0.536**), i.e. recoveries are being closed out.

> **r_A ("within-register death recording") bracket 0.915–0.990, adopted centre 0.957** (prior 0.955). The
> centre moves up 0.002 on the directly observed improvement in the no-outcome share and the outcome-booking
> ratio; the bracket's low end widens 0.926 -> 0.915 on the (artefact-inflated) excess, carried as interval
> width rather than as a median move.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **77 days**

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
pulling opposite ways:
- *Favourable, and now strongly so:* the extrapolation stretch from the July calibration narrowed again to
  28.125/24.0 = **1.172x** (1.396x last week, 1.797x before, 1.600x before that). The current confirmed-death
  flow has decelerated back to within 17% of the flow that prevailed when the channel was last published —
  **the July calibration is more applicable now than at any point since it went dark.**
- *Adverse:* the channel is 8 days darker still (**77 days**).

> **r_B adopted centre 0.812** (prior 0.808), a further small step toward the midpoint 0.8155, licensed by the
> much-narrowed stretch and held back by the lengthening darkness. It remains the **widest single input** to
> the deaths interval (0.690–0.941, a span of 0.251).

### 3.6 Signal F — capacity / isolation: the stock is now **falling in absolute terms**

`national_suspected_cases_in_isolation`, verified values only (09-23…09-25 excluded per §1.1):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 08-20 | 737 | 648 | **1.137** | 648 x 1.1373 = 736.97 ✓ |
| 09-10 | 837 | 586 | **1.428** | 586 x 1.4283 = 836.98 ✓ |
| 09-16 | 905 | 533 | **1.698** | 533 x 1.698 = 905.0 ✓ |
| 09-19 | 886 | 472 | **1.877** | 472 x 1.877 = 886.0 ✓ |
| 09-21 | 839 | 428 | **1.960** | 428 x 1.960 = 838.9 ✓ |
| **09-22 (last verified)** | **885** | **416** | **2.127** | 416 x 2.127 = 884.8 ✓ |

Three-point mean at 09-22 = (1.877 + 1.960 + 2.127)/3 = 5.964/3 = **1.988**, against last week's **1.650** ->
**+20.5%**. **But the absolute stock fell**: mean 09-19/21/22 = (886 + 839 + 885)/3 = 2610/3 = **870.0**,
against last week's 09-13…09-16 mean of (905+938+930+905)/4 = 3678/4 = **919.50** -> **−5.4%**.

**Reading — materially less adverse than last week.** Last week the stock rose 11.1% *in absolute terms* while
confirmations fell, which is the classic signature of a confirmation bottleneck (suspects piling up unswabbed,
some of whom die before a swab = **permanent** death loss). This week the stock **fell** 5.4%; the ratio rises
only because the denominator fell faster. A shrinking suspect stock alongside falling confirmations is more
consistent with a genuinely receding epidemic than with a lab bottleneck. I therefore **halve** last week's
bottleneck debit (§3.8) rather than repeat it.

*Unverified counter-evidence, excluded but disclosed:* if the 09-23…09-25 isolation values (453/446/474) were
real, the ratio would collapse to 453/415 = 1.092, 446/405 = 1.101, 474/375 = 1.264 (mean **1.152**) — below
the 08-20 level. I do not use them, because the three sitreps that carry them also carry a demonstrably corrupt
`recovered` field (70 / 56 / 43, quarantined) and the mirror has not reached those dates. The fact that the two
sub-windows point in opposite directions is itself a reason to **widen**, not to shift.

**The investigation-queue channel is dark for 53 days** (13393 at 08-04). Computing it against the anchor gives
13393/8067 = 1.660, an **artefact** of a frozen numerator over a growing denominator, which I do not treat as
evidence. Last measured queue growth: 12010 (07-25) -> 14673 (08-05) = +2663/11 d = **+242.1/day**;
extrapolated 53 days from 08-04 gives 13393 + 53 x 242.1 = 13393 + 12831 = **26224** (used only for the
feasibility check in §3.8, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: **10 consecutive days (09-17…09-26) with both confirmed cases and confirmed deaths published**,
monotone, no reconstruction; the anchor is only **3 days** old and comes from a numbered national sitrep
(N°135); the mirror corroborates both estimated metrics through 09-21; **cases and deaths have never conflicted
between the two channels**; a **republication event** on 09-26 shows retrospective correction machinery is
still running.
Negatives: the **09-16 deaths value was withdrawn** (§1.1), breaking a 26-day streak and proving published
values are mutable; the parse defect **migrated from `recovered` to a second field** (`isolation`) on three
consecutive sitreps, and unlike `recovered` the suspect isolation values were **retained**; `recovered` is 4
days behind the anchor, suspected cases/queue **53 days** dark, suspected deaths **77 days** dark.

Net: a competent week for the two metrics estimated, with a *new* mutability finding and one *resolved*
interpretive question (the wider-net hypothesis, falsified — §3.1). This licenses a small median move on
deaths and roughly unchanged interval widths.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community[_ ]?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|CFR|case.fatality` (case-insensitive) returns **0 matches in 0 files**. The task lists community-death
share and unsafe burials, contact-follow-up gaps, suspected cases never tested, and care-seeking/access
barriers (distrust, mild presentation, abscondments, insecurity/access gaps) among the signals to triangulate.
For DRC **this repository contains no measurement of any of them.** They are handled by **widening intervals**,
and because they all point the same way (more loss), the deaths distribution keeps a **longer low tail than
high tail**. **Lab turnaround is the single most-missed field**, as it is exactly the quantity that would
separate "wider net" from "confirmation bottleneck" in §3.6. *Suspected cases never tested* is partially
addressable only through the 53-day-stale queue figure, which I use for feasibility only.

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| channel / signal | in-repo basis | implied factor or push |
|---|---|---|
| **A: deaths of confirmed cases never recorded** | stationary no-outcome-share test at 09-22, bracket 0–10% of cases (incidence-artefact corrected), working centre 4.8%, x 25–45% dying (§3.4) | r_A ≈ 0.915–0.990, centre **0.957** |
| **B: deaths of people never confirmed as cases** | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch narrowed to **1.172x** | r_B ≈ 0.690–0.941, centre **0.812** |
| 10 consecutive days with cases+deaths published; anchor only **3 days** old; mirror corroboration to 09-21 — **but the 09-16 deaths value was withdrawn**, breaking a 26-day streak (§1.1, §3.7) | reporting cadence durable, values mutable | **+0.001** |
| no-outcome share **fell** 27.72% -> **26.73%**; pooled resolved-outcome 0.6672 -> **0.6595**; total outcome booking −12.7% against confirmations −21.3% (§3.4) | outcome recording improving, backlog draining | **+0.005** |
| isolation stock **fell 5.4% in absolute terms** (919.5 -> 870.0) while the per-case ratio rose to 1.988; 09-23…09-25 values unverified (§3.6) | bottleneck reading weaker than last week, but unresolved | **−0.002** (halved from −0.004) |
| deaths decelerated **−18.8%** vs cases **−21.3%**; incremental CFR turned back **up +3.1%** (§3.1) | last week's "deaths being under-booked" worry is **not** supported: deaths held up relative to cases | **+0.002** (a credit; was −0.003) |
| **new:** cohort CFR at L=6 fell to 0.5045 but at L=8 reads 0.5127 ≈ last week's L=6 value -> **booking lag lengthened ~2 days** (§3.2) | mostly *delay*, not permanent loss, but long lags raise never-booked risk | **−0.003** |
| suspected-death indicator dark **77 days** (was 69) (§3.5) | weaker death channel, un-narrowable | **−0.003** |
| harmonisation sweeps: **66 days** since 07-22 (was 58); linear model implies an incredible 78.3% held death stock, so demoted to direction only (§3.3) | direction and metric ordering only | **−0.004** |
| **republication event 09-26** (sitrep N°131 re-issued; first in 60 days; combiner used the superseding file) (§1.1) | retrospective correction machinery demonstrably alive -> more of the gap is backfill, less is permanent | **+0.002** |
| parse defect **migrated to `isolation`** on N°132/133/134 while corrupting `recovered`; the isolation values were *retained*, not quarantined (§1.1) | direct-parse channel unreliable on a second auxiliary field | **−0.002** |
| community-death share, unsafe burials, insecurity/M23, lab turnaround, contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**Arithmetic.** Naive independent product of the two measurable channels:
0.957 x 0.812 = **0.777084** [0.957 x 0.8 = 0.765600; 0.957 x 0.012 = 0.011484; sum = 0.777084 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). Prior runs credited that overlap at +0.042 to +0.050; channel A's loss centre is
essentially unchanged (1 − 0.957 = 4.3% vs 4.5%), so I apply **+0.042** again:
0.777084 + 0.042 = **0.819084**.
Net the directional items:
+0.001 + 0.005 − 0.002 + 0.002 − 0.003 − 0.003 − 0.004 + 0.002 − 0.002 = **−0.004**
[running: 0.001+0.005 = 0.006; −0.002 = 0.004; +0.002 = 0.006; −0.003 = 0.003; −0.003 = 0.000; −0.004 = −0.004;
+0.002 = −0.002; −0.002 = −0.004 ✓].
0.819084 − 0.004 = **0.815084 ≈ 0.815**.

> **DRC deaths: reporting rate r_d median 0.815; 90% [0.645, 0.938].** Factor median **1.23**, 90%
> [1.07, 1.55]. (Prior 0.804 / 1.24, 90% [0.638, 0.929].) **+0.011** on the median: r_A +0.002, r_B +0.004, and
> the net directional debit shrank from −0.010 to −0.004 because three of last week's four adverse readings
> reversed (deaths now decelerating *slower* than cases; isolation stock falling absolutely; no-outcome share
> improving) while a republication event arrived on the credit side.
> Interval widths held: 90% width 0.291 -> **0.293**, with the **low tail 0.170 kept longer than the high tail
> 0.123** for the unmeasurable channels of §3.8.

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
relative to deaths. Arguments this week:
- *Down on the ratio (cases worse relative to deaths):* the apparent CFR among confirmed cases turned back
  **up** (+3.1% on the 3-point incremental; crude drift +0.0000976/day vs +0.000026/day last week), and cases
  decelerated **faster** than deaths (−21.3% vs −18.8%). A rising apparent CFR is the textbook signature of a
  **narrowing** net — milder infections dropping out of the denominator. Last week's +0.7% "wider net" nudge is
  therefore **withdrawn**, and this is the second time in three weeks the wider-net reading has had to be
  withdrawn.
- *Up on the ratio:* suspects worked per confirmation rose to **1.988** (+20.5%). But the absolute suspect
  stock **fell 5.4%** (§3.6), so the ratio rise is mostly a denominator effect — a much weaker argument than it
  was last week.
- *Neutral-to-mildly-down:* the 14-day smoothed ratio rose 0.48663 -> 0.49135 (+1.0%), at the scale of noise.

Net: withdraw the +0.7% nudge and take a small further step down, tempered by the isolation-effort
counter-argument: ratio 0.7338 -> **0.727** (−0.9%).

p_true = 0.508 x 0.727 = **0.369316 ≈ 0.3693**
[0.5 x 0.727 = 0.363500; 0.008 x 0.727 = 0.005816; sum = 0.369316 ✓].

r_c = r_d x p_true / CFR_obs = 0.815 x 0.3693 / 0.508:
0.815 x 0.3693 = **0.300980** [0.8 x 0.3693 = 0.295440; 0.015 x 0.3693 = 0.005540; sum = 0.300980 ✓];
0.300980 / 0.508 = **0.592480** [0.508 x 0.5924 = 0.300939; remainder 0.000041/0.508 = 0.0000807 ->
0.5924807 ✓]. Equivalently r_c = r_d x ratio = 0.815 x 0.727 = **0.592505**. Adopted **r_c = 0.592**.

Sensitivity to `p_true`, holding r_d = 0.815 and CFR_obs = 0.508:

| p_true | r_c = 0.815·p_true/0.508 | factor |
|---|---|---|
| 0.30 | 0.24450/0.508 = **0.481** | 2.08 |
| 0.35 | 0.28525/0.508 = **0.562** | 1.78 |
| **0.3693** | **0.592** | **1.69** |
| 0.45 | 0.36675/0.508 = **0.722** | 1.39 |
| 0.508 | **0.815** | 1.23 |

[0.508 x 0.4813 = 0.244500 ✓; 0.508 x 0.5615 = 0.285242 ✓; 0.508 x 0.7219 = 0.366725 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.815 and p_true = 0.3693 (numerator 0.300980):
CFR_obs = 0.470 -> r_c = **0.640** (factor 1.56); CFR_obs = 0.546 -> r_c = **0.551** (factor 1.81).
[0.470 x 0.6404 = 0.300988 ✓; 0.546 x 0.5512 = 0.300955 ✓]

Adopted median **r_c = 0.592** — a care/access multiplier of 0.3693/0.100 = **3.69x** over the Uganda
benchmark CFR (was 3.78x), and 0.3693/0.508 = **0.727** of DRC's own confirmed-case CFR. Both sit strictly
inside the bracket set by the two in-repo anchors. **Note the mechanism:** r_d rose 0.011 while the ratio fell
0.9%; the two nearly cancel, leaving r_c only +0.002.

> **DRC cases: reporting rate r_c median 0.592; 90% [0.390, 0.794].** Factor median **1.69**, 90%
> [1.26, 2.56]. (Prior 0.590 / 1.69, 90% [0.392, 0.788].) 90% width 0.396 -> **0.404**, symmetric: the
> flow-CFR bracket widened again (0.070 -> **0.088**, §3.1) and a new lag-sensitivity band on the cohort
> estimator appeared (0.5045 at L=6 to 0.5127 at L=8, §3.2). Offsetting this slightly, the wider-net ambiguity
> is now *less* open than last week because the hypothesis has been tested and failed twice — hence a small
> widening rather than a large one.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures. A
death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof** is the
07-22 sweep, which recovered material **1.66x deeper in deaths than in cases** proportionally (18.97% vs 11.40%
of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945 (**1.37x** more
death-heavy). The system retrospectively recovers missed deaths; it does not retrospectively recover missed
mild cases. Hence r_d > r_c by a wide margin throughout.

This week: **r_d − r_c = 0.815 − 0.592 = 0.223** (was 0.214), i.e. the metric gap **widened** slightly, and
r_d/r_c = CFR_obs/p_true = 0.508/0.3693 = **1.3756** [check: 0.815/0.592 = 1.376689; agreement to rounding ✓].
The widening is driven entirely by §3.1's reversal: the net is if anything narrowing, not widening.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m x M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 8067, D_rep = 3901.

- **At the medians:** C_true = 8067/0.592 = **13627** [0.592 x 13627 = 8067.18 ✓]; M_c = 13627 − 8067 =
  **5560**. D_true = 3901/0.815 = **4787** [0.815 x 4787 = 3901.41 ✓], missed deaths = 886. With r_A = 0.957,
  U = 3901(1/0.957 − 1) = 3901 x 0.0449313 = **175** [3901 x 0.045 = 175.545; − 3901 x 0.0000687 = 0.27 ->
  175.28 ✓], leaving 886 − 175 = 711 deaths among 5560 missed cases -> **p_m = 711/5560 = 0.128**
  [5560 x 0.1279 = 711.1 ✓]. A ~12.8% fatality among a never-detected stratum (mostly mild survivors plus a
  minority of unswabbed community deaths) is coherent and sits above the Uganda treated-cohort 0.100. Prior
  runs: 0.130, 0.137.
- **At the pessimistic tail** (r_c 0.390, r_d 0.645): C_true = 8067/0.390 = **20685**
  [0.390 x 20685 = 8067.15 ✓], M_c = **12618**; D_true = 3901/0.645 = **6049** [0.645 x 6049 = 3901.6 ✓],
  missed deaths 2148; with r_A = 0.915, U = 3901 x 0.0928962 = **362**, leaving 1786/12618 -> p_m = **0.142**
  [12618 x 0.1415 = 1785.4 ✓]. Still coherent.
- **At the optimistic tail** (r_c 0.794, r_d 0.938): C_true = 8067/0.794 = **10160**
  [0.794 x 10160 = 8067.04 ✓], M_c = **2093**; D_true = 3901/0.938 = **4159** [0.938 x 4159 = 3901.14 ✓],
  missed deaths 258; with r_A = 0.990, U = 3901 x 0.010101 = **39**, leaving 219/2093 -> p_m = **0.105**
  [2093 x 0.1046 = 218.9 ✓] — only just above the Uganda benchmark 0.100, i.e. the optimistic tail is right at
  the boundary of what the in-repo benchmark permits. **This is why hi90 is not pushed higher.**
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 4787/13627 = **0.351288**
  [13627 x 0.3513 = 4787.2 ✓]; multiplied by the censoring ratio CFR_obs/crude = 0.508/0.483576 = **1.050506**
  [0.483576 x 1.0505 = 0.508.0 ✓] gives 0.351288 x 1.050506 = **0.369030** ≈ the adopted p_true **0.3693** ✓
  (agreement to 4 dp rounding). The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 5560 missed cases against the last
  *published* queue of 13393 (08-04) = **41.5%** [13393 x 0.415 = 5558.1 ✓]; against the extrapolated queue at
  the anchor (26224, §3.6) = **21.2%** [26224 x 0.212 = 5559.5 ✓]. At the 5th percentile (r_c 0.390):
  12618/26224 = **48.1%**; at the 95th (r_c 0.794): 2093/26224 = **8.0%**. Roughly a fifth of a pool under
  active investigation being genuine unconfirmed Ebola is plausible; nearly half is a stretch — which is why
  lo90 sits at 0.390 and not lower. The largest group of missed cases (mild infections that never generate an
  alert) never enters the pool at all, which is what makes the median feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone transforms
(`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its 90%
bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364 (15/85),
0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

- **Deaths:** m = 0.815; lower tail 0.170 -> σ_L = 0.170/1.6449 = **0.103349**; upper tail 0.123 ->
  σ_U = 0.123/1.6449 = **0.074776**. Worked offsets (lower): 1.2816σ_L = 0.132453 -> 0.683;
  1.0364σ_L = 0.107112 -> 0.708; 0.8416σ_L = 0.086979 -> 0.728; 0.6745σ_L = 0.069710 -> 0.745;
  0.5244σ_L = 0.054197 -> 0.761; 0.3853σ_L = 0.039821 -> 0.775; 0.2533σ_L = 0.026179 -> 0.789;
  0.1257σ_L = 0.012991 -> 0.802. Upper: 0.1257σ_U = 0.009399 -> 0.824; 0.2533σ_U = 0.018941 -> 0.834;
  0.3853σ_U = 0.028811 -> 0.844; 0.5244σ_U = 0.039213 -> 0.854; 0.6745σ_U = 0.050436 -> 0.865;
  0.8416σ_U = 0.062931 -> 0.878; 1.0364σ_U = 0.077498 -> 0.892; 1.2816σ_U = 0.095833 -> 0.911.
- **Cases:** m = 0.592, symmetric with tail 0.202 -> σ = 0.202/1.6449 = **0.122804**. Offsets:
  1.2816σ = 0.157386; 1.0364σ = 0.127274; 0.8416σ = 0.103352; 0.6745σ = 0.082831; 0.5244σ = 0.064398;
  0.3853σ = 0.047316; 0.2533σ = 0.031106; 0.1257σ = 0.015436 -> lo/hi pairs 0.435/0.749, 0.465/0.719,
  0.489/0.695, 0.509/0.675, 0.528/0.656, 0.545/0.639, 0.561/0.623, 0.577/0.607.
  The case row is kept **symmetric** (as in the prior run) because the dominant uncertainty — `p_true` between
  two bracketing in-repo anchors — is roughly symmetric in r_c space; the unmeasured downward channels of §3.8
  are what set the *width*, and the low tail is separately capped by the queue-feasibility check (§4.4).

Factor values, each computed by hand as 1/r (deaths): 1/0.938 = 1.0661 -> 1.07; 1/0.911 = 1.0977 -> 1.10;
1/0.892 = 1.1211 -> 1.12; 1/0.878 = 1.1390 -> 1.14; 1/0.865 = 1.1561 -> 1.16; 1/0.854 = 1.1710 -> 1.17;
1/0.844 = 1.1848 -> 1.18; 1/0.834 = 1.1990 -> 1.20; 1/0.824 = 1.2136 -> 1.21; 1/0.815 = 1.2270 -> 1.23;
1/0.802 = 1.2469 -> 1.25; 1/0.789 = 1.2674 -> 1.27; 1/0.775 = 1.2903 -> 1.29; 1/0.761 = 1.3141 -> 1.31;
1/0.745 = 1.3423 -> 1.34; 1/0.728 = 1.3736 -> 1.37; 1/0.708 = 1.4124 -> 1.41; 1/0.683 = 1.4641 -> 1.46;
1/0.645 = 1.5504 -> 1.55.
(cases): 1/0.794 = 1.2594 -> 1.26; 1/0.749 = 1.3351 -> 1.34; 1/0.719 = 1.3908 -> 1.39; 1/0.695 = 1.4388 ->
1.44; 1/0.675 = 1.4815 -> 1.48; 1/0.656 = 1.5244 -> 1.52; 1/0.639 = 1.5649 -> 1.56; 1/0.623 = 1.6051 -> 1.61;
1/0.607 = 1.6474 -> 1.65; 1/0.592 = 1.6892 -> 1.69; 1/0.577 = 1.7331 -> 1.73; 1/0.561 = 1.7825 -> 1.78;
1/0.545 = 1.8349 -> 1.83; 1/0.528 = 1.8939 -> 1.89; 1/0.509 = 1.9646 -> 1.96; 1/0.489 = 2.0450 -> 2.04;
1/0.465 = 2.1505 -> 2.15; 1/0.435 = 2.2989 -> 2.30; 1/0.390 = 2.5641 -> 2.56.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 8067 / 0.592 = **~13,627** (90%: 8067/0.794 = **10,160** to 8067/0.390 = **20,685**)
- **Deaths:** 3901 / 0.815 = **~4,787** (90%: 3901/0.938 = **4,159** to 3901/0.645 = **6,049**)
- Implied crude (still right-censored) true CFR = 4787/13627 = **0.3513**; de-censored x 1.050506 = **0.3690**
  = `p_true` ✓ (§4.4).

These are context figures for the reasoning file only; no count is written to the CSV.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, including reports that arrive late), **not** backfill.
  The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them enters these
  medians. The clearest instance this week: §3.2's ~2-day lengthening of the confirmation->death booking lag is
  a **delay** finding, so it earns only a small −0.003 on r_d, not a large one.
- **The recurring corrupt `recovered` values (70 / 56 / 43 on N°132/133/134) are parse defects, not data
  points.** All three were quarantined by the combiner and appear as blanks in the CSV. They are used here only
  as evidence about pipeline quality — and as the reason the `isolation` values on those same three sitreps are
  excluded (§1.1, §3.6).
- **The 09-16 deaths withdrawal is a de-publication, not a correction of an error** — the value was plausible
  and uncontested. It is used only as evidence that published values are mutable.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted to
  direction-and-ordering, because its linear extrapolation (78.3% of the death stock held at 66 days) is not
  credible against 10 consecutive smooth rows.
- Nothing here is a forecast of counts, of the epidemic regime (the −21.3% case and −18.8% death deceleration
  in §3.1 are discussed **only** as evidence about *ascertainment*), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-09-22 prior, and why

| quantity | prior (anchor 2026-09-18) | this run (anchor 2026-09-26) | dominant reason |
|---|---|---|---|
| Scope | DRC + Uganda (12 rows) | **DRC only (6 rows)**, full 19-column quantile grid | This run's instruction; Uganda retained only as the in-repo `p_true` floor |
| Anchor | 09-18, 7614 / 3676 (N°127), 4 days old | **09-26, 8067 / 3901** (N°135), **3 days** old | Series extended 8 days; freshest anchor of any run |
| Data-quality regime | 29 consecutive days cases+deaths; `recovered` "7" defect on four sitreps | **10 consecutive days (09-17…09-26); the 09-16 deaths value was WITHDRAWN**, breaking a 26-day streak; parse defect **migrated to `isolation`** on N°132/133/134 and those values were *retained*; **first republication event in 60 days** (N°131) | Cadence intact, mutability newly demonstrated, a second auxiliary field now suspect |
| Prior's test #7 ("if deaths jump back, give back the −0.006; if they stay low, revise r_d **up**") | posed | **Deaths did not jump back — but cases fell faster (−21.3%) than deaths (−18.8%)**, so deaths held up *relative* to cases | Test resolves in favour of the "revise r_d up" branch; the −0.003 death-deceleration debit is replaced by a +0.002 credit |
| Prior's test #1 (wider net vs confirmation bottleneck) | unresolved, both carried | **Partially resolved against the bottleneck**: the isolation stock **fell 5.4% absolutely** (919.5 -> 870.0) instead of rising 11% | Bottleneck debit halved (−0.004 -> −0.002); ratio's "up" argument weakened to a denominator effect |
| Wider-net hypothesis for cases | +0.7% ratio nudge taken | **Withdrawn.** Incremental CFR turned back **up +3.1%**; cases decelerated faster than deaths; 14-day smoothed ratio rose +1.0% | Second falsification in three weeks -> ratio 0.7338 -> **0.727** |
| DRC `CFR_obs` | 0.515 | **0.508** (−1.4%) | L=6 cohort fell to 0.5045, but L=8 reads 0.5127 ≈ last week's L=6 value -> most of the fall is a **~2-day lag lengthening**, so only part of the move is carried |
| **New diagnostic** | — | **Lag-sensitivity of the cohort CFR (L = 6 / 7 / 8 -> 0.5045 / 0.5083 / 0.5127)** | Separates "CFR fell" from "booking lag lengthened"; the latter is a delay finding, not permanent loss |
| DRC r_A | 0.955, bracket 0.926–0.990 | **0.957**, bracket **0.915–0.990** | No-outcome share **fell** 27.72% -> **26.73%**; outcome booking −12.7% vs confirmations −21.3%; bracket low end widened on the (artefact-inflated) excess |
| DRC r_B | 0.808 | **0.812** | July-calibration stretch narrowed further to **1.172x** (from 1.396x) as the death flow decelerated back toward the calibration period; partly offset by 8 more dark days (**77**) |
| DRC deaths r_d | 0.804 (1.24), 90% [0.638, 0.929] | **0.815 (1.23), 90% [0.645, 0.938]** | Base 0.957 x 0.812 + 0.042 = 0.819084; net directional −0.004 (vs −0.010 last week) because three adverse readings reversed and a republication credit appeared |
| DRC cases r_c | 0.590 (1.69), 90% [0.392, 0.788] | **0.592 (1.69), 90% [0.390, 0.794]** | Identity r_c = r_d·p_true/CFR_obs: r_d **+0.011** against a ratio **−0.9%**; the two nearly cancel. p_true 0.3779 -> **0.3693** |
| Metric gap | r_d − r_c = 0.214 | **0.223** (r_d/r_c = **1.3756**) | Widened: the net is if anything narrowing (§3.1), so deaths improved relative to cases |
| Intervals | cases 90% width 0.396; deaths 0.291 | **cases 0.404; deaths 0.293** | Flow-CFR bracket widened again 0.070 -> **0.088**; new lag-sensitivity band; partly offset because the wider-net ambiguity is now *less* open (tested and failed twice) |
| Dark-channel clocks | suspected deaths 69 d; queue 45 d; sweep 58 d | **77 d / 53 d / 66 d** | Eight more days on each |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check + queue
feasibility + two-piece-normal quantiles) is **unchanged** from the nine prior runs, so the series remains
directly comparable. One diagnostic was **added**, not substituted: the lag-sensitivity scan of the cohort CFR
(§3.2), introduced because the L=6 reading moved sharply while every flow estimator moved the other way. The
output grid changed from 5 columns to the required 19-column grid; the underlying distributions are of the same
family as before.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo; interpolated
   between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.508). Everything in the
   case row scales with it: p_true = 0.30 -> factor 2.08; p_true = 0.45 -> factor 1.39. The implied 90% band on
   p_true from my paired tails is 0.508 x (0.390/0.645) = **0.307** to 0.508 x (0.794/0.938) = **0.430**
   [0.390/0.645 = 0.604651 ✓; 0.794/0.938 = 0.846482 ✓]; its lower edge sits above the Uganda benchmark's upper
   exact-CI bound (0.284), so the two in-repo anchors are contiguous but not overlapping — the same mild
   tension flagged in prior runs.
2. **Did the CFR fall, or did the booking lag lengthen?** This is the dominant new uncertainty (§3.2). At L = 6
   the cohort CFR reads 0.5045; at L = 8, 0.5127. The repo has **no field reporting date of death or
   confirmation-to-report delay**, so the two cannot be separated. I adopted 0.508 (between L=6 and L=7) and
   carried a small r_d debit; if the lag reading is right, the true `CFR_obs` is nearer 0.513 and r_c would be
   ~0.586 rather than 0.592.
3. **The CFR estimator bracket reopened further.** Contemporaneous flow 0.4866 vs de-lagged flow 0.3991 —
   width **0.088**, up from 0.070 and 0.014 — purely because deceleration continued. `CFR_obs` carries about
   ±7.5% (0.470 / 0.508 / 0.546); sensitivity in §4.2.
4. **The 09-23…09-25 isolation values are unverifiable and point the opposite way from the verified window.**
   Verified (to 09-22): ratio 1.988, stock −5.4%. Unverified (09-23…09-25): ratio 1.152, stock −47%. I excluded
   them because the same three sitreps carry a demonstrably corrupt `recovered` field, but if they are real the
   suspect pipeline is emptying fast, which would argue r_d **up**.
5. **A previously published value was withdrawn (09-16 deaths).** This is the first such event in the series I
   have observed. It does not touch the anchor, but it means every de-lagged cohort computed here rests on
   values that could themselves be revised.
6. **r_A rests on an unobserved quantity, and its test is incidence-sensitive.** The stationary test needs the
   mean confirmation->outcome-recording lag, which the repo does not report; at 18 days it implies 10.1%
   unaccounted, at 24 days 3.98%, at 28 days none — and the "none" threshold has moved 25 -> 27 -> 28 days
   across three runs purely because incidence fell. That single unknown spans r_A ≈ 0.915–0.990.
7. **Three surveillance channels are dark and getting darker.** Alert inflow and the investigation queue stop
   at 08-04 (**53** days); suspected deaths stop at 07-11 (**77** days); `recovered` stops at 09-22 (4 days
   behind the anchor). The queue figure used in §4.4's feasibility check (26224) is an **extrapolation** at
   +242.1/day, not an observation.
8. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading -> r ≈ 0.941;
   flow reading -> 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and has not
   been published for 77 days — though its calibration is now more applicable than at any time since it went
   dark (stretch 1.172x).
9. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
   insecure/M23-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
   vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not by
   shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.170) is
   longer than its high tail (0.123).
10. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94.
11. **The Uganda benchmark is coarse and 63 days stale** (as-of 2026-07-28; 07-28 -> 09-29 = 3 + 31 + 29 = 63
    days). With n = 20 it gives only a floor for `p_true`, and it is derived from a treated,
    75%-imported/screen-detected cohort, so it understates community lethality by an unknown amount.
12. **Stated tests for next week.** (a) If the incremental CFR keeps rising, the net is narrowing and r_c
    should fall further relative to r_d. (b) If the L=6 cohort CFR rebounds toward 0.512, the lag-lengthening
    reading (§3.2) is confirmed and the −0.003 r_d debit should be given back. (c) If `isolation` returns to
    ~850–900 when the mirror reaches 09-23…09-25, the low values were a parse artefact and should stay
    excluded; if the mirror confirms ~450, §3.6's conclusion should be revisited and r_d revised **up**.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.390, max 0.938); `underreporting_rate` ∈ [0,1)
  (min 0.062, max 0.610); `underreporting_factor` ≥ 1 (min 1.07, max 2.56). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at the
  median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 = 1 −
  `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r -> 1−r: 0.794->0.206, 0.749->0.251, 0.719->0.281, 0.695->0.305, 0.675->0.325,
    0.656->0.344, 0.639->0.361, 0.623->0.377, 0.607->0.393, **0.592->0.408**, 0.577->0.423, 0.561->0.439,
    0.545->0.455, 0.528->0.472, 0.509->0.491, 0.489->0.511, 0.465->0.535, 0.435->0.565, 0.390->0.610 ✓
    r -> 1/r (2 dp): 1.26, 1.34, 1.39, 1.44, 1.48, 1.52, 1.56, 1.61, 1.65, **1.69**, 1.73, 1.78, 1.83, 1.89,
    1.96, 2.04, 2.15, 2.30, 2.56 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r -> 1−r: 0.938->0.062, 0.911->0.089, 0.892->0.108, 0.878->0.122, 0.865->0.135,
    0.854->0.146, 0.844->0.156, 0.834->0.166, 0.824->0.176, **0.815->0.185**, 0.802->0.198, 0.789->0.211,
    0.775->0.225, 0.761->0.239, 0.745->0.255, 0.728->0.272, 0.708->0.292, 0.683->0.317, 0.645->0.355 ✓
    r -> 1/r (2 dp): 1.07, 1.10, 1.12, 1.14, 1.16, 1.17, 1.18, 1.20, 1.21, **1.23**, 1.25, 1.27, 1.29, 1.31,
    1.34, 1.37, 1.41, 1.46, 1.55 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66x deeper in deaths than
  cases and 1.37x more death-heavy internally; missing cases are mild survivors outside every measured channel.
  r_d − r_c = 0.223. **Pass.**
- **Row count and header.** 6 data rows (1 country x 2 metrics x 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-09-26 on every row. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. No external or remembered outbreak number is used; the only CFR benchmark is derived in-repo
  and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-09-29.csv` and `reasoning/2026-09-29_underreporting.md`
  did not previously exist, so no `_v2` suffix was required. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-protocol content was
  sought, used, restated or reconstructed. **Pass.**
