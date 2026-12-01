# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-12-01 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, delay-distribution shape, bin widths, dependence assumption) are flagged as
**structural priors**.

**Headline: the four-week case decline has ended. The DRC reported-confirmed case curve has turned up for
two consecutive weeks (442 → 454 → 480), and the standing suspect stock that drove last week's alarm has
drained by 37%, which is where part of the rise came from. Deaths are flat-to-up (239 → 239 → 250) and the
marginal CFR has fallen back from ~0.545 to ~0.521.**

For the first time in the run series the **anchor is a Sunday (2026-11-29)** and the series is complete to
it. There is **no weekend-completion estimate anywhere in this file**, the **+1 horizon is an exact 7-day
week** (not an 8–9-day bridge), and the **late-reporting cohort week is 7 of 7 days observed**. Three of
the four largest error sources of the last five runs are structurally absent this week.

**Headline numbers.** Anchor 2026-11-29: **12366 confirmed cases, 6082 confirmed deaths**. Adopted
weekly-level base "now" = **468 cases / 245 deaths** (shaded ~2.5% / ~2.0% below the observed w/e 11-29 of
480 / 250 for backlog pull-forward — §3.2). Adopted path **−0.65%/week** on both metrics (last run
−1.28%/week), landing +4 weekly new at **456 cases / 237 deaths** and +4 cumulative at **14211 / 7043**.

---

## 0. Prior-round score (2026-11-24 run, anchor 2026-11-20 = 11762 / 5775)

That run's **+1 horizon was 2026-11-29 — this run's anchor**, so it scores exactly, with no estimated days.

| metric | prior +1 median | **realised** | vs median | σ_up used | z | percentile |
|---|---|---|---|---|---|---|
| cases, +1 new | 557 | **604** (12366 − 11762) | **+8.4%** | 0.1950 | +0.416 | **≈ 66.1st** |
| deaths, +1 new | 298 | **307** (6082 − 5775) | **+3.0%** | 0.2250 | +0.132 | **≈ 55.3rd** |

Arithmetic: cases ln(604/557) = ln(1.084381) = 0.081021; /0.1950 = 0.4155 → Φ ≈ 0.661.
Deaths ln(307/298) = ln(1.030201) = 0.029754; /0.2250 = 0.1322 → Φ ≈ 0.553.

| other scorable item | prior estimate | realised | error |
|---|---|---|---|
| w/e 2026-11-22 case level | 447 (330 obs + 117 est) | **454** | **−1.5% too low** |
| w/e 2026-11-22 death level | 243 (182 obs + 61 est) | **239** | **+1.7% too high** |
| (Sat+Sun) ÷ Mon–Fri mean, cases | adopted **1.80** | **1.879** (124/66.0) | too low |
| (Sat+Sun) ÷ Mon–Fri mean, deaths | adopted **1.76** | **1.566** (57/36.4) | too high |

**Run record:** over, over, UNDER, under, UNDER, (cases on / deaths badly under), BOTH ON TARGET, both
under, cases dead-on / deaths mildly over, both mildly under, **now BOTH OVER (cases 66th pct, deaths 55th
pct)**. Eleven rounds, no +1 miss outside lo20–hi20: the central band is correctly sized, but the sign of
the error flips — the signature of a level series oscillating around a slowly-moving trend.

**The three-round weekend-overshoot bias is broken, and reversed for cases** (1.35 vs 0.958; 1.12 vs 1.082;
1.10 vs 0.871; then 1.80 vs **1.879**). The shade applied for that bias is therefore **retired**, not
extended — it accounts for roughly half the 8.4% case miss. The statistic is moot this run anyway: the
anchor is a Sunday.

**What changed as a result.**
1. *Case path flattened hard*, −1.28%/wk → **−0.65%/wk**: the prior median was 8.4% low, the Sunday series
   has risen two weeks running, and the 7/8-point fits (−0.66 / −0.69%/wk) are the only medium-run fits the
   short-run data no longer contradict.
2. *The base is NOT taken to the observed 480.* The suspect-in-isolation Mon–Fri mean fell 1864.6 →
   **1168.8** (−37.3%) in the same week the Mon–Fri case block rose 330 → **368** (+11.5%) — a
   backlog-clearance signature. Base shaded to **468** (§3.2).
3. *σ ladder narrowed at every cell* (+1 cases 0.165/0.195 → **0.135/0.155**): the +1 window is a clean
   7-day week with zero estimated days; the suspect overhang that justified last run's raised σ_up has
   drained; and the sd of the last eight weekly log-ratios has collapsed to **0.0510** (from 0.1298) as the
   September trough-rebound left the window.
4. *Death marginal-CFR cut* 0.532→0.515 to **0.521→0.515**: the three reads that pushed it up last run
   (0.5407 / 0.5448 / 0.5515) reverted to 0.5208 / 0.5213 / 0.5245.
5. *Turning points shift regime.* The adopted case path now sits **above** the 0.7%/wk continued-trend
   boundary at every horizon — the median path is a **plateau**. `any_substantial_change` rises from
   ~0.40–0.46 to **0.52–0.67**.
6. *Case underreporting improves back*, reporting rate 0.432 → **0.444**: the driver of last run's cut (the
   +58% suspect-stock jump) has fully reversed.
7. *Late reporting re-specified.* Last run's cases `still_unreported_+4` median of 0.592 implies 59% of the
   cohort still outstanding after four weeks, which only makes sense if never-reported cases sit in the
   denominator — the spec assigns those to §6. This run uses the **eventually-confirmed cohort** as the
   denominator, so `still_unreported_+4` is **0.019** (cases) / **0.025** (deaths). Largest methodological
   change in the file; see §7.
8. *Spillover raised ×1.014–1.054* (last run ×0.92), reversing eight weeks of decline: post-cutoff
   four-week case exposure rises 1663 → **~1762** while the neighbour case-free base grows only one week.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-11-29** (last data line 192). Monotone wherever populated. Every date 2026-11-03 → 2026-11-29 carries non-blank cases, deaths, recovered and isolation — **no gap in the last 27 days**. The three `national_cumulative_suspected_*` / `under_investigation` columns are empty throughout the recent window |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard, snapshots 2026-07-21 and **2026-07-28**, identical on every case field: cum cases **20**, cum deaths **2**, recoveries 18, **imported 15, local 5**, contacts listed 831 / completed-21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 2482 → 3525. No change in 18 weeks |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases in this outbreak; last non-zero day **2026-06-21** (cumulative 20), zeros thereafter |
| `data/processed/outdated_INSP_reports.csv` | Logged SitRep supersessions; unchanged, newest 2026-10-05 |
| `reasoning/2026-11-24_all-forecast.md`, `forecasts/all/*/2026-11-24.csv` | Prior companion round — used as a prior, scored in §0, corrected in §7. **Not copied.** Earlier rounds consulted for the run record only |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are **never** added to the target.
There are no WHO or aggregator series in the repo, so no cross-source disagreement can arise; the DRC
series is the sole reference for every count in all five CSVs.

**Interpolations required: NONE.** First run in the series with zero estimated days. Every number in §3 is
a difference of two published cumulative values.

**Safety scope.** Only population-level surveillance aggregates (counts, rates, reporting completeness,
delays) and published epidemiological summaries are used. No laboratory, diagnostic, clinical-management,
sample-handling or pathogen-handling material is used, retrieved, restated or reconstructed from any
source. Where a source mixes such material with public-health context, only the high-level epidemiological
aggregate is used. Nothing here is operational guidance.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-12-01**; information cutoff **2026-12-01T06:00Z**. Check: 2026-01-01 =
  Thursday, not a leap year, days through November = 334. doy(12-01) = 335; (335−1) mod 7 = 334 − 329 = 5
  → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(11-29) = 333; (333−1) mod 7 = 332 − 329 = 3 → Thu + 3 = **Sunday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-11-29** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series. **Anchor: 12366 cases, 6082 deaths.**

| horizon | horizon_date | days_from_anchor | interval | length |
|---|---|---|---|---|
| +1 | 2026-12-06 | **7** | 11-30 → 12-06 | 7 d |
| +2 | 2026-12-13 | **14** | 12-07 → 12-13 | 7 d |
| +3 | 2026-12-20 | **21** | 12-14 → 12-20 | 7 d |
| +4 | 2026-12-27 | **28** | 12-21 → 12-27 | 7 d |

  doy: 340, 347, 354, 361; (d−1) mod 7 = 3 each → all Sundays ✔. 340−333=7, 347−333=14, 354−333=21,
  361−333=28 ✔.
- `current_week_ending` = **2026-11-29** (= anchor). Cohort week Mon 11-23 → Sun 11-29, **7/7 observed**.
  Its +1…+4 end 12-06, 12-13, 12-20, 12-27 = `horizon_date` at the same +k ✔.
- **Neighbour set:** Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan,
  Tanzania, **Uganda**, Zambia, plus `ANY_NEIGHBOUR`. Countries with only isolated imported or medevac
  cases and no DRC land border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is in any median**. The August peak,
  September trough, seven-week plateau, four-week autumn decline and current two-week upturn are
  attributed to non-pharmaceutical response (case finding, isolation, safe burial), chain depletion and
  reporting-pipeline dynamics; the repo gives no measure of response intensity, so any effect size is
  inferred only from the trajectories — stated as a limitation. There is no in-repo evidence either way
  about a new intervention starting in-window; that possibility is carried in the **lower tail** of §3.3,
  not the median.

---

## 3. Deliverable 1 — Numbers (`forecasts/all/numbers/2026-12-01.csv`)

### 3.1 The series

**Sunday-to-Sunday weekly differences of the published cumulatives** (every row published; no estimates):

| week ending | cum cases | new cases | cum deaths | new deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-09-06 | 6686 | 586 | 3226 | 276 | 0.471 |
| 2026-09-27 | 8116 | **383 ← trough** | 3924 | **192 ← trough** | 0.501 |
| 2026-10-04 | 8603 | 487 | 4148 | 224 | 0.460 |
| 2026-10-11 | 9066 | 463 | 4381 | 233 | 0.503 |
| 2026-10-18 | 9552 | 486 | 4602 | 221 | 0.455 |
| 2026-10-25 | 10060 | 508 | 4887 | 285 | 0.561 |
| 2026-11-01 | 10532 | 472 | 5126 | 239 | 0.506 |
| 2026-11-08 | 10990 | 458 | 5354 | 228 | 0.498 |
| 2026-11-15 | 11432 | 442 | 5593 | 239 | 0.541 |
| 2026-11-22 | 11886 | **454** | 5832 | **239** | 0.526 |
| **2026-11-29** | **12366** | **480** | **6082** | **250** | **0.521** |

Daily increments, cases, 11-23…11-29: **69, 66, 68, 87, 78, 64, 48** (Σ = 480 ✔).
Daily increments, deaths: **35, 37, 39, 35, 47, 31, 26** (Σ = 250 ✔).
Mon–Fri blocks: cases 326, **330**, **368** (last step **+11.5%**); deaths 178, **182**, **193** (**+6.0%**).
Rolling-7 case windows 11-23…11-29: 451, 408, 409, 453, 492, 497, **480**; the three clean of the 11-17
batch (492, 497, 480) bracket the anchor week. Rolling-7 deaths: 237, 226, 228, 226, 250, 246, **250**.

**Log-linear fits on the Sunday weekly series** (%/week, last point = 480 / 250):

| points | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|
| cases | **+2.37** | +0.15 | −1.78 | −1.45 | **−0.66** | **−0.69** | +0.94 |
| deaths | +2.28 | +2.80 | +1.38 | −1.99 | −0.10 | +0.26 | +0.67 |

Worked: cases 3-pt (458, 442, 480) slope = (ln480 − ln458)/2 = (6.173786 − 6.126869)/2 = 0.023459 →
**+2.37%/wk**. Cases 7-pt (x = −3…3, Σx² = 28): Σxy = 3(ln480 − ln463) + 2(ln442 − ln486) + 1(ln458 −
ln508) = 3(0.036059) + 2(−0.094898) + (−0.103612) = −0.185231; /28 = −0.0066154 → **−0.66%/wk**.
Deaths 6-pt (Σx² = 17.5): Σxy = 2.5(ln250 − ln285) + 0.5(ln228 − ln239) = 2.5(−0.131028) + 0.5(−0.047118)
= −0.351129; /17.5 = −0.0200645 → **−1.99%/wk**.

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 1.048 / 1.003 / 0.965 / 0.971 / 0.987 / 0.986 / 1.019 → **range 0.965–1.048, central ≈ 1.00**;
deaths 1.047 / 1.058 / 1.028 / 0.961 / 0.998 / 1.005 / 1.014 → **range 0.96–1.06, central ≈ 1.01**.
Both metrics now read **Rt ≈ 1** — a plateau, not a decline. This is the headline change of the run.

**Counterweights that shape the bands.**
(a) *Is the two-week rise real?* Partly. The Mon–Fri block rose 11.5% and the daily increments
    (69/66/68/87/78) are above the prior week's — but the suspect-in-isolation Mon–Fri mean fell 1864.6 →
    1168.8, back to the October baseline of ~1000–1050. The spike days 11-18…11-22 (1722, 2079, 2036,
    2208, 2124) cleared into the week to 11-29. Excess stock above baseline fell ~845 → ~149, i.e. ~696
    cleared; at a plausible 5–10% confirmation yield that is **35–70 extra confirmations**, bracketing the
    whole week-on-week rise of +26 and the Mon–Fri rise of +38. The base is therefore shaded below 480.
(b) *Active pool* (cases − deaths − recovered) at Sundays: 2572 (11-01), 2685, 2730, 2772, **2863**
    (11-29); weekly change +113, +45, +42, **+91**. Growth re-accelerated — consistent with Rt ≈ 1.
(c) *Recoveries decelerated*: 3282 → 3421 = **139/week** (19.9/day) against 173 the week before (24.7/day).
    Death share of resolved outcomes 250/(250+139) = **0.643**, up from 0.580. Adverse; it argues the
    reservoir is **not** being drawn down this week, and is the main reason σ_dn is not cut further.
(d) *Investigation queue / suspected-case columns* — blank throughout the recent window; **cannot assess**.
(e) *Publication reliability* is at its best of the series: Sunday anchor, zero-day lag to week end, no
    gaps, no new supersession.

**Read adopted:** reported confirmed cases peaked at 640 (w/e 08-16), troughed at 383 (09-27), held a
seven-week plateau at ~463–508, fell four weeks to 442, and have now risen two weeks to **480**
(Rt ≈ 1.00). Reported confirmed deaths peaked at 367, troughed at 192, spiked to 285, and are now level-
to-up at **250** (Rt ≈ 1.01), with the marginal CFR back at ~0.521. No pharmaceutical effect invoked.

### 3.2 Central paths

**Cases.** Fitted values one step beyond each fit, at w/e 12-06, computed as exp[mean(ln y) + slope ×
(x_last + 1)]: 4-pt **464.5**, 5-pt **446.8**, 6-pt **450.3**, 7-pt **460.0**, 8-pt **459.5**, 9-pt
**485.2**; mean = 2766.3/6 = **461.1**.
Worked (7-pt): mean(ln y) = 43.10336/7 = 6.157623; slope −0.0066154; x = 4 → ln = 6.157623 − 0.026462 =
6.131161 → 480 × exp(6.131161 − 6.173786) = 480 × 0.958271 = **460.0**.

Base = 0.40 × 480 (observed w/e 11-29) + 0.30 × 461.1 (fit-mean) + 0.30 × 467 (two-week mean 454/480)
= 192.0 + 138.33 + 140.10 = **470.4**, then a **−0.5% backlog-clearance shade** (counterweight (a)) →
470.4 × 0.995 = 468.0. **Adopted base 468.** The three inputs bracket it within ±2.6%.

Weekly ratios **0.995, 0.994, 0.993, 0.992** — a shallow, slightly-steepening decline.
Net 0.995 × 0.994 × 0.993 × 0.992 = **0.974250**; ln/4 = −0.026087/4 = −0.0065218 → **−0.65%/week**. That
sits on the 7/8-point fits (−0.66 / −0.69%/wk), the only medium-run fits consistent with the two-week
upturn. The 3/4-point fits (+2.37 / +0.15%/wk) are discounted because the latest point is backlog-inflated
(counterweight (a)); the 5/6-point fits (−1.78 / −1.45%/wk) are discounted because they are anchored on
the 10-25 spike; the 9-point (+0.94%/wk) is anchored on the 09-27 trough.

| w/e | weekly case level | derivation |
|---|---|---|
| 2026-11-29 | 468 (base) | 480 observed, shaded 2.5% |
| 2026-12-06 | **466** | 468 × 0.995 = 465.66 |
| 2026-12-13 | **463** | 465.66 × 0.994 = 462.87 |
| 2026-12-20 | **460** | 462.87 × 0.993 = 459.63 |
| 2026-12-27 | **456** | 459.63 × 0.992 = 455.95 |

- **+1 `new` (7 days) = 466**; +2 **463**; +3 **460**; +4 **456**.
- Cumulative: 12366 + 466 = **12832**; +463 = **13295**; +460 = **13755**; +456 = **14211**.
  Σ new = 1845 = 14211 − 12366 ✔.
- Daily sanity: 1845/28 = **65.9/day** vs the anchor week's 480/7 = 68.6/day (−3.9%); mean horizon level
  461.25 vs base 468 = −1.44%, against −0.65%/wk × 2.5 weeks = −1.63% ✔.

**Deaths — two routes, weighting unchanged (0.40 A / 0.60 B).**
*Route A (marginal CFR on the case path).* Observed same-interval CFR: 0.561 (10-25), 0.506, 0.498, 0.541,
0.526, **0.521** (11-29). Four-week robust (11-08…11-29) = 956/1834 = **0.5213**; eight-week (10-11…11-29)
= 1934/3763 = **0.5139**; latest Mon–Fri 193/368 = **0.5245**; anchor week 250/480 = **0.5208**. Adopted
glide **0.521, 0.519, 0.517, 0.515** — starting at the tight four-week/anchor consensus and decaying
toward, but not to, the eight-week base.
→ 0.521 × 466 = **242.8**; 0.519 × 463 = **240.3**; 0.517 × 460 = **237.8**; 0.515 × 456 = **234.8**.
*Route B (direct death trend).* Fitted at w/e 12-06: 4-pt **256.0**, 5-pt **248.9**, 6-pt **229.3**, 7-pt
**241.3**, 8-pt **243.9**, 9-pt **247.3**; mean = 1466.7/6 = **244.45**.
Base = 0.40 × 250 + 0.30 × 244.45 + 0.30 × 244.5 (two-week mean) = 100 + 73.335 + 73.35 = 246.7, × 0.995
shade = 245.4 → **adopted base 245**. Same weekly ratios → **243.8, 242.3, 240.6, 238.7**.
*Adopted = 0.40 A + 0.60 B:*
+1: 97.12 + 146.28 = 243.40 → **243**; +2: 96.12 + 145.39 = 241.51 → **242**;
+3: 95.12 + 144.37 = 239.49 → **239**; +4: 93.92 + 143.21 = 237.13 → **237**.

- **+1 `new` = 243**; +2 **242**; +3 **239**; +4 **237**.
- Cumulative: 6082 + 243 = **6325**; +242 = **6567**; +239 = **6806**; +237 = **7043**.
  Σ new = **961** = 7043 − 6082 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **6082/12366 = 49.18%**, against 49.07% at 11-22 and 49.11%
  at 11-20 → drift **+0.11 pp/week**, down from +0.22 pp last week.
- Forecast cumulative CFR: 6325/12832 = **49.29%** → 49.40% → 49.48% → **49.56%**; drift **+0.095
  pp/week**, just inside the observed +0.11.
- Forecast marginal CFR on cumulative increments: 243/466 = **0.5215**; 485/929 = **0.5221**; 724/1389 =
  **0.5212**; 961/1845 = **0.5209** — all inside the observed same-interval range 0.455–0.561, essentially
  **at** the four-week base 0.5213, 0.7 pp above the eight-week base, and far below the outcome-split
  ceiling 6082/(6082+3421) = **64.00%**. The base ratio is 245/468 = **0.5235**, bracketed by the three
  recent truncation-free reads (0.5208, 0.5213, 0.5245). *This is the most consequential death judgement:*
  holding the eight-week 0.5139 would put +4 weekly deaths at ~234 (≈ lo20); holding last run's 0.532 would
  put it at ~242 (≈ hi20).

### 3.3 Intervals — construction, and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z), with **σ_up > σ_dn** (mild right skew) because the counting process is
bounded below by zero and batch releases are a demonstrated mechanism (11-17, +109).
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253,
45th −0.126, 50th 0, mirrored above. lo90/hi90 = 5th/95th … lo10/hi10 = 45th/55th.

*Empirical calibration.* Sample sd of the last eight weekly case log-ratios (10-04→11-29: −0.050539,
+0.048483, +0.044273, −0.073502, −0.030110, −0.035559, +0.026788, +0.055689; mean −0.0018096) is
Σdev² = 0.0182312 over 7 d.f. → **0.05103** — the lowest of the outbreak, because the September
trough-rebound ratio (+0.2403) has left the window. The 13-ratio sd including September is ≈ 0.12. The
adopted +1 σ_dn of 0.135 therefore sits between the plateau-regime noise (0.051) and the full-history
noise (0.12), the extra being level/parameter uncertainty.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1350 / 0.1550 | 0.1750 / 0.2000 | 0.2050 / 0.2350 | 0.2300 / 0.2650 |
| cases, weekly `new` | (= +1 increment) | 0.1850 / 0.2100 | 0.2200 / 0.2500 | 0.2500 / 0.2850 |
| deaths, cumulative increment | 0.1600 / 0.1850 | 0.2050 / 0.2350 | 0.2400 / 0.2750 | 0.2700 / 0.3100 |
| deaths, weekly `new` | (= +1 increment) | 0.2200 / 0.2500 | 0.2600 / 0.2950 | 0.2950 / 0.3350 |

(Every cell is **narrower** than last run, by 0.02–0.03. Three reasons, all specific to this week: the +1
window is an exact 7-day week with zero estimated days instead of a 9-day bridge containing two; the
standing suspect overhang that justified last run's σ_up uplift has drained 37%; and the realised
plateau-regime sd has fallen to 0.051. The skew is also reduced, σ_up − σ_dn = 0.020–0.040 against
0.030–0.045 last run, for the same suspect-stock reason.)

Worked (cases +1, median 466): lo90 = 466 × exp(−1.645 × 0.1350) = 466 × exp(−0.222075) = 466 × 0.800862 =
373.2 → **373**; hi90 = 466 × exp(1.645 × 0.1550) = 466 × 1.290433 = 601.3 → **601**;
lo50 = 466 × exp(−0.674 × 0.1350) = 466 × 0.913028 = 425.5 → **425**;
hi50 = 466 × exp(0.674 × 0.1550) = 466 × 1.110125 = 517.3 → **517**.
Cumulative = 12366 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(12366 + 373 = 12739 … 12366 + 601 = 12967).
Worked (deaths +3 cumulative increment, median 724): lo90 = 724 × exp(−1.645 × 0.2400) = 724 × 0.673815 =
487.9 → 488 → cumulative 6082 + 488 = **6570**; hi90 = 724 × exp(1.645 × 0.2750) = 724 × 1.572042 = 1138.2
→ 1138 → **7220**.

**Why the widths move as they do.**
1. *Cumulative increments widen with horizon* (cases 90% band −19.9/+29.0% at +1 → −31.5/+54.6% at +4):
   trend uncertainty compounds over four steps.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new
   −33.8/+59.9% vs +4 increment −31.5/+54.6%): one week is noisier than a four-week aggregate in which
   oscillation partly averages out. Successive four-week case sums (1926, 1895, 1880, **1834**) differ by
   ≤5% while single weeks have moved ±27%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.025–0.045): roughly half the counts,
   hence more Poisson noise; a lumpier retrospective-confirmation arrival process; a demonstrated 29%
   single-week excursion (10-25 → 11-01) in the sample.
4. *The +1 band is the narrowest of the run series* in relative terms, for the calendar reason above.

Daily sanity: +4 case cumulative-increment lo90 1264 / 28 days = **45.1/day** (−34% on the current
68.6/day, i.e. a sustained ≈−10%/week slide — the room left for an intervention or chain depletion the repo
does not record) and hi90 2853 = **101.9/day** (+49%). +4 weekly-new hi90 **729** is 14% above the all-time
weekly peak of 640 — ~5% mass on a frank resurgence past August, appropriate with Rt ≈ 1.00 and a
re-accelerating active pool.

**Monotonicity (verified column by column).** Case cumulative increments: lo90 466/929/1389/1845-scaled →
373/697/991/1264; lo50 425/826/1210/1580; median 466/929/1389/1845; hi50 517/1063/1627/2206; hi90
601/1291/2044/2853. Deaths: lo90 187/346/488/616; lo50 218/422/616/801; median 243/485/724/961; hi50
275/568/871/1184; hi90 329/714/1138/1600. Cumulative levels therefore exceed the anchor and are
non-decreasing at all 19 quantile levels ✔. All values non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points (`forecasts/all/turning_points/2026-12-01.csv`)

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). Regimes are defined on the new-case and
new-death curves, never on the cumulative series, and each metric is read from its own series.

### 4.1 Current dynamics

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 11-29, 7/7 observed) | **480** (base 468) | **250** (base 245) |
| previous two weeks | 442 → **454** → 480 | 239 → **239** → 250 |
| two-week log-growth | ln(480/442)/2 = **+4.21%/wk** | ln(250/239)/2 = **+2.25%/wk** |
| Mon–Fri 5-day block, last step | 330 → **368** (**+11.5%**) | 182 → **193** (**+6.0%**) |
| rolling-7 window, 11-22 → 11-29 | 454 → **480** (+5.7%) | 239 → **250** (+4.6%) |
| Sunday-weekly 3/4/5/6/7/8/9-pt slopes | **+2.4** / +0.1 / −1.8 / −1.5 / **−0.7** / **−0.7** / +0.9 %/wk | +2.3 / +2.8 / +1.4 / **−2.0** / −0.1 / +0.3 / +0.7 %/wk |
| peak-to-now (15 wk, from w/e 08-16) | 468/640 → **−2.07%/wk** | 245/367 → **−2.66%/wk** |
| trough-to-now (9 wk, from w/e 09-27) | 468/383 → **+2.25%/wk** | 245/192 → **+2.74%/wk** |
| Rt proxy = exp(2·slope) | **0.965 – 1.048**, central **1.00** | **0.96 – 1.06**, central **1.01** |
| latest-direction read | **up (+4.2%/wk over two weeks)** | **up (+2.3%/wk over two weeks)** |
| reporting artefact in the block? | **material** — ~35–70 of the week's confirmations are plausibly backlog from the drained suspect stock | moderate — same mechanism, smaller amplitude (deaths rose only +4.6%) |

Both metrics now point the same way, up, for the first time since early October.

`continued_trend` keeps the convention held for the last ten runs: **"the established medium-run regime
persists"** — the shallow post-peak decline that has governed each reported series since 2026-08-16 (cases
−2.07%/wk, deaths −2.66%/wk over 15 weeks), i.e. a net change per week between the `peak_decline` boundary
and −0.7%/week. **The convention is held unchanged so the files stay comparable, and holding it is what
produces this run's headline shift**: the adopted case path (−0.65%/wk) now falls *shallower* than the
−0.7%/wk boundary, so the **median path classifies as `plateau`, not `continued_trend`**, at every horizon
(net ratios 0.9957, 0.9893, 0.9829, 0.9744 against CT/PL boundaries 0.9930, 0.9860, 0.9791, 0.9723). The
same is true for deaths. That is the correct label under the task's own definition — "plateau (net
near-zero change)" — a −2.6% move over four weeks is near-zero. If the convention were instead re-centred
on the *current* flat regime, CT and PL would swap labels; this sensitivity is flagged rather than acted on.

### 4.2 Bins, and the probabilities read off the Numbers distribution

"Now" = the §3.2 projection base (**cases 468, deaths 245**), not the raw observed 480/250, so the bins and
the Numbers medians share one origin.

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141761 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Both held: the steepest new three-week
  candidates (cases 508 → 442 = 0.9547/wk; deaths 285 → 239 = 0.9430/wk) are far shallower.
- **`continued_trend` / `plateau` boundary = 0.993^k** (held): a net decline shallower than 0.7%/week
  counts as the decline having stopped.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural prior,
  held): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 406.2 | 406.2–464.7 | 464.7–491.4 | 491.4 | 217.1 | 217.1–243.3 | 243.3–257.3 | 257.3 |
| +2 | 352.6 | 352.6–461.5 | 461.5–510.1 | 510.1 | 192.3 | 192.3–241.6 | 241.6–267.1 | 267.1 |
| +3 | 306.1 | 306.1–458.2 | 458.2–524.2 | 524.2 | 170.4 | 170.4–239.9 | 239.9–274.4 | 274.4 |
| +4 | 265.7 | 265.7–455.0 | 455.0–538.2 | 538.2 | 151.0 | 151.0–238.2 | 238.2–281.8 | 281.8 |

(468 × 0.868/0.753424/0.653972/0.567648 = 406.2/352.6/306.1/265.7; 468 × 0.993^k = 464.7/461.5/458.2/455.0;
468 × 1.05/1.09/1.12/1.15 = 491.4/510.1/524.2/538.2. 245 × 0.886/0.784996/0.695506/0.616218 =
217.1/192.3/170.4/151.0; 245 × 0.993^k = 243.3/241.6/239.9/238.2; 245 × 1.05/1.09/1.12/1.15 =
257.3/267.1/274.4/281.8.)

**The probabilities are the Numbers predictive mass in each bin** — read by linear interpolation along the
whole 19-point weekly-`new` ladder, never from the median alone. **At +1 no rescaling is needed**: the
Numbers +1 ladder is already an exact 7-day week (unlike every prior run, where a bridge had to be scaled).
That removes the largest approximation in this deliverable.

*Worked — cases +1.* Ladder (5th…95th): 373, 392, 405, 416, 425, 434, 442, 450, 458, 466, 475, 485, 495,
505, 517, 531, 547, 568, 601.
P(X < 406.2): between 405 (15th) and 416 (20th); (406.2 − 405)/11 = 0.1091 → 15.55th → **P(PD) = 0.156**.
P(X < 464.7): between 458 (45th) and 466 (50th); 6.7/8 = 0.8375 → 49.19th → P = 0.4919;
**P(CT) = 0.4919 − 0.1555 = 0.336**.
P(X < 491.4): between 485 (60th) and 495 (65th); 6.4/10 = 0.64 → 63.2nd → P = 0.632;
**P(PL) = 0.632 − 0.4919 = 0.140**; **P(RA) = 1 − 0.632 = 0.368**. Sum 1.000 ✔. Rounded to
0.16 / 0.33 / 0.14 / 0.37 (CT takes the −0.006 rounding adjustment, the smallest available).

*Worked — cases +3 lower tail,* where 306.1 lies below lo90 (320): use the log-normal directly,
z = ln(306.1/460)/0.2200 = −0.407315/0.2200 = −1.851 → Φ = **0.032**.
*Worked — deaths +4 lower tail:* z = ln(151.0/237)/0.2950 and the boundary 151.0 lies between 146 (5th) and
162 (10th), so interpolation is used: (151 − 146)/16 = 0.3125 → 6.56th → **0.066 → 0.07**.

| metric | horizon | PD | CT | PL | RA | ASC |
|---|---|---|---|---|---|---|
| cases | +1 | 0.16 | 0.33 | 0.14 | 0.37 | **0.67** |
| cases | +2 | 0.08 | 0.42 | 0.18 | 0.32 | **0.58** |
| cases | +3 | 0.03 | 0.46 | 0.21 | 0.30 | **0.54** |
| cases | +4 | 0.02 | 0.48 | 0.22 | 0.28 | **0.52** |
| deaths | +1 | 0.24 | 0.26 | 0.12 | 0.38 | **0.74** |
| deaths | +2 | 0.15 | 0.35 | 0.16 | 0.34 | **0.65** |
| deaths | +3 | 0.10 | 0.41 | 0.17 | 0.32 | **0.59** |
| deaths | +4 | 0.07 | 0.44 | 0.19 | 0.30 | **0.56** |

`continued_trend + any_substantial_change = 1` and `ASC = PD + PL + RA` at every cell ✔.

*Reading.* `continued_trend` rises with k because the CT bin widens much faster (its 0.868^k floor falls
13%/week) than the predictive distribution spreads. `reacceleration` is high at +1 for both metrics
(0.37 / 0.38) for a structural reason worth naming: the RA boundary is +5% on the **base** (468/245), and
the last observed week (480/250) is already 2.6% / 2.0% above that base, so a mere repeat of last week
lands just under the boundary. Deaths carry much more `peak_decline` mass at +1 (0.24 vs cases' 0.16)
because the +1 death median (243) sits only 0.8% below "now" while the death +1 distribution is wide
enough (σ_dn 0.160) that its lo60 (212) is already below the 217.1 floor — the week-to-week death series
has shown a −16% single-week move (285 → 239) inside the sample.

---

## 5. Deliverable 3 — Spillover (`forecasts/all/spread/2026-12-01.csv`)

Event window: strictly **after the information cutoff (2026-12-01T06:00Z) and by `horizon_date`** — 5 days
at +1 and **26 days at +4**, exactly the same window lengths as last run (cutoff 11-24T06:00 → 11-29 = 5 d;
→ 12-20 = 26 d). That makes last round's per-neighbour probabilities a directly comparable prior, and the
update is a clean two-factor rescale.

**Factor 1 — exposure.** Post-cutoff four-week DRC case increment = Σ new over 11-30 → 12-27 minus the
pre-cutoff slice (11-30 and the first ~6 h of 12-01, ≈ 1.25 days of the +1 week): 1845 − (1.25/7) × 466 =
1845 − 83 = **1762**, against last run's **1663** → **×1.0595**. This reverses eight consecutive weeks of
declining exposure and follows directly from §3.2's flattened path and §4's elevated reacceleration mass.
**Factor 2 — case-free base.** Uganda's last non-zero case day is 2026-06-21; to 2026-11-24 that is 156 d =
22.29 weeks, to 2026-12-01 it is 163 d = **23.29 weeks** → **×(22.29/23.29) = 0.9571**.
**Product = 1.0595 × 0.9571 = ×1.014**, applied to every neighbour.
**Eastern-corridor tilt ×1.04** additionally for **Uganda, Rwanda, Burundi, South Sudan** (net **×1.054**):
the DRC curve has turned up rather than down, and the documented cross-border corridors run from Ituri and
Nord-Kivu into Uganda (seven points of entry, ~4357 mean daily passengers; Kamango/Busunga 1308,
Mutwanga/Mpondwe 1047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko 264,
Binza/Busanza 131), with South Sudan and Rwanda adjacent to the same provinces and Burundi to Sud-Kivu.

**Ranking (unchanged in order, all structural priors except the precedent):** Uganda ≫ Rwanda ≈ South
Sudan > Burundi > Tanzania > CAR ≈ RoC ≈ Zambia > Angola. Uganda leads on all four weighed drivers —
proximity of active DRC transmission, movement corridors, **importation precedent in this very outbreak
(20 confirmed cases, 15 imported / 5 local, 2 deaths, last case 2026-06-21)**, and the fact that its
outbreak was closed out with 821 of 831 contacts completing 21-day follow-up and 5465 travellers screened,
which is evidence of capable detection (raising `imported_case` detection probability) *and* of capable
containment (lowering `local_transmission` conditional on importation).

**Drivers I could not assess:** (i) **province-level DRC incidence** — the series is national only, so I
cannot tell whether the two-week upturn is in the Ituri/Nord-Kivu border zones or in interior zones, which
is the single largest unmeasured input; (ii) current neighbour-side screening or preparedness — Uganda's
dashboard has not refreshed for **18 weeks** and no other neighbour has any file in the repo; (iii)
outbound (DRC-ward) movement — the mobility snapshot measures *into Uganda* only, and is itself unchanged
since 2026-07-27; (iv) any informal-crossing volume.

**`ANY_NEIGHBOUR` dependence assumption.** Events are **positively dependent** — all nine share one driver,
DRC-side epidemic intensity near the eastern border — so ANY must lie below the independence value. I take
**0.98 × the independence value**, i.e. a deliberately mild dependence discount, because at these small
per-neighbour probabilities the independence and comonotone bounds are close and the correlation is
partial, not strong. Worked, imported +4: Σp = 0.380; Σp² = 0.029968; Σp³/3 ≈ 0.001137;
Σln(1−p) ≈ −0.380 − 0.014984 − 0.001137 = −0.396121 → Π(1−p) = 0.672925 → independence **0.3271**;
× 0.98 = **0.321**. Bounds check: max_i p_i = 0.144 ≤ 0.321 ≤ min(1, Σp) = 0.380 ✔.
Local +4: Σp = 0.126, independence 0.11974 → × 0.98 = **0.117**; 0.043 ≤ 0.117 ≤ 0.126 ✔.
Every cell: non-decreasing across +1…+4 ✔; `local_transmission ≤ imported_case` ✔; ANY bounds ✔.

**Headline probabilities.** Uganda imported **0.033 → 0.071 → 0.108 → 0.144**; Uganda local
**0.004 → 0.014 → 0.027 → 0.043**; `ANY_NEIGHBOUR` imported **0.083 → 0.168 → 0.249 → 0.321**; ANY local
**0.013 → 0.038 → 0.074 → 0.117**. Roughly a **1-in-3 chance that at least one of the nine neighbours
officially confirms a BDBV case by 2026-12-27**, and a **1-in-9 chance that at least one reports locally
acquired transmission** — both nudged up for the first time since early October.

---

## 6. Deliverable 4 — Underreporting nowcast (`forecasts/all/underreporting/2026-12-01.csv`)

Target: the share of **true** cases (by symptom onset) and deaths (by date of death) up to the anchor
**never** reported as confirmed. Reports still pending belong to §7, not here. One reporting-rate
distribution per metric; the other two quantities are monotone transforms of it.

**Signals triangulated.**
1. **Observed-vs-expected CFR.** Reported cumulative confirmed CFR = 6082/12366 = **49.18%**. The
   closed-case (outcome-split) CFR = 6082/(6082 + 3421) = **64.00%**. The cumulative figure is biased
   *down* by deaths still pending among the 2863 active cases; the closed-case figure is biased *up*
   because recoveries resolve more slowly than deaths. Published BDBV outbreak summaries put the true CFR
   materially below both — taking ~0.35 as a central value, r_C/r_D = 0.35/0.4918 = **0.712** on the
   cumulative read and 0.35/0.6400 = **0.547** on the closed-case read; central **≈ 0.64–0.70**. With
   r_D ≈ 0.635 this implies r_C ≈ **0.41–0.44**.
2. **Suspected cases never tested / standing suspect stock.** The Mon–Fri `national_suspected_cases_in_
   isolation` mean fell 1864.6 → **1168.8** (−37.3%), back to the October baseline, while weekly
   confirmations *rose* 454 → 480. Suspects per unit of weekly confirmed incidence fell 4.171 → **2.435**;
   days' worth at 68.6 confirmations/day fell 29.2 → **17.0**. This **fully reverses** the deterioration
   that cut last run's case reporting rate from 0.445 to 0.432. Caveat: the repo cannot distinguish
   suspects resolved by confirmation from suspects discharged or reclassified without testing; the
   simultaneous rise in confirmations favours the former but does not prove it.
3. **Reported-CFR drift.** Cumulative CFR drift decelerated +0.22 → **+0.11 pp/week**, and the marginal CFR
   fell from the 0.54–0.55 band to **0.521**. Both are consistent with case ascertainment stabilising or
   improving slightly (more non-fatal cases being captured).
4. **Could not assess:** community-death share (no column anywhere in the repo), contact-follow-up
   completeness for DRC (the only contact data are Uganda's, 18 weeks stale, and are not transferable),
   care-seeking and access barriers, security/accessibility of affected zones, and the
   suspected-case/investigation queues (blank since 2026-08-04 / 2026-07-11). These four unassessable
   signals are the reason the bands stay as wide as they are.

**Adopted medians.** Cases **0.444** (0.432 + 0.013 for the full reversal of signal 2, − 0.001 for the
marginally more adverse closed-case CFR in signal 1). Deaths **0.635** (0.632 + 0.003: no adverse signal
this week; the marginal CFR fell on a rising case base, so deaths are not failing to keep pace in a way
that suggests worsening death ascertainment, while the decelerating recoveries — 173 → 139/week — argue
against a larger nudge).

**Ladder construction.** A **logit-normal** on the reporting rate, which respects the (0,1] bound
automatically: logit(r) = logit(median) + σ·z, **σ = 0.55 for both metrics**.
Cases: logit(0.444) = ln(0.444/0.556) = **−0.224945**. lo90: −0.224945 − 1.645 × 0.55 = −1.129695 →
r = 1/(1 + e^1.129695) = 1/4.094413 = **0.244**; hi90: −0.224945 + 0.904750 = 0.679805 →
r = 1/(1 + e^−0.679805) = 1/1.506716 = **0.664**. (σ chosen so the case span reproduces last run's
0.238–0.667 — the unassessable signals have not changed, so the width should not.)
Deaths: logit(0.635) = ln(1.739726) = **0.553728**. lo90 = −0.351022 → **0.413**; hi90 = 1.458478 →
**0.811**. This is marginally wider than last run's 0.428–0.838, deliberately: the death-ascertainment
signals are mixed this week (recoveries decelerated, death share of resolved outcomes rose to 0.643, the
marginal CFR fell).

**Transforms.** `underreporting_rate` = 1 − reporting_rate and `underreporting_factor` = 1/reporting_rate,
with **bounds swapped** (e.g. cases: underreporting_rate lo90 = 1 − 0.664 = **0.336**; underreporting_
factor lo90 = 1/0.664 = **1.51**; medians map to medians, 1 − 0.444 = 0.556 and 1/0.444 = 2.25) ✔.

**Headline.** About **44% of true cases** and **64% of true deaths** are ever reported as confirmed; i.e.
roughly **2.25 true cases per confirmed case** (90% interval 1.51–4.10) and **1.57 true deaths per
confirmed death** (1.23–2.42).

**Internal CFR check.** Implied true CFR = reported CFR × (r_C/r_D) = 0.4918 × (0.444/0.635) = 0.4918 ×
0.6992 = **0.344** — squarely inside a plausible BDBV range and consistent with signal 1's 0.35 input.
On the closed-case read it is 0.6400 × 0.6992 = 0.448, the upper bracket. The two reads straddle a
plausible truth, which is the coherence test this deliverable has to pass.

---

## 7. Deliverable 5 — Late reporting (`forecasts/all/future_underreporting/2026-12-01.csv`)

Cohort: cases by **symptom onset** and deaths by **date of death** in Mon 2026-11-23 → Sun **2026-11-29**
**that will eventually be reported as confirmed**. Never-reported cases and deaths are excluded (they are
§6). The denominator is therefore the eventually-confirmed cohort — **this is the correction to last run**,
whose cases `still_unreported_+4` median of 0.592 implied a denominator of all true cases.

**Signals.**
- *Right-truncation magnitude:* **zero calendar truncation this week**. The cohort week is 7 of 7 days
  observed and the anchor is the week-ending Sunday. Last run had 2 of 7 days missing. Everything in
  `unreported_this_week` is therefore genuine onset-to-confirmation delay, not a missing-day artefact.
- *Delay shape:* the suspect pipeline drained 37% in one week while confirmations rose — the signature of
  **fast lab catch-up**, not a dragged backlog. The case delay distribution is accordingly set faster than
  last run's.
- *Metric difference:* deaths are confirmed faster relative to their cohort than cases, as in every prior
  run — a death occurring in an isolation/treatment setting enters the count promptly, whereas a case must
  first be detected as a suspect.
- *Could not assess:* the actual onset-date and death-date distributions (the series is by report date
  only, with no line list and no revision history), so the delay curve below is a **structural prior** and
  is the single largest unverifiable assumption in this deliverable.

**Median schedule (structural prior).** Share of the eventually-confirmed cohort reported within d days of
onset: cases F(0…6) = 0.01, 0.05, 0.12, 0.22, 0.34, 0.46, 0.57 (median delay ≈ 5 days), continuing
F(7)=0.66, F(14)=0.915, F(21)=0.962, F(28)=0.978; deaths F(0…6) = 0.08, 0.18, 0.29, 0.40, 0.50, 0.58, 0.65
(median ≈ 4 days), continuing F(7)=0.71, F(14)=0.908, F(21)=0.954, F(28)=0.971.
Elapsed days at 2026-11-29 by onset day are 6, 5, 4, 3, 2, 1, 0 (Mon…Sun), so the share already reported is
the mean of F over those seven values:
cases (0.57+0.46+0.34+0.22+0.12+0.05+0.01)/7 = 1.77/7 = **0.253** → `unreported_this_week` = **0.747**;
deaths (0.65+0.58+0.50+0.40+0.29+0.18+0.08)/7 = 2.68/7 = 0.383, shaded to **0.390** reported for the
removal of the two-missing-day component → `unreported_this_week` = **0.610**.
Adding 7k days to each elapsed value gives cumulative reported shares at +1…+4 of
**0.8036, 0.9414, 0.9689, 0.9810** (cases) and **0.820, 0.9317, 0.9621, 0.9747** (deaths), hence medians:

| quantity | cases | deaths |
|---|---|---|
| unreported_this_week (h 0) | **0.747** | **0.610** |
| late_report +1 | 0.8036 − 0.253 = **0.551** | 0.820 − 0.390 = **0.430** |
| late_report +2 | 0.9414 − 0.8036 = **0.138** | **0.112** |
| late_report +3 | **0.028** | **0.030** |
| late_report +4 | **0.012** | **0.013** |
| still_unreported +4 | 1 − 0.9810 = **0.019** | 1 − 0.9747 = **0.025** |

Identity on the median scenario: 0.551 + 0.138 + 0.0275 + 0.0121 + 0.0190 = **0.747** ✔ (cases);
0.430 + 0.1117 + 0.0304 + 0.0126 + 0.0253 = **0.610** ✔ (deaths).
still_unreported medians: cases **0.196, 0.059, 0.031, 0.019**; deaths **0.180, 0.068, 0.038, 0.025**.

**Scenario family for the quantiles.** Each scenario is indexed by its own `unreported_this_week` value u,
drawn logit-normally (cases μ = logit(0.747) = 1.08268, σ = 0.28 → lo90 **0.651**, hi90 **0.824**; deaths
μ = logit(0.610) = 0.44731, σ = 0.30 → lo90 **0.488**, hi90 **0.719**). Within each scenario the backlog
drains at rates tied to u — **a bigger backlog also drains proportionally more slowly** — via
ρ_k(u) = ρ_k(median) × (u/u_med)^λ_k with λ = 1.25, 0.60, 0.35, 0.20, giving closed forms
still_+1 = 0.196401 r^2.25, still_+2 = 0.058604 r^2.85, still_+3 = 0.031103 r^3.20,
still_+4 = 0.019001 r^3.40 (cases; r = u/0.747), and 0.180 r^2.25, 0.0683 r^2.85, 0.0379 r^3.20,
0.0253 r^3.40 (deaths; r = u/0.610). late_+k = still_+(k−1) − still_+k with still_+0 = u, so **the two
identities hold exactly on every scenario**. Both still_+k and late_+k are strictly increasing in u (e.g.
d/du[u(1−ρ1)] = 1 − 2.25ρ1 = 1 − 0.592 > 0; d/du[still_+1(1−ρ2)] ∝ 2.25 − 2.85ρ2 = 2.25 − 0.850 > 0), so
the quantile levels line up and the ladders can be read off scenario by scenario.
*Worked (cases hi90):* u = 0.824, r = 1.103079, ln r = 0.098109; still_+1 = 0.196401 × e^{2.25 × 0.098109}
= 0.196401 × 1.247017 = **0.245**; late_+1 = 0.824 − 0.245 = **0.579**; still_+2 = 0.058604 × e^{2.85 ×
0.098109} = 0.058604 × 1.322622 = **0.078**; late_+2 = 0.245 − 0.078 = **0.167**; and so on.

**Checks:** still_unreported non-increasing in k at every quantile level (cases hi90 0.245 ≥ 0.078 ≥ 0.043
≥ 0.027; deaths hi90 0.261 ≥ 0.109 ≥ 0.064 ≥ 0.044) ✔; still_unreported ≤ unreported_this_week at every
level ✔; all fractions in [0,1] ✔. Because quantiles of a sum are not the sum of quantiles, the identities
hold only approximately off the median, as specified.

---

## 8. Cross-deliverable coherence

**Numbers ↔ turning points.** The regime probabilities are the predictive mass of the **same** §3.3 ladder
in the §4.2 bins, interpolated along all 19 points, with the lower tails taken from the same log-normal
when the boundary falls below lo90. Nothing is classified from the median alone. The §4.2 "now" (468/245)
*is* the §3.2 base, so the bins and the medians share one origin. The median case path lands in `plateau`
at every horizon — consistent with §3.1's Rt ≈ 1.00 and the flattened −0.65%/wk path — which is why
`any_substantial_change` jumps to 0.52–0.67 from last run's 0.40–0.46.

**Numbers ↔ underreporting.** §3 forecasts **reported** counts, so §6's ascertainment level enters them
only through *changes* over the window. **I assume stable ascertainment across 11-30 → 12-27**: no new
testing-capacity event is recorded in the repo, and the suspect stock has returned to its October baseline
rather than moving to a new level. The reported death-to-case relationship is kept consistent with the
*different* ascertainment of the two metrics: the forecast marginal CFR (~0.521) is a **reported** ratio
and is deliberately held near the observed reported value, not pushed toward the §6-implied true CFR of
0.344; the gap between them is exactly the r_C/r_D = 0.699 ratio from §6 (0.4918 × 0.699 = 0.344), so the
two files are two consistent views of one process rather than two different CFR assumptions.

**Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
arrive (55.6% of true cases, 36.5% of true deaths), §7 the delay among those that do. Implied share of the
cohort's **true** cases reported by +k = reporting_rate × (1 − still_unreported_+k):
cases 0.444 × 0.804 = **0.357** at +1, then 0.418, 0.430, 0.444 × 0.981 = **0.436** at +4;
deaths 0.635 × 0.820 = **0.521** at +1, then 0.592, 0.611, 0.635 × 0.975 = **0.619** at +4. Each converges
from below to its §6 all-time reporting rate (0.444 / 0.635) without exceeding it, which is exactly what it
should do and is the check last run's parameterisation failed.

**Late reporting ↔ numbers.** Late reports arriving inside 11-30 → 12-27 are **part of** the reported counts
in §3. The assumed backlog arrival is consistent between the two: §7 puts 55% of the current cohort's
missing case reports into the week to 12-06, which is one of the reasons §3.2's +1 median (466) is held
close to the base rather than stepped down, and §3.1's reading of the w/e 11-29 jump as partly
backlog-driven is the same reading that sets §7's "fast catch-up" delay shape. Conversely, the recent
*absence* of a dip is read in light of §7: with a ~5-day median delay, a genuine incidence turn would show
in the reported series about a week late, so part of what §3 reports as w/e 11-29 reflects onsets in the
week to 11-22.

**Spillover ↔ the rest.** §5 uses the same anchor (2026-11-29) and the same hotspot read. The DRC
trajectory enters each neighbour's probability through the exposure factor ×1.0595, which is computed
directly from §3.2's Σ new (1845) and §3.3's horizon structure; the eastern-corridor ×1.04 tilt is the
spillover-side expression of §4's elevated reacceleration mass (0.28–0.37 per horizon) acting on the
provinces that feed the Ituri/Nord-Kivu border posts. Because the §3 path flattened and §4 moved from
"continued decline" to "plateau", §5 rises for the first time in eight weeks.

### Self-check

| deliverable | rows | checks |
|---|---|---|
| numbers | **16** | interval ordering at all 19 levels ✔; cumulative ≥ 12366 / 6082 and non-decreasing across horizons at every quantile ✔; `+1` cumulative = anchor + `+1` new at every quantile ✔; non-negative integers ✔ |
| turning_points | **40** | CT + ASC = 1 and ASC = PD + PL + RA at all 8 metric×horizon cells ✔; regimes on new cases / new deaths, each from its own series ✔; probabilities from the Numbers ladder ✔; non-monotone across k, as permitted ✔ |
| spread | **80** | non-decreasing across +1…+4 ✔; local ≤ imported in all 40 pairs ✔; max_i p_i ≤ ANY ≤ min(1, Σp) at all 8 ANY cells ✔; 3 dp ✔ |
| underreporting | **6** | reporting_rate ∈ (0,1] ✔; underreporting_rate = 1 − rr with bounds swapped ✔; factor = 1/rr with bounds swapped ✔; ascending ✔ |
| future_underreporting | **18** | identities exact on every scenario ✔; still_unreported non-increasing in k and ≤ unreported_this_week at every quantile ✔; fractions ∈ [0,1] ✔ |

Headers match the specified column lists exactly. `forecast_date` = 2026-12-01, `anchor_date` = 2026-11-29,
`days_from_anchor` ∈ {7,14,21,28} and `horizon_date` ∈ {2026-12-06, 2026-12-13, 2026-12-20, 2026-12-27}
are **identical in every CSV that carries them**; `current_week_ending` = 2026-11-29 and
`horizon_week_ending` matches `horizon_date` at the same +k. Every current-outbreak figure traces to
`data/processed/DRC_numerical_data_daily.csv` or the two Uganda files listed in §1; every CSV value traces
to a worked calculation above.
