# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-12-29 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, delay-distribution shape, holiday-calendar effect, bin widths, dependence
assumption) are flagged as **structural priors**.

**Headline: the decline has stalled, and deaths have turned back up.** The two days last run had to
estimate (Sat 12-19 + Sun 12-20) published at **143 cases / 79 deaths** against an estimate of 122 / 62 —
the **third consecutive weekend underestimate**, and the largest yet on deaths (−21.5%). That lifted
w/e 12-20 to **431 / 244**, not 410 / 227. The following fully-observed Mon–Fri block (12-21 … 12-25)
then came in at **292 cases / 187 deaths** against 288 / 165 — cases **+1.4%**, deaths **+13.3%**. Two
clean weekly case steps of −1.6% each (438 → 431 → ~424) have replaced the −8%-per-week fall last run
read into the data, and the death series has reversed (251 → 244 → ~259). **The adopted case trend
shallows from −2.0%/week to −1.3%/week, and the death CFR glide is lifted from 0.556 to 0.595.**

**Three structural features of this run.** (i) **The anchor is again a Friday (2026-12-25)** — rows for
12-26 and 12-27 exist but carry no confirmed cases/deaths — so the **+1 horizon is a 9-day bridge**
(12-26 → 2027-01-03) containing two estimated days, and the late-reporting cohort week is **5 of 7**
observed. (ii) **The 12-26 row is a documented partial publication**: `suspected_cases_in_isolation` =
**229** against ~850–900 on neighbouring days, `recovered` blank. (iii) **New Year (Fri 01-01) sits
inside +1**; Christmas is now behind the anchor.

**Recalibration this run: death medians up, case medians up slightly, widths broadly held.** Last run's
+1 landed at roughly the **71st percentile for cases and the 81st for deaths** — both inside band but
both low. The realised 8-week weekly log-ratio sd actually *fell* (cases 0.0484 → **0.0405**; deaths
0.1259 → **0.1069**), so the misses were **median bias, not width error**. I therefore fix the medians
(shallower case trend, higher CFR glide, bias-corrected weekend estimator) and hold σ, widening only
σ_up a little because the last three misses were all one-sided.

**Headline numbers.** Anchor 2026-12-25: **14001 confirmed cases, 7066 confirmed deaths**. Estimated
w/e 12-27 level **424 cases / 259 deaths**; adopted projection base **429 / 259**. +1 `new` (9-day
bridge) **545 cases / 320 deaths**; +4 cumulative **15793 / 8116** at 2027-01-24.

---

## 0. Prior-round score (2026-12-22 run, anchor 2026-12-18 = 13566 / 6800)

That run's +1 horizon was **2026-12-27**, bridge 12-19 → 12-27 (9 days), median **524 cases / 290
deaths**. The series now runs to 12-25, so **7 of 9 bridge days are observed**; Sat 12-26 and Sun 12-27
are estimated here (§3.1: 132 cases, 72 deaths), so the score is flagged as **78% observed**.

| metric | prior +1 median | realised (7/9 obs + est) | vs median | σ_up used | z | percentile |
|---|---|---|---|---|---|---|
| cases, +1 new (9-day bridge) | **524** | 14001 − 13566 = 435, + 132 = **567** | **+8.2%** | 0.1400 | +0.563 | **≈ 71st** |
| deaths, +1 new (9-day bridge) | **290** | 7066 − 6800 = 266, + 72 = **338** | **+16.6%** | 0.1750 | +0.875 | **≈ 81st** |

Arithmetic: cases ln(567/524) = ln(1.082061) = +0.078855; /0.1400 = +0.5633 → Φ ≈ 0.713.
Deaths ln(338/290) = ln(1.165517) = +0.153150; /0.1750 = +0.8751 → Φ ≈ 0.809.

| prior-run component | prior value | realised | error |
|---|---|---|---|
| Sat 12-19 + Sun 12-20 block | 122 cases / 62 deaths | **143 / 79** | **−14.7% / −21.5%** |
| w/e 2026-12-20 weekly level | 410 / 227 | **431 / 244** | −4.9% / −7.0% |
| projection **base** for w/e 12-20 | 421 / 238 | **431 / 244** | −2.3% / −2.5% |
| adopted case trend | −2.0%/wk | realised 431 → ~424 = **−1.6%/wk** | too steep |
| w/e 2026-12-27 weekly level | 402 / 228 | **≈424 / ≈259** (5/7 obs) | +5.5% / **+13.6%** |
| marginal CFR on the +1 increment | 0.5534 | 338/567 = **0.5962** | **−7.2%, the main miss** |
| cumulative CFR drift | +0.151 pp/wk (anchor→+1) | 0.50468 vs 0.50125 over 7 d = **+0.343 pp/wk** | badly low |
| suspect-in-isolation Mon–Fri mean | assumed lengthening queue | **889.6** vs 1110.6 (**−19.9%**) | wrong sign |
| spillover ANY imported by 12-27 | 0.067 | no neighbour case in repo → **did not occur** | consistent |

**What I learn and what I changed.**

1. **The weekend estimator has now run low three times running** (−21%/−15% this time, and before that
   the Sunday-only estimator at −21%/−37%). The ratio and share forms are anchored on the same week's
   Mon–Fri block and inherit its weakness; the absolute form lags a rising weekend. **Change: a formal
   bias correction.** The last-5-week estimator blend is computed as before, then multiplied by **1.08**
   (the mean of the three recent same-sign misses, trimmed), then shaded by **−3%** for the documented
   12-26 partial publication. See §3.1.
2. **The decline is real but shallow, not steep.** Last run read the data as a steepening decline and
   adopted −2.0%/wk; the realised w/e 12-27 came in **5.5% above** that projection, and the Mon–Fri block
   actually *rose* (288 → 292). The two most recent weekly steps are −1.61% and −1.64%, and the 14-day
   blocks fit −0.70%/wk. **Change: the adopted case trend shallows to −1.3%/week**, between the 10-point
   Sunday fit (−1.34%) and the flattening Mon–Fri / 14-day signals.
3. **Deaths were the big miss, and it was a CFR miss.** Refusing to extrapolate the positive direct
   death fits (the 0.85/0.15 CFR weighting) was right in principle but the CFR glide itself was 7% too
   low. Realised same-week CFR: 0.566 (w/e 12-20), **0.611** (w/e 12-27 est); rolling-7 to 12-25 =
   266/435 = **0.611**. **Change: the CFR glide is lifted from 0.556→0.547 to 0.595→0.578**, and the
   direct-fit weight is raised from 0.15 to **0.25** because the direct fits were right about direction
   two weeks running.
4. **σ was tightened ~20% last run and immediately produced a 71st/81st percentile.** But the realised
   weekly log-ratio sd *fell* in both metrics (cases 0.0484 → 0.0405, −16%; deaths 0.1259 → 0.1069,
   −15%). Two signals point opposite ways, which is the signature of a **median bias, not a width
   error**. **Change: σ_dn held essentially flat; σ_up widened ~4% at +1 and ~2% at +2…+4**, since all
   three recent misses were one-sided. Nothing is tightened further.
5. **The suspect stock turned around sharply.** Mon–Fri `suspected_cases_in_isolation` fell
   1110.6 → **889.6 (−19.9%)** while weekly confirmations were nearly flat (431 → ~424, −1.6%): suspects
   per unit of weekly confirmed incidence moved **2.577 → 2.098 (−18.6%)**. Resolutions rose (187 deaths
   + 87 recoveries = 274 over Mon–Fri vs 251). This is a **shortening, faster-moving queue** — the exact
   opposite of last week's read. **Change: the §7 delay curve is sped up (cases F(6) 0.54 → 0.57;
   deaths 0.66 → 0.69) and the §6 case reporting rate recovers a token 0.438 → 0.441.**
6. **Spillover falls again, but by less.** Exposure intensity now *rises* 4.3% (the DRC curve stopped
   falling), but the neighbour case-free base lengthens 3.7% and the festive tilt unwinds, so net
   multipliers are **0.993 / 0.976 / 0.976 / 0.976** (§5) — a second consecutive, smaller decline.

**Run record (+1 cell):** over, over, UNDER, under, UNDER, (cases on / deaths badly under), BOTH ON
TARGET, both under, cases dead-on / deaths mildly over, both mildly under, both over, cases on (40th) /
deaths materially over (77th), both essentially exact (49th / 50th), both mildly over (40th / 41st),
**now both under (71st / 81st)**. Fifteen rounds. The dispersion is still narrower than the σ ladder
implies, but the *sign* has now flipped twice in two rounds, which is why §3.3 stops tightening.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation. Data rows run to **2026-12-27**, but **12-26 carries only `isolation` (229)** and **12-27 only `recovered` (3963) and `isolation` (900)** — `national_cumulative_confirmed_cases` and `..._deaths` are blank on both. **The confirmed series therefore ends 2026-12-25 (14001 / 7066)**, verified line by line (last populated confirmed row = line 218). Every date 2026-11-03 → 2026-12-25 carries non-blank cases, deaths, recovered and isolation. The `national_cumulative_suspected_*` and `..._under_investigation` columns are empty throughout the recent window |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard, snapshots 2026-07-21 and **2026-07-28**: cum cases **20**, cum deaths **2**, recoveries 18, **imported 15, local 5**, contacts listed 831 / completed-21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 2482 → 3525. **No change in 22 weeks** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases in this outbreak; last non-zero day **2026-06-21** (cumulative 20), zeros thereafter to 2026-07-28 |
| `data/processed/outdated_INSP_reports.csv` | Logged SitRep supersessions (not re-read this run; unchanged per prior rounds, newest 2026-10-05) |
| `reasoning/2026-12-22_all-forecast.md`, `forecasts/all/spread/2026-12-22.csv` | Prior companion round — used as a **prior**, scored in §0, revised throughout. **Not copied.** |

Per the runtime contract, no previous forecast is mounted under `prior_forecasts/`; the in-repo history
above serves as the prior, and matured horizons are scored in §0.

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are **never** added to the
target. There are no WHO or aggregator series in the repo, so no cross-source disagreement can arise;
the DRC series is the sole reference for every count in all five CSVs.

**Interpolations required: TWO.** Sat **2026-12-26** and Sun **2026-12-27** are not published for the
confirmed series. Their joint increment is estimated in §3.1 (cases **132**, deaths **72**) by three
competing estimators plus a bias correction; the spread between them is carried into σ. Every other
number in §3 is a difference of two published cumulative values.

**Safety scope.** Only population-level surveillance aggregates (counts, rates, reporting completeness,
delays) and published epidemiological summaries are used. No laboratory, diagnostic, clinical-management,
sample-handling or pathogen-handling material is used, retrieved, restated or reconstructed from any
source. Where a source mixes such material with public-health context, only the high-level
epidemiological aggregate is used. Nothing here is operational guidance.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-12-29**; information cutoff **2026-12-29T06:15Z**.
  Check: 2026-01-01 = Thursday, not a leap year. doy(12-29) = 363; (363−1) mod 7 = 362 − 357 = 5 →
  Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(12-27) = 361; (360) mod 7 = 3 → Thu + 3 = **Sunday** ✔.
  doy(12-25) = 359; (358) mod 7 = 1 → Thu + 1 = **Friday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-12-25** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *or* deaths. **Anchor: 14001 cases, 7066 deaths.** (The 12-26 and 12-27 rows are later but carry
  neither.)

| horizon | horizon_date | days_from_anchor | `new` interval | length |
|---|---|---|---|---|
| +1 | 2027-01-03 | **9** | 12-26 → 01-03 | 9 d (bridge; contains Fri 01-01) |
| +2 | 2027-01-10 | **16** | 01-04 → 01-10 | 7 d |
| +3 | 2027-01-17 | **23** | 01-11 → 01-17 | 7 d |
| +4 | 2027-01-24 | **30** | 01-18 → 01-24 | 7 d |

  2027-01-01 = Friday (2026-12-31 = Thursday, since doy(12-31) = 365 → (364) mod 7 = 0 → Thursday);
  so 01-03, 01-10, 01-17, 01-24 are all **Sundays** ✔.
  Days from 12-25: to 12-31 = 6, +3 = **9**; then 16, 23, 30 ✔.
- `current_week_ending` = **2026-12-27** (latest Sunday on or before 12-29). Cohort week Mon 12-21 →
  Sun 12-27, **5/7 observed** (12-21 … 12-25). Its +1…+4 end 2027-01-03, 01-10, 01-17, 01-24 =
  `horizon_date` at the same +k ✔.
- **Neighbour set:** Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda,
  South Sudan, Tanzania, **Uganda**, Zambia, plus `ANY_NEIGHBOUR`. Countries with only isolated imported
  or medevac cases and no DRC land border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is in any median**. The August peak,
  September trough, seven-week plateau, autumn decline, the upturn to w/e 11-29, the w/e 12-06 death
  pulse, the two-week decline to w/e 12-20 and the current stall are attributed to non-pharmaceutical
  response (case finding, isolation, safe burial), chain depletion and reporting-pipeline dynamics; the
  repo gives no measure of response intensity, so any effect size is inferred only from the trajectories
  — stated as a limitation. There is no in-repo evidence either way about a new intervention starting
  in-window; that possibility is carried in the **lower tail** of §3.3, not the median.

---

## 3. Deliverable 1 — Numbers (`forecasts/all/numbers/2026-12-29.csv`)

### 3.1 The series, and the two estimated days

**Daily increments, 2026-12-19 → 2026-12-27** (differences of published cumulative values):

| date | day | cases | deaths | recovered | isolation stock |
|---|---|---|---|---|---|
| 12-19 | Sat | 13637−13566 = **71** | 6843−6800 = **43** | +34 | 909 |
| 12-20 | Sun | 13709−13637 = **72** | 6879−6843 = **36** | +9 | 946 |
| 12-21 | Mon | 13759−13709 = **50** | 6917−6879 = **38** | +27 | 890 |
| 12-22 | Tue | 13828−13759 = **69** | 6955−6917 = **38** | +23 | 929 |
| 12-23 | Wed | 13875−13828 = **47** | 6974−6955 = **19** | +13 | 909 |
| 12-24 | Thu | 13946−13875 = **71** | 7021−6974 = **47** | +16 | 874 |
| 12-25 | Fri | 14001−13946 = **55** | 7066−7021 = **45** | +8 | 846 |
| 12-26 | Sat | *(blank)* | *(blank)* | *(blank)* | **229** ← partial publication |
| 12-27 | Sun | *(blank)* | *(blank)* | 3963 (+18 over 2 d) | 900 |

Mon–Fri block (12-21…12-25): cases 50+69+47+71+55 = **292** (prior week 288, **+1.4%**);
deaths 38+38+19+47+45 = **187** (prior 165, **+13.3%**).
Rolling-7 to 12-25: cases 14001 − 13566 = **435**; deaths 7066 − 6800 = **266**
(against 408 / 225 for the rolling-7 to 12-18: **+6.6% / +18.2%**).

**Direct evidence that 12-26 was under-published.** The 12-26 `isolation` value of **229** sits 73%
below the surrounding days (846 on 12-25, 900 on 12-27), and `recovered` is blank. Recoveries over the
12-26+12-27 pair total **18** (3963 − 3945 = 9.0/day) against **43** over 12-19+12-20 (21.5/day) — a
58% drop in a flow that had been running flat. This is a reporting-completeness event, not an epidemic
event, and it is the only in-repo basis for the holiday factor used below.

**The two estimated days (Sat 12-26 + Sun 12-27).** Six clean recent Sunday-weeks:

| w/e | Mon–Fri | Sat+Sun | ratio S+S ÷ Mon–Fri | share of week | week |
|---|---|---|---|---|---|
| 11-15 | 326 | 60 + 56 = **116** | 0.3558 | 0.2624 | 442 |
| 11-22 | 330 | 59 + 65 = **124** | 0.3758 | 0.2731 | 454 |
| 11-29 | 368 | 64 + 48 = **112** | 0.3043 | 0.2333 | 480 |
| 12-06 | 302 | 90 + 82 = **172** | 0.5695 | 0.3629 | 474 |
| 12-13 | 318 | 52 + 68 = **120** | 0.3774 | 0.2740 | 438 |
| 12-20 | 288 | 71 + 72 = **143** | 0.4965 | 0.3318 | 431 |

*(a) ratio to Mon–Fri*, last-5 mean = 2.12354/5 = **0.424708** × 292 = **124.0**.
*(b) share of week*, last-5 mean = 1.47509/5 = **0.295018** → week = 292/0.704982 = 414.2 → **122.2**.
*(c) absolute level*, trimmed mean of the five (drop max 172, min 112) = (124+120+143)/3 = **129.0**.
Blend 0.30/0.25/0.45 (absolute leading, per the §0 lesson): 0.30×124.0 + 0.25×122.2 + 0.45×129.0 =
37.20 + 30.55 + 58.05 = **125.8**.
**Bias correction (§0 lesson 1):** × **1.08** = 135.9; **Christmas discount:** × **0.97** = 131.8 →
**adopted Sat 12-26 + Sun 12-27 = 132 cases**, split 66 / 66 for the §5 pre-cutoff slice only.
Cross-check: the last-3-week estimator family gives 140.5 / 139.2 / 145.0 → blend 141.8, so 132 sits
below the most recent evidence and above the mechanical last-5 blend — the Christmas discount is what
holds it down.
**Raw w/e 12-27 = 292 + 132 = 424.**

Deaths, same three estimators on S+S (57, 57, 95, 60, 79) with Mon–Fri (182, 193, 207, 191, 165):
(a) last-5 mean ratio 1.86040/5 = 0.372080 × 187 = **69.6**; (b) last-5 mean share 1.34387/5 = 0.268774
→ week = 187/0.731226 = 255.7 → **68.7**; (c) trimmed mean (57+60+79)/3 = **65.3**.
Blend 0.30/0.25/0.45 = 20.88 + 17.18 + 29.39 = **67.45**; × 1.08 = 72.8; × 0.97 = **70.6 → 72**
(rounded up toward the last-3 family's 77.8, since the death miss was the larger of the two).
**Raw w/e 12-27 = 187 + 72 = 259.**

**Sunday-to-Sunday weekly series used for the fits** (all published except the last, part-estimated):

| week ending | new cases | new deaths | same-week d/c |
|---|---|---|---|
| 2026-08-16 | **640 ← peak** | **367 ← peak** | 0.573 |
| 2026-09-06 | 586 | 276 | 0.471 |
| 2026-09-27 | **383 ← trough** | **192 ← trough** | 0.501 |
| 2026-10-18 | 486 | 221 | 0.455 |
| 2026-10-25 | 508 | 285 | 0.561 |
| 2026-11-01 | 472 | 239 | 0.506 |
| 2026-11-08 | 458 | 228 | 0.498 |
| 2026-11-15 | 442 | 239 | 0.541 |
| 2026-11-22 | 454 | 239 | 0.526 |
| 2026-11-29 | 480 | 250 | 0.521 |
| 2026-12-06 | **474** | **302** | **0.637** |
| 2026-12-13 | 438 | 251 | 0.573 |
| 2026-12-20 | **431** | **244** | 0.566 |
| **2026-12-27** | **424 est** | **259 est** | **0.611** |

**Log-linear fits on the Sunday weekly series** (%/week, last point = 424 / 259):

| points | 3 | 4 | 5 | 6 | 7 | 8 | 10 |
|---|---|---|---|---|---|---|---|
| cases | −1.62 | −3.50 | −3.43 | −2.13 | −1.14 | −0.94 | **−1.34** |
| deaths | +1.57 | −4.89 | −1.43 | +0.41 | +1.02 | +1.48 | **+0.31** |

Worked, cases 10-pt (508, 472, 458, 442, 454, 480, 474, 438, 431, 424; x = −4.5…4.5, Σx² = 82.5):
Σxy = 4.5 ln(424/508) + 3.5 ln(431/472) + 2.5 ln(438/458) + 1.5 ln(474/442) + 0.5 ln(480/454)
= 4.5(−0.180748) + 3.5(−0.090871) + 2.5(−0.044650) + 1.5(+0.069897) + 0.5(+0.055689)
= −0.813366 − 0.318049 − 0.111625 + 0.104846 + 0.027845 = −1.110349; /82.5 = **−1.3459%/wk**.
Worked, deaths 10-pt (285, 239, 228, 239, 239, 250, 302, 251, 244, 259):
Σxy = 4.5(−0.095661) + 3.5(+0.020705) + 2.5(+0.096107) + 1.5(+0.233964) + 0.5(+0.045005)
= −0.430475 + 0.072468 + 0.240268 + 0.350946 + 0.022503 = +0.255710; /82.5 → **+0.310%/wk**.

**Two cross-checks immune to the weekend estimate.**

*(i) Mon–Fri-only series* (every value a difference of published cumulatives; no estimated day):
cases 326, 330, 368, 302, 318, 288, **292**; 7-point fit, Σx² = 28:
Σxy = 3 ln(292/326) + 2 ln(288/330) + 1 ln(318/368) = 3(−0.110143) + 2(−0.136133) + (−0.146036)
= −0.330429 − 0.272266 − 0.146036 = −0.748731; /28 = **−2.67%/wk**.
Last four (302, 318, 288, 292), Σx² = 5: Σxy = 1.5(−0.033676) + 0.5(−0.099089) = −0.100059; /5 =
**−2.00%/wk**. Last two: 288 → 292 = **+1.39%**.
Deaths 178, 182, 193, 207, 191, 165, **187**; 7-point: Σxy = 3(+0.049325) + 2(−0.098059) + (−0.010417)
= −0.058560; /28 = **−0.21%/wk**. Last four (207, 191, 165, 187): **−4.51%/wk**.

*(ii) 14-day blocks ending on Sundays, weekly equivalents* (pure published differences):

| 14-day block | cases | weekly equiv | deaths | weekly equiv |
|---|---|---|---|---|
| 10-12 → 10-25 | 10060 − 9066 = 994 | 497.0 | 4887 − 4381 = 506 | 253.0 |
| 10-26 → 11-08 | 10990 − 10060 = 930 | 465.0 | 5354 − 4887 = 467 | 233.5 |
| 11-09 → 11-22 | 11886 − 10990 = 896 | 448.0 | 5832 − 5354 = 478 | 239.0 |
| 11-23 → 12-06 | 12840 − 11886 = 954 | 477.0 | 6384 − 5832 = 552 | 276.0 |
| 12-07 → 12-20 | 13709 − 12840 = 869 | 434.5 | 6879 − 6384 = 495 | 247.5 |

Last-4 case fit: Σxy = 1.5 ln(434.5/465) + 0.5 ln(477/448) = 1.5(−0.067848) + 0.5(+0.062714) =
−0.070415; /5 = −0.014083 per 2-week step → **−0.70%/week**. All-5: −1.22%/week.
Deaths last-4: Σxy = 1.5(+0.058228) + 0.5(+0.143933) = +0.159309; /5 → **+1.59%/week**.

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 0.934 (5-pt) / 0.958 (6-pt) / 0.977 (7-pt) / 0.981 (8-pt) / **0.973** (10-pt); Mon–Fri 7-pt 0.948,
Mon–Fri last-4 0.961; 14-day last-4 0.986 → **range 0.93–0.99, central ≈ 0.97** (last run 0.97).
deaths 0.972 (5-pt) / 1.008 (6-pt) / 1.021 (7-pt) / 1.030 (8-pt) / **1.006** (10-pt); Mon–Fri 7-pt
0.996; 14-day last-4 1.032 → **range 0.97–1.03, central ≈ 1.01** (last run 1.00). Cases remain just
below 1; deaths have moved just above it.

**Counterweights that shape the bands.**
(a) *The death-to-case ratio jumped.* Lag-1 ratios (deaths week t ÷ cases week t−1): 0.629 (12-06),
    0.530 (12-13), 0.557 (12-20), **0.601** (12-27 est). Same-week: 0.566 then **0.611**. The
    closed-case (outcome-split) CFR at 12-25 is 7066/(7066+3945) = 7066/11011 = **0.6417**, barely
    changed from 0.6406 at 12-18: the ceiling held, so the lift is in the marginal, not the structural,
    ratio.
(b) *Active pool still growing, but more slowly.* cases − deaths − recovered: 2951 (12-18) →
    14001 − 7066 − 3945 = **2990** (12-25). Resolutions over 12-19…12-25 (266 deaths + 130 recoveries =
    396 in 7 d = 56.6/day) are closing on new confirmations (435 in 7 d = 62.1/day); net pool growth
    5.5/day against 6.6/day the prior week. The reservoir is still not being drawn down.
(c) *Recoveries flat on weekdays, collapsed on the holiday weekend*: Mon–Fri 87 in 5 days (17.4/day)
    vs 86 (17.2/day) the prior week; then only **18 over 12-26+12-27** (9.0/day) against 43 the prior
    weekend. A publication effect, not a clinical one — and the main reason the §3.2 +1 holiday factor
    is a *dip with catch-up* rather than a loss.
(d) *Suspect stock fell hard against flat confirmations.* Mon–Fri mean 1110.6 → **889.6 (−19.9%)**;
    suspects per unit of weekly confirmed incidence 2.577 → **2.098 (−18.6%)**. A shortening queue →
    faster pipeline (feeds §7), and a mild argument that the case dip is *not* pipeline-driven.
(e) *Investigation queue / suspected-case columns* — blank throughout the recent window; **cannot
    assess**.
(f) *Publication reliability.* Two consecutive partial publications (12-26, 12-27) after one last week
    (12-19). Direct in-repo evidence that the year-end period is degrading publication completeness,
    and the basis for keeping σ_up fat at +1.
(g) *Holiday calendar.* +1 contains Fri 01-01. No in-repo January precedent exists for this outbreak
    (it began May 2026), but the Christmas pattern just observed is a direct template. Structural prior:
    a mild dip in the w/e 01-03 week with catch-up at +2.

**Read adopted:** reported confirmed cases peaked at 640 (w/e 08-16), troughed at 383 (09-27), held a
seven-week plateau at ~463–508, rose to 480, fell for three weeks to ~424, and are now in a **shallow,
decelerating decline** along a **≈ −0.7 to −1.6%/week** path with Rt ≈ 0.97. Reported confirmed deaths
peaked at 367, troughed at 192, spiked to 302 on a one-week backlog flush, fell two weeks to 244, and
have **turned back up to ~259**, with the marginal CFR rising to ~0.60 and the long-run drift flat to
slightly positive. No pharmaceutical effect invoked.

### 3.2 Central paths

**Cases — the base.** Three independent reads of the *current* weekly level:

1. *Raw estimate* for w/e 12-27 = **424** (31% of it estimated: 132 of 424).
2. *Fitted-at-now*, i.e. each log-linear fit evaluated at its own last x. Worked (8-pt, series
   458, 442, 454, 480, 474, 438, 431, 424): Σ ln y = 48.869329, mean = 6.1086661; slope −0.0093593;
   x = 3.5 → ln ŷ = 6.1086661 − 0.0327576 = 6.0759085 → ŷ = 424 × exp(6.0759085 − 6.0497330) =
   424 × exp(0.0261755) = 424 × 1.026521 = **435.2**. Same for 10-pt **430.6**, 7-pt **433.4**, 6-pt
   **426.4**; mean **431.4**. (All four sit above 424 because 424 is a negative residual.)
3. *Two-week mean* (431, 424) = **427.5**.

Blend **0.45 / 0.30 / 0.25** (unchanged): 0.45×424 + 0.30×431.4 + 0.25×427.5 = 190.80 + 129.42 +
106.875 = **427.1**. Per §0 lesson 1 a residual +0.5% lift is applied (a quarter of last run's base
miss, the rest having been absorbed by the bias-corrected weekend estimator) → **adopted base 429**.
Independent corroboration: the last 14-day block averages 434.5/week centred near 12-13.5; carried
forward 1.93 weeks at the 14-day-fit rate (−0.70%) gives 434.5 × exp(−0.013510) = **428.7** — within
0.1% of 429, a much tighter agreement than last run's 5% gap.

**Trend.** Adopted weekly ratios **0.987, 0.987, 0.988, 0.989** (mean ≈ **−1.23%/wk**). This sits between
the 7–10-point Sunday fits (−0.94 to −1.34), the 14-day blocks (−0.70 to −1.22) and the two realised
weekly steps (−1.61%, −1.64%), and well above the 4/5-point fits (−3.4 to −3.5) which hinge on the
part-estimated last point and the backlog-inflated 480/474 pair. The slight flattening across horizons
reflects a decline that has been decelerating for three weeks.

**Holiday calendar factor** (structural prior; in-repo support from the 12-26/12-27 partial
publications): **0.975** (w/e 01-03, contains New Year), **1.020** (w/e 01-10, catch-up), **1.000**
(w/e 01-17), **1.000** (w/e 01-24). Net over the four horizon weeks = 0.975 × 1.020 = **0.9945** — a
~0.55% drag, materially smaller than last run's 2.6% because the Christmas backlog itself now sits
*inside* the +1 bridge (it is carried by the Sat+Sun estimate, §3.1) rather than ahead of it, and so
must not be double-counted.

| w/e | trend level | × holiday | adopted |
|---|---|---|---|
| 2026-12-27 | 429 (base) | — | **429** |
| 2027-01-03 | 429 × 0.987 = 423.4 | ×0.975 = 412.8 | **413** |
| 2027-01-10 | 423.4 × 0.987 = 417.9 | ×1.020 = 426.3 | **426** |
| 2027-01-17 | 417.9 × 0.988 = 412.9 | ×1.000 = 412.9 | **413** |
| 2027-01-24 | 412.9 × 0.989 = 408.4 | ×1.000 = 408.4 | **408** |

- **+1 `new` (9-day bridge 12-26 → 01-03) = Sat+Sun estimate (132) + w/e 01-03 (413) = 545.**
- +2 **426**; +3 **413**; +4 **408**.
- Cumulative: 14001 + 545 = **14546**; +426 = **14972**; +413 = **15385**; +408 = **15793**.
  Σ new = 545+426+413+408 = 1792 = 15793 − 14001 ✔.
- Daily sanity: 1792/30 = **59.7/day** vs the observed Mon–Fri 292/5 = 58.4/day (+2.2%) and the
  rolling-7 to 12-25 435/7 = 62.1/day (−3.9%); mean horizon weekly level 1660/4 = 415 vs base 429 =
  −3.3%, against trend −1.23%/wk × ~2.5 weeks = −3.0% plus the ~0.55% holiday drag ✔.

**Deaths — the base.** Same three reads: raw **259**; fitted-at-now (10-pt 256.3, 8-pt 264.0, 7-pt
262.0, 6-pt 259.4; mean **260.4**); two-week mean (244, 259) = **251.5**. Blend 0.45/0.30/0.25 =
0.45×259 + 0.30×260.4 + 0.25×251.5 = 116.55 + 78.12 + 62.875 = **257.5**; lifted to **259** for the
same residual-bias reason as cases (last run's death base was 2.5% low and its weekend death estimator
21.5% low).

**Two CFR routes, blended 0.50 / 0.50.**
*Route A (same-week marginal CFR on the case path).* Observed same-week CFR: 0.455 (10-18), 0.561,
0.506, 0.498, 0.541, 0.526, 0.521, **0.637** (12-06), 0.573, **0.566** (12-20), **0.611** (12-27 est).
Four-week robust (12-06…12-27) = (302+251+244+259)/(474+438+431+424) = 1056/1767 = **0.5976**;
eight-week (11-08…12-27) = 2012/3601 = **0.5587**; latest week **0.611**; rolling-7 to 12-25
266/435 = **0.6115**.
Adopted glide **0.595, 0.590, 0.584, 0.578** — starting just below the four-week robust mean (and well
below the latest-week/rolling-7 consensus of 0.611), decaying ~0.006/week toward, but not to, the
eight-week base 0.559. The decay encodes the view that part of the recent lift is a mechanical lag
effect (deaths follow cases with ≈1 week lag, and cases were higher 1–2 weeks ago) that unwinds as the
case curve flattens.
→ 0.595 × 413 = **245.7**; 0.590 × 426 = **251.3**; 0.584 × 413 = **241.2**; 0.578 × 408 = **235.8**.
*Route B (lag-1 CFR on the lagged case path).* Lag-1 ratios 0.629, 0.530, 0.557, **0.601**; four-week
mean 2.317/4 = **0.579**. Adopted lag-1 glide 0.580, 0.577, 0.574, 0.571 applied to the *previous*
week's cases (424, 413, 426, 413): → **245.9**; **238.3**; **244.5**; **235.8**.
*Weighting:* 0.50/0.50 — the two differ only in lag assumption and the repo has no line list to separate
them. Blend: **245.8, 244.8, 242.9, 235.8**.

*Cross-check against the direct death trend, and the final nudge.* Fits one step beyond at w/e 01-03:
10-pt 257.1, 8-pt 267.9, 7-pt 264.7, 6-pt 260.4; mean **262.5**, ×0.975 holiday = **255.9** — about 4%
above the CFR blend (last run the gap was 10%). Per §0 lesson 3 the direct fits earned weight: a
**0.75 / 0.25** blend at +1 gives 0.75×245.8 + 0.25×255.9 = **248.3**, a **+1.0%** lift, applied
uniformly to all four horizons. Adopted death path: **248, 247, 245, 238**.

- **+1 `new` (9-day bridge) = Sat+Sun estimate (72) + w/e 01-03 (248) = 320.**
- +2 **247**; +3 **245**; +4 **238**.
- Cumulative: 7066 + 320 = **7386**; +247 = **7633**; +245 = **7878**; +238 = **8116**.
  Σ new = **1050** = 8116 − 7066 ✔.
- Daily sanity: +1 bridge 320/9 = 35.6/day against the observed rolling-7 38.0/day and Mon–Fri
  37.4/day (−6%), the gap being the New Year dip plus the CFR glide-down.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **7066/14001 = 50.468%**, against 50.125% at 12-18 → drift
  **+0.343 pp over 7 days = +0.343 pp/week**, up from +0.208 and +0.265 in the two prior rounds.
- Forecast cumulative CFR: 7386/14546 = **50.777%** → 7633/14972 = **50.982%** → 7878/15385 = **51.206%**
  → 8116/15793 = **51.390%**. Step drifts +0.240 pp/wk (anchor → +1, over 9 days), then +0.205, +0.224,
  +0.184 — decelerating from the observed +0.343, consistent with a marginal CFR gliding down from 0.60
  against a cumulative level of 0.50.
- Forecast marginal CFR on cumulative increments: 320/545 = **0.5872**; 567/971 = **0.5839**;
  812/1384 = **0.5867**; 1050/1792 = **0.5859** — all inside the observed same-week range 0.455–0.637,
  above the eight-week base 0.5587, just below the four-week 0.5976, and all below the closed-case
  ceiling **0.6417**. *This is the most consequential death judgement:* holding the latest-week 0.611
  would put +4 weekly deaths at ~249 (≈ hi10); holding the eight-week 0.559 would put it at ~228
  (≈ lo20).

### 3.3 Intervals — construction, recalibration, and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z), with **σ_up > σ_dn** (mild right skew) because the counting process
is bounded below by zero and batch releases are a demonstrated mechanism (07-22 +369; 11-17 +109;
12-05 +90).
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th
−0.253, 45th −0.126, 50th 0, mirrored above. lo90/hi90 = 5th/95th … lo10/hi10 = 45th/55th.

*Empirical calibration.* Sample sd of the last eight weekly **case** log-ratios (w/e 11-08 → 12-27:
−0.030110, −0.035560, +0.026787, +0.055689, −0.012579, −0.078988, −0.016111, −0.016374; mean
−0.0134058; Σdev² = 0.0114768 over 7 d.f.) = **0.04049** — down from 0.04842. The same eight **death**
log-ratios (−0.047119, +0.047119, 0, +0.045005, +0.188966, −0.184974, −0.028285, +0.059660; mean
+0.0100465; Σdev² = 0.079940 over 7 d.f.) give **0.10686**, down from 0.12593. Deaths remain
**2.64×** noisier than cases on the weekly scale.

*Bottom-up decomposition for the +1 case bridge:* innovation over ~1.3 weeks 0.0405 × √1.3 = 0.0462;
two estimated days 132/545 = 24.2% of the bridge at ~14% sd (the size of the three recent weekend
misses) → 0.0339; trend uncertainty ±1%/wk over 1.3 wk → 0.013; New-Year factor uncertainty (dip 0 to
−8% on the 413 portion, sd ≈ 3%) → 0.023. Total √(0.002134 + 0.001149 + 0.000169 + 0.000529) =
√0.003981 = **0.063**. I adopt **0.115 / 0.145**, i.e. 1.8× bottom-up on the downside and 2.3× on the
upside — **no further tightening** despite the sd fall, because §0 lesson 4 shows the recent errors were
median bias and the last two +1 outcomes landed above the median.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1150 / 0.1450 | 0.1550 / 0.1900 | 0.1900 / 0.2300 | 0.2200 / 0.2650 |
| cases, weekly `new` | (bridge = +1 increment) | 0.1750 / 0.2100 | 0.2100 / 0.2500 | 0.2400 / 0.2850 |
| deaths, cumulative increment | 0.1500 / 0.1850 | 0.2000 / 0.2400 | 0.2400 / 0.2850 | 0.2700 / 0.3200 |
| deaths, weekly `new` | (bridge = +1 increment) | 0.2250 / 0.2650 | 0.2600 / 0.3050 | 0.2900 / 0.3400 |

(Changes versus last run: case σ_dn unchanged at every horizon, σ_up +3.6%/+2.7%/+2.2%/+1.9%; death
σ_dn +3.4%/+2.6%/+2.1%/+1.9%, σ_up +5.7%/+4.3%/+3.6%/+3.2%. Deaths are widened slightly more than cases
because the death metric produced the larger miss, and because its arrival process is demonstrably the
lumpier of the two.)

Worked (cases +1, median 545): lo90 = 545 × exp(−1.645 × 0.1150) = 545 × 0.827641 = 451.06 → **451**;
hi90 = 545 × exp(1.645 × 0.1450) = 545 × 1.269375 = 691.81 → **692**; lo50 = 545 × exp(−0.674 × 0.1150)
= 545 × 0.925418 = 504.35 → **504**; hi50 = 545 × exp(0.674 × 0.1450) = 545 × 1.102666 = 600.95 →
**601**. Cumulative = 14001 + each, so **+1 cumulative = anchor + +1 new at every quantile** by
construction ✔ (14001 + 451 = 14452 … 14001 + 692 = 14693).
Worked (deaths +3 cumulative increment, median 812): lo90 = 812 × exp(−1.645 × 0.2400) = 812 ×
0.673815 = 547.14 → 547 → cumulative 7066 + 547 = **7613**; hi90 = 812 × exp(1.645 × 0.2850) = 812 ×
1.598116 = 1297.67 → 1298 → **8364**.

**Why the widths move as they do.**
1. *Cumulative increments widen with horizon* (cases 90% band −17.2/+27.0% at +1 → −30.4/+54.6% at +4):
   trend uncertainty compounds over four steps, and the New Year week adds a timing component that does
   not average out within the window.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new
   −32.6/+59.8% vs +4 increment −30.4/+54.6%): one week is noisier than a four-week aggregate in which
   oscillation partly averages out. Successive four-week case sums (1816, 1760, **1724**) differ by
   ≤3.1% while single weeks have moved ±25%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.035–0.050): realised weekly
   log-ratio sd 0.107 vs 0.040; they are roughly 60% of the case counts, hence more Poisson noise; and
   the arrival process is demonstrably lumpy (+18.9%, −18.5%, +6.0% single-week moves inside the sample).
4. *The +1 band is the only one covering 9 days*, the only one containing two estimated days, and the
   only one containing New Year. Its σ is nevertheless the tightest — because seven of its nine days'
   worth of underlying incidence is already largely determined.

Daily sanity: +4 case cumulative-increment lo90 1248/30 = **41.6/day** (−29% on the current 58.4/day,
i.e. a sustained ≈−8%/week slide — the room left for an intervention or chain depletion the repo does
not record) and hi90 2771 = **92.4/day** (+58%). +4 weekly-new hi90 **652** is 1.9% *above* the all-time
weekly peak of 640, so a little over 5% mass on a frank resurgence past August — appropriate with case
Rt ≈ 0.97 but a decline that has visibly stalled and a live New Year rebound scenario.

**Monotonicity (verified column by column).** Case cumulative increments lo90 451/752/1013/1248; lo50
504/875/1218/1545; median 545/971/1384/1792; hi50 601/1104/1616/2142; hi90 692/1327/2020/2771. Death
cumulative increments lo90 250/408/547/673; lo50 289/496/691/875; median 320/567/812/1050; hi50
362/667/984/1303; hi90 434/841/1298/1777. Cumulative levels therefore exceed the anchor and are
non-decreasing across horizons at all 19 quantile levels ✔. All values non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points (`forecasts/all/turning_points/2026-12-29.csv`)

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). Regimes are defined on the new-case and
new-death curves, never on the cumulative series, and each metric is read from its own series.

### 4.1 Current dynamics

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 12-27, 5/7 observed) | **424 est** (base 429) | **259 est** (base 259) |
| previous three weeks | 438 → 431 → **424** | 251 → 244 → **259** |
| two-week log-growth | ln(424/438)/2 = **−1.62%/wk** | ln(259/251)/2 = **+1.57%/wk** |
| Mon–Fri 5-day block, last step | 288 → **292** (**+1.4%**) | 165 → **187** (**+13.3%**) |
| Mon–Fri block, two steps | 318 → 288 → 292 → fit **−4.26%/wk** | 191 → 165 → 187 → fit **−1.06%/wk** |
| Mon–Fri 7-point fit | 326/330/368/302/318/288/292 → **−2.67%/wk** | 178/182/193/207/191/165/187 → **−0.21%/wk** |
| rolling-7 window, 12-18 → 12-25 | 408 → **435** (**+6.6%**) | 225 → **266** (**+18.2%**) |
| 14-day blocks, weekly equiv | 497/465/448/477/**434.5** → fit **−0.70%/wk** | 253/233.5/239/276/**247.5** → fit **+1.59%/wk** |
| Sunday-weekly 5…10-pt slopes | −3.4 / −2.1 / −1.1 / −0.9 / **−1.3** %/wk | −1.4 / +0.4 / +1.0 / +1.5 / **+0.3** %/wk |
| peak-to-now (19 wk, from w/e 08-16) | 429/640 → **−2.11%/wk** | 259/367 → **−1.83%/wk** |
| trough-to-now (13 wk, from w/e 09-27) | 429/383 → **+0.87%/wk** | 259/192 → **+2.30%/wk** |
| Rt proxy = exp(2·slope) | **0.93 – 0.99**, central **0.97** | **0.97 – 1.03**, central **1.01** |
| latest-direction read | **down, but decelerating**; the within-week signals now disagree (Mon–Fri +1.4%, rolling-7 +6.6%, weekly −1.6%) | **up**, reversing two weeks of fall |
| reporting artefact in the block? | **moderate** — two of seven days estimated (31% of the week), and both were partially published; the Mon–Fri block carrying the signal is fully observed | **moderate** — same two estimated days; but the Mon–Fri rise (+13.3%) is entirely published |

The two metrics now point **opposite** ways: the case series keeps edging down while the death series
has turned up. This is the mirror image of last run, when both fell together. The case decline is still
the medium-run regime, but its magnitude has collapsed from −7.3%/wk (as read two weeks ago) to
−1.6%/wk, and the rolling-7 window is positive.

`continued_trend` keeps the convention held for the last fourteen runs: **"the established medium-run
regime persists"** — the shallow post-peak decline that has governed each reported series since
2026-08-16 (cases −2.11%/wk, deaths −1.83%/wk over 19 weeks), i.e. a net change per week between the
`peak_decline` boundary and −0.7%/week. The adopted case path (−1.23%/wk net of holiday) falls inside
that band. The adopted **death** path runs base 259 → 248 → 247 → 245 → 238, i.e. −2.5% at +1 then
roughly −0.9%/wk — also inside the band, so **both median paths classify as `continued_trend` at every
horizon**; but the death +1 step is large enough that its band edge is close, which is why the death +1
`peak_decline` mass is high.

### 4.2 Bins, and the probabilities read off the Numbers distribution

"Now" = the §3.2 projection bases (**cases 429, deaths 259**), not the raw estimates 424/259, so the
bins and the Numbers medians share one origin. (For deaths the two coincide at 259.)

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141761 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Both held: the steepest new three-week
  candidates (cases 480 → 424 → 0.9595/wk; deaths 302 → 259 → 0.9501/wk) are far shallower.
- **`continued_trend` / `plateau` boundary = 0.993^k** (held): a net decline shallower than 0.7%/week
  counts as the decline having stopped.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural
  prior, held): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 372.37 | 372.37–425.997 | 425.997–450.45 | 450.45 | 229.47 | 229.47–257.19 | 257.19–271.95 | 271.95 |
| +2 | 323.22 | 323.22–423.02 | 423.02–467.61 | 467.61 | 203.31 | 203.31–255.39 | 255.39–282.31 | 282.31 |
| +3 | 280.55 | 280.55–420.05 | 420.05–480.48 | 480.48 | 180.14 | 180.14–253.60 | 253.60–290.08 | 290.08 |
| +4 | 243.52 | 243.52–417.11 | 417.11–493.35 | 493.35 | 159.60 | 159.60–251.82 | 251.82–297.85 | 297.85 |

(429 × 0.868^k = 372.37/323.22/280.55/243.52; 429 × 0.993^k = 425.997/423.02/420.05/417.11;
429 × 1.05/1.09/1.12/1.15 = 450.45/467.61/480.48/493.35.
259 × 0.886^k = 229.47/203.31/180.14/159.60; 259 × 0.993^k = 257.19/255.39/253.60/251.82;
259 × 1.05/1.09/1.12/1.15 = 271.95/282.31/290.08/297.85.)

**The probabilities are the Numbers predictive mass in each bin** — read by linear interpolation along
the whole 19-point ladder, never from the median alone. **The +1 ladder must first be put on a weekly
basis**: the Numbers +1 cell is a 9-day bridge = Sat 12-26 + Sun 12-27 (estimated 132 cases / 72 deaths,
treated as fixed) + the week ending 2027-01-03, so the weekly ladder is the bridge ladder **minus 132**
(cases) or **minus 72** (deaths). Treating the weekend as fixed puts all the +1 spread onto the 01-03
week, which mildly *overstates* that week's dispersion; under independence with sd_weekend ≈ 18 the
correct σ for the 01-03 week would be √(81.9² − 18²)/413 ≈ 0.193 against the 0.198 the subtraction
implies — a distortion under 3%, with the quantile ordering preserved exactly.

Cases +1 weekly ladder (5th…95th): 319, 338, 352, 363, 372, 381, 389, 397, 405, **413**, 423, 433, 444,
456, 469, 484, 501, 524, 560.
Deaths +1 weekly ladder: 178, 192, 202, 210, 217, 224, 230, 236, 242, **248**, 256, 263, 272, 281, 290,
302, 316, 334, 362.

*Worked — cases +1.* P(X < 372.37): between 372 (25th) and 381 (30th); (372.37 − 372)/9 = 0.0411 →
25.21st → **P(PD) = 0.2521**. P(X < 425.997): between 423 (55th) and 433 (60th); 2.997/10 = 0.2997 →
56.50th → 0.5650; **P(CT) = 0.5650 − 0.2521 = 0.3129**. P(X < 450.45): between 444 (65th) and 456
(70th); 6.45/12 = 0.5375 → 67.69th → 0.6769; **P(PL) = 0.6769 − 0.5650 = 0.1119**;
**P(RA) = 1 − 0.6769 = 0.3231**. Sum 1.0000 ✔; rounded 0.25 / 0.31 / 0.11 / 0.33.

*Worked — cases +3 lower tail,* where 280.55 lies below lo90 (292): use the log-normal directly,
z = ln(280.55/413)/0.2100 = −0.386695/0.2100 = −1.8414 → Φ = **0.0328**.
*Worked — cases +4 lower tail:* z = ln(243.52/408)/0.2400 = −0.516068/0.2400 = −2.1503 → Φ = **0.0158**.
*Worked — deaths +2:* P(X < 203.31) between 196 (15th) and 204 (20th); 7.31/8 = 0.9138 → 19.57th →
0.1957. P(X < 255.39) between 255 (55th) and 264 (60th); 0.39/9 = 0.0433 → 55.22th → 0.5522 →
CT = 0.3565. P(X < 282.31) between 274 (65th) and 284 (70th); 8.31/10 = 0.8310 → 69.16th → 0.6916 →
PL = 0.1394, RA = 0.3084. Rounded 0.20 / 0.35 / 0.14 / 0.31.

| metric | horizon | PD | CT | PL | RA | ASC |
|---|---|---|---|---|---|---|
| cases | +1 | 0.25 | 0.31 | 0.11 | 0.33 | **0.69** |
| cases | +2 | 0.06 | 0.42 | 0.19 | 0.33 | **0.58** |
| cases | +3 | 0.03 | 0.50 | 0.20 | 0.27 | **0.50** |
| cases | +4 | 0.02 | 0.51 | 0.22 | 0.25 | **0.49** |
| deaths | +1 | 0.35 | 0.21 | 0.09 | 0.35 | **0.79** |
| deaths | +2 | 0.20 | 0.35 | 0.14 | 0.31 | **0.65** |
| deaths | +3 | 0.12 | 0.42 | 0.17 | 0.29 | **0.58** |
| deaths | +4 | 0.09 | 0.48 | 0.18 | 0.25 | **0.52** |

`continued_trend + any_substantial_change = 1` and `ASC = PD + PL + RA` at every cell ✔. Rounding to
2 dp was allocated to the component whose unrounded value sat closest to a .xx5 boundary, so each
adjustment is ≤0.002; the cells adjusted are cases +1 RA (0.3231 → 0.33), cases +3 CT (0.4943 → 0.50)
and deaths +2 CT (0.3565 → 0.35).

*Reading.* `continued_trend` rises with k for both metrics because the CT bin widens much faster (its
0.868^k / 0.886^k floor falls 13% / 11% per week) than the predictive distribution spreads. The case
`peak_decline` mass collapses from 0.25 to 0.02 because sustaining a −13.2%/week fall for four straight
weeks is far outside anything this outbreak has done since September — and at +1 it is slightly *lower*
than last run (0.27 → 0.25) because the adopted +1 weekly median (413) now sits only 3.7% below "now"
(429), against 4.5% last run. `peak_decline` at **+1 is much higher for deaths (0.35)**: the death +1
median (248) sits 4.2% below "now" (259), the death ladder is wider (σ_dn 0.150), and its lo60 (210) is
far below the 229.47 floor. `reacceleration` is now **flat-to-high at +1/+2 for cases (0.33/0.33)** — a
direct consequence of §3.1's finding that the decline has stalled: the RA boundary is +5% on a base of
429, and a mere repeat of the week before last (431) would be within 4% of it. For deaths, RA stays at
0.31–0.35 through +2 because the series has actually turned up. Probabilities are point-in-time and need
not be monotone in k; the case series is non-monotone only mildly this round (RA 0.33/0.33/0.27/0.25)
because the adopted path dips at +1 (New Year) and rebounds at +2 (catch-up) — a reporting artefact
changing a regime label, exactly as the spec anticipates.

---

## 5. Deliverable 3 — Spillover (`forecasts/all/spread/2026-12-29.csv`)

Event window: strictly **after the information cutoff (2026-12-29T06:15Z) and by `horizon_date`**
(to 00:00): 2026-12-29T06:15Z → 2027-01-03T00:00 = 5 days − 6.25 h = **4.739583 days**, then
**11.739583 / 18.739583 / 25.739583**, against last run's 4.751 / 11.751 / 18.751 / 25.751. Window
ratios **0.99760 / 0.99903 / 0.99939 / 0.99956**. That makes last round's per-neighbour probabilities a
directly comparable prior and the update a clean four-factor rescale.

**Factor 1 — exposure intensity.** Post-cutoff four-week DRC case increment = Σ new over 12-26 →
2027-01-24 (**1792**) minus the pre-cutoff slice (Sat 12-26 ≈ 66 + Sun 12-27 ≈ 66 + Mon 12-28 ≈ 55 +
0.26 × Tue 12-29 ≈ 15.4 = **202.4**) = **1589.6** over 25.7396 days = **61.76 cases/day**, against last
run's 1525 over 25.751 = 59.2/day → **×1.0432**. (Monday share 0.1331 taken from the seven recent
Mondays 52, 72, 69, 60, 48, 68, 50 over their weeks; Tuesday share 0.143 likewise.) **This factor is
positive for the first time in several rounds — the direct spillover expression of §3.1's finding that
the DRC decline has stalled.**
**Factor 2 — neighbour case-free base.** Uganda's last non-zero case day is 2026-06-21; to 2026-12-22
that is 184 d = 26.286 wk, to 2026-12-29 it is 191 d = **27.286 wk** → **×(26.286/27.286) = 0.96335**.
**Factor 3 — window length**, per horizon as above.
**Factor 4 — festive-movement tilt (structural prior, no in-repo measurement).** Last run applied levels
×1.09 / 1.09 / 1.07 / 1.05 at +1…+4 for windows ending 12-27 … 01-17. This run the windows end 01-03 …
01-24, so the peak festive-return period (~12-27 → 01-07) sits inside +1 and +2 and is progressively
diluted at +3 and +4. Adopted levels **×1.08 / 1.06 / 1.04 / 1.02**; the quantity applied to last run's
probabilities is therefore the *ratio* **0.99083 / 0.97248 / 0.97196 / 0.97143**.
**Eastern-corridor epidemic tilt: not applied** (×1.00). The DRC case curve is in a shallow, stalling
decline (median regime `continued_trend`, Rt ≈ 0.97) and the death uptick is a one-week move from a
2-week trough, so there is no sustained border-ward intensification to pass through beyond what factor 1
already carries. The series is national only, so I cannot test whether the stall is concentrated in the
border provinces — stated as the single largest unmeasured input.

**Net multiplier** = window_ratio × 1.0432 × 0.96335 × tilt_ratio = window_ratio × 1.004871 ×
tilt_ratio: **+1 ×0.9933, +2 ×0.9763, +3 ×0.9761, +4 ×0.9757**, applied to every neighbour and both
events.
Worked (Uganda imported +4): 0.116 × 1.004871 × 0.99956 × 0.97143 = 0.116 × 0.975727 = 0.113184 →
**0.113**.
Worked (Uganda imported +1): 0.027 × 0.99760 × 1.004871 × 0.99083 = 0.027 × 0.993268 = 0.026818 →
**0.027**.
The exposure factor has flipped positive (+4.3%) but is outweighed by the lengthening neighbour
case-free base (−3.7%) and the unwinding festive tilt (−2.9% at +4), so probabilities fall again — but
by **2.4% at +4 against 11.7% last run**. The downward run is decelerating in step with the DRC curve.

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
cannot tell whether the stalling case curve reflects the Ituri/Nord-Kivu border zones or interior zones;
(ii) current neighbour-side screening or preparedness — Uganda's dashboard has not refreshed for
**22 weeks** and no other neighbour has any file in the repo; (iii) outbound (DRC-ward) movement — the
mobility snapshot measures *into Uganda* only and is unchanged since 2026-07-28; (iv) informal-crossing
volume; (v) actual festive-season movement, which is why factor 4 is kept small and applied uniformly.

**`ANY_NEIGHBOUR` dependence assumption.** Events are **positively dependent** — all nine share one
driver, DRC-side epidemic intensity near the eastern border — so ANY must lie below the independence
value. I take **0.98 × the independence value**, i.e. a deliberately mild dependence discount, because
at these small per-neighbour probabilities the independence and comonotone bounds are close and the
correlation is partial, not strong.
Worked, imported +4: Σp = 0.297; Σp² = 0.018389 → /2 = 0.0091945; Σp³ ≈ 0.0016487 → /3 = 0.0005496;
Σp⁴/4 ≈ 0.0000408; −Σln(1−p) ≈ 0.3067849 → Π(1−p) = 0.735809 → independence **0.264191**; × 0.98 =
**0.259**. Bounds: max_i p_i = 0.113 ≤ 0.259 ≤ min(1, Σp) = 0.297 ✔.
Imported +3: Σp = 0.226, Σp²/2 = 0.005289, Σp³/3 = 0.000241 → Π = 0.793319 → independence 0.206681
× 0.98 = **0.203**; 0.086 ≤ 0.203 ≤ 0.226 ✔.
Imported +2: Σp = 0.151, Σp²/2 = 0.0023415, Σp³/3 = 0.0000703 → Π = 0.857777 → independence 0.142223
× 0.98 = **0.139**; 0.057 ≤ 0.139 ≤ 0.151 ✔.
Imported +1: Σp = 0.070, Σp²/2 = 0.000521 → Π = 0.931901 → independence 0.068099 × 0.98 = **0.067**;
0.027 ≤ 0.067 ≤ 0.070 ✔.
Local +4: Σp = 0.100, Σp²/2 = 0.000924, Σp³/3 = 0.0000156 → Π = 0.903987 → independence 0.096013 ×
0.98 = **0.094**; 0.033 ≤ 0.094 ≤ 0.100 ✔. Local +3: Σp = 0.062 → independence 0.060460 × 0.98 =
**0.059**; 0.021 ≤ 0.059 ≤ 0.062 ✔. Local +2: Σp = 0.033 → independence 0.032557 × 0.98 = **0.032**;
0.011 ≤ 0.032 ≤ 0.033 ✔. Local +1: Σp = 0.012, independence 0.011938 → × 0.98 = 0.011699 → **0.012**;
0.003 ≤ 0.012 ≤ 0.012 ✔ (binding at 3 dp, permitted since the constraint is ≤).
Every cell: non-decreasing across +1…+4 ✔; `local_transmission ≤ imported_case` ✔; ANY bounds ✔.

**Headline probabilities.** Uganda imported **0.027 → 0.057 → 0.086 → 0.113**; Uganda local
**0.003 → 0.011 → 0.021 → 0.033**; `ANY_NEIGHBOUR` imported **0.067 → 0.139 → 0.203 → 0.259**; ANY local
**0.012 → 0.032 → 0.059 → 0.094**. Roughly a **26% chance that at least one of the nine neighbours
officially confirms a BDBV case by 2027-01-24** (last week: 26% by 01-17), and a **9.4% chance that at
least one reports locally acquired transmission** (last week 9.5%).

---

## 6. Deliverable 4 — Underreporting nowcast (`forecasts/all/underreporting/2026-12-29.csv`)

Target: the share of **true** cases (by symptom onset) and deaths (by date of death) up to the anchor
**never** reported as confirmed. Reports still pending belong to §7, not here. One reporting-rate
distribution per metric; the other two quantities are monotone transforms of it.

**Signals triangulated.**
1. **Observed-vs-expected CFR.** Reported cumulative confirmed CFR = 7066/14001 = **50.47%**. The
   closed-case (outcome-split) CFR = 7066/(7066 + 3945) = **64.17%**. The cumulative figure is biased
   *down* by deaths still pending among the 2990 active cases; the closed-case figure is biased *up*
   because recoveries resolve more slowly than deaths. Published BDBV outbreak summaries put the true
   CFR materially below both — taking ~0.35 as a central value (structural prior), r_C/r_D =
   0.35/0.5047 = **0.694** on the cumulative read and 0.35/0.6417 = **0.545** on the closed-case read;
   central **≈ 0.62–0.69**. With r_D ≈ 0.640 this implies r_C ≈ **0.40–0.44**.
2. **Suspected cases never tested / standing suspect stock.** The Mon–Fri
   `national_suspected_cases_in_isolation` mean fell 1110.6 → **889.6 (−19.9%)** while weekly
   confirmations were nearly flat (431 → ~424, −1.6%). Suspects per unit of weekly confirmed incidence
   therefore moved 2.577 → **2.098 (−18.6%)** — a **shortening** queue, reversing last week's reading.
   Two interpretations: suspects *resolved* faster (→ §7, better) or fewer suspects *identified* (→ §6,
   worse). Resolutions out of isolation rose (187 deaths + 87 recoveries = 274 over Mon–Fri vs 251) with
   confirmations flat, which favours drainage over slackening case-finding. **Mildly positive for case
   ascertainment: cases +0.004.** Caveat: the repo cannot distinguish suspects resolved by confirmation
   from suspects discharged or reclassified without testing, and the holiday period is an untestable
   risk to case-finding.
3. **Reported-CFR drift.** The cumulative CFR drift **accelerated, +0.208 → +0.343 pp/week**, and the
   marginal CFR jumped to 0.611 from 0.566 after two weeks near 0.55. Deaths are being captured at
   least as well as cases, perhaps better, which pushes r_C/r_D down a touch.
   **Mildly negative for cases: −0.001**, partially offsetting signal 2.
4. **Outcome-resolution throughput.** Recoveries flat on weekdays (17.4/day vs 17.2/day) but collapsed
   on the holiday weekend (9.0/day vs 21.5/day). Active pool 2951 → **2990** (+1.3%), growing more
   slowly than before. The closed-case CFR ticked 0.6406 → **0.6417** and the cumulative 0.5013 →
   0.5047 — stable death capture. **Deaths held at 0.640.**
5. **Could not assess:** community-death share (no column anywhere in the repo), contact-follow-up
   completeness for DRC (the only contact data are Uganda's, 22 weeks stale, not transferable),
   care-seeking and access barriers, security/accessibility of affected zones, and the
   suspected-case/investigation queues (blank since 2026-08-04 / 2026-07-11). These five unassessable
   signals are the reason the bands stay as wide as they are and the reason σ is held constant.

**Adopted medians.** Cases **0.441** (0.438 + 0.004 from signal 2 − 0.001 from signal 3). Deaths
**0.640** (unchanged; signals 1 and 4 both neutral). The case move is deliberately small — the dominant
reading of the queue signal is *timing*, which belongs to §7.

**Ladder construction.** A **logit-normal** on the reporting rate, which respects the (0,1] bound
automatically: logit(r) = logit(median) + σ·z, **σ = 0.55 for both metrics** (unchanged — the five
unassessable signals in (5) are unchanged, so the width should not move).
Cases: logit(0.441) = ln(0.441/0.559) = ln(0.788909) = **−0.237104**. lo90: −0.237104 − 1.645 × 0.55 =
−1.141854 → r = 1/(1 + e^{1.141854}) = 1/4.132571 = **0.242**; hi90: −0.237104 + 0.904750 = 0.667646 →
r = 1/(1 + e^{−0.667646}) = 1/1.512915 = **0.661**.
Deaths: logit(0.640) = ln(1.777778) = **0.575364**. lo90 = −0.329386 → 1/2.390114 = **0.418**;
hi90 = 1.480114 → 1/1.227612 = **0.815**.

**Transforms.** `underreporting_rate` = 1 − reporting_rate and `underreporting_factor` = 1/reporting_rate,
with **bounds swapped** (e.g. cases: underreporting_rate lo90 = 1 − 0.661 = **0.339**;
underreporting_factor lo90 = 1/0.660973 = **1.51**; medians map to medians, 1 − 0.441 = 0.559 and
1/0.441 = 2.27) ✔.

**Headline.** About **44.1% of true cases** and **64.0% of true deaths** are ever reported as confirmed;
i.e. roughly **2.27 true cases per confirmed case** (90% interval 1.51–4.13) and **1.56 true deaths per
confirmed death** (1.23–2.39).

**Internal CFR check.** Implied true CFR = reported CFR × (r_C/r_D) = 0.50468 × (0.441/0.640) = 0.50468
× 0.689063 = **0.348** — squarely inside a plausible BDBV range and consistent with signal 1's 0.35
input. On the closed-case read it is 0.64172 × 0.689063 = **0.442**, the upper bracket. The two reads
straddle a plausible truth, which is the coherence test this deliverable must pass. The implied true CFR
moved 0.343 → 0.348 — a small rise, appropriate for a week in which the reported CFR itself rose
0.343 pp and the case reporting rate ticked up 0.003.

---

## 7. Deliverable 5 — Late reporting (`forecasts/all/future_underreporting/2026-12-29.csv`)

Cohort: cases by **symptom onset** and deaths by **date of death** in Mon 2026-12-21 → Sun **2026-12-27**
**that will eventually be reported as confirmed**. Never-reported cases and deaths are excluded (they
are §6), so the denominator is the eventually-confirmed cohort.

**Signals.**
- *Right-truncation magnitude:* **2 of 7 cohort days are unobserved** (Sat 12-26, Sun 12-27; the
  confirmed series ends 12-25) — the same as last run, so there is no mechanical level shift from
  truncation this week; the changes below are all delay-shape changes.
- *Delay shape:* the suspect pipeline **shortened sharply** relative to confirmations (stock −19.9%,
  confirmations −1.6%; suspects per confirmation 2.577 → 2.098, −18.6%) while resolutions rose. That is
  a materially **faster** pipeline, reversing last run's judgement. Counterweight: both 12-26 and 12-27
  published without confirmed counts, and 12-26's isolation reading (229) shows the *publication* side
  is holiday-disrupted. Net: cases F(6) 0.54 → **0.57**, deaths F(6) 0.66 → **0.69** — a modest speed-up
  (+0.03), not a full reversal, with σ held wide to carry the publication risk.
- *Metric difference:* deaths are confirmed faster relative to their cohort than cases, as in every
  prior run — a death occurring in an isolation/treatment setting enters the count promptly, whereas a
  case must first be detected as a suspect. Direct in-repo support this week: the Mon–Fri death block
  rose 165 → 187 (+13.3%) while the case block was flat (288 → 292), i.e. the death stream cleared the
  pipeline faster than the case stream over the same days.
- *Could not assess:* the actual onset-date and death-date distributions (the series is by report date
  only, with no line list and no revision history), so the delay curve below is a **structural prior**
  and is the single largest unverifiable assumption in this deliverable.

**Median schedule (structural prior).** Share of the eventually-confirmed cohort reported within d days
of onset: cases F(0…7) = 0.01, 0.06, 0.13, 0.23, 0.35, 0.46, **0.57**, 0.66, continuing F(14) = 0.908,
F(21) = 0.957, F(28) = 0.975, F(35) = 0.983; deaths F(0…7) = 0.09, 0.21, 0.33, 0.45, 0.55, 0.62,
**0.69**, 0.75, continuing F(14) = 0.922, F(21) = 0.961, F(28) = 0.976, F(35) = 0.983. Intermediate days
are interpolated with smoothly decaying daily increments between the quoted knots (cases d8…d14: 0.060,
0.052, 0.044, 0.036, 0.028, 0.019, 0.009, summing to the 0.248 gap between F(7) and F(14) ✔; the other
segments are built the same way).

Elapsed days **at the data state (confirmed reports published through 12-25)** by onset day are 4, 3, 2,
1, 0, −1 and −2 (Mon 12-21 … Sun 12-27); the last two days contribute 0. The share already reported is
therefore cases (0.35 + 0.23 + 0.13 + 0.06 + 0.01 + 0 + 0)/7 = 0.78/7 = **0.111429** →
`unreported_this_week` = **0.888571**; deaths (0.55 + 0.45 + 0.33 + 0.21 + 0.09 + 0 + 0)/7 = 1.63/7 =
**0.232857** → `unreported_this_week` = **0.767143**.

Adding 7k days to each elapsed value gives cumulative reported shares at +1…+4. Worked for cases at +1
(elapsed 11, 10, 9, 8, 7, 6, 5): (0.852 + 0.816 + 0.772 + 0.720 + 0.660 + 0.570 + 0.460)/7 = 4.850/7 =
**0.692857**. The four horizons give **0.692857, 0.918071, 0.960929, 0.976629** (cases) and
**0.775857, 0.930786, 0.964643, 0.977486** (deaths), hence medians:

| quantity | cases | deaths |
|---|---|---|
| unreported_this_week (h 0) | **0.889** | **0.767** |
| late_report +1 | 0.692857 − 0.111429 = **0.581** | 0.775857 − 0.232857 = **0.543** |
| late_report +2 | 0.918071 − 0.692857 = **0.225** | 0.930786 − 0.775857 = **0.155** |
| late_report +3 | **0.043** | **0.034** |
| late_report +4 | **0.016** | **0.013** |
| still_unreported +1 … +4 | **0.307, 0.082, 0.039, 0.023** | **0.224, 0.069, 0.035, 0.023** |

Identity on the median scenario: cases 0.581429 + 0.225214 + 0.042857 + 0.015700 + 0.023371 =
**0.888571** ✔; deaths 0.543000 + 0.154929 + 0.033857 + 0.012843 + 0.022514 = **0.767143** ✔.

**Scenario family for the quantiles.** Each scenario is indexed by its own `unreported_this_week` value
u, drawn logit-normally (cases μ = logit(0.888571) = ln(7.974378) = 2.076234, **σ = 0.34** → lo90
**0.820**, hi90 **0.933**; deaths μ = logit(0.767143) = ln(3.294504) = 1.192256, **σ = 0.36** → lo90
**0.646**, hi90 **0.856**). Both σ are **held** at last run's values: the truncation is unchanged at
2 of 7 days, the faster pipeline argues for narrowing, and the two partial publications argue for
widening, so the two cancel.
Within each scenario the backlog drains at rates tied to u — **a bigger backlog also drains
proportionally more slowly** — via ρ_k(u) = ρ_k(median) × (u/u_med)^λ_k with λ = 1.25, 0.60, 0.35, 0.20,
giving closed forms still_+1 = 0.307143 r^2.25, still_+2 = 0.081929 r^2.85, still_+3 = 0.039071 r^3.20,
still_+4 = 0.023371 r^3.40 (cases; r = u/0.888571), and 0.224143 r^2.25, 0.069214 r^2.85,
0.035357 r^3.20, 0.022514 r^3.40 (deaths; r = u/0.767143). late_+k = still_+(k−1) − still_+k with
still_+0 = u, so **the two identities hold exactly on every scenario**. Both still_+k and late_+k are
strictly increasing in u over the realised range (cases d(late_+1)/dr = 0.888571 − 0.691072 r^{1.25} > 0
for r < 1.221, and our r ∈ [0.923, 1.050]; deaths d(late_+1)/dr = 0.767143 − 0.504322 r^{1.25} > 0 for
r < 1.389, and our r ∈ [0.842, 1.116]), so the quantile levels line up and the ladders can be read off
scenario by scenario.
*Worked (cases hi90):* u = 0.933115, r = 1.050130, ln r = 0.048901; still_+1 = 0.307143 ×
e^{2.25 × 0.048901} = 0.307143 × 1.116308 = **0.343**; late_+1 = 0.933115 − 0.342866 = **0.590**;
still_+2 = 0.307143 × e^{2.85 × 0.048901} = 0.307143 × 1.149547 = **0.094**; late_+2 = 0.342866 −
0.094181 = **0.249**; still_+3 = **0.046**, late_+3 = **0.048**; still_+4 = **0.028**, late_+4 =
**0.018**.
*Worked (deaths lo90):* u = 0.645670, r = 0.841658, ln r = −0.172381; still_+1 = 0.224143 ×
e^{−0.387857} = 0.224143 × 0.678509 = **0.152**; late_+1 = 0.645670 − 0.152084 = **0.494**; and so on.

**Checks:** still_unreported non-increasing in k at every quantile level (cases hi90 0.343 ≥ 0.094 ≥
0.046 ≥ 0.028; cases lo90 0.256 ≥ 0.065 ≥ 0.030 ≥ 0.018; deaths hi90 0.287 ≥ 0.095 ≥ 0.050 ≥ 0.033;
deaths lo90 0.152 ≥ 0.042 ≥ 0.020 ≥ 0.013) ✔; still_unreported ≤ unreported_this_week at every level ✔;
all fractions in [0,1] ✔. Because quantiles of a sum are not the sum of quantiles, the identities hold
only approximately off the median, as specified.

---

## 8. Cross-deliverable coherence

**Numbers ↔ turning points.** The regime probabilities are the predictive mass of the **same** §3.3
ladder in the §4.2 bins, interpolated along all 19 points, with the lower tails taken from the same
log-normal when the boundary falls below lo90 (cases +3 and +4 only). Nothing is classified from the
median alone. The §4.2 "now" (429/259) *is* the §3.2 base, so the bins and the medians share one origin.
The +1 ladder is put on a weekly basis by subtracting the fixed Sat+Sun estimate (132 / 72), with the
direction and size of the approximation documented (<3% overstatement of that week's σ). Both median
paths land in `continued_trend` at every horizon — consistent with §3.1's case Rt ≈ 0.97 and death
Rt ≈ 1.01 read against the 19-week −2.11%/wk medium-run slope — which is why `any_substantial_change`
settles at 0.49–0.69 for cases and 0.52–0.79 for deaths. The deaths figures are uniformly higher than
the cases figures at matched k for two reasons that both come straight out of §3: the death ladder is
wider (σ 0.150–0.340 vs 0.115–0.285, the §3.3 sd ratio 0.107/0.040 propagating through), **and** the
death series has actually turned up, so more mass sits beyond both the PD floor and the RA ceiling.
**The decision in §3.2 to shallow the case trend feeds directly into §4**: with the adopted +1 weekly
case median only 3.7% below base (against 4.5% last run), `peak_decline` at +1 falls 0.27 → 0.25 while
`reacceleration` rises 0.30 → 0.33, and the +2 `reacceleration` rises 0.21 → 0.33 because the New Year
dip is shallower and the catch-up week is now +2 rather than +3. That is the intended consequence of one
coherent re-read, not two independent judgements.

**Numbers ↔ underreporting.** §3 forecasts **reported** counts, so §6's ascertainment level enters them
only through *changes* over the window. **I assume stable ascertainment across 12-26 → 2027-01-24**: no
testing-capacity event is recorded in the repo, and the small §6 adjustment (cases +0.003 net,
deaths 0) describes the *level already realised* up to the anchor, not a trend assumed to continue. The
one in-window exception is the holiday calendar factor in §3.2, which is explicitly a *reporting-timing*
effect, not an ascertainment effect — it moves reports between the w/e 01-03 and w/e 01-10 weeks and
leaves only ~0.55% outside the window, and it is applied to both metrics through the case path so that
it cannot distort the CFR. The reported death-to-case relationship is kept consistent with the
*different* ascertainment of the two metrics: the forecast marginal CFR (0.584–0.587) is a **reported**
ratio and is deliberately held near the observed reported values, not pushed toward the §6-implied true
CFR of 0.348; the gap between them is exactly the r_C/r_D = 0.689 ratio from §6 (0.5047 × 0.689 =
0.348), so the two files are two consistent views of one process rather than two different CFR
assumptions. The §6 case lift and the §7 faster delay curve are the **same observation** — the
shortening suspect queue — split between the two files according to whether the reports eventually
arrive, with the great majority assigned to §7 because the queue drained alongside *rising* resolutions,
i.e. timing rather than capture.

**Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
arrive (55.9% of true cases, 36.0% of true deaths), §7 the delay among those that do. Implied share of
the cohort's **true** cases reported by +k = reporting_rate × (1 − still_unreported_+k):
cases 0.441 × 0.693 = **0.306** at +1, then 0.405, 0.424, 0.441 × 0.977 = **0.431** at +4;
deaths 0.640 × 0.776 = **0.497** at +1, then 0.596, 0.618, 0.640 × 0.977 = **0.625** at +4. Each
converges from below to its §6 all-time reporting rate (0.441 / 0.640) without exceeding it, which is
exactly what it should do. Sense check on magnitude: by +4 roughly 43% of the cohort's true cases and
63% of its true deaths are confirmed, with ~2.3% of the eventually-confirmed reports still to arrive
after four weeks — plausible for a surveillance system that publishes daily (with three partial days in
the last 48) and whose suspect queue has just drained by a fifth.

**Late reporting ↔ numbers.** Late reports arriving inside 12-26 → 2027-01-24 are **part of** the
reported counts in §3. The assumed backlog arrival is consistent between the two: §7 puts 65% of the
current cohort's missing case reports (0.581/0.889) and 71% of its missing death reports (0.543/0.767)
into the week to 2027-01-03, which is one reason §3.2's +1 weekly case value (413) is held only 3.7%
below the base despite a −1.3%/wk trend plus a −2.5% New Year factor — the arriving backfill partly
offsets the drag. Conversely, the flattening of the weekly case count (438 → 431 → ~424) is read in
light of §7: with a ~5–6-day median case delay the reported series lags a turn by roughly a week, and
the sharply *shortening* suspect queue says that the recent fall is **not** pipeline-driven — which is
precisely why §3.2 lifts the base only from 424 to 429 (a 1.2% lift, against 2.7% last run) and why the
adopted trend (−1.3%) is close to the raw two-week read (−1.6%) rather than a third of it, as last run.
Symmetrically, §3.2's holiday factor and §7's delay schedule are kept non-overlapping: §7 describes the
*normal* (slightly accelerated) delay of the 12-21→12-27 cohort, while the holiday factor describes an
*additional* calendar disturbance to the 12-28→01-10 reporting weeks; no cohort is double-counted. The
one place they meet is the Christmas backlog of 12-26/12-27, which is carried **once**, inside §3.1's
Sat+Sun estimate (132 / 72) and hence inside the +1 bridge, and is explicitly *not* re-added as a
holiday catch-up in §3.2 — the reason the net holiday factor is only 0.9945 this run against 0.9739
last run.

**Spillover ↔ the rest.** §5 uses the same anchor (2026-12-25), the same horizon dates and the same
hotspot read. The DRC trajectory enters each neighbour's probability through the exposure-intensity
factor ×1.0432, which is computed directly from §3.2's Σ new (1792) less the pre-cutoff slice (202.4),
and through the decision **not** to apply an eastern-corridor epidemic tilt — the spillover-side
expression of §4's `continued_trend` median for cases and of §3.1's judgement that the death uptick is a
one-week move from a trough rather than a sustained intensification. Because the DRC curve has stopped
falling, the exposure factor has flipped positive for the first time in several rounds, which is why the
neighbour probabilities fall by only ~2.4% at +4 this week against ~11.7% last week — the spillover file
decelerates in exact step with the Numbers file. The festive-movement tilt is the one spillover input
with no counterpart in §3 (§3's holiday factor is about *reporting*, this one about *movement*); it is
flagged as such and applied uniformly to all nine neighbours and both events, so it cannot silently
re-rank them.

### Self-check

| deliverable | rows | checks |
|---|---|---|
| numbers | **16** | interval ordering at all 19 levels ✔; cumulative ≥ 14001 / 7066 and non-decreasing across horizons at every quantile ✔; `+1` cumulative = anchor + `+1` new at every quantile ✔; non-negative integers ✔ |
| turning_points | **40** | CT + ASC = 1 and ASC = PD + PL + RA at all 8 metric×horizon cells ✔; regimes on new cases / new deaths, each from its own series ✔; probabilities from the Numbers ladder (weekly-rebased at +1) ✔; non-monotone across k (cases RA 0.33/0.33/0.27/0.25), as permitted ✔ |
| spread | **80** | non-decreasing across +1…+4 ✔; local ≤ imported in all 40 pairs ✔; max_i p_i ≤ ANY ≤ min(1, Σp) at all 8 ANY cells ✔; 3 dp ✔ |
| underreporting | **6** | reporting_rate ∈ (0,1] ✔; underreporting_rate = 1 − rr with bounds swapped ✔; factor = 1/rr with bounds swapped ✔; ascending ✔; rates 3 dp, factor 2 dp ✔ |
| future_underreporting | **18** | identities exact on every scenario ✔; still_unreported non-increasing in k and ≤ unreported_this_week at every quantile ✔; fractions ∈ [0,1], 3 dp ✔ |

Headers match the specified column lists exactly. `forecast_date` = 2026-12-29, `anchor_date` =
2026-12-25, `days_from_anchor` ∈ {9, 16, 23, 30} and `horizon_date` ∈ {2027-01-03, 2027-01-10,
2027-01-17, 2027-01-24} are **identical in every CSV that carries them**; `current_week_ending` =
2026-12-27 and `horizon_week_ending` matches `horizon_date` at the same +k. Every current-outbreak
figure traces to `data/processed/DRC_numerical_data_daily.csv` or the two Uganda files listed in §1;
every CSV value traces to a worked calculation above. The only non-published quantities used anywhere —
the Sat 2026-12-26 and Sun 2026-12-27 increments — are estimated jointly in §3.1 from three stated
estimators plus a documented bias correction and Christmas discount, and are flagged at every point of
use.
