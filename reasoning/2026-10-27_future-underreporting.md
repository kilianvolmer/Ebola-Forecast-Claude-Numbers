# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-10-27 · **information cutoff** 2026-10-27T00:00:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-10-27.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series. Rows now run through **2026-10-24**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — provenance of the newest points. The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) now reaches **2026-10-21** (9765 cases / 4727 deaths / 2618 recovered / 1091 in isolation), five days further than last run's 10-16. **2026-10-22, 10-23 and 10-24 come from the INSP SitRep fallback** (N°161, N°162, N°163). `insp_fallback.date` = **2026-10-24**, i.e. the newest report the pipeline saw is Saturday's; **no 2026-10-25 (Sunday) report is in the repo at the cutoff**. Suspected-case and suspected-death channels remain frozen (latest 2026-08-04 and 2026-07-11).
3. `data/processed/outdated_INSP_reports.csv` — 5 rows, newest `moved_at` **2026-10-05**. **No report superseded in 22 days**; there is no downward-revision event in the current window, so all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-10-20.csv` and `reasoning/2026-10-20_future-underreporting.md` — the prior round for this task (scored in §6; its adopted curves are reused as the base shape I rescale, not copied as answers). No `prior_forecasts/` mount this run, as the contract states.
5. Calibration constants inherited through the run chain (`2026-09-15`, `2026-09-29`, `2026-10-06`, `2026-10-13`, `2026-10-20` future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), both calibrated on the 2026-08-25 run (median 4.6 d at R = 9.836; death median 6.7 d at R_d = 18.34).

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator exists anywhere in `data/processed/`. See §7 for what that forecloses. Nothing outside population-level surveillance aggregates was used; no operational, clinical or laboratory-method material was read or relied on. `data/processed/uganda/` was not used (DRC only is in scope). No source read here disagrees with the reference series.

---

## 2. Frame

- **anchor_date = 2026-10-24** — latest date on or before the cutoff with a reported cumulative confirmed figure. **anchors: cases 9964, deaths 4841** (also recovered 2670, suspects in isolation 1008).
- **current_week_ending = 2026-10-25** (latest Sunday ≤ forecast_date 2026-10-27). **The week extends one day past the anchor** — this is the structural difference from last run, where anchor and week-end coincided.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-10-19 … 2026-10-25** that will eventually be reported as confirmed. Index cohort days i = 0 (10-19) … 6 (10-25).
- Horizons: 0 = reported by 10-25; +1 = 2026-11-01, +2 = 2026-11-08, +3 = 2026-11-15, +4 = 2026-11-22.
- **A branch returns this run, but a small one.** The repo contains no 10-25 SitRep at the cutoff. Last run's scored lesson (§6.1 of the 10-20 file) was that a missing final day produced by a stale crawl is a **data-pipeline artefact, not a publication gap**: Sundays 10-11 and 10-18 are both in the series. So I put **0.88 on Branch A** (a 10-25 report exists and horizon 0 is measured at ages 6…0) and **0.12 on Branch B** (no 10-25 publication; horizon 0 is measured at the 10-24 state, ages 5…0 with cohort day 6 at zero). This is far from the 0.60/0.40 and 0.85/0.15 branches of earlier rounds, and it is justified by that scored lesson. Branches A and B converge by week +1 (a one-day slip is absorbed within the next reporting week), so the branch affects **only** horizon 0 and, through it, `late_+1`.
- **Age geometry.** Under Branch A at 10-25, cohort day i has age a_i = 6 − i (6, 5, 4, 3, 2, 1, 0). By the end of week +k, age = 6 + 7k − i, i.e. ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (all arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 6/7 observed

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 09-27 | 8116 | 383 | 3924 | 192 |
| 10-04 | 8603 | 487 | 4148 | 224 |
| 10-11 | 9066 | 463 | 4381 | 233 |
| 10-18 | 9552 | 486 | 4602 | 221 |
| **10-25 (current, 6 of 7 days observed)** | 9964 @ 10-24 | **412 + Sunday** | 4841 @ 10-24 | **239 + Sunday** |

**Daily increments inside the cohort week** (cases): 10-19 +85, 10-20 +67, 10-21 +61, 10-22 +51, 10-23 +60, 10-24 +88. Sum 85+67+61+51+60+88 = **412** ✓ (= 9964 − 9552). Deaths: +44, +41, +40, +30, +46, +38 = **239** ✓ (= 4841 − 4602).

**Sunday extrapolation (10-25).** The 10-20 run's scored error #2 was that 6-day partials under-state the week because Sunday increments are large. Two routes:
- *Sunday-to-weekday-mean ratio.* Sunday increments: 10-04 +59, 10-11 +88, 10-18 +97. Mon–Sat means: w/e 10-04 (487−59)/6 = 428/6 = 71.33 ⇒ ratio 0.827; w/e 10-11 (463−88)/6 = 375/6 = 62.50 ⇒ ratio 1.408; w/e 10-18 (486−97)/6 = 389/6 = 64.83 ⇒ ratio 1.496. The 10-04 week is contaminated (the 10-03 row only healed recently). Last-two mean ratio **1.452**; I use a shaded **1.40**. Current Mon–Sat mean 412/6 = 68.67 ⇒ Sunday ≈ 68.67 × 1.40 = **96.1**. Week ≈ 412 + 96 = **508**.
- *Sunday-share route.* Sunday share 88/463 = 0.1901; 97/486 = 0.1996; mean 0.1949 ⇒ week = 412/(1 − 0.1949) = 412/0.8051 = **511.7**.

The two routes agree within 0.8%. **Adopt 510 booked cases for w/e 10-25** (plausible 495–525).

Deaths, same two routes. Sunday death increments 10-04 +34, 10-11 +45, 10-18 +41; Mon–Sat means 190/6 = 31.67, 188/6 = 31.33, 180/6 = 30.00 ⇒ ratios 1.074, 1.436, 1.367; last-two mean 1.402, shaded **1.40**. Current Mon–Sat mean 239/6 = 39.83 ⇒ Sunday ≈ 55.8. Week ≈ 239 + 56 = **295**. Share route: 45/233 = 0.1931, 41/221 = 0.1855, mean 0.1893 ⇒ 239/0.8107 = **294.8**. **Adopt 295 booked deaths.**

**Booked week-over-week ratios:** cases 510/486 = **1.0494**; deaths 295/221 = **1.3348**. The deaths jump of **+33%** is the central new signal of this run.

**Matched trailing-7-day windows, C(D) − C(D−7)** — these need no Sunday extrapolation at all, so they are the cleaner check:

| D | 10-18 | 10-19 | 10-20 | 10-21 | 10-22 | 10-23 | 10-24 |
|---|---|---|---|---|---|---|---|
| cases | 486 | 493 | 492 | 488 | 468 | 461 | **509** |
| deaths | 221 | 236 | 246 | 249 | 247 | 267 | **280** |

⇒ **Case bookings are flat across the week (486 → ~485 mean, ending 509); death bookings rise 27% (221 → 280) with no single-day spike.** A smooth, sustained ramp in deaths against flat cases is the signature of distributed retrospective **attribution catch-up**, not of a batch dump and not easily of a one-week lethality jump.

**Dumps.** Largest single-day case step in the cohort week is +88 (10-24) against a 412/6 = 68.7/day mean — factor **1.28**. Largest death step +46 (10-23) against 39.8/day — factor **1.16**. Both far below the measured reconciliation batches in the inherited inventory (07-22: +369 cases/+236 deaths; 08-09: +172/+95). **No reconciliation dump this week.** Days since the 08-09 batch: 22 (Aug) + 30 (Sep) + 24 (Oct) = **76 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore stays in the right tail of the +2/+3 distributions (§5), but nothing observed is one.

### 3.2 Backlog depth — the suspects-in-isolation stock

7-day means of `national_suspected_cases_in_isolation` read off the CSV:

- **w/e 10-04**: 759+851+842+869+846+824+896 = 5887 ⇒ /7 = **841.00**
- **w/e 10-11**: 890+1066+980+950+946+945+895 = 6672 ⇒ /7 = **953.14**
- **w/e 10-18**: 899+903+924+916+916+925+937 = 6420 ⇒ /7 = **917.14**
- **w/e 10-25 (6 days observed)**: 1029+1041+1091+1130+1018+1008 = **6317** ⇒ /6 = 1052.83. Sunday estimate: Sunday-to-Mon–Sat-mean ratios were 937/913.83 = 1.025 (w/e 10-18) and 895/962.83 = 0.930 (w/e 10-11), mean 0.978 ⇒ 10-25 ≈ 1052.83 × 0.98 = 1032. Weekly mean = (6317 + 1032)/7 = 7349/7 = **1049.86 ≈ 1050**.

Sequence 841.0 → 953.1 → 917.1 → **1050 (+14.5%)** — a **series high**, exceeding even the 10-06-inflated w/e 10-11 mean. Unlike that week, this is not one outlier day: five of the six observed days exceed every day of the previous week.

**Clearance rate** (confirmations/day ÷ stock): (510/7)/1050 = 72.857/1050 = **0.06939**, against (486/7)/917.14 = 69.429/917.14 = **0.07570** last week ⇒ **−8.3%**.
**Implied case residence time** R = stock ÷ confirmations/day: 1050/72.857 = **14.411 d**, against 917.14/69.429 = 13.210 ⇒ **+9.1%**. *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day: 1050/(295/7) = 1050/42.143 = **24.915 d**, against 917.14/31.571 = 29.050 ⇒ **−14.2%**.

⇒ **This is the mirror image of last week: the case pipeline lengthened, the death pipeline shortened sharply.** The death proxy borrows a case-side stock, so its fall is driven mainly by deaths/day rising (31.57 → 42.14), not by a shallower queue — the two death routes in §3.5 are therefore *not* independent, and I say so there.

**Is the inflow still rising?** inflow ≈ Δstock/day + confirmations (+ discards).
*Mean route:* current (1050 − 917.14)/7 = +18.98 + 72.86 = **91.8**/day; previous week (917.14 − 953.14)/7 = −5.14 + 69.43 = **64.3**/day (+43%).
*Endpoint route:* stock 10-18 937 → 10-25 est 1032: (1032 − 937)/7 = +13.57 + 72.86 = **86.4**/day; previous 895 → 937: +6.00 + 69.43 = **75.4**/day (+15%).
**Both routes agree in sign this run** (last run they disagreed because of the 10-06 outlier). Honest reading: **inflow is up, by somewhere between 15% and 43%.**

**Outcome-side corroboration.** Recovered throughput: 21.0/day (w/e 10-04) → 22.0 → 23.0 (w/e 10-18, a series high) → current 2670 − 2550 = 120 over six days = 20.0/day; Sunday recovered increments 33 (10-11) and 20 (10-18) against Mon–Sat means 20.17 and 23.50 ⇒ ratios 1.636 and 0.851, mean 1.24 ⇒ Sunday ≈ 24.8, week ≈ 145 ⇒ **20.7/day, −10% off the series high**. The outcome pipeline slowed in step with the clearance rate.
Pending-outcome reservoir (cases − deaths − recovered): 9552 − 4602 − 2550 = 2400 (25.12%) at 10-18 → 9964 − 4841 − 2670 = **2453 (24.62%)** at 10-24: level still growing, share falling faster than last week — outcomes are being resolved out of the backlog even as the queue deepens.
**CFR checks.** Crude: 0.48324 (10-11) → 0.48179 (10-18) → 4841/9964 = **0.48585** (10-24) — up but still flat to within 1%.
**Incremental CFR ÷ cumulative CFR**: w/e 10-18 (221/486)/0.48179 = 0.45473/0.48179 = **0.9438**; current (295/510)/0.48585 = 0.57843/0.48585 = **1.1905**. Computed on the six observed days only, free of any Sunday extrapolation: (239/412)/0.48585 = 0.58010/0.48585 = **1.1940** — the same answer, so this signal does not depend on my Sunday estimate. **A reversal of 24.7 points in one week: deaths are now being booked much faster than cases.** This is the only *direct* case-vs-death delay signal available and it drives the narrowed case–death curve gap (§3.5).

### 3.3 Growth factor for the cohort weights

Four channels for the weekly incidence ratio r: booked cases ratio **1.0494**; trailing-7 flat (486 → ~485, ending 509); booked deaths **1.3348** (a delay signal, not an incidence signal — see §3.5); inflow proxy **+15% to +43%**, both routes agreeing in sign for the first time in three runs. Bookings **under**-state incidence when the delay curve is *lengthening* — and §3.2 says it lengthened — so I resolve **above** the booked ratio to **r = 1.08/week**, 90% range 0.92–1.30.

g = r^(1/7): ln 1.08 = 0.076961; /7 = 0.010994; exp(0.010994) = **1.011055**.
Cohort weights w_i = g^i, i = 0 (oldest, 10-19) … 6 (newest, 10-25):
1.00000, 1.01106, 1.02224, 1.03355, 1.04498, 1.05654, 1.06823.
Σw = 1.00000 + 1.01106 = 2.01106; +1.02224 = 3.03330; +1.03355 = 4.06685; +1.04498 = 5.11183; +1.05654 = 6.16837; +1.06823 = **7.23660**.
These weights tilt the cohort toward the youngest, least-reported days; at r = 1.08 the tilt moves horizon 0 by about +0.004 relative to flat weights.

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677): R = 14.411 ⇒ m = 0.4677 × 14.411 = 5.7644 + 0.86466 + 0.110965 = **6.740 d**. This route is **independent of r**.
- *Deficit route*: at last week's adopted curve (m = 6.35, E[d] = 7.87, E/m = 1.2394) and r = 1.08, expected bookings = 486 × 1.08 = 524.9 against **510** adopted ⇒ **shortfall 14.9** at I ≈ 73/day ⇒ ΔE ≈ +14.9/73 = **+0.204 d** ⇒ E ≈ 8.07 ⇒ m ≈ 8.07/1.2394 = **6.51 d**.

The two routes agree within a factor 1.035 (last week 1.057). **Judgement call:** the deficit route is sensitive to r (at r = 1.00 it would give m = 6.08, i.e. shortening), whereas the residence route is not. Because r is the weakest-evidenced input this run, I lean to the residence route and adopt **median m = 6.70 days** (prior 6.35, **+5.5%**), above the 6.625 midpoint.
*Why lengthen:* isolation stock at a series high (1050 weekly mean, above the previous 953 peak) and high on five of six observed days, clearance −8.3%, residence +9.1%, recovered throughput off its series high by 10%, inflow up on **both** routes, and the week's last day is not yet published.
*Why not lengthen more:* no dump anywhere in the week; case trailing-7 windows are flat, not falling; 10-19…10-24 were all published on time and the GitHub mirror advanced five days (10-16 → 10-21), so the publication channel itself is healthy.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time by 6.70/6.35 = 1.055118, i.e. F_new(d) = F_old(0.947762 d), then multiply by 0.960/0.962 = **0.997921** to move the asymptote from 0.962 to **0.960**.
Worked example, d = 3: 3 × 0.947762 = 2.843286 ⇒ F_old interpolates .130 + 0.843286 × (.208 − .130) = .130 + .065776 = .195776; × 0.997921 = **.195**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .065 | .123 | .195 | .276 | .361 | .444 |

continuing .522 .592 .652 .705 .749 .786 .816 (d = 7…13); .841 .861 .876 .889 .901 .910 .917 (14…20); .923 .928 .933 .936 .940 .943 .946 (21…27); .948 .949 .950 .950 .951 .953 .954 (28…34); asymptote **0.960**.
Median check: F(6) = .444, F(7) = .522 ⇒ 6 + (0.500 − 0.444)/0.078 = 6 + 0.718 = **6.72 d** ✓. E[d] ≈ 7.87 × (6.70/6.35) = **8.30 d**; E/m = 8.30/6.72 = 1.235, consistent with the 1.2394 constant.
*Asymptote trimmed 0.962 → 0.960 because* the pipeline is lengthening, the queue is at a series high, the final cohort day is unpublished at the cutoff and 10-07/10-08 still carry no cases/deaths cells after 16–17 days. *Not trimmed further because* the series demonstrably self-heals (the 10-03 row healed and matched last run's interpolation to 0.25% on cases and exactly on deaths; the mirror advanced five days this run) and INSP has never revised a figure down.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653): R_d = 24.915 ⇒ m_d = 0.3653 × 24.915 = 7.4745 + 1.4949 + 0.124575 + 0.0074745 = **9.102 d**.
- *Deficit route*: at the prior curve (m_d = 10.30, E_d = 12.40, E_d/m_d = 1.2039) and r_d = 1.08, expected = 221 × 1.08 = 238.7 against **295** adopted ⇒ **surplus 56.3** at I_d ≈ 42.1/day ⇒ ΔE_d ≈ −56.3/42.1 = **−1.337 d** ⇒ E_d ≈ 11.06 ⇒ m_d = 11.06/1.2039 = **9.19 d**.

I adopt **median m_d = 9.50 days** (prior 10.30, **−7.8%**), *above* the 9.145 midpoint — i.e. deliberately less shortening than either route implies.
*Judgement call, stated plainly:* the two routes agree to within 1.010×, but they are **not independent** — both are driven by the same rise in booked deaths (221 → 295), since R_d uses deaths/day in its denominator and the deficit route uses the same increment. More importantly, **I cannot separate attribution catch-up from a genuine rise in mortality.** The evidence favours catch-up — the ramp is smooth and distributed (trailing-7 236→246→249→247→267→280, no single-day spike), cases are flat, and the pending-outcome share fell — but with no date-of-death field this cannot be settled. If part of the +74 is true incidence, the shortening is overstated; adopting 9.50 rather than 9.15 is the price of that ambiguity, and §5 widens the death intervals for the same reason.
I use r_d = 1.08 (not the booked 1.3348) because true death occurrence should track case occurrence; reading the booked rise as a delay signal rather than an incidence signal is exactly what the deficit route is for.
⇒ **case–death curve gap 9.50 − 6.70 = 2.80 d** (last week 3.95 d). The narrowing is supported directly by the incremental-CFR-ratio reversal 0.9438 → **1.1905** (§3.2, robust to the Sunday estimate) and by the divergence of the trailing-7 windows (cases flat, deaths +27%).

**Curve.** F_d(d) = prior F_d rescaled in time by 9.50/10.30 = 0.922330, i.e. F_d_new(d) = F_d_old(1.084211 d), then × 0.936/0.932 = 1.004292, asymptote **0.936**:
.021 .051 .086 .130 .181 .239 .300 (d = 0…6); .361 .419 .476 .531 .579 .623 .663 (7…13); .699 .731 .759 .783 .803 .819 .833 (14…20); .845 .856 .866 .874 .880 .886 .891 (21…27); .896 .901 .904 .908 .911 .914 .916 (28…34).
Median check: F_d(9) = .476, F_d(10) = .531 ⇒ 9 + (0.500 − 0.476)/0.055 = 9 + 0.436 = **9.44 d** ✓. E_d ≈ 12.40 × (9.50/10.30) = **11.44 d**.
*Asymptote raised 0.932 → 0.936* because the death pipeline is demonstrably catching up and the mirror advanced five days.

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights and Σw = 7.2366.

### Cases

**Horizon 0, Branch A** (ages 6,5,4,3,2,1,0 against w_0…w_6):
.444×1.00000 = .44400; .361×1.01106 = .36499; .276×1.02224 = .28214; .195×1.03355 = .20154; .123×1.04498 = .12853; .065×1.05654 = .06868; .022×1.06823 = .02350.
Sum = **1.51338**; /7.2366 = 0.209127 ⇒ h0_A = **0.790873**.
**Horizon 0, Branch B** (ages 5…0 on days 0…5, day 6 at zero):
.361 + .276×1.01106 = .27905 + .195×1.02224 = .19934 + .123×1.03355 = .12713 + .065×1.04498 = .06792 + .022×1.05654 = .02324 ⇒ Sum = **1.05768**; /7.2366 = 0.146156 ⇒ h0_B = **0.853844**.
**Blend 0.88/0.12:** 0.88 × 0.790873 + 0.12 × 0.853844 = 0.695968 + 0.102461 = **0.798429**.

**+1** (ages 13…7): .816 + .786×1.01106 + .749×1.02224 + .705×1.03355 + .652×1.04498 + .592×1.05654 + .522×1.06823 = .81600+.79469+.76566+.72865+.68133+.62547+.55762 = **4.96942**; /7.2366 = 0.686710 ⇒ still **0.313290**.
**+2** (ages 20…14): .91700+.92006+.92104+.91883+.91540+.90968+.89838 = **6.40039**; /7.2366 = 0.884454 ⇒ still **0.115546**.
**+3** (ages 27…21): .94600+.95343+.96091+.96740+.97497+.98047+.98598 = **6.76916**; /7.2366 = 0.935404 ⇒ still **0.064596**.
**+4** (ages 34…28): .95400+.96354+.97215+.98187+.99273+1.00266+1.01268 = **6.87963**; /7.2366 = 0.950669 ⇒ still **0.049331**.
Increments: +1 = 0.798429 − 0.313290 = 0.485139; +2 = 0.197744; +3 = 0.050950; +4 = 0.015265. Σ = 0.749098; + residual 0.049331 = 0.798429 ✓.

**Two adopted adjustments.**
1. **Residual 0.046** (curve implies 0.0493; prior adopted 0.042 against a curve 0.0454, ratio 0.925). I use ratio **0.93** ⇒ 0.0493 × 0.93 = 0.0459 ⇒ **0.046**. *Below the curve:* the series self-heals (10-03 healed and matched the prior interpolation; the mirror advanced five days), and INSP has never revised down (`outdated_INSP_reports.csv`: 5 supersessions, none in 22 days). *Above last run's 0.042:* the queue is at a series high, residence is up 9.1%, the final cohort day is unpublished at the cutoff, 76 dumpless days of material are ageing somewhere, 10-07/10-08 are permanently blank, and the suspect channels are dark (suspected cases frozen at 08-04 = **81 days**; suspected deaths at 07-11 = **105 days**).
   Rescale Σlate to 0.798 − 0.046 = 0.752: factor 0.752/0.749098 = 1.003874 ⇒ +1 = 0.487019, +2 = 0.198510, +3 = 0.051147, +4 = 0.015324.
2. **Shave +1 by 3.0%** (0.014611), loading +0.0081 / +0.0043 / +0.0022 onto +2/+3/+4. *For the shave:* the curve-based +1 has over-predicted in every prior run. *Smaller than last run's 3.5%:* the one-day publication slip at 10-25 pushes material *into* week +1 rather than out of it, partly offsetting the usual near-term over-prediction. This is a judgement call resting on the §6 scoring record.

| cases | +1 (11-01) | +2 (11-08) | +3 (11-15) | +4 (11-22) |
|---|---|---|---|---|
| `late_report_fraction` | **0.472** | **0.207** | **0.055** | **0.018** |
| `still_unreported_fraction` | **0.326** | **0.119** | **0.064** | **0.046** |

Coherence: 0.472 + 0.207 + 0.055 + 0.018 = 0.752; + 0.046 = **0.798** ✓; cumulative 0.798 − 0.472 = 0.326 → 0.119 → 0.064 → 0.046 ✓ (non-increasing ✓).

### Deaths

**Horizon 0, Branch A**: .300 + .239×1.01106 + .181×1.02224 + .130×1.03355 + .086×1.04498 + .051×1.05654 + .021×1.06823 = .30000+.24164+.18503+.13436+.08987+.05388+.02243 = **1.02721**; /7.2366 = 0.141948 ⇒ h0_A = **0.858052**.
**Branch B**: .239+.18300+.13289+.08889+.05329+.02219 = **0.71926**; /7.2366 = 0.099392 ⇒ h0_B = **0.900608**.
**Blend:** 0.88 × 0.858052 + 0.12 × 0.900608 = 0.755086 + 0.108073 = **0.863159**.

**+1**: .66300+.62989+.59188+.54882+.49741+.44269+.38563 = **3.75932**; /7.2366 = 0.519481 ⇒ still **0.480519**.
**+2**: .83300+.82806+.82086+.80927+.79314+.77233+.74669 = **5.60335**; /7.2366 = 0.774309 ⇒ still **0.225691**.
**+3**: .89100+.89580+.89957+.90332+.90495+.90440+.90265 = **6.30169**; /7.2366 = 0.870807 ⇒ still **0.129193**.
**+4**: .91600+.92411+.93126+.93846+.94466+.95194+.95713 = **6.56356**; /7.2366 = 0.907000 ⇒ still **0.093000**.
Increments: +1 = 0.382640, +2 = 0.254828, +3 = 0.096498, +4 = 0.036193; Σ = 0.770159; + 0.093000 = 0.863159 ✓.

**Residual 0.079.** The curve implies 0.0930 (1.89× the cases curve residual 0.0493). Last run I set the adopted deaths residual at **1.88×** the adopted cases residual; this run the death curve **shortened relative to cases** (gap 3.95 → 2.80 d; incremental-CFR ratio 0.9438 → 1.1905), so I lower the multiple to **1.72×** ⇒ 1.72 × 0.046 = 0.0791 ⇒ **0.079**. It stays well below the curve value for the same self-healing reasons as cases. The level it keeps reflects the deeper unobserved death queue: suspected deaths dark **105 days**, and **2453** confirmed cases carried no recorded outcome at 10-24 (up from 2400 at 10-18).
Rescale Σlate to 0.863 − 0.079 = 0.784 (factor 0.784/0.770159 = 1.017971): +1 = 0.389517, +2 = 0.259408, +3 = 0.098232, +4 = 0.036844. Shave +1 by the **same relative 3.0%** (0.011686), loading +0.0065/+0.0034/+0.0018.

| deaths | +1 (11-01) | +2 (11-08) | +3 (11-15) | +4 (11-22) |
|---|---|---|---|---|
| `late_report_fraction` | **0.378** | **0.266** | **0.102** | **0.038** |
| `still_unreported_fraction` | **0.485** | **0.219** | **0.117** | **0.079** |

Coherence: 0.378 + 0.266 + 0.102 + 0.038 = 0.784; + 0.079 = **0.863** ✓; cumulative 0.863 − 0.378 = 0.485 → 0.219 → 0.117 → 0.079 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Third driver: the publication branch** (0.88/0.12 on a 10-25 report existing). It is folded into the *central value* of horizon 0 as a blend and contributes to its upper tail; by construction it vanishes from +1 onward.
- **Fourth driver: an unmodelled batch release.** 76 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to the deaths `late_+2`** row (+0.060 at p95, tapering to +0.002 at p65) and rely on the m-driver's own right tail for the cases rows.
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases `late_+1` and deaths `late_+1` (both *decreasing* in m) and deaths `late_+2` (which peaks near p80) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. For deaths `late_+2` the sorted median (0.2587) sits below the median-path value (0.2660); I shift the whole sorted set by **+0.0073** so the reported median matches the median scenario and the §4 identity is preserved for the medians. This is a deliberate re-centring, as in the prior run.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ±0.02 at p05/p95 and leave it exact at the median; the prior run did the same.

**Percentile ladder for m (cases)**, median 6.70, spread 0.73×–1.46×. Slightly wider on the upside than the prior's 0.756×–1.449× because the queue is at a series high and inflow is up on both routes, while the two routes agree within 1.035×: p05 4.90, p10 5.30, p15 5.58, p20 5.80, p25 5.98, p30 6.15, p35 6.30, p40 6.45, p45 6.58, **p50 6.70**, p55 6.83, p60 6.97, p65 7.14, p70 7.33, p75 7.56, p80 7.86, p85 8.26, p90 8.84, p95 9.80 days.
**For m_d (deaths)**, median 9.50, spread 0.68×–1.56× — wider in relative terms than cases, because the two death routes are not independent (§3.5) and because attribution catch-up cannot be separated from a genuine mortality rise: p05 6.45, p10 7.15, p15 7.60, p20 7.95, p25 8.25, p30 8.50, p35 8.75, p40 8.98, p45 9.22, **p50 9.50**, p55 9.78, p60 10.08, p65 10.42, p70 10.80, p75 11.25, p80 11.80, p85 12.50, p90 13.45, p95 14.80 days.

**Evaluation.** Each quantity was computed exactly at four anchor scales per metric (building the full stretched F table at each, exactly as in §3.4/§3.5, with the §2 branch blend applied to h0) and interpolated piecewise-linearly in m, then offset by the fixed §4 adjustments, which apply identically on every path and so preserve the identities.

*Cases anchors* (Σw = 7.2366 throughout, h0 branch-blended):

| m | h0 | still+1 | still+2 | still+3 | still+4 |
|---|---|---|---|---|---|
| 4.90 | 0.7173 | 0.1869 | 0.0727 | 0.0474 | 0.0407 |
| **6.70** | **0.7984** | **0.3133** | **0.1155** | **0.0646** | **0.0493** |
| 8.00 | 0.8344 | 0.3987 | 0.1611 | 0.0878 | 0.0610 |
| 9.80 | 0.8677 | 0.4995 | 0.2343 | 0.1206 | 0.0830 |

Per-day slopes: segment 4.90→6.70 h0 0.045056, S1 0.070222, S2 0.023778, S3 0.009556, S4 0.004778; segment 6.70→8.00 h0 0.027692, S1 0.065692, S2 0.035077, S3 0.017846, S4 0.009000; segment 8.00→9.80 h0 0.018500, S1 0.056000, S2 0.040667, S3 0.018222, S4 0.012222.
Fixed offsets to the adopted medians: h0 **−0.0004**, still_+1 **+0.0127**, +2 **+0.0035**, +3 **−0.0006**, +4 **−0.0033**.

*Deaths anchors*:

| m_d | h0 | still+1 | still+2 | still+3 | still+4 |
|---|---|---|---|---|---|
| 6.45 | 0.7880 | 0.2994 | 0.1240 | 0.0826 | 0.0701 |
| **9.50** | **0.8632** | **0.4805** | **0.2257** | **0.1292** | **0.0930** |
| 11.80 | 0.8921 | 0.5826 | 0.3182 | 0.1793 | 0.1216 |
| 14.80 | 0.9144 | 0.6769 | 0.4303 | 0.2612 | 0.1699 |

Per-day slopes: 6.45→9.50 h0 0.024656, S1 0.059377, S2 0.033344, S3 0.015279, S4 0.007508; 9.50→11.80 h0 0.012565, S1 0.044391, S2 0.040217, S3 0.021783, S4 0.012435; 11.80→14.80 h0 0.007433, S1 0.031433, S2 0.037367, S3 0.027300, S4 0.016100.
Fixed offsets: h0 **−0.0002**, still_+1 **+0.0045**, +2 **−0.0067**, +3 **−0.0122**, +4 **−0.0140**.

**Symmetric shape/residual widenings** (largest where the one-parameter family is least able to represent genuine uncertainty), applied as a taper from ∓X at p05/p95 to 0 at the median: cases h0 ∓0.009; cases still_+3 ∓0.005; cases still_+4 ∓0.018; cases `late_+1` ±0.018 (shave-size uncertainty); deaths h0 ∓0.012; deaths still_+3 ∓0.008; deaths still_+4 ∓0.022; deaths `late_+1` ±0.016; plus the asymmetric batch allowance on deaths `late_+2`.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.708–0.876** (width 0.168, against the prior's 0.173); still_+1 0.200–0.512; still_+4 0.019–0.098. Deaths: h0 **0.776–0.926** (width 0.150, against the prior's 0.136); still_+1 0.304–0.681; still_+4 0.034–0.178. The cases downside stays live (a fast-catch-up world at m ≈ 4.9 d) because the clearance slowdown could be an artefact of a one-week inflow surge rather than a true processing slowdown; the deaths band is wider than last week in both directions because the observed +33% in booked deaths admits two readings I cannot separate.

---

## 6. Scoring the prior (`2026-10-20`) and what I changed

The prior forecast the **w/e 10-18 cohort** from an anchor at 10-18. Its headline (0.774 of that cohort's eventual cases unreported at 10-18) cannot be checked directly, because no onset-dated series exists; the checks are indirect, through the realised increments and auxiliaries.

1. **Its central read on the case pipeline was reversed within one week.** It adopted m = 6.35 (down 6.6% from 6.80) on five aggregates pointing to a shortening queue — clearance +9.1%, residence −8.3%, stock off peak, recovered throughput a series high, mirror refreshed. All five have now turned: clearance **−8.3%**, residence **+9.1%**, stock to a **series high 1050**, recovered throughput **−10%**. Re-running its own two routes on the realised week gives 6.74 and 6.51, i.e. its 6.35 was about 5% short. *Lesson:* at this stage of the outbreak the stock/throughput ratio oscillates week to week around a slowly moving level; one week's direction is weak evidence about the next. I have responded by keeping the adopted m closer to the r-independent residence route and by **not** narrowing the m ladder further.
2. **Its "r below the booked ratio" correction was directionally wrong this week.** It resolved r to 1.00 against a booked 1.0497, reasoning that bookings over-state incidence when the curve shortens. The curve lengthened instead, so the same logic now runs the other way and I resolve r = **1.08 above** the booked 1.0494. I flag that this input has now been revised in both directions in consecutive runs and is the weakest-evidenced quantity in the file; §5 does not lean on it.
3. **Its Sunday-spike observation held and is now load-bearing.** It recorded Sunday increments of 88 (10-11) and 97 (10-18) against ~69/day weekdays. This week needed exactly that correction: a naive 6-day scale-up (412 × 7/6 = 481) would have under-stated the week by 5.7% against the adopted 510. **Change made:** I now carry two explicit Sunday routes (ratio and share) and report their agreement (508 vs 512).
4. **Its no-branch call was correct for its own run but does not transfer.** It noted anchor = week-end and set the branch uncertainty to zero. This run the anchor is a day short, so I reinstated a branch — but at **0.88/0.12**, far weaker than the 0.60/0.40 of the 10-13 run, because its scored lesson #1 (Sundays *are* published; a missing final day is a crawl artefact) is now two runs old and has held.
5. **Its deaths call was wrong in direction and the largest miss.** It widened the case–death gap to 3.95 d and lengthened m_d to 10.30 on an incremental-CFR ratio of 0.9438. The realised week shows the opposite: booked deaths +33%, trailing-7 deaths +27%, incremental-CFR ratio **1.1905**. Its +1 late-death fraction of 0.350 looks too low against a week in which death bookings surged. **Change made:** m_d cut to **9.50**, gap narrowed to **2.80 d**, deaths/cases residual multiple cut **1.88 → 1.72**, and — because this is the second consecutive run in which the deaths signal reversed — the deaths intervals were **widened** (h0 width 0.136 → 0.150) rather than narrowed.
6. **Its implied-count arithmetic held up.** It put w/e 10-18 true cases at ≈ 495 and the backfill trickle at 53.4/day; recomputed on this run's numbers the trickle was 53.1/day (§7), so that internal check reproduces.

**Changes made as a result.** (i) m raised 6.35 → **6.70**, leaning on the r-independent residence route rather than the midpoint. (ii) r resolved **above** the booked ratio (1.08), the opposite correction to last week, and explicitly flagged as the weakest input. (iii) m_d cut 10.30 → **9.50**, deliberately *less* than either route implies, because attribution catch-up and a true mortality rise cannot be separated. (iv) Case–death gap narrowed 3.95 → **2.80 d**; deaths residual multiple 1.88 → **1.72**. (v) Cases residual raised 0.042 → **0.046** and asymptote trimmed 0.962 → **0.960**, on the deepening queue and the unpublished final day. (vi) The +1 shave cut **3.5% → 3.0%**, because the 10-25 publication slip pushes material into week +1. (vii) Deaths h0 interval **widened** and cases h0 interval left essentially unchanged, reflecting where the prior went wrong.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 510/0.960 = **531**. *Propagated route:* w/e 10-18 booked 486 at last run's asymptote 0.962 ⇒ true ≈ 505; × r = 1.08 ⇒ **546**. Adopt **≈ 535 true cases** in 10-19…10-25 (roughly 455–615). *Deaths, direct:* 295/0.936 = **315**; *propagated:* 221/0.932 = 237 × 1.08 = **256**. The two routes disagree by 23% — that gap **is** the delay signal of §3.5, since this week's booked deaths include heavy backfill from earlier cohorts and so the direct route over-states the current cohort. Adopt **≈ 275** (roughly 225–335), leaning to the propagated route.
**Implied arrivals (medians × cohort).** Cases — not yet reported at 10-25 ≈ **427**; arriving in week +1 ≈ 253, +2 ≈ 111, +3 ≈ 29, +4 ≈ 10; still outstanding after four weeks ≈ **25**. Deaths — ≈ **237** outstanding at 10-25; +1 ≈ 104, +2 ≈ 73, +3 ≈ 28, +4 ≈ 10; ≈ **22** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.798) × 535 = **108** cases, so of the ≈ **510** booked during 10-19…10-25, ≈ **402 (79%) were late reports for earlier cohorts** = **57.4/day**. The same statistic for w/e 10-18 recomputed on realised data (booked 486, true ≈ 505, prior h0 0.774 ⇒ on-time 114) is 372/7 = **53.1/day**. The backfill stream is **up ~8%**, consistent with a deepening queue that is nonetheless being drawn down.
For deaths: on-time = (1 − 0.863) × 275 = **38**, so of ≈ 295 booked, ≈ **257 (87%)** were late reports for earlier cohorts = **36.7/day**, against 190/7 = **27.1/day** for w/e 10-18 (booked 221, true ≈ 237, prior h0 0.869 ⇒ on-time 31). **+35%** — the direct quantitative expression of the death-attribution catch-up, and the internal consistency check on this run's shortened death curve.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so the two death routes are not independent (§3.5).
(ii) **Attribution catch-up cannot be separated from a true mortality rise.** This is the single largest unresolved question this run. The +33% in booked deaths is read here as mostly backfill on the strength of its smooth distributed shape, flat case bookings and the falling pending-outcome share — but a date-of-death field is what would settle it, and there is none. The deaths intervals are widened for this reason.
(iii) **Testing scale-up cannot be assessed at all** — no test-count, lab-capacity or turnaround series exists in the repo, so I cannot separate "a deeper queue because more people are being tested" from "a deeper queue because processing slowed". That confounder is exactly what would discriminate between the two readings of this week's −8.3% clearance, and its absence is the main reason the cases m interval still spans 4.90–9.80 d.
(iv) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 76-dumpless-day count.
(v) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**81 days**), `national_cumulative_suspected_deaths` at 07-11 (**105 days**).
(vi) **Final-day and tail fragility** — the 10-25 figure is extrapolated, not observed, and is the single largest arithmetic assumption in §3.1; the incremental-CFR signal of §3.2 was deliberately recomputed on the six observed days to show it does not depend on that extrapolation. 10-07 and 10-08 still carry no cases/deaths cells after 16–17 days. 10-22…10-24 rest on the INSP fallback alone, with no independent mirror cross-check (the mirror stops at 10-21).
No figure used here conflicts with the reference series; where a source could conflict (metadata vs series) the resolution recorded in `github_parser_conflicts` is the one I used.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.472+0.207+0.055+0.018 = 0.752, +0.046 = 0.798 = h0; deaths 0.378+0.266+0.102+0.038 = 0.784, +0.079 = 0.863 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column at p05, p50 and p95 for both metrics — cases p05 0.708/0.200/0.076/0.042/0.019, p95 0.876/0.512/0.238/0.125/0.098; deaths p05 0.776/0.304/0.117/0.062/0.034, p95 0.926/0.681/0.424/0.257/0.178); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §4 offsets and the §5 ladder; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata, or `outdated_INSP_reports.csv`.
