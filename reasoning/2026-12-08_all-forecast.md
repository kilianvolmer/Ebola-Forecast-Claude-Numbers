# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-12-08 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, delay-distribution shape, bin widths, dependence assumption) are flagged as
**structural priors**.

**Headline: the two metrics have split. Reported confirmed cases have turned back down — the Mon–Sat block
fell 432 → 392 (−9.3%) and the rolling-7 fell 480 → 440 (−8.3%) — while reported confirmed deaths rose
hard, Mon–Sat 224 → 250 (+11.6%) and rolling-7 250 → 276 (+10.4%). The marginal death-to-case ratio has
jumped from ~0.52 to ~0.63 and has reached the closed-case ceiling (6332/9928 = 0.6378). The active pool
fell for the first time in the series (2863 → 2830) and recoveries accelerated (19.9 → 29.2/day), so the
most coherent read is outcome-resolution throughput catching up on the backlog-inflated w/e 11-29 case
cohort, not a new wave.**

**The anchor is a Saturday (2026-12-05)**, not a Sunday: the series' last published row is 12-05, two days
before the week ends. The **+1 horizon is therefore an 8-day bridge** (12-06 → 12-13) containing one
estimated day (Sun 12-06), and the **late-reporting cohort week is 6 of 7 days observed**. Both facts widen
this run's bands relative to last week's unusually clean frame.

**Headline numbers.** Anchor 2026-12-05: **12758 confirmed cases, 6332 confirmed deaths**. Estimated
w/e 12-06 level **451 cases / 279 deaths**; adopted projection base **454 cases / 273 deaths**. Adopted case
path **−0.95%/week**; deaths carried by a marginal-CFR glide 0.585 → 0.548. +1 new (8-day bridge)
**509 cases / 293 deaths**; +4 cumulative **14592 / 7376** at 2027-01-03.

---

## 0. Prior-round score (2026-12-01 run, anchor 2026-11-29 = 12366 / 6082)

That run's **+1 horizon was 2026-12-06**, which is **not yet published** — the series stops at 12-05. The
score below is therefore **provisional**, computed against the 12-06 estimate derived in §3.1 (cases 451,
deaths 279), and is flagged as such.

| metric | prior +1 median | **realised (est.)** | vs median | σ used | z | percentile |
|---|---|---|---|---|---|---|
| cases, +1 new | 466 | **≈451** (392 obs + 59 est) | **−3.2%** | σ_dn 0.1350 | −0.242 | **≈ 40.4th** |
| deaths, +1 new | 243 | **≈279** (250 obs + 29 est) | **+14.8%** | σ_up 0.1850 | +0.747 | **≈ 77.2nd** |

Arithmetic: cases ln(451/466) = ln(0.967811) = −0.032714; /0.1350 = −0.2423 → Φ ≈ 0.404.
Deaths ln(279/243) = ln(1.148148) = 0.138150; /0.1850 = 0.7468 → Φ ≈ 0.772.

| other scorable item | prior estimate | realised | error |
|---|---|---|---|
| suspect-in-isolation Mon–Fri mean holding at the October baseline | ~1169 | **1165.2** | −0.3%, essentially exact |
| cumulative CFR drift | +0.095 pp/wk forecast | **+0.52 pp/wk** (0.49183 → 0.49632 over 6 d) | badly low |
| marginal CFR on the +1 increment | 0.5215 | **≈0.619** (279/451) | badly low |
| spillover ANY imported by 12-06 | 0.083 | no neighbour case in repo → **did not occur** | consistent |

**Run record:** over, over, UNDER, under, UNDER, (cases on / deaths badly under), BOTH ON TARGET, both
under, cases dead-on / deaths mildly over, both mildly under, both over, **now cases on target (40th) /
deaths materially over (77th)**. Twelve rounds; the deaths 77th percentile is the **first +1 excursion
outside the lo20–hi20 (40th–60th) band in the whole series**. The miss is entirely in the death metric and
entirely in the CFR assumption, not in the case path.

**What changed as a result.**
1. *Death path raised substantially.* The marginal CFR base moves from last run's 0.521→0.515 glide to
   **0.585 → 0.548**. The driver is the lag-1 death-to-case ratio, which has now drifted up five weeks
   running (0.483 → 0.522 → 0.541 → 0.551 → **0.581**) and has reached the closed-case ceiling (§3.2).
2. *Case path steepened mildly*, −0.65%/wk → **−0.95%/wk**: the 7/8-point fits steepened from −0.66/−0.69
   to **−1.19/−1.14**, and the active pool turned down for the first time (2863 → 2830).
3. *σ ladder widened 0.010–0.015 at every cell* (cases +1 0.135/0.155 → **0.145/0.170**): the +1 window is
   an 8-day bridge containing one estimated day, where last run had a clean 7-day week; and the
   case/death divergence makes the death metric genuinely ambiguous.
4. *Turning points swing back from `plateau` to `continued_trend`* as the median case regime — but only
   marginally (the medians sit 0.2–1.0% below the CT/PL boundary). Flagged as a knife-edge call.
5. *Underreporting splits.* Case reporting rate cut 0.444 → **0.436** (the CFR drift accelerated ×5);
   death reporting rate raised 0.635 → **0.646** (the death series caught up strongly on a falling case
   base, which is direct evidence of better death capture).
6. *Late reporting rises for a calendar reason only.* `unreported_this_week` goes 0.747 → **0.837** (cases)
   and 0.610 → **0.699** (deaths) because the cohort week is 6/7 observed instead of 7/7, not because the
   pipeline deteriorated.
7. *Spillover cut ×0.79 (+1) to ×0.91 (+4)*, reversing last run's rise: the post-cutoff windows are shorter
   (4.25 d at +1 vs 5 d), exposure intensity is down 2.8%, the neighbour case-free base is a week longer,
   and last run's ×1.04 eastern-corridor tilt is **retired** because the DRC case curve has turned back
   down.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-12-05** (last data line 198). Monotone wherever populated. Every date 2026-11-03 → 2026-12-05 carries non-blank cases, deaths, recovered and isolation — **no gap in the last 33 days**. The `national_cumulative_suspected_*` and `..._under_investigation` columns are empty throughout the recent window |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Confirms `latest_date` 2026-12-05 for confirmed cases (12758), confirmed deaths (6332), recovered (3596) and suspects-in-isolation (1019); the suspected-case / suspected-death / under-investigation feeds are stale at 2026-08-04 / 2026-07-11 / 2026-08-04. Logs the SitRep N°205 (05-12-2026) fallback and the historical GitHub/parser conflicts — none in the current window |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard, snapshots 2026-07-21 and **2026-07-28**: cum cases **20**, cum deaths **2**, recoveries 18, **imported 15, local 5**, contacts listed 831 / completed-21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 2482 → 3525. No change in **19 weeks** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases in this outbreak; last non-zero day **2026-06-21** (cumulative 20), zeros thereafter |
| `data/processed/outdated_INSP_reports.csv` | Logged SitRep supersessions; unchanged, newest 2026-10-05 |
| `reasoning/2026-12-01_all-forecast.md`, `forecasts/all/*/2026-12-01.csv` | Prior companion round — used as a prior, scored in §0, revised in §3/§6/§7. **Not copied.** Earlier rounds consulted for the run record only |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are **never** added to the target.
There are no WHO or aggregator series in the repo, so no cross-source disagreement can arise; the DRC
series is the sole reference for every count in all five CSVs.

**Interpolations required: ONE.** Sunday **2026-12-06** is not published. Its increment is estimated in
§3.1 (cases **59**, deaths **29**) by three competing estimators, and the spread between them is carried
into σ. Every other number in §3 is a difference of two published cumulative values.

**Safety scope.** Only population-level surveillance aggregates (counts, rates, reporting completeness,
delays) and published epidemiological summaries are used. No laboratory, diagnostic, clinical-management,
sample-handling or pathogen-handling material is used, retrieved, restated or reconstructed from any
source. Where a source mixes such material with public-health context, only the high-level epidemiological
aggregate is used. Nothing here is operational guidance.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-12-08**; information cutoff **2026-12-08T18:00Z**. Check: 2026-01-01 =
  Thursday, not a leap year, days through November = 334. doy(12-08) = 342; (342−1) mod 7 = 341 − 336 = 5
  → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(12-06) = 340; (340−1) mod 7 = 339 − 336 = 3 → Thu + 3 = **Sunday** ✔.
  doy(12-05) = 339 → (339−1) mod 7 = 2 → Thu + 2 = **Saturday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-12-05** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series. **Anchor: 12758 cases, 6332 deaths.**

| horizon | horizon_date | days_from_anchor | interval | length |
|---|---|---|---|---|
| +1 | 2026-12-13 | **8** | 12-06 → 12-13 | 8 d (bridge) |
| +2 | 2026-12-20 | **15** | 12-14 → 12-20 | 7 d |
| +3 | 2026-12-27 | **22** | 12-21 → 12-27 | 7 d |
| +4 | 2027-01-03 | **29** | 12-28 → 01-03 | 7 d |

  doy: 347, 354, 361, 368(=2027-01-03); (d−1) mod 7 = 3 each → all Sundays ✔. 347−339=8, 354−339=15,
  361−339=22, 368−339=29 ✔ (December has 31 days: 12-27 + 7 = 2027-01-03).
- `current_week_ending` = **2026-12-06** (latest Sunday on or before 12-08). Cohort week Mon 11-30 →
  Sun 12-06, **6/7 observed** (11-30 … 12-05). Its +1…+4 end 12-13, 12-20, 12-27, 2027-01-03 =
  `horizon_date` at the same +k ✔.
- **Neighbour set:** Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan,
  Tanzania, **Uganda**, Zambia, plus `ANY_NEIGHBOUR`. Countries with only isolated imported or medevac
  cases and no DRC land border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is in any median**. The August peak,
  September trough, seven-week plateau, four-week autumn decline, the two-week upturn to w/e 11-29 and the
  current case turn-down are attributed to non-pharmaceutical response (case finding, isolation, safe
  burial), chain depletion and reporting-pipeline dynamics; the repo gives no measure of response
  intensity, so any effect size is inferred only from the trajectories — stated as a limitation. There is
  no in-repo evidence either way about a new intervention starting in-window; that possibility is carried
  in the **lower tail** of §3.3, not the median.

---

## 3. Deliverable 1 — Numbers (`forecasts/all/numbers/2026-12-08.csv`)

### 3.1 The series, and the one estimated day

**Daily increments, 2026-11-30 → 2026-12-05** (differences of published cumulatives):

| date | day | cases | deaths | isolation stock |
|---|---|---|---|---|
| 11-30 | Mon | 12426−12366 = **60** | 6122−6082 = **40** | 1197 |
| 12-01 | Tue | 12484−12426 = **58** | 6162−6122 = **40** | 1244 |
| 12-02 | Wed | 12550−12484 = **66** | 6209−6162 = **47** | 1194 |
| 12-03 | Thu | 12617−12550 = **67** | 6258−6209 = **49** | 1117 |
| 12-04 | Fri | 12668−12617 = **51** | 6289−6258 = **31** | 1074 |
| 12-05 | Sat | 12758−12668 = **90** | 6332−6289 = **43** | 1019 |

Mon–Fri block: cases **302** (prior week 368, **−17.9%**); deaths **207** (prior week 193, **+7.3%**).
Mon–Sat block: cases **392** (prior week 432, **−9.3%**); deaths **250** (prior week 224, **+11.6%**).
Rolling-7 to 12-05: cases 48+60+58+66+67+51+90 = **440** (vs 480 to 11-29, **−8.3%**);
deaths 26+40+40+47+49+31+43 = **276** (vs 250, **+10.4%**).

**The one estimated day (Sun 2026-12-06).** Three estimators, all built from the five clean recent weeks
(w/e 11-29, 11-22, 11-15, 11-01, 10-25 — w/e 11-08 is skipped because 11-02 is missing from the series):

*(a) Sunday ÷ Mon–Sat mean.* Cases 48/72.0 = 0.667; 65/64.83 = 1.003; 56/64.33 = 0.871; 65/67.83 = 0.958;
96/68.67 = 1.398. Last-four mean **0.875**, five-week mean 0.979, sd 0.267 (CV 27%).
Applied to this week's Mon–Sat mean 392/6 = 65.33 → **57–64**.
*(b) Sunday ÷ Saturday.* 48/64 = 0.750; 65/59 = 1.102; 56/60 = 0.933; 65/53 = 1.226; 96/88 = 1.091.
Mean **1.020**, sd 0.184 (CV 18%). Applied to Sat 12-05 = 90 → **92**.
*(c) Sunday share of the full week.* 48/480 = 0.100; 65/454 = 0.1432; 56/442 = 0.1267; 65/472 = 0.1377;
96/508 = 0.1890. Last-four mean 0.1269 → week = 392/0.8731 = **448.9**, i.e. Sunday ≈ **57**;
five-week mean 0.1393 → week = 392/0.8607 = 455.4, Sunday ≈ **63**.

Estimators (a) and (c) agree at Sunday ≈ 57–64; (b) reads 92 but is driven entirely by the unusually large
Saturday (90, i.e. 38% above the week's other-day mean of 60.4), which more plausibly indicates a
Saturday batch that will *depress* the Sunday. **Adopted Sunday estimate = 59 cases** (ratio 0.90 × 65.33 =
58.8), giving **w/e 12-06 = 392 + 59 = 451**. The 449–482 spread across estimators is carried into σ_up.

Deaths, same three estimators: (a) ratios 0.696, 0.608, 0.701, 0.639, 1.155 → last-four mean 0.661,
applied to 250/6 = 41.67 → 27.5; (c) share 26/250 = 0.104, 22/239 = 0.0921, 25/239 = 0.1046, 23/239 =
0.0962 → last-four mean 0.0992 → week 250/0.9008 = 277.5, Sunday ≈ 27.5. **Adopted 29** (ratio 0.70),
giving **w/e 12-06 = 250 + 29 = 279**. The death estimators agree closely, so no extra σ is added for them.

**Sunday-to-Sunday weekly series used for the fits** (all published except the last, part-estimated):

| week ending | cum cases | new cases | cum deaths | new deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-09-06 | 6686 | 586 | 3226 | 276 | 0.471 |
| 2026-09-27 | 8116 | **383 ← trough** | 3924 | **192 ← trough** | 0.501 |
| 2026-10-11 | 9066 | 463 | 4381 | 233 | 0.503 |
| 2026-10-18 | 9552 | 486 | 4602 | 221 | 0.455 |
| 2026-10-25 | 10060 | 508 | 4887 | 285 | 0.561 |
| 2026-11-01 | 10532 | 472 | 5126 | 239 | 0.506 |
| 2026-11-08 | 10990 | 458 | 5354 | 228 | 0.498 |
| 2026-11-15 | 11432 | 442 | 5593 | 239 | 0.541 |
| 2026-11-22 | 11886 | 454 | 5832 | 239 | 0.526 |
| 2026-11-29 | 12366 | **480** | 6082 | **250** | 0.521 |
| **2026-12-06** | (12817 est) | **451 est** | (6361 est) | **279 est** | **0.619** |

**Log-linear fits on the Sunday weekly series** (%/week, last point = 451 / 279):

| points | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|
| cases | −0.33 | **+1.16** | +0.52 | −0.17 | **−1.19** | **−1.14** | −0.72 |
| deaths | **+7.74** | +5.09 | +4.49 | +3.00 | +0.26 | +1.22 | +1.31 |

Worked, cases 7-pt (508, 472, 458, 442, 454, 480, 451; x = −3…3, Σx² = 28):
Σxy = 3(ln451 − ln508) + 2(ln480 − ln472) + 1(ln454 − ln458)
= 3(6.111470 − 6.230480) + 2(6.173786 − 6.156981) + (6.118098 − 6.126870)
= 3(−0.119010) + 2(0.016805) + (−0.008772) = −0.332192; /28 = −0.0118640 → **−1.19%/wk**.
Worked, deaths 3-pt (239, 250, 279): (ln279 − ln239)/2 = (5.631217 − 5.476463)/2 = 0.154754/2 = 0.077377
→ **+7.74%/wk**.
Worked, deaths 7-pt (285, 239, 228, 239, 239, 250, 279; Σx² = 28):
Σxy = 3(ln279 − ln285) + 2(ln250 − ln239) + 1(ln239 − ln228)
= 3(−0.021272) + 2(0.044998) + 0.047118 = 0.073298; /28 = 0.0026178 → **+0.26%/wk**.

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 0.993 / 1.023 / 1.010 / 0.997 / **0.977** / 0.977 / 0.986 → **range 0.977–1.023, central ≈ 0.994**;
deaths 1.167 / 1.107 / 1.094 / 1.062 / 1.005 / 1.025 / 1.027 → **range 1.005–1.167, central ≈ 1.06**.
**The two metrics now read differently: cases Rt ≈ 0.99 (mild decline), deaths Rt ≈ 1.06 (rising).** That
divergence is this run's central analytic problem.

**Counterweights that shape the bands.**
(a) *Is the death rise real or a lagged artefact?* The lag-1 death-to-case ratio (deaths in week t ÷ cases
    in week t−1) reads 0.483 (11-08), 0.522, 0.541, 0.551, **0.581** (12-06) — five consecutive rises,
    ~+0.02/week. That is a genuine drift, not noise. But it cannot continue: the **closed-case
    (outcome-split) CFR at 12-05 is 6332/(6332+3596) = 6332/9928 = 0.6378**, and the week's observed
    marginal is 250/392 = **0.6378** — the marginal has converged exactly onto its natural attractor and
    has nowhere further to climb without implying that every remaining active case dies.
(b) *Active pool turned down.* cases − deaths − recovered: 2863 (11-29) → 12758 − 6332 − 3596 = **2830**
    (12-05). First decline of the series; weekly changes had been +113, +45, +42, +91. Resolutions
    (250 deaths + 175 recoveries = **425** in 6 days = 70.8/day) now exceed new confirmations (392/6 =
    65.3/day). This is the clearest evidence yet that the reservoir is being drawn down.
(c) *Recoveries accelerated*: 3421 → 3596 = **175 in 6 days = 29.2/day** against 19.9/day the week before.
    Death share of resolved outcomes 250/425 = **0.588**, *down* from 0.643. So the death surge is
    throughput, not worse outcomes — this is the main reason the death path is not extrapolated at the
    +3 to +7.7%/wk the short fits imply.
(d) *Suspect stock.* Mon–Fri `national_suspected_cases_in_isolation` mean 1168.8 → **1165.2** (−0.3%,
    flat), but the within-week path fell 1244 (12-01) → **1019** (12-05), the lowest value since 2026-10-19.
    No new backlog is building.
(e) *Investigation queue / suspected-case columns* — blank throughout the recent window; **cannot assess**.
(f) *Publication reliability.* One missing week-end day (12-06) and one missing Monday (12-07); otherwise
    no gaps since 11-03 and no new supersession.

**Read adopted:** reported confirmed cases peaked at 640 (w/e 08-16), troughed at 383 (09-27), held a
seven-week plateau at ~463–508, fell four weeks to 442, rose two weeks to 480 on a backlog clearance, and
have now **turned back down to ~451** with Rt ≈ 0.99. Reported confirmed deaths peaked at 367, troughed at
192, and are now **rising to ~279** on a lagged, throughput-driven catch-up with the marginal CFR at its
closed-case ceiling (~0.62–0.64). No pharmaceutical effect invoked.

### 3.2 Central paths

**Cases.** Fitted values one step beyond each fit, at w/e 12-13, computed as exp[mean(ln y) + slope ×
(x_last + 1)]: 4-pt **470.0**, 5-pt **464.0**, 6-pt **456.6**, 7-pt **444.4**, 8-pt **445.0**, 9-pt
**451.3**; mean = 2731.3/6 = **455.2**.
Worked (7-pt): mean(ln y) = 43.008995/7 = 6.144142; slope −0.0118640; x = 4 → ln ŷ = 6.144142 − 0.047456 =
6.096686 → 450 × exp(6.096686 − 6.109248) = 450 × 0.987517 = **444.4**.

Base "now" (= the w/e 12-06 level used as the projection origin)
= 0.50 × 451 (the estimated current week) + 0.25 × 455.2 (fit mean) + 0.25 × 459.5 (two-week mean of the
backlog-shaded 468 and 451)
= 225.50 + 113.80 + 114.875 = **454.2 → adopted base 454**.
The small +0.7% lift above the raw estimate 451 is the hedge for estimator (b), which reads the Sunday
higher. The three inputs bracket the base within ±1.3%.

Weekly ratios **0.992, 0.991, 0.990, 0.989** — a shallow, slightly-steepening decline.
Net 0.992 × 0.991 × 0.990 × 0.989 = **0.962535**; ln/4 = −0.038186/4 = −0.0095465 → **−0.95%/week**. That
sits between the 7/8-point fits (−1.19 / −1.14%/wk) and the flat-to-positive short fits. The 3/4/5-point
fits (−0.33 / +1.16 / +0.52) are discounted because they are anchored on the backlog-inflated 480; the
9-point (−0.72) is anchored on the 09-27 trough; the 7/8-point fits are taken as the medium-run signal but
shaded shallower because one of their endpoints (451) is itself part-estimated.

| w/e | weekly case level | derivation |
|---|---|---|
| 2026-12-06 | 454 (base) | 451 estimated, lifted 0.7% |
| 2026-12-13 | **450** | 454 × 0.992 = 450.37 |
| 2026-12-20 | **446** | 450.37 × 0.991 = 446.32 |
| 2026-12-27 | **442** | 446.32 × 0.990 = 441.86 |
| 2027-01-03 | **437** | 441.86 × 0.989 = 437.00 |

- **+1 `new` (8-day bridge 12-06 → 12-13) = Sun 12-06 estimate (59) + w/e 12-13 (450) = 509.**
- +2 **446**; +3 **442**; +4 **437**.
- Cumulative: 12758 + 509 = **13267**; +446 = **13713**; +442 = **14155**; +437 = **14592**.
  Σ new = 1834 = 14592 − 12758 ✔.
- Daily sanity: 1834/29 = **63.2/day** vs the observed Mon–Sat 65.3/day (−3.2%) and the rolling-7 62.9/day
  (+0.5%); mean horizon weekly level 443.75 vs base 454 = −2.26%, against −0.95%/wk × 2.5 weeks = −2.39% ✔.

**Deaths — two CFR routes, blended 0.50 / 0.50.**
*Route A (same-week marginal CFR on the case path).* Observed same-interval CFR: 0.561 (10-25), 0.506,
0.498, 0.541, 0.526, 0.521 (11-29), **≈0.619** (12-06 est). Four-week robust (11-15…12-06) = 1007/1827 =
**0.5512**; eight-week (10-18…12-06) = 1980/3751 = **0.5279**; latest Mon–Sat 250/392 = **0.6378**;
rolling-7 276/440 = **0.627**. Adopted glide **0.585, 0.570, 0.558, 0.548** — starting at the midpoint of
the four-week base and the latest week ((0.551 + 0.619)/2 = 0.585) and decaying ~0.012–0.015/week toward,
but not to, the eight-week base 0.528.
→ 0.585 × 450 = **263.3**; 0.570 × 446 = **254.2**; 0.558 × 442 = **246.6**; 0.548 × 437 = **239.5**.
*Route B (lag-1 CFR on the lagged case path).* Lag-1 ratios 0.483, 0.522, 0.541, 0.551, **0.581**; four-week
mean (0.522 + 0.541 + 0.551 + 0.581)/4 = **0.549**. Adopted lag-1 glide 0.585, 0.578, 0.570, 0.562 applied
to the *previous* week's cases (451, 450, 446, 442):
→ 0.585 × 451 = **263.8**; 0.578 × 450 = **260.1**; 0.570 × 446 = **254.2**; 0.562 × 442 = **248.4**.
*Weighting:* 0.50/0.50. The two routes differ only in lag assumption and the repo has no line list that
could distinguish them, so an equal split is the honest choice.
+1 week: (263.3 + 263.8)/2 = 263.55 → **264**; +2: (254.2 + 260.1)/2 = 257.15 → **257**;
+3: (246.6 + 254.2)/2 = 250.40 → **250**; +4: (239.5 + 248.4)/2 = 243.95 → **244**.

*Cross-check against the direct death trend.* Fitted at w/e 12-13: 4-pt 285.4, 5-pt 281.9, 6-pt 272.3,
7-pt 253.1, 8-pt 260.5, 9-pt 261.6; mean **269.1**. The adopted +1 weekly value (264) sits **below** that
mean, deliberately: the direct fits extrapolate a rise that counterweights (a) and (c) say is a one-off
catch-up at a ceiling. Holding 269 instead would raise +1 new by ~2%, well inside lo10–hi10.

- **+1 `new` (8-day bridge) = Sun 12-06 estimate (29) + w/e 12-13 (264) = 293.**
- +2 **257**; +3 **250**; +4 **244**.
- Cumulative: 6332 + 293 = **6625**; +257 = **6882**; +250 = **7132**; +244 = **7376**.
  Σ new = **1044** = 7376 − 6332 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **6332/12758 = 49.63%**, against 49.18% at 11-29 → drift
  **+0.45 pp over 6 days = +0.52 pp/week**, up sharply from +0.11 last run.
- Forecast cumulative CFR: 6625/13267 = **49.94%** → 6882/13713 = **50.19%** → 7132/14155 = **50.39%** →
  7376/14592 = **50.55%**. Step drifts: +0.27 pp/wk (anchor → +1, over 8 days), then +0.25, +0.20, +0.16.
  The drift **decelerates** from the observed +0.52, which is the direct consequence of the marginal CFR
  gliding down from 0.62 toward 0.55.
- Forecast marginal CFR on cumulative increments: 293/509 = **0.5757**; 550/955 = **0.5759**;
  800/1397 = **0.5727**; 1044/1834 = **0.5693** — all inside the observed same-interval range 0.455–0.638,
  above the eight-week base 0.5279 (reflecting the genuine drift), and all below the closed-case ceiling
  **0.6378**. *This is the most consequential death judgement:* holding the four-week 0.5512 would put +4
  weekly deaths at ~241 (≈ lo20); holding the latest 0.6378 would put it at ~279 (≈ hi60).

### 3.3 Intervals — construction, and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z), with **σ_up > σ_dn** (mild right skew) because the counting process is
bounded below by zero and batch releases are a demonstrated mechanism (11-17, +109; 12-05, +90).
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253,
45th −0.126, 50th 0, mirrored above. lo90/hi90 = 5th/95th … lo10/hi10 = 45th/55th.

*Empirical calibration.* Sample sd of the last eight weekly **case** log-ratios (10-11→12-06:
+0.048482, +0.044273, −0.073502, −0.030110, −0.035559, +0.026788, +0.055689, −0.062316; mean −0.003282;
Σdev² = 0.019501 over 7 d.f.) = **0.05278** — essentially unchanged from last run's 0.05103. The same
eight **death** log-ratios (−0.052873, +0.254324, −0.176026, −0.047118, +0.047118, 0, +0.044998,
+0.109756; mean +0.022522; Σdev² = 0.112914 over 7 d.f.) give **0.12701** — deaths are **2.4× noisier**
than cases on the weekly scale, which is the arithmetic justification for the wider death ladder.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1450 / 0.1700 | 0.1850 / 0.2150 | 0.2150 / 0.2500 | 0.2400 / 0.2800 |
| cases, weekly `new` | (bridge = +1 increment) | 0.1950 / 0.2250 | 0.2300 / 0.2650 | 0.2600 / 0.3000 |
| deaths, cumulative increment | 0.1750 / 0.2050 | 0.2250 / 0.2600 | 0.2600 / 0.3000 | 0.2900 / 0.3350 |
| deaths, weekly `new` | (bridge = +1 increment) | 0.2400 / 0.2750 | 0.2800 / 0.3200 | 0.3150 / 0.3600 |

(Every cell is **wider** than last run, by 0.010–0.015. Three reasons, all specific to this week: the +1
window is an 8-day bridge containing one estimated day instead of a clean 7-day week; the three Sunday
estimators span 449–482 for the case week, an asymmetric ±3.5% that goes into σ_up; and the case/death
divergence means the death metric is genuinely ambiguous between "lagged catch-up" and "real rise". The
skew is slightly larger for the same reason, σ_up − σ_dn = 0.025–0.045 against 0.020–0.040 last run.)

Worked (cases +1, median 509): lo90 = 509 × exp(−1.645 × 0.1450) = 509 × exp(−0.238525) = 509 × 0.787787 =
400.98 → **401**; hi90 = 509 × exp(1.645 × 0.1700) = 509 × exp(0.279650) = 509 × 1.322668 = 673.24 →
**673**; lo50 = 509 × exp(−0.674 × 0.1450) = 509 × 0.906894 = 461.61 → **462**;
hi50 = 509 × exp(0.674 × 0.1700) = 509 × 1.121402 = 570.79 → **571**.
Cumulative = 12758 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(12758 + 401 = 13159 … 12758 + 673 = 13431).
Worked (deaths +3 cumulative increment, median 800): lo90 = 800 × exp(−1.645 × 0.2600) = 800 × 0.651006 =
520.80 → 521 → cumulative 6332 + 521 = **6853**; hi90 = 800 × exp(1.645 × 0.3000) = 800 × 1.638038 =
1310.43 → 1310 → **7642**.

**Why the widths move as they do.**
1. *Cumulative increments widen with horizon* (cases 90% band −21.2/+32.2% at +1 → −32.6/+58.5% at +4):
   trend uncertainty compounds over four steps.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new
   −35.0/+63.8% vs +4 increment −32.6/+58.5%): one week is noisier than a four-week aggregate in which
   oscillation partly averages out. Successive four-week case sums (1895, 1880, 1834, **1827**) differ by
   ≤4% while single weeks have moved ±27%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.030–0.055): the realised weekly
   log-ratio sd is 0.127 vs 0.053 for cases; they are roughly half the counts, hence more Poisson noise;
   and the arrival process is lumpier (a +25.4% and a −17.6% single-week move inside the sample).
4. *The +1 band is wider than last run's in relative terms* for the calendar reason above, and is the
   **only** band in the file that covers 8 days rather than 7.

Daily sanity: +4 case cumulative-increment lo90 1236 / 29 days = **42.6/day** (−35% on the current
65.3/day, i.e. a sustained ≈−10%/week slide — the room left for an intervention or chain depletion the repo
does not record) and hi90 2907 = **100.2/day** (+53%). +4 weekly-new hi90 **716** is 12% above the all-time
weekly peak of 640 — ~5% mass on a frank resurgence past August, appropriate with case Rt ≈ 0.99 but death
Rt ≈ 1.06.

**Monotonicity (verified column by column).** Case cumulative increments lo90 401/704/981/1236; lo50
462/843/1209/1560; median 509/955/1397/1834; hi50 571/1104/1653/2215; hi90 673/1360/2108/2907. Death
cumulative increments lo90 220/380/521/648; lo50 260/473/671/859; median 293/550/800/1044; hi50
336/655/979/1308; hi90 411/845/1310/1811. Cumulative levels therefore exceed the anchor and are
non-decreasing across horizons at all 19 quantile levels ✔. All values non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points (`forecasts/all/turning_points/2026-12-08.csv`)

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). Regimes are defined on the new-case and
new-death curves, never on the cumulative series, and each metric is read from its own series.

### 4.1 Current dynamics

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 12-06, 6/7 observed) | **451 est** (base 454) | **279 est** (base 273) |
| previous two weeks | 454 → 480 → **451** | 239 → 250 → **279** |
| two-week log-growth | ln(451/454)/2 = **−0.33%/wk** | ln(279/250)/2 = **+5.49%/wk** |
| Mon–Sat 6-day block, last step | 432 → **392** (**−9.3%**) | 224 → **250** (**+11.6%**) |
| rolling-7 window, 11-29 → 12-05 | 480 → **440** (−8.3%) | 250 → **276** (+10.4%) |
| Sunday-weekly 3/4/5/6/7/8/9-pt slopes | −0.3 / **+1.2** / +0.5 / −0.2 / **−1.2** / −1.1 / −0.7 %/wk | **+7.7** / +5.1 / +4.5 / +3.0 / +0.3 / +1.2 / +1.3 %/wk |
| peak-to-now (16 wk, from w/e 08-16) | 454/640 → **−2.14%/wk** | 273/367 → **−1.84%/wk** |
| trough-to-now (10 wk, from w/e 09-27) | 454/383 → **+1.70%/wk** | 273/192 → **+3.52%/wk** |
| Rt proxy = exp(2·slope) | **0.977 – 1.023**, central **0.99** | **1.005 – 1.167**, central **1.06** |
| latest-direction read | **down (−8 to −9% week on week)** | **up (+10 to +12% week on week)** |
| reporting artefact in the block? | **material** — the fall partly reverses the backlog-inflated w/e 11-29 (§3.1 counterweight (a) of the prior run) | **material** — a throughput catch-up on the same cohort; the marginal CFR is pinned at the closed-case ceiling 0.638 |

The two metrics point **opposite** ways for the first time in the series. That is the single most important
feature of this run's turning-point read, and it is why the death `peak_decline` and `reacceleration` mass
are both large at +1 while cases carry their mass differently.

`continued_trend` keeps the convention held for the last eleven runs: **"the established medium-run regime
persists"** — the shallow post-peak decline that has governed each reported series since 2026-08-16 (cases
−2.14%/wk, deaths −1.84%/wk over 16 weeks), i.e. a net change per week between the `peak_decline` boundary
and −0.7%/week. The adopted case path (−0.95%/wk) now falls **steeper** than the −0.7%/wk boundary, so the
**median case path classifies back as `continued_trend`**, reversing last run's `plateau` label. It does so
only just: the medians sit 0.2–1.0% below the CT/PL boundary at each horizon (450 vs 450.82; 446 vs 447.67;
442 vs 444.53; 437 vs 441.42). **This is a knife-edge classification and the probabilities, not the label,
are the output that matters.** The death median path also classifies as `continued_trend`, with more
margin, because the adopted death path declines from its current elevated level.

### 4.2 Bins, and the probabilities read off the Numbers distribution

"Now" = the §3.2 projection base (**cases 454, deaths 273**), not the raw estimates 451/279, so the bins and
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
| +1 | 394.07 | 394.07–450.82 | 450.82–476.70 | 476.70 | 241.88 | 241.88–271.09 | 271.09–286.65 | 286.65 |
| +2 | 342.05 | 342.05–447.67 | 447.67–494.86 | 494.86 | 214.30 | 214.30–269.19 | 269.19–297.57 | 297.57 |
| +3 | 296.90 | 296.90–444.53 | 444.53–508.48 | 508.48 | 189.87 | 189.87–267.31 | 267.31–305.76 | 305.76 |
| +4 | 257.71 | 257.71–441.42 | 441.42–522.10 | 522.10 | 168.23 | 168.23–265.44 | 265.44–313.95 | 313.95 |

(454 × 0.868/0.753424/0.653972/0.567648 = 394.07/342.05/296.90/257.71; 454 × 0.993^k =
450.82/447.67/444.53/441.42; 454 × 1.05/1.09/1.12/1.15 = 476.70/494.86/508.48/522.10.
273 × 0.886/0.784996/0.695506/0.616218 = 241.88/214.30/189.87/168.23; 273 × 0.993^k =
271.09/269.19/267.31/265.44; 273 × 1.05/1.09/1.12/1.15 = 286.65/297.57/305.76/313.95.)

**The probabilities are the Numbers predictive mass in each bin** — read by linear interpolation along the
whole 19-point ladder, never from the median alone. **The +1 ladder must first be put on a weekly basis**:
the Numbers +1 cell is an 8-day bridge = Sun 12-06 (estimated 59 cases / 29 deaths, treated as fixed) +
the week ending 12-13, so the weekly ladder is the bridge ladder **minus 59** (cases) or **minus 29**
(deaths). Treating the Sunday as fixed puts all the +1 spread onto the 12-13 week, which mildly *overstates*
that week's dispersion; the ordering of the quantiles is preserved exactly, so the interpolation is valid.
Cases +1 weekly ladder: 342, 364, 379, 391, 403, 413, 422, 432, 441, **450**, 461, 472, 484, 497, 512, 528,
548, 574, 614. Deaths +1 weekly ladder: 191, 205, 215, 224, 231, 238, 245, 251, 258, **264**, 272, 280,
288, 297, 307, 319, 333, 352, 382.

*Worked — cases +1.* P(X < 394.07): between 391 (20th) and 403 (25th); (394.07 − 391)/12 = 0.2558 →
21.28th → **P(PD) = 0.213**. P(X < 450.82): between 450 (50th) and 461 (55th); 0.82/11 = 0.0745 → 50.37th
→ 0.5037; **P(CT) = 0.5037 − 0.2128 = 0.291**. P(X < 476.70): between 472 (60th) and 484 (65th);
4.70/12 = 0.3917 → 61.96th → 0.6196; **P(PL) = 0.6196 − 0.5037 = 0.116**; **P(RA) = 1 − 0.6196 = 0.380**.
Sum 1.000 ✔. Rounded 0.21 / 0.29 / 0.12 / 0.38.

*Worked — cases +3 lower tail,* where 296.90 lies below lo90 (303): use the log-normal directly,
z = ln(296.90/442)/0.2300 = −0.397915/0.2300 = −1.730 → Φ = **0.042**.
*Worked — cases +4 lower tail:* z = ln(257.71/437)/0.2600 = −0.528099/0.2600 = −2.031 → Φ = **0.021**.
*Worked — deaths +1:* P(X < 241.88) between 238 (30th) and 245 (35th); 3.88/7 = 0.5543 → 32.77th → 0.328.
P(X < 271.09) between 264 (50th) and 272 (55th); 7.09/8 = 0.8863 → 54.43rd → 0.5443 → CT = 0.217.
P(X < 286.65) between 280 (60th) and 288 (65th); 6.65/8 = 0.8313 → 64.16th → 0.6416 → PL = 0.097,
RA = 0.358. Rounded to 0.33 / 0.21 / 0.10 / 0.36 (CT absorbs the −0.007 rounding adjustment, the smallest
available).

| metric | horizon | PD | CT | PL | RA | ASC |
|---|---|---|---|---|---|---|
| cases | +1 | 0.21 | 0.29 | 0.12 | 0.38 | **0.71** |
| cases | +2 | 0.09 | 0.42 | 0.17 | 0.32 | **0.58** |
| cases | +3 | 0.04 | 0.47 | 0.19 | 0.30 | **0.53** |
| cases | +4 | 0.02 | 0.49 | 0.21 | 0.28 | **0.51** |
| deaths | +1 | 0.33 | 0.21 | 0.10 | 0.36 | **0.79** |
| deaths | +2 | 0.22 | 0.34 | 0.14 | 0.30 | **0.66** |
| deaths | +3 | 0.16 | 0.42 | 0.15 | 0.27 | **0.58** |
| deaths | +4 | 0.12 | 0.47 | 0.17 | 0.24 | **0.53** |

`continued_trend + any_substantial_change = 1` and `ASC = PD + PL + RA` at every cell ✔.

*Reading.* `continued_trend` rises with k for both metrics because the CT bin widens much faster (its
0.868^k / 0.886^k floor falls 13% / 11% per week) than the predictive distribution spreads.
`peak_decline` at **+1 is far higher for deaths (0.33) than for cases (0.21)** — the mirror image of last
week — because the death +1 median (264) already sits 3.3% below "now" (273) while the death +1 ladder is
wide (σ_dn 0.175), so its lo70 (215) is already well below the 241.88 floor; deaths have shown a −17.6%
single-week move (285 → 239) inside the sample. `reacceleration` stays high at +1 for both metrics
(0.38 / 0.36) for a structural reason worth naming: the RA boundary is +5% on the **base** (454/273), and
the death base sits 2.2% *below* the last observed week (279), so a mere repeat of last week's death level
lands only just under the boundary.

---

## 5. Deliverable 3 — Spillover (`forecasts/all/spread/2026-12-08.csv`)

Event window: strictly **after the information cutoff (2026-12-08T18:00Z) and by `horizon_date`** — 4.25
days at +1, 11.25 at +2, 18.25 at +3 and **25.25 days at +4**. Last run's windows were 5 / 12 / 19 / 26
days, so this run's are shorter by factors **0.850 / 0.9375 / 0.9605 / 0.9712**. That makes last round's
per-neighbour probabilities a directly comparable prior and the update a clean three-factor rescale.

**Factor 1 — exposure intensity.** Post-cutoff four-week DRC case increment = Σ new over 12-06 → 2027-01-03
(1834) minus the pre-cutoff slice (Sun 12-06 ≈ 59 + Mon 12-07 ≈ 64 + 0.75 × 12-08 ≈ 48 = **171**) =
**1663** over 25.25 days = **65.9 cases/day**, against last run's 1762 over 26 days = 67.8/day →
**×0.9720**.
**Factor 2 — neighbour case-free base.** Uganda's last non-zero case day is 2026-06-21; to 2026-12-01 that
is 163 d = 23.29 weeks, to 2026-12-08 it is 170 d = **24.29 weeks** → **×(23.29/24.29) = 0.9588**.
**Factor 3 — window length**, per horizon as above.
**Eastern-corridor tilt: retired.** Last run applied ×1.04 to Uganda, Rwanda, Burundi and South Sudan
because the DRC case curve had turned *up*. It has now turned back down (−8.3% on the rolling-7, median
regime `continued_trend`), so the tilt is withdrawn to **×1.00** rather than carried. The death rise does
not substitute for it: deaths are a lagging readout of cases already counted, not new border-ward exposure.

**Net multiplier** = window_ratio × 0.9720 × 0.9588 = window_ratio × 0.93195:
**+1 ×0.792, +2 ×0.874, +3 ×0.895, +4 ×0.905**, applied to every neighbour and both events.
Worked (Uganda imported +4): 0.144 × 0.9051 = 0.130334 → **0.130**. (Uganda imported +1): 0.033 × 0.7922 =
0.026143 → **0.026**.

**Ranking (unchanged in order, all structural priors except the precedent):** Uganda ≫ Rwanda ≈ South
Sudan > Burundi > Tanzania > CAR ≈ RoC ≈ Zambia > Angola. Uganda leads on all four weighed drivers —
proximity of active DRC transmission, movement corridors, **importation precedent in this very outbreak
(20 confirmed cases, 15 imported / 5 local, 2 deaths, last case 2026-06-21)**, and the fact that its
outbreak was closed out with 821 of 831 contacts completing 21-day follow-up and 5465 travellers screened,
which is evidence of capable detection (raising `imported_case` detection probability) *and* of capable
containment (lowering `local_transmission` conditional on importation).

**Drivers I could not assess:** (i) **province-level DRC incidence** — the series is national only, so I
cannot tell whether the case turn-down is in the Ituri/Nord-Kivu border zones or in interior zones, which
is the single largest unmeasured input; (ii) current neighbour-side screening or preparedness — Uganda's
dashboard has not refreshed for **19 weeks** and no other neighbour has any file in the repo; (iii)
outbound (DRC-ward) movement — the mobility snapshot measures *into Uganda* only and is itself unchanged
since 2026-07-27; (iv) any informal-crossing volume.

**`ANY_NEIGHBOUR` dependence assumption.** Events are **positively dependent** — all nine share one driver,
DRC-side epidemic intensity near the eastern border — so ANY must lie below the independence value. I take
**0.98 × the independence value**, i.e. a deliberately mild dependence discount, because at these small
per-neighbour probabilities the independence and comonotone bounds are close and the correlation is
partial, not strong. Worked, imported +4: Σp = 0.342; Σp² = 0.024370; Σp³/3 ≈ 0.000837;
Σln(1−p) ≈ −0.342 − 0.012185 − 0.000837 = −0.355022 → Π(1−p) = 0.701158 → independence **0.298842**;
× 0.98 = **0.293**. Bounds check: max_i p_i = 0.130 ≤ 0.293 ≤ min(1, Σp) = 0.342 ✔.
Local +4: Σp = 0.116, Σp²/2 = 0.001253, independence 0.110662 → × 0.98 = **0.108**; 0.039 ≤ 0.108 ≤
0.116 ✔. Local +1: Σp = 0.012, independence 0.011938 → × 0.98 = 0.011699 → **0.012**; 0.003 ≤ 0.012 ≤
0.012 ✔ (binding at 3 dp, which is permitted since the constraint is ≤).
Every cell: non-decreasing across +1…+4 ✔; `local_transmission ≤ imported_case` ✔; ANY bounds ✔.

**Headline probabilities.** Uganda imported **0.026 → 0.062 → 0.097 → 0.130**; Uganda local
**0.003 → 0.012 → 0.024 → 0.039**; `ANY_NEIGHBOUR` imported **0.066 → 0.148 → 0.226 → 0.293**; ANY local
**0.012 → 0.033 → 0.066 → 0.108**. Roughly a **29% chance that at least one of the nine neighbours
officially confirms a BDBV case by 2027-01-03**, and an **11% chance that at least one reports locally
acquired transmission**.

---

## 6. Deliverable 4 — Underreporting nowcast (`forecasts/all/underreporting/2026-12-08.csv`)

Target: the share of **true** cases (by symptom onset) and deaths (by date of death) up to the anchor
**never** reported as confirmed. Reports still pending belong to §7, not here. One reporting-rate
distribution per metric; the other two quantities are monotone transforms of it.

**Signals triangulated.**
1. **Observed-vs-expected CFR.** Reported cumulative confirmed CFR = 6332/12758 = **49.63%**. The
   closed-case (outcome-split) CFR = 6332/(6332 + 3596) = **63.78%**. The cumulative figure is biased
   *down* by deaths still pending among the 2830 active cases; the closed-case figure is biased *up*
   because recoveries resolve more slowly than deaths. Published BDBV outbreak summaries put the true CFR
   materially below both — taking ~0.35 as a central value, r_C/r_D = 0.35/0.4963 = **0.705** on the
   cumulative read and 0.35/0.6378 = **0.549** on the closed-case read; central **≈ 0.63–0.70**. With
   r_D ≈ 0.646 this implies r_C ≈ **0.41–0.45**.
2. **Suspected cases never tested / standing suspect stock.** The Mon–Fri
   `national_suspected_cases_in_isolation` mean was essentially flat, 1168.8 → **1165.2** (−0.3%), while
   weekly confirmations *fell* 480 → 451. Suspects per unit of weekly confirmed incidence therefore rose
   2.435 → **2.583** (+6.1%); days' worth at 64.4 confirmations/day rose 17.0 → **18.1**. Mildly adverse.
   Offsetting it, the within-week path fell steadily 1244 → **1019**, the lowest reading since 2026-10-19,
   so no new backlog is accumulating. Net: **neutral to slightly adverse**. Caveat: the repo cannot
   distinguish suspects resolved by confirmation from suspects discharged or reclassified without testing.
3. **Reported-CFR drift.** Cumulative CFR drift accelerated **+0.11 → +0.52 pp/week**, and the marginal CFR
   jumped from 0.521 to **~0.62–0.64**. Taken alone this says case ascertainment is deteriorating relative
   to death ascertainment — milder and surviving cases are being missed while deaths are captured. The
   counter-read is strong, though: recoveries accelerated 19.9 → 29.2/day and the death share of resolved
   outcomes *fell* 0.643 → 0.588, which says the death surge is outcome-resolution throughput rather than
   a collapse in case capture. The cut below is sized to the net of these two readings, not the gross.
4. **Could not assess:** community-death share (no column anywhere in the repo), contact-follow-up
   completeness for DRC (the only contact data are Uganda's, 19 weeks stale, and are not transferable),
   care-seeking and access barriers, security/accessibility of affected zones, and the
   suspected-case/investigation queues (blank since 2026-08-04 / 2026-07-11). These four unassessable
   signals are the reason the bands stay as wide as they are.

**Adopted medians.** Cases **0.436** (0.444 − 0.006 for signal 3's net adverse reading, − 0.002 for
signal 2's mild deterioration in suspects-per-confirmation). Deaths **0.646** (0.635 + 0.011: the death
series caught up strongly on a *falling* case base — Mon–Sat +11.6% against cases −9.3% — which is direct
evidence of better death capture, and the lag-1 ratio's five-week climb to 0.581 points the same way).

**Ladder construction.** A **logit-normal** on the reporting rate, which respects the (0,1] bound
automatically: logit(r) = logit(median) + σ·z, **σ = 0.55 for both metrics** (unchanged — the four
unassessable signals in (4) are unchanged, so the width should not move).
Cases: logit(0.436) = ln(0.436/0.564) = ln(0.773050) = **−0.257412**. lo90: −0.257412 − 1.645 × 0.55 =
−1.162162 → r = 1/(1 + e^1.162162) = 1/4.196991 = **0.238**; hi90: −0.257412 + 0.904750 = 0.647338 →
r = 1/(1 + e^−0.647338) = 1/1.523438 = **0.656**.
Deaths: logit(0.646) = ln(1.824859) = **0.601503**. lo90 = −0.303247 → 1/2.354249 = **0.425**;
hi90 = 1.506253 → 1/1.221740 = **0.819**.

**Transforms.** `underreporting_rate` = 1 − reporting_rate and `underreporting_factor` = 1/reporting_rate,
with **bounds swapped** (e.g. cases: underreporting_rate lo90 = 1 − 0.656 = **0.344**; underreporting_
factor lo90 = 1/0.656 = **1.52**; medians map to medians, 1 − 0.436 = 0.564 and 1/0.436 = 2.29) ✔.

**Headline.** About **43.6% of true cases** and **64.6% of true deaths** are ever reported as confirmed;
i.e. roughly **2.29 true cases per confirmed case** (90% interval 1.52–4.20) and **1.55 true deaths per
confirmed death** (1.22–2.35).

**Internal CFR check.** Implied true CFR = reported CFR × (r_C/r_D) = 0.4963 × (0.436/0.646) = 0.4963 ×
0.674923 = **0.335** — squarely inside a plausible BDBV range and consistent with signal 1's 0.35 input.
On the closed-case read it is 0.6378 × 0.674923 = **0.430**, the upper bracket. The two reads straddle a
plausible truth, which is the coherence test this deliverable has to pass. Note the implied true CFR fell
slightly (0.344 → 0.335) even though the *reported* CFR rose, because the case/death reporting-rate ratio
moved further apart — that is the deliberate, and internally consistent, consequence of §6's split update.

---

## 7. Deliverable 5 — Late reporting (`forecasts/all/future_underreporting/2026-12-08.csv`)

Cohort: cases by **symptom onset** and deaths by **date of death** in Mon 2026-11-30 → Sun **2026-12-06**
**that will eventually be reported as confirmed**. Never-reported cases and deaths are excluded (they are
§6), so the denominator is the eventually-confirmed cohort — the parameterisation introduced last run and
retained here.

**Signals.**
- *Right-truncation magnitude:* **1 of 7 cohort days is unobserved** (Sun 12-06; the series ends 12-05).
  Last run had 0/7, the run before 2/7. `unreported_this_week` therefore rises mechanically relative to
  last run even with an unchanged pipeline — a **calendar effect, not a deterioration**.
- *Delay shape:* the suspect pipeline is flat-to-draining (Mon–Fri mean 1168.8 → 1165.2; within-week
  1244 → 1019) while confirmations fell. Capacity is keeping up, so a **fast catch-up** shape is retained;
  the case curve is set marginally slower than last run (F(6) 0.57 → 0.55) because confirmations fell while
  the stock did not, and the death curve marginally faster (F(6) 0.65 → 0.67) on this week's demonstrated
  death catch-up.
- *Metric difference:* deaths are confirmed faster relative to their cohort than cases, as in every prior
  run — a death occurring in an isolation/treatment setting enters the count promptly, whereas a case must
  first be detected as a suspect. This week's +11.6% Mon–Sat death block against −9.3% for cases is direct
  in-repo support.
- *Could not assess:* the actual onset-date and death-date distributions (the series is by report date
  only, with no line list and no revision history), so the delay curve below is a **structural prior** and
  is the single largest unverifiable assumption in this deliverable.

**Median schedule (structural prior).** Share of the eventually-confirmed cohort reported within d days of
onset: cases F(0…6) = 0.01, 0.05, 0.11, 0.21, 0.32, 0.44, 0.55 (median delay ≈ 5–6 days), continuing
F(7) = 0.64, F(14) = 0.905, F(21) = 0.957, F(28) = 0.975, F(35) = 0.984; deaths F(0…6) = 0.08, 0.19, 0.30,
0.42, 0.52, 0.60, 0.67 (median ≈ 4 days), continuing F(7) = 0.73, F(14) = 0.918, F(21) = 0.960,
F(28) = 0.975, F(35) = 0.984. Intermediate days are interpolated smoothly between the quoted knots.

Elapsed days **at the data state (reports published through 12-05)** by onset day are 5, 4, 3, 2, 1, 0 and
**−1** (Mon 11-30 … Sun 12-06); the last day contributes 0. The share already reported is therefore
cases (0.44 + 0.32 + 0.21 + 0.11 + 0.05 + 0.01 + 0)/7 = 1.14/7 = **0.163** → `unreported_this_week` =
**0.837**; deaths (0.60 + 0.52 + 0.42 + 0.30 + 0.19 + 0.08 + 0)/7 = 2.11/7 = **0.301** →
`unreported_this_week` = **0.699**.
Adding 7k days to each elapsed value gives cumulative reported shares at +1…+4 of
**0.7373, 0.9219, 0.9618, 0.9774** (cases) and **0.8041, 0.9331, 0.9643, 0.9776** (deaths), hence medians:

| quantity | cases | deaths |
|---|---|---|
| unreported_this_week (h 0) | **0.837** | **0.699** |
| late_report +1 | 0.7373 − 0.1629 = **0.574** | 0.8041 − 0.3014 = **0.503** |
| late_report +2 | 0.9219 − 0.7373 = **0.185** | 0.9331 − 0.8041 = **0.129** |
| late_report +3 | **0.040** | **0.031** |
| late_report +4 | **0.016** | **0.013** |
| still_unreported +4 | 1 − 0.9774 = **0.023** | 1 − 0.9776 = **0.022** |

Identity on the median scenario: 0.5744 + 0.1846 + 0.0399 + 0.0156 + 0.0226 = **0.8371** ✔ (cases);
0.5027 + 0.1290 + 0.0312 + 0.0133 + 0.0224 = **0.6986** ✔ (deaths).
still_unreported medians: cases **0.263, 0.078, 0.038, 0.023**; deaths **0.196, 0.067, 0.036, 0.022**.

**Scenario family for the quantiles.** Each scenario is indexed by its own `unreported_this_week` value u,
drawn logit-normally (cases μ = logit(0.837) = 1.636074, **σ = 0.31** → lo90 **0.755**, hi90 **0.895**;
deaths μ = logit(0.699) = 0.842540, **σ = 0.33** → lo90 **0.574**, hi90 **0.800**). Both σ are raised on
last run (0.28 / 0.30) for the one truncated day and, for deaths, the catch-up-versus-real ambiguity.
Within each scenario the backlog drains at rates tied to u — **a bigger backlog also drains proportionally
more slowly** — via ρ_k(u) = ρ_k(median) × (u/u_med)^λ_k with λ = 1.25, 0.60, 0.35, 0.20, giving closed
forms still_+1 = 0.2627 r^2.25, still_+2 = 0.0781 r^2.85, still_+3 = 0.0382 r^3.20,
still_+4 = 0.0226 r^3.40 (cases; r = u/0.837), and 0.1959 r^2.25, 0.0669 r^2.85, 0.0357 r^3.20,
0.0224 r^3.40 (deaths; r = u/0.699). late_+k = still_+(k−1) − still_+k with still_+0 = u, so **the two
identities hold exactly on every scenario**. Both still_+k and late_+k are strictly increasing in u over
the realised range (d(late_+1)/dr = 0.837 − 2.25 × 0.2627 r^1.25 = 0.837 − 0.591 r^1.25 > 0 for r ≤ 1.07;
d(late_+2)/dr ∝ 0.591 r^1.25 − 0.223 r^1.85 > 0), so the quantile levels line up and the ladders can be
read off scenario by scenario.
*Worked (cases hi90):* u = 0.895, r = 1.069295, ln r = 0.066994; still_+1 = 0.2627 × e^{2.25 × 0.066994} =
0.2627 × 1.162694 = **0.305**; late_+1 = 0.895 − 0.305 = **0.590**; still_+2 = 0.0781 × e^{2.85 × 0.066994}
= 0.0781 × 1.210381 = **0.095**; late_+2 = 0.305 − 0.095 = **0.211**; and so on.

**Checks:** still_unreported non-increasing in k at every quantile level (cases hi90 0.305 ≥ 0.095 ≥ 0.047
≥ 0.028; cases lo90 0.208 ≥ 0.058 ≥ 0.027 ≥ 0.016; deaths hi90 0.265 ≥ 0.098 ≥ 0.055 ≥ 0.035) ✔;
still_unreported ≤ unreported_this_week at every level ✔; all fractions in [0,1] ✔. Because quantiles of a
sum are not the sum of quantiles, the identities hold only approximately off the median, as specified.

---

## 8. Cross-deliverable coherence

**Numbers ↔ turning points.** The regime probabilities are the predictive mass of the **same** §3.3 ladder
in the §4.2 bins, interpolated along all 19 points, with the lower tails taken from the same log-normal
when the boundary falls below lo90. Nothing is classified from the median alone. The §4.2 "now" (454/273)
*is* the §3.2 base, so the bins and the medians share one origin. The one extra step this run is putting
the +1 ladder on a weekly basis by subtracting the fixed Sunday-12-06 estimate (59 / 29) — documented in
§4.2, including the direction of the approximation it introduces. The median case path lands in
`continued_trend` at every horizon — consistent with §3.1's case Rt ≈ 0.99 and the −0.95%/wk path — which
is why `any_substantial_change` for cases falls back to 0.51–0.71 from last run's 0.52–0.67 shape with
much more `peak_decline` at +1. For deaths, `any_substantial_change` is higher still (0.53–0.79) because
the metric is currently moving *against* its own medium-run decline.

**Numbers ↔ underreporting.** §3 forecasts **reported** counts, so §6's ascertainment level enters them
only through *changes* over the window. **I assume stable ascertainment across 12-06 → 2027-01-03**: no new
testing-capacity event is recorded in the repo, the suspect stock is flat at its October baseline, and the
small §6 adjustments (cases −0.008, deaths +0.011) describe the *level already realised* up to the anchor,
not a trend assumed to continue. The reported death-to-case relationship is kept consistent with the
*different* ascertainment of the two metrics: the forecast marginal CFR (0.569–0.576) is a **reported**
ratio and is deliberately held near the observed reported values, not pushed toward the §6-implied true CFR
of 0.335; the gap between them is exactly the r_C/r_D = 0.675 ratio from §6 (0.4963 × 0.675 = 0.335), so
the two files are two consistent views of one process rather than two different CFR assumptions. The §6
split update (cases down, deaths up) and the §3 split path (cases down, deaths up) are the **same
observation** read in two registers, which is the main coherence gain of running them together.

**Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
arrive (56.4% of true cases, 35.4% of true deaths), §7 the delay among those that do. Implied share of the
cohort's **true** cases reported by +k = reporting_rate × (1 − still_unreported_+k):
cases 0.436 × 0.737 = **0.321** at +1, then 0.402, 0.419, 0.436 × 0.977 = **0.426** at +4;
deaths 0.646 × 0.804 = **0.519** at +1, then 0.603, 0.623, 0.646 × 0.978 = **0.632** at +4. Each converges
from below to its §6 all-time reporting rate (0.436 / 0.646) without exceeding it, which is exactly what it
should do.

**Late reporting ↔ numbers.** Late reports arriving inside 12-06 → 2027-01-03 are **part of** the reported
counts in §3. The assumed backlog arrival is consistent between the two: §7 puts 57% of the current
cohort's missing case reports and 50% of its missing death reports into the week to 12-13, which is why
§3.2's +1 weekly case value (450) is held essentially level with the base rather than stepped down by the
full −0.95%/wk, and why the +1 death value (264) is not cut to the four-week CFR. Conversely, the recent
*dip* in cases is read in light of §7: with a ~5–6-day median case delay, a genuine incidence turn shows in
the reported series about a week late, so part of the w/e 12-06 fall reflects onsets in the week to 11-29 —
which is the same cohort whose deaths are now arriving and driving the death rise. **The dip and the death
surge are one phenomenon seen at two delays**, and that identification is what keeps §3's case and death
paths from contradicting each other.

**Spillover ↔ the rest.** §5 uses the same anchor (2026-12-05) and the same hotspot read. The DRC
trajectory enters each neighbour's probability through the exposure-intensity factor ×0.9720, which is
computed directly from §3.2's Σ new (1834) and §3.3's horizon structure; the retirement of the
eastern-corridor ×1.04 tilt is the spillover-side expression of §4's move back to `continued_trend` for
cases. The death rise is deliberately **not** passed through to §5, because §8's "one phenomenon at two
delays" reading identifies it as a lagging readout of cases already counted rather than new border-ward
exposure — the same logic that caps §3's marginal CFR at the closed-case ceiling.

### Self-check

| deliverable | rows | checks |
|---|---|---|
| numbers | **16** | interval ordering at all 19 levels ✔; cumulative ≥ 12758 / 6332 and non-decreasing across horizons at every quantile ✔; `+1` cumulative = anchor + `+1` new at every quantile ✔; non-negative integers ✔ |
| turning_points | **40** | CT + ASC = 1 and ASC = PD + PL + RA at all 8 metric×horizon cells ✔; regimes on new cases / new deaths, each from its own series ✔; probabilities from the Numbers ladder (weekly-rebased at +1) ✔; non-monotone across k, as permitted ✔ |
| spread | **80** | non-decreasing across +1…+4 ✔; local ≤ imported in all 40 pairs ✔; max_i p_i ≤ ANY ≤ min(1, Σp) at all 8 ANY cells ✔; 3 dp ✔ |
| underreporting | **6** | reporting_rate ∈ (0,1] ✔; underreporting_rate = 1 − rr with bounds swapped ✔; factor = 1/rr with bounds swapped ✔; ascending ✔ |
| future_underreporting | **18** | identities exact on every scenario ✔; still_unreported non-increasing in k and ≤ unreported_this_week at every quantile ✔; fractions ∈ [0,1] ✔ |

Headers match the specified column lists exactly. `forecast_date` = 2026-12-08, `anchor_date` = 2026-12-05,
`days_from_anchor` ∈ {8,15,22,29} and `horizon_date` ∈ {2026-12-13, 2026-12-20, 2026-12-27, 2027-01-03}
are **identical in every CSV that carries them**; `current_week_ending` = 2026-12-06 and
`horizon_week_ending` matches `horizon_date` at the same +k. Every current-outbreak figure traces to
`data/processed/DRC_numerical_data_daily.csv` (or its metadata JSON) or the two Uganda files listed in §1;
every CSV value traces to a worked calculation above. The one non-published quantity used anywhere — the
Sunday 2026-12-06 increment — is estimated in §3.1 from three stated estimators and is flagged at every
point of use.
