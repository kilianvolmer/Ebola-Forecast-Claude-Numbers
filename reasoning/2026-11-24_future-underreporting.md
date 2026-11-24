# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-11-24 · **information cutoff** 2026-11-24T06:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-11-24.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series, now running through **2026-11-20**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — **re-read fresh this run.** The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) now reaches **2026-11-20** for all four live channels (cases 11762, deaths 5775, recovered 3240, suspects in isolation 2036), matching the series' 11-20 row exactly. `insp_fallback` is recorded for 2026-11-20 (SitRep N°190) with an **empty `values` dict** and `grid_indicators_found` covering the four live indicators — i.e. **the final row is mirror-sourced, not fallback-only**, as last round. Suspected-case / suspected-death / under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04). **No new `github_parser_conflicts` entry after 2026-11-06** — no fresh metadata/series disagreement this round.
3. `data/processed/outdated_INSP_reports.csv` — still 5 rows, newest `moved_at` **2026-10-05**. **No report superseded in 50 days.** No downward-revision event anywhere in the current window; all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-11-17.csv` and `reasoning/2026-11-17_future-underreporting.md` — my previous round for this task, scored in §6. No `prior_forecasts/` mount this run, per the contract; the in-repo history is used instead.
5. Calibration constants inherited through the run chain (2026-09-15 → 2026-11-17 future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), calibrated on the 2026-08-25 run.

**Data-quality notes re-derived this run.**
- **Upstream advanced six days (11-14 → 11-20) in seven days of wall clock** — slightly short of a full catch-up (last round it gained eight days in seven), but the mirror still covers the anchor directly and every prior value it re-covers is unchanged (11-14 still reads 11376 / 5568 / 3083 / 1681). Forward-only, non-lossy accrual confirmed for the second consecutive round.
- **The 2026-11-02 hole did NOT heal — 22 days on.** The series still jumps 11-01 → 11-03 with no row at all for 11-02. Row-level loss is now definitively demonstrated; this caps how far the asymptotes and the residual ratio can be moved.
- **2026-10-07 / 2026-10-08 still carry no cases/deaths cells after 48 / 47 days** — permanent. The 2026-10-25 `national_suspected_cases_in_isolation` cell is also still blank (30 days).
- **`national_suspected_cases_in_isolation` has nearly doubled over two weeks and is the dominant signal of this round** (11-16…11-20: 1743, 1743, 1722, 2079, 2036 against ~1000 three weeks ago). It is analysed in §3.2. Two data-quality caveats on that channel: it contains **literal carry-forward duplicates** (1681 on both 11-14 and 11-15; 1743 on both 11-16 and 11-17) and one wild low (651 on 11-09), so individual cells are unreliable even though the level shift is not.
- Metadata/series disagreements, noted as required: the previously-recorded conflicts stand (11-06 `github_value` 10878 vs `parser_value` 10879 cases and 2919 vs 2935 recovered; 10-30 5058 vs 5372 deaths — all `github_retained`). The series carries the GitHub values in every case. **I use the series throughout.** No new conflict was logged for any date after 11-06.

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator exists anywhere in `data/processed/`. See §7 for what that forecloses. Only population-level surveillance aggregates were used; no operational, clinical or laboratory-method material was read or relied on.

---

## 2. Frame

- **anchor_date = 2026-11-20** — latest date on or before the cutoff with a reported cumulative confirmed figure (verified: it is the last row of `DRC_numerical_data_daily.csv`). **anchors: cases 11762, deaths 5775** (also recovered 3240, suspects in isolation 2036). Mirror-confirmed (§1.2).
- **current_week_ending = 2026-11-22** (latest Sunday ≤ forecast_date 2026-11-24, a Tuesday). **The week extends TWO days past the anchor** (Sat 11-21 and Sun 11-22 are unobserved) — a change from the previous six runs, where only one day was unobserved. This matters for horizon 0 and is handled by a three-way publication branch (below).
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-11-16 … 2026-11-22** that will eventually be reported as confirmed. Index cohort days i = 0 (11-16, oldest) … 6 (11-22, newest).
- Horizons: 0 = reported by 11-22; **+1 = 2026-11-29, +2 = 2026-12-06, +3 = 2026-12-13, +4 = 2026-12-20** — the four Sundays strictly after forecast_date, equal to current_week_ending + 7k, consistent with the runtime contract.
- **Publication branch.** No 11-21 or 11-22 SitRep is in the repo at the cutoff. Branch A = both a Saturday and a Sunday report exist (horizon 0 measured at cohort-day ages 6…0); Branch B = Saturday only (ages 5…0, cohort day 6 contributes nothing); Branch C = neither, the 11-20 anchor is the final state (ages 4…0). Evidence: in the last seven weeks **7/7 Saturdays and 7/7 Sundays are present** in the series; the only missing rows since 10-09 are 11-02 (a Monday) and the blank cells at 10-07/10-08. I therefore use **0.94 / 0.05 / 0.01** — Branch A slightly below last round's 0.95 for a single unobserved day, because two days now have to go right. Branches converge by week +1, so the branch affects **only** horizon 0 and, through it, `late_+1`.
- **Age geometry.** Under Branch A at 11-22, cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 5/7 days observed

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 10-11 | 9066 | 463 | 4381 | 233 |
| 10-18 | 9552 | 486 | 4602 | 221 |
| 10-25 | 10060 | 508 | 4887 | 285 |
| 11-01 | 10532 | 472 | 5126 | 239 |
| 11-08 | 10990 | 458 | 5354 | 228 |
| 11-15 | 11432 | **442** | 5593 | **239** |
| **11-22 (current, 5 of 7 days observed)** | 11762 @ 11-20 | **330 + Sat + Sun** | 5775 @ 11-20 | **182 + Sat + Sun** |

**Daily increments inside the cohort week** (cases): 11-16 +72, 11-17 +109, 11-18 +67, 11-19 +43, 11-20 +39. Sum 72+109+67+43+39 = **330** ✓ (= 11762 − 11432).
Deaths: 11-16 +37, 11-17 +48, 11-18 +37, 11-19 +37, 11-20 +23. Sum 37+48+37+37+23 = **182** ✓ (= 5775 − 5593).

**Weekend extrapolation (11-21, 11-22).** With two unobserved days the Sunday-only shade used in earlier rounds is replaced by a **Mon–Fri-based** extrapolation, computed two ways.

*Route 1 — weekend-to-Mon–Fri-mean ratios.* Daily increments by week (cases), Mon–Fri mean / Sat ratio / Sun ratio:
- w/e 10-25: 85, 67, 61, 51, 60 ⇒ MF sum 324, mean 64.8; Sat 88 ⇒ 1.358; Sun 96 ⇒ 1.481.
- w/e 11-01: 81, 52, 81, 77, 63 ⇒ MF 354, mean 70.8; Sat 53 ⇒ 0.749; Sun 65 ⇒ 0.918.
- w/e 11-08 (11-03 carries two days): 136, 73, 62, 75 ⇒ MF 346, mean 69.2; Sat 42 ⇒ 0.607; Sun 70 ⇒ 1.012.
- w/e 11-15: 52, 72, 83, 57, 62 ⇒ MF 326, mean 65.2; Sat 60 ⇒ 0.920; Sun 56 ⇒ 0.859.

Last-three means: Sat (0.749 + 0.607 + 0.920)/3 = 2.276/3 = **0.759**; Sun (0.918 + 1.012 + 0.859)/3 = 2.789/3 = **0.930**. Current MF mean = 330/5 = **66.0** ⇒ Sat ≈ 66.0 × 0.759 = 50.1 ≈ **50**; Sun ≈ 66.0 × 0.930 = 61.4 ≈ **61**. Week ≈ 330 + 50 + 61 = **441**.

*Route 2 — Mon–Fri share.* Shares 354/472 = 0.7500 (11-01), 346/458 = 0.7555 (11-08), 326/442 = 0.7376 (11-15); last-three mean = 2.2431/3 = 0.747700 ⇒ week = 330/0.747700 = **441.4**.

The two routes agree to 0.1%. **Adopt 441 booked cases for w/e 11-22** (plausible 415–475).

Deaths, same two routes. Mon–Fri means / Sat / Sun ratios:
- w/e 11-01: 41, 32, 32, 34, 32 ⇒ MF 171, mean 34.2; Sat 45 ⇒ 1.316; Sun 23 ⇒ 0.673. MF share 171/239 = 0.7155.
- w/e 11-08: 72, 32, 37, 35 ⇒ MF 176, mean 35.2; Sat 21 ⇒ 0.597; Sun 31 ⇒ 0.881. MF share 176/228 = 0.7719.
- w/e 11-15: 33, 46, 38, 34, 27 ⇒ MF 178, mean 35.6; Sat 36 ⇒ 1.011; Sun 25 ⇒ 0.702. MF share 178/239 = 0.7448.

Last-three Sat mean = (1.316+0.597+1.011)/3 = 2.924/3 = 0.9747; Sun mean = (0.673+0.881+0.702)/3 = 2.256/3 = 0.7520. Current MF mean 182/5 = **36.4** ⇒ Sat ≈ 35.5 ≈ **35**, Sun ≈ 27.4 ≈ **27**; week ≈ 182 + 62 = **244**. Share route: last-three MF-share mean = 2.2322/3 = 0.744067 ⇒ 182/0.744067 = **244.6**. **Adopt 244 booked deaths.**

**Booked week-over-week ratios:** cases 441/442 = **0.998**; deaths 244/239 = **1.021**.

**Weekend-free Mon–Fri comparison — the primary channel** (no extrapolation at all):

| 5-day window | cases | deaths |
|---|---|---|
| 11-02 … 11-06 | 10878 − 10532 = **346** | 5302 − 5126 = **176** |
| 11-09 … 11-13 | 11316 − 10990 = **326** | 5532 − 5354 = **178** |
| 11-16 … 11-20 | 11762 − 11432 = **330** | 5775 − 5593 = **182** |

Ratios: cases 326/346 = 0.942, then 330/326 = **1.0123**; deaths 178/176 = 1.0114, then 182/178 = **1.0225**. **Both metrics' bookings edged up; neither slowed.** This is the single most important counterweight to §3.2.

**Matched trailing-7-day windows, C(D) − C(D−7):**

| D | 11-16 | 11-17 | 11-18 | 11-19 | 11-20 |
|---|---|---|---|---|---|
| cases | 462 | 499 | 483 | 469 | **446** |
| deaths | 243 | 245 | 244 | 247 | **243** |

Mean of the five readings: cases (462+499+483+469+446)/5 = 2359/5 = **471.8** (prior run's comparable mean 449.4 ⇒ ratio **1.0498**); deaths (243+245+244+247+243)/5 = 1222/5 = **244.4** (prior 237.8 ⇒ ratio **1.0278**).

**Dumps.** Largest single-day case step in the cohort week is **+109 (11-17)** against 330/5 = 66.0/day — factor **1.652**, the largest daily case increment anywhere in the recent record (October's maxima were 88/96/97) and the largest within-week factor since the inherited batch inventory. The largest single-day death step is **+48, also on 11-17**, against 36.4/day — factor 1.319. Both metrics peaking on the *same* day points to a single publication/catch-up day rather than a true incidence spike. Still **far below** the measured reconciliation batches in the inherited inventory (07-22: +369 cases/+236 deaths; 08-09: +172/+95), so it is a **mini-dump, not a reconciliation dump**. Days since the 08-09 batch to the cutoff: 22 (Aug) + 30 (Sep) + 31 (Oct) + 24 (Nov) = **107 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore keeps a right-tail allowance in the +2/+3 rows (§5).

### 3.2 Backlog depth — the suspects-in-isolation stock has nearly doubled in two weeks

7-day means of `national_suspected_cases_in_isolation`:

- **w/e 11-08** (realised, 11-02 interpolated at 1010): **1014.86** (unchanged from last round's recomputation).
- **w/e 11-15** (now fully observed): 651 + 981 + 1676 + 1538 + 1055 + 1681 + 1681. Running: 651+981 = 1632; +1676 = 3308; +1538 = 4846; +1055 = 5901; +1681 = 7582; +1681 = **9263** ⇒ /7 = **1323.29**. *(Last round estimated 1254.1 — a 5.2% under-estimate, because the Sunday carried forward at 1681 instead of dropping to the projected ~1197; see §6.4.)*
- **w/e 11-22** (5 days observed, 11-16…11-20): 1743 + 1743 + 1722 + 2079 + 2036. Running: 1743+1743 = 3486; +1722 = 5208; +2079 = 7287; +2036 = **9323** ⇒ /5 = **1864.6**. Weekend: recent Sat/Sun-to-Mon–Fri-mean ratios for this channel are 0.963/0.944 (w/e 11-01), 0.985/0.942 (w/e 11-08) and 1.424/1.424 (w/e 11-15); means 1.124 / 1.103 ⇒ Sat ≈ 2096, Sun ≈ 2057. Weekly mean = (9323 + 2096 + 2057)/7 = 13476/7 = **1925.1**.

**Estimate-free Mon–Fri level sequence: 1025.6 → 1180.2 → 1864.6 — up 15.1% then 58.0%, i.e. +81.8% over two weeks.** Every single day in 11-16…11-20 (≥ 1722) exceeds every single day in w/e 11-08 (≤ 1056). That ordering does not depend on any interpolated or extrapolated cell, so the level shift is real even though individual cells in this channel are unreliable (§1).

**Clearance rate** (confirmations/day ÷ stock): (441/7)/1925.1 = 63.0/1925.1 = **0.03272**, against (442/7)/1323.29 = 63.143/1323.29 = 0.04772 ⇒ **−31.4%**.
**Implied case residence time** R = stock ÷ confirmations/day: 1925.1/63.0 = **30.56 d**, against 1323.29/63.143 = 20.957 ⇒ **+45.8%**. *(Estimate-free Mon–Fri variant: 1864.6/66.0 = 28.25 d against 1180.2/65.2 = 18.10 ⇒ +56.1%. Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day: 1925.1/(244/7) = 1925.1/34.857 = **55.23 d**, against 1323.29/(239/7) = 1323.29/34.143 = 38.76 ⇒ **+42.5%**. *(Mon–Fri variant 1864.6/36.4 = 51.23 against 1180.2/35.6 = 33.15 ⇒ +54.5%.)*

**Jam or inflow surge?** inflow ≈ Δstock/day + confirmations/day (+ discards).
*w/e 11-15:* (1323.29 − 1014.86)/7 = 308.43/7 = 44.06 + 63.143 = **107.2**/day. *w/e 11-22:* (1925.1 − 1323.29)/7 = 601.81/7 = 85.97 + 63.0 = **149.0**/day. **Inflow up a further 39%** on top of last week's 49%.

Last round the three independent outflow channels said emphatically "no jam". **This round they no longer do:**
- **Deaths bookings up only 2.2%** on matched 5-day windows (178 → 182), against **+8.6%** last round.
- **Recovered throughput up ~9%,** against +24% last round. w/e 11-15 = 3109 − 2951 = 158 ⇒ 22.57/day; current 5 days = 3240 − 3109 = **131 ⇒ 26.2/day**; Sat/Sun ratios for recovered (0.593/1.102 at w/e 11-15, 0.988/0.518 at w/e 11-08; use ≈0.79/0.81) ⇒ ≈ 21 + 21 ⇒ week ≈ 173 ⇒ 24.7/day ⇒ **+9.4%**.
- **Confirmation throughput is flat:** 63.143 → 63.0/day (**−0.2%**).
- **Pending-outcome reservoir share still falling.** Cases − deaths − recovered: 11432 − 5593 − 3109 = 2730 (**23.88%**) at 11-15 → 11762 − 5775 − 3240 = **2747** (**23.35%**) at 11-20. Level up 0.6%, share down.

⇒ **The picture has shifted.** Detection/isolation inflow is still surging (the testing/detection scale-up confounder named in the brief, now at its most extreme), and the confirmed-case pipeline itself is *not* backing up (pending-outcome share fell). But outflow growth has decelerated sharply while inflow accelerated, so the suspect queue is now accumulating at ~86/day. Two readings remain consistent with the data and I cannot separate them: (a) the detection net widened to lower-probability suspects, so confirmed yield per suspect fell and the *confirmation-relevant* queue grew far less than the stock; (b) processing capacity has been saturated and the current cohort really will wait much longer. Evidence for (a): confirmations flat while inflow +39% means yield per suspect fell sharply; the stock channel carries carry-forward duplicates. Evidence for (b): clearance −31.4%, the level shift is unambiguous, and two weeks of accumulation have now compounded.

**CFR checks.** Crude: 5126/10532 = 0.48671 (11-01) → 5354/10990 = 0.48717 (11-08) → 5593/11432 = 0.48924 (11-15) → 5775/11762 = **0.49099** (11-20) — rising, still essentially flat.
**Incremental CFR ÷ cumulative CFR:** w/e 11-15 realised (239/442)/0.48924 = 0.540724/0.48924 = **1.1052**; current w/e 11-22 (244/441)/0.49099 = 0.553288/0.49099 = **1.1268**; weekend-free on observed days only (182/330)/0.49099 = 0.551515/0.49099 = **1.1232**.
**Sequence: 1.155 (10-25) → 1.040 → 1.022 → 1.105 → ~1.123–1.127.** Last round I predicted ~1.10–1.13 for the then-current week and 1.105 realised. The ratio is still rising, so deaths are still being booked faster relative to cases — but the *rate of increase has decelerated* (+8.3 points last round, **+2.2 points** this round). The death-attribution catch-up pulse persists but is fading. This is the only *direct* case-vs-death delay signal available.

### 3.3 Growth factor for the cohort weights

Channels for the weekly incidence ratio r: booked ratio 0.998 (contaminated by both weeks' weekend estimates); **weekend-free Mon–Fri ratio 1.0123** (clean, primary); trailing-7 matched 471.8/449.4 = **1.0498**; inflow proxy +39%; recovered throughput +9.4%; deaths booked +2.2% (a delay signal, not an incidence signal).

Bookings **under**-state incidence when the delay curve is lengthening, and §3.2 says the queue deepened materially, so the clean 1.0123 should be nudged up; the trailing-7 window pulls up further; the inflow surge pushes up hardest but is the least trustworthy (it counts suspects, most of whom are discarded). I resolve at **r = 1.05/week** (prior 1.00), 90% range 0.92–1.25.
Daily growth g = 1.05^(1/7): ln 1.05 = 0.048790, /7 = 0.0069700, exp = **1.006994**. Weights w_i = g^i: 1.000000, 1.006994, 1.014037, 1.021129, 1.028271, 1.035463, 1.042705. **Σw = 7.148599** (running: 2.006994, 3.021031, 4.042160, 5.070431, 6.105894, 7.148599).
*Judgement call:* r is again the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it.

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677): R = 30.56 ⇒ m = 0.4677 × 30 = 14.031, + 0.4677 × 0.56 = 0.261912 ⇒ **14.293 d**. *(Mon–Fri variant: R = 28.25 ⇒ m = 0.4677 × 28 = 13.0956 + 0.4677 × 0.25 = 0.116925 ⇒ 13.213 d.)*
- *Deficit route, computed weekend-free*: at last week's adopted curve (m = 7.55, E[d] = 9.36, E/m = 1.240) and r = 1.00 as then assumed, expected 11-16…11-20 bookings = 326 × 1.00 = 326 against **330** observed ⇒ **surplus 4** at I ≈ 66.0/day ⇒ ΔE ≈ −4/66.0 = **−0.0606 d** ⇒ E ≈ 9.299 ⇒ m ≈ 9.299/1.240 = **7.499 d**.

**The two routes now diverge by 76–91% — more than double last round's record 33%, and that divergence IS the story.** The deficit route (what actually got booked versus expectation) says *unchanged*; the residence route (queue depth) says *nearly doubled*. Midpoint ≈ 10.6.

**Adopted median m = 9.45 days** (prior 7.55, **+25.2%**) — clearly below the midpoint, but the largest single-round move in the run history. The adopted value passes through **≈ 55%** of the +45.8% R signal (0.55 × 45.8% = 25.2%; 7.55 × 1.252 = 9.453).
*Why lengthen, and by more pass-through than last round's 43%:* (i) the stock rose a further 58% on matched Mon–Fri windows and is now +81.8% over two weeks, with every current-week day above every day of two weeks ago; (ii) clearance fell 31.4%; (iii) unlike last round, the outflow channels **no longer corroborate "no jam"** — deaths bookings decelerated from +8.6% to +2.2%, recovered from +24% to +9.4%, confirmations flat; (iv) my scoring record is of persistently *under*-shooting this lengthening (§6.5: last round's own R estimate came in 9.4% below realised, and R then rose another 46%).
*Why not follow the residence route:* (i) the deficit route is the direct realised measure and says flat — bookings actually *rose* 1.2% on matched windows; (ii) confirmations flat against inflow +39% means confirmed yield per suspect fell sharply, which is the signature of a widened detection net rather than a slower lab — and suspects that are discarded never enter this forecast's denominator at all; (iii) the stock channel contains literal carry-forward duplicates and one wild low, so its weekly mean is a noisy input; (iv) only 5 of 7 days are observed, and the two missing days are precisely the weekend, whose behaviour in this channel broke last round's sub-method.
*The honest position:* the two routes sit at roughly **p17 (7.50)** and **p91 (14.29)** of my m ladder in §5 — an explicit statement that I do not know which is right and am leaning modestly to the lower one, less so than last round.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time by 9.45/7.55, i.e. F_new(d) = F_old(d × 7.55/9.45) = F_old(0.798942 d). The asymptote is **held at 0.966** (see below), so no multiplicative correction is applied.
Worked example, d = 4: 4 × 0.798942 = 3.195768 ⇒ F_old = .172 + 0.195768 × (.241 − .172) = .172 + 0.013508 = **.185508 ⇒ .186**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .053 | .091 | .135 | .186 | .241 | .300 |

continuing .359 .419 .476 .530 .580 .625 .666 (d = 7…13); .703 .736 .765 .790 .812 .832 .849 (14…20); .862 .874 .885 .895 .903 .910 .917 (21…27); .922 .926 .931 .934 .937 .940 .942 (28…34); asymptote **0.966**.
Median check: F(9) = .476, F(10) = .530 ⇒ 9 + (0.500 − 0.476)/0.054 = 9 + 0.444 = **9.44 d** ✓. E[d] ≈ 9.36 × (9.45/7.55) = 9.36 × 1.251656 = **11.72 d**; E/m = 1.240, preserved by the pure time rescale.
*Asymptote held at 0.966, not raised, because* the positive accrual evidence **repeated but added nothing new** (upstream gained six days in seven, down from eight; values re-covered unchanged; no supersession in 50 days; the 11-15 Sunday published) while the negatives persist and one grew: the **11-02 row still has not healed at 22 days**, 10-07/10-08 are permanently blank (48/47 days), the suspect channels are dark (suspected cases and under-investigation frozen at 08-04 = **112 days**; suspected deaths at 07-11 = **136 days**), and 107 dumpless days of material are ageing somewhere. *Note also* that the near-doubled suspect stock does **not** argue for a higher asymptote: the denominator here is conditional on eventual confirmation, so suspects that are ultimately discarded are irrelevant to it.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653): R_d = 55.23 ⇒ m_d = 0.3653 × 55 = 20.0915, + 0.3653 × 0.23 = 0.084019 ⇒ **20.176 d**. *(Mon–Fri variant: R_d = 51.23 ⇒ 0.3653 × 51 = 18.6303 + 0.084019 ⇒ 18.714 d.)*
- *Deficit route, weekend-free*: at the prior curve (m_d = 10.40, E_d = 12.52, E_d/m_d = 1.2039) and r_d = 1.00 as then assumed, expected 11-16…11-20 deaths = 178 × 1.00 = 178 against **182** observed ⇒ **surplus 4** at I_d ≈ 36.4/day ⇒ ΔE_d ≈ −4/36.4 = **−0.10989 d** ⇒ E_d ≈ 12.410 ⇒ m_d = 12.410/1.2039 = **10.308 d**.

The routes diverge by 82–96%, mirroring the case side; midpoint ≈ 14.9. **Adopted median m_d = 12.05 days** (prior 10.40, **+15.9%**) — well below the midpoint and a *smaller proportional move than cases*.

*How the 15.9% was set.* Both metrics share the same confirmation queue, so the common lengthening factor must propagate; but the deaths-specific channels say deaths are still booking **relatively faster** than cases (incremental-CFR ratio up again, 1.105 → ~1.126, on a near-flat crude CFR; pending-outcome share down 23.88% → 23.35%). I therefore pass through **0.65 of the cases proportional move**: 0.65 × 25.2% = 16.4% ⇒ 10.40 × 1.164 = 12.106 ⇒ adopt **12.05**.
*Why not follow R_d:* R_d **borrows the case-side suspect stock in its numerator** — exactly the quantity §3.2 shows surged for detection-scale-up reasons unrelated to death-attribution timing, and it is more contaminated this round than last, because the stock growth is demonstrably in low-yield suspects (confirmations flat while inflow +39%).
*Why not hold flat as last round:* §6.6 records that holding flat was vindicated (the predicted CFR-ratio range was realised), but the *shared* queue signal is now far too large to ignore on both metrics, and the deaths-specific catch-up pulse is **fading** (CFR-ratio gain +8.3 points → +2.2 points; deaths bookings +8.6% → +2.2%). A fading relative acceleration plus a large common lengthening gives a moderate absolute lengthening — which is what 12.05 is.
*Judgement call, stated plainly:* I use r_d = 1.00 in the deficit route (the prior round's assumption, for comparability) rather than the booked 1.021, because true death occurrence should track case occurrence; reading the booked rise as a delay signal rather than an incidence signal is exactly what the deficit route is for.

⇒ **case–death curve gap 12.05 − 9.45 = 2.60 d** (prior runs 2.85, 3.60, 3.20, 2.80, 3.95 d). The continued narrowing is the direct consequence of the still-rising incremental-CFR ratio and is internally consistent with it.

**Curve.** F_d(d) = prior F_d rescaled in time by 12.05/10.40, i.e. F_d_new(d) = F_d_old(d × 10.40/12.05) = F_d_old(0.863071 d); asymptote **held at 0.940** (same reasoning as cases, plus: the suspected-deaths channel has been dark 136 days and 2747 confirmed cases still carry no recorded outcome):
.021 .044 .072 .104 .140 .180 .225 (d = 0…6); .271 .321 .367 .413 .458 .502 .545 (7…13); .583 .618 .650 .680 .708 .733 .755 (14…20); .775 .793 .807 .821 .832 .842 .851 (21…27); .860 .868 .875 .881 .885 .889 .894 (28…34).
Median check: F_d(11) = .458, F_d(12) = .502 ⇒ 11 + (0.500 − 0.458)/0.044 = 11 + 0.955 = **11.95 d** (0.10 d below the 12.05 target — the cost of tabulating to 3 dp, same order as prior runs' 0.09/0.07). E_d ≈ 12.52 × 1.158654 = **14.51 d**.

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights (Σw = **7.148599**).

### Cases

**Horizon 0, Branch A** (ages 6,5,4,3,2,1,0):
.300×1.000000 = 0.300000; .241×1.006994 = 0.242686; .186×1.014037 = 0.188611; .135×1.021129 = 0.137852; .091×1.028271 = 0.093573; .053×1.035463 = 0.054880; .022×1.042705 = 0.022939.
Running sum: 0.542686, 0.731297, 0.869149, 0.962722, 1.017602, **1.040541**. /7.148599 = 0.145559 ⇒ h0_A = **0.854441**.
**Branch B** (Saturday-only; ages 5…0 on i = 0…5, i = 6 contributes 0): 0.241000 + 0.187301 + 0.136895 + 0.092923 + 0.054498 + 0.022780 = **0.735397**; /7.148599 = 0.102873 ⇒ h0_B = **0.897127**.
**Branch C** (anchor-final; ages 4…0 on i = 0…4): 0.186000 + 0.135944 + 0.092277 + 0.054120 + 0.022622 = **0.490963**; /7.148599 = 0.068679 ⇒ h0_C = **0.931321**.
**Blend 0.94/0.05/0.01:** 0.94 × 0.854441 = 0.803175; 0.05 × 0.897127 = 0.044856; 0.01 × 0.931321 = 0.009313 ⇒ **0.857344**.

**+1** (ages 13…7): 0.666000 + 0.629371 + 0.588141 + 0.541198 + 0.489457 + 0.433859 + 0.374331 = **3.722357**; /7.148599 = 0.520712 ⇒ still **0.479288**.
**+2** (ages 20…14): 0.849000 + 0.837819 + 0.823398 + 0.806692 + 0.786627 + 0.762101 + 0.733022 = **5.598659**; /7.148599 = 0.783186 ⇒ still **0.216814**.
**+3** (ages 27…21): 0.917000 + 0.916365 + 0.915675 + 0.913910 + 0.910020 + 0.904995 + 0.898812 = **6.376777**; /7.148599 = 0.892032 ⇒ still **0.107968**.
**+4** (ages 34…28): 0.942000 + 0.946574 + 0.950153 + 0.953734 + 0.957320 + 0.958839 + 0.961374 = **6.669994**; /7.148599 = 0.933049 ⇒ still **0.066951**.
Increments: +1 = 0.857344 − 0.479288 = 0.378056; +2 = 0.262474; +3 = 0.108846; +4 = 0.041017. Σ = 0.790393; + residual 0.066951 = 0.857344 ✓.

**Two adopted adjustments.**
1. **Residual 0.062** (curve implies 0.066951; prior adopted ratio 0.92). I **keep the 0.92 ratio** ⇒ 0.066951 × 0.92 = 0.061595 ⇒ **0.062**. *Below the curve:* the series demonstrably self-heals for values and never revises down — prior values re-covered by the upstream catch-up are unchanged, `outdated_INSP_reports.csv` shows 5 supersessions and **none in 50 days**. *Ratio not tightened below 0.92:* the **11-02 row still has not healed at 22 days**, 10-07/10-08 are permanent, and 107 dumpless days of material are ageing. No new evidence moved the ratio either way this round.
   Rescale Σlate to 0.857 − 0.062 = 0.795: factor 0.795/0.790393 = 1.005829 ⇒ +1 = 0.380260, +2 = 0.264004, +3 = 0.109480, +4 = 0.041256 (Σ = 0.795000 ✓).
2. **Shave +1 by 2.5%** (0.009507), loading +0.0052 / +0.0026 / +0.0017 onto +2/+3/+4. *For the shave:* the curve-based +1 has over-predicted in every prior run. *Not larger than 2.5%:* **two** unobserved days now push material into week +1 (one more than any prior round), and the 11-17 mini-dump (+109, 1.65× the weekly mean) shows near-term catch-up capacity is live. *Not smaller:* upstream gained six days in seven rather than eight, a slight slip.
   ⇒ +1 = 0.370753, +2 = 0.269204, +3 = 0.112080, +4 = 0.042956 (Σ = 0.794993). Rounding to 3 dp with the identity closed:

| cases | +1 (11-29) | +2 (12-06) | +3 (12-13) | +4 (12-20) |
|---|---|---|---|---|
| `late_report_fraction` | **0.371** | **0.269** | **0.112** | **0.043** |
| `still_unreported_fraction` | **0.486** | **0.217** | **0.105** | **0.062** |

Coherence: 0.371 + 0.269 + 0.112 + 0.043 = 0.795; + 0.062 = **0.857** ✓; cumulative 0.857 − 0.371 = 0.486 → 0.217 → 0.105 → 0.062 ✓ (non-increasing ✓).

### Deaths

**Horizon 0, Branch A**: .225×1.000000 = 0.225000; .180×1.006994 = 0.181259; .140×1.014037 = 0.141965; .104×1.021129 = 0.106197; .072×1.028271 = 0.074036; .044×1.035463 = 0.045560; .021×1.042705 = 0.021897. Sum = **0.795914**; /7.148599 = 0.111337 ⇒ h0_A = **0.888662**.
**Branch B**: 0.180000 + 0.140979 + 0.105460 + 0.073521 + 0.045244 + 0.021745 = **0.566949**; /7.148599 = 0.079309 ⇒ h0_B = **0.920691**.
**Branch C**: 0.140000 + 0.104727 + 0.073011 + 0.044930 + 0.021594 = **0.384262**; /7.148599 = 0.053754 ⇒ h0_C = **0.946246**.
**Blend 0.94/0.05/0.01:** 0.835342 + 0.046035 + 0.009462 = **0.890839**.

**+1** (ages 13…7): 0.545000 + 0.505511 + 0.464429 + 0.421726 + 0.377375 + 0.332384 + 0.282573 = **2.928998**; /7.148599 = 0.409730 ⇒ still **0.590270**.
**+2** (ages 20…14): 0.755000 + 0.738126 + 0.717938 + 0.694368 + 0.668376 + 0.639916 + 0.607897 = **4.821621**; /7.148599 = 0.674485 ⇒ still **0.325515**.
**+3** (ages 27…21): 0.851000 + 0.847888 + 0.843679 + 0.838347 + 0.829815 + 0.821122 + 0.808096 = **5.839947**; /7.148599 = 0.816936 ⇒ still **0.183064**.
**+4** (ages 34…28): 0.894000 + 0.895217 + 0.897423 + 0.899615 + 0.899737 + 0.898782 + 0.896726 = **6.281500**; /7.148599 = 0.878704 ⇒ still **0.121296**.
Increments: +1 = 0.300569, +2 = 0.264755, +3 = 0.142451, +4 = 0.061768; Σ = 0.769543; + 0.121296 = 0.890839 ✓.

**Residual 0.112.** The curve implies 0.121296 (1.812× the cases curve residual 0.066951). Last run set the adopted deaths residual at **1.80×** the adopted cases residual; the case for lowering it further is weaker this round because the death-side acceleration is *fading* (CFR-ratio gain +8.3 → +2.2 points; deaths bookings +8.6% → +2.2%), so I **keep 1.80×** ⇒ 1.80 × 0.062 = 0.1116 ⇒ **0.112**. It stays well above the cases residual because the unobserved death queue is still deeper: suspected deaths dark **136 days** and **2747** confirmed cases carrying no recorded outcome at 11-20.
Rescale Σlate to 0.891 − 0.112 = 0.779 (factor 0.779/0.769543 = 1.012289): +1 = 0.304262, +2 = 0.268008, +3 = 0.144201, +4 = 0.062527. Shave +1 by the **same relative 2.5%** (0.007607), loading +0.0042/+0.0020/+0.0014 ⇒ +1 = 0.296655, +2 = 0.272208, +3 = 0.146201, +4 = 0.063927 (Σ = 0.778991). Rounding with the identity closed:

| deaths | +1 (11-29) | +2 (12-06) | +3 (12-13) | +4 (12-20) |
|---|---|---|---|---|
| `late_report_fraction` | **0.297** | **0.272** | **0.146** | **0.064** |
| `still_unreported_fraction` | **0.594** | **0.322** | **0.176** | **0.112** |

Coherence: 0.297 + 0.272 + 0.146 + 0.064 = 0.779; + 0.112 = **0.891** ✓; cumulative 0.891 − 0.297 = 0.594 → 0.322 → 0.176 → 0.112 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Third driver: the publication branch** (0.94/0.05/0.01). Folded into the *central value* of horizon 0 as a blend and contributing to its upper tail; by construction it vanishes from +1 onward.
- **Fourth driver: an unmodelled batch release.** 107 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.070 at p95, +0.045 p90, +0.028 p85, +0.017 p80, +0.009 p75, +0.005 p70, +0.002 p65, +0.001 p60, 0 below — larger than last run's because the gap grew from 100 to 107 days) and smaller ones to cases `late_+3` (+0.012 p95, +0.007 p90, +0.003 p85, +0.001 p80) and deaths `late_+3` (+0.020 p95, +0.012 p90, +0.006 p85).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases and deaths `late_+1` (both *decreasing* in m), cases `late_+2` (peaks near p75), cases `late_+4` (nearly flat), deaths `late_+2` (peaks near p45) and deaths `late_+3` (peaks near p85) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. Where the sorted median then differs from the median-path value I shift the whole sorted set so the reported median matches the median scenario and the §4 identity is preserved for the medians: **cases `late_+2` shifted +0.004293** (sorted median 0.264707 → 0.269000) and **deaths `late_+2` shifted +0.009078** (0.262922 → 0.272000). Cases `late_+1`/`late_+4` and deaths `late_+1`/`late_+3` sort to medians of exactly 0.371000 / 0.043000 / 0.297000 / 0.146000, so no shift was needed.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ~±0.035 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 9.45, spread **0.66×–1.62×** — *wider again* than last run's 0.70×–1.50×, because the two routes diverged by 76–91% (against 33%): p05 6.25, p10 6.90, p15 7.35, p20 7.72, p25 8.05, p30 8.35, p35 8.62, p40 8.89, p45 9.17, **p50 9.45**, p55 9.76, p60 10.10, p65 10.50, p70 10.95, p75 11.48, p80 12.12, p85 12.95, p90 14.05, p95 15.30 days. *(The deficit route 7.50 sits at ≈ p17; the residence route 14.29 at ≈ p91, its Mon–Fri variant 13.21 at ≈ p86.)*
**For m_d (deaths)**, median 12.05, spread **0.64×–1.68×** (p05 7.70 … p95 20.25) — wider still in relative terms than cases, because the death routes diverged 82–96% and attribution timing cannot be separated from a genuine mortality change: p05 7.70, p10 8.55, p15 9.15, p20 9.62, p25 10.05, p30 10.45, p35 10.82, p40 11.20, p45 11.62, **p50 12.05**, p55 12.50, p60 13.00, p65 13.58, p70 14.25, p75 15.05, p80 16.00, p85 17.20, p90 18.70, p95 20.25 days. *(The deficit route 10.31 sits at ≈ p27; the residence route 20.18 at ≈ p95, its Mon–Fri variant 18.71 at ≈ p90.)*

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at four anchor scales per metric in an earlier run; because the family is the *same* one-parameter time-stretch family (this round's curves are further stretches of the same base), I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the family's interpolated value at the same m). Δ absorbs what changed — branch blend, new weights — none of which is strongly m-dependent, so a constant shift is the right first-order correction.

*Cases.* Family anchors: m = 4.90 (0.717305, 0.186922, 0.072678, 0.047355, 0.040678), 6.70 (0.798406, 0.313322, 0.115478, 0.064556, 0.049278), 8.00 (0.834406, 0.398722, 0.161078, 0.087756, 0.060978), 9.80 (0.867706, 0.499522, 0.234279, 0.120556, 0.082978), 11.80 (0.893706, 0.591522, 0.320279, 0.156556, 0.110978). Segment slopes per day: [4.90,6.70] (0.045056, 0.070222, 0.023778, 0.009556, 0.004778); [6.70,8.00] (0.027692, 0.065692, 0.035077, 0.017846, 0.009000); [8.00,9.80] (0.018500, 0.056000, 0.040667, 0.018222, 0.012222); [9.80,11.80] (0.013000, 0.046000, 0.043000, 0.018000, 0.014000). My p95 (15.30) needs an extension beyond 11.80; continuing the declining/rising slope pattern I add **[11.80,15.30] = (0.009000, 0.037000, 0.041500, 0.021500, 0.016500)**, giving m = 15.30 → (0.925206, 0.721022, 0.465529, 0.231806, 0.168728).
Family value at m = 9.45 = 8.00-anchor + 1.45 × the [8.00,9.80] slopes = (0.861231, 0.479922, 0.220045, 0.114178, 0.078700). My exact values at 9.45 (§4): (0.857344, 0.479288, 0.216814, 0.107968, 0.066951) ⇒ **Δ = (−0.003887, −0.000634, −0.003231, −0.006210, −0.011749)**, all negative as expected.
*Deaths.* Family anchors: 6.45 (0.788000, 0.299403, 0.124006, 0.082604, 0.070101), 9.50 (0.863201, 0.480503, 0.225705, 0.129205, 0.093000), 11.80 (0.892101, 0.582602, 0.318204, 0.179306, 0.121601), 14.80 (0.914400, 0.676901, 0.430305, 0.261206, 0.169901), 17.80 (0.927900, 0.742901, 0.526305, 0.348206, 0.226901). Slopes: [6.45,9.50] (0.024656, 0.059377, 0.033344, 0.015279, 0.007508); [9.50,11.80] (0.012565, 0.044391, 0.040217, 0.021783, 0.012435); [11.80,14.80] (0.007433, 0.031433, 0.037367, 0.027300, 0.016100); [14.80,17.80] (0.004500, 0.022000, 0.032000, 0.029000, 0.019000). My p95 (20.25) needs a further **[17.80,21.00] = (0.003000, 0.016000, 0.026000, 0.030000, 0.021000)**, damped again, giving m = 21.00 → (0.937500, 0.794101, 0.609505, 0.444206, 0.294101).
Family at m_d = 12.05 = 11.80-anchor + 0.25 × the [11.80,14.80] slopes = (0.893959, 0.590460, 0.327546, 0.186131, 0.125626); my exact values (0.890839, 0.590270, 0.325515, 0.183064, 0.121296) ⇒ **Δ = (−0.003120, −0.000190, −0.002031, −0.003067, −0.004330)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved — they move the family's curve values onto my adopted §4 values): cases h0 **−0.000344**, still_+1 **+0.006712**, +2 **+0.000186**, +3 **−0.002968**, +4 **−0.004951**; deaths h0 **+0.000161**, still_+1 **+0.003730**, +2 **−0.003515**, +3 **−0.007064**, +4 **−0.009296**.
**Combined per-quantity offset applied to every family value** (Δ + §4): cases h0 −0.004231, S1 +0.006078, S2 −0.003045, S3 −0.009178, S4 −0.016700; deaths h0 −0.002959, S1 +0.003540, S2 −0.005546, S3 −0.010131, S4 −0.013626. *Verification at the median:* cases 0.861231 − 0.004231 = 0.857000 ✓, 0.479922 + 0.006078 = 0.486000 ✓, 0.220045 − 0.003045 = 0.217000 ✓, 0.114178 − 0.009178 = 0.105000 ✓, 0.078700 − 0.016700 = 0.062000 ✓; deaths 0.893959 − 0.002959 = 0.891000 ✓, 0.590460 + 0.003540 = 0.594000 ✓, 0.327546 − 0.005546 = 0.322000 ✓, 0.186131 − 0.010131 = 0.176000 ✓, 0.125626 − 0.013626 = 0.112000 ✓.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor f = |p − 50|/45): cases h0 ∓0.018; cases still_+3 ∓0.010; cases still_+4 ∓0.024; cases `late_+1` ±0.022 (shave-size uncertainty); cases `late_+2` ±0.016 (shape of the 2-week catch-up, which the family forces into a narrow peak); cases `late_+4` ±0.010 (capped so p05 stays > 0); deaths h0 ∓0.022; deaths still_+3 ∓0.014; deaths still_+4 ∓0.029; deaths `late_+1` ±0.020; deaths `late_+2` ±0.013; deaths `late_+3` ±0.018; deaths `late_+4` ±0.011. **All are larger than last run's**, because the independent routes diverged by 76–96% against 33%/31%. `still_+1` and `still_+2` get no extra widening: the m-ladder alone already spans 0.288–0.727 and 0.102–0.462 (cases) and 0.377–0.786 and 0.160–0.584 (deaths).

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.756–0.939** (width 0.183, against the prior's 0.180); still_+1 0.288–0.727; still_+4 0.006–0.176. Deaths: h0 **0.794–0.954** (width 0.160, against the prior's 0.153); still_+1 0.377–0.786; still_+4 0.037–0.294. Both bands widened for the third run running.

---

## 6. Scoring the prior (`2026-11-17`) and what I changed

The prior forecast the **w/e 11-15 cohort** from an anchor at 11-14. Its headline (0.815 of that cohort's eventual cases unreported at 11-15) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries. Week +1 of that cohort (w/e 11-22) is now itself 5/7 observed.

1. **Its adopted whole-week totals were slightly high.** It adopted **458** cases and **247** deaths for w/e 11-15; realised **442** and **239** — errors **+3.6%** and **+3.3%** (the round before: +2.6% / +2.2%). A mild deterioration, same direction.
2. **Its Sunday shades over-predicted for the fifth round running.** It predicted Sunday 11-15 at ≈ +71 cases / +34 deaths; realised **+56 / +25** (errors **+26.8% / +36.0%**; prior rounds +15.4%/+16.5%, before that +46%/+103%). The 11-15 Sunday-to-Mon–Sat ratio came in at 56/64.333 = 0.870 for cases and 25/35.667 = 0.701 for deaths, below even the cut-down 1.10/0.95 shades. **Change:** the Sunday-only shade is **replaced** this round by a two-day, Mon–Fri-based weekend extrapolation cross-checked against a Mon–Fri-share route (§3.1); the two routes agree to 0.1%, which is the structural fix for a persistently biased single-day shade.
3. **Its publication branch was right for the sixth time.** It put 0.95 on an 11-15 SitRep existing; the row is in the series (11432/5593/3109/1681), though at a small size (Sunday/Mon–Fri ratio 0.859). **Change:** with **two** unobserved days this round, the branch becomes three-way at **0.94/0.05/0.01** rather than a straight two-way raise.
4. **Its isolation-stock sub-method broke.** It estimated the w/e 11-15 mean at 1254.1; realised **1323.29** (5.2% under, against 0.27% errors in the two rounds before), because the Sunday carried forward at 1681 instead of dropping to the projected ~1197. The channel's weekend ratios are now 0.963/0.944, 0.985/0.942, 1.424/1.424 — no stable pattern. **Change:** the stock input is treated as a noisy level indicator only; every §3.2 conclusion is stated both on the week mean and on an **estimate-free Mon–Fri** basis, and the latter is what the m decision rests on.
5. **Its case-pipeline reading under-shot again, for the fifth consecutive week.** It adopted m = 7.55 on its own R estimate 19.167; recomputed on realised data that week's R was **20.957** (9.4% higher than estimated). R has now risen a further **+45.8%** to 30.56, driven by an **+81.8% two-week jump** in the isolation stock. **Change:** m 7.55 → **9.45**, raising the pass-through of the R signal from ~43% to **~55%**, because this round's outflow channels no longer corroborate "no jam" (deaths bookings +8.6% → +2.2%, recovered +24% → +9.4%, confirmations flat).
6. **Its decision to hold m_d flat was vindicated.** It held 10.40 and predicted the incremental-CFR ratio at ~1.10–1.13; realised **1.105**. The death signal persisted rather than reversing, which is exactly what holding the point (rather than chasing the weekly signal in either direction, as in the three rounds before) was designed to respect. **Change:** m_d now moves — to **12.05** — but only through the *shared* queue factor (0.65 of the cases proportional move), not on a deaths-specific signal; the deaths-specific signal is itself **fading** (+8.3 → +2.2 CFR-ratio points).
7. **Its r = 1.00 was slightly low.** Realised weekend-free Mon–Fri ratio 1.0123; trailing-7 matched 1.0498; booked 0.998. **Change:** raised to **1.05**, which restores non-uniform cohort weights (Σw = 7.148599).
8. **Its "11-02 will never heal" reclassification held.** The row is still absent at 22 days. **Change: none** — it continues to cap the residual ratio at 0.92 and the asymptotes.
9. **Its forward-only-accrual reading held for the second round.** Upstream advanced to 11-20, re-covering 11-14 onward unchanged, and `outdated_INSP_reports.csv` has logged no supersession in 50 days. **Change:** this no longer earns an asymptote *raise* (0.966 / 0.940 **held**), because the evidence merely repeated while the negatives persisted and one (the 11-02 row) hardened.
10. **Its interval widening was right and is repeated a third time.** The routes have now diverged 76–96%. **Change:** cases h0 width 0.180 → **0.183**, deaths 0.153 → **0.160**, with larger per-row shape allowances throughout.
11. **Its implied-count trickle arithmetic held up.** It put the cases backfill trickle at 52.9/day; recomputed on realised data (booked 442, true ≈ 457.6, its h0 0.815 ⇒ on-time 85) it was **51.0/day**, a 3.7% over-statement traceable to point 2.
12. **A new observation it could not have made: the 11-17 mini-dump.** +109 cases and +48 deaths on the *same* day, 1.65× and 1.32× the respective weekly means — the largest daily case step in the recent record. **Change:** it keeps the +1 shave at 2.5% rather than enlarging it (near-term catch-up capacity is demonstrably live), and it is *not* treated as a reconciliation batch, so the 107-dumpless-day right-tail allowance stands.

**Changes made as a result.** (i) Sunday-only shade **replaced** by a two-day Mon–Fri weekend extrapolation with a share-route cross-check; (ii) m 7.55 → **9.45**, pass-through of the R signal 43% → **55%**; (iii) m_d 10.40 → **12.05** via the shared factor only (0.65 of the cases proportional move), gap 2.85 → **2.60 d**; (iv) r 1.00 → **1.05**, weights non-uniform again; (v) both asymptotes **held** (cases 0.966, deaths 0.940); (vi) residual ratio held at **0.92** (0.062) and the deaths multiple held at **1.80×** (0.112); (vii) publication branch becomes three-way **0.94/0.05/0.01** for two unobserved days; (viii) both metrics' intervals **widened again**, with new shape allowances on cases `late_+2` and deaths `late_+3`; (ix) batch allowance on deaths `late_+2` enlarged (100 → 107 dumpless days); (x) the isolation-stock channel downgraded to a noisy level indicator after its sub-method's 5.2% miss, with every conclusion restated estimate-free.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 441/0.966 = **456.5**. *Propagated route:* w/e 11-15 booked 442 at asymptote 0.966 ⇒ true ≈ 457.6; × r = 1.05 ⇒ **480.5**. The two disagree by 5.0% — noted rather than hidden; the gap is exactly the r = 1.05 nudge, which the booked series (ratio 0.998) does not itself show. Adopt the midpoint **≈ 468 true cases** in 11-16…11-22 (roughly 400–545).
*Deaths, direct:* 244/0.940 = **259.6**; *propagated:* 239/0.940 = 254.3 × 1.05 = **267.0**. These agree to 2.8% (last round they disagreed 8%). Adopt **≈ 263** (roughly 220–315).
**Implied arrivals (medians × cohort).** Cases — not yet reported at 11-22 ≈ 0.857 × 468 = **401**; arriving in week +1 ≈ 174, +2 ≈ 126, +3 ≈ 52, +4 ≈ 20; still outstanding after four weeks ≈ **29**. Deaths — ≈ 0.891 × 263 = **234** outstanding at 11-22; +1 ≈ 78, +2 ≈ 72, +3 ≈ 38, +4 ≈ 17; ≈ **29** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.857) × 468 = **67** cases, so of the ≈ **441** booked during 11-16…11-22, ≈ **374 (85%) were late reports for earlier cohorts** = **53.4/day**. The same statistic for w/e 11-15 recomputed on realised data (booked 442, true ≈ 457.6, prior h0 0.815 ⇒ on-time 85) is 357/7 = **51.0/day**. The case backfill stream is **up 4.7%** — a pipeline clearing a little faster in absolute terms while its input queue deepens far faster, which is the arithmetic form of the §3.2 tension.
For deaths: on-time = (1 − 0.891) × 263 = **29**, so of ≈ 244 booked, ≈ **215 (88%)** were late reports for earlier cohorts = **30.7/day**, against (booked 239, true ≈ 254.3, prior h0 0.871 ⇒ on-time 33) 206/7 = **29.4/day** for w/e 11-15 — **+4.4%**. Both streams have converged on the same modest growth rate, consistent with the fading relative death-attribution pulse.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so R_d is contaminated by exactly the inflow surge that makes this week's reading hard to interpret (§3.5).
(ii) **Attribution timing cannot be separated from true mortality.** The incremental-CFR ratio's continued rise (1.105 → ~1.126) on a near-flat crude CFR reads as a persisting attribution catch-up, but a genuine rise in mortality would look identical in these aggregates. A date-of-death field would settle it; there is none, so the deaths intervals stay the wider of the two in relative terms.
(iii) **Testing / detection scale-up cannot be assessed directly — and it is now the decisive confounder.** No test-count, lab-capacity or turnaround series exists in the repo. I cannot separate "a far longer queue because the detection net widened to low-yield suspects" (which would barely lengthen the delay for material that *does* confirm) from "a far longer queue because confirmation capacity is saturated" (which would lengthen it a great deal). The two imply delay medians of ~7.5 d and ~14 d respectively, and both are inside my ladder. **That single unresolvable ambiguity is why the cases m interval spans 6.25–15.30 d and why I passed only ~55% of the R signal into m** — it is the largest source of uncertainty in this file.
(iv) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 107-dumpless-day count.
(v) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**112 days**), `national_cumulative_suspected_deaths` at 07-11 (**136 days**). The suspects-in-isolation stock is the only window onto pending confirmations, and it both nearly doubled and showed literal carry-forward duplicates this round.
(vi) **Two-day truncation and gap fragility — worse this round.** The 11-21 and 11-22 figures are both extrapolated, not observed (last round only one day was), and the analogous single-day extrapolation then missed by 26.8%/36.0%; that is why every structural input (m, m_d, r) is computed weekend-free on matched Mon–Fri windows, and the §3.2 incremental-CFR signal is reported both ways (1.127 extrapolated, 1.123 on observed days only). The anchor row 11-20 is mirror-sourced and cross-checked, not fallback-only. The 11-02 row remains absent entirely.
(vii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are an earlier run's exactly-computed family table shifted by a constant Δ, rather than nineteen fresh full-table evaluations, with two slope segments (cases 11.80→15.30, deaths 17.80→21.00) extrapolated to cover the wider tails. Δ is pinned to my own exact median computation, so the median row is exact; the far tails carry a small approximation error (≲0.006, slightly larger than last round because the median m moved far enough that the adopted scale now sits in a different anchor segment), far inside the quoted intervals.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.371+0.269+0.112+0.043 = 0.795, +0.062 = 0.857 = h0; deaths 0.297+0.272+0.146+0.064 = 0.779, +0.112 = 0.891 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.756/0.288/0.102/0.041/0.006, p25 0.821/0.408/0.160/0.074/0.032, p50 0.857/0.486/0.217/0.105/0.062, p75 0.895/0.583/0.303/0.147/0.103, p95 0.939/0.727/0.462/0.233/0.176; deaths p05 0.794/0.377/0.160/0.078/0.037, p25 0.855/0.508/0.242/0.123/0.070, p50 0.891/0.594/0.322/0.176/0.112, p75 0.925/0.686/0.433/0.266/0.177, p95 0.954/0.786/0.584/0.426/0.294); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §5 ladder and the §5 offsets; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata, or `outdated_INSP_reports.csv`.
