# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-10-20 · **information cutoff** 2026-10-20T00:00:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-10-20.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series. Rows now run through **2026-10-18**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — provenance of the newest points. **The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) refreshed this run** (`downloaded_this_run: true`, `used_local_cache: false`, latest 2026-10-16 = 9415 cases / 4536 deaths / 2522 recovered / 916 in isolation). 10-17 and 10-18 come from the INSP SitRep fallback (N°156, N°157). The `github_parser_conflicts` block records a **SitRep N°150 dated 2026-10-11** (cases 9066) — this is the direct evidence that last run's "no 10-11 report" branch was wrong (§6).
3. `data/processed/outdated_INSP_reports.csv` — 5 rows, newest `moved_at` **2026-10-05**. **No report has been superseded in the last 15 days**, so there is no formal downward-revision event in the current window; all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-10-13.csv` and `reasoning/2026-10-13_future-underreporting.md` — the prior for this task (scored in §6; its curve tables are reused as the base shape that I rescale, not copied as answers).
5. Calibration constants inherited through the run chain (`reasoning/2026-09-15`, `2026-09-29`, `2026-10-06`, `2026-10-13` future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), both calibrated on the 2026-08-25 run (median 4.6 d at R = 9.836; death median 6.7 d at R_d = 18.34).

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator exists anywhere in `data/processed/`. See §7 for what that forecloses. Nothing outside population-level surveillance aggregates was used; no operational, clinical or laboratory-method material was read or relied on. `data/processed/uganda/` was not used (DRC only is in scope). No source read here disagrees with the reference series.

---

## 2. Frame

- **anchor_date = 2026-10-18** — latest date on or before the cutoff with a reported cumulative confirmed figure. **anchors: cases 9552, deaths 4602** (also recovered 2550, suspects in isolation 937).
- **current_week_ending = 2026-10-18** (latest Sunday ≤ forecast_date 2026-10-20).
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-10-12 … 2026-10-18** that will eventually be reported as confirmed. Index cohort days i = 0 (10-12) … 6 (10-18).
- Horizons: 0 = reported by 10-18; +1 = 2026-10-25, +2 = 2026-11-01, +3 = 2026-11-08, +4 = 2026-11-15.
- **No branch this run.** `anchor_date` **equals** `current_week_ending`: the series reports on every one of the seven cohort days and the week does not extend past the anchor. Last run and the two before it carried a 0.60/0.40 (or 0.85/0.15) branch over "does a report exist for the final cohort day"; here that uncertainty is zero. This is the single biggest structural difference from the prior and it is why the horizon-0 interval narrows (§5).
- **Age geometry.** At 10-18, cohort day i has age a_i = 6 − i (6, 5, 4, 3, 2, 1, 0). By the end of week +k, age = 6 + 7k − i, i.e. ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (all arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid — a fully observed week, no extrapolation

Cumulative confirmed read directly off the CSV. **The 10-03 row, absent a week ago, is now present (8544 / 4114)**, so the w/e 10-04 figures no longer need interpolation; and the 10-11 row is present (9066 / 4381).

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 09-13 | 7258 | 572 | 3510 | 284 |
| 09-20 | 7733 | 475 | 3732 | 222 |
| 09-27 | 8116 | 383 | 3924 | 192 |
| 10-04 | 8603 | 487 | 4148 | 224 |
| 10-11 | 9066 | **463** | 4381 | **233** |
| **10-18 (current)** | **9552** | **486** | **4602** | **221** |

**Daily increments inside the cohort week** (cases): 10-12 +78, 10-13 +68, 10-14 +65, 10-15 +71, 10-16 +67, 10-17 **+40**, 10-18 **+97**. Sum 78+68+65+71+67+40+97 = **486** ✓ (= 9552 − 9066). Deaths: +29, +31, +37, +32, +26, **+25**, **+41** = **221** ✓.
The 10-17/10-18 pair sums to 137 over two days = 68.5/day, against a Mon–Fri mean of (78+68+65+71+67)/5 = 349/5 = **69.8**/day. So the Saturday dip and Sunday spike are a **publication shuffle, not a dump**: nothing in the week exceeds the running rate once paired.

**Booked week-over-week ratio:** cases 486/463 = **1.0497**; deaths 221/233 = **0.9485**. Because the whole week is observed, both are exact — **this run contains no weekday correction and no interpolation anywhere in its arithmetic**, unlike each of the last three runs.

**Matched trailing-7-day windows, C(D) − C(D−7):** cases 10-11 **463**, 10-12 **479**, 10-13 **484**, 10-16 **501**, 10-17 **477**, 10-18 **486** (10-14 and 10-15 not computable because C(10-07) and C(10-08) are blank). Deaths: 10-11 **233**, 10-12 **232**, 10-13 **236**, 10-16 **221**, 10-17 **225**, 10-18 **221**.
⇒ **Case bookings drifted up about 5% across the week; death bookings drifted down about 5%.** That divergence is the central new signal this run.

**Dumps.** Largest single-day case step in the cohort week is +97 (10-18) against a 69.4/day weekly mean — a factor 1.40, far below the measured reconciliation batches in the inherited inventory (07-22: +369 cases/+236 deaths; 08-09: +172/+95). **No reconciliation dump this week.** Days since 08-09: 22 (Aug) + 30 (Sep) + 18 (Oct) = **70 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore stays in the right tail of the +2/+3 distributions (§5), but nothing in the observed week is one.

### 3.2 Backlog depth — the suspects-in-isolation stock

7-day means of `national_suspected_cases_in_isolation`, read off the CSV (all seven days observed in every week below):

- **w/e 10-04**: 759+851+842+869+846+824+896 = 5887 ⇒ /7 = **841.00**
- **w/e 10-11**: 890+1066+980+950+946+945+895 = 6672 ⇒ /7 = **953.14**
- **w/e 10-18 (current)**: 899+903+924+916+916+925+937 = 6420 ⇒ /7 = **917.14**

Sequence 841.0 → 953.1 → **917.1 (−3.8%)**. The record single-day value **1066 on 10-06** has now rolled out of the window; excluding it, the w/e 10-11 mean over the other six days is (6672 − 1066)/6 = 5606/6 = **934.3**, against which the current week is only **−1.8%**. Either way the stock has stopped growing. *(Within the current week the stock drifts up 899 → 937, +38 = +4.2%, which is why I do not read this as outright draining.)*

**Clearance rate** (confirmations/day ÷ stock): (487/7)/841.00 = 69.571/841.00 = **0.08273** (w/e 10-04) → (463/7)/953.14 = 66.143/953.14 = **0.06940** → (486/7)/917.14 = 69.429/917.14 = **0.07570** (**+9.1%** week over week; still −8.5% below w/e 10-04).
**Implied case residence time** R = stock ÷ confirmations/day: 841.00/69.571 = **12.088** → 953.14/66.143 = **14.410** → 917.14/69.429 = **13.210 d** (**−8.3%**). *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day: 841.00/32.000 = **26.281** → 953.14/33.286 = **28.635** → 917.14/31.571 = **29.050 d** (**+1.4%**).

⇒ **The case pipeline sped up this week; the death pipeline did not.** Note the death proxy borrows a case-side stock, so its rise is driven mainly by deaths/day falling (33.29 → 31.57), not by a deeper queue — the two deaths routes in §3.5 are therefore *not* independent, and I say so there.

**Is the inflow still rising?** inflow ≈ Δstock/day + confirmations (+ discards). Mean route: w/e 10-11 (953.14 − 841.00)/7 = +16.02 + 66.14 = **82.2**/day; current (917.14 − 953.14)/7 = −5.14 + 69.43 = **64.3**/day (−21.8%). Endpoint route: stock 10-04 896 → 10-11 895 gives −0.14 + 66.14 = **66.0**/day; 10-11 895 → 10-18 937 gives +6.00 + 69.43 = **75.4**/day (+14%). The two routes disagree in sign, entirely because of the 10-06 outlier. **Honest reading: inflow is flat to modestly up, and the "queue widening at both ends" call I made last week is not supported by the completed week.**

**Outcome-side corroboration.** Recovered throughput: 147/7 = **21.0**/day (w/e 10-04) → 154/7 = **22.0** (w/e 10-11) → 161/7 = **23.0**/day (current) — a **series high and rising three weeks running**. That is a pipeline processing *faster*, and it is the cleanest independent contradiction of last week's "strained pipeline" reading.
Pending-outcome reservoir (cases − deaths − recovered): 8603−4148−2235 = 2220 (25.81%) → 9066−4381−2389 = 2296 (25.33%) → 9552−4602−2550 = **2400 (25.12%)**: still growing in level, share still drifting down.
**CFR checks.** Crude: 4148/8603 = 0.48216 → 4381/9066 = 0.48324 → 4602/9552 = **0.48179** — flat, no lethality or case-mix signal. **Incremental CFR ÷ cumulative CFR**: w/e 10-11 (233/463)/0.48324 = 0.50324/0.48324 = **1.0414**; current (221/486)/0.48179 = 0.45473/0.48179 = **0.9438**. **A reversal of 9.4 points in one week: deaths were booked faster than cases last week and markedly slower this week.** This is the only *direct* case-vs-death delay signal available and it drives the widened case–death curve gap (§3.5).

### 3.3 Growth factor for the cohort weights

Four channels for the weekly incidence ratio r: booked cases ratio **1.0497**; trailing-7 drifting up (463 → 486); deaths bookings **0.9485**; inflow proxy ambiguous (−22% mean route / +14% endpoint route). Because bookings **over**-state incidence when the delay curve is *shortening* — and §3.2 says it shortened — I resolve below the booked ratio to **r = 1.00/week** (flat), 90% range 0.85–1.18.
g = r^(1/7) = **1.000000**, so the cohort weights w_i = g^i are all **1.000** and **Σw = 7**. With r this close to 1 the weights do no work; sensitivity over the whole 0.85–1.18 range moves the headline by under 0.003, which is why I do not carry r into the interval construction.

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677): R = 13.210 ⇒ m = 0.4677 × 13.210 = **6.178 d**.
- *Deficit route*: at last week's adopted curve (m = 6.80, E[d] = 8.43, E/m = 1.2398) and r = 1.00, expected bookings = 463 × 1.00 = 463 against **486** observed ⇒ **surplus 23** at I ≈ 69/day ⇒ ΔE ≈ −23/69 = **−0.333 d** ⇒ E ≈ 8.43 − 0.33 = 8.10 ⇒ m ≈ 8.10/1.2398 = **6.53 d**.

The two routes agree within a factor 1.057 (last week they disagreed by 1.19, the week before by more). I adopt **median m = 6.35 days** (prior 6.80, **−6.6%**), essentially the midpoint 6.355.
*Why shorten:* clearance +9.1%, residence −8.3%, isolation stock off its peak, recovered throughput at a series high and rising for three weeks, all seven cohort days published, and the GitHub mirror refreshed this run rather than four days stale. Five aggregates agreeing in direction.
*Why not shorten further:* the stock is still 9.1% above the w/e 10-04 level and residence still above its 12.09 d, the stock drifts up **within** the current week (899 → 937), and 70 dumpless days of material are ageing somewhere.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted curve in time by 6.35/6.80 = 0.933824, i.e. F_stretch(d) = F_old(1.070866 d), then multiply by 0.962/0.958 = 1.004175 to move the asymptote from 0.958 to **0.962**. Worked example, d = 3: 3 × 1.070866 = 3.212598 ⇒ F_old interpolates .190 + 0.212598 × (.270 − .190) = .190 + .017008 = .20701; × 1.004175 = **.208**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .067 | .130 | .208 | .295 | .385 | .472 |

continuing .552 .622 .682 .733 .775 .809 .837 (d = 7…13); .859 .876 .890 .902 .912 .919 .926 (14…20); .931 .936 .939 .943 .946 .949 .950 (21…27); .952 .952 .953 .954 .956 .957 .958 (28…34); asymptote **0.962**.
Median check: F(6) = .472, F(7) = .552 ⇒ 6 + (0.500 − 0.472)/0.080 = 6 + 0.35 = **6.35 d** ✓. E[d] ≈ 8.43 × (6.35/6.80) = **7.87 d**; E/m = 7.87/6.35 = 1.2394 ✓ consistent with the 1.2398 constant.
*Asymptote raised 0.958 → 0.962 because* the series demonstrably self-heals: the 10-03 row, missing when I wrote last week's file, is now populated (8544/4114) and matches the interpolation I used then to within 0.25% on cases and **exactly** on deaths. *Not raised further because* 10-07 and 10-08 are **still** blank for cases/deaths after 10–11 days, so some rows never heal.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653): R_d = 29.050 ⇒ m_d = 0.3653 × 29.050 = **10.612 d**.
- *Deficit route*: at the prior curve (m_d = 9.80, E_d = 11.8, E_d/m_d = 1.2041) and r_d = 1.00, expected = 233 × 1.00 = 233 against **221** observed ⇒ shortfall **12** at I_d ≈ 31.6/day ⇒ ΔE_d ≈ +12/31.6 = **+0.380 d** ⇒ E_d ≈ 12.18 ⇒ m_d = 12.18/1.2041 = **10.12 d**.

I adopt **median m_d = 10.30 days** (prior 9.80, **+5.1%**), below the midpoint 10.365 and leaning to the deficit route.
*Judgement call, stated plainly:* the two routes agree to within a factor 1.048, but they are **not independent this week** — both are driven by the same fall in booked deaths (233 → 221), because R_d uses a case-side stock as its numerator and the deaths/day figure as its denominator. The deficit route is the cleaner statement of that same fact, so I weight it slightly more. I use r_d = 1.00 (not the booked 0.9485) because true death occurrence should track case occurrence; reading the booked fall as a delay signal rather than an incidence signal is exactly what the deficit route is for.
⇒ **case–death curve gap 10.30 − 6.35 = 3.95 d** (last week 3.00 d). The widening is supported directly by the incremental-CFR-ratio reversal 1.0414 → **0.9438** (§3.2) and by the divergence of the trailing-7 windows (cases +5%, deaths −5%).

F_d(d) = prior F_d rescaled in time by 10.30/9.80 = 1.051020, i.e. F_d_stretch(d) = F_d_old(0.951456 d), then × 0.932/0.928 = 1.004310, asymptote **0.932**:
.021 .048 .079 .118 .163 .215 .270 (d = 0…6); .326 .382 .435 .487 .536 .580 .620 (7…13); .657 .691 .721 .748 .771 .791 .808 (14…20); .821 .834 .844 .854 .863 .870 .876 (21…27); .881 .886 .890 .895 .899 .902 .905 (28…34).
Median check: F_d(10) = .487, F_d(11) = .536 ⇒ 10 + (0.500 − 0.487)/0.049 = 10 + 0.27 = **10.27 d** ✓. E_d ≈ 11.8 × (10.30/9.80) = **12.40 d**.

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with all w_i = 1 and Σw = 7 (§3.3), so every figure below is a plain mean of seven F values.

### Cases
**Horizon 0** (ages 6,5,4,3,2,1,0): .472 + .385 + .295 + .208 + .130 + .067 + .022 = **1.579**; /7 = 0.225571 ⇒ h0 = **0.774429**.
**+1** (ages 13…7): .837 + .809 + .775 + .733 + .682 + .622 + .552 = **5.010**; /7 = 0.715714 ⇒ still **0.284286**.
**+2** (ages 20…14): .926 + .919 + .912 + .902 + .890 + .876 + .859 = **6.284**; /7 = 0.897714 ⇒ still **0.102286**.
**+3** (ages 27…21): .950 + .949 + .946 + .943 + .939 + .936 + .931 = **6.594**; /7 = 0.942000 ⇒ still **0.058000**.
**+4** (ages 34…28): .958 + .957 + .956 + .954 + .953 + .952 + .952 = **6.682**; /7 = 0.954571 ⇒ still **0.045429**.
Increments: +1 = 0.774429 − 0.284286 = 0.490143; +2 = 0.182000; +3 = 0.044286; +4 = 0.012571. Σ = 0.729000; + residual 0.045429 = 0.774429 ✓.

**Two adopted adjustments.**
1. **Residual 0.042** (curve implies 0.0454; prior adopted 0.048). *Below the curve (ratio 0.925):* the series self-heals — 10-03 is now filled, matching last week's interpolation exactly on deaths; INSP has never revised down (`outdated_INSP_reports.csv` records only 5 supersessions, none since 10-05), so all correction arrives as forward additions. *Below last week's 0.048:* the publication channel was complete on all seven cohort days and the mirror refreshed this run, where last week two cohort days were unparsed and the mirror was four days stale. *Not lower still:* 70 dumpless days, 10-07/10-08 permanently blank, suspect channels dark (cumulative suspected cases frozen at 08-04 = **75 days**; suspected deaths at 07-11 = **99 days**).
   Rescale Σlate to 0.774 − 0.042 = 0.732: factor 0.732/0.729000 = 1.004115 ⇒ +1 = 0.492160, +2 = 0.182749, +3 = 0.044468, +4 = 0.012623.
2. **Shave +1 by 3.5%** (0.017226), loading +0.0095 / +0.0052 / +0.0025 onto +2/+3/+4. *For the shave:* the curve-based +1 has over-predicted in every prior run. *Smaller than last run's 5.0%:* the pipeline is shortening rather than lengthening and the publication channel is complete, so the usual reason for near-term slippage is weaker. This is a judgement call resting on the five §3.4 aggregates.

| cases | +1 (10-25) | +2 (11-01) | +3 (11-08) | +4 (11-15) |
|---|---|---|---|---|
| `late_report_fraction` | **0.475** | **0.192** | **0.050** | **0.015** |
| `still_unreported_fraction` | **0.299** | **0.107** | **0.057** | **0.042** |

Coherence: 0.475 + 0.192 + 0.050 + 0.015 = 0.732; + 0.042 = **0.774** ✓; cumulative 0.774 − 0.475 = 0.299 → 0.107 → 0.057 → 0.042 ✓ (non-increasing ✓).

### Deaths
**Horizon 0**: .270 + .215 + .163 + .118 + .079 + .048 + .021 = **0.914**; /7 = 0.130571 ⇒ h0 = **0.869429**.
**+1**: .620 + .580 + .536 + .487 + .435 + .382 + .326 = **3.366**; /7 = 0.480857 ⇒ still **0.519143**.
**+2**: .808 + .791 + .771 + .748 + .721 + .691 + .657 = **5.187**; /7 = 0.741000 ⇒ still **0.259000**.
**+3**: .876 + .870 + .863 + .854 + .844 + .834 + .821 = **5.962**; /7 = 0.851714 ⇒ still **0.148286**.
**+4**: .905 + .902 + .899 + .895 + .890 + .886 + .881 = **6.258**; /7 = 0.894000 ⇒ still **0.106000**.
Increments: +1 = 0.350286, +2 = 0.260143, +3 = 0.110714, +4 = 0.042286; Σ = 0.763429; + 0.106000 = 0.869429 ✓.

**Residual 0.079.** The curve implies 0.1060 (2.33× the cases curve residual). I set the adopted deaths residual at **1.88×** the adopted cases residual (0.042), up from last run's 1.79×, because the death curve lengthened relative to cases this week (gap 3.00 → 3.95 d; incremental-CFR ratio 1.0414 → 0.9438). It stays well below the curve value for the same self-healing reasons as cases. The level it keeps reflects the deeper unobserved death queue: suspected deaths dark **99 days**, and **2400** confirmed cases carried no recorded outcome at 10-18 (up from 2296 at 10-11).
Rescale Σlate to 0.869 − 0.079 = 0.790 (factor 0.790/0.763429 = 1.034806): +1 = 0.362477, +2 = 0.269199, +3 = 0.114569, +4 = 0.043758. Shave +1 by the **same relative 3.5%** (0.012687), loading +0.0070/+0.0038/+0.0019.

| deaths | +1 (10-25) | +2 (11-01) | +3 (11-08) | +4 (11-15) |
|---|---|---|---|---|
| `late_report_fraction` | **0.350** | **0.276** | **0.118** | **0.046** |
| `still_unreported_fraction` | **0.519** | **0.243** | **0.125** | **0.079** |

Coherence: 0.350 + 0.276 + 0.118 + 0.046 = 0.790; + 0.079 = **0.869** ✓; cumulative 0.869 − 0.350 = 0.519 → 0.243 → 0.125 → 0.079 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus two weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Third driver: an unmodelled batch release.** 70 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to the deaths `late_+2`** row (+0.058 at p95, tapering to +0.002 at p60) and rely on the m-driver's own right tail for the cases rows, which are monotone increasing in m and already carry an upper tail.
- **There is no branch driver this run** (§2), which is the main reason the h0 intervals are narrower than the prior's.
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — this happens for cases `late_+1`, deaths `late_+1` (both *decreasing* in m) and deaths `late_+2` (which peaks near the median m_d) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. For deaths `late_+2` the sorted median (0.2692) sits below the median-path value (0.2760); I shift the whole sorted set by +0.0068 so the reported median matches the median scenario and the §4 identity is preserved for the medians, and state here that this is a deliberate re-centring.

**Percentile ladder for m (cases)**, median 6.35, spread 0.756×–1.449× (tightened from the prior's 0.68×–1.59× because the branch is gone and the two routes agree within 1.057×): p05 4.80, p10 5.15, p15 5.42, p20 5.60, p25 5.78, p30 5.92, p35 6.06, p40 6.16, p45 6.26, **p50 6.35**, p55 6.45, p60 6.57, p65 6.71, p70 6.88, p75 7.08, p80 7.36, p85 7.74, p90 8.30, p95 9.20 days.
**For m_d (deaths)**, median 10.30, spread 0.699×–1.519× — deliberately wider in relative terms than cases, because the two death routes are not independent (§3.5) and the suspected-deaths channel is 99 days dark: p05 7.20, p10 7.95, p15 8.40, p20 8.75, p25 9.05, p30 9.30, p35 9.55, p40 9.75, p45 10.00, **p50 10.30**, p55 10.55, p60 10.80, p65 11.10, p70 11.45, p75 11.85, p80 12.35, p85 13.00, p90 13.90, p95 15.65 days.

**Evaluation.** Rather than tabulate 19 full curves, each quantity was computed exactly at four anchor scales per metric (building the full stretched F table at each, exactly as in §3.4/§3.5) and interpolated piecewise-linearly in m, then offset by the fixed §4 adjustments, which apply identically on every path and so preserve the identities:

*Cases anchors* (Σw = 7 throughout):

| m | h0 | still+1 | still+2 | still+3 | still+4 |
|---|---|---|---|---|---|
| 4.60 | 0.6823 | 0.1633 | 0.0608 | 0.0433 | 0.0385 |
| **6.35** | **0.7744** | **0.2843** | **0.1023** | **0.0580** | **0.0454** |
| 7.80 | 0.8208 | 0.3816 | 0.1505 | 0.0786 | 0.0541 |
| 9.50 | 0.8564 | 0.4801 | 0.2183 | 0.1114 | 0.0710 |

Fixed offsets to the adopted medians: h0 −0.0004 (≈0), still_+1 **+0.0147**, +2 **+0.0047**, +3 **−0.0010**, +4 **−0.0034**.

*Deaths anchors*:

| m_d | h0 | still+1 | still+2 | still+3 | still+4 |
|---|---|---|---|---|---|
| 7.20 | 0.8037 | 0.3462 | 0.1479 | 0.0959 | 0.0847 |
| 8.75 | 0.8428 | 0.4400 | 0.1994 | 0.1189 | 0.0911 |
| **10.30** | **0.8694** | **0.5191** | **0.2590** | **0.1483** | **0.1060** |
| 13.00 | 0.8986 | 0.6243 | 0.3661 | 0.2129 | 0.1425 |

Fixed offsets: h0 ≈0, still_+1 ≈0, +2 **−0.0160**, +3 **−0.0233**, +4 **−0.0270**. Above m_d = 13.00 I extrapolate with decayed slopes (h0 0.0075/d, S1 0.030, S2 0.038, S3 0.024, S4 0.014 per day) because h0 saturates toward ~0.93.

On top of the m-driven spread each row gets a small symmetric **shape/residual widening** (largest where the one-parameter family is least able to represent genuine uncertainty): cases h0 ∓0.008 at p05/p95 tapering to 0 at p35/p65; cases still_+4 ∓0.018 at p05/p95; deaths still_+4 ∓0.022; deaths h0 ∓0.011; cases/deaths `late_+1` ±0.018/±0.016 at p05/p95 for shave-size uncertainty; plus the asymmetric batch allowance on deaths `late_+2` noted above.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.685–0.858** (width 0.173, against the prior's 0.199); still_+1 0.180–0.489; still_+4 0.018–0.083. Deaths: h0 **0.793–0.929** (width 0.136, against the prior's 0.139); still_+1 0.330–0.720; still_+4 0.036–0.175. The downside for cases remains live (a fast-catch-up world at m ≈ 4.8 d) because the recovered-throughput series high could mean the lab/reporting channel is genuinely catching up; the upside for deaths is wider because attribution lag is the least observable quantity in the file.

---

## 6. Scoring the prior (`2026-10-13`) and what I changed

The prior forecast the **w/e 10-11 cohort** from an anchor at 10-10. Its headline (0.829 of that cohort unreported at 10-11) cannot be checked directly, because no onset-dated series exists; the checks are indirect, through the realised increments and auxiliaries.

1. **Its branch call was wrong — the only clean miss.** It put **0.60** on "no 10-11 SitRep exists" and 0.40 on one existing. The metadata now records **SitRep N°150 dated 2026-10-11** (`github_parser_conflicts`, report_number 150, cases 9066) and the 10-11 row is in the series. On the realised branch its horizon-0 should have been the Branch-B value **0.791** for cases (not 0.829, −0.038) and **0.862** for deaths (not 0.887, −0.025). *Lesson:* a "missing latest day" produced by a stale crawl is a **data-pipeline artefact, not a publication gap**; Sundays are published. I have carried that forward (§2) even though this run needs no branch.
2. **Weekday extrapolation too low, for the second consecutive run.** It adopted ≈**440** booked cases for w/e 10-11 from a 6-day partial of 375; realised **463** (−5.0%). Deaths: adopted 219, realised **233** (−6.0%). Both its routes (Sunday-share 426, weekday-matched 449) were low. The 10-06 run made the same directional error (449 vs realised 487, −7.8%). The cause is now visible: Sunday increments are large (88 on 10-11, 97 on 10-18) against a ~69/day weekday rate, so any 6-day partial under-states the week. This run the whole week is observed, so the bias cannot bite, but I record it for the next partial week.
3. **Its missing-row interpolation was vindicated.** It interpolated C(10-03) ≈ 8522.5 against a realised **8544** (−0.25%) and deaths 4114 against a realised **4114** (exact). Linear interpolation of a one-day gap in this series is good to better than 0.3%, and missing rows do get backfilled.
4. **Its isolation-stock extrapolation was high.** It projected a w/e 10-11 mean of **972**; realised **953.1** (+2.0%). Its implied residence 15.463 d against a realised **14.410 d** (+7.3%). Re-running its own two routes on realised data would have given residence 0.4677 × 14.410 = **6.74** and deficit (487 × 0.98 = 477 expected vs 463 observed ⇒ shortfall 14 at 66/day ⇒ ΔE +0.21 ⇒ E 7.52 ⇒) **6.07**, midpoint **6.41** — so its adopted **6.80** was about 6% long.
5. **Its central narrative did not hold.** It read "the queue is widening at both ends" as the run's single most important signal and lengthened m by 15%. The completed week shows the opposite: clearance +9.1%, residence −8.3%, stock off its peak, recovered throughput at a series high. The 1066 reading on 10-06 was the one-day artefact its own interval section flagged as the live downside — and the downside is what happened.

**Changes made as a result.** (i) I now report the **ex-outlier** stock mean (934.3) alongside the raw mean and refuse to let a single-day extreme set the narrative. (ii) I resolved r **below** the booked ratio (1.00 vs 1.0497) rather than taking bookings at face value, because bookings over-state incidence when the curve is shortening — the mirror image of the correction I made last week. (iii) m lowered 6.80 → **6.35**, with the two routes now agreeing within 1.057×. (iv) The +1 shave cut **5.0% → 3.5%** and the cases residual **0.048 → 0.042**, both because the publication channel is healthier (7/7 cohort days, fresh mirror, 10-03 healed). (v) The deaths/cases residual ratio raised **1.79 → 1.88** and the case–death gap widened **3.00 → 3.95 d**, on the incremental-CFR-ratio reversal. (vi) The cases h0 90% interval narrowed from 0.199 to **0.173** wide, because the branch uncertainty is gone.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With r = 1.00 and a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 486/0.962 = **505**. *Propagated route:* w/e 10-11 booked 463 at last run's asymptote 0.958 ⇒ true ≈ 483; × r = 1.00 ⇒ **483**. Adopt **≈ 495 true cases** in 10-12…10-18 (roughly 420–570). *Deaths, direct:* 221/0.932 = **237**; *propagated:* 233/0.928 = 251 × 1.00 = **251**. Adopt **≈ 243** (roughly 200–290); the gap between the two death routes is itself the delay signal of §3.5.
**Implied arrivals (medians × cohort).** Cases — not yet reported at 10-18 ≈ **383**; arriving in week +1 ≈ 235, +2 ≈ 95, +3 ≈ 25, +4 ≈ 7; still outstanding after four weeks ≈ **21**. Deaths — ≈ **211** outstanding at 10-18; +1 ≈ 85, +2 ≈ 67, +3 ≈ 29, +4 ≈ 11; ≈ **19** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.774) × 495 = **112** cases, so of the **486** booked during 10-12…10-18, ≈ **374 (77%) were late reports for earlier cohorts** = **53.4/day**. The same statistic for w/e 10-11 recomputed on realised data (booked 463, true ≈ 483, prior h0 on the realised branch 0.791 ⇒ on-time 101) is 362/7 = **51.7/day**; on the prior's own blended h0 0.829 it is 54.3/day. Either way the backfill stream is **flat to slightly up**, which is what a stable-to-shortening queue predicts and is an internal consistency check on the direction of this week's curve change.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so the two death routes are not independent (§3.5).
(ii) **Testing scale-up cannot be assessed at all** — there is no test-count, lab-capacity or turnaround series anywhere in the repo, so I cannot separate "more testing clearing the queue faster" from "fewer presentations". That confounder is exactly what would discriminate between the two readings of this week's +9.1% clearance, and its absence is the main reason the cases m interval still spans 4.80–9.20 d.
(iii) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 70-dumpless-day count.
(iv) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**75 days**), `national_cumulative_suspected_deaths` at 07-11 (**99 days**).
(v) **Residual anchor fragility** — 10-07 and 10-08 still carry no cases/deaths cells after 10–11 days, so two days of the *previous* cohort week remain unresolvable at daily resolution (they do not affect this week's arithmetic, because 10-09 absorbed them into the cumulative at the running rate and both Sunday endpoints are exact). 10-17 and 10-18 rest on the INSP fallback alone, with no independent cross-check; the GitHub mirror stops at 10-16.
No figure used here conflicts with the reference series; where a source could conflict (metadata vs series) the resolution recorded in `github_parser_conflicts` is the one I used.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column at p05, p50 and p95 for both metrics); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §4 offsets and the §5 ladder; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata, or `outdated_INSP_reports.csv`.
