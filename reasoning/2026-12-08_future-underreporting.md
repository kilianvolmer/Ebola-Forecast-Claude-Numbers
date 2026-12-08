# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-12-08 · **information cutoff** 2026-12-08T18:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-12-08.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series, now running through **2026-12-05**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — re-read fresh this run. The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) now reaches **2026-12-05** for all four live channels (cases **12758**, deaths **6332**, recovered **3596**, suspects in isolation **1019**), matching the series' 12-05 row exactly. `insp_fallback` is recorded for 2026-12-05 (SitRep N°205) with an **empty `values` dict** and `grid_indicators_found` covering the four live indicators — i.e. **the final row is mirror-sourced, not fallback-only**, for the fourth consecutive round. Suspected-case / suspected-death / under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04). **No new `github_parser_conflicts` entry after 2026-11-06.**
3. `data/processed/outdated_INSP_reports.csv` — still 5 rows, newest `moved_at` **2026-10-05**. **No report superseded in 64 days.** No downward-revision event anywhere in the current window; all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-12-01.csv` and `reasoning/2026-12-01_future-underreporting.md` — my previous round for this task, scored in §6. No `prior_forecasts/` mount this run, per the contract; the in-repo history is used instead.
5. Calibration constants inherited through the run chain (2026-09-15 → 2026-12-01 future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), calibrated on the 2026-08-25 run. Curve families and family anchor tables are inherited from the same chain (§5).

**Data-quality notes re-derived this run.**
- **Upstream advanced six days (11-29 → 12-05) in seven days of wall clock** — par, not the nine-in-seven over-catch-up of last round. The anchor-to-forecast lag is **3 days** (12-05 vs 12-08), against 2 days last round and 4 the round before. Accrual remains healthy but is no longer accelerating.
- **Every prior value the mirror re-covers is unchanged**: 11-29 still reads 12366 / 6082 / 3421 / 1194 — identical to last round's anchor. **Forward-only, non-lossy accrual confirmed for a fourth consecutive round.**
- **The 2026-11-02 hole did NOT heal — 36 days on.** The series still jumps 11-01 → 11-03 with no row at all for 11-02. Row-level loss remains definitively demonstrated; this still caps how far the asymptotes can be moved.
- **2026-10-07 / 2026-10-08 still carry no cases/deaths cells after 62 / 61 days** — permanent. The 2026-10-25 `national_suspected_cases_in_isolation` cell is still blank (44 days).
- **`national_suspected_cases_in_isolation` has STABILISED at the post-collapse level.** 11-30 1197, 12-01 1244, 12-02 1194, 12-03 1117, 12-04 1074, 12-05 1019. Matched Mon–Fri means: 1168.8 (w/e 11-29) → **1165.2** (current) — a change of **−0.3%**. Last round's 45%-in-a-day collapse was a genuine level shift, not a transient; it has neither rebounded nor continued.
- **The decisive new signal this round is a case/death divergence**: case bookings decelerated sharply while death bookings accelerated sharply (§3.1, §3.2). This reverses last round's reading that the death-attribution pulse was decaying.
- Metadata/series disagreements, noted as required: the previously-recorded conflicts stand (11-06 `github_value` 10878 vs `parser_value` 10879 cases and 2919 vs 2935 recovered; 10-30 5058 vs 5372 deaths — all `github_retained`). The series carries the GitHub values in every case. **I use the series throughout.** No new conflict was logged for any date after 11-06.

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator, and no epi-week completeness flag exists anywhere in `data/processed/`. See §7 for what that forecloses. Only population-level surveillance aggregates were used; no operational, clinical or laboratory-method material was read or relied on.

---

## 2. Frame

- **anchor_date = 2026-12-05** — latest date on or before the cutoff with a reported cumulative confirmed figure (verified: it is the last row of `DRC_numerical_data_daily.csv`). **anchors: cases 12758, deaths 6332** (also recovered 3596, suspects in isolation 1019). Mirror-confirmed (§1.2).
- **current_week_ending = 2026-12-06** (latest Sunday ≤ forecast_date 2026-12-08, a Tuesday). **The cohort week extends ONE day past the anchor**: 2026-12-06 (Sunday) is unobserved. Right-truncation of the cohort week is therefore **6 of 7 days observed**, handled explicitly by a publication branch in §4 (last round was the only 7/7 round in the chain; this is back to a one-day gap, the smallest non-zero one).
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-11-30 … 2026-12-06** that will eventually be reported as confirmed. Index cohort days i = 0 (11-30, oldest) … 6 (12-06, newest).
- Horizons: 0 = reported by 12-06; **+1 = 2026-12-13, +2 = 2026-12-20, +3 = 2026-12-27, +4 = 2027-01-03** — the four Sundays after current_week_ending, equal to current_week_ending + 7k, consistent with the runtime contract.
- **Age geometry.** At 12-06 cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 6/7 days observed

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 10-25 | 10060 | 508 | 4887 | 285 |
| 11-01 | 10532 | 472 | 5126 | 239 |
| 11-08 | 10990 | 458 | 5354 | 228 |
| 11-15 | 11432 | 442 | 5593 | 239 |
| 11-22 | 11886 | 454 | 5832 | 239 |
| 11-29 | 12366 | 480 | 6082 | 250 |
| **12-06 (current, 6 of 7 days observed to 12-05)** | 12758 so far | **392 + Sun** | 6332 so far | **250 + Sun** |

**Daily increments inside the cohort week** (cases): 11-30 +60, 12-01 +58, 12-02 +66, 12-03 +67, 12-04 +51, 12-05 +90. Running: 60, 118, 184, 251, 302, **392** ✓ (= 12758 − 12366).
Deaths: 11-30 +40, 12-01 +40, 12-02 +47, 12-03 +49, 12-04 +31, 12-05 +43. Running: 40, 80, 127, 176, 207, **250** ✓ (= 6332 − 6082).

**Sunday extrapolation (one day).** Sunday increments as a ratio to the preceding Mon–Sat of the same week:

| week | Mon–Sat cases | Sun cases | ratio | Mon–Sat deaths | Sun deaths | ratio |
|---|---|---|---|---|---|---|
| w/e 11-01 | 10467 − 10060 = 407 | 65 | 0.1597 | 5103 − 4887 = 216 | 23 | 0.1065 |
| w/e 11-08 | 10920 − 10532 = 388 | 70 | 0.1804 | 5323 − 5126 = 197 | 31 | 0.1574 |
| w/e 11-15 | 11376 − 10990 = 386 | 56 | 0.1451 | 5568 − 5354 = 214 | 25 | 0.1168 |
| w/e 11-22 | 11821 − 11432 = 389 | 65 | 0.1671 | 5810 − 5593 = 217 | 22 | 0.1014 |
| w/e 11-29 | 12318 − 11886 = 432 | 48 | 0.1111 | 6056 − 5832 = 224 | 26 | 0.1161 |

Five-week mean ratio, cases: (0.1597 + 0.1804 + 0.1451 + 0.1671 + 0.1111)/5 = 0.7634/5 = **0.15268**. I shade it down to **0.143** because the most recent two Sundays (0.1671, 0.1111) average 0.139 and the series' Sunday shade has trended down. ⇒ Sun 12-06 ≈ 392 × 0.143 = 56.1 ⇒ **≈ 56 cases**; **estimated week total 392 + 56 = 448**.
Deaths mean ratio: (0.1065 + 0.1574 + 0.1168 + 0.1014 + 0.1161)/5 = 0.5982/5 = **0.11964** ⇒ Sun 12-06 ≈ 250 × 0.11964 = 29.9 ⇒ **≈ 30 deaths**; **estimated week total 250 + 30 = 280**.
*Judgement call:* 56/30 are estimates, not observations; 12.5% of the week's case total and 10.7% of the death total is extrapolated. Every conclusion below is therefore **also restated on matched Mon–Sat and Mon–Fri windows**, which need no estimate at all.

**Matched Mon–Sat windows (estimate-free, the primary structural channel this round):**

| 6-day window | cases | deaths |
|---|---|---|
| 11-16 … 11-21 | 11821 − 11432 = 389 | 5810 − 5593 = 217 |
| 11-23 … 11-28 | 12318 − 11886 = **432** | 6056 − 5832 = **224** |
| 11-30 … 12-05 | 12758 − 12366 = **392** | 6332 − 6082 = **250** |

Ratios: cases 432/389 = 1.1105, then **392/432 = 0.9074** (−9.3%); deaths 224/217 = 1.0323, then **250/224 = 1.1161** (+11.6%).

**Matched Mon–Fri windows (estimate-free):**

| 5-day window | cases | deaths |
|---|---|---|
| 11-16 … 11-20 | 11762 − 11432 = 330 | 5775 − 5593 = 182 |
| 11-23 … 11-27 | 12254 − 11886 = 368 | 6025 − 5832 = 193 |
| 11-30 … 12-04 | 12668 − 12366 = **302** | 6289 − 6082 = **207** |

Ratios: cases 368/330 = 1.1152, then **302/368 = 0.8207** (−17.9%); deaths 193/182 = 1.0604, then **207/193 = 1.0725** (+7.3%).

**This is the central fact of the round: on every estimate-free window, case bookings fell and death bookings rose.** Cases −9.3% (Mon–Sat) / −17.9% (Mon–Fri); deaths +11.6% / +7.3%. The two metrics must therefore move in opposite directions this week, and they do (§3.4, §3.5).

**Matched trailing-7-day windows, C(D) − C(D−7)**: C(12-05) − C(11-28) = 12758 − 12318 = **440** against C(11-28) − C(11-21) = 12318 − 11821 = **497** ⇒ ratio **0.8853**. Third independent channel confirming the case deceleration.

**Dumps.** Largest single-day case step in the cohort week is **+90 (12-05, Saturday)** against 392/6 = 65.333/day — factor **1.378**, up from last week's 1.269 and the largest since the 11-17 spike (1.652). Largest single-day death step **+49 (12-03)** against 250/6 = 41.667/day — factor **1.176**. Neither is a reconciliation batch, but the 12-05 case step is a live mini-surge on the final observed day, which matters for the +1 shave (§4). Days since the measured 08-09 reconciliation batch (+172 cases / +95 deaths) to the cutoff: 22 (Aug) + 30 (Sep) + 31 (Oct) + 30 (Nov) + 8 (Dec) = **121 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore keeps (and slightly enlarges) the right-tail allowances in the +2/+3 rows (§5).

### 3.2 Backlog depth — the suspect stock has stabilised at its post-collapse level

7-day / matched-window means of `national_suspected_cases_in_isolation`:

- **w/e 11-29** (fully observed, from last round): 1161 + 1092 + 1248 + 1183 + 1160 + 1222 + 1194 = 8260 ⇒ /7 = **1180.00**.
- **current week Mon–Sat (11-30…12-05)**: 1197 + 1244 + 1194 + 1117 + 1074 + 1019. Running: 2441, 3635, 4752, 5826, **6845** ⇒ /6 = **1140.83**. Matched prior-week Mon–Sat (11-23…11-28) = 7066 ⇒ /6 = **1177.67**. Change **−3.1%**.
- **Mon–Fri, estimate-free**: current 1197 + 1244 + 1194 + 1117 + 1074 = 5826 ⇒ /5 = **1165.2**; prior 5844/5 = **1168.8**. Change **−0.3%**.
- **Full-week estimate**: Sunday stock extrapolated at ≈1060 (the within-week trend 1244 → 1019 is falling; Sundays 11-29 1194, 11-22 2124) ⇒ (6845 + 1060)/7 = 7905/7 = **1129.3**.

**Sequence of weekly means 1014.86 → 1323.29 → 1950.71 → 1180.00 → ≈1129:** last round's 39.5% collapse has held. The channel is no longer the dominant signal; it is now a stable level.

**Clearance rate** (confirmations/day ÷ stock), Mon–Sat: (392/6 = 65.333)/1140.83 = **0.05727**, against (432/6 = 72.000)/1177.67 = 0.06114 ⇒ **−6.3%**.
**Implied case residence time** R = stock ÷ confirmations/day:
- Mon–Sat: 1140.83/65.333 = **17.462 d**, against 1177.67/72.000 = 16.356 ⇒ **+6.8%**.
- Mon–Fri: 1165.2/(302/5 = 60.4) = **19.291 d**, against 1168.8/73.6 = 15.880 ⇒ **+21.5%**.
- Full-week (estimated): 1129.3/(448/7 = 64.000) = **17.645 d**, against last round's 17.21 ⇒ **+2.5%**.
**R sequence across five weeks: 15.51 → 20.96 → 30.08 → 17.21 → ≈17.6.** Flat-to-slightly-up. *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day:
- Mon–Sat: 1140.83/41.667 = **27.38 d**, against 1177.67/37.333 = 31.54 ⇒ −13.2%.
- Mon–Fri: 1165.2/41.4 = **28.145 d**, against 1168.8/38.6 = 30.28 ⇒ −7.0%.
- Full-week: 1129.3/40.000 = **28.23 d**, against last round's 33.04 ⇒ **−14.6%**.

**Interpretation.** With the stock essentially flat (−0.3% Mon–Fri) and case confirmations down 9–18%, the case queue is being worked off *more slowly* than last week — a modest lengthening of the case confirmation delay. With the same flat stock and death bookings up 7–12%, the death side is being worked off *faster*. The two metrics genuinely diverge; no single pipeline-speed story explains both, and that is why m rises while m_d falls below.

**Corroborating outflow channels.** Recovered throughput: matched Mon–Sat 3596 − 3421 = **175** against 3406 − 3282 = **124** ⇒ **+41.1%** — a second outcome channel accelerating alongside deaths. Pending-outcome share (cases − deaths − recovered)/cases: 11-15 2730/11432 = 23.88% → 11-22 2772/11886 = 23.32% → 11-29 2863/12366 = 23.15% → **12-05 12758 − 6332 − 3596 = 2830 ⇒ 2830/12758 = 22.18%**. The share fell **0.97 points in one week**, against 0.17 the week before — outcome resolution has clearly accelerated.

**CFR checks — the direct case-vs-death delay signal, and it reversed.** Crude cumulative: 5832/11886 = 0.49066 (11-22) → 6082/12366 = 0.49183 (11-29) → **6332/12758 = 0.49632 (12-05)**. The step is +0.00449 this week against +0.00117 and +0.00142 before — a fourfold-larger move.
**Incremental CFR ÷ cumulative CFR, computed on matched Mon–Sat windows** (estimate-free):
- w/e 11-15 Mon–Sat: (214/386 = 0.55440)/(5568/11376 = 0.48945) = **1.1328**
- w/e 11-22 Mon–Sat: (217/389 = 0.55784)/(5810/11821 = 0.49150) = **1.1350**
- w/e 11-29 Mon–Sat: (224/432 = 0.51852)/(6056/12318 = 0.49163) = **1.0547**
- **current Mon–Sat: (250/392 = 0.63776)/(6332/12758 = 0.49632) = 1.2850**

**Sequence 1.133 → 1.135 → 1.055 → 1.285.** Last round I concluded "the death-attribution catch-up pulse is now clearly decaying toward 1". **It did not: it reversed, to the highest value in the recorded window.** Deaths are once again being booked materially faster than cases. This is the single most important input to §3.5 and the reason the case–death curve gap narrows sharply.

### 3.3 Growth factor for the cohort weights

Channels for the weekly incidence ratio r: booked full-week (one estimated day) 448/480 = **0.9333**; Mon–Sat matched **0.9074**; Mon–Fri matched **0.8207**; trailing-7 matched **0.8853**; deaths booked ≈ 280/250 = 1.12 (Mon–Sat 1.116, Mon–Fri 1.073); recovered throughput 1.411.

Four case channels all read **down**, between 0.82 and 0.93. But §3.4 concludes the case delay curve is *lengthening*, and bookings **under**-state incidence when the curve is lengthening — so the booked ratios should be nudged **up**. The death and recovered channels read sharply up, but both are contaminated by the attribution/outcome catch-up documented in §3.2 and so are weak evidence on *occurrence*. I resolve at **r = 0.98/week** (prior 1.02), 90% range 0.86–1.14 — a shade below flat, well above the raw booked ratios.

Daily growth g = 0.98^(1/7): ln 0.98 = −0.0202027, /7 = −0.00288610, exp = **0.99711806**. Weights w_i = g^i:
w0 1.000000, w1 0.997118, w2 0.994244, w3 0.991379, w4 0.988522, w5 0.985673, w6 0.982832.
**Σw = 6.939768** (running: 1.997118, 2.991362, 3.982741, 4.971263, 5.956936, 6.939768).
*Judgement call:* r remains the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it. Note it is also the quantity most exposed to the "is this a genuine epidemic turn or a reporting slowdown?" ambiguity, which this file cannot resolve (§7).

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677):
  - Mon–Sat R = 17.462 ⇒ m = 0.4677 × 17 = 7.9509, + 0.4677 × 0.462 = 0.216077 ⇒ **8.167 d**
  - Full-week R = 17.645 ⇒ 7.9509 + 0.4677 × 0.645 = 0.301667 ⇒ **8.253 d**
  - Mon–Fri R = 19.291 ⇒ 0.4677 × 19 = 8.8863 + 0.4677 × 0.291 = 0.136101 ⇒ **9.022 d**
- *Deficit route* (at last week's adopted curve: m = 8.60, E[d] = 10.67, E/m = 1.240):
  - **Mon–Sat, r = 1.02**: expected 432 × 1.02 = 440.6 against **392** observed ⇒ **deficit 48.6** at I ≈ 392/6 = 65.333/day ⇒ ΔE ≈ +48.6/65.333 = **+0.7439 d** ⇒ E ≈ 11.414 ⇒ m ≈ 11.414/1.240 = **9.205 d**. *(At r = 1.00: deficit 40, ΔE = +0.6123, E = 11.282, m = 9.098.)*
  - **Full-week, r = 1.02**: expected 480 × 1.02 = 489.6 against **448** ⇒ deficit 41.6 at I = 64.000/day ⇒ ΔE = +0.650 ⇒ E = 11.320 ⇒ m = **9.129 d**.
  - **Mon–Fri, r = 1.02**: expected 368 × 1.02 = 375.4 against **302** ⇒ deficit 73.4 at I = 60.4/day ⇒ ΔE = +1.2152 ⇒ E = 11.885 ⇒ m = **9.585 d**.

**The routes span 8.167–9.585 — a 17.4% divergence, the narrowest in the run history** (last round 24%, before that 76–91%). For the second consecutive round the two independent families sit close together, with residence **below** deficit. Midpoints: Mon–Sat pair (8.167 + 9.205)/2 = **8.686**; full-week pair (8.253 + 9.129)/2 = **8.691**; Mon–Fri pair (9.022 + 9.585)/2 = 9.304; mean of all six 8.980.

**Adopted median m = 8.85 days** (prior 8.60, **+2.9%**), set between the two estimate-free/full-week midpoints (8.686, 8.691) and the Mon–Fri midpoint (9.304), slightly above the first pair.
*Why up, not down:* case bookings fell on **three** independent matched windows (Mon–Sat −9.3%, Mon–Fri −17.9%, trailing-7 −11.5%) while the suspect stock was flat (−0.3% Mon–Fri). A queue of unchanged depth being drained more slowly is, mechanically, a longer wait.
*Why only +2.9% and not more:* (i) the deficit route reads *any* booking shortfall as delay, and part of this one may be a genuine incidence decline — the one ambiguity this file cannot resolve (§7); (ii) the Mon–Sat residence route actually lands **below** the adopted value (8.167), so the queue-depth channel does not demand a large move; (iii) 12-05 posted +90 cases (factor 1.378), i.e. the last observed day was already catching up.
*Why the pass-through heuristic stays retired (as of last round):* the routes have again converged (17%), so the midpoint is the right estimator for cases.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time by 8.85/8.60, i.e. F_new(d) = F_old(d × 8.60/8.85) = F_old(0.971751 d). The asymptote is **held at 0.966** (see below), so no multiplicative correction is applied.
Worked example, d = 4: 4 × 0.971751 = 3.887004 ⇒ F_old = .150 + 0.887004 × (.208 − .150) = .150 + 0.051446 = **.201446 ⇒ .201**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .056 | .098 | .146 | .201 | .261 | .324 |

continuing .388 .450 .509 .563 .613 .658 .698 (d = 7…13); .733 .764 .791 .815 .835 .852 .866 (14…20); .879 .890 .899 .908 .915 .920 .925 (21…27); .930 .934 .937 .940 .942 .944 .946 (28…34); asymptote **0.966**.
Median check: F(8) = .450, F(9) = .509 ⇒ 8 + (0.500 − 0.450)/0.059 = 8 + 0.847 = **8.85 d** ✓ (exact). E[d] ≈ 10.67 × (8.85/8.60) = 10.67 × 1.029070 = **10.98 d**; E/m = 1.2407, preserved by the pure time rescale. *(No extension past d = 34 was needed: the oldest age used is 34, and 34 × 0.971751 = 33.04, inside F_old's tabulated range.)*
*Asymptote held at 0.966* because the structural negatives are unchanged: the **11-02 row still has not healed at 36 days**, 10-07/10-08 are permanently blank (62/61 days), the suspect channels are dark (suspected cases and under-investigation frozen at 08-04 = **126 days**; suspected deaths at 07-11 = **150 days**), and 121 dumpless days of material are ageing somewhere. The positive accrual evidence (six days gained in seven, values re-covered unchanged, no supersession in 64 days) is expressed through the **residual ratio** instead (§4), which is the parameter it actually bears on.

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653):
  - Mon–Sat R_d = 27.38 ⇒ m_d = 0.3653 × 27 = 9.8631, + 0.3653 × 0.38 = 0.138814 ⇒ **10.002 d**
  - Mon–Fri R_d = 28.145 ⇒ 0.3653 × 28 = 10.2284, + 0.3653 × 0.145 = 0.052969 ⇒ **10.281 d**
  - Full-week R_d = 28.23 ⇒ 10.2284 + 0.3653 × 0.23 = 0.084019 ⇒ **10.312 d**
- *Deficit route* (at the prior curve: m_d = 11.75, E_d = 14.15, E_d/m_d = 1.2042), with **r_d = 1.00**:
  - **Mon–Sat**: expected 224 against **250** observed ⇒ **surplus 26** at I_d ≈ 250/6 = 41.667/day ⇒ ΔE_d ≈ −26/41.667 = **−0.624 d** ⇒ E_d ≈ 13.526 ⇒ m_d = 13.526/1.2042 = **11.232 d**
  - **Mon–Fri**: expected 193 against **207** ⇒ surplus 14 at I_d = 41.4/day ⇒ ΔE_d = −0.33816 ⇒ E_d = 13.812 ⇒ m_d = **11.470 d**
  - **Full-week**: expected 250 against **280** ⇒ surplus 30 at I_d = 40.0/day ⇒ ΔE_d = −0.750 ⇒ E_d = 13.400 ⇒ m_d = **11.128 d**

**The routes span 10.00–11.47 — a 14.7% divergence**, again tight (last round 9%). Midpoints: Mon–Sat pair (10.002 + 11.232)/2 = **10.617**; full-week pair (10.312 + 11.128)/2 = **10.720**; Mon–Fri pair (10.281 + 11.470)/2 = 10.876; mean of all six 10.738.

**Adopted median m_d = 11.05 days** (prior 11.75, **−6.0%**).
*How this was set — and the one place I deliberately do NOT take the route midpoint.* The routes cluster at ≈10.74. Taking them whole would give m_d ≈ 10.75 and a case–death gap of only 1.90 d, the narrowest ever recorded in this chain. I pass through **about 70%** of the route move (11.75 → 10.74 would be −1.01 d; I take −0.70 d) because the death signal this week is **a single-week pulse**, and I cannot distinguish a genuine *curve shift* (deaths of all recent cohorts now booked sooner) from a *one-off attribution batch* (a block of older deaths booked this week, which inflates current bookings without telling us anything about the current cohort's timing). The deficit route cannot tell these apart; a batch would make it over-react in exactly this way. The 121-dumpless-day count makes a partial batch quite plausible.
*Why I nonetheless move substantially:* three independent channels agree — the incremental-CFR ratio jumped 1.055 → **1.285** (§3.2), death bookings rose on every matched window (+11.6% Mon–Sat, +7.3% Mon–Fri), and the pending-outcome share fell four times faster than the week before (−0.97 points vs −0.17). That is not the signature of a pipeline that has merely re-ordered its queue.
*Caveat on R_d:* it **borrows the case-side suspect stock in its numerator**, so it falls mechanically whenever death bookings rise, independent of attribution timing. That is why the residence routes (10.00–10.31) are treated as the soft end of the range and not chased.
*Method note:* last round the partial-pass-through heuristic was retired for cases because the routes converged. I keep it retired for cases and **re-introduce it for deaths only**, on the explicit and narrow ground above (pulse-vs-batch), and say so rather than hiding it inside a chosen midpoint.

⇒ **case–death curve gap 11.05 − 8.85 = 2.20 d** (prior runs 3.95, 2.80, 3.20, 3.60, 2.85, 2.60, 3.15). **The gap narrows sharply, to the second-narrowest in the chain** — the direct consequence of the incremental-CFR ratio jumping to 1.285 while case bookings fell, and internally consistent with it.

**Curve.** F_d(d) = prior F_d rescaled in time by 11.05/11.75, i.e. F_d_new(d) = F_d_old(d × 11.75/11.05) = F_d_old(1.063348 d); asymptote **held at 0.940** (same reasoning as cases, plus: the suspected-deaths channel has been dark 150 days and 2830 confirmed cases still carry no recorded outcome):
.021 .047 .078 .114 .155 .201 .250 (d = 0…6); .302 .354 .404 .453 .501 .548 .589 (7…13); .626 .660 .692 .721 .747 .769 .789 (14…20); .806 .820 .833 .843 .853 .863 .871 (21…27); .878 .883 .888 .893 .897 .901 .904 (28…34).
Median check: F_d(10) = .453, F_d(11) = .501 ⇒ 10 + (0.500 − 0.453)/0.048 = 10 + 0.979 = **10.98 d** (0.07 d below the 11.05 target — the cost of tabulating to 3 dp, same order as prior rounds' 0.10/0.09/0.08). E_d ≈ 14.15 × (11.05/11.75) = 14.15 × 0.940426 = **13.31 d**; E_d/m_d = 1.2042, preserved. *(Because this is a time **compression**, F_d_old had to be extended past its last entry (.897 at 34) with .901, .904, .907 at d = 35…37, for ages 33–34 only, i.e. the `+4` row.)*

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights (Σw = **6.939768**).

**Publication branch for horizon 0.** 2026-12-06 is unobserved. Every Sunday in the series since 10-25 carries a report (10-25, 11-01, 11-08, 11-15, 11-22, 11-29 all present; the only recent missing row is 11-02, a Monday), so I put **p(Branch A: a 12-06 report exists) = 0.95**, p(Branch B) = 0.05. Branch A uses ages 6…0; Branch B shifts the effective ages down one (5,4,3,2,1,0,−1 with F(−1) ≡ 0). **Only horizon 0 is affected**: by 12-13 and later the cumulative series has absorbed 12-06 regardless.

### Cases

**Horizon 0, Branch A** (ages 6,5,4,3,2,1,0):
.324×1.000000 = 0.324000; .261×0.997118 = 0.260248; .201×0.994244 = 0.199843; .146×0.991379 = 0.144741; .098×0.988522 = 0.096875; .056×0.985673 = 0.055198; .022×0.982832 = 0.021622.
Running sum: 0.584248, 0.784091, 0.928832, 1.025707, 1.080905, **1.102527**. /6.939768 = 0.158871 ⇒ **h0_A = 0.841129**.
**Branch B** (ages 5,4,3,2,1,0,−1): 0.261000 + 0.200421 + 0.145160 + 0.097155 + 0.055357 + 0.021685 + 0 = **0.780778**; /6.939768 = 0.112508 ⇒ **h0_B = 0.887492**.
**Blend:** 0.95 × 0.841129 + 0.05 × 0.887492 = 0.799073 + 0.044375 = **h0 = 0.843448**.

**+1** (ages 13…7): 0.698000 + 0.656104 + 0.609472 + 0.558146 + 0.503158 + 0.443553 + 0.381339 = **3.849772**; /6.939768 = 0.554712 ⇒ still **0.445288**.
**+2** (ages 20…14): 0.866000 + 0.849545 + 0.830194 + 0.807974 + 0.781921 + 0.753054 + 0.720416 = **5.609104**; /6.939768 = 0.808255 ⇒ still **0.191745**.
**+3** (ages 27…21): 0.925000 + 0.917349 + 0.909733 + 0.900172 + 0.888681 + 0.877249 + 0.863909 = **6.282093**; /6.939768 = 0.905231 ⇒ still **0.094769**.
**+4** (ages 34…28): 0.946000 + 0.941279 + 0.936578 + 0.931896 + 0.926245 + 0.920619 + 0.914034 = **6.516651**; /6.939768 = 0.939030 ⇒ still **0.060970**.
Increments: +1 = 0.843448 − 0.445288 = 0.398160; +2 = 0.253543; +3 = 0.096976; +4 = 0.033799. Σ = 0.778478... (0.398160 + 0.253543 + 0.096976 + 0.033799 = **0.782478**); + residual 0.060970 = 0.843448 ✓.

**Two adopted adjustments.**
1. **Residual 0.055** (curve implies 0.060970; ratio **held at 0.90** ⇒ 0.060970 × 0.90 = 0.054873 ⇒ **0.055**). *Below the curve:* the series demonstrably self-heals for values and never revises down — prior values re-covered by the upstream catch-up are unchanged (11-29 identical), `outdated_INSP_reports.csv` shows 5 supersessions and **none in 64 days**. *Held at 0.90, not tightened further:* accrual was **six days in seven** this round (last round nine in seven) and the anchor lag **widened from 2 to 3 days**, so the exceptional accrual that justified last round's 0.92 → 0.90 tightening did not repeat; and the **11-02 row still has not healed at 36 days**, 10-07/10-08 are permanent, and 121 dumpless days of material are ageing.
   Rescale Σlate to 0.843 − 0.055 = 0.788: factor 0.788/0.782478 = 1.007057 ⇒ +1 = 0.400970, +2 = 0.255332, +3 = 0.097660, +4 = 0.034038 (Σ = 0.788000 ✓).
2. **Shave +1 by 2.5%** (0.010024), loading +0.005473 / +0.002807 / +0.001744 onto +2/+3/+4 (the same 0.546 / 0.280 / 0.174 split used last round). *For the shave:* the curve-based +1 has over-predicted in every prior run. *Reduced from last round's 3.5%:* all three of last round's enlarging arguments have reversed — (i) last round **zero days were unobserved**, so nothing was owed to +1 by publication lag; this round **one day is unobserved**, which mechanically owes material to week +1; (ii) last round there was no live mini-dump (max factor 1.269); this round there is one (12-05, factor **1.378**), the 11-17 precedent for restraint; (iii) the pipeline is no longer demonstrably accelerating on the case side (clearance −6.3%, confirmations −9.3%), weakening the case for fast near-term catch-up.
   ⇒ +1 = 0.390946, +2 = 0.260805, +3 = 0.100467, +4 = 0.035782 (Σ = 0.788000). Rounding to 3 dp with the identity closed:

| cases | +1 (12-13) | +2 (12-20) | +3 (12-27) | +4 (01-03) |
|---|---|---|---|---|
| `late_report_fraction` | **0.391** | **0.261** | **0.100** | **0.036** |
| `still_unreported_fraction` | **0.452** | **0.191** | **0.091** | **0.055** |

Coherence: 0.391 + 0.261 + 0.100 + 0.036 = 0.788; + 0.055 = **0.843** ✓; cumulative 0.843 − 0.391 = 0.452 → 0.191 → 0.091 → 0.055 ✓ (non-increasing ✓).

### Deaths

**Horizon 0, Branch A**: .250×1.000000 = 0.250000; .201×0.997118 = 0.200421; .155×0.994244 = 0.154108; .114×0.991379 = 0.113017; .078×0.988522 = 0.077105; .047×0.985673 = 0.046327; .021×0.982832 = 0.020639. Sum = **0.861617**; /6.939768 = 0.124157 ⇒ **h0_A = 0.875844**.
**Branch B**: 0.201000 + 0.154553 + 0.113344 + 0.077328 + 0.046461 + 0.020699 + 0 = **0.613385**; /6.939768 = 0.088387 ⇒ **h0_B = 0.911613**.
**Blend:** 0.95 × 0.875844 + 0.05 × 0.911613 = 0.832052 + 0.045581 = **h0 = 0.877633**.

**+1** (ages 13…7): 0.589000 + 0.546421 + 0.498116 + 0.449095 + 0.399363 + 0.348928 + 0.296815 = **3.127738**; /6.939768 = 0.450683 ⇒ still **0.549317**.
**+2** (ages 20…14): 0.789000 + 0.766784 + 0.742700 + 0.714784 + 0.684057 + 0.650544 + 0.615253 = **4.963122**; /6.939768 = 0.715171 ⇒ still **0.284829**.
**+3** (ages 27…21): 0.871000 + 0.860513 + 0.848090 + 0.835732 + 0.823439 + 0.808252 + 0.792163 = **5.839189**; /6.939768 = 0.841410 ⇒ still **0.158590**.
**+4** (ages 34…28): 0.904000 + 0.898403 + 0.891837 + 0.885301 + 0.877808 + 0.870349 + 0.862927 = **6.190625**; /6.939768 = 0.892051 ⇒ still **0.107949**.
Increments: +1 = 0.328316, +2 = 0.264488, +3 = 0.126239, +4 = 0.050641; Σ = 0.769684; + 0.107949 = 0.877633 ✓.

**Residual 0.094.** The curve implies 0.107949, which is 1.7705× the cases curve residual (0.060970). Applying the same 0.90 ratio as cases would give 0.097 (= 1.76× the adopted cases residual 0.055); last round's adopted convention was **1.90×**. I adopt **1.70×** ⇒ 1.70 × 0.055 = 0.0935 ⇒ **0.094**.
*Why lower the multiple from 1.90×:* last round raised it because the deaths-specific acceleration had decayed for two weeks. **That decay reversed this week** (CFR ratio 1.055 → 1.285; deaths bookings +11.6% Mon–Sat; pending-outcome share −0.97 points), so there is renewed reason to expect the deep unobserved death queue to be worked off faster than the curve alone implies. *Why not go below 1.70×:* the unobserved death queue is still structurally deeper than the case queue — suspected deaths dark **150 days**, **2830** confirmed cases carrying no recorded outcome at 12-05 — and the pulse may be a batch rather than a curve shift (§3.5).
Rescale Σlate to 0.878 − 0.094 = 0.784 (factor 0.784/0.769684 = 1.018600): +1 = 0.334422, +2 = 0.269407, +3 = 0.128587, +4 = 0.051583. Shave +1 by the **same relative 2.5%** (0.008361), loading +0.004565/+0.002341/+0.001455 ⇒ +1 = 0.326061, +2 = 0.273972, +3 = 0.130928, +4 = 0.053038 (Σ = 0.784000). Rounding with the identity closed:

| deaths | +1 (12-13) | +2 (12-20) | +3 (12-27) | +4 (01-03) |
|---|---|---|---|---|
| `late_report_fraction` | **0.326** | **0.274** | **0.131** | **0.053** |
| `still_unreported_fraction` | **0.552** | **0.278** | **0.147** | **0.094** |

Coherence: 0.326 + 0.274 + 0.131 + 0.053 = 0.784; + 0.094 = **0.878** ✓; cumulative 0.878 − 0.326 = 0.552 → 0.278 → 0.147 → 0.094 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Publication branch: back this round** (one unobserved day, 0.95/0.05). It contributes a small, bounded extra spread to horizon 0 only — the gap between h0_A 0.8411 and h0_B 0.8875 (cases) is 0.046, entered at 5% weight. It is part of why the h0 shape allowances are nudged up from last round.
- **Third driver: an unmodelled batch release.** 121 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week; and §3.5 explicitly flags that part of this week's death surge may already be one. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.080 at p95, +0.051 p90, +0.032 p85, +0.019 p80, +0.011 p75, +0.005 p70, +0.002 p65, +0.001 p60, 0 below — slightly larger than last run's, since the gap grew 114 → 121 days) and smaller ones to cases `late_+3` (+0.015 p95, +0.009 p90, +0.005 p85, +0.002 p80, +0.001 p75) and deaths `late_+3` (+0.023 p95, +0.014 p90, +0.008 p85, +0.003 p80).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases and deaths `late_+1` (both *decreasing* in m), cases `late_+2` (slightly non-monotone at the top), deaths `late_+2` (peaks near p60) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. Where the sorted median then differs from the median-path value I shift the whole sorted set so the reported median matches the median scenario and the §4 identity is preserved for the medians: **deaths `late_+2` shifted +0.004717** (sorted median 0.269283 → 0.274000). Cases `late_+1`/`+2`/`+3`/`+4` and deaths `late_+1`/`+3`/`+4` sort to medians of exactly 0.391000 / 0.261000 / 0.100000 / 0.036000 / 0.326000 / 0.131000 / 0.053000, so no shift was needed.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ~±0.030 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 8.85, spread **0.74×–1.42×** — the same relative shape as last round (routes converged to 17%, against 24% last round, which argues for narrowing; but the publication branch has returned and the case/death divergence is a genuinely new uncertainty, which argues for widening — the two roughly cancel): p05 6.55, p10 7.05, p15 7.38, p20 7.65, p25 7.88, p30 8.09, p35 8.28, p40 8.47, p45 8.65, **p50 8.85**, p55 9.06, p60 9.28, p65 9.53, p70 9.81, p75 10.14, p80 10.52, p85 10.99, p90 11.63, p95 12.57 days. *(Route placement: residence Mon–Sat 8.17 ≈ p33; residence full-week 8.25 ≈ p37; residence Mon–Fri 9.02 ≈ p54; deficit full-week 9.13 ≈ p56; deficit Mon–Sat 9.21 ≈ p58; deficit Mon–Fri 9.59 ≈ p66. All six inside p33–p66.)*
**For m_d (deaths)**, median 11.05, spread **0.72×–1.46×** — the same relative shape as last round, deliberately **not** narrowed despite a 14.7% route span, because the death signal is a one-week reversal that may be a batch: p05 7.96, p10 8.59, p15 9.01, p20 9.35, p25 9.65, p30 9.92, p35 10.18, p40 10.42, p45 10.73, **p50 11.05**, p55 11.33, p60 11.63, p65 11.97, p70 12.36, p75 12.79, p80 13.31, p85 13.97, p90 14.86, p95 16.14 days. *(Routes: 10.00 ≈ p31, 10.28 ≈ p36, 10.31 ≈ p37, 11.13 ≈ p51, 11.23 ≈ p53, 11.47 ≈ p57. The retained prior value 11.75 sits at ≈ p62, so the prior is still comfortably inside the band.)*

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at four/five anchor scales per metric in an earlier run; because the family is the *same* one-parameter time-stretch family (this round's curves are further stretches of the same base), I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the family's interpolated value at the same m). Δ absorbs what changed — new weights, new branch blend — none of which is strongly m-dependent, so a constant shift is the right first-order correction. **Both ladders lie entirely inside the existing anchor range, so no slope extrapolation was needed.**

*Cases.* Family anchors: m = 4.90 (0.717305, 0.186922, 0.072678, 0.047355, 0.040678), 6.70 (0.798406, 0.313322, 0.115478, 0.064556, 0.049278), 8.00 (0.834406, 0.398722, 0.161078, 0.087756, 0.060978), 9.80 (0.867706, 0.499522, 0.234279, 0.120556, 0.082978), 11.80 (0.893706, 0.591522, 0.320279, 0.156556, 0.110978), with [11.80,15.30] slopes (0.009000, 0.037000, 0.041500, 0.021500, 0.016500). Segment slopes per day: [4.90,6.70] (0.045056, 0.070222, 0.023778, 0.009556, 0.004778); [6.70,8.00] (0.027692, 0.065692, 0.035077, 0.017846, 0.009000); [8.00,9.80] (0.018500, 0.056000, 0.040667, 0.018222, 0.012222); [9.80,11.80] (0.013000, 0.046000, 0.043000, 0.018000, 0.014000).
Family value at m = 8.85 = 8.00-anchor + 0.85 × the [8.00,9.80] slopes = (0.850131, 0.446322, 0.195645, 0.103245, 0.071367). My exact values at 8.85 (§4): (0.843448, 0.445288, 0.191745, 0.094769, 0.060970) ⇒ **Δ = (−0.006683, −0.001034, −0.003900, −0.008476, −0.010397)**, all negative as expected.
*Deaths.* Family anchors: 6.45 (0.788000, 0.299403, 0.124006, 0.082604, 0.070101), 9.50 (0.863201, 0.480503, 0.225705, 0.129205, 0.093000), 11.80 (0.892101, 0.582602, 0.318204, 0.179306, 0.121601), 14.80 (0.914400, 0.676901, 0.430305, 0.261206, 0.169901), 17.80 (0.927900, 0.742901, 0.526305, 0.348206, 0.226901). Slopes: [6.45,9.50] (0.024656, 0.059377, 0.033344, 0.015279, 0.007508); [9.50,11.80] (0.012565, 0.044391, 0.040217, 0.021783, 0.012435); [11.80,14.80] (0.007433, 0.031433, 0.037367, 0.027300, 0.016100); [14.80,17.80] (0.004500, 0.022000, 0.032000, 0.029000, 0.019000).
Family at m_d = 11.05 = 9.50-anchor + 1.55 × the [9.50,11.80] slopes = (0.882677, 0.549309, 0.288041, 0.162969, 0.112274); my exact values (0.877633, 0.549317, 0.284829, 0.158590, 0.107949) ⇒ **Δ = (−0.005044, +0.000008, −0.003212, −0.004379, −0.004325)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved — they move the family's curve values onto my adopted §4 values): cases h0 **−0.000448**, still_+1 **+0.006712**, +2 **−0.000745**, +3 **−0.003769**, +4 **−0.005970**; deaths h0 **+0.000367**, still_+1 **+0.002683**, +2 **−0.006829**, +3 **−0.011590**, +4 **−0.013949**.
**Combined per-quantity offset applied to every family value** (Δ + §4): cases h0 −0.007131, S1 +0.005678, S2 −0.004645, S3 −0.012245, S4 −0.016367; deaths h0 −0.004677, S1 +0.002691, S2 −0.010041, S3 −0.015969, S4 −0.018274. *Verification at the median:* cases 0.850131 − 0.007131 = 0.843000 ✓, 0.446322 + 0.005678 = 0.452000 ✓, 0.195645 − 0.004645 = 0.191000 ✓, 0.103245 − 0.012245 = 0.091000 ✓, 0.071367 − 0.016367 = 0.055000 ✓; deaths 0.882677 − 0.004677 = 0.878000 ✓, 0.549309 + 0.002691 = 0.552000 ✓, 0.288041 − 0.010041 = 0.278000 ✓, 0.162969 − 0.015969 = 0.147000 ✓, 0.112274 − 0.018274 = 0.094000 ✓.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor f = |p − 50|/45): cases h0 ∓0.016; cases still_+3 ∓0.009; cases still_+4 ∓0.020; cases `late_+1` ±0.016 (shave-size uncertainty); cases `late_+2` ±0.014; cases `late_+4` ±0.009 (capped so p05 stays > 0); deaths h0 ∓0.018; deaths still_+3 ∓0.012; deaths still_+4 ∓0.024; deaths `late_+1` ±0.015; deaths `late_+2` ±0.011; deaths `late_+3` ±0.015; deaths `late_+4` ±0.010. The h0 and still_+3/+4 allowances are **slightly larger** than last round's because the publication branch has returned; the `late_+1` allowance is **slightly smaller** because the shave itself is smaller (2.5% vs 3.5%). `still_+1` and `still_+2` get no extra widening: the m-ladder alone already spans 0.308–0.626 and 0.107–0.348 (cases) and 0.392–0.709 and 0.164–0.463 (deaths). Cases `late_+3` gets no symmetric widening (its asymmetric batch allowance carries the tail), matching the previous two rounds' treatment.

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.769–0.910** (width 0.141, against the prior's 0.142 — effectively unchanged); still_+1 0.308–0.626; still_+4 0.012–0.127. Deaths: h0 **0.803–0.934** (width 0.131, against the prior's 0.122 — **widened**); still_+1 0.392–0.709; still_+4 0.039–0.201. The deliberate asymmetry between metrics is the point: the case picture is as well-identified as last round, the death picture is less so because its signal reversed direction.

---

## 6. Scoring the prior (`2026-12-01`) and what I changed

The prior forecast the **w/e 11-29 cohort** from an anchor at 11-29 (its only fully-observed week). Its headline (0.837 of that cohort's eventual cases unreported at 11-29) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries. Week +1 of that cohort (w/e 12-06) is now 6/7 observed.

1. **Its m = 8.60 was well calibrated.** This week's six routes land 8.17–9.59 and resolve to 8.85; 8.85 sits at ≈ p57 of the prior's own m-ladder, i.e. the prior's central estimate is still inside the inner-quartile band one week on. **Change:** m 8.60 → **8.85** (+2.9%), from the converged-route midpoints.
2. **Its central death judgement was wrong in direction — the central lesson of this round.** It wrote: "the death-attribution catch-up pulse is now clearly decaying toward 1" (CFR ratio 1.105 → 1.073 → 1.059) and set m_d = 11.75 with a *widening* case–death gap (2.60 → 3.15 d) on that basis. The ratio instead jumped to **1.285** on matched Mon–Sat windows. The decay was not a trend; it was noise around an oscillating series (1.155, 1.040, 1.022, 1.105, 1.073, 1.059, **1.285**). **Change:** m_d 11.75 → **11.05**, the gap narrows **3.15 → 2.20 d**, the deaths residual multiple falls **1.90× → 1.70×**, and — importantly — the deaths interval is **not narrowed** despite tightly-clustered routes, because I have now been wrong about the direction of this signal two rounds running.
3. **Its r = 1.02 over-predicted incidence.** Realised booked ratio ≈ 448/480 = 0.933 (0.907 Mon–Sat, 0.821 Mon–Fri, 0.885 trailing-7). **Change:** r 1.02 → **0.98**, still nudged above the raw booked ratios because a lengthening delay curve depresses bookings (the mirror image of last round's downward nudge).
4. **Its stock reading held.** It re-interpreted the 11-23 collapse as a detection-net/discard artefact and a genuine level shift. The stock has since been flat (Mon–Fri 1168.8 → 1165.2, −0.3%), neither rebounding nor continuing down — exactly what a level shift looks like. **Change:** none; the channel is retained as a stable level indicator and no longer drives the round.
5. **Its retirement of the partial-pass-through heuristic was right for cases, and I keep it retired there.** But I **re-introduce it for deaths only** (≈70% pass-through), on the narrow ground that this week's death signal is a one-week pulse that the deficit route cannot distinguish from an attribution batch (§3.5). Stated explicitly rather than buried in a chosen midpoint.
6. **Its residual-ratio tightening (0.92 → 0.90) rested on exceptional accrual that did not repeat.** Upstream advanced six days in seven (not nine), and the anchor lag widened 2 → 3 days. **Change:** ratio **held at 0.90**, not tightened further. Forward-only accrual itself held for a fourth round (11-29 re-covered unchanged; no supersession in 64 days).
7. **Its +1 shave of 3.5% rested on two conditions that have both reversed.** It enlarged the shave 2.5% → 3.5% because (a) zero days were unobserved and (b) there was no live mini-dump. This round one day is unobserved and 12-05 posted +90 (factor 1.378). **Change:** shave back to **2.5%**.
8. **Its "11-02 will never heal" reclassification held.** The row is still absent at 36 days. **Change: none** — it continues to cap the asymptotes, both of which are **held** (0.966 / 0.940).
9. **Its interval narrowing is partly reversed.** Cases h0 width 0.142 → **0.141** (unchanged in substance — the route span tightened 24% → 17%, offsetting the returned publication branch); deaths h0 width 0.122 → **0.131** (widened, per point 2). **Change:** metric-asymmetric treatment, which the prior did not have.
10. **Its implied-count trickle arithmetic can now be recomputed.** It put the cases backfill trickle at 57.1/day for w/e 11-29; recomputed on realised data (booked 480, true ≈ 497 direct, its h0 0.837 ⇒ on-time 81) it was **57.0/day** — essentially exact. The deaths equivalent was 31.4/day predicted against **31.3/day** recomputed. Both held.
11. **No reconciliation batch landed, and the dumpless gap grew 114 → 121 days.** **Change:** batch right-tail allowances slightly enlarged again.

**Changes made as a result.** (i) Publication branch **restored** (0.95/0.05) for the one unobserved cohort day, and a Sunday extrapolation re-introduced for the week totals, with every structural conclusion also restated on estimate-free Mon–Sat and Mon–Fri windows; (ii) m 8.60 → **8.85** from the converged-route midpoints; (iii) m_d 11.75 → **11.05** at ≈70% pass-through, gap 3.15 → **2.20 d** (sharpest narrowing in the chain), on the reversed CFR-ratio signal; (iv) r 1.02 → **0.98**; (v) both asymptotes **held** (cases 0.966, deaths 0.940) — the 11-02 row still pins them; (vi) residual ratio **held at 0.90** (cases residual 0.055) and the deaths multiple cut **1.90× → 1.70×** (0.094); (vii) the +1 shave reduced **3.5% → 2.5%**; (viii) cases intervals held, **deaths intervals widened**; (ix) batch allowances slightly enlarged (114 → 121 dumpless days); (x) the partial-pass-through heuristic re-introduced for deaths only, with the reason named.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 448/0.966 = **463.8**. *Propagated route:* w/e 11-29 booked 480 at asymptote 0.966 ⇒ true ≈ 496.9; × r = 0.98 ⇒ **487.0**. The two disagree by 5.0% (last round 3.5%) — the gap is itself the case deceleration. Adopt the midpoint **≈ 475 true cases** in 11-30…12-06 (roughly 405–550).
*Deaths, direct:* 280/0.940 = **297.9**; *propagated:* 250/0.940 = 265.96 × 0.98 = **260.6**. These disagree by **14.3%** (last round 2.6%) — the arithmetic form of this week's death surge, and a reason to treat the death counts below as softer than the case counts. Adopt **≈ 279** (roughly 235–330).
**Implied arrivals (medians × cohort).** Cases — not yet reported at 12-06 ≈ 0.843 × 475 = **400**; arriving in week +1 ≈ 186, +2 ≈ 124, +3 ≈ 48, +4 ≈ 17; still outstanding after four weeks ≈ **26**. Deaths — ≈ 0.878 × 279 = **245** outstanding at 12-06; +1 ≈ 91, +2 ≈ 76, +3 ≈ 37, +4 ≈ 15; ≈ **26** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.843) × 475 = **75** cases, so of the ≈**448** booked during 11-30…12-06, ≈ **373 (83%) were late reports for earlier cohorts** = **53.3/day**. The same statistic for w/e 11-29 recomputed on realised data (booked 480, true ≈ 497, prior h0 0.837 ⇒ on-time 81) is 399/7 = **57.0/day**. The case backfill stream is **down 6.5%** — a pipeline clearing more slowly against an unchanged queue, which is the arithmetic form of §3.2 and the reverse of last round.
For deaths: on-time = (1 − 0.878) × 279 = **34**, so of ≈280 booked, ≈ **246 (88%)** were late reports for earlier cohorts = **35.1/day**, against (booked 250, true ≈ 266, prior h0 0.885 ⇒ on-time 31) 219/7 = **31.3/day** for w/e 11-29 — **+12.1%**. **The two streams moved in opposite directions for the first time in the chain**, which is the single clearest statement of this round's finding.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so R_d falls mechanically whenever death bookings rise, independent of attribution timing (§3.5).
(ii) **Incidence decline vs reporting slowdown cannot be separated — the dominant uncertainty this round.** Case bookings fell 9–18% on every matched window. The deficit route attributes that entirely to a longer delay; a genuine epidemic turn would look identical in these aggregates. I split the difference by nudging r below flat (0.98) *and* m up (8.85), rather than loading the whole move onto either. Only an onset-dated curve would settle it, and there is none.
(iii) **Attribution timing cannot be separated from true mortality, nor a curve shift from a batch.** The incremental-CFR ratio's jump (1.055 → 1.285) on a crude CFR that rose four times faster than the week before reads as a renewed attribution catch-up, but a genuine rise in mortality, or a single reconciliation batch of older deaths, would look the same. This is explicitly why I pass through only ~70% of the deaths route move and why the deaths intervals are the only ones widened.
(iv) **Testing / detection scale-up still cannot be measured directly.** No test-count, lab-capacity or turnaround series exists in the repo. The stock level is now stable, so the detection-net dynamic that dominated the previous two rounds has gone quiet, but it remains an *inference* from aggregates.
(v) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 121-dumpless-day count.
(vi) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**126 days**), `national_cumulative_suspected_deaths` at 07-11 (**150 days**). The suspects-in-isolation stock is the only window onto pending confirmations.
(vii) **No epi-week completeness flag exists** in the repo, so the "flagged incomplete epi week" signal named in the brief cannot be used; right-truncation is assessed only from observed-day coverage (6/7 this round) plus the Sunday extrapolation of §3.1.
(viii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are an earlier run's exactly-computed family table shifted by a constant Δ, rather than nineteen fresh full-table evaluations. Δ is pinned to my own exact median computation, so the median row is exact; no slope extrapolation was required (both ladders lie inside the anchor range), so the far-tail approximation error is ≲0.004, far inside the quoted intervals.
(ix) **The Sunday extrapolation** (56 cases, 30 deaths) is an estimate, carrying ≈12.5% / 10.7% of each week total. Every structural conclusion is restated on estimate-free Mon–Sat and Mon–Fri windows; where those disagree with the full-week figure (notably the Mon–Fri case ratio 0.821 vs full-week 0.933) both are shown and the adopted value sits between them.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.391+0.261+0.100+0.036 = 0.788, +0.055 = 0.843 = h0; deaths 0.326+0.274+0.131+0.053 = 0.784, +0.094 = 0.878 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.769/0.308/0.107/0.042/0.012, p25 0.815/0.397/0.152/0.068/0.032, p50 0.843/0.452/0.191/0.091/0.055, p75 0.874/0.521/0.244/0.119/0.082, p95 0.910/0.626/0.348/0.170/0.127; deaths p05 0.803/0.392/0.164/0.078/0.039, p25 0.850/0.490/0.222/0.110/0.063, p50 0.878/0.552/0.278/0.147/0.094, p75 0.905/0.616/0.345/0.197/0.133, p95 0.934/0.709/0.463/0.296/0.201); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §5 ladder and the §5 offsets; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata JSON, or `outdated_INSP_reports.csv`.
