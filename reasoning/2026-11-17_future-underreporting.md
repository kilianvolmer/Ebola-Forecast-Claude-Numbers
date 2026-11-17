# Late-reporting / backfill profile — most recent reporting week, 2026 Bundibugyo EVD outbreak (DRC)

**forecast_date** 2026-11-17 · **information cutoff** 2026-11-17T00:00Z · **country** DRC only
**Output** `forecasts/future_underreporting/2026-11-17.csv` (18 rows)

This is a *reporting-delay (backfill) nowcast* among the cases/deaths of the most recent occurrence week **that will eventually be reported as confirmed**. Never-reported cases/deaths are out of scope (separate underreporting task). All quantities are fractions of the cohort, not counts. All arithmetic below was done by hand; no code was run.

---

## 1. Sources actually read (in-repo only, no internet)

1. `data/processed/DRC_numerical_data_daily.csv` — the reference series, now running through **2026-11-14**. Columns used: `national_cumulative_confirmed_cases`, `national_cumulative_confirmed_deaths`, `national_cumulative_recovered_cases`, `national_suspected_cases_in_isolation`.
2. `data/processed/DRC_numerical_data_daily_metadata.json` — **re-read fresh this run; last round's data-quality notes are NOT carried forward.** The GitHub mirror (`INRB-UMIE/BDBV2026-Data`) now reaches **2026-11-14** for all four live channels (cases 11376, deaths 5568, recovered 3083, suspects in isolation 1681), matching the series' 11-14 row exactly. `insp_fallback` is recorded for 2026-11-14 (SitRep N°184) but with an **empty `values` dict** and `grid_indicators_found` covering the four live indicators — i.e. unlike last round, **the final row is mirror-sourced, not fallback-only**. Suspected-case / suspected-death / under-investigation channels remain frozen (latest 2026-08-04, 2026-07-11, 2026-08-04).
3. `data/processed/outdated_INSP_reports.csv` — still 5 rows, newest `moved_at` **2026-10-05**. **No report superseded in 43 days.** No downward-revision event in the current window; all correction continues to arrive as forward additions.
4. `forecasts/future_underreporting/2026-11-10.csv` and `reasoning/2026-11-10_future-underreporting.md` — my previous round for this task, scored in §6. No `prior_forecasts/` mount this run, per the contract; the in-repo history is used instead.
5. Calibration constants inherited through the run chain (2026-09-15 → 2026-11-10 future-underreporting files): **m/R = 0.4677** (cases) and **m_d/R_d = 0.3653** (deaths), calibrated on the 2026-08-25 run.

**Data-quality notes re-derived this run.**
- **The 11-07 row was confirmed EXACTLY by the upstream catch-up — the single most informative backfill observation of this round.** Last round the series' final row, 2026-11-07, came only from the INSP fallback patch (10920 / 5323 / 2940 / 1010) because upstream stopped at 11-06. Upstream has now advanced eight days to 11-14 and covers 11-07 directly, and **11-07 still reads 10920 / 5323 / 2940 / 1010 — zero revision in any of the four columns.** A fallback-sourced value survived upstream reconciliation unchanged. This is direct evidence of (a) forward-only accrual, (b) no downward revision, (c) a fast upstream catch-up (8 calendar days of coverage gained in 7 days of wall clock). It is what raises both asymptotes in §3.4/§3.5.
- **The 2026-11-02 hole did NOT heal.** The series still jumps 11-01 → 11-03 with no row at all for 11-02, **15 days on**. Last round I read that gap as a publication-timing displacement with nothing lost; the bookings since confirm the "nothing lost" half (§3.1), but the *row* is permanently absent. Self-healing of this series is therefore real for *values* but not universal for *rows* — which caps how far I raise the asymptotes.
- **2026-10-07 / 2026-10-08 still carry no cases/deaths cells after 41 / 40 days** — now unambiguously permanent.
- **`national_suspected_cases_in_isolation` has become volatile and has jumped in level** (11-08…11-14: 966, 651, 981, 1676, 1538, 1055, 1681 against a steady ~1000 before). This is the dominant new signal and is analysed in §3.2.
- Metadata/series disagreements, noted as required: at 2026-11-06 the metadata records `github_value = 10878` vs `parser_value = 10879` cases and 2919 vs 2935 recovered (`github_retained`); at 2026-10-30, `github_value = 5058` vs `parser_value = 5372` deaths (`github_retained`). The series carries the GitHub values (10878 / 2919 / 5058) in every case. The discrepancies are ≤ 16 except the 10-30 parser corruption, which the series correctly rejects. **I use the series throughout.**

No line list, no onset-date epidemic curve, no date-of-death field, no laboratory turnaround or test-volume series, no health-zone or access/security indicator exists anywhere in `data/processed/`. See §7 for what that forecloses. Only population-level surveillance aggregates were used; no operational, clinical or laboratory-method material was read or relied on.

---

## 2. Frame

- **anchor_date = 2026-11-14** — latest date on or before the cutoff with a reported cumulative confirmed figure. **anchors: cases 11376, deaths 5568** (also recovered 3083, suspects in isolation 1681). Mirror-confirmed (§1.2).
- **current_week_ending = 2026-11-15** (latest Sunday ≤ forecast_date 2026-11-17, a Tuesday). **The week extends one day past the anchor**, as in the last five runs.
- **Cohort** = cases with symptom onset (deaths with date of death) in **2026-11-09 … 2026-11-15** that will eventually be reported as confirmed. Index cohort days i = 0 (11-09, oldest) … 6 (11-15, newest).
- Horizons: 0 = reported by 11-15; **+1 = 2026-11-22, +2 = 2026-11-29, +3 = 2026-12-06, +4 = 2026-12-13** — the four Sundays strictly after forecast_date, which equal current_week_ending + 7k, consistent with the runtime contract.
- **Publication branch.** No 11-15 SitRep is in the repo at the cutoff. Branch A = a Sunday report exists (horizon 0 measured at cohort-day ages 6…0); Branch B = no Sunday publication (horizon 0 measured at the Saturday state). **Branch A has now been right five runs running** — the 11-08 Sunday row *is* in the series (10990 / 5354 / 2951 / 966), and at a normal size (Sunday ratio 1.08, not the partial 0.96 of 11-01). I therefore use **0.95 / 0.05** (prior 0.94/0.06). Branches converge by week +1, so the branch affects **only** horizon 0 and, through it, `late_+1`.
- **Age geometry.** Under Branch A at 11-15, cohort day i has age a_i = 6 − i (6,5,4,3,2,1,0). By the end of week +k, age = 6 + 7k − i: ages 13…7 at +1, 20…14 at +2, 27…21 at +3, 34…28 at +4.

---

## 3. Truncation and delay-shape evidence (arithmetic by hand)

### 3.1 Weekly increments on the Sunday grid; the current week is 6/7 days observed

Cumulative confirmed read directly off the CSV.

| week ending | cum cases | Δ cases | cum deaths | Δ deaths |
|---|---|---|---|---|
| 10-11 | 9066 | 463 | 4381 | 233 |
| 10-18 | 9552 | 486 | 4602 | 221 |
| 10-25 | 10060 | 508 | 4887 | 285 |
| 11-01 | 10532 | 472 | 5126 | 239 |
| 11-08 | 10990 | **458** | 5354 | **228** |
| **11-15 (current, 6 of 7 days observed)** | 11376 @ 11-14 | **386 + Sunday** | 5568 @ 11-14 | **214 + Sunday** |

**Daily increments inside the cohort week** (cases): 11-09 +52, 11-10 +72, 11-11 +83, 11-12 +57, 11-13 +62, 11-14 +60. Sum 52+72+83+57+62+60 = **386** ✓ (= 11376 − 10990).
Deaths: 11-09 +33, 11-10 +46, 11-11 +38, 11-12 +34, 11-13 +27, 11-14 +36. Sum 33+46+38+34+27+36 = **214** ✓ (= 5568 − 5354).

**The 11-01/11-02 hiccup, resolved.** Last round I argued nothing was lost, only displaced. Confirmed: bookings over 11-01…11-08 came to 458 against a 472 prior week (−3.0%), and the following six days booked 386 against 388 — a smooth series with no compensating spike. The 11-02 row never appeared; the *cases* were absorbed into 11-03.

**Sunday extrapolation (11-15).** Two routes.
- *Sunday-to-weekday-mean ratio (cases).* Sunday increments and ratios to that week's Mon–Sat mean: 10-11 88 / 62.500 = 1.408; 10-18 97 / 64.833 = 1.496; 10-25 96 / 68.667 = 1.398; 11-01 65 / 67.833 = 0.958; **11-08 70 / 64.667 = 1.0825**. The three September/October Sundays ran ~1.4; the last two run ~1.0 — a clear regime change. Last-three mean = (1.398+0.958+1.0825)/3 = 3.4385/3 = 1.146; last-two mean = 1.020. My 1.25 shade last round over-predicted the realised Sunday by 15.4%, so I shade **down to 1.10**. Current Mon–Sat mean 386/6 = 64.333 ⇒ Sunday ≈ 64.333 × 1.10 = **70.8**. Week ≈ 386 + 71 = **457**.
- *Sunday-share route.* Shares 88/463 = 0.1901, 97/486 = 0.1996, 96/508 = 0.1890, 65/472 = 0.1377, **70/458 = 0.1528**. Last-three mean = (0.1890+0.1377+0.1528)/3 = 0.47954/3 = 0.159847 ⇒ week = 386/(1 − 0.159847) = 386/0.840153 = **459.4**.

The two routes agree within 0.5%. **Adopt 458 booked cases for w/e 11-15** (plausible 435–490).

Deaths. Sunday increments/ratios: 10-11 45/31.333 = 1.436; 10-18 41/30.000 = 1.367; 10-25 46/39.833 = 1.155; 11-01 23/36.000 = 0.639; **11-08 31/32.833 = 0.944**. Last-three mean = 2.738/3 = 0.913; my 1.10 shade over-predicted by 16.5%. Shade to **0.95**. Current Mon–Sat mean 214/6 = 35.667 ⇒ Sunday ≈ 33.9. Week ≈ 214 + 34 = **248**. Share route: shares 0.1931, 0.1855, 0.1614, 0.0962, **31/228 = 0.1360**; last-three mean 0.3936/3 = 0.1312 ⇒ 214/0.8688 = **246.3**. **Adopt 247 booked deaths.**

**Booked week-over-week ratios:** cases 458/458 = **1.000**; deaths 247/228 = **1.083**.

**Sunday-free Mon–Sat comparison — the primary channel** (no extrapolation):

| 6-day window | cases | deaths |
|---|---|---|
| 10-26 … 10-31 | 10467 − 10060 = **407** | 5103 − 4887 = **216** |
| 11-02 … 11-07 | 10920 − 10532 = **388** | 5323 − 5126 = **197** |
| 11-09 … 11-14 | 11376 − 10990 = **386** | 5568 − 5354 = **214** |

Ratios: cases 388/407 = 0.953, then 386/388 = **0.9948** (flat); deaths 197/216 = 0.912, then 214/197 = **1.0863** (up 8.6%). **Deaths bookings rose sharply while case bookings were flat** — the key metric-splitting fact of this round.

**Matched trailing-7-day windows, C(D) − C(D−7)** (11-09 omitted: its base day 11-02 has no row):

| D | 11-08 | 11-10 | 11-11 | 11-12 | 11-13 | 11-14 |
|---|---|---|---|---|---|---|
| cases | 458 | 446 | 456 | 451 | 438 | **456** |
| deaths | 228 | 235 | 241 | 238 | 230 | **245** |

Mean of the five readings 11-10…11-14: cases (446+456+451+438+456)/5 = 2247/5 = **449.4** (prior run's comparable mean 462.2 ⇒ ratio 0.972); deaths (235+241+238+230+245)/5 = 1189/5 = **237.8** (prior 236.2 ⇒ ratio 1.007).

**Dumps.** Largest single-day case step in the cohort week is +83 (11-11) against 386/6 = 64.33/day — factor **1.29**. Largest single-day death step +46 (11-10) against 35.667/day — factor **1.29**. Both far below the measured reconciliation batches in the inherited inventory (07-22: +369 cases/+236 deaths; 08-09: +172/+95). **No reconciliation dump this week.** Days since the 08-09 batch to the cutoff: 22 (Aug) + 30 (Sep) + 31 (Oct) + 17 (Nov) = **100 days**, against a maximum precedent inter-dump gap of 32 days. A late batch therefore keeps a right-tail allowance in the +2/+3 rows (§5), but nothing observed is one.

### 3.2 Backlog depth — the suspects-in-isolation stock surged 23.5%

7-day means of `national_suspected_cases_in_isolation`:

- **w/e 11-01** (fully observed): 999+936+1052+1101+1002+980+961 = 7031 ⇒ /7 = **1004.43**.
- **w/e 11-08** (now fully observed except 11-02): 11-02 interpolated between 961 (11-01) and 1056 (11-03) ⇒ 1010; then 1056, 1026, 1020, 1016, 1010, 966. Sum = 1010+1056+1026+1020+1016+1010+966 = **7104** ⇒ /7 = **1014.86**. *(Last run estimated 1017.6 — a 0.27% error; that sub-method is reliable, §6.6.)*
- **w/e 11-15** (6 days observed, 11-09…11-14): 651+981+1676+1538+1055+1681 = 651+981 = 1632; +1676 = 3308; +1538 = 4846; +1055 = 5901; +1681 = **7582** ⇒ /6 = **1263.67**. Sunday 11-15: Sunday-to-Mon–Sat ratios 966/1023.0 = 0.944 (w/e 11-08) and 961/1011.67 = 0.950 (w/e 11-01); use 0.947 ⇒ 1263.67 × 0.947 ≈ **1197**. Weekly mean = (7582 + 1197)/7 = 8779/7 = **1254.1**.

Sequence 1004.4 → 1014.9 → **1254.1 (+23.6%)**. Mon–Sat to Mon–Sat, free of any estimated cell: 1023.0 → 1263.67 = **+23.5%**, so the direction and magnitude do not depend on the interpolated 11-02 cell or the Sunday estimate.

**Clearance rate** (confirmations/day ÷ stock): (458/7)/1254.1 = 65.429/1254.1 = **0.05217**, against (458/7)/1014.86 = 0.06447 ⇒ **−19.1%**.
**Implied case residence time** R = stock ÷ confirmations/day: 1254.1/65.429 = **19.167 d**, against 1014.86/65.429 = 15.511 ⇒ **+23.6%**. *(Upper bound on true residence — discharges include discards — used only as a ratio.)*
**Death-side residence proxy** R_d = stock ÷ deaths/day: 1254.1/(247/7) = 1254.1/35.286 = **35.541 d**, against 1014.86/(228/7) = 1014.86/32.571 = 31.158 ⇒ **+14.1%**.

**But is this a jam or a surge of inflow?** inflow ≈ Δstock/day + confirmations/day (+ discards).
*w/e 11-01:* (1004.43 − 1050)/7 = −6.51 + 67.43 = **60.9**/day. *w/e 11-08:* (1014.86 − 1004.43)/7 = +1.49 + 65.43 = **66.9**/day. *w/e 11-15:* (1254.1 − 1014.86)/7 = +34.18 + 65.43 = **99.6**/day. **Inflow up 49% in one week.**

Three independent outflow channels say the pipeline is **not** jammed:
- **Deaths bookings up 8.6%** on matched 6-day windows (§3.1).
- **Recovered throughput up ~24%.** w/e 11-08 = 2951 − 2834 = 117 ⇒ 16.71/day; w/e 11-15 observed 11-09…11-14 = 3083 − 2951 = **132 over six days = 22.0/day**; Sunday estimate (recent Sunday-to-weekday recovered ratios 11/17.67 = 0.62 and 10/17.83 = 0.56; use 0.60) ≈ 13 ⇒ week ≈ 145 ⇒ 20.7/day ⇒ **+24%**.
- **Pending-outcome reservoir share fell.** Cases − deaths − recovered: 10920 − 5323 − 2940 = 2657 (**24.33%**) at 11-07 → 11376 − 5568 − 3083 = **2725** (**23.95%**) at 11-14. Level up 2.6%, share down.

⇒ The 23.5% stock jump is **predominantly inflow-driven** — more suspects being detected and isolated — not an outflow blockage. That is the textbook *testing/detection scale-up* confounder named in the brief: it mechanically inflates R (and R_d) without the lab necessarily being slower, while also surfacing older backlog. It still lengthens the *current* cohort's expected wait, because more material is competing for the same confirmation capacity, but by much less than the 23.6% R rise implies. The stock series' volatility (651 on 11-09 to 1681 on 11-14, a 2.6× range in five days) further argues the weekly mean is a noisier input than in previous rounds.

**CFR checks.** Crude: 5126/10532 = 0.48671 (11-01) → 5354/10990 = 0.48717 (11-08) → 5568/11376 = **0.48945** (11-14) — rising 0.47% over two weeks, still essentially flat.
**Incremental CFR ÷ cumulative CFR**: w/e 11-08 realised (228/458)/0.48717 = 0.497817/0.48717 = **1.0219**; current w/e 11-15 (247/458)/0.48945 = 0.539301/0.48945 = **1.1019**; Sunday-free on observed days only (214/386)/0.48945 = 0.554404/0.48945 = **1.1327**.
**The ratio has jumped back up: 1.155 (10-25) → 1.040 → 1.022 → ~1.10–1.13.** A *rising* ratio with a flat crude CFR means deaths are being booked faster relative to cases — i.e. a death-attribution catch-up pulse has restarted and the death-reporting delay has **shortened relative to** the case delay. This is the only *direct* case-vs-death delay signal available and it is what narrows the case–death curve gap in §3.5.

### 3.3 Growth factor for the cohort weights

Channels for the weekly incidence ratio r: booked cases ratio 1.000 (contaminated by both weeks' Sunday estimates); **Sunday-free Mon–Sat ratio 0.9948** (clean, primary); trailing-7 matched 449.4/462.2 = 0.972; inflow proxy +49%; recovered throughput +24%; deaths booked +8.6% (a delay signal, not an incidence signal).

Bookings **under**-state incidence when the delay curve is lengthening, and §3.2 says the case queue deepened, so the clean 0.9948 should be nudged up; the trailing-7 pulls down to 0.972; the inflow surge pushes up hardest. I resolve at **r = 1.00/week** (prior 0.97), 90% range 0.88–1.18.
*Judgement call:* at r = 1.00 the cohort weights become **uniform**, w_i = 1 for all i, Σw = **7.000000**. That is convenient but it is where the three usable channels (0.995, 0.972, and an inflow-driven upward correction) genuinely land. r remains the weakest-evidenced quantity in the file; §5 does not lean on it, and the residence route for m (§3.4) is independent of it.

### 3.4 Delay median m — cases

- *Residence route* (m/R = 0.4677): R = 19.167 ⇒ m = 0.4677 × 19 = 8.8863, + 0.4677 × 0.167 = 0.078106 ⇒ **8.964 d**. Independent of r. *(Sunday-free variant: R = 1254.1/64.333 = 19.494 ⇒ m = 9.117 d.)*
- *Deficit route, computed Sunday-free*: at last week's adopted curve (m = 6.85, E[d] = 8.49, E/m = 1.2394) and r = 0.97 as then assumed, expected 11-09…11-14 bookings = 388 × 0.97 = 376.4 against **386** observed ⇒ **surplus 9.6** at I ≈ 64.33/day ⇒ ΔE ≈ −9.6/64.33 = **−0.149 d** ⇒ E ≈ 8.341 ⇒ m ≈ 8.341/1.2394 = **6.730 d**.

**The two routes diverge by 33% — the widest divergence in the run history, and that divergence IS the story.** The deficit route (what actually got booked vs expectation) says flat-to-slightly-shorter; the residence route (queue depth) says much longer. Midpoint 7.847.

**Adopted median m = 7.55 days** (prior 6.85, **+10.2%**), clearly below the midpoint. The adopted value passes through **≈ 43%** of the +23.6% R signal.
*Why lengthen at all:* a 23.5% deeper pending-confirmation stock, measured estimate-free on matched Mon–Sat windows, must slow the current cohort's confirmations even if the queue grew from the inflow side; clearance fell 19.1%.
*Why lengthen by much less than R implies:* (i) §3.2 shows the surge is inflow-driven, and three independent outflow channels (deaths +8.6%, recovered +24%, pending-outcome share down) say nothing is jammed; (ii) the stock series has become erratic (2.6× range in five days), so its weekly mean is a noisier input than before; (iii) the series demonstrably does not lose material — the 11-07 fallback value was confirmed **unchanged** by the upstream catch-up, upstream advanced 8 days, no report has been superseded in 43 days; (iv) the deficit route, which is the direct realised measure, says 6.73.
*The honest position:* the two routes sit at roughly **p25 (6.70) and p79 (9.05)** of my m ladder in §5 — an explicit statement that I do not know which is right and am leaning only slightly to the lower one.

**Curve.** F(d) = P(booked within d days). I rescale last run's adopted cases curve in time by 7.55/6.85, i.e. F_new(d) = F_old(d × 6.85/7.55) = F_old(0.907285 d), then multiply by **0.966/0.964 = 1.0020747** to move the asymptote from 0.964 → **0.966**.
Worked example, d = 4: 4 × 0.907285 = 3.629140 ⇒ F_old = .191 + 0.629140 × (.270 − .191) = .191 + .049702 = .240702; × 1.0020747 = .241201 ⇒ **.241**.

| d | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| F | .022 | .061 | .111 | .172 | .241 | .315 | .390 |

continuing .463 .531 .593 .648 .695 .737 .773 (d = 7…13); .802 .828 .849 .866 .880 .893 .903 (14…20); .912 .920 .925 .931 .935 .939 .941 (21…27); .945 .948 .951 .953 .954 .955 .956 (28…34); asymptote **0.966**.
Median check: F(7) = .463, F(8) = .531 ⇒ 7 + (0.500 − 0.463)/0.068 = 7 + 0.544 = **7.54 d** ✓. E[d] ≈ 8.49 × (7.55/6.85) = 8.49 × 1.10219 = **9.36 d**; E/m = 1.240, preserved by the pure time rescale.
*Asymptote raised 0.964 → 0.966 because* **the 11-07 fallback-sourced values were confirmed exactly by the upstream catch-up** (no revision in any column), upstream gained 8 days of coverage in 7 days of wall clock, the 11-08 Sunday published normally, and INSP has superseded no report in 43 days — four independent signs of forward-only, non-lossy accrual. *Not raised further because* 10-07/10-08 are permanently blank (41/40 days), **the 11-02 row never healed** (15 days), and the suspect channels remain dark (suspected cases and under-investigation frozen at 08-04 = **105 days**; suspected deaths at 07-11 = **129 days**).

### 3.5 Delay median m_d — deaths

- *Residence route* (m_d/R_d = 0.3653): R_d = 35.541 ⇒ m_d = 0.3653 × 35 = 12.7855, + 0.3653 × 0.541 = 0.197627 ⇒ **12.983 d**. *(Sunday-free variant: R_d = 1254.1/35.667 = 35.161 ⇒ 12.845 d.)*
- *Deficit route, Sunday-free*: at the prior curve (m_d = 10.45, E_d = 12.58, E_d/m_d = 1.2039) and r_d = 0.97 as then assumed, expected 11-09…11-14 deaths = 197 × 0.97 = 191.09 against **214** observed ⇒ **surplus 22.91** at I_d ≈ 35.667/day ⇒ ΔE_d ≈ −22.91/35.667 = **−0.642 d** ⇒ E_d ≈ 11.938 ⇒ m_d = 11.938/1.2039 = **9.916 d**.

The routes diverge by 31%; midpoint 11.45. **Adopted median m_d = 10.40 days** (prior 10.45, **−0.5%**) — essentially **unchanged**, and well below the midpoint.

*Why hold flat rather than follow either route?*
- The **independent** corroboration points to *shortening*: the incremental-CFR ratio jumped 1.022 → 1.10–1.13 on a flat crude CFR, and deaths bookings rose 8.6% on matched 6-day windows. Both say deaths caught up this week.
- The residence route points to *lengthening*, but R_d **borrows the case-side isolation stock in its numerator** — the very quantity §3.2 shows surged for inflow reasons that have nothing to do with death-attribution timing. R_d is therefore the weaker route this round, more contaminated than for cases.
- **The scoring record forbids chasing this.** §6.8 records that I have now moved m_d on a single week's death signal in *both* directions in consecutive rounds (shortened twice, then lengthened once), and been wrong each time. Holding the point and widening the interval is the response to a quantity whose weekly signal has proved to be noise.
*Judgement call, stated plainly:* I use r_d = 0.97 in the deficit route (the prior round's assumption, for comparability) rather than the booked 1.083, because true death occurrence should track case occurrence; reading the booked rise as a delay signal rather than an incidence signal is exactly what the deficit route is for.

⇒ **case–death curve gap 10.40 − 7.55 = 2.85 d** (prior runs 3.60, 3.20, 2.80, 3.95 d). The narrowing is the direct consequence of the rising incremental-CFR ratio and is internally consistent with it: deaths are booking faster *relative to* cases.

**Curve.** F_d(d) = prior F_d rescaled in time by 10.40/10.45, i.e. F_d_new(d) = F_d_old(d × 10.45/10.40) = F_d_old(1.004808 d), then × 0.940/0.938 = 1.0021322, asymptote **0.940**:
.021 .048 .081 .120 .164 .215 .269 (d = 0…6); .326 .380 .433 .484 .535 .580 .620 (7…13); .657 .691 .722 .749 .772 .793 .810 (14…20); .825 .837 .848 .859 .868 .876 .882 (21…27); .887 .892 .897 .902 .905 .908 .911 (28…34).
Median check: F_d(10) = .484, F_d(11) = .535 ⇒ 10 + (0.500 − 0.484)/0.051 = 10 + 0.314 = **10.31 d** (0.09 d below the 10.40 target, the cost of tabulating to 3 dp — same order as last run's 0.07). E_d ≈ 12.58 × (10.40/10.45) = **12.52 d**.
*Asymptote raised 0.938 → 0.940* because the 11-07 **deaths** value (5323) was among those confirmed unchanged by the upstream catch-up, deaths throughput rose 8.6%, and the pending-outcome share fell from 24.33% to 23.95%. *Not raised further* because the suspected-deaths channel has been dark **129 days** and 2725 confirmed cases still carry no recorded outcome.

---

## 4. From the curves to the reported quantities

Reported-by-date X = Σ_i w_i F(age_i) / Σw with the §3.3 weights (**all w_i = 1, Σw = 7.000000**, since r = 1.00).

### Cases

**Horizon 0, Branch A** (ages 6,5,4,3,2,1,0): .390 + .315 + .241 + .172 + .111 + .061 + .022.
Running sum: .390 + .315 = .705; +.241 = .946; +.172 = 1.118; +.111 = 1.229; +.061 = 1.290; +.022 = **1.312**. /7 = 0.187429 ⇒ h0_A = **0.812571**.
**Horizon 0, Branch B** (ages 5…0 on days 0…5, day 6 contributes 0): .315 + .241 + .172 + .111 + .061 + .022 = **0.922**; /7 = 0.131714 ⇒ h0_B = **0.868286**.
**Blend 0.95/0.05:** 0.95 × 0.812571 = 0.771942; 0.05 × 0.868286 = 0.043414 ⇒ **0.815356**.

**+1** (ages 13…7): .773 + .737 + .695 + .648 + .593 + .531 + .463 = **4.440**; /7 = 0.634286 ⇒ still **0.365714**.
**+2** (ages 20…14): .903 + .893 + .880 + .866 + .849 + .828 + .802 = **6.021**; /7 = 0.860143 ⇒ still **0.139857**.
**+3** (ages 27…21): .941 + .939 + .935 + .931 + .925 + .920 + .912 = **6.503**; /7 = 0.929000 ⇒ still **0.071000**.
**+4** (ages 34…28): .956 + .955 + .954 + .953 + .951 + .948 + .945 = **6.662**; /7 = 0.951714 ⇒ still **0.048286**.
Increments: +1 = 0.815356 − 0.365714 = 0.449642; +2 = 0.225857; +3 = 0.068857; +4 = 0.022714. Σ = 0.767070; + residual 0.048286 = 0.815356 ✓.

**Two adopted adjustments.**
1. **Residual 0.044** (curve implies 0.048286; prior adopted ratio 0.92). I **keep the 0.92 ratio** ⇒ 0.048286 × 0.92 = 0.044423 ⇒ **0.044**. *Below the curve:* the series demonstrably self-heals and never revises down — the 11-07 fallback values survived upstream reconciliation unchanged, upstream advanced 8 days, the 10-30 blank healed last round, and `outdated_INSP_reports.csv` shows 5 supersessions, none in 43 days. *Ratio not tightened below 0.92 despite that stronger evidence:* this round delivered an offsetting negative — **the 11-02 row never healed**, so row-level loss is now demonstrated, and 10-07/10-08 are permanent; 100 dumpless days of material are also ageing somewhere.
   Rescale Σlate to 0.815 − 0.044 = 0.771: factor 0.771/0.767070 = 1.005123 ⇒ +1 = 0.451945, +2 = 0.227014, +3 = 0.069210, +4 = 0.022830 (Σ = 0.770999 ✓).
2. **Shave +1 by 2.5%** (0.011299), loading +0.0062 / +0.0033 / +0.0018 onto +2/+3/+4. *For the shave:* the curve-based +1 has over-predicted in every prior run. *Not larger than last run's 2.5%:* the one-day publication slip at 11-15 again pushes material *into* week +1, and this round's direct observation that **upstream gained 8 days of coverage in 7 days of wall clock** says near-term catch-up is live.
   ⇒ +1 = 0.440646, +2 = 0.233214, +3 = 0.072510, +4 = 0.024630. Rounding to 3 dp with the identity closed (+3 taken down to 0.072, +4 up to 0.025, total distortion 0.0006):

| cases | +1 (11-22) | +2 (11-29) | +3 (12-06) | +4 (12-13) |
|---|---|---|---|---|
| `late_report_fraction` | **0.441** | **0.233** | **0.072** | **0.025** |
| `still_unreported_fraction` | **0.374** | **0.141** | **0.069** | **0.044** |

Coherence: 0.441 + 0.233 + 0.072 + 0.025 = 0.771; + 0.044 = **0.815** ✓; cumulative 0.815 − 0.441 = 0.374 → 0.141 → 0.069 → 0.044 ✓ (non-increasing ✓).

### Deaths

**Horizon 0, Branch A**: .269 + .215 + .164 + .120 + .081 + .048 + .021 = **0.918**; /7 = 0.131143 ⇒ h0_A = **0.868857**.
**Branch B**: .215 + .164 + .120 + .081 + .048 + .021 = **0.649**; /7 = 0.092714 ⇒ h0_B = **0.907286**.
**Blend 0.95/0.05:** 0.95 × 0.868857 = 0.825414; 0.05 × 0.907286 = 0.045364 ⇒ **0.870778**.

**+1** (ages 13…7): .620 + .580 + .535 + .484 + .433 + .380 + .326 = **3.358**; /7 = 0.479714 ⇒ still **0.520286**.
**+2** (ages 20…14): .810 + .793 + .772 + .749 + .722 + .691 + .657 = **5.194**; /7 = 0.742000 ⇒ still **0.258000**.
**+3** (ages 27…21): .882 + .876 + .868 + .859 + .848 + .837 + .825 = **5.995**; /7 = 0.856429 ⇒ still **0.143571**.
**+4** (ages 34…28): .911 + .908 + .905 + .902 + .897 + .892 + .887 = **6.302**; /7 = 0.900286 ⇒ still **0.099714**.
Increments: +1 = 0.350492, +2 = 0.262286, +3 = 0.114429, +4 = 0.043857; Σ = 0.771064; + 0.099714 = 0.870778 ✓.

**Residual 0.079.** The curve implies 0.099714 (2.065× the cases curve residual 0.048286). Last run set the adopted deaths residual at **1.85×** the adopted cases residual. This round the death side clearly sped up — throughput +8.6%, incremental-CFR ratio back up to ~1.10–1.13, pending-outcome share down from 24.33% to 23.95% — so I **lower the multiple to 1.80×** ⇒ 1.80 × 0.044 = 0.0792 ⇒ **0.079**. It stays well above the cases residual because the unobserved death queue is still deeper: suspected deaths dark **129 days** and **2725** confirmed cases carrying no recorded outcome at 11-14.
Rescale Σlate to 0.871 − 0.079 = 0.792 (factor 0.792/0.771064 = 1.027152): +1 = 0.360010, +2 = 0.269409, +3 = 0.117536, +4 = 0.045048. Shave +1 by the **same relative 2.5%** (0.009000), loading +0.0050/+0.0026/+0.0014 ⇒ +1 = 0.351010, +2 = 0.274409, +3 = 0.120136, +4 = 0.046448. Rounding with the identity closed (+4 taken up to 0.047, distortion 0.00055):

| deaths | +1 (11-22) | +2 (11-29) | +3 (12-06) | +4 (12-13) |
|---|---|---|---|---|
| `late_report_fraction` | **0.351** | **0.274** | **0.120** | **0.047** |
| `still_unreported_fraction` | **0.520** | **0.246** | **0.126** | **0.079** |

Coherence: 0.351 + 0.274 + 0.120 + 0.047 = 0.792; + 0.079 = **0.871** ✓; cumulative 0.871 − 0.351 = 0.520 → 0.246 → 0.126 → 0.079 ✓.

---

## 5. Intervals — scenario construction and the dependence assumed

No code, so the joint distribution is an explicit **one-parameter scenario family** plus three weaker drivers.

- **Dominant latent variable: the delay scale m (m_d)**, common to horizon 0 and every +k. This is the dependence I assume: strong, positive, **comonotone** between `unreported_this_week` and every `still_unreported_+k`.
- **Second driver: the asymptote / residual depth**, weakly correlated with m, used to widen the **+3/+4** tails and, via shave-size uncertainty, the `late_+1` tails.
- **Third driver: the publication branch** (0.95/0.05). Folded into the *central value* of horizon 0 as a blend and contributing to its upper tail; by construction it vanishes from +1 onward.
- **Fourth driver: an unmodelled batch release.** 100 dumpless days against a 32-day maximum precedent gap means a reconciliation batch could land in one specific week. A smooth curve family cannot represent that, so I add an **asymmetric upper-tail allowance to deaths `late_+2`** (+0.065 at p95, +0.041 p90, +0.025 p85, +0.015 p80, +0.008 p75, +0.004 p70, +0.002 p65, +0.001 p60, 0 below — larger than last run's because the gap grew from 90 to 100 days) and a smaller one to cases `late_+3` (+0.009 p95, +0.005 p90, +0.002 p85).
- `late_+k` is formed as the **difference of adjacent `still` values on each scenario path** (with still_+0 ≡ h0), so the identities hold **exactly path-by-path**; its quantiles are read off the ordered scenario values, never added. Where the derived `late_+k` is **non-monotone** in m — cases `late_+1` and deaths `late_+1` (both *decreasing* in m) and deaths `late_+2` (peaks near p70 and falls back) — the scenario values are **sorted** before assignment to quantile columns, which is what a quantile of a derived variable means. Where the sorted median then differs from the median-path value I shift the whole sorted set so the reported median matches the median scenario and the §4 identity is preserved for the medians: **deaths `late_+2` shifted +0.003507** (sorted median 0.270493 → 0.274000). Cases `late_+1` and deaths `late_+1` sort to medians of exactly 0.441000 and 0.351000, so no shift was needed.
- The small per-row symmetric tail widenings below are a shape allowance the one-parameter family cannot express. They perturb the identity by at most ~±0.03 at p05/p95 and leave it exact at the median.

**Percentile ladder for m (cases)**, median 7.55, spread **0.70×–1.50×** — *wider again* than last run's 0.74×–1.44×, because the two routes diverged by a record 33%: p05 5.30, p10 5.85, p15 6.20, p20 6.47, p25 6.70, p30 6.91, p35 7.10, p40 7.26, p45 7.41, **p50 7.55**, p55 7.71, p60 7.90, p65 8.12, p70 8.38, p75 8.68, p80 9.05, p85 9.53, p90 10.20, p95 11.30 days. *(The deficit route 6.73 sits at ≈ p25; the residence route 8.96 at ≈ p79.)*
**For m_d (deaths)**, median 10.40, spread **0.68×–1.57×** (p05 7.10 … p95 16.30) — wider still in relative terms than cases, because the two death routes diverged 31% while pointing in opposite directions and attribution timing cannot be separated from a genuine mortality change: p05 7.10, p10 7.85, p15 8.33, p20 8.70, p25 9.02, p30 9.30, p35 9.56, p40 9.83, p45 10.11, **p50 10.40**, p55 10.71, p60 11.06, p65 11.45, p70 11.90, p75 12.42, p80 13.05, p85 13.85, p90 14.90, p95 16.30 days. *(The deficit route 9.92 sits at ≈ p42; the residence route 12.98 at ≈ p79.)*

**Evaluation method (and the one labour-saving approximation, stated openly).** The quantity map Q(m) = (h0, still_+1…+4) for this curve family was evaluated exactly at four anchor scales per metric in an earlier run; because the family is the *same* one-parameter time-stretch family (this round's curves are just further stretches of the same base), I reuse that anchor table and its per-day segment slopes, and correct it by a **constant per-quantity offset Δ** equal to (my exact value at the adopted median m) − (the family's interpolated value at the same m). Δ absorbs what changed — asymptote, branch blend, uniform weights — none of which is strongly m-dependent, so a constant shift is the right first-order correction.

*Cases.* Family anchors (m = 4.90, 6.70, 8.00, 9.80) with segment slopes per day: 4.90→6.70 h0 0.045056, S1 0.070222, S2 0.023778, S3 0.009556, S4 0.004778; 6.70→8.00 h0 0.027692, S1 0.065692, S2 0.035077, S3 0.017846, S4 0.009000; 8.00→9.80 h0 0.018500, S1 0.056000, S2 0.040667, S3 0.018222, S4 0.012222. Anchor at 6.70 = (0.798406, 0.313322, 0.115478, 0.064556, 0.049278); back-solving, anchor at 4.90 = (0.717305, 0.186922, 0.072678, 0.047355, 0.040678), at 8.00 = (0.834406, 0.398722, 0.161078, 0.087756, 0.060978), at 9.80 = (0.867706, 0.499522, 0.234279, 0.120556, 0.082978). My p95 (11.30) needs an extension beyond 9.80; I continue the declining/rising slope pattern with a **9.80→11.80 segment** of h0 0.013000, S1 0.046000, S2 0.043000, S3 0.018000, S4 0.014000.
Family value at m = 7.55 = 6.70-anchor + 0.85 × the 6.70→8.00 slopes = (0.821944, 0.369160, 0.145293, 0.079725, 0.056928). My exact values at 7.55 (§4): (0.815356, 0.365714, 0.139857, 0.071000, 0.048286) ⇒ **Δ = (−0.006588, −0.003446, −0.005436, −0.008725, −0.008642)**, all negative as expected (higher asymptote, higher Branch-A weight ⇒ less unreported).
*Deaths.* Family anchors (6.45, 9.50, 11.80, 14.80) with slopes: 6.45→9.50 h0 0.024656, S1 0.059377, S2 0.033344, S3 0.015279, S4 0.007508; 9.50→11.80 h0 0.012565, S1 0.044391, S2 0.040217, S3 0.021783, S4 0.012435; 11.80→14.80 h0 0.007433, S1 0.031433, S2 0.037367, S3 0.027300, S4 0.016100. Anchor at 9.50 = (0.863201, 0.480503, 0.225705, 0.129205, 0.093000); back/forward-solving, 6.45 = (0.788000, 0.299403, 0.124006, 0.082604, 0.070101), 11.80 = (0.892101, 0.582602, 0.318204, 0.179306, 0.121601), 14.80 = (0.914400, 0.676901, 0.430305, 0.261206, 0.169901); my p95 (16.30) needs a **14.80→17.80 segment**, damped to h0 0.004500, S1 0.022000, S2 0.032000, S3 0.029000, S4 0.019000.
Family at m_d = 10.40 = 9.50-anchor + 0.90 × the 9.50→11.80 slopes = (0.874510, 0.520455, 0.261900, 0.148810, 0.104192); my exact values (0.870778, 0.520286, 0.258000, 0.143571, 0.099714) ⇒ **Δ = (−0.003732, −0.000169, −0.003900, −0.005239, −0.004478)**.

**Fixed §4 offsets** (applied identically on every path, so the identities are preserved — they move the family's curve values onto my adopted §4 values): cases h0 **−0.000356**, still_+1 **+0.008286**, +2 **+0.001143**, +3 **−0.002000**, +4 **−0.004286**; deaths h0 **+0.000222**, still_+1 **−0.000286**, +2 **−0.012000**, +3 **−0.017571**, +4 **−0.020714**.
**Combined per-quantity offset applied to every family value** (Δ + §4): cases h0 −0.006944, S1 +0.004840, S2 −0.004293, S3 −0.010725, S4 −0.012928; deaths h0 −0.003510, S1 −0.000455, S2 −0.015900, S3 −0.022810, S4 −0.025192. *Verification at the median:* cases 0.821944 − 0.006944 = 0.815000 ✓, 0.369160 + 0.004840 = 0.374000 ✓, 0.145293 − 0.004293 = 0.141000 ✓, 0.079725 − 0.010725 = 0.069000 ✓, 0.056928 − 0.012928 = 0.044000 ✓; deaths 0.874510 − 0.003510 = 0.871000 ✓, 0.520455 − 0.000455 = 0.520000 ✓, 0.261900 − 0.015900 = 0.246000 ✓, 0.148810 − 0.022810 = 0.126000 ✓, 0.104192 − 0.025192 = 0.079000 ✓.

**Symmetric shape/residual widenings**, applied as a linear taper from ∓X at p05/p95 to 0 at the median (factor f = |p − 50|/45): cases h0 ∓0.014; cases still_+3 ∓0.008; cases still_+4 ∓0.022; cases `late_+1` ±0.020 (shave-size uncertainty); cases `late_+4` ±0.009 (capped so p05 stays > 0); deaths h0 ∓0.018; deaths still_+3 ∓0.011; deaths still_+4 ∓0.026; deaths `late_+1` ±0.018; deaths `late_+2` ±0.012; deaths `late_+4` ±0.010. **All are larger than last run's**, because the independent routes diverged by a record 33%/31% and, for deaths, in opposite directions. `still_+1` and `still_+2` get no extra widening: the m-ladder alone already spans 0.220–0.573 and 0.078–0.294 (cases) and 0.338–0.709 and 0.130–0.462 (deaths).

**Resulting 90% intervals (lo90–hi90).** Cases: h0 **0.714–0.894** (width 0.180, against the prior's 0.162); still_+1 0.220–0.573; still_+4 0.008–0.113. Deaths: h0 **0.783–0.936** (width 0.153, against the prior's 0.141); still_+1 0.338–0.709; still_+4 0.024–0.199. Both bands widened for the second run running.

---

## 6. Scoring the prior (`2026-11-10`) and what I changed

The prior forecast the **w/e 11-08 cohort** from an anchor at 11-07. Its headline (0.794 of that cohort's eventual cases unreported at 11-08) cannot be checked directly — no onset-dated series exists — so the checks are indirect, through the realised increments and auxiliaries.

1. **Its single biggest vindication: the 11-07 fallback values were confirmed EXACTLY.** The prior round's final row was INSP-fallback-only (10920 / 5323 / 2940 / 1010) with no mirror cross-check, and §7(vi) flagged that as a fragility. Upstream has now caught up through 11-14 and 11-07 reads **10920 / 5323 / 2940 / 1010** — unchanged in every column. Fallback-sourced values survive reconciliation; accrual is forward-only; there is still no instance of a downward revision anywhere in the window. **Change:** this is promoted to the primary asymptote evidence, raising cases 0.964 → **0.966** and deaths 0.938 → **0.940**.
2. **Its Sunday shades were still too high, but by far less.** It predicted Sunday 11-08 at ≈ +81 cases / +36 deaths; realised **+70 / +31** (errors +15.4% / +16.5%). The prior round's errors had been +46% / +103%, so the cut from 1.40/1.30 to 1.25/1.10 worked and the direction of the bias is persistent. **Change:** shades cut again to **1.10 (cases) / 0.95 (deaths)**, now computed on a last-three-Sunday base that includes the regime change (the three ~1.4 Sundays of Sep/Oct are down-weighted against 0.958 and 1.0825).
3. **Its whole-week totals were good.** It adopted **470** cases and **233** deaths for w/e 11-08; realised **458** and **228** — errors **+2.6%** and **+2.2%**, down from +6.6% / +10.0% the round before. The structural fix of computing m, m_d and r Sunday-free on matched Mon–Sat windows is working. **Change: kept**, and used again throughout §3.
4. **Its publication branch was right for the fifth time, and this time cleanly.** It put 0.94 on an 11-08 SitRep existing; the row is in the series at a *normal* size (Sunday ratio 1.08), unlike the partial 11-01. **Change:** branch weight raised to **0.95/0.05**.
5. **Its "11-02 will heal" reading was half right.** It treated the missing 11-02 row as a publication-timing displacement with nothing lost. The bookings confirm nothing was lost (the series ran smoothly at 458 then 386 on matched windows, with no compensating spike), **but the row itself never appeared — 15 days on.** **Change:** row-level loss is now demonstrated, which is why the residual ratio stays at 0.92 rather than tightening despite point 1's stronger self-healing evidence.
6. **Its isolation-stock sub-method held for the second time.** It estimated the w/e 11-08 mean at 1017.6; realised **1014.86** (0.27% error). Its Sunday 11-08 estimate was 985 vs realised 966 (2.0% over). **Change: none** to the method; but see point 7 for the input's new fragility.
7. **The case-pipeline reading flipped sign for the fourth consecutive week, and this time violently.** It adopted m = 6.85 on R = 15.161; recomputed on realised data that week's R was **15.511** (2.3% short, a small error). This week R = **19.167**, +23.6%, driven entirely by a 23.5% jump in the isolation stock. **Change:** m 6.85 → **7.55**, passing through only ~43% of the R signal, because §3.2's three outflow channels (deaths +8.6%, recovered +24%, pending-outcome share down) say the surge is inflow-driven detection scale-up, not a jam — and because the stock series itself has become erratic (651 → 1681 in five days), making its weekly mean a noisier input than in any prior round.
8. **Its deaths call was in the wrong direction — but so was the one before it, in the opposite direction.** It lengthened m_d 9.80 → 10.45 on the reading that the 10-25 attribution pulse had fully cleared and the death delay was lengthening. The incremental-CFR ratio then jumped back from 1.022 to **1.10–1.13** and deaths bookings rose **8.6%** on matched 6-day windows: deaths caught up. Over three rounds I have now shortened m_d twice (wrong), then lengthened it once (wrong) — the signature of chasing weekly noise. **Change: hold m_d essentially flat at 10.40** and express the uncertainty through a wider interval (0.68×–1.57×) instead of through the point. The gap narrows to **2.85 d**, which is the consequence of the CFR signal rather than an independent judgement.
9. **Its r = 0.97 held up well.** Realised Sunday-free booked ratio 0.9948; trailing-7 matched ratio 0.972. **Change:** raised to **1.00** on the inflow surge and the delay-lengthening correction to bookings; note this makes the cohort weights uniform (w_i = 1, Σw = 7), which simplifies §4 but is not why it was chosen.
10. **Its interval widening was right and is repeated.** It reversed the previous round's premature narrowing after the routes re-diverged to 6%/10%. They have now diverged to **33%/31%**. **Change:** widened again — cases h0 width 0.162 → **0.180**, deaths 0.141 → **0.153**.
11. **Its implied-count trickle arithmetic held up.** It put the cases backfill trickle at 53.0/day; recomputed on realised data (booked 458, true ≈ 475, its h0 0.794 ⇒ on-time 98) it was **51.4/day**, a 3% over-statement traceable to point 2.

**Changes made as a result.** (i) Sunday shades 1.25/1.10 → **1.10/0.95** on a last-three base; (ii) m 6.85 → **7.55**, passing through ~43% of the R signal rather than all of it; (iii) m_d **held at 10.40** (from 10.45) with the interval widened instead, gap 3.60 → **2.85 d**; (iv) r 0.97 → **1.00**, cohort weights uniform; (v) cases asymptote 0.964 → **0.966**, residual 0.042 → **0.044** at an unchanged 0.92 ratio; (vi) deaths asymptote 0.938 → **0.940**, residual multiple 1.85× → **1.80×** (0.078 → 0.079); (vii) branch 0.94 → **0.95**; (viii) both metrics' intervals **widened again**; (ix) batch allowance on deaths `late_+2` enlarged (90 → 100 dumpless days); (x) the 11-02 hole reclassified from "displacement that will heal" to "cases displaced, row permanently absent", which caps the residual ratio.

---

## 7. Implied late counts (context only — not forecasts) and uncertainties

**Cohort size.** With a stationary curve, a week's booked total ≈ true total × asymptote. *Cases, direct route:* 458/0.966 = **474.1**. *Propagated route:* w/e 11-08 booked 458 at last run's asymptote 0.964 ⇒ true ≈ 475.1; × r = 1.00 ⇒ **475.1**. The two routes agree to within 0.2%. Adopt **≈ 475 true cases** in 11-09…11-15 (roughly 405–550).
*Deaths, direct:* 247/0.940 = **262.8**; *propagated:* 228/0.938 = 243.1 × 1.00 = **243.1**. These disagree by 8% — precisely because deaths bookings jumped this week (228 → 247), which is the §3.5 catch-up signal showing up in the count arithmetic too. Adopt the midpoint **≈ 253** (roughly 210–305), and note the disagreement rather than hiding it.
**Implied arrivals (medians × cohort).** Cases — not yet reported at 11-15 ≈ **387**; arriving in week +1 ≈ 209, +2 ≈ 111, +3 ≈ 34, +4 ≈ 12; still outstanding after four weeks ≈ **21**. Deaths — ≈ **220** outstanding at 11-15; +1 ≈ 89, +2 ≈ 69, +3 ≈ 30, +4 ≈ 12; ≈ **20** after four weeks.
**Trickle check.** On-time bookings from the current cohort = (1 − 0.815) × 475 = **88** cases, so of the ≈ **458** booked during 11-09…11-15, ≈ **370 (81%) were late reports for earlier cohorts** = **52.9/day**. The same statistic for w/e 11-08 recomputed on realised data (booked 458, true ≈ 475, prior h0 0.794 ⇒ on-time 98) is 360/7 = **51.4/day**. The case backfill stream is **flat (+2.9%)** — a steady-state pipeline whose queue is deepening from the inflow side, not from a stalled outflow.
For deaths: on-time = (1 − 0.871) × 253 = **33**, so of ≈ 247 booked, ≈ **214 (87%)** were late reports for earlier cohorts = **30.6/day**, against (228 booked, true ≈ 243, prior h0 0.871 ⇒ on-time 31) 197/7 = **28.1/day** for w/e 11-08 — **+8.9%**. The death backfill stream accelerated, exactly consistent with the rising incremental-CFR ratio.

**What the permitted evidence does not let me assess.**
(i) **Onset-vs-report gap is never observed** — no line list, no onset curve, no date-of-death field. It is inferred only through the stock/throughput residence proxy, which is an upper bound and, for deaths, borrows a case-side stock, so R_d is contaminated by exactly the inflow surge that makes this week's reading hard to interpret (§3.5).
(ii) **Attribution timing cannot be separated from true mortality.** The incremental-CFR ratio's reversal (1.022 → 1.10–1.13) on a near-flat crude CFR reads as a restarted attribution catch-up, but a genuine rise in mortality would look identical in these aggregates. A date-of-death field would settle it; there is none, so the deaths intervals stay the wider of the two in relative terms and the m_d point was held rather than moved.
(iii) **Testing scale-up cannot be assessed directly — and it is the dominant confounder this round.** No test-count, lab-capacity or turnaround series exists in the repo. I infer "inflow-driven surge" from the stock/throughput/outcome triangulation in §3.2, but I cannot separate "a longer queue because far more people are being tested" from "a longer queue because processing slowed", and the two imply very different delay curves. That is why the cases m interval spans **5.30–11.30 d** and why I passed only ~43% of the R signal into m.
(iv) **Insecure-zone / geographic drag cannot be assessed** — no health-zone or access indicator, so the +3/+4 mass rests only on aggregate curve shape and the 100-dumpless-day count.
(v) **The investigation queue is invisible** — `national_cumulative_suspected_cases` and `national_suspected_cases_under_investigation` frozen at 08-04 (**105 days**), `national_cumulative_suspected_deaths` at 07-11 (**129 days**). The suspects-in-isolation stock is the only window onto pending confirmations, and this week it behaved erratically.
(vi) **Final-day and gap fragility — improved this round.** The 11-15 figure is extrapolated, not observed, and last round's analogous extrapolation missed by 15.4%/16.5%; that is why every structural input (m, m_d, r) is computed Sunday-free, and the §3.2 incremental-CFR signal is reported both ways (1.102 extrapolated, 1.133 on observed days only). Unlike last round, **the anchor row 11-14 is mirror-sourced and cross-checked**, not fallback-only. The 11-02 row remains absent entirely, so one earlier cohort day's split is unobservable even in bookings.
(vii) **One methodological approximation** is flagged in §5: the per-quantile anchor values are an earlier run's exactly-computed family table shifted by a constant Δ, rather than nineteen fresh full-table evaluations, with two slope segments (cases 9.80→11.80, deaths 14.80→17.80) extrapolated to cover the wider tails. Δ is pinned to my own exact median computation, so the median row is exact; the far tails carry a small approximation error (≲0.005), far inside the quoted intervals.

**Self-check.** All fractions ∈ [0,1]; 18 rows plus a header matching the required schema exactly; per metric the identities hold exactly on the underlying scenario paths and, for the medians, exactly as shown in §4 (cases 0.441+0.233+0.072+0.025 = 0.771, +0.044 = 0.815 = h0; deaths 0.351+0.274+0.120+0.047 = 0.792, +0.079 = 0.871 = h0); `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level (verified column by column — cases p05 0.714/0.220/0.078/0.032/0.008, p10 0.741/0.258/0.091/0.039/0.013, p25 0.784/0.318/0.111/0.049/0.024, p50 0.815/0.374/0.141/0.069/0.044, p75 0.848/0.442/0.184/0.094/0.069, p90 0.878/0.523/0.247/0.124/0.095, p95 0.894/0.573/0.294/0.145/0.113; deaths p05 0.783/0.338/0.130/0.059/0.024, p25 0.838/0.452/0.194/0.093/0.050, p50 0.871/0.520/0.246/0.126/0.079, p75 0.903/0.602/0.325/0.180/0.121, p95 0.936/0.709/0.462/0.293/0.199); all 19 quantile columns ascending in every row; every CSV value traceable to the §3 curves, the §5 ladder and the §5 offsets; every current-outbreak figure traced to `DRC_numerical_data_daily.csv`, its metadata, or `outdated_INSP_reports.csv`.
