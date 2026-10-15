# Turning-point / regime-probability forecast — DRC, 2026 Bundibugyo Ebola outbreak

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** 2026-10-06T00:00:00Z
**Country in scope:** DRC only (40 rows). No Uganda rows this run.
**Output CSV:** `forecasts/turning_points/2026-10-06.csv` — `Glob forecasts/turning_points/*` returned 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29 only, so **no `_v2` suffix is needed**.
**Prior (in-repo, not mounted under `prior_forecasts/`):** `forecasts/turning_points/2026-09-29.csv` + `reasoning/2026-09-29_turning-point-forecast.md`.

> ## Headline
>
> **The steep mid-September decline has stalled, and the anchor label is moved back from `decline` to a shallow, noisy, eroding shelf.** Six new DRC days (2026-09-27 → **2026-10-02**) arrived, all of them now carried by the maintained INRB-UMIE mirror rather than PDF-grid fallbacks. On a Friday-to-Friday spine that ends exactly on the anchor, new confirmed cases per day read **71.6 → 53.6 → 64.7**: last week is **+20.8 %** on the week before, the trailing-7 has risen on **five consecutive days** (54.7 on 09-27 → 64.7 on 10-02), and the SitRep's own printed "new cases today" cell — recoverable from the parser-vs-mirror conflict log — independently confirms 49 / 55 / 53 / 76 for 09-27 → 09-30. Deaths do the same thing: blocks **34.1 → 25.1 → 32.6/day**, **+29.5 %** on the week.
>
> **Last week's relabel to `decline` was premature and I am recording that as a miss.** On 2026-09-29 I retired the standing three-consecutive-blocks confirmation clause and relabelled on two blocks plus a 4.13 SD displacement. The third block did not confirm — it reversed, hard. I am reinstating the three-block clause and, more importantly, replacing slope extrapolation with an explicit **noise model**: the week-to-week log-ratio of weekly case blocks has mean **−0.048/week** and SD **0.190/week** (deaths: −0.0637 and 0.2155), i.e. **week-to-week noise is roughly four times the drift**, with mildly negative lag-1 autocorrelation (ρ ≈ −0.30 cases, −0.25 deaths). This series oscillates far more than it trends, which is exactly why my modal cell has now been wrong two runs running (0.36 on "plateau persists" when `peak_decline` happened; 0.55 on "decline persists" when `plateau` is happening).
>
> **Consequence for the CSV:** no cell exceeds **0.39** anywhere, against a maximum of 0.55 last run. `reacceleration` roughly doubles, from 0.09–0.13 to **0.17–0.19**, because my own pre-committed trigger ("two or more consecutive days ≥ 75 would be the first real evidence for `reacceleration`") **fired** on 09-30 = 76 and 10-01 = 76. `plateau` is the single largest cell at +1 (**0.38** on both metrics) and decays with horizon as the residual drift gains room to express; `continued_trend` rises with horizon for the same reason. `any_substantial_change` is therefore **non-monotone downward** (cases 0.66 → 0.61), which the spec permits and §4.9 explains.
>
> **The robust quantity** — `P(the curve is still net-declining at the endpoint)` = `continued_trend` + `peak_decline` — is **0.44 / 0.52 / 0.57 / 0.60** on cases and **0.45 / 0.53 / 0.58 / 0.60** on deaths. It rises with horizon: four more weeks of a −5 %/week drift is a better bet than nine more days of it.

---

## 1. Sources actually read (in-repo only; no internet; no code executed — all arithmetic by hand)

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC national cumulative confirmed cases / confirmed deaths / recovered / suspected / suspected deaths / suspects-in-isolation / suspects-under-investigation, daily **2026-05-14 → 2026-10-02** (134 dated rows; **6 new dates** since the prior run: 09-27 → 10-02). Every current-outbreak count below is a difference of one of these cumulative columns. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE mirror `latest_date` = **2026-10-02** for cases (**8442**), deaths (**4080**), recovered (**2213**) and isolation (**846**) — advanced 11 days since last run, so the *entire* anchor fortnight is now mirror-sourced. `github_parser_conflicts` entries for 09-23/24/25 and 09-27/28/29/30 and 10-01. `insp_fallback` for 10-01 names report **n°141**. Suspected-cases and under-investigation mirrors **still frozen at 2026-08-04** (270; 13393); suspected deaths still stale at 2026-07-11. |
| `data/processed/outdated_INSP_reports.csv` | **A new fifth entry:** `2026-10-05T00:19:47Z, 2026-10-01_INSP_report.pdf, report 2026-10-01, n°140` superseded by `2026-10-01_n141_INSP_report.pdf`. A re-issue inside the anchor window (second run in a row). |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Used **only** as an in-repo calendar cross-check (§2). `dashboard_as_of_text` = "Tuesday, 28 July 2026"; `dashboard_updated_relative` = **"Updated 70 days ago"**. No Uganda rows are produced this run. |
| `reasoning/2026-09-29_turning-point-forecast.md`, `forecasts/turning_points/2026-09-29.csv` | The prior. Used for: the pre-committed +1 resolution bands, the ten pre-committed leading-indicator triggers scored in §3, the prior probability set, the prior's Saturday-spine block values and SDs (for the spine-change note in §4.2), and the documented dump adjustments. |
| `data/raw/DRC_numerical_data_github_csvs/*` | **Not present** (`Glob data/processed/**/*` returns only the seven processed files; the raw mirror CSVs are not committed). Provenance therefore comes from the metadata JSON alone. Noted as a limitation, unchanged from prior runs. |

**Source discipline.** DRC has one authoritative chain (INSP SitReps) reaching me two ways: the maintained INRB-UMIE mirror and direct SitRep PDF-grid parses. This run the mirror covers **every day through 2026-10-02**, and the metadata records `"resolution": "github_retained"` on every conflicted day in the anchor window, so **no PDF-only day enters the anchor arithmetic at all** — a material improvement over last run, when 09-22 → 09-26 were PDF-only. **No WHO-weekly aggregate is used anywhere**; every weekly number below is a difference of the same daily cumulative column, so no daily/weekly mixing occurs.

**Non-repo inputs, declared.** Two, both qualitative, both flagged where used: (i) a **mean generation interval of ~14 days** for Ebola virus disease, used only to convert a growth rate into an Rt proxy (§4.4, with sensitivity to 12 and 16 days); (ii) the population-health fact that the licensed Ebola vaccine and monoclonals are **Zaire-species-specific and so do not cover Bundibugyo virus**, used only to argue that control must rest on non-pharmaceutical measures and therefore has a characteristically long tail (§4.8). No operational, clinical, laboratory or protocol detail is used or reproduced anywhere in this document.

---

## 2. Frame — anchor, horizons, calendar

**Anchor.** The latest date on or before the 2026-10-06 cutoff on which the DRC series reports a cumulative confirmed case or death count is **2026-10-02**.

> **anchor_date = 2026-10-02; anchor = 8442 cumulative confirmed cases and 4080 cumulative confirmed deaths.**

**Right-truncation: 4 days** (10-02 → 10-06), one day worse than last run's 3.

**Calendar verification from in-repo data.** `dashboard_as_of_text` = "Tuesday, 28 July 2026" and `dashboard_updated_relative` = "Updated 70 days ago". 2026-07-28 + 70 = **2026-10-06**, and 70 = 10 × 7, so the in-repo evidence independently confirms **2026-10-06 is a Tuesday**. Working backwards, 10-05 Mon, **10-04 Sun**, 10-03 Sat, **10-02 Fri** (the anchor). The first four Sundays *strictly after* forecast_date are therefore **10-11 / 10-18 / 10-25 / 11-01** (10-04 is a Sunday but falls before 10-06 and is excluded).

| Horizon | horizon_date | days_from_anchor (from 2026-10-02) |
|---|---|---|
| +1 | 2026-10-11 | **9** |
| +2 | 2026-10-18 | **16** |
| +3 | 2026-10-25 | **23** |
| +4 | 2026-11-01 | 29 (to 10-31) + 1 = **30** |

Each horizon is a **point-in-time snapshot**: the regime at `horizon_date` versus the anchor trajectory, not "emerged by then". Non-monotonic probability paths across +1→+4 are permitted and several occur (`continued_trend` and `peak_decline` rise while `plateau` and `any_substantial_change` fall).

---

## 3. Scoring the prior (2026-09-29; its +1 horizon was 2026-10-04)

The series ends 10-02, two days short of the prior's +1 horizon, so I score against the best available resolution: the trailing-7 at the anchor and the prior's own pre-committed +1 bands (§4.8 of the 2026-09-29 file).

| Regime | Prior band at +1 (trailing-7/day, cases) | Prior prob. | Realised? |
|---|---|---|---|
| `continued_trend` (decline persists) | 40–52 | **0.55 (modal)** | **No.** Trailing-7 = **64.71/day** at 10-02 |
| `plateau` | 52–66 | 0.24 | **YES (provisionally).** 64.71 sits inside the band, near its top |
| `peak_decline` | ≲ 40 | 0.12 | No |
| `reacceleration` | ≳ 66 | 0.09 | Not yet — but 64.71 is 2 % below the edge and rising |

**Verdict: the modal cell was wrong for the second consecutive run, and in the opposite direction from last time.** On 2026-09-22 I put 0.36 on "the plateau persists" and the series fell out of the bottom of the band. On 2026-09-29 I put 0.55 on "the decline persists" and the series came back up through the band. Both misses have the same cause: **extrapolating the most recent one- or two-week slope into the next week, on a series whose week-to-week noise is ~4× its drift.**

**The ten pre-committed leading indicators, scored.**

| # | Trigger as written on 2026-09-29 | Outcome | Action taken |
|---|---|---|---|
| 1 | Week 09-27 → 10-03 vs the 56.4/day block: "< 46 ⇒ decline holding; **50–58 ⇒ arrest ⇒ move ~0.08–0.10 from `continued_trend` into `plateau`**; > 66 ⇒ genuine reversal ⇒ raise `reacceleration` sharply" | Sun–Fri portion (6 of 7 days) = 375/6 = **62.5/day**, *above* the arrest band and close to the reversal threshold | Moved **more** than 0.10 out of `continued_trend`; raised `reacceleration` |
| 2 | "Two or more consecutive days ≥ 75 would be the first real evidence for `reacceleration`" | **FIRED:** 09-30 = **76**, 10-01 = **76** | `reacceleration` raised 0.09 → **0.18** at +1 |
| 3 | Isolation 453/446/474 on 09-23/24/25: "if 09-27+ prints ~850–900 the run was a parse artefact ⇒ cut `plateau` by ~0.04; if they stay ~450, effort really halved ⇒ move ~0.08 into `plateau`" | **Resolved as a parse artefact.** `github_parser_conflicts` shows mirror 893 / 848 / 828 retained against parser 453 / 446 / 474, and the `recovered` slot likewise repaired (1966 / 2001 / 2033 against parser 70 / 56 / 43). Isolation 09-26 → 10-02 runs 773–869 | Effort did **not** halve; the falling-ascertainment story for the September dip is dead. Applied as a −0.04 to `plateau`, swamped by indicator 1 |
| 4 | Recoveries: "if recoveries collapse alongside cases and deaths, the common-reporting-driver hypothesis revives" | Recoveries ran **24.6 → 24.1 → 25.7/day** across the three weeks while confirmations went 71.6 → 53.6 → 64.7 | No common driver in **either** direction: the dip and the rebound are both real movements in confirmations |
| 5 | Pool: "if it falls, raise death `continued_trend`/`peak_decline`; if it resumes growing above ~+0.7 %/day, raise death `plateau`" | Pool **rose to 2,149 (series high)**, +0.30 %/day; resolution fell to **90.1 %** of incidence from 102.7 % | Between the two triggers. Death floor re-established ⇒ death `plateau` held at the case level, death `peak_decline` shaded down |
| 6 | CFR: "a renewed climb > ~0.10 pt/day ⇒ death backfill" | 48.216 % (09-25) → 48.330 % (10-02) = **+0.016 pt/day** | No backfill. The death rebound is readable at face value |
| 7 | "A third consecutive negative case block ratio completes even the original three-block standard" | **It did not come.** The third ratio is **+0.189** (cases) and **+0.259** (deaths) | The clause I retired last week would have held me back correctly. **Reinstated** (§3, item 1 below) |
| 8 | "Whether the mirror advances past 09-21 and confirms or revises the PDF-only days 09-22 → 09-26" | Mirror advanced to **10-02** and **confirmed** 09-22 → 09-26 without revising any case or death value | Anchor-level risk from PDF-only days has gone; one new supersession (n°140 → n°141, 10-01) |
| 9 | `..._under_investigation` resuming | Still frozen at 13393 (2026-08-04), now **59 days stale** | Still dark |
| 10 | "A Sunday 09-27 near 45–50 confirms the decline is still compounding; near 60–65 confirms the arrest" | Sunday 09-27 = **49** — squarely in the "decline compounding" range — and then Mon–Fri bounced **+8 % to +54 %** | **The Sunday test misfired.** Retiring it as a stand-alone indicator; one day cannot carry a regime read on this series |

**What I changed as a result.**

1. **Reinstated the three-consecutive-same-sign-block confirmation clause** for any anchor relabel, and deleted the "two blocks + 4 SD cumulative displacement" substitute I adopted on 2026-09-29. It failed its first live test. The 4.13 SD figure that persuaded me was computed against a plateau-era SD and was substantially driven by **one** very low week (the 09-19 → 09-26 Saturday-spine block), whose two deepest days (Mon 09-21 = 40, Fri 09-25 = 43) then bounced back hardest (+37.5 %, +53.5 %).
2. **Relabelled the anchor from `decline` to a shallow, noisy, eroding shelf** (§4.8) — a drift of about −5 %/week on cases and −6 %/week on deaths that is *not* statistically separable from flat on week-to-week data (t = −0.67 on cases, §4.3).
3. **Replaced slope extrapolation with an explicit noise model** (§4.3). This is the main methodological change this run and the direct remedy for two consecutive modal-cell misses. It caps the largest cell at 0.39.
4. **Raised `reacceleration` from 0.09–0.13 to 0.17–0.19** on the fired indicator-2 trigger and the +20.8 % / +29.5 % week.
5. **Moved the block spine from Saturday-to-Saturday to Friday-to-Friday** so that the last complete block ends exactly on the anchor date (10-02, a Friday). The Saturday spine would leave the newest week incomplete (10-03 is not reported). The two spines differ in level (the Saturday spine's trough block was 56.4/day, the Friday spine's is 53.6/day) purely through weekday alignment; the *shape* is identical.

---

## 4. Dynamics read, with arithmetic

All numbers are differences of cumulative columns in `data/processed/DRC_numerical_data_daily.csv`.

### 4.1 Daily increments, 2026-09-20 → 2026-10-02

**Confirmed cases** (7672 → 8442; Σ = 770 ✓):
61, 40, 47, 70, 56, 43, 78, **49, 55, 53, 76, 76, 66**

**Confirmed deaths** (3699 → 4080; Σ = 381 ✓):
33, 27, 20, 20, 34, 19, 49, **23, 30, 28, 36, 24, 38**

**Independent corroboration of the new daily case numbers.** `github_parser_conflicts` records, for 09-27 / 09-28 / 09-29 / 09-30, a parser value in the *deaths* slot of **49 / 55 / 53 / 76** — identical to the mirror's cumulative case differences for those same days. The parser is reading the SitRep's printed **"new cases today"** cell into the wrong slot (the same grid shift that corrupted 09-23/24/25, where parser "recovered" = 70 / 56 / 43 = that day's new cases). This is a nuisance for the parser but a gift for me: **the SitRep's own daily new-case cell independently confirms the rebound**, so it is not an artefact of cumulative reconciliation. The mirror values are retained in the combined CSV, so none of this corruption enters my arithmetic.

**Dump check: negative.** Largest new case increment **76** (09-30, 10-01); largest new death increment **38** (10-02). The one documented catch-up dump still visible in the current CSV is **2026-07-22 (2536 → 2905 = +369 cases; 1033 → 1269 = +236 deaths)**. Nothing in the new block is remotely of that order. (The "+172 on 2026-08-09" noted in earlier runs is no longer visible: the current CSV gives 4294 → 4381 = **+87** on that date. I flag the discrepancy rather than resolving it; no window used here spans either date.)

**Weekday decomposition, three consecutive Sun–Fri sets** (the newest week lacks its Saturday, so Sun–Fri is the like-for-like unit):

| Weekday | 09-13 → 09-18 | 09-20 → 09-25 | 09-27 → 10-02 | Δ newest vs middle | Δ newest vs oldest |
|---|---|---|---|---|---|
| Sun | 58 | 61 | **49** | −19.7 % | −15.5 % |
| Mon | 87 | 40 | **55** | **+37.5 %** | −36.8 % |
| Tue | 59 | 47 | **53** | +12.8 % | −10.2 % |
| Wed | 71 | 70 | **76** | +8.6 % | +7.0 % |
| Thu | 66 | 56 | **76** | **+35.7 %** | +15.2 % |
| Fri | 73 | 43 | **66** | **+53.5 %** | −9.6 % |
| **Σ / per day** | **414 / 69.0** | **317 / 52.8** | **375 / 62.5** | **+18.3 %** | **−9.4 %** |

Two readings follow, and both matter:
- **Against last week, five of six weekdays are up**, and the two biggest rebounds (Mon +37.5 %, Fri +53.5 %) land exactly on the two days that were the deepest outliers in the trough week. That is the signature of a low reporting week partially reverting, not of a step change that held.
- **Against two weeks ago the level is only 9.4 % lower.** So the net two-week movement is a mild decline, not the −33.7 % I certified last run on the Saturday spine.

### 4.2 Non-overlapping 7-day blocks — Friday-to-Friday spine

**Confirmed cases** (Friday cumulative endpoints):

| Block | Arithmetic | per day |
|---|---|---|
| 08-07 → 08-14 | 4843 − 4209 = 634 | **90.57 ← highest block** |
| 08-14 → 08-21 | 5458 − 4843 = 615 | 87.86 |
| 08-21 → 08-28 | 5945 − 5458 = 487 | 69.57 |
| 08-28 → 09-04 | 6522 − 5945 = 577 | 82.43 |
| 09-04 → 09-11 | 7113 − 6522 = 591 | 84.43 |
| 09-11 → 09-18 | 7614 − 7113 = 501 | 71.57 |
| **09-18 → 09-25** | **7989 − 7614 = 375** | **53.57 ← lowest block** |
| **09-25 → 10-02** | **8442 − 7989 = 453** | **64.71 ← anchor block** |

Log-ratios, block-on-block:
ln(87.857/90.571) = **−0.0304**; ln(69.571/87.857) = **−0.2333**; ln(82.429/69.571) = **+0.1696**; ln(84.429/82.429) = **+0.0240**; ln(71.571/84.429) = **−0.1652**; ln(53.571/71.571) = **−0.2897**; ln(64.714/53.571) = **+0.1890**.

**Confirmed deaths:**

| Block | Arithmetic | per day |
|---|---|---|
| 08-07 → 08-14 | 2272 − 1916 = 356 | **50.86 ← highest block** |
| 08-14 → 08-21 | 2606 − 2272 = 334 | 47.71 |
| 08-21 → 08-28 | 2862 − 2606 = 256 | 36.57 |
| 08-28 → 09-04 | 3134 − 2862 = 272 | 38.86 |
| 09-04 → 09-11 | 3437 − 3134 = 303 | 43.29 |
| 09-11 → 09-18 | 3676 − 3437 = 239 | 34.14 |
| **09-18 → 09-25** | **3852 − 3676 = 176** | **25.14 ← lowest block** |
| **09-25 → 10-02** | **4080 − 3852 = 228** | **32.57 ← anchor block** |

Log-ratios: **−0.0638, −0.2659, +0.0606, +0.1079, −0.2373, −0.3060, +0.2588**.

### 4.3 The noise model — the central methodological change this run

**Cases.** Seven block-on-block log-ratios sum to −0.3360, so the mean weekly drift is
μ = −0.3360 / 7 = **−0.04800 per week = −0.006857/day**.
(Cross-check: ln(64.714/90.571)/7 = −0.336159/7 = −0.048023 ✓.)
Deviations from μ: +0.0176, −0.1853, +0.2176, +0.0720, −0.1172, −0.2417, +0.2370. Σd² = 0.21550.
σ = √(0.21550 / 6) = √0.0359167 = **0.18952 per week**.

**σ / |μ| = 3.95.** Week-to-week noise is four times the drift. Standard error of the drift: 0.18952/√7 = 0.07163, so **t = −0.048/0.07163 = −0.67** — the downward drift is *not* statistically distinguishable from flat at weekly resolution. This single number is the reason no cell in the CSV exceeds 0.39.

Lag-1 autocorrelation: Σ(dᵢdᵢ₊₁) = −0.003261 − 0.040321 + 0.015667 − 0.008438 + 0.028327 − 0.057283 = −0.065309; ÷ 6 = −0.010885; ÷ 0.0359167 = **ρ = −0.303**. With n = 7 the standard error on ρ is ≈ 1/√7 = 0.38, so this is not significant on its own — but it is the right sign for the oscillation I have now been caught by twice, and it is consistent with the week-pattern in §4.1. I **shrink it to ρ = −0.15** for projection and run the forecast both with ρ = −0.15 and with ρ = 0, averaging the two (§4.9).

**Deaths.** Seven log-ratios sum to −0.4456, so μ = −0.4456/7 = **−0.06366 per week = −0.009094/day**.
(Cross-check: ln(32.571/50.857)/7 = −0.445595/7 = −0.063656 ✓.)
Deviations: −0.0001, −0.2023, +0.1243, +0.1716, −0.1736, −0.2423, +0.3225. Σd² = 0.27868; σ = √(0.27868/6) = **0.21551 per week**. σ/|μ| = 3.39.
Lag-1: Σ(dᵢdᵢ₊₁) = +0.0000 − 0.025144 + 0.021326 − 0.029788 + 0.042075 − 0.078152 = −0.069656; ÷6 = −0.011609; ÷0.0464468 = **ρ = −0.250**. Same shrink to −0.15.

**Judgment call, named:** using a seven-point sample to estimate μ, σ and ρ is thin, and the sample spans a period in which the outbreak genuinely changed level (90.6 → 64.7). I accept that σ is therefore partly *trend* mis-read as noise, which biases σ upward and biases this forecast toward flatter, less confident probabilities. Given that over-confidence has been my documented failure mode for two runs, I regard that bias as the safer error.

### 4.4 Growth rates, doubling/halving, Rt proxy

I convert a growth rate r to an Rt proxy with **Rt ≈ exp(r · Tg)**, taking **Tg = 14 days** as the mean generation interval for Ebola virus disease. This is general epidemiological knowledge, **not** an in-repo figure, and is the single most load-bearing external assumption here; the sensitivity band at Tg = 12 and 16 days is given so the reader can see the qualitative conclusions do not depend on it.

| Metric / window | Arithmetic | r /day | Doubling / halving | Rt (Tg = 14) | (Tg = 12 / 16) |
|---|---|---|---|---|---|
| Cases, 1-week | ln(453/375)/7 = 0.188967/7 | **+0.02700** | doubling 25.7 d | **1.46** | 1.38 / 1.54 |
| Cases, 2-week | (8442−7614)/14 = 59.14 vs (7614−6522)/14 = 78.00; ln(0.758242)/14 | **−0.01977** | halving 35.1 d | **0.76** | 0.79 / 0.73 |
| Cases, 3-week | (8442−7113)/21 = 63.29 vs (7113−5458)/21 = 78.81; ln(0.803021)/21 | **−0.01045** | halving 66.4 d | **0.86** | 0.88 / 0.85 |
| Cases, 4-week | (8442−6522)/28 = 68.57 vs (6522−4209)/28 = 82.61; ln(0.830091)/28 | **−0.00665** | halving 104.2 d | **0.91** | 0.92 / 0.90 |
| **Cases, 7-block drift (§4.3)** | μ = −0.048/week | **−0.00686** | halving **101.1 d** | **0.91** | 0.92 / 0.90 |
| Deaths, 1-week | ln(228/176)/7 = 0.258862/7 | **+0.03698** | doubling 18.7 d | **1.68** | 1.56 / 1.80 |
| Deaths, 2-week | (4080−3676)/14 = 28.86 vs (3676−3134)/14 = 38.71; ln(0.745387)/14 | **−0.02099** | halving 33.0 d | **0.75** | 0.78 / 0.71 |
| Deaths, 3-week | (4080−3437)/21 = 30.62 vs (3437−2606)/21 = 39.57; ln(0.773766)/21 | **−0.01221** | halving 56.7 d | **0.84** | 0.86 / 0.82 |
| Deaths, 4-week | (4080−3134)/28 = 33.79 vs (3134−1916)/28 = 43.50; ln(0.776683)/28 | **−0.00903** | halving 76.8 d | **0.88** | 0.90 / 0.87 |
| **Deaths, 7-block drift (§4.3)** | μ = −0.0637/week | **−0.00909** | halving **76.2 d** | **0.88** | 0.90 / 0.87 |

**The structural fact this run: the one-week window has flipped positive on both metrics while the 2-, 3- and 4-week windows remain negative.** That is the exact mirror image of last week, when all four windows were negative on both metrics. The sign disagreement is back, and it is back in the direction that argues against a running decline.

**None of the windows above spans the 2026-07-22 dump**, so no excess adjustment (−276 cases, −191 deaths) is needed anywhere. The adjustment is retained for any future window that spans it.

### 4.5 Trailing-7 trajectory — the five-day turn

Trailing-7 daily confirmed cases, value(d) − value(d−7), ÷ 7:

| Ending | Arithmetic | per day |
|---|---|---|
| 09-12 | 7200 − 6604 = 596 | **85.14 ← phase peak** |
| 09-18 | 7614 − 7113 = 501 | 71.57 |
| 09-25 | 7989 − 7614 = 375 | 53.57 |
| 09-26 | 8067 − 7672 = 395 | 56.43 |
| **09-27** | **8116 − 7733 = 383** | **54.71 ← series low** |
| 09-28 | 8171 − 7773 = 398 | 56.86 |
| 09-29 | 8224 − 7820 = 404 | 57.71 |
| 09-30 | 8300 − 7890 = 410 | 58.57 |
| 10-01 | 8376 − 7946 = 430 | 61.43 |
| **10-02** | **8442 − 7989 = 453** | **64.71 ← anchor** |

**Five consecutive rising days**, 54.71 → 64.71 = +18.3 %. ln(64.714/54.714)/5 = 0.167790/5 = **+0.033558/day** — but these windows overlap and are heavily autocorrelated, so this is a restatement of the single weekly step, not five independent observations, and it is an **upper bound on the rebound speed**, not a rate to extrapolate.

Deaths, same construction: 42.86 (09-12), 34.14 (09-18), 25.14 (09-25), 28.86 (09-26), **27.43 (09-27, series low)**, 27.86, 29.00, 31.29, 29.86, **32.57 (10-02)**. Same shape, same trough date.

**Case-to-death lag.** Trailing-7 cases peaked 85.71 on 09-09; trailing-7 deaths peaked 43.29 on 09-11 — a **2-day** lag. Both series troughed on the **same day**, 09-27 — a **0-day** lag. At an apparent CFR near 48 % with confirmation occurring close to death, a 0–3 day lag is epidemiologically plausible, and it means **the death curve carries essentially no independent lead or lag information at weekly resolution**. I therefore determine each metric's regime from its own series and do not import a lag-shifted case signal into the death forecast; the only mechanical cross-link I use is the committed-death pool (§4.6(e)).

### 4.6 Corroborating series — the artefact battery

**(a) Report-number continuity — passes.** From `github_parser_conflicts`: n°132 = 09-23, n°133 = 09-24, n°134 = 09-25, n°136 = 09-27, n°137 = 09-28, n°138 = 09-29, n°139 = 09-30, n°140/n°141 = 10-01 (n°140 superseded by n°141 per `outdated_INSP_reports.csv`), implying n°135 = 09-26 and n°142 = 10-02. That is **gapless daily numbering across the entire rebound week**. The 2026-08-11 false turn was falsified by reporting gaps; there are none here, in either direction.

**(b) Recoveries — the decisive cross-check, and it passes both ways.** Recovered cumulative: 1692 (09-11), 1864 (09-18), 2033 (09-25), 2213 (10-02).
- 09-11 → 09-18: 172/7 = **24.57/day**
- 09-18 → 09-25: 169/7 = **24.14/day**
- 09-25 → 10-02: 180/7 = **25.71/day**

Confirmations over the same three weeks went **71.57 → 53.57 → 64.71** (−25 %, then +21 %). **Recoveries moved by −1.8 % then +6.5 %.** A general slowdown of SitRep production would have dragged recoveries down during the dip; a general surge would have pushed them up during the rebound. Neither happened. So **both** the dip and the rebound are genuine movements in the confirmation stream, not reporting-volume effects. (Recoveries also lag confirmations by weeks, so their flatness now reflects the August plateau feeding through; that is consistent, not contradictory.)

**(c) Apparent CFR — passes; no backfill in either direction.**
3437/7113 = **48.320 %** (09-11) → 3676/7614 = **48.280 %** (09-18) → 3852/7989 = **48.216 %** (09-25) → 4080/8442 = **48.330 %** (10-02).
Net over 21 days: +0.010 pt = **+0.0005 pt/day**, against **+0.127 pt/day** during the documented mid-August backfill wave. Cases and deaths rose in near-proportion last week (+20.8 % vs +29.5 %, which is exactly the +0.114 pt CFR tick). The death rebound is readable at face value.

**(d) Yield per suspect-in-isolation — the effort proxy, fully restored this run.** The mirror now supplies clean isolation values for every day (the 453 / 446 / 474 run was a parser artefact, §3 indicator 3). Mean isolation stock over each block's seven days, against that block's confirmations/day:

| Block | Isolation sum / mean | Confirmations/day | Yield |
|---|---|---|---|
| 08-14 → 08-21 | 5365 / 766.4 | 87.86 | 0.11464 |
| 08-21 → 08-28 | 5750 / 821.4 | 69.57 | 0.08470 |
| 08-28 → 09-04 | 5457 / 779.6 | 82.43 | 0.10573 |
| 09-04 → 09-11 | 5831 / 833.0 | 84.43 | 0.10136 |
| 09-11 → 09-18 | 6440 / 920.0 | 71.57 | 0.07780 |
| **09-18 → 09-25** | **6000 / 857.1** | **53.57** | **0.06250 ← low** |
| **09-25 → 10-02** | **5757 / 822.4** | **64.71** | **0.07869** |

Two findings, pulling in opposite directions and both used:
- **Week-over-week the yield rebounded +25.9 %** (0.0625 → 0.0787) on a stock that fell a further **4.0 %**. Confirmations per unit of case-finding effort are back to the 09-12–18 level. The dip in positivity-proxy was transient. This is the strongest single argument that the mid-September fall was not a durable change in transmission.
- **Against the August baseline (mean of the three August blocks = 0.10169), the current yield is still −22.6 %.** So a real, month-scale erosion in positivity-proxy remains, on a stock that has drifted down only ~5 %. That is the strongest single argument that a shallow genuine decline is still running underneath the noise.

**(e) The unresolved pool — the death floor, re-established.** Pool = confirmed cases − confirmed deaths − recovered:

| Date | Arithmetic | Pool |
|---|---|---|
| 09-11 | 7113 − 3437 − 1692 | 1984 |
| 09-18 | 7614 − 3676 − 1864 | 2074 |
| 09-25 | 7989 − 3852 − 2033 | 2104 |
| **10-02** | **8442 − 4080 − 2213** | **2149 ← series high** |

Growth 09-25 → 10-02: ln(2149/2104)/7 = 0.021163/7 = **+0.00302/day = +0.30 %/day**.
Resolution vs incidence over the same week: deaths +228, recoveries +180 ⇒ **408 resolutions / 7 = 58.29/day**; incidence 453/7 = **64.71/day**. Resolution is **90.1 % of incidence**, down from 102.7 % last run — the pool is being fed slightly faster than it is drained again.
Implied mean residence = 2149/58.29 = **36.9 days**. At the 48.33 % apparent CFR the pool commits roughly 0.4833 × 2149 ≈ **1,039 further deaths**. For scale, a death curve running at 32.57/day and declining at r = −0.00909/day delivers 32.57 × (1 − exp(−0.00909 × 30))/0.00909 ≈ **855 deaths** over the next 30 days — comfortably inside the committed 1,039. **The pool therefore guarantees the death curve cannot collapse within the window**, which is the specific arithmetic behind holding death `peak_decline` below the mechanical model's value at +3/+4 and keeping death `plateau` high.

**(f) Investigation volume — still dark.** `national_suspected_cases_under_investigation` is frozen at **13393 (2026-08-04)**, now **59 days stale**; the last value anywhere in the series is 14673 (08-05). What survives is the *level*: a ~14,700-deep backlog of investigations remains nominally available for conversion into confirmations — a live `reacceleration` artefact channel I cannot monitor.

**(g) Suspected-case columns remain unusable.** `national_cumulative_suspected_cases` is non-monotone despite its name and frozen since 08-04; `national_cumulative_suspected_deaths` is stale at 2026-07-11.

### 4.7 Data-quality ledger — three of last run's defects resolved, one new

**Resolved.**
1. **The 09-23/24/25 grid-parse shift is confirmed as a parser artefact and overridden.** The mirror supplies recovered 1966 / 2001 / 2033 and isolation 893 / 848 / 828; `"resolution": "github_retained"` on every field. Last run's single largest unpriced risk — that case-finding effort had halved — is dead. The effort proxy is fully restored (§4.6(d)).
2. **The 09-16 death deletion has reverted.** The CSV again carries 2026-09-16 deaths = 3605, so the daily death series is gapless 09-11 → 10-02 and no day spans two.
3. **The 09-22 n°131 supersession produced no value change.** 09-22 remains 7820 / 3779 under the mirror.

**New.**
4. **A fifth entry in `outdated_INSP_reports.csv`:** report n°140 for 2026-10-01 superseded by n°141 (moved 2026-10-05T00:19:47Z). The 10-01 values now in the CSV (8376 / 4042) come from the re-issue. 10-01 is not a block endpoint, so the block arithmetic is unaffected; but this is the second consecutive run with a revision in flight inside the anchor fortnight.
5. **The grid parse is still shifted.** For 09-27 → 09-30 the parser puts that day's *new cases* into the deaths slot (49 / 55 / 53 / 76). Harmless here because the mirror overrides, and in fact useful (§4.1), but it means any future day the mirror does not cover is at risk of a bad parse.

Carried forward unchanged: 2026-08-06 corrupt as originally parsed (mirror 4120 used); 2026-08-05 carries only investigations = 14673; 08-12/13/14 had deaths in the recovered slot and the CSV carries repaired values; 08-08 and 08-25 are parser-preferred overrides on documented mirror/parser conflicts; the **2026-07-22 dump** is excess-adjusted in any window that spans it — none used here does.

### 4.8 Framing — what "now" is, and what therefore counts as a change

> **Anchor regime (cases) = SHALLOW, NOISY DECLINE — an eroding shelf, not a running decline.** Trailing-7 **64.71/day at 2026-10-02**; Friday-spine blocks **71.6 → 53.6 → 64.7**; seven-block drift **μ = −0.048/week = −0.00686/day** (t = −0.67, not separable from flat); week-to-week log SD **0.190**, i.e. ~4× the drift; 2-/3-/4-week windows −0.0198 / −0.0104 / −0.0067 per day but **1-week +0.0270**; Rt proxy on the drift **0.91** (Tg = 14; 0.90–0.92 over Tg = 12–16); halving ~101 days; level is **−28.6 %** below the 08-07→08-14 block peak of 90.57/day.
>
> **Anchor regime (deaths) = the same shape, slightly steeper and noisier.** Blocks **34.1 → 25.1 → 32.6/day**; drift **μ = −0.0637/week = −0.00909/day**; log SD **0.2155**; windows −0.0210 / −0.0122 / −0.0090 per day but 1-week **+0.0370**; Rt-equivalent **0.88**; halving 76 days; **−36.0 %** below the 50.86/day block peak. Unresolved pool **2,149 and growing**, committing ~1,039 further deaths.

Because the anchor is a *shallow* decline, `continued_trend` and `plateau` are genuine near-neighbours and I say so rather than manufacturing separation. The operational definitions below classify the **net** change at the horizon endpoint, read on the trailing-7 (or equivalently the completed weekly block) at `horizon_date`, versus the anchor trailing-7:

| Regime | Operational definition at the horizon | Threshold, cases | Threshold, deaths |
|---|---|---|---|
| `plateau` | **net near-zero change**: endpoint trailing-7 within a tolerance band of the anchor level. Band half-width **±12 % (cases)** / **±14 % (deaths)** — the wider death band reflects their smaller counts (Poisson SE of a 7-day mean is 4.7 % on cases, 6.6 % on deaths). Also the net home of any path that dips and rebounds, or rises and falls back | **57.0 – 72.5/day** at every horizon | **28.0 – 37.1/day** at every horizon |
| `continued_trend` | the shallow decline **persists**: endpoint below the plateau band but not decisively below the drift path | +1 46 – 57; +2 46 – 57; +3 44 – 57; +4 42 – 57 | +1 23 – 28; +2 23 – 28; +3 22 – 28; +4 19 – 28 |
| `peak_decline` | a **clear peak followed by sustained decline** — the current local peak is followed by a renewed, markedly steeper fall. Threshold = **25 % below the pure-drift path** at the horizon | ≲ 46 (+1); ≲ 46 (+2); ≲ 44 (+3); ≲ 42 (+4) | ≲ 23 (+1); ≲ 23 (+2); ≲ 22 (+3); ≲ 19 (+4) |
| `reacceleration` | the shelf **breaks upward** into sustained renewed growth, from renewed transmission, geographic extension, or a backlog/reconciliation release printing as a surge | ≳ 72.5/day | ≳ 37.1/day |

Threshold arithmetic, so a reader can reproduce it. Plateau half-width in rate terms t_k = ln(1.12)/days = 0.11333/days for cases: **0.01259 (+1, 9 d), 0.00708 (+2, 16 d), 0.00493 (+3, 23 d), 0.00378 (+4, 30 d)**; for deaths ln(1.14)/days = 0.13103/days: **0.01456, 0.00819, 0.00570, 0.00437**. Peak-decline threshold s_k = (ln 0.75 − 0.048·k_w)/days for cases: (−0.287682 − 0.0617)/9 = **−0.03882**; (−0.287682 − 0.1097)/16 = **−0.02484**; (−0.287682 − 0.1577)/23 = **−0.01937**; (−0.287682 − 0.2057)/30 = **−0.01645**. For deaths, with −0.0637·k_w: **−0.04107, −0.02708, −0.02161, −0.01869**.

**Two stated sensitivities, not buried.**
- **`continued_trend` and `plateau` are near-degenerate at +1**, separated by whether nine days of a −0.7 %/day drift shows through 19 %-SD weekly noise. It cannot be reliably told apart in advance, and the probabilities reflect that (0.34 vs 0.38 on cases). The robust short-horizon quantity is their **sum, 0.72 on cases and 0.70 on deaths** = P(the curve is not materially above or far below the current shelf at +1).
- **The robust decline quantity** is `continued_trend` + `peak_decline` = P(still net-declining at the endpoint) = **0.44 / 0.52 / 0.57 / 0.60** on cases, **0.45 / 0.53 / 0.58 / 0.60** on deaths. This is the number I would quote if asked for one, and unlike the individual cells it is insensitive to where I put the plateau band edges.

### 4.9 From the noise model to the numbers

**The projection.** Cumulative log-change from anchor to horizon, Δ_k, is modelled as a drift-plus-AR(1) random walk on weekly blocks. Two branches are computed and averaged, because ρ is estimated from six products and I do not trust it alone:

*Branch A (ρ = 0, pure drift).* Δ = μ · k_w; Var(Δ) = σ²k_w.
*Branch B (ρ = −0.15, shrunk mean reversion).* The first week's central change is μ + ρ(a_last − μ), where a_last is the realised last block ratio (+0.1890 cases, +0.2588 deaths); later weeks revert to μ. Variance of a k-step AR(1) sum: V(1) = 1, V(2) = 1.70, V(3) = 2.445, V(4) = 3.183, V(5) = 3.923 (in units of σ²), linearly interpolated at fractional k.

Horizons in weeks: +1 = 9/7 = 1.2857; +2 = 2.2857; +3 = 3.2857; +4 = 4.2857.

Cases, Branch B first-week central = −0.048 − 0.15 × (0.1890 + 0.048) = −0.048 − 0.03555 = **−0.08355/week**.

| | Branch A central Δ (r̄ /day) | Branch A s(r̄) | Branch B central Δ (r̄ /day) | Branch B s(r̄) |
|---|---|---|---|---|
| Cases +1 | −0.0617 (−0.00686) | 0.02388 | −0.0973 (−0.01081) | 0.02307 |
| Cases +2 | −0.1097 (−0.00686) | 0.01791 | −0.1453 (−0.00908) | 0.01638 |
| Cases +3 | −0.1577 (−0.00686) | 0.01494 | −0.1933 (−0.00840) | 0.01343 |
| Cases +4 | −0.2057 (−0.00686) | 0.01308 | −0.2413 (−0.00804) | 0.01164 |

Branch-B central endpoint trailing-7 (cases): 64.71 × exp(Δ) = **58.7 (+1), 56.0 (+2), 53.3 (+3), 50.8 (+4)/day**. Branch A: 60.8 / 58.0 / 55.3 / 52.7.

Normal probabilities over the §4.8 thresholds (Φ evaluated at the z shown), then averaged across branches:

**Cases, +1** — Branch A: z(−0.03882) = −1.339 ⇒ 0.090; z(−0.01259) = −0.240 ⇒ 0.405; z(+0.01259) = 0.815 ⇒ 0.792. Branch B: z = −1.215 ⇒ 0.112; z = −0.077 ⇒ 0.469; z = 1.015 ⇒ 0.845.
→ `peak_decline` (0.090+0.112)/2 = **0.101**; `continued_trend` (0.315+0.357)/2 = **0.336**; `plateau` (0.387+0.376)/2 = **0.382**; `reacceleration` (0.208+0.155)/2 = **0.182**.

**Cases, +2** → 0.163 / 0.359 / 0.289 / 0.190.
**Cases, +3** → 0.204 / 0.373 / 0.236 / 0.188.
**Cases, +4** → 0.234 / 0.385 / 0.201 / 0.182.

**Deaths** (μ = −0.0637, σ = 0.2155, a_last = +0.2588; Branch B first week = −0.0637 − 0.15 × 0.3225 = −0.11208/week), same construction:
**+1** → 0.138 / 0.322 / 0.378 / 0.163. **+2** → 0.200 / 0.351 / 0.282 / 0.168. **+3** → 0.240 / 0.371 / 0.227 / 0.163. **+4** → 0.267 / 0.388 / 0.191 / 0.155.

**Judgment adjustments applied on top, each named with what it rests on.**

1. **`reacceleration` nudged to a flat 0.17–0.19** (model: 0.155–0.190 cases, 0.155–0.168 deaths). *Rests on:* my own pre-committed indicator-2 trigger firing (09-30 = 76, 10-01 = 76); the yield rebound to 0.0787 (§4.6(d)); the unresolved pool at a series high with resolution back below incidence; a ~14,700-deep investigation backlog frozen for 59 days as a latent release channel (the random-walk model has no jump component for a dump or a new-health-zone extension, so it structurally under-states this cell); and a documented +369-case / +236-death reconciliation dump precedent. *Held down by:* 2-, 3- and 4-week Rt proxies of 0.76–0.91 on both metrics, and an isolation stock still drifting down.
2. **`peak_decline` shaded down ~0.02–0.03 at +3/+4** on both metrics (model 0.204–0.267 → CSV 0.19–0.23). *Rests on:* for deaths, the committed-death arithmetic in §4.6(e) — ~1,039 deaths are already committed in the pool against ~855 of projected output over 30 days, which makes a collapse mechanically very hard; for cases, the week-over-week yield rebound and the absence of any licensed species-matched pharmaceutical product for Bundibugyo virus (declared non-repo general knowledge), so control must rest on case-finding, isolation, contact tracing and burial practice, which characteristically produce a long tail rather than a collapse.
3. **`plateau` rounded up ~0.01–0.02 at +3/+4** to absorb (2), on the same long-tail argument plus the ~14,700 investigation backlog and 2,149 unresolved cases, which together argue there is unfinished business keeping incidence well above zero.
4. **Death change-probabilities set marginally above cases at every horizon** (0.68/0.66/0.64/0.63 vs 0.66/0.64/0.62/0.61). *Rests on:* deaths being the noisier series (weekly log SD 0.2155 vs 0.1895; block CV 13.7 % vs 9.8 %), and the regimes being defined on the *reported* series, so higher noise genuinely raises the chance the endpoint reads as a different regime. This preserves last run's ordering rather than flipping it again.
5. **No monotonicity imposed.** `any_substantial_change` falls across horizons on both metrics. *Why:* at +1 the drift moves the central only −6 % while the plateau tolerance is ±12 %, so "looks flat versus now" is the single most likely endpoint read and the taxonomy scores that as a change; by +4 the drift has carried the central to −21 %, below the plateau band, so "the shallow decline persisted" becomes modal. This is a property of an endpoint-comparison taxonomy applied to a shallow-drift anchor, and it is exactly the structure the spec's "point-in-time snapshot, not cumulative emergence" clause anticipates.

| Cases | +1 (10-11) | +2 (10-18) | +3 (10-25) | +4 (11-01) |
|---|---|---|---|---|
| `continued_trend` | 0.34 | 0.36 | 0.38 | **0.39** |
| `plateau` | **0.38** | 0.29 | 0.25 | 0.22 |
| `peak_decline` | 0.10 | 0.16 | 0.19 | 0.21 |
| `reacceleration` | 0.18 | 0.19 | 0.18 | 0.18 |
| **`any_substantial_change`** | **0.66** | **0.64** | **0.62** | **0.61** |
| *memo:* P(still net-declining) = CT + PD | 0.44 | 0.52 | 0.57 | 0.60 |

| Deaths | +1 (10-11) | +2 (10-18) | +3 (10-25) | +4 (11-01) |
|---|---|---|---|---|
| `continued_trend` | 0.32 | 0.34 | 0.36 | **0.37** |
| `plateau` | **0.38** | 0.29 | 0.25 | 0.23 |
| `peak_decline` | 0.13 | 0.19 | 0.22 | 0.23 |
| `reacceleration` | 0.17 | 0.18 | 0.17 | 0.17 |
| **`any_substantial_change`** | **0.68** | **0.66** | **0.64** | **0.63** |
| *memo:* P(still net-declining) = CT + PD | 0.45 | 0.53 | 0.58 | 0.60 |

### 4.10 Intervention effects supportable within the window

There is **no in-repo series for any intervention** — no vaccination, treatment, bed-capacity, burial or contact-tracing counts appear anywhere under `data/processed/`. The only quantitative proxy for response effort is `national_suspected_cases_in_isolation`, which is now restored and shows a stock drifting gently down (920.0 → 857.1 → 822.4 as weekly means, −6.8 % then −4.0 %) while confirmations fell 25 % then rose 21 % — i.e. effort is not driving the week-to-week swings. At the population-health level, the licensed Ebola vaccine and monoclonals are Zaire-species-specific and therefore do not cover Bundibugyo virus (declared non-repo qualitative input, §1), so **no pharmaceutical intervention effect is supported by the evidence within the forecast window**. Any decline must rest on non-pharmaceutical control plus susceptible depletion in the index zones, which matters for the *shape*: such control characteristically produces a stepwise erosion onto a long tail of hard-to-reach chains, punctuated by rebounds as new clusters surface — which is a fair description of the Friday-spine series 90.6 → 87.9 → 69.6 → 82.4 → 84.4 → 71.6 → 53.6 → 64.7.

---

## 5. Prior-vs-now delta

| Cell | Prior (2026-09-29) | Now (2026-10-06) | Driver |
|---|---|---|---|
| Anchor | 2026-09-26, 8067 / 3901 | **2026-10-02, 8442 / 4080** | Series advanced 6 days; mirror now covers the whole window (no PDF-only days) |
| Case regime label | "DECLINE, r = −0.0294/day, Rt ≈ 0.66, trailing-7 56.4/day, decelerating" | **"Shallow eroding shelf, drift −0.0069/day (t = −0.67), Rt ≈ 0.91, trailing-7 64.7/day and rising 5 days"** | The third confirming block did not arrive; it reversed +20.8 % |
| Method | Three-block slope fit, extrapolated | **Explicit drift+noise model (μ, σ, ρ) on 7 block ratios** | Two consecutive modal-cell misses from slope extrapolation |
| Largest single cell | 0.55 | **0.39** | σ/|μ| ≈ 4 ⇒ no regime read deserves high confidence at ≤ 4 weeks |
| Cases `continued_trend` | 0.55 / 0.49 / 0.44 / 0.41 | **0.34 / 0.36 / 0.38 / 0.39** | Definition changed (now "the shallow drift persists") **and** slope re-estimated; also re-sloped *upward* with horizon |
| Cases `plateau` | 0.24 / 0.27 / 0.30 / 0.31 | **0.38 / 0.29 / 0.25 / 0.22** | Now the modal +1 cell: nine days of a −0.7 %/day drift cannot clear a ±12 % tolerance band |
| Cases `peak_decline` | 0.12 / 0.14 / 0.15 / 0.16 | **0.10 / 0.16 / 0.19 / 0.21** | Flat at +1 (the rebound makes an immediate steepening unlikely); raised at +3/+4 where 3- and 4-week Rt < 0.92 has room to express |
| Cases `reacceleration` | 0.09 / 0.10 / 0.11 / 0.12 | **0.18 / 0.19 / 0.18 / 0.18** | **Roughly doubled.** Pre-committed trigger (two consecutive days ≥ 75) fired; +20.8 % week; yield rebounded 25.9 % |
| Cases `any_substantial_change` | 0.45 / 0.51 / 0.56 / 0.59 | **0.66 / 0.64 / 0.62 / 0.61** | Baseline moved again: under a near-flat anchor, almost any endpoint reads as a change |
| **P(still net-declining at endpoint)** | 0.67 / 0.63 / 0.59 / 0.57 | **0.44 / 0.52 / 0.57 / 0.60** | The comparable robust quantity. It has **fallen at short horizons and converged at long ones** — i.e. I am much less sure the decline is running *now*, about equally sure it will be running by month-end |
| Deaths vs cases ordering | deaths above cases | **deaths above cases (unchanged)** | Higher death noise, same direction; no second flip |
| Data quality | 1 supersession, 1 deletion, 1 grid shift | **3 of those resolved; 1 new supersession (n°140→n°141)** | Mirror caught up and overrode every parser conflict in the window |

---

## 6. Leading indicators (what would move this forecast most), with pre-committed responses

1. **The complete Sun–Sat week 10-04 → 10-10 against the 64.7/day anchor block.** Below ~**55/day** ⇒ the rebound was a one-week reversion and the shallow decline is intact ⇒ move ~0.06 from `plateau`/`reacceleration` into `continued_trend`/`peak_decline`. **58–72/day** ⇒ the shelf is confirmed ⇒ hold. Above ~**73/day** ⇒ a second consecutive up-week ⇒ this is a genuine reversal ⇒ raise `reacceleration` to ~0.30+ and relabel the anchor. **Any single day > ~200 is a reconciliation dump, not a turn** (precedent 07-22 = +369).
2. **Whether a third consecutive block ratio of the same sign finally appears.** The reinstated standard: I will not relabel the anchor again on fewer than **three** consecutive same-sign non-overlapping blocks, each clearing 1 SD (0.19 in log for cases, 0.22 for deaths). Current run: one positive block.
3. **Daily prints ≥ 75.** 09-30 and 10-01 both printed 76. Two more such days inside 10-03 → 10-10 would make four in a fortnight and tip `reacceleration` decisively.
4. **Yield per suspect-in-isolation (0.0787 at 09-26→10-02; August baseline 0.1017).** Back above ~0.095 ⇒ transmission has genuinely re-accelerated, not just reporting ⇒ raise `reacceleration` by ~0.08. Back below ~0.065 on a stable stock ⇒ the shelf is eroding again ⇒ raise `continued_trend`/`peak_decline` by ~0.06.
5. **Recoveries (25.7/day at 09-25→10-02).** The test that has now separated real movement from reporting volume three weeks running. If recoveries start tracking confirmations week-for-week, the common-driver hypothesis revives and ~0.08 should move out of `continued_trend` into `plateau`.
6. **Unresolved pool (2,149 at 10-02, +0.30 %/day; resolution 90.1 % of incidence).** Resumed growth above ~+0.7 %/day ⇒ deaths pinned up mechanically ⇒ raise death `plateau`. A clear fall with resolution back above 100 % ⇒ the death floor is lifting ⇒ raise death `continued_trend`/`peak_decline` by ~0.04.
7. **Apparent CFR (48.33 %, +0.0005 pt/day over three weeks).** A climb > ~0.10 pt/day ⇒ death backfill resumed ⇒ discount any further death rise as artefactual. A fall below ~47.5 % ⇒ deaths under-reported relative to cases ⇒ discount the death series specifically.
8. **Whether the parser grid shift repairs and whether the mirror keeps pace.** Every day in this anchor window was mirror-sourced; if the mirror stalls and PDF-grid parses take over while the grid is still shifted, anchor risk rises sharply. Watch `outdated_INSP_reports.csv` (now **5** entries) for further re-issues inside the anchor fortnight.
9. **`national_suspected_cases_under_investigation` (13393, 59 days stale).** If it resumes, the direct effort/yield decoupling test becomes usable again and would largely settle indicator 4.
10. **Report-number continuity.** Gapless n°132 (09-23) → n°142 (10-02 implied). Any gap of two or more numbers invalidates the week as a regime read — this is what falsified the 2026-08-11 false turn.

*(Retired this run: the stand-alone Sunday test. Sunday 09-27 printed 49, squarely in its "decline is compounding" range, and the week then rose 18 %. One weekday cannot carry a regime read on a series with this much within-week structure.)*

---

## 7. Key uncertainties

- **Whether the mid-September fall was a genuine step down that is now holding at a lower shelf, or an unusually low reporting week inside an ongoing slow erosion, cannot be resolved from the data in hand.** The week-over-week yield rebound (+25.9 %) favours the second; the −22.6 % yield gap against August favours the first. Both are priced: the first sits in `plateau`/`continued_trend`, the second in `continued_trend`/`peak_decline`.
- **The drift is not statistically significant.** μ = −0.048/week with SE 0.072 (t = −0.67). Everything in §4.9 that leans on "the shallow decline persists" rests on a point estimate I cannot distinguish from zero. The partial defence is that the 2-, 3- and 4-week windows all agree in sign on both metrics, and that the level is 28.6 % (cases) and 36.0 % (deaths) below the block peak.
- **σ is probably over-estimated.** The seven-block sample spans a period of genuine level change, so some of what I am calling noise is trend. That biases this forecast toward flatter, less confident probabilities. Given two consecutive over-confident misses, I regard that as the safer error, but it is a real distortion and it is why `continued_trend` never exceeds 0.39.
- **ρ is estimated from six products.** ρ = −0.30 (cases) / −0.25 (deaths) with SE ≈ 0.38. I shrink to −0.15 and average with ρ = 0, so the forecast is only mildly mean-reverting; if the true ρ is nearer −0.30 then `peak_decline` is under-weighted at +1 and `reacceleration` over-weighted.
- **The model has no jump component.** A reconciliation dump, a backlog release from the ~14,700-deep frozen investigation stock, or an extension into a fresh health zone would all produce a step the random walk cannot represent. That is the specific reason `reacceleration` is lifted above its mechanical value, but the size of that lift (+0.02 to +0.03) is a judgment, not a calculation.
- **Right-truncation is 4 days** (10-03 → 10-06 unreported), so the +1 horizon is nine days of pure forecast and the current bounce's near-term persistence is unobserved at the cutoff.
- **One supersession is in flight at 10-01** (n°140 → n°141) and the parser grid remains shifted. 10-01 is not a block endpoint, so the arithmetic is robust, but the exact anchor level is not fully settled.
- **Deaths and cases continue to move almost in lockstep** (−25 %/−26 % then +21 %/+30 %, CFR flat within 0.12 pt). At ~48 % apparent CFR with a 0–2 day measured lag this is epidemiologically expected, but it also means the two metrics provide less independent information than their separate rows imply; the recoveries test (§4.6(b)) is what argues they are not both being driven by a common reporting clock.
- **The Rt proxy depends on an assumed 14-day generation interval** (general knowledge, not in-repo). The Tg = 12–16 band gives 0.90–0.92 on the case drift and 0.87–0.90 on deaths — sub-1 throughout, so the qualitative read is insensitive; the *speed* implied for projection is not.
- **No onset-date curve, no geographic granularity, no tests-performed series, no positivity series, and no intervention series of any kind.** A national-only reported series cannot distinguish "the index zones are burning out while a new zone ignites" from "incidence is flat", and those have very different four-week futures.

---

## 8. Self-check

- **`continued_trend + any_substantial_change = 1`** at all 8 cells: cases 0.34+0.66, 0.36+0.64, 0.38+0.62, 0.39+0.61; deaths 0.32+0.68, 0.34+0.66, 0.36+0.64, 0.37+0.63. **All = 1.00** ✓
- **`any_substantial_change = plateau + peak_decline + reacceleration`**: cases 0.38+0.10+0.18 = 0.66 ✓, 0.29+0.16+0.19 = 0.64 ✓, 0.25+0.19+0.18 = 0.62 ✓, 0.22+0.21+0.18 = 0.61 ✓; deaths 0.38+0.13+0.17 = 0.68 ✓, 0.29+0.19+0.18 = 0.66 ✓, 0.25+0.22+0.17 = 0.64 ✓, 0.23+0.23+0.17 = 0.63 ✓
- All probabilities in **[0,1]**, to 2 decimals; no 0.00 and no 1.00 anywhere ✓
- Each regime read as the **net change in new confirmed cases / new confirmed deaths at the endpoint versus the anchor trajectory** (§4.8), never on the cumulative series; **no monotonicity forced** — `continued_trend` and `peak_decline` rise with horizon while `plateau`, `reacceleration` and `any_substantial_change` fall, with the reason given in §4.9 item 5 ✓
- **Row count: 2 metrics × 5 events × 4 horizons = 40 data rows** + 1 header ✓
- Header exactly `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`; `country` = `DRC` on every row ✓
- **Anchor: 2026-10-02 — 8442 cumulative confirmed cases, 4080 cumulative confirmed deaths** (INRB-UMIE mirror `latest_date` = 2026-10-02 on both columns). `days_from_anchor` = **9 / 16 / 23 / 30** ✓
- Horizons are the first four Sundays strictly after forecast_date: **2026-10-11 / 10-18 / 10-25 / 11-01**, verified in-repo via `dashboard_as_of_text` "Tuesday, 28 July 2026" + `dashboard_updated_relative` "Updated 70 days ago" ⇒ 2026-07-28 + 70 = 2026-10-06, 70 = 10 × 7 ⇒ 2026-10-06 is a Tuesday ✓
- **Prior scored** (§3): the 2026-09-29 +1 horizon is resolving to `plateau` (trailing-7 64.71/day at 10-02, inside the pre-committed 52–66 band), which the prior held at 0.24 against a modal 0.55 on `continued_trend`. Second consecutive modal-cell miss. All ten pre-committed leading indicators scored individually; indicator 2 fired, indicator 3 resolved as a parse artefact, indicator 7 (the third confirming block) failed. Consequences recorded and acted on: three-block clause reinstated, anchor relabelled, slope extrapolation replaced by an explicit noise model, `reacceleration` roughly doubled, the stand-alone Sunday test retired ✓
- **Reporting artefacts assessed, not discounted** (§4.6–4.7): report numbering gapless n°132 → n°142 across the rebound week; no dump (max +76 cases, +38 deaths vs precedent +369/+236); CFR flat at +0.0005 pt/day over three weeks ⇒ no backfill; recoveries flat at 24.1–25.7/day across a −25 % and a +21 % week ⇒ no common reporting driver in either direction; the SitRep's own printed daily new-case cell (recovered from the parser/mirror conflict log) independently confirms 49/55/53/76 for 09-27→09-30; three prior defects resolved (grid shift overridden, 09-16 death restored, 09-22 confirmed), one new supersession (n°140 → n°141 at 10-01, not a block endpoint) ✓
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/uganda/numerical_data_uganda_metadata.json` (calendar only), or `reasoning/2026-09-29_turning-point-forecast.md` / `forecasts/turning_points/2026-09-29.csv` (prior probabilities, pre-committed bands and triggers, dump adjustments). The only non-repo inputs are the two declared qualitative ones in §1 ✓
- All arithmetic performed by hand and shown; **no code was written or executed** ✓
