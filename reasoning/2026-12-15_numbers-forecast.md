# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date 2026-12-15** (Tuesday) · information cutoff 2026-12-15T06:08Z · country **DRC only**
**Output:** `forecasts/numbers/2026-12-15.csv` (16 rows)

Scope: reported **confirmed** cases and confirmed deaths in the DRC national series. Not curve-shape
change, not spillover, not under-ascertainment. Population-level surveillance counts only. No
operational biological, laboratory, clinical or protocol content is used, sought or reproduced; the
sources read here are count tables and provenance metadata. All arithmetic was done by hand; no code
was run.

---

## 1. Sources read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` (whole file, 204 data rows, 2026-05-14 → **2026-12-12**) | The entire count basis: anchor, daily and weekly increments, isolation occupancy, recoveries |
| `data/processed/DRC_numerical_data_daily_metadata.json` (whole file) | Provenance; latest fetched values; stale columns; INSP SitRep **N212 (12-12-2026) VF**; GitHub/parser conflict log |
| `data/processed/outdated_INSP_reports.csv` (all 6 lines) | Republication history — 5 entries, latest **2026-10-05**, unchanged for 10 rounds |
| `data/processed/README_bdbv2026_mobility_data.md` (listed; mirror is static/pre-outbreak) | No temporal driver for Dec 2026 / Jan 2027 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda frozen at 20 cases / 2 deaths; file ends 2026-07-28. Contributes nothing to a DRC count forecast |
| `forecasts/numbers/2026-12-08.csv`, `2026-12-01.csv`, `2026-11-24.csv` | Prior published quantiles, for scoring (§3) |
| `reasoning/2026-12-08_numbers-forecast.md` (whole file) | Prior method, σ and ρ conventions, baseline conventions, realised level-error history. **A prior, not a template** — §3.4 lists what I changed |

### Data-quality notes taken from the files themselves

1. Metadata agrees with the combined CSV at the anchor: `latest_date 2026-12-12`,
   `national_cumulative_confirmed_cases` = **13210**, `national_cumulative_confirmed_deaths` = **6598**,
   recovered 3721, isolation 1082. Two routes (curated GitHub feed and the INSP SitRep fallback) agree
   on the cumulative values.
2. `github_parser_conflicts` records **every day 2026-12-06 … 2026-12-12** as a parser failure: the
   parser read 82/52, 48/32, 68/29, 81/50, 68/50, 53/30, 52/23 for cumulative cases/deaths where the
   GitHub feed reads 12840/6384 … 13210/6598. Those parser numbers are exactly the **daily increments**
   — the SitRep layout changed and the parser is reading the "new today" cell. `github_retained` is the
   right resolution, and the match with the GitHub-derived differences is an **independent confirmation
   of the anchor week's daily path** (§4). It is also a standing reminder that the pipeline can mis-read
   a SitRep; that is priced into width, not into the median.
3. Three columns remain long stale: `national_cumulative_suspected_cases` (270, 2026-08-04),
   `national_cumulative_suspected_deaths` (91, 2026-07-11),
   `national_suspected_cases_under_investigation` (**13393, 2026-08-04 — 130 days stale**). All three
   are listed under `insp_fallback.missing_columns` for 2026-12-12.
4. Missing rows/cells elsewhere in the file (no row for 2026-11-02; cases and deaths blank on 2026-10-07
   and 2026-10-08; isolation blank on 2026-10-25) fall on no Saturday, so **every weekly increment used
   below is the exact difference of two observed cumulative endpoints**.
5. `national_suspected_cases_in_isolation` has duplicate consecutive readings (1681/1681, 1743/1743 in
   mid-November) and implausible jumps (651 on 11-09 → 1676 on 11-11; 2124 on 11-22 → 1161 on 11-23).
   Used **directionally only**, never as a level.
6. `outdated_INSP_reports.csv` has had no new entry since 2026-10-05 (10 forecast rounds).

### Intervention effects

The repository contains **no** vaccination-coverage series, no ring-vaccination or therapeutic-deployment
record, no response-capacity indicator and no narrative source; the mobility mirror is static or
pre-outbreak. I therefore cannot attribute the autumn/winter plateau in cases, the November isolation
surge and its unwinding, or the recent rise in the death:case ratio to any specific pharmaceutical or
non-pharmaceutical intervention. I neither insert a step-change for one nor exclude one. The forecast is
empirical: level, weekly ratio and death:case ratio read off the series, attributed to nothing.

---

## 2. Frame (verified against the files, not taken on trust)

- `forecast_date` = **2026-12-15**, a Tuesday (runtime contract). Consistent with the series: the prior
  round established 2026-12-05 as a Saturday, so 12-06 Sun … **12-12 Sat**, 12-13 Sun, 12-14 Mon,
  **12-15 Tue** ✔.
- `anchor_date` = **2026-12-12** — the last row of `DRC_numerical_data_daily.csv` and the latest date at
  or before the cutoff with a reported cumulative confirmed case or death value. It is a **Saturday**.
- Anchors: `national_cumulative_confirmed_cases` = **13210**; `national_cumulative_confirmed_deaths` =
  **6598**.
- First four Sundays strictly after 2026-12-15: **2026-12-20 (+1)**, **2026-12-27 (+2)**,
  **2027-01-03 (+3)**, **2027-01-10 (+4)** ✔ (matches the runtime contract).
- `days_from_anchor`: 12-12 → 12-20 = **8**; → 12-27 = **15**; → 2027-01-03 = **22**; → 01-10 = **29**.
- `new` at **+1** = the increase over 2026-12-13 … 2026-12-20 inclusive — an **8-day bridging interval**
  (Sun, Mon, Tue, Wed, Thu, Fri, Sat, Sun: a full week **plus an extra Sunday**). `new` at +2…+4 = the
  7 days ending each horizon date. `cumulative` = anchor + the sum of `new` on each path.
- **Grid.** The anchor is a Saturday, so all weekly increments are read on the **Sun–Sat grid ending
  each Saturday**; the last complete week ends exactly at the anchor and no horizon window straddles a
  partially-observed week. This is the **same grid as last round** (anchor 12-05, also a Saturday), so
  every round-to-round comparison of σ, "the last week" and the noise statistics below is **like for
  like** — unlike last round, where a Mon–Sun → Sun–Sat re-alignment confounded the comparison. That
  matters for §7.2.

---

## 3. Scoring the previous rounds

### 3.1 The 2026-12-08 round (+1 target 2026-12-13) — *partially* observable

That round anchored at 2026-12-05 (cases 12758, deaths 6332) and forecast an 8-day +1 window
2026-12-06 … 2026-12-13. The series ends **2026-12-12**, so **7 of those 8 days are observed**.

Observed 12-06 … 12-12: cases 13210 − 12758 = **452** (64.57/day); deaths 6598 − 6332 = **266**
(38.00/day).

Completing the window needs one Sunday. I use the day-of-week factors of §5.4 rather than flat
proration, because Sundays are measurably soft (case factor 0.9580; the last four Sundays' deaths ran
25, 22, 26, 52, mean 31.25 against ~38.6/day overall):

- cases 8-day estimate = 452 + 0.9580 × 64.57 = 452 + 61.9 = **514**
- deaths 8-day estimate = 266 + 32 = **298**

| metric | 12-08 median (8 d) | estimated outturn | log error ln(obs/med) |
|---|---|---|---|
| cases new +1 | 519 | 514 | ln(0.990366) = **−0.009681** (forecast ~1.0 % high) |
| deaths new +1 | 284 | 298 | ln(1.049296) = **+0.048125** (forecast ~4.7 % low) |

Placing those in the published bands (that round's σ_L = 0.125714 cases, σ_R = 0.180190 deaths, shared
exponents w of §7.2): cases −0.009681/0.125714 = −0.077 w-units → inside lo10 (w = 0.150840) → ≈ **46th
percentile**. Deaths +0.048125/0.180190 = +0.267 → between hi10 (0.150840) and hi20 (0.301427) → ≈
**59th percentile**. **The best-centred pair in the scoring record.** The large upward reset of λ_D
(244 → 255) that I made last round was the right direction; it was simply too small.

Caveat stated plainly: the completion assumes a typical Sunday. If Sunday 12-13 ran like 12-06 (+82
cases, +52 deaths), the outturns would be 534 (+2.9 % above the case median) and 318 (+12.0 % above the
death median, ≈72nd pct). Either way the **sign** is secure: cases a shade high, deaths low.

### 3.2 The 2026-12-01 round — +1 fully observed, +2 nearly

Anchor 2026-11-29 (cases 12366, deaths 6082).

- **+1, target 12-06, 7 days, fully observed.** Cases 12840 − 12366 = **474** vs median 468 →
  ln(474/468) = +0.012739 ≈ **53rd pct**. Deaths 6384 − 6082 = **302** vs median 245 → ln(302/245) =
  **+0.209222**. That round's death +1 σ_R = ln(317/245)/1.6449 = 0.257341/1.6449 = 0.156448, so
  0.209222/0.156448 = **+1.337 w-units**, essentially exactly hi80 (w = 1.332864) → ≈ **90th
  percentile**. A near-breach of the 80 % band and the worst death miss in the record.
- **+2, target 12-13 (window 12-07…12-13), estimated as in §3.1.** Cases 13272 − 12840 = **432** vs
  median 465 → ln = **−0.073625** (~7.1 % high, ≈32nd pct); deaths 6630 − 6384 = **246** vs median 243
  → +0.012270 ≈ **53rd pct**.

### 3.3 The 2026-11-24 round — +1 and +2 fully observed, +3 nearly

Anchor 2026-11-20 (cases 11762, deaths 5775).

- **+1 (9 d, target 11-29):** cases 604 vs median 560 (+7.6 %, ≈64th pct); deaths 307 vs median 299
  (+2.7 %, ≈54th pct).
- **+2 (target 12-06):** cases 474 vs median 433 → ln = +0.090498 (≈74th pct); deaths 302 vs median 233
  → ln = +0.259288; σ_R = ln(336/233)/1.6449 = 0.222457 → +1.166 w-units → ≈ **72nd pct**.
- **+3 (target 12-13, estimated):** cases ≈ 432 vs median 425 (+1.6 %); deaths ≈ 246 vs median 230
  (+6.7 %).

### 3.4 Running record and what I changed because of it

**Cases.** The last six scoreable medians erred +7.6 %, +9.0 %, +1.6 %, +1.3 %, −7.1 %, −1.0 % — no
systematic bias; all inside the central 80 %. The realised level-error history of the four-read λ₀
construction, ln(realised +1 rate / λ₀), is now **+0.062, +0.099, +0.003, +0.041, −0.100, +0.005,
−0.015, +0.055, −0.027, −0.022** (the last from §3.1: 514/1.138 = 451.7/week against λ₀ = 460 →
ln(451.7/460) = −0.018; I carry −0.022 as the midpoint of the two Sunday scenarios). Mean **+0.0101**,
rms √(0.029841/10) = **0.0546** (was 0.0571).

**Deaths.** The last six medians were **+2.7 %, +25.3 %, +0.4 %, +6.7 %, +5.3 %, +4.7 % low** — *five
of six under-forecasts*, two of them badly (12-01 +1 at the 90th pct; 11-24 +2 at the 72nd). Realised
death level log errors: +0.219, −0.002, −0.174, +0.078, +0.014, −0.006, +0.179, **+0.028**; rms
√(0.117382/8) = **0.1211**, and the **last five are all positive**. This is the clearest signal in the
record and drives the biggest change this round.

**Four changes made this round, each traceable to a specific finding:**

1. **The death level is reset upward again (λ_D 255 → 265) and the death path is made FLAT, not
   declining.** Last round I argued the 276-death week was the lagged "echo" of the 497-case week and
   published a path stepping *down* ~10 % from the anchor week. The follow-up week came in at **266**,
   and the *lagged* ratio rose to 0.605 (§6.3) — the echo explanation no longer absorbs the move. Two
   consecutive same-window ratios of 0.627 and 0.588 against a 28-day base of 0.5616 is a genuine
   re-levelling. **I abandon the step-down.** Largest change this round.
2. **The case path is made slightly flatter** (0.995/0.993/0.991/0.989, geometric mean 0.9920, vs last
   round's 0.9900). The added week (452 after 440) flattened the 6-week log-linear fit from 0.9882 to
   **0.99978** (t = −0.019) and lifted the 3-week block read to **1.0085** (§5.2); isolation occupancy
   stopped falling within the week (§5.3).
3. **Widths are narrowed ~13 % for cases and ~7 % for deaths**, partially reversing last round's
   widening. Unlike last round this is like-for-like on the same Sun–Sat grid, and *every* input fell:
   6-week residual sd 0.0596 → **0.0484**; recent-8 weekly innovation sd 0.0861 → **0.0787**; λ₀
   level-error rms 0.0571 → **0.0546**. Twenty rounds have now produced **zero** 90 %-band breaches
   against ≈2.0 expected (P = 0.9²⁰ = 0.122), moderate evidence the bands are generous.
4. **The death σ multiple is raised 1.30 → 1.38 × the case σ**, so the absolute death narrowing is only
   about half the case narrowing. Grounds: the realised death level-error rms (0.1211) is **2.22 ×** the
   case figure (0.0546), and the main way this forecast fails is the death ratio continuing to climb.

---

## 4. The data window

Weekly increments on the **Sun–Sat grid ending each Saturday** (later cumulative − earlier cumulative;
both endpoints observed in every row):

| wk # | week ending (Sat) | cum. cases | new cases | cum. deaths | new deaths | same-week d:c |
|---|---|---|---|---|---|---|
| 9 | 10-03 | 8544 | 477 | 4114 | 213 | 0.447 |
| 10 | 10-10 | 8978 | 434 | 4336 | 222 | 0.512 |
| 11 | 10-17 | 9455 | 477 | 4561 | 225 | 0.472 |
| 12 | 10-24 | 9964 | 509 | 4841 | 280 | 0.550 |
| 13 | 10-31 | 10467 | 503 | 5103 | 262 | 0.521 |
| 14 | 11-07 | 10920 | 453 | 5323 | 220 | 0.486 |
| 15 | 11-14 | 11376 | 456 | 5568 | 245 | 0.537 |
| 16 | 11-21 | 11821 | 445 | 5810 | 242 | 0.544 |
| 17 | 11-28 | 12318 | 497 | 6056 | 246 | 0.495 |
| 18 | 12-05 | 12758 | 440 | 6332 | 276 | 0.627 |
| **19** | **12-12** | **13210** | **452** | **6598** | **266** | **0.588** |

**Daily reconciliation of the anchor week** (12-06 … 12-12). Cases +82, +48, +68, +81, +68, +53, +52 =
**452** ✔. Deaths +52, +32, +29, +50, +50, +30, +23 = **266** ✔. These exact increments also appear,
independently, as the mis-parsed `parser_value` fields for 12-06…12-12 in `github_parser_conflicts`
(§1 note 2), so the week's daily path is confirmed by two routes. No single-day spike; the largest case
day (+82, Sun 12-06) is a Sunday, which is unusual — Sundays are normally soft.

**The central fact: an eleven-week plateau in cases.** Weeks 9–19 are 477, 434, 477, 509, 503, 453, 456,
445, 497, 440, 452 — sum **5143**, mean **467.5**, range 434–509, first 477, last 452. First five
(wk 9–13) sum **2400** (mean 480.0, centre wk 11); last five (wk 15–19) sum **2290** (mean 458.0, centre
wk 17): 2290/2400 = 0.954167, ln = −0.0469214, over 6 weeks of centre separation → −0.00782023 →
**0.99221/week**. There is still no turning point in these numbers — only a very slow drift.

**Deaths over the same eleven weeks:** 213, 222, 225, 280, 262, 220, 245, 242, 246, 276, 266 — sum
**2697**, mean **245.2**. The last two weeks (276, 266) are the two highest since w/e 10-24 (280). The
contrast with the flat case series is the structural story of this round.

**Right-truncation / backlog check.** The anchor day 12-12 is the week's **smallest** case increment
(+52) and smallest death increment (+23), and the last three days taper (68, 53, 52 cases; 50, 30, 23
deaths). That is a genuine right-truncation **risk flag** — but the day-of-week table in §5.4 shows
Friday is structurally the weakest day (factor 0.84) and Saturday only average (1.01), so most of the
taper is day-of-week, not a missing backlog. I therefore do **not** inflate the median for it; it is
instead one reason λ₀ is not set below the 14-day rate, and one reason the right tail stays open. No
backlog dump is present in the window (the in-repo precedent, +369 cases / +236 deaths on 2026-07-22, is
nothing like anything since). `outdated_INSP_reports.csv` has had no new entry since 2026-10-05.

---

## 5. Cases

### 5.1 Level at the anchor (λ₀)

| read | arithmetic | weekly rate |
|---|---|---|
| last week (w/e 12-12) | 13210 − 12758 | **452** |
| trailing 14 d | (13210 − 12318)/2 = 892/2 | **446.0** |
| trailing 21 d | (13210 − 11821)/3 = 1389/3 | **463.0** |
| trailing 28 d | (13210 − 11376)/4 = 1834/4 | **458.5** |
| 10-week plateau mean (wk 10–19) | 4666/10 | **466.6** |
| 11-week mean (wk 9–19) | 5143/11 | **467.5** |
| 6-week log-linear fit at wk 19 (§5.2) | e^6.12370189 | **456.6** |
| 10-week log-linear fit at wk 19 (§5.2) | e^6.12537355 | **457.3** |

The four-read construction used in every previous round (last week, 14-day, 21-day, plateau mean):
(452 + 446.0 + 463.0 + 466.6)/4 = 1827.6/4 = **456.9**.

I set **λ₀ = 457 cases/week** (65.3/day) — the mean of that figure and the two log-linear fits:
(456.9 + 456.6 + 457.3)/3 = 1370.8/3 = **456.93 → 457**. Three constructions that use the data very
differently land within 0.15 % of each other: the strongest level agreement in this file's history.

Named judgement calls:

- λ₀ sits **above** the last observed week (452) and the 14-day rate (446), **below** the 21-day (463),
  28-day (458.5) and plateau (466.6) reads. The upward pull comes from the longer windows.
- Lag-1 autocorrelation of weekly case log-innovations over the last eight changes is **r₁ = −0.481**
  (§5.2) — strongly mean-reverting. The last innovation was +0.0269 (440 → 452), a mild up-step, so r₁
  leans the next step **mildly down**. That is why I did not push λ₀ toward the plateau mean of 466.6
  despite three of the six reads sitting above it.
- Counter-evidence I did **not** follow: the last three days ran 68 + 53 + 52 = 173 → 57.7/day =
  404/week. Three days is far too short a base and §4 attributes most of that taper to day-of-week. It
  is instead one of the reasons the left tail stays open.
- Realised level-error history of this construction (§3.4): mean **+0.0101**, rms **0.0546**. The small
  residual *upward* bias (forecasts slightly low on average) argues against shading λ₀ down; I did not.

### 5.2 Growth: eight structural estimates, plus trends and noise

All logs natural. Values used repeatedly: ln434 = 6.0730446, ln440 = 6.0867748, ln445 = 6.0980743,
ln452 = 6.1136822, ln453 = 6.1158922, ln456 = 6.1224928, ln477 = 6.1675165, ln497 = 6.2085900,
ln503 = 6.2205902, ln509 = 6.2324478.

- **6-week log-linear fit** on weeks 14–19 (453, 456, 445, 497, 440, 452), t = 0…5. Σln = 36.7455063,
  mean **6.12425105**. Deviations −0.00835885, −0.00175825, −0.02617675, +0.08433895, −0.03747625,
  −0.01056885 (Σ = 0 ✔). Σ(t−2.5)·dev = +0.02089713 + 0.00263738 + 0.01308838 + 0.04216948 − 0.05621438
  − 0.02642213 = **−0.00384414**; Σ(t−2.5)² = 17.5 → slope **−0.000219665** → **0.99978/week**.
  Fitted level at t = 5: e^(6.12425105 − 0.00054916) = e^6.12370189 = 452 × e^0.01001969 = **456.6**.
- **5-week fit** (456, 445, 497, 440, 452), mean 6.12592282: Σ(t−2)·dev = +0.00686004 + 0.02784852 + 0
  − 0.03914802 − 0.02448124 = −0.0289207; /10 → **0.99711/week**.
- **4-week fit** (445, 497, 440, 452), mean 6.12678033: Σ(t−1.5)·dev = +0.04305905 − 0.04090484
  − 0.01999724 − 0.01964720 = −0.03749023; /5 → **0.99253/week**.
- **3-week fit** (497, 440, 452): slope = (ln452 − ln497)/2 = −0.0949078/2 → **0.95366/week**.
- **Fortnight blocks.** 11-29…12-12 = 892; 11-15…11-28 = 12318 − 11376 = 942. 892/942 = 0.946921;
  ln = −0.0545395; /2 → **0.97310/week**.
- **Three-week blocks.** 11-22…12-12 = 1389; 11-01…11-21 = 11821 − 10467 = 1354. 1389/1354 = 1.025849;
  ln = +0.0255200; /3 → **1.00854/week**.
- **Four-week blocks.** 11-15…12-12 = 1834; 10-18…11-14 = 11376 − 9455 = 1921. 1834/1921 = 0.954711;
  ln = −0.0463544; /4 → **0.98848/week**.
- **10-week log-linear fit** on weeks 10–19, t = 0…9. Σln = 61.4391054, mean **6.14391054**;
  Σ(t−4.5)² = 82.5; Σ(t−4.5)·dev = +0.31889673 − 0.08262086 − 0.22134315 − 0.11501949 + 0.01400917
  − 0.00511913 − 0.03383814 + 0.16169865 − 0.19997509 − 0.13602753 = **−0.33984480**; slope
  **−0.00411933** → **0.99589/week**. Fitted at t = 9: e^(6.14391054 − 0.01853699) = e^6.12537355 =
  452 × e^0.01169135 = **457.3**.

**Simple mean of the eight: 7.90909/8 = 0.98864.** Median of the eight = (0.99253 + 0.99589)/2 =
**0.99421**. Excluding the 3-week fit — a two-point slope resting entirely on the 497 outlier — the mean
is 6.95543/7 = **0.99363**. Log-sd of the eight = √(0.002213303/7) = **0.0178**.

**Endpoint trends** (noisier, for completeness): 1-step 452/440 → 1.0273; 5-step 452/453 → 0.99956;
6-step 452/503 → 0.98234; 9-step 452/434 → 1.00453.

**Regression residual sd (6-week).** Residuals −0.00890801, −0.00208775, −0.02628658, +0.08444878,
−0.03714675, −0.01001969 (Σ = 0 ✔); Σr² = 0.0000793526 + 0.0000043587 + 0.0006909843 + 0.0071316004 +
0.0013798811 + 0.0001003942 = **0.0093865713**; /4 = 0.0023466428 → **s = 0.0484** (last round 0.0596 on
the same grid). Slope SE = 0.0484/√17.5 = 0.011570; **t = −0.019** — the flattest the case slope has
ever read. t₄ = 2.776 → ±0.032118 → slope CI [−0.032338, +0.031898] → **weekly-ratio 95 % CI
[0.9682, 1.0324]**, straddling 1.0 and narrower than last round's [0.9499, 1.0280].

**Noise structure.** The ten week-to-week log changes over weeks 9→19 are −0.0944719, +0.0944719,
+0.0649313, −0.0118578, −0.1046980, +0.0066006, −0.0244185, +0.1105157, −0.1218152, +0.0269074;
Σ = −0.0538345, mean −0.00538345; Σx² = 0.06158473; Σ(x−m)² = 0.06158473 − 10(0.00538345)² =
**0.06129493**; /9 → **innovation sd 0.0825**. Over the **last 8** changes only: Σ(x−m)² = 0.04337261,
/7 → **sd 0.0787** (last round 0.0861). Lag-1 over the last 8: Σd_t·d_{t+1} = −0.0208444 →
**r₁ = −0.0208444/0.04337261 = −0.481** (last round −0.251): the series alternates strongly.

### 5.3 Corroborating indicators

**`national_suspected_cases_in_isolation` — the fall has stalled.** Weekly means on the Sun–Sat grid:
w/e 11-14 = 8548/7 = **1221.1**; w/e 11-21 = 13212/7 = **1887.4**; w/e 11-28 = 9190/7 = **1312.9**;
w/e 12-05 = 8039/7 = **1148.4**; **w/e 12-12 = (970+1013+1073+1082+1053+1083+1082)/7 = 7356/7 =
1050.9**. Week-on-week the level is still falling (−8.5 %), but *within* the anchor week it has turned:
1019 on 12-05 (an 8-week low) → 1073, 1082, 1053, 1083, **1082** on 12-12. Directionally this no longer
supports an accelerating decline; it supports a **plateau**. Main reason the case ratio path is flatter
than last round (§5.4) and the right skew is not trimmed further (§7.2). **Not** used as a level.

**`national_cumulative_recovered_cases` — fell sharply this week.** Weekly: w/e 11-14 143; 11-21 182;
11-28 141; 12-05 190; **12-12 3721 − 3596 = 125** — the lowest in five weeks, while deaths stayed at
266, so the resolved-outcome mix shifted toward deaths (§6.3). Recoveries lag confirmation by ~2–3
weeks; used only for the resolved-outcome ratio.

**Unresolved confirmed pool** = cases − deaths − recoveries: 11-14 **2725**; 11-21 2746; 11-28 2856;
12-05 2830; **12-12 13210 − 6598 − 3721 = 2891**. Resolutions this week (266 + 125 = 391) ran below new
confirmations (452), so the pool grew by 61. A growing pool of ~2900 keeps weekly reported deaths
supplied even if confirmations fall — the main reason the death path is flat rather than declining
(§6.4) and why the death lower bound stays well above zero.

**`national_suspected_cases_under_investigation`:** 13393 at 2026-08-04, now **130 days stale**. An
unresolved pool of that nominal size keeps batch confirmation theoretically live (07-22 precedent:
+369 cases in one day). Priced into the **right tail only**, never the median.

### 5.4 Central path for cases

**Weekly ratios: 0.995 (+1), 0.993 (+2), 0.991 (+3), 0.989 (+4).** Geometric mean: 0.995 × 0.993 =
0.988035; × 0.991 = 0.979143; × 0.989 = 0.968372; ln = −0.032136; /4 = −0.008034 → **0.99200/week**.

Three named judgement calls:

1. **Flatter than last round (0.9920 vs 0.9900).** Four things moved that way with the extra week: the
   6-week fit went 0.9882 → **0.99978** with t = −0.019; the 3-week block read is **1.00854** (above 1);
   the case week rose 440 → 452; and isolation occupancy stopped falling within the week (§5.3). Against
   that, the 4-week blocks (0.98848) and the fortnight blocks (0.97310) still read below 1, which is why
   the path is not flat.
2. **Still only just below 1, and no turning point is imposed.** The published geometric mean (0.9920)
   sits just below the median of the eight structural estimates (0.99421) and just above the
   outlier-including mean (0.98864). The 6-week slope CI is [0.9682, 1.0324]. **No floor, end date,
   re-acceleration or epidemic end is imposed.**
3. **Mild steepening (0.995 → 0.989), not a constant ratio**, because further out the longer-window
   reads (all < 1: four-week blocks 0.98848, halves 0.99221, ten-week fit 0.99589) deserve more weight
   relative to the short fits (≈1). Step 0.2 points/week; the whole path stays well inside the slope CI.

**Bridging-interval scaling at +1 (named judgement call).** The +1 window is 8 days with **two Sundays**.
Day-of-week sums over the last four complete weeks (11-15 … 12-12; total 1834 cases, 65.50/day):

| | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| 11-15→11-21 | 56 | 72 | 109 | 67 | 43 | 39 | 59 |
| 11-22→11-28 | 65 | 69 | 66 | 68 | 87 | 78 | 64 |
| 11-29→12-05 | 48 | 60 | 58 | 66 | 67 | 51 | 90 |
| 12-06→12-12 | 82 | 48 | 68 | 81 | 68 | 53 | 52 |
| 4-wk sum | 251 | 249 | 301 | 282 | 265 | 221 | 265 |
| **4-wk mean** | **62.75** | 62.25 | 75.25 | 70.50 | 66.25 | 55.25 | 66.25 |
| **factor** | **0.9580** | 0.9504 | 1.1489 | 1.0763 | 1.0115 | 0.8435 | 1.0115 |

(Column sums total 1834 ✔.) An 8-day Sun→Sun window is therefore worth (7 + 0.9580)/7 = **1.13686**
weeks rather than the naive 8/7 = **1.142857**. Last round the same calculation gave 1.1300 and I hedged
to 1.136; December Sundays have been firmer (12-06 was +82), so the direct estimate has risen. I use a
3:1 blend toward the direct estimate: 0.75 × 1.13686 + 0.25 × 1.142857 = 0.852645 + 0.285714 =
**1.13836 → 1.138**, carrying the residual in the width (§7.2). The baselines in §5.5 deliberately use
the naive 8/7 so this adjustment must earn its keep.

Medians:

- +1: 457 × 0.995 = 454.715 /week → × 1.138 = 517.47 → **517** (8 days, 64.7/day)
- +2: 454.715 × 0.993 = 451.53 → **452** (7 days, 64.5/day)
- +3: 451.53 × 0.991 = 447.47 → **447** (63.9/day)
- +4: 447.47 × 0.989 = 442.55 → **443** (63.3/day)

**Case medians (new): 517 / 452 / 447 / 443**; 29-day total **1859** (64.1/day).
**Cumulative:** 13210 + 517 = **13727** → +452 = **14179** → +447 = **14626** → +443 = **15069**.

Cross-checks. The +1 median is 64.7/day against 64.6/day in the anchor week, 63.7/day over 14 days,
66.1/day over 21 days and 65.5/day over 28 days — squarely inside the recent daily range. The
7-day-equivalent path 455 → 452 → 447 → 443 begins essentially at the observed last week and fades ~2 %
over four weeks. That is the intended shape: λ₀ steps up only 1.1 % from 452, then decays.

| scenario (29 days from anchor) | new cases | cum. at 2027-01-10 |
|---|---|---|
| flat at the last week (452/wk, 8/7 at +1) | 1873 | 15083 |
| flat at λ₀ = 457/wk (1.138 at +1) | 1891 | 15101 |
| **this forecast** | **1859** | **15069** |
| flat at the 11-week plateau mean (467.5/wk) | 1934 | 15144 |
| 6-week fit 0.99978/wk continued from 456.6 | 1890 | 15100 |
| 10-week fit 0.99589/wk continued from 457.3 | 1857 | 15067 |

### 5.5 Baseline benchmarking (required)

Four naive baselines built from the series alone. All use the **naive 8/7 = 1.142857** scaling at +1.

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 2027-01-10 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (452) | 517 | 452 | 452 | 452 | 1873 | 15083 |
| **B2** last week-on-week ratio (1.027273) continued from 452 | 531 | 477 | 490 | 503 | 2001 | 15211 |
| **B3** 6-week fit continued (456.6 at wk 19, × 0.99978/wk) | 522 | 456 | 456 | 456 | 1890 | 15100 |
| **B4** 4-week mean held constant (1834/4 = 458.5) | 524 | 459 | 459 | 459 | 1901 | 15111 |
| **this forecast** | **517** | **452** | **447** | **443** | **1859** | **15069** |

Arithmetic. B1: 452 × 1.142857 = 516.57 → 517. B2: 452/440 = 1.027273; 452 × 1.027273 = 464.33,
× 1.142857 = 530.66 → 531; then 464.33 × 1.027273 = 476.99 → 477 → 490.00 → 490 → 503.36 → 503.
B3: 456.6 × 0.99978 = 456.50, × 1.142857 = 521.72 → 522; then 456.40, 456.30, 456.20 → 456 each.
B4: 458.5 × 1.142857 = 524.0 → 524; 458.5 → 459.

Why the published path should beat all four:

- **B1 is the strongest competitor, and my +1 is numerically identical to it (517).** That coincidence
  is informative, not lazy: B1 reaches 517 by scaling one week by the naive 8/7, whereas I reach it by
  stepping the level up to a three-construction λ₀ (457) and scaling by the smaller, day-of-week-
  justified 1.138. The routes separate at +2…+4, where B1 holds a single week flat for 29 days against
  the four-week blocks (0.98848), the halves read (0.99221) and the ten-week fit (0.99589), all below 1.
  I sit 0.7 % below B1 on the 29-day total.
- **B2** compounds a single +0.0269 innovation — only **+0.34σ** on the recent-8 innovation sd (0.0787)
  — to 503 cases/week by +4, above every week since w/e 10-31, in direct contradiction of **r₁ = −0.481**
  (an up-week is followed by a down-step). It is 7.6 % above my total and is the baseline I most expect
  to beat.
- **B3** is the closest competitor from above (1890 vs 1859, 1.7 %). Its level is sound but its slope is
  0.99978 with **t = −0.019** — it asserts a perfectly flat plateau for 29 days from a 6-point window
  that happens to straddle the 497/440 swing. My path has a mild fade justified by three independent
  longer-window reads.
- **B4** has no trend term at all; its level (458.5) is a pure 4-week average ignoring both fits and the
  mean-reversion signal.
- **None of the four adjusts the 8-day +1 window for its extra Sunday.** That adjustment moves my +1 by
  −0.4 % relative to a naive 8/7 and rests on 28 days of day-of-week data (Sunday factor 0.958).
- All four are **points**; the published forecast is a calibrated distribution with 20 rounds of
  interval history behind its width calibration (§7.2).

---

## 6. Deaths

### 6.1 Level at the anchor (λ_D)

| read | arithmetic | weekly rate |
|---|---|---|
| last week (w/e 12-12) | 6598 − 6332 | **266** |
| trailing 14 d | (6598 − 6056)/2 = 542/2 | **271.0** |
| trailing 21 d | (6598 − 5810)/3 = 788/3 | **262.67** |
| trailing 28 d | (6598 − 5568)/4 = 1030/4 | **257.5** |
| 10-week mean (wk 10–19) | 2484/10 | **248.4** |
| 11-week mean (wk 9–19) | 2697/11 | **245.2** |
| 6-week fit at wk 19 (§6.2) | e^5.61002076 | **273.1** |
| 10-week fit at wk 19 (§6.2) | e^5.57366729 | **263.4** |

The four-read construction gives (266 + 271.0 + 262.67 + 248.4)/4 = 1048.07/4 = **262.0**.

I publish **λ_D = 265 deaths/week** (37.9/day) — above the four-read figure and the 10-week fit (263.4),
just below the last week (266) and the 14-day rate (271.0), well below the 6-week fit (273.1). Named
reasons: (i) five of the last six death medians were **under**-forecasts and the last five level errors
are all positive (§3.4), so the historical bias is one-directional and I correct it; (ii) the 6-week
death slope is **significantly positive** (t = +3.92, §6.2), which argues against setting λ_D below the
last week; (iii) I stop short of 271/273 because weeks 18–19 are the two highest since w/e 10-24 and
some mean reversion remains likely. A **3.9 % upward revision** of last round's 255, which was itself a
4.5 % upward revision of 244.

### 6.2 Death growth

ln220 = 5.3936276, ln222 = 5.4026774, ln225 = 5.4161004, ln242 = 5.4889377, ln245 = 5.5012582,
ln246 = 5.5053316, ln262 = 5.5683445, ln266 = 5.5834967, ln276 = 5.6204009, ln280 = 5.6347896.

- **6-week fit** (220, 245, 242, 246, 276, 266), t = 0…5: Σln = 33.0930527, mean **5.51550878**;
  deviations −0.12188118, −0.01425058, −0.02657108, −0.01017718, +0.10489212, +0.06798792 (Σ = 0 ✔);
  Σ(t−2.5)·dev = +0.30470295 + 0.02137587 + 0.01328554 − 0.00508859 + 0.15733818 + 0.16996980 =
  **+0.66158375**; /17.5 → slope **+0.03780479** → **1.03853/week**. Fitted at t = 5 = e^5.61002076 =
  266 × e^0.02652406 = **273.1**.
- **5-week fit** (245, 242, 246, 276, 266), mean 5.53988502: Σ(t−2)·dev = +0.07725364 + 0.05094732 + 0
  + 0.08051588 + 0.08722336 = +0.2959402; /10 → **1.03004/week**.
- **4-week fit** (242, 246, 276, 266), mean 5.54954173: Σ(t−1.5)·dev = +0.09090605 + 0.02210507
  + 0.03542959 + 0.05093246 = +0.19937317; /5 → **1.04068/week**.
- **3-week fit** (246, 276, 266): (ln266 − ln246)/2 = 0.0781651/2 → **1.03986/week**.
- **Fortnight blocks.** 542 vs 488 (6056 − 5568); 542/488 = 1.110656; ln = 0.1049490; /2 →
  **1.05388/week**.
- **Three-week blocks.** 788 vs 707 (5810 − 5103); 788/707 = 1.114569; ln = 0.1084653; /3 →
  **1.03682/week**.
- **Four-week blocks.** 1030 vs 1007 (5568 − 4561); 1030/1007 = 1.022840; ln = 0.0225821; /4 →
  **1.00566/week**.
- **10-week fit** on weeks 10–19, t = 0…9: Σln = 55.1149646, mean **5.51149646**; Σ(t−4.5)·dev =
  +0.48968577 + 0.33388621 − 0.30823285 − 0.08527206 + 0.05893443 − 0.00511913 − 0.03383814
  − 0.01541215 + 0.38116554 + 0.32400108 = **+1.13979870**; /82.5 → slope **+0.01381574** →
  **1.01391/week**. Fitted at t = 9 = e^5.57366729 = **263.4**.

**Endpoint trends:** 1-step 266/276 → 0.96377; 3-step → 1.02640; 5-step 266/220 → 1.03870; 9-step
266/222 → 1.02029; 10-step 266/213 → 1.02247. **Every multi-week read is above 1.**

Residual sd (6-week): residuals −0.02736920, +0.04245661, −0.00766868, −0.02907958, +0.04818493,
−0.02652406; Σr² = **0.00648138**; /4 → **s_D = 0.0403** (lower than the case s of 0.0484, because the
death series now has a clean trend). Slope SE = 0.0403/4.1833 = 0.009634 → **t = +3.92**, the first
statistically significant slope either series has produced in this file's history. CI ±2.776 × 0.009634
= ±0.026744 → slope CI [+0.011061, +0.064549] → **weekly-ratio CI [1.0111, 1.0667]** — entirely above 1.
Death weekly innovation sd, last 8 changes: Σ(x−m)² = 0.10587295, /7 → **0.1230** (vs 0.0787 for cases;
ratio 1.56).

**Mean of the eight structural estimates = 8.25938/8 = 1.03242.**

> **I use a flat path — but no longer a declining one.** Compounding 1.0324 for four weeks gives
> 266 × 1.1360 = **302 deaths/week** by +4 against a case path of 443: an implied same-window ratio of
> 302/443 = **0.682**, above anything ever observed contemporaneously (max 0.627) and above the
> resolved-outcome CFR ceiling of 0.639 (§6.3). Not a credible median. Equally, last round I imposed a
> ~10 % step-down and the outturn (266) refuted it. The published path is **flat to very mildly fading**:
> ratios **1.000 / 0.998 / 0.996 / 0.994** (geometric mean 0.99700/week), sitting between the
> significantly-positive short-window fits and the mechanical ceiling.

### 6.3 CFR and the death:case ratio

**Crude cumulative CFR:** 5323/10920 = 0.48746 (11-07) · 5568/11376 = 0.48945 · 5810/11821 = 0.49150 ·
6056/12318 = 0.49163 · 6332/12758 = 0.49632 · **6598/13210 = 0.49947 (12-12)**. Weekly moves +0.00199,
+0.00205, +0.00013, +0.00469, +0.00315 → 4-week drift (0.49947 − 0.49150)/4 = **+0.00199/week**.

**Same-window death:case aggregates ending at the anchor:** 7-day 266/452 = **0.5885**; 14-day
542/892 = **0.6076**; 21-day 788/1389 = **0.5673**; 28-day 1030/1834 = **0.5616**. Mean of the four =
2.3250/4 = **0.5813**; mean of the three multi-week reads = 1.7365/3 = **0.5788**. Last five weekly
ratios: 0.537, 0.544, 0.495, **0.627, 0.588**.

**Lagged (1-week) ratio** — deaths in week *t* against cases in week *t−1*: 220/503 = 0.437,
245/453 = 0.541, 242/456 = 0.531, 246/445 = 0.553, 276/497 = 0.555, **266/440 = 0.605**. Last four =
2.244/4 = **0.561**; last two = **0.580**.

**This is the structural finding of this round, and it reverses last round's.** Last round I explained
the 0.627 week as the lagged echo of the high 497-case week, because the lagged series was then tight
(0.531–0.555) while the contemporaneous series was wide. This week the *lagged* ratio jumped to 0.605 —
the echo no longer absorbs the move. Two consecutive contemporaneous weeks at 0.627 and 0.588 against a
28-day base of 0.5616, with the cumulative CFR crossing 0.50 for the first time, is a genuine
**re-levelling of the ratio** from ~0.52–0.55 to ~0.58–0.61.

I set the **same-window ratio path at 0.585 / 0.588 / 0.591 / 0.594** — starting between the
three-aggregate mean (0.5788) and the 7-day read (0.5885), drifting +0.003/week. Named reasons: (i) the
re-levelling is now two weeks old, not one; (ii) in a mildly declining case trend the contemporaneous
ratio is mechanically nudged up by the case-to-death lag; (iii) the cumulative CFR is drifting up at
+0.00199/week. Working band [0.50, 0.64]; the path stays below the highest observed weekly ratio (0.627)
and below the resolved-outcome ratio.

**Resolved-outcome CFR at the anchor:** 6598/(6598 + 3721) = 6598/10319 = **0.63940**. Unresolved
confirmed pool = **2891** (§5.3), which at that ratio alone owes ≈ 2891 × 0.63940 = **1848 further
deaths**. Weekly resolved-outcome CFRs: w/e 11-14 245/388 = 0.631; 11-21 242/424 = 0.571; 11-28
246/387 = 0.636; 12-05 276/466 = 0.592; **12-12 266/391 = 0.680**. This is the capacity argument:
weekly reported deaths are not supplied only by weekly new confirmations, which keeps the lower bound
well above zero and makes the upper tail physically available.

### 6.4 Central path for deaths — three routes, then a blend

- **(A) Same-window ratio on the case medians.** 517 × 0.585 = **302.45**; 452 × 0.588 = **265.78**;
  447 × 0.591 = **264.18**; 443 × 0.594 = **263.14**. Total **1095.55**.
- **(B) Direct death-series extrapolation** from λ_D = 265 with death weekly ratios
  1.000 / 0.998 / 0.996 / 0.994 (flat near term, fading very slowly; deliberately *not* the death
  series' own short-run fits — see the box in §6.2 — and deliberately flatter than the case ratios
  because deaths lag cases and the unresolved pool is growing): 265 × 1.000 = 265.00 /wk → × 1.138 =
  **301.57**; 265 × 0.998 = **264.47**; × 0.996 = **263.41**; × 0.994 = **261.83**. Total **1091.28**.
- **(C) Lagged ratio 0.570 on the case series shifted back one window** (0.570 = between the four-read
  lagged mean 0.561 and the last two 0.580). +1 is driven by the observed anchor-week case rate 452/wk
  scaled to the 8-day window: 452 × 1.138 = 514.38 → × 0.570 = **293.20**; +2 ← the +1 case rate
  454.715 → **259.19**; +3 ← 451.53 → **257.37**; +4 ← 447.47 → **255.06**. Total **1064.82**.

The three routes bracket 1064.8–1095.6, a **2.9 % spread**. Blend with weights **1 / 1 / 0.5** (A and B
are the structurally distinct extremes; C shares its case input with A and is the noisier alignment):

- +1 = (302.45 + 301.57 + 0.5 × 293.20)/2.5 = 750.62/2.5 = 300.25 → **300**
- +2 = (265.78 + 264.47 + 0.5 × 259.19)/2.5 = 659.845/2.5 = 263.94 → **264**
- +3 = (264.18 + 263.41 + 0.5 × 257.37)/2.5 = 656.275/2.5 = 262.51 → **263**
- +4 = (263.14 + 261.83 + 0.5 × 255.06)/2.5 = 652.50/2.5 = 261.00 → **261**

**Death medians (new): 300 / 264 / 263 / 261** (29-day total **1088**).
**Cumulative:** 6598 → **6898** → **7162** → **7425** → **7686**.

| horizon | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 (8 d) | 300 | 37.5 | 6898 | 300/517 = 0.5803 | 6898/13727 = 0.50251 |
| +2 | 264 | 37.7 | 7162 | 264/452 = 0.5841 | 7162/14179 = 0.50511 |
| +3 | 263 | 37.6 | 7425 | 263/447 = 0.5884 | 7425/14626 = 0.50766 |
| +4 | 261 | 37.3 | 7686 | 261/443 = 0.5892 | 7686/15069 = 0.51005 |

Implied same-window ratios 0.580–0.589 sit inside the observed aggregate band (0.5616–0.6076) and below
the highest single week (0.627). Implied cumulative CFR drifts ≈ +0.0026/week from 0.49947 — a little
above the observed 4-week drift (+0.00199) but below the last two weekly moves (+0.00469, +0.00315) —
and stays far below the 0.63940 resolved-outcome ratio.

**Floor / step sanity.** The +1 median needs 37.5 deaths/day against **38.0** in the anchor week, 38.7
over 14 days, 37.5 over 21 and 36.8 over 28. The median is therefore essentially **flat** on the last
week — a deliberate contrast with last round's ~10 % step-down, which the data refuted.
**Capacity sanity.** The 29-day median total (1088) is well under the ~1848 deaths owed by the
unresolved pool alone, so no path here requires newly reported cases to die.

**Death baselines** (naive 8/7 at +1):

| baseline | +1 (8 d) | +2 | +3 | +4 | 29-day total | cum. at 2027-01-10 |
|---|---|---|---|---|---|---|
| **B1** last weekly increment held constant (266) | 304 | 266 | 266 | 266 | 1102 | 7700 |
| **B2** last week-on-week ratio (0.963768) continued from 266 | 293 | 247 | 238 | 229 | 1007 | 7605 |
| **B3** 6-week fit continued (273.1 at wk 19, × 1.03853/wk) | 324 | 295 | 306 | 318 | 1243 | 7841 |
| **B4** 4-week mean held constant (1030/4 = 257.5) | 294 | 258 | 258 | 258 | 1068 | 7666 |
| **this forecast** | **300** | **264** | **263** | **261** | **1088** | **7686** |

My total sits 1.3 % below B1, 8.0 % above B2, 12.5 % below B3 and 1.9 % above B4. B1 is again the
strongest competitor and my path is deliberately close to it — the evidence this round says "flat", and
last round's attempt to beat B1 by stepping down failed. Where I differ: B1 keys off a single week (266)
while λ_D = 265 blends four reads and two fits; B1 has no trend term; B1 uses the naive 8/7.
**B2** compounds a single down-step to 229/week by +4, below every week since w/e 11-07, against a
6-week slope with t = +3.92 and *eight of eight* structural estimates above 1 — flatly contradicted by
the data. **B3** compounds that significant slope to 318/week by +4, implying a contemporaneous ratio of
318/443 = 0.718, above the resolved-outcome ceiling (0.639) — physically implausible as a median.
**B4** has no trend term and its level sits below both the last week and the 14-day rate. My path rests
on three structurally distinct routes agreeing to 2.9 % and on a ratio path tied cell-by-cell to the
case medians.

---

## 7. Joint distribution, dependence, and intervals

### 7.1 The one joint distribution and the dependence assumed

I model a single predictive distribution over the four increments as **a shared level-and-trend factor
plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on
λ₀/λ_D, (ii) a weekly-ratio multiplier, both applying to *all four* windows, plus (iii) an independent
window-specific shock. The dominant uncertainties — where the current rate really is (realised level log
errors of §3.4) and whether the eleven-week plateau breaks up or down (case growth estimates span
0.9537–1.0085; 6-week CI [0.9682, 1.0324]) — are by construction common to all four windows.

**I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons** (unchanged for
several rounds). High but not 1: the window-specific component is still material (recent-8 innovation sd
0.0787 cases / 0.1230 deaths) and is *strongly negatively* autocorrelated at lag 1 (**r₁ = −0.481** for
cases, more negative than last round), which argues against ρ = 1. I did not lower ρ despite the more
negative r₁, because r₁ describes the window-specific shock only, not the shared level/trend factor that
dominates the variance decomposition in §7.2.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile
(one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the
median and shrink it, because a sum of imperfectly correlated deviations has smaller spread than the
arithmetic sum of individual spreads. With approximately equal per-window spreads and uniform ρ = 0.85,
the shrink factor is sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h:

- h = 1: √1/1 = **1.000000**
- h = 2: √(2 + 1.7)/2 = √3.7/2 = 1.9235384/2 = **0.9617692**
- h = 3: √(3 + 5.1)/3 = √8.1/3 = 2.8460499/3 = **0.9486833**
- h = 4: √(4 + 10.2)/4 = √14.2/4 = 3.7682887/4 = **0.9420722**

Equal-spread approximation checked: case one-sd spreads are 517 × 0.115 = 59.5, 452 × 0.125 = 56.5,
447 × 0.137 = 61.2, 443 × 0.152 = 67.3 (max/min 1.19); deaths 47.7, 45.4, 49.7, 54.8 (1.21). Close
enough that the uniform factors are used directly.

**Worked example (cases, lo90):** per-window `new` deviations from the medians are −85, −80, −86, −94;
running sums −85, −165, −251, −345; shrunk by 1.000000/0.9617692/0.9486833/0.9420722 → −85,
−158.69 → −159, −238.12 → −238, −325.01 → −325; subtracted from the median cumulatives 13727, 14179,
14626, 15069 → **13642, 14020, 14388, 14744**.

**Worked example (deaths, hi90):** deviations +95, +91, +101, +114; running sums +95, +186, +287, +401;
shrunk → +95, +178.89 → +179, +272.27 → +272, +377.77 → +378; added to 6898, 7162, 7425, 7686 →
**6993, 7341, 7697, 8064**.

Every cumulative cell in the CSV is built this way: running sum of `new` deviations, shrunk, rounded to
the nearest integer, applied to the median cumulative.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L
below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416,
25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**Shoulder-fattening factor φ** (retained unchanged from previous rounds): 1.20 at the 45th/55th, 1.19
at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90,
**1.00 at 5/95**. So the 90 % interval is exactly the lognormal one while the 50 % interval is ~13 %
wider. The effective exponents **w = φ·|z|** used for every cell are

| central interval | 10 % | 20 % | 30 % | 40 % | 50 % | 60 % | 70 % | 80 % | 90 % |
|---|---|---|---|---|---|---|---|---|---|
| **w** | 0.150840 | 0.301427 | 0.450801 | 0.603060 | 0.762185 | 0.925760 | 1.108948 | 1.332864 | 1.644900 |

**Base σ for cases — two independent derivations.**

*Route 1, regression prediction sd*: s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.048442, n = 6,
Σ(t−t̄)² = 17.5, k = weeks from the 6-week regression centre (t = 2.5) to each horizon (t = 6, 7, 8, 9 →
k = 3.5, 4.5, 5.5, 6.5). k²/17.5 = 0.700000, 1.157143, 1.728571, 2.414286; + 1.166667 → 1.866667,
2.323810, 2.895238, 3.580953; √ → 1.366260, 1.524404, 1.701540, 1.892341; × s →
**0.0662 / 0.0738 / 0.0824 / 0.0917**.

*Route 2, variance decomposition*: window-specific noise **0.082** (between the recent-8 estimate 0.0787
and the 10-change estimate 0.0825); λ₀ level uncertainty **0.055** (rms of the ten realised level log
errors = 0.0546, rounded up); trend uncertainty **0.020/week** (between the slope SE 0.01157 and the
structural-estimate log-sd 0.0178, held at 0.020 for model uncertainty because the endpoint trends span
0.9537–1.0085) × weeks from the anchor-week centre (12-09) to each window centre (12-16.5, 12-23.5,
12-30.5, 01-06.5 → 1.071, 2.071, 3.071, 4.071 weeks) = 0.02143, 0.04143, 0.06143, 0.08143.
Root-sum-square with 0.082² = 0.006724 and 0.055² = 0.003025 (base 0.009749):
√0.010208 = **0.10104**; √0.011465 = **0.10708**; √0.013523 = **0.11629**; √0.016380 = **0.12799**.
A bridging term for the +1 day-of-week factor (sd ≈ 0.004 in logs, from the 1.1369–1.1429 range) gives
√(0.10104² + 0.004²) = 0.10112 — negligible, but it is carried.

Two-route midpoints: **0.0836 / 0.0905 / 0.0994 / 0.1099**. I publish
**cases base σ = 0.115 / 0.125 / 0.137 / 0.152**, i.e. **1.38 ×** the midpoints (last round 1.32 ×).
In absolute terms that is a **~13 % narrowing** (last round 0.132/0.142/0.154/0.169).

Why this narrowing is defensible, and why the *multiple* was raised to compensate:

- **For (narrower):** unlike last round this is a like-for-like comparison on the same Sun–Sat grid, and
  every input fell — s 0.0596 → 0.0484, recent-8 innovation sd 0.0861 → 0.0787, level-error rms
  0.0571 → 0.0546. The 6-week slope CI narrowed from [0.9499, 1.0280] to [0.9682, 1.0324]. Twenty rounds
  have produced zero 90 %-band breaches against ≈2.0 expected (P = 0.122). The last two +1 outturns
  landed at ≈46th and ≈59th percentiles.
- **Against (so the multiple rose 1.32 → 1.38, limiting the narrowing to 13 % rather than 16 %):**
  **+2, +3 and +4 all fall in the Christmas–New Year period** (12-27, 01-03, 01-10), when surveillance
  reporting cadence commonly becomes irregular — the repository holds no evidence either way for INSP,
  so I do not shift the medians, but I will not narrow into it; `github_parser_conflicts` shows the
  pipeline mis-read **every day of the anchor week**; the 130-day-stale 13,393-case investigation pool
  keeps batch confirmation live; s rests on only 4 degrees of freedom.

**Base σ for deaths = 1.38 × cases: 0.159 / 0.172 / 0.189 / 0.210** (last round 1.30 ×, giving
0.172/0.185/0.200/0.220 — so deaths narrow only ~7 %). Grounds:

- death 6-week residual sd 0.0403 vs case 0.0484 → ratio **0.83**; death slope CI width in logs 0.053488
  vs case 0.064236 → ratio **0.83** (both say deaths are *less* noisy right now, because the death
  series has acquired a clean trend);
- death recent-8 weekly innovation sd 0.1230 vs case 0.0787 → ratio **1.56**;
- realised death level log errors rms 0.1211 vs case 0.0546 → ratio **2.22**, and five of the last six
  were one-directional misses.
  1.38 sits between the regression reads (0.83) and the innovation read (1.56), far below the
  level-error read (2.22). Raising it from 1.30 is the deliberate response to the fact that the live
  question — whether the death:case ratio keeps climbing (6-week t = +3.92) while I publish a flat path
  — is the single largest model risk in this file.
  Cross-check against the deaths' own two routes: route 1 (s_D = 0.0403 × the same √-factors) gives
  0.0551/0.0614/0.0686/0.0763; route 2 (window noise 0.123, level uncertainty 0.121, trend 0.030/week ×
  1.071/2.071/3.071/4.071) gives 0.1755/0.1834/0.1956/0.2114; midpoints 0.1153/0.1224/0.1321/0.1439.
  The published death σ is **1.38/1.41/1.43/1.46 ×** those midpoints — consistent with the 1.38 applied
  to cases.

**Right skew retained at σ_R/σ_L = 1.10**: σ_L = 0.952381 × base, σ_R = 1.047619 × base. The asymmetric
channels remain genuinely one-sided: the 130-day-stale 13,393-case investigation pool with the 07-22
dump precedent, and INSP republication — there is no mechanism by which a *downward* reporting surprise
of comparable size occurs, since confirmations already made are not subtracted. It is not trimmed
further because the downside corroboration weakened this round: isolation occupancy stopped falling
within the anchor week (1019 → 1082) and the case week rose 440 → 452.

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.109524 | 0.120476 | 0.151429 | 0.166571 |
| +2 | 0.119048 | 0.130952 | 0.163810 | 0.180190 |
| +3 | 0.130476 | 0.143524 | 0.180000 | 0.198000 |
| +4 | 0.144762 | 0.159238 | 0.200000 | 0.220000 |

**Why they grow with horizon.** (i) Trend direction is genuinely two-sided for cases: the 6-week slope
CI [0.9682, 1.0324] straddles 1 and one of the eight estimates is above 1. (ii) Both tails stay open:
upside = the stale investigation pool, republication, the three-week block read of 1.0085; downside =
the four-week block read 0.98848, the fortnight blocks 0.97310, the September precedent (596 → 395 in
two weeks, −34 %). (iii) Only the shared level error is common across windows; window noise and trend
error accumulate. (iv) The holiday-period reporting risk applies to +2…+4 and not to +1.

**Worked example (+1 cases, median 517, σ_L = 0.109524, σ_R = 0.120476):**
lo90 = 517 × e^(−1.6449 × 0.109524) = 517 × e^(−0.180156) = 517 × 0.835140 = 431.77 → **432**;
lo50 = 517 × e^(−0.762185 × 0.109524) = 517 × e^(−0.083480) = 517 × 0.919909 = 475.59 → **476**;
hi50 = 517 × e^(+0.762185 × 0.120476) = 517 × e^(0.091824) = 517 × 1.096172 = 566.72 → **567**;
hi90 = 517 × e^(1.6449 × 0.120476) = 517 × e^(0.198173) = 517 × 1.219173 = 630.31 → **630**.
Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

**Worked example (+1 deaths, median 300, σ_L = 0.151429, σ_R = 0.166571):**
lo90 = 300 × e^(−0.249081) = 300 × 0.779516 = 233.85 → **234**;
hi90 = 300 × e^(0.274000) = 300 × 1.315214 = 394.56 → **395**.

### 7.3 Reading the bounds

- **+1 cases lo90 = 432 over 8 days = 54.0/day** (7-day equivalent 378/week) — below every week in the
  last eleven (lowest 434). The "the plateau has just broken downward" corner, which the Thu–Sat taper
  at the anchor (§4) makes non-negligible.
- **+1 cases hi90 = 630 over 8 days = 78.8/day** (7-day equivalent 551/week) — above every week since
  w/e 09-12 (596). The batch-confirmation / republication corner.
- **+4 cases lo90 = 349/week**, −23.6 % on λ₀ = 457: a sustained ≈0.933/week decline for four straight
  weeks, milder than the observed September descent (596 → 395 in two weeks) and therefore reachable.
- **+4 cases hi90 = 576/week**, +26 % on λ₀ — just below the outbreak's second-highest week (596).
- **+1 deaths lo90 = 234 over 8 days = 29.3/day** (7-day equivalent 205/week) — below every week since
  w/e 10-03 (213). A real floor, kept well above zero by the ~1848 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 395 over 8 days = 49.4/day** (7-day equivalent 347/week) — above every week since
  w/e 08-15 and just below the outbreak's highest week (365). The band comfortably contains "the
  death:case ratio keeps climbing at the 6-week fitted rate", which is the main way the median is wrong.
- **+4 deaths hi90 = 375/week = 53.6/day**, +42 % on λ_D = 265 — just above the outbreak's highest week
  (365). **+4 deaths lo90 = 188/week** — below every week since w/e 09-26 (202), i.e. the band contains
  a reversion of the ratio to ~0.45.
- **CFR coherence at +4:** hi90 8064/15516 = 0.5197; median 7686/15069 = 0.5101; lo90 7434/14744 =
  0.5042. All near the ~0.59 incremental ratio blended with the 0.49947 anchor CFR, and far below the
  0.63940 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 8064 − 6598 = **1466**
  against ~1848 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90 %: 198, 189, 205, 227 · 50 %: 91, 86, 94, 103
- cases cumulative — 90 %: 198, 373, 562, 772 · 50 %: 91, 170, 257, 352
- deaths new — 90 %: 161, 153, 168, 187 · 50 %: 74, 70, 77, 85
- deaths cumulative — 90 %: 161, 302, 457, 630 · 50 %: 74, 139, 210, 288

`new` 90 % widths as a fraction of the median are strictly increasing: cases 0.383 → 0.418 → 0.459 →
0.512; deaths 0.537 → 0.580 → 0.639 → 0.716. (The +1 relative widths are not directly comparable with
+2 because +1 covers 8 days, but the ordering holds either way.) Cumulative widths increase strictly
with horizon for both metrics and are **below** the arithmetic sum of the four `new` widths, as the
ρ = 0.85 shrink requires (cases 772 < 198 + 189 + 205 + 227 = 819; deaths 630 < 161 + 153 + 168 + 187 =
669).

Comparison with last round, like for like at +1 relative to the median: cases `new` 90 % width
0.443 → 0.383 (−14 %); deaths `new` 0.581 → 0.537 (−8 %). At +4: cases 0.570 → 0.512 (−10 %); deaths
0.752 → 0.716 (−5 %). The narrowing is deliberate (§3.4 items 3–4, §7.2) and is, with the death level
reset and the abandonment of the death step-down, the main change this round.

---

## 8. Key assumptions, judgement calls and limitations

1. **λ₀ = 457 is a judgement call** (§5.1) — the mean of the four-read construction (456.9) and the two
   log-linear fits (456.6, 457.3), which agree to within 0.15 %. It sits 1.1 % above the last observed
   week (452) and 2.5 % above the 14-day rate (446). If the Thu–Sat taper at the anchor is real
   under-reporting rather than day-of-week, the +1 median is a few per cent low; if the 11-week plateau
   mean (467.5) is the truth, it is ~2 % low the other way. Both are inside the central 40 % band.
2. **Central case path = a near-flat plateau with a mild fade: 0.995/0.993/0.991/0.989** (geometric mean
   0.9920). Rests on: eleven weekly totals 477, 434, 477, 509, 503, 453, 456, 445, 497, 440, 452; a
   10-week fitted slope of 0.99589; a 6-week fit of 0.99978 with t = −0.019 and CI [0.9682, 1.0324];
   eight structural estimates with median 0.99421; a first-half/second-half read of 0.99221.
3. **The +1 bridging factor 1.138 (not 8/7 = 1.1429)** rests on 28 days of day-of-week data in which
   Sunday runs at 0.958 of an average day, blended 3:1 with the naive factor. It moves the +1 median by
   −0.4 %.
4. **The death median is held FLAT on the anchor week** (37.5/day vs 38.0/day observed), reversing last
   round's step-down. This rests on: the lagged ratio breaking up to 0.605; two consecutive
   contemporaneous ratios (0.627, 0.588) above a 28-day base of 0.5616; cumulative CFR crossing 0.50; a
   6-week death slope with t = +3.92; and a growing unresolved pool of 2891. **If the ratio instead
   reverts to ~0.52, the +1 death median is ~10 % high** — about lo70 of the published band. **If the
   6-week slope is real, the +4 median is ~15 % low** — about hi70. This is the single most
   consequential judgement in this file and the reason the death σ multiple was raised to 1.38.
5. **ρ = 0.85 across horizons** is an assumption, not an estimate; it is the only dependence input and
   it determines the cumulative widths (§7.1). A lower ρ would narrow the far-horizon cumulative bands.
6. **The width narrowing is the second-riskiest choice.** It partially reverses last round's widening.
   The justification is that this is the first like-for-like grid comparison and that every input fell;
   the risk is that the holiday period injects noise the 6-week window cannot see. Raising the multiple
   1.32 → 1.38 is how that risk is paid for.
7. **No turning point is imposed in either direction.** I do not assert the case plateau breaks downward
   over Christmas, and I do not extrapolate the death series' own short-run fits (up to 1.0539/week).
   Both one-sided reads are explicitly *not* followed.
8. **Reporting-artifact watch.** No backlog dump and no testing-scale-up step is visible in the eleven-
   week window. The Thu–Sat taper at the anchor is flagged in §4 and attributed mainly to day-of-week.
   The **+2, +3 and +4 horizons span the Christmas–New Year period**, when surveillance cadence commonly
   becomes irregular; the repository contains **no evidence either way for INSP**, so I have **not**
   shifted the medians for it, but it is why the σ multiple was not cut further and why +2…+4 σ are the
   widest.
9. **Data too thin for a defensible forecast, so not attempted:** suspected cases and suspected deaths
   (stale since 2026-08-04 and 2026-07-11); `national_suspected_cases_under_investigation` (130 days
   stale, used only to keep the right tail open); any sub-national or health-zone breakdown (absent from
   the processed series); any intervention effect (no vaccination, therapeutic or response-capacity data
   anywhere in the repository); Uganda / spillover (frozen at 20 cases / 2 deaths, file ends
   2026-07-28). Isolation occupancy is used **directionally only** because of its duplicate and
   implausible readings.
10. **Scope.** This forecasts reported *confirmed counts* only. It is not a statement about true
    incidence, under-ascertainment, curve-shape change, or cross-border spread.

## 9. Self-check

- Header matches the required string exactly; **16 rows** (2 metrics × 2 types × 4 horizons); `country`
  = DRC throughout; `horizon` ∈ {+1,+2,+3,+4}; `horizon_date` ∈ {2026-12-20, 2026-12-27, 2027-01-03,
  2027-01-10}; `days_from_anchor` ∈ {8, 15, 22, 29}.
- Ordering lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90 verified for all 16 rows; all values are
  non-negative integers.
- `new` at +1 covers 2026-12-13 … 2026-12-20 (**8 days**); +2…+4 each cover the 7 days ending 12-27,
  2027-01-03 and 2027-01-10.
- `+1` cumulative = anchor + `+1` new at **every** quantile: checked cell by cell, e.g. cases
  13210 + 432 = 13642, 13210 + 517 = 13727, 13210 + 630 = 13840; deaths 6598 + 234 = 6832,
  6598 + 300 = 6898, 6598 + 395 = 6993.
- Cumulative quantiles are ≥ the anchors (13210 / 6598) and non-decreasing across horizons at every
  quantile level (e.g. cases lo90 13642 → 14020 → 14388 → 14744; cases hi90 13840 → 14393 → 14950 →
  15516; deaths lo90 6832 → 7039 → 7240 → 7434; deaths hi90 6993 → 7341 → 7697 → 8064).
- Every CSV value traces to §5.4 (case medians), §6.4 (death medians), §7.2 (quantile exponents and
  sds) and §7.1 (cumulative shrinkage), with worked examples shown for the extremes of each metric.
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv` (counts) or
  `data/processed/DRC_numerical_data_daily_metadata.json` / `outdated_INSP_reports.csv` /
  `data/processed/uganda/*` (provenance and staleness). No external or remembered figure is used.
