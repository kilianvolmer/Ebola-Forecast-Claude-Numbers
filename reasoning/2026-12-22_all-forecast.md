# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-12-22 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, delay-distribution shape, holiday-calendar effect, bin widths, dependence
assumption) are flagged as **structural priors**.

**Headline: the decline is real and has steepened, and the σ ladder was too wide.** Sunday 2026-12-13
published at **68 cases / 37 deaths** against last run's estimate of 56 / 27, so w/e 12-13 was
**438 / 251**, not 426 / 241. The following five days (Mon–Fri 12-14…12-18) then fell to **288 / 165**
from 318 / 191 — a clean, fully-observed **−9.4% / −13.6%** step on a block that needs no estimation.
Two consecutive weekly declines now stand in both metrics (cases 474 → 438 → ~410; deaths 302 → 251 →
~227). The Mon–Fri-only series, which is immune to weekend estimation, fits **−2.6%/week**; the
10-point Sunday series fits −1.44%/week; the 14-day blocks fit −1.51%/week. I adopt **−2.0%/week** for
cases, steeper than last run's −1.35%.

**Two structural features of this run.** (i) **The anchor is a Friday (2026-12-18)** — the 12-19 row
exists but carries only `recovered` and `isolation`, with cases/deaths blank — so the **+1 horizon is a
9-day bridge** (12-19 → 12-27) containing **two** estimated days, against last run's 8-day/one-day
bridge; the late-reporting cohort week is **5 of 7** observed, against 6 of 7. (ii) **Christmas and New
Year now sit inside +1 and +2**, not +2 and +3 as last run.

**Recalibration this run: the interval ladder is tightened ~20% at +1 and ~12% at +4.** The realised
eight-week weekly log-ratio sd fell to **0.0484** (cases) and **0.1259** (deaths) from 0.0570 / 0.1638,
and the run record shows realised +1 values clustering tightly around the median. A bottom-up variance
decomposition (§3.3) puts the honest +1 case σ near 0.069; I take 0.115/0.140, i.e. roughly 1.7–2.0×
bottom-up, to leave room for the batch-release mechanism the series demonstrably has.

**Headline numbers.** Anchor 2026-12-18: **13566 confirmed cases, 6800 confirmed deaths**. Estimated
w/e 12-20 level **410 cases / 227 deaths**; adopted projection base **421 / 238**. +1 `new` (9-day
bridge) **524 cases / 290 deaths**; +4 cumulative **15280 / 7755** at 2027-01-17.

---

## 0. Prior-round score (2026-12-15 run, anchor 2026-12-12 = 13210 / 6598)

That run's **+1 horizon was 2026-12-20**, bridge 12-13 → 12-20 (8 days), median **490 cases / 271
deaths**. The series now runs to 12-18, so **6 of 8 bridge days are observed**; Sat 12-19 and Sun 12-20
are estimated here (§3.1: 61 + 61 = 122 cases, 30 + 32 = 62 deaths — see note below on the split) and
the score is flagged as 75% observed.

| metric | prior +1 median | realised (6/8 obs + est) | vs median | σ_dn used | z | percentile |
|---|---|---|---|---|---|---|
| cases, +1 new (8-day bridge) | 509 → **490** | 13566 − 13210 = 356, + 116 = **472** | **−3.7%** | 0.1450 | −0.258 | **≈ 40th** |
| deaths, +1 new (8-day bridge) | **271** | 6800 − 6598 = 202, + 58 = **260** | **−4.1%** | 0.1800 | −0.230 | **≈ 41st** |

Arithmetic: cases ln(472/490) = ln(0.963265) = −0.037425; /0.1450 = −0.2581 → Φ ≈ 0.398.
Deaths ln(260/271) = ln(0.959410) = −0.041434; /0.1800 = −0.2302 → Φ ≈ 0.409.
(For the score I use the *pure* day-level blend 116 / 58, not the base-lifted 122 / 62 adopted for the
forecast, so that the score is not flattered by the same lift that lowers the error.)

| prior-run component | prior value | realised | error |
|---|---|---|---|
| Sun 2026-12-13 increment | 56 cases / 27 deaths | **68 / 37** | **+21% / +37%** |
| w/e 2026-12-13 weekly level | 426 / 241 | **438 / 251** | +2.8% / +4.1% |
| projection **base** for w/e 12-13 | **439 / 252** | **438 / 251** | **−0.2% / −0.4%** |
| w/e 2026-12-20 weekly level | 434 / 244 | **≈410 / ≈227** (5/7 obs) | −5.5% / −7.0% |
| 8-day bridge total | 490 / 271 | **472 / 260** | −3.7% / −4.1% |
| marginal CFR on the +1 increment | 0.5531 | 260/472 = **0.5508** | −0.4%, excellent |
| cumulative CFR drift | +0.17 pp/wk (anchor→+1) | 0.50125 vs 0.49947 over 6 d = **+0.21 pp/wk** | mildly low |
| suspect-in-isolation Mon–Fri mean | assumed ~flat at 1061 | **1110.6** (+4.7%) | under |
| spillover ANY imported by 12-20 | 0.067 | no neighbour case in repo → **did not occur** | consistent |

**What I learn and what I changed.**

1. **The base blend is the method's best component; the Sunday estimator is its worst.** Last run's
   *base* for w/e 12-13 (439) landed within 0.2% of the realised 438. Its *raw* estimate (426) was 2.8%
   low because the Sunday estimator was 21% low. That is the second consecutive week in which the
   ratio-type Sunday estimators ran low. The structural reason: estimators (a) and (c) are both anchored
   on the same week's weekday block, so when that block is weak they are weak too, and estimator (b)
   (Sunday ÷ Saturday) is weak whenever the Saturday is weak. All three share the same downward bias.
   **Change:** this run the weekend estimator gives **45% weight to the simple absolute recent level**
   of the Sat+Sun block (120, trimmed mean of five) and only 55% to the two ratio forms, and the result
   is then **lifted toward the week-level base implication** (§3.1).
2. **The decline is not an artefact.** Last run read the 474 → 426 fall as partly estimation noise and
   kept the trend at −1.35%/week. The realised w/e 12-20 came in 5.5% below its projection. The
   fully-observed Mon–Fri block confirms it: 318 → 288, −9.4%, with no estimated day anywhere in it.
   **Change: the adopted case trend steepens from −1.35%/wk to −2.0%/wk** — still much shallower than
   the raw two-week −7.7%/wk, because the 480/474 pair that starts that two-week window was itself
   backlog-inflated.
3. **The bands are too wide.** Thirteen-plus rounds of +1 scores have clustered near the median
   (49th, 50th, 40th, 41st, 40th…). Combined with the fall in realised weekly sd (0.0570 → 0.0484 cases;
   0.1638 → 0.1259 deaths), this is a calibration signal, not noise. **Change: σ tightened ~20% at +1,
   ~15% at +2/+3, ~12% at +4** (§3.3), with the right skew retained in full because the batch-release
   mechanism (07-22 +369; 11-17 +109; 12-05 +90) is a one-sided risk.
4. **The death pulse stayed unwound and the CFR route stayed right.** Last run refused to extrapolate
   the +3%/wk direct death fits and took the CFR route; the realised marginal CFR on the +1 increment
   was 0.5508 against a forecast 0.5531 — a 0.4% error. **The same 0.85 CFR / 0.15 direct-fit weighting
   is retained**, and it again pulls the death path below what the 6/7/10-point direct fits imply.
5. **The suspect stock turned the other way.** Mon–Fri `suspected_cases_in_isolation` rose
   1060.8 → **1110.6** (+4.7%) while weekly confirmations fell 438 → ~410 (−6.4%): suspects per unit of
   weekly confirmed incidence moved **2.422 → 2.709 (+11.8%)**. A lengthening queue. Read together with
   the partial 12-19 publication, this says the *pipeline* is slowing slightly, not that case-finding has
   collapsed. **Change: the §7 delay curve is slowed slightly (cases F(6) 0.56 → 0.54; deaths 0.68 →
   0.66) and the §6 case reporting rate is cut a token 0.441 → 0.438**; most of the signal is routed to
   late reporting, not to underreporting, because the 12-19 isolation stock fell 1036 → 909 (−127),
   i.e. the queue is being drained rather than abandoned.
6. **Spillover: the first genuinely declining update.** Last week the four factors cancelled. This week
   exposure intensity falls 5.6%, the neighbour case-free base lengthens 3.8%, and the festive tilt
   front-loads onto +1/+2 while unwinding at +3/+4, so the net multipliers are
   **0.991 / 0.943 / 0.900 / 0.883** (§5) — probabilities fall at every horizon beyond +1.

**Run record (+1 cell):** over, over, UNDER, under, UNDER, (cases on / deaths badly under), BOTH ON
TARGET, both under, cases dead-on / deaths mildly over, both mildly under, both over, cases on (40th) /
deaths materially over (77th), both essentially exact (49th / 50th), **now both mildly over (40th /
41st)**. Fourteen rounds; the dispersion of those percentiles is far narrower than the σ ladder implies,
which is the evidence behind change 3.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation. Data rows run to **2026-12-19**, but the **12-19 row carries only `recovered` (3849) and `isolation` (909)** — `national_cumulative_confirmed_cases` and `..._deaths` are blank. **The confirmed series therefore ends 2026-12-18 (13566 / 6800)**, which I verified line by line (last populated confirmed row = line 211). Every date 2026-11-03 → 2026-12-18 carries non-blank cases, deaths, recovered and isolation — no gap in the last 46 days. The `national_cumulative_suspected_*` and `..._under_investigation` columns are empty throughout the recent window |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard, snapshots 2026-07-21 and **2026-07-28**: cum cases **20**, cum deaths **2**, recoveries 18, **imported 15, local 5**, contacts listed 831 / completed-21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 2482 → 3525. **No change in 21 weeks** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases in this outbreak; last non-zero day **2026-06-21** (cumulative 20), zeros thereafter to 2026-07-28 |
| `data/processed/outdated_INSP_reports.csv` | Logged SitRep supersessions (not re-read this run; unchanged per prior round, newest 2026-10-05) |
| `reasoning/2026-12-15_all-forecast.md`, `forecasts/all/{numbers,spread,underreporting,future_underreporting}/2026-12-15.csv` | Prior companion round — used as a prior, scored in §0, revised throughout. **Not copied.** |

Per the runtime contract, the three single-target agents' 2026-12-22 outputs (`forecasts/numbers/`,
`forecasts/underreporting/`, `forecasts/future_underreporting/` and `reasoning/2026-12-22_*.md`) were
**not opened**; this is an independent parallel estimate on the same frame.

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are **never** added to the
target. There are no WHO or aggregator series in the repo, so no cross-source disagreement can arise;
the DRC series is the sole reference for every count in all five CSVs.

**Interpolations required: TWO.** Sat **2026-12-19** and Sun **2026-12-20** are not published for the
confirmed series. Their joint increment is estimated in §3.1 (cases **122**, deaths **62**) by three
competing estimators; the spread between them is carried into σ. Every other number in §3 is a
difference of two published cumulative values.

**Safety scope.** Only population-level surveillance aggregates (counts, rates, reporting completeness,
delays) and published epidemiological summaries are used. No laboratory, diagnostic, clinical-management,
sample-handling or pathogen-handling material is used, retrieved, restated or reconstructed from any
source. Where a source mixes such material with public-health context, only the high-level
epidemiological aggregate is used. Nothing here is operational guidance.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-12-22**; information cutoff **2026-12-22T05:59Z**.
  Check: 2026-01-01 = Thursday, not a leap year, days through November = 334. doy(12-22) = 356;
  (356−1) mod 7 = 355 − 350 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(12-20) = 354; (353) mod 7 = 353 − 350 = 3 → Thu + 3 = **Sunday** ✔.
  doy(12-18) = 352 → (351) mod 7 = 1 → Thu + 1 = **Friday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-12-18** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *or* deaths. **Anchor: 13566 cases, 6800 deaths.** (The 12-19 row is later but carries neither.)

| horizon | horizon_date | days_from_anchor | `new` interval | length |
|---|---|---|---|---|
| +1 | 2026-12-27 | **9** | 12-19 → 12-27 | 9 d (bridge; contains Fri 12-25) |
| +2 | 2027-01-03 | **16** | 12-28 → 01-03 | 7 d (contains Fri 01-01) |
| +3 | 2027-01-10 | **23** | 01-04 → 01-10 | 7 d |
| +4 | 2027-01-17 | **30** | 01-11 → 01-17 | 7 d |

  doy 361, 368 (=2027-01-03), 375, 382; (d−1) mod 7 = 3 each → all Sundays ✔.
  361−352 = 9, 368−352 = 16, 375−352 = 23, 382−352 = 30 ✔.
- `current_week_ending` = **2026-12-20** (latest Sunday on or before 12-22). Cohort week Mon 12-14 →
  Sun 12-20, **5/7 observed** (12-14 … 12-18). Its +1…+4 end 12-27, 2027-01-03, 01-10, 01-17 =
  `horizon_date` at the same +k ✔.
- **Neighbour set:** Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda,
  South Sudan, Tanzania, **Uganda**, Zambia, plus `ANY_NEIGHBOUR`. Countries with only isolated imported
  or medevac cases and no DRC land border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is in any median**. The August peak,
  September trough, seven-week plateau, autumn decline, the upturn to w/e 11-29, the w/e 12-06 death
  pulse and the current two-week decline are attributed to non-pharmaceutical response (case finding,
  isolation, safe burial), chain depletion and reporting-pipeline dynamics; the repo gives no measure of
  response intensity, so any effect size is inferred only from the trajectories — stated as a limitation.
  There is no in-repo evidence either way about a new intervention starting in-window; that possibility
  is carried in the **lower tail** of §3.3, not the median.

---

## 3. Deliverable 1 — Numbers (`forecasts/all/numbers/2026-12-22.csv`)

### 3.1 The series, and the two estimated days

**Daily increments, 2026-12-13 → 2026-12-18** (differences of published cumulative values):

| date | day | cases | deaths | isolation stock |
|---|---|---|---|---|
| 12-13 | Sun | 13278−13210 = **68** | 6635−6598 = **37** | 1102 |
| 12-14 | Mon | 13346−13278 = **68** | 6678−6635 = **43** | 1104 |
| 12-15 | Tue | 13392−13346 = **46** | 6710−6678 = **32** | 1135 |
| 12-16 | Wed | 13445−13392 = **53** | 6741−6710 = **31** | 1135 |
| 12-17 | Thu | 13493−13445 = **48** | 6767−6741 = **26** | 1143 |
| 12-18 | Fri | 13566−13493 = **73** | 6800−6767 = **33** | 1036 |
| 12-19 | Sat | *(blank)* | *(blank)* | 909 |

Mon–Fri block: cases 68+46+53+48+73 = **288** (prior week 318, **−9.4%**; two weeks ago 302);
deaths 43+32+31+26+33 = **165** (prior 191, **−13.6%**; two weeks ago 207).
Rolling-7 to 12-18 (12-12 … 12-18): cases 13566 − 13158 = **408**; deaths 6800 − 6575 = **225**
(against 452 / 266 for the rolling-7 to 12-12: **−9.7% / −15.4%**).

**The two estimated days (Sat 12-19 + Sun 12-20).** The Sat+Sun block, not the two days separately, is
what the bridge needs. Five clean recent Sunday-weeks give:

| w/e | Mon–Fri | Sat+Sun | ratio S+S ÷ Mon–Fri | share of week | week |
|---|---|---|---|---|---|
| 11-15 | 326 | 60 + 56 = **116** | 0.3558 | 0.2624 | 442 |
| 11-22 | 330 | 59 + 65 = **124** | 0.3758 | 0.2731 | 454 |
| 11-29 | 368 | 64 + 48 = **112** | 0.3043 | 0.2333 | 480 |
| 12-06 | 302 | 90 + 82 = **172** | 0.5695 | 0.3629 | 474 |
| 12-13 | 318 | 52 + 68 = **120** | 0.3774 | 0.2740 | 438 |

*(a) ratio to Mon–Fri.* Mean 1.9828/5 = **0.39656** × 288 = **114.2**.
*(b) share of week.* Mean 1.4057/5 = **0.28114** → week = 288/0.71886 = 400.6 → S+S = **112.6**.
*(c) absolute level.* Trimmed mean of the five (drop max 172 and min 112) = (116+124+120)/3 = **120.0**.

Per §0 lesson 1 the weights are **0.30 / 0.25 / 0.45** — the absolute form now leads, because (a) and
(b) are both anchored on the same weak Mon–Fri block and have run low two weeks running:
0.30×114.2 + 0.25×112.6 + 0.45×120.0 = 34.26 + 28.15 + 54.00 = **116.4 → 116**.
This is then **lifted to 122** so that it is consistent with the week-level base (§3.2: base 421 implies
S+S = 421 − 288 = 133; I take roughly the midpoint of 116 and 133, nearer the day-level blend). Adopted
**Sat 12-19 + Sun 12-20 = 122 cases**, split 61 / 61 for the §5 pre-cutoff slice only.
**Raw w/e 12-20 = 288 + 122 = 410.**

Deaths, same three estimators on (61, 57, 57, 95, 60) with Mon–Fri (178, 182, 193, 207, 191):
(a) mean ratio 1.7242/5 = 0.34484 × 165 = **56.9**; (b) mean share 1.2753/5 = 0.25506 → week =
165/0.74494 = 221.5 → **56.5**; (c) trimmed mean (57+60+61)/3 = **59.3**.
Blend 0.30/0.25/0.45 = 17.07 + 14.13 + 26.69 = **57.9 → 58**, lifted on the same logic to **62**.
**Raw w/e 12-20 = 165 + 62 = 227.**

**Sunday-to-Sunday weekly series used for the fits** (all published except the last, part-estimated):

| week ending | new cases | new deaths | same-week d/c |
|---|---|---|---|
| 2026-08-16 | **640 ← peak** | **367 ← peak** | 0.573 |
| 2026-09-06 | 586 | 276 | 0.471 |
| 2026-09-27 | **383 ← trough** | **192 ← trough** | 0.501 |
| 2026-10-11 | 463 | 233 | 0.503 |
| 2026-10-18 | 486 | 221 | 0.455 |
| 2026-10-25 | 508 | 285 | 0.561 |
| 2026-11-01 | 472 | 239 | 0.506 |
| 2026-11-08 | 458 | 228 | 0.498 |
| 2026-11-15 | 442 | 239 | 0.541 |
| 2026-11-22 | 454 | 239 | 0.526 |
| 2026-11-29 | 480 | 250 | 0.521 |
| 2026-12-06 | **474** | **302** | **0.637** |
| 2026-12-13 | **438** | **251** | 0.573 |
| **2026-12-20** | **410 est** | **227 est** | **0.554** |

**Log-linear fits on the Sunday weekly series** (%/week, last point = 410 / 227):

| points | 3 | 4 | 5 | 6 | 7 | 8 | 10 |
|---|---|---|---|---|---|---|---|
| cases | −7.00 | −5.37 | −2.91 | −1.41 | −1.09 | −1.12 | **−1.44** |
| deaths | −14.07* | −5.14* | −1.34 | +0.22 | +1.14 | −0.43 | **+0.74** |

\*computed on the 223 variant; the sign and order of magnitude are unchanged at 227.

Worked, cases 10-pt (486, 508, 472, 458, 442, 454, 480, 474, 438, 410; x = −4.5…4.5, Σx² = 82.5):
Σxy = 4.5(ln410 − ln486) + 3.5(ln438 − ln508) + 2.5(ln474 − ln472) + 1.5(ln480 − ln458) + 0.5(ln454 − ln442)
= 4.5(−0.170052) + 3.5(−0.148262) + 2.5(0.004228) + 1.5(0.046917) + 0.5(0.026787)
= −0.765234 − 0.518917 + 0.010570 + 0.070376 + 0.013394 = −1.189811; /82.5 = −0.0144220 → **−1.44%/wk**.
Worked, deaths 10-pt (233, 221, 285, 228, 239, 239, 250, 302, 251, 227):
Σxy = 4.5(ln227 − ln233) + 3.5(ln251 − ln221) + 2.5(ln302 − ln285) + 1.5(ln250 − ln228) + 0.5(0)
= 4.5(−0.026091) + 3.5(0.127291) + 2.5(0.057938) + 1.5(0.092117) = 0.611130; /82.5 → **+0.74%/wk**.

**Two cross-checks immune to the weekend estimate.**

*(i) Mon–Fri-only series* (every value a difference of published cumulatives; no estimated day):
326, 330, 368, 302, 318, **288**. 6-point fit, Σx² = 17.5:
Σxy = 2.5(ln288 − ln326) + 1.5(ln318 − ln330) + 0.5(ln302 − ln368)
= 2.5(−0.123936) + 1.5(−0.037041) + 0.5(−0.197656) = −0.464230; /17.5 = −0.0265274 → **−2.62%/wk**.
Last three only (302, 318, 288): ln(288/302)/2 = −0.023733 → **−2.35%/wk**.

*(ii) 14-day blocks, weekly equivalents* (pure differences of published cumulatives):

| 14-day block | cases | weekly equiv | deaths | weekly equiv |
|---|---|---|---|---|
| 10-10 → 10-23 | 9876 − 8914 = 962 | 481.0 | 4803 − 4315 = 488 | 244.0 |
| 10-24 → 11-06 | 10878 − 9876 = 1002 | 501.0 | 5302 − 4803 = 499 | 249.5 |
| 11-07 → 11-20 | 11762 − 10878 = 884 | 442.0 | 5775 − 5302 = 473 | 236.5 |
| 11-21 → 12-04 | 12668 − 11762 = 906 | 453.0 | 6289 − 5775 = 514 | 257.0 |
| 12-05 → 12-18 | 13566 − 12668 = 898 | 449.0 | 6800 − 6289 = 511 | 255.5 |

Last-4 case fit: Σxy = 1.5(ln449 − ln501) + 0.5(ln453 − ln442) = 1.5(−0.109584) + 0.5(0.024582) =
−0.152085; /5 = −0.030417 per 2-week step → **−1.51%/week**. Deaths: Σxy = 1.5(0.023763) +
0.5(0.083127) = 0.077209; /5 = 0.0154418 per 2-week step → **+0.77%/week**.

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 0.972 (5-pt) / 0.972 / 0.978 / 0.978 / **0.972** (10-pt); Mon–Fri-only 0.949; 14-day 0.970 →
**range 0.95–0.98, central ≈ 0.97** (last run 0.98).
deaths 0.974 (5-pt) / 1.004 / 1.023 / 0.991 / **1.015** (10-pt); 14-day 1.016 → **range 0.97–1.02,
central ≈ 1.00** (last run 1.03). Both metrics have moved down; neither is far from 1.

**Counterweights that shape the bands.**
(a) *The death pulse stayed unwound.* Lag-1 death-to-case ratios (deaths week t ÷ cases week t−1):
    0.551 (11-29), **0.629** (12-06), 0.530 (12-13), **0.518** (12-20 est). The spike has not recurred.
    The closed-case (outcome-split) CFR at 12-18 is 6800/(6800+3815) = 6800/10615 = **0.6406**, barely
    changed from 0.6394 at 12-12: the ceiling held.
(b) *Active pool still growing, slowly.* cases − deaths − recovered: 2891 (12-12) → 2914 (12-13) →
    13566 − 6800 − 3815 = **2951** (12-18). Resolutions over 12-13…12-18 (165 deaths + 86 recoveries =
    251 in 6 d = 41.8/day) still run below new confirmations (288 in 6 d = 48.0/day). The reservoir is
    not yet being drawn down — the single best argument against extrapolating the raw −7.7%/wk.
(c) *Recoveries slowed further*: 86 in 6 days = 14.3/day on 12-13→12-18, against 18.2/day the prior
    week; then a one-day jump of **+34 on 12-19** (3815 → 3849) alongside an isolation-stock fall of
    **−127** (1036 → 909). That pairing is a discharge/clearance event, and it is the main reason the
    +1 upside tail is kept fat: a queue being cleared can post as a batch of confirmations.
(d) *Suspect stock up against falling confirmations.* Mon–Fri mean 1060.8 → **1110.6** (+4.7%) while
    weekly confirmations fell 438 → 410 (−6.4%); suspects per unit of weekly confirmed incidence
    2.422 → **2.709** (+11.8%). A lengthening queue → slower pipeline (feeds §7), and a mild caution
    against reading the whole case dip as incidence.
(e) *Investigation queue / suspected-case columns* — blank throughout the recent window; **cannot
    assess**.
(f) *Publication reliability.* The **12-19 row published without confirmed cases/deaths** — the first
    partial publication since 2026-10-07/10-08. Direct in-repo evidence that the year-end period is
    already degrading publication completeness.
(g) *Holiday calendar.* +1 contains Fri 12-25 and +2 contains Fri 01-01. No in-repo December precedent
    exists for this outbreak (it began May 2026). Structural prior: a mild reporting dip in those two
    weeks with partial catch-up at +3.

**Read adopted:** reported confirmed cases peaked at 640 (w/e 08-16), troughed at 383 (09-27), held a
seven-week plateau at ~463–508, rose to 480, and are now in a **two-week, genuinely-observed decline**
along a **≈ −1.5 to −2.6%/week** path with Rt ≈ 0.97. Reported confirmed deaths peaked at 367, troughed
at 192, spiked to 302 on a one-week backlog flush, and have fallen two weeks to ~227, with the marginal
CFR settling near 0.55 and the long-run drift flat. No pharmaceutical effect invoked.

### 3.2 Central paths

**Cases — the base.** Three independent reads of the *current* weekly level:

1. *Raw estimate* for w/e 12-20 = **410** (30% of it estimated: 122 of 410).
2. *Fitted-at-now*, i.e. each log-linear fit evaluated at its own last x. Worked (8-pt): mean(ln y) =
   48.926624/8 = 6.1158280; slope −0.0112336; x = 3.5 → ln ŷ = 6.1158280 − 0.0393176 = 6.0765104 →
   410 × exp(6.0765104 − 6.016157) = 410 × 1.062211 = **435.5**. Same for 7-pt **435.7**, 10-pt
   **432.4**, 6-pt **433.4**; mean **434.3**. (All four sit above 410 because 410 is a negative residual.)
3. *Two-week mean* (438, 410) = **424.0**.

Blend **0.45 / 0.30 / 0.25** (unchanged — §0 shows this blend hit the realised level to 0.2%):
0.45×410 + 0.30×434.3 + 0.25×424.0 = 184.50 + 130.29 + 106.00 = 420.79 → **adopted base 421**.
Independent corroboration: the last 14-day block averages 449/week centred near 12-11.5; carried forward
0.786 weeks at the 14-day-fit rate (−1.51%) gives 449 × exp(−0.011968) = **443.7** — above 421, which is
the expected direction for a smoother that lags a turning series, and the gap (5%) is the size of the
disagreement the §3.3 bands must cover.

**Trend.** Adopted weekly ratios **0.980, 0.980, 0.981, 0.982** (mean ≈ **−1.9%/wk**). This sits between
the 6–10-point Sunday fits (−1.09 to −1.44) and the Mon–Fri-only fits (−2.35 to −2.62), with the 14-day
blocks (−1.51) in the same zone. The 3/4/5-point fits (−7.0/−5.4/−2.9) are discounted because they hinge
on the part-estimated last point and on the backlog-inflated 480/474 pair; but they are the reason the
trend steepens at all versus last run's −1.35%.

**Holiday calendar factor** (structural prior, no in-repo precedent; weak in-repo support from the 12-19
partial publication): **0.975** (w/e 12-27), **0.965** (w/e 01-03), **1.030** (w/e 01-10), **1.005**
(w/e 01-17). Net over the four horizon weeks = 0.975 × 0.965 × 1.030 × 1.005 = **0.9739** — a ~2.6%
drag, i.e. most dipped reports are assumed to arrive later in the window rather than to be lost, with a
small residue pushed beyond 01-17.

| w/e | trend level | × holiday | adopted |
|---|---|---|---|
| 2026-12-20 | 421 (base) | — | **421** |
| 2026-12-27 | 421 × 0.980 = 412.6 | ×0.975 = 402.3 | **402** |
| 2027-01-03 | 412.6 × 0.980 = 404.3 | ×0.965 = 390.1 | **390** |
| 2027-01-10 | 404.3 × 0.981 = 396.6 | ×1.030 = 408.5 | **409** |
| 2027-01-17 | 396.6 × 0.982 = 389.5 | ×1.005 = 391.4 | **391** |

- **+1 `new` (9-day bridge 12-19 → 12-27) = Sat+Sun estimate (122) + w/e 12-27 (402) = 524.**
- +2 **390**; +3 **409**; +4 **391**.
- Cumulative: 13566 + 524 = **14090**; +390 = **14480**; +409 = **14889**; +391 = **15280**.
  Σ new = 524+390+409+391 = 1714 = 15280 − 13566 ✔.
- Daily sanity: 1714/30 = **57.1/day** vs the observed Mon–Fri 288/5 = 57.6/day (−0.8%) and the
  rolling-7 to 12-18 408/7 = 58.3/day (−2.0%); mean horizon weekly level 1592/4 = 398 vs base 421 =
  −5.5%, against trend −1.9%/wk × ~2.5 weeks = −4.7% plus the ~2.6% holiday drag spread over four
  weeks ✔.

**Deaths — the base.** Same three reads: raw **227**; fitted-at-now (7-pt 255.5, 8-pt 247.6, 10-pt
254.7, 6-pt 251.7; mean **252.4**); two-week mean (251, 227) = **239.0**. The w/e 12-06 flush is now
outside the two-week window, so the standard **0.45 / 0.30 / 0.25** blend is restored (last run used
0.55/0.30/0.15 to defend against the flush): 0.45×227 + 0.30×252.4 + 0.25×239.0 = 102.15 + 75.72 +
59.75 = 237.62 → **adopted base 238**.

**Two CFR routes, blended 0.50 / 0.50.**
*Route A (same-week marginal CFR on the case path).* Observed same-week CFR: 0.561 (10-25), 0.506,
0.498, 0.541, 0.526, 0.521, **0.637** (12-06), 0.573 (12-13), **0.554** (12-20 est).
Four-week robust (11-29…12-20) = (250+302+251+227)/(480+474+438+410) = 1030/1802 = **0.5716**;
eight-week (11-01…12-20) = 1975/3628 = **0.5444**; latest week **0.554**; rolling-7 to 12-18
225/408 = **0.5515**.
Adopted glide **0.556, 0.553, 0.550, 0.547** — starting between the four-week and eight-week reads, at
the latest-week/rolling-7 consensus, decaying ~0.003/week toward, but not to, the eight-week base.
→ 0.556 × 402 = **223.5**; 0.553 × 390 = **215.7**; 0.550 × 409 = **225.0**; 0.547 × 391 = **213.9**.
*Route B (lag-1 CFR on the lagged case path).* Lag-1 ratios 0.551, 0.629, 0.530, **0.518**; four-week
mean 2.228/4 = **0.557**. Adopted lag-1 glide 0.550, 0.548, 0.546, 0.544 applied to the *previous*
week's cases (410, 402, 390, 409): → **225.5**; **220.3**; **212.9**; **222.5**.
*Weighting:* 0.50/0.50 — the two differ only in lag assumption and the repo has no line list to separate
them. Blend: **224.5, 218.0, 219.0, 218.2**.

*Cross-check against the direct death trend, and the final nudge.* Fits one step beyond at w/e 12-27:
7-pt 258.5, 8-pt 246.5, 10-pt 256.6, 6-pt 252.2; mean **253.5**, ×0.975 holiday = 247.2 — about 10%
above the CFR blend, still pulled up by the 302. Per §0 lesson 4 the CFR route dominates, but the direct
fits are not zero evidence: a **0.85 / 0.15** blend at +1 gives 0.85×224.5 + 0.15×247.2 = **227.9**, a
**+1.5%** lift, which is applied uniformly to all four horizons. Adopted death path: **228, 221, 222,
222**.

- **+1 `new` (9-day bridge) = Sat+Sun estimate (62) + w/e 12-27 (228) = 290.**
- +2 **221**; +3 **222**; +4 **222**.
- Cumulative: 6800 + 290 = **7090**; +221 = **7311**; +222 = **7533**; +222 = **7755**.
  Σ new = **955** = 7755 − 6800 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **6800/13566 = 50.125%**, against 49.947% at 12-12 → drift
  **+0.178 pp over 6 days = +0.208 pp/week**, down again from +0.265 the week before and +0.537 two
  weeks before.
- Forecast cumulative CFR: 7090/14090 = **50.319%** → 7311/14480 = **50.490%** → 7533/14889 = **50.594%**
  → 7755/15280 = **50.753%**. Step drifts +0.151 pp/wk (anchor → +1, over 9 days), then +0.171, +0.104,
  +0.158 — flat-to-decelerating, consistent with a marginal CFR settling near 0.55 against a cumulative
  level of 0.50.
- Forecast marginal CFR on cumulative increments: 290/524 = **0.5534**; 511/914 = **0.5591**;
  733/1323 = **0.5541**; 955/1714 = **0.5572** — all inside the observed same-interval range
  0.455–0.637, above the eight-week base 0.5444, and all below the closed-case ceiling **0.6406**.
  *This is the most consequential death judgement:* holding the four-week 0.5716 would put +4 weekly
  deaths at ~224 (≈ hi10); holding the eight-week 0.5444 would put it at ~213 (≈ lo30).

### 3.3 Intervals — construction, recalibration, and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z), with **σ_up > σ_dn** (mild right skew) because the counting process
is bounded below by zero and batch releases are a demonstrated mechanism (07-22 +369; 11-17 +109;
12-05 +90; and the 12-19 queue drain in §3.1(c)).
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th
−0.253, 45th −0.126, 50th 0, mirrored above. lo90/hi90 = 5th/95th … lo10/hi10 = 45th/55th.

*Empirical calibration.* Sample sd of the last eight weekly **case** log-ratios (w/e 11-01 → 12-20:
−0.073502, −0.030110, −0.035559, +0.026787, +0.055689, −0.012579, −0.078988, −0.066062; mean −0.026791;
Σdev² = 0.0164120 over 7 d.f.) = **0.04842** — down from last run's 0.05700. The same eight **death**
log-ratios (−0.176025, −0.047119, +0.047119, 0, +0.044997, +0.188966, −0.184974, −0.100505; mean
−0.028443; Σdev² = 0.1110029 over 7 d.f.) give **0.12593**, down from 0.16380. Deaths remain
**2.60×** noisier than cases on the weekly scale.

*Bottom-up decomposition for the +1 case bridge* (the basis of the recalibration):
innovation over ~1.3 weeks 0.0484 × √1.3 = 0.0552; two estimated days 122/524 = 23% of the bridge at
~12% sd → 0.028; trend uncertainty ±1%/wk over 1.3 wk → 0.013; holiday-factor uncertainty (dip anywhere
from 0 to −10% on the 402 portion, sd ≈ 3.5%) → 0.027. Total √(0.0552² + 0.028² + 0.013² + 0.027²) =
√0.004707 = **0.069**. I adopt **0.115 / 0.140**, i.e. 1.7× bottom-up on the downside and 2.0× on the
upside, leaving explicit room for batch releases and model error. That is a **~21% tightening** on last
run's 0.1450 / 0.1700.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1150 / 0.1400 | 0.1550 / 0.1850 | 0.1900 / 0.2250 | 0.2200 / 0.2600 |
| cases, weekly `new` | (bridge = +1 increment) | 0.1750 / 0.2050 | 0.2100 / 0.2450 | 0.2400 / 0.2800 |
| deaths, cumulative increment | 0.1450 / 0.1750 | 0.1950 / 0.2300 | 0.2350 / 0.2750 | 0.2650 / 0.3100 |
| deaths, weekly `new` | (bridge = +1 increment) | 0.2200 / 0.2550 | 0.2550 / 0.2950 | 0.2850 / 0.3300 |

(Reductions versus last run: cases −20.7% / −18.4% / −15.6% / −13.7% on σ_dn at +1…+4; deaths −19.4% /
−17.0% / −14.5% / −13.1%. The reduction tapers with horizon because the empirical evidence of
over-width is strongest where it was tested — at +1 — and because the holiday weeks add pure
reporting-timing variance at +1/+2 that the historical sd does not contain.)

Worked (cases +1, median 524): lo90 = 524 × exp(−1.645 × 0.1150) = 524 × 0.827670 = 433.7 → **434**;
hi90 = 524 × exp(1.645 × 0.1400) = 524 × 1.258970 = 659.7 → **660**; lo50 = 524 × exp(−0.674 × 0.1150) =
524 × 0.925418 = 485.0 → **485**; hi50 = 524 × exp(0.674 × 0.1400) = 524 × 1.098956 = 575.9 → **576**.
Cumulative = 13566 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(13566 + 434 = 14000 … 13566 + 660 = 14226).
Worked (deaths +3 cumulative increment, median 733): lo90 = 733 × exp(−1.645 × 0.2350) = 733 × 0.679374
= 498.0 → 498 → cumulative 6800 + 498 = **7298**; hi90 = 733 × exp(1.645 × 0.2750) = 733 × 1.572040 =
1152.3 → 1152 → **7952**.

**Why the widths move as they do.**
1. *Cumulative increments widen with horizon* (cases 90% band −17.2/+25.9% at +1 → −30.4/+53.4% at +4):
   trend uncertainty compounds over four steps, and the holiday weeks add a timing component that does
   not average out within the window.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new
   −32.7/+58.6% vs +4 increment −30.4/+53.4%): one week is noisier than a four-week aggregate in which
   oscillation partly averages out. Successive four-week case sums (1834, 1827, 1816, **1760**) differ
   by ≤3.1% while single weeks have moved ±25%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.030–0.045): realised weekly
   log-ratio sd 0.126 vs 0.048; they are roughly half the counts, hence more Poisson noise; and the
   arrival process is demonstrably lumpy (+18.9%, −18.5%, −10.1% single-week moves inside the sample).
4. *The +1 band is the only one covering 9 days*, the only one containing two estimated days, and the
   only one containing Christmas. Its σ is nevertheless the tightest — because the first six of its nine
   days' worth of underlying incidence is already largely determined, and because §0 lesson 3 is
   strongest there.

Daily sanity: +4 case cumulative-increment lo90 1194/30 = **39.8/day** (−31% on the current 57.6/day,
i.e. a sustained ≈−9%/week slide — the room left for an intervention or chain depletion the repo does
not record) and hi90 2629 = **87.6/day** (+52%). +4 weekly-new hi90 **620** is 3.1% *below* the all-time
weekly peak of 640, so under 5% mass on a frank resurgence past August — appropriate with case
Rt ≈ 0.97 but a live holiday-rebound scenario.

**Monotonicity (verified column by column).** Case cumulative increments lo90 434/708/968/1194; lo50
485/823/1164/1478; median 524/914/1323/1714; hi50 576/1035/1540/2042; hi90 660/1239/1916/2629. Death
cumulative increments lo90 228/371/498/618; lo50 263/448/626/799; median 290/511/733/955; hi50
326/597/882/1177; hi90 387/746/1152/1590. Cumulative levels therefore exceed the anchor and are
non-decreasing across horizons at all 19 quantile levels ✔. All values non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points (`forecasts/all/turning_points/2026-12-22.csv`)

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). Regimes are defined on the new-case and
new-death curves, never on the cumulative series, and each metric is read from its own series.

### 4.1 Current dynamics

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 12-20, 5/7 observed) | **410 est** (base 421) | **227 est** (base 238) |
| previous three weeks | 474 → 438 → **410** | 302 → 251 → **227** |
| two-week log-growth | ln(410/474)/2 = **−7.25%/wk** | ln(227/302)/2 = **−14.3%/wk** |
| Mon–Fri 5-day block, last step | 318 → **288** (**−9.4%**) | 191 → **165** (**−13.6%**) |
| Mon–Fri block, two steps | 302 → 318 → 288 → fit **−2.35%/wk** | 207 → 191 → 165 → fit **−11.4%/wk** |
| Mon–Fri 6-point fit | 326/330/368/302/318/288 → **−2.62%/wk** | 178/182/193/207/191/165 → **−1.35%/wk** |
| rolling-7 window, 12-12 → 12-18 | 452 → **408** (−9.7%) | 266 → **225** (−15.4%) |
| 14-day blocks, weekly equiv | 481/501/442/453/**449** → fit **−1.51%/wk** | 244/249.5/236.5/257/**255.5** → fit **+0.77%/wk** |
| Sunday-weekly 5…10-pt slopes | −2.9 / −1.4 / −1.1 / −1.1 / **−1.4** %/wk | −1.3 / +0.2 / +1.1 / −0.4 / **+0.7** %/wk |
| peak-to-now (18 wk, from w/e 08-16) | 421/640 → **−2.32%/wk** | 238/367 → **−2.40%/wk** |
| trough-to-now (12 wk, from w/e 09-27) | 421/383 → **+0.79%/wk** | 238/192 → **+1.79%/wk** |
| Rt proxy = exp(2·slope) | **0.95 – 0.98**, central **0.97** | **0.97 – 1.02**, central **1.00** |
| latest-direction read | **down**, and for the first time in weeks the within-week signals agree (Mon–Fri −9.4%, rolling-7 −9.7%, weekly −6.4%) | **down**, two weeks running, from a spike base |
| reporting artefact in the block? | **moderate** — two of seven days estimated (30% of the week); but the Mon–Fri block that carries the signal is fully observed | **moderate** — same two estimated days; the 14-day block still reads +0.77%/wk because it straddles the w/e 12-06 flush |

The two metrics point the **same** way, and the ambiguity that dominated the last two runs (Mon–Fri up
while the Sunday-week fell) has closed: every observed sub-block now falls. What remains ambiguous is
the *magnitude* — the raw two-week read (−7.25%/wk cases) is three times the longest fits (−1.4%/wk),
and the 14-day death block still reads positive.

`continued_trend` keeps the convention held for the last thirteen runs: **"the established medium-run
regime persists"** — the shallow post-peak decline that has governed each reported series since
2026-08-16 (cases −2.32%/wk, deaths −2.40%/wk over 18 weeks), i.e. a net change per week between the
`peak_decline` boundary and −0.7%/week. The adopted case path (−1.9%/wk net of holiday) and death path
(−1.6%/wk from base 238 to 222) both fall inside that band, so **both median paths classify as
`continued_trend`** at every horizon.

### 4.2 Bins, and the probabilities read off the Numbers distribution

"Now" = the §3.2 projection bases (**cases 421, deaths 238**), not the raw estimates 410/227, so the
bins and the Numbers medians share one origin.

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141761 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Both held: the steepest new three-week
  candidates (cases 480 → 410 = 0.9488/wk; deaths 250 → 227 = 0.9683/wk) are far shallower.
- **`continued_trend` / `plateau` boundary = 0.993^k** (held): a net decline shallower than 0.7%/week
  counts as the decline having stopped.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural
  prior, held): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 365.4 | 365.4–418.0 | 418.0–442.05 | 442.05 | 210.9 | 210.9–236.3 | 236.3–249.9 | 249.9 |
| +2 | 317.2 | 317.2–415.1 | 415.1–458.89 | 458.89 | 186.8 | 186.8–234.7 | 234.7–259.42 | 259.42 |
| +3 | 275.3 | 275.3–412.2 | 412.2–471.52 | 471.52 | 165.5 | 165.5–233.0 | 233.0–266.56 | 266.56 |
| +4 | 239.0 | 239.0–409.3 | 409.3–484.15 | 484.15 | 146.7 | 146.7–231.4 | 231.4–273.70 | 273.70 |

(421 × 0.868^k = 365.4/317.2/275.3/239.0; 421 × 0.993^k = 418.0/415.1/412.2/409.3;
421 × 1.05/1.09/1.12/1.15 = 442.05/458.89/471.52/484.15.
238 × 0.886^k = 210.9/186.8/165.5/146.7; 238 × 0.993^k = 236.3/234.7/233.0/231.4;
238 × 1.05/1.09/1.12/1.15 = 249.9/259.42/266.56/273.70.)

**The probabilities are the Numbers predictive mass in each bin** — read by linear interpolation along
the whole 19-point ladder, never from the median alone. **The +1 ladder must first be put on a weekly
basis**: the Numbers +1 cell is a 9-day bridge = Sat 12-19 + Sun 12-20 (estimated 122 cases / 62 deaths,
treated as fixed) + the week ending 12-27, so the weekly ladder is the bridge ladder **minus 122**
(cases) or **minus 62** (deaths). Treating the weekend as fixed puts all the +1 spread onto the 12-27
week, which mildly *overstates* that week's dispersion; under independence with sd_weekend ≈ 15 the
correct σ for the 12-27 week would be √(78.6² − 14.6²)/402 ≈ 0.19 against the 0.196 the subtraction
implies, so the distortion is under 4% and the quantile ordering is preserved exactly.

Cases +1 weekly ladder (5th…95th): 312, 330, 343, 354, 363, 371, 379, 387, 395, **402**, 411, 421, 431,
442, 454, 468, 484, 505, 538.
Deaths +1 weekly ladder: 166, 179, 188, 195, 201, 207, 212, 218, 223, **228**, 235, 241, 248, 256, 264,
274, 286, 301, 325.

*Worked — cases +1.* P(X < 365.4): between 363 (25th) and 371 (30th); (365.4 − 363)/8 = 0.300 →
26.50th → **P(PD) = 0.265**. P(X < 418.0): between 411 (55th) and 421 (60th); 7/10 = 0.700 → 58.50th →
0.585; **P(CT) = 0.585 − 0.265 = 0.320**. P(X < 442.05): between 442 (70th) and 454 (75th);
0.05/12 = 0.004 → 70.02nd → 0.7002; **P(PL) = 0.7002 − 0.585 = 0.115**; **P(RA) = 1 − 0.7002 = 0.300**.
Sum 1.000 ✔; rounded 0.27 / 0.32 / 0.11 / 0.30.

*Worked — cases +3 lower tail,* where 275.3 lies below lo90 (290): use the log-normal directly,
z = ln(275.3/409)/0.2100 = −0.395854/0.2100 = −1.8850 → Φ = **0.030**.
*Worked — cases +4 lower tail:* z = ln(239.0/391)/0.2400 = −0.492245/0.2400 = −2.0510 → Φ = **0.020**.
*Worked — deaths +2:* P(X < 186.8) between 184 (20th) and 191 (25th); 2.8/7 = 0.400 → 22.00th → 0.220.
P(X < 234.7) between 228 (55th) and 236 (60th); 6.7/8 = 0.8375 → 59.19th → 0.5919 → CT = 0.372.
P(X < 259.42) between 253 (70th) and 262 (75th); 6.42/9 = 0.7133 → 73.57th → 0.7357 → PL = 0.144,
RA = 0.264. Rounded 0.22 / 0.37 / 0.15 / 0.26.

| metric | horizon | PD | CT | PL | RA | ASC |
|---|---|---|---|---|---|---|
| cases | +1 | 0.27 | 0.32 | 0.11 | 0.30 | **0.68** |
| cases | +2 | 0.12 | 0.50 | 0.17 | 0.21 | **0.50** |
| cases | +3 | 0.03 | 0.48 | 0.21 | 0.28 | **0.52** |
| cases | +4 | 0.02 | 0.55 | 0.21 | 0.22 | **0.45** |
| deaths | +1 | 0.34 | 0.22 | 0.10 | 0.34 | **0.78** |
| deaths | +2 | 0.22 | 0.37 | 0.15 | 0.26 | **0.63** |
| deaths | +3 | 0.13 | 0.44 | 0.16 | 0.27 | **0.56** |
| deaths | +4 | 0.08 | 0.48 | 0.18 | 0.26 | **0.52** |

`continued_trend + any_substantial_change = 1` and `ASC = PD + PL + RA` at every cell ✔. Rounding to
2 dp was allocated to the component whose unrounded value sat closest to a .xx5 boundary, so each
adjustment is ≤0.006; the cells adjusted are cases +4 CT (0.5443 → 0.55), deaths +2 PL (0.1438 → 0.15)
and deaths +4 PL (0.1853 → 0.18).

*Reading.* `continued_trend` rises with k for both metrics because the CT bin widens much faster (its
0.868^k / 0.886^k floor falls 13% / 11% per week) than the tightened predictive distribution spreads.
The case `peak_decline` mass collapses from 0.27 to 0.02 because sustaining a −13.2%/week fall for four
straight weeks is far outside anything this outbreak has done since September — but at +1 it is the
**highest it has been in the run record (0.27)**, because the adopted +1 weekly median (402) already
sits 4.5% below "now" (421) and the −9.4% Mon–Fri step makes a −13.2% week genuinely plausible.
`peak_decline` at **+1 is higher still for deaths (0.34)**: the death +1 median (228) sits 4.2% below
"now" (238) and the death ladder is wider (σ_dn 0.145), so its lo60 (195) is well below the 210.9 floor.
`reacceleration` stays high at +1 for both metrics (0.30 / 0.34) for a structural reason worth naming:
the RA boundary is +5% on the **base** (421/238), and both bases sit *above* the raw current-week
estimates (410/227), so a mere repeat of the week *before* last (438/251) would land at or past the
boundary. The case `reacceleration` is **non-monotone** (0.30 / 0.21 / 0.28 / 0.22) purely because the
adopted path dips at +2 (New Year) and rebounds at +3 (catch-up) — a reporting artefact changing a
regime label, exactly as the spec anticipates. Probabilities are point-in-time and need not be monotone
in k; they are not.

---

## 5. Deliverable 3 — Spillover (`forecasts/all/spread/2026-12-22.csv`)

Event window: strictly **after the information cutoff (2026-12-22T05:59Z) and by `horizon_date`**. Using
the prior run's convention (to 00:00 on the horizon date): **4.751 / 11.751 / 18.751 / 25.751 days**,
against last run's 4.745 / 11.745 / 18.745 / 25.745. Window ratios **1.0013 / 1.0005 / 1.0003 /
1.0002** — essentially 1.000, because the forecast date and the horizon dates both moved forward by
exactly one week. That makes last round's per-neighbour probabilities a directly comparable prior and
the update a clean four-factor rescale.

**Factor 1 — exposure intensity.** Post-cutoff four-week DRC case increment = Σ new over 12-19 →
2027-01-17 (**1714**) minus the pre-cutoff slice (Sat 12-19 ≈ 61 + Sun 12-20 ≈ 61 + Mon 12-21 ≈ 53.5 +
0.25 × Tue 12-22 ≈ 13.8 = **189.3**) = **1525** over 25.751 days = **59.2 cases/day**, against last
run's 1614 over 25.745 = 62.7/day → **×0.9442**. (Monday share taken as 0.133 of the week from the six
recent Mondays 52, 72, 69, 60, 48, 68.)
**Factor 2 — neighbour case-free base.** Uganda's last non-zero case day is 2026-06-21; to 2026-12-15
that is 177 d = 25.29 weeks, to 2026-12-22 it is 184 d = **26.29 weeks** → **×(25.29/26.29) = 0.9620**.
**Factor 3 — window length**, per horizon as above (≈1.000).
**Factor 4 — festive-movement tilt (structural prior, no in-repo measurement).** Last run applied
×1.00 / 1.05 / 1.08 / 1.08 at +1…+4 for windows ending 12-20 … 01-10. This run the windows end 12-27 …
01-17, so the peak festive travel period (~12-20 → 01-05) sits **inside +1 and +2** and is progressively
**diluted** at +3 and +4. Adopted levels **×1.09 / 1.09 / 1.07 / 1.05**; the quantity applied to last
run's probabilities is therefore the *ratio* **1.090 / 1.038 / 0.991 / 0.972**.
**Eastern-corridor epidemic tilt: not applied** (×1.00). The DRC case curve is in a shallow but now
clearly-observed decline (median regime `continued_trend`, Rt ≈ 0.97) and the death spike has stayed
reverted, so there is no border-ward intensification to pass through. The series is national only, so I
cannot test whether the decline is concentrated in the border provinces — stated as the single largest
unmeasured input.

**Net multiplier** = window_ratio × 0.9442 × 0.9620 × tilt_ratio = window_ratio × 0.908320 × tilt_ratio:
**+1 ×0.991, +2 ×0.943, +3 ×0.900, +4 ×0.883**, applied to every neighbour and both events.
Worked (Uganda imported +4): 0.131 × 0.908320 × 0.972 = 0.131 × 0.882886 = 0.115658 → **0.116**.
Worked (Uganda imported +1): 0.027 × 1.0013 × 0.908320 × 1.090 = 0.027 × 0.991059 = 0.026759 → **0.027**.
Unlike last week — when four opposing movements cancelled — this week they align downward at +2…+4:
lower exposure, a longer neighbour case-free base, and an unwinding festive tilt. **This is the first
genuinely declining spillover update of the series, and it is arithmetic, not inertia.**

**Ranking (unchanged in order, all structural priors except the precedent):** Uganda ≫ Rwanda ≈ South
Sudan > Burundi > Tanzania > CAR ≈ RoC ≈ Zambia > Angola. Uganda leads on all four weighed drivers —
proximity of active DRC transmission, movement corridors, **importation precedent in this very outbreak
(20 confirmed cases, 15 imported / 5 local, 2 deaths, last case 2026-06-21)**, and the fact that its
outbreak was closed out with 821 of 831 contacts completing 21-day follow-up and 5465 travellers
screened, which is evidence of capable detection (raising `imported_case` detection probability) *and*
of capable containment (lowering `local_transmission` conditional on importation). Rwanda and South
Sudan follow on corridor volume and border length with the eastern provinces; Angola trails on distance
from any plausible hotspot.

**Drivers I could not assess:** (i) **province-level DRC incidence** — the series is national only, so I
cannot tell whether the case decline is in the Ituri/Nord-Kivu border zones or in interior zones;
(ii) current neighbour-side screening or preparedness — Uganda's dashboard has not refreshed for
**21 weeks** and no other neighbour has any file in the repo; (iii) outbound (DRC-ward) movement — the
mobility snapshot measures *into Uganda* only and is unchanged since 2026-07-28; (iv) informal-crossing
volume; (v) actual festive-season movement, which is why factor 4 is kept small and applied uniformly.

**`ANY_NEIGHBOUR` dependence assumption.** Events are **positively dependent** — all nine share one
driver, DRC-side epidemic intensity near the eastern border — so ANY must lie below the independence
value. I take **0.98 × the independence value**, i.e. a deliberately mild dependence discount, because
at these small per-neighbour probabilities the independence and comonotone bounds are close and the
correlation is partial, not strong. Worked, imported +4: Σp = 0.303; Σp² = 0.019311 → /2 = 0.0096555;
Σp³ ≈ 0.001781 → /3 = 0.000594; −Σln(1−p) ≈ 0.303 + 0.0096555 + 0.000594 = 0.3132495 → Π(1−p) =
0.731054 → independence **0.268946**; × 0.98 = **0.264**. Bounds: max_i p_i = 0.116 ≤ 0.264 ≤
min(1, Σp) = 0.303 ✔.
Imported +3: Σp = 0.231, Σp²/2 = 0.0055505, Σp³/3 = 0.000259 → Π = 0.789148 → independence 0.210852
× 0.98 = **0.207**; 0.088 ≤ 0.207 ≤ 0.231 ✔.
Local +4: Σp = 0.101, Σp²/2 = 0.0009575, Σp³/3 = 0.0000167 → Π = 0.903053 → independence 0.096947 ×
0.98 = **0.095**; 0.034 ≤ 0.095 ≤ 0.101 ✔. Local +1: Σp = 0.012, independence 0.011938 → × 0.98 =
0.011699 → **0.012**; 0.003 ≤ 0.012 ≤ 0.012 ✔ (binding at 3 dp, permitted since the constraint is ≤).
Every cell: non-decreasing across +1…+4 ✔; `local_transmission ≤ imported_case` ✔; ANY bounds ✔.

**Headline probabilities.** Uganda imported **0.027 → 0.058 → 0.088 → 0.116**; Uganda local
**0.003 → 0.011 → 0.022 → 0.034**; `ANY_NEIGHBOUR` imported **0.067 → 0.141 → 0.207 → 0.264**; ANY local
**0.012 → 0.032 → 0.060 → 0.095**. Roughly a **26% chance that at least one of the nine neighbours
officially confirms a BDBV case by 2027-01-17** (last week: 29% by 01-10), and a **9.5% chance that at
least one reports locally acquired transmission** (last week 11%).

---

## 6. Deliverable 4 — Underreporting nowcast (`forecasts/all/underreporting/2026-12-22.csv`)

Target: the share of **true** cases (by symptom onset) and deaths (by date of death) up to the anchor
**never** reported as confirmed. Reports still pending belong to §7, not here. One reporting-rate
distribution per metric; the other two quantities are monotone transforms of it.

**Signals triangulated.**
1. **Observed-vs-expected CFR.** Reported cumulative confirmed CFR = 6800/13566 = **50.13%**. The
   closed-case (outcome-split) CFR = 6800/(6800 + 3815) = **64.06%**. The cumulative figure is biased
   *down* by deaths still pending among the 2951 active cases; the closed-case figure is biased *up*
   because recoveries resolve more slowly than deaths. Published BDBV outbreak summaries put the true
   CFR materially below both — taking ~0.35 as a central value, r_C/r_D = 0.35/0.5013 = **0.698** on the
   cumulative read and 0.35/0.6406 = **0.546** on the closed-case read; central **≈ 0.62–0.70**. With
   r_D ≈ 0.640 this implies r_C ≈ **0.40–0.45**.
2. **Suspected cases never tested / standing suspect stock.** The Mon–Fri
   `national_suspected_cases_in_isolation` mean rose 1060.8 → **1110.6** (+4.7%) while weekly
   confirmations fell 438 → 410 (−6.4%). Suspects per unit of weekly confirmed incidence therefore moved
   2.422 → **2.709 (+11.8%)** — a lengthening queue. Two readings are possible: suspects *pending*
   (→ §7) or suspects *never tested* (→ §6). The 12-19 isolation fall of **−127** (1036 → 909) alongside
   a **+34** recovery jump says the queue is being **drained**, not abandoned, so the weight goes to §7.
   **Mildly negative for case ascertainment: cases −0.003.** Caveat: the repo cannot distinguish
   suspects resolved by confirmation from suspects discharged or reclassified without testing.
3. **Reported-CFR drift.** The cumulative CFR drift **decelerated again, +0.265 → +0.208 pp/week**, and
   the marginal CFR has settled at 0.55 with the lag-1 ratio at 0.518–0.530 for two straight weeks after
   the 0.629 spike. The case series is not losing ground relative to the death series.
   **Neutral-to-mildly-positive for cases; it is why the cut in signal 2 is only −0.003 and not larger.**
4. **Outcome-resolution throughput.** Recoveries slowed 18.2 → 14.3/day over 12-13…12-18 and total
   resolutions 50.2/day against 48.0/day of new confirmations, with the active pool rising 2891 → 2951.
   This is throughput, not ascertainment. The closed-case CFR ticked 0.6394 → 0.6406 and the cumulative
   0.4995 → 0.5013 — stable death capture. **Deaths held at 0.640.**
5. **Could not assess:** community-death share (no column anywhere in the repo), contact-follow-up
   completeness for DRC (the only contact data are Uganda's, 21 weeks stale, not transferable),
   care-seeking and access barriers, security/accessibility of affected zones, and the
   suspected-case/investigation queues (blank since 2026-08-04 / 2026-07-11). These five unassessable
   signals are the reason the bands stay as wide as they are and the reason σ is held constant.

**Adopted medians.** Cases **0.438** (0.441 − 0.003 from signal 2, tempered by signal 3). Deaths
**0.640** (unchanged; signals 1 and 4 both neutral). The case move is deliberately small — a quarter of
the size of the move two runs ago — because the dominant reading of the queue signal is *timing*, which
belongs to §7.

**Ladder construction.** A **logit-normal** on the reporting rate, which respects the (0,1] bound
automatically: logit(r) = logit(median) + σ·z, **σ = 0.55 for both metrics** (unchanged — the five
unassessable signals in (5) are unchanged, so the width should not move).
Cases: logit(0.438) = ln(0.438/0.562) = ln(0.779359) = **−0.249283**. lo90: −0.249283 − 1.645 × 0.55 =
−1.154033 → r = 1/(1 + e^{1.154033}) = 1/4.170955 = **0.240**; hi90: −0.249283 + 0.904750 = 0.655467 →
r = 1/(1 + e^{−0.655467}) = 1/1.519187 = **0.658**.
Deaths: logit(0.640) = ln(1.777778) = **0.575364**. lo90 = −0.329386 → 1/2.390114 = **0.418**;
hi90 = 1.480114 → 1/1.227580 = **0.815**.

**Transforms.** `underreporting_rate` = 1 − reporting_rate and `underreporting_factor` = 1/reporting_rate,
with **bounds swapped** (e.g. cases: underreporting_rate lo90 = 1 − 0.658 = **0.342**;
underreporting_factor lo90 = 1/0.658248 = **1.52**; medians map to medians, 1 − 0.438 = 0.562 and
1/0.438 = 2.28) ✔.

**Headline.** About **43.8% of true cases** and **64.0% of true deaths** are ever reported as confirmed;
i.e. roughly **2.28 true cases per confirmed case** (90% interval 1.52–4.17) and **1.56 true deaths per
confirmed death** (1.23–2.39).

**Internal CFR check.** Implied true CFR = reported CFR × (r_C/r_D) = 0.50125 × (0.438/0.640) = 0.50125
× 0.684375 = **0.343** — squarely inside a plausible BDBV range and consistent with signal 1's 0.35
input. On the closed-case read it is 0.6406 × 0.684375 = **0.438**, the upper bracket. The two reads
straddle a plausible truth, which is the coherence test this deliverable must pass. The implied true CFR
moved 0.344 → 0.343, i.e. essentially unchanged — appropriate for a week in which the CFR structure
itself barely moved.

---

## 7. Deliverable 5 — Late reporting (`forecasts/all/future_underreporting/2026-12-22.csv`)

Cohort: cases by **symptom onset** and deaths by **date of death** in Mon 2026-12-14 → Sun **2026-12-20**
**that will eventually be reported as confirmed**. Never-reported cases and deaths are excluded (they
are §6), so the denominator is the eventually-confirmed cohort.

**Signals.**
- *Right-truncation magnitude:* **2 of 7 cohort days are unobserved** (Sat 12-19, Sun 12-20; the
  confirmed series ends 12-18) — one more than last run, so `unreported_this_week` rises mechanically
  (cases 0.837 → **0.900**; deaths 0.699 → **0.784**). This is a calendar effect, not a deterioration in
  the surveillance system, and it is the single biggest driver of the level change in this deliverable.
- *Delay shape:* the suspect pipeline **lengthened** relative to confirmations this week (stock +4.7%,
  confirmations −6.4%; suspects per confirmation 2.422 → 2.709, +11.8%), and the 12-19 SitRep published
  without confirmed counts at all. Both say the pipeline is running slightly **slower**, so last run's
  "fast catch-up" curve is nudged slower rather than faster: cases F(6) 0.56 → **0.54**, deaths F(6)
  0.68 → **0.66**, with the tails pulled back correspondingly.
- *Metric difference:* deaths are confirmed faster relative to their cohort than cases, as in every
  prior run — a death occurring in an isolation/treatment setting enters the count promptly, whereas a
  case must first be detected as a suspect. Direct in-repo support remains the w/e 12-06 flush, when 302
  deaths were posted in one week against a 474-case base.
- *Could not assess:* the actual onset-date and death-date distributions (the series is by report date
  only, with no line list and no revision history), so the delay curve below is a **structural prior**
  and is the single largest unverifiable assumption in this deliverable.

**Median schedule (structural prior).** Share of the eventually-confirmed cohort reported within d days
of onset: cases F(0…7) = 0.01, 0.05, 0.11, 0.21, 0.32, 0.43, **0.54**, 0.63, continuing F(14) = 0.898,
F(21) = 0.952, F(28) = 0.972, F(35) = 0.981; deaths F(0…7) = 0.08, 0.19, 0.30, 0.42, 0.52, 0.59,
**0.66**, 0.72, continuing F(14) = 0.913, F(21) = 0.957, F(28) = 0.972, F(35) = 0.981. Intermediate days
are interpolated with smoothly decaying daily increments between the quoted knots (cases d8…d14: 0.065,
0.057, 0.047, 0.037, 0.029, 0.020, 0.013, summing to the 0.268 gap between F(7) and F(14) ✔; the other
segments are built the same way).

Elapsed days **at the data state (confirmed reports published through 12-18)** by onset day are 4, 3, 2,
1, 0, −1 and −2 (Mon 12-14 … Sun 12-20); the last two days contribute 0. The share already reported is
therefore cases (0.32 + 0.21 + 0.11 + 0.05 + 0.01 + 0 + 0)/7 = 0.70/7 = **0.100000** →
`unreported_this_week` = **0.900**; deaths (0.52 + 0.42 + 0.30 + 0.19 + 0.08 + 0 + 0)/7 = 1.51/7 =
**0.215714** → `unreported_this_week` = **0.784**.

Adding 7k days to each elapsed value gives cumulative reported shares at +1…+4. Worked for cases at +1
(elapsed 13, 12, 11, 10, 9, 8, 7): (0.885 + 0.865 + 0.836 + 0.799 + 0.752 + 0.695 + 0.630)/7 = 5.462/7 =
**0.780286**. The four horizons give **0.780286, 0.928286, 0.963000, 0.976571** (cases) and
**0.828571, 0.938143, 0.965571, 0.976571** (deaths), hence medians:

| quantity | cases | deaths |
|---|---|---|
| unreported_this_week (h 0) | **0.900** | **0.784** |
| late_report +1 | 0.780286 − 0.100000 = **0.680** | 0.828571 − 0.215714 = **0.613** |
| late_report +2 | 0.928286 − 0.780286 = **0.148** | 0.938143 − 0.828571 = **0.110** |
| late_report +3 | **0.035** | **0.027** |
| late_report +4 | **0.014** | **0.011** |
| still_unreported +1 … +4 | **0.220, 0.072, 0.037, 0.023** | **0.171, 0.062, 0.034, 0.023** |

Identity on the median scenario: cases 0.680286 + 0.148000 + 0.034714 + 0.013571 + 0.023429 =
**0.900000** ✔; deaths 0.612857 + 0.109572 + 0.027428 + 0.011000 + 0.023429 = **0.784286** ✔.

**Scenario family for the quantiles.** Each scenario is indexed by its own `unreported_this_week` value
u, drawn logit-normally (cases μ = logit(0.900000) = ln 9 = 2.197225, **σ = 0.34** → lo90 **0.837**,
hi90 **0.940**; deaths μ = logit(0.784286) = ln(3.635783) = 1.290825, **σ = 0.36** → lo90 **0.668**,
hi90 **0.868**). Both σ are **widened** from last run's 0.31 / 0.33 because two of seven cohort days are
now unobserved instead of one, and because the holiday calendar makes the catch-up timing itself more
uncertain.
Within each scenario the backlog drains at rates tied to u — **a bigger backlog also drains
proportionally more slowly** — via ρ_k(u) = ρ_k(median) × (u/u_med)^λ_k with λ = 1.25, 0.60, 0.35, 0.20,
giving closed forms still_+1 = 0.219714 r^2.25, still_+2 = 0.071714 r^2.85, still_+3 = 0.037000 r^3.20,
still_+4 = 0.023429 r^3.40 (cases; r = u/0.900000), and 0.171429 r^2.25, 0.061857 r^2.85,
0.034429 r^3.20, 0.023429 r^3.40 (deaths; r = u/0.784286). late_+k = still_+(k−1) − still_+k with
still_+0 = u, so **the two identities hold exactly on every scenario**. Both still_+k and late_+k are
strictly increasing in u over the realised range (cases d(late_+1)/dr = 0.900 − 0.494357 r^{1.25} > 0
for r < 1.606, and our r ∈ [0.930, 1.045]; d(late_+2)/dr ∝ 0.494357 r^{1.25} − 0.204385 r^{1.85} > 0),
so the quantile levels line up and the ladders can be read off scenario by scenario.
*Worked (cases hi90):* u = 0.940283, r = 1.044759, ln r = 0.043785; still_+1 = 0.219714 ×
e^{2.25 × 0.043785} = 0.219714 × 1.103534 = **0.242**; late_+1 = 0.940283 − 0.242463 = **0.698**;
still_+2 = 0.071714 × e^{2.85 × 0.043785} = 0.071714 × 1.132905 = **0.081**; late_+2 = 0.242463 −
0.081243 = **0.161**; still_+3 = **0.043**, late_+3 = **0.039**; still_+4 = **0.027**, late_+4 =
**0.015**.
*Worked (deaths lo90):* u = 0.667883, r = 0.851573, ln r = −0.160670; still_+1 = 0.171429 ×
e^{−0.361508} = 0.171429 × 0.696628 = **0.119**; late_+1 = 0.667883 − 0.119422 = **0.548**; and so on.

**Checks:** still_unreported non-increasing in k at every quantile level (cases hi90 0.242 ≥ 0.081 ≥
0.043 ≥ 0.027; cases lo90 0.187 ≥ 0.058 ≥ 0.029 ≥ 0.018; deaths hi90 0.215 ≥ 0.083 ≥ 0.048 ≥ 0.033;
deaths lo90 0.119 ≥ 0.039 ≥ 0.021 ≥ 0.014) ✔; still_unreported ≤ unreported_this_week at every level ✔;
all fractions in [0,1] ✔. Because quantiles of a sum are not the sum of quantiles, the identities hold
only approximately off the median, as specified.

---

## 8. Cross-deliverable coherence

**Numbers ↔ turning points.** The regime probabilities are the predictive mass of the **same** §3.3
ladder in the §4.2 bins, interpolated along all 19 points, with the lower tails taken from the same
log-normal when the boundary falls below lo90 (cases +3 and +4 only). Nothing is classified from the
median alone. The §4.2 "now" (421/238) *is* the §3.2 base, so the bins and the medians share one origin.
The +1 ladder is put on a weekly basis by subtracting the fixed Sat+Sun estimate (122 / 62), with the
direction and size of the approximation documented (<4% overstatement of that week's σ). Both median
paths land in `continued_trend` at every horizon — consistent with §3.1's case Rt ≈ 0.97 and death
Rt ≈ 1.00 read against the 18-week −2.32%/wk medium-run slope — which is why `any_substantial_change`
settles at 0.45–0.68 for cases and 0.52–0.78 for deaths. The deaths figures are uniformly higher than
the cases figures at matched k because the death ladder is wider (σ 0.145–0.330 vs 0.115–0.280), not
because the death trend is judged less stable; that is the §3.3 sd ratio (0.126/0.048) propagating
straight into §4. **The tightening of σ in §3.3 feeds directly into §4**: with narrower ladders,
`continued_trend` picks up mass at the later horizons (cases +4 CT 0.49 → 0.55 versus last run) and the
`peak_decline` tails at +3/+4 thin (cases 0.07/0.03 → 0.03/0.02). That is the intended consequence of
one coherent recalibration, not two independent judgements.

**Numbers ↔ underreporting.** §3 forecasts **reported** counts, so §6's ascertainment level enters them
only through *changes* over the window. **I assume stable ascertainment across 12-19 → 2027-01-17**: no
testing-capacity event is recorded in the repo, and the small §6 adjustment (cases −0.003, deaths 0)
describes the *level already realised* up to the anchor, not a trend assumed to continue. The one
in-window exception is the holiday calendar factor in §3.2, which is explicitly a *reporting-timing*
effect, not an ascertainment effect — it moves reports between weeks and leaves ~2.6% outside the
window, and it is applied to both metrics through the case path so that it cannot distort the CFR. The
reported death-to-case relationship is kept consistent with the *different* ascertainment of the two
metrics: the forecast marginal CFR (0.553–0.559) is a **reported** ratio and is deliberately held near
the observed reported values, not pushed toward the §6-implied true CFR of 0.343; the gap between them
is exactly the r_C/r_D = 0.684 ratio from §6 (0.5013 × 0.684 = 0.343), so the two files are two
consistent views of one process rather than two different CFR assumptions. The §6 case cut and the §7
slower delay curve are the **same observation** — the lengthening suspect queue — split between the two
files according to whether the reports eventually arrive, with the great majority assigned to §7 on the
strength of the 12-19 queue drain.

**Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
arrive (56.2% of true cases, 36.0% of true deaths), §7 the delay among those that do. Implied share of
the cohort's **true** cases reported by +k = reporting_rate × (1 − still_unreported_+k):
cases 0.438 × 0.780 = **0.342** at +1, then 0.407, 0.422, 0.438 × 0.977 = **0.428** at +4;
deaths 0.640 × 0.829 = **0.531** at +1, then 0.600, 0.618, 0.640 × 0.977 = **0.625** at +4. Each
converges from below to its §6 all-time reporting rate (0.438 / 0.640) without exceeding it, which is
exactly what it should do. Sense check on magnitude: by +4 roughly 43% of the cohort's true cases and
63% of its true deaths are confirmed, with ~2.3% of the eventually-confirmed reports still to arrive
after four weeks — plausible for a surveillance system that publishes daily (with one partial day in
the last 46) and whose suspect queue, though lengthening, is being drained.

**Late reporting ↔ numbers.** Late reports arriving inside 12-19 → 2027-01-17 are **part of** the
reported counts in §3. The assumed backlog arrival is consistent between the two: §7 puts 76% of the
current cohort's missing case reports (0.680/0.900) and 78% of its missing death reports (0.613/0.784)
into the week to 12-27, which is one reason §3.2's +1 weekly case value (402) is held only 4.5% below
the base despite a −2.0%/wk trend plus a −2.5% holiday factor — the arriving backfill partly offsets the
drag. Conversely, the recent *dip* in the weekly case count (438 → 410) is read in light of §7: with a
~5–6-day median case delay and two unobserved cohort days, the reported series understates a turn by
roughly a week, and the lengthening suspect queue says some of the fall is pipeline rather than
incidence — which is precisely why §3.2 lifts the base from 410 to 421 rather than projecting from 410,
and why the adopted trend (−2.0%) is a third of the raw two-week read (−7.25%). Symmetrically, §3.2's
holiday factor and §7's delay schedule are kept non-overlapping: §7 describes the *normal* (slightly
slowed) delay of the 12-14→12-20 cohort, while the holiday factor describes an *additional* calendar
disturbance to the 12-21→01-03 reporting weeks; no cohort is double-counted, and the ~2.6% of reports
pushed past 01-17 by the holiday factor shows up in §3 as a lower +4 cumulative, not in §7 as a larger
`still_unreported_+4`.

**Spillover ↔ the rest.** §5 uses the same anchor (2026-12-18), the same horizon dates and the same
hotspot read. The DRC trajectory enters each neighbour's probability through the exposure-intensity
factor ×0.9442, which is computed directly from §3.2's Σ new (1714) less the pre-cutoff slice (189),
and through the decision **not** to apply an eastern-corridor epidemic tilt — the spillover-side
expression of §4's `continued_trend` median for cases and of §3.1's finding that the death spike has
stayed unwound. Because the DRC curve is now falling faster than last week, the exposure factor is the
largest single contributor to the first outright decline in neighbour probabilities in this series. The
festive-movement tilt is the one spillover input with no counterpart in §3 (§3's holiday factor is about
*reporting*, this one about *movement*); it is flagged as such and applied uniformly to all nine
neighbours and both events, so it cannot silently re-rank them.

### Self-check

| deliverable | rows | checks |
|---|---|---|
| numbers | **16** | interval ordering at all 19 levels ✔; cumulative ≥ 13566 / 6800 and non-decreasing across horizons at every quantile ✔; `+1` cumulative = anchor + `+1` new at every quantile ✔; non-negative integers ✔ |
| turning_points | **40** | CT + ASC = 1 and ASC = PD + PL + RA at all 8 metric×horizon cells ✔; regimes on new cases / new deaths, each from its own series ✔; probabilities from the Numbers ladder (weekly-rebased at +1) ✔; non-monotone across k (cases RA 0.30/0.21/0.28/0.22), as permitted ✔ |
| spread | **80** | non-decreasing across +1…+4 ✔; local ≤ imported in all 40 pairs ✔; max_i p_i ≤ ANY ≤ min(1, Σp) at all 8 ANY cells ✔; 3 dp ✔ |
| underreporting | **6** | reporting_rate ∈ (0,1] ✔; underreporting_rate = 1 − rr with bounds swapped ✔; factor = 1/rr with bounds swapped ✔; ascending ✔; rates 3 dp, factor 2 dp ✔ |
| future_underreporting | **18** | identities exact on every scenario ✔; still_unreported non-increasing in k and ≤ unreported_this_week at every quantile ✔; fractions ∈ [0,1], 3 dp ✔ |

Headers match the specified column lists exactly. `forecast_date` = 2026-12-22, `anchor_date` =
2026-12-18, `days_from_anchor` ∈ {9, 16, 23, 30} and `horizon_date` ∈ {2026-12-27, 2027-01-03,
2027-01-10, 2027-01-17} are **identical in every CSV that carries them**; `current_week_ending` =
2026-12-20 and `horizon_week_ending` matches `horizon_date` at the same +k. Every current-outbreak
figure traces to `data/processed/DRC_numerical_data_daily.csv` or the two Uganda files listed in §1;
every CSV value traces to a worked calculation above. The only non-published quantities used anywhere —
the Sat 2026-12-19 and Sun 2026-12-20 increments — are estimated jointly in §3.1 from three stated
estimators and are flagged at every point of use.
