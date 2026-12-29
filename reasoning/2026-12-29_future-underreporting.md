# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-12-29 · **information cutoff** 2026-12-29T06:15Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-12-29.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series for all counts. Rows now run through **2026-12-27**, but the **12-26 row carries no confirmed cells** (only `national_suspected_cases_in_isolation` 229) and the **12-27 row carries no confirmed cells** (only `national_cumulative_recovered_cases` 3963 and suspects 900). **The confirmed series runs to 2026-12-25**: cases **14001**, deaths **7066**, recovered 3945, suspects in isolation 846.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — re-read fresh. The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) reaches **2026-12-25** for all four live channels, matching the series' 12-25 row exactly (14001 / 7066 / 3945 / 846). Suspected-case, suspected-death and under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04).
3. `data/processed/outdated_INSP_reports.csv` — still **5 rows**, newest `moved_at` **2026-10-05**. **No report superseded in 85 days.** No downward-revision event anywhere in the current window; correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-12-22.csv` and `reasoning/2026-12-22_future-underreporting.md` — my previous round for this task, scored in §6. No `prior_forecasts/` mount this run, per the contract; the in-repo history is used instead.
5. Calibration constants inherited through the run chain (2026-09-15 → 2026-12-22 future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), calibrated on the 2026-08-25 run. Curve families and family anchor tables are inherited from the same chain (§5).

Only population-level surveillance aggregates were used. No operational, clinical or laboratory-method material was read or relied on; nothing of that kind appears in the files above, and none is reconstructed here.

### 1a. The parser convention is now verified on **twelve** consecutive days, and both weekend days of the cohort week are recoverable

Last round I read the 12-19 `insp_fallback` cells (71 / 43) as the sitrep's **"new cases / new deaths today"** grid values, not cumulatives, on the strength of a five-day exact reconciliation. **That reading is now confirmed outright**: the series' 12-19 row reads **13637 = 13566 + 71** and **6843 = 6800 + 43**. The prediction was exact on both metrics.

`github_parser_conflicts` now carry the same `github_value` (cumulative) / `parser_value` (daily cell) pair for **12-19 … 12-25**. Reconciling each parser value against the day-over-day difference of the cumulative series:

| date | cum cases | parser | Δ series | ✓ | cum deaths | parser | Δ series | ✓ |
|---|---|---|---|---|---|---|---|---|
| 12-19 | 13637 | 71 | 71 | ✓ | 6843 | 43 | 43 | ✓ |
| 12-20 | 13709 | 72 | 72 | ✓ | 6879 | 36 | 36 | ✓ |
| 12-21 | 13759 | 50 | 50 | ✓ | 6917 | 38 | 38 | ✓ |
| 12-22 | 13828 | 69 | 69 | ✓ | 6955 | 38 | 38 | ✓ |
| 12-23 | 13875 | 47 | 47 | ✓ | 6974 | 19 | 19 | ✓ |
| 12-24 | 13946 | 71 | 71 | ✓ | 7021 | 43 | **47** | **✗ (+4)** |
| 12-25 | 14001 | 55 | 55 | ✓ | 7066 | 45 | 45 | ✓ |

**13 of 14 cells reconcile exactly.** Reported as required: these are *recorded disagreements between the metadata and the series*, all resolved `github_retained`; **the series is used for all counts**, and the reconciliation shows the disagreement is a parsing artefact (the parser reads the daily cell), not a data conflict.

**The one exception is a new and useful finding.** On **12-24 the cumulative death count rose 47 while the sitrep's "new deaths today" cell read 43** — a **+4 retrospective addition** folded silently into the cumulative. This is the first such discrepancy in the whole verified window (12-14 … 12-25, 24 cells). It is **direct in-repo evidence that the death channel absorbs late attributions into the cumulative beyond the day's own new-death count** — i.e. death backfill is real and is happening now. It is small (+4 against a 247-death week, 1.6%), so it is used qualitatively, not as a calibration point.

**Consequence I exploit.** Because the convention is verified on twelve consecutive days, I read the `insp_fallback` / `insp_gap_fallbacks` entries for **12-26 (SitRep N°226)** and **12-27 (SitRep N°227)** as daily increments:

```
2026-12-26 (N°226): cases "47", deaths "34"
2026-12-27 (N°227): cases "59", deaths "26"   (plus recovered 3963 cumulative, suspects 900 stock)
```

Implied cumulatives: 12-26 cases 14001 + 47 = **14048**, deaths 7066 + 34 = **7100**; 12-27 cases 14048 + 59 = **14107**, deaths 7100 + 26 = **7126**. These are used only as within-week shape and as ratios; **the anchor is always the series (12-25: 14001 / 7066)**.

**This is the first round of the chain with ZERO extrapolated cohort days.** Right-truncation of the occurrence week is 5/7 in the series + 2/7 recovered from verified metadata daily cells + **0/7 extrapolated** (last round 5/7 + 1/7 + 1/7). Every structural conclusion is nonetheless **also restated on the fully series-based Mon–Fri window**, which needs no metadata at all.

**Data-quality notes re-derived this run.**
- **Upstream advanced seven days in seven** (12-18 → 12-25). No pre-holiday slowdown materialised at the mirror. The anchor-to-forecast lag is **4 days** (12-25 vs 12-29), unchanged from last round.
- **Sitreps are numbered unbroken daily N°218 (12-18) → N°227 (12-27)**, straight through Christmas. The holiday did **not** interrupt publication.
- **Every prior value the mirror re-covers is unchanged**: 12-18 still reads 13566 / 6800 / 3815 / 1036. **Forward-only, non-lossy accrual confirmed for a seventh consecutive round** (the single +4 death on 12-24 is an *addition*, not a down-revision).
- **New data-quality defect: the 12-26 `national_suspected_cases_in_isolation` cell reads 229**, between 846 (12-25) and 900 (12-27). A 73% one-day collapse and full recovery is not credible; this is a **grid mis-parse** of the same family as the 10-27 "36" and 12-15 "1135" artefacts already recorded in `github_parser_conflicts`. I **exclude it** from every stock mean and say so each time (§3.2).
- **The 2026-11-02 hole did NOT heal — 57 days on.** The series still jumps 11-01 → 11-03 with no row at all for 11-02. Row-level loss remains demonstrated; this caps how far the asymptotes can be moved.
- **2026-10-07 / 2026-10-08 still carry no cases/deaths cells after 83 / 82 days** — permanent. The 2026-10-25 suspects cell is still blank (65 days).
- Suspected channels dark: suspected cases and under-investigation frozen at 08-04 (**147 days**); suspected deaths at 07-11 (**171 days**).
- **Dumpless interval**: days since the measured 08-09 reconciliation batch (+172 cases / +95 deaths) to the cutoff = 22 (Aug) + 30 (Sep) + 31 (Oct) + 30 (Nov) + 29 (Dec) = **142 days**, against a maximum precedent inter-dump gap of 32 days.

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator, and no epi-week completeness flag exists anywhere in `data/processed/`. See §7.

---

## 2. Frame

- **anchor_date = 2026-12-25** — latest date on or before the cutoff on which the DRC series reports either cumulative confirmed cases or deaths (12-26 and 12-27 rows exist but both confirmed cells are empty — §1a). **anchors: cases 14001, deaths 7066** (also recovered 3945, suspects in isolation 846). Mirror-confirmed.
- **current_week_ending = 2026-12-27** (latest Sunday ≤ forecast_date 2026-12-29, a Tuesday). The cohort week extends two days past the anchor, **both of which are recovered from verified metadata daily cells** (§1a); **nothing is extrapolated**.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-12-21 … 2026-12-27** that will eventually be reported as confirmed. Index cohort days i = 0 (12-21, oldest) … 6 (12-27, newest).
- Horizons: 0 = reported by 12-27; **+1 = 2027-01-03, +2 = 2027-01-10, +3 = 2027-01-17, +4 = 2027-01-24** — the four Sundays after current_week_ending, equal to current_week_ending + 7k.
- **Age geometry.** At 12-27 cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.
- **Day-of-week map**: 12-21 Mon, 12-22 Tue, 12-23 Wed, 12-24 Thu, 12-25 Fri, 12-26 Sat, 12-27 Sun.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is fully covered

Cumulative confirmed read directly off the CSV (12-27 from §1a).

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 11-01 | 10532 | 472 | 5126 | 239 |
| 11-08 | 10990 | 458 | 5354 | 228 |
| 11-15 | 11432 | 442 | 5593 | 239 |
| 11-22 | 11886 | 454 | 5832 | 239 |
| 11-29 | 12366 | 480 | 6082 | 250 |
| 12-06 | 12840 | 474 | 6384 | 302 |
| 12-13 | 13278 | 438 | 6635 | 251 |
| 12-20 | 13709 | **431** | 6879 | **244** |
| **12-27 (current)** | 14107 (implied) | **398** | 7126 (implied) | **247** |

**Daily increments inside the cohort week** (cases, series): 12-21 +50, 12-22 +69, 12-23 +47, 12-24 +71, 12-25 +55. Running 50, 119, 166, 237, **292** ✓ (= 14001 − 13709). Metadata Saturday 12-26 **+47** ⇒ Mon–Sat **339**; metadata Sunday 12-27 **+59** ⇒ week **398**.
Deaths (series): 12-21 +38, 12-22 +38, 12-23 +19, 12-24 +47, 12-25 +45. Running 38, 76, 95, 142, **187** ✓ (= 7066 − 6879). Metadata Saturday **+34** ⇒ Mon–Sat **221**; Sunday **+26** ⇒ week **247**.
*(The 12-24 deaths day is **47** from the series, not the parser's 43 — §1a. The series governs.)*

**Matched Mon–Fri windows (series only, metadata-free):**

| 5-day window | cases | deaths |
|---|---|---|
| 12-07 … 12-11 | 13158 − 12840 = 318 | 6575 − 6384 = 191 |
| 12-14 … 12-18 | 13566 − 13278 = 288 | 6800 − 6635 = 165 |
| 12-21 … 12-25 | 14001 − 13709 = **292** | 7066 − 6879 = **187** |

Ratios: cases 292/288 = **1.0139** (+1.4%); deaths 187/165 = **1.1333** (+13.3%).

**Matched Mon–Sat windows:** 12-14…12-19 = 359 / 208; 12-21…12-26 = **339 / 221**. Ratios cases 339/359 = **0.9443** (−5.6%); deaths 221/208 = **1.0625** (+6.3%).

**Matched full weeks:** cases 398/431 = **0.9234** (−7.7%); deaths 247/244 = **1.0123** (+1.2%). (Trailing-7 matched is the same window, so the same ratios.)

**Matched 14-day windows** (noise-robust): cases 14107 − 13278 = **829** against 13278 − 12366 = **912** ⇒ **0.9090** ⇒ per week √0.9090 = **0.9534**; deaths 7126 − 6635 = **491** against 6635 − 6082 = **553** ⇒ **0.8879** ⇒ per week **0.9423**. *(Both 14-day comparators contain the 12-06 death pulse week, Δ 302, so the death 14-day ratio is depressed by the base, not by the current week.)*

**The central fact of the round: the two metrics have separated in sign.** Cases are down on three of four channels (Mon–Fri +1.4%, Mon–Sat −5.6%, full week −7.7%, 14-day per-week −4.7%; four-channel mean **0.9588**). Deaths are **up** on the three matched-window channels (+13.3% / +6.3% / +1.2%) and down only on the base-contaminated 14-day. Last round both metrics were down together; this round the death channel has turned up while cases drifted down.

**Christmas did not break the pipeline.** Daily case cells across the holiday read 47 (12-23), **71 (12-24, the week's largest)**, 55 (12-25), 47 (12-26), 59 (12-27); deaths 19, 47, 45, 34, 26. Against the week's daily mean 398/7 = 56.857 the factors are 0.827, **1.249**, 0.967, 0.827, 1.038. There is a single soft day (12-23, Wednesday) and an unusually firm Christmas Eve. Sitreps N°221–227 are numbered unbroken, and the mirror advanced 7 days in 7. **In-repo, the Christmas holiday produced neither a count collapse nor a publication gap.** This directly tests and largely falsifies last round's holiday allowance (§6.3).

**Dumps.** Largest single-day case step in the cohort week is **+71 (12-24)** against 56.857/day — factor **1.249**; largest death step **+47 (12-24)** against 247/7 = 35.286/day — factor **1.332**. Neither is a reconciliation batch; both are ordinary daily variation. **142 dumpless days** against a 32-day maximum precedent gap keeps (and slightly enlarges) the right-tail batch allowances in the +2/+3 rows (§5).

### 3.2 Backlog depth — the suspect queue has dropped sharply

7-day / matched-window means of `national_suspected_cases_in_isolation`. **The 12-26 cell (229) is a mis-parse (§1a) and is excluded everywhere; where a full week is needed I impute 12-26 ≈ 860, the midpoint of 846 and 900, and flag it.**

- **w/e 12-20, now fully observed**: 1104 + 1135 + 1135 + 1143 + 1036 + 909 + 946 = 7408 ⇒ /7 = **1058.29** (last round's estimate was ≈1058.9 — a 0.06% error, the most accurate stock call of the chain).
- **current week Mon–Fri (12-21…12-25)**: 890 + 929 + 909 + 874 + 846 = **4448** ⇒ /5 = **889.6**. Matched prior-week Mon–Fri (12-14…12-18) = 5553 ⇒ /5 = **1110.6**. Change **−19.9%**.
- **Mon–Fri + Sunday, 6 clean days**: (4448 + 900)/6 = 5348/6 = **891.33**.
- **Full-week estimate** with 12-26 imputed at 860: (4448 + 860 + 900)/7 = 6208/7 = **886.9**. *(Taken literally with the corrupt 229, it would be 5577/7 = 796.7 — I do not use that.)*

**Sequence of weekly means 1950.71 → 1180.00 → 1116.43 → 1069.71 → 1058.29 → ≈887:** after a flat week, the queue has **resumed shrinking, sharply (−16.2%)**.

**Clearance rate** (confirmations/day ÷ stock):
- Mon–Fri: (292/5 = 58.4)/889.6 = **0.065648**, against (288/5 = 57.6)/1110.6 = 0.051864 ⇒ **+26.6%**.
- Full-week: (398/7 = 56.857)/886.9 = **0.064107**, against (431/7 = 61.571)/1058.29 = 0.058180 ⇒ **+10.2%**.

**Implied case residence time** R = stock ÷ confirmations/day:
- Mon–Fri: 889.6/58.4 = **15.233 d**, against 1110.6/57.6 = 19.281 ⇒ **−21.0%**.
- Mon–Sat: 891.33/(339/6 = 56.5) = **15.776 d**.
- Full-week: 886.9/56.857 = **15.599 d**, against 1058.29/61.571 = 17.188 ⇒ **−9.2%**.
**R sequence across six weeks: 17.21 → 16.49 → 17.10 → 17.19 → ≈15.60.** Down on every window. *(Upper bound on true residence — discharges include discards — used only as a ratio.)*

**Death-side residence proxy** R_d = stock ÷ deaths/day:
- Mon–Fri: 889.6/(187/5 = 37.4) = **23.786 d**, against 33.655 ⇒ **−29.3%**.
- Mon–Sat: 891.33/(221/6 = 36.833) = **24.199 d**.
- Full-week: 886.9/35.286 = **25.135 d**, against 1058.29/34.857 = 30.361 ⇒ **−17.2%**.

**Interpretation, and why I do not take the residence signal at face value.** A queue that fell 20% while confirmations stayed flat (58.4 vs 57.6/day Mon–Fri) is *arithmetically* a 21% shorter wait. But if the wait had genuinely shortened by a fifth, confirmations should have shown a transient **burst** as the queue drained; they did not. The stock stepped down abruptly at 12-18 (1143 → 1036 → 909, then 946, 890, 929, 909, 874, 846), nine days before the cohort week ends — the pattern of an **inflow reduction** (fewer new suspects admitted to isolation over the holiday period) rather than of accelerated processing, in which case the stock falls without the delay changing and R is biased low. The alternative — a one-off discard batch clearing the queue, which *would* shorten the remaining wait — cannot be distinguished from aggregates (§7(iv)). I therefore **down-weight the residence routes to 0.35** in §3.4/§3.5 rather than ignoring or fully adopting them.

**Corroborating outflow channels.** Recovered throughput: matched Mon–Fri 3945 − 3858 = **87** against 3815 − 3729 = 86 ⇒ **+1.2%** (flat); matched full week 3963 − 3858 = **105** against 3858 − 3729 = 129 ⇒ **−18.6%**. So measured outflow did **not** surge while the stock fell 20% — the point made above.
Pending-outcome share (cases − deaths − recovered)/cases: 12-18 (2951/13566) **21.753%** → 12-20 (2972/13709) **21.679%** → 12-25 (2990/14001) **21.356%** → 12-27 implied (3018/14107) **21.394%**. A fall of **0.285 points** over the matched week, against 0.29 and 0.30 in the two weeks before — outcome resolution remains **steady**.

**CFR checks — the direct case-vs-death delay signal, and it has re-spiked.** Crude cumulative: 0.49947 (12-12) → 0.50125 (12-18) → 6879/13709 = **0.50179 (12-20)** → 7066/14001 = **0.50468 (12-25)** → 7126/14107 = **0.50513 (12-27)**. A **+0.33-point** rise in one week, the largest since early December.
**Incremental CFR ÷ cumulative CFR, matched full weeks:**
- w/e 12-13: (251/438 = 0.57306)/(6635/13278 = 0.49970) = **1.1468**
- w/e 12-20: (244/431 = 0.56612)/(6879/13709 = 0.50179) = **1.1282**
- **current: (247/398 = 0.62060)/(7126/14107 = 0.50513) = 1.2286**

Mon–Sat basis: w/e 12-20 (208/359 = 0.57939)/0.50180 = 1.1546 → **current (221/339 = 0.65192)/(7100/14048 = 0.50541) = 1.2899**.
Mon–Fri basis: 1.2020 (w/e 12-13) → 1.1430 (w/e 12-20) → **(187/292 = 0.64041)/(7066/14001 = 0.50468) = 1.2690**.
**Sequence 1.285 (12-06) → 1.147 → 1.128 → 1.23–1.29.** The ratio has returned to the early-December pulse level on all three windows. Together with the **+4 silent retrospective death addition on 12-24** (§1a), the reading is: **a second round of death-attribution catch-up is under way** — older deaths are being booked now, which compresses the *apparent* death delay and is why the deaths deficit route reads a surplus on all three windows (§3.5).

### 3.3 Growth factor for the cohort weights

Case channels for the weekly incidence ratio r: Mon–Fri **1.0139**; Mon–Sat **0.9443**; full-week / trailing-7 **0.9234**; 14-day per-week **0.9534**. Four-channel mean = (1.0139 + 0.9443 + 0.9234 + 0.9534)/4 = 3.8350/4 = **0.9588**.

§3.4 concludes the case delay curve is *shortening*, and bookings **over**-state incidence when the curve is shortening — so the booked ratios should be nudged **down** a touch. Pulling the other way, a holiday week's bookings tend to understate. The two most robust channels (Mon–Sat 0.9443, 14-day per-week 0.9534) centre on ≈0.949. I resolve at **r = 0.95/week** (prior 0.96), 90% range 0.83–1.07.

Daily growth g = 0.95^(1/7): ln 0.95 = −0.0512933, /7 = −0.00732762, exp = **0.9926992**. Weights w_i = g^i:
w0 1.000000, w1 0.9926992, w2 0.9854517, w3 0.9782571, w4 0.9711150, w5 0.9640250, w6 0.9569868.
**Σw = 6.848535** (running: 1.9926992, 2.9781509, 3.9564080, 4.9275230, 5.8915480, 6.8485348).
*Judgement call:* r remains the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it. It is also the quantity most exposed to the "genuine epidemic turn vs reporting change" ambiguity, which this file cannot resolve (§7(ii)).

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677):
  - Mon–Fri R = 15.233 ⇒ m = 0.4677 × 15 = 7.0155, + 0.4677 × 0.233 = 0.108974 ⇒ **7.124 d**
  - Mon–Sat R = 15.776 ⇒ 7.0155 + 0.4677 × 0.776 = 0.362935 ⇒ **7.378 d**
  - Full-week R = 15.599 ⇒ 7.0155 + 0.4677 × 0.599 = 0.280154 ⇒ **7.296 d**
- *Deficit route* (at last week's adopted curve: m = 8.85, tabulated 8.853, E[d] = 10.98, E/m = 1.2405), with last round's adopted **r = 0.96**:
  - **Mon–Fri**: expected 288 × 0.96 = 276.48 against **292** observed ⇒ **surplus 15.52** at I = 292/5 = 58.4/day ⇒ ΔE = −15.52/58.4 = −0.2658 d ⇒ E = 10.7142 ⇒ m = 10.7142/1.2405 = **8.637 d**
  - **Mon–Sat**: expected 359 × 0.96 = 344.64 against **339** ⇒ deficit 5.64 at I = 339/6 = 56.5/day ⇒ ΔE = +0.0998 ⇒ E = 11.0798 ⇒ m = **8.932 d**
  - **Full-week**: expected 431 × 0.96 = 413.76 against **398** ⇒ deficit 15.76 at I = 398/7 = 56.857/day ⇒ ΔE = +0.2772 ⇒ E = 11.2572 ⇒ m = **9.075 d**

**The routes span 7.124–9.075 — a 27.4% divergence** (last round 8.7%). The two families have pulled apart: residence says *much shorter*, deficit says *slightly longer*. Residence mean = (7.124 + 7.378 + 7.296)/3 = 21.798/3 = **7.266**; deficit mean = (8.637 + 8.932 + 9.075)/3 = 26.644/3 = **8.881**.

**Weighted route centre.** Because the residence routes are contaminated by the suspect-stock step (§3.2) and the stock series now contains a corrupt cell, I weight **deficit 0.65 / residence 0.35**:
0.65 × 8.881 + 0.35 × 7.266 = 5.77265 + 2.54310 = **8.316**.

**Baseline.** Last round's adopted m = 8.85 included an explicit **+0.174 holiday allowance** that the observed Christmas week has now largely falsified (§3.1, §6.3). I remove it: de-holidayed baseline **8.676**.

**Partial pass-through, α = 0.70** (the heuristic is reinstated for cases because the route span blew out from 8.7% to 27.4%): 8.676 + 0.70 × (8.316 − 8.676) = 8.676 − 0.252 = **8.424**.

**New-Year allowance (small, explicit).** Backfill window +1 (12-28…01-03) contains New Year's Day; weeks +2…+4 are clean. Sizing by hand, calibrated by the *observed* Christmas week rather than by assumption: if ≈1 of the 7 days in week +1 is lost and the ≈0.40 share of the cohort arriving in week +1 is delayed ≈1.5 days when it falls in the pause, ΔE ≈ (1/7) × 0.40 × 1.5 = **0.0857 d** ⇒ Δm = 0.0857/1.2405 = **0.069 d**. Adopt **+0.07** (last round's Christmas-plus-New-Year allowance was +0.17; halving it is the direct consequence of §6.3).

⇒ 8.424 + 0.07 = 8.494. **Adopted median m = 8.50 days** (prior 8.85, **−4.0%**). The final +0.006 rounding is upward because the three deficit routes — the ones built from actually-booked counts rather than from the stock series with its corrupt cell — all sit above the adopted value.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time from its **tabulated** median (8.853) to the new target: F_new(d) = F_old(d × 8.853/8.50) = F_old(1.0415294 d). The asymptote is **held at 0.966**, so no multiplicative correction is applied.
Worked example, d = 4: 4 × 1.0415294 = 4.1661176 ⇒ F_old = .2021 + 0.1661176 × (.2615 − .2021) = .2021 + 0.0098674 = **.21197 ⇒ .2120**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .0220 | .0234 | .1022 | .1537 | .2120 | .2746 | .3404 |

continuing .4062 .4696 .5290 .5836 .6330 .6775 .7167 (d = 7…13); .7505 .7804 .8066 .8288 .8473 .8629 .8765 (14…20); .8884 .8988 .9075 .9148 .9204 .9255 .9305 (21…27); .9346 .9376 .9402 .9423 .9448 .9474 .9497 (28…34); asymptote **0.966**.
*(The d = 1 entry .0234 is the correct image of the compressed argument 1.0415 and is deliberately close to F(0); the compression concentrates mass later in day 1 than the old grid did. Two points beyond the old table's end were needed: F_old was extended to d = 35 (.9488) and d = 36 (.9509) with decaying increments toward the 0.966 asymptote, and F_new(33) = F_old(34.371) = .9474, F_new(34) = F_old(35.412) = .9497.)*
Median check: F(8) = .4696, F(9) = .5290 ⇒ 8 + (0.500 − 0.4696)/0.0594 = 8 + 0.512 = **8.512 d** (0.012 d above the 8.50 target — this is the tabulated median next round's deficit route should use). E[d] = 8.50 × 1.2405 = **10.54 d**; E/m = **1.2405**, preserved by the pure time rescale.
*Asymptote held at 0.966* because the structural negatives are unchanged or worse: the **11-02 row still has not healed at 57 days**, 10-07/10-08 are permanently blank (83/82 days), 10-25 suspects blank (65 days), the suspect channels are dark (147 / 171 days), a new corrupt cell appeared (12-26 suspects = 229), and 142 dumpless days of material are ageing somewhere. The 12-26/12-27 confirmed blanks are **not** counted against it — §1a shows the sitreps published the figures and the mirror simply has not reached those dates yet, exactly as happened with 12-19, which has since healed. The positive accrual evidence (seventh forward-only round; 13 of 14 daily cells reconciling exactly; last round's metadata-recovered Saturday confirmed to the unit; no supersession in 85 days) is expressed through the **residual ratio** instead (§4), which is the parameter it bears on.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653):
  - Mon–Fri R_d = 23.786 ⇒ m_d = 0.3653 × 23 = 8.4019, + 0.3653 × 0.786 = 0.287126 ⇒ **8.689 d**
  - Mon–Sat R_d = 24.199 ⇒ 0.3653 × 24 = 8.7672, + 0.3653 × 0.199 = 0.072695 ⇒ **8.840 d**
  - Full-week R_d = 25.135 ⇒ 0.3653 × 25 = 9.1325, + 0.3653 × 0.135 = 0.049316 ⇒ **9.182 d**
- *Deficit route* (at the prior curve: m_d = 11.70, tabulated 11.704, E_d = 14.17, E_d/m_d = 1.2113), with **r_d = 1.00** (inherited convention):
  - **Mon–Fri**: expected 165 against **187** ⇒ **surplus 22** at I_d = 187/5 = 37.4/day ⇒ ΔE_d = −0.58824 ⇒ E_d = 13.5818 ⇒ m_d = 13.5818/1.2113 = **11.213 d**
  - **Mon–Sat**: expected 208 against **221** ⇒ surplus 13 at I_d = 221/6 = 36.833/day ⇒ ΔE_d = −0.35294 ⇒ E_d = 13.8171 ⇒ m_d = **11.407 d**
  - **Full-week**: expected 244 against **247** ⇒ surplus 3 at I_d = 247/7 = 35.286/day ⇒ ΔE_d = −0.08503 ⇒ E_d = 14.0850 ⇒ m_d = **11.628 d**

**The routes span 8.689–11.628 — a 33.8% divergence** (last round 8.3%). Residence mean = 26.711/3 = **8.904**; deficit mean = 34.248/3 = **11.416**.

**Weighted route centre** (same 0.65 deficit / 0.35 residence weighting, for the same reason — and with an extra reason on the death side: **R_d borrows the case-side suspect stock in its numerator**, so it falls mechanically whenever the stock falls *and* death bookings rise, and **both happened this week**, making the residence routes doubly contaminated):
0.65 × 11.416 + 0.35 × 8.904 = 7.42040 + 3.11640 = **10.537**.

**Baseline** = prior 11.70 less its **+0.14 holiday allowance** = **11.56**. **Pass-through α = 0.70**: 11.56 + 0.70 × (10.537 − 11.56) = 11.56 − 0.7161 = **10.844**. **New-Year allowance**: ΔE_d ≈ (1/7) × 0.33 × 1.5 = 0.0707 ⇒ Δm_d = 0.0707/1.2113 = **0.058** ⇒ 10.902.

**Adopted median m_d = 10.90 days** (prior 11.70, **−6.8%**).
*Why move down:* every one of the six routes sits below the prior 11.70; the deficit route reads a **surplus** of 3–22 deaths on all three windows (deaths are arriving *faster* than the prior curve predicted); the CFR ratio re-spiked to 1.23–1.29, the signature of active retrospective attribution catch-up; the +4 silent death addition on 12-24 is a direct, if tiny, instance of it; and the suspect queue fell 16%.
*Why only 70% pass-through:* the deficit route cannot distinguish a genuine curve shift from a transient attribution batch — exactly the ambiguity the chain has met twice before (12-06 spike, then unwind) — and the residence routes are the contaminated ones.

⇒ **case–death curve gap 10.90 − 8.50 = 2.40 d** (prior runs 3.95, 2.80, 3.20, 3.60, 2.85, 2.60, 3.15, 2.20, 2.60, 2.85). Inside the chain's range, toward its narrow end, consistent with deaths catching up faster than cases this week.

**Curve.** F_d(d) = prior F_d rescaled in time from its **tabulated** median (11.704): F_d_new(d) = F_d_old(d × 11.704/10.90) = F_d_old(1.0737615 d); asymptote **held at 0.940** (same reasoning as cases, plus: the suspected-deaths channel has been dark 171 days and 3018 confirmed cases still carry no recorded outcome).
Worked example, d = 6: 6 × 1.0737615 = 6.442569 ⇒ F_d_old = .2322 + 0.442569 × (.2798 − .2322) = .2322 + 0.0210663 = **.25327 ⇒ .2533**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F_d | .0210 | .0473 | .0795 | .1156 | .1573 | .2035 | .2533 |

continuing .3050 .3568 .4073 .4566 .5048 .5506 .5924 (d = 7…13); .6298 .6639 .6954 .7240 .7496 .7715 .7909 (14…20); .8080 .8225 .8344 .8450 .8553 .8648 .8723 (21…27); .8794 .8840 .8890 .8940 .8983 .9022 .9058 (28…34); asymptote **0.940**.
*(F_d_old was extended to d = 35 (.9007), 36 (.9042), 37 (.9074) with decaying increments toward 0.940, to cover arguments up to 34 × 1.07376 = 36.51.)*
Median check: F_d(10) = .4566, F_d(11) = .5048 ⇒ 10 + (0.500 − 0.4566)/0.0482 = 10 + 0.900 = **10.900 d** ✓ exactly on target. E_d = 10.90 × 1.2113 = **13.20 d**; E_d/m_d = **1.2113** (the ratio next round's deficit route should use).

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights (Σw = **6.848535**).

**Publication branch for horizon 0 is no longer needed.** Last round I carried a 0.96/0.04 branch over whether a report existed for the cohort week's final Sunday. This round the question is **settled in the data**: SitRep **N°227 for 2026-12-27** is recorded in the metadata with its grid values (59 / 26 / 3963 / 900) and the series carries a 12-27 row. **p(a 12-27 report exists) = 1.00**; ages 6…0 are used directly, with no blend. This removes a small source of spread from horizon 0.

### Cases

**Horizon 0** (ages 6,5,4,3,2,1,0 against w0…w6):
.3404×1.000000 = 0.340400; .2746×0.9926992 = 0.272595; .2120×0.9854517 = 0.208916; .1537×0.9782571 = 0.150358; .1022×0.9711150 = 0.099248; .0234×0.9640250 = 0.022558; .0220×0.9569868 = 0.021054.
Running sum: 0.612995, 0.821911, 0.972269, 1.071517, 1.094075, **1.115129**. /6.848535 = 0.162828 ⇒ **h0 = 0.837172**.

**+1** (ages 13…7): 0.716700 + 0.672554 + 0.623791 + 0.570911 + 0.513720 + 0.452706 + 0.388728 = **3.939110**; /6.848535 = 0.575176 ⇒ still **0.424824**.
**+2** (ages 20…14): 0.876500 + 0.856600 + 0.834973 + 0.810780 + 0.783301 + 0.752325 + 0.718219 = **5.632698**; /6.848535 = 0.822438 ⇒ still **0.177562**.
**+3** (ages 27…21): 0.930500 + 0.918743 + 0.907010 + 0.894910 + 0.881287 + 0.866466 + 0.850187 = **6.249103**; /6.848535 = 0.912473 ⇒ still **0.087527**.
**+4** (ages 34…28): 0.949700 + 0.940483 + 0.931055 + 0.921812 + 0.913042 + 0.903870 + 0.894400 = **6.454362**; /6.848535 = 0.942444 ⇒ still **0.057556**.
Increments: +1 = 0.412348; +2 = 0.247262; +3 = 0.090035; +4 = 0.029971. Σ = **0.779616**; + residual 0.057556 = 0.837172 ✓.

**Two adopted adjustments.**
1. **Residual 0.052** (curve implies 0.057556; ratio **held at 0.90** ⇒ 0.057556 × 0.90 = 0.051800 ⇒ **0.052**). *Below the curve:* the series demonstrably self-heals for values and never revises down — last round's metadata-recovered 12-19 pair (71/43) was confirmed to the unit, 12-18 was re-covered unchanged, 13 of 14 daily cells reconcile exactly, the single exception is an *upward* addition, and `outdated_INSP_reports.csv` shows **no supersession in 85 days**. *Held at 0.90, not tightened:* that evidence bears on the absence of *silent downward revision*, not on eventual *completeness*; and the **11-02 row still has not healed at 57 days**, 10-07/10-08 are permanent, a new corrupt cell appeared (12-26 suspects), and 142 dumpless days of material are ageing.
   Rescale Σlate to 0.837 − 0.052 = 0.785: factor 0.785/0.779616 = 1.0069059 ⇒ +1 = 0.415196, +2 = 0.248970, +3 = 0.090657, +4 = 0.030178 (Σ = 0.785001 ✓).
2. **Shave +1 by 2.5%** (0.010380), loading it onto +2/+3/+4 on a **split 0.55 / 0.30 / 0.15**. *For a smaller shave than last round's 3.0%:* (i) the curve-based +1 has over-predicted in every prior run of the chain, so some shave is always warranted; but (ii) the cohort week **ends only moderately firm** — 12-25 at factor 0.967, 12-26 at 0.827, 12-27 at 1.038 against the daily mean — where last round the final two days printed 1.220 and 1.187, so the week has done *less* of its own catch-up than last week's did and owes *more* to week +1; (iii) week +1 is New Year week, but Christmas week has just demonstrated that the holiday effect on this pipeline is small. *For the split:* with weeks +2/+3/+4 all clean, the displaced mass should favour **+2** (the immediate post-holiday catch-up week, 01-04…01-10), hence 0.55/0.30/0.15 rather than last round's holiday-tilted 0.45/0.36/0.19.
   ⇒ +2 += 0.010380 × 0.55 = 0.005709; +3 += 0.003114; +4 += 0.001557.
   ⇒ +1 = 0.404816, +2 = 0.254679, +3 = 0.093771, +4 = 0.031735 (Σ = 0.785001). Rounding to 3 dp with the identity closed:

| cases | +1 (01-03) | +2 (01-10) | +3 (01-17) | +4 (01-24) |
|---|---|---|---|---|
| `late_report_fraction` | **0.405** | **0.255** | **0.094** | **0.031** |
| `still_unreported_fraction` | **0.432** | **0.177** | **0.083** | **0.052** |

Coherence: 0.405 + 0.255 + 0.094 + 0.031 = 0.785; + 0.052 = **0.837** ✓; cumulative 0.837 − 0.405 = 0.432 → 0.177 → 0.083 → 0.052 ✓ (non-increasing ✓).

### Deaths

**Horizon 0**: .2533×1.000000 = 0.253300; .2035×0.9926992 = 0.202014; .1573×0.9854517 = 0.155012; .1156×0.9782571 = 0.113087; .0795×0.9711150 = 0.077204; .0473×0.9640250 = 0.045598; .0210×0.9569868 = 0.020097. Sum = **0.866312**; /6.848535 = 0.126493 ⇒ **h0 = 0.873507**.

**+1** (ages 13…7): 0.592400 + 0.546580 + 0.497456 + 0.446672 + 0.395535 + 0.343964 + 0.291881 = **3.114488**; /6.848535 = 0.454767 ⇒ still **0.545233**.
**+2** (ages 20…14): 0.790900 + 0.765867 + 0.738695 + 0.708258 + 0.675313 + 0.640016 + 0.602710 = **4.921759**; /6.848535 = 0.718659 ⇒ still **0.281341**.
**+3** (ages 27…21): 0.872300 + 0.858486 + 0.842857 + 0.826627 + 0.810298 + 0.792911 + 0.773245 = **5.776724**; /6.848535 = 0.843498 ⇒ still **0.156502**.
**+4** (ages 34…28): 0.905800 + 0.895613 + 0.885231 + 0.874562 + 0.863321 + 0.852198 + 0.841574 = **6.118299**; /6.848535 = 0.893373 ⇒ still **0.106627**.
Increments: +1 = 0.328274, +2 = 0.263892, +3 = 0.124839, +4 = 0.049875; Σ = 0.766880; + 0.106627 = 0.873507 ✓.

**Residual 0.091.** The curve implies 0.106627, which is 1.8526× the cases curve residual (0.057556). The chain's adopted multiple went 1.90× → 1.70× → 1.78× → 1.85×; I adopt **1.75×** ⇒ 1.75 × 0.052 = 0.0910 ⇒ **0.091**.
*Why lower it from 1.85×:* the deaths-specific catch-up has **re-accelerated** (CFR ratio 1.128 → 1.23–1.29 on three windows; a direct +4 retrospective addition observed on 12-24; the deficit route reads a surplus on all three windows), so more of the deep unobserved death queue should be expected to clear *faster* than the curve implies, which is exactly what a lower residual multiple encodes. *Why not lower still:* a single week of re-spike has twice before (12-06) proved partly transient, and the suspected-deaths channel has been dark 171 days.
Rescale Σlate to 0.874 − 0.091 = 0.783 (factor 0.783/0.766880 = 1.0210201): +1 = 0.335174, +2 = 0.269439, +3 = 0.127463, +4 = 0.050923. Shave +1 by the **same relative 2.5%** (0.008379), loading 0.55/0.30/0.15 ⇒ +0.004608 / +0.002514 / +0.001257 ⇒ +1 = 0.326795, +2 = 0.274047, +3 = 0.129977, +4 = 0.052180 (Σ = 0.782999). Rounding with the identity closed:

| deaths | +1 (01-03) | +2 (01-10) | +3 (01-17) | +4 (01-24) |
|---|---|---|---|---|
| `late_report_fraction` | **0.327** | **0.274** | **0.130** | **0.052** |
| `still_unreported_fraction` | **0.547** | **0.273** | **0.143** | **0.091** |

Coherence: 0.327 + 0.274 + 0.130 + 0.052 = 0.783; + 0.091 = **0.874** ✓; cumulative 0.874 − 0.327 = 0.547 → 0.273 → 0.143 → 0.091 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Publication branch: retired this round** (§4) — the 12-27 sitrep exists, so horizon 0 loses the extra bounded spread it carried last round.
- **Third driver: an unmodelled batch release.** 142 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.090 at p95, +0.058 p90, +0.037 p85, +0.022 p80, +0.013 p75, +0.005 p70, +0.002 p65, +0.001 p60, 0 below — marginally larger than last run's, since the gap grew 135 → 142 days) and smaller ones to cases `late_+3` (+0.019 p95, +0.012 p90, +0.006 p85, +0.003 p80, +0.001 p75) and deaths `late_+3` (+0.027 p95, +0.017 p90, +0.009 p85, +0.004 p80).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases and deaths `late_+1` (both *decreasing* in m), cases `late_+2` (dips at the very top: p90 path 0.279613, p95 path 0.278548), deaths `late_+2` (peaks at the p65 path and falls away on both sides) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. Where the sorted median then differs from the median-path value I shift the whole sorted set so the reported median matches the median scenario and the §4 identity is preserved for the medians: **deaths `late_+2` shifted +0.004633** (sorted median 0.269367 → 0.274000). Cases `late_+1`/`+2`/`+3`/`+4` and deaths `late_+1`/`+3`/`+4` sort to medians of exactly 0.405 / 0.255 / 0.094 / 0.031 / 0.327 / 0.130 / 0.052, so no shift was needed.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ~±0.030 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 8.50, spread **0.75×–1.45×** (last round 0.76×–1.40×, i.e. a **modest widening**): p05 6.38, p10 6.84, p15 7.14, p20 7.40, p25 7.60, p30 7.80, p35 7.97, p40 8.15, p45 8.31, **p50 8.50**, p55 8.72, p60 8.94, p65 9.19, p70 9.48, p75 9.83, p80 10.22, p85 10.69, p90 11.36, p95 12.33 days. The shape is last round's relative ladder with the below-median deviations stretched by 1.04384 and the above-median deviations by 1.125. *Why widen when last round narrowed:* the route span blew out from 8.7% to **27.4%** and the two route families now disagree in *direction*. *Why not widen more:* right-truncation is zero for the first time in the chain (0 of 7 cohort days extrapolated), the publication branch is resolved, and the holiday risk that was unquantified last round has now been observed and was mild. *(Route placement: residence Mon–Fri 7.12 ≈ p13; residence full-week 7.30 ≈ p18; residence Mon–Sat 7.38 ≈ p19; deficit Mon–Fri 8.64 ≈ p54; deficit Mon–Sat 8.93 ≈ p60; deficit full-week 9.08 ≈ p63. The adopted median sits between the two clusters, as the 0.65/0.35 weighting intends.)*
**For m_d (deaths)**, median 10.90, spread **0.72×–1.50×** (last round 0.74×–1.44×): p05 7.85, p10 8.47, p15 8.88, p20 9.21, p25 9.52, p30 9.79, p35 10.04, p40 10.28, p45 10.58, **p50 10.90**, p55 11.20, p60 11.52, p65 11.89, p70 12.30, p75 12.76, p80 13.32, p85 14.02, p90 14.98, p95 16.35 days (stretch factors 1.07775 / 1.13585). *(Routes: 8.69 ≈ p13, 8.84 ≈ p15, 9.18 ≈ p19, 11.21 ≈ p55, 11.41 ≈ p58, 11.63 ≈ p62 — the widest route spread of the chain, which is why this is the widest deaths ladder of the chain.)*

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at five anchor scales per metric in an earlier run; because the family is the *same* one-parameter time-stretch family (this round's curves are further stretches of the same base), I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the family's interpolated value at the same m). Δ absorbs what changed — new weights, branch retirement — none of which is strongly m-dependent, so a constant shift is the right first-order correction. **Both ladders lie entirely inside the existing anchor range, so no slope extrapolation was needed.**

*Cases.* Family anchors: m = 4.90 (0.717305, 0.186922, 0.072678, 0.047355, 0.040678), 6.70 (0.798406, 0.313322, 0.115478, 0.064556, 0.049278), 8.00 (0.834406, 0.398722, 0.161078, 0.087756, 0.060978), 9.80 (0.867706, 0.499522, 0.234279, 0.120556, 0.082978), 11.80 (0.893706, 0.591522, 0.320279, 0.156556, 0.110978). Segment slopes per day: [4.90,6.70] (0.045056, 0.070222, 0.023778, 0.009556, 0.004778); [6.70,8.00] (0.027692, 0.065692, 0.035077, 0.017846, 0.009000); [8.00,9.80] (0.018500, 0.056000, 0.040667, 0.018222, 0.012222); [9.80,11.80] (0.013000, 0.046000, 0.043000, 0.018000, 0.014000); [11.80,15.30] (0.009000, 0.037000, 0.041500, 0.021500, 0.016500).
Family value at m = 8.50 = 8.00-anchor + 0.50 × the [8.00,9.80] slopes = (0.843656, 0.426722, 0.181412, 0.096867, 0.067089). My exact values at 8.50 (§4): (0.837172, 0.424824, 0.177562, 0.087527, 0.057556) ⇒ **Δ = (−0.006484, −0.001898, −0.003850, −0.009340, −0.009533)**, all negative as expected.
*Deaths.* Family anchors: 6.45 (0.788000, 0.299403, 0.124006, 0.082604, 0.070101), 9.50 (0.863201, 0.480503, 0.225705, 0.129205, 0.093000), 11.80 (0.892101, 0.582602, 0.318204, 0.179306, 0.121601), 14.80 (0.914400, 0.676901, 0.430305, 0.261206, 0.169901), 17.80 (0.927900, 0.742901, 0.526305, 0.348206, 0.226901). Slopes: [6.45,9.50] (0.024656, 0.059377, 0.033344, 0.015279, 0.007508); [9.50,11.80] (0.012565, 0.044391, 0.040217, 0.021783, 0.012435); [11.80,14.80] (0.007433, 0.031433, 0.037367, 0.027300, 0.016100); [14.80,17.80] (0.004500, 0.022000, 0.032000, 0.029000, 0.019000).
Family at m_d = 10.90 = 9.50-anchor + 1.40 × the [9.50,11.80] slopes = (0.880792, 0.542650, 0.282009, 0.159701, 0.110409); my exact values (0.873507, 0.545233, 0.281341, 0.156502, 0.106627) ⇒ **Δ = (−0.007285, +0.002583, −0.000668, −0.003199, −0.003782)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved — they move the exact curve values onto my adopted §4 values): cases h0 **−0.000172**, still_+1 **+0.007176**, +2 **−0.000562**, +3 **−0.004527**, +4 **−0.005556**; deaths h0 **+0.000493**, still_+1 **+0.001767**, +2 **−0.008341**, +3 **−0.013502**, +4 **−0.015627**.
**Combined per-quantity offset applied to every family value** (Δ + §4): cases h0 −0.006656, S1 +0.005278, S2 −0.004412, S3 −0.013867, S4 −0.015089; deaths h0 −0.006792, S1 +0.004350, S2 −0.009009, S3 −0.016701, S4 −0.019409. *Verification at the median:* cases 0.843656 − 0.006656 = 0.837000 ✓, 0.426722 + 0.005278 = 0.432000 ✓, 0.181412 − 0.004412 = 0.177000 ✓, 0.096867 − 0.013867 = 0.083000 ✓, 0.067089 − 0.015089 = 0.052000 ✓; deaths 0.880792 − 0.006792 = 0.874000 ✓, 0.542650 + 0.004350 = 0.547000 ✓, 0.282009 − 0.009009 = 0.273000 ✓, 0.159701 − 0.016701 = 0.143000 ✓, 0.110409 − 0.019409 = 0.091000 ✓.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor f = |p − 50|/45): cases h0 ∓0.014; cases still_+3 ∓0.010; cases still_+4 ∓0.021; cases `late_+1` ±0.016 (shave-size uncertainty); cases `late_+2` ±0.014; cases `late_+4` ±0.008 (capped so p05 stays > 0); deaths h0 ∓0.015; deaths still_+3 ∓0.014; deaths still_+4 ∓0.026; deaths `late_+1` ±0.017; deaths `late_+2` ±0.014; deaths `late_+3` ±0.017; deaths `late_+4` ±0.011. The cases h0 allowance is **smaller** than last round's (∓0.017) because zero cohort days are extrapolated and the publication branch is resolved; the deaths allowances are **slightly larger** because the attribution signal re-spiked and the death route span is the chain's widest. `still_+1` and `still_+2` get no extra widening: the m-ladder alone already spans 0.296–0.616 and 0.103–0.338 (cases) and 0.387–0.715 and 0.162–0.471 (deaths). Cases `late_+3` gets no symmetric widening (its asymmetric batch allowance carries the tail), matching previous rounds' treatment.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.763–0.906** (width 0.143, against the prior's 0.134 — **widened**, because the route span tripled and the route families now disagree in direction); still_+1 0.296–0.616; still_+4 0.012–0.126. Deaths: h0 **0.801–0.930** (width 0.129, against the prior's 0.115 — widened on a route span that went 8.3% → 33.8%); still_+1 0.387–0.715; still_+4 0.035–0.206.

---

## 6. Scoring the prior (`2026-12-22`) and what I changed

The prior forecast the **w/e 12-20 cohort** from an anchor at 12-18, with 12-19 recovered from metadata and 12-20 extrapolated. Its headline (0.842 of that cohort's eventual cases unreported at 12-20) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries. Week +1 of that cohort (w/e 12-27) is now fully covered.

1. **Its single biggest methodological bet paid off exactly.** It read the 12-19 metadata cells (71 / 43) as *daily increments* on a five-day reconciliation and used them for the whole Mon–Sat analysis, flagging in §7(xi) that a wrong reading would move m to ≈8.98 and m_d to ≈12.10. The series now reads 12-19 as **13637 / 6843** — i.e. **+71 / +43 exactly**. **Change:** the same device is now applied with much more confidence to **both** 12-26 and 12-27, on a twelve-day reconciliation, giving the chain's first zero-extrapolation cohort week.
2. **Its Sunday extrapolation was too low for a fourth consecutive round — and is now moot.** It predicted Sunday 12-20 at **59 cases / 29 deaths** (ratios 0.1652 / 0.1399); realised **72 / 36** (ratios 0.2006 / 0.1731). **Change:** the Sunday extrapolation step is **eliminated entirely** this round (12-27 is recovered from SitRep N°227, not estimated), which removes the chain's most persistent bias. §7(viii) records what remains.
3. **Its holiday allowance was too large — the largest discretionary input in the file, and it is now testable.** It added +0.174 d to m and +0.14 d to m_d, and tilted the +1 shave split toward week +3, on the premise that Christmas and New Year would impair the pipeline; it explicitly flagged (§7(x)) that "if the holidays prove neutral, the correct medians are ≈8.68 and ≈11.54". **Observed:** sitreps unbroken N°221–227 across Christmas, the mirror advanced 7 days in 7, 12-24 was the week's largest case day (+71), and the only visible holiday artefact is the corrupt 12-26 suspects cell. **Change:** the Christmas allowance is **removed** (baseline de-holidayed to 8.676 / 11.56), replaced by a **halved New-Year-only allowance (+0.07 / +0.06)**, and the shave split is returned from the holiday-tilted 0.45/0.36/0.19 to **0.55/0.30/0.15**, favouring the clean post-holiday week +2.
4. **Its week totals were slightly low again.** Predicted 418 cases / 237 deaths for w/e 12-20; realised **431 / 244** (−3.0% / −2.9%), against −1.8% / −3.2% the round before. Entirely attributable to point 2. **Change:** none needed beyond point 2.
5. **Its m = 8.85 now looks ≈0.4 d high; its m_d = 11.70 ≈0.8 d high.** This round's weighted route centres are **8.316** and **10.537**. Both prior values sit at ≈p63 and ≈p62 of the new ladders. **Change:** m 8.85 → **8.50**, m_d 11.70 → **10.90**, gap 2.85 → **2.40 d**.
6. **Its stock reading was right for a week and then overturned.** It re-read the suspect channel as "flat-to-rising" and predicted the w/e 12-20 mean at ≈1058.9; realised **1058.29** — a 0.06% error, the chain's best. But the channel then **fell 16.2%** to ≈887. **Change:** the channel is re-read as **sharply falling**, but the residence routes it drives are **down-weighted to 0.35** because the step looks like an inflow reduction rather than faster processing (§3.2) and because the series now contains a corrupt stock cell.
7. **Its central death judgement — "the CFR spike has settled onto a stable plateau" — did not hold for a second week.** The matched-window ratio went 1.155 → **1.23–1.29**, back to the early-December pulse level, and a **+4 silent retrospective death addition** appeared on 12-24. **Change:** the deaths residual multiple is cut **1.85× → 1.75×** (deaths arriving faster than the curve implies), and m_d takes the larger downward move of the two metrics.
8. **Its r = 0.96 was about right.** Realised case channels average **0.9588**. **Change:** r 0.96 → **0.95**, nudged *below* the channel mean because a *shortening* delay curve inflates bookings relative to incidence — the mirror image of last round's reasoning, which went the other way for the same structural reason.
9. **Its residual-ratio hold at 0.90 stands.** Accrual held forward-only for a seventh round and 13 of 14 daily cells reconciled exactly, but 11-02 is still unhealed at 57 days and a new corrupt cell appeared. **Change:** ratio **held at 0.90** (cases residual 0.055 → 0.052, purely because the curve residual fell with m).
10. **Its +1 shave of 3.0% rested on a week that ended firm (12-18 at 1.220, 12-19 at 1.187).** This week ends only moderately firm (12-25 0.967, 12-26 0.827, 12-27 1.038). **Change:** shave reduced to **2.5%**.
11. **Its publication-branch hedge (0.96/0.04) is resolved.** SitRep N°227 for 12-27 exists in the metadata. **Change:** branch **retired**; horizon 0 is computed on ages 6…0 only, and its symmetric widening is cut ∓0.017 → ∓0.014.
12. **No reconciliation batch landed, and the dumpless gap grew 135 → 142 days.** **Change:** batch right-tail allowances marginally enlarged again.
13. **Interval widths.** Last round narrowed both ladders on route spans that had halved. Those spans have now **tripled** (8.7% → 27.4% cases; 8.3% → 33.8% deaths) and the route families disagree in direction. **Change:** both ladders **widened** (cases 0.76–1.40 → 0.75–1.45; deaths 0.74–1.44 → 0.72–1.50), but less than the route span alone would justify, because right-truncation is zero and the publication branch is resolved.
14. **Its implied-count trickle arithmetic can now be recomputed.** It put the cases backfill trickle at 49.9/day for w/e 12-20; recomputed on realised data (booked 431, true ≈ 431/0.966 = 446.2, its h0 0.842 ⇒ on-time 70.5) it was **51.5/day** — a 3.1% under-call. The deaths equivalent was 29.7/day predicted against **30.6/day** recomputed (−2.9%).

**Changes made as a result.** (i) both weekend days recovered from verified metadata daily cells — **zero extrapolated cohort days**; (ii) the Christmas holiday allowance **removed** on direct observation and replaced by a halved New-Year-only allowance; (iii) m 8.85 → **8.50** and m_d 11.70 → **10.90** via a **0.65 deficit / 0.35 residence** weighted route centre at **70% pass-through**, gap **2.40 d**; (iv) r 0.96 → **0.95**, nudged *down* because the curve is shortening; (v) both asymptotes **held** (0.966 / 0.940); (vi) residual ratio **held at 0.90** (cases residual 0.052) and the deaths multiple cut **1.85× → 1.75×** (0.091) on the re-spiked attribution signal; (vii) the +1 shave cut **3.0% → 2.5%** because the week ends less firm; (viii) the shave split returned to **0.55/0.30/0.15** toward the clean week +2; (ix) **both ladders widened** on tripled route spans that disagree in direction; (x) batch allowances marginally enlarged (135 → 142 dumpless days); (xi) the **publication branch retired** (SitRep N°227 exists); (xii) the corrupt 12-26 suspects cell excluded from every stock mean.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 398/0.966 = **412.0**. *Propagated route:* w/e 12-20 booked 431 at asymptote 0.966 ⇒ true ≈ 446.2; × r = 0.95 ⇒ **423.9**. The two agree to **2.9%**. Adopt **≈ 418 true cases** in 12-21…12-27 (roughly 365–480).
*Deaths, direct:* 247/0.940 = **262.8**; *propagated:* 244/0.940 = 259.6 × 0.95 = **246.6**. These agree to **6.2%** — wider than last round's 1.7%, the arithmetic signature of a death week that out-ran r. Adopt **≈ 255** (roughly 215–300).
**Implied arrivals (medians × cohort).** Cases — not yet reported at 12-27 ≈ 0.837 × 418 = **350**; arriving in week +1 ≈ 169, +2 ≈ 107, +3 ≈ 39, +4 ≈ 13; still outstanding after four weeks ≈ **22**. Deaths — ≈ 0.874 × 255 = **223** outstanding at 12-27; +1 ≈ 83, +2 ≈ 70, +3 ≈ 33, +4 ≈ 13; ≈ **23** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.837) × 418 = **68** cases, so of the ≈**398** booked during 12-21…12-27, ≈ **330 (82.9%) were late reports for earlier cohorts** = **47.1/day**. The same statistic for w/e 12-20 recomputed on realised data (booked 431, true ≈ 446.2, prior h0 0.842 ⇒ on-time 70.5) is 360.5/7 = **51.5/day**. The case backfill stream is **down 8.5%**. For deaths: on-time = (1 − 0.874) × 255 = **32**, so of ≈247 booked, ≈ **215 (87.0%)** were late reports for earlier cohorts = **30.7/day**, against (booked 244, true ≈ 259.6, prior h0 0.885 ⇒ on-time 29.9) 214.1/7 = **30.6/day** — **flat (+0.3%)**. **The two streams have separated**: the case backfill stream is thinning while the death backfill stream holds, which is the count-level expression of the CFR-ratio re-spike and is the main reason m and m_d move down by different amounts.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so R_d falls mechanically whenever the stock falls *and* death bookings rise — **both happened this week**, which is precisely why the residence routes are weighted only 0.35 (§3.5).
(ii) **Incidence change vs reporting speed cannot be separated — still the dominant uncertainty.** Cases are down 4–8% on three of four channels while deaths are up 1–13%; a genuine epidemic turn with a lagging death series and a 20% shortening of case residence would look identical. I split the difference by nudging r down (0.95) *and* m down (8.50), rather than loading the move onto either. Only an onset-dated curve would settle it, and there is none.
(iii) **Attribution timing cannot be separated from true mortality.** The CFR ratio's path 1.285 → 1.147 → 1.128 → 1.23–1.29 reads as a second attribution batch on a mildly elevated base, but a true mortality oscillation would look identical. This is why the deaths pass-through is only 70% and why the residual multiple was cut one notch (1.85 → 1.75) rather than two.
(iv) **Testing / detection scale-up still cannot be measured directly.** No test-count, lab-capacity or turnaround series exists in the repo. The 16% stock drop at flat confirmations is consistent with a discard batch (faster processing), with reduced holiday admissions (unchanged processing), or with a genuinely smaller suspect pool — and the aggregates cannot separate them. This single ambiguity is worth ≈±0.8 d on m.
(v) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 142-dumpless-day count.
(vi) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**147 days**), `national_cumulative_suspected_deaths` at 07-11 (**171 days**). The suspects-in-isolation stock is the only window onto pending confirmations, and this week **one of its seven cells is corrupt** (12-26 = 229), so even that window is partly obscured; if 12-26 were truly near 229, the full-week mean would be 796.7 instead of 886.9, R would fall to 14.0 and m toward ≈8.3 — about 0.005 lower on `unreported_this_week`, inside the lo10/hi10 band.
(vii) **No epi-week completeness flag exists** in the repo, so the "flagged incomplete epi week" signal named in the brief cannot be used; right-truncation is assessed only from observed-day coverage (5/7 in the series, 7/7 including the two metadata-recovered days, **0/7 extrapolated**).
(viii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are an earlier run's exactly-computed family table shifted by a constant Δ, rather than nineteen fresh full-table evaluations. Δ is pinned to my own exact median computation, so the median row is exact; no slope extrapolation was required (both ladders lie inside the anchor range), so the far-tail approximation error is ≲0.004, far inside the quoted intervals.
(ix) **The metadata-recovered weekend (47/34 and 59/26)** is a recorded *disagreement* with the series, which carries no 12-26/12-27 confirmed values. I use the series for the anchor and all cumulative levels, and the metadata cells only for within-week shape, on the strength of a twelve-day exact reconciliation and the fact that last round's identical inference was confirmed to the unit (§6.1). If that reading were wrong, the Mon–Sat and full-week channels in §3.1–§3.5 would collapse back to the Mon–Fri ones, which would push m toward ≈8.19 and m_d toward ≈10.61 — about 0.004 and 0.006 lower on `unreported_this_week`, inside the inner bands.
(x) **The 0.65/0.35 route weighting is the largest discretionary input in this file.** At equal weights the centres would be 8.074 (cases) and 10.160 (deaths), giving m ≈ 8.07 + 0.07 = 8.14 and m_d ≈ 10.58 + 0.06 = 10.64 after pass-through — `unreported_this_week` ≈ 0.830 (cases) and ≈0.871 (deaths), about 0.007 and 0.003 below the adopted medians, i.e. inside the lo10 band. At full deficit weight they would be 8.72 and 11.14, giving ≈0.841 and ≈0.876. I note this explicitly so a reader can back it out.
(xi) **The +4 retrospective death addition on 12-24** is a single observation. It is used only as qualitative support for the direction of the deaths residual multiple, never as a calibration quantity.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.405+0.255+0.094+0.031 = 0.785, +0.052 = 0.837 = h0; deaths 0.327+0.274+0.130+0.052 = 0.783, +0.091 = 0.874 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.763/0.296/0.103/0.038/0.012, p25 0.809/0.378/0.143/0.061/0.031, p50 0.837/0.432/0.177/0.083/0.052, p75 0.869/0.506/0.231/0.113/0.080, p95 0.906/0.616/0.338/0.164/0.126; deaths p05 0.801/0.387/0.162/0.073/0.035, p25 0.848/0.486/0.218/0.105/0.059, p50 0.874/0.547/0.273/0.143/0.091, p75 0.901/0.617/0.345/0.197/0.132, p95 0.930/0.715/0.471/0.303/0.206); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §5 ladder and the §5 offsets; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata JSON, or `outdated_INSP_reports.csv`.
