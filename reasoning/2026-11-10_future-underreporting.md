# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-11-10 · **information cutoff** 2026-11-10T00:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-11-10.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series, now running through **2026-11-07**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — re-read fresh this run (not carried forward). GitHub mirror (`INRB-UMIE/BDBV2026-Data`) now reaches **2026-11-06** (10878 cases / 5302 deaths / 2919 recovered / 1016 in isolation), **eight days further than last run's 10-29**, matching the series exactly at 11-06. **2026-11-07 comes from the INSP SitRep fallback** (N°177, `insp_fallback.date` = 2026-11-07: 10920 / 5323 / 2940 / 1010), i.e. the newest report the pipeline saw is Saturday's and **no 2026-11-08 (Sunday) report is in the repo at the cutoff**. Suspected-case / suspected-death / under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04).
3. `data/processed/outdated_INSP_reports.csv` — still 5 rows, newest `moved_at` **2026-10-05**. **No report superseded in 36 days**; no downward-revision event in the current window, so all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-11-03.csv` and `reasoning/2026-11-03_future-underreporting.md` — the prior round for this task (scored in §6; its curves are the base shape I rescale, not copied as answers). No `prior_forecasts/` mount this run, per the contract.
5. Calibration constants inherited through the run chain (2026-09-15 → 2026-11-03 future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), calibrated on the 2026-08-25 run.

**Data-quality notes re-derived this run (last round's notes are NOT carried forward).**
- **The 2026-10-30 deaths cell, blank last round, is now populated: 5058.** The metadata `github_parser_conflicts` entry for 2026-10-30 records `github_value = 5058`, `parser_value = 5372`, `resolution: github_retained`. 5058 is internally consistent with the series (10-29 = 5026 → 10-30 = 5058 → 10-31 = 5103); 5372 remains the corrupt parse. **This healing is the single most direct backfill observation available in the repo this run** and is what moves the asymptotes up in §3.4/§3.5.
- **A new hole: the series has no row at all for 2026-11-02** (it jumps 11-01 → 11-03). The 11-01→11-03 step (+136 cases / +72 deaths) covers two calendar days. I treat the 11-01/11-02 weekend as a *publication-timing* hiccup that healed on 11-03 (arithmetic in §3.1), not as a loss of cases.
- 2026-10-07 / 2026-10-08 still carry no cases/deaths cells after **34–35 days** — those look permanent.
- A further metadata/series disagreement, noted as required: at 2026-11-06 the metadata records `github_value = 10878` vs `parser_value = 10879` cases and 2919 vs 2935 recovered, `github_retained`. The series carries the GitHub values; the discrepancies are ≤ 16 and immaterial to any fraction below. **I use the series throughout.**

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator exists anywhere in `data/processed/`. See §7 for what that forecloses. Only population-level surveillance aggregates were used; no operational, clinical or laboratory-method material was read or relied on.

---

## 2. Frame

- **anchor_date = 2026-11-07** — latest date on or before the cutoff with a reported cumulative confirmed figure. **anchors: cases 10920, deaths 5323** (also recovered 2940, suspects in isolation 1010).
- **current_week_ending = 2026-11-08** (latest Sunday ≤ forecast_date 2026-11-10). **The week extends one day past the anchor**, as in the last four runs.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-11-02 … 2026-11-08** that will eventually be reported as confirmed. Index cohort days i = 0 (11-02) … 6 (11-08).
- Horizons: 0 = reported by 11-08; **+1 = 2026-11-15, +2 = 2026-11-22, +3 = 2026-11-29, +4 = 2026-12-06** (the four Sundays strictly after forecast_date, per the runtime contract).
- **Publication branch.** No 11-08 SitRep is in the repo at the cutoff. Branch A = a Sunday report exists (horizon 0 measured at cohort-day ages 6…0); Branch B = no Sunday publication (horizon 0 measured at the Saturday state). Branch A has now been right **four runs running** — the 11-01 row *is* in the series (10532 / 5126). I therefore use **0.94 / 0.06** (prior 0.92/0.08). Branches converge by week +1, so the branch affects **only** horizon 0 and, through it, `late_+1`.
  *Caveat put in the right place:* the 11-01 Sunday *was* published but **partially** (increment only +65 cases vs a ~95 trend, and 11-02 then vanished). I handle that by cutting the Sunday-size shade in §3.1, not by cutting the branch weight — the publication event happened; its size was small.
- **Age geometry.** Under Branch A at 11-08, cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 6/7 days observed

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 10-04 | 8603 | 487 | 4148 | 224 |
| 10-11 | 9066 | 463 | 4381 | 233 |
| 10-18 | 9552 | 486 | 4602 | 221 |
| 10-25 | 10060 | 508 | 4887 | 285 |
| 11-01 | 10532 | **472** | 5126 | **239** |
| **11-08 (current, 6 of 7 days observed)** | 10920 @ 11-07 | **388 + Sunday** | 5323 @ 11-07 | **197 + Sunday** |

**Daily increments inside the cohort week** (cases): 11-02+11-03 together **+136** (no 11-02 row), 11-04 +73, 11-05 +62, 11-06 +75, 11-07 +42. Sum 136+73+62+75+42 = **388** ✓ (= 10920 − 10532).
Deaths: 11-02+11-03 +72, 11-04 +32, 11-05 +37, 11-06 +35, 11-07 +21. Sum 72+32+37+35+21 = **197** ✓ (= 5323 − 5126).

**The 11-01/11-02 publication hiccup, quantified.** Sunday 11-01 booked only +65 cases against a Mon–Sat mean of 407/6 = 67.83 for that week (ratio 0.958, vs 1.408/1.496/1.398 on the three previous Sundays). 11-02 then produced no row at all, and 11-03 booked +136 over two days. Over the three days 11-01…11-03: 65 + 136 = **201 cases in 3 days = 67.0/day**, i.e. exactly the weekday trend. **Nothing was lost; it was displaced by up to two days.** The same for deaths: 23 + 72 = 95 over three days = 31.7/day against a 36.0/day Mon–Sat mean for w/e 11-01 — a mild genuine shortfall on top of the displacement.

**Sunday extrapolation (11-08).** Two routes, both now including the 11-01 observation.
- *Sunday-to-weekday-mean ratio (cases).* Sunday ratios: 10-11 1.408, 10-18 1.496, 10-25 1.398, **11-01 0.958**. Last-three mean = (1.496+1.398+0.958)/3 = 3.852/3 = 1.284; four-week mean = 5.260/4 = 1.315. Last run's 1.40 shade over-predicted the Sunday by 46% (§6.1), so I shade **down** to **1.25**. Current Mon–Sat mean 388/6 = 64.667 ⇒ Sunday ≈ 64.667 × 1.25 = **80.8**. Week ≈ 388 + 81 = **469**.
- *Sunday-share route.* Shares 88/463 = 0.1901, 97/486 = 0.1996, 96/508 = 0.1890, 65/472 = 0.1377; four-week mean = 0.7164/4 = **0.1791** ⇒ week = 388/(1 − 0.1791) = 388/0.8209 = **472.7**.

The two routes agree within 0.8%. **Adopt 470 booked cases for w/e 11-08** (plausible 440–505).

Deaths. Sunday ratios 1.436, 1.367, 1.155, **0.639**; last-three mean = 3.161/3 = 1.054, four-week mean 4.597/4 = 1.149. Shade to **1.10** (prior shade 1.30 over-predicted — §6.1). Current Mon–Sat mean 197/6 = 32.833 ⇒ Sunday ≈ 36.1. Week ≈ 197 + 36 = **233**. Share route: shares 0.1931, 0.1855, 0.1614, 23/239 = 0.0962; mean 0.15905 ⇒ 197/0.84095 = **234.2**. **Adopt 233 booked deaths.**

**Booked week-over-week ratios:** cases 470/472 = **0.996**; deaths 233/239 = **0.975**.

**Sunday-free Mon–Sat comparison — the primary channel this run** (no extrapolation, so immune to the §6.1 error):

| 6-day window | cases | deaths |
|---|---|---|
| 10-19 … 10-24 | 9964 − 9552 = **412** | 4841 − 4602 = **239** |
| 10-26 … 10-31 | 10467 − 10060 = **407** | 5103 − 4887 = **216** |
| 11-02 … 11-07 | 10920 − 10532 = **388** | 5323 − 5126 = **197** |

Ratios: cases 407/412 = 0.988 then 388/407 = **0.953**; deaths 216/239 = 0.904 then 197/216 = **0.912**. Cases booked −4.7% week on week, deaths −8.8%.

**Matched trailing-7-day windows, C(D) − C(D−7):**

| D | 10-31 | 11-01 | 11-03 | 11-04 | 11-05 | 11-06 | 11-07 |
|---|---|---|---|---|---|---|---|
| cases | 503 | 472 | 475 | 467 | 452 | 464 | **453** |
| deaths | 262 | 239 | 238 | 238 | 241 | 244 | **220** |

Case bookings 503 → 453 over seven days (ratio 0.901); the 11-07 reading is depressed because its base day 10-31 was a strong day (+53 cases / +45 deaths). Mean of the five readings 11-03…11-07 = (475+467+452+464+453)/5 = 2311/5 = **462.2**. Death bookings are flat around 238–244 for five readings then step to 220 for the same base-day reason; mean of 11-03…11-07 = (238+238+241+244+220)/5 = 1181/5 = **236.2**.

**Dumps.** Largest single-day case step in the cohort week is +75 (11-06) against 388/6 = 64.7/day — factor **1.16**; the 11-02/11-03 pair averages 68.0/day (factor 1.05). Largest single-day death step +37 (11-05) against 32.8/day — factor **1.13**. Both far below the measured reconciliation batches in the inherited inventory (07-22: +369 cases/+236 deaths; 08-09: +172/+95). **No reconciliation dump this week.** Days since the 08-09 batch: 22 (Aug) + 30 (Sep) + 31 (Oct) + 7 (Nov) = **90 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore keeps a right-tail allowance in the +2/+3 rows (§5), but nothing observed is one.

### 3.2 Backlog depth — the suspects-in-isolation stock

7-day means of `national_suspected_cases_in_isolation`:

- **w/e 10-18**: **917.14** (carried from the prior run's arithmetic, unchanged cells).
- **w/e 10-25**: Mon–Sat 1029+1041+1091+1130+1018+1008 = 6317 ⇒ /6 = 1052.83 (10-25 cell blank; Sunday estimated 1032) ⇒ weekly mean **≈ 1050**.
- **w/e 11-01 (now fully observed)**: 999+936+1052+1101+1002+980+961 = **7031** ⇒ /7 = **1004.43**. *(Last run estimated 1008 — a 0.4% error; that sub-method is reliable and is kept, §6.6.)*
- **w/e 11-08 (5 days observed: 11-03…11-07)**: 1056+1026+1020+1016+1010 = **5128** ⇒ /5 = 1025.6. 11-02 has no row; interpolating between 11-01 (961) and 11-03 (1056) gives **≈ 1010**. Mon–Sat mean = (5128 + 1010)/6 = 6138/6 = **1023.0**. Sunday 11-08: Sunday-to-Mon–Sat ratios 961/1011.67 = 0.950 (w/e 11-01) and 937/913.83 = 1.025 (w/e 10-18); leaning on the most recent, use 0.963 ⇒ 1023.0 × 0.963 ≈ **985**. Weekly mean = (6138 + 985)/7 = 7123/7 = **1017.6 ≈ 1018**.

Sequence 917.1 → 1050 → 1004.4 → **1018 (+1.4%)** — back up, though still below the 10-25 high. Mon–Sat to Mon–Sat: 1011.67 → 1023.0 = **+1.1%**, so the direction does not depend on either estimated cell.

**Clearance rate** (confirmations/day ÷ stock): (470/7)/1018 = 67.143/1018 = **0.06596**, against (472/7)/1004.43 = 67.429/1004.43 = 0.06713 ⇒ **−1.7%**.
**Implied case residence time** R = stock ÷ confirmations/day: 1018/67.143 = **15.161 d**, against 1004.43/67.429 = 14.896 ⇒ **+1.8%**. *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day: 1018/(233/7) = 1018/33.286 = **30.584 d**, against 1004.43/(239/7) = 1004.43/34.143 = 29.417 ⇒ **+4.0%**.

⇒ **Both pipelines lengthened this week**, the death side by rather more. This reverses last run's reading (which had the case side shortening) — and note that last run's R = 14.028 was 5.8% too short *because it used an over-estimated weekly booking* (503 instead of the realised 472). Recomputed on realised data, w/e 11-01's R was 14.896, so the "shortening" I reported last run was largely an artefact of the Sunday over-shade. That is the main methodological lesson of this round.

**Is the inflow still falling?** inflow ≈ Δstock/day + confirmations (+ discards).
*Mean route:* current (1018 − 1004.43)/7 = +1.94 + 67.14 = **69.1**/day; w/e 11-01 (1004.43 − 1050)/7 = −6.51 + 67.43 = **60.9**/day; w/e 10-25 (1050 − 917.14)/7 = +18.98 + 72.57 = **91.6**/day. So 91.6 → 60.9 → 69.1: down ~25% over two weeks, up 13% in the last one. **Noisy; I do not lean on it.**

**Outcome-side corroboration — a clear slowdown.** Recovered throughput: w/e 11-01 = 2834 − 2684 = 150 ⇒ **21.4/day**; w/e 11-08 observed 11-02…11-07 = 2940 − 2834 = 106 over six days = **17.67/day**. Sunday estimate (recent Sunday-to-weekday ratio ≈ 0.78) ≈ 14 ⇒ week ≈ 120 ⇒ **17.1/day**, i.e. **−20%** on the week. The outcome pipeline slowed in step with the clearance rate — an independent corroboration of the lengthening.
**Pending-outcome reservoir** (cases − deaths − recovered): 2540 (24.27%) at 10-31 → 10920 − 5323 − 2940 = **2657 (24.33%)** at 11-07: level still growing, share flat.
**CFR checks.** Crude: 4887/10060 = 0.48578 (10-25) → 5126/10532 = 0.48671 (11-01) → 5323/10920 = **0.48746** (11-07) — flat to within 0.4% over two weeks.
**Incremental CFR ÷ cumulative CFR**: w/e 10-25 **1.1549**; w/e 11-01 (239/472)/0.48671 = 0.50636/0.48671 = **1.0404**; current w/e 11-08 (233/470)/0.48746 = 0.49574/0.48746 = **1.0170**. Recomputed on the six **observed** days only, free of any Sunday estimate: (197/388)/0.48746 = 0.50773/0.48746 = **1.0416**. **The attribution catch-up pulse that peaked at 1.155 has continued to decay toward 1 (now ~1.02–1.04).** A *falling* ratio means deaths are accruing more slowly relative to cases, i.e. the death-reporting delay is lengthening relative to the case delay — which is why the case–death curve gap widens in §3.5. This is the only *direct* case-vs-death delay signal available.

### 3.3 Growth factor for the cohort weights

Channels for the weekly incidence ratio r: booked cases ratio 0.996 (contaminated by both weeks' Sunday estimates); **Sunday-free Mon–Sat ratio 0.953** (clean, primary); trailing-7 matched 453/503 = 0.901 (base-day artefact, see §3.1); inflow proxy +13% this week but −25% over two; recovered throughput −20% (a delay signal, not an incidence signal). Bookings **under**-state incidence when the delay curve is *lengthening* — and §3.2 says it lengthened — so I resolve **just above** the clean booked ratio, to **r = 0.97/week**, 90% range 0.85–1.10.
*Judgement call:* r was 0.97 last run too, and the realised clean booked ratio came in at 0.953 — so the prior call was about right and I keep it. It remains the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it.

g = r^(1/7): ln 0.97 = −0.030459; /7 = −0.0043513; exp(−0.0043513) = **0.995658**.
Cohort weights w_i = g^i, i = 0 (oldest, 11-02) … 6 (newest, 11-08):
1.000000, 0.995658, 0.991335, 0.987031, 0.982745, 0.978478, 0.974230.
Σw = 1.000000 + 0.995658 = 1.995658; +0.991335 = 2.986993; +0.987031 = 3.974024; +0.982745 = 4.956769; +0.978478 = 5.935247; +0.974230 = **6.909477**.

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677): R = 15.161 ⇒ m = 0.4677 × 15.161 = 0.4677 × 15 = 7.0155, + 0.4677 × 0.161 = 0.075300 ⇒ **7.091 d**. This route is **independent of r**. *(Sensitivity: on the Sunday-free throughput 388/6 = 64.667/day, R = 1018/64.667 = 15.742 ⇒ m = 7.363 — i.e. the route is sensitive to the Sunday shade in the opposite direction from the deficit route.)*
- *Deficit route, computed Sunday-free so it needs no extrapolation*: at last week's adopted curve (m = 6.60, E[d] = 8.18, E/m = 1.2394) and r = 0.97, expected 11-02…11-07 bookings = 407 × 0.97 = 394.8 against **388** observed ⇒ **shortfall 6.8** at I ≈ 64.7/day ⇒ ΔE ≈ +6.8/64.7 = **+0.105 d** ⇒ E ≈ 8.285 ⇒ m ≈ 8.285/1.2394 = **6.685 d**. *(The Sunday-inclusive variant, 470 booked vs 472 × 0.97 = 457.8, gives a surplus and m = 6.453 — I report it but do not use it, because it rides entirely on my Sunday shade.)*

The two routes now differ by **6.1%** (last run 0.3%). Midpoint 6.888. **Adopted median m = 6.85 days** (prior 6.60, **+3.8%**), just below the midpoint.
*Why lengthen:* isolation stock back up (+1.4% weekly mean, +1.1% on the estimate-free Mon–Sat comparison), clearance −1.7%, residence +1.8%, recovered throughput −20%, clean booked increment −4.7%, and the week carries a genuine new publication hole (11-02).
*Why not lengthen to the residence route's 7.09:* the 10-30 blank healed within eight days, the mirror advanced eight days again, INSP has superseded no report in 36 days, and §6.3 records that this stock/throughput ratio has now flipped sign in **three consecutive weeks** — so I deliberately move m by less than either route alone implies.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time by 6.85/6.60, i.e. F_new(d) = F_old(0.963504 d), then multiply by 0.964/0.962 = **1.0020790** to move the asymptote from 0.960→0.962→**0.964**.
Worked example, d = 4: 4 × 0.963504 = 3.854016 ⇒ F_old = .199 + 0.854016 × (.282 − .199) = .199 + .070883 = .269883; × 1.0020790 = .270444 ⇒ **.270**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .065 | .121 | .191 | .270 | .353 | .435 |

continuing .512 .582 .643 .695 .741 .779 .810 (d = 7…13); .836 .857 .874 .888 .900 .910 .918 (14…20); .924 .930 .935 .938 .941 .945 .948 (21…27); .951 .952 .953 .954 .954 .956 .957 (28…34); asymptote **0.964**.
Median check: F(6) = .435, F(7) = .512 ⇒ 6 + (0.500 − 0.435)/0.077 = 6 + 0.844 = **6.84 d** ✓. E[d] ≈ 8.18 × (6.85/6.60) = **8.49 d**.
*Asymptote raised 0.962 → 0.964 because* **the blank 10-30 deaths cell healed to a consistent value (5058) within eight days** — direct evidence the series fills its own holes — plus the mirror advancing eight days and 36 days with no superseded report. *Not raised further because* 10-07/10-08 are still blank after 34–35 days, a **new** hole appeared at 11-02, and the suspect channels remain dark (suspected cases and under-investigation frozen at 08-04 = **95 days**; suspected deaths at 07-11 = **119 days**).

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653): R_d = 30.584 ⇒ m_d = 0.3653 × 30 = 10.959, + 0.3653 × 0.584 = 0.213335 ⇒ **11.172 d**. *(Sunday-free variant: R_d = 1018/32.833 = 31.005 ⇒ 11.326 d.)*
- *Deficit route, Sunday-free*: at the prior curve (m_d = 9.80, E_d = 11.80, E_d/m_d = 1.2039) and r_d = 0.97, expected 11-02…11-07 deaths = 216 × 0.97 = 209.5 against **197** observed ⇒ **shortfall 12.5** at I_d ≈ 32.8/day ⇒ ΔE_d ≈ +12.5/32.8 = **+0.381 d** ⇒ E_d ≈ 12.181 ⇒ m_d = 12.181/1.2039 = **10.118 d**.

The routes differ by 10%; midpoint 10.645. **Adopted median m_d = 10.45 days** (prior 9.80, **+6.6%**), below the midpoint for the same self-healing reasons as cases.
*Judgement call, stated plainly:* the two death routes are **not independent** — R_d uses deaths/day in its denominator and the deficit route uses the same increment, so both are driven by the single fact that booked deaths fell 216 → 197 on matched 6-day windows. The *independent* corroboration is the incremental-CFR ratio, which has decayed 1.155 → 1.040 → ~1.02–1.04 while the crude CFR stayed flat at 0.4875: deaths are being booked progressively more slowly relative to cases. I read this as the 10-25 attribution-catch-up pulse having fully cleared, leaving the underlying death-reporting delay longer than the pulse made it look. What I still cannot do is separate attribution timing from true mortality — see §7(ii).
I use r_d = 0.97 (not the booked 0.912) because true death occurrence should track case occurrence; reading the booked fall as a delay signal rather than an incidence signal is exactly what the deficit route is for.
⇒ **case–death curve gap 10.45 − 6.85 = 3.60 d** (prior runs 3.20, 2.80, 3.95 d).

**Curve.** F_d(d) = prior F_d rescaled in time by 10.45/9.80, i.e. F_d_new(d) = F_d_old(0.937799 d), then × 0.938/0.934 = 1.0042827, asymptote **0.938**:
.021 .048 .080 .119 .163 .213 .267 (d = 0…6); .323 .377 .430 .481 .531 .576 .616 (7…13); .653 .687 .718 .746 .769 .790 .807 (14…20); .822 .834 .845 .856 .865 .873 .879 (21…27); .884 .890 .894 .899 .903 .906 .909 (28…34).
Median check: F_d(10) = .481, F_d(11) = .531 ⇒ 10 + (0.500 − 0.481)/0.050 = 10 + 0.38 = **10.38 d** ✓ (0.07 d below target, the cost of tabulating to 3 dp). E_d ≈ 11.80 × (10.45/9.80) = **12.58 d**.
*Asymptote raised 0.934 → 0.938* because last run's trim to 0.934 was justified explicitly by the missing 10-30 deaths cell, and **that cell has now healed**. *Not raised further* because the death pipeline lengthened, the pending-outcome reservoir grew to 2657, and the suspected-deaths channel has been dark **119 days**.

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights and Σw = 6.909477.

### Cases

**Horizon 0, Branch A** (ages 6,5,4,3,2,1,0 against w_0…w_6):
.435×1.000000 = .435000; .353×0.995658 = .351467; .270×0.991335 = .267660; .191×0.987031 = .188523; .121×0.982745 = .118912; .065×0.978478 = .063601; .022×0.974230 = .021433.
Sum = **1.446596**; /6.909477 = 0.209364 ⇒ h0_A = **0.790636**.
**Horizon 0, Branch B** (ages 5…0 on days 0…5, day 6 at zero):
.353000 + .268828 + .189345 + .119431 + .063878 + .021527 = **1.016009**; /6.909477 = 0.147046 ⇒ h0_B = **0.852954**.
**Blend 0.94/0.06:** 0.94 × 0.790636 = 0.743198; 0.06 × 0.852954 = 0.051177 ⇒ **0.794375**.

**+1** (ages 13…7): .810000 + .775617 + .734579 + .685987 + .631905 + .569474 + .498806 = **4.706368**; /6.909477 = 0.681147 ⇒ still **0.318853**.
**+2** (ages 20…14): .918000+.906049+.892202+.876484+.858919+.838556+.814456 = **6.104666**; /6.909477 = 0.883521 ⇒ still **0.116479**.
**+3** (ages 27…21): .948000+.940897+.932846+.925835+.918867+.909985+.900189 = **6.476619**; /6.909477 = 0.937353 ⇒ still **0.062647**.
**+4** (ages 34…28): .957000+.951849+.945734+.941628+.936556+.931511+.926493 = **6.590771**; /6.909477 = 0.953874 ⇒ still **0.046126**.
Increments: +1 = 0.794375 − 0.318853 = 0.475522; +2 = 0.202374; +3 = 0.053832; +4 = 0.016521. Σ = 0.748249; + residual 0.046126 = 0.794375 ✓.

**Two adopted adjustments.**
1. **Residual 0.042** (curve implies 0.0461; prior adopted 0.043 against a curve 0.0470, ratio 0.915). I keep ratio **0.92** ⇒ 0.0461 × 0.92 = 0.0424 ⇒ **0.042**. *Below the curve:* the series demonstrably self-heals — the 10-30 deaths cell filled, the 10-25 Sunday row filled a week earlier, the mirror advanced eight days, and INSP has never revised a figure down (`outdated_INSP_reports.csv`: 5 supersessions, none in 36 days). *Marginally below last run's 0.043:* the asymptote rose. *Not lower still:* 90 dumpless days of material are ageing somewhere, 10-07/10-08 are still blank, 11-02 is a new hole, and the suspect channels are dark.
   Rescale Σlate to 0.794 − 0.042 = 0.752: factor 0.752/0.748249 = 1.005013 ⇒ +1 = 0.477906, +2 = 0.203389, +3 = 0.054102, +4 = 0.016604 (Σ = 0.752001 ✓).
2. **Shave +1 by 2.5%** (0.011948), loading +0.0066 / +0.0035 / +0.0018 onto +2/+3/+4. *For the shave:* the curve-based +1 has over-predicted in every prior run. *Not larger than last run's 2.5%:* the one-day publication slip at 11-08 again pushes material *into* week +1, and the §3.1 evidence that the 11-01/11-02 hiccup healed inside two days says near-term catch-up is live. This judgement call rests on the §6 scoring record.

| cases | +1 (11-15) | +2 (11-22) | +3 (11-29) | +4 (12-06) |
|---|---|---|---|---|
| `late_report_fraction` | **0.466** | **0.210** | **0.058** | **0.018** |
| `still_unreported_fraction` | **0.328** | **0.118** | **0.060** | **0.042** |

Coherence: 0.466 + 0.210 + 0.058 + 0.018 = 0.752; + 0.042 = **0.794** ✓; cumulative 0.794 − 0.466 = 0.328 → 0.118 → 0.060 → 0.042 ✓ (non-increasing ✓).

### Deaths

**Horizon 0, Branch A**: .267000 + .212075 + .161588 + .117457 + .078620 + .046967 + .020459 = **0.904166**; /6.909477 = 0.130859 ⇒ h0_A = **0.869141**.
**Branch B**: .213000+.162292+.117969+.078962+.047172+.020548 = **0.639943**; /6.909477 = 0.092618 ⇒ h0_B = **0.907382**.
**Blend 0.94/0.06:** 0.94 × 0.869141 = 0.816993; 0.06 × 0.907382 = 0.054443 ⇒ **0.871436**.

**+1**: .616000+.573499+.526399+.474762+.422580+.368886+.314676 = **3.296802**; /6.909477 = 0.477142 ⇒ still **0.522858**.
**+2**: .807000+.786570+.762336+.736325+.705611+.672214+.636172 = **5.106228**; /6.909477 = 0.739018 ⇒ still **0.260982**.
**+3**: .879000+.869209+.857505+.844899+.830420+.815851+.800817 = **5.897701**; /6.909477 = 0.853567 ⇒ still **0.146433**.
**+4**: .909000+.902066+.895176+.887341+.878574+.870845+.861219 = **6.204221**; /6.909477 = 0.897929 ⇒ still **0.102071**.
Increments: +1 = 0.348578, +2 = 0.261876, +3 = 0.114549, +4 = 0.044362; Σ = 0.769365; + 0.102071 = 0.871436 ✓.

**Residual 0.078.** The curve implies 0.1021 (2.21× the cases curve residual 0.0461). Last run set the adopted deaths residual at **1.85×** the adopted cases residual. Two offsetting moves this round — the death-specific 10-30 hole healed (argues down) but the death curve lengthened a further 0.40 d relative to cases (argues up) — so I **keep 1.85×** ⇒ 1.85 × 0.042 = 0.0777 ⇒ **0.078**. It stays well below the curve value for the same self-healing reasons as cases. The level it keeps reflects the deeper unobserved death queue: suspected deaths dark **119 days** and **2657** confirmed cases carrying no recorded outcome at 11-07 (up from 2540 at 10-31).
Rescale Σlate to 0.871 − 0.078 = 0.793 (factor 0.793/0.769365 = 1.030719): +1 = 0.359284, +2 = 0.269919, +3 = 0.118067, +4 = 0.045725. Shave +1 by the **same relative 2.5%** (0.008982), loading +0.0050/+0.0026/+0.0014.

| deaths | +1 (11-15) | +2 (11-22) | +3 (11-29) | +4 (12-06) |
|---|---|---|---|---|
| `late_report_fraction` | **0.350** | **0.275** | **0.121** | **0.047** |
| `still_unreported_fraction` | **0.521** | **0.246** | **0.125** | **0.078** |

Coherence: 0.350 + 0.275 + 0.121 + 0.047 = 0.793; + 0.078 = **0.871** ✓; cumulative 0.871 − 0.350 = 0.521 → 0.246 → 0.125 → 0.078 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Third driver: the publication branch** (0.94/0.06). Folded into the *central value* of horizon 0 as a blend and contributing to its upper tail; by construction it vanishes from +1 onward.
- **Fourth driver: an unmodelled batch release.** 90 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.060 at p95, +0.038 p90, +0.023 p85, +0.014 p80, +0.007 p75, +0.004 p70, +0.002 p65, +0.001 p60, 0 below — slightly larger than last run's because the gap grew from 83 to 90 days) and a smaller one to cases `late_+3` (+0.008 p95, +0.004 p90, +0.002 p85).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases `late_+1` and deaths `late_+1` (both *decreasing* in m), cases `late_+4` (U-shaped) and deaths `late_+2` (peaks near p70) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. Where the sorted median then differs from the median-path value I shift the whole sorted set so the reported median matches the median scenario and the §4 identity is preserved for the medians: **cases `late_+4` shifted −0.001790** (sorted median 0.019790 → 0.018000) and **deaths `late_+2` shifted +0.003130** (0.271870 → 0.275000).
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ~±0.02 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 6.85, spread **0.74×–1.44×** — *wider* than last run's 0.76×–1.40×, because the two routes re-diverged (6.1% vs 0.3%) and the Sunday extrapolation proved fragile: p05 5.05, p10 5.50, p15 5.78, p20 6.00, p25 6.20, p30 6.37, p35 6.52, p40 6.64, p45 6.75, **p50 6.85**, p55 6.98, p60 7.13, p65 7.30, p70 7.50, p75 7.74, p80 8.03, p85 8.42, p90 8.96, p95 9.85 days.
**For m_d (deaths)**, median 10.45, spread 0.70×–1.52× — still wider in relative terms than cases, because the two death routes are not independent (§3.5) and attribution timing cannot be separated from a genuine mortality change: p05 7.30, p10 8.05, p15 8.53, p20 8.90, p25 9.20, p30 9.46, p35 9.70, p40 9.94, p45 10.19, **p50 10.45**, p55 10.74, p60 11.06, p65 11.42, p70 11.82, p75 12.29, p80 12.86, p85 13.60, p90 14.55, p95 15.90 days.

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at four anchor scales per metric in an earlier run; because the family is the *same* one-parameter stretch family, I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the family's interpolated value at the same m). Δ absorbs the things that changed — asymptote, branch blend — neither of which is strongly m-dependent, so a constant shift is the right first-order correction. (The cohort weights are unchanged from last run, r = 0.97 both times.)

*Cases.* Family anchors (m = 4.90, 6.70, 8.00, 9.80) and segment slopes per day: 4.90→6.70 h0 0.045056, S1 0.070222, S2 0.023778, S3 0.009556, S4 0.004778; 6.70→8.00 h0 0.027692, S1 0.065692, S2 0.035077, S3 0.017846, S4 0.009000; 8.00→9.80 h0 0.018500, S1 0.056000, S2 0.040667, S3 0.018222, S4 0.012222. Anchor value at 6.70 = (0.798406, 0.313322, 0.115478, 0.064556, 0.049278). Family value at m = 6.85 = 6.70-anchor + 0.15 × the 6.70→8.00 slopes = (0.802560, 0.323176, 0.120740, 0.067233, 0.050628). My exact values at 6.85 (§4): (0.794375, 0.318853, 0.116479, 0.062647, 0.046126) ⇒ **Δ = (−0.008185, −0.004323, −0.004261, −0.004586, −0.004502)**, all in the expected direction (higher asymptote, higher Branch-A weight ⇒ less unreported).
*Deaths.* Family anchors (6.45, 9.50, 11.80, 14.80) and slopes: 6.45→9.50 h0 0.024656, S1 0.059377, S2 0.033344, S3 0.015279, S4 0.007508; 9.50→11.80 h0 0.012565, S1 0.044391, S2 0.040217, S3 0.021783, S4 0.012435; 11.80→14.80 h0 0.007433, S1 0.031433, S2 0.037367, S3 0.027300, S4 0.016100. Anchor value at 9.50 = (0.863201, 0.480503, 0.225705, 0.129205, 0.093000). Family at m_d = 10.45 = 9.50-anchor + 0.95 × the 9.50→11.80 slopes = (0.875137, 0.522674, 0.263911, 0.149899, 0.104813); my exact values (0.871436, 0.522858, 0.260982, 0.146433, 0.102071) ⇒ **Δ = (−0.003701, +0.000184, −0.002929, −0.003466, −0.002742)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved — they move the family's curve values onto my adopted §4 values): cases h0 **−0.000375**, still_+1 **+0.009147**, +2 **+0.001521**, +3 **−0.002647**, +4 **−0.004126**; deaths h0 **−0.000436**, still_+1 **−0.001858**, +2 **−0.014982**, +3 **−0.021433**, +4 **−0.024071**.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor f = |p − 50|/45): cases h0 ∓0.009; cases still_+3 ∓0.005; cases still_+4 ∓0.016; cases `late_+1` ±0.016 (shave-size uncertainty); cases `late_+4` ±0.010; deaths h0 ∓0.014; deaths still_+3 ∓0.008; deaths still_+4 ∓0.020; deaths `late_+1` ±0.014; deaths `late_+2` ±0.010; deaths `late_+4` ±0.008. The h0 and +3/+4 allowances are **larger than last run's** because the independent routes re-diverged — the deliberate reversal of last run's narrowing.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.707–0.869** (width 0.162, against the prior's 0.152); still_+1 0.202–0.507; still_+4 0.017–0.091. Deaths: h0 **0.791–0.932** (width 0.141, against the prior's 0.137); still_+1 0.348–0.710; still_+4 0.030–0.181. Both bands **widened**, reversing last run's narrowing — see §6.8.

---

## 6. Scoring the prior (`2026-11-03`) and what I changed

The prior forecast the **w/e 11-01 cohort** from an anchor at 10-31. Its headline (0.788 of that cohort's eventual cases unreported at 11-01) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries.

1. **Its Sunday extrapolations were materially too high — the biggest error of the round.** It adopted **503** cases for w/e 11-01 (realised **472**, error **+6.6%**) and **263** deaths (realised **239**, **+10.0%**). The error was concentrated entirely in the Sunday: it predicted Sunday 11-01 at ≈ +95 cases / +47 deaths; realised **+65 / +23**. Its case shade of 1.40 was 46% too high; its death shade of 1.30 (already cut from 1.40 after the previous round's miss) was still 103% too high. **Change:** shades cut to **1.25 (cases) / 1.10 (deaths)**, both routes now computed on a **four**-week base that includes the 0.958/0.639 observation, and — the structural fix — **the deficit route and the growth channel are now computed Sunday-free on matched Mon–Sat 6-day windows**, so m, m_d and r no longer ride on the extrapolation at all.
2. **Its publication branch was right for the fourth time, but incompletely.** It put 0.92 on an 11-01 SitRep existing; the 11-01 row is in the series (10532 / 5126). But the Sunday publication was *partial*, and 11-02 then produced no row at all, with 11-03 absorbing it (+136 over two days). **Change:** branch weight raised to **0.94/0.06**, with the "partial publication" effect moved where it belongs — into the Sunday-size shade (point 1), not the branch weight.
3. **Its case-pipeline shortening was wrong, and was an artefact of point 1.** It adopted m = 6.60 on a reported residence of 14.028 d; recomputed on realised data that week's residence was **14.896 d** (the stock estimate was fine, the throughput was over-stated). Realised routes for the current week give **6.685 (deficit, Sunday-free)** and **7.091 (residence)**. The stock/throughput ratio has now flipped sign in **three consecutive weeks** (1.00 → 1.08 → 0.97 for r; shorter → longer → shorter → longer for m). **Change:** m to **6.85**, deliberately below the route midpoint 6.888, with the oscillation treated as noise; and the residence route is no longer allowed to be contaminated by a Sunday estimate without the Sunday-free variant being reported beside it.
4. **Its r = 0.97 call held up.** Realised Sunday-free booked ratio 0.953; realised Sunday-inclusive 0.996. **Change: none** — r kept at 0.97, still flagged as the weakest input.
5. **Its deaths call was again too short, in the same direction and for the same reason.** It cut m_d to 9.80 on a reported R_d of 26.83 d; realised R_d for that week was 29.42 d. Both current routes now give 10.12–11.17. Its reading of the 10-25 surge as an attribution *pulse* is now fully corroborated — the incremental-CFR ratio has decayed 1.155 → 1.040 → ~1.02–1.04 with a flat crude CFR — but the consequence is that the death curve is **longer**, not shorter. **Change:** m_d **9.80 → 10.45**, gap **3.20 → 3.60 d**, deaths asymptote **0.934 → 0.938**, residual multiple held at **1.85×**.
6. **Its isolation-stock sub-method is reliable.** It estimated the w/e 11-01 stock mean at 1008; realised **1004.43** — a **0.4%** error. **Change: none**; the same Sunday-ratio method is used for 11-08, and the missing 11-02 cell is filled by straight interpolation (961, 1056 → 1010) with the estimate-free Mon–Sat comparison reported alongside.
7. **Its rejection of the corrupt 10-30 deaths value was correct and is now confirmed.** It used the series' blank rather than the metadata's 5372. The cell now reads **5058**, which is the GitHub-mirror value and is consistent with 5026/5103 either side. **Change:** this is promoted from a data-quality footnote to a *primary piece of backfill evidence* — a blank cell healing to a consistent value within eight days is the clearest observation of this series' self-correction available, and it is the reason both asymptotes rise (cases 0.962 → 0.964, deaths 0.934 → 0.938).
8. **Its interval narrowing was premature.** It cut both 90% h0 widths (cases 0.168 → 0.152, deaths 0.150 → 0.137) on two weeks of route convergence; the routes then re-diverged to 6% and 10%. **Change:** both widened — cases **0.162**, deaths **0.141** — and I note the general lesson that narrowing on short runs of agreement has now cost me twice.
9. **Its implied-count trickle arithmetic held up.** It put the cases backfill trickle at 56.1/day; recomputed on realised data (booked 472, true ≈ 491, its h0 0.788) it was **52.6/day**, a 6% over-statement that traces entirely to point 1.

**Changes made as a result.** (i) Sunday shades 1.40/1.30 → **1.25/1.10**, on a four-week base; (ii) the deficit and growth channels moved to **Sunday-free matched 6-day windows**; (iii) m 6.60 → **6.85**; (iv) m_d 9.80 → **10.45**, gap 3.20 → **3.60 d**; (v) r kept at **0.97**; (vi) cases asymptote 0.962 → **0.964** and residual 0.043 → **0.042**; (vii) deaths asymptote 0.934 → **0.938**, residual 0.080 → **0.078** at an unchanged 1.85× multiple; (viii) branch 0.92 → **0.94**; (ix) both metrics' intervals **widened**, reversing last run's narrowing; (x) the batch allowance on deaths `late_+2` enlarged (83 → 90 dumpless days); (xi) the 11-02 missing row handled explicitly as a displacement, with the three-day 11-01…11-03 average (67.0 cases/day) shown to be on trend.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 470/0.964 = **488**. *Propagated route:* w/e 11-01 booked 472 at last run's asymptote 0.962 ⇒ true ≈ 491; × r = 0.97 ⇒ **476**. The two routes agree within 2.5%. Adopt **≈ 482 true cases** in 11-02…11-08 (roughly 410–555).
*Deaths, direct:* 233/0.938 = **248**; *propagated:* 239/0.934 = 256 × 0.97 = **248**. The two routes land on the **same** number — the first time in several runs, and a by-product of the attribution pulse having cleared. Adopt **≈ 248** (roughly 205–295).
**Implied arrivals (medians × cohort).** Cases — not yet reported at 11-08 ≈ **383**; arriving in week +1 ≈ 225, +2 ≈ 101, +3 ≈ 28, +4 ≈ 9; still outstanding after four weeks ≈ **20**. Deaths — ≈ **216** outstanding at 11-08; +1 ≈ 87, +2 ≈ 68, +3 ≈ 30, +4 ≈ 12; ≈ **19** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.794) × 482 = **99** cases, so of the ≈ **470** booked during 11-02…11-08, ≈ **371 (79%) were late reports for earlier cohorts** = **53.0/day**. The same statistic for w/e 11-01 recomputed on realised data (booked 472, true ≈ 491, prior h0 0.788 ⇒ on-time 104) is 368/7 = **52.6/day**. The backfill stream is **flat (+0.8%)** — a steady-state pipeline, consistent with the queue drifting slightly up without a dump.
For deaths: on-time = (1 − 0.871) × 248 = **32**, so of ≈ 233 booked, ≈ **201 (86%)** were late reports for earlier cohorts = **28.7/day**, against (239 booked, true ≈ 256, prior h0 0.864 ⇒ on-time 35) 204/7 = **29.2/day** for w/e 11-01. **−1.7%** — essentially flat, the attribution pulse having fully discharged.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so the two death routes are not independent (§3.5).
(ii) **Attribution timing cannot be separated from true mortality.** The 10-25 pulse reading is now well corroborated (peak 1.155, decay to ~1.02–1.04, crude CFR flat at 0.4875 across three weeks), but a date-of-death field would be needed to settle it; there is none, so the deaths intervals stay the wider of the two in relative terms.
(iii) **Testing scale-up cannot be assessed at all** — no test-count, lab-capacity or turnaround series exists in the repo, so I cannot separate "a longer queue because more people are being tested" from "a longer queue because processing slowed". That confounder is the main reason the cases m interval spans 5.05–9.85 d.
(iv) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 90-dumpless-day count.
(v) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**95 days**), `national_cumulative_suspected_deaths` at 07-11 (**119 days**).
(vi) **Final-day and gap fragility** — the 11-08 figure is extrapolated, not observed, and last round's analogous extrapolation missed by 6.6%/10.0%; that is why every structural input (m, m_d, r) is now computed Sunday-free, and the §3.2 incremental-CFR signal is reported both ways (1.017 extrapolated, 1.042 on observed days only). The 11-02 row is absent entirely, so one cohort day's split is unobservable even in bookings; the 11-01…11-03 three-day average shows nothing was lost, only displaced. 11-07 rests on the INSP fallback alone, with no independent mirror cross-check (the mirror stops at 11-06, where it matches the series to within 1 case).
(vii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are an earlier run's exactly-computed family table shifted by a constant Δ, rather than nineteen fresh full-table evaluations. Δ is pinned to my own exact median computation, so the median row is exact and the tails carry a small (≲0.003) approximation error, far inside the quoted intervals.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.466+0.210+0.058+0.018 = 0.752, +0.042 = 0.794 = h0; deaths 0.350+0.275+0.121+0.047 = 0.793, +0.078 = 0.871 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.707/0.202/0.074/0.037/0.017, p25 0.762/0.283/0.101/0.050/0.029, p50 0.794/0.328/0.118/0.060/0.042, p75 0.824/0.386/0.149/0.079/0.059, p95 0.869/0.507/0.234/0.119/0.091; deaths p05 0.791/0.348/0.134/0.063/0.030, p25 0.844/0.461/0.198/0.095/0.053, p50 0.871/0.521/0.246/0.125/0.078, p75 0.899/0.596/0.319/0.172/0.114, p95 0.932/0.710/0.453/0.274/0.181); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §4 offsets and the §5 ladder; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata, or `outdated_INSP_reports.csv`.
