# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-12-22 · **information cutoff** 2026-12-22T05:59Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-12-22.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series. Rows now run through **2026-12-19**, but the **12-19 row carries no `national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths` value** (only `national_cumulative_recovered_cases` 3849 and `national_suspected_cases_in_isolation` 909). **Verified directly: the confirmed series runs to 2026-12-18** (cases **13566**, deaths **6800**, recovered 3815, suspects in isolation 1036).
2. `data/processed/DRC_numerical_data_daily_metadata.json` — re-read fresh. The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) reaches **2026-12-18** for all four live channels, matching the series' 12-18 row exactly (13566 / 6800 / 3815 / 1036). Suspected-case, suspected-death and under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04).
3. `data/processed/outdated_INSP_reports.csv` — still **5 rows**, newest `moved_at` **2026-10-05**. **No report superseded in 78 days.** No downward-revision event anywhere in the current window; correction continues to arrive only as forward additions.
4. `forecasts/future_underreporting/2026-12-15.csv` and `reasoning/2026-12-15_future-underreporting.md` — my previous round for this task, scored in §6. No `prior_forecasts/` mount this run, per the contract; the in-repo history is used instead.
5. Calibration constants inherited through the run chain (2026-09-15 → 2026-12-15 future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), calibrated on the 2026-08-25 run. Curve families and family anchor tables are inherited from the same chain (§5).

### 1a. The decisive new data-quality finding: why 12-19 is blank, and what it tells me

The metadata's `insp_fallback` block for **2026-12-19** (SitRep N°219) records:

```
"national_cumulative_confirmed_cases": "71",
"national_cumulative_confirmed_deaths": "43",
"national_cumulative_recovered_cases": "3849",
"national_suspected_cases_in_isolation": "909"
```

71 and 43 cannot be cumulatives (cum cases were already 13566). They are the sitrep's **"new cases / new deaths today"** grid cells, mis-assigned by the fallback parser to the cumulative columns; the pipeline rejected them on monotonicity and left the cells blank, keeping only the two genuinely cumulative/stock cells.

**This parser convention is verified exactly for the five preceding days.** `github_parser_conflicts` for 12-14 … 12-18 carry `github_value` = cumulative and `parser_value` = the daily cell:

| date | github (cum cases) | parser | Δ from series | github (cum deaths) | parser | Δ from series |
|---|---|---|---|---|---|---|
| 12-14 | 13346 | 68 | 13346 − 13278 = **68** ✓ | 6678 | 43 | 6678 − 6635 = **43** ✓ |
| 12-15 | 13392 | 46 | 13392 − 13346 = **46** ✓ | 6710 | 32 | **32** ✓ |
| 12-16 | 13445 | 53 | **53** ✓ | 6741 | 31 | **31** ✓ |
| 12-17 | 13493 | 48 | **48** ✓ | 6767 | 26 | **26** ✓ |
| 12-18 | 13566 | 73 | **73** ✓ | 6800 | 33 | **33** ✓ |

All ten parser values reconcile **exactly** to the day-over-day differences of the cumulative series, with no silent back-revision folded in. Reported as required: these are *recorded disagreements between the metadata and the series*, all resolved `github_retained`; **the series is used for all counts**, and the reconciliation shows the disagreement is a parsing artefact (the parser reads the daily cell), not a data conflict.

**Consequence I exploit.** Because the convention is verified on five consecutive days, I read the 12-19 fallback values as the **Saturday 12-19 daily increments: +71 cases, +43 deaths.** This is an in-repo figure traced to `DRC_numerical_data_daily_metadata.json`. It reduces the right-truncation extrapolation of the cohort week from **two days to one**. Every structural conclusion is nonetheless **also restated on the fully series-based Mon–Fri window**, which needs no metadata at all. Where the metadata-derived Saturday and the series disagree in implication, I show both. The implied (not written) cumulatives are cases 13566 + 71 = **13637**, deaths 6800 + 43 = **6843**; these are used only as ratios and never as the anchor.

**Data-quality notes re-derived this run.**
- **Upstream advanced six days (12-12 → 12-18) in seven days of wall clock** — one short of par, after last round's seven-in-seven. The anchor-to-forecast lag widened **3 → 4 days** (12-18 vs 12-22). Together with the 12-19 parse failure this is the first mild sign of a **pre-holiday pipeline slowdown**, and it is one of the two in-repo signals behind the holiday allowance of §3.4/§3.5.
- **Every prior value the mirror re-covers is unchanged**: 12-12 still reads 13210 / 6598 / 3721 / 1082 — identical to last round's anchor. **Forward-only, non-lossy accrual confirmed for a sixth consecutive round.**
- Earlier recorded conflicts stand (11-06 cases 10878 vs 10879 and recovered 2919 vs 2935; 10-30 deaths 5058 vs 5372; the 10-01/10-04/10-05/10-06 "4 / 2" artefacts; the 12-15 recovered 3782 vs parser 1135, which is the suspects cell mis-read) — all `github_retained`, all carried by the series.
- **The 2026-11-02 hole did NOT heal — 50 days on.** The series still jumps 11-01 → 11-03 with no row at all for 11-02. Row-level loss remains definitively demonstrated; this still caps how far the asymptotes can be moved.
- **2026-10-07 / 2026-10-08 still carry no cases/deaths cells after 76 / 75 days** — permanent. The 2026-10-25 `national_suspected_cases_in_isolation` cell is still blank (58 days).
- Suspected channels dark: suspected cases and under-investigation frozen at 08-04 (**140 days**); suspected deaths at 07-11 (**164 days**).
- **Holiday precedent in-repo.** The series begins 2026-05-14, so it contains **no previous Christmas/New Year**. The one national-holiday analogue is Independence Day 2026-06-30, around which the series shows **missing rows** (06-26 and 06-28 both absent; also 07-16, 07-28, 07-29) rather than depressed counts — 06-29→06-30 was +73 cases, 06-30→07-01 +54, i.e. no dip. So the in-repo holiday evidence supports **publication irregularity**, not a count collapse, and the holiday allowance below is deliberately small and explicitly flagged as a judgement call.

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator, and no epi-week completeness flag exists anywhere in `data/processed/`. See §7. Only population-level surveillance aggregates were used; no operational, clinical or laboratory-method material was read or relied on.

---

## 2. Frame

- **anchor_date = 2026-12-18** — latest date on or before the cutoff on which the DRC series reports either cumulative confirmed cases or deaths (12-19 exists as a row but both confirmed cells are empty — §1a). **anchors: cases 13566, deaths 6800** (also recovered 3815, suspects in isolation 1036). Mirror-confirmed.
- **current_week_ending = 2026-12-20** (latest Sunday ≤ forecast_date 2026-12-22, a Tuesday). **The cohort week extends TWO days past the anchor**: 12-19 (Sat) and 12-20 (Sun). Of those, 12-19 is recovered from the metadata daily cell (§1a) and only **12-20 is genuinely extrapolated**. Right-truncation is therefore **5 of 7 days in the series, 6 of 7 with the metadata Saturday, 1 of 7 extrapolated** — one day worse than last round's 6/7.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-12-14 … 2026-12-20** that will eventually be reported as confirmed. Index cohort days i = 0 (12-14, oldest) … 6 (12-20, newest).
- Horizons: 0 = reported by 12-20; **+1 = 2026-12-27, +2 = 2027-01-03, +3 = 2027-01-10, +4 = 2027-01-17** — the four Sundays after current_week_ending, equal to current_week_ending + 7k, matching the runtime contract's reference Sundays exactly.
- **Age geometry.** At 12-20 cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.
- **Day-of-week map** (used throughout): 12-14 Mon, 12-15 Tue, 12-16 Wed, 12-17 Thu, 12-18 Fri, 12-19 Sat, 12-20 Sun.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 6/7 days recovered, 1/7 extrapolated

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 11-01 | 10532 | 472 | 5126 | 239 |
| 11-08 | 10990 | 458 | 5354 | 228 |
| 11-15 | 11432 | 442 | 5593 | 239 |
| 11-22 | 11886 | 454 | 5832 | 239 |
| 11-29 | 12366 | 480 | 6082 | 250 |
| 12-06 | 12840 | 474 | 6384 | 302 |
| 12-13 | 13278 | **438** | 6635 | **251** |
| **12-20 (current)** | 13566 to 12-18 (+71 Sat) | **359 Mon–Sat + Sun** | 6800 to 12-18 (+43 Sat) | **208 Mon–Sat + Sun** |

**Daily increments inside the cohort week** (cases, series): 12-14 +68, 12-15 +46, 12-16 +53, 12-17 +48, 12-18 +73. Running 68, 114, 167, 215, **288** ✓ (= 13566 − 13278). Metadata Saturday 12-19 **+71** ⇒ Mon–Sat **359**.
Deaths (series): +43, +32, +31, +26, +33. Running 43, 75, 106, 132, **165** ✓ (= 6800 − 6635). Metadata Saturday **+43** ⇒ Mon–Sat **208**.

**Sunday extrapolation (one day).** Sunday increment as a ratio to the preceding Mon–Sat of the same week, now with w/e 12-13 realised and added:

| week | Mon–Sat cases | Sun cases | ratio | Mon–Sat deaths | Sun deaths | ratio |
|---|---|---|---|---|---|---|
| w/e 11-01 | 407 | 65 | 0.1597 | 216 | 23 | 0.1065 |
| w/e 11-08 | 388 | 70 | 0.1804 | 197 | 31 | 0.1574 |
| w/e 11-15 | 386 | 56 | 0.1451 | 214 | 25 | 0.1168 |
| w/e 11-22 | 389 | 65 | 0.1671 | 217 | 22 | 0.1014 |
| w/e 11-29 | 432 | 48 | 0.1111 | 224 | 26 | 0.1161 |
| w/e 12-06 | 392 | 82 | 0.2092 | 250 | 52 | 0.2080 |
| **w/e 12-13** | **370** | **68** | **0.1838** | **214** | **37** | **0.1729** |

Seven-week mean, cases: (0.1597+0.1804+0.1451+0.1671+0.1111+0.2092+0.1838)/7 = 1.1564/7 = **0.16520** ⇒ Sun 12-20 ≈ 359 × 0.1652 = 59.31 ⇒ **≈ 59 cases**; **estimated week total 359 + 59 = 418**.
Seven-week mean, deaths: (0.1065+0.1574+0.1168+0.1014+0.1161+0.2080+0.1729)/7 = 0.9791/7 = **0.13987** ⇒ Sun 12-20 ≈ 208 × 0.13987 = 29.09 ⇒ **≈ 29 deaths**; **estimated week total 208 + 29 = 237**.
*Judgement call:* the **unshaded** mean is retained (the correction adopted last round). It still under-called 12-13 (predicted 60/29, realised 68/37), the **third consecutive low Sunday call**; I do not add a further upward nudge because the latest two Sundays are already in the seven-week mean and I do not want to chase a two-point run, but §7(ix) flags the residual low bias. Only **14.1%** of the case week and **12.2%** of the death week are now extrapolated (against 2 unobserved days / ~28% had the metadata Saturday not been recoverable).

**Matched Mon–Fri windows (series only, estimate- and metadata-free):**

| 5-day window | cases | deaths |
|---|---|---|
| 11-30 … 12-04 | 12668 − 12366 = 302 | 6289 − 6082 = 207 |
| 12-07 … 12-11 | 13158 − 12840 = 318 | 6575 − 6384 = 191 |
| 12-14 … 12-18 | 13566 − 13278 = **288** | 6800 − 6635 = **165** |

Ratios: cases 318/302 = 1.0530, then **288/318 = 0.9057** (−9.4%); deaths 191/207 = 0.9227, then **165/191 = 0.8639** (−13.6%).

**Matched Mon–Sat windows (metadata Saturday):** 12-07…12-12 = 370 / 214; 12-14…12-19 = **359 / 208**. Ratios **0.9703** (−3.0%) and **0.9720** (−2.8%).

**Matched trailing-7-day windows.** Series only, ending 12-18: cases 13566 − 13158 = **408** against 13158 − 12668 = **490** ⇒ **0.8327**; deaths 6800 − 6575 = **225** against 6575 − 6289 = **286** ⇒ **0.7867**. That window is badly placed — its comparison period contains the two largest days of the previous fortnight (12-05 +90, 12-09 +81). Ending 12-19 with the metadata Saturday: cases 12-13…12-19 = 68+68+46+53+48+73+71 = **427** against 12-06…12-12 = 82+48+68+81+68+53+52 = **452** ⇒ **0.9447**; deaths 37+43+32+31+26+33+43 = **245** against 52+32+29+50+50+30+23 = **266** ⇒ **0.9211**.

**Matched 14-day windows** (noise-robust, metadata Saturday): cases 13637 − 12758 = **879** against 12758 − 11821 = **937** ⇒ **0.9381** ⇒ per week √0.9381 = **0.9686**; deaths 6843 − 6332 = **511** against 6332 − 5810 = **522** ⇒ **0.9789** ⇒ per week **0.9894**.

**The central fact of the round: the case channels now agree in sign — all down.** Cases: Mon–Sat −3.0%, Mon–Fri −9.4%, trailing-7 −5.5%, full-week 418/438 = 0.9543 (−4.6%), 14-day per-week −3.1%. Deaths: Mon–Sat −2.8%, Mon–Fri −13.6%, trailing-7 −7.9%, full-week 237/251 = 0.9442 (−5.6%), 14-day per-week −1.1%. Last round the case channels disagreed in sign; this round the only question is magnitude, and the spread (−3% to −9%) is the Mon–Fri weakness (12-15/16/17 posted 46/53/48 against 68/81/68 a week earlier) against a firm Thu–Sat.

**Dumps.** Largest single-day case step in the cohort week is **+73 (12-18, Friday)** against 359/6 = 59.833/day — factor **1.220**; the metadata Saturday **+71** is factor **1.187**. Largest death step **+43 (12-14 and 12-19)** against 208/6 = 34.667/day — factor **1.240**. Neither is a reconciliation batch. **The last day of the observed/recovered window is firm** — the opposite of last round, where 12-12 closed at 0.843× — which means the week has done more of its own catch-up and loads *less* onto week +1 (§4). Days since the measured 08-09 reconciliation batch (+172 cases / +95 deaths) to the cutoff: 22 (Aug) + 30 (Sep) + 31 (Oct) + 30 (Nov) + 22 (Dec) = **135 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore keeps (and slightly enlarges again) the right-tail allowances in the +2/+3 rows (§5).

### 3.2 Backlog depth — the suspect queue has stopped shrinking

7-day / matched-window means of `national_suspected_cases_in_isolation`:

- **w/e 12-13, now fully observed**: 1013 + 1073 + 1082 + 1053 + 1083 + 1082 + 1102 = 7488 ⇒ /7 = **1069.71** (last round's estimate was ≈1055 — a 1.4% under-call).
- **current week Mon–Fri (12-14…12-18)**: 1104 + 1135 + 1135 + 1143 + 1036 = **5553** ⇒ /5 = **1110.6**. Matched prior-week Mon–Fri (12-07…12-11) = 5304 ⇒ /5 = **1060.8**. Change **+4.7%**.
- **Mon–Sat** (12-19 stock 909 is in the series): (5553 + 909)/6 = 6462/6 = **1077.0**; prior Mon–Sat 6386/6 = 1064.33. Change **+1.2%**.
- **Full-week estimate**: Sunday stock extrapolated at ≈950 (the two preceding Sundays read 1102 and 970; Saturday just printed 909) ⇒ (6462 + 950)/7 = 7412/7 = **1058.9**.

**Sequence of weekly means 1014.86 → 1323.29 → 1950.71 → 1180.00 → 1116.43 → 1069.71 → ≈1059:** the two consecutive ≈5–6% declines have flattened to −1.0%. **The queue has stopped shrinking.**

**Clearance rate** (confirmations/day ÷ stock):
- Mon–Fri: (288/5 = 57.6)/1110.6 = **0.051864**, against (318/5 = 63.6)/1060.8 = 0.059955 ⇒ **−13.5%**.
- Mon–Sat: (359/6 = 59.833)/1077.0 = **0.055555**, against (370/6 = 61.667)/1064.33 = 0.057939 ⇒ **−4.1%**.

**Implied case residence time** R = stock ÷ confirmations/day:
- Mon–Fri: 1110.6/57.6 = **19.281 d**, against 16.679 ⇒ **+15.6%**.
- Mon–Sat: 1077.0/59.833 = **18.000 d**, against 17.259 ⇒ **+4.3%**.
- Full-week (estimated): 1058.9/(418/7 = 59.714) = **17.733 d**; the realised w/e 12-13 figure, recomputed on the now-complete week, is 1069.71/(438/7 = 62.571) = **17.096 d** ⇒ **+3.7%**.
**R sequence across seven weeks: 15.51 → 20.96 → 30.08 → 17.21 → 16.49 → 17.10 → ≈17.73.** Up this week on every window. *(Upper bound on true residence — discharges include discards — used only as a ratio.)*

**Death-side residence proxy** R_d = stock ÷ deaths/day:
- Mon–Fri: 1110.6/(165/5 = 33.0) = **33.655 d**, against 27.770 ⇒ **+21.2%**.
- Mon–Sat: 1077.0/(208/6 = 34.667) = **31.067 d**, against 29.84 ⇒ **+4.1%**.
- Full-week: 1058.9/(237/7 = 33.857) = **31.275 d**, against 1069.71/(251/7 = 35.857) = 29.833 ⇒ **+4.8%**.

**Interpretation.** A queue that stopped shrinking (−1.0% full week, **+4.7% Mon–Fri**) while confirmations fell 3–9% means the clearance *rate* dropped (−4.1% Mon–Sat, −13.5% Mon–Fri) and R rose on every window. Last round's "shrinking queue at flat clearance ⇒ shorter wait" has reversed into "flat queue at falling clearance ⇒ **longer wait**". That is the main mechanical reason m and m_d both move **up** this round.

**Corroborating outflow channels.** Recovered throughput: matched Mon–Fri 3815 − 3729 = **86** against 3715 − 3612 = **103** ⇒ **−16.5%**; matched Mon–Sat 3849 − 3729 = **120** against 3721 − 3612 = **109** ⇒ **+10.1%** (12-19 alone added +34). Mixed — the Saturday pulse offsets a weak Mon–Fri. Pending-outcome share (cases − deaths − recovered)/cases: 12-05 22.18% → 12-12 (2891/13210) **21.886%** → 12-18 (13566 − 6800 − 3815 = 2951)/13566 = **21.753%** → 12-19 (13637 − 6843 − 3849 = 2945)/13637 = **21.595%**. On the matched Mon–Sat window the share fell **0.29 points**, against 0.30 last week — outcome resolution is **steady**, no longer decelerating.

**CFR checks — the direct case-vs-death delay signal, and it has settled.** Crude cumulative: 0.49720 (12-06) → 0.49947 (12-12) → 6800/13566 = **0.50125 (12-18)** → 6843/13637 = **0.50180 (12-19)**.
**Incremental CFR ÷ cumulative CFR, matched Mon–Sat windows:**
- w/e 11-22: (217/389 = 0.55784)/(5810/11821 = 0.49150) = **1.1350**
- w/e 11-29: (224/432 = 0.51852)/(6056/12318 = 0.49163) = **1.0547**
- w/e 12-06: (250/392 = 0.63776)/(6332/12758 = 0.49632) = **1.2850**
- w/e 12-13: (214/370 = 0.57838)/(6598/13210 = 0.49947) = **1.1580**
- **current (metadata Sat): (208/359 = 0.57939)/0.50180 = 1.1546**

Series-only Mon–Fri cross-check: 12-06 (207/302)/(6289/12668) = **1.3807** → 12-13 (191/318)/(6575/13158) = **1.2020** → current (165/288)/(6800/13566) = **1.1430**. 14-day Mon–Sat basis: (511/879 = 0.58134)/0.50180 = **1.1585**, down from 1.2165 last round.
**Sequence 1.135 → 1.055 → 1.285 → 1.158 → 1.155.** The spike has fully unwound to a stable, mildly elevated plateau just above the 1.055–1.135 pre-surge band, and the 14-day ratio is converging onto it from above. Reading: deaths are still booked a little faster than cases, but the excess attribution catch-up is **no longer accelerating or decelerating** — it is settling.

### 3.3 Growth factor for the cohort weights

Channels for the weekly incidence ratio r: Mon–Sat matched **0.9703**; Mon–Fri matched **0.9057**; trailing-7 matched (to 12-19) **0.9447**; booked full-week (one estimated day) **0.9543**; 14-day per-week **0.9686**; deaths Mon–Sat 0.9720, Mon–Fri 0.8639; recovered throughput mixed (−16.5% / +10.1%).

The four direct case channels average (0.9703 + 0.9057 + 0.9447 + 0.9543)/4 = 3.7750/4 = **0.9438**. §3.4 concludes the case delay curve is *lengthening*, and bookings **under**-state incidence when the curve is lengthening — so the booked ratios should be nudged **up** a touch. The two most robust channels (Mon–Sat 0.9703, 14-day per-week 0.9686) agree at ≈0.97. I resolve at **r = 0.96/week** (prior 0.97), 90% range 0.85–1.08.

Daily growth g = 0.96^(1/7): ln 0.96 = −0.0408220, /7 = −0.00583171, exp = **0.9941853**. Weights w_i = g^i:
w0 1.000000, w1 0.994185, w2 0.988404, w3 0.982656, w4 0.976942, w5 0.971261, w6 0.965613.
**Σw = 6.879061** (running: 1.994185, 2.982589, 3.965245, 4.942187, 5.913448, 6.879061).
*Judgement call:* r remains the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it. It is also the quantity most exposed to the "genuine epidemic turn vs reporting slowdown" ambiguity, which this file cannot resolve (§7).

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677):
  - Mon–Fri R = 19.281 ⇒ m = 0.4677 × 19 = 8.8863, + 0.4677 × 0.281 = 0.131424 ⇒ **9.018 d**
  - Mon–Sat R = 18.000 ⇒ m = 0.4677 × 18 = **8.419 d**
  - Full-week R = 17.733 ⇒ 0.4677 × 17 = 7.9509, + 0.4677 × 0.733 = 0.342824 ⇒ **8.294 d**
- *Deficit route* (at last week's adopted curve: m = 8.65, E[d] = 10.73, E/m = 1.2405), with last round's adopted **r = 0.97**:
  - **Mon–Sat**: expected 370 × 0.97 = 358.90 against **359** observed ⇒ **surplus 0.10** at I ≈ 359/6 = 59.833/day ⇒ ΔE ≈ −0.0017 d ⇒ E ≈ 10.7283 ⇒ m ≈ 10.7283/1.2405 = **8.648 d**
  - **Mon–Fri**: expected 318 × 0.97 = 308.46 against **288** ⇒ **deficit 20.46** at I = 288/5 = 57.6/day ⇒ ΔE = +0.3552 d ⇒ E = 11.0852 ⇒ m = **8.936 d**
  - **Full-week**: expected 438 × 0.97 = 424.86 against **418** ⇒ deficit 6.86 at I = 418/7 = 59.714/day ⇒ ΔE = +0.1149 ⇒ E = 10.8449 ⇒ m = **8.742 d**

**The routes span 8.294–9.018 — an 8.7% divergence** (last round 19.3%, so the identification has tightened sharply). Midpoints: Mon–Sat pair (8.419 + 8.648)/2 = **8.533**; Mon–Fri pair (9.018 + 8.936)/2 = **8.977**; full-week pair (8.294 + 8.742)/2 = **8.518**. Mean of all six = 52.056/6 = **8.676**.

**Holiday allowance (explicit, and the only reason m moves materially).** The backfill windows +1 (12-21…12-27) and +2 (12-28…01-03) contain Christmas Day and New Year's Day. In-repo evidence that a holiday perturbs this pipeline: (i) around Independence Day 2026-06-30 the series lost **rows** (06-26, 06-28), not counts; (ii) this round upstream advanced only **6 days in 7** and the anchor lag widened 3 → 4 days, and 12-19 failed to parse — a pre-holiday wobble already visible. Sizing it by hand: if ≈2 of the 14 working days in weeks +1/+2 are lost and the ≈0.65 share of the cohort arriving in those two weeks is each delayed ≈2 days when it falls in the pause, ΔE ≈ (2/14) × 0.65 × 2 = **0.186 d** ⇒ Δm ≈ 0.186/1.2405 = **0.15 d**. I adopt **+0.17 d**.

**Adopted median m = 8.85 days** = route mean **8.676** + holiday allowance **0.174** (prior 8.65, **+2.3%**).
*Why the route centre barely moved (8.65 → 8.676) despite R rising 4–16%:* the deficit route reads almost no deficit on the cleanest matched window (Mon–Sat surplus of 0.10 cases), because the metadata Saturday (+71) more than offsets the weak Mon–Fri. The residence and deficit routes therefore pull in opposite directions and nearly cancel.
*Why the holiday allowance is applied on top rather than absorbed:* it is a forward-looking, cohort-specific perturbation of the *backfill window*, not a re-estimate of the current pipeline, so it belongs outside the route average. It is the single largest discretionary input in the cases block and is flagged again in §7(x). **All six routes consequently sit at or below the adopted median (p19–p54 of the §5 ladder).**
*The pass-through heuristic stays retired for cases* (routes within ~9%), so the route mean plus an explicit allowance is the right estimator.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time from its **tabulated** median (8.66) to the new target: F_new(d) = F_old(d × 8.66/8.85) = F_old(0.978531 d). The asymptote is **held at 0.966** (see below), so no multiplicative correction is applied.
Worked example, d = 4: 4 × 0.978531 = 3.914124 ⇒ F_old = .150 + 0.914124 × (.207 − .150) = .150 + 0.052105 = **.202105 ⇒ .2021**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .0220 | .0562 | .0982 | .1468 | .2021 | .2615 | .3246 |

continuing .3882 .4502 .5086 .5632 .6124 .6574 .6978 (d = 7…13); .7328 .7633 .7907 .8146 .8347 .8515 .8660 (14…20); .8786 .8898 .8996 .9079 .9148 .9202 .9251 (21…27); .9300 .9341 .9371 .9397 .9416 .9439 .9465 (28…34); asymptote **0.966**.
Median check: F(8) = .4502, F(9) = .5086 ⇒ 8 + (0.500 − 0.4502)/0.0584 = 8 + 0.853 = **8.853 d** ✓ (0.003 d above the 8.85 target). E[d] = 8.85 × 1.2405 = **10.98 d**; E/m = **1.2405**, preserved by the pure time rescale (this is the ratio next round's deficit route should use).
*Asymptote held at 0.966* because the structural negatives are unchanged or worse: the **11-02 row still has not healed at 50 days**, 10-07/10-08 are permanently blank (76/75 days), 10-25 suspects blank (58 days), the suspect channels are dark (140 / 164 days), and 135 dumpless days of material are ageing somewhere. The new 12-19 blank is **not** counted against the asymptote — §1a shows the sitrep published the figures and the mirror simply has not reached 12-19 yet, so it should heal. The positive accrual evidence (values re-covered unchanged for a sixth round, ten daily cells reconciling exactly, no supersession in 78 days) is expressed through the **residual ratio** instead (§4), which is the parameter it actually bears on.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653):
  - Mon–Fri R_d = 33.655 ⇒ m_d = 0.3653 × 33 = 12.0549, + 0.3653 × 0.655 = 0.239272 ⇒ **12.294 d**
  - Mon–Sat R_d = 31.067 ⇒ 0.3653 × 31 = 11.3243, + 0.3653 × 0.067 = 0.024475 ⇒ **11.349 d**
  - Full-week R_d = 31.275 ⇒ 11.3243 + 0.3653 × 0.275 = 0.100458 ⇒ **11.425 d**
- *Deficit route* (at the prior curve: m_d = 11.25, tabulated 11.26, E_d = 13.64, E_d/m_d = 1.2124), with **r_d = 1.00** (inherited convention):
  - **Mon–Sat**: expected 214 against **208** observed ⇒ **deficit 6** at I_d ≈ 208/6 = 34.667/day ⇒ ΔE_d ≈ +0.1731 d ⇒ E_d ≈ 13.8131 ⇒ m_d = 13.8131/1.2124 = **11.393 d**
  - **Mon–Fri**: expected 191 against **165** ⇒ deficit 26 at I_d = 33.0/day ⇒ ΔE_d = +0.7879 ⇒ E_d = 14.4279 ⇒ m_d = **11.899 d**
  - **Full-week**: expected 251 against **237** ⇒ deficit 14 at I_d = 237/7 = 33.857/day ⇒ ΔE_d = +0.4135 ⇒ E_d = 14.0535 ⇒ m_d = **11.592 d**

**The routes span 11.349–12.294 — an 8.3% divergence**, far tighter than last round's 23.0%. Midpoints: Mon–Sat pair (11.349 + 11.393)/2 = **11.371**; Mon–Fri pair (12.294 + 11.899)/2 = **12.097**; full-week pair (11.425 + 11.592)/2 = **11.508**. Mean of all six = 69.952/6 = **11.659**.

**Adopted median m_d = 11.70 days** (prior 11.25, **+4.0%**).
*How this was set.* 11.25 + **0.70 × (11.659 − 11.25 = 0.409)** = 11.25 + 0.286 = **11.536**, keeping the partial-pass-through heuristic for deaths only; plus a **holiday allowance of 0.14 d** (same arithmetic as §3.4 with the death-side share arriving in +1/+2 ≈ 0.59: ΔE_d ≈ (2/14) × 0.59 × 2 = 0.169 ⇒ Δm_d = 0.169/1.2124 = 0.139) ⇒ **11.676 ⇒ 11.70**.
*Why move up:* R_d rose on every window (+4.1% Mon–Sat, +4.8% full-week, +21.2% Mon–Fri); the queue stopped shrinking; death bookings fell on every matched window; and the deficit route reads a 6–26 death shortfall.
*Why only 70% pass-through:* the deficit route still cannot distinguish a genuine curve shift from the aftermath of the attribution oscillation of the last month, and the Mon–Fri route (12.29/11.90) rests on the week's weakest five days.
*Caveat on R_d:* it **borrows the case-side suspect stock in its numerator**, so it rises mechanically whenever death bookings fall, independent of attribution timing. That is why the residence routes (11.35–12.29) and deficit routes (11.39–11.90) are now interleaved rather than cleanly separated, and the adopted value sits just above their common centre.

⇒ **case–death curve gap 11.70 − 8.85 = 2.85 d** (prior runs 3.95, 2.80, 3.20, 3.60, 2.85, 2.60, 3.15, 2.20, 2.60). Back to the chain's typical value, consistent with a CFR ratio that has settled rather than spiked.

**Curve.** F_d(d) = prior F_d rescaled in time from its **tabulated** median (11.26): F_d_new(d) = F_d_old(d × 11.26/11.70) = F_d_old(0.962393 d); asymptote **held at 0.940** (same reasoning as cases, plus: the suspected-deaths channel has been dark 164 days and 2945 confirmed cases still carry no recorded outcome).
Worked example, d = 6: 6 × 0.962393 = 5.774358 ⇒ F_d_old = .195 + 0.774358 × (.243 − .195) = .195 + 0.037169 = **.232169 ⇒ .2322**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F_d | .0210 | .0451 | .0747 | .1072 | .1450 | .1867 | .2322 |

continuing .2798 .3287 .3764 .4229 .4686 .5132 .5555 (d = 7…13); .5940 .6288 .6607 .6905 .7177 .7426 .7640 (14…20); .7828 .7998 .8148 .8271 .8376 .8472 .8568 (21…27); .8655 .8724 .8791 .8833 .8880 .8928 .8969 (28…34); asymptote **0.940**.
Median check: F_d(11) = .4686, F_d(12) = .5132 ⇒ 11 + (0.500 − 0.4686)/0.0446 = 11 + 0.704 = **11.704 d** ✓ (0.004 d above target — the rescale-from-tabulated-median trick again removes slippage). E_d = 11.70 × 1.2113 = **14.17 d**; E_d/m_d = **1.2113** (the ratio next round's deficit route should use). *(This is a time stretch, so no extension past d = 34 was needed.)*

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights (Σw = **6.879061**).

**Publication branch for horizon 0.** 2026-12-20 is outside the series. Sitreps are numbered daily and unbroken through **N°219 (12-19)**, and every Sunday in the series since 10-25 carries a report (10-25, 11-01, 11-08, 11-15, 11-22, 11-29, 12-06, 12-13 all present; the only recent missing row is 11-02, a Monday). I put **p(Branch A: a 12-20 report exists) = 0.96**, p(Branch B) = 0.04 (0.95/0.05 last round; nudged by the unbroken sitrep numbering). Branch A uses ages 6…0; Branch B shifts the effective ages down one (5,4,3,2,1,0,−1 with F(−1) ≡ 0). **Only horizon 0 is affected**: by 12-27 and later the cumulative series has absorbed 12-20 regardless.

### Cases

**Horizon 0, Branch A** (ages 6,5,4,3,2,1,0 against w0…w6):
.3246×1.000000 = 0.324600; .2615×0.994185 = 0.259979; .2021×0.988404 = 0.199757; .1468×0.982656 = 0.144254; .0982×0.976942 = 0.095936; .0562×0.971261 = 0.054585; .0220×0.965613 = 0.021243.
Running sum: 0.584579, 0.784336, 0.928590, 1.024526, 1.079111, **1.100354**. /6.879061 = 0.159957 ⇒ **h0_A = 0.840043**.
**Branch B** (ages 5,4,3,2,1,0,−1): 0.261500 + 0.200925 + 0.145098 + 0.096497 + 0.054904 + 0.021368 + 0 = **0.780292**; /6.879061 = 0.113430 ⇒ **h0_B = 0.886570**.
**Blend:** 0.96 × 0.840043 + 0.04 × 0.886570 = 0.806441 + 0.035463 = **h0 = 0.841904**.

**+1** (ages 13…7): 0.697800 + 0.653577 + 0.605298 + 0.553432 + 0.496873 + 0.437262 + 0.374851 = **3.819093**; /6.879061 = 0.555177 ⇒ still **0.444823**.
**+2** (ages 20…14): 0.866000 + 0.846549 + 0.825021 + 0.800471 + 0.772468 + 0.741366 + 0.707601 = **5.559476**; /6.879061 = 0.808174 ⇒ still **0.191826**.
**+3** (ages 27…21): 0.925100 + 0.914849 + 0.904192 + 0.892153 + 0.878857 + 0.864228 + 0.848387 = **6.227766**; /6.879061 = 0.905322 ⇒ still **0.094678**.
**+4** (ages 34…28): 0.946500 + 0.938411 + 0.930681 + 0.923402 + 0.915492 + 0.907257 + 0.898020 = **6.459763**; /6.879061 = 0.939047 ⇒ still **0.060953**.
Increments: +1 = 0.841904 − 0.444823 = 0.397081; +2 = 0.252997; +3 = 0.097148; +4 = 0.033725. Σ = **0.780951**; + residual 0.060953 = 0.841904 ✓.

**Two adopted adjustments.**
1. **Residual 0.055** (curve implies 0.060953; ratio **held at 0.90** ⇒ 0.060953 × 0.90 = 0.054858 ⇒ **0.055**). *Below the curve:* the series demonstrably self-heals for values and never revises down — 12-12 re-covered unchanged, `outdated_INSP_reports.csv` shows 5 supersessions and **none in 78 days**, and this round all ten daily "new today" cells for 12-14…12-18 reconcile exactly to the cumulative differences (§1a). *Held at 0.90, not tightened:* that evidence bears on the absence of *silent downward revision*, not on eventual *completeness*; and the **11-02 row still has not healed at 50 days**, 10-07/10-08 are permanent, upstream slipped to six days in seven, and 135 dumpless days of material are ageing.
   Rescale Σlate to 0.842 − 0.055 = 0.787: factor 0.787/0.780951 = 1.0077457 ⇒ +1 = 0.400157, +2 = 0.254957, +3 = 0.097900, +4 = 0.033986 (Σ = 0.787000 ✓).
2. **Shave +1 by 3.0%** (0.012005), loading it onto +2/+3/+4 on a **holiday-adjusted split 0.45 / 0.36 / 0.19** (previous rounds used 0.546 / 0.280 / 0.174). *For a larger shave than last round's 2.0%:* (i) the curve-based +1 has over-predicted in every prior run of the chain; (ii) the cohort week **ends firm** — 12-18 at factor 1.220 and 12-19 at 1.187 against the Mon–Sat daily mean, where last round the final observed day was soft at 0.843 — so the week has already done more of its own catch-up and owes less to week +1; (iii) week +1 is Christmas week. *For the changed split:* week +2 is New Year week and is itself holiday-impaired, so the displaced mass is tilted toward +3 (01-04…01-10), the post-holiday catch-up week.
   ⇒ +2 += 0.012005 × 0.45 = 0.005402; +3 += 0.012005 × 0.36 = 0.004322; +4 += 0.012005 × 0.19 = 0.002281.
   ⇒ +1 = 0.388152, +2 = 0.260359, +3 = 0.102222, +4 = 0.036267 (Σ = 0.787000). Rounding to 3 dp with the identity closed:

| cases | +1 (12-27) | +2 (01-03) | +3 (01-10) | +4 (01-17) |
|---|---|---|---|---|
| `late_report_fraction` | **0.388** | **0.260** | **0.102** | **0.037** |
| `still_unreported_fraction` | **0.454** | **0.194** | **0.092** | **0.055** |

Coherence: 0.388 + 0.260 + 0.102 + 0.037 = 0.787; + 0.055 = **0.842** ✓; cumulative 0.842 − 0.388 = 0.454 → 0.194 → 0.092 → 0.055 ✓ (non-increasing ✓).

### Deaths

**Horizon 0, Branch A**: .2322×1.000000 = 0.232200; .1867×0.994185 = 0.185614; .1450×0.988404 = 0.143319; .1072×0.982656 = 0.105341; .0747×0.976942 = 0.072978; .0451×0.971261 = 0.043804; .0210×0.965613 = 0.020278. Sum = **0.803534**; /6.879061 = 0.116809 ⇒ **h0_A = 0.883191**.
**Branch B**: 0.186700 + 0.144157 + 0.105957 + 0.073404 + 0.044060 + 0.020396 + 0 = **0.574674**; /6.879061 = 0.083539 ⇒ **h0_B = 0.916461**.
**Blend:** 0.96 × 0.883191 + 0.04 × 0.916461 = 0.847863 + 0.036658 = **h0 = 0.884521**.

**+1** (ages 13…7): 0.555500 + 0.510216 + 0.463166 + 0.415565 + 0.367721 + 0.319253 + 0.270178 = **2.901599**; /6.879061 = 0.421802 ⇒ still **0.578198**.
**+2** (ages 20…14): 0.764000 + 0.738282 + 0.709378 + 0.678524 + 0.645466 + 0.610729 + 0.573574 = **4.719953**; /6.879061 = 0.686133 ⇒ still **0.313867**.
**+3** (ages 27…21): 0.856800 + 0.842273 + 0.827888 + 0.812755 + 0.796012 + 0.776814 + 0.755882 = **5.668424**; /6.879061 = 0.824011 ⇒ still **0.175989**.
**+4** (ages 34…28): 0.896900 + 0.887608 + 0.877703 + 0.867980 + 0.858830 + 0.847328 + 0.835738 = **6.072087**; /6.879061 = 0.882690 ⇒ still **0.117310**.
Increments: +1 = 0.306323, +2 = 0.264331, +3 = 0.137878, +4 = 0.058679; Σ = 0.767211; + 0.117310 = 0.884521 ✓.

**Residual 0.102.** The curve implies 0.117310, which is 1.9246× the cases curve residual (0.060953). The chain's adopted multiple went 1.90× → 1.70× → 1.78×; I adopt **1.85×** ⇒ 1.85 × 0.055 = 0.10175 ⇒ **0.102**.
*Why raise from 1.78×:* the deaths-specific acceleration has stopped moving (Mon–Sat CFR ratio 1.158 → 1.155; 14-day 1.2165 → 1.1585, converging downward), so less of the deep unobserved death queue should be expected to clear *faster* than the curve implies; and R_d rose on every window while death bookings fell, i.e. the queue is working off more slowly. *Why not back to 1.90×:* the ratio is still above the 1.055–1.135 pre-surge band, so some genuine excess catch-up remains.
Rescale Σlate to 0.885 − 0.102 = 0.783 (factor 0.783/0.767211 = 1.020579): +1 = 0.312627, +2 = 0.269771, +3 = 0.140715, +4 = 0.059886. Shave +1 by the **same relative 3.0%** (0.009379), loading 0.45/0.36/0.19 ⇒ +0.004221 / +0.003376 / +0.001782 ⇒ +1 = 0.303248, +2 = 0.273992, +3 = 0.144091, +4 = 0.061668 (Σ = 0.783000). Rounding with the identity closed:

| deaths | +1 (12-27) | +2 (01-03) | +3 (01-10) | +4 (01-17) |
|---|---|---|---|---|
| `late_report_fraction` | **0.303** | **0.274** | **0.144** | **0.062** |
| `still_unreported_fraction` | **0.582** | **0.308** | **0.164** | **0.102** |

Coherence: 0.303 + 0.274 + 0.144 + 0.062 = 0.783; + 0.102 = **0.885** ✓; cumulative 0.885 − 0.303 = 0.582 → 0.308 → 0.164 → 0.102 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Publication branch** (one unobserved day, 0.96/0.04), contributing a small bounded extra spread to horizon 0 only — the gap between h0_A 0.8400 and h0_B 0.8866 (cases) is 0.047, entered at 4% weight.
- **Third driver: an unmodelled batch release.** 135 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.086 at p95, +0.055 p90, +0.035 p85, +0.021 p80, +0.012 p75, +0.005 p70, +0.002 p65, +0.001 p60, 0 below — marginally larger than last run's, since the gap grew 128 → 135 days) and smaller ones to cases `late_+3` (+0.018 p95, +0.011 p90, +0.006 p85, +0.003 p80, +0.001 p75) and deaths `late_+3` (+0.026 p95, +0.016 p90, +0.009 p85, +0.004 p80).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases and deaths `late_+1` (both *decreasing* in m), cases `late_+2` (flattens and dips at the very top: p90 path 0.279, p95 path 0.278), deaths `late_+2` (peaks at the median path) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. Where the sorted median then differs from the median-path value I shift the whole sorted set so the reported median matches the median scenario and the §4 identity is preserved for the medians: **deaths `late_+2` shifted +0.007** (sorted median 0.267 → 0.274). Cases `late_+1`/`+2`/`+3`/`+4` and deaths `late_+1`/`+3`/`+4` sort to medians of exactly 0.388 / 0.260 / 0.102 / 0.037 / 0.303 / 0.144 / 0.062, so no shift was needed.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ~±0.032 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 8.85, spread **0.76×–1.40×** (last round 0.74×–1.42×, i.e. a **modest narrowing**): p05 6.73, p10 7.19, p15 7.49, p20 7.75, p25 7.95, p30 8.15, p35 8.32, p40 8.50, p45 8.66, **p50 8.85**, p55 9.05, p60 9.26, p65 9.49, p70 9.76, p75 10.08, p80 10.44, p85 10.88, p90 11.50, p95 12.39 days. The shape is last round's relative ladder compressed by 0.9227 below the median and 0.9506 above. *Why narrow only slightly when the route span collapsed 19.3% → 8.7%:* the holiday is an unquantified new risk and only 5 of 7 cohort days are in the series. *(Route placement: residence full-week 8.29 ≈ p19; residence Mon–Sat 8.42 ≈ p25; deficit Mon–Sat 8.65 ≈ p45; deficit full-week 8.74 ≈ p47; deficit Mon–Fri 8.94 ≈ p52; residence Mon–Fri 9.02 ≈ p54. All six inside p19–p54, all at or below the median because the holiday allowance sits on top of the route centre 8.676 ≈ p46.)*
**For m_d (deaths)**, median 11.70, spread **0.74×–1.44×** (last round 0.72×–1.46×): p05 8.66, p10 9.28, p15 9.69, p20 10.02, p25 10.32, p30 10.59, p35 10.84, p40 11.08, p45 11.38, **p50 11.70**, p55 11.98, p60 12.29, p65 12.64, p70 13.02, p75 13.46, p80 13.99, p85 14.65, p90 15.56, p95 16.85 days (compression 0.9316 / 0.9557). *(Routes: 11.35 ≈ p44, 11.39 ≈ p45, 11.42 ≈ p46, 11.59 ≈ p48, 11.90 ≈ p54, 12.29 ≈ p60 — all inside p44–p60, a far tighter cluster than last round's p31–p69.)*

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at five anchor scales per metric in an earlier run; because the family is the *same* one-parameter time-stretch family (this round's curves are further stretches of the same base), I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the family's interpolated value at the same m). Δ absorbs what changed — new weights, new branch blend — none of which is strongly m-dependent, so a constant shift is the right first-order correction. **Both ladders lie entirely inside the existing anchor range, so no slope extrapolation was needed.**

*Cases.* Family anchors: m = 4.90 (0.717305, 0.186922, 0.072678, 0.047355, 0.040678), 6.70 (0.798406, 0.313322, 0.115478, 0.064556, 0.049278), 8.00 (0.834406, 0.398722, 0.161078, 0.087756, 0.060978), 9.80 (0.867706, 0.499522, 0.234279, 0.120556, 0.082978), 11.80 (0.893706, 0.591522, 0.320279, 0.156556, 0.110978). Segment slopes per day: [4.90,6.70] (0.045056, 0.070222, 0.023778, 0.009556, 0.004778); [6.70,8.00] (0.027692, 0.065692, 0.035077, 0.017846, 0.009000); [8.00,9.80] (0.018500, 0.056000, 0.040667, 0.018222, 0.012222); [9.80,11.80] (0.013000, 0.046000, 0.043000, 0.018000, 0.014000); [11.80,15.30] (0.009000, 0.037000, 0.041500, 0.021500, 0.016500).
Family value at m = 8.85 = 8.00-anchor + 0.85 × the [8.00,9.80] slopes = (0.850131, 0.446322, 0.195645, 0.103245, 0.071367). My exact values at 8.85 (§4): (0.841904, 0.444823, 0.191826, 0.094678, 0.060953) ⇒ **Δ = (−0.008227, −0.001499, −0.003819, −0.008567, −0.010414)**, all negative as expected.
*Deaths.* Family anchors: 6.45 (0.788000, 0.299403, 0.124006, 0.082604, 0.070101), 9.50 (0.863201, 0.480503, 0.225705, 0.129205, 0.093000), 11.80 (0.892101, 0.582602, 0.318204, 0.179306, 0.121601), 14.80 (0.914400, 0.676901, 0.430305, 0.261206, 0.169901), 17.80 (0.927900, 0.742901, 0.526305, 0.348206, 0.226901). Slopes: [6.45,9.50] (0.024656, 0.059377, 0.033344, 0.015279, 0.007508); [9.50,11.80] (0.012565, 0.044391, 0.040217, 0.021783, 0.012435); [11.80,14.80] (0.007433, 0.031433, 0.037367, 0.027300, 0.016100); [14.80,17.80] (0.004500, 0.022000, 0.032000, 0.029000, 0.019000).
Family at m_d = 11.70 = 9.50-anchor + 2.20 × the [9.50,11.80] slopes = (0.890844, 0.578163, 0.314182, 0.177128, 0.120357); my exact values (0.884521, 0.578198, 0.313867, 0.175989, 0.117310) ⇒ **Δ = (−0.006323, +0.000035, −0.000315, −0.001139, −0.003047)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved — they move the exact curve values onto my adopted §4 values): cases h0 **+0.000096**, still_+1 **+0.009177**, +2 **+0.002174**, +3 **−0.002678**, +4 **−0.005953**; deaths h0 **+0.000479**, still_+1 **+0.003802**, +2 **−0.005867**, +3 **−0.011989**, +4 **−0.015310**.
**Combined per-quantity offset applied to every family value** (Δ + §4): cases h0 −0.008131, S1 +0.007678, S2 −0.001645, S3 −0.011245, S4 −0.016367; deaths h0 −0.005844, S1 +0.003837, S2 −0.006182, S3 −0.013128, S4 −0.018357. *Verification at the median:* cases 0.850131 − 0.008131 = 0.842000 ✓, 0.446322 + 0.007678 = 0.454000 ✓, 0.195645 − 0.001645 = 0.194000 ✓, 0.103245 − 0.011245 = 0.092000 ✓, 0.071367 − 0.016367 = 0.055000 ✓; deaths 0.890844 − 0.005844 = 0.885000 ✓, 0.578163 + 0.003837 = 0.582000 ✓, 0.314182 − 0.006182 = 0.308000 ✓, 0.177128 − 0.013128 = 0.164000 ✓, 0.120357 − 0.018357 = 0.102000 ✓.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor f = |p − 50|/45): cases h0 ∓0.017; cases still_+3 ∓0.010; cases still_+4 ∓0.022; cases `late_+1` ±0.018 (shave-size uncertainty, now a 3.0% shave in Christmas week); cases `late_+2` ±0.016 (New Year week); cases `late_+4` ±0.009 (capped so p05 stays > 0); deaths h0 ∓0.017; deaths still_+3 ∓0.013; deaths still_+4 ∓0.025; deaths `late_+1` ±0.016; deaths `late_+2` ±0.013; deaths `late_+3` ±0.016; deaths `late_+4` ±0.010. The +2/+3/+4 allowances are **slightly larger** than last round's because the backfill window spans two public holidays with no in-repo precedent to calibrate against; the `late_+1` allowances are larger because the shave is larger. `still_+1` and `still_+2` get no extra widening: the m-ladder alone already spans 0.323–0.621 and 0.115–0.343 (cases) and 0.434–0.726 and 0.192–0.490 (deaths). Cases `late_+3` gets no symmetric widening (its asymmetric batch allowance carries the tail), matching previous rounds' treatment.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.774–0.908** (width 0.134, against the prior's 0.148 — **narrowed**, because the case channels now agree in sign and the route span halved); still_+1 0.323–0.621; still_+4 0.011–0.126. Deaths: h0 **0.820–0.935** (width 0.115, against the prior's 0.129 — narrowed on a route span that fell 23.0% → 8.3%); still_+1 0.434–0.726; still_+4 0.043–0.215.

---

## 6. Scoring the prior (`2026-12-15`) and what I changed

The prior forecast the **w/e 12-13 cohort** from an anchor at 12-12, with 12-13 unobserved. Its headline (0.839 of that cohort's eventual cases unreported at 12-13) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries. Week +1 of that cohort (w/e 12-20) is now 6/7 recovered.

1. **Its Sunday extrapolation was again too low — the third consecutive under-call.** It predicted Sunday 12-13 at **60 cases / 30 deaths** (ratios 0.1621 / 0.1344, the unshaded six-week mean); realised **68 / 37** (ratios 0.1838 / 0.1729). The miss is much smaller than the previous round's (which was 56/30 predicted vs 82/52 realised) — un-shading helped — but it is still low on both metrics. **Change:** keep the unshaded (now seven-week) mean, and — far more materially — **recover the Saturday from the metadata** (§1a), cutting the extrapolated share of the week from ≈28% to 14.1% (cases) / 12.2% (deaths). §7(ix) carries the residual low bias forward.
2. **Its week totals were good.** Predicted 430 cases / 243 deaths for w/e 12-13; realised **438 / 251** (−1.8% / −3.2%), against −5.8% / −7.9% the round before. **Change:** none needed to the method; the improvement is entirely attributable to point 1.
3. **Its m = 8.65 was essentially right.** This round's six routes land 8.29–9.02 with a centre of **8.676** — 0.3% above the prior value, which sits at ≈p46 of the new ladder. The route-midpoint estimator is working. **Change:** m 8.65 → **8.85**, of which **+0.026 is data** and **+0.174 is the explicit holiday allowance**. I flag that this is the first round in the chain where the headline move is discretionary rather than data-driven.
4. **Its m_d = 11.25 was about 0.4 d low.** Routes now centre on **11.659**. Its partial-pass-through (70%) had moved m_d up from 11.05 in the right direction; had it taken the full move last round it would have landed ≈11.32, closer still. **Change:** keep the heuristic, m_d 11.25 → **11.70** (70% of +0.409 = +0.286, plus +0.14 holiday), gap 2.60 → **2.85 d**, residual multiple **1.78× → 1.85×**.
5. **Its central death judgement — "the 1.285 CFR spike was partly a batch; expect partial unwind, not collapse" — was right again.** The Mon–Sat ratio went 1.158 → **1.155** (stable), and the 14-day ratio fell 1.2165 → **1.1585**, converging on the plateau rather than reverting to the 1.055 trough. **Change:** the deaths pass-through heuristic is retained; the residual multiple is raised on the stabilisation.
6. **Its r = 0.97 was a little high.** Realised case channels average **0.9438** (0.970 Mon–Sat, 0.906 Mon–Fri, 0.945 trailing-7, 0.954 full-week). **Change:** r 0.97 → **0.96**, nudged above the booked-channel mean because a *lengthening* delay curve deflates bookings relative to incidence (the mirror image of last round's reasoning).
7. **Its stock reading needed updating again.** It read the suspect stock as "gently declining" and estimated the w/e 12-13 mean at ≈1055; realised **1069.71** (a 1.4% under-call), and the current week is ≈1059 — the decline has **flattened**, with Mon–Fri actually up 4.7%. **Change:** the channel is re-read as **flat-to-rising**, which with a falling clearance rate (−4.1% to −13.5%) is the main mechanical reason both medians move up.
8. **Its residual-ratio hold at 0.90 stands.** Accrual held forward-only for a sixth round and ten daily cells reconciled exactly, but upstream slipped to six days in seven and the anchor lag widened to 4 days. **Change:** ratio **held at 0.90** (cases residual 0.053 → 0.055, purely because the curve residual rose with m).
9. **Its +1 shave of 2.0% rested on a week that ended soft (12-12, factor 0.843).** This week ends firm (12-18 at 1.220, 12-19 at 1.187). **Change:** shave raised to **3.0%**, and the redistribution split changed from 0.546/0.280/0.174 to **0.45/0.36/0.19** so the displaced mass favours the post-holiday week +3 over the New Year week +2.
10. **Its "11-02 will never heal" reclassification held** (50 days). **Change: none** — the asymptotes are **held** (0.966 / 0.940). The new 12-19 blank is explicitly **not** charged against them (§1a).
11. **Its implied-count trickle arithmetic can now be recomputed.** It put the cases backfill trickle at 50.9/day for w/e 12-13; recomputed on realised data (booked 438, true ≈ 438/0.966 = 453.4, its h0 0.839 ⇒ on-time 73) it was **52.1/day** — a 2.3% under-call, far better than the previous round's 6.4%. The deaths equivalent was 29.9/day predicted against **31.3/day** recomputed (−4.5%).
12. **No reconciliation batch landed, and the dumpless gap grew 128 → 135 days.** **Change:** batch right-tail allowances marginally enlarged again.
13. **Interval widths.** Last round widened the cases intervals on sign-conflicting channels. Those channels now agree in sign and both route spans more than halved. **Change:** both ladders **narrowed modestly** (cases 0.74–1.42 → 0.76–1.40; deaths 0.72–1.46 → 0.74–1.44), deliberately far less than the route span would justify, because the holiday risk is unquantified and 2 of 7 cohort days sit outside the confirmed series.

**Changes made as a result.** (i) the Saturday 12-19 increment recovered from the metadata daily cell, halving the extrapolated share of the cohort week; (ii) m 8.65 → **8.85** (route centre 8.676 + holiday 0.174); (iii) m_d 11.25 → **11.70** at 70% pass-through + holiday, gap **2.85 d**; (iv) r 0.97 → **0.96**; (v) both asymptotes **held** (0.966 / 0.940); (vi) residual ratio **held at 0.90** (cases residual 0.055) and the deaths multiple raised **1.78× → 1.85×** (0.102); (vii) the +1 shave raised **2.0% → 3.0%** because the week ends firm and +1 is Christmas week; (viii) the shave redistribution re-split **0.45/0.36/0.19** toward the post-holiday week; (ix) **both ladders narrowed modestly** on collapsed route spans and sign-agreeing channels; (x) batch allowances marginally enlarged (128 → 135 dumpless days); (xi) the publication-branch probability raised 0.95 → **0.96** on unbroken daily sitrep numbering through N°219.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 418/0.966 = **432.7**. *Propagated route:* w/e 12-13 booked 438 at asymptote 0.966 ⇒ true ≈ 453.4; × r = 0.96 ⇒ **435.3**. The two now agree to **0.6%** (last round 6.9%, the round before 5.0%) — the tightest reconciliation of the chain, reflecting a week whose booked total is almost exactly r × the previous week's. Adopt **≈ 434 true cases** in 12-14…12-20 (roughly 380–495).
*Deaths, direct:* 237/0.940 = **252.1**; *propagated:* 251/0.940 = 267.0 × 0.96 = **256.3**. These agree to **1.7%** (last round 20.5%) — the arithmetic signature of the death pulse having fully unwound. Adopt **≈ 254** (roughly 215–300).
**Implied arrivals (medians × cohort).** Cases — not yet reported at 12-20 ≈ 0.842 × 434 = **365**; arriving in week +1 ≈ 168, +2 ≈ 113, +3 ≈ 44, +4 ≈ 16; still outstanding after four weeks ≈ **24**. Deaths — ≈ 0.885 × 254 = **225** outstanding at 12-20; +1 ≈ 77, +2 ≈ 70, +3 ≈ 37, +4 ≈ 16; ≈ **26** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.842) × 434 = **69** cases, so of the ≈**418** booked during 12-14…12-20, ≈ **349 (83.5%) were late reports for earlier cohorts** = **49.9/day**. The same statistic for w/e 12-13 recomputed on realised data (booked 438, true ≈ 453.4, prior h0 0.839 ⇒ on-time 73) is 365/7 = **52.1/day**. The case backfill stream is **down 4.2%** (last round −10.2%). For deaths: on-time = (1 − 0.885) × 254 = **29**, so of ≈237 booked, ≈ **208 (87.8%)** were late reports for earlier cohorts = **29.7/day**, against (booked 251, true ≈ 267.0, prior h0 0.881 ⇒ on-time 32) 219/7 = **31.3/day** — **down 5.1%**. **Both streams fell together and by similar amounts**, the most symmetric reading in several weeks and consistent with a mild, metric-neutral pipeline slowdown rather than a metric-specific attribution event.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so R_d rises mechanically whenever death bookings fall, independent of attribution timing (§3.5).
(ii) **Incidence change vs reporting speed cannot be separated — still the dominant uncertainty.** This round every case channel is down (−3% to −9%), but that is exactly what both a genuine epidemic turn and a 4–16% lengthening of R would produce. I split the difference by nudging r down (0.96) *and* m up (8.85), rather than loading the move onto either. Only an onset-dated curve would settle it, and there is none.
(iii) **Attribution timing cannot be separated from true mortality.** The CFR ratio's path 1.055 → 1.285 → 1.158 → 1.155 reads as a batch superimposed on a stable, mildly elevated catch-up, but a true mortality oscillation that has now plateaued would look identical. This is why the deaths pass-through is only ~70%.
(iv) **Testing / detection scale-up still cannot be measured directly.** No test-count, lab-capacity or turnaround series exists in the repo. A flat stock at a falling clearance rate is consistent with a slowing pipeline *or* a genuinely smaller suspect pool being worked less intensively, and the aggregates cannot separate them.
(v) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 135-dumpless-day count.
(vi) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**140 days**), `national_cumulative_suspected_deaths` at 07-11 (**164 days**). The suspects-in-isolation stock is the only window onto pending confirmations.
(vii) **No epi-week completeness flag exists** in the repo, so the "flagged incomplete epi week" signal named in the brief cannot be used; right-truncation is assessed only from observed-day coverage (5/7 in the series, 6/7 with the metadata Saturday) plus the Sunday extrapolation of §3.1.
(viii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are an earlier run's exactly-computed family table shifted by a constant Δ, rather than nineteen fresh full-table evaluations. Δ is pinned to my own exact median computation, so the median row is exact; no slope extrapolation was required (both ladders lie inside the anchor range), so the far-tail approximation error is ≲0.004, far inside the quoted intervals.
(ix) **The Sunday extrapolation** (59 cases, 29 deaths) carries 14.1% / 12.2% of each week total, and the last three rounds' equivalents were all **too low**. If 12-20 instead repeats the w/e 12-13 Sunday ratio (0.1838 / 0.1729 ⇒ 66 cases / 36 deaths, week totals 425 / 244), the full-week deficit route gives m = 8.63 instead of 8.74 and m_d = 11.35 instead of 11.59 — i.e. the bias pushes the adopted medians slightly **up**, by at most ~0.1 d (cases) / ~0.1 d (deaths) after averaging across six routes. Every structural conclusion is additionally restated on the estimate-free Mon–Fri window and the metadata-recovered Mon–Sat window.
(x) **The holiday allowance (+0.17 d cases, +0.14 d deaths, plus the re-split shave) is the largest discretionary input in this file and the weakest-evidenced.** The series contains **no previous Christmas**; the only in-repo analogue (Independence Day 2026-06-30) produced missing *rows*, not depressed counts, and the only current-window signals are upstream advancing six days in seven and the 12-19 parse failure. If the holidays prove neutral, the correct medians are ≈8.68 (cases) and ≈11.54 (deaths), which would put `unreported_this_week` at roughly 0.838 / 0.881 — about 0.004 lower on each, i.e. well inside the lo10/hi10 band. I note this explicitly so a reader can back it out.
(xi) **The metadata-recovered Saturday (71 / 43)** is a recorded *disagreement* with the series, which carries no 12-19 confirmed value. I use the series for the anchor and all cumulative levels, and the metadata cell only for the within-week shape, on the strength of a five-day exact reconciliation (§1a). If that reading is wrong, the Mon–Sat channels in §3.1–§3.2 collapse back to the Mon–Fri ones, which would push m toward ≈8.98 and m_d toward ≈12.10 — about 0.015 higher on `unreported_this_week` for cases and 0.008 for deaths, again inside the inner bands.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.388+0.260+0.102+0.037 = 0.787, +0.055 = 0.842 = h0; deaths 0.303+0.274+0.144+0.062 = 0.783, +0.102 = 0.885 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.774/0.323/0.115/0.044/0.011, p25 0.816/0.403/0.158/0.070/0.032, p50 0.842/0.454/0.194/0.092/0.055, p75 0.872/0.520/0.245/0.120/0.083, p95 0.908/0.621/0.343/0.168/0.126; deaths p05 0.820/0.434/0.192/0.090/0.043, p25 0.859/0.521/0.253/0.127/0.071, p50 0.885/0.582/0.308/0.164/0.102, p75 0.908/0.639/0.374/0.218/0.144, p95 0.935/0.726/0.490/0.321/0.215); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §5 ladder and the §5 offsets; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata JSON, or `outdated_INSP_reports.csv`.
