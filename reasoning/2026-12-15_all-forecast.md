# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-12-15 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, delay-distribution shape, holiday-calendar effect, bin widths, dependence
assumption) are flagged as **structural priors**.

**Headline: last week's death spike was a one-off backlog flush and it has fully unwound. The Sunday
2026-12-06 increment, which last run had to estimate at 59 cases / 29 deaths, published at 82 / 52 — so
w/e 12-06 was 474 cases / 302 deaths, not 451 / 279. The following six days then fell back hard on deaths
(Mon–Sat 250 → 214, −14.4%) and only mildly on cases (392 → 370, −5.6%, and Mon–Fri actually rose
302 → 318, +5.3%). The lag-1 death-to-case ratio, which had climbed five weeks to 0.629, dropped to 0.508.
Both metrics are now back on one shallow-decline story: cases Rt ≈ 0.98, deaths Rt ≈ 1.03, marginal CFR
≈ 0.566 against a closed-case ceiling of 0.639.**

**The anchor is again a Saturday (2026-12-12)**, so the **+1 horizon is again an 8-day bridge**
(12-13 → 12-20) containing one estimated day (Sun 12-13), and the **late-reporting cohort week is again
6 of 7 days observed**. The structure is identical to last run's, which makes the two directly comparable.

**New this run: the horizon window spans Christmas and New Year.** +2 (12-21→12-27) contains Fri 12-25 and
+3 (12-28→01-03) contains Fri 01-01. The outbreak began in May 2026 so the repo contains **no December
precedent**; a mild reporting dip-and-rebound is carried in the medians as a flagged structural prior and,
more importantly, as extra interval width at +2…+4.

**Headline numbers.** Anchor 2026-12-12: **13210 confirmed cases, 6598 confirmed deaths**. Estimated
w/e 12-13 level **426 cases / 241 deaths**; adopted projection base **439 cases / 252 deaths**. Adopted case
path ≈ **−1.35%/week** plus a holiday calendar factor; deaths carried by a marginal-CFR glide 0.562 → 0.550.
+1 new (8-day bridge) **490 cases / 271 deaths**; +4 cumulative **14958 / 7579** at 2027-01-10.

---

## 0. Prior-round score (2026-12-08 run, anchor 2026-12-05 = 12758 / 6332)

That run's **+1 horizon was 2026-12-13**, which is **not yet published** — the series stops at 12-12. The
+1 bridge (12-06 → 12-13, 8 days) is therefore **7/8 observed**; the score below uses the observed seven
days plus this run's Sunday-12-13 estimate (§3.1: 56 cases, 27 deaths) and is flagged as such.

| metric | prior +1 median | realised (7/8 obs + est) | vs median | σ used | z | percentile |
|---|---|---|---|---|---|---|
| cases, +1 new (8-day bridge) | 509 | 13210 − 12758 = 452, + 56 = **508** | **−0.2%** | σ_dn 0.1450 | −0.014 | **≈ 49.4th** |
| deaths, +1 new (8-day bridge) | 293 | 6598 − 6332 = 266, + 27 = **293** | **0.0%** | — | 0.000 | **50.0th** |

Arithmetic: cases ln(508/509) = −0.001966; /0.1450 = −0.0136 → Φ ≈ 0.4946. Deaths exact on the median.

**This is the best +1 pair in the thirteen-round record** — and it is worth being precise about *why*,
because the internal structure was wrong even though the total was right:

| prior-run component | prior value | realised | error |
|---|---|---|---|
| Sun 2026-12-06 increment | 59 cases / 29 deaths | **82 / 52** | **+39% / +79%** |
| w/e 2026-12-06 weekly level | 451 / 279 | **474 / 302** | +5.1% / +8.2% |
| w/e 2026-12-13 weekly level | 450 / 264 | **≈426 / ≈241** (6/7 obs) | −5.3% / −8.7% |
| 8-day bridge total | 509 / 293 | **508 / 293** | **−0.2% / 0.0%** |
| marginal CFR on the +1 increment | 0.5757 | 293/508 = **0.5768** | +0.2% |
| cumulative CFR drift | +0.27 pp/wk (anchor→+1) | 0.49947 vs 0.49632 over 7 d = **+0.32 pp/wk** | mildly low, good |
| suspect-in-isolation Mon–Fri mean | assumed flat at ~1165 | **1060.8** (−9.0%) | over |
| spillover ANY imported by 12-13 | 0.066 | no neighbour case in repo → **did not occur** | consistent |

**What I learn and what I changed.**
1. **The Sunday estimator is biased low when the preceding Saturday is high, and vice-versa.** Last run
   discarded estimator (b) (Sunday ÷ Saturday) because Sat 12-05 was an outlier high (90); the actual
   Sunday was *also* high (82), i.e. the Saturday was signal, not a batch that would depress Sunday.
   This run Sat 12-12 is *low* (52), and (b) reads low (48) while (a)/(c) read ~58. I therefore give (b)
   **weight 0.20** rather than discarding it — a symmetric treatment — landing on 56 (§3.1).
2. **Two offsetting errors cancelled.** Because the Sunday was under-estimated and the next week
   over-estimated, the 8-day total came out right. I do not treat the total's accuracy as validating the
   level split. The main consequence is that **the base-level blend now puts less weight on the single
   latest week** and more on the 14-day block and the fitted-at-now value (§3.2).
3. **The death "catch-up at the ceiling" read was correct and is retained.** Last run capped the marginal
   CFR below the closed-case ceiling (0.638) and refused to extrapolate the +7.7%/wk short fit. Deaths duly
   fell back 302 → ~241 and the lag-1 ratio fell 0.629 → 0.508. **The same discipline is applied again**:
   the direct death fits now read ~265 at +1 and I take 244.
4. **Underreporting: partially reverse last week's split update.** Last run cut the case reporting rate
   0.444 → 0.436 and raised the death rate 0.635 → 0.646 on the CFR drift. That drift has decelerated
   (+0.537 → +0.265 pp/wk) and the lag-1 ratio reverted, so the drift was a death-reporting pulse, not a
   case-capture collapse. Cases go **0.436 → 0.441**, deaths **0.646 → 0.640** (§6).
5. **σ ladder: widened at +2…+4 for the holiday calendar, held at +1.** The +1 structure is identical to
   last run's and last run's +1 was essentially exact, so there is no case to change it. Deaths widen more
   because the realised weekly log-ratio sd rose 0.127 → **0.164** after the 302/241 round trip.
6. **Spillover is almost unchanged**, by arithmetic rather than by inertia: lower exposure intensity
   (×0.951) and a longer neighbour case-free base (×0.961) are offset by longer post-cutoff windows
   (×1.117 … ×1.020) and a modest festive-movement tilt (×1.00 … ×1.08). Net multipliers 1.021 / 1.002 /
   1.014 / 1.007 (§5).

**Run record (+1 cell):** over, over, UNDER, under, UNDER, (cases on / deaths badly under), BOTH ON TARGET,
both under, cases dead-on / deaths mildly over, both mildly under, both over, cases on (40th) / deaths
materially over (77th), **now both essentially exact (49th / 50th)**. Thirteen rounds, one excursion
outside lo20–hi20.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-12-12** (last data line 205). Monotone wherever populated. Every date 2026-11-03 → 2026-12-12 carries non-blank cases, deaths, recovered and isolation — **no gap in the last 40 days**. The `national_cumulative_suspected_*` and `..._under_investigation` columns are empty throughout the recent window |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard, snapshots 2026-07-21 and **2026-07-28**: cum cases **20**, cum deaths **2**, recoveries 18, **imported 15, local 5**, contacts listed 831 / completed-21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 2482 → 3525. **No change in 20 weeks** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases in this outbreak; last non-zero day **2026-06-21** (cumulative 20), zeros thereafter |
| `data/processed/outdated_INSP_reports.csv` | Logged SitRep supersessions; unchanged, newest 2026-10-05 |
| `reasoning/2026-12-08_all-forecast.md`, `forecasts/all/spread/2026-12-08.csv` | Prior companion round — used as a prior, scored in §0, revised throughout. **Not copied.** Earlier rounds consulted for the run record only |

Per the runtime contract, the three single-target agents' 2026-12-15 outputs (`forecasts/numbers/`,
`forecasts/underreporting/`, `forecasts/future_underreporting/` and `reasoning/2026-12-15_*.md`) were
**not opened**; this is an independent parallel estimate on the same frame.

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are **never** added to the target.
There are no WHO or aggregator series in the repo, so no cross-source disagreement can arise; the DRC
series is the sole reference for every count in all five CSVs.

**Interpolations required: ONE.** Sunday **2026-12-13** is not published. Its increment is estimated in
§3.1 (cases **56**, deaths **27**) by three competing estimators, and the spread between them is carried
into σ. Every other number in §3 is a difference of two published cumulative values.

**Safety scope.** Only population-level surveillance aggregates (counts, rates, reporting completeness,
delays) and published epidemiological summaries are used. No laboratory, diagnostic, clinical-management,
sample-handling or pathogen-handling material is used, retrieved, restated or reconstructed from any
source. Where a source mixes such material with public-health context, only the high-level epidemiological
aggregate is used. Nothing here is operational guidance.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-12-15**; information cutoff **2026-12-15T06:08Z**.
  Check: 2026-01-01 = Thursday, not a leap year, days through November = 334. doy(12-15) = 349;
  (349−1) mod 7 = 348 − 343 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(12-13) = 347; (347−1) mod 7 = 346 − 343 = 3 → Thu + 3 = **Sunday** ✔.
  doy(12-12) = 346 → (345) mod 7 = 2 → Thu + 2 = **Saturday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-12-12** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series. **Anchor: 13210 cases, 6598 deaths.**

| horizon | horizon_date | days_from_anchor | `new` interval | length |
|---|---|---|---|---|
| +1 | 2026-12-20 | **8** | 12-13 → 12-20 | 8 d (bridge) |
| +2 | 2026-12-27 | **15** | 12-21 → 12-27 | 7 d (contains Fri 12-25) |
| +3 | 2027-01-03 | **22** | 12-28 → 01-03 | 7 d (contains Fri 01-01) |
| +4 | 2027-01-10 | **29** | 01-04 → 01-10 | 7 d |

  doy 354, 361, 368 (=2027-01-03), 375 (=2027-01-10); (d−1) mod 7 = 3 each → all Sundays ✔.
  354−346 = 8, 361−346 = 15, 368−346 = 22, 375−346 = 29 ✔.
- `current_week_ending` = **2026-12-13** (latest Sunday on or before 12-15). Cohort week Mon 12-07 →
  Sun 12-13, **6/7 observed** (12-07 … 12-12). Its +1…+4 end 12-20, 12-27, 2027-01-03, 2027-01-10 =
  `horizon_date` at the same +k ✔.
- **Neighbour set:** Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan,
  Tanzania, **Uganda**, Zambia, plus `ANY_NEIGHBOUR`. Countries with only isolated imported or medevac
  cases and no DRC land border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is in any median**. The August peak,
  September trough, seven-week plateau, four-week autumn decline, the upturn to w/e 11-29, last week's
  death pulse and the current shallow decline are attributed to non-pharmaceutical response (case finding,
  isolation, safe burial), chain depletion and reporting-pipeline dynamics; the repo gives no measure of
  response intensity, so any effect size is inferred only from the trajectories — stated as a limitation.
  There is no in-repo evidence either way about a new intervention starting in-window; that possibility is
  carried in the **lower tail** of §3.4, not the median.

---

## 3. Deliverable 1 — Numbers (`forecasts/all/numbers/2026-12-15.csv`)

### 3.1 The series, and the one estimated day

**Daily increments, 2026-12-06 → 2026-12-12** (differences of published cumulative values):

| date | day | cases | deaths | isolation stock |
|---|---|---|---|---|
| 12-06 | Sun | 12840−12758 = **82** | 6384−6332 = **52** | 970 |
| 12-07 | Mon | 12888−12840 = **48** | 6416−6384 = **32** | 1013 |
| 12-08 | Tue | 12956−12888 = **68** | 6445−6416 = **29** | 1073 |
| 12-09 | Wed | 13037−12956 = **81** | 6495−6445 = **50** | 1082 |
| 12-10 | Thu | 13105−13037 = **68** | 6545−6495 = **50** | 1053 |
| 12-11 | Fri | 13158−13105 = **53** | 6575−6545 = **30** | 1083 |
| 12-12 | Sat | 13210−13158 = **52** | 6598−6575 = **23** | 1082 |

Mon–Fri block: cases 48+68+81+68+53 = **318** (prior week 302, **+5.3%**); deaths 32+29+50+50+30 = **191**
(prior week 207, **−7.7%**).
Mon–Sat block: cases **370** (prior 392, **−5.6%**); deaths **214** (prior 250, **−14.4%**).
Rolling-7 to 12-12: cases **452** (vs 440 to 12-05, **+2.7%**); deaths **266** (vs 276, **−3.6%**).
Note the Mon–Sat case fall is almost entirely one day: Saturdays read 60 (11-14), 59 (11-21), 64 (11-28),
**90** (12-05), **52** (12-12). The 90 was the outlier; 52 is mildly low against the 61 three-week norm.

**The one estimated day (Sun 2026-12-13).** Three estimators, built from the four clean recent
Sunday-weeks (w/e 11-15, 11-22, 11-29, 12-06):

*(a) Sunday ÷ Mon–Sat mean.* Cases 56/64.33 = 0.871; 65/64.83 = 1.003; 48/72.00 = 0.667;
82/65.33 = 1.255. Mean **0.949**, sd 0.246 (CV 26%). Applied to this week's Mon–Sat mean 370/6 = 61.67 →
**58.5**.
*(b) Sunday ÷ Saturday.* 56/60 = 0.933; 65/59 = 1.102; 48/64 = 0.750; 82/90 = 0.911. Mean **0.924**.
Applied to Sat 12-12 = 52 → **48.0**.
*(c) Sunday share of the full week.* 56/442 = 0.1267; 65/454 = 0.1432; 48/480 = 0.1000; 82/474 = 0.1730.
Mean **0.1357** → week = 370/0.8643 = 428.1, Sunday ≈ **58.1**.

Per §0 lesson 1 the three are blended **0.40 / 0.20 / 0.40** rather than (b) being discarded:
0.40×58.5 + 0.20×48.0 + 0.40×58.1 = 23.40 + 9.60 + 23.24 = 56.24 → **adopted Sunday = 56 cases**, giving
**w/e 12-13 = 370 + 56 = 426**. The 418–435 spread across estimators is carried into σ.

Deaths, same three: (a) ratios 0.701, 0.608, 0.696, 1.248 → mean 0.813 × (214/6 = 35.67) = **29.0**;
(b) ratios 0.694, 0.629, 0.839, 1.209 → mean 0.843 × Sat 23 = **19.4**; (c) shares 0.1046, 0.0921, 0.1040,
0.1722 → mean 0.1182 → week 214/0.8818 = 242.7, Sunday ≈ **28.7**. Blend 0.40/0.20/0.40 = 11.60 + 3.88 +
11.48 = 26.96 → **adopted 27 deaths**, giving **w/e 12-13 = 214 + 27 = 241**.

**Sunday-to-Sunday weekly series used for the fits** (all published except the last, part-estimated):

| week ending | cum cases | new cases | cum deaths | new deaths | same-week d/c |
|---|---|---|---|---|---|
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-09-06 | 6686 | 586 | 3226 | 276 | 0.471 |
| 2026-09-13 | 7258 | 572 | 3510 | 284 | 0.497 |
| 2026-09-27 | 8116 | **383 ← trough** | 3924 | **192 ← trough** | 0.501 |
| 2026-10-04 | 8603 | 487 | 4148 | 224 | 0.460 |
| 2026-10-11 | 9066 | 463 | 4381 | 233 | 0.503 |
| 2026-10-18 | 9552 | 486 | 4602 | 221 | 0.455 |
| 2026-10-25 | 10060 | 508 | 4887 | 285 | 0.561 |
| 2026-11-01 | 10532 | 472 | 5126 | 239 | 0.506 |
| 2026-11-08 | 10990 | 458 | 5354 | 228 | 0.498 |
| 2026-11-15 | 11432 | 442 | 5593 | 239 | 0.541 |
| 2026-11-22 | 11886 | 454 | 5832 | 239 | 0.526 |
| 2026-11-29 | 12366 | 480 | 6082 | 250 | 0.521 |
| 2026-12-06 | 12840 | **474** | 6384 | **302** | **0.637** |
| **2026-12-13** | (13266 est) | **426 est** | (6625 est) | **241 est** | **0.566** |

**Log-linear fits on the Sunday weekly series** (%/week, last point = 426 / 241):

| points | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|
| cases | **−5.79** | −2.01 | −0.31 | −0.28 | −0.56 | **−1.23** | −1.18 | −0.82 |
| deaths | −1.82 | +2.16 | +2.54 | **+2.97** | +2.28 | +0.32 | +1.10 | +1.15 |

Worked, cases 8-pt (508, 472, 458, 442, 454, 480, 474, 426; x = −3.5…3.5, Σx² = 42):
Σxy = 3.5(ln426 − ln508) + 2.5(ln474 − ln472) + 1.5(ln480 − ln458) + 0.5(ln454 − ln442)
= 3.5(6.054439 − 6.230481) + 2.5(0.004229) + 1.5(0.046917) + 0.5(0.026787)
= −0.616147 + 0.010573 + 0.070376 + 0.013394 = −0.521804; /42 = −0.0124239 → **−1.23%/wk**.
Worked, deaths 6-pt (228, 239, 239, 250, 302, 241; Σx² = 17.5):
Σxy = 2.5(ln241 − ln228) + 1.5(ln302 − ln239) + 0.5(ln250 − ln239)
= 2.5(0.055452) + 1.5(0.233963) + 0.5(0.044997) = 0.138630 + 0.350945 + 0.022499 = 0.512074;
/17.5 = 0.0292614 → **+2.97%/wk**.

**A smoothed cross-check that is immune to the Sunday estimate — 14-day blocks** (pure differences of
published cumulatives; the 2026-11-02 gap is handled automatically by differencing):

| 14-day block | cases | weekly equiv | deaths | weekly equiv |
|---|---|---|---|---|
| 10-18 → 10-31 | 10467 − 9455 = 1012 | 506.0 | 5103 − 4561 = 542 | 271.0 |
| 11-01 → 11-14 | 11376 − 10467 = 909 | 454.5 | 5568 − 5103 = 465 | 232.5 |
| 11-15 → 11-28 | 12318 − 11376 = 942 | 471.0 | 6056 − 5568 = 488 | 244.0 |
| 11-29 → 12-12 | 13210 − 12318 = 892 | 446.0 | 6598 − 6056 = 542 | 271.0 |

Log-linear on the four case points (x = −1.5…1.5, Σx² = 5):
Σxy = 1.5(ln446 − ln506) + 0.5(ln471 − ln454.5) = 1.5(−0.126217) + 0.5(0.035660) = −0.171496; /5 =
−0.0342992 per 2-week step → **−1.71%/week**. The same fit on deaths gives Σxy = 0 + 0.5(0.048278) =
0.024139; /5 → +0.0048278 per 2-week step → **+0.24%/week, i.e. flat**.

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 0.888 (3-pt) / 0.960 / 0.994 / 0.995 / 0.989 / **0.976** / 0.977 / 0.984 → excluding the 3-pt,
**range 0.960–0.995, central ≈ 0.98**; deaths 0.964 / 1.044 / 1.051 / **1.060** / 1.046 / 1.007 / 1.022 /
1.023 → **range 0.96–1.06, central ≈ 1.03**. The two metrics are no longer pointing opposite ways; the
divergence that dominated last run has closed.

**Counterweights that shape the bands.**
(a) *The death pulse unwound.* The lag-1 death-to-case ratio (deaths in week t ÷ cases in week t−1) reads
    0.483 (11-08), 0.522, 0.541, 0.551, **0.629** (12-06), **0.508** (12-13 est). Five rises then a sharp
    reversion. The closed-case (outcome-split) CFR at 12-12 is 6598/(6598+3721) = 6598/10319 = **0.6394**,
    essentially unchanged from 0.6378 at 12-05: the ceiling held, and the marginal ratio bounced off it.
(b) *Active pool turned back up.* cases − deaths − recovered: 2772 (11-22) → 2863 (11-29) → 2844 (12-06) →
    13210 − 6598 − 3721 = **2891** (12-12). The one-week decline reversed. Resolutions over 12-07…12-12
    (214 deaths + 109 recoveries = **323** in 6 d = 53.8/day) now run *below* new confirmations
    (370/6 = 61.7/day), against 70.4 vs 67.7/day the week before. The reservoir is not being drawn down.
(c) *Recoveries slowed*: 3612 → 3721 = **109 in 6 days = 18.2/day**, against 27.3/day the week before.
    Death share of resolved outcomes 214/323 = **0.663**, up from 0.613 — but on a much smaller resolution
    volume. Read together with (a) and (b): **last week's throughput burst ended, not a change in
    outcomes.** This is the main reason the death path is not extrapolated at the +3%/wk the 5/6/7-point
    fits imply.
(d) *Suspect stock.* Mon–Fri `national_suspected_cases_in_isolation` mean fell 1165.2 → **1060.8**
    (−9.0%), roughly in step with weekly confirmations (474 → 426, −10.1%). Suspects per unit of weekly
    confirmed incidence 2.458 → **2.490** (+1.3%), essentially flat; days' worth at 60.9
    confirmations/day ≈ 17.4. **Neutral.**
(e) *Investigation queue / suspected-case columns* — blank throughout the recent window; **cannot assess**.
(f) *Publication reliability.* One missing week-end day (12-13) and one missing Monday (12-14); otherwise
    no gaps since 11-03 and no new supersession.
(g) *Holiday calendar.* +2 and +3 contain 12-25 and 01-01. No in-repo December precedent exists for this
    outbreak. Structural prior: a mild reporting dip in those two weeks with partial catch-up at +4.

**Read adopted:** reported confirmed cases peaked at 640 (w/e 08-16), troughed at 383 (09-27), held a
seven-week plateau at ~463–508, fell to 442, rose to 480, and are now easing along a shallow
**≈ −1.3 to −1.7%/week** path with Rt ≈ 0.98. Reported confirmed deaths peaked at 367, troughed at 192,
spiked to 302 on a one-week backlog flush and have reverted to ~241, with the marginal CFR back at ~0.566
and the long-run drift flat. No pharmaceutical effect invoked.

### 3.2 Central paths

**Cases — the base.** Three independent reads of the *current* weekly level:

1. *Raw estimate* for w/e 12-13 = **426** (13% of it estimated).
2. *Fitted-at-now*, i.e. each log-linear fit evaluated at its own last x. Worked (7-pt): mean(ln y) =
   42.882688/7 = 6.126098; slope −0.0055881; x = 3 → ln ŷ = 6.126098 − 0.016764 = 6.109334 →
   426 × exp(6.109334 − 6.054439) = 426 × 1.056429 = **450.0**. Same for 5-pt **452.0**, 8-pt **443.9**,
   10-pt **448.8**; mean **448.7**. (All four sit above 426 because 426 is a negative residual.)
3. *Two-week mean* (474, 426) = **450.0**.

Blend **0.45 / 0.30 / 0.25** (raw weighted down from last run's 0.50 per §0 lesson 2):
0.45×426 + 0.30×448.7 + 0.25×450 = 191.70 + 134.61 + 112.50 = 438.81 → **adopted base 439**.
Independent corroboration: the last 14-day block averages 446/week centred near 12-05/12-06; carried
forward one week at the 14-day-fit rate (−1.71%) gives 446 × 0.9829 = **438.4** ✔.

**Trend.** Adopted weekly ratios **0.988, 0.987, 0.986, 0.985** (mean ≈ −1.35%/wk). This sits between the
8/9/10-point Sunday fits (−1.23/−1.18/−0.82) and the 14-day block fit (−1.71), and is steeper than last
run's −0.95%. The 3/4-point fits (−5.8/−2.0) are discounted because they hinge entirely on the one
part-estimated point; the 5/6/7-point fits (−0.3 to −0.6) are discounted because they straddle the
backlog-inflated 480/474 pair.

**Holiday calendar factor** (structural prior, no in-repo precedent): **1.000, 0.990, 0.975, 1.015** at
+1…+4. Net over +2…+4 = 0.990 × 0.975 × 1.015 = 0.9797 — a ~2% drag, i.e. most of the dipped reports are
assumed to arrive later in the window rather than to be lost, with a small residue pushed beyond 01-10.

| w/e | trend level | × holiday | adopted |
|---|---|---|---|
| 2026-12-13 | 439 (base) | — | **439** |
| 2026-12-20 | 439 × 0.988 = 433.7 | ×1.000 | **434** |
| 2026-12-27 | 433.7 × 0.987 = 428.1 | ×0.990 = 423.8 | **424** |
| 2027-01-03 | 428.1 × 0.986 = 422.1 | ×0.975 = 411.6 | **412** |
| 2027-01-10 | 422.1 × 0.985 = 415.8 | ×1.015 = 422.0 | **422** |

- **+1 `new` (8-day bridge 12-13 → 12-20) = Sun 12-13 estimate (56) + w/e 12-20 (434) = 490.**
- +2 **424**; +3 **412**; +4 **422**.
- Cumulative: 13210 + 490 = **13700**; +424 = **14124**; +412 = **14536**; +422 = **14958**.
  Σ new = 490+424+412+422 = 1748 = 14958 − 13210 ✔.
- Daily sanity: 1748/29 = **60.3/day** vs the observed Mon–Sat 61.7/day (−2.3%) and the rolling-7 to 12-12
  64.6/day (−6.7%); mean horizon weekly level 1692/4 = 423 vs base 439 = −3.6%, against trend −1.35%/wk ×
  2.5 weeks = −3.4% plus the ~2% holiday drag spread over the window ✔.

**Deaths — the base.** Same three reads: raw **241**; fitted-at-now (7-pt 264.7, 8-pt 254.6, 5-pt 266.1,
10-pt 259.6; mean **261.3**); two-week mean (302, 241) = **271.5**. Here the two-week mean is distorted by
the flush, so the blend is **0.55 / 0.30 / 0.15**: 0.55×241 + 0.30×261.3 + 0.15×271.5 = 132.55 + 78.39 +
40.73 = 251.67 → **adopted base 252**.

**Two CFR routes, blended 0.50 / 0.50.**
*Route A (same-week marginal CFR on the case path).* Observed same-interval CFR: 0.455 (10-18), 0.561,
0.506, 0.498, 0.541, 0.526, 0.521, **0.637** (12-06), **0.566** (12-13 est). Four-week robust
(11-22…12-13) = (239+250+302+241)/(454+480+474+426) = 1032/1834 = **0.5627**; eight-week (10-25…12-13) =
2023/3714 = **0.5447**; latest week 241/426 = **0.566**; rolling-7 to 12-12 266/452 = **0.588**.
Adopted glide **0.562, 0.558, 0.554, 0.550** — starting essentially at the four-week/latest consensus and
decaying ~0.004/week toward, but not to, the eight-week base.
→ 0.562 × 434 = **243.9**; 0.558 × 424 = **236.6**; 0.554 × 412 = **228.2**; 0.550 × 422 = **232.1**.
*Route B (lag-1 CFR on the lagged case path).* Lag-1 ratios 0.541, 0.551, 0.629, **0.508**; four-week mean
2.229/4 = **0.557**. Adopted lag-1 glide 0.555, 0.553, 0.551, 0.549 applied to the *previous* week's cases
(426, 434, 424, 412): → **236.4**; **240.0**; **233.6**; **226.2**.
*Weighting:* 0.50/0.50 — the two differ only in lag assumption and the repo has no line list to separate
them. Blend: **240.2, 238.3, 230.9, 229.2**.

*Cross-check against the direct death trend, and the final nudge.* Fits one step beyond at w/e 12-20:
5-pt 272.9, 7-pt 270.7, 8-pt 255.5, 10-pt 262.5; mean **265.4** — about 10% above the CFR blend, pulled up
by the 302. Per §0 lesson 3 the CFR route dominates, but the direct fits are not zero evidence: a
**0.85 / 0.15** blend lifts the CFR path by ~1.7%. Adopted death path: **244, 242, 235, 233**.

- **+1 `new` (8-day bridge) = Sun 12-13 estimate (27) + w/e 12-20 (244) = 271.**
- +2 **242**; +3 **235**; +4 **233**.
- Cumulative: 6598 + 271 = **6869**; +242 = **7111**; +235 = **7346**; +233 = **7579**.
  Σ new = **981** = 7579 − 6598 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **6598/13210 = 49.947%**, against 49.720% at 12-06 → drift
  **+0.227 pp over 6 days = +0.265 pp/week**, down sharply from +0.537 the week before.
- Forecast cumulative CFR: 6869/13700 = **50.139%** → 7111/14124 = **50.347%** → 7346/14536 = **50.537%**
  → 7579/14958 = **50.663%**. Step drifts +0.17 pp/wk (anchor → +1, over 8 days), then +0.21, +0.19,
  +0.13 — flat-to-decelerating, consistent with a marginal CFR settling near 0.55.
- Forecast marginal CFR on cumulative increments: 271/490 = **0.5531**; 513/914 = **0.5613**;
  748/1326 = **0.5641**; 981/1748 = **0.5612** — all inside the observed same-interval range 0.455–0.637,
  above the eight-week base 0.5447, and all below the closed-case ceiling **0.6394**. *This is the most
  consequential death judgement:* holding the latest rolling-7 ratio 0.588 would put +4 weekly deaths at
  ~248 (≈ hi20); holding the eight-week 0.5447 would put it at ~230 (≈ median − 1%).

### 3.3 Intervals — construction, and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z), with **σ_up > σ_dn** (mild right skew) because the counting process is
bounded below by zero and batch releases are a demonstrated mechanism (11-17 +109; 12-05 +90; 12-06 +82).
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253,
45th −0.126, 50th 0, mirrored above. lo90/hi90 = 5th/95th … lo10/hi10 = 45th/55th.

*Empirical calibration.* Sample sd of the last eight weekly **case** log-ratios (w/e 10-25 → 12-13:
+0.044272, −0.073502, −0.030110, −0.035559, +0.026787, +0.055689, −0.012578, −0.106769; mean −0.016471;
Σdev² = 0.022740 over 7 d.f.) = **0.05700** — essentially unchanged from last run's 0.05278. The same
eight **death** log-ratios (+0.254327, −0.176025, −0.047119, +0.047119, 0, +0.044997, +0.188966,
−0.225630; mean +0.010829; Σdev² = 0.187810 over 7 d.f.) give **0.16380**, up from 0.12701 — deaths are
now **2.87× noisier** than cases on the weekly scale, which is the arithmetic justification for the wider
death ladder.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1450 / 0.1700 | 0.1900 / 0.2200 | 0.2250 / 0.2600 | 0.2550 / 0.2950 |
| cases, weekly `new` | (bridge = +1 increment) | 0.2050 / 0.2350 | 0.2450 / 0.2800 | 0.2750 / 0.3150 |
| deaths, cumulative increment | 0.1800 / 0.2100 | 0.2350 / 0.2700 | 0.2750 / 0.3150 | 0.3050 / 0.3500 |
| deaths, weekly `new` | (bridge = +1 increment) | 0.2600 / 0.2950 | 0.3000 / 0.3400 | 0.3350 / 0.3800 |

(+1 cases are **held exactly at last run's values** — the window structure is identical and last run's +1
landed at the 49th percentile, so there is no evidence to move it. +1 deaths widen 0.1750/0.2050 →
0.1800/0.2100 on the higher realised sd. +2…+4 widen by 0.005–0.020 for the holiday calendar, which adds
pure reporting-timing variance on top of epidemiological variance, and deaths widen more throughout.)

Worked (cases +1, median 490): lo90 = 490 × exp(−1.645 × 0.1450) = 490 × 0.787789 = 386.0 → **386**;
hi90 = 490 × exp(1.645 × 0.1700) = 490 × 1.322666 = 648.1 → **648**; lo50 = 490 × exp(−0.674 × 0.1450) =
490 × 0.906894 = 444.4 → **444**; hi50 = 490 × exp(0.674 × 0.1700) = 490 × 1.121402 = 549.5 → **549**.
Cumulative = 13210 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(13210 + 386 = 13596 … 13210 + 648 = 13858).
Worked (deaths +3 cumulative increment, median 748): lo90 = 748 × exp(−1.645 × 0.2750) = 748 × 0.636115 =
475.8 → 476 → cumulative 6598 + 476 = **7074**; hi90 = 748 × exp(1.645 × 0.3150) = 748 × 1.678961 =
1255.9 → 1256 → **7854**.

**Why the widths move as they do.**
1. *Cumulative increments widen with horizon* (cases 90% band −21.2/+32.2% at +1 → −34.3/+62.5% at +4):
   trend uncertainty compounds over four steps, and the holiday weeks add a timing component that does not
   average out within the window.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new
   −36.5/+67.8% vs +4 increment −34.3/+62.5%): one week is noisier than a four-week aggregate in which
   oscillation partly averages out. Successive four-week case sums (1880, 1834, 1827, **1816**) differ by
   ≤3.5% while single weeks have moved ±25%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.035–0.055): realised weekly log-ratio
   sd 0.164 vs 0.057; they are roughly half the counts, hence more Poisson noise; and the arrival process
   is demonstrably lumpy (+25.4%, −17.6%, +18.9%, −22.6% single-week moves inside the sample).
4. *The +1 band is the only one covering 8 days*, and the only one whose width is unchanged from last run.

Daily sanity: +4 case cumulative-increment lo90 1149/29 = **39.6/day** (−36% on the current 61.7/day,
i.e. a sustained ≈−11%/week slide — the room left for an intervention or chain depletion the repo does not
record) and hi90 2840 = **97.9/day** (+59%). +4 weekly-new hi90 **708** is 10.6% above the all-time weekly
peak of 640 — ~5% mass on a frank resurgence past August, appropriate with case Rt ≈ 0.98 but a live
holiday-rebound scenario.

**Monotonicity (verified column by column).** Case cumulative increments lo90 386/669/916/1149; lo50
444/804/1139/1472; median 490/914/1326/1748; hi50 549/1060/1580/2132; hi90 648/1313/2034/2840. Death
cumulative increments lo90 202/349/476/594; lo50 240/438/621/799; median 271/513/748/981; hi50
312/615/925/1242; hi90 383/800/1256/1745. Cumulative levels therefore exceed the anchor and are
non-decreasing across horizons at all 19 quantile levels ✔. All values non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points (`forecasts/all/turning_points/2026-12-15.csv`)

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). Regimes are defined on the new-case and
new-death curves, never on the cumulative series, and each metric is read from its own series.

### 4.1 Current dynamics

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 12-13, 6/7 observed) | **426 est** (base 439) | **241 est** (base 252) |
| previous two weeks | 480 → 474 → **426** | 250 → 302 → **241** |
| two-week log-growth | ln(426/480)/2 = **−5.97%/wk** | ln(241/250)/2 = **−1.83%/wk** |
| Mon–Fri 5-day block, last step | 302 → **318** (**+5.3%**) | 207 → **191** (**−7.7%**) |
| Mon–Sat 6-day block, last step | 392 → **370** (−5.6%) | 250 → **214** (−14.4%) |
| rolling-7 window, 12-05 → 12-12 | 440 → **452** (**+2.7%**) | 276 → **266** (−3.6%) |
| 14-day blocks, weekly equiv | 506 / 454.5 / 471 / **446** → fit **−1.71%/wk** | 271 / 232.5 / 244 / **271** → fit **+0.24%/wk** |
| Sunday-weekly 3…10-pt slopes | −5.8 / −2.0 / −0.3 / −0.3 / −0.6 / **−1.2** / −1.2 / −0.8 %/wk | −1.8 / +2.2 / +2.5 / **+3.0** / +2.3 / +0.3 / +1.1 / +1.2 %/wk |
| peak-to-now (17 wk, from w/e 08-16) | 439/640 → **−2.21%/wk** | 252/367 → **−2.21%/wk** |
| trough-to-now (11 wk, from w/e 09-27) | 439/383 → **+1.24%/wk** | 252/192 → **+2.47%/wk** |
| Rt proxy = exp(2·slope) | **0.96 – 1.00**, central **0.98** | **0.96 – 1.06**, central **1.03** |
| latest-direction read | **mildly down**, but the within-week signals disagree (Mon–Fri +5.3%, rolling-7 +2.7%, Mon–Sat −5.6%) | **down**, reverting from a one-week spike |
| reporting artefact in the block? | **material** — one day (Sat 12-12 = 52) accounts for essentially the whole Mon–Sat fall, and one day (Sun 12-13) is estimated | **material** — the week's fall is the unwinding of the w/e 12-06 backlog flush (lag-1 ratio 0.629 → 0.508) |

The two metrics now point the **same** way, which is the main change from last run. The remaining
ambiguity is *within* the case metric: the Mon–Fri block and the rolling-7 are up while the Sunday-week is
down ~10%. That disagreement, not the case/death split, is what keeps case `reacceleration` mass high.

`continued_trend` keeps the convention held for the last twelve runs: **"the established medium-run regime
persists"** — the shallow post-peak decline that has governed each reported series since 2026-08-16 (both
metrics −2.21%/wk over 17 weeks), i.e. a net change per week between the `peak_decline` boundary and
−0.7%/week. The adopted case path (−1.35%/wk net of holiday) and death path (−1.9%/wk) both fall steeper
than the −0.7%/wk boundary, so **both median paths classify as `continued_trend`** — for cases by a
margin of only 0.2–1.1% at each horizon, so this remains a knife-edge label and the probabilities, not the
label, are the output that matters.

### 4.2 Bins, and the probabilities read off the Numbers distribution

"Now" = the §3.2 projection bases (**cases 439, deaths 252**), not the raw estimates 426/241, so the bins
and the Numbers medians share one origin.

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141761 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Both held: the steepest new three-week
  candidates (cases 454 → 426 = 0.979/wk; deaths 239 → 241 ≈ 1.003/wk) are far shallower.
- **`continued_trend` / `plateau` boundary = 0.993^k** (held): a net decline shallower than 0.7%/week
  counts as the decline having stopped.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural prior,
  held): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 381.0 | 381.0–435.9 | 435.9–460.95 | 460.95 | 223.3 | 223.3–250.2 | 250.2–264.6 | 264.6 |
| +2 | 330.7 | 330.7–432.9 | 432.9–478.51 | 478.51 | 197.8 | 197.8–248.5 | 248.5–274.68 | 274.68 |
| +3 | 287.1 | 287.1–429.8 | 429.8–491.68 | 491.68 | 175.3 | 175.3–246.7 | 246.7–282.24 | 282.24 |
| +4 | 249.2 | 249.2–426.8 | 426.8–504.85 | 504.85 | 155.3 | 155.3–245.0 | 245.0–289.8 | 289.8 |

(439 × 0.868^k = 381.0/330.7/287.1/249.2; 439 × 0.993^k = 435.9/432.9/429.8/426.8;
439 × 1.05/1.09/1.12/1.15 = 460.95/478.51/491.68/504.85.
252 × 0.886^k = 223.3/197.8/175.3/155.3; 252 × 0.993^k = 250.2/248.5/246.7/245.0;
252 × 1.05/1.09/1.12/1.15 = 264.6/274.68/282.24/289.8.)

**The probabilities are the Numbers predictive mass in each bin** — read by linear interpolation along the
whole 19-point ladder, never from the median alone. **The +1 ladder must first be put on a weekly basis**:
the Numbers +1 cell is an 8-day bridge = Sun 12-13 (estimated 56 cases / 27 deaths, treated as fixed) +
the week ending 12-20, so the weekly ladder is the bridge ladder **minus 56** (cases) or **minus 27**
(deaths). Treating the Sunday as fixed puts all the +1 spread onto the 12-20 week, which mildly
*overstates* that week's dispersion; the ordering of the quantiles is preserved exactly, so the
interpolation remains valid.

Cases +1 weekly ladder (5th…95th): 330, 351, 366, 378, 388, 398, 407, 416, 425, **434**, 445, 456, 467,
480, 493, 509, 528, 553, 592.
Deaths +1 weekly ladder: 175, 188, 198, 206, 213, 220, 226, 232, 238, **244**, 251, 259, 267, 275, 285,
296, 310, 328, 356.

*Worked — cases +1.* P(X < 381.0): between 378 (20th) and 388 (25th); (381.0 − 378)/10 = 0.300 → 21.50th
→ **P(PD) = 0.215**. P(X < 435.9): between 434 (50th) and 445 (55th); 1.9/11 = 0.1727 → 50.86th → 0.5086;
**P(CT) = 0.5086 − 0.2150 = 0.294**. P(X < 460.95): between 456 (60th) and 467 (65th); 4.95/11 = 0.450 →
62.25th → 0.6225; **P(PL) = 0.6225 − 0.5086 = 0.114**; **P(RA) = 1 − 0.6225 = 0.378**. Sum 1.001 before
rounding; rounded 0.22 / 0.29 / 0.11 / 0.38, sum 1.00 ✔.

*Worked — cases +4 lower tail,* where 249.2 lies below lo90 (268): use the log-normal directly,
z = ln(249.2/422)/0.2750 = −0.526750/0.2750 = −1.9155 → Φ = **0.027**.
*Worked — deaths +2:* P(X < 197.8) between 194 (20th) and 203 (25th); 3.8/9 = 0.4222 → 22.11th → 0.2211.
P(X < 248.5) between 242 (50th) and 251 (55th); 6.5/9 = 0.7222 → 53.61st → 0.5361 → CT = 0.3150.
P(X < 274.68) between 271 (65th) and 282 (70th); 3.68/11 = 0.3345 → 66.67th → 0.6667 → PL = 0.1306,
RA = 0.3333. Rounded 0.22 / 0.32 / 0.13 / 0.33.

| metric | horizon | PD | CT | PL | RA | ASC |
|---|---|---|---|---|---|---|
| cases | +1 | 0.22 | 0.29 | 0.11 | 0.38 | **0.71** |
| cases | +2 | 0.11 | 0.42 | 0.16 | 0.31 | **0.58** |
| cases | +3 | 0.07 | 0.49 | 0.18 | 0.26 | **0.51** |
| cases | +4 | 0.03 | 0.49 | 0.20 | 0.28 | **0.51** |
| deaths | +1 | 0.33 | 0.22 | 0.09 | 0.36 | **0.78** |
| deaths | +2 | 0.22 | 0.32 | 0.13 | 0.33 | **0.68** |
| deaths | +3 | 0.16 | 0.39 | 0.15 | 0.30 | **0.61** |
| deaths | +4 | 0.11 | 0.44 | 0.17 | 0.28 | **0.56** |

`continued_trend + any_substantial_change = 1` and `ASC = PD + PL + RA` at every cell ✔. Rounding to
2 dp was allocated to the component whose unrounded value sat closest to a .xx5 boundary, so each
adjustment is ≤0.007; the cells adjusted are cases +2 RA (0.3047→0.31), cases +3 RA (0.2650→0.26),
cases +4 RA (0.2857→0.28), deaths +3 PD (0.1650→0.16) and deaths +4 PL (0.1633→0.17).

*Reading.* `continued_trend` rises with k for both metrics because the CT bin widens much faster (its
0.868^k / 0.886^k floor falls 13% / 11% per week) than the predictive distribution spreads. The case
`peak_decline` mass collapses from 0.22 to 0.03 because sustaining a −13.2%/week fall for four straight
weeks is far outside anything this outbreak has done since September. `peak_decline` at **+1 is higher
for deaths (0.33) than for cases (0.22)** because the death +1 median (244) already sits 3.2% below "now"
(252) while the death +1 ladder is wide (σ_dn 0.180), so its lo70 (198) is well below the 223.3 floor.
`reacceleration` stays high at +1 for both metrics (0.38 / 0.36) for a structural reason worth naming:
the RA boundary is +5% on the **base** (439/252), and both bases sit *above* the raw current-week
estimates (426/241), so a mere repeat of the *prior* week's level (474/302) would land well past the
boundary. The case +4 `reacceleration` ticks *up* versus +3 (0.26 → 0.28) purely because the adopted path
rebounds from the holiday dip — a reporting artefact changing a regime label, exactly as the spec
anticipates. Probabilities are point-in-time and need not be monotone in k; they are not.

---

## 5. Deliverable 3 — Spillover (`forecasts/all/spread/2026-12-15.csv`)

Event window: strictly **after the information cutoff (2026-12-15T06:08Z) and by `horizon_date`**. Using
the prior run's convention (to 00:00 on the horizon date) for comparability: **4.745 / 11.745 / 18.745 /
25.745 days**, against last run's 4.25 / 11.25 / 18.25 / 25.25. Window ratios **1.117 / 1.044 / 1.027 /
1.020**. That makes last round's per-neighbour probabilities a directly comparable prior and the update a
clean four-factor rescale.

**Factor 1 — exposure intensity.** Post-cutoff four-week DRC case increment = Σ new over 12-13 → 2027-01-10
(1748) minus the pre-cutoff slice (Sun 12-13 ≈ 56 + Mon 12-14 ≈ 62 + 0.26 × 12-15 ≈ 16 = **134**) =
**1614** over 25.745 days = **62.7 cases/day**, against last run's 1663 over 25.25 = 65.9/day →
**×0.9514**.
**Factor 2 — neighbour case-free base.** Uganda's last non-zero case day is 2026-06-21; to 2026-12-08 that
is 170 d = 24.29 weeks, to 2026-12-15 it is 177 d = **25.29 weeks** → **×(24.29/25.29) = 0.9605**.
**Factor 3 — window length**, per horizon as above.
**Factor 4 — festive-movement tilt (structural prior, no in-repo measurement): ×1.00 / 1.05 / 1.08 /
1.08** at +1…+4. End-of-year travel raises cross-border movement across the eastern corridors during the
+2 and +3 windows. It is applied **uniformly to all nine neighbours and both events**, so it changes the
level but not the ranking, and it is deliberately small because the repo contains no mobility series for
this period (the only mobility snapshot is 20 weeks stale and measures movement *into* Uganda).
**Eastern-corridor epidemic tilt: not applied** (×1.00). The DRC case curve is still in its shallow
decline (median regime `continued_trend`, Rt ≈ 0.98) and the death spike has reverted, so there is no
border-ward intensification to pass through. Last run's reasoning — that a death rise is a lagging readout
of cases already counted, not new exposure — is confirmed by the reversion and is retained.

**Net multiplier** = window_ratio × 0.9514 × 0.9605 × tilt = window_ratio × 0.913820 × tilt:
**+1 ×1.021, +2 ×1.002, +3 ×1.014, +4 ×1.007**, applied to every neighbour and both events.
Worked (Uganda imported +3): 0.097 × 1.027 × 0.913820 × 1.08 = 0.097 × 1.01357 = 0.098316 → **0.098**.
(Uganda imported +1): 0.026 × 1.117 × 0.913820 × 1.00 = 0.026 × 1.020736 = 0.026539 → **0.027**.
The net effect is a near-null update: four real but opposing movements cancel to within ±2%. This is
reported as the finding, not as inertia.

**Ranking (unchanged in order, all structural priors except the precedent):** Uganda ≫ Rwanda ≈ South
Sudan > Burundi > Tanzania > CAR ≈ RoC ≈ Zambia > Angola. Uganda leads on all four weighed drivers —
proximity of active DRC transmission, movement corridors, **importation precedent in this very outbreak
(20 confirmed cases, 15 imported / 5 local, 2 deaths, last case 2026-06-21)**, and the fact that its
outbreak was closed out with 821 of 831 contacts completing 21-day follow-up and 5465 travellers screened,
which is evidence of capable detection (raising `imported_case` detection probability) *and* of capable
containment (lowering `local_transmission` conditional on importation). Rwanda and South Sudan follow on
corridor volume and border length with the eastern provinces; Angola trails on distance from any plausible
hotspot.

**Drivers I could not assess:** (i) **province-level DRC incidence** — the series is national only, so I
cannot tell whether the case easing is in the Ituri/Nord-Kivu border zones or in interior zones, which is
the single largest unmeasured input; (ii) current neighbour-side screening or preparedness — Uganda's
dashboard has not refreshed for **20 weeks** and no other neighbour has any file in the repo; (iii)
outbound (DRC-ward) movement — the mobility snapshot measures *into Uganda* only and is itself unchanged
since 2026-07-27; (iv) informal-crossing volume; (v) actual festive-season movement, which is why factor 4
is kept small.

**`ANY_NEIGHBOUR` dependence assumption.** Events are **positively dependent** — all nine share one driver,
DRC-side epidemic intensity near the eastern border — so ANY must lie below the independence value. I take
**0.98 × the independence value**, i.e. a deliberately mild dependence discount, because at these small
per-neighbour probabilities the independence and comonotone bounds are close and the correlation is
partial, not strong. Worked, imported +4: Σp = 0.343; Σp² = 0.024631 → /2 = 0.012316; Σp³ ≈ 0.002563 →
/3 = 0.000854; Σln(1−p) ≈ −0.343 − 0.012316 − 0.000854 = −0.356170 → Π(1−p) = 0.700353 → independence
**0.299647**; × 0.98 = **0.294**. Bounds: max_i p_i = 0.131 ≤ 0.294 ≤ min(1, Σp) = 0.343 ✔.
Imported +3: Σp = 0.257, Σp²/2 = 0.006874, Σp³/3 = 0.000357 → Π = 0.767796 → independence 0.232204 ×0.98
= **0.228**; 0.098 ≤ 0.228 ≤ 0.257 ✔.
Local +4: Σp = 0.116, Σp²/2 = 0.001253, Σp³/3 = 0.000025 → independence 0.114722 × 0.98 = **0.112**;
0.039 ≤ 0.112 ≤ 0.116 ✔. Local +1: Σp = 0.012, independence 0.011990 → × 0.98 = 0.011750 → **0.012**;
0.003 ≤ 0.012 ≤ 0.012 ✔ (binding at 3 dp, permitted since the constraint is ≤).
Every cell: non-decreasing across +1…+4 ✔; `local_transmission ≤ imported_case` ✔; ANY bounds ✔.

**Headline probabilities.** Uganda imported **0.027 → 0.062 → 0.098 → 0.131**; Uganda local
**0.003 → 0.012 → 0.024 → 0.039**; `ANY_NEIGHBOUR` imported **0.067 → 0.148 → 0.228 → 0.294**; ANY local
**0.012 → 0.033 → 0.067 → 0.112**. Roughly a **29% chance that at least one of the nine neighbours
officially confirms a BDBV case by 2027-01-10**, and an **11% chance that at least one reports locally
acquired transmission**.

---

## 6. Deliverable 4 — Underreporting nowcast (`forecasts/all/underreporting/2026-12-15.csv`)

Target: the share of **true** cases (by symptom onset) and deaths (by date of death) up to the anchor
**never** reported as confirmed. Reports still pending belong to §7, not here. One reporting-rate
distribution per metric; the other two quantities are monotone transforms of it.

**Signals triangulated.**
1. **Observed-vs-expected CFR.** Reported cumulative confirmed CFR = 6598/13210 = **49.95%**. The
   closed-case (outcome-split) CFR = 6598/(6598 + 3721) = **63.94%**. The cumulative figure is biased
   *down* by deaths still pending among the 2891 active cases; the closed-case figure is biased *up*
   because recoveries resolve more slowly than deaths. Published BDBV outbreak summaries put the true CFR
   materially below both — taking ~0.35 as a central value, r_C/r_D = 0.35/0.4995 = **0.701** on the
   cumulative read and 0.35/0.6394 = **0.547** on the closed-case read; central **≈ 0.62–0.70**. With
   r_D ≈ 0.640 this implies r_C ≈ **0.40–0.45**.
2. **Suspected cases never tested / standing suspect stock.** The Mon–Fri
   `national_suspected_cases_in_isolation` mean fell 1165.2 → **1060.8** (−9.0%) while weekly
   confirmations fell 474 → 426 (−10.1%). Suspects per unit of weekly confirmed incidence therefore moved
   2.458 → **2.490** (+1.3%) — essentially flat, and the stock drained roughly in proportion with the case
   count, so no new backlog is accumulating and none is being cleared at the expense of testing.
   **Neutral.** Caveat: the repo cannot distinguish suspects resolved by confirmation from suspects
   discharged or reclassified without testing.
3. **Reported-CFR drift.** The cumulative CFR drift **decelerated from +0.537 to +0.265 pp/week** and the
   marginal CFR fell back from 0.637 to 0.566, with the lag-1 ratio reverting 0.629 → 0.508. Last run cut
   case ascertainment because the accelerating drift suggested mild/surviving cases were being missed
   while deaths were captured. The reversion says that read was over-strong: the drift was a one-week
   death-reporting pulse. **Partially reverse: cases +0.005.**
4. **Outcome-resolution throughput.** Recoveries slowed 27.3 → 18.2/day and total resolutions 70.4 →
   53.8/day, with the active pool rising again (2844 → 2891). This is throughput, not ascertainment, but
   it confirms the pulse interpretation and argues that last run's +0.011 lift to the *death* reporting
   rate described a transient flush rather than a durable improvement in death capture.
   **Partially reverse: deaths −0.006.**
5. **Could not assess:** community-death share (no column anywhere in the repo), contact-follow-up
   completeness for DRC (the only contact data are Uganda's, 20 weeks stale, not transferable),
   care-seeking and access barriers, security/accessibility of affected zones, and the
   suspected-case/investigation queues (blank since 2026-08-04 / 2026-07-11). These five unassessable
   signals are the reason the bands stay as wide as they are and the reason σ is held constant.

**Adopted medians.** Cases **0.441** (0.436 + 0.005 from signal 3; signal 2 neutral). Deaths **0.640**
(0.646 − 0.006 from signal 4). Both moves are deliberately *half* the size of last run's, because the
evidence is a reversion rather than a new trend.

**Ladder construction.** A **logit-normal** on the reporting rate, which respects the (0,1] bound
automatically: logit(r) = logit(median) + σ·z, **σ = 0.55 for both metrics** (unchanged — the five
unassessable signals in (5) are unchanged, so the width should not move).
Cases: logit(0.441) = ln(0.441/0.559) = ln(0.788909) = **−0.237104**. lo90: −0.237104 − 1.645 × 0.55 =
−1.141854 → r = 1/(1 + e^{1.141854}) = 1/4.132571 = **0.242**; hi90: −0.237104 + 0.904750 = 0.667646 →
r = 1/(1 + e^{−0.667646}) = 1/1.512915 = **0.661**.
Deaths: logit(0.640) = ln(1.777778) = 4ln2 − 2ln3 = **0.575364**. lo90 = −0.329386 → 1/2.390114 =
**0.418**; hi90 = 1.480114 → 1/1.227612 = **0.815**.

**Transforms.** `underreporting_rate` = 1 − reporting_rate and `underreporting_factor` = 1/reporting_rate,
with **bounds swapped** (e.g. cases: underreporting_rate lo90 = 1 − 0.661 = **0.339**; underreporting_
factor lo90 = 1/0.661 = **1.51**; medians map to medians, 1 − 0.441 = 0.559 and 1/0.441 = 2.27) ✔.

**Headline.** About **44.1% of true cases** and **64.0% of true deaths** are ever reported as confirmed;
i.e. roughly **2.27 true cases per confirmed case** (90% interval 1.51–4.13) and **1.56 true deaths per
confirmed death** (1.23–2.39).

**Internal CFR check.** Implied true CFR = reported CFR × (r_C/r_D) = 0.4995 × (0.441/0.640) = 0.4995 ×
0.689063 = **0.344** — squarely inside a plausible BDBV range and consistent with signal 1's 0.35 input.
On the closed-case read it is 0.6394 × 0.689063 = **0.441**, the upper bracket. The two reads straddle a
plausible truth, which is the coherence test this deliverable must pass. The implied true CFR moved
0.335 → 0.344, back toward last run's predecessor value (0.344 two runs ago) — the deliberate consequence
of the partial reversal, and a sign that the split update was over-reading a one-week artefact.

---

## 7. Deliverable 5 — Late reporting (`forecasts/all/future_underreporting/2026-12-15.csv`)

Cohort: cases by **symptom onset** and deaths by **date of death** in Mon 2026-12-07 → Sun **2026-12-13**
**that will eventually be reported as confirmed**. Never-reported cases and deaths are excluded (they are
§6), so the denominator is the eventually-confirmed cohort.

**Signals.**
- *Right-truncation magnitude:* **1 of 7 cohort days is unobserved** (Sun 12-13; the series ends 12-12) —
  identical to last run, so `unreported_this_week` is directly comparable this time.
- *Delay shape:* the suspect pipeline drained in step with confirmations (stock −9.0%, confirmations
  −10.1%; suspects per confirmation flat at 2.49). Capacity is keeping pace, so a **fast catch-up** shape
  is retained; the case curve is nudged marginally faster than last run (F(6) 0.55 → **0.56**) because the
  stock fell rather than piling up, and the death curve marginally faster (F(6) 0.67 → **0.68**) because
  last week's flush emptied the death queue, so this cohort faces a shorter line.
- *Metric difference:* deaths are confirmed faster relative to their cohort than cases, as in every prior
  run — a death occurring in an isolation/treatment setting enters the count promptly, whereas a case must
  first be detected as a suspect. Direct in-repo support this week is the flush itself: 302 deaths were
  posted in one week against a 474-case base, a throughput the case pipeline has never matched.
- *Could not assess:* the actual onset-date and death-date distributions (the series is by report date
  only, with no line list and no revision history), so the delay curve below is a **structural prior** and
  is the single largest unverifiable assumption in this deliverable.

**Median schedule (structural prior).** Share of the eventually-confirmed cohort reported within d days of
onset: cases F(0…6) = 0.01, 0.05, 0.11, 0.21, 0.32, 0.44, **0.56** (median delay ≈ 5–6 days), continuing
F(7) = 0.65, F(14) = 0.908, F(21) = 0.958, F(28) = 0.976, F(35) = 0.984; deaths F(0…6) = 0.08, 0.19, 0.30,
0.42, 0.52, 0.60, **0.68** (median ≈ 4 days), continuing F(7) = 0.74, F(14) = 0.922, F(21) = 0.962,
F(28) = 0.976, F(35) = 0.984. Intermediate days are interpolated with smoothly decaying daily increments
between the quoted knots (cases d8…d14: 0.063, 0.055, 0.045, 0.036, 0.028, 0.019, 0.012, summing to the
0.258 gap between F(7) and F(14) ✔; the other segments are built the same way).

Elapsed days **at the data state (reports published through 12-12)** by onset day are 5, 4, 3, 2, 1, 0 and
**−1** (Mon 12-07 … Sun 12-13); the last day contributes 0. The share already reported is therefore
cases (0.44 + 0.32 + 0.21 + 0.11 + 0.05 + 0.01 + 0)/7 = 1.14/7 = **0.162857** → `unreported_this_week` =
**0.837**; deaths (0.60 + 0.52 + 0.42 + 0.30 + 0.19 + 0.08 + 0)/7 = 2.11/7 = **0.301429** →
`unreported_this_week` = **0.699**. (Identical to last run, as it must be: same calendar structure, and the
F(0…5) knots are unchanged — only F(6) and beyond moved, and F(6) does not enter this sum.)

Adding 7k days to each elapsed value gives cumulative reported shares at +1…+4. Worked for cases at +1
(elapsed 12, 11, 10, 9, 8, 7, 6): (0.877 + 0.849 + 0.813 + 0.768 + 0.713 + 0.650 + 0.560)/7 = 5.230/7 =
**0.747143**. The four horizons give **0.747143, 0.928429, 0.965329, 0.979214** (cases) and
**0.810571, 0.939143, 0.967686, 0.979229** (deaths), hence medians:

| quantity | cases | deaths |
|---|---|---|
| unreported_this_week (h 0) | **0.837** | **0.699** |
| late_report +1 | 0.747143 − 0.162857 = **0.584** | 0.810571 − 0.301429 = **0.509** |
| late_report +2 | 0.928429 − 0.747143 = **0.181** | 0.939143 − 0.810571 = **0.129** |
| late_report +3 | **0.037** | **0.029** |
| late_report +4 | **0.014** | **0.012** |
| still_unreported +1 … +4 | **0.253, 0.072, 0.035, 0.021** | **0.189, 0.061, 0.032, 0.021** |

Identity on the median scenario: cases 0.584286 + 0.181286 + 0.036900 + 0.013885 + 0.020786 = **0.837143**
✔; deaths 0.509142 + 0.128572 + 0.028543 + 0.011543 + 0.020771 = **0.698571** ✔.

**Scenario family for the quantiles.** Each scenario is indexed by its own `unreported_this_week` value u,
drawn logit-normally (cases μ = logit(0.837143) = ln(5.14036) = 1.637123, **σ = 0.31** → lo90 **0.755**,
hi90 **0.895**; deaths μ = logit(0.698571) = ln(2.317440) = 0.840463, **σ = 0.33** → lo90 **0.574**,
hi90 **0.800**). Both σ are held at last run's values: the truncation structure is identical, and while
the death *count* became noisier, the death *delay* ambiguity (flush vs real) is unchanged in magnitude —
it merely flipped sign.
Within each scenario the backlog drains at rates tied to u — **a bigger backlog also drains proportionally
more slowly** — via ρ_k(u) = ρ_k(median) × (u/u_med)^λ_k with λ = 1.25, 0.60, 0.35, 0.20, giving closed
forms still_+1 = 0.252857 r^2.25, still_+2 = 0.071571 r^2.85, still_+3 = 0.034671 r^3.20,
still_+4 = 0.020786 r^3.40 (cases; r = u/0.837143), and 0.189429 r^2.25, 0.060857 r^2.85,
0.032314 r^3.20, 0.020771 r^3.40 (deaths; r = u/0.698571). late_+k = still_+(k−1) − still_+k with
still_+0 = u, so **the two identities hold exactly on every scenario**. Both still_+k and late_+k are
strictly increasing in u over the realised range (d(late_+1)/dr = 0.837 − 2.25 × 0.2529 r^{1.25} =
0.837 − 0.569 r^{1.25} > 0 for r ≤ 1.09; d(late_+2)/dr ∝ 0.569 r^{1.25} − 0.204 r^{1.85} > 0), so the
quantile levels line up and the ladders can be read off scenario by scenario.
*Worked (cases hi90):* u = 0.895396, r = 1.069118, ln r = 0.066828; still_+1 = 0.252857 ×
e^{2.25 × 0.066828} = 0.252857 × 1.162258 = **0.294**; late_+1 = 0.895396 − 0.293885 = **0.602**;
still_+2 = 0.071571 × e^{2.85 × 0.066828} = 0.071571 × 1.209805 = **0.087**; late_+2 = 0.293885 − 0.086586
= **0.207**; still_+3 = **0.043**, late_+3 = **0.044**; still_+4 = **0.026**, late_+4 = **0.017**.
*Worked (deaths lo90):* u = 0.573860, r = 0.821482, ln r = −0.196646; still_+1 = 0.189429 ×
e^{−0.442454} = 0.189429 × 0.642457 = **0.122**; late_+1 = 0.573860 − 0.121699 = **0.452**; and so on.

**Checks:** still_unreported non-increasing in k at every quantile level (cases hi90 0.294 ≥ 0.087 ≥ 0.043
≥ 0.026; cases lo90 0.200 ≥ 0.053 ≥ 0.025 ≥ 0.015; deaths hi90 0.257 ≥ 0.089 ≥ 0.050 ≥ 0.033; deaths lo90
0.122 ≥ 0.035 ≥ 0.017 ≥ 0.011) ✔; still_unreported ≤ unreported_this_week at every level ✔; all fractions
in [0,1] ✔. Because quantiles of a sum are not the sum of quantiles, the identities hold only
approximately off the median, as specified.

---

## 8. Cross-deliverable coherence

**Numbers ↔ turning points.** The regime probabilities are the predictive mass of the **same** §3.3 ladder
in the §4.2 bins, interpolated along all 19 points, with the lower tails taken from the same log-normal
when the boundary falls below lo90 (cases +4 only). Nothing is classified from the median alone. The §4.2
"now" (439/252) *is* the §3.2 base, so the bins and the medians share one origin. The +1 ladder is put on
a weekly basis by subtracting the fixed Sunday-12-13 estimate (56 / 27), with the direction of the
approximation documented. Both median paths land in `continued_trend` at every horizon — consistent with
§3.1's case Rt ≈ 0.98 and death Rt ≈ 1.03 read against the 17-week −2.21%/wk medium-run slope — which is
why `any_substantial_change` settles at 0.51–0.71 for cases and 0.56–0.78 for deaths. The deaths figures
are uniformly higher than the cases figures at matched k because the death ladder is wider (σ 0.18–0.38 vs
0.145–0.315), not because the death trend is judged less stable; that is the §3.3 sd ratio (0.164/0.057)
propagating straight into §4.

**Numbers ↔ underreporting.** §3 forecasts **reported** counts, so §6's ascertainment level enters them
only through *changes* over the window. **I assume stable ascertainment across 12-13 → 2027-01-10**: no
testing-capacity event is recorded in the repo, the suspect stock is draining in proportion with
confirmations, and the small §6 adjustments (cases +0.005, deaths −0.006) describe the *level already
realised* up to the anchor, not a trend assumed to continue. The one in-window exception is the holiday
calendar factor in §3.2, which is explicitly a *reporting-timing* effect, not an ascertainment effect — it
moves reports between weeks and leaves ~2% outside the window, and it is applied to both metrics through
the case path so that it cannot distort the CFR. The reported death-to-case relationship is kept
consistent with the *different* ascertainment of the two metrics: the forecast marginal CFR (0.553–0.564)
is a **reported** ratio and is deliberately held near the observed reported values, not pushed toward the
§6-implied true CFR of 0.344; the gap between them is exactly the r_C/r_D = 0.689 ratio from §6
(0.4995 × 0.689 = 0.344), so the two files are two consistent views of one process rather than two
different CFR assumptions. The §6 partial reversal (cases up, deaths down) and the §3 reversion of the
death pulse are the **same observation** read in two registers.

**Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
arrive (55.9% of true cases, 36.0% of true deaths), §7 the delay among those that do. Implied share of the
cohort's **true** cases reported by +k = reporting_rate × (1 − still_unreported_+k):
cases 0.441 × 0.747 = **0.329** at +1, then 0.409, 0.426, 0.441 × 0.979 = **0.432** at +4;
deaths 0.640 × 0.811 = **0.519** at +1, then 0.601, 0.620, 0.640 × 0.979 = **0.627** at +4. Each converges
from below to its §6 all-time reporting rate (0.441 / 0.640) without exceeding it, which is exactly what it
should do. Sense check on magnitude: by +4 roughly 43% of the cohort's true cases and 63% of its true
deaths are confirmed, with ~2% of the eventually-confirmed reports still to arrive after four weeks —
plausible for a surveillance system that publishes daily and whose suspect queue is draining.

**Late reporting ↔ numbers.** Late reports arriving inside 12-13 → 2027-01-10 are **part of** the reported
counts in §3. The assumed backlog arrival is consistent between the two: §7 puts 58% of the current
cohort's missing case reports and 51% of its missing death reports into the week to 12-20, which is why
§3.2's +1 weekly case value (434) is held only 1.1% below the base rather than being stepped down by the
full trend, and why the +1 death value (244) is not cut to the eight-week CFR. Conversely, the recent
*dip* in the Sunday-week case count (474 → 426) is read in light of §7: with a ~5–6-day median case delay,
a genuine incidence turn shows in the reported series about a week late, and the fact that the Mon–Fri
block rose 5.3% while the Sunday-week fell 10% is most simply explained as day-of-week backfill noise
inside a flat-to-easing underlying curve — which is precisely why §3.2 lifts the base from 426 to 439
rather than projecting from 426. Symmetrically, §3.2's holiday factor and §7's delay schedule are kept
non-overlapping: §7 describes the *normal* delay of the 12-07→12-13 cohort, while the holiday factor
describes an *additional* calendar disturbance to the 12-21→01-03 reporting weeks; no cohort is
double-counted, and the ~2% of reports pushed past 01-10 by the holiday factor shows up in §3 as a lower
+4 cumulative, not in §7 as a larger `still_unreported_+4`.

**Spillover ↔ the rest.** §5 uses the same anchor (2026-12-12), the same horizon dates and the same
hotspot read. The DRC trajectory enters each neighbour's probability through the exposure-intensity factor
×0.9514, which is computed directly from §3.2's Σ new (1748) less the pre-cutoff slice, and through the
decision **not** to apply an eastern-corridor epidemic tilt — the spillover-side expression of §4's
`continued_trend` median for cases and of §3.1's finding that the death spike was a lagging artefact. The
festive-movement tilt is the one spillover input with no counterpart in §3, and it is flagged as such; it
is applied uniformly so that it cannot silently re-rank the neighbours. Because the four factors nearly
cancel, the per-neighbour probabilities are within ±2% of last week's — the honest consequence of a week
in which the DRC trajectory barely moved and no neighbour reported a case.

### Self-check

| deliverable | rows | checks |
|---|---|---|
| numbers | **16** | interval ordering at all 19 levels ✔; cumulative ≥ 13210 / 6598 and non-decreasing across horizons at every quantile ✔; `+1` cumulative = anchor + `+1` new at every quantile ✔; non-negative integers ✔ |
| turning_points | **40** | CT + ASC = 1 and ASC = PD + PL + RA at all 8 metric×horizon cells ✔; regimes on new cases / new deaths, each from its own series ✔; probabilities from the Numbers ladder (weekly-rebased at +1) ✔; non-monotone across k (cases RA 0.38/0.31/0.26/0.28), as permitted ✔ |
| spread | **80** | non-decreasing across +1…+4 ✔; local ≤ imported in all 40 pairs ✔; max_i p_i ≤ ANY ≤ min(1, Σp) at all 8 ANY cells ✔; 3 dp ✔ |
| underreporting | **6** | reporting_rate ∈ (0,1] ✔; underreporting_rate = 1 − rr with bounds swapped ✔; factor = 1/rr with bounds swapped ✔; ascending ✔; rates 3 dp, factor 2 dp ✔ |
| future_underreporting | **18** | identities exact on every scenario ✔; still_unreported non-increasing in k and ≤ unreported_this_week at every quantile ✔; fractions ∈ [0,1], 3 dp ✔ |

Headers match the specified column lists exactly. `forecast_date` = 2026-12-15, `anchor_date` = 2026-12-12,
`days_from_anchor` ∈ {8, 15, 22, 29} and `horizon_date` ∈ {2026-12-20, 2026-12-27, 2027-01-03, 2027-01-10}
are **identical in every CSV that carries them**; `current_week_ending` = 2026-12-13 and
`horizon_week_ending` matches `horizon_date` at the same +k. Every current-outbreak figure traces to
`data/processed/DRC_numerical_data_daily.csv` or the two Uganda files listed in §1; every CSV value traces
to a worked calculation above. The one non-published quantity used anywhere — the Sunday 2026-12-13
increment — is estimated in §3.1 from three stated estimators and is flagged at every point of use.
