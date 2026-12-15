# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-12-15 · **information cutoff** 2026-12-15T06:08Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-12-15.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series, now running through **2026-12-12**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — re-read fresh this run. The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) reaches **2026-12-12** for all four live channels (cases **13210**, deaths **6598**, recovered **3721**, suspects in isolation **1082**), matching the series' 12-12 row exactly. `insp_fallback` is recorded for 2026-12-12 (SitRep N°212) with an **empty `values` dict** and `grid_indicators_found` covering the four live indicators — i.e. the final row is **mirror-sourced, not fallback-only**, for the fifth consecutive round. Suspected-case / suspected-death / under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04).
3. `data/processed/outdated_INSP_reports.csv` — still **5 rows**, newest `moved_at` **2026-10-05**. **No report superseded in 71 days.** No downward-revision event anywhere in the current window; all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-12-08.csv` and `reasoning/2026-12-08_future-underreporting.md` — my previous round for this task, scored in §6. No `prior_forecasts/` mount this run, per the contract; the in-repo history is used instead.
5. Calibration constants inherited through the run chain (2026-09-15 → 2026-12-08 future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), calibrated on the 2026-08-25 run. Curve families and family anchor tables are inherited from the same chain (§5).

**Data-quality notes re-derived this run.**
- **Upstream advanced seven days (12-05 → 12-12) in seven days of wall clock** — par, and one better than last round's six-in-seven. The anchor-to-forecast lag is **3 days** (12-12 vs 12-15), unchanged from last round.
- **Every prior value the mirror re-covers is unchanged**: 12-05 still reads 12758 / 6332 / 3596 / 1019 — identical to last round's anchor. **Forward-only, non-lossy accrual confirmed for a fifth consecutive round.**
- **New this round — a direct internal-consistency check on the daily increments.** The metadata logs `github_parser_conflicts` for **every day 12-06 … 12-12**, where the GitHub value is the cumulative and the `parser_value` is the sitrep's *new-cases/new-deaths-today* grid cell (cases 82, 48, 68, 81, 68, 53, 52; deaths 52, 32, 29, 50, 50, 30, 23). Those parser values are **exactly** the day-over-day differences of the cumulative series (12840−12758 = 82, 12888−12840 = 48, 12956−12888 = 68, 13037−12956 = 81, 13105−13037 = 68, 13158−13105 = 53, 13210−13158 = 52; deaths 6384−6332 = 52, 6416−6384 = 32, 6445−6416 = 29, 6495−6445 = 50, 6545−6495 = 50, 6575−6545 = 30, 6598−6575 = 23). So for all seven days the sitreps' own "new today" figures reconcile to the cumulative series with **no silent back-revision folded in**. Reported as required: these are *recorded disagreements between the metadata and the series*, all resolved `github_retained`; **I use the series throughout**, and the reconciliation above shows the disagreement is a parsing artefact (the parser read the daily cell), not a data conflict.
- Earlier recorded conflicts stand (11-06 cases 10878 vs 10879 and recovered 2919 vs 2935; 10-30 deaths 5058 vs 5372; the 10-01/10-04/10-05/10-06 "4 / 2" artefacts) — all `github_retained`, all carried by the series.
- **The 2026-11-02 hole did NOT heal — 43 days on.** The series still jumps 11-01 → 11-03 with no row at all for 11-02. Row-level loss remains definitively demonstrated; this still caps how far the asymptotes can be moved.
- **2026-10-07 / 2026-10-08 still carry no cases/deaths cells after 69 / 68 days** — permanent. The 2026-10-25 `national_suspected_cases_in_isolation` cell is still blank (51 days).
- **The suspect stock has resumed a gentle decline** from its stabilised post-collapse level: Mon–Sat mean 1140.83 → **1064.33** (−6.7%); Mon–Fri 1165.2 → **1060.8** (−9.0%).
- **The decisive new signal this round is the partial unwind of last week's death pulse** (§3.2, §3.5): the incremental-CFR ratio fell 1.285 → **1.158** and death bookings fell 14.4% on matched Mon–Sat, after rising 11.6% last week. Last round's explicit suspicion — that part of the w/e 12-06 death surge was an attribution batch rather than a curve shift — is now supported by the data.

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator, and no epi-week completeness flag exists anywhere in `data/processed/`. See §7 for what that forecloses. Only population-level surveillance aggregates were used; no operational, clinical or laboratory-method material was read or relied on.

---

## 2. Frame

- **anchor_date = 2026-12-12** — latest date on or before the cutoff with a reported cumulative confirmed figure (verified: it is the last row of `DRC_numerical_data_daily.csv`). **anchors: cases 13210, deaths 6598** (also recovered 3721, suspects in isolation 1082). Mirror-confirmed (§1.2).
- **current_week_ending = 2026-12-13** (latest Sunday ≤ forecast_date 2026-12-15, a Tuesday). **The cohort week extends ONE day past the anchor**: 2026-12-13 (Sunday) is unobserved. Right-truncation of the cohort week is therefore **6 of 7 days observed**, handled explicitly by a publication branch in §4 — the same geometry as last round.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-12-07 … 2026-12-13** that will eventually be reported as confirmed. Index cohort days i = 0 (12-07, oldest) … 6 (12-13, newest).
- Horizons: 0 = reported by 12-13; **+1 = 2026-12-20, +2 = 2026-12-27, +3 = 2027-01-03, +4 = 2027-01-10** — the four Sundays after current_week_ending, equal to current_week_ending + 7k, consistent with the runtime contract.
- **Age geometry.** At 12-13 cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 6/7 days observed

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 11-01 | 10532 | 472 | 5126 | 239 |
| 11-08 | 10990 | 458 | 5354 | 228 |
| 11-15 | 11432 | 442 | 5593 | 239 |
| 11-22 | 11886 | 454 | 5832 | 239 |
| 11-29 | 12366 | 480 | 6082 | 250 |
| 12-06 | 12840 | **474** | 6384 | **302** |
| **12-13 (current, 6 of 7 days observed to 12-12)** | 13210 so far | **370 + Sun** | 6598 so far | **214 + Sun** |

**Daily increments inside the cohort week** (cases): 12-07 +48, 12-08 +68, 12-09 +81, 12-10 +68, 12-11 +53, 12-12 +52. Running: 48, 116, 197, 265, 318, **370** ✓ (= 13210 − 12840).
Deaths: 12-07 +32, 12-08 +29, 12-09 +50, 12-10 +50, 12-11 +30, 12-12 +23. Running: 32, 61, 111, 161, 191, **214** ✓ (= 6598 − 6384).

**Sunday extrapolation (one day).** Sunday increment as a ratio to the preceding Mon–Sat of the same week:

| week | Mon–Sat cases | Sun cases | ratio | Mon–Sat deaths | Sun deaths | ratio |
|---|---|---|---|---|---|---|
| w/e 11-01 | 407 | 65 | 0.1597 | 216 | 23 | 0.1065 |
| w/e 11-08 | 388 | 70 | 0.1804 | 197 | 31 | 0.1574 |
| w/e 11-15 | 386 | 56 | 0.1451 | 214 | 25 | 0.1168 |
| w/e 11-22 | 389 | 65 | 0.1671 | 217 | 22 | 0.1014 |
| w/e 11-29 | 432 | 48 | 0.1111 | 224 | 26 | 0.1161 |
| w/e 12-06 | 392 | **82** | **0.2092** | 250 | **52** | **0.2080** |

Six-week mean, cases: (0.1597+0.1804+0.1451+0.1671+0.1111+0.2092)/6 = 0.9726/6 = **0.1621** ⇒ Sun 12-13 ≈ 370 × 0.1621 = 59.98 ⇒ **≈ 60 cases**; **estimated week total 370 + 60 = 430**.
Six-week mean, deaths: (0.1065+0.1574+0.1168+0.1014+0.1161+0.2080)/6 = 0.8062/6 = **0.1344** ⇒ Sun 12-13 ≈ 214 × 0.1344 = 28.8 ⇒ **≈ 29 deaths**; **estimated week total 214 + 29 = 243**.
*Judgement call, and a correction from last round:* last round I shaded the Sunday ratio **down** to 0.143 (cases) / 0.1196 (deaths) and predicted 56 / 30 for 12-06; the realised Sunday was **82 / 52**. That under-call is why I now use the **unshaded six-week mean**, which includes the large 12-06 observation. 14.0% of the case week total and 11.9% of the death total is still extrapolated, so every structural conclusion below is **also restated on matched Mon–Sat and Mon–Fri windows**, which need no estimate at all.

**Matched Mon–Sat windows (estimate-free):**

| 6-day window | cases | deaths |
|---|---|---|
| 11-23 … 11-28 | 12318 − 11886 = 432 | 6056 − 5832 = 224 |
| 11-30 … 12-05 | 12758 − 12366 = 392 | 6332 − 6082 = 250 |
| 12-07 … 12-12 | 13210 − 12840 = **370** | 6598 − 6384 = **214** |

Ratios: cases 392/432 = 0.9074, then **370/392 = 0.9439** (−5.6%); deaths 250/224 = 1.1161, then **214/250 = 0.8560** (−14.4%).

**Matched Mon–Fri windows (estimate-free):**

| 5-day window | cases | deaths |
|---|---|---|
| 11-23 … 11-27 | 12254 − 11886 = 368 | 6025 − 5832 = 193 |
| 11-30 … 12-04 | 12668 − 12366 = 302 | 6289 − 6082 = 207 |
| 12-07 … 12-11 | 13158 − 12840 = **318** | 6575 − 6384 = **191** |

Ratios: cases 302/368 = 0.8207, then **318/302 = 1.0530** (+5.3%); deaths 207/193 = 1.0725, then **191/207 = 0.9227** (−7.7%).

**Matched trailing-7-day windows**, C(D) − C(D−7): cases 13210 − 12758 = **452** against 12758 − 12318 = **440** ⇒ ratio **1.0273** (+2.7%). Deaths 6598 − 6332 = **266** against 6332 − 6056 = **276** ⇒ ratio **0.9638** (−3.6%).

**Matched 14-day windows** (noise-robust): cases 13210 − 12318 = **892** against 12318 − 11376 = **942** ⇒ **0.9469**; deaths 6598 − 6056 = **542** against 6056 − 5568 = **488** ⇒ **1.1107**.

**The central fact of the round: the case channels now disagree in sign while the death channels have reversed.** Cases: Mon–Sat −5.6%, Mon–Fri **+5.3%**, trailing-7 **+2.7%**, full-week (one estimated day) 430/474 = 0.9072. Deaths: Mon–Sat −14.4%, Mon–Fri −7.7%, trailing-7 −3.6%, full-week 243/302 = 0.8046 — *after* last week's uniform rise. On 14-day smoothing, however, deaths are still **+11.1%** and cases **−5.3%**, so the death-attribution catch-up has not disappeared; it has oscillated.

**Dumps.** Largest single-day case step in the cohort week is **+81 (12-09, Wednesday)** against 370/6 = 61.667/day — factor **1.314**, down from last week's 1.378. Largest single-day death step **+50 (12-09 and 12-10)** against 214/6 = 35.667/day — factor **1.402**. Neither is a reconciliation batch. **The last observed day is soft**: 12-12 posted +52 cases (factor 0.843) and +23 deaths (factor 0.645), i.e. unlike last round the week did *not* end on a catch-up day — which loads more material onto week +1 (§4). Days since the measured 08-09 reconciliation batch (+172 cases / +95 deaths) to the cutoff: 22 (Aug) + 30 (Sep) + 31 (Oct) + 30 (Nov) + 15 (Dec) = **128 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore keeps (and slightly enlarges) the right-tail allowances in the +2/+3 rows (§5).

### 3.2 Backlog depth — the suspect stock has resumed a gentle decline

7-day / matched-window means of `national_suspected_cases_in_isolation`:

- **w/e 12-06, now fully observed**: 1197 + 1244 + 1194 + 1117 + 1074 + 1019 + 970 = 7815 ⇒ /7 = **1116.43** (last round's estimate was ≈1129 — a 1.1% over-call).
- **current week Mon–Sat (12-07…12-12)**: 1013 + 1073 + 1082 + 1053 + 1083 + 1082. Running: 2086, 3168, 4221, 5304, **6386** ⇒ /6 = **1064.33**. Matched prior-week Mon–Sat (11-30…12-05) = 6845 ⇒ /6 = **1140.83**. Change **−6.7%**.
- **Mon–Fri, estimate-free**: current 5304/5 = **1060.8**; prior 5826/5 = **1165.2**. Change **−9.0%**.
- **Full-week estimate**: Sunday stock extrapolated at ≈1000 (the two preceding Sundays read 1194 and 970; the within-week level is ≈1080) ⇒ (6386 + 1000)/7 = 7386/7 = **1055.1**.

**Sequence of weekly means 1014.86 → 1323.29 → 1950.71 → 1180.00 → 1116.43 → ≈1055:** two consecutive ≈5–6% declines after the 11-23 level shift. A shrinking queue, not a flat one.

**Clearance rate** (confirmations/day ÷ stock), Mon–Sat: (370/6 = 61.667)/1064.33 = **0.05794**, against (392/6 = 65.333)/1140.83 = 0.05727 ⇒ **+1.2%** — essentially flat.
**Implied case residence time** R = stock ÷ confirmations/day:
- Mon–Sat: 1064.33/61.667 = **17.259 d**, against 17.462 ⇒ **−1.2%**.
- Mon–Fri: 1060.8/(318/5 = 63.6) = **16.679 d**, against 19.291 ⇒ **−13.5%**.
- Full-week (estimated): 1055.1/(430/7 = 61.4286) = **17.176 d**; the realised w/e 12-06 figure, recomputed on the now-complete week, is 1116.43/(474/7 = 67.714) = **16.487 d**.
**R sequence across six weeks: 15.51 → 20.96 → 30.08 → 17.21 → 16.49 → ≈17.18.** Flat within noise. *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day:
- Mon–Sat: 1064.33/(214/6 = 35.667) = **29.84 d**, against 27.38 ⇒ **+9.0%**.
- Mon–Fri: 1060.8/(191/5 = 38.2) = **27.77 d**, against 28.145 ⇒ −1.3%.
- Full-week: 1055.1/(243/7 = 34.714) = **30.40 d**, against the realised w/e 12-06 value 1116.43/(302/7 = 43.143) = **25.88 d** ⇒ **+17.5%**.

**Interpretation.** The queue shrank ≈7–9% while case confirmations fell ≈6% (Mon–Sat) or rose ≈5% (Mon–Fri); the clearance *rate* is flat (+1.2%) and R is flat-to-slightly-down. The case pipeline is therefore **not lengthening** — last round's modest lengthening has not continued. On the death side the same shrinking stock against bookings down 14.4% gives R_d **up** 9–18%: the death queue is being worked off more slowly than last week, i.e. the death side gave back part of last week's acceleration.

**Corroborating outflow channels.** Recovered throughput: matched Mon–Sat 3721 − 3612 = **109** against 3596 − 3421 = **175** ⇒ **−37.7%** — the outcome-resolution channel decelerated hard alongside deaths. Pending-outcome share (cases − deaths − recovered)/cases: 11-29 2863/12366 = 23.15% → 12-05 2830/12758 = 22.18% → **12-12 13210 − 6598 − 3721 = 2891 ⇒ 2891/13210 = 21.89%**. The share fell **0.30 points** this week, against 0.97 last week — outcome resolution slowed by roughly two-thirds.

**CFR checks — the direct case-vs-death delay signal, and it partially unwound.** Crude cumulative: 0.49183 (11-29) → 0.49720 (12-06) → **6598/13210 = 0.49947 (12-12)**.
**Incremental CFR ÷ cumulative CFR, computed on matched Mon–Sat windows** (estimate-free):
- w/e 11-22 Mon–Sat: (217/389 = 0.55784)/(5810/11821 = 0.49150) = **1.1350**
- w/e 11-29 Mon–Sat: (224/432 = 0.51852)/(6056/12318 = 0.49163) = **1.0547**
- w/e 12-06 Mon–Sat: (250/392 = 0.63776)/(6332/12758 = 0.49632) = **1.2850**
- **current Mon–Sat: (214/370 = 0.57838)/(6598/13210 = 0.49947) = 1.1580**

**Sequence 1.135 → 1.055 → 1.285 → 1.158.** The pulse did not persist at 1.285; it fell back, but **not** to the 1.055 trough. On the 14-day window the ratio is (542/892 = 0.60762)/0.49947 = **1.2165**, still clearly above the pre-surge level. Reading: deaths are still being booked faster than cases, but the single-week spike was partly a batch effect, as last round explicitly flagged.

### 3.3 Growth factor for the cohort weights

Channels for the weekly incidence ratio r: booked full-week (one estimated day) 430/474 = **0.9072**; Mon–Sat matched **0.9439**; Mon–Fri matched **1.0530**; trailing-7 matched **1.0273**; 14-day matched 0.9469 ⇒ per-week √0.9469 = **0.9731**; deaths booked Mon–Sat 0.8560, Mon–Fri 0.9227; recovered throughput 0.623.

The four direct case channels average (0.9072 + 0.9439 + 1.0530 + 1.0273)/4 = 3.9314/4 = **0.9829**. §3.4 concludes the case delay curve is *shortening slightly*, and bookings **over**-state incidence when the curve is shortening — so the booked ratios should be nudged **down** a touch. The death and recovered channels read sharply down, but both are contaminated by the attribution/outcome oscillation documented in §3.2 and are weak evidence on *occurrence*. I resolve at **r = 0.97/week** (prior 0.98), 90% range 0.86–1.12.

Daily growth g = 0.97^(1/7): ln 0.97 = −0.0304592, /7 = −0.00435131, exp = **0.9956582**. Weights w_i = g^i:
w0 1.000000, w1 0.995658, w2 0.991335, w3 0.987031, w4 0.982746, w5 0.978479, w6 0.974231.
**Σw = 6.909480** (running: 1.995658, 2.986993, 3.974024, 4.956770, 5.935249, 6.909480).
*Judgement call:* r remains the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it. It is also the quantity most exposed to the "genuine epidemic turn vs reporting slowdown" ambiguity, which this file cannot resolve (§7).

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677):
  - Mon–Sat R = 17.259 ⇒ m = 0.4677 × 17 = 7.9509, + 0.4677 × 0.259 = 0.121134 ⇒ **8.072 d**
  - Mon–Fri R = 16.679 ⇒ 0.4677 × 16 = 7.4832, + 0.4677 × 0.679 = 0.317568 ⇒ **7.801 d**
  - Full-week R = 17.176 ⇒ 7.9509 + 0.4677 × 0.176 = 0.082315 ⇒ **8.033 d**
- *Deficit route* (at last week's adopted curve: m = 8.85, E[d] = 10.98, E/m = 1.2407), with last round's adopted **r = 0.98**:
  - **Mon–Sat**: expected 392 × 0.98 = 384.16 against **370** observed ⇒ **deficit 14.16** at I ≈ 370/6 = 61.667/day ⇒ ΔE ≈ +14.16/61.667 = **+0.2296 d** ⇒ E ≈ 11.2096 ⇒ m ≈ 11.2096/1.2407 = **9.035 d**
  - **Mon–Fri**: expected 302 × 0.98 = 295.96 against **318** ⇒ **surplus 22.04** at I = 318/5 = 63.6/day ⇒ ΔE = **−0.3465 d** ⇒ E = 10.6335 ⇒ m = **8.571 d**
  - **Full-week**: expected 474 × 0.98 = 464.52 against **430** ⇒ deficit 34.52 at I = 430/7 = 61.4286/day ⇒ ΔE = +0.5620 ⇒ E = 11.542 ⇒ m = **9.303 d**

**The routes span 7.80–9.30 — a 19.3% divergence** (last round 17.4%). Midpoints: Mon–Sat pair (8.072 + 9.035)/2 = **8.554**; full-week pair (8.033 + 9.303)/2 = **8.668**; Mon–Fri pair (7.801 + 8.571)/2 = **8.186**. Mean of all six = 50.815/6 = **8.469**.

**Adopted median m = 8.65 days** (prior 8.85, **−2.3%**), set between the Mon–Sat midpoint (8.554) and the full-week midpoint (8.668), slightly above their centre (8.611).
*Why down, not up:* the suspect queue shrank 6.7–9.0% while the clearance rate held (+1.2%) and R fell 1.2% (Mon–Sat) / 13.5% (Mon–Fri). A shrinking queue cleared at an unchanged rate is, mechanically, a shorter wait; and two of the three estimate-free case channels (Mon–Fri +5.3%, trailing-7 +2.7%) show bookings *rising*, which the deficit route reads as faster reporting.
*Why only −2.3% and not down to the six-route mean 8.469:* (i) the three case channels disagree in sign, so the direction is weakly identified; (ii) the full-week deficit route (9.303) is the highest of the six and depends on the Sunday extrapolation — if 12-13 repeats the 12-06 Sunday ratio (0.2092 ⇒ 77 cases, week 447), the full-week route instead gives deficit 17.52, ΔE = +0.2744, m = **9.07**, still above the adopted value; (iii) last round's Sunday under-call shows the extrapolation errs low, which biases full-week deficits upward in a direction I do not want to chase.
*The pass-through heuristic stays retired for cases* (routes still within ~19%), so the midpoint is the right estimator.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time by 8.65/8.85, i.e. F_new(d) = F_old(d × 8.85/8.65) = F_old(1.023121 d). The asymptote is **held at 0.966** (see below), so no multiplicative correction is applied.
Worked example, d = 4: 4 × 1.023121 = 4.092484 ⇒ F_old = .201 + 0.092484 × (.261 − .201) = .201 + 0.005549 = **.206549 ⇒ .207**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .057 | .100 | .150 | .207 | .268 | .333 |

continuing .398 .461 .520 .575 .624 .669 .709 (d = 7…13); .743 .773 .800 .823 .842 .858 .872 (14…20); .884 .895 .904 .912 .918 .923 .928 (21…27); .933 .936 .939 .941 .943 .946 .948 (28…34); asymptote **0.966**.
Median check: F(8) = .461, F(9) = .520 ⇒ 8 + (0.500 − 0.461)/0.059 = 8 + 0.661 = **8.66 d** ✓ (0.01 d above the 8.65 target — tabulation rounding). E[d] ≈ 10.98 × (8.65/8.85) = 10.98 × 0.977401 = **10.73 d**; E/m = 1.2405, preserved by the pure time rescale. *(Because this is a time **compression**, F_old was extended past its last entry (.946 at d = 34) with .948 at d = 35, used only for the age-34 cell of the `+4` row.)*
*Asymptote held at 0.966* because the structural negatives are unchanged: the **11-02 row still has not healed at 43 days**, 10-07/10-08 are permanently blank (69/68 days), the suspect channels are dark (suspected cases and under-investigation frozen at 08-04 = **133 days**; suspected deaths at 07-11 = **157 days**), and 128 dumpless days of material are ageing somewhere. The positive accrual evidence (seven days gained in seven, values re-covered unchanged, the new daily-increment reconciliation of §1, no supersession in 71 days) is expressed through the **residual ratio** instead (§4), which is the parameter it actually bears on.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653):
  - Mon–Sat R_d = 29.84 ⇒ m_d = 0.3653 × 29 = 10.5937, + 0.3653 × 0.84 = 0.306852 ⇒ **10.901 d**
  - Mon–Fri R_d = 27.770 ⇒ 0.3653 × 27 = 9.8631, + 0.3653 × 0.770 = 0.281281 ⇒ **10.144 d**
  - Full-week R_d = 30.395 ⇒ 0.3653 × 30 = 10.959, + 0.3653 × 0.395 = 0.144294 ⇒ **11.103 d**
- *Deficit route* (at the prior curve: m_d = 11.05, E_d = 13.31, E_d/m_d = 1.2042), with **r_d = 1.00** (inherited convention):
  - **Mon–Sat**: expected 250 against **214** observed ⇒ **deficit 36** at I_d ≈ 214/6 = 35.667/day ⇒ ΔE_d ≈ +36/35.667 = **+1.0093 d** ⇒ E_d ≈ 14.319 ⇒ m_d = 14.319/1.2042 = **11.891 d**
  - **Mon–Fri**: expected 207 against **191** ⇒ deficit 16 at I_d = 38.2/day ⇒ ΔE_d = +0.41885 ⇒ E_d = 13.729 ⇒ m_d = **11.401 d**
  - **Full-week**: expected 302 against **243** ⇒ deficit 59 at I_d = 34.714/day ⇒ ΔE_d = +1.6999 ⇒ E_d = 15.010 ⇒ m_d = **12.465 d**

**The routes span 10.14–12.47 — a 23.0% divergence**, wider than last round's 14.7%. Midpoints: Mon–Sat pair (10.901 + 11.891)/2 = **11.396**; Mon–Fri pair (10.144 + 11.401)/2 = **10.773**; full-week pair (11.103 + 12.465)/2 = **11.784**. Mean of all six = 67.905/6 = **11.318**.

**Adopted median m_d = 11.25 days** (prior 11.05, **+1.8%**).
*How this was set.* The routes centre on ≈11.32. I again pass through **about 70%** of the route move (11.05 → 11.318 is +0.27 d; I take +0.20 d), keeping the partial-pass-through heuristic for deaths only — now applied in the **opposite direction** to last round, for the same reason: the deficit route cannot distinguish a genuine curve shift from the aftermath of an attribution batch, and a post-batch lull makes it over-react upward exactly as a batch made it over-react downward last round.
*Why move up at all:* death bookings fell on every matched window (−14.4% Mon–Sat, −7.7% Mon–Fri, −3.6% trailing-7), recovered throughput fell 37.7%, the pending-outcome share fell only 0.30 points against 0.97 the week before, and R_d rose 9.0% (Mon–Sat) / 17.5% (full-week). Five channels agree the death side slowed.
*Why not move all the way back to the prior-prior 11.75:* the 14-day incremental-CFR ratio is **1.2165**, still well above the 1.055–1.135 pre-surge band, so the death-attribution catch-up is genuinely faster than it was a month ago; only the single-week spike was transient.
*Caveat on R_d:* it **borrows the case-side suspect stock in its numerator**, so it rises mechanically whenever death bookings fall, independent of attribution timing. That is why the residence routes (10.14–11.10) are treated as the soft end and the deficit routes (11.40–12.47) as the hard end, and the adopted value sits between them.

⇒ **case–death curve gap 11.25 − 8.65 = 2.60 d** (prior runs 3.95, 2.80, 3.20, 3.60, 2.85, 2.60, 3.15, 2.20). The gap widens back from last round's 2.20 to the chain's typical value.

**Curve.** F_d(d) = prior F_d rescaled in time. The prior table's *actual* tabulated median was 10.98 (0.07 d below its 11.05 target), so to stop that slippage accumulating I rescale from the **tabulated** median: F_d_new(d) = F_d_old(d × 10.98/11.25) = F_d_old(0.976 d); asymptote **held at 0.940** (same reasoning as cases, plus: the suspected-deaths channel has been dark 157 days and 2891 confirmed cases still carry no recorded outcome).
Worked example, d = 6: 6 × 0.976 = 5.856 ⇒ F_d_old = .201 + 0.856 × (.250 − .201) = .201 + 0.041944 = **.242944 ⇒ .243**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F_d | .021 | .046 | .077 | .111 | .151 | .195 | .243 |

continuing .293 .344 .393 .441 .488 .534 .576 (d = 7…13); .614 .648 .680 .709 .736 .759 .779 (14…20); .797 .813 .826 .837 .847 .857 .866 (21…27); .873 .880 .884 .889 .894 .898 .902 (28…34); asymptote **0.940**.
Median check: F_d(11) = .488, F_d(12) = .534 ⇒ 11 + (0.500 − 0.488)/0.046 = 11 + 0.261 = **11.26 d** ✓ (0.01 d above target — the rescale-from-tabulated-median trick removed the 0.07 d slippage). E_d ≈ 13.31 × (11.25/10.98) = 13.31 × 1.024590 = **13.64 d**; E_d/m_d = **1.2124** (this is the ratio the next round's deficit route should use). *(This is a time **stretch**, so no extension past d = 34 was needed.)*

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights (Σw = **6.909480**).

**Publication branch for horizon 0.** 2026-12-13 is unobserved. Every Sunday in the series since 10-25 carries a report (10-25, 11-01, 11-08, 11-15, 11-22, 11-29, 12-06 all present; the only recent missing row is 11-02, a Monday), so I put **p(Branch A: a 12-13 report exists) = 0.95**, p(Branch B) = 0.05. Branch A uses ages 6…0; Branch B shifts the effective ages down one (5,4,3,2,1,0,−1 with F(−1) ≡ 0). **Only horizon 0 is affected**: by 12-20 and later the cumulative series has absorbed 12-13 regardless.

### Cases

**Horizon 0, Branch A** (ages 6,5,4,3,2,1,0):
.333×1.000000 = 0.333000; .268×0.995658 = 0.266836; .207×0.991335 = 0.205206; .150×0.987031 = 0.148055; .100×0.982746 = 0.098275; .057×0.978479 = 0.055773; .022×0.974231 = 0.021433.
Running sum: 0.599836, 0.805042, 0.953097, 1.051372, 1.107145, **1.128578**. /6.909480 = 0.163338 ⇒ **h0_A = 0.836662**.
**Branch B** (ages 5,4,3,2,1,0,−1): 0.268000 + 0.206101 + 0.148700 + 0.098703 + 0.056017 + 0.021527 + 0 = **0.799048**; /6.909480 = 0.115645 ⇒ **h0_B = 0.884355**.
**Blend:** 0.95 × 0.836662 + 0.05 × 0.884355 = 0.794829 + 0.044218 = **h0 = 0.839047**.

**+1** (ages 13…7): 0.709000 + 0.666096 + 0.618593 + 0.567543 + 0.511028 + 0.451079 + 0.387744 = **3.911083**; /6.909480 = 0.566046 ⇒ still **0.433954**.
**+2** (ages 20…14): 0.872000 + 0.854275 + 0.834704 + 0.812327 + 0.786197 + 0.756364 + 0.723854 = **5.639721**; /6.909480 = 0.816229 ⇒ still **0.183771**.
**+3** (ages 27…21): 0.928000 + 0.918992 + 0.910045 + 0.900172 + 0.888402 + 0.875739 + 0.861220 = **6.282570**; /6.909480 = 0.909268 ⇒ still **0.090732**.
**+4** (ages 34…28): 0.948000 + 0.941893 + 0.934829 + 0.928796 + 0.922799 + 0.915856 + 0.908958 = **6.501131**; /6.909480 = 0.940886 ⇒ still **0.059114**.
Increments: +1 = 0.839047 − 0.433954 = 0.405093; +2 = 0.250183; +3 = 0.093039; +4 = 0.031618. Σ = **0.779933**; + residual 0.059114 = 0.839047 ✓.

**Two adopted adjustments.**
1. **Residual 0.053** (curve implies 0.059114; ratio **held at 0.90** ⇒ 0.059114 × 0.90 = 0.053203 ⇒ **0.053**). *Below the curve:* the series demonstrably self-heals for values and never revises down — 12-05 re-covered unchanged, `outdated_INSP_reports.csv` shows 5 supersessions and **none in 71 days**, and this round adds a direct check that all seven daily "new today" figures reconcile exactly to the cumulative differences (§1). *Held at 0.90, not tightened:* that new evidence bears on the absence of *silent downward revision*, not on eventual *completeness*; and the **11-02 row still has not healed at 43 days**, 10-07/10-08 are permanent, and 128 dumpless days of material are ageing.
   Rescale Σlate to 0.839 − 0.053 = 0.786: factor 0.786/0.779933 = 1.007779 ⇒ +1 = 0.408244, +2 = 0.252129, +3 = 0.093763, +4 = 0.031864 (Σ = 0.786000 ✓).
2. **Shave +1 by 2.0%** (0.008165), loading +0.004458 / +0.002286 / +0.001421 onto +2/+3/+4 (the same 0.546 / 0.280 / 0.174 split used in previous rounds). *For the shave:* the curve-based +1 has over-predicted in every prior run of the chain. *Reduced from last round's 2.5%:* the cohort week **ends soft** — 12-12 posted +52 cases, a factor of **0.843** against the week's daily mean, where last round the final observed day was a mini-dump at 1.378. A week that ends below trend has done *less* of its own catch-up, so more is genuinely owed to week +1, which argues for a smaller shave.
   ⇒ +1 = 0.400079, +2 = 0.256587, +3 = 0.096049, +4 = 0.033285 (Σ = 0.786000). Rounding to 3 dp with the identity closed:

| cases | +1 (12-20) | +2 (12-27) | +3 (01-03) | +4 (01-10) |
|---|---|---|---|---|
| `late_report_fraction` | **0.400** | **0.257** | **0.096** | **0.033** |
| `still_unreported_fraction` | **0.439** | **0.182** | **0.086** | **0.053** |

Coherence: 0.400 + 0.257 + 0.096 + 0.033 = 0.786; + 0.053 = **0.839** ✓; cumulative 0.839 − 0.400 = 0.439 → 0.182 → 0.086 → 0.053 ✓ (non-increasing ✓).

### Deaths

**Horizon 0, Branch A**: .243×1.000000 = 0.243000; .195×0.995658 = 0.194153; .151×0.991335 = 0.149692; .111×0.987031 = 0.109560; .077×0.982746 = 0.075671; .046×0.978479 = 0.045010; .021×0.974231 = 0.020459. Sum = **0.837545**; /6.909480 = 0.121217 ⇒ **h0_A = 0.878783**.
**Branch B**: 0.195000 + 0.150344 + 0.110038 + 0.076001 + 0.045206 + 0.020548 + 0 = **0.597137**; /6.909480 = 0.086423 ⇒ **h0_B = 0.913577**.
**Blend:** 0.95 × 0.878783 + 0.05 × 0.913577 = 0.834844 + 0.045679 = **h0 = 0.880523**.

**+1** (ages 13…7): 0.576000 + 0.531681 + 0.483771 + 0.435281 + 0.386219 + 0.336597 + 0.285450 = **3.034999**; /6.909480 = 0.439251 ⇒ still **0.560749**.
**+2** (ages 20…14): 0.779000 + 0.755705 + 0.729622 + 0.699805 + 0.668267 + 0.634054 + 0.598178 = **4.864631**; /6.909480 = 0.704052 ⇒ still **0.295948**.
**+3** (ages 27…21): 0.866000 + 0.853279 + 0.839661 + 0.826145 + 0.811748 + 0.795503 + 0.776462 = **5.768798**; /6.909480 = 0.834911 ⇒ still **0.165089**.
**+4** (ages 34…28): 0.902000 + 0.894101 + 0.886253 + 0.877471 + 0.868748 + 0.861062 + 0.850504 = **6.140139**; /6.909480 = 0.888654 ⇒ still **0.111346**.
Increments: +1 = 0.319774, +2 = 0.264801, +3 = 0.130859, +4 = 0.053743; Σ = 0.769177; + 0.111346 = 0.880523 ✓.

**Residual 0.094.** The curve implies 0.111346, which is 1.8835× the cases curve residual (0.059114). The chain's adopted multiple went 1.90× → 1.70×; I adopt **1.78×** ⇒ 1.78 × 0.053 = 0.09434 ⇒ **0.094**.
*Why raise the multiple from 1.70×:* last round cut it because the deaths-specific acceleration had just jumped (CFR ratio 1.285). That jump has **partly unwound** (1.158 this week; death bookings −14.4% Mon–Sat; pending-outcome share −0.30 vs −0.97 points; recovered throughput −37.7%), so less of the deep unobserved death queue should be expected to clear faster than the curve implies. *Why not go all the way back to 1.90×:* the 14-day CFR ratio 1.2165 is still well above the pre-surge band, so some genuine acceleration remains.
Rescale Σlate to 0.881 − 0.094 = 0.787 (factor 0.787/0.769177 = 1.023171): +1 = 0.327183, +2 = 0.270937, +3 = 0.133891, +4 = 0.054988. Shave +1 by the **same relative 2.0%** (0.006544), loading +0.003573/+0.001832/+0.001139 ⇒ +1 = 0.320639, +2 = 0.274510, +3 = 0.135723, +4 = 0.056127 (Σ = 0.787000). Rounding with the identity closed:

| deaths | +1 (12-20) | +2 (12-27) | +3 (01-03) | +4 (01-10) |
|---|---|---|---|---|
| `late_report_fraction` | **0.321** | **0.274** | **0.136** | **0.056** |
| `still_unreported_fraction` | **0.560** | **0.286** | **0.150** | **0.094** |

Coherence: 0.321 + 0.274 + 0.136 + 0.056 = 0.787; + 0.094 = **0.881** ✓; cumulative 0.881 − 0.321 = 0.560 → 0.286 → 0.150 → 0.094 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Publication branch** (one unobserved day, 0.95/0.05). It contributes a small, bounded extra spread to horizon 0 only — the gap between h0_A 0.8367 and h0_B 0.8844 (cases) is 0.048, entered at 5% weight.
- **Third driver: an unmodelled batch release.** 128 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.082 at p95, +0.052 p90, +0.033 p85, +0.020 p80, +0.011 p75, +0.005 p70, +0.002 p65, +0.001 p60, 0 below — marginally larger than last run's, since the gap grew 121 → 128 days) and smaller ones to cases `late_+3` (+0.016 p95, +0.010 p90, +0.005 p85, +0.002 p80, +0.001 p75) and deaths `late_+3` (+0.024 p95, +0.015 p90, +0.008 p85, +0.003 p80).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases and deaths `late_+1` (both *decreasing* in m), cases `late_+2` (slightly non-monotone at the very top: the p90-path value 0.279343 exceeds the p95-path value 0.278428), deaths `late_+2` (peaks near the p60 path) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. Where the sorted median then differs from the median-path value I shift the whole sorted set so the reported median matches the median scenario and the §4 identity is preserved for the medians: **deaths `late_+2` shifted +0.004944** (sorted median 0.269056 → 0.274000). Cases `late_+1`/`+2`/`+3`/`+4` and deaths `late_+1`/`+3`/`+4` sort to medians of exactly 0.400000 / 0.257000 / 0.096000 / 0.033000 / 0.321000 / 0.136000 / 0.056000, so no shift was needed.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ~±0.030 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 8.65, spread **0.74×–1.42×** — the same relative shape as last round (the route span widened slightly, 17.4% → 19.3%, and the case channels now disagree in sign, which argues for not narrowing): p05 6.40, p10 6.89, p15 7.21, p20 7.48, p25 7.70, p30 7.91, p35 8.09, p40 8.28, p45 8.45, **p50 8.65**, p55 8.86, p60 9.07, p65 9.31, p70 9.59, p75 9.91, p80 10.28, p85 10.74, p90 11.37, p95 12.29 days. *(Route placement: residence Mon–Fri 7.80 ≈ p21; residence full-week 8.03 ≈ p33; residence Mon–Sat 8.07 ≈ p34; deficit Mon–Fri 8.57 ≈ p47; deficit Mon–Sat 9.03 ≈ p59; deficit full-week 9.30 ≈ p65. All six inside p21–p65; the retained prior value 8.85 sits at ≈ p55.)*
**For m_d (deaths)**, median 11.25, spread **0.72×–1.46×** — the same relative shape as last round, again deliberately **not** narrowed, because the death signal has now reversed direction twice in three weeks: p05 8.11, p10 8.75, p15 9.17, p20 9.52, p25 9.82, p30 10.10, p35 10.36, p40 10.61, p45 10.92, **p50 11.25**, p55 11.53, p60 11.84, p65 12.19, p70 12.58, p75 13.02, p80 13.55, p85 14.22, p90 15.13, p95 16.43 days. *(Routes: 10.14 ≈ p31, 10.90 ≈ p44, 11.10 ≈ p47, 11.40 ≈ p53, 11.89 ≈ p60, 12.47 ≈ p69 — all inside p31–p69.)*

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at five anchor scales per metric in an earlier run; because the family is the *same* one-parameter time-stretch family (this round's curves are further stretches of the same base), I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the family's interpolated value at the same m). Δ absorbs what changed — new weights, new branch blend — none of which is strongly m-dependent, so a constant shift is the right first-order correction. **Both ladders lie entirely inside the existing anchor range, so no slope extrapolation was needed.**

*Cases.* Family anchors: m = 4.90 (0.717305, 0.186922, 0.072678, 0.047355, 0.040678), 6.70 (0.798406, 0.313322, 0.115478, 0.064556, 0.049278), 8.00 (0.834406, 0.398722, 0.161078, 0.087756, 0.060978), 9.80 (0.867706, 0.499522, 0.234279, 0.120556, 0.082978), 11.80 (0.893706, 0.591522, 0.320279, 0.156556, 0.110978). Segment slopes per day: [4.90,6.70] (0.045056, 0.070222, 0.023778, 0.009556, 0.004778); [6.70,8.00] (0.027692, 0.065692, 0.035077, 0.017846, 0.009000); [8.00,9.80] (0.018500, 0.056000, 0.040667, 0.018222, 0.012222); [9.80,11.80] (0.013000, 0.046000, 0.043000, 0.018000, 0.014000); [11.80,15.30] (0.009000, 0.037000, 0.041500, 0.021500, 0.016500).
Family value at m = 8.65 = 8.00-anchor + 0.65 × the [8.00,9.80] slopes = (0.846431, 0.435122, 0.187512, 0.099600, 0.068922). My exact values at 8.65 (§4): (0.839047, 0.433954, 0.183771, 0.090732, 0.059114) ⇒ **Δ = (−0.007384, −0.001168, −0.003741, −0.008868, −0.009808)**, all negative as expected.
*Deaths.* Family anchors: 6.45 (0.788000, 0.299403, 0.124006, 0.082604, 0.070101), 9.50 (0.863201, 0.480503, 0.225705, 0.129205, 0.093000), 11.80 (0.892101, 0.582602, 0.318204, 0.179306, 0.121601), 14.80 (0.914400, 0.676901, 0.430305, 0.261206, 0.169901), 17.80 (0.927900, 0.742901, 0.526305, 0.348206, 0.226901). Slopes: [6.45,9.50] (0.024656, 0.059377, 0.033344, 0.015279, 0.007508); [9.50,11.80] (0.012565, 0.044391, 0.040217, 0.021783, 0.012435); [11.80,14.80] (0.007433, 0.031433, 0.037367, 0.027300, 0.016100); [14.80,17.80] (0.004500, 0.022000, 0.032000, 0.029000, 0.019000).
Family at m_d = 11.25 = 9.50-anchor + 1.75 × the [9.50,11.80] slopes = (0.885190, 0.558187, 0.296085, 0.167325, 0.114761); my exact values (0.880523, 0.560749, 0.295948, 0.165089, 0.111346) ⇒ **Δ = (−0.004667, +0.002562, −0.000137, −0.002236, −0.003415)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved — they move the exact curve values onto my adopted §4 values): cases h0 **−0.000047**, still_+1 **+0.005046**, +2 **−0.001771**, +3 **−0.004732**, +4 **−0.006114**; deaths h0 **+0.000477**, still_+1 **−0.000749**, +2 **−0.009948**, +3 **−0.015089**, +4 **−0.017346**.
**Combined per-quantity offset applied to every family value** (Δ + §4): cases h0 −0.007431, S1 +0.003878, S2 −0.005512, S3 −0.013600, S4 −0.015922; deaths h0 −0.004190, S1 +0.001813, S2 −0.010085, S3 −0.017325, S4 −0.020761. *Verification at the median:* cases 0.846431 − 0.007431 = 0.839000 ✓, 0.435122 + 0.003878 = 0.439000 ✓, 0.187512 − 0.005512 = 0.182000 ✓, 0.099600 − 0.013600 = 0.086000 ✓, 0.068922 − 0.015922 = 0.053000 ✓; deaths 0.885190 − 0.004190 = 0.881000 ✓, 0.558187 + 0.001813 = 0.560000 ✓, 0.296085 − 0.010085 = 0.286000 ✓, 0.167325 − 0.017325 = 0.150000 ✓, 0.114761 − 0.020761 = 0.094000 ✓.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor f = |p − 50|/45): cases h0 ∓0.017; cases still_+3 ∓0.009; cases still_+4 ∓0.020; cases `late_+1` ±0.015 (shave-size uncertainty); cases `late_+2` ±0.014; cases `late_+4` ±0.009 (capped so p05 stays > 0); deaths h0 ∓0.018; deaths still_+3 ∓0.012; deaths still_+4 ∓0.024; deaths `late_+1` ±0.014; deaths `late_+2` ±0.011; deaths `late_+3` ±0.015; deaths `late_+4` ±0.010. The cases h0 allowance is **slightly larger** than last round's (0.016 → 0.017) because the three case channels now disagree in sign; the `late_+1` allowances are **slightly smaller** because the shave itself is smaller (2.0% vs 2.5%). `still_+1` and `still_+2` get no extra widening: the m-ladder alone already spans 0.296–0.614 and 0.103–0.335 (cases) and 0.400–0.715 and 0.169–0.472 (deaths). Cases `late_+3` gets no symmetric widening (its asymmetric batch allowance carries the tail), matching previous rounds' treatment.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.760–0.908** (width 0.148, against the prior's 0.141 — **widened**, because the case channels disagree in sign); still_+1 0.296–0.614; still_+4 0.012–0.123. Deaths: h0 **0.807–0.936** (width 0.129, against the prior's 0.131 — essentially unchanged); still_+1 0.400–0.715; still_+4 0.038–0.204.

---

## 6. Scoring the prior (`2026-12-08`) and what I changed

The prior forecast the **w/e 12-06 cohort** from an anchor at 12-05, with 12-06 unobserved. Its headline (0.843 of that cohort's eventual cases unreported at 12-06) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries. Week +1 of that cohort (w/e 12-13) is now 6/7 observed.

1. **Its Sunday extrapolation was materially too low — the clearest scoring miss.** It predicted Sunday 12-06 at **56 cases / 30 deaths** (ratios 0.143 / 0.1196, deliberately shaded down from the five-week means); the realised Sunday was **82 / 52** (ratios 0.2092 / 0.2080), so the week totals were 474 / 302 against the predicted 448 / 280 (cases +5.8%, deaths +7.9%). **Change:** the Sunday ratio is now the **unshaded six-week mean** (0.1621 / 0.1344), and §3.4 explicitly flags that the full-week deficit route is biased upward by any Sunday under-call.
2. **Its m = 8.85 was slightly high.** This week's six routes land 7.80–9.30 and resolve to 8.65; 8.85 sits at ≈ p55 of the new ladder, so the prior's central estimate remains well inside the inner band. **Change:** m 8.85 → **8.65** (−2.3%), from the Mon–Sat / full-week route midpoints.
3. **Its central death judgement — "the death signal may be a one-week pulse or an attribution batch, so pass through only ~70%" — was right, and is the main thing to carry forward.** It declined to take the full route move down to ≈10.74 and adopted 11.05. The surge did not persist: the Mon–Sat incremental-CFR ratio fell 1.285 → **1.158** and death bookings fell 14.4%. Had it taken the full move, m_d would now need a larger correction. **Change:** the partial-pass-through heuristic is **kept for deaths**, now applied in the opposite direction: m_d 11.05 → **11.25** (70% of the +0.27 d route move), gap 2.20 → **2.60 d**, residual multiple **1.70× → 1.78×**.
4. **Its r = 0.98 was almost exactly right.** Realised case channels average 0.9829 (0.907 full-week, 0.944 Mon–Sat, 1.053 Mon–Fri, 1.027 trailing-7). **Change:** r 0.98 → **0.97**, a hair lower because a *shortening* delay curve inflates bookings relative to incidence.
5. **Its stock reading needed updating.** It concluded the suspect stock had "stabilised at the post-collapse level" (−0.3% Mon–Fri). The realised w/e 12-06 mean was 1116.43 (its estimate: ≈1129, a 1.1% over-call) and the current week is ≈1055 — two consecutive ≈5–6% declines. **Change:** the channel is re-read as **gently declining**, which (with a flat clearance rate) is the main reason m moves down rather than up.
6. **Its residual-ratio hold at 0.90 stands.** Accrual improved (seven days in seven vs six), the anchor lag held at 3 days, forward-only accrual held for a fifth round, and a **new** check (all seven daily "new today" cells reconcile exactly to the cumulative differences, §1) confirms no silent revision. But none of that bears on eventual completeness. **Change:** ratio **held at 0.90** (cases residual 0.055 → 0.053, purely because the curve residual fell).
7. **Its +1 shave of 2.5% rested on a week that ended on a mini-dump (12-05, factor 1.378).** This week ends soft (12-12, factor 0.843). **Change:** shave reduced to **2.0%**.
8. **Its "11-02 will never heal" reclassification held.** The row is still absent at 43 days. **Change: none** — it continues to cap the asymptotes, both of which are **held** (0.966 / 0.940).
9. **Its curve-tabulation slippage for deaths (adopted 11.05, tabulated 10.98) is now removed.** **Change:** this round's deaths rescale starts from the *tabulated* median (factor 10.98/11.25 = 0.976), giving a tabulated median of 11.26 against a target of 11.25.
10. **Its implied-count trickle arithmetic can now be recomputed.** It put the cases backfill trickle at 53.3/day for w/e 12-06; recomputed on realised data (booked 474, true ≈ 474/0.966 = 490.7, its h0 0.843 ⇒ on-time 77) it was **56.7/day** — a 6.4% under-call, traceable entirely to the Sunday miss in point 1. The deaths equivalent was 35.1/day predicted against **37.6/day** recomputed (−6.6%), same cause.
11. **No reconciliation batch landed, and the dumpless gap grew 121 → 128 days.** **Change:** batch right-tail allowances marginally enlarged again.

**Changes made as a result.** (i) Sunday ratio un-shaded to the six-week mean after the 12-06 under-call; (ii) m 8.85 → **8.65** on a shrinking queue at flat clearance; (iii) m_d 11.05 → **11.25** at ≈70% pass-through, gap 2.20 → **2.60 d**, on the partial unwind of the death pulse; (iv) r 0.98 → **0.97**; (v) both asymptotes **held** (0.966 / 0.940) — the 11-02 row still pins them; (vi) residual ratio **held at 0.90** (cases residual 0.053) and the deaths multiple raised **1.70× → 1.78×** (0.094); (vii) the +1 shave reduced **2.5% → 2.0%** because the week ends soft; (viii) **cases intervals widened** (sign-conflicting channels), deaths intervals held; (ix) batch allowances marginally enlarged (121 → 128 dumpless days); (x) the deaths curve rescale re-based on the tabulated median to stop slippage accumulating.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 430/0.966 = **445.1**. *Propagated route:* w/e 12-06 booked 474 at asymptote 0.966 ⇒ true ≈ 490.7; × r = 0.97 ⇒ **476.0**. The two disagree by 6.9% (last round 5.0%) — the gap is the case deceleration. Adopt the midpoint **≈ 460 true cases** in 12-07…12-13 (roughly 395–535).
*Deaths, direct:* 243/0.940 = **258.5**; *propagated:* 302/0.940 = 321.3 × 0.97 = **311.6**. These disagree by **20.5%** (last round 14.3%) — the arithmetic form of the surge-then-lull in death bookings, and a reason to treat the death counts below as softer than the case counts. Adopt **≈ 285** (roughly 240–335).
**Implied arrivals (medians × cohort).** Cases — not yet reported at 12-13 ≈ 0.839 × 460 = **386**; arriving in week +1 ≈ 184, +2 ≈ 118, +3 ≈ 44, +4 ≈ 15; still outstanding after four weeks ≈ **24**. Deaths — ≈ 0.881 × 285 = **251** outstanding at 12-13; +1 ≈ 91, +2 ≈ 78, +3 ≈ 39, +4 ≈ 16; ≈ **27** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.839) × 460 = **74** cases, so of the ≈**430** booked during 12-07…12-13, ≈ **356 (83%) were late reports for earlier cohorts** = **50.9/day**. The same statistic for w/e 12-06 recomputed on realised data (booked 474, true ≈ 490.7, prior h0 0.843 ⇒ on-time 77) is 397/7 = **56.7/day**. The case backfill stream is **down 10.2%**. For deaths: on-time = (1 − 0.881) × 285 = **34**, so of ≈243 booked, ≈ **209 (86%)** were late reports for earlier cohorts = **29.9/day**, against (booked 302, true ≈ 321.3, prior h0 0.878 ⇒ on-time 39) 263/7 = **37.6/day** — **down 20.5%**. **Both streams fell together this week**, after moving in opposite directions last week; the death stream fell twice as fast, which is the clearest single statement of the post-surge lull.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so R_d rises mechanically whenever death bookings fall, independent of attribution timing (§3.5).
(ii) **Incidence change vs reporting speed cannot be separated — still the dominant uncertainty.** This round the case channels even disagree in sign (Mon–Sat −5.6% vs Mon–Fri +5.3% vs trailing-7 +2.7%), so neither a turn nor a pipeline change is cleanly identified. I split the difference by nudging r down (0.97) *and* m down (8.65) only slightly, rather than loading the move onto either. Only an onset-dated curve would settle it, and there is none.
(iii) **Attribution timing cannot be separated from true mortality, nor a curve shift from a batch.** The CFR ratio's path 1.055 → 1.285 → 1.158 reads as a batch superimposed on a genuinely elevated catch-up (14-day ratio 1.2165), but a true mortality oscillation would look the same. This is why the deaths pass-through is only ~70% and why the deaths intervals are not narrowed despite a route span that is, if anything, wider.
(iv) **Testing / detection scale-up still cannot be measured directly.** No test-count, lab-capacity or turnaround series exists in the repo. The gentle stock decline at a flat clearance rate is consistent with either a shrinking detection net or a genuinely smaller suspect pool, and the aggregates cannot separate them.
(v) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 128-dumpless-day count.
(vi) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**133 days**), `national_cumulative_suspected_deaths` at 07-11 (**157 days**). The suspects-in-isolation stock is the only window onto pending confirmations.
(vii) **No epi-week completeness flag exists** in the repo, so the "flagged incomplete epi week" signal named in the brief cannot be used; right-truncation is assessed only from observed-day coverage (6/7 this round) plus the Sunday extrapolation of §3.1.
(viii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are an earlier run's exactly-computed family table shifted by a constant Δ, rather than nineteen fresh full-table evaluations. Δ is pinned to my own exact median computation, so the median row is exact; no slope extrapolation was required (both ladders lie inside the anchor range), so the far-tail approximation error is ≲0.004, far inside the quoted intervals.
(ix) **The Sunday extrapolation** (60 cases, 29 deaths) is an estimate carrying ≈14.0% / 11.9% of each week total, and last round's equivalent was 32% too low for cases. Every structural conclusion is restated on estimate-free Mon–Sat and Mon–Fri windows; where those disagree with the full-week figure (notably the Mon–Fri case ratio 1.053 vs full-week 0.907) both are shown and the adopted value sits between them.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.400+0.257+0.096+0.033 = 0.786, +0.053 = 0.839 = h0; deaths 0.321+0.274+0.136+0.056 = 0.787, +0.094 = 0.881 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.760/0.296/0.103/0.039/0.012, p25 0.809/0.383/0.145/0.064/0.031, p50 0.839/0.439/0.182/0.086/0.053, p75 0.871/0.508/0.233/0.114/0.080, p95 0.908/0.614/0.335/0.162/0.123; deaths p05 0.807/0.400/0.169/0.079/0.038, p25 0.853/0.497/0.228/0.112/0.063, p50 0.881/0.560/0.286/0.150/0.094, p75 0.907/0.623/0.354/0.202/0.134, p95 0.936/0.715/0.472/0.303/0.204); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §5 ladder and the §5 offsets; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata JSON, or `outdated_INSP_reports.csv`.
