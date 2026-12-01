# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-12-01 · **information cutoff** 2026-12-01T06:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-12-01.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series, now running through **2026-11-29**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — **re-read fresh this run.** The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) now reaches **2026-11-29** for all four live channels (cases **12366**, deaths **6082**, recovered **3421**, suspects in isolation **1194**), matching the series' 11-29 row exactly. `insp_fallback` is recorded for 2026-11-29 (SitRep N°199) with an **empty `values` dict** and `grid_indicators_found` covering the four live indicators — i.e. **the final row is mirror-sourced, not fallback-only**, for the third consecutive round. Suspected-case / suspected-death / under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04). **No new `github_parser_conflicts` entry after 2026-11-06** — no fresh metadata/series disagreement this round.
3. `data/processed/outdated_INSP_reports.csv` — still 5 rows, newest `moved_at` **2026-10-05**. **No report superseded in 57 days.** No downward-revision event anywhere in the current window; all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-11-24.csv` and `reasoning/2026-11-24_future-underreporting.md` — my previous round for this task, scored in §6. No `prior_forecasts/` mount this run, per the contract; the in-repo history is used instead.
5. Calibration constants inherited through the run chain (2026-09-15 → 2026-11-24 future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), calibrated on the 2026-08-25 run.

**Data-quality notes re-derived this run.**
- **Upstream advanced nine days (11-20 → 11-29) in seven days of wall clock** — a *full* catch-up and more (prior rounds: six and eight days). The anchor-to-forecast lag has fallen from 4 days (11-20 vs 11-24) to **2 days** (11-29 vs 12-01), the shortest in the run chain. Every prior value the mirror re-covers is unchanged (11-20 still reads 11762 / 5775 / 3240 / 2036 — identical to last round's anchor). **Forward-only, non-lossy accrual confirmed for the third consecutive round, and strengthened.**
- **The 2026-11-02 hole did NOT heal — 29 days on.** The series still jumps 11-01 → 11-03 with no row at all for 11-02. Row-level loss remains definitively demonstrated; this still caps how far the asymptotes and the residual ratio can be moved.
- **2026-10-07 / 2026-10-08 still carry no cases/deaths cells after 55 / 54 days** — permanent. The 2026-10-25 `national_suspected_cases_in_isolation` cell is also still blank (35 days).
- **`national_suspected_cases_in_isolation` COLLAPSED and is the dominant signal of this round.** 11-21 2208, 11-22 2124, then 11-23 **1161** — a fall of 963 (−45.3%) in a single day — and 1092, 1248, 1183, 1160, 1222, 1194 thereafter. Last round's near-doubling has unwound almost entirely. Analysed in §3.2. The channel's known defects (literal carry-forward duplicates earlier in November, one wild low at 651 on 11-09) mean individual cells stay unreliable, but a 45% one-day drop sustained across all seven subsequent days is a level shift, not a cell error.
- Metadata/series disagreements, noted as required: the previously-recorded conflicts stand (11-06 `github_value` 10878 vs `parser_value` 10879 cases and 2919 vs 2935 recovered; 10-30 5058 vs 5372 deaths — all `github_retained`). The series carries the GitHub values in every case. **I use the series throughout.** No new conflict was logged for any date after 11-06.

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator, and no epi-week completeness flag exists anywhere in `data/processed/`. See §7 for what that forecloses. Only population-level surveillance aggregates were used; no operational, clinical or laboratory-method material was read or relied on.

---

## 2. Frame

- **anchor_date = 2026-11-29** — latest date on or before the cutoff with a reported cumulative confirmed figure (verified: it is the last row of `DRC_numerical_data_daily.csv`). **anchors: cases 12366, deaths 6082** (also recovered 3421, suspects in isolation 1194). Mirror-confirmed (§1.2).
- **current_week_ending = 2026-11-29** (latest Sunday ≤ forecast_date 2026-12-01, a Tuesday). **anchor_date = current_week_ending: for the first time in this run chain the cohort week is FULLY OBSERVED** — zero unobserved days, no weekend extrapolation, **no publication branch at all**. Every structural input below is computed on realised cells.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-11-23 … 2026-11-29** that will eventually be reported as confirmed. Index cohort days i = 0 (11-23, oldest) … 6 (11-29, newest).
- Horizons: 0 = reported by 11-29; **+1 = 2026-12-06, +2 = 2026-12-13, +3 = 2026-12-20, +4 = 2026-12-27** — the four Sundays strictly after forecast_date, equal to current_week_ending + 7k, consistent with the runtime contract.
- **Age geometry.** At 11-29 cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 7/7 days observed

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 10-25 | 10060 | 508 | 4887 | 285 |
| 11-01 | 10532 | 472 | 5126 | 239 |
| 11-08 | 10990 | 458 | 5354 | 228 |
| 11-15 | 11432 | 442 | 5593 | 239 |
| 11-22 | 11886 | **454** | 5832 | **239** |
| **11-29 (current, 7 of 7 days observed)** | **12366** | **480** | **6082** | **250** |

**Daily increments inside the cohort week** (cases): 11-23 +69, 11-24 +66, 11-25 +68, 11-26 +87, 11-27 +78, 11-28 +64, 11-29 +48. Running: 69, 135, 203, 290, 368, 432, **480** ✓ (= 12366 − 11886).
Deaths: 11-23 +35, 11-24 +37, 11-25 +39, 11-26 +35, 11-27 +47, 11-28 +31, 11-29 +26. Running: 35, 72, 111, 146, 193, 224, **250** ✓ (= 6082 − 5832).

**No extrapolation is required this round.** 480 and 250 are observed totals, not adopted estimates. Booked week-over-week ratios: cases 480/454 = **1.0573**; deaths 250/239 = **1.0460**.

**Weekend-free Mon–Fri comparison** (the primary structural channel, carried forward for comparability):

| 5-day window | cases | deaths |
|---|---|---|
| 11-09 … 11-13 | 11316 − 10990 = **326** | 5532 − 5354 = **178** |
| 11-16 … 11-20 | 11762 − 11432 = **330** | 5775 − 5593 = **182** |
| 11-23 … 11-27 | 12254 − 11886 = **368** | 6025 − 5832 = **193** |

Ratios: cases 330/326 = 1.0123, then 368/330 = **1.1152**; deaths 182/178 = 1.0225, then 193/182 = **1.0604**. **Both metrics' bookings accelerated sharply — cases at the fastest weekly rate since mid-October.** This is the single most important counterweight to any "the pipeline is jamming" reading and the decisive input to §3.2.

**Matched trailing-7-day windows, C(D) − C(D−7)**, cases:

| D | 11-23 | 11-24 | 11-25 | 11-26 | 11-27 | 11-28 | 11-29 |
|---|---|---|---|---|---|---|---|
| cases | 451 | 408 | 409 | 453 | 492 | 497 | **480** |

Mean = (451+408+409+453+492+497+480)/7 = 3190/7 = **455.71**. Prior week (D = 11-16…11-22: 462, 499, 483, 469, 446, 445, 454) = 3258/7 = **465.43**. Ratio **0.9791** — the one channel that reads *down*, because the prior week's mean was inflated by the 11-17 spike that has now rolled out of the window.

**Dumps.** Largest single-day case step in the cohort week is **+87 (11-26)** against 480/7 = 68.571/day — factor **1.269**, well down from last week's 1.652 (11-17, +109). Largest single-day death step **+47 (11-27)** against 250/7 = 35.714/day — factor **1.316**. Neither is remotely a reconciliation batch; both are ordinary publication-day variation. Days since the measured 08-09 reconciliation batch (+172 cases / +95 deaths) to the cutoff: 22 (Aug) + 30 (Sep) + 31 (Oct) + 30 (Nov) + 1 (Dec) = **114 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore keeps (and slightly enlarges) a right-tail allowance in the +2/+3 rows (§5).

### 3.2 Backlog depth — the suspect queue drained; last round's jam signal has unwound

7-day means of `national_suspected_cases_in_isolation`:

- **w/e 11-08** (11-02 interpolated at 1010): **1014.86** (unchanged).
- **w/e 11-15**: 651 + 981 + 1676 + 1538 + 1055 + 1681 + 1681 = **9263** ⇒ /7 = **1323.29**.
- **w/e 11-22** (now fully observed): 1743 + 1743 + 1722 + 2079 + 2036 + 2208 + 2124. Running: 3486, 5208, 7287, 9323, 11531, **13655** ⇒ /7 = **1950.71**. *(Last round estimated 1925.1 — a 1.3% under-estimate, a big improvement on the prior round's 5.2% miss; see §6.4.)*
- **w/e 11-29** (fully observed): 1161 + 1092 + 1248 + 1183 + 1160 + 1222 + 1194. Running: 2253, 3501, 4684, 5844, 7066, **8260** ⇒ /7 = **1180.00**.

**Sequence 1014.86 → 1323.29 → 1950.71 → 1180.00: the stock fell 39.5% in one week**, back *below* its w/e 11-15 level (−10.8%) and only 16.3% above w/e 11-08. **Estimate-free Mon–Fri level sequence: 1180.2 → 1864.6 → 1168.8 — the 58.0% rise fully reversed (−37.3%).** Every day of w/e 11-29 (≤ 1248) is below every day of w/e 11-22 (≥ 1722). The ordering does not depend on any interpolated cell.

**Clearance rate** (confirmations/day ÷ stock): (480/7)/1180.00 = 68.571/1180.00 = **0.05811**, against (454/7)/1950.71 = 64.857/1950.71 = 0.033248 ⇒ **+74.8%**.
**Implied case residence time** R = stock ÷ confirmations/day: 1180.00/68.571 = **17.21 d**, against 1950.71/64.857 = 30.08 ⇒ **−42.8%**. *(Estimate-free Mon–Fri variant: 1168.8/73.6 = 15.88 d against 1864.6/66.0 = 28.25 ⇒ −43.8%. Upper bound on true residence — discharges include discards — used only as a ratio.)*
**R sequence across four weeks: 15.51 → 20.96 → 30.08 → 17.21.** The 11-22 spike was transient and has substantially unwound.
**Death-side residence proxy** R_d = stock ÷ deaths/day: 1180.00/(250/7 = 35.714) = **33.04 d**, against 1950.71/(239/7 = 34.143) = 57.13 ⇒ **−42.2%**. *(Mon–Fri variant 1168.8/38.6 = 30.28 against 1864.6/36.4 = 51.23 ⇒ −40.9%.)*

**Jam-clearing or mass discard? The data answer this, and the answer matters.** Last round I named two readings I could not separate: (a) the detection net widened to low-probability suspects, so confirmed yield per suspect fell and the *confirmation-relevant* queue grew far less than the stock; (b) processing capacity saturated and the cohort would really wait much longer. This week discriminates between them:

- If (b) — a jam now clearing — a 963-person one-day stock fall would have to appear as a surge of confirmations. **It did not.** Confirmations rose by only 26 on the week (454 → 480) and 38 on matched Mon–Fri windows (330 → 368). A drop of ~770 in the weekly mean stock against a rise of ~26–38 in weekly confirmations means **the overwhelming majority of the departing stock left without being confirmed**, i.e. was discarded or de-listed.
- If (a) — a widened net later purged — exactly this pattern is expected, and the *inflow proxy* corroborates it: Δstock/day + confirmations/day = (1180.00 − 1950.71)/7 + 68.571 = −110.10 + 68.571 = **−41.5/day**, i.e. the proxy goes negative and becomes meaningless, which only happens under mass discard.

⇒ **Reading (a) is now the supported one**, and that retroactively says last round's queue-depth alarm over-read the delay signal. Corroborating outflow channels this week are mixed but on balance healthy: deaths bookings **+4.6%** (239 → 250; Mon–Fri +6.0%), confirmation throughput **+5.7%** (64.86 → 68.57/day), recovered throughput **down 19.7%** (w/e 11-15 158, 11-22 173, 11-29 139 — the one channel that decelerated), pending-outcome share still falling: cases − deaths − recovered = 11432 − 5593 − 3109 = 2730 (**23.88%**) at 11-15 → 11886 − 5832 − 3282 = 2772 (**23.32%**) at 11-22 → 12366 − 6082 − 3421 = **2863** (**23.15%**) at 11-29.

**CFR checks.** Crude cumulative: 5593/11432 = 0.48924 (11-15) → 5832/11886 = **0.49066** (11-22) → 6082/12366 = **0.49183** (11-29) — still drifting up, still essentially flat.
**Incremental CFR ÷ cumulative CFR:** w/e 11-22 (239/454)/0.49066 = 0.526432/0.49066 = **1.0729**; w/e 11-29 (250/480)/0.49183 = 0.520833/0.49183 = **1.0590**.
**Sequence: 1.155 (10-25) → 1.040 → 1.022 → 1.105 (11-15) → 1.073 (11-22) → 1.059 (11-29).** Last round I predicted ~1.123–1.127 for w/e 11-22; realised **1.073** — I over-predicted by ~5 points, and it fell again this week. **The death-attribution catch-up pulse is now clearly decaying toward 1**: deaths are no longer being booked materially faster than cases. This is the only *direct* case-vs-death delay signal available, and its decay is what widens the case–death curve gap in §3.5.

### 3.3 Growth factor for the cohort weights

Channels for the weekly incidence ratio r: **booked ratio 1.0573 — clean for the first time, since both weeks are fully observed with no extrapolation anywhere**; Mon–Fri matched 368/330 = **1.1152**; trailing-7 matched 455.71/465.43 = **0.9791**; deaths booked 1.0460; recovered throughput 0.8035; inflow proxy unusable (negative, §3.2).

Bookings **over**-state incidence when the delay curve is *shortening* — and §3.4 concludes it is shortening, the reverse of last round. So the clean 1.0573 should be nudged **down**; the trailing-7 window pulls down further; Mon–Fri pulls up. I resolve at **r = 1.02/week** (prior 1.05), 90% range 0.90–1.18.
Daily growth g = 1.02^(1/7): ln 1.02 = 0.0198026, /7 = 0.00282894, exp = **1.0028329**. Weights w_i = g^i: 1.000000, 1.002833, 1.005674, 1.008523, 1.011380, 1.014245, 1.017118. **Σw = 7.059773** (running: 2.002833, 3.008507, 4.017030, 5.028410, 6.042655, 7.059773).
*Judgement call:* r remains the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it.

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677): R = 17.21 ⇒ m = 0.4677 × 17 = 7.9509, + 0.4677 × 0.2083 = 0.097422 ⇒ **8.048 d**. *(Mon–Fri variant: R = 15.88 ⇒ 0.4677 × 15 = 7.0155 + 0.4677 × 0.88 = 0.411576 ⇒ 7.427 d.)*
- *Deficit route, computed weekend-free*: at last week's adopted curve (m = 9.45, E[d] = 11.72, E/m = 1.240) and r = 1.05 as then assumed, expected 11-23…11-27 bookings = 330 × 1.05 = 346.5 against **368** observed ⇒ **surplus 21.5** at I ≈ 368/5 = 73.6/day ⇒ ΔE ≈ −21.5/73.6 = **−0.29212 d** ⇒ E ≈ 11.428 ⇒ m ≈ 11.428/1.240 = **9.216 d**. *(At r = 1.00: expected 330, surplus 38, ΔE = −38/73.6 = −0.51630, E = 11.204, m = 9.035 d.)*

**The four routes now span 7.43–9.22 — a 24% divergence, the narrowest in the run history** (last round 76–91%, the round before 33%). For the first time the *residence* route sits **below** the deficit route, i.e. the queue-depth channel has stopped demanding a longer delay and now demands a shorter one. Full-week midpoint (8.048 + 9.216)/2 = **8.632**; Mon–Fri midpoint (7.427 + 9.035)/2 = 8.231.

**Adopted median m = 8.60 days** (prior 9.45, **−9.0%**), set essentially at the full-week midpoint of the converged routes.
*Method change, stated plainly:* the last three rounds used a *partial pass-through* of the residence signal (43%, then 55%) precisely because the two routes disagreed violently and I did not know which to believe. **That hedge is retired this round**: when two genuinely independent routes converge to within 24%, the midpoint is the right estimator and partial pass-through is no longer justified. Note the hedge is also what limited last round's damage — a full follow of the then-residence route (14.29 d) would have been badly wrong (§6.5).
*Why not go lower, to the residence route's 8.05 or the Mon–Fri 7.43:* (i) the deficit route — the direct realised measure — sits at 9.0–9.2 and is the stronger of the two for a *confirmation* delay; (ii) the stock channel has now swung ±40% in consecutive weeks in opposite directions, so one week's trough deserves no more credence than last week's peak; (iii) the 11-02 row and the dark suspect channels mean I cannot verify the discard interpretation directly.
*Why not hold at 9.45:* the stock fell 39.5% while confirmations *rose* 5.7%, clearance improved 74.8%, the upstream mirror executed a full nine-day catch-up, and the anchor lag halved — four independent indicators of a pipeline running faster, not slower.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time by 8.60/9.45, i.e. F_new(d) = F_old(d × 9.45/8.60) = F_old(1.098837 d). The asymptote is **held at 0.966** (see below), so no multiplicative correction is applied.
Worked example, d = 4: 4 × 1.098837 = 4.395348 ⇒ F_old = .186 + 0.395348 × (.241 − .186) = .186 + 0.021744 = **.207744 ⇒ .208**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .057 | .100 | .150 | .208 | .270 | .335 |

continuing .401 .464 .524 .579 .629 .673 .712 (d = 7…13); .747 .777 .803 .826 .845 .860 .874 (14…20); .886 .896 .905 .913 .919 .924 .929 (21…27); .933 .937 .940 .942 .944 .946 .948 (28…34); asymptote **0.966**.
Median check: F(8) = .464, F(9) = .524 ⇒ 8 + (0.500 − 0.464)/0.060 = 8 + 0.600 = **8.60 d** ✓ (exact). E[d] ≈ 11.72 × (8.60/9.45) = 11.72 × 0.910053 = **10.67 d**; E/m = 1.240, preserved by the pure time rescale. *(Tabulating beyond d = 34 required extending F_old past its last entry (.942 at 34) toward the asymptote: .944, .946, .947, .949 at d = 35…38. This affects only cases ages 31–34, i.e. the `+4` row.)*
*Asymptote held at 0.966, not raised, because* although the positive accrual evidence is the strongest yet (nine days gained in seven, anchor lag 4 d → 2 d, values re-covered unchanged, no supersession in 57 days, a fully observed week), the structural negatives are unchanged: the **11-02 row still has not healed at 29 days**, 10-07/10-08 are permanently blank (55/54 days), the suspect channels are dark (suspected cases and under-investigation frozen at 08-04 = **119 days**; suspected deaths at 07-11 = **143 days**), and 114 dumpless days of material are ageing somewhere. The accrual gain is expressed instead through the **residual ratio** (0.92 → 0.90, §4), which is the parameter it actually bears on. *Note also* that the drained suspect stock does **not** argue for a changed asymptote: the denominator here is conditional on eventual confirmation, so suspects that are discarded are irrelevant to it — which is the same argument that applied when the stock was rising.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653): R_d = 33.04 ⇒ m_d = 0.3653 × 33 = 12.0549, + 0.3653 × 0.04 = 0.014612 ⇒ **12.070 d**. *(Mon–Fri variant: R_d = 30.28 ⇒ 0.3653 × 30 = 10.959 + 0.3653 × 0.28 = 0.102284 ⇒ 11.061 d.)*
- *Deficit route, weekend-free*: at the prior curve (m_d = 12.05, E_d = 14.51, E_d/m_d = 1.2042) and r_d = 1.00, expected 11-23…11-27 deaths = 182 against **193** observed ⇒ **surplus 11** at I_d ≈ 193/5 = 38.6/day ⇒ ΔE_d ≈ −11/38.6 = **−0.28497 d** ⇒ E_d ≈ 14.225 ⇒ m_d = 14.225/1.2042 = **11.814 d**. *(At r_d = 1.05: expected 191.1, surplus 1.9, ΔE_d = −0.04922, E_d = 14.461, m_d = 12.009 d.)*

**The four death routes span 11.06–12.07 — a 9% divergence, extraordinarily tight** (last round 82–96%). Midpoint of the full-week pair (12.070 + 11.814)/2 = 11.942; of all four ≈ 11.74.

**Adopted median m_d = 11.75 days** (prior 12.05, **−2.5%**) — essentially the four-route midpoint.
*How the −2.5% was set.* Two forces act in opposite directions and nearly cancel. (i) The **shared confirmation queue** shortened by 9.0% on the case side, which must propagate: at last round's 0.65 pass-through that alone would give 12.05 × (1 − 0.65 × 0.090) = 12.05 × 0.9415 = 11.35. (ii) The **deaths-specific pulse is decaying**: the incremental-CFR ratio fell 1.105 → 1.073 → 1.059 on a near-flat crude CFR, meaning deaths are no longer booking relatively faster than cases, which pushes the death delay *up* relative to the case delay. The net is a small reduction, and 11.75 is where the deaths' own routes independently land — so I take the routes rather than the derived propagation.
*Why not follow R_d alone:* R_d **borrows the case-side suspect stock in its numerator** — the quantity §3.2 shows just collapsed for detection-net reasons unrelated to death-attribution timing. Its drop is therefore contaminated in the same way its rise was last round, which is exactly why I do not chase it in either direction.
*Judgement call, stated plainly:* I use r_d = 1.00 in the deficit route (the prior round's assumption, for comparability) rather than the booked 1.046, because true death occurrence should track case occurrence; reading the booked rise as a delay signal rather than an incidence signal is exactly what the deficit route is for. At r_d = 1.05 the route gives 12.01, inside the same cluster, so the choice does not drive the result.

⇒ **case–death curve gap 11.75 − 8.60 = 3.15 d** (prior runs 3.95, 2.80, 3.20, 3.60, 2.85, 2.60). **The gap widens for the first time in four rounds**, which is the direct consequence of the *falling* incremental-CFR ratio and is internally consistent with it: when deaths stop booking relatively faster than cases, the structural attribution lag reasserts itself.

**Curve.** F_d(d) = prior F_d rescaled in time by 11.75/12.05, i.e. F_d_new(d) = F_d_old(d × 12.05/11.75) = F_d_old(1.025532 d); asymptote **held at 0.940** (same reasoning as cases, plus: the suspected-deaths channel has been dark 143 days and 2863 confirmed cases still carry no recorded outcome):
.021 .045 .074 .107 .144 .186 .232 (d = 0…6); .280 .330 .378 .424 .470 .515 .558 (7…13); .596 .630 .662 .692 .719 .744 .765 (14…20); .785 .801 .815 .828 .838 .848 .857 (21…27); .866 .873 .880 .884 .888 .893 .897 (28…34).
Median check: F_d(11) = .470, F_d(12) = .515 ⇒ 11 + (0.500 − 0.470)/0.045 = 11 + 0.667 = **11.67 d** (0.08 d below the 11.75 target — the cost of tabulating to 3 dp, same order as prior runs' 0.10/0.09/0.07). E_d ≈ 14.51 × (11.75/12.05) = 14.51 × 0.975104 = **14.15 d**. *(F_d_old was extended past its last entry (.894 at 34) with .898, .902, .905 at d = 35…37 for the same reason as the cases curve.)*

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights (Σw = **7.059773**). **No publication branch and no branch blend this round** — the week is fully observed, so horizon 0 is a single exact computation.

### Cases

**Horizon 0** (ages 6,5,4,3,2,1,0):
.335×1.000000 = 0.335000; .270×1.002833 = 0.270765; .208×1.005674 = 0.209180; .150×1.008523 = 0.151278; .100×1.011380 = 0.101138; .057×1.014245 = 0.057812; .022×1.017118 = 0.022377.
Running sum: 0.605765, 0.814945, 0.966223, 1.067361, 1.125173, **1.147550**. /7.059773 = 0.162548 ⇒ **h0 = 0.837452**.

**+1** (ages 13…7): 0.712000 + 0.674907 + 0.632569 + 0.583935 + 0.529963 + 0.470610 + 0.407864 = **4.011848**; /7.059773 = 0.568269 ⇒ still **0.431731**.
**+2** (ages 20…14): 0.874000 + 0.862437 + 0.849795 + 0.833040 + 0.812138 + 0.788068 + 0.759787 = **5.779265**; /7.059773 = 0.818619 ⇒ still **0.181381**.
**+3** (ages 27…21): 0.929000 + 0.926618 + 0.924214 + 0.920781 + 0.915304 + 0.908764 + 0.901167 = **6.425848**; /7.059773 = 0.910206 ⇒ still **0.089794**.
**+4** (ages 34…28): 0.948000 + 0.948680 + 0.949356 + 0.950029 + 0.950697 + 0.950348 + 0.948971 = **6.646081**; /7.059773 = 0.941543 ⇒ still **0.058457**.
Increments: +1 = 0.837452 − 0.431731 = 0.405721; +2 = 0.250350; +3 = 0.091587; +4 = 0.031337. Σ = 0.778995; + residual 0.058457 = 0.837452 ✓.

**Two adopted adjustments.**
1. **Residual 0.053** (curve implies 0.058457; prior adopted ratio 0.92). I **tighten the ratio to 0.90** ⇒ 0.058457 × 0.90 = 0.052611 ⇒ **0.053**. *Below the curve:* the series demonstrably self-heals for values and never revises down — prior values re-covered by the upstream catch-up are unchanged, `outdated_INSP_reports.csv` shows 5 supersessions and **none in 57 days**. *Tightened from 0.92:* this is the strongest accrual round in the chain — a **nine-day advance in seven days**, the anchor lag halved from 4 days to 2, and a fully observed cohort week for the first time; the residual ratio is the parameter that accrual speed properly bears on (the asymptote is held, §3.4). *Not tightened further:* the **11-02 row still has not healed at 29 days**, 10-07/10-08 are permanent, and 114 dumpless days of material are ageing.
   Rescale Σlate to 0.837 − 0.053 = 0.784: factor 0.784/0.778995 = 1.006425 ⇒ +1 = 0.408328, +2 = 0.251958, +3 = 0.092175, +4 = 0.031538 (Σ = 0.783999 ✓).
2. **Shave +1 by 3.5%** (0.014291), loading +0.00780 / +0.00400 / +0.00249 onto +2/+3/+4. *For the shave:* the curve-based +1 has over-predicted in every prior run. *Enlarged from last round's 2.5%:* both of last round's restraining arguments are gone — (i) last round **two unobserved days** mechanically owed material to week +1; this round **zero days are unobserved**, so nothing is owed to +1 by publication lag alone; (ii) last round's live mini-dump (11-17, factor 1.652) is not repeated (this week's maximum factor is 1.269). *Not larger than 3.5%:* the pipeline is demonstrably running fast (clearance +74.8%, confirmations +5.7%), which supports genuine near-term catch-up.
   ⇒ +1 = 0.394037, +2 = 0.259758, +3 = 0.096175, +4 = 0.034028 (Σ = 0.783998). Rounding to 3 dp with the identity closed:

| cases | +1 (12-06) | +2 (12-13) | +3 (12-20) | +4 (12-27) |
|---|---|---|---|---|
| `late_report_fraction` | **0.394** | **0.260** | **0.096** | **0.034** |
| `still_unreported_fraction` | **0.443** | **0.183** | **0.087** | **0.053** |

Coherence: 0.394 + 0.260 + 0.096 + 0.034 = 0.784; + 0.053 = **0.837** ✓; cumulative 0.837 − 0.394 = 0.443 → 0.183 → 0.087 → 0.053 ✓ (non-increasing ✓).

### Deaths

**Horizon 0**: .232×1.000000 = 0.232000; .186×1.002833 = 0.186527; .144×1.005674 = 0.144817; .107×1.008523 = 0.107912; .074×1.011380 = 0.074842; .045×1.014245 = 0.045641; .021×1.017118 = 0.021359. Sum = **0.813098**; /7.059773 = 0.115174 ⇒ **h0 = 0.884826**.

**+1** (ages 13…7): 0.558000 + 0.516459 + 0.472667 + 0.427614 + 0.382302 + 0.334701 + 0.284793 = **2.976536**; /7.059773 = 0.421619 ⇒ still **0.578381**.
**+2** (ages 20…14): 0.765000 + 0.746108 + 0.723080 + 0.697898 + 0.669533 + 0.638974 + 0.606202 = **4.846795**; /7.059773 = 0.686537 ⇒ still **0.313463**.
**+3** (ages 27…21): 0.857000 + 0.850403 + 0.842755 + 0.835057 + 0.824275 + 0.812410 + 0.798438 = **5.820338**; /7.059773 = 0.824437 ⇒ still **0.175563**.
**+4** (ages 34…28): 0.897000 + 0.895530 + 0.893038 + 0.891534 + 0.890014 + 0.885436 + 0.880824 = **6.233376**; /7.059773 = 0.883085 ⇒ still **0.116915**.
Increments: +1 = 0.306445, +2 = 0.264918, +3 = 0.137900, +4 = 0.058648; Σ = 0.767911; + 0.116915 = 0.884826 ✓.

**Residual 0.101.** The curve implies 0.116915 (exactly 2.000× the cases curve residual 0.058457). Applying the same 0.90 ratio as cases would give 0.105 (a multiple of 1.98× the adopted cases residual); last round's adopted convention was **1.80×**. I adopt **1.90×** ⇒ 1.90 × 0.053 = 0.1007 ⇒ **0.101**, between the two.
*Why raise the multiple from 1.80×:* the deaths-specific acceleration that previously justified pulling the deaths residual *below* its curve value has now decayed for two consecutive weeks (CFR ratio 1.105 → 1.073 → 1.059), so there is less reason to assume the deep unobserved death queue will be worked off quickly. *Why not take the full 1.98×:* the overall pipeline is demonstrably accelerating, deaths bookings rose 4.6%, and the pending-outcome share continues to fall (23.32% → 23.15%). It stays well above the cases residual because the unobserved death queue is still deeper: suspected deaths dark **143 days** and **2863** confirmed cases carrying no recorded outcome at 11-29.
Rescale Σlate to 0.885 − 0.101 = 0.784 (factor 0.784/0.767911 = 1.020952): +1 = 0.312866, +2 = 0.270469, +3 = 0.140789, +4 = 0.059877. Shave +1 by the **same relative 3.5%** (0.010950), loading +0.00600/+0.00300/+0.00195 ⇒ +1 = 0.301916, +2 = 0.276469, +3 = 0.143789, +4 = 0.061827 (Σ = 0.784001). Rounding with the identity closed:

| deaths | +1 (12-06) | +2 (12-13) | +3 (12-20) | +4 (12-27) |
|---|---|---|---|---|
| `late_report_fraction` | **0.302** | **0.276** | **0.144** | **0.062** |
| `still_unreported_fraction` | **0.583** | **0.307** | **0.163** | **0.101** |

Coherence: 0.302 + 0.276 + 0.144 + 0.062 = 0.784; + 0.101 = **0.885** ✓; cumulative 0.885 − 0.302 = 0.583 → 0.307 → 0.163 → 0.101 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Publication branch: absent this round.** The week is fully observed, so the third driver of previous rounds contributes nothing. This is a genuine reduction in horizon-0 uncertainty and is one reason every width below is narrower.
- **Third driver: an unmodelled batch release.** 114 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.075 at p95, +0.048 p90, +0.030 p85, +0.018 p80, +0.010 p75, +0.005 p70, +0.002 p65, +0.001 p60, 0 below — slightly larger than last run's, since the gap grew 107 → 114 days) and smaller ones to cases `late_+3` (+0.014 p95, +0.008 p90, +0.004 p85, +0.002 p80, +0.001 p75) and deaths `late_+3` (+0.022 p95, +0.013 p90, +0.007 p85, +0.003 p80).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases and deaths `late_+1` (both *decreasing* in m), cases `late_+2` (very slightly non-monotone at the top), deaths `late_+2` (peaks at the median) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. Where the sorted median then differs from the median-path value I shift the whole sorted set so the reported median matches the median scenario and the §4 identity is preserved for the medians: **deaths `late_+2` shifted +0.007555** (sorted median 0.268445 → 0.276000). Cases `late_+1`/`+2`/`+3`/`+4` and deaths `late_+1`/`+3`/`+4` sort to medians of exactly 0.394000 / 0.260000 / 0.096000 / 0.034000 / 0.302000 / 0.144000 / 0.062000, so no shift was needed.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ~±0.028 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 8.60, spread **0.74×–1.42×** — *markedly narrower* than last run's 0.66×–1.62×, because the four routes converged to a 24% span (against 76–91%) and because the publication branch has vanished: p05 6.36, p10 6.85, p15 7.17, p20 7.43, p25 7.66, p30 7.86, p35 8.05, p40 8.23, p45 8.41, **p50 8.60**, p55 8.80, p60 9.02, p65 9.26, p70 9.53, p75 9.85, p80 10.22, p85 10.68, p90 11.30, p95 12.21 days. *(The Mon–Fri residence route 7.43 sits at p20; the full residence route 8.05 at p35; the deficit route at r = 1.00, 9.04, at ≈ p60; at r = 1.05, 9.22, at ≈ p64. All four inside p20–p64 — the tight cluster that justifies the narrowing.)*
**For m_d (deaths)**, median 11.75, spread **0.72×–1.46×** (p05 8.46 … p95 17.16) — narrower than last round's 0.64×–1.68×, but kept relatively wider than cases because attribution timing still cannot be separated from a genuine mortality change: p05 8.46, p10 9.13, p15 9.58, p20 9.94, p25 10.26, p30 10.55, p35 10.82, p40 11.08, p45 11.41, **p50 11.75**, p55 12.05, p60 12.37, p65 12.73, p70 13.14, p75 13.60, p80 14.15, p85 14.85, p90 15.80, p95 17.16 days. *(Routes: 11.06 at ≈ p39, 11.81 at ≈ p51, 12.01 at ≈ p59, 12.07 at ≈ p60 — all within ±10 percentile points of the median.)*

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at four anchor scales per metric in an earlier run; because the family is the *same* one-parameter time-stretch family (this round's curves are further stretches of the same base), I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the family's interpolated value at the same m). Δ absorbs what changed — new weights, no branch blend — none of which is strongly m-dependent, so a constant shift is the right first-order correction. **This round both ladders lie entirely inside the existing anchor range, so no slope extrapolation was needed** (unlike last round, which required two extended segments) — the approximation error is correspondingly smaller.

*Cases.* Family anchors: m = 4.90 (0.717305, 0.186922, 0.072678, 0.047355, 0.040678), 6.70 (0.798406, 0.313322, 0.115478, 0.064556, 0.049278), 8.00 (0.834406, 0.398722, 0.161078, 0.087756, 0.060978), 9.80 (0.867706, 0.499522, 0.234279, 0.120556, 0.082978), 11.80 (0.893706, 0.591522, 0.320279, 0.156556, 0.110978), with [11.80,15.30] slopes (0.009000, 0.037000, 0.041500, 0.021500, 0.016500). Segment slopes per day: [4.90,6.70] (0.045056, 0.070222, 0.023778, 0.009556, 0.004778); [6.70,8.00] (0.027692, 0.065692, 0.035077, 0.017846, 0.009000); [8.00,9.80] (0.018500, 0.056000, 0.040667, 0.018222, 0.012222); [9.80,11.80] (0.013000, 0.046000, 0.043000, 0.018000, 0.014000).
Family value at m = 8.60 = 8.00-anchor + 0.60 × the [8.00,9.80] slopes = (0.845506, 0.432322, 0.185478, 0.098689, 0.068311). My exact values at 8.60 (§4): (0.837452, 0.431731, 0.181381, 0.089794, 0.058457) ⇒ **Δ = (−0.008054, −0.000591, −0.004097, −0.008895, −0.009854)**, all negative as expected.
*Deaths.* Family anchors: 6.45 (0.788000, 0.299403, 0.124006, 0.082604, 0.070101), 9.50 (0.863201, 0.480503, 0.225705, 0.129205, 0.093000), 11.80 (0.892101, 0.582602, 0.318204, 0.179306, 0.121601), 14.80 (0.914400, 0.676901, 0.430305, 0.261206, 0.169901), 17.80 (0.927900, 0.742901, 0.526305, 0.348206, 0.226901). Slopes: [6.45,9.50] (0.024656, 0.059377, 0.033344, 0.015279, 0.007508); [9.50,11.80] (0.012565, 0.044391, 0.040217, 0.021783, 0.012435); [11.80,14.80] (0.007433, 0.031433, 0.037367, 0.027300, 0.016100); [14.80,17.80] (0.004500, 0.022000, 0.032000, 0.029000, 0.019000).
Family at m_d = 11.75 = 9.50-anchor + 2.25 × the [9.50,11.80] slopes = (0.891472, 0.580383, 0.316193, 0.178217, 0.120979); my exact values (0.884826, 0.578381, 0.313463, 0.175563, 0.116915) ⇒ **Δ = (−0.006646, −0.002002, −0.002730, −0.002654, −0.004064)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved — they move the family's curve values onto my adopted §4 values): cases h0 **−0.000452**, still_+1 **+0.011269**, +2 **+0.001619**, +3 **−0.002794**, +4 **−0.005457**; deaths h0 **+0.000174**, still_+1 **+0.004619**, +2 **−0.006463**, +3 **−0.012563**, +4 **−0.015915**.
**Combined per-quantity offset applied to every family value** (Δ + §4): cases h0 −0.008506, S1 +0.010678, S2 −0.002478, S3 −0.011689, S4 −0.015311; deaths h0 −0.006472, S1 +0.002617, S2 −0.009193, S3 −0.015217, S4 −0.019979. *Verification at the median:* cases 0.845506 − 0.008506 = 0.837000 ✓, 0.432322 + 0.010678 = 0.443000 ✓, 0.185478 − 0.002478 = 0.183000 ✓, 0.098689 − 0.011689 = 0.087000 ✓, 0.068311 − 0.015311 = 0.053000 ✓; deaths 0.891472 − 0.006472 = 0.885000 ✓, 0.580383 + 0.002617 = 0.583000 ✓, 0.316193 − 0.009193 = 0.307000 ✓, 0.178217 − 0.015217 = 0.163000 ✓, 0.120979 − 0.019979 = 0.101000 ✓.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor f = |p − 50|/45): cases h0 ∓0.014; cases still_+3 ∓0.008; cases still_+4 ∓0.020; cases `late_+1` ±0.018 (shave-size uncertainty); cases `late_+2` ±0.014; cases `late_+4` ±0.009 (capped so p05 stays > 0); deaths h0 ∓0.017; deaths still_+3 ∓0.011; deaths still_+4 ∓0.024; deaths `late_+1` ±0.016; deaths `late_+2` ±0.011; deaths `late_+3` ±0.015; deaths `late_+4` ±0.010. **All are smaller than last run's**, for the three stated reasons: the independent routes converged to 24%/9% (against 76–96%), the cohort week is fully observed so the publication branch contributes nothing, and no slope extrapolation was needed. `still_+1` and `still_+2` get no extra widening: the m-ladder alone already spans 0.300–0.617 and 0.105–0.335 (cases) and 0.421–0.731 and 0.182–0.497 (deaths). Cases `late_+3` gets no symmetric widening (its asymmetric batch allowance carries the tail), matching last round's treatment.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.761–0.903** (width 0.142, against the prior's 0.183); still_+1 0.300–0.617; still_+4 0.012–0.122. Deaths: h0 **0.814–0.936** (width 0.122, against the prior's 0.160); still_+1 0.421–0.731; still_+4 0.041–0.219. **Both bands narrowed for the first time after three consecutive widening rounds.**

---

## 6. Scoring the prior (`2026-11-24`) and what I changed

The prior forecast the **w/e 11-22 cohort** from an anchor at 11-20. Its headline (0.857 of that cohort's eventual cases unreported at 11-22) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries. Week +1 of that cohort (w/e 11-29) is now itself fully observed.

1. **Its adopted whole-week totals: cases under, deaths over.** It adopted **441** cases and **244** deaths for w/e 11-22; realised **454** and **239** — errors **−2.9%** and **+2.1%** (previous rounds: +3.6%/+3.3% and +2.6%/+2.2%). **The cases error flipped sign for the first time**, so the structural weekend fix removed the persistent positive bias but slightly overcorrected on the case side.
2. **Its new two-day weekend extrapolation under-predicted cases and over-predicted the death Sunday.** It predicted Sat 11-21 ≈ +50 cases / Sun 11-22 ≈ +61; realised **+59 / +65** (errors −15.3% / −6.2%). Deaths: predicted Sat 35 / Sun 27; realised **+35 / +22** (Sat exact; Sun +22.7% over). Net: the Mon–Fri-based method was a clear improvement on the five-round-long Sunday-shade over-prediction, but it is still noisy. **Change:** moot this round — the cohort week is fully observed, so no extrapolation enters the forecast at all. The method is retained in the file only for the record.
3. **Its publication branch was right for the seventh time.** It put 0.94 on Branch A (both an 11-21 and an 11-22 report existing); both rows are in the series (11821/5810/3265/2208 and 11886/5832/3282/2124). **Change:** no branch is needed this round.
4. **Its isolation-stock sub-method recovered.** It estimated the w/e 11-22 mean at 1925.1; realised **1950.71** — 1.3% under, against 5.2% under the round before. The downgrade of the channel to a noisy level indicator, with every conclusion restated estimate-free on Mon–Fri windows, worked.
5. **Its case-pipeline reading was wrong in direction — the central lesson of this round.** It adopted m = 9.45 by passing 55% of a +45.8% R signal, explicitly naming two unresolvable readings of the stock surge. **Reading (a) — widened detection net, low-yield suspects later discarded — is the one the data now support.** R did not stay elevated: it fell **42.8%** to 17.21, *below* its w/e 11-15 value (20.96), because the stock dropped 963 in one day (2124 → 1161) while confirmations *accelerated* (Mon–Fri 330 → 368). The partial pass-through limited the damage substantially: a full follow of the then-residence route (14.29 d) would have been far worse than the 9.45 adopted. **Change:** m 9.45 → **8.60**, and the partial-pass-through heuristic is **retired** in favour of the route midpoint, because the routes have converged to a 24% span.
6. **Its m_d decision over-predicted the death signal.** It adopted 12.05 via 0.65 of the cases proportional move and predicted the incremental-CFR ratio at ~1.123–1.127 for w/e 11-22; realised **1.073** — about 5 points high — and the ratio fell again to **1.059** at w/e 11-29. The death-attribution pulse is decaying faster than projected. **Change:** m_d 12.05 → **11.75**, taken from the deaths' own four now-tightly-clustered routes rather than from propagation; and the **case–death gap widens for the first time in four rounds, 2.60 → 3.15 d**, which is the correct response to a CFR ratio falling toward 1.
7. **Its r = 1.05 was essentially right.** The clean fully observed booked ratio came in at **1.0573** (0.7% off); Mon–Fri 1.1152, trailing-7 0.9791. **Change:** r 1.05 → **1.02**, nudged *below* the clean booked ratio because a shortening delay curve inflates bookings — the mirror image of last round's upward nudge.
8. **Its "11-02 will never heal" reclassification held.** The row is still absent at 29 days. **Change: none** — it continues to cap the asymptotes.
9. **Its forward-only-accrual reading held for a third round and strengthened.** Upstream advanced nine days in seven, re-covering 11-20 unchanged (11762/5775/3240/2036); `outdated_INSP_reports.csv` has logged no supersession in 57 days; the anchor-to-forecast lag halved from 4 days to 2. **Change:** this now earns a **residual-ratio tightening (0.92 → 0.90)** rather than an asymptote raise — accrual speed bears on how much of the residual arrives by +4, not on the never-reported ceiling, which the 11-02 row still pins.
10. **Its third consecutive interval widening is reversed.** The routes converged (24%/9% against 76–96%), the week is fully observed, and no slope extrapolation was needed. **Change:** cases h0 width 0.183 → **0.142**, deaths 0.160 → **0.122**, with smaller per-row shape allowances throughout.
11. **Its implied-count trickle arithmetic held up.** It put the cases backfill trickle at 53.4/day; recomputed on realised data (booked 454, true ≈ 470, its h0 0.857 ⇒ on-time 67) it was **55.3/day**, a 3.4% under-statement traceable to point 1.
12. **No reconciliation batch landed, and the dump signal cooled.** The largest within-week daily case factor fell 1.652 → **1.269**. The dumpless gap is now **114 days**. **Change:** the batch right-tail allowances are slightly enlarged, and the +1 shave is enlarged 2.5% → 3.5% precisely because the live-mini-dump argument that capped it last round no longer applies.

**Changes made as a result.** (i) Weekend extrapolation and publication branch **dropped entirely** — the week is fully observed; (ii) m 9.45 → **8.60**, with the pass-through heuristic retired in favour of the converged-route midpoint; (iii) m_d 12.05 → **11.75** from the deaths' own routes, gap 2.60 → **3.15 d** (first widening in four rounds); (iv) r 1.05 → **1.02**, nudged below the booked ratio because the delay is now shortening; (v) both asymptotes **held** (cases 0.966, deaths 0.940) — the 11-02 row still pins them; (vi) residual ratio tightened **0.92 → 0.90** (cases residual 0.053) and the deaths multiple raised **1.80× → 1.90×** (0.101), because the death pulse is decaying; (vii) the +1 shave enlarged **2.5% → 3.5%**; (viii) **all** intervals narrowed, reversing three rounds of widening; (ix) batch allowances slightly enlarged (107 → 114 dumpless days); (x) the stock channel's reading from last round is explicitly re-interpreted as a detection-net artefact, which is what the retired pass-through heuristic was hedging against.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 480/0.966 = **496.9**. *Propagated route:* w/e 11-22 booked 454 at asymptote 0.966 ⇒ true ≈ 469.98; × r = 1.02 ⇒ **479.4**. The two disagree by 3.5% (last round 5.0%). Adopt the midpoint **≈ 488 true cases** in 11-23…11-29 (roughly 425–560).
*Deaths, direct:* 250/0.940 = **266.0**; *propagated:* 239/0.940 = 254.26 × 1.02 = **259.3**. Agree to 2.6%. Adopt **≈ 263** (roughly 225–310).
**Implied arrivals (medians × cohort).** Cases — not yet reported at 11-29 ≈ 0.837 × 488 = **408**; arriving in week +1 ≈ 192, +2 ≈ 127, +3 ≈ 47, +4 ≈ 17; still outstanding after four weeks ≈ **26**. Deaths — ≈ 0.885 × 263 = **233** outstanding at 11-29; +1 ≈ 79, +2 ≈ 73, +3 ≈ 38, +4 ≈ 16; ≈ **27** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.837) × 488 = **80** cases, so of the **480** booked during 11-23…11-29, ≈ **400 (83%) were late reports for earlier cohorts** = **57.1/day**. The same statistic for w/e 11-22 recomputed on realised data (booked 454, true ≈ 470, prior h0 0.857 ⇒ on-time 67) is 387/7 = **55.3/day**. The case backfill stream is **up 3.3%** — a pipeline clearing faster while its input queue drains, which is the arithmetic form of §3.2 and the reverse of last round's tension.
For deaths: on-time = (1 − 0.885) × 263 = **30**, so of 250 booked, ≈ **220 (88%)** were late reports for earlier cohorts = **31.4/day**, against (booked 239, true ≈ 254.3, prior h0 0.891 ⇒ on-time 28) 211/7 = **30.1/day** for w/e 11-22 — **+4.3%**. Both streams continue to grow at a similar modest rate.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so R_d is contaminated by the same detection-net dynamics that drove the stock's rise and fall (§3.5).
(ii) **Attribution timing cannot be separated from true mortality.** The incremental-CFR ratio's decay (1.105 → 1.073 → 1.059) on a near-flat crude CFR reads as a fading attribution catch-up, but a genuine change in mortality would look identical in these aggregates. A date-of-death field would settle it; there is none, so the deaths intervals stay the wider of the two in relative terms.
(iii) **Testing / detection scale-up still cannot be measured directly, but it is now better constrained.** No test-count, lab-capacity or turnaround series exists in the repo. Last round I could not separate "longer queue because the net widened to low-yield suspects" from "longer queue because confirmation capacity is saturated". **The mass-discard pattern of 11-23 (stock −963 in a day with no matching confirmation surge) strongly favours the first**, which is why the m ladder narrowed from 6.25–15.30 d to 6.36–12.21 d. It remains an *inference* from aggregates, not a measurement, and the channel has now swung ±40% in consecutive weeks, so it is still the largest single source of uncertainty in this file.
(iv) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 114-dumpless-day count.
(v) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**119 days**), `national_cumulative_suspected_deaths` at 07-11 (**143 days**). The suspects-in-isolation stock is the only window onto pending confirmations, and this round it fell 39.5% having risen 81.8% over the two weeks before.
(vi) **No epi-week completeness flag exists** in the repo, so the "flagged incomplete epi week" signal named in the brief cannot be used; right-truncation is assessed only from observed-day coverage, which this round is complete (7/7, a first).
(vii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are an earlier run's exactly-computed family table shifted by a constant Δ, rather than nineteen fresh full-table evaluations. Δ is pinned to my own exact median computation, so the median row is exact; this round **no slope extrapolation was required** (both ladders lie inside the anchor range), so the far-tail approximation error is smaller than last round's (≲0.004), far inside the quoted intervals.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.394+0.260+0.096+0.034 = 0.784, +0.053 = 0.837 = h0; deaths 0.302+0.276+0.144+0.062 = 0.784, +0.101 = 0.885 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.761/0.300/0.105/0.042/0.012, p25 0.809/0.387/0.147/0.066/0.031, p50 0.837/0.443/0.183/0.087/0.053, p75 0.868/0.513/0.234/0.114/0.079, p95 0.903/0.617/0.335/0.162/0.122; deaths p05 0.814/0.421/0.182/0.087/0.041, p25 0.857/0.517/0.247/0.124/0.069, p50 0.885/0.583/0.307/0.163/0.101, p75 0.908/0.642/0.376/0.219/0.144, p95 0.936/0.731/0.497/0.325/0.219); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §5 ladder and the §5 offsets; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata, or `outdated_INSP_reports.csv`.
