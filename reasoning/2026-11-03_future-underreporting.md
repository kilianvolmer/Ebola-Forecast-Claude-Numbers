# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-11-03 · **information cutoff** 2026-11-03T00:00:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-11-03.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series, now running through **2026-10-31**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — provenance of the newest points. The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) now reaches **2026-10-29** (10351 cases / 5026 deaths / 2788 recovered / 1101 in isolation), **eight days further than last run's 10-21**, and matches the series exactly at 10-29. **2026-10-30 and 2026-10-31 come from the INSP SitRep fallback** (N°169, N°170); `insp_fallback.date` = **2026-10-31**, i.e. the newest report the pipeline saw is Saturday's and **no 2026-11-01 (Sunday) report is in the repo at the cutoff**. Suspected-case / suspected-death / under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04).
   - **Source disagreement with the series, noted as required.** The `insp_gap_fallbacks` entry for **2026-10-30** carries `national_cumulative_confirmed_deaths = 5372`. That is impossible against the series (10-29 = 5026, 10-31 = 5103) and is a parse artefact; the series correctly leaves the 10-30 deaths cell **blank**. **I use the series and ignore the 5372 value**, and treat the blank cell only as a small pipeline-health signal (§3.5). The 10-30 cases value 10414 in the metadata *does* match the series and is used.
3. `data/processed/outdated_INSP_reports.csv` — 5 rows, newest `moved_at` **2026-10-05**. **No report superseded in 26 days**; there is no downward-revision event in the current window, so all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-10-27.csv` and `reasoning/2026-10-27_future-underreporting.md` — the prior round for this task (scored in §6; its adopted curves are the base shape I rescale, not copied as answers). No `prior_forecasts/` mount this run, per the contract.
5. Calibration constants inherited through the run chain (`2026-09-15` → `2026-10-27` future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), both calibrated on the 2026-08-25 run.

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator exists anywhere in `data/processed/`. See §7 for what that forecloses. Only population-level surveillance aggregates were used; no operational, clinical or laboratory-method material was read or relied on. `data/processed/uganda/` was not used (DRC only is in scope).

---

## 2. Frame

- **anchor_date = 2026-10-31** — latest date on or before the cutoff with a reported cumulative confirmed figure. **anchors: cases 10467, deaths 5103** (also recovered 2824, suspects in isolation 980).
- **current_week_ending = 2026-11-01** (latest Sunday ≤ forecast_date 2026-11-03; 2026-11-08 is the first Sunday strictly after). **The week extends one day past the anchor**, exactly as last run.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-10-26 … 2026-11-01** that will eventually be reported as confirmed. Index cohort days i = 0 (10-26) … 6 (11-01).
- Horizons: 0 = reported by 11-01; +1 = 2026-11-08, +2 = 2026-11-15, +3 = 2026-11-22, +4 = 2026-11-29.
- **Publication branch.** The repo contains no 11-01 SitRep at the cutoff. Last run I put **0.88** on Branch A (a Sunday report exists; horizon 0 measured at ages 6…0) and 0.12 on Branch B (no Sunday publication; horizon 0 measured at the Saturday state). **Branch A was right** — the 10-25 row is now in the series (10060 / 4887). That is the third consecutive confirmation that a missing final day is a crawl artefact, not a publication gap, so this run I use **0.92 / 0.08**. Branches converge by week +1, so the branch affects **only** horizon 0 and, through it, `late_+1`.
- **Age geometry.** Under Branch A at 11-01, cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 6/7 observed

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 09-27 | 8116 | 383 | 3924 | 192 |
| 10-04 | 8603 | 487 | 4148 | 224 |
| 10-11 | 9066 | 463 | 4381 | 233 |
| 10-18 | 9552 | 486 | 4602 | 221 |
| 10-25 | 10060 | **508** | 4887 | **285** |
| **11-01 (current, 6 of 7 days observed)** | 10467 @ 10-31 | **407 + Sunday** | 5103 @ 10-31 | **216 + Sunday** |

**Daily increments inside the cohort week** (cases): 10-26 +81, 10-27 +52, 10-28 +81, 10-29 +77, 10-30 +63, 10-31 +53. Sum 81+52+81+77+63+53 = **407** ✓ (= 10467 − 10060).
Deaths: 10-26 +41, 10-27 +32, 10-28 +32, 10-29 +34, and 10-30+10-31 together +77 (the 10-30 cell is blank, so only the two-day total 5103 − 5026 is observable). Sum 41+32+32+34+77 = **216** ✓ (= 5103 − 4887).

**Sunday extrapolation (11-01).** Two routes, as last run.
- *Sunday-to-weekday-mean ratio (cases).* Sunday increments: 10-11 +88, 10-18 +97, 10-25 +96. Mon–Sat means: w/e 10-11 (463−88)/6 = 62.50 ⇒ ratio 1.408; w/e 10-18 (486−97)/6 = 64.83 ⇒ 1.496; w/e 10-25 (508−96)/6 = 68.67 ⇒ 1.398. Last-three mean = (1.408+1.496+1.398)/3 = 4.302/3 = **1.434**; I keep the shaded **1.40** (the same shade that produced last run's 0.4% error). Current Mon–Sat mean 407/6 = 67.833 ⇒ Sunday ≈ 67.833 × 1.40 = **94.97**. Week ≈ 407 + 95 = **502**.
- *Sunday-share route.* Shares 88/463 = 0.1901, 97/486 = 0.1996, 96/508 = 0.1890; mean **0.1929** ⇒ week = 407/(1 − 0.1929) = 407/0.8071 = **504.3**.

The two routes agree within 0.5%. **Adopt 503 booked cases for w/e 11-01** (plausible 488–520).

Deaths. Sunday death increments 10-11 +45, 10-18 +41, 10-25 +46; Mon–Sat means 188/6 = 31.33, 180/6 = 30.00, 239/6 = 39.83 ⇒ ratios 1.436, 1.367, **1.155**; last-three mean 1.319, shaded **1.30** (lowered from last run's 1.40 — see §6.2, that shade over-predicted). Current Mon–Sat mean 216/6 = 36.00 ⇒ Sunday ≈ 46.8. Week ≈ 216 + 47 = **263**. Share route: 45/233 = 0.1931, 41/221 = 0.1855, 46/285 = 0.1614; mean 0.1800 ⇒ 216/0.8200 = **263.4**. **Adopt 263 booked deaths.**

**Booked week-over-week ratios:** cases 503/508 = **0.990**; deaths 263/285 = **0.923**. The death-booking surge of last week (+29%: 221 → 285) has **partially receded**, which is the central new signal of this run.

**Matched trailing-7-day windows, C(D) − C(D−7)** (no Sunday extrapolation needed, so the cleaner check):

| D | 10-25 | 10-26 | 10-27 | 10-28 | 10-29 | 10-30 | 10-31 |
|---|---|---|---|---|---|---|---|
| cases | 508 | 504 | 489 | 509 | 535 | 538 | **503** |
| deaths | 285 | 282 | 273 | 265 | 269 | n/a | **262** |

Case bookings: mean (508+504+489+509+535+538+503)/7 = 3586/7 = **512.3**, ending 503 — **flat, mild mid-week bulge**. Death bookings: **285 → 262, −8.1%, smooth, no spike.** Last run these same windows showed deaths **rising 27%** (221 → 280) against flat cases; the pulse has now peaked and is easing while cases stay flat. That is what retrospective **attribution catch-up** looks like after it clears, and it supports last run's reading of the surge over a true-mortality reading.

**Dumps.** Largest single-day case step in the cohort week is +81 (10-26 and 10-28) against 407/6 = 67.8/day — factor **1.19**. Largest single-day death step +41 (10-26) against 36.0/day — factor **1.14** (the 10-30/10-31 pair averages 38.5/day). Both far below the measured reconciliation batches in the inherited inventory (07-22: +369 cases/+236 deaths; 08-09: +172/+95). **No reconciliation dump this week.** Days since the 08-09 batch: 22 (Aug) + 30 (Sep) + 31 (Oct) = **83 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore keeps a right-tail allowance in the +2/+3 rows (§5), but nothing observed is one.

### 3.2 Backlog depth — the suspects-in-isolation stock

7-day means of `national_suspected_cases_in_isolation` read off the CSV:

- **w/e 10-11**: 890+1066+980+950+946+945+895 = 6672 ⇒ /7 = **953.14**
- **w/e 10-18**: 899+903+924+916+916+925+937 = 6420 ⇒ /7 = **917.14**
- **w/e 10-25**: 1029+1041+1091+1130+1018+1008 = 6317 over six days (the 10-25 isolation cell is blank even though cases/deaths published) ⇒ Mon–Sat mean 1052.83; Sunday estimated as last run at ≈ 1032 ⇒ weekly mean **≈ 1050**.
- **w/e 11-01 (6 days observed)**: 999+936+1052+1101+1002+980 = **6070** ⇒ /6 = 1011.67. Sunday estimate: Sunday-to-Mon–Sat ratios 937/913.83 = 1.025 (w/e 10-18) and 895/962.83 = 0.930 (w/e 10-11), mean 0.978 ⇒ 11-01 ≈ 1011.67 × 0.978 = 989. Weekly mean = (6070 + 989)/7 = 7059/7 = **1008.4 ≈ 1008**.

Sequence 953.1 → 917.1 → 1050 → **1008 (−4.0%)** — **off the series high** set last week. Mon–Sat to Mon–Sat the fall is 1052.83 → 1011.67 = **−3.9%**, so the direction does not depend on the Sunday estimate.

**Clearance rate** (confirmations/day ÷ stock): (503/7)/1008 = 71.857/1008 = **0.07129**, against (508/7)/1050 = 72.571/1050 = 0.06911 ⇒ **+3.2%**.
**Implied case residence time** R = stock ÷ confirmations/day: 1008/71.857 = **14.028 d**, against 1050/72.571 = 14.468 ⇒ **−3.0%**. *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day: 1008/(263/7) = 1008/37.571 = **26.829 d**, against 1050/(285/7) = 1050/40.714 = 25.789 ⇒ **+4.0%**.

⇒ **Mirror image of last week again: the case pipeline shortened modestly, the death pipeline lengthened modestly.** As last run, the death proxy borrows a case-side stock, so its rise is driven mainly by deaths/day falling (40.71 → 37.57), not by a deeper queue; the two death routes in §3.5 are therefore **not independent**, and I say so there.

**Is the inflow still rising?** inflow ≈ Δstock/day + confirmations (+ discards).
*Mean route:* current (1008 − 1050)/7 = −6.00 + 71.86 = **65.9**/day; previous week (1050 − 917.14)/7 = +18.98 + 72.57 = 91.6/day ⇒ **−28%**.
*Endpoint route:* stock 10-25 est 1032 → 11-01 est 989: (989 − 1032)/7 = −6.14 + 71.86 = **65.7**/day; previous 937 → 1032: +13.57 + 72.57 = 86.1 ⇒ **−24%**.
**Both routes agree in sign and nearly in size: inflow is down ~25%**, fully reversing last week's +15…+43%.

**Outcome-side corroboration.** Recovered throughput: 23.0/day (w/e 10-18) → 2684 − 2550 = 134 ⇒ 19.1/day (w/e 10-25) → current 2824 − 2684 = 140 over six days = 23.33/day; Sunday recovered increments 20 (10-18) and 14 (10-25) against Mon–Sat means 23.50 and 20.00 ⇒ ratios 0.851 and 0.700, mean 0.776 ⇒ Sunday ≈ 18 ⇒ week ≈ 158 ⇒ **22.6/day**, back to within 2% of the series high. The outcome pipeline sped up in step with the clearance rate.
Pending-outcome reservoir (cases − deaths − recovered): 2400 (25.12%) at 10-18 → 2453 (24.62%) at 10-24 → 10467 − 5103 − 2824 = **2540 (24.27%)** at 10-31: level still growing with the epidemic, share still falling.
**CFR checks.** Crude: 0.48179 (10-18) → 4887/10060 = 0.48578 (10-25) → 5103/10467 = **0.48753** (10-31) — flat to within 1.2% over two weeks.
**Incremental CFR ÷ cumulative CFR**: w/e 10-18 (221/486)/0.48179 = **0.9439**; w/e 10-25 (285/508)/0.48578 = 0.56102/0.48578 = **1.1549**; current (263/503)/0.48753 = 0.52286/0.48753 = **1.0725**. Recomputed on the six **observed** days only, free of any Sunday extrapolation: (216/407)/0.48753 = 0.53071/0.48753 = **1.0886** — same answer, so this signal does not depend on my Sunday estimate. **The catch-up pulse peaked at 1.155 and has retreated to ~1.07–1.09, still above 1.** This is the only *direct* case-vs-death delay signal available and it drives the partial re-widening of the case–death curve gap (§3.5).

### 3.3 Growth factor for the cohort weights

Four channels for the weekly incidence ratio r: booked cases ratio **0.990**; trailing-7 windows flat (508 → 503, mean 512); booked deaths **0.923** (a delay signal, not an incidence signal — §3.5); inflow proxy **−24% to −28%**, both routes agreeing. Bookings **over**-state incidence when the delay curve is *shortening* — and §3.2 says it shortened slightly — so I resolve **just below** the booked ratio to **r = 0.97/week**, 90% range 0.85–1.12.
*Judgement call and its weakness:* r has now been revised in both directions in three consecutive runs (1.00 → 1.08 → 0.97). It is the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it.

g = r^(1/7): ln 0.97 = −0.030459; /7 = −0.0043513; exp(−0.0043513) = **0.995658**.
Cohort weights w_i = g^i, i = 0 (oldest, 10-26) … 6 (newest, 11-01):
1.000000, 0.995658, 0.991335, 0.987031, 0.982745, 0.978478, 0.974230.
Σw = 1.000000 + 0.995658 = 1.995658; +0.991335 = 2.986993; +0.987031 = 3.974024; +0.982745 = 4.956769; +0.978478 = 5.935247; +0.974230 = **6.909477**.
These weights now tilt *away* from the youngest days (r < 1), which lowers horizon 0 by about 0.002 relative to flat weights — the opposite tilt to last run.

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677): R = 14.028 ⇒ m = 0.4677 × 14.028 = 0.4677 × 14 = 6.5478, + 0.4677 × 0.028 = 0.013096 ⇒ **6.561 d**. This route is **independent of r**.
- *Deficit route*: at last week's adopted curve (m = 6.70, E[d] = 8.30, E/m = 1.2394) and r = 0.97, expected bookings = 508 × 0.97 = 492.8 against **503** adopted ⇒ **surplus 10.2** at I ≈ 72/day ⇒ ΔE ≈ −10.2/72 = **−0.142 d** ⇒ E ≈ 8.158 ⇒ m ≈ 8.158/1.2394 = **6.582 d**.

The two routes agree to within **0.3%** (last run 3.5%, the run before 5.7%). **Adopted median m = 6.60 days** (prior 6.70, **−1.5%**), marginally above the 6.571 midpoint.
*Why shorten:* isolation stock off its series high (−4.0%, and −3.9% on the Sunday-free Mon–Sat comparison), clearance +3.2%, residence −3.0%, recovered throughput back near its series high, inflow down ~25% on both routes, the GitHub mirror advanced eight days, and last week's unpublished final day (10-25) duly healed.
*Why not shorten more:* the week's last day is again unpublished at the cutoff; the 10-30 deaths cell is missing; 10-07/10-08 still carry no cases/deaths cells after 24–25 days; and §6.3 records that this stock/throughput ratio oscillates week to week, so a one-week improvement is weak evidence.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time by 6.60/6.70 = 0.985075, i.e. F_new(d) = F_old(1.015152 d), then multiply by 0.962/0.960 = **1.0020833** to move the asymptote from 0.960 to **0.962**.
Worked example, d = 3: 3 × 1.015152 = 3.045455 ⇒ F_old = .195 + 0.045455 × (.276 − .195) = .195 + .003682 = .198682; × 1.0020833 = .199096 ⇒ **.199**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .066 | .125 | .199 | .282 | .368 | .452 |

continuing .531 .601 .661 .713 .757 .793 .823 (d = 7…13); .847 .866 .881 .894 .905 .914 .921 (14…20); .927 .932 .936 .939 .943 .946 .949 (21…27); .950 .951 .952 .952 .954 .955 .957 (28…34); asymptote **0.962**.
Median check: F(6) = .452, F(7) = .531 ⇒ 6 + (0.500 − 0.452)/0.079 = 6 + 0.608 = **6.61 d** ✓. E[d] ≈ 8.30 × (6.60/6.70) = **8.18 d**.
*Asymptote raised 0.960 → 0.962 because* the 10-25 Sunday report appeared exactly as Branch A predicted, the mirror advanced eight days, the queue is off its high, and there have been no downward revisions for 26 days. *Not raised further because* 10-07/10-08 are permanently blank, the 10-30 deaths cell is missing, and the suspect channels remain dark.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653): R_d = 26.829 ⇒ m_d = 0.3653 × 26.829 = 8.0487 + 1.60974 + 0.134145 + 0.0080487 = **9.801 d**.
- *Deficit route*: at the prior curve (m_d = 9.50, E_d = 11.44, E_d/m_d = 1.2039) and r_d = 0.97, expected = 285 × 0.97 = 276.45 against **263** adopted ⇒ **shortfall 13.45** at I_d ≈ 37.6/day ⇒ ΔE_d ≈ +13.45/37.6 = **+0.358 d** ⇒ E_d ≈ 11.80 ⇒ m_d = 11.80/1.2039 = **9.80 d**.

The two routes land on the **same value**. **Adopted median m_d = 9.80 days** (prior 9.50, **+3.2%**).
*Judgement call, stated plainly:* the exact agreement is less impressive than it looks, because the routes are **not independent** — R_d uses deaths/day in its denominator and the deficit route uses the same increment, so both are driven by the single fact that booked deaths fell 285 → 263. The reading I adopt is that last week's surge was an attribution-catch-up **pulse** that has now largely cleared, leaving the underlying death-reporting delay a little longer than the pulse made it look but still shorter than the 10.30 d of two runs ago. The supporting evidence is that the pulse decayed smoothly (trailing-7 deaths 285 → 282 → 273 → 265 → 269 → 262, no spike down either), cases stayed flat, the incremental-CFR ratio retreated 1.155 → 1.073 without falling below 1, and the pending-outcome share kept falling. What I still cannot do is separate attribution timing from true mortality — see §7(ii).
I use r_d = 0.97 (not the booked 0.923) because true death occurrence should track case occurrence; reading the booked fall as a delay signal rather than an incidence signal is exactly what the deficit route is for.
⇒ **case–death curve gap 9.80 − 6.60 = 3.20 d** (last week 2.80 d, the week before 3.95 d).

**Curve.** F_d(d) = prior F_d rescaled in time by 9.80/9.50 = 1.031579, i.e. F_d_new(d) = F_d_old(0.969388 d), then × 0.934/0.936 = 0.997863, asymptote **0.934**:
.021 .050 .084 .126 .174 .230 .288 (d = 0…6); .347 .404 .459 .513 .562 .606 .646 (7…13); .682 .715 .744 .769 .790 .808 .823 (14…20); .835 .847 .857 .866 .874 .879 .885 (21…27); .890 .895 .899 .902 .906 .909 .912 (28…34).
Median check: F_d(9) = .459, F_d(10) = .513 ⇒ 9 + (0.500 − 0.459)/0.054 = 9 + 0.759 = **9.76 d** ✓. E_d ≈ 11.44 × (9.80/9.50) = **11.80 d**.
*Asymptote trimmed 0.936 → 0.934* because the death pipeline lengthened slightly, the 10-30 deaths cell is missing (a death-specific gap, and the metadata's alternative value for it is corrupt — §1.2), and the suspected-deaths channel has now been dark **112 days** (07-11 → 10-31).

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights and Σw = 6.909477.

### Cases

**Horizon 0, Branch A** (ages 6,5,4,3,2,1,0 against w_0…w_6):
.452×1.000000 = .452000; .368×0.995658 = .366403; .282×0.991335 = .279556; .199×0.987031 = .196419; .125×0.982745 = .122843; .066×0.978478 = .064580; .022×0.974230 = .021433.
Sum = **1.503234**; /6.909477 = 0.217561 ⇒ h0_A = **0.782439**.
**Horizon 0, Branch B** (ages 5…0 on days 0…5, day 6 at zero):
.368 + .282×0.995658 = .280776 + .199×0.991335 = .197276 + .125×0.987031 = .123379 + .066×0.982745 = .064861 + .022×0.978478 = .021527 ⇒ Sum = **1.055819**; /6.909477 = 0.152807 ⇒ h0_B = **0.847193**.
**Blend 0.92/0.08:** 0.92 × 0.782439 + 0.08 × 0.847193 = 0.719844 + 0.067775 = **0.787619**.

**+1** (ages 13…7): .823000 + .793×0.995658 = .789557 + .757×0.991335 = .750441 + .713×0.987031 = .703753 + .661×0.982745 = .649595 + .601×0.978478 = .588065 + .531×0.974230 = .517316 ⇒ Sum **4.821727**; /6.909477 = 0.697814 ⇒ still **0.302186**.
**+2** (ages 20…14): .921000+.910031+.897158+.882406+.865798+.847362+.825173 = **6.148928**; /6.909477 = 0.889912 ⇒ still **0.110088**.
**+3** (ages 27…21): .949000+.941892+.934729+.926822+.919849+.911942+.903111 = **6.487345**; /6.909477 = 0.938905 ⇒ still **0.061095**.
**+4** (ages 34…28): .957000+.950853+.945734+.939654+.935573+.930533+.925519 = **6.584866**; /6.909477 = 0.953019 ⇒ still **0.046981**.
Increments: +1 = 0.787619 − 0.302186 = 0.485433; +2 = 0.192098; +3 = 0.048993; +4 = 0.014114. Σ = 0.740638; + residual 0.046981 = 0.787619 ✓.

**Two adopted adjustments.**
1. **Residual 0.043** (curve implies 0.0470; prior adopted 0.046 against a curve 0.0493, ratio 0.933). I use ratio **0.92** ⇒ 0.0470 × 0.92 = 0.0432 ⇒ **0.043**. *Below the curve:* the series demonstrably self-heals — the 10-25 Sunday row arrived, the mirror advanced eight days, and INSP has never revised a figure down (`outdated_INSP_reports.csv`: 5 supersessions, none in 26 days). *Lower than last run's 0.046:* the queue is off its high, clearance and recovered throughput both improved, residence fell 3.0%. *Not lower still:* 83 dumpless days of material are ageing somewhere, 10-07/10-08 are permanently blank, the 10-30 deaths cell is missing, and the suspect channels are dark (suspected cases frozen at 08-04 = **88 days**; under-investigation likewise; suspected deaths at 07-11 = **112 days**).
   Rescale Σlate to 0.788 − 0.043 = 0.745: factor 0.745/0.740638 = 1.005889 ⇒ +1 = 0.488292, +2 = 0.193229, +3 = 0.049282, +4 = 0.014197 (Σ = 0.745000 ✓).
2. **Shave +1 by 2.5%** (0.012207), loading +0.0068 / +0.0036 / +0.0018 onto +2/+3/+4. *For the shave:* the curve-based +1 has over-predicted in every prior run. *Smaller than last run's 3.0%:* the two m routes now agree to 0.3%, so less correction is warranted, and the one-day publication slip at 11-01 again pushes material *into* week +1. This judgement call rests on the §6 scoring record.

| cases | +1 (11-08) | +2 (11-15) | +3 (11-22) | +4 (11-29) |
|---|---|---|---|---|
| `late_report_fraction` | **0.476** | **0.200** | **0.053** | **0.016** |
| `still_unreported_fraction` | **0.312** | **0.112** | **0.059** | **0.043** |

Coherence: 0.476 + 0.200 + 0.053 + 0.016 = 0.745; + 0.043 = **0.788** ✓; cumulative 0.788 − 0.476 = 0.312 → 0.112 → 0.059 → 0.043 ✓ (non-increasing ✓).

### Deaths

**Horizon 0, Branch A**: .288×1.000000 = .288000; .230×0.995658 = .229001; .174×0.991335 = .172492; .126×0.987031 = .124366; .084×0.982745 = .082551; .050×0.978478 = .048924; .021×0.974230 = .020459 ⇒ Sum **0.965793**; /6.909477 = 0.139778 ⇒ h0_A = **0.860222**.
**Branch B**: .230000+.173244+.125008+.082911+.049137+.020548 = **0.680848**; /6.909477 = 0.098538 ⇒ h0_B = **0.901462**.
**Blend 0.92/0.08:** 0.92 × 0.860222 + 0.08 × 0.901462 = 0.791404 + 0.072117 = **0.863521**.

**+1**: .646000+.603369+.557130+.506347+.451080+.395305+.338058 = **3.497289**; /6.909477 = 0.506144 ⇒ still **0.493856**.
**+2**: .823000+.804492+.783155+.759027+.731162+.699612+.664425 = **5.264873**; /6.909477 = 0.761978 ⇒ still **0.238022**.
**+3**: .885000+.875184+.866427+.854769+.842213+.828771+.813482 = **5.965846**; /6.909477 = 0.863429 ⇒ still **0.136571**.
**+4**: .912000+.905053+.898150+.890302+.883488+.875738+.867065 = **6.231796**; /6.909477 = 0.901920 ⇒ still **0.098080**.
Increments: +1 = 0.369665, +2 = 0.255834, +3 = 0.101451, +4 = 0.038491; Σ = 0.765441; + 0.098080 = 0.863521 ✓.

**Residual 0.080.** The curve implies 0.0981 (2.09× the cases curve residual 0.0470). Last run I set the adopted deaths residual at **1.72×** the adopted cases residual; this run the death curve **lengthened relative to cases** (gap 2.80 → 3.20 d; incremental-CFR ratio 1.155 → 1.073), so I raise the multiple to **1.85×** ⇒ 1.85 × 0.043 = 0.0796 ⇒ **0.080**. It stays well below the curve value for the same self-healing reasons as cases. The level it keeps reflects the deeper unobserved death queue: suspected deaths dark **112 days**, **2540** confirmed cases carrying no recorded outcome at 10-31 (up from 2453 at 10-24), and the missing 10-30 deaths cell.
Rescale Σlate to 0.864 − 0.080 = 0.784 (factor 0.784/0.765441 = 1.024246): +1 = 0.378629, +2 = 0.262037, +3 = 0.103911, +4 = 0.039424. Shave +1 by the **same relative 2.5%** (0.009466), loading +0.0053/+0.0028/+0.0014.

| deaths | +1 (11-08) | +2 (11-15) | +3 (11-22) | +4 (11-29) |
|---|---|---|---|---|
| `late_report_fraction` | **0.369** | **0.267** | **0.107** | **0.041** |
| `still_unreported_fraction` | **0.495** | **0.228** | **0.121** | **0.080** |

Coherence: 0.369 + 0.267 + 0.107 + 0.041 = 0.784; + 0.080 = **0.864** ✓; cumulative 0.864 − 0.369 = 0.495 → 0.228 → 0.121 → 0.080 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Third driver: the publication branch** (0.92/0.08 on an 11-01 report existing). Folded into the *central value* of horizon 0 as a blend and contributing to its upper tail; by construction it vanishes from +1 onward.
- **Fourth driver: an unmodelled batch release.** 83 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.055 at p95, +0.034 p90, +0.020 p85, +0.012 p80, +0.006 p75, +0.003 p70, +0.001 p65, 0 below) and a smaller one to cases `late_+3` (+0.008 p95, +0.004 p90, +0.002 p85).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases `late_+1` and deaths `late_+1` (both *decreasing* in m) and deaths `late_+2` (which peaks near p75) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. For deaths `late_+2` the sorted median (0.2643) sits below the median-path value (0.2670); I shift the whole sorted set by **+0.0027** so the reported median matches the median scenario and the §4 identity is preserved for the medians. This is a deliberate re-centring, as in the prior run.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ±0.02 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 6.60, spread 0.76×–1.40× — **narrower than the prior's 0.73×–1.46×**, because the residence and deficit routes now agree to 0.3% (vs 3.5%) and both the stock and the inflow moved in the same direction on both of their own sub-routes: p05 5.00, p10 5.40, p15 5.65, p20 5.85, p25 6.02, p30 6.16, p35 6.30, p40 6.40, p45 6.50, **p50 6.60**, p55 6.72, p60 6.85, p65 7.00, p70 7.18, p75 7.40, p80 7.66, p85 8.02, p90 8.52, p95 9.25 days.
**For m_d (deaths)**, median 9.80, spread 0.70×–1.52% → 0.70×–1.52×, i.e. p05 6.85 … p95 14.90 — still wider in relative terms than cases, because the two death routes are not independent (§3.5) and because attribution timing cannot be separated from a genuine mortality change: p05 6.85, p10 7.55, p15 8.00, p20 8.35, p25 8.63, p30 8.88, p35 9.10, p40 9.32, p45 9.55, **p50 9.80**, p55 10.07, p60 10.37, p65 10.70, p70 11.08, p75 11.52, p80 12.06, p85 12.76, p90 13.65, p95 14.90 days.

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at four anchor scales per metric in the prior run; because the family is the *same* one-parameter stretch family, I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the prior family's interpolated value at the same m). Δ absorbs the three things that changed — cohort weights (r 1.08 → 0.97), asymptote, branch blend — none of which is strongly m-dependent, so a constant shift is the right first-order correction.

*Cases.* Prior family anchors (m = 4.90, 6.70, 8.00, 9.80) and segment slopes per day: 4.90→6.70 h0 0.045056, S1 0.070222, S2 0.023778, S3 0.009556, S4 0.004778; 6.70→8.00 h0 0.027692, S1 0.065692, S2 0.035077, S3 0.017846, S4 0.009000; 8.00→9.80 h0 0.018500, S1 0.056000, S2 0.040667, S3 0.018222, S4 0.012222. Family value at m = 6.60: h0 0.7939, S1 0.3063, S2 0.1131, S3 0.0636, S4 0.0488. My exact values at 6.60 (§4): 0.7876, 0.3022, 0.1101, 0.0611, 0.0470 ⇒ **Δ = (−0.0063, −0.0041, −0.0030, −0.0025, −0.0018)**, all in the expected direction (lower growth tilt, higher asymptote, higher Branch-A weight ⇒ less unreported).
*Deaths.* Prior family anchors (6.45, 9.50, 11.80, 14.80) and slopes: 6.45→9.50 h0 0.024656, S1 0.059377, S2 0.033344, S3 0.015279, S4 0.007508; 9.50→11.80 h0 0.012565, S1 0.044391, S2 0.040217, S3 0.021783, S4 0.012435; 11.80→14.80 h0 0.007433, S1 0.031433, S2 0.037367, S3 0.027300, S4 0.016100. Family at m_d = 9.80: 0.86697, 0.49382, 0.23777, 0.13574, 0.09673; my exact values 0.8635, 0.4939, 0.2380, 0.1366, 0.0981 ⇒ **Δ = (−0.0035, 0.0000, +0.0003, +0.0008, +0.0014)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved): cases h0 **+0.0004**, still_+1 **+0.0098**, +2 **+0.0019**, +3 **−0.0021**, +4 **−0.0040**; deaths h0 **+0.0005**, still_+1 **+0.0011**, +2 **−0.0100**, +3 **−0.0156**, +4 **−0.0181**.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor |p − 50|/45): cases h0 ∓0.008; cases still_+3 ∓0.004; cases still_+4 ∓0.015; cases `late_+1` ±0.016 (shave-size uncertainty); deaths h0 ∓0.010; deaths still_+3 ∓0.007; deaths still_+4 ∓0.019; deaths `late_+1` ±0.014. All are **smaller than last run's** because the route agreement improved.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.708–0.860** (width 0.152, against the prior's 0.168); still_+1 0.200–0.474; still_+4 0.020–0.086. Deaths: h0 **0.785–0.922** (width 0.137, against the prior's 0.150); still_+1 0.324–0.681; still_+4 0.037–0.174. Both bands narrowed, which is the deliberate consequence of two consecutive weeks in which the independent routes converged; the deaths band remains the wider of the two in relative terms because the death signal has now reversed direction twice in three runs.

---

## 6. Scoring the prior (`2026-10-27`) and what I changed

The prior forecast the **w/e 10-25 cohort** from an anchor at 10-24. Its headline (0.798 of that cohort's eventual cases unreported at 10-25) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries.

1. **Its publication branch was right.** It put 0.88 on a 10-25 SitRep existing; the 10-25 row is now in the series (10060 / 4887). **Change:** branch weight raised to **0.92/0.08**.
2. **Its Sunday extrapolations were good for cases, slightly high for deaths.** It adopted **510** cases (realised **508**, error **+0.4%**) and **295** deaths (realised **285**, error **+3.5%**). The error came from shading the death Sunday ratio to 1.40 when the realised 10-25 ratio was **1.155**. **Change:** this run I shade the death ratio to **1.30** (last-three mean 1.319) while keeping 1.40 for cases, and I again report both routes (502 vs 504 for cases; 263 vs 263 for deaths).
3. **Its case-pipeline lengthening was about right in level but the direction reversed again.** It adopted m = 6.70 on a deepening queue; the realised week gives 6.561 (residence) and 6.582 (deficit). So the lengthening was real but has partly unwound. This is the **second** consecutive week in which the stock/throughput ratio flipped sign — the oscillation lesson recorded in the 10-20 and 10-27 files holds. **Change:** m moved only slightly, to **6.60**, and I continue to lean on the r-independent residence route.
4. **Its r = 1.08 call was too high.** It resolved r *above* the booked ratio on a lengthening curve; realised booked growth was 508/486 = 1.045 and this week's bookings are flat (503), with the inflow proxy now −25% on both routes. **Change:** r = **0.97**, resolved just *below* the booked 0.990, and flagged again (now explicitly, three revisions in three runs) as the weakest input, with §5 not leaning on it.
5. **Its deaths call was directionally right but overdone.** It cut m_d 10.30 → 9.50 and narrowed the gap to 2.80 d on an incremental-CFR ratio of 1.155 — treating the +29% death-booking surge as catch-up. The catch-up reading is now **corroborated**: the pulse decayed smoothly (trailing-7 deaths 285 → 262; booked deaths −7.7%; CFR ratio back to 1.073) rather than persisting as a true mortality step. But the cut was too deep: both routes now give **9.80**. **Change:** m_d back to **9.80**, gap re-widened to **3.20 d**, deaths/cases residual multiple **1.72 → 1.85**, deaths asymptote **0.936 → 0.934**. Its `late_+1` for deaths (0.378) looks about right against a week whose death bookings eased; mine is 0.369.
6. **Its implied-count arithmetic held up.** It put the cases backfill trickle at 57.4/day; recomputed on realised data (booked 508, true ≈ 529, its h0 0.798) the trickle was **57.3/day**, so that internal check reproduces to 0.2%.
7. **Its interval widths look defensible but slightly generous.** Both of its 90% h0 intervals comfortably contain the values I would now adopt. Given that the independent routes have converged two weeks running, I **narrowed** both (cases 0.168 → 0.152, deaths 0.150 → 0.137) rather than holding them.

**Changes made as a result.** (i) m 6.70 → **6.60**; (ii) m_d 9.50 → **9.80**, gap 2.80 → **3.20 d**; (iii) r 1.08 → **0.97**, resolved below the booked ratio; (iv) cases asymptote 0.960 → **0.962** and residual 0.046 → **0.043** on the demonstrated self-healing; (v) deaths asymptote 0.936 → **0.934** and residual multiple 1.72 → **1.85**; (vi) branch 0.88 → **0.92**; (vii) death Sunday ratio shade 1.40 → **1.30**; (viii) +1 shave 3.0% → **2.5%**; (ix) both metrics' intervals **narrowed**; (x) the corrupt 10-30 metadata deaths value (5372) explicitly rejected in favour of the series.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 503/0.962 = **523**. *Propagated route:* w/e 10-25 booked 508 at last run's asymptote 0.960 ⇒ true ≈ 529; × r = 0.97 ⇒ **513**. The two routes agree within 2% (last week they differed by 23% on deaths). Adopt **≈ 518 true cases** in 10-26…11-01 (roughly 445–595).
*Deaths, direct:* 263/0.934 = **282**; *propagated:* 285/0.936 = 305 × 0.97 = **295**. The direct route is now the **lower** of the two — the reverse of last week — because last week's booked deaths were inflated by the catch-up pulse, so the propagated base over-states the current cohort. Adopt **≈ 275** (roughly 225–330), leaning to the direct route this time for exactly the symmetric reason I leaned to the propagated route last time.
**Implied arrivals (medians × cohort).** Cases — not yet reported at 11-01 ≈ **408**; arriving in week +1 ≈ 247, +2 ≈ 104, +3 ≈ 27, +4 ≈ 8; still outstanding after four weeks ≈ **22**. Deaths — ≈ **238** outstanding at 11-01; +1 ≈ 101, +2 ≈ 73, +3 ≈ 29, +4 ≈ 11; ≈ **22** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.788) × 518 = **110** cases, so of the ≈ **503** booked during 10-26…11-01, ≈ **393 (78%) were late reports for earlier cohorts** = **56.1/day**. The same statistic for w/e 10-25 recomputed on realised data (booked 508, true ≈ 529, prior h0 0.798 ⇒ on-time 107) is 401/7 = **57.3/day**. The backfill stream is **flat (−2%)** — a steady-state pipeline, consistent with the queue coming off its high without a dump.
For deaths: on-time = (1 − 0.864) × 275 = **37**, so of ≈ 263 booked, ≈ **226 (86%)** were late reports for earlier cohorts = **32.3/day**, against (285 booked, true ≈ 305, prior h0 0.863 ⇒ on-time 42) 243/7 = **34.7/day** for w/e 10-25. **−7%** — the quantitative expression of the attribution pulse easing, and the internal consistency check on this run's slightly lengthened death curve.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so the two death routes are not independent (§3.5).
(ii) **Attribution timing cannot be separated from true mortality.** This remains the largest unresolved question, though it is now better constrained than last run: a one-week +29% followed by a −8% retreat with flat cases and a stable crude CFR is far more consistent with a catch-up pulse than with a mortality step. A date-of-death field would settle it; there is none, so the deaths intervals stay the wider of the two.
(iii) **Testing scale-up cannot be assessed at all** — no test-count, lab-capacity or turnaround series exists in the repo, so I cannot separate "a shallower queue because fewer people are being tested" (the inflow proxy is down ~25%) from "a shallower queue because processing sped up". That confounder is the main reason the cases m interval still spans 5.00–9.25 d despite the two routes agreeing to 0.3%.
(iv) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 83-dumpless-day count.
(v) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**88 days**), `national_cumulative_suspected_deaths` at 07-11 (**112 days**).
(vi) **Final-day and tail fragility** — the 11-01 figure is extrapolated, not observed, and is the single largest arithmetic assumption in §3.1; the incremental-CFR signal of §3.2 was deliberately recomputed on the six observed days to show it does not depend on that extrapolation. The 10-30 deaths cell is blank and the only alternative value in the repo for it is corrupt (§1.2). 10-07/10-08 still carry no cases/deaths cells after 24–25 days. 10-30 and 10-31 rest on the INSP fallback alone, with no independent mirror cross-check (the mirror stops at 10-29, where it matches the series exactly).
(vii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are the prior run's exactly-computed family table shifted by a constant Δ, rather than four fresh full-table evaluations. Δ is pinned to my own exact median computation, so the median row is exact and the tails carry a small (≲0.003) approximation error, far inside the quoted intervals.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.476+0.200+0.053+0.016 = 0.745, +0.043 = 0.788 = h0; deaths 0.369+0.267+0.107+0.041 = 0.784, +0.080 = 0.864 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.708/0.200/0.074/0.040/0.020, p25 0.757/0.271/0.098/0.051/0.032, p50 0.788/0.312/0.112/0.059/0.043, p75 0.816/0.365/0.139/0.075/0.058, p95 0.860/0.474/0.211/0.110/0.086; deaths p05 0.785/0.324/0.128/0.067/0.037, p25 0.833/0.430/0.187/0.097/0.059, p50 0.864/0.495/0.228/0.121/0.080, p75 0.891/0.571/0.297/0.162/0.112, p95 0.922/0.681/0.424/0.256/0.174); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §4 offsets and the §5 ladder; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata, or `outdated_INSP_reports.csv`.
